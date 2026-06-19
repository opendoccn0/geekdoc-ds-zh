
![](img/cover.jpg)

![image](img/cover.jpg)

# 使用 Python 进行数据分析

![](img/line.jpg)

## 介绍 NumPy、Pandas、Matplotlib 以及 Python 编程的核心要素

![](img/line.jpg)

## Rituraj Dixit

![](img/logo.jpg)

[www.bpbonline.com](http://www.bpbonline.com)

版权所有 © 2023 BPB Online

*保留所有权利。*未经出版商事先书面许可，不得以任何形式或任何方式复制、存储于检索系统或传播本书的任何部分，除非在评论文章或评论中嵌入简短引用。

本书的编写已尽一切努力确保所呈现信息的准确性。然而，本书所含信息按“原样”出售，不附带任何明示或暗示的保证。作者、BPB Online 及其经销商和分销商均不对因本书直接或间接造成的任何损害或声称造成的损害负责。

BPB Online 已尽力通过适当使用大写字母提供本书中提及的所有公司和产品的商标信息。然而，BPB Online 无法保证此信息的准确性。

**集团产品经理：** Marianne Conor

**出版产品经理：** Eva Brawn

**高级编辑：** Connell

**内容开发编辑：** Melissa Monroe

**技术编辑：** Anne Stokes

**文字编辑：** Joe Austin

**语言支持编辑：** Justin Baldwin

**项目协调员：** Tyler Horan

**校对员：** Khloe Styles

**索引员：** V. Krishnamurthy

**制作设计师：** Malcolm D'Souza

**市场协调员：** Kristen Kramer

**首次出版：** 2023

由 BPB Online 出版

WeWork, 119 Marylebone Road

London NW1 5PU

**英国 | 阿联酋 | 印度 | 新加坡**

ISBN 978-93-55510-655

**[www.bpbonline.com](http://www.bpbonline.com)**

## 献给

*我挚爱的父母：*

***Indra Dixit 女士***

***Sudesh Kumar Dixit 先生***

*&*

*我的未婚妻**Sachi**和我的**姐妹们***

## 关于作者

**Rituraj Dixit**是一位经验丰富的软件工程师，十多年来一直积极参与 ETL、DWH、大数据、云端数据和数据科学领域的解决方案开发和架构设计。他曾与全球客户合作，成功交付了涉及大数据、数据科学、机器学习、人工智能等前沿技术的项目。

他热衷于分享自己的经验和知识，并在全球范围内培训了新手和专业人士。目前，他在新加坡的 Cognizant Technology Solutions 担任技术主管。

## 关于审稿人

**Vikash Chandra**是一位数据科学家和软件开发人员，拥有在跨领域执行和实施预测分析和机器学习项目的行业经验。擅长处理和调整大量结构化和非结构化数据。他喜欢教授 Python 和数据科学，在大规模项目中利用 Python 的强大功能和卓越性能。

**专长：** 预测建模、预测、机器学习、人工智能、深度学习、数据挖掘、商业分析、文本挖掘、自然语言处理、统计学、SAS、R、Python、TensorFlow。

## 致谢

我要感谢一些人在本书撰写过程中给予的持续支持。首先，我要感谢我的父母不断鼓励我写这本书——没有他们的支持，我永远无法完成它。

我感谢在整个学习过程中支持我的课程和公司。感谢所有直接或间接提供的支持。

特别感谢 BPB Publications 团队，他们非常通融地提供了我完成本书所需的时间，并允许我出版它。

## 前言

数据是当前信息时代的燃料。由于数据的快速增长和收集，数据分析正迅速成为一个热门话题。为了理解数据洞察并发现隐藏的模式，我们需要数据分析师来收集、理解和分析数据，以帮助做出数据驱动的决策。

本书是学生学习数据分析的第一步。本书为 Python 数据分析领域的绝对初学者奠定了基础。由于 Python 是数据分析师和数据科学家的首选语言，本书涵盖了数据分析的基本 Python 工具。本书针对每个主题提供了各种实践示例。本书内容涵盖了核心 Python 编程的基础知识，以及 Python 广泛使用的数据分析库（如 Pandas 和 NumPy）和数据可视化库 matplotlib。它还包括数据分析的基本概念和流程，以及一个实时用例，让你了解如何解决实时数据分析问题。

本书分为**12 章**。它们将涵盖 Python 基础、数据分析以及用于数据分析的 Python 库。以下是各章内容的详细信息。

**第 1 章**涵盖 Python 简介；在本章中，我们将了解 Python 的历史及其演变。同时，学习 Python 的各种特性以及版本 1\. x、2\. x 和 3\. x。我们讨论了 Python 的实时用例。

**第 2 章**涵盖 Python 和其他数据分析库的安装，以设置数据分析环境。

**第 3 章**从 Python 编程构建块开始，例如 Python 中的变量、运算符、数字、字符串、布尔数据类型、列表、元组、集合和字典。所有编程概念都通过实践示例进行了解释。

**第 4 章**将探讨另一个重要的编程结构，如何在 Python 中编写条件语句。在本章中，我们将学习如何使用 if…else、elif 和嵌套 if 在 Python 中编写条件指令。所有编程概念都通过实践示例进行了解释。

**第 5 章**涵盖 Python 中循环的概念。本章对 while 循环、for 循环和嵌套循环进行了详细解释，并提供了适当的实践示例。

**第 6 章**将包含关于 Python 中函数和模块的内容。它解释了如何在 Python 中编写函数以及如何使用它们。此外，本章还包含关于 Python 模块和其他函数式编程基本概念的信息，如 lambda 函数、map()、reduce()和 filter()函数。

**第 7 章**将涵盖如何在 Python 中处理文件 I/O。如何以各种模式读写外部文件以及将数据保存到文件。所有概念都通过实践示例进行了解释。

**第 8 章**涵盖数据分析基本概念的介绍。本章讨论了数据分析的概念、为什么我们需要它以及执行数据分析任务所涉及的步骤。本章涵盖了我们理解实时数据分析问题和解决数据分析问题步骤所需的所有基本基础。

**第 9 章**涵盖 Pandas 库的介绍，这是一个著名且广泛使用的数据分析库。本章详细解释了该库提供的功能和方法，并提供了丰富的实践示例。

**第 10 章**涵盖 NumPy 库的介绍，这是一个著名且广泛使用的数值数据分析库。本章详细解释了该库提供的功能和方法，并提供了丰富的实践示例。




**第 11 章** 介绍了 Matplotlib 库，这是一个著名且广泛使用的数据可视化库。数据可视化是数据分析过程中至关重要的一部分；始终重要的是，要用合适的可视化图表或图形来呈现数据分析结果或摘要。本章详细解释了该库提供的功能和方法，并提供了各种类型图表绘制的丰富实践示例。

**第 12 章** 包含一个使用给定数据集的数据分析用例。本章解释了一个数据分析问题陈述，并执行了一个端到端的数据分析任务，通过逐步解释来回答问题陈述中提到的问题，以便学习者能够清晰地理解如何实时分析数据。

## 彩色图片

请通过以下链接下载本书的

***彩色图片***：

## [`rebrand.ly/1xbft5b`](https://rebrand.ly/1xbft5b)

我们从丰富的书籍和视频目录中提供了代码包，可在 **[`github.com/bpbpublications`](https://github.com/bpbpublications)** 获取。请查看！

## 勘误

我们在 BPB Publications 对工作感到无比自豪，并遵循最佳实践以确保内容的准确性，为订阅者提供沉浸式的阅读体验。我们的读者是我们的镜子，我们利用他们的反馈来反思并改进在出版过程中可能出现的任何人为错误。为了让我们保持质量并帮助我们联系到可能因任何不可预见的错误而遇到困难的任何读者，请写信给我们：

**errata@bpbonline.com**

BPB Publications 大家庭非常感谢您的支持、建议和反馈。

您知道吗？BPB 提供每本出版书籍的电子书版本，提供 PDF 和 ePub 文件？您可以在 **[www.bpbonline.com](http://www.bpbonline.com)** 升级到电子书版本，作为纸质书客户，您有权享受电子书副本的折扣。请通过以下方式联系我们：**business@bpbonline.com** 了解更多信息。

在 **[www.bpbonline.com](http://www.bpbonline.com)**，您还可以阅读一系列免费技术文章，注册各种免费通讯，并接收 BPB 书籍和电子书的独家折扣和优惠。

## 盗版

如果您在互联网上以任何形式发现我们作品的任何非法副本，如果您能向我们提供位置地址或网站名称，我们将不胜感激。请通过 **business@bpbonline.com** 联系我们，并附上该材料的链接。

## 如果您有兴趣成为作者

如果您在某个主题上有专业知识，并且有兴趣撰写或参与一本书，请访问 [**www.bpbonline.com**。](http://www.bpbonline.com/) 我们已经与成千上万的开发者和技术专业人士合作，就像您一样，帮助他们与全球技术社区分享他们的见解。您可以提交一般申请，申请我们正在招募作者的特定热门主题，或者提交您自己的想法。

## 评论

请留下评论。一旦您阅读并使用了这本书，为什么不留下评论在您购买它的网站上？潜在的读者可以看到并使用您的公正意见来做出购买决定。我们 BPB 可以了解您对我们产品的看法，我们的作者可以看到您对他们书籍的反馈。谢谢！

有关 BPB 的更多信息，请访问 [**www.bpbonline.com**。](http://www.bpbonline.com/)

# 第 1 章

## Python 简介

如今，Python 在开发者中越来越受到关注，尤其是数据科学家、数据分析师和 AI/ML 从业者。在本章中，我们将讨论 Python 的历史、发展和特点，正是这些特点使其成为当今最受欢迎的编程语言之一。

根据最新的 **TIOBE 编程社区指数** (**[`www.tiobe.com/tiobe-index/`](https://www.tiobe.com/tiobe-index/)**)，Python 在 2022 年最受欢迎的编程语言中排名第一。

### 结构

在本章中，我们将讨论以下主题：

*   Python 简史

*   Python 的不同版本

*   Python 的特点

*   Python 的用例

### 目标

学习本章后，您应该能够：

*   获取有关 Python 创建者的信息

*   获取有关 Python 发展的信息

*   讨论 Python 的特点和用例

### Python 简史

Python 是一种通用的高级编程语言；它支持过程式、面向对象和函数式编程范式。

Python 由 *Guido van Rossum* 在 1980 年代末在荷兰的 **Centrum Wiskunde & Informatica** (**CWI**) 构思，作为 ABC 语言的后继者。Python 最初于 1991 年发布。

Python 以 BBC 电视节目 *Monty Python's Flying Circus* 命名，因为 Guido 非常喜欢这个节目。

### Python 版本

Python 1.0 版本于 1994 年发布；2000 年，推出了 Python 2.0，而 Python 3.0（也称为“Python 3000”或“Py3K”）于 2008 年发布。现在行业中的大多数项目都使用 Python 3.x。对于本书，我们使用 Python 3.8：

| **Python 版本** | **发布日期** |
| --- | --- |
| **0.9** | 1991 年 2 月 20 日 |
| **1** | 1994 年 1 月 26 日 |
| **1.1** | 1994 年 10 月 11 日 |
| **1.2** | 1995 年 4 月 13 日 |
| **1.3** | 1995 年 10 月 13 日 |
| **1.4** | 1996 年 10 月 25 日 |
| **1.5** | 1998 年 1 月 3 日 |
| **1.6** | 2000 年 9 月 5 日 |
| **2** | 2000 年 10 月 16 日 |
| **2.1** | 2001 年 4 月 15 日 |
| **2.2** | 2001 年 12 月 21 日 |
| **2.3** | 2003 年 6 月 29 日 |
| **2.4** | 2004 年 11 月 30 日 |
| **2.5** | 2006 年 9 月 19 日 |
| **2.6** | 2008 年 10 月 1 日 |
| **2.7** | 2010 年 7 月 3 日 |
| **3** | 2008 年 12 月 3 日 |
| **3.1** | 2009 年 6 月 27 日 |
| **3.2** | 2011 年 2 月 20 日 |
| **3.3** | 2012 年 9 月 29 日 |
| **3.4** | 2014 年 3 月 16 日 |
| **3.5** | 2015 年 9 月 13 日 |
| **3.6** | 2016 年 12 月 23 日 |
| **3.7** | 2018 年 6 月 27 日 |
| **3.8** | 2019 年 10 月 14 日 |
| **3.9** | 2020 年 10 月 5 日 |
| **3.10** | 2021 年 10 月 4 日 |

**表 1.1：** Python 的不同版本（来源：[`en.wikipedia.org`](https://en.wikipedia.org)）

**注意：Python 2 的官方支持已于 2020 年 1 月结束。**

### Python 的特点

在这里，我们将看到 Python 的各种属性/特点，这些特点使 Python 在所有其他编程语言中更受欢迎。

#### 通用性

一种可以开发各种领域应用程序，不限于特定使用区域的编程语言，被称为通用编程语言。Python 是一种通用编程语言，因为我们可以开发 Web 应用程序、桌面应用程序、科学应用程序、数据分析、AI/ML 应用程序以及各种领域的许多其他应用程序。

#### 解释型

Python 是一种解释型编程语言，这意味着它逐行执行代码。

#### 高级语言

Python 是一种高级编程语言，类似于 C、C++ 和 Java。高级编程语言对人类来说更具可读性且更容易理解，因为它抽象了机器语言，而机器语言更接近机器，人类可读性较低。

#### 多范式

Python 编程语言支持多种编程范式；这使得 Python 在开发复杂问题的解决方案时更加强大和灵活。Python 支持过程式编程，但它也具有面向对象编程、函数式编程和面向方面编程的特性。

#### 开源

Python 是开源的，并拥有优秀的开发者社区支持。它拥有由 Python 社区开发的丰富的标准库列表，支持快速开发。

#### 可移植性





Python 是一种可移植的编程语言；可移植意味着我们可以在多个平台上执行相同的代码，而无需对代码进行任何更改。如果我们在 Mac 机器上编写了任何代码，并希望在 Windows 计算机上运行它，我们可以直接执行，无需更改任何代码。

#### 可扩展性

Python 提供了接口，允许使用其他编程语言（如 C、C++ 等）来扩展 Python 代码。在 Python 中，许多库和模块都是使用 C 和 C++ 构建的。

#### 可嵌入/集成性

与可扩展性不同，可嵌入性意味着我们可以从其他编程语言调用 Python 代码，这意味着我们可以轻松地将 Python 与其他编程语言集成。

#### 交互性

交互式 Python Shell 模式提供了**读取、求值、打印和循环**（**REPL**）功能，为用户提供即时的交互式反馈。这是使 Python 在数据分析师和数据科学家中更受欢迎的功能之一。

REPL 过程中的步骤如下：

*   **读取**：获取用户输入。

*   **求值**：评估输入。

*   **打印**：向用户显示输出。

*   **循环**：重复。

由于这个 REPL 功能，Python 中的原型设计比其他编程语言（如 C、C++ 和 Java）更容易。

#### 动态类型

Python 是一种动态类型的编程语言，不同于 C、C++ 和 Java。类型检查在运行时进行的编程语言被称为动态类型语言。

**垃圾回收**：Python 自动处理内存的分配和释放。程序员不需要像在 C 和 C++ 中那样在 Python 中分配或释放内存。

#### Python 用例

Python 是当今发展最快、最受欢迎的编程语言之一。Python 的应用范围从日常手动工作的自动化到人工智能实现。在本章的这一部分，我们将讨论 Python 如何用于解决我们的业务问题以及 Python 的应用。

##### 自动化

在自动化方面，Python 被广泛用于编写自动化脚本、实用程序和工具。例如，在自动化测试中，开发人员使用各种 Python 框架。

##### 网页抓取

从网页收集大量数据或信息是一项繁琐且手动的任务，但 Python 拥有各种高效的库，如 Beautiful Soup、Scrapy 等，用于网页抓取。

##### 医疗保健

先进的机器学习解决方案被用于医疗诊断系统和疾病预后预测。开发的系统能够通过分析 MRI 和 CT 扫描图像来诊断疾病。

##### 金融与银行

金融和银行领域广泛使用 Python 来分析和可视化金融数据集。使用 Python 开发了用于风险管理和欺诈检测的应用程序，然后被许多银行机构使用。

**天气预报**：我们可以通过分析天气传感器数据并应用机器学习来预报或预测天气状况。

## 数据分析

数据分析是 Python 最著名的用例之一，我们在 Python 中有许多强大的工具和库用于数据分析和数据解释，使用各种可视化方法。`Pandas`、`NumPy`、`Matplotlib`、seaborn 等更多库可用于数据分析和数据可视化。我们可以使用 Python 分析数据的多维特性，并探索新的见解。我们将在本书中重点关注这个用例。

##### AI/ML

人工智能和机器学习使 Python 更受欢迎；Python 是最适合 AI 和 ML 的编程语言之一。Python 中有许多库，如 `SciPy`、`Scikit-learn`、`PyTorch`、`TensorFlow`、`Keras` 等，可用于 AI 和 ML。

### 结论

在本章中，我们了解到 Python 是一种开源、高级、解释型的编程语言，支持过程式、面向对象和函数式编程范式。它用于开发各种应用程序（脚本、Web 应用程序、桌面 GUI 应用程序、命令行实用程序和工具）。我们了解了 Python 编程语言是如何经过多年发展和演进的。

完成本章后，你可以清楚地了解编程语言的性质以及我们可以在哪里使用它。

在下一章中，我们将学习如何设置和配置 Python 及其开发环境，以学习 Python 和数据分析。

### 问题

1.  什么是 Python，为什么它如此受欢迎？

2.  谁开发了 Python 编程语言？

3.  Python 是否支持面向对象编程？

4.  列出一些我们可以使用 Python 编程的用例。

5.  运行 Python 程序有哪些不同的方式？

6.  Python 编程有哪些特点？

### 要点回顾

*   Python 由 Guido van Rossum 开发，并于 1991 年公开发布。

*   Python 是一种高级、解释型、动态类型的编程语言。

*   Python 是一种多范式编程语言。

*   由于交互式 REPL，使用 Python 进行原型设计很容易。

*   Python 易于学习，但需要时间才能精通。

# 第 2 章

## 开发环境设置

本章将逐步演示如何在 Windows 机器上为数据科学项目安装 Anaconda 包管理器和 Jupyter Notebook，以进行 Python 开发。

与任何其他编程语言一样，我们需要安装 Python 软件；此外，我们还需要安装许多特定于任务的库。对于数据分析和数据科学，Anaconda 项目非常受欢迎，因为它易于安装和使用。

Anaconda 是一个强大的包管理器，包含许多预装的开源核心包（`Pandas`、`NumPy`、`Matplotlib` 等）。我们将在本书中使用 Python 版本 3.8 和 Jupyter Notebook。

### 结构

在本章中，我们将讨论以下主题：

*   Python 开发环境设置

*   安装 Anaconda

*   设置 Jupyter IPython Notebook

*   测试环境

### 目标

学习本章后，你应该能够：

*   在本地机器上设置 Python 开发环境

*   使用 Jupyter Notebook

*   执行 Python 代码以测试安装

### 下载并安装 Anaconda 包

以下是 Anaconda 在 Microsoft Windows 10 机器上的安装步骤。

**步骤 1**：访问 **[`www.anaconda.com/distribution/#download-section`](https://www.anaconda.com/distribution/#download-section)**，你将看到如下屏幕，然后点击 **`Download`** 按钮。

![](img/Figure-2.1.jpg)

**图 2.1：** Anaconda 下载页面

**步骤 2：** 点击下载页面后，它将开始下载安装 exe 文件（`Anaconda3-2021.05-Windows-x86_64.exe`）。

![](img/Figure-2.2.jpg)

**图 2.2：** Anaconda 下载进行中

在上面的截图中，你可以看到 Anaconda exe 的下载已开始。

**步骤 3：** 下载完成后，右键单击安装文件（`Anaconda3-2021.05-Windows-x86_64.exe`）并选择 **`以管理员身份运行`**。

![](img/Figure-2.3.jpg)

**图 2.3：** 运行 exe 以安装 Anaconda

**步骤 4：** 点击 **`Next`** 按钮，如下图所示：

![](img/Figure-2.4.jpg)

**图 2.4：** Anaconda 安装 – 欢迎屏幕

**步骤 5：** 阅读 **`License Agreement`** 后，点击 **`I Agree`** 按钮。

![](img/Figure-2.5.jpg)

**图 2.5：** Anaconda 安装 – 许可协议屏幕




### 第 6 步：选择`Just me`/`All users`单选按钮后，点击`Next`按钮，如下所示。本例中选择的是`All Users`。

![](img/Figure-2.6.jpg)

**图 2.6：** Anaconda 安装 – 安装类型界面

### 第 7 步：现在，指定安装文件夹路径并点击`Next`按钮。

![](img/Figure-2.7.jpg)

**图 2.7：** Anaconda 安装 – 选择安装位置界面

### 第 8 步：现在，勾选两个复选框并点击`Install`按钮。

![](img/Figure-2.8.jpg)

**图 2.8：** Anaconda 安装 – 高级选项界面

### 第 9 步：点击`Install`按钮后，安装将开始。你将看到以下界面；请等待安装完成：

![](img/Figure-2.9.jpg)

**图 2.9：** Anaconda 安装 – 安装进行中界面

![](img/Figure-2.10.jpg)

**图 2.10：** Anaconda 安装 – 显示详细信息的安装进行中界面

### 第 10 步：安装完成后，点击`Next`按钮。

![](img/Figure-2.11.jpg)

**图 2.11：** Anaconda 安装 – 安装完成界面

![](img/Figure-2.12.jpg)

**图 2.12：** Anaconda 安装 – Anaconda 设置界面

### 第 11 步：在新界面上点击`Finish`按钮。至此，Anaconda 已成功安装。

![](img/Figure-2.13.jpg)

**图 2.13：** Anaconda 安装 – 安装结束界面

点击`Finish`按钮后，浏览器会打开一个网页，提供有关 Anaconda 产品的更多信息，你可以忽略它。至此，我们已完成 Anaconda 的安装。现在，是时候测试我们的安装并了解 Python 和 Anaconda 开发环境了。

### 测试安装

完成 Anaconda 安装后，我们将检查 Python 和 Jupyter Notebook 的设置；它们是否成功安装？要验证安装，你需要执行以下步骤：

### 在交互式 shell 中测试 Python

#### 第 1 步：按 `Windows` + `R` 打开运行框，在提示符中输入 `cmd` 后按回车。

![](img/Figure-2.14.jpg)

**图 2.14：** 打开 cmd 窗口

#### 第 2 步：要检查 Python 是否已安装，请在命令提示符中输入 `Python –version` 并按 `Enter`。如果你得到如下截图所示的输出，则表示 Python 已成功安装：

![](img/Figure-2.15.jpg)

**图 2.15：** 检查已安装的 Python 版本

#### 第 3 步：现在，输入 `Python` 并按 `Enter` 以初始化交互式 Python Shell。你将得到如下截图所示的输出：

![](img/Figure-2.16.jpg)

**图 2.16：** 打开 Python 交互式 shell

#### 第 4 步：现在输入 `print(“Data Analysis with Python”)` 并回车以执行此打印指令。如果安装成功，你将得到如下截图所示的输出：

![](img/Figure-2.17.jpg)

**图 2.17：** 使用 Python 交互式 shell 测试 print 函数

#### 第 5 步：要退出交互式 Python Shell，输入 `quit()` 并按 `Enter`。

![](img/Figure-2.18.jpg)

**图 2.18：** 关闭 Python 交互式 shell

现在，我们已经了解了如何使用 Python 交互式 shell 运行 Python 代码。让我们看看如何使用 Jupyter Notebook 来运行 Python 代码。

### 运行和测试 Jupyter Notebook

Jupyter Notebook 是数据科学家和数据分析师中流行的编写和执行 Python 代码的平台。

本章的这一部分将演示如何运行 Jupyter Notebook 以及如何执行 Python 代码。

#### 第 1 步：首先，让我们通过在 cmd 中输入以下命令来创建一个工作目录（一个简单的 Windows 文件夹）：

```
mkdir Data_Analysis_with_python
```

![](img/Figure-2.19.jpg)

**图 2.19：** 创建项目目录

#### 第 2 步：然后，更改目录。

![](img/Figure-2.20.jpg)

**图 2.20：** 将当前目录更改为指定目录

#### 第 3 步：现在，在 cmd 中输入 `Jupyter Notebook` 并按 `Enter`。

![](img/Figure-2.21.jpg)

**图 2.21：** 运行命令以启动 Jupyter Notebook

它将启动本地服务器，你将看到如下所示的 Jupyter Notebook 网页。

![](img/Figure-2.22.jpg)

**图 2.22：** 启动 Jupyter notebook 本地服务器

你将看到如下截图所示的 Jupyter Notebook 网页：

![](img/Figure-2.23.jpg)

**图 2.23：** Jupyter Notebook 主页

#### 第 4 步：点击右上角的新下拉按钮，选择 `Python3`。

![](img/Figure-2.24.jpg)

**图 2.24：** 选择 Python3 并打开新的 notebook 页面

#### 第 5 步：你将看到如下截图所示的页面，其中每一行称为一个单元格。我们可以使用 `File` 菜单中提到的选项来添加和删除单元格。

![](img/Figure-2.25.jpg)

**图 2.25：** 新的 Jupyter notebook 页面

#### 第 6 步：现在，我们将编写并执行 Python 打印指令。首先，将下面给出的 Python 代码写入单元格，要执行它，请按 `Shift`+`Enter`（或使用菜单选项）；它将运行代码，你将得到以下结果：

```
print(“Welcome to Data Analysis with Python Course”)
```

![](img/Figure-2.26.jpg)

**图 2.26：** 在 Notebook 中测试 print 函数

如果你已成功完成前面提到的所有步骤，这意味着你已成功安装了用于 Python 开发的 Anaconda 包。

### 结论

在本章中，我们安装并测试了 Anaconda-Python 开发环境。市场上有许多可用于 Python 开发的 IDE。选择 IDE 完全取决于开发者；这取决于开发者的便利性和选择。通常，大多数数据科学家和分析师在初始开发时使用 Jupyter Notebook。

在下一章中，我们将通过实践编码示例学习 Python 编程的基础知识。

### 问题

1.  什么是 Anaconda？

2.  列出 Anaconda 中一些预装的包/库。

3.  如何检查已安装的 Python 版本？

4.  如何打开 Python 交互式 shell？

5.  什么是 Jupyter Notebook，如何通过 cmd 启动它？

## 第三章：运算符和内置数据类型

在上一章中，我们演示了如何安装和运行 Anaconda 和 Jupyter notebook 来开发和执行 Python 程序。在本章中，我们将学习 Python 中的运算符和内置数据类型。运算符和数据类型是任何编程语言的必要元素。数据类型对于在程序中存储和检索值至关重要。

### 结构

在本章中，我们将讨论以下主题：

*   Python 中的变量

*   Python 中的运算符

*   Python 中的内置数据类型

*   列表

*   元组

*   集合

*   字典

### 目标

学习本章后，你将能够：

*   在 Python 中定义变量

*   在 Python 程序中使用适当的数据类型

*   在 Python 中使用列表、元组、集合和字典

### Python 中的变量？

变量是保留内存位置的名称，该位置存储某个值。

例如：让我们取 `a = 10`。这里，‘a’ 是变量名，等号（`=`）是赋值运算符，10 是值或字面量。因此，通过在 Python 中使用赋值运算符（`=`），我们可以为值保留内存，而无需显式声明它。

### 在 Python 中定义变量名的规则

*   变量名必须以字母或下划线（`_`）开头；不能以数字开头。

*   它只能包含（A-Z、a-z、0-9 和 `_`）。

*   在 Python 中，变量名区分大小写。



### Python 中的运算符

要执行操作，我们需要运算符，它们是操作的功能，而操作数是该操作的输入。例如，`10+6 = 16`；在这个表达式中，`10` 和 `6` 是操作数，`+` 是运算符。

Python 中的各种类型运算符及其在 Python 中的实现如下所示。

#### 算术运算符

算术运算符用于执行加法、减法、乘法、除法等算术运算。下表是 Python 中算术运算符的列表：

| **运算符名称** | **运算符符号** | **描述** | **示例** |
| --- | --- | --- | --- |
| 加法 | `+` | 将两个操作数相加 | `a+b` |
| 减法 | `-` | 用左操作数减去右操作数 | `a-b` |
| 乘法 | `*` | 将两个操作数相乘 | `a*b` |
| 除法或浮点除法 | `/` | 左操作数除以右操作数，结果为浮点值 | `a/b` |
| 整除 | `//` | 左操作数除以右操作数，结果为除法的整数值 | `a//b` |
| 幂运算 | `**` | 将左操作数提升到右操作数的幂次 | `a**b` (`3**2` 表示 3 的 2 次方) |
| 取模 | `%` | 返回左操作数除以右操作数的余数 | `a%b` |

**表 3.1：** Python 中的算术运算符

以下是一些在变量 `a` 和 `b` 上使用算术运算符的代码：

##### 代码示例

```python
a = 10
b = 8

##### 加法 (+)
addition = a + b
print('addition       =>  a + b  =', addition)

##### 减法 (-)
Subtraction = a - b
print('Subtraction    =>  a - b  =', Subtraction)

##### 乘法 (*)
multiplication = a * b
print('Multiplication =>  a * b  =', multiplication)

##### 除法或浮点除法 (/)
division_float = a / b
print('division_float =>  a / b  =', division_float)

##### 整除 (//)
division_floor = a // b
print('division_floor =>  a // b =', division_floor)

##### 取模 (%)
modulus = a % b
print('modulus        =>  a % b  =', modulus)

##### 幂运算 (**)
exponent = a**2
print('exponent       =>  a**2   =', exponent)
```

**输出：**

```
addition       =>  a + b  = 18
Subtraction    =>  a - b  = 2
Multiplication =>  a * b  = 80
division_float =>  a / b  = 1.25
division_floor =>  a // b = 1
modulus        =>  a % b  = 2
exponent       =>  a**2   = 100
```

#### 关系运算符

关系运算符用于检查操作数之间的关系并比较值。根据条件，这些运算符返回 `True` 或 `False` 作为结果。请查看以下列出的 Python 关系运算符：

| **运算符名称** | **运算符符号** | **描述** | **示例** |
| --- | --- | --- | --- |
| 等于 | `==` | 比较左操作数的值是否等于右操作数的值 | `a==b` |
| 不等于 | `!=` | 比较左操作数的值是否不等于右操作数的值 | `a!=b` |
| 小于 | `<` | 比较左操作数的值是否小于右操作数的值 | `a<b` |
| 大于 | `>` | 比较左操作数的值是否大于右操作数的值 | `a>b` |
| 小于或等于 | `<=` | 比较左操作数的值是否小于或等于右操作数的值 | `a<=b` |
| 大于或等于 | `>=` | 比较左操作数的值是否大于或等于右操作数的值 | `a>=b` |

**表 3.2：** Python 中的关系运算符

以下代码展示了在变量 `a` 和 `b` 上使用关系运算符：

**代码示例**

```python
a = 10
b = 8

##### 等于关系 (==)
print("equal to relation => (a==b) is", a==b)

##### 不等于关系 (!=)
print("not equal to relation => (a!=b) is", a!=b)

##### 小于关系 (<)
print("less than relation => (a < b) is", a < b)

##### 大于关系 (>)
print("greater than relation => (a > b) is", a > b)

##### 小于或等于关系 (<=)
print("less than relation => (a <= b) is", a <= b)

##### 大于或等于关系 (>=)
print("greater than relation => (a >= b) is", a >= b)
```

**输出**

```
equal to relation => (a==b) is False
not equal to relation => (a!=b) is True
less than relation => (a < b) is False
greater than relation => (a > b) is True
less than relation => (a <= b) is False
greater than relation => (a >= b) is True
```

#### 赋值运算符

为了给变量赋值，我们使用赋值运算符。以下是 Python 中赋值运算符的列表：

| **运算符名称** | **运算符符号** | **描述** | **示例** |
| --- | --- | --- | --- |
| 赋值 | `=` | 将右操作数的值赋给左操作数 | `a=b` |
| 加法并赋值 | `+=` | 将右操作数的值加到左操作数，并将结果赋给左操作数 | `a+=10` (`a = a+10`) |
| 减法并赋值 | `-=` | 从左操作数中减去右操作数的值，并将结果赋给左操作数 | `a-=10` (`a = a-20`) |
| 乘法并赋值 | `*=` | 将左操作数乘以右操作数的值，并将结果赋给左操作数 | `a*=10` (`a = a*5`) |
| 除法并赋值 | `/=` | 将左操作数除以右操作数的值，并将结果赋给左操作数 | `a/=2` (`a = a/2`) |
| 整除并赋值 | `//=` | 将左操作数整除以右操作数的值，并将结果赋给左操作数 | `a//=9` (`a = a//9`) |
| 取模并赋值 | `%=` | 对左操作数执行以右操作数为模的取模运算，并将结果赋给左操作数 | `a%=3` (`a = a%3`) |
| 幂运算并赋值 | `**=` | 执行操作数的幂运算，并将结果赋给左操作数 | `a**=2` (`a = a**2`) |

**表 3.3：** Python 中的赋值运算符

让我们展示赋值运算符如何在变量 `a` 和 `b` 上工作：

**代码示例**

```python
##### 赋值 (=) -- 将值赋给左侧变量
a = 15
print("Assign(a=15) => ", a)

b = 8
print("Assign(b=8) =>", b)

##### 加法并赋值 (+=) --
a += 10
print("Addition and Assign(a +=10) =>", a)

##### 减法并赋值 (-=)
a -= 10
print("Subtract  and Assign (a -=10) =>", a)

##### 乘法并赋值 (*=)
a *= 10
print("Multiply  and Assign (a*=10) =>", a)

##### 除法并赋值 (/=)
a /= 10
print("Divide  and Assign(a/=10) =>", a)

##### 整除并赋值 (//=)
b //= 3
print("Floor-Divide and Assign(a//=4) =>", b)

##### 取模并赋值 (%=)
b %= 3
print("Modulus and Assign(b%=3) =>", b)

##### 幂运算并赋值 (**=)
b **= 3
print("exponent and Assign(b**=2) =>", b)
```

**输出**

```
Assign(a=15) =>  15
Assign(b=8) => 8
Addition and Assign(a +=10) => 25
Subtract  and Assign (a -=10) => 15
Multiply  and Assign (a*=10) => 150
Divide  and Assign(a/=10) => 15.0
Floor-Divide and Assign(a//=4) => 2
Modulus and Assign(b%=3) => 2
exponent and Assign(b**=2) => 8
```

## 逻辑运算符

这些运算符用于在 Python 中组合条件表达式。

下表包含了 Python 中逻辑运算符的完整信息。

| **运算符名称** | **运算符符号** | **描述** | **示例** |
| --- | --- | --- | --- |
| 逻辑与 | `and` | 如果两个操作数都为 `True`，则结果为 `True`，否则为 `False`。 | `a and b` |
| 逻辑或 | `or` | 如果任一操作数为 `True`，则结果为 `True`，否则为 `False`。 | `a or b` |
| 逻辑非 | `not` | 如果操作数为 `False`，则结果为 `True`；如果操作数为 `True`，则结果为 `False`。 | `not a` |

**表 3.4：** Python 中的逻辑运算符

在下面的示例中，我们看到逻辑运算符如何工作：



#### 位运算符

位运算符用于对 Python 中的整数执行逐位操作。首先，它们将操作数的 Python 整数值转换为二进制；然后，在获得二进制结果后执行上述位运算。它们将最终值转换回整数，并将该整数值作为结果返回。

Python 中的各种位运算符如下所示：

| **运算符名称** | **运算符符号** | **描述** | **示例** |
| --- | --- | --- | --- |
| 按位与 | `&` | 对左右操作数的二进制值的位执行逐位与操作 | `a & b` |
| 按位或 | `&#124;` | 对左右操作数的二进制值的位执行逐位或操作 | `a &#124; b` |
| 按位取反 | `~` | Python 中的一补码意味着它给出 – (操作数的二进制值 +1) 的十进制结果 | `~a` 表示 –(a 的二进制值+1) |
| 按位异或 | `^` | 对左右操作数的二进制值的位执行逐位异或操作 | `a ^ b` |
| 按位右移 | `>>` | 左操作数向右移动右操作数指定的位数 | `a>>1` |
| 按位左移 | `<<` | 左操作数向左移动右操作数指定的位数 | `a<<1` |

**表 3.5：** Python 中的位运算符

现在，我们将看到如何将位运算符应用于变量 `a` 和 `b`：

**编码示例**

```python
a = 10  # 1010
b = 8   #1000
#Bitwise AND (&)
print("Bitwise AND (&) => a & b ->",a & b)
#Bitwise OR (|)
print("Bitwise OR (|) => a | b ->",a | b)
#Bitwise NOT (~)
print("Bitwise NOT (~) =>  ~ b ->", ~ b)  # -(1000+1) = -(1001) = -(9)
#Bitwise XOR (^)
print("Bitwise XOR (^) => a ^ b ->",a ^ b)
#Bitwise right shift (>>)
print("Bitwise right shift by one bit (>>) => a >> b ->",a >> 1)
#Bitwise left shift (<<)
print("Bitwise left shift by one bit (<<) => a << b ->",a << 1)
```

**输出**

```
Bitwise AND (&) => a & b -> 8
Bitwise OR (|) => a | b -> 10
Bitwise NOT (~) =>  ~ b -> -9
Bitwise XOR (^) => a ^ b -> 2
Bitwise right shift by one bit (>>) => a >> b -> 5
Bitwise left shift by one bit (<<) => a << b -> 20
```

## 成员运算符

这些运算符用于检查 Python 中序列（列表、字符串、元组等）的成员资格。请查看以下 Python 成员运算符表：

| **运算符名称** | **运算符符号** | **描述** | **示例** |
| --- | --- | --- | --- |
| In | `in` | 此运算符将检查元素是否存在于序列中。 | `'Data' in "Data Analysis with Python"` |
| Not in | `not in` | 此运算符将检查元素是否不存在于序列中。 | `'data' not in "Data Analysis with Python"` |

**表 3.6：** Python 中的成员运算符

以下是演示成员运算符的编码示例。

**编码示例**

```python
fruits = ['apple', 'orange', 'banana']
astring = "Data Analysis with Python"
##### in
print ("orange in fruits =>",'orange' in fruits)
print("Data in astring =>",'Data' in astring)
##### not in
print ("mango not in fruits =>",'mango' not in fruits)
print("spark not in astring =>",'spark' not in astring)
```

**输出**

```
orange in fruits => True
Data in astring => True
mango not in fruits => True
spark not in astring => True
```

#### 身份运算符

身份运算符用于检查两个对象的身份。如果它们相等，即它们是相同的，那么它们将共享完全相同的内存位置，否则不共享。以下是 Python 中的身份运算符列表：

| **运算符名称** | **运算符符号** | **描述** | **示例** |
| --- | --- | --- | --- |
| Is | `is` | 此运算符将检查元素是否存在于序列中。 | `A is B` |
| Is not | `is not` | 此运算符将检查元素是否不存在于序列中。 | `A is not B` |

**表 3.7：** Python 中的身份运算符

以下是演示身份运算符的编码示例：

**示例（Python 代码）**

```python
'apple' is 'mango'
```

**输出**

```
False
```

**示例（Python 代码）**

```python
'apple' is not 'mango'
```

**输出**

```
True
```

### Python 中的内置数据类型

在本章的这一节中，我们将讨论 Python 中的内置数据类型。重要的内置数据类型如下所列：

#### 数值类型

处理数字时，我们需要数值数据类型。在 Python 中，数字是不可变的。在 Python 3.x 中，我们有三种数值数据类型。

*   **Int 或 Integer**：整数是正数或负数的整数；这意味着它们没有小数点。

    **示例（Python 代码）**

    ```python
    # example of int data type
    a = 10 # positive Integer value
    a1 = -10 # Negative Integer value
    #printing the value
    print ("a = ",a)
    print ("a1 = ",a1)
    # check the type of variable a
    print("Type of variable a is :", type(a))
    print("Type of variable a1 is :", type(a1))
    ```

    **输出**

    ```
    a =  10
    a1 =  -10
    Type of variable a is : <class 'int'>
    Type of variable a1 is : <class 'int'>
    ```

*   **Float**：这些是浮点数值类型或实数值；与整数不同，浮点数有一个小数点。

    **编码示例**

    ```python
    # example for float data type
    b = 10.5 # positive float value
    b1 = -10.5 # Negative float value
    #printing the value
    print ("b = ",b)
    print ("b1 = ",b1)
    # check the type of variable a
    print("Type of variable b is :", type(b))
    print("Type of variable b1 is :", type(b1))
    ```

    **输出**

    ```
    b =  10.5
    b1 =  -10.5
    Type of variable b is : <class 'float'>
    Type of variable b1 is : <class 'float'>
    ```

*   **Complex**

    复数可以表示为 `a + bi` 的形式，其中 `a` 是实部，`b` 是虚部 [`a` 和 `b` 是整数，但 `i` 是虚数单位（-1 的平方根）]。

    **编码示例**

    ```python
    # example for complex data type
    c = 10+5j
    d = 5j
    e = 10-5j
    f = -5j
    #printing the value of a
    print ("c = ",c)
    # check the type of variable a
    print("Type of variable c is :", type(c))
    print("Type of variable d is :", type(d))
    print("Type of variable d is :", type(e))
    print("Type of variable d is :", type(f))
    ```

    **输出**

    ```
    c =  (10+5j)
    Type of variable c is : <class 'complex'>
    Type of variable d is : <class 'complex'>
    Type of variable d is : <class 'complex'>
    Type of variable d is : <class 'complex'>
    ```

#### 类型转换或类型强制转换

在 Python 中，我们可以使用 `int()`、`float()` 和 `complex()` 方法将类型从 `int` 转换为 `float`，或从 `float` 转换为 `int`，或从 `int` 转换为 `complex`。我们可以使用 `type()` 方法检查任何变量的类型。此外，我们可以使用 `str()` 将 `int` 或 `float` 转换为字符串，或使用 `int()` 和 `float()` 方法将任何数字字符串转换为整数或浮点数。

**编码示例**

```python
##### from int to float
a=10 # Integer type
print("\noriginal value and type : {} and {} ".format(a,type(a)))
a = float(a)
print("After casting to float from int value and type : {} and {} ".format(a,type(a)))
##### from float to int
a=10.5 # Integer type
print("\noriginal value and type : {} and {} ".format(a,type(a)))
a = int(a)
```



### Python 数据类型转换与字符串操作

#### 数据类型转换

`print("cAfter casting to int from float value and type : {} and {} ".format(a,type(a)))`

`# from int to Complex`

`a=10 # Integer type`

`print("\noriginal value and type : {} and {} ".format(a,type(a)))`

`a = complex(a) # this will be the complex number with zero imaginary part`

`print("After casting to complex type from int value and type : {} and {} ".format(a,type(a)))`

`# let’s take two integers a=10 and b =5  now let try to convert them into complex number`

`a = 11`

`b = 8`

`z= complex(a,b) # this will give non zero imaginary complex number`

`print("\nAfter casting to complex type from int value and type : {} and {} ".format(z,type(z)))`

`# str to int`

`a= "10"  # string`

`print("\noriginal value and type : {} and {} ".format(a,type(a)))`

`a= int(a)    # use int() to cast string into int`

`print("After casting to int from string value and type : {} and {} ".format(a,type(a)))   # printing the type of a`

`# str to float`

`a= "10.5"  # string type`

`print("\noriginal value and type : {} and {} ".format(a,type(a)))`

`a= float(a)    # use float() to cast string into float`

`print("After casting to float from string value and type : {} and {} ".format(a,type(a)))  # printing the type of a`

`# int  to string`

`a= 10`

`print("\noriginal value and type : {} and {} ".format(a,type(a)))`

`a = str(a)  #  casting a integer value into string`

`print("After casting to string from int value and type : {} and {} ".format(a,type(a)))`

`# float to string`

`a= 11.8`

`print("\noriginal value and type : {} and {} ".format(a,type(a)))`

`a = str(a)  #  casting a integer value into string`

`print("After casting to string from float value and type : {} and {} ".format(a,type(a)))`

**输出**

```
original value and type : 10 and <class 'int'>
After casting to float from int value and type : 10.0 and <class 'float'>
original value and type : 10.5 and <class 'float'>
After casting to int from float value and type : 10 and <class 'int'>
original value and type : 10 and <class 'int'>
After casting to complex type from int value and type : (10+0j) and <class 'complex'>
After casting to complex type from int value and type : (11+8j) and <class 'complex'>
original value and type : 10 and <class 'str'>
After casting to int from string value and type : 10 and <class 'int'>
original value and type : 10.5 and <class 'str'>
After casting to float from string value and type : 10.5 and <class 'float'>
original value and type : 10 and <class 'int'>
After casting to string from int value and type : 10 and <class 'str'>
original value and type : 11.8 and <class 'float'>
After casting to string from float value and type : 11.8 and <class 'str'>
```

##### 字符串

字符串是用单引号、双引号或三单引号或三双引号括起来的字符序列。单引号和双引号用于编写单行字符串，而三引号用于编写多行字符串。

**代码示例**

```
str1 = 'This is a string enclosed with single quotes'
str2 = "This is a string enclosed with double quotes"
str3 = '''  
Line one
Line two
Line Three''' # multiline string
print (str1)
print (str2)
print (str3)
```

**输出**

```
This is a string enclosed with single quotes
This is a string enclosed with double quotes
Line one
Line two
Line Three
```

###### 访问字符串组件

Python 中的字符串是一种序列类型，因此支持索引。在 Python 中，索引从 0 开始。例如，`language = "Python";` `language[0]` => P（通过这种方式，我们可以访问字符串的第一个元素）。类似地，`language[1]` => y，`language[2]` => t，依此类推。Python 还支持负索引，即 -1、-2 等；-1 索引表示字符串的最后一个元素，-2 表示字符串的倒数第二个字符，依此类推。例如，`language[-1]` 将从字符串中得到 ‘n’。

**代码示例**

```
language = "Python"
print("language[0] => ", language[0])
print("\nlanguage[-1] => ", language[-1])   # negative index start from -1 (last element of string)
```

**输出**

```
language[0] =>  P
language[1] =>  y
```

###### 字符串连接

在 Python 中，要连接两个字符串，我们使用 + 运算符。`String1 + String2` 会为 string1 和 string2 生成一个新的连接字符串。

**代码示例**

```
###### Concatenating two strings
str1 = "Hello"
str2 = "Python"
str3 = str1+str2 # Concatenating two string using + operator
print("Concatenated string is :",str3)
```

**输出**

```
Concatenated string is: HelloPython
```

###### 字符串操作与内置方法

Python 中有丰富的内置方法来执行各种字符串操作。基本语法是 - `str.String_method()`。一些最重要的字符串方法如下：

*   `upper()`：返回一个大写的字符串。

*   `lower()`：返回一个小写的字符串。

*   `capitalize()`：通过将首字母大写来返回一个字符串。

*   `split()`：根据分隔符分割字符串并返回一个列表。默认分隔符是空白字符。

*   `strip()`：移除字符串开头和结尾的字符。在默认情况下，它会移除字符串开头和结尾的空白字符。

*   `rstrip()`：从字符串右侧移除指定的字符。在默认情况下，它会从字符串右侧移除空白字符。

*   `lstrip()`：从字符串左侧移除指定的字符。在默认情况下，它会从字符串左侧移除空白字符。

*   `len()`：给出字符串的长度。

*   `replace()`：替换字符串中的子字符串。

*   `find()`：在字符串中查找指定子字符串的第一次出现。

*   `startswith()`：此方法将检查并返回 ‘True’，如果字符串以指定子字符串开头。

*   `endswith()`：此方法将检查并返回 ‘True’，如果字符串以指定子字符串结尾。

*   `isdigit()`：此方法将检查并返回 ‘True’，如果所有字符串字符都是数字。

*   `isdecimal()`：此方法将检查并返回 ‘True’，如果所有字符串字符都是十进制数字。

*   `isalpha()`：此方法将检查并返回 ‘True’，如果字符串中的所有字符都是字母。

*   `islower()`：此方法将检查并返回 ‘True’，如果字符串是小写的。

*   `isupper()`：此方法将检查并返回 ‘True’，如果字符串是大写的。

*   `isalnum()`：此方法将检查并返回 ‘True’，如果所有字符串字符都是字母数字。

以下示例展示了一些字符串方法的应用：

**代码示例**

```
###### Converting all lower-case letters to upper-case
book_title = "Data Analysis with Python"
book_title_with_upper_case = book_title.upper() # upper() method will convert all lower-case letters to upper-case
print(book_title_with_upper_case)
```

**输出**

```
DATA ANALYSIS WITH PYTHON
```

## 列表

列表是元素的有序集合。列表是可变的，这意味着我们可以在索引级别更新列表项。尽管如此，列表也是一种序列，因此支持索引。要创建列表，我们需要将元素放在方括号 (`[]`) 内，并用逗号分隔。例如，`a = []` 表示一个空列表，`num_list = [1,2,3,4,5]`。这里，`num_list` 是一个从 1 到 5 的数字列表。

**代码示例**

```
###### creating a list in Python
number_list = [1,2,3,4,5]
fruits = ['apple','orange','mango']
print(number_list)
print(fruits)
```

**输出**

```
[1, 2, 3, 4, 5]
['apple', 'orange', 'mango']
```



###### 列表操作

在本节中，我们将使用 Python 列表的内置函数和方法来演示基本的列表操作。

####### 访问列表项

列表支持索引（从 0 开始），因此，要访问 Python 列表的元素，我们将使用该元素的索引。Python 列表还支持负索引（从 -1 开始，即 Python 列表的最后一个元素）。

**代码示例**

```python
list_demo = [1,2,3,4,'Five',6]

####### first element of list @ index => [0]
print("1st element of list =",list_demo[0] )
print("1st element of list =",list_demo[1] )

####### last element of list @ index => [-1], negative index
print("1st element of list =",list_demo[-1] )
```

**输出**

```
1st element of list = 1
1st element of list = 2
1st element of list = 6
```

####### 向列表中添加元素

要向 Python 列表中添加值或元素，我们有 `append(value)` 和 `insert(index, value)` 函数；`append()` 会将值添加到 Python 列表的末尾，而 `insert()` 会将值添加到列表的指定索引处。

**代码示例**

```python
######## append()
######## append() will add a new element in the specified list after last #index of initial list
list_demo = [1,2,3,4,'Five',6]
print("Initial list :",list_demo)

######## used append() method to add a new item into the list
list_demo.append("new_element")  
print("updated list by appending new element :",list_demo)

######## insert()
######## insert(index,value) will add the value or new item into the list # at specified index number.
list_demo = [1,2,3,4,'Five',6]
print("Initial list :",list_demo)
list_demo.insert(4,5)
print("updated list by appending new element :",list_demo)
```

**输出**

```
Initial list : [1, 2, 3, 4, 'Five', 6]
updated list by appending new element : [1, 2, 3, 4, 'Five', 6, 'new element']
Initial list : [1, 2, 3, 4, 'Five', 6]
updated list by appending new element : [1, 2, 3, 4, 5, 'Five', 6]
```

####### 连接和重复

要连接两个 Python 列表，我们可以使用 "+" 运算符或 `extend(sequence)` 函数。

**代码示例**

```python
######## using + operator
even = [2,4,6,8,10]
odd = [1,3,5,7]
numbers = even+odd
print(numbers)

######## extend(sequence)
odd.extend(even)
print(odd)
```

**输出**

```
[2, 4, 6, 8, 10, 1, 3, 5, 7]
[1, 3, 5, 7, 9, 2, 4, 6, 8, 10]
```

####### 更新 Python 列表

使用索引，我们可以更新列表中指定索引的值。

**代码示例**

```python
numbers = [1,2,3,4,5,6]
numbers[1] = 22 # updating the value at index 1
print(numbers)
```

**输出**

```
[1, 22, 3, 4, 5, 6]
```

####### 从 Python 列表中移除项目

Python 列表有 `remove()` 和 `pop()` 函数来从列表中移除元素。

`remove(value)`：它接受一个值或列表对象作为参数，并从列表中移除该项目。

`pop(index)`：它接受索引作为参数，移除并返回给定索引处的值。如果我们不传递索引作为参数，它将移除并返回列表最后一个索引处的值。

**代码示例**

```python
numbers = [1,2,3,4,5,6]
numbers.remove(6)
print(numbers)

######## pop(index)
removed_value = numbers.pop(1)
print("\nremoved_value =",removed_value)
print(numbers)
```

**输出**

```
[1, 2, 3, 4, 5]
removed_value = 2
[1, 3, 4, 5]
```

###### 检查元素的成员资格

通过使用 'in' 运算符，我们可以检查任何值是否存在于列表中。如果该值存在于列表中，它将返回 'True'。

**代码示例**

```python
fruits  = ["Mango","Apple","Orange"]
print("Checking if mango in list :","Mango" in fruits)
print("Checking if Kiwi in list :","Kiwi" in fruits)
```

**输出**

```
Checking if mango in list : True
Checking if Kiwi in list : False
```

####### 对列表项进行排序

使用 `sort()` 方法，我们可以对列表项进行排序。

**代码示例**

```python
numbers = [11,45,2,1,40,20]
print("initial list :",numbers)
numbers.sort() # sort(), used to sort a list
print("sorted list :",numbers)

######## By passing reverse = True we can sort a list in descending order, # by default it will sort list in ascending order.
numbers.sort(reverse = True)
print("sorted list in descending:",numbers)
```

**输出**

```
initial list : [11, 45, 2, 1, 40, 20]
sorted list : [1, 2, 11, 20, 40, 45]
sorted list in descending: [45, 40, 20, 11, 2, 1]
```

####### 列表的长度和列表中元素的计数

要获取任何列表的长度（列表的大小），我们可以使用 `len()` 函数。要获取指定项目或元素的出现次数，我们可以使用 `count()` 函数。

**代码示例**

```python
numbers = [11,45,2,1,20,2,1,2]
list_length = len(numbers)
print(list_length)
list_count = numbers.count(1)
print(list_count)
```

**输出**

```
8
2
```

####### 列表切片

列表切片是获取列表子集或列表切片的一种便捷方式，它基于索引。

语法：`list[start:stop:step]`

`start`：切片对象将从此索引开始。

`stop`：切片对象将在此索引处停止，这意味着此索引处的值将不包含在返回的列表切片中。

`step`：切片步长决定了从一个索引到另一个索引的增量。默认值为 1。

这里有一个例子：

**代码示例**

```python
mylist = ["P","Y","T","H","O","N"]

######## mylist[1:5] => gives a list slice from 1st index till 5th index
print(mylist[1:5])

######## if stop is not mentioned then it will give till the end of the # list
print(mylist[1:])

######## if start is not mentioned then it will give till the end of                       # list
print(mylist[:3])

######## if neither start nor stop indexes mentioned then it returns    # complete list as list slice
print(mylist[:])

######## supports negative indexes as well
print(mylist[-3:-1])

######## list slice with step=2
print(mylist[1:6:2])
```

**输出**

```
['Y', 'T', 'H', 'O']
['Y', 'T', 'H', 'O', 'N']
['P', 'Y', 'T']
['P', 'Y', 'T', 'H', 'O', 'N']
['H', 'O']
['Y', 'H', 'N']
```

**注意：我们也可以对 Python 字符串和 Python 元组进行切片。**

####### 将字符串和元组转换为列表

使用 `list(seq)`，我们可以将序列（字符串、元组）转换为列表类型。

**代码示例**

```python
astring = "PYTHON"
atuple = ("p","Y","T","H","o","N")
print("type of astring = {} is :{}".format(astring,type(astring)))
print("type of atuple= {} is :{}".format(atuple,type(atuple)))
print("Converting astring into a list :",list(astring))
print("Converting atuple into a list :",list(atuple))
```

**输出**

```
type of astring = PYTHON is :<class 'str'>
type of atuple= ('p', 'Y', 'T', 'H', 'o', 'N') is :<class 'tuple'>
Converting astring into a list : ['P', 'Y', 'T', 'H', 'O', 'N']
Converting atuple into a list : ['p', 'Y', 'T', 'H', 'o', 'N'
```

##### 元组

元组也是像列表一样的有序元素集合，但元组是不可变的，即我们不能更改或修改元组中元素的值。

**代码示例**

```python
###### creating a list in Python
number_list = [1,2,3,4,5]
fruits = ['apple','orange','mango']
print(number_list)
print(fruits)
```

**输出**

```
[1, 2, 3, 4, 5]
['apple', 'orange', 'mango']
```

###### 列表操作

在本节中，我们将使用 Python 元组的内置函数和方法来演示基本的元组操作。

###### 访问元组项



元组也支持索引（正向索引从 0 开始，负向索引从-1 开始）。我们需要将索引放在方括号（`[]`）中来访问元组的值（`tuple[index]`）。

####### 编码示例

```python
tuple_demo = (1,2,3,4,'Five',6)

####### 元组的第一个元素，索引 => [0]
print("1st element of tuple =", tuple_demo[0])
print("1st element of tuple =", tuple_demo[1])

####### 元组的最后一个元素，索引 => [-1]，负向索引
print("last  element of tuple =", tuple_demo[-1])
```

**输出**

```
1st element of tuple = 1
1st element of tuple = 2
last  element of tuple = 6
```

###### 向元组中添加元素

由于元组是不可变的，我们不能修改或添加现有的元组。但换一种方式，我们可以使用连接运算符 `+` 将一个包含单个元素的新元组与现有元组连接起来，从而创建一个新的元组引用。

####### 编码示例

```python
t1 = (1,2,3)  # 初始元组 t1
print("tuple t1 =", t1)

######## 通过向初始元组 t1 中添加 (4,)（一个包含单个元素的元组）来创建新元组 t1
t1 = t1 + (4,)
print("tuple t1 =", t1)
```

**输出**

```
tuple t1 = (1, 2, 3)
tuple t1 = (1, 2, 3, 4)
```

###### 连接与重复

要连接两个 Python 元组，我们可以使用 `+`。我们使用 `*` 运算符与一个整数值（重复次数）来实现重复。

####### 编码示例

```python
######## 连接
t1 = (1,2,3)
t2 = ('one','two','three')
t3 = t1 + t2
print(t3)

######## 重复
t1 = (1,2,3) * 2
print(t1)
```

**输出**

```
(1, 2, 3, 'one', 'two', 'three')
(1, 2, 3, 1, 2, 3)
```

###### 检查元素是否在元组中

通过使用 `in` 运算符，我们可以检查某个值是否存在于元组中。如果该值存在于元组中，它将返回 `True`。

####### 编码示例

```python
fruits = ["Mango", "Apple", "Orange"]
print("Checking if mango in list :", "Mango" in fruits)
print("Checking if Kiwi in list :", "Kiwi" in fruits)
```

**输出**

```
Checking if mango is in list: True
Checking if Kiwi in list: False
```

###### 元组切片

我们可以用与列表类似的方式对元组进行切片。

语法：`Tuple[start:stop:step]`

- `start`：切片对象将从此索引开始。
- `stop`：切片对象将在此索引处停止，这意味着此索引处的值不会包含在返回的列表切片中。
- `step`：切片步长决定了从一个索引到另一个索引的增量。默认值为 1。

让我们看下面的例子：

####### 编码示例

```python
mytuple = ["P", "Y", "T", "H", "O", "N"]

######## mytuple[1:5] => 给出从第 1 个索引到第 5 个索引的元组切片
print(mytuple[1:5])

######## 如果未指定 stop，则会给出直到元组末尾的部分
print(mytuple[1:])

######## 如果未指定 start，则会给出直到元组末尾的部分
print(mytuple[:3])

######## 如果 start 和 stop 索引都未指定，则返回整个元组作为切片
print(mytuple[:])

######## 也支持负向索引
print(mytuple[-3:-1])

######## 步长为 2 的元组切片
print(mytuple[1:6:2])
```

**输出**

```
['Y', 'T', 'H', 'O']
['Y', 'T', 'H', 'O', 'N']
['P', 'Y', 'T']
['P', 'Y', 'T', 'H', 'O', 'N']
['H', 'O']
['Y', 'H', 'N']
```

###### 将字符串和列表转换为元组

使用 `tuple(seq)`，我们可以将序列（字符串或列表）转换为元组类型。

####### 编码示例

```python
astring = "PYTHON"
alist = ["p", "Y", "T", "H", "o", "N"]

print("type of astring = {} is :{}".format(astring, type(astring)))
print("type of alist= {} is :{}".format(alist, type(alist)))
print("Converting astring into a tuple :", tuple(astring))
print("Converting alist into a tuple :", tuple(alist))
```

**输出**

```
type of astring = PYTHON is :<class 'str'>
type of alist= ['p', 'Y', 'T', 'H', 'o', 'N'] is :<class 'list'>
Converting astring into a tuple : ('P', 'Y', 'T', 'H', 'O', 'N')
Converting alist into a tuple : ('p', 'Y', 'T', 'H', 'o', 'N')
```

**注意：** 元组是不可变的，因此不允许在索引级别进行添加/删除或更新。这意味着我们不能在现有的元组引用中添加、删除或更新元素。

##### 集合

集合是无序且无索引的唯一元素集合。在 Python 中，集合用花括号 `{}` 表示；例如，`set_a = {1,2,3,4,5}`，这里 `set_a` 是一个包含数字 1 到 5 的集合。

####### 编码示例

```python
####### 在 Python 中创建一个集合
set_a = {2,3,4,5,6,}
print("set_a = {} type=>{}".format(A, type(A)))
```

**输出**

```
set_a = {2, 3, 4, 5, 6, 7} type=><class 'set'>
```

###### 使用集合

本节将演示使用 Python 内置的集合函数和方法进行的基本集合操作。

####### 访问集合元素

由于 Python 集合是无索引的，我们不能像访问字符串、列表或元组那样通过索引来访问集合。我们可以通过循环逐个迭代集合元素。

####### 编码示例

```python
set_a = {1,2,3}
for element in set_a:
    print(element)
```

**输出**

```
1
2
3
```

####### 向集合中添加元素

要向集合中添加元素，可以使用 `add()` 函数。

####### 编码示例

```python
######### add(value)
set_a = {2,3,4,5,6,}
print("initial set set_a = ", set_a)
set_a.add(7)
print("After adding 7 in initial set", set_a)
```

**输出**

```
initial set set_a =  {2, 3, 4, 5, 6}
After adding 7 in initial set {2, 3, 4, 5, 6, 7}
{1, 2, 3}
{1, 2, 3, 4}
{1, 2, 3, 4, 5}
{1, 2, 3, 4, 5, '7', '6', '5'}
```

####### 从 Python 集合中移除元素

Python 集合有 `remove()`、`discard()` 和 `pop()` 函数来从列表中移除元素。

- `remove(value)`：它接受一个值或列表对象作为参数，从列表中移除该项，如果指定的值不在集合中，则会给出错误。
- `discard(value)`：它的工作方式类似于 `remove()`，但如果在集合中找不到该值，它不会给出错误，而是返回 `None`。
- `pop()`：对于集合，pop 在没有索引的情况下工作。它从集合中移除并返回一个随机值。

以下是应用上述函数的代码：

####### 编码示例

```python
######### remove()
set_a = {1,2,3,4}
print(set_a)
set_a.remove(3)
print(set_a)
######### 如果值不在集合中，则会给出错误
print(set_a.remove(8))

######### discard()
set_a = {1,2,3,4}
print(set_a)
set_a.discard(3)
print(set_a)
######### 如果指定的值不在集合中，则返回 None
print(set_a.discard(8))

######### pop()
set_a = {2,3,4}
print(set_a.pop())
```

**输出**

```
{1, 2, 3, 4}
{1, 2, 4}
---------------------------------------------------------------------------
KeyError Traceback (most recent call last)
<ipython-input-195-248aa3cbeebd> in <module>
      6
      7 # gives error in case value is not present in set
----> 8 print(set_a.remove(8))
      9
     10 #discard()
KeyError: 8
{1, 2, 3, 4}
{1, 2, 4}
None
2
```

####### 检查元素是否在集合中

通过使用 `in` 运算符，我们可以检查某个值是否存在于集合中。如果该值存在于集合中，它将返回 `True`。

####### 编码示例

```python
fruits = {"Mango", "Apple", "Orange"}
print("Checking if mango in list :", "Mango" in fruits)
print("Checking if Kiwi in list :", "Kiwi" in fruits)
```

**输出**

```
Checking if mango in list : True
Checking if Kiwi in list : False
```

####### 集合操作

Python 集合支持数学集合操作，如集合并集、集合交集、集合差集、集合对称差集等。一些基本的集合操作演示如下：



###### Python 集合与字典操作

####### 集合操作

*   `Union()`: 返回两个集合中所有唯一元素的集合。

*   `intersection()`: 返回两个集合中所有唯一公共元素的集合。

*   `difference()`: 返回存在于一个集合但不存在于另一个集合的元素集合。

*   `symmetric_difference()`: 返回两个指定集合中不共有的元素集合。

*   `issubset()`: 如果另一个集合是子集，则返回 `True`。

*   `issuperset()`: 如果另一个集合是超集，则返回 `True`。

*   `isdisjoint()`: 如果两个集合没有交集，则返回 `True`。

以下是一些使用这些操作的示例：

####### 编码示例

```python
set_a = {1,2,3,4}
set_b = {3,4,5}
set_c = {1,2}
set_d = {10,11,12}
```

######## `Union()`

```python
a_union_b = set_a.union(set_b)
print("\nUnion() => a_union_b :",a_union_b)
```

######## `intersection()`

```python
a_intersect_b = set_a.intersection(set_b)
print("\nintersection() => a_intersect_b :",a_intersect_b)
```

######## `difference()`

```python
a_diff_b = set_a.difference(set_b)
print("\ndifference() => a_diff_b :",a_diff_b)

b_diff_a = set_b.difference(set_a)
print("difference() => b_diff_a :",b_diff_a)
```

######## `symmetric_difference()`

```python
a_symm_diff_b = set_a.symmetric_difference(set_b)
print("\nsymmetric_difference() => a_diff_b :",a_symm_diff_b)
```

######## `issubset()`

```python
print("\nissubset() => is set b subset of set a :",set_b.issubset(set_a))
print("issubset() => is set c subset of set a :",set_c.issubset(set_a))
```

######## `issuperset()`

```python
print("\nissuperset() => is set a superset of set b :",set_a.issuperset(set_b))
print("issuperset() => is set a superset of set c :",set_a.issuperset(set_c))
```

######## `isdisjoint()`

```python
######### 如果指定的两个集合没有交集，则返回 True
print("\nisdisjoint() => is set a and d are disjoint :",set_a.isdisjoint(set_d))
```

###### 输出

```
Union() => a_union_b : {1, 2, 3, 4, 5}
intersection() => a_intersect_b : {3, 4}
difference() => a_diff_b : {1, 2}
difference() => b_diff_a : {5}
symmetric_difference() => a_diff_b : {1, 2, 5}
issubset() => is set b subset of set a : False
issubset() => is set c subset of set a : True
issuperset() => is set a superset of set b : False
issuperset() => is set a superset of set c : True
isdisjoint() => is set a and d are disjoint : True
```

###### 将字符串、元组和列表转换为集合

使用 `Tuple` (seq)，我们可以将序列（`String`, `Tuple`）转换为列表类型。

####### 编码示例

```python
astring = "Hello"
atuple = ("H","e","l","l","o")
alist = ["H","e","l","l","o"]
print("type of astring = {} is :{}".format(astring,type(astring)))
print("type of atuple= {} is :{}".format(atuple,type(atuple)))
print("type of alist= {} is :{}".format(alist,type(alist)))
print("\nConverting astring into a list :",set(astring))
print("Converting atuple into a list :",set(atuple))
print("Converting atuple into a list :",set(alist))
```

###### 输出

```
type of astring = Hello is :<class 'str'>
type of atuple= ('H', 'e', 'l', 'l', 'o') is :<class 'tuple'>
type of alist= ['H', 'e', 'l', 'l', 'o'] is :<class 'list'>
Converting astring into a list : {'o', 'l', 'e', 'H'}
Converting atuple into a list : {'o', 'l', 'e', 'H'}
Converting atuple into a list : {'o', 'l', 'e', 'H'}
```

## 字典

Python 字典是无序的键值对集合。

`dict_demo = {1:"60%",2:"50%",3:"30%"}`，这里 `my_dict` 是一个包含 3 个键值对的字典。

####### 编码示例

```python
####### 在 Python 中创建一个字典
dict_demo = {1:"60%",2:"50%",3:"30%"}
print(dict_demo)
```

###### 输出

```
{1: 'one', 2: 'two', 3: 'Three'}
```

###### 字典操作

在本节中，我们将演示基本的字典操作。

###### 访问字典项

在 Python 字典中，我们可以通过在方括号 `[]` 内指定键来访问值，或者将键作为参数传递给 `get()` 方法来获取指定键的值。

如果指定的键在字典中不存在，它会引发错误，但使用 `get()` 方法会返回 `None`。

####### 编码示例

```python
dict_demo = {1:"60%",2:"50%",3:"30%"}
######## dict[key] => 返回指定键的值
print("Value for Key 2 is ",dict_demo[2])

traffic_light = {"Red":"Stop","Yellow": " Ready to GO","Green": " Good to GO"}
print(traffic_light["Yellow"])

######## 使用 get()
print(my_dict.get(2))
```

###### 输出

```
Value for Key 2 is  50%
Ready to GO
two
```

###### 向字典中添加元素

通过使用键并传递值，我们可以在字典中添加新的键值对。如果键已存在，则会更新该键的值。

####### 编码示例

```python
dict_demo = {1:"60%",2:"50%",3:"30%"}
print("Initial :",dict_demo)
dict_demo[4]="25%"
print("After adding an element  :",dict_demo)
```

###### 输出

```
Initial : {1: '60%', 2: '50%', 3: '30%'}
After adding an element  : {1: '60%', 2: '50%', 3: '30%', 4: '25%'}
```

###### 从 Python 字典中删除项

我们可以通过在方括号中使用 `del` 关键字（`del dict[key]`）来删除指定键的值。另一种方法是使用 `popitem()` 方法，但它会从字典中删除并返回一个随机的键值对。

####### 编码示例

```python
dict_demo = {1:"60%",2:"50%",3:"30%"}
print("Initial :",dict_demo)
del dict_demo[3]
print("Update dictionary after deleting element :",dict_demo)
######## popitem(Key) 随机
print(dict_demo.popitem())
```

###### 输出

```
Initial : {1: '60%', 2: '50%', 3: '30%'}
Update dictionary after deleting element : {1: '60%', 2: '50%'}
(2, '50%')
```

###### 检查元素的成员资格

通过使用 `in` 运算符，我们可以检查任何值是否存在于字典中。如果值存在于字典中，它将返回 `True`。

####### 编码示例

```python
dict_demo = {1:"60%",2:"50%",3:"30%"}
print("Key 2 is in my_dict :",1 in dict_demo)
print("Key 8 is in my_dict :",8 in dict_demo)
```

###### 输出

```
Key 2 is in dict_demo : True
Key 8 is in dict_demo : False
```

###### 获取字典所有键的列表

方法 `dict.keys()` 返回字典所有键的列表。

####### 编码示例

```python
dict_demo = {1:"60%",2:"50%",3:"30%"}
print(dict_demo.keys())
```

###### 输出

```
dict_keys([1, 2, 3])
```

###### 获取字典所有值的列表

方法 `dict.values()` 返回字典所有值的列表。

####### 编码示例

```python
dict_demo = {1:"60%",2:"50%",3:"30%"}
print(dict_demo.values())
```

###### 输出

```
dict_values(['60%', '50%', '30%'])
```

###### 获取键值对元组的列表

方法 `dict.items()` 返回字典所有键值对元组的列表。

####### 编码示例

```python
dict_demo = {1:"60%",2:"50%",3:"30%"}
print(dict_demo.items())
```

###### 输出

```
dict_items([(1, '60%'), (2, '50%'), (3, '30%')])
```

###### 遍历字典

通过使用 `for` 循环，我们可以遍历字典。

####### 编码示例

```python
dict_demo = {1:"60%",2:"50%",3:"30%"}
for k,v in dict_demo.items():
    print("Value for Key {} is {}".format(k,v))
```

###### 输出

```
Value for Key 1 is 60%
Value for Key 2 is 50%
Value for Key 3 is 30%
```

###### 将键值可迭代对象转换为字典

通过将键或值可迭代对象作为参数传递给函数 `dict()`，我们可以将键或值可迭代对象转换为字典。

####### 编码示例

```python
my_tuple = [(1,"60%"),(2,"50%"),(3,"30%")]
dict_demo = dict(my_tuple)
print(dict_demo)
```

###### 输出



**`{1: ‘60%’, 2: ‘50%’, 3: ‘30%’}`**

### 结论

在本章中，我们通过实践示例演示了 Python 中的各种运算符和数据类型。我们了解了如何在 Python 中使用内置数据类型，如字符串、数字、列表、集合和字典。同时，也对 Python 中的不可变和可变数据类型有了清晰的认识。

在下一章中，我们将结合其他 Python 编程结构来使用这些数据类型和运算符。

### 问题

1.  总结 Python 内置数据类型的列表。

2.  什么是不可变和可变数据类型？

3.  Python 中元组和列表数据类型有什么区别？

4.  Python 中的字典是什么？

5.  如何打印字典所有键的列表？

6.  如何打印字典所有值的列表？

7.  我们可以使用索引来访问集合吗？

# 第 4 章

### Python 中的条件表达式

在上一章中，我们学习了 Python 运算符和内置数据类型，并看到了各种 Python 实践示例。在本章中，我们将探索另一个重要的编程结构：如何在 Python 中编写条件语句？完成本章后，你将能够编写一个程序，该程序可以根据指定条件或表达式的结果来执行或采取预定义的操作。

### 结构

在本章中，我们将讨论以下主题：

*   Python 中的缩进

*   如何在 Python 中编写条件语句

*   ‘If’条件语句

*   ‘If-else’条件语句

*   ‘elif’条件语句

*   ‘嵌套 if’条件语句

*   ‘AND/OR’与‘if’语句

### 目标

完成本章后，你应该能够：

*   理解并使用正确的缩进编写 Python 代码

*   在 Python 中编写条件表达式

### Python 中的缩进

要定义一个代码块，许多编程语言如 C、C++和 Java 使用花括号 {}。但 Python 使用缩进来确定代码块（通常指函数体、循环体等）。我们使用四个空格或一个制表符进行缩进，但空格比制表符更受青睐。

代码块以缩进开始，后跟语句，并以第一个未缩进的行结束。错误的缩进可能导致 Python 错误。

### Python 中的条件表达式

为条件表达式编写代码意味着我们需要编写一段代码，该代码能够根据给定条件（或条件表达式的结果）做出决策（即执行或处理某些指定操作）。

以下是 Python 中的条件语句：

### ‘If’语句

‘If’是一个条件语句，它包含一个条件或逻辑表达式，如果条件或表达式的结果求值为‘True’，则执行相应的操作。

**语法：**

```
if condition/expression:
    action/decision statement(s)
```

**代码示例：**

**示例 1**：让我们看一个简单的‘if’语句示例：

![](img/Figure-4.1.jpg)

**图 4.1：** 通过情况的‘If’语句

在前面的示例中，第 2 行将字符串值 `Red` 赋给了变量 `traffic_light`，第 4 行检查该变量是否具有字符串值 `Red`。如果为真，它将显示下一个 `print()` 语句；否则，输出中不会显示任何内容。

**示例 2：**

让我们看下面的示例，了解条件失败时会发生什么：

![](img/Figure-4.2.jpg)

**图 4.2：** 失败情况的‘If’语句

让我们讨论这个示例：在第 1 行，我们可以看到变量 `traffic_light` 被赋值为字符串值 `Green`。现在，在第 4 行，如果变量 traffic light 的值是 `Red`，它将返回‘False’，因此不会执行 `print()` 函数。这就是为什么在输出中，它不会打印任何内容。

### If…else 语句

现在，‘if’语句的工作原理应该清楚了。但是，问题仍然存在：如果任何语句失败，该如何处理？这意味着，我们有一些情况，如果某个条件通过，则执行任务 1，否则执行任务 2。在 Python 中，我们可以使用‘if…else’语句来实现这样的需求。

在这个‘if…else’语句中，我们有一个 else 语句与‘if’语句结合。‘else’块包含当条件表达式求值为‘False’时将执行的语句。

**语法：**

```
if condition/expression:
    action/decision statement(s)
else:
    action/decision statement(s)
```

**代码示例：**

**示例 1**：让我们看一个简单的‘if…else’示例：

![](img/Figure-4.3.jpg)

**图 4.3：** 失败情况的‘If…else’

现在，我们需要检查变量‘a’是否大于 101。如果是，则打印消息：`a is greater than 101`；否则，打印消息：`a is not greater than 101`。因此，为了实现这一点，我们在代码中使用了‘if…else’语句。这里，在第 2 行，变量 a 被赋值为 101。在第 4 行，它将检查变量 a 是否大于 101，尽管 101 并不大于分配给变量 a 的值（a=101）。

条件将被求值并返回 False；然后程序控制将跳过第 5 行，进入‘else’部分，并执行第 7 行的 `print()` 函数。

**示例 2**：以下是当‘else’部分不会执行的情况，因为配对的 if 条件求值为‘True’。

![](img/Figure-4.4.jpg)

**图 4.4：** 通过情况的‘If…else’

让我们理解这个示例：在第 1 行，变量 a 被赋值为 103。当在第 4 行对大于 101 的条件进行求值时，它返回‘true’。程序控制进入程序的‘if’块，并执行第 5 行提到的 `print()` 函数。

### 嵌套 if (if..elif 或 if…if 语句)

‘嵌套 if’语句意味着在一个‘if’语句内部有一个或多个‘if’或‘elif’或‘else’条件语句。如果我们有多个条件和操作，我们会使用这种‘嵌套 if’。

**语法：**

```
if condition1/expression1:
    action/decision statement(s)
    if condition2/expression2:
        action/decision statement(s)
    else:
        action/decision statement(s)
elif condition3/expression3:
    action/decision statement(s)
else:
    action/decision statement(s)
```

我们将通过下面给出的示例来理解其实现：

**示例**：

我们需要根据学生尝试的次数和获得的百分比分数来给学生评分，规则如下：

*   如果任何学生在第一次尝试中获得 90%的分数，那么该学生将获得 A 级。

*   获得 90%分数但尝试了两次的学生将获得 B 级。

*   如果任何学生既不符合第一个也不符合第二个标准，则等级为 C。

让我们看下面的代码片段，它实现了上述要求。

![](img/Figure-4.5.jpg)

**图 4.5：** ‘嵌套 if’情况#1

在这个代码片段中，我们有两个变量 `obtained_marks_percentage` 和 `number_of_attempt`，我们将 `obtained_marks_percentage` 赋值为 90，`number_of_attempt` 赋值为 1；现在，我们可以看到它返回了等级 A 作为输出，这是正确的。这里，我们可以看到我们如何使用‘嵌套 if’语句来满足这个要求。

如果我们把变量 `number_of_attempt` 的值改为 2，这将属于第二条规则，应该被分配等级 B。下面的代码示例评估了这一点：

![](img/Figure-4.6.jpg)



**图 4.6：** 嵌套 if 情况#2

与前面的示例类似，以下代码演示了评分逻辑的第三条规则：

![](img/Figure-4.7.jpg)

**图 4.7：** ‘嵌套 if’ 情况#3

通过前面的编码示例，我们对如何在 Python 中使用‘嵌套 if’语句有了很好的理解。

### IF 语句中的 AND/OR 条件

有时，我们需要同时检查两个或更多条件来执行某些操作。例如，我们有 C1 和 C2，以及一个任务 T1，现在我们有以下情况：

*   在第一种情况下，当且仅当条件 C1 和 C2 都满足时，我们需要执行任务 T1。

*   第二种情况是，只要 C1 或 C2 中至少有一个条件满足，我们就必须执行任务 T1。

让我们通过一个例子来理解；假设 XYZ 电子商务网站提供 20% 的折扣，条件是用户消费了 5000 卢比并持有黄金会员资格。

以下是演示上述示例的代码片段：

![](img/Figure-4.8.jpg)

**图 4.8：** 带有‘and’条件的‘If’语句

在前面的代码片段中，我们需要检查两个条件：第一，账单金额应等于或大于 5k；第二，会员类型应为黄金会员；只有满足这些条件才会提供 20% 的折扣。因此，在这种情况下，如果相同的语句在第 6 行或更高行实现，我们可以使用 AND 逻辑。

现在，为了理解如何在 if 语句中使用 OR，让我们考虑 XYZ 有另一个 20% 折扣的优惠。但是，条件是这样的——要么账单金额大于或等于 10K，要么客户是铂金会员。所以在这里，我们可以使用带有 OR 逻辑的‘if’语句。在下面的代码片段中，代码演示了相同的情况：

![](img/Figure-4.9.jpg)

**图 4.9：** 带有‘or’条件的‘If’语句

在这个例子中，我们在 If 语句中有两个条件，使用 OR 连接，因此如果其中任何一个为真，它将被视为通过并执行 `print()` 函数。在上面的例子中，第一个条件（账单金额 >= 10000）得到了满足，因此它提供了 20% 的折扣。

### 结论

在本书的这一章中，我们学习了如何在 Python 中使用‘if’、‘if…else’和‘嵌套 if’结构编写条件表达式或决策语句。在编程中，我们经常使用这些结构。

在下一章中，我们将学习如何在 Python 中编写循环，以多次（非无限次）执行一段代码；以及循环结构的好处。

### 问题

1.  给出一个‘if’语句的例子。

2.  Python 中的‘if…else’语句是什么？给出一个例子。

3.  Python 中的‘嵌套 if’语句是什么意思？请举例说明。

4.  编写一个 Python 程序来检查给定的数字是偶数还是奇数。

# 第 5 章

## Python 中的循环

在上一章中，我们演示了如何在 Python 中编写条件表达式。现在，在本书的这一章中，我们将学习如何在 Python 中编写循环。

循环是编程语言的基本结构。循环提供了一种极好的方法，可以多次执行一段代码，而无需多次编写相同的代码。

### 结构

在本章中，我们将讨论以下主题：

*   Python 中的循环结构

*   ‘For’ 循环

*   ‘While’ 循环

*   ‘嵌套’ 循环

*   循环中的 ‘Else’ 语句

*   循环控制语句

    *   break

    *   continue

    *   pass

### 目标

学习本章后，你应该能够：

*   理解并实现 Python 中的循环结构。

*   在 Python 中使用‘for’、‘while’和‘嵌套’循环编程结构。

*   使用循环控制语句——break、continue、pass 和 exit。

### Python 中的循环结构

当我们必须重复执行一段代码固定的多次时，我们可以使用循环结构来避免多次重复相同的代码。例如，要打印本书的标题 *Data Analysis with Python* 十次，一种方法是使用 print 函数十次，但这对于这个问题来说不是一种高效的方法。因此，我们可以在这里使用循环结构，而不是打印 print 函数十次。

### Python 中的循环类型

以下是 Python 中的循环类型：

1.  **Python 中的‘While’循环**

    在‘while’循环中，首先计算表达式/测试条件，然后执行循环体，直到条件为 True。

    **语法：**

    `while expression or test condition:`

    `body of loop (statement(s))`

    **示例 1**：以下代码片段演示了一个简单的 while 循环，用于打印从 1 到 5 的数字：

    ![](img/Figure-5.1.jpg)

    **图 5.1：** while 循环示例

    在前面的示例中，我们有四个部分——第一个是循环的起点（即第 1 行 i=1），第二个循环条件表示我们必须重复循环多久，第三部分显示在循环的每次迭代中需要执行的操作，即在前面的示例中是打印变量 i 的值，第四部分是增加/减少循环变量的值，在前面的示例中，我们以 1 步递增 i 的值。因此，这个 while 循环被执行，并打印出从 1 到 5 的数字。

    **示例 1**：让我们看另一个例子。在下面的例子中，我们需要为从 1 到 10 的数字标记偶数或奇数：

    ![](img/Figure-5.2.jpg)

    **图 5.2：** ‘while’ 循环，标记数字是偶数还是奇数

    在这个例子中，我们将变量 `num` 初始化为值 1，然后设置 while 循环条件，使循环重复直到 `num <=10`。在操作部分，我们有检查数字是偶数还是奇数的逻辑。因此，通过这种方式，我们打印了数字 1 到 10，并带有偶数或奇数的标签。

2.  **Python 中的‘For’循环**

    通常，Python 中‘for’循环的使用是遍历序列（列表、元组、集合、字符串和 range()）。与其他编程语言不同，Python 中的‘for’循环不像其他语言中那样典型。它将为 Python 序列的每个元素执行循环体（Python 语句）。

    **语法：**

    `for loop_var in Python_sequence:`

    `body of loop (Python statement(s))`

    让我们看下面的例子，它演示了‘for’循环：

    ![](img/Figure-5.3.jpg)

    **图 5.3：** ‘for’ 循环示例

    让我们理解前面的例子。在这段代码中，我们给出了一个从 1 到 10 的数字列表，现在，我们需要打印这个列表中的所有数字，并带有标签，是偶数还是不是。在第 6 行，我们使用了‘for’循环，并使用 `in` 关键字逐个‘遍历’列表。之后，我们应用操作块来检查列表中的数字是偶数还是奇数。因此，这个循环将重复，直到遍历完列表的所有元素。

3.  **Python 中的‘嵌套’循环**

    在另一个循环内部编写循环称为嵌套循环。以下是嵌套循环的示例。我们可以在另一个‘while’循环内部编写‘while’循环，在另一个‘for’循环内部编写‘for’循环，在另一个‘for’循环内部编写‘while’循环，反之亦然。

    建议不要使用超过 2-3 层的循环，因为那样会使代码更难阅读和维护。

    **‘嵌套 while’ 循环**

    ‘while’ 循环重复执行一段代码，直到条件为 TRUE，以下是相同的示例：

    ![](img/Figure-5.4.jpg)

    **图 5.4：** 嵌套 while 循环示例

    前面的代码片段演示了这里的‘嵌套 while’循环。我们使用‘嵌套 while’循环打印了 2 的乘法表。

    **‘嵌套 for’ 循环**



`for` 循环需要一个可迭代对象（如列表、元组、字典、集合等序列对象）。这样，它就能遍历序列并对可迭代对象的元素应用兼容的函数。在下面的示例中，我们将 `numlist_1` 的每个元素添加到 `numlist_2`，并打印结果。

![](img/Figure-5.5.jpg)

**图 5.5：** 嵌套 for 循环示例

这段代码片段演示了“嵌套 for”循环。上面第 10 行的 for 循环是第 8 行提到的 for 循环的内部“for”循环。

#### 循环的 Else 子句

在 Python 中，我们可以将 else 语句与循环一起使用。当循环通常完成而没有 break 时，else 块将被执行。

![](img/Figure-5.6.jpg)

**图 5.6：** “else”子句与“while”循环的示例

在这个例子中，猕猴桃不在水果篮中，循环正常完成，因此这个“else”被执行了。如果我们搜索葡萄，并且能在篮子里找到，它会中断循环，else 块将不会被执行，请看下面的例子：

![](img/Figure-5.7.jpg)

**图 5.7：** else 子句与 for 循环的示例

在这个例子中，这次循环没有正常完成（没有完全耗尽；它在完成之前中断了），所以，这次，“else”部分没有被执行。这样就很清楚了，如果我们使用“else with”循环，只有当循环完全耗尽时，该块才会被执行。

## 循环控制语句

循环控制语句提供了控制循环流程的功能。例如，终止循环或跳过循环执行等。Python 有以下循环控制语句：

1.  **break**

    它用于中断或终止循环。它将结束循环的执行，并将执行控制权传递给程序中的下一条语句：

    ![](img/Figure-5.8.jpg)

    **图 5.8：** 在循环中使用“break”

    在这段代码片段中，当 fruit 变量的值更新为 Apple 时，它立即中断了循环。

2.  **continue**

    它用于跳过当前迭代。它忽略循环的当前迭代，将执行控制权交给循环结构的第一行，并从循环的下一次迭代继续。

    ![](img/Figure-5.9.jpg)

    **图 5.9：** 在循环中使用“continue”

    在这段代码片段中，当 fruit 变量的值更新为 Apple 时，它跳过了当前状态（没有打印 Apple），并继续处理下一个（Orange）。

3.  **pass**

    在 Python 中，pass 语句不执行任何操作，但它是一个有效的逻辑语句。每当你需要编写一些逻辑语句但又不想执行任何操作时，就使用 pass。通常，pass 用于我们将来想写的某些函数体中。Pass 不像注释，因为解释器会忽略注释，而对于 `pass` 关键字，它的意思是“什么都不做”。

    ![](img/Figure-5.10.jpg)

    **图 5.10：** Pass 关键字

    代码片段显示，当 `fruit` 变量的值更新为 Apple 时，它激活了 pass 并什么都不做；否则，它进入“else”块并执行 `print()` 函数。

**注意：** pass 也可以在函数体的“if…else”结构中使用。

### 结论

在本章中，我们学习了如何在 Python 中使用循环。我们还熟悉了不同类型的循环（for 和 while）以及循环控制语句——break、continue 和 pass。

在下一章中，我们将演示如何在 Python 中编写和使用函数，这是任何编程语言的基本构造。

### 问题

1.  循环在编程中有什么好处？

2.  “for”循环和“while”循环有什么区别？

3.  `range()` 函数是什么？

4.  什么时候应该在循环中使用“else”子句？

5.  Python 中的 `pass`、`break` 和 `continue` 语句是什么？

# 第 6 章

## Python 中的函数和模块

在上一章中，我们学习了 Python 中的循环和控制语句，这在我们想要多次执行相同代码时很有帮助。

现在，在本章中，我们将学习 Python 的一个基本构造——*函数*。函数有助于编写可读和可重用的代码。编写特定任务的函数代码易于维护且可重用。例如，假设我们需要多次编写相同的功能，而不是多次编写相同的代码块。在这种情况下，最好为此编写一个函数，并在需要时调用它。

随着本章的深入，我们将学习在 Python 中使用函数的基本概念和方法。

### 结构

在本章中，我们将讨论以下主题：

*   定义函数

*   使用函数

*   在函数中传递参数

*   Lambda 函数

*   Python 中的 Map、filter 和 reduce

*   Python 中的模块

### 目标

学完本章后，你应该能够：

*   理解并实现 Python 函数。

*   理解各种类型的参数。

*   理解 lambda 函数是什么及其用途。

*   理解函数 `map()`、`filter()` 和 `reduce()` 的用法。

*   理解 Python 中的模块及其用途。

### 定义函数

通常，函数是一段包含语句的代码块，用于执行特定任务。函数使代码可重用和模块化，使代码易于阅读、管理和维护。函数在被调用时执行。

**语法：**

```
def yourFunctionName(input_parameter(s)):
    """function doc string"""
    statement(s)
    return returning_expression
```

以下是演示定义和调用函数的代码片段。

![](img/Figure-6.1.jpg)

**图 6.1：** `myPythonFunction()`

在这个例子中，我们借助关键字 `def` 定义了一个 Python 函数 `myPythonFunction()`，第 2 行和第 3 行是函数体（在这部分，我们应该编写我们想要在调用此函数时执行的操作或逻辑）。在第 7 行，我们使用其名称加圆括号调用了这个函数，即 `myPythonFunction()`。因此，当程序控制到达这一行时，它将调用该函数，并立即触发函数体中提到的函数操作/任务。

### 函数中的参数和实参

在函数中，参数是在定义函数时在括号内提到的变量，而实参是在调用函数以调用该函数时传递的值。

### 参数类型

在 Python 中，我们有以下类型的参数：

1.  **位置参数（必需）**：位置参数或必需参数必须遵循位置顺序；此外，参数的数量必须与函数的定义相同。以下是演示如何使用位置参数的代码片段：

    ![](img/Figure-6.2.jpg)

    **图 6.2：** 位置参数

    在这个例子中，参数 10 和 30 是位置参数，意思是它们将按位置分配给参数，即在这个例子中，10 将分配给 `a`，20 将分配给 `b`。如果我们改变位置，意思是，如果我们像这样调用函数 `divisionOfTwoNumbers(30,10)`，那么我们将得到不同的输出，即 30/10 = 3.0。在第 3 行的另一个观察是，我们可以看到一个 `return` 关键字，这是一个用于返回函数结果的关键词。



**注意：** 必须为函数中定义的所有位置参数传递所有参数。例如，如果我们调用函数 `divisionOfTwoNumbers(10)` 将会导致错误。

2.  **关键字参数**：关键字参数是一种将信息作为 `key=value` 对传递给函数的方式；其中函数定义中定义的参数名称作为键。与位置参数不同，关键字参数不需要遵循其定义的顺序。以下是演示相同概念的代码片段：

    ![](img/Figure-6.3.jpg)

    **图 6.3：** 关键字参数

    在此示例中，我们可以看到在调用函数时使用了关键字 `a` 和 `b` 及其值，因此我们不需要关心它们的位置。

3.  **默认参数**：默认参数在调用函数时未提供参数的情况下，假定一个预定义的默认值。我们可以通过在调用函数时提供值来覆盖默认参数。

    ![](img/Figure-6.4.jpg)

    **图 6.4：** 关键字参数

    在此示例中，我们使用了 `10` 作为参数 `b` 的默认值，因此在这种情况下，如果我们不为 `b` 传递任何参数，它将采用 `10` 作为默认值。但如果我们提供任何参数，它将覆盖默认值。

4.  **可变长度/任意参数**：有时，我们不知道传递给 Python 函数的参数数量。Python 有一个可变长度参数传递选项来处理这种情况。在位置可变长度参数中，我们在参数名称前使用星号 (`*`) 定义函数。对于关键字可变长度参数，我们在参数名称前使用两个星号 (`**`) 定义函数。

    **语法：**

    ```
    # 位置可变长度函数
    def yourFunctionName(*args):
        """函数文档字符串"""
        语句
        return 返回表达式

    # 关键字可变长度
    def yourFunctionName(**kwargs):
        """函数文档字符串"""
        语句
        return 返回表达式
    ```

    *   **位置可变长度参数**

        以下是演示位置可变长度参数的代码片段：

        ![](img/Figure-6.5.jpg)

        **图 6.5：** 位置可变长度参数

        在此示例中，我们在函数中定义了 `*args` 作为参数。我们将传递 `1,11,111,1111` 作为多个参数，我们甚至可以传递更多，最后它将按照函数体中的定义计算它们的总和。

    *   **关键字可变长度参数**

        以下是演示位置关键字可变长度参数的代码片段：

        ![](img/Figure-6.6.jpg)

        **图 6.6：** 关键字可变长度参数

        在此示例中，我们使用了 `**kwargs` 作为函数的参数，并在函数调用时传递了多个键值对作为参数。

### Python 中的 Lambda 函数/匿名函数

在 Python 中，lambda 函数或匿名函数没有正式的函数定义。我们可以使用 `lambda` 关键字编写 lambda 函数。

**语法：**

```
lambda 输入参数: 函数表达式
```

让我们看以下 lambda 函数的示例：

![](img/Figure-6.7.jpg)

**图 6.7：** Lambda 函数

在此示例中，我们使用 lambda 函数来添加两个数字。

### Python 中的 map()、filter() 和 reduce() 函数

在 Python 中，我们通常将 lambda 函数与 `map()`、`reduce()` 和 `filter()` 函数一起使用，通过使用一些特定函数来操作可迭代对象（列表、元组等）的元素。

1.  **`map()`**

    此 `map()` 函数将使用每个可迭代元素执行特定函数。

    **语法：**

    ```
    map(某个函数, 可迭代对象)
    ```

    ![](img/Figure-6.8.jpg)

    **图 6.8：** map()

    在此示例中，我们使用 `map()` 函数打印列表元素的平方值。

2.  **`filter()`**

    此函数将某个 Python 函数应用于可迭代对象的所有元素，并给出一个过滤后的值列表，其中指定函数返回 'True'。

    **语法：**

    ```
    filter(某个函数, 可迭代对象)
    ```

    ![](img/Figure-6.9.jpg)

    **图 6.9：** filter ()

    在此示例中，我们从列表中过滤出奇数，只打印偶数。

3.  **`reduce()`**

    此函数是一个折叠函数；这意味着它接受一个序列或可迭代对象，并以滚动方式将指定的位置应用于序列值的连续对，并给出一个累积计算值作为结果。例如，假设我们想要一个数字列表的总和。

    要使用 `reduce()` 函数，我们需要导入 `functools` 模块，因为此函数属于 `functools` 模块。我们将在接下来的主题中看到 Python 模块并学习如何详细使用它们。要使用 Python 模块中的任何函数，首先我们需要导入它，然后才能使用它。

    **语法：**

    ```
    # 要使用 reduce() 函数，我们需要导入 functools 模块
    import functools
    reduce(某个函数, 可迭代对象[, 初始值])
    ```

    ![](img/Figure-6.10.jpg)

    **图 6.10：** reduce()

    在此示例中，首先我们导入 `functools` 模块，因为 `reduce()` 函数属于此模块。我们使用 `reduce()` 函数获得序列的总和。

**注意：**

1.  我们可以使用 Python 循环完成这些函数（`map`、`reduce` 和 `filter`）所做的所有工作，但不建议使用循环来处理此类情况。

2.  我们在上面的示例中将 lambda 函数与 `map`、`reduce` 和 `filter` 函数一起使用，但我们也可以传递一个正式定义的函数名来代替 lambda 函数。

## Python 模块

Python 模块是具有 `.py` 扩展名的 Python 代码文件，其中包含 Python 代码块和语句。

模块有助于逻辑地组织特定于 Python 的代码，这也增加了代码的可读性。

Python 有各种内置模块，如系统模块、OS 模块、RE 等。在上一个主题中，当我们进行 `reduce()` 函数的示例时，我们使用了 `functools` 模块来访问和使用 `reduce()` 函数。

我们不仅可以使用内置函数，还可以创建和使用我们自定义的 Python 模块。在本章的下一部分中，我们将看到如何创建和使用自定义 Python 模块。

### 如何创建和使用 Python 模块

在本章的这一节中，我们将看到如何创建和使用 Python 模块。

### 创建 Python 模块

在 Python 中创建自定义模块的最简单方法是创建一个包含 Python 代码的文件，并将其扩展名设置为 `.py`；例如，要创建一个名为 `mypythonmodule` 的模块，你需要创建一个 `mypythonmodule.py` 并在此文件中编写所需的 Python 代码。

以下是包含 `trafficLightAction()` 和 `vehicleSpeedCheck()` 函数的 `mypythonmodule.py` 自定义 Python 模块。我们已经创建了我们的第一个 Python 模块。接下来，我们需要在我们当前的代码中使用这个模块。

**`mypythonmodule.py`**

![](img/Figure-6.11.jpg)

**图 6.11：** 自定义 Python 模块 Python 脚本

**使用 Python 模块**：使用 import 语句，我们可以在当前 Python 代码中导入其他模块，然后使用导入模块中的函数。编写 import 语句有多种方式；以下是一些方式：

**Import 语句**：我们需要使用 import 语句在当前 Python 代码中导入任何其他模块。以下是编写 import 语句的变体。我们可以根据需求选择其中任何一种。



1.  **`import module_name`**：这将导入完整的 Python 模块及其所有函数。

    ![](img/Figure-6.12.jpg)

    **图 6.12：** import module

    在此示例中，我们使用了关键字`import`来导入自定义模块`mypythonmodule`。

2.  **`import module1[, module2, module3…]`**：通过这种方式，我们可以在一条语句中导入多个模块。

    ![](img/Figure-6.13.jpg)

    **图 6.13：** Import multiple modules

    在此示例中，我们导入了两个 Python 内置模块并使用了它们的函数。

3.  **`import module_name as some_alias`**：在第一个示例中，每当我们使用导入的模块函数时，都必须给出模块的完整名称，而不是函数名（`mypythonmodule.vehicleSpeedCheck()`）。如果我们需要更改模块的某些目录结构，那么就需要在代码中到处进行更改，这不是一个好的做法。因此，为了解决这个问题，我们可以在导入模块时创建一个别名，然后可以使用该别名作为模块名称。

    ![](img/Figure-6.14.jpg)

    **图 6.14：** Import module with alias

    在此示例中，我们有一个使用别名`mypymod`导入的模块。这是导入模块的另一种方式。别名使代码更易于阅读。

**`from… import`和`from… import *`语句**：使用`from….import`语句，我们可以从模块中导入特定的对象，而`from…import *`将从导入的模块中导入所有对象。

在下面的示例中，我们从自定义模块中导入了`trafficLightAction`和`vehicleSpeedCheck`函数。

![](img/Figure-6.15.jpg)

**图 6.15：** An example of from…import …

这是导入模块及其函数最推荐的方式；我们不应该从一个模块导入所有函数，这会导致不必要的内存消耗。

**注意：在从其他模块导入对象时，始终建议只导入所需的属性。切勿使用导入所有内容的语句。这将导致更多的内存消耗。**

### 结论

在本章中，我们了解了如何在 Python 中编写函数，以及调用函数和向函数传递参数的各种方式。同时，熟悉了 Python 模块及其使用方法、自定义模块和内置模块。

在下一章中，我们将演示如何在 Python 中读写文件。

### 问题

1.  为什么我们需要 Python 中的函数？

2.  什么是 lambda 函数？编写一个用于两个数字相加的 lambda 函数。

3.  参数（parameter）和实参（argument）有什么区别？

4.  `map()`、`reduce()`和`filter()`函数的用途是什么？请用合适的例子解释。

5.  什么是 Python 模块？

6.  我们如何在另一个程序中导入和使用其他模块的函数？请使用 Python 代码通过合适的例子进行解释。

# 第 7 章

## 在 Python 中处理文件 I/O

在上一章中，我们学习了 Python 函数和模块，它们有助于以更可重用和模块化的方式编写 Python 代码。在日常工作中，从文本文件中读取信息并将数据写入这些文件以存储供将来使用或进一步下游处理是一种普遍需求。Python 提供了多种处理文件的方法和函数。因此，在本章中，我们将介绍如何在 Python 中读取、写入和操作文件。

### 结构

在本章中，我们将讨论以下主题：

*   打开文件及其各种模式

*   使用多种函数读取文件内容

*   Python 中文件的重要 I/O 函数

*   将内容写入文件

### 目标

学习本章后，你应该能够：

*   理解如何打开文件

*   理解各种文件打开模式

*   了解文件的重要 I/O 函数

*   将内容写入文件

### 在 Python 中打开文件

要使用 Python 打开文件，我们将有一个`open()`函数，我们将使用它来打开文件。

**语法**：

`fle_object = open(<file_path>,<file_mode>)`

这里，`<file_path>`是我们想要打开的文件名（`python_wiki.txt`），如果文件存在于 Python 代码的当前目录中，否则，我们需要提供从根文件夹开始的完整路径。

而`<file_mode>`是文件被打开的模式，例如`r`表示读取，`w`表示写入，`a`表示追加，等等。下面列出了各种文件模式：

| **文件模式** | **描述** |
| --- | --- |
| `R` | 只读模式，打开文件用于读取。 |
| `W` | 只写模式，打开文件用于写入内容。现有文件将被覆盖，但如果指定路径上不存在文件，则会创建一个新文件。 |
| `X` | 独占模式，打开文件用于独占创建。如果文件已存在，操作将失败。 |
| `A` | 追加模式，打开文件用于在文件末尾追加内容。如果文件不存在，也会创建一个新文件。 |
| `T` | 文本模式，以文本方式打开。 |
| `B` | 二进制模式，以二进制方式打开。 |
| `+` | 更新模式，打开文件用于读写。 |

**表 7.1：** 各种文件模式

以下是一个代码片段，演示如何使用 Python 方法打开文件：

![](img/Figure-7.1.jpg)

**图 7.1：** Open file

让我们理解给定的代码片段。在这里，这段代码的第 4 行，我们定义了一个名为`input_file_path`的变量，其中包含文件的完整路径。在此示例中，只给出了文件名（`python_wiki.txt`），因此程序将尝试在当前目录中查找此文件。如果您的文件不在当前目录中，可以为此提供一个绝对路径。在第 7 行，我们通过传递文件路径和工作模式（`r`表示仅读取模式）使用了`open()`函数，并创建了一个分配给变量`file_object`的对象。在第 13 行，我们使用了调用的 closed 方法（`file_object.closed`），因此如果文件连接是打开的，它将返回‘False’，否则返回‘True’。在我们的例子中，我们可以看到输出为 False，这意味着文件连接是活动的并准备使用。在第 16 行，我们使用模型方法打印文件操作模式，我们可以看到它返回了`r`，这是正确的，因为我们是以`r`模式打开此连接的。

### 在 Python 中关闭文件

完成与文件对象的工作后，我们应该关闭文件对象连接以释放资源。如果不关闭文件连接，您不会收到任何错误，但不建议这样做。要关闭文件连接，我们有`close()`方法。

由于始终建议在使用后关闭文件连接，以下示例演示了如何关闭活动的文件连接：

![](img/Figure-7.2.jpg)

**图 7.2：** Closing the file

在此示例中，我们可以看到在第 3 行我们使用了`close()`函数来关闭文件连接。现在，如果我们检查文件的连接状态，我们应该看到它已关闭，如第 7 行所示，它返回了‘True’，表示文件已关闭。

还有另一种使用“with”子句打开 Python 文件的方法，它将在使用后自动关闭文件连接。因此，您不需要显式关闭文件连接。下面的代码片段展示了如何使用“with”子句打开文件。

![](img/Figure-7.3.jpg)

**图 7.3：** Closing the file



在这个示例中，我们使用了另一种打开文件的方法，它包含一个`with`子句，因此在这种方法中，你无需显式地关闭文件。如果你使用此方法打开文件，一旦完成文件操作程序，文件连接会自动关闭，文件对象也会被销毁。我们可以通过查看此代码片段的输出来确认这一点。在第 8 行，你可以看到我们打印了文件对象连接状态，对于 closed 状态我们得到了`True`，因此可以确认，使用这种方法，关闭连接会自动处理。

所以，我们始终推荐使用这种方法。

### 在 Python 中读取文件内容

在 Python 中，要读取文件，我们需要打开一个文件以获得文件对象，然后根据我们的需求使用适当的方法：`read()`、`readline()`或`readlines()`。

下面是一个我们将用于演示其他概念的文本文件：

![](img/Figure-7.4.jpg)

**图 7.4:** `python_wiki.txt`

让我们看看以下用于从文本文件读取数据的函数：

*   `read()`：它逐字符读取数据。如果我们向此函数传递参数（要读取的字符数），它将从文件中读取指定数量的字符。但默认情况下，它将读取文件中的所有字符。以下代码片段演示了使用`read()`函数读取文件数据。

    ![](img/Figure-7.5.jpg)

    **图 7.5:** `read()`函数

    在这个示例中，我们使用了`read()`函数从输入文件读取数据。我们在`read()`函数中给出了 50 作为参数值，这意味着它将从文件指针的起始位置读取 50 个字符。我们可以在输出中看到这一点，它打印了数据。

*   `readline()`：此方法将从文件中读取当前行。以下是演示使用`readline()`函数读取文件数据的代码片段：

    ![](img/Figure-7.6.jpg)

    **图 7.6:** `readline()`函数

    在这个示例中，我们使用了`readline()`函数从文件读取数据。正如我们讨论过的，`readline()`函数从文件指针读取第一行，我们可以通过`print(data)`看到其输出。

*   `readlines()`：它返回文件中所有行的列表。以下是演示使用`readlines()`函数从文件读取数据的代码片段。

    ![](img/Figure-7.7.jpg)

    **图 7.7:** `readlines()`函数

    此示例显示它使用了`readlines()`函数来读取数据，该函数读取、流式处理并返回行的列表。

### 在 Python 中将内容写入文件

Python 有一个`write()`函数；我们可以使用此函数将内容写入文件。首先，我们需要使用`open()`函数并指定正确的模式（`w`、`a`等）来创建一个文件对象；之后，我们可以将内容字符串传递给写入函数，将数据写入文件。在下面的示例中，我们将首先向文件写入一些内容，然后读取同一个文件以验证数据是否已正确写入文件。

以下是演示将数据写入文件的代码片段：

![](img/Figure-7.8.jpg)

**图 7.8:** `write()`函数

我们使用了模式为`w`（写模式）的`open()`函数和`write()`函数将信息写入文件。

以下是上一个示例生成的文件：

![](img/Figure-7.9.jpg)

**图 7.9:** 包含写入数据的输出文件

以下是读取先前写入文件的代码片段：

![](img/Figure-7.10.jpg)

**图 7.10:** 读取输出文件

在这个示例中，我们使用`read()`函数读取了文件`output_file.txt`。

### 结论

在本章中，我们学习了如何在 Python 中进行文件 I/O 操作，读取文件的各种方式，如`open()`和`with`子句，以及如何将信息写入外部文件。我们还熟悉了打开文件的各种模式。

现在，我们已经掌握了足够的 Python 编程知识，可以学习使用 Python 工具进行数据分析了。

在下一章中，我们将学习各种数据分析概念及其工具。

### 问题

1.  编写在 Python 中读取文件（`emp.txt`）的伪代码。

2.  编写将字符串"Data Analysis using Python"写入文件`DataFile.txt`的伪代码。

3.  打开文件有哪些不同的模式？

4.  当我们需要打开文件时，使用`with` open 子句有什么好处？

5.  解释`read()`、`readline()`和`readlines()`方法的功能。

# 第 8 章

## 数据分析简介

在上一章中，我们学习了如何使用 Python 进行文件 I/O 操作。我们通过各种实践示例学习了使用 Python 读写文件。到目前为止，我们已经学习了核心 Python 编程的大部分基本构建模块，这是使用 Python 学习数据分析的基本前提。

当今时代是数据时代，数据每天都在快速增长。对于任何数据驱动的业务来说，深入了解其数据以做出改进的决策至关重要。因此，任何想要学习数据分析的人都有必要理解基本概念和方法。

本章将建立对数据分析基本概念的理解，这将帮助你理解什么是数据分析，以及正确完成数据分析所需遵循的基本步骤。

### 结构

在本章中，我们将讨论以下主题：

*   什么是数据分析？

*   数据分析与数据解析

*   为什么我们需要数据分析？

*   数据分析的类型

*   数据分析的流程

*   数据类型

*   Python 中的数据分析工具

### 目标

学习本章后，你应该能够理解以下内容：

*   数据分析的定义及其在商业中的重要性

*   数据分析的流程及其基本概念是什么？

*   不同的数据类型以及执行数据分析工作所需的各种工具

### 什么是数据分析

不同的数据科学家和数据分析师对数据分析的定义有不同的看法。但总的来说，我们可以说*数据分析是从原始数据中发现有用信息，以赋能数据驱动的商业决策的过程*。

根据维基百科——*数据分析是检查、清洗、转换和建模数据的过程，目标是发现有用信息、提供结论并支持决策*。

维基百科链接：[`en.wikipedia.org/wiki/Data_analysis`](https://en.wikipedia.org/wiki/Data_analysis)

如果我们从数据分析的实现或工作视角来看，它是一个包含一些顺序步骤的过程；通过应用这些步骤，我们将从原始数据中发现洞察。

### 数据分析与数据解析

在当今世界，数据分析和数据解析经常被互换使用，那么它们是相同的吗？答案是否定的，它们有不同的含义。这两个术语的词典定义如下：

**数据分析**：对某事物的元素或结构进行详细检查。

**数据解析**：对数据或统计数据进行系统性的计算分析。



数据分析是数据分析的一个子过程，它涉及收集、转换和检查数据，以揭示数据的深层洞察。我们分析过去的数据，以理解某些已发生活动背后的促成因素或原因。相比之下，数据分析则利用数据分析的结果，并进入更高层次的分析。它使用综合计算模型在更高层次上分析数据，预测未来的可能性。

简单来说，数据分析提供了关于发生了什么或当前趋势的洞察；然而，数据分析则提供了关于未来可能发生什么的洞察。

#### 为什么需要数据分析？

现在我们清楚地理解了数据分析的定义以及数据分析与数据分析的区别。然而，一个问题仍然存在：为什么我们需要数据分析？

如果我们观察自己的生活，我们经常有意或无意地进行数据分析，以做出日常决策。例如，要从电子商务网站购买任何产品，我们通常会查看该产品之前的客户评分和反馈。然后，在分析了产品评分、反馈和其他因素后，我们购买新产品。

在前面的例子中，我们审查和分析了与我们兴趣相关的可用数据，然后做出决定，这不过是一个简单的数据分析。

同样，数据分析帮助组织做出更好的决策，并使其业务更加有利可图。

因此，我们可以说数据分析是任何数据驱动业务决策的支柱。

#### 数据分析的类型

一般来说，数据分析有四种类型。以下是各种数据分析类型的详细信息和示例：

## 描述性数据分析

描述性分析是最常见和最基本的数据分析形式之一。描述性数据分析有助于发现业务中“*正在/已经发生/发生了什么？*”。通常，我们借助描述性数据分析来跟踪**关键绩效指标**（**KPIs**）、销售利润/亏损等。示例：发布每周销售报告。

##### 诊断性数据分析 – （为什么过去发生了某事？）

诊断性数据分析有助于找出“*为什么某事发生了？*”。一旦我们从描述性分析中获得了发生了什么的报告，诊断性数据分析帮助我们理解哪些因素导致了某事的发生。它比描述性分析更复杂。

**示例**：分析去年销售额较低的原因/因素。

##### 预测性数据分析 – （未来可能发生什么？）

预测性数据分析用于通过分析历史数据来预测或预测可能发生的情况，这帮助我们理解“*未来可能会发生什么？*”。例如，通过分析过去几年的销售报告，可以预测来年的销售额，但这项任务并不容易。它需要高级数据分析和**机器学习**（**ML**）。

**示例**：预测未来几年的失业率。

##### 规范性数据分析 – （我应该采取什么行动？）

预测性分析并不总是足以做出改进的业务决策；相反，我们需要纠正措施来改进决策。为此，规范性数据分析应运而生。规范性数据分析利用所有数据分析的结果。它将帮助找到“*应该采取什么行动？*”来应对问题或预测的问题。因此，它规定行动作为应对特定情况的解决方案。它需要高级机器学习和实时人工智能。

**示例**：出租车费用的动态定价取决于需求、天气和社会状况。

#### 数据分析的流程

现在，你已经清楚了数据分析及其类型。接下来，让我们看看数据分析中需要遵循的各种步骤。以下是数据分析过程中的不同步骤：

![数据分析流程图](img/Figure-8.1.jpg)

**图 8.1：** 数据分析流程图

##### 需求：收集与规划

在需求收集步骤中，我们理解问题陈述，并为数据分析任务设定目标。在这里，我们试图回答以下问题：

为什么我们需要数据分析？问题陈述的业务领域是什么？我们应该应用哪种类型的数据分析？我们需要处理哪些数据？数据可能存在哪些挑战/差距？以及如何克服这些挑战？

因此，这个阶段是为了理解/头脑风暴问题陈述及其领域，然后创建/规划数据分析过程的路线图。

## 数据收集

在这个步骤中，我们将从不同来源收集数据（来自网络、一些事务系统、来自用户的平面文件或来自传感器或机器的数据等）。在数据收集过程中，仅仅收集数据是不够的，数据的时间（在什么时间以及频率如何）也很重要。因此，在进行数据收集步骤时，请始终考虑这一点。

## 数据清洗

在数据收集步骤收集的数据是原始的；它可能包含一些损坏、无关或脏数据。例如，它可能包含空格、引号、不一致、损坏的记录，或与我们问题无关的部分/记录。

因此，在这里，我们将从收集的原始数据集中检测并移除损坏、不准确和无关的数据，并从中构建一个更干净的子集。

## 数据准备

在这里，在这个数据准备步骤中，我们操作数据并添加所需的派生变量（列/字段），使其准备好进行准确和一致的数据分析。例如，假设我们有一个用户的联系电话，带有国家代码（如 +91-1234567890）；现在，如果我们将其拆分为两列，`contact_number`（124567890）和`country`（印度），这里的国家就是一个派生列。

## 数据分析

我们将按照在需求收集和规划步骤中确定的最终方法和计划，分析先前准备好的数据。在这里，我们借助数据分析框架、工具和实用程序（如 Excel、R、SAS、Python、Hadoop、Spark 等）进行数据分析。

## 数据解释与结果总结

这是我们将解释数据分析步骤的结果，并通过总结发现来得出结论的地方。

## 数据可视化

数据可视化是最后一步。在这里，我们将借助适当的可视化图表（如条形图、直方图、饼图等）以图形方式呈现我们的发现和结论。

此外，我们必须在报告/仪表板中向高级管理层传达数据分析洞察，供其审查和了解。

## 数据类型

理解数据分析的不同数据类型至关重要。根据数据的组织结构，我们可以将数据分为以下三类：

##### 结构化数据

结构化数据具有固定的、预定义的和一致的结构。这种类型的数据对于分析最有效。例如，关系数据按行和列组织。

##### 半结构化数据

半结构化数据具有部分定义的结构。虽然它没有完整的关系数据，但理解数据结构和处理是可行的。例如，CSV 数据、JSON 数据、XML 数据等。

##### 非结构化数据



非结构化数据意味着数据没有预定义的结构。处理和存储这类数据有些复杂，我们需要一些高级的能力、工具和方法来分析和处理此类数据。例如，PDF、图像、文本日志、音视频数据等。

### Python 中的数据分析工具

Python 拥有许多用于数据分析、数据可视化和数据建模的库，例如 IPython、Pandas、NumPy、Matplotlib、Seaborn、Scikit-Learn、NLTK、Keras、TensorFlow 等。这些库并非本书全部涵盖的范围，但其中一些是数据科学和数据分析社区常用且重要的工具。

## IPython

IPython 是一个基于 Web 的交互式 Shell 笔记本，支持多种编程语言，但主要用于 Python，以编写、测试和执行 Python 程序来分析和可视化数据。

### Pandas

Pandas 是一个非常流行的数据分析和数据探索库，它提供了数据的结构化表示。它能轻松地进行数据操作、清洗、聚合、合并等。

## NumPy

NumPy 是一个用于执行基于数组和向量的数学运算的基础库。

## Matplotlib

Matplotlib 库是一个被广泛使用的数据可视化库。它帮助我们以各种可视化图形呈现数据，例如折线图、条形图、直方图等。

### 结论

在本章中，我们加深了对数据分析概念的理解。我们学习了什么是数据分析，以及它对于做出数据驱动决策的重要性。我们了解了不同的数据分析类型以及数据分析过程中的不同步骤。

此外，我们学习了三种数据类型，并对不同的数据分析工具有了一些了解。

接下来的章节将通过丰富的实践示例深入探索数据分析库 Pandas。Pandas 在方法和功能方面非常丰富，对于进行数据分析至关重要，因此如果我们想使用 Python 进行数据分析，学习它是必不可少的。

### 问题

1.  什么是数据分析，为什么它很重要？

2.  数据分析有哪些不同的类型？

3.  列举一些有助于数据分析任务的 Python 库。

4.  根据组织结构，数据有哪些不同的类型？

5.  数据分析过程有哪些不同的步骤？

# 第 9 章

## 介绍 Pandas

在上一章中，我们学习了数据分析的基础知识，例如什么是数据分析、它的类型以及执行数据分析任务的不同步骤。此外，我们还简要介绍了 Python 中的数据分析工具/实用程序。对所有这些概念有良好的理解对于执行任何数据分析任务都非常重要且有帮助。

本章将深入探讨一个被广泛使用的数据分析库——pandas。它使得 Python 中的数据分析变得简单，并拥有丰富的特性和功能集合。

### 结构

在本章中，我们将讨论以下主题：

*   什么是 pandas？

*   为什么使用 pandas？

*   Pandas 数据结构

*   使用 Python 集合创建 pandas 数据框

*   将数据从外部文件导入 pandas 数据框

    *   从 CSV 文件导入数据

    *   从 Excel 文件导入数据

    *   从 JSON 文件导入数据

*   探索 DataFrame 的数据

*   从 DataFrame 中选择和过滤数据

*   pandas DataFrame 中的数据清洗

    *   处理重复数据

    *   处理数据中的缺失值

*   分组和聚合

*   排序和排名

*   在 DataFrame 中添加/追加行/列

*   从 DataFrame 中删除/删除行/列

*   连接数据框

*   合并/联接数据框

*   将数据框内容写入外部文件

    *   写入 CSV 文件

    *   写入 Excel 文件

    *   写入 JSON 文件

### 目标

学习本章后，你应该能够：

*   了解 pandas。

*   使用 pandas 数据结构。

*   从 Python 集合创建 DataFrame。

*   从不同的外部文件（CSV、EXCEL 和 JSON）加载数据。

*   使用 pandas 的基本函数探索、选择和过滤数据。

*   了解如何处理 DataFrame 中的重复数据和缺失值。

*   对数据进行分组、聚合、排序和排名。

*   在 DataFrame 中追加和删除行或列。

*   连接、合并和联接数据框。

*   将数据框内容写入外部文件（CSV、EXCEL 和 JSON）。

### 定义 pandas 库

Pandas 是一个用于 Python 的开源数据分析库。

根据 pandas 的官方文档：`pandas` 是一个开源的、BSD 许可的库，为 `Python` 编程语言提供高性能、易于使用的数据结构和数据分析工具。

### 为什么我们需要 pandas 库？

为什么我们需要 pandas，数据分析如何让生活更轻松？让我们通过一个简单的问题，分别使用和不使用 pandas 来解决它，以理解这一点。

假设我们得到了一个包含员工详细信息的输入文件，例如 `emp_name`、`emp_salary`、`emp_department` 等。现在，我们需要找出每个部门员工工资的总和（或按部门计算的工资总和）。

以下是使用两种方法解决此问题的方案：

1.  第一种方法使用核心 Python 编程来解决，不使用 pandas 库。

2.  在第二种方法中，我们使用 pandas 库来解决问题。

如果我们观察以下解决方案，不言而喻，方法一的代码行数大约是方法二的四倍，而方法二计算以下解决方案所需的时间更少。

因此，现在可以清楚地看到，与核心 Python 编程相比，pandas 在执行数据分析工作时相当有用、简单且快速。

![](img/Figure-9.1.jpg)

**图 9.1：** 解决方案 - 未使用 pandas 库

![](img/Figure-9.2.jpg)

**图 9.2：** 解决方案的输出 - 未使用 pandas 库

现在，让我们看看使用 pandas 库的解决方案：

![](img/Figure-9.3.jpg)

**图 9.3：** 使用 pandas 库的解决方案

![](img/Figure-9.4.jpg)

**图 9.4：** 使用 pandas 库的解决方案的输出

### Pandas 数据结构

我们将从 pandas 中数据结构的简要、非全面概述开始。以下是 pandas 中重要的数据结构：

1.  **Series**

    Pandas series 是一个带索引标签的一维数组，更专业的术语是，这些标签也被称为轴索引。因此，换句话说，pandas series 是带有轴索引的一维对象集合。

    *   **创建 pandas series**

        我们有函数 `pandas.Series(data,index=index)`，它可以创建一个 pandas series。在下面的示例中，我们从 Python 列表创建了一个 pandas series。

        ![](img/Figure-9.5.jpg)

        **图 9.5：** Pandas series

2.  **DataFrame**

    Pandas DataFrame 是一个具有二维标签的数据结构，一个是轴索引（行标签），第二个是轴列（列标签）。我们可以将其视为 SQL 中的表，其中数据按行和列组织。DataFrame 是 pandas 最常用的数据结构。在本章的下一部分，我们将探索 pandas DataFrame 的各种特性和功能。

    *   **创建 pandas DataFrame**

        在 pandas 库中，我们有函数 `Pandas.DataFrame(data,index=index,columns=[column(s)])`，可用于创建 pandas DataFrame。在以下示例中，我们从 Python 列表和 Python 字典创建了 pandas DataFrame：



如果你看第一个示例，我们使用 Python 列表创建了 DataFrame，我们传递了 ‘number’ 作为列名（`Pandas.DataFrame(num_list, columns = [‘number’])`），但我们在函数中没有将索引作为参数传递。因此，pandas 自动为 DataFrame 分配了索引标签 [0,1,2,3,4]，现在我们知道，如果我们没有传递索引标签或列标签，pandas 会自动创建它们。

**编码示例**

从 Python 列表创建 pandas DataFrame：

![](img/Figure-9.6.jpg)

**图 9.6：** 从 Python 列表创建 pandas DataFrame

从 Python 字典创建 pandas DataFrame：

![](img/Figure-9.7.jpg)

**图 9.7：** 从 Python 字典创建 pandas DataFrame

### 从外部文件加载数据到 DataFrame

Pandas 库提供了多种函数，用于从不同文件读取和加载数据到 DataFrame。以下是从常用文件格式（如 CSV、EXCEL 和 JSON）加载数据的示例：

*   **从 CSV 加载数据到 DataFrame：**

    CSV 是 **Comma Separated Values** 的缩写，因此，CSV 文件通常包含逗号分隔的值。下面是一个带有表头的 CSV 文件的快照：

    ![](img/Figure-9.8.jpg)

    **图 9.8：** CSV 文件

    我们在 pandas 库中有 `read_csv()` 函数，用于通过读取 CSV 文件中的数据来创建 DataFrame。处理 CSV 文件可能有多种场景；其中一些如下：

    *   包含表头信息的 CSV 文件

    *   没有表头信息的 CSV 文件

    *   使用除逗号（“,”）以外的其他字符作为分隔符，例如管道符（“|”）

    我们将看到上述所有情况的实践示例。

*   **从带有表头的 CSV 文件加载数据到 DataFrame**

    `read_csv()` 函数自动将第一行作为表头，并相应地为 DataFrame 分配列名。下面是一个带有表头的 CSV 的快照。现在，我们将从该文件加载数据到 DataFrame。

    **输入 CSV 文件快照：**

    ![](img/Figure-9.9.jpg)

    **图 9.9：** 输入 CSV 文件

    以下代码片段用于导入/加载 CSV 文件并显示 DataFrame 的前五行。

    ![](img/Figure-9.10.jpg)

    **图 9.10：** 导入 CSV 文件并创建 pandas DataFrame

*   **从没有表头的 CSV 文件加载数据到 DataFrame：**

    如果 CSV 文件没有表头，我们必须在调用 `read_csv()` 函数时将表头或列详细信息作为参数传递，以将数据从 CSV 加载到数据框。函数形式如下 – `Pandas.read_csv(<Input_CSV_file_Path>,names = [col1,col2…coln])`。如果文件既没有表头，也没有为 names 关键字应用值，那么默认情况下，pandas 会将第一行的值作为列名分配给 DataFrame。

    下面是一个没有表头的 CSV 文件的快照。现在，我们将从该文件加载数据到 DataFrame。

    **没有表头的输入 CSV 文件快照**

    ![](img/Figure-9.11.jpg)

    **图 9.11：** 没有表头的输入 CSV 文件

    以下代码片段用于导入/加载上述 CSV 文件并显示 DataFrame 的前五行：

    ![](img/Figure-9.12.jpg)

    **图 9.12：** 导入 CSV 文件（没有表头）并使用自定义表头创建数据框

*   **从管道符（“|”）分隔的文件加载数据到 DataFrame**

    如果一个平面文件包含的数据使用除逗号（“,”）以外的其他字符分隔，那么要将该文件加载到 DataFrame，需要在调用 `read_csv()` 函数时显式指定分隔符作为参数。

    下面是一个管道符分隔文件的片段，现在我们将从该文件加载数据到 DataFrame：

    **输入文件片段**

    ![](img/Figure-9.13.jpg)

    **图 9.13：** 管道符分隔的输入文件

    以下代码片段用于将上述管道符分隔文件中的数据导入/加载到 DataFrame 并显示前五条记录。

    ![](img/Figure-9.14.jpg)

    **图 9.14：** 导入管道符分隔的输入文件并创建 pandas DataFrame

    以下是此代码的输出：

    ![](img/Figure-9.15.jpg)

    **图 9.15：** 示例输出

*   **从 Excel 文件加载数据到 DataFrame**

    要从 Microsoft Excel 文件加载数据到 DataFrame，我们有 `read_excel()` 函数。形式如下 – `pd.read_excel(<excel_file_path>,sheet_name=<excel_sheet_name>)`

    以下代码片段用于将 Excel 数据加载到 DataFrame 并显示前五行：

    ![](img/Figure-9.16.jpg)

    **图 9.16：** 将 Excel 数据导入 pandas DataFrame

*   **从 JSON 文件加载数据到 DataFrame：**

    JSON 文件格式是跨系统和平台常用的文件格式。它以键值对和有序列表的形式组织数据。以下是一个 JSON 文件的片段：

    ![](img/Figure-9.17.jpg)

    **图 9.17：** 输入 JSON 文件示例

    我们在 pandas 库中有 `read_json( )` 函数，用于将 JSON 文件数据加载到 DataFrame。

    让我们看下面的代码片段，其中我们从数据框加载数据并显示其前五行：

    ![](img/Figure-9.18.jpg)

    **图 9.18：** 将 JSON 文件导入 pandas DataFrame

### 探索 DataFrame 的数据

到目前为止，我们对 pandas DataFrame 以及如何创建它们有了很好的了解。现在，我们将学习一些用于探索 DataFrame 数据的基本函数。

以下是 pandas 库的一些重要函数/方法：

*   **DataFrame.shape**

    `shape` 将返回一个包含 DataFrame 行数和列数的元组。以下是演示此功能的代码片段：

    ![](img/Figure-9.19.jpg)

    **图 9.19：** DataFrame 的 shape 方法

*   **DataFrame.head(n)**

    `head(n)` 函数返回一个包含输入 DataFrame 前 n 行的 DataFrame。以下是演示此函数的代码片段：

    ![](img/Figure-9.20.jpg)

    **图 9.20：** head() 函数

*   **DataFrame.tail(n)**

    `tail(n)` 函数返回一个包含输入 DataFrame 最后 `n` 行的 DataFrame。以下是演示此函数的代码片段：

    ![](img/Figure-9.21.jpg)

    **图 9.21：** tail() 函数

*   **DataFrame.info()**

    `info()` 函数打印数据框信息，如索引、列、非空值等。以下是演示此函数的代码片段：

    ![](img/Figure-9.22.jpg)

    **图 9.22：** info() 函数

*   **DataFrame.describe()**

    `describe()` 函数生成描述性统计信息。默认情况下，它返回数值列的统计信息，但如果显式地将其应用于其他类型（如字符串列），它将生成相应的统计信息。以下是演示此函数的代码片段：

    ![](img/Figure-9.23.jpg)

    **图 9.23：** Describe() 函数

    以下代码片段用于对非数值列执行 `describe()`：

    ![](img/Figure-9.24.jpg)

    **图 9.24：** describe() 函数 - 非数值

*   **DataFrame.dtypes：**

    `dtypes()` 函数返回 DataFrame 中的数据类型。以下是演示此函数的代码片段：

    ![](img/Figure-9.25.jpg)

    **图 9.25：** dtypes() 函数

*   **DataFrame.columns**

    `columns` 方法返回 DataFrame 的列标签。以下是演示此函数的代码片段：

    ![](img/Figure-9.26.jpg)




**图 9.26：** columns 方法

### 从 DataFrame 中选择数据

从 pandas DataFrame 中选择和过滤数据有多种方法。其中一些（如 `DataFrame.head(n)`、`DataFrame.tail(n)` 等）我们已经在本章上一部分讨论过。我们可以使用以下方法根据需要选择和过滤数据：

*   **选择列子集的数据**

    要从所有列中选择列的子集，我们可以使用类似 `<dataframe name>[ [col1,col2…]]` 的函数。这将返回一个包含所选列的 DataFrame。以下是一个示例，我们将从 `emp_df` 中选择姓名和城市，并显示返回 DataFrame 的前五行。

    **代码示例**

    ![](img/Figure-9.27.jpg)

    **图 9.27：** 从数据框中选择特定列的值

*   **使用简单条件选择数据**

    这类似于在 SQL 中使用 'where' 子句从表中选择一些数据。同样，在 pandas 中，我们也可以根据某些条件从 pandas DataFrame 中选择数据。例如，从员工数据框 (`emp_df`) 中，我们想要获取所有城市为 Sanzeno 的记录（即，city = Sanzeno）。以下是一个根据条件选择数据的示例：

    **代码示例**

    ![](img/Figure-9.28.jpg)

    **图 9.28：** 使用简单条件从数据框中选择数据 - 示例#1

    让我们再举一个例子来进一步探讨。例如，假设我们现在需要从数据框 `emp_df` 中选择所有工资低于 $6000 的员工姓名。以下是我们执行相同操作的代码片段：

    **代码示例**

    ![](img/Figure-9.29.jpg)

    **图 9.29：** 使用简单条件从数据框中选择数据 – 示例#2

*   **使用多个条件选择数据**

    有时，仅根据简单条件选择数据不足以满足我们的需求。在实际问题中，我们必须通过应用多个条件来选择数据。我们将在以下内容中看到此类情况：

    **情况 1：条件 1 且 条件 2：**

    我们经常需要同时应用两个或更多条件来选择数据。例如，假设我们需要从 `emp_df` 中选择所有满足以下条件的记录：

    **条件 1**：工资小于或等于 $10000。

    **条件 2**：城市是 Sanzeno。

    因此，在 AND 条件的情况下，我们只能选择同时满足这两个条件的记录。以下是一个演示此情况的示例：

    **代码示例**

    ![](img/Figure-9.30.jpg)

    **图 9.30：** 情况 #1：条件 1 且 条件 2

    **情况 2：条件 1 或 条件 2**

    假设我们需要从 `emp_df` 中提取满足以下条件的记录：

    **条件 1**：工资小于或等于 $5000。

    **条件 2**：城市是 Sanzeno。

    因此，在这种情况下，我们可以选择满足条件 1 或条件 2 的记录。这种条件的排列是 OR，意味着如果任何一个条件为 True 或通过，我们就会选取该记录。以下是一个演示情况 #2 (OR) 的示例：

    ![](img/Figure-9.31.jpg)

    **图 9.31：** 情况 #2：条件 1 或 条件 2

### pandas DataFrame 中的数据清洗

为了获得无偏、准确和一致的结果，数据必须没有重复值/记录、缺失值、无关数据点等杂质，这一点至关重要。因此，为了解决数据问题，我们可以操作并修复这些杂质，或者移除这些不良数据记录。在 pandas 中，我们有各种用于数据清洗任务的函数/方法。其中一些重要的方法/函数如下：

*   **处理重复数据**

    数据中的重复是一个普遍问题；它占用更多空间来保存相同的记录，并可能导致结果洞察不准确。因此，最好从我们的数据中移除这些重复记录。但在移除它们之前，首先识别重复记录并理解考虑任何记录为重复的不同方式至关重要。

*   **如果完整记录是重复的**

    重复记录意味着如果多条记录在所有列上具有相同的值。在以下代码片段中，`employee_id = 149` 有重复记录：

    ![](img/Figure-9.32.jpg)

    **图 9.32：** 如果完整记录是重复的

*   **列子集具有重复值**：在这里，如果 DataFrame 的一个或多个列子集（我们可以称这些列为关键列）而不是所有列具有重复值，我们将考虑一条记录为重复。在以下示例中，`employee_id =111` 有多个列具有相同的值，但并非所有列都相同。

    ![](img/Figure-9.33.jpg)

    **图 9.33：** 一个或多个列具有重复值

    以下是从 DataFrame 中识别和删除重复记录的示例。

    **获取数据中存在的重复记录数量。**

    在 *示例 1* 中，我们将对整个数据框应用 `duplicated()` 函数，这意味着如果两条或两条以上记录在所有列上具有相同的值，则认为该记录重复，而在 *示例 2* 中，我们通过传递数据框列的子集来使用 `duplicated()`，因此如果记录在关键列的子集上具有相同的值，它将认为该记录重复。

    ![](img/Figure-9.34.jpg)

    **图 9.34：** 重复行计数

    **显示重复记录**

    以下示例显示了 DataFrame 中 `employee_id` 列具有重复值的记录。

    ![](img/Figure-9.35.jpg)

    **图 9.35：** 打印数据框中的重复记录

    **删除/丢弃重复记录**

    要摆脱重复记录，我们可以从 DataFrame 中删除它们。我们可以借助 `drop_duplicates()` 函数来完成。如果我们没有向此函数传递任何子集列列表，它将只从数据框中删除那些在所有列上值都重复的记录，但如果我们传递了关键列列表，它将只删除在指定列上值显示重复的记录。在以下示例中，我们将从数据框中删除所有重复行；`employee_id` 列的重复值：

    ![](img/Figure-9.36.jpg)

    **图 9.36：** 删除重复行

*   **处理数据中的缺失值**

    处理缺失值是一项非常关键和必要的任务。最直接的方法是从 DataFrame 中删除具有缺失值的记录。但这无济于事，因为在所有情况下，我们可能会丢失数据中的一些重要事实。因此，另一种方法是为缺失数据填充值，并且没有单一或固定的方法来找到这些值。它取决于几个因素，例如问题的类型、其领域、业务需求，或者它将如何影响我们的结果。在 pandas 中，我们有一系列很好的函数/方法来处理 DataFrame 中的缺失数据。

*   **删除具有缺失数据的行**

    在 pandas 中，我们有 `dropna()` 函数来删除具有缺失值的行。我们可以使用此函数并配合各种选项，例如：

    *   如果所有列都有缺失值 (`dropna(how=’all’)`…)

    *   如果任何列有缺失值 (dropna(how=’any’)…

    *   如果列子集或指定列有缺失值 (`drop_na(subset=[col1,col2…]`)…

    以下是相同内容的示例：

    **示例**：使用 `dropna(how=’all’)`

    ![](img/Figure-9.37.jpg)

    **图 9.37：** 使用 dropna(how=’all’) 删除行

    **示例**：使用 `dropna(how=’any’)`

    ![](img/Figure-9.38.jpg)





#### 填充缺失值

如前所述，从 DataFrame 中删除含有缺失值的记录并非总是有益的。在许多情况下，我们需要推断一些值来填充或替代缺失数据。因此，要填充缺失值，我们可以使用 `fillna()` 或 `replace()` 函数。这些函数可以根据我们的需求配合各种选项使用。以下是从一个包含缺失值的 Python 字典创建 DataFrame `df` 的代码片段。

![](img/Figure-9.40.jpg)

**图 9.40：** 使用字典创建示例数据框

在上面的 DataFrame 中，所有 **非数字** (**NaN**) 表示缺失值。在 pandas 中，NaN 是缺失值（表示零、空白或空格，而 NA 不会被 pandas 视为缺失值）。

让我们看看如何使用 `fillna()` 和 `replace()` 函数来填充/替换 DataFrame 中的值。

##### `DataFrame.fillna()`

我们可以如下使用此函数：

*   `DataFrame.fillna(<要填充的值>)`

    传入 `fillna()` 函数的任何值默认情况下都会替换所有 NaN。请参见以下示例，其中所有 NaN 值都被填充为 `MissingValue`。

    ![](img/Figure-9.41.jpg)

    **图 9.41：** 使用 fillna()填充缺失值

    这里，我们可以看到代码片段，其中我们使用 `fillna()` 函数来填充 DataFrame 中的 NaN 值。第 5 行是一个自定义显示函数，用于显示输入数据框，第 6 行将显示应用 `fillna()` 函数后的数据框 `df_fillna`。以下是输出截图：

    ![](img/Figure-9.42.jpg)

    **图 9.42：** fillna()函数演示的输出

*   `DataFrame.fillna(method = 'ffill')`

    如果我们使用前向填充方法选项与 `fillna()`，所有 NaN 值将被填充为该列的前一个值。以下示例演示了这一点：

    ![](img/Figure-9.43.jpg)

    **图 9.43：** fillna(method='ffill')的输出

*   `DataFrame.fillna(method = 'bfill')`

    如果我们使用“后向填充”选项与 `fillna()`，所有 NaN 值将从其列的下一个值开始填充。以下示例演示了这一点：

    ![](img/Figure-9.44.jpg)

    **图 9.44：** fillna(method='bfill')的输出

*   `fillna()` 与 `mean()`, `median()`, `mode()` 结合使用

    我们可以使用 `fillna()` 函数的统计函数来用更合适的值填充缺失值。例如，假设我们在薪资列中发现了一些缺失值。在这种情况下，用某个常量值填充并不好；相反，用所有薪资的平均值或中位数来填充会更合适。请参见以下示例，我们将使用 `mean()`, `median()` 和 `mode()` 函数来处理缺失值：

    以下示例演示了如何将 `fillna()` 函数与特定列值的 `mean()` 结合使用。

    ![](img/Figure-9.45.jpg)

    **图 9.45：** fillna()与 mean()结合使用的输出

    以下示例演示了如何将 `fillna()` 函数与特定列值的 `median()` 结合使用：

    ![](img/Figure-9.46.jpg)

    **图 9.46：** fillna()与 median()结合使用的输出

    以下示例演示了如何将 `fillna()` 函数与特定列值的 `mode()` 结合使用。

    ![](img/Figure-9.47.jpg)

    **图 9.47：** fillna()与 mode()结合使用的输出

## `DataFrame.replace()`

如果你观察了前面关于 `fillna()` 函数的示例，它只处理 NaN 值（因为 pandas 将 NaN 视为缺失值）；它不会替换像‘NA’、0、空白/空格这样的值，但在实际问题案例中，这些值也可能被视为缺失。例如，我们有一个城市列，但某些单元格是空白/空格，或者薪资列是 0，这也应该被视为缺失值。因此，如果我们能使用 `replace()` 函数将这些值替换为其他值，我们需要在此函数中传递 `旧值` 和 `新值`，以通过替换 `旧值` 来获得 `新值`。以下是演示如何使用各种选项实现此 `replace()` 函数的示例。

以下示例演示了 `replace()` 函数在所有列上的使用：

![](img/Figure-9.48.jpg)

**图 9.48：** replace()函数 - 用于所有列

以下示例演示了 `replace()` 函数在特定列上的使用：

![](img/Figure-9.49.jpg)

**图 9.49：** replace()函数 - 一次用于特定列

#### 分组与聚合

每当我们需要从数据中获取摘要时，可以使用分组和聚合函数。对于分组，pandas 有 `groupby()` 函数；对于聚合，它有各种函数，如 `min()`, `max()`, `count()`, `sum()` 等。根据我们的需求，我们可以选择最合适的函数并使用它们。

##### 分组

让我们了解如何使用 `groupby()` 函数。在以下示例中：

**步骤#1**：在此步骤中，我们需要将 `emp_agg.csv` 文件导入到 `emp_df` 数据框中。

**步骤#2**：在此步骤中，调用 `groupby()` 函数，参数为‘Department’，并打印分组对象，这将为 Department 列创建一个分组对象，其中该列的所有不同值将代表分组键。

**步骤#3**：在此步骤中，我们将打印分组对象中的所有分组键。

![](img/Figure-9.50.jpg)

**图 9.50：** groupby()函数的使用和显示分组

因此，如果你想对一个或多个列进行分组，可以使用函数 `groupby()`，格式为：`DataFrame.groupby([col1,col2…con])`

##### 聚合

让我们讨论如何将聚合函数与 `groupby()` 函数一起使用。语法将类似于 `DataFrame.groupby([col1,col2…]).<聚合函数>()`。我们可以将聚合函数应用于分组数据以获得聚合结果。例如，假设我们需要显示每个部门的薪资。在这种情况下，我们首先需要对部门列的数据进行分组，然后对 `Salary` 列应用聚合函数 `sum()`。以下是此示例：

![](img/Figure-9.51.jpg)

**图 9.51：** groupby()与聚合函数 sum()结合使用

还有另一种编写聚合语句的方式；我们可以使用 `agg({聚合函数 1(),聚合函数 2()…})` 而不是直接在分组数据上调用聚合函数。正如你在以下示例中看到的，我们使用 `agg()` 函数解决了相同的查询。我们可以通过在 `agg()` 函数内传递字典来调用聚合函数。

![](img/Figure-9.52.jpg)

**图 9.52：** 使用 agg()将 groupby()与多个聚合函数结合使用

#### 排序与排名

我们经常有这样的需求：必须按某种顺序排列数据或对数据进行排名。例如，按升序获取薪资，或根据学生获得的分数进行排名。因此，为了进行此类活动，pandas 提供了排序和排名函数。我们将通过示例来讨论它们。

##### 排序




### Pandas 数据操作

Pandas 提供了 `sort_index()` 和 `sort_values()` 函数来对数据进行排序。函数 `sort_index()` 将根据数据框的索引值对数据进行排序，而 `sort_values()` 将根据列值对数据进行排序。默认情况下，这些函数将按升序对数据进行排序。

在以下示例中，我们使用 `sort_index()` 函数对数据进行了排序。如果查看输入数据框，索引值为 1,4,2,3，但使用 `sort_index()` 后，它会对数据框进行排序，在输出数据框中，索引值变为 1,2,3,4。

![](img/Figure-9.53.jpg)

**图 9.53：** 使用 `sort_index()`

函数 `sort_values()` 将根据列值对数据进行排序；在以下示例中，我们根据 `emp_id` 列的值以升序对输入数据框的数据进行了排序。

![](img/Figure-9.54.jpg)

**图 9.54：** 使用 `sort_values()`

如果查看前面的示例，默认情况下所有排序都是按升序进行的。但要获得降序排列的排序数据，我们必须将 `ascending=False` 作为参数传递给升序排序函数。在以下示例中，我们根据 `emp_id` 以降序（即从高到低）对数据进行了排序。

![](img/Figure-9.55.jpg)

**图 9.55：** 使用 `sort_values()` 进行降序排序

#### 排名

对于排名，我们有 `rank()` 函数。此函数从 1 开始为列的值分配排名。`rank()` 函数也有选项可以按升序和降序对数据进行排序。以下是相关示例：

![](img/Figure-9.56.jpg)

**图 9.56：** 使用 `rank()` 函数

在此示例中，它根据值的升序分配排名，即从低到高。

让我们看看如何从高到低分配排名；以下是相关示例，我们在 `rank` 函数中传递 `ascending=False`，从而将排名从高到低分配。

![](img/Figure-9.57.jpg)

**图 9.57：** 使用 `rank()` 函数进行降序排名

#### 向 DataFrame 添加行

使用 `append()` 函数，我们可以在现有数据框中添加新行。

我们可以将新行作为字典、Pandas Series 或 `Pandas.DataFrame` 传递给此函数。假设以下 DataFrame 是现有数据框，我们需要向此数据框添加新行。

**输入 DataFrame**：

![](img/Figure-9.58.jpg)

**图 9.58：** 使用字典创建示例数据框

以下示例展示了如何向上述 DataFrame `df` 添加一个字典类型的新行。

![](img/Figure-9.59.jpg)

**图 9.59：** 在现有数据框中添加新行

以下示例展示了如何向上述 DataFrame `df` 添加一个 Pandas Series 类型的新行。

![](img/Figure-9.60.jpg)

**图 9.60：** 在现有数据框中添加 Pandas Series 类型的新行

以下示例展示了如何向现有 DataFrame `df` 添加一个 Pandas DataFrame 类型的新行。

![](img/Figure-9.61.jpg)

**图 9.61：** 在现有数据框中添加 Pandas DataFrame 类型的新行

#### 向 DataFrame 添加列

我们可以使用以下方式在现有数据框中添加新列：

##### 添加具有一个常量值的新列

如果需要通过为所有记录分配固定的常量值来向 Pandas DataFrame 添加新列，可以遵循以下方法。

![](img/Figure-9.62.jpg)

**图 9.62：** 在现有数据框中添加具有默认值的新列

在前面的示例中，我们通过为该列分配常量字符串值 (`New_value`) 添加了一个名为 `constant_value_col` 的新列。

##### 添加具有值列表的列

有时，我们需要向数据框添加一个具有预定义不同值（值列表）的新列。在这种情况下，我们可以遵循以下方法。

![](img/Figure-9.63.jpg)

**图 9.63：** 在现有数据框中添加具有值列表的新列

在前面的示例中，我们通过分配列表值 [1,2,3,4] 添加了一个名为 `new_col` 的新列。

##### 通过应用转换逻辑添加列

这是数据分析中的一个常见场景，我们需要通过应用一些转换函数来填充其值，从而向现有数据框添加新列。例如，假设我们有一个包含员工薪资详情的数据框。现在，我们需要通过将所有员工的薪资增加百分之十来添加一个名为 `updated_salary` 的新列。我们可以使用 `apply()` 函数来执行此操作。

`apply()` 函数允许我们编写自定义 Python 函数，并将其应用于数据框或其任何一列。

以下是此操作的代码示例。在此示例中，首先我们创建了数据框 `df`，并编写了一个 Python 函数 `sal_with_10_percent_hike()`，该函数将通过在旧薪资基础上增加 10% 来返回新薪资。之后，我们使用 `apply()` 函数传递 Python 自定义函数，并将值分配给名为 `updated_salary` 的新列。

![](img/Figure-9.64.jpg)

**图 9.64：** 添加新列并使用转换函数为其赋值。

以下屏幕截图显示了此代码示例的输出：

![](img/Figure-9.65.jpg)

**图 9.65：** 执行代码的输出

我们也可以在这里使用 lambda 函数，而不是常规的 Python 函数。请参阅以下示例，以了解如何使用 lambda 函数实现相同的功能。

![](img/Figure-9.66.jpg)

**图 9.66：** 执行代码的输出。

以下是此示例的输出：

![](img/Figure-9.67.jpg)

**图 9.67：** 示例的输出

这里建议尽可能使用 lambda 函数，每当需要在数据框上应用自定义函数以满足需求时。

#### 从 DataFrame 中删除行/列

Pandas 提供了 `drop()` 函数来从 DataFrame 中删除行或列。我们需要在此 `drop()` 函数中传递索引标签和轴信息（axis=0 表示行，axis=1 表示列）以删除行或列。让我们通过下面的编码示例来理解这一点。

在以下示例中，我们删除了索引为 2 的行。

![](img/Figure-9.68.jpg)

**图 9.68：** 使用 `drop()` 函数 - 从数据框中删除行

以下是此示例的输出：

![](img/Figure-9.69.jpg)

**图 9.69：** 示例的输出。

现在，让我们看看如何从 DataFrame 中删除列。在以下代码片段中，我们从 DataFrame 中删除了 `sal` 列。因此，我们需要在 `drop()` 函数中传递 `column_name` 和 `axis=1`。但在这里，你可以看到另一个选项。我们使用了 `inplace=True`，这意味着它将首先删除列，然后用新结果更新现有数据框（请参阅前面从 DataFrame 中删除行的示例，其中我们没有使用此函数）。因此，我们将输出捕获到一个名为 `new_df` 的新 DataFrame 中。

![](img/Figure-9.70.jpg)

**图 9.70：** `drop()` 函数 - 从数据框中删除列。

以下是此示例的输出：

![](img/Figure-9.71.jpg)

**图 9.71：** 示例的输出。

#### 连接数据框

我们有 `concat()` 和 `append()` 函数来连接 Pandas DataFrame 或 Series 对象。



要使用`concat()`，我们必须传递数据框对象列表和轴信息。默认情况下，它考虑`axis=0`。如果我们没有指定任何轴，它将尝试将下一个数据框追加到前一个数据框的底部。我们将通过一些实践示例来探索这些函数。

以下是代码片段，我们创建了三个数据框`df1`、`df2`和`df3`，我们将用它们来理解连接示例：

![](img/Figure-9.72.jpg)

**图 9.72：** 示例数据框

现在，看以下示例，我们使用函数`concat()`的默认选项连接`df1`和`df2`。

![](img/Figure-9.73.jpg)

**图 9.73：** 使用默认选项的`concat()`函数

在这个例子中，我们连接了`df1`和`df2`并得到了一个新的数据框，但如果你观察结果，我们可以看到索引值是从两个数据框中保留下来的。假设我们希望结果中的索引为`[0,1,2,….N-1]`，那么在这种情况下，我们可以使用`ignore_index=True`选项。以下是演示这一点的示例：

![](img/Figure-9.74.jpg)

**图 9.74：** 使用`ignore_index=True`的`concat()`函数

现在，让我们再看一个如何使用`axis=1`选项的例子。在下面的例子中，我们使用`axis=1`选项连接`df1`和`df3`。

![](img/Figure-9.75.jpg)

**图 9.75：** 使用`axis=1`的`concat()`函数

我们也可以使用`append()`函数连接两个数据框。让我们看看如何做到这一点。

![](img/Figure-9.76.jpg)

**图 9.76：** 使用`append()`函数

在这个例子中，我们使用`append()`函数连接`df1`和`df2`，其结果与前一个例子中使用`concat()`函数的结果相同。

### 合并/连接数据框

Pandas 提供了功能齐全的工具来合并和连接不同的数据框，其功能几乎类似于 SQL 连接。

我们将继续讨论`merge()`和`join()`函数及其主要和基本选项。

以下是我们将用于演示示例的数据框`emp_df`和`dept_df`：

![](img/Figure-9.77.jpg)

**图 9.77：** 示例数据框

### merge()函数

Pandas 的 merge 函数接受两个数据框作为输入，并返回合并后的 DataFrame 作为输出。让我们理解`merge()`函数的语法及其一些基本参数。

**语法**：`pandas.merge(left, right, how='inner', on=None, left_on=None, right_on=None)`

以下是其参数的详细信息：

`left`：左侧 DataFrame 对象

`right`：右侧 DataFrame 对象

`how`：我们希望如何合并数据框`['inner', 'left', 'right', 'outer']`；默认为 inner

`on`：要连接的列或索引标签，必须存在于两个数据框中

`left_on`：要从左侧 DataFrame 连接的列或索引标签

`right_on`：要从右侧 DataFrame 连接的列或索引标签

以下是使用`merge()`函数及其各种选项的示例：

*   **如果两个数据框具有相同的列名键进行合并**：

    让我们考虑第一种情况，当两个数据框都有一个同名的键列时。例如，假设我们想要连接上面提到的数据框`emp_df`和`dept_df`，其中`emp_df`有列`emp_id`和`city`，而`dept_df`有列`emp_id`和`dept`。现在，我们可以看到我们的连接键列以相同的名称存在于两个数据框中。在这种情况下，我们可以将列名作为值传递给参数`on`（`on='emp_id'`）。

    以下是使用同名键列进行不同类型连接的示例：

    **示例 #1 (how='inner')**：

    使用`how=inner`选项执行合并可以看作是 SQL 中的内连接操作。这将返回一个 DataFrame，其中包含来自两个数据框的、具有匹配键的记录。请看以下示例，我们获得了`emp_id`为 101、105 和 108 的记录，因为这些员工 ID 存在于两个数据框中。

    ![](img/Figure-9.78.jpg)

    **图 9.78：** 使用`merge()`函数

    **示例 #2 (how='left')**：

    使用`how=left`选项执行合并，我们可以将其视为 SQL 中的左连接操作。这将返回一个 DataFrame，其中包含左侧（`emp_df`）DataFrame 的所有记录，以及右侧（`dept_df`）数据框中匹配键的记录。在下面的例子中，我们可以观察到：

*   输出数据框（`merged_df_left`）包含左侧（`emp_df`）DataFrame 的所有记录，以及右侧（`dept_df`）DataFrame 中匹配键的记录。`emp_id=100`的记录在输出中被丢弃，因为左侧（`emp_df`）数据框中没有匹配的`emp_id`。

*   如果右侧（`dept_df`）数据框中没有匹配的键记录，那么在返回的合并数据框中，右侧（`dept_df`）数据框的所有列都将被赋值为 NaN。`emp_id=111`的记录在输出中`dept=NaN`，因为它在右侧（`dept_df`）数据框中没有匹配的`emp_id`。

    ![](img/Figure-9.79.jpg)

    **图 9.79：** 使用`how=left`的`merge()`函数

    **示例 #3 (how='right')**：

    使用`how=right`选项执行合并，我们可以将其视为 SQL 中的右连接操作。这将返回一个数据框，其中包含右侧数据框（`dept_df`）的所有记录，以及左侧数据框（`emp_df`）中匹配键的记录。在下面的例子中，我们可以观察到：

*   输出数据框（`merged_df_right`）包含右侧（`dept_df`）DataFrame 的所有记录，以及左侧（`emp_df`）DataFrame 中匹配键的记录。`emp_id=111`的记录在输出中被丢弃，因为右侧（`dept_df`）DataFrame 中没有匹配的`emp_id`。

*   如果左侧（`emp_df`）数据框中没有匹配的键记录，那么在返回的合并 DataFrame 中，左侧（`emp_df`）数据框的所有列都将被赋值为 NaN。`emp_id=100`的记录在输出中`dept=NaN`，因为它在`left(emp_df)` DataFrame 中没有匹配的`emp_id`。

    ![](img/Figure-9.80.jpg)

    **图 9.80：** 使用`how=right`的`merge()`函数

    **示例 #4 (how='outer')**：

    使用`how='outer'`选项执行合并，我们可以将其视为 SQL 中的外连接操作。这将返回一个 DataFrame，其中包含来自两个数据框的所有记录。在下面的例子中，我们可以观察到：

*   输出 DataFrame（`merged_df_right`）包含两个 DataFrame 的所有记录。

*   如果`left(emp_df)` DataFrame 中没有匹配的键记录，那么`left(emp_df)`数据框的所有列在返回的合并数据框中都将被赋值为 NaN。我们可以看到`emp_id=100`的情况。

*   如果`right(dept_df)` DataFrame 中没有匹配的键记录，那么右侧（`dept_df`）DataFrame 的所有列在返回的合并 DataFrame 中都将被赋值为 NaN。我们可以看到`emp_id=111`的情况。

    ![](img/Figure-9.81.jpg)

    **图 9.81：** 使用`how=outer`的`merge()`函数

*   **如果两个数据框具有不同的列名作为合并键**：

    那么，对于我们在上面看到的`merge()`函数示例，两个数据框中存在相同的键列名，如果我们有不同名称的键列怎么办？在这种情况下，我们可以使用`left_on`和`right_on`参数传递键列信息。



例如，我们有两个数据框，`emp_df` 和 `dept_df`；两个数据框都包含员工 ID，但 `emp_df` 中的关键列名是 `emp_id`，而 `dept_df` 中是 `id`。我们将 `emp_df` 作为左数据框，`dept_df` 作为右数据框，那么参数 `left_on` 和 `right_on` 的值将分别是 `left_on='emp_id'` 和 `right_on='id'`。

在下面的示例中，我们使用 `left_on` 和 `right_on` 参数以及 `how='inner'` 来解释 `emp_df` 和 `dept_df` 的合并。

![](img/Figure-9.82.jpg)

**图 9.82：** 使用 `merge()` 函数，`how=inner`

现在，输出结果如下：

![](img/Figure-9.83.jpg)

**图 9.83：** `merge()` 函数在 `how=inner` 时的输出

类似地，我们也可以进行左连接、右连接和外连接。

## `join()` 函数

`join()` 函数用于连接来自另一个数据框的列。它在某种程度上类似于 `merge()` 函数，但 `join()` 函数是基于数据框的索引来连接数据的。

让我们来理解这个函数的重要参数。

**语法**：`DataFrame.join(other, on=None, how='left', lsuffix='', rsuffix='')`

以下是其参数的详细说明：

`other`：左数据框对象

`how`：如何连接数据框？['inner', 'left', 'right', 'outer'] 默认为 left。

`on`：用于连接的列或索引标签，必须同时存在于两个数据框中。

`lsuffix`：为左数据框的重叠列添加后缀。

`rsuffix`：为右数据框的重叠列添加后缀。

让我们通过一些示例来进一步理解 `join()` 函数。

以下代码片段用于创建两个数据框：`emp_df`，索引为 [1,2,3,4]；以及 `dept_df`，索引为 [0,1,5,4]。

![](img/Figure-9.84.jpg)

**图 9.84：** 示例数据框

我们可以用两种方式使用 `join()` 函数：第一种是基于索引值连接，第二种是将关键列设为索引。

*   **在索引上使用 `join()`**

    在下面的示例中，我们使用 `how='inner'`、`lsuffix='_left'` 和 `rsuffix='_right'` 将 `emp_df` 与 `dept_df` 进行连接。

    此外，我们可以观察结果数据框（`joined_df`）。

    *   由于我们使用了 `how='inner'`，因此输出中只包含具有公共索引（两个数据框中都存在的关键索引值）的记录。

    *   你可以看到输出中，来自两个数据框的重叠列都添加了我们传递的后缀值，这意味着 `emp_id` 变成了 `emp_id_left` 和 `emp_id_right`。

    ![](img/Figure-9.85.jpg)

    **图 9.85：** 内连接 `join()` 函数

    使用 `join()` 函数时，我们也可以像 `merge()` 函数一样，根据需要传递所有其他值，例如 `how` 参数。正如我们在 `merge()` 函数示例中看到的，它将具有相同的行为。

*   **通过将关键列设为索引来使用 `join()` 函数**

    现在，假设我们不是基于索引，而是两个数据框中有一个公共列，我们想基于该列连接数据框。在这种情况下，我们首先需要在两个数据框中将该列设为索引，然后应用 `join()` 函数。例如，在我们的示例数据框 `emp_df` 和 `dept_df` 中，两者都有 `emp_id` 列；现在，我们想使用 `how=inner` 连接这两个数据框。

    因此，首先，我们需要在两个数据框中将这些列设为索引；我们可以使用函数 `DataFrame.set_index(<col_name>)` 来完成。之后，我们将使用 `join()` 函数。

    **将列 `emp_id` 设为索引：**

    ![](img/Figure-9.86.jpg)

    **图 9.86：** 将列 `emp_id` 设为索引

    **连接数据框：**

    ![](img/Figure-9.87.jpg)

    **图 9.87：** 当关键列是索引时的 `join()`

    在上面的示例中，我们可以看到数据框中没有重叠列，因此这次我们没有使用 `lsuffix` 和 `rsuffix` 参数。

### 将数据框写入外部文件

到目前为止，我们已经通过许多示例学习了 pandas 中用于数据分析的各种函数/方法。让我们看看如何将输出的数据框结果导出/写入到外部文件，如 CSV、Excel 等。

Pandas 支持多种文件格式来将数据框写入 CSV、Excel、JSON、Parquet、ORC 等。以下是一些示例，展示如何使用其中一些文件格式。

我们将使用以下数据框作为下一组示例的输入，将数据框写入外部文件：

![](img/Figure-9.88.jpg)

**图 9.88：** 示例数据框

以下是演示如何使用 pandas 的不同函数将数据框写入各种文件格式的示例：

*   **写入 CSV 文件**

    要将数据框写入 CSV 文件，pandas 提供了 `to_csv()` 函数。让我们看一些示例来更好地理解这个函数。

    **示例 #1**：`DataFrame.to_csv(<file_path>)`

    在下面的示例中，我们将输出文件路径传递给 `to_csv()` 函数。默认情况下，它会将带索引的逗号分隔文件写入指定的文件路径（包含文件名的完整路径）。

    ![](img/Figure-9.89.jpg)

    **图 9.89：** 将数据框内容写入 CSV 文件

    以下是我们写入的 CSV 文件内容：

    ![](img/Figure-9.90.jpg)

    **图 9.90：** CSV 文件片段

    **示例 #2**：`DataFrame.to_csv(<file_path>, index=False)`

    在上一个示例中，如果你仔细看，会发现第一列是 pandas 自动生成的索引列。如果你不希望输出文件中包含索引列的数据，可以在 `to_csv()` 函数中使用参数 `index=False`。以下是此示例：

    ![](img/Figure-9.91.jpg)

    **图 9.91：** 将数据框内容写入不带索引的 CSV 文件

    以下是没有索引列的 CSV 文件片段：

    ![](img/Figure-9.92.jpg)

    **图 9.92：** 写入的不带索引列的 CSV

    **示例 #3**：`DataFrame.to_csv(<file_path>, index=False, sep=<char>)`

    除了逗号，我们还可以使用其他字符将文件输出写入平面文件。例如，管道符（"|"）。在下面的示例中，我们使用了参数 `sep` 并将其值设为 "|"，以使用管道分隔符将数据框输出写入文件。

    ![](img/Figure-9.93.jpg)

    **图 9.93：** 将数据框内容写入以管道符为分隔符的文本文件

    以下是以管道符为分隔符的平面（`.txt`）文件片段：

    ![](img/Figure-9.94.jpg)

    **图 9.94：** 写入以管道符为分隔符的文件数据

*   **写入 Excel 文件**

    Pandas 提供了 `to_excel()` 函数，用于将数据框的内容写入 Excel 文件。请参见以下示例：

    ![](img/Figure-9.95.jpg)

    **图 9.95：** 将数据框内容写入 Excel 文件

    以下是我们通过上述代码将数据框内容写入后生成的输出 Excel 文件片段：

    ![](img/Figure-9.96.jpg)

    **图 9.96：** 包含我们在示例中写入的数据框内容的 Excel 文件

*   **写入 JSON 文件**

    Pandas 提供了 `to_json()` 函数，用于将数据框的内容写入 JSON 文件。请参见以下示例：

    ![](img/Figure-9.97.jpg)

    **图 9.97：** 将数据框内容写入 JSON 文件

    以下是我们通过上述代码将数据框内容写入后生成的输出 JSON 文件片段：

    ![](img/Figure-9.98.jpg)

    **图 9.98：** JSON 已写入数据框内容。

### 结论



在本章中，我们学习了 pandas 库的各种特性和功能。我们对 pandas 是什么有了理解和良好的实践操作。我们也理解了它在数据分析活动中的巨大帮助，例如创建 DataFrame、将数据导入 DataFrame、数据清洗与预处理、分析、汇总结果，以及将结果导出到外部文件以供报告使用。

在下一章中，我们将学习另一个重要的 Python 库——Numpy。Numpy 在数值数据分析方面非常有用。

### 问题

1.  什么是 pandas，它为什么如此受欢迎？

2.  pandas series 和 pandas dataframe 有什么区别？

3.  如何使用 Python 列表和字典创建 pandas dataframe？

4.  对 pandas dataframe 数据进行排序有哪些不同的方法？

5.  pandas 有哪些重要的聚合函数？请举例说明。

# 第 10 章

## NumPy 简介

在上一章中，我们学习了著名的数据分析库 pandas。我们学习了该库的各种功能和特性。

pandas 在处理和分析带标签及关系型数据方面表现相当出色，但在数值或科学数据分析方面优化不足。因此，当我们需要处理数值数据分析时，NumPy 库就派上了用场。

NumPy 库专门用于数值数据分析和科学计算。它在数据科学家中非常流行。它比 pandas 更节省内存。此外，它拥有丰富的函数集合来分析数值数据，例如数值序列数据、多维数值数组（如矩阵）等。因此，在本章中，我们将学习如何使用 NumPy 进行数值数据分析。

### 结构

在本章中，我们将讨论以下主题：

*   什么是 NumPy？

*   NumPy 数组对象

*   创建 NumPy 数组

*   使用 Python 列表和元组创建 NumPy 数组

*   使用数值范围序列创建数组

*   NumPy 数组中的索引和切片

*   NumPy 中的数据类型

    *   获取 NumPy 数组的数据类型和内存存储信息

    *   创建具有指定数据类型的 NumPy 数组

    *   结构化数据类型或记录类型

*   NumPy 数组形状操作

*   插入和删除数组元素

*   连接和分割 NumPy 数组

*   NumPy 中的统计函数

*   NumPy 中的数值运算

*   NumPy 中的排序

*   将数据写入文件

*   从文件读取数据

### 目标

学习本章后，你应该能够：

*   了解什么是 NumPy，以及为什么我们需要它来进行数值数据分析。

*   创建一维和多维数组。

*   使用各种内置函数和方法进行数组操作和数据分析。

*   理解将数据从文件导入数组的各种函数。

*   将多维数组的数据写入或导出到外部文件。

### 什么是 NumPy？

NumPy（Numerical Python）是一个广泛使用的 Python 库，用于科学计算；它内存效率高且速度快。它拥有 N 维数组对象和丰富的例程来处理和分析它们。NumPy 适用于数值和科学数据分析。以下是我们可以使用 NumPy 的一些重要领域：

*   对数值序列和多维数值数组进行数学/逻辑运算

*   对数值序列进行统计操作

*   执行线性代数功能

### NumPy 数组对象

在 NumPy 中，多维同构数组是一个基本对象。NumPy 数组只能包含相同类型的元素（例如整数数组），这与 Python 列表不同。在 NumPy 数组中，数组的维度被称为轴。例如，一个一维数组（`[1,2,3]`）就像一个包含三个元素的轴。更准确地说，我们可以说它的长度为 3。对于二维数组（`[[1.0,2.0,3.0],[4.0,6.0,7.0]]`），它有两个轴：第一个轴（`axis=0`）长度为 2，第二个轴（`axis=1`）长度为 3。

### 创建 NumPy 数组

在 NumPy 中，我们可以使用 `array()` 函数创建 N 维数组；我们可以通过将任何常规 Python 列表或元组传递给 `array()` 函数来创建 NumPy 数组。以下是示例：

![](img/Figure-10.1.jpg)

**图 10.1：** 创建一维 NumPy 数组

在这个例子中，我们使用了一个常规的 Python 列表来创建一维数组（`array1_1D`），其次，我们使用了一个标准的 Python 元组并创建了一个一维 NumPy 数组（`array2_1D`）。

我们也可以使用 `array()` 函数的 `dtype` 选项显式传递数组的数据类型。让我们看下面的例子：

![](img/Figure-10.2.jpg)

**图 10.2：** 创建一维 NumPy 数组

因此，如果我们想要数据类型为 `int` 或 `float` 等，可以传递这些类型而不是复杂的数据类型。在本章后面，我们将看到 NumPy 中各种数据类型。

从这个例子中，我们可以做出另一个观察：`array()` 函数将序列（`[1,2,3,4,5]` 和 `(2,3,4,5)`）转换为一维数组。因此，如果我们需要创建一个二维数组，那么我们必须传递序列的序列；如果我们需要一个三维数组，那么就是序列的序列的序列，以此类推。让我们看下面使用 `array()` 函数创建二维数组的例子：

![](img/Figure-10.3.jpg)

**图 10.3：** 创建二维 NumPy 数组

在这个代码片段中，我们传递了两个元组的列表，`array` 函数将其转换为二维数组。这里，第一个轴的长度是二，第二个轴的长度是三。

在 NumPy 中，我们可以创建特殊数组，例如全零数组、全一数组和空数组等。

以下是一些特殊数组的示例：

*   **全零数组**

    NumPy 有 `zeros()` 函数来创建 n 维数组。参见以下示例：

    ![](img/Figure-10.4.jpg)

    **图 10.4：** 创建全零数组

    在这个例子中，我们通过将形状 `(2,3)` 传递给 `np.zeros()` 函数创建了一个全零数组，我们可以看到，创建了一个包含三个元素的二维数组。

*   **全一数组**

    NumPy 有 `ones()` 函数来创建 n 维数组。参见以下示例：

    ![](img/Figure-10.5.jpg)

    **图 10.5：** 创建全一数组

    在这个例子中，我们通过将形状 `(2,3)` 传递给 `np.ones()` 函数创建了一个全一数组。正如我们在本例输出中看到的，它创建了一个包含三个元素的二维数组。

*   **空数组**

    NumPy 有 `empty()` 函数来创建 n 维数组，这个 `empty()` 函数与 `zeros()` 函数不同。`zeros()` 函数总是返回一个由所选数据类型零值组成的数组，而 `empty()` 函数返回的数组可能包含也可能不包含零值。

    ![](img/Figure-10.6.jpg)

    **图 10.6：** 创建空数组

    这个例子显示它返回了一个 3x3 的数组，其中包含随机值。

### 使用 Python 列表和元组创建 NumPy 数组

我们可以使用现有的 Python 列表或元组，通过 `array()` 函数来创建 NumPy 数组。以下是示例：

![](img/Figure-10.7.jpg)

**图 10.7：** 从 Python 列表创建 NumPy 数组

在这个例子中，我们将列表 `t1` 传递给 `assarry()` 函数，并指定 `dtype='int16'`，它返回了相应的一维数组；在其他例子中，我们传递了二维列表来创建二维数组。

我们也可以使用 Python 元组来创建 NumPy 数组，我们可以将任何元组传递给 `assarry()` 函数，就像我们在上一个例子中传递列表一样。让我们看下面的例子来理解这一点：



![](img/Figure-10.8.jpg)

**图 10.8：** 从 Python 元组创建 NumPy 数组

在此示例中，第一部分使用元组创建一维数组，第二部分创建二维数组。

### 使用数值范围序列创建数组

我们可以选择从数值范围创建数组；NumPy 提供了 `arange(start, stop, step)` 函数。借助此函数，我们也可以创建数组。

让我们看下面的示例：

![](img/Figure-10.9.jpg)

**图 10.9：** 使用 `arange()` 创建 NumPy 数组

在此示例中，我们使用了 `arange()` 函数，其中传递了 1、10 和 2 作为参数。第一个参数是数字序列的起点（1），第二个参数（10）是该序列的终点，但不包含在返回的数字序列中，第三个参数是步长（2），它在我们的示例中从上一个点跳转到下一个点，跳过给定的步数。因此，由于我们传递了 1、10 和 2，它返回了一个从 1 到 9 的数组，相邻元素之间的步长为 2，即 1、3、5、7、9。

### NumPy 数组中的索引和切片

为了访问 `ndarray` 对象的内容，我们有索引和切片机制。

对于 `ndarray` 对象，索引和切片的工作方式类似于 Python 列表，我们在前面的章节中已经看到过。

NumPy `ndarray` 对象也是基于零的索引，这意味着 `ndarray` 对象的第一个元素被分配索引 0。它还支持负索引，例如 -1，表示数组的最后一个元素。

**语法**：`array[start: end];` 起始索引值包含在返回的数组切片中，但结束索引值不包含。

以下是更好地解释此概念的示例：

![](img/Figure-10.10.jpg)

**图 10.10：** 一维数组切片

在此示例的第 3 行，我们使用 `arange()` 函数创建了一个一维数组 - [10 12 14 16 18]。让我们看看示例中使用的以下情况：

对于 `[:]`，将返回整个数组。

对于 `[0:2]`，将返回从索引 0 开始到索引 1 的数组切片，即 [10 12]。

对于 `[:3]`，将返回从索引 0 到 2 的数组元素，切片为 [10 12 14]。

对于 `[3:]`，在此情况下，我们未指定停止值，因此它将取最大值，这意味着将返回从索引 0 到末尾的切片数组 [16 18]。

对于 `[-3:-1]`，这里我们给出了负索引，因此它将从索引 -3 开始，即从最后一个元素往前数第三个元素，到索引 -1（第一个元素），但索引 -1 将被排除，因此返回索引 -3 和 -2 的值作为切片数组 [14 16]。

### 多维切片

对于多维数组，语法将类似于一维数组，但我们为每个维度单独定义切片。例如，在二维数组中，我们有两个维度（行和列），因此我们必须为行和列都定义切片，语法将是 array [`dim1_slice, dim2_slice`]，或者也可以表示为 array [`row_slice, column_slice`]，对于 n 维情况类似。

它将是 array [`dim_1_slice : dim_1_slice : dim1_slice…dim_n_slice`]，其中起始索引值包含在返回的切片数组中，但结束索引值不包含。

以下是二维数组切片的示例；虽然基本概念与上一个示例类似，但维度范围会增加：

![](img/Figure-10.11.jpg)

**图 10.11：** 二维数组切片

在此示例中，我们有一个二维数组 b；让我们看看给定代码片段中引用的各种示例。

**示例 #1**：`b[0]`，这意味着我们只定义了行的切片，因此是第 0 行的索引，因此我们得到数组 [0 1 2 3 4 5] 作为输出。

**示例 #2**：`b[0:2]`，这里同样定义了行切片 0:2，意味着从行索引 0 到 1（不包括索引 2），因此返回的数组将是 [[0 1 2 3 4 5 ] [6 7 8 9 10 11]]。

**示例 #3**：`b[0:2, 0:2]`，对于此示例，我们必须为两个维度定义切片，即行和列，因此在这种情况下，它将返回从行索引 0 到 1（因为索引 2 被排除）的元素。它将从二维数组中选取第 1 行和第 2 行，并从列类别中返回从索引 0 到 1（不包括索引 2）的切片数组，即二维数组中的第 1 列和第 2 列的值。因此，输出将是 [[0 1] [6 7]]。

**示例 #4**：`b[2:,4:]` 在此示例中，我们可以看到两个维度都没有定义结束索引，这意味着它将返回从开始到结束的所有行和列的元素。输入数组 b 有 4 行（索引 0、1、2、3）和 6 列（索引 0、1、2、3、4、5），因此返回的切片二维数组将是 [[索引 2,3] [索引 4,5]]，所以最终输出将是 [[16 17][0 0]]。

### NumPy 中的数据类型

NumPy 支持比 Python 更多的数值类型。*表 10.1* 是 NumPy 中基本数据类型的列表。

| **数据类型** | **字符代码** | **描述** |
| --- | --- | --- |
| int | i | 有符号整数：int8、int16、int32、int64 或 int1、int2、int4、int8（这里 int8 表示 8 位整数，int16 表示 16 位整数，依此类推） |
| uint | u | 无符号整数：uint8、uint16、uint32 和 uint64 |
| float | f | 浮点数：float16、float32、float64 |
| bool | ? | 布尔值：True 或 False，存储为字节 |
| complex | c | 复数：complex64、complex128（实部和虚部） |
| string | S |  |
| Unicode string | U |  |
| datetime | m |  |
| timedelta | M |  |

**表 10.1：** NumPy 中的基本数据类型

在 NumPy 数组中，所有元素都具有相同的数据类型，这意味着，如果有一个 n 维数组 'a' 是 int8（8 位整数）类型，那么该数组的每个元素都将能够存储一个 8 位整数值。

*   **获取 NumPy 数组的数据类型和内存存储信息**

    在 NumPy 中，我们有 `numpy.dtype` 类，借助它，我们可以获取数组数据类型的信息，并通过使用此类的 `itemsize` 属性，我们可以获取数组单个元素的信息。

    以下是演示此内容的代码片段：

    ![](img/Figure-10.12.jpg)

    **图 10.12：** `dtype` 和 `itemsize` 示例

    在此示例中，首先我们创建了一个数组 `a`，然后使用 `a.dtype` 获取数组 `a` 的数据类型信息，即 `int32`，意味着数组类型是 32 位整数。在第 8 行之后，我们打印了该数组一个元素的内存大小（以字节为单位），我们得到的是 16 字节。在第 10 行，我们计算了此数组 a 消耗的总内存大小。最后，我们使用直接选项 `ndarray.nbytes` 获取数组 `a` 消耗的总内存大小。

*   **创建具有指定数据类型的 NumPy 数组**

    如果我们想创建具有指定数据类型的数组，必须在创建 NumPy 数组时，在 `np.array()` 函数中传递带有有效 NumPy 类型值的 dtype 参数。

    以下代码片段是创建 `int` 类型 NumPy 数组的示例。

    ![](img/Figure-10.13.jpg)

    **图 10.13：** 数据类型 - int 示例

    让我们理解此代码片段中提到的示例。

    **示例 #1**：我们通过传递 `dtype=int` 创建了一个整数类型的数组；这将创建一个具有默认存储的整数类型数组；在这种情况下，它是 32 位整数。

    **示例 #2**：如果我们想要数组元素具有特定的存储大小，可以传递带有存储值的有效数据类型，如 int8、int16 等。因此，在此示例中，我们创建了一个 16 位整数的数组。



**示例#3**：在此示例中，我们使用了具有存储值（字节）的字符码，即 `dtype=i2`，这与 `int16` 相同，因此这是实现相同目标的另一种方式。

类似地，我们可以根据需要创建数组。以下是创建浮点数据类型数组的示例：

![](img/Figure-10.14.jpg)

**图 10.14：** 数据类型 - 浮点数示例

以下是演示创建布尔类型数组的代码片段：

![](img/Figure-10.15.jpg)

**图 10.15：** 数据类型 - 布尔值示例

以下是演示创建字符串和 Unicode 字符串类型数组的代码片段。

![](img/Figure-10.16.jpg)

**图 10.16：** 数据类型 - 字符串示例

在此代码片段中，我们可以观察到我们只传递了类型。然而，在输出中，我们也可以看到一些数字以及 `S` 和 `U`。这是字符串的长度，它将根据数组中最长的元素自动分配，这意味着如果我们在创建数组时为 `S` 和 `U` 指定字符串长度，它将截断字符数超过定义长度的数据。

#### 结构化数据类型或记录类型

结构化数据类型类似于 C 中的 `Struct`，或者我们可以将其想象为 SQL 中的一行。这意味着它有一个字段集合，这些字段可能具有也可能不具有相同的数据类型，这与典型的 NumPy 数组不同。我们可以使用函数 `NumPy.dtype()` 创建结构化数据类型。定义结构化数据类型有多种方法。其中一种是传递一个元组列表，每个元组包含 (`字段名`, `数据类型`)。

**语法**：`struct_type = numpy.dtype([(filed1,filed1_type),(filed2,filed2_type)…(filedn,filedn_type)])`

这里的字段类型将是有效的 NumPy 数据类型，如 `int8`、`int16`、`float` 等。

以下是一个我们创建员工结构化数据类型的示例：

![](img/Figure-10.17.jpg)

**图 10.17：** 数据类型 - 结构化示例

在此示例中，我们首先创建了结构化数据类型 `employee`，它有三个字段 `names`、`dept` 和 `sal`，分别关联数据类型 `S10`（大小为十个字符的字符串）、`S10`、`i4`（32 位整数）。第 5 行有一条语句，使用 `datatype=employee` 创建一个数组。我们可以看到第 6 行打印了我们已定义的 `dtype`。

类似地，如果我们要对多维数组执行相同操作，我们需要传递第三个参数 `shape` 以及字段名和类型。

### NumPy 数组形状操作

我们经常需要处理调整 NumPy 数组的大小或重塑其形状。以下是我们在日常数据分析工作中需要的一些基本函数：

| 函数/方法 | 描述 |
| :--- | :--- |
| `reshape()` | 返回一个具有指定形状的新数组，而不修改数据 |
| `flat()` | 将数组展平，然后返回指定索引的元素 |
| `flatten()` | 返回输入数组的一维副本 |
| `ravel()` | 返回输入数组的一维视图 |
| `transpose()` | 转置轴 |
| `resize()` | 与 `reshape()` 类似，但 resize 会修改应用它的输入数组，或修改引用的数组 |

**表 10.2：** 数据分析的基本函数

请参阅以下编码示例以更好地理解这些函数：

![](img/Figure-10.18.jpg)

**图 10.18：** 数组操作函数

我们已经展示了之前讨论的所有函数的示例；以下是执行这些示例后的输出：

![](img/Figure-10.19.jpg)

**图 10.19：** 数组操作函数 - 输出

此代码片段包含了我们执行的所有示例的输出。

### 插入和删除数组元素

当向数组添加元素或从现有数组中删除元素时，这是一个常见需求；以下是实现此目的的函数：

## `numpy.append()`

此函数通过将值附加到输入数组的末尾来返回一个新数组。我们想要附加的值的维度必须与输入数组匹配；否则，它将给出错误。

**语法**：`numpy.append(existing_array,values,axis)`

![](img/Figure-10.20.jpg)

**图 10.20：** `numpy.append()`

在此代码片段中，我们有一个一维数组 `num_array`，我们将值 10 附加到输入数组 `num_array` 的末尾，并创建一个新数组 `num_num_array`。在下面的示例中，让我们看看如何处理二维数组或多维数组：

![](img/Figure-10.21.jpg)

**图 10.21：** 带有 axis 参数的 `numpy.append()` 示例

在此示例中，我们有一个现有数组，一个二维数组。现在，在第 5 行，我们通过附加值 `[7,8,9]` 创建了一个数组 `a1`，但此时没有在 `append()` 函数中传递任何参数值，因此在这种情况下，它将返回一个展平的输入数组并附加了值，我们在输出中也可以看到这一点。

现在，让我们看看第 8 行和第 9 行，数组 `a2` 和 `a3` 分别使用 `axis=0` 和 `axis=1` 通过附加函数创建。对于 `axis=0`，我们可以看到数组 'a' 在行级别或 `axis =0` 附加了值（我们可以看到添加了一行 `[7 8 9 ]`），在数组 `a3` 中，我们可以看到值 `[[0],[1]]` 附加在 `axis =1` 或数组的列的末尾。

#### `numpy.insert()`

此函数用于在现有数组的指定索引处插入值。

请参阅以下代码片段，其中值 `[10]` 已插入到现有数组 `nym-array` 的索引 1 处。

**语法**：`numpy.insert(existing_array,index,value(s))`

![](img/Figure-10.22.jpg)

**图 10.22：** `numpy.insert()`

#### `numpy.delete()`

此函数将通过从现有 `g` 数组的指定索引处删除值来返回一个数组。

**语法**：`numpy.delete(existing_array,index)`

让我们看下面的示例，其中从现有数组 `num_array` 中删除了索引 1 的值，并创建了一个新数组 `new_num_array`。

![](img/Figure-10.23.jpg)

**图 10.23：** `numpy.delete()`

### 连接和拆分 NumPy 数组

要连接两个数组或拆分数组，我们有各种函数，如 `concate()`、`hstack()`、`vstack()`、`vslpit()` 等；我们将通过以下示例来理解它们：

#### `numpy.concatenate()`

此函数用于沿一个轴将两个或多个数组连接成一个数组。如果我们在 `NumPy.concatenate()` 中没有传递任何参数，它默认考虑 `axis=0` 并沿 `axis=0` 进行连接。但如果我们想沿 `axis=0` 以外的轴连接两个或多个数组，我们需要将指定的轴值作为此函数的参数传递。例如，在下面的示例#2 的代码片段中，我们沿 `axis=1` 或二维数组的列级连接了 `array_1` 和 `array_2`。但我们可以看到在示例#1 中我们没有传递任何轴参数，在这种情况下，它沿 `axis =0` 连接了输入数组 `array_1` 和 `array_2`，这是参数 `axis` 的默认值。请注意，我们希望以简单的形状连接输入数组；否则，它将产生错误。

**语法**：`numpy.concatenate((array1, array1, … arrayn), axis)`

![](img/Figure-10.24.jpg)

**图 10.24：** `numpy.concatenate()`

#### `numpy.hstack()`

此函数类似于 `numpy.concate()` 且 `axis=1`。在下面的示例中，我们使用了函数 `hstack()` 来水平连接两个数组。

![](img/Figure-10.25.jpg)

**图 10.25：** `numpy.hstack()`

#### `numpy.vstack()`



此函数类似于 `numpy.concate()` 在 `axis=0` 时的行为。在下面的示例中，我们使用了函数 `vstacke()` 来垂直或按列连接两个数组：

![](img/Figure-10.26.jpg)

**图 10.26：** `numpy.vstack()`

*   `numpy.split()`

    顾名思义，此函数沿定义的轴将数组拆分为多个子数组。以下是一个代码片段，用于理解此函数的实现。对于多维数组，我们也可以选择传递希望沿其拆分的轴。另外，请注意，当我们请求拆分时，拆分的数量必须是数组中元素总数的约数；否则，它将抛出错误。

    ![](img/Figure-10.27.jpg)

    **图 10.27：** `numpy.split()` 示例

    在此示例中，我们使用 `split()` 函数将数组拆分为 4 个子数组。

*   `numpy.hsplit()`

    此函数用于水平拆分输入数组。例如，在二维数组的情况下，它将按列拆分数组。此函数等同于 `split()` 在 `axis=1` 时的行为。

    ![](img/Figure-10.28.jpg)

    **图 10.28：** `numpy.hsplit()`

    在此示例中，我们使用了函数 `hsplit()`：它将输入数组 `array_input` 水平拆分为两个数组 `array_1` 和 `arry_2`。

*   `numpy.vsplit()`

    此函数用于垂直拆分输入数组。例如，在二维数组的情况下，它将按列拆分数组。此函数等同于 `split()` 在 `axis=0` 时的行为。

    ![](img/Figure-10.29.jpg)

    **图 10.29：** `numpy.vsplit()`

    在此示例中，`vsplit()` 函数将 `array_input` 拆分为两个数组（`array_1` 和 `array_2`）。

### NumPy 中的统计函数

为了理解数据及其性质，我们经常借助一些统计信息方法，如均值、中位数等。因此，在 NumPy 中也有这样的函数来获取数据的统计信息。以下是一些重要的函数及其用途。

*   `NumPy.amin()` 和 `NumPy.amax()`

    函数 `NumPy.amin()` 和 `NumPy.amaz()` 分别返回给定数组沿轴元素的最小值和最大值。如果我们没有向此函数传递任何轴信息，它将展平数组，并分别从展平后的数组中给出最小值或最大值。

    **语法：**

    *   `numy.amin(input_array)` / `numpy.amax(input_array)`

    *   `numy.amin(input_array,axis)` / `numpy.amax(input_array, axis)`

    以下是 `amin()` 和 `amax()` 函数的示例：

    ![](img/Figure-10.30.jpg)

    **图 10.30：** `amin()` 和 `amax()` 函数示例

*   `numpy.mean()`

    此函数返回给定数组的平均值。以下是一个代码片段，我们将数组 `an` 传递给 `mean()` 函数，并得到平均值 26.33：

    ![](img/Figure-10.31.jpg)

    **图 10.31：** `mean()` 函数示例

*   `numpy.average()`

    如果我们传递权重数组与输入数组一起，此函数返回加权平均值。但如果我们不提供权重作为参数，它将类似于 `mean()` 函数。

    ![](img/Figure-10.32.jpg)

    **图 10.32：** `mean()` 函数示例

    在此示例中，我们有一个数组 `input_arr` 作为输入数组，我们将其作为参数传递给 `average()` 函数，而没有提供权重。它返回 26.33 作为数组的平均值，与上一个示例中的 `mean()` 相同。在第 9 行，我们定义了另一个数组 `wt_arry`，其中包含权重，在第 10 行，我们通过传递权重（`np. average(input_arr,weights=wt_arr)`）来计算加权平均值，这次我们得到的值是 24.45，这是加权平均值。

*   `NumPy.median()`

    此函数返回给定数组的中位数。以下是一个代码片段，用于演示函数 `numpy.median()` 的用法：

    ![](img/Figure-10.33.jpg)

    **图 10.33：** `median()` 函数示例

*   `numpy.std()`

    此函数返回给定数组的标准差。以下是一个代码片段，用于演示函数 `numpy.std()` 的用法：

    ![](img/Figure-10.34.jpg)

    **图 10.34：** `std()` 函数

*   `numpy.var()`

    此函数返回给定数组的方差。以下是一个代码片段，用于演示函数 `numpy.var()` 的用法：

    ![](img/Figure-10.35.jpg)

    **图 10.35：** `var()` 函数示例

*   `numpy.percentile()`

    此函数返回给定数组沿指定轴的第 n 百分位数。如果未给出轴，它将提供标量值，否则它将返回沿轴的第 n 百分位数值数组。

    **语法**：`numpy.percentile(input_array,q,axis)`：

    这里，`input_arry` 是我们需要第 n 百分位数值的数组，`q` 是百分位数值，`axis` 是我们希望计算百分位数值的轴。

    以下代码片段演示了函数 `numpy.percentile()`：

    ![](img/Figure-10.36.jpg)

    **图 10.36：** `percentile()` 函数示例

### NumPy 中的数值运算

NumPy 还有各种数值函数来处理提到的运算，如加法、减法、除法等。以下是 NumPy 中一些基本的数值运算：

*   **加法、减法、乘法和除法：**

    NumPy 中有用于加法、减法、乘法和除法的函数。所有这些函数都对输入的 NumPy 数组执行逐元素操作。让我们看下面的例子：

    ![](img/Figure-10.37.jpg)

    **图 10.37：** NumPy 数组的加法、减法、乘法和除法示例

    对于这些编码示例，以下是输出片段：

    ![](img/Figure-10.38.jpg)

    **图 10.38：** 输出

*   `numpy.power()`

    此函数返回第一个数组的元素提升到第二个数组或标量值的幂，逐元素计算。

    ![](img/Figure-10.39.jpg)

    **图 10.39：** `power()` 函数

    在此示例中，我们可以看到输入数组的每个元素都提升到 2 次幂。

*   `numpy.mod()`

    此函数返回两个数组对应元素之间除法的余数。在下面的示例中，我们可以看到，如果我们将 `arr1` 和 `arr2` 作为函数 `NumPy.mod()` 的参数传递，它将逐元素返回余数：

    ![](img/Figure-10.40.jpg)

    **图 10.40：** `mod()` 函数

*   `numpy.reciprocal()`

    此函数返回输入数组的数学倒数。对于整数类型数组，如果数组元素大于 1，它将返回 0；以下代码片段演示了理解此函数的示例：

    ![](img/Figure-10.41.jpg)

    **图 10.41：** `reciprocal()` 函数

    在示例 #2 中，我们可以看到输入数组的类型是 `int`，因此对于大于 1 的数组元素，它返回 0。

### NumPy 中的排序

排序意味着将数据按某种顺序排列，这是进行数据分析时的常见需求。NumPy 有 `numpy.sort()` 函数来对数据进行排序。此函数接受输入数组并返回排序后的数组。

**语法**：`numpy.sort(input_array, axis=- 1, kind=None, order=None)`，其中

`input_array`：是需要排序的输入数组。

`axis`：此参数指定需要沿其排序的输入数组的轴。如果 `axis= None`，数组在排序前会被展平。默认值为 -1，表示沿最后一个轴排序。



**`kind`**：此参数是可选的排序算法（`'quicksort'`、`'mergesort'`、`'heapsort'`、`'stable'`）。默认值为 `'quicksort'`。

**`order`**：此参数用于根据指定的字段名称对输入数组进行排序。

以下是一个代码片段，其中展示了各种示例：

![](img/Figure-10.42.jpg)

**图 10.42：** `sort()` 的示例

让我们逐一理解这些示例：

**示例 #1**：在示例 #1 中，我们使用 `sort()` 函数对数组进行了排序，没有提及任何关于轴的信息。在这种情况下，它采用了轴的默认值，即按行排序。

**示例 #2**：在示例 2 中，我们指定了 `axis=None`，这意味着没有轴，因此在这种情况下，它将返回一个扁平化的已排序数组。我们可以在输出中看到这一点。

**示例 #3**：示例 #3 的 `sort()` 函数带有参数 `axis=0`，这意味着它是第一个轴，用于沿 `axis=0`（即按列）对数组进行排序。我们可以在输出中看到，已排序的数组的值是按列排列的。

现在，让我们讨论参数 `order`。这是可选的，但如果你有一个带有字段名称的数组，并希望按某个字段对数组进行排序，此选项会很有用。让我们看下面的例子以更好地理解它：

![](img/Figure-10.43.jpg)

**图 10.43：** 带有 `order` 字段名称的 `sort()` 示例

在这个例子中，我们必须首先创建一个结构体类型（`emp_dt`），它包含字段 `emp_name` 和 `dept_no`。在第 7 行创建一个数组 `arr_input`，其 `dtype=emp_dt`。之后，在第 12 行，我们创建了另一个数组 `out_arr`，它是输入数组按字段名称 `emp_name` 排序后的副本。因此，我们按 `emp_name` 字段对输入数组 `arr_input` 进行排序。类似地，我们也可以按其他字段对此数组进行排序。

### 将数据写入文件

NumPy 提供了 `numpy.save()` 和 `numpy.savetxt()` 函数来将数据存储到文件中。以下是这些函数的更多细节和编码示例：

*   `numpy.save()`

    此函数将 `ndarray` 对象存储到带有 `npy`（NumPy 内部文件格式）扩展名的文件中。此函数存储数据以及与该数组相关的元数据，例如形状等。

    以下示例展示了如何使用 `numpy.save()` 函数将 `ndarray` 存储到文件中：

    ![](img/Figure-10.44.jpg)

    **图 10.44：** `save()` 函数

*   `numpy.savetxt()`

    此函数将 `ndarray` 数据存储到纯文本文件（例如 CSV、txt 等）中，并使用用户指定的分隔符和标题。

    以下示例展示了如何使用 `numpy.savetxt()` 函数将 ndarray 存储到文件中：

    ![](img/Figure-10.45.jpg)

    **图 10.45：** `savetxt()` 函数

    在这个例子中，我们首先创建了一个具有结构体数据类型 `emp_dt` 的数组 `arr_input`。之后，我们使用了 `np.savetxt("data/emp_dt.csv", arr_input, fmt = '%s', delimiter=',', header='emp_name, dept_no')`，其中 `"data/emp_dt.csv"` 是带有文件夹路径的输出文件名。

    `fmt`：是我们希望文件使用的格式，对于字符串是 `%S`，对于整数则是 `%d`。

    `arr_input`：是我们希望保存到文件的 NumPy 数组。

    `delimiter = ','`：表示希望使用逗号分隔符保存文件，我们也可以根据需要提供其他字符作为分隔符。

    `header='emp_name, dept_no'`：希望在文件中添加标题，如果不添加，我们不会为此参数传递任何值，它将在没有标题的情况下保存数组数据到文件。因此，通过这种方式，我们可以使用 `savetxt()` 函数保存文件。

    **示例 #2** 首先创建了一个名为 `num_array` 的数组，然后使用 `savetxt()` 函数将 `num_array` 数据存储到文件中。与示例 #1 类似。

### 从文件读取数据

我们可以使用 `numpy.load()` 或 `numpy.loadtxt()` 函数将文件数据读入 ndarray。以下是关于这些函数及其用法的更多信息：

*   `numpy.load()`

    此函数加载带有 npy（numpy 文件格式）扩展名的 ndarray 对象。

    ![](img/Figure-10.46.jpg)

    **图 10.46：** `load()` 函数

    在这个例子中，我们将文件 `emp_dt.npy` 加载到了数组 `array_read1` 中。

*   `numpy.loadtxt()`

    此函数从带分隔符的纯文本文件（如 CSV、txt 等）中将数据加载到 ndarray 对象中。

    以下示例演示了如何使用 `loadtxt()` 函数：

    ![](img/Figure-10.47.jpg)

    **图 10.47：** `loadtxt()` 函数

在这个代码片段中，我们有两个例子。让我们逐一理解它们。

**示例 #1**：在这个例子中，我们尝试从一个逗号分隔的 CSV 文件中加载结构体类型的数据。因此，首先在第 2 行我们定义了结构体数据类型 `emp_dt`，在第 4 行我们使用 `np.loadtxt("data/emp_dt.csv", delimiter=',', skiprows=1, dtype= emp_dt)` 将数据加载到数组 `array_read2` 中；其中 –

`"data/emp_dt.csv"`：是需要加载到数组中的文件路径（包含目录位置）。

`delimiter=','`：是字段分隔符。

`skiprows=1`：在将文件数据加载到数组时，将跳过第一行。

`dtype= emp_dt`：数据类型，在这个例子中是结构体数据类型，所以给出 `emp_dt`。

在这个例子的输出中，我们可以看到现在 `array_read2` 已从文件中加载了正确的数据，并在输出中显示。

**示例 #2**，这里由于数据文件具有内置类型（本例中是 int），因此我们不需要像示例 #1 那样定义任何结构体类型。另外，如果你观察到，我们在使用 `savetxt()` 函数加载数据时没有传递 `skiprows` 参数，因为输入文件中没有标题。通过这种方式，我们可以从文件中加载数据。

### 结论

在本章中，我们学习了 NumPy 库的各种特性和函数。我们理解并实践了 NumPy，了解了如何使用它，以及进行数值分析所需的各种其他有用函数和方法。

在下一章中，我们将介绍另一个重要的 Python 库——matplotlib。Matplotlib 也是一个流行的数据可视化库。

### 问题

1.  什么是 NumPy，为什么它如此受欢迎？

2.  什么是数组切片？

3.  创建 NumPy 数组有哪些不同的方式？

4.  我们如何对 ndarray 数据进行排序？

5.  NumPy 中有哪些基本的统计和算术函数？请举例说明。

# 第 11 章

## Matplotlib 简介

在上一章中，我们学习了 NumPy 库，一个著名的数值数据分析库。我们学习了该库的各种函数和特性。

数据分析过程不足以得出结论或总结数据的洞察。由于我们必须有效地呈现数据分析结果，并且需要一些图表或图形来表示分析结果，因此数据可视化应运而生。

数据可视化是数据分析的重要组成部分；在本章中，我们将借助 Matplotlib 库（一个广泛使用的 Python 数据可视化库）学习数据可视化的基础知识。

### 结构

在本章中，我们将讨论以下主题：

*   什么是数据可视化？

*   什么是 Matplotlib？

*   Matplotlib 入门

*   使用 Matplotlib 绘制简单线图

*   Matplotlib 中的面向对象 API

*   Matplotlib 中的 `subplot()` 函数

*   自定义绘图

    *   添加标题

    *   添加轴标签

    *   在绘图中添加文本

    *   添加标记

    *   添加线条样式、线条颜色和线条宽度

    *   添加网格线

    *   设置轴限制

    *   添加刻度和刻度标签

*   Matplotlib 中的一些基本图表类型

    *   条形图



## 直方图

*   散点图

*   饼图

*   将图表导出为文件

    *   将图表导出为 PDF 文件

    *   将图表导出为 JPEG 文件

### 学习目标

学完本章后，你应该能够回答：

*   什么是 Matplotlib，为什么我们需要数据可视化？

*   如何使用 matplotlib 的各种方法和选项来绘制数据？

*   如何根据需要自定义图表？

*   如何将图表导出为 PDF 和 JPEG 文件？

### 什么是数据可视化

数据可视化是使用可视化图表、可视化图形等将数据以图形方式呈现。数据可视化旨在以视觉形式呈现数据，以便以交互方式理解数据背后的故事。换句话说，我们可以说数据可视化是讲述我们从数据分析过程中收集或得出的事实故事的一种方式。

有多种专门用于数据可视化的工具，如 Tableau 和 Power BI。Python 也有有效且有用的库，如 Matplotlib、Seaborn、Ploty、Bokeh 等。

### 什么是 Matplotlib？

Matplotlib 是一个广泛使用且功能强大的 Python 库，用于借助可视化图表和图形来可视化地呈现信息。它拥有多种图表，可根据需要和规格来呈现数据。

我们将在本章的后续部分介绍 Matplotlib 的基础知识。

### Matplotlib 入门

如果你使用 Anaconda 平台进行 Python 开发，那么 Matplotlib 是预装的。否则，你需要使用像 pip 这样的包管理器，通过以下命令来安装它：

![](img/Figure-11.1.jpg)

**图 11.1：** `pip install matplotlib`

*   一旦安装了 matplotlib，我们就需要导入它。然后，我们就可以使用底层的函数和方法来绘图。让我们看看如何导入 matplotlib 并打印其版本。

    ![](img/Figure-11.2.jpg)

    **图 11.2：** 检查版本

### 使用 Matplotlib 绘制简单折线图

在 Matplotlib 中，我们有一个子模块 plot。因此，借助这个模块，我们可以绘制我们的图表。让我们看下面的例子来创建一个简单的折线图：

![](img/Figure-11.3.jpg)

**图 11.3：** 简单折线图

让我们理解这个例子；这里，首先，我们从 Matplotlib 导入了 `pyplot` 模块。

在第 1 行，我们导入了 Matplotlib 的 `pyplot` 子模块，并使用别名 `plt`。

在第 3 行和第 4 行，我们创建了两个列表 `x` 和 `y`，其中包含可以视为二维图形上 x 轴和 y 轴坐标的数字。

在第 5 行，现在我们调用了 `plot()` 函数，该函数将接受 x 和 y 坐标值，并将这些值绘制在图形上。由于我们使用的是 Jupyter Notebook，这里不需要调用 `show()` 函数。但是，如果一个单元格中有多个图表，则需要在每个图表后调用 `show()` 来显示所有图表；否则，在笔记本中，它将只显示最后一个图表。现在在图形中，我们可以看到它绘制了一条折线图。

### Matplotlib 中的面向对象 API

我们已经看到了使用 Matplotlib 的 `pyplot` 模块绘制简单图表的例子，这是一种函数式方法，使用基于状态的接口。但 Matplotlib 还有另一个接口，即面向对象接口。在这种情况下，我们在 `matplotlib.figure.Figure` 类的实例或对象上使用 `matplotlib.axis.Axis` 类的实例或对象。让我们快速了解一下 Matplotlib 中图形和坐标轴的含义。

Matplotlib 图形是绘制所有图表元素的顶层容器，图形可以包含一个或多个坐标轴，坐标轴是图形上用于绘制数据的附加区域，或者我们可以说坐标轴是图形上的单个图表。

让我们看下面的例子：使用面向对象接口来绘制我们之前使用 pyplot 接口绘制的简单折线图。

![](img/Figure-11.4.jpg)

**图 11.4：** 使用图形和坐标轴的简单折线图

让我们理解这个面向对象接口的例子。在第 2 行，我们创建了图形的实例对象 `fig`。

在第 3 行，我们添加了坐标轴对象，其值为 `0.1,0.1,1,1`，分别对应坐标轴或子图的 left、bottom、width 和 height。在第 5 行和第 6 行，我们给出了 x 轴和 y 轴的值列表。

在第 7 行，我们在坐标轴 `ax` 上调用了方法 `plot()`，并传递了 x 和 y 轴的值，这将在坐标轴 `ax` 中绘制相应的图表。

在第 8 行，我们调用了函数 `show()` 来显示图表。

### Matplotlib 中的 subplot() 函数

假设我们需要在 matplotlib 中的一个图形中绘制多个图表，那么我们可以使用 `subplot()` 函数。该函数接受行数和列数作为参数来生成子图。

以下是理解 `subplot()` 函数的代码示例：

### 示例 #1（1 行 2 列子图）

![](img/Figure-11.5.jpg)

**图 11.5：** `subplot()` 函数 - 示例 #1

在这个代码片段中，第 2 行，我们调用了函数 `subplot()`，参数为 `nrows=1` 和 `ncols=2`，意味着我们想要一个一行两列的子图网格。这将返回图形和坐标轴数组。

我们可以使用索引来访问子图，例如 `axis[0]` 表示第一个子图，`axis[1]` 表示第二个子图。它遵循简单的数组索引概念来访问子图对象。第 7 行和第 8 行指示将数据传递给子图上的图表。

### 示例 #2（2 行 2 列子图）

让我们看下面的代码片段，我们创建一个 2 行 2 列的子图，即 4 个子图。

![](img/Figure-11.6.jpg)

**图 11.6：** `subplot()` 函数 - 示例 #2

在这个例子中，我们在图形上创建了一个两行两列的子图网格。同时，我们可以在第 9 行及后续行中看到，我们如何使用索引概念来访问特定的子图对象。

### 自定义图表

我们已经对在 Matplotlib 中创建图表和子图有了基本的了解。让我们进一步了解如何自定义图表，例如设置标题、坐标轴名称以及其他根据需要创建图表所必需的元素。以下是一些重要的自定义图表设置。

*   **添加标题**

    要添加子图的标题，我们有函数 `matplotlib.set_title()`；该函数接受标题文本和标题位置作为参数。

    在下面的代码片段中，我们可以看到在第 8 行，我们使用了函数 `set_title()`，并传递了 "Simple line plot" 和 `loc='center'` 作为参数：

    ![](img/Figure-11.7.jpg)

    **图 11.7：** 为图表添加标题

*   **添加坐标轴标签**

    我们有 `matplotlib.set_xlabel()` 和 `matplotlib.set_ylabel()` 函数来设置坐标轴标签。让我们看下面的例子来更好地理解它。

    在下面的代码片段中，第 11 行和第 12 行，我们将 "X-Axis" 作为 x 轴的标签，将 "Y-Axis" 作为 y 轴的标签传递。

    ![](img/Figure-11.8.jpg)

    **图 11.8：** 添加坐标轴标签

*   **在图表中添加文本**

    有时，我们需要在图表中添加一些文本，因此我们有函数 `matplotlib.text(<x-axis position>, <y-axis position>, <text>)`。该函数需要三个参数：x 轴位置、y 轴位置以及我们想要放在图表上的文本；请参阅下面的例子以更好地理解它。

    在下面的例子中，我们在位置 `(3,4)` 添加了文本 "Simple Line"，这意味着 x 轴=3，y 轴=4。

    ![](img/Figure-11.9.jpg)

    **图 11.9：** 在图表中添加文本

*   **添加标记**



我们可以使用 `plot()` 函数的 `marker` 关键字参数来指定绘图中的 (x,y) 点，并使用指定的符号标记。在第 18 行，我们使用 `ax.plot(x,y, marker='o')` 将绘图设置为圆形标记。我们也可以使用 `marker='s'`、`marker='v'` 等其他标记，如下表所示：

![](img/Figure-11.10.jpg)

**图 11.10：** 添加标记

| **标记值** | **描述** |
| --- | --- |
| `marker='o'` | 圆形 |
| `marker='*'` | 星形 |
| `marker='.'` | 点 |
| `marker=','` | 像素 |
| `marker='x'` | X 形 |
| `marker='X'` | 实心 X 形 |
| `marker='+'` | 加号 |
| `marker='P'` | 实心加号 |
| `marker='s'` | 正方形 |
| `marker='D'` | 菱形 |
| `marker='d'` | 瘦菱形 |
| `marker='p'` | 五边形 |
| `marker='H'` | 六边形 |
| `marker='h'` | 六边形 |
| `marker='v'` | 下三角形 |
| `marker='^'` | 上三角形 |
| `marker='<'` | 左三角形 |
| `'>'` | 右三角形 |
| `'1'` | 下三叉 |
| `'2'` | 上三叉 |
| `'3'` | 左三叉 |
| `'4'` | 右三叉 |
| `'\|'` | 竖线 |
| `'_'` | 横线 |

#### 添加线条样式、颜色和宽度

要自定义绘图的线条样式，我们可以在 `plot()` 函数中传递 `linestyle` 参数，其有效值如 `':'` 表示点线，`'--'` 表示虚线等。类似地，我们可以使用 `color` 和 `linewidth` 参数来设置绘图线条的颜色和宽度。

在下面的示例中，我们可以看到在第 18 行，我们使用了参数 `linestyle="--"` 将绘图线条设置为虚线，`color ='red'` 将线条颜色设置为红色，`linewidth='3'` 将线条宽度设置为 3 磅：

![](img/Figure-11.11.jpg)

**图 11.11：** 线条样式、颜色和宽度

我们也可以使用 `'-'` 实线、`':'` 点线、`'-.'` 点划线作为 `linestyle` 的值。

#### 添加网格线

我们可以使用 `grid()` 函数在绘图上添加网格线。让我们看下面的示例#1，其中我们在第 21 行使用了 `ax.grid()` 函数，并在绘图上添加了 x 轴和 y 轴的网格线。

我们也可以添加特定于轴的网格线；我们可以在示例#2 和示例#3 中看到，其中我们分别添加了对应于 x 轴和 y 轴的网格线。

##### 示例#1：`grid()`

![](img/Figure-11.12.jpg)

**图 11.12：** `grid()` -示例#1

##### 示例#2：`grid(axis='x')`

在下面的示例中，我们使用了 `ax.grid(axis='x')` 函数来绘制与 x 轴相关的网格线：

![](img/Figure-11.13.jpg)

**图 11.13：** `grid()` -示例#2

##### 示例#3：`grid(axis='y')`

在下面的示例中，我们使用了 `ax.grid(axis='y')` 函数来绘制与 y 轴相关的网格线：

![](img/Figure-11.14.jpg)

**图 11.14：** `grid()` -示例#3

#### 设置坐标轴范围

虽然 Matplotlib 会自动设置坐标轴（如 x 轴或 y 轴）上显示的最小值和最大值，但它也提供了 `set_xlim()` 和 `set_ylim()` 等函数来设置坐标轴的值范围。

![](img/Figure-11.15.jpg)

**图 11.15：** 设置坐标轴范围

#### 添加刻度和刻度标签

Matplotlib 提供了 `set_xticks()`、`set_xticklables()`、`set_ytickes()` 和 `set_yticklables()` 函数来设置 x 轴和 y 轴的刻度和刻度标签。让我们看下面的示例以更好地理解这一点：

##### 示例#1 `set_xticks()` 和 `set_xticklables()`

在这个示例中，我们可以在下面的代码片段中看到，在第 15 行和第 16 行，我们设置了 x 轴的刻度和刻度标签：

![](img/Figure-11.16.jpg)

**图 11.16：** 添加刻度和刻度标签 -示例#1

##### 示例#2 `set_yticks()` 和 `set_yticklables()`

在这个示例中，我们可以在下面的代码片段中看到，在第 15 行和第 16 行，我们设置了 y 轴的刻度和刻度标签：

![](img/Figure-11.17.jpg)

**图 11.17：** 添加刻度和刻度标签 -示例#1

### Matplotlib 中一些基本的图表类型

Matplotlib 具有多种函数来绘制代表特定目的数据的多种图表：条形图、直方图等。我们将在下面讨论其中一些：

#### 条形图

条形图用于绘制分类数据。Matplotlib 有 `bar()` 函数来绘制条形图。

![](img/Figure-11.18.jpg)

**图 11.18：** 条形图

## 直方图

直方图适合显示数值数据的频率分布。Matplotlib 有 `hist()` 函数来绘制直方图。在下面的代码片段中，我们绘制了一个直方图，以查看员工薪资在员工中的分布范围：

![](img/Figure-11.19.jpg)

**图 11.19：** 直方图

#### 散点图

散点图用于比较变量，以及比较一个变量受另一个变量影响的程度。Matplotlib 有 `scatter()` 函数来绘制散点图。

下面的示例是一个带有缩放点的散点图，用于查看产品之间的利润：

![](img/Figure-11.20.jpg)

**图 11.20：** 散点图

#### 饼图

饼图适合表示数据的贡献。Matplotlib 有 `pie()` 函数来绘制饼图。在下面的示例中，我们规划了一个关于不同课程学生人数和招生情况的饼图：

![](img/Figure-11.21.jpg)

**图 11.21：** 饼图

### 将绘图导出到文件

我们可以将绘图导出为 pdf 文件和 jpeg 图像文件。Matplotlib 提供了这两种方法的函数。让我们看下面的示例：

#### 将绘图导出为 jpeg 文件

我们可以将绘图保存为 pdf 文件和 jpeg 图像文件。Matplotlib 有 `savefig()` 函数。在下面的示例中，我们在第 11 行将图形（绘制的饼图）保存为 jpeg 文件：

![](img/Figure-11.22.jpg)

**图 11.22：** 导出为 jpeg

以下是我们保存的绘图的 jpeg 图像：

![](img/Figure-11.23.jpg)

**图 11.23：** 导出为 jpeg 的绘图

#### 将绘图导出为 pdf 文件

将绘图导出为 pdf 文件不能直接完成；我们将使用 `savefig()` 函数，但为了实现这一点，我们需要借助 `matplotlib.backend.backendpdf` 中的 pdf pages 模块。让我们理解下面的示例。在下面的示例中，我们在第 2 行导入了 Pdf pages，然后在第 12 行使用 `Pdfpages()` 创建了 mypdf 对象，并将文件名作为参数。之后，我们通过传递对象 `fig` 作为参数值执行了 `savefig()` 函数。

![](img/Figure-11.24.jpg)

**图 11.24：** 导出为 pdf

以下是我们导出到 pdf 文件的绘图的 pdf 片段：

![](img/Figure-11.25.jpg)

**图 11.25：** 导出为 pdf 的绘图

因此，通过使用我们之前讨论的这些方法，我们可以将绘图导出或保存到文件中以供将来使用。

### 结论

在本章中，我们学习了 Matplotlib 库的各种特性和功能。我们理解并实践了 Matplotlib，了解了如何使用它，以及数据可视化所需的各种其他有用函数和方法。

我们已经涵盖了数据分析概念、工具和必要的 Python 库的所有重要基础知识。在下一章中，我们将把所有内容联系起来，并使用我们积累的知识解决一个完整的数据分析任务。

### 问题

1.  什么是 Matplotlib，为什么它如此受欢迎？

2.  在 matplotlib 中，图形和坐标轴是什么？

3.  matplotlib 中是否有用于绘制数据的面向对象 API？



4.  如何在 matplotlib 中绘制条形图、直方图、散点图和饼图？

5.  如何将图表导出为 pdf 和 jpeg 文件？

# 第 12 章

## 串联知识点——逐步数据分析与实践案例

我们已经涵盖了 Python 编程语言的基本构建块、数据分析的基础知识，以及一些重要的 Python 库，如 Pandas、NumPy 和 Matplotlib。因此，现在要执行任何基本的数据分析任务，我们已经具备了所有必要的先决条件。

在本章中，我们将讨论一个端到端的数据分析问题，并执行一个端到端的数据分析任务，我们可以利用我们在前面章节中学到的过去的知识。

### 本章结构

在本章中，我们将讨论以下主题：

*   理解数据集

*   理解问题陈述

*   将数据集导入 DataFrame

*   探索、选择、清理和准备数据

*   执行数据分析并绘制摘要

### 学习目标

学完本章后，你应该能够：

*   理解如何解决实时数据分析问题

*   从外部文件读取和分析数据

*   通过分析数据和绘制结果来找到答案

### 理解数据集

我们的数据集将取自世界银行 (`https://data.worldbank.org/`)。青年全球失业率信息：失业率是一个重要指标。该数据集包含 267 个国家从 1991 年到 2021 年的青年失业信息。

该数据集包含以下列：

`'Country Name', 'Country Code', '1991', '1992', '1993', '1994', '1995',`

`'1996', '1997', '1998', '1999', '2000', '2001', '2002', '2003', '2004',`

`'2005', '2006', '2007', '2008', '2009', '2010', '2011', '2012', '2013',`

`'2014', '2015', '2016', '2017', '2018', '2019', '2020', '2021'`

`Country Name` 列包含国家名称，`Country Code` 列包含三个字符的国家代码，其余以年份命名的列（如 1991, 1992....2021）包含该特定年份的失业率。

### 问题陈述

我们需要分析过去五年（2017 年至 2021 年）的青年全球失业数据集，以回答以下问题并绘制结果：

*   列出 2021 年青年失业率大于或等于 25% 的所有国家。

*   列出 2021 年青年失业率小于或等于 1% 的所有国家。

*   2017 年至 2021 年平均青年失业率最高的 10 个国家

*   2017 年至 2021 年平均青年失业率最低的 10 个国家

*   受 COVID 影响最大的 10 个国家（2019 年和 2020 年）

*   受 COVID 影响最小的 10 个国家（2019 年和 2020 年）

### 在给定数据集上执行数据分析的逐步示例

现在，我们对数据集有了概念，也了解了问题陈述以及我们需要分析并从中获取信息的要点。以下是此过程的逐步说明：

1.  将数据集导入 DataFrame：

    第一个任务是导入所需的库。在这种情况下，我们需要 Pandas 和 Matplotlib，因此您可以在以下代码片段中看到我们导入了这些库：

    ![](img/Figure-12.1.jpg)

    **图 12.1：** 导入数据

    此外，在第 3 行，我们将数据集 CSV 导入到 pandas DataFrame 中。

2.  探索、选择、清理和准备数据：

    1.  查看列：

        我们可以使用 `data.columns` 从 dataframe data 中获取所有列。

        ![](img/Figure-12.2.jpg)

        **图 12.2：** 显示列

    2.  显示 DataFrame data 的前 5 行：

        在以下代码片段中，我们使用 `data.head()` 显示 DataFrame data 的前五行：

        ![](img/Figure-12.3.jpg)

        **图 12.3：** head()

    3.  显示 data frame data 的最后五行：

        在以下代码片段中，我们使用 `data.tail()` 显示 data frame data 的最后五行：

        ![](img/Figure-12.4.jpg)

        **图 12.4：** tail()

    4.  显示 DataFrame 的形状（行和列）：

        在以下代码片段中，我们使用 `data.shape()` 显示 DataFrame data 的形状；它有 266 行和 33 列。

        ![](img/Figure-12.5.jpg)

        **图 12.5：** 显示形状

    5.  从给定数据集中选择数据子集：

        如问题陈述中所述，我们需要对 2017 年至 2021 年的给定要点进行数据分析。因此，最好只选择该数据子集。在以下代码片段中，我们执行了相同的操作：

        正如您在以下代码片段中看到的，我们使用了 iloc 函数，并传递了行范围和列子集，以从 DataFrame 中切片特定数据，并创建了一个新的 DataFrame `data_5yr`。

        `Data.iloc[:,[0,1,28,29,30,32,32]]`，这里 0,1,28,29,30,31,32 是 DataFrame 中列 Country Name, Country Code, 2017, 2018, 2019, 2020 和 2021 的对应列索引。

        ![](img/Figure-12.6.jpg)

        **图 12.6：** 切片数据

        我们可以使用 `data_5yr.columns` 查看新 DataFrame (`data_5yr`) 的列。

        ![](img/Figure-12.7.jpg)

        **图 12.7：** 显示列

    6.  检查空值。

        我们使用 `isnull()` 函数检查 data frame 中存在的空值。在以下示例中，我们可以看到某些列有空值：

        ![](img/Figure-12.8.jpg)

        **图 12.8：** 检查空值计数

    7.  删除包含空值的行。

        以下代码片段包含删除在列 2017、2018、2019、2020 和 2021 中具有空值的行的代码；如果任何国家没有失业信息，那么最好删除该行。我们在以下代码片段中执行了相同的操作：

        ![](img/Figure-12.9.jpg)

        **图 12.9：** 删除空值

        我们可以看到，从 DataFrame 中删除空行后，没有空值存在。

    8.  检查重复项：

        在以下代码片段中，我检查了重复项，发现没有重复数据存在：

        ![](img/Figure-12.10.jpg)

        **图 12.10：** 检查重复项

    9.  检查列的数据类型：

        在以下代码片段中，我们打印了 DataFrame 中所有列的数据类型：

        ![](img/Figure-12.11.jpg)

        **图 12.11：** 显示列的数据类型

    10.  对 DataFrame 进行排序：

        在以下代码片段中，我们按 `Country Name` 列对 data frame 进行了排序：

        ![](img/Figure-12.12.jpg)

        **图 12.12：** 对 data frame 进行排序

    11.  设置索引：

        我们在以下代码片段中将 `Country Code` 列设置为索引：

        ![](img/Figure-12.13.jpg)

        **图 12.13：** 将列设置为索引

    12.  添加两个新列 `5yrs_avg` 和 `covid_Yr_diff`：

        为了分析某些要点，我们需要最近五年（从 2017 年到 2021 年）的平均失业信息。因此，为此，我们必须使用 2017 年到 2021 年的信息计算平均值，并且我们需要将它们存储在现有 data frame 的某些列中。在我们的例子中，我们使用列名 `5yrs_avg`。



在以下编码中，代码片段展示了相同的操作；在第 1 行，我们选取了列（2017、2018、2019、2020 和 2021）的子集，并按行计算平均值（`axis =1`），然后将其存储在数据框`data_5r`的`5yrs_avg`列中。

在第 2 行，我们显示了带有新列`5yrs_avg`的同一数据框。

![](img/Figure-12.14.jpg)

**图 12.14：** 添加列`5yrs_avg`

类似地，我们需要另一个列，其中包含 2019 年和 2020 年信息的差异，用于分析 COVID 情况对失业率的影响。这里，我们假设除了 COVID 之外，忽略所有其他导致失业率变化的因素。以下是我们在现有 DataFrame 中计算新列`covid_Yr_diff`的代码片段：

![](img/Figure-12.15.jpg)

**图 12.15：** 添加列`covid_Yr_diff`

#### 13. 绘制`5yer_avg`失业数据

以下是对应所有国家（x 轴：国家，y 轴：失业率）的`5yer_avg`失业率的代码片段和绘制的条形图：

![](img/Figure-12.16.jpg)

**图 12.16：** `5yer_avg`失业数据图

因此，我们已经为后续的分析任务准备了一个完整的数据框：

##### 1. 执行数据分析并绘制摘要

因此，我们已经准备好了一个完整的数据框，用于后续的分析任务。

###### 1.1 列出 2021 年青年失业率大于或等于 25%的所有国家

在以下编码中，我们尝试选择失业率大于或等于 25%的所有记录：因此，在此条件下我们得到了三个国家：

![](img/Figure-12.17.jpg)

**图 12.17：** 失业率 >=25

##### 2. 列出 2021 年青年失业率小于或等于 1%的所有国家

在以下编码中，我们尝试选择失业率小于或等于 1%的所有记录：因此，在此条件下我们得到了三个国家：

![](img/Figure-12.18.jpg)

**图 12.18：** 失业率 <=1

##### 3. 2017 年至 2021 年青年失业率平均值最高的 10 个国家

在以下代码片段的第 1 行，我们首先按列`5yr_avg`降序排序数据，这意味着最高值在顶部。我们从中切片了前十行，这样我们就得到了 2017 年至 2021 年青年失业率平均值最高的 10 个国家。

![](img/Figure-12.19.jpg)

**图 12.19：** 2017 年至 2021 年平均失业率最高的 10 个国家

在以下代码片段中，显示了 2017 年至 2021 年青年失业率平均值最高的 10 个国家的图表：

![](img/Figure-12.20.jpg)

**图 12.20：** 2017 年至 2021 年平均失业率最高的 10 个国家图表

##### 4. 2017 年至 2021 年青年失业率平均值最低的 10 个国家

在以下代码片段的第 1 行，我们首先按列`5yr_avg`升序排序数据，这意味着最低值在顶部。然后，我们从中切片了前十行，这样我们就得到了 2017 年至 2021 年青年失业率平均值最低的 10 个国家的信息。

![](img/Figure-12.21.jpg)

**图 12.21：** 2017 年至 2021 年平均失业率最低的 10 个国家

在以下代码片段中，显示了 2017 年至 2021 年青年失业率平均值最低的 10 个国家的图表：

![](img/Figure-12.22.jpg)

**图 12.22：** 2017 年至 2021 年平均失业率最低的 10 个国家图表

##### 5. COVID 对失业率影响最大的 10 个国家（针对紧邻的 2019 年和 COVID 年 2020 年）

在以下代码片段的第 1 行，我们首先按列`covid_Yr_diff`（此列计算为 2020 - 2019 的值）降序排序数据，这意味着最高值在顶部。我们从中切片了前十行，这样我们就得到了 COVID 影响最大的 10 个国家（针对紧邻的 2019 年和 COVID 年 2020 年）。

![](img/Figure-12.23.jpg)

**图 12.23：** COVID 对失业率影响最大的 10 个国家

以下是 COVID 影响最大的 10 个国家（针对紧邻的 2019 年和 COVID 年 2020 年）的图表代码片段：

![](img/Figure-12.24.jpg)

**图 12.24：** COVID 对失业率影响最大的 10 个国家图表

##### 6. COVID 影响较小的 10 个国家（针对紧邻的 2019 年和 COVID 年 2020 年）

在以下代码片段的第 1 行，我们首先按列`covid_Yr_diff`（此列计算为 2020 - 2019 的值）升序排序数据，这意味着最高值在顶部。我们从中切片了前十行，这样我们就得到了 COVID 影响较小的 10 个国家（针对紧邻的 2019 年和 COVID 年 2020 年）。

![](img/Figure-12.25.jpg)

**图 12.25：** COVID 对失业率影响较小的 10 个国家

以下是 COVID 影响较小的 10 个国家（针对紧邻的 2019 年和 COVID 年 2020 年）的图表代码片段：

![](img/Figure-12.26.jpg)

**图 12.26：** COVID 对失业率影响较小的 10 个国家图表

### 结论

在本章中，我们逐步解决了一个完整的数据分析问题。我们执行了各种任务，将数据导入 DataFrame，探索和理解数据的性质，并根据问题清理和准备数据，以便通过分析数据来回答问题。

我们在本章完成了一个完整的实践示例。此外，我们还绘制了数据分析后得到的结果。

如果你已经完成了到这里，你现在将理解 Python 的基本模块、数据分析以及一些著名的数据分析库。你还将对解决实时数据分析问题有一个良好的概念。

### 索引

**A**

- `聚合函数` 142

**Anaconda**

- 下载 10
- 安装、测试 17
- 安装 10-16

**AND/OR 条件**

- 与`if`语句一起使用 69, 70

- 匿名函数 88

- `append()`函数 146

**参数**

- 关键字参数 86
- 关键字可变长度参数 88
- 位置参数 85, 86
- 位置可变长度参数 87
- 可变长度/任意参数 86

- 算术运算符 24
  - 编码示例 25

- `array()`函数 173

- 赋值运算符 28
  - 编码示例 29

**B**

- 条形图 228

- 位运算符
  - 编码示例 31
  - 位运算符 31

- 内置数据类型 34
  - 字典 57
  - 列表 41
  - 数值型 34
  - 集合 52
  - 字符串 38
  - 元组 48

**C**

- Centrum Wiskunde & Informatica (CWI) 2

- `close()`函数 98

- `concat()`函数 154

- 条件语句
  - AND/OR 条件，与`if`语句一起使用 69, 70



# D

## 数据分析
- 106

## 数据类型
- 111

## 描述性数据分析
- 107

## 诊断性数据分析
- 108

## 重要性
- 107

## 预测性数据分析
- 108

## 规范性数据分析
- 108

## 工具，使用
- 111

## 用例
- 237-250

## 与，数据分析对比
- 106, 107

## 数据分析流程
- 108

## 数据分析
- 110

## 数据清洗
- 110

## 数据收集
- 109

## 数据解释与结果总结
- 110

## 数据准备
- 110

## 数据可视化
- 110

## 需求，收集与规划
- 109

## DataFrame. *参见* pandas DataFrame

## `DataFrame.columns`
- 127

## `DataFrame.describe()`
- 126

## `DataFrame.dtypes`
- 127

## `DataFrame.head(n)`
- 125

## `DataFrame.info()`
- 126

## `DataFrame.replace()`
- 140

## `DataFrame.shape`
- 124

## `DataFrame.tail(n)`
- 125

## 数据结构，在 Pandas 中
- `DataFrame` 117
- `pandas series` 117

## 数据类型，用于数据分析
- 半结构化数据 111
- 结构化数据 111
- 非结构化数据 111

## 数据类型，在 NumPy 中
- 181, 182
- 示例 185
- 浮点数据类型 184
- 整数示例 183
- 结构化数据类型 185, 186

## 数据可视化
- 210, 211

## 默认参数
- 86

## 描述性数据分析
- 107

## 诊断性数据分析
- 108

## 字典
- 57
- 元素成员资格，检查 59
- 元素，添加 58
- 项目，移除 59
- 项目，访问 58
- 迭代 60
- 键或值可迭代对象，转换为 61
- 键列表，获取 60
- 元组列表，获取 60
- 值列表，获取 60
- 使用 58

## `drop_duplicates()` 函数
- 133

## `drop()` 函数
- 152

## `dropna()` 函数
- 134

## `dropna(subset)`
- 135

## `duplicated()` 函数
- 132

# E

## else 语句
- 使用，与循环一起 78, 79

# F

## 文件
- 关闭 97, 98
- 内容，读取 99-101
- 内容，写入 101, 102
- 打开 96, 97

## `fillna()` 函数
- 136

## `filter()` 函数
- 使用 89

## for 循环
- 76

## 函数
- 参数 85
- 定义 84, 85
- 参数 85

# G

## `groupby()` 函数
- 141

# H

## 直方图
- 228

# I

## 恒等运算符
- 33
- 代码示例 33

## if…else 语句
- 65, 66

## if 语句
- 64, 65

## 缩进
- 64

## IPython
- 111

# J

## `join()` 函数
- 162-165

## Jupyter Notebook
- 运行 18-20
- 测试 21

# K

## 关键绩效指标 (KPIs)
- 107

## 关键字参数
- 86

## 关键字可变长度参数
- 88

# L

## lambda 函数
- 使用，与 `filter()` 一起 89
- 使用，与 `map()` 一起 89
- 使用，与 `reduce()` 一起 90
- 编写 88

## 列表
- 41
- 连接 43
- 元素计数 46
- 元素成员资格，检查 45
- 元素，添加 42
- 项目，移除 44
- 项目，访问 42
- 项目，排序 45
- 长度 46
- 重复 43
- 切片 46
- 字符串，转换为 47
- 元组，转换为 47
- 更新 44
- 使用 42

## 逻辑运算符
- 30
- 编码示例 30

## 循环控制语句
- 79
- `break` 79
- `continue` 80
- `pass` 80

## 循环
- else 语句，与...一起使用 78, 79
- for 循环 76
- 嵌套循环 77
- while 循环 74, 75

# M

## `map()` 函数
- 使用 89

## Matplotlib
- 112, 211
- 面向对象 API 213, 214
- 图表，自定义 216-227
- 简单线图 212
- `subplot()` 函数 214
- 使用 211

## 成员运算符
- 32
- 编码示例 33

## `merge()` 函数
- 157-161

# N

## 嵌套 if 语句
- 67-69

## 嵌套循环
- 77
- for 循环 77, 78
- while 循环 77

## 数值数据类型
- 34
- 类型转换 36
- 复数 35
- 转换 36
- 浮点数 35
- 整数 34

## 数值运算，在 NumPy 中
- 199
- `numpy.mod()` 201
- `numpy.power()` 200
- `numpy.reciprocal()` 201, 202

## Numpy
- 数值运算 199-202
- 统计函数 195-198

## NumPy
- 112, 171, 172
- 数据，从文件读取 206, 207
- 数据类型 181
- 数据，写入文件 204-206
- 排序 202-204

## `numpy.append()`
- 188

## NumPy 数组
- 173
- 创建 173-176
- 创建，从数值范围序列 177, 178
- 创建，使用列表和元组 176, 177
- 元素，删除 188-190
- 元素，插入 188-190
- 索引 178-180
- 连接 191-195
- 重塑 186-188
- 切片 178-180



分割 191-194

`numpy.concatenate()` 191

`numpy.hsplit()` 194

`numpy.hstack()` 192

`numpy.insert()` 190

`numpy.load()` 206

`numpy.loadtxt()` 206, 207

`numpy.save()` 204

`numpy.savetxt()` 205

`numpy.sort()` 函数 202

`numpy.split()` 194

`numpy.vstack()` 193

# O

面向对象接口，在 Matplotlib 中 213, 214

`open()` 函数 96

运算符 24

- 算术运算符 24, 25
- 赋值运算符 28, 29
- 位运算符 31
- 身份运算符 33
- 逻辑运算符 30
- 成员运算符 32, 33
- 关系运算符 26, 27

# P

Pandas 111, 115

- 数据结构 117

## pandas DataFrame

- 聚合 142, 143
- 列，添加 148-151
- 连接 154-156
- 创建 117-119
- 数据清洗 131-140
- 数据，探索 124-127
- 数据，从 CSV 加载 119-121
- 数据，从 Excel 文件加载 123
- 数据，从外部文件加载 119
- 数据，从 JSON 文件加载 123, 124
- 数据，从管道分隔输入文件加载 122
- 数据，从 DataFrame 中选择 128, 129
- 数据，使用多条件选择 130
- 分组 141, 142
- 合并/连接 157
- 排名 145, 146
- 行，添加 146-148
- 行/列，删除 152, 153
- 排序 143-145
- 写入，到外部文件 165-168

## pandas 库

- 定义 115
- 需求 115, 116

## pandas series

- 创建 117

饼图 230

## 绘图

- 条形图 228
- 自定义 216-227
- 导出，到文件 231-233
- 直方图 228, 229
- 饼图 230
- 散点图 229, 230
- 类型 227

位置参数 85

位置可变长度参数 87

预测性数据分析 108

规范性数据分析 108

# Python

- 条件语句 64
- 特性 3-5
- 文件，操作 96
- 历史 2
- 缩进 64
- 循环结构 74
- 测试，在交互式 shell 中 17, 18
- 用例 5
- 版本 2

## Python 模块

- 创建 91
- 使用 92-94

# R

`rank()` 函数 145

`read()` 函数 99, 100

`readline()` 函数 100

`readlines()` 函数 101

## reduce() 函数

- 使用 90

关系运算符 26

- 编码示例 27

`replace()` 函数 136

# S

散点图 229

集合 52

- 元素成员资格，检查 54
- 元素，添加 52
- 项目，访问 52
- 项目，移除 53
- 列表，转换为 57
- 操作 55
- 字符串，转换为 57
- 元组，转换为 57
- 操作 52

## 简单线图

- 创建 212

`sort_index()` 函数 143

排序，在 NumPy 中 202

- 示例 203, 204

`sort_value()` 函数 143

## 统计函数，在 NumPy 中

- `numPy.amaz()` 195
- `numPy.amin()` 195
- `numpy.average()` 197
- `numpy.mean()` 196
- `numPy.median()` 197
- `numpy.percentile()` 198, 199
- `numpy.std()` 198
- `numpy.var()` 198

字符串 38

- 内置方法 40, 41
- 组成部分 39
- 连接 40
- 操作 40

`subplot()` 函数 214

- 示例 214, 215

# T

## 工具，用于数据分析

- IPython 111
- Matplotlib 112
- NumPy 112
- Pandas 111

元组 48

- 连接 49
- 元素成员资格，检查 50
- 元素，添加 49
- 项目，访问 48
- 列表，转换为 51
- 重复 49
- 切片 50
- 字符串，转换为 51
- 操作 48

# U

## 用例

- 数据分析，在数据集上 237-250
- 数据集 236
- 问题陈述 236

## 用例，Python

- 人工智能与机器学习 6
- 自动化 5
- 数据分析 6
- 金融与银行 6
- 医疗保健 5
- 网页抓取 5

# V

可变长度/任意参数 86

变量 24

- 定义规则 24

# W

while 循环 74

- 示例 75

`write()` 函数 101
