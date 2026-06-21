
![](img/cover.jpg)

![封面](img/cover.jpg)

2025 年第一版

版权所有 © BPB Publications, India

ISBN: 978-93-65895-667

保留所有权利。未经出版商事先书面许可，不得以任何形式或任何方式复制、分发或传播本出版物的任何部分，也不得将其存储在数据库或检索系统中，但程序清单除外，这些清单可以输入、存储和执行在计算机系统中，但不能通过出版、影印、录音或任何电子和机械手段进行复制。

# 责任限制与免责声明

本书所含信息在作者和出版商所知范围内真实准确。作者已尽一切努力确保这些出版物的准确性，但对于因本书中任何信息而引起的任何损失或损害，出版商概不负责。

本书中提及的所有商标均被确认为其各自所有者的财产，但 BPB Publications 无法保证这些信息的准确性。

![](img/BPB_Catalogue_QR.png)

[www.bpbonline.com](https://www.bpbonline.com)

# 献词

献给我的父母

Dr. Surendra Kumar Chandrakar 和 Smt. Bhuneshwari Chandrakar，我的兄弟 Shri Pranav Chandrakar

我的嫂子

Smt. Silky Chandrakar

我的妻子

Smt. Priyanka Chandrakar

以及我可爱的儿子

Master Yathartha Chandrakar

# 关于作者

Saurabh Chandrakar 是印度巴拉特重型电气有限公司（BHEL）海得拉巴分部的研发工程师（副经理）。他获得了 BHEL 海得拉巴分部运营部最佳执行奖。他因“电力变压器冗余复合监测系统项目”和“利用内部开发的符合 IEC61850 标准的智能电子设备和光电流互感器进行数字变电站的创新与示范（2020-21 年度）”项目，荣获了 BHEL 卓越奖（Anusandhan 类别）。他拥有 25 项版权、5 项已授权专利和 2 项已提交专利。

此外，他在知名出版社出版了六本书，包括 BPB 新德里（《Python 编程技术》、《人人皆可用的 Python》、《使用 tkinter 和 Python 构建现代 GUI》、《PyQt Python GUI》）、Scitech Publications 金奈（《Matlab 编程技术》）和 IK International 出版社（《微控制器与嵌入式系统设计》）。此外，他还推出了一个名为“首次玩转基础与高级 Python 概念及不同 Python 认证考试完全指南”的 BPB 视频课程，将所有内容整合在一个平台上。

# 关于审稿人

*   Nirakar Padhy 是一位经验丰富的高级数据科学家，拥有扎实的学术背景，持有 Mithibai 学院数学学士学位和利物浦约翰摩尔大学机器学习与人工智能硕士学位。

    他专攻高级机器学习（ML）和人工智能（AI）算法、数学和统计学，并具备扎实的 Python 编程、数据分析和分布式计算技能。Nirakar 在 ML 工程、MLOps、模型部署与监控、CI/CD 流水线以及云计算平台（如 Amazon Web Services (AWS)）方面也十分精通。

    致力于指导下一代数据专业人士，Nirakar 举办研讨会，分享他广博的知识和实践见解，特别是在统计学、数据科学、机器学习和 MLOps 领域。

    在专业追求之外，Nirakar 是一位狂热的电影爱好者，对个人理财也有浓厚兴趣。他喜欢打板球以保持活跃和放松，并且总是在寻找新的爱好和兴趣去探索。

*   Prasenjeet Damodar Patil 在 Sant Gadgebaba Amravati 大学获得电子与通信工程学士学位，在印度 Sangli 的 Walchand 工程学院获得硕士学位。他在 Sant Gadgebaba Amravati 大学获得了电子与通信工程博士学位。他拥有超过 15 年的教学经验。目前，他在浦那 M.I.T A.D.T 大学计算学院担任教授。他在知名期刊上发表了 20 多篇论文。他的研究兴趣包括物联网和数字图像处理。他也是认证的 Google 数据分析专业人士。

# 致谢

首先，我要感谢大家选择这本书。本书是为初学者读者编写的。我借此机会向我的导师“Prof. Nilesh Bahadure Sir”致以问候和感谢，感谢他激励我，并始终与我分享他在 Python 相关主题上的专业知识。我非常感谢能成为他的学生。我感激他对我的信任，始终支持我并推动我取得更多成就。他总是提醒我“千里之行，始于足下”这句话。

感谢我的父母，Dr. Surendra Kumar Chandrakar 和 Smt. Bhuneshwari Chandrakar，我的兄弟，Shri Pranav Chandrakar，我的嫂子，Silky Chandrakar，我挚爱的妻子，Mrs. Priyanka Chandrakar，我可爱的儿子，Yathartha Chandrakar，以及所有多年来激励我并给予我信心的朋友们。最后但同样重要的是，我要向 BPB Publications 的员工表示诚挚的感谢，感谢他们的贡献和见解，使本书的部分内容得以实现。

# 前言

本书旨在向读者介绍 Python 数据科学这一动态领域，揭示驱动数据分析和操作的核心库的功能。对于具有不同编程经验水平的读者，本书是通往`NumPy`、`SciPy`、`Matplotlib`、`Pandas`、`Polars`、`Seaborn`以及如何使用`ChatGPT`来辅助这些开源库的复杂世界的门户。读者将踏上一段实践之旅，通过大量已解决的示例，阐明每个库的实际应用。从基础概念开始，各章节逐步探索高级功能，使读者能够充分利用这些库的全部潜力。无论是掌握使用`pandas`进行数据操作，使用`Matplotlib`可视化洞察，还是利用性能导向的`polars`库，本书都为初学者和经验丰富的数据科学家提供了全面的指南。通过理论理解和实践实施的结合，读者将获得应对现实世界数据挑战所需的技能，并解锁 Python 数据科学生态系统中的巨大可能性。通过掌握数据科学中的开源库，读者将能够应用这些知识来解决现实世界的问题，并根据自己的需求从事各种有用的项目。



本书第一部分致力于深入探索 NumPy 库，为 Python 中高效的数据处理奠定基础。读者将学习基本概念，如 NumPy 数组的创建、列表与数组的区别以及算术运算的应用。本章还将阐明广播和矩阵乘法等高级主题。通过实际示例，本节确保读者全面理解 NumPy 的功能，使其掌握处理各种数据科学应用中数值数据的必要技能。随后，我们将展开介绍 SciPy 和 Matplotlib 的强大功能，拓展读者在科学计算和数据可视化领域的能力。对 SciPy 的探索引入了优化器、稀疏数据处理、图算法和积分技术等概念，使读者能够应对广泛的科学和工程挑战。无缝过渡后，Matplotlib 作为数据可视化的核心工具被揭示，涵盖折线图、条形图、饼图、直方图、散点图和子图等多种图表。本节中的各种实际示例将提供全面理解，如何通过视觉上引人注目的图表有效传达复杂数据，为高级数据探索奠定基础。

在本书的后半部分，重点转向 pandas，一个用于数据处理和分析的多功能库。读者将掌握 pandas 系列和数据框的创建，以及过滤、排序和聚合等高级技术。探索延伸到 polars 库，强调其现代的数据框处理方法及其性能优势。关于 seaborn 的章节深入探讨统计数据可视化，涵盖热图、箱线图和散点图等基本图表。此外，读者将发现 ChatGPT 与数据科学开放库结合的能力。本节中丰富的已解决示例将使读者获得全面的技能集，使其能够应对多样化的数据挑战并在数据科学探索中创新。

本书分为 16 章。各章描述如下：

# 第 1 章：在 Python 中使用数据科学库的环境设置

本章涵盖设置有效 Python 编程环境的关键方面，强调使用集成开发环境（IDE）的重要性。首先提供在 Windows 平台上安装 Jupyter Notebook 的分步指南，并概述其功能。然后重点转向安装 Visual Studio Code（VSCode）进行 Python 开发，并探索其编码功能。最后，本章介绍基本的 Python 数据科学库，为学习者在其编程之旅中利用这些强大工具奠定基础。

## 第 2 章：探索 Python 中的 NumPy 库用于数据科学

本章涵盖对列表和 NumPy 数组之间比较及其含义的清晰理解。我们将看到通过不同方法创建 ndarray，包括利用列表和元组数据结构。我们还将使用 Python 代码片段演示各种函数，并窥探使用模块创建具有随机值的 ndarray。NumPy 中视图和副本的区别将通过示例解释，这对于内存效率至关重要。我们将学习访问 ndarray 中单个元素或元素子集的不同方法。我们将探索如何使用循环遍历 ndarray 的元素，并探索 NumPy 中可用的各种算术运算符。最后，我们将学习如何使用广播对具有不同形状的 ndarray 执行操作。

## 第 3 章：探索 NumPy 中的数组操作

本章涵盖 NumPy 中各种数组操作函数和变量的概念。我们将理解连接 ndarray 的不同方法，并探索如何将 ndarray 拆分为更小的部分。还将讨论 NumPy 中 ndarray 的排序。将探索 NumPy 中可用的一些搜索函数，以及向 ndarray 插入和删除元素。将探索 NumPy 中用于矩阵乘法的点积函数的使用。最后，通过各种示例充分理解 NumPy 中用于线性代数的 linalg 模块。

## 第 4 章：探索 Python 中的 SciPy 库用于数据科学

本章将涵盖 NumPy 和 SciPy 数组之间的基本区别。目的是探索 SciPy 常量，这些常量代表物理量、数学、科学和其他有用的值。我们还将讨论 SciPy 中的优化器，其中将讨论可用的不同优化算法，并给出一些示例，如求方程的根等。此外，我们将研究 SciPy 中的稀疏数据和稀疏矩阵表示，实现大型、大部分为空的矩阵的高效存储和操作。SciPy 中不同的稀疏矩阵类型将得到充分探索。我们将了解 SciPy 中的图，该模块提供多个函数来有效分析和处理稀疏图。本章涵盖 SciPy 中的积分技术，这些技术对函数的数值积分很有用。最后，我们将讨论 SciPy 中的插值方法，该方法能够估计已知数据点之间的值。

## 第 5 章：使用 Matplotlib 库探索折线图

本章涵盖 Python 的数据可视化工具以及广泛的技术和概念，以增强我们有效表示和分析数据的能力。首先学习折线图，我们将探索通过传递两个 ndarray 创建折线图，添加标题、x 标签和 y 标签等基本元素，并通过线型、颜色、透明度、线宽、标记大小、标记面颜色和图形大小自定义等属性提升我们的技能。我们还将学习如何在单个图中绘制多条线，使用单个 ndarray 创建折线图，合并网格线（主网格和次网格），并有效利用图例、xlim 和 ylim 函数。

## 第 6 章：使用 Matplotlib 绘制各种可视化图表

本章涵盖条形图，将学习更改单个条形的颜色、宽度、底部位置、左对齐和右对齐以及向条形添加标签等各个方面。我们还将深入探讨水平条形图、堆叠条形图（垂直和水平）和分组条形图，为我们提供对条形图变体的全面理解。此外，我们将掌握在 Matplotlib 中创建饼图、直方图、散点图和子图的艺术，为我们提供用于 Python 中数据可视化和分析的多功能工具包。

## 第 7 章：探索 Python 中的 Pandas 系列用于数据科学

本章涵盖与 Python 中 pandas 系列和数据框相关的全面主题，为读者提供有效数据处理和分析所需的技能和知识。我们将从探索 pandas 系列开始，涵盖系列创建、数据访问、切片和过滤等基本方面。我们还将讨论更高级的主题，如使用可调用对象进行选择、利用有用属性、使用“apply”方法应用函数、聚合数据和执行基本算术运算。本章将进一步强调系列转换和迭代，以获得全面的理解。




## 第 8 章：探索 Python 数据科学中的 Pandas DataFrame

本章涵盖 pandas 数据框，读者将深入了解数据框的构建以及仅适用于数据框的专属方法和属性。我们将探讨处理缺失数据、数据框算术运算以及添加新列等关键任务。同时，还将介绍使用`fillna`方法处理缺失值。本章将深入探索数据框内的排序、排名和筛选，以及检查数据包含性、识别缺失值和处理重复项的技术。

## 第 9 章：高级数据框筛选技术

本章涵盖重命名索引标签和列名的各种方法，以及从数据框中高效删除行和列的方式。将介绍强大的`query`方法用于数据筛选，并探索其他高级技术，例如使用`apply`操作数据框数据，以及使用`nlargest`和`nsmallest`查找最大值和最小值。还将讨论 pandas 中的文本数据处理，演示如何使用字符串方法筛选数据框行。数据框数据修改的实际示例将为读者提供真实世界数据操作的实践经验。

## 第 10 章：探索 Python 数据科学中的 Polars 库

本章全面探索 Python 中的 polars 数据操作库。首先，我们将重点介绍 pandas 和 polars 之间的关键差异，阐明 polars 带来的独特优势和特性。然后，我们将探索 polars 数据类型，将其分为数值型、嵌套型、时间型和其他组，以扎实理解数据结构。读者随后将深入 polars 核心，了解其数据结构，包括序列和数据框，并学习如何有效使用它们。接下来，我们将揭示 polars 中上下文的概念，重点介绍基本操作、选择和筛选技术。分组概念将被解密，使读者能够利用 polars 进行数据聚合和汇总。惰性 API 的概念将得到充分阐释，展示其如何提升性能和资源利用率。

## 第 11 章：探索 Polars 中的表达式

本章将涵盖 polars 中表达式的细微之处，包括基本运算符、列选择、函数、类型转换、字符串操作、聚合、处理缺失数据，以及利用折叠、列表和数组。我们还将介绍 numpy 在 polars 中的集成，为这两个强大的库之间架起桥梁。最后，读者将深入理解 polars 和 pandas 何时执行不同操作，从而在 Python 中处理数据时做出明智选择。

## 第 12 章：探索 Python 数据科学中的 Seaborn 库

本章涵盖一些基本统计术语的概念，如定量和定性变量、均值及其在数据分析中的重要性。读者将理解代表数值测量（定量）的变量与代表类别或标签（定性）的变量之间的区别。读者还将熟悉 seaborn 中提供的各种内置数据集，获得用于数据可视化和分析的真实世界数据集的实践接触。此外，读者将理解 seaborn 中绘图样式的原则，学习如何自定义绘图的美学以获得更好的呈现和解释。本章将涵盖 seaborn 中调色板的概念，包括定性、顺序和发散调色板，使读者能够为不同类型的数据和可视化选择合适的配色方案。

## 第 13 章：制作 Seaborn 图表：KDE、线图、小提琴图和分面图

本章涵盖在 seaborn 中创建各种高级图表的技能，例如用于可视化数据矩阵的热力图、用于探索单变量分布的 KDE 图、用于结合箱线图和 KDE 图特点的小提琴图、用于描绘趋势的线图、用于可视化两个变量之间关系的散点图、用于在单个网格中组合不同类型图表的联合图，以及用于基于分类变量创建子图网格的 FacetGrid。

## 第 14 章：将数据科学库与 ChatGPT 提示集成

本章涵盖的主题旨在阐明 ChatGPT 在探索开源数据科学库方面的多样化应用。首先，旨在指导用户为 ChatGPT 制定有效的提示，针对每个库（包括 Numpy、Scipy、Matplotlib、Pandas、Polars 和 Seaborn）量身定制，以提取有价值的见解和编码解决方案。我们将涵盖各种主题，包括利用 ChatGPT 生成富有洞察力的提示和查询以探索数据科学库、寻求使用这些库的 Python 代码协助、协作生成全面的速查表，以及解决新手用户面临的挑战。

## 第 15 章：探索用于机器学习的自动化 EDA 库

本章将向学习者介绍一系列专为数据可视化和分析量身定制的 Python 库，每个库都为丰富的数据探索体验做出独特贡献。从 PyGWalker Visual 库开始，读者将发现如何将其与数据集无缝集成以创建视觉上吸引人的表示。探索继续进行 dataprep 库，提供高效数据准备和分析的见解。随后，学习者将探索 autoviz 和 pandas_visual_analysis 库的功能，每个库都提供独特的功能和可视化方法，以增强对数据集的理解和解释。

## 第 16 章：使用数据科学库的案例研究

本章通过探索两个不同的数据集，涵盖数据科学方法的实际应用。第一个案例研究将注意力转向电气故障分类数据集。该数据集旨在帮助识别和分类电力系统中的各种类型的电气故障。该数据集通常包括在时间上或特定故障事件期间收集的电压、电流和其他相关电气参数等特征。通过分析这些特征，我们将探索无故障和不同的故障条件。将使用 Pandas 和 numpy 等库进行数据操作和预处理。Matplotlib 和 Seaborn 等可视化库有助于理解数据分布和模型性能。第二个案例研究专注于泰坦尼克号数据集，利用一系列数据科学库。学习者将使用流行的 Python 库（如 pandas、numpy 和 seaborn）来预处理和可视化数据，深入了解影响乘客生存的因素以及其他各种因素，重点关注空值。

## 代码包和彩色图片

请按照以下链接下载本书的`代码包`和`彩色图片`：

[`rebrand.ly/bzpl6rq`](https://rebrand.ly/bzpl6rq)

本书的代码包也托管在 GitHub 上：[`github.com/bpbpublications/Ultimate-Data-Science-Programming-in-Python`](https://github.com/bpbpublications/Ultimate-Data-Science-Programming-in-Python)。如果代码有更新，将在现有的 GitHub 仓库中更新。

我们拥有来自丰富书籍和视频目录的代码包，可在[`github.com/bpbpublications`](https://github.com/bpbpublications)获取。请查看！

## 勘误




我们为 BPB Publications 的工作感到无比自豪，并遵循最佳实践以确保内容的准确性，为订阅者提供沉浸式的阅读体验。我们的读者是我们的镜子，我们利用他们的反馈来反思并改进出版过程中可能出现的人为错误。为了让我们保持质量，并帮助我们联系到任何可能因不可预见的错误而遇到困难的读者，请通过以下方式写信给我们：

errata@bpbonline.com

BPB Publications 大家庭非常感谢您的支持、建议和反馈。

**加入我们书籍的 Discord 空间**

加入书籍的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

[`discord.bpbonline.com`](https://discord.bpbonline.com)

![](img/fm1.png)

# 第 1 章 在 Python 中使用数据科学库的环境设置

## 简介

在本章中，我们将探索 Python 中的数据科学库。然而，在学习各种数据科学库之前，为在 Python 中安装和使用这些数据科学库创建环境设置非常重要。为在 Python 中利用 `NumPy`、`SciPy`、`Matplotlib`、`Pandas` 等数据科学库设置环境，可确保高效的数据分析和建模工作流程。这涉及管理依赖项、版本控制和包管理，以保证项目的兼容性和可复现性。通过创建隔离环境，可以缓解不同库版本之间的潜在冲突，从而促进无缝协作和结果的可复现性。那么，让我们深入了解 Python 安装和集成开发环境（IDE）的复杂细节，例如用于编写和执行 Python 代码的 `VSCode` 和 `Jupyter Notebook`。

## 结构

在本章中，我们将讨论以下主题：

*   Python 简介

*   在 Windows 上安装 `Jupyter Notebook`

*   `Jupyter Notebook` 的深入解析

*   使用 `Jupyter Notebook` 的演示程序

*   Python 数据科学库简介

## 目标

本章将讨论为 Python 设置良好编程环境的基本方面，强调 IDE 的重要性。讨论从在 Windows 平台上安装 `Jupyter Notebook` 开始，指导学习者完成设置并深入了解其功能。随后，重点转向安装用于 Python 开发的 Visual Studio Code (`VSCode`)，探索其在代码开发中的用途。本章最后将介绍 Python 中的基础数据科学库，为学习者在其编程之旅中利用这些强大工具奠定基础。

## Python 简介

在我们探讨这个主题之前，设置我们的开发环境至关重要。在本章中，我们将指导您在系统上安装 Python，确保您拥有开始编写和执行 Python 代码所需的一切。Python 是一种开源、高级编程语言，以其简单性、可读性和对各种编程范式的广泛支持而闻名。无论您是刚踏入编程领域的初学者，还是寻求用于 Web 开发、数据分析、机器学习或科学计算的强大工具的经验丰富的开发者，Python 都能提供所需。要开始利用 Python 的力量，第一步是在计算机上安装 Python 解释器。Python 解释器是执行 Python 代码并提供对 Python 生态系统中大量库和工具访问权限的核心组件。在本章中，我们将引导您完成在 Windows 操作系统（包括 Windows、macOS 或 Linux OS）上安装 Python 的过程。

在 Windows 上安装 Python 的步骤如下：

1.  访问 Python 网站：[`www.python.org/downloads/`](https://www.python.org/downloads/) 下载最新版本的 Python。这里，我们下载了最新的 Python 版本 3.12.2。

2.  我们使用 64 位 Windows 操作系统，将点击或执行 Python 安装程序文件。

3.  以下窗口将弹出，用户可以选择 `立即安装` 或 `自定义安装`。这里，我们将选择 `立即安装` 选项。同时，请记住最初有两个未选中的复选框，它们是：

    1.  安装 `py.exe` 时使用管理员权限。

    2.  将 `python.exe` 添加到 `PATH`。

4.  安装 `py.exe` 时使用管理员权限。此选项在安装期间授予 Python 安装程序管理员权限。对于在系统范围目录中安装 Python 或安装需要提升权限的软件包至关重要。启用此选项可确保安装过程顺利进行，不会遇到权限相关问题。此选项也可用于更改 Python 安装文件夹。

5.  将 `python.exe` 添加到 `PATH`。通过选择此选项，Python 安装程序会将包含 `python.exe` 的目录添加到 `PATH` 环境变量中。此包含允许从任何命令提示符或终端窗口轻松访问 Python 命令，而无需指定 Python 可执行文件的完整路径。它简化了 Python 在整个系统中的使用，增强了运行 Python 脚本和命令的便利性。

在 macOS 上安装 Python 的步骤如下：

1.  访问 Python 网站：前往 [`www.python.org/downloads/`](https://www.python.org/downloads/) 下载适用于 macOS 的最新版本 Python。

2.  运行安装程序：打开下载的 `.pkg` 文件，并按照安装向导中的说明操作。

3.  验证安装：打开终端并输入 `python3 --version` 以确认 Python 已正确安装。

在 Linux 上安装 Python 的步骤如下：

1.  使用包管理器：大多数 Linux 发行版都预装了 Python。但是，如果您需要安装或升级 Python，可以使用包管理器。例如，在 Ubuntu 上，您可以使用以下命令：

    ```
    sudo apt update
    sudo apt install python3
    ```

2.  验证安装：打开终端并输入 `python3 --version` 以确认 Python 已正确安装。

本书中我们使用了 Python 版本 3.11.4，这意味着 Python 3.11 的微版本可能包含错误修复和相对于 Python 3.11 系列中早期微版本的轻微增强。但为了向您展示所有安装步骤，我们将向您展示 Python 版本 3.12.2，这是截至 2024 年 2 月 6 日的最新版本。在本章结束时，读者将在其系统上建立一个功能齐全的 Python 环境，准备好开始他们的编程之旅。无论您是学生、专业人士还是爱好者，Python 都提供了一个友好且直观的平台，将您的想法变为现实。

此修订版包含适用于 Windows、macOS 和 Linux 用户的安装说明，确保内容全面且对所有读者都有帮助。

在大多数情况下，建议您保持这些复选框选中状态，以确保顺利的安装体验和在系统上方便地使用 Python。请参考下图以更好地理解：

![](img/Figure_1.1.jpg)

图 1.1：运行 Python 可执行文件时的 Python 安装

请参考以下步骤以更好地理解：




## Python 安装

1.  我们将选择 **立即安装** 作为推荐选项，其默认安装路径为 `C:\Users\[user]\AppData\Local\Programs\Python\Python[version]`（适用于现有用户），该路径将包含 IDLE、pip 和文档，并创建快捷方式和文件关联，如 图 1.1 所述。

2.  安装完成后，将弹出如 图 1.2 所示的图像，用户可以关闭该图像。

    ![](img/Figure_1.2.jpg)

    图 1.2：描绘 Python 版本成功安装的图像

    Python 安装成功后，用户可以使用 IDLE（Python 3.12 64-bit）查看 Python 版本，该工具已安装并可在 Windows 应用中搜索到。运行 IDLE 时将打开 Python 的内置 IDE。另一种方法是，用户可以导航到系统上安装 Python 的目录并双击 `python.exe`。

## 在 Windows 上为 Jupyter Notebook 进行安装设置

现在，我们将查看在 Windows 操作系统上安装 Anaconda 的步骤：

1.  首先，我们将通过访问网站 [`www.anaconda.com/download`](https://www.anaconda.com/download) 下载 Anaconda 安装程序。此处，我们已下载 Anaconda3 2024.02-1。

2.  下载后，我们将运行此安装程序文件，并开始弹出如 图 1.3 所示的图像文件：

    ![](img/Figure_1.3.jpg)

    图 1.3：描绘 Anaconda3 入门步骤 1 的图像

3.  点击 图 1.3 的 **下一步** 按钮后，阅读如 图 1.4 所示的许可协议：

    ![](img/Figure_1.4.jpg)

    图 1.4：描绘 Anaconda3 许可协议步骤 2 的图像

4.  点击 **下一步**（参考 图 1.4）后，系统将提示选择安装类型：**仅我（推荐）** 或 **所有用户**（需要管理员权限），如 图 1.5 所示。**仅我** 选项为当前用户帐户提供安装，**所有用户** 选项为所有需要权限的用户帐户提供安装（参考 图 1.4），系统将提示选择安装类型：**仅我（推荐）** 或 **所有 Windows 管理员**。

    ![](img/Figure_1.5.jpg)

    图 1.5：描绘 Anaconda3 安装类型步骤 3 的图像

5.  然后，点击 **下一步** 按钮（如 图 1.5 所示）将提示我们选择安装 Anaconda 的目标文件夹。将 Anaconda 安装到避免空格或 Unicode 字符的目录路径，如 图 1.6 所示：

    ![](img/Figure_1.6.jpg)

    图 1.6：描绘 Anaconda3 目标文件夹选择步骤 4 的图像

6.  然后，当点击 图 1.6 中的 **下一步** 按钮时，我们将看到高级安装选项，如 图 1.7 所示：

    ![](img/Figure_1.7.jpg)

    图 1.7：描绘 Anaconda3 高级安装选项步骤 5 的图像

    此 图 1.7 提供了三个复选框选项供选择：

    *   **创建开始菜单快捷方式（仅支持的包）**：此选项在开始菜单中为支持的 Anaconda 包创建快捷方式，使访问 Anaconda Navigator、Anaconda Prompt 和其他工具更容易。如果您经常使用这些工具进行数据科学工作，请使用此选项。

    *   **将 Anaconda3 注册为系统 Python 3.11**：启用此选项将 Anaconda Python 设置为系统的默认解释器，这意味着对 Python 的引用将指向 Anaconda 安装。如果您更喜欢使用 Anaconda Python 进行所有与 Python 相关的任务，这将很有帮助。但是，如果您有其他 Python 安装或更喜欢手动管理 Python 环境，您可以选择保持此项未选中。

    *   **完成后清除包缓存**：启用此选项将在安装后清除包缓存，从而释放磁盘空间。此缓存存储安装期间下载的包和文件。虽然清除它可以节省空间，但保持未选中状态会保留缓存文件，这可以减少将来更新或重新安装包的下载时间。

    我们正在选中以下所有三个选项：

7.  点击 图 1.7 中的 **安装** 按钮将启动安装过程，如 图 1.8 所示。用户可以点击 **显示详细信息** 按钮以观察安装在 Anaconda3 上的包。

    ![](img/Figure_1.8.jpg)

    图 1.8：描绘 Anaconda3 包安装步骤 6 的图像

8.  安装完成后，系统将提示如下的图像，用户可以点击 **下一步** 按钮，如 图 1.9 所示：

    ![](img/Figure_1.9.jpg)

    图 1.9：描绘 Anaconda3 包完整安装的图像

9.  然后，点击 图 1.10 的 **下一步** 按钮，该按钮显示 Anaconda 的云笔记本服务：

    ![](img/Figure_1.10.jpg)

    图 1.10：描绘 Anaconda3 云笔记本服务的图像

10.  Anaconda Distribution Tutorial 提供了安装和使用 Anaconda 的全面指南，Anaconda 是一个广泛用于数据科学和机器学习的平台。本教程涵盖了基本方面，包括在各种操作系统上的安装、Python 环境的设置、使用 `conda` 和 `pip` 进行包管理、与 Jupyter Notebook 和 Spyder 等流行 IDE 的集成、用于数据分析和机器学习的实际使用示例，以及用于支持和学习的社区资源。Getting Started with Anaconda 提供了适合初学者的介绍，重点是安装、设置和基本用法，以使用户能够有效地使用 Anaconda 强大的工具和库开始他们的数据科学之旅。最后，选中以下两个复选框，如 图 1.11 所示：

    ![](img/Figure_1.11.jpg)

    图 1.11：Anaconda 发行版教程和入门指南

    您可以根据需要选中/取消选中它。我们正在开始使用 Anaconda 并在最后点击 **完成** 按钮，从而确保 Anaconda3 2024.02-1 (64-bit) 的完整安装。

在 图 1.12 中，可以查看 Anaconda Navigator 上一些预装的工具，用户可以通过点击它在默认浏览器中启动 Jupyter Notebook，如下所示：

![](img/Figure_1.12.jpg)

图 1.12：描绘在 Anaconda Navigator 上启动 Jupyter Notebook 的图像

**注意**：如果任何读者有兴趣在 macOS / Linux 上安装 Anaconda，您可以参考以下两个链接：

[`docs.anaconda.com/anaconda/install/mac-os/`](https://docs.anaconda.com/anaconda/install/mac-os/)

[`docs.anaconda.com/anaconda/install/linux/`](https://docs.anaconda.com/anaconda/install/linux/)

## Jupyter Notebook 的见解

在上一个主题中，我们演示了如何使用 Anaconda Navigator 启动 Jupyter Notebook。现在，我们将使用 Anaconda prompt 通过输入 `jupyter notebook` 来启动，如 图 1.13 所示：

![](img/Fig1_13_(2).jpg)

图 1.13：描绘使用 anaconda prompt 启动 Jupyter Notebook 的图像

使用 Web 应用程序 Jupyter Notebook，我们可以在一个统一的界面下运行代码、嵌入解释性文本和进行可视化。启动 Web 应用程序 Jupyter 后，用户将看到如 图 1.14 所示的提示：

![](img/Figure_1.14.jpg)

图 1.14：描绘 Jupyter Notebook web 应用的图像

在桌面上创建了一个名为 `Demo1` 的新文件夹，如 图 1.15 所示：

![](img/Figure_1.15.jpg)

图 1.15：描绘 Jupyter notebook 中 Desktop/Demo1 文件夹的图像




在图 1.15 中，我们可以看到一个 Jupyter notebook 文件已经具有扩展名`Untitled1.ipynb`。在上面显示的 Web 应用程序中，用户可以创建新的 Notebook、文件、文件夹等。假设需要创建一个新的 Notebook 文件，例如`Untitled.ipynb`。那么，用户将点击 Notebook，并被提示选择内核，如图 1.16 所示：

![](img/Figure_1.16.jpg)

图 1.16：展示在 Desktop/Demo1 文件夹中创建新 Notebook 文件的图像

在 Jupyter Notebook 中，当我们点击 New 来创建一个新 notebook 时，会被提示选择一个内核。在此上下文中，内核指的是执行 notebook 中代码的计算引擎。提示`Python3 (ipykernel)`表明你正在选择由`ipykernel`包管理的 Python 3 内核。

各部分的含义如下：

*   `Python3`：这指定了内核的编程语言。在此例中，它是 Python 3，表示该 notebook 将执行 Python 代码。

*   `(ipykernel)`：这表示 Python 内核的具体实现。`ipykernel`是负责为 Jupyter 提供与 IPython 兼容内核的包。它使 notebook 能够执行 Python 代码并管理与 Python 解释器的交互。

通过在创建新 notebook 时选择`Python3 (ipykernel)`作为内核，我们指定了该 notebook 将使用由`ipykernel`包提供的 Python 3 内核来执行 notebook 中的 Python 代码。我们勾选了选项 Always start the preferred kernel。展开的图像如图 1.17 所示：

![](img/Figure_1.17.jpg)

图 1.17：展示为在 notebook 中执行 Python 代码而选择内核的图像

使用 Jupyter Notebook 的演示程序

观察图 1.18，其中包含我们当前主题演示程序在 Jupyter notebook 中的注释。一个 Jupyter notebook 包含几个不可或缺的组成部分：

*   单元格：Jupyter notebook 的基本单元是单元格，主要有两种类型：

    *   代码单元格：这些包含用 Python、R 或 Julia 编写的可执行代码。代码单元格独立执行，其输出（如文本、绘图或错误）显示在每个单元格下方。在图 1.18 中，我们已经讨论了代码单元格。

    *   Markdown 单元格：这些包含用 Markdown 语法编写的格式化文本，支持创建具有标题、列表、链接和图像等功能的结构化文档。因此，如果我们编写`4 + 4`然后按`Shift + Enter`，实际的视觉输出将是`4 + 4`，如图 1.19 所示。

*   内核：作为计算引擎，内核执行 notebook 单元格中的代码。每个 notebook 都链接到一个特定的内核，该内核决定了编程语言和执行环境。此外，内核管理 notebook 的状态，包括变量值和导入的模块，如图 1.18 所示。

*   工具栏：它提供了对各种 notebook 交互的快速访问，包括保存、添加单元格、运行单元格和修改单元格类型，如图 1.18 所示。用户可以根据需要点击工具栏中的图标。

*   菜单栏：它包含下拉菜单，并提供用于管理 notebook 的附加功能，例如插入单元格、调整类型和配置内核，如图 1.18 所示。用户可以探索菜单栏中的多个选项，例如 File、Edit、View、Insert 等。

*   输出区域：位于代码单元格下方，输出区域展示执行结果，包括打印输出、错误消息和代码生成的图形绘图，如图 1.18 所示。

这些组件协同工作，在 Jupyter notebooks 中建立了一个用于数据分析、可视化和文档记录的交互式和可适应的环境。

除此之外，notebook 还有两种状态或模式，即编辑模式和命令模式：

*   编辑模式：当我们处于编辑模式时，以绿色单元格边框为标志，我们可以直接修改单元格的内容。此模式允许我们在单元格内输入代码或文本，并执行复制、剪切和粘贴等编辑操作。要进入编辑模式，只需点击单元格内部或在单元格被选中时按`Enter`。

*   命令模式：以蓝色单元格边框为标志，它允许用户在不直接编辑单元格内容的情况下对单元格执行操作。在此模式下，用户可以使用键盘快捷键执行移动、删除和创建单元格等任务。要进入命令模式，按`Esc`或在编辑单元格内容后点击单元格外部。

请参考下图以更好地理解：

![](img/Figure_1.18.jpg)

图 1.18：展示 Jupyter notebook 上演示程序的图像

这里，我们展示了一个使用 Jupyter notebook 的简单演示程序。在代码单元格中，我们只是初始化两个变量的值，将这两个变量相乘，并将结果存储在`mynum3`中。

```
mynum1 = 2
mynum2 = 3
mynum3 = mynum1 * mynum2
```

在另一个代码单元格中，我们只编写`mynum3`，并在输出区域得到输出`6`。另外，请注意有两个提示符`In[]`和`Out[]`，分别表示代码单元格的输入和输出。

*   `In[]`：此提示符表示一个输入单元格，用户可以在其中编写和执行代码。方括号内的数字表示代码单元格在 notebook 中执行的顺序。例如，`In[2]`表示这是 notebook 中执行的第二个代码单元格。

*   `Out[]`：此提示符表示一个输出单元格，显示来自相应输入单元格（`In[]`）的代码执行结果。方括号内的数字对应于生成输出的输入单元格的编号（`In[]`）。例如，图 1.18 中的`Out[2]`表示这是对应于输入单元格`In[2]`的输出，其值为`6`。

    这些提示符有助于跟踪 Jupyter Notebook 中代码单元格的执行顺序以及相关的输入和输出。它们清晰地指示了代码的执行流程以及在每个步骤生成的结果。

在 Jupyter Notebook 中，`Shift + Enter`和`Ctrl + Enter`都是用于执行代码单元格的键盘快捷键，但它们的操作方式不同：

*   `Shift + Enter`：此快捷键执行当前单元格并将焦点移动到下一个单元格。如果没有后续单元格，则在下方创建一个新单元格。当你想执行一个单元格并继续处理 notebook 中的下一个任务或单元格时，通常使用此快捷键。

*   `Ctrl + Enter`：按`Ctrl + Enter`执行当前单元格，但执行后焦点保持在同一单元格内。当你想执行一个单元格而不前进到下一个单元格时，这很有用，允许你专注于当前单元格进行进一步的编辑或分析。

    本质上，`Shift + Enter`执行并前进到下一个单元格，而`Ctrl + Enter`执行但不移动到下一个单元格，使你能够根据在 Jupyter Notebook 中的工作流程控制执行流程。

我们还看到了在`In[3]`中使用`pwd`，它表示 Jupyter notebook 中的当前工作目录。因此，文件`Untitled.ipynb`保存在以下文件夹中：

```
'C:\\Users\\SAURABH\\Desktop\\Demo_Jupyter'
```

现在，我们将解释当 Jupyter notebook 中单元格的选择模式更改时，Markdown、Raw NBConvert 和 Heading 的示例：

![](img/Figure_1.19.jpg)

图 1.19：展示 Jupyter notebook 上 Markdown 单元格用法的图像



# Jupyter Notebook 单元格类型与 VSCode 安装配置

## Raw NBConvert 单元格

在 Jupyter Notebook 中，Raw NBConvert 单元格允许您插入未处理的内容，例如 HTML、LaTeX 或 Markdown，这些内容在转换过程中保持不变。例如，包含一个带有自定义 CSS 样式的 Raw NBConvert 单元格，可确保在将笔记本导出为 HTML 或其他格式时，特定格式保持不变，从而在不改变笔记本内内容的情况下增强文档呈现效果，如下所示：

![](img/Figure_1.20.jpg)

图 1.20：展示 Jupyter Notebook 中 Raw NBConvert 单元格用法的图片

## 标题单元格

Jupyter Notebook 中的标题单元格支持创建结构化的章节标题，以有效组织内容。使用 Markdown 语法，通过 `#` 符号，用户可以指定不同的标题级别，有助于内容层次结构和导航。例如，使用 `# Introduction` 作为顶级章节，使用 `## Background` 作为子主题，可以提高可读性和理解性，特别是在浏览大型笔记本或生成目录等导航辅助工具时，如下所示：

![](img/Figure_1.21.jpg)

图 1.21：展示 Jupyter Notebook 中标题单元格用法的图片

## 在 Windows 上安装 VSCode 的步骤

以下是在 Windows 上安装 VSCode 的步骤：

1.  首先访问网站 [`code.visualstudio.com/download`](https://code.visualstudio.com/download)，并使用您选择的任何浏览器下载 Windows 的安装程序文件。还有其他选项可以下载适用于 Ubuntu 或 macOS 的版本。此处，我们将说明在 Windows 上的安装设置过程。

2.  运行安装程序文件，您将被提示接受协议选项，即 VSCode 的条款和条件。我们需要接受单选按钮选项 `I accept the agreement`，如 图 1.22 所示：

    ![](img/Figure_1.22.jpg)

    图 1.22：展示 Microsoft VS Code 安装过程中条款和条件页面的图片

3.  选择我们希望运行 Visual Studio Code 的目录。系统将提示我们浏览位置。之后，单击 `Next` 按钮继续。此处，默认选择的路径是 `C:\Users\6146c\AppData\Local\Programs\Microsoft VS Code`，如 图 1.23 所示：

    ![](img/Figure_1.23.jpg)

    图 1.23：展示 Microsoft VS Code 安装过程中目标文件夹选择的图片

4.  然后，我们将被提示选择其他任务，如 图 1.24 所示。只需勾选图中显示的选项，然后单击 `Next` 按钮。

    ![](img/Figure_1.24.jpg)

    图 1.24：展示 Microsoft VS Code 安装过程中其他任务选择的图片

5.  我们将被提示开始安装设置，如 图 1.25 所示。单击 `Install` 按钮选项，安装过程将开始：

    ![](img/Figure_1.25.jpg)

    图 1.25：展示 Microsoft VS Code 安装过程中安装提示的图片

6.  安装已开始，需要一些时间才能完成。在安装过程中，我们可能会遇到如 图 1.26 所示的图像：

    ![](img/Figure_1.26.jpg)

    图 1.26：展示 Microsoft VS Code 安装过程中安装操作的图片

7.  当 VS Code 安装完成时，勾选 `Launch Visual Studio Code`，然后单击 `Finish`，如 图 1.27 所示：

    ![](img/Figure_1.27.jpg)

    图 1.27：展示 Microsoft VS Code 安装完成的图片

8.  在 Visual Studio Code 窗口中，我们有选项创建新文件并选择首选的编程语言来开始我们的编码之旅！然后键入 `Ctrl + Shift + X`，然后在 `EXTENSIONS` 下键入 `Python`，如 图 1.28 所示。单击 `Install`。我们正在为 Visual Studio Code 安装 Python 扩展：

    ![](img/Fig1_28_(3).jpg)

    图 1.28：展示为 VS Code 安装 Python 扩展的图片

**注意：** 如果任何读者有兴趣在 macOS/Linux 上安装 VSCode，可以参考以下两个链接：

[`code.visualstudio.com/docs/setup/mac`](https://code.visualstudio.com/docs/setup/mac)

[`code.visualstudio.com/docs/setup/linux`](https://code.visualstudio.com/docs/setup/linux)

## 使用 VSCode 的演示程序

现在，我们将看到一个简单的演示程序来打印 `HelloWorld`，这是我们在开始学习任何编程语言之前首先学到的。单击左上角 VS Code 图标下方的 `EXPLORER` 图标。为了向大家解释基本的演示程序，我已在我的 PC 桌面上安装了 VS Code，并通过单击 `New Folder` 图标选项在 `Downloads` 下创建了一个 `Demo` 文件夹，因此我当前的工作目录是 `C:\Users\6146c\Downloads\Demo1`。现在，按 `Ctrl + ``，我们将看到以下选项卡：

*   **Problems:** 这指的是我们可以查看和管理代码或扩展报告的诊断消息、警告和错误的面板。它帮助我们识别和解决代码库中的问题。

*   **Output:** `Output` 面板显示任务、扩展和调试会话的输出。它提供了在 Visual Studio Code 中运行的各种进程的有价值信息和反馈。

*   **Debug Console:** `Debug Console` 是我们可以在调试会话中交互式调试代码的地方。它允许我们在调试会话的上下文中查看和评估表达式、检查变量以及执行命令。

*   **Terminal:** Visual Studio Code 包含一个集成终端，允许我们运行命令行任务并直接在编辑器内与操作系统交互。它支持各种 shell，并且可以自定义以满足我们的偏好。

*   **Ports:** `Ports` 指的是用于 Visual Studio Code 和外部进程（如调试器或语言服务器）之间通信的网络端口。在使用需要网络连接的某些功能或扩展时，可能需要配置和管理端口。

现在，通过单击 `EXPLORER` 部分下的 `New File` 图标，创建了一个新的 Python 文件 `helloworld.py`。我们使用 `.py` 扩展名保存 Python 文件。它是一个包含 Python 代码的文本文件，在这个特定文件中，我们只编写 `print` 语句，如 图 1.29 所示：

```python
print("HelloWorld")
```

![](img/Fig1_29_(3).png)

图 1.29：展示 VSCode 中 `helloworld.py` 文件的图片

现在，目前只需编写 `pwd` 命令，我们就可以知道目录，如 图 1.30 所示：

![](img/Fig1_30_(2).jpg)

图 1.30：展示 VSCode 中当前工作目录的图片

通过键入 `ls` 命令，将显示当前目录的内容，包括文件和目录，如 图 1.31 所示：

![](img/Fig1_31_(2).jpg)

图 1.31：展示 VSCode 中 `ls` 命令的图片

因此，现在只需在 `Terminal` 选项卡下编写命令 `python .\helloworld.py`，我们可能会得到如 图 1.32 所示的错误，因为 VS Code 无法定位 Python 解释器。

![](img/Fig1_32_(2).jpg)

图 1.32：展示运行 Python 命令及文件名时出现错误的图片

因此，只需关闭 VSCode，重新启动它，然后在 `Terminal` 选项卡下运行命令 `python .\helloworld.py`。这次我们可能不会得到错误，并且输出 `HelloWorld` 将显示给用户，如下所示：

![](img/Fig1_33_(2).jpg)

图 1.33：展示向用户显示 HelloWorld 输出的图片

**注意：** 在终端或命令提示符中执行此命令会触发 Python 解释器运行 `helloworld.py` 脚本中的代码，从而生成脚本中定义的任何输出或行为。

Python 数据科学库简介



Python 数据科学库的入门概述涵盖了数据分析、处理和可视化所需的核心工具。基础库如`NumPy`、`Pandas`、`Matplotlib`和`Scipy`分别服务于数据科学工作流的不同环节。`NumPy`擅长数组操作和数学函数，而`Pandas`提供灵活的数据结构，便于进行多样化的数据处理与分析。`Matplotlib`助力创建高质量的可视化图表，`Scipy`则通过科学计算工具和算法扩展了功能。对于有志于数据科学的学习者而言，精通这些库至关重要，因为它们构成了 Python 数据探索与分析能力的基础。此外，`Polars`和`Seaborn`也成为数据科学工具箱中宝贵的补充。`Polars`是一个快速高效的 DataFrame 库，类似于`Pandas`，在处理大规模数据处理任务时性能更优。而`Seaborn`基于`Matplotlib`构建，提供了高级接口，用于创建引人入胜的统计图形，使用户能够快速生成各种图表，包括散点图、直方图和热力图，从而有效获取洞见并传达发现。整合这些库提升了 Python 在数据处理、分析和可视化方面的能力，促进了更高效、更具洞察力的数据驱动决策过程。因此，在本书中，我们将通过示例和各种概念，按章节介绍这些数据科学库，以便所有数据科学学习者都能以结构化的方式掌握这些概念。

注意：如果你在 Jupyter 笔记本中聚焦时按下`h`键，将弹出如图 1.34 所示的图像，该图像将访问键盘快捷键帮助菜单。当你在命令模式下（蓝色单元格边框）按下`h`时，Jupyter 笔记本中将显示一个包含可用键盘快捷键列表的弹出对话框。

![](img/Figure_1.34.jpg)

图 1.34：展示 Jupyter 笔记本中快捷键的图像

## 结论

总之，本章全面探讨了为 Python 设置最佳编程环境，特别强调了集成开发环境（IDE）的重要性。从 Windows 平台上 Jupyter Notebook 的安装过程开始，学习者被引导完成设置并了解了其功能。随后，重点转向了用于 Python 开发的 VSCode 的安装，概述了其在代码开发中的使用。最后，本章介绍了 Python 的基础数据科学库，为学习者在编程实践中利用这些强大工具奠定了坚实的基础。掌握了这些基本技能和资源，学习者就能充满信心和熟练地开启他们的 Python 编程之旅。

## 要点回顾

*   Python 是一种通用且对初学者友好的编程语言，广泛应用于 Web 开发、数据科学和人工智能等多个领域。

*   使用 Anaconda 发行版安装 Python 和 Jupyter Notebook，以简化设置和管理。

*   Jupyter Notebook 提供了一个交互式环境用于数据分析，将代码执行、文本文档和可视化集成在单一界面中。

*   在 Jupyter Notebook 中创建和执行 Python 脚本，以演示编程概念并尝试数据分析技术。

*   安装 VSCode 和 Python 扩展，在 Windows 上设置高效的 Python 开发环境。

*   了解`NumPy`、`Pandas`、`Matplotlib`和`SciPy`等基本数据科学库，这些是 Python 中数据分析和可视化的基础工具。

## 问题

1.  Python 的哪些关键特性使其成为流行的编程语言？

2.  在简洁性和可读性方面，Python 与其他编程语言相比如何？

3.  为什么推荐使用 Anaconda 发行版在 Windows 上设置 Python 和 Jupyter Notebook？

4.  Jupyter Notebook 在数据分析和编程工作流中的目的是什么？

5.  Jupyter Notebook 如何通过代码执行、文本格式化和可视化来促进交互式计算？

6.  有哪些键盘快捷键和功能可以提高 Jupyter Notebook 内的生产力？

7.  如何配置 VSCode 用于 Python 开发，包括设置和扩展？

8.  在 VSCode 中创建一个新的 Python 文件并编写一个简单的 Python 脚本。

9.  `NumPy`、`Pandas`、`Matplotlib`和`SciPy`等库如何为 Python 中的数据分析和可视化做出贡献？

# 第 2 章 探索 Python 中的 Numpy 库用于数据科学

## 引言

我们延续着用 Python 语言解释多个概念的传统。在本章中，我们将探讨数据科学领域当前的热门话题，这与 Python 中的开源数据科学库相关。

数据科学和机器学习的主要基础库是`numpy`，即数值 Python 库的简称。虽然标准 Python 可以处理基本的数学运算，但`numpy`填补了复杂数学运算的空白，例如数组创建、操作、微分、统计和积分计算。这些功能完全不被标准 Python 支持。`Numpy`引入了 n 维数组（`ndarray`）作为其基本数据结构。它同时用 Python 和 C 语言编写，提供了高性能，使其成为需要高效数据结构（类似于 Python 列表）的机器学习算法的最佳选择。数据在`numpy`中以数组格式存储，该库提供了一个称为`ndarrays`的数组数据结构。我们可以使用`pip`安装`numpy`，即`pip install numpy`。

## 结构

在本章中，我们将讨论以下主题：

*   列表和`numpy`数组的共同点

*   列表与`numpy`数组的区别

*   创建`numpy`数组的过程

*   使用随机模块创建`ndarray`

*   探索`numpy`中视图（View）与副本（Copy）的区别

*   `ndarray`的元素访问

*   迭代`ndarray`的元素

*   `numpy`中的算术运算符

*   `numpy`中的广播（Broadcasting）概念

## 目标

读者将清晰理解列表和`numpy`数组之间的比较及其含义。我们将深入探讨通过不同方法创建`ndarray`，包括利用列表和元组数据结构。我们还将通过 Python 代码片段演示各种函数，并窥探使用模块创建具有随机值的`ndarray`。将使用示例解释`numpy`中视图与副本的区别，这对于内存效率至关重要。我们将学习访问`ndarray`中单个元素或元素子集的不同方法。我们将看到如何使用循环迭代`ndarray`的元素，并探索`numpy`中可用的各种算术运算符。最后，我们将学习如何使用广播对具有不同形状的`ndarray`执行操作。

注意：我们将使用`mynp`作为`numpy`库的别名。在本章及后续章节中，我们将编写该库相关方法的语法。在代码中，`print (help(aliasname.method_name))`将在注释下提及。请读者查看参数详情及其语法，以避免本书中的重复，从而减少页数并清晰地解释概念，而不提供任何冗余信息。期望读者查看所用语法的参数。

## 列表和 numpy 数组的共同点




# 列表和 NumPy 数组有几个相似之处，以下列举了一些：

*   列表和 NumPy 数组都可以存储数据。

*   它们保留元素的顺序，允许进行索引和切片操作。

*   列表和 NumPy 数组是可变的，这意味着它们的内容可以更改。

## 区分列表和 NumPy 数组的对比

以下是列表和 NumPy 数组之间的区别：

*   NumPy 需要显式安装，而列表是 Python 的内置功能。

*   NumPy 数组包含同质元素，而列表可以包含异质元素。

*   NumPy 数组支持向量操作，而列表不支持。

请参考以下代码片段。让我们探索以下程序名中提到的代码：`Chap2_Example2.1.py`：

```python
myl1 = [101,201,301,401]

myl1+3 # vector operations cannot be performed on list
```

输出：

```
TypeError: can only concatenate list (not "int") to list
```

注意：前面的代码包含在（程序名：`Chap2_Example2.1.py`）中。

观察程序名 `Chap2_Example2.2.py` 中的以下代码：

```python
import numpy as mynp

mynp1_arr = mynp.array([101,201,301,401,501])

print(mynp1_arr+21) # vector operations will be performed on ndarray
```

输出：

```
[122 222 322 422 522]
```

注意：前面的代码包含在（程序名：`Chap2_Example2.2.py`）中。

NumPy 数组（`ndarray`）比列表消耗更少的内存，如下方代码程序名 `Chap2_Example2.3.py` 所示：

```python
import numpy as mynp

import sys

myl1 = [loop for loop in range(11,31)]

myndarray = mynp.array(myl1)

print('The List size is --> ',sys.getsizeof(myl1))

print('The ndarray size is a --> ',sys.getsizeof(myndarray))
```

输出：

```
The List size is --> 248

The ndarray size is a --> 192
```

注意：前面的代码包含在（程序名：`Chap2_Example2.3.py`）中。

数组在速度方面优于列表，如下方代码程序名 `Chap2_Example2.4.py` 所示：

```python
import numpy as mynp

from datetime import datetime

myarr_1 = mynp.array([14,15,16])

myarr_2 = mynp.array([11,12,13])

#conventional Python code

def my_dot_product(myarr_1,myarr_2):

my_result = 0

for _x,_y in zip(myarr_1,myarr_2):

my_result += _x*_y

return my_result

mybefore_time = datetime.now()

for myloop in range(2000000):

my_dot_product(myarr_1,myarr_2)

myafter_time = datetime.now()

print('Time take to execute using conventional Python approach:',myafter_time-mybefore_time)

#code using numpy library

mybefore2_time = datetime.now()

for my_loop in range(2000000):

mynp.dot(myarr_1,myarr_2) # using numpy

myafter2_time = datetime.now()

print('Time take to execute using Numpy Library:',myafter2_time-mybefore2_time)
```

输出：

```
Time take to execute using conventional Python approach: 0:00:02.861940

Time take to execute using Numpy Library: 0:00:02.358692
```

注意：前面的代码包含在（程序名：`Chap2_Example2.4.py`）中。

## 创建 NumPy 数组的过程

在本节中，我们将探讨 ndarray 的创建。创建 NumPy 数组的过程涉及根据所需的数组结构和内容选择合适的方法，利用 NumPy 库提供的灵活性和效率。通过利用 NumPy 库提供的灵活性和效率，用户可以定制其数组以有效满足数据操作和分析任务的要求。

### 使用列表创建一维数组

可以使用列表创建一维数组，如下方代码程序名 `Chap2_Example2.5.py` 所示：

```python
# creating a 1-D array using a list

import numpy as mynp

my_l1 = [113,213,313,413,567]

print(f'my_l1 type is: {type(my_l1)}')

mynd_arr = mynp.array(my_l1)

print('mynd_arr type is: --> '+ str(type(mynd_arr)))

print('mynd_arr -->'+ str(mynd_arr))

print('The Array dimensions is: '+ str(mynd_arr.ndim))

print('The data type of array elements is : '+ str(mynd_arr.dtype))

print('The array size is : '+ str(mynd_arr.size))

print('The array shape is : '+ str(mynd_arr.shape))
```

输出：

```
my_l1 type is: <class 'list'>

mynd_arr type is: --> <class 'numpy.ndarray'>

mynd_arr -->[113 213 313 413 567]

The Array dimensions is: 1

The data type of array elements is : int32

The array size is: 5

The array shape is : (5,)
```

注意：前面的代码包含在（程序名：`Chap2_Example2.5.py`）中。

### 使用元组创建一维数组

可以使用元组创建一维数组，如下方代码程序名 `Chap2_Example2.6.py` 所示：

```python
# Creating a 1-D array using tuple

import numpy as mynp

mytuple = ('Ric','Pic','Tic','Mic')

print('mytuple type is: ' + str(type(mytuple)))

mynd_arr = mynp.array(mytuple)

print('mynd_arr type is: --> ' + str(type(mynd_arr)))

print('mynd_arr --> ' + str(mynd_arr))
```

输出：

```
mytuple type is: <class 'tuple'>

mynd_arr type is: --> <class 'numpy.ndarray'>

mynd_arr --> ['Ric' 'Pic' 'Tic' 'Mic']
```

注意：前面的代码包含在（程序名：`Chap2_Example2.6.py`）中。

### 使用嵌套列表创建二维数组

可以使用嵌套列表创建二维数组，如下方代码程序名 `Chap2_Example2.7.py` 所示：

```python
# creating a 2-D array using nested list

import numpy as mynp

my_nestedl1 = [[105,205,305],[405,505,605],[705,805,905],[1005,1105,1205]]

mynd_arr = mynp.array(my_nestedl1)

print('mynd_arr type is: --> ' + str(type(mynd_arr)))

print('mynd_arr -->' + str(mynd_arr))

print('The array dimensions is:'+ str(mynd_arr.ndim))

print('The data type of array elements is : '+ str(mynd_arr.dtype))

print('The array size is :'+ str(mynd_arr.size))

print('The array shape is : ' + str(mynd_arr.shape))
```

输出：

```
mynd_arr type is: --> <class 'numpy.ndarray'>

mynd_arr -->[[ 105 205 305]

[ 405 505 605]

[ 705 805 905]

[1005 1105 1205]]

The array dimensions is:2

The data type of array elements is : int32

The array size is :12

The array shape is : (4, 3)
```

注意：前面的代码包含在（程序名：`Chap2_Example2.7.py`）中。

必须记住，ndarray 包含同质元素（相同的数据类型）。如果创建时提供的列表包含异质元素（不同的数据类型），则将执行 ndarray 向上转型，如下方代码程序名 `Chap2_Example2.8.py` 所示：

```python
# list containing elements of different data type

import numpy as mynp

my_list = [201,301,420.5]

mynd_arr = mynp.array(my_list) # upcasting to float data type

print('mynd_arr -->'+str(mynd_arr))

print('Elements data type is --> ' + str(mynd_arr.dtype))
```

输出：

```
mynd_arr -->[201.  301.  420.5]

Elements data type is --> float64
```

注意：前面的代码包含在（程序名：`Chap2_Example2.8.py`）中。

### 使用特定 dtype 创建数组

使用特定的 dtype 创建数组，如下方代码程序名 `Chap2_Example2.9.py` 所示：

```python
import numpy as mynp

# int type

mynd_arr = mynp.array([101,201,410.8,0],dtype=int)

print(mynd_arr)

# float type

mynd_arr = mynp.array([101,201,410.8,0],dtype=float)

print(mynd_arr)

# bool type : True for non-empty string and number, False for empty string and 0

mynd_arr = mynp.array([101,201,410.8, 0, '','BoolType','False'],dtype=bool)

print(mynd_arr)

# complex type

mynd_arr = mynp.array([101,201,410.8,0],dtype=complex)

print(mynd_arr)

# str type

mynd_arr = mynp.array([101,201,410.8,0],dtype=str)

print(mynd_arr)
```

输出：

```
[101 201 410 0]

[101.  201.  410.8 0\. ]

[ True False False True True]

[101\. +0.j 201\. +0.j 410.8+0.j 0. +0.j]

['101' '201' '410.8' '0']
```

注意：前面的代码包含在（程序名：`Chap2_Example2.9.py`）中。

### 创建对象类型的数组





# 数据类型与对象类型

`int`、`float`、`bool`、`complex` 和 `str` 等数据类型的父类别是 `object` 类型。在此上下文中，尽管元素看起来可能多样，但它们的底层数据类型仍然是 `object`，如代码程序名 `Chap2_Example2.10.py` 所示：

```python
import numpy as mynp

mynd_arr = mynp.array([410,'Yathartha',410.5,True,3+7j,False], dtype=object)

print(mynd_arr)

print('The elements data type of mynd_Arr is:' + str(mynd_arr.dtype))
```

输出：

```
[410 'Yathartha' 410.5 True (3+7j) False]

The elements data type of mynd_Arr is:object
```

注意：前面的代码在（程序名：`Chap2_Example2.10.py`）中有所涵盖。

## 使用 `arange()` 函数创建一维数组

可以使用 `arange()` 函数生成一维数组，如代码程序名 `Chap2_Example2.11.py` 所示：

```python
import numpy as mynp

mynd_arr = mynp.arange(7)

print('mynd_arr is:' + str(mynd_arr))

print('The array dimensions is: ' + str(mynd_arr.ndim))

print('The data type of elements of array is : ' + str(mynd_arr.dtype))

print('The array size is : ' + str(mynd_arr.size))

print('The array shape is : ' + str(mynd_arr.shape))

print('-'*50)

mynd_arr1 = mynp.arange(1,7)

print('mynd_arr1 is:' + str(mynd_arr1))

print('The array dimensions is: ' + str(mynd_arr1.ndim))

print('The data type of elements of array is : ' + str(mynd_arr1.dtype))

print('The array size is : ' + str(mynd_arr1.size))

print('The array shape is : ' + str(mynd_arr1.shape))

print('-'*50)

mynd_arr2 = mynp.arange(1,7,2)

print('mynd_arr is:' + str(mynd_arr2))

print('The array dimensions is: ' + str(mynd_arr2.ndim))

print('The data type of elements of array is : ' + str(mynd_arr2.dtype))

print('The array size is : ' + str(mynd_arr2.size))

print('The array shape is : ' + str(mynd_arr2.shape))

print('-'*50)

mynd_arr3 = mynp.arange(1,7,3,dtype=float)

print('mynd_arr is:' + str(mynd_arr3))

print('The array dimensions is: ' + str(mynd_arr3.ndim))

print('The data type of elements of array is : ' + str(mynd_arr3.dtype))

print('The array size is : ' + str(mynd_arr3.size))

print('The array shape is : ' + str(mynd_arr3.shape))
```

输出：

```
mynd_arr is:[0 1 2 3 4 5 6]

The array dimensions is: 1

The data type of elements of array is : int32

The array size is : 7

The array shape is : (7,)

--------------------------------------------------

mynd_arr1 is:[1 2 3 4 5 6]

The array dimensions is: 1

The data type of elements of array is : int32

The array size is : 6

The array shape is : (6,)

--------------------------------------------------

mynd_arr is:[1 3 5]

The array dimensions is: 1

The data type of elements of array is : int32

The array size is : 3

The array shape is : (3,)

--------------------------------------------------

mynd_arr is:[1\. 4.]

The array dimensions is: 1

The data type of elements of array is : float64

The array size is : 2

The array shape is : (2,)
```

注意：前面的代码在（程序名：`Chap2_Example2.11.py`）中有所涵盖。

## 使用 `linspace()` 函数创建数组

使用 `linspace()` 函数将返回指定区间内的线性间隔值。语法如下所示：

```
linspace(start,
stop,
num = 50,
endpoint = True,
retstep = False,
dtype = None)
```

`linspace()` 的一些参数解释如下：

*   `start`：可选参数，默认值为零，表示区间范围的起点。
*   `stop`：表示区间范围的终点。
*   `num`：可选参数，表示要生成的样本数量。
*   `endpoint`：如果设置为 `false`，则 `stop` 值不包含在区间内，计算为 `(stop-start) / num`。当为 `true` 时，间距计算为 `(stop-start) / (num – 1)`。
*   `retstep`：返回点之间的间距，由 `retstep` 表示。当设置为 `true` 时，将返回该值，其默认值为 `false`。
*   `dtype`：指定输出数组的类型。

以下代码旨在帮助您理解 `linspace()` 函数，如代码程序名 `Chap2_Example2.12.py` 所示：

```python
import numpy as mynp

# evenly spaced values of no. of samples as 50 between 0 and 2 which includes both 0 and 2

print(mynp.linspace(0,2))

print('-'*50)

# 3 evenly spaced values between 0 and 2 and also including both 0 and 2

print(mynp.linspace(0,2,3))

print('-'*50)

# 3 evenly spaced values between 0 and 2 and also including 0 but excluding 2

print(mynp.linspace(0,2,3, endpoint=False))

print('-'*50)

# 3 evenly spaced values between 0 and 2 and also including 0 but excluding 2 and also returning spacing

print(mynp.linspace(0,2,3, endpoint=False, retstep=True))

print('-'*50)

# 5 values between 2 to 50 including both 2 and 50 with equally spacing int type values with spacing as 12.0

print(mynp.linspace(2,50,5, dtype=int, retstep=True))
```

输出：

```
[0.  0.04081633 0.08163265 0.12244898 0.16326531 0.20408163

0.24489796 0.28571429 0.32653061 0.36734694 0.40816327 0.44897959

0.48979592 0.53061224 0.57142857 0.6122449 0.65306122 0.69387755

0.73469388 0.7755102 0.81632653 0.85714286 0.89795918 0.93877551

0.97959184 1.02040816 1.06122449 1.10204082 1.14285714 1.18367347

1.2244898 1.26530612 1.30612245 1.34693878 1.3877551 1.42857143

1.46938776 1.51020408 1.55102041 1.59183673 1.63265306 1.67346939

1.71428571 1.75510204 1.79591837 1.83673469 1.87755102 1.91836735

1.95918367 2.  ]

[0\. 1\. 2.]

[0.  0.66666667 1.33333333]

(array([0.  , 0.66666667, 1.33333333]), 0.6666666666666666)

(array([ 2, 14, 26, 38, 50]), 12.0)
```

注意：前面的代码在（程序名：`Chap2_Example2.12.py`）中有所涵盖。

我们可以得出结论，`arange()` 函数根据步长值考虑指定范围内的元素。相比之下，`linspace()` 函数在给定范围内包含指定数量的值。考虑以下区别：

*   0-D 数组：由单个值表示，通常称为标量。
*   1-D 数组：0-D 数组的集合，通常称为向量。
*   2-D 数组：由 1-D 数组组成，通常称为矩阵。
*   3-D 数组：由 2-D 数组的集合组成。
*   `(20,)`：表示包含 20 个元素的 1-D 数组。
*   `(10,2)`：表示具有十行两列的 2-D 数组。
*   `(1,2,3)`：表示由以下部分组成的 3-D 数组：
    *   一组 2-D 数组。
    *   每个 2-D 数组包含两行。
    *   每个 2-D 数组包含三列。
    *   大小计算：`1 * 2 * 3 = 6`

## 在 numpy 中使用 `zeros()` 函数

`numpy` 中的 `zeros()` 函数生成用零填充的数组，所需的数组形状作为输入参数指定。请考虑以下代码以更好地理解，如程序名 `Chap2_Example2.13.py` 所示：

```python
import numpy as mynp

# Creating 1-D array with zeros

print(mynp.zeros(4))

print('-'*50)

# Creating 2-D array with zeros

print(mynp.zeros((4,4)))

print('-'*50)

# Creating 3-D array with zeros

print(mynp.zeros((2,3,2)))

print('-'*50)

# Creating 4-D array with zeros

print(mynp.zeros((3,1,2,3)))
```

输出：

```
[0\. 0\. 0\. 0.]

--------------------------------------------------

[[0\. 0\. 0\. 0.]

[0\. 0\. 0\. 0.]

[0\. 0\. 0\. 0.]

[0\. 0\. 0\. 0.]]

--------------------------------------------------

[[[0\. 0.]

[0\. 0.]

[0\. 0.]]

[[0\. 0.]

[0\. 0.]

[0\. 0.]]]

--------------------------------------------------

[[[[0\. 0\. 0.]

[0\. 0\. 0.]]]

[[[0\. 0\. 0.]

[0\. 0\. 0.]]]

[[[0\. 0\. 0.]

[0\. 0\. 0.]]]]
```

注意：前面的代码在（程序名：`Chap2_Example2.13.py`）中有所涵盖。

## 在 numpy 中使用 `ones()` 函数

`ones()` 函数的行为类似于 `zeros()` 函数。它返回一个具有指定形状和数据类型的新数组，其中所有元素都设置为 1，如代码程序名 `Chap2_Example2.14.py` 所示：




# NumPy 数组创建函数

## 使用 `ones()` 函数

```python
import numpy as mynp

# 使用 ones 创建一维数组
print(mynp.ones(4))
print('-'*50)

# 使用 ones 创建二维数组
print(mynp.ones((4,2), dtype = int))
print('-'*50)

# 使用 ones 创建三维数组
print(mynp.ones((3,2,4), dtype = int))
```

输出：

```
[1. 1. 1. 1.]

--------------------------------------------------

[[1 1]
 [1 1]
 [1 1]
 [1 1]]

--------------------------------------------------

[[[1 1 1 1]
  [1 1 1 1]]

 [[1 1 1 1]
  [1 1 1 1]]

 [[1 1 1 1]
  [1 1 1 1]]]
```

> 注意：以上代码在程序文件 `Chap2_Example2.14.py` 中。

## 使用 `full()` 函数

`numpy` 的 `full()` 函数创建一个具有指定形状和数据类型的新数组，并用特定的填充值填充。请运行以下命令以更好地理解，代码示例见 `Chap2_Example2.15.py`：

```python
import numpy as mynp
print(help(mynp.full))
```

要查看参数及其功能，请输入以下命令：

```
full(shape, fill_value, dtype=None, order='C', *, like=None)
```

观察以下代码：

```python
import numpy as mynp

# 创建一维数组
print(mynp.full(shape=4,fill_value=2))
print('-'*50)

# 创建二维数组
print(mynp.full((3,2),fill_value=2))
print('-'*50)

# 创建三维数组
print(mynp.full((3,2,3),2)) # 此处的 fill_value 为 2
```

输出：

```
[2 2 2 2]

--------------------------------------------------

[[2 2]
 [2 2]
 [2 2]]

--------------------------------------------------

[[[2 2 2]
  [2 2 2]]

 [[2 2 2]
  [2 2 2]]

 [[2 2 2]
  [2 2 2]]]
```

> 注意：以上代码在程序文件 `Chap2_Example2.15.py` 中。

## 使用 `eye()` 函数

`numpy` 中的 `eye()` 函数生成一个单位矩阵，返回一个二维数组，其中对角线上的值为 1，其他位置为 0。

请运行以下命令以更好地理解 `eye()` 函数：

```python
import numpy as mynp
print(help(mynp.eye))
```

要查看参数及其功能，请输入以下命令：

```
eye(N, M=None, k=0, dtype=<class 'float'>, order='C', *, like=None)
```

在此上下文中，请参考以下输出值：

*   `N` 指输出中的行数。
*   `M` 指输出中的列数。
*   `k` 决定哪条对角线应填充为 1，默认值为零。

返回的始终是二维数组，不要求行数和列数相同。如果省略 `M`，它将默认为与 `N` 相同的值。

请观察以下代码以更好地理解，代码示例见 `Chap2_Example2.16.py`：

```python
import numpy as mynp

# 使用默认值 k = 0 创建二维数组
print(mynp.eye(2,4))
print('-'*50)

# 使用 k = 1 创建二维数组
print(mynp.eye(5, k=1))
print('-'*50)

# 使用 k = 2 创建二维数组
print(mynp.eye(5, k=2))
print('-'*50)

# 使用 k = -1 创建二维数组
print(mynp.eye(5, k=-1))
print('-'*50)

# 使用 k = -2 创建二维数组
print(mynp.eye(5, k=-2))
```

输出：

```
[[1. 0. 0. 0.]
 [0. 1. 0. 0.]]

--------------------------------------------------

[[0. 1. 0. 0. 0.]
 [0. 0. 1. 0. 0.]
 [0. 0. 0. 1. 0.]
 [0. 0. 0. 0. 1.]
 [0. 0. 0. 0. 0.]]

--------------------------------------------------

[[0. 0. 1. 0. 0.]
 [0. 0. 0. 1. 0.]
 [0. 0. 0. 0. 1.]
 [0. 0. 0. 0. 0.]
 [0. 0. 0. 0. 0.]]

--------------------------------------------------

[[0. 0. 0. 0. 0.]
 [1. 0. 0. 0. 0.]
 [0. 1. 0. 0. 0.]
 [0. 0. 1. 0. 0.]
 [0. 0. 0. 1. 0.]]

--------------------------------------------------

[[0. 0. 0. 0. 0.]
 [0. 0. 0. 0. 0.]
 [1. 0. 0. 0. 0.]
 [0. 1. 0. 0. 0.]
 [0. 0. 1. 0. 0.]]
```

> 注意：以上代码在程序文件 `Chap2_Example2.16.py` 中。

## 使用 `diag()` 函数

`diag()` 函数用于提取对角线或构造对角数组。请运行以下命令：

```python
import numpy as mynp
print(help(mynp.diag))
```

要查看参数及其功能，请输入以下命令：

```
diag(v, k=0)
```

代码示例见 `Chap2_Example2.17.py`：

```python
import numpy as mynp

# 提取二维对角线元素
myndarray = mynp.arange(17,33).reshape(4,4)
print("二维原始数组为：\n " + str(myndarray))
print("0-对角线上的元素：" + str(mynp.diag(myndarray,k=0)))
print("1-对角线上的元素：" + str(mynp.diag(myndarray,k=1)))
print("2-对角线上的元素：" + str(mynp.diag(myndarray,k=2)))
print("-1-对角线上的元素：" + str(mynp.diag(myndarray,k=-1)))
print("-2-对角线上的元素：" + str(mynp.diag(myndarray,k=-2)))
print("3-对角线上的元素：" + str(mynp.diag(myndarray,k=3)))
print("-3-对角线上的元素：" + str(mynp.diag(myndarray,k=-3)))
print('-'*50)

# 一维数组使用提供的元素和对角数组构造二维数组；
# 此处剩余元素全部填充为零。
mynd_arr1 = mynp.array([101,201,301,401,501])
print(mynp.diag(mynd_arr1,k=0))
print('-'*50)

mynd_arr2 = mynp.array([101,201,301,401,501])
print(mynp.diag(mynd_arr2,k=1))
print('-'*50)

mynd_arr3 = mynp.array([101,201,301,401,501])
print(mynp.diag(mynd_arr3,k=-1))
```

输出：

```
二维原始数组为：

[[17 18 19 20]
 [21 22 23 24]
 [25 26 27 28]
 [29 30 31 32]]

0-对角线上的元素：[17 22 27 32]
1-对角线上的元素：[18 23 28]
2-对角线上的元素：[19 24]
-1-对角线上的元素：[21 26 31]
-2-对角线上的元素：[25 30]
3-对角线上的元素：[20]
-3-对角线上的元素：[29]

--------------------------------------------------

[[101   0   0   0   0]
 [  0 201   0   0   0]
 [  0   0 301   0   0]
 [  0   0   0 401   0]
 [  0   0   0   0 501]]

--------------------------------------------------

[[  0 101   0   0   0   0]
 [  0   0 201   0   0   0]
 [  0   0   0 301   0   0]
 [  0   0   0   0 401   0]
 [  0   0   0   0   0 501]
 [  0   0   0   0   0   0]]

--------------------------------------------------

[[  0   0   0   0   0   0]
 [101   0   0   0   0   0]
 [  0 201   0   0   0   0]
 [  0   0 301   0   0   0]
 [  0   0   0 401   0   0]
 [  0   0   0   0 501   0]]
```

> 注意：以上代码在程序文件 `Chap2_Example2.17.py` 中。

## 使用 `empty()` 函数

`NumPy` 中的 `empty()` 函数生成一个具有指定形状和数据类型的新数组，但不初始化条目。它创建一个虚拟数组。

请在 `NumPy` 中运行以下命令：

```python
import numpy as mynp
print(help(mynp.empty))
```

要查看参数及其功能，请输入以下命令：

```
empty(shape, dtype=float, order='C', *, like=None)
```

请观察以下代码片段，示例见 `Chap2_Example2.18.py`：

```python
import numpy as mynp
print(mynp.empty((4,3)))
```

输出：

```
[[4.45057637e-308 1.78021527e-306 8.45549797e-307]
 [1.37962049e-306 1.11260619e-306 1.78010255e-306]
 [9.79054228e-307 4.45057637e-308 8.45596650e-307]
 [9.34602321e-307 4.94065646e-322 0.00000000e+000]]
```

> 注意：以上代码在程序文件 `Chap2_Example2.18.py` 中。

## `zeros()` 与 `empty()` 函数的对比

在考虑 `zeros()` 和 `empty()` 函数时，请参考以下列表：

*   当需要一个用零填充的数组时，选择 `zeros()`。
*   如果你需要一个未初始化的数组供将来使用且不关心数据，请选择 `empty()`。
*   使用 `empty()` 创建空数组的速度明显快于 `zeros()`。因此，如果数据完整性不重要，为了提高性能，首选 `empty()`。

## 使用 `random` 模块创建 `ndarray`

我们可以使用上述模块创建包含随机数据的 `ndarray`，它提供了各种函数，如 `randint` 和 `shuffle` 函数。

### `randint()`



# NumPy 随机数生成与数组操作

## 随机整数生成

使用 `randint()` 函数可以在指定范围内生成随机整数，范围从 `low`（包含）到 `high`（不包含）。语法如下：

`mynp.random.randint(low, high=None, size=None, dtype=int)`

- `low`：范围内的最小整数值（包含）。
- `high`：范围内的最大整数值（不包含）。如果未指定，范围变为 `[0, low)`。
- `size`：输出形状，可以是整数或整数元组。
- `dtype`：期望的输出数据类型，默认为整数。

让我们通过代码示例 `Chap2_Example2.19.py` 来更好地理解上述函数：

```python
# np.random module examples
import numpy as mynp
import sys

# single random integer value generation in the range between 20 to 29
print(mynp.random.randint(20,30))
print('-'*50)

# 1-D nd-array creation of size 5 with random values from 10 to 19
print(mynp.random.randint(10,20, size=5))
print('-'*50)

# 2-D array with high as None and random values from 0 to 49 with shape as (3,4)
print(mynp.random.randint(0,50, size=(3,4)))
print('-'*50)

# memory utilization is improved using dtype
a = mynp.random.randint(1,21,size=(30,40))
print(f"ndarray int32 size: {sys.getsizeof(a)}")
a = mynp.random.randint(1,21,size=(30,40),dtype='int8')
print(f"ndarray int8 size : {sys.getsizeof(a)}")
```

输出：

```
26
--------------------------------------------------
[17 15 11 15 16]
--------------------------------------------------
[[31 21 8 41]
 [47 3 39 41]
 [46 21 10 31]]
--------------------------------------------------
ndarray int32 size: 4928
ndarray int8 size : 1328
```

注意：上述代码包含在程序 `Chap2_Example2.19.py` 中。

## 数组洗牌

`shuffle()` 函数将沿轴-0（axis-0）对数组进行洗牌。在多维数组中，它对应于第一个轴。内容保持不变，但子数组的顺序会改变。

让我们通过代码示例 `Chap2_Example2.20.py` 来查看一些例子：

```python
import numpy as mynp

# print(help(mynp.random.shuffle)) # This will display help of shuffle function

# shuffling of 1-D array
mynp1 = mynp.arange(6)
print(f'before shuffle mynp1 data is {mynp1}')
mynp.random.shuffle(mynp1)
print(f'after shuffle mynp1 data is {mynp1}')
print('-'*50)

# shuffling of 2-D array -- shuffling around axis0
mynp2 = mynp.random.randint(1,50,size=(4,3))
print(f'before shuffle mynp2 data is {mynp2}')
mynp.random.shuffle(mynp2)
print(f'after shuffle mynp2 data is {mynp2}')
```

输出：

```
before shuffle mynp1 data is [0 1 2 3 4 5]
after shuffle mynp1 data is [2 4 0 3 1 5]
--------------------------------------------------
before shuffle mynp2 data is [[35 30 49]
 [12 43 37]
 [13 22 16]
 [28 17 22]]
after shuffle mynp2 data is [[28 17 22]
 [12 43 37]
 [13 22 16]
 [35 30 49]]
```

注意：上述代码包含在程序 `Chap2_Example2.20.py` 中。

## 其他随机函数

以下是一些额外的函数：

- `rand()`：生成在范围 `(0,1)` 内均匀分布的浮点值。
- `uniform()`：生成在给定范围 `(low, high)` 内均匀分布的浮点值。
- `randn()`：生成均值为零、标准差为一的正态分布浮点值。
- `normal()`：生成具有指定均值和标准差的正态分布浮点值。

## 视图与副本的区别

请参考下表了解视图（View）和副本（Copy）的区别：

| 序号 | 视图 | 副本 |
| :--- | :--- | :--- |
| 1 | 现有数组的逻辑表示，不是独立对象。 | 它是一个独立对象。 |
| 2 | 对原始数组所做的任何更改都会反映在视图中，反之亦然。 | 对原始数组所做的任何更改不会反映在副本中，反之亦然。 |
| 3 | 使用 `ndarray` 类的 `view()` 方法可以显式创建视图。 | 使用 `ndarray` 类的 `copy()` 方法可以从现有 `ndarray` 创建副本。 |

表 2.1：NumPy 中视图与副本的区别

让我们通过代码示例 `Chap2_Example2.21.py` 来详细解释它们的区别：

```python
import numpy as mynp

# Example of view
mynp1=mynp.array([16,28,37,46,55])
mynp2=mynp1.view()
print(f"The original array is: {mynp1}")
print(f"The view array is: {mynp2}")
print('-'*50)

mynp1[2]=100
print(f"After changing 2nd index value of mynp1, mynp1 array value is changed as: {mynp1}")
print(f"After changing 2nd index value of mynp1, mynp2 array value is changed as: {mynp2}")
print('-'*50)

mynp2[-1]=300
print(f"After changing last index value of mynp2, mynp1 array value is changed as: {mynp1}")
print(f"After changing last index value of mynp2, mynp2 array value is changed as: {mynp2}")

# Example of copy
print('*'*100)
mynp3=mynp.array([111,132,136,147,158])
mynp4=mynp3.copy()
print(f"The original array is: {mynp3}")
print(f"The copy array is: {mynp4}")
print('-'*50)

mynp3[2]=110
print(f"After changing 2nd index value of mynp3, mynp3 array value is changed as: {mynp3}")
print(f"After changing 2nd index value of mynp3, mynp4 array value is retained as: {mynp4}")
print('-'*50)

mynp4[-1]=310
print(f"After changing last index value of mynp4, mynp3 array value is retained as: {mynp3}")
print(f"After changing last index value of mynp4, mynp4 array value is changed as: {mynp4}")
```

输出：

```
The original array is: [16 28 37 46 55]
The view array is: [16 28 37 46 55]
--------------------------------------------------
After changing 2nd index value of mynp1, mynp1 array value is changed as: [ 16 28 100 46 55]
After changing 2nd index value of mynp1, mynp2 array value is changed as: [ 16 28 100 46 55]
--------------------------------------------------
After changing last index value of mynp2, mynp1 array value is changed as: [ 16 28 100 46 300]
After changing last index value of mynp2, mynp2 array value is changed as: [ 16 28 100 46 300]
****************************************************************************************************
The original array is: [111 132 136 147 158]
The copy array is: [111 132 136 147 158]
--------------------------------------------------
After changing 2nd index value of mynp3, mynp3 array value is changed as: [111 132 110 147 158]
After changing 2nd index value of mynp3, mynp4 array value is retained as: [111 132 136 147 158]
--------------------------------------------------
After changing last index value of mynp4, mynp3 array value is retained as: [111 132 110 147 158]
After changing last index value of mynp4, mynp4 array value is changed as: [111 132 136 147 310]
```

注意：上述代码包含在程序 `Chap2_Example2.21.py` 中。

## ndarray 元素访问

我们可以通过索引、切片、基于条件的选择或高级索引来访问 `ndarray` 元素。让我们通过代码示例 `Chap2_Example2.22.py` 来更好地理解：

```python
import numpy as mynp

# We will be accessing elements of 3-D numpy array
mynd1 = mynp.array([
    [[111,112,113],[114,115,116],[117,118,119]],
    [[11,21,31],[41,51,61],[71,81,91]]
])

# 1. using indexing: single element access, zero based indexing supporting both +ve and -ve
print(f"Array shape is: ==> {mynd1.shape}")
print("To access the element 19 from the 3-D array")
print(f"mynd1[0][2][2] ==> {mynd1[0][2][2]}")
print(f"mynd1[-2][-1][-1] ==> {mynd1[-2][-1][-1]}")
print('-'*50)

# 2. using slicing: elements group which are in order
print("Accessing elements: 0th and 2nd row of 0th and 2nd column value of each 2-D array")
print(f"mynd1[:,::2,::2] ==> {mynd1[:,::2,::2]}")
print('-'*50)

# 3. using advanced indexing: elements group which are not ordered (arbitrary elements)
# In order to access 3-D array arbitrary elements use
```



# myndarray[[二维数组索引],[行索引],[列索引]]

```python
print("从三维数组中访问元素 15 和 5")

print(mynd1[[0,1],[1,1],[1,1]])

print('-'*50)
```

## 4. 使用基于条件的选择：根据条件选择数组元素

```python
mynp2=mynp.arange(11,23).reshape(3,4)

print(mynp2[mynp2%2 !=0]) # 显示数组中的奇数，因为条件会返回布尔值

# 并且 array[condition] 会返回结果
```

**输出：**

```
数组形状为：==> (2, 3, 3)

从三维数组中访问元素 19

mynd1[0][2][2] ==> 119

mynd1[-2][-1][-1] ==> 119

--------------------------------------------------

访问元素：每个二维数组的第 0 行和第 2 行，第 0 列和第 2 列的值

mynd1[:,::2,::2] ==> [[[111 113]

[117 119]]

[[ 11 31]

[ 71 91]]]

--------------------------------------------------

从三维数组中访问元素 15 和 5

[115 51]

--------------------------------------------------

[ 11 13 15 17 19 21]
```

注意：前面的代码包含在（程序名：`Chap2_Example2.22.py`）中。

## 遍历 ndarray 的元素

我们可以逐个遍历所有元素，逐一访问它们。有三种方法可以遍历 ndarray，如代码程序名：`Chap2_Example2.23.py`所示：

```python
import numpy as mynp

# 方法 1：使用 Python 循环进行迭代

# 我们正在迭代三维数组的元素

myarr1 = mynp.array([[[34,44],[54,64]],[[74,84],[94,104]]])

for outer in myarr1: # 迭代没有标量值的二维数组

    for inner in outer: # 迭代没有标量值的一维数组

        for data in inner: # 这里 data 是一个标量值

            print(data)

print('-'*50)

# 方法 2：使用 nditer()函数进行迭代：numpy 库中的一个类，只需一个循环即可迭代任意 n 维数组

myarr2=mynp.arange(21,27).reshape(2,3)

for loop in mynp.nditer(myarr2):

    print(loop)

print('-'*50)

# 方法 3：使用 ndenumerate()函数进行迭代

# 此函数除了元素外还会返回索引，作为多维索引迭代器返回，产生索引元组与对应的数组值

for mypos,myelement in mynp.ndenumerate(myarr2):

    print(f'{myelement} 位于位置：{mypos}')
```

**输出：**

```
34

44

54

64

74

84

94

104

--------------------------------------------------

21

22

23

24

25

26

--------------------------------------------------

21 位于位置：(0, 0)

22 位于位置：(0, 1)

23 位于位置：(0, 2)

24 位于位置：(1, 0)

25 位于位置：(1, 1)

26 位于位置：(1, 2)
```

注意：上面提到的代码包含在（程序名：`Chap2_Example2.23.py`）中。

## numpy 中的算术运算符

为了对数组执行数学运算，numpy 提供了几种算术运算符，其中数组必须具有相同的维度、大小和形状，如代码程序名：`Chap2_Example2.24.py`所示：

```python
import numpy as mynp

myarr1 = mynp.array([ [21,31,41], [52,62,72] ])

myarr2 = mynp.arange(21,27).reshape(2,3)

print(f"myarr1 的维度是：{myarr1.ndim}，myarr1 的大小是：{myarr1.size}，myarr1 的形状是：{myarr1.shape}")

print(f"myarr2 的维度是：{myarr2.ndim}，myarr2 的大小是：{myarr2.size}，myarr2 的形状是：{myarr2.shape}")

print(f'Numpy 数组 1 是：{myarr1}')

print(f'Numpy 数组 2 是：{myarr2}')

# 执行加法

print('-'*50)

print(f"两个 numpy 数组的加法是 {mynp.add(myarr1,myarr2)}")

# 执行减法

print('-'*50)

print(f"两个 numpy 数组的减法是 {mynp.subtract(myarr1,myarr2)}")

# 执行乘法

print('-'*50)

print(f"两个 numpy 数组的乘法是 {mynp.multiply(myarr1,myarr2)}")

# 执行除法

print('-'*50)

print(f"两个 numpy 数组的除法是 {mynp.divide(myarr1,myarr2)}")

# 执行地板除法

print('-'*50)

print(f"两个 numpy 数组的地板除法是 {mynp.floor_divide(myarr1,myarr2)}")

# 执行取模

print('-'*50)

print(f"两个 numpy 数组的取模是 {mynp.mod(myarr1,myarr2)}")

# 执行幂运算

print('-'*50)

print(f"两个 numpy 数组的幂运算是 {mynp.power(myarr1,myarr2)}")
```

**输出：**

```
myarr1 的维度是：2，myarr1 的大小是：6，myarr1 的形状是：(2, 3)

myarr2 的维度是：2，myarr2 的大小是：6，myarr2 的形状是：(2, 3)

Numpy 数组 1 是：[[21 31 41]

[52 62 72]]

Numpy 数组 2 是：[[21 22 23]

[24 25 26]]

--------------------------------------------------

两个 numpy 数组的加法是 [[42 53 64]

[76 87 98]]

--------------------------------------------------

两个 numpy 数组的减法是 [[ 0 9 18]

[28 37 46]]

--------------------------------------------------

两个 numpy 数组的乘法是 [[ 441 682 943]

[1248 1550 1872]]

--------------------------------------------------

两个 numpy 数组的除法是 [[1.  1.40909091 1.7826087 ]

[2.16666667 2.48 2.76923077]]

--------------------------------------------------

两个 numpy 数组的地板除法是 [[1 1 1]

[2 2 2]]

--------------------------------------------------

两个 numpy 数组的取模是 [[ 0 9 18]

[ 4 12 20]]

--------------------------------------------------

两个 numpy 数组的幂运算是 [[ 878082373 1244764481 -118448423]

[ 0 1040187392 0]]
```

注意：前面的代码包含在（程序名：`Chap2_Example2.24.py`）中。

## numpy 中的广播概念

广播是 numpy 中一个强大的概念，它允许不同形状的数组一起用于算术运算。在 NumPy 中执行数组之间的运算时，数组需要具有兼容的形状。numpy 中的广播增强了处理不同形状数组时的灵活性和易用性，使其成为数组操作和计算的基本特性。请参考以下要点以获得清晰的理解：

*   通常，算术运算通常在两个具有相同维度、形状和大小的数组之间进行。

*   即使在大小、形状和维度上存在差异，广播也允许进行一些数学运算。

*   numpy 将自动执行广播，我们不必显式地执行它。

*   并非所有情况都适合广播。

*   numpy 通过遵循某些原则来执行广播。如果满足指定的规则，它仅在算术运算期间内部执行。在处理不同维度、形状或大小的数组时，此机制是必要的。

广播的规则如下所述：

*   规则 1：确保两个数组的维度相同。如果初始维度不同，numpy 会调整数组以具有相等的维度。此调整涉及在左侧用 1 填充维度较少的数组的形状，直到两个数组具有相同的维度。请参考下表以更好地理解：

    | 之前 | 之后 |
    | --- | --- |
    | 假设 `mynp1` 数组的形状为 `(2,3)`，二维数组，`mynp2` 数组的形状为 `(3)`，一维数组。 | 这里两个数组的维度不同，通过使用规则 1，我们将为维度较少的数组（这里是 `mynp2`）添加 1。因此，`mynp1` 数组的形状为 `(2,3)`，`mynp2` 数组的形状为 `(1,3)`。 |

表 2.2：演示在 numpy 数组上应用规则 1 的表格

*   规则 2：如果两个数组在任何维度上的大小不匹配，则在该维度上大小等于 1 的数组将被扩展到另一个维度的大小以进行匹配。请参考下表以更好地理解：

    | 之前 | 之后 |
    | --- | --- |
    | `mynp1` 数组的形状为 `(2,3)`，`mynp2` 数组的形状为 `(1,3)`。`mynp2` 数组的第一个坐标 `(1)` 将增加到 `mynp1` 的 `(2)`。 | 应用规则二后，`mynp1` 和 `mynp2` 数组的形状都是 `(2,3)`。它们的大小匹配为六。两个数组的维度都是二维。 |



表 2.3：演示在具有相同维度的 numpy 数组上应用规则-2 的表格

注意：如果任何维度的大小不相同且不等于 1，我们将收到错误，因为 numpy 无法在这些数组之间进行广播。

让我们通过代码演示程序 `Chap2_Example2.25.py` 来理解广播概念，如下所示：

```python
import numpy as mynp

print("Broadcasting of 1-D array--------------")

# Broadcasting of 1-D array

myarr1=mynp.array([21,22,23])

myarr2= mynp.array([10])

print(f"myarr1 is {myarr1}")

print(f"myarr2 is {myarr2}")

print(f"myarr1+myarr2 is: {myarr1+myarr2}")

# myarr1 is [21 22 23]

# on broadcasting myarr2 becomes [10 10 10]

# answer becomes [31 32 33]

print("Broadcasting of 2-D array--------------")

myarr3= mynp.arange(21,27).reshape(2,3)

myarr4= mynp.array([10,12,13])

print(f"myarr3 is {myarr3}")

print(f"myarr4 is {myarr4}")

print(f"myarr3+myarr4 is: {myarr3+myarr4}")

# myarr3 is [21 22 23]

# [24 25 26]

# on broadcasting myarr4 becomes [10 12 13]

# [10 12 13]

# answer becomes [31 34 36]

# [34 37 39]
```

输出：

```
Broadcasting of 1-D array--------------

myarr1 is [21 22 23]

myarr2 is [10]

myarr1+myarr2 is: [31 32 33]

Broadcasting of 2-D array--------------

myarr3 is [[21 22 23]

[24 25 26]]

myarr4 is [10 12 13]

myarr3+myarr4 is: [[31 34 36]

[34 37 39]]
```

注意：上述代码包含在（程序名：`Chap2_Example2.25.py`）中。

## 结论

在本章中，我们首先探讨了 numpy 数组的概念。随后，我们通过示例深入比较和对比了列表和 numpy 数组。我们还研究了创建 ndarray 的不同方法，包括在 Python 代码中使用列表和元组创建一维数组。对于二维数组的创建，我们探索了嵌套列表和指定数据类型等方法。此外，我们介绍了使用 `arange()` 函数创建一维数组。我们还介绍了其他几个函数，如 `linspace()`、`zeros()`、`ones()`、`full()`、`eye()`、`diag()` 和 `empty()` 及其各自的功能，并附有 Python 代码片段。本章还强调了 numpy 中视图和副本在内存效率方面的关键区别，并通过示例加以说明。读者了解了访问 ndarray 中单个元素或元素子集的不同方法，以及如何使用循环遍历它们。最后，我们探讨了 numpy 中广泛的算术运算符，以及如何利用广播对具有不同形状的 ndarray 进行操作。

在下一章中，我们将学习 numpy 中的各种数组操作函数，接着是排序、搜索点积函数用于矩阵乘法，以及了解用于执行线性代数的 linalg 模块，并附有各种示例。

## 要点回顾

*   Numpy 数组是用 C 和 Python 语言实现的。

*   Numpy 数组表现出高性能，是机器学习算法的首选。

*   与列表相比，Numpy 数组更快且消耗更少的内存。

*   Numpy 数组包含同质元素，而列表可以包含异质元素。

*   可以对 ndarray 执行向量运算，而列表则不能。

*   可以使用多种方法创建一维数组，包括列表、元组、`arange()`、`linspace()`、`zeros()`、`ones()`、`full()`、`eye()`、`diag()` 和 `empty()` 函数。

*   在指定范围内，`randint()` 函数生成从低（包含）到高（不包含）的随机整数。

*   `shuffle()` 函数将按给定 ndarray 中的顺序打乱元素。

*   视图不是单独的对象，而只是现有数组的逻辑表示，而副本是单独的对象。

*   我们可以使用索引、高级索引、切片和基于条件的选择来访问 ndarray 的元素。

*   我们可以使用 Python 的循环概念、`nditer` 函数和 `ndenumerate` 函数来遍历 ndarray 元素。

*   可以使用 numpy 库执行加法、减法、乘法、除法等算术运算符。

*   如果大小、形状和维度存在差异，广播允许进行一些数学运算。

## 问题

1.  什么定义了 numpy 数组，为什么它通常被认为是机器学习应用的最佳选择？

2.  解释列表和 numpy 数组之间的共同点。

3.  列表和 numpy 数组之间的区别特征是什么？

4.  如何使用列表、元组和 Python 代码片段创建一维数组？

5.  你能提供一个 Python 代码片段来演示使用嵌套列表创建二维数组吗？

6.  如何使用特定数据类型创建数组，并能用 Python 代码片段说明吗？

7.  如何使用 `arange()` 函数创建一维数组，并能提供一个带有 Python 代码片段的示例吗？

8.  `linspace()` 函数的目的是什么，你能用 Python 代码片段展示其用法吗？

9.  你能提供 Python 代码片段来演示 `zeros()`、`ones()`、`full()`、`eye()`、`diag()` 和 `empty()` 等函数的功能吗？

10.  用 Python 代码片段解释 numpy 中的随机模块。

11.  用 Python 代码片段解释视图与副本的区别。

12.  用 Python 代码片段解释如何访问 ndarray 的元素。

13.  用 Python 代码片段解释如何遍历 ndarray 的元素。

14.  用 Python 代码片段解释 numpy 中的算术运算符。

15.  用 Python 代码片段解释 numpy 中的广播概念。

## 参考文献

*   使用 Python 的编程技术：初学者必备，涵盖核心 + 高级 Python + 用于 Microsoft 和各种其他认证考试的 MCQ。

*   面向所有人的 Python：涵盖核心 + 高级 Python 的基础主题以及一些开源数据科学库。

*   使用 tkinter 和 Python 构建现代 GUI：涵盖使用 Python 中的 Tkinter 库创建 GUI 应用程序。

*   使用 PyQt 的 Python GUI：涵盖使用 Python 中的 PyQt5 库创建 GUI 应用程序。

加入我们书籍的 Discord 空间

加入书籍的 Discord 工作区以获取最新更新、优惠、全球科技动态、新发布以及与作者的交流：

**[`discord.bpbonline.com`](https://discord.bpbonline.com)**

![](img/fm1.png)

# 第 3 章 探索 Numpy 中的数组操作

## 引言

在上一章中，我们学习了什么是 numpy 数组以及如何使用各种方法创建 ndarray，以及访问和遍历 ndarray 的元素。除此之外，numpy 还提供了一套全面的数组操作函数，这些函数对于高效的数据处理和分析至关重要。了解如何重塑数组、连接或堆叠多个数组，以及将它们分割成有意义的段，对于管理和准备数据集至关重要。对 ndarray 进行排序和搜索操作对于组织和提取相关信息至关重要，而动态插入或删除元素的能力增强了数据操作能力。此外，numpy 的点积函数用于矩阵乘法，linalg 模块用于线性代数操作，是处理复杂数学计算的基本工具。它们使 numpy 成为处理大规模数值数据的研究人员、数据科学家和工程师不可或缺的资源。

## 结构

在本章中，我们将讨论以下主题：

*   numpy 中的数组操作函数/变量

*   将多个数组连接成单个数组

*   numpy 中的数组分割

*   numpy 中的 ndarray 排序

*   numpy 中的 ndarray 元素搜索



## 向 ndarray 插入元素

*   从 ndarray 中删除元素

*   `dot` 函数在矩阵乘法中的用法

*   numpy 中 `linalg` 模块的用法

## 目标

本章结束后，读者将了解 numpy 中可用的各种数组操作函数和变量。我们将理解连接 ndarray 的不同方法。我们将探索如何将 ndarray 拆分为更小的数组。我们将探索 numpy 中 ndarray 的排序。我们将探索 numpy 中可用的一些搜索函数，以及向/从 ndarray 插入和删除元素的操作。我们将探索 numpy 中用于矩阵乘法的 `dot` 函数的用法。最后，通过各种示例，我们将深入理解 numpy 中用于线性代数的 `linalg` 模块。因此，通过本章的学习，读者将能够通过考察 numpy 数组的属性、创建方式及其对机器学习算法的重要性来欣赏 numpy 数组的概念。在本章中，我们还将使用 `mynp` 作为 numpy 库的别名。

## numpy 中的数组操作函数/变量

numpy 中的数组操作函数和变量对于科学计算和数据分析任务中的高效数据操作和分析至关重要。这些工具对于重塑数组、沿特定轴连接或拆分数组、转置数组以及提取数组维度和形状信息是必需的。此类操作对于数据预处理、图像处理、数值模拟和统计分析等任务至关重要，允许对数组数据结构进行流线型和优化的操作，这些数组数据结构是许多科学和数据驱动应用的基础。在 numpy 中，我们现在将看到用于高效操作数组的各种函数/变量。我们将通过它们的定义和语法直接查看示例。

### reshape()

此函数将更改数组形状而不交换其数据。它是 numpy 模块中存在的函数，或者是 `ndarray` 类中存在的方法。只需确保大小匹配，否则我们将得到 `ValueError`。这里，创建的是视图而不是副本。因此，如果对原始数组进行了更改，它将反映在重塑后的数组中。请参考以下语法以更好地理解：

```python
mynp.reshape(a, newshape, order='C') # 函数式风格，a 是数组
```

或

```python
a.reshape(newshape, order='C') # 面向对象风格
```

现在，我们将查看 `reshape()` 函数的示例，该示例在代码程序名 `Chap3_Example3.1.py` 中演示如下：

```python
import numpy as mynp

# print(help(mynp.reshape)) # --- 将显示 reshape 函数的帮助信息

print("Eg-1 1-D 数组转换为 2-D 数组，默认使用 C 风格顺序 ---------------------------")

myarr1 = mynp.arange(1,7)

myarr2 = myarr1.reshape(2,3)

print(f"myarr1 is : {myarr1}")

print(f"myarr2 is : {myarr2}")

print("Eg-2 修改原始数组的第 2 个索引值 ---------------------------")

myarr1[1] = 12

print(f"myarr1 after modification in the original array is : {myarr1}")

print(f"myarr2 after modification in the reshaped array is : {myarr2}")

print("Eg-3 F 风格顺序 ---------------------------")

myarr3 = mynp.arange(1,7)

myarr4 = myarr3.reshape((2,3), order='F')

print(f"myarr3 is : {myarr3}")

print(f"myarr4 is : {myarr4}")
```

输出：

```
Eg-1 1-D 数组转换为 2-D 数组，默认使用 C 风格顺序 ---------------------------

myarr1 is : [1 2 3 4 5 6]

myarr2 is : [[1 2 3]

[4 5 6]]

Eg-2 修改原始数组的第 2 个索引值 ---------------------------

myarr1 after modification in the original array is : [ 1 12 3 4 5 6]

myarr2 after modification in the reshaped array is : [[ 1 12 3]

[ 4 5 6]]

Eg-3 F 风格顺序 ---------------------------

myarr3 is : [1 2 3 4 5 6]

myarr4 is : [[ 1 3 5]

[12 4 6]]
```

注意：前面的代码包含在（程序名：`Chap3_Example3.1.py`）中。

### resize()

此函数将数组调整为指定的形状，可以增加或减少数组大小。使用函数式风格时，如果新大小需要更多元素，则重复输入数组的元素。将创建一个新对象，即新数组。使用面向对象风格时，额外的元素将用零填充，并且现有数组将仅被修改。请参考以下语法以更好地理解：

```python
mynp.resize(a, new_shape) # 函数式风格，a 是数组
```

或

```python
a.resize(new_shape, refcheck = True) # 面向对象风格
```

现在，我们将查看 `resize()` 函数的示例，该示例在代码程序名 `Chap3_Example3.2.py` 中演示如下：

```python
import numpy as mynp

# print(help(mynp.resize))

print("Eg1 使用函数式风格增加大小--------------------------")

myarr1=mynp.arange(1,5)

myarr2=mynp.resize(myarr1,(2,3))

print(f"myarr1 is: {myarr1}")

print(f"myarr2 is: {myarr2}")

print("Eg2 使用面向对象风格增加大小 -------------------")

myarr3=mynp.arange(1,5)

myarr3.resize((2,3))

print(f"myarr3 is: {myarr3}")
```

输出：

```
Eg1 使用函数式风格增加大小------------------------------

myarr1 is: [1 2 3 4]

myarr2 is: [[1 2 3]

[4 1 2]]

Eg2 使用面向对象风格增加大小 ------------------------------

myarr3 is: [[1 2 3]

[4 0 0]]
```

注意：前面的代码包含在（程序名：`Chap3_Example3.2.py`）中。

### flatten()

此方法包含给定多维数组的元素，这些元素将创建一个新的 1-D 数组（其输出）。将返回折叠成 1-D 的数组副本。它不是 numpy 函数，而是 `ndarray` 类中存在的方法。请参考以下语法以更好地理解：

```python
ndarray.flatten(order='C')
```

现在，我们将查看 `flatten()` 函数的示例，该示例在代码程序名 `Chap3_Example3.3.py` 中演示如下：

```python
import numpy as mynp

# print(help(mynp.ndarray.flatten))

print("Eg1 显示 flatten 方法示例，默认 order='C'-------------")

myarr1=mynp.arange(1,7).reshape(2,3)

myarr2 = myarr1.flatten()

print(f"myarr1 is {myarr1}")

print(f"myarr2 is {myarr2}")

print("Eg2 更改原始数组值不会反映在 flatten 数组中------------------------------")

myarr1[0,0]=13

print(f"myarr1 is {myarr1}")

print(f"myarr2 is {myarr2}")

print("Eg3 使用 order='F'------------------------------")

myarr3=myarr1.flatten('F')

print(f"Flatten array myarr3  is {myarr3}")
```

输出：

```
Eg1 显示 flatten 方法示例，默认 order='C'------------------------------

myarr1 is [[1 2 3]

[4 5 6]]

myarr2 is [1 2 3 4 5 6]

Eg2 更改原始数组值不会反映在 flatten 数组中------------------------------

myarr1 is [[13 2 3]

[ 4 5 6]]

myarr2 is [1 2 3 4 5 6]

Eg3 使用 order='F'------------------------------

Flatten array myarr3 is [13 4 2 5 3 6]
```

注意：前面的代码包含在（程序名：`Chap3_Example3.3.py`）中。

### flat 变量

此变量是数组上的一维迭代器，允许访问多维数组的元素。请参考以下语法以更好地理解：

```python
ndarray.flat
```

现在，我们将查看 `flat` 变量的示例，该示例在代码程序名 `Chap3_Example3.4.py` 中演示如下：

```python
import numpy as mynp

#print(help(mynp.ndarray.flat))

print("Eg1 ------------------------------")

mynp1=mynp.arange(1,7).reshape(2,3)

print(mynp1.flat)

# 迭代

for loop in mynp1.flat:

    print(loop)
```

输出：

```
Eg1 ------------------------------

<numpy.flatiter object at 0x000002C5D3984520>

1

2

3

4

5

6
```

注意：前面的代码包含在（程序名：`Chap3_Example3.4.py`）中。

### ravel()



此函数与 `flatten` 方法类似，不同之处在于它返回的是一个视图（View），而 `flatten` 返回的是一个副本（Copy）。因此，如果对原始数组进行任何更改，这些更改也会反映在 ravel 副本中，反之亦然。请参考以下语法以更好地理解：

`mynp.ravel(a, order='C')`

或

`a.ravel(order='C')`

现在，我们将通过代码程序 `Chap3_Example3.5.py` 来查看 `ravel()` 函数的示例，如下所示：

```python
import numpy as mynp

#print(help(mynp.ndarray.ravel))

print("Eg1 using ravel method------------------------------")

myarr1 = mynp.arange(1,7).reshape(2,3)

myarr2 = myarr1.ravel()

print(f"myarr1 is {myarr1}")

print(f"myarr2 is {myarr2}")

print("Eg2 Making changes to the ravel array------------------------------")

myarr2[0] = 11

print(f"myarr1 after making changes to ravel array is {myarr1}")

print(f"myarr2 after making changes to ravel array is {myarr2}")

print("Eg3 Using ravel function------------------------------")

myarr3 = mynp.arange(1,7).reshape(2,3)

myarr4 = mynp.ravel(myarr3, order='F')

print(f"myarr3 is {myarr3}")

print(f"myarr4 is {myarr4}")
```

输出：

```
Eg1 using ravel method------------------------------

myarr1 is [[1 2 3]

[4 5 6]]

myarr2 is [1 2 3 4 5 6]

Eg2 Making changes to the ravel array------------------------------

myarr1 after making changes to ravel array is [[11 2 3]

[ 4 5 6]]

myarr2 after making changes to ravel array is [11 2 3 4 5 6]

Eg3 Using ravel function------------------------------

myarr3 is [[1 2 3]

[4 5 6]]

myarr4 is [1 4 2 5 3 6]
```

注意：以上代码包含在（程序名：`Chap3_Example3.5.py`）中。

## `transpose()`

此函数将交换 ndarray 的轴，从而反转数组的轴。它不会创建新数组，而是返回现有数组的视图。使用 `T` 变量，我们可以使用转置的快捷表示。任何维度的大小都不会改变。请参考以下语法以更好地理解：

`mynp.transpose(a, axis=None)`

或

`a.transpose(axis=None)`

如果我们不指定 `axis` 参数，则维度将被反转，如下表所示的几个示例所示：

| 未指定轴时的原始数组形状 | 未指定轴时的转置数组形状 |
| :--- | :--- |
| 1D : `(3,)` | `(3)`，无变化。 |
| 2D : `(3,4)` | `(4,3)` 轴 0 为 4，轴 1 为 3。 |
| 3D: `(3,4,5)` | `(5,4,3)` 轴 0 为 5，轴 1 为 4，轴 2 为 3。 |
| 4D: `(1,2,3,4)` | `(4,3,2,1)` 轴 0 为 4，轴 1 为 3，轴 2 为 2，轴 3 为 1。 |

表 3.1：未指定轴参数时维度反转的表格

现在，我们将通过代码程序 `Chap3_Example3.6.py` 来查看 `transpose()` 函数的示例，如下所示：

```python
import numpy as mynp

#print(help(mynp.transpose))

print("Eg1 transpose with non-specified axis parameter of 2-D array ------------------------------")

a = mynp.arange(1,7).reshape(2,3)

myarr1 = a.transpose()

print(f"Original Array is : \n {a}")

print(f"Transposed Array is : \n {myarr1}")

print("Eg2 Transpose with specified axis parameter of 3-D array ------------------------------")

a = mynp.arange(1,25).reshape(2,3,4)

myarr2 = mynp.transpose(a,axes=(1,2,0))

print(f"Original 3-D Array is : \n {a}")

print(f"Transposed 3-D Array is : \n {myarr2}")

print(f"Shape of Original 3-D Array is : \n {a.shape}")

print(f"Shape of Transposed 3-D Array is : \n {myarr2.shape}")

print("Eg3 Using T variable------------------------------")

a = mynp.arange(1,25).reshape(2,3,4)

myarr3 = a.T

print(f"Transposed 3-D Array is : \n {myarr3}") # (4,3,2)
```

输出：

```
Eg1 transpose with non-specified axis parameter of 2-D array ------------------------------

Original Array is :

[[1 2 3]

[4 5 6]]

Transposed Array is :

[[1 4]

[2 5]

[3 6]]

Eg2 Transpose with specified axis parameter of 3-D array ------------------------------

Original 3-D Array is :

[[[ 1 2 3 4]

[ 5 6 7 8]

[ 9 10 11 12]]

[[13 14 15 16]

[17 18 19 20]

[21 22 23 24]]]

Transposed 3-D Array is :

[[[ 1 13]

[ 2 14]

[ 3 15]

[ 4 16]]

[[ 5 17]

[ 6 18]

[ 7 19]

[ 8 20]]

[[ 9 21]

[10 22]

[11 23]

[12 24]]]

Shape of Original 3-D Array is :

(2, 3, 4)

Shape of Transposed 3-D Array is :

(3, 4, 2)

Eg3 Using T variable------------------------------

Transposed 3-D Array is :

[[[ 1 13]

[ 5 17]

[ 9 21]]

[[ 2 14]

[ 6 18]

[10 22]]

[[ 3 15]

[ 7 19]

[11 23]]

[[ 4 16]

[ 8 20]

[12 24]]]
```

注意：以上代码包含在（程序名：`Chap3_Example3.6.py`）中。如果只需要交换两个维度，则应使用 `swapaxes` 函数。

## 多个数组合并为单个数组

每当需要更轻松的数据集成和分析、优化数组操作、简化数据处理和操作以及提高效率时，我们可以考虑使用下面解释的函数将多个数组合并为单个数组。让我们通过定义和语法直接查看示例。

### `concatenate()`

此函数将沿指定轴连接数组。请参考以下语法：

`mynp.concatenate((a1, a2, ...), axis=0, out=None, dtype=None, casting="same_kind")`

在 numpy 中使用 `concatenate()` 函数时，`axis` 参数的选择决定了数组将如何连接在一起。以下是不同轴值的情况：

*   如果 `axis = 0`，则执行垂直连接。
*   如果 `axis = 1`，则执行水平连接。
*   如果 `axis = None`，则首先将数组转换为 1D 数组，然后对结果数组执行连接。
*   可以连接任意数量的数组，但它们必须具有相同的维度。
*   除了连接轴之外，所有轴的大小都应相同。
*   输出数组和结果数组的形状必须匹配。

现在，我们将通过代码程序 `Chap3_Example3.7.py` 来查看 `concatenate()` 函数的示例，如下所示：

```python
import numpy as mynp

#print(help(mynp.concatenate))

print("Eg1 1-D array concatenation------------------------------")

myarr1= mynp.arange(4)

myarr2= mynp.arange(5)

print(f"Concatenation array 1-D is {mynp.concatenate((myarr1,myarr2))}")

print("Eg2 2-D array concatenation with/without axes parameter------------------------------")

myarr3 = mynp.arange(1,7).reshape(2,3)

myarr4 = mynp.array([[10,11,12],[13,14,15]])

print(f"Vertical concatenation: {mynp.concatenate((myarr3,myarr4), axis=0)}")

print('-'*50)

print(f"Horizontal concatenation: {mynp.concatenate((myarr3,myarr4), axis=1)}")

print('-'*50)

print(f"Flat and then concatenation: {mynp.concatenate((myarr3,myarr4), axis=None)}")

print("Eg3 out parameter and dtype usage------------------------------")

# After concatenation, using the 'out' parameter, we can store

# the result in an array, but the result and out must be in the same shape.

myarr5 = mynp.arange(5)

myarr6 = mynp.arange(3)

myempty = mynp.empty(8, dtype=str)

print(f"out and dtype usage: {mynp.concatenate((myarr5,myarr6), out=myempty)}")

print(f"out and dtype usage: {mynp.concatenate((myarr5,myarr6), out=myempty, dtype=str)}") # error in the above line
```

输出：

```
Eg1 1-D array concatenation------------------------------

Concatenation array 1-D is [0 1 2 3 0 1 2 3 4]

Eg2 2-D array concatenation with/without axes parameter------------------------------

Vertical concatenation: [[ 1 2 3]

[ 4 5 6]

[10 11 12]

[13 14 15]]

--------------------------------------------------

Horizontal concatenation: [[ 1 2 3 10 11 12]

[ 4 5 6 13 14 15]]

--------------------------------------------------

Flat and then concatenation: [ 1 2 3 4 5 6 10 11 12 13 14 15]

Eg3 out parameter and dtype usage------------------------------

out and dtype usage: ['0' '1' '2' '3' '4' '0' '1' '2']

TypeError: concatenate() only takes `out` or `dtype` as an argument, but both were provided.
```




## stack()

`stack()`函数将一系列数组沿新轴连接。它接收一个可迭代的数组序列作为输入，并输出一个沿新轴堆叠输入的新数组。输入数组的形状必须相同，否则会得到错误。`stack()`函数产生的堆叠数组比输入数组多一个维度。

请参考以下语法以更好地理解：

```
mynp.stack(arrays, axis=0, out=None, *, dtype=None, casting='same_kind')
```

这里，1-D + 1-D → 2-D（一维数组的加法导致二维数组），2-D + 2-D → 3-D（二维数组的加法导致三维数组）。

现在，我们将查看一个`stack()`函数的示例，该示例在代码`Chap3_Example3.8.py`中演示如下：

```python
import numpy as mynp

# print(help(mynp.stack))

print("Eg1 axis-0(default) stacking in 1-D array ------------------------------")

myarr1= mynp.array([1,2,3])

myarr2 = mynp.array([10,12,13])

mystack_array = mynp.stack((myarr1,myarr2))

print(f"Stack array result is: {mystack_array }")

print(f"Shape of stack array is: {mystack_array.shape}")

print("Eg2 stacked array with axis-1 ------------------------------")

myarr3= mynp.arange(1,7).reshape(2,3)

myarr4 = mynp.array([[10,12,13],[14,15,17]])

mystack_array_3D = mynp.stack((myarr3,myarr4), axis=1)

print(f"Stack array result is: {mystack_array_3D }")

print(f"Shape of stack array is: {mystack_array_3D.shape}")

# Take 1st row from 1st array and make it 1st row of the stacked array

# Take 2nd row from 2nd array and make it 2nd row of the stacked array

# Combine these 2 rows and repeat the remaining rows of the arrays

# axis-1 means row wise in each 2-D array

print("Eg3 stacked array with axis-2 ------------------------------")

# axis-2 means column wise in each 2-D array

mystack_array_3D = mynp.stack((myarr3,myarr4), axis=2)

print(f"Stack array result is: {mystack_array_3D }")

print(f"Shape of stack array is: {mystack_array_3D.shape}")
```

输出：

```
Eg1 axis-0(default) stacking in 1-D array ------------------------------

Stack array result is: [[ 1 2 3]

[10 12 13]]

Shape of stack array is: (2, 3)

Eg2 stacked array with axis-1 ------------------------------

Stack array result is: [[[ 1 2 3]

[10 12 13]]

[[ 4 5 6]

[14 15 17]]]

Shape of stack array is: (2, 2, 3)

Eg3 stacked array with axis-2 ------------------------------

Stack array result is: [[[ 1 10]

[ 2 12]

[ 3 13]]

[[ 4 14]

[ 5 15]

[ 6 17]]]

Shape of stack array is: (2, 3, 2)
```

注意：前面的代码在`Chap3_Example3.8.py`中涵盖。

## vstack()

此函数将数组垂直堆叠，它接收序列作为输入，并通过垂直堆叠它们返回单个数组。沿第一个轴连接，随后将形状为`(N,)`的一维数组重塑为`(1, N)`，等同于`vstack()`函数。一个重要的点是，所有输入数组在轴零处必须具有相同的形状。请参考以下语法以更好地理解：

```
mynp.vstack(tup, *, dtype=None, casting='same_kind')
```

现在，我们将查看一个`vstack()`函数的示例，该示例在代码`Chap3_Example3.9.py`中演示如下：

```python
import numpy as mynp

# print(help(mynp.vstack))

print("Eg1 vstack for 1-D array------------------------------")

myarr1 = mynp.array([1, 2, 3,])

myarr2 = mynp.array([11,12,13])

myarr3 = mynp.vstack((myarr1,myarr2))

print(f"Vstack array is {myarr3}")

print("Eg2 2-D array shape with (3,3) and (2,3)------------------------------")

a = mynp.arange(1,10).reshape(3,3)

b = mynp.arange(20,26).reshape(2,3)

print(f" vstack array is : {mynp.vstack((a,b))}") # size of axis 1 of both the arrays are same
```

输出：

```
Eg1 vstack for 1-D array------------------------------

Vstack array is [[ 1 2 3]

[11 12 13]]

Eg2 2-D array shape with (3,3) and (2,3)------------------------------

vstack array is : [[ 1 2 3]

[ 4 5 6]

[ 7 8 9]

[20 21 22]

[23 24 25]]
```

注意：前面的代码在`Chap3_Example3.9.py`中涵盖。

## hstack()

此函数将数组水平堆叠，它接收数组序列作为输入，并通过水平堆叠它们返回单个数组。一个重要的点是，所有输入数组必须具有相同的维度。这与沿第二个轴连接相同，除了一维数组，它沿第一个轴连接。请参考以下语法以更好地理解：

```
mynp.hstack(tup, *, dtype=None, casting='same_kind')
```

现在，我们将查看一个`hstack()`函数的示例，该示例在代码`Chap3_Example3.10.py`中演示如下：

```python
import numpy as mynp

# print(help(mynp.hstack))

print("Eg1 hstack for 1-D array------------------------------")

myarr1 = mynp.array([1, 2, 3,])

myarr2 = mynp.array([11,12,13,14])

myarr3 = mynp.hstack((myarr1,myarr2))

print(f"Hstack array is {myarr3}")

print("Eg2 2-D array shape with (3,3) and (3,2)------------------------------")

a = mynp.arange(1,10).reshape(3,3)

b = mynp.arange(1,7).reshape(3,2)

print(f" hstack array is : {mynp.hstack((a,b))}")

print("Eg with error ------------------------------")

myarr4 = mynp.arange(1,5).reshape(2,2)

myarr5 = mynp.arange(1,7).reshape(3,2)

print(f" hstack array error for the above : {mynp.hstack((myarr4,myarr5))}")
```

输出：

```
Eg1 hstack for 1-D array------------------------------

Hstack array is [ 1 2 3 11 12 13 14]

Eg2 2-D array shape with (3,3) and (3,2)------------------------------

hstack array is : [[1 2 3 1 2]

[4 5 6 3 4]

[7 8 9 5 6]]

Eg with error ------------------------------

ValueError: all the input array dimensions except for the concatenation axis must match exactly, but along dimension 0, the array at index 0 has size 2 and the array at index 1 has size 3
```

注意：前面的代码在`Chap3_Example3.10.py`中涵盖。

## dstack()

此函数将数组沿轴二（即第三轴）堆叠，它接收数组序列作为输入，并通过沿第三轴堆叠它们返回单个数组。一个重要的点是，一维或二维数组必须具有相同的形状。这与将形状为`(A, B)`的二维数组沿第三轴连接成`(A, B, 1)`，以及将形状为`(A,)`的一维数组连接成`(1, A, 1)`相同。请参考以下语法以更好地理解：

```
mynp.dstack(tup)
```

现在，我们将查看一个`dstack()`函数的示例，该示例在代码`Chap3_Example3.11.py`中演示如下：

```python
import numpy as mynp

# print(help(mynp.dstack))

print("Eg1 dstack for 1-D array------------------------------")

myarr1 = mynp.array([1, 2, 3,])

myarr2 = mynp.array([11,12,13])

myarr3 = mynp.dstack((myarr1,myarr2))

print(f"dstack array is {myarr3}")

print(f"dstack 1-D array shape is {myarr3.shape}")

print("d stack for 2-D array------------------------------")

a = mynp.arange(11,17).reshape(3,2)

b = mynp.arange(1,7).reshape(3,2)

print(f" dstack 2-D array is : {mynp.dstack((a,b))}")

print(f" dstack 2-D array shape is : {mynp.dstack((a,b)).shape}")
```

输出：

```
Eg1 dstack for 1-D array------------------------------

dstack array is [[[ 1 11]

[ 2 12]

[ 3 13]]]

dstack 1-D array shape is (1, 3, 2)

d stack for 2-D array------------------------------

dstack 2-D array is : [[[11 1]

[12 2]]

[[13 3]

[14 4]]

[[15 5]

[16 6]]]

dstack 2-D array shape is : (3, 2, 2)
```

注意：前面的代码在`Chap3_Example3.11.py`中涵盖。

## numpy 中的数组分割




# NumPy 数组分割

我们可以沿指定轴对 ndarray 执行分割操作，将其划分为多个更小的数组。在 NumPy 中分割数组至关重要，原因多样。首先，它通过将大型数据集分解为更小、易于管理的块，实现高效的数据预处理，便于分析或操作。其次，分割数组有助于并行计算，使数组的不同部分能够在多个计算单元上同时处理。第三，它支持为特定分析任务组织数据，例如机器学习中的交叉验证或信号处理中的时间序列分析。此外，数组分割在处理具有不规则或不均匀分区的数据时提供了灵活性，以适应各种计算需求。总体而言，NumPy 中分割数组的能力对于优化计算任务、增强数据组织以及提高数值计算和数据分析工作流的整体效率至关重要。我们将通过定义和语法直接查看示例。

## `split()`

此函数将沿指定轴将数组分割为多个大小相等的子数组，并返回 ndarray 对象列表。如果数组分割基于部分，则子数组大小应相等（否则会出错）。如果分割基于索引，则子数组大小无需相同。请参考以下语法以更好地理解：

```python
mynp.split(ary, indices_or_sections, axis=0)
```

现在，我们将查看 `split()` 函数的示例，该示例在代码程序名 `Chap3_Example3.12.py` 中演示如下：

```python
import numpy as mynp

#print(help(mynp.split))

print("Eg1 split for 1-D array based on sections------------------------------")

myarr1 = mynp.arange(1,7)

myarr2 = mynp.split(myarr1,3)

print(f"Array type is: {type(myarr2)}")

print(f"Subarrays are : {myarr2}")

print("Eg2 2-D array split based on sections------------------------------")

myarr3 = mynp.arange(1,19).reshape(6,3)

print(f"Array split ino 2 sections: {mynp.split(myarr3,2, axis=0)}")

print(f"Array split ino 6 sections: {mynp.split(myarr3,6, axis=0)}")

print("Eg3 Splitting 1-D array based on indices")

myarr4=mynp.arange(1,11)

myresult = mynp.split(myarr4,[3,6])

print(f"myresult for 1-D after splitting is: {myresult}") # splitting on indexes: 0,1,2 and 3,4,5 and 6,7,8,9

print("Eg4 Splitting 2-D array based on indices")

myarr5=mynp.arange(1,19).reshape(3,6)

myresult = mynp.split(myarr5,[3,5], axis=1)

print(f"myresult for 2-D after splitting is: {myresult}")
```

输出：

```
Eg1 split for 1-D array based on sections------------------------------

Array type is: <class 'list'>

Subarrays are : [array([1, 2]), array([3, 4]), array([5, 6])]

Eg2 2-D array split based on sections------------------------------

Array split ino 2 sections: [array([[1, 2, 3],

[4, 5, 6],

[7, 8, 9]]), array([[10, 11, 12],

[13, 14, 15],

[16, 17, 18]])]

Array split ino 6 sections: [array([[1, 2, 3]]), array([[4, 5, 6]]), array([[7, 8, 9]]), array([[10, 11, 12]]), array([[13, 14, 15]]), array([[16, 17, 18]])]

Eg3 Splitting 1-D array based on indices

myresult for 1-D after splitting is: [array([1, 2, 3]), array([4, 5, 6]), array([ 7, 8, 9, 10])]

Eg4 Splitting 2-D array based on indices

myresult for 2-D after splitting is: [array([[ 1, 2, 3],

[ 7, 8, 9],

[13, 14, 15]]), array([[ 4, 5],

[10, 11],

[16, 17]]), array([[ 6],

[12],

[18]])]
```

注意：前面的代码在（程序名：`Chap3_Example3.12.py`）中涵盖。

## `vsplit()`

此函数允许沿轴-0 将数组垂直分割为多个子数组。此处，输入数组必须至少为 2-D 数组，因为 1-D 数组无法垂直分割。请参考以下语法以更好地理解：

```python
mynp.vsplit(ary, indices_or_sections)
```

现在，我们将查看 `vsplit()` 函数的示例，该示例在代码程序名 `Chap3_Example3.13.py` 中演示如下：

```python
import numpy as mynp

#print(help(mynp.vsplit))

myarr1= mynp.arange(1,17).reshape(4,4)

print("Eg1: splitting based on sections ................")

print(f"vsplit:2 {mynp.vsplit(myarr1,2)}")

print(f"vsplit:4 {mynp.vsplit(myarr1,4)}")

print("Eg2: splitting based on indices ................")

print(f"vsplit:2 {mynp.vsplit(myarr1,[2,3])}")
```

输出：

```
Eg1: splitting based on sections ................

vsplit:2 [array([[1, 2, 3, 4],

[5, 6, 7, 8]]), array([[ 9, 10, 11, 12],

[13, 14, 15, 16]])]

vsplit:4 [array([[1, 2, 3, 4]]), array([[5, 6, 7, 8]]), array([[ 9, 10, 11, 12]]), array([[13, 14, 15, 16]])]

Eg2: splitting based on indices ................

vsplit:2 [array([[1, 2, 3, 4],

[5, 6, 7, 8]]), array([[ 9, 10, 11, 12]]), array([[13, 14, 15, 16]])]
```

注意：前面的代码在（程序名：`Chap3_Example3.13.py`）中涵盖。

### `hsplit()`

此函数允许沿轴-1 将数组水平分割为多个子数组。请参考以下语法以更好地理解：

```python
mynp.split(ary, indices_or_sections)
```

现在，我们将查看 `hsplit()` 函数的示例，该示例在代码程序名 `Chap3_Example3.14.py` 中演示如下：

```python
import numpy as mynp

#print(help(mynp.hsplit))

myarr1= mynp.arange(1,9).reshape(2,4)

print("Eg1: splitting based on sections ................")

print(f"hsplit:2 {mynp.hsplit(myarr1,2)}")

print("Eg2: splitting based on indices ................")

print(f"hsplit: {mynp.hsplit(myarr1,[2,3])}")
```

输出：

```
Eg1: splitting based on sections ................

hsplit:2 [array([[1, 2],

[5, 6]]), array([[3, 4],

[7, 8]])]

Eg2: splitting based on indices ................

hsplit: [array([[1, 2],

[5, 6]]), array([[3],

[7]]), array([[4],

[8]])]
```

注意：前面的代码在（程序名：`Chap3_Example3.14.py`）中涵盖。

### `dsplit()`

此函数允许沿轴-2 将数组分割为多个子数组，即深度分割。请参考以下语法以更好地理解：

```python
mynp.dsplit(ary, indices_or_sections)
```

现在，我们将查看 `dsplit()` 函数的示例，该示例在代码程序名 `Chap3_Example3.15.py` 中演示如下：

```python
import numpy as mynp

# print(help(mynp.dsplit))

myarr1= mynp.arange(24).reshape(2,3,4)

print("Eg1: splitting based on sections ................")

print(f"dsplit: {mynp.dsplit(myarr1,2)}")

print("Eg2: splitting based on indices ................")

print(f"dsplit: {mynp.dsplit(myarr1,[1,3])}")
```

输出：

```
Eg1: splitting based on sections ................

dsplit: [array([[[ 0, 1],

[ 4, 5],

[ 8, 9]],

[[12, 13],

[16, 17],

[20, 21]]]), array([[[ 2, 3],

[ 6, 7],

[10, 11]],

[[14, 15],

[18, 19],

[22, 23]]])]

Eg2: splitting based on indices ................

dsplit: [array([[[ 0],

[ 4],

[ 8]],

[[12],

[16],

[20]]]), array([[[ 1, 2],

[ 5, 6],

[ 9, 10]],

[[13, 14],

[17, 18],

[21, 22]]]), array([[[ 3],

[ 7],

[11]],

[[15],

[19],

[23]]])]
```

注意：前面的代码在（程序名：`Chap3_Example3.15.py`）中涵盖。

## `array_split()`

此函数允许在分割数不能均匀分割指定轴大小时，将数组不均匀地分割为子数组。对于长度为 `a` 且应分为 `n` 部分的数组，它返回 `a % n` 个大小为 `a//n + 1` 的子数组，其余大小为 `a//n`。请参考以下语法以更好地理解：

```python
mynp.array_split(ary, indices_or_sections, axis=0)
```

现在，我们将查看 `array_split()` 函数的示例，该示例在代码程序名 `Chap3_Example3.16.py` 中演示如下：

```python
import numpy as mynp

# print(help(mynp.array_split))

myarr1 = mynp.arange(10)

myarraysplit = mynp.array_split(myarr1,3)

# 10 %3 = 1 subarray having size as 10//3 + 1 = 4

# and rest 2 subarray of each size 10//3 = 3

# Concept: # a % n sub-arrays of size a//n + 1 where a: length and n sections
```



# NumPy 数组操作

## 数组分割

```python
# and the rest of size a//n

print(f"Array split 1-D array result is: {myarraysplit}")

myarr2 = mynp.arange(10).reshape(5,2)

myarraysplit2 = mynp.array_split(myarr2,4)

# Concept: # 5 % 4 (1) sub-arrays of size 5//4 + 1 = 2

# and the rest (3) subarrays of size 5//4 = 1

print(f"Array split 2-D array result is: {myarraysplit2}")
```

输出：

```
Array split 1-D array result is: [array([0, 1, 2, 3]), array([4, 5, 6]), array([7, 8, 9])]

Array split 2-D array result is: [array([[0, 1],

[2, 3]]), array([[4, 5]]), array([[6, 7]]), array([[8, 9]])]
```

注意：以上代码包含在（程序名：`Chap3_Example3.16.py`）中。

## NumPy 中 ndarray 的排序

我们可以使用 `sort()` 函数对 `ndarray` 元素进行排序，因为它会围绕数组中的指定轴对元素进行排序。快速排序是默认的排序算法，排序顺序为升序。对于二维数组，默认按列排序，即对每个一维数组进行排序。让我们查看以下代码以更好地理解：

```python
mynp.sort(a, axis=-1, kind=None, order=None)
```

现在，我们将查看一个 `ndarray` 排序的示例，该示例在代码程序名：`Chap3_Example3.17.py` 中演示如下：

```python
import numpy as mynp

# print(help(mynp.sort))

myarr1 = mynp.array([45,34,68,34,67,26,9,98,35])

print(f"Original array is: {myarr1}")

print(f"sorted 1-D array in ascending order is {mynp.sort(myarr1)}") # default sorting is ascending

print(f"sorted 1-D array in descending order is {-mynp.sort(-myarr1)}") # default sorting is ascending

print('-'*50)

myarr2 = mynp.array(['mat','hat','rat','bat','cat'])

print(f"String sorted 1-D array in ascending order is {mynp.sort(myarr2)}") # default sorting is ascending

print(f"String sorted 1-D array in descending order is {mynp.sort(myarr2)[::-1]}")

print('-'*50)

myarr3 = mynp.array([[78,35,98],[21,11,9],[87,35,65]])

print(f"Sorted 2-D array in ascending order is {mynp.sort(myarr3)}")

print(f"Sorted 2-D array in descending order is {-mynp.sort(-myarr3)}")

print('-'*50)

print("Sorting based on same marks of Students and correct questions attempted in ascendong order")

mydata = [('name', 'S10'), ('marks', float), ('correct_questions', int)]

myvalues = [('Saurabh', 89.5, 52), ('Pallavi', 67, 38),('Priyanka', 89.5, 53),('Yathartha', 88, 51)]

mydatatype = mynp.array(myvalues, dtype=mydata)

mysort_marks_correct = mynp.sort(mydatatype, order=['marks', 'correct_questions'])

print(f"Original Array is :\n {mydata}")

print(f"Sorting carried out based on correct_questions :\n {mysort_marks_correct}")
```

输出：

```
Original array is: [45 34 68 34 67 26 9 98 35]

sorted 1-D array in ascending order is [ 9 26 34 34 35 45 67 68 98]

sorted 1-D array in descending order is [98 68 67 45 35 34 34 26 9]

--------------------------------------------------

String sorted 1-D array in ascending order is ['bat' 'cat' 'hat' 'mat' 'rat']

String sorted 1-D array in descending order is ['rat' 'mat' 'hat' 'cat' 'bat']

--------------------------------------------------

Sorted 2-D array in ascending order is [[35 78 98]

[ 9 11 21]

[35 65 87]]

Sorted 2-D array in descending order is [[98 78 35]

[21 11 9]

[87 65 35]]

--------------------------------------------------

Sorting based on same marks of Students and correct questions attempted in ascendong order

Original Array is :

[('name', 'S10'), ('marks', <class 'float'>), ('correct_questions', <class 'int'>)]

Sorting carried out based on correct_questions :

[(b'Pallavi', 67\. , 38) (b'Yathartha', 88\. , 51) (b'Saurabh', 89.5, 52)

(b'Priyanka', 89.5, 53)]
```

注意：以上代码包含在（程序名：`Chap3_Example3.17.py`）中。

## NumPy 中 ndarray 的元素搜索

在 NumPy 中搜索 `ndarray` 的元素对于各种原因至关重要。它允许在大型数组中高效地查询和检索特定元素或数据子集，从而支持数据过滤、索引和条件操作等任务。实际意义体现在众多领域，包括科学计算、数据分析和机器学习。例如，在科学模拟中，元素搜索有助于识别对应于特定条件或标准的特定数据点，从而辅助假设检验和模型验证。在数据分析中，它能够快速识别数据集中的异常值或特定模式，从而促进洞察和决策。此外，在机器学习算法中，高效的元素搜索对于特征选择、模型评估和参数调优等任务至关重要。总的来说，`ndarray` 中的元素搜索增强了 NumPy 数组在各种计算任务中的多功能性和可用性，实现了高效的数据操作和分析。NumPy 中的元素搜索可以通过以下两种方法完成：

### `where()` 函数

使用 `where` 函数，如果我们简单地指出条件，将返回满足条件的元素的索引。`where()` 函数不返回元素。如果我们提供条件、`x` 和 `y`，那么满足条件的项目将被替换为 `x`，其余元素将被替换为 `y`。它返回索引，也可以作为替换运算符使用。当用作替换运算符时，其功能类似于三元运算符。请参考以下语法以更好地理解：

```python
mynp.where(condition, [x, y], /)
```

### 基于条件的选择

在 NumPy 数组中，将基于条件进行布尔索引搜索元素。

现在，我们将查看一个 `where()` 函数和基于条件的选择的示例，该示例在代码程序名：`Chap3_Example3.18.py` 中演示如下：

请参考以下代码以更好地理解：

```python
import numpy as mynp

# print(help(mynp.where))

# using where function

myarr1= mynp.array([10,11,12,15,19,8,39,16,57,8])

mysearch = mynp.where(myarr1%2==0)

print(myarr1[mysearch])

# condition based selection

myboolean_indexing = myarr1%2==0

print(myarr1[myboolean_indexing])
```

输出：

```
[10 12 8 16 8]

[10 12 8 16 8]
```

注意：以上代码包含在（程序名：`Chap3_Example3.18.py`）中。

## 向 ndarray 插入元素

在 NumPy 中向 `ndarray` 插入元素对于动态修改数组数据至关重要，从而在数组操作和数据处理任务中实现灵活性。此功能在需要向现有数组添加新数据或根据特定条件或要求修改数组中特定元素的场景中尤其有价值。实际应用包括图像处理中的数据增强、数值模拟中数组的动态调整大小以及实时分析中数据集的更新。NumPy 中的元素搜索可以通过以下两种方法完成：

### `insert()` 函数

此函数允许沿给定轴在指定位置向数组插入元素。请参考以下语法以更好地理解：

```python
mynp.insert(arr, obj, values, axis=None)
```

现在，我们将查看一个 `insert()` 函数的示例，该示例在代码程序名：`Chap3_Example3.19.py` 中演示如下：

```python
import numpy as mynp

# print(help(mynp.insert))

myarr1= mynp.array([10,11,12,15,19,8,39,16,57,8])

myarr2 = mynp.insert(myarr1,[1,4],[87,89])

print(myarr2) # inserting 87 before index 1 and 89 before index 4

myarr3 = mynp.insert(myarr1,2,33.56) # float ---> int as the original array contains int values

print(myarr3)

myarr4 = mynp.insert(myarr1,2,True) # addition of value 1 before index position 2

print(myarr4)

# If axis not defined for 2-D array, then 2D will be flattened to 1-D

# and then insertion will happen

myarr5 = mynp.arange(4).reshape(2,2)

myarr6 = mynp.insert(myarr5,2,10)

print(myarr6)
```



# NumPy 数组操作与线性代数

## 数组插入操作

### 当 `axis = 0` 或 `-2` 时，广播后将插入行

```python
myarr7 = mynp.insert(myarr5, 1, 10, axis=0)
print(myarr7)
print('-' * 50)
```

### 当 `axis = 1` 或 `-1` 时，广播后将插入列

```python
myarr8 = mynp.insert(myarr5, 1, 10, axis=-1)
print(myarr8)
```

**输出：**

```
[10 87 11 12 15 89 19 8 39 16 57 8]
[10 11 33 12 15 19 8 39 16 57 8]
[10 11 1 12 15 19 8 39 16 57 8]
[ 0 1 10 2 3]
[[ 0 1]
 [10 10]
 [ 2 3]]
--------------------------------------------------
[[ 0 10 1]
 [ 2 10 3]]
```

> **注意：** 前述代码包含在（程序名：`Chap3_Example3.19.py`）中。

## 数组追加操作

### `append()` 函数

此函数允许沿指定轴在数组末尾追加元素。请参考以下语法以更好地理解：

```python
mynp.append(arr, values, axis=None)
```

现在，我们将查看一个 `append()` 函数的示例，该示例在代码程序名 `Chap3_Example3.20.py` 中演示如下：

```python
import numpy as mynp

# print(help(mynp.append))

myarr1 = mynp.arange(10)
print("In 1-D array, since element added is of float type, all the elements will be converted to float type")
myarr2 = mynp.append(myarr1, 10.5)
print(myarr2)

myarr3 = mynp.append(myarr1, '10.5')
print(myarr3)

print("2-D array: axis is not specified. So will flattened to 1-D array")
myarr4 = mynp.arange(6).reshape(2, 3)
myarr5 = mynp.append(myarr4, 10)
print(myarr5)

print("If I/P array is 2-D array and axis is specified, then appended array must also be 2-D array otherwise error")
myarr6 = mynp.arange(10, 16).reshape(2, 3)
myarr7 = mynp.append(myarr4, myarr6, axis=0)
print(myarr7)

print("appending to columns for 2-D array")
myarr8 = mynp.append(myarr4, myarr6, axis=1)
print(myarr8)
```

**输出：**

```
In 1-D array, since element added is of float type, all the elements will be converted to float type
[ 0.  1.  2.  3.  4.  5.  6.  7.  8.  9.  10.5]
['0' '1' '2' '3' '4' '5' '6' '7' '8' '9' '10.5']
2-D array: axis is not specified. So will flattened to 1-D array
[ 0 1 2 3 4 5 10]
If I/P array is 2-D array and axis is specified, then appended array must also be 2-D array otherwise error
[[ 0 1 2]
 [ 3 4 5]
 [10 11 12]
 [13 14 15]]
appending to columns for 2-D array
[[ 0 1 2 10 11 12]
 [ 3 4 5 13 14 15]]
```

> **注意：** 前述代码包含在（程序名：`Chap3_Example3.20.py`）中。

## 从 NumPy 的 ndarray 中删除元素

从 NumPy 的 ndarray 中删除元素的能力对于动态修改数组数据至关重要，它能够实现高效的内存管理和数据操作。此功能允许根据特定条件或要求从数组中移除特定元素或整个行/列，从而促进数据清洗、过滤和预处理等任务。实际应用包括在统计分析中移除异常值或无关数据点、在信号处理中消除噪声以及在机器学习特征集中降低维度。可以使用 `delete()` 函数从 ndarray 中删除元素。

### `delete()` 函数

此函数将沿指定轴移除 ndarray 的数组元素。对于多维数组，必须指定轴，否则将使用默认值 `axis=None`。在这种情况下，数组首先被展平为 1-D 数组，然后才执行删除操作。请参考以下语法以更好地理解：

```python
mynp.delete(arr, obj, axis=None)
```

现在，我们将查看一个 `delete()` 函数的示例，该示例在代码程序名 `Chap3_Example3.21.py` 中演示如下：

```python
import numpy as mynp

# print(help(mynp.delete))

myarr1 = mynp.arange(10)
print("deleting element present at index 4")
myarr2 = mynp.delete(myarr1, 4)
print(myarr2)

print("deleting elements from indices 2 to 5")
myarr3 = mynp.delete(myarr1, mynp.s_[2:6])
print(myarr3)

myarr4 = mynp.arange(9).reshape(3, 3)
print("Since no axis is specified. So, flattening will be done for 2-D array")
myarr5 = mynp.delete(myarr4, 2)
print(myarr5)

print("axis-0 is specified. So deleting will be done for that row index")
myarr6 = mynp.delete(myarr4, 1, axis=0)
print(myarr6)

print("axis-1 is specified. So deleting will be done for that column index")
myarr7 = mynp.delete(myarr4, 1, axis=1)
print(myarr7)
```

**输出：**

```
deleting element present at index 4
[0 1 2 3 5 6 7 8 9]
deleting elements from indices 2 to 5
[0 1 6 7 8 9]
Since no axis is specified. So, flattening will be done for 2-D array
[0 1 3 4 5 6 7 8]
axis-0 is specified. So deleting will be done for that row index
[[0 1 2]
 [6 7 8]]
axis-1 is specified. So deleting will be done for that column index
[[0 2]
 [3 5]
 [6 8]]
```

> **注意：** 前述代码包含在（程序名：`Chap3_Example3.21.py`）中。

## 使用 `dot` 函数进行矩阵乘法

NumPy 中的 `dot()` 函数对于高效执行矩阵乘法至关重要，这是线性代数、信号处理和机器学习等多个领域的基本操作。与逐元素乘法（`*` 运算符）不同，`dot()` 函数计算两个数组的点积，当处理多维数组时，结果就是矩阵乘法。此函数对于解决线性方程组、在神经网络中转换数据以及执行科学计算和数据分析所需的各种矩阵运算等任务至关重要。为了执行两个可以是矩阵或向量的数组的点积，将使用 `dot` 函数进行矩阵乘法。请参考以下语法以更好地理解：

```python
mynp.dot(a, b, out=None)
```

现在，我们将查看一个 `dot()` 函数的示例，该示例在代码程序名 `Chap3_Example3.22.py` 中演示如下：

```python
import numpy as mynp

# print(help(mynp.dot))

myarr1 = mynp.arange(1, 5).reshape(2, 2)
myarr2 = mynp.arange(11, 15).reshape(2, 2)
print(myarr1)
print(myarr2)

print("using numpy function")
print(mynp.dot(myarr1, myarr2))

print("Using ndarray object")
print(myarr1.dot(myarr2))
```

**输出：**

```
[[1 2]
 [3 4]]
[[11 12]
 [13 14]]
using numpy function
[[37 40]
 [85 92]]
Using ndarray object
[[37 40]
 [85 92]]
```

> **注意：** 前述代码包含在（程序名：`Chap3_Example3.22.py`）中。

## 在 NumPy 中使用 `linalg` 模块

为了在 NumPy 中执行线性代数操作，如求矩阵的逆、幂、行列式以及解线性代数方程，我们可以使用 NumPy 中的 `linalg` 模块。请参考以下代码。

现在，我们将查看一个 NumPy 中 `linalg` 模块的示例，该示例在代码程序名 `Chap3_Example3.23.py` 中演示如下：

```python
import numpy as mynp

print("Finding matrix inverse")
myarr1 = mynp.arange(11, 15).reshape(2, 2)
print(mynp.linalg.inv(myarr1))  # only valid for square matrices

print("Finding power of a matrix with n=0")  # only valid for square matrices
print(mynp.linalg.matrix_power(myarr1, 0))

print("Finding power of a matrix with n>0")
print(mynp.linalg.matrix_power(myarr1, 2))

print("Finding power of a matrix with n<0")
print(mynp.linalg.matrix_power(myarr1, -2))  # first inverse then power

print("Finding matrix determinant")  # only valid for square matrices
print(mynp.linalg.det(myarr1))

print("Finding Solving linear algebra equations")
myarr2 = mynp.array([[1, 1], [2, 6]])
myarr3 = mynp.array([6, 24])
print(mynp.linalg.solve(myarr2, myarr3))
```

**输出：**

```
Finding matrix inverse
[[-7.   6. ]
 [ 6.5 -5.5]]
Finding power of a matrix with n=0
[[1 0]
 [0 1]]
Finding power of a matrix with n>0
[[277 300]
 [325 352]]
Finding power of a matrix with n<0
[[ 88.  -75. ]
 [-81.25 69.25]]
Finding matrix determinant
-1.9999999999999931
Finding Solving linear algebra equations
[3. 3.]
```

> **注意：** 前述代码包含在（程序名：`Chap3_Example3.23.py`）中。




注意：除了我们目前看到的 `numpy` 的所有这些应用用法之外，我们还可以使用 `numpy` 库进行一些基础统计，例如计算最小值、最大值、平均值、中位数、方差、标准差等等。它在计算数学运算（如正弦、余弦、对数函数等）方面也很有帮助。因此，根据不同的应用需求，我们可以使用这个 `numpy` 库。我们将最小值的计算留给你去探索这些概念，因为它们非常简单，并且可以直接应用于一维和二维数组。

## 结论

在本章中，我们首先介绍了 `numpy` 中的各种数组操作函数和变量，以及连接和拆分 `ndarray` 的方法。我们探索了 `numpy` 中的排序和搜索函数，读者了解了如何从 `ndarray` 中插入和删除元素。通过实际示例，我们解释了 `numpy` 中用于矩阵乘法的 `dot` 函数和用于线性代数的 `linalg` 模块的用法。在本章结束时，读者可能已经通过理解 `numpy` 数组的属性、创建方法及其在机器学习算法中的重要性和用法，对 `numpy` 数组的概念有了深刻的认识。

在下一章中，我们将介绍 `Scipy` 库，它为科学计算提供了额外的功能。它提供了广泛的数学算法和函数，用于优化、插值、线性代数、信号处理等任务。

## 要点回顾

*   `ndarray` 可以使用 `reshape`、`resize`、`flatten`、`ravel` 等函数进行操作。

*   多个数组可以使用 `concatenate`、`stack`、`vstack`、`hstack`、`dstacke` 等函数连接成一个数组。

*   对 `ndarray` 执行拆分操作允许沿着指定轴将单个 `ndarray` 分解成多个较小的数组。

*   `ndarray` 元素可以使用 `sort()` 函数进行排序，因为它会围绕数组中的指定轴对元素进行排序。

*   `numpy` 中的元素搜索可以使用 `where` 和基于条件的选择来完成。

*   元素可以使用 `insert` 和 `append` 函数插入到 `ndarray` 中。

*   元素可以使用 `delete` 函数从 `ndarray` 中删除。

*   为了执行两个数组（可以是矩阵或向量）的点积，将使用 `dot` 函数进行矩阵乘法。

*   `numpy` 中的 `linalg` 模块用于执行线性代数运算。

## 问题

1.  用一段 Python 代码片段解释 `numpy` 中所有的数组操作函数/变量。

2.  用一段 Python 代码片段解释如何将多个数组连接成一个数组。

3.  用 Python 解释 `numpy` 中数组拆分的代码片段。

4.  用一段 Python 代码片段解释 `numpy` 中 `ndarray` 的排序。

5.  用一段 Python 代码片段解释 `numpy` 中 `ndarray` 的元素搜索。

6.  用一段 Python 代码片段解释如何将元素插入到 `ndarray` 中。

7.  用一段 Python 代码片段解释如何在 `numpy` 中从 `ndarray` 中删除元素。

8.  用一段 Python 代码片段解释 `dot` 函数用于矩阵乘法的用法。

9.  用一段 Python 代码片段解释 `numpy` 中 `linalg` 模块的用法。

加入我们的书籍 Discord 空间

加入书籍的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

`https://discord.bpbonline.com`

![](img/fm1.png)

# 第四章 探索用于 Python 数据科学的 Scipy 库

## 简介

`Scipy` 是一个建立在 `NumPy` 之上的综合性科学计算库，通过提供广泛的工具扩展了其功能，用于线性代数、优化、数值积分和信号处理等任务。`SciPy` 由 Travis Oliphant、Pearu Peterson 和 Eric Jones 共同创建，它将 Python 的易用性与用 C、C++ 和 Fortran 编写的性能关键组件相结合。作为数学算法和便捷函数的集合，`Scipy` 增强了 Python 的 `NumPy` 扩展，使其成为技术和科学应用的强大工具。

要安装 `scipy`，我们可以使用 `pip` 命令：`pip install scipy`。

需要注意 `pip` 和 `pip3` 之间的区别。`pip` 指的是默认的 Python 包安装程序，根据你的系统配置，它可能与 Python 2 或 Python 3 相关联。对于 Python 2 用户，请确保通过显式使用 `pip3` 来为 Python 3 安装 `scipy` 以保证兼容性：

对于特定的版本要求，你可以使用 `pip` 指定 `SciPy` 库的版本：

```
pip install scipy==<version_number>
```

## 结构

本章将讨论以下主题：

*   `numpy` 和 `scipy` 之间的区别

*   探索 `scipy` 常量

*   `scipy` 中的优化器

*   `scipy` 中的稀疏数据和稀疏矩阵

*   `scipy` 中的图

*   `scipy` 中的空间数据

*   `scipy` 中的积分

*   `scipy` 中的插值

## 目标

在探索完本章的所有概念后，读者将首先对 `numpy` 和 `scipy` 数组之间的区别有所了解。我们的目标是探索代表物理量、数学、科学和其他有用值的 `scipy` 常量。我们还将深入探讨 `scipy` 中的优化器，讨论可用的不同优化算法，并给出一些示例，例如求方程根的示例等等。此外，我们将研究 `scipy` 中的稀疏数据和稀疏矩阵表示，以实现对大型、大部分为空的矩阵的高效存储和操作。`scipy` 中的七种不同稀疏矩阵类型将得到充分探讨。我们将了解 `scipy` 中的图，该模块提供了许多函数来有效地分析和处理稀疏图。使用 `scipy` 进行空间数据分析使我们能够处理地理和几何数据。本章涵盖了 `scipy` 中的积分技术，这些技术对于函数的数值积分很有用。我们将探讨单积分和多重积分的示例。最后，我们将深入探讨 `scipy` 中的插值方法，它能够估计已知数据点之间的值。我们将探索一维插值、样条插值以及使用径向基函数的插值等示例。我们将在不同地方使用 `scipy` 库的别名 `myscpy` 及其模块。

## numpy 和 scipy 之间的区别

请参考下表了解区别：

| 序号 | 用途 | Numpy | Scipy |
| --- | --- | --- | --- |
| 1 | 包含内容 | 基本操作和数组数据。 | 数值代码。 |
| 2 | 功能 | 专注于高效地进行数组操作，包括排序、索引、形状操作等。 | 包括数组之外的功能，如统计、数值积分、信号处理等。 |
| 3 | 模块 | 它是一个独立的包。 | 它建立在 `numpy` 之上，提供额外的科学计算功能。 |
| 4 | 与其他库的集成 | 作为 `scipy`、`pandas`、`matplotlib` 等科学计算库的基础。 | 这里提供了用于科学计算和数据分析的综合生态系统。 |

表 4.1：描述 `numpy` 和 `scipy` 区别的表格

## 探索 scipy 常量

`scipy.constants` 模块以国际单位制（SI）提供数学和物理常量。这些参数可以在数据科学的各种模拟和计算中使用，因为它提供了许多内置的科学常量。在下面提到的代码程序名：`Chap4_Example4.1.py` 中，我们展示了一个数学和物理常量。




# `scipy.constants` 模块中的单位

`import scipy.constants as myscpy`

```python
print(myscpy.c)  # 显示光速：物理常数
print(myscpy.pi)  # 显示圆周率的值：数学常数
```

输出：

```
299792458.0
3.141592653589793
```

注意：此处引用的代码为（程序名：`Chap4_Example4.1.py`）。

在《Programming Techniques using Python》一书中，我们详细解释了 `dir` 函数，它返回对象的有效属性列表。使用 `dir` 函数查看常量模块的所有单位列表，可在程序名：`Chap4_Example4.2.py` 中看到，如下所示：

```python
import scipy.constants as myscpy
print(dir(myscpy))
```

输出：

```
['Avogadro', 'Boltzmann', 'Btu', 'Btu_IT', 'Btu_th', 'ConstantWarning', 'G', 'Julian_year', 'N_A', 'Planck', 'R', 'Rydberg', 'Stefan_Boltzmann', 'Wien', '__all__', '__builtins__', '__cached__', '__doc__', '__file__', '__loader__', '__name__', '__package__', '__path__', '__spec__', '_codata', '_constants', '_obsolete_constants', 'acre', 'alpha', 'angstrom', 'arcmin', 'arcminute', 'arcsec', 'arcsecond', 'astronomical_unit', 'atm', 'atmosphere', 'atomic_mass', 'atto', 'au', 'bar', 'barrel', 'bbl', 'blob', 'c', 'calorie', 'calorie_IT', 'calorie_th', 'carat', 'centi', 'codata', 'constants', 'convert_temperature', 'day', 'deci', 'degree', 'degree_Fahrenheit', 'deka', 'dyn', 'dyne', 'e', 'eV', 'electron_mass', 'electron_volt', 'elementary_charge', 'epsilon_0', 'erg', 'exa', 'exbi', 'femto', 'fermi', 'find', 'fine_structure', 'fluid_ounce', 'fluid_ounce_US', 'fluid_ounce_imp', 'foot', 'g', 'gallon', 'gallon_US', 'gallon_imp', 'gas_constant', 'gibi', 'giga', 'golden', 'golden_ratio', 'grain', 'gram', 'gravitational_constant', 'h', 'hbar', 'hectare', 'hecto', 'horsepower', 'hour', 'hp', 'inch', 'k', 'kgf', 'kibi', 'kilo', 'kilogram_force', 'kmh', 'knot', 'lambda2nu', 'lb', 'lbf', 'light_year', 'liter', 'litre', 'long_ton', 'm_e', 'm_n', 'm_p', 'm_u', 'mach', 'mebi', 'mega', 'metric_ton', 'micro', 'micron', 'mil', 'mile', 'milli', 'minute', 'mmHg', 'mph', 'mu_0', 'nano', 'nautical_mile', 'neutron_mass', 'nu2lambda', 'ounce', 'oz', 'parsec', 'pebi', 'peta', 'physical_constants', 'pi', 'pico', 'point', 'pound', 'pound_force', 'precision', 'proton_mass', 'psi', 'pt', 'quecto', 'quetta', 'ronna', 'ronto', 'short_ton', 'sigma', 'slinch', 'slug', 'speed_of_light', 'speed_of_sound', 'stone', 'survey_foot', 'survey_mile', 'tebi', 'tera', 'test', 'ton_TNT', 'torr', 'troy_ounce', 'troy_pound', 'u', 'unit', 'value', 'week', 'yard', 'year', 'yobi', 'yocto', 'yotta', 'zebi', 'zepto', 'zero_Celsius', 'zetta']
```

注意：此处引用的代码为（程序名：`Chap4_Example4.2.py`）。

我们将查看这些单位在各类别中的位置，如下所示：

## 公制单位

单位包括 `yotta`、`zetta`、`exa`、`peta`、`tera`、`giga`、`mega`、`kilo`、`hecta`、`deca`、`deci`、`centi`、`milli`、`micro`、`nano`、`pico`、`femto`、`atto` 和 `zepto`。这些是我们在九年级物理中学习的公制函数。返回的指定单位是米，程序名：`Chap4_Example4.3.py` 展示了公制单位，如下所示：

```python
import scipy.constants as myscpy
print(myscpy.yotta)  # +1e24
print(myscpy.zetta)  # +1e21
print(myscpy.atto)   # -1e18
print(myscpy.zepto)  # -1e21
```

输出：

```
1e+24
1e+21
1e-18
1e-21
```

注意：此处引用的代码为（程序名：`Chap4_Example4.3.py`）。

## 力

返回的指定单位是牛顿，程序名：`Chap4_Example4.4.py` 展示了力单位，如下所示：

```python
import scipy.constants as myscpy
print(myscpy.dyne)
print(myscpy.kgf)
```

输出：

```
1e-05
9.80665
```

注意：此处引用的代码为（程序名：`Chap4_Example4.4.py`）。

## 二进制单位

返回的指定单位是字节，如果返回 `kibi`，则值为 1024 字节。请参考以下程序名：`Chap4_Example4.5.py` 中的代码，它描绘了不同的二进制单位：

```python
import scipy.constants as myscpy
print(myscpy.kibi)  # 1024
print(myscpy.mebi)  # 1024*1024
print(myscpy.zebi)  # (1024*1024)*(1024*1024)*(1024*1024)*1024
print(myscpy.yobi)  # (1024*1024)*(1024*1024)*(1024*1024)*(1024*1024)
```

输出：

```
1024
1048576
1180591620717411303424
1208925819614629174706176
```

注意：此处引用的代码为（程序名：`Chap4_Example4.5.py`）。

## 角度

返回的指定单位是弧度。请参考以下程序名：`Chap4_Example4.6.py` 中的代码，它描绘了不同的角度单位：

```python
import scipy.constants as myscpy
print(myscpy.degree)
print(myscpy.arcmin)
print(myscpy.arcsec)
```

输出：

```
0.017453292519943295
0.0002908882086657216
4.84813681109536e-06
```

注意：此处引用的代码为（程序名：`Chap4_Example4.6.py`）。

## 质量

返回的指定单位是千克，例如 `gram` 返回的值为 0.001 千克。请参考以下程序名：`Chap4_Example4.7.py` 中的代码，它描绘了不同的质量单位：

```python
import scipy.constants as myscpy
print(myscpy.gram)
print(myscpy.pound)
print(myscpy.carat)
print(myscpy.atomic_mass)
```

输出：

```
0.001
0.45359236999999997
0.0002
1.6605390666e-27
```

注意：此处引用的代码为（程序名：`Chap4_Example4.7.py`）。

## 时间

返回的指定单位是秒。请参考以下程序名：`Chap4_Example4.8.py` 中的代码，它描绘了不同的时间单位：

```python
import scipy.constants as myscpy
print(myscpy.minute)
print(myscpy.hour)
print(myscpy.day)
```

输出：

```
60.0
3600.0
86400.0
```

注意：此处引用的代码为（程序名：`Chap4_Example4.8.py`）。

## 压力

返回的指定单位是帕斯卡。请参考以下程序名：`Chap4_Example4.9.py` 中的代码，它描绘了不同的压力单位。

```python
import scipy.constants as myscpy
print(myscpy.atm)
print(myscpy.bar)
print(myscpy.psi)
```

输出：

```
101325.0
100000.0
6894.757293168361
```

注意：此处引用的代码为（程序名：`Chap4_Example4.9.py`）。

## 长度

返回的指定单位是米。请参考以下程序名：`Chap4_Example4.10.py` 中的代码，它揭示了不同的长度单位：

```python
import scipy.constants as myscpy
print(myscpy.foot)
print(myscpy.mile)
print(myscpy.light_year)
```

输出：

```
0.30479999999999996
1609.3439999999998
9460730472580800.0
```

注意：此处引用的代码为（程序名：`Chap4_Example4.10.py`）。

## 体积

返回的指定单位是立方米。请参考以下程序名：`Chap4_Example4.11.py` 中的代码，它揭示了不同的体积单位：

```python
import scipy.constants as myscpy
print(myscpy.liter)
print(myscpy.gallon)
print(myscpy.barrel)
```

输出：

```
0.001
0.0037854117839999997
0.15898729492799998
```

注意：此处引用的代码为（程序名：`Chap4_Example4.11.py`）。

## 速度

返回的指定单位是米每秒。请参考以下程序名：`Chap4_Example4.12.py` 中的代码，它揭示了不同的速度单位：

```python
import scipy.constants as myscpy
print(myscpy.kmh)
print(myscpy.mph)
print(myscpy.speed_of_sound)
```

输出：

```
0.2777777777777778
0.44703999999999994
340.5
```

注意：此处引用的代码为（程序名：`Chap4_Example4.12.py`）。

## 温度

返回的指定单位是开尔文。请参考以下程序名：`Chap4_Example4.13.py` 中的代码，它揭示了不同的温度单位：

```python
import scipy.constants as myscpy
print(myscpy.zero_Celsius)
print(myscpy.degree_Fahrenheit)
```

输出：

```
273.15
0.5555555555555556
```

注意：此处引用的代码为（程序名：`Chap4_Example4.13.py`）。

## 能量

返回的指定单位是焦耳。请参考以下程序名：`Chap4_Example4.14.py` 中的代码，它揭示了不同的能量单位：

```python
import scipy.constants as myscpy
```




## 功率

返回的指定单位是`瓦特`。请参考以下代码程序名称：`Chap4_Example4.15.py`，其中展示了不同的功率单位：

```python
import scipy.constants as myscpy

print(myscpy.hp)

print(myscpy.horsepower)
```

输出：

```
745.6998715822701

745.6998715822701
```

注意：此处引用的代码程序名称为（`Chap4_Example4.15.py`）。

## 面积

返回的指定单位是平方米。请参考以下代码程序名称：`Chap4_Example4.16.py`，其中展示了不同的面积单位：

```python
import scipy.constants as myscpy

print(myscpy.hectare)

print(myscpy.acre)
```

输出：

```
10000.0

4046.8564223999992
```

注意：此处引用的代码程序名称为（`Chap4_Example4.16.py`）。

## scipy 中的优化器

通过`scipy.optimize`子包，`scipy`提供了多种优化技术。它提供了一套`scipy`定义的程序，用于确定方程的根或函数的最小值。所有机器学习算法都简单地涉及使用可用数据来最小化一个复杂的方程。`scipy`中常用的优化器如下所述：

*   全局优化例程是`anneal()`、`basinhopping()`和`brute-force`。

*   可以使用多种技术（如 Broyden–Fletcher–Goldfarb–Shanno (BFGS)、Nelders-Mead 单纯形法、牛顿共轭梯度法和约束线性近似优化 (COBLYA)）来最小化带约束和不带约束的多元标量函数`minimize()`。

*   最小二乘最小化技术是`leastsq()`和`curve_fit()`。

*   标量单变量函数最小化器是求根函数`newton()`和`minimizer_scalar()`。

语法如下所示：

```python
myscpy.optimize.root(fun, x0, args=(), method='hybr', jac=None, tol=None, callback=None, options=None)
```

我们将在以下代码程序名称：`Chap4_Example4.17.py`中讨论一个使用`scipy`求方程根的示例：

```python
# 求方程的根：x + cos(x)

import scipy as myscpy

from math import cos

#print(help(myscpy.optimize.root))

def myeq_func(x):

    return 2*x + cos(x)

myrootvar = myscpy.optimize.root(myeq_func,1) # 参数为函数和初始猜测值

print(myrootvar.x)

print('-'*50)

print(myrootvar) # 关于整个根的信息
```

输出：

```
[-0.45018361]

--------------------------------------------------

message: The solution converged.

success: True

status: 1

fun: [-3.109e-15]

x: [-4.502e-01]

nfev: 9

fjac: [[-1.000e+00]]

r: [-2.435e+00]

qtf: [-2.970e-09]
```

注意：此处引用的代码程序名称为（`Chap4_Example4.17.py`）。

代码的解释如下所述：

*   `myeq_func`函数定义了一个参数`x`。

*   在函数内部，计算并返回`2*x + cos(x)`的值。

*   `root`函数以`myeq_func`作为第一个参数，`1`作为初始猜测值。该函数返回一个包含有关解的信息的对象。

*   求根过程的结果存储在变量`myrootvar`中。

*   显示`myrootvar.x`的值，它代表函数的根。返回对象的属性`x`包含实际的解。

*   显示整个`myrootvar`对象，提供有关根和求根过程的信息。

注意：为优化过程提供的初始值称为初始猜测值。

此外，我们将学习最小化表示曲线的函数，该曲线完美地定义了高点（极大值）和低点（极小值）。在整个曲线中，最高点称为全局极大值，最低点称为全局极小值。为了最小化函数，我们将使用`scipy.optimize.minimize`函数，其中有用的参数是`fun`（表示方程的函数）、`x0`（根的初始猜测值）、`method`，其合法值为 BFGS。请参考以下全称以更好地理解：

*   CG：共轭梯度

*   L-BFGS-B：带边界约束的有限内存 Broyden–Fletcher–Goldfarb–Shanno

*   Newton-CG：牛顿-共轭梯度

*   TNC：截断牛顿法

*   SLSQP：序列最小二乘规划

*   COBYLA：约束线性近似优化

`callback`是每次优化迭代后的函数。其语法如下所示：

```python
myscpy.optimize.minimize (fun, x0, args=(), method=None, jac=None, hess=None, hessp=None, bounds=None, constraints=(), tol=None, callback=None, options=None)
```

让我们直接查看一个示例以更清晰地理解。我们将查看代码程序名称：`Chap4_Example4.18.py`，它展示了如何使用 BFGS 最小化函数`x**2 + 3*x + 5`：

```python
import scipy as myscpy

#print(help(myscpy.optimize.minimize))

def myfunc_eqn(x):

    return x**2 + 3*x + 5

myvarmin = myscpy.optimize.minimize(myfunc_eqn, 0, method='BFGS')

print(myvarmin)
```

输出：

```
message: Optimization terminated successfully.

success: True

status: 0

fun: 2.75

x: [-1.500e+00]

nit: 2

jac: [ 0.000e+00]

hess_inv: [[ 5.000e-01]]

nfev: 6

njev: 3
```

注意：此处引用的代码程序名称为（`Chap4_Example4.18.py`）。

这里，代码定义了一个名为`myfunc_eqn`的函数，它接受一个变量`x`并返回一个二次方程的值。然后，它使用`scipy`库中`optimize`模块的`minimize`函数来找到该二次方程的最小值。使用的优化方法是 BFGS，最小值的初始猜测值设置为零。优化的结果存储在变量`myvarmin`中，并最终显示在屏幕上。

请记住，`fun`是目标函数值，`jac`是雅可比矩阵，`message`是终止原因消息。`nfev`和`njev`是雅可比矩阵，它是目标函数的评估次数，`nit`是迭代次数，`status`和`success`是终止和退出状态，最后，`x`是优化解。

让我们查看以下展示优化问题的示例：

考虑目标函数：`min x1**2 + 3*x1*x2`

约束条件：

`x1**3 + 2*x1*x2 = 200`

`x1**2 + 2*x1*x2 >= 50`

`-200 <= x1, x2 <= 200`

使用 SLSQP 方法最小化该函数。使用初始`x0`为`[1,1]`。请参考以下代码程序名称：`Chap4_Example4.19.py`，了解如何使用 SLSQP 方法最小化函数：

```python
import scipy as myscpy

# 定义目标函数

def myobjective(myvar):

    return myvar[0]**2 + 3*myvar[0]*myvar[1]

# 定义约束条件

def myconstraint1(myvar):

    return myvar[0]**3 + 2*myvar[0]*myvar[1] - 200

def myconstraint2(myvar):

    return myvar[0]**2 + 2*myvar[0]*myvar[1] - 50

# 定义边界

mybounds = [(-200, 200), (-200, 200)]

# 定义约束字典

myconstraints = [{'type': 'eq', 'fun': myconstraint1},

                 {'type': 'ineq', 'fun': myconstraint2}]

# 初始猜测值

x0 = [1, 1]

# 使用 SLSQP 方法最小化目标函数

myresult = myscpy.optimize.minimize(myobjective, x0, method='SLSQP', bounds=mybounds, constraints=myconstraints)

# 打印优化结果

print(myresult)
```

输出：

```
message: Optimization terminated successfully

success: True

status: 0

fun: 58.93456942250782

x: [ 5.668e+00 1.576e+00]

nit: 6

jac: [ 1.607e+01 1.701e+01]

nfev: 19

njev: 6
```

注意：此处引用的代码程序名称为（`Chap4_Example4.19.py`）。

代码的解释如下所述：

*   目标函数定义为`myobjective(myvar)`，它接受一个向量`myvar`作为输入，并返回函数`myvar[0]**2 + 3* myvar[0]* myvar[1]`的值。该函数表示它应该被最小化。





## 约束与边界定义

*   定义了两个约束函数：`myconstraint1(myvar)` 和 `myconstraint2(myvar)`。`myconstraint1(myvar)` 表示约束 `myvar[0]**3 + 2*myvar[0]*myvar[1] - 200 = 0`，而 `myconstraint2(myvar)` 表示约束 `myvar[0]**2 + 2*myvar[0]*myvar[1] - 50 ≥ 0`。这些函数定义了变量 `myvar` 必须满足的约束条件。

*   变量 `x` 的边界定义为 `mybounds = [(-200, 200), (-200, 200)]`，这意味着 `x[0]` 和 `x[1]` 的取值范围在 -200 到 200 之间。这些边界限制了优化的搜索空间。

*   约束条件被定义为 `myconstraints` 变量中的一个字典列表。

*   第一个约束是等式约束（`'type': 'eq'`），由函数 `myconstraint1(x)` 定义。

*   第二个约束是不等式约束（`'type': 'ineq'`），由函数 `myconstraint2(x)` 定义。这些约束限制了优化的可行区域。

*   优化的初始猜测值设置为 `x0 = [1, 1]`。这是优化算法开始搜索的起点。

*   优化使用 `scipy` 库中的 `minimize` 函数执行。目标函数、初始猜测值、方法 `SLSQP`、边界和约束作为参数传递给 `minimize` 函数。

*   优化结果存储在 `myresult` 变量中。

*   最后，使用 `print(myresult)` 显示优化结果。这将显示变量 `x` 的优化值和目标函数的最小值。

## scipy 中的稀疏数据与稀疏矩阵

不携带信息的未使用元素被称为稀疏数据。我们可以理解每个数据集都会有未使用的数据，这会给我们带来麻烦，并阻碍机器学习算法的流程。观察给定的稀疏数据数组 `[11,0,0,0,0,12,0,0,0,13,0,0,0]`。其中，有效值是 11、12 和 13。因此，包含大量零值的数据集就是稀疏数据。在稠密数组中，大多数值是非零的，这意味着它们包含一些信息。

为了提供处理稀疏数据的函数，`scipy` 有一个名为 `scipy.sparse` 的模块。`scipy` 中的稀疏矩阵类型将在下一节中介绍。

### 块稀疏行矩阵

`scipy` 中的块稀疏行（BSR）矩阵格式旨在快速有效地处理具有块结构的稀疏矩阵。它用于有效地存储和处理块结构矩阵，其中每个块代表一个稠密子矩阵。参考以下语法：

`scipy.sparse.bsr_matrix(arg1, shape=None, dtype=None, copy=False, blocksize=None)`

以下代码程序名为 `Chap4_Example4.20.py`，用于理解 BSR 矩阵，演示如下：

```python
import numpy as mynp
import scipy.sparse as myscpy

# 创建一个稠密矩阵
mydense_matrix = mynp.array([[11, 12, 0, 0],
                             [13, 14, 15, 0],
                             [0, 16, 71, 18],
                             [0, 0, 19, 100]])

# 将稠密矩阵转换为 BSR 格式
mybsr_matrix = myscpy.bsr_matrix(mydense_matrix, blocksize=(2, 2))
print(mybsr_matrix)
```

输出：

```
(0, 0)	11
(0, 1)	12
(1, 0)	13
(1, 1)	14
(0, 2)	0
(0, 3)	0
(1, 2)	15
(1, 3)	0
(2, 0)	0
(2, 1)	16
(3, 0)	0
(3, 1)	0
(2, 2)	71
(2, 3)	18
(3, 2)	19
(3, 3)	100
```

注意：此处引用的代码为（程序名：`Chap4_Example4.20.py`）。只需输入 `print(help(scipy.sparse.bsr_matrix))` 即可获取有关所用参数的更多信息。

### 坐标列表矩阵

当矩阵中只有少部分元素是非零的，并且它们的位置已知时，可以使用坐标列表矩阵（COO）来有效地存储和处理稀疏矩阵。对于只存储非零值及其行和列索引的稀疏矩阵，COO 列表矩阵经常被使用。参考以下语法以更好地理解：

`scipy.sparse.coo_matrix(arg1, shape=None, dtype=None, copy=False)`

以下代码程序名为 `Chap4_Example4.21.py`，用于理解 COO 列表矩阵，演示如下：

```python
import numpy as mynp
import scipy.sparse as myscpy

myrows = mynp.array([0, 0, 0, 1, 1, 1])
mycols = mynp.array([0, 1, 2, 0, 1, 2])
mydata = mynp.array([11, 12, 13, 14, 15, 16])

mymatrix = myscpy.coo_matrix((mydata, (myrows, mycols)))
print(mymatrix)
```

输出：

```
(0, 0)	11
(0, 1)	12
(0, 2)	13
(1, 0)	14
(1, 1)	15
(1, 2)	16
```

注意：此处引用的代码为（程序名：`Chap4_Example4.21.py`）。

### 压缩稀疏列矩阵

`scipy` 中的压缩稀疏列（CSC）矩阵是一种以列优先格式存储的稀疏矩阵。这意味着矩阵的列在内存中连续存储，而非零元素的行索引存储在一个单独的数组中。由于 CSC 格式在列操作（如矩阵乘法和向量-矩阵乘法）方面效率很高，因此被广泛用于稀疏矩阵。参考以下语法以更好地理解：

`scipy.sparse.csc_matrix(arg1, shape=None, dtype=None, copy=False)`

以下代码程序名为 `Chap4_Example4.22.py`，用于理解 CSC 矩阵，演示如下：

```python
import scipy.sparse as myscpy

# 创建一个 3x3 的 CSC 矩阵
mydata = [11, 12, 13, 14, 15, 16] # 按列顺序排列的非零值
myrow_indices = [0, 1, 2, 0, 1, 2] # 非零值的行索引
mycol_pointers = [0, 2, 4, 6] # 列起始位置的索引指针

mycsc_matrix = myscpy.csc_matrix((mydata, myrow_indices, mycol_pointers), shape=(3, 3))
print(mycsc_matrix)
```

输出：

```
(0, 0)	11
(1, 0)	12
(2, 1)	13
(0, 1)	14
(1, 2)	15
(2, 2)	16
```

注意：此处引用的代码为（程序名：`Chap4_Example4.22.py`）。

### 压缩稀疏行矩阵

SciPy 压缩稀疏行（CSR）矩阵的非零元素存储在三个不同的数组中：`data`、`indices` 和 `indptr`。矩阵的非零值按行优先顺序包含在 `data` 数组中。每个非零值的列索引存储在 `indices` 数组中。`indptr` 数组指示 `indices` 和 `data` 数组中行的起始和结束索引。参考以下语法以更好地理解：

`scipy.sparse.csr_matrix(arg1, shape=None, dtype=None, copy=False)`

以下代码程序名为 `Chap4_Example4.23.py`，用于理解 CSR 矩阵，演示如下：

```python
import numpy as mynp
import scipy.sparse as myscpy

# print(help(myscpy.csr_matrix))

myarray = mynp.array([0,0,1,0,0,2,0,3,0])
print(myscpy.csr_matrix(myarray))
print('-'*50)

myarray2 = mynp.array([[0,0,1],[0,0,2],[0,3,0]])
print('Viewing non-zero items using data property')
print(myscpy.csr_matrix(myarray2).data)
print('-'*50)

print('Counting non-zero items using count_nonzero method')
print(myscpy.csr_matrix(myarray2).count_nonzero())
print('-'*50)

print('Eliminating zero items using eliminate_zeros method')
myvar = myscpy.csr_matrix(myarray2)
myvar.eliminate_zeros()
print(myvar)
```

输出：

```
(0, 2)	1
(0, 5)	2
(0, 7)	3
--------------------------------------------------
Viewing non-zero items using data property
[1 2 3]
--------------------------------------------------
Counting non-zero items using count_nonzero method
3
--------------------------------------------------
Eliminating zero items using eliminate_zeros method
(0, 2)	1
(1, 2)	2
(2, 1)	3
```

注意：此处引用的代码为（程序名：`Chap4_Example4.23.py`）。

### 对角稀疏矩阵

`scipy` 中的对角（DIA）稀疏矩阵格式用于存储具有大量零值成员且非零分量仅出现在对角线上的矩阵。对于对角矩阵，这种格式非常有益。参考以下语法以更好地理解：




# scipy.sparse 稀疏矩阵与图算法

## 对角线稀疏矩阵 (DIA)

`scipy.sparse.dia_matrix(arg1, shape=None, dtype=None, copy=False)`

以下代码（程序名：`Chap4_Example4.24.py`）用于理解 DIA 稀疏矩阵：

```python
import scipy.sparse as myscpy

# Create a diagonal matrix

mydiagonal_values = [11, 12, 13, 14]

mydiagonal_offsets = [0] # The diagonal is at offset 0

mydia_matrix = myscpy.dia_matrix((mydiagonal_values, mydiagonal_offsets), shape=(4, 4))

print(mydia_matrix)
```

输出：

```
(0, 0) 11

(1, 1) 12

(2, 2) 13

(3, 3) 14
```

注意：此处引用的代码为（程序名：`Chap4_Example4.24.py`）。

## 字典键稀疏矩阵 (DOK)

字典键稀疏矩阵

库中的一种稀疏矩阵表示是字典键（DOK），其中非零值元素存储在字典中。它使用字典数据结构实现，其中键对应行和列索引，值表示相应的元素值。请参考以下语法以更好地理解：

`scipy.sparse.dok_matrix(arg1, shape=None, dtype=None, copy=False)`

以下代码（程序名：`Chap4_Example4.25.py`）用于理解 DOK 矩阵：

```python
import numpy as mynp

import scipy.sparse as myscpy

# Create an empty DOK matrix with shape (3, 3)

mymatrix = myscpy.dok_matrix((3, 3), dtype=mynp.float32)

# Set some non-zero elements

mymatrix[0, 1] = 12.5

mymatrix[1, 2] = 11.3

mymatrix[2, 0] = 14.7

# elements access

print(mymatrix)

# Converting DOK matrix to a dense matrix

mydense_matrix = mymatrix.toarray()

print(mydense_matrix)
```

输出：

```
(0, 1) 12.5

(1, 2) 11.3

(2, 0) 14.7

[[ 0.  12.5 0\. ]

 [ 0.  0.  11.3]

 [14.7 0.  0\. ]]
```

注意：此处引用的代码为（程序名：`Chap4_Example4.25.py`）。

## 基于行的链表稀疏矩阵 (LIL)

基于行的链表稀疏矩阵

scipy 包中的另一种稀疏矩阵表示是基于行的链表（LIL）稀疏矩阵，它使用链表实现，旨在进行高效的行操作。LIL 矩阵在矩阵增量构建时特别有用，因为它们使元素插入和删除变得快速而简单。请参考以下语法以更好地理解：

`scipy.sparse.lil_matrix(arg1, shape=None, dtype=None, copy=False)`

以下代码（程序名：`Chap4_Example4.26.py`）用于理解基于行的 LIL 矩阵：

```python
import numpy as mynp

import scipy.sparse as myscpy

# Create an empty LIL matrix with shape (3, 3)

mymatrix = myscpy.lil_matrix((3, 3), dtype=mynp.float32)

# Set some non-zero elements

mymatrix[0, 1] = 12.5

mymatrix[1, 2] = 11.3

mymatrix[2, 0] = 14.7

# elements access

print(mymatrix[0, 1]) # Output: 2.5

# Converting LIL matrix to a dense matrix

mydense_matrix = mymatrix.toarray()

print(mydense_matrix)
```

输出：

```
12.5

[[ 0.  12.5 0\. ]

 [ 0.  0.  11.3]

 [14.7 0.  0\. ]]
```

注意：此处引用的代码为（程序名：`Chap4_Example4.26.py`）。

## scipy 中的图

scipy 中的图

在 scipy 中，`scipy.sparse` 模块提供了处理稀疏矩阵的工具，包括稀疏矩阵中的图表示。该模块提供了几种可以有效描述图的稀疏矩阵格式。scipy 中的 `scipy.sparse.csgraph` 模块使得处理稀疏图并对其进行操作成为可能。它包含用于连通性、图中最短路径以及其他操作的公式。该模块提供了多个函数来有效分析和处理稀疏图。

## 邻接矩阵

邻接矩阵

图中节点之间的链接或关系由 scipy 邻接矩阵表示，这是一个方阵。通常，图中的每个节点由矩阵中的一行和一列表示。矩阵中的值指示两个节点之间是否存在边或连接。考虑以下包含元素 A、B 和 C 的图：

![](img/Figure_4.1.png)

图 4.1：邻接矩阵图

接下来，我们将看到一些处理这些邻接矩阵的重要方法。

### connected_components 方法

connected_components 方法

可以使用 scipy 的 `connected_components` 方法来查找图中连通分量的数量。它接受图的稀疏矩阵表示作为输入并输出。连通分量的数量以及一个数组为每个节点提供一个指示其分量的唯一标签。请参考以下语法以更好地理解：

```python
myscpy.csgraph.connected_components(csgraph, directed=True, connection='weak',

return_labels=True)
```

### Dijkstra 方法

Dijkstra 方法

Dijkstra 方法用于查找从单个源节点到图中所有其他节点的最短路径。请参考以下语法以更好地理解：

```python
myscpy.csgraph.dijkstra(csgraph, directed=True, indices=None, return_predecessors=False,

unweighted=False, limit=np.inf, min_only=False)
```

### Floyd_Warshall 方法

Floyd_Warshall 方法

Floyd-Warshall 方法将用于发现图中所有节点对之间的最短路径。请参考以下语法以更好地理解：

```python
myscpy.csgraph.floyd_warshall(csgraph, directed=True, return_predecessors=False,

unweighted=False, overwrite=False)
```

以下代码（程序名：`Chap4_Example4.27.py`）用于理解邻接矩阵：

```python
import scipy.sparse as myscpy

import numpy as mynp

myarr = mynp.array([

    [0, 1, 0],

    [1, 0, 2],

    [0, 2, 0]

])

mynewarr = myscpy.csr_matrix(myarr)# numpy array conversion into a CSR matrix

print("Usage of connected_components method")

# type print(help(myscpy.csgraph.connected_components))

print(myscpy.csgraph.connected_components(mynewarr))# to determine the number of connected components in the CSR matrix

print('-'*50)

print("Usage of Dijkstra method")

# to find the shortest path from a given starting node (index 0)

# to all other nodes in a graph represented by the mynewarr array.

# here The return_predecessors parameter is set to True, which means

# that the algorithm will also return the predecessor nodes for each node in the shortest path

print(myscpy.csgraph.dijkstra(mynewarr, return_predecessors=True, indices=0))

print('-'*50)

# to discover the shortest path between all pair of nodes

# in a graph represented by the mynewarr array.

print("Usage of Floyd_Warshall method")

print(myscpy.csgraph.floyd_warshall(mynewarr, return_predecessors=True))
```

输出：

```
Usage of connected_components method

(1, array([0, 0, 0]))

--------------------------------------------------

Usage of Dijkstra method

(array([0., 1., 3.]), array([-9999, 0, 1]))

--------------------------------------------------

Usage of Floyd_Warshall method

(array([[0., 1., 3.],

       [1., 0., 2.],

       [3., 2., 0.]]), array([[-9999, 0, 1],

       [ 1, -9999, 1],

       [ 1, 2, -9999]]))
```

注意：此处引用的代码为（程序名：`Chap4_Example4.27.py`）。

还有其他方法，如 `belliman_ford`，它将通过处理负权重来发现所有元素对之间的最短路径，`breadth_first_order` 和 `depth_first_order` 留待您探索。

## scipy 中的空间数据

scipy 中的空间数据



在 scipy 中，具有空间或地理成分的数据被称为空间数据。通常，它传达了关于物理位置或不同对象或事件之间空间关系的详细信息。为了处理空间数据，scipy 提供了多个模块和函数，包括`scipy.spatial`和`scipy.spatial.distance`模块。它们提供了最近邻搜索、空间索引、空间距离计算、空间数据结构等功能。它们经常被应用于空间分析、图像处理、计算机视觉和地理信息系统（GIS）的应用中。scipy 中的空间数据示例包括坐标、几何形状、距离、地理关系以及与特定位置或区域相关的属性。让我们查看一些处理空间数据的函数。

## 三角剖分函数

在 scipy 中，三角剖分是指从一组点或顶点构建三角网格的过程。它经常被用于数据可视化和计算几何。多边形三角剖分是将一个多边形分割成多个三角形，以便可以计算其面积。

当你用点进行三角剖分时，你从表面构建三角形，其中给定的每个点都位于至少一个三角形的顶点上。

`scipy.spatial`模块在 scipy 环境中提供了三角剖分功能。用于创建德劳内三角剖分的`scipy.spatial.Delaunay`类是一种特定类型的三角剖分，其中网格中没有任何点位于任何三角形的外接圆内。

以下代码程序名称：`Chap4_Example4.28.py`，用于理解德劳内三角剖分算法，演示如下：

```python
import numpy as mynp
import scipy.spatial as myscpy
import matplotlib.pyplot as myplt

myarray = mynp.array([[2,5],[3,5],[3,3],[2,2],[4,1]])
myvar_simplices = myscpy.Delaunay(myarray).simplices
myxcoordinate = myarray[:, 0]
myycoordinate = myarray[:, 1]

myplt.triplot(myxcoordinate, myycoordinate, myvar_simplices)
myplt.scatter(myxcoordinate, myycoordinate, color='b')
myplt.show()
```

输出：

![](img/Figure_4.2.png)

图 4.2：`Chap4_Example4.28.py`的输出

注意：此处引用的代码提及为（程序名称：`Chap4_Example4.28.py`）。

让我们通过一些步骤来理解代码：

1.  上述代码使用德劳内三角剖分算法生成一组点的绘图。
2.  首先，使用`numpy`库创建一个点数组。
3.  然后，使用`scipy`库中的`Delaunay`函数计算构成点德劳内三角剖分的单纯形（三角形）。
4.  从数组中提取点的 x 和 y 坐标。
5.  使用`matplotlib`库中的`triplot`函数绘制三角剖分，输入为 x 和 y 坐标以及单纯形。
6.  最后，使用`scatter`函数将原始点绘制为蓝色点。生成的图显示了点的德劳内三角剖分，并叠加了原始点。

如果需求是找到覆盖所有给定点的最小多边形，那么我们需要使用`ConvexHull`方法。以下代码程序名称：`Chap4_Example4.29.py`，用于理解`ConvexHull`方法，演示如下：

```python
import numpy as mynp
import scipy.spatial as myscpy
import matplotlib.pyplot as myplt

myarray = mynp.array([[3, 5],[4, 5],[4, 1],[3, 3],[5, 2],[2, 3],
                      [6, 1],[4, 2],[2, 3],[1, 3]])
myvar_simplices = myscpy.ConvexHull(myarray).simplices
myxcoordinate = myarray[:, 0]
myycoordinate = myarray[:, 1]

myplt.scatter(myxcoordinate, myycoordinate, color='b')
for mypoints in myvar_simplices:
    myplt.plot(myarray[mypoints,0], myarray[mypoints,1], 'g-')
myplt.show()
```

输出：

![](img/Figure_4.3.png)

图 4.3：`Chap4_Example4.29.py`的输出

注意：此处引用的代码提及为（程序名称：`Chap4_Example4.29.py`）。

参考以下代码解释：

*   `myarray`被定义为一个`numpy`数组，包含二维空间中的一组点。
*   `myvar_simplices`被赋值为使用`scipy.spatial`模块中的`ConvexHull`函数从`myarray`计算出的单纯形（构成凸包的点的索引）。
*   `myxcoordinate`被赋值为`myarray`中所有点的 x 坐标。
*   `myycoordinate`被赋值为`myarray`中所有点的 y 坐标。
*   使用`myxcoordinate`作为 x 坐标，`myycoordinate`作为 y 坐标创建散点图，点颜色为蓝色。
*   使用循环遍历`myvar_simplices`中的每个单纯形。
*   对于每个单纯形，使用`myarray`中对应于单纯形索引的点的 x 坐标和 y 坐标绘制一条线。线颜色设置为绿色。
*   使用`myplt.show()`显示绘图。

让我们了解 KDTrees。scipy 中一种名为`KDTree`的数据结构能够在多维环境中实现高效的最近邻搜索。K 维（KD）意味着它可以处理任意维度的数据。`KDTree`将通过表示持有数据点的二叉树的每个节点为分割超平面，将空间分成两部分。分割超平面基于树的每一层中某个维度的中值确定。`KDTree()`方法返回一个`KDTree`对象。`query()`方法提供邻居的位置和到最近邻居的距离。以下代码程序名称：`Chap4_Example4.30.py`，用于理解 KDTrees，演示如下：

```python
import scipy.spatial as myscpy
import numpy as mynp
import matplotlib.pyplot as myplt

mypoints = mynp.array([[2, 3], [4, 1],[3, 6], [5, 6], [7, 2], [8, 9]])
mykdtree = myscpy.KDTree(mypoints)
myquery_point = mynp.array([5, 6])
mydistances, myindices = mykdtree.query(myquery_point, k=2)
mynearest_neighbors = mypoints[myindices]

print("Nearest neighbor value is as follows:", mynearest_neighbors)

myvar_simplices = myscpy.Delaunay(mypoints).simplices
myxcoordinate = mypoints[:, 0]
myycoordinate = mypoints[:, 1]

myplt.triplot(myxcoordinate, myycoordinate, myvar_simplices)
myplt.scatter(myxcoordinate, myycoordinate, color='b')
myplt.show()
```

输出：

```
Nearest neighbor value is as follows: [[5 6]
 [3 6]]
```

参考下图以理解输出：

![](img/Figure_4.4.png)

图 4.4：`Chap4_Example4.30.py`的输出

注意：此处引用的代码提及为（程序名称：`Chap4_Example4.30.py`）。

参考以下代码解释：

*   首先，我们创建一个名为`mypoints`的`numpy`数组，其中包含二维空间中的六个点。每个点由一对坐标表示。
*   然后，使用`mypoints`数组创建一个名为`mykdtree`的`KDTree`对象。这个`KDTree`将用于高效地查找最近邻。
*   接下来是定义一个查询点`myquery_point`为`[5, 6]`。这是我们想要查找最近邻的点。
*   使用`KDTree`方法查找查询点的两个最近邻。它将到这些邻居的距离存储在`mydistances`数组中，将它们的索引存储在`myindices`数组中。
*   使用`myindices`中的索引从`mypoints`数组中检索最近邻。它将这些最近邻存储在`mynearest_neighbors`数组中并显示值。
*   使用`mypoints`数组创建一个名为`myvar_simplices`的德劳内三角剖分对象。这个三角剖分将用于绘制点及其连接。
*   我们从`mypoints`数组中提取 x 坐标和 y 坐标，并分别存储在`myxcoordinate`和`myycoordinate`中。



# 三角剖分图使用 `myvar_simplices` 中的 x 坐标、y 坐标和单纯形进行绘制。这会创建一个由三角形连接各点的图，然后我们使用 x 坐标和 y 坐标绘制这些点，颜色设置为蓝色。这会将各个点添加到图中。

在数据科学中，使用多种距离度量（包括欧几里得距离和余弦距离）来计算一对站点之间的不同类型的距离。

两个向量之间的距离可以有多种形式，例如所需的单位步数、从原点出发的夹角，或者仅仅是它们之间的直线长度。

机器学习算法的性能在很大程度上依赖于距离度量。例如，K 近邻或 K 均值等。目前，我们将距离测量这个主题留给你来练习。

## 在 scipy 中集成

scipy 中的集成模块提供了用于执行数值积分的函数。SciPy 提供的积分功能在数值分析、科学计算和各种工程学科中发挥着关键作用。它提供了一套用于执行数值积分的函数，能够对各种函数和场景的定积分进行近似计算。积分的需求出现在许多现实世界的应用中，这些应用的解析解要么不可行，要么无法获得。这些应用涵盖物理、工程、经济学和统计学等领域。例如，在物理学和工程学中，积分通常用于计算面积、体积、质心、转动惯量和做功等量。在统计学和机器学习中，积分有助于计算概率、期望和其他统计量。SciPy 的积分能力提供了高效且准确的数值方法来近似计算定积分，包括自适应和非自适应技术。这些方法使研究人员、科学家和工程师能够解决涉及连续函数的复杂问题，从而增强了不同领域计算分析的范围和精度。接近函数定积分的一种方法是通过数值积分。

### 单积分

要确定单变量函数在指定范围内的定积分，请使用单积分。请观察以下示例。以下代码程序名称：`Chap4_Example4.31.py`，用于理解 scipy 中的单积分，演示如下：

∫[0]¹x² dx，该示例的答案是 0.3333 + c。

`scipy.integrate.quad(func, a, b, args=(), full_output=0, epsabs=1.49e-08, epsrel=1.49e-08, limit=50, points=None, weight=None, wvar=None, wopts=None, maxp1=50, limlst=50, complex_func=False)`

```python
import scipy.integrate as myscpy

def myfunc(x):
    return x**2

# print(help(myscpy.quad))

myresult, myerror = myscpy.quad(myfunc, 0, 1)

print("My answer if simple integral is:", myresult)
print("the error is:", myerror)
```

输出：

```
My answer if simple integral is: 0.33333333333333337
the error is: 3.700743415417189e-15
```

注意：此处引用的代码为（程序名称：`Chap4_Example4.31.py`）。

该代码定义了一个名为 `myfunc` 的函数，该函数接受一个参数 `x` 并返回 `x` 的平方。然后，它使用 `myscpy` 模块中的 `quad` 函数来计算 `myfunc` 在区间 [0, 1] 上的定积分。随后显示积分计算的结果和误差。

### 多重积分

在 scipy 中，计算多变量函数的定积分被称为多重积分。Scipy 库中的 `nquad` 函数允许多重积分。函数 `dblquad()`、`tplquad()` 和 `nquad()` 源自多重积分，例如二重和三重积分。在这里，我们将探讨 `scipy.integrate.dblquad(func,a,b,gfun,hfun)` 可以解决的二重积分问题。请参考以下语法以更好地理解：

`scipy.integrate.nquad(func, ranges, args=None, opts=None, full_output=False)`

`scipy.integrate.dblquad(func, a, b, gfun, hfun, args=(), epsabs=1.49e-08, epsrel=1.49e-08)`

`scipy.integrate.tplquad(func, a, b, gfun, hfun, qfun, rfun, args=(), epsabs=1.49e-08, epsrel=1.49e-08)`

以下代码程序名称：`Chap4_Example4.32.py`，用于理解 scipy 中的第一个多重积分，演示如下：

观察以下示例：

上述示例的答案是 0.125 + c。请参考以下代码以更好地理解：

```python
import scipy.integrate as myscpy

#print(help(myscpy.nquad))

def myfunc(num1, num2):
    return num1 / num2**2

x_lower = 1
x_upper = 2
y_lower = 4
y_upper = 6

myresult, myerror = myscpy.nquad(myfunc, [[x_lower, x_upper], [y_lower, y_upper]])

print("The result of the multiple integral using nquad is:", myresult)
print("The error of the multiple integral using nquad is:", myerror)
```

输出：

```
The result of the multiple integral using nquad is: 0.125
The error of the multiple integral using nquad is: 1.3877787807814457e-15
```

注意：此处引用的代码为（程序名称：`Chap4_Example4.32.py`）。

一个名为 `myfunc` 的函数接受两个参数 `x` 和 `y`，并返回 `x` 除以 `y` 的平方的结果。然后，它将 `x_lower`、`x_upper`、`y_lower` 和 `y_upper` 的值分别设置为 1、2、4 和 6。接下来，使用 `myscpy` 库中的 `nquad` 函数来计算 `myfunc` 在由 [`x_lower`, `x_upper`] 和 [`y_lower`, `y_upper`] 定义的范围内的多重积分。积分的结果存储在变量 `myresult` 中，积分的误差存储在变量 `myerror` 中。最后，代码打印积分的结果和误差。

现在，让我们探讨二重积分。以下代码程序名称：`Chap4_Example4.33.py`，用于理解 scipy 中的二重积分，演示如下：

观察以下示例：

![](img/1.png)

上述示例的答案是 8 + c。请参考以下代码以更好地理解：

```python
import scipy.integrate as myscpy

#print(help(myscpy.nquad))

def myfunc(x, y):
    return -4*(x + 5*y)

x_lower = 0
x_upper = 1
y_lower = lambda x:1
y_upper = lambda x: 1-x

myresult, myerror = myscpy.dblquad(myfunc, x_lower, x_upper, y_lower, y_upper)

print("The result of the multiple integral using dblquad is:", myresult)
print("The error of the multiple integral using dblquad is:", myerror)
```

输出：

```
The result of the multiple integral using dblquad is: 8.0
The error of the multiple integral using dblquad is: 2.4328570415526704e-13
```

注意：此处引用的代码为（程序名称：`Chap4_Example4.33.py`）。

代码的解释如下：

*   该代码将 `scipy.integrate` 模块导入为 `myscpy`。

*   定义了 `myfunc` 函数，该函数接受两个变量 `x` 和 `y`，并返回值 `-4*(x + 5*y)`。

*   设置了积分的下限和上限——`x_lower` 设置为 0，`x_upper` 设置为 1。`y_lower` 被定义为一个 lambda 函数，该函数接受 `x` 作为输入并返回 1，`y_upper` 被定义为一个 lambda 函数，该函数接受 `x` 作为输入并返回 1-x。

*   使用以下参数调用 `myscpy.dblquad` 函数：`myfunc` 作为要积分的函数，以及 - `x_lower` 和 `x_upper` 作为 x 方向的积分限 - `y_lower` 和 `y_upper` 作为 y 方向的积分限。积分的结果和误差分别赋值给 `myresult` 和 `myerror`。

*   使用 `print` 函数打印积分的结果和误差。

## scipy 中的插值



在`scipy`库的背景下，插值是一种在已知数据点之间估算值的技术。它常用于检索数据集中的关键点值或补全缺失数据。`scipy`提供了多种插值技术，包括线性插值、多项式插值、样条插值等。插值有多种应用，由于机器学习中经常需要处理数据集中的缺失数据，因此插值常被用来替换这些值。这个填充数据的过程被称为**归补**。当需要平滑数据集中的离散点时，插值常被用来代替归补。`scipy`提供了一个名为`scipy.interpolate`的模块，其中包含大量与插值相关的函数。

## 一维插值

可以使用`interp1d()`函数对仅有一个变量的分布进行插值。它需要输入两个点`x`和`y`，它们是表示函数坐标的值数组，以及一个指定所用插值方法的`kind`参数，从而输出一个可调用函数，当传入新的`x`时，返回对应的`y`。请参考以下语法以更好地理解：

```
scipy.interpolate.interp1d(x, y, kind='linear', axis=-1, copy=True, bounds_error=None, fill_value=nan, assume_sorted=False)
```

以下代码程序名为`Chap4_Example4.34.py`，用于演示如何在`scipy`中理解一维插值：

```python
import scipy.interpolate as myscpy
import numpy as mynp

# print(help(myscpy.interp1d))
x = mynp.array([0, 2, 4, 6, 8, 10])
y = mynp.vectorize(lambda num: num**2)(x)
print(y)
myfunc = myscpy.interp1d(x, y, kind='linear')
print(myfunc(5))
```

输出：

```
[ 0 4 16 36 64 100]
26.0
```

注意：此处引用的代码为（程序名：`Chap4_Example4.34.py`）。

请参考以下代码解释：

*   创建了一个`numpy`数组`x`，其值为`[0, 2, 4, 6, 8, 10]`。
*   使用`numpy`的`vectorize`函数将一个 lambda 函数应用于`x`的每个元素，并将得到的平方值存储在`numpy`数组`y`中。
*   打印了包含`x`元素平方值的数组`y`。
*   使用`scipy`的`interp1d`函数，利用`x`和`y`的值创建了一个名为`myfunc`的线性插值函数。
*   打印了用值五调用`myfunc`的结果。这使用线性插值函数插值了`x=5`处的`y`值。

## 样条插值

样条插值是一种在已知数据点之间估算值的方法。它涉及将数据拟合到一个分段定义的多项式函数，称为样条。因此，用多项式定义的点是针对一个分段函数（不同范围有不同的函数定义）进行拟合的，这不同于一维插值中针对单条曲线拟合点的方式。由多个多项式段组成的样条通过平滑连接数据点形成一条平滑曲线。请参考以下语法以更好地理解：

```
scipy.interpolate.UnivariateSpline(x, y, w=None, bbox=[None, None], k=3, s=None, ext=0, check_finite=False)
```

让我们查看以下代码程序名为`Chap4_Example4.35.py`中的示例，其中`k`值为 1，演示一阶样条插值：

```python
import scipy.interpolate as myscpy
import numpy as mynp
import matplotlib.pyplot as myplt

#print(help(myscpy.UnivariateSpline))
myarr1 = mynp.array([0, 1, 2, 3, 4, 5, 6])
myarr2 = mynp.array([0, 1, 4, 9, 16, 25, 36])
myfunc = myscpy.UnivariateSpline(myarr1, myarr2, k=1)
mynew_x = mynp.array([.5, 1.5, 2.5, 3.5, 4.5, 5.5])
mynew_y = myfunc(mynew_x)
print(mynew_y)
myplt.plot(mynew_x, mynew_y,'ro-')
myplt.scatter(mynew_x, mynew_y)
myplt.xlabel('mynew_x')
myplt.ylabel('mynew_y')
myplt.title('Spline Interpolation with k=1')
myplt.show()
```

输出：

```
[ 0.32559189 3.36574767 6.40590345 12.40590345 21.36574767 30.32559189]
```

请参考下图以更好地理解：

![](img/Figure_4.5.png)

图 4.5：`Chap4_Example4.35.py`的输出

注意：此处引用的代码为（程序名：`Chap4_Example4.35.py`）。

请参考以下代码解释：

*   创建了两个数组`myarr1`和`myarr2`，其值分别为`[0, 1, 2, 3, 4, 5, 6]`和`[0, 1, 4, 9, 16, 25, 36]`。
*   使用`scipy`库的`UnivariateSpline`函数创建了一个名为`myfunc`的新函数。它以`myarr1`和`myarr2`作为输入，阶数为 1（`k=1`）。这个`UnivariateSpline`函数使用`k=1`来创建一个线性样条插值函数。
*   创建了一个名为`mynew_x`的新数组，其值为`[1.5, 2.5, 3.5]`。
*   将`myfunc`函数应用于`mynew_x`，以在`mynew_y`中找到对应的值。
*   显示了`mynew_y`中的值。
*   我们将绘制由数组`mynew_x`和`mynew_y`表示的数据点的折线图和散点图。它还为 x 轴和 y 轴添加了标签，并为图表添加了标题。最后，它将显示图表。

我们将看到`k`值为 2 的二阶样条插值。以下代码程序名为`Chap4_Example4.36.py`，用于理解二阶样条插值：

```python
import scipy.interpolate as myscpy
import numpy as mynp
import matplotlib.pyplot as myplt

# Creating Sample data points
myarr1 = mynp.array([0, 1, 2, 3, 4, 5, 6])
myarr2 = mynp.array([0, 1, 4, 9, 16, 25, 36])
myfunc = myscpy.UnivariateSpline(myarr1, myarr2, k=2)
mynew_x = mynp.array([0.5, 1.5, 2.5, 3.5, 4.5, 5.5])
mynew_y = myfunc(mynew_x)
print(mynew_y)
myplt.plot(mynew_x, mynew_y,'ro-')
myplt.scatter(mynew_x, mynew_y)
myplt.xlabel('x')
myplt.ylabel('y')
myplt.title('Quadratic Spline Interpolation with k=2')
myplt.show()
```

输出：

```
[ 0.25 2.25 6.25 12.25 20.25 30.25]
```

请参考下图以更好地理解：

![](img/Figure_4.6.png)

图 4.6：`Chap4_Example4.36.py`的输出

注意：此处引用的代码为（程序名：`Chap4_Example4.36.py`）。

## splrep 函数

到目前为止，我们已经看到样条插值的两个必要步骤是：

1.  首先，计算曲线的样条表示。
2.  然后，在所需点处评估样条。

使用`splrep()`函数，采用直接样条方法来确定二维平面内的 B 样条曲线表示。通过输入关键字`k`，可以修改默认的三次样条阶数。我们可以使用`splprep()`函数在 N 维空间中参数化定义曲线。使用关键字参数指定在样条拟合期间应用的平滑量。`splrep`函数将 B 样条表示为一个元组（`tck`），它接受一组数据点作为输入。该元组的三个元素是节点序列、B 样条系数和样条的阶数。请参考以下语法以更好地理解：

```
scipy.interpolate.splrep(x, y, w=None, xb=None, xe=None, k=3, task=0, s=None, t=None, full_output=0, per=0, quiet=1)
```

## splev 函数

在`scipy.interpolate`模块中，`splev`函数用于在指定点处评估 B 样条或其导数。它接收来自`splrep`的 B 样条表示（`tck`元组）作为输入，并返回相应的值。`splev`函数将 B 样条在指定点处的评估值以数组形式返回。请参考以下语法以更好地理解：

```
scipy.interpolate.splev(x, tck, der=0, ext=0)
```

让我们查看以下使用这两个函数且`k = 1`的代码。以下代码程序名为`Chap4_Example4.37.py`，用于理解`splrep`和`splev`函数：

```python
import numpy as mynp
import scipy.interpolate as myscpy
import matplotlib.pyplot as myplt
```



# print(help(myscpy.splrep))

# print(help(myscpy.splev))

# 指定已知数据点

`myarr1 = mynp.array([1, 2, 3, 4, 5])`

`myarr2 = mynp.array([2, 4, 1, 5, 3])`

# 使用 splrep 进行样条插值

`mytck = myscpy.splrep(myarr1, myarr2, k=1)`

# 生成用于插值的新 x 值

`myx_interp = mynp.linspace(1, 5, 100)`

# 在新的 x 值处计算样条值

`myy_interp = myscpy.splev(myx_interp, mytck)`

# 绘制已知数据点

`myplt.scatter(myarr1, myarr2, color='red', label='Data known')`

# 绘制插值结果

`myplt.plot(myx_interp, myy_interp, label='Interpolated')`

# 设置图表标签和标题

`myplt.xlabel('My x-axis')`

`myplt.ylabel('My y-axis')`

`myplt.title('Spline Interpolation with k=1')`

### 添加图例

`myplt.legend()`

# 显示图表

`myplt.show()`

参考以下输出：

![](img/Figure_4.7.png)

图 4.7：`Chap4_Example4.37.py` 的输出

注意：此处引用的代码为（程序名：`Chap4_Example4.37.py`）。

参考代码解释：

*   该代码对一组已知数据点执行样条插值。首先，创建两个数组 `myarr1` 和 `myarr2` 来指定已知数据点。

*   然后，使用 `scipy.interpolate` 模块中的 `splrep` 函数执行样条插值。

*   `splrep` 函数以 `myarr1` 和 `myarr2` 数组作为输入，并将 `k` 参数设置为一以指定线性插值。生成的样条存储在 `mytck` 变量中。

*   使用 `numpy` 模块中的 `linspace` 函数生成用于插值的新 x 值。

*   `linspace` 函数创建一个包含 100 个值的数组，这些值在 1 到 5 之间均匀分布，并存储在 `myx_interp` 变量中。

*   然后，使用 `scipy.interpolate` 模块中的 `splev` 函数在新的 x 值处计算样条值。

*   `splev` 函数以 `myx_interp` 数组和 `mytck` 样条作为输入，并返回相应的 y 值。

*   这些 y 值存储在 `myy_interp` 变量中。

*   使用 `matplotlib.pyplot` 模块中的 `scatter` 函数绘制已知数据点。

*   `scatter` 函数以 `myarr1` 和 `myarr2` 数组作为输入，并将 `color` 参数设置为红色以指定数据点的颜色。

*   `label` 参数设置为 data known，为数据点创建图例。

*   使用 `matplotlib.pyplot` 模块中的 `plot` 函数绘制插值结果。

*   `plot` 函数以 `myx_interp` 和 `myy_interp` 数组作为输入，并将 `label` 参数设置为 Interpolated，为插值结果创建图例。

*   使用 `xlabel` 函数将 x 轴标签设置为 My x-axis，使用 `ylabel` 函数将 y 轴标签设置为 My y-axis。

*   使用 `title` 函数将图表标题设置为 Spline Interpolation with k=1。

*   最后，使用 `legend` 函数向图表添加图例。

当 `k` 值更改为 2 时，图表如下所示：

![](img/Figure_4.8.png)

图 4.8：`Chap4_Example4.38.py` 的输出

注意：此处引用的代码为（程序名：`Chap4_Example4.38.py`），由于代码的可重复性，该程序名在代码包中被提及。代码中唯一的变化将在以下行中：

`mytck = myscpy.splrep(myarr1, myarr2, k=2)`

使用径向基函数进行插值

在径向基函数（RBF）插值中，使用径向基函数的加权和来插值函数或数据。一种称为 RBF 的数学函数仅考虑一个点与其中心之间的分离。在插值上下文中，RBF 用于指定穿过已知数据点的平滑函数的形状。相对于固定参考点定义的函数是径向基函数。请参考以下语法以更好地理解：

`scipy.interpolate.Rbf(*args, **kwargs)`

以下代码（程序名：`Chap4_Example4.39.py`）有助于更好地理解：

```python
#interpolation with radial basis function is demonstrated as follows.

import numpy as mynp

import scipy.interpolate as myscpy

#print(help(myscpy.Rbf))

myarr1 = mynp.array([0, 1, 2, 3, 4, 5])

myarr2 = mynp.array([0, 1, 4, 9, 16, 25])

myrbf = myscpy.Rbf(myarr1, myarr2)

mynew_x = 3.5

myestimated_y = myrbf(mynew_x)

print(myestimated_y)
```

输出：

```
12.17057812839015
```

注意：此处引用的代码为（程序名：`Chap4_Example4.39.py`）。

参考代码解释：

*   该代码创建两个数组 `myarr1` 和 `myarr2`，其值分别为 `[0, 1, 2, 3, 4, 5]` 和 `[0, 1, 4, 9, 16, 25]`。

*   我们使用 `scipy` 库中的 `Rbf` 函数创建一个 RBF 插值模型，该模型使用 `myarr1` 中的值作为输入，`myarr2` 中的值作为输出。

*   之后，它将新值 3.5 赋给 `mynew_x`，并使用 RBF 模型估计相应的输出值，该值被赋给 `myestimated_y`。

*   最后，它打印 `myestimated_y` 的值，这是给定输入值 3.5 的估计输出值。

到目前为止，我们已经涵盖了 scipy 中的许多重要概念。还有更多概念，如 Ndimage、正交距离回归和统计显著性，这些都在 scipy 中。我们迄今为止学到的所有这些概念都将在我们后续的章节中使用。

结论

在本章中，我们首先解释了 numpy 和 scipy 数组之间的区别。我们探索了 scipy 常量，它们代表物理量、数学、科学和其他有用的值。本章还深入探讨了 scipy 中的优化器，讨论了各种优化算法以及实际示例，例如寻找方程的根。scipy 中稀疏数据和稀疏矩阵表示的概念得到了彻底研究，强调了它们在存储和操作大型、大部分为空的矩阵方面的效率。我们进一步探索了 scipy 中的图，提供了用于有效分析和操作稀疏图的函数。使用 scipy 进行空间数据分析，可以处理地理和几何数据，这一点也得到了很好的探索。涵盖了积分技术，提供了函数的数值积分方法，包括单积分和多重积分示例。最后，通过示例演示了 scipy 中的插值方法，允许在已知数据点之间估计值，包括一维插值、样条插值和使用径向基函数的插值，并通过示例进行了演示。

在下一章中，我们将讨论诸如 matplotlib 和 plotly 之类的库。Matplotlib 是一个常用的 Python 绘图库，提供了一系列函数和类来构建不同类型的图表，如折线图、条形图、散点图、直方图等。一个强大且交互式的绘图库，支持包括 Python 在内的多种编程语言，被称为 plotly。

要点回顾

*   Scipy 构建在 numpy 之上，主要使用 Python 语言编写，并提供数值积分、统计、信号处理等功能。

*   Scipy 提供了广泛的数学和科学常量，例如 pi 和 e，以及物理常量，如光速。这些常量可以通过 `scipy.constants` 模块访问。

*   Scipy 提供了各种优化算法来寻找函数的最小值或最大值。优化模块提供了执行无约束和约束优化的函数，包括 BFGS、Newton-CG 和 SLSQP 等方法。

*   Scipy 支持稀疏数据结构，并提供了处理稀疏矩阵的高效方法。稀疏矩阵在处理大部分值为零的大型数据集时非常有用，因为它们可以节省内存和计算资源。




Scipy 的图模块提供了处理图和执行图相关操作的功能。它包括寻找最短路径、计算中心性度量等多种算法。

Scipy 提供了处理空间数据的工具，例如距离计算、凸包和空间变换。`spatial`模块可用于空间插值和最近邻搜索等任务。

`scipy`的积分模块提供了函数（单积分和多重积分）的数值积分以及求解常微分方程（ODE）的函数。

Scipy 的插值模块提供了多种插值技术，例如线性插值、多项式插值和样条插值。这些方法可用于在已知数据点之间估计值，或从离散数据创建平滑曲线。

问题

1.  什么是`scipy`？谁发现了它？

2.  解释`numpy`和`scipy`之间的区别。

3.  解释以下类别中的`scipy`常数，并举例说明：

    1.  公制

    2.  力

    3.  二进制

    4.  角度

    5.  质量

    6.  时间

    7.  压力

    8.  长度

    9.  体积

    10.  速度

    11.  温度

    12.  能量

    13.  功率

    14.  面积

4.  编写一个 Python 代码，使用`scipy`优化器求方程`2*x + cos(x)`的根。

5.  解释`scipy`中不同类型的稀疏矩阵，并举例说明。

6.  解释处理邻接矩阵的重要方法，并举例说明。

7.  解释`scipy`中的三角剖分函数。同时，解释`Delaunay`方法和`ConvexHull`方法，并举例说明。

8.  解释`scipy`中的简单积分和多重积分，并举例说明。

9.  解释`scipy`的一维、样条和径向基插值函数，并举例说明。

# 第 5 章 使用 Matplotlib 库进行线图探索

简介

数据以图形或视觉格式表示被称为数据可视化。数据可视化旨在对复杂数据集进行分析。当数据以视觉方式呈现时，模式、趋势和关系可以更容易地被看到和表达。数据可视化的例子包括图表、图形、表格、地图等。每种可视化类型最适合特定类型的信息或概念。例如，散点图可用于描述两个变量之间的关系，而折线图通常用于显示随时间变化的趋势。

在商业、金融、科学和社会科学等多个学科中，数据可视化是一个至关重要的工具。它让决策者能够快速理解和分析数据，从而做出更明智的决策。数据可视化是研究人员和教育工作者的重要工具，因为它可以使复杂的概念易于广大受众理解。

结构

在本章中，我们将讨论以下主题：

*   Python 数据可视化工具

*   通过传递 2 个`ndarray`创建线图

*   为线图添加标题、`xlabel`和`ylabel`

*   高级线图

*   `linestyle`属性

*   `color`属性

*   默认颜色

*   颜色、标记和线型的快速设置

*   `alpha`属性

*   `linewidth`和`markersize`属性

*   `markerfacecolor`属性

*   自定义图形尺寸

*   在同一图中绘制多条线

*   通过传递单个`ndarray`创建线图

*   为图添加网格线

*   显示主要和次要网格线

*   为图显示图例

*   使用`xlim`和`ylim`函数到图

目标

在本章结束时，读者将了解 Python 的数据可视化工具，涵盖广泛的技术和概念，以增强我们有效表示和分析数据的能力。首先，我们将学习线图，探索通过传递两个`ndarray`创建它们，添加标题、x 标签和 y 标签等基本元素，并通过`linestyle`、`color`、`alpha`、`linewidth`、`markersize`、`markerfacecolor`和图形尺寸自定义等属性来提升我们的技能。我们还将探索如何在单个图中绘制多条线、使用单个`ndarray`创建线图、合并网格线（主要和次要），最后学习如何有效地利用图例、`xlim`和`ylim`函数到线图。

注意：在本章中，我们以彩色显示线图图形，但本书的硬拷贝将以黑白印刷。因此，请不要感到困惑。建议所有读者同时查看图像包，以便更好地理解代码和概念。

Python 数据可视化工具

最受欢迎的 Python 数据可视化工具如下：

*   `Matplotlib`：它是一个受欢迎的 Python 包，用于创建动画、交互式和静态可视化。使用`matplotlib`可以创建折线图、散点图、条形图、直方图等多种可视化。

*   `Seaborn`：基于`matplotlib`，`Seaborn`是一个 Python 数据可视化包，提供更高级的接口来生成统计可视化。它提供了多种高级可视化技术，包括聚类图、热图和小提琴图。

*   `Plotly`：它是一个 Python 可视化工具包，提供可定制和交互式的可视化。支持多种其他图表格式，例如散点图、条形图、折线图等。

*   `Bokeh`：它是一个用于构建交互式 Web 浏览器可视化的 Python 库。它处理流式和实时数据，并提供多种可视化格式，例如散点图、折线图和条形图。

*   `Altair`：`Altair`是一个声明式可视化工具包，用户只需几行代码即可创建交互式可视化。它使用户能够轻松修改和更改其可视化，并支持多种图表样式，例如散点图、条形图和折线图。

我们将在本章讨论`matplotlib`，让大家体验一下。要安装`matplotlib`，请输入以下代码：

```
pip install matplotlib
```

我们将首先使用以下语句：

```
import matplotlib.pyplot as myplt
```

`matplotlib.pyplot`是 Python 中的一组函数，它提供了一个高级接口，用于创建不同的可视化，例如折线图、散点图、条形图、直方图等。

Python 代码经常使用`import matplotlib.pyplot as myplt`语句从`matplotlib`库导入`pyplot`模块并将其别名为`myplt`。在本章中，我们在编写代码时使用`myplt`作为别名。这使得可以使用更短、更方便的名称调用`pyplot`模块中的函数。例如，调用`myplt.show()`而不是`matplotlib.pyplot.show()`。

因此，`matplotlib`是一个库，其中`pyplot`是一个模块名。借助`pyplot`模块，我们可以创建诸如`plot`、`bar`、`pie`、`hist`和`scatter`等绘图，用于创建线图、条形图、饼图、直方图和散点图。

线图

线图是数据可视化的基石，在`Matplotlib`中，它通过直线有效地连接数据点，便于可视化随时间变化的趋势和变量之间的关系。其重要性超越了单纯的可视化，延伸到数据探索、洞察交流、数据集比较、模型评估和预测。线图以其简单性和清晰性而闻名，是数据可视化中的关键元素，使用户能够提取有价值的见解并做出明智的决策。

通过传递 2 个`ndarray`创建线图




在下面所示的代码程序名：`Chap2_Example2.6.py`中，我们将演示通过传递 2 个 ndarray 来创建折线图：

# 通过传递 2 个 ndarray 创建折线图

```python
import matplotlib.pyplot as myplt
import numpy as mynp

#print(help(myplt.plot))

x_axis = mynp.arange(1,11)
y_axis = x_axis**3

myplt.plot(x_axis,y_axis) #(1,1),(2,8),(3,27)
myplt.show()
```

输出结果如图 5.1 所示：

![](img/Figure_5.1.png)

图 5.1：通过传递 2 个 ndarray 创建折线图

注意：前面的代码在（程序名：`Chap5_Example5.1.py`）中有介绍。

图 5.1 是 Matplotlib 用于显示图形的屏幕上的一个独立窗口，作为图形的输出容器。

该代码使用`matplotlib`库来绘制图形。它首先导入必要的库`matplotlib.pyplot`和`numpy`。然后，使用`numpy`中的`arange()`函数创建一个 x 轴值数组，值范围从一到十。它还通过取 x 轴数组中每个值的立方来创建 y 轴数组。接下来，它使用`matplotlib.pyplot`中的`plot`函数创建 x 轴值对 y 轴值的折线图。注释`(1,1),(2,8)`和`(3,27)`表示图上前几个点的对应坐标。最后，它使用`matplotlib.pyplot`中的`show`函数来显示图形。

为折线图添加标题、xlabel 和 ylabel

我们可以使用`myplt.title()`函数为折线图添加标题`Cube function line plot`。

为了获取与标题相关的信息，请输入以下命令：

```python
import matplotlib.pyplot as myplt
help(myplt.title)
```

为了研究各种参数，请输入以下代码：

```python
title(label, fontdict=None, loc='center', pad=None, **kwargs)
```

请观察以下代码以更好地理解：

# 通过传递 2 个 ndarray 创建带有标题、xlabel 和 ylabel 的折线图

```python
import matplotlib.pyplot as myplt
import numpy as mynp

x_axis = mynp.arange(1,11)
y_axis = x_axis**3

myplt.plot(x_axis,y_axis) # 绘制折线图
myplt.title('Cube Function Line Plot') # 为折线图提供标题
myplt.xlabel('X axis-Value -------') # 描述 x 轴数据的信息
myplt.ylabel('Cube of Y axis-Value -------') # 描述 y 轴数据的信息
myplt.show() # 显示折线图
```

输出结果如图 5.2 所示：

![](img/Figure_5.2.png)

图 5.2：为折线图添加标题、xlabel 和 ylabel 属性

注意：前面的代码在（程序名：`Chap5_Example5.2.py`）中有介绍。

高级折线图

图上绘制的线条可以通过其颜色、样式、宽度、透明度等来区分。它们可以被自定义以满足我们的要求。折线图上的数据点可以使用`marker`属性来突出显示。

我们必须为`marker`提供一个关键字参数，如下所示：

```python
myplt.plot(x_axis,y_axis,marker='o')
```

这里，`o`代表圆圈。

每个标记字符对应的详细信息可以在下面的表 5.1 中查看：

| 序号 | 字符 | 描述 |
| --- | --- | --- |
| 1 | . | 点标记 |
| 2 | , | 像素标记 |
| 3 | O | 圆圈标记 |
| 4 | V | 三角形向下标记 |
| 5 | ^ | 三角形向上标记 |
| 6 | < | 三角形向左标记 |
| 7 | > | 三角形向右标记 |
| 8 | 1 | 三叉向下标记 |
| 9 | 2 | 三叉向上标记 |
| 10 | 3 | 三叉向左标记 |
| 11 | 4 | 三叉向右标记 |
| 12 | S | 正方形标记 |
| 13 | P | 五边形标记 |
| 14 | * | 星形标记 |
| 15 | H | 六边形 1 标记 |
| 16 | H | 六边形 2 标记 |
| 17 | + | 加号标记 |
| 18 | X | X 形标记 |
| 19 | D | 菱形标记 |
| 20 | D | 细菱形标记 |
| 21 | &#124; | 垂直线标记 |
| 22 | _ | 水平线标记 |

表 5.1：每个字符对应的标记描述

请观察以下代码：

# 通过传递 2 个 ndarray 创建带有标题、xlabel、ylabel 和 marker 的折线图

```python
import matplotlib.pyplot as myplt
import numpy as mynp

x_axis = mynp.arange(1,11)
y_axis = x_axis**3

myplt.plot(x_axis,y_axis,marker='o')
myplt.title('Cube Function Line Plot')
myplt.xlabel('X axis-Value -------')
myplt.ylabel('Cube of Y axis-Value -------')
myplt.show()
```

输出结果如图 5.3 所示：

![](img/Figure_5.3.png)

图 5.3：使用 xlabel、ylabel 和 marker 属性创建折线图

注意：前面的代码在（程序名：`Chap5_Example5.3.py`）中有介绍。

线型属性

`linestyle`属性指定为实线、虚线或点划线。`linestyle`关键字参数的使用方式如下：

```python
myplt.plot(x_axis,y_axis,marker='o',linestyle='--')
```

每个线型字符对应的详细信息可以在下面的表 5.2 中查看：

| 序号 | 字符 | 描述 |
| --- | --- | --- |
| 1 | - | 实线样式（默认值） |
| 2 | -- | 虚线样式 |
| 3 | -. | 点划线样式 |
| 4 | : | 点线样式 |

表 5.2：每个字符对应的线型描述

请观察以下代码以更好地理解：

# 通过传递 2 个 ndarray 创建带有标题、xlabel、ylabel、marker 和 linestyle 的折线图

```python
import matplotlib.pyplot as myplt
import numpy as mynp

x_axis = mynp.arange(1,11)
y_axis = x_axis**3

myplt.plot(x_axis,y_axis,marker='o',linestyle='-.') # 点划线样式
myplt.title('Cube Function Line Plot')
myplt.xlabel('X axis-Value -------')
myplt.ylabel('Cube of Y axis-Value -------')
myplt.show()
```

输出结果如图 5.4 所示：

![](img/Figure_5.4.png)

图 5.4：使用 xlabel、ylabel、marker 和 linestyle 属性创建折线图

注意：前面的代码在（程序名：`Chap5_Example5.4.py`）中有介绍。

颜色属性

通过利用`color`关键字参数，我们可以为图形添加颜色，定义我们想要的折线图颜色，并使用任何颜色，甚至十六进制代码。

每个颜色字符对应的详细信息可以在下面的表 5.3 中查看：

| 序号 | 字符 | 描述 |
| --- | --- | --- |
| 1 | B | 蓝色 |
| 2 | G | 绿色 |
| 3 | R | 红色 |
| 4 | c | 青色 |
| 5 | m | 品红色 |
| 6 | y | 黄色 |
| 7 | k | 黑色 |
| 8 | w | 白色 |

表 5.3：每个字符对应的颜色描述

`linestyle`关键字参数的使用方式如下：

```python
myplt.plot(x_axis,y_axis,marker='o',linestyle='--',color='g')
```

请观察以下代码以更好地理解：

# 通过传递 2 个 ndarray 创建带有标题、xlabel、ylabel、marker、linestyle 和 color 的折线图

```python
import matplotlib.pyplot as myplt
import numpy as mynp

x_axis = mynp.arange(1,11)
y_axis = x_axis**3

myplt.plot(x_axis,y_axis,marker='o',linestyle='-.', color='g')
myplt.title('Cube Function Line Plot')
myplt.xlabel('X axis-Value -------')
myplt.ylabel('Cube of Y axis-Value -------')
myplt.show()
```

输出结果如图 5.5 所示：

![](img/Figure_5.5.png)

图 5.5：使用 xlabel、ylabel、marker、linestyle 和 color 属性创建折线图

注意：前面的代码在（程序名：`Chap5_Example5.5.py`）中有介绍。

默认颜色

如果我们没有指定颜色，将从样式循环中选择默认颜色。我们可以编写以下语句来获取默认颜色：

```python
myplt.rcParams['axes.prop_cycle'].by_key()
```

# 检查默认颜色的代码

```python
import matplotlib.pyplot as myplt
print(myplt.rcParams['axes.prop_cycle'].by_key())
```

输出：

```
{'color': ['#1f77b4', '#ff7f0e', '#2ca02c', '#d62728', '#9467bd', '#8c564b', '#e377c2', '#7f7f7f', '#bcbd22', '#17becf']}
```

注意：前面的代码在（程序名：`Chap5_Example5.6.py`）中有介绍。

第一个默认颜色是蓝色，第二个是橙色，第三个是绿色，第四个颜色是红色。请观察以下代码以更好地理解：

# 通过传递 2 个 ndarray 创建带有默认颜色的折线图



# Matplotlib 绘图基础与自定义

## 默认颜色折线图

```python
import matplotlib.pyplot as myplt
import numpy as mynp

x_axis = mynp.arange(1,11)

myplt.plot(x_axis,x_axis) # blue
myplt.plot(x_axis,x_axis*2) # orange
myplt.plot(x_axis,x_axis*4) # green
myplt.plot(x_axis,x_axis*8) # red

myplt.title('Default color Line Plot')
myplt.xlabel('X axis-Value -------')
myplt.ylabel('Display of various calculations-------')
myplt.show()
```

输出如图 5.6 所示：

![图 5.6](img/Figure_5.6.png)

图 5.6：使用默认颜色创建折线图

注意：以上代码包含在（程序名：`Chap5_Example5.7.py`）中。

## 颜色、标记和线型的快捷设置

快捷记法使用 `mlc` 或 `clm` 指定，其中 `m` 代表标记，`l` 代表线型，`c` 代表颜色。

在此快捷方法中，我们应使用 `b`、`g`、`y`、`k`、`c` 等短代码表示颜色。

快捷方式中不允许使用红色和黄色值。让我们探索 `mlc` 和 `clm` 形式的代码。

### mlc 形式

`MLC` 包含标记、线型和颜色，定义了 Matplotlib 图中线条或点的视觉特征。这些属性使用户能够个性化标记、线型和颜色，从而创建自定义且富有洞察力的可视化。请参考以下代码以更好地理解：

```python
# mlc form
import matplotlib.pyplot as myplt
import numpy as mynp

x_axis = mynp.arange(1,11)
y_axis = x_axis**3

myplt.plot(x_axis,y_axis,'o:g')# mlc form
myplt.title('Cube Function Line Plot')
myplt.xlabel('X axis-Value -------')
myplt.ylabel('Cube of Y axis-Value -------')
myplt.show()
```

输出如图 5.7 所示：

![图 5.7](img/Figure_5.7.png)

图 5.7：使用 `mlc` 形式创建折线图

注意：以上代码包含在（程序名：`Chap5_Example5.8.py`）中。

### clm 形式

`CLM` 代表颜色、线型和标记，表示 Matplotlib 中可调整的基本视觉特征，用于自定义绘图外观。这些属性使用户能够定义颜色、线型和标记，从而创建量身定制的可视化。请参考以下代码以更好地理解：

```python
# clm form
import matplotlib.pyplot as myplt
import numpy as mynp

x_axis = mynp.arange(1,11)
y_axis = x_axis**3

myplt.plot(x_axis,y_axis,'g:o')# clm form
myplt.title('Cube Function Line Plot')
myplt.xlabel('X axis-Value -------')
myplt.ylabel('Cube of Y axis-Value -------')
myplt.show()
```

输出如图 5.8 所示：

![图 5.8](img/Figure_5.8.png)

图 5.8：使用 `clm` 形式创建折线图

注意：以上代码包含在（程序名：`Chap5_Example5.9.py`）中。

### 未指定时的默认颜色

当未指定颜色时，默认颜色将为蓝色，如下所示：

```python
# mlc form
import matplotlib.pyplot as myplt
import numpy as mynp

x_axis = mynp.arange(1,11)
y_axis = x_axis**3

myplt.plot(x_axis,y_axis,'o:')# mlc form
myplt.title('Cube Function Line Plot')
myplt.xlabel('X axis-Value -------')
myplt.ylabel('Cube of Y axis-Value -------')
myplt.show()
```

输出如图 5.9 所示：

![图 5.9](img/Figure_5.9.png)

图 5.9：在 `mlc` 形式中未指定时使用默认颜色创建折线图

注意：以上代码包含在（程序名：`Chap5_Example5.10.py`）中。

## 透明度属性

图形绘图的透明度使用 `alpha` 属性调整，该属性表示颜色的不透明度或透明度。该值介于 0.0 和 1.0 之间。

如果 `alpha < 1`，图形绘图将变得更透明。让我们查看使用 `mlc` 形式并带有 `alpha` 属性创建折线图的代码，如程序名：`Chap5_Example5.11.py` 所示：

```python
# mlc form with alpha property
import matplotlib.pyplot as myplt
import numpy as mynp

x_axis = mynp.arange(1,11)
y_axis = x_axis**3

myplt.plot(x_axis,y_axis,'o:', alpha = 0.2)# mlc form with alpha = 0.2
myplt.title('Cube Function Line Plot')
myplt.xlabel('X axis-Value -------')
myplt.ylabel('Cube of Y axis-Value -------')
myplt.show()
```

输出如图 5.10 所示：

![图 5.10](img/Figure_5.10.png)

图 5.10：使用 `mlc` 形式和 `alpha` 属性创建折线图

注意：以上代码包含在（程序名：`Chap5_Example5.11.py`）中。

## 线宽和标记大小属性

`linewidth` 属性通过使用 `lw` 属性表示绘图中线条的粗细/宽度。

`markersize` 属性通过使用 `ms` 属性表示绘图中的标记大小。让我们查看使用 `mlc` 形式并带有 `linewidth` 和 `markersize` 属性创建折线图的代码，如程序名：`Chap5_Example5.12.py` 所示：

```python
# mlc form with lw and ms
import matplotlib.pyplot as myplt
import numpy as mynp

x_axis = mynp.arange(1,11)
y_axis = x_axis**3

myplt.plot(x_axis,y_axis,'o:g', lw=5, ms = 10)
myplt.title('Cube Function Line Plot')
myplt.xlabel('X axis-Value -------')
myplt.ylabel('Cube of Y axis-Value -------')
myplt.show()
```

输出如图 5.11 所示：

![图 5.11](img/Figure_5.11.png)

图 5.11：使用 `mlc` 形式和 `lw` 与 `ms` 属性创建折线图

注意：以上代码包含在（程序名：`Chap5_Example5.12.py`）中。

## 标记面颜色属性

此属性将设置绘图中标记的面颜色。让我们查看使用 `mfc` 属性创建折线图的代码，如代码程序名：`Chap5_Example5.13.py` 所示：

```python
# mfc property
import matplotlib.pyplot as myplt
import numpy as mynp

x_axis = mynp.arange(1,11)
y_axis = x_axis**3

myplt.plot(x_axis,y_axis,'o:g', lw=5, ms = 10, mfc='yellow')
myplt.title('Cube Function Line Plot')
myplt.xlabel('X axis-Value -------')
myplt.ylabel('Cube of Y axis-Value -------')
myplt.show()
```

输出如图 5.12 所示：

![图 5.12](img/Figure_5.12.png)

图 5.12：使用 `mfc` 属性创建折线图

注意：以上代码包含在（程序名：`Chap5_Example5.13.py`）中。

## 自定义图形大小

为了显示 `matplotlib` 中的所有默认设置，我们可以使用以下代码：

```python
print(myplt.rcParams)
print(myplt.rcParams.get('figure.figsize'))
```

观察以下代码：

```python
# Getting the default figure size
import matplotlib.pyplot as myplt

print(myplt.rcParams.get('figure.figsize'))
print(myplt.rcParams['figure.figsize'])
```

输出：

```
[6.4, 4.8]
[6.4, 4.8]
```

注意：以上代码包含在（程序名：`Chap5_Example5.14.py`）中。

在 `matplotlib` 中，图形大小指定为以英寸为单位的宽度和高度的元组。默认情况下，图形大小设置为 `[6.4, 4.8]` 英寸。我们可以通过使用 `myplt.figure()` 函数设置 `figsize` 参数来自定义图形的大小。

可以使用以下方式创建新图形或激活现有图形：

*   `num`：它可以是 `int` 或 `str`，并指定图形的唯一标识符。
*   `figsize`：它是一个元组，指定图形的宽度和高度（以英寸为单位）。

现在，我们将在代码程序名：`Chap5_Example5.15.py` 中自定义折线图创建的图形大小，如下所示：

```python
import matplotlib.pyplot as myplt
import numpy as mynp

myplt.figure(num=1,figsize=(8,4),facecolor='green')
myndarray = mynp.arange(1,6)
myplt.plot(myndarray,myndarray,'o-r')
myplt.show()
```

输出如图 5.13 所示：

![图 5.13](img/Figure_5.13.png)

图 5.13：通过自定义图形大小创建折线图

注意：以上代码包含在（程序名：`Chap5_Example5.15.py`）中。

观察以下代码行：

```python
myplt.figure(num=1,figsize=(8,4),facecolor='green')
```

*   `myplt.figure`：这是 `matplotlib` 库中的一个函数，用于创建新图形。




*   `num=1`：此参数设置图形的编号。它是可选的，如果未指定则默认为 1。

*   `figsize=(8,4)`：此参数设置图形的宽度和高度，单位为英寸。在此例中，宽度为八英寸，高度为四英寸。

*   `facecolor='green'`：此参数设置图形的背景颜色。在此例中，背景颜色被设置为绿色。总体而言，上述代码行创建了一个编号为 1、尺寸为 8x4 英寸、背景颜色为绿色的图形。

现在，我们将在代码程序名 `Chap5_Example5.16.py` 中，通过以下方式自定义图形，为创建等尺寸的折线图做准备：

```python
import matplotlib.pyplot as myplt
import numpy as mynp

myplt.figure(figsize=(4,4),facecolor='green')
myndarray = mynp.arange(1,6)
myplt.plot(myndarray,myndarray,'o-r')
myplt.show()
```

输出结果如 图 5.14 所示：

![](img/Figure_5.14.png)

图 5.14：`Chap5_Example5.16.py` 的输出

注意：前面的代码包含在（程序名：`Chap5_Example5.16.py`）中。

# 在同一图中绘制多条线

让我们看看如何使用 matplotlib 库在同一图中绘制多条线，这将在代码程序名 `Chap5_Example5.17.py` 中演示，如下所示：

```python
# 在同一图中绘制多条线
import matplotlib.pyplot as myplt
import numpy as mynp

x_axis = mynp.arange(1,11)
y_axis1 = x_axis
y_axis2 = x_axis**2
y_axis3 = x_axis**3

myplt.plot(x_axis,y_axis1,'o:r')
myplt.plot(x_axis,y_axis2,'o:g')
myplt.plot(x_axis,y_axis3,'o:b')
# myplt.plot(x_axis,y_axis1,'o:r',x_axis,y_axis2,'o:g',x_axis,y_axis3,'o:b') # 使用单个 plot() 函数绘制 3 条线

myplt.title('Plotting multiple lines in the same plot')
myplt.xlabel('X axis-Value -------')
myplt.ylabel('Y axis-Value -------')
myplt.show()
```

输出结果如 图 5.15 所示：

![](img/Figure_5.15.png)

图 5.15：在同一图中显示多条线的折线图创建

注意：前面的代码包含在（程序名：`Chap5_Example5.17.py`）中。

现在，让我们解释代码以便更好地理解：

*   首先，代码导入必要的库 `matplotlib.pyplot` 和 `numpy`。

*   它使用 `numpy` 的 `arange()` 函数创建一个 x 轴的值数组，值范围从一到十。

*   它创建三个 y 轴数组：`y_axis1`、`y_axis2` 和 `y_axis3`。这些数组是通过对 `x_axis` 数组执行数学运算生成的。

*   代码使用 `matplotlib.pyplot` 中的 `plot()` 函数将这三条线绘制在同一图上。第一个 `plot()` 调用绘制 `y_axis1` 对 `x_axis`，使用带有圆形标记的红色线。

*   第二个 `plot()` 调用绘制 `y_axis2` 对 `x_axis`，使用带有圆形标记的绿色线。

*   第三个 `plot()` 调用绘制 `y_axis3` 对 `x_axis`，使用带有圆形标记的蓝色线。我们也可以在单个 `plot` 函数中绘制三条不同的线。只需取消注释并观察相同的输出。

*   代码使用 `title()` 函数为图表设置标题。

*   它分别使用 `xlabel()` 和 `ylabel()` 函数为 x 轴和 y 轴设置标签。

*   最后，调用 `show()` 函数来显示图表。

注意：如果我们在 `plot` 函数中应用 `linewidth` (`lw`) 属性，它将适用于所有三条线。

## 通过传递单个 ndarray 创建折线图

可以使用单个 `ndarray` 创建图表。考虑以下代码行。

`myplt.plot(myarr1)`，这里，`myarr1` 用于 y 轴值。考虑到 `N`，即 `myarr1` 的数据点大小，从 0 到 `N-1`，x 轴值将由 `matplotlib` 自动生成。我们将在下面演示代码程序名 `Chap5_Example5.18.py`，通过传递单个 `ndarray` 创建折线图：

```python
import matplotlib.pyplot as myplt
import numpy as mynp

myarr1 = mynp.array([20,40,60,80,100])
myplt.figure(figsize=(7,4),facecolor='pink')
myplt.plot(myarr1,'o:r')
#print(help(myplt.title))
myplt.title('Line Plot creation by passing a single ndarray',
            fontfamily='serif',
            fontsize=18,
            fontweight='bold',
            loc='center',
            pad=10,
            color='white',
            backgroundcolor='green')
myplt.xlabel('X axis-Value -------')
myplt.ylabel('Y axis-Value -------')
myplt.show()
```

输出结果如 图 5.16 所示：

![](img/Figure_5.16.png)

图 5.16：通过传递单个 `ndarray` 创建折线图

注意：前面的代码包含在（程序名：`Chap5_Example5.18.py`）中。

在此示例中，`title()` 函数使用以下参数调用：

*   `fontfamily`：指定标题的字体族（在此例中为 `serif`）。

*   `fontsize`：指定标题的字体大小（在此例中为 `18`）。

*   `fontweight`：指定标题的字体粗细（在此例中为 `bold`）。

*   `loc`：指定标题的位置（在此例中为 `center`）。

*   `pad`：指定标题与图表之间的间距（在此例中为 `10`）。

*   `color`：指定标题的字体颜色（在此例中为 `white`）。

*   `backgroundcolor`：指定标题的背景颜色（在此例中为 `green`）。

我们甚至可以自定义 `xlabel` 和 `ylabel`，这部分留给你练习。只需输入 `print(help(myplt.xlabel))` 和 `print(help(myplt.ylabel))` 并尝试它们的参数即可。

## 向图表添加网格线

可以使用 `myplt.grid()` 函数向图表添加网格线。只需输入 `print(help(myplt.grid))` 即可查看上述函数的参数。在以下情况下，网格线可能会/可能不会显示，这在下面的 表 5.4 中进行了解释。这里，我们用 * 表示针对特定行的每个列值为“是”。

如果我们查看下表中的案例编号 1，对于代码 `myplt.grid()`，则在“折线图中是否显示网格线”列值下显示 *，这意味着使用此代码，网格线将显示在折线图中。

| 案例编号 | 代码 | 折线图中是否显示网格线 | 折线图中是否不显示网格线 |
| :--- | :--- | :--- | :--- |
| 1 | `myplt.grid()` | * |  |
| 2 | `myplt.grid()`<br>`myplt.grid()` |  | * |
| 3 | `myplt.grid()`<br>`myplt.grid(color='y')` | *（因为提供了关键字参数） |  |
| 4 | `myplt.grid(visible=True)` | * |  |
| 5 | `myplt.grid(visible=False)` |  | * |

表 5.4：图表中网格线显示的案例研究

现在，我们将在下面演示代码程序名 `Chap5_Example5.19.py`，使用各种情况显示网格线：

```python
import matplotlib.pyplot as myplt
import numpy as mynp

#print(help(myplt.grid))
myarr1 = mynp.array([20,40,60,80,100])

# 创建一个包含子图的图形
myfig, myaxs = myplt.subplots(2, 2)

# 显示网格线可见性的案例-1
myaxs[0, 0].plot(myarr1,'o:r')
myaxs[0, 0].set_title('Subplot 0-0')
myaxs[0, 0].grid()

# 显示网格线可见性的案例-2
myaxs[0, 1].plot(myarr1,'o:r')
myaxs[0, 1].set_title('Subplot 0-1')
myaxs[0, 1].grid()
myaxs[0, 1].grid()

# 显示网格线可见性的案例-3
myaxs[1, 0].plot(myarr1,'o:r')
myaxs[1, 0].set_title('Subplot 1-0')
myaxs[1, 0].grid()
myaxs[1, 0].grid(color='y')

# 显示网格线可见性的案例-4
myaxs[1, 1].plot(myarr1,'o:r')
myaxs[1, 1].set_title('Subplot 1-1')
myaxs[1, 1].grid(visible = True)

# 调整子图之间的间距
myplt.tight_layout()
myplt.show()
```

输出结果如 图 5.17 所示：

![](img/Figure_5.17.png)

图 5.17：使用各种情况创建带网格线的折线图

注意：前面的代码包含在（程序名：`Chap5_Example5.19.py`）中。

现在让我们理解代码以及网格线是如何演示的：

*   代码使用 `matplotlib` 库创建一个包含子图的图形，并在每个子图上显示网格线可见性的不同情况。





## 主要和次要网格线显示

主要和次要网格线可以包含在线图中，以改善数据的视觉表示。横跨绘图的较粗线条代表主要网格线。它们用于突出显示绘图中的重要间隔或划分。坐标轴上的主要刻度通常与主要网格线匹配。绘制在主要网格线之间的较细线条称为次要网格线。它们提供进一步的方向，并有助于定位绘图间隔或较小的划分。坐标轴上的次要刻度通常与次要网格线匹配。网格线将使用哪个属性显示。这里，允许的值是`major`、`minor`或`both`，其默认值是`major`。可以使用`minorticks_on()`函数在坐标轴上显示次要刻度，但显示这些次要刻度可能会降低性能。现在，我们将演示下面的代码程序名称：`Chap5_Example5.20.py`，用于显示主要和次要网格线：

```python
import matplotlib.pyplot as myplt
import numpy as mynp

myarr1 = mynp.array([20,40,60,80,100])
myplt.plot(myarr1,'o-.g',lw=5,markersize=5, mfc='magenta')
myplt.grid(color='r',lw=2)
myplt.minorticks_on()
myplt.grid(which='minor', color='y')
myplt.show()
```

输出如图 5.18 所示：

![](img/Figure_5.18.png)

图 5.18：使用主要和次要网格线创建的线图

注意：前面的代码在（程序名称：`Chap5_Example5.20.py`）中有所涵盖。

现在，让我们理解代码以及主要和次要网格线是如何绘制的：

*   代码将`matplotlib.pyplot`模块导入为`myplt`，将`numpy`模块导入为`mynp`。
*   然后创建一个值为`[20, 40, 60, 80, 100]`的`numpy`数组`myarr1`。
*   代码然后使用`myplt`中的`plot()`函数绘制`myarr1`。
*   该图是一个线图，标记由绿色点表示，并由实线连接。
*   线宽设置为五，标记大小设置为五。
*   标记面颜色设置为品红色。
*   代码然后使用`myplt`中的`grid()`函数向绘图添加网格。
*   网格线为红色，线宽为二。
*   代码使用`myplt`中的`minorticks_on()`函数在绘图上启用次要刻度。
*   代码然后再次使用`grid()`函数向绘图添加次要网格。
*   次要网格线为黄色。
*   最后，代码使用`myplt`中的`show()`函数显示绘图。

## 图例显示到绘图

在`matplotlib`中向线图添加图例至关重要，因为它为理解绘图中表示的数据提供了视觉框架。图例有助于识别绘图中使用的各种线条或标记，并将它们与特定数据或类别联系起来。通过在图例中为每条线或标记添加描述性文本标签，使观众更容易正确理解绘图。它有助于传达有关变量、单位或数据任何其他相关方面的信息。当处理包含多个数据集或变量的复杂绘图时，图例也使得更容易比较绘图中的不同线条或标记。它使得能够更清晰地理解和分析绘制的数据。`legend`函数有三种不同的调用签名，如下所述：

*   `legend()`：此调用签名自动识别带标签的绘图元素，并使用分配给这些元素的标签生成图例。当我们想要显示带有默认标签的图例，并且绘图包含多条线或标记时，它非常有用。
*   `legend(labels)`：我们可以使用此调用签名为绘图部分中的元素指定自定义标签。我们可以通过传递标签列表作为参数来为图例中的每条线或标记分配特定名称。当需要为元素提供描述性或有意义的标签时，这是有利的。
*   `legend(handles, labels)`：此调用签名提供了最大的灵活性，因为它允许用户显式指定图例的句柄（表示线条或标记的对象）和相应的标签。通过传递句柄列表和标签列表，我们可以精确控制绘图元素与其在图例中的标签之间的映射。

让我们演示下面的代码程序名称：`Chap5_Example5.21.py`，用于在线图中显示图例：

```python
import matplotlib.pyplot as myplt
import numpy as mynp

myarr1 = mynp.linspace(0, 2*mynp.pi,100)

# Create a figure with subplots
myfig, myaxs = myplt.subplots(3, 1)

myaxs[0].plot(myarr1, myarr1**2, label='MySquare')
myaxs[0].plot(myarr1, mynp.sin(myarr1), label='MySine')
myaxs[0].plot(myarr1, mynp.cos(myarr1), label='MyCos')
myaxs[0].legend()

myaxs[1].plot(myarr1, myarr1**2)
myaxs[1].plot(myarr1, mynp.sin(myarr1))
myaxs[1].plot(myarr1, mynp.cos(myarr1))
myaxs[1].legend(['MySquare','MySine','MyCos'])

# Create a list of handles and labels
myline1, = myplt.plot(myarr1, myarr1**2)
myline2, = myplt.plot(myarr1, mynp.sin(myarr1))
myline3, = myplt.plot(myarr1, mynp.cos(myarr1))
myhandles = [myline1,myline2,myline3]
mylabels = ['MySquare','MySine','MyCos']

# Add a legend with handles and labels
myaxs[2].legend(myhandles, mylabels)

myplt.show()
```

输出如图 5.19 所示：

![](img/Figure_5.19.png)

图 5.19：使用不同方法显示图例的线图创建

注意：前面的代码在（程序名称：`Chap5_Example5.21.py`）中有所涵盖。

该代码使用`matplotlib`库创建一个包含三个子图的图形。在第一个子图中，它绘制了值数组的平方、正弦和余弦函数。它向此子图添加了图例。在第二个子图中，它绘制了相同的函数，但没有图例。第三个子图使用函数的句柄和标签添加了图例。最后，它显示了图形。

图例位置也可以通过使用`loc`参数在绘图中决定。用于不同位置的代码如下所示：

| 序号 | 字符串位置 | 使用的代码 |
| :--- | :--- | :--- |
| 1 | `'best'` | 0 |
| 2 | `'upper right'` | 1 |
| 3 | `'upper left'` | 2 |
| 4 | `'lower left'` | 3 |
| 5 | `'lower right'` | 4 |
| 6 | `'right'` | 5 |
| 7 | `'center left'` | 6 |
| 8 | `'center right'` | 7 |
| 9 | `'lower center'` | 8 |
| 10 | `'upper center'` | 9 |

表 5.5：绘图中的图例位置显示

图例中的列数可以通过使用`ncol`参数进行自定义。默认情况下，图例中的列数为一。此外，可以通过使用`title`关键字参数显式地向图例添加标题，如下面的代码程序名称：`Chap5_Example5.22.py`所示：




# Matplotlib 绑定与高级绘图

## 图例与坐标轴限制

### 添加图例

```python
import matplotlib.pyplot as myplt
import numpy as mynp

myarr1 = mynp.linspace(0, 2*mynp.pi, 100)

myplt.plot(myarr1, myarr1**2, label='MySquare')
myplt.plot(myarr1, mynp.sin(myarr1), label='MySine')
myplt.plot(myarr1, mynp.cos(myarr1), label='MyCos')

myplt.legend(title="3 different plots", loc=6, ncol=3)
myplt.show()
```

输出如图 5.20 所示：

![图 5.20](img/Figure_5.20.png)

图 5.20：通过添加图例（使用 `title` 和 `ncol` 参数）创建的折线图

> **注意**：以上代码包含在程序 `Chap5_Example5.22.py` 中。

观察以下在示例中演示的代码行：

```python
myplt.legend(title="3 different plots", loc=6, ncol=3)
```

该代码用于在 `matplotlib` 图表中添加图例。图例将有一个标题“3 different plots”，并位于图表的第 6 个位置。图例将有三列。

### 使用 xlim 和 ylim 函数

要指定图表中 x 轴和 y 轴的边界，请使用 `matplotlib` 的 `xlim` 和 `ylim` 函数。它们允许我们指定每个轴上显示的值范围。`xlim` 函数将设置图表中 x 轴的限制。`xlim` 函数的 `left` 和 `right` 参数将分别指定 x 轴的下限和上限。如果未向 `xlim` 函数传递任何参数，则它将充当获取函数；如果传递了参数，则充当设置函数。`ylim` 函数设置图表中 y 轴的限制。`ylim` 函数的 `bottom` 和 `top` 参数分别指定 y 轴的下限和上限。如果未向 `ylim` 函数传递任何参数，则它将充当获取函数；如果传递了参数，则充当设置函数。

让我们使用 `xlim` 和 `ylim` 函数查看 `left`、`right`、`top` 和 `bottom` 的默认值。

只需在 `Chap5_Example5.22.py` 中的 `myplt.show` 之前添加以下代码行：

```python
myleft, myright = myplt.xlim()
mybottom, mytop = myplt.ylim()

print('The Left limit value on the x-axis:', myleft)
print('The Right limit value on the x-axis:', myright)
print('The Bottom limit value on the y-axis:', mybottom)
print('The Top limit value on the y-axis:', mytop)
```

输出：

```
The Left limit value on the x-axis: -0.3141592653589793
The Right limit value on the x-axis: 6.5973445725385655
The Bottom limit value on the y-axis: -3.0237887142754407
The Top limit value on the y-axis: 41.502332190958995
```

> **注意**：完整代码包含在程序 `Chap5_Example5.23.py` 中。

让我们看一个使用 `xlim` 和 `ylim` 函数更改 `left`、`right`、`top` 和 `bottom` 值的示例：

```python
import matplotlib.pyplot as myplt
import numpy as mynp

x_axis = mynp.arange(1, 16)
y_axis = x_axis**3

myplt.plot(x_axis, y_axis, 'o:r', alpha=0.6)  # mlc form with alpha = 0.2
myplt.title('Cube Function Line Plot')
myplt.xlabel('X axis-Value -------')
myplt.ylabel('Cube of Y axis-Value -------')
myplt.grid()

myleft, myright = myplt.xlim()
mybottom, mytop = myplt.ylim()

print('The default Left limit value on the x-axis:', myleft)
print('The default Right limit value on the x-axis:', myright)
print('The default Bottom limit value on the y-axis:', mybottom)
print('The default Top limit value on the y-axis:', mytop)

# setting the new limit values
myplt.xlim(left=0.7, right=10)
myplt.ylim(bottom=20, top=3000)

myplt.show()
```

输出如图 5.21 所示：

![图 5.21](img/Figure_5.21.png)

图 5.21：使用 `xlim` 和 `ylim` 函数创建的折线图

参考以下解释以更好地理解：

*   x 轴上的默认左限制值：0.29999999999999993
*   x 轴上的默认右限制值：15.7
*   y 轴上的默认下限制值：167.70000000000002
*   y 轴上的默认上限制值：3543.7

> **注意**：以上代码包含在程序 `Chap5_Example5.24.py` 中。

## 对数缩放与线性缩放

有一种称为线性缩放的方式，其中给定轴上任意两个连续点之间存在固定差值。这里，数据集值分布在一个较小的范围内。如果需要数据集值在一个较大的范围内，那么我们将采用对数缩放。这里，给定轴上任意两个连续点之间没有固定差值，而是以十的倍数变化。

我们将使用 `myplt.xscale()` 和 `myplt.yscale()` 函数来设置 x 轴和 y 轴的缩放。这些函数将允许我们通过改变轴的缩放来控制数据沿每个轴的显示方式，如代码程序 `Chap5_Example5.25.py` 中所示：

```python
import matplotlib.pyplot as myplt
import numpy as mynp

x_axis = mynp.arange(100000)
y_axis = mynp.arange(100000)

myplt.plot(x_axis, y_axis)
myplt.grid()
myplt.xscale('linear')
myplt.yscale('log')
myplt.title('Plot of Linear vs Log')
myplt.xlabel('Linear -------')
myplt.ylabel('Log -------')
myplt.show()
```

输出如图 5.22 所示：

![图 5.22](img/Figure_5.22.png)

图 5.22：使用对数和线性缩放创建的折线图

> **注意**：以上代码包含在程序 `Chap5_Example5.25.py` 中。

## 面向对象编程方法

让我们看一个使用面向对象编程方法创建折线图的示例：

```python
import matplotlib.pyplot as myplt
import numpy as mynp

my_x = mynp.arange(1, 21)
my_y = my_x ** 3

# figure object creation ------------------------------
# print(help(myplt.figure))
myfig = myplt.figure()

# axis object creation ---------------------------
my_axes = myfig.add_subplot(111)  # 1 row, 1 column, plot number 1

# graph plotting ---------------------------
my_axes.plot(my_x, my_y)

# axes properties setting ---------------------------
my_axes.set(xlabel='X axis values', ylabel="Y axis values", title='Cubic Plot')
my_axes.grid()

myplt.show()
```

输出如图 5.23 所示：

![图 5.23](img/Figure_5.23.png)

图 5.23：使用面向对象编程方法创建的折线图

> **注意**：以上代码包含在程序 `Chap5_Example5.26.py` 中。

提供的代码使用 Python 中的 `matplotlib` 库创建立方函数的图表。它使用 `numpy` 的 `arange` 函数生成从 1 到 20 的 x 值数组，并通过将每个 x 值提升到三次方来计算相应的 y 值。然后，代码创建一个图形对象、一个轴对象，并使用 `plot` 函数绘制图表。它设置轴的属性，如标签和标题，并启用网格。最后，它显示图表。

## 结论

在本章中，我们学习了广泛的 Python 数据可视化工具和技术，这些工具和技术使我们能够将数据生动地呈现出来。我们首先全面了解了使用 `numpy` 创建折线图。然后，我们探索了通过传递两个 `ndarray` 创建折线图的基础知识，本章进而介绍了高级技术，如自定义线条样式、颜色和标记。读者将学习向图表中添加基本元素，包括标题、轴标签和图例，从而增强其可视化的可解释性。本章探讨了 `alpha`、`linewidth`、`markersize` 和 `markerfacecolor` 等属性，以便更精细地控制图表外观。包含自定义图形大小、在同一图表中绘制多条线以及添加网格线的技术，增加了读者的技能库。此外，使用 `xlim` 和 `ylim` 函数将允许专注于特定的数据范围。本章最后实际概述了设置颜色、标记和线条样式属性的快捷方式。总的来说，本章为初学者提供了创建和自定义折线图进行数据可视化所需的基础知识。



在下一章中，我们将学习`matplotlib`中的条形图、饼图、直方图、散点图和子图，这对于在不同类型的数据和分析任务中进行有效的数据可视化至关重要。条形图适用于比较分类数据，饼图用于显示比例或百分比，直方图用于可视化连续变量的分布，散点图用于探索两个连续变量之间的关系，子图则用于在单个图形中组织多个图表。

要点回顾

*   折线图可视化连续数据的趋势，用户可以使用`matplotlib`创建它们。

*   通过传递两个`ndarray`或单个`ndarray`来创建折线图。

*   使用`myplt.title()`、`myplt.xlabel()`和`myplt.ylabel()`等函数添加标题、x 轴标签和 y 轴标签来自定义折线图。

*   高级折线图涉及设置`linestyle`、`color`和`alpha`等属性来控制线条外观。

*   你可以使用`color`参数更改默认线条颜色。

*   使用快捷代码设置`color`、`marker`和`linestyle`。

*   使用`linewidth`调整线条粗细，使用`markersize`调整标记大小。

*   使用`markerfacecolor`控制标记面颜色。

*   使用`myplt.figure()`自定义图形大小。

*   使用多个`myplt.plot()`命令在同一图表中绘制多条线。

*   使用`myplt.grid()`添加网格线，并使用`myplt.grid(which='both')`指定主网格线和次网格线。

*   使用`myplt.legend()`为带标签的线条显示图例。

*   使用`myplt.xlim()`和`myplt.ylim()`设置特定的轴限制。

问题

1.  一些流行的 Python 数据可视化工具有哪些？

2.  如何在 Python 中创建折线图？

3.  在高级折线图中可以自定义哪些属性？

4.  如何为折线图添加标题、`xlabel`和`ylabel`？

5.  折线图中`linestyle`属性的用途是什么？

6.  如何更改折线图中线条的颜色？

7.  Python 折线图中线条的默认颜色是什么？

8.  如何以快捷方式为折线图设置`color`、`marker`和`linestyle`？

9.  折线图中的`alpha`属性控制什么？

10. 如何在折线图中自定义图形大小？

加入我们的书籍 Discord 空间

加入书籍的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

[`discord.bpbonline.com`](https://discord.bpbonline.com)

![](img/fm1.png)

# 第 6 章 使用 Matplotlib 通过多种可视化图表绘制数据

引言

在上一章中，我们已经了解了折线图。现在，在本章关于使用`matplotlib`进行数据可视化的内容中，我们将探索各种类型的图表，从垂直条形图或简单条形图开始。讨论将包括自定义选项，如更改每个条形的颜色、宽度、底部位置和对齐方式，以及添加标签的见解。本章还将探讨水平条形图、堆叠条形图和分组条形图。探索将扩展到用于表示比例的饼图、用于可视化数据分布的直方图以及用于描述变量之间关系的散点图。`matplotlib`中的子图提供了一个有价值的工具，用于在单个图形中创建包含多个图表的综合可视化，增强了所呈现信息的清晰度和连贯性。总的来说，多样化的主题满足了数据分析师和科学家在有效沟通和解释数据方面的各种需求。每个图表都将提供全面的概述，确保彻底理解可用于有效数据表示和分析的功能和自定义选项。

结构

在本章中，我们将讨论以下主题：

*   条形图

*   垂直条形图和简单条形图：

*   水平条形图

*   堆叠条形图

*   饼图

*   直方图

*   散点图

*   `matplotlib`中的子图

目标

在本章结束时，读者将了解条形图，其中将解释各个方面，如更改单个条形的颜色、宽度、底部位置、左对齐和右对齐，以及为条形添加标签。我们还将深入探讨水平、堆叠（垂直和水平）和分组条形图，为我们提供对条形图变体的全面理解。此外，我们将掌握在`matplotlib`中创建图表、直方图、散点图和子图，为读者配备用于 Python 中数据可视化和分析的通用工具包。

条形图

分类数据可视化的一个例子是条形图，通常称为条形图。矩形条用于表示数据，每个条形的长度或高度反映其代表的值。可以使用著名的 Python 数据可视化工具包`matplotlib`的`myplt.bar()`函数来生成条形图。定义条形位置和高度所需的参数被传递给此函数。因此，在条形图中，数据以条形的形式表示，这与折线图不同，折线图中数据点由标记表示，并通过线连接。

要使用`matplotlib`创建条形图，请按照以下步骤操作：

1.  导入：需要导入所需的库。

2.  准备数据：我们需要以列表或数组的形式拥有要可视化的数据。

3.  创建条形图：要创建条形图，请使用`myplt.bar()`函数。条形的 x 坐标（位置）和相应的高度是此函数的参数。通过指定更多参数，也可以自定义图表的外观。

4.  自定义图表（可选）：我们可以使用`matplotlib`提供的各种函数添加标签、标题、更改颜色并修改图表的其他方面。

5.  保存或显示图表：最后，使用`myplt.savefig()`将其保存到文件，或使用`myplt.show()`函数显示图表。

让我们通过示例讨论不同类型的条形图。

垂直条形图和简单条形图

垂直条将用于表示数据。这里，每个垂直条代表一个单独的类别。条形的高度和长度由其代表的值决定。

条形的宽度通常是固定的；但是，我们可以自定义它。这里的默认宽度是 0.8。通过使用`bar()`函数，可以创建条形图。请参考以下代码程序名称：`Chap6_Example6.1.py`以更好地理解：

```
bar(x, height, width=0.8, bottom=None, *, align='center', data=None, **kwargs)
```

```
import matplotlib.pyplot as myplt

#print(help(myplt.bar))

my_cricketers = ['Sachin','Virat','Ricky','Sangakarra','Jacques'] # x 轴值

my_centuries = [100,76,71,63,62] #条形的高度，y 轴值

myplt.bar(my_cricketers,my_centuries)

myplt.xlabel('Cricketer Name',color='b',fontsize=15)

myplt.ylabel('Number of Centuries',color='g',fontsize=15)

myplt.title('Cricketer wise number of centuries',color='r',fontsize=15)

myplt.show()
```

输出如图 6.1 所示：

![](img/Figure_6.1.png)

图 6.1：`Chap6_Example6.1.py`的输出

注意：前面的代码在（程序名称：`Chap6_Example6.1.py`）中介绍。

该代码使用`matplotlib`库创建了一个条形图，表示不同板球运动员获得的世纪得分数量。我们现在将逐行解释代码：

*   代码将`matplotlib.pyplot`模块导入为`myplt`。

*   `my_cricketers`列表包含板球运动员的姓名，这些姓名将显示在条形图的 x 轴上。




`my_centuries`列表包含每位板球运动员的世纪得分，这将作为条形图中 y 轴上条形的高度。

调用`myplt.bar()`函数，传入`my_cricketers`和`my_centuries`列表作为参数来创建条形图。

`myplt.xlabel()`函数用于设置 x 轴的标签，颜色设置为蓝色，字体大小设置为 15。

`myplt.ylabel()`函数用于设置 y 轴的标签，颜色设置为绿色，字体大小设置为 15。

`myplt.title()`函数用于设置条形图的标题，颜色设置为红色，字体大小设置为 15。

调用`myplt.show()`函数来显示条形图。

我们可以自定义条形图中的几个元素，下面将通过一些示例进行解释：

更改每个条形的颜色

让我们看一个关于每个条形不同颜色值的示例，该示例在代码程序名`Chap6_Example6.2.py`中提及，如下所示：

```python
import matplotlib.pyplot as myplt

my_cricketers = ['Sachin','Virat','Ricky','Sangakarra','Jacques'] # x-axis values

my_centuries = [100,76,71,63,62] #height of bars, y-axis values

mycolorlist = ['r','b','g','orange','k']

myplt.bar(my_cricketers,my_centuries,color = mycolorlist)

myplt.xlabel('Cricketer Name',color='b',fontsize=15)

myplt.ylabel('Number of Centuries',color='g',fontsize=15)

myplt.title('Cricketer wise number of centuries',color='r',fontsize=15)

myplt.show()
```

输出如图 6.2 所示：

![](img/Figure_6.2.png)

图 6.2：`Chap6_Example6.2.py`的输出

注意：前面的代码在（程序名：`Chap6_Example6.2.py`）中涵盖。

在前面的代码中，我们将重点关注以下两行及其解释：

*   `mycolorlist = ['r','b','g','orange','k']`：此行创建了一个名为`mycolorlist`的列表，其中包含用于图中条形的颜色。颜色由其各自的缩写表示：`r`代表红色，`b`代表蓝色，`g`代表绿色，`orange`代表橙色，`k`代表黑色。

*   `myplt.bar(my_cricketers, my_centuries, color = mycolorlist)`：此行通过使用`matplotlib`库中的`bar`函数创建条形图。它接受以下三个参数：
    *   `my_cricketers`：这是要绘制在 x 轴上的板球运动员姓名列表。
    *   `my_centuries`：这是每位板球运动员的世纪得分列表，它将决定条形的高度。
    *   `color = mycolorlist`：这指定了用于条形的颜色。每个条形将根据其在列表中的位置从`mycolorlist`中分配一种颜色。

从图中我们可以看到，默认情况下每个条形的对齐方式是居中。

更改每个条形的宽度

让我们看一个关于每个条形不同宽度值的示例，该示例在代码程序名`Chap6_Example6.3.py`中提及，如下所示：

```python
import matplotlib.pyplot as myplt

my_cricketers = ['Sachin','Virat','Ricky','Sangakarra','Jacques'] # x-axis values

my_centuries = [100,76,71,63,62] #height of bars, y-axis values

mywidthlist= [0.9,0.8,0.7,0.6,0.5]

myplt.bar(my_cricketers,my_centuries,width = mywidthlist)

myplt.xlabel('Cricketer Name',color='b',fontsize=15)

myplt.ylabel('Number of Centuries',color='g',fontsize=15)

myplt.title('Cricketer wise number of centuries',color='r',fontsize=15)

myplt.show()
```

输出如图 6.3 所示：

![](img/Figure_6.3.png)

图 6.3：`Chap6_Example6.3.py`的输出

注意：前面的代码在（程序名：`Chap6_Example6.3.py`）中涵盖。

在前面的代码中，我们将重点关注以下两行，其解释如下：

*   `mywidthlist`列表定义为值`[0.9, 0.8, 0.7, 0.6, 0.5]`。此列表决定了条形图中每个条形的宽度。

*   `myplt.bar(my_cricketers, my_centuries, width = mywidthlist)`：此`myplt.bar()`函数被调用，传入三个参数：`my_cricketers`、`my_centuries`和`width`。
    *   `my_cricketers`是一个包含板球运动员姓名的列表。
    *   `my_centuries`是一个包含每位板球运动员世纪得分的列表。
    *   `width`被设置为`mywidthlist`，它决定了图中每个条形的宽度。

*   `myplt.bar()`函数使用提供的参数创建条形图。每个条形的高度代表每位板球运动员的世纪得分，宽度由`mywidthlist`中的值决定。

更改每个条形的底部

我们将查看一个关于每个条形不同底部值的示例，该示例在代码程序名`Chap6_Example6.4.py`中提及，如下所示：

```python
import matplotlib.pyplot as myplt

my_cricketers = ['Sachin','Virat','Ricky','Sangakarra','Jacques'] # x-axis values

my_centuries = [100,76,71,63,62] #height of bars, y-axis values

mybottomlist= [40,30,20,10,0]

myplt.bar(my_cricketers,my_centuries,bottom = mybottomlist)

myplt.xlabel('Cricketer Name',color='b',fontsize=15)

myplt.ylabel('Number of Centuries',color='g',fontsize=15)

myplt.title('Cricketer wise number of centuries',color='r',fontsize=15)

myplt.show()
```

输出如图 6.4 所示：

![](img/Figure_6.4.png)

图 6.4：`Chap6_Example6.4.py`的输出

注意：前面的代码在（程序名：`Chap6_Example6.4.py`）中涵盖。

在前面的代码中，我们将重点关注以下两行及其解释：

*   创建了变量`mybottomlist`并赋值为一个值列表`[40, 30, 20, 10, 0]`。

*   `myplt.bar(my_cricketers, my_centuries, bottom = mybottomlist)`，然后代码通过传入变量`my_cricketers`和`my_centuries`作为要绘制的数据来调用`matplotlib`库中的`bar`函数。

*   这里，`bottom`参数被设置为`mybottomlist`，这意味着条形将从列表中指定的值开始。

左对齐每个条形

现在，让我们查看一个关于每个条形左对齐的示例，该示例在代码程序名`Chap6_Example6.5.py`中提及，如下所示：

```python
import matplotlib.pyplot as myplt

my_cricketers = ['Sachin','Virat','Ricky','Sangakarra','Jacques'] # x-axis values

my_centuries = [100,76,71,63,62] #height of bars, y-axis values

myplt.bar(my_cricketers,my_centuries,align='edge') # left alignment

myplt.xlabel('Cricketer Name',color='b',fontsize=15)

myplt.ylabel('Number of Centuries',color='g',fontsize=15)

myplt.title('Cricketer wise number of centuries',color='r',fontsize=15)

myplt.show()
```

输出如图 6.5 所示：

![](img/Figure_6.5.png)

图 6.5：`Chap6_Example6.5.py`的输出

注意：前面的代码在（程序名：`Chap6_Example6.5.py`）中涵盖。

在代码行`myplt.bar(my_cricketers,my_centuries,align='edge')`中，这里的`align`参数被设置为`edge`，这意味着条形将与 x 轴刻度线左对齐。

右对齐每个条形

如果我们在上面提到的代码行中添加`width = -0.8`，那么条形将与 x 轴刻度线右对齐。请观察下面的代码程序名`Chap6_Example6.6.py`，它演示了右对齐的用法：

```python
import matplotlib.pyplot as myplt

my_cricketers = ['Sachin','Virat','Ricky','Sangakarra','Jacques'] # x-axis values

my_centuries = [100,76,71,63,62] #height of bars, y-axis values

mycolorlist=['r','b','g','pink','k']

myplt.bar(my_cricketers,my_centuries, width=-0.8 ,align='edge', color=mycolorlist) # right alignment

myplt.xlabel('Cricketer Name',color='b',fontsize=15)

myplt.ylabel('Number of Centuries',color='g',fontsize=15)

myplt.title('Cricketer wise number of centuries',color='r',fontsize=15)

myplt.xticks(my_cricketers, rotation=30)

myplt.tight_layout()

myplt.grid(axis='y')

myplt.show()
```

输出如图 6.6 所示：

![](img/Figure_6.6.png)




图 6.6：`Chap6_Example6.6.py` 的输出

注意：完整代码见（程序名：`Chap6_Example6.6.py`）。

以下代码片段使用 `matplotlib.pyplot` 库中的 `xticks` 函数来设置图表的 x 轴刻度标签。`rotation=30` 参数用于将刻度标签旋转 30 度。

```python
myplt.xticks(my_cricketers, rotation=30)
```

随后调用 `tight_layout` 函数，自动调整子图参数以适应图表区域：

```python
myplt.tight_layout()
```

`grid` 函数用于在图表的 y 轴上显示网格线，如下所示：

```python
myplt.grid(axis='y')
```

## 通过标签增强条形图可视化

现在，我们将探讨一些为条形图添加标签的方法。

### 使用 `text()` 函数

此函数用于在 matplotlib 图表中添加文本。`text()` 函数接受多个参数来指定文本的位置、内容和样式。请参考以下代码（程序名：`Chap6_Example6.7.py`）以更好地理解：

```python
text(x, y, s, fontdict=None, **kwargs)
```

```python
import matplotlib.pyplot as myplt

my_cricketers = ['Sachin','Virat','Ricky','Sangakarra','Jacques'] # x 轴值

my_centuries = [100,76,71,63,62] #条形高度，y 轴值

mycolorlist=['r','b','g','pink','k']

myplt.bar(my_cricketers,my_centuries, color=mycolorlist) # 右对齐

myplt.xlabel('Cricketer Name',color='b',fontsize=15)

myplt.ylabel('Number of Centuries',color='g',fontsize=15)

myplt.title('Cricketer wise number of centuries',color='r',fontsize=15)

myplt.xticks(my_cricketers, rotation=30)

myplt.tight_layout()

# print(help(myplt.text))

for loop in range(len(my_cricketers)):

    myplt.text(my_cricketers[loop], my_centuries[loop]+1, my_centuries[loop], ha='center', color='brown')

myplt.show()
```

输出如 图 6.7 所示：

![](img/Figure_6.7.png)

图 6.7：`Chap6_Example6.7.py` 的输出

注意：以上代码见（程序名：`Chap6_Example6.7.py`）。

我们在此关注以下代码：

```python
for loop in range(len(my_cricketers)):

    myplt.text(my_cricketers[loop], my_centuries[loop]+1, my_centuries[loop], ha='center', color='brown')
```

给定的代码使用 `for` 循环遍历一个范围，该范围的长度等于名为 `my_cricketers` 的列表的长度。在每次迭代中，代码使用 `myplt` 库中的 `text` 函数向图表添加文本。添加的文本由 `my_cricketers` 列表中的板球运动员姓名和 `my_centuries` 列表中对应的世纪数（指单场得分 100 分）组成。文本被定位在图表数据点的上方，世纪数增加了一，以提高可见性。文本水平居中并显示为棕色。

### 使用 `annotate()` 函数

此函数用于在 matplotlib 图表中添加注释。`annotate()` 函数接受多个参数来指定注释的位置、内容和样式。请参考语法和以下代码（程序名：`Chap6_Example6.8.py`）以更好地理解：

```python
annotate(text, xy, xytext=None, xycoords='data', textcoords=None, arrowprops=None, annotation_clip=None, **kwargs)
```

```python
import matplotlib.pyplot as myplt

my_cricketers = ['Sachin','Virat','Ricky','Sangakarra','Jacques'] # x 轴值

my_centuries = [100,76,71,63,62] #条形高度，y 轴值

mycolorlist=['r','b','g','pink','k']

myplt.bar(my_cricketers,my_centuries, color=mycolorlist) # 右对齐

myplt.xlabel('Cricketer Name',color='b',fontsize=15)

myplt.ylabel('Number of Centuries',color='g',fontsize=15)

myplt.title('Cricketer wise number of centuries',color='r',fontsize=15)

myplt.xticks(my_cricketers, rotation=30)

myplt.tight_layout()

#print(help(myplt.annotate))

for loop in range(len(my_centuries)):

    myplt.annotate(f'{my_centuries[loop]}C', (my_cricketers[loop], my_centuries[loop]+5), ha='center',color='brown', backgroundcolor='yellow')

myplt.show()
```

输出如 图 6.8 所示：

![](img/Figure_6.8.png)

图 6.8：`Chap6_Example6.8.py` 的输出

注意：以上代码见（程序名：`Chap6_Example6.8.py`）。

让我们讨论以下代码：

```python
for loop in range(len(my_centuries)):

    myplt.annotate(f'{my_centuries[loop]}C', (my_cricketers[loop], my_centuries[loop]+5), ha='center', color='brown', backgroundcolor='yellow')
```

在此代码中，`myplt.annotate()` 函数使用了 f-string 来格式化注释文本。`str()` 函数用于将世纪数转换为字符串，并通过 f-string 格式 `{my_centuries[loop]}C` 在其后附加 `C`。这将在注释文本中显示世纪数后跟 `C`。

### 水平条形图

在 matplotlib 中，水平条形图常用于对比不同类别或组别与单个数值的关系。当我们想直观地显示每个类别或组别的大小或范围时，它非常有用。通常，当我们有较长的类别标签或希望强调被比较值之间的差异时，水平条形图效果很好。如果标签很长或需要描绘很多数字，我们应该使用水平条形图而不是垂直条形图。我们将使用 `barh()` 函数。这里，数据将以水平条形的形式表示。每个条形对应一个单独的类别。数据值将显示在 x 轴上，而类别将绘制在 y 轴上。条形的宽度和长度与其代表的值成比例。虽然我们可以自定义这个值，但默认高度为 0.8。

因此，以下元素发生了交换：

*   垂直变为水平

*   width 变为 height

*   height 变为 width

*   bar 变为 barh

*   bottom 变为 left

请参考语法和以下代码（程序名：`Chap6_Example6.9.py`）以更好地理解：

```python
barh(y, width, height=0.8, left=None, *, align='center', data=None, **kwargs)
```

```python
import matplotlib.pyplot as myplt

my_cricketers = ['Sachin', 'Virat', 'Ricky', 'Sangakarra', 'Jacques']

my_centuries = [100, 76, 71, 63, 62]

mycolorlist = ['r', 'b', 'g', 'pink', 'k']

myplt.barh(my_cricketers, my_centuries, color=mycolorlist) # 水平条形图

myplt.ylabel('Cricketer Name', color='b', fontsize=15)

myplt.xlabel('Number of Centuries', color='g', fontsize=15)

myplt.title('Cricketer-wise Number of Centuries', color='r', fontsize=15)

myplt.xticks(rotation=30)

myplt.tight_layout()

for loop in range(len(my_centuries)):

    myplt.annotate(f'{my_centuries[loop]}C', (my_centuries[loop], loop),

                   ha='center', color='brown', backgroundcolor='yellow')

myplt.show()
```

输出如 图 6.9 所示：

![](img/Figure_6.9.png)

图 6.9：`Chap6_Example6.9.py` 的输出

注意：以上代码见（程序名：`Chap6_Example6.9.py`）。

我们将讨论当前代码中讨论的两行。第一行代码如下：

```python
myplt.barh(my_cricketers, my_centuries, color=mycolorlist)
```

这行代码使用 Matplotlib 的 `barh` 函数创建一个水平条形图，其中 `my_cricketers` 是 y 轴上的标签，`my_centuries` 决定条形的高度，`mycolorlist` 决定条形的颜色。

我们需要关注的另一行代码如下：

```python
myplt.xticks(rotation=30)
```

这里，`xticks` 是一个用于自定义 x 轴刻度位置和标签的函数。

`rotation=30` 是传递给 `xticks` 的一个参数，它指定了 x 轴刻度标签的旋转角度（以度为单位）。在这种情况下，它将 x 轴刻度标签旋转了 30 度。

这行代码将 x 轴刻度标签旋转 30 度，以便在标签较长或相互重叠时使其更易于阅读。当 x 轴标签是字符串时（例如您的情况，板球运动员的姓名显示在 x 轴上），通常会使用此方法。



# 堆叠条形图

堆叠条形图是数据可视化中的一种宝贵工具，当需要在单个条形内比较多个类别时尤为适用。它特别适合用于展示数据集中不同变量的分布或构成。每个子类别将被绘制在其他子类别之上。

这种图表类型允许用户不仅可视化每个类别的总值，还能看到该总值内各个子类别的个体贡献。这种能力有助于理解不同变量之间的相对比例和模式。

例如，用户可以使用堆叠条形图来描绘各种产品在每个月的销售表现。在这种情况下，每个条形代表总销售额，并被细分为多个部分，每个部分代表特定产品的销售额。

总之，堆叠条形图擅长同时呈现多个类别的整体和复杂方面。这使得比较和分析复杂数据集变得容易得多，为数据提供了有价值的见解。

堆叠条形图可以与`bar()`或`barh()`函数一起使用，即垂直或水平方向。

垂直堆叠条形图的示例在代码程序名中演示：`Chap6_Example6.10.py`，如下所示：

```python
import matplotlib.pyplot as myplt

myallround_cricketers=['Jacques Kallis','SIr Garifield Sobers','Imran Khan','Ian Botham','Kapil Dev','Sir Richard Hadlee','Sanath Jayasuriya','Andrew Flintoff','Shaun Pollock','Sakib Al Hasan']

my_runs=[25528,8032,7516,7313,9031,4875,21032,7315,7386,11955]

my_wickets=[577,236,544,528,687,589,440,400,829,576]

myplt.bar(myallround_cricketers,my_runs,color='r', label='Runs')

myplt.bar(myallround_cricketers, my_wickets,bottom=my_runs, color='g', label='Wickets')

myplt.xticks(myallround_cricketers, rotation=90)

for i in range(len(myallround_cricketers)):

myplt.text(myallround_cricketers[i],(my_runs[i]/2),str(my_runs[i]), ha='center',color='black',weight=1000)

myplt.text(myallround_cricketers[i],(my_runs[i]+my_wickets[i]/2),str(my_wickets[i]), ha='center',color='black',weight=1000)

myplt.legend()

myplt.tight_layout()

myplt.show()
```

输出结果如图 6.10 所示：

![](img/Figure_6.10.png)

图 6.10：`Chap6_Example6.10.py`的输出

注意：前面的代码在（程序名：`Chap6_Example6.10.py`）中有所介绍。

我们提供的代码使用了 Python 中的`matplotlib`库来创建条形图。以下是每行代码功能的分解：

*   `import matplotlib.pyplot as myplt`：这行代码从`matplotlib`库中导入`pyplot`模块，并为其分配别名`myplt`。

*   `myallround_cricketers`：这是一个字符串列表，代表板球运动员的名字。

*   `my_runs`：这是一个整数列表，代表每位板球运动员的得分。

*   `my_wickets`：这是一个整数列表，代表每位板球运动员的三柱门数。

*   `myplt.bar(myallround_cricketers, my_runs, color='r', label='Runs')`：这行代码创建一个条形图，x 轴为板球运动员的名字，y 轴为得分，并将条形颜色设为红色。它还在图例中添加了标签`Runs`。

*   `myplt.bar(myallround_cricketers, my_wickets, bottom=my_runs, color='g', label='Wickets')`：这行代码在之前的条形之上创建另一组条形，代表三柱门数。`bottom`参数指定这些条形应从前一个条形的高度开始。这些条形被赋予绿色，并在图例中添加了标签`Wickets`。

*   `myplt.xticks(myallround_cricketers, rotation=90)`：这行代码将 x 轴刻度标签设置为板球运动员的名字，并旋转 90 度以防止重叠。

*   `for i in range(len(myallround_cricketers))`：这行代码设置一个循环，遍历`myallround_cricketers`列表的索引。`len(myallround_cricketers)`函数返回列表的长度，`range()`生成从零到`len(myallround_cricketers)-1`的数字序列。

*   `myplt.text(myallround_cricketers[i], (my_runs[i]/2), str(my_runs[i]), ha='center', color='black', weight=1000)`：这行代码向条形图添加文本标签。使用`myplt.text()`函数添加文本标签。第一个参数是 x 坐标（板球运动员的名字），第二个参数是 y 坐标（得分的一半），第三个参数是要显示的文本（得分），其余参数指定格式选项，如水平对齐（`ha='center'`）、文本颜色（`color='black'`）和字体粗细（`weight=1000`）。

*   `myplt.text(myallround_cricketers[i],(my_runs[i]+my_wickets[i]/2), str(my_wickets[i]), ha='center', color='black', weight=1000)`：这行代码向条形图添加另一个文本标签。与前一行类似，它指定板球运动员的名字为 x 坐标，y 坐标为得分与三柱门数一半之和，要显示的文本为三柱门数，并使用相同的格式选项。

*   `myplt.legend()`：这行代码向图表添加图例。

*   `myplt.tight_layout()`：这行代码调整图表布局以避免元素重叠。

*   `myplt.show()`：这行代码在屏幕上显示图表。

水平堆叠条形图的示例在代码程序名中演示：`Chap6_Example6.11.py`，如下所示：

```python
import matplotlib.pyplot as myplt

myallround_cricketers = ['Jacques Kallis', 'SIr Garifield Sobers', 'Imran Khan', 'Ian Botham', 'Kapil Dev','Sir Richard Hadlee', 'Sanath Jayasuriya', 'Andrew Flintoff', 'Shaun Pollock', 'Sakib Al Hasan']

my_runs = [25528, 8032, 7516, 7313, 9031, 4875, 21032, 7315, 7386, 11955]

my_wickets = [577, 236, 544, 528, 687, 589, 440, 400, 829, 576]

fig, ax = myplt.subplots()

# Plot the runs

ax.barh(myallround_cricketers, my_runs, color='r', label='Runs')

# Plot the wickets on top of runs

ax.barh(myallround_cricketers, my_wickets, left=my_runs, color='g', label='Wickets')

ax.set_xlabel('Performance')

ax.set_title('Performance of All-Round Cricketers')

ax.set_xticks(range(0, 30001, 5000))

ax.invert_yaxis() # Invert the y-axis to display the top performer at the top

ax.legend()

for i in range(len(myallround_cricketers)):

ax.text(my_runs[i] + my_wickets[i] + 100, i, str(my_wickets[i]), ha='center', va='center', color='black', weight='bold')

ax.text(my_runs[i] / 2, i, str(my_runs[i]), ha='center', va='center', color='black', weight='bold')

myplt.tight_layout()

myplt.show()
```

输出结果如图 6.11 所示：

![](img/Figure_6.11.png)

图 6.11：`Chap6_Example6.11.py`的输出

注意：前面的代码在（程序名：`Chap6_Example6.11.py`）中有所介绍。

提供的代码通过使用`Matplotlib`创建水平堆叠条形图，以可视化全能板球运动员的表现。它比较了每位运动员的得分和三柱门数统计数据，运动员名字位于 y 轴。图表以红色显示得分，以绿色显示三柱门数，两者堆叠在一起。y 轴被反转，以将表现最佳者置于图表顶部。得分和三柱门数的文本标签被添加到条形上，并调整了位置以防止重叠。图表包含标签、标题以及 x 轴上的自定义刻度线，以增强可读性并帮助理解板球运动员的全能表现。

## 其他条形图



# Matplotlib 中的图表类型

## 分组条形图

使用 Python 的 `matplotlib` 库制作的分组条形图是一种将多个条形并排分组在每个类别中的可视化表示。其价值在于能够有效地呈现和对比不同类别中的各种数据集。通过将条形分组，它简化了对这些类别之间关系和差异的检查和解释。当用户希望比较不同组或子类别中的数据时，这种图表类型尤其有利。

假设我们有关于不同地区各种产品销售业绩的数据。使用分组条形图允许用户直观地评估每个地区的产品销售情况，从而有助于识别数据中的模式、趋势和波动。

`matplotlib` 为分组条形图提供了广泛的自定义选项，允许用户微调颜色、标签、标题和其他视觉元素以满足特定要求。这种适应性使用户能够将 `matplotlib` 作为数据可视化和分析的强大工具。分组条形图可以通过使用 `bar()` 或 `barh()` 函数来创建。请观察以下代码（程序名：`Chap6_Example6.12.py`）以获得清晰的理解：

```python
import matplotlib.pyplot as myplt
import numpy as mynp

myallround_cricketers=['Jacques Kallis','SIr Garifield Sobers','Imran Khan','Ian Botham','Kapil Dev'
,'Sir Richard Hadlee','Sanath Jayasuriya','Andrew Flintoff','Shaun Pollock','Sakib Al Hasan']

my_runs=[25528,8032,7516,7313,9031,4875,21032,7315,7386,11955]
my_wickets=[577,236,544,528,687,589,440,400,829,576]

myxpos=mynp.arange(len(myallround_cricketers))
mywidth=0.3

myplt.bar(myxpos,my_runs,color='r', label='Runs', width=mywidth)
myplt.bar(myxpos + mywidth, my_wickets, color='g', label='Wickets', width=mywidth)

myplt.xticks(myxpos+(mywidth/2), myallround_cricketers, rotation=90)
myplt.legend(['Runs','Wickets'])

for i in range(len(myallround_cricketers)):
    myplt.text(myxpos[i], my_runs[i] + 10 , my_runs[i], ha='center', color='black', weight=1000)
    myplt.text(myxpos[i]+mywidth, my_wickets[i] + 5 , my_wickets[i], ha='center', color='black', weight=1000)

myplt.tight_layout()
myplt.show()
```

输出如 图 6.12 所示：

![图 6.12](img/Figure_6.12.png)

**图 6.12**：`Chap6_Example6.12.py` 的输出

**注意**：前面的代码在（程序名：`Chap6_Example6.12.py`）中有所涵盖。

让我们关注以下几行来解释代码：

*   `myplt.bar(myxpos,my_runs,color='r', label='Runs', width=mywidth)`
    *   此行为每位板球运动员的得分创建一个条形图。它指定了 x 位置、数据（`my_runs`）、条形颜色（`r` 代表红色）、图例标签（`Runs`）和条形宽度。

*   `myplt.bar(myxpos + mywidth, my_wickets, color='g', label='Wickets', width=mywidth)`
    *   此行为每位板球运动员的三柱门数创建一个条形图。它将 x 位置移动了 `mywidth` 以将条形并排放置。它指定了数据（`my_wickets`）、条形颜色（`g` 代表绿色）、图例标签（`Wickets`）和条形宽度。

*   `myplt.xticks(myxpos+(mywidth/2),myallround_cricketers, rotation=90)`
    *   此行将 x 轴标签设置为全能板球运动员的姓名。`rotation=90` 参数将标签旋转 90 度以提高可读性。

*   `myplt.legend(['Runs','Wickets'])`
    *   此行向图表添加一个图例，标签为 `Runs` 和 `Wickets`。

*   `for i in range(len(myallround_cricketers)):`
    ```python
    myplt.text(myxpos[i], my_runs[i] + 10 , my_runs[i], ha='center', color='black', weight=1000)
    myplt.text(myxpos[i]+mywidth, my_wickets[i] + 5 , my_wickets[i], ha='center', color='black', weight=1000)
    ```
    *   `for` 循环遍历每位板球运动员，并使用 `myplt.text` 在各自条形上方添加得分和三柱门数值。这有助于可视化每位板球运动员的确切数值。

## 饼图

饼图是一种圆形统计图形，被分成若干扇形以表示数据比例。被分成若干部分的圆形图表称为楔形，每个楔形代表一个单独的类别。楔形面积与类别值成正比。在 `matplotlib` 的上下文中，用户可以使用 `myplt.pie()` 函数创建饼图。对于类别比较，饼图非常有用。请参考以下语法和演示的代码（程序名：`Chap6_Example6.13.py`）以更好地理解：

```python
pie(x, explode=None, labels=None, colors=None, autopct=None, pctdistance=0.6, shadow=False, labeldistance=1.1, startangle=0, radius=1, counterclock=True, wedgeprops=None, textprops=None, center=(0, 0), frame=False, rotatelabels=False, *, normalize=True, hatch=None, data=None)
```

**注意**：代码程序名 `Chap6_Example6.13.py` 稍长，内容延续至下一页。

```python
import matplotlib.pyplot as myplt
import numpy as mynp

# print(help(myplt.pie))

my_lang_popularity= mynp.array([40,32,18,15,12]) # some random value

# addition of labels to the wedges
mylang_labels = ['Python','Java','C#.Net','C','VB.Net']

# * autopct function: For labelling widgets with numeric percentage and specifying its value
# using formatted string: autopct = '%.2f': considering 2 digits after decimal point
# with addition of % symbol using wild character for formatted string so using autopct = '%.2f%%'
myautopct = '%.2f%%'

# * explode: For highlighting a particular category we will be using explode argument.
myexplode = [0.2,0.0,0.0,0.0,0.0]

# * shadow = shadow effect can be added to the pie chart using shadow effect by setting value to True.
myshadow = True

# * colors = colors can be specifed for the wedges using list or array with color name or hex code.
# if colors number is < wedges number , then the colors will be reused.
my_list_color=['r','b','g','pink','#8B00FF']

# * startangle: wedge will start from 0 from x-axis and will move in counter clockwise direction
# a number will be specified from which wedge will start. Here, we are specifying value with 90
mystartangle=90

# * wedgeprops= pie chart wedges can be customized using wedgeprops and
# keys in the form of key-value pairs can be edgecolor, linestyle or linewidth
mywedgeprop_para={'edgecolor':'k','linestyle':'--'} # try increase the linewidth say 2 and check

# pie chart creation
myplt.pie(my_lang_popularity, labels=mylang_labels,autopct = myautopct, explode=myexplode,
          shadow=myshadow, colors=my_list_color, startangle=mystartangle, wedgeprops = mywedgeprop_para)

# addition of legend
myplt.legend(title='Languages Popularity Pie chart')
myplt.tight_layout()
myplt.show()
```

**注意**：在上面的代码中，注释是自解释的，说明了整个代码中正在发生的事情。

输出如 图 6.13 所示：

![图 6.13](img/Figure_6.13.png)

**图 6.13**：`Chap6_Example6.13.py` 的输出

**注意**：前面的代码在（程序名：`Chap6_Example6.13.py`）中有所涵盖。

### 直方图

`matplotlib` 中的直方图作为图形表示，用于描述数据集的分布。它们通过将数据分成若干区间（bins）并显示每个区间内的观测频率或计数来实现这一点。

直方图的重要性源于它们揭示数据内在分布的能力。它们能够理解数据集的形状、集中趋势和离散程度。此外，直方图对于检测数据模式、异常值和偏度非常宝贵。它们在探索性数据分析中经常应用，有助于数据驱动的决策制定。

此外，直方图在统计学、数据科学和数据可视化等领域被广泛使用。它们提供了一种快速直观的方式来检查和理解数据，使其成为研究人员、分析师和数据爱好者不可或缺的工具。



给定区间内的观测数量被称为频率分布。在处理大型数据集时，直方图被证明是一种宝贵的资产。要构建直方图，必须将整个输入值集合划分为大小相等的组或区间。每个区间对应直方图中的一个条形，这些条形的高度与落入相应区间或区间的值的数量成正比。要生成直方图，可以有效地使用 `hist()` 函数。请参考以下语法以更好地理解：

```
hist(x, bins=None, range=None, density=False, weights=None, cumulative=False, bottom=None, histtype='bar', align='mid', orientation='vertical', rwidth=None, log=False, color=None, label=None, stacked=False, *, data=None, **kwargs)
```

现在，我们将看一个创建直方图的简单示例，该直方图展示了处于规定范围内的学生成绩，如下所示：

*   35 名学生的成绩在 0 到 34 的范围内。
*   100 名学生的成绩在 35 到 49 的范围内。
*   45 名学生的成绩在 50 到 59 的范围内。
*   68 名学生的成绩在 60 到 79 的范围内。
*   27 名学生的成绩在 80 到 100 的范围内。

请参考以下代码程序名称：`Chap6_Example6.14.py` 以获得更清晰的理解：

```python
import matplotlib.pyplot as myplt

#print(help(myplt.hist))

# Data

# Two lists are created: mymarks_ranges contains the ranges of marks, and

# mynum_students contains the number of students falling within each range.

mymarks_ranges = ["0-34", "35-49", "50-59", "60-79", "80-100"]

mynum_students = [35, 100, 45, 68, 27]

# Calculate the midpoints of each range for the x-axis labels

# The midpoints of each mark range are calculated and stored in the mymidpoints list.

mymidpoints = [(0 + 34) / 2, (35 + 49) / 2, (50 + 59) / 2, (60 + 79) / 2, (80 + 100) / 2]

# Create a histogram

# The hist() function is called to create the histogram. It takes several arguments:

# - mymidpoints: the values to be plotted on the x-axis.

# - bins: the range of values for each bin/bar in the histogram.

# - weights: the weights or frequencies of each value.

# - edgecolor: the color of the edges of the bars in the histogram.

# - color: the color of the bars in the histogram.

myplt.hist(mymidpoints, bins=[0, 35, 50, 60, 80, 100], weights=mynum_students, edgecolor='black'

, color='skyblue')

# Set axis labels and title

# The xlabel(), ylabel(), and title() functions are used to set the

# labels and title of the plot.

myplt.xlabel('Marks Range')

myplt.ylabel('Number of Students')

myplt.title('Distribution of Marks for 300 Students')

# Set x-axis labels

# The xticks() function is used to set the x-axis labels to the values in mymarks_ranges.

myplt.xticks(mymidpoints, mymarks_ranges)

# Display the histogram

myplt.show()
```

输出结果如 图 6.14 所示：

![](img/Figure_6.14.png)

图 6.14：`Chap6_Example6.14.py` 的输出

注意：前面的代码在（程序名称：`Chap6_Example6.14.py`）中有所介绍。

此处显示的代码创建了一个直方图，以可视化一组学生的成绩分布。

## 散点图

散点图是一种图形表示，用于数据可视化中说明两个数值变量之间的相关性。此图利用笛卡尔坐标系根据两个变量的值来定位点。在 Python 著名的数据可视化库 matplotlib 中，可以通过 `scatter()` 函数构建散点图。此函数接受 x 和 y 值作为输入，并将它们渲染为图表上的单个点。此外，还提供自定义选项，例如指定颜色、大小和点形状，以增强散点图的外观。

折线图和散点图的比较如下所述：

*   折线图和散点图都用于可视化两个数值变量之间的关联。诸如 x 轴和 y 轴数据之类的术语在散点图中是相同的。
*   两种类型都使用笛卡尔坐标系进行可视化表示。
*   Matplotlib，一个 Python 库，支持创建折线图和散点图。

折线图和散点图之间的差异如下所述：

*   折线图使用直线连接数据点，而散点图则不在点之间建立连接。
*   折线图通常用于描绘数据随时间或其他连续变量的趋势或模式，而散点图用于描绘两个变量之间的分布或相关性。
*   折线图适合说明连续数据，而散点图更适合显示离散或分类数据。

总之，尽管折线图和散点图都是可视化变量之间关系的宝贵工具，但它们在点连接方式和最适合的数据类型方面有所不同。请参考以下语法和代码程序名称：`Chap6_Example6.15.py` 以更好地理解：

```
scatter(x, y, s=None, c=None, marker=None, cmap=None, norm=None, vmin=None, vmax=None, alpha=None, linewidths=None, *, edgecolors=None, plotnonfinite=False, data=None, **kwargs)
```

```python
import matplotlib.pyplot as myplt

import numpy as mynp

import matplotlib.patches as mpatches

#print(help(myplt.scatter))

# Xaxis and Yaxis data

my_xaxis_data = mynp.arange(1,6)

my_yaxis_data = [20,10,60,30,80]

# for each markers displaying different color

# if huge number of colors required, cmap maps colors to numbers

mycolors=['r','b','g','k','y']

# for change of size of each marker

mysize=[100,200,300,400,500]

# Addition of labels using annotate function

mylabels=['L1','L2','L3','L4','L5']

for loop, label in enumerate(mylabels):

myplt.annotate(label,(my_xaxis_data[loop]+0.2,my_yaxis_data[loop]))

# scatter function

myscatter = myplt.scatter(my_xaxis_data,my_yaxis_data, c=mycolors, s=mysize)

# creating a list of Patch objects representing each marker

# and use it as an argument in the legend() function.

mylegend_patches = [mpatches.Patch(color=color, label=label) for color, label in zip(mycolors, mylabels)]

# Displaying the legend

myplt.legend(handles=mylegend_patches)

myplt.show()
```

输出结果如 图 6.15 所示：

![](img/Figure_6.15.png)

图 6.15：`Chap6_Example6.15.py` 的输出

注意：前面的代码在（程序名称：`Chap6_Example6.15.py`）中有所介绍。

我们将在这里讨论这两行代码，因为其余代码由于注释而自解释：

*   第一行是 `mylegend_patches = [mpatches.Patch(color=color, label=label) for color, label in zip(mycolors, mylabels)]`
    *   `mycolors` 和 `mylabels` 是分别包含颜色和标签的列表。
    *   该代码使用列表推导式创建一个图例补丁列表。
    *   对于 `zip(mycolors, mylabels)` 中的每一对颜色和标签，都会创建一个具有指定颜色和标签的 `mpatches.Patch` 对象。
    *   生成的图例补丁列表存储在变量 `mylegend_patches` 中。
*   另一个是显示图例 `myplt.legend(handles=mylegend_patches)`
    *   `myplt` 被假定为 `matplotlib.pyplot` 的一个实例，通常导入为 `myplt`。
    *   在 `myplt` 上调用 `legend` 函数以显示图例。
    *   `handles` 参数设置为 `mylegend_patches`，其中包含上一步创建的图例补丁列表。
    *   这会导致使用指定的图例补丁显示图例。

## matplotlib 中的子图



# Matplotlib 子图

`matplotlib` 中的 `subplot` 函数用于在单个图形内创建子图网格。通过指定子图网格的行数和列数，用户可以轻松控制子图的布局和排列。它允许用户在单个窗口中显示多个绘图或图表，并以网格状结构组织。当用户希望并排比较不同数据集或可视化数据的不同方面时，此函数特别有用。

首先，我们来研究一下 `subplot` 函数：

请参考以下语法和代码程序名称：`Chap6_Example6.16.py`，以便更好地理解：

```
subplot(*args, **kwargs)
```

```python
import matplotlib.pyplot as myplt
import numpy as mynp

# print(help(myplt.subplot))

myxaxis_data = mynp.arange(1,11)
my_y1 = myxaxis_data
my_y2 = myxaxis_data *2
my_y3 = myxaxis_data **2
my_y4 = myxaxis_data **3

myfig = myplt.figure(figsize=(8,6),num=1)

myax1 = myplt.subplot(2,2,1)
myax1.plot(myxaxis_data,my_y1,color='r',marker='o')
myax1.set(xlabel='Xaxis data',ylabel='Yaxis data',title='Same Value Linearity')

myax2 = myplt.subplot(2,2,2)
myax2.plot(myxaxis_data,my_y2,color='b',marker='o')
myax2.set(xlabel='Xaxis data',ylabel='Yaxis data',title='Double of Xaxis')

myax3 = myplt.subplot(2,2,3)
myax3.plot(myxaxis_data,my_y3,color='y',marker='o')
myax3.set(xlabel='Xaxis data',ylabel='Yaxis data',title='Square function')

myax4 = myplt.subplot(224) # comma can be removed
myax4.plot(myxaxis_data,my_y4,color='g',marker='o')
myax4.set(xlabel='Xaxis data',ylabel='Yaxis data',title='Cubic function')

myplt.tight_layout()
myplt.show()
```

输出结果如 图 6.16 所示：

![](img/Figure_6.16.png)

图 6.16：`Chap6_Example6.16.py` 的输出

注意：前面的代码包含在（程序名称：`Chap6_Example6.16.py`）中。

我们为每个子图分别调用 `subplot()` 函数。如果需要大量子图，那么每次编写这个 `subplot()` 函数将变得困难。因此，为了克服上述问题，我们将使用 `subplots()` 函数，它一次性返回所有坐标轴对象。

另一个是 `subplots` 函数。请参考以下语法：

```
subplots(nrows=1, ncols=1, *, sharex=False, sharey=False, squeeze=True, width_ratios=None, height_ratios=None, subplot_kw=None, gridspec_kw=None, **fig_kw)
```

请观察以下代码行：

```python
myfig, myaxs = myplt.subplots(2,2)
```

这里，返回一个图形对象和一个包含四个坐标轴对象的 `ndarray`。现在，我们将查看代码程序名称：`Chap6_Example6.17.py`，以便更好地理解：

```python
import matplotlib.pyplot as myplt
import numpy as mynp

# print(help(myplt.subplots))

myxaxis_data = mynp.arange(1,11)
my_y1 = myxaxis_data
my_y2 = myxaxis_data *2
my_y3 = myxaxis_data **2
my_y4 = myxaxis_data **3

myfig,myax = myplt.subplots(2,2)

myax[0,0].plot(myxaxis_data,my_y1,color='r',marker='o')
myax[0,0].set(xlabel='Xaxis data',ylabel='Yaxis data',title='Same Value Linearity')

myax[0,1].plot(myxaxis_data,my_y2,color='b',marker='o')
myax[0,1].set(xlabel='Xaxis data',ylabel='Yaxis data',title='Double of Xaxis')

myax[1,0].plot(myxaxis_data,my_y3,color='y',marker='o')
myax[1,0].set(xlabel='Xaxis data',ylabel='Yaxis data',title='Square function')

myax[1,1].plot(myxaxis_data,my_y4,color='g',marker='o')
myax[1,1].set(xlabel='Xaxis data',ylabel='Yaxis data',title='Cubic function')

myplt.tight_layout()
myplt.show()
```

输出结果如 图 6.17 所示：

![](img/Figure_6.17.png)

图 6.17：`Chap6_Example6.17.py` 的输出

注意：前面的代码包含在（程序名称：`Chap6_Example6.17.py`）中。

我们也可以使用以下代码作为替代：

```python
myfig, ((myaxs1,myaxs2), (myaxs3,myaxs4) (myaxs5,myaxs6)) = myplt.subplots(2,2)
```

关于 `matplotlib` 的这一精彩章节到此结束。

## 结论

在本章中，我们探索了条形图的多功能性，发现了如何调整单个条形的颜色、宽度和对齐方式，以及创建水平条形图和堆叠条形图的见解。我们还揭示了分组条形图的秘密，为我们配备了一系列条形图技能。然后，我们探索了 `matplotlib` 中的饼图、直方图、散点图和子图，进一步丰富了我们的数据可视化技能库。本章为我们提供了 Python 数据可视化的坚实基础，使读者能够以各种格式和风格有效地传达数据中的见解和趋势。

在下一章中，我们将学习数据科学中的 pandas 序列，因为它是处理一维标记数据的基本数据结构，这在许多数据分析任务中很常见。Pandas 序列提供了强大的数据操作、转换和分析功能，使其在数据清理、探索和预处理等任务中不可或缺。通过掌握 pandas 序列，数据科学家将能够高效地组织、访问和分析数据。

## 要点回顾

*   如果我们想比较不同类别的值，可以使用垂直条形图，通过 `bar()` 函数创建。此外，如果标签太长或有多个值需要表示，我们应该选择水平条形图。这可以通过 `barh()` 函数创建。

*   如果我们想比较不同类别的值，并且每个类别包含多个我们希望堆叠表示的子类别，我们应该使用堆叠条形图。它可以是垂直的或水平的。如果多个子类别并排表示，我们应该使用分组条形图。它可以是垂直的或水平的。

*   饼图适用于显示分类数据的相对比例。

*   通过使用 `explode` 参数分离切片或强调特定部分。

*   添加图例以指示饼图中表示的类别。

*   散点图用于可视化两个连续变量之间的关系。

*   直方图用于可视化连续数据的分布。

*   通过使用 `bins` 参数控制将数据划分的区间（箱）数量。

*   自定义直方图条形的外观，例如它们的颜色、边框颜色和透明度。

*   子图允许在单个图形中包含多个绘图。

*   通过使用 `myplt.subplot()` 或 `myplt.subplots()` 创建子图。

*   用行和列定义网格布局。

*   通过使用 `ax1`、`ax2` 等变量访问和自定义单个子图。

*   使用 `myplt.tight_layout()` 改进多子图图形中的间距。

## 问题

1.  如何在 Python 中创建垂直条形图（简单条形图）？

2.  我们如何为条形图中的条形添加标签？

3.  什么是水平条形图和堆叠条形图，如何在 Python 中创建它们？

4.  提供一个垂直堆叠条形图的示例。

5.  提供一个水平堆叠条形图的示例。

6.  如何在 Python 中创建分组条形图（簇状条形图）？

7.  我们如何在 Python 中创建饼图？

8.  什么是直方图，如何在 Python 中创建一个？

9.  我们如何在 Python 中创建散点图？

10.  什么是子图，我们如何在 `matplotlib` 中使用它在一个图形中创建多个绘图？

# 第 7 章：探索 Python 数据科学中的 Pandas 序列

## 引言



Pandas 是一个功能强大且广受欢迎的 Python 数据分析与操作包。它提供了简单易用的数据结构和数据分析功能，用于处理结构化数据，包括表格数据、时间序列数据和异构数据。Pandas 与 Matplotlib、SciPy 和 Scikit-learn 等众多其他数据分析库兼容，它构建在 NumPy 之上，这意味着要操作 Pandas，需要 NumPy 库。Series 和 DataFrame 是 Pandas 中的两个主要数据结构。Series 类似于电子表格中的一列或结构化查询语言（SQL）表中的一列，它是一个一维的带标签数组，可以容纳任何数据类型（整数、浮点数、文本等）。DataFrame 是一个二维的带标签数据结构，其列可以容纳多种可能不同类型的数据。Pandas 中的数据分析基于 NumPy，而数据可视化则基于 Matplotlib。

Pandas 拥有众多数据操作和分析功能，例如数据清洗、合并与连接、重塑、过滤、排序、分组和聚合等。此外，它还支持复杂的数据分析活动，包括机器学习、统计建模和时间序列分析。

Pandas 在数据科学、机器学习、金融、经济学、社会科学等众多领域被广泛使用。其受欢迎程度源于其简洁性、适应性和强大的功能，使其成为 Python 数据分析的关键工具。

我们可以通过输入以下 pip 命令来安装 pandas：

```
pip install pandas
```

Python 代码中经常使用 `import pandas as mypd` 语句来导入 pandas 库并将其别名为 `mypd`。在本章中，我们在编写代码时将使用 `mypd` 作为别名。

此外，我们将在代码片段的某些部分编写帮助信息，以便读者可以取消注释，然后查看语法、属性说明以及一些使用示例。

请注意，关于 pandas 的大量信息存在于 `pandas.pydata.org` 上，我们已尽最大努力简明扼要地解释重要概念，重点关注对数据科学项目至关重要的重要概念的整体结果。

让我们从 pandas series 开始学习一些概念。

## 结构

在本章中，我们将讨论以下主题：

*   Pandas series 构造函数

*   通过传递列表创建 pandas series

*   通过传递字典创建 pandas series

*   通过传递 numpy 数组创建 pandas series

*   使用 RangeIndex 创建 pandas series

*   创建带有 dtype 和 name 的 pandas series

*   使用 copy 参数探索 pandas series

*   使用 head 和 tail 方法访问 series 值

*   访问 pandas series 中的元素

*   Pandas series 切片

*   使用 loc 和 iloc 索引器提取值

*   使用布尔值进行基于条件的选择（掩码）

*   Pandas series 过滤

*   使用可调用对象选择元素

*   pandas series 对象的一些有用属性

*   将 apply 方法应用于 pandas series

*   pandas series 聚合

*   series 对象的基本算术运算

*   与标量值的算术运算

*   两个 series 对象之间的算术运算

*   Series 对象转换

*   迭代 series 的元素

## 目标

在本章结束时，读者将对 Python 中 pandas series 相关的一系列主题有一个全面的了解，使他们掌握有效数据操作和分析所需的技能和知识。我们将从探索 pandas series 开始，涵盖 series 创建、数据访问、切片和过滤等基本方面。我们还将探讨更高级的主题，例如使用可调用对象进行选择、利用有用属性、使用 apply 方法应用函数、聚合数据以及执行基本算术运算。本章将进一步强调 series 转换和迭代，以实现全面的理解。在本章结束时，读者将为在 Python 中使用 pandas series 进行数据分析和操作打下坚实的基础。

## Pandas series

Pandas series 是一个一维的带标签数组，可以存储任何类型的数据，包括 Python 对象、浮点数、字符串或整数（仅一列数据）。我们可以将 Pandas series 与 Excel 表中的一列进行比较。series 中的值可以更改，即 series 对象是可变的。但是，series 的大小是不可变的，即 series 中的元素数量不能更改。我们将看到 Python 中 Pandas series 的一些关键概念。

### Pandas series 构造函数

我们可以使用以下构造函数创建 Pandas series：

```
Series(data=None, index=None, dtype: 'Dtype | None' = None, name=None, copy: 'bool | None' = None, fastpath: 'bool' = False)
```

语法的详细说明如下：

*   `data`：这是将存储在 series 中的信息。它可以是标量值、字典、列表或 numpy 数组。

*   `index`：此选项详细说明了 series 的索引标签。它可以是字典、列表、数组或范围。如果未提供索引，series 将被赋予从零开始的默认整数索引。

*   `dtype`：此参数指定 series 中值的数据类型。如果未提供，Pandas 将尝试从输入数据确定数据类型。

*   `name`：此参数指定 series 的名称。

*   `copy`：使用此参数，用户可以决定是否应复制输入数据。

*   `fastpath`：大多数用户不应使用此参数，因为它仅用于内部优化。

### 通过传递列表创建 pandas series

可以通过传递列表来创建 pandas series，如代码 `Chap7_Example7.1.py` 所示：

```python
import pandas as mypd

# creating a Pandas Series from a list

mylist = [1, 2, 3, 4, 5]

mypd_series = mypd.Series(mylist)

print(mypd_series)
```

输出：

```
0    1
1    2
2    3
3    4
4    5
dtype: int64
```

注意：前面的代码在（程序名：`Chap7_Example7.1.py`）中介绍。

在前面的示例中，我们可以看到没有提供 index 参数，因此 pandas 在内部考虑使用来自 `Rangeindex(0,1,2,3,…)` 对象的默认索引值。

### 通过传递字典创建 pandas series

可以通过传递字典来创建 pandas series，如代码 `Chap7_Example7.2.py` 所示：

```python
import pandas as mypd

# creating a Pandas Series from a dictionary

mydict = {'key1':1, 'key2':2, 'key3':3, 'key4':4, 'key5':5}

mypd_series = mypd.Series(mydict)

print(mypd_series)
```

输出：

```
key1    1
key2    2
key3    3
key4    4
key5    5
dtype: int64
```

注意：前面的代码在（程序名：`Chap7_Example7.2.py`）中介绍。

### 通过传递 numpy 数组创建 pandas series

可以通过传递 numpy 数组来创建 pandas series，如代码 `Chap7_Example7.3.py` 所示：

```python
import pandas as mypd

import numpy as mynp

# creating a Pandas Series from a numpy array

myndarray = mynp.array([11,12,13,14,15])

mypd_series = mypd.Series(myndarray)

print(mypd_series)
```

输出：

```
0    11
1    12
2    13
3    14
4    15
dtype: int32
```

注意：前面的代码在（程序名：`Chap7_Example7.3.py`）中介绍。

### 从标量值创建 pandas series

要从标量值创建 series，必须提供索引。标量值将根据索引长度进行重复，如示例所示。请观察下面的代码 `Chap7_Example7.4.py` 以更好地理解：

```python
import pandas as mypd

# creating a Pandas Series from a scalar value

myseries = mypd.Series(10, index = [1,2,3,4])

print(myseries)
```

输出：

```
1    10
2    10
3    10
4    10
dtype: int64
```




注意：前面的代码在（程序名：`Chap7_Example7.4.py`）中有所介绍。

## 使用 RangeIndex 创建 pandas 系列

Pandas `RangeIndex` 是一种默认的索引类型，表示一个整数序列，通常在未指定索引时用于 DataFrame 和系列。请参考以下语法和代码 `Chap7_Example7.5.py` 以获取清晰说明：

```
RangeIndex(start=None, stop=None, step=None, dtype: 'Dtype | None' = None, copy: 'bool' = False, name: 'Hashable' = None)
```

```python
import pandas as mypd

# 创建一个 Pandas 系列
mylist = [11, 12, 13, 14, 15]
mypd_series = mypd.Series(mylist)

#print(help(mypd.RangeIndex))
mypd_series.index = mypd.RangeIndex(start=6, stop=11, step=1)
print(mypd_series)
```

输出：

```
6 11
7 12
8 13
9 14
10 15
dtype: int64
```

注意：前面的代码在（程序名：`Chap7_Example7.5.py`）中有所介绍。

## 使用 dtype 和 name 创建 pandas 系列

通过在 `pd.Series()` 构造函数中提供 `dtype` 参数，可以创建具有指定数据类型（`dtype`）的 pandas 系列，从而显式控制系列元素的数据类型。`name` 参数用于为系列分配一个名称，为数据提供标签，如以下代码 `Chap7_Example7.6.py` 所示：

```python
import pandas as mypd

# 创建一个 Pandas 系列
mylist = [11, 12, 13, 14, 15]
mypd_series_float = mypd.Series(mylist, dtype='float')

# 为系列分配名称
mypd_series_float.name = "Series name"

# 为索引分配名称
mypd_series_float.index.name = "Index name"
print(mypd_series_float)
```

输出：

```
Index name
0 11.0
1 12.0
2 13.0
3 14.0
4 15.0
Name: Series name, dtype: float64
```

注意：前面的代码在（程序名：`Chap7_Example7.6.py`）中有所介绍。

## 使用 copy 参数探索 pandas 系列

pandas 系列中的 `copy` 参数提供了在操作或修改数据时，控制是创建深拷贝还是引用拷贝的能力。当 `copy=True` 时，会创建一个深拷贝，确保对新系列的更改不会影响原始数据。相反，设置 `copy=False` 会导致引用拷贝，允许对新系列的更改传播到原始数据，这可能会节省内存，但需要谨慎以避免意外修改。在使用 pandas 进行探索性数据分析和操作时，当数据完整性和独立性是关键考虑因素时，此参数非常有价值，如以下代码 `Chap7_Example7.7.py` 所示：

```python
import pandas as mypd
import numpy as mynp

myndarray = mynp.array([11,12,13,14])
myseries = mypd.Series(myndarray, copy=False)
myseries[1] = 32
print("当 copy=False 时，不会创建单独的副本。myseries 数据为 ")
print(myseries)
print(f"当 copy=False 时，myndarray 数据为 {myndarray}")

myndarray2 = mynp.array([11,12,13,14])
myseries2 = mypd.Series(myndarray2, copy=True)
myseries2[1] = 32
print("当 copy=True 时，会创建单独的副本。myseries 数据为 ")
print(myseries2)
print(f"当 copy=True 时，myndarray 数据为 {myndarray2}")
```

输出：

```
当 copy=False 时，不会创建单独的副本。myseries 数据为
0 11
1 32
2 13
3 14
dtype: int32
当 copy=False 时，myndarray 数据为 [11 32 13 14]
当 copy=True 时，会创建单独的副本。myseries 数据为
0 11
1 32
2 13
3 14
dtype: int32
当 copy=True 时，myndarray 数据为 [11 12 13 14]
```

注意：前面的代码在（程序名：`Chap7_Example7.7.py`）中有所介绍。

## 使用 head 和 tail 方法访问系列值

`head()` 方法，默认情况下将访问系列的前五行。如果传递了参数 `n`（不等于五），则此方法将访问系列的前 `n` 行。

请参考以下语法以获取清晰说明：

```
head(n: 'int' = 5)
```

`tail()` 方法，默认情况下将访问系列的最后五行。如果传递了参数 `n`（不等于五），则此方法将访问系列的最后 `n` 行。如果 `n` 值为负数，则此函数将返回除前 `n` 行之外的所有行，如以下 `Chap7_Example7.8.py` 所示：

```python
import pandas as mypd

myseries=mypd.Series([loop for loop in range(20)])

# head 方法
print(myseries.head())
print(myseries.head(n=2))

# tail 方法
print(myseries.tail())
print(myseries.tail(n=-18)) # 等同于 print(myseries.tail(n=2))，它将返回最后 2 行
```

输出：

```
0 0
1 1
2 2
3 3
4 4
dtype: int64
0 0
1 1
dtype: int64
15 15
16 16
17 17
18 18
19 19
dtype: int64
18 18
19 19
dtype: int64
```

注意：前面的代码在（程序名：`Chap7_Example7.8.py`）中有所介绍。

## 访问 pandas 系列中的元素

pandas 系列的各个元素可以使用索引标签或元素的整数位置来访问。请观察以下语法以获取清晰说明：

`mypd_series[x]`：

这里，`x` 可以是索引值，例如 `mypd_series[3]`。这将返回索引三处的值。索引列表 `mypd_series[[1,2,4]]`，这将返回索引一、二和四处的值组成的系列。对于切片 `mypd_series[2:5]`，这将返回从第二个到第四个索引的值组成的系列。

请观察以下代码 `Chap7_Example7.9.py`，了解如何使用索引标签和整数位置访问元素：

```python
import pandas as mypd

# 创建一个 Pandas 系列
mylist = [11, 12, 13, 14, 15]
mypd_series = mypd.Series(mylist, index=['r', 's', 't', 'u', 'v'])

# 使用索引标签访问元素
print(mypd_series['u'])

# 使用整数位置访问元素
print(mypd_series[3])
```

输出：

```
14
14
```

注意：前面的代码在（程序名：`Chap7_Example7.9.py`）中有所介绍。

## Pandas 系列切片

Pandas 系列可以使用索引标签或整数位置进行切片，如以下代码 `Chap7_Example7.10.py` 所示：

```python
import pandas as mypd

# 创建一个 Pandas 系列
mylist = [11, 12, 13, 14, 15]
mypd_series = mypd.Series(mylist, index=['r', 's', 't', 'u', 'v'])

# 使用索引标签对 Pandas 系列进行切片
print(mypd_series['r':'u'])

# 使用整数位置对 Pandas 系列进行切片
print(mypd_series[1:4])
```

输出：

```
r 11
s 12
t 13
u 14
dtype: int64
s 12
t 13
u 14
dtype: int64
```

注意：前面的代码在（程序名：`Chap7_Example7.10.py`）中有所介绍。

从前面的例子中，有两点需要注意：

*   在基于标签的切片中，结束/停止属性是包含的。这就是为什么我们可以看到索引标签 `u` 是包含在内的。

*   在基于索引的切片中，如果指定了结束/停止，则完全不包含。这就是为什么 `[1:4]` 中不包含四，我们可以看到返回的值是从第一个到第三个索引。

然而，使用这种索引方法存在一个问题。如果我们尝试访问指定索引或标签（基于位置或基于标签的选择）中不可用的数据，那么我们将得到一个错误。例如，在相同的代码中，如果我们尝试使用 `print(mypd_series[10])`，那么我们将遇到错误 `IndexError:  index  10 is out of bounds for axis 0 with size 5` 或 `print(mypd_series['a])`。那么，我们将遇到 `KeyError:  'a'`。

为了克服这个问题，我们将使用 `get()` 方法，如下所示：

```python
print(mypd_series.get(10))
print(mypd_series.get('a'))
```

因此，在相同的代码中，如果我们添加上面两行，那么在两种情况下我们都会得到输出 `None`，并且不会遇到任何错误。

如果指定的索引/标签不可用，并且我们指定了默认值（`get()` 方法提供了指定默认值的功能），那么我们将得到默认值，如下所示：

```python
print(mypd_series.get('a', default=22))
```




因此，在相同的代码中，我们添加了上面所示的行。我们得到的输出是 22，因为指定的标签不可用。如果指定的索引/标签存在并且提供了默认值，输出将不会是默认值，如下所示：

```python
print(mypd_series.get(2, default=32))
```

因此，在相同的代码中，如果我们添加上面所示的行，那么我们得到的输出是 13；指定的索引是可用的。

## 使用 loc 和 iloc 索引器提取值

为了使用基于标签的选择提取值，我们将使用 `loc` 索引器；为了使用基于位置的选择提取值，我们将使用 `iloc` 索引器（整数位置）。因此，参数将被索引用于基于位置的选择。与普通索引相比，使用 `loc` 和 `iloc` 索引器性能将得到提升，因为我们需要使用 `loc` 或 `iloc` 通过索引或标签来提取值。

`iloc` 的有效用例如以下代码 `Chap7_Example7.11.py` 所示：

```python
mypd_series.iloc[0]

mypd_series.iloc [[1,2,4]]

mypd_series.iloc [a:b] # 这里，b 索引不包含在内
```

`loc` 的有效用例如下所示：

```python
mypd_series[['labela']]

mypd_series['labela':'labelb'] # 这里，labelb 包含在内。

mypd_series[['labela', 'labelb']]
```

```python
import pandas as mypd

# 创建一个 Pandas Series

mylist = [11, 12, 13, 14, 15]

mypd_series = mypd.Series(mylist, index=['r', 's', 't', 'u', 'v'])

# 使用 iloc---------------------------------------

# print(help(mypd_series.iloc))

print(mypd_series.iloc[1])

print(mypd_series.iloc[[1,3]])

print(mypd_series.iloc[1:3])

print(mypd_series.iloc[-1]) # 我们能够访问最后一个元素

print('-'*50)

# 使用 loc---------------------------------------

# print(help(mypd_series.loc))

# 获取与标签 's' 关联的值

print(mypd_series.loc['s'])

# 获取与标签 's' 和 'u' 关联的值

print(mypd_series.loc[['s','u']])

# 获取从标签 's' 到 'u' 的值

print(mypd_series.loc['s':'u'])
```

输出：

```
12

s 12

u 14

dtype: int64

s 12

t 13

dtype: int64

15

--------------------------------------------------

12

s 12

u 14

dtype: int64

s 12

t 13

u 14

dtype: int64
```

注意：前面的代码包含在（程序名称：`Chap7_Example7.11.py`）中。

这些 `iloc` 和 `loc` 索引器在数据框中常用。

## 使用布尔值进行基于条件的选择（掩码）

需要提供一个布尔值数组，该数组将从系列中选择存在 `True` 值的值。它将适用于 `iloc`、`loc` 和普通索引器，如以下代码 `Chap7_Example7.12.py` 所示：

```python
import pandas as mypd

# 创建一个 Pandas Series

mylist = [11, 12, 13, 14, 15]

mypd_series = mypd.Series(mylist)

print(mypd_series[[True, False, True, False, True]])

print(mypd_series.iloc[[True, False, True, False, True]])

print(mypd_series.loc[[True, False, True, False, True]])

print(mypd_series.get([True, False, True, False, True]))
```

输出：

```
0 11

2 13

4 15

dtype: int64

0 11

2 13

4 15

dtype: int64

0 11

2 13

4 15

dtype: int64

0 11

2 13

4 15

dtype: int64
```

注意：前面的代码包含在（程序名称：`Chap7_Example7.12.py`）中。

需要注意的一个重要点是，系列中的值数量与传递的布尔值数量必须匹配，否则我们将得到错误。但是，使用 `get()` 方法时，如果布尔值数量与元素数量不匹配，输出将是 `None`。

## Pandas 系列过滤

可以使用布尔索引来过滤 pandas 系列，如以下代码 `Chap7_Example7.13.py` 所示：

```python
import pandas as mypd

# 创建一个 Pandas Series

mylist = [11, 12, 13, 14, 15]

mypd_series = mypd.Series(mylist, index=['r', 's', 't', 'u', 'v'])

# 使用布尔索引过滤 Pandas Series

my_bool_filter = mypd_series > 3

my_filtered_mypdseries = mypd_series[my_bool_filter]

print(my_filtered_mypdseries)
```

输出：

```
r 11

s 12

t 13

u 14

v 15

dtype: int64
```

注意：前面的代码包含在（程序名称：`Chap7_Example7.13.py`）中。

前面的代码使用列表 `mylist` 作为数据，索引 `['r', 's', 't', 'u', 'v']` 创建了一个名为 `mypd_series` 的 pandas 系列。然后，它使用布尔索引过滤 pandas 系列，其中通过仅选择 `mypd_series` 中大于三的值，创建了一个名为 `my_filtered_mypdseries` 的新系列。最后，它显示过滤后的系列。

## 在选择元素时使用可调用对象

在从系列中选择值时，可以使用类似函数的可调用对象。可以将可调用对象传递给普通索引器、`loc` 和 `iloc` 索引器，以及 `get()` 方法。请观察以下代码 `Chap7_Example7.14.py` 以更好地理解：

```python
import pandas as mypd

# 创建一个 Pandas Series

mypd_series = mypd.Series([loop for loop in range(10)])

def my_even_number_selection(myseries):

    return [True if loop%2==0 else False for loop in range(myseries.size)]

print("方法-1--------------------------")

print(mypd_series[my_even_number_selection])

print("方法-2--------------------------")

print(mypd_series.loc[lambda myseries: [True if loop%2==0 else False for loop in range(myseries.size)]])

print("方法-3--------------------------")

print(mypd_series.iloc[lambda myseries: [True if loop%2==0 else False for loop in range(myseries.size)]])

print("方法-4--------------------------")

print(mypd_series.get(lambda myseries: [True if loop%2==0 else False for loop in range(myseries.size)]))
```

输出：

```
方法-1--------------------------

0 0

2 2

4 4

6 6

8 8

dtype: int64

方法-2--------------------------

0 0

2 2

4 4

6 6

8 8

dtype: int64

方法-3--------------------------

0 0

2 2

4 4

6 6

8 8

dtype: int64

方法-4--------------------------

0 0

2 2

4 4

6 6

8 8

dtype: int64
```

注意：前面的代码包含在（程序名称：`Chap7_Example7.14.py`）中。

pandas 系列对象的一些有用属性如下所述：

*   `values`：此属性将返回系列对象中存在的值。
*   `index`：此属性将返回系列索引（轴标签）。
*   `dtype`：使用此属性返回底层数据中的 `dtype` 对象。
*   `size`：使用此属性返回底层数据中的元素数量。
*   `shape`：使用此属性返回底层数据形状的元组。对于系列对象，它将返回一个元组，其中包含系列对象中的元素数量。
*   `ndim`：使用此属性返回底层数据的维度数。这里，根据定义它将始终为一。
*   `name`：使用此属性返回系列名称。如果未提供，默认值为 `None`。
*   `is_unique`：如果系列对象中的值是唯一的，则使用此属性返回 `True`。如果系列对象中的值不是唯一的，即值具有可重复性，而我们希望获得唯一值，则使用 `nunique()` 方法。
*   `is_monotonic_increasing`/ `is_monotonic_decreasing`：单调意味着值始终以某种顺序排列，无论是递增还是递减。如果系列对象中的值是单调递增的，则 `is_monotonic_increasing` 将返回 `True`。
*   如果系列对象中的值是单调递减的，则 `is_monotonic_decreasing` 将返回 `False`。
*   `hasnans`：如果系列包含 `NaN`，此属性将返回 `True`。我们可以使用上述属性来检查某些值是否缺失，如下所示：

请观察以下代码 `Chap7_Example7.15.py` 以更好地理解这些概念：

```python
import pandas as mypd

# 创建一个 Pandas Series

mypd_series = mypd.Series(

    data=['Mango','Guava','Pear','Banana','Litchi'],

    index = [1,2,3,4,5],

    name = '1-D data'

)

# values
```




# 索引

```python
print(mypd_series.index)
```

# 数据类型

```python
print(mypd_series.dtype)
```

# 大小

```python
print(mypd_series.size)
```

# 形状

```python
print(mypd_series.shape)
```

# 维度

```python
print(mypd_series.ndim)
```

# 名称

```python
print(mypd_series.name)
```

# 是否唯一

```python
print(mypd_series.is_unique)
```

```python
mypd_series2 = mypd.Series(
    data=['Mango','Guava','Pear','Banana','Litchi','Pear','Banana', mypd.NA])
print(mypd_series2.is_unique)
print(mypd_series2.nunique())
print(mypd_series2.nunique(dropna=False)) # 如果需要考虑 NA 值，请使用 dropna 参数
```

# 是否单调

```python
mypd_series3 = mypd.Series([1,2,3,4,5])
mypd_series4 = mypd.Series([5,4,3,2,1])
print(mypd_series3.is_monotonic_increasing)
print(mypd_series3.is_monotonic_decreasing)
print(mypd_series4.is_monotonic_increasing)
print(mypd_series4.is_monotonic_decreasing)
```

# 是否包含空值

```python
mypd_series5 = mypd.Series(['Mango','Guava','Pear','Banana','Litchi','Pear','Banana', mypd.NA])
mypd_series6 = mypd.Series(['Mango','Guava','Pear','Banana','Litchi','Pear','Banana', None])
print(mypd_series.hasnans)
print(mypd_series5.hasnans)
print(mypd_series6.hasnans)
```

输出：

```
['Mango' 'Guava' 'Pear' 'Banana' 'Litchi']

<class 'numpy.ndarray'>

Index([1, 2, 3, 4, 5], dtype='int64')

object

5

(5,)

1

1-D data

True

--------------------------------------------------

False

5

6

--------------------------------------------------

True

False

False

True

--------------------------------------------------

False

True

True
```

注意：以上代码包含在（程序名：`Chap7_Example7.15.py`）中。

## apply 方法在 Pandas Series 上的使用

可以使用 `apply` 方法将函数应用于 pandas series 的每个元素。我们将在 series 的全局转换中使用 `apply` 方法。该函数可以是普通的 Python 函数，也可以是 numpy 函数。请参考以下语法和代码 `Chap7_Example7.16.py` 以获取清晰说明：

```python
apply(func: 'AggFuncType', convert_dtype: 'bool | lib.NoDefault' = <no_default>, args: 'tuple[Any, ...]' = (), *, by_row: "Literal[False, 'compat']" = 'compat', **kwargs)
```

```python
import pandas as mypd

# 创建一个 Pandas Series
mylist = [11, 12, 13, 14, 15]
mypd_series = mypd.Series(mylist, index=['r', 's', 't', 'u', 'v'])

# 将函数应用于 Pandas Series 的每个元素
def mycube(mynum):
    return mynum ** 3

mycube_pdseries = mypd_series.apply(mycube)
print(mycube_pdseries)
#print(help(mypd_series.apply))
```

输出：

```
r 1331
s 1728
t 2197
u 2744
v 3375
dtype: int64
```

注意：以上代码包含在（程序名：`Chap7_Example7.16.py`）中。

## Pandas Series 的聚合

可以使用 `min`、`max`、`sum`、`mean` 和 `median` 方法对 pandas series 进行聚合，如以下代码 `Chap7_Example7.17.py` 所示：

```python
import pandas as mypd

# 创建一个 Pandas Series
mylist = [11, 12, 13, 14, 15]
mypd_series = mypd.Series(mylist, index=['r', 's', 't', 'u', 'v'])

# 计算 Series 的最小值
print(f" Minimum value is: {mypd_series.min()}")

# 计算 Series 的最大值
print(f" Maximum value is: {mypd_series.max()}")

# 计算 Series 的总和
print(f" Sum is: {mypd_series.sum()}")

# 计算 Series 的平均值
print(f" Mean is: {mypd_series.mean()}")

# 计算 Series 的中位数
print(f" Mean is: {mypd_series.median()}")
```

输出：

```
Minimum value is: 11
Maximum value is: 15
Sum is: 65
Mean is: 13.0
Median is: 13.0
```

注意：以上代码包含在（程序名：`Chap7_Example7.17.py`）中。一个描述性方法可以生成诸如计数、标准差、最小值、最大值、平均值等描述性统计信息。

现在，让我们看一个如何使用 `mypd.read_csv()` 函数从 csv 文件的数据创建 series 对象的示例。需要注意的一个重要点是，上述函数默认将逗号分隔值文件读入 dataframe，因为默认返回类型是 dataframe 而不是 series 对象。因此，我们需要从 csv 文件（即 `employees_salary.csv`）的数据中创建一个 series 对象。我们可以通过使用 `usecols` 参数直接获取 series 对象，如以下代码 `Chap7_Example7.18.py` 所示：

```python
import pandas as mypd

# print(help(mypd.read_csv))
mydf = mypd.read_csv('employees_salary.csv')
# 这里我们将得到一个 dataframe 对象
print('The return type is', type(mydf))
print(mydf)
print('ndim: ', mydf.ndim)

# 转换为 series 对象
mydf1 = mypd.read_csv('employees_salary.csv', usecols=['Employee Name'])['Employee Name']
print('The return type is', type(mydf1))
print(mydf1)
print('ndim: ', mydf1.ndim)
```

输出：

```
The return type is <class 'pandas.core.frame.DataFrame'>
   Employee Name  Salary
0       John Deo  100000
1      Max Ruin   200000
2        Arnold   130000
3     Krish Star  140000
4     John Mike   150000
5     Alex John   160000
6    My John Rob   10000
7        Asruid   170000
8        Tes Qry   108000
9      Big John   109000
10      Ronald   300000
11       Recky   400000
ndim:  2
The return type is <class 'pandas.core.series.Series'>
0       John Deo
1      Max Ruin 
2        Arnold 
3     Krish Star
4     John Mike 
5     Alex John 
6    My John Rob
7        Asruid 
8        Tes Qry 
9      Big John 
10      Ronald 
11       Recky 
Name: Employee Name, dtype: object
ndim:  1
```

注意：以上代码包含在（程序名：`Chap7_Example7.18.py`）中。

现在，假设我们在某些列中有 NA 值，为了解决这个问题，我们将在这里使用 `fillna` 参数，如以下代码 `Chap7_Example7.19.py` 所示：

```python
import pandas as mypd

# 读取 CSV 文件并选择 'Employee Name' 和 'Salary' 两列
mydf = mypd.read_csv('employees_salary2.csv', usecols=['Employee Name', 'Salary'])
print(mydf)

# 将 'Salary' 列中的 'NA' 值替换为 '12345'
mydf['Salary'] = mydf['Salary'].fillna(12345)

# 将 DataFrame 转换为以 'Employee Name' 为索引的 Series 对象
myseries = mydf.set_index('Employee Name')['Salary']

# 显示生成的 Series 对象
print(myseries)
print(type(myseries))
```

输出：

```
  Employee Name    Salary
0       John Deo  100000.0
1        Donald       NaN
2        Recky   400000.0
Employee Name
John Deo    100000.0
Donald       12345.0
Recky       400000.0
Name: Salary, dtype: float64
<class 'pandas.core.series.Series'>
```

注意：以上代码包含在（程序名：`Chap7_Example7.19.py`）中。如果需要从 series 对象中删除 NA 值，请使用 `dropna()` 方法。如果用户需要从现有对象中删除 NA 值，请使用 `dropna(inplace=True)`。

Series 对象的基本算术运算如下所述：

*   与标量值的算术运算：可以在 series 对象和标量值之间执行算术运算。对于每个元素，将广播一个标量值以执行所需的操作。请注意，如果值是 NAN，则执行标量运算后结果始终是 NAN。

*   两个 series 对象之间的算术运算：可以在 series 对象和标量值之间执行算术运算。这些操作只能在匹配的索引上执行。对于不匹配的索引，将返回 NaN，如代码 `Chap7_Example7.20.py` 所示：

```python
import pandas as mypd
import numpy as mynp

mydf = mypd.Series([20, mypd.NA, mynp.NaN, 25, None])

# 与标量值的算术运算
print(mydf*2)

# 两个 series 对象之间的算术运算
mys1 = mypd.Series(data = [1,2,3,4,5], index = ['r','s','t','u','v'])
mys2 = mypd.Series(data = [6,7,8,9,10], index = ['r','s','t','u','v'])
print(mys1+mys2)

mys3 = mypd.Series(data = [1,2,3,4,5], index = ['r','s','t','u','v'])
mys4 = mypd.Series(data = [6,7,8,9,10], index = ['r','s','t','w','x'])
print(mys3+mys4)
```

输出：

```
0    40.0
1     NaN
2     NaN
3    50.0
4     NaN
dtype: float64
r     7
s     9
t    11
u    13
v    15
dtype: int64
r     7.0
s     9.0
t    11.0
u     NaN
v     NaN
w     NaN
x     NaN
dtype: float64
```

注意：以上代码包含在（程序名：`Chap7_Example7.20.py`）中。





对于 `mul`、`div`、`add` 和 `sub` 等方法，存在一个 `fill_value` 参数。如果匹配的索引不可用，`fill_value` 将被视为缺失元素的替代值，如以下代码 `Chap7_Example7.21.py` 所示：

```python
import pandas as mypd
import numpy as mynp

mys1 = mypd.Series(data = [1,2,3,4,5,mynp.NaN], index = ['r','s','t','u','v','y'])
mys2 = mypd.Series(data = [6,7,8,9,10], index = ['r','s','t','w','x'])

print(mys1.add(mys2, fill_value=0))
```

输出：

```
r 7.0
s 9.0
t 11.0
u 4.0
v 5.0
w 9.0
x 10.0
y NaN
dtype: float64
```

注意：前面的代码包含在（程序名：`Chap7_Example7.21.py`）中。对于算术运算，`Series` 类包含等效的方法。

如果 `mys1` 和 `mys2` 是两个 Series 对象，那么请观察以下符号及其含义：

*   `+` → `mys1.add(mys2)`
*   `-` → `mys1.sub(mys2)`
*   `*` → `mys1.mul(mys2)`
*   `/` → `mys1.div(mys2)`

## Series 对象转换

顾名思义，通过转换，我们是在更新 Series 对象的值。让我们来学习转换的类型：

### 部分转换

在部分转换中，操作将对 Series/DataFrame 的子集执行。此操作可以使用 `update()` 方法执行。传递的 Series 中的非 NaN 值将用于进行更新，如以下语法和代码 `Chap7_Example7.22.py` 所示：

```python
update(other: 'Series | Sequence | Mapping')

import pandas as mypd

# 不使用 update 方法转换 Series 对象
# 我们可以使用普通索引或 loc/iloc 索引器来更新特定元素
mypd_series = mypd.Series([15,30,45,60])
mypd_series[1] = 25
mypd_series[2] = 55
print(mypd_series)
# 观察：我们可以看到，为了更新 'n' 个元素，我们使用了 'n' 行代码

# 使用 update 方法转换 Series 对象
mypd_series2 = mypd.Series([15,30,45,60])
mypd_series2.update(mypd.Series([25,55], index=[1,2]))
print(mypd_series2)
#print(help(mypd_series2.update))
```

输出：

```
0 15
1 25
2 55
3 60
dtype: int64

0 15
1 25
2 55
3 60
dtype: int64
```

注意：前面的代码包含在（程序名：`Chap7_Example7.22.py`）中。

如果存在匹配的索引，则旧值将被新值替换。如果无法匹配索引且存在更多索引，则额外的元素将被忽略。如果参数 Series 包含 NaN，则原始 Series 中的相应值不会更新，如下所示。

### 全局转换

在全局转换中，操作将对整个 Series/DataFrame 执行。此操作可以使用 `apply()` 或 `map()` 方法执行。

我们已经在 `Chap7_Example7.16.py` 中看到了使用 `apply()` 方法对 Series 进行全局转换。现在，我们将探索使用 `map()` 方法对 Series 进行全局转换。

它是 `apply()` 方法的一个有限版本，我们无法向输入函数传递额外的参数。在这里，Series 中的每个值都将被另一个值替换，该值可能来自函数、字典或 Series。请参考以下语法和代码 `Chap7_Example7.23.py` 以更好地理解：

```python
map(arg: 'Callable | Mapping | Series', na_action: "Literal['ignore'] | None" = None)

import pandas as mypd
import numpy as mynp

mypd_series = mypd.Series(['Green','Yellow','Blue','Violet'])
#print(help(mypd_series.map))

# 使用字典
mynewpd_series = mypd_series.map({'Green':'Pink','Blue':'Magenta'})
print(mynewpd_series) # Yellow 和 Violet 颜色没有替换项，因此转换为 NaN

# 使用 lambda 函数
my_series_func = mypd_series.map(lambda x: f" I love {x} color ")
print(my_series_func)

# 使用 na_action 参数
def myfunc(x):
    return f'I love {x} color '

mypd_series3 = mypd.Series(['Green','Yellow',mynp.NaN,'Violet'])
my_series_func2 = mypd_series3.map(myfunc, na_action='ignore') # 为了保持为 NaN，使用 na_action 参数以避免对缺失值应用函数
print(my_series_func2)
```

输出：

```
0 Pink
1 NaN
2 Magenta
3 NaN
dtype: object

0 I love Green color
1 I love Yellow color
2 I love Blue color
3 I love Violet color
dtype: object

0 I love Green color
1 I love Yellow color
2 NaN
3 I love Violet color
dtype: object
```

注意：前面的代码包含在（程序名：`Chap7_Example7.23.py`）中。

总之，部分转换针对数据的特定子集，而全局转换应用于整个数据结构。Pandas 提供了广泛的内置函数和方法来高效执行这两种类型的转换，使其成为数据操作和分析的宝贵工具。

## 迭代 Series 的元素

我们可以使用 `items()` 方法迭代 Series 的元素，如代码 `Chap7_Example7.24.py` 所示：

```python
import pandas as mypd

mypd_series = mypd.Series(['Green','Yellow','Blue','Violet'])

for index,value in mypd_series.items():
    print(f'{index} ---> {value}')
```

输出：

```
0 ---> Green
1 ---> Yellow
2 ---> Blue
3 ---> Violet
```

注意：前面的代码包含在（程序名：`Chap7_Example7.24.py`）中。

## 结论

在本章中，我们探索了 Python 中 pandas Series 的复杂世界，为读者提供了多样化的技能集，以有效地分析和操作数据。我们首先深入探讨了 pandas Series，确保牢固掌握 Series 创建、数据访问、切片和筛选等基本概念。然后，我们进入了更高级的领域，涵盖了诸如使用可调用对象、利用基本属性、使用多功能的 `apply` 方法应用函数、聚合数据以及执行基本算术运算等主题。还强调了 Series 转换和有效的迭代技术，以实现全面的理解。有了这个坚实的基础，读者现在已准备好自信地处理数据分析和操作任务，并掌握了 Python 中 Pandas Series 的强大功能。在下一章中，我们将学习数据科学中的 pandas DataFrame，因为它作为处理二维标签数据的主要数据结构，类似于电子表格或 SQL 表。Pandas DataFrame 提供了广泛的数据操作、探索和分析功能，使其在数据清理、转换、聚合和可视化等各种数据科学任务中不可或缺。在下一章中，我们将探索如何查看和检查 Pandas DataFrame，包括访问数据、汇总数据以及通过各种描述性统计和可视化技术理解 DataFrame 的结构和内容的方法。

## 要点回顾

*   Pandas 是一个用于数据操作和分析的流行 Python 库。
*   它提供了两种主要的数据结构：`Series`（一维）和 `DataFrame`（二维）。
*   使用 `import pandas as mypd` 导入库，并通常使用 `mypd` 作为别名。
*   使用 `read_csv()` 和 `read_excel()` 等函数从 CSV、Excel、SQL 等各种来源读取数据。
*   使用 `head()`、`tail()` 和 `info()` 等方法执行基本数据探索。
*   使用 `dtypes` 属性检查数据类型。
*   使用 `sum()`、`mean()`、`count()` 等函数聚合数据。
*   使用 pandas 的内置绘图功能以及与 Matplotlib 的集成来可视化数据。
*   Pandas Series 是带有标签的单列数据。
*   Pandas Series 可以从多种不同类型的数据创建，例如列表、字典、numpy 数组和 CSV 文件。




*   Pandas Series 提供了多种用于访问和操作数据的函数，例如切片、筛选和索引。

*   Pandas Series 可以执行基本的算术运算，例如加法、减法、乘法和除法。

*   Pandas Series 可以使用多种方法进行操作，例如排序、排名和聚合。

问题

1.  什么是 Pandas Series，它与 DataFrame 有何不同？

2.  Pandas Series 构造函数的用途是什么？

3.  如何通过传递列表、字典和 NumPy 数组来创建 Pandas Series？

4.  在探索 Pandas Series 时，`copy` 参数的作用是什么？

5.  如何使用 `head` 和 `tail` 方法从 Pandas Series 中访问值？

6.  有哪些方法可以用于访问 Pandas Series 中的元素？

7.  什么是 Pandas Series 切片？

8.  如何在 Pandas Series 中使用 `loc` 和 `iloc` 索引器提取值？

9.  如何在 Pandas Series 中使用布尔值进行基于条件的选择？

10. 筛选 Pandas Series 涉及哪些步骤？

11. 如何使用可调用对象来选择 Pandas Series 中的元素？

12. Pandas Series 对象有哪些有用的属性？

13. `apply` 方法如何与 Pandas Series 一起使用？

14. 如何聚合 Pandas Series 中的数据？

15. 可以对 Pandas Series 执行哪些基本的算术运算？

16. 如何对 Pandas Series 执行与标量值的算术运算？

17. 在两个 Pandas Series 对象之间执行算术运算的过程是什么？

18. 如何转换 Pandas Series 对象？

19. 遍历 Pandas Series 元素的方法是什么？

加入我们的书籍 Discord 空间

加入书籍的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

**[`discord.bpbonline.com`](https://discord.bpbonline.com)**

![](img/fm1.png)

# 第 8 章：在 Python 中探索用于数据科学的 Pandas DataFrame

引言

在上一章中，我们学习了 Pandas Series。在本章中，我们将探索 Pandas DataFrame。一个被称为 DataFrame 的二维带标签数据结构，可以在其列中承载多种数据类型。它类似于电子表格或表格，能够容纳各种数据类型，并便于对整行或整列进行操作。Pandas DataFrame 在管理具有多个变量的结构化表格数据方面表现出色。Pandas DataFrame 提供的灵活性和功能包括处理缺失数据的支持，这使得它们对于多样且复杂的数据分析任务尤其有价值。通常，我们会从 Pandas Series 开始，然后将它们组合成 DataFrame，以利用这两种结构在处理数据操作和分析不同方面的优势。

让我们学习一些关于 Pandas DataFrame 的概念。

结构

本章将讨论以下主题：

*   Pandas DataFrame 构造函数

*   DataFrame 的 Pandas 方法和属性

*   删除包含空值的 DataFrame 行

*   DataFrame 的算术运算符

*   向 DataFrame 添加新列

*   在 DataFrame 上使用 `fillna()` 方法

*   对 DataFrame 的值进行排序

*   按多列对 DataFrame 进行排序

*   基于索引对 DataFrame 进行排序

*   使用 `rank()` 方法对值序列进行排名

*   从 DataFrame 中筛选数据

*   DataFrame 中的包含检查

*   使用 `isnull` 和 `notnull` 方法

*   使用 `duplicated` 方法

*   在 DataFrame 中使用 `drop_duplicates` 方法

*   使用 `unique` 和 `nunique` 方法

目标

在本章结束时，读者将对 Python 中与 Pandas DataFrame 相关的广泛主题有所了解，从而掌握进行有效数据操作和分析所需的技能和知识。我们将探讨 Pandas DataFrame，读者将深入了解 DataFrame 的构建以及仅适用于 DataFrame 的独特方法和属性。我们将解决处理缺失数据、算术运算以及向 DataFrame 添加新列等关键任务。还将介绍使用 `fillna` 方法处理缺失值。我们将深入探讨 DataFrame 中的数据排序、排名和筛选，以及检查数据包含性、识别缺失值和处理重复项的技术。最后，读者将能够理解 Pandas DataFrame 的概念，并能够区分 Pandas Series。

Pandas DataFrame

一个二维、大小可变、可能包含异构数据的带标签轴（行和列）的表格数据结构被称为 Pandas DataFrame。数据以表格形式在行和列中对齐，这是一种二维数据结构。数据、行和列是 Pandas DataFrame 的三个主要组成部分。数据表示类似于 SQL 表或电子表格。我们可以说 DataFrame 是一系列集合对象。让我们看看 Python 中 Pandas DataFrame 的一些关键概念。

Pandas DataFrame 构造函数

我们可以使用以下构造函数创建 Pandas DataFrame：

`pandas.DataFrame(data=None, index=None, columns=None, dtype=None, copy=False)`

解释如下：

*   `data`：此参数用于指定 DataFrame 的数据。它可以是字典、字典列表、NumPy 数组或其他 DataFrame 等数据结构。如果未提供数据，则创建一个空的 DataFrame。

*   `index`：此参数用于指定 DataFrame 的行标签。它可以是列表、数组或其他 DataFrame 等数据结构。如果未指定索引，则创建默认的整数索引。

*   `columns`：此选项用于指定 DataFrame 的列标签。它可以是列表、数组或其他 DataFrame 等数据结构。如果未指定列，则创建默认的列标签集。

*   `dtype`：`dtype` 选项用于指定 DataFrame 中列的数据类型。可以是将列名映射到数据类型的字典，也可以是单一数据类型，例如 `int` 或 `float`。

*   `copy`：使用 `copy` 参数来指定是否复制数据。如果 `copy=True`，则创建数据的新副本。如果 `copy=False`，则使用原始数据。

Pandas DataFrame 创建

观察以下代码 `Chap8_Example8.1.py` 以了解 Pandas DataFrame 的创建：

```python
import pandas as mypd

mydict = {'myname': ['Alex', 'John', 'Michael', 'Tom'],

'myage': [35, 45, 55, 65],

'mycountry': ['UK', 'USA', 'Australia', 'Finland']}

mypd_dataframe = mypd.DataFrame(mydict)

print(mypd_dataframe)

print('-'*50)

# creating a DataFrame from a list of dictionaries

mylist = [{'myname': 'Alex', 'myage': 35, 'mycountry': 'UK'},

{'myname': 'John', 'myage': 45, 'mycountry': 'USA'},

{'myname': 'Michael', 'myage': 55, 'mycountry': 'Australia'},

{'myname': 'Tom', 'myage': 65, 'mycountry': 'Finland'}]

my_pd_dataframe2 = mypd.DataFrame(mylist)

print(my_pd_dataframe2)

print(my_pd_dataframe2.ndim)

print(my_pd_dataframe2.shape)

#print(help(mypd.DataFrame))

print('-'*50)

# creating a DataFrame from a dictionary of series objects

myname = mypd.Series(['Alex', 'John', 'Michael', 'Tom'])

myage = mypd.Series([35, 45, 55, 65])

mycountry = mypd.Series(['UK', 'USA', 'Australia', 'Finland'])

mypd_dataframe = mypd.DataFrame({'myname':myname,'myage':myage,'mycountry':mycountry})

print(mypd_dataframe)
```

输出：

```
myname myage mycountry
0 Alex 35 UK
1 John 45 USA
2 Michael 55 Australia
3 Tom 65 Finland
--------------------------------------------------
myage mycountry myname
0 35 UK Alex
1 45 USA John
2 55 Australia Michael
3 65 Finland Tom
2
(4,3)
```



--------------------------------------------------

`myname` `myage` `mycountry`

0 Alex 35 UK

1 John 45 USA

2 Michael 55 Australia

3 Tom 65 Finland

注意：前面的代码包含在（程序名：`Chap8_Example8.1.py`）中。

一个需要注意的重要点是，`dtype`属性适用于 Series 对象，而对于 DataFrame，我们将使用`dtypes`属性，该属性返回 DataFrame 中的数据类型，即每列的数据类型对应的 Series。

我们也可以从元组对象的字典创建 DataFrame，这部分内容留给大家练习。我们有能力解决它，可以通过将`[]`替换为`()`来实现。

Pandas 用于 DataFrame 的方法和属性

大多数方法和属性既适用于 Series 对象，也适用于 DataFrame，例如`shape`、`ndim`、`index`、`values`（属性），以及`head()`、`tail()`等方法。让我们讨论一下专门适用于 DataFrame 对象的方法和属性：

*   `dtypes`属性：由于 DataFrame 包含多列，`dtypes`属性将适用于 DataFrame 对象，而 DataFrame 对象没有`dtype`属性。有一个`value_counts()`方法将根据数据类型返回列数。此属性将返回一个 Series 对象。

*   `columns`属性：此属性将返回 DataFrame 的列标签。需要注意的是，列名在内部仅表示索引对象。我们可以定义自己的列名。

*   `axes`属性：此属性将返回表示 DataFrame 轴的列表。行索引意味着范围索引，即`axes=0`，列索引意味着`axes=1`。请参考以下代码以更好地理解：

请观察代码`Chap8_Example8.2.py`以更好地理解：

```python
import pandas as mypd
import numpy as mynp

mydf = mypd.read_csv('student.csv')
print(mydf.dtypes)
print(mydf.dtypes.value_counts())

# column names
# dataframe creation using ndarray
myndarray = mynp.array([[1,2,3],[4,5,6],[7,8,9]])
mydf2 = mypd.DataFrame(myndarray)
print(mydf2) # with default column names 0 1 and 2
print('-'*50)
mydf3 = mypd.DataFrame(myndarray, columns=["a","b","c"])
print(mydf3)
print(mydf3.columns) # index object containing column names
print('-'*50)
# axes
print(mydf3.axes) # list of axes object is returned [rowindex, columnindex]
```

输出：

```
id int64
name object
class object
mark int64
gender object
dtype: object

object 3
int64 2
Name: count, dtype: int64

2 1 2
2 1 2 3
2 4 5 6
2 7 8 9

a b c
2 1 2 3
2 4 5 6
2 7 8 9

Index(['a', 'b', 'c'], dtype='object')

[RangeIndex(start=0, stop=3, step=1), Index(['a', 'b', 'c'], dtype='object')]
```

注意：前面的代码包含在（程序名：`Chap8_Example8.2.py`）中。

为了从 DataFrame 中仅选择一列所需的数据，我们将使用`mydf.column_name`或`mydf['column_name']`。（后者更推荐，因为列名可能包含空格）。

为了从 DataFrame 中选择多列，你可以使用`mydf[['column_name1'], ['column_name2']]`。

现在，让我们讨论一些专门用于 DataFrame 的方法：

*   `info()`方法：DataFrame 的摘要信息是使用`info()`方法生成的。强烈建议在使用 DataFrame 之前使用此方法。`info()`方法的输出可以通过使用以下语法和代码`Chap8_Example8.3.py`中突出显示的参数进行自定义：

    ```python
    info(verbose: 'bool | None' = None, buf: 'WriteBuffer[str] | None' = None, max_cols: 'int | None' = None, memory_usage: 'bool | str | None' = None, show_counts: 'bool | None' = None)
    ```

    ```python
    import pandas as mypd

    # complete information of dataframe is displayed
    mydf = mypd.read_csv('student.csv', index_col = ['id'])
    print(mydf.info())
    print('-'*50)

    # verbose=False
    print(mydf.info())

    # verbose=False, memory_usage=False
    print('-'*50)
    print(mydf.info(verbose=False, memory_usage=False))

    # show_counts=False
    print('-'*50)
    print(mydf.info(show_counts=False))
    ```

    输出：

    ```
    <class 'pandas.core.frame.DataFrame'>
    Index: 35 entries, 1 to 35
    Data columns (total 4 columns):
     #   Column     Non-Null Count  Dtype
    ---  ------     --------------  -----
     0   name       35 non-null     object
     1   class      35 non-null     object
     2   mark       35 non-null     int64
     3   gender     35 non-null     object
    dtypes: int64(1), object(3)
    memory usage: 1.4+ KB
    None
    --------------------------------------------------
    <class 'pandas.core.frame.DataFrame'>
    Index: 35 entries, 1 to 35
    Data columns (total 4 columns):
     #   Column     Non-Null Count  Dtype
    ---  ------     --------------  -----
     0   name       35 non-null     object
     1   class      35 non-null     object
     2   mark       35 non-null     int64
     3   gender     35 non-null     object
    dtypes: int64(1), object(3)
    memory usage: 1.4+ KB
    None
    --------------------------------------------------
    <class 'pandas.core.frame.DataFrame'>
    Index: 35 entries, 1 to 35
    Columns: 4 entries, name to gender
    dtypes: int64(1), object(3)None
    --------------------------------------------------
    <class 'pandas.core.frame.DataFrame'>
    Index: 35 entries, 1 to 35
    Data columns (total 4 columns):
     #   Column     Dtype
    ---  ------     -----
     0   name       object
     1   class      object
     2   mark       int64
     3   gender     object
    dtypes: int64(1), object(3)
    memory usage: 1.4+ KB
    None
    ```

    注意：前面的代码包含在（程序名：`Chap8_Example8.3.py`）中。

    演示`buf`参数用法的代码在代码`Chap8_Example8.4.py`中提及，如下所示：

    ```python
    import pandas as mypd
    import io

    mydf = mypd.read_csv('student.csv', index_col = ['id'])
    # mydf.info() # we already saw that the result will be displayed to the console
    mybuffer = io.StringIO()
    mydf.info(buf=mybuffer) # will not be displayed to the console
    myvar = mybuffer.getvalue()
    with open("df_information.txt",'w',encoding='utf-8') as myfile:
        myfile.write(myvar)
    print("View df_information.txt for reading the details")
    ```

    `df_information.txt`的输出如下所示：

    ```
    <class 'pandas.core.frame.DataFrame'>
    Index: 35 entries, 1 to 35
    Data columns (total 4 columns):
     #   Column     Non-Null Count  Dtype
    ---  ------     --------------  -----
     0   name       35 non-null     object
     1   class      35 non-null     object
     2   mark       35 non-null     int64
     3   gender     35 non-null     object
    dtypes: int64(1), object(3)
    memory usage: 1.4+ KB
    ```

    注意：前面的代码包含在（程序名：`Chap8_Example8.4.py`）中。

    该代码使用 pandas 库读取一个名为`student.csv`的 CSV 文件，并将其分配给一个名为`mydf`的 DataFrame。然后，它使用`info()`方法获取有关 DataFrame 的信息，例如行数、列数和数据类型。它没有将信息显示到控制台，而是将其保存到一个名为`mybuffer`的缓冲区中。然后，使用`write()`方法将缓冲区的内容写入一个名为`df_information.txt`的文本文件中。最后，向控制台打印一条消息，指示可以在`df_information.txt`文件中找到详细信息。

*   `sample()`方法：每当需要从 DataFrame 中获取随机记录时，我们将使用`sample()`方法。将从对象的某个轴返回项目的随机样本，如以下语法和代码`Chap8_Example8.5.py`中所示：

    ```python
    sample(n: 'int | None' = None, frac: 'float | None' = None, replace: 'bool_t' = False, weights=None, random_state: 'RandomState | None' = None, axis: 'Axis | None' = None, ignore_index: 'bool_t' = False)
    ```

    ```python
    import pandas as mypd

    mydf = mypd.read_csv('student.csv')
    #print(help(mydf.sample))
    print(mydf.sample()) # random data will be displayed to the console

    # Using 'n' parameter to get multiple sample records
    print('-'*50)
    ```



# 数据处理与操作

## 随机抽样

使用 `sample()` 方法可以从数据框中随机抽取记录。

```python
print(mydf.sample(n=2))  # 每次抽取 2 条不同的记录
```

使用 `frac` 参数可以获取指定比例的随机记录。

```python
print('-'*50)
print(mydf.sample(frac=.2))  # 抽取总数的 20%
```

**输出：**

```
id name class mark gender
28 29 Tess Played Seven 55 male
--------------------------------------------------
id name class mark gender
31 32 Binn Rott Seven 90 female
5 6 Alex John Four 55 male
--------------------------------------------------
id name class mark gender
10 11 Ronald Six 89 female
11 12 Recky Six 94 female
19 20 Jackly Nine 65 female
33 34 Gain Toe Seven 69 male
29 30 Reppy Red Six 79 female
22 23 Herod Eight 79 male
2 3 Arnold Three 55 male
```

> **注意：** 上述代码在程序 `Chap8_Example8.5.py` 中有介绍。

如果需要显示数据框中的两列随机列，可以使用以下代码：

```python
print(mydf.sample(n=2, axis=1))
```

## 删除包含空值的数据框行

将要使用的方法是 `dropna()` 方法。使用此方法，由于存在多列，提供了更多的选项。数据框中至少有一个缺失值的行将被删除。请参考以下语法以及代码 `Chap8_Example8.6.py` 以获得更好的理解：

```python
dropna(*, axis: 'Axis' = 0, how: 'AnyAll | lib.NoDefault' = <no_default>, thresh: 'int | lib.NoDefault' = <no_default>, subset: 'IndexLabel | None' = None, inplace: 'bool' = False, ignore_index: 'bool' = False)
```

```python
import pandas as mypd

mydf = mypd.read_csv('sample_dropna.csv')

#print(help(mydf.dropna))

print(mydf)
print('-'*50)

mydf1 = mydf.dropna()
print(mydf1)
```

**输出：**

```
Employee Name Salary Location
0 John Deo 100000.0 Hyderabad
1 Max Ruin 200000.0 Mumbai
2 Arnold 130000.0 Bengaluru
3 Krish Star 140000.0 Delhi
4 John Mike 150000.0 Chennai
5 Alex John 160000.0 Kolkata
6 My John Rob 10000.0 Bhopal
7 Asruid 170000.0 Raipur
8 Tes Qry NaN NaN
9 Big John 109000.0 NaN
10 NaN NaN NaN
--------------------------------------------------
Employee Name Salary Location
0 John Deo 100000.0 Hyderabad
1 Max Ruin 200000.0 Mumbai
2 Arnold 130000.0 Bengaluru
3 Krish Star 140000.0 Delhi
4 John Mike 150000.0 Chennai
5 Alex John 160000.0 Kolkata
6 My John Rob 10000.0 Bhopal
7 Asruid 170000.0 Raipur
```

> **注意：** 上述代码在程序 `Chap8_Example8.6.py` 中有介绍。

我们可以看到，至少有一个 `NaN` 值的行已被删除。我们可以调整 `how` 参数，以便删除具有任意或所有 `NaN` 值的行。我们看到包含任意 `NaN` 列的行已被删除。`how` 的默认值是 `any`。现在，让我们通过查看以下代码 `Chap8_Example8.7.py` 来查看使用 `all` 值的输出：

```python
import pandas as mypd

mydf = mypd.read_csv('sample_dropna.csv')

mydf1 = mydf.dropna(how='all')
print(mydf1)
```

**输出：**

```
Employee Name Salary Location
0 John Deo 100000.0 Hyderabad
1 Max Ruin 200000.0 Mumbai
2 Arnold 130000.0 Bengaluru
3 Krish Star 140000.0 Delhi
4 John Mike 150000.0 Chennai
5 Alex John 160000.0 Kolkata
6 My John Rob 10000.0 Bhopal
7 Asruid 170000.0 Raipur
8 Tes Qry NaN NaN
9 Big John 109000.0 NaN
```

> **注意：** 上述代码在程序 `Chap8_Example8.7.py` 中有介绍。

我们可以说最后一行被删除了，因为所有列都包含 `NaN` 值。

到目前为止，我们看到 `dropna` 方法返回一个新的数据框。但假如有一个要求是使用同一个数据框并删除具有缺失值的行，那么我们将通过将 `inplace` 参数设置为 `True` 来使用，如代码 `Chap8_Example8.8.py` 所示：

```python
import pandas as mypd

mydf = mypd.read_csv('sample_dropna.csv')

mydf.dropna(inplace=True)
print(mydf)
```

**输出：**

```
Employee Name Salary Location
0 John Deo 100000.0 Hyderabad
1 Max Ruin 200000.0 Mumbai
2 Arnold 130000.0 Bengaluru
3 Krish Star 140000.0 Delhi
4 John Mike 150000.0 Chennai
5 Alex John 160000.0 Kolkata
6 My John Rob 10000.0 Bhopal
7 Asruid 170000.0 Raipur
```

> **注意：** 上述代码在程序 `Chap8_Example8.8.py` 中有介绍。

假如有一个要求是删除特定列具有缺失值的行，那么我们将使用 `subset` 参数，如下所示：

```python
mydf.dropna(subset=['Location'])
```

如果 `Location` 列包含缺失值，那么我们将删除该行，如下所示：

```python
mydf.dropna(subset=['Location', 'Salary'])
```

如果 `Location` 或 `Salary` 列包含缺失值，那么我们将只删除该行，使用以下命令，如代码 `Chap8_Example8.9.py` 所示：

```python
import pandas as mypd

mydf = mypd.read_csv('sample_dropna.csv')

mydf1 = mydf.dropna(subset=['Salary'])  # 如果'Salary'有缺失值，则只删除该行。
print(mydf1)
print('-'*50)

mydf2 = mydf.dropna(subset=['Location', 'Salary'])  # 如果'Location'或'Salary'有缺失值，则只删除该行。
print(mydf2)
```

**输出：**

```
Employee Name Salary Location
0 John Deo 100000.0 Hyderabad
1 Max Ruin 200000.0 Mumbai
2 Arnold 130000.0 Bengaluru
3 Krish Star 140000.0 Delhi
4 John Mike 150000.0 Chennai
5 Alex John 160000.0 Kolkata
6 My John Rob 10000.0 Bhopal
7 Asruid 170000.0 Raipur
9 Big John 109000.0 NaN
--------------------------------------------------
Employee Name Salary Location
0 John Deo 100000.0 Hyderabad
1 Max Ruin 200000.0 Mumbai
2 Arnold 130000.0 Bengaluru
3 Krish Star 140000.0 Delhi
4 John Mike 150000.0 Chennai
5 Alex John 160000.0 Kolkata
6 My John Rob 10000.0 Bhopal
7 Asruid 170000.0 Raipur
```

> **注意：** 上述代码在程序 `Chap8_Example8.9.py` 中有介绍。

到目前为止，我们已经看到了如何删除包含缺失值的行，因为 `axis` 参数的默认值为零。删除了包含缺失值的行。让我们看看当 `axis=1` 时会发生什么。包含缺失值的列将被删除。请参考以下代码 `Chap8_Example8.10.py`：

```python
import pandas as mypd

mydf = mypd.read_csv('sample_axis.csv')

print(mydf)
print('-'*50)

mydf1 = mydf.dropna(axis=1)  # 如果'Salary'有缺失值，则只删除该行。
print(mydf1)
```

**输出：**

```
Employee Name Salary Location
0 John Deo 100000.0 Hyderabad
1 Tes Qry NaN NaN
2 Big John 109000.0 NaN
3 Johnny NaN NaN
--------------------------------------------------
Employee Name
0 John Deo
1 Tes Qry
2 Big John
3 Johnny
```

> **注意：** 上述代码在程序 `Chap8_Example8.10.py` 中有介绍。

## 数据框的算术运算符

算术运算不能直接应用于数据框对象，因为它包含多个列。但是，可以通过选择数据框的特定列来执行算术运算，因为数据框的每一列都是一个序列对象，如以下代码 `Chap8_Example8.11.py` 所示：

```python
import pandas as mypd

mydf = mypd.read_csv('Arithmetic_Example.csv')

print(mydf)
print('-'*50)

print("Addition:------------------")
print(mydf['Salary'].add(1000))  # print(mydf['Salary']+ 1000) 1000 被广播到序列的每个值

print("Subtraction:------------------")
print(mydf['Salary'].sub(1000))

print("Multiplication:------------------")
print(mydf['Salary'].mul(1000))

print("Division:------------------")
print(mydf['Salary'].div(1000))
```

**输出：**

```
Employee Name Salary
0 John Deo 10000
1 Donald 20000
2 Recky 40000
3 Depp 50000
--------------------------------------------------
Addition:------------------
0 11000
1 21000
2 41000
3 51000
Name: Salary, dtype: int64
Subtraction:------------------
0 9000
1 19000
2 39000
3 49000
Name: Salary, dtype: int64
Multiplication:------------------
0 10000000
1 20000000
2 40000000
3 50000000
Name: Salary, dtype: int64
Division:------------------
0 10.0
1 20.0
2 40.0
3 50.0
Name: Salary, dtype: float64
```



注意：前面的代码包含在（程序名称：`Chap8_Example8.11.py`）中。

## 向数据框添加新列

让我们看看使用 `mydf['column'] = value` 的第一种方法：如以下代码 `Chap8_Example8.12.py` 所示：

```python
import pandas as mypd

mydf = mypd.read_csv('employees._salary2.csv')

print(mydf)

print('-'*50)

# 如果指定的列已存在，则旧值将被新值替换

mydf['salary'] = 20000

print(mydf)

print('-'*50)

# 现在尝试向 DataFrame 对象添加 City 列，但该列下的所有行

# 值都将为 Durg

mydf['City'] = "Durg"

print(mydf)

print('-'*50)

# 现在将添加 Country 列，为每一行提供不同的国家。这里有 3 行数据

# 所以，我们将提供 3 个不同的国家

mydf['Country'] = ['India','UK','Australia']

print(mydf)

print('-'*50)

# 请注意，如果我们这里只提供 2 个国家名称而不是 3 个，那么我们将

# 遇到 ValueError

mydf['Age'] = [10,20]

print(mydf)
```

输出：

```
Employee Name Salary
0 John Deo 100000.0
1 Donald NaN
2 Recky 400000.0
--------------------------------------------------
Employee Name Salary salary
0 John Deo 100000.0 20000
1 Donald NaN 20000
2 Recky 400000.0 20000
--------------------------------------------------
Employee Name Salary salary City
0 John Deo 100000.0 20000 Durg
1 Donald NaN 20000 Durg
2 Recky 400000.0 20000 Durg
--------------------------------------------------
Employee Name Salary salary City Country
0 John Deo 100000.0 20000 Durg India
1 Donald NaN 20000 Durg UK
2 Recky 400000.0 20000 Durg Australia
ValueError: Length of values (2) does not match length of index (3)
```

注意：前面的代码包含在（程序名称：`Chap8_Example8.12.py`）中。

使用以下第二种方法，利用 `insert` 方法：

`mydf.insert(1, 'column' , value)`

可以在所需位置插入列。请参考以下语法以及代码 `Chap8_Example8.13.py`：

`insert(loc: 'int', column: 'Hashable', value: 'Scalar | AnyArrayLike', allow_duplicates: 'bool | lib.NoDefault' = <no_default>)`

```python
import pandas as mypd

mydf = mypd.read_csv('employees_salary2.csv')

# print(help(mydf.insert))

print(mydf)

print('-'*50)

mydf.insert(1,'City',['Durg','Raipur','Bhilai'])

print(mydf)

print('-'*50)

# ValueError

mydf.insert(1,'City',['Hyderabad','Bhopal','Indore']) # 如果 allow_duplicates = True，那么新的 City 列将被添加

print(mydf)
```

输出：

```
Employee Name Salary
John Deo 100000.0
1 Donald NaN
2 Recky 400000.0
Employee Name City Salary
0 John Deo Durg 100000.0
1 Donald Raipur NaN
2 Recky Bhilai 400000.0
ValueError: cannot insert City, already exists
```

注意：前面的代码包含在（程序名称：`Chap8_Example8.13.py`）中。

## 在数据框中使用 fillna() 方法

当数据框或序列包含缺失值或 `NaN` 值时，可以使用 pandas 中的 `fillna` 方法将其替换为预设值或计算值。它有助于处理包含缺失数据的数据集。请参考以下语法以及代码 `Chap8_Example8.14.py`：

`fillna(value: 'Hashable | Mapping | Series | DataFrame | None' = None, *, method: 'FillnaOptions | None' = None, axis: 'Axis | None' = None, inplace: 'bool_t' = False, limit: 'int | None' = None, downcast: 'dict | None | lib.NoDefault' = <no_default>)`

```python
import pandas as mypd

mydf = mypd.read_csv('sample_fillna.csv')

# print(help(mydf.fillna))

print(mydf)

print('-'*50)

mydf1 = mydf.fillna(0) # 用 0 替换/填充缺失值

print(mydf1)

print('-'*50)

# 但是用 0 替换缺失值没有意义

# 建议在缺失位置提供有意义的值

# 根据列的数据类型，我们可以为不同的列提供不同的填充值

# 现在，我们将用 20000 替换 salary 列的每个缺失值

mydf['Salary'].fillna(20000, inplace=True)

print(mydf)

print('-'*50)

# 用 'Dummy' 值填充 Employee Name

mydf['Employee Name'].fillna('Dummy', inplace=True)

print(mydf)
```

输出：

```
Employee Name Salary Location
0 My John Rob 10000.0 Bhopal
1 Asruid 170000.0 Raipur
2 Tes Qry NaN
3 Big John 109000.0 NaN
4 NaN NaN NaN
--------------------------------------------------
Employee Name Salary Location
0 My John Rob 10000.0 Bhopal
1 Asruid 170000.0 Raipur
2 Tes Qry 0.0 0
3 Big John 109000.0 0
4 0 0.0 0
--------------------------------------------------
Employee Name Salary Location
0 My John Rob 10000.0 Bhopal
1 Asruid 170000.0 Raipur
2 Tes Qry 20000.0 NaN
3 Big John 109000.0 NaN
4 NaN 20000.0 NaN
--------------------------------------------------
Employee Name Salary Location
0 My John Rob 10000.0 Bhopal
1 Asruid 170000.0 Raipur
2 Tes Qry 20000.0 NaN
3 Big John 109000.0 NaN
4 Dummy 20000.0 NaN
```

注意：前面的代码包含在（程序名称：`Chap8_Example8.14.py`）中。

如果我们查看 `sample_fillna.csv` 文件，会发现 salary 列的值是 `int` 类型。但由于某些行中存在 `NaN` 值，我们得到的该列输出是 `float` 数据类型。因此，内存会被浪费，因为与 `float` 数据类型相比，`int` 数据类型占用的内存更少。所以，我们将借助 `astype()` 方法将特定列转换为所需的数据类型。数据框列类型将使用 `astype()` 方法进行转换，从而带来内存利用的优势。因此，首先使用 `dropna()` 方法，然后使用 `astype()` 方法将其转换为 `int` 类型，如代码 `Chap8_Example8.15.py` 所示：

```python
import pandas as mypd

mydf = mypd.read_csv('sample_fillna.csv')

mydf.dropna(inplace=True)

print(mydf)

print(mydf.info())

print('-'*50)

mydf['Salary']=mydf['Salary'].astype('int')

print(mydf) # int 类型

print(mydf.info())
```

输出：

```
Employee Name Salary Location
0 My John Rob 10000.0 Bhopal
1 Asruid 170000.0 Raipur
<class 'pandas.core.frame.DataFrame'>
Index: 2 entries, 0 to 1
Data columns (total 3 columns):
 #   Column          Non-Null Count  Dtype
---  ------          --------------  -----
 0   Employee Name   2 non-null      object
 1   Salary          2 non-null      float64
 2   Location        2 non-null      object
dtypes: float64(1), object(2)
memory usage: 64.0+ bytes
None
--------------------------------------------------
Employee Name Salary Location
0 My John Rob 10000 Bhopal
1 Asruid 170000 Raipur
<class 'pandas.core.frame.DataFrame'>
Index: 2 entries, 0 to 1
Data columns (total 3 columns):
 #   Column          Non-Null Count  Dtype
---  ------          --------------  -----
 0   Employee Name   2 non-null      object
 1   Salary          2 non-null      int32
 2   Location        2 non-null      object
dtypes: int32(1), object(2)
memory usage: 56.0+ bytes
None
```

注意：前面的代码包含在（程序名称：`Chap8_Example8.15.py`）中。

从当前示例中，我们可以看到，当我们从 `float` 类型更改为 `int` 类型时，内存使用量减少了，即从 `64.0 + bytes` 减少到 `56.0 + bytes`。

现在，可能存在这样一种情况：某个特定列包含多个项目。因此，如果我们每次都创建该值的单独副本，那么性能将因更多的内存使用而受到影响，从而降低内存利用率。

例如，考虑以下 CSV 文件 `category_example.csv`。我们会发现，在包含多个员工姓名的 `City` 列下，有像 `Hyderabad`、`Bhopal` 和 `Indore` 这样重复的城市名称。因此，如果每次都创建副本，那么内存使用量会更大。所以，更好的选择是创建一次副本，然后在需要的地方多次重用相同的值，而不是多次创建相同的值，这将提高内存利用率和性能。这种方法只有在我们使用 `category` 类型时才可能实现，如代码 `Chap8_Example8.16.py` 所示：

```python
import pandas as mypd

mydf = mypd.read_csv('category_example.csv')

print(mydf.info())

print('-'*50)

mydf['City'] = mydf['City'].astype('category')

print(mydf.info())
```

输出：




## 数据类型转换与内存优化

```python
<class 'pandas.core.frame.DataFrame'>

RangeIndex: 648 entries, 0 to 647

Data columns (total 3 columns):

# Column Non-Null Count Dtype

--- ------ -------------- -----

0 Employee Name 648 non-null object

1 Salary 648 non-null int64

2 City 648 non-null object

dtypes: int64(1), object(2)

memory usage: 15.3+ KB

None

--------------------------------------------------

<class 'pandas.core.frame.DataFrame'>

RangeIndex: 648 entries, 0 to 647

Data columns (total 3 columns):

# Column Non-Null Count Dtype

--- ------ -------------- -----

0 Employee Name 648 non-null object

1 Salary 648 non-null int64

2 City 648 non-null category

dtypes: category(1), int64(1), object(1)

memory usage: 11.0+ KB

None
```

注意：前面的代码在（程序名：`Chap8_Example8.16.py`）中有所涵盖。

我们可以看到，文件`category_example.csv`中有 648 个条目，内存使用量已从 15.3 +KB 改进到 11.0 + KB。此外，我们可以观察到`City`列的类型是`category`而不是字符串类型（`object`）。Pandas 特定的数据类型是`category`类型。

## 数据框的值排序

为了对数据框对象的值进行排序，我们将使用`sort_values()`方法。`by`参数可用于指定一个列，基于该列进行排序，如以下语法和代码`Chap8_Example8.17.py`所示：

```python
sort_values(by: 'IndexLabel', *, axis: 'Axis' = 0, ascending: 'bool | list[bool] | tuple[bool, ...]' = True, inplace: 'bool' = False, kind: 'SortKind' = 'quicksort', na_position: 'str' = 'last', ignore_index: 'bool' = False, key: 'ValueKeyFunc | None' = None)
```

```python
import pandas as mypd

mydf = mypd.read_csv('sorting_example.csv')

# print(help(mydf.sort_values))

print(mydf)

print('-'*50)

mydf.sort_values(by = 'Salary', inplace=True , ascending=False) # by default ascending order so sorting in descending order

print(mydf)

print('-'*50)

# sorting values based on reverse of alphabetical order of City column

mydf2 = mydf.sort_values(by = "City", ascending=False)

print(mydf2)

print('-'*50)

# By default NaN came at last position. But suppose we want to place NAs at first, we will be using na_position = 'first'

mydf3 = mydf.sort_values(by = "City", ascending=False, na_position='first')

print(mydf3)
```

输出：

```
Employee Name Salary City

0 Rahul 100000.0 Bhopal

1 Saurabh 200000.0 Hyderabad

2 Divya 130000.0 Durg

3 Mintoo 140000.0 Raipur

4 Ankit 10000.0 NaN

5 Ashwin 170000.0 Lara

6 Rohit NaN Manuguru

7 Khali 109000.0 Bilaspur

8 Neeharika 400000.0 Mahasamund

--------------------------------------------------

Employee Name Salary City

8 Neeharika 400000.0 Mahasamund

1 Saurabh 200000.0 Hyderabad

5 Ashwin 170000.0 Lara

3 Mintoo 140000.0 Raipur

2 Divya 130000.0 Durg

7 Khali 109000.0 Bilaspur

0 Rahul 100000.0 Bhopal

4 Ankit 10000.0 NaN

6 Rohit NaN Manuguru

--------------------------------------------------

Employee Name Salary City

3 Mintoo 140000.0 Raipur

6 Rohit NaN Manuguru

8 Neeharika 400000.0 Mahasamund

5 Ashwin 170000.0 Lara

1 Saurabh 200000.0 Hyderabad

2 Divya 130000.0 Durg

7 Khali 109000.0 Bilaspur

0 Rahul 100000.0 Bhopal

4 Ankit 10000.0 NaN

--------------------------------------------------

Employee Name Salary City

4 Ankit 10000.0 NaN

3 Mintoo 140000.0 Raipur

6 Rohit NaN Manuguru

8 Neeharika 400000.0 Mahasamund

5 Ashwin 170000.0 Lara

1 Saurabh 200000.0 Hyderabad

2 Divya 130000.0 Durg

7 Khali 109000.0 Bilaspur

0 Rahul 100000.0 Bhopal
```

注意：前面的代码在（程序名：`Chap8_Example8.17.py`）中有所涵盖。

## 按多列排序数据框

现在，假设`Employee Name`列中有相同的值，我们希望按`Salary`的降序排序。在这种情况下，我们需要提供一个列列表作为`by`参数。员工记录将首先按`Employee Name`的字母顺序降序排序。如果多个员工具有相同的`Employee Name`，则将按这些员工的`Salary`降序进行排序。CSV 文件是`sorting_example2.csv`，如以下代码`Chap8_Example8.18.py`所示：

```python
import pandas as mypd

mydf = mypd.read_csv('sorting_example2.csv')

print(mydf)

print('-'*50)

mydf.sort_values(by = ['Employee Name','Salary'], inplace=True , ascending=False) # by default ascending order so sorting in descending order

print(mydf)
```

输出：

```
Employee Name Salary City

0 Rahul 100000.0 Bhopal

1 Saurabh 200000.0 Hyderabad

2 Divya 130000.0 Durg

3 Saurabh 140000.0 Raipur

4 Ankit 10000.0 NaN

5 Saurabh 170000.0 Lara

6 Rohit NaN Manuguru

7 Saurabh 400000.0 Mahasamund

--------------------------------------------------

Employee Name Salary City

7 Saurabh 400000.0 Mahasamund

1 Saurabh 200000.0 Hyderabad

5 Saurabh 170000.0 Lara

3 Saurabh 140000.0 Raipur

2 Divya 130000.0 Durg

0 Rahul 100000.0 Bhopal

4 Ankit 10000.0 NaN

6 Rohit NaN Manuguru
```

注意：前面的代码在（程序名：`Chap8_Example8.18.py`）中有所涵盖。

现在，假设有这样的要求：员工记录将首先按`Employee Name`的字母顺序升序排序。如果多个员工具有相同的`Employee Name`，则将按这些员工的`Salary`降序进行排序。为此，在代码`Chap8_Example8.19.py`中，将列表值首先传递为`True`，然后传递为`False`给`ascending`参数，如下所示：

```python
import pandas as mypd

mydf = mypd.read_csv('sorting_example2.csv')

print(mydf)

print('-'*50)

mydf.sort_values(by = ['Employee Name','Salary'], inplace=True , ascending=[True,False])

print(mydf)
```

输出：

```
Employee Name Salary City

0 Rahul 100000.0 Bhopal

1 Saurabh 200000.0 Hyderabad

2 Divya 130000.0 Durg

3 Saurabh 140000.0 Raipur

4 Ankit 10000.0 NaN

5 Saurabh 170000.0 Lara

6 Rohit NaN Manuguru

7 Saurabh 400000.0 Mahasamund

--------------------------------------------------

Employee Name Salary City

4 Ankit 10000.0 NaN

2 Divya 130000.0 Durg

0 Rahul 100000.0 Bhopal

6 Rohit NaN Manuguru

7 Saurabh 400000.0 Mahasamund

1 Saurabh 200000.0 Hyderabad

5 Saurabh 170000.0 Lara

3 Saurabh 140000.0 Raipur
```

注意：前面的代码在（程序名：`Chap8_Example8.19.py`）中有所涵盖。

## 基于索引排序数据框

为了基于索引对数据框进行排序，我们将使用`sort_index()`方法，如以下语法和代码`Chap8_Example8.20.py`所示：

```python
sort_index(*, axis: 'Axis' = 0, level: 'IndexLabel | None' = None, ascending: 'bool | Sequence[bool]' = True, inplace: 'bool' = False, kind: 'SortKind' = 'quicksort', na_position: 'NaPosition' = 'last', sort_remaining: 'bool' = True, ignore_index: 'bool' = False, key: 'IndexKeyFunc | None' = None)
```

在这里，首先，我们将基于`Employee Name`的升序进行排序，然后基于索引的降序进行排序。CSV 文件是`sorting_example2.csv`，如下所示：

```python
import pandas as mypd

mydf = mypd.read_csv('sorting_example2.csv')

# print(help(mydf.sort_index))

print(mydf)

print('-'*50)

# sorting based on ascending order of Employee Name

mydf.sort_values(by ='Employee Name', inplace=True )

print(mydf)

print('-'*50)

# sorting based on descending order of index

mydf.sort_index(ascending=False, inplace=True )

print(mydf)
```

输出：

```
Employee Name Salary City

0 Rahul 100000.0 Bhopal

1 Saurabh 200000.0 Hyderabad

2 Divya 130000.0 Durg

3 Saurabh 140000.0 Raipur

4 Ankit 10000.0 NaN

5 Saurabh 170000.0 Lara

6 Rohit NaN Manuguru

7 Saurabh 400000.0 Mahasamund

--------------------------------------------------

Employee Name Salary City

4 Ankit 10000.0 NaN

2 Divya 130000.0 Durg

0 Rahul 100000.0 Bhopal

6 Rohit NaN Manuguru

1 Saurabh 200000.0 Hyderabad

3 Saurabh 140000.0 Raipur

5 Saurabh 170000.0 Lara

7 Saurabh 400000.0 Mahasamund

--------------------------------------------------
```





员工姓名 薪资 城市

7 Saurabh 400000.0 Mahasamund

6 Rohit NaN Manuguru

5 Saurabh 170000.0 Lara

4 Ankit 10000.0 NaN

3 Saurabh 140000.0 Raipur

2 Divya 130000.0 Durg

1 Saurabh 200000.0 Hyderabad

0 Rahul 100000.0 Bhopal

注意：前面的代码包含在（程序名：`Chap8_Example8.20.py`）中。

## 使用 `rank()` 方法对值进行排序

数值数据的排名（从 1 到 n）将使用 `rank()` 方法沿轴计算。如果存在两个值相同的情况，则将它们的平均值作为排名，如下所示的语法和代码 `Chap8_Example8.21.py` 所示：

```
rank(axis: 'Axis' = 0, method: "Literal['average', 'min', 'max', 'first', 'dense']" = 'average', numeric_only: 'bool_t' = False, na_option: "Literal['keep', 'top', 'bottom']" = 'keep', ascending: 'bool_t' = True, pct: 'bool_t' = False)
```

```python
import pandas as mypd

mydf = mypd.read_csv('rank_eg.csv').dropna()

#print(help(mydf['Salary'].rank))

print(mydf['Salary'])

print('-'*50)

print(mydf['Salary'].rank()) # 在升序中，最低薪资的排名为 1.0

print('-'*50)

print(mydf['Salary'].rank(ascending=False)) # 最高薪资的排名为 1.0
```

输出：

```
0 100000.0

1 200000.0

2 130000.0

3 13000.0

5 200000.0

7 400000.0

Name: Salary, dtype: float64

--------------------------------------------------

0 2.0

1 4.5

2 3.0

3 1.0

5 4.5

7 6.0

Name: Salary, dtype: float64

--------------------------------------------------

0 5.0

1 2.5

2 4.0

3 6.0

5 2.5

7 1.0

Name: Salary, dtype: float64
```

注意：前面的代码包含在（程序名：`Chap8_Example8.21.py`）中。

我们可以提供一个单独的列作为 `薪资排名`，然后显示排名，如以下代码 `Chap8_Example8.22.py` 所示：

```python
import pandas as mypd

mydf = mypd.read_csv('rank_eg.csv').dropna()

print(mydf)

print('-'*50)

mydf['SalaryRank'] = mydf['Salary'].rank(ascending=False)# 最高薪资的排名为 1.0

mydf.sort_values(by='SalaryRank',inplace=True)

print(mydf)
```

输出：

```
Employee Name Salary City

0 Rahul 100000.0 Bhopal

1 Saurabh 200000.0 Hyderabad

2 Divya 130000.0 Durg

3 Saurabh 13000.0 Raipur

5 Saurabh 200000.0 Lara

7 Saurabh 400000.0 Mahasamund

--------------------------------------------------

Employee Name Salary City SalaryRank

7 Saurabh 400000.0 Mahasamund 1.0

1 Saurabh 200000.0 Hyderabad 2.5

5 Saurabh 200000.0 Lara 2.5

2 Divya 130000.0 Durg 4.0

0 Rahul 100000.0 Bhopal 5.0

3 Saurabh 13000.0 Raipur 6.0
```

注意：前面的代码包含在（程序名：`Chap8_Example8.22.py`）中。

## 从数据框中筛选数据

从 pandas 数据框中筛选数据对于数据分析至关重要，因为它允许用户执行以下任务：

*   提取满足特定条件或标准的特定数据子集，从而进行更集中和有效的分析。

*   通过移除无关或错误的数据来清理数据，确保后续分析的准确性。

*   将数据分割成不同的组或类别，以便检查不同的模式和趋势。

*   通过减少噪声、处理缺失值和移除异常值来预处理数据。

*   基于特定子集创建数据的可视化表示，便于传达有意义的见解。

可以根据某些条件从数据框中筛选数据，即可以根据某些选择标准选择行的子集。可以使用布尔掩码进行此筛选，如代码 `Chap8_Example8.23.py` 所示：

```python
import pandas as mypd

mydf = mypd.read_csv('filter_eg.csv').dropna()

print(mydf) # 仅选择城市列

print('-'*50)

print(mydf['City']) # 仅选择城市列

print('-'*50)

# 如果城市是 Durg 则显示 True，否则显示 False

print(mydf['City'] == 'Durg') # 将返回用于布尔掩码的布尔序列

print('-'*50)

# 选择所有返回 True 的行

print(mydf[mydf['City'] == 'Durg'])

# 我们甚至可以使用 > , >= , < , <= 运算符

print("-"*50)

print(mydf[mydf['Salary'] >= 130000])

# 使用 & 和 | 运算符基于多个条件筛选数据

print("-"*50)

# 选择城市为 Durg 且薪资>=120000

mycond1 = mydf['City'] == "Durg"

mycond2 = mydf['Salary'] >= 120000

print(mydf[mycond1 & mycond2])

# 选择城市为 Durg 且薪资>=120000 的员工姓名

print("-"*50)

print(mydf[mycond1 | mycond2])
```

输出：

```
Employee Name Salary City

0 Rahul 100000.0 Bhopal

1 Saurabh 200000.0 Hyderabad

2 Divya 140000.0 Durg

3 Saurabh 150000.0 Raipur

4 Ankit 110000.0 Durg

5 Saurabh 200000.0 Lara

--------------------------------------------------

0 Bhopal

1 Hyderabad

2 Durg

3 Raipur

4 Durg

5 Lara

Name: City, dtype: object

--------------------------------------------------

0 False

1 False

2 True

3 False

4 True

5 False

Name: City, dtype: bool

--------------------------------------------------

Employee Name Salary City

2 Divya 140000.0 Durg

4 Ankit 110000.0 Durg

--------------------------------------------------

Employee Name Salary City

1 Saurabh 200000.0 Hyderabad

2 Divya 140000.0 Durg

3 Saurabh 150000.0 Raipur

5 Saurabh 200000.0 Lara

--------------------------------------------------

Employee Name Salary City

2 Divya 140000.0 Durg

--------------------------------------------------

Employee Name Salary City

1 Saurabh 200000.0 Hyderabad

2 Divya 140000.0 Durg

3 Saurabh 150000.0 Raipur

4 Ankit 110000.0 Durg

5 Saurabh 200000.0 Lara
```

注意：前面的代码包含在（程序名：`Chap8_Example8.23.py`）中。

## 数据框中的包含检查

pandas 的 `isin()` 方法检查数据框或序列中的每个元素是否包含在值列表中。它返回一个布尔值序列，指示每个元素是否存在于列表中。参考以下代码 `Chap8_Example8.24.py`：

```python
import pandas as mypd

mydf = mypd.read_csv('filter_eg.csv').dropna()

print(mydf[mydf['City'].isin(['Hyderabad','Durg','Lara'])])
```

输出：

```
Employee Name Salary City

1 Saurabh 200000.0 Hyderabad

2 Divya 140000.0 Durg

4 Ankit 110000.0 Durg

5 Saurabh 200000.0 Lara
```

注意：前面的代码包含在（程序名：`Chap8_Example8.24.py`）中。

现在，让我们看一个场景，根据另一个 CSV 文件中提到的空气质量指数（AQI）限制，从一个 CSV 文件中选择居住在各自城市的员工姓名。我们将选择居住在 AQI > 105 城市的员工姓名，如以下代码 `Chap8_Example8.25.py` 所示：

```python
import pandas as mypd

mydf = mypd.read_csv('filter_eg.csv').dropna()

print(mydf)# 显示第一个数据框

print('-'*50)

mydf2 = mypd.read_csv('AQI_eg.csv')

print(mydf2)# 显示第二个数据框

print('-'*50)

# 选择 AQI > 105 的城市名称

myaqi = mydf2['AQI']>105

print(mydf2[myaqi])

print('-'*50)

print(mydf2[myaqi]['City'])

myaqicity = mydf2[myaqi]['City']

print('-'*50)

# 选择居住在 AQI > 105 城市的员工姓名

myemp = mydf['City'].isin(myaqicity)

print(mydf[myemp]['Employee Name']) # 仅获取员工姓名
```

输出：

```
Employee Name Salary City

0 Rahul 100000.0 Bhopal

1 Saurabh 200000.0 Hyderabad

2 Divya 140000.0 Durg

3 Saurabh 150000.0 Raipur

4 Ankit 110000.0 Durg

5 Saurabh 200000.0 Lara

--------------------------------------------------

City AQI

0 Bhopal 100

1 Hyderabad 150

2 Durg 90

3 Raipur 120

4 Lara 110

--------------------------------------------------

City AQI

1 Hyderabad 150

3 Raipur 120

4 Lara 110

--------------------------------------------------

1 Hyderabad

3 Raipur

4 Lara

Name: City, dtype: object

--------------------------------------------------

1 Saurabh

3 Saurabh

5 Saurabh

Name: Employee Name, dtype: object
```




注意：前面的代码包含在（程序名称：`Chap8_Example8.25.py`）中。

## `between()` 方法

`between()` 方法将检查值是否在某个范围内，参考以下语法以及后续代码 `Chap8_Example8.26.py` 以获得更清晰的理解：

```python
between(left, right, inclusive: "Literal['both', 'neither', 'left', 'right']" = 'both')
```

```python
import pandas as mypd

mydf = mypd.read_csv('filter_eg.csv').dropna()

# print(help(mydf['City'].between))

# select range of values between 100000 and 160000 without using between method

mycond1 = mydf['Salary'] >= 100000

mycond2 = mydf['Salary'] <= 160000

print(mydf[mycond1 & mycond2])

print('-'*50)

# select range of values between 100000 and 150000 using between method

print(mydf[mydf['Salary'].between(100000,150000)]) # by default inclusive = both

print('-'*50)

# select range of values between >=100000 and <150000 (150000 is exclusive) using between method

print(mydf[mydf['Salary'].between(100000,150000, inclusive='left')])

print('-'*50)

# select range of values between >100000 and <=150000 (100000 is exclusive) using between method

print(mydf[mydf['Salary'].between(100000,150000, inclusive='right')])

print('-'*50)

# select range of values between >100000 and <=150000 (both 100000 and 150000 are exclusive) using between method

print(mydf[mydf['Salary'].between(100000,150000, inclusive='neither')])
```

输出：

```
Employee Name Salary City

0 Rahul 100000.0 Bhopal

2 Divya 140000.0 Durg

3 Saurabh 150000.0 Raipur

4 Ankit 110000.0 Durg

--------------------------------------------------

Employee Name Salary City

0 Rahul 100000.0 Bhopal

2 Divya 140000.0 Durg

3 Saurabh 150000.0 Raipur

4 Ankit 110000.0 Durg

--------------------------------------------------

Employee Name Salary City

0 Rahul 100000.0 Bhopal

2 Divya 140000.0 Durg

4 Ankit 110000.0 Durg

--------------------------------------------------

Employee Name Salary City

2 Divya 140000.0 Durg

3 Saurabh 150000.0 Raipur

4 Ankit 110000.0 Durg

--------------------------------------------------

Employee Name Salary City

2 Divya 140000.0 Durg

4 Ankit 110000.0 Durg
```

注意：前面的代码包含在（程序名称：`Chap8_Example8.26.py`）中。

## `isnull` 和 `notnull` 方法的用法

`isnull` 和 `notnull` 方法是互补的，用于检查缺失值和非缺失值。`pandas` 中的 `isnull()` 方法返回一个布尔掩码，指示序列或数据框对象中哪些元素缺失或为空。它对每个缺失元素返回 `True`，否则返回 `False`。

`notnull()` 方法与 `isnull()` 相反：它对每个非缺失元素返回 `True`，否则返回 `False`。参考以下代码 `Chap8_Example8.27.py`：

```python
import pandas as mypd

mydf = mypd.read_csv('isnull_notnull_eg.csv')

print(mydf)

print('-'*50)

# Applying on series object ---------------------------------------

print(mydf['Employee Name'].isnull()) # will return Boolean series

print('-'*50)

print(mydf[mydf['Employee Name'].isnull()]) # selecting rows with True

print('-'*50)

print(mydf['Employee Name'].notnull()) # will return Boolean series

print('-'*50)

print(mydf[mydf['Employee Name'].notnull()]) # selecting rows with True

# Applying on dataframe object ---------------------------------------

print(mydf.isnull())

print('-'*50)

print(mydf.notnull())
```

输出：

```
Employee Name Salary City

0 Rahul 100000.0 Bhopal

1 Vikas 200000.0 Lara

2 Rohit NaN Durg

3 Saurabh 400000.0 NaN

4 NaN 310000.0 Indore

--------------------------------------------------

0 False

1 False

2 False

3 False

4 True

Name: Employee Name, dtype: bool

--------------------------------------------------

Employee Name Salary City

4 NaN 310000.0 Indore

--------------------------------------------------

0 True

1 True

2 True

3 True

4 False

Name: Employee Name, dtype: bool

--------------------------------------------------

Employee Name Salary City

0 Rahul 100000.0 Bhopal

1 Vikas 200000.0 Lara

2 Rohit NaN Durg

3 Saurabh 400000.0 NaN

Employee Name Salary City

0 False False False

1 False False False

2 False True False

3 False False True

4 True False False

--------------------------------------------------

Employee Name Salary City

0 True True True

1 True True True

2 True False True

3 True True False

4 False True True
```

注意：前面的代码包含在（程序名称：`Chap8_Example8.27.py`）中。

## `duplicated` 方法的用法

可以使用 `duplicated()` 方法检查序列或数据框对象中的重复行。这里返回一个布尔序列，其中 `True` 表示重复行，使用以下语法并观察代码 `Chap8_Example8.28.py`：

```python
duplicated(keep: 'DropKeep' = 'first')
```

```python
import pandas as mypd

mydf = mypd.read_csv('duplicated_eg.csv')

#print(help(mydf['Employee Name'].duplicated))

print(mydf)

print('-'*50)

# here duplicates will be True except for the first occurrence

print(mydf['Employee Name'].duplicated()) # default value of keep = First

print('-'*50)

# here duplicates will be True except for the last occurrence

print(mydf['Employee Name'].duplicated(keep='last'))

print('-'*50)

# here all duplicates will be True

print(mydf['Employee Name'].duplicated(keep=False))

print('-'*50)

# select all rows without Employee Name duplicates

# and consider the Employee Name with only first occurrence if employees are having same name

mycond1 = ~mydf['Employee Name'].duplicated()

print(mydf[mycond1])

print('-'*50)

# select all rows with Employee Name having unique values .i.e. where names are not repeated

mycond2 = ~mydf['Employee Name'].duplicated(keep = False)

print(mydf[mycond2])
```

输出：

```
Employee Name Salary City

0 Vikas 200000.0 Lara

1 Saurabh 400000.0 NaN

2 Vikas 210000.0 NaN

3 Mintoo 110000.0 Jhansi

4 Vikas NaN Anand

--------------------------------------------------

0 False

1 False

2 True

3 False

4 True

Name: Employee Name, dtype: bool

--------------------------------------------------

0 True

1 False

2 True

3 False

4 False

Name: Employee Name, dtype: bool

--------------------------------------------------

0 True

1 False

2 True

3 False

4 True

Name: Employee Name, dtype: bool

--------------------------------------------------

Employee Name Salary City

0 Vikas 200000.0 Lara

1 Saurabh 400000.0 NaN

3 Mintoo 110000.0 Jhansi

--------------------------------------------------

Employee Name Salary City

1 Saurabh 400000.0 NaN

3 Mintoo 110000.0 Jhansi
```

注意：前面的代码包含在（程序名称：`Chap8_Example8.28.py`）中。

## `drop_duplicates` 方法在数据框中的用法

`drop_duplicates()` 是 `pandas` 库中的一个方法，用于从数据框对象中删除重复行。默认情况下，此方法仅在所有列值都重复时才删除重复行。以下语法描述了该方法，并观察代码 `Chap8_Example8.29.py`：

```python
drop_duplicates(subset: 'Hashable | Sequence[Hashable] | None' = None, *, keep: 'DropKeep' = 'first', inplace: 'bool' = False, ignore_index: 'bool' = False)
```

```python
import pandas as mypd

mydf = mypd.read_csv('duplicated_eg.csv')

# print(help(mydf.drop_duplicates))

mydf.drop_duplicates(inplace=True) # not talking about a particular but all the columns

print(mydf)

print('-'*50)

# to delete records if Employee Name column is duplicated.

# Except first occurrence of Employee Name, every row will be deleted for duplicate Employee Name

mydf.drop_duplicates(subset=['Employee Name'], inplace=True)

print(mydf)
```

输出：

```
Employee Name Salary City

0 Vikas 200000.0 Lara

1 Saurabh 400000.0 NaN

2 Vikas 210000.0 NaN

3 Mintoo 110000.0 Jhansi

4 Vikas NaN Anand

--------------------------------------------------

Employee Name Salary City

0 Vikas 200000.0 Lara

1 Saurabh 400000.0 NaN

3 Mintoo 110000.0 Jhansi
```

注意：前面的代码包含在（程序名称：`Chap8_Example8.29.py`）中。




要删除所有包含重复员工姓名的行（包括首次出现的行），请使用以下方法：

`mydf.drop_duplicates(subset=['Employee Name'], keep=False, inplace=True)`

unique 和 nunique 方法的用法

为了识别并返回一个唯一值的数组，我们可以使用 `unique()` 和 `nunique()` 方法，参考以下内容：

*   `myseries.unique()`：此方法将返回序列对象的唯一值。

*   `myseries.nunique()`：忽略 NaN，此方法将返回唯一值。

*   `myseries.nunique(dropna=False)`：不忽略 NaN，此方法将返回唯一值。

观察以下代码 `Chap8_Example8.30.py` 以查看唯一和非唯一方法：

```
import pandas as mypd

mydf = mypd.read_csv('unique_eg.csv')

# Displaying list of unique values

print(mydf['Employee Name'].unique())

# Displaying no. of unique values excluding NaN

print(mydf['Employee Name'].nunique())

# Displaying no. of unique values including NaN

print(mydf['Employee Name'].nunique(dropna=False))
```

输出：

```
['Vikas' 'Saurabh' 'Mintoo' nan]

3

4
```

注意：前面的代码在（程序名：`Chap8_Example8.30.py`）中有介绍。

结论

在本章中，我们学习了 Python 中 pandas 数据框复杂世界的全面旅程，为读者提供了多样化的技能集，以有效分析和操作数据。我们无缝过渡到 pandas 数据框领域，为读者提供了关于数据框构建以及所涉及的独有方法和属性的宝贵见解。我们全面处理了缺失数据，并为读者提供了在数据框上进行算术运算和动态添加新列所需的技能。`fillna` 方法被介绍为处理缺失值的重要工具。我们深入探讨了数据框中的排序、排名和筛选，并广泛涵盖了各种数据验证技术，包括检查数据包含性、识别缺失值和处理重复项。有了这个坚实的基础，读者现在可以自信地处理数据分析和不同的操作任务，掌握 Python 中 pandas 数据框的强大功能。

在下一章中，我们将探索 pandas 中的高级数据操作技术。涵盖的主题包括将自定义列设置为索引、使用 `loc[]` 和索引位置选择行，以及重命名索引和列名。我们还将深入探讨使用 `query` 方法筛选数据、处理列名中的空格，以及使用 `in` 和 `not in` 等运算符。本章将涵盖数据聚合、文本数据处理、修改数据以及高级函数，如 `apply()`、`nlargest()`、`nsmallest()` 和 `where()` 方法，以进行强大的数据分析。

要点回顾

*   Pandas 库提供两种主要数据结构：Series（一维）和 DataFrame（二维）。

*   使用方括号访问数据框中的列：`mydf['column_name']`。

*   如果列名没有空格或特殊字符，可以使用点表示法访问列：`mydf.column_name`。

*   使用 `rename()` 方法或直接将其赋值给 `mydf.columns` 来重命名列。

*   使用布尔索引根据条件筛选行。

*   使用 `dropna()` 和 `fillna()` 等方法处理缺失数据。

*   使用 `sort_values()` 对数据进行排序，并使用 `reset_index()` 重置索引。

*   使用 `rank()` 方法对数据进行排名。

*   使用 `duplicated()` 和 `drop_duplicates()` 方法处理重复项。

*   使用 `isnull()` 检查空值，使用 `notnull()` 检查非空值。

*   使用 `unique()` 和 `nunique()` 函数查找唯一值及其计数。

*   Pandas 数据框是一个包含行和列的数据表。

*   Pandas 数据框可以从多种不同类型的数据创建，例如列表、字典、numpy 数组和 CSV 文件。

*   Pandas 数据框有许多用于访问和操作数据的函数，例如切片、筛选和索引。

*   Pandas 数据框可以执行基本的算术运算，例如加法、减法、乘法和除法。

*   Pandas 数据框可以使用多种方法进行操作，例如排序、排名和聚合。

问题

1.  pandas 数据框构造函数的目的是什么？

2.  有哪些方法和属性专门适用于数据框？

3.  如何删除数据框中具有缺失值或空值的行？

4.  数据框可以使用哪些算术运算符？

5.  如何向数据框添加新列？

6.  数据框中的 `fillna` 方法用于什么？

7.  如何对数据框的值进行排序？

8.  如何根据多个列对数据框进行排序？

9.  根据索引对数据框进行排序的方法是什么？

10. 如何使用 `rank` 方法对数据框中的一系列值进行排名？

11. 如何从数据框中筛选数据？

12. `isnull` 和 `notnull` 方法用于什么？

13. 如何使用 `duplicated` 方法，`drop_duplicates` 的作用是什么？

14. 如何使用 `unique` 和 `nunique` 方法查找唯一值？

15. 解释 pandas 数据框中的包含性检查？

# 第 9 章 高级数据框筛选技术

简介

在上一章中，我们学习了 pandas 数据框，它是一个处理缺失数据的支持系统，使其在多样化和复杂的数据分析任务中特别有价值。现在，我们将探索有效导航和操作 pandas 数据框的必要技能，这将使我们能够从复杂数据集中提取有价值的见解。

让我们继续学习 pandas 数据框。

结构

在本章中，我们将讨论以下主题：

*   将自定义列设置为索引的方法

*   使用 `loc[]` 索引器按索引标签选择行

*   使用索引位置访问数据框的行

*   重命名数据框中的索引和列名

*   从数据框中删除行和列

*   使用 `query` 方法筛选数据框

*   使用 `query` 方法的 `in` 和 `not in` 运算符

*   使用 `query` 处理列名中的空格

*   在 pandas 数据框中使用 `apply()` 方法

*   在 pandas 数据框中使用 `nlargest()` 和 `nsmallest()`

*   使用 `where()` 方法筛选数据框

*   在 pandas 中处理文本数据

*   使用字符串方法筛选数据框行

*   修改 pandas 数据框中的数据

*   pandas 数据框中的数据聚合示例

目标

在本章结束时，读者将学习重命名索引标签和列名的各种方法，以及从数据框中高效删除行和列的方法。本章将介绍强大的 `query` 方法用于数据筛选，并探索其他高级技术，例如使用 `apply` 操作数据框数据，以及使用 `nlargest` 和 `nsmallest` 查找最大值和最小值。将讨论 pandas 中的文本数据处理，演示如何使用字符串方法筛选数据框行。数据框中数据修改的实际示例将为读者提供真实世界数据操作的实践经验。各种实际示例将在必要时附带输出和注释进行解释。最后，我们可以说，读者将为在 Python 中使用 pandas 数据框进行数据分析和操作打下坚实的基础。

将自定义列设置为索引的方法

在数据框中将自定义列设置为索引可以实现更高效的数据操作和检索。这种方法通过利用特定列的独特属性来增强处理和分析数据的能力。

请参考以下方法以更好地理解：




## 自定义索引

我们之前看到，默认的数值索引在输出中是按升序生成的。但是，可以通过将特定列设置为索引来对其进行自定义。我们可以使用以下两种方法：

*   方法一：在 `read_csv` 参数中使用 `index_col` 参数。
*   方法二：使用 `set_index` 方法，数据框的索引将使用现有列来设置。

语法如下所示。为了便于理解，两种方法都在以下代码 `Chap9_Example9.1.py` 中提及：

```python
set_index(keys, *, drop: 'bool' = True, append: 'bool' = False, inplace: 'bool' = False, verify_integrity: 'bool' = False

import pandas as mypd

mydf = mypd.read_csv('unique_eg.csv')

print(mydf)

print('-'*50)

# Approach-1

mydf1 = mypd.read_csv('unique_eg.csv', index_col = "Employee Name")

print(mydf1)

print('-'*50)

# Approach-2

# print(help(mydf1.set_index))

mydf.set_index(keys='Employee Name', inplace=True)

print(mydf)
```

输出：

```
Employee Name Salary City

0 Vikas 200000.0 Lara

1 Saurabh 400000.0 NaN

2 Vikas 210000.0 NaN

3 Mintoo 110000.0 Jhansi

4 Vikas NaN Anand

5 NaN 130000.0 Aligarh

--------------------------------------------------

Employee Name Salary City

Vikas 200000.0 Lara

Saurabh 400000.0 NaN

Vikas 210000.0 NaN

Mintoo 110000.0 Jhansi

Vikas NaN Anand

NaN 130000.0 Aligarh

--------------------------------------------------

Employee Name Salary City

Vikas 200000.0 Lara

Saurabh 400000.0 NaN

Vikas 210000.0 NaN

Mintoo 110000.0 Jhansi

Vikas NaN Anand

NaN 130000.0 Aligarh
```

注意：前面的代码包含在（程序名：`Chap9_Example9.1.py`）中。

我们可以使用 `reset_index()` 方法将索引从列索引重置为默认的数值索引，参考以下语法：

```python
reset_index(level: 'IndexLabel | None' = None, *, drop: 'bool' = False, inplace: 'bool' = False, col_level: 'Hashable' = 0, col_fill: 'Hashable' = '', allow_duplicates: 'bool | lib.NoDefault' = <no_default>, names: 'Hashable | Sequence[Hashable] | None' = None)
```

需要注意的一个重要点是，如果 `drop=False`，旧索引不会从数据框中删除；如果设置为 `True`，旧索引将从数据框中删除，这意味着数据将会丢失，如以下代码 `Chap9_Example9.2.py` 所示：

```python
import pandas as mypd

mydf = mypd.read_csv('unique_eg.csv', index_col = "Employee Name")

#print(help(mydf.reset_index)) # Employee Name acts as index column

print(mydf)

print('-'*50)

# Employee Name column will be deleted

mydf.reset_index(drop=True, inplace=True)

print(mydf)
```

输出：

```
Employee Name Salary City

Vikas 200000.0 Lara

Saurabh 400000.0 NaN

Vikas 210000.0 NaN

Mintoo 110000.0 Jhansi

Vikas NaN Anand

NaN 130000.0 Aligarh

--------------------------------------------------

Salary City

0 200000.0 Lara

1 400000.0 NaN

2 210000.0 NaN

3 110000.0 Jhansi

4 NaN Anand

5 130000.0 Aligarh
```

注意：前面的代码包含在（程序名：`Chap9_Example9.2.py`）中。

## 使用 `loc[]` 索引器按索引标签选择行

Pandas `loc[]` 索引器允许用户按索引标签而不是数据框中的位置来选择行和列。我们可以向 `loc[]` 索引器传递单个标签、标签列表或标签切片来选择行，如以下语法所示：

```python
mydf.loc[index_label]
```

如果选中的行与索引标签匹配，则将返回一个 Series 对象。如果多行与指定的索引相关联，则返回 DataFrame 对象。

如果指定的索引不可用，则返回 `KeyError`，如以下代码 `Chap9_Example9.3.py` 所示：

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('loc_eg.csv', index_col='myname')

mypd_dataframe.sort_index(inplace=True)

print(mypd_dataframe)

print('-'*50)

# row selection with the matched index label --> single row associated so series object

print(mypd_dataframe.loc['Divya'])

print('-'*50)

# now multiple rows associated with the index specified ---> we are getting dataframe object

print(mypd_dataframe.loc['Saurabh'])

print('-'*50)

# unmatched index ---> KeyError

print(mypd_dataframe.loc['Johnny'])
```

输出：

```
myname myage mycountry

Divya 34 India

Mintoo 37 Australia

Nilesh 43 UK

Priyanka 30 USA

Saurabh 35 Finland

Saurabh 40 Italy

--------------------------------------------------

myage 34

mycountry India

Name: Divya, dtype: object

--------------------------------------------------

myname myage mycountry

Saurabh 35 Finland

Saurabh 40 Italy

KeyError: 'Johnny'
```

注意：前面的代码包含在（程序名：`Chap9_Example9.3.py`）中。

要使用切片运算符，请参考以下语法：

```python
mydf.loc[begin_index:end_index:step]
```

与普通切片相比，这里的 `begin_index` 和 `end_index` 标签都是包含的，如以下代码 `Chap9_Example9.4.py` 所示：

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('loc_eg.csv', index_col='myname')

mypd_dataframe.sort_index(inplace=True)

print(mypd_dataframe)

print('-'*50)

print(mypd_dataframe.loc['Mintoo':'Priyanka'])

print('-'*50)

print(mypd_dataframe.loc['Mintoo':'Priyanka':2])

print('-'*50)

# The begin index label is optional and default value is first index label

print('-'*50)

print(mypd_dataframe.loc[:'Priyanka'])

# The end index label is optional and default value is also end index label

print('-'*50)

print(mypd_dataframe.loc['Nilesh':])

# selection all rows

print('-'*50)

print(mypd_dataframe.loc[:])
```

输出：

```
myname myage mycountry

Divya 34 India

Mintoo 37 Australia

Nilesh 43 UK

Priyanka 30 USA

Saurabh 35 Finland

Saurabh 40 Italy

--------------------------------------------------

myname myage mycountry

Mintoo 37 Australia

Nilesh 43 UK

Priyanka 30 USA

--------------------------------------------------

myname myage mycountry

Mintoo 37 Australia

Priyanka 30 USA

--------------------------------------------------

--------------------------------------------------

myname myage mycountry

Divya 34 India

Mintoo 37 Australia

Nilesh 43 UK

Priyanka 30 USA

--------------------------------------------------

myname myage mycountry

Nilesh 43 UK

Priyanka 30 USA

Saurabh 35 Finland

Saurabh 40 Italy

--------------------------------------------------

myname myage mycountry

Divya 34 India

Mintoo 37 Australia

Nilesh 43 UK

Priyanka 30 USA

Saurabh 35 Finland

Saurabh 40 Italy
```

注意：前面的代码包含在（程序名：`Chap9_Example9.4.py`）中。

假设有多个索引标签，如下所示：

```python
mydf.loc[[index1, index2, index3, …]]
```

这里，参数是一个索引标签列表。所有与索引匹配的行都将被返回。如果至少有一个索引标签不可用，您可能会遇到 `KeyError`。请参考以下代码 `Chap9_Example9.5.py` 以更好地理解：

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('loc_eg.csv', index_col='myname')

mypd_dataframe.sort_index(inplace=True)

print(mypd_dataframe)

print('-'*50)

print(mypd_dataframe.loc[['Mintoo','Nilesh','Priyanka']])

print('-'*50)

# KeyError since Nivesh is unavailable

print(mypd_dataframe.loc[['Mintoo','Nilesh','Priyanka','Nivesh']])
```

输出：

```
myname myage mycountry

Divya 34 India

Mintoo 37 Australia

Nilesh 43 UK

Priyanka 30 USA

Saurabh 35 Finland

Saurabh 40 Italy

--------------------------------------------------

myname myage mycountry

Mintoo 37 Australia

Nilesh 43 UK

Priyanka 30 USA

KeyError: "['Nivesh'] not in index"
```

注意：前面的代码包含在（程序名：`Chap9_Example9.5.py`）中。

## 使用索引位置访问数据框的行

为了在 Python 中使用索引位置访问数据框的行，我们将使用 `iloc` 索引器。`iloc` 索引器允许用户按整数位置访问行和列。第一行的索引位置将从零开始，语法如下：

```python
mydf.iloc[index_position]
```



通过匹配的索引位置选中的行将以序列对象的形式返回。如果指定的索引位置不存在，则会引发 `IndexError`。

现在，请观察以下语法：

`mydf.iloc[begin_index_position:end_index_position:step]`

这里，`end_index_position` 不会被考虑在内。

对于多个索引位置，我们将使用如下代码行：`mydf.iloc[[index_pos1, index_pos2, index_pos3,…]]`。

这里，所有匹配索引位置的行都会被返回。如果至少有一个索引位置不可用，将抛出 `IndexError`，请参考以下代码 `Chap9_Example9.6.py` 以更好地理解：

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('loc_eg.csv', index_col='myname')

mypd_dataframe.sort_index(inplace=True)

print(mypd_dataframe)

print('-'*50)

# Syntax-1:

print(mypd_dataframe.iloc[1]) # returns 2nd row in the form of series object

# You please uncomment it and then try the below code

#print(mypd_dataframe.iloc[10]) # returns IndexError: single positional indexer is out-of-bounds

print('-'*50)

# Syntax-2:

print(mypd_dataframe.iloc[1:4]) # returns rows from 1st index position to 3rd index position

print('-'*50)

# Syntax-3:

print(mypd_dataframe.iloc[[1,2,4]]) # returns rows present at indexes 1,2,4

print(mypd_dataframe.iloc[[1,2,9]]) # returns IndexError
```

输出：

```
myname myage mycountry
Divya 34 India
Mintoo 37 Australia
Nilesh 43 UK
Priyanka 30 USA
Saurabh 35 Finland
Saurabh 40 Italy
--------------------------------------------------
myage 37
mycountry Australia
Name: Mintoo, dtype: object
--------------------------------------------------
myname myage mycountry
Mintoo 37 Australia
Nilesh 43 UK
Priyanka 30 USA
--------------------------------------------------
myname myage mycountry
Mintoo 37 Australia
Nilesh 43 UK
Saurabh 35 Finland
```

注意：前面的代码包含在（程序名称：`Chap9_Example9.6.py`）中。

现在，假设我们不想获取匹配行中的所有列值，而是想获取特定列的值，那么我们需要一个额外的参数，请参考以下语法以更好地理解：

`mydf.loc[index_label, column_name]`

`mydf.iloc[index_position, column_name]`

我们看到第一个参数用于选择行，第二个参数将用于获取指定列的值，如以下代码 `Chap9_Example9.7.py` 所示：

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('cell_loc_eg.csv', index_col='myname')

mypd_dataframe.sort_index(inplace=True)

print(mypd_dataframe)

print('-'*50)

print(mypd_dataframe.loc['Saurabh','mycountry'])

print('-'*50)

print(mypd_dataframe.loc['Saurabh','mycountry'].iloc[1] )# Value of only 1 column

print('-'*50)

print(mypd_dataframe.loc[['Mintoo','Priyanka'],['mycountry','mysalary']]) # will return rows with more than 1 column

print('-'*50)

print(mypd_dataframe.iloc[1,0])

print('-'*50)

print(mypd_dataframe.iloc[[1,3],[0,2]]) # accessing 1st and 3rd row and 0th, 2nd column data

print('-'*50)

print(mypd_dataframe.iloc[2:,:2]) # from 2nd index to last, from 0th index to 1st index column
```

输出：

```
myname myage mycountry mysalary
Divya 34 India 10000
Mintoo 37 Australia 20000
Nilesh 43 UK 40000
Priyanka 30 USA 50000
Saurabh 35 Finland 30000
Saurabh 40 Italy 60000
--------------------------------------------------
myname
Saurabh Finland
Saurabh Italy
Name: mycountry, dtype: object
--------------------------------------------------
Italy
--------------------------------------------------
myname mycountry mysalary
Mintoo Australia 20000
Priyanka USA 50000
--------------------------------------------------
37
--------------------------------------------------
myname myage mysalary
Mintoo 37 20000
Priyanka 30 50000
--------------------------------------------------
myname myage mycountry
Nilesh 43 UK
Priyanka 30 USA
Saurabh 35 Finland
Saurabh 40 Italy
```

注意：前面的代码包含在（程序名称：`Chap9_Example9.7.py`）中。

假设需要为指定单元格设置新值，那么我们将使用以下语法：

`mydf.loc[index_label, column_name] = new_value`

`mydf.iloc[index_position, column_name] = new_value`

当需要多个值时，我们将以列表的形式提供，这将在以下代码 `Chap9_Example9.8.py` 中演示：

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('cell_loc_eg.csv', index_col='myname')

mypd_dataframe.sort_index(inplace=True)

print(mypd_dataframe)

print('-'*50)

# changing the value of Nilesh myage to 45 from 43

mypd_dataframe.loc['Nilesh','myage'] = 45

# changing Mintoo and Priyanka salary to 600000 and 30000

mypd_dataframe.loc[['Mintoo','Priyanka'],'mysalary'] = [600000, 30000]

print(mypd_dataframe)

print('-'*50)

# changing [Divya , Priyanka] age to [42,29] and country to [Russia , France]

mypd_dataframe.loc[['Divya','Priyanka'],['myage','mycountry']] = [[42,'Russia'],[29,'France']]

print(mypd_dataframe)

# replace every occurrence of 30000 to 77777 in myname column

print('-'*50)

mycond = mypd_dataframe['mysalary'] == 30000

# new dataframe is not created and view of the existing dataframe is returned , thus improving memory utlization

mypd_dataframe.loc[mycond,'mysalary'] = 77777

print(mypd_dataframe)

print('-'*50)

# replacing name having Saurabh row with mycountry as Italy from its salary as 60000 to 99999

mypd_dataframe.loc[(mypd_dataframe.index == 'Saurabh') & (mypd_dataframe['mycountry'] == 'Italy'), 'mysalary'] = 99999

print(mypd_dataframe)
```

输出：

```
myname myage mycountry mysalary
Divya 34 India 10000
Mintoo 37 Australia 20000
Nilesh 43 UK 40000
Priyanka 30 USA 50000
Saurabh 35 Finland 30000
Saurabh 40 Italy 60000
--------------------------------------------------
myname myage mycountry mysalary
Divya 34 India 10000
Mintoo 37 Australia 600000
Nilesh 45 UK 40000
Priyanka 30 USA 30000
Saurabh 35 Finland 30000
Saurabh 40 Italy 60000
--------------------------------------------------
myname myage mycountry mysalary
Divya 42 Russia 10000
Mintoo 37 Australia 600000
Nilesh 45 UK 40000
Priyanka 29 France 30000
Saurabh 35 Finland 30000
Saurabh 40 Italy 60000
--------------------------------------------------
myname myage mycountry mysalary
Divya 42 Russia 10000
Mintoo 37 Australia 600000
Nilesh 45 UK 40000
Priyanka 29 France 77777
Saurabh 35 Finland 77777
Saurabh 40 Italy 60000
--------------------------------------------------
myname myage mycountry mysalary
Divya 42 Russia 10000
Mintoo 37 Australia 600000
Nilesh 45 UK 40000
Priyanka 29 France 77777
Saurabh 35 Finland 77777
Saurabh 40 Italy 99999
```

注意：前面的代码包含在（程序名称：`Chap9_Example9.8.py`）中。

## 重命名数据框中的索引和列名

索引标签与行相关，即 `axis-0`，而列标签与列相关，即 `axis-1`。可以使用 `rename()` 方法重命名索引标签和列名。用户可以通过提供旧名称到新名称的映射来更改一个或多个索引标签或列名，请参考以下语法以更好地理解：

```python
rename(mapper: 'Renamer | None' = None, *, index: 'Renamer | None' = None, columns: 'Renamer | None' = None, axis: 'Axis | None' = None, copy: 'bool | None' = None, inplace: 'bool' = False, level: 'Level | None' = None, errors: 'IgnoreRaise' = 'ignore')
```

## 重命名索引标签

重命名数据框中的索引标签是提高数据清晰度并确保数据集更具可读性和意义的关键步骤。通过为索引标签分配描述性和直观的名称，我们可以简化数据分析并使数据更易于访问。

*   使用 `mapper` 和 `axis` 参数：`mapper` 是一个字典，其中现有的索引标签是键，新值是值，如以下代码 `Chap9_Example9.9.py` 所示：




## 重命名索引标签

### 使用 `mapper` 和 `axis` 参数

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('rename_eg.csv', index_col='myname')

mypd_dataframe.sort_index(inplace=True)

#print(help(mypd_dataframe.rename))

print(mypd_dataframe)

print('-'*50)

# Usage of mapper and axis parameters ----------

mypd_dataframe.rename(mapper={'Saurabh':'Yathartha', 'Nilesh':'Ramesh'}, inplace=True)

# axis=0 is default value. This will generate the same output for axis='rows' or axis='index ---> plz try on your own

print(mypd_dataframe)
```

输出：

```
myname myage mycountry mysalary

Divya 34 India 10000

Mintoo 37 Australia 20000

Nilesh 43 UK 40000

Priyanka 30 USA 50000

Saurabh 35 Finland 30000

Saurabh 40 Italy 60000

--------------------------------------------------

myname myage mycountry mysalary

Divya 34 India 10000

Mintoo 37 Australia 20000

Ramesh 43 UK 40000

Priyanka 30 USA 50000

Yathartha 35 Finland 30000

Yathartha 40 Italy 60000
```

注意：以上代码包含在（程序名：`Chap9_Example9.9.py`）中。

### 使用 `index` 参数

通过直接使用 `index` 参数而无需指定 `axis` 参数，因为它始终只考虑索引标签，如以下代码 `Chap9_Example9.10.py` 所示：

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('rename_eg.csv', index_col='myname')

mypd_dataframe.sort_index(inplace=True)

print(mypd_dataframe)

print('-'*50)

# Usage of index parameter ----------

mypd_dataframe.rename(index={'Saurabh':'Yathartha', 'Nilesh':'Ramesh'}, inplace=True)

print(mypd_dataframe)
```

输出：

```
myname myage mycountry mysalary

Divya 34 India 10000

Mintoo 37 Australia 20000

Nilesh 43 UK 40000

Priyanka 30 USA 50000

Saurabh 35 Finland 30000

Saurabh 40 Italy 60000

--------------------------------------------------

myname myage mycountry mysalary

Divya 34 India 10000

Mintoo 37 Australia 20000

Ramesh 43 UK 40000

Priyanka 30 USA 50000

Yathartha 35 Finland 30000

Yathartha 40 Italy 60000
```

注意：以上代码包含在（程序名：`Chap9_Example9.10.py`）中。

## 重命名列名

列可以通过使用 `mapper` 和 `axis` 参数以及 `columns` 参数来重命名，如以下代码 `Chap9_Example9.11.py` 所示：

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('rename_eg.csv', index_col='myname')

mypd_dataframe.sort_index(inplace=True)

print(mypd_dataframe)

print('-'*50)

# Usage of mapper and axis parameters ----------

mypd_dataframe.rename(mapper={'myage':'my_age', 'mycountry':'my_country'}, axis=1, inplace=True)

# Also if we write for axis='columns', same output will be generated ---> plz try on your own

print(mypd_dataframe)

print('-'*50)

# By using columns parameter

mypd_dataframe.rename(columns={'mysalary':'my_salary'}, inplace=True)

print(mypd_dataframe)
```

输出：

```
myname myage mycountry mysalary

Divya 34 India 10000

Mintoo 37 Australia 20000

Nilesh 43 UK 40000

Priyanka 30 USA 50000

Saurabh 35 Finland 30000

Saurabh 40 Italy 60000

--------------------------------------------------

myname my_age my_country mysalary

Divya 34 India 10000

Mintoo 37 Australia 20000

Nilesh 43 UK 40000

Priyanka 30 USA 50000

Saurabh 35 Finland 30000

Saurabh 40 Italy 60000

--------------------------------------------------

myname my_age my_country my_salary

Divya 34 India 10000

Mintoo 37 Australia 20000

Nilesh 43 UK 40000

Priyanka 30 USA 50000

Saurabh 35 Finland 30000

Saurabh 40 Italy 60000
```

注意：以上代码包含在（程序名：`Chap9_Example9.11.py`）中。

需要注意的是，我们可以使用以下快捷方式重命名列：

```python
mypd_dataframe.columns = ['my_age','my_country','my_salary']
```

但这里，列表的长度必须与数据框中的列数相同。因此，如果我们想更改所有列名，此技术将非常有用。

## 从数据框中删除行和列

`pandas` 中的 `drop()` 方法用于从数据框对象中删除行和列，如下所示：

```python
drop(labels: 'IndexLabel | None' = None, *, axis: 'Axis' = 0, index: 'IndexLabel | None' = None, columns: 'IndexLabel | None' = None, level: 'Level | None' = None, inplace: 'bool' = False, errors: 'IgnoreRaise' = 'raise')
```

首先，让我们探索行删除，如以下代码 `Chap9_Example9.12.py` 所示：

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('rename_eg.csv', index_col='myname')

mypd_dataframe.sort_index(inplace=True)

# print(help(mypd_dataframe.drop))

print(mypd_dataframe)

print('-'*50)

# to delete rows where index label is 'Saurabh' ---> all will generate the same output. Uncomment it and then check

# mypd_dataframe.drop(labels='Saurabh', inplace=True)

# mypd_dataframe.drop(labels='Saurabh',axis=0, inplace=True)

# mypd_dataframe.drop(labels='Saurabh',axis='index', inplace=True)

# mypd_dataframe.drop(labels='Saurabh',axis='rows', inplace=True)

mypd_dataframe.drop(index='Saurabh', inplace=True)

print(mypd_dataframe)

print('-'*50)

# to delete rows where index label is either 'Mintoo' or 'Nilesh'

# This will also generate the same output

mypd_dataframe.drop(index=['Mintoo','Nilesh'], inplace=True)

# mypd_dataframe.drop(labels=['Mintoo','Nilesh'], inplace=True)

print(mypd_dataframe)
```

输出：

```
myname myage mycountry mysalary

Divya 34 India 10000

Mintoo 37 Australia 20000

Nilesh 43 UK 40000

Priyanka 30 USA 50000

Saurabh 35 Finland 30000

Saurabh 40 Italy 60000

--------------------------------------------------

myname myage mycountry mysalary

Divya 34 India 10000

Mintoo 37 Australia 20000

Nilesh 43 UK 40000

Priyanka 30 USA 50000

--------------------------------------------------

myname myage mycountry mysalary

Divya 34 India 10000

Priyanka 30 USA 50000
```

注意：以上代码包含在（程序名：`Chap9_Example9.12.py`）中。

如果存在默认的数字索引，我们可以删除行，如下所示：

```python
mypd_dataframe.drop(labels = 1, inplace = True)

mypd_dataframe.drop(index = 1, inplace = True)

mypd_dataframe.drop(labels = [1,3,5], inplace = True)

mypd_dataframe.drop(index = [1,3,5], inplace = True)
```

让我们观察使用 `pandas` 数据框进行列删除的代码，如以下代码 `Chap9_Example9.13.py` 所示：

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('rename_eg.csv', index_col='myname')

mypd_dataframe.sort_index(inplace=True)

# print(help(mypd_dataframe.drop))

print(mypd_dataframe)

print('-'*50)

# to delete column name = 'myage'

mypd_dataframe.drop(labels='myage',axis=1, inplace=True)

# This will generate the same output

# mypd_dataframe.drop(columns='myage', inplace=True)

print(mypd_dataframe)

# By using pop method : we can delete only column at a time

print('-'*50)

mypd_dataframe.pop('mycountry')

print(mypd_dataframe)

# By using del keyword

del mypd_dataframe['mysalary']

print('-'*50)

print(mypd_dataframe)
```

输出：

```
myname myage mycountry mysalary

Divya 34 India 10000

Mintoo 37 Australia 20000

Nilesh 43 UK 40000

Priyanka 30 USA 50000

Saurabh 35 Finland 30000

Saurabh 40 Italy 60000

--------------------------------------------------

myname mycountry mysalary

Divya India 10000

Mintoo Australia 20000

Nilesh UK 40000

Priyanka USA 50000

Saurabh Finland 30000

Saurabh Italy 60000

--------------------------------------------------

myname mysalary

Divya 10000

Mintoo 20000

Nilesh 40000

Priyanka 50000

Saurabh 30000

Saurabh 60000

--------------------------------------------------

Empty DataFrame

Columns: []

Index: [Divya, Mintoo, Nilesh, Priyanka, Saurabh, Saurabh]
```

注意：以上代码包含在（程序名：`Chap9_Example9.13.py`）中。

## 使用 `query` 方法过滤数据框




# Pandas `query()` 方法详解

`query()` 方法是 pandas 中最常用的方法之一。如果用户想要从数据框中筛选行，就会使用 `query()` 方法。数据框的列将通过布尔表达式进行查询，语法如下：

`query(expr: 'str', *, inplace: 'bool' = False, **kwargs)`

使用 `query()` 方法时，需要考虑以下几点：

*   `expr` 参数必须是有效的字符串。
*   如果列名包含空格，则需要特别注意。
*   `kwargs` 允许传递任意数量的关键字参数，这些参数将作为字典传递。

接下来，我们将探索不使用和使用 `query` 方法的代码示例。

## 不使用 `query` 方法

首先，让我们看一个示例，在以下代码 `Chap9_Example9.14.py` 中选择所有与印度相关的名称：

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('query_eg.csv', index_col='myname')

mypd_dataframe.sort_index(inplace=True)

# print(help(mypd_dataframe.query))

print(mypd_dataframe)

print('-'*50)

mycond = mypd_dataframe['mycountry'] == 'India'

print(mypd_dataframe[mycond])
```

输出：

```
myname myage mycountry mysalary

Divya 34 India 10000

Mintoo 37 Australia 20000

Nilesh 43 UK 40000

Priyanka 30 USA 50000

Saurabh 40 Italy 60000

Yathartha 35 India 30000

--------------------------------------------------

myname myage mycountry mysalary

Divya 34 India 10000

Yathartha 35 India 30000
```

注意：前面的代码在（程序名：`Chap9_Example9.14.py`）中有介绍。

现在，我们将探索一个使用 `query` 方法的示例，该示例在以下代码 `Chap9_Example9.15.py` 中演示：

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('query_eg.csv', index_col='myname')

mypd_dataframe.sort_index(inplace=True)

mypd_dataframe.query(" mycountry == 'India' ", inplace=True)

print(mypd_dataframe)
```

输出：

```
myname myage mycountry mysalary

Divya 34 India 10000

Yathartha 35 India 30000
```

注意：前面的代码在（程序名：`Chap9_Example9.15.py`）中有介绍。

这类似于 SQL，我们根据查询获取输出。但查询必须是有效的查询。同样，`expr` 必须是有效的字符串。可以使用普通的 Python 运算符，如 `==`、`!=`、`>`、`>=`、`<`、`<=`、`&`、`and`、`|`、`or`、`in` 或 `not in`。

## 使用 `query` 方法的 `in` 和 `not in` 运算符

我们可以使用 `in` 和 `not in` 运算符根据多个值筛选结果。以下代码 `Chap9_Example9.16.py` 演示了 `in` 运算符的用法：

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('query_eg.csv', index_col='myname')

mypd_dataframe.sort_index(inplace=True)

print(mypd_dataframe)

print('-'*50)

# to select all names where country is either 'India' or 'UK'

mypd_dataframe.query(“ mycountry in [ 'India', 'UK'] “, inplace=True)

print(mypd_dataframe)
```

输出：

```
myname myage mycountry mysalary

Divya 34 India 10000

Mintoo 37 Australia 20000

Nilesh 43 UK 40000

Priyanka 30 USA 50000

Saurabh 40 Italy 60000

Yathartha 35 India 30000

myname myage mycountry mysalary

Divya 34 India 10000

Nilesh 43 UK 40000

Yathartha 35 India 30000
```

注意：前面的代码在（程序名：`Chap9_Example9.16.py`）中有介绍。

现在，我们将探索一个使用 `not in` 运算符的示例，该示例在以下代码 `Chap9_Example9.17.py` 中演示：

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('query_eg.csv', index_col='myname')

mypd_dataframe.sort_index(inplace=True)

print(mypd_dataframe)

print('-'*50)

# to select all names where country is neither 'India' nor 'UK'

mypd_dataframe.query(“ mycountry not in [ 'India', 'UK'] “, inplace=True)

print(mypd_dataframe)
```

输出：

```
myname myage mycountry mysalary

Divya 34 India 10000

Mintoo 37 Australia 20000

Nilesh 43 UK 40000

Priyanka 30 USA 50000

Saurabh 40 Italy 60000

Yathartha 35 India 30000

myname myage mycountry mysalary

Mintoo 37 Australia 20000

Priyanka 30 USA 50000

Saurabh 40 Italy 60000
```

注意：前面的代码在（程序名：`Chap9_Example9.17.py`）中有介绍。

## 使用 `query` 处理列名中的空格

第一种方法是使用反引号。以下代码 `Chap9_Example9.18.py` 展示了反引号的用法：

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('query_eg.csv', index_col='myname')

mypd_dataframe.sort_index(inplace=True)

mypd_dataframe.rename(columns={'mysalary':'My Salary'}, inplace=True)

print(mypd_dataframe)

print('-'*50)

# mypd_dataframe.query("My salary <45000", inplace=True) ----> Invalid

mypd_dataframe.query("`My Salary` <45000", inplace=True) # ----> valid here 'My #Salary' is placed in backticks

print(mypd_dataframe)
```

输出：

```
myname myage mycountry My Salary

Divya 34 India 10000

Mintoo 37 Australia 20000

Nilesh 43 UK 40000

Priyanka 30 USA 50000

Saurabh 40 Italy 60000

Yathartha 35 India 30000

--------------------------------------------------

myname myage mycountry My Salary

Divya 34 India 10000

Mintoo 37 Australia 20000

Nilesh 43 UK 40000

Yathartha 35 India 30000
```

注意：前面的代码在（程序名：`Chap9_Example9.18.py`）中有介绍。

将列名中的空格替换为下划线（`_`），然后应用 `query()` 方法，如以下代码 `Chap9_Example9.19.py` 所示：

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('query_eg.csv', index_col='myname')

mypd_dataframe.sort_index(inplace=True)

mypd_dataframe.rename(columns={'mysalary':'My Salary'}, inplace=True)

print(mypd_dataframe)

print('-'*50)

mypd_dataframe.columns = [mycol.replace(' ','_') for mycol in mypd_dataframe.columns]

print(mypd_dataframe)

print('-'*50)

mypd_dataframe.query("`My_Salary` <45000", inplace=True)

print(mypd_dataframe)
```

输出：

```
myname myage mycountry My Salary

Divya 34 India 10000

Mintoo 37 Australia 20000

Nilesh 43 UK 40000

Priyanka 30 USA 50000

Saurabh 40 Italy 60000

Yathartha 35 India 30000

--------------------------------------------------

myname myage mycountry My_Salary

Divya 34 India 10000

Mintoo 37 Australia 20000

Nilesh 43 UK 40000

Priyanka 30 USA 50000

Saurabh 40 Italy 60000

Yathartha 35 India 30000

--------------------------------------------------

myname myage mycountry My_Salary

Divya 34 India 10000

Mintoo 37 Australia 20000

Nilesh 43 UK 40000

Yathartha 35 India 30000
```

注意：前面的代码在（程序名：`Chap9_Example9.19.py`）中有介绍。

## 在 pandas 数据框上使用 `apply()` 方法

这个 `apply()` 方法与 `Series` 类的 `apply()` 方法完全相同，只是它将按行应用。请参考以下语法以更好地理解，并参考代码 `Chap9_Example9.20.py`：

`apply(func: 'AggFuncType', axis: 'Axis' = 0, raw: 'bool' = False, result_type: "Literal['expand', 'reduce', 'broadcast'] | None" = None, args=(), by_row: "Literal[False, 'compat']" = 'compat', **kwargs)`

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('query_eg.csv', index_col='myname')

mypd_dataframe.sort_index(inplace=True)

# print(help(mypd_dataframe.apply))

print(mypd_dataframe)

print('-'*50)

# tripling the salary of each name using series apply method since we are selecting a column

mypd_dataframe['mysalary'] = mypd_dataframe['mysalary'].apply(lambda sal: sal*3)

print(mypd_dataframe)

print('-'*50)

# Now, tripling the salary of country with 'India' using dataframe apply method

def india_triple_salary(myrow):

mycountry = myrow[1]

mysalary = myrow[2]

if mycountry == 'India':

myrow[2] = mysalary * 3

return myrow # multiple columns data is returned so dataframe

print(mypd_dataframe.apply(india_triple_salary, axis='columns')) # to apply function row wise we have to use axis='columns'
```

输出：

```
myname myage mycountry mysalary

0 Divya 34 India 10000

1 Mintoo 37 Australia 20000

2 Yathartha 35 India 30000

3 Nilesh 43 UK 40000

4 Priyanka 30 USA 50000
```



# Pandas DataFrame 操作示例

## 数据排序与应用函数

### 示例 1：排序与基本操作

```
5 Saurabh 40 Italy 60000

--------------------------------------------------

myname myage mycountry mysalary

0 Divya 34 India 30000

1 Mintoo 37 Australia 60000

2 Yathartha 35 India 90000

3 Nilesh 43 UK 120000

4 Priyanka 30 USA 150000

5 Saurabh 40 Italy 180000

--------------------------------------------------

myname myage mycountry mysalary

0 Divya 34 India 90000

1 Mintoo 37 Australia 60000

2 Yathartha 35 India 270000

3 Nilesh 43 UK 120000

4 Priyanka 30 USA 150000

5 Saurabh 40 Italy 180000
```

> **注意**：以上代码在程序 `Chap9_Example9.20.py` 中。

### 示例 2：使用 `apply()` 方法添加新列

让我们看一个例子，我们将添加一个 `MyDesignation` 列，其中包含与每个名称相关的职位，具体取决于薪资范围，如以下代码 `Chap9_Example9.21.py` 所示：

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('query_eg.csv')

mypd_dataframe.sort_index(inplace=True)

# print(help(mypd_dataframe.apply))

print(mypd_dataframe)

print('-'*50)

# Now, tripling the salary of country with 'India' using dataframe apply method

def designation_func(myrow):

    mysalary = myrow[3]

    if mysalary <25000:

        return 'Worker'

    elif mysalary <35000:

        return 'Artisan'

    elif mysalary <45000:

        return 'DGM'

    elif mysalary <55000:

        return 'AGM'

    else:

        return 'GM'

mypd_dataframe['MyDesignation'] = mypd_dataframe.apply(designation_func, axis='columns') # applying func row wise

print(mypd_dataframe)
```

**输出：**

```
myname myage mycountry mysalary

0 Divya 34 India 10000

1 Mintoo 37 Australia 20000

2 Yathartha 35 India 30000

3 Nilesh 43 UK 40000

4 Priyanka 30 USA 50000

5 Saurabh 40 Italy 60000

myname myage mycountry mysalary MyDesignation

0 Divya 34 India 10000 Worker

1 Mintoo 37 Australia 20000 Worker

2 Yathartha 35 India 30000 Artisan

3 Nilesh 43 UK 40000 DGM

4 Priyanka 30 USA 50000 AGM

5 Saurabh 40 Italy 60000 GM
```

> **注意**：以上代码在程序 `Chap9_Example9.21.py` 中。

### `apply()` 方法的使用要点

*   如果函数要应用于每一行，请使用 `DataFrame` 类的 `apply()` 方法。如果函数要应用于特定列中的每个值，请使用 `Series` 类的 `apply()` 方法。

*   在 `DataFrame` 类中使用 `apply()` 方法时，请注意 `axis` 参数。如果 `axis = 0`，则 `apply` 函数将用于每一列。对于 `axis=1`，函数将应用于每一行。

## 使用 `nlargest()` 和 `nsmallest()` 方法

在 `DataFrame` 对象的上下文中，`nlargest` 和 `nsmallest` 方法将用于根据指定的列或列检索具有最大和最小值的行。

`nlargest()` 方法将返回指定列中具有最大值的前 n 行。`nlargest()` 方法的语法如下所示：

```python
nlargest(n: 'int', columns: 'IndexLabel', keep: 'NsmallestNlargestKeep' = 'first')
```

`nsmallest()` 方法将返回指定列中具有最小值的前 n 行。`nsmallest()` 方法的语法如下所示：

```python
nsmallest(n: 'int', columns: 'IndexLabel', keep: 'NsmallestNlargestKeep' = 'first')
```

请观察以下代码 `Chap9_Example9.22.py` 以获得更好的理解：

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('query_eg.csv')

mypd_dataframe.sort_index(inplace=True)

# print(help(mypd_dataframe.nlargest))

# print(help(mypd_dataframe.nsmallest))

print(mypd_dataframe)

print('-'*50)

# finding 4 highest salaried names information

print(mypd_dataframe.nlargest(n=4, columns=['mysalary']))

print('-'*50)

# finding 4 lowest salaried names information

print(mypd_dataframe.nsmallest(n=4, columns=['mysalary']))
```

**输出：**

```
myname myage mycountry mysalary

0 Divya 34 India 10000

1 Mintoo 37 Australia 20000

2 Yathartha 35 India 30000

3 Nilesh 43 UK 40000

4 Priyanka 30 USA 50000

5 Saurabh 40 Italy 60000

--------------------------------------------------

myname myage mycountry mysalary

5 Saurabh 40 Italy 60000

4 Priyanka 30 USA 50000

3 Nilesh 43 UK 40000

2 Yathartha 35 India 30000

--------------------------------------------------

myname myage mycountry mysalary

0 Divya 34 India 10000

1 Mintoo 37 Australia 20000

2 Yathartha 35 India 30000

3 Nilesh 43 UK 40000
```

> **注意**：以上代码在程序 `Chap9_Example9.22.py` 中。

> **注意**：如果多个名称包含相同的薪资值，请使用 `keep='all'` 参数来显示前 n 个最大或最小值。

## 使用 `where()` 方法过滤 DataFrame

当条件为 `False`（即不满足指定条件）时，使用 `where()` 方法，它会将相应的值替换为另一个值，其默认值为 `NaN`。根据语法参数，`other` 可以是标量、`Series`/`DataFrame` 或可调用对象。返回的 `DataFrame` 在条件为 `True` 时保留原始值，否则为 `NaN`。因此，要获得完整的 `DataFrame`，请使用以下语法使用 `where()` 方法：

```python
where(cond, other=nan, *, inplace: 'bool_t' = False, axis: 'Axis | None' = None, level: 'Level | None' = None)
```

请观察以下代码 `Chap9_Example9.23.py`：

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('query_eg.csv')

mypd_dataframe.sort_index(inplace=True)

# print(help(mypd_dataframe.where))

print(mypd_dataframe)

print('-'*50)

# to return full dataframe we will be using where() method

mycond = mypd_dataframe['mycountry'] == 'India'

print(mypd_dataframe.where(mycond))
```

**输出：**

```
myname myage mycountry mysalary

0 Divya 34 India 10000

1 Mintoo 37 Australia 20000

2 Yathartha 35 India 30000

3 Nilesh 43 UK 40000

4 Priyanka 30 USA 50000

5 Saurabh 40 Italy 60000

--------------------------------------------------

myname myage mycountry mysalary

0 Divya 34.0 India 10000.0

1 NaN NaN NaN NaN

2 Yathartha 35.0 India 30000.0

3 NaN NaN NaN NaN

4 NaN NaN NaN NaN

5 NaN NaN NaN NaN
```

> **注意**：以上代码在程序 `Chap9_Example9.23.py` 中。

此方法在 `Series` 对象上比在 `DataFrame` 对象上更有意义。现在，让我们看一个例子，如果相关人员的薪资超过 45000，我们将用 "Upper limit" 替换它，如以下代码 `Chap9_Example9.24.py` 所示：

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('query_eg.csv')

mypd_dataframe.sort_index(inplace=True)

# print(help(mypd_dataframe.where))

print(mypd_dataframe)

print('-'*50)

# if salary of the concerned person is more than 45000, we will replace it with 'Upper limit'

mypd_dataframe['mysalary'] = mypd_dataframe['mysalary'].where(lambda x: x<=45000, other='Upper limit')

print(mypd_dataframe)
```

**输出：**

```
myname myage mycountry mysalary

0 Divya 34 India 10000

1 Mintoo 37 Australia 20000

2 Yathartha 35 India 30000

3 Nilesh 43 UK 40000

4 Priyanka 30 USA 50000

5 Saurabh 40 Italy 60000

--------------------------------------------------

myname myage mycountry mysalary

0 Divya 34 India 10000

1 Mintoo 37 Australia 20000

2 Yathartha 35 India 30000

3 Nilesh 43 UK 40000

4 Priyanka 30 USA Upper limit

5 Saurabh 40 Italy Upper limit
```

> **注意**：以上代码在程序 `Chap9_Example9.24.py` 中。

> **注意**：如果 `myseries` 是一个 `Series` 对象，`mydf` 是一个 `DataFrame` 对象，那么为了创建 `DataFrame` 或 `Series` 的独立副本，我们将使用 `copy()` 方法，如下所示：

```python
myseries1 = myseries.copy()

mydf1 = mydf.copy()
```

对原始对象所做的更改不会反映在副本对象中，反之亦然。

## Pandas 中的文本数据处理



我们也可以在 pandas 中处理文本数据，例如删除空格、转换为所需的格式等。就像我们在字符串方法基础部分学到的方法一样，这里同样适用。可以使用 `upper`、`title`、`lower`、`replace`、`lstrip`、`rstrip`、`strip`、`len` 等方法。在使用所有这些方法时，我们将使用 `str` 前缀，如以下代码 `Chap9_Example9.25.py` 中的示例所示：

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('text_eg.csv')

mypd_dataframe.sort_index(inplace=True)

print(mypd_dataframe)

print('-'*50)

# Converting all the names in upper case

mypd_dataframe['myname'] = mypd_dataframe['myname'].str.upper()

print(mypd_dataframe)

print('-'*50)

# Replacing '$' with 'Rs' in salary column

mypd_dataframe['mysalary'] = mypd_dataframe['mysalary'].str.replace('$','Rs')

print(mypd_dataframe)

print('-'*50)

# Replacing middle spaces with underscore symbol in myname

mypd_dataframe['myname'] = mypd_dataframe['myname'].str.strip().str.replace(' ','_')

print(mypd_dataframe)

print('-'*50)

# Converting mysalary column to float type and dividing by 10000 and adding 'K' unit

mypd_dataframe['mysalary'] = (mypd_dataframe['mysalary'].str.replace('Rs','').astype(float)/1000).astype(str) + 'K'

print(mypd_dataframe)
```

输出：

```
myname mysalary mystaffno

0 Divya Sharma $10000 601490

1 Yathartha Chandrakar $20000 601491

2 Saurabh Chandrakar $30000 601492

3 Nilesh Bahadure $40000 601493

4 Priyanka Chandrakar $50000 601494

--------------------------------------------------

myname mysalary mystaffno

0 DIVYA SHARMA $10000 601490

1 YATHARTHA CHANDRAKAR $20000 601491

2 SAURABH CHANDRAKAR $30000 601492

3 NILESH BAHADURE $40000 601493

4 PRIYANKA CHANDRAKAR $50000 601494

--------------------------------------------------

myname mysalary mystaffno

0 DIVYA SHARMA Rs10000 601490

1 YATHARTHA CHANDRAKAR Rs20000 601491

2 SAURABH CHANDRAKAR Rs30000 601492

3 NILESH BAHADURE Rs40000 601493

4 PRIYANKA CHANDRAKAR Rs50000 601494

--------------------------------------------------

myname mysalary mystaffno

0 DIVYA_SHARMA Rs10000 601490

1 YATHARTHA_CHANDRAKAR Rs20000 601491

2 SAURABH_CHANDRAKAR Rs30000 601492

3 NILESH_BAHADURE Rs40000 601493

4 PRIYANKA_CHANDRAKAR Rs50000 601494

--------------------------------------------------

myname mysalary mystaffno

0 DIVYA_SHARMA 10.0K 601490

1 YATHARTHA_CHANDRAKAR 20.0K 601491

2 SAURABH_CHANDRAKAR 30.0K 601492

3 NILESH_BAHADURE 40.0K 601493

4 PRIYANKA_CHANDRAKAR 50.0K 601494
```

注意：前面的代码在（程序名：`Chap9_Example9.25.py`）中有所涵盖。

## 使用字符串方法筛选数据框行

为了使用字符串方法筛选数据框行，我们可以使用 pandas 库中的 `contains()`、`startswith()` 和 `endswith()` 方法，参考以下要点以更好地理解：

*   `contains(sub_string)`：如果字符串包含提供的 `sub_string`，无论其位置如何，都返回 `True`，语法如下所示：

    `Series.str.contains(pat, case=True, flags=0, na=None, regex=True)`，其中 `pat` 是要搜索的模式，`case` 决定是否区分大小写，`flags` 是正则表达式标志，`na` 指定缺失值的返回值，`regex` 表示 `pat` 是否被视为正则表达式模式。

*   `startswith(sub_string)`：如果字符串以提供的 `sub_string` 开头，则返回 `True`。

*   `endswith(sub_string)`：如果字符串以提供的 `sub_string` 结尾，则返回 `True`。

参考以下代码 `Chap9_Example9.26.py` 以更好地理解：

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('df_string_eg.csv')

mypd_dataframe.sort_index(inplace=True)

print(mypd_dataframe)

print('-'*50)

# to filter all row names which starts with letter 'S'

mycond = mypd_dataframe['myname'].str.startswith('S') # case sensitive

print(mypd_dataframe[mycond])

print('-'*50)

# to filter all row names which ends with letter 'r'

mycond = mypd_dataframe['myname'].str.endswith('r') # case sensitive

print(mypd_dataframe[mycond])

print('-'*50)

# to filter all row names which contains 'y' (lower case)

mycond = mypd_dataframe['myname'].str.contains('y') # case sensitive

print(mypd_dataframe[mycond]) # Here Yathartha was not displayed since it starts with UpperCase 'Y'

print('-'*50)

# if we want case insensitive data use case parameter

mycond = mypd_dataframe['myname'].str.contains('y',case=False) # case insensitive

print(mypd_dataframe[mycond]) # Here Yathartha will also be displayed since it starts with UpperCase 'Y'
```

输出：

```
myname mysalary mystaffno

0 Divya Sharma $10000 601490

1 Yathartha Chandrakar $20000 601491

2 Saurabh Chandrakar $30000 601492

3 Nilesh Bahadure $40000 601493

4 Priyanka Chandrakar $50000 601494

5 Soumya Chandrakar $60000 601495

--------------------------------------------------

myname mysalary mystaffno

2 Saurabh Chandrakar $30000 601492

5 Soumya Chandrakar $60000 601495

--------------------------------------------------

myname mysalary mystaffno

1 Yathartha Chandrakar $20000 601491

2 Saurabh Chandrakar $30000 601492

4 Priyanka Chandrakar $50000 601494

5 Soumya Chandrakar $60000 601495

--------------------------------------------------

myname mysalary mystaffno

0 Divya Sharma $10000 601490

4 Priyanka Chandrakar $50000 601494

5 Soumya Chandrakar $60000 601495

--------------------------------------------------

myname mysalary mystaffno

0 Divya Sharma $10000 601490

1 Yathartha Chandrakar $20000 601491

4 Priyanka Chandrakar $50000 601494

5 Soumya Chandrakar $60000 601495
```

注意：前面的代码在（程序名：`Chap9_Example9.26.py`）中有所涵盖。

现在，假设在同一个 CSV 文件 `df_string_eg.csv` 中，我们有一个需求，即从 `myname` 列中，我们希望将姓名拆分为 `myfirstname` 和 `mysecondname`。在数据框中添加这两个列名，并从数据框中移除 `myname` 列，如以下代码 `Chap9_Example9.27.py` 所示：

```python
import pandas as mypd

mypd_dataframe = mypd.read_csv('df_string_eg.csv')

mypd_dataframe.sort_index(inplace=True)

print(mypd_dataframe)

print('-'*50)

# expand=True --> To get dataframe object otherwise series object containing list of strings get(0) --> 0th column value

mypd_dataframe.insert(loc=1, column='myfirstname', value =mypd_dataframe['myname'].str.strip().str.split(expand=True).get(0).str.title())

# get(1) --> 1st column value

mypd_dataframe.insert(loc=2, column='mysecondname', value =mypd_dataframe['myname'].str.strip().str.split(expand=True).get(1).str.title())

del mypd_dataframe['myname']

print(mypd_dataframe)
```

输出：

```
myname mysalary mystaffno

0 Divya Sharma $10000 601490

1 Yathartha Chandrakar $20000 601491

2 Saurabh Chandrakar $30000 601492

3 Nilesh Bahadure $40000 601493

4 Priyanka Chandrakar $50000 601494

5 Soumya Chandrakar $60000 601495

--------------------------------------------------

myfirstname mysecondname mysalary mystaffno

0 Divya Sharma $10000 601490

1 Yathartha Chandrakar $20000 601491

2 Saurabh Chandrakar $30000 601492

3 Nilesh Bahadure $40000 601493

4 Priyanka Chandrakar $50000 601494

5 Soumya Chandrakar $60000 601495
```

注意：前面的代码在（程序名：`Chap9_Example9.27.py`）中有所涵盖。

关于快捷方法，请参考以下代码：

```python
# shortcut

mypd_dataframe[['FirstName','LastName']] = mypd_dataframe['myname'].str.strip().str.split(expand=True)

print(mypd_dataframe)
```

## 修改 pandas 数据框中的数据

通过使用索引、切片以及各种其他方法，我们可以修改 pandas 数据框中的数据，如以下代码 `Chap9_Example9.28.py` 所示：

```python
import pandas as mypd

mydict = {'myname': ['Alex', 'John', 'Michael', 'Tom'],

'myage': [35, 45, 55, 65],

'mycountry': ['UK', 'USA', 'Australia', 'Finland']}

mypd_dataframe = mypd.DataFrame(mydict)

print(mypd_dataframe)

print('-'*50)

# modifying the mycountry of the second row

mypd_dataframe.loc[1, 'mycountry'] = 'Russia'
```




# Pandas DataFrame 操作与聚合

```python
print(mypd_dataframe)

print('-'*50)

# 向 DataFrame 添加新列

mypd_dataframe['Hobby'] = ['Playing Cricket', 'Listening Music', 'Reading Books', 'Cooking']

print(mypd_dataframe)

print('-'*50)

# 从 DataFrame 中删除 Hobby 列

my_df_drop = mypd_dataframe.drop(columns=['Hobby'])

print(my_df_drop)

print('-'*50)

# 按 myname 降序对 DataFrame 进行排序

my_df_sort = mypd_dataframe.sort_values(by='myname', ascending=False)

print(my_df_sort)
```

输出：

```
myname myage mycountry

0 Alex 35 UK

1 John 45 USA

2 Michael 55 Australia

3 Tom 65 Finland

--------------------------------------------------

myname myage mycountry

0 Alex 35 UK

1 John 45 Russia

2 Michael 55 Australia

3 Tom 65 Finland

--------------------------------------------------

myname myage mycountry Hobby

0 Alex 35 UK Playing Cricket

1 John 45 Russia Listening Music

2 Michael 55 Australia Reading Books

3 Tom 65 Finland Cooking

--------------------------------------------------

myname myage mycountry

0 Alex 35 UK

1 John 45 Russia

2 Michael 55 Australia

3 Tom 65 Finland

--------------------------------------------------

myname myage mycountry Hobby

3 Tom 65 Finland Cooking

2 Michael 55 Australia Reading Books

1 John 45 Russia Listening Music

0 Alex 35 UK Playing Cricket
```

注意：前面的代码在（程序名：`Chap9_Example9.28.py`）中有所介绍。

## Pandas DataFrame 中的数据聚合

数据可以通过使用 `count`、`sum`、`mean`、`median` 等方法在 pandas DataFrame 中进行聚合。Python 的 pandas 库中有一个 `groupby` 函数，它允许用户根据一个或多个列对 DataFrame 进行分类，并对这些分组的数据集执行聚合计算。例如，用户可以按 `region` 列对销售数据 DataFrame 进行分组，然后计算每个特定区域的总销售额。`groupby` 函数的结果是一个新的 DataFrame，其中分组被设置为索引，聚合计算作为相应的值。请参考以下代码 `Chap9_Example9.29.py`：

```python
import pandas as mypd

mydict = {

'myname': ['Alex', 'John', 'Michael', 'Tom'],

'myage': [35, 45, 55, 65],

'mycountry': ['UK', 'USA', 'Australia', 'Finland']

}

mypd_dataframe = mypd.DataFrame(mydict)

# 将 'myage' 列转换为数值数据类型

mypd_dataframe['myage'] = mypd.to_numeric(mypd_dataframe['myage'], errors='coerce')

print(mypd_dataframe)

print('-' * 50)

# 获取 DataFrame 的平均年龄

my_mean_age = mypd_dataframe['myage'].mean()

print(my_mean_age)

print('-' * 50)

# 获取 DataFrame 的总行数

my_num_row_count = len(mypd_dataframe.index)

print(my_num_row_count)

print('-' * 50)

# 按国家对 DataFrame 进行分组，并获取每个组的平均年龄

mygroup = mypd_dataframe.groupby(['mycountry'])['myage'].mean()

print(mygroup)
```

输出：

```
myname myage mycountry

0 Alex 35 UK

1 John 45 USA

2 Michael 55 Australia

3 Tom 65 Finland

--------------------------------------------------

50.0

--------------------------------------------------

4

--------------------------------------------------

mycountry

Australia 55.0

Finland 65.0

UK 35.0

USA 45.0

Name: myage, dtype: float64
```

注意：前面的代码在（程序名：`Chap9_Example9.29.py`）中有所介绍。

## 结论

在本章中，我们探讨了有效操作 pandas DataFrame 的各种基本操作和技术。我们研究了重命名索引标签和列名的方法，以确保数据表示的清晰性和一致性。讨论了从 DataFrame 中删除行和列的高效方法，简化了数据管理任务。强大的 `query` 方法用于数据过滤，增强了数据探索能力，而使用 `apply` 进行数据操作以及使用 `nlargest` 和 `nsmallest` 识别极值等高级技术则提供了对 DataFrame 操作的更深入见解。本章还介绍了 pandas 中的文本数据处理，展示了如何使用字符串方法过滤 DataFrame 行。通过数据修改的实际示例，读者获得了真实世界数据操作的实践经验，并附有详细的解释和输出。因此，读者现在在使用 pandas DataFrame 进行 Python 数据分析和操作方面拥有了坚实的基础。

在下一章中，我们将探讨 Polars 库，以及它们如何为数据操作提供 pandas 的替代方案。我们还将讨论它们的特性、性能优势和实际应用，以及它们的高性能数据结构，包括 series 和 DataFrame，这些结构为数据操作和分析提供了无缝体验。

## 要点回顾

*   要设置 pandas DataFrame 的索引，可以在从文件读取数据时使用 `index_col` 参数，或者使用 `set_index()` 方法将特定列设置为索引。

*   使用 `df.loc[label]` 按索引标签选择行，包含端点。

*   使用 `iloc[]` 访问行，不包含结束位置。

*   使用 `rename()` 方法重命名索引标签或列名。

*   pandas 中的 `drop()` 方法将用于从 DataFrame 对象中删除行和列。

*   使用 `query()` 方法配合直接条件表达式。

*   在 `query()` 方法中使用 `in` 和 `not in` 运算符。

*   如果要对每一行应用函数，则使用 DataFrame 类的 `apply()` 方法。如果要对特定列的每个值应用函数，则使用 Series 类的 `apply()` 方法。

*   `nlargest` 和 `nsmallest` 方法将用于根据 pandas DataFrame 对象中指定的列或列，分别检索具有最大值和最小值的行。

*   对于 DataFrame 元素的条件过滤，使用 `where()` 方法。

*   可以在 pandas 中使用字符串方法处理文本数据。

## 问题

1.  可以使用哪些方法将自定义列设置为 DataFrame 的索引？

2.  如何使用 `loc` 索引器按索引标签选择行？

3.  如何通过索引位置访问 DataFrame 的行？

4.  如何重命名 DataFrame 中的索引标签和列名？

5.  从 DataFrame 中删除行和列的过程是什么？

6.  如何使用 `query` 方法过滤 DataFrame？

7.  如何在 `query` 方法中使用 `in` 和 `not in` 运算符？

8.  在 pandas 中如何使用字符串方法处理文本数据以过滤 DataFrame 行？

9.  提供一个在 pandas DataFrame 中进行数据聚合的示例。

10.  编写一个 Python 代码片段，使用 `head` 和 `tail` 方法返回从第 20 行到第 25 行的所有行。

# 第 10 章 探索用于 Python 数据科学的 Polars 库

## 引言

在上一章中，我们讨论了用于数据分析和操作的 pandas 库。然而，由于 pandas 是用动态类型语言 Python 编写的，对于大型数据集和复杂操作，它可能会很慢。在处理大型数据集时，pandas 也可能耗尽内存，因为它将 DataFrame 存储在内存中。此外，尽管有人认为 pandas 由于其高级功能和能够用相对较少的代码行执行复杂数据操作而对初学者来说更简单，但许多用户发现它具有挑战性。其应用程序编程接口（API）的复杂性，包含大量的函数和方法，可能会让人不知所措。有时，编写高效的代码来处理大型数据集而不出现性能问题需要更深入的理解，这使得 pandas 对许多初学者来说不那么直接。




另一方面，`polars` 是一个较新的 DataFrame 库，它解决了 `pandas` 的一些局限性。它使用 Rust 编写，Rust 是一种以速度和效率著称的编译语言。它还使用了更高效的 DataFrame 内存布局，使其能够处理比 `pandas` 更大的数据集。此外，`polars` 的语法与 `pandas` 相似，对于已经熟悉 `pandas` 的用户来说很容易学习。`polars` 将利用机器上所有可用的核心。`Polars` 可以处理远大于可用 RAM 的数据集。它具有一致且可预测的 API。在 `polars` 中，运行查询之前，数据类型应该是已知的。

我们可以使用 `pip` 命令安装 `polars`，即 `pip install polars` 或 `conda install polars`。

在这里，每个代码片段中，我们在导入 `polars` 时将使用别名 `mypl`。因此，`import polars as mypl`。

## 结构

在本章中，我们将讨论以下主题：

*   `polars` 相对于 `pandas` 的优势

*   `pandas` 和 `polars` 之间的区别。

*   `polars` 中的数据结构

*   表达式在 `polars` 中的重要性

*   `polars` 中惰性 API 的概念

## 目标

在本章结束时，读者将全面探索 Python 中的 `polars` 数据处理库。首先，我们将重点介绍 `pandas` 和 `polars` 之间的主要差异，阐明 `polars` 带来的独特优势和特性。然后，我们将探索 `polars` 的数据类型，将其分为数值型、嵌套型、时间型和其他组，从而对数据结构有扎实的理解。接下来，读者将深入 `polars` 的核心，了解其数据结构，包括 Series 和 DataFrame，并学习如何有效地使用它们。接着，我们将揭示 `polars` 中上下文的概念，重点关注基本操作、选择和过滤技术。Groupby 概念将被阐明，使读者能够利用 `polars` 的强大功能进行数据聚合和汇总。表达式作为 `polars` 的一个关键方面出现，读者将掌握它们在促进复杂数据转换中的重要性。最后，惰性 API 的概念将得到充分阐述，展示它如何提升性能和资源利用率。

## polars 相对于 pandas 的优势

选择 `Polars` 而非 `Pandas` 的一些具体原因如下：

*   **性能**：`Polars` 通常比 `pandas` 更快，尤其是在处理大型数据集和复杂操作时。
*   **可扩展性**：`Polars` 在遇到内存不足错误之前，可以处理比 `pandas` 更大的数据集。
*   **易用性**：`Polars` 的语法与 `pandas` 相似，对于已经熟悉 `pandas` 的用户来说很容易学习。
*   **功能**：`Polars` 拥有一些 `Pandas` 没有的功能，例如惰性执行、流式支持。

## pandas 和 polars 之间的区别

请参考下表了解差异：

| 序号 | 特性 | Pandas | Polars |
| :--- | :--- | :--- | :--- |
| 1 | 语言 | Python, C 和 Python | Rust 可以支持比 `pandas` 更多的并行操作。 |
| 2 | 性能 | 较慢 | 较快 |
| 3 | 易用性 | `pandas` 比 `polars` 更容易 | `polars` 更一致且高效 |
| 4 | 社区 | 更大（更多文档） | `polars` 的文档也很全面，但社区确实较小，因此在 Stack Overflow 和其他网站上可能有较少的问答。 |
| 5 | 功能 | 更多内置函数 | 内置函数较少 |
| 6 | 支持 | 支持即时求值，即表达式在遇到时立即求值。 | 支持惰性执行，即首先检查查询，然后进行优化，并寻找加速查询或减少内存使用的方法。 |
| 7 | 数据表示 | 内部使用 numpy 数组。 | 内部使用 apache arrow 数组。 |
| 8 | 核心计算 | 单核 | 多核 |

表 10.1：描述 `pandas` 和 `polars` 之间差异的表格

`polars` 的文档可以在以下 URL 链接中找到：

[`pola-rs.github.io/polars/user-guide`](https://pola-rs.github.io/polars/user-guide)

## Polars 数据类型

`polars` 中的数据类型基于 arrow 并由 arrow 内存数组支持。

### 数值型组

数值型组包括有符号和无符号整数以及浮点值。请参考下表以更好地理解：

| 序号 | 数值类型 | 详情 | 范围 |
| :--- | :--- | :--- | :--- |
| 1 | `Int8` | 8 位有符号整数 | -2⁷ 到 +2⁷ -1 |
| 2 | `Int16` | 16 位有符号整数 | -2¹⁵ 到 +2¹⁵ -1 |
| 3 | `Int32` | 32 位有符号整数 | -2³¹ 到 +2³¹ -1 |
| 4 | `Int64` | 64 位有符号整数 | -2⁶³ 到 +2⁶³ -1 |
| 5 | `UInt8` | 8 位无符号整数 | 0 到 2⁸ -1 |
| 6 | `UInt16` | 16 位无符号整数 | 0 到 2¹⁶ -1 |
| 7 | `UInt32` | 32 位无符号整数 | 0 到 2³² -1 |
| 8 | `UInt64` | 64 位无符号整数 | 0 到 2⁶⁴ -1 |
| 9 | `Float32` | 32 位浮点数 | 接近零到大约 3.4 x 10³⁸。 |
| 10 | `Float64` | 64 位浮点数 | 接近零到大约 1.8 x 10³⁰⁸。 |

表 10.2：描述不同数值类型范围的表格

32 位浮点数也称为单精度，具有 1 位符号位、8 位指数和 23 位有效数字（也称为尾数）。它提供大约七到八位十进制数字的精度。适用于广泛的应用，包括实时图形和许多科学计算。

64 位浮点数也称为双精度，具有 1 位符号位、11 位指数和 52 位有效数字（尾数）。它提供大约 15-17 位十进制数字的精度。适用于需要高精度的广泛科学和工程应用。

### 嵌套型组

嵌套型组包含值。请参考下表以更好地理解：

| 序号 | 嵌套类型 | 解释 |
| :--- | :--- | :--- |
| 1 | `Struct` | 它允许存储不同类型值的集合，即在单个列中存储多个值。 |
| 2 | `List` | 它将保存一个有序的元素序列，其中每个元素可以是任何数据类型。 |

表 10.3：描述嵌套型组的表格

### 时间型组

极坐标数据类型中的时间分组按时间顺序排列数据点，从而能够检查周期性模式和时间趋势，以进行深入分析。请参考下表以更好地理解：

| 序号 | 嵌套类型 | 解释 |
| :--- | :--- | :--- |
| 1 | `Date` | 内部表示为天，作为从 UNIX 纪元开始的日期表示，保存在 32 位有符号整数中。 |
| 2 | `Time` | 自午夜以来的时间表示，内部表示为纳秒。 |
| 3 | `Datetime` | 内部表示为微秒，作为自 UNIX 纪元以来的日期时间表示，保存在 64 位有符号整数中。 |
| 4 | `Duration` | 在减去日期/日期时间时创建，是一种时间增量类型，内部表示为微秒。 |

表 10.4：描述时间型组的表格

### 其他组

极坐标数据类型中的其他组包括布尔型、二进制、UTF-8、分类和对象数据，为处理各种数据格式并促进跨各种数据类型的高效分析提供了全面的框架。请参考下表以更好地理解：

| 序号 | 嵌套类型 | 解释 |
| :--- | :--- | :--- |
| 1 | `Boolean` | 有效的位打包布尔类型。 |
| 2 | `Binary` | 数据以字节形式存储 |
| 3 | `Utf8` | 以字符串数据形式存储 |
| 4 | `Categorical` | 一组字符串的分类编码 |
| 5 | `Object` | 可以是任何值，是一种支持有限的数据类型。 |



表 10.5：描述其他组的表格

让我们通过程序 `Chap10_Example10.1.py` 中的示例来理解，该示例展示了如何使用数值组通过 polars 创建数据框：

```python
import polars as mypl

# 使用 8 位有符号整数创建 Polars DataFrame
mydf_int8 = mypl.DataFrame({
    'int8_column': [11, 12, 13],
})

# 使用 16 位有符号整数创建 Polars DataFrame
mydf_int16 = mypl.DataFrame({
    'int16_column': [1100, 1200, 1300],
})

# 使用 32 位有符号整数创建 Polars DataFrame
mydf_int32 = mypl.DataFrame({
    'int32_column': [11000, 12000, 13000],
})

# 使用 64 位有符号整数创建 Polars DataFrame
mydf_int64 = mypl.DataFrame({
    'int64_column': [110000, 120000, 130000],
})

# 使用 8 位无符号整数创建 Polars DataFrame
mydf_uint8 = mypl.DataFrame({
    'int8_column': [11, 12, 13],
})

# 使用 16 位无符号整数创建 Polars DataFrame
mydf_uint16 = mypl.DataFrame({
    'int16_column': [1100, 1200, 1300],
})

# 使用 32 位无符号整数创建 Polars DataFrame
mydf_uint32 = mypl.DataFrame({
    'int32_column': [11000, 12000, 13000],
})

# 使用 64 位无符号整数创建 Polars DataFrame
mydf_uint64 = mypl.DataFrame({
    'int64_column': [110000, 120000, 130000],
})

mydf_f32 = mypl.DataFrame({
    'float32_column': [11.23, 14.56, 17.89],
})

mydf_f64 = mypl.DataFrame({
    'float64_column': [11.23, 14.56, 17.89],
})

# 显示 DataFrame
print("8-bit integers:")
print(mydf_int8)
print('-'*50)

print("\n16-bit integers:")
print(mydf_int16)
print('-'*50)

print("\n32-bit integers:")
print(mydf_int32)
print('-'*50)

print("\n64-bit integers:")
print(mydf_int64)
print('-'*50)

print("8-bit unsigned integers:")
print(mydf_int8)
print('-'*50)

print("\n16-bit unsigned integers:")
print(mydf_int16)
print('-'*50)

print("\n32-bit unsigned integers:")
print(mydf_int32)
print('-'*50)

print("\n64-bit unsigned integers:")
print(mydf_int64)
print('-'*50)

print("\n32-bit floating point:")
print(mydf_f32)
print('-'*50)

print("\n64-bit floating point:")
print(mydf_f64)
```

请参考下图以获得更好的理解：

![](img/Figure_10.1a.jpg)

图 10.1 (a)：程序 `Chap10_Example10.1.py` 的输出

输出在下方继续：

![](img/Figure_10.1b.jpg)

图 10.1 (b)：程序 `Chap10_Example10.1.py` 的输出

请参考剩余的输出以获得清晰的理解：

![](img/Figure_10.1c.jpg)

图 10.1 (c)：程序 `Chap10_Example10.1.py` 的输出

让我们仔细查看代码以获得更好的理解：

```
64-bit floating point:
shape: (3, 1)
┌────────────────┐
│ float64_column │
│ ---            │
│ f64            │
╞════════════════╡
│ 11.23          │
│ 14.56          │
│ 17.89          │
└────────────────┘
```

注意：前面的代码在（程序名称：`Chap10_Example10.1.py`）中有所涵盖。

## polars 中的数据结构

在 polars 中，series 和 dataframe 作为强大的数据结构，为轻松高效地进行数据操作和分析提供了强大的工具。我们将逐一解释。

### Series

一种一维数据结构，其中 series 内的所有元素都具有相同的数据类型。我们可以将其视为一个带标签的数组。现在，让我们查看程序 `Chap10_Example10.2.py` 中的代码，该代码展示了如何在 polars 中使用整数列表创建 series：

```python
import polars as mypl

# 从整数列表创建 Series
myseries = mypl.Series("mynumbers", [11, 12, 13, 14, 15])

# 访问 Series 的值并执行操作
print(myseries)
print(myseries.sum())
```

输出：

```
shape: (5,)
Series: 'mynumbers' [i64]
[
        11
        12
        13
        14
        15
]
65
```

注意：前面的代码在（程序名称：`Chap10_Example10.2.py`）中有所涵盖。

### Dataframe

polars 支持一种称为 dataframe 的二维数据结构，它可以被视为一组（如列表）series 的抽象。类似于结构化查询语言（SQL）的查询可以与可以在 dataframe 上执行的操作进行非常紧密的比较。除了 `GROUP BY`、`JOIN` 和 `PIVOT` 之外，我们还可以指定自定义函数。此外，我们可以使用 `head`、`tail`、`sample` 和 `describe` 等方法来查看 dataframe 中的数据，如下面的示例程序 `Chap10_Example10.3.py` 所示：

```python
import polars as mypl
from datetime import datetime

mydf = mypl.DataFrame(
    {
        "myint": [11, 12, 13, 14, 15],
        "mydate": [
            datetime(2023, 11, 11),
            datetime(2023, 11, 12),
            datetime(2023, 11, 13),
            datetime(2023, 11, 14),
            datetime(2023, 11, 15),
        ],
        "myfloat": [4.0, 5.0, 6.0, 7.0, 8.0],
        "mycity": ['Hyderabad', 'Delhi', 'Durg', 'Bhilai', 'Raipur']
    }
)

print(mydf)

# head：默认返回 dataframe 的前 5 行，可以通过插入除默认值 5 以外的数字来指定我们想要的行数
print(mydf.head(2))

# tail：默认返回 dataframe 的后 5 行，可以通过插入除默认值 5 以外的数字来指定我们想要的行数
print(mydf.tail(2))

# sample：从 dataframe 中返回 'n' 个随机行
print(mydf.sample(2))

# describe：返回 dataframe 的快速摘要统计信息
print(mydf.describe())
```

输出：

![](img/Figure_10.2a.jpg)

图 10.2：程序名称：`Chap10_Example10.3.py` 的输出

请参考下面提到的代码以获得清晰的理解：

```
shape: (9, 5)
┌────────────┬──────────┬─────────────────────┬──────────┬────────┐
│ describe   ┆ myint    ┆ mydate              ┆ myfloat  ┆ mycity │
│ ---        ┆ ---      ┆ ---                 ┆ ---      ┆ ---    │
│ str        ┆ f64      ┆ str                 ┆ f64      ┆ str    │
╞═══════════╪══════════╪═══════════════════╪═════════╪════════╡
│ count      ┆ 5.0      ┆ 5                   ┆ 5.0      ┆ 5      │
│ null_count ┆ 0.0      ┆ 0                   ┆ 0.0      ┆ 0      │
│ mean       ┆ 13.0     ┆ null                ┆ 6.0      ┆ null   │
│ std        ┆ 1.581139 ┆ null                ┆ 1.581139 ┆ null   │
│ min        ┆ 11.0     ┆ 2023-11-11 00:00:00 ┆ 4.0      ┆ Bhilai │
│ max        ┆ 15.0     ┆ 2023-11-15 00:00:00 ┆ 8.0      ┆ Raipur │
│ median     ┆ 13.0     ┆ null                ┆ 6.0      ┆ null   │
│ 25%        ┆ 12.0     ┆ null                ┆ 5.0      ┆ null   │
│ 75%        ┆ 14.0     ┆ null                ┆ 7.0      ┆ null   │
└────────────┴──────────┴─────────────────────┴──────────┴────────┘
```

注意：前面的代码在（程序名称：`Chap10_Example10.3.py`）中有所涵盖。

## polars 中的上下文

用户将被允许使用 polars 中的上下文，通过各种操作和函数来加载、转换和分析数据。使用上下文，将提供一种结构化和连贯的方式来处理数据。将执行不同的任务，如 `select`、`filter` 和 `aggregate`，我们将逐一讨论。我们可以通过在 polars 中创建上下文来创建和操作数据框、应用转换、执行计算以及对数据执行查询。它将充当数据的容器，提供一组工具和方法来有效地处理数据。三个主要的上下文是选择、过滤和 groupby/聚合，我们现在将通过一个示例来讨论它们。我们将使用著名的 `iris.csv` 数据集。

注意：`iris.csv` 数据集在数据科学和机器学习领域被广泛认可和使用。它包含了与鸢尾花相关的各种属性的测量值，包括花萼长度、花萼宽度、花瓣长度和花瓣宽度。这些属性附有每朵鸢尾花的相应物种。该数据集在数据科学领域的分类、聚类和可视化等任务中得到了广泛应用。它是初学者练习和掌握各种机器学习算法和技术的理想起点。



通常，`iris.csv` 数据集包含 150 行，每行代表一株独立的鸢尾花及其对应的属性测量值。机器学习模型常使用此数据集进行训练和评估，以根据属性测量值预测鸢尾花的种类。由于其简单性和通用性，`iris.csv` 数据集广为人知且易于获取。它经常被用作数据科学初学者的入门数据集。

## 基本操作、选择与过滤概念

观察以下示例程序（程序名：`Chap10_Example10.4.py`）中编写的逐步代码及其执行的操作：

```python
import polars as mypl

import matplotlib.pyplot as myplt

print("Analyzing the iris.csv dataset")

mydf = mypl.read_csv("iris.csv")

print(mydf.shape) # 150 rows and 5 columns

print("display of first 5 rows")

print(mydf.head()) # we can display any number of rows if we pass any argument to head method

print('-'*50)

print("converting the result of head() into a pandas dataframe using to_pandas() function")

print(mydf.head().to_pandas())

print('-'*50)

print(" This code will return the datatypes of the columns of the dataframe")

print(mydf.dtypes)

print('-'*50)

print("--------------------------Selecting and Filtering Data----------------------------------")

print("1\. indexing with [ ------------------")

print("display of first row and all the columns")

print(mydf[0,:])

print('-'*50)

print("Requirement to display first 2 rows of column name sepal.length and petal.length only")

print(mydf[:,['sepal.length','petal.length']].head(2))

print('-'*50)

print("Requirement to filter first 3 rows where petal.length is > 2.1 ")

print(mydf.filter(mypl.col('petal.length')>2.1).head(3))

print('-'*50)

print("2\. Selecting data with idiomatic polars ---------------------------")

print("Random sample of 5 rows will be selected from a dataframe")

print(mydf.sample(5).to_pandas)

print('-'*50)

print("Selecting sepal.width , petal.width columns and variety columns and display of first 4 rows only")

# Using sql select type of operation for just selecting columns

print(mydf.select(['sepal.width','petal.width','variety']).head(4))

print('-'*50)

print("Add a new column name say Mux10_Petal.Length which is 10 * petal.length and display of only first 3 rows")

# Note if alias name is not written, then the change will happen in petal.length itself

print(mydf.with_columns([

(mypl.col('petal.length')*10).alias('Mux10_Petal.Length')

]).head(3))

print('-'*50)

print("Display of last 5 rows with Setosa variety only")

# The is_in() function is called on the 'variety' column. The is_in() function checks if the values

# in the column are present in a given list. In this case, it checks if the 'variety' column values

# are in the list ['Setosa'].

print(mydf.filter

(mypl.col('variety').is_in(['Setosa']))

.tail())

# Computation performing on the select context

print('-'*50)

print('Calculating the number of unique values in sepal.length column')

print(mydf.select([

mypl.col('sepal.length').n_unique()

]))

print('-'*50)

print('Performing statistics on the entire sepal.length column')

# This code will provide various statistical measures for the 'sepal.length' column of a dataframe called 'mydf'.

# It calculates the minimum, mean, median, maximum, and standard deviation of the 'sepal.length'

# column and renames each calculated value accordingly.

print(mydf.select([

mypl.col('sepal.length').min().alias('min_sepal_length'),

mypl.col('sepal.length').mean().alias('mean_sepal_length'),

mypl.col('sepal.length').median().alias('median_sepal_length'),

mypl.col('sepal.length').max().alias('max_sepal_length'),

mypl.col('sepal.length').std().alias('std_sepal_length')

]))

print('-'*50)

print('Computing statistics at a series level')

print(mydf.select([mypl.col('sepal.length')]).describe())

print('-'*50)

print('Performing data processing in polars and data visualization in pandas')

mysepal_length = mydf.select([

mypl.col('sepal.length')

]) # data processing

# The given code takes a sample of 100 rows from the "mysepal_length" dataset,

# converts it to a pandas dataframe, and then creates a histogram with 10 bins.

mysepal_length.sample(100).to_pandas().hist(bins=10) # data visualization

myplt.show()
```

输出：

![](img/Figure_10.3a.jpg)

图 10.3 (a)：程序名：`Chap10_Example10.4.py` 的输出

请参考下图以获得更好的理解：

![](img/Figure_10.3b.jpg)

图 10.3 (b)：程序名：`Chap10_Example10.4.py` 的输出

代码在下图中继续：

![](img/Figure_10.3c.jpg)

图 10.3 (c)：程序名：`Chap10_Example10.4.py` 的输出

请参考下图以理解代码的输出：

![](img/Figure_10.3d.jpg)

图 10.3 (d)：程序名：`Chap10_Example10.4.py` 的输出

请参考下图以更好地理解输出：

![](img/Figure_10.3e.jpg)

图 10.3 (e)：程序名：`Chap10_Example10.4.py` 的输出

下图清晰地描绘了图形：

![](img/Figure_10.3f.jpg)

图 10.3 (f)：描绘了从 `mysepal_length` 数据集中抽取的 100 行样本的 10 个分箱的直方图视图

注意：前面的代码在（程序名：`Chap10_Example10.4.py`）中有所涵盖。

我们也在 Jupyter notebook 中以文件名 `context_demo.ipynb` 处理了相同的代码。

从前一个示例中得出的一个主要观察结果是：使用 `with_columns` 时，原始列将被保留并添加新列；而使用 `select` 语句时，原始列将被丢弃。现有的数据框通过使用 `filter` 上下文，基于计算结果为布尔数据类型的任意表达式进行过滤。

## GroupBy 概念

`group_by` 上下文中的表达式在组上操作，并且可以提供任意长度的结果（一个组可能有多个成员），如下例所示（程序名：`Chap10_Example10.5.py`）：

```python
import polars as mypl

print("Reading the iris.csv dataset and storing the contents in the variable mydf")

mydf = mypl.read_csv("iris.csv")

print('-'*50)

print(mydf.groupby('variety').agg(mypl.count()))

'''

1\. The code starts by calling the 'groupby' function on the dataframe 'mydf' and passing the column name 'variety' as an argument.

2\. This groups the dataframe based on the unique values in the 'variety' column.

3\. Then, the 'agg' function is called on the grouped dataframe, and 'mypl.count()' is passed as an argument.

4\. 'mypl.count()' is a function that counts the number of non-null values in each column of the grouped dataframe.

5\. The 'agg' function applies this counting operation to each group and returns the result.

6\. The resulting dataframe will have the count of non-null values for each column, grouped by the 'variety' column.

'''

print('Computing count and % of Instances')

print(mydf.groupby('variety').agg(mypl.count()).sort('count').with_columns([

(mypl.col('count')/mypl.col('count').sum()).alias('mypercentage')

]))
```

请参考下图，该图描绘了 groupby 概念的使用：

![](img/10.4a.png)

图 10.4：描绘了 polars 中 `groupby` 概念使用的图像

注意：前面的代码在（程序名：`Chap10_Example10.5.py`）中有所涵盖。

我们也在 Jupyter notebook 中以文件名 `context_demo2.ipynb` 处理了相同的代码。

## 表达式在 polars 中的重要性

Polars 表达式至关重要，因为它们允许用户以多种方式操作和计算数据。在 Polars 框架内，它们提供了一种灵活而强大的方法来修改、过滤、聚合和转换数据。

表达式在 Polars 中至关重要，原因如下：




## 数据转换
通过使用不同的操作，例如算术计算、字符串操作、日期/时间操作等，表达式允许用户转换数据。这也可以根据需要创建新列或编辑现有列。

## 筛选与选择
使用表达式，用户可以根据预定义的标准从数据集中筛选和选择特定的行或列。表达式可用于创建复杂的数据选择规则和构建复杂的筛选条件。

## 聚合
用户可以使用表达式来计算总和、平均值、计数、最大值、最小值以及其他聚合操作，从而对数据进行聚合。这有助于生成聚合统计数据和数据摘要。

## 连接与合并数据
表达式可用于基于共享列将多个数据集连接在一起，或通过按列操作的方式合并来自多个来源的数据。

## 性能优化
Polars 利用表达式的惰性求值来优化并更快地执行计算。通过将你的操作定义为表达式，Polars 可以优化执行计划，并以惰性且并行化的方式执行操作，从而实现更快、更高效的数据处理。

让我们查看一个示例，如以下示例程序所示：`Chap10_Example10.6.py`：

```python
import polars as mypl

print("Reading the iris.csv dataset and storing the contents in the variable mydf")

mydf = mypl.read_csv("iris.csv")

# Perform multiple expressions using mydf.select

selected_data = mydf.select([

mypl.col("sepal.length"),

mypl.col("petal.length"),

mypl.col("variety")

]).filter(mypl.col("sepal.length") > 5.0).sort("petal.length")

# Display the selected and filtered data

print(selected_data)
```

下图显示了代码的输出：

![](img/10.5a.png)

图 10.5：描绘 Polars 中表达式使用的图片

注意：前面的代码在（程序名：`Chap10_Example10.6.py`）中有所介绍。

## Polars 中惰性 API 的概念
Polars 中的惰性 API 指的是该库提供的惰性求值机制。它允许你构建一个计算计划，而无需立即执行。相反，操作仅在明确请求结果或执行某个操作时才执行。惰性 API 之所以有用，有几个原因：

*   **优化**：惰性求值允许 Polars 通过重新排列和优化操作来优化执行计划。这可以带来更高效的计算和更好的性能。
*   **内存效率**：通过惰性求值，中间结果不会被具体化，除非明确请求。这减少了内存使用，尤其是在处理大型数据集或复杂计算时。
*   **灵活性**：惰性 API 的灵活性使得构建复杂的计算管道成为可能。可以定义一系列操作和转换，而无需立即执行它们。这使得用户可以根据需要轻松调整或扩展计算策略。

关于其基本计算模型和数据处理方法，Polars 的惰性 API 与 pandas 在几个关键方面有所不同，如下所述：

*   **求值模型**：在 pandas 中，操作通常是立即执行的，这意味着结果会立即执行并在内存中具体化。另一方面，Polars 使用惰性求值，其中操作被构建到计算计划中，而不是立即执行。只有当明确请求结果或执行操作时，计划才会执行。
*   **优化**：为了优化执行计划，Polars 利用惰性求值。基于可用的优化，例如谓词下推和投影下推，它重新排列和优化操作。与 pandas 相比，这可能导致更有效的计算和更好的性能。
*   我们也在 Jupyter notebook 中处理了相同的代码，文件名为 `context_demo2.ipynb`。
*   **惰性求值**：它防止中间结果被具体化，除非明确请求。这使用更少的内存，尤其是在处理大型数据集或复杂计算时。相比之下，pandas 会立即具体化中间结果，这可能导致更高的内存使用。
*   **并行性**：Polars 的惰性求值方法有助于操作执行的并行化。利用现代多核 CPU，它可以自动将计算并行化到多个线程或核心。与 pandas 相比，这可能导致更快的数据处理，尤其是在计算密集型任务中。

让我们查看一个惰性求值的示例，如以下示例程序所示：`Chap10_Example10.7.py`：

```python
import polars as mypl

print("Reading the iris.csv dataset and storing the contents in the variable mydf")

mydf = mypl.read_csv("iris.csv")

# Define a lazy computation plan

mylazy_plan = mydf.lazy().select([

mypl.col("sepal.length"),

mypl.col("petal.length"),

mypl.col("variety")

]).filter(mypl.col("sepal.length") > 5.0).sort("petal.length")

# Execute the computation plan and get the result

myresult = mylazy_plan.collect()

# Display the result

print(myresult)
```

下图显示了代码的输出：

![](img/10.6a.png)

图 10.6：描绘 Polars 中惰性求值使用的图片

注意：前面的代码在（程序名：`Chap10_Example10.7.py`）中有所介绍。

在这个示例中，我们将 `iris.csv` 数据集读入一个名为 `mydf` 的数据框。然后，我们通过在数据框上使用 `.lazy()` 方法定义了一个惰性计算计划。我们链接了多个操作，如 `select`、`filter` 和 `sort` 来形成计算计划。然而，该计划并未立即执行。为了执行计划并获取结果，我们在惰性计划上调用 `.collect()`。这触发了计算计划的执行，结果存储在 `myresult` 变量中。最后，我们显示结果。通过使用惰性 API，我们可以定义一个计算计划而不立即执行它。这允许 Polars 在需要时优化计划并高效地执行它。

现在，有一个关于前面的示例 `Chap10_Example10.6.py` 和当前示例产生相同输出的问题。需要注意的一个重要点是，当前示例使用了惰性求值和单独的计算计划，而前面的示例直接在数据框上执行操作。

注意：这是正确的，但流式处理也意味着 Polars 不是一次性处理数据，而是可以分批执行查询，从而允许你处理大于内存的数据集。此外，流式处理处于开发模式，因此它不是一个稳定的方法，并且并非 Polars 库中的所有函数/表达式/方法都可用。

在给定的代码 `Chap10_Example10.7.py` 中，如果我们按如下方式编写该行：

```python
myresult = mylazy_plan.collect(streaming=True)
```

那么，收集到的结果将以流式方式返回，允许在数据可用时进行实时处理或分析。总的来说，该代码以流式方式收集惰性执行计划的结果，从而实现数据的实时处理。

## 结论




在本章中，读者踏上了一段引人入胜的 Polars 探索之旅。Polars 是一个功能强大的 Python 数据操作库，我们揭示了其巨大的潜力和功能。从一开始，我们就着手区分 pandas 和 polars，重点介绍了 polars 所提供的独特优势和能力。接着，我们讨论了 polars 的数据类型，将其分为数值型、嵌套型、时间型和其他类型，为理解底层数据结构奠定了坚实的基础。随着章节的深入，读者深入了解了 polars 的核心数据结构，即 Series 和 DataFrame。掌握了这些知识，他们获得了有效处理数据所需的技能，为更高级的操作做好了准备。我们介绍了 polars 中上下文的概念，重点关注基本操作、选择和过滤技术，确保读者能够强大而高效地操作数据。分组聚合概念的揭示进一步增强了读者的数据处理能力，使他们能够利用 polars 进行数据聚合和汇总，这是数据分析的一个关键方面。表达式作为一个关键特性出现，使读者能够理解其在促进复杂数据转换中的重要性。最后，本章细致地揭示了 polars 中的惰性 API，展示了它如何显著提高数据操作的性能和资源利用率。

在下一章中，我们将探讨 polars 中表达式的概念以及 numpy 在 polars 中的集成。我们还将看到 pandas 和 polars 之间操作的全面比较，包括哪个更快、更好用。

## 要点回顾

*   Polars 是一个用 Rust 语言编写的高性能列式数据格式。

*   Polars 是一个较新的 Python 数据分析库，旨在比 Pandas 更快、更高效。

*   Polars 支持多种数据类型，包括数值型、嵌套型、时间型和其他数据类型。

*   Polars 使用上下文来管理操作的执行。上下文是一组一起执行的操作。

*   Polars 提供了多种上下文，例如 `select()` 上下文和 `groupby()` 上下文。`select()` 上下文用于从 DataFrame 中选择列。`filter()` 上下文用于从 DataFrame 中过滤行。`groupby()` 上下文用于按共同值对 DataFrame 中的行进行分组。

*   Polars 支持多种基本运算符，例如算术运算符、比较运算符和逻辑运算符。

## 问题

1.  pandas 和 polars 之间的主要区别是什么？

2.  polars 有哪些不同的数据类型？

3.  polars 如何将数据分类到数值型组中？

4.  polars 中嵌套型组的意义是什么？

5.  polars 数据类型中的时间型组指的是什么？

6.  polars 中的数据结构是如何组织的，特别是 Series 和 DataFrame？

7.  polars 中基本操作以及选择和过滤概念的基本原理是什么？

8.  polars 中的分组聚合概念是如何工作的？

9.  为什么表达式在 polars 数据操作中很重要？

10. Polars 中的惰性 API 概念是什么，它如何优化数据操作？

# 第 11 章 探索 Polars 中的表达式

## 引言

在上一章中，我们讨论了 pandas 和 polars 之间的差异，重点介绍了 polars 在处理大型数据集时增强的性能。我们探讨了 polars 独特的数据类型，包括数值型、嵌套型、时间型和其他类型，以及其基本数据结构，如 Series 和 DataFrame。我们阐明了 polars 中的上下文，重点关注基本操作、选择和过滤概念以及分组聚合功能。我们强调了表达式在 polars 中的重要性，并介绍了惰性 API 的概念，它通过将执行推迟到必要时来优化计算。在本章中，理解 polars 中表达式的概念变得至关重要，因为我们将探索基本运算符、列选择、函数、类型转换、字符串操作、聚合技术、缺失数据处理、折叠操作以及列表和数组的使用，同时还将研究 numpy 在 polars 中的集成。此外，我们还将对 pandas 和 polars 之间的操作进行全面比较，以强调每个框架在不同场景下的优势和局限性，从而为数据处理任务提供明智的决策依据。

## 结构

在本章中，我们将讨论以下主题：

*   polars 中表达式的概念

*   pandas 和 polars 之间的操作比较

## 目标

在本章结束时，读者将掌握 polars 中表达式的细微差别，以及基本运算符、列选择、函数、类型转换、字符串操作、聚合、缺失数据处理以及折叠、列表和数组的使用。我们还将介绍 numpy 在 polars 中的集成，为这两个强大的库之间架起一座桥梁。最后，读者将深入理解何时使用 polars 和 pandas 执行不同的操作，从而帮助他们在 Python 中处理数据时做出明智的选择。在本章结束时，读者将全面了解 polars、其数据操作能力及其独特功能，使他们能够在 Python 环境中自信而高效地处理数据。

## polars 中表达式的概念

在 Polars 中，表达式就像是告诉数据该做什么的指令。它们使得对数据执行各种不同的操作变得容易，例如将数字相加或更改其组织方式。因此，你无需编写冗长复杂的代码，而是可以使用表达式快速完成任务。

## 基本运算符

在 Polars 中，基本运算符可以与表达式结合使用，对数据执行数值和逻辑计算。请参考以下示例 `Chap11_Example11.1.py` 以理解基本运算符：

```python
import polars as mypl

print("Reading the iris.csv dataset and storing the contents in the variable mydf")

mydf = mypl.read_csv("iris.csv")

# numerical

mydf_numerical = mydf.select(

mypl.col("sepal.length"),

mypl.col("petal.length"),

(mypl.col("sepal.length") + 5).alias("sepal.length + 5"),

(mypl.col("sepal.length") - 5).alias("sepal.length - 5"),

(mypl.col("sepal.length") * mypl.col("petal.length")).alias("sepal.length * petal.length"),

(mypl.col("sepal.length") / mypl.col("petal.length")).alias("sepal.length / petal.length"),

)

print(mydf_numerical.head())

print('-'*50)

# logical

mydf_logical = mydf.select(

mypl.col("sepal.width"),

mypl.col("petal.width"),

(mypl.col("sepal.width") >3.2).alias("sepal.width_Greater"),

(mypl.col("petal.width") == 0.2).alias("petal.width_check"),

)

print(mydf_logical.head())
```

输出：

![](img/Figure_11.1a.jpg)

图 11.1 (a)：程序名称 `Chap11_Example11.1.py` 的输出

代码在下图中继续：

![](img/Figure_11.1b.jpg)

图 11.1 (b)：程序名称 `Chap11_Example11.1.py` 的第二部分输出

注意：前面的代码包含在（程序名称：`Chap11_Example11.1.py`）中。

在给定的代码示例中，通过使用加法（`+`）、减法（`-`）、乘法（`*`）和除法（`/`）等运算符执行数值运算。这些操作应用于 `sepal.length` 列，生成表示原始列经过相应数值运算修改后的新列。例如，`(mypl.col("sepal.length") + 5)` 将 `sepal.length` 列中的每个值加 5，并创建一个名为 `sepal.length + 5` 的新列。逻辑运算也与表达式结合使用。



在代码中，使用的逻辑运算符是大于（`>`）和等于（`==`）。这些运算符应用于 `sepal.width` 和 `petal.width` 列。结果是代表逻辑运算结果的新列。例如，`(mypl.col("sepal.width") > 3.2)` 创建了一个名为 `sepal.width_Greater` 的新列，其中包含布尔值，指示 `sepal.width` 列中每个对应的值是否大于 `3.2`。生成的数据框 `mydf_numerical` 和 `mydf_logical` 分别包含原始列以及由数值和逻辑运算产生的计算列。`head()` 方法用于显示每个数据框的前几行，从而一窥计算值。总体而言，该代码演示了如何在 Polars 中将基本运算符与表达式结合使用，对数据执行数值和逻辑计算，从而生成捕获修改后或评估后值的新列。

## 列选择

根据数据框的模式，可以从单个表达式中指定多个列，该表达式可以扩展为表达式列表，从而允许选择多个列。在下面的示例中，我们将探讨处理列选择的各种方法。请参考以下示例 `Chap11_Example11.2.py` 以更好地理解列选择：

```python
import polars as mypl
import polars.selectors as mysel

mydf = mypl.read_csv("iris.csv")

print("Case1: selection of all columns using '*' and all() method")

# M-1
print(mydf.select(mypl.col('*')).head())

# M-2
#print(mydf.select(mypl.all()).head()) # Just uncomment, run and view the output

print('-'*50)

print("Case2: Some columns can be excluded using exclude method")
print(mydf.select(mypl.col('*').exclude('sepal.length','petal.length')).head())

print('-'*50)

print("Case3: selection of column using polar data type")
print(mydf.select(mypl.col(mypl.Utf8).n_unique())) # will return the number of unique values in the column

print('-'*50)

print('Case4: selecting the float columns only')
print(mydf.select(mysel.float()))

print('-'*50)

print('Case5: selecting the non-float columns only')
print(mydf.select(~mysel.float()))
```

输出：

![](img/Figure_11.2a.jpg)

图 11.2 (a)：程序名称：`Chap11_Example11.2.py` 的输出

代码在下图中继续：

![](img/Figure_11.2b.jpg)

图 11.2 (b)：程序名称：`Chap11_Example11.2.py` 的输出

请参考下图以更好地理解输出：

![](img/Figure_11.2c.jpg)

图 11.2 (c)：程序名称：`Chap11_Example11.2.py` 的输出

注意：前面的代码在（程序名称：`Chap11_Example11.2.py`）中有所涵盖。

## 函数

Polars 表达式拥有大量内置函数，允许用户创建复杂的查询，而无需使用用户自定义函数。这里的函数太多，无法一一列举，但我们将介绍一些更受欢迎的用例。请参考以下示例 `Chap11_Example11.3.py` 以了解一些内置函数：

```python
import polars as mypl

mydf = mypl.read_csv("iris.csv")

print('Case1: Usage of try except block if trying to use the same column multiple times in the expression')
try:
    print(mydf.select(mypl.col('sepal.length')+2 , mypl.col('sepal.length')-2 ))
except Exception as mye:
    print("Exception...")
    print(mye)

print('-'*50)

print('Case2: Removing length word from sepal.length and petal.length columns only and exclude other columns and converting it into upper case using map_alias')
# The map_alias method is used in the provided code to modify the column names of the DataFrame mydf during the select operation.
print(mydf.select(mypl.col('*').exclude('variety','sepal.width','petal.width').map_alias(lambda c: c.rstrip("length").replace(".","").upper())))

print('Case3: Support of if else-condition in polars using when, then and otherwise syntax')
'''
The when clause contains the predicate,
and if it evaluates to true, the then expression is applied;
otherwise, the otherwise expression is applied.
Also, .lit function is used to create a literal value which will be used as
the results of the conditional expression within the when and otherwise clauses.
'''
mydf_conditional = mydf.select(
    mypl.col("sepal.length"),
    mypl.when(mypl.col("sepal.length") > 4.7)
    .then(mypl.lit(True))
    .otherwise(mypl.lit(False))
    .alias("Condition_Check_Sepal_Length"),
)
print(mydf_conditional.head())
```

输出：

![](img/Figure_11.3a.jpg)

图 11.3：程序名称：`Chap11_Example11.3.py` 的输出

注意：前面的代码在（程序名称：`Chap11_Example11.3.py`）中有所涵盖。

## 类型转换

Polars 中的 `cast()` 方法用于将列的底层数据类型转换为新的数据类型。Polars 依赖 Arrow 来管理内存中的数据，并利用 Rust 实现中的计算内核来执行转换。使用 `cast()` 方法时，有一个 `strict` 参数，它决定了 Polars 在遇到无法从源数据类型转换为目标数据类型的值时的行为。默认情况下，`strict=True`，这意味着 Polars 将抛出一个错误，并提供无法转换的值的详细信息。或者，如果 `strict=False`，任何无法转换的值将被静默地转换为 null。请参考以下示例 `Chap11_Example11.4.py` 以了解 `cast()` 方法的概念：

```python
import polars as mypl

mydf = mypl.DataFrame(
    {
        "myint_col":[10,0,12,-11,14],
        "mybigint_col":[10010000,5,30030000,40040000,11],
        "myfloat_col":[12.0,15.0,18.0,21.0,24.0],
        "myfloat_decimal":[12.11,15.22,18.33,21.44,24.55],
        "myfloat_string":["12.11","15.22","18.33","21.44","24.55"],
        "mydate_string": [
            "2023-11-01",
            "2023-11-02",
            "2023-11-03",
            "2023-11-04",
            "2023-11-05",
        ]
    }
)

print(mydf)
print('-'*50)

print('Case1: Casting operations between integer and float')
print(mydf.select(
    mypl.col("myint_col").cast(mypl.Float32).alias("myint_as_floats"),
    mypl.col("myfloat_decimal").cast(mypl.Int32).alias("myfloat_decimal_as_integers"),
))

print('-'*50)

print('Case2: Checking whether it can be casted to a smaller data type or not')
try:
    print(mydf.select(mypl.col("mybigint_col").cast(mypl.Int16)))
except Exception as mye:
    print(mye)

print('-'*50)

print('Case3: Checking whether it can be casted to a smaller data type or not by making strict parameter to false')
print(mydf.select(mypl.col("mybigint_col").cast(mypl.Int16, strict=False))) # The overflowing values will be assigned to null

print('-'*50)

print('Case4: Casting numerical data types to string and vice-versa')
print(mydf.select(
    mypl.col("myfloat_string").cast(mypl.Float64),
    mypl.col("myfloat_col").cast(mypl.Utf8)
))

print('-'*50)

print('Case5: Casting integer values to boolean')
print(mydf.select(
    mypl.col("myint_col").cast(mypl.Boolean)
))

print('-'*50)

print('Case6: Convert string values to date')
print(mydf.select(
    mypl.col("mydate_string").str.to_datetime("%Y-%m-%d")
))
```

输出：

![](img/Figure_11.4a.jpg)

图 11.4 (a)：程序名称：`Chap11_Example11.4.py` 的输出

代码在下图中提及：

![](img/Figure_11.4b.jpg)

图 11.4 (b)：程序名称：`Chap11_Example11.4.py` 的输出

请参考下图以更好地理解输出：

![](img/Figure_11.4c.jpg)

图 11.4 (c)：程序名称：`Chap11_Example11.4.py` 的输出

注意：前面的代码在（程序名称：`Chap11_Example11.4.py`）中有所涵盖。

## 字符串



为了优化字符串处理并克服因内存大小不可预测而导致的效率低下问题，Polars 采用了 Arrow 作为其后端。借助 Arrow，所有字符串都存储在一个连续的内存块中。这种方法确保了 CPU 对字符串的遍历是缓存优化且可预测的，减少了访问随机内存位置的需求。要访问具有 `Utf8` 数据类型的列的 `str` 命名空间，用户可以使用 `.str` 属性。请观察以下示例 `Chap11_Example11.5.py` 以了解 polars 中的字符串：

```python
import polars as mypl

mydf = mypl.DataFrame({"Random_Data": ["Mango", "Pear and Fear", "Bana$na", None, 'ab 12 cd','34 efgh 56']})

print('Case1: Checking of data ')

print(mydf.select(

mypl.col("Random_Data"),

mypl.col("Random_Data").str.contains("Man|na").alias("Myregex"),

mypl.col("Random_Data").str.contains("Bana$", literal=True).alias("Myliteral"),

mypl.col("Random_Data").str.starts_with("Bana").alias("Mystarts_with"),

mypl.col("Random_Data").str.ends_with("Fear").alias("Myends_with")))

# The literal=True parameter ensures that the search is done as a literal string instead of a regular expression.

print('-'*50)

print('Case2: Extracting the characters')

print(mydf.select(

mypl.col("Random_Data").str.extract_all(r"([^\d\s]+)").alias("extracted_chars"),

))
```

输出：

![](img/Figure_11.5a.jpg)

图 11.5：程序名称为 `Chap11_Example11.5.py` 的输出

注意：前面的代码在（程序名称：`Chap11_Example11.5.py`）中有介绍。

除了前面提到的示例，Polars 还提供了一系列其他字符串操作方法，用于格式化、修剪、分割等任务。要发现这些额外的方法，你可以参考你首选的编程语言的 polars API 文档。

## 聚合

观察以下代码片段 `Chap11_Example11.6.py` 以了解 polars 中的聚合概念：

```python
import polars as mypl

dtypes = {

"first_name": mypl.Categorical,

"gender": mypl.Categorical,

"type": mypl.Categorical,

"district": mypl.Categorical

}

mydataset = mypl.read_csv("election_data.csv", dtypes=dtypes).with_columns(

mypl.col("birthday").str.to_date(strict=False)

)

print(mydataset)

print('-'*50)

mydf = (

mydataset.lazy()

.groupby("last_name")

.agg(

mypl.count(),

mypl.col("gender"),

mypl.first("first_name"),

)

.sort("count", descending=True)

.limit(5)

)

print(mydf.collect())
```

输出：

![](img/Figure_11.6a.jpg)

图 11.6：程序名称为 `Chap11_Example11.6.py` 的输出

注意：前面的代码在（程序名称：`Chap11_Example11.6.py`）中有介绍。

代码解释如下：

*   首先，代码将 polars 库导入为 `mypl`，并使用 `dtypes` 字典定义了数据集中各列的数据类型。

*   然后，它使用 `read_csv` 方法读取一个名为 `election_data.csv` 的 CSV 文件，并将其赋值给变量 `mydataset`。`dtypes` 参数用于指定数据集中每列的数据类型。

*   代码使用 `str.to_date(strict=False)` 方法将 `mydataset` 中的 `birthday` 列从字符串转换为日期格式，并将其作为新列添加到 `mydataset` 中。

*   将 `mydataset` 打印到控制台。

*   通过对 `mydataset` 执行一系列操作，创建了一个名为 `mydf` 的新数据框。这些操作包括按 `last_name` 列对数据进行分组、聚合行数、选择 `gender` 列以及选择 `first_name` 列的首次出现。

*   生成的 `mydf` 数据框按 `count` 列降序排序，并限制为前五行。

*   使用 `collect()` 方法将 `mydf` 数据框打印到控制台。

总之，该代码读取一个 CSV 文件，使用 polars 库对数据集执行操作，并输出结果。

注意：我们甚至可以使用聚合来执行条件、过滤和排序概念，这部分内容留待你探索。

## 缺失数据

数据框（或序列）中的列由遵循 Apache Arrow 格式的 Arrow 数组或 Arrow 数组集合组成。在 Arrow 和 Polars 中，缺失数据用空值表示，这适用于所有数据类型，包括数值。

此外，Polars 允许浮点数列中存在 `NotaNumber` 或 `NaN` 值。这些 `NaN` 值被视为浮点数据，而非缺失数据。Python 中的缺失值可以用 `None` 值手动定义。请参考以下示例 `Chap11_Example11.7.py` 以了解如何处理缺失数据：

```python
import polars as mypl

mydf = mypl.DataFrame({"values":[11,None,0,False,None,12]})

print('Case1: Displaying the dataframe object')

print(mydf)

print('-'*50)

print('Case2:First piece of metadata')

mydf_null_count = mydf.null_count() # display of number of rows with null values in the columns

print(mydf_null_count)

print('-'*50)

print('Case3:validity bitmap used by is_null method indicating whether each data value is null or not')

print(mydf.select(

mypl.col("values").is_null()

))

print('-'*50)

print('Case4:Filling the missing data with a specified literal value using mypl.lit] using fill_null method')

print(mydf.select(

mypl.col("values").fill_null(mypl.lit(3))

))

print('-'*50)

print('Case5:Filling the missing data with a strategy by setting it as backward here using fill_null method')

print(mydf.select(

mypl.col("values").fill_null(strategy='backward')

))

print('-'*50)

print('Case6:Filling the missing data with an expression using fill_null method')

print(mydf.select(

mypl.col("values").fill_null(mypl.mean("values")) # (11+0+0(False)+12/4)

))

print('-'*50)

print('Case7:Filling the missing data with an interpolation using interpolate function')

print(mydf.select(

mypl.col("values").interpolate())

)
```

输出：

![](img/Figure_11.7a.jpg)

图 11.7 (a)：程序名称为 `Chap11_Example11.7.py` 的输出

代码在下图中继续：

![](img/Figure_11.7b.jpg)

图 11.7 (b)：程序名称为 `Chap11_Example11.7.py` 的输出

请参考下图以更好地理解代码：

![](img/Figure_11.7c.jpg)

图 11.7 (c)：程序名称为 `Chap11_Example11.7.py` 的输出

注意：前面的代码在（程序名称：`Chap11_Example11.7.py`）中有介绍。

## 折叠

Polars 提供了诸如 `sum`、`min`、`mean` 等表达式和方法，用于执行水平聚合。然而，在需要更复杂聚合的情况下，Polars 提供的默认方法可能不够用。这时折叠就派上用场了。折叠表达式在列上操作，提供最高速度和高效的数据布局利用。它通常以向量化方式执行，进一步提升性能。请参考以下示例 `Chap11_Example11.8.py` 以了解 polars 中的折叠概念：

```python
import polars as mypl

mydf = mypl.DataFrame(

{

"list1": [4,5,6],

"list2": [10, 100, 1000],

}

)

print('Case1: Manual multiplication')

'''

- acc=mypl.lit(1) : This sets the initial value of the accumulator ( acc ) to 1\. The accumulator is used to keep track of the intermediate result during the fold operation.

- function=lambda acc, y: acc * y : This defines the function to be applied during the fold operation. In this case, it is a lambda function that multiplies the accumulator ( acc ) with each element ( y ) in the expression.

- exprs=mypl.all() : This specifies that the fold operation should be applied to all columns in the DataFrame.

The result of the fold operation is then selected using mydf.select() .

'''

print(mydf.select(

mypl.fold(acc=mypl.lit(1), function=lambda acc, y: acc * y, exprs=mypl.all())

.alias("mymul")

))

print('-'*50)

print('Case2:Filtering all rows where each column value is > 5')

print(mydf.filter(

mypl.fold(

acc=mypl.lit(True),

function=lambda acc, x: acc & x,

exprs=mypl.all() > 5,

)
```




## 列表与数组

Polars 对列表列提供了一流的支持，即每一行都是一个长度可变的同质元素列表的列。Polars 还提供了一种 Array 数据类型，类似于 numpy 的 ndarray 对象，其中每一行的长度是相同的。请参考以下示例 `Chap11_Example11.9.py` 来理解 Polars 中的列表和数组概念：

```python
import polars as mypl

print("Creating a list of individual scores made by 5 batsman in 6 innings")

mydf = mypl.DataFrame(
    {
        "batsman": ["Batsman " + str(x) for x in range(5)],
        "runs": [
            "12 45 78 100 156 38",
            "18 116 101 12 70 40",
            "0 35 16 6 12 10",
            "57 15 7 8 10 24",
            "14 16 22 24 45 103",
        ],
    }
)

print(mydf)
print('-'*50)

print('Case1: Creating a list column')
print(mydf.with_columns(mypl.col("runs").str.split(" ")))
print('-'*50)

print('Case2: Performing operations on list columns')
print(mydf.with_columns(mypl.col("runs").str.split(" ")).with_columns(
    mypl.col("runs").list.head(2).alias("MyTop2"),
    mypl.col("runs").list.slice(-2, 2).alias("Mybottom_2"),)) # tail(2) can also be used
print('-'*50)

print('Case4: Computing the Rank of each batsman based on total number of runs')
mydf = mydf.with_columns(
    mypl.col("runs")
    .str.split(" ")
    .list.eval(mypl.element().cast(mypl.Int8, strict=False))
    .list.sum()
    .alias("Total"),
)

# Compute the rank of each batsman based on total number of runs
print(mydf.with_columns(mypl.col("Total").rank(method="dense").alias("Rank")))

print("Case5: Array data type contains same number of elements per row")
print(mypl.DataFrame(
    [
        mypl.Series("MyArr1", [[11, 31], [12, 15]]),
        mypl.Series("MyArr2", [[11, 17, 31], [81, 11, 10]]),
    ],
    schema={
        "MyArr1": mypl.Array(inner=mypl.Int8, width=2),
        "MyArr2": mypl.Array(inner=mypl.Int8, width=3),
    },
))
```

输出：

![](img/Figure_11.9a.jpg)

图 11.9 (a)：程序名称 `Chap11_Example11.9.py` 的输出

输出在下图中继续：

![](img/Figure_11.9b.jpg)

图 11.9 (b)：程序名称 `Chap11_Example11.9.py` 的输出

请参考以下示例以更好地理解代码输出：

![](img/Figure_11.9c.jpg)

图 11.9 (c)：程序名称 `Chap11_Example11.9.py` 的输出

注意：前面的代码包含在（程序名称：`Chap11_Example11.9.py`）中。

## 在 Polars 中使用 NumPy

Polars 支持 NumPy ufuncs（在链接中提供：[`numpy.org/doc/stable/reference/ufuncs.html#available-ufuncs`](https://numpy.org/doc/stable/reference/ufuncs.html#available-ufuncs)），这意味着如果 Polars 没有提供某个函数，我们可以使用 NumPy，并仍然通过 NumPy API 享受快速的列式操作。请参考以下示例 `Chap11_Example11.10.py` 来了解 NumPy 概念在 Polars 中的用法：

```python
import polars as mypl
import numpy as mynp

mydf = mypl.DataFrame({"mynum1": [2, 4, 6], "mynum2": [1, 3, 5]})

# Element-wise functions
print(mydf.select(
    mynp.exp(mypl.col("mynum1")).alias("_exp1"),
    mynp.exp(mypl.col("mynum2")).alias("_exp2")
))
print('-'*50)

print(mydf.select(
    mynp.sin(mypl.col("mynum1")).alias("_sin1"),
    mynp.sin(mypl.col("mynum2")).alias("_sin2")
))
print("-"*50)

# # Vectorized function
print(mydf.select(
    mynp.degrees(mypl.col("mynum1")).alias("_degrees1"),
    mynp.degrees(mypl.col("mynum2")).alias("_degrees2")
))

# We can even perform aggregate functions like sim, min, max, mean, median
```

输出：

![](img/Figure_11.10a.jpg)

图 11.10：程序名称 `Chap11_Example11.10.py` 的输出

注意：前面的代码包含在（程序名称：`Chap11_Example11.10.py`）中。

## Pandas 与 Polars 的操作比较

Pandas 与 Polars 的操作比较在示例 `Chap11_Example11.11.py` 中进行了说明。上述代码包含 11 个 Pandas 与 Polars 的比较案例，以及读取特定 CSV 文件所花费的时间。由于代码较长，本书未收录，但已提供在代码包中。`Chap11_Example11.11.py` 的输出在文本文件 `Output_Chap11_Example11.11.txt` 中提供。

注意：前面的代码包含在（程序名称：`Chap11_Example11.11.py`）中。

通过观察输出，可以解释为 Pandas 读取 CSV 文件所花费的时间比 Polars 更多，从而表明 Polars 的性能优于 Pandas。执行时间可能在每次运行迭代时发生变化，但 Polars 执行所需的时间会更少。

## 结论

在本章中，读者深入探讨了 Polars 中表达式的复杂性，涵盖了广泛的主题，包括基本运算符、列选择、函数、类型转换、字符串操作、聚合以及处理缺失数据。将 NumPy 集成到 Polars 中扩展了其功能，促进了这些强大库之间的无缝交互。通过与 Pandas 的比较，读者获得了更深入的理解，从而在使用 Python 数据时能够做出明智的决策。随着本章的结束，读者掌握了对 Polars、其数据操作能力以及独特功能的全面理解。

在接下来的章节中，我们将探索 Seaborn，这是数据可视化任务中必不可少的工具。它能够以最少的代码生成信息丰富的图表，满足了有效探索和传达复杂数据集洞察的需求。与 Matplotlib 相比，Seaborn 更高级的接口简化了复杂统计图表的创建。Seaborn 提供了多种图表类型，如核密度估计图、小提琴图、折线图、散点图、联合图和分面网格，满足了数据分析的不同方面。

## 要点回顾

*   Polars 表达式用于表示数据转换。表达式可用于选择列、过滤数据、执行聚合等。

*   Polars 表达式可用于从数据框中选择列。可以通过名称或位置选择列。

*   Polars 表达式可用于对数据执行聚合。聚合可用于计算汇总统计信息，例如均值、中位数和众数。

*   fold 表达式在列上操作，提供最高速度和高效的数据布局利用。

*   需要深入理解 Pandas 和 Polars 在数据操作操作上的异同，以帮助在 Python 中处理数据时做出明智的决策。

*   当速度和内存使用至关重要时，Polars 是数据分析任务的良好选择。对于熟悉 Pandas 的用户来说，它也是一个不错的选择，因为其 API 类似。然而，Polars 仍在开发中，因此可能尚未具备 Pandas 的所有功能。

## 问题

1.  Polars 中表达式的关键组成部分是什么，包括基本运算符、列选择和函数？

2.  在 Polars 数据操作的上下文中，如何使用类型转换？

3.  Polars 如何处理字符串操作和数据聚合？

4.  Polars 采用哪些策略来处理缺失数据？

5.  在 Polars 数据操作中，如何使用 fold、列表和数组？

6.  如何将 NumPy 集成到 Polars 中，以及它在库中的应用是什么？




# 第 12 章 探索 Python 数据科学中的 Seaborn 库

## 简介

在本章中，我们将学习如何使用`pip`命令安装`scipy`，即`pip install seaborn`。我们将在 Python 脚本中使用`import seaborn as mysns`导入并使用`seaborn`。在使用`seaborn`之前，需要安装以下库：

*   Python 版本 3.6 或更高。
*   Numpy 版本 >= 1.13.3。我们使用的版本是：1.25.0。
*   Scipy 版本 >= 1.0.1。我们使用的版本是 1.11.1。
*   Matplotlib 版本 >= 2.1.2。我们使用的版本是 3.7.1。
*   Pandas 版本 >= 0.22.0。我们使用的版本是 2.1.0。

我们使用的`seaborn`版本是 0.12.2。

**注意：** 请注意，本章将包含多个带有彩色图像的示例代码。由于本书是平装版，请务必同时参考图像包，以便读者在阅读代码后可以轻松查看任何想要查看的图像。此外，将会有许多使用不同颜色的示例，这些颜色是原色和二次色的组合，很难在每个图表上用图例解释。因此，希望读者能同时打开图像包以查看输出。

## 结构

在本章中，我们将讨论以下主题：

*   需要了解的一些基本统计术语
*   Seaborn 内置数据集
*   Seaborn 中的绘图样式
*   Seaborn 中的调色板概念
*   Seaborn 中的热力图
*   Seaborn 中的箱线图

## 目标

在本章结束时，读者将学习一些基本统计术语的概念，例如定量和定性变量、均值及其在数据分析中的意义。他们将理解代表数值测量（定量）的变量与代表类别或标签（定性）的变量之间的区别。读者还将熟悉`seaborn`中可用的各种内置数据集，获得用于数据可视化和分析的真实世界数据集的实践接触。此外，读者将理解`seaborn`中绘图样式的原理，学习如何自定义绘图的美学以获得更好的呈现和解释。`seaborn`中的调色板概念，包括定性、顺序和发散调色板，将被涵盖，使读者能够为不同类型的数据和可视化选择合适的配色方案。最后，读者将掌握使用`seaborn`中的箱线图创建各种高级绘图以描述数据分布的技能。

## 需要了解的一些基本统计术语

了解一些基本的统计术语非常重要。以下是一些基本的统计术语，为理解统计方法和解释结果提供了坚实的基础。让我们来看一下。

### 定量变量

这些变量是表示计数或测量的数值，例如，重量、百分比等。这些变量有两种类型，即离散变量和连续变量。离散变量始终是数值型的，并且在任何两个值之间具有有限数量的值。另一方面，连续变量是数值型变量，在任何两个值之间具有无限数量的值。

### 定性变量

这些变量包含有限数量的类别，并根据某些特征将它们放置到不同的类别中。

根据变量的数量，统计数据分为单变量和双变量。单变量数据仅包含一个变量，我们一次只关注一个变量，而双变量数据涉及两个不同的变量，用于研究它们之间的关系。

## Seaborn 内置数据集

`seaborn`有内置数据集，当安装`seaborn`时，这些数据集会作为`pandas`数据框加载。请参考代码`Chap12_Example12.1.py`以更好地理解：

```python
import seaborn as mysns

print(mysns.get_dataset_names())
```

输出：

```
['anagrams', 'anscombe', 'attention', 'brain_networks', 'car_crashes', 'diamonds', 'dots', 'dowjones', 'exercise', 'flights', 'fmri', 'geyser', 'glue', 'healthexp', 'iris', 'mpg', 'penguins', 'planets', 'seaice', 'taxis', 'tips', 'titanic']
```

**注意：** 前面的代码在（程序名：`Chap12_Example12.1.py`）中涵盖。

每当需要从`seaborn`库加载内置数据集时，我们将使用函数`load_dataset()`。

`load_dataset`的语法如下：

```
load_dataset(name, cache=True, data_home=None, **kws)
```

其中每个参数描述如下：

*   `name`：指定要加载的数据集的名称。
*   `data_home`：定义用于存储或读取数据集的自定义目录路径。
*   `cache`：确定是否将数据集缓存在本地以便将来更快地访问（默认通常为`True`）。
*   `**kws`：允许用于数据集特定选项或配置的其他关键字参数。

## Seaborn 中的绘图样式

`seaborn`将`matplotlib`参数分为两个独立的组。第一组是美学绘图样式，第二组是绘图各种元素的缩放。

第一组用于自定义外观，绘图样式可用于通过使用函数`set_style()`和`axes_style()`来更改背景绘图颜色、刻度标记颜色、标签颜色、字体类型、文本颜色等。

请参考以下示例`Chap12_Example12.2.py`了解第一组：

```python
import seaborn as mysns

import matplotlib.pyplot as myplt

# print(help(mysns.load_dataset))

# axes_style()返回一个包含当前 seaborn 绘图样式设置的 rc 参数字典。这里，seaborn 中的 rc 参数是通过调整 matplotlib 的运行时配置选项来控制绘图外观和样式的设置。

print(mysns.axes_style())

'''

使用 set_style()设置绘图主题，默认主题为 darkgrid。其他可用主题有 Whitegrid、Dark、White 和 Ticks：

'''

print('-'*50)

mysns_dset = mysns.load_dataset('geyser') # EG2_T1

print(mysns_dset.head())# EG2_T2

mysns.set_style(style='ticks',rc={'axes.edgecolor': 'r','text.color': 'g','xtick.color': 'b','ytick.color': 'y'})# EG2_T3

mysns.scatterplot(x = 'duration',y ='waiting',data=mysns_dset)# EG2_T4

myplt.title('Selecting Ticks theme')# EG2_T5

myplt.show()# EG2_T6
```

输出：

```
{'axes.facecolor': 'white', 'axes.edgecolor': 'black', 'axes.grid': False, 'axes.axisbelow': 'line', 'axes.labelcolor': 'black', 'figure.facecolor': 'white', 'grid.color': '#b0b0b0', 'grid.linestyle': '-', 'text.color': 'black', 'xtick.color': 'black', 'ytick.color': 'black', 'xtick.direction': 'out', 'ytick.direction': 'out', 'lines.solid_capstyle': <CapStyle.projecting: 'projecting'>, 'patch.edgecolor': 'black', 'patch.force_edgecolor': False, 'image.cmap': 'viridis', 'font.family': ['sans-serif'], 'font.sans-serif': ['DejaVu Sans', 'Bitstream Vera Sans', 'Computer Modern Sans Serif', 'Lucida Grande', 'Verdana', 'Geneva', 'Lucid', 'Arial', 'Helvetica', 'Avant Garde', 'sans-serif'], 'xtick.bottom': True, 'xtick.top': False, 'ytick.left': True, 'ytick.right': False, 'axes.spines.left': True, 'axes.spines.bottom': True, 'axes.spines.right': True, 'axes.spines.top': True}
```




持续时间 等待时间 类型

0 3.600 79 长

1 1.800 54 短

2 3.333 74 长

3 2.283 62 短

4 4.533 85 长

请参考下图以获得更好的理解：

![](img/Fig12_1.jpg)

图 12.1：`geyser` 数据集的持续时间与等待时间输出图

注意：前面的代码包含在（程序名：`Chap12_Example12.2.py`）中。

现在，我们将查看我们正在执行的代码解释：

*   在 `EG2_T1` 中，我们首先使用 `seaborn` 库的 `load_dataset` 函数加载一个名为 `geyser` 的数据集，并将其赋值给变量 `mysns_dset`。

*   在 `EG2_T2` 中，使用 `head` 函数查看数据集的前几行。

*   在 `EG2_T3` 中，使用 `Seaborn` 库的 `set_style` 函数将绘图样式设置为 `ticks`。它还使用 `rc` 参数自定义绘图各种元素的颜色。

*   在 `EG2_T4` 中，使用 `Seaborn` 库的 `scatterplot` 函数创建散点图。它指定 `duration` 列作为 x 轴，`waiting` 列作为 y 轴，并使用 `mysns_dset` 数据集作为数据源。

*   在 `EG2_T5` 中，使用 `matplotlib` 库的 `title` 函数为绘图添加标题，并指定标题为 `Selecting Ticks theme`。

*   在 `EG2_T6` 中，使用 `matplotlib` 库的 `show` 函数显示绘图。

我们将在本章后续示例中介绍所有主题。

第二组将用于缩放绘图元素，例如通过使用 `set_context()` 和 `plotting_context()` 等函数来更改线宽、文本大小、标签等。

`Seaborn` 中的默认上下文是 `notebook` 样式，可以根据我们的需要进行修改。`Seaborn` 提供四种预设上下文，用于确定绘图大小，并使我们能够根据其呈现方式定制绘图。这些按相对大小排列的预设上下文包括 `paper`、`notebook`、`talk` 和 `poster`。要修改绘图组件的大小，例如标签、刻度、标记、线宽等，我们可以使用 `plotting_context()` 和 `set_context()` 函数。这两个函数接受相同的参数。

`plotting_context()` 函数生成一个包含与各种绘图元素相关的 `rc` 参数的字典，包括标签、刻度和标记的大小。此函数输出一个对象，该对象可以在语句中使用以临时修改上下文参数。当需要设置绘图上下文参数时，使用 `set_context()` 函数。让我们观察代码 `Chap12_Example12.3.py` 以探索上述函数：

```python
import seaborn as mysns

import matplotlib.pyplot as myplt

print(mysns.plotting_context())

mysns_dset = mysns.load_dataset('planets') # EG3_P1

mysns.set_context(context='poster',rc={'axes.labelsize': 10.0,'axes.titlesize': 15.0,'grid.linewidth': 3.0})# EG3_P2

mysns.scatterplot(x='mass',y='distance',data=mysns_dset)# EG3_P3

myplt.title('poster context')# EG3_P4

myplt.show()# EG3_P5
```

输出：

```
{'font.size': 10.0, 'axes.labelsize': 'medium', 'axes.titlesize': 'large', 'xtick.labelsize': 'medium', 'ytick.labelsize': 'medium', 'legend.fontsize': 'medium', 'legend.title_fontsize': None, 'axes.linewidth': 0.8, 'grid.linewidth': 0.8, 'lines.linewidth': 1.5, 'lines.markersize': 6.0, 'patch.linewidth': 1.0, 'xtick.major.width': 0.8, 'ytick.major.width': 0.8, 'xtick.minor.width': 0.6, 'ytick.minor.width': 0.6, 'xtick.major.size': 3.5, 'ytick.major.size': 3.5, 'xtick.minor.size': 2.0, 'ytick.minor.size': 2.0}
```

请参考下图以获得更好的理解：

![](img/Fig12_2.png)

图 12.2：使用 `poster` 上下文的 `planets` 数据集的质量与距离图

注意：前面的代码包含在（程序名：`Chap12_Example12.3.py`）中。

样式和上下文参数可以使用 `set()` 函数一步设置，请参考以下代码 `Chap12_Example12.4.py`：

```python
import seaborn as mysns

import matplotlib.pyplot as myplt

mysns_dset = mysns.load_dataset('planets')

mysns.set(style='white',context='talk',rc={'axes.edgecolor': 'g','axes.titlesize': 10.0})

mysns.scatterplot(x='mass',y='distance',data=mysns_dset)

myplt.title('talk context')

myplt.show()
```

输出：

![](img/Fig12_3.jpg)

图 12.3：使用 `talk` 上下文的 `planets` 数据集的质量与距离图

注意：前面的代码包含在（程序名：`Chap12_Example12.4.py`）中。

如果不传递任何参数，可以调用 `set()` 函数切换到默认的 `seaborn` 设置（`font='sans-serif'`、`font_scale=1`、`context='notebook'`、`style='darkgrid'`、`palette='deep'`、`color_codes=True`）。

一个绘图有四个脊线（绘图边框），默认情况下可以使用 `despine()` 函数从绘图中移除顶部和右侧脊线，如以下代码 `Chap12_Example12.5.py` 所示：

```python
import seaborn as mysns

import matplotlib.pyplot as myplt

mysns_dset = mysns.load_dataset('planets')

mysns.set(style='ticks')

mysns.scatterplot(x='mass',y='distance',data=mysns_dset)

mysns.despine()

myplt.title('Only Left and Bottom spine')

myplt.show()
```

输出：

![](img/Fig12_4.jpg)

图 12.4：使用 `despine()` 函数的 `planets` 数据集的质量与距离图

注意：前面的代码包含在（程序名：`Chap12_Example12.5.py`）中。

## Seaborn 中的调色板概念

让我们探讨一下任何读者在探索上述概念之前都应该知道的一些基本术语。计算机图形学中可用的颜色集合称为调色板。颜色空间内的纯色集合，即红色、绿色、蓝色、橙色、紫色和黄色，被称为色相 (H)。描述图像颜色强度的颜色强度或弱度称为饱和度 (S)。颜色饱和度可以从零（灰色）到 100%（明亮）变化。如果亮度为零，则颜色为黑色，明度 (L) 为 0%。如果亮度最大，则颜色为白色，明度为 100%。对于 50% 的明度，颜色呈现正常。给定的颜色通过 HSL 颜色模型根据色相、饱和度和明度分量来定义。

我们可以借助 `color_palette()` 函数为绘图提供颜色并为其增添更多美学价值，因为该函数将返回调色板中定义的颜色列表（RGB 元组）。

请参考以下语法并观察代码 `Chap12_Example12.6.py` 以了解其适用性用法：

```
color_palette(palette=None, n_colors=None, desat=None, as_cmap=False)
```

```python
import seaborn as mysns

import matplotlib.pyplot as myplt

# print(help(mysns.color_palette))

mycolor_palette = mysns.color_palette()

print(mycolor_palette)

# 这行代码调用 seaborn 中的 color_palette 函数，参数为 desat=0，
# 以创建一个无饱和度的调色板。然后，palplot 函数显示调色板。
# 这将水平绘制颜色数组。
mysns.palplot(mysns.color_palette(desat=0))

myplt.show()
```

输出：

```
[(0.12156862745098039, 0.4666666666666667, 0.7058823529411765), (1.0, 0.4980392156862745, 0.054901960784313725), (0.17254901960784313, 0.6274509803921569, 0.17254901960784313), (0.8392156862745098, 0.15294117647058825, 0.1568627450980392), (0.5803921568627451, 0.403921568627451, 0.7411764705882353), (0.5490196078431373, 0.33725490196078434, 0.29411764705882354), (0.8901960784313725, 0.4666666666666667, 0.7607843137254902), (0.4980392156862745, 0.4980392156862745, 0.4980392156862745), (0.7372549019607844, 0.7411764705882353, 0.13333333333333333), (0.09019607843137255, 0.7450980392156863, 0.8117647058823529)]
```

下图描绘了输出：

![](img/Fig12_5.jpg)

图 12.5：当 `desat` 设置为值 0 时的输出描绘

注意：前面的代码包含在（程序名：`Chap12_Example12.6.py`）中。

现在我们将讨论用于数据可视化的调色板类型。

### 定性调色板




我们将使用定性调色板来展示类别之间没有特定顺序的分类数据。所需的色彩数量可以通过向 `n_colors` 参数传递一个值来指定，如以下代码 `Chap12_Example12.7.py` 所示：

```python
import seaborn as mysns
import matplotlib.pyplot as myplt

mycolor_palette = mysns.color_palette(n_colors=6)
print(mycolor_palette)

# 此行将默认绘制 6 种颜色。
mysns.palplot(mycolor_palette)
myplt.show()
```

输出：

```
[(0.12156862745098039, 0.4666666666666667, 0.7058823529411765), (1.0, 0.4980392156862745, 0.054901960784313725), (0.17254901960784313, 0.6274509803921569, 0.17254901960784313), (0.8392156862745098, 0.15294117647058825, 0.1568627450980392), (0.5803921568627451, 0.403921568627451, 0.7411764705882353), (0.5490196078431373, 0.33725490196078434, 0.29411764705882354)]
```

请参考下图以获得更好的理解：

![](img/Fig12_6.jpg)

图 12.6：定性调色板输出的描绘

注意：前面的代码在（程序名：`Chap12_Example12.7.py`）中有所涵盖。

给定的代码将 `seaborn` 库导入为 `mysns`，将 `matplotlib.pyplot` 库导入为 `myplt`。然后，它使用 Seaborn 的 `color_palette` 函数生成一个调色板，指定其应包含六种颜色。接着打印该调色板。代码继续使用 seaborn 的 `palplot` 函数绘制调色板，该函数显示调色板中的颜色。最后，使用 `matplotlib.pyplot` 库的 `show` 函数显示绘图。

在定性调色板中，有 `hsl` 和 `husl` 颜色模型，请参考以下代码 `Chap12_Example12.8.py`：

```python
import seaborn as mysns
import matplotlib.pyplot as myplt

# hls_palette() 中默认 n_colors=6
# 生成一个在 HLS（色相、亮度、饱和度）色相空间中颜色均匀分布的调色板。
# 参数 h、l 和 s 的值应在 0 到 1 之间。
mysns.palplot(mysns.hls_palette(h=0.5, l=0.3, s=0.5))
myplt.show()
```

输出：

![](img/Fig12_7.jpg)

图 12.7：使用 `hls_palette()` 函数的输出描绘

注意：前面的代码在（程序名：`Chap12_Example12.8.py`）中有所涵盖。

接下来，我们将查看 HSL 颜色空间的另一种方法。请参考以下示例 `Chap12_Example12.9.py`：

```python
import seaborn as mysns
import matplotlib.pyplot as myplt

# husl_palette() 中默认 n_colors=6
# 生成一个在 HUSL（色相、饱和度、亮度）色相空间中颜色均匀分布的调色板。
# 参数 h、l 和 s 的值应在 0 到 1 之间。
mysns.palplot(mysns.husl_palette(s=0.5, l=0.5))
myplt.show()
```

输出：

![](img/Fig12_8.jpg)

图 12.8：使用 `husl_palette()` 函数的输出描绘

注意：前面的代码在（程序名：`Chap12_Example12.9.py`）中有所涵盖。

## 顺序调色板

使用这些调色板，可以有效地可视化数值数据，通过从浅到深的颜色过渡来展示从低到高或从高到低的数值变化。这里，主要关注的是具有较大值的数据。在绘制顺序图时，传递给颜色参数的颜色会附加一个额外的字符 `s`，请参考以下代码 `Chap12_Example12.10.py` 以获得清晰的理解：

```python
import seaborn as mysns
import matplotlib.pyplot as myplt

mysns.palplot(mysns.color_palette("Greens"))
myplt.show()
```

输出：

![](img/Fig12_9.jpg)

图 12.9：从浅绿色过渡到亮绿色的顺序调色板

注意：前面的代码在（程序名：`Chap12_Example12.10.py`）中有所涵盖。

通过在调色板名称后添加后缀 `_r`，调色板中颜色的顺序将被反转，请参考以下代码 `Chap12_Example12.11.py` 以获得更好的理解：

```python
import seaborn as mysns
import matplotlib.pyplot as myplt

mysns.palplot(mysns.color_palette("Blues_r"))
myplt.show()
```

输出：

![](img/Fig12_10.jpg)

图 12.10：从较亮的蓝色过渡到较浅蓝色的顺序调色板

注意：前面的代码在（程序名：`Chap12_Example12.11.py`）中有所涵盖。

## 发散调色板

通过使用这种调色板，我们可以区分两种不同的颜色，以强调高值和低值的极端值。使用此颜色方案的数据具有自然的中间点，例如零，请参考以下代码 `Chap12_Example12.12.py` 以获得更好的理解：

```python
import seaborn as mysns
import matplotlib.pyplot as myplt

mysns.palplot(mysns.color_palette("BrBG", n_colors=9))
myplt.show()
```

输出：

![](img/Fig12_11.jpg)

图 12.11：突出显示极端值（高和低）的发散调色板描绘

注意：前面的代码在（程序名：`Chap12_Example12.12.py`）中有所涵盖。

自定义发散调色板也可以通过使用 `diverging_palette()` 函数来生成，如以下代码 `Chap12_Example12.13.py` 及其语法所述。

请参考以下语法：

```
diverging_palette(h_neg, h_pos, s=75, l=50, sep=1, n=6, center='light', as_cmap=False)
```

```python
import seaborn as mysns
import matplotlib.pyplot as myplt

# print(help(mysns.diverging_palette))
mysns.palplot(mysns.diverging_palette(h_neg=250, h_pos=300,n=7, s=60,l=50, sep=5,center='light'))
myplt.show()
```

输出：

![](img/Fig12_12.jpg)

图 12.12：`diverging_palette()` 函数用法的描绘

注意：前面的代码在（程序名：`Chap12_Example12.13.py`）中有所涵盖。

可以使用 `set_palette()` 函数更改默认的 matplotlib 参数，以便将调色板用于所有绘图，如以下代码 `Chap12_Example12.14.py` 所述。请参考以下语法以获得更好的理解：

```
set_palette(palette, n_colors=None, desat=None, color_codes=False)
```

```python
import seaborn as mysns
import matplotlib.pyplot as myplt

#print(help(mysns.set_palette))
mycolor_palette = mysns.hls_palette(h=0.5, s=0.6, l=0.4)
mysns.set_palette(mycolor_palette, n_colors=7, desat=0.7)

mysns_dset = mysns.load_dataset('diamonds')
print(mysns_dset.head())

mysns.barplot(x='cut',y='carat',data=mysns_dset)
myplt.show()
```

输出：

```
carat cut color clarity depth table price x y z
0 0.23 Ideal E SI2 61.5 55.0 326 3.95 3.98 2.43
1 0.21 Premium E SI1 59.8 61.0 326 3.89 3.84 2.31
2 0.23 Good E VS1 56.9 65.0 327 4.05 4.07 2.31
3 0.29 Premium I VS2 62.4 58.0 334 4.20 4.23 2.63
4 0.31 Good J SI2 63.3 58.0 335 4.34 4.35 2.75
```

请参考下图以获得清晰的理解：

![](img/Fig12_13.jpg)

图 12.13：使用 `set_palette()` 函数的条形图描绘

注意：前面的代码在（程序名：`Chap12_Example12.14.py`）中有所涵盖。

## Seaborn 中的热力图

每当需要通过图形表示使用颜色来表示数据值时，我们就可以选择热力图。使用热力图可以识别模式并集中关注区域。我们将查看两个变量之间的关系，这两个变量可以绘制在 x 轴和 y 轴上，并且可以是分类值或数值。我们将使用 Seaborn 库的 `heatmap()` 函数进行绘图。在处理数值数据时，需要一个从一种颜色渐变到另一种颜色的颜色比例尺来表示高值和低值。另一方面，分类数据则需要分类调色板。使用矩形网格中的单个单元格，我们可以表示表格中的每个数据值。请观察以下代码 `Chap12_Example12.15.py` 及其应用用法。

`heatmap()` 的语法如下所述：

```
heatmap(data, *, vmin=None, vmax=None, cmap=None, center=None, robust=False, annot=None, fmt='.2g', annot_kws=None, linewidths=0, linecolor='white', cbar=True, cbar_kws=None, cbar_ax=None, square=False, xticklabels='auto', yticklabels='auto', mask=None, ax=None, **kwargs)
```

```python
import seaborn as mysns
import matplotlib.pyplot as myplt
import pandas as mypd

diamonds_datset = mysns.load_dataset('diamonds')
```




# 使用 Seaborn 和 Matplotlib 创建热力图

## 基础热力图

```python
print(diamonds_datset.head(10))

print('-'*50)

# using pivot_table function for converting into a format useful for analysis

mydiamonds= mypd.pivot_table(data=diamonds_datset, index='cut', columns='color', values='depth')

print(mydiamonds)

print('-'*50)

# we will be having a heatmap that has transformed the numerical values in the mydiamonds

# dataframe into different colors

# print(help(mysns.heatmap))

mysns.heatmap(data = mydiamonds)

myplt.title('diamonds data')

myplt.ylabel('cut') # The index values from Ideal to Fair are used as y tick labels

myplt.xlabel('color') # The column names .i.e. color are used as x tick labels

myplt.show()

# heatmap will use dark colors to display low values ., that is, values below 61.5 are represented with dark colors

# values from 63.5, 64 and 64.5 are represented with light colors
```

输出：

```
carat cut color clarity depth table price x y z

0 0.23 Ideal E SI2 61.5 55.0 326 3.95 3.98 2.43

1 0.21 Premium E SI1 59.8 61.0 326 3.89 3.84 2.31

2 0.23 Good E VS1 56.9 65.0 327 4.05 4.07 2.31

3 0.29 Premium I VS2 62.4 58.0 334 4.20 4.23 2.63

4 0.31 Good J SI2 63.3 58.0 335 4.34 4.35 2.75

5 0.24 Very Good J VVS2 62.8 57.0 336 3.94 3.96 2.48

6 0.24 Very Good I VVS1 62.3 57.0 336 3.95 3.98 2.47

7 0.26 Very Good H SI1 61.9 55.0 337 4.07 4.11 2.53

8 0.22 Fair E VS2 65.1 61.0 337 3.87 3.78 2.49

9 0.23 Very Good H VS1 59.4 61.0 338 4.00 4.05 2.39

--------------------------------------------------

color D E F G H I J

cut

Ideal 61.678370 61.686677 61.675562 61.700164 61.733194 61.793598 61.821987

Premium 61.169245 61.175909 61.259974 61.279480 61.322034 61.328641 61.390099

Very Good 61.750165 61.730250 61.721627 61.841279 61.968366 61.934551 61.902065

Good 62.365710 62.203751 62.202310 62.526636 62.499573 62.475096 62.395765

Fair 64.048466 63.319643 63.508013 64.339809 64.585149 64.220571 64.357143
```

下图展示了输出结果：

![](img/Fig12_14.jpg)

图 12.14：使用默认参数的热力图输出

注意：上述代码包含在（程序名：`Chap12_Example12.15.py`）中。

提供的 Python 代码使用 `seaborn` 和 `matplotlib` 库创建了一个钻石数据集的热力图可视化。数据集使用 `seaborn` 的 `load_dataset` 函数加载，并使用 `head(10)` 显示前 10 行。然后，代码使用 `pandas` 库创建了一个透视表（`mydiamonds`），其中 `cut` 列作为索引，`color` 列作为列，`depth` 列作为值。最后，使用 `seaborn` 的 `heatmap` 函数生成热力图，显示不同颜色以代表数值。标题、`ylabel` 和 `xlabel` 使用 `matplotlib` 设置。深色用于表示较低的深度值（低于 61.5），而浅色表示较高的深度值（63.5、64 和 64.5）。生成的热力图直观地表示了基于切割和颜色的钻石深度。

## 自定义热力图外观

现在，让我们通过更改默认设置来自定义热力图的外观，如以下代码 `Chap12_Example12.16.py` 所示：

```python
import seaborn as mysns

import matplotlib.pyplot as myplt

import pandas as mypd

diamonds_datset = mysns.load_dataset('diamonds')

# using pivot_table function for converting into a format useful for analysis

mydiamonds= mypd.pivot_table(data=diamonds_datset, index='cut', columns='color', values='depth')

mysns.heatmap(data = mydiamonds, vmin=50, vmax=80,annot=True, fmt='0.2f',linewidth=0.4)

myplt.title('diamonds data')

myplt.ylabel('cut')

myplt.xlabel('color')

myplt.show()
```

输出：

![](img/Fig12_15.jpg)

图 12.15：使用可自定义参数的热力图输出

注意：上述代码包含在（程序名：`Chap12_Example12.16.py`）中。

此 Python 代码将使用 `seaborn` 库生成热力图，可视化 `mydiamonds` 透视表，其中颜色强度代表指定范围（`vmin=50`, `vmax=80`）内的深度值。热力图包含显示精确值的注释和线宽为 0.4 的网格线。图表标题设置为 `diamonds data`，y 轴标签为 `cut`，x 轴标签为 `color`。最后，显示图表。

## 使用中心点和自定义调色板

此外，可以为参数 `center` 提供一个数值，该值将用作绘制数据时颜色映射的中心点。因此，我们将在 `mydiamonds` 数据框上使用 `loc` 属性，如以下代码 `Chap12_Example12.17.py` 所示：

```python
import seaborn as mysns

import matplotlib.pyplot as myplt

import pandas as mypd

diamonds_dataset = mysns.load_dataset('diamonds')

# Use pivot_table function for converting into a format useful for analysis

mydiamonds = mypd.pivot_table(data=diamonds_dataset, index='cut', columns='color', values='depth')

# Define a custom color palette ranging from dark blue to light blue

colors = mysns.color_palette("Blues", as_cmap=True)

# Plot the heatmap with the custom color palette

mysns.heatmap(data=mydiamonds, center=mydiamonds.loc['Good', 'H'], cmap=colors, annot=True, fmt="0.2f")

myplt.title('Diamonds Data')

myplt.ylabel('Cut')

myplt.xlabel('Color')

myplt.show()
```

输出：

![](img/Fig12_16.jpg)

图 12.16：使用发散配色方案的热力图输出

注意：上述代码包含在（程序名：`Chap12_Example12.17.py`）中。

对应于 `Good` 和 `H` 点的单元格将成为数据的新中点。此热力图将应用发散配色方案。此代码使用 `seaborn` 库定义了一个从深蓝色到浅蓝色的自定义调色板。然后，使用自定义调色板绘制热力图，数据指定为 `mydiamonds`。热力图的中心设置为 `mydiamonds` 数据集中 `Good` 行和 `H` 列的值。热力图使用数据集中的值进行注释，并四舍五入到两位小数。

此外，我们可以从该数据集中推断出，对于每种颜色，`Fair` 切割值高于其他切割值，而 `Ideal` 切割值低于其他切割值。`Premium` 切割以较浅的阴影进行颜色编码。

## 显示对角线以上或以下的单元格

现在，假设有一个需求，使用 `numpy` 库的 `triu()` 方法在热力图中显示对角线以上的单元格，请参考以下代码 `Chap12_Example12.18.py` 以更好地理解：

```python
import seaborn as mysns

import matplotlib.pyplot as myplt

import pandas as mypd

import numpy as mynp

diamonds_dataset = mysns.load_dataset('diamonds')

mydiamonds = mypd.pivot_table(data=diamonds_dataset, index='cut', columns='color', values='depth')

colors = mysns.color_palette("Blues", as_cmap=True)

mytriudata = mynp.triu(mydiamonds)

print(mytriudata)

# where mask is False .i.e. 0 values will be plotted for those cells

mysns.heatmap(data=mydiamonds, cmap=colors, annot=True, fmt="0.2f", cbar_kws={'orientation':'horizontal'}, mask=mytriudata)

myplt.title('Diamonds Data')

myplt.ylabel('Cut')

myplt.xlabel('Color')

myplt.show()
```

输出：

```
[[61.6783698 61.68667692 61.67556194 61.7001638 61.73319422 61.79359771

61.82198661]

[ 0.  61.17590929 61.25997426 61.27948016 61.3220339 61.32864146

61.39009901]

[ 0.  0.  61.72162662 61.84127882 61.96836623 61.9345515

61.9020649 ]

[ 0.  0.  0.  62.52663605 62.49957265 62.47509579

62.39576547]

[ 0.  0.  0.  0.  64.58514851 64.22057143

64.35714286]]
```

参考下图以更好地理解：

![](img/Fig12_17.jpg)

图 12.17：显示下三角的热力图输出

注意：上述代码包含在（程序名：`Chap12_Example12.18.py`）中。

此外，我们可以使用 `numpy` 库的 `tril()` 方法在热力图中显示对角线以下的单元格，此部分的代码 `Chap12_Example12.19.py` 如下所示：

```python
import seaborn as mysns

import matplotlib.pyplot as myplt

import pandas as mypd

import numpy as mynp

diamonds_dataset = mysns.load_dataset('diamonds')

mydiamonds = mypd.pivot_table(data=diamonds_dataset, index='cut', columns='color', values='depth')
```





colors = mysns.color_palette("Blues", as_cmap=True)

mytrildata = mynp.tril(mydiamonds)

print(mytrildata)

# 只有掩码为 False（即 0）的单元格才会被绘制。

mysns.heatmap(data=mydiamonds, cmap=colors, annot=True, fmt="0.2f", cbar_kws={'orientation':'horizontal'}, mask=mytrildata)

myplt.title('钻石数据')

myplt.ylabel('切割')

myplt.xlabel('颜色')

myplt.show()

输出：

```
[[61.6783698 0. 0. 0. 0. 0.
0. ]
[61.16924517 61.17590929 0. 0. 0. 0.
0. ]
[61.75016523 61.73025 61.72162662 0. 0. 0.
0. ]
[62.36570997 62.20375134 62.20231023 62.52663605 0. 0.
0. ]
[64.04846626 63.31964286 63.50801282 64.33980892 64.58514851 0.
0. ]]
```

请参考下图以获得更好的理解：

![](img/Fig12_18.jpg)

图 12.18：热力图输出的描绘，显示了上三角部分

注意：前面的代码包含在（程序名：`Chap12_Example12.19.py`）中。

让我们执行以下示例，文件名为 `mycovid_data.csv`。我们将找到确诊病例最多的国家名称（y 轴）以及 x 轴上的各种其他信息，如以下代码 `Chap12_Example12.20.py` 所示：

```python
import seaborn as mysns

import matplotlib.pyplot as myplt

import pandas as mypd

mycovid_dataset = mypd.read_csv('mycovid_data.csv')

print(mycovid_dataset)

# 仅选择所需的列

selected_columns = ['Confirmed', 'Deaths', 'Recovered', 'Active', 'Country']

selected_data = mycovid_dataset[selected_columns]

# 为热力图创建数据透视表

heatmap_data = selected_data.pivot_table(index='Country')

# 绘制热力图

mysns.heatmap(data=heatmap_data, cmap='YlOrRd', annot=True, fmt="0.2f", linewidth=0.4)

myplt.title('Covid 数据热力图分析')

myplt.xlabel('指标')

myplt.ylabel('国家')

myplt.show()
```

输出：

```
Country Confirmed Deaths Recovered ... Confirmed last week 1 week change 1 week % increase WHO Region

0 Iceland 1854 10 1823 ... 1839 15 0.82 Europe

1 India 1480073 33408 951166 ... 1155338 324735 28.11 South-East Asia

2 Indonesia 100303 4838 58173 ... 88214 12089 13.70 South-East Asia

3 Iran 293606 15912 255144 ... 276202 17404 6.30 Eastern Mediterranean

4 Iraq 112585 4458 77144 ... 94693 17892 18.89 Eastern Mediterranean

5 Ireland 25892 1764 23364 ... 25766 126 0.49 Europe

6 Israel 63985 474 27133 ... 52003 11982 23.04 Europe

7 Italy 246286 35112 198593 ... 244624 1662 0.68 Europe

[8 rows x 15 columns]
```

请参考以下代码以获得更好的理解：

![](img/Fig12_19.jpg)

图 12.19：Covid 数据热力图分析的描绘

注意：前面的代码包含在（程序名：`Chap12_Example12.20.py`）中。

我们可以从热力图中得出结论，印度的确诊病例最多，并且比其他国家的康复人数也最多，因为我们可以说颜色方案从黄色过渡到橙色，然后到红色。浅黄色代表最小值，深红色代表最大值。

## Seaborn 中的箱线图

箱线图用于以图形方式表示分布的离散程度或变异性。数值数据分布可以通过须线图或箱线图进行可视化表示。它衡量的是偏度，即数据分布中缺乏对称性的程度。Seaborn 中的箱线图是数据集分布的图形表示。它显示了五数概括，包括最小值、第一四分位数（第 25 百分位数）、中位数（第 50 百分位数）、第三四分位数（第 75 百分位数）和最大值。

中位数是统计学中衡量集中趋势的指标。它是数据集按从小到大排序后位于中间的值。换句话说，如果你有一组数字，中位数就是当数字按数值顺序排列时恰好位于中间的那个数。

如果观测值的数量是偶数，那么中位数将是两个中间值的平均值。当数据集存在可能使均值产生偏差的极端值或异常值时，它通常被用作均值（平均值）的替代。

例如，在数字集合：2, 5, 7, 10, 14 中，中位数是 7，因为它是中间值。如果集合是 2, 5, 7, 10，那么中位数将是 5 和 7 的平均值，即 6。

图中的方框代表四分位距（IQR），即第一四分位数和第三四分位数之间的范围。须线从方框延伸到最小值和最大值，不包括异常值。

箱线图中的异常值是显著偏离须线范围的数据点。它们被认为是不符合数据集一般模式的极端值。异常值可能由多种原因引起，包括测量误差或真正不寻常的观测值。

在箱线图中，须线是从方框延伸出来的一条线，用于表示数据的范围。它通常指示特定范围内的最小值和最大值。须线的长度可能因用于确定数据范围的具体规则或标准而异。须线可以提供关于数据集离散程度或变异性的见解，并有助于识别潜在的异常值。请参考下图以获得更好的理解：

![](img/Fig12_20.jpg)

图 12.20：箱线图基本五数概括的描绘

在箱线图中，对称分布是指中位数（第 50 百分位数）位于方框中心，且两侧须线长度相等的分布。这表明数据围绕中位数均匀分布，形成平衡或钟形曲线。让我们讨论偏态分布。

箱线图中的正偏态或右侧分布意味着分布的尾部向右延伸，表明正侧有较长的尾部。在这种情况下，中位数更靠近方框的下端，即 Q1，且右侧的须线较长。这表明分布的低端有更多值，而高端有一些极端值。中位数左侧的数据点聚集在一起。中位数右侧的数据点则比较分散。

相反，箱线图中的负偏态或左侧分布的尾部向左延伸，表明负侧有较长的尾部。这里，中位数更靠近方框的上端，即 Q3，且左侧的须线较长。这表明分布的高端有更多值，而低端有一些极端值。

总之，箱线图中分布的对称性或偏度由中位数的位置和两侧须线的相对长度决定。对称分布的值在中位数周围平衡分布，而正偏态或负偏态分布则在一侧有较长的尾部，表明数据不平衡。

箱线图在比较不同变量或组的分布时非常有用。它们提供了数据集中趋势、离散程度和偏度的可视化摘要。箱线图有助于识别异常值并理解分布的整体形状。它们在识别组间差异或比较不同类别的分布时特别有用。通过显示五数概括，箱线图提供了数据集关键统计度量的简洁表示，使其成为数据可视化和探索性数据分析的重要工具。请参考下图以获得更好的理解：

![](img/Fig12_21.png)

图 12.21：箱线图偏度的描绘

请参考以下语法：

```
boxplot(data=None, *, x=None, y=None, hue=None, order=None, hue_order=None, orient=None, color=None, palette=None, saturation=0.75, width=0.8, dodge=True, fliersize=5, linewidth=None, whis=1.5, ax=None, **kwargs)
```




让我们通过以下代码 `Chap12_Example12.21.py` 来探索箱线图的概念：

```python
import seaborn as mysns
import matplotlib.pyplot as myplt

my_dataset = mysns.load_dataset('healthexp')

#print(help(mysns.boxplot))

print(my_dataset.head())

mysns.boxplot(data=my_dataset,x='Spending_USD')

myplt.title('Expenditure Spend on Health')

myplt.show()
```

输出：

```
Year Country Spending_USD Life_Expectancy
0 1970 Germany 252.311 70.6
1 1970 France 192.143 72.2
2 1970 Great Britain 123.993 71.9
3 1970 Japan 150.437 72.0
4 1970 USA 326.961 70.9
```

下图展示了该示例：

![](img/Fig12_22.jpg)

图 12.22：箱线图示例图示

注意：上述代码包含在（程序名：`Chap12_Example12.21.py`）中。

如 图 12.22 所示，我们可以推断出，从 1970 年到 2020 年期间，不同国家人民的支出金额范围在左侧须线所示的 123.99 美元到右侧须线所示的大约 8400 美元之间。中位数大约在 2296 美元左右，它更靠近箱体的下端或 Q1，这意味着中位数左侧的数据点是聚集的。因此，中位数被拉向箱体的左侧。此外，中位数远离箱体的上端或 Q3，这意味着中位数右侧的数据点是分散的。同时，箱体上端的须线更长。因此，数据分布向较长须线的方向偏斜。此处，分布是正偏斜或右偏斜的。另外，我们可以注意到位于右侧须线之外的点，这些点被称为异常值，通常是数据中的较大值。

通过在 `boxplot` 函数中传递参数 `orient='v'`，方向可以是垂直的。此外，如果我们想知道特定国家（如美国）的总支出，可以按照以下代码 `Chap12_Example12.22.py` 中解释的方法进行：

```python
import seaborn as mysns
import matplotlib.pyplot as myplt

my_dataset = mysns.load_dataset('healthexp')

myfiltered_df = my_dataset[my_dataset['Country'] == 'USA']

print(myfiltered_df.head())

mysns.boxplot(data=myfiltered_df,x='Spending_USD',orient="v")

myplt.title('Expenditure Spend on Health')

myplt.show()
```

输出：

```
Year Country Spending_USD Life_Expectancy
4 1970 USA 326.961 70.9
9 1971 USA 357.988 71.2
12 1972 USA 397.097 71.2
15 1973 USA 439.302 71.4
18 1974 USA 495.114 72.0
```

请参考下图以理解该示例：

![](img/Fig12_23.jpg)

图 12.23：方向垂直且仅筛选美国的箱线图示例

注意：上述代码包含在（程序名：`Chap12_Example12.22.py`）中。

## 结论

在本章中，我们首先了解了统计分析的基本构建模块，讨论了构成数据解释基石的关键术语。通过这次全面的探索，读者现在对基本的统计术语，特别是定量和定性变量，有了扎实的理解。代表数值测量的变量与代表类别或标签的变量之间的区别已经阐明，为读者提供了理解复杂统计数据集所需的基础知识。超越理论概念，读者通过 seaborn 中无缝集成的各种内置数据集，接触到了数据探索的实践方面。这种实践接触使他们具备了处理和分析真实世界数据集的技能，为有效的数据可视化奠定了基础。本章的旅程不仅限于数据表示；它还深入到使用 Seaborn 的绘图样式原则进行呈现的艺术。读者现在了解如何自定义其可视化的美学，增强可解释性和视觉吸引力。调色板的概念，包括定性、顺序和发散调色板，已被揭示，使读者能够选择适合不同类型数据和可视化目标的配色方案。我们还通过各种示例探索了使用热力图和箱线图的绘图。

在下一章中，我们将探索额外的 seaborn 绘图技术，如 KDE 图、散点图、小提琴图、线图、联合图和分面网格，通过各种示例分析数据趋势和分布。

## 要点回顾

*   定量变量是数值型且可测量的，代表数量或数额，而定性变量是分类型的，代表性质或特征。Seaborn 提供了方便的数据集供练习和探索，可直接通过其库访问，无需外部数据源。

*   seaborn 中的绘图样式增强了视觉吸引力，并提供可自定义的绘图美学参数，确保量身定制且有影响力的可视化。

*   Seaborn 提供专为分类数据设计的定性调色板，确保不同类别之间的清晰区分。顺序调色板为有序数据平滑过渡颜色，而发散调色板使用对比色强调极端值。

*   seaborn 中的热力图以矩阵格式显示数据，颜色的强度代表数值。它对于识别大型数据集中的模式和相关性很有用。

*   seaborn 中的箱线图说明了数据的分布，其关键组件包括中位数、四分位数和异常值。它有助于识别数据中的偏斜和异常值。

## 问题

1.  什么是 seaborn 库，它用于什么？

2.  统计学中定量变量的定义是什么？

3.  定性变量与定量变量有何不同？

4.  使用 seaborn 内置数据集进行数据可视化有哪些优势？

5.  你能提供一些使用内置数据集有益的情况示例吗？

6.  绘图样式如何影响数据可视化的整体美学？

7.  seaborn 中有哪些常见的样式参数可用于自定义绘图？

8.  解释在数据可视化中使用调色板的重要性。

9.  区分 seaborn 中的定性、顺序和发散调色板。

10. 在哪些场景下热力图在数据分析中很有用？

11. seaborn 如何处理热力图中的数据表示？

12. 从箱线图中可以获得哪些见解？

13. seaborn 如何生成箱线图，它说明了哪些关键组件？

加入我们的书籍 Discord 空间

加入书籍的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

**[`discord.bpbonline.com`](https://discord.bpbonline.com)**

![](img/fm1.png)

# 第 13 章 精通 Seaborn 绘图：KDE、线图、小提琴图和分面图

## 引言

在上一章关于定量和定性变量、统计概念和基本 seaborn 绘图的基础上，本章将深入探讨 Seaborn 可视化。在本章中，掌握额外的 seaborn 绘图技术至关重要，如 KDE 图、小提琴图、线图、散点图、联合图和分面网格，因为这些工具为分析数据趋势、关系和分布提供了多样化的视角，从而能够跨多个维度对数据集进行全面探索和解释。

## 结构

在本章中，我们将讨论以下主题：

*   seaborn 中的 KDE 图

*   seaborn 中的小提琴图

*   seaborn 中的线图

*   seaborn 中的散点图

*   seaborn 中的联合图

*   seaborn 中的分面网格




## 目标

本章结束后，读者将掌握在 seaborn 中创建各种高级图表的技能，包括用于探索单变量分布的核密度估计图、结合了箱线图和核密度估计图特点的提琴图、用于描绘趋势的线图、用于直观展示两个变量之间关系的散点图、用于在单个网格中组合不同类型图表的联合图，以及基于分类变量创建子图网格的 FacetGrid。读者还将熟练掌握利用 Seaborn 进行数据可视化，并从各种类型的数据集中提取有意义的见解。

## Seaborn 中的核密度估计图

核密度估计图是一种用于估计连续随机变量概率密度函数的可视化工具。它通过对单个数据点进行平滑处理并创建一条平滑曲线来表示数据的分布。与 Seaborn 中的直方图相比，核密度估计图的优势在于它提供了更平滑、更连续的数据分布表示。与将数据划分为离散区间的直方图不同，核密度估计图估计的是底层的连续分布。这使得对数据的理解更加细致，尤其是在处理小型或不规则间隔的数据集时。

可以使用 `kdeplot()` 函数或通过将 `hist` 参数值设为 false 的 `distplot()` 函数来绘制。

让我们查看 `Chap13_Example13.1.py` 中演示的示例，其中我们可以描绘为什么核密度估计图比直方图更有优势：

```python
import seaborn as mysns
import matplotlib.pyplot as myplt

my_dataset = mysns.load_dataset('tips')
mysns.histplot(data=my_dataset, x="total_bill", kde=False)
myplt.title('Histogram Plot')
myplt.show()
```

输出：

![](img/Fig13_1.jpg)

图 13.1：tips 数据集的直方图描绘

注意：前面的代码包含在（程序名：`Chap13_Example13.1.py`）中。

`histplot` 的语法如下所示：

```
histplot(data=None, *, x=None, y=None, hue=None, weights=None, stat='count', bins='auto', binwidth=None, binrange=None, discrete=None, cumulative=False, common_bins=True, common_norm=True, multiple='layer', element='bars', fill=True, shrink=1, kde=False, kde_kws=None, line_kws=None, thresh=0, pthresh=None, pmax=None, cbar=False, cbar_ax=None, cbar_kws=None, palette=None, hue_order=None, hue_norm=None, color=None, log_scale=None, legend=True, ax=None, **kwargs)
```

在此示例中，我们使用 seaborn 库加载 tips 数据集。然后，我们使用 `mysns.histplot()` 绘制 `total_bill` 列的直方图。生成的图表将显示代表每个区间内值频率的条形。

让我们在同一个示例中将区间数量增加到 26：

```python
mysns.histplot(data=my_dataset, x="total_bill", kde=False, bins=26)
```

输出：

![](img/Fig13_2.jpg)

图 13.2：区间数为 26 的直方图

我们可以观察到，图 13.2 中出现的直方图与 图 13.1 中的直方图看起来完全不同。因此，改变区间数量和范围会影响直方图的外观。调整区间数量会重新分配数据点，导致直方图中的视觉表示不同。所以，改变区间数量会导致对相同数据的不同解释。因此，我们可以从 图 13.2 得出结论，与 图 13.1 相比，此直方图中的条形确实存在间隙，因此由于 x 轴上不合适的起始和结束点，它可能会产生误导。我们现在将使用核密度估计图来消除对端点的依赖。

`kdeplot` 的语法在以下代码 `Chap13_Example13.2.py` 中提及：

```
kdeplot(data=None, *, x=None, y=None, hue=None, weights=None, palette=None, hue_order=None, hue_norm=None, color=None, fill=None, multiple='layer', common_norm=True, common_grid=False, cumulative=False, bw_method='scott', bw_adjust=1, warn_singular=True, log_scale=None, levels=10, thresh=0.05, gridsize=200, cut=3, clip=None, legend=True, cbar=False, cbar_ax=None, cbar_kws=None, ax=None, **kwargs)
```

```python
import seaborn as mysns
import matplotlib.pyplot as myplt

my_dataset = mysns.load_dataset('tips')
#print(help(mysns.kdeplot))
mysns.kdeplot(data=my_dataset, x="total_bill")
myplt.title('kded Plot')
myplt.show()
```

输出：

![](img/Fig13_3.jpg)

图 13.3：单变量核密度估计图描绘

注意：前面的代码包含在（程序名：`Chap13_Example13.2.py`）中。

在此更新后的代码中，我们使用 `mysns.kdeplot()` 而不是 `mysns.histplot()` 来创建 `total_bill` 列的核密度估计图。生成的图表将显示一条平滑曲线，描绘数据的估计概率密度函数。

```python
mysns.kdeplot(data=my_dataset, x="total_bill", shade=True)
```

输出：

![](img/Fig13_4.jpg)

图 13.4：shade 参数设置为 True 的单变量核密度估计图

通过将参数 `vertical` 设置为 True，可以在 Y 轴上绘制密度。

```python
mysns.kdeplot(data=my_dataset, x="total_bill", shade=True, vertical=True)
```

输出：

![](img/Fig13_5.jpg)

图 13.5：在 Y 轴上绘制且 shade=True 的单变量核密度估计图

因此，核密度估计图的优势在于它提供了数据分布的连续和平滑表示，允许更详细地理解数据的底层模式和形状。它可以揭示多峰、偏度以及其他在直方图中可能不易看到的特征。到目前为止，我们已经观察了基于单个变量的单变量图。现在，我们将看到一个双变量图，如以下代码 `Chap13_Example13.3.py` 所示：

```python
import seaborn as mysns
import matplotlib.pyplot as myplt

my_dataset = mysns.load_dataset('iris')
mysns.kdeplot(data=my_dataset.loc[my_dataset.species=="versicolor"], x="sepal_length", y="petal_length")
myplt.title('Bivariate kde Plot')
myplt.show()
```

输出：

![](img/Fig13_6.jpg)

图 13.6：双变量核密度估计图

注意：前面的代码包含在（程序名：`Chap13_Example13.3.py`）中。

等高线图显示二维核密度估计。然而，仅根据图表可能难以辨别哪些区域表现出高密度，哪些区域表现出低密度。因此，我们将通过自定义此密度图来寻找对这些等高线进行颜色编码的方法。

让我们传递 `cmap = 'Greens'`，然后可视化输出：

```python
mysns.kdeplot(data=my_dataset.loc[my_dataset.species=="versicolor"], x="sepal_length", y="petal_length", cmap='Greens')
```

输出：

![](img/Fig13_7.jpg)

图 13.7：cmap='Greens' 的双变量核密度估计图

这里，我们将颜色 Greens 传递给了参数 `cmap`。为了给不同级别的等高线着色，等高线图可以使用颜色映射。最好可视化数值数据，它使用绿色作为顺序颜色映射，通过逐渐增加颜色的深浅和饱和度，从低密度到高密度进行渐变。在 图 13.7 中，较高的密度值由较深的颜色表示，较低的密度值由具有较浅密度值的等高线表示。

我们还可以增加等高线图中的级别数量，以免错过重要细节。另外，请注意，更多的级别会使图表看起来杂乱，并且可以添加颜色条来注释双变量图中的颜色映射。只需观察以下代码行，其中我们添加了 `n_levels=20`：

```python
mysns.kdeplot(data=my_dataset.loc[my_dataset.species=="versicolor"],
x="sepal_length", y="petal_length", cmap='Greens',
cbar=True, n_levels=20)
```

输出：

![](img/Fig13_8.jpg)

图 13.8：cmap='Greens'、cbar=True 且 n_levels=20 的双变量核密度估计图

现在，让我们看看使用 `distplot()` 函数的单变量图。请参考以下语法以更好地理解：





## `distplot()` 函数

`distplot(a=None, bins=None, hist=True, kde=True, rug=False, fit=None, hist_kws=None, kde_kws=None, rug_kws=None, fit_kws=None, color=None, vertical=False, norm_hist=False, axlabel=None, label=None, ax=None, x=None)`

根据 Seaborn 的文档，此函数已被弃用，并将在 Seaborn v0.14.0 中移除。请观察以下代码 `Chap13_Example13.4.py` 以更好地理解：

```python
import seaborn as mysns
import matplotlib.pyplot as myplt

my_dataset = mysns.load_dataset('iris')

#print(help(mysns.distplot))

mysns.distplot(my_dataset['petal_length'],hist=False)

myplt.title('Univariate kde Plot using distplot() function')

myplt.show()
```

输出：

![](img/Fig13_9.jpg)

图 13.9：使用 `distplot()` 函数绘制的单变量 kde 图

注意：前面的代码包含在（程序名：`Chap13_Example13.4.py`）中。

## Seaborn 中的小提琴图

现在我们知道，箱线图包含范围、中位数和四分位数，但数据集的分布并未显示。如果分布有多个峰值，则无法使用箱线图确定，因为无法通过箱线图了解数据在整个范围内的形态。

小提琴图是一种数据可视化技术，它融合了箱线图和核密度图（箱线图两侧的两个对称密度图）的元素。小提琴图通过展示数据内部的变异情况，来呈现数值数据在不同类别或组中的分布。

与箱线图不同，小提琴图利用图的宽度来提供更详细的数据分布描述，从而在可视化数据方面具有优势。箱线图显示四分位数和异常值等汇总统计信息。另一方面，小提琴图还显示核密度估计，它提供了关于数据形状和密度的信息。这允许对数据分布有更全面的理解，包括对多峰性和不对称性的洞察。

此外，小提琴图可以处理不均匀的样本大小和不同宽度的分布，使其在比较不同类别或组的分布时非常有用。它提供了数据分布的视觉摘要，便于轻松识别中心趋势、离散程度和形状的差异。

总的来说，小提琴图的优势在于它结合了箱线图的汇总统计信息和核密度图的详细密度估计，提供了更丰富的数据分布可视化。请参考下图以更好地理解：

![](img/Fig13_10.jpg)

图 13.10：小提琴图

每个小提琴图内部都有一个箱线图。第一个和第三个四分位数分别代表内部箱体的左侧和右侧。数据的中位数由箱体内部的小白点表示。数据中的最小值和最大值由从箱体延伸出的细黑线表示。小提琴图中较宽的部分代表较高的概率，表示存在大量值的聚集。小提琴图中较窄的部分代表较低的概率，表示围绕少量值的聚集。因此，在小提琴图中，与箱线图相比，数据的详细分布（包括峰值和位置）得到了描绘。

请参考以下语法：

`violinplot(data=None, *, x=None, y=None, hue=None, order=None, hue_order=None, orient=None, color=None, palette=None, saturation=0.75, fill=True, inner='box', split=False, width=0.8, dodge='auto', gap=0, linewidth=None, linecolor='auto', cut=2, gridsize=100, bw_method='scott', bw_adjust=1, density_norm='area', common_norm=False, hue_norm=None, formatter=None, log_scale=None, native_scale=False, legend='auto', scale=<deprecated>, scale_hue=<deprecated>, bw=<deprecated>, inner_kws=None, ax=None, **kwargs)`

请观察以下代码 `Chap13_Example13.5.py` 以更好地理解：

```python
import seaborn as mysns
import matplotlib.pyplot as myplt

my_dataset = mysns.load_dataset('exercise')

#print(help(mysns.violinplot))

mysns.violinplot(my_dataset['pulse'])

myplt.title('Violin Plot')

myplt.show()
```

输出：

![](img/Fig13_11.jpg)

图 13.11：小提琴图示例

注意：前面的代码包含在（程序名：`Chap13_Example13.5.py`）中。

此 Python 代码使用 seaborn 库基于 exercise 数据集创建一个小提琴图。Seaborn 被导入为 `mysns`，并使用 `load_dataset()` 函数加载数据集，参数为 `exercise`。代码随后打印 `violinplot()` 函数的帮助文档，尽管该行已被注释掉。接着，使用数据集的 `pulse` 列（可能代表脉搏率）生成一个小提琴图。`violinplot()` 函数用于可视化脉搏值的分布，显示了核密度估计和箱线图的组合。最后，图表被赋予标题“Violin Plot”并显示给用户。

小提琴图是箱线图和密度图的融合。我们可以观察到，在箱线图的两侧，密度图是对称的，因为它们都显示了 `pulse` 列的分布，而 y 轴显示了 `pulse` 列中的值范围。

让我们借助下面提到的代码 `Chap13_Example13.6.py` 来分析这个小提琴图，以向用户提供更详细的数据表示：

```python
import seaborn as mysns
import matplotlib.pyplot as myplt

# Load the exercise dataset from seaborn
my_dataset = mysns.load_dataset('exercise')

# Create a violin plot
mysns.violinplot(my_dataset['pulse'])

# Calculate summary statistics
summary_stats = my_dataset['pulse'].describe()
q1 = summary_stats['25%']
q3 = summary_stats['75%']
myiqr = q3 - q1
minimum = summary_stats['min']
maximum = summary_stats['max']
median = summary_stats['50%']
print(summary_stats['mean'])

# Calculate range excluding outliers
mylower_bound = q1 - 1.5 * myiqr
myupper_bound = q3 + 1.5 * myiqr
range_without_outliers = myupper_bound - mylower_bound

print(f"q1 value is {q1}")
print(f"q3 value is {q3}")
print(f"iqr value is {myiqr}")
print(f"minimum value is {minimum}")
print(f"maximum value is {maximum}")
print(f"median value is {median}")
print(f"lower_bound value is {mylower_bound}")
print(f"upper_bound value is {myupper_bound}")
print(f"range_without_outliers value is {range_without_outliers}")

# Add text annotations for summary statistics
# print(help(myplt.text))
myplt.text(0.1, q1 - 3, f'Q1: {q1}', ha='center', va='bottom', color='red')
myplt.text(0.1, q3 + 3, f'Q3: {q3}', ha='center', va='top', color='red')
myplt.text(0.1, q1 + 0.1 * myiqr, f'IQR: {myiqr}', ha='center', va='bottom', color='red')
myplt.text(0.1, minimum - 5, f'Min: {minimum}', ha='center', va='bottom', color='red')
myplt.text(0.1, maximum + 5, f'Max: {maximum}', ha='center', va='top', color='red')
myplt.text(0.1, median + 2, f'Median: {median}', ha='center', va='bottom', color='red')
myplt.text(0.1, myupper_bound + 2, f'Range (no outliers): {range_without_outliers}', ha='center', va='bottom', color='red')

# Set plot title
myplt.title('Violin Plot with Summary Statistics')

# Add grid
myplt.grid(axis='y', linestyle='--', alpha=0.7)

# Show the plot
myplt.show()
```

输出：

```
q1 value is 90.25
q3 value is 103.0
iqr value is 12.75
minimum value is 80.0
maximum value is 150.0
median value is 96.0
lower_bound value is 71.125
upper_bound value is 122.125
range_without_outliers value is 51.0
```

请参考下图以更好地理解：

![](img/Fig13_12.jpg)

图 13.12：小提琴图详细数据表示

注意：前面的代码包含在（程序名：`Chap13_Example13.6.py`）中。




这段 Python 代码利用 Seaborn 和 Matplotlib 库，为运动数据集中的脉搏数据创建了一个小提琴图。代码使用 Seaborn 的`load_dataset()`函数加载数据集，并生成小提琴图以可视化脉搏值的分布情况。随后，代码计算了多种汇总统计量，包括第一四分位数（Q1）、第三四分位数（Q3）、四分位距（IQR）、最小值、最大值和中位数。此外，它还基于`1.5*IQR`准则计算了排除异常值后的范围。计算出的数值被打印出来以供参考。Matplotlib 库用于向小提琴图添加文本注释，显示计算出的统计量。图表被赋予标题“带汇总统计的小提琴图”，并添加了网格以增强可视化效果。最终显示的图表标注了汇总统计信息，以便更好地解读。

此处，中位数更靠近箱体的下端，这意味着中位数左侧的数据点较为集中，而右侧的数据点则较为分散。总体而言，脉搏列的分布呈正偏态，因为箱体上端的须线更长。

此处，脉搏列的均值为 99.7，大于中位数。很明显，由于脉搏列中存在较大值，分布的尾部将均值向右拉动。因此，与中位数相比，均值受极端值的影响更大。

小提琴图用于比较不同类别的分布。让我们通过以下代码`Chap13_Example13.7.py`来探索另一个泰坦尼克号数据集的例子：

```python
import seaborn as mysns

import matplotlib.pyplot as myplt

my_dataset = mysns.load_dataset('titanic')

mysns.violinplot(data=my_dataset, x='age',y='sex',hue='alive')

myplt.title('Violin Plot with comparison of different categories')

myplt.show()
```

输出：

![](img/Fig13_13.jpg)

图 13.13：比较不同类别小提琴图

注意：前面的代码包含在（程序名：`Chap13_Example13.7.py`）中。

从图 13.13 中，蓝色的小提琴图代表已死亡的男性和女性的性别类别。另一方面，橙色的小提琴图代表存活者的性别类别。

如果我们提供`inner`参数值，例如`points`，如以下代码行所示：

```python
mysns.violinplot(data=my_dataset, x='age',y='sex',hue='alive', inner='points')
```

分布中的所有数据点都将被显示出来，我们可以观察到数据集中数据点的不同值，如下图所示：

![](img/Fig13_14.jpg)

图 13.14：内部参数值为 points 的小提琴图

如果我们不希望显示点或箱线图，则将`inner`参数设置为`None`。

## Seaborn 中的折线图

在 Seaborn 中，折线图是一种使用直线连接数据点的图形表示方法，便于在二维上下文中进行可视化。它特别有助于显示时间序列或连续区间内数据的模式和趋势。Seaborn 中的`lineplot()`函数用于构建折线图。

折线图适用的场景包括：

*   时间序列数据：通常使用折线图绘制，其中感兴趣的变量绘制在 y 轴上，时间表示在 x 轴上。
*   趋势分析：可以使用折线图发现数据趋势。通过观察线条的斜率和方向，可以轻松识别出增长、下降或变化的模式。
*   比较：折线图使得比较多条线变得简单，有助于发现不同组别或条件之间存在差异或相似的趋势。
*   插值：为了提供数据的平滑表示；折线图可用于估算已知数据点之间的值。
*   相关性与关系：为了查看两个变量如何相互关联，并理解一个变量的变化如何影响另一个变量的变化，可以使用折线图。

在 Seaborn 中何时使用折线图取决于用户拥有的数据性质以及他们想要获得的洞察。

这对于识别连续或顺序数据（如时间序列）中的趋势和模式非常有效。如果用户希望比较不同组别或处理分类数据，条形图或箱线图等图表可能更合适。

请参考以下语法以更好地理解：

```python
lineplot(data=None, *, x=None, y=None, hue=None, size=None, style=None, units=None, palette=None, hue_order=None, hue_norm=None, sizes=None, size_order=None, size_norm=None, dashes=True, markers=None, style_order=None, estimator='mean', errorbar=('ci', 95), n_boot=1000, seed=None, orient='x', sort=True, err_style='band', err_kws=None, legend='auto', ci='deprecated', ax=None, **kwargs)
```

观察以下代码`Chap13_Example13.8.py`中的代码行，以演示如何使用 seaborn 绘制折线图：

```python
import seaborn as mysns

import matplotlib.pyplot as myplt

my_dataset = mysns.load_dataset('iris')

#print(help(mysns.lineplot))

# Create a lineplot

mysns.lineplot(data=my_dataset, x="sepal_length", y="petal_length", hue="species") # F1

# Display the plot

myplt.show()
```

输出：

![](img/Fig13_15.jpg)

图 13.15：使用鸢尾花数据集绘制的折线图

注意：前面的代码包含在（程序名：`Chap13_Example13.8.py`）中。

我们将解释带有标签名`#F1`的代码行。

该代码从`mysns`模块调用`lineplot`函数。`data`参数设置为`my_dataset`，这是用于绘图的数据集。`x`参数设置为`sepal_length`，表示数据集中`sepal_length`列的值将绘制在 x 轴上。`y`参数设置为`petal_length`，表示数据集中`petal_length`列的值将绘制在 y 轴上。`hue`参数设置为`species`，表示不同的物种将在图中用不同的颜色区分。代码执行并根据指定的参数生成折线图。

## Seaborn 中的散点图

散点图是两个连续变量之间相关性的图形表示。在 Seaborn 中，可以使用`scatterplot()`函数创建散点图，请参考以下语法：

```python
scatterplot(data=None, *, x=None, y=None, hue=None, size=None, style=None, palette=None, hue_order=None, hue_norm=None, sizes=None, size_order=None, size_norm=None, markers=True, style_order=None, legend='auto', ax=None, **kwargs)
```

当您想了解两个变量之间的相关性或模式时，散点图非常有用。它们在识别数据中的趋势、聚类、异常值或其他任何模式方面特别有效。

以下是散点图的一些常见用例：

*   相关性分析：散点图可以帮助用户确定两个变量之间关系的强度和方向。例如，您可以使用散点图来研究温度变化如何影响冰淇淋销售。
*   异常值检测：散点图可以帮助识别数据中的异常值。异常值是显著偏离整体模式的数据点。通过将数据可视化为散点图，您可以轻松发现任何异常观察值。
*   聚类分析：散点图可用于识别数据中的聚类或组别。通过检查图中点的分布，您可以识别出任何不同的组别或模式。
*   组间比较：散点图可以比较两个组或类别。通过为每个组使用不同的颜色或标记，您可以轻松区分它们，并观察它们关系中的任何差异或相似之处。



总而言之，散点图提供了两个变量之间相关性的可视化描述，使用户能够根据图中观察到的模式获得洞察并做出明智的决策。

请观察以下代码行 `Chap13_Example13.9.py`，该代码演示了如何使用 seaborn 创建散点图：

```python
import seaborn as mysns
import matplotlib.pyplot as myplt

my_dataset = mysns.load_dataset('iris')

#print(help(mysns.scatterplot))

# set the style as whitegrid
mysns.set(style="whitegrid") # Set the style of the plot

# Usage of seaborn's scatterplot function
'''
This line of code is creating a scatter plot using Seaborn, where the x-axis represents sepal length,
the y-axis represents sepal width, points are colored based on the species, and different marker styles
are used for different species. This allows for the visualization of the relationships between
sepal length and width while distinguishing the data points by species.
'''
mysns.scatterplot(x="sepal_length", y="sepal_width", data=my_dataset, hue="species", style="species")

# Set plot labels and title
myplt.title("Scatter Plot of Sepal Length vs Sepal Width")
myplt.xlabel("Sepal Length (cm)")
myplt.ylabel("Sepal Width (cm)")

# Display the plot
myplt.show()
```

输出：

![](img/Fig13_16.jpg)

图 13.16：使用鸢尾花数据集绘制的散点图

注意：前面的代码在（程序名：`Chap13_Example13.9.py`）中有所介绍。

## seaborn 中的联合图

seaborn 中的联合图是一种统计可视化图表，它结合了多种图表类型，以全面展示两个变量之间的关系。它通常包含一个散点图来可视化变量的联合分布，以及边际直方图或核密度图来显示每个变量的单变量分布。联合图的主要目的是同时探索相关性、分布和单个变量的特征。通过此图，可以在一个图形中同时展示单变量和双变量图。单变量图关注一个变量，显示数据中的任何模式。双变量图探索两个变量之间的关系并描述其关联性。默认情况下，`jointplot()` 函数会生成一个散点图，并在图形的顶部和右侧边缘放置两个直方图。

请参考以下语法以获取清晰说明：

```
jointplot(data=None, *, x=None, y=None, hue=None, kind='scatter', height=6, ratio=5, space=0.2, dropna=False, xlim=None, ylim=None, color=None, palette=None, hue_order=None, hue_norm=None, marginal_ticks=False, joint_kws=None, marginal_kws=None, **kwargs)
```

主图展示了因变量 `y` 和自变量 `x` 之间的关系。此外，一个水平边际图位于双变量图的顶部，表示自变量 `x` 的分布。还有一个垂直边际图位于双变量图的右侧边缘，显示因变量 `y` 的分布。

以下是 seaborn 中联合图有用的一些原因：

*   **可视化关系：** 联合图有助于理解两个变量之间的关联。中心的散点图清晰地展示了变量的联合分布情况，显示出模式和趋势。
*   **探索相关性：** 通过检查散点图，你可以了解两个变量之间的相关性。沿对角线集中的模式可能表示正相关，而分散的模式可能表示较弱或没有相关性。
*   **单变量分布：** 联合图两侧的边际直方图或核密度图提供了对每个变量单独分布的见解。这对于理解每个变量的独立特征非常有价值。
*   **异常值检测：** 联合图可以帮助识别数据中的异常值和异常情况，尤其是在双变量分布的背景下。
*   **自定义和灵活性：** Seaborn 的联合图提供了自定义选项，允许你根据自己的偏好调整图表的外观。你可以为边际分布选择不同类型的图表，调整配色方案等。

以下几点将帮助你了解何时使用联合图：

*   **探索性数据分析（EDA）：** 联合图在数据分析的探索阶段特别有用，当你想要快速可视化两个变量之间的关系时。
*   **比较分布：** 当我们想要同时比较两个变量的分布时，联合图提供了一种简洁的方法。
*   **理解相关性：** 如果我们有兴趣理解两个变量之间的相关性并探索它们的值如何相关，联合图是一个有用的工具。
*   **数据呈现：** 联合图可用于演示文稿或报告中，以视觉上吸引人的方式传达两个变量的联合分布和边际分布信息。

总而言之，seaborn 中的联合图是一种多功能的工具，用于可视化两个变量之间的关系，使其在各种数据分析场景中都很有价值，尤其是在数据科学项目的探索阶段。

请观察以下代码行 `Chap13_Example13.10.py`，该代码演示了如何使用 seaborn 创建联合图：

```python
import seaborn as mysns
import matplotlib.pyplot as myplt

my_dataset = mysns.load_dataset('iris')

#print(help(mysns.jointplot))

mysns.jointplot(x="sepal_length", y="sepal_width", data=my_dataset, hue="species")

# Set plot labels and title
myplt.title("Joint Plot of Sepal Length vs Sepal Width")
myplt.xlabel("Sepal Length (cm)")
myplt.ylabel("Sepal Width (cm)")

# Display the plot
myplt.show()
```

输出：

![](img/Fig13_17.jpg)

图 13.17：使用鸢尾花数据集绘制的联合图

注意：前面的代码在（程序名：`Chap13_Example13.10.py`）中有所介绍。

这段 Python 代码利用 seaborn 生成鸢尾花数据集的联合图，具体研究了鸢尾花花萼长度和花萼宽度之间的相关性。seaborn 库被导入为 `mysns`，鸢尾花数据集被加载到变量 `my_dataset` 中。然后使用 `jointplot()` 函数生成联合图，其中 x 轴代表花萼长度，y 轴代表花萼宽度，点的颜色根据鸢尾花的物种进行着色。`hue` 参数允许在图中用不同颜色区分不同的物种。随后，使用 matplotlib（`myplt`）设置了标题、x 轴标签和 y 轴标签，表明该图展示了花萼长度和宽度的联合分布。最后，调用 `show()` 函数来显示生成的联合图。这种可视化方式有助于同时探索两个变量的相关性、分布和个体特征，从而深入了解不同种类鸢尾花花萼长度和宽度之间的关系。

在此场景中，主图由散点图组成，而密度图则沿着两个边缘放置，分别展示了 `hue` 变量三个级别的数据分布。我们可以看到以不同颜色绘制的这三个 `hue` 参数级别的密度曲线。

现在，假设我们在上面的代码行中将 `kind` 参数传递为 `reg`，并移除 `hue` 参数，因为目前不支持将 `hue` 与 `kind='reg'` 一起使用。同时，我们在这里也移除了 `title()` 函数：

```python
mysns.jointplot(x="sepal_length", y="sepal_width", data=my_dataset,kind='reg')
```

输出：

![](img/Fig13_18.jpg)

图 13.18：使用鸢尾花数据集和 `kind` 参数绘制的联合图



在此，散点图上已绘制了一条回归线，它本质上就是最佳拟合线，直观地展示了因变量与一个自变量之间的关系。这条线的绘制方式使其尽可能地接近图中的所有数据点。我们可以在散点图上轻松找出那些远离回归线的异常值。我们可以观察到，该散点图中存在许多异常值。此外，我们将在即将推出的机器学习书籍中对此进行讨论。

## Seaborn 中的分面网格

`FacetGrid`是 seaborn 库中的一个类，它便于创建排列在网格中的多个图形，每个图形对应于基于一个或多个分类变量值的数据子集。它是一个特别有用的类，通过将复杂数据集分解为更小、更易于管理的子集来可视化其中的关系。

以下是 Seaborn 中`FacetGrid`的主要特性和用途：

*   子图网格：`FacetGrid`允许用户创建一个子图网格，其中每个子图代表基于分类变量值的不同数据子集。

*   分类变量：它旨在与分类变量良好配合，能够为分类变量的不同级别或组合创建图形网格。

当在 Seaborn 的分面网格中使用条件变量时，该变量的不同级别将对应于数据的每个子集。数据集将根据类别进行划分。假设分类变量是`sex`，那么通过将分类变量设置为`Male`将提取`subset1`，设置为`Female`将提取`subset2`。图形的数量取决于该变量的级别数。

如果条件变量是数值型的，其值将被组织到分箱中，每个分箱代表一个不同的子集。因此，数值变量`size`中的不同值，例如 2、3、4、5 等，将被分组到分箱中，每个分箱代表一个子集。

*   条件图：`FacetGrid`通常用于创建条件图，其中数据被划分为子集，并为每个子集创建单独的图形。这对于理解关系或模式如何在不同类别间变化非常有用。

*   自定义和灵活性：`FacetGrid`在自定义方面提供了灵活性。用户可以将不同的图形映射到网格上，指定行和列分面的变量，并自定义单个图形的外观。

*   配对图和多变量分析：`FacetGrid`通常用于创建配对图，其中多个变量在网格的不同分面中同时进行比较。这在探索多个变量之间的交互作用时尤其有价值。

请遵循以下要点，以了解何时应在 Seaborn 中使用`FacetGrid`：

*   跨类别探索关系：当用户希望检查两个变量之间的相关性如何随第三个变量的不同类别或级别变化时。

*   比较多个条件：如果用户有一个包含多个条件类别的数据集，并希望比较这些条件下的分布或关系，`FacetGrid`是一个强大的工具。

*   多变量分析：当处理包含多个变量的数据集时，`FacetGrid`有助于创建网格布局，允许用户同时比较和分析多个变量。

*   配对图和散点图：用于创建配对图或散点图，用户希望在结构化的网格布局中观察多对变量之间的关系。

总之，Seaborn 中的`FacetGrid`用于基于分类变量的值创建子图网格，提供了一种有效的方法来探索和比较数据集不同子集内的关系。它在数据可以自然地划分为类别，并且希望独立分析或可视化这些类别的场景中特别有用。Seaborn 中的`FacetGrid()`函数用于创建独立的图形。

请参考以下语法以获取清晰说明：

```
FacetGrid(data, *, row=None, col=None, hue=None, col_wrap=None, sharex=True, sharey=True, height=3, aspect=1, palette=None, row_order=None, col_order=None, hue_order=None, hue_kws=None, dropna=False, legend_out=True, despine=True, margin_titles=False, xlim=None, ylim=None, subplot_kws=None, gridspec_kws=None)
```

需要注意的关键点是，在准备好图形后，我们必须使用数据子集将每个分面与绘图函数进行映射。这是通过在`FacetGrid`对象上调用`map`方法来实现的，允许将绘图函数应用于每个分面。这个`map`方法可以接受关键字参数和位置参数。这些参数将通过`map`方法传递给绘图函数。因此，语法如下：

```
FacetGrid.map(self, func, *args, **kwargs)
```

这里，`Facet`的数据子集将应用于每个绘图函数。让我们执行代码`Chap13_Example13.11.py`以更好地理解：

```python
import seaborn as mysns
import matplotlib.pyplot as myplt

my_dataset = mysns.load_dataset('penguins')
# print(help(mysns.FacetGrid))
myfacet_obj = mysns.FacetGrid(data=my_dataset, col="island")
myfacet_obj.map(mysns.histplot, 'bill_length_mm')
myplt.show()
```

输出：

![](img/Fig13_19.jpg)

图 13.19：使用企鹅数据集并绘制“bill_length_mm”直方图的分面网格

注意：前面的代码在（程序名：`Chap13_Example13.11.py`）中有所涵盖。

这里，分面以直方图的形式绘制了三个子集。总之，该代码使用 Seaborn 的`FacetGrid`创建了一个直方图网格，每个直方图代表特定岛屿上企鹅喙长度的分布。这允许直观地比较不同岛屿上喙长度分布的差异。使用`histplot()`函数创建直方图，并使用 matplotlib 显示生成的网格。这种类型的可视化对于理解数据集中不同类别或条件下数值变量的分布非常有用。我们将重点关注以下三行代码：

*   `my_dataset = mysns.load_dataset('penguins')`：它将企鹅数据集（Seaborn 中的一个内置数据集）加载到变量`my_dataset`中。该数据集包含有关各种企鹅物种的信息，包括它们的喙部测量数据。

*   `myfacet_obj = mysns.FacetGrid(data=my_dataset, col="island")`：它创建一个名为`myfacet_obj`的`FacetGrid`对象。该对象将用于生成一个子图网格，其中每个子图对应于数据集中`island`列的不同值。网格将按列排列。

*   `myfacet_obj.map(mysns.histplot, 'bill_length_mm')`：它将 seaborn 的`histplot`函数映射到`FacetGrid`上。这意味着将在网格的每个子图中绘制`bill_length_mm`变量的直方图，数据根据`island`列的值进行划分。

现在，我们甚至可以根据列和行对数据集进行子集划分。`FacetGrid`函数具有`row`和`col`参数，用于指定行名和列名。图形将被划分为多个分面，对应于分类变量的级别，如以下代码`Chap13_Example13.12.py`所示：

```python
import seaborn as mysns
import matplotlib.pyplot as myplt

my_dataset = mysns.load_dataset('penguins')
myfacet_obj = mysns.FacetGrid(data=my_dataset, row="island", col='sex')
myfacet_obj.map(mysns.histplot, 'bill_length_mm')
myplt.show()
```

输出：

![](img/Fig13_20.jpg)

图 13.20：使用鸢尾花数据集的联合网格

注意：前面的代码在（程序名：`Chap13_Example13.12.py`）中有所涵盖。




在上述代码中，变量 `island` 和 `sex` 分别有三个和两个类别。网格将为分类变量的每种组合拆分为六个子图。让我们分解这三行代码，参考以下要点：

*   `my_dataset = mysns.load_dataset('penguins')`，这一行使用 seaborn 库中的 `load_dataset` 函数加载企鹅数据集。该数据集包含关于不同企鹅物种的信息，包括喙长、鳍长、体重等测量值。加载的数据集存储在变量 `my_dataset` 中。

*   `myfacet_obj = mysns.FacetGrid(data=my_dataset, row="island", col='sex')`，这一行创建一个名为 `myfacet_obj` 的 `FacetGrid` 对象。`FacetGrid` 是 seaborn 的一个类，用于根据分类变量的值创建子图网格。

*   `data` 参数指定要使用的数据集（本例中为 `my_dataset`）。

*   `row` 参数设置为 `island`，表示子图网格将按数据集中 `island` 列的值进行组织。

*   `col` 参数设置为 `sex`，表示网格中将为数据集 `sex` 列的每个唯一值创建列。

*   `myfacet_obj.map(mysns.histplot, 'bill_length_mm')`，这一行将 seaborn 的 `histplot` 函数映射到 `FacetGrid` 对象（`myfacet_obj`）上。

*   `histplot` 函数用于创建直方图。在本例中，它将创建 `bill_length_mm` 变量的直方图。

*   子图网格将被直方图填充，每个子图将代表 `island`（行）和 `sex`（列）列值的组合。

总而言之，这三行代码加载了企鹅数据集，创建了一个按 `island` 行和 `sex` 列组织的 `FacetGrid` 对象，然后使用 `histplot` 函数在网格的每个子图中生成 `bill_length_mm` 变量的直方图。这种类型的可视化允许您探索不同岛屿和性别企鹅喙长的分布情况。网格结构有助于根据指定的分类变量比较这些分布。

因此，至此我们结束了本章内容。在下一章关于将 ChatGPT 与此库结合使用的部分，我们将介绍如何将此 ChatGPT 与条形图等其他图表集成，并提供更多示例。

结论

在本章中，我们最初见证了随着章节的推进，读者在创建 Seaborn 中各种高级图表方面变得熟练。从 KDE 图，我们探索了单变量分布，到结合了箱线图和 KDE 图特点的提琴图，读者现在掌握了一系列用于细致数据探索的工具。本章的高潮在于赋能读者驾驭 Seaborn 的广泛功能，从绘制折线图以展示趋势，散点图以可视化变量关系，联合图在单个网格中融合多种图表类型，到基于分类变量创建子图网格的 FacetGrid。本质上，本章实现了其目标：提供对基本统计概念的全面理解，揭示 Seaborn 的功能，并使读者熟悉一系列旨在有效数据探索和展示的图表。掌握了这些知识，读者现在已准备好利用 Seaborn 的功能，将数据集转化为有意义的视觉叙事，从而获得有价值的见解。本章不仅传授技术技能，还培养了对数据可视化艺术与科学的欣赏，最终为踏上数据分析之旅的人们培养了一种数据敏感的思维方式。

在下一章中，我们将使用 ChatGPT 提示集成数据科学库。我们将学习如何通过编写实际所需的提示来使用 ChatGPT 获取答案。

要点回顾

*   Seaborn 中的 KDE 图利用核密度估计来平滑地表示连续数据的潜在分布，有助于理解数据分布的形状。

*   Seaborn 中的提琴图结合了箱线图和 KDE 的特点，以显示数据在不同水平上的分布，使其适合同时可视化中心趋势和离散程度。

*   Seaborn 中的折线图显示由直线连接的数据点，适用于展示随时间或其他有序类别的趋势和模式。

*   Seaborn 中的散点图：在二维平面上显示单个数据点，最适合描绘两个连续变量之间的关系。

*   Seaborn 中的联合图结合多种图表以可视化两个变量之间的关系，同时显示散点图、直方图和回归线。

*   Seaborn 中的分面网格将数据划分为子集进行单独可视化，便于比较不同子集并探索分类变量内的模式。

问题

1.  KDE 图的目的是什么？它与直方图有何不同？

2.  解释 Seaborn 中的核密度估计过程。

3.  何时会选择提琴图而不是箱线图？

4.  描述 Seaborn 中提琴图的结构。

5.  在哪些情况下，折线图更适合数据可视化？

6.  Seaborn 如何处理折线图的创建？

7.  从散点图中可以得出哪些信息？

8.  讨论 Seaborn 中可用于自定义散点图的参数。

9.  联合图如何结合多种类型的可视化？

10. 提供联合图特别有用的场景示例。

11. 解释 Seaborn 中分面网格的概念。

12. 分面网格在数据探索和展示方面有哪些优势？

加入我们的书籍 Discord 空间

加入书籍的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

[`discord.bpbonline.com`](https://discord.bpbonline.com)

![](img/fm1.png)

# 第 14 章 使用 ChatGPT 提示集成数据科学库

引言

ChatGPT 是 OpenAI 生成式预训练 Transformer (GPT) 模型的一个专门变体，擅长为对话上下文生成类似人类的文本响应。其神经网络架构经过大量文本数据训练，有助于完成诸如为基于文本的应用程序（如分类和情感分析）进行数据增强等任务。此外，ChatGPT 为对话式 AI 系统和虚拟助手提供支持，并促进文本生成和摘要任务，满足从客户支持到创意写作的广泛需求。其通过微调实现的适应性使其能够更深入地理解语言细微差别，使其成为各种数据科学和机器学习项目中的宝贵资产，尽管其使用频率因项目需求而异。

在数据科学中，ChatGPT 可用于生成文本数据、回答有关数据分析的问题，或以更易理解的方式解释复杂概念等任务。在数据科学中使用此工具的频率取决于项目的具体需求以及您需要基于文本的任务或解释帮助的频率。在本章中，我们将讨论如何将 ChatGPT 与数据科学库结合使用。

结构

在本章中，我们将讨论以下主题：

*   用于探索数据科学库的 ChatGPT 提示

*   向 ChatGPT 查询使用数据科学库的 Python 代码

*   使用 Python 错误信息向 ChatGPT 提问

*   使用 ChatGPT 制作数据科学库速查表

*   通过 ChatGPT 查询 Python 代码的初学者挑战





## 目标

本章将涵盖相关主题，旨在向读者阐明 ChatGPT 在探索开源数据科学库方面的多样化应用。首先，它旨在指导用户为 ChatGPT 制定有效的提示词，针对每个库（包括 `numpy`、`scipy`、`matplotlib`、`pandas`、`polars` 和 `seaborn`）进行定制，以提取有价值的见解和编码解决方案。我们将涵盖各种主题，包括利用 ChatGPT 生成富有洞察力的提示词和查询来探索数据科学库，寻求使用这些库的 Python 代码协助，协作生成全面的速查表，以及解决新手用户面临的挑战。通过提供实用的指导和见解，本章致力于赋能读者，使其在利用 ChatGPT 作为学习旅程中的宝贵资源的同时，提升其在数据分析和可视化任务中的熟练程度。

## 用于探索数据科学库的 ChatGPT 提示词

在开始使用 ChatGPT 提示词探索数据科学库之前，我们应首先了解 ChatGPT 提示词的含义。ChatGPT 提示词是模型生成响应的初始线索或上下文。它的功能类似于向模型呈现一个查询、陈述或场景，模型据此生成逻辑回复。提示词有助于人工智能（AI）理解用户的意图并制定相应的内容。例如，如果我们要求 ChatGPT 总结一篇新闻文章，提示词将是文章的文本或我们想要总结内容的简要描述。同样，如果我们要求 ChatGPT 提供一个创意写作提示，我们可能会提供一些初始细节或场景作为提示。

本质上，提示词作为 AI 模型的输入或刺激，引导其生成与给定上下文相关且连贯的响应。

在本主题中，我们将编写 ChatGPT 提示词及其回复。现在，我们将通过提出一些 ChatGPT 提示词来探索每个数据科学库：

*   ChatGPT 提示词 1：在 Python 的 AI 应用背景下，使用 `numpy` 库进行数值计算的关键功能和优势是什么？

*   ChatGPT 回复 1：Numpy 是 Python 数值计算的基石库，拥有众多针对 AI 应用需求量身定制的功能。它对多维数组和矩阵的支持，加上大量的数学函数，简化了 AI 任务中固有的复杂计算，包括矩阵运算、线性代数和统计分析。

值得注意的是，numpy 优化的向量化操作比传统的 Python 列表提供了更优越的性能，使其在处理大规模数据集和计算密集型 AI 任务时不可或缺。它与 `SciPy`、`pandas` 和 `scikit-learn` 等其他 Python 库的无缝集成，进一步增强了其在多样化 AI 工作流中的实用性。

Numpy 的广播功能允许对不同形状的数组进行隐式的逐元素操作，有助于编写简洁且富有表现力的代码，特别是在数据操作和预处理任务中。

此外，其丰富的随机数生成器集合有助于合成对训练和评估机器学习模型至关重要的数据集。凭借强大的索引和切片功能，numpy 能够高效地提取和操作数据，为模型训练前的数据预处理奠定基础。

本质上，NumPy 成为 AI 从业者工具库中不可或缺的资产，在数值计算任务中提供了无与伦比的通用性、性能和效率。

因此，从之前的回复中，我们看到 ChatGPT 如何回复关于 `numpy` 的查询，因为我们特别关注询问在 Python AI 中使用 `numpy` 库进行数值计算的关键功能和优势。所以，基于我们具体的查询，ChatGPT 给出了切题的回答。请参考另一个提示词以更好地理解：

*   ChatGPT 提示词 2：作为 Python 新手，我渴望探索 `Scipy` 库。您能否向我介绍 `Scipy`，概述其突出特点，并将其与 `NumPy` 区分开来？如果您能以简洁的表格形式呈现这些信息，那就太好了。

*   ChatGPT 回复 2：

    | Scipy | Numpy |

    | --- | --- |

    | 扩展了超出数组操作的功能。 | 主要专注于数组操作和基本线性代数运算。 |

    | 为科学和技术计算任务提供专门的函数。 | 提供数值计算的基础工具。 |

    | 包含用于优化、积分、插值、信号处理等的模块。 | 专注于数学运算、数组操作和线性代数。 |

    | 为线性代数、统计和稀疏矩阵操作提供高效的数值例程。 | 提供高效的数组操作和数学函数。 |

    | 通过提供额外的科学计算功能来补充 numpy。 | 作为 Python 数值计算的基础库。 |

表 14.1：ChatGPT 提示词回复

此表提供了 `scipy` 和 `numpy` 之间的简洁比较，突出了它们的主要特点和差异，这对于 Python 新手且对学习 `scipy` 库感兴趣的人会有所帮助。

在后续主题中，我们将看到如何在使用所有这些数据科学库时遇到逻辑障碍时，使用 ChatGPT 编写给定的 Python 代码。让我们再举一个例子：

*   ChatGPT 提示词 3：您能否概述一下 `Matplotlib`，重点介绍其核心功能以及它使用户能够创建的各种图表类型？

*   ChatGPT 回复 3：Matplotlib 是一个强大的 Python 库，用于创建静态、交互式和出版物质量的可视化图表。其核心功能包括创建各种图表的能力，例如折线图、散点图、条形图、直方图、饼图等。Matplotlib 为用户提供了广泛的自定义选项，用于控制颜色、标签、标题、坐标轴限制和样式等方面，允许创建高度定制且视觉吸引力强的图表。此外，matplotlib 支持多种输出格式，包括便携式网络图形（PNG）、便携式文档格式（PDF）、可缩放矢量图形（SVG）和封装式 PostScript（EPS），使其适用于基于网络和基于印刷的应用程序。它与 `NumPy` 和 `Pandas` 等其他库的集成进一步增强了其功能，实现了无缝的数据操作和可视化。总的来说，matplotlib 是数据科学、机器学习、金融和科学研究等领域数据可视化任务的重要工具，使用户能够有效地传达其数据的见解和趋势。

因此，在这个 ChatGPT 中，我们询问了 `matplotlib` 的概述、其核心功能和各种图表类型。让我们参考另一个例子：

*   ChatGPT 提示词 4：您能否提供关于 `Pandas` 的深入概述，包括其数据结构，以及用于数据操作和分析的常见操作？（约 60 个单词）

*   ChatGPT 回复 4：Pandas 是一个用于数据操作和分析的 Python 库。其核心数据结构是 `Series`（一维）和 `DataFrame`（二维）。关键功能包括数据加载、清理、操作和分析。常见操作包括索引、选择、分组、聚合、合并和重塑数据。Pandas 简化了复杂的数据任务，因其易用性和多功能性而广泛应用于数据科学领域。





在这个 ChatGPT 提示词中，我们将单词使用限制在 60 个左右，看看 ChatGPT 如何巧妙地将其限制在 59 个词。你可以检查一下。因此，根据你的字数限制，我们可以约束答案。如果你移除单词提示，它可能会用详细的、明智的解释来回答要点。

现在，观察另一个关于 Polars 的 ChatGPT 提示词：

*   ChatGPT 提示词 5：你能提供一个 Polars 和 Pandas 的比较吗，重点关注它们的功能、性能和用法？请以结构化的表格形式呈现信息，突出两个库之间的异同。（约 200-300 词）

*   ChatGPT 回复 5：以下是 Polars 和 Pandas 的全面比较，以结构化的表格形式呈现：

    | 功能 | Polars | Pandas |

    | --- | --- | --- |

    | 性能 | 针对速度和内存效率进行了优化，特别适用于大型数据集和并行处理。支持多线程和多核操作以实现更快的计算。 | 通常比 Polars 慢，尤其是在处理大型数据集时。主要在单线程环境中运行。 |

    | 数据结构 | 使用类似于 Pandas 的数据框，提供类似的数据操作和分析功能。 | 以数据框作为核心数据结构，允许灵活的数据处理和操作。 |

    | 功能 | 提供广泛的数据操作功能，包括索引、选择、过滤、分组、聚合和连接。提供处理缺失数据和执行高级计算的高效方法。 | 提供全面的数据操作、分析和可视化功能。支持各种操作，如索引、选择、过滤、分组、聚合、合并和数据重塑。 |

    | API 一致性 | 致力于 API 设计的一致性，旨在为从 Pandas 过渡的用户提供熟悉的界面。 | 以其一致且直观的 API 设计而闻名，使用户易于学习和使用。 |

    | 并行处理 | 从设计之初就考虑了并行处理，允许跨多个线程或核心进行高效的数据处理。 | 对并行处理的支持有限，主要在单线程环境中运行。 |

表 14.2：ChatGPT 提示词回复四

从上面 ChatGPT 的逐点回复中，我们可以得出结论：Polars 和 Pandas 都是强大的数据操作和分析库，各自提供了一套优势。虽然 Polars 在性能和并行处理能力方面表现出色，但 Pandas 拥有全面的生态系统和用户友好的 API。两者之间的选择最终取决于项目的具体要求以及性能与生态系统支持之间的理想平衡。这个提示词是专门提出的，以便将我们关于 Pandas 和 Polars 所学的内容进行简要比较。现在，观察下一个提示词：

*   ChatGPT 提示词 6：你能告诉我何时选择 Seaborn 或 Matplotlib 进行数据可视化吗？

*   ChatGPT 回复 6：在 Seaborn 和 Matplotlib 之间进行数据可视化选择取决于几个因素，包括可视化需求的复杂性、你对每个库的熟悉程度，以及你对自定义与易用性的偏好。以下是一些帮助你决定的指导原则：

    选择 Seaborn，如果：

    *   统计可视化：你需要创建复杂的统计可视化，如分布图、回归图或分类图。Seaborn 提供了专门为此类任务设计的高级函数，使得用最少的代码生成信息丰富的图表变得更容易。

    *   默认美学：你优先考虑具有悦目默认样式和调色板的视觉吸引力图表。Seaborn 带有吸引人的默认设置，允许你无需大量自定义即可创建专业外观的图表。

    *   与 Pandas 集成：你正在使用 Pandas 数据框，并需要用于数据操作和可视化的无缝集成。Seaborn 与 Pandas 配合良好，允许将数据框对象直接输入到绘图函数中。

    选择 Matplotlib，如果：

    *   灵活性和自定义：你需要对图表的各个方面进行完全控制，从坐标轴到颜色再到注释。Matplotlib 提供了广泛的自定义选项，使其适合创建高度定制和复杂的可视化。

    *   通用绘图：你需要创建超出统计可视化的各种图表，如 3D 图、极坐标图或动画。Matplotlib 为各种类型的图表和应用提供了更广泛的绘图函数。

    *   高级绘图要求：你需要创建专门的图表或实现 Seaborn 不直接支持的自定义绘图逻辑。Matplotlib 提供了一个更底层的 API，允许使用更高级的绘图技术和自定义。

    因此，从上面的 ChatGPT 回复中，选择 Seaborn 是因为其易用性、统计可视化能力和默认美学。选择 Matplotlib 是因为其灵活性、自定义选项和更广泛的绘图函数。最终，最佳选择取决于你特定的可视化需求和偏好。

向 ChatGPT 查询使用数据科学库的 Python 代码

现在，让我们探索一些 ChatGPT 提示词，我们将要求它在使用数据科学库的同时编写 Python 代码：

*   ChatGPT 提示词 7：编写一个 Python 代码来创建 3 个 ndarray 对象。我想将这些多个 ndarray 对象保存到二进制文件中，并从文件中读取和显示 ndarray 对象。使用 2 种不同的方法来实现此结果。

*   ChatGPT 回复 7：代码将在`Chap14_Example14.1.py`和`Chap14_Example14.2.py`中介绍：

    ```python
    # 使用 Pickling 方法-1

    import pickle

    import numpy as np

    # 创建三个 NumPy ndarray 对象

    array1 = np.array([[1, 2, 3], [4, 5, 6]])

    array2 = np.array([[7, 8, 9], [10, 11, 12]])

    array3 = np.array([[13, 14, 15], [16, 17, 18]])

    # 使用 Pickle 将 ndarray 对象保存到二进制文件

    with open('arrays_pickle.bin', 'wb') as f:

    pickle.dump(array1, f)

    pickle.dump(array2, f)

    pickle.dump(array3, f)

    # 从文件中读取并显示 ndarray 对象

    with open('arrays_pickle.bin', 'rb') as f:

    loaded_array1 = pickle.load(f)

    loaded_array2 = pickle.load(f)

    loaded_array3 = pickle.load(f)

    print("Loaded Array 1:")

    print(loaded_array1)

    print("\nLoaded Array 2:")

    print(loaded_array2)

    print("\nLoaded Array 3:")

    print(loaded_array3)
    ```

    输出：

    ```
    Loaded Array 1:

    [[1 2 3]

    [4 5 6]]

    Loaded Array 2:

    [[ 7 8 9]

    [10 11 12]]

    Loaded Array 3:

    [[13 14 15]

    [16 17 18]]
    ```

    注意：前面的代码在（程序名：`Chap14_Example14.1.py`）中介绍。

    另一种方法在以下 Python 代码片段中提到：`Chap14_Example14.2.py`：

    ```python
    # 使用 NumPy 的 save 和 load 函数方法-2

    import numpy as np

    # 创建三个 NumPy ndarray 对象

    array1 = np.array([[1, 2, 3], [4, 5, 6]])

    array2 = np.array([[7, 8, 9], [10, 11, 12]])

    array3 = np.array([[13, 14, 15], [16, 17, 18]])

    # 使用 NumPy 的 save 函数将 ndarray 对象保存到二进制文件

    np.savez('arrays_npz.npz', array1=array1, array2=array2, array3=array3)

    # 使用 NumPy 的 load 函数从文件中读取并显示 ndarray 对象

    loaded_data = np.load('arrays_npz.npz')

    loaded_array1 = loaded_data['array1']

    loaded_array2 = loaded_data['array2']

    loaded_array3 = loaded_data['array3']

    print("Loaded Array 1:")

    print(loaded_array1)

    print("\nLoaded Array 2:")

    print(loaded_array2)

    print("\nLoaded Array 3:")

    print(loaded_array3)
    ```




输出结果将与 `Chap14_Example14.1.py` 相同。

注意：前面的代码包含在（程序名：`Chap14_Example14.2.py`）中。

从这两种将 NumPy ndarray 对象保存到二进制文件的方法中得出的结论是，它们提供了不同的方法，各有不同的权衡：

*   **Pickle 方法：** 使用 Pickle 进行序列化提供了一种灵活且方便的方式来保存和加载 NumPy 数组。它易于使用，只需最少的代码即可实现。然而，Pickle 的效率可能不如其他序列化方法，并且从不受信任的来源加载 Pickle 文件时可能存在安全问题。

*   **NumPy 的 save 和 load 函数：** 利用 NumPy 的 save 和 load 函数（例如，`np.savez` 和 `np.load`）提供了一种专门为 NumPy 数组量身定制的更专业的方法。它为 NumPy 数组提供了高效的存储和检索，并针对性能进行了优化。但是，保存的文件是特定于 NumPy 的，可能与其他序列化库不兼容。

总之，在 Pickle 和 NumPy 函数之间进行选择取决于易用性、效率、兼容性和安全性要求等因素。两种方法都有其优点，可以根据应用程序的具体需求使用。参考另一个示例：

*   **ChatGPT Prompt8：** 你能提供一个使用 SciPy 进行插值的示例，并解释其在现实场景中的应用吗？请包含一个演示使用 SciPy 进行插值的 Python 代码。

*   **ChatGPT reply8：** 代码将包含在 `Chap14_Example14.3.py` 中：

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.interpolate import interp1d

# Generate sample data representing a time series
time = np.array([0, 1, 2, 3, 4, 5, 6])
temperature = np.array([20, 22, 25, 24, 23, 22, 21])

# Perform linear interpolation
f_linear = interp1d(time, temperature)

# Generate denser time points for plotting the interpolated curve
time_dense = np.linspace(0, 6, 100)
temperature_dense_linear = f_linear(time_dense)

# Plot original data points and interpolated curve
plt.figure(figsize=(8, 6))
plt.scatter(time, temperature, label='Original Data', color='blue')
plt.plot(time_dense, temperature_dense_linear, label='Linear Interpolation', color='orange')
plt.title('Temperature Interpolation')
plt.xlabel('Time (hours)')
plt.ylabel('Temperature (°C)')
plt.legend()
plt.grid(True)
plt.show()
```

输出：

![](img/Figure_14.1.jpg)

图 14.1：描绘温度数据插值可视化的图像

注意：前面的代码包含在（程序名：`Chap14_Example14.3.py`）中。

在这个场景中，我们处理的是在特定时间点收集的温度数据。我们的目标是填补这些测量值之间的空白，以获得任何给定时间的温度估计值。为此，我们采用线性插值，这是一种在已知数据点之间近似值的方法。我们利用 SciPy 的 `interp1d` 函数来执行此插值。然后将生成的插值温度曲线与原始数据点一起绘制，有助于可视化插值过程。插值在时间序列分析、信号处理和图像处理等领域有着广泛的应用，特别是在数据点分布不均匀或缺失，需要估计中间值的情况下。参考以下示例：

*   **ChatGPT Prompt9：** 你能展示一个在 Python 代码中使用 matplotlib 在单个示例中创建简单折线图和条形图吗？

*   **ChatGPT reply9：** 代码将包含在 `Chap14_Example14.4.py` 中：

```python
import numpy as np
import matplotlib.pyplot as plt

# Sample data
x = np.arange(1, 6)
y_line = np.array([3, 5, 7, 4, 6])
y_bar = np.array([8, 6, 9, 7, 5])

# Create a figure and axis object
fig, ax = plt.subplots()

# Plot the line plot
ax.plot(x, y_line, marker='o', linestyle='-', color='b', label='Line Plot')

# Plot the bar plot
ax.bar(x, y_bar, color='r', alpha=0.5, label='Bar Plot')

# Set labels and title
ax.set_xlabel('X-axis')
ax.set_ylabel('Y-axis')
ax.set_title('Line and Bar Plot')

# Add legend
ax.legend()

# Show plot
plt.show()
```

输出：

![](img/Figure_14.2.jpg)

图 14.2：描绘使用 matplotlib 创建折线图和条形图的图像

注意：前面的代码包含在（程序名：`Chap14_Example14.4.py`）中。

在这段代码中，我们创建了两组样本数据（`y_line` 和 `y_bar`），并使用 Matplotlib 的 `plot()` 和 `bar()` 函数将它们绘制在同一图形上。然后我们通过添加标记、线型和颜色来自定义图形。最后，我们设置了坐标轴的标签、图形的标题，并添加了图例以区分折线图和条形图。参考以下示例以更好地理解：

*   **ChatGPT Prompt10：** 提供一个代码片段，展示 pandas 和 polars 之间的区别。

*   **ChatGPT reply10：** 代码将包含在 `Chap14_Example14.5.py` 中：

```python
import pandas as pd
import polars as pl

# Creating a DataFrame/Series
## Pandas
df_pandas = pd.DataFrame({'A': [1, 2, 3, 4, 5], 'B': [6, 7, 8, 9, 10]})
series_pandas = pd.Series([1, 2, 3, 4, 5])

## Polars
df_polars = pl.DataFrame({'A': [1, 2, 3, 4, 5], 'B': [6, 7, 8, 9, 10]})
series_polars = pl.Series([1, 2, 3, 4, 5])

# Accessing data
# Pandas DataFrame
print("Pandas DataFrame:")
print(df_pandas)

# Polars DataFrame
print("\nPolars DataFrame:")
print(df_polars)

# Pandas Series
print("\nPandas Series:")
print(series_pandas)

# Polars Series
print("\nPolars Series:")
print(series_polars)

# Modifying data
## Pandas
df_pandas['C'] = df_pandas['A'] + df_pandas['B']
series_pandas = series_pandas + 1

## Polars
df_polars = df_polars.with_columns([series_polars.rename("C")])
series_polars = series_polars + 1

# Display modified data
print("\nModified Pandas DataFrame:")
print(df_pandas)
print("\nModified Polars DataFrame:")
print(df_polars)
print("\nModified Pandas Series:")
print(series_pandas)
print("\nModified Polars Series:")
print(series_polars)
```

输出：

```
Pandas DataFrame:
   A   B
0  1   6
1  2   7
2  3   8
3  4   9
4  5  10

Polars DataFrame:
shape: (5, 2)
┌─────┬─────┐
│ A   ┆ B   │
│ --- ┆ --- │
│ i64 ┆ i64 │
╞═════╪═════╡
│ 1   ┆ 6   │
│ 2   ┆ 7   │
│ 3   ┆ 8   │
│ 4   ┆ 9   │
│ 5   ┆ 10  │
└─────┴─────┘

Pandas Series:
0    1
1    2
2    3
3    4
4    5
dtype: int64

Polars Series:
shape: (5,)
Series: '' [i64]
[
   1
   2
   3
   4
   5
]

Modified Pandas DataFrame:
   A   B   C
0  1   6   7
1  2   7   9
2  3   8  11
3  4   9  13
4  5  10  15

Modified Polars DataFrame:
shape: (5, 3)
┌─────┬─────┬─────┐
│ A   ┆ B   ┆ C   │
│ --- ┆ --- ┆ --- │
│ i64 ┆ i64 ┆ i64 │
╞═════╪═════╪═════╡
│ 1   ┆ 6   ┆ 1   │
│ 2   ┆ 7   ┆ 2   │
│ 3   ┆ 8   ┆ 3   │
│ 4   ┆ 9   ┆ 4   │
│ 5   ┆ 10  ┆ 5   │
└─────┴─────┴─────┘

Modified Pandas Series:
0    2
1    3
2    4
3    5
4    6
dtype: int64

Modified Polars Series:
shape: (5,)
Series: '' [i64]
[
   2
   3
   4
   5
   6
]
```

注意：前面的代码包含在（程序名：`Chap14_Example14.5.py`）中。



提供的代码片段展示了基本的数据操作任务，例如创建 DataFrame 和 Series、访问数据以及修改数据。通过比较这些任务在`pandas`和`polars`中的实现方式，用户可以深入了解这两个库在语法和功能上的差异。请参考另一个示例以获得更好的理解：

*   ChatGPT 提示 11：你能演示如何在 Python 中使用`seaborn`和`matplotlib`创建散点图吗？请提供一个代码示例，展示如何使用每个库创建散点图，并突出显示它们在语法或功能上的任何差异。

*   ChatGPT 回复 11：代码将在`Chap14_Example14.6.py`中涵盖：

    ```python
    import seaborn as sns
    import matplotlib.pyplot as plt
    import numpy as np

    # Sample data
    np.random.seed(0)
    x = np.random.randn(100)
    y = np.random.randn(100)

    # Scatter plot using Seaborn
    plt.figure(figsize=(6, 3))
    sns.scatterplot(x=x, y=y, color='blue', label='Seaborn')
    plt.title('Seaborn Scatter Plot') # Change title for Seaborn plot
    plt.xlabel('X-axis')
    plt.ylabel('Y-axis')

    # Scatter plot using Matplotlib
    plt.figure(figsize=(6, 3))
    plt.scatter(x, y, color='red', label='Matplotlib')
    plt.title('Matplotlib Scatter Plot') # Change title for Matplotlib plot
    plt.xlabel('X-axis')
    plt.ylabel('Y-axis')

    # Show plots
    plt.show()
    ```

输出将是两张上下排列的图片，首先展示的是使用 Seaborn 绘制的散点图：

![](img/Figure_14.3.jpg)

图 14.3：描绘使用`seaborn`绘制的散点图

下图展示了使用 Matplotlib 绘制的散点图：

![](img/Figure_14.4.jpg)

图 14.4：描绘使用`matplotlib`绘制的散点图

注意：前面的代码在（程序名：`Chap14_Example14.6.py`）中涵盖。

这里，ChatGPT 被要求提供一个关于在 Python 中使用`seaborn`和`matplotlib`库创建散点图的问题。该提示旨在引出一个响应，展示如何使用这两个库创建散点图，并突出显示它们在语法或功能上的任何差异。此提示旨在引导对话讨论使用`seaborn`和`matplotlib`进行数据可视化，并深入了解它们各自的功能。

在我们迄今为止看到的所有 Python 代码中，为了更好地向用户解释代码，已在各个相应位置添加了注释。因此，每当向 ChatGPT 提示某些代码时，默认情况下会在需要的地方编写注释。这是使用 ChatGPT 的好处之一。

使用 Python 错误查询 ChatGPT

现在，我们将看到一些 ChatGPT 提示，其中我们将要求在编写 Python 代码时提供问题的解决方案。

ChatGPT 提示 12：你好 ChatGPT，我尝试使用`np.concatenate`沿行轴连接两个 NumPy 数组，但我收到错误消息`ValueError: all the input arrays must have same number of dimensions`。

以下是代码片段：

```python
import numpy as np

# Arrays
arr1 = np.array([[1, 2, 3], [4, 5, 6]])
arr2 = np.array([7, 8, 9])

# Concatenate along row axis
result = np.concatenate((arr1, arr2), axis=0)
```

执行上述代码后，我们得到以下结果：

`ValueError: all the input arrays must have the same number of dimensions, but the array at index 0 has 2 dimension(s) and the array at index 1 has 1 dimension(s)`

你能帮我理解我哪里做错了以及如何解决这个问题吗？

ChatGPT 回复 12：要解决示例问题中描述的问题，你需要确保要连接的数组在指定轴上的维度匹配。在这种情况下，错误消息表明数组没有相同数量的维度，这导致了`ValueError`。

要解决此问题，你可以在连接之前将`arr2`重塑为与`arr1`相同数量的维度。

代码将在`Chap14_Example14.7.py`中涵盖：

```python
import numpy as np

# Arrays
arr1 = np.array([[1, 2, 3], [4, 5, 6]])
arr2 = np.array([7, 8, 9])

# Reshape arr2 to match the dimensions of arr1
arr2_reshaped = np.reshape(arr2, (1, 3))

# Concatenate along row axis
result = np.concatenate((arr1, arr2_reshaped), axis=0)
print(result)
```

输出：

```
[[1 2 3]
 [4 5 6]
 [7 8 9]]
```

注意：前面的代码在（程序名：`Chap14_Example14.7.py`）中涵盖。

让我们探索另一个例子。

ChatGPT 提示 13：你好 ChatGPT，我尝试使用`Matplotlib`和`Pandas`创建散点图，但我收到`TypeError`。问题出在哪里？代码片段如下：

```python
import pandas as pd
import matplotlib.pyplot as plt

# Sample DataFrame
df = pd.DataFrame({'x': [1, 2, 3, 4, 5], 'y': [6, 7, 8, 9, 10]})

# Scatter plot
plt.scatter(df['x'], df['y'])
plt.xlabel('X-axis')
plt.ylabel('Y-axis')
plt.title('Scatter Plot')
plt.show()
```

输出：

`TypeError: scatter() missing 2 required positional arguments: x and y`

ChatGPT 回复 13：`matplotlib`中的`scatter()`函数需要`x`和`y`参数来指定要绘制的数据点的坐标。在你的代码中，你调用`plt.scatter()`时没有提供这些参数，这导致了`TypeError`。

要解决此问题，你需要将 DataFrame 中的`x`和`y`数据传递给`scatter()`函数。以下是你如何仅修改这一行代码并完成任务的方法：

`plt.scatter(df['x'], df['y'])`

输出：

![](img/Figure_14.5.jpg)

图 14.5：描绘使用`matplotlib`和`pandas`绘制的散点图

注意：前面的代码在（程序名：`Chap14_Example14.8.py`）中涵盖。

我们仅在这个主题中探索了两个例子，但还有许多其他实例需要考虑。本练习的主要目的是演示你可以向 ChatGPT 提出任何查询，它将根据其知识尽力做出回应。虽然 ChatGPT 可以轻松处理像这两个例子这样较简单问题的解决方案，但它可能难以处理更复杂的问题。在这种情况下，获得完整的解决方案可能需要持续提问，并提供有关特定问题的所有可用信息，直到获得满意的解决方案。否则，它会变成一个重复的循环，查询被反复提出，而 ChatGPT 提供的解决方案可能并不完全准确。

使用 ChatGPT 的数据科学库速查表

现在，让我们使用 ChatGPT 创建一个速查表。速查表是一个简洁实用的参考工具，提供关于特定主题或研究领域的关键细节、见解或命令的浓缩概述。因此，我们将探索每位数据科学家必须知道的一些重要函数。

ChatGPT 提示 14：创建一个关于`numpy`、`scipy`、`matplotlib`、`pandas`、`polars`和`seaborn`等数据科学库中使用的重要函数的简要速查表。

ChatGPT 回复 14：以下是流行数据科学库中使用的重要函数的简要速查表：

*   NumPy:
    *   `np.array()`: 创建一个 NumPy 数组。
    *   `np.zeros()`, `np.ones()`: 创建全零或全一数组。
    *   `np.arange()`, `np.linspace()`: 生成具有均匀间隔值的数组。
    *   `np.reshape()`: 重塑数组。
    *   `np.mean()`, `np.median()`, `np.std()`: 计算统计度量。
    *   `np.max()`, `np.min()`: 查找最大值和最小值。
    *   `np.concatenate()`, `np.vstack()`, `np.hstack()`: 组合数组。

*   SciPy:
    *   `scipy.stats`: 统计函数，如概率分布、假设检验和描述性统计。
    *   `scipy.optimize`: 优化算法。
    *   `scipy.interpolate`: 插值和曲线拟合。
    *   `scipy.signal`: 信号处理函数。
    *   `scipy.linalg`: 线性代数运算。

*   Matplotlib:
    *   `plt.plot()`, `plt.scatter()`, `plt.bar()`: 创建各种类型的图表。




## Matplotlib

*   `plt.xlabel()`, `plt.ylabel()`, `plt.title()`: 为图表添加标签和标题。
*   `plt.legend()`, `plt.colorbar()`: 添加图例和颜色条。
*   `plt.savefig()`: 将图表保存到文件。
*   `plt.subplots()`: 创建子图。
*   `plt.hist()`: 绘制直方图。

## Pandas

*   `pd.DataFrame()`: 创建一个 DataFrame。
*   `df.head()`, `df.tail()`: 查看 DataFrame 的前几行或后几行。
*   `df.info()`, `df.describe()`: 显示摘要信息和统计数据。
*   `df.groupby()`, `df.pivot_table()`: 对数据进行分组和聚合。
*   `df.plot()`, `df.hist()`: 直接从 DataFrame 绘制数据。
*   `df.to_csv()`, `df.to_excel()`: 将 DataFrame 写入 CSV 或 Excel 文件。

## Polars

*   `pl.DataFrame()`: 创建一个 Polars DataFrame。
*   `df.head()`, `df.tail()`: 查看 DataFrame 的前几行或后几行。
*   `df.describe()`: 显示摘要统计数据。
*   `df.filter()`, `df.select()`: 选择列。
*   `df.groupby()`, `df.agg()`: 对数据进行分组和聚合。
*   `df.join()`, `df.merge()`: 连接 DataFrame。
*   `df.sort()`, `df.sort_by()`: 对 DataFrame 进行排序。

## Seaborn

*   `sns.scatterplot()`, `sns.lineplot()`, `sns.barplot()`: 创建不同类型的图表。
*   `sns.histplot()`, `sns.kdeplot()`: 绘制直方图和核密度估计图。
*   `sns.boxplot()`, `sns.violinplot()`: 绘制分类数据。
*   `sns.pairplot()`, `sns.heatmap()`: 绘制成对关系图和热力图。
*   `sns.set_style()`, `sns.set_palette()`: 设置图表样式和调色板。

这些只是每个库的一些基本功能。每个库中还有更多功能和能力可供探索和利用，以进行数据分析和可视化。

## 新手通过 ChatGPT 查询 Python 代码时面临的挑战

新手在开始通过 ChatGPT 查询 Python 代码时，可能会遇到各种障碍：

*   表达清晰的问题：新手可能难以清晰地表达他们的疑问，导致沟通模糊或混乱。
*   理解错误信息：新手可能难以理解复杂的错误信息或回溯信息，这阻碍了他们有效诊断和解决问题的能力。
*   上下文缺失：新手可能无意中遗漏了关于他们的代码或问题的关键上下文细节，这使得 ChatGPT 难以提供相关的帮助。
*   术语不熟悉：新手可能不熟悉编程术语或概念，这阻碍了他们提出有见地的问题的能力。
*   知识库有限：新手可能对编程概念的理解有限，这使得他们难以理解 ChatGPT 的回复或实施建议的解决方案。
*   表达逻辑：新手可能在准确描述其代码的逻辑或流程时遇到挑战，这使得 ChatGPT 难以理解问题并提供有效的指导。

总而言之，新手在通过 ChatGPT 查询 Python 代码时，可能会面临与沟通、理解和知识相关的障碍。持续的练习和接触编程概念有助于随着时间的推移克服这些障碍。

请注意，前面的章节涉及向 ChatGPT 提出的问题及其提供的回复。所有回复都由 ChatGPT 提及，因为本章的主要焦点是你们应该在 ChatGPT 中提出查询并在你们端获得所需的解决方案。需要注意的是，除了 Python 代码外，回复可能会因个人交互而异。

## 结论

总之，本章探讨了 ChatGPT 在数据科学库导航中的多种应用。通过指导用户为特定库（如 `numpy`、`scipy`、`matplotlib`、`pandas`、`polars` 和 `seaborn`）量身定制有效的提示，可以获得有价值的见解和编码解决方案。此外，本章还提供了关于利用 ChatGPT 查询与数据科学任务相关的 Python 代码的见解，以及在遇到挑战时寻求帮助的策略。此外，读者还学习了如何使用 ChatGPT 协作创建总结数据科学库关键函数和命令的速查表。最后，本章解决了新手用户在使用 ChatGPT 查询 Python 代码时面临的常见挑战，提供了克服这些障碍的实用策略和见解。总的来说，本章为读者提供了必要的知识和工具，以有效地利用 ChatGPT 探索和使用数据科学库，从而提高他们在数据分析和可视化任务中的熟练程度。在下一章中，我们将探索用于机器学习的自动化 EDA 库，并深入了解 `sweetviz`、`autoviz`、`pandas_visual_analysis`、`y-data profiling`、`dtale` 和 `dabl` 库的功能，每个库都提供独特的功能和可视化方法，以增强对数据集的理解和解释。

## 需要记住的要点

*   在为 ChatGPT 制定提示以探索数据科学库时，确保清晰和具体，以提取针对感兴趣库（如 `numpy`、`scipy`、`matplotlib`、`pandas`、`polars` 或 `seaborn`）的相关见解。
*   在向 ChatGPT 询问使用数据科学库的 Python 代码时，提供关于问题陈述或期望结果的充分上下文和细节，以获得准确和有用的回复。
*   当在任何 Python 代码中遇到困难时，通过将问题分解为更小的部分并提供清晰简洁的查询来有效利用 ChatGPT，以寻求有针对性的帮助，尤其是在处理数据科学库时。
*   在使用 ChatGPT 创建数据科学库速查表时，与他人协作以确保全面涵盖基本功能和命令，并在库中引入新功能或功能时定期更新速查表。
*   注意新手在使用 ChatGPT 查询 Python 代码时面临的常见挑战，例如制定清晰的问题、理解错误信息、提供足够的上下文以及准确描述代码逻辑。练习有效的沟通和问题解决策略，以克服这些挑战，并充分利用 ChatGPT 在数据科学任务中的能力。

## 问题

1.  ChatGPT 如何帮助探索 `numpy` 的功能？
2.  ChatGPT 能否帮助我使用 `scipy` 进行数据插值？
3.  我们如何使用 ChatGPT 修复 Python 代码中的语法错误？
4.  ChatGPT 可以提供的 `matplotlib` 速查表的关键组成部分是什么？
5.  ChatGPT 能否生成总结 `numpy` 基本功能的速查表？
6.  新手如何提高与 ChatGPT 交互时的沟通技巧？
7.  我们如何使用 ChatGPT 在 `matplotlib` 中绘制直方图？
8.  ChatGPT 如何帮助优化我的 Python 代码以获得更好的性能？
9.  我们可以使用哪些策略与 ChatGPT 一起克服 Python 中的运行时错误？
10. 有哪些资源和工具可供新手使用，以提高他们使用 ChatGPT 查询 Python 代码的熟练程度？

加入我们书籍的 Discord 空间

加入书籍的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

[`discord.bpbonline.com`](https://discord.bpbonline.com)

![](img/fm1.png)

# 第 15 章 探索用于机器学习的自动化 EDA 库

## 介绍




# 机器学习中的探索性数据分析（EDA）

在机器学习领域，探索性数据分析（EDA）在理解数据属性、识别模式和获取洞察方面发挥着重要作用。传统上，EDA 需要一个迭代过程，数据分析师会使用可视化方法、统计摘要和领域专业知识来仔细检查数据集。然而，随着数据集规模和复杂性的增加，传统的 EDA 技术变得越来越耗时且费力。自动化 EDA 工具通过利用算法和机器学习方法来简化数据探索过程，成为应对这一挑战的解决方案。

这些工具提供了多种功能，包括数据剖析、可视化能力、特征工程选项和异常检测功能。这使得数据科学家和分析师能够在少量人工干预的情况下，快速从数据集中获取洞察。自动化的 EDA 库满足了数据调查的需求，能够以可扩展的方式管理复杂的数据集，同时保持一致的分析结果。通过利用这些方法，这些工具能够揭示隐藏的趋势并简化流程，从而使更广泛的用户能够进行数据探索。

## 结构

在本章中，我们将讨论以下主题：

*   将 PyGWalker 可视化库与数据集结合使用
*   将 dataprep 库与数据集结合使用
*   将 autoviz 库与数据集结合使用
*   将 pandas_visual_analysis 库与数据集结合使用

## 目标

本章将向学习者介绍一系列专为数据可视化和分析量身定制的 Python 库，每个库都为丰富的数据探索体验做出了独特贡献。从 PyGWalker 可视化库开始，读者将了解如何将其与数据集无缝集成，以创建视觉上吸引人的表示。探索将继续介绍 dataprep 库，提供关于高效数据准备和分析的见解。随后，学习者将深入了解 autoviz 和 pandas_visual_analysis 库的功能，每个库都提供独特的功能和可视化方法，以增强对数据集的理解和解释。在本模块结束时，参与者将掌握一套用于在 Python 中进行有效数据探索和可视化的多功能工具包。

注意：我们对每个可视化库的讨论将涵盖以下主题：介绍、安装方法、代码/使用方法以及功能说明。

我们将在 Jupyter Notebook 中使用所有这些库。由于本书不是彩色版，因此显示的大多数图像都是彩色的，可以在软图像包中找到。因此，如果我们提到任何彩色图像，请参考图像包。

## 将 PyGWalker 可视化库与数据集结合使用

Graphic Walker 的 Python 绑定，简称 PyGWalker，提供了各种工具和功能，以简化整个数据探索和操作过程。它还提供了各种功能，使用户能够轻松理解数据特征、模式和关系。PyGWalker 使数据科学家能够通过直观的拖放操作甚至自然语言查询，轻松地可视化、清理和注释数据。对于在 Jupyter Notebook 中的数据分析，可以使用 PyGWalker 将 pandas 数据框转换为 Tableau 风格的用户界面。

### 安装方法

我们可以使用以下命令安装 PyGWalker：

```
pip install pygwalker
```

安装完成后，在单元格中运行`%pip`以显示`pygwalker`，您将在安装后看到版本和其他详细信息，我们已在`PyGWalker_Demo.ipynb`笔记本中展示。

### 代码和使用方法

我们将要探索的数据集是`tips.csv`数据。首先，我们将`pygwalker`和`pandas`数据框导入到我们的 Jupyter Notebook 中，然后使用`read_csv()`方法将`tips.csv`数据加载到 pandas 数据框中。然后，我们显示 tips 数据集的前五行，如图 15.1 所示：

![](img/Figure_15.1.jpg)

图 15.1：显示在 Jupyter Notebook 中加载`tips.csv`数据集的图像

然后我们将使用`walk`方法。此方法有助于 EDA，使用户能够可视化地调查和分析数据框`mydf`。它能够从数据集中生成各种统计摘要、可视化表示和洞察，帮助用户理解其内在特征和趋势。

因此，我们将通过编写以下代码行来探索数据，从而显示一个加载数据框的可视化游乐场：

```
mypg.walk(mydf, dark='light', hideDataSourceConfig=True, vegaTheme='vega')
```

代码的详细说明如下：

*   `dark='light'`：使用较浅的颜色模式。
*   `hideDataSourceConfig=True`：设置为`True`时，表示探索过程将隐藏数据源配置的具体信息，如文件路径或数据库连接设置，确保数据分析结果显示得更清晰、更专注。
*   `vegaTheme='vega'`：它允许创建富有表现力和交互性的可视化。

### 功能说明

让我们通过各种图像来了解这些功能。执行`walk`方法后，我们将获得一个包含两个选项卡的画布：数据和可视化，如图 15.2 所示：

![](img/Figure_15.2.jpg)

图 15.2：显示带有两个选项卡的`pygwalker`的图像

我们可以在数据选项卡中检查条目并检查数据框。在这里，数值（连续列）将自动标记为度量，分类列在`pygwalker`中标记为维度。各种列类型如：

*   连续列被视为定量数据。
*   对于分类列，数据将是名义数据或顺序数据。
*   对于日期/时间相关列，数据类型将是时间数据。

在可视化选项卡中，我们可以创建不同类型的图表。可用字段可以拖放到 x 轴和 y 轴。让我们按天绘制总账单金额。因此，在 Y 轴上，我们取`total_bill`列，在 X 轴上，我们取`day`列。我们还可以通过点击黑色矩形中突出显示的符号来调整图表大小，如图 15.3 所示。`pygwalker`将默认自动为用户选择一种图表类型。我们还可以通过点击`pygwalker`中的`+New`来添加图表。

![](img/Figure_15.3.jpg)

图 15.3：描述在图表 1 中使用单个 X 和 Y 字段绘制图表的图像

然而，图表类型可以根据图 15.4 所示进行选择：

![](img/Figure_15.4.png)

图 15.4：描述`pygwalker`中图表类型的图像

我们甚至可以通过在图表的 X 轴或 Y 轴中添加一些额外字段，以非常富有想象力的方式探索我们的数据。假设我们想知道吸烟者每天花费多少。我们可以将`smoker`字段和`day`字段拖放到 X 轴上，将`total_bill`列放在 Y 轴上。`time`字段可以添加到颜色下。让我们也过滤`sex`，即仅针对女性客户。在选择时，我们只勾选女性，取消勾选男性。因此，根据选择，我们过滤了值，图表如图 15.5 所示：

![](img/Figure_15.5.jpg)

图 15.5：描述在图表 2 中使用多个 X 和单个 Y 字段绘制图表的图像

此外，我们可以将其导出为三种不同格式：PNG、SVG 或 BASE64 格式，如图 15.6 所示：

![](img/Figure_15.6.jpg)

图 15.6：描述导出选项的图像

我们还可以使用`export_code`工具按钮导出我们的代码，如图 15.7 中突出显示的：

![](img/Figure_15.7.jpg)




图 15.7：展示 `export_code` 按钮的图像

点击此工具按钮后，用户面前将弹出以下图形：

![](img/Figure_15.8.jpg)

图 15.8：点击 `export_code` 按钮后显示代码的图像

现在，如果我们点击“复制到剪贴板”按钮，弹出窗口将关闭。如果我们将代码粘贴到新单元格中，运行时将看到包含两个图表的仪表板的相同规范。`pygwalker` 中还有更多选项可供探索，我们将留给您自行探索。

更多信息，您可以参考网站：[`pypi.org/project/pygwalker/`](https://pypi.org/project/pygwalker/)

注意：所有与 `pygwalker` 相关的解释均包含在 (`PyGWalker_Demo.ipynb`) 中。

## 使用 `dataprep` 库处理数据集

另一个通过从通用数据源收集数据来执行探索性数据分析（EDA）的自动化库是使用 `dataprep` 库。如果我们拆分单词 `dataprep`，它的意思是数据准备。`DataPrep` 库通过将任务简化为几行代码，使数据探索变得更容易。使用此工具，用户无需编写复杂的代码即可深入了解其数据。在进行 EDA 时，最有效的方法是利用 `dataprep.eda` 模块。该库以其在执行 EDA 任务时的速度和简洁性而闻名。即使我们不熟悉 `dataprep.eda`，它也提供了无缝且用户友好的体验，使我们只需几行代码就能理解和探索数据框。

### 安装方法

我们可以使用以下命令安装 `dataprep`：

```
pip install dataprep
```

安装后，在单元格中运行 `%pip` 以显示 `dataprep`，您将在安装后看到版本和其他详细信息，如 `Dataprep_Demo.ipynb` 笔记本所示。

### 代码及使用方法

我们将要探索的数据集是 `penguins.csv` 数据。首先，我们需要从库中导入 `create_report` 函数。然后，它将名为 `penguins.csv` 的 CSV 文件加载到 pandas 数据框中。`head()` 方法显示企鹅数据集的前五行，以便快速检查，如 图 15.9 所示：

![](img/Figure_15.9.jpg)

图 15.9：在 Jupyter Notebook 中加载 `penguins.csv` 数据集的图像

最后，在数据框上调用 `create_report()` 函数以生成 EDA 报告，然后使用以下 `show()` 方法显示：

```
create_report(mydata).show()
```

此过程能够简洁高效地探索数据集，提供统计摘要和可视化以帮助理解数据。整个可视化将使用单行代码创建。

### 功能说明

执行 `create_report()` 函数后，`dataprep` 库将显示数据集的报告，如 图 15.10 所示：

![](img/Figure_15.10.jpg)

图 15.10：在 Jupyter Notebook 中使用 `dataprep` 库显示不同功能的图像

让我们逐一解释报告中显示的每个功能。此处解释的每个功能都将帮助我们快速理解数据，但请确保在练习所有这些类型的库之前，您的 EDA 基础非常扎实。概述和变量如下所述：

*   **概述：** 我们的 `penguins.csv` 数据集的概述包含数据集统计信息和数据集洞察，如 图 15.11 所示。在数据集统计信息中，我们可以找到统计详细信息，例如变量数（即列数）、行数、缺失单元格、其百分比、重复行（如果有）、内存大小，以及最后的重要信息，即数值变量或分类变量的区分。数据集洞察仅显示缺失值的百分比。

![](img/Figure_15.11.jpg)

图 15.11：在 Jupyter Notebook 中使用 `dataprep` 库显示概述功能的图像

*   **变量：** 点击变量选项将显示每个特征的综合信息，并附有条形图。此详细显示提供了对每个特征的特征及其对模型准确性的潜在影响的见解。例如，选择任何特征可以观察各种图表和图形，从而更深入地理解其在数据集中的行为和关系。我们将解释每个数值变量和分类变量，以便用户更好地理解。我们将从 `species` 变量开始，如 图 15.12 所示：

![](img/Figure_15.12.jpg)

图 15.12：使用 `dataprep` 库显示分类 `species` 变量的图像

`species` 列是数据集中的一个分类列，包含三种不同的企鹅物种：Adelie、Chinstrap 和 Gentoo。`species` 列是组织和检查企鹅数据的关键因素，使研究人员能够发现与每个物种相关的独特特征。我们会注意到，视觉上吸引人的条形图有效地表示了分类值。点击 species 下方的“显示详细信息”按钮后，我们将找到五个不同的图表，如 图 15.13 所示：

![](img/Figure_5.13.jpg)

图 15.13：显示 `species` 变量统计详细信息的图像

在统计部分，我们将找到按长度、样本和字母分类的观察结果。当我们浏览图表时，会看到各种可视化，例如饼图、词云、词频（按男性和女性计数）和词长（男性和女性的数量），这些将提供对数据分布和关系的见解，如 图 15.14 所示：

![](img/Figure_15.14.jpg)

图 15.14：显示 `species` 变量可视化详细信息的图像

现在，让我们看看一个数值变量 `body_mass_g`。以下是此变量的观察结果。

在标题部分，我们将遇到几个数值计算，包括均值、最大值、零值、缺失数据百分比、唯一性、内存大小等，并附有直方图，如 图 15.15 所示：

![](img/Figure_15.15.jpg)

图 15.15：显示 `body_mass_g` 变量数值计算详细信息的图像

当我们点击“显示详细信息”按钮时，会向用户显示四个选项卡。第一个选项卡与统计信息相关，位于底部，我们将遇到数据点的两个统计摘要；分位数和描述性统计，包括均值、中位数、方差和其他相关统计计算，如 图 15.16 所示：

![](img/Figure_15.16.jpg)

图 15.16：显示 `body_mass_g` 变量统计详细信息的图像

这里向用户展示了不同的图表，从核密度估计（KDE）可视化开始，它们是评估和解释高斯分布属性的重要工具，如 图 15.17 所示：

![](img/Figure_15.17.jpg)

图 15.17：显示 `body_mass_g` 变量绘图可视化的图像

现在，我们将探索 `dataprep` 可视化库中的交互选项，以显示散点图。

### 交互

此选项允许探索两个特征之间的关系，其中一个特征在 x 轴上表示，另一个在 y 轴上表示。这里，我们使用散点图查看 X 轴上的 `bill_length_mm` 和 Y 轴上的 `body_mass_g` 之间的关系，如 图 15.18 所示。我们还可以根据需求选择更改 X 轴和 Y 轴变量。因此，用户可以选择不同的特征并查看绘制的值。

![](img/Figure_15.18.jpg)

图 15.18：显示带有交互功能的散点图的图像

### 相关性




通常，数据集包含相关特征，其中一个特征对准确性的影响与另一个相关特征的影响相似。因此，通过探索性数据分析来识别和分析这些相关性至关重要。在此选项中，我们将遇到各种类型的相关性图，包括皮尔逊、斯皮尔曼和肯德尔 tau 相关性，可通过切换选项卡访问，如图 15.19 所示：

![](img/Fig15_19_(1).jpg)

图 15.19：展示不同相关性特征图表的图像

在图 15.19 中，我们展示了皮尔逊和斯皮尔曼相关性。我们也可以在`dataprep`中编写一小段代码，因为`dataprep.eda`模块内有另一种方法来绘制相关性图，如图 15.20 所示，其中我们展示的是肯德尔 tau 相关性：

![](img/Figure_15.20.jpg)

图 15.20：展示肯德尔 tau 相关性特征的图像

## 缺失值

检测数据集中的缺失值可能对数据科学家构成挑战。然而，在这里，缺失值通过条形图和频谱图进行可视化，提供了缺失值与存在值的清晰比例。值得注意的是，缺失值以橙色突出显示，有助于在数据集中识别和分析它们。我们已经从概览功能中得知`sex`有 3.2%的缺失值。因此，在图 15.21 中，我们使用条形图和频谱图展示缺失值：

![](img/Fig15_21_(1).jpg)

图 15.21：展示缺失值特征的条形图和频谱图的图像

在图 15.21 中，我们使用条形图和频谱图展示了缺失值。我们也可以在`dataprep`中编写一小段代码，因为`dataprep.eda`模块内有另一种方法来搜索缺失值，如图 15.22 所示。这里，我们使用热力图和树状图来展示缺失值。热力图帮助我们理解哪些特征高度相关或不相关，颜色根据相关性向用户显示。对于聚类相似类型的数据，这主要用于层次聚类，即根据数据点的相似性或差异性将其分组为簇。

![](img/Fig15_22_(1).jpg)

图 15.22：展示缺失值特征的热力图和树状图的图像

更多信息，您可以参考网站：[`pypi.org/project/dataprep/`](https://pypi.org/project/dataprep/)

注意：所有与`dataprep`相关的解释均包含在(`Dataprep_Demo.ipynb`)中。

## 使用 autoviz 库处理数据集

另一个可以通过一行代码自动化数据可视化的库是`autoviz`。它擅长通过自动选择和绘制有影响力的可视化来识别和展示最关键的特征。其卓越的速度允许在短短几秒内创建这些可视化，从而提高数据探索和分析的效率。`Autoviz`简化了所有技能水平的可视化，仅需一行代码即可提供速度、可扩展性和自动化。其用户友好的界面抽象了复杂性，使其对初学者和专家都同样高效。此外，`Autoviz`提供可自定义的选项和默认数据质量评估，简化了数据探索和分析过程。

### 安装方法

我们可以使用以下命令安装`autoviz`：

```
pip install autoviz
```

安装后，在单元格中运行`%pip show autoviz`，您将看到安装后的版本和其他详细信息，如`Autoviz_Demo.ipynb`笔记本所示。

### 代码及使用方法

首先，我们将从`autoviz`包内的`AutoViz_Class`模块导入`AutoViz_Class`类。此类负责生成 AutoViz 报告。然后，我们创建`AutoViz_Class`类的一个实例，并将其赋值给变量`myav`。此实例将用于生成 AutoViz 报告，如图 15.23 所示：

![](img/Figure_15.23.jpg)

图 15.23：展示导入 AutoViz_Class 并初始化的图像

我们将使用`matplotlib.pyplot`模块作为 Python 中的绘图库，常用于数据可视化。在 Jupyter Notebook 中使用魔术命令来内联显示 matplotlib 图。最后，通过调用`AutoViz`方法并以数据集文件名作为参数来生成 AutoViz 报告，从而在报告中呈现全面的可视化和见解。请参考以下代码以更好地理解：

```python
import matplotlib.pyplot as myplt

%matplotlib inline

mydft = myav.AutoViz("iris.csv")
```

### 功能说明

AutoViz 报告提供了数据集结构和特征的整体概览，呈现各种图表，如条形图、小提琴图、相关矩阵（热力图）和配对图。仅用一行代码就能生成如此全面的见解，使其成为初学者有效探索和理解数据的宝贵工具。执行包含`AutoViz`方法的代码后，我们得到以下结果分析：

```
Shape of your Data Set loaded: (150, 5)

#######################################################################################

######################## C L A S I F Y I N G V A R I A B L E S ####################

#######################################################################################

Classifying variables in data set...

5 Predictors classified...

No variables removed since no ID or low-information variables found in data set

To fix data quality issues automatically, import FixDQ from autoviz...

Alert: Dropping 1 duplicate rows can sometimes cause column data types to change to object. Double-check!
```

我们可以观察到有 150 行和五列，并且揭示了与各列相关的不同信息，如数据类型、缺失值百分比、唯一值百分比、最小值、最大值和 DQ（数据质量）问题。DQ 问题是指数据集中可能影响其完整性、准确性或分析有用性的任何异常或不一致。这些问题可能包括缺失值、异常值、不一致的格式或错误的数据条目。`AutoViz`提供自动检测和解决常见数据质量问题的功能，帮助用户更高效地识别和解决潜在的数据不一致问题，如图 15.24 所示：

![](img/Figure_15.24.jpg)

图 15.24：展示 iris.csv 数据集各列 DQ 问题的图像

在`AutoViz`中，配对散点图展示了所有连续变量之间的联系，提供了它们关系的丰富视觉概览。这种动态可视化有助于发现变量之间的模式、相关性和新兴趋势，从而更深入地理解数据集的底层结构和相互关联。配对散点图绘制在`sepal_length`与`sepal_width`、`sepal_length`与`petal_length`、`sepal_length`与`petal_width`、`sepal_width`与`petal_length`、`sepal_width`与`petal_width`以及`petal_length`与`petal_width`之间。我们仅展示`sepal_length`与`sepal_width`以及`sepal_length`与`petal_length`的图像，如图 15.25 所示：

![](img/Figure_15.25.jpg)

图 15.25：描绘 sepal_length 与(sepal_width/petal_length)之间散点图的图像

此外，我们可以查看除`species`列外所有列的分布图、箱线图和概率图。这里，我们展示`sepal_length`列的所有三种图表，如图 15.26 所示：

![](img/Figure_15.26.jpg)

图 15.26：展示 sepal_length 列的分布图、箱线图和概率图的图像



此外，对于数据集列，还提到了其他图表，如直方图、小提琴图（针对所有连续变量）、热力图（针对所有数值变量，包括目标变量）以及条形图（针对每个分类变量的每个连续列），这些我们留待您在 Jupyter Notebook 中自行探索。最后显示的消息将是运行 `AutoViz` 的执行时间，为四秒，显示如下：

```
Time to run AutoViz = 4 seconds

###################### AUTO VISUALIZATION Completed ########################
```

更多信息，您可以参考网站：[`pypi.org/project/autoviz/`](https://pypi.org/project/autoviz/)

注意：所有与 `autoviz` 相关的解释均包含在 (`Autoviz_Demo.ipynb`) 中。

## `pandas_visual_analysis` 库与数据集的使用

`Pandas Visual Analysis` 是一个 Python 包，便于在 Jupyter Notebook 中直接进行交互式可视化分析。它生成交互式小部件，用于分析 pandas 数据框，显示多种图表类型并具有链接刷选功能。这简化了数据探索过程，即使对于复杂的多变量数据集也是如此，无需手动创建图表和设置样式，因为它自动化了整个数据探索流程。

### 安装方法

我们可以使用以下命令安装 `pandas_visual_analysis`：

```
pip install pandas_visual_analysis
```

安装后，在单元格中运行 `%pip show pandas_visual_analysis`，您将看到安装后的版本和其他详细信息，如 `PVanalysis_Demo.ipynb` 笔记本所示。

### 代码及使用方法

我们将要探索的数据集是 `mpg.csv` 数据。首先，我们将 pandas 数据框和 `VisualAnalysis` 类从 `pandas_visual_analysis` 模块导入到我们的 Jupyter Notebook 中，然后使用 `read_csv()` 方法将 `mpg.csv` 数据加载到 pandas 数据框中。接着，我们显示 `mpg` 数据集的前五行，如 图 15.27 所示：

![](img/Figure_15.27.jpg)

图 15.27：显示在 Jupyter Notebook 中加载 `mpg.csv` 数据集的图像

现在，我们将 pandas 数据框 `mydf` 作为参数传递给 `VisualAnalysis` 类。此实例代表一个为给定数据框量身定制的可视化分析小部件。一旦实例化，`VisualAnalysis` 小部件允许在 `mydf` 内进行交互式探索和可视化，提供各种绘图选项和工具，以深入了解数据集的特征和关系。

因此，对数据框对象 `mydf` 执行可视化分析，如下所示：

```
VisualAnalysis(mydf)
```

### 功能说明

执行代码的最后一行后，我们将获得三种令人印象深刻的选择类型。第一种称为标准类型，它本质上反映了我们使用 `mydf.describe()` 在数据集上获得的信息。

运行 `mydf.describe()` 时，输出将类似于 图 15.28 所示：

![](img/Figure_15.28.jpg)

图 15.28：显示 `mydf.describe()` 详细信息的图像

它提供了数据关键统计和特征的全面概述，提供了类似于标准描述性分析的见解，如 图 15.29 所示：

![](img/Figure_15.29.jpg)

图 15.29：显示 Jupyter Notebook 中标准选择类型的图像

现在，在进入加法选择类型之前，让我们先看看减法选择类型。一旦我们理解了减法选择类型，就更容易理解加法选择类型。

在减法模式下，我们可以选择特定特征来生成它们之间的散点图。此模式提供了一个独特功能：从散点图中，我们可以手动选择并临时移除某些数据点。这允许分析这些数据点如何影响数据集，而无需永久更改它，纯粹用于探索目的。

图 15.30 指示了该过程；最初，高亮黑色矩形区域内的数据点被移除：

![](img/Figure_15.30.jpg)

图 15.30：显示带有高亮黑色椭圆的减法选择类型的图像

随后，在 图 15.31 中，移除的数据点显示在此处的矩形部分中，表示它们已被移除：

![](img/Figure_15.31.jpg)

图 15.31：显示带有高亮灰色区域的减法选择类型的图像

此外，如果我们查看 `displacement` 列的条形图，移除的数据点将以灰色显示，如 图 15.32 所示。其余的数据点将为蓝色：

![](img/Figure_15.32.jpg)

图 15.32：显示条形图中带有高亮灰色区域的已移除数据点的图像

另外，需要注意的一个重要点是，移除数据点后，与每列相关的统计数据将受到影响，如 图 15.33 所示：

![](img/Figure_15.33.jpg)

图 15.33：显示因移除数据点而影响每列数据的图像

因此，我们可以得出结论，由于移除了这一小部分数据点，将对图表产生影响。

现在，让我们关注我们的第三种选择类型，即加法类型。在这里，我们将添加我们已移除的所有数据，然后可视化图像，如 图 15.34 所示：

![](img/Figure_15.34.jpg)

图 15.34：显示在加法选择类型下添加数据点后的图像

我们将观察到，我们拥有与移除数据之前相同的数据可视化，包括统计信息。

总之，`Pandas Visual Analysis` 有助于评估移除与数据集均值显著偏离的特定数据点的影响。通过可视化移除这些异常值的影响，用户可以深入了解对数据集的潜在调整。此外，该工具还提供特征归一化功能，进一步增强了其在数据探索和分析中的实用性。

我们还可以将图表下载为 PNG，放大或缩小特定部分，平移，使用框选或套索选择，自动缩放，或在任何图表上重置轴，因为这些选项对用户可用，如 图 15.35 所示：

![](img/Figure_15.35.jpg)

图 15.35：显示用户可用的多种选项的图像

更多信息，您可以参考网站：[`pypi.org/project/pandas-visual-analysis/`](https://pypi.org/project/pandas-visual-analysis/)

注意：所有与 `pandas_visual_analysis` 相关的解释均包含在 (`PVanalysis_Demo.ipynb`) 中。

因此，在上一章中，我们介绍了以下 4 个自动化 EDA 库，即 `pygwalker`、`dataprep`、`autoviz` 和 `pandas_visual_analysis`，用于无缝集成、EDA 和可视化。

## 结论

在本章中，我们为学习者提供了多种专门用于数据可视化和分析的 Python 库，每个库都为丰富数据探索过程做出了独特贡献。从 `PyGWalker Visual` 开始，读者深入了解了如何无缝集成数据集以创建视觉上吸引人的表示。接着，探索继续使用 `dataprep` 库，提供了高效的数据准备和分析技术。随后，学习者探索了 `autoviz` 和 `pandas_visual_analysis`，发现了不同的功能和可视化方法，以加深他们对数据集的理解和解释。因此，参与者现在拥有一个多功能的工具包，用于在 Python 中进行有效的数据探索和可视化，使他们能够自信且轻松地从各种数据集中提取有价值的见解。在下一章中，我们将通过 2 个案例研究来展示我们迄今为止学习的开放数据科学库的应用，即 `pandas`、`matplotlib`、`seaborn` 等。



需要记住的要点

*   `PyGWalker` 可视化库简化了数据集的集成，使用户能够轻松创建视觉上引人注目的表示。

*   `walk` 方法促进了探索性数据分析，使用户能够可视化地调查和分析数据框。

*   `dataprep` 库通过提供检测缺失值和数据剖析等任务的工具，简化了数据准备工作，确保数据集干净并为分析做好准备。

*   在数据框上调用 `create_report()` 函数以生成 EDA 报告，然后使用 `show()` 方法显示该报告。

*   `autoviz` 库通过自动生成各种有洞察力的图表和图形，简化了可视化任务，只需最少的用户输入。这种自动化加速了数据探索过程，实现了快速而彻底的分析。

*   `AutoViz` 报告是通过以数据集文件名为参数调用 `AutoViz` 方法生成的，从而在报告中呈现全面的可视化和洞察。

*   `pandas_visual_analysis` 提供了一个用于数据探索的交互式环境，提供了一系列可视化和工具，以交互方式分析和理解数据集特征。用户可以受益于归一化和异常值检测等功能，增强他们发现数据集中模式和关系的能力。

*   `VisualAnalysis` 小部件允许在 `mydf` 中进行交互式探索和数据可视化，提供各种绘图选项和工具，以深入了解数据集的特征和关系。

问题

1.  `PyGWalker` 可视化如何简化用于可视化目的的数据集集成？

2.  `dataprep` 库为数据准备提供了哪些关键功能？

3.  `autoviz` 库如何自动化可视化过程，其主要优势是什么？

4.  是什么使 `pandas_visual_analysis` 成为数据探索的交互式工具，它如何支持功能丰富的可视化？

5.  你能演示如何使用 `PyGWalker` 可视化创建视觉上吸引人的表示吗？

6.  `dataprep` 如何帮助识别和处理数据集中的缺失值？使用 `dataprep` 进行数据剖析涉及哪些步骤？

7.  使用 `autoviz` 可以自动生成哪些类型的可视化，它如何有助于加速分析过程？

8.  数据准备中有哪些常见挑战，`dataprep` 如何帮助解决这些挑战？

9.  在哪些场景下，你会推荐使用 `PyGWalker` 可视化、`dataprep`、`autoviz` 和 `pandas_visual_analysis` 而不是其他工具进行数据探索和分析？

10. 列出使用 `PyGWalker` 可视化、`dataprep`、`autoviz` 和 `pandas_visual_analysis` 库进行 EDA 时的重要方法。

加入我们书籍的 Discord 空间

加入书籍的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

**[`discord.bpbonline.com`](https://discord.bpbonline.com)**

![](img/fm1.png)

# 第 16 章 使用 Python 数据科学库的案例研究

引言

采用 Python 数据科学库的案例研究提供了处理、分析、可视化和建模数据的实用、动手经验。通过解决现实世界的问题，学习者培养批判性思维技能并巩固理论概念，同时建立一个展示其在各个领域熟练程度的作品集。协作学习机会进一步增强了理解和准备，以应对数据科学领域的挑战。

结构

在本章中，我们将讨论以下主题：

*   电气故障分类案例研究

*   泰坦尼克号数据集案例研究。

目标

本章将通过探索两个不同的数据集，实践应用数据科学方法。第一个案例研究将注意力转向电气故障分类数据集，指导参与者使用各种数据科学库进行类似的探索。第二个案例研究侧重于泰坦尼克号数据集，利用一系列数据科学库和自动化探索性数据分析工具。学习者将使用流行的 Python 库，如 `pandas`、`NumPy` 和 `seaborn` 来预处理和可视化数据，深入了解影响乘客生存的因素。通过这些案例研究，读者不仅将获得应用数据科学技术的实践经验，还将全面了解如何利用不同的工具处理不同的数据集。

注意：您可以参考图像包来可视化上述章节的图像。

电气故障分类案例研究

让我们探讨电气故障分类的案例研究。案例研究代码在 Jupyter Notebook 文件 `Electrical_Fault_Classification.ipynb` 中提供。图 16.1 中显示的提供的代码导入了基本的数据科学库，例如用于数据操作的 `pandas`、用于数值计算的 `NumPy`、用于统计可视化的 `seaborn` 和用于绘图的 `matplotlib`。

![](img/Figure_16.1.png)

图 16.1：描述为案例研究 1 导入基本数据科学库的图像

`%matplotlib inline` 命令允许在 Jupyter Notebook 中直接进行内联绘图。此外，它从 `datetime` 模块导入 `datetime` 类，以方便处理日期和时间数据。

然后我们使用以下语句检索当前时间戳：

```python
# Get current timestamp
timestamp = datetime.now()
```

然后我们编写代码来抑制警告消息，以确保更清晰的输出：

```python
import warnings
warnings.filterwarnings('ignore')
```

下一行代码如下：

```python
mydf = mypd.read_csv("Fault_Class_Data.csv")
```

Python 使用 `pandas` 库从名为 `Fault_Class_Data.csv` 的 CSV 文件（数据集）中读取数据，并将其存储到名为 `mydf` 的数据框中。

然后我们显示数据集的前五行，如下所示的 图 16.2：

![](img/Figure_16.2.jpg)

图 16.2：描述 EFC 数据集前 5 行的图像

接下来，让我们在 Python 中执行语句 `mydf.info()` 方法，以掌握数据集的基本结构和属性，帮助检测任何异常情况，如缺失数据。当在像 `mydf` 这样的 pandas 数据框上执行时，它提供了数据框配置和内容的简明概述。它提供了关键细节，如条目（行）和列的数量、每列的数据类型以及每列中非空值的数量，如 图 16.3 所示：

![](img/Figure_16.3.jpg)

图 16.3：在数据集中执行 `mydf.info()` 方法的图像

然后，让我们计算每列缺失值的总和，如 图 16.4 所示：

![](img/Figure_16.4.jpg)

图 16.4：检查数据集中空值的图像

接下来，我们将通过执行语句 `mydf.shape` 来查看数据集大小和结构的快速概览，以了解其规模和复杂性。返回一个表示数据框维度的元组，其中第一个元素表示行数，第二个元素返回列数，如 图 16.5 所示：

![](img/Figure_16.5.png)

图 16.5：检查数据集中空值的图像

现在，观察以下 图 16.6：

![](img/Figure_16.6.jpg)

图 16.6：检查重复项并显示重复行的图像



此代码片段高效地检测并显示数据框 `mydf` 中的重复行，首先通过创建布尔掩码来识别重复项，然后过滤并将这些重复行展示在一个名为 `duplicate_rows` 的新数据框中。此过程为数据集中的任何重复条目提供了清晰的洞察。你可以在此处观察到删除重复项后的下一行。

接下来，我们将编写代码，高效地从数据框 `mydf` 中移除重复行，并显示如 图 16.7 所示的无重复数据集：

![](img/Figure_16.7.jpg)

图 16.7：显示删除重复项后数据集的图像

此代码段提供了一种管理数据框 `mydf` 中重复条目的综合方法。它首先告知用户数据集中存在的重复值数量。随后，它使用 `drop_duplicates()` 方法移除这些重复行，生成一个名为 `myunique_df` 的新数据框。然后展示结果数据集，呈现一个没有任何冗余条目的、经过精炼的原始数据版本。这种系统化的方法提升了数据质量，并有助于更清晰的分析。

在下一行代码中，我们将数据框 `myunique_df` 赋值给 `mydf`：

```python
mydf = myunique_df

print("Current timestamp:", timestamp)
```

此代码将替换为不含重复行的数据集。此外，它还会打印当前时间戳以供时间参考。现在，我们将探讨下一节内容，即如何使用现有特征创建目标变量：

![](img/Figure_16.8.jpg)

图 16.8：显示数据集中现有特征的图像

然后，我们将列 `O_G`、`O_A`、`O_B` 和 `O_C` 作为字符串进行拼接，并将结果赋值给数据框 `mydf` 中的一个新列 `MyFault_Type`。`astype('str')` 方法确保在拼接前将列转换为字符串类型。最后，使用 `mydf.head()` 显示数据框 `mydf` 的前五行，其中包含新创建的列，如 图 16.9 所示：

![](img/Figure_16.9.jpg)

图 16.9：显示包含目标变量 `MyFault_Type` 的前 5 行的图像

接下来，我们将根据预定义的模式对故障类型进行分类，并相应地更新 `MyFault_Type` 列，为数据集提供清晰度和组织性，如 图 16.10 所示：

![](img/Figure_16.10.jpg)

图 16.10：显示故障/无故障二进制数据的图像

让我们逐步理解图中所示的代码：

*   当 `MyFault_Type` 等于 `0000` 时，将行设置为无故障。
*   当 `MyFault_Type` 等于 `1100` 时，将行设置为 A 相接地故障。
*   当 `MyFault_Type` 等于 `0011` 时，将行设置为 B 相 C 相故障。
*   当 `MyFault_Type` 等于 `1110` 时，将行设置为 A 相 B 相接地故障。
*   当 `MyFault_Type` 等于 `0111` 时，将行设置为 A 相 B 相 C 相故障。
*   当 `MyFault_Type` 等于 `1111` 时，将行设置为 A 相 B 相 C 相接地故障。

然后，我们将根据数据框 `mydf` 的 `MyFault_Type` 列中存储的不同故障类型进行过滤，并创建独立的数据框（`My_NF`、`My_LG`、`My_LL`、`My_LLG`、`My_LLL`、`My_LLLG`），以便于对特定故障数据子集进行有组织的分析和操作，如 图 16.11 所示：

![](img/Figure_16.11.jpg)

图 16.11：显示新数据框创建的图像

之后，我们将从数据框中随机选择并显示五行，提供数据的简要快照以及数据框的维度。此外，还将向用户展示数据框中数值列的统计数据，包括计数、均值、标准差、最小值、最大值和四分位数值，以提供对数据分布和汇总统计的洞察，如 图 16.12 所示：

![](img/Figure_16.12.jpg)

图 16.12：显示数据框的样本数据、形状和汇总统计信息的图像

然后，我们将计算数据框 `mydf` 的 `MyFault_Type` 列中每个唯一值的频率计数，并按降序排序，从而提供故障类型及其出现次数的摘要，如 图 16.13 所示：

![](img/Figure_16.13.jpg)

图 16.13：显示目标变量故障频率计数的图像

接下来，让我们关注当前数据集的数据可视化。我们将查看可视化数据集中故障类型分布的代码段。在第一个子图中，让我们创建一个计数图，显示每种故障类型的频率，而第二个子图将创建一个饼图，以百分比形式说明故障类型的分布。应用了标题、字体属性和旋转等自定义设置以获得更好的可视化效果。最后，它打印当前时间戳，可能是出于文档记录目的。这些可视化共同提供了对数据集中不同故障类型普遍性的洞察，如 图 16.14 所示：

![](img/Figure_16.14.png)

图 16.14：显示目标变量 `MyFault_Type` 数据可视化代码的图像

首先，我们将绘制计数图，这是一种显示分类变量每个类别中观察次数的图表类型，如 图 16.15 所示：

![](img/Figure_16.15.png)

图 16.15：显示带有指示数值显示的条形标签的计数图的图像

接下来，我们将观察 图 16.16 中使用饼图进行的可视化，如下所示：

![](img/Figure_16.16.jpg)

图 16.16：显示饼图的图像

在我们的下一个代码中，我们将构建数据集中接地故障发生分布的并排比较。在第一个子图中，我们将使用 seaborn 的 `countplot` 函数生成一个计数图，显示接地故障的频率。应用了标题、字体属性和旋转等自定义设置以获得更好的可视化效果。在第二个子图中，将使用 pandas 的 `plot.pie()` 函数创建一个饼图，以百分比形式说明接地故障的分布。饼图还包括 `explode`、`autopct` 和 `shadow` 参数以增强呈现效果。此外，还打印了当前时间戳，可能是出于文档记录目的，如 图 16.17 所示：

![](img/Figure_16.17.jpg)

图 16.17：显示特征接地故障 `O_G` 数据可视化的图像

基于相同的概念，我们已经展示了 A 相、B 相和 C 相故障的数据可视化。

下一个代码段将为数据框 `mydf` 中的每个数值列生成直方图，分箱数设置为十，图形尺寸为 10x10。使用 pandas 的 `hist()` 函数创建直方图，这些直方图显示每个数值列中值的分布，提供对其数据分布和范围的洞察。`myplt.show()` 函数显示直方图，允许进行视觉检查，同时显示当前时间戳，如 图 16.18 所示：

![](img/Figure_16.18.jpg)

图 16.18：显示每个数值列直方图的图像

接下来在 图 16.19 中，我们将使用直方图、`kdeplot` 和 `boxplot` 来展示不同特征的分布，如图所示，用于说明数据集中不同特征的分布。

![](img/Figure_16.19.jpg)

图 16.19：显示 3*2 网格布局代码的图像



在图 16.19 中，我们使用了直方图、核密度估计图和箱线图来展示数据集中不同特征的分布情况。它通过`matplotlib`子图将这些可视化图表组织成一个 3x2 的网格布局。每个子图聚焦于一个特定特征，例如电压或线路负载，并通过直方图、核密度估计图或箱线图来展示其分布。应用了标题、标签和颜色等自定义设置以提高清晰度和美观性。最后，它显示可视化图表并打印当前时间戳，可能是为了记录目的，标记图表生成的时间。

输出结果如图 16.20 所示，展示了各种图表，即直方图：

![](img/Figure_16.20.jpg)

图 16.20：以 3*2 网格布局显示电压和线路负载分布的直方图

输出结果如图 16.21 所示，展示了各种图表，即核密度估计图：

![](img/Figure_16.21.jpg)

图 16.21：以 3*2 网格布局显示电压和线路负载分布的核密度估计图

输出结果如图 16.22 所示，展示了各种图表，即箱线图：

![](img/Figure_16.22.jpg)

图 16.22：以 3*2 网格布局显示电压和线路负载分布的箱线图

现在，我们将查看不同类别中的故障分离。

接下来的代码段将生成一个包含三条线的图表，每条线代表来自数据框`mydf`的电流（`'Ir'`、`'Iy'`和`'Ib'`）的一个不同特征。通过使用`myplt.figure(figsize = (10,4))`命令，它定义了要显示的图表尺寸。然后，利用`myplt.plot()`，它将每个特征与其各自的索引值进行映射，并使用不同的颜色（`r`代表红色，`y`代表黄色，`b`代表蓝色）来区分每条线，最后它将显示当前时间戳，如图 16.23 所示：

![](img/Figure_16.23.jpg)

图 16.23：显示 3 个电流特征 Ir、Iy 和 Ib 的图表

同样的概念适用于电压特征（`Vr`、`Vy`和`Vb`），如图 16.24 所示：

![](img/Figure_16.24.jpg)

图 16.24：显示 3 个电压特征 Vr、Vy 和 Vb 的图表

现在，我们将查看健康系统（即无故障）的数据可视化。

接下来，代码段将创建一个大小为 10x4 的图形，并将总标题设置为“无故障健康系统”。然后，它将使用`subplot(2,1,1)`和`subplot(2,1,2)`将图形垂直分成两个子图。第一个子图将绘制来自数据框`My_NF`的特征`Ir`、`Iy`和`Ib`的三条线，颜色分别为`r`（红色）、`y`（黄色）和`b`（蓝色）。类似地，在第二个子图中，它绘制来自`My_NF`的特征`Vr`、`Vy`和`Vb`，最后它将显示当前时间戳，如图 16.25 所示：

![](img/Figure_16.25.jpg)

图 16.25：显示健康系统图表的图像

相同的代码概念将应用于 A 相接地故障、A 相和 B 相接地故障以及 A 相、B 相和 C 相接地故障的数据可视化，分别显示在图图 16.26、图 16.27 和图 16.28 中。

在图 16.26 中，我们展示了 A 相接地故障的故障系统图表：

![](img/Figure_16.26.jpg)

图 16.26：显示 A 相接地故障图表的图像

从图 16.26 中观察到，在 A 相接地故障时，A 相电流从正常的 100 安培增加到大约 10 倍，即 1000 安培，而电压降低。现在，让我们观察下一个图表，显示 A 相和 B 相接地故障的故障系统：

![](img/Figure_16.27.jpg)

图 16.27：显示 A 相和 B 相接地故障图表的图像

现在，我们将观察下一个图表，显示 A 相、B 相和 C 相接地故障的故障系统：

![](img/Figure_16.28.jpg)

图 16.28：显示 A 相、B 相和 C 相接地故障图表的图像

## 泰坦尼克号数据集案例研究

让我们探索另一个关于著名数据集的案例研究，这是任何数据科学爱好者机器学习周期的起点。案例研究代码在 Jupyter Notebook 文件`EDA_TitanicDataset.ipynb`中提供。

我们将从导入库开始，这与第一个案例研究类似，如图 16.29 所示：

![](img/Figure_16.29.png)

图 16.29：描绘案例研究 2 的数据科学库导入的图像

下一行代码如下所示：

```python
mydf = mypd.read_csv('titanic.csv')
```

Python 使用 pandas 库从名为"titanic.csv"的 CSV 文件（数据集）中读取数据，并将其存储在名为`mydf`的数据框中。

然后，我们显示数据集的前五行，如下所示图 16.30：

![](img/Figure_16.30.jpg)

图 16.30：显示泰坦尼克号数据集前五行的图像

泰坦尼克号数据集中现有的特征和目标变量如下所示：

![](img/Figure_16.31.jpg)

图 16.31：显示泰坦尼克号数据集现有特征和目标变量的图像

然后，我们需要关注的下一个方法是找出数据集中的缺失数据。在这里，我们编写的代码`mydf.isnull()`用于识别数据框`mydf`中的缺失值（空值）。调用时，它会生成一个与`mydf`结构相同的数据框，其中每个单元格包含`True`或`False`。`True`值表示原始数据框中存在缺失（NaN）条目，而`False`表示存在有效数据。

换句话说，`mydf.isnull()`允许用户快速识别泰坦尼克号数据集中缺失值的位置，如图 16.32 所示。此信息对于数据清理和预处理任务非常有价值，因为在进一步分析之前可能需要适当处理缺失值。

![](img/Figure_16.32.jpg)

图 16.32：显示每列空值状态的图像

但这种方法可能不是查找空值的正确方法。如果我们需要查看更多数据集，那么我们必须遍历每个数据集，这非常繁琐。此外，我们需要在 Jupyter Notebook 中向下滚动查看，它不会显示所有数据。它会跳过许多行。因此，我们需要为上述解决方案找到数据科学中可视化概念的替代方法，解释如图 16.33 所示：

![](img/Figure_16.33.jpg)

图 16.33：使用 seaborn 库中的热力图概念显示空值的图像

关注以下代码行以更好地理解：

```python
mysns.heatmap(mydf.isnull(), yticklabels = False, cmap='viridis')
```

该代码利用 Seaborn 的`heatmap`函数来可视化数据框`mydf`中的缺失值。通过利用`mydf`上的`isnull()`方法，它生成一个二进制网格，其中每个单元格表示缺失数据的存在（`True`）或不存在（`False`）。颜色映射`viridis`用于为单元格着色，较深的色调表示缺失值。通过`yticklabels=False`抑制 y 轴刻度标签，增强了可视化的清晰度。从图 16.31 中，我们可以得出结论，有四列存在缺失值，分别是 age、embarked、deck 和 embark_town。age 和 deck 列中存在许多缺失值。这种简洁的描绘有助于快速识别缺失数据的区域，并简化后续的数据清理和插补任务。观察图 16.34 以获取清晰度：

![](img/Figure_16.34.jpg)




图 16.34：展示数据集中存活人数的图像

图 16.34 中的代码片段使用了 `seaborn` 库来可视化泰坦尼克号数据集中的生存数据。它首先将绘图样式设置为 `whitegrid` 以确保清晰度。然后，创建了一个 `countplot` 来显示生存结果的分布。通过使用 `matplotlib` 的 `annotate` 函数，为每个条形添加了注释，标明了每个生存类别的出现次数。这种视觉与数字表示的结合增强了数据可视化的可解释性，有助于理解泰坦尼克号上的生存模式。

另一方面，在 图 16.35 中的代码片段里，`seaborn` 库的 `countplot` 函数中使用了 `hue='sex'`。此参数用于根据 `sex` 列对数据进行分类，从而可以直观地比较不同性别的生存结果。通过指定 `hue='sex'`，`countplot` 将为每个生存结果（存活和未存活）中的每个性别类别（男性和女性）生成单独的条形，有效地说明了男性和女性之间的生存率差异。这使得能够更细致地分析泰坦尼克号上与性别相关的生存模式，如 图 16.35 所示：

![](img/Figure_16.35.jpg)

图 16.35：基于 `hue='sex'` 参数展示数据集中存活人数的图像

在接下来的 图 16.36 中显示的代码段中，`seaborn` 的 `countplot` 函数中使用了 `hue='pclass'`。此参数有助于根据 `pclass` 列对数据进行分割，从而可以直观地比较不同乘客等级的生存结果。通过指定 `hue='pclass'`，`countplot` 为每个生存结果（存活和未存活）中的每个乘客等级类别（一等、二等和三等）生成单独的条形，如下图所示：

![](img/Figure_16.36.jpg)

图 16.36：基于 `hue='pclass'` 参数展示数据集中存活人数的图像

下一行代码如下所示：

```
# determine the average age of the people who were on titanic
mysns.distplot(mydf['age'].dropna(), color='darkblue', bins=45)
```

该代码利用 `seaborn` 的 `distplot` 函数来可视化泰坦尼克号上乘客的年龄分布。它首先从数据框 `mydf` 中提取 `age` 列，并使用 `dropna()` 方法删除任何缺失值，以确保准确表示。然后，将得到的非空年龄值绘制为带有密度曲线叠加的直方图，以深蓝色显示。通过指定 `bins=45`，年龄值被分组到 45 个区间中，为分布图提供了精细度，如 图 16.37 所示。此可视化有助于理解泰坦尼克号乘客年龄的集中趋势和变异性。此处未提及的 `kde` 参数其值设置为 `True`。请观察以下 图 16.37 查看该图：

![](img/Figure_16.37.jpg)

图 16.37：展示泰坦尼克号上乘客年龄分布的图像

如果 `kde` 参数设置为 `False`，用户将看不到 kde 图。

在 图 16.38 中，我们查看的是为数据框 `mydf` 中的 `age` 列创建的直方图，它将数据分为 20 个区间，并以深蓝色和 60% 的透明度呈现。在每个条形的顶部添加了注释，以显示每个区间内数据点的计数值。这是通过遍历每个条形、提取其高度（代表计数）并将注释放置在条形的中心来实现的。这些注释为了清晰起见在垂直方向上略有偏移，在年龄分布的视觉表示旁边提供了数字上下文，增强了直方图的可解释性。请观察 图 16.38 查看将数据分为 20 个区间的直方图视图：

![](img/Figure_16.38.jpg)

图 16.38：展示 `age` 列直方图创建的图像

在 图 16.39 中，下一个提供的代码段使用 `seaborn` 的 `countplot` 函数生成一个 `countplot`，以可视化每位乘客在泰坦尼克号上拥有的兄弟姐妹/配偶数量的分布。图中的每个条形代表特定数量的兄弟姐妹/配偶，x 轴表示兄弟姐妹/配偶的数量 (`sibsp`)，y 轴表示出现频率，其中使用注释在每个条形的顶部显示确切的计数值。请观察 图 16.39 查看使用 `seaborn` 函数的计数图：

![](img/Figure_16.39.jpg)

图 16.39：展示泰坦尼克号上兄弟姐妹/配偶计数图的图像

现在，在 图 16.40 中，下一个代码段使用数据框 `mydf` 中的 `fare` 列生成一个直方图。它将票价数据分为 30 个区间，并将其可视化为直方图。直方图中的条形采用深蓝色和 0.6 的透明度级别进行样式设置，使其部分透明。此可视化有助于理解乘客在泰坦尼克号上支付的票价的分布和范围，如 图 16.40 所示：

![](img/Figure_16.40.jpg)

图 16.40：展示 `fare` 列直方图的图像

在接下来的 图 16.41 中显示的下一个代码段，生成一个箱线图，比较泰坦尼克号上不同乘客等级 (`pclass`) 的年龄分布。首先，代码使用 `plt.figure(figsize=(8,7))` 设置图形大小，以确保可视化清晰。然后，创建一个 `seaborn` 箱线图 (`sns.boxplot`)，x 轴代表乘客等级，y 轴表示年龄。随后，代码使用 `quantile` 方法计算每个乘客等级的年龄的第 25、第 50（中位数）和第 75 百分位数。这些百分位数值存储在单独的数据框 (`p25`, `p50`, `p75`) 中。

最后，向箱线图添加注释，以标记每个乘客等级的这些百分位数的位置。注释在图中的相应位置显示百分位数值，如以下 图 16.41 所示：

![](img/Figure_16.41.jpg)

图 16.41：展示使用 `pclass` 与 `age` 创建箱线图代码的图像

执行前面的代码后，我们将得到带有注释的箱线图，如 图 16.42 所示：

![](img/Fig16_42_(1).jpg)

图 16.42：展示比较年龄分布与 `pclass` 的箱线图的图像

接下来，图 16.43 中的代码段定义了一个函数 `myinput_col`，该函数接受一个列表 `mycols` 作为输入参数：

![](img/Figure_16.43.jpg)

图 16.43：展示 `myinput_col` 函数用法的图像

该函数从 `mycols` 中提取两个元素：年龄 (`MyAge`) 和乘客等级 (`MyPClass`)。然后，它使用 `mypd.isnull(MyAge)` 检查年龄值是否为空。如果为空，函数根据乘客等级分配一个默认年龄：1 等舱为 37，2 等舱为 29，3 等舱为 24。如果年龄值不为空，则返回原始年龄值。

最后，使用 `apply` 方法将该函数应用于数据框 `mydf` 的 `age` 和 `pclass` 列。该函数按行应用 (`axis=1`)，结果被赋值回 `mydf` 的 `age` 列。此过程根据乘客等级填补数据框中缺失的年龄值，确保每位乘客都有一个非空的年龄值以供进一步分析。




之后，我们再次使用`seaborn`库中的热力图概念，将空值与每个列进行可视化，如图 16.44 所示。我们可以观察到`age`列中没有空值，只有其余三列存在空值。这就是分析数据集中特定列缺失值的好处。

![](img/Figure_16.44.jpg)

图 16.44：显示处理`age`列空值后可视化的图像

现在，我们可以看到`deck`列有更多的 NaN 值。为了替换 NaN 值，我们必须使用特征工程进行概念分析，这将在我们下一本书《机器学习》中介绍。因此，目前我们只需使用如图 16.45 所示的代码段删除此列：

![](img/Figure_16.45.jpg)

图 16.45：显示删除`deck`列的图像

之后，我们将再次使用`seaborn`库中的热力图概念，将空值与每个列进行可视化，如图 16.46 所示。我们可以观察到只有其余两列（即`embark`和`embark_town`）存在空值。

![](img/Figure_16.46.jpg)

图 16.46：显示处理`deck`列空值后可视化的图像

图 16.47 中提供的代码片段首先使用该列的众数（最频繁的值）填充数据框`mydf`中`embarked`列的空值。众数通过使用`mode()`函数获得，`[0]`用于在存在多个众数时访问第一个众数。然后使用`fillna()`函数将空值替换为计算出的众数值。对`embark_town`列重复相同的过程。

随后，使用`Seabornʼs heatmap`函数生成热力图，以可视化数据框`mydf`中缺失值的分布。热力图将空值表示为`True`（缺失），非空值表示为`False`（存在），从而可以轻松识别不同列中缺失数据的模式。此可视化有助于评估数据集的完整性，并识别需要进一步数据清理或插补的潜在区域。请参考下图以更好地理解：

![](img/Figure_16.47.jpg)

图 16.47：显示使用热力图无空值显示的图像

然后，我们使用`mydf.info()`代码语句向用户显示数据框结构和内容的简明摘要，该语句在 Jupyter Notebook 中显示。

图 16.48 中的下一个代码段显示了`mypd.get_dummies()`函数，当应用于像`mydf['embarked']`这样的分类列时，它会为该列中的每个唯一类别生成虚拟变量。每个唯一类别成为一个新的二进制（0 或 1）列，指示原始数据框中每一行是否存在该类别。设置`drop_first=True`会删除第一个虚拟变量，以避免回归模型中的多重共线性。在此特定情况下，使用`head()`显示结果数据框的前五行。因此，此代码为`mydf`中的`embarked`列生成虚拟变量，`head()`显示结果数据框的前几行。

![](img/Figure_16.48.jpg)

图 16.48：显示为`embarked`列中每个唯一类别生成虚拟变量的图像

在图 16.49 的代码片段中，使用`mypd.get_dummies()`为数据框`mydf`中的分类列`sex`和`embarked`创建虚拟变量。设置`drop_first=True`参数以删除第一个虚拟变量，避免多重共线性。创建虚拟变量后，使用`drop()`方法沿列轴（`axis=1`）从数据框`mydf`中删除原始分类列`sex`、`embarked`和`embark_town`。此步骤删除原始分类列，因为在创建虚拟变量后不再需要它们。最后，使用`mydf.head()`显示修改后的数据框`mydf`的前五行，该数据框现在包含`sex`和`embarked`列的虚拟变量，而不是原始分类数据。

![](img/Figure_16.49.jpg)

图 16.49：显示从数据集中删除 3 列后的图像

下一行代码段如图 16.50 所示，将原始数据框`mydf`与为`sex`和`embarked`列生成的虚拟变量水平组合。通过使用`mypd.concat()`，它将这些虚拟变量附加到原始数据框，扩展其特征以进行后续分析或建模。

![](img/Figure_16.50.jpg)

图 16.50：显示附加`sex`和`embarked`列虚拟变量后的最终数据集的图像

## 结论

在本章中，我们通过探索两个不同的数据集，学习了数据科学方法的实际应用。第一个案例研究将注意力转向电气故障分类数据集，指导参与者使用不同的数据科学库进行类似的探索。第二个案例研究侧重于泰坦尼克号数据集，利用一系列数据科学库和自动化 EDA 工具。学习者将使用流行的 Python 库，如`pandas`、`numpy`和`seaborn`来预处理和可视化数据，深入了解影响乘客生存的因素。通过这些案例研究，我们相信读者已经获得了应用数据科学技术的实践经验，并全面理解了如何利用不同的工具处理不同的数据集。

## 要点回顾

*   明确定义案例研究目标和问题陈述。

*   收集和预处理数据以确保质量和一致性。

*   利用 EDA 了解数据集特征、分布和关系。

*   迭代应用 EDA 以验证假设并指导进一步探索。

*   采用数据可视化技术有效地向利益相关者传达发现。

*   使用适当的图表和可视化来表示不同的数据类型和关系。

*   利用 Python 库，如`Pandas`、`NumPy`、`Matplotlib`和`Seaborn`进行 EDA 和可视化。

*   记录关键发现、见解和建议，以支持决策过程。

## 问题

1.  探索所有内置`seaborn`数据集的案例研究。

2.  编写执行 EDA 的步骤。

3.  在应用任何机器学习算法之前，我们需要进行数据可视化吗？

4.  为什么需要探索数据集中具有缺失值的列？

5.  使用数据科学库和自动化 EDA 工具探索房屋预测数据集的案例研究。

加入我们书籍的 Discord 空间

加入书籍的 Discord 工作区，获取最新更新、优惠、全球科技动态、新书发布以及与作者的交流会：

[`discord.bpbonline.com`](https://discord.bpbonline.com)

![](img/fm1.png)

# 索引

## A

`Anaconda`，安装步骤 5-10

`annotate()` 183

`append()` 86

`apply()` 301

`arange()` 32

数组，类别

`concatenate()` 69, 71

`dstack()` 74, 75

`hstack()` 73

`stack()` 71, 72

`vstack()` 72-74

`array_split()` 81

`astype()` 254

`axes_style()` 380

## B

条形图，元素

`annotate()`函数，使用 183, 184




## 底部，更改
179, 180

## 颜色，更改
176, 177

## 左对齐
180

## 右对齐
181

## `text()` 函数，使用
182, 183

## 宽度，更改
177, 178

## `barh()`
185

## 条形图
174

### 条形图，步骤
- 自定义 174
- 数据，准备 174
- 显示，分析 174
- 导入 174
- 图表，创建 174

## `belliman_ford`
115

## 广播
53

### 广播，要点
53

### 广播，规则
53, 55

## C

### 可调用对象
219

### `cast()`
353

### ChatGPT 速查表，版本
456-458

### ChatGPT 提示词
438, 439

### ChatGPT 提示词，挑战
- 表达逻辑 458
- 上下文缺失 458
- 错误信息，解读 458
- 知识，应用 458
- 问题，表述 458
- 不熟悉，术语 458

### ChatGPT 提示词错误，查询
454-456

### ChatGPT 提示词库，查询
443-453

### ChatGPT 提示词/Numpy，比较
439

### 聚类条形图
191-193

### `collect()`
362

### `concatenate()`
69

### `ConvexHull`
117

### `create_report()`
468

## D

### 数据框，方面
- 列名，重命名 292, 293
- 索引标签，重命名 290-292
- 索引位置，访问 284-288
- `in`/`not`，运算符 298, 299
- 带查询的名称，处理 299, 300
- `nlargest()`/`nsmallest()`，使用 304, 305
- Pandas，处理 307-309
- Pandas，修改 312, 314
- 查询，过滤 296, 297
- 行/列，删除 293-296
- 字符串方法，过滤 309-312

### `dataprep`
467

### 数据科学，术语
- 定性变量 379
- 定量变量 378

### 使用 autoviz 的数据集
475-478

### 使用 dataprep 的数据集
467-472

### `delete()`
87

### `diag()`
40

### `distplot()`
408

### `dot()`
89

### `drop()`
293

### `drop_duplicates()`
273

### `dsplit()`
79

### `dstack()`
75

### `duplicated()`
271

## E

### 电气故障分类，案例研究
488-503

### 元素搜索
83

### 元素搜索，方法
- 基于条件，选择 84
- `where()` 83

### `empty()`
42

### `endswith()`
309

## F

### `FacetGrid`
430

### FacetGrid，概念
432-434

### FacetGrid，关键特性
430

### FacetGrid，关键点
430

### FacetGrid，用例
431

### `flatten()`
63

## H

### `head()`
212

### `hist()`
496

### 直方图
195-197

### 水平条形图
185, 186

### `hsplit()`
78

### `hstack()`
73

## I

### `insert()`
85

### 插入元素
84

### 插入元素，方法
- `append()` 86, 87
- `insert()` 85, 86

### 积分
120

### 积分，类型
- 重积分 122, 123
- 单积分 121

### 插值
124

### 插值，类型
- 一维插值 124, 125
- `splev` 函数 128-131
- 样条插值 125-128
- `splrep` 函数 128

### `iris.csv`
330

### `isin()`
266

### `isnull`
269

## J

### 联合图
426-429

### `jointplot()`
426

### 联合图，关键点
- 相关性 427
- 数据，呈现 427
- 分布，比较 427
- 探索性数据分析 427

### 联合图，原因
427

### Jupyter Notebook，组件
- 单元格 13
- 内核 13
- 菜单栏 13
- 输出区域 13
- 工具栏 13

### Jupyter Notebook，见解
11, 12

### Jupyter Notebook，键盘操作
14-16

### Jupyter Notebook，状态
- 命令模式 13
- 编辑模式 13

### Jupyter Notebook，变量
- `In[]` 14
- `Out[]` 14

## K

### `kdeplot()`
408

### 核密度估计图
408-415

### `KDTree()`
118

## L

### 折线图
137, 422, 423

### 折线图数组，实现
138

### 折线图图形尺寸，自定义
152-54

### 折线图，形式
- CLM 147
- MLC 146

### 折线图，图表
- 比较 423
- 相关性，关系 423
- 插值 423
- 时间序列数据 423
- 趋势，分析 423

### 折线图网格线，优化
157-160

### 折线图次网格，可视化
160, 161

### 折线图属性，类型
- alpha 149
- 颜色 143, 144
- 线型 141, 142
- 线宽/标记大小 150
- 标记面颜色 151

### 折线图，使用
154-156

### `linspace()`
34

### `linspace()`，参数
- dtype 34
- endpoint 34
- num 34
- retstep 34
- start 34
- stop 34

### `load_dataset()`
379, 421

### `loc[]`
281

## M

### `minimize()`
102

### `mydf.isnull()`
505

### `myfunc`
123

### `myfunc_eqn`
104

### `myplt.bar()`
174




# N

`ndarray` 元素，访问 48、49

`ndarray` 元素，迭代 49-51

`ndarray`，排序 81、83

`notnull` 269

`nquad` 122

`numpy` 算术运算符，分析 51、52

`numpy` 数组，区别 26-28

`numpy` 数组，函数

`flattern()` 63

`flat` 变量 64

`ravel()` 65、66

`reshape()` 60-62

`resize()` 62

`transpose()` 66、69

`numpy` 数组，模块

`randint()` 43、44

`shuffle()` 44-48

`numpy` 数组，处理

一维数组，创建 29

`arange()` 函数，使用 32、33

带 `dtype` 的数组，分析 31

`diag()` 函数，利用 40、42

`empty()` 函数，利用 42

`eye()` 函数，使用 39、40

`full()` 函数，利用 38

`linspace()` 函数，使用 34、35

嵌套列表，使用 30、31

对象类型，优化 32

`ones()` 函数，利用 37

元组，使用 29、30

`zeros`/`empty` 函数，对比 43

`zeros()` 函数，利用 36、37

`numpy` 数组，相似性 26

`numpy` `linalg` 模块，优化 90、91

`numpy`/`scipy`，区别 94

`numpy`，分割数组

`array_split()` 81

`dsplit()` 79、80

`hsplit()` 78、79

`split()` 76、77

`vsplit()` 78

`nunique()` 274

# P

`Pandas` 布尔值，防止 217、218

`Pandas` 数据，过滤 264-266

`Pandas` 数据框 236

`Pandas` 数据框，属性

`axes` 239

`columns` 239

`dtype` 239

`Pandas` 数据框，构造函数

`columns` 237

`copy` 237

`data` 237

`dtype` 237

`index` 237

`Pandas` 数据框，关键点

算术运算符，优化 248、249

列，添加 250-252

列，排序 258-260

`duplicate` 方法，使用 271、273

`fillna()` 方法 252-256

索引，排序 260、261

空值与行 244-247

`rank()` 方法 262、263

值，排序 256-258

`Pandas` 数据框，方法

`info()` 方法 240-242

`sample()` 方法 243、244

`Pandas`/`Polars`，比较 319

`Pandas`，原因

易用性 318

功能特性 319

性能 318

可扩展性 318

`Pandas` 序列 207

`Pandas` 序列，聚合 224-226

`Pandas` 序列，属性 221

`Pandas` 序列元素，访问 214

`Pandas` 序列，过滤 218、219

`Pandas` 序列，关键点

字典 208

`dtype`，配置 211

`head`/`tail`，方法 212、213

列表，传递 208

`numpy` 数组 209

参数，使用 211、212

`RangeIndex`，防止 210

标量值，优化 209

`Pandas` 序列，切片 214、215

`Pandas` 序列，语法

`copy` 208

`data` 207

`dtype` 207

`fastpath` 208

`index` 207

`name` 208

`Pandas` 序列，用途 223、224

`Pandas` 序列值，提取 216、217

`Pandas` 可视化分析 478-483

饼图 193-195

`plot()` 155

`plot.pie()` 496

`plotting_context()` 382

`Polars` 数据，概念

灵活性 341

惰性求值 341

内存效率 341

模型评估 341

优化 341

并行性 341

相关性 341

`Polars` 数据，操作 330-338

`Polars` 数据，原因

聚合 339

数据合并 340

数据转换 339

过滤 339

性能优化 340

`Polars` 数据，结构

数据框 328-330

序列 327、328

`Polars` 数据，类型

嵌套组 320

数值组 319、320

其他组 321-327

时间组 321

`Polars`，关键方面

聚合 360-362

数组，收集 362-366

类型转换 353、354

列，可视化 349-351

折叠 366

函数 351-353

列表，防止 369-372

`numpy`，使用 372、373

运算符 346-348

字符串 358-360

`PyGWalker` 数据集，使用 462-467

`pyplot` 137

`Python` 2

`Python` 数据科学，库 22、23

`Python` 数据可视化，工具

`Altair` 137

`Bokeh` 137

`Matplotlib` 136

`Plotly` 137

`Seaborn` 137

`Python`，安装步骤 2、3

`Python` 与 Linux，利用 3-5

`Python` 与 macOS，利用 3

# Q




## R

`径向基函数 (RBF)` 132

`randint()` 43

`randint()` 函数，语法

`dtype` 43

`high` 43

`low` 43

`size` 43

`RangeIndex` 210

`rank()` 262

`ravel()` 65

`rename()` 290

`resize()` 62

## S

`scatter()` 455

`散点图` 198, 199, 424

`散点图`，比较

`散点图`，用例

- `聚类` 425
- `相关性`，分析 425
- `分组`，比较 425
- `异常值`，检测 425

`scipy`，类别

- `角度` 97
- `面积` 101
- `二进制` 97
- `能量` 100
- `力` 97
- `长度` 99
- `质量` 98
- `度量` 96
- `功率` 101
- `压力` 99
- `速度` 100
- `温度` 100
- `体积` 99

`scipy` 图，函数

- `邻接矩阵` 113
- `connected_components`，方法 113-115
- `Dijkstra`，方法 114
- `Floyd-Warshall`，方法 114

`scipy` 优化器，可视化 101-105

`scipy` 稀疏矩阵，类型

- `块稀疏行 (BSR)` 107, 108
- `压缩稀疏列 (CSC)` 108, 109
- `CSR` 109, 110
- `坐标列表矩阵 (COO)` 108
- `对角稀疏矩阵` 110
- `键字典 (DOK)` 111
- `基于行的链表 (LIL)` 112, 113

`Seaborn`，架构 379-381

`Seaborn 箱线图`，配置 400-404

`Seaborn`，概念 384-386

`Seaborn 热力图`，配置 391-395

`Seaborn`，调色板

- `发散型` 389-391
- `定性型` 386-388
- `顺序型` 388, 389

`set_style()` 380

`show()` 156

`sort()` 81

`sort_index()` 260

`sort_values()` 256

`splev` 128

`split()` 76

`splrep()` 128

`stack()` 71

`堆叠条形图` 187, 188

`堆叠条形图`，分解 188, 189

`startswith()` 309

`str()` 185

`subplot()` 202

## T

`tail()` 213

`text()` 182

`tight_layout` 182

`泰坦尼克号数据集`，案例研究 504-519

`title()` 156

`transpose()` 66

## U

`unique()` 274

`unique/nunique` 方法，用途 274, 275

## V

`小提琴图` 416-422

`VisualStudio`

- 参考链接 16

`VSCode`，演示程序 20, 21

`VSCode`，安装步骤 16-20

`vsplit()` 78

`vstack()` 72

## W

`where()` 83, 305

## X

`xlim` 165, 166

