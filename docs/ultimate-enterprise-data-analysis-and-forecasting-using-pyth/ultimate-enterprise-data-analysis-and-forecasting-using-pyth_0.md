
![](img/cover.jpg)

![image](img/cover.jpg)

# 终极企业级应用

使用 Python 进行数据分析与预测

![](img/line.jpg)

## 利用 Azure Time Series Insights 和 AWS Forecast 组件，结合 Python 进行深度学习建模，实现时间序列分析与预测

![](img/line.jpg)

### Shanthababu Pandian

![](img/logo.jpg)

[www.orangeava.com](http://www.orangeava.com)

版权所有 © 2023 Orange Education Pvt Ltd, AVA™

保留所有权利。未经出版商事先书面许可，不得以任何形式或任何方式复制、存储在检索系统中或传播本书的任何部分，除非在评论文章或评论中嵌入简短引用。

在编写本书时，我们已尽一切努力确保所提供信息的准确性。然而，本书所含信息按“原样”出售，不附带任何明示或暗示的保证。作者、`Orange Education Pvt Ltd`及其经销商和分销商均不对因本书直接或间接造成的任何损害或声称造成的损害承担责任。

`Orange Education Pvt Ltd`已尽力通过适当使用大写字母来提供本书中提及的所有公司和产品的商标信息。然而，`Orange Education Pvt Ltd`无法保证此信息的准确性。在本出版物中使用通用描述性名称、注册名称、商标、服务标志等，即使没有具体声明，也并不意味着这些名称不受相关保护性法律法规的约束，因此可以自由使用。

**首次出版：** 2023 年 12 月

**出版方：** Orange Education Pvt Ltd, AVA™

**地址：** 9, Daryaganj, Delhi, 110002

**ISBN：** 978-81-19416-44-8

[www.orangeava.com](http://www.orangeava.com)

# 献词

*献给我挚爱的父母：*

*Shri Pandian Marimuthu Subbiah*

*Smt Muthulekshmi Pandian*

# 关于作者

**Shanthababu Pandian** 拥有电子与通信工程学士学位，随后在印度一所著名大学获得了三个硕士学位——MTech、MBA 和 M.S.。此外，他还完成了德克萨斯大学的人工智能与机器学习研究生课程，以及印度理工学院古瓦哈提分校的数据科学研究生认证。凭借在信息技术（IT）领域超过 21 年的丰富经验，Shanthababu 专长于数据工程与分析解决方案、使用敏捷方法论进行开发与实施，以及为位于英国和美国地区的各种客户构建用于商业智能（BI）和数据科学产品的复杂数据模型。作为其职责的一部分，Shanthabu 习惯于与关键利益相关者和业务团队联络，收集和引导需求，并根据交付框架设计具有成本效益的数据建模解决方案。他在管理利益相关者和领导不同地点的项目团队成员的同时，能够有效地降低项目交付风险。

*   技术作者，任职于：

    *   Analytics Vidhya：

        *   [`www.analyticsvidhya.com/blog/author/shanthababu/`](https://www.analyticsvidhya.com/blog/author/shanthababu/)

    *   Data Science Central

        *   [`www.datasciencecentral.com/author/shanthababup/`](https://www.datasciencecentral.com/author/shanthababup/)

*   与以下数据行业进行技术作者合作：

    *   Octopus Data Inc. 中国广东省深圳市

    *   dezyre.com ([`www.projectpro.io/`](https://www.projectpro.io/))

    *   neptune.ai

    *   StrictlyByTheNumbers.com

    *   Shanthababu's AI Views: [`shanthababu.com/blog-2/`](https://shanthababu.com/blog-2/)

*   Packt Publications（英国伯明翰）技术书籍审稿人。审阅了国际作者撰写的 30 多本关于各种技术方面的书籍

*   AIML 领域的国内外技术演讲者，已发表 40 多场网络研讨会

*   印度泰米尔纳德邦多所工程和技术机构的技术导师

# 关于技术审稿人

**S.Ponmalar** 是一位拥有超过 25 年信息与通信工程领域（包括光通信、网络、机器学习和计算机视觉）实践和领域经验的学者。她获得了安娜大学信息与通信工程博士学位。她是一名公认的导师，指导许多硕士和博士研究生。她在许多知名期刊和会议上发表了 30 多篇研究论文。她对紧跟最新趋势和技术的兴趣，促使她阅读和审阅来自不同出版商的文章和书籍。

**Vidhya Veerabahu** 是斯里佩兰布杜尔 Sri Venkateswara 工程学院的 IT 教授兼系主任。凭借在数据科学和自然语言处理（NLP）领域超过 23 年的经验，她是这些领域的专家。她使用统计、语义和上下文方法来自动化教育领域的各种特定流程。此外，她还开发了多个智能移动应用程序，为社会挑战提供解决方案，并帮助组织分析趋势以做出更好的决策。她在国际期刊和会议上发表和展示了 40 多篇论文。

# 前言

本书涵盖了使用 Python 语言进行时间序列分析和预测的各个方面，强调了从行业角度进行深入分析和预测的时间序列分析的重要性，并提供了实时用例和所需示例。本书的主要目标是提供一套详细的时间序列分析和预测方法，这在当前的数字市场中至关重要，并利用 AIML 视角的各种技术来增长业务机会。本书旨在连接跨多个行业的时间序列和预测问题陈述，并展示如何使用当前可用的工具、技术和成功案例证据来提供解决方案。本书承诺，在阅读结束时，读者将理解时间和预测技术，并学习如何分析、设计和维护解决方案。通过这种方式，读者可以遵循正确的路径来处理时间序列组件，使用 Python 包对其进行处理，并理解数据以进行分析和生成预测性解决方案，例如预测或预报。

本书涵盖了数据分析师、数据科学家和机器学习工程师在参与时间序列分析和预测相关项目时的期望。本书有助于那些对时间序列分析感兴趣的人。本书首先介绍了 Python 及其基本包。然后深入探讨了时间序列数据分析和模型的各个方面，包括传统方法和机器学习方法，随后介绍了它们在云环境中的实现。

本书分为四个部分和 11 章。它将涵盖所有内容，从 Python 及其用于数据科学和机器学习的基本包的介绍开始。本书将探讨各种时间序列分析和预测技术，以及在 Azure 和 AWS 环境中实现时间序列分析。各章的详细信息如下。




## 第一章 Python 简介及其在数据科学与机器学习项目中的关键包

本章将讨论 Python 及其库的基础知识。在深入本书后续章节之前，将首先介绍 Python 的集成开发环境（IDE）和 Jupyter Notebook 的安装、使用及其对构建时间序列分析与预测解决方案的益处。本章将提供对支持数据科学和机器学习实现的包及其重要性的快速概览，并附上示例代码片段，包括数据结构、文件操作，以及`Pandas`、`NumPy`、`Matplotlib`、`SciKit-Learn`和`Statsmodel`等包。本章将增强读者对 Python 及其特性的信心。

## 第二章 用于时间序列数据分析的 Python

本章将讨论数据分析及其益处。它将深入探讨为何 Python 是数据分析的最佳选择。同时，本章将涵盖时间序列数据管理。进一步的讨论将聚焦于与时间序列分析相关的数据清洗、准备和整理的各个方面。本节将涵盖时间序列分析的数据准备、将字符串数据转换为日期时间格式、重采样与频率转换技术、生成日期范围、时区处理以及周期算术技术。本章将强调数据可视化在时间序列分析中的重要性。它将帮助发现时间序列分析中数据挖掘的范围，并理解与时间序列和预测相关的分析统计基础。本章还将涵盖时间序列的探索性数据分析（EDA），并附上示例代码片段以理解所有提及的概念。

## 第三章 时间序列分析及其组成部分

本章将帮助读者理解时间序列分析的背景。本章将涵盖时间序列分析的重要性及其意义。同时，将通过经典示例及其间的区别，详细讲解时间序列的组成部分——趋势、季节性、周期性模式和不规则性。时间序列分析中数据的性质与其组成部分的分类密切相关。本章重点在于认识时间序列数据集中的白噪声。还将涵盖数据平稳性的关键检验——ADF 检验和 KPSS 检验。本章还将讨论如何处理时间序列分析中的非平稳数据以及使时间序列平稳的技术。此外，将讨论时间序列中的自相关函数（ACF）和偏自相关函数（PACF），以及它们如何帮助确定自回归（AR）、移动平均（MA）和自回归移动平均（ARMA）模型的阶数，并附上示例代码片段以更好地理解所有提及的概念。

## 第四章 各行业中的时间序列分析与预测机会

本章将帮助读者理解时间序列分析与预测的机会和范围，并学习如何实施。清晰理解时间序列分析对商业和工业大有裨益。本章将涵盖时间序列分析在预测中的优势。还将涵盖零售业中的需求预测和价格预测，以及医疗保健领域用于诊断和用药规划的预测。此外，将讨论汽车工业中的异常检测、预测性维护、时间序列分析和销售预测。本章还将探讨时间序列预测的挑战和主要缺点。

## 第五章 探索时间序列分析与预测的各个方面

本章将帮助读者理解从统计推断开始的时间序列分析的详细研究。涵盖时间序列的统计特性。讨论时间序列中的形态。探讨时间序列的幂变换、对数变换和 Box-Cox 变换。本章将探索预测指标，概述朴素预测和各种预测指标。我们还将了解单变量和多变量模型、通用的预测方法类型，以及传统方法和机器学习方法的时间序列分析。本章还将包括示例代码片段，以更好地理解所有提及的概念。

## 第六章 探索时间序列模型——AR、MA、ARMA 和 ARIMA

本章将帮助读者探索各种时间序列模型及其实施。将详细讨论多种模型：自回归模型——AR(p)、移动平均模型——MA(q)、自回归移动平均模型（ARMA）。本章将指导如何逐步计算 AR 和 MA，包括模型训练、预测和验证。还将解释 ARIMA 为何出现并进行详细研究。本章还将涵盖残差分析、绘图和缩放技术。包括上述方法的用例和示例代码片段，以理解所有提及的概念。

## 第七章 理解时间序列分析中的指数平滑和 ETS 方法

本章将帮助读者理解时间序列分析中的指数平滑和 ETS 方法、它们的特性和各种类型。将解释什么是指数平滑以及如何计算它。还将涵盖指数平滑如何用于预测目的。本章还将深入探讨 ETS（误差、趋势、季节性），如何选择最佳 ETS 模型以及为何实施 ETS 模型。本章将讨论更多模型，包括简单移动平均（SMA）、指数加权移动平均（EWMA）、单指数平滑（SES）、霍尔特线性趋势模型和温特斯模型，并附上示例代码片段以理解所有提及的概念。

## 第八章 探索向量自回归及其子集（VAR、VMA 和 VARMA）

本章将帮助读者理解各种向量自回归方法以及在时间序列问题中使用 VAR 模型的基本要求。将涵盖 VAR 与 AR 之间的区别。还将讨论用于多变量时间序列的子类型，如 VA-VAR、VMA、VARMA 和 VARMAX。本章将涵盖向量自回归的特性及其实施。本章还将讨论 ARIMA 的扩展——带有外生变量的季节性自回归积分移动平均（SARIMA）和分数自回归积分移动平均（FARIMA）。提供示例代码片段以理解所有提及的概念。

## 第九章 用于时间序列分析与预测的深度学习

本章将帮助读者理解深度学习是否适用于时间序列预测。将讨论深度学习在时间序列预测中的可解释性和前景。本章将涵盖基本概念，如激活函数，并解释神经网络如何学习。将深入探讨用于时间序列预测的各种深度学习模型，如人工神经网络（ANNs）、卷积神经网络（CNNs）、循环神经网络（RNNs）和长短期记忆网络（LSTMs）。本章将重点理解多层感知机、CNNs、长短期记忆网络（LSTMs）及其用例，并将包括示例代码片段，以更好地理解所有提及的概念。





**第 10 章 Azure 时间序列洞察**：本章将帮助读者理解 Azure 时间序列洞察及其重要性。它探讨了这是一项完全托管的分析、存储和可视化服务，用于在云端管理物联网规模的时间序列数据。本章将进一步讨论面向工业物联网的 Azure 时间序列洞察第二代，涉及各个行业。同时，本章将涵盖诸如使用 Azure 时间序列洞察进行数据探索和可视化异常检测等主题。本章还将深入介绍规划和准备 Azure 时间序列洞察第二代环境的最佳实践。它将包括第一代和第二代之间的比较，探讨它们的功能、关键优势和关键任务。

**第 11 章 AWS Forecast**：本章将帮助读者理解 Amazon Forecast 及其重要性。它将涵盖 Amazon Forecast 的工作原理，深入探讨其功能，并探索时间序列预测原理。本章还将指导读者为 Amazon Forecast 设置权限。它将逐步讲解为 Amazon Forecast 的未来进行导入、构建、评估和清理的过程。本章将讨论算法，然后是为 Amazon Forecast 准备和清理数据的步骤。本章将重点介绍 Amazon Forecast 的最佳实践。

# 下载代码包和彩色图片

请按照以下链接或扫描二维码下载本书的**代码包和图片**：

# [`github.com/ava-orange-education/Ultimate-Enterprise-Data-Analysis-and-Forecasting-using-Python`](https://github.com/ava-orange-education/Ultimate-Enterprise-Data-Analysis-and-Forecasting-using-Python)

![](img/qr.jpg)

本书的代码包和图片也托管在 **[`rebrand.ly/5e9b56`](https://rebrand.ly/5e9b56)**

![](img/qr1.jpg)

如果代码有任何更新，它将在现有的 GitHub 仓库中更新。

# 勘误

我们 **Orange Education Pvt Ltd** 对我们的工作感到无比自豪，并遵循最佳实践以确保我们内容的准确性，为我们的订阅者提供沉浸式的阅读体验。我们的读者是我们的镜子，我们利用他们的反馈来反思并改进在出版过程中可能出现的任何人为错误。为了让我们保持质量并帮助我们联系到任何可能因任何不可预见的错误而遇到困难的读者，请通过以下方式写信给我们：

**errata@orangeava.com**

我们非常感谢您的支持、建议和反馈。

# 你知道吗

你知道吗？Orange Education Pvt Ltd 提供每本出版书籍的电子书版本，提供 PDF 和 ePub 文件？您可以在 [**www.orangeava.com**](http://www.orangeava.com) 升级到电子书版本，作为印刷书客户，您有权获得电子书副本的折扣。请通过以下方式联系我们：**info@orangeava.com** 了解更多信息。

在 **[www.orangeava.com](http://www.orangeava.com)**，您还可以阅读一系列免费技术文章，注册各种免费通讯，并获得 AVA™ 书籍和电子书的独家折扣和优惠。

# 盗版

如果您在互联网上以任何形式发现我们作品的任何非法副本，如果您能向我们提供位置地址或网站名称，我们将不胜感激。请通过 **info@orangeava.com** 联系我们，并提供指向该材料的链接。

# 有兴趣与我们合作撰写吗？

如果您在某个主题上拥有专业知识，并且有兴趣撰写或参与一本书，请通过 **business@orangeava.com** 写信给我们。我们正在致力于帮助开发者和技术专业人士了解全球正在发生的技术进步和创新，并建立一个相信知识最好通过与他人分享和学习来获得的社区。请联系我们，了解我们的受众需求以及您如何参与这场教育改革。我们也欢迎技术专家的想法，并帮助他们为其领域构建学习和发展内容。

# 评论

请留下评论。一旦您阅读并使用了本书，为什么不在您购买它的网站上留下评论呢？潜在的读者可以看到并利用您的公正意见来做出购买决定。我们 Orange Education 很想知道您对我们的产品的看法，我们的作者也可以从您的反馈中学习。谢谢！

有关 Orange Education 的更多信息，请访问 **[www.orangeava.com](http://www.orangeava.com)**。

# 第 1 章

## Python 及其在数据科学和机器学习项目中的关键包简介

### 简介

朋友们，大家好！我希望你们都知道，本书的重点是各种时间序列分析和预测技术及其使用 Python 语言的实现。Python 语言在当前场景下需求量大且功能强大，不仅用于构建 Web 应用程序，还用于实现 AIML 分析和高级分析产品。在深入探讨本书的目标之前，让我带您了解一些构建 TS&F 模型和分析所需的基础 Python 编程语言技能。请注意，在整本书中，我们将“时间序列分析和预测”简称为 TS&F，以便快速参考内容。

本章的主要目标是讨论 Python 及其库的基础知识，特别针对编程新手。

### 结构

在本章中，我们将讨论以下主题：

*   Python 编程语言简介

*   Python 的关键特性

*   Python 编程 IDE 及比较

*   安装 Jupyter notebook

*   Python 库

    *   Pandas

    *   日期和时间数据

    *   NumPy

*   Python 统计库

*   在 Python 中处理各种文件

### Python 编程语言简介

您可以在 Google 上找到多种答案，但我的直接回答是“Python 是一种非常简单、类似英语的通用编程语言”。

它的设计理念是强调代码可读性，通过使用显著的缩进，让任何级别的程序员都能阅读。与 Java 编程语言类似，Python 是一种动态类型、垃圾回收的语言，支持多种编程模式，包括结构化、面向对象、函数式编程等等。这对于所有目的都很好，特别是，它是一种解释型语言，这意味着代码可以在编写后立即执行。

您可能有很多问题，例如“Python 能做什么以及为什么使用 Python？”让我们快速探讨这些要点。

Python 由 Guido van Rossum 创建，并于 1991 年发布。它像其他编程语言一样，被用于 Web 开发、软件开发、数学建模，并且经常用于系统脚本。

### Python 的关键特性

以下是 Python 的关键特性：

*   它可以支持并在多个平台上工作

    *   Windows、Linux、Mac – Web 应用程序、ML 编程

    *   Raspberry Pi – IoT 编程

*   它具有非常简单的语法，类似于英语，因此开发人员可以编写直接且易于理解的代码。

*   与 C、C++ 和 Java 等其他编程语言相比，它需要更少的代码行来完成需求。

*   它提供强大且标准的库，例如 Pandas、NumPy、Scikit-learn 等等。




### Python 编程语言与开发环境

*   它属于解释型语言，这使得调试和执行变得容易。
*   它同时支持面向对象和面向过程的编程，使其具有可移植性和可扩展性。

从 AIML 的角度来看，Python 简单、强大、易于编写和阅读、结构良好且可扩展。

虽然市场上有许多编程语言支持 ML 编程，但 Python 提供了以下模块，这些模块加强了 ML 模型，并能轻松管理任何环境（从开发到生产）中的代码。

*   `NumPy`
*   `Pandas`
*   `SciPy`
*   `Matplotlib`
*   `Scikit-learn`
*   `TensorFlow` 和 `Keras`
*   `PyTorch`

要开发编程脚本，我们需要一个 IDE（集成开发环境）。让我们从当前开发者和从业者非常熟悉的环境开始，使用 Jupyter Notebook 演示他们的 Python 代码。它提供了一种非常简单易懂的方式来逐单元格执行代码并获取输出。这允许开发者确认他们对模块和产品的目标和目的。

让我们简要关注一下安装和使用方面，这非常简单。

以下主题将帮助你学习如何安装 `Anaconda`，它安装了 Python 和一系列对数据科学、机器学习和深度学习有用的辅助包。

### Python 编程 IDE 及比较

在软件行业中，我们使用特定的环境来构建软件，这些环境通常被称为 IDE（集成开发环境）。在这里，我们进行编码、调试、编译、测试等。Python 也不例外。市场上有多种工具可用。

让我分享一下安装 Jupyter Notebook 的步骤，这个 Notebook 在 Azure 环境中以 Azure Data Brick 的名称提供，在 AWS 环境中以 Sage Maker IDE 的名称提供，因此这个 Jupyter Notebook 将帮助你们所有人理解如何在实时场景中编写和执行代码。

尽管我们有其他基于可用性的选项，但以下是一些流行的 Python IDE：

*   Jupyter Notebook
*   PyCharm
*   Spyder
*   Microsoft Visual Studio
*   PyDev

### Jupyter Notebook

如前所述，Jupyter Notebook 是每个人的最爱，也是 AIML 行业中使用最广泛的编辑器之一。它基于浏览器，允许你创建、操作和使用扩展名为 `.ipynb` 的 Notebook 文档。它最适合解释型语言环境。专门针对 AIML 和数据科学产品开发，Jupyter Notebook 是一个完美的选择，所有云环境（Azure、AWS 和 GCP）都在其自己的环境中使用它。如果我们使用 Jupyter Notebook 在本地开发任何东西，那么在云上实施项目将更容易。

其特点如下：

*   支持 Markdown – 这对各种文档目的很有帮助。
*   易于创建和编辑代码 – 一种简单的方式来加载数据并进行操作。
*   适合初学者/从业者构建数据科学/机器学习解决方案。

### PyCharm

`PyCharm` 是另一个用于 Python 编程的著名 IDE。它易于编码、分析和调试，提供出色的图形可视化，并且是一个集成的单元测试器和调试器。它提供了与版本控制系统的集成，这是一个加分项，并支持 Web 开发以及 Django。

其特点如下：

*   智能代码导航和自动代码完成
*   作为“错误高亮”的一部分，具有出色的错误检测和纠正功能
*   强大的调试器
*   分布式开发支持

### Spyder

`Spyder` 代表科学 Python 开发环境。这是另一个开源的、在实验室开发中出色的 IDE，最适合用于构建科学程序、数据科学和 ML 解决方案的 Python 环境。它支持多个平台，包括 Windows、Linux 和 MacOS X。

其特点如下：

*   可自定义的语法高亮功能
*   出色的交互式和执行环境
*   与 `IPython` 控制台高度集成且功能强大
*   自动代码完成功能极大地帮助了开发者
*   在多语言编辑器和自动代码完成模式下表现良好

### 安装 Jupyter Notebook

**对于 Windows**

1.  链接：[`www.anaconda.com/products/distribution`](https://www.anaconda.com/products/distribution)。

    ![](img/Figure-1.1.jpg)

    **图 1.1：** Anaconda 下载 URL

2.  点击 **`Download`** 按钮。

3.  `Anaconda` 将开始下载并可用于安装。

    ![](img/Figure-1.2.jpg)

    **图 1.2：** 可安装的 Anaconda

4.  双击可安装的 `Anaconda`。经过几次简单的点击后，`Anaconda` 将成功安装在你的桌面上。

    ![](img/Figure-1.3.jpg)

    **图 1.3：** 桌面上的 Anaconda

5.  点击 `Anaconda` 图标。

    ![](img/Figure-1.4.jpg)

    **图 1.4：** 桌面上的 Anaconda 加载

    ![](img/Figure-1.5.jpg)

    **图 1.5：** Anaconda Navigator 启动

6.  点击 **`Ok`**。这将带你进入 **`ANACONDA NAVIGATOR`**。

    ![](img/Figure-1.6.jpg)

    **图 1.6：** Anaconda Navigator

7.  在这里你可以找到多个 IDE 选项，例如：

    *   Jupyter Lab
    *   Jupyter Notebook
    *   Spyder

    Jupyter Notebook IDE 是一个受欢迎的选择。

8.  点击 **`Jupyter Notebook`** 下方的 Launch 按钮，并等待浏览器打开。

9.  你将看到三个选项卡 - **`Files`**、**`Running`** 和 **`Cluster`**。让我们关注 **`File`** 选项卡。点击 **`New`**。

    ![](img/Figure-1.7.jpg)

    **图 1.7：** Jupyter 环境（文件夹/结构）– Notebook 选项

10.  你可以看到选项：**`Text File`**、**`Folder`** 和 **`Terminal`**。点击 **`Folder`**。

    ![](img/Figure-1.8.jpg)

    **图 1.8：** Jupyter notebook 环境

11.  点击 **`Rename`** 并给出所需的名称。

    ![](img/Figure-1.9.jpg)

    **图 1.9：** Jupyter notebook 环境（命名文件夹）

12.  你的文件夹已准备就绪。

    ![](img/Figure-1.10.jpg)

    **图 1.10：** Jupyter notebook 环境（文件夹已准备就绪）

13.  点击 **`New`**。从以下菜单中，点击 **`Python 3`**。

    ![](img/Figure-1.11.jpg)

    **图 1.11：** Jupyter notebook 环境（创建新文件）

14.  你的编程新窗口已准备就绪。

    ![](img/Figure-1.12.jpg)

    **图 1.12：** Jupyter notebook 环境（新文件已准备就绪）

### Python 库

现在是时候探索 Python 中的各种库了。每个数据科学家/ML 工程师都应该了解 `Pandas` 和 `NumPy` 的特性及其功能，这些特性支持构建 ML 解决方案。

在我们开始任何 AIML 项目之前，掌握这些库以处理来自多个来源、不同格式的数据非常重要。

你需要将所有必要的数据带到一个地方，并为数据分析和可视化目的进行安排。

### Pandas

我们可以如下定义 `Pandas`：

### Panel + Data = Pandas

![](img/Figure-1.13.jpg)

**图 1.13：** Pandas Logo ()

`Pandas` 具有以下特点：

*   它为数据分析提供了定义良好的数据结构，其功能非常强大。
*   它通过使用类似于 SQL 的简单命令来转换非常复杂的操作。
*   连接、过滤和分组数据只需要最少的努力。
*   它提供了一种组织和执行时间序列功能的方法。
*   索引和重新索引是简单的命令。
*   它允许对数据及其结构进行重塑、排序、聚合和迭代。
*   根据我们的需求，可以轻松地对数据进行切片和切块。



*   命令执行快速且高效。

*   从数据处理的角度来看，它提供了广泛的支持，包括数据操作、缺失数据处理以及用简单的代码行清理数据。

*   它能够高效处理表格数据、有序数据、无序数据和时间序列数据，非常适合处理无标签数据。

下图展示了 Pandas 的突出特性。

![](img/Figure-1.14.jpg)

**图 1.14:** Pandas - 突出特性 (来源: DataScienceCentral.com - 大数据分析新闻)

**Series 和 DataFrame**

首先，让我们理解 Pandas 中的 `Series` 和 `DataFrame`。它们是 Pandas 数据结构中的主要组件。简单来说，`Series` 类似于字典，而合并多个 `Series` 的集合则会得到一个 `DataFrame`。生成的 `DataFrame` 是一个结构化的数据集，可用于进一步分析。

**`Series`**: 它只包含一列和一行，形式为固定长度且数据类型相同的一维数组。我们可以说它本质上是同质的。

**`DataFrame`**: 这是多个 `Series` 的集合，具有多列和相应的行，是固定长度但数据类型不同的二维数组，我们可以说它是异质的。

两者都是矩形表格形式的数据。

**构建 Series**

```python
import pandas as pd
series_dict={1:"C",2:"C++",3:"Java",4:"Python"}
series_obj=pd.Series(series_dict)
series_obj
```

**输出**

```
1         C
2       C++
3      Java
4    Python
dtype: object
```

**构建 DataFrame**

```python
import pandas as pd
Eno=[100, 101,102, 103, 104,105]
Empname=["John","Peter","Julia","Bell","Andrew","Shantha"]
Eno_Series = pd.Series(Eno)
Empname_Series = pd.Series(Empname)
df = {"Eno": Eno_Series, "Empname": Empname_Series }
employee = pd.DataFrame(df)
employee
```

**输出**

![](img/Figure-1.15.jpg)

**图 1.15:** Pandas – series + series = dataframe

让我们快速讨论一下 Pandas 的一些高级特性。如前所述，Pandas 是一个非常强大的库，可以在机器学习生命周期中加速数据预处理。我们可以在 `DataFrame` 中执行以下特性（参考 *图 1.16*），并通过应用简单的代码执行各种数据分析。

![](img/Figure-1.16.jpg)

**图 1.16:** Pandas 的高级特性 (来源: DataScienceCentral.com - 大数据分析新闻)

### 重塑 DataFrame

在数据分析过程中处理数据时，重塑是一个必要的操作。有多种方法可以重塑 `DataFrame`。我们将通过示例逐一介绍。

![](img/Figure-1.17.jpg)

**图 1.17:** Pandas - 重塑 DataFrame 选项 (来源: DataScienceCentral.com - 大数据分析新闻)

```python
import pandas as pd
import numpy as np
#building the Dataframe
IPL_Team = {"IPL Team": ["CSK", "RCB", "KKR", "MI", "SRH",
"PK", "RR", "DC", "CSK", "RCB", "KKR", "MIS", "SRH","PK", "RR", "DC"],
"Year":[2021,2021,2021,2021,2021,2021,2021,2021,2022,2022,2022,2022,2022,2022,2022,2022],
"Points":[23,43,45,65,76,34,23,78,89,76,92,87,50,45,67,89]}
IPL_Team_df = pd.DataFrame(IPL_Team)
print(IPL_Team_df)
```

**输出**

![](img/Figure-1.18.jpg)

**图 1.18:** Pandas - 重塑 DataFrame 输出

*   **Groupby**

    `groupby` 特性用于根据某一列将 `DataFrame` 拆分为多个组。

    ```python
    groups_df = IPL_Team_df.groupby("IPL Team")
    for Team, group in groups_df:
        print("—–{}—–".format(Team))
        print(group)
        print("")
    ```

    ![](img/Figure-1.19.jpg)

    **图 1.19:** Pandas - 重塑 DataFrame 输出 (分组) (来源: DataScienceCentral.com - 大数据分析新闻)

*   **Transpose**

    此特性交换给定 `DataFrame` 的行与列。

    ```python
    IPL_Team__Tran_df=IPL_Team_df.T
    IPL_Team__Tran_df.head(3)
    ```

    ![](img/Figure-1.20.jpg)

    **图 1.20:** 转置输出 (来源: DataScienceCentral.com - 大数据分析新闻)

*   **Stack**

    此特性通过将列压缩为多级索引行来转换 `DataFrame`。

    ```python
    IPL_Team_stack_df = IPL_Team_df.stack()
    IPL_Team_stack_df.head(5)
    ```

    ![](img/Figure-1.21.jpg)

    **图 1.21:** Pandas - 重塑 DataFrame 输出 (Stack)

*   **Unstack**

    此特性类似于 `stack`，它通过将行压缩为列来转换 `DataFrame`。

    ```python
    IPL_Team_stack_df = IPL_Team_df.unstack()
    IPL_Team_stack_df.head(5)
    ```

    ![](img/Figure-1.22.jpg)

    **图 1.22:** Pandas - 重塑 DataFrame 输出 (Unstacking)

    这两个函数是最流行的行与列之间相互转置的函数。

    *   **Pivot** `pivot` 函数用于根据索引中的特定列来重塑 `DataFrame`。

    ```python
    IPL_Team_pivot_df=pd.pivot_table(IPL_Team_df,index =['IPL Team', 'Points'])
    IPL_Team_pivot_df.head(5)
    ```

    ![](img/Figure-1.23.jpg)

    **图 1.23:** Pandas - 重塑 DataFrame 输出 (Pivot)

*   **iMELT**

    它将 `DataFrame` 转换为长格式。它提供了转换方式的灵活性。这允许选择列并将其转换为行，同时保持其他列不变。

    ```python
    IPL_Team_df_melt = IPL_Team_df.melt(id_vars =["IPL Team", "Points"])
    print(IPL_Team_df_melt.head(5))
    ```

    ![](img/Figure-1.24.jpg)

    **图 1.24:** Pandas - 重塑 DataFrame 输出 (MELT)

现在您已经熟悉了所有这些数据透视表操作，让我们继续前进。

### 合并 DataFrame

合并 `DataFrame` 是用于合并不同方面 `DataFrame` 的重要特性之一，如下图所示。

![](img/Figure-1.25.jpg)

**图 1.25:** Pandas - 合并 DataFrame (来源: DataScienceCentral.com - 大数据分析新闻)

*   **Concatenation**

    这是 `DataFrame` 的一个非常简单直接的操作。使用此函数并配合参数，例如将 `ignore_index` 设置为 `True`。

    ```python
    #Dataframe -1
    import pandas as pd
    Eno=[100, 101,102, 103, 104,105]
    Empname= ["John","Peter","Julia","Bell","Andrew","Shantha"]
    Eno_Series = pd.Series(Eno)
    Empname_Series = pd.Series(Empname)
    df = { "Eno": Eno_Series, "Empname": Empname_Series }
    employee1 = pd.DataFrame(df)
    employee1
    ```

    ```python
    #Dataframe -2
    Eno1=[106, 107,108, 109, 110]
    Empname1= ["James", "John", "Philp","David","Donald"]
    Eno_Series1 = pd.Series(Eno1)
    Empname_Series1 = pd.Series(Empname1)
    df = { "Eno": Eno_Series1, "Empname": Empname_Series1 }
    employee2 = pd.DataFrame(df)
    employee2
    ```

    ![](img/Figure-1.26.jpg)

    **图 1.26:** Pandas - 合并 DataFrame (DF1 和 DF2)

*   **Concatenation Operation**

    ```python
    df_concat = pd.concat([employee1, employee2], ignore_index=True)
    df_concat
    ```

    ![](img/Figure-1.27.jpg)

    **图 1.27:** Pandas - 合并 DataFrame (连接后的 DataFrame) (来源: DataScienceCentral.com - 大数据分析新闻)

*   **Concatenation Operations with Key Options**

    ```python
    frames_collection = [employee1,employee2]
    df_concat_keys = pd.concat(frames_collection, keys=["Section-A", "Section-B"])
    df_concat_keys
    ```

    ![](img/Figure-1.28.jpg)

    **图 1.28:** Pandas - 合并 DataFrame - 带键的连接 DataFrame

*   **Merging**

    我们可以通过一个共同的特征/列将两个不同的 `DataFrame` 链接起来进行合并。要实现这一点，我们必须将 `DataFrame` 的名称和共同列作为 `on` 参数传递。

    ```python
    #Dataframe -1
    Eno1=[106, 107,108, 109, 110]
    Empname1= ["James", "John", "Philp","David","Donald"]
    Eno_Series1 = pd.Series(Eno1)
    Empname_Series1 = pd.Series(Empname1)
    df = { "Eno": Eno_Series1, "Empname": Empname_Series1 }
    ```




`employee2 = pd.DataFrame(df)`

`employee2`

`#Dataframe -2`

`Eno1=[106, 107,108, 109, 110]`

`Designation= ["UX Programmer", "Data Architect", "Project Lead","Data Analyst","Business Data Analyst"]`

`Eno_Series1 = pd.Series(Eno1)`

`Designation_Series1 = pd.Series(Designation)`

`df = { "Eno": Eno_Series1, "Designation": Designation_Series1 }`

`Designation_df = pd.DataFrame(df)`

`Designation_df`

![](img/Figure-1.29.jpg)

**图 1.29:** Pandas - 合并 DataFrame（合并前）

`df_merge_columns = pd.merge(employee2, Designation_df, on="Eno")`

`df_merge_columns`

![](img/Figure-1.30.jpg)

**图 1.30:** Pandas - 合并 DataFrame（合并中）

这与 SQL 非常相似。它提供了不同的选项，例如左连接、右连接和外连接，并带有额外的参数 `how="连接类型"`。[连接类型 `outer,inner,left,right`]。现在让我们来试试。

**定义两个数据框**

`df1 = pd.DataFrame({"Eno": [100,101,102,103,104],"Ename": ["James", "John", "Philp","David","Donald"]})`

`df2 = pd.DataFrame({"Eno": [100,101,102,103,105],"Salary": [1000, 1200, 1500, 1750,2000], "Designation": ["UI Developer", "Sr.Business Analyst", "Program Head", "Project Lead","System Manager"]})`

`print(df1,"\n###########################")`

`print(df2)`

![](img/Figure-1.31.jpg)

**图 1.31:** 用于连接的 Pandas 示例 DataFrame。

*   **简单连接**

    这用于使用两个数据框中都存在的公共列来连接两个数据框。

    `df_join = pd.merge(df1, df2, left_on="Eno", right_on="Eno")`

    `df_join`

*   **全外连接**

    `df_outer = pd.merge(df1, df2, on="Eno", how="outer")`

    `df_outer`

*   **左外连接**

    `df_left = pd.merge(df1, df2, on="Eno", how="left")df_left`

*   **右外连接**

    `df_right = pd.merge(df1, df2, on="Eno", how="right")df_right`

*   **内连接**

    `df_inner = pd.merge(df1, df2, on="Eno", how="inner")df_inner`

![](img/Figure-1.32.jpg)

**图 1.32:** 使用不同连接方式的 Pandas 示例 DataFrame

**注意**：我们也可以通过指定关键字 `right_on` 或 `left_on` 列来合并数据框。

**连接**

我们还有其他简单的选项来连接数据框。`join()` 将对索引执行左连接。

`df1 = pd.DataFrame({"Eno": [100,101,102,103,104],"Ename": ["James", "John", "Philp","David","Donald"]},`

`index = ["0", "1", "2", "3","4"])`

`df2 = pd.DataFrame({"Salary": [1000, 1200, 1500, 1750,5000],"Designation": ["UI Developer", "Sr.Business Analyst", "Program Head", "Project Lead","Data Architect"]},`

`index = ["0", "1", "2", "3","4"])`

`df1.join(df2)`

![](img/Figure-1.33.jpg)

**图 1.33:** 使用不同连接方式的 Pandas 示例 DataFrame（使用索引）

### 处理分类数据

分类变量是一组可以轻松标记并具有一组可能值的值。它们可以是数值型或字符串型。例如，位置、职位、等级、年龄、性别以及许多其他列。

我们可以进一步将分类数据分为有序数据、名义数据和连续数据。

*   **有序数据**：它具有适当的内在顺序，例如等级和职位。

*   **名义数据**：这里没有内在顺序。

*   **连续数据**：它由具有特定边界的无限数量的值组成，可以是数值、日期或时间数据类型。

![](img/Figure-1.34.jpg)

**图 1.34:** 分类数据类型。（来源：DataScienceCentral.com - 大数据分析新闻）

### 编码

在处理分类数据时，将分类数据转换为数值数据是一个不可避免且必不可少的活动。

我们有以下编码技术：

*   独热编码

*   有序编码

*   虚拟编码

*   标签编码

*   目标编码

*   均值编码

*   **独热编码：** 在特征工程中，将给定数据转换为有意义的形式对于解释数据和使数据更加透明至关重要。这涉及为分类特征的每个级别创建一个新变量。在这里，可以根据预期值的存在与否，将类别映射为 0 或 1 的二进制变量。

    ![](img/Figure-1.35.jpg)

    **图 1.35:** 分类数据编码

    （独热编码）（来源：DataScienceCentral.com - 大数据分析新闻）

    `data=pd.DataFrame({"City":["Chennai","Bangalore","Delhi","Mumbai","Bangalore","Delhi","Chennai","Mumbai","Kolkata","Cochin"]})`

    `data`

    `#创建独热编码对象`

    `import category_encoders as ce`

    `encoder=ce.OneHotEncoder(cols="City",handle_unknown="return_nan",return_df=True,use_cat_names=True)`

    `data_encoded = encoder.fit_transform(data)`

    `data_encoded`

    ![](img/Figure-1.36.jpg)

    **图 1.36:** 分类数据编码（独热编码）– 输出

*   **虚拟编码：** 这与独热编码非常相似。如上所述，分类变量被转换为等效的二进制值，作为单独的列，也称为虚拟变量。它是独热编码技术的改进版本。简单来说，它使用 N-1 个特征来表示数据集中的 N 个类别。

## 日期和时间数据

本书主要关注时间序列分析。在深入探讨之前，让我们先处理日期和时间数据。我们可以使用 Pandas 包附带的专用日期时间库作为日期时间对象。

**Python 日期时间类**

*   **datetime**：用于以年、月、日、小时、秒和微秒为单位操作日期和时间

*   **date**：用于操作日期（年、月、日）

*   **time**：用于操作时间 –（时、分、秒、毫秒）

*   **Timedelta**：测量日期和时间

*   **tzinfo**：处理时区

![](img/Figure-1.37.jpg)

**图 1.37:** Pandas - 日期和时间功能（来源：DataScienceCentral.com - 大数据分析新闻）

**日期和时间格式**

| %a | 星期的缩写 | Mon, Tue, Wed, Thu, Fri |
| %A | 星期的全称 | Monday and Tuesday |
| %d | 月份中的日期 | 01-31 |
| %b | 月份的缩写 | Feb |
| %B | 月份的全称 | February |
| %y | 年份的缩写 | 23 |
| %Y | 年份的全称 | 2023 |
| %H | 小时 | 00-23 |
| %M | 分钟 | 0-59 |
| %S | 秒 | 0-59 |
| %Z | 时区 | CST |

**表 1.1:** Pandas - 日期和时间功能

`import pandas as pd`

`date=pd.to_datetime("16th December,2004")`

`date`

**输出**

`Timestamp('2004-12-16 00:00:00')`

`import datetime`

`x = datetime.datetime.now()`

`print(x)`

**输出**

`2023-03-05 21:09:34.896421`

`import datetime`

`x = datetime.datetime.now()`

`print(x.year)`

`print(x.strftime("%a"))`

`print(x.strftime("%A"))`

`print(x.strftime("%d"))`

`print(x.strftime("%b"))`

`print(x.strftime("%B"))`

`print(x.strftime("%y"))`

`print(x.strftime("%Y"))`

`print(x.strftime("%H"))`

`print(x.strftime("%M"))`

`print(x.strftime("%S"))`

`print(x.strftime("%Z"))`

**输出**

`2023`

`Sun`

`Sunday`

`05`

`Mar`

`March`

`23`

`2023`

`22`

`08`

`37`

### 转换数据类型

数据转换是任何编程语言中的常见做法，Python 也不例外。它提供了各种转换函数，用于将一种数据类型转换为另一种数据类型。

**Python 中的类型转换**

以下是 Python 中的类型转换：

*   **显式类型转换**：开发人员必须在开发过程中根据需求编写代码来更改数据类型。

*   **隐式类型转换**：Python 可以自动转换数据类型，无需任何手动干预。

**显式类型转换**

```python
### Python 中的类型转换
strA = "2022" #字符串类型
### 打印转换为整数的字符串值
intA = int(strA,10)
print ("转换为整数 : ", intA)
```




### 打印字符串转换为浮点数

```python
floatA = float(strA)
print("into float : ", floatA)
```

**输出**

```
Into integer : 2022
into float : 2022.0
```

### Python 中的类型转换

```python
### 初始化字符串
strA = "Python"
ListA = list(strA)
print("Converting string to list :", (ListA))
tupleA = tuple(strA)
print("Converting string to list :", (tupleA))
```

**输出**

```
Converting string to list : ['P', 'y', 't', 'h', 'o', 'n']
Converting string to list : ('P', 'y', 't', 'h', 'o', 'n')
```

其他一些函数包括：

`dict()`：用于将元组转换为字典。

`str()`：用于将整数转换为字符串。

#### 隐式类型转换

```python
a = 100
print("a is of type:", type(a))
b = 100.6
print("b is of type:", type(b))
c = a + b
print(c)
print("c is of type:", type(c))
```

**输出**

```
a is of type: <class 'int'>
b is of type: <class 'float'>
200.6
c is of type: <class 'float'>
```

### NumPy

![](img/Figure-1.38.jpg)

**图 1.38：** NumPy 标志（来源：DataScienceCentral.com - 大数据分析与新闻）

继 Pandas 之后，NumPy 是一个强大的包，用于快速操作，这对于处理涉及大量数值数据的科学应用中的数据结构和各种算法是必需的。

以下是 NumPy 的特点：

*   NumPy 的数组只是一个名为 `ndarray` 的对象，它支持多维数组操作。

*   NumPy 允许我们以快速的处理能力重塑、切片和分割任何大小的数组。

*   它执行各种数值函数、三角函数（如 `sin`、`cos`、`tan`、`mean`、`median` 等）以及复杂的数学实现。

*   它为线性代数、统计学、概率论、傅里叶变换、拉普拉斯变换等提供了出色的支持。

*   NumPy 与 Python 环境中的其他包（如 SciPy 和 Matplotlib）紧密合作。

#### NumPy 的能力

NumPy 的能力如下图所示。让我们逐一讨论。

![](img/Figure-1.39.jpg)

**图 1.39：** Pandas - 日期和时间能力（来源：DataScienceCentral.com - 大数据分析与新闻）

#### 数组中的维度

##### 一维

```python
import numpy as np
print("1-D")
a = np.array([200, 400, 600, 800, 1000])
print(a)
```

**输出**

```
1-D
[ 200 400 600 800 1000]
```

```python
print("n-D")
a = np.array([[500, 1000], [2000, 4000]])
print(a)
```

**输出**

```
n-D
[[ 500 1000]
 [2000 4000]]
```

##### 维度数量

###### 查找给定数组的维度

```python
x = np.array(1)
y = np.array([5, 10, 15, 20, 25])
z = np.array([[2, 4, 6], [8, 16, 32]])
print("No of Dimension(s):", x.ndim)
print("No of Dimension(s):", y.ndim)
print("No of Dimension(s):", z.ndim)
```

**输出**

```
No of Dimension(s): 0
No of Dimension(s): 1
No of Dimension(s): 2
```

###### 查找数组的类型

```python
arr = np.array([10, 20, 30, 40, 50])
print(arr)
print(type(arr))
```

**输出**

```
[10 20 30 40 50]
<class 'numpy.ndarray'>
```

###### 通过指定索引值访问数组元素

```python
arr = np.array([10, 20, 30, 40, 50])
print(arr[0])
```

**输出**

```
10
```

```python
print(arr[3])
```

**输出**

```
40
```

###### 通过指定索引范围切片数组元素

```python
import numpy as np
arr = np.array([101, 201, 301, 401, 501, 601, 701])
print(arr[1:4])
```

**输出**

```
[201 301 401]
```

#### NumPy 特有的数据类型对象

NumPy 有其自己的内置数据类型。

![](img/Figure-1.40.jpg)

**图 1.40：** NumPy 能力（内置数据类型）（来源）

#### 查找 ndarray 的形状和重塑

##### a. 数组的形状

数组有一个返回数组维度的属性。

```python
import numpy as np
a = np.array([[4, 8, 12], [5, 10, 15], [20, 25, 30], [30, 35, 40]])
print("Shape of the array:", a.shape)
a = np.array([[10, 20, 30, 40], [30, 40, 50, 60], [40, 45, 50, 50]])
print("Shape of the array:", a.shape)
```

**输出**

```
Shape of the array: (4, 3)
Shape of the array: (3, 4)
```

##### b. 重塑数组

你可以通过简单的步骤轻松调整数组大小。

```python
import numpy as np
a = np.array([[5, 10, 15], [40, 50, 60]])
b = a.reshape(3, 2)
print("Array a(Actual shape):\n", a)
print("Shape of the array:\n", a.shape)
print("Array b(After reshape):\n", b)
print("After Re-shape of the array:\n", b.shape)
```

**输出**

```
Array a(Actual shape):
[[ 5 10 15]
 [40 50 60]]
Shape of the array:
(2, 3)
Array b(After reshape):
[[ 5 10]
 [15 40]
 [50 60]]
After Re-shape of the array:
(3, 2)
```

#### 将列表和元组转换为 ndarray

##### (a) 列表转换为数组

```python
import numpy as np
x = [5, 10, 15]
print("As-List:", x)
a = np.asarray(x)
print("As-Array:", a)
```

**输出**

```
As-List: [5, 10, 15]
As-Array: [ 5 10 15]
```

##### (b) 元组转换为数组

```python
import numpy as np
x = (2, 4, 6)
print("Tuple:", x)
a = np.asarray(x)
print("As Array:", a)
```

**输出**

```
Tuple: (2, 4, 6)
As Array: [2 4 6]
```

#### 数组连接与分割

##### (a) 连接数组

使用 `concatenate` 函数，我们可以将两个或多个数组连接成一个数组。

```python
import numpy as np
arr1 = np.array([100, 200, 300])
arr2 = np.array([400, 500, 600])
print(arr1)
print(arr2)
arr = np.concatenate((arr1, arr2))
print("Concatenated Array :", arr)
```

**输出**

```
[100 200 300]
[400 500 600]
Concatenated Array : [100 200 300 400 500 600]
```

##### (b) 分割数组

我们可以使用 `split()` 函数将数组分割成小数组。

```python
import numpy as np
arr = np.array([20, 25, 30, 35, 40, 45, 50, 55])
print("Actual Array:", arr)
newarr = np.array_split(arr, 4)
print("Splitting into 4")
print("Split:", newarr)
```

**输出**

```
Actual Array: [20 25 30 35 40 45 50 55]
Splitting into 4
Split: [array([20, 25]), array([30, 35]), array([40, 45]), array([50, 55])]
```

#### 使用范围创建数组

– 起始值、停止值、步长值

```python
import numpy as np
x = np.arange(1000, 2000, 100)
print(x)
```

**输出**

```
[1000 1100 1200 1300 1400 1500 1600 1700 1800 1900]
```

#### 数组乘法

我们可以执行行数和列数相等的简单乘法。这被称为广播。

*   数组形状相同

*   数组维度和长度相同

```python
a = np.array([1, 2, 3, 4])
b = np.array([2, 2, 2, 2])
print(a)
print(b)
c = a * b
print("Array Multiplication\n")
print(c)
```

**输出**

```
[1 2 3 4]
[2 2 2 2]
Array Multiplication
[2 4 6 8]
```

#### NumPy – 数学函数

NumPy 支持大多数数学运算，使我们更容易处理数字。它们包括：

*   算术运算

*   统计函数

*   三角函数

*   线性代数

##### 算术运算

在这些运算期间，数组应具有相同的形状/大小，并符合数组广播规则。

```python
a = np.array([4, 8, 12])
b = np.array([5, 5, 5])
print("Array-A:", a)
print("Array-B:", b)
print("A+B of arrays:", np.add(a, b))
print("A-B of arrays:", np.subtract(a, b))
print("A*B of arrays:", np.multiply(a, b))
print("A/B of arrays:", np.divide(a, b))
```

**输出**

```
Array-A: [ 4 8 12]
Array-B: [5 5 5]
A+B of arrays: [ 9 13 17]
A-B of arrays: [-1 3 7]
A*B of arrays: [20 40 60]
A/B of arrays: [0.8 1.6 2.4]
```

##### 统计函数

NumPy 支持以下统计函数：

*   `最小值`

*   `最大值`

*   `百分位数`

*   `标准差`

*   `方差`

```python
import numpy as np
a = np.array([[10, 15, 20], [4, 8, 12], [5, 15, 20]])
print("Given array is:")
print("----------------------")
print(a)
print("Maximum :", np.amax(a))
print("Minimum :", np.amin(a))
print("Standard Deviation :", np.std(a))
print("Variance :", np.var(a))
print("Percentile :", np.percentile(a, 4))
print("----------------------")
```

**输出**

```
Given array is:
----------------------
[[10 15 20]
```



### NumPy 功能与 Python 统计库

#### NumPy 基础

`[ 4 8 12]`

`[ 5 15 20]]`

`Maximum : 20`

`Minimum : 4`

`Standard Deviation : 5.566655577722377`

`Variance : 30.98765432098765Percentile : 4.32`

#### 线性代数

NumPy 包通过 `numpy.linalg` 库提供线性代数函数，例如矩阵和向量乘积、矩阵特征值、求解方程和矩阵求逆。让我们看几个示例。

```python
import numpy.matlib
import numpy as np
import numpy.linalg as npla

a = np.array([[5,10],[15,20]])
b = np.array([[3,6],[9,12]])

print("Matrix and vector products")
print("****************************")
print ("Dot Operation:", np.dot(a,b))
print("*****************************************")
print ("vdot :",np.vdot(a,b))
print("**************************")
print("Matrix eigenvalues")
print(npla.linalg.eig(a))
print("*****************************************")
print(npla.linalg.eigvals(a))
print("*****************************************")
print("Solving equations and inverting matrices")
print(npla.linalg.solve(a, b))
print("*****************************************")
print(npla.linalg.inv(a))
```

##### 输出

```
Matrix and vector products
****************************
Dot Operation: [[105 150]
 [225 330]]
*****************************************
vdot : 450
**************************
Matrix eigenvalues
(array([-1.86140662, 26.86140662]), array([[-0.82456484, -0.41597356],
       [ 0.56576746, -0.90937671]]))
*****************************************
[-1.86140662 26.86140662]
*****************************************
Solving equations and inverting matrices
[[6.00000000e-01 1.77635684e-16]
 [4.99600361e-17 6.00000000e-01]]
*****************************************
[[-0.4  0.2]
 [ 0.3 -0.1]]
```

#### NumPy 与 Matplotlib

为了创建各种图表，NumPy 与 Matplotlib 库协同工作，允许我们创建有趣的作品。

### 折线图

```python
import numpy as np
from matplotlib import pyplot as plt

x = np.arrange(1,11)
#simple linear equation
y = 5 * x + 2

plt.title("Matplotlib demo")
plt.xlabel("height")
plt.ylabel("weight")
plt.plot(x,y)
plt.show()
```

##### 输出

![](img/Figure-1.41.jpg)

**图 1.41:** NumPy 功能（折线图）

##### 正弦波形图

```python
import numpy as np
import matplotlib.pyplot as plt

x = np.arrange(0, 6 * np.pi, 0.5)
y = np.sin(x)

plt.title("Sine Wave Form")
plt.plot(x, y)
plt.show()
```

##### 输出

![](img/Figure-1.42.jpg)

**图 1.42:** NumPy 功能（正弦波形）

##### 柱状图

```python
from matplotlib import pyplot as plt

x = [15,25,30]
y = [20,25,35]
x2 = [9,5,16]
y2 = [5,10,6]

plt.bar(x, y, align = "center")
plt.bar(x2, y2, align = "center")
plt.ylabel("Performance")
plt.xlabel("Slots")
plt.show()
```

##### 输出

![](img/Figure-1.43.jpg)

**图 1.43:** NumPy 功能（柱状图）

##### 字符串数组操作

NumPy 库提供各种字符串函数来处理字符串值。

![](img/Figure-1.44.jpg)

**图 1.44:** NumPy 功能（字符串函数）

（来源：DataScienceCentral.com - 大数据分析新闻）

```python
import numpy as np

print("Capitalize (Welcome to Python):",np.char.capitalize("Welcome to Python"))
print("Title (Welcome to Python):",np.char.title("Welcome to Python"))
print("Lower (PYTHON):",np.char.lower(["PYTHON"]))
print("Upper (python):",np.char.upper("python"))
print("Split (hello how are you?):",np.char.split ("hello how are you?"))
print("Split (Python,Pandas,NumPy):",np.char.split ("Python,Pandas,NumPy", sep = ","))
print("Strip (welcome watts):",np.char.strip("welcome watts","w"))
print("Join (dmy):",np.char.join(":","dmy"))
print("Join (dmy):",np.char.join([":","-"],["dmy","ymd"]))
print("Replace Python is a programming language:", np.char.replace ("Python is a programming language","programming","powerful is programming"))
print("Concatenate two strings Hello,Mr.Babu:",np.char.add (["Hello"],["Mr.Babu"]))
print("Concatenation example [Hello, Hi],[ Shantha, Babu]:",np.char.add(["Hello", "Hi"],[" Shantha ", " Babu"]))
```

##### 输出

```
Capitalize (Welcome to Python): Welcome to python
Title (Welcome to Python): Welcome To Python
Lower (PYTHON): ['python']
Upper (python): PYTHON
Split (hello how are you?): ['hello', 'how', 'are', 'you?']
Split (Python,Pandas,NumPy): ['Python', 'Pandas', 'NumPy']
Strip (welcome watts): elcome watts
Join (dmy): d:m:y
Join (dmy): ['d:m:y' 'y-m-d']
Replace Python is a programming language: Python is a powerful programming language
Concatenate two strings Hello,Mr.Babu: ['HelloMr.Babu']
Concatenation example [Hello, Hi],[ Shantha, Babu]: ['Hello Shantha ' 'Hi Babu']
```

NumPy 还有更多功能。我们已经学习了在数据科学和机器学习项目特定实现中处理数据集时最常用的功能。

### Python 统计库

Python 编程语言通过特定的统计库为统计提供了广泛的支持，这些库将支持您处理数据。由于数据科学和机器学习产品需要更多的数学支持来证明各种问题陈述，这个特定的库广泛支持解决统计问题。

让我们了解一些关于统计的高级需求。

*   **总体**：在统计术语中，总体是指选择和检查总体中可计数子集的过程，这些子集是分析感兴趣的。

*   **样本**：简单来说，这是总体的一个子集。

*   **异常值**：它是从大多数数据总体中脱颖而出的数据点，简单来说，就是“*异类*”。

上述是统计的定量方法，这意味着它可以通过数字汇总的数据表示，有时通过图表、分布曲线、图形和其他图表表示。

*   关于集中趋势度量，我们都熟悉以下基本统计计算：

    *   均值

        *   加权均值

        *   几何均值

        *   调和均值

    *   中位数

    *   众数

让我们在这里尝试几个。

```python
_list = [15,20,50,16,10,25,60,70,20,60,35,51,50]

#mean
x = statistics.mean(_list)
print("mean :",x)
print("*****************************************")

#median
y = statistics.median(example_list)
print("median :",y)
print("*****************************************")

#mode
z = statistics.mode(example_list)
print("mode :",z)
print("*****************************************")

#stdev
a = statistics.stdev(example_list)
print("stdev :",a)
print("*****************************************")

#variance
b = statistics.variance(example_list)
print("variance :",b)
```

##### 输出

```
mean : 37.07692307692308
*****************************************
median : 35
*****************************************
mode : 20
*****************************************
stdev : 20.536396707884023
*****************************************
variance : 421.7435897435897
```

还有更多高级概念，我们将在后续章节中讨论。

### Python 中处理各种文件

与其他语言（如 C、C++ 和 Java）相比，Python 具有出色的文件处理技术。这个过程非常简单。我们将在这里讨论其中几个。

Python 中的文件处理包括三个步骤：**`打开、写入/读取`** 和 **`关闭`**。



### Python 文件操作与数据分析

#### 文件操作基础

`open()`函数：如果您熟悉其他编程语言中的文件操作，这很简单。对于新手来说，也不难理解。在执行文件操作之前，我们必须通过传递文件位置的路径来打开特定文件。借助`open()`，您可以打开文件并进行后续操作。

##### 语法

```
fp = open(filename, mode)
f.write(<<content>>)
f.read()
f.close()
```

`filename`：包含文件扩展名的文件路径。

Python 文件操作模式：

*   `r` - 用于读取操作
*   `w` - 用于写入操作
    *   如果文件不存在，则创建一个新文件
    *   如果文件已存在且包含数据，则会被覆盖
*   `a` - 用于追加到现有文件，不会覆盖现有数据
*   `r+` 和 `w+` - 用于在文件中同时执行读写操作，之前的数据（如果有）将被覆盖
*   `a+` - 用于现有文件以追加和读取数据

##### 打开、写入、读取和追加

```python
import pandas as pd
f= open("sample.txt","w+")
f.write("Welcome to Python\n")
f.write("*****************Pandas*****************\n")
f.write("Provides data structures of high-level and a wide variety of tools for analysis\n")
f.write("Ability to translate complex operations with data using one or two commands.\n")
f.write("Methods for grouping, combining data, and filtering, as well as time-series functionality.\n")
f.write("Re-indexing, Iteration, Sorting, Aggregations, Concatenations and Visualizations")
f.close()
f=open("sample.txt", "r")
contents =f.read()
print(contents)
```

**输出**

```
Welcome to Python
*****************Pandas*****************
Provides data structures of high-level and a wide variety of tools for analysis
Ability to translate complex operations with data using one or two commands.
Methods for grouping, combining data, and filtering, as well as time-series functionality.
Re-indexing, Iteration, Sorting, Aggregations, Concatenations and Visualizations
```

```python
f.close()
f=open("sample.txt", "a+")
f.write("\n*****************Pandas - Append *****************\n")
f.close()
f=open("sample.txt", "r")
contents =f.read()
print(contents)
```

**输出**

```
Welcome to Python
*****************Pandas*****************
Provides data structures of high-level and a wide variety of tools for analysis
Ability to translate complex operations with data using one or two commands.
Methods for grouping, combining data, and filtering, as well as time-series functionality.
Re-indexing, Iteration, Sorting, Aggregation, Concatenation and Visualizations
*****************Pandas - Append *****************
```

##### 其他文件处理方法

使用`with open(…)`选项使得使用 Python 语言读写文件数据变得简单直接。

```python
with open("sample.txt", 'a+') as f:
    data = '\n some data to be written on the file.'
    f.write(data)
    f.close()
with open('sample.txt', 'r') as f:
    data = f.read()
    data
```

**输出**

```
'Welcome to Python\n*****************Pandas*****************\nProvides data structures of high-level and a wide variety of tools for analysis\nAbility to translate complex operations with data using one or two commands.\nMethods for grouping, combining data, and filtering, as well as time-series functionality.\nRe-indexing, Iteration, Sorting, Aggregation, Concatenation and Visualizations\n*****************Pandas - Append *****************\n\n some data to be written to the file'
```

##### 读取不同格式的文件

*   CSV（逗号分隔值）
    ```python
    df = pd.read_csv("/Project/Product_details.csv")
    ```
*   XLSX
    ```python
    df = pd.read_excel("/Project/train.xlsx", sheetname = "Product_details")
    ```
*   纯文本（txt）
    ```python
    f = open("test.txt", "r")
    ```
*   JSON
    ```python
    df = pd.read_json("/Project/Product_details.json")
    ```
*   XML
    ```python
    import xml.etree.ElementTree as xmlFile
    tree = xmlFile.parse("/Project/Product_details.xml")
    ```
*   HTML
*   图像及更多格式

### 结论

在本章中，我们从零开始讨论了 Python 编程的各个方面，包括 Python 编程语言及其重要特性。我们还了解了市场上可用的各种 IDE 及其功能和优势。我们提供了 Anaconda 的详细安装步骤，并学习了环境的探索。

然后我们转向主要的 Python 库，如 Pandas、NumPy 和 Statsmodel，通过广泛且独特的编码和输出示例来更好地理解每个子主题。我们还涵盖了文件处理。

本章将为初学者和从业者理解 Python 编程奠定坚实的基础。在下一章中，我们将讨论使用 Python 进行数据分析和高级数据分析。我们还将涉及时间序列和数据准备，并提供**EDA**（探索性数据分析）的详细研究。

### 要点回顾

在本章中，重要的是要记住一些在整个本书中都很方便和有用的事情。

如前所述，“*Python 是一种非常简单、通用的编程语言*”。因此，对于一个优秀的程序员来说，编写和理解代码不应该是一件大事。此外，完成复杂需求所需的代码行数会更少，这在我们对 TS&F 的详细研究中已经看到。它提供了强大且标准的库，如 Pandas、NumPy 和 Scikit-learn。

### Pandas

*   它为数据分析提供了定义良好的数据结构。
*   它通过使用简单的命令（如 SQL）来转换非常复杂的操作。
*   它提供数据的索引、重新索引、重塑、排序、聚合和迭代。
*   这允许根据我们的需求对数据进行切片和切块。

### NumPy

*   它支持多维数组操作。
*   我们可以重塑、切片和切块任何大小的数组，并具有快速处理能力。
*   我们可以执行各种数值函数、三角函数、线性代数、统计学、概率论、傅里叶变换、拉普拉斯变换等等。

# 第 2 章

## 用于时间序列数据分析的 Python

### 引言

在上一章中，我们讨论了 Python 编程的各个方面及其重要特性。我们涵盖了主要的 Python 库，包括 Pandas、NumPy 和 Statsmodel，并提供了广泛且独特的示例。本章将详细讨论**数据分析**以及 Python 编程。然后我们将转向**时间序列数据准备、管理及其特性**。重点将特别放在时间序列分析中的数据修复方面，包括数据清洗、准备、整理和数据可视化。我们将发现数据挖掘在时间序列分析中的范围。理解统计学对于分析以及与时间序列和预测分析的连接至关重要。此外，我们还将探讨探索性数据分析（EDA）在时间序列中的范围，并附有经典示例。

### 结构

在本章中，我们将讨论以下主题：

*   数据分析及其好处
*   Python - 数据分析的最佳选择
*   数据准备和管理
*   数据修复技术
    *   清洗/净化
    *   整理
*   时间序列分析中的数据可视化
*   探索性数据分析

### 数据分析及其好处



数据分析是一套流程分析，使企业能够从其业务领域中各种上游应用程序提取的数据中获得实时洞察。在数据分析过程中，数据分析师处理数据，并通过应用业务规则将其转化为有意义的形式。数据分析的结果将根据客户的需求和要求，通过从数据中提取洞察，以以下格式呈现：

*   带有/不带有自定义计算的表格格式

*   带有/不带有自定义计算的丰富可视化

此过程并非对任何给定数据源的数据进行简单的呈现。我们将在本章后续部分详细探讨涉及的过程和步骤。

通常，结果将涉及业务的性质、其绩效以及应对未来挑战的解决方案。结果会因业务类型及其流程而异。一些领域示例包括`制造业`、`零售业`、`消费品`、`保险业`、`银行业`、`金融业`等。

**注意**：数据分析帮助企业协同工作以获得更好的解决方案。主要目标是分析历史数据中的业务绩效，并改进未来的业务流程和发现新机遇。

### 益处

以下是数据分析的主要益处：

*   有助于整体业务绩效，并从历史数据中理解过去的成功和失败路径。

*   为组织提供有价值的建议和指导，以做出更好的决策并改进战略计划。

*   帮助基于产品的组织改进其个性化产品在市场上的质量和服务。

*   改善客户行为并提高工作效率

![](img/Figure-2.1.jpg)

**图 2.1：** 数据分析的益处

**注意：数据分析与数据解析的区别**

直接的回答是两者非常相似，差异很小。

*   **数据分析**是一个涉及数据收集、处理和验证以发现洞察的过程。

*   **数据解析**则进一步利用数据分析的结果，**使用商业智能工具（Power BI、Tableau 等）**做出有价值的商业决策。

### 高级分析

高级分析也涉及一系列流程，从数据收集、应用数据分析技术，到根据问题陈述构建预测、分类和聚类模型的算法。企业使用这些策略来改进其决策过程并制定未来战略。我们将从*第 5 章，探索时间序列分析与预测的各个方面*开始，从**TS&F**的角度来讨论这一点。

### Python - 数据分析的最佳选择

在*第 1 章，Python 及其在 DS 和 ML 项目中的关键包简介*中，我们讨论了各种 Python 包和经典示例。现在，让我们借助 Python 生态系统中特定的面向数据的库，讨论为什么 Python 是数据分析的最佳选择。

![](img/Figure-2.2.jpg)

**图 2.2：** Python 生态系统

Python 是最流行的解释型编程语言之一，主要用于 Web 开发和脚本编写。因此，它也被称为**脚本语言**。在过去十年中，Python 社区在 Python 的新版本中构建了众多库，涵盖了更广泛的数学和科学计算方面。特别是，Python 中构建了强大的算法来支持数据科学、机器学习、深度学习和 AI 子集。

Python 完全支持 AIML 生命周期中的所有主要组，如下所示：

*   源数据识别（提供者）

*   数据准备

*   数据转换

*   建模与计算

*   呈现（消费者）

## 时间序列数据

在开始探索时间序列和数据管理之前，让我们先了解 Python 中的数据类型。Python 提供了一系列内置数据类型，称为**标量类型**，包括`int`、`float`、`str`、`bytes`、`bool`、`date-time`和`none`。由于本书的范围严格限定在**日期和时间**，我们将首先专注于理解日期和时间数据类型，然后深入探讨时间序列数据及其管理。

Python 的`datetime`内置类型提供以下数据类型：

*   `Datetime`

*   `Date`

*   `Time`

在 Python 中处理日期和时间：

```python
from datetime import datetime, date, time

my_dt=datetime(2023,3,30,10,10,10)

print(my_dt)

print(“Date components”)

print(“**********************”)

print(“Day:”,my_dt.day)

print(“Month:”,my_dt.month)

print(“Year:”,my_dt.year)

print(“Time components”)

print(“**********************”)

print(“Hour:”,my_dt.hour)

print(“Minutes:”,my_dt.minute)

print(“Seconds:”,my_dt.second)

print(“**********************”)

print(“Date:”,my_dt.date())

print(“Day:”,my_dt.strftime(“%d/%m/%Y”))

print(“Day:”,datetime.strptime(“20230330”,”%Y%m%d”))
```

**输出**

```
Date components

**********************

Day: 30

Month: 3

Year: 2023

Time components

**********************

Hour: 10

Minutes: 10

Seconds: 10

**********************

Date: 2023-03-30

Day: 30/03/2023

Day: 2023-03-30 00:00:00
```

### 时间序列数据管理

让我们从行业角度来理解时间序列数据及其管理。时间序列数据是收集带时间戳数据的过程，这些数据根据时间段进行查询和索引。

这些数据点是从来源在固定间隔期内获得的顺序量，用于跟踪一段时间内的变化。你可以通过在图表上绘制点来表示这一点，其中一个轴代表时间。

时间序列数据在所有领域都可观察到，并且随着每一纳秒的过去而急剧增加。各行各业的众多 Web 应用程序通过手动方式或通过制造仪器、传感器设备（IoT）和信号系统生成数据。这些数据以时间序列数据的形式，连同时间戳一起，持续传输或发送到 PaaS 架构的落地层。

时间序列分析的示例包括：

*   天气与预报

    *   降雨量测量

    *   温度读数

    *   空气污染水平

    *   风速

*   医疗保健

    *   心率监测

    *   脑部监测

    *   血压追踪

    *   体重追踪

    *   胆固醇测量

*   股票、销售与营销

    *   年度零售销售额

    *   季度销售额

    *   股票价格

    *   自动化股票交易

*   制造业

    *   异常检测

    *   行业预测

    *   生产率

    *   设备效率

*   媒体与娱乐

    *   月度订阅者

    *   最常观看的电影

    *   网络剧集评分

*   银行与金融服务

    *   利率

    *   国内生产总值增长率

    *   用于欺诈检测的异常检测

![](img/Figure-2.3.jpg)

**图 2.3：** 时间序列分析示例

时间序列数据可以用不同的时间戳来衡量，范围从秒和分钟到年度。数据可以是规则间隔的，也可以是不规则的。

下表显示了一些时间序列 - 时间戳示例。

| **按周期衡量的数据** | **数据来源** |
| :--- | :--- |
| 秒和分钟 | 基于传感器的设备 |
| 每小时 | 制造单元的班次时间登记表 |
| 每日 | 黄金/燃料价格 |
| 每周 | 员工工时表 |
| 每月 | 水和电的消耗量 |
| 每季度 | 组织/学生成绩 |
| 每半年 | 组织/学生成绩 |



| 年度 | 组织级利润与收入 |

**表 2.1：** 时间序列样本

### 数据生命周期管理（DLM）

让我们来理解针对规则间隔或不规则数据集的数据生命周期管理。

我们知道，时间序列数据是纯粹的时间依赖型数据，并且在不同的时间线上具有持续性。它以规则间隔增长，并且是基于事件驱动的。我们将在*第 3 章，时间序列分析及其组成部分*中更详细地讨论这一点。

关于时间序列数据的数据生命周期管理与应用管理不同，因为数据以各种时间框架流入数据平台。时间序列数据高度复杂。时间序列数据在短短几秒内就能生成数百万个数据点。

获取数据、摄入数据、转换数据、存储数据以及提供数据以提取洞察并采取可操作信息的过程是持续不断的。随后是数据归档和数据删除。毫无疑问，数据管理生命周期应包括数据保护和数据治理功能。详细过程超出了本书的范围，让我们来了解一下这个生命周期的概览。

![](img/Figure-2.4.jpg)

**图 2.4：** 数据生命周期管理

### 数据获取或收集

数据获取是数据管理生命周期的第一阶段，并由后续阶段决定。数据源自各种数据源，例如应用程序数据库、数据仓库以及设备（物联网）产生的数据等。

### 摄入数据

摄入是数据管理生命周期中继收集阶段之后的一个主要部分。摄入数据到数据平台的过程可以是直接的，它将采用拉取或推送方法将数据带入暂存区。根据云技术选择（Azure、AWS 和 GCP），将配置相应的组件，根据需求将数据带入数据库、数据仓库或数据湖。

### 转换数据

转换过程是数据摄入之后的一项重要任务。根据业务规则，数据工程师将对摄入的数据应用 ETL 或 ELT 任务，同时进行数据清洗、整理，并准备要存储在存储层的黄金数据集。

### 存储数据

转换过程之后，黄金数据集必须存储在存储数据层，该层可以是数据库、数据仓库或数据湖。

### 可操作信息

一旦黄金数据集可用，数据分析团队（BI-商业智能）或高级数据分析团队（数据科学家和机器学习工程师）将根据业务需求和要求，消费该数据集并从中提取可操作项。

**注意：数据生命周期管理（DLM）** 是一个顺序过程，包括获取数据、摄入数据、转换数据、存储数据以及提供数据以提取洞察并持续采取可操作信息。这可以通过 Azure、AWS 和 GCP 等云环境来演示。

### 数据修复

数据修复是一个主要且强制性的过程，通过对从不同来源收集的原始数据实施某些规则和程序来实现。它涉及一系列过程，包括**数据清洗、数据整理、准备一个组织良好的数据集**以及**适应数据质量、策略、治理要求**和**推荐指南**。

简单来说，我们可以说数据修复是**为了业务利益而纠正原始数据源中的错误**。借助这些经过处理的数据，我们可以启用数据分析和高级分析，并从数据中提取洞察。随后，我们可以演示预测、分类、聚类和预测。

任何组织都需要数据修复过程，以确保数据的最佳净化和法律合规性，并构建数据平台解决方案。

在某些情况下，数据修复是必要的。它们是：

*   人为错误

*   设备生成的错误

*   业务变更

*   发现新机会

*   识别风险和缓解措施

如果一个组织计划整合其数据并识别业务挑战、机会、风险和战略路线图，它可能会采用数据修复技术，将新的清洗数据带到新的存储环境中，并实施数据分析和高级数据分析，正如我们之前讨论的那样。

![](img/Figure-2.5.jpg)

**图 2.5：** 数据修复的好处

到目前为止，我们已经讨论了数据修复，现在让我们关注其中涉及的过程和技术以及示例。

**注意：** 数据修复是一个定义明确的过程，旨在提高数据质量。该过程包括**数据清洗、数据整理和准备一个组织良好的数据集**。数据修复的主要目标是帮助组织利用数据做出更好的决策，无论数据是以冷存储还是热存储的形式存在。

## 数据清洗与准备

数据清洗和净化是数据分析师和数据科学家参与的关键过程的一种架构方法，旨在消除数据冗余、缺失值、不规则格式、异常值、异常记录以及其他可能导致可视化或建模过程中出现问题的因素。最终，这个过程提高了整体结果。

特别是在数据科学和机器学习生命周期中，几乎 40% 到 45% 的时间线将需要用于数据清洗（或）净化、转换、重塑和重新排列数据以进行进一步处理。

我们肯定会利用 Python 强大的 `Pandas` 和 `NumPy` 库，正如我们在*第 1 章，Python 及其在数据科学和机器学习项目中的关键包简介*中讨论的那样，来清洗和准备数据。

当我们开始检查清洗和准备过程时，我们可以利用 Python 库提供的以下方法（或）技术列表：

*   处理缺失和重复数据

*   处理统一格式

*   处理分类列

*   转换数据

### 处理缺失和重复数据

在数据分析和数据科学领域，处理来自数据源的缺失数据始终具有挑战性，因为这会影响结果和模型准确性，导致数据质量低下。借助适当的技术，我们可以改进模型，使其更准确、更有效。在处理缺失数据时，必须实施某些操作来处理这种情况。

*   **查找空值**

    在 Python 中，检测数据框对象中任何列或数据类型的缺失值更容易。`Pandas` 库提供以下函数来查找空值或缺失值：`isnull()` 和 `notnull()`。这些也可以用于序列。

    ```python
    import pandas as pd
    import numpy as np
    my_series=pd.Series(['C','C++','Python',np.nan,'Golang'])
    print(my_series)
    ```

    **输出**

    ```
    0         C
    1       C++
    2    Python
    3       NaN
    4    Golang
    dtype: object
    ```

    检查是否存在任何 NaN

    ```python
    my_series.isnull()
    ```

    **输出**

    ```
    0    False
    1    False
    2    False
    3     True
    4    False
    dtype: bool
    ```

    此序列中的第四个值是空值。

    由于序列中的第四个值是空值，我们可以将其删除或用适当的值填充。让我们先尝试删除它。

    ```python
    my_series.dropna()
    ```

    ```
    0         C
    1       C++
    2    Python
    4    Golang
    dtype: object
    ```

    让我们对定义的数据集 `Advertising.csv` 执行此操作，查找整个数据集中的空值。

    ```python
    import numpy as np
    ```



### 数据清洗与预处理

#### 检查缺失值

```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
%matplotlib inline
```

```python
df_Advertising = pd.read_csv("Advertising.csv")
df_Advertising.head(5)
```

**输出**

![](img/Figure-2.6.jpg)

**图 2.6：** 广告数据集（前 5 行）

检查数据集中是否存在任何空值。

```python
df_Advertising.isnull().any()
```

**输出**

```
Sno          False
TV            True
Radio         True
Newspaper     True
Sales         True
dtype: bool
```

我们观察到 `TV`、`Radio` 和 `Newspaper` 列存在空值。让我们统计一下空值的数量。

```python
print("Null Count(TV) :",df_Advertising['TV'].isnull().sum())
print("Null Count(Radio) :",df_Advertising['Radio'].isnull().sum())
print("Null Count(Newspaper) :",df_Advertising['Newspaper'].isnull().sum())
```

**输出**

```
Null Count(TV) : 8
Null Count(Radio) : 5
Null Count(Newspaper) : 7
```

尝试使用热力图查看这些空值，你可以观察到如图所示的黄色线条。

```python
sns.heatmap(df_Advertising.isnull(),yticklabels=False,cbar=True,cmap='viridis')
```

![](img/Figure-2.7.jpg)

**图 2.7：** 使用热力图查找空值

#### 过滤缺失数据

缺失值可以通过使用 Pandas 库提供的 `dropna` 或 `notnull` 选项进行过滤。`dropna` 和 `notnull` 方法有助于从数据集中移除空行。

```python
import pandas as pd
import numpy as np
from numpy import nan as NA
data=pd.Series(["C","C++",NA,"Python",NA,"Ruby","Java",".Net"])
print("Actual data")
print("=============")
print(data)
```

**输出**

```
Actual data
=============
0         C
1       C++
2       NaN
3    Python
4       NaN
5      Ruby
6      Java
7      .Net
dtype: object
```

应用 `dropna` 和 `notnull` 方法：

```python
print("Impact of dropna method")
print("=======================")
print(data.dropna() )
print("Impact of  notnull method")
print("=========================")
print(data[data.notnull()])
```

**输出**

```
Impact of dropna method
=======================
0         C
1       C++
3    Python
5      Ruby
6      Java
7      .Net
dtype: object
Impact of notnull method
=========================
0         C
1       C++
3    Python
5      Ruby
6      Java
7      .Net
dtype: object
```

尝试在广告数据集上进行如下操作：

```python
import pandas as pd
import numpy as np
from numpy import nan as NA
df_Advertising_cleaned = df_Advertising.dropna()
print("Null Count(TV) :",df_Advertising_cleaned['TV'].isnull().sum())
print("Null Count(Radio) :",df_Advertising_cleaned['Radio'].isnull().sum())
print("Null Count(Newspaper) :",df_Advertising_cleaned['Newspaper'].isnull().sum())
```

**输出**

```
Null Count(TV) : 0
Null Count(Radio) : 0
Null Count(Newspaper) : 0
```

你可以观察到所有空值都已被移除，并存储在新的数据框 `df_Advertising_cleaned` 中。

尝试使用热力图查看数据集中是否仍然存在空值，你可以观察到如图所示没有黄色线条。

```python
sns.heatmap(df_Advertising_cleaned.isnull(),yticklabels=False,cbar=True,cmap='viridis')
```

**输出**

![](img/Figure-2.8.jpg)

**图 2.8：** 使用热力图查找数据清理后是否存在空值

#### 填充缺失数据

前面示例中提供的解决方案在实时场景中并非精确的解决方案，因为我们正在丢失数据。我们可以填充数据以保留数据量，而不是移除行。Pandas 提供了 `fillna()` 方法来处理这种情况。

```python
import pandas as pd
import numpy as np
from numpy import nan as NA
data=pd.Series(["C","C++",NA,"Python",NA,"Ruby","Java",".Net"])
print("Actual data")
print("=============")
print(data)
```

**输出**

```
Actual data
=============
0         C
1       C++
2       NaN
3    Python
4       NaN
5      Ruby
6      Java
7      .Net
dtype: object
```

```python
print("Impact of dropna method")
print("=======================")
print(data.fillna("N/A"))
```

**输出**

```
Impact of dropna method
=======================
0         C
1       C++
2       N/A
3    Python
4       N/A
5      Ruby
6      Java
7      .Net
dtype: object
```

我们将把这种方法应用到 `df_Advertising` 数据集。这里，我们不使用 N/A，而是用 0、具体值和 `mean()` 选项进行填充。

```python
df_Advertising["TV"].fillna(int(df_Advertising["TV"].mean()), inplace=True)
df_Advertising["Radio"].fillna(0, inplace=True)
df_Advertising["Newspaper"].fillna(4, inplace=True)
df_Advertising["Sales"].fillna(method="ffill",inplace=True)
print("Null Count(TV) :",df_Advertising['TV'].isnull().sum())
print("Null Count(Radio) :",df_Advertising['Radio'].isnull().sum())
print("Null Count(Newspaper) :",df_Advertising['Newspaper'].isnull().sum())
print("Null Count(Sales) :",df_Advertising['Sales'].isnull().sum())
```

**输出**

```
Null Count(TV) : 0
Null Count(Radio) : 0
Null Count(Newspaper) : 0
Null Count(Sales) : 0
```

```python
sns.heatmap(df_Advertising.isnull(),yticklabels=False,cbar=True,cmap='viridis')
```

**输出**

![](img/Figure-2.9.jpg)

**图 2.9：** 应用各种 `fillna` 选项并使用热力图可视化数据集

#### 移除重复项

此方法可以直接从数据框中移除行，只需使用 `drop_duplicates()`。

让我们看一下给定的数据集。

![](img/Figure-2.10.jpg)

**图 2.10：** 广告数据集中的重复行（来自 .csv 文件）

```python
df_Advertising.shape
```

**输出**

```
(204, 5)
```

请移除重复项。

```python
df_Advertising.drop_duplicates()
```

![](img/Figure-2.11.jpg)

**图 2.11：** 从广告数据集中移除重复项后（来自数据框）

### 处理统一格式

在数据分析中处理数据时，数据的格式起着重要作用。任何格式问题都可能使数据分析变得困难。因此，我们必须在继续之前始终修复这些问题。

最佳解决方案是将受影响的单元格转换为有意义的格式，或者在最坏的情况下，我们可以移除该特定行。但请记住，这不是最佳实践，因为在数据分析和机器学习中不建议丢失数据。

#### 格式转换

在大多数情况下，基于日期的列需要格式修正。让我们看一个经典的例子。

加载 `diesel_price.csv` 并查找列的数据类型：

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
%matplotlib inline
```

```python
df_Dateformat = pd.read_csv("diesel_price.csv")
df_Dateformat.head()
```

**输出**

![](img/Figure-2.12.jpg)

**图 2.12：** diesel_price.csv

查找数据类型。我们可以观察到 `Sale_Date` 是对象类型。

```python
df_Dateformat.dtypes
```

**输出**

```
Sale_Date                 object
Diesel price (in US$)    float64
dtype: object
```

使用 Pandas 将数据类型更改为 datetime，以便进行进一步的数据分析。

```python
df_Dateformat['Sale_Date'] = pd.to_datetime(df_Dateformat.Sale_Date)
print (df_Dateformat)
```

**输出**

```
   Sale_Date  Diesel price (in US$)
0 2022-04-16                   5.00
1 2022-04-17                   6.00
```




`2  2022-04-18                   5.60`

`3  2022-04-18                   5.12`

`4  2022-04-21                   5.10`

`5  2022-04-22                   5.34`

`6  2022-04-24                   5.45`

`7  2022-04-25                   5.32`

`8  2022-04-26                   6.17`

`9  2022-04-26                   6.08`

`10 2022-04-29                   5.95`

`11 2022-04-30                   5.13`

`12 2022-02-05                   4.99`

将 `Sale_Date` 的格式更改为 `%m/%d/%Y`（我们已在*第 1 章，Python 及其在数据科学和机器学习项目中的关键包简介*中讨论了多种选项）。

```python
df_Dateformat['Sale_Date'] = df_Dateformat['Sale_Date'].dt.strftime('%m/%d/%Y')
print(df_Dateformat)
```

**输出**

```
Sale_Date    Diesel price (in US$)
0   04/16/2022                   5.00
1   04/17/2022                   6.00
2   04/18/2022                   5.60
3   04/18/2022                   5.12
4   04/21/2022                   5.10
5   04/22/2022                   5.34
6   04/24/2022                   5.45
7   04/25/2022                   5.32
8   04/26/2022                   6.17
9   04/26/2022                   6.08
10  04/29/2022                   5.95
11  04/30/2022                   5.13
12  02/05/2022                   4.99
```

验证格式更改后 `Sale_Date` 列的数据类型：

```python
df_Dateformat.dtypes
```

**输出**

```
Sale_Date                datetime64[ns]
Diesel price (in US$)           float64
dtype: object
```

#### 处理分类列

在数据分析和数据科学中，分类数据类型（请参阅*第 1 章，Python 及其在数据科学和机器学习项目中的关键包简介*中的变量数据类型）是一组预定义的值或值组。当从各种来源捕获数据时，我们会发现各种各样的分类数据，例如，性别、教育资格、国家名称、城市名称、制造商名称等。

让我们在这里使用 `Manufacturers_products.csv` 进行探索。

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
%matplotlib inline

df_Manufacturers_products = pd.read_csv("Manufacturers_products.csv")
df_Manufacturers_products.head()
```

**输出**

![](img/Figure-2.13.jpg)

**图 2.13：** `Manufacturers_products` 数据框

```python
categoricalData = pd.get_dummies(df_Manufacturers_products, columns=['Product Name'])
categoricalData.head()
```

**输出**

![](img/Figure-2.14.jpg)

**图 2.14：** 将 `Manufacturers_products` 数据框转换为虚拟变量后的结果

## 数据转换

数据转换是数据分析中经常使用的过程。让我们看几个例子。

**列标题转换：** 当从不同来源的数据集捕获数据时，我们可能会遇到一些数据集，它们可能没有合适的列名（不易理解），或者文件的第一行包含可忽略的信息。

这可能会在处理文件以进行进一步分析时导致错误和挑战。我们可以通过为列标题赋予新名称来处理这种情况，以便于文件处理。

让我们加载 `World_Test_cricket_points_table.csv` 文件。

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
%matplotlib inline

df_World_Test_cricket_points = pd.read_csv("World_Test_cricket_points_table.csv")
df_World_Test_cricket_points.head()
```

**输出**

![](img/Figure-2.15.jpg)

**图 2.15：** `World_Test_cricket_points` 数据框

我们可以观察到该数据框没有合适的列名。在识别行值的含义后，为每一列命名。

```python
new_names = {'0': 'Country', '1': 'PCT (%)', '2': 'Points', '3': 'Series', '4': 'Won', '5': 'Lost', '6': 'Drawin'}
df_World_Test_cricket_points.rename(columns=new_names, inplace=True)
df_World_Test_cricket_points.head()
```

现在，我们可以观察到带有合适列标题的 `World_Test_cricket_points` 数据框。

![](img/Figure-2.16.jpg)

**图 2.16：** 修复标题后的 `World_Test_cricket_points` 数据框

**字符串转换：** 在某些情况下，我们必须处理行中的字符串值以保持一致性。这一最佳实践将有助于数据分析师和数据科学家。

我们有责任为数据分析简化它们。这是一个最常遇到的经典示例。

在给定的示例中，制造商的名称应保持一致且拼写正确。

高亮显示的制造商名称拼写正确。

| Thomsan | **Samsung** | **LG** |
| **Thomson** | Samsang | L-G |
| Thomsoon | Samsong | LG |
| | Shamsung | L G |
| | | L@G |

**表 2.2：** `products.csv` 文件中的制造商名称

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
%matplotlib inline

df_products = pd.read_csv("products.csv")
df_products.head(10)
```

**输出**

![](img/Figure-2.17.jpg)

**图 2.17：** 数据框中的制造商名称

```python
### 更正制造商名称
df_products['Manufacturer_name'] = df_products['Manufacturer_name'].str.replace(
    'Samsang|Samsong|Shamsung', 'Samsung')
df_products['Manufacturer_name'] = df_products['Manufacturer_name'].str.replace(
    'L-G|L@-G', 'LG')
df_products['Manufacturer_name'] = df_products['Manufacturer_name'].str.replace(
    'Thomsan|Thomsoon', 'Thomson')
df_products.head(10)
```

**输出**

![](img/Figure-2.18.jpg)

**图 2.18：** 更正数据框中的制造商名称后

**查找异常值：** 数据的分布在数据分析和机器学习中起着至关重要的作用，因为它会影响结果，特别是在模型评估过程中。模型可能会过拟合或欠拟合，此问题的根本原因是源数据未得到妥善管理，导致数据集中存在异常数据。Python 可视化库 `matplotlib.pyplot` 用于以可视形式查找这些异常值。使用 Pandas 可以移除或缩放它们以修复异常值。让我们尝试使用 `voters list.csv`，其中选民的年龄显得异常且不切实际。

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
%matplotlib inline

df_voterslist = pd.read_csv("voters list.csv")
df_voterslist.head(10)
```

**输出**

![](img/Figure-2.19.jpg)

**图 2.19：** 选民名单数据框

```python
import statsmodels as sm
from scipy import stats
sns.boxplot(x=df_voterslist["Age"])
```

**输出**

![](img/Figure-2.20.jpg)

**图 2.20：** 选民名单数据中的异常值

我们可以观察到，在前面的箱线图中，箱体内的年龄范围是 25 到 78，我们可以看到在 120 和 155 附近有两个黑点；这是不切实际的数据，这是错误的数据，我们应该按如下方式更正。

让我们设置一个阈值。

```python
z_scores = stats.zscore(df_voterslist["Age"])
age_z_scores = np.abs(z_scores)
filtered_entries = (age_z_scores < 1.5)
new_df_voterslist = df_voterslist[filtered_entries]
```

现在让我们尝试使用两个图。

```python
sns.boxplot(x=new_df_voterslist["Age"])
```

**输出**

![](img/Figure-2.21.jpg)

**图 2.21：** 微调选民名单数据中的异常值后

### 处理时间序列数据

数据缺失值的根本原因可能是源应用程序本身的数据损坏、人为错误或未能记录正确的数据。

到目前为止，我们已经讨论了如何处理文本、数值和分类数据类型。本书的主要目标是涵盖时间序列数据。因此，让我们探讨当遇到缺失或损坏的值时，如何处理时间序列数据。




与其他数据类型相比，时间序列数据集中的缺失值可以通过更简单的方式处理，即删除包含缺失值的记录或填充缺失信息。我们必须记住，删除或移除数据可能会导致丢失统计参考信息，如相关性和分布。我们可以采用填充缺失值的方法，这将大有裨益。

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
%matplotlib inline
df_products = pd.read_csv("diesel_price.csv")
df_products.head(10)
```

**输出**

![](img/Figure-2.22.jpg)

**图 2.22：** `diesel_price` 数据框

让我们使用折线图来查找缺失值。

```python
df_products.plot.line()
```

**输出**

![](img/Figure-2.23.jpg)

**图 2.23：** `diesel_price` 缺失数据可视化

在时间序列中，我们可以使用前向填充、后向填充和滚动统计方法来填充缺失值，如下所示。

**前向填充（LOCF）：** 这是一种简单的方法，将之前的有效值向前复制并替换后续的缺失值。

```python
df_products["Diesel price"] = df_products["Diesel price"].ffill()
df_products.plot.line()
```

**输出**

![](img/Figure-2.24.jpg)

**图 2.24：** 使用 LOCF 填充的 `diesel_price`

**后向填充（NOCB）：** 这是一种简单的方法，将之后的有效值向后复制并替换之前的缺失值。

```python
df_products["Diesel price"] = df_products["Diesel price"].bfill()
df_products.plot.line()
```

**输出**

![](img/Figure-2.25.jpg)

**图 2.25：** 使用 NOCB 填充的 `diesel_price`

**滚动统计：** 这是一种通过聚合之前的非缺失值来填充缺失值的统计方法。我们有简单移动平均和加权移动平均（WA）技术。

**P[t]= (P[1]+ P[2]+ P[3]+ P[4]+ P[5]+ P[6]+……… P[t-n])/n**

```python
df_products["Diesel price"] = df_products["Diesel price"].rolling(window=4).mean()
df_products.plot.line()
```

**输出**

![](img/Figure-2.26.jpg)

**图 2.26：** 使用滚动统计填充的 `diesel_price`

**插值：** 此方法假设数据点范围之间存在关系，并涉及查找和填充缺失值。这种统计方法使用过去和未来的数据点，有三种不同的方法：线性、样条和时间。

*   **线性**：基于数据点的关系和范围，估计值并统计填充数据。

    ```python
    df_products["Diesel price-linear"]= df_products["Dieselprice"].interpolate(option="linear")
    df_products.plot.line()
    ```

    **输出**

    ![](img/Figure-2.27.jpg)

    **图 2.27：** 使用插值 - 线性填充的 `diesel_price`

*   **样条**：最小化整体曲率，估计值并统计填充数据。

    ```python
    df_products["Diesel price-spline"]= df_products["Diesel price"].interpolate(option="spline")
    df_products.plot.line()
    ```

    **输出**

    ![](img/Figure-2.28.jpg)

    **图 2.28：** 使用插值 - 样条填充的 `diesel_price`

*   **时间**：关注附近的点，估计值并统计填充数据。

    ```python
    df_products["Diesel price-time"]= df_products["Dieselprice"].interpolate(option="time")
    df_products.plot.line()
    ```

    **输出**

    ![](img/Figure-2.29.jpg)

    **图 2.29：** 使用插值 - 时间填充的 `diesel_price`

**注意**：数据清洗和准备是数据分析和高级数据分析中的一项主要活动。由于数据集中存在不同的数据类型，清洗过程非常繁琐。Python 编程语言提供了一个优秀的特性，可以通过处理缺失和重复数据、统一格式、分类列、数据转换和时间序列数据来实现。

### 探索性数据分析（EDA）

EDA 是机器学习生命周期中的主要阶段之一。简而言之，它是一种统计方法，用于分析数据集特征，并使用各种数据可视化方法以丰富的统计图形形式进行可视化。

EDA 主要用于通过应用 Pandas、NumPy、统计和数据可视化库，从每一行和单元格单独或组合形式分析和理解数据集的特征。这些见解帮助我们发现图形或可视化表示的模式、趋势和统计摘要。

EDA 过程在机器学习实施的数据准备阶段消耗了主要精力和必要步骤。

在 EDA 过程中，我们有三种不同的分析，如下所示。根据这些分析的性质，我们可以使用特定的可视化技术提取见解。

*   单变量分析

*   双变量分析

*   多变量分析

![](img/Figure-2.30.jpg)

**图 2.30：** 不同的分析

**单变量分析：** 简而言之，单变量分析是指处理一个变量或一列。该分析展示了单列的性质，并借助直方图、折线图、散点图、箱线图、小提琴图、条形图和饼图告诉我们数据是如何分布的。

我们将使用 `diesel_price.csv` 文件中的 `diesel_price` 来探索各种图表和模式。

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
%matplotlib inline
df_products = pd.read_csv("diesel_price.csv")
```

**直方图：** 我们可以在下图中清楚地找到 `diesel_price` 的分布。

**X 轴**：是 Y 轴中值的区间。

**Y 轴**：显示值在 X 区间中出现的次数。

```python
plt.hist(df_products["Diesel price"])
```

**输出**

![](img/Figure-2.31.jpg)

**图 2.31：** 直方图形式的 `diesel_price`

**折线图：** 我们可以在下图中清楚地找到 `diesel_price` 的上下波动。

```python
plt.plot(df_products["Diesel price"])
```

**输出**

![](img/Figure-2.32.jpg)

**图 2.32：** 折线图中的 `diesel_price`

**散点图：** 该图以图形方式描绘了相对于 Y 轴的数据分布，并显示了给定列的单个解释的分布情况。

```python
plt.scatter(df_products.index, df_products["Diesel price"])
```

**输出**

![](img/Figure-2.33.jpg)

**图 2.33：** 散点图中的 `diesel_price`

**箱线图：** 该图以图形方式通过四分位数描绘了数值组。箱线图是五个数据的顺序摘要——最小值、第一四分位数（Q1）、中位数（Q2）、第三四分位数（Q3）和最大值。

箱体从 Q1 延伸到 Q3，中位数（Q2）处有一条线。在我们的例子中，这个 Q2 将高于 5.0。须线从箱体边缘延伸，以显示该列值的范围。

```python
plt.boxplot(df_products["Diesel price"])
```

**输出**

![](img/Figure-2.34.jpg)

**图 2.34：** 箱线图中的 `diesel_price`

**小提琴图：** 它有助于理解变量的密度，我们可以在 *图 2.35* 中 Y 轴的 5 到 5.5 之间观察到这一点。

```python
plt.violinplot(df_products["Diesel price"])
```

**输出**

![](img/Figure-2.35.jpg)

**图 2.35：** 小提琴图中的 `diesel_price`

**双变量分析：** 与单变量分析类似，双变量分析处理两个变量或列。此分析展示了两列之间的相关性。我们应该称之为特征或属性。在数据科学和机器学习中，此技术用于在模型构建的特征选择期间识别因变量和自变量之间的关系。

我们将借助 `voter list.csv` 进行探索，并绘制以下图表：散点图、箱线图、小提琴图和条形图。

**条形图**

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
```




`%matplotlib inline`

`df_voterslist = pd.read_csv("voters list.csv")`

`sns.barplot(x='Gender',y='Age',data=df_voterslist )`

`sns.countplot(x='Gender',data=df_voterslist)`

**输出**

![](img/Figure-2.36.jpg)

**图 2.36:** 选民列表 – 条形图中的性别与年龄

**箱线图**

`sns.boxplot( x=df_voterslist["Age"], y=df_voterslist["Gender"], data=df_voterslist, )`

`plt.show()`

**输出**

![](img/Figure-2.37.jpg)

**图 2.37:** 选民列表 – 箱线图中的性别与年龄

**小提琴图**

`sns.violinplot(x="Gender", y="Age", data=df_voterslist,palette='rainbow')`

**输出**

![](img/Figure-2.38.jpg)

**图 2.38:** 选民列表 – 小提琴图中的性别与年龄

**散点图**

`plt.scatter(df_voterslist["Age"],df_voterslist["Gender"], c ="blue")`

**输出**

![](img/Figure-2.39.jpg)

**图 2.39:** 选民列表 – 散点图中的性别与年龄

#### 时间序列的探索性数据分析

对数据科学家和机器学习工程师而言，对时间序列数据进行探索性数据分析是一项至关重要的能力。

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
%matplotlib inline

df_products = pd.read_csv("diesel_price.csv")
df_products.head(10)
```

**输出**

![](img/Figure-2.40.jpg)

**图 2.40:** 柴油价格数据框

**箱线图：** 使用箱线图，我们可以分析不同城市的柴油价格。我们的观察是，德里的价格低于其他城市。

```python
sns.boxplot( x=df_products["City"], y=df_products["Diesel price"], data=df_products, )
plt.show()
```

**输出**

![](img/Figure-2.41.jpg)

**图 2.41:** 柴油价格数据框的箱线图

**散点图：** 使用散点图，我们可以分析不同日期的柴油价格。我们的观察是，5 月 9 日柴油价格较高，为 8 美元，而德里在 4 月 16 日的价格较低。

```python
plt.scatter(df_products["Diesel price"],df_products["Sale_Date"], c ="blue")
```

**输出**

![](img/Figure-2.42.jpg)

**图 2.42:** 柴油价格销售日期与价格的散点图

**条形图：** 与前面的示例类似，在条形图中绘制柴油价格销售日期与价格的关系。

```python
sns.barplot(x='Diesel price',y='Sale_Date',data=df_products)
```

**输出**

![](img/Figure-2.43.jpg)

**图 2.43:** 柴油价格销售日期与价格的条形图

**小提琴图：** 使用小提琴图，我们可以分析不同城市的柴油价格。我们的观察是，金奈的价格在 4 美元到 8.6 美元之间，孟买的价格在 2 美元到 6 美元之间。

```python
sns.violinplot(x="Cour", y="Diesel price", data=df_products,palette='rainbow')
```

**输出**

![](img/Figure-2.44.jpg)

**图 2.44:** 柴油价格销售日期与价格的小提琴图

**注意：** 我们已经讨论了处理数据并将其以精确格式呈现以获取洞察的各种技术。探索可视化方法总能让我们更清晰地理解数据。在探索性数据分析过程中，有三种不同类型的分析——单变量分析、双变量分析和多变量分析。根据这些技术的性质，我们可以使用各种可视化技术来提取洞察。

### 结论

在本章中，我们详细讨论了数据分析的目标及其好处，以及为什么 Python 是数据分析和数据科学领域的最佳选择。我们介绍了时间序列数据，并深入探讨了时间序列数据管理和数据生命周期管理流程。我们涵盖了数据修复，以及关于数据清洗和准备的专门章节，包括处理缺失和重复数据、统一格式、分类列和数据转换。

我们详细研究了探索性数据分析，包括单变量和双变量分析。在接下来的章节中，我们将深入探讨以探索性数据分析为重点的多变量分析。我们还通过各种数据（包括时间序列数据）以及带有输出的经典示例进行了学习。

本章将为初学者和实践者提供对 Python 数据分析的扎实理解。在下一章中，我们将讨论时间序列分析的背景及其重要性，并详细介绍时间序列组成部分以及 AR、MA 和 ARMA 的基础知识。

### 需要记住的要点

在本章中，有几点需要牢记，这些在整个本书中都将非常有用：

*   Python 是一种强大的编程语言，支持大规模数据分析和数据科学项目。重要的是要理解，Python 是数据分析、时间序列数据和数据管理的最佳选择。

*   了解数据生命周期管理的概念、其不同阶段及其重要性至关重要。

*   理解数据修复的意义及其重要性。

*   理解如何处理数据以及各种数据清洗过程和准备工作，以便进行分析和高级分析，这一点至关重要。

*   探索性数据分析和各种可视化技术的主题，以及如何将它们应用于数据集，都很重要。我们还应该学习生成各种图表和图形，以获取数据洞察，为进一步分析做准备。

## 第三章

## 时间序列分析及其组成部分

### 引言

在上一章中，我们讨论了数据分析、数据管理及其生命周期，探索了数据修复技术及其重要性。在处理数据以及为数据分析和高级分析目的进行各种数据清洗过程和准备工作方面，本章将帮助我们理解时间序列分析的背景及其重要性。我们将通过经典示例，详细介绍时间序列组成部分的趋势、季节性、周期性模式和不规则性。我们将学习数据平稳性的关键检验——ADF 检验和 KPSS 检验。我们还将涵盖处理时间序列分析中非平稳数据的技术，以及使时间序列平稳化的方法。我们将深入理解时间序列中的 ACF 和 PACF，以及它如何帮助我们理解时间序列数据及其平稳性。

### 结构

在本章中，我们将讨论以下主题：

*   理解时间序列分析

*   时间序列数据的重要性

*   时间序列组成部分

    *   趋势、季节性和周期性模式

*   数据平稳性检验

    *   ADF 检验

    *   KPSS 检验

*   将非平稳数据转换为平稳数据

    *   差分、去趋势和变换

    *   ACF 和 PACF

### 时间序列数据分析

我们在*第 2 章：用于时间序列数据分析的 Python*中讨论了时间序列数据管理及其经典示例。让我们用一些基础知识来重述本章内容，并讨论细节。

在时间序列分析中，数据点是按固定间隔从各种来源准备的序列数据，或跟踪一段时间内的变化。你可以用基于时间的不同图表来表示——间隔可以是分钟、小时、天、周、月和年。

时间序列分析是提取有洞察力和深入的统计信息并以有意义的方式呈现的一个明确定义的步骤。




TSA（时间序列分析）的数据来源遍布所有领域，并且每纳秒都在急剧增加。众多网络应用程序通过人工干预、在制造仪器中生成海量数据。数据由各种信号系统和传感器设备生成。近年来，IIoT（工业物联网）设备持续从制造设备中提取数据，甚至医疗保健、制药、银行和金融服务相关的应用程序也在产生海量数据，并将它们连同时间戳一起传输，所有这些数据都将用于时间序列数据分析。从监控系统中捕获的最有效数据被用于时间序列分析，以预测和预报业务解决方案。

![](img/Figure-3.1.jpg)

**图 3.1：** 时间序列数据示例

### 时间序列数据的重要性

时间序列分析的主要目标是识别时间序列变量、观测序列，并通过预测未来值来进行预测。它作为带有时间戳数据的预测和预报分析的支柱。它将是具有模式的历史数据，受不同时期变量的影响，以及过去数据如何影响未来。我们识别并展示了许多基于时间的分析及其结果，揭示了业务过去行为、成就、预测以及未来运营规划的多个阶段和优势。

![](img/Figure-3.2.jpg)

**图 3.2：** 基于时间的分析和结果

**注意**：时间序列可以定义为完全依赖于时间的、定义明确的数据集合，其中时间作为独立变量（或）属性来估计因变量。它可以定义为在时间 `t1,t2,t3` 的变量 `X1,X2,X3`，用数学方程 `X=F(t)` 表示。

#### 时间序列数据的特征和组成部分

到目前为止，我们已经讨论了时间序列数据的各个方面，在我们去分析和应用算法之前，让我们先关注时间序列数据的特征。在数据科学或机器学习中处理数据时，在深入预测和预报等分析范围之前，我们需要理解一些基本特征。

我们需要关注以下三个特征并理解其核心：

*   平稳性

*   趋势

*   季节性

## 平稳性

平稳性是时间序列的基本特征；顾名思义，它意味着分析是稳定的，其中时间序列数据的均值和方差不随时间变化。所有引用时间序列的基础和高级时间序列数据建模都应该是**平稳的**，这将在后续章节中详细讨论。

平稳性使我们能够包含序列的时间基频效应，如前所述，以年、月、周、日、小时和分钟为单位。

有两种类型的平稳性：一种是严格平稳性（或）高度平稳性，另一种是弱平稳性。

*   **严格平稳性**：在此过程中，概率分布在时间上是相同的，并且当在时间上移动时分布不会改变，这也称为高度平稳性。

*   **弱平稳性**：在此过程中，均值和方差随时间变化，在时间轴上不是恒定的。这也称为宽平稳（WSS）或弱平稳。

从数据的特征中推导出时间序列组成部分，让我们讨论如下：

## 趋势

趋势描述了时间序列数据旅程中增加或减少的线性行为，最终使我们能够捕捉时间序列数据的方向，这一特征带来了更好的未来预测，并且趋势是可预测的。简而言之，它代表了时间序列形式中的**持续和长期变化**。

我们可以根据数据的行为将趋势组成部分分为两种不同类型：**长期趋势**和**季节性趋势**。

*   **长期趋势**：这种趋势在向上和向下方向之间波动，记录由自然（温度、降雨量和风速）、人工干预（网络应用程序点击）或自动化制造设备（物联网）生成或创建的无尽数据。它可以增加或减少顺序。

*   **季节性趋势：** 这通常是一种季节性模式；其中某些模式每年会在预定的时间间隔发生。让我们详细讨论这种类型。

### 季节性

季节性，这个词本身就意味着一个间隔内的模式，通常是在一年内或更短的时间内。这种特征的图形表示是钟形曲线或锯齿形可视化。季节性帮助我们预测一个好的预测模型，即季节性每年都会发生，就像节日时段一样——**圣诞节、新年、感恩节和排灯节**是季节性的很好例子，制造商和零售商已经能够妥善规划并致力于在这些节日期间提高产品产量和增加销售额。

### 时间序列数据的组成部分

当我们谈论时间序列数据的组成部分时，我们之前讨论的所有特征也属于这个组成部分，此外，还有两个主要组成部分，即周期性和不规则性，解释如下：

*   **周期性**：没有固定的时间间隔，运动及其模式具有不确定性。

*   **不规则性**：在短时间内出现意外情况、事件和峰值。它可能是随机的残差波动。在国家关键时期，必需品的成本会增加。

![](img/Figure-3.3.jpg)

**图 3.3：** 时间序列数据的特征和组成部分

**注意**：时间序列是指在一段定义的时间内观察和记录的连续数据点。从监控系统中捕获的最有效数据被用于时间序列分析，以预测和预报业务解决方案。时间序列组成部分根据数据的性质进行分类。其主要组成部分是平稳性、趋势、季节性、周期性和不规则性。

在时间序列预测中，**白噪声**是一个重要概念。如果变量彼此独立且具有零均值的相同分布，则该时间序列被称为白噪声。它是一个无法预测的随机数序列。

### 平稳性与非平稳性

在时间序列分析中，数据应该是平稳的，如果不是，我们必须使它们平稳。三个主要的统计组成部分用于检查平稳性——均值、方差和协方差。有各种统计检验可用于检验时间序列数据的平稳性。非平稳性的根本原因是**均值**不是恒定的，**方差**随时间间隔变化，**协方差**是时间依赖的。

我们有以下选项来检查平稳性：

*   可视化

*   统计学

    *   时间序列数据摘要

    *   对时间序列数据的特定检验

*图 3.4* 显示了非平稳性和平稳性时间序列数据的表示。我们可以探索这两种数据模型的特征，以详细了解它们。

![](img/Figure-3.4.jpg)

**图 3.4：** 非平稳性和平稳性时间序列数据

非平稳性和平稳性时间序列数据的特征如下：

*   **均值**：根据时间序列分析，均值应在时间上保持恒定。

    *   平稳性 – 是的，它是恒定的。

    *   非平稳性 – 不，它不是恒定的。它可能增加或减少。

*   **方差**：根据时间序列分析，数据的离散程度应随时间保持恒定。




### 平稳性与非平稳性

*   平稳性 – 是的，它随时间保持恒定。
*   非平稳性 – 不，它不是恒定的，会随时间变化。

#### 协方差

众所周知，协方差是两个变量之间的关系，每个变量都依赖于另一个。

*   平稳性 – 扩散与时间无关。
*   非平稳性 – 扩散随时间增加而变得越来越接近。

![](img/Figure-3.5.jpg)

**图 3.5：** 非平稳性与平稳性时间序列数据的特征

在将时间序列数据用于分析之前，我们必须测试其平稳性。

有多种统计检验可以检查平稳性。

以下检验被广泛使用：

*   增广迪基-福勒检验
*   KPSS 检验

### 增广迪基-福勒检验

ADF 检验是用于检查时间序列数据平稳性的广泛使用的检验，它检验数据中存在单位根的原假设，并基于以下假设。

*   原假设 (H0)
    *   序列具有**单位根**，否则序列是非平稳的。
*   备择假设 (HA)
    *   序列**没有单位根**，否则序列是平稳的。

这里的 p 值是假设检验的边际显著性和事件的概率，在时间序列数据分析的平稳性中，关于“α”有两种可能性。α= 0.05（明确的显著性水平）。

*   p 值 >0.05 无法拒绝 (**H0**)
*   p 值 <= 0.05 接受 (**H1**)

让我们尝试使用柴油价格数据集找出 p 值：

```python
### Load the library - Numpy,Panda,Statsmodels and Matplotlib
import numpy as np
import pandas as pd
import statsmodels.api as sm
from statsmodels.tsa.stattools import adfuller
import matplotlib.pyplot as plt
%matplotlib inline

df_diesel_price = pd.read_csv("diesel_price.csv")
df_diesel_price.head()
```

**输出**

![](img/Figure-3.6.jpg)

**图 3.6：** 柴油价格数据集

将`Sale_Date`列转换为日期格式（YYYY=MM-DD）：

```python
df_diesel_price["Sale_Date"]=pd.to_datetime(df_diesel_price["Sale_Date"],infer_datetime_format=True)
index=df_diesel_price.set_index(["Sale_Date"])
from datetime import datetime
index.head()
```

**输出**

![](img/Figure-3.7.jpg)

**图 3.7：** 柴油价格数据集（日期格式化）

`Diesel Price`与日期的可视化：

```python
print("\t\t\t\t********************************************")
print("\t\t\t\t   Visualization of Diesel Price Vs Date    ")
print("\t\t\t\t********************************************")
plt.figure(figsize=(12,5))
plt.xlabel("Sale_Date")
plt.ylabel("Diesel price")
plt.plot(index)
```

**输出**

![](img/Figure-3.8.jpg)

**图 3.8：** 柴油价格数据集的可视化

让我们对数据集应用迪基-福勒检验：

```python
print("******************************")
print("Dickey-fuller Test - Result")
print("******************************")
#calling adfuller function for diesel price with autolag='AIC'
df_adftest = adfuller(df_diesel_price["Diesel price"],autolag='AIC')
#getting output from df_adftest
dfoutput=pd.Series(df_adftest[0:4],index=['Test Statistic','p-value','#lags used','Observation numbers for test'])
for key,value in dftest[4].items():
    dfoutput['critical value (%s)'%key]= value
print(dfoutput)
```

**输出**

```
******************************
Dickey-Fuller Test - Result
******************************
Test Statistic                  -0.859970
p-value                          0.800869
#lags used                       8.000000
Observation numbers for test    11.000000
critical value (1%)             -4.223238
critical value (5%)             -3.189369
critical value (10%)            -2.729839
dtype: float64
```

**观察**

增广迪基-福勒检验：检验统计量值-0.859970 不小于不同百分比（1% =>-4.22, 5% =>-3.18, 10% =>-2.72）的临界值。在这种情况下，我们不能拒绝原假设，可以得出结论：数据不是平稳的。

### KPSS 检验

KPSS 是用于检验时间序列是否平稳的最常见统计检验之一。与 ADF 类似，此检验也用于检验原假设 (H0)。

在应用时间序列模型之前，这种平稳性检查是强制性的，因此此活动是为了检查给定数据集是否平稳，如果不是，则模型（AR、MA、ARMA 和 ARIMA）不能在非平稳时间序列数据上进行预测。

KPSS 检验在假设方面与 ADF 检验相反：

*   原假设 (H0)
    *   序列**没有单位根**，否则序列是平稳的。
*   备择假设 (HA)
    *   序列具有**单位根**，否则序列是非平稳的。

让我们用 KPSS 检查平稳性：

```python
from statsmodels.tsa.stattools import kpss
print("*****************************")
print("KPSS Test - Results          ")
print("*****************************")
kpsstest = kpss(df_diesel_price["Diesel price"], regression="c", nlags="auto")
kpss_output = pd.Series(kpsstest[0:3], index=["Test Statistic","p-value","#Lags Used"])
for key,value in kpsstest[3].items():
    kpss_output["Critical Value (%s)"%key] = value
print (kpss_output)
```

**输出**

```
*****************************
KPSS Test - Results
*****************************
Test Statistic           0.195304
p-value                  0.100000
#Lags Used               0.000000
Critical Value (10%)     0.347000
Critical Value (5%)      0.463000
Critical Value (2.5%)    0.574000
Critical Value (1%)      0.739000
dtype: float64
```

**观察**

检验统计量为 0.195304

临界值 (10%) 为 0.34700, (5%) 为 0.463000, (2.5%) 为 0.574000

p 值为 0.1

检验统计量 < 临界值

p 值 > 0.05。

根据结果，不能拒绝原假设。因此，序列是平稳的。

**注意**：TSA 数据应该是平稳的，如果不是，我们必须使其平稳。

非平稳性的根本原因是什么？数据本身有三个主要的统计组成部分，即均值、方差和协方差。均值可能不是恒定的，方差会随时间间隔变化，协方差会依赖于时间。

我们如何检查这种平稳性？答案很简单，使用 ADF 和 KPSS 等统计检验来测试可用数据是否平稳。ADF 检验数据中存在单位根的原假设，而 KPSS 检验在假设方面与 ADF 检验相反，显然，我们正在检验原假设 (H0) 和备择假设 (HA) 以定义数据是平稳还是非平稳。

### 将非平稳数据转换为平稳数据

到目前为止，我们已经讨论了如何执行统计检验来检查平稳性，并使用柴油价格及其可视化作为示例以更好地理解。现在让我们讨论如何将给定数据集的非平稳数据转换为平稳数据，以便在后续阶段应用时间序列建模。

要将非平稳转换为平稳，我们有三种不同的转换方法，如下所列：

*   差分
*   去趋势
*   变换

#### 差分

这是一种通过计算序列中连续项之间的差值来转换时间序列数据集的方法，它消除了序列中变化的均值，并用于消除序列对时间的依赖性。此方法稳定了时间序列的含义，在此转换过程中减少了趋势和季节性的结构。我们可以将一阶差分写为：

`Y[t]= Y[t] – Y[t-1]`

如前所述，其中 `Y[t]` = 随时间变化的值。




同样地，我们可以定义**季节性差分**，它计算的是当前观测值与之前观测值的差值。

`Y[t]= Y[t] – Y[t-n]`

让我们尝试用我们的柴油价格数据集来实现这一点：

```python
df_diesel_price = pd.read_csv("diesel_price.csv")
df_diesel_price.head()
df_diesel_price["Sale_Date"]=pd.to_datetime(df_diesel_price["Sale_Date"],infer_datetime_format=True)
index=df_diesel_price.set_index(["Sale_Date"])
df_diesel_price["Sale_Date"].plot()
```

![](img/Figure-3.9.jpg)

**图 3.9：** 差分前柴油价格数据集的可视化

```python
df_diesel_price["Sale_Date"] = df_diesel_price["Sale_Date"] - df_diesel_price["Sale_Date"].shift(1)
df_diesel_price["Sale_Date"].plot()
```

![](img/Figure-3.10.jpg)

**图 3.10：** 差分后柴油价格数据集的可视化

#### 去趋势

顾名思义，就是移除数据中的趋势。这个过程的主要原因是为了更容易地观察给定时间序列数据中的子趋势，并识别这些子集是季节性趋势还是周期性趋势。在去趋势过程中，我们可以通过差分或模型拟合来进行去趋势。

![](img/Figure-3.11.jpg)

**图 3.11：** 柴油价格去趋势

##### 通过差分方法去趋势

在这种方法中，我们将创建一个新数据集，简单地获取当前观测值与之前观测值的差值。

**`Y’[t]=Y[t]−Y[t−1]`**

*图 3.12* 展示了如何使用差分对时间数据序列进行去趋势。

![](img/Figure-3.12.jpg)

**图 3.12：** 通过差分方法去趋势后的柴油价格数据集

```python
df_diesel_price = pd.read_csv("diesel_price.csv")
df_diesel_price.head()
```

![](img/Figure-3.13.jpg)

**图 3.13：** 通过差分方法去趋势后的柴油价格数据框

让我们绘制柴油价格：

```python
df_diesel_price["Diesel price"].plot()
```

![](img/Figure-3.14.jpg)

**图 3.14：** 柴油价格图

让我们绘制通过差分方法去趋势后的柴油价格：

```python
df_diesel_price["Detrend by a differencing"].plot()
```

![](img/Figure-3.15.jpg)

**图 3.15：** 通过差分方法去趋势后的柴油价格图

##### 通过模型拟合方法去趋势

在这种方法中，我们将创建一个新数据集，使用线性回归模型为数据集中的每个观测值获取预测值，并计算观测值（原始值）与线性回归模型预测值之间的差值，作为去趋势数据。

```python
Import numpy as np
import pandas as pd
import seaborn as sns
import warnings
import matplotlib.pyplot as plt
import seaborn as sns
import statsmodels.api as sm
warnings.filterwarnings('ignore')
from klearn.linear_model import LinearRegression
df_diesel_price = pd.read_csv("diesel_price.csv")
```

在现有数据框中添加 1 个滞后项，创建一列并应用简单的线性回归算法：

```python
df_diesel_price['Lag_1'] = df_diesel_price['Diesel price'].shift(1)
X = df_diesel_price.loc[:, ['Lag_1']]
X.dropna(inplace=True)
y = df_diesel_price.loc[:, 'Diesel price']
y, X = y.align(X, join='inner')
model = LinearRegression()
model.fit(X, y)
y_pred = pd.Series(model.predict(X), index=X.index)
```

你可以参考 *图 3.13：通过差分方法去趋势后的柴油价格数据框*，合并新的预测列后，数据框如下所示：

![](img/Figure-3.16.jpg)

**图 3.16：** 通过模型拟合方法去趋势后的柴油价格图

```python
df_diesel_price["Detrend After Predicted"].plot()
```

![](img/Figure-3.17.jpg)

**图 3.17：** 通过模型拟合方法去趋势后的柴油价格图

*图 3.18* 展示了如何将非平稳性转换为平稳性：

![](img/Figure-3.18.jpg)

**图 3.18：** 将非平稳性转换为平稳性

#### 变换

在这种技术中，对时间序列数据应用特定的变换，如下所示：

*   幂变换

    *   对数变换

    *   平方根

*   立方根

**幂变换**：平方根变换和对数变换属于一类称为幂变换的变换。

**平方根**：这是一种直接的方法，对柴油价格列应用 NumPy `sqrt` 函数。

```python
#Transformation - Square Root
df_log=np.sqrt(df_diesel_price["Diesel price"])
df_diff_diesel_price=df_log.diff().dropna()
```

应用平方根后的新数据框：

```python
df_diff_diesel_price.head(5)
```

```
1    0.213422
2   -0.083058
3   -0.103690
4   -0.004424
5    0.052526
Name: Diesel price, dtype: float64
```

**`注意：5 的平方根是 0.213422`**

让我们绘制 `df_diff_diesel_price`：

```python
df_diff_diesel_price.plot()
```

![](img/Figure-3.19.jpg)

**图 3.19：** 变换 - 平方根图（将非平稳性转换为平稳性）

**对数变换**：这是一种直接的方法，对柴油价格列应用对数函数。这里，每个变量 `x` 被替换为 `log(x)`，并绘制折线图和直方图。

```python
from matplotlib import pyplot
from math import exp
from the numpy import log
print("\t\t\t************************************************")
print("\t\t\t    Before and After Log - Transformation       ")
print("\t\t\t            Data Distribution                   ")
print("\t\t\t************************************************")
fig, ax = plt.subplots(2, 2)
### line plot
ax[0,0].plot(df_diesel_price["Diesel price"])
ax[0, 0].set_title('Before Transformation')
### histogram
ax[0,1].hist(df_diesel_price["Diesel price"])
ax[0,1].set_title('Before Transformation - Hist')
ax[1,0].plot(log(df_diesel_price["Diesel price"]))
ax[1,0].set_title('After Log Transformation')
### histogram
ax[1,1].hist(log(df_diesel_price["Diesel price"]))
ax[1,1].set_title('After Log Transformation - Hist')
#plotting the graphs in grid format
for axf in ax.flat:
    axf.set(xlabel='x-label', ylabel='y-label')
for axf in ax.flat:
    axf.label_outer()
```

下图展示了用于查看原始数据和对数变换后数据分布的图表。

```
************************************************
    Before and After Log - Transformation
            Data Distribution
***********************************************
```

![](img/Figure-3.20.jpg)

**图 3.20：** 对数变换 - （将非平稳性转换为平稳性）和直方图

**立方根**：这也与变量中的对数和平方根变换非常相似。

```python
print("\t\t\t************************************************")
print("\t\t\t    Before and After Cube root - Transformation ")
print("\t\t\t************************************************")
fig, ax = plt.subplots(2, 2)
### line plot
ax[0,0].plot(df_diesel_price["Diesel price"])
ax[0,0].set_title('Before Transformation')
### histogram
ax[0,1].hist(df_diesel_price["Diesel price"])
ax[0,1].set_title('Before Transformation - Hist')
ax[1,0].plot(np.cbrt(df_diesel_price["Diesel price"]))
ax[1,0].set_title('After Log Transformation')
### histogram
ax[1,1].hist(np.cbrt(df_diesel_price["Diesel price"]))
ax[1,1].set_title('After Cube Root Transformation - Hist')
#plotting the graphs in grid format
for axf in ax.flat:
    axf.set(xlabel='x-label', ylabel='y-label')
for axf in ax.flat:
    axf.label_outer()
```

下图展示了用于查看原始数据和立方根变换后数据分布的图表。

![](img/Figure-3.21.jpg)

**图 3.21：** 立方根变换 - （将非平稳性转换为平稳性）和直方图



**注意**：在时间序列分析中，将非平稳数据转换为平稳数据是一项强制性任务，我们有三种不同的方法将数据转换为平稳状态。差分法和去趋势法——通过差分方法，模型拟合法。变换法包括幂变换（对数变换和平方根变换）和立方根变换。

在我们探讨 AR、MA 和 ARMA 模型之前，你应该理解相关函数。

*   自相关函数（ACF）
*   偏自相关函数（PACF）

#### 自相关函数（ACF）

它衡量给定时间序列数据与该时间序列数据在不同间隔上的滞后版本之间的关联程度。简单来说，就是时间序列数据中两个值之间的相关系数。样本白噪声值在所有滞后阶数（除 0 外）上近似为 0。它关于正负滞后阶数是对称的。

```python
from statsmodels.graphics.tsaplots import plot_acf
plot_acf(df_diesel_price["Diesel price"])
plt.show()
plot_acf(df_diesel_price["Diesel price"], lags=30)
plt.show()
```

下图展示了自相关函数（ACF）的绘图：

![](img/Figure-3.22.jpg)

**图 3.22：** diesel_price 的 ACF

*图 3.23*展示了 30 个滞后阶数的自相关函数（ACF）绘图：

![](img/Figure-3.23.jpg)

**图 3.23：** diesel_price 在 30 个滞后阶数下的 ACF

#### 偏自相关函数（PACF）

PACF 比自相关函数更难理解一些，它衡量的是平稳时间序列与其自身滞后值之间的偏相关性。它描述了时间序列中一个观测值与之前时间步的观测值之间的关系，并移除了中间观测值的影响。

```python
from statsmodels.graphics.tsaplots import plot_pacf
plt.rc("figure", figsize=(8,5))
plot_acf(df_diesel_price["Diesel price"])
pyplot.show()
```

![](img/Figure-3.24.jpg)

**图 3.24：** diesel_price 在 10 个滞后阶数下的 PACF

### 结论

在本章中，我们详细讨论了时间序列分析及其重要性。我们探讨了各种时间序列组成部分——趋势、季节性和周期性模式——以及它们的比较。详细研究了平稳和非平稳时间序列数据，以及影响其特征的因素和检验方法 ADF 和 KPSS，并附有经典示例。

我们使用样本数据集及其可视化，尝试了将非平稳时间序列转换为平稳时间序列的各种技术——差分、去趋势和变换。我们还通过标准示例及其输出，了解了 ACF 和 PACF 以及如何处理时间序列数据。

本章将提供对时间序列数据及其组成部分、特征以及分析数据并将其转换为平稳形式的各种技术的扎实理解。

在下一章中，我们将讨论时间序列分析和预测的机遇与范围，以及它在商业和工业中的益处，例如零售业的价格预测、医疗保健领域的诊断和用药规划预测。我们还将讨论网络安全中的异常检测和汽车行业的预测性维护。本章还涵盖了时间序列预测的挑战和主要缺点。

### 要点回顾

在本章中，记住以下几点很重要，它们将在本书中随时用到：

*   通过经典示例理解时间序列分析及其重要性。
*   时间序列组成部分根据数据的性质进行分类。其主要组成部分是平稳性、趋势、季节性、周期性和不规则性。
*   非平稳性的根本原因是什么，给定数据中的统计组成部分`均值`、`方差`和`协方差`是什么。
*   使用`ADF`和`KPSS`等统计检验技术检查平稳性，以评估给定数据是否平稳。
*   `ADF`评估数据中存在单位根的原假设，而`KPSS`检验在假设方面与`ADF`检验相反。
*   我们正在检查原假设（H0）和备择假设（HA），以使用`ADF`和`KPSS`定义数据是平稳还是非平稳。
*   将非平稳数据转换为平稳数据是时间序列分析中的一项强制性任务。我们有三种不同的方法将数据转换为平稳状态。差分法和去趋势法——通过差分方法，模型拟合法。变换法包括幂变换（对数变换和平方根变换）和立方根变换。

# 第 4 章

## 时间序列分析与预测在各行业中的机遇

### 引言

在上一章中，我们非常详细地讨论了时间序列分析的背景及其重要性。我们深入探讨了时间序列组成部分——趋势、季节性、周期性模式和不规则性——并结合经典示例进行了清晰的理解。我们使用`ADF`和`KPSS`技术测试了数据的平稳性，将非平稳过程转换为平稳过程的技术，以及理解时间序列中的 ACF 和 PACF，以及它如何帮助理解时间序列数据及其平稳性视角。本章将帮助我们理解时间序列分析和预测在商业和工业中的机遇与范围，时间序列分析在预测中的益处，零售业的需求预测和价格预测，医疗保健领域的疾病诊断和用药规划预测，以及异常检测——网络安全、预测性维护，以及时间序列预测的挑战和主要缺点。

### 结构

在本章中，我们将讨论以下主题：

*   时间序列分析与预测（TSA&F）的机遇与范围
*   时间序列分析在预测中的范围和益处
*   时间序列预测的挑战和主要缺点
*   TSA&F 案例研究
    *   零售业的价格预测
    *   医疗保健领域的诊断预测
    *   预测性维护和异常检测

### TSA&F 的机遇与范围

时间序列分析和预测是基于历史时间戳数据的最佳机遇。它涉及通过历史时间序列分析构建时间序列分析和模型，以驱动未来的决策策略。

TSA&F 的机遇广泛且无限。以下领域正在利用其历史数据以获取益处并增强商业机会：

*   业务发展及其流程
*   医疗保健和医疗设备
*   银行和金融服务
*   天气预报和安全措施
*   制造过程和质量控制
*   零售产品、服务和预测
*   市场营销和销售分析与预测
*   预算和经济增长预测
*   订单管理和库存预测
*   社交媒体分析和预测

![](img/Fig-4.1.jpg)

**图 4.1：** TSA&F 的机遇

本章将从范围和用例的角度，探讨前面列表中提到的一些主要领域，以及 TSA&F 的功能模型和实现。

良好的预测依赖于干净、带时间戳的数据，并能识别历史数据中的真实趋势和模式。分析师可以区分随机波动和异常值，并能将真正的见解与季节性变化区分开来。时间序列分析的主要目标是展示基于数据的结果以及数据随时间的变化，数据的变化为我们指明了正确的方向，并引导我们进行合适的预测。有许多类型的 TSA&F 技术可用，如下所示：

*   自回归（AR）



*   移动平均线（MA）

*   自回归移动平均模型（ARMA）

*   自回归积分移动平均模型（ARIMA）

*   季节性自回归积分移动平均模型（SARIMA）

![](img/Fig-4.2.jpg)

**图 4.2：** 时间序列分析与预测技术

### 价格预测的范围

让我们来理解价格预测是如何运作的。

我们知道，机器学习模型在价格预测过程中同时运用数据分析和算法。

在数据分析中，我们研究历史数据中的价格，结合各国的经济增长率以及其他密切相关因素，从而制定出一个接近的价格值。

所有这些步骤都考虑了各种内部和外部因素，包括季节和需求，并在此基础上，试图推断消费者最可能购买什么。这可能是任何东西，比如家庭用品、在特定区域购房、心仪的汽车、自行车、服装选择、食物以及电影票。基于消费者的选择，所有行业的价格将被确定。

![](img/Fig-4.3.jpg)

**图 4.3：** 价格预测的范围

在机器学习过程中，我们可以使用回归分析，无论是简单线性回归还是多元线性回归。这里，我们预测的是一个自变量与一个或多个因变量之间的关系。其中，价格是自变量，其他变量是因变量。

自动化价格预测旨在开发一个模型，该模型能够在任何时间点无需任何人工干预即可找到最佳价格点。如果您正在寻找一种基于数据的可靠定价策略，那么这种方法正适合您。

**价格预测中预测的好处：**

*   更好地理解消费者群体

*   增加公司收入和边际利润

*   了解竞争对手的优势和劣势

*   预测财务风险并制定缓解流程

*   根据消费者对产品和服务的反应来差异化定价

### 预测在医疗诊断中的范围

在医疗保健行业，*健康预测*具有极高的价值，其最大需求是预测任何诊所的住院和门诊患者的未来健康事件或状况，从而为健康服务和医疗保健需求提供价值。

处理和实施健康预测，除了需要来自可靠来源的可信赖数据外，还需要为特定健康状况的预测选择正确的分析工具和技术，并保持一致性。

创建*机器学习*模型并提供远程医疗流程和服务的机会，通过诊所和医院的个性化治疗和医疗建议，可以降低风险并为患者提供适当的治疗。

![](img/Fig-4.4.jpg)

**图 4.4：** 预测在医疗诊断中的范围

健康预测描述了保障健康所必需的主要问题，这些问题是基于健康数据的属性、分类以及影响健康预测方法和治疗选择的预期。请记住，没有单一的方法可以推导出健康预测方法，因为它取决于多种因素，因此通常接受并遵循多种不同的方法来预测特定的健康状况。对于映射健康预测方法和通常应用于医疗保健问题和挑战的特定方法，没有确定的时间框架。

**医疗保健中预测的好处：**

*   为以患者为中心的服务提供高质量、持续的医疗保健服务

*   提供保护性、无风险的护理，并具有高诊断准确率

*   通过洞察驱动的方法大幅改善诊断和服务

*   显著提高运营能力和成本效益

*   为个体人群提供个性化和定制化的医疗护理

### 预测性维护的范围

在制造业中，确定设备的状况和性能是主要活动，这就是所谓的预测性维护；在这里，设备被评估以确定何时应进行维护。因此，它最大限度地减少了意外的设备停机时间，延长了设备生命周期，降低了维护成本，响应了工作订单流程，并加强了供应链等等。

我们知道，工业革命在过去许多年中已经到来，现在我们都处于工业 4.0 时代，即智能工厂、自主系统、物联网（IoT）、工业物联网（IIoT）和机器学习赋能的时代。由于这种赋能，制造业的预测性维护、生产力和质量都得到了极大改善。

![](img/Fig-4.5.jpg)

**图 4.5：** 连接制造业中的各个点

在机械设备中使用物联网或工业物联网传感器，并通过可编程接口控制器实现从这些传感器收集结果数据，数据以时间序列顺序收集和存储。借助数据分析生命周期，数据经过预处理、清理、分析，并应用于建模技术，然后提取洞察和预测，这些洞察和预测用于提供必要的维护决策。

该分析决定性地帮助我们获得关于设备及其整体状态的更多信息、洞察和预测。这将帮助制造车间运营团队在制造工厂发生意外异常之前确定设备的运行状况，并防止意外损失，从而提高服务和设备的质量。

预防性维护的主要目标是减少资产退化、减少停机时间和降低维护成本。

预防性维护是计划性维护，旨在提高公司资产、设备和基础设施的生存能力。它是维护设备或系统以防止故障的过程。该过程涉及一般维护，如清洁、润滑、更换和维修。

制造业中最广泛使用的传感器是热传感器和振动计。这些传感器与服务器设施一起安装在设备上，当设备通风口有过热危险时提供自动警报。振动计连接到离心泵电机上，根据历史数据识别加速度的异常峰值。

![](img/Fig-4.6.jpg)

**图 4.6：** 预测性维护系统

**预测性维护的好处：**

*   高质量、服务导向的单个设备，性能得到提升

*   保护性、无风险的设备，具有高绩效

*   防止设备故障并减少维护停机时间

*   降低备件成本并改善供应链管理

*   提高运营和维护效率

### 时间序列分析与预测的挑战

任何技术或方法在处理不可预测和不确定的场景时都有其局限性和挑战，就机器学习中的时间序列预测技术而言，也不例外。

对于何时应该或不应该使用时间序列分析和预测，没有明确的规则；这完全取决于数据和您能支持的模型。我们必须记住，并非所有机器学习模型都适用于每个数据集。此外，对于问题陈述以及提出问题和获得答案的能力，数据分析和机器学习团队必须清楚地理解，并选择时间序列分析和预测。

无论在任何领域，时间序列分析与预测的主要挑战如下：




*   **数据充分性与准确性：** 对于时间序列分析与预测（TSA&F），我们当然需要海量数据来确保准确性，因此数据收集是一项繁琐的任务。如果手头的数据量不足，那么其准确性可能就值得怀疑。

*   **假设：** 由于我们对任何预测方法都使用历史数据，这就会导致需要做出假设或进行粗略计算。这种方法在最坏的情况下会使我们的预测不准确。

*   **数据敏感性与异常值：** 有时历史数据中可能存在敏感的异常值，我们不可避免地需要将其从数据集中移除并继续分析，因为它可能会影响我们的分析和预测结果。

*   **更多的测试与训练：** 与其他数据源和问题陈述相比，TSA&F 可能需要更多的数据和精力来测试和训练模型。

![](img/Fig-4.7.jpg)

**图 4.7：** TSA&F 面临的挑战

### 案例研究

这里将介绍一些关于 TSA&F 的案例研究。

### 零售业中的价格预测与用例

每个业务领域都必须找到一种方法，在这个巨大的市场需求中维持自身生存，并与其他竞争对手保持高度竞争力。客户由于多种好处以及从市场可用的产品和服务列表中进行选择的机会，会试图坚持使用特定的产品。这可能是因为价格降到了他们的预算范围内，并且他们可以轻松地从市场（无论是实体店还是在线）获得这些产品，同时还能享受额外的优惠和返现选项。

但是，零售商和卖家必须提供在所需利润预测下的最佳可能价格；这个价格对公司来说应该是有竞争力的，并能满足所有市场需求。

价格预测是任何行业，特别是零售业中的主要工作之一。这个关键因素与在高度竞争的市场中增加客户对产品的参与度以及对制造商和生产商的忠诚度成正比。

产品的价格应反映使用从内部历史数据（与早期销售相关）中收集的精确数据得出的商品和服务价格，并用于预测预期销售。客户更有可能信任产品和公司的业务流程。

数据分析和机器学习帮助我们使用各种工具和技术来预测价格。价格预测使用不同的算法，根据产品的特性、需求和趋势来分析其在市场中的产品和服务。最终，机器学习模型预测并推荐价格，以在不同层面上吸引客户并最大化销售。我们将在后续章节中讨论本章的理论部分，并深入探讨技术实现。

三种基本的价格预测类型如下：

*   定性技术

*   时间序列分析与预测，

*   因果模型。

我们有一系列经过验证的高级技术可用于预测，如下所示，大多数行业都在使用它们。我们将在后续章节中详细讨论所有 TSA&F 技术。

**让我们讨论如何为价格预测创建工作流程：**

这种价格预测也称为**预测性定价**或**价格预测**。通常，这对我们大多数人来说可能是持怀疑态度的。因此，请记住，价格预测是对当前情况下客户对预期产品和服务需求数量的估计，以及在一段时间内提供的销售或服务将是季节性和常规性的。在预测市场上任何高需求产品的价格时，所有这些因素都必须考虑在内。

![](img/Fig-4.8.jpg)

**图 4.8：** 零售业中的价格预测与用例

这还将包括产品成本，以及公司推导出的估计利润。

要构建工作流程，以下是您需要处理并创建价格预测的典型步骤：

*   收集历史数据需求和销售报告（数据集）

    *   列出产品和服务

    *   当前市场对产品和服务的近似需求

    *   确定产品或服务的成本

*   使用所需步骤设置机器学习流程（此流程在所有用例中通用）

![](img/Fig-4.9.jpg)

**图 4.9：** 用于预测的机器学习生命周期流程

### 探索性数据分析与平稳性分析

在*第 2 章，用于时间序列数据分析的 Python*和*第 3 章，时间序列分析及其组成部分*中，我们已经详细讨论了时间序列分析和数据平稳性测试方法的各个方面，包括将非平稳过程转换为平稳过程，以及大量的示例代码和可视化。

给定的柴油价格数据集如*图 4.10*所示，我们对此非常熟悉。预测将由与日期相关的历史数据决定。

![](img/Fig-4.10.jpg)

**图 4.10：** 柴油价格数据集

将线性回归算法应用于给定数据集后，每一行的预测价格结果将如*图 4.11*所示。

![](img/Fig-4.11.jpg)

**图 4.11：** 带有预测列的柴油价格数据集

**价格预测系统的优势：**

*   数据科学技术用于在单一位置分析多个数据源并提取洞察和关联性

*   以高精度改进价格预测和利润率

*   理解产品和服务的价格波动

*   机器学习算法有助于定期观察价格波动并预测价格

### 医疗保健中的诊断预测与用例

在上一节中，我们讨论了零售业中的价格预测以及柴油价格预测。现在，医疗保健中的诊断预测是 TSA&F 方面的另一个主要优势。让我们将经典用例引入医疗保健领域。

在医疗保健行业，随着人类寿命在个体和群体水平上的增加，数据分析和机器学习技术已经发生了潜在的巨大变革。本质上，它以趋势和模式的形式识别洞察，帮助我们更快地诊断和预防疾病，提高患者的生活质量和宝贵的护理质量。

在医疗保健领域，需要借助大量周期性和趋势的时间序列方法进行准确的预测。最有可能的是，ARIMA 通常用于短期预测。因此，为了进一步扩展预测并提高准确性，提出的混合模型整合了**ARIMA**和**自适应滤波**方法。这里，首先使用 ARIMA 模型识别给定时间序列数据的趋势及其模型参数。然后，通过自适应滤波方法对这些参数进行校正以减少噪声。

![](img/Fig-4.12.jpg)

**图 4.12：** 使用逻辑回归进行医疗保健诊断

我们知道，我们吃的食物被分解成多个层次的葡萄糖，这些葡萄糖会释放到你的血液中。当血糖水平升高时，表明你的胰腺释放胰岛素，这可能会使患者的生命面临危险问题的风险，包括中风、视力、肾脏和心脏疾病。

对于我们的用例，我们将使用`diabetes_analysis.csv`文件。在此分析中，让我们仅考虑几列，并使用逻辑回归预测患者是否患有糖尿病。

![](img/Fig-4.13.jpg)

**图 4.13：** `diabetes_analysis.csv`数据框

在删除列之前，让我们了解所有列之间的关系，以下热图显示，葡萄糖与糖尿病之间存在高度相关性（0.49）：

![](img/Fig-4.14.jpg)





**图 4.14：** `diabetes_analysis.csv` 数据框热力图

因此，移除相关性较低的列，保留数据框中的其余列：

![](img/Fig-4.15.jpg)

**图 4.15：** 删除列后的 `diabetes_analysis` 数据框

分析各列，并使用随机森林分类器在列集合中找出重要特征的诊断结果。

![](img/Fig-4.16.jpg)

**图 4.16：** `diabetes_analysis` 中的重要特征

完成所有这些分析后，你将得到如下预测结果，这有助于我们理解散点图可视化，你可以结合理解蓝色和橙色分别代表的实际值和预测值。

![](img/Fig-4.17.jpg)

**图 4.17：** `diabetes_analysis` 预测结果

*图 4.18* 展示了 `diabetes_analysis` 预测结果：

![](img/Fig-4.18.jpg)

**图 4.18：** 散点图中的 `diabetes_analysis` 预测结果

当然，我们可以使用以下机器学习模型来预测患者是否患有糖尿病：

*   决策树分类器

*   AdaBoost 分类器

*   梯度提升分类器

*   K-近邻分类器

**医疗诊断预测的好处：**

*   糖尿病的早期预测有助于改善治疗

*   实验结果和糖尿病预测显示出很高的准确性

*   预测有助于我们对糖尿病类型进行分类并选择适当的治疗方案

*   研究人员有机会比较和区分患者的血糖水平，并监测器官功能。

### 预测性维护与异常检测用例

在制造业中，确定设备的状况和性能是主要活动；这就是所谓的预测性维护。有各种组件和参数帮助我们监测每台设备的性能。

*   振动传感器

*   声音传感器

*   电流传感器

*   热传感器

![](img/Fig-4.19.jpg)

**图 4.19：** 制造业传感器

机器学习流程中的预测性维护和异常检测已在 *图 4.20* 的框图中说明。这与其他机器学习生命周期过程非常相似。观察连接在电机上的传感器发出的声音并发现异常：

![](img/Fig-4.20.jpg)

**图 4.20：** 机器学习流程的预测性维护与异常检测

*图 4.21* 描绘了在电机中观察到的异常：

![](img/Fig-4.21.jpg)

**图 4.21：** 电机中的异常观察

这里我们有振动传感器的读数和以秒为单位的时间观察。我们可以看到在第 45 秒出现了一个峰值，传感器的读数为 2.5 Hz，这是一个异常。

![](img/Fig-4.22.jpg)

**图 4.22：** 振动与时间的可视化

这里我们有温度传感器的读数和以秒为单位的时间观察。我们可以看到在第 80 分钟出现了一个峰值，温度传感器的读数为 35°C。

![](img/Fig-4.23.jpg)

**图 4.23：** 温度与时间的可视化

同样，我们可以绘制其他参数的图表，并衡量制造工厂中设备的性能。

**预测性维护与异常检测的好处：**

*   定期监测设备性能和健康状况

*   通过可视化清晰地捕捉到异常检测

*   减少维护停机时间和成本

### 结论

在本章中，我们讨论了时间序列分析和预测在各个行业中的机会。我们理解了时间序列分析与预测的机会和范围。我们对使用柴油销售进行价格预测及其成果和益处、使用糖尿病进行医疗诊断预测及其在医疗行业中的益处，以及制造业中的预测性维护进行了详细的研究，并探讨了时间序列分析与预测面临的挑战。

我们尝试了来自不同领域的各种案例研究：价格预测、医疗诊断预测、预测性维护和异常检测。

本章将为时间序列分析和预测机会及其执行提供扎实的理解。

在下一章中，我们将了解时间序列中的统计推断及其特性，探索时间序列的幂变换、对数变换和 Box-Cox 变换的形状。我们还将探索预测指标，并理解朴素预测、单变量模型和多变量模型。

### 要点回顾

在本章中，记住以下几点很重要，它们将在本书中随时用到：

*   各行业的时间序列分析与预测机会

    *   医疗保健和医疗仪器

    *   制造流程和质量控制

    *   零售产品、服务和预测

*   范围

    *   价格预测及其益处

    *   医疗诊断预测及其益处

    *   预测性维护

*   时间序列分析与预测面临的挑战

*   各种案例研究

    *   零售价格预测

    *   医疗诊断预测

    *   预测性维护与异常检测

# 第 5 章

## 探索时间序列分析与预测的各个方面

### 引言

在上一章中，我们详细讨论了时间序列分析和预测在各个行业中的机会。对价格预测、医疗诊断预测和制造业预测性维护进行了详细的研究和用例分析。探讨了时间序列分析与预测的挑战和益处。本章将帮助我们理解时间序列分析的统计推断和时间序列的统计特性。深入研究时间序列中的形状并探索预测指标。概述朴素预测和预测指标。理解单变量和多变量模型。快速浏览各种类型的预测方法和时间序列分析。

### 结构

在本章中，我们将讨论以下主题：

*   理解时间序列分析

*   时间序列中的统计推断及其特性

*   研究时间序列中的形状

    *   幂变换

    *   对数变换

    *   Box-Cox 变换

*   变换

    *   时间序列的 Box-Cox 变换

*   探索预测指标和朴素预测

*   理解单变量和多变量模型

### 理解时间序列分析

我们从 *第 1 章，Python 及其用于数据科学和机器学习项目的关键包简介* 开始就一直在讨论时间序列分析，这基本上是数据点在数量和质量上的顺序排列，这些数据是从各种来源在一段时间或间隔内收集和预处理的。间隔可以是分钟、小时、天、周、月和年。我们可以使用 Python 库生成各种可视化图表。时间序列分析采取明确的步骤来提取见解，并以重要的方法推导统计推断及其特性。




大量网络应用通过人工干预生成海量数据；这些应用可能涉及商业、社交和教育领域，例如银行、股票、在线交易、Facebook、Twitter、Gmail、拍卖网站以及大学和学校网站。制造业设备可以捕获温度、声音、振动、电流等数据，并通过各自的传感器设备进行传输，这些设备正是工业物联网（IIoT）设备。这些设备持续从设备中提取数据，在医疗保健领域，设备同样帮助我们将带有时间戳的数据传输到数据分析服务器。我们将利用所有这些数据进行时间序列数据分析。让我们先总体了解统计分析，然后探索时间序列中的统计推断及其特性。

统计推断是一种数学方法，它将这些方法应用于数据，并分析数据集潜在的推断属性。通常，它指的是为本次分析所考虑的样本总体的属性，例如，通过检验均值、中位数、众数、四分位距、标准差、方差以及假设检验（Z、F 和 T 检验）并得出估计值。

## 统计分析

统计学是数学的一个分支，也是数据分析、数据科学和机器学习的支柱（*图 5.1*）。我们使用各种数据集进行了多次统计分析，并利用数值数据绘制了趋势和模式。它可以分为两大类：**描述性统计**和**推断性统计**。这也被称为定量分析。

![](img/Fig-5.1.jpg)

**图 5.1：** 统计学如何演变为数据分析和数据科学

*   **描述性统计**：这是一种描述数据集特征并以统计方式展示数据集含义的技术。它从数值计算、表格和可视化图表的角度，描述每一列的度量以及总体的描述。这种技术进一步分为三种类型：分布、集中趋势度量和离散度度量。我们可以使用描述性统计来描述数据集中的单个样本和整个总体。

![](img/Fig-5.2.jpg)

**图 5.2：** 描述性统计

让我们使用 Pandas 在柴油数据集上进行描述性统计。

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
%matplotlib inline

df_diesel_price = pd.read_csv("diesel_price.csv")
df_diesel_price.describe()
```

![](img/Fig-5.3.jpg)

**图 5.3：** 柴油数据集的描述性统计

按价格分组并查找描述性统计：

```python
grouped_data = df_diesel_price.groupby(["Diesel price"])
grouped_data["Diesel price"].describe().head()
```

![](img/Fig-5.4.jpg)

**图 5.4：** 按价格分组的柴油数据集描述性统计

### 集中趋势度量

均值、中位数和众数是集中趋势度量的组成部分。每个都有其特点。

```python
df_diesel_price["Diesel price"].mean()
```

**输出**

```
6.205151515151515
```

```python
df_diesel_price["Diesel price"].median()
```

**输出**

```
5.95
```

```python
df_diesel_price["Diesel price"].mode()
```

**输出**

```
0    5.10
1    5.13
```

### 离散度度量

我们可以使用极差、方差、标准差和四分位距来计算数据集的离散度度量。

```python
df_diesel_price["Diesel price"].var()
```

**输出**

```
2.60
```

```python
df_diesel_price["Diesel price"].std()
```

**输出**

```
1.61
```

```python
df_diesel_price["Diesel price"].quantile([.25, .5, .75])
```

**输出**

```
0.25    5.12
0.50    5.95
0.75    7.08
Name: Diesel price, dtype: float64
```

```python
df_diesel_price["Diesel price"].max()
```

**输出**

```
9.59
```

```python
df_diesel_price["Diesel price"].min()
```

**输出**

```
3.2
```

```python
print("##############################################")
print("        Measures of central tendency          ")
print("Mean:",np.mean(df_diesel_price["Diesel price"], axis=0))
print("Median:",np.median(df_diesel_price["Diesel price"], axis=0))
#print("Mode:",np.mode(df_diesel_price["Diesel price"], axis=0))
print("##############################################")
print("\n############################################")
print("            Measures of variability           ")
print("Variance:",df_diesel_price["Diesel price"].var())
print("Standard deviation:", np.std(df_diesel_price["Diesel price"], axis=0, ddof=1))
print("Range:", np.ptp(df_diesel_price["Diesel price"], axis=0))
print("Interquartile range:",np.quantile(df_diesel_price["Diesel price"],[.25, .5, .75], axis=0))
print("############################################")
```

**输出**

```
##############################################
     Measures of central tendency
Mean: 6.205151515151515
Median: 5.95
##############################################
############################################
         Measures of variability
Variance: 2.5989195075757574
Standard deviation: 1.6121164683656568
Range: 6.39
Interquartile range: [5.12 5.95 7.08]
############################################
```

### 箱线图

箱线图是一种描述性统计图，用于表示数据在数据集中的分布情况，涵盖五个不同的点——最小值、最大值、中位数、下四分位数和上四分位数，并便于从图中识别异常值。

![](img/Fig-5.5.jpg)

**图 5.5：** 柴油价格箱线图及其组成部分

```python
sns.boxplot(x="Diesel price",data=df_diesel_price)
```

![](img/Fig-5.6.jpg)

**图 5.6：** 柴油价格箱线图

### 直方图

直方图是一种描述性统计图，用于表示数据在数据集中的单变量分布情况。它绘制了每个区间内的频率和变量计数。

```python
df_diesel_price["Diesel price"].hist()
```

![](img/Fig-5.7.jpg)

**图 5.7：** 柴油价格直方图

### 推断性统计

推断的含义是**猜测**估计。推断性统计这个术语将样本总体转化为基于概率的数据集预测。这里是从数据集中考虑作为总体的一个随机样本，用于进行推断，这个推断将被视为对样本总体的预测。在本次练习中，数据分析师将处理一个小样本而不是整个总体，因为概率是来自总体的概括结果。我们应该记住，推断统计的准确性完全取决于数据样本，它代表了更大的总体。

这种技术进一步分为三种类型，包括回归分析、假设检验和置信区间。

![](img/Fig-5.8.jpg)

**图 5.8：** 推断性统计

### 回归分析

回归模型显示了因变量与单个自变量或一组自变量之间的关系。其中因变量总是根据自变量而变化或反应。它进一步分为最小二乘、有序、线性-简单、多元和逻辑回归。最广泛使用的是线性回归。

### 线性模型

直线方程表示为 `Y = mX+b`。

![](img/Fig-5.9.jpg)

**图 5.9：** 回归分析 - 线性方程（简单）

![](img/Fig-5.10.jpg)

**图 5.10：** 回归分析 - 线性图

其中，因变量标记为 `Y`，正在被预测，而其他自变量组在多元回归中标记为 `X1`、`X2`... `Xn`。

`Y = β0 + β1X1 + β2X2 + ··· βkXk +error noise`

![](img/Fig-5.11.jpg)




**图 5.11：** 回归分析 – 线性方程（多元）

**逻辑斯蒂模型**

在逻辑斯蒂模型中，输入可以是连续的或离散的，并处理分类因变量。变量的性质可以是二元格式，如是/否、男/女、0/1，并且拟合到 **S 形曲线**，在基于概率的分类模型中非常强大。

![](img/Fig-5.12.jpg)

**图 5.12：** 回归分析 – 逻辑斯蒂

## 假设检验

假设检验用于检验从大型总体数据集中抽取的样本所做的假设，并做出统计决策。最终的假设是基于检验结果的值做出的，它可能是单尾或双尾临界区域，以及置信区间。

在假设中，我们有 Z 检验、T 检验和 F 检验，每种检验都有其特点。

**T 检验：** T 检验可以根据情况作为单组或成对组进行。具体来说，当数据样本量小于 30 时使用，并用于比较样本和总体的均值，而总体方差未知的情况。

**条件**

*   原假设 (H0)：μ = μ[0]

*   备择假设 (H1)：μ > μ[0]

**单样本 T 检验**

```python
import scipy.stats as stats
import pandas as pd
print("######################")
print("One Sample T-test")
print("######################")
t_statistic, p_value = stats.ttest_1samp(a=df_diesel_price["Diesel price"], popmean=6.2)
print("Statistic:",round(t_statistic,2))
print("p-value:",round(p_value,2))
```

**输出**

```
######################
One Sample T-test
######################
Statistics : 0.02
p-value: 0.99
```

单样本 T 检验观察结果：

由于 p 值大于 0.05，我们接受 **原假设** 并拒绝 **备择假设**。要理解原假设和备择假设 – *第 3 章 - 时间序列分析及其组成部分*。

**双样本 T 检验**

```python
import scipy.stats as stats
df_diesel_price_set1 =
np.array([5,6,5.6,5.12,5.1,5.34,5.45,4,6.17,4.6,3.2,5.13,4.99,5.2,6.08,5.95,5.13,4.8])
df_diesel_price_set2  = np.array([5.1,5.67,5.98,6.04,6.89,7.37,7.85,8.64,9.59,9.11,9.27,
9.36,7.69,6.27])
print("###############################")
print("Mean for price set 1 and 2")
print("###############################")
print(np.mean(df_diesel_price_set1))
print(np.mean(df_diesel_price_set2))
print("\n\n###############################")
print("Two-Sample T-Test")
print("###############################")
stats.ttest_ind(a=df_diesel_price_set1, b=df_diesel_price_set2, equal_var=True)
```

**输出**

```
###############################
Mean for price set 1 and 2
###############################
5.158888888888889
7.487857142857142
###############################
Two-Sample T-Test
###############################
Ttest_indResult(statistic=-5.684148079534916, pvalue=3.38088331693646e-06)
```

双样本 *t* 检验观察结果：

*   H(0) => µ1 = µ2（集合 1 的均值等于集合 2 的均值）

*   H(A) => µ1 ≠ µ2（集合 1 的均值不等于集合 2 的均值）

这里，由于 p 值 (3.38088) 大于 alpha = 0.05

且均值不相等，所以我们不能拒绝原假设。

**Z 检验：** 当样本总体中存在以下条件时使用此检验

*   如果样本量大于或等于 30

*   当数据服从正态分布时

*   样本和总体的均值相等

*   当总体方差已知时

**条件**

*   原假设：H0 μ = μ0

*   备择假设：H1 μ > μ0

如果 z 统计量大于 z 临界值，则 **拒绝原假设**。

**单样本 Z 检验**

```python
import pandas as pd
from scipy import stats
from statsmodels.stats import weightstats as stests
ztest, pval = stests.ztest(df_diesel_price["Diesel price"], x2=None, value=6.2)
print("#######################")
print("   One-sample Z test   ")
print("#######################")
print(float(pval))
if pval<0.05:
    print("p-value <0.05 \nReject null hypothesis")
else:
    print("p-value >0.05 \nAccept null hypothesis")
```

**输出**

```
#######################
   One-sample Z test   
#######################
0.9853542637672824
p-value >0.05
Accept null hypothesis
```

**双样本 Z 检验**，类似于这里的 T 检验，用于判断两组的总体样本均值是否相等。

```python
ztest, pval1 = stests.ztest(df_diesel_price_set1, x2=df_diesel_price_set2, value=0,alternative='two-sided')
print("#######################")
print("   Two-sample Z test   ")
print("#######################")
print(float(pval1))
if pval<0.05:
    print("p-value <0.05 \nReject null hypothesis")
else:
    print("p-value >0.05\nAccept null hypothesis")
```

**输出**

```
#######################
   Two-sample Z test   
#######################
1.3146633287005285e-08
p-value >0.05
Accept null hypothesis
```

**F 检验：** 当两个样本的方差存在差异时，我们必须使用 F 检验。

**条件**

*   原假设 (H0) σ[1]² = σ[2]²

*   备择假设 (H1) σ[1]² > σ[2]²

```python
import numpy as np
import scipy.stats
print("#########################")
print(" Variance of set 1 and 2")
print("#########################")
print(np.var(df_diesel_price_set1))
print(np.var(df_diesel_price_set2))
f_test = np.var(df_diesel_price_set1, ddof=1)/np.var(df_diesel_price_set2, ddof=1)
nun = np.array(df_diesel_price_set1).size-1
dun = np.array(df_diesel_price_set2).size-1
p_value = 1-scipy.stats.f.cdf(f_test, nun, dun)
print("\n#######################")
print("   F test   ")
print("#######################")
print(float(p_value))
if p_value<0.05:
    print("p-value <0.05 \nReject null hypothesis")
else:
    print("p-value >0.05\nAccept null hypothesis")
```

**输出**

```
#########################
The variance between sets 1 and 2
#########################
0.5110987654320989
2.175831122448979
#######################
   F test   
#######################
0.9971210073821054
p-value >0.05
Accept null hypothesis
```

p 值为 0.997，因此接受原假设，集合 1 和集合 2 的方差不相等。

**方差分析 (ANOVA) 检验：** 这是一种参数检验，用于检验三个或更多组之间是否存在统计学上的显著差异。我们可以将此检验视为 **综合检验**，因为它检验的是多个组的整体样本差异，并展示出哪个组不同。

**条件**

*   原假设：H0 μ[1] = μ[2] = μ[3] = … = μ[n]

*   备择假设：H1 - 其中一组的均值与其他组不同。

```python
### Importing library
from scipy.stats import f_oneway
df_diesel_price_set1 = np.array([5,6,5.6,5.12,5.1,5.34,5.45,4,6.17])
df_diesel_price_set2 = np.array([4.6,3.2,5.13,4.99,5.2,6.08,5.95,5.13,4.8])
df_diesel_price_set3 = np.array([5.1,5.67,5.98,5.34,5.45,4,6.17])
df_diesel_price_set4 = np.array([7.37,7.85,8.64,9.59,9.11,9.27])
print("###############################")
print("      Mean for all 4 sets     ")
print("###############################")
print(np.mean(df_diesel_price_set1))
print(np.mean(df_diesel_price_set2))
print(np.mean(df_diesel_price_set3))
print(np.mean(df_diesel_price_set4))
print("\n\n#########################")
print("The one-way ANOVA Test")
print("#########################")
f_oneway(df_diesel_price_set1, df_diesel_price_set2, df_diesel_price_set3, df_diesel_price_set4)
```

**输出**

```
###############################
      Mean for all 4 sets     
###############################
5.308888888888889
5.0088888888888885
5.387142857142857
8.638333333333334
#########################
The one-way ANOVA Test
#########################
F_onewayResult(statistic=32.931723147830255, pvalue=3.6217439172213854e-09)
```




p 值大于 0.05，因此我们接受原假设。

**注意**：统计学是数学的一个分支，也是数据分析的支柱。它可分为两大类：描述性统计和推断性统计。这也被称为定量分析。描述性统计：分布、集中趋势度量和变异性；推断性统计：回归、不同的假设检验和置信区间。

## 置信区间

在统计学中，有三种类型的统计区间：置信区间、预测区间和容差区间。本书将重点讨论置信区间。我们拥有介于数据和数据样本之间的区间，这些区间包含真实的总体。

这种统计区间用于估计样本的未知总体值并估计均值。置信区间有两种类型，即 z 区间和 t 区间。

| z-区间 | 总体标准差 |
| t-区间 | 样本标准差 |

**z-区间（总体标准差）**：这是一个参数，定义为参数与统计量之间的差异，由总体中的单个样本计算得出。

![](img/Fig-5.13.jpg)

**图 5.13：** 总体标准差

*x* - 总体的个体值

*n* - 总体中的值计数

µ - 总体平均值

**t-区间（样本标准差）**：它具有更大的变异性，由总体中的个体计算得出，并取决于样本。样本标准差大于总体标准差。

![](img/Fig-5.14.jpg)

**图 5.14：** 样本标准差

![](img/166.jpg) - 样本平均值

*x* - 样本的个体值

*n* - 样本中的值计数

### 以电机速度评估置信区间

对于一个简单的用例，假设制造工厂中电机的速度，生产线-1 的差异为 960 rpm 和 980 rpm，生产线-2 的差异为 1080 rpm 和 1100 rpm。

在这两种情况下，rpm 是相同的。随着样本数量的增加，置信区间的长度会减小。

![](img/Fig-5.15.jpg)

**图 5.15：** 以电机速度评估置信区间

统计区间提供了一种量化基于随机样本数据对总体标量量不确定性的方法。统计区间是一个范围，包含下限和上限，预期以一定的置信度包含真实的总体值。

### 研究时间序列的形状

在时间序列分析中，数据点是按固定间隔从各种来源准备的数量序列，或跟踪一段时间内的变化。我们已经讨论了不同时间间隔（分钟、小时、天、周、月、年）的各种可视化技术。当我们想要对时间序列数据进行分类时，有多种可用选择，其中包括 K 近邻（KNN），它支持大量数据以及不同的弹性距离方法的特定度量，并用于识别数据集中的类别，以下供参考。

*   动态时间规整（`DTW`）
*   时间规整编辑（`TWE`）
*   复杂度不变距离（`CID`）

我们知道时间序列数据具有高维性，需要大量的训练时间、空间复杂性、高计算内存和分类准确性，以满足从数据集中提取洞察的要求。在这种情况下，Ye 和 Keogh 提出了`Shapelets`概念，并解决了这些边界和挑战。这个概念比其他分类器算法更准确、更快。

在这个概念中，形状可以转换为一维时间序列数据描述。在这种情况下，从不同物种中取了叶子样本。下面的*图 5.16*显示了马鞭草叶子作为时间序列形状的形状子。这些形状子的详细研究超出了本范围，因为正在进行多项研发。这只是您对形状子理解的一个片段。

![](img/Fig-5.16.jpg)

**图 5.16：** 马鞭草叶子作为时间序列形状的形状子

### 时间序列分析与预测的变换

在时间序列分析与预测中，变换数据是推荐的活动，以去除噪声并改进时间序列预测。我们在*第 3 章，时间序列分析及其组成部分*中讨论了各种变换，如幂变换、对数、平方根和立方根。在本章中，我们将看到一些更高级的版本。

在这种技术中，对时间序列数据应用某些变换，技术如下：

*   幂变换
    *   对数变换
    *   平方根
*   立方根

**幂变换：** 平方根变换和对数变换属于称为幂变换的一类变换。

**平方根：** 这是在柴油价格列上应用`NumPy` `sqrt`函数的直接方法。

```python
#Transformation - Square Root
df_log=np.sqrt(df_diesel_price[“Diesel price”])
df_diff_diesel_price=df_log.diff().dropna()
```

应用平方根后的新数据框

```python
df_diff_diesel_price.head(5)
```

```
1    0.213422
2   -0.083058
3   -0.103690
4   -0.004424
5    0.052526
Name: Diesel price, dtype: float64
```

**`注意：5 的平方根是 0.213422`**

让我们绘制`df_diff_diesel_price`

```python
df_diff_diesel_price.plot()
```

![](img/Fig-5.17.jpg)

**图 5.17：** 变换 - 平方根图（将非平稳转换为平稳）

**对数变换：** 这是在柴油价格列上应用对数函数的直接方法。这里，每个变量`x`被替换为`log(x)`，并绘制线图和直方图。

```python
from matplotlib import pyplot
from math import exp
from the numpy import log
print(“\t\t\t************************************************”)
print(“\t\t\t    Before and After Log - Transformation       “)
print(“\t\t\t            Data Distribution                   “)
print(“\t\t\t************************************************”)
fig, ax = plt.subplots(2, 2)
### line plot
ax[0,0].plot(df_diesel_price[“Diesel price”])
ax[0, 0].set_title(‘Before Transformation’)
### histogram
ax[0,1].hist(df_diesel_price[“Diesel price”])
ax[0,1].set_title(‘Before Transformation - Hist’)
ax[1,0].plot(log(df_diesel_price[“Diesel price”]))
ax[1,0].set_title(‘After Log Transformation’)
### histogram
ax[1,1].hist(log(df_diesel_price[“Diesel price”]))
ax[1,1].set_title(‘After Log Transformation - Hist’)
#plotting the graphs in a grid format
for axf in ax.flat:
    axf.set(xlabel=’x-label’, ylabel=’y-label’)
for axf in ax.flat:
    axf.label_outer()
```

*图 5.18*显示了查看数据原始分布和对数变换后分布的图。

```
************************************************
Before and After Log - Transformation
Data Distribution
***********************************************
```

![](img/Fig-5.18.jpg)

**图 5.18：** 对数变换 - （将非平稳转换为平稳）和直方图

**立方根：** 这也与变量中的对数和平方根变换非常相似。

```python
print(“\t\t\t************************************************”)
print(“\t\t\t    Before and After Cube root - Transformation “)
print(“\t\t\t************************************************”)
fig, ax = plt.subplots(2, 2)
### line plot
ax[0,0].plot(df_diesel_price[“Diesel price”])
ax[0,0].set_title(‘Before Transformation’)
### histogram
ax[0,1].hist(df_diesel_price[“Diesel price”])
ax[0,1].set_title(‘Before Transformation - Hist’)
ax[1,0].plot(np.cbrt(df_diesel_price[“Diesel price”]))
```




`ax[1,0].set_title('对数变换后')`

`# 直方图`

`ax[1,1].hist(np.cbrt(df_diesel_price["Diesel price"]))`

`ax[1,1].set_title('立方根变换后 - 直方图')`

`# 以网格格式绘制图形`

`for axf in ax.flat:`

`axf.set(xlabel='x 轴标签', ylabel='y 轴标签')`

`for axf in ax.flat:`

`axf.label_outer()`

下图图 5.19 展示了用于查看原始数据和立方根变换后数据分布的图表。

![](img/Fig-5.19.jpg)

**图 5.19：** 立方根变换 - （将非平稳数据转换为平稳数据）及直方图

### Box-Cox 变换

这种变换是一种高度可配置的数据变换方法，通过为 lambda (λ) 设置不同的配置值，可以得到不同的变换结果，包括对数变换和平方变换，其取值范围为 -1 到 1，间隔为 0.5。变换后序列的结果是线性和均匀分布的，具体取决于数据是来自设备生成还是人工干预。

`scipy.stats` 库提供了一个 `Box-Cox` 函数，根据 lambda 的值，我们可以对样本数据集提取不同的变换和分布。

| **Lambda (λ) 值** | **变换模式** |
| --- | --- |
| -1.0 | 倒数变换 |
| -.05 | 倒数平方根变换 |
| 0.0 | 对数变换 |
| 0.5 | 平方根变换 |
| 1.0 | 无变换 |

**表 5.1：** Box-Cox 变换

Box-Cox 变换实现：

```python
print("##################################################")
print("Box-Cox Transformation Implementation (Lamda -1)  ")
print("#################################################")
df_diesel_price["Diesel price"] = boxcox(df_diesel_price["Diesel price"], lmbda=-1)
pyplot.figure(1)
pyplot.subplot(211)
pyplot.plot(df_diesel_price["Diesel price"] )
pyplot.subplot(212)
pyplot.hist(df_diesel_price["Diesel price"] )
pyplot.show()
```

**输出**

```
##################################################
Box-Cox Transformation Implementation (Lamda -1)
#################################################
```

![](img/Fig-5.20.jpg)

**图 5.20：** Box-Cox 变换实现 (Lambda -1)

```python
print("#####################################################")
print("Box-Cox Transformation Implementation (Lamda -0.5)   ")
print("#####################################################")
df_diesel_price["Diesel price"] = boxcox(df_diesel_price["Diesel price"], lmbda=-0.5)
pyplot.figure(1)
pyplot.subplot(211)
pyplot.plot(df_diesel_price["Diesel price"] )
pyplot.subplot(212)
pyplot.hist(df_diesel_price["Diesel price"] )
pyplot.show()
```

**输出**

```
#####################################################
Box-Cox Transformation Implementation (Lamda -0.5)
#####################################################
```

![](img/Fig-5.21.jpg)

**图 5.21：** Box-Cox 变换实现 (Lambda -0.5)

```python
from scipy.stats import boxcox
from matplotlib import pyplot
print("#####################################################")
print("Box-Cox Transformation Implementation (Lamda 0.0 )   ")
print("#####################################################")
df_diesel_price["Diesel price"] = boxcox(df_diesel_price["Diesel price"], lmbda=0.0)
pyplot.figure(1)
### 折线图
pyplot.subplot(211)
pyplot.plot(df_diesel_price["Diesel price"] )
### 直方图
pyplot.subplot(212)
pyplot.hist(df_diesel_price["Diesel price"] )
pyplot.show()
```

**输出**

```
#####################################################
Box-Cox Transformation Implementation (Lamda 0.0 )
#####################################################
```

![](img/Fig-5.22.jpg)

**图 5.22：** Box-Cox 变换实现 (Lambda 0.0)

```python
print("##################################################")
print("Box-Cox Transformation Implementation (Lamda 0.5)  ")
print("#################################################")
df_diesel_price["Diesel price"] = boxcox(df_diesel_price["Diesel price"], lmbda=0.5)
pyplot.figure(1)
pyplot.subplot(211)
pyplot.plot(df_diesel_price["Diesel price"] )
pyplot.subplot(212)
pyplot.hist(df_diesel_price["Diesel price"] )
pyplot.show()
```

```
##################################################
Box-Cox Transformation Implementation (Lamda 0.5)
#################################################
```

![](img/Fig-5.23.jpg)

**图 5.23：** Box-Cox 变换实现 (Lambda 0.5)

```python
print("##################################################")
print("Box-Cox Transformation Implementation (Lamda 1.0)  ")
print("#################################################")
df_diesel_price["Diesel price"] = boxcox(df_diesel_price["Diesel price"], lmbda=1.0)
pyplot.figure(1)
pyplot.subplot(211)
pyplot.plot(df_diesel_price["Diesel price"] )
pyplot.subplot(212)
pyplot.hist(df_diesel_price["Diesel price"] )
pyplot.show()
```

```
##################################################
Box-Cox Transformation Implementation (Lamda 1.0)
#################################################
```

![](img/Fig-5.24.jpg)

**图 5.24：** Box-Cox 变换实现 (Lambda 1.0)

**注意**：数据变换是推荐的操作，用于去除噪声并改进时间序列预测。有多种变换技术可用，如幂变换、对数变换、平方根变换和立方根变换，而 Box-Cox 变换是一种高度可配置的方法，通过为 lambda (λ) 设置不同的配置值来变换数据，并产生不同的变换结果。

**预测指标**：预测的可靠性由预测的准确性以及用于精确衡量这些因素的指标集来决定。这些类型的指标衡量预测误差，并源于分析或模型结果中实际值与其预期预测之间的差异计算。

![](img/Fig-5.25.jpg)

**图 5.25：** 预测指标

**预测指标 - 内在指标**：在此技术中，内部因素起主要作用，例如公司平均销售额、学生身高、以厘米为单位的降雨量等。

**尺度依赖型**：这是尺度依赖性的，误差指标以单位表示，易于计算和解读洞察。它可能以销售额、单位、英寸、厘米、长度和高度等原始数据表示。

绝对误差

*   平均绝对误差 (MAE)

*   中位数绝对误差 (MdAE)

平方误差

*   均方误差 (MSE)

*   均方根误差 (RMSE)

**百分比误差**：这些度量用于比较不同的时间序列因素，与尺度无关，专门用于比较不同时间序列因素之间的性能并评估预测。

百分比误差

*   平均绝对百分比误差 (MAPE)

*   中位数绝对百分比误差 (MdAPE)

对称误差

*   对称平均绝对百分比误差 (SMAPE)

**预测指标 - 外在指标**：在此技术中，度量来自外部参考，预测是基于外部因素的影响得出的。

**相对误差**

*   平均相对绝对误差 (MAE)

*   中位数相对绝对误差 (MdRAE)

*   几何平均相对绝对误差

尺度误差

*   平均绝对尺度误差 (MASE)

### 朴素预测概述

朴素预测方法是预测过去发生的事情会再次发生。如果产品的销售额去年是 100 万，那么对未来销售额的预期也将设定为相同的结果。因此，这种方法不准确，没有考虑许多影响因素。如你所知，我们在预测时必须计算误差。这种方法的计算公式非常简单。




让我们考虑`年份`、`月份`、`区域`和`移动销售额（实际值）`以及一些数据。

![](img/Fig-5.26.jpg)

**图 5.26：** 朴素预测 – 示例数据集

**移动销售额（预测值）：** 如前所述，预测过去发生的事情会再次发生，如*图 5.27*所示。

![](img/Fig-5.27.jpg)

**图 5.27：** 朴素预测 – 带预测值的示例数据集

让我们使用 Excel 公式 `ABS(Dn-En)/Dn*100` 和 `=AVERAGE(Fn:Fn)` 来计算绝对百分比误差和平均绝对百分比误差。

上述公式的结果是，一个新的包含`绝对百分比误差序列`的列显示在图 5.28 中：

![](img/Fig-5.28.jpg)

**图 5.28：** 朴素预测 – 带绝对百分比误差的示例数据集

平均绝对百分比误差：**2.2613**

同样的方法将使用 `ABS(Dn-En)` 公式计算数据集的绝对偏差，平均绝对偏差为 `AVERAGE(Gn:Gn)`。

![](img/Fig-5.29.jpg)

**图 5.29：** 朴素预测 – 带绝对偏差的示例数据集

平均绝对偏差：**235.11**

![](img/Fig-5.30.jpg)

**图 5.30：** 朴素预测 – 带平均绝对偏差的示例数据集

### 结论

在本章中，我们探讨了时间序列分析和预测的各个方面，理解了时间序列分析的概念。我们学习了主要的统计学及其两个分支——描述性统计和推断性统计，以及样本。在这些分支下，我们研究了分布、集中趋势和变异性的度量，以及在推断性统计下的回归分析、各种假设，以及示例代码和结果。我们理解了时间序列形状的研究，重新审视了时间序列分析中的变换，以及带有经典示例的 Box-Cox 变换。

概述了预测指标和朴素预测技术。本章将为统计学及其在时间序列分析和预测中的作用提供坚实的理解。

在下一章中，我们将讨论各种时间序列模型及其实施过程，包括自回归模型 - AR(p)、移动平均模型 - MA(q) 和 ARMA (AR + MA)，以及经典解释和示例。

### 要点回顾

在本章中，记住以下几点很重要，它们将在本书中随时用到：

*   通过经典示例理解时间序列分析及其重要性。

*   通过清晰的草图详细研究统计分析及其特征。

*   深入探索描述性和推断性统计分析以及样本。

*   研究时间序列的形状，并以马鞭草叶作为时间序列形状分析的形状基元。

*   变换时间序列分析和预测技术（幂、对数、平方根），并详细研究 Box-Cox 变换技术。

*   探索预测指标，如内在和外在指标及其层次结构。

*   在马达分析速度下解释和评估置信区间。

*   概述朴素预测以及使用移动销售额和预测的简单实现。

# 第 6 章

## 探索时间序列模型 - AR、MA、ARMA 和 ARIMA

### 引言

在上一章中，我们通过清晰的草图和解释详细讨论了统计分析及其特征，并通过经典示例探索了描述性和推断性统计的深入分析。变换时间序列分析和预测技术，并额外研究了 Box-Cox 变换技术和预测指标。本章将帮助我们探索各种时间序列模型及其实施，包括自回归、移动平均、ARMA 和 ARIMA。理解残差分析、绘图和缩放技术。

### 结构

在本章中，我们将讨论以下主题：

*   时间序列模型概述及其优势

*   详细研究以下模型

    *   自回归 (AR)

    *   移动平均 (MA)

    *   自回归移动平均 (ARMA)

    *   自回归积分移动平均 (ARIMA)

### 概述和时间序列模型

到目前为止，我们已经讨论了时间序列的各个方面，以及使用历史时间序列进行分析和预测，并理解了趋势和模式，如季节性、周期性和规律性。本章将讨论机器学习模型的重要领域。一组用于时间序列数据的机器学习模型可以有多种形式、过程和目的，以实现最终结果。所有这些模型都用于研究数据点如何连接以及如何与其他变量在同一时间内进行比较。

所有这些模型都用于基于历史数据集预测值。它们是非常常见的类型，包括以下几种：

*   自回归 (AR)

*   移动平均 (MA)

*   自回归移动平均 (ARMA)

*   自回归积分移动平均 (ARIMA)

我们应该记住，所有这些模型对于用于分析和预测的相同数据集并不会产生相同的结果。在我们开始构建模型之前，必须考虑一些参数并开始构建模型的工作。

*   **数据量：** 在数据分析和预测中，更大的数据量将创造更多机会来构建一个更稳定的模型，并进行更多的测试和调整。

*   **时间范围的大小：** 预测所需的时间范围——较短的时间范围通常比较长的时间范围更容易预测——并且置信度更高。

*   **预测更新的频率：** 预测可能需要随时间频繁更新，或者可能只需要进行一次并保持静态。如果我们需要更高的准确性，预测应该频繁更新，以便结果准确并具有完美的预测。

*   **频率的顺序：** 频率的顺序，以及适当的采样率，在建模时提供了优势。

![](img/Figure-6.1.jpg)

**图 6.1：** 影响时间序列分析和预测的因素

### 用于 TSA&F 的统计模型

我们在*第 5 章，探索时间序列分析和预测的各个方面*中讨论了统计学以及它们与时间序列分析的密切关系。这里进一步探讨时间序列模型如何与线性回归和时间序列数据点之间的相关性相关，所有这些模型都是经过传统验证的 TSA&F 方法技术。

在我们深入研究所有这些模型之前，我们应该理解一个关键点：所有这些模型（AR、MA、ARMA 和 ARIMA）都是彼此的扩展版本，并从各种有益的角度丰富了能力，*图 6.2*代表了这一点。

在一个简单的方程中，我们可以将这些模型表示如下：

*   AR (p-滞后)

*   MR (q-滞后)

*   AR+MR=ARMR (p-滞后) +(q-滞后)

*   AR+I+MR=ARIMA [ (p-滞后) +d-阶差分+(q-滞后)]

每个模型在时间序列分析和预测中都有其假设、优势、挑战和有趣的部分。

![](img/Figure-6.2.jpg)

**图 6.2：** 影响时间序列分析和预测的因素

### 自回归 (AR) 模型



在此模型中，我们可以使用线性回归模型中滞后值-p 的过去观测值作为输入，来预测序列中的下一个值。这完全取决于 p 值。该模型非常简单且预测准确。它基于一个假设：先前的观测值有助于我们预测下一步，并解释线性回归模型并展示它们之间的相关性，因此该模型也被称为**自相关**和**序列相关**，因为时间序列数据是按顺序结构排列的。这种相关性可以是**正相关、负相关**或**零相关**。

当前值和先前值朝同一方向变化时，将获得正相关。如果两者方向相反，则可能是负相关，否则相关性为零，即无相关。

自回归模型假设先前时间步的观测值对于预测下一个时间步的值是有用的。它可以用以下数学公式表示：

**Y[t]=C + Σ β[i]Y[t]−[i]+ԑ[t]**

**Y[t]=C + α[1]Y[t]−1+ α[2]Y[t−1]+ α[3]Y[t−1]+……+ α[n]Y[t−n] +ԑ[t]**

其中，

*   `Y[t−1]` -> 代表 Y 的先前值
*   `n` -> 过去值
*   `C` -> 常数
*   `α` -> 每个'n'的系数
*   `ԑ[t]` -> 时间误差或残差

#### 自回归（AR）的优点

*   它可以从给定的数据集中准备出重复出现的模式
*   适用于手头数据量较小的情况并进行预测
*   最适合给定数据集中缺乏随机性的情况
*   适用于投资分析、定性方法和市场研究的模型

#### 自回归（AR）的局限性

*   该模型完全依赖于自相关系数，该因子在分析和模型中应大于 0.5。如果小于 0.5，则不适合进行任何进一步分析。
*   预测依赖于历史数据并与经济状况相关。

#### 自回归（AR）的实现

让我们使用我们的柴油价格数据集，通过简单的步骤来实现 AR 模型。

给定数据集如图 6.3 所示：

![](img/Figure-6.3.jpg)

**图 6.3：** 柴油价格数据集

设`Y`为价格，保持滞后值（`p`）为 3，将计算`Y[t-1,]` `Y[t-2,]` `Y[t-3]` [1,2 和 3]，结果如*图 6.4*所示：

![](img/Figure-6.4.jpg)

**图 6.4：** 应用`Yt-1`、`Yt-2`、`Yt-3`后的柴油价格数据集

应用滞后值后，让我从后续表格中移除空单元格，用于我们分析的最终数据集如*图 6.5*所示：

![](img/Figure-6.5.jpg)

**图 6.5：** 柴油价格最终数据集

一旦获得最终数据集，我们就必须进行数据分析。为此，我们必须执行以下步骤以启用**`Excel 中的分析工具库`**

**步骤 1：** 转到文件菜单并选择**`选项`**子菜单。

![](img/Figure-6.6.jpg)

**图 6.6：** 步骤 1 Excel 中的分析工具库

**步骤 2：** 在 Excel 选项弹出窗口中，选择**`加载项`**，并在活动或非活动列表下检查**Excel 中的分析工具库**。选择此加载项并单击**`确定`**。

![](img/Figure-6.7.jpg)

**图 6.7：** 步骤 2 Excel 中的分析工具库

**步骤 3：** 转到**`数据`**主菜单，检查**`数据分析`**选项卡是否可用，您就可以进行 AR 分析了。

![](img/Figure-6.8.jpg)

**图 6.8：** 步骤 3 Excel 中的分析工具库

如需其他参考，请使用以下 Microsoft（在 Excel 中加载分析工具库）：

[`support.microsoft.com/zh-cn/office/%E5%9C%A8-excel-%E4%B8%AD%E5%8A%A0%E8%BD%BD%E5%88%86%E6%9E%90%E5%B7%A5%E5%85%B7%E5%BA%93-6a63e598-cd6d-42e3-9317-6b40ba1a66b4`](https://support.microsoft.com/zh-cn/office/%E5%9C%A8-excel-%E4%B8%AD%E5%8A%A0%E8%BD%BD%E5%88%86%E6%9E%90%E5%B7%A5%E5%85%B7%E5%BA%93-6a63e598-cd6d-42e3-9317-6b40ba1a66b4)

让我们开始 AR 分析。选择**`数据`**主菜单并单击**`数据分析`**选项卡，如*图 6.9*所示：

![](img/Figure-6.9.jpg)

**图 6.9：** 步骤 4 Excel 中的分析工具库

单击**`数据分析`**选项卡后，您将看到一个**`数据分析`**弹出屏幕，如*图 6.10*所示：

![](img/Figure-6.10.jpg)

**图 6.10：** 步骤 5 Excel 中的分析工具库

选择我们计划应用于**`自回归`**模型的数据集，并从列表中选择**`回归`**，如*图 6.11*所示：

![](img/Figure-6.11.jpg)

**图 6.11：** 步骤 6 Excel 中的分析工具库

![](img/Figure-6.12.jpg)

**图 6.12：** 工具库 – 数据分析选项

配置回归分析的输入、输出、残差和新工作表：

![](img/Figure-6.13.jpg)

**图 6.13：** 步骤 7 Excel 中的分析工具库（配置回归模型）

对于我们的分析，我们将执行以下配置：

*   输入区域 -> 柴油价格
*   输出区域 -> 所有三个滞后值
*   标志 -> 勾选
*   置信区间 -> 勾选
*   残差 -> 勾选
*   新工作表 Ply -> 指定目标新工作表（`Regression-1`）

![](img/Figure-6.14.jpg)

**图 6.14：** 步骤 8 Excel 中的分析工具库（配置回归模型）

配置完成后，单击**`确定`**，Excel 将创建*图 6.15*以向您显示统计摘要。

![](img/Figure-6.15.jpg)

**图 6.15：** AR - 统计摘要

#### P 值分析

统计显著性的条件是，`p 值` < `Alpha`（`α`）[`α=0.05`]

`α`是系数，可以描述为具有`p 值`滞后的自回归模型。在 AR 模型中，一系列滞后值将被视为预测变量，并用于以序列方法拟合因变量，以建立**`Y[t]`**的方程。

从*图 6.16*，回归-1 有 3 个滞后值，我们可以观察到**`Y[t-3]`**大于`α`。

**`Y[t-3] = 0.294391737`**

因此将得出结论，此回归分析***统计不显著。***

![](img/Figure-6.16.jpg)

**图 6.16：** AR – 回归-1，使用`p`和`α`的统计摘要分析

通过忽略`Y[t-3]`滞后值范围，重复前面的回归配置步骤进行第二次回归分析。

在*图 6.17*中，回归-2 有 2 个滞后值，我们可以观察到**`Y[t-2]`**大于`α`

**`Y[t-2] = 0.626017112`**

因此将得出结论，此回归分析***统计不显著。***

![](img/Figure-6.17.jpg)

**图 6.17：** AR – 回归-2，使用`p`和`α`的统计摘要分析

通过忽略`Y[t-2]`和`Y[t-3]`滞后值范围，重复前面的回归配置步骤进行第三次回归分析。

从*图 6.18*，回归-3 有 1 个滞后值，我们可以观察到**`Y[t-1]`**小于`α`

**`Y[t-1] = 5.96E-09`**

![](img/Figure-6.18.jpg)

**图 6.18：** AR – 回归-3，使用`p`和`α`的统计摘要分析

因此将得出结论，此回归分析***统计显著。***

让我们通过将值应用于以下方程来预测新的柴油价格：

*`Y[t] = C + α[1]Y[t-1] + α2 Y[t-1] + α3 Y[t-1] + … + α[n]`* *`Y[t-n] + ɛ[t]`*

对于`lag=1`

`Y[t] = C + α[1]Y[t-1]` **(1)**`Y[t-1]= 7.5`

`C= 1.03020319`

`α1= 0.294391737`

将这些值应用于*方程(1)*：

`Y[t] = 3.238141217`

#### 使用 Python 进行 TSA&F 的自回归模型

让我们使用 Python 分析自回归模型，

```python
#load the required libraries
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from matplotlib import pyplot

#load dataset for analysis
df_diesel_price = pd.read_csv('diesel_price AR.csv', header=0, index_col=0)
df_diesel_price.head()
```

![](img/Figure-6.19.jpg)

**图 6.19：** 柴油价格数据集



**折线图：** 此图展示了给定数据集的折线图，用于理解数据集中不同日期的数据变化。

```python
print("#######################################")
print("    Line Plot for the Diesel Price     ")
print("#######################################")
df_diesel_price.plot()
pyplot.show()
```

```
#######################################
    Line Plot for the Diesel Price     
#######################################
```

![](img/Figure-6.20.jpg)

**图 6.20：** 柴油价格折线图

**滞后图：** 此图在 x 轴和 y 轴上使用对数刻度。x 轴表示柴油价格 (t)，y 轴表示前一天的柴油价格 (t-1)。我们观察到数据中存在微弱的相关性。如果数据量巨大，相关性的表现会更明显。

```python
from pandas.plotting import lag_plot
print("#######################################")
print("    Lag plot for the Diesel Price     ")
print("#######################################")
lag_plot(df_diesel_price)
pyplot.show()
```

![](img/Figure-6.21.jpg)

**图 6.21：** 柴油价格滞后图

**使用 3 个滞后的自相关：** 除了绘图方法，我们还可以使用统计检验来测试相关性。让我们使用数据集上的 `corr()` 函数来计算滞后变量与观测值之间的相关性。此检验会生成两个变量的相关性表格，并将如前所述以正相关、负相关和零相关的形式展示，其特定尺度范围在 0.5 到 -0.5 之间。

以下代码帮助我们创建柴油价格 (t) 与前一天柴油价格 (t-1) 的矩阵。

```python
values = pd.DataFrame(df_diesel_price.values)
dataframe = pd.concat([values.shift(3),values.shift(2),values.shift(1), values], axis=1)
print("###############################################")
print("    Autocorrelation using 3 lags (corr())      ")
print("###############################################")
dataframe.columns = ['t-1', 't+1', 't+2','t+3']
result = dataframe.corr()
print(result)
print("###############################################")
```

**输出**

```
###############################################
    Autocorrelation using 3 lags (corr())      
###############################################
          t-1       t+1       t+2       t+3
t-1  1.000000  0.850301  0.735969  0.698860
t+1  0.850301  1.000000  0.838991  0.737966
t+2  0.735969  0.838991  1.000000  0.836193
t+3  0.698860  0.737966  0.836193  1.000000
###############################################
```

前面的矩阵显示，观测值与滞后=1 的值之间存在强正相关（0.85），其相关性强于其他组合。

**自相关 (AR) 图：** 让我们绘制每个滞后变量的相关系数，这是寻找历史数据随时间变化关系以及进行预测建模的最佳实践：

```python
from pandas.plotting import autocorrelation_plot
print("\t###############################################")
print("           Autocorrelation (AR) Plots          ")
print("\t###############################################")
autocorrelation_plot(df_diesel_price)
pyplot.show()
```

```
###############################################
           Autocorrelation (AR) Plots          
###############################################
```

![](img/Figure-6.22.jpg)

**图 6.22：** 自相关 (AR) 图

*   x 轴 -> 滞后数
*   y 轴 -> 相关系数 [范围在 -1 和 1 之间]
*   实线和虚线表示 95% 和 99% 的置信区间

观察：高于实线和虚线的相关值比低于它们的值更显著。

让我们使用 `plot_acf()` 绘制自相关函数，其中水平轴为滞后，垂直轴为相关性。

```python
from pandas import read_csv
from matplotlib import pyplot
print("\t###############################################")
print("\tAutocorrelation (AR) Plot using ACF function   ")
print("\t###############################################")
from statsmodels.graphics.tsaplots import plot_acf
plot_acf(df_diesel_price, lags=31)
pyplot.show()
```

**输出**

```
###############################################
Autocorrelation (AR) Plot using ACF function
###############################################
```

![](img/Figure-6.23.jpg)

**图 6.23：** 使用 ACF 函数的自相关 (AR) 图

让我们使用代码进行自回归 (AR) 并绘制测试和预测结果。

**自回归 (AR)**

```python
#Including libraries for Auto-regression (AR)
print("\t\tAuto-regression (AR)")
print("\t\t#####################\n")
from statsmodels.tsa.ar_model import AutoReg
from sklearn.metrics import mean_squared_error
from math import sqrt
### load dataset
series = pd.read_csv('diesel_price AR.csv', header=0, index_col=0, parse_dates=True, squeeze=True)
### split dataset for test and train
X = series.values
train, test = X[1:len(X)-5], X[len(X)-5:]
### Implementing Auto-regression using AutoReg algorithm
model = AutoReg(train, lags=10)
model_fit = model.fit()
print("\t###############################################")
print("\t    Coefficient for the taken sample for AR    ")
print("\t###############################################")
print('\t %s' % model_fit.params)
### make predictions
start=len(train)
end=len(train)+len(test)-1
predictions = model_fit.predict(start,end, dynamic=False)
#looping the prediction
print("\t###############################################")
print("\t               Predicted Vs Expected           ")
print("\t###############################################")
for i in range(len(predictions)):
    print('\tpredicted=%f, expected=%f' % (predictions[i], test[i]))
rmse = sqrt(mean_squared_error(test, predictions))
print("\t###############################################")
print("\tTest RMSE: %.3f" % rmse)
print("\t###############################################")
print("\t###############################################")
print('\tTest MSE: %.3f' % test_score)
print("\t###############################################")
```

**输出**

```
Auto-regression (AR)
#####################
###############################################
    Coefficient for the taken sample for AR    
###############################################
[-4.42837797  0.88085754 -0.18652467  0.3274679  -0.32614067  0.3361129
  0.25017828  0.22951608  0.04673161  0.11385048  0.27097321]
###############################################
               Predicted Vs Expected           
###############################################
	predicted=9.970689, expected=9.270000
	predicted=11.540870, expected=9.360000
	predicted=12.922754, expected=7.690000
	predicted=15.048094, expected=6.270000
	predicted=17.460997, expected=7.080000
###############################################
Test RMSE: 6.595
###############################################
###############################################
Test MSE: 0.947
###############################################
```

**绘制测试与预测结果**

```python
print("\t###############################################")
print("\t          Plotting Test Vs predictions         ")
print("\t###############################################")
def plot_test_predict(x):
    return x
predictions = list()
for x in test_X:
    y = plot_test_predict(x)
    predictions.append(y)
test_score = mean_squared_error(test_y, predictions)
### plot predictions vs expected
pyplot.plot(test_y,color="red")
pyplot.plot(predictions, color="green")
plt.legend(["predictions", "test"], loc ="lower right")
pyplot.show()
```

**输出**

```
###############################################
          Plotting Test Vs predictions         
###############################################
```

![](img/Figure-6.24.jpg)




**图 6.24:** AR - 绘制测试值与预测值对比图

**注意：** 使用自回归（AR）模型，我们可以利用线性回归模型中的滞后值-p 作为输入，基于过去的观测值来预测序列中的下一个值。这完全取决于 p 值。该模型非常简单且预测准确。它假设前一时间步的观测值对于预测下一步的值是有用的。它可以用数学公式 `Yt=C+ Σ βiYt-i+ɛt` 来表示。使用 Excel 中的分析工具库，我们能够非常快速地构建该模型。

### 移动平均（MA）模型

该模型将考虑用于预测的 M 值（一组值）的数据平均值，这将使用以下公式手动计算：

![](img/202.jpg)

`i` → 1…..n

`n` → 移动平均中的周期数

`X` → 该周期的需求

我们采用三种不同的方法来应用 MA 模型。让我们详细讨论它们：简单移动平均（`SMA`）、累积移动平均（`CMA`）和指数移动平均（`EMA`）。

#### 移动平均（MA）的优点

*   非常适合短期预测，灵活、易于使用并能构建趋势

*   它在进行预测时，能高度支持减少异常值的影响

*   它在进行预测时，支持对近期值赋予比旧值更高的重要性

*   `SMA` 方法比其他复杂方法提供更快的解决方案，并且已在许多实时应用中得到验证

#### 移动平均（MA）的局限性

*   在操作上，由于应用程序数据流的快速变化，该技术的响应速度较慢。

*   由于其性质，未来的预测无法捕捉到周期性模式。

*   由于底层的历史数据点并非实时应用的标志，并且在预测时会在此处产生差距。

### 移动平均（MA）实现

让我们使用我们的柴油价格数据集，通过简单的步骤来实现 MA 模型。给定数据集，如 *图 6.25* 所示。

![](img/Figure-6.25.jpg)

**图 6.25:** 柴油价格数据集

设 `Y` 为价格，并使用 `AVERAGE` 函数计算 4 天后的简单预测，结果如 *图 6.26* 所示：

![](img/Figure-6.26.jpg)

**图 6.26:** 使用 Average 函数实现 MA

旧价格和未来价格的折线图如 *图 6.27* 所示：

![](img/Figure-6.27.jpg)

**图 6.27:** MA 实现 - 旧价格和未来价格的折线图

让我们用数学方法做更多事情。MA 方法的公式如下：

`Y[t] = C + ɛ[t] + ϴ[1] ɛ[t-1] + ϴ[2] ɛ[t-2] + … + ϴ[q] ɛ[t-q]`

其中，

*   `ϴ[i]` -> 系数

*   `ɛ[t]` -> 白噪声

*   `q` -> 移动平均模型的阶数

一个非常简单的方法是使用 Excel 工作表来实现 MV，就像我们之前为 AM 模型所做的那样。

让我们开始 MA 分析。选择 `数据` 主菜单，然后点击 `数据分析` 选项卡，如 *图 6.28* 所示：

![](img/Figure-6.28.jpg)

**图 6.28:** 步骤-1 从数据菜单中选择数据分析选项

点击 `数据分析` 选项卡后，您将看到一个 `数据分析` 弹出屏幕，如 *图 6.29* 所示。

![](img/Figure-6.29.jpg)

**图 6.29:** 步骤-2 从数据分析中选择移动平均模型

配置输入、输出、残差和用于回归分析的新工作表。*图 6.30* 显示了移动平均模型输入配置弹出窗口。

![](img/Figure-6.30.jpg)

**图 6.30:** 步骤-3 配置移动平均模型

对于我们的分析，我们将执行以下配置：

*   `输入区域` -> 柴油价格

*   `输出区域` ->

*   `标志位于第一行` -> 勾选

*   `间隔` -> 输入数字

*   `标准误差` -> 勾选

*   `图表输出` -> 勾选

*图 6.31* 显示了移动平均模型有效输入配置弹出窗口。

![](img/Figure-6.31.jpg)

**图 6.31:** 步骤-4 配置移动平均模型（有效输入）

配置完成后，点击 `确定`，Excel 将创建 *图 6.32*，向您显示间隔的预测值和标准误差列，以及图表 [实际值 vs 预测值]。

![](img/Figure-6.32.jpg)

**图 6.32:** 移动平均模型输出 - 预测价格和标准误差

预测值是通过使用 `=AVERAGE(B2:B4)` 公式计算过去 3 个值的平均值得出的，标准误差是通过 `=SQRT(SUMXMY2(B4:B6, C4:C6)/3)` 公式计算得出的：

![](img/Figure-6.33.jpg)

**图 6.33:** 移动平均模型输出 - 预测价格和标准误差及其公式

*图 6.34* 显示了使用移动平均模型的实际值与预测值折线图。

![](img/Figure-6.34.jpg)

**图 6.34:** 移动平均模型输出 - 折线图

使用这个 MV 模型，我们可以通过参考图表来更好地预测未来，图表显示移动平均值是基于先前的值变化的，同样地，我们可以预测第 5 天、第 7 天和第 9 天作为间隔，并使用我们在前面步骤中所做的简单过程进行预测。

采用类似的方法，我们可以使用 Excel 工作表和 Python 代码构建简单移动平均（`SMA`）、累积移动平均（`CMA`）和指数移动平均（`EMA`）模型。

#### 简单移动平均（SMA）

在该模型中，一个周期内的数值数量除以所考虑的总周期数。简单来说，是指在指定周期内的平均值，以及在计算过程中具有恒定大小 M 的滑动窗口。

![](img/210.jpg)

在以下计算中，`M` 始终为 3。

![](img/Figure-6.35.jpg)

**图 6.35:** 柴油价格数据集的 SMA 计算及其公式

*图 6.36* 显示了使用 SMA 模型的实际值与预测值折线图。

![](img/Figure-6.36.jpg)

**图 6.36:** 柴油价格数据集的 SMA 折线图

此处，图表展示了柴油价格的走势，它基于过去的值，忽略了每日的价格波动。

#### 使用 Python 实现 SMA

让我们使用 Python 代码和柴油数据集来实现 SMA 模型，并绘制折线图以理解其走势。

```python
#load the required libraries
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from matplotlib import pyplot

#load dataset for SMA model analysis
df_diesel_price_MA = pd.read_csv('diesel_price MA -Python.csv', header=0, index_col=0)
df_diesel_price_MA['SMA-1'] = df_diesel_price_MA.Diesel_price.rolling(3, min_periods=1).mean()
df_diesel_price_MA['SMA-2'] = df_diesel_price_MA.Diesel_price.rolling(5, min_periods=1).mean()

colors = ['green', 'red', 'blue']
df_diesel_price_MA.plot(color=colors, linewidth=3, figsize=(12,6))
plt.xticks(fontsize=14)
plt.yticks(fontsize=14)
plt.legend(labels =['Diesel Price', '3-Days SMA', '5-Day SMA'], fontsize=14)
plt.title('Diesel_price', fontsize=20)
plt.xlabel('Sale_Date', fontsize=16)
plt.ylabel('Diesel_price', fontsize=16)
print("\t\t\t###############################################")
print("\t\t\t     Simple Moving Average (SMA): - Plot       ")
print("\t\t\t###############################################")
###############################################
Simple Moving Average (SMA): - Plot
###############################################
```

![](img/Figure-6.37.jpg)

**图 6.37:** 使用 Python 代码绘制的柴油价格 SMA 折线图（第 3 天和第 5 天）

我们能够观察到 SMA 的 3 天和 5 天间隔，以及历史数据集。




**累积移动平均（CMA）：** 简单来说，CMA 是之前数据的无权重平均值，并随着时间间隔`t`的推移运行到当前数据中。其中，窗口的大小会随着时间的推移而发展和增加。

在以下计算中，`M`持续增加。

![](img/212.jpg)![](img/Figure-6.38.jpg)

**图 6.38：** CMA 模型输出——预测价格及公式

*图 6.39*展示了使用 CMA 模型的实际值与预测值折线图。

![](img/Figure-6.39.jpg)

**图 6.39：** 柴油价格数据集的 CMA 模型折线图

**使用 Python 实现 CMA**

让我们使用 Python 代码和柴油数据集来实现 CMA 模型，并绘制折线图以理解其变动。

```python
#load the required libraries
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from matplotlib import pyplot

#load dataset for CMA model analysis
df_diesel_price_CMA = pd.read_csv("diesel_price CMA.csv", header=0, index_col=0)
df_diesel_price_CMA.index.name = 'Sale_Date'
df_diesel_price_CMA['average_price'] = df_diesel_price_CMA.mean(axis=1)
df_diesel_price_CMA['CMA'] = df_diesel_price_CMA.average_price.expanding().mean()
df_diesel_price_CMA[['average_price', 'CMA']].plot(color=colors, linewidth=3, figsize=(12,6))
plt.xticks(fontsize=14)
plt.yticks(fontsize=14)
plt.legend(labels =['Average price', 'Cumulative Moving Average'], fontsize=14)
plt.title('Diesel', fontsize=20)
plt.xlabel('Sala_Date', fontsize=16)
plt.ylabel('Diesel Price', fontsize=16)
print("\t\t############################################################")
print("\t\t           Cumulative Moving Average Plot for Diesel        ")
print("\t\t############################################################")
```

```
########################################################
Cumulative Moving Average Plot for Diesel
########################################################
```

![](img/Figure-6.40.jpg)

**图 6.40：** 使用 Python 代码绘制的柴油价格数据集 CMA 模型折线图

**指数移动平均（EMA）：** 该模型对变化的反应更快，比其他方法（SMA 和 CMA）更敏感。由于此方法用于过滤噪声并勾勒出最近时刻的轮廓，因此每个数据点的权重会随时间逐渐减小。

该方法的数学表示由以下公式给出：

![](img/215.jpg)

*   `β`是平滑因子[取值范围从 0 到 1]。

*   `x[t]`是时间(t)期间数据集中的观测值。

在以下计算中，当前和先前数据点的平滑因子分别为 0.1 和 0.9：

![](img/Figure-6.41.jpg)

**图 6.41：** EMA 模型输出——预测价格及公式

*图 6.42*展示了使用 EMA 模型的实际值与预测值折线图。

![](img/Figure-6.42.jpg)

**图 6.42：** 柴油价格数据集的 EMA 模型折线图

**使用 Python 实现 EMA**

让我们使用 Python 代码和柴油数据集来实现 EMA 模型，并绘制折线图以理解其变动。

```python
#load the required libraries
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
from matplotlib import pyplot

#load dataset for EMA model analysis
df_diesel_price_EMA = pd.read_csv("diesel_price EMA.csv", header=0, index_col=0)
df_diesel_price_EMA.index.name = 'Sale_Date'
df_diesel_price_EMA['average_price'] = df_diesel_price_EMA.mean(axis=1)
df_diesel_price_EMA['EMA'] = df_diesel_price_EMA.average_price.expanding().mean()

### smoothing factor - 0.1,0.25,.5
df_diesel_price_EMA['EMA_0.1'] = df_diesel_price_EMA.average_price.ewm(alpha=0.1, adjust=False).mean()
df_diesel_price_EMA['EMA_0.25'] = df_diesel_price_EMA.average_price.ewm(alpha=0.25, adjust=False).mean()
df_diesel_price_EMA['EMA_0.5'] = df_diesel_price_EMA.average_price.ewm(alpha=0.5, adjust=False).mean()

colors = ['orange','blue', 'green', 'red']
df_diesel_price_EMA[['average_price', 'EMA_0.1','EMA_0.25','EMA_0.5']].plot(color=colors, linewidth=3, figsize=(12,6))
plt.xticks(fontsize=14)
plt.yticks(fontsize=14)
plt.legend(labels =['Average price', 'EMA_0.1','EMA_0.25','EMA_0.5'], fontsize=14)
plt.title('Diesel', fontsize=20)
plt.xlabel('Sala_Date', fontsize=16)
plt.ylabel('Diesel Price', fontsize=16)
print("\t\t############################################################")
print("\t\t           Exponential Moving Average Plot for Diesel        ")
print("\t\t############################################################")
```

```
############################################################
Exponential Moving Average Plot for Diesel
############################################################
```

![](img/Figure-6.43.jpg)

**图 6.43：** 使用 Python 代码绘制的柴油价格数据集 EMA 模型折线图（EMA .1,.25,.5）

*图 6.43*展示了平滑因子为.1、.25 和.5 的 EMA 及其变动。

到目前为止，我们已经讨论了 AR 和 MA 模型及其实现。现在让我们关注 ARMA 模型。

**注意**：移动平均（MA）模型总是考虑用于预测的 M 值（一组值）的数据平均值，这将使用以下公式`MA = Σ Xi/n`手动计算。我们可以遵循其子集中的任何技术——简单移动平均（SMA）、累积移动平均（CMA）和指数移动平均（EMA）。这个模型非常简单且预测准确。与 AR 模型类似，我们可以在 Excel 中使用分析工具库，并且可以非常快速地构建模型。

### ARMA 模型

该模型结合了自回归和移动平均模型，并基于过去值进行预测，这与 AR 和 MA 模型非常相似。

![](img/Figure-6.44.jpg)

**图 6.44：** ARMA 模型

有时在使用 AR 和 MA 模型时会出现准确性问题，这就是引入 ARMA (p,q)的原因，它也被称为“自回归移动平均”模型。在这个模型中，涉及两个不同的多项式过程，一部分用于自回归，另一部分用于移动平均。该模型仅适用于平稳数据。

该模型的数学表示如下：

![](img/219.jpg)

ARMA 模型最适合预测平稳数据序列。因此，为了支持平稳和非平稳序列以实现高灵活性和准确性，开发了 ARIMA。

### 自回归积分移动平均（ARIMA）

这里我们有三个主要组成部分：AR、MA 和积分，以增强模型对平稳和非平稳序列的处理能力。我们应该始终记住，在时间序列分析中，非平稳数据应转换为平稳数据以进行分析和预测。

在这个模型中，自回归（AR）部分构成回归分析，帮助我们指示数据集中因变量与其他变化因素的强度，而移动平均（MA）通过调查最近值相对于较旧值的变动，帮助我们预测未来时间序列的运动，同时从其自身序列进行预测。

这里主要的工具过程是积分（I），借助差分步骤，通过移除季节性并生成趋势分量来生成平稳时间序列数据。更多细节请参考*第 3 章，时间序列分析及其组成部分*。

该模型表示为`ARIMA(p, d, q)`，因为它整合了 AR、MA 模型和差分步骤。

`p`-> 滞后观测值的数量和滞后阶数

`d`-> 差分阶数

`q`-> 移动平均阶数

![](img/Figure-6.45.jpg)

**图 6.45：** ARIMA 模型



### 使用 Python 实现 ARIMA

实现过程简单易行。我们可以从 statsmodels 库中获取相关功能，以下是具体步骤。

*   调用`ARIMA()`函数，并传入`p`、`d`和`q`参数来构建模型对象

*   通过调用模型对象的`fit()`函数来准备训练数据

*   通过调用`predict()`函数并指定预测所需的参数

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
%matplotlib inline
df_diesel_price_ARIMA = pd.read_csv("diesel_price ARIMA.csv", header=0, index_col=0)
df_diesel_price_ARIMA["Diesel_ price"].plot(figsize=(8,5))
```

![](img/Figure-6.46.jpg)

**图 6.46：** 柴油价格数据集折线图

```python
from statsmodels.graphics.tsaplots import plot_acf,plot_pacf
import statsmodels.api as sm
print("####################################################")
print("        Plotting ACF and PACF - given dataset       ")
print("####################################################")
fig = plt.figure(figsize=(12,8))
ax1 = fig.add_subplot(211)
fig = sm.graphics.tsa.plot_acf(df_diesel_price_ARIMA["Diesel_ price"].dropna(),lags=20,ax=ax1)
ax2 = fig.add_subplot(212)
fig = sm.graphics.tsa.plot_pacf(df_diesel_price_ARIMA["Diesel_ price"].dropna(),lags=25,ax=ax2)
```

```
####################################################
Plotting ACF and PACF - given dataset
####################################################
```

![](img/Figure-6.47.jpg)

**图 6.47：** 柴油价格数据集自相关与偏自相关图

使用 statsmodels 构建参数为`(p=1, q=0, d=0)`的 ARIMA 模型后，你可以对`p`、`q`和`d`的不同取值进行类似的试验。

```python
from statsmodels.tsa.arima.model import ARIMA
print("####################################################")
print("              ARIMA Model Building                  ")
print("####################################################")
model = ARIMA(df_diesel_price_ARIMA['Diesel_ price'], order=(1,0,0))
model_fit=model.fit()
model_fit.summary()
```

```
####################################################
              ARIMA Model Building
####################################################
```

![](img/Figure-6.48.jpg)

**图 6.48：** 使用 Python 代码得到的 ARIMA 输出结果

```python
model_fit.forecast(100)
```

**输出**

```
260    6.761891
261    6.761891
262    6.761891
263    6.761891
264    6.761891
      …
355    6.761891
356    6.761891
357    6.761891
358    6.761891
359    6.761891
Name: predicted_mean, Length: 100, dtype: float64
```

实际值与预测值的绘图结果

```python
df_diesel_price_EMA['forecast']=model_fit.predict(start=10,end=100,dynamic=True)
df_diesel_price_EMA[['Diesel_ price','forecast']].plot(figsize=(12,8))
print("\t\t\t####################################################")
print("\t\t\t         Actual Vs Forecasting plot                 ")
print("\t\t\t####################################################")
```

```
####################################################
         Actual Vs Forecasting plot
####################################################
```

![](img/Figure-6.49.jpg)

**图 6.49：** ARIMA 实际值与预测值对比图

### 时间序列分析与预测流程

到目前为止，我们已经讨论了各种时间序列分析与预测方法及其经典示例。*图 6.50*展示了完整的时间序列分析与预测流程，以便清晰理解。

![](img/Figure-6.50.jpg)

**图 6.50：** 时间序列分析与预测流程

### 模型的适用性

在时间序列分析与预测模型中，我们有多种选择，但必须在合适的场景选择合适的模型，这是数据科学家和机器学习工程师的一项关键任务。以下是一些快速指南。

如果你相信在时间序列数据中，先前的值`Y[t-1]`对给定时间序列的下一个值有直接影响，那么你会选择自回归`(AR)`模型。

如果你相信差分的加权和`Σ θ[i]ε[t]`对给定时间序列有直接影响，那么你会选择移动平均`(MA)`模型。

关于 ARIMA，我们之前已经讨论过，在`ARIMA [Σ βiY[t−i]+ɛ[t] + Σ θ[i]ɛ[t−i] ]`中，`AR`、`MA`和积分部分的组合增强了模型对平稳和非平稳序列的处理能力。我们应该记住，在时间序列分析中，非平稳数据应始终转换为平稳数据以进行分析和预测。

### 结论

在本章中，我们详细讨论了用于时间序列分析与预测的统计模型及其重要性，并给出了清晰的示例。我们探讨了关键参数的考量以及如何开始构建模型。

我们探索了从 AR、MR、ARMR 到 ARIMA 的各种统计模型，并清晰地解释了它们的优点和局限性。

我们使用示例数据集，通过 Excel 和 Python 代码，对 AR、MR 和 ARIMA 模型进行了实验和实现，并进行了可视化。

本章将为时间序列分析与预测的统计模型、其局限性、优点、特性以及各种数据实现技术提供扎实的理解。

在下一章中，我们将讨论时间序列分析中的指数平滑和 ETS 方法，以及它们的特性、重要性和各种类型。随后将探讨 ETS（误差、趋势、季节性）、指数加权移动平均（EWMA）、单指数平滑（SES）、霍尔特线性趋势模型和温特斯模型。

### 要点回顾

在本章中，记住以下几点很重要，它们将在本书中随时用到：

*   理解用于时间序列分析与预测的不同统计模型及其重要性，并辅以清晰示例。

*   探索了与统计模型密切相关的各种参数，包括数据量、时间范围大小、预测更新频率和频率的顺序。

*   理解用于时间序列分析与预测的不同统计模型及其优点和局限性。

    *   AR（p-滞后）

    *   MR（q-滞后）

    *   AR+MR=ARMR（p-滞后）+（q-滞后）

    *   AR+I+MR=ARIMA [（p-滞后）+d-阶差分+（q-滞后）]

*   详细研究了移动平均（MA）模型及其子类型：简单移动平均（SMA）、累积移动平均（CMA）和指数移动平均（EMA）模型。

*   自回归积分移动平均（ARIMA）的工作原理，时间序列分析与预测流程。

# 第 7 章

## 理解时间序列分析中的指数平滑和 ETS 方法

### 引言

在上一章中，我们详细讨论了用于时间序列分析与预测的统计模型及其重要性，并给出了清晰的示例。我们探讨了关键参数的考量以及如何开始构建模型。我们探索了从 AR、MR、ARMR 到 ARIMA 的各种统计模型，并清晰地解释了它们的优点和局限性。我们使用示例数据集，通过 Excel 和 Python 代码，对 AR、MR 和 ARIMA 模型进行了实验和实现，并进行了可视化。本章将帮助我们探索时间序列分析中的指数平滑和 ETS 方法，以及它们的特性和各种类型。ETS（误差、趋势、季节性）。讨论更多模型——简单移动平均（SMA）、指数加权移动平均（EWMA）、单指数平滑（SES）、霍尔特线性趋势模型和温特斯模型。

### 结构

在本章中，我们将讨论以下主题：

*   理解指数平滑及其类型

*   ETS 技术

*   ETS 特性和类型

*   详细研究 SMA、EWMA 和 SES

*   霍尔特线性趋势模型



### 理解指数平滑

指数平滑是使用单变量时间序列数据进行时间序列分析和预测的强大方法之一，它使用指数窗口函数。其工作原理是为过去的观测值分配指数递减的权重，作为滞后项的加权线性总和的预测，假设未来值在某种程度上取决于近期过去的值。这种方法最适合时间序列因子随时间缓慢变化的情况，这就是为什么它可能在模式上表现为季节性或系统性趋势。这种方法无噪声或噪声极低。

此技术只需要三个数据量：

*   需要最近时期的预测数据点。
*   需要该时期的实际数据点。
*   需要适当的平滑常数。

在过程结束时，一个**权重因子**反映了给定数据点对近期数据值的权重。

数学上，我们可以用以下公式表示此方法：

`F[t] = αA[t-1]+(1 – α)F[t-1]`

*   `Ft` -> 预测需求
*   `α` -> 平滑常数
*   `At-1` -> 实际需求 [上一时期]
*   `Ft-1` -> 预测需求 [上一时期]

#### 指数平滑的优点

*   它通过考虑实际预测与实际发生情况之间的差异，从给定的数据序列中产生准确的预测。
*   近期观测值在此方法中起着重要作用，因为随机和噪声变化被忽略。
*   使用单变量时间序列数据和平滑常数，它易于学习和应用。

#### 指数平滑的局限性

*   适用于短期预测目的，以及缺乏周期性变化的数据序列。
*   在预测给定时间序列数据中存在的季节性变化数据点时，它表现出不准确的结果。

### 使用 Excel 实现指数平滑

让我们使用我们的柴油价格数据集，通过简单的步骤实现 AR 模型。

给定数据集，如 *图 7.1* 所示：

![](img/Figure-7.1.jpg)

**图 7.1：** 柴油价格数据集

数据集准备好后，我们必须开始进行数据分析。为此，我们必须按照以下步骤启用 **`Excel 中的分析工具库`**。我们在 *第 6 章，探索时间序列模型 - AR、MA、ARMA 和 ARIMA* 中详细讨论过这一点。

MS-Excel 还提供了实现 **指数平滑** 的选项。让我们探索如何做到这一点。

让我们开始指数平滑分析。选择 **`数据`** 主菜单，然后单击 **`数据分析`** 选项卡，如 *图 7.2* 所示：

![](img/Figure-7.2.jpg)

**图 7.2：** 步骤-1 从数据菜单中选择数据分析选项

单击 `数据分析` 选项卡后，您将看到一个 `数据分析` 弹出屏幕，如 *图 7.3* 所示：

![](img/Figure-7.3.jpg)

**图 7.3：** 步骤-2 从数据分析中选择指数平滑模型

配置指数平滑的输入、输出、阻尼因子和新工作表。

![](img/Figure-7.4.jpg)

**图 7.4：** 步骤-3 配置指数平滑模型

对于我们的分析，我们将遵循以下配置：

*   输入范围 -> 柴油价格
*   输出范围 -> 取决于输入
*   阻尼因子 -> 0 到 1 之间的范围（平滑图形）
*   标准误差 -> 勾选
*   图表输出 -> 勾选

![](img/Figure-7.5.jpg)

**图 7.5：** 步骤-4 配置指数平滑模型（有效输入）

配置完成后，单击 **`确定`**，Excel 将创建 *图 7.6*，向您显示预测值和标准误差列，以及图表 [实际值 vs 预测值]。

预测值使用公式 `=0.5*B4+0.5*C3` 计算，标准误差使用公式 `=SQRT(SUMXMY2(B5:B7,C4:C6)/3)` 计算。

![](img/Figure-7.6.jpg)

**图 7.6：** 指数平滑模型输出 - 预测价格和标准误差

预测和标准误差计算如 *图 7.7* 所示：

![](img/Figure-7.7.jpg)

**图 7.7：** 指数平滑模型输出 - 预测价格和标准误差及公式

*图 7.8* 显示了指数平滑模型的折线图（实际值 vs 预测值）。

![](img/Figure-7.8.jpg)

**图 7.8：** 指数平滑模型输出 - 折线图（实际值 vs 预测值）

尝试将阻尼因子更改为 0.7 和 0.9 并运行指数平滑。根据阻尼因子，alpha 值将进行调整，并且随着阻尼因子值的增加，图形的线条变得更加平滑。

*   **波动性更大的数据**
    *   如果阻尼因子较低（~0.1），则 alpha 较高（~0.9）
*   **波动性较小的数据**
    *   如果阻尼因子较高（~0.9），则 alpha 较低（~0.1）

### 指数平滑的类型

指数平滑方法进一步分为三种方法，用于估计指数平滑。它们如下：

*   单次指数平滑
*   双次指数平滑
*   三次指数平滑

![](img/Figure-7.9.jpg)

**图 7.9：** 指数平滑方法的类型

*   **单次指数平滑 (SES)：** 此方法用于没有季节性模式或趋势的单变量时间序列数据。它有一个称为平滑因子的单个参数，用 alpha (α) 表示，范围在 0 到 1 之间，用于控制过去观测值的影响，其影响随着基础指数平滑方法呈指数递减。

数学上用以下公式表示：

`s[t] = αx[t]+(1 – α)s[t-1]`

其中，

*   `s[t]` -> 当前平滑统计量（of `xt`）
*   `s[t-1]` -> 先前的平滑统计量
*   `α` -> 平滑因子（范围 0 到 1）
*   `t` -> 时间

**双次指数平滑 (DES)：** 名称意味着两个参数在此平滑方法中起着至关重要的作用，并且最适合具有线性趋势但没有季节性模式的数据。这些参数是 alpha(α) 和 beta(β)，第一个用于水平，第二个用于趋势。

此方法表现出具有线性和指数趋势的平滑。它支持两种趋势，分别以加法和乘法方式呈现。

*   加法趋势：具有线性趋势的 DES。
*   乘法趋势：具有指数趋势的 DES。

这也称为 **二阶指数平滑** 技术。

数学上用以下公式表示：

`Y[t+1] =L[t] +(h)T[t]`
`L[t] = αY[t] + (1 – α)(L[t-1] + T[t-1])`
`T[t] = β(L[t] – L[t-1]) + (1 – β)T[t-1]`

其中，

*   `L` -> 水平
*   `T` -> 趋势
*   `Y[t+1]` -> 时间 `t+1` 的值
*   `L[t]` -> 时间 `t` 的水平值
*   `T[t]` -> 时间 `t` 的趋势值
*   `Alpha(α)` -> 水平参数
*   `Beta(β)` -> 趋势参数
*   `h` -> 预测范围

*   **三次指数平滑 (TES)：** 这是最... 这也是指数平滑技术的扩展之一，除了 alpha(α) 和 beta(β) 之外，还有 gamma(γ)。它支持具有趋势和季节性模式的单变量时间序列数据的季节性，并控制对季节性成分的影响。此方法也称为 **Holt-Winters** 指数平滑。

*   加法趋势：具有线性季节性的 TES。
*   乘法趋势：具有指数季节性的 TES。

数学上用以下公式表示：

`S[0]=x[0]`
`S[t]= α x[t]/C[t]-L+(1- α)(S[t-1]+b[t-1])`
`b[t]= β(S[t]-S[t-1])+(1- β)b[t-1]`
`C[t]= γx[t]/S[t]+(1- γ)C[t-1]`

其中，

*   `α` -> 平滑因子（范围 0 到 1）
*   `β` -> 趋势平滑因子（范围 0 到 1）
*   `γ` -> 季节性变化平滑因子（范围 0 到 1）
*   `t` -> 时间段
*   `b[t]` -> 时间 **“t”** 的趋势最佳估计值



### 使用 Excel 实现 TSA&F 的三重指数平滑模型

季节性柴油数据集如*图 7.10*所示：

![](img/Figure-7.10.jpg)

**图 7.10：** 季节性柴油数据集

*图 7.11*展示了柴油数据集的折线图，以理解时间序列数据。

![](img/Figure-7.11.jpg)

**图 7.11：** 季节性柴油数据集折线图

TES 技术使用季节-1 的数据，并找出一些初始值，以预测季节-2 的数据。

**步骤-1**：确定周期并找出一个季节的长度。在我们的案例中，一个季节包含四个周期。季节-1 的结束是第四个周期。

**步骤-2**：让我们从 5.5 开始作为`L[t]`，`T[t]`为 1.2，并计算`L[t] + T[t]`。

![](img/Figure-7.12.jpg)

**图 7.12：** 为柴油数据集初始化`Lt`、`Tt`和`Lt+Tt`

**步骤-3**：使用公式`=B2/AVERAGE(B2:B5)`计算季节性因子，如下所示：

![](img/Figure-7.13.jpg)

**图 7.13：** 从柴油数据集中找出第一个季节性因子

第一个季节性因子在步骤 3 中得出：

![](img/Figure-7.14.jpg)

**图 7.14：** 从柴油数据集中得出第一个季节性因子

**步骤-4：** 计算第二个季节的预测值。

让我们计算水平值(`Lt`)、趋势值(`Tt`)、`Lt`与`Tt`的和以及`dt/Lt`。

水平值(`Lt`)：使用公式`=(O5*B6)/L2+(1-O5)*J5`：

![](img/Figure-7.15.jpg)

**图 7.15：** 从柴油数据集计算水平值(`Lt`)

为季节性柴油数据集计算的水平值(`Lt`)如*图 7.16*所示：

![](img/Figure-7.16.jpg)

**图 7.16：** 从柴油数据集得出的水平值(`Lt`)

趋势值(`Tt`)：使用公式`=O6*(H6-H5)+(1-O6)*I5`：

![](img/Figure-7.17.jpg)

**图 7.17：** 从柴油数据集计算趋势值(`Tt`)

为季节性柴油数据集计算的趋势值(`Tt`)如*图 7.18*所示：

![](img/Figure-7.18.jpg)

**图 7.18：** 从柴油数据集得出的趋势值(`Tt`)

`Lt+Tt`：使用公式`=H6+I6`：

![](img/Figure-7.19.jpg)

**图 7.19：** 从柴油数据集计算水平值(`Lt`)+趋势值(`Tt`)

`dt/Lt`：使用公式`=B6/H6`：

![](img/Figure-7.20.jpg)

**图 7.20：** 从柴油数据集计算`dt/Lt`

为季节性柴油数据集计算的`dt/Lt`如*图 7.21*所示：

![](img/Figure-7.21.jpg)

**图 7.21：** 从柴油数据集得出的`dt/Lt`

第二个季节的季节性因子 `=O7*K6+(1-O7)*L2`

![](img/Figure-7.22.jpg)

**图 7.22：** 从柴油数据集得出的第二个季节的季节性因子

所有值已准备就绪，可以计算数据集中剩余的行。

![](img/Figure-7.23.jpg)

**图 7.23：** 水平值(`Lt`)、趋势值(`Tt`)、`Lt`与`Tt`的和、`dt/Lt`和季节性因子已准备就绪

**步骤-6：** 将单元格向下拖动至数据集底部。

![](img/Figure-7.24.jpg)

**图 7.24：** TES 数据集

现在，让我们将预测值添加到折线图中并查看结果。

*图 7.25*展示了根据前述计算得出的三重指数平滑预测结果。

![](img/Figure-7.25.jpg)

**图 7.25：** TES 折线图

### 使用 Python 实现 SES 和 DES 模型

使用`diesel_price TES – Python.CSV`文件将实现 SES 和 DES 模型。

```python
#load basic libraries
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

#load statsmodels
from statsmodels.tsa.api import ExponentialSmoothing, SimpleExpSmoothing, Holt

%matplotlib inline

df_diesel_price = pd.read_csv('diesel_price TES - Python.CSV', header=0, index_col=0)
df_diesel_price.head()
```

**输出**

![](img/Figure-7.26.jpg)

**图 7.26：** 柴油价格数据集

```python
pl = df_diesel_price.plot()
pl.set_xlabel("Year")
pl.set_ylabel("Diesel Price")
```

**输出**

![](img/Figure-7.27.jpg)

**图 7.27：** 柴油价格数据集折线图（理解线性度和季节性）

计算 SES、DES 并进行预测

```python
#α Smoothing factor (Range 0 to 1)
alpha = 0.90

#β Trend smoothing factor (Range 0 to 1)
beta = 0.10

print("##########################################")
print("Smoothing factor :",alpha)
print("Trend smoothing factor  :",beta)
print("##########################################")

print("#################################################")
print("Adding two columns for this analysis -  SES and DES")
print("#################################################")

#SES column initialization
df_diesel_price["SES"] = 0.00

#DES column initialization
df_diesel_price["DES"] = 0.00

#DES column
df_diesel_price["SES"][0] = df_diesel_price["Diesel_ price"][0]

#SES and DES column calculations
df_diesel_price["DES"][0] = df_diesel_price["Diesel_ price"][1] - df_diesel_price["Diesel_ price"][0]

x = 1
while x < 50:
    x += 1

for i in range(1,50):
    #SES calculation
    #Lt = αYt + (1 – α)(Lt-1 + Tt-1) ==> Calculation
    df_diesel_price["SES"][i] = alpha * df_diesel_price["Diesel_ price"][i] + (1-alpha) * (df_diesel_price["SES"][i-1] + df_diesel_price["DES"][i-1])
    
    #DES calculation
    #Tt = β(Lt – Lt-1) + (1 – β)Tt-1 ==> Calculation
    df_diesel_price["DES"][i] = beta * ( df_diesel_price["SES"][i] - df_diesel_price["SES"][i-1] ) + (1-beta) * df_diesel_price["DES"][i-1]

df_diesel_price["Forecast"] = 0.00

#Forecasting Calculation
for i in range(2,50):
    #Yt+1 =Lt +(h)Tt
    df_diesel_price["Forecast"][i] = df_diesel_price["SES"][i-1] + df_diesel_price["DES"][i-1]

df_diesel_price.head(5)
```

**输出**

```
##########################################
Smoothing factor : 0.9
Trend smoothing factor  : 0.1
##########################################
#################################################
Adding two columns for this analysis -  SES and DES
#################################################
```

![](img/Figure-7.28.jpg)

**图 7.28：** 包含 SES、DES 和预测值的柴油价格数据集

**计算绝对误差**

```python
print("#########################################################################")
print("Adding Absolute Error column for this analysis using Actuals and Forecast")
print("#########################################################################")

#new Absolute-Error column
df_diesel_price["Absolute-Error"] = 0.00

for i in range(1,50):
    df_diesel_price["Absolute-Error"][i] = abs(df_diesel_price["Diesel_ price"][i] - df_diesel_price["Forecast"][i] )

df_diesel_price.head(10)
```

```
####################################################################
Adding an Absolute Error column for this analysis using Actuals and Forecast
####################################################################
```

![](img/Figure-7.29.jpg)

**图 7.29：** 包含绝对误差的柴油价格数据集

```python
pl = df_diesel_price.plot()
pl.set_xlabel("Year")
pl.set_ylabel("Diesel Price")
```

![](img/Figure-7.30.jpg)

**图 7.30：** 最终数据集中各列的折线图

**注意：**

*   指数平滑技术需要三个主要的数据量来进行分析和预测——最近时期的数据点、该时期的实际数据点以及适当的平滑常数。每种指数平滑类型都是独特的，并具有特定的参数（`alpha`、`beta`和`gamma`）。



## 指数平滑

指数平滑具有主要优点和局限性，因为时间序列数据更平滑，且不易受异常值影响。它通过考虑实际预测与实际发生值之间的差异，从给定的数据序列中产生准确的预测。使用单变量时间序列数据和平滑常数，它易于学习和应用。就局限性而言，它适用于短期预测目的，适用于没有周期性变化的数据序列，并且在预测给定时间序列数据中存在的季节性变化数据点时，其结果不准确。

## 误差-趋势-季节性 (ETS)

误差-趋势-季节性模型用于时间序列分解。它将时间序列分解为三个组成部分：**误差 (E)**、**趋势 (T)** 和 **季节性 (S)**。专门用于单变量预测，并侧重于趋势和季节性组成部分。所有这些因素都用于平滑时间序列数据并进行预测。

ETS 模型是一系列时间序列模型，其底层状态空间模型包含一个水平分量、一个趋势分量 (T)、一个季节性分量 (S) 和一个误差项 (E)。

![图 7.31：误差-趋势-季节性](img/Figure-7.31.jpg)

在进行时间序列分析和预测时，这种 ETS 方法有助于我们更好地理解时间序列数据，例如趋势、季节性和噪声等分解后的组成部分。

#### ETS 特征

误差-趋势-季节性具有明确的分类体系，每个组成部分都有其特征。分类体系包括加法 (A)、乘法 (M)、加法阻尼 (Ad) 和乘法阻尼 (Md)。

**加法 (A)**：当季节性变化在记录时间内相对恒定时。

**乘法 (M)**：当季节性数据变化在记录时间内增加时。

加法/乘法阻尼 (Ad/Md)：当数据具有趋势和季节性组成部分，并且能够分离季节性、水平和阻尼趋势时。

*   **误差**：可以是加法或乘法。
*   **趋势**：可以是无、加法、加法阻尼、乘法或乘法阻尼。
*   **季节性**：可以是无、加法或乘法。

基于分类体系组成部分，我们可以开发 30 种具有不同误差、趋势和季节性类型的 ETS 模型。

![图 7.32：ETS 模型的加法 (15) 和乘法 (15) 组合](img/Figure-7.32.jpg)

ETS 在时间序列分析和预测中支持的不同时间序列场景。

![图 7.33：时间序列场景](img/Figure-7.33.jpg)

#### ETS 模型类型

*   指数趋势法：也称为**指数平滑法**。
*   简单指数平滑法：也称为**单指数平滑**。
*   Holtz-Winter 季节性法：也称为**三指数平滑**。
*   Holt 线性趋势法：也称为**双指数平滑**。

由于所有这些技术都使用具有趋势、误差和季节性模式的单变量时间序列数据的季节性，因此它们将被视为 ETS 模型，并且本章前面已经通过经典示例详细讨论了所有方法。

#### 使用 Python 实现 ETS 模型

```python
#load basic libraries
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
from statsmodels.tsa.exponential_smoothing.ets import ETSModel
%matplotlib inline

#load diesel_price ETS - Python.csv file
df_diesel_price = pd.read_csv("diesel_price ETS - Python.csv", header=0, index_col=0)
df_diesel_price.head()
```

![图 7.34：柴油价格数据集](img/Figure-7.34.jpg)

```python
print("############################################")
print("        Diesel Price  line plot             ")
print("############################################")
df_diesel_price.plot()
```

```
############################################
Diesel Price  line plot
############################################
```

![图 7.35：柴油价格折线图](img/Figure-7.35.jpg)

```python
import statsmodels as sm
import statsmodels.api as sm
import matplotlib.pyplot as plt
import pandas as pd
%matplotlib inline

print("#####################################################")
print("    Diesel Price - Decomposition ETS (additive)      ")
print("#####################################################")
decomposition = sm.tsa.seasonal_decompose(df_diesel_price["Diesel price"], model = 'additive',extrapolate_trend='freq', period=2)
fig = decomposition.plot()
plt.rcParams['figure.figsize'] = [10,5]
```

```
#####################################################
    Diesel Price - Decomposition ETS (additive)
#####################################################
```

![图 7.36：柴油价格 - 分解 ETS (加法)](img/Figure-7.36.jpg)

```python
print("############################################################")
print("    Diesel Price - Decomposition ETS (multiplicative)       ")
print("############################################################")
decomposition = sm.tsa.seasonal_decompose(df_diesel_price["Diesel price"], model = 'multiplicative',extrapolate_trend='freq', period=2)
fig = decomposition.plot()
plt.rcParams['figure.figsize'] = [10,5]
```

```
############################################################
    Diesel Price - Decomposition ETS (multiplicative)
############################################################
```

![图 7.37：柴油价格 - 分解 ETS (乘法)](img/Figure-7.37.jpg)

```python
print("##############################################################")
print("    Diesel Price - Decomposition ETS (additive damped)        ")
print("##############################################################")
decomposition = sm.tsa.seasonal_decompose(df_diesel_price["Diesel price"], model = 'additivedamped',extrapolate_trend='freq', period=2)
fig = decomposition.plot()
plt.rcParams['figure.figsize'] = [10,5]
```

```
##############################################################
    Diesel Price - Decomposition ETS (additive damped)
##############################################################
```

![图 7.38：柴油价格 - 分解 ETS (加法阻尼)](img/Figure-7.38.jpg)

```python
print("####################################################################")
print("    Diesel Price - Decomposition ETS (multiplicativedamped)         ")
print("####################################################################")
decomposition = sm.tsa.seasonal_decompose(df_diesel_price["Diesel price"], model = 'multiplicativedamped',extrapolate_trend='freq', period=2)
fig = decomposition.plot()
plt.rcParams['figure.figsize'] = [10,5]
```

```
####################################################################
    Diesel Price - Decomposition ETS (multiplicativedamped)
####################################################################
```

![图 7.39：柴油价格 - 分解 ETS (乘法阻尼)](img/Figure-7.39.jpg)

**注意：** ETS 模型将时间序列分解为三个组成部分：误差 (E)、趋势 (T) 和季节性 (S)，这专门用于单变量预测，并侧重于趋势和季节性组成部分。所有这些因素都用于平滑时间序列数据并进行预测。

#### ETS 模型类型

*   指数趋势法：也称为**指数平滑法**。
*   简单指数平滑法：也称为**单指数平滑**。
*   Holtz-Winter 季节性法：也称为**三指数平滑**。
*   Holt 线性趋势法：也称为**双指数平滑**。

## 指数加权移动平均 (EWMA)



我们在*第 6 章，探索时间序列模型 - AR、MA、ARMA 和 ARIMA*中讨论了 EMA，而 EWMA 是 EMA 的扩展，是一种统计度量，并假设给定数据集中的观测值服从正态分布。该方法根据数据的权重来考虑历史数据。当数据变得陈旧时，移动平均会赋予其较低的权重，并且该权重随时间呈指数级下降。

指数加权移动平均引入了参数`alpha(α)`，它决定了 EWMA 计算中的当前数据点，该计算用于基于时间序列分析数据构建波动率模型。

从数学上讲，我们可以用以下公式表示该方法：

`EWMA(t) = α * x(t) + (1- α) * EWMA[(t-1)]`

*   `EWMA(t)` -> 时间 t 的移动平均值
*   `Alpha(α)` -> 混合参数的度 [范围在 0 和 1 之间]
*   `x(t)` -> 信号值
*   `EWMA[(t-1)]` -> 时间 t-1 的移动平均值

该方法本质上是一个递归函数，因此当前观测值是使用前一个观测值计算的，这有助于权重随时间呈指数级下降。

`EWMA(t) = α * x(t) + (1- α) * (α * x(t-1)+(1- α)* EWMA[(t-2)])`

`EWMA(t) = α * x(t) + (1- α) * (α * x(t-1)+(1- α)*( α * x(t-2)+(1- α )*EWMA[(t-3)])`

### EWMA 的优势

*   它降低了给定时间序列数据集中的噪声，使数据更平滑。
*   它们能够快速检测到微小的变化，但对较大的变化响应较慢。
*   结果数据不会受到异常值的太大影响，因为每个数据点都是通过指数加权和移动平均方法计算的。

### EWMA 的局限性

*   数据集应具有连续数据以用于模型构建
*   该方法适用于微小的变化，不适合较大的变化过程
*   它降低了给定时间序列数据集中的噪声，使数据更平滑

### 使用 Excel 的 EWMA 模型用于 TSA&F（简单方法）

使用 Excel 实现 EWMA，使用柴油数据集，`Alpha(α)`为 0.3。

![](img/Figure-7.40.jpg)

**图 7.40：** 柴油数据集

**步骤 -1：**

在给定的数据集中应用公式 `EWMA(t) = α * x(t) + (1- α) * EWMA[(t-1)]`。`=G1*C4+(1-G1)*C3`。

![](img/Figure-7.41.jpg)

**图 7.41：** 柴油数据集 – EWMA 计算（Alpha =0.3）

*图 7.42* 显示了使用 EWMA 折线图（Alpha =0.3）的实际值与预测值对比折线图。

![](img/Figure-7.42.jpg)

**图 7.42：** 柴油数据集 – EWMA 折线图（Alpha =0.3）

**步骤 -2：**

![](img/Figure-7.43.jpg)

**图 7.43：** 柴油数据集 – EWMA 计算（Alpha =0.97）

*图 7.44* 显示了使用 EWMA 折线图（Alpha =0.97）的实际值与预测值对比折线图。

![](img/Figure-7.44.jpg)

**图 7.44：** 柴油数据集 – EWMA 折线图（Alpha =0.97）

### 使用 Python 实现 EWMA 模型

```python
#load required libraries
import numpy as np
import pandas as pd
from statsmodels.tsa.seasonal import seasonal_decompose

df_diesel_price = pd.read_csv("diesel_price EWMA - Python.csv", header=0, index_col=0)
df_diesel_price.plot()
```

![](img/Figure-7.45.jpg)

**图 7.45：** 柴油数据集 –折线图

```python
print("#######################################################")
print("    Diesel Price - EWMA (alpha=0.3,0.6 and 0.9)        ")
print("#######################################################")

df_diesel_price["EWMA(0.3)"] = df_diesel_price["Diesel_price"].ewm(alpha=.3, adjust=False).mean()
df_diesel_price["EWMA(0.5)"] = df_diesel_price["Diesel_price"].ewm(alpha=.5, adjust=False).mean()
df_diesel_price["EWMA(0.9)"] = df_diesel_price["Diesel_price"].ewm(alpha=.9, adjust=False).mean()

df_diesel_price.head(5)
```

```
#######################################################
    Diesel Price - EWMA (alpha=0.3,0.6 and 0.9)        
#######################################################
```

![](img/Figure-7.46.jpg)

**图 7.46：** 柴油数据集 – EWMA 值

```python
print("#############################################################")
print("    Diesel Price - EWMA (alpha=0.3,0.6 and 0.9) line plot    ")
print("#############################################################")

df_diesel_price.plot()
```

```
#############################################################
    Diesel Price - EWMA (alpha=0.3,0.6 and 0.9) line plot    
#############################################################
```

![](img/Figure-7.47.jpg)

**图 7.47：** 柴油数据集 – EWMA 值（折线图）

![](img/Figure-7.48.jpg)

**图 7.48：** 柴油数据集 – EWMA 值（来自 Excel 的折线图）

**注意：** EWMA 方法根据数据的权重来考虑历史数据。当数据变得陈旧时，移动平均会赋予其较低的权重，并且该权重随时间呈指数级下降。

指数加权移动平均引入了参数`alpha(α)`，它决定了 EWMA 计算中的当前数据点，该计算用于基于时间序列分析数据构建波动率模型。

### 结论

在本章中，我们详细讨论了使用单变量时间序列数据的各种强大时间序列分析和预测方法，包括指数平滑及其子类型 SES、DES 和 TES，以及使用 Excel 和 Python 的实现。

我们探讨了 TSA&F 的所有技术和要求，例如需要最近时期的预测数据点、该时期的实际数据点以及适当的平滑常数来构建模型。

指数平滑、指数加权移动平均的优势和局限性，以及使用 Excel 工具“Excel 中的数据分析工具库”和 Python 代码的模型实现。

我们详细研究了误差-趋势-季节性（ETS），其特征、分类和类型。ETS 在时间序列分析和预测中支持的不同时间序列场景。

本章将为理解用于 TSA&F 的统计模型的指数平滑、其局限性、优势、特征以及使用数据实现它们的各种技术提供坚实的基础。

在下一章中，我们将讨论各种向量自回归方法以及使用 VAR 模型解决时间序列问题的基本要求。VAR 与 AR 的区别。向量自回归的子类型、特征和实现。

### 要点回顾

在本章中，记住以下几点很重要，它们将在本书中随时用到：

*   理解用于 TSA&F 的指数平滑模型及其重要性，并配有清晰的示例。
*   探索各种指数平滑方法，它们进一步分为三种子类型方法来估计指数平滑。它们如下：
    *   单次指数平滑
    *   双次指数平滑
    *   三次指数平滑
*   误差-趋势-季节性（ETS）及其特征。ETS 的分类，如加法(A)、乘法(M)、加法阻尼(Ad)和乘法阻尼(Md)。加法(15)和乘法(15)在 ETS 组件中的组合。
*   理解 ETS 在时间序列分析和预测中支持的不同时间序列场景。
*   详细研究指数加权移动平均（EWMA）模型，其优势、局限性，以及使用 Excel 和 Python 的实现。

# 第 8 章

## 探索向量自回归及其子集（VAR、VMA 和 VARMA）

### 引言



在上一章中，我们详细讨论了时间序列分析中的指数平滑、ETS 和 EWMA 模型及其特性，包括 SES、DES 和 TES 的子类型，以及如何使用样本数据集进行实现，并通过 Excel 和 Python 代码进行可视化。本章将帮助我们探索向量自回归（VAR）方法以及使用 VAR 模型解决时间序列问题的基本要求。我们将研究其子类型，详细探讨其特性、实现方法，以及带有外生变量的 ARIMA 扩展——季节性自回归积分移动平均（SARIMA）和分数自回归积分移动平均（FARIMA）。

### 结构

在本章中，我们将讨论以下主题：

*   向量自回归方法及其基本要求

*   AR 与 VAR 的区别

*   多元时间序列分析与预测

    *   VAR

    *   VMA

    *   VARMA

    *   VARMAX

*   SARIMA 与 FARIMA

到目前为止，我们已经讨论了各种单变量时间序列分析、预测技术及其优点和局限性。当我们需要处理多元时间序列时，我们有专门的技术；它们是`VAR`、`VMA`和`VARMA`。

### 理解向量自回归

我们已经讨论了单变量时间序列数据，它只包含一个时间相关变量，我们已经分析了它们并得出了预测结果。而在多元讨论中，时间序列数据包含多个时间相关变量，每个变量不仅依赖于其过去的观测值，也依赖于其他变量的当前观测值。VAR 模型有严格的要求，如下所述：“两个或更多的时间序列变量以及它们之间的关系。”

本章主要关注向量自回归（VAR）模型及其子类型，当处理两个或更多相互影响的时间序列变量时，该模型是最合适的。这涉及到时间序列数据之间的动态关系和双向运动行为，特别是为基于“宏观经济”的预测设计预测工具。

VAR 模型通过理解变量之间的动态协作，为因变量提供有效建议，非常适合预测多个变量。该模型能有效处理股票交易、经济和货币通胀率行为，因为它能够演示预测任何平稳或非平稳的时间序列变量。

#### VAR 与其他 TSA&F 模型的区别

VAR 模型与其他主要模型如 AR、MA 和 ARIMA 不同，所有这些模型都用于单变量时间序列数据和单向模型，因变量受其过去值的影响，而 VAR 模型处理多元时间序列数据和双向模型，因变量受其过去值或其他变量的影响。

#### 从 AR 方程数学推导 VAR

自回归（AR）模型可以用以下方程表示。我们在*第 6 章：探索时间序列模型 - AR、MA、ARMA 和 ARIMA*中讨论过这一点。

`Y[t]=C+ α[1]Y[t−1]+ α[2]Y[t−1]+ α[3]Y[t−1]+……+ α[n]Y[t−n] +ɛ[t]`

我们理解 VAR 是一个包含两个或更多相互影响的时间序列变量的多元时间序列。因此，VAR 模型方程可以写成时间序列数据集中两个或更多因变量的扩展形式。

让我们考虑`Y1`和`Y2`作为时间序列变量，在计算`Y1(t)`变量时，模型将使用两个变量（`Y1`和`Y2`）的滞后值。

例如，包含两个时间序列变量（`Y1`和`Y2`）的`VAR(1)`模型的方程将写成以下方程：

`Y[1,t]=C[1]+ α[11,1]Y[1,t−1]+ α[12,1]Y[2,t−1]+ ɛ[1,t]`

`Y[2,t]=C[2]+ α[21,1]Y[1,t−1]+ α[22,1]Y[2,t−1]+ ɛ[2,t]`

其中，

*   `Y[{1,t-1}]` -> `Y1`的第一个滞后值

*   `Y[{2,t-1}]` -> `Y2`的第一个滞后值

*   `n` -> 过去值

*   `C` -> 常数

*   `α` -> 每个‘n’的系数

*   `ɛ[t]` -> 时间误差或残差

我们可以用向量表示法写出`Y1`和`Y2`：

![](img/263.jpg)

对于包含`Y1`和`Y2`时间序列变量的`VAR(2)`，模型的方程如下：

`Y[1,t]=C[1]+ α[11,1]Y[1,t−1]+ α[12,1]Y[2,t−1]+ α[11,2]Y[1,t−2]+ α[12,2]Y[2,t−2]+ ɛ[1,t]`

`Y[2,t]=C[2]+ α[21,1]Y[1,t−1]+ α[22,1]Y[2,t−1]+ α[21,2]Y[1,t−2]+ α[22,1]Y[2,t−2]+ ɛ[2,t]`

从前面的方程中，我们可以理解模型的方程如何随着变量和滞后/p 值的增加而增加。因此，方程的长度随着变量数量的增加而直接成比例地增加。

#### 向量自回归（VAR）的优点

*   能够处理时间序列数据中相互关联的`VAR(1)`和`VAR(2)`的动态关系

*   由于是多元模型，适合获得更好的预测性能

*   是获取复杂时间序列数据行为的高度灵活的方法

*   是预测金融、营销策略和经济增长的合适模型

#### 向量自回归（VAR）的局限性

*   VAR 模型不负责数据中的非线性和基础结构变化

*   为了处理上述情况，我们需要额外的努力来测试稳定性和非线性

### 使用 Python 实现 VAR

让我们使用 Python 构建 VAR 模型；这里我们取股票买卖数据进行分析。VAR 实现涉及以下步骤：

1.  分析时间序列数据及其特性

2.  使用 ADF 方法测试数据平稳性

3.  训练-测试集划分

4.  重新运行 ADF 测试

5.  最优阶数（p）选择过程

6.  应用 VAR 算法

7.  残差序列相关性分析 [ScoR]

8.  构建预测 VAR 模型

9.  模型评估

![](img/Figure-8.1.jpg)

**图 8.1：** VAR 实现流程

#### 1. 分析时间序列数据及其特性

导入所有需要的库：

```python
####################################
#Import all the required libraries#
###################################
### Import pandas,numpy and matplot libraries
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
%matplotlib inline
### Import Statsmodels,adf and eval measures libraries
from statsmodels.tsa.api import VAR
from statsmodels.tsa.stattools import adfuller
from statsmodels.tools.eval_measures import rmse, aic
df_Stock_Buy_Selling = pd.read_csv('Stock_Buy_Selling.csv')
df_Stock_Buy_Selling.head()
```

![](img/Figure-8.2.jpg)

**图 8.2：** 股票买卖数据集

准备数据集：

```python
print("######################")
print("Preparing the dataset")
print("######################")
df_Stock_Buy_Selling = df_Stock_Buy_Selling[["Buy_stock_amount","Selling_stock_amount"]]
df_Stock_Buy_Selling.head()
```

![](img/Figure-8.3.jpg)

**图 8.3：** 股票买卖数据集

数据集可视化：

```python
print("\t\t\t\t**********************************************")
print("\t\t\t\t   Visualization of Stock Buy and Selling     ")
print("\t\t\t\t**********************************************")
df_Stock_Buy_Selling.plot()
```

```
**********************************************
Visualization of Stock Buying and Selling
**********************************************
```

![](img/Figure-8.4.jpg)

**图 8.4：** 股票买卖图表

在这里我们可以看到，买入和卖出金额具有高度相关性。我们理解这两个变量都在稳步增长，但卖出金额有一些下降。检查时间序列模式及其对数值。

```python
print("\t\t\t\t*****************************************************************")
```



`print("\t\t\t\t 股票买卖数据对数值中的时间序列模式 ")`

`print("\t\t\t\t*****************************************************************")`

`data = np.log(df_Stock_Buy_Selling).diff().dropna()`

`data.plot()`

![](img/Figure-8.5.jpg)

**图 8.5：** 股票买卖数据图

在此我们可以观察到，买卖之间的关系非常紧密，并遵循相同的线性模式，这表明两者相互依赖。

#### 2. 使用 ADF 方法检验数据平稳性

在对时间序列数据进行分析和预测之前，必须检验其是否平稳。我们已在*第 3 章：时间序列分析及其组成部分*中讨论过这一点。

平稳性是时间序列的基本特征；顾名思义，它意味着数据在分析时是稳定的，即时间序列数据的均值和方差不随时间变化。所有涉及时间序列的基础和高级数据建模都应满足**平稳性**，这将在后续章节中详细讨论。

平稳性使我们能够纳入序列的时间基础频率效应，如前所述，包括年、月、周、日、小时和分钟。

#### 增广迪基-福勒 (ADF) 检验

ADF 检验是检验时间序列数据平稳性的一种广泛使用的检验方法，它检验数据中存在单位根的原假设，并基于以下假设：

*   原假设 (H0)

    *   序列具有**单位根**，即序列是非平稳的

*   备择假设 (HA)

    *   序列**没有单位根**，即序列是平稳的

这里的 p 值是假设检验的边际显著性和事件发生的概率；在时间序列数据分析的平稳性检验中，关于“α”有两个可能性。α= 0.05（明确的显著性水平）。

*   p 值 > 0.05 无法拒绝 (**H0**)

*   p 值 <= 0.05 接受 (**H1**)

让我们尝试使用股票买卖数据集来找出 p 值。

```python
print("*********************************************")
print("Dickey-fuller Test - Result- Buy_stock_amount")
print("*********************************************")
df_adftest = adfuller(df_Stock_Buy_Selling["Buy_stock_amount"],autolag='AIC')
dfoutput=pd.Series(df_adftest[0:4],index=['Test Statistic','p-value','#lags used','Observation numbers for test'])
for key,value in df_adftest[4].items():
    dfoutput['critical value (%s)'%key]= value
print(dfoutput)
print("**************************************************")
print("Dickey-fuller Test - Result (Selling_stock_amount)")
print("**************************************************")
df_adftest = adfuller(df_Stock_Buy_Selling["Selling_stock_amount"],autolag='AIC')
dfoutput=pd.Series(df_adftest[0:4],index=['Test Statistic','p-value','#lags used','Observation numbers for test'])
for key,value in df_adftest[4].items():
    dfoutput['critical value (%s)'%key]= value
print(dfoutput)
```

**输出**

```
*********************************************
Dickey-fuller Test - Result- Buy_stock_amount
*********************************************
Test Statistics                    2.727828
p-value                           0.999088
#lags used                        4.000000
Observation numbers for test    194.000000
critical value (1%)              -3.464515
critical value (5%)              -2.876556
critical value (10%)             -2.574775
dtype: float64
```

**观察**

检验统计量为 2.727828

临界值 (1%) 为 -3.464515，(5%) 为 -2.876556，(10%) 为 -2.574775

p 值为 0.1

检验统计量 > 临界值

p 值 > 0.05。

根据结果，无法拒绝原假设。因此，该序列是非平稳的。

**输出**

```
**************************************************
Dickey-fuller Test - Result (Selling_stock_amount)
**************************************************
Test Statistics                   -0.345914
p-value                           0.918745
#lags used                        4.000000
Observation numbers for test    194.000000
critical value (1%)              -3.464515
critical value (5%)              -2.876556
critical value (10%)             -2.574775
dtype: float64
```

**观察**

检验统计量为 -0.345914

临界值 (1%) 为 -3.464515，(5%) 为 -2.876556，(10%) 为 -2.574775

p 值为 0.918745

检验统计量 > 临界值

p 值 > 0.05。

根据结果，无法拒绝原假设。因此，该序列是非平稳的。

由于两个变量都是非平稳的，我们将拆分数据集，取训练集并对其进行一阶差分，然后重新运行 ADF 检验。

#### 3. 训练集-测试集拆分

```python
print("#################################")
print("          Train-Test Split       ")
print("#################################")
test_split = 70
train = df_Stock_Buy_Selling[:-test_split]
test = df_Stock_Buy_Selling[-test_split:]
### Check size
print("Train dataset size:",df_train.shape)
print("Test dataset size:",df_test.shape)
```

**输出**

```
#################################
          Train-Test Split       
#################################
Train dataset size: : (129, 2)
Test dataset size: : (70, 2)
```

应用 `diff()` 函数沿给定轴计算训练数据集的一阶离散差分。

```python
print("#################################")
print("   Applying 1st difference       ")
print("#################################")
df_differ = df_train.diff().dropna()
df_differ.head()
```

**输出**

![](img/Figure-8.6.jpg)

**图 8.6：** 股票买卖数据一阶差分数据集

#### 4. 重新运行 ADF 检验

```python
print("****************************************************")
print("Re-run Dickey-fuller Test - Result- Buy_stock_amount")
print("****************************************************")
df_adftest = adfuller(df_differ["Buy_stock_amount"],autolag='AIC')
dfoutput=pd.Series(df_adftest[0:4],index=['Test Statistic','p-value','#lags used','Observation numbers for test'])
for key,value in df_adftest[4].items():
    dfoutput['critical value (%s)'%key]= value
print(dfoutput)
print("*********************************************************")
print("Re-run Dickey-fuller Test - Result (Selling_stock_amount)")
print("*********************************************************")
df_adftest = adfuller(df_differ["Selling_stock_amount"],autolag='AIC')
dfoutput=pd.Series(df_adftest[0:4],index=['Test Statistic','p-value','#lags used','Observation numbers for test'])
for key,value in df_adftest[4].items():
    dfoutput['critical value (%s)'%key]= value
print(dfoutput)
```

**输出**

```
****************************************************
Re-run Dickey-fuller Test - Result- Buy_stock_amount
****************************************************
Test Statistics                   -5.352843
p-value                           0.000004
#lags used                        3.000000
Observation numbers for test    124.000000
critical value (1%)              -3.484220
critical value (5%)              -2.885145
critical value (10%)             -2.579359
dtype: float64
```

**观察**

检验统计量为 -5.352843

临界值 (1%) 为 -3.484220，(5%) 为 -2.885145，(10%) 为 -2.579359

p 值为 0.000004

检验统计量 < 临界值

p 值 < 0.05。

根据结果，拒绝原假设。因此，该序列是平稳的。

```
*********************************************************
Re-run Dickey-fuller Test - Result (Selling_stock_amount)
*********************************************************
Test Statistics                   -1.104614
p-value                           0.713228
```





`#lags used 9.000000`

`Observation numbers for test 118.000000`

`critical value (1%) -3.487022`

`critical value (5%) -2.886363`

`critical value (10%) -2.580009`

`dtype: float64`

**观察**

检验统计量为 -1.104614

临界值 (1%) 为 -3.487022, (5%) 为 -2.886363, (10%) 为 -2.580009

p 值为 0.713228

检验统计量 > 临界值

p 值 > 0.05。

根据结果，无法拒绝原假设。因此，该序列是非平稳的。

#### 5. 应用 VAR 算法

```python
print("*****************************************")
print("      Building VAR model and summary     ")
print("*****************************************")
var_model = VAR(train)
VAR_results = var_model.fit(5)
VAR_results.summary()
```

```
*****************************************
      Building VAR model and summary     
*****************************************
```

![VAR 模型摘要](img/Figure-8.7.jpg)

**图 8.7：** VAR 模型摘要

#### 6. 最优阶数 (p) 选择过程

VAR 模型最优阶数的选择，要么通过迭代拟合 VAR 模型的递增阶数，要么使用 `select_order(maxlags)` 方法，然后选择使 VAR 模型 AIC 最小或 AIC 下降的阶数作为最佳拟合。

我们在这里尝试两种方法。

**迭代法**

```python
print("****************************************************************")
print("      Select the Order (P) of VAR model using iterative method  ")
print("****************************************************************")
for i in range(1,10):
    VAR_results = var_model.fit(i)
    print("******************************")
    print("Order =", i)
    print("AIC: ", VAR_results.aic)
    print("BIC: ", VAR_results.bic)
    print("******************************")
```

![最优阶数 (p) 选择过程 VAR -I](img/Figure-8.8.jpg)

**图 8.8：** 最优阶数 (p) 选择过程 VAR -I

![最优阶数 (p) 选择过程 VAR -II](img/Figure-8.9.jpg)

**图 8.9：** 最优阶数 (p) 选择过程 VAR -II

在前面的输出中，AIC 在滞后 5 期时降至最低，然后从滞后 6 期开始上升，因此选择滞后 5 期。

**Select_order(maxlags) 方法**

最优阶数 (p) → (* 标记最小值) 如图所示

```python
print("****************************************************************")
print("      Select the Order (P) of the VAR model using select_order      ")
print("****************************************************************")
Order_of_VAR_model = var_model.select_order()
Order_of_VAR_model.summary()
```

```
****************************************************************
      Select the Order (P) of the VAR model using select_order      
****************************************************************
```

![VAR 最优阶数 (p) 选择](img/Figure-8.10.jpg)

**图 8.10：** VAR 最优阶数 (p) 选择

#### 7. 残差序列相关性分析 [ScoR]

使用**Durbin Watson 统计量 (DWS)** 方法分析残差的序列相关性，用于检查残差中是否存在任何剩余的模式，主要用于加强模型和预测。

DWS 的值可以在 0 到 4 之间变化。

*   DWS -> 越接近 2， -> 不存在序列相关性。

*   DWS -> 越接近 0 -> 存在正序列相关性。

*   DWS -> 越接近 4 -> 存在负序列相关性。

```python
print("*************************************************************************")
print("Analysis of Serial-Correlation of Residuals using Durbin Watson-Statistic")
print("*************************************************************************")
from statsmodels.stats.stattools import durbin_watson
ScoR_DWS = durbin_watson(VAR_results.resid)
for col, val in zip(df_Stock_Buy_Selling.columns, ScoR_DWS):
    print(adjust(col), ':', round(val, 2))
```

```
**********************************************************************************
Analysis of Serial Correlation of Residuals using Durbin Watson Statistics
**********************************************************************************
Buy_stock_amount : 1.87
Selling_stock_amount : 2.04
```

序列相关性分析显示，对于两个变量，结果看起来都很好。

#### 8. 构建预测 VAR 模型

从之前的数据中找到滞后阶数以进行预测。

```python
print("*************************************")
print("Get the lag order from the VAR model ")
print("*************************************")
lag_order = VAR_results.k_ar
print("lag order :", lag_order)
```

**输出**

```
*************************************
Get the lag order from the VAR model
*************************************
lag order : 4
```

```python
print("*******************************")
print("Building Forecasting using lag ")
print("*******************************")
forecast_input = df_differ.values[-lag_order:]
forecast_input
```

```
*******************************
Building Forecasting using lag
*******************************
array([[14.08, 59.92],
       [13.74, 77.56],
       [14.26,  2.15],
       [14.7, 39.55]])
```

```python
print("*********************************")
print("Forecasting Dataset for analysis ")
print("*********************************")
fc_Stock_Buy_Selling = VAR_results.forecast(y=forecast_input, steps=test_split)
df_Stock_Buy_Selling_forecast = pd.DataFrame(fc_Stock_Buy_Selling, index=df_Stock_Buy_Selling.index[-test_split:], columns=df_Stock_Buy_Selling.columns + '_2d')
df_Stock_Buy_Selling_forecast
```

```
*********************************
Forecasting Dataset for analysis
*********************************
```

![预测数据集](img/Figure-8.11.jpg)

**图 8.11：** 预测数据集

```python
print("************************************************")
print("    Stock_Buy_Selling  Forecasting Plot         ")
print("************************************************")
df_Stock_Buy_Selling_forecast.plot()
```

![Stock_Buy_Selling 预测图](img/Figure-8.12.jpg)

**图 8.12：** Stock_Buy_Selling 预测图

#### 9. 模型评估

```python
forcast_actual = df_Stock_Buy_Selling_forecast["Buy_stock_amount_2d"] - df_Stock_Buy_Selling["Buy_stock_amount"]
forcast_data = df_Stock_Buy_Selling_forecast["Buy_stock_amount_2d"]
actual_data = df_Stock_Buy_Selling["Buy_stock_amount"]
me = np.mean(forcast_actual)
mae = np.mean(np.abs(forcast_actual))
mpe = np.mean((forcast_actual) / actual_data)   # MPE
rmse = np.mean((forcast_actual)**2)**.5  # RMSE
print("***************************")
print("       Model Evaluation    ")
print("***************************")
print("Mean :", me)
print("MAE (Mean absolute error)  :", mae)
print("MPE (Mean Percentage Error) :", mpe)
print("RMSE (Root Mean Squared Error) :", rmse)
```

**输出**

```
***************************
       Model Evaluation    
***************************
Mean : -3585.6982402764497
MAE (Mean absolute error)  : 3585.6982402764497
MPE (Mean Percentage Error) : -1.0477819392347547
RMSE (Root Mean Squared Error) : 3607.4479295363303
```

**注意：** VAR 模型最适合预测多个变量；该模型能有效处理股票交易、经济和货币通胀率行为，因为它能够演示对任何平稳或非平稳时间序列变量的预测。还有其他版本，包括门限 VAR、向量误差修正模型。在此模型中，预测依赖于历史数据并与经济状况相关。该模型不负责处理数据中的非线性和基础结构变化。

#### 向量自回归移动平均 (VARMA)




### VARMA 模型

VARMA 模型是“ARMA”模型的扩展，但该模型专门用于多元时间序列数据及其预测。它包含两个主要组成部分，即**向量自回归（VAR）**和**向量移动平均（VMA）**，类似于 ARMA 模型。ARMA 的简化格式用于分析多元时间序列。

向量自回归移动平均（VARMA）模型也可用于构建**向量自回归（VAR）**或**向量移动平均（VMA）**模型。

**VAR 模型**是**AR 模型**的典型广义模型，专门用于多元时间序列建模，在构建模型时考虑**滞后阶数‘p’**，且时间序列是平稳的。

**VMA 模型**是**MA 模型**的典型广义模型，专门用于多元时间序列建模，在构建模型时考虑**移动平均阶数‘q’**，且时间序列是平稳的。

VARMA 模型是 VAR 和 VMA 模型的组合，专门用于多元时间序列建模，在构建模型时同时考虑滞后阶数、移动平均和阶数。

要构建**VARMA**模型以及**VAR**和**VMA**模型，VARMA 模型的简单配置如下：

*   **VAR 模型** -> 将**q**参数设置为 0，**VARMA**模型即作为 VAR
*   **VMA 模型** -> 将**p**参数设置为 0，**VARMA**模型即作为 VMA

![](img/Figure-8.13.jpg)

**图 8.13：** 用于构建 VAR 和 VMA 的 VARMA 配置

**向量自回归（VARMA）的优点**

*   适用于排除趋势和季节性成分的多元时间序列数据
*   与其他模型相比，具有通过减少时间框架来提高模型性能的能力
*   是获取复杂多元时间序列数据行为的高度灵活方法
*   是微观经济分析和战略规划、高度复杂的定性方法和市场研究的合适模型

**向量自回归（VARMA）的局限性**

*   VARMA 分析的数据需求是巨大的数据量，以构建和演示模型。
*   在选择滞后长度（p 或 q）时应有主要考虑。
*   根据滞后的数量，无论是低量还是高量都会影响模型准确性和不准确的预测结果。

**从 AR 和 MA 方程数学推导 VARMA**

众所周知，VAR 是 AR 的广义模型

**Y[t]=C+ α[1]Y[t−1]+ α[2]Y[t−1]+ α[3]Y[t−1]+……+ α[n]Y[t−n] +ɛ[t]** **(AR)**

**Y[1,t]=C[1]+ α[11,1]Y[t−1,1]+ α[12,1]Y[t−1,2]+ ɛ[1,t] (VAR)**

众所周知，VMA 是 MA 的广义模型

**Y[t]=C+ Θ[1]** **ɛ[t-1] + Θ[2]** **ɛ[t-2]+ + Θ[n]** **ɛ[t-n] (MA)**

**Y[1,t]=C[11] +Θ[11]** **ɛ[t-1,1] + Θ[12]** **ɛ[t-2] (VMA)**

VARMA(p,q) → VAR + VMA

![](img/281.jpg)

### 使用 Python 实现 VARMA

让我们使用股票交易状态数据集进行此实现。

```python
####################################
### Import all the required libraries #
####################################

import pandas as pd
import numpy as np
import statsmodels.api as sm
from statsmodels.tsa.stattools import adfuller
from statsmodels.tsa.api import VAR
from statsmodels.tools.eval_measures import rmse, aic
from pmdarima import auto_arima
from statsmodels.tsa.stattools import adfuller
from statsmodels.tools.eval_measures import mse, rmse
from statsmodels.tsa.statespace.varmax import VARMAX, VARMAXResults
import matplotlib.pyplot as plt
%matplotlib inline

print("*********************************************")
print("      Load Stock Exchange Status Data        ")
print("*********************************************")

df_Stock_Exchange_Status = pd.read_csv("Stock_Exchange_Status.csv")
df_Stock_Exchange_Status.head()
```

```
*********************************************
      Load Stock Exchange Status Data        
*********************************************
```

![](img/Figure-8.14.jpg)

**图 8.14：** 股票交易状态数据集

准备数据集以进行进一步分析。

```python
print("#######################################")
print("            Preparing the dataset      ")
print("#######################################")

df_Stock_Exchange_Status = df_Stock_Exchange_Status[["Open_Stock_Rate", "Max__Stock_Rate", "Min__Stock_Rate", "Close__Stock_Rate"]]
df_Stock_Exchange_Status.head()
```

```
#######################################
            Preparing the dataset      
#######################################
```

![](img/Figure-8.15.jpg)

**图 8.15：** 股票交易状态数据集 – 为 VARMA 准备

```python
print("**********************************************")
print("   Visualization of Stock Exchange Status     ")
print("**********************************************")

df_Stock_Exchange_Status.plot()
```

```
**********************************************
   Visualization of Stock Exchange Status     
**********************************************
```

![](img/Figure-8.16.jpg)

**图 8.16：** 股票交易状态图

**平稳性检验 - Dickey-fuller 检验**

```python
print("*********************************************")
print("Dickey-fuller Test - Result- Open_Stock_Rate")
print("*********************************************")

df_adftest = adfuller(df_Stock_Exchange_Status["Open_Stock_Rate"], autolag='AIC')
dfoutput = pd.Series(df_adftest[0:4], index=['Test Statistic', 'p-value', '#lags used', 'Observation numbers for test'])
for key, value in df_adftest[4].items():
    dfoutput['critical value (%s)' % key] = value
print(dfoutput)
print("\n")

print("**************************************************")
print("Dickey-fuller Test - Result (Max__Stock_Rate )")
print("**************************************************")

df_adftest = adfuller(df_Stock_Exchange_Status["Max__Stock_Rate"], autolag='AIC')
dfoutput = pd.Series(df_adftest[0:4], index=['Test Statistic', 'p-value', '#lags used', 'Observation numbers for test'])
for key, value in df_adftest[4].items():
    dfoutput['critical value (%s)' % key] = value
print(dfoutput)
print("\n")

print("*********************************************")
print("Dickey-fuller Test - Result- Min__Stock_Rate ")
print("*********************************************")

df_adftest = adfuller(df_Stock_Exchange_Status["Min__Stock_Rate"], autolag='AIC')
dfoutput = pd.Series(df_adftest[0:4], index=['Test Statistic', 'p-value', '#lags used', 'Observation numbers for test'])
for key, value in df_adftest[4].items():
    dfoutput['critical value (%s)' % key] = value
print(dfoutput)
print("\n")

print("**************************************************")
print("Dickey-fuller Test - Result (Close__Stock_Rate)")
print("**************************************************")

df_adftest = adfuller(df_Stock_Exchange_Status["Close__Stock_Rate"], autolag='AIC')
dfoutput = pd.Series(df_adftest[0:4], index=['Test Statistic', 'p-value', '#lags used', 'Observation numbers for test'])
for key, value in df_adftest[4].items():
    dfoutput['critical value (%s)' % key] = value
print(dfoutput)
```

```
*********************************************
Dickey-fuller Test - Result- Open_Stock_Rate
*********************************************
Test Statistic                   7.137927
p-value                          1.000000
#lags used                       9.000000
Observation numbers for test    12.000000
critical value (1%)             -4.137829
critical value (5%)             -3.154972
critical value (10%)            -2.714477
dtype: float64
```

**观察**

测试统计量为 7.137927

临界值（1%）为-4.137829，（5%）为-3.154972，（10%）为-2.714477

p 值为 1.00

测试统计量 > 临界值

p 值 > 0.05。

根据结果，无法拒绝原假设。因此，该序列是非平稳的。



### Dickey-Fuller 检验结果

#### 最大股票收益率

```
Dickey-fuller Test - Result (Max__Stock_Rate )
**************************************************

Test Statistic                   1.318857
p-value                          0.996712
#lags used                       9.000000
Observation numbers for test     12.000000
critical value (1%)             -4.137829
critical value (5%)             -3.154972
critical value (10%)            -2.714477
dtype: float64
```

**观察结果**

检验统计量为 1.318857。临界值 (1%) 为 -4.137829，(5%) 为 -3.154972，(10%) 为 -2.714477。p 值为 0.996712。检验统计量 > 临界值。p 值 > 0.05。

根据结果，无法拒绝原假设。因此，该序列是非平稳的。

#### 最小股票收益率

```
Dickey-fuller Test - Result- Min__Stock_Rate
*********************************************

Test Statistic                   1.182309
p-value                          0.995861
#lags used                       9.000000
Observation numbers for test     12.000000
critical value (1%)             -4.137829
critical value (5%)             -3.154972
critical value (10%)            -2.714477
dtype: float64
```

**观察结果**

检验统计量为 1.182309。临界值 (1%) 为 -4.137829，(5%) 为 -3.154972，(10%) 为 -2.714477。p 值为 0.995861。检验统计量 > 临界值。p 值 > 0.05。

根据结果，无法拒绝原假设。因此，该序列是非平稳的。

#### 收盘股票收益率

```
Dickey-fuller Test - Result (Close__Stock_Rate)
**************************************************

Test Statistic                   1.934322
p-value                          0.998581
#lags used                       9.000000
Observation numbers for test     12.000000
critical value (1%)             -4.137829
critical value (5%)             -3.154972
critical value (10%)            -2.714477
dtype: float64
```

**观察结果**

检验统计量为 1.934322。临界值 (1%) 为 -4.137829，(5%) 为 -3.154972，(10%) 为 -2.714477。p 值为 0.998581。检验统计量 > 临界值。p 值 > 0.05。

根据结果，无法拒绝原假设。因此，该序列是非平稳的。

### VARMA(p,q) 阶数选择

让我们为数据集确定 VARMA(p,q) 的阶数。

#### 自动 ARIMA 检验 - 开盘股票收益率

```python
print("**************************************************")
print(" Auto ARIMA Test - on (Open_Stock_Rate)")
print("**************************************************")
auto_arima(df_Stock_Exchange_Status["Open_Stock_Rate"], error_action='ignore', trace=True, suppress_warnings=True, maxiter=10, seasonal=True, m=4)
```

```
Auto ARIMA Test - on (Open_Stock_Rate)
**************************************************

Perform stepwise search to minimize aic
ARIMA(2,1,2)(1,0,1)[4] intercept   : AIC=272.419, Time=0.12 sec
ARIMA(0,1,0)(0,0,0)[4] intercept   : AIC=262.261, Time=0.01 sec
ARIMA(1,1,0)(1,0,0)[4] intercept   : AIC=264.982, Time=0.05 sec
ARIMA(0,1,1)(0,0,1)[4] intercept   : AIC=264.675, Time=0.07 sec
ARIMA(0,1,0)(0,0,0)[4]             : AIC=261.820, Time=0.01 sec
ARIMA(0,1,0)(1,0,0)[4] intercept   : AIC=264.233, Time=0.04 sec
ARIMA(0,1,0)(0,0,1)[4] intercept   : AIC=264.161, Time=0.04 sec
ARIMA(0,1,0)(1,0,1)[4] intercept   : AIC=265.641, Time=0.08 sec
ARIMA(1,1,0)(0,0,0)[4] intercept   : AIC=263.096, Time=0.03 sec
ARIMA(0,1,1)(0,0,0)[4] intercept   : AIC=262.758, Time=0.05 sec
ARIMA(1,1,1)(0,0,0)[4] intercept   : AIC=264.825, Time=0.05 sec
Best model:  ARIMA(0,1,0)(0,0,0)[4]
Total fit time: 0.602 seconds
```

#### 自动 ARIMA 检验 - 最大股票收益率

```python
print("**************************************************")
print(" Auto ARIMA Test - on (Max__Stock_Rate)")
print("**************************************************")
auto_arima(df_Stock_Exchange_Status["Max__Stock_Rate"], error_action='ignore', trace=True,
           suppress_warnings=True, maxiter=10, seasonal=True, m=4)
```

```
Auto ARIMA Test - on (Max__Stock_Rate)
**************************************************

Perform stepwise search to minimize aic
ARIMA(2,0,2)(1,0,1)[4] intercept   : AIC=465.598, Time=0.17 sec
ARIMA(0,0,0)(0,0,0)[4] intercept   : AIC=296.526, Time=0.02 sec
ARIMA(1,0,0)(1,0,0)[4] intercept   : AIC=301.230, Time=0.08 sec
ARIMA(0,0,1)(0,0,1)[4] intercept   : AIC=282.941, Time=0.05 sec
ARIMA(0,0,0)(0,0,0)[4]             : AIC=492.981, Time=0.01 sec
ARIMA(0,0,1)(0,0,0)[4] intercept   : AIC=280.356, Time=0.03 sec
ARIMA(0,0,1)(1,0,0)[4] intercept   : AIC=286.232, Time=0.03 sec
ARIMA(0,0,1)(1,0,1)[4] intercept   : AIC=292.787, Time=0.06 sec
ARIMA(1,0,1)(0,0,0)[4] intercept   : AIC=279.698, Time=0.03 sec
ARIMA(1,0,1)(1,0,0)[4] intercept   : AIC=290.370, Time=0.07 sec
ARIMA(1,0,1)(0,0,1)[4] intercept   : AIC=279.870, Time=0.05 sec
ARIMA(1,0,1)(1,0,1)[4] intercept   : AIC=307.377, Time=0.07 sec
ARIMA(1,0,0)(0,0,0)[4] intercept   : AIC=278.525, Time=0.04 sec
ARIMA(1,0,0)(0,0,1)[4] intercept   : AIC=279.082, Time=0.10 sec
ARIMA(1,0,0)(1,0,1)[4] intercept   : AIC=316.621, Time=0.08 sec
ARIMA(2,0,0)(0,0,0)[4] intercept   : AIC=279.409, Time=0.04 sec
ARIMA(2,0,1)(0,0,0)[4] intercept   : AIC=2987.952, Time=0.03 sec
ARIMA(1,0,0)(0,0,0)[4]             : AIC=inf, Time=0.01 sec
Best model:  ARIMA(1,0,0)(0,0,0)[4] intercept
Total fit time: 0.985 seconds
```

#### 自动 ARIMA 检验 - 最小股票收益率

```python
print("**************************************************")
print(" Auto ARIMA Test - on (Min__Stock_Rate)")
print("**************************************************")
auto_arima(df_Stock_Exchange_Status["Min__Stock_Rate"], error_action='ignore', trace=True,
           suppress_warnings=True, maxiter=10, seasonal=True, m=4)
```

```
Auto ARIMA Test - on (Min__Stock_Rate)
**************************************************

Perform stepwise search to minimize aic
ARIMA(2,1,2)(1,0,1)[4] intercept   : AIC=269.834, Time=0.13 sec
ARIMA(0,1,0)(0,0,0)[4] intercept   : AIC=261.359, Time=0.01 sec
ARIMA(1,1,0)(1,0,0)[4] intercept   : AIC=264.497, Time=0.05 sec
ARIMA(0,1,1)(0,0,1)[4] intercept   : AIC=264.064, Time=0.06 sec
ARIMA(0,1,0)(0,0,0)[4]             : AIC=261.512, Time=0.01 sec
ARIMA(0,1,0)(1,0,0)[4] intercept   : AIC=263.216, Time=0.03 sec
ARIMA(0,1,0)(0,0,1)[4] intercept   : AIC=262.796, Time=0.04 sec
ARIMA(0,1,0)(1,0,1)[4] intercept   : AIC=264.544, Time=0.05 sec
ARIMA(1,1,0)(0,0,0)[4] intercept   : AIC=262.515, Time=0.03 sec
ARIMA(0,1,1)(0,0,0)[4] intercept   : AIC=262.118, Time=0.03 sec
ARIMA(1,1,1)(0,0,0)[4] intercept   : AIC=264.499, Time=0.03 sec
Best model:  ARIMA(0,1,0)(0,0,0)[4] intercept
Total fit time: 0.492 seconds
```

#### 自动 ARIMA 检验 - 收盘股票收益率

```python
print("**************************************************")
print(" Auto ARIMA Test - on (Close__Stock_Rate)")
print("**************************************************")
auto_arima(df_Stock_Exchange_Status["Close__Stock_Rate"], error_action='ignore', trace=True,
           suppress_warnings=True, maxiter=10, seasonal=True, m=4)
```

```
Auto ARIMA Test - on (Close__Stock_Rate)
**************************************************

Perform stepwise search to minimize aic
ARIMA(2,1,2)(1,0,1)[4] intercept   : AIC=271.551, Time=0.13 sec
ARIMA(0,1,0)(0,0,0)[4] intercept   : AIC=263.004, Time=0.01 sec
ARIMA(1,1,0)(1,0,0)[4] intercept   : AIC=266.085, Time=0.06 sec
ARIMA(0,1,1)(0,0,1)[4] intercept   : AIC=265.776, Time=0.07 sec
ARIMA(0,1,0)(0,0,0)[4]             : AIC=262.925, Time=0.01 sec
ARIMA(0,1,0)(1,0,0)[4] intercept   : AIC=264.904, Time=0.06 sec
ARIMA(0,1,0)(0,0,1)[4] intercept   : AIC=263.647, Time=0.07 sec
ARIMA(0,1,0)(1,0,1)[4] intercept   : AIC=266.137, Time=0.09 sec
```




`ARIMA(1,1,0)(0,0,0)[4] intercept   : AIC=264.204, Time=0.03 sec`

`ARIMA(0,1,1)(0,0,0)[4] intercept   : AIC=263.978, Time=0.04 sec`

`ARIMA(1,1,1)(0,0,0)[4] intercept   : AIC=266.035, Time=0.06 sec`

`Best model:   ARIMA(0,1,0)(0,0,0)[4]`

`Total fit time: 0.659 seconds`

尝试对股票交易所状态进行一阶差分。

```
print("***************************************************")
print("    1st order difference Stock Exchange Status     ")
print("***************************************************")
df_SES_transformed = df_Stock_Exchange_Status.diff().dropna()
df_SES_transformed.head()
```

![](img/Figure-8.17.jpg)

**图 8.17：** 股票交易所状态转换后

将划分数据集：

```
print("*******************************")
print("    Split Test and Train       ")
print("*******************************")
tt_split = 12
train = df_SES_transformed[0:-tt_split]
test = df_SES_transformed[-tt_split:]
test.head()
```

![](img/Figure-8.18.jpg)

**图 8.18：** 股票交易所状态测试数据

```
train.head()
```

![](img/Figure-8.19.jpg)

**图 8.19：** 股票交易所状态测试数据

使用 SES_transformed 数据构建 VARMA 模型。

```
print("*******************************")
print("     Build VARMS model         ")
print("*******************************")
model = VARMAX(df_SES_transformed, order=(1,2), trend='c')
SES_results = model.fit(maxiter=1000, disp=False)
SES_results.summary()
```

![](img/Figure-8.20.jpg)

**图 8.20：** 股票交易所状态摘要 - I

![](img/Figure-8.21.jpg)

**图 8.21：** 股票交易所状态摘要 - II

![](img/Figure-8.22.jpg)

**图 8.22：** 股票交易所状态摘要 - III

![](img/Figure-8.23.jpg)

**图 8.23：** 股票交易所状态摘要 - IV

从模型结果中获取预测值。

```
print("******************************************************")
print("     Stock Exchange Status Forecasting values         ")
print("******************************************************")
df_SES_forecast = SES_results.forecast(10)
df_SES_forecast
```

```
******************************************************
Stock Exchange Status Forecasting value
******************************************************
```

![](img/Figure-8.24.jpg)

**图 8.24：** 股票交易所状态预测数据集

```
print("******************************************************")
print("     Stock Exchange Status Forecasting Plot           ")
print("******************************************************")
df_SES_forecast.plot()
```

```
******************************************************
Stock Exchange Status Forecasting Plot
******************************************************
```

![](img/Figure-8.25.jpg)

**图 8.25：** 股票交易所状态预测图

#### 逆转换过程

我们使用了一阶差分进行预测；数据集需要逆转换以比较实际值和预测值。

```
print("******************************************************")
print(" Build the forecast values from the Ist difference ")
print("******************************************************")
df_SES_forecast['Open_Stock_Rate1d'] = (df_Stock_Exchange_Status
['Open_Stock_Rate'].iloc[-tt_split-1]-df_Stock_Exchange_Status
['Open_Stock_Rate'].iloc[-tt_split-2]) + df_SES_forecast
['Open_Stock_Rate'].cumsum()
df_SES_forecast['Open_Stock_Rate_Forecast'] = df_Stock_Exchange_Status['Open_Stock_Rate'].iloc[-tt_split-1] + df_SES_forecast
['Open_Stock_Rate'].cumsum()
df_SES_forecast['Max__Stock_Rate1d'] = (df_Stock_Exchange_Status
['Max__Stock_Rate'].iloc[-tt_split-1]-df_Stock_Exchange_Status
['Max__Stock_Rate'].iloc[-tt_split-2]) + df_SES_forecast
['Max__Stock_Rate'].cumsum()
df_SES_forecast['Max__Stock_Rate_Forecast'] = df_Stock_Exchange_
Status['Max__Stock_Rate'].iloc[-tt_split-1] + df_SES_forecast
['Max__Stock_Rate'].cumsum()
df_SES_forecast['Min__Stock_Rate1d'] = (df_Stock_Exchange_Status
['Min__Stock_Rate'].iloc[-tt_split-1]-df_Stock_Exchange_Status
['Min__Stock_Rate'].iloc[-tt_split-2]) + df_SES_forecast['Min__Stock_Rate'].cumsum()
df_SES_forecast['Min__Stock_Rate_Forecast'] = df_Stock_Exchange_Status['Min__Stock_Rate'].iloc[-tt_split-1] + df_SES_forecast['Min__Stock_Rate'].cumsum()
df_SES_forecast['Close__Stock_Rate1d'] = (df_Stock_Exchange_Status['Close__Stock_Rate'].iloc[-tt_split-1]-df_Stock_Exchange_Status['Close__Stock_Rate'].iloc[-tt_split-2]) + df_SES_forecast['Close__Stock_Rate'].cumsum()
df_SES_forecast['Close__Stock_Rate_Forecast'] = df_Stock_Exchange_Status['Close__Stock_Rate'].iloc[-tt_split-1] + df_SES_forecast['Close__Stock_Rate'].cumsum()
print("**********************************************************"
"***************")
print(Stock Exchange Status Forecasting - After Invert Transformation Process   ")
print("**********************************************************"
"***************")
df_SES_forecast
```

```
print("**********************************************************"
"**********")
print("   Stock Exchange Status Actual Vs Forecasting - Open_Stock_Rate    ")
print("**********************************************************"
"**********")
df_Stock_Exchange_Status['Open_Stock_Rate'][-tt_split:].plot(figsize=(10,5),legend=True).autoscale(axis='x',tight=True)
df_SES_forecast["Open_Stock_Rate_Forecast"].plot(legend=True)
```

```
********************************************************************
Stock Exchange Status Actual Vs Forecasting - Open_Stock_Rate
********************************************************************
```

![](img/Figure-8.26.jpg)

**图 8.26：** 股票交易所状态实际值与预测值对比 - 开盘股价

```
print("**********************************************************"
"**********")
print("   Stock Exchange Status Actual Vs Forecasting - Max__Stock_Rate    ")
print("**********************************************************"
"**********")
df_Stock_Exchange_Status['Max__Stock_Rate'][-tt_split:].plot
(figsize=(10,5),legend=True).autoscale(axis='x',tight=True)
df_SES_forecast["Max__Stock_Rate_Forecast"].plot(legend=True)
```

```
********************************************************************
Stock Exchange Status Actual Vs Forecasting - Max__Stock_Rate
********************************************************************
```

![](img/Figure-8.27.jpg)

**图 8.27：** 股票交易所状态实际值与预测值对比 - 最高股价

```
print("**********************************************************"
"**********")
print("   Stock Exchange Status Actual Vs Forecasting - Max__Stock_Rate    ")
print("**********************************************************"
"**********")
df_Stock_Exchange_Status['Min__Stock_Rate'][-tt_split:].plot(figsize=(10,5),legend=True).autoscale(axis='x',tight=True)
df_SES_forecast["Min__Stock_Rate_Forecast"].plot(legend=True)
```

```
********************************************************************
Stock Exchange Status Actual Vs Forecasting - Max__Stock_Rate
********************************************************************
```

![](img/Figure-8.28.jpg)

**图 8.28：** 股票交易所状态实际值与预测值对比 - 最高股价

```
print("************************************************************"
"**********")
print("   Stock Exchange Status Actual Vs Forecasting - Close__Stock_Rate    ")
print("************************************************************"
"**********")
df_Stock_Exchange_Status['Close__Stock_Rate'][-nobs:].plot(figsize=(10,5),legend=True).autoscale(axis='x',tight=True)
df_SES_forecast["Close__Stock_Rate_Forecast"].plot(legend=True)
```

```
**********************************************************************
Stock Exchange Status Actual Vs Forecasting - Close__Stock_Rate
**********************************************************************
```

![](img/Figure-8.29.jpg)




**图 8.29：** 交易所状态实际值与预测值对比 - 收盘 __ 股票 _ 汇率

#### 使用实际值和预测值评估交易所状态模型

```python
print("************************************************************")
print("    模型评估（交易所状态）   - 开盘 _ 股票 _ 汇率 1 天    ")
print("************************************************************")

forcast_actual = df_SES_forecast["Open_Stock_Rate1d"] - df_Stock_Exchange_Status["Open_Stock_Rate"]
forcast_data = df_SES_forecast["Open_Stock_Rate1d"]
actual_data = df_Stock_Exchange_Status["Open_Stock_Rate"]

me = np.mean(forcast_actual)
mae = np.mean(np.abs(forcast_actual))
mpe = np.mean((forcast_actual) / actual_data)
rmse = np.mean((forcast_actual)**2)**.5

print("均值 :", me)
print("MAE（平均绝对误差） :", mae)
print("MPE（平均百分比误差） :", mpe)
print("RMSE（均方根误差） :", rmse)
```

```
************************************************************
模型评估（交易所状态）   - 开盘 _ 股票 _ 汇率 1 天
************************************************************
均值 : -16511.796682144053
MAE（平均绝对误差）  : 16511.796682144053
MPE（平均百分比误差） : -1.0022724210314726
RMSE（均方根误差） : 16511.796682144053
```

```python
print("************************************************************")
print("    模型评估（交易所状态）   - 最高 __ 股票 _ 汇率      ")
print("************************************************************")

forcast_actual = df_SES_forecast["Max__Stock_Rate1d"] - df_Stock_Exchange_Status["Max__Stock_Rate"]
forcast_data = df_SES_forecast["Max__Stock_Rate1d"]
actual_data = df_Stock_Exchange_Status["Max__Stock_Rate"]

me = np.mean(forcast_actual)
mae = np.mean(np.abs(forcast_actual))
mpe = np.mean((forcast_actual) / actual_data)
rmse = np.mean((forcast_actual)**2)**.5

print("均值 :", me)
print("MAE（平均绝对误差）  :", mae)
print("MPE（平均百分比误差） :", mpe)
print("RMSE（均方根误差） :", rmse)
```

```
************************************************************
模型评估（交易所状态）   - 最高 __ 股票 _ 汇率
************************************************************
均值 : -16327.973700180823
MAE（平均绝对误差）  : 16327.973700180823
MPE（平均百分比误差） : -0.9900289769591621
RMSE（均方根误差） : 16327.973700180823
```

```python
print("************************************************************")
print("    模型评估（交易所状态）   - 最低 __ 股票 _ 汇率      ")
print("************************************************************")

forcast_actual = df_SES_forecast["Min__Stock_Rate1d"] - df_Stock_Exchange_Status["Min__Stock_Rate"]
forcast_data = df_SES_forecast["Min__Stock_Rate1d"]
actual_data = df_Stock_Exchange_Status["Min__Stock_Rate"]

me = np.mean(forcast_actual)
mae = np.mean(np.abs(forcast_actual))
mpe = np.mean((forcast_actual) / actual_data)
rmse = np.mean((forcast_actual)**2)**.5

print("均值 :", me)
print("MAE（平均绝对误差）  :", mae)
print("MPE（平均百分比误差） :", mpe)
print("RMSE（均方根误差） :", rmse)
```

```
************************************************************
模型评估（交易所状态）   - 最低 __ 股票 _ 汇率
************************************************************
均值 : -16306.745815538612
MAE（平均绝对误差）  : 16306.745815538612
MPE（平均百分比误差） : -0.9961438799171045
RMSE（均方根误差） : 16306.745815538612
```

```python
print("************************************************************")
print("    模型评估（交易所状态）   - 收盘 __ 股票 _ 汇率    ")
print("************************************************************")

forcast_actual = df_SES_forecast["Close__Stock_Rate1d"] - df_Stock_Exchange_Status["Close__Stock_Rate"]
forcast_data = df_SES_forecast["Close__Stock_Rate1d"]
actual_data = df_Stock_Exchange_Status["Close__Stock_Rate"]

me = np.mean(forcast_actual)
mae = np.mean(np.abs(forcast_actual))
mpe = np.mean((forcast_actual) / actual_data)
rmse = np.mean((forcast_actual)**2)**.5

print("均值 :", me)
print("MAE（平均绝对误差） :", mae)
print("MPE（平均百分比误差） :", mpe)
print("RMSE（均方根误差） :", rmse)
```

```
************************************************************
模型评估（交易所状态）   - 收盘 __ 股票 _ 汇率
************************************************************
均值 : -16332.20885554582
MAE（平均绝对误差）  : 16332.20885554582
MPE（平均百分比误差） : -0.9925896373524122
RMSE（均方根误差） : 16332.20885554582
```

**注意：** VARMA 模型是“ARMA”模型在多元时间序列数据上的扩展。它包含两个主要组成部分，即向量自回归（VAR）和向量移动平均（VMA），类似于 ARMA 模型。向量自回归移动平均（VARMA）模型也可用于构建向量自回归（VAR）和向量移动平均（VMA）模型。通过 VARMA，我们可以通过简单地调整模型参数来构建 VAR 或 VMA 模型。

*   VAR 模型 => 将`q`参数设置为 0，VARMA 模型即充当 VAR。
*   VMA 模型 => 将`p`参数设置为 0，VARMA 模型即充当 VMA。

### 带有外生回归变量的向量自回归移动平均（VARMAX）

VARMAX 是 ARMA 和 VARMA 模型的进一步扩展，它引入了称为**外生**的变量，也称为协变量。外生变量是一个特殊变量，它在模型外部单独确定，然后传递给主模型。这里，“X”代表一个外生变量。主模型是我们用于分析的实际多元时间序列数据，称为**内生**数据，以区别于外生序列。这个 VARMAX 也可以用于在有外生变量且没有趋势和季节性成分的情况下，对 VARX 和 VMAX 进行建模。

VARMAX 模型有助于建立系统中内生变量之间的动态关系，这些变量可以是因变量，也可以是自变量和因变量。这有助于许多基于微观经济和金融的多元时间序列分析，因为所有这些应用都涉及向量时间序列数据中外生和内生成分之间的同期关系。

在该模型中，阶数可以通过选项集合自动确定，因为这些模型是根据 AR 或 MA 的阶数以及两者与外生变量来定义的，也可以如以下*图 8.30*所示，进行非自动的阶数选项选择。

![图 8.30：VARMAX 结构](img/Figure-8.30.jpg)

### 使用 Python 实现 VARMAX

让我们使用股票买卖数据集，并为 VARMAX 模型构建设置`p=1` `q=2`；考虑来自 VAR 模型实现代码中的`df_train`数据集。

```python
VARMAX_results = VARMAX(df_train, order=(1, 2))
VARMAX_model = VARMAX_results.fit(disp=False)
VARMAX_model.summary()
```

![图 8.31：VARMAX - 股票买卖 – 摘要 I](img/Figure-8.31.jpg)

![图 8.32：VARMAX - 股票买卖 – 摘要 II](img/Figure-8.32.jpg)

![图 8.33：VARMAX - 股票买卖 – 摘要 III](img/Figure-8.33.jpg)

#### 预测与绘图

```python
VARMAX_model_forecast = VARMAX_model.forecast(10)
VARMAX_model_forecast
```

![图 8.34：VARMAX - 股票买卖 – 预测](img/Figure-8.34.jpg)

```python
VARMAX_model_forecast.plot()
```

![图 8.35：VARMAX - 股票买卖 – 绘图](img/Figure-8.35.jpg)



### 季节性自回归积分移动平均模型（SARIMA）

SARIMA 是另一种用于单变量时间序列分析和预测的统计技术，是 ARIMA 的扩展；它适用于具有季节性的时间序列。顾名思义，它将 ARIMA 模型与季节性层面相结合。它由自回归（P）、差分（D）和移动平均（Q）分量以及季节性层面（s）组成。

参数集与 ARIMA 类似，为`AR(p)`、`I(d)`和`MA(q)`，此外，参数`m`或`s`代表季节性周期的长度。

当数据集表现出强烈的季节性模式时，SARIMA 模型相比 ARIMA 模型具有一些优势。该数据能够处理复杂的季节性，并且存在多种季节性模式，例如每周、每月、每季度和每年的模式。

另一方面，它在模型构建过程中需要更多参数，这是扩展模型计算速度的一个挑战性部分，不适合基础数据趋势和季节性变化，并且总是假设季节性模式水平随时间保持一致。

我们有`SARIMAX`模型，它是`SARIMA`模型的扩展，在构建模型时包含了外生变量。

### 使用 Python 实现 SARIMA

让我们以`Stock_Buy_SARIMAX`作为单变量时间序列数据，并假设数据集中的季节性模式水平随时间保持一致。

```python
#load SARIMA libraries
from statsmodels.tsa.statespace.sarimax import SARIMAX
from random import random

#load Stock_Buy_SARIMA data
df_Stock_Buy_SARIMA = pd.read_csv("Stock_Buy_SARIMAX.csv")

print("*********************")
print(" Stock Buy data      ")
print("*********************")
df_Stock_Buy_SARIMA.head()
```

```
*********************
 Stock Buy data      
*********************
```

![图 8.36：股票买入数据集](img/Figure-8.36.jpg)

```python
print("**********************************************")
print(" Visualization of Stock Buy plot (Actual)     ")
print("**********************************************")
df_Stock_Buy_SARIMA["Buy_stock_amount"].plot()
```

```
**********************************************
 Visualization of Stock Buy plot (Actual)     
**********************************************
```

![图 8.37：股票买入（实际）- 图表](img/Figure-8.37.jpg)

```python
#apply SARIMAX model on df_Stock_Buy_SARIMA
SARIMA_results=SARIMAX(df_Stock_Buy_SARIMAX['Buy_stock_amount'], order=(1, 1, 1), seasonal_order=(1, 1, 1, 2))
SARIMA_results_fit = SARIMA_results.fit(disp=False)
SARIMA_results_forecast=SARIMA_results_fit.forecast(10)
SARIMAX_results_forecast
```

```
199    4085.218820
200    4118.427420
201    4151.800550
202    4173.171884
Name: predicted_mean, dtype: float64
```

```python
print("***************************************************")
print(" Visualization of Stock Buy plot (Forecasting)     ")
print("***************************************************")
SARIMA_results_forecast.plot()
```

```
**************************************************
 Visualization of Stock Buy plot (Forecasting)
**************************************************
```

![图 8.38：股票买入（预测）- 图表（SARIMA）](img/Figure-8.38.jpg)

### 使用 Python 实现 SARIMAX

在本分析和模型构建中，我们将`Stock_Buy_SARIMA`数据集视为内生变量，将`Stock_Sell_SARIMAX`数据集视为外生变量。

```python
#load SARIMA libraries
from statsmodels.tsa.statespace.sarimax import SARIMAX
from random import random

#load Stock_Buy_SARIMAX data
df_Stock_Buy_SARIMA = pd.read_csv("Stock_Buy_SARIMA.csv")

#load Stock_Buy_SARIMAX data [exogenous variable]
df_Stock_Sell_SARIMAX = pd.read_csv("Stock_Sell_SARIMAX.csv")

#apply SARIMAX model on df_Stock_Buy_SARIMA and df_Stock_Sell_SARIMAX [exogenous ]
SARIMAX_results=SARIMAX(df_Stock_Buy_SARIMA['Buy_stock_amount'], exog=df_Stock_Sell_SARIMAX['Selling_stock_amount'], order=(1, 1, 1), seasonal_order=(0, 0, 0, 0))
SARIMAX_results_fit = SARIMAX_results.fit(disp=False)
SARIMAX_results_forecast=SARIMAX_results_fit.predict(len(df_Stock_Buy_SARIMA['Buy_stock_amount']), len(df_Stock_Buy_SARIMA['Buy_stock_amount']) + len(df_Stock_Sell_SARIMAX['Selling_stock_amount']) - 1, exog=df_Stock_Buy_SARIMA['Buy_stock_amount'].values)
SARIMAX_results_forecast
```

```
199    4501.191145
200    4540.925977
201    4580.115347
203    4655.400355
   …
393    8345.656679
Name: predicted_mean, Length: 199, dtype: float64
```

```python
print("****************************************************")
print(" Visualization of Stock Buy plot (Forecasting)      ")
print("****************************************************")
SARIMAX_results_forecast.plot()
```

```
****************************************************
 Visualization of Stock Buy plot (Forecasting)
****************************************************
```

![图 8.39：股票买入和卖出（预测）- 图表（SARIMAX）](img/Figure-8.39.jpg)

### 分数自回归积分移动平均模型（FARIMA）

分数自回归积分移动平均模型（`FARIMA`）是一种时间序列模型，是`ARIMA`的广义形式，它允许非整数差分参数值，并在时间序列数据中具有非高斯特征。该模型专门用于建模具有**“长记忆”**的时间序列预测，其中长记忆均值衰减将比指数衰减过程慢得多。它可以称为`FARIMA`或`ARFIMA`。

![图 8.40：带有集成选项的 FARIMA](img/Figure-8.40.jpg)

参数集与`ARIMA`类似，为`AR(p)`、`I(d)`和`MA(q)`，只需在构建模型时允许差分（d）取分数值。简单来说，它允许分数阶的积分`I(d)`，因为对短记忆过程进行分数积分可以得到长记忆过程。

AR 和 MA 的数学表示如下方程：

**Y[t]=C+ Σ β[i]Y[t-i]+ɛt (AR)**

**Y[t]=C+ Σ Θ[i] ɛ[t-i] (MA)**

FARIMA 的数学表示如下方程

![FARIMA 方程](img/308.jpg)

*   ![AR 模型分量](img/308a.jpg) 代表 AR 模型。
*   ![MA 模型分量](img/308b.jpg) 代表 MA 模型。
*   `d` 代表分数差分。
*   `X[t]` 代表生成的时间序列。

克服给定时间序列数据中的过度差异。它还提出了一种集成学习策略，通过建立平均、投票和堆叠，然后结合预测结果来提高模型的并发性和准确性。

**注意**：`SARIMA`用于单变量，是`ARIMA`的扩展；它适用于具有季节性的时间序列。其参数集与`ARIMA`类似，为`AR(p)`、`I(d)`和`MA(q)`，此外，参数`m`或`s`代表季节性周期的长度。

`SARIMAX`模型是`SARIMA`模型的扩展，在构建模型时包含了外生变量。

`FARIMA`是一种时间序列模型，是`ARIMA`的广义形式，它允许非整数差分参数值，并在时间序列数据中具有非高斯特征。该模型专门用于建模具有**长记忆**的时间序列预测。

### 结论

在本章中，我们详细讨论了使用单变量和多变量时间序列数据的各种扩展版本的时间序列分析和预测模型，包括`VAR`、`VMA`、`VARMA`及其优点、局限性以及使用 Python 代码的实现。




讨论了 SARIMA 统计技术及其在单变量时间序列分析和预测中的应用，详细研究了其组成部分，如自回归、差分和移动平均，以及季节性水平和季节周期长度的概念，并介绍了其 Python 代码实现。

我们探讨了外生回归变量以及`VARMAX`和`SARIMAX`模型，其中`VARMAX`也可用于建模带有外生变量且无趋势和季节性成分的`VARX`和`VMAX`，并介绍了其 Python 代码实现。

我们理解了`FARIMA`作为一种时间序列模型，如何通过允许非整数差分参数值和时间序列数据中的非高斯特征，从`ARIMA`推广而来，用于处理长记忆性，以及该模型在缓慢衰减过程中的工作原理。

本章将提供对`VAR`、`VMA`、`VARMA`、`VARMAX`、`SARIMA`、`SARIMAX`和`FARIMA`时间序列模型的扎实理解，包括它们的局限性、优点以及使用数据集实现它们的各种方法。

在下一章中，我们将讨论用于时间序列预测的深度学习，以及深度学习在时间序列分析与预测（TSA&F）中的前景。理解用于时间序列预测的激活函数和深度学习技术（`ANNs`、`CNNs`、`RNNs`和`LSTMs`），以及多层感知机、`CNN`、长短期记忆网络（`LSTMs`）和混合模型。

### 要点回顾

在本章中，记住以下几点很重要，它们将在本书中随时用到：

*   `VAR`模型处理多变量时间序列数据和双向模型，因变量受其自身过去值或另一个变量的影响。

    *   还有其他版本，包括阈值 VAR 和向量误差修正模型。

    *   `VAR`模型不负责处理数据中的非线性和基础结构变化。

*   `VARMA`模型是**ARMA**模型的扩展，但该模型专门用于多变量时间序列数据及其预测。

*   `VARMA`包含两个主要组成部分：向量自回归（`VAR`）和向量移动平均（`VMA`），类似于`ARMA`模型。

*   `VARMA`模型也可用于构建向量自回归（`VAR`）或向量移动平均（`VMA`）模型。

*   `VAR`模型通常是`AR`模型的广义模型。

*   `VMA`模型通常是`MA`模型的广义模型。

*   从`VARMA`模型构建`VAR`和`VMA`。

    *   `VAR`模型 -> 将“q”参数设置为 0，`VARMA`模型即作为`VAR`运行

    *   `VMA`模型 -> 将“p”参数设置为 0，`VARMA`模型即作为`VMA`运行

*   `VARMAX`是`ARMA`和`VARMA`模型的进一步扩展，包含称为外生变量的变量，也称为协变量。这里的“X”代表外生变量。

*   `VARMAX`也可用于建模带有外生变量且无趋势和季节性成分的`VARX`和`VMAX`。

*   当数据集表现出强烈的季节性模式时，`SARIMA`模型比`ARIMA`模型具有一些优势。该数据能够处理复杂的季节性，以及多种季节性模式，如每周、每月、每季度和每年的模式。

*   `SARIMAX`方法能够构建带有外生变量的其他模型，如`ARX`、`MAX`、`ARMAX`和`ARIMAX`。

*   `FARIMA`是`ARIMA`的一种广义形式，允许非整数差分参数值和时间序列数据中的非高斯特征，用于处理长记忆性。它也可以称为`ARFIMA`。

*   简单来说，它允许分数阶的积分`I(d)`，因为对短记忆过程进行分数积分可以得到长记忆过程。

# 第 9 章

## 用于时间序列分析和预测的深度学习

### 引言

在上一章中，我们详细讨论了向量自回归（`VAR`）方法及其子类型，随后研究了其实现。我们探索了使用单变量和多变量时间序列数据的各种扩展版本的时间序列分析和预测模型，包括`VAR`、`VMA`和`VARMA`及其优点、局限性和实现。此外，我们还实验了`VARMAX`、`SARIMAX`和`FARIMA`模型。

本章将帮助我们探索深度学习在时间序列预测方面的优势。本章将涵盖激活函数的基本概念，以及用于时间序列预测的深度学习模型——`ANNs`、`CNNs`、`RNNs`和`LSTMs`的详细研究，以及上述模型的用例和示例代码片段。

### 结构

在本章中，我们将讨论以下主题：

*   时间序列分析中的深度学习

*   激活函数

*   探索用于时间序列预测的各种深度学习模型

    *   `ANN`

    *   `CNN`

    *   `RNN`

    *   `LSTM`

### 时间序列分析中的深度学习

在我们探讨为什么要在时间序列分析与预测（TSA&F）中使用深度学习之前，让我们先理解什么是深度学习以及为什么需要它，以便我们能对此有所了解，并专注于时间序列中的深度学习。

**深度学习简介**

深度学习是人工智能的一个子集，也是机器学习的一部分，它处理结构化和非结构化数据格式，如图像、视频、文本等。它可以从给定数据中识别复杂的模式，原始数据可以是文本、图像、音频、视频和其他复杂数据，以非常准确地产生见解和预测，并提升性能。

深度学习与神经网络紧密合作。其结构复制了人类大脑的工作和思考方式。最近的技术发展和云服务提供了强大的网络、高速度和计算能力，以帮助数据分析和机器学习算法呈指数级执行。关于深度学习模型构建，它促进了大量的图像分类、语音识别和翻译。

![](img/Figure-9.1.jpg)

**图 9.1：** AI 家族

总体而言，深度学习在处理复杂的维度模型方法时非常有效，因为在处理机器学习模型时，特征选择的复杂性是一个挑战，而在性能方面，深度学习比机器学习好得多。

![](img/Figure-9.2.jpg)

**图 9.2：** 性能图：机器学习 vs. 深度学习

当数据量呈指数级增长、数据高度复杂且数据性质为非线性时，深度学习进入了时间序列分析的领域。由于机器学习技术在模型性能和准确性方面变得低效，因此深度学习对于 TSA&F 是必要的，而深度学习在以下原因下表现得更好。

*   首先，分析和预测对数据平稳性没有主要要求。

*   不需要评估给定数据集的缺失数据和数据季节性，深度学习算法能够处理缺失数据、处理季节性并进行预测。

*   不需要像`AR`、`MA`、`ARIMA`和`VARMA`时间序列模型那样寻找`p`的阶数。

*   它能够自动学习复杂的映射关系，并支持从简单 I/O 到多 I/O 的模型实现。

*   它可以从数据集中自动学习特征，不需要特征工程阶段。

*   它能够在处理多变量时处理特征之间的非线性关系。

*   它能够在使用循环神经网络（`RNNs`）和长短期记忆（`LSTM`）算法进行时间序列分析和预测时处理序列数据。

### 神经网络




在人工智能概念中，神经网络是关键组件，它帮助使用数据构建模型，并以受人脑启发的方式指导决策。该网络由节点（或神经元）以分层结构相互连接而成，这种结构通常类似于人脑。

#### 激活函数

激活函数在神经网络中起着至关重要的作用，主要在于它通过内部复杂的计算（基于加权和，并为不同原因添加偏置）来帮助模型决定一个神经元是否应该被激活。该激活函数的输出可能是一个较小或较大的值。如果输入超出了限制，它就不会触发；否则，它就能正常工作。

我们首先应该理解激活函数的目的。它向神经网络的输出中引入非线性，以帮助学习数据集中高度复杂的模式，这在机器学习模型以及支持半结构化和非结构化数据集中是不可行的。

##### 它是如何工作的？

我们知道，在任何编程语言中，任何函数都用于接收值并在我们调用函数时执行一系列操作。类似地，激活函数接收网络中前一个单元的输出信号，并将其转换为某种形式，以便作为输入馈送到网络中的下一个单元。

它负责定义来自一个单元的输入加权和如何被接收，以及如何将其转换为输出。

我们知道在网络层中有输入层、隐藏层和输出层。所有这些层都是紧密耦合的，所有隐藏层通常使用相同的激活函数，而输出层通常使用与前面层不同的激活函数。这种方法取决于构建模型所需的预测目标。

所有这些函数都是典型的数学方程，它们控制神经网络的输出，并充当开关来激活或停用神经元以获得所需的输出。在神经网络中，输入的加权和通过激活函数传递，如下方程所示：

`Y = AF (∑ (WTs*I/P + B))`

其中，

*   `AF` -> 激活函数
*   `WTs` -> 权重
*   `I/P` -> 输入
*   `B` -> 偏置

![图 9.3：简单的激活函数](img/Figure-9.3.jpg)

在我们接下来的章节中具体处理隐藏层之前，让我们先关注主要的激活函数，以便我们更清晰地理解：

##### 线性激活函数

这个激活函数是一个基本且简单的直线函数，与加权神经元的输入总和成正比，由以下方程表示。

`F(x) = Kx`

其中 `K` 是一个常数值。

它为神经元提供了一系列激活值，并将一组神经元连接在一起。下降将基于激活值在恒定的梯度上进行。如果存在任何预测误差，通过反向传播完成的变化是恒定的，并且不依赖于输入变化来消除梯度。

线性激活函数由 *图 9.4* 表示：

![图 9.4：线性激活函数](img/Figure-9.4.jpg)

##### Sigmoid 函数（逻辑激活函数）

Sigmoid 函数是“深度学习工程”中的一个特殊函数，这归功于它的特性。它是非线性的，范围在 0 到 1 之间，并且不是以零为中心的。由于其饱和梯度的特性，它会杀死梯度。因此，在梯度下降过程中没有变化，并且在反向传播过程中会简化。在这种情况下，神经网络拒绝进一步学习，性能会急剧下降。

在特定条件下，大的负数变为“0”，大的正数变为“1”。它适用于逻辑回归模型，其中我们需要预测二进制形式的输出，即 0 或 1。

数学上由以下方程表示：

`Sigmoid(z) = 1/1 + e^(-z)`

Sigmoid 函数由 *图 9.5* 表示。

![图 9.5：Sigmoid 函数](img/Figure-9.5.jpg)

##### Softmax 激活函数（逻辑激活函数）

这是另一种通用格式的激活函数，用于多类别分类。输出（`e^(zj)`）以向量表示法给出，包含每个可能结果的概率，如下所示：

![Softmax 方程](img/318.jpg)

*   对于 `i=1,2,3,…….. K`
*   `z = (z[1],z[2],………z[k])`

其中，

*   `^σ` -> Softmax 激活函数
*   `z` -> 输入向量
*   `e^(zi)` -> 输入向量的标准指数函数
*   `K` -> 多类别分类器中的类别数
*   `e^(zj)` -> 输出向量的标准指数函数

此函数应针对下溢（`~0`）和上溢（`~较大值`）进行稳定，并由 *图 9.6* 表示。

![图 9.6：Softmax 函数](img/Figure-9.6.jpg)

从特性上看，Sigmoid 和 Softmax 是相似的，但它们之间仍然存在差异：`Sigmoid` 激活函数专门用于神经网络输出需要是连续值的情况，而另一个（`Softmax`）则用于分类值。

##### Tanh 函数

这个函数也类似于逻辑 `Sigmoid` 激活函数，tanh 函数的范围是从 -1 到 1。它本质上是非线性的，范围在 -1 到 1 之间，并且以零为中心，因此你可以将输出值强烈地映射为负值、中性值和正值。神经网络的隐藏层，由于其值位于 -1 和 0 之间或非常接近，有助于集中数据并使下一层的学习比其他函数更容易。由于这个特性，这种非线性总是被使用。

![Tanh 方程](img/319.jpg)

其中，

*   `^σ` -> Softmax 激活函数
*   `z` -> 输入向量

Tanh 函数由 *图 9.7* 表示：

![图 9.7：Tanh 函数](img/Figure-9.7.jpg)

##### 修正线性单元（ReLU）函数

这是一个非常简单的函数，它有助于解决在 Sigmoid 激活函数中观察到的一些优化问题。这是最常用的，用于隐藏层，并且不太容易出现梯度消失问题。

它由以下方程定义：

`Relu(x)= Max(0,x)`

其中，对于负值函数为零，然后对于正值线性增长，它由 *图 9.8* 表示。

![图 9.8：Relu 函数](img/Figure-9.8.jpg)

ReLU 中还有两个额外的激活函数，它们定义如下：

*   Leaky ReLU
*   指数线性单元（ELU）

**Leaky ReLU：** 这个版本的 ReLU 具有 ReLU 的所有属性，并且得到了很大改进，它永远不会出现死亡 ReLU 问题。

**ELU（指数线性单元）：** ELU 也是 ReLU 的一个改进变体，其中没有死亡 ReLU 的情况，并且输出更接近零均值。

#### 人工神经网络（ANN）

ANN 算法总是处理结构化数据，其功能类似于人脑。它对大量数据执行复杂的计算，属于机器学习和深度学习模型。它源于人脑系统的概念，以及它在生物神经网络格式中如何工作，尽管它们并不等同，但可能存在优缺点。

它由多个相互连接且组织良好的节点组成，这些节点被组织成不同的层。所有信息流经这些节点，并在训练过程中加强连接，以从输入数据中学习模式、预测和分类。

![图 9.9：ANN 的简单架构](img/Figure-9.9.jpg)

ANN 的架构如 *图 9.9* 所示。ANN 由三层组成。这些层如下：

*   输入层
*   隐藏层
*   输出层




**输入层**：网络的输入，可以是不同格式的数据，这些数据被馈送到隐藏层。

**隐藏层**：这是中间层，根据配置可以是一层或多层。它执行各种计算，从输入数据中提取隐藏的特征和模式。

**输出层**：隐藏层的输出在经过一系列变换后被馈送到输出层，最终将结果作为输出传递到该层。

整个流程的性能以传递函数的形式表示，即输入的加权和，并包含一个偏置，由以下公式表示：

![](img/321.jpg)

**前向传播**：这是一个非常基础的人工神经网络，数据以单一方向、仅向前传播，依次通过输入层、隐藏层，最后从输出层退出。这种传播方式称为前向传播，通常在这种神经网络中没有反向传播。

**反向传播**：如果神经网络的输出被识别出存在错误，则会应用反向传播，根据前向传播获得的错误率调整网络中连接的权重。这种来回馈送的过程将持续进行，直到神经网络以最小的错误率获得正确的输出。

### 长短期记忆网络（LSTM）

通常，LSTM 在记忆中存储信息，这与计算机内存非常相似，它具有写入、读取和删除信息的能力。

LSTM 被用作构建循环神经网络（RNN）的基本模块，因为它拥有自己的记忆能力，而不是像 RNN 那样。它在反向传播过程中调整权重，这有助于 RNN 将新信息纳入网络。我们可以说这种方法扩展了 RNN，并扩展了记忆。最终，这个附加功能使 RNN 能够在训练过程中长时间记住输入。

**注意：** 深度学习相对于机器学习技术有其优势，它可以处理缺失数据、自动发现特征并进行学习，因此不需要特定的探索性数据分析（EDA）和特征工程过程。它还能够处理复杂和大规模的数据。此外，它可以处理结构化、半结构化和非结构化数据，以及序列数据。人工神经网络算法是一个非常基础的深度学习模型，适用于结构化数据，其功能类似于人脑。

让我们使用人工神经网络（ANN）和 LSTM 模型进行柴油价格预测。数据集如下图所示：

![](img/Figure-9.10.jpg)

**图 9.10：** 柴油价格 .csv 文件

```python
### fundamental libraries
import pandas as pd
import numpy as np
import tensorflow as tf
import matplotlib.pyplot as plt

### Keras libraries
from keras.models import Sequential
from keras.layers import Dense
from keras.callbacks import EarlyStopping
from keras.optimizers import Adam
from keras.layers import LSTM
from tensorflow.keras.callbacks import EarlyStopping

### scikit learn libraries
from sklearn.preprocessing import MinMaxScaler
from sklearn.metrics import r2_score

%matplotlib inline

print("##################################")
print("Importing all required libraries")
print("##################################")
```

**输出**

```
##################################
Importing all required libraries
##################################
```

```python
print("#####################################")
print("loading data from drive successfully")
print("####################################")

df_diesel_price = pd.read_csv('/content/drive/MyDrive/diesel_price.csv')
```

**输出**

```
#########################################
loading data from the drive successfully
#########################################
```

```python
df_diesel_price.head()
```

![](img/Figure-9.11.jpg)

**图 9.11：** 柴油价格数据集

```python
print("##################################")
print("Line Plot the Diesel price")
print("##################################")

plt.figure(figsize=(8,5))
plt.plot(df_diesel_price["Diesel_price"])
plt.xlabel('Observation')
plt.ylabel('Diesel price')
plt.title('Day vs Diesel Price')
```

```
##################################
Line Plot the Diesel price
##################################
```

![](img/Figure-9.12.jpg)

**图 9.12：** 柴油价格折线图

```python
print("###########################")
print("Box Plot the Diesel price")
print("###########################")

plt.figure(figsize=(8,5))
plt.boxplot(df_diesel_price["Diesel_price"])
plt.xlabel('Observation')
plt.ylabel('diesel_price')
plt.title('Day vs Diesel Price')
```

![](img/Figure-9.13.jpg)

**图 9.13：** 柴油价格箱线图

```python
print("##################################")
print("        Diesel Dataset Split      ")
print("##################################")

train_ds = df_diesel_price["Diesel_price"].iloc[0:49].values
test_ds = df_diesel_price["Diesel_price"].iloc[49:99].values
```

```
##################################
        Diesel Dataset Split      
##################################
```

```python
print("##################################")
print("        Diesel train dataset      ")
print("##################################")

train_ds
```

**输出**

```
##################################
Diesel train dataset
##################################
array([3.65, 3.95, 3.86, 4.06, 3.83, 4.38, 4.48, 4.52, 4.79, 4.52, 4.05,
       4.73, 4.42, 4.02, 4.06, 4.68, 3.88, 4.59, 4.23, 4.35, 4.43, 4.71,
       4.65, 4.38, 4.29, 4.69, 4.23, 4.05, 3.86, 4.18, 4.54, 4.6, 4.19,
       4.28, 3.91, 4.19, 4.2, 4.79, 4.3, 4.71, 3.85, 4.3, 4.18, 4.51,
       3.81, 4.03, 4.51, 4.2, 4.47])
```

```python
print("##################################")
print("        Diesel test dataset       ")
print("##################################")

test_ds
```

**输出**

```
##################################
Diesel test dataset
##################################
array([4.14, 4.39, 3.96, 4.47, 4.61, 4.41, 4.76, 3.86, 4.43, 4.07, 4.6,
       4.32, 4.47, 4.2, 4.24, 4.21, 4.37, 4.4, 4.33, 4.73, 3.87, 4.69,
       4.06, 3.91, 4.67, 4.78, 4.37, 4.61, 4.05, 4.49, 4.26, 4.38, 4.25,
       4.05, 4.21, 3.9, 4.04, 4.05, 4.58, 4.56, 4.25, 4.04, 4.03, 4.39,
       4.47, 4.18, 4.35, 4.02, 4.76, 4.51])
```

```python
print("########################################################################")
print("        For Model build X_train,Y_train,X_test and Y_test               ")
print("########################################################################")

X_train = train_ds[:-1]
y_train = train_ds[1:]
X_test = test_ds[:-1]
y_test = test_ds[1:]
```

```
########################################################################
        For Model build X_train,Y_train,X_test and Y_test               
########################################################################
```

```python
print("X_train")
X_train
```

**输出**

```
X_train
array([3.65, 3.95, 3.86, 4.06, 3.83, 4.38, 4.48, 4.52, 4.79, 4.52, 4.05,
       4.73, 4.42, 4.02, 4.06, 4.68, 3.88, 4.59, 4.23, 4.35, 4.43, 4.71,
       4.65, 4.38, 4.29, 4.69, 4.23, 4.05, 3.86, 4.18, 4.54, 4.6, 4.19,
       4.28, 3.91, 4.19, 4.2, 4.79, 4.3, 4.71, 3.85, 4.3, 4.18, 4.51,
       3.81, 4.03, 4.51, 4.2 ])
```

```python
print("Y_train")
Y_train
```

**输出**

```
Y_train
array([3.95, 3.86, 4.06, 3.83, 4.38, 4.48, 4.52, 4.79, 4.52, 4.05, 4.73,
       4.42, 4.02, 4.06, 4.68, 3.88, 4.59, 4.23, 4.35, 4.43, 4.71, 4.65,
       4.38, 4.29, 4.69, 4.23, 4.05, 3.86, 4.18, 4.54, 4.6, 4.19, 4.28,
       3.91, 4.19, 4.2, 4.79, 4.3, 4.71, 3.85, 4.3, 4.18, 4.51, 3.81,
       4.03, 4.51, 4.2, 4.47])
```

```python
print("X_test")
X_test
```

**输出**

```
X_test
array([4.14, 4.39, 3.96, 4.47, 4.61, 4.41, 4.76, 3.86, 4.43, 4.07, 4.6,
       4.32, 4.47, 4.2, 4.24, 4.21, 4.37, 4.4, 4.33, 4.73, 3.87, 4.69,
```




`4.06, 3.91, 4.67, 4.78, 4.37, 4.61, 4.05, 4.49, 4.26, 4.38, 4.25,`
`4.05, 4.21, 3.9, 4.04, 4.05, 4.58, 4.56, 4.25, 4.04, 4.03, 4.39,`
`4.47, 4.18, 4.35, 4.02, 4.76])`

`print("Y_test")`
`Y_test`
`array([4.39, 3.96, 4.47, 4.61, 4.41, 4.76, 3.86, 4.43, 4.07, 4.6, 4.32,`
`4.47, 4.2, 4.24, 4.21, 4.37, 4.4, 4.33, 4.73, 3.87, 4.69, 4.06,`
`3.91, 4.67, 4.78, 4.37, 4.61, 4.05, 4.49, 4.26, 4.38, 4.25, 4.05,`
`4.21, 3.9, 4.04, 4.05, 4.58, 4.56, 4.25, 4.04, 4.03, 4.39, 4.47,`
`4.18, 4.35, 4.02, 4.76, 4.51])`

`print("##########################################################")`
`print("        使用各种参数构建模型              ")`
`print("##########################################################")`

`annmodel = Sequential()`
`annmodel.add(Dense(12, input_dim=1, activation='relu'))`
`annmodel.add(Dense(1))`
`annmodel.compile(loss='mean_squared_error', optimizer='adam')`
`early_stop = EarlyStopping(monitor='loss', patience=2, verbose=1)`
`history = annmodel.fit(X_train, y_train, epochs=200, batch_size=1, verbose=1, callbacks=[early_stop], shuffle=False)`

```
##########################################################
使用各种参数构建模型
##########################################################

Epoch 1/200
48/48 [==============================] - 1s 2ms/step - loss: 31.2311
Epoch 2/200
48/48 [==============================] - 0s 2ms/step - loss: 17.1333
Epoch 3/200
48/48 [==============================] - 0s 1ms/step - loss: 8.4328
Epoch 4/200
48/48 [==============================] - 0s 2ms/step - loss: 3.5479
Epoch 5/200
48/48 [==============================] - 0s 1ms/step - loss: 1.2557
Epoch 6/200
48/48 [==============================] - 0s 2ms/step - loss: 0.4139
Epoch 7/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1802
Epoch 8/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1311
Epoch 9/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1229
Epoch 10/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1217
Epoch 11/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1216
Epoch 12/200
48/48 [==============================] - 0s 2ms/step - loss: 0.1215
Epoch 13/200
48/48 [==============================] - 0s 2ms/step - loss: 0.1215
Epoch 14/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1214
Epoch 15/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1214
Epoch 16/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1214
Epoch 17/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1213
Epoch 18/200
48/48 [==============================] - 0s 2ms/step - loss: 0.1213
Epoch 19/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1212
Epoch 20/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1212
Epoch 21/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1211
Epoch 22/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1211
Epoch 23/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1210
Epoch 24/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1210
Epoch 25/200
48/48 [==============================] - 0s 1ms/step - loss: 0.1209
.
.
.
.
.
.
.
.
.
.
.
.
.
.
Epoch 198/200
48/48 [==============================] - 0s 1ms/step - loss: 0.0977
Epoch 199/200
48/48 [==============================] - 0s 2ms/step - loss: 0.0976
Epoch 200/200
48/48 [==============================] - 0s 2ms/step - loss: 0.0975
```

`print("##############################################")`
`print("         模型预测过程             ")`
`print("##############################################")`

`y_pred_test_nn = annmodel.predict(X_test)`
`y_train_pred_nn = annmodel.predict(X_train)`

`print("R Square score (Train set):\t{:0.2f}".format(r2_score(y_train, y_train_pred_nn)))`
`print("R Square (Test set):\t{:0.2f}".format(r2_score(y_test, y_pred_test_nn)))`

`print("#############################################")`

```
#############################################
         模型预测过程             
#############################################

2/2 [==============================] - 0s 5ms/step
2/2 [==============================] - 0s 6ms/step
R Square score (Train set): -0.17
R Square (Test set): -0.43
#############################################
```

`print("#################################################")`
`print("         LSTM - 数据集准备            ")`
`print("################################################")`

`X_train_lmse = X_train.reshape(X_train.shape[0], 1, 1)`
`X_test_lmse = X_test.reshape(X_test.shape[0], 1, 1)`

`print("###################################################")`
`print('Train shape for LSTM: ', X_train_lmse.shape)`
`print('Test shape: for LSTM', X_test_lmse.shape)`
`print("###################################################")`

```
#################################################
         LSTM - 数据集准备            
################################################

###################################################
Train shape for LSTM:  (48, 1, 1)
Test shape: for LSTM (49, 1, 1)
###################################################
```

`print("##########################################################")`
`print("        使用各种参数构建模型 (LSTM)       ")`
`print("##########################################################")`

`lstm_model = Sequential()`
`lstm_model.add(LSTM(7, input_shape=(1, X_train_lmse.shape[1]), activation='relu', kernel_initializer='lecun_uniform', return_sequences=False))`
`lstm_model.add(Dense(1))`
`lstm_model.compile(loss='mean_squared_error', optimizer='adam')`
`early_stop = EarlyStopping(monitor='loss', patience=2, verbose=1)`
`history_lstm_model = lstm_model.fit(X_train_lmse, y_train, epochs=200, batch_size=1, verbose=1, shuffle=False, callbacks=[early_stop])`

```
##########################################################
        使用各种参数构建模型 (LSTM)       
##########################################################

Epoch 1/200
48/48 [==============================] - 1s 2ms/step - loss: 42.7310
Epoch 2/200
48/48 [==============================] - 0s 2ms/step - loss: 37.0054
Epoch 3/200
48/48 [==============================] - 0s 2ms/step - loss: 32.5832
Epoch 4/200
48/48 [==============================] - 0s 2ms/step - loss: 29.0786
Epoch 5/200
48/48 [==============================] - 0s 2ms/step - loss: 26.2598
Epoch 6/200
48/48 [==============================] - 0s 2ms/step - loss: 23.9736
Epoch 7/200
48/48 [==============================] - 0s 2ms/step - loss: 22.1074
Epoch 8/200
48/48 [==============================] - 0s 2ms/step - loss: 20.5729
Epoch 9/200
48/48 [==============================] - 0s 2ms/step - loss: 19.2985
Epoch 10/200
48/48 [==============================] - 0s 2ms/step - loss: 18.2255
Epoch 11/200
48/48 [==============================] - 0s 2ms/step - loss: 17.3053
Epoch 12/200
48/48 [==============================] - 0s 2ms/step - loss: 16.4963
Epoch 13/200
48/48 [==============================] - 0s 2ms/step - loss: 15.7568
Epoch 14/200
48/48 [==============================] - 0s 2ms/step - loss: 15.0284
Epoch 15/200
48/48 [==============================] - 0s 2ms/step - loss: 14.1705
Epoch 16/200
48/48 [==============================] - 0s 2ms/step - loss: 12.7024
Epoch 17/200
48/48 [==============================] - 0s 2ms/step - loss: 9.5004
Epoch 18/200
48/48 [==============================] - 0s 2ms/step - loss: 4.8610
Epoch 19/200
48/48 [==============================] - 0s 2ms/step - loss: 1.6010
Epoch 20/200
```





`48/48 [==============================] - 0s 2ms/step - loss: 0.4225`

`.`

`.`

`.`

`.`

`.`

`.`

`.`

`.`

`.`

`Epoch 190/200`

`48/48 [==============================] - 0s 3ms/step - loss: 0.0964`

`Epoch 191/200`

`48/48 [==============================] - 0s 2ms/step - loss: 0.0961`

`Epoch 192/200`

`48/48 [==============================] - 0s 2ms/step - loss: 0.0958`

`Epoch 193/200`

`48/48 [==============================] - 0s 2ms/step - loss: 0.0955`

`Epoch 194/200`

`48/48 [==============================] - 0s 2ms/step - loss: 0.0952`

`Epoch 195/200`

`48/48 [==============================] - 0s 2ms/step - loss: 0.0949`

`Epoch 196/200`

`48/48 [==============================] - 0s 2ms/step - loss: 0.0946`

`Epoch 197/200`

`48/48 [==============================] - 0s 2ms/step - loss: 0.0943`

`Epoch 198/200`

`48/48 [==============================] - 0s 2ms/step - loss: 0.0940`

`Epoch 199/200`

`48/48 [==============================] - 0s 2ms/step - loss: 0.0938`

`Epoch 200/200`

`48/48 [==============================] - 0s 2ms/step - loss: 0.0935`

```python
print("#############################")
print("        The R2 score         ")
print("#############################")
y_pred_test_lstm = lstm_model.predict(X_test_lmse)
y_train_pred_lstm = lstm_model.predict(X_train_lmse)
print("The R2 score on the Train set is:\t{:0.3f}".format(r2_score(y_train, y_train_pred_lstm)))
print("The R2 score on the Test set is:\t{:0.3f}".format(r2_score(y_test, y_pred_test_lstm)))
```

**输出**

```
#############################
        The R2 score         
#############################
2/2 [==============================] - 0s 7ms/step
2/2 [==============================] - 0s 5ms/step
The R2 score on the Train set is: -0.128
The R2 score on the Test set is: -0.369
```

```python
anntest_mse = annmodel.evaluate(X_test, y_test, batch_size=1)
lstm_test_mse = lstm_model.evaluate(X_test_lmse, y_test, batch_size=1)
print("############################################################")
print("        Model Evaluation process (ANN and LSTM)             ")
print("###########################################################")
print('ANN: %f'%anntest_mse)
print('LSTM: %f'%lstm_test_mse)
print("###########################################################")
```

**输出**

```
49/49 [==============================] - 0s 1ms/step - loss: 0.0942
49/49 [==============================] - 0s 1ms/step - loss: 0.0900
############################################################
        Model Evaluation process (ANN and LSTM)             
###########################################################
ANN: 0.094176
LSTM: 0.090001
###########################################################
```

```python
print("############################################################")
print("        Model Prediction process (ANN and LSTM)             ")
print("###########################################################")
ann_y_pred_test = annmodel.predict(X_test)
lstm_y_pred_test = lstm_model.predict(X_test_lmse)
print("###########################################################")
```

**输出**

```
############################################################
        Model Prediction process (ANN and LSTM)             
###########################################################
2/2 [==============================] - 0s 6ms/step
2/2 [==============================] - 0s 5ms/step
###########################################################
```

```python
print("###################################################################")
print("        Line plot for ANN's Prediction for Diesel price             ")
print("###################################################################")
plt.figure(figsize=(8, 5))
plt.plot(y_test, label='True')
plt.plot(y_pred_test_nn, label='ANN')
plt.title("ANN's Prediction for Diesel price")
plt.xlabel('Observation')
plt.ylabel('Diesel price')
plt.legend()
plt.show();
```

**输出**

```
###################################################################
        Line plot for ANN's Prediction for Diesel price             
###################################################################
```

![](img/Figure-9.14.jpg)

**图 9.14：** ANN 对柴油价格预测的折线图

```python
print("#####################################################################")
print("        Line plot for LSTM's Prediction for Diesel price             ")
print("#####################################################################")
plt.figure(figsize=(8, 5))
plt.plot(y_test, label='True')
plt.plot(lstm_y_pred_test, label='LSTM')
plt.title("LSTM's Prediction for Diesel price ")
plt.xlabel('Observation')
plt.ylabel('Diesel price')
plt.legend()
plt.show();
```

**输出**

```
#####################################################################
        Line plot for LSTM's Prediction for Diesel price             
#####################################################################
```

![](img/Figure-9.15.jpg)

**图 9.15：** LSTM 对柴油价格预测的折线图

## 卷积神经网络 (CNN)

CNN 模型架构专为使用图像、音频和视频的半结构化和非结构化数据处理与预测应用而设计。时间序列分析和预测通常取决于数据集的质量。我们已经在 *第 3 章，时间序列分析及其组成部分* 中讨论了时间序列数据的重要性和组成部分。

在计算机科学中，图像是一个巨大的像素值矩阵，其大小取决于图像的尺寸和其中的颜色。每个像素值取决于像素的强度和图像的颜色组成。像素值范围可以从 0 到 255，这是对图像（或）帧的普遍理解。此外，它还取决于通道数，可以是一个或三个。假设灰度图像只有一个通道，而彩色图像有三个通道，包括红色、蓝色和绿色。CNN 模型可以将每张图像识别为一个像素值矩阵，其维度由通道数以及图像的宽度和长度决定。

关于 CNN 的输入，对于计算机视觉 - 图像矩阵作为输入；对于时间序列分析预测 - 一维数组作为输入。

让我们了解 CNN 的组成部分，并将其用于时间序列分析和预测：

*   卷积层

*   池化层

*   全连接层

**卷积层：** 该层通过将输入矩阵与特征矩阵相乘来提取输入图像的重要特征，然后滤波器矩阵在输入矩阵上滑动，提取图像的较小子部分。根据滤波器矩阵的类型，有助于我们从早期阶段的输出中提取不同类型的特征。*图 9.16* 展示了对一个 6×6 图像的滤波操作。

![](img/Figure-9.16.jpg)

**图 9.16：** CNN - 卷积层

**阶段 -1**：从输入图像中提取特征并保持像素关系。

**阶段 2**：通过以小方块的形式在输入数据上滑动来学习特征。

**填充：** 在我们进行这个缩小过程时，图像角落可能会丢失数据，因此我们必须通过添加额外的“零”边框来填充它们。这个过程在 CNN 模型中被称为“填充”。我们可以将这种零填充视为超参数调整。这有助于适当地控制输出图像的大小。我们有一个简单的公式来计算图像的输出大小。

**图像的输出大小**

![](img/339.jpg)

*   `N` -> 图像的大小

*   `F` -> 滤波器的大小

*   `P` -> 填充量

*   `S` -> 步幅

步幅是 CNN 滤波器的一个参数，它决定了在图像或视频上的移动方式。如果步幅设置为 1，那么滤波器将一次移动一个像素或单位，如 *图 9.16* 所示：

**池化层**





### 池化技术

池化技术帮助我们在图像尺寸较大时进一步缩减结果矩阵，使用不同的池化技术，如下所示：

*   求和池化
*   平均池化
*   最大池化

池化后，图像尺寸显著压缩。

##### 求和池化

这种池化方法是将特征图中的所有元素求和，是一种直接的方法。

![](img/Figure-9.17.jpg)

**图 9.17：** CNN - 池化层（求和池化）

##### 最大池化

该技术的基本思想是从图像中找到最大像素值，并对输入图像和隐藏层输出矩阵进行下采样。我们通过降低图像的维度来实现这一点。这里，池化技术简单地丢弃最小值并选取最大值。

![](img/Figure-9.18.jpg)

**图 9.18：** CNN - 池化层（最大池化）

##### 平均池化

平均池化是直接计算平均像素值，并保留一个块中所有元素的信息。该技术考虑了像素中的所有信息。

![](img/Figure-9.19.jpg)

**图 9.19：** CNN - 池化层（平均池化）

#### 全连接层

池化过程之后，池化矩阵被展平，然后将结果矩阵输入到全连接层，该层通过其神经网络来识别图像。通过全连接层，我们可以将所有这些特征组合起来创建一个模型。

#### 添加激活函数

最后，我们需要根据问题陈述添加一个激活函数，例如 `SIGMOID` 或 `SOFTMAX`，以对最终输出进行分类。

*图 9.20* 展示了 CNN 架构。

![](img/Figure-9.20.jpg)

**图 9.20：** CNN 架构

#### 使用 ANN 和 LSTM 进行柴油价格预测

让我们使用 ANN 和 LSTM 模型进行柴油价格预测。数据集如下图所示：

![](img/Figure-9.21.jpg)

**图 9.21：** 柴油价格 .csv 文件

```python
#fundamental libraries
import tensorflow as tf
import matplotlib.pyplot as plt
import matplotlib.pyplot as plt
%matplotlib inline
import warnings
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

#Keras libraries
from keras.callbacks import EarlyStopping
from keras.optimizers import Adam
from keras.layers import LSTM
from tensorflow.keras.callbacks import EarlyStopping
from keras import optimizers
from keras.utils import plot_model
from keras.models import Sequential, Model
from keras.layers.convolutional import Conv1D, MaxPooling1D
from keras.layers import Dense, LSTM, RepeatVector, TimeDistributed, Flatten
from sklearn.metrics import mean_squared_error
from sklearn.model_selection import train_test_split
import plotly.graph_objs as go
from plotly.offline import init_notebook_mode, iplot
%matplotlib inline
warnings.filterwarnings("ignore")
init_notebook_mode(connected=True)
import itertools
import warnings
warnings.filterwarnings('ignore')
print("##################################")
print("Importing all required libraries")
print("##################################")
```

**输出**

```
##################################
Importing all required libraries
##################################
```

```python
print("#####################################")
print("loading data from drive successfully")
print("####################################")
df_diesel_price = pd.read_csv('/content/drive/MyDrive/diesel_price.csv')
```

**输出**

```
#####################################
loading data from drive successfully
####################################
```

```python
df_diesel_price.head()
```

![](img/Figure-9.22.jpg)

**图 9.22：** 柴油价格数据集

```python
print("##################################")
print("Line Plot the Diesel price")
print("##################################")
plt.figure(figsize=(8,5))
plt.plot(df_diesel_price["Diesel_price"])
plt.xlabel('Observation')
plt.ylabel('Diesel price')
plt.title('Day vs Diesel Price')
```

```
##################################
Line Plot the Diesel price
##################################
```

![](img/Figure-9.23.jpg)

**图 9.23：** 柴油价格数据集

```python
print("##################################")
print("         Split the dataset        ")
print("##################################")
X_train, X_test, Y_train, Y_test = train_test_split(df_diesel_price["Diesel_price"],df_diesel_price["Diesel_price"], test_size=0.5, random_state=0)
print("Train Dataset Shape ", X_train.shape)
print('Test Dataset  Shape', X_test.shape)
X_train.head()
```

**输出**

```
##################################
Split the dataset
##################################
Train Dataset Shape (49,)
Test Dataset Shape (50,)
90    4.04
59    4.60
0     3.65
34    3.91
28    3.86
Name: Diesel_price, dtype: float64
```

```python
print("##########################################################")
print("        Shaping the Dataset for model building            ")
print("##########################################################")
X_train_series = X_train.values.reshape((X_train.shape[0], 1))
X_test_series = X_test.values.reshape((X_test.shape[0], 1))
```

**输出**

```python
print("##########################################################")
print("        Model build using various parameters              ")
print("##########################################################")
model_cnn = Sequential()
model_cnn.add(Conv1D(filters=64, kernel_size=2, activation='relu', input_shape=(X_train_series.shape[0],X_train_series.shape[1])))
model_cnn.add(MaxPooling1D(pool_size=2))
model_cnn.add(Flatten())
model_cnn.add(Dense(50, activation='relu'))
model_cnn.add(Dense(1))
lr = 0.0003
adam = optimizers.Adam(lr)
model_cnn.compile(loss='mse', optimizer=adam)
model_cnn.summary()
```

```
##########################################################
Model build using various parameters
##########################################################
Model: "sequential_12"
_________________________________________________________________
Layer (type)                Output Shape              Param #
=================================================================
conv1d_2 (Conv1D)           (None, 48, 64)            192
max_pooling1d_6 (MaxPooling 1D)  (None, 24, 64)           0
flatten_6 (Flatten)         (None, 1536)              0
dense_27 (Dense)            (None, 50)                76850
dense_28 (Dense)            (None, 1)                 51
=================================================================
Total params: 77,093
Trainable params: 77,093
Non-trainable params: 0
_________________________________________________________________
```

```python
print("################################")
print("        Model fit              ")
print("###############################")
model_cnn = tf.keras.Sequential([tf.keras.layers.Dense(100),tf.keras.layers.Dense(10),tf.keras.layers.Dense(1)])
model_cnn.compile(loss=tf.keras.losses.mae, optimizer=tf.keras.optimizers.Adam(),metrics=['mae'])
model_cnn.fit(X_train, Y_train, epochs=100)
```

```
################################
Model fit
###############################
Epoch 1/100
2/2 [==============================] - 1s 6ms/step - loss: 4.0077 - mae: 4.0077
Epoch 2/100
2/2 [==============================] - 0s 8ms/step - loss: 3.5000 - mae: 3.5000
Epoch 3/100
2/2 [==============================] - 0s 9ms/step - loss: 2.9875 - mae: 2.9875
Epoch 4/100
2/2 [==============================] - 0s 7ms/step - loss: 2.4793 - mae: 2.4793
Epoch 5/100
2/2 [==============================] - 0s 5ms/step - loss: 1.9655 - mae: 1.9655
Epoch 6/100
2/2 [==============================] - 0s 4ms/step - loss: 1.4470 - mae: 1.4470
Epoch 7/100
2/2 [==============================] - 0s 7ms/step - loss: 0.9223 - mae: 0.9223
Epoch 8/100
```





`2/2 [==============================] - 0s 6ms/step - loss: 0.3900 - mae: 0.3900`

`Epoch 9/100`

`2/2 [==============================] - 0s 7ms/step - loss: 0.1297 - mae: 0.1297`

`Epoch 10/100`

`2/2 [==============================] - 0s 9ms/step - loss: 0.4401 - mae: 0.4401`

`Epoch 11/100`

`2/2 [==============================] - 0s 8ms/step - loss: 0.5539 - mae: 0.5539`

`Epoch 12/100`

`2/2 [==============================] - 0s 7ms/step - loss: 0.5197 - mae: 0.5197`

`Epoch 13/100`

`2/2 [==============================] - 0s 7ms/step - loss: 0.3762 - mae: 0.3762`

`Epoch 14/100`

`2/2 [==============================] - 0s 5ms/step - loss: 0.1500 - mae: 0.1500`

`Epoch 15/100`

`2/2 [==============================] - 0s 5ms/step - loss: 0.1143 - mae: 0.1143`

`Epoch 16/100`

`2/2 [==============================] - 0s 6ms/step - loss: 0.2522 - mae: 0.2522`

`Epoch 17/100`

`2/2 [==============================] - 0s 6ms/step - loss: 0.2610 - mae: 0.2610`

`Epoch 18/100`

`2/2 [==============================] - 0s 7ms/step - loss: 0.1675 - mae: 0.1675`

`Epoch 19/100`

`2/2 [==============================] - 0s 6ms/step - loss: 0.0474 - mae: 0.0474`

`Epoch 20/100`

`2/2 [==============================] - 0s 7ms/step - loss: 0.1626 - mae: 0.1626`

`.`

`.`

`.`

`.`

`.`

`Epoch 95/100`

`2/2 [==============================] - 0s 5ms/step - loss: 0.0089 - mae: 0.0089`

`Epoch 96/100`

`2/2 [==============================] - 0s 5ms/step - loss: 0.0084 - mae: 0.0084`

`Epoch 97/100`

`2/2 [==============================] - 0s 5ms/step - loss: 0.0103 - mae: 0.0103`

`Epoch 98/100`

`2/2 [==============================] - 0s 5ms/step - loss: 0.0112 - mae: 0.0112`

`Epoch 99/100`

`2/2 [==============================] - 0s 5ms/step - loss: 0.0096 - mae: 0.0096`

`Epoch 100/100`

`2/2 [==============================] - 0s 7ms/step - loss: 0.0110 - mae: 0.0110`

`<keras.callbacks.History at 0x7ef371546140>`

```python
print("##############################")
print("    Model Evaluation          ")
print("##############################")
model_cnn.evaluate(X_test, Y_test)
model_evaluation_cnn = model_cnn.evaluate(X_test, Y_test, verbose=1)
print('CNN Model Test accuracy:', model_evaluation_cnn[1])
```

**输出**

```
##############################
Model Evaluation
##############################
2/2 [==============================] - 0s 4ms/step - loss: 0.0167 - mae: 0.0167
2/2 [==============================] - 0s 8ms/step - loss: 0.0167 - mae: 0.0167
CNN Model Test accuracy: 0.016665244475007057
```

```python
print("#######################################")
print("        Model prediction               ")
print("#######################################")
y_pred = model_cnn.predict(X_test, verbose=0)
print(y_pred)
```

**输出**

```
#######################################
Model prediction
#######################################
[[4.2193966]
[4.047749 ]
[3.8665652]
[4.724805 ]
[4.352901 ]
[4.3719726]
[3.8856373]
[4.638981 ]
[4.3910446]
[4.171717 ]
[4.5817647]
[4.0286775]
[4.467333 ]
[4.019141 ]
[4.49594  ]
.
.
.
.
.
[4.3624377]]
```

### 循环神经网络 (RNN)

循环神经网络是深度学习的主要模型之一，也是一种强大的神经网络类型，它非常适合处理时间序列数据或序列数据。与其他深度学习模型相比，它能帮助我们更有效地在时间序列数据或序列数据中提供预测结果。基本上，它源于前馈网络，并展示了与人类大脑功能相似的行为。RNN 模型在我们的日常生活中随处可见，例如 Siri 和谷歌翻译。

这种 RNN 非常适合处理序列数据，这意味着有序的数据在序列顺序上彼此相关。最被广泛接受的序列数据类型是时间序列数据，其中一系列数据点以规则的时间间隔（可以是分钟、小时、天、周、月和年）彼此相关。

RNN 源于前馈网络。基于前馈神经网络的特性，信息单向移动，即从输入层到输出层，并经过隐藏层。简单来说，信息直接穿过神经网络。

我们知道，前馈神经网络没有记忆功能，无法记住它接收到的输入，也无法预测接下来会发生什么或之前发生了什么，这与我们讨论的其他神经网络不同。它只保留当前输入的细节，而不保留任何其他细节。

但 RNN 会保留当前输入以及它从先前输入中学到的信息，因为信息在这个模型中存在的循环中循环流动，这种能力帮助模型做出决策。*图 9.24*展示了前馈神经网络和循环神经网络的结构。

![](img/Figure-9.24.jpg)

**图 9.24：** 前馈神经网络和循环神经网络的结构

在这里，我们可以观察到 RNN 有两个输入：分别是当前输入和最近的过去输入。这是一个重要的特性，因为序列输入数据包含关键信息，而循环输入包含过去的信息。此外，RNN 对当前和先前的输入应用权重，并且可以随时间调整权重以进行反向传播和梯度下降。所有这些主要特性是其他深度学习模型无法实现的。

RNN 具有短期记忆。为了实现该模型，我们可以将其与 LSTM（长短期记忆网络）结合，因为 LSTM 具有长期记忆。最终模型将能够学习长期依赖关系，这一特性使得 RNN 模型比以前更智能，并能记住过去的信息以帮助合理地决定下一个估计值。

RNN 与 LSTM 一起用于对时间序列数据进行分类和准确预测。

根据输入和输出，RNN 分为以下类型。

*   **一对一**

*   **一对多**

*   **多对一**

*   **多对多**

**一对一：** 这是一种非常简单的架构，用于传统神经网络。名称意味着输入和输出都只有一个。

**一对多：** 这也是一种简单的架构，具有单个输入和多个输出。

**多对一：** 这与前一种正好相反。它意味着在某个时间步或之后，由多个输入产生单个输出。

**多对多：** 这是一个强大的网络，具有多个输入，其输出和复杂性都高于我们讨论的其他类型。

![](img/Figure-9.25.jpg)

**图 9.25：** 循环神经网络 – 类型

### 时间反向传播 (BPTT)

当我们将 RNN 应用于时间序列分析和预测问题陈述时，我们必须将反向传播算法与 RNN 结合，这个特定过程被称为**“时间反向传播”**。

在理解 BPTT 的概念之前，我们必须了解前向传播和反向传播是如何工作的。通常，在神经网络中，前向传播用于从模型获取输出、验证并收集误差（导数误差），随后反向传播用于通过神经网络反向传播以找到误差并调整权重，从而减少与权重相关的误差，本质上是从权重中减去这个误差值，这就是神经网络在训练过程中通过来回移动进行学习的方式。请参考神经网络*图 9.9：* *ANN 的简单架构*以获得更好的理解。

在处理时间序列数据时，假设是一对一类型的 RNN，一次将一个输入发送到神经网络，并获得一个输出。在反向传播期间，它同时使用当前和先前的输入作为神经网络的输入，这被称为一个**时间步**。因此，有多个时间序列数据点同时进入“RNN”。




![](img/Figure-9.26.jpg)

**图 9.26：** 时间反向传播（BPTT）

让我们使用 RNN 和 LSTM 模型进行柴油价格预测。数据集如下图所示。

![](img/Figure-9.27.jpg)

**图 9.27：** 柴油价格 .csv 文件

```python
#fundamental libraries
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import tensorflow as tf
from tensorflow import keras
from tensorflow.keras import layers
%matplotlib inline
import warnings

#Keras libraries
from keras.layers import Dense,LSTM
from keras import metrics
from sklearn.preprocessing import MinMaxScaler
from sklearn.metrics import r2_score
from keras.callbacks import EarlyStopping
from keras.optimizers import Adam
from keras.layers import LSTM
from keras import optimizers
from keras.utils import plot_model
from keras.models import Sequential, Model
from sklearn.metrics import mean_squared_error
from sklearn.model_selection import train_test_split
import plotly.graph_objs as go
warnings.filterwarnings('ignore')
print("##################################")
print("Importing all required libraries")
print("##################################")
```

**输出**

```
##################################
Importing all required libraries
##################################
```

```python
print("#####################################")
print("loading data from drive successfully")
print("####################################")
df_diesel_price = pd.read_csv('/content/drive/MyDrive/diesel_price.csv')
```

**输出**

```
#####################################
loading data from drive successfully
####################################
```

```python
df_diesel_price.head()
```

![](img/Figure-9.28.jpg)

**图 9.28：** 柴油价格数据集

```python
print("##################################")
print("Line Plot the Diesel price")
print("##################################")
plt.figure(figsize=(8,5))
plt.plot(df_diesel_price["Diesel_price"])
plt.xlabel('Observation')
plt.ylabel('Diesel price')
plt.title('Day vs Diesel Price')
```

```
##################################
Line Plot the Diesel price
##################################
```

![](img/Figure-9.29.jpg)

**图 9.29：** 柴油价格折线图

```python
print("##################################")
print("        Diesel Dataset Split      ")
print("##################################")
train_ds = df_diesel_price["Diesel_price"].iloc[0:50].values
test_ds = df_diesel_price["Diesel_price"].iloc[50:100].values
```

```
##################################
        Diesel Dataset Split      
##################################
```

```python
print("########################################################################")
print("        For Model build X_train,Y_train,X_test and Y_test               ")
print("########################################################################")
X_train = train_ds[:-1]
y_train = train_ds[1:]
X_test = test_ds[:-1]
y_test = test_ds[1:]
```

```
########################################################################
        For Model build X_train,Y_train,X_test and Y_test               
########################################################################
```

```python
print("##########################################################")
print("        Model build using various parameters              ")
print("##########################################################")
rnnmodel = Sequential()
rnnmodel.add(LSTM(5,activation = 'tanh',input_shape = (1,1),recurrent_activation= 'hard_sigmoid'))
rnnmodel.add(Dense(1))
rnnmodel.compile(loss= 'mean_squared_error',optimizer = 'rmsprop', metrics=[metrics.mae])
rnnmodel.summary()
```

**输出**

```
##########################################################
        Model build using various parameters              
##########################################################
Model: "sequential_20"
_________________________________________________________________
Layer (type)                Output Shape              Param #   
=================================================================
lstm_17 (LSTM)              (None, 5)                 140       
dense_20 (Dense)            (None, 1)                 6         
=================================================================
Total params: 146
Trainable params: 146
Non-trainable params: 0
```

```python
print("########################################")
print("        Fitting the Model               ")
print("########################################")
rnnmodel.fit(tf.expand_dims(X_test, axis=-1), y_test, epochs=100)
```

```
########################################
        Fitting the Model               
########################################
Epoch 1/100
2/2 [==============================] - 0s 11ms/step - loss: 16.3245 - mean_absolute_error: 4.0320
Epoch 2/100
2/2 [==============================] - 0s 10ms/step - loss: 16.2496 - mean_absolute_error: 4.0227
Epoch 3/100
2/2 [==============================] - 0s 9ms/step - loss: 16.1750 - mean_absolute_error: 4.0134
Epoch 4/100
2/2 [==============================] - 0s 10ms/step - loss: 16.1006 - mean_absolute_error: 4.0041
Epoch 5/100
2/2 [==============================] - 0s 10ms/step - loss: 16.0266 - mean_absolute_error: 3.9949
Epoch 6/100
2/2 [==============================] - 0s 9ms/step - loss: 15.9527 - mean_absolute_error: 3.9856
Epoch 7/100
2/2 [==============================] - 0s 12ms/step - loss: 15.8791 - mean_absolute_error: 3.9764
Epoch 8/100
2/2 [==============================] - 0s 9ms/step - loss: 15.8056 - mean_absolute_error: 3.9671
Epoch 9/100
2/2 [==============================] - 0s 9ms/step - loss: 15.7322 - mean_absolute_error: 3.9579
Epoch 10/100
...
Epoch 95/100
2/2 [==============================] - 0s 11ms/step - loss: 10.7414 - mean_absolute_error: 3.2671
Epoch 96/100
2/2 [==============================] - 0s 13ms/step - loss: 10.6940 - mean_absolute_error: 3.2599
Epoch 97/100
2/2 [==============================] - 0s 12ms/step - loss: 10.6466 - mean_absolute_error: 3.2526
Epoch 98/100
2/2 [==============================] - 0s 11ms/step - loss: 10.5991 - mean_absolute_error: 3.2452
Epoch 99/100
2/2 [==============================] - 0s 10ms/step - loss: 10.5517 - mean_absolute_error: 3.2379
Epoch 100/100
2/2 [==============================] - 0s 10ms/step - loss: 10.5038 - mean_absolute_error: 3.2306
<keras.callbacks.History at 0x799c4af8e140>
```

```python
print("#############################################")
print("         Model Prediction process             ")
print("#############################################")
y_pred_test_nn = rnnmodel.predict(X_test)
y_train_pred_nn = rnnmodel.predict(X_train)
print("R Square score (Train set):\t{:0.2f}".format(r2_score(y_train, y_train_pred_nn)))
print("R Square (Test set):\t{:0.2f}".format(r2_score(y_test, y_pred_test_nn)))
print("#############################################")
```

```
#############################################
         Model Prediction process             
#############################################
2/2 [==============================] - 0s 6ms/step
2/2 [==============================] - 0s 6ms/step
R Square score (Train set): -0.85
R Square (Test set): -1.21
#############################################
```

```python
test_mse = model.evaluate(X_test, y_test, batch_size=1)
print("############################################################")
print("        Model Evaluation process (ANN and LSTM)             ")
print("###########################################################")
print('ANN: %f',rnntest_mse)
print("###########################################################")
```

**输出**

```
49/49 [==============================] - 0s 2ms/step - loss: 0.3066 - mae: 0.3066
############################################################
```




`模型评估流程（ANN 与 LSTM）`

`###########################################################`

`ANN: %f [0.3065764307975769, 0.3065764307975769]`

`###########################################################`

```python
plt.figure(figsize=(8,5))
plt.plot(y_test,label = 'Test')
plt.plot(Predict, label = 'Prediction')
plt.legend(loc='best')
plt.show()
```

![](img/Figure-9.30.jpg)

**图 9.30：** RNN 对柴油价格预测的折线图

### 结论

在本章中，我们深入探讨了深度学习及其算法，例如 `ANN`、`LSTM`、`CNN` 和 `RNN`，以及不同的激活函数。

我们讨论了深度学习是什么及其性能，从而理解了它如何处理结构化和非结构化数据格式，如图像、视频、文本等。我们可以关联并看到深度学习如何与神经网络紧密协作。其结构如何复制人脑的工作和思考方式。

我们探索了激活函数的工作原理及其不同类型，例如线性激活、Sigmoid、Softmax、Tanh 和修正线性单元（`ReLU`）函数。

我们探索了人工神经网络（`ANN`）的架构，以及它如何处理结构化数据，其功能类似于人脑，并使用 Python 代码实现了其应用。

我们理解了 `CNN` 模型的工作原理，包括清晰的架构图和 `CNN` 的组成部分，并将其用于时间序列分析和预测。包括卷积层、池化层和全连接层。我们使用 Python 代码，以经典方法演示了使用柴油价格数据集的 `CNN` 实现。

我们理解了 `RNN` 模型如何凭借其强大的特性在深度学习中扮演重要角色，以及它如何完美适应时间序列数据或序列数据的工作。与其他深度学习模型相比，它帮助我们更有效地在时间序列数据或序列数据中提供预测结果，并使用 Python 代码进行了实现。

本章将提供对激活函数、`ANN`、`CNN` 和 `RNN` 模型以及时间序列数据的扎实理解，包括它们的局限性、优势、各种类型及其实施。

在下一章中，我们将探索和理解 Microsoft Azure 时间序列洞察组件及其重要性。Azure TSI 如何作为一项完全托管的分析、存储和可视化服务，用于处理来自 IoT 的近实时数据，以及如何在云环境中扩展它们以实现行业效益。进一步讨论 Azure 时间序列洞察 Gen2 在工业物联网中与各行业的应用。使用 Azure 时间序列洞察进行数据探索和视觉异常检测。规划和准备 Azure 时间序列洞察 Gen2 环境的最佳实践。Gen1 和 Gen2 的比较。探索一系列功能、关键优势和关键任务。

### 要点回顾

在本章中，记住以下几点很重要，它们将在本书中随时用到：

*   什么是深度学习？

    *   深度学习是人工智能的一个子集，也是机器学习的一部分，它处理结构化和非结构化数据格式，如图像、视频、文本等。

*   深度学习是如何工作的？

    *   其结构复制了人脑的工作和思考方式。最近的技术发展和云服务提供了强大的网络、高速度和计算能力，以帮助数据分析和机器学习算法呈指数级执行。

*   为什么深度学习比机器学习模型表现更好？

    *   对于给定的数据集，无需评估缺失数据和数据季节性，深度学习算法能够处理缺失数据、处理季节性并进行预测。

    *   无需像 `AR`、`MA`、`ARIMA` 和 `VARMA` 时间序列模型那样寻找 p 的阶数。

    *   它能够自动学习复杂的映射关系，并在实现模型时支持从简单 I/O 到多 I/O 的映射。

    *   它可以从数据集中自动学习特征，无需特征工程阶段。

*   什么是激活函数及其类型？

    *   激活函数在神经网络中起着至关重要的作用，它主要通过内部复杂的加权和计算，并为不同原因添加偏置，来帮助模型决定一个神经元是否应该被激活。

        *   线性激活函数

        *   Sigmoid 函数（逻辑激活函数）

        *   Softmax 激活函数（逻辑激活函数）：

        *   Tanh 函数

        *   修正线性单元（`ReLU`）函数

            *   Leaky `ReLU`

            *   指数线性单元（`ELU`）

*   激活函数是如何工作的？

    *   激活函数接收网络中前一个单元的输出信号，并将其转换为某种形式，以便作为输入馈送到网络中的下一个单元。

*   什么是人工神经网络（`ANN`）

    *   `ANN` 算法总是处理结构化数据，其功能类似于人脑。

    *   它由多个相互连接并组织成不同层的节点组成。

    *   所有信息流经这些节点，并在训练期间加强连接，以从输入数据中学习模式、进行预测和分类。

*   什么是卷积神经网络（`CNN`）

    *   `CNN` 模型架构专为使用图像、音频和视频的半结构化和非结构化数据处理及预测应用而设计。时间序列分析和预测通常取决于数据集的质量。

    *   `CNN` 的组成部分

        *   卷积层

        *   池化层

        *   全连接层

*   什么是循环神经网络（`RNN`）

    *   `RNN` 是深度学习的主要模型之一，也是一种强大的神经网络类型，它完美适应时间序列数据或序列数据的工作。

    *   基本上，它源自前馈网络，并展示了与人脑功能相似的行为。

    *   `RNN` 分为以下类型

        *   一对一

        *   一对多

        *   多对一

        *   多对多

*   什么是时间反向传播（`BPTT`）

    *   当我们在时间序列分析和预测问题陈述中应用 `RNN` 时，我们必须将反向传播算法与 `RNN` 结合使用，这个特定过程称为“时间反向传播”。

# 第 10 章

## Azure 时间序列洞察

### 引言

在上一章中，我们深入探讨了深度学习及其如何有效用于时间序列分析和预测，以及为什么深度学习适用于时间序列预测的特性。我们探索了激活函数的基本概念，并全面学习了深度学习模型——`ANN`、`CNN`、`RNN` 和 `LSTM`，特别是针对时间序列预测。




本章将帮助我们探索和理解 Microsoft Azure 时间序列洞察组件及其重要性。我们将学习 Azure TSI 如何作为一项完全托管的分析、存储和可视化服务，用于处理来自物联网的近实时数据，以及如何在云环境中对其进行扩展以实现行业效益。此外，我们将讨论面向工业物联网的 Azure 时间序列洞察第二代（Gen2）在不同行业中的应用。本章还涵盖了使用 Azure 时间序列洞察进行数据探索和可视化异常检测。在本章末尾，我们将学习规划和准备 Azure 时间序列洞察第二代环境的最佳实践，比较第一代（Gen1）与第二代（Gen2），并探索一系列功能、关键优势和关键任务。

### 结构

*   在本章中，我们将讨论以下主题：

*   理解 Azure - 时间序列洞察（Azure TSI）组件

*   Azure-TSI 组件的重要性及探索 Azure-TSI Gen2

*   面向工业物联网的 Azure-TSI Gen2 – 数据分析架构

*   规划和准备 Azure-TSI Gen2 环境的最佳实践

### 前提条件

关于本章，我们假设读者对云环境（如 Azure 和 AWS）有良好的理解，因为*第 10 章*和*第 11 章*侧重于基于时间序列的组件。让我们详细讨论它们。

### 理解 Azure - 时间序列洞察（Azure-TSI）第二代组件

Microsoft Azure 为多个平台提供各种服务，例如数据分析、数据科学、机器学习、人工智能终端等，并配备功能强大的组件。

Azure TSI 是一项 Azure 云服务，它能有效集成持续变化的实时数据，这些数据带有时间戳，由各种行业特定的传感器生成，这些传感器与机械设备连接良好。这种数据可以大规模生成，并为数据分析和预测提供了机会。这可以通过 Azure TSI 来演示。

Azure TSI Gen2 是一项专为工业物联网（IIoT）部署设计的分析服务。Azure TSI 提供了一套强大的 API，用于从车间应用中提取明确的行业制造数据，以与当前的工作流程流集成，从而演示各种数据分析功能，特别是时间序列分析。

Azure TSI 用于构建通过 IIoT 收集的数据的数据存储、数据可视化和查询，从而进行时间序列分析和预测。

Azure TSI 收集并存储数据，然后对其进行处理，接着查询并构建不同规模层级的 IoT 数据的各种可视化，*图 10.1* 展示了 Azure TSI 的简单架构。

![](img/Fig-10.1.jpg)

**图 10.1：** Azure TSI 工作流程

Azure TSI 是云中的一项完全托管的分析解决方案，提供存储、数据可视化和查询服务，有助于在近实时环境中并发地探索和分析各种 IoT 事件。它可以优化我们的时间序列数据及其分析，并帮助检测隐藏趋势、识别异常，并对各种行业问题陈述进行根本原因分析（RCA）。

**Azure 时间序列模型**

Azure 时间序列模型是 Azure TSI 的核心单元，它帮助我们在 Azure 环境中收集、整合、管理、维护和改进用于分析的时间序列数据集。

以下是主要功能：

*   帮助我们创建和管理所有数学计算方面，例如统计和概率函数。

*   定义和配置数据集关系和实例

### Azure TSI 的组件及其主要任务

Azure TSI 提供以下四个组件，用于从各种数据源消费数据，以演示时间序列数据分析，并使用通过 IIoT 和应用程序（基于事件）消费的数据。

*   **集成**：从本地环境到云环境的数据集成活动至关重要。Azure TSI 广泛提供了这种便利，特别是通过集成使用 IIoT 设备生成的数据，允许借助 Azure IoT Hub 在两端建立连接，数据以整洁的行列格式呈现。Azure Event Hub 与应用程序连接，从源收集事件，从消息队列中解析它们为 JSON 格式，并将其转换为具有整洁行列数据的结构。它具有将元数据与列式存储中的数据进行链接和索引的能力。

*   **存储**：来自本地环境的数据以特定格式（如 CSV、XML 和 JSON 结构）被消费，之后数据需要被清洗、整理，然后存储在列式存储中。Azure TSI 还负责通过构建可视化和查询数据来保留系统中经过微调的数据。在 Azure TSI 中，数据默认存储在 SSD 存储模型上，并使用 Data Lake Storage Gen2，具有更快的数据检索速度和高效的 400 天数据保留策略，支持对长达 400 天的历史数据进行查询。

*   **数据可视化**：借助集成和存储组件，从本地数据源获取所需数据并将其作为列式存储存储在 SSD 存储中，然后就可以构建可视化图表以便于视觉分析，Azure TSI 通过 TSI 资源管理器提供此功能。

*   **查询服务**：此外，Azure TSI 还通过 TSI 资源管理器和 API 提供查询服务，这有助于我们将时间序列数据作为服务器层集成到自定义应用程序中。

![](img/Fig-10.2.jpg)

**图 10.2：** Azure TSI 的组件

**注意：** Azure TSI 提供平台即服务（PaaS），它将支持数据的收集、处理和适当存储，然后分析和查询来自不同规模 IoT 设备的数据。

在 Azure TSI 中，使用固态设备（`SSD`）存储模型，这比 HDD 更先进，所有数据都存储在闪存芯片中，即使在没有电源供应的情况下也能保留数据。它没有活动部件，更节能且更耐磨损。

### Azure TSI – 版本（第一代和第二代）

当前的 Azure TSI 版本是第二代（Gen 2），早期我们有第一代（Gen 1），但对该版本的支持将持续到 2025 年 3 月（参考 [`learn.microsoft.com/en-us/azure/time-series-insights/time-series-insights-overview`](https://learn.microsoft.com/en-us/azure/time-series-insights/time-series-insights-overview)）。

让我们专注于第二代（Gen 2），而不是第一代（Gen 1）。

Azure TSI Gen 2 为物联网特定的分析服务提供高度可扩展的端到端解决方案，具有丰富的可视化和 API 以集成客户应用程序。

Azure TSI Gen2 负责通过高度情境化和优化的时间序列分析和预测来微调数据。它从本地环境更快地收集数据，使用适当的技术进行处理，并将其存储以供正确使用，同时加速从各种 IoT 设备和基于事件的应用程序生成的数据中构建复杂查询和丰富的可视化图表。

Azure TSI Gen2 设计得非常灵活，提供临时数据探索和操作分析，例如抑制趋势和异常，以及实验性根本原因分析，这是工业物联网部署和增强的迫切需求。

由 IoT/IIoT 设备生成的数据被 Azure TSI 收集和存储，并用于构建查询和可视化大量的时间序列数据。

### Azure TSI – 功能



在 Azure 环境中，每个组件都有其特定的能力，Azure TSI 也具备满足行业需求的特定功能。*图 10.3* 精确地展示了这些能力。

![](img/Fig-10.3.jpg)

**图 10.3：** Azure TSI 的能力

*   **快速入门与体验：** 就 Azure TSI 而言，它不需要繁琐的数据准备过程，连接到包含大量事件的 IoT 中心或事件中心要快得多。连接后，你无需编写代码即可开始与传感器数据交互、验证你的 IoT 解决方案并进行可视化。Azure TSI 为用户提供了一个非常精细的、自由文本查询环境。

*   **近实时洞察分析：** Azure TSI 能够以极低的延迟摄取每天由 IoT 和应用程序事件生成的数百万条数据。Azure TSI 分析功能可帮助你从收集和存储的传感器数据中提取和探索洞察。最终，它用于发现隐藏的趋势和异常，进行根本原因分析实验，并极大地避免代价高昂的停机时间，这是 Azure TSI 一项昂贵的能力。它支持利用历史数据和实时数据上强大的交叉关联技术功能来发现数据中的隐藏趋势。

*   **创新的自定义解决方案：** 通过将 Azure TSI 与客户关键应用程序数据连接，你可以使用 Azure TSI 的 REST API 创建新颖且创新的分析自定义解决方案。在消费层，客户可以通过个性化可视化和操作来探索洞察并构建新解决方案。

*   **可扩展性：** Azure TSI 旨在支持不同规模和保留周期的 IoT。入口流量可以从每天 100 万到 1 亿个事件不等，保留周期为 31 天。

**注意：** 在 Azure TSI 中，我们有以下组件，每个组件执行一项主要任务：集成、存储、数据可视化和查询服务。借助所有这些组件，Azure TSI 在时间序列分析领域具有出色的能力，例如快速入门和体验数据、执行近实时洞察分析、构建新的创新自定义解决方案，以及对现有解决方案的高可扩展性。

### 探索 Azure TSI 数据存储

Azure TSI 的工作方式与其他存储（如 Azure SQL、Azure DW 等）以及 Azure 存储帐户非常相似。正如我们研究时间序列数据集必须用于 TSA&F 的各个方面一样，这在 Azure 中也不例外，并在将数据存储到 Azure TSI 时考虑一些主要因素。

Azure TSI 提供了两种不同的存储能力来处理云环境中的数据，例如内置 Data Lake Storage Gen2 的冷存储和热存储，每种存储都有其优势。

*   **冷存储：** 我们可以按照通常的方法在订阅和特定区域中创建新的 Azure 存储资源（基于我们的选择），并将其附加到 Azure TSI Gen2。IoT 和事件数据将定期发送到冷存储，这些数据将以两个副本的形式按时间顺序保存在 Azure 存储帐户中，并无限期地存储在 Azure 存储帐户中，并进行适当的分区以优化操作期间的高性能查询。

*   **热存储：** 这是可选存储，因此可以根据需要启用或禁用。你可以禁用并利用冷存储中的数据，其中数据保留时间可配置为 7 到 31 天，并且可以根据需求调整这些时间线。

此存储中可用的数据可通过时间序列查询 API、TSI Explorer 或 Power BI 连接器访问。访问费用免费，没有分配限制，但在一个实例中，只允许 30 个并发请求。

每当启用热存储时，所有可用数据都会流入你的环境，无论事件时间戳如何，流数据摄取管道的构建方式是为了摄取近实时流数据，而不是历史数据。

保留期过后，热存储中的数据将不再可用。保留期的计算基于事件被索引存储的时间。

如果你将保留期配置为 5 天，即使你存储了 8 天已摄取和索引的数据，5 天后你将无法访问或对数据执行任何预测。但你可以从冷存储中查询。

Azure TSI Gen2 具有良好分区和索引的数据，以优化查询性能。我们知道，如果数据已索引，你可以从热存储和冷存储中查询数据。

我们可以在处理数据时配置警报作为通知。捕获的数据量和处理速度可能会影响数据可用性和分区数量。

![](img/Fig-10.4.jpg)

**图 10.4：** Azure TSI 数据存储和处理工作流

**注意：** Azure TSI 提供了两种不同的存储能力，例如**热存储和冷存储**。

**冷存储：** IoT 和事件数据将定期发送到冷存储，这些数据将以两个副本的形式按时间顺序保存在 Azure 存储帐户中，并无限期地存储在 Azure 存储帐户中，并进行适当的分区以优化操作期间的高性能查询。

**热存储：** 这是可选存储，因此可以根据需要启用或禁用。你可以禁用并利用冷存储中的数据。在此，数据保留时间可配置为 7 到 31 天。

### Azure TSI 的高级架构

*图 10.5* 展示了 Azure TSI 在实际场景中实现的高级架构。

**1. 数据源**

**1a.** 由制造设备、卫星和医疗设备生成的实时数据通过 IIoT 设备传输，并带有用于时间序列分析的时间戳。

**1b.** 由各种应用程序生成的实时数据带有用于时间序列分析的时间戳，这些应用程序可以是社交媒体、零售等。

**2. Azure IoT 中心和 Azure 事件中心**

**2a.** 从 IIoT 设备传输的数据通过配置使用 Azure IoT 中心获取 Azure 环境。它充当数据集成管道，连接 Azure TSI 平台和设备。它从源获取数据并将其传递给 Azure TSI。

**2b.** 从应用程序到特定事件的数据传输通过配置使用 Azure 事件中心获取 Azure 环境。它充当数据集成管道，连接 Azure TSI 平台和应用程序。它从源获取数据并将其传递给 Azure TSI。

**3. Azure 时间序列洞察**

由于 Azure TSI 具有查询能力，Azure TSI 中的数据可用于构建各种可视化以进行分析。它提供折线图、正弦图、热图等。

**4. Power BI**

此外，数据可用于在 Power BI 环境中进行高质量和丰富的可视化开发。

**5. Azure Databricks 和机器学习**

以 Azure TSI 作为服务层，可以使用 Azure Databricks 和 Azure 机器学习功能进一步处理数据，以构建复杂的数据分析和模型，将实时数据作为流分析的一部分。

**6. 仪表板**

洞察和智能——来自整体架构的结果。

![](img/Fig-10.5.jpg)

**图 10.5：** Azure TSI 的高级架构

**Azure TSI 服务的优势：**

*   主要优势是减少服务数量、架构复杂性和成本。

*   它取代了 Azure 流分析服务、Azure 数据库和内置存储 Data Lake Storage Gen2。

*   数据收集、准备和聚合得到简化，并支持实时分析。



*   提供可视化功能，用于构建和预览折线图与热力图。

*   提供查询功能以访问数据，并通过 API 暴露相同数据。

*   避免代价高昂的停机时间，这是 Azure TSI 最昂贵的能力。

*图 10.6* 展示了架构修改——通过引入 Azure Time Series Insights 并用独立的 Azure SQL 存储替换 Azure Stream Analytics 服务，实现近实时流数据分析。

![](img/Fig-10.6.jpg)

**图 10.6：** 使用 Azure Stream Analytics 和 Azure TSI（流数据）的架构修改

**注意**：

ü Azure TSI 服务的优势：

ü 减少服务数量、架构复杂性和成本。

ü 它用内置的 Data Lake Storage Gen2 存储替代了 Azure 流分析服务和 Azure 数据库。

ü 简化数据处理系统并支持实时分析。

ü 提供可视化、查询功能，通过 API 访问数据。

ü 避免代价高昂的停机时间，这是 Azure TSI 一项昂贵的能力。

### 创建 Azure IoT 中心实例

请按照以下步骤创建 Azure IoT 中心：

1.  登录 Azure 门户

2.  您将进入 Azure 门户，如 *图 10.7* 所示：

    ![](img/Fig-10.7.jpg)

    **图 10.7：** Azure 环境

3.  您可以在搜索框中搜索所需的 Azure 服务/组件，或从可用列表中点击。

4.  点击 `Azure IoT Hub` ![](img/376.jpg)

    ![](img/Fig-10.8.jpg)

    **图 10.8：** 在 Azure 门户中搜索 Azure IoT Hub

5.  点击上一屏幕中的 Azure IoT Hub 图标后，门户将带您进入 IoT 中心工作区，在那里您可以看到现有的 IoT 中心列表以及创建新 IoT 中心的配置选项。

6.  点击 `+ 创建` 菜单

    ![](img/Fig-10.9.jpg)

    **图 10.9：** Azure IoT Hub 环境

7.  点击创建 Azure IoT Hub 菜单后，门户将带您进入 IoT 中心配置屏幕，您需要提供以下详细信息：

    1.  资源组

    2.  IoT 中心名称

    3.  层级

    4.  每日消息限制

8.  资源组（从列表中选择所需的资源组）

    ![](img/Fig-10.10.jpg)

    **图 10.10：** Azure IoT Hub - 配置 – 资源组

9.  我们需要提供一个有效的 IoT 中心名称

    ![](img/Fig-10.11.jpg)

    **图 10.11：** Azure IoT Hub - 配置 – 实例名称

10.  我们必须从列表中选择适当的 `层级` 类型：

    ![](img/Fig-10.12.jpg)

    **图 10.12：** Azure IoT Hub - 配置 – 层级选择

11.  我们必须选择适当的 `每日消息限制：`

    ![](img/Fig-10.13.jpg)

    **图 10.13：** Azure IoT Hub - 配置 – 每日消息限制

12.  所有配置完成后，点击 `创建` 按钮。

13.  Azure 门户将验证所有配置，这需要几秒钟完成。

    ![](img/Fig-10.14.jpg)

    **图 10.14：** Azure IoT Hub - 配置完成，准备创建和部署

14.  验证成功后，点击 `创建` 按钮，Azure 门户将初始化部署过程并验证所有配置，这需要几秒钟完成。

    ![](img/Fig-10.15.jpg)

    **图 10.15：** Azure IoT Hub - 配置完成，部署初始化

15.  `部署` 进行中

    ![](img/Fig-10.16.jpg)

    **图 10.16：** Azure IoT Hub - 配置完成，部署进行中

16.  `部署` 完成，可以使用

    ![](img/Fig-10.17.jpg)

    **图 10.17：** Azure IoT Hub - 配置完成，部署完成

17.  点击 `转到资源`，这将带您进入新创建的 IoT 中心组件。

    ![](img/Fig-10.18.jpg)

    **图 10.18：** Azure IoT Hub - 转到资源并添加 IoT/事件设备

18.  Azure IoT Hub 已准备好配置设备。

    ![](img/Fig-10.19.jpg)

    **图 10.19：** Azure IoT Hub (tsidemo) – 准备添加设备

19.  点击左侧面板菜单中的 `设备`，门户将带您进入设备列表面板，您可以使用任何设备或创建新设备并进行配置。

    ![](img/Fig-10.20.jpg)

    **图 10.20：** Azure IoT Hub (tsidemo) – 设备添加环境

20.  点击添加设备菜单后，门户将带您进入设备配置屏幕。您必须配置以下详细信息并点击 `保存` 按钮：

    1.  设备 ID（用于设备身份验证和访问控制的设备标识）

    2.  身份验证类型（对称密钥必须是有效的 base-64 格式，密钥长度在 16 到 64 字节之间。）

    3.  将设备连接到 IoT 中心（启用或禁用设备与 IoT 中心的交互）

    4.  父设备（IoT Edge 设备可以是子 IoT 设备的父设备。子设备可以通过父设备与 IoT 中心通信。）![](img/Fig-10.21.jpg)

    **图 10.21：** Azure IoT Hub (tsidemo) – 设备配置

21.  设备 `AAAAA` 已就绪并连接到 Azure IoT `tsidemo`

    ![](img/Fig-10.22.jpg)

    **图 10.22：** Azure IoT Hub (tsidemo) – 设备 (AAAAA) 已就绪

22.  设备 `AAAAA` 已就绪并连接到 Azure IoT `tsidemo`

    ![](img/Fig-10.23.jpg)

    **图 10.23：** 设备 (`AAAAA`) 已连接到 Azure IoT Hub (`tsidemo`)

### 创建 Azure TSI Gen2 环境

让我们按照以下步骤创建 Azure TSI 环境：

1.  登录 Azure 门户

2.  您将进入 Azure 门户，如 *图 10.24* 所示：

    ![](img/Fig-10.24.jpg)

    **图 10.24：** Azure 环境

3.  您可以在搜索框中搜索 Azure TSI，您将从列表中获得 TSI，如 *图 10.25* 所示：

    ![](img/Fig-10.25.jpg)

    **图 10.25：** 在 Azure 门户中搜索 Azure TSI

4.  点击上一屏幕列表中的 Azure TSI 后，门户将带您进入 TSI 环境，在那里您可以看到现有的 TSI 列表以及创建新 TSI 的配置选项。

5.  点击 `+ 创建` 菜单

    ![](img/Fig-10.26.jpg)

    **图 10.26：** Azure TSI 环境

6.  点击 Azure TSI 环境中的创建后，门户将带您进入 TSI 配置屏幕，您需要提供以下详细信息：

    1.  `资源组`

    2.  `环境名称`

    3.  `层级`

    4.  `属性名称`

    5.  `冷存储`![](img/Fig-10.27.jpg)

    **图 10.27：** Azure TSI 配置

7.  `资源组`（从列表中选择所需的资源组）

    ![](img/Fig-10.28.jpg)

    **图 10.28：** Azure TSI 配置 – 资源组

8.  我们需要提供有效的 `环境名称` 和 `层级` (Gen2)

    ![](img/Fig-10.29.jpg)

    **图 10.29：** Azure TSI 配置 – 层级

9.  我们需要适当配置冷存储：

    1.  `存储账户名称`

    2.  `存储账户类型`

    3.  `存储账户复制`

    4.  `Data Lake Storage Gen2` (`已启用`/`已禁用`)![](img/Fig-10.30.jpg)

    **图 10.30：** Azure TSI 配置 – 冷存储

10.  我们需要适当配置温存储：

    1.  `启用温存储` (`是`/`否`)

    2.  `数据保留时间（天）`![](img/Fig-10.31.jpg)

    **图 10.31：** Azure TSI 配置 – 温存储（默认）

11.  已配置温存储为 20 天

    ![](img/Fig-10.32.jpg)

    **图 10.32：** Azure TSI 配置 – 温存储（20 天）



#### 为 TSI 配置 `事件源`

事件源是向您的 Time Series Insights 环境馈送数据的 IoT Hub 或 Event Hub。

1.  源类型：IoT/Event
2.  名称
3.  IoT/Event Hub 名称
4.  IoT/Event 访问策略名称
5.  IoT/Event 消费者组
6.  启动选项和时间戳![](img/Fig-10.33.jpg)

**图 10.33：** Azure TSI 配置 – 事件源（默认设置）

#### 为 TSI 配置 `事件源`

事件源是向您的 Time Series Insights 环境馈送数据的 IoT Hub 或 Event Hub。

1.  源类型：IoT Hub
2.  名称：`testtsidemo`
3.  IoT/Event Hub 名称：`tsidemo`
4.  IoT/Event 访问策略名称：`Device`
5.  IoT/Event 消费者组：`$Default`
6.  启动选项和时间戳：适当![](img/Fig-10.34.jpg)

**图 10.34：** Azure TSI 配置 – 事件源（IoT Hub 名称及其他详细信息）

#### 点击 `Review + Create` 按钮

![](img/Fig-10.35.jpg)

**图 10.35：** Azure TSI 配置 – 已完成

#### 点击 `Review + Create` 按钮后

门户将审核配置并提交部署。

![](img/Fig-10.36.jpg)

**图 10.36：** Azure TSI 配置 – 审核与部署初始化

#### `部署正在进行中`

![](img/Fig-10.37.jpg)

**图 10.37：** Azure TSI 配置 – 审核完成且部署进行中

#### 部署完成

![](img/Fig-10.38.jpg)

**图 10.38：** Azure TSI 配置 – 审核与部署完成

#### Azure TSI 环境已就绪

![](img/Fig-10.39.jpg)

**图 10.39：** Azure TSI (tsidemo) 已准备就绪

#### Azure TSI 环境配置检查

![](img/Fig-10.40.jpg)

**图 10.40：** Azure TSI (tsidemo) 配置检查

### 探索 Azure TSI Explorer

Azure TSI 是一个完全托管的环境，用于即时探索和分析数十亿的 IoT 和事件数据。

Azure TSI Explorer 包含以下七个元素：

*   **环境面板**：用于显示所有 Azure TSI 环境。
*   **导航栏**：帮助我们在“模型”和“分析”页面之间切换。
*   **层次结构树和搜索面板**：帮助我们选择和搜索要映射的特定数据元素。
*   **时间序列井**：显示当前选定的数据元素。
*   **图表面板**：显示当前工作图表。
*   **时间线**：帮助我们修改数据元素和图表的工作周期。
*   **应用栏**：提供用户管理选项，并允许我们更改它们和设置。

![](img/Fig-10.41.jpg)

**图 10.41：** Azure TSI Explorer

*图 10.42* 展示了在 Azure TSI Explorer 环境中准备的各种可视化效果。

![](img/Fig-10.42.jpg)

**图 10.42：** Azure TSI Explorer – 各种可视化效果

Azure TSI Gen2 提供以下面板，用于选择构建可视化效果的时间段。

![](img/Fig-10.43.jpg)

**图 10.43：** Azure TSI Explorer – 面板

借助 Azure TSI Explorer，我们能够从 Azure IoT Hub 和 Azure Event Hub 接收的数据构建各种可视化图表。

使用 C# 从 Azure TSI 环境查询数据，请参阅 Microsoft 链接：[`learn.microsoft.com/en-us/azure/time-series-insights/time-series-insights-update-query-data-csharp`](https://learn.microsoft.com/en-us/azure/time-series-insights/time-series-insights-update-query-data-csharp)

### 结论

在本章中，我们详细探讨了 Azure Time Series Insights (TSI) 及其在行业中的重要性，以及它如何紧凑而便捷地处理来自 IoT 和基于事件的应用程序的数据。我们探索了如何为各种数据分析功能（特别是时间序列分析）配置 Azure TSI Gen2 以进行分析服务。

我们分别讨论了 Azure TSI 的组件及其在集成、存储、数据可视化和查询服务方面的主要工作。

我们研究了 Azure TSI 的能力，并从快速入门和试用、近实时洞察分析、创新自定义解决方案和可扩展性等方面广泛受益。

我们通过清晰的图示和深入阐述冷存储和暖存储，理解了 Azure TSI 数据存储的工作原理及其类别。

我们从行业角度讨论了 Azure TSI 实施的端到端高级架构。

我们详细介绍了如何创建 Azure IoT Hub 实例和 Azure TSI Gen2 环境、集成它们以及探索 Azure TSI Explorer 的步骤。

本章将从时间序列分析的角度，提供对 Azure TSI 及其架构优势和能力的扎实理解。

在下一章中，我们将讨论 **Amazon Forecast** 服务及其重要性。我们将探索 Amazon Forecast 的功能和能力，以及它如何在时间序列预测领域提供帮助。我们还将重点关注 Amazon Forecast 的最佳实践。

### 要点回顾

在本章中，记住以下几点很重要，它们将在本书中随时用到：

*   Azure TSI Gen2 是专为工业物联网 (IIoT) 部署设计的分析服务。
*   Azure TSI 提供了一套强大的 API，用于从车间应用程序中提取明确的工业制造数据，以与当前工作流集成，从而演示各种数据分析功能，特别是时间序列分析。
*   Azure TSI 收集和存储数据并进行处理，然后查询并构建不同规模级别的 IoT 数据的各种可视化效果。
*   Azure TSI 的主要组件如下：
    *   集成
    *   存储
    *   数据可视化
    *   查询服务
*   Azure TSI – 能力
    *   快速入门和试用
    *   近实时洞察分析
    *   创新自定义解决方案
    *   可扩展性
*   在 Azure TSI 中，数据默认存储在 SSD 存储模型上，并使用 Data Lake Storage Gen2，具有更快的数据检索和高效的 400 天数据保留策略，支持历史数据查询长达 400 天。
    *   冷存储
    *   暖存储（7-31 天）
*   Azure TSI - 高级架构包含以下模块：
    *   数据源
    *   Azure IoT Hub 和 Azure Event Hub
    *   Azure Time Series Insights
    *   Power BI
    *   Azure Databricks 和机器学习
    *   仪表板
*   Azure TSI 服务的优势：
    *   简化架构并降低成本
    *   缩短数据收集、准备、聚合和实时分析支持的过程。
    *   提供便捷的可视化功能
    *   通过强大的 API 暴露数据
    *   避免高昂的停机时间

# 第 11 章

## AWS Forecast

### 简介



在上一章中，我们详细探讨了 Microsoft Azure 时间序列洞察组件及其重要性。我们了解了 Azure TSI 如何作为一项完全托管的分析、存储和可视化服务，用于处理来自物联网的近实时数据，以及如何在云环境中对其进行扩展以实现行业效益。我们进一步讨论了面向工业物联网的 Azure 时间序列洞察第二代（Gen2）及其在各行业的应用。本章还涵盖了使用 Azure 时间序列洞察进行数据探索和视觉异常检测。在本章末尾，我们学习了规划和准备 Azure 时间序列洞察第二代环境的最佳实践。我们还比较了第一代（Gen1）和第二代（Gen2），并探讨了一系列功能、主要优势和关键任务。

本章将帮助读者理解 Amazon Forecast 及其重要性。我们将了解 Amazon Forecast 的工作原理，研究其功能特性，并探索如何使用 Amazon Forecast 进行时间序列预测。我们将学习为 Amazon Forecast 设置权限。我们将逐步讲解在 Amazon Forecast 中进行数据导入、构建、评估和清理的过程。本章还将讨论 Amazon Forecast 的算法及其最佳实践。最后，我们将为 Amazon Forecast 准备和清理数据。

### 结构

在本章中，我们将讨论以下主题：

*   理解 Amazon Forecast

*   Amazon Forecast 的工作原理

*   Amazon Forecast 的主要功能

*   设置 Amazon Forecast

*   Amazon Forecast 算法

*   最佳实践

### 先决条件

关于本章，我们假设读者已经了解 Azure 和 AWS 等云环境，因为*第 10 章，Azure 时间序列洞察*和*第 11 章，AWS Forecast*侧重于基于时间序列的组件。让我们详细讨论它们。

### 理解 Amazon Forecast 服务 (AFS)

在我们之前的所有章节中，我们讨论了许多预测技术，准确性对于做出任何商业决策都至关重要，最终它有助于我们发展业务。即使我们有特定的服务可以帮助我们以最小的努力实现目标，那也可能为我们节省额外的成本和时间。这是 AWS 实施 Amazon Forecast 专门用于时间序列分析和预测的重要策略之一。

从高层次的理解来看，Amazon Forecast 在内部使用机器学习算法和一系列流程来帮助我们预测未来的业务结果，例如买家、卖家、资源计划、市场上的产品需求以及整体财务表现。在内部，它检测模式并为未来的各个方面做出预测，包括趋势、季节性、客户扩展以及在市场中获取新客户。

Amazon Forecast 是一项完全托管的服务，它构建了一种方式，利用统计和机器学习算法处理历史和近实时数据，无需任何机器学习经验即可提供相当准确的时间序列预测。

如前所述，*第 4 章：各行业的时间序列分析和预测机会*中包含许多用例，包括银行、金融、物流、零售和医疗保健。您也可以使用预测来预测特定领域的指标。

Amazon Forecast 服务包含多种统计算法，例如指数平滑、ARMA、ARIMA 和非参数时间序列（NPTS），以及来自“深度学习”算法家族的 DeepAR+ 和 CNN-QR（CNN 的分位数回归版本）。

### Amazon Forecast 服务的工作流程

Amazon Forecast 的工作流程通常类似于机器学习工作流程，并包含多个阶段，如*图 11.1*所示：

![图 11.1](img/Figure-11.1.jpg)

**图 11.1：** Amazon Forecast 的工作流程

*图 11.2* 展示了使用 AWS 组件进行 Amazon 预测的高级架构：

![图 11.2](img/Figure-11.2.jpg)

**图 11.2：** 使用 AWS 组件进行 Amazon 预测的高级架构

### 数据准备

所有数据分析和机器学习数据准备都属于阶段 -1。即使在 Amazon Forecast 工作流程中，当您准备时间序列数据集时，数据准备也是一项主要任务。这是一个耗时的过程，因为高质量的时间序列是预测准确性的关键体现。

在 AFS 中，输入数据集合称为 `Dataset Groups`，这是一个用于组织您的输入数据集、预测器和预测的逻辑容器。此容器用于训练您的预测模型，称为 `Predictors`。

每个 `Dataset Group` 最多可以包含四个或少于四个数据集，如下所示：

*   目标时间序列数据集

*   相关时间序列数据集（可选）

*   项目元数据数据集（可选）

*   特征化数据集（可选）

![图 11.3](img/Figure-11.3.jpg)

**图 11.3：** Amazon Forecast – 数据集组

**目标时间序列数据集：** 此数据集是历史时间序列数据输入，包括目标特征、关键观察、事件和时间戳。此数据集是必需的，因为它指示了我们需要预测的目标字段。*图 11.4* 显示了我们用于此目的的目标时间序列数据集的示例数据集。

![图 11.4](img/Figure-11.4.jpg)

**图 11.4：** 数据集组 - 目标时间序列数据集

**相关时间序列数据集（可选）：** 此数据集包含未包含在目标时间序列数据集中的额外时间序列数据，这些数据可能会提高我们最终预测器的准确性。以下数据集包含相关时间序列数据，还包括额外的维度。

![图 11.5](img/Figure-11.5.jpg)

**图 11.5：** 数据集组 - 相关时间序列数据集

**项目元数据数据集（可选）：** 此类型数据集包含数据集中一个或多个数据的分类特征，为目标时间序列数据集中的项目提供有价值的背景信息。数据的值在一段时间内保持不变。如前所述，此类型数据集是可选的，其价值在于为数据集组添加了详细分析。它包含关于目标时间或相关时间序列数据集的元数据信息，作为维度因素。

在我们的案例中，地理边界和地理边界代码充当柴油定价中目标列的元数据。

![图 11.6](img/Figure-11.6.jpg)

**图 11.6：** 数据集组 - 项目元数据数据集

**特征化数据集（可选）：** 这些数据集是基于前面*图 11.6*中提到的位置或地理边界，为每个项目构建的相关时间序列。

Amazon Forecast 提供以下类型的特征化数据集：

*   节假日特征化

    *   基于位置的节假日信息列表

*   天气指数

    *   基于位置的天气信息列表

### 预测的数据集指南

在为 Amazon Forecast 准备数据集时，我们必须遵循标准、最佳实践和指南，以确保数据集导入过程成功，包括以下指南。

**文件格式**

*   支持以下格式：

    *   逗号分隔值（CSV）格式（默认）

    *   Parquet 格式

**文件名**

文件名遵循通常的格式。

*   文件名中必须至少包含一个字母字符。

*   文件名不应仅包含数字。

**文件分区**

*   它不支持对处理数据进行文件分区，特别是 Parquet 文件。

**数据集标题**

*   在处理过程中，建议忽略 CSV 文件中的标题。

*   Parquet 文件的标题是必需的。



值不应使用冒号、制表符、空格或任何其他字符分隔，仅允许使用逗号。

#### 数据集状态

在导入和训练操作之前，数据集的状态必须为 `ACTIVE`。

#### 数据格式与时间戳

Amazon Forecast 服务支持标准时间戳格式 “yyyy-MM-dd”，其中 “HH:mm:ss” 是可选的。例如，`2023-01-02 20:10:00`。

#### 数据集中属性的顺序

**模式定义** 中指示的属性顺序应与您正在导入的输入文件中的列顺序相匹配。适用于 CSV 和 Parquet 文件。

![](img/Figure-11.7.jpg)

**图 11.7：** 数据集中属性的顺序

## 数据集更新

在 Amazon Forecast 的“完全和增量”数据集更新中，必须根据以下场景处理数据集导入任务：

##### 完全数据集更新

*   首次将数据集导入 Amazon Forecast 时，应始终是完全导入过程，后续导入可以是完全或增量数据集更新过程。
*   一旦执行完全更新，整个数据集将被新导入的数据替换。

##### 增量数据集更新

*   在执行增量过程时，将从当前活动的数据集中读取关键信息，包括时间戳和地理位置等列。不要在此次增量数据集更新中包含所有这些信息。
*   在这两种情况下，我们都必须在 `Forecast API` 中指定导入模式。

#### 数据集中的地理位置信息

当您在数据集中使用“天气指数”时，必须包含地理位置属性，并且建议关联您的时间序列数据集。此属性应在地理位置属性类型中使用模式进行定义。此地理位置将采用以下两种不同格式：

*   邮政编码或 PIN 码 – 取决于具体国家
*   纬度和经度 - 十进制格式的纬度和经度

![](img/Figure-11.8.jpg)

**图 11.8：** Amazon Forecast – 数据集指南

#### 数据质量

数据质量在数据科学和机器学习中起着至关重要的作用，因为它会影响预测和预报的结果。Amazon Forecast 可以在一定程度上帮助我们应对这些挑战。这是一个使用直方图并专门针对时间序列数据集评估以下内容的简单练习。

数据集的密度：如果数据密度较高，则预测更准确，否则预测将是一项具有挑战性的任务。最终，这将帮助我们识别数据点的总体、缺失值和集中度。我们可以通过一个简单的直方图来识别这一点，如 *图 11.9* 所示。

有关数据清理和准备以及 EDA 过程的更多信息，请参阅 *第 2 章：用于时间序列数据分析的 Python*。

![](img/Figure-11.9.jpg)

**图 11.9：** 数据集的密度

#### 导入数据

*图 11.10* 显示了 Amazon Forecast 数据集组：

![](img/Figure-11.10.jpg)

**图 11.10：** Amazon Forecast 数据集组

*图 11.11* 显示了 Amazon Forecast 数据集组及可用的预测域：

![](img/Figure-11.11.jpg)

**图 11.11：** Amazon Forecast 数据集组 – 可用预测域

*图 11.12* 显示了 Amazon Forecast 数据集组配置：

![](img/Figure-11.12.jpg)

**图 11.12：** Amazon Forecast 数据集组 – 配置

*图 11.13* 显示了 Amazon Forecast 数据集详细信息配置：

![](img/Figure-11.13.jpg)

**图 11.13：** Amazon Forecast 数据集详细信息 – 配置

在 Amazon Forecast 中，我们可以使用控制台或 API (`CreateDataset`) 创建数据集组，并提供以下详细信息：

*   频率或间隔
*   时区信息
*   域或自定义域
*   （AF 提供合理的域以简化您的工作）
*   数据集类型
*   地理位置
*   数据集模式（模式构建器或 JSON 模式）

*图 11.14* 显示了 Amazon Forecast 数据集导入详细信息：配置：

![](img/Figure-11.14.jpg)

**图 11.14：** Amazon Forecast 数据集导入详细信息 – 配置

*图 11.15* 显示了 Amazon Forecast 数据集模式配置：

![](img/Figure-11.15.jpg)

**图 11.15：** 数据集模式（模式构建器或 JSON 模式）

*图 11.16* 显示了 Amazon Forecast 数据集模式构建器：

![](img/Figure-11.16.jpg)

**图 11.16：** 数据集模式（模式构建器）

*图 11.17* 显示了 Amazon Forecast 数据集 JSON 模式：

![](img/Figure-11.17.jpg)

**图 11.17：** 数据集模式（JSON 模式）

#### 训练数据

导入时间序列数据集后，数据将在 Amazon Forecast 中进行训练，在 Amazon Forecast 工作流过程中训练数据的过程称为“预测器”。此预测器用于生成预测。默认情况下，Amazon Forecast 可以通过将最佳算法组合应用于每个时间序列数据集，以最高的准确度创建预测器。

我们需要配置以下值：

*   数据集组及目标时间序列数据集
*   预测频率，包括每小时、每天、每周和 `HH:mm:ss`
*   预测范围指定预测长度

![](img/Figure-11.18.jpg)

**图 11.18：** 预测器配置

自动预测器和可选设置如 *图 11.19* 所示：

![](img/Figure-11.19.jpg)

**图 11.19：** 预测器配置 – 自动预测器和可选设置

#### 预测创建与选择

根据数据组中目标时间序列数据集的数量，在此过程中将在预测组下创建相应数量的预测。

我们需要配置以下值：

*   预测名称
*   预测器名称（在前面的步骤中配置）
*   预测类型
    *   我们可以配置最多 5 个分位数值，范围从 `.01` 到 `.99`
    *   我们可以在配置中提供 “mean” 作为预测类型
    *   默认情况下，预测值为 `.10`、`.50` 和 `.90` 分位数

![](img/Figure-11.20.jpg)

**图 11.20：** 预测配置

*图 11.21* 显示了预测输出及范围 `.10` 到 `.95`：

![](img/Figure-11.21.jpg)

**图 11.21：** 预测输出

#### 获取预测

Amazon Forecast 帮助我们通过简单的配置查看和分析上一步生成的预测，如 *图 11.21* 所示。通过提供目标预测、开始日期、结束日期以及针对哪一列，点击“获取预测”按钮将获取配置值的预测，如 *图 11.22* 所示：

![](img/Figure-11.22.jpg)

**图 11.22：** 获取预测 – 查看和分析生成的预测

*图 11.23* 显示了检索到的预测可视化：

![](img/Figure-11.23.jpg)

**图 11.23：** 获取预测 – 查看和分析生成的预测

#### Amazon Forecast 的编排

我们已经讨论了端到端的 Amazon Forecast 工作流。关于此服务，多个任务在内部完美编排，因此我们无需规划和处理这些任务列表。*图 11.24* 显示了各个阶段：

![](img/Figure-11.24.jpg)

**图 11.24：** Amazon Forecast 的编排

**Amazon Forecast 的优势：**



*   它使用机器学习算法来学习每个项目，同时也为分析中考虑的每个项目使用最佳的算法集成。

*   此服务会为导入的数据自动构建最优模型。

*   它支持可解释性，并为此生成报告，这将是理解预测受影响评级的额外优势。

*   工作流可通过 AWS 控制台或 Amazon Forecast API 访问。

*   它通过 `AutoPredictor` 功能，为每个数据集中的每个时间序列应用最佳技术，从而创建更准确的预测。

*   基础设施管理挑战由 Amazon 处理，这是一项完全托管的服务。

### 结论

在本章中，我们详细讨论了 Amazon Forecast 工作流及其在行业中的重要配置细节，以及它如何紧凑且便捷地处理时间序列数据集。

我们探讨了 Amazon Forecast 工作流如何为分析服务的各个阶段进行配置，并附有清晰的示意图和详细的说明。

我们讨论了数据准备过程和最佳实践，以及 Amazon Forecast 如何在内部协调多个阶段的概述。

我们精确地研究了数据分组和 Amazon Forecast 的优势。我们理解了关于 Forecast 数据集指南的每一个细节。

我们详细介绍了如何进行数据准备、导入数据、训练数据、创建预测、选择过程以及检索预测的步骤。

### 需要记住的要点

在本章中，重要的是要记住一些在整个本书中都会派上用场的要点：

*   Amazon Forecast 是一项完全托管的服务，因此基础设施管理挑战由 Amazon 自身处理。

*   Amazon Forecast 工作流易于配置，并将内部处理大多数任务。

*   数据准备过程和遵循的最佳实践，以预测准确的预测结果

*   工作流的每个阶段都非常重要且易于实现

    *   数据准备

    *   导入数据

    *   训练数据

    *   创建预测和选择过程

    *   检索预测

*   Amazon Forecast 的优势

    *   完全托管的服务

    *   通过以下方式轻松访问

        *   AWS 控制台

        *   Amazon Forecast API

    *   它通过 `AutoPredictor` 功能促进预测

# 索引

符号

二阶指数平滑技术 235

A

绝对误差

计算 244-246

激活函数

关于 315

工作原理 315, 316

高级分析 56

备择假设 159

Amazon Forecast 数据集

关于 402

数据格式和时间戳 403

数据集属性顺序 403

数据集地理位置信息 404

数据集标题 403

数据集状态 403

数据集更新 404

文件格式 403

文件名 403

文件分区 403

Amazon Forecast 服务 (AFS)

关于 398

数据导入 406-409

数据准备 399

数据训练 409, 410

创建预测 410, 411

检索预测 411, 412

选择预测 410, 411

编排 413

编排优势 413

工作流 399

方差分析 (ANOVA) 检验 163, 165

人工神经网络 (ANN) 320

架构 321

反向传播 322

前馈传播 321

隐藏层 321

输入层 321

输出层 321

增广迪基-福勒 (ADF)

关于 107-110

观察 110

增广迪基-福勒 (ADF) 检验 267, 269

自相关 185

自相关函数 (ACF) 123, 124

AutoPredictor 功能 413

自回归 (AR) 模型

关于 185, 199

优势 186

实现 186-192

局限性 186

p 值分析 192-194

测试图，与预测对比 201, 202

使用 Python 195-198

自回归积分滑动平均 (ARIMA)

关于 219, 220

预测过程工作流 224

使用 Python 实现 220-224

模型适用性 225

时间序列分析 224

自回归滑动平均 (ARMA) 模型 218, 219

平均池化 341

Azure IoT 中心实例

创建 375-383

Azure 时间序列洞察 (Azure-TSI)

功能 370, 371

数据存储，探索 371-373

高级架构 373, 374

服务优势 374, 375

Azure 时间序列洞察 (Azure-TSI) 组件

关于 368

数据集成 368

数据存储 368

数据可视化 369

查询服务 369

Azure 时间序列洞察 (Azure-TSI) 第一代

组件 369

Azure 时间序列洞察 (Azure-TSI) 第二代

组件 367-370

环境，创建 383-391

Azure 时间序列模型

关于 368

功能 368

Azure TSI 资源管理器

元素 392

探索 392-394

B

通过时间的反向传播 (BPTT) 354

双变量分析

关于 92

条形图 93

箱线图 93

散点图 94

小提琴图 94

Box-Cox 变换 172, 176

箱线图 154

C

分类数据

连续数据 25

名义数据 25

有序数据 25

处理 25

分类列

处理 77

集中趋势度量 152

特征，时间序列数据

季节性 104

平稳性 103

趋势 104

云标题转换 78, 79

组件，时间序列数据

偏自相关函数 (PACF) 124

增广迪基-福勒 (ADF) 107-110

自相关函数 (ACF) 123, 124




## Kwiatkowski-Phillips-Schmidt-Shin (KPSS) 检验 111

### 非平稳数据，转换为平稳数据 112, 113

### 平稳性，与非平稳性 105-107

## 置信区间

### 关于 165

### 评估 166

### t-区间 165

### z-区间 165

## 卷积神经网络 (CNN)

### 关于 338

### 卷积层 339

## 全连接层 342

### 池化层 340

### 立方根 121-123

## 累积移动平均 (CMA)

### 关于 202, 212, 213

### 使用 Python 实现 214

## D

## 数据分析

### 关于 54-56

### 优势 55

### 数据分析 56, 57

## 数据清洗与准备

### 关于 64

### 重复数据，处理 65

### 缺失数据，处理 65

## DataFrame

### 关于 12, 13

### 构建 13

### 合并 18

### 连接 19

### 连接操作 20

### 连接操作，使用键选项 20

### 定义 22

### 全外连接 23

## groupby 功能 16

## iMELT 功能 18

### 内连接 24

### 连接 24

### 左外连接 23

### 合并 21, 22

### Pivot 功能 18

### 重塑 14

### 右外连接 23

### 简单连接 23

### stack 功能 17

### 转置功能 16

### unstack 功能 17

## 数据生命周期管理 (DLM)

### 关于 61

### 可操作信息 63

### 数据获取 62

### 数据收集 62

### 数据摄入 62

### 数据存储 62

### 数据转换 62

## 数据准备，Amazon Forecast 服务 (AFS)

### 关于 399

### 数据质量 405

### 数据修复 63, 64

## 数据集组

### 关于 400

## 特征化数据集 402

### 项目元数据数据集 402

### 相关时间序列数据集 401

### 目标时间序列数据集 400

## 数据集更新

## 完整数据集更新 404

### 增量数据集更新 404

## 数据转换

### 关于 78

### 云表头转换 78, 79

### 异常值，查找 81, 83

### 字符串转换 79

## 数据类型转换

### 关于 30

## 显式类型转换 30

## 隐式类型转换 30, 31

### 在 Python 中 30

## 数据整理 64

## 日期和时间数据

### 关于 27

### 格式 28

### Python datetime 类 27

## 深度学习

### 关于 313, 314

### 在时间序列分析中 313

### 描述性统计 150-152

## 双指数平滑 (DES) 方法 234, 235

## 双指数平滑 (DES) 模型

### 使用 Python 实现 241

### 虚拟编码 27

## 虚拟变量 27

## 重复数据

### 移除 73, 74

## Durbin Watson 统计量 (DWS) 276

## E

## 编码 26

## 编码技术

### 虚拟编码 27

### 独热编码 26

## 内生 301

## 误差-趋势-季节性 (ETS)

### 关于 246

### 特征 246, 247

### 使用 Python 实现 248, 252

### 类型 248

## Excel

### 用于实现指数平滑 229-233

### 在指数加权移动平均 (EWMA) 中使用 254, 255

### 在三重指数平滑 (TES) 模型中使用 236-240

## 外生 301

## 显式类型转换 30

## 探索性数据分析 (EDA)

### 关于 89

### 双变量分析 92

### 用于时间序列数据 95, 98

### 单变量分析 89

## 指数线性单元 (ELU) 320

## 指数加权移动平均 (EWMA)

### 关于 253

### 优势 253

### 使用 Python 实现 256, 258

### 局限性 254

### 使用 Excel 254, 255

## 指数移动平均 (EMA)

### 关于 202, 215, 216

### 使用 Python 实现 216, 218

## 指数平滑

### 关于 228

### 优势 228, 229

### 使用 Excel 实现 229-233

### 局限性 229

### 类型 233

## 指数平滑，方法

### 双指数平滑 (DES) 234, 235

### 单指数平滑 (SES) 234

### 三重指数平滑 (TES) 235

## 指数平滑，类型

### 双指数平滑 (DES) 模型，使用 Python 实现 241

### 单指数平滑 (SES) 模型，使用 Python 实现 241, 242

### 三重指数平滑 (TES) 模型，使用 Excel 236-240

## F

## 特征化数据集 402

## 预测指标 176-178

## 格式转换 74

## 分数自回归积分移动平均模型 (FARIMA) 308, 309

### F-检验 162

## 完整数据集更新 404

## 全连接层 342

## G

## groupby 功能 16

## H

## 医疗保健预测

### 关于 139-143

### 优势 132, 143

### 范围 131, 132

### 直方图 155

## Holt-Winters 指数平滑 235

## 假设检验

### 关于 158

### 方差分析 (ANOVA) 检验 163, 165

### F-检验 162

### 单样本 T-检验 158

### T-检验 158

### 双样本 T-检验 159, 160

### 双样本 Z-检验 161

### Z 检验 160

## I

## iMELT 功能 18

## 隐式类型转换 30, 31




增量数据集更新 404

推断统计 156

插值 87

项目元数据集 402

## J

### Jupyter notebook

安装 6-10

### Jupyter Notebook

概述 4

特性 5

## K

### Kwiatkowski-Phillips-Schmidt-Shin (KPSS) 检验

概述 111

观察 112

## L

末次观测值结转 (LOCF) 85

Leaky ReLU 320

线性 87

线性激活函数 316

线性模型 157

逻辑模型 158

对数变换 120, 121

长短期记忆网络 (LSTM) 322

## M

最大池化 340

### 缺失数据

填充 71, 72

过滤 68-70

### 移动平均 (MA) 模型

概述 202

优点 202, 203

实现 203-209

局限性 203

## N

### 朴素预测

概述 178-180

### 神经网络

概述 315

激活函数 315

线性激活函数 316

修正线性单元 (ReLU) 函数 319, 320

Sigmoid 函数 317

Softmax 激活函数 318

Tanh 函数 319

下一次观测值回溯 (NOCB) 86

### 非平稳性

特征 106

与平稳性对比 105

### 非平稳数据

转换为平稳数据 112, 113

### 非平稳数据，处理方法

差分法去趋势 115, 116

去趋势 114

模型拟合法去趋势 117, 118

差分 113

变换 119

原假设 159

### 空值

查找 65-68

### NumPy

概述 32

算术运算 40

数组维度 33

数组元素，切片 35

数组列表，转换 37

数组重塑，查找 36

数组形状，查找 36

数组类型，查找 34

条形图绘制 45

数据类型对象 35

维度 34

特性 32

连接数组 38

线性代数 42

折线图绘制 43

数学函数 40

乘法数组 39

范围数组，创建 39

正弦波形图绘制 44

分割数组 38

统计函数 41

字符串数组，操作 45, 47

元组数组，转换 37

## O

综合检验 163

独热编码 26

### 异常值

查找 81, 83

## P

填充 339

偏自相关函数 (PACF) 124

### Pandas

分类数据，操作 25

DataFrame 12

编码 26

特性 12, 14

Series 12

数据透视功能 18

### 池化技术

平均池化 341

最大池化 340

求和池化 340

### 幂变换

概述 119

对数变换 120, 121

平方根 119

### 预测性维护

概述 132

优点 134

范围 132-134

### 预测性维护与异常检测

概述 143-145

优点 146

预测性定价 137

预测变量 400

### 价格预测

概述 136

优点 131

探索性数据分析与平稳性分析 138, 139

范围 130, 131

类型 136

工作流，创建 137

价格预测 137

p 值分析 192-194

### PyCharm

5

特性 5

### Python

特性 3

文件处理方法 51, 52

文件处理技术 49

用于实现自回归积分移动平均 (ARIMA) 220-224

用于实现累积移动平均 (CMA) 214

用于实现双指数平滑 (DES) 模型 241

用于实现误差-趋势-季节性 (ETS) 248, 252

用于实现指数加权移动平均 (EWMA) 256, 258

用于实现指数移动平均 (EMA) 216, 218

用于实现季节性自回归积分移动平均 (SARIMA) 304, 306

用于实现简单移动平均 (SMA) 211, 212

用于实现单指数平滑 (SES) 模型 241

用于实现向量自回归 (VAR) 模型 263

用于实现带外生回归变量的向量自回归移动平均 (VARMAX) 281-303

用于自回归 (AR) 模型 195-198

Python datetime 类 27

### Python IDE

概述 4

Jupyter Notebook 4

PyCharm 5

科学 Python 开发环境 (Spyder) 5

### Python 库

概述 11

数据类型转换 30

日期和时间数据 27

Pandas 11

Python 编程语言 2

Python 统计库 47, 48

## Q

定量分析 165

## R

### 修正线性单元 (ReLU) 函数

概述 319, 320

指数线性单元 (ELU) 320

Leaky ReLU 320

### 循环神经网络 (RNN)

概述 352, 353

多对多 353

多对一 353

一对多 353

一对一 353

回归分析 157

相关时间序列数据集 401

滚动统计 86

## S

### 科学 Python 开发环境 (Spyder)

概述 5

特性 5

脚本语言 57

季节性自回归积分移动平均 (SARIMA)




## 关于 304

### 使用 Python 实现 304, 306

### 季节性差分 113

### 季节性 104

### 自适应滤波方法 140

### 序列相关性 185

## 序列

### 关于 12, 13

### 构建 13

### Sigmoid 函数 317

## 简单移动平均 (SMA)

### 关于 202, 210

### 使用 Python 实现 211, 212

## 单指数平滑 (SES) 方法 234

## 单指数平滑 (SES) 模型

### 使用 Python 实现 241, 242

### Softmax 激活函数 318

### 固态器件 (SSD) 369

### 样条函数 87

### 堆叠特征 17

## 平稳性

### 关于 103

### 特征 106

### 严平稳性 104

### 与非平稳性对比 105

### 弱平稳性 104

## 统计分析

### 关于 150

### 箱线图 154

### 集中趋势度量 152

### 置信区间 165

### 描述性统计 150-152

### 直方图 155

### 假设检验 158

### 推断统计 156

### 线性模型 157

### 回归分析 157

### 变异性度量 153

## 用于时间序列分析与预测的统计模型

### 关于 184

### 自回归 (AR) 模型 185

### 字符串转换 79

### 求和池化 340

## T

### Tanh 函数 319

### 目标时间序列数据集 400

### 时间 88

## 时间序列分析

### 示例 59

## 时间序列分析与预测 (TSA&F)

### 关于 128

### 优势 128

### 挑战 134, 135

### 类型 129

## 时间序列分析与预测 (TSA&F)，案例研究

### 关于 135

### 医疗保健预测 139-142

### 预测性维护与异常检测 143-145

### 价格预测 136

### 时间序列分析 (TSA) 101, 149, 150

## 时间序列数据

### 关于 57, 58, 95, 102, 103

### 条形图 97

### 箱线图 96

### 特征 103

### 组成部分 103, 105

### 处理 83-85

### 散点图 96

### 小提琴图 97

### 时间序列数据管理 59-61

### 时间序列数据准备 54

## 时间序列模型

### 概述 183

### 时间序列形状 166, 167

### t 区间 165

## 转换

### 立方根 121-123

### 幂变换 119

### 转置特征 16

## 趋势

### 长期趋势 104

### 季节性趋势 104

### 三指数平滑 (TES) 方法 235

## 三指数平滑 (TES) 模型

### 使用 Excel 236-240

## 时间序列分析与预测转换

### 关于 167

### Box-Cox 变换 172, 176

### 立方根 170, 171

### 对数变换 169, 170

### 幂变换 168

### 平方根 168

### 双样本 Z 检验 161

## U

### 统一格式

#### 处理 74-77

## 单变量分析

### 关于 89

### 箱线图 91

### 直方图 90

### 折线图 90

### 散点图 91

### 小提琴图 92

### 解堆叠特征 17

## V

### 变异性度量 153

## 带有外生回归变量的向量自回归移动平均 (VARMAX)

### 关于 280, 301

### 优势 281

### 从 AR 和 MA 方程数学推导 281

### 使用 Python 实现 281-303

### 局限性 281

### 转换过程，求逆 294, 297, 300

## 向量自回归 (VAR) 模型

### 关于 261

### 优势 263

### 从 AR 方程数学推导 262, 263

### 使用 Python 实现 263

### 局限性 263

## 向量自回归 (VAR) 模型，实现

### ADF 检验，重新运行 271, 272

### 使用 ADF 进行数据平稳性检验 267

### 预测，构建 277

### 模型评估 279

### 最优阶数选择过程 274, 275

### 残差序列相关性 (ScoR) 分析 276

### 时间序列数据分析 264-266

### 训练-测试集划分 270

### 应用 VAR 算法 273

## W

### 宽平稳 (WSS) 104

## Z

### z 区间 165

