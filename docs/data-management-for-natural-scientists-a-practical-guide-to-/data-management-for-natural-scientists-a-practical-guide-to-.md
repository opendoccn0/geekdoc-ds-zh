

Matthias Hofmann

# 面向自然科学的数据管理

## 相关推荐

**共情式创业工程**
*缺失的要素*
David Fernandez Rivas, 2022
ISBN 978-3-11-074662-4, e-ISBN 978-3-11-074682-2

**大数据管理**
*大数据分析的数据治理原则*
Peter Ghavami, 2021
ISBN 978-3-11-066291-7, e-ISBN 978-3-11-066406-5

**化学数据科学**
*人工智能、大数据、化学计量学与量子计算（基于Jupyter）*
Thorsten Gressling, 2021
ISBN 978-3-11-062939-2, e-ISBN 978-3-11-062945-3

**风险管理与教育**
Thierry Meyer, Genserik Reniers and Valerio Cozzani, 2019
ISBN 978-3-11-034456-1, e-ISBN 978-3-11-034457-8

Matthias Hofmann

# 面向自然科学的数据管理

使用Python进行数据提取与存储的实用指南

DE GRUYTER

作者
Matthias Hofmann
Peter-und-Paul-Weg 1
84558 Tyrlaching
Germany
matthias.j.hofmann@gmx.de

ISBN 978-3-11-078840-2
e-ISBN (PDF) 978-3-11-078843-3
e-ISBN (EPUB) 978-3-11-078853-2

**美国国会图书馆控制号：2022949062**

**德国国家图书馆出版的书目信息**
德国国家图书馆将此出版物收录于《德国国家书目》；详细的书目数据可在互联网上查阅：http://dnb.dnb.de。

© 2023 Walter de Gruyter GmbH, Berlin/Boston
封面图片：上：Gettyimages / phototechno；下：Gettyimages / Mironov Konstantin
排版：VTeX UAB, Lithuania
印刷与装订：CPI books GmbH, Leck

www.degruyter.com

## 致谢

若没有我有幸在旅程中与之共事的人们的帮助与支持，撰写本书是不可能的。特别感谢慕尼黑工业大学的Torben Gädt教授博士和Tobias Lange博士，他们对书稿进行了批判性审阅，并对本书所述数据处理工作流中的关键步骤提出了他们的见解。

此外，我要感谢De Gruyter团队，他们给了我撰写本书的机会，使其最终得以呈现，旨在服务于自然科学领域的从业者，提升他们的数据处理、分析和可视化能力。

最后，也是无尽的，我要感谢Katharina。在最初的*为什么又写一本书？*之后，你提供了写作期间所需的持续支持和包容。谢谢你。

## 使命

本书旨在提供一个“动手实践”的指南，介绍针对自然科学（如化学、材料科学等）领域生成的数据进行底层数据处理的常规方法。与许多实际用例一样，从实验设备获得的原始数据文件将作为本书讨论的起点。在大多数典型场景中，这些原始数据文件包含复杂信息，最好由相应制造商提供的专有软件读取。根据*数据金字塔*模型——*数据—信息—知识—智慧*，第一步是从原始数据文件中提取*数据*。接下来，将通过使用易于获取的工具，演示如何从收集的*数据*中提取*信息*，即特征参数。重点尤其在于使用高级编程语言Python实现从*数据*到*信息*的关键转换步骤。

https://doi.org/10.1515/9783110788433-201

此外，本书还将讨论存储提取的数据和信息的多种选项——从易于构建的文件浏览器系统、本地数据库到更高级的数据库系统——但后者并非本书的重点。最后，将介绍处理后的实验数据的可视化选项，并解释更详细分析的可能方法。整个过程将基于一个简化的实际案例进行讲解。

## 目标读者

本书旨在面向自然科学领域的研究生（可能不包括基因组学等使用更先进技术的“数字运算”学科），他们希望提升数据处理技能和能力，以实现其实验结果的长期可访问性。同样，本书的潜在读者还包括希望确保实验收集的数据能在多届学生之间可持续长期使用的大学教席负责人。另一个可能的目标受众是所述领域中无法或不愿雇佣全职开发人员来处理高级数据库环境的中小型公司，以及具有强大数据管理背景的科研人员。从这个意义上说，本书的目标是促进科学家和数据工程师之间对彼此需求的相互理解。

## 假设

本书不要求具备Python脚本编写或数据管理的深入预备知识，但假定读者熟悉诸如创建文件夹和文件等基本概念。具备一些使用脚本语言的先前经验无疑是有帮助的，但对于理解本书的核心思想和遵循提供的代码片段并非强制要求。
本书中的示例均使用Windows平台上的Python 3创建。

## 本书不是……

本书不应被理解为涵盖用于组织与示例科学问题相关数据的所有*包*和函数的全栈参考书。因此，本书不会深入解释*参数*和*关键字参数*，即传递给Python函数的参数。特别是对于那些在本书示例范围内未使用的参数。在此，建议参考相关包丰富且最新的在线文档。

对于这些网站，与您安装版本匹配的文档可随时获取。¹,²,³ 此外，本书不声称在每一行代码中都达到编程卓越或语法完美。相反，它浓缩了我过去几年在科学背景下日常使用Python所获得的经验教训。简而言之，这是一本由一位*实践者*为未来的实践者所写的书。

## 本书内容

# 第一章：呈现挑战

实验数据以多种形式存在。为了确保对付出努力生成和获得的实验数据进行长期可持续访问，任何计划为自然科学数据建立明确数据管理系统的人，都必须解决以下挑战（此处以问题形式提出）：

- 如何使结果对你自己、你的同事、你的研究所和/或你的雇主可访问？
- 如何最好地利用数据？这包括基于实验证据得出有意义的结论，以实现数据驱动的决策。
- 数据收集完成后，如何处理新问题？
- 如何重用实验结果？
- 如何共享*数据*和*信息*？

# 第二章：Python快速入门

本章将介绍让Python安装运行起来的最基本内容。此外，还将介绍本书其余部分中使用的*脚本*编写的关键概念。

- 如何通过发行版（如WinPython或Anaconda）安装Python？
- 为什么本书使用Python？
- *Python之禅*。
- 关键数据结构。
- 关键包。

本章将展示基本的代码示例，并解释在集成开发环境（IDE）*spyder*中进行原型设计/脚本编写的基础知识。

1 https://pandas.pydata.org/docs/
2 https://seaborn.pydata.org/api.html
3 https://matplotlib.org/stable/api/index

# 第三章：数据处理的步骤

在科学领域，或者可能在任何其他领域，*主要*挑战可能是沿着本章定义的*数据金字塔*向上攀登。根据这一概念，*信息*由*数据*定义，*知识*由*信息*定义，*智慧*由*知识*定义。理解的关键在于认识到，如果不经过底层阶段，我们就无法攀登到这个金字塔的上层区域。本质上：没有*数据*就没有*智慧*。

这个问题也与我们通常如何从实验设备获取结果有关。大多数时候，它们仅仅以或多或少可访问的方式提供*数据*，即*数据金字塔*的最低层级。掌握这些*数据*，即可视化结果，感觉像是巨大的一步。然而，实际上，我们尚未上升到金字塔的下一步。我们只是迈出了第一步。

根据这一模式，深入理解如何访问底层——*数据*和*信息*——将是本书大部分内容的重点。

# 第四章：从实验文件到数据

获取实验结果文件中的*数据*部分是所有后续数据处理步骤的关键。因此，让我们从Python脚本编写之旅的起点开始，从源头解决问题。以下主题将被讨论：

- 如何从实验结果文件中提取和分离*数据*、*元数据*和*信息*？
- *正则表达式*如何在此任务中帮助我们？

# 第五章：从数据到信息

对于拥有丰富*领域知识*的各领域专家来说，这可以被合理地视为“有趣的部分”。长期的直觉可以基于实验数据“转化为”可量化的参数。建议采用四步法从现在可用的*数据*（没有额外上下文的纯数字）中提取*参数*（相关和/或特征数字），即*信息*：

- 可视化收集的*数据*，
- 提取该领域普遍接受的参数（最先进的参数），
- 提取*可能*对特定分析目的有趣但该领域通常不考虑的参数，以及
- 编译对应于样本的参数集。

为了说明这个想法，让我们考虑一些热重分析（TGA）的示例结果。在这种方法中，样品的质量在加热过程中被测量。在推导出的相对质量与温度关系图中的“台阶”与特征性的化学分解过程相关。从中，我们提取一个温度*T1*，即在升温过程中质量发生最大变化时的温度。

为便于理解，此处将其视为*标准参数*。此外，我们将在特定温度下提取的剩余重量 w2 作为*自定义参数*。该值可能具有相关性，例如，出于工艺原因，如确保在设备限定的工艺条件下，残留组分的最低含量。

![](img/0abb1ac849e7c71d8681e7c99bb51867_8_0.png)

在本书后续的实际示例中，将使用 Python 脚本提取参数。

# 第6章：数据与信息的存放位置

以某种方式存储*数据*和*信息*是确保其长期可访问性及长期使用的关键一步。根据数据量以及您环境中可能的限制（如访问和管理权限），存在多种复杂程度不同的方法：

- 基础方法：使用通过脚本填充的文件夹结构，并遵循严格的命名约定。文件不应手动打开和修改。依赖此方法的一个缺点是需要保持严格的纪律性。
- 中级方法：使用本地数据库文件，例如 Python 自带的 *SQLite* 或 *Microsoft® Access®*。
- 高级方法：使用托管数据库，如 *MySQL* 或 *PostgreSQL*。

其核心思想仅仅是建立一个“空间”，以易于搜索、查找和访问的方式提供*数据*和*信息*。本章将详细展示两个示例：

- 通过 Python 脚本保存到有组织的文件夹结构。
- 通过 SQLAlchemy 保存到 *SQLite* 数据库（包含 SQLAlchemy 基础介绍）。

# 第7章：数据与信息的可视化方法

一旦存储在文件夹结构或数据库中，便有多种可视化方式，涵盖不同的用户友好度和复杂度：

- Python 脚本加上可视化库，如 matplotlib 和/或 seaborn。
- 拖放式解决方案和专用软件（Microsoft® Power BI Desktop®、Tableau、Origin）。
- 自定义图形用户界面（GUI）。由于本书范围有限，此主题将不作详细讨论。

# 第8章：响应经验教训/事后信息

在大多数实际情况下，在进行和分析实验的过程中会产生一些见解。理想情况下，您从一系列实验或项目的一开始，就从收集的*数据*中提取了*正确*的参数，即*信息*片段。

另一种常见情况是，您在某个中间点或结束时发现，本应收集其他参数——无论是为了您自己的实验，还是为了同事过去进行的实验。

只要能够访问*数据*，事后仍然可以提取更多参数。此处将展示一种使用 Python 和 SQLAlchemy 通过 SQLite 数据库向现有数据和信息集中添加更多参数的方法。

回到之前介绍的 TGA 示例，您可能会发现观测质量最大变化的*起始温度* T3 是一个高度相关的参数。因此，可以轻松地从*数据*中提取该值，并将其包含在已有的列表中。

![](img/0abb1ac849e7c71d8681e7c99bb51867_9_0.png)

# 第9章：接下来的方向

那么，根据*数据金字塔*的概念，您是否还在等待*知识*甚至*智慧*？现在，您的*数据*和*信息*已经整理完毕，至少有机会通过数据科学这一庞大领域所普及的技术来实现这一目标。

第一步可能涉及*线性建模*。但更复杂的方法，如*神经网络*或其他*机器学习*技术，也可以应用于（较大的数据集）以从您的实验中提取见解和结论。

在较小规模上，即当无法获取成千上万甚至更多可比实验时，科学家通常因其简单性和清晰的*因果模式*而倾向于线性模型。例如，如果参数 A 增加，值 B 也会增加（在其他条件不变的情况下）。

自然科学领域一个常被忽视的途径可能是严格的*因果分析*。其目标是通过先前定义的、由*图*表示的假设，在可观察变量和结果之间建立因果关系。为了阐明这种高度有趣的操作模式，本章末尾给出了一个专为自然科学领域设计的小示例。

# 第10章：结论

本书描述的数据处理流程的各个步骤将被重述，并重点关注与每个步骤相关的挑战。

## 本书使用的约定

本书使用以下排版约定：

*斜体*
用于新术语、URL、文件名、文件扩展名、路径名和目录。
等宽字体
用于命令、选项、变量、属性、键、函数、类型、类、方法和模块。
小型大写字母
用于结构化查询语言（SQL）关键字和查询。

> 此环境表示一些附加信息。

> 此环境表示需要关注所描述的问题。

> 此环境表示基于提及的代码片段进行一些练习的选项。

## 关于代码片段

如果您认为本书中的代码片段对您的项目有用，我们感谢您的署名，但这并非必须。署名通常包括标题、作者、出版商和 ISBN。对于本书，可以是“*Data Management for Natural Scientists* by Matthias Hofmann, De Gruyter, 2023, ISBN 978-3-11-078840-2”。

## 致谢

以下展示的示例性实验结果文件和 Python 脚本可免费获取，地址为：

- https://www.degruyter.com/document/isbn/9783110788433/html，以及
- https://github.com/mj-hofmann/Data-Management-for-Natural-Scientists.

## Microsoft® 版权内容

本书中对 Microsoft 产品的引用和截图均符合 Microsoft 版权内容的使用条件（https://www.microsoft.com/en-us/legal/intellectualproperty/copyright/permissions）。因此，它们的使用已获得 Microsoft 的许可。

## 目录

致谢 — V

1. 提出挑战 — 1
2. Python 快速入门 — 4
   2.1 为什么选择 Python？ — 4
   2.2 启动 — 4
   2.3 基本数据类型 — 8
       2.3.1 整数、浮点数和字符串 — 8
       2.3.2 列表 — 11
       2.3.3 元组 — 13
       2.3.4 字典 — 14
       2.3.5 数据框 — 16
   2.4 基本结构 — 23
       2.4.1 if 条件 — 23
       2.4.2 for 循环 — 24
       2.4.3 zip — 25
       2.4.4 函数 — 26
       2.4.5 try 和 except — 29
       2.4.6 用户定义的包和模块 — 30
   2.5 小结 — 33
3. 数据处理的步骤 — 34
   3.1 数据金字塔入门示例 — 35
   3.2 关于智慧层级的误解 — 36
   3.3 在数据金字塔的层级中导航 — 37
   3.4 小结 — 39
4. 从实验文件到数据 — 40
   4.1 挑战 — 40
   4.2 介绍示例性结果文件结构 — 41
   4.3 伪代码 — 46
   4.4 访问数据和信息的快捷方式：pandas 函数 — 47
   4.5 读取文件内容 — 48
   4.6 用于访问数据和信息的正则表达式 — 49
       4.6.1 从“收集的数据”部分访问数据 — 51
       4.6.2 从“一般信息”部分访问数据 — 57
   4.7 构建自定义 file_to_data 模块 — 64
   4.8 通过自定义模块提取数据和信息 — 70
   4.9 进一步考虑 — 71
   4.10 小结 — 72

5. 从数据到信息 — 73
   5.1 建议的文件夹组织方式 — 73
   5.2 伪代码 — 75
   5.3 基于现有功能构建 — 76
   5.4 用于识别参数的基本数据可视化 — 76
   5.5 逐步提取参数 — 80
   5.6 从实验确定的值中选择 CMC — 84
   5.7 构建 data_to_information 模块 — 86
   5.8 使用自定义 data_to_information 模块 — 89
   5.9 小结 — 91

6. 数据与信息的存放位置 — 92
   6.1 最简选项：有组织的文件夹结构 — 93
   6.2 调整模块函数 — 98
   6.3 仅一个数据点... — 100
   6.4 从多个文件收集数据和信息 — 102
   6.5 更高级：使用 SQLite — 106
   6.6 创建数据库 — 107
   6.7 创建表 — 107
   6.8 填充表 — 111
   6.9 关系型结构的优势 — 114
   6.10 小结 — 117

7. 数据与信息的可视化方法 — 119
   7.1 数据源和可视化选项 — 119
   7.2 Python 脚本 + matplotlib 和/或 seaborn — 122
       7.2.1 通过 SQLAlchemy 获取和选择数据 — 122
       7.2.2 通过 pandas 获取和选择数据 — 124
       7.2.3 通过 matplotlib 绘图 — 127
       7.2.4 通过 seaborn 绘图 — 129
   7.3 专用可视化软件 — 132
       7.3.1 通过 Microsoft® Power BI Desktop® 连接数据 — 133
       7.3.2 构建数据模型 — 136
       7.3.3 可视化 — 138
   7.4 小结 — 141

8. 响应经验教训 — 142
   8.1 采取另一种视角 — 142
   8.2 从数据中提取和摄入额外参数 — 143
   8.3 扩展现有的数据库表 table_parameters — 148

## 9 接下来该怎么做

9.1 线性模型
9.2 因果分析
9.3 dowhy？
9.3.1 将问题建模为因果图
9.3.2 识别因果效应
9.3.3 估计因果效应
9.3.4 驳斥估计结果
9.4 总结

# 10 结论

# A 打包自定义模块

## B 通过 SQLAlchemy 为表和列添加注释

## C 关于版本控制系统的说明

## D 所用 Python 和软件包版本概览

# E 通过 pd.read_csv 提取数据

# F 安装 ODBC 驱动程序

## 图表列表

## 参考文献

## 索引

# 1 提出挑战

![](img/0abb1ac849e7c71d8681e7c99bb51867_16_0.png)

实验数据以多种形式呈现。大多数情况下，我们将处理与单个样本或实验相关的*数据*。这种*数据*可以是对应于该样本的*单个数据点*或*单个值*，也可以是涵盖*多个值*到由数十、数百或数千个点组成的*大型数据集*。根据学科和关注领域的不同，对“*大型*”的定义可能存在很大差异。

为了演示关键概念，我想参考表面化学中描述吸附行为的一个基本概念：水溶液表面活性剂¹的*表面张力等温线*。请不用担心，因为接下来会有更多关于这一特性的介绍，但让我们暂时把科学部分放在一边。在这种情况下，可以观察和收集任一层面的*数据*：单个数据点（或称为值或标量）、多个数据点以及更大的数据集。实验“在不同浓度下将表面活性剂溶解在水中，并在给定温度下测量所得表面张力”可以在以下每个层面上进行描述：

- *单个值*或*单个数据点*：表面张力等温线经常用于测量纯表面活性剂在水中的情况。该表面活性剂的分子质量是一个单一数字，可用于描述该化学物质的特性，因此也在一定程度上描述了该实验。
- *多个值*：实验中使用的表面活性分子具有特征性的分子结构和化学组成。这两个特性都可以用特征字符串表示。简化分子线性输入规范（SMILES）指定了分子内原子如何相互连接。这是通过短 ASCII 字符串²实现的。大多数分子编辑器都能够识别 SMILES 并表示相应的分子结构。表面化学领域研究最深入的分子之一是十二烷基硫酸钠。其化学式为 C₁₂H₂₅NaSO₄，其 SMILES 代码为 CCCCCCCCCCCCOS(=O)([O-])=O.[Na+]。表面活性剂的分子结构在此仅作为分子的另一种表示形式展示。

![](img/0abb1ac849e7c71d8681e7c99bb51867_17_0.png)

如果我们想根据所用化学品的分子结构来描述这个表面张力实验，那么表示方式不止一种。在这里，结构式和 SMILES 代码同样为我们提供了关于分子内键合的信息。与之前的*单个值*情况不同，这里不止一个正确答案，因此称为*多个值*。

- *更大的数据集*：表面张力等温线由表面张力、对应浓度和当前温度的有序列表构成。这些三元组被称为*元组*。根据您或您实验室团队的目标，例如，一个表面张力等温线可能只包含五个或数十个元组。然而，如果您有专用设备，那么包含一百个或更多元组的表面张力等温线是很容易获得的。

表 1.1 总结了在表面张力等温线实验中遇到的上述数据类型。

即使从这些简单的考虑中，也很明显，有许多事情需要“正确”去做，但也可能“做错”。撇开如何捕获感兴趣的量以及如何以正确方式捕获这些量的科学问题不谈，本书的重点将放在以下主要挑战上：

- 如何使结果对您自己、您的同事、您的雇主或机构，甚至更广泛地对人类可访问？收集实验数据是一回事。在之后找到它——连同所有必要的上下文——完全是另一回事。查找和访问数据将是本书的重要组成部分。
- 如何充分利用数据？基于实验证据得出有意义的结论可能是科学背景下的主要任务。当然，这在商业背景下数据驱动型组织的决策中也高度相关。最近，关于“*数据驱动*”和“*数据知情*”这两个术语存在一些争议。前者意味着让数据指导决策过程，而后者则将数据仅仅视为对直觉的合理性检查。从这个意义上说，数据应被用来证实您关于特定主题的直觉或信念。反过来，与您的想法和信念相矛盾的数据应被理解为重新思考它们的机会。如果操作得当，实验现实几乎从不撒谎。在某些情况下，根据新获得的实验证据重新思考那些被认为确定的关系可能是明智的。在某种意义上，这就是“*数据知情*”的含义。
- 数据收集完成后，如何回应新的问题？想要从另一个角度审视某个实验的冲动是一种非常常见的模式——并且完全自然。一旦进行了某种分析，我们就会从结果中学到一些东西，获得见解，并对数据中可能隐藏的其他内容产生新的想法。在本书后面的章节中，将使用前面简要介绍的表面张力等温线示例，演示提取额外参数并将其纳入现有结构的过程。

描述了这些挑战和问题后，舞台已经搭建好，可以深入探讨更实际的方面。接下来，将提供一个关于示例表面张力数据管理的分步教程。为了进行数据处理、分析和绘图，我们将主要依赖 Python。

表 1.1：描述表面张力等温线实验。

| 数据类型 | 感兴趣的量 | 示例值 |
|---|---|---|
| 单个值 | 纯表面活性剂的分子质量 | 288.372 g. mol⁻¹ |
| 多个值 | 分子结构和化学式 | C₁₂H₂₅NaSO₄, CCCCCCCCCCCCOS(=O)([O-])=O.[Na+] |
| 数据集 | 浓度、表面张力和温度的实验元组 | 0.00239 mol L⁻¹, 69.7 mN m⁻¹, 24.6 °C<br>0.01014 mol L⁻¹, 64.9 mN m⁻¹, 24.6 °C<br>0.01809 mol L⁻¹, 58.3 mN m⁻¹, 24.8 °C<br>0.03286 mol L⁻¹, 49.8 mN m⁻¹, 25.1 °C<br>0.04293 mol L⁻¹, 45.7 mN m⁻¹, 25.2 °C<br>0.06350 mol L⁻¹, 39.9 mN m⁻¹, 24.7 °C<br>0.08037 mol L⁻¹, 36.6 mN m⁻¹, 24.8 °C<br>0.08713 mol L⁻¹, 36.7 mN m⁻¹, 24.7 °C |

¹ *表面活性剂*是*表面活性剂*的简称。
² ASCII 代表美国信息交换标准代码。它是文本数据的一种常见*字符编码*。字符编码描述了将计算机可处理的数字分配给人类可读字符的特定过程。在标准 ASCII 编码数据中，128 个字母、数字或特殊附加字符以及控制码都有唯一的值。

# 2 Python 快速入门

![](img/0abb1ac849e7c71d8681e7c99bb51867_19_0.png)

## 2.1 为什么选择 Python？

在本书中，*Python* 是处理、操作数据以及进行基础可视化等所有任务的首选工具。让我解释一下，为什么这种方法也可能适合你的项目。

在 Python 官方网站¹上，它被描述为一种*让你快速工作并更有效地集成系统*的*编程语言*。任何读过几行 Python 代码的人都会同意，该项目专注于*代码可读性*和易于*理解的语法*的哲学显然已经实现——至少与其他编程语言相比是这样。为了反映这一特点，人们创造了*Pythonic*（Python 风格）这个术语。这一基本特性为 Python 提供了相当低的入门门槛：无论是对于编程初学者，还是希望学习一门新编程语言的更有经验的程序员都是如此。此外，它是一个开源项目，拥有庞大的活跃用户和贡献者社区。在撰写本书时，Python 一直是最受欢迎的编程语言之一。²

Python 的进一步优势包括其多功能性，这得益于专门的库，涵盖数据科学、科学计算、图像处理、计算机视觉、网络编程与爬虫等众多领域。此外，丰富的文档可用性也是支持 Python 的另一个方面。

## 2.2 启动

在开始第一个编码示例之前，我想让你熟悉一些在系统上启动和运行 Python 的选项。请注意，本书中展示的示例是在 Windows 平台上运行的。第一步，你可以下载众多 Python *发行版*之一。这些发行版包含 Python 编程语言、常用的*包*以及一个*集成开发环境（IDE）*。就个人而言，我经常使用

- Anaconda (https://www.anaconda.com/) 和
- WinPython (https://winpython.github.io/)。

要安装 Anaconda，请导航至下载区域 (https://www.anaconda.com/products/distribution)，选择你的操作系统并按照安装向导操作。整个过程应在几分钟内完成。为了验证 Python 的安装，请转到命令行并输入

```
python --version
```

或

```
python -V
```

无论哪种方式，响应都应该是你的 Python 安装版本号，例如 3.9.1。本书中展示的示例是使用 Python 3 版本开发的。

关于前面提到的随发行版附带的*包*，简单来说，它们用于扩展 Python 本身的功能和能力栈。例如，有几个包允许或多或少地交互式地绘制数据，有用于机器学习的包，有专门用于处理自然科学数据的包，还有计算机视觉包。这个列表可以（几乎）无限地延续下去，并且在不断增长。如果你实在找不到合适的模块，也可以选择编写自定义包，并通过 Python 包索引 PyPI 将其提供给社区。³

Anaconda 和 WinPython 附带的 IDE 叫做 *spyder*。与其他选项相比，spyder 提供的功能较少，但界面布局良好。尽管如此，对于本书所示的脚本编写目的来说，它是一个绝佳的选择。图 2.1 展示了 spyder 的截图。

得益于运行单行代码或包含在*单元格*中的较大代码段的选项，大部分工作可以完成——请注意——无需调试（参见以下定义），因为你可以立即得到响应。

> *调试*是在计算机程序中定位和移除编码错误的过程。在信息技术和工程领域，*bug*（缺陷）一词是*error*（错误）的同义词。调试的目标是识别并纠正错误的根本原因。⁴

![](img/0abb1ac849e7c71d8681e7c99bb51867_21_0.png)

图 2.1：随 Python 发行版 Anaconda 和 Win-Python 附带的 IDE *spyder* 的截图。左侧的大窗格显示了脚本编写区域。它代表一个文本编辑器，具有额外的 Python 特定语法高亮和自动完成功能。右下角的*控制台*窗口允许直接运行 Python 代码。我们将在下文中使用它来访问函数和其他 Python 对象的帮助与信息。右上角提供了多个用于显示与脚本相关的信息的选项。特别是，*变量资源管理器*将在下一节中介绍。与大多数其他 IDE 一样，*spyder* 也允许自定义其外观。窗口可以重新排列，配色方案可以根据用户偏好进行设置。使用左上角的空白页图标可以生成一个新文件（也称为*脚本*）。文件中开发的代码可以使用播放按钮图标（F5）整体运行，在单元格范围内运行（Ctrl+Return），或者只运行单行（F9）。这些操作也可以通过菜单项*文件*和*运行*来执行。

> 在 spyder 中，通过选中行并按 F9 来运行单行代码。通过在代码中使用 % ## 打开一个单元格，并通过同时按 Ctrl+Return 来运行。这种方法经常用于运行以下代码片段。

掌握了这些关于 IDE 的基础知识，我们就可以启动 spyder，应用这些技巧，并编写第一个小程序，通过导入 `this` 包来了解 *Python 之禅*。在下文中，代码片段将*逐字*显示，即与 IDE 中完全一致。

```
# import (one line comment)
import this

# I am a multiline
# comment.
```

```
"""
NOT RECOMMENDED: Use of docstring
as a multiline comment.
"""
```

Python 中的单行注释（在 IDE spyder 中的快捷键是 Ctrl + 1）以 # 开头。由于 Python 没有内置的多行注释支持，因此推荐使用连续的多行注释（在 spyder 中的快捷键是 Ctrl + 4）。⁵

请注意，为了将此脚本作为单元格运行，你甚至不需要保存在启动 spyder 时打开的临时脚本中写入的内容。在控制台窗口中，当你导入 this 包时，你会得到以下响应：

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
Namespaces are one honking great idea--let's do more of those!
```

当对如何处理某个问题有疑问时，请将这些令人难忘的命题记在心里。基于这些原则，解决方案可能就在眼前。

¹ https://www.python.org/
² https://en.wikipedia.org/wiki/Python_(programming_language)
³ https://pypi.org/
⁴ https://www.techopedia.com/definition/16373/debugging
⁵ 使用*文档字符串*（由三引号表示）是其他编程语言中“真正”多行注释的一种可能的变通方法。然而，这并不推荐，因为*文档字符串*的目的是提供关于函数的信息，而不是作为一种注释方式。

## 2.3 基本数据类型

### 2.3.1 整数、浮点数和字符串

除了对集成开发环境（IDE）有基本了解外，还需要扎实掌握Python最相关的数据类型。定义*整数*、*浮点数*和*字符串*就像声明相应变量的名称并指定一个值一样简单。显然，在这本关于*原子级*操作的书中，这些并非使用最频繁的数据类型。然而，它们是后续介绍的许多更复杂派生数据结构的*基本*构建块，如果使用不当，可能会导致问题，即出现意外行为。

> Python是一种*动态类型*的编程语言。因此，在实际使用变量之前，无需为其分配类型。此外，变量的类型在其生命周期内可以多次更改。Python也是一种*面向对象*的编程语言。Python中的每个变量都是一个对象。本质上，这意味着每个变量都可以拥有属性和方法。本书后续部分将展示相关示例。

无需显式声明变量的类型。为了验证是否创建了正确类型的变量，我们可以使用内置函数`type`检查变量的类型。当然，这种验证并非必需，但在你Python学习之旅的开始阶段，或者在使用新的、因此未知的对象时，检查类型会派上用场。

**代码清单 2.1:** data_types_01.py

```python
# define integer named "my_int" with value "1"
my_int = 1

# define float named "my_float" with value "1.9912531"
my_float = 1.9912531

# define string named "my_string" with value "Hello, world"
my_string = "Hello, world"

# get type of the variables and print information
print("my_int is of type", type(my_int))
print("my_float is of type", type(my_float))
print("my_string is of type", type(my_string))
```

在Spyder中，还有一个窗口显示当前脚本中所有变量的*名称*、*类型*、*大小*和*值*。对于刚刚展示的变量来说这很平常，但图2.2所示的*变量资源管理器*对于后面介绍的数据类型会变得更有趣。

![图2.2：Spyder IDE中*变量资源管理器*的截图。它汇总了当前脚本中所有变量的*名称*、*类型*、*大小*和*值*信息。](img/0abb1ac849e7c71d8681e7c99bb51867_24_0.png)

关于字符串的一点说明：它们可以通过单引号和双引号来定义。⁶ 在大多数情况下，唯一需要考虑的是在*字符串*定义的开头和结尾使用相同的定界符。

**代码清单 2.2:** data_types_01.py (续)

```python
# define string named "my_second_string"
my_second_string = 'I am also a valid string!'

# print string
print(my_second_string)
```

另一种对自然科学家特别相关的数据类型是*复数*。它们在Python中也很容易获得。它们可以指定为通过*j*声明的实部和虚部之和，或者作为*complex*语句的两个参数。此外，复数的计算是内置的，如代码清单2.3所示。

**代码清单 2.3:** data_types_01.py (续)

```python
# definition of complex numbers "a" and "b"
a = 2 + 2j
b = complex(-1, 1)

# sum of complex numbers
a_plus_b = a + b
# show results
print(a_plus_b)
```

> 6 对于自然语言消息，最佳实践是使用双引号。在单引号是字符串内容一部分的情况下，其定义需要使用双引号。

在化学和材料科学应用中，复数在许多领域都很重要。

## print命令

快速获取脚本执行过程中实际发生情况的反馈，有助于识别不期望的行为。最“经济的选项”之一可能是引入print命令。自Python 3.6发布以来，f-string提供了一种新的、更快且更可读的字符串格式化方式。
简而言之，这些格式化的字符串字面量以“f”开头，后跟包含表达式的花括号，这些表达式将被替换为其值。代码清单2.4展示了使用f-string以及之前推荐的`.format`语法的示例。

**代码清单 2.4:** print_strings.py

```python
# define variables
sport = "Table Tennis"
ball_diameter_mm = 40

# print information using "f-strings"
print(f"The ball diameter in {sport} is {ball_diameter_mm} mm.")

# print information using "str.format"
print("The ball diameter in {} is {} mm.".format(
       sport,
       ball_diameter_mm
       )
   )
```

控制台产生以下输出：

```
The ball diameter in Table Tennis is 40 mm.
The ball diameter in Table Tennis is 40 mm.
```

### 2.3.2 列表

我想介绍的第一个更复杂的数据类型是Python列表。顾名思义，它是一个对象列表。Python列表可以容纳不同类型的元素。请记住，Python是一种面向对象的编程语言，每个变量都是一个对象。然而，对于本书涵盖的主题，强烈建议使用仅包含一种类型变量的列表，即仅包含字符串、整数或浮点数。声明列表有两种方式：

- 声明一个包含所有项目的列表，或
- 从一个空列表开始并追加项目。

要获取列表中的项目数量，只需使用`len`函数并将列表作为参数指定。

**代码清单 2.5:** data_types_02.py

```python
# define an empty list named "shopping_list"
shopping_list = list()
# append items to the list
shopping_list.append("shoes")
shopping_list.append("hat")
shopping_list.append("3 light bulbs")
shopping_list.append("bananas")

# info on number of items on the list
print(f"There are {len(shopping_list)} items on the shopping list.")
```

代码清单2.5的示例代码已经突出了Python列表的一个重要特性：它是*可变的*。这意味着这种类型的变量能够在初始创建后进行修改，并且设计如此。

既然我们已经讲到了列表，是时候展示第一个*Pythonic*特性了：遍历列表。这既易于阅读，也可能是本指南中最常用的技术之一。让我们从按照代码清单2.6打印一组示例彩票号码开始。请注意，遍历列表元素的真正*Pythonic*方式是其中展示的更简短的单行代码。

**代码清单 2.6:** data_types_02.py (续)

```python
# define a list with all items
my_lotto_numbers_list = [13, 15, 8, 38, 2, 17]

# information setup
print("My lotto numbers are:")

# loop through the list of numbers
for number in my_lotto_numbers_list:
    # print the number
    print(" - ", number)

# remove "looping variable" named "number"
del number

# loop through the list of numbers ("pythonic")
print("My lotto numbers are:")
[print(f" - {number}") for number in my_lotto_numbers_list]
```

无论哪种方式，控制台都会产生以下输出：

```
My lotto numbers are:
 -  13
 -  15
 -  8
 -  38
 -  2
 -  17
```

此外，通过*索引*可以访问列表的各个元素。为此，请将要访问的元素编号放在方括号内。

在循环定义中，变量`number`是隐式定义的，可用于进一步的任务。这在开发用于分析实验数据的脚本过程中可能特别有用。如果你不想在循环终止后看到*循环变量*，有两种选择：

- 使用`del`语句删除变量，或
- 通过以下划线开头命名循环变量，使其从一开始就不可见。

> 默认情况下，以下划线“_”开头的变量名*不会*在Spyder IDE的*变量资源管理器*中显示。这也将使*变量资源管理器*更清晰，尤其是在处理大量变量时。

列表的元素通过方括号索引访问。索引从零开始。要访问列表的第一个元素，使用索引零；第二个元素使用索引一，依此类推。代码清单2.7给出了显式访问`shopping_list`第一个元素的示例。

## 2.3.3 元组

一种与 Python 列表非常相似的数据类型是元组。在相同意义上，它们也是有序的，并且可以像列表一样进行索引。但是，与列表不同的是，它们是不可变的。这意味着元组一旦创建，就不能像列表那样轻松地更改、添加或删除其中的项目。根据文档，元组是一个内置的不可变序列。然而，如果你确实需要修改元组的内容，如清单 2.9 所示，仍然有一些处理操作可用。在该清单中，我们定义了包含字符串 a、b 和 c 的元组 `my_tuple`。接下来，在将字符 d 到 g 以及 x 添加到元组之前，打印了 `my_tuple` 的第二个条目。通过打印最后四个条目演示了元组的索引。最后，通过将元组转换为之前介绍的列表，然后再转换回元组，将元素 x 替换为 h。

> 可以通过在 spyder 控制台（图 2.1 右下角区域）中输入函数名称后跟 `?`（例如 `list?`）来访问文档。

**清单 2.9: data_types_05.py**

```python
1  # 定义一个元组
2  my_tuple = ("a", "b", "c")
3
4  # 通过索引获取第二个项目
5  print("Second item is", my_tuple[1])
6
7  # 向元组添加更多字母
8  my_tuple += ("d", "e")
9
10 # 逐个向元组添加更多字母
11 my_tuple += ("f",)
12 my_tuple += tuple("g")
13
14 # 添加另一个字母（"+="-表示法的长版本）
15 my_tuple = my_tuple + tuple("x")
16
17 # 打印元组中的最后4个项目 / 使用“切片”来展示引入的
18 # 变化（修改后的元组）
19 print(my_tuple[-4:])
20
21 # 将类型更改为列表以便进行修改
22 my_list = list(my_tuple)
23
24 # 进行更改/修正：第8个字母是“h”
25 my_list[7] = "h"
26
27 # 恢复为不可变元组 --> 从列表获取元组并覆盖
28 # 现有元组
29 my_tuple = tuple(my_list)
```

控制台产生以下输出：

```
Second item is b
('e', 'f', 'g', 'x')
```

> 逐行阅读清单 2.9 的代码，以跟踪 `my_tuple` 中的变化。密切关注 spyder 的变量资源管理器。

> 在清单 2.9 中，引入了 `+=` 简写赋值。它不是修改变量并将结果赋值给先前的变量名（`a = a + 5`），而是在一步中完成修改和重新赋值（`a += 5`）。这些操作是完全等效的。除了所示的加法类型外，还有用于减法、乘法和除法的类似赋值。

## 2.3.4 字典

Python *字典*是另一种有用的数据类型。与之前介绍的列表不同，它们由*键值对*组成。这意味着在访问字典内容和遍历字典时存在一些差异。同样，对于字典，你可以从一个空字典开始，然后逐步填充项目，或者从一开始就用键值对初始化它。就像列表一样，字典可以容纳各种不同类型的值。然而，对于字典来说，这不太关键，因为键理想情况下应该提供一些关于预期值类型的线索。与字典相关的基本功能总结在清单 2.10 中。在该清单中，我们定义了具有键 `name`、`training` 和 `favorite number` 的字典 `my_dict`。在此定义步骤之后，依次访问键和值。同时，也演示了同时遍历字典的键和值。与之前展示的列表和元组不同，这不是通过索引完成的，而是使用与值对应的键。

**清单 2.10: data_types_03.py**

```python
1  # 定义一个空字典
2  my_dict = dict()
3
4  # 向字典添加信息
5  my_dict["name"] = "Matthias"
6  my_dict["training"] = "chemistry"
7  my_dict["favorite number"] = 8
8
9  # 仅遍历“键”
10 for _key in my_dict.keys():
11     # 信息
12     print("  -", _key)
13
14 # 仅遍历“值”
15 for _val in my_dict.values():
16     # 信息
17     print(_val)
18
19 # 同时遍历“键”和“值”
20 for _key, _val in my_dict.items():
21     # 信息
22     print(_key, ":", _val)
23
24 # 访问字典“my_dict”中指定的“name”
25 print("The name is", my_dict["name"])
26
27 # 删除一个键值对
28 del my_dict["favorite number"]
```

控制台产生以下输出：

```
  - name
  - training
  - favorite number
Matthias
chemistry
8
name : Matthias
training : chemistry
favorite number : 8
The name is Matthias
```

字典元素的键值类型访问方式使其比仅有索引选项的列表感觉更明确。然而，手头同时拥有这两种选项并根据情况适当使用它们仍然很重要。

## 2.3.5 数据框

在结束最重要类型的介绍之后，我们将转向 *pandas* 包中包含的 *DataFrame*。简而言之，pandas 可能是基于 Python 编程语言构建的*主要*数据分析和操作工具。⁷ 因此，pandas 文档应该成为你最珍爱的朋友之一。特别是，DataFrame 可以用于几乎所有事情——从数据处理到清理和基本可视化。获取 `pandas.DataFrame` 有很多选择。为了可读性，我将在下文中将此变量类型简称为 DataFrame。如接下来的章节所示，我们通过从不同来源（如 txt 文件、xlsx 文件甚至数据库）读取来创建 DataFrame。不过，你也可以使用之前介绍的列表或字典从头开始实例化 DataFrame。要在我们的脚本中使用 DataFrame，我们必须导入 pandas 包。几乎在任何情况下，pandas 都被*别名*为 `pd`。此外，你几乎可以在任何专门讨论 pandas 的论坛或帖子中找到这个包的简写表示法。在清单 2.11 中，变量 `my_dataframe` 在添加列 `x` 和 `y` 之前被初始化为空。创建后，请求并打印了基本属性。

**清单 2.11: data_types_04.py**

```python
1  # 将“pandas”模块导入为别名“pd”
2  import pandas as pd
3
4  # 创建空的 pd.DataFrame “my_dataframe”
5  my_dataframe = pd.DataFrame()
6
7  # 添加列“x”和“y”
8  my_dataframe["x"] = [10, 20, 30, 40, 50]
9  my_dataframe["y"] = [0.02, 0.10, 0.28, 0.31, 0.34]
10
11 # # 或者：从字典创建 DataFrame
12 # my_dataframe = pd.DataFrame({
13 #           "x" : [10, 20, 30, 40, 50],
14 #           "y" : [0.02, 0.10, 0.28, 0.31, 0.34]
15 #           })
16
17 # 获取列名
18 print("my_dataframe consists of columns", my_dataframe.columns)
19
20 # 获取行数信息
21 print(f"my_dataframe consists of {len(my_dataframe)} rows.")
```

控制台产生以下输出：

```
my_dataframe consists of columns Index(['x', 'y'], dtype='object')
my_dataframe consists of 5 rows.
```

> 通过列表初始化 DataFrame 时，所有列必须具有相同的长度，即包含相同数量的元素。从字典创建 DataFrame 时也是如此（在清单 2.11 中显示为“替代方案”）。

DataFrame 一个立即显现的优势是能够轻松引入从现有列派生的列。在自然科学背景下，此功能的典型用例是单位转换或偏移存储在特定列中的值。此外，出于任何原因，使用 DataFrame 的 `query` 方法可以专注于 DataFrame 的特定部分。在对数据进行了如此基础的处理之后，你可能希望可视化结果以获得对数据的初步印象。DataFrame 也可以通过其 `plot` 方法来帮助实现这一点，如清单 2.12 所示。

**清单 2.12: data_types_04.py (续)**

```python
23 # 引入一个修改后的列
24 my_dataframe["x_plus_offset"] = my_dataframe["x"] + 5
25
26 # 仅考虑“x_plus_offset”低于“44”的点
27 my_selection = my_dataframe.query("x_plus_offset < 44")
28
29 # 绘制“x_plus_offset”对“y”的散点图
```

⁷ https://pandas.pydata.org/

### 2.3.5.1 melt 和 pivot

DataFrame 的 `melt` 和 `pivot` 方法是相互对应的操作，分别用于将列聚合为行（`melt`）以及将行展开为列（`pivot`）。当前版本的完整细节和选项，最好通过 pandas.DataFrame 的在线文档来理解。图 2.5 展示了其对 DataFrame 影响的示意图。

![](img/0abb1ac849e7c71d8681e7c99bb51867_34_0.png)

`pivot` 和 `melt` 方法的基本用法，以及随后运行它们以恢复原始 DataFrame 的过程，如代码清单 2.13 所示。

代码清单 2.13: melt_pivot.py

```python
# import
import pandas as pd

# build exemplary "original" DataFrame
data_original = pd.DataFrame({
    "sample"            : ["A", "B", "C"],
    "mass_at_5min_g"    : [110, 108, 111],
    "mass_at_15min_g"   : [104, 105, 92]
})

# print
print(data_original)

# "melt" original DataFrame (== "columns to rows")
data_melted = data_original.melt(
    id_vars="sample",
    value_vars=["mass_at_5min_g", "mass_at_15min_g"]
)
# print
print(data_melted)

# "pivot" melted DataFrame (== "rows to columns")
data_melted_and_pivoted = data_melted.pivot(
    index="sample",
    columns="variable",
    values="value"
)
# add index information as "sample" column
data_melted_and_pivoted["sample"] = data_melted_and_pivoted.index
# info
print(data_melted_and_pivoted)
```

控制台输出如下：

```
  sample mass_at_5min_g mass_at_15min_g
0      A            110            104
1      B            108            105
2      C            111             92
  sample      variable value
0      A  mass_at_5min_g   110
1      B  mass_at_5min_g   108
2      C  mass_at_5min_g   111
3      A mass_at_15min_g   104
4      B mass_at_15min_g   105
5      C mass_at_15min_g    92
variable mass_at_15min_g mass_at_5min_g sample
sample
A                       104           110      A
B                       105           108      B
C                        92           111      C
```

### 2.3.5.2 merge

`merge` 函数既可以通过 pandas 包调用，也可以作为现有 DataFrame 的方法使用。本质上，它是根据特定列中的条目，以定义的方式组合两个 DataFrame。图 2.6 给出了一个示意图。一个与我们用例数据相关的完整示例将在 7.2.2 小节中更详细地讨论。同样，对于 `merge` 函数和方法，适用于您所安装 pandas 版本的完整细节和选项，可以通过相应的在线文档获取。

![](img/0abb1ac849e7c71d8681e7c99bb51867_36_0.png)

图 2.6：基于列 A 和 B 中的值合并两个 DataFrame 的示意图。有多种选项可以指定哪些行出现在结果 DataFrame 中。此处描绘的 "inner" 选项意味着，只有当某个值同时出现在进行合并的原始 DataFrame 的列 A 和列 B 中时，该行才会出现在结果 DataFrame 中。

`merge` 函数的基本用法如代码清单 2.14 所示。

代码清单 2.14: merge.py

```python
# import
import pandas as pd

# build individual DataFrames to be merged
data_A = pd.DataFrame({
    "A": ["A", "B", "C"],
    "c_A": [1, 2, 3]
})

data_B = pd.DataFrame({
    "B": ["A", "E", "B"],
    "c_B": [2, 8, 4]
})

# print original DataFrames
print("data_A")
print(data_A)
print("data_B")
print(data_B)

# merge DataFrames on columns "A" and "B"
data_merged = pd.merge(
    data_A,  # "left" DataFrame
    data_B,  # "right" DataFrame
    left_on="A",  # column on which left DataFrame is merged
    right_on="B",  # column on which right DataFrame is merged,
    how="inner"
)

# print merged DataFrame
print("data_merged")
print(data_merged)
```

控制台输出如下：

```
data_A
   A  c_A
0  A    1
1  B    2
2  C    3
data_B
   B  c_B
0  A    2
1  E    8
2  B    4
data_merged
   A  c_A  B  c_B
0  A    1  A    2
1  B    2  B    4
```

### 2.3.5.3 groupby

`groupby` 方法是一个强大的工具，可用于获取 DataFrame 的汇总统计信息等。例如，代码清单 2.15 展示了如何按性别计算平均身高。或者，`groupby` 方法返回一个迭代器，允许对每个数据子集进行进一步处理。

代码清单 2.15: groupby.py

```python
# imports
import pandas as pd

# generate example DataFrame
names = ["Lisa", "Sara", "Michael", "Josef"]
gender = ["f", "f", "m", "m"]
height = [164, 172, 182, 177]
# lists to DataFrame via implicitly defined python dictionary {}
data = pd.DataFrame({
        "name"      : names,
        "gender"    : gender,
        "height_cm" : height,
        })

# get mean height by gender using "groupby"
result = data.groupby(by="gender").mean()
# show results
print(result)

# work with data subsets via iterator
for _gender, _data in data.groupby(by="gender"):
    # info
    print("\nData subset:", _gender)
    print(_data)
```

控制台输出如下：

```
          height_cm
gender
f          168.0
m          179.5
Data subset: f
   name gender height_cm
0  Lisa      f       164
1  Sara      f       172
Data subset: m
      name gender height_cm
2  Michael      m       182
3    Josef      m       177
```

## 2.4 基本结构

> 在 Python 中，代码行开头的空格数（缩进）至关重要。虽然在大多数其他编程语言中，缩进仅与可读性相关，但 Python 使用它来表示代码块。缩进对于下文介绍的许多概念都很重要。在遇到困难，无法复现以下代码片段并使其运行时，缩进可能是一个潜在的错误来源。
几乎任何用于开发 Python 脚本和程序的 IDE 都会提供一些辅助功能来帮助遵守缩进要求。此外，Python 还会提供具有指导性的错误消息。

### 2.4.1 if 条件

为了根据输入变量或其他“关键值”将脚本引导向特定方向，需要对特定条件做出反应。针对这种情况，Python 通过关键字 `if`、`elif` 和 `else` 提供了分支选择。示例如代码清单 2.16 所示。其中，我们定义了字符串变量 `my_name`，并检查其值是否等于某个特定值。根据此检查的结果，会得到不同的响应。

代码清单 2.16: if_elif_else.py

```python
# define string variable
my_name = "Matthias"

# my_name = Christian? (check for equality via == operator)
if my_name == "Christian":
    # message
    print("Hello, Christian.")
# my_name = Matthias? ("elif" reads as "else if")
elif my_name == "Matthias":
    # message
    print("Hello, Matthias.")
# any other case
else:
    # message
    print("Hello, dear user.")
```

控制台输出如下：

```
Hello, Matthias.
```

> 要检查相等性，使用 `==` 运算符。

### 2.4.2 for 循环

正如在代码清单 2.1 中已经介绍的，*遍历列表*或任何其他类型的可迭代对象是通过 `for` 循环实现的。除了 `for` 语句外，循环内部至少还有两个有用的命令。`continue` 使 `for` 循环立即跳转到下一个元素，而 `break` 则终止对列表的迭代。图 2.7 给出了示意图，代码清单 2.17 给出了一个示例。其中定义了一个工具列表。

![](img/0abb1ac849e7c71d8681e7c99bb51867_39_0.png)

在变量 `my_list` 中。我们遍历该列表并打印其中的元素，同时附加一些约束条件。如果当前元素是 `nail`，则立即跳转到下一个元素；如果当前元素是 `saw`，则终止循环。在后两种情况下，当前工具都不会被打印，因为相应的函数仅在循环末尾才被调用，因此在遇到任何 `continue` 或 `break` 时，该函数*不会*被执行到。

**代码清单 2.17: for_continue_break.py**

```python
# list of examples
my_list = ["hammer", "nail", "saw", "screw driver"]

# go over list
for tool in my_list:

    # go to next tool, if tool is "nail"
    if tool == "nail":
        # go to next tool in the list
        continue

    # end for loop, if tool is "saw"
    if tool == "saw":
        break

    # print name of tool in any other case
    print(tool)
```

控制台输出如下：

```
hammer
```

## 2.4.3 zip

如果你需要同时遍历两个或多个列表，请使用 `zip` 函数。代码清单 2.18 展示了一个示例，其中将用户列表与其对应的默认数据保存目录进行联合迭代。具体来说，用户 Alexander 对应的实验数据将存储在名为 `productive` 的文件夹中，而用户 Matthias 的数据则存储在名为 `test` 的文件夹中。

**代码清单 2.18: zip.py**

```python
# specify lists of users and directories
users = ["Alexander", "Matthias"]
directories = ["productive", "test"]

# loop list simultaneously
for u, d in zip(users, directories):
    # show information
    print(f"Data of user {u} are saved to directory {d}.")
```

控制台输出如下：

```
Data of user Alexander are saved to directory productive.
Data of user Matthias are saved to directory test.
```

## 2.4.4 函数

*函数*是我们工具箱中不可或缺的一部分，用于执行与实验数据相关的各种操作——从读取文件到以各种方式处理数据，或存储处理结果。如果没有现成的解决方案，一个自定义的*函数*可能正是你所需要的。*函数*是一段在*被调用*时运行的代码。为了增加灵活性，函数可以接受多个参数进行处理，并可以返回一个或多个结果。在本书的范围和用例中，典型的*返回*值包括处理后的 DataFrame 或*标志*。

> *标志*是一个充当函数或进程信号的值。标志的值有助于确定函数返回时的状态。

代码清单 2.19 展示了一个不带任何输入参数、仅用于打印文本的基本函数。函数定义以 `def` 语句开始，以单独的 `return` 或一个或多个要返回的 Python 对象的名称结束。如果 `return` 语句后没有任何内容，函数将返回 `None` 值。

> 除非你确实想*使用*从函数“返回”的值，否则函数定义末尾的 `return` 不是必需的。如果没有明确指定，函数将返回 `None`。

在这个基本示例中，函数 `say_hello` 被单独调用了一次，并通过 for 循环调用了五次。

**代码清单 2.19: functions_01.py**

```python
# define function "say_hello"
def say_hello():
    # carry out the function's task
    print("Hello (from the function).")
    # return
    return

# call the function
say_hello()

# say hello 5 times
print("Hello from loop:")
for i in range(5):
    # call function
    say_hello()
```

控制台输出如下：

```
Hello (from the function).
Hello from loop:
Hello (from the function).
Hello (from the function).
Hello (from the function).
Hello (from the function).
Hello (from the function).
```

按照惯例，Python 函数应使用全小写字母和下划线来命名，以提高可读性。⁸ 变量名也遵循相同的惯例。此外，使用文档字符串是高度推荐的，并且如果你在几天、几周甚至几个月后再次使用自定义函数，它会非常实用。例如，让我们定义一个函数，如果输入值是 `float` 或 `int` 类型，则将其加倍，否则不返回任何内容。

**代码清单 2.20: functions_01.py (续)**

```python
# define properly formatted and documented function
def double_value(value, show_info=True):
    """
    returns the double value of parameter "value" if possible,
    else None.

    Parameters
    ----------
    value : int, float
        value to be doubled.
    show_info : bool, optional
        flag for showing additional information during function run.
        The default is True.

    Returns
    -------
    doubled_value :
        doubled value of input "value"
    doubled_value_type :
        type of "doubled_value"

    If not appropriate input type (other than int, float),
    return None
    """

    # check type of "value" input
    if type(value) not in [float, int]:
        # Info-Message
        print("Please, use input arguments of type int or float.")
        # no doubling possible --> "leave" function here / exit from
        # this function with return value "None"
        return

    # "else"-behavior, if doubling is possible
    doubled_value = 2 * value
    doubled_value_type = type(doubled_value)

    # info
    if show_info:
        print("result:", doubled_value)

    # return doubled value and its type
    return doubled_value, doubled_value_type


# run "double_value" function with different arguments
double_value(4)
double_value("4 bananas")
# call "double_value" function and store return in variable "result"
result = double_value(2.71, show_info=False)

# get "value" from variable named "result" of type "tuple"
print("Value:", result[0])
# get "type" from variable named "result" of type "tuple"
print("Type: ", result[1])
```

控制台输出如下：

```
result: 8
Please, use input arguments of type int or float.
Value: 5.42
Type: <class 'float'>
```

Python 函数一个非常有趣的特性是它们能够返回多个值。在我们之前的示例（代码清单 2.20）中，这些值是输入值的加倍结果及其类型（如果适用）。它们作为一个元组一起返回，并可以通过之前描述的方括号索引单独访问。如前所述，返回结果变量的不可变性（可以从 Spyder 的变量资源管理器中验证 `result` 的类型是元组）是函数返回值的一个有用特性：几乎不可能发生意外修改。当然，你可以并且应该限制你的函数只做一件事，并且只返回一个值，以保持代码的整洁。

## 2.4.5 try 和 except

正如其名 `try` 和 `except` 所暗示的那样，它们允许检查一段代码是否存在错误。如果 `try` 块失败，你的脚本或程序将进入 `except` 块。你可以将 `try` 和 `except` 视为 `if` 和 `else` 的“更宽容的兄弟姐妹”。如果 `try` 块失败，你将遇到一个异常，并可以获取相关信息。
例如，当我们尝试使用一个未定义的变量时，会引发 `NameError`。与 `if` 子句不同，我们的脚本不会失败，而是会进入替代路径，即 `except` 块。代码清单 2.21 展示了这种行为的一个基本示例，其中我们尝试将一个名为 `data_to_append` 的 DataFrame 追加到一个——在 `try` 块内——不存在的名为 `data` 的 DataFrame。

**代码清单 2.21: try_except.py**

```python
# import DataFrame
from pandas import DataFrame

# define DataFrame to be appended
data_to_append = DataFrame({
    "name": ["Walter", "Jesse"],
    "location": ["Munich", "Berlin"]
})

# try: append "data_to_append" to so far non-existing "data"
try:
    data = data.append(data_to_append)
```

## 2.4.6 用户自定义的包和模块

当你觉得一个Python函数不再是一个合适大小的*盒子*来容纳你设想的功能时，一个自定义的Python*模块*可能是下一个更大的容器，用来收集你的函数。例如，一个模块可以用来收集多个与原始数据处理和处理来自不同设备测量同一实验量的文件相关的函数。

此外，建议使用Python*包*的层级。包层级是一种组织Python*模块*附带的命名空间的方式。

为了展示创建包含多个模块的*包*的机制，我们将暂时搁置科学问题，并定义一个名为*holiday_greetings.py*的包。因此，我们将在希望Python脚本运行的目录中创建一个名为*holiday_greetings*的文件夹。此外，我们必须在此文件夹中创建一个名为*__init__.py*的空Python文件。文件*__init__.py*是必需的，它使Python能够识别我们打算构建的*包*和*模块*结构。在包内，我们可以定义多个*模块*，即某种包含函数、类或基本上任何你能想到的可以在项目中使用的代码库。在我们的例子中，让我们进一步假设我们想定义来自不同国家的季节性问候函数。这意味着我们为每个国家定义一个模块。建议的文件夹结构的概念性草图如图2.8所示。

![](img/0abb1ac849e7c71d8681e7c99bb51867_46_0.png)

**图2.8：** 用于定义自定义模块*module_A.py*和*module_B.py*的文件夹结构概念性草图，这些模块包含在自定义包中，将在*script.py*中使用。空文件*__init__.py*使Python能够识别包/模块结构。

为了按国家分隔消息，我们将进一步创建名为*from_spain.py*和*from_france.py*的文件。这些是我们基本示例中的模块。在每个文件中，我们将定义一个函数*wish_merry_christmas*，用各自的语言打印一条美好的信息。一个代表性的国家特定示例如清单2.22所示。

**清单2.22：** *from_spain.py*（例如图2.8中的*module_A.py*）

```python
def wish_merry_christmas(name):
    """
    wishes a merry christmas to "name"

    Returns
    -------
    None.
    """

    # print merry christmas message
    print("Feliz Navidad, ", name)
```

现在来看有趣的部分。在我们的Python脚本*script.py*中，我们可以使用包模块中定义的所有函数，这使我们得到一段更清晰、更分离且更易于维护的代码。要从西班牙和法国获得最美好的祝愿，我们只需从新定义的名为*holiday_greetings*的包中导入相关模块，并如清单2.23所示调用函数。

**清单2.23：** modules_01.py

```python
# import seasonal greetings function from each (available) country
from holiday_greetings import from_spain, from_france

# greeting to Tobias from Spain
from_spain.wish_merry_christmas("Tobias")
# ... and to Rob from France
from_france.wish_merry_christmas("Rob")
```

控制台产生以下输出：

```
Feliz Navidad,  Tobias
Joyeux Noël,  Rob
```

尽管在这个例子中，这看起来可能并且可能确实有点过度设计，但为脚本的各个部分提供一些额外的结构层级，随着脚本的增长以及功能和选项的逐步添加，将会有所帮助。为了应对这种*有机增长*问题，从一开始就将事物打包在一起，未来的你在旅程的后期阶段会对此表示赞赏。

通过函数、模块和包进行的任务分离，对于测试处理管道的各个部分以应对文件格式等可能的突然变化特别有帮助。如果将整体任务分成几个合理大小的函数，追踪错误将容易得多。无论合理大小意味着什么，都取决于你的感知、经验和进行广泛调试的能力。此外，维护和调整你的代码也将因此更加方便。

如果你希望深入开发分析脚本或任何其他类型的代码，强烈建议使用*版本控制系统*（参见C章）。

> 将你的代码分解成具有明确目的的小单元是*单元测试*的基础。在单元测试中，软件的各个单元或函数被独立测试。单元是应用程序中最小的可测试部分。它主要有一个或几个输入，并产生一个输出。

在包和模块中组织函数的另一个好处是可以方便地与实验室的同事——甚至整个Python社区——分享你的工作。打包通过另一个包setuptools进行。成功完成后，你将得到一个*.tar.gz*文件。这种类型的文件可用于使用包管理器pip安装我们的自定义包。完成此步骤后，你将能够在任何脚本中使用新创建的模块，而无需复制图2.8所示的文件夹结构。安装自定义包后，使用熟悉的import语法就足够了。

作为示例，将此处开发的代码转换为可共享的包`surface_tension`的过程在附录A中展示。

> 这种方法也有助于充分利用*RStudio*作为“R与Python的单一平台”的强大功能。⁹ *R*是一种用于统计计算和图形的编程语言和环境，在科学家中也非常流行。因此，如今许多数据科学团队是“双语”的，在工作中同时使用*R*和Python，因为这两种语言都有独特的优势。简而言之，一旦在Python中开发完成，`包`和`模块`就可以通过*RStudio*提供给*R*用户使用。

## 2.5 总结

本章介绍了Python作为一种易于学习的编程语言，适用于初学者和经验丰富的程序员。它简要阐述了为什么Python被用于本书涵盖的目的。此外，还推荐了各种发行版的安装途径。另外，概述了本书范围内最重要的数据类型，包括

- 整数（Python内置），
- 浮点数（Python内置），
- 字符串（Python内置），
- 列表（Python内置），
- 元组（Python内置），
- 字典（Python内置）和
- 数据框（来自pandas模块）。

此外，还介绍了标准操作，例如遍历`列表`和`字典`、通过`try`和`except`结构进行异常处理以及`if-elif-else`条件。本章最后定义了自定义`函数`，并借助`模块`和`包`组织代码。

# 3 数据处理的步骤

![](img/0abb1ac849e7c71d8681e7c99bb51867_49_0.png)

用非常抽象的术语来说，任何科学事业以及大多数其他领域的目标和挑战都是沿着*数据金字塔*向上攀登。<sup>1</sup> 这也被称为DIKW缩写，即数据—信息—知识—智慧。

存在许多解释，省略了某个层级或引入了进一步的中间阶段。为了更好地阐述这个概念，我想引用一种解读该模型的方式：

> 信息是根据数据定义的，知识是根据信息定义的，智慧是根据知识定义的。

作为金字塔的强烈共鸣表示指出了一个关键理解：如果丢弃了较低的层级*信息*和*数据*，就没有合理的方法来获得*知识*甚至*智慧*。理解图3.1所示数据金字塔的另一种方法是识别从一个层级移动到下一个层级所需的事物：

- 数据被赋予上下文就成为信息，
- 信息被赋予意义就成为知识，
- 知识被赋予洞察力就成为智慧。

很明显，沿着金字塔向上移动与价值的增加相关——无论是对研究机构还是公司。虽然底层的*数据*和*信息*使得回答*什么*的问题成为可能，但*知识*和*智慧*则分别追求*如何*和*为什么*。本书的范围大体上仅限于数据金字塔的较低阶段。

*智慧*层级在关键方面与金字塔的其他部分不同。它不是针对过去的发现和理解，而是涉及基于现有知识和

1 https://en.wikipedia.org/wiki/DIKW_pyramid

https://doi.org/10.1515/9783110788433-003

## 3.1 数据金字塔入门示例

在尝试阐明关于数据分析的一些常见误解之前，我想通过图3.2所示的一个易于理解的例子来解释DIKW模型。

![](img/0abb1ac849e7c71d8681e7c99bb51867_50_1.png)

图3.2：DIKW模型的一个现实示例。

仅凭数字14（数据），它本身不带有任何情感。给这个纯数字添加一些背景，即14是堆在水槽边的用过的咖啡杯数量，这就提供了信息：在某个特定位置，有大量处于某种状态的餐具。让我们为这个信息赋予一些意义。你意识到你的伴侣即将结束一周的旅行回家，而厨房的情况正如刚才描述的那样。掌握了这些知识（水槽边有14个用过的咖啡杯，以及你的伴侣长途旅行归来，期望看到一个至少还算整洁的家），并结合你从过去类似情况中获得的洞察，你得出了智慧：一个针对——此处是——近期未来的、可操作的建议。你想帮你的伴侣和你自己一个忙：你把碗碟洗了——或者至少把它们放进洗碗机。

## 3.2 关于智慧层级的误解

如果不了解数据金字塔的概念，人们通常会产生两种相当普遍的误解。这些误解在学术界和工业界都可见到。用一种略显夸张的形式，它们可以表述为：

- 数据*就是*智慧，以及
- 数据的可视化*就是*智慧。

这些——根据数据金字塔来看——显然过于简化的观点从何而来？*启发式*是高效的心理过程，帮助人类解决问题和学习新概念。它们可以被视为寻找现有现实世界问题最佳猜测答案的心理捷径或经验法则。实际上，相关过程通过有意识或无意识地忽略一些进入大脑的信息，使问题变得不那么复杂。如今，启发式已成为判断和决策领域一个有影响力的概念。²[2]

关于*数据就是智慧*的误解：
这个问题可能与我们——作为自然科学家——通常如何从实验设备、机器或任何其他，甚至可能是定制的实验装置中获取数据有关。大多数时候，这些工具只是以一种或多或少易于访问的方式提供数据。“获取”这些数据的努力，即为可视化或执行任何其他处理步骤而准备数据，*感觉*像是一个巨大的进步。实际上，我们并没有上升到金字塔的下一个层级。我们只是迈出了走向*数据*与*信息*之间接口的第一步。

关于*数据的可视化就是智慧*的误解：
与数据可视化相关也存在类似的问题。为了能够可视化——无论以何种方式收集的——数据，我们首先必须使其可供可视化步骤使用（并且希望没有陷入第一个误解）。然而，下一个陷阱就在拐角处：可视化本身是一项相当费力的工作，需要一些脑力活动。其挑战在于，对现实世界的抽象产生了数据，而这些数据被编码在形状和颜色中。

2 https://www.thoughtco.com/heuristics-psychology-4171769

这*就是*可视化。一个好的可视化允许可视化读者或观察者轻松解码它。他或她会感知到底层数据，并获得对现实世界的印象[8]。这种在描述现实世界的数据可视化与解码可视化以获得现实世界印象之间的来回转换远非易事。可视化与解释之间的相互作用如图3.3所示。

![](img/0abb1ac849e7c71d8681e7c99bb51867_52_0.png)

从这个意义上说，数据可以被视为连接我们所知、所体验以及——作为自然科学家最明显地——所测量的现实世界与其视觉表现之间的“粘合剂”。尽管在生成可能令人信服、优雅、切题甚至艺术性的数据可视化时涉及了所有这些思考，我们仍然停留在原来的位置——在*数据*层级。

如图3.1所示，本书的范围主要涵盖较低的*数据*和*信息*层级。具体而言，本书涉及：

- 从实验原始数据文件中识别和提取相关的*数据*（见第4章），以及
- 依赖专家知识或领域知识，从获得的干净*数据*中提取有意义的*信息*（见第5章）。

## 3.3 在数据金字塔各层级间导航

除了*数据*被可视化之外，*信息*也属于可视化的范畴。在本书的语境中，对于科学结果，*信息*指的是诸如峰位、数据点序列中的特征性拐点或凸起、化学反应过程中的最高温度、在特定时间框架内通过泵输送的平均体积，或任何你能想到的东西。*数据可视化*与*信息可视化*的示意性比较如图3.4所示。

在这个确实简化的例子中，左侧图形化地表示了由两个不同泵A和B在可变电压下泵送的介质的流量。我们立即从*数据*的可视化中看出，泵B

![](img/0abb1ac849e7c71d8681e7c99bb51867_53_0.png)

图3.4：*数据*与*信息*可视化的比较。从*数据*到*信息*的转变与减少、聚合或任何其他“提炼”过程相关（见第5章）。

在每个操作电压下都比泵A提供更大的流量。现在，假设我们在装置中使用100 V的电压。我们从*数据*可视化中提取的（相关）*信息*显然是两种泵选项A和B在此操作电压下对应的流量。这种*信息*的一种可能可视化方式是，在选定电压下两种泵流量的垂直条形图。这个从*数据*到*信息*的步骤伴随着两个重要的认识：

- 它与需要表示的点数减少相关。我们将左图中由线表示的大量流量-电压对，减少到图3.4右图中由条形图高度表示的单个值。
- 只有添加背景，即我们希望在100 V下操作泵的知识，才使得从*数据*到*信息*的步骤成为可能。

为这个信息添加进一步的意义，我们看到，在这些条件下，泵B提供的流量大约是泵A的两倍。从另一个角度看，泵B在大约一半的时间内输送与泵A相同的体积。这可以被理解为*知识*层级。直到这个阶段，一切都指向过去的观察。

如果我们接受*智慧*阶段与未来情境、假设情景和想象的替代方案相关，我们就必须从知识层级中汲取洞察。例如，我们面临一个挑战：需要将更高体积的某种液体泵入反应器，因为泵送的原材料由于某种原因只有浓度低得多的可用。然而，作为进一步的边界条件，出于工艺原因，泵送步骤可能只能额外花费15分钟。使用泵A，你能处理的反应物的最低浓度是多少？在什么条件下你必须切换到泵B？

但可能还有更具挑战性的问题，使得在数据金字塔的各层级间无缝移动——即从*数据*到*信息*到*知识*再到*智慧*，以及反向——变得有价值。在每一步中，你都会做出一些假设，当然，这是基于你*当前*知识的最佳判断。然而，随着时间的推移，某些方面以及你对关键与非关键因素的评估发生变化，这是相当常见的。而且，大多数情况下，这并非任何人的过错。

在我们的例子中，假设突然出现了一个更强的电源，其工作电压为110V，而非之前使用的100V。掌握了这一变化的背景，我们可以回到*数据*层面，并推断出*信息*：在这种情况下，即泵A和泵B之间的差异不如以前那么明显（参见图3.4中，对应泵A和泵B的曲线与表示新场景下可用110V电源的浅灰色垂直线的交点处的数值）。最终，我们可能得出一个可操作的结论：到目前为止考虑的每种泵可能都不适合在有限的时间范围内将特别低浓度的物料输送到反应容器中。因此，是时候寻找替代泵C，或通过其他方式进一步检查调整工艺的选项了。

## 3.4 总结

本章介绍了*数据金字塔*及其“回顾性”的*数据*、*信息*和*知识*，以及“前瞻性”的*智慧*层面。重点阐述了与我们对*数据*的认知、其可视化及其与*智慧*层面关系相关的两个常见误解。本章最后通过一个例子，展示了在数据金字塔各层面之间无缝导航的必要性及其潜在的实际意义。

# 4 从实验文件到数据

![](img/0abb1ac849e7c71d8681e7c99bb51867_55_0.png)

对于你作为一名自然科学工作者来说，获取数据是家常便饭。在大多数典型场景中，你会去实验室，选择你偏好的仪器，准备样品，并进行实际测量。根据所使用的技术，实际的测量过程可能在几秒、几分钟、几小时甚至几天内完成。无论如何，最终你几乎总会面对一个结构或多或少良好的实验结果文件。许多仪器连接到一个“网络”，使你能够从工作机直接访问实验结果文件。如果你的实验室集成度较低，你就需要依赖通用串行总线（USB）盘将结果文件从测量机器传输到其*最终目的地*，即进行处理、分析和/或可视化的位置。在理想情况下，你从一开始就能将结果文件存储在偏好的位置。

### 4.1 挑战

关于通常从大型仪器供应商的机器上获得的实验结果文件，有几点需要简要说明：

- 它们大多具有特定的结构，以便与供应商随机器提供的专有软件包进行接口。这就引出了一个常见问题：假设你有一台来自供应商A的旧机器来测量某个感兴趣的量，但由于不断上升的维护成本和所得结果的不准确性，你需要更换此设备。你也知道，与此同时，供应商B已经出现在市场上，提供了一种远为优越的设备，可以以更高的精度和更低的成本测量完全相同的量。如果你知道将不同供应商的结果并列放置会相当麻烦，你会选择制造商A还是B的设备？
- 与机器导出结果相关的另一个问题是，即使你坚持使用供应商A来测量感兴趣的量，也不能完全保证结果文件的格式在可预见的未来会*始终*一致。设备的一些微小固件更新可能就足以导致在比较较长时间尺度（比如几年）内获得的结果时出现困难。
- 另一个——有趣的是相当常见的——机器导出的不良行为是*单个*和*多个*导出的格式偏差。这意味着，当你导出与单个样品对应的结果时获得的文件结构，可能与包含两个或更多样品数据的导出文件看起来不同。

在深入研究工作的科学方面并建立要进行的更大系列实验之前，你绝对应该投入一些时间来验证这些问题是否适用于你正在使用的机器。

> 在测量大量样品之前，检查并熟悉导出文件的格式。使用可能与你或你的团队相关的多种实验设置运行模拟实验。这对导出文件格式的形式有影响吗？如果有，会发生什么变化？

## 4.2 介绍示例结果文件结构

我深知这些想法相当抽象。因此，我想介绍一个——希望是——易于理解的例子。由于这将用于本书的剩余部分，我想让你对这个量有一个基本的理解。接下来，我们将探讨所谓的*表面张力等温线*。任何化学、材料科学、物理学、医学等领域的人，可能在职业生涯的某个阶段都听说过它。

表面张力是使液体能够抵抗外力的特性。一个相当流行的演示是“过满”一杯水。你可以在不洒出水的情况下，将杯子装得略高于其上边缘。同样，你应该能够轻轻地将一个回形针放在水面上而不使其下沉——至少经过几次尝试后，掌握一些技巧是可以的。在这种情况下，表面张力足够大，既能支撑高于杯沿的水位，也能支撑回形针。

现在，考虑以下装置的修改：你只需在水面上滴一小滴洗洁精。结果：水溢出，回形针下沉，如图4.1所示。

那么，这个小实验与前面提到的、将作为例子的表面张力等温线有什么关系呢？玻璃-水-洗洁精装置可以理解为表面张力等温线实验的最小化实现。在实验室世界里，你通常会在特定的浓度和温度下测量水溶液的表面张力¹。在我们这个简化的实验版本中，我们只是在室温下，根据有无表面活性剂（也称为（a. k. a.）洗洁精溶液）的情况下，通过回形针漂浮（表面张力大）或下沉（表面张力小）来评估表面张力。

如果我们扩展这个基本实验，在多个浓度和恒定温度下进行更精确的表面张力测量，而不是仅仅得到“回形针漂浮”或“回形针下沉”的结果，我们最终会得到图4.2中勾勒出的表面张力等温线。这个参数（信息层面的一个量）

¹ 有专门设计的机器可以精确测量表面张力。它们被称为张力计。

![](img/0abb1ac849e7c71d8681e7c99bb51867_57_0.png)

图4.1：表面活性剂（表面活性剂）影响的示例。纯水的大表面张力支撑着回形针的重量使其漂浮，而添加少量表面活性剂则改变了这一情况。由此引起的表面张力降低导致回形针下沉。

![](img/0abb1ac849e7c71d8681e7c99bb51867_57_1.png)

图4.2：临界胶束浓度概念的引入。在低浓度下，表面活性剂分子或多或少彼此独立，并在浓度增加时导致表面张力进一步降低。在高浓度下，分子倾向于聚集，从而形成所谓的胶束。CMC标志着形成胶束的浓度，被认为是表面活性剂溶液信息层面的一个特征参数。通常，表面张力图以对数浓度标度显示。

我们将在下一章中提取的是所谓的临界胶束浓度（CMC）。它标志着一个浓度阈值，超过该阈值后，增加表面活性剂浓度不再导致表面张力进一步下降。在分子层面，表面活性剂分子倾向于聚集，而不是移动到界面。

依赖于比普通家庭厨房中通常可用的更先进的设备，你可能会从专用机器上收到一个如下所示的示例格式文件，如代码清单4.1所示。

**代码清单4.1：** raw_from_machine/Polysorbate40.csv

```
1 === GENERAL INFORMATION ===
2 Sample: Polysorbate40
3 Measurement performed on: 2022-01-28 13:37:44
4 Operator: Matthias Hofmann
5 Device: Fancy Machine X
6 Device ID: Y0139836
7 
8 === COLLECTED DATA ===
9 Concentration / [g/L],Surface tension / [mN/m]
10 4.0790e-01,43.78
11 1.4911e-01,43.84
12 8.8993e-02,43.78
13 3.9720e-02,46.68
14 1.9793e-02,49.43
15 9.2199e-03,53.69
16 2.7936e-03,57.40
17 
18 === SUMMARY INFORMATION ===
19 7 concentration - surface tension value pairs collected.
20 Thank you for using Fancy Machine X.
```

下一步是理解导出文件的结构并回答以下问题：

-   什么是有用的？
-   什么可以丢弃？
-   什么缺失了？

显然，回答这些问题并不总是像本例中这样简单，通常需要深厚的领域知识。因此，在这一点上，让我们回顾一下我们实际的科学问题：所研究的水性表面活性剂的表面张力等温线和CMC是什么。

实验最关键的部分位于代码清单4.1所示文件的中心：构成等温线的浓度-表面张力数据对。必须澄清的一点是，你是否接受其中实验量的单位。你可以使用通常使数字更易理解的常规单位，也可以使用国际单位制（SI）。两种方法各有其妙处，但此处不作详细讨论。只有一点：请始终如一地使用其中一种单位——为后续可视化目的而进行的转换不应成为决策的主要标准。

在代码清单4.1所示的示例文件中，显然需要丢弃的部分是底部几行的“摘要信息”部分。它既没有为收集到的核心数值增添任何信息，也没有增进对实验过程本身的理解。

文件顶部的“常规信息”块确实包含一些有价值的信息。样品名称、测量日期、操作员、设备及其ID无疑是需要记录以备将来参考的事项。与此类信息相关的一个典型问题是：*我们实际上能比较这两个样品吗？它们是在可比的条件下测量的吗？* 这类信息也被称为*元数据*。

> 元数据是“提供关于其他数据的信息的数据”。² 在科学背景下，最相关的元数据类型可能是*描述性元数据*。它可能包括关于被测样品、仪器设置、环境条件、与特定项目或本次测量旨在实现的科学目标相关的参考文献等信息。

但是，文件中包含的信息真的足够吗？可能缺失什么？在测量术语领域，有“等温线”一词，意味着实验应在所有研究的浓度-表面张力数据对下在恒定温度下进行。到目前为止，没有关于例如实验期间平均温度的信息。这是我们需要在文档中记录的内容。表面活性剂溶解的介质也是如此。通常是水，但替代品当然也是可能的。例如，你可能对某种盐溶液或特定学科特有的特征参考流体中纯表面活性剂的表面张力等温线感兴趣。因此，我们应该记录本例中的实验是在水中进行的。

接下来看样品本身。文件中指定的名称真的是我们明确识别样品所需的全部信息吗？可能不是。同样，有多种方法可以更详细地处理这个识别任务。

从化学角度来看，有一个所谓的CAS编号。它由化学文摘社（CAS）维护和分配，用于唯一标识一种化学物质。³ 有了这个编号，你就有了一个线索，可以进一步获取与该编号相关的材料特定信息，如分子质量、化学结构、安全相关信息等等。如果你对这些性质感兴趣，只需获取样品的CAS编号即可。

从会计或簿记的角度来看，可能还有一些其他有趣的要点需要添加，以帮助识别样品。例如，你的公司或机构可能从不同的供应商处收到具有相同化学身份（即相同CAS编号）的样品，或者从同一供应商的多次生产中获得材料。为了唯一标识来自某次发货的材料，某种订单识别号可能是你正在寻找的东西。有了这个信息，你将能够在订购系统中搜索与此特定材料相关的信息。订单号将作为线索，指向制造商、生产日期、成本、订购数量、发货日期等众多信息。

在这个阶段，物理打印一份示例结果文件（如果不太大的话），并用刚才列出的一些信息进行充实，可能是你数据处理流程中的一个有用步骤。图4.3展示了一个介绍基本思路的示例。

![一份示例结果文件的物理打印件有助于你梳理关于相关、无关和缺失信息的思路。](img/0abb1ac849e7c71d8681e7c99bb51867_60_0.png)

那么，我们如何从代码清单4.1所示的结果文件，过渡到我们实际感兴趣的*数据*（以及先前引入的*元数据*意义上的*信息*）呢？总结一下，在我们的例子中，这些是：

-   浓度-表面张力数据对，
-   关于测量的信息（如实验温度），以及
-   关于样品的信息。

如前所述，*信息*部分必须通过添加最初从机器获得的文件中*不*可用的额外条目来充实。

## 4.3 伪代码

在实际投入脚本工作之前，编写一些伪代码是推荐且良好的实践——尤其对于初学者。主要好处是：

-   获得对所需处理步骤相当抽象的视角（我想要实现什么？），
-   拥有对所涉及步骤的高层概览，既便于后续参考，又不会偏离代码片段的关键目标，
-   为脚本内更详细的注释提供一个起点。

在没有任何语法知识的情况下，*从实验文件到数据*这一步的伪代码可能如代码清单4.2所示：

**代码清单4.2：** pseudocode_files_to_data.py

```
1  #
2  # 1) 读取实验文件内容
3  
4  #
5  # 2) 从文件内容中提取“数据”和“参数”（元数据）
6  
7  #
8  # 3) 可能？处理“数据”和“参数”
9  
10 #
11 # 4) 可能？向“数据”和“参数”添加额外信息
12 
13 #
14 # 5) 将“数据”和“参数”保存到文件或数据库
```

## 4.4 访问数据和信息的捷径：pandas函数

对于如代码清单4.1所示的相当“易于处理”的结果文件结构，使用pandas库可以极大地简化执行代码清单4.2中描述的步骤。这种方法在文件结构有微小变化时可能稳定性较差，但在许多情况下已经足够好，不过我们不会在本次讨论中重点关注这一点。使用*pandas*从示例文件中提取*数据*和元数据（即*信息*）的代码如代码清单4.3所示。

**代码清单4.3：** extract_from_raw_file_pandas.py

```
# pandas
import pandas as pd

# 定义文件名
file = "Polysorbate40.csv"

# 获取数据
data = pd.read_csv(
    file,
    header=7,  # 从第8行获取列名
    skipfooter=3,  # 丢弃底部3行
    names=[
        "concentration_g_l",
        "surface_tension_mN_m"
    ],
    engine="python"
)

# 打印数据
print("收集的数据：")
print(data)

# 获取“元数据”（信息层面）
metadata = pd.read_csv(
    file,
    skiprows=1,  # 跳到该行
    nrows=5,  # 包含元数据的行数
    sep=": ",  # 参数名和值之间的列分隔符
    header=None,  # 不从文件读取列名
    names=["parameter", "value"],  # 显式指定列名
    engine="python"
)

# 打印信息（元数据）
print("收集的信息：")
print(metadata)
```

控制台输出如下：

```
Collected_DATA:
          Concentration / [g/L]  Surface_tension / [mN/m]
0                  0.407900                     43.78
1                  0.149110                     43.84
2                  0.088993                     43.78
3                  0.039720                     46.68
4                  0.019793                     49.43
5                  0.009220                     53.69
6                  0.002794                     57.40
Collected_INFORMATION:
                          parameter                          value
0                          Sample                  Polysorbate40
1  Measurement_performed_on_2022-01-28_13:37:44
2                       Operator                  Matthias_Hofmann
3                        Device                  Fancy_Machine_X
4                       Device_ID                       Y0139836
```

如果你确定处理的是完全相同的数据类型，即你确切知道在文件的哪个位置查找哪些信息，那么这种方法完全可行。在接下来的章节中，我们将使用一种更通用的方法，从相同的实验原始数据文件中获取相同的DataFrame。如果这种基于pandas的方法对于特定的使用场景已经足够，请随时跳转到第5章。

> 使用已经介绍的基于pandas的方法和下文描述的方法，并比较两种流程获得的DataFrame数据和元数据。

## 4.5 读取文件内容

现在，让我们进入根据上述区分来拆分文件的有趣部分。请注意，本文使用的示例文件格式是逗号分隔值（csv）。这是一种基本格式，可以通过Python轻松读取和处理。csv文件的另一个优点是，几乎任何设备都提供纯文本或csv导出作为备用选项。请明智地使用这一点。将示例结果文件Polysorbate40.csv的内容读取到字符串变量results中，如清单4.4所示。

清单4.4：extract_from_raw_file.py

```python
# define filename
file = "Polysorbate40.csv"

# initialize results variable of type string (empty)
results = ""

# open the file for reading "r" with encoding utf-8
with open(file, "r", encoding="utf-8") as f:
    # read file line by line
    while True:
        # read line
        line = f.readline()
        # append to string
        results = results + line
        # end of file reached?
        if not line:
            print(type(line))
            # break infinite while loop
            break
```

在此代码片段中发现的新元素是open函数和while循环。

open函数的参数是要读取的文件路径、表示“读取”的文本模式参数r，以及一个可选参数用于指定文件的编码。后者是一个典型的陷阱，尤其是在处理来自旧设备的导出文件时。

打开文件后，如缩进所示，我们通过while循环进行一些读取，直到文件结束。while循环会无限运行，直到满足某个条件。由于实验原始数据文件的结尾是确定的，因此不存在永远“困在”循环中的危险。当文件的readline方法的返回值不再包含任何内容时，即到达文件末尾。对于之前的每一行，字符串内容都会被追加到str类型的变量results中。

## 4.6 用于访问数据和信息的正则表达式

我们将用来将机器获取的实验文件内容分离为数据和信息部分的工具是正则表达式。在编程社区中，它们被称为regex。正则表达式是一系列字符，用于指定文本中的搜索模式。⁴ 例如，它们可以在文本中查找电子邮件地址、邮政编码、电话号码等。到目前为止，一切顺利。但是，这个概念如何帮助我们完成从实验原始数据文件中提取与我们目的相关的部分的任务呢？

就像前面提到的电子邮件地址、邮政编码或电话号码一样，我们的实验结果文件中存在某些*模式*。查看清单4.1中的*收集的数据*块，这些“数据行”的格式为：

- 表示表面活性剂浓度的指数格式数字，
- 逗号，
- 表示表面张力值的浮点数。

因此，我们*只需*告诉Python的正则表达式模块查找此模式，我们就几乎完成了。有许多书籍详细介绍了使用正则表达式的全部功能。就当前任务的范围而言，我将只展示最重要的关键特性，牺牲一些细节和可能的优雅性。另一方面，这提高了正则表达式*模式*的可读性。

为了设置文本中需要查找的最基本模式，你需要理解以下标记，即编程语言的元素。

> 编程标记是源代码的基本组成部分。

对于正则表达式，这些标记被归因于某些功能组，包括：

- 通用标记，如换行符或制表符，
- 锚点，如行的开头和结尾，
- 元序列，如单词或数字字符，
- 量词或某个字符出现的频率，以及
- 分组构造。

表4.1中总结的标记将在后续内容中使用。

正如你可能预料的那样，从头开始构建适当的正则表达式模式需要一些——我指的是相当多的——训练，即反复试验。因此，一个方便的工具可以让你快速迭代地构建正则表达式技能，那就是https://regex101.com/。该网站可以让你尝试一些版本，并根据指定的模式即时高亮显示捕获的组。为你的Python脚本构建正则表达式模式涉及以下步骤：

- 将实验文件的完整文件内容复制到https://regex101.com/的*测试字符串*区域（见图4.4），
- 将*正则表达式风格*设置为Python，
- 将每个相关部分的模式写入*正则表达式*区域，
- 记下你想要的模式或复制开发的模式，以便在你的Python脚本中稍后使用。

表4.1：Python风格中实用的正则表达式标记。

| 标记 | 含义 |
| :--- | :--- |
| \s | 任何空白字符 |
| \S | 任何非空白字符 |
| \d | 任何数字，即0到9 |
| \w | 任何单词字符 |
| \W | 任何非单词字符 |
| \. | 字面点，点，. |
| . | 任何单个字符 |
| + | 前一个的一个或多个 |
| * | 前一个的零到无限个 |
| ^ | 字符串的开头 |
| $ | 字符串的结尾 |
| (?P<name>) | 名为*name*的捕获组 |

![](img/0abb1ac849e7c71d8681e7c99bb51867_66_0.png)

图4.4：https://regex101.com/的截图。在左侧，我们选择Python作为风格。测试字符串，即实验原始数据文件的内容，被复制到右下角的*测试字符串*区域。要开发的正则表达式在右上角的同名区域中指定。最初，显示占位符“在此处插入你的正则表达式”。

为了更好地了解查找合适正则表达式的过程，我想在图4.4中展示https://regex101.com/的第一个截图。

> 请记住，定义一个模式通常有多个或多或少*正确*的解决方案。也许，你应该依赖一个版本，该版本能让你在几周或几个月后理解你当时做了什么。所以保持简单。

### 4.6.1 从*收集的数据*部分访问数据

现在你已经熟悉了正则表达式的基础知识，让我们开始工作，从可用的*csv*文件中获取*数据*。如前所述，我们正在寻找一个“数字以指数格式后跟逗号，再跟一个浮点小数”。这是一行包含*数据*的行，即由浓度和表面张力组成的一对数据。由于指数格式的数字由数字、小数点、字符“e”和减号组成（参见代码清单4.1），一种可能的初步方法是使用由字面点表示的*任意字符标记*。为了识别许多这样的字符，我们通过*标记将其转换为正则表达式。如果我们在正则表达式区域行条目中只输入“.*”，则*所有内容*都会被高亮显示，如图4.5所示。

![](img/0abb1ac849e7c71d8681e7c99bb51867_67_0.png)

无需惊慌。我们继续。包含*浓度*和*表面张力*的列之间的分隔符是字面逗号。因此，让我们将此符号附加到我们的正则表达式中。高亮匹配的数量显著减少，如图4.6所示。

![](img/0abb1ac849e7c71d8681e7c99bb51867_67_1.png)

我们只需要去掉指定列名的行。关注包含实际数据的第一行，我们看到逗号后有两个数字，因此让我们将其转换为正则表达式为“一个或多个数字”。这将导致仅高亮显示文件中我们自然会与实验*数据*相关联的行。为了避免在小数分隔符之前被截断，我们需要通过搜索更多任意字符来收集行的其余部分。在这里，我们应用模式“.+”（读作“一个或多个任意单个字符”），如图4.7所示。

![](img/0abb1ac849e7c71d8681e7c99bb51867_68_0.png)

**图4.7：** 为了专门获取*数据*行，我们希望一个或多个（+）数字（\d）跟在已指定的表达式之后。我们感兴趣的浮点数的其余部分被捕获，允许任意单个字符（.）出现一次或多次（+）。

到目前为止，我们得到了七个*匹配*，如窗口右侧所示。为了进一步简化Python中的后续处理步骤，将浓度和表面张力在已开发的正则表达式模式中进行区分，即分离，将是有帮助的为此，我们只需将字面逗号前后的标记用括号括起来。这不仅会为交互式正则表达式构建器添加更多颜色（参见图4.8），而且还会在后续的*数据*提取中帮助我们。

![](img/0abb1ac849e7c71d8681e7c99bb51867_68_1.png)

**图4.8：** 为了分离浓度和表面张力值，我们进一步引入了由括号表示的*捕获组*。在右侧的*匹配信息*部分，捕获的组在各自的*匹配*中被高亮显示为*组1*和*组2*。

使用文件*Polysorbate20.csv*和*Polysorbate40.csv*中的每一个来开发如图4.8所示的正则表达式模式。此外，检查该模式匹配这些示例文件的*数据*部分的有效性。

如图4.8所示，每个单独的*匹配*被细分为两个组：第一组代表浓度，第二组代表表面张力。

因此，让我们再次回顾一下我们的模式。为了帮助可视化和理解我们实际做了什么，以及在以后的某个时间点这样做，有一些正则表达式可视化工具可用。特别是，我想向您推荐

- https://www.debuggex.com/ 和
- https://extendsclass.com/regex-tester.html#python。

借助这些可视化工具，从概念上理解您的正则表达式显然更容易。特别是如果编写正则表达式不是您的日常工作，这些工具可能会派上用场。在我们的例子中，我们定义了正则表达式`(.*)`, `(\d+.+)`来匹配实验原始数据文件中的*数据*行。使用*extendsclass.com*的图形表示，我们对标记及其分组有了更清晰的理解，如图4.9所示。

![](img/0abb1ac849e7c71d8681e7c99bb51867_69_0.png)

图4.9：从*https://extendsclass.com*派生的正则表达式`(.*)`, `(\d+.+)`的可视化表示。该正则表达式包含两个由逗号分隔的组，其中组#1由多次出现的任意字符组成，组#2由多个数字后跟多个其他字符组成。

先前描述的正则表达式不是很严格。这既有优点也有风险。例如，根据导出实验原始数据文件的机器不同，可能会出现不同的小数分隔符。另一个常见情况是实验原始数据文件中浮点数的精度。在此阶段，尽早使用多个示例文件测试您的正则表达式以考虑潜在的错误匹配至关重要。

在此处说明一点：如果您可以*专门*匹配感兴趣的块，则正则表达式适用于提取相应的*数据*。在我们的例子中，用于从实验原始文件中提取*数据*行的其他有效正则表达式是：

- (\d\.\d+e-\d+),(\d{2}\.\d{2})
- (\d\..*),(\[\w\.]+)

它们的图形表示如图4.10所示。

![](img/0abb1ac849e7c71d8681e7c99bb51867_70_0.png)

> 为了理解正则表达式的机制，尝试重建上面显示的模式版本，并思考每个版本的可能弱点。

现在我们知道如何从初始实验原始数据文件中提取*数据*部分，让我们回到Python脚本，并将获得的正则表达式知识应用其中。为了在Python中利用正则表达式，我们使用`re`包。特别是，我们需要`re`的`findall`函数。

正如您从spyder的变量资源管理器中轻松看到的那样，`findall`函数返回一个元组列表。我们的下一步是将这个元组列表转换为易于管理的`DataFrame`。

所以，我们又回到了这里——循环一个列表：在这个例子中，我们希望使用每个结果元组的第一个元素作为浓度，相应的第二个元素作为对应的表面张力。

Python还提供了一种基于现有列表值创建新列表的简写语法，即*列表推导式*。⁵ 代码清单4.5中显示的两种提取感兴趣量的选项同样有效。也许第一个版本对您来说更自然，所以就坚持使用它。如果您更喜欢更简洁的代码，列表推导式可能是您的选择。

⁵ https://www.w3schools.com/python/python_lists_comprehension.asp

56 — 4 从实验文件到数据

代码清单4.5：extract_from_raw_file.py（续）

```
# %% extract data via regex
#

# pattern as derived via "regex101.com"
pattern = "(.*),(\d+.*)"

# import python regex module
import re

# find pattern in string "results"
findings = re.findall(
    pattern,
    results
)
# show "findings" variable (list of tuples)
print(findings)

# import pandas module to use the DataFrame with alias pd
import pandas as pd

# initialize empty pandas.DataFrame data
data = pd.DataFrame()

# initialize empty list of concentrations
concentration_g_l = []
# loop through findings to get concentrations
for _finding in findings:
    # info
    print(_finding)
    # get the first element of the "_finding" (string) and convert
    # to float
    _c_g_l = float(_finding[0])
    # append extracted concentration to list of concentrations
    concentration_g_l.append(_c_g_l)

# use concentration list as column in the defined DataFrame
data["concentration_g_l"] = concentration_g_l

# use surface tension as colums (via list comprehension)
# type conversion to float via "float()"-function
data["surface_tension_mN_m"] = [float(i[1]) for i in findings]

## alterantively: build DataFrame from list of tuples available from
## "findings"
#data = pd.DataFrame(
#    findings,  # structured source of data
#    columns=[  # specify column names
```

### 4.6.2 从“一般信息”部分提取数据

我们可以用类似的方法来提取原始数据文件中的“一般信息”部分，如代码清单4.1所示。同样，我们需要指定正则表达式模式。与之前展示的示例不同，我们将使用命名捕获组来识别相应的参数和值。在我们的示例中，字符序列“冒号后跟空格”代表参数名和值之间的分隔符，或者你也可以称之为*键*和*值*。因此，用于提取这些值的可能正则表达式模式如图4.11所示。此外，该模式的图形化表示如图4.12所示。

![](img/0abb1ac849e7c71d8681e7c99bb51867_73_0.png)

图4.11：用于匹配实验原始数据文件中*信息*行的正则表达式。信息名称与其值之间的分隔由冒号后跟一个空格表示。

![](img/0abb1ac849e7c71d8681e7c99bb51867_73_1.png)

图4.12：用于在实验原始数据文件中查找*一般信息*行的正则表达式模式的图形化表示。后者位于数据金字塔的*信息*层级。

除了之前关于“数据”提取的示例外，我们希望在这里应用捕获组的命名。因此，我们只需在捕获组括号的开头包含`?P<name>`来命名该组。最终，我们得到了包含命名捕获组的以下正则表达式模式：`(?P<parameter>[\w ]+): (?P<value>.*)`。

作为之前展示的`findall`函数的替代，我们将使用代码清单4.6中介绍的`finditer`函数。该函数返回一个`callable_iterator`对象。使用这种类型的对象有什么重要之处？我们可以通过之前多次展示的`for`循环来遍历这个可迭代对象。遍历可迭代对象会向我们展示，例如通过变量资源管理器，可迭代对象的单个元素的类型是`re.Match`。

*可迭代对象*是任何能够逐个返回其成员的Python对象，允许它在for循环中被迭代。⁶

那么，re模块的这个Match类型又是什么呢？尤其是在你编码的初期，遇到未知的数据类型和相应的功能是很常见的。为了找出更多关于这个数据类型的信息，我们只需在Spyder的控制台中输入`re.Match?`，就会得到如图4.13所示的数据类型简要描述。

![](img/0abb1ac849e7c71d8681e7c99bb51867_74_0.png)

图4.13：Spyder集成开发环境（IDE）中IPython控制台的截图，显示了re模块Match类型的命令行帮助信息。

在控制台中输入你想了解的内容，后跟`?`，会给你一些信息。这对于你定义的变量也同样适用。

为了弄清楚你实际上可以用`re.Match`对象做什么，特别是代码清单4.6中在for循环内隐式定义的`_f`，我们将使用Spyder中另一个有用的工具。在控制台窗口中输入`dir(_f)`或`dir(re.Match)`将返回一个“附加到对象的函数”列表，即所谓的*方法*。浏览这个列表，我们发现一个名为`groupdict`的方法。从名字判断，这可能是我们当前提取任务可以利用的东西。那么，让我们试试看，并通过`_f.groupdict?`获取更多信息。根据图4.14中此请求的返回结果（*返回一个包含匹配项所有命名子组的字典，以子组名称为键*），这听起来正是我们正在寻找的东西。

![](img/0abb1ac849e7c71d8681e7c99bb51867_75_0.png)

图4.14：在控制台中工作，获取`_f`对象（其类型为`re.Match`）的`groupdict`方法的帮助信息，以及最近字典`_dict`的键值对。

> 在`dir()`函数中指定你想了解的Python对象的名称，会给你一些关于与该对象关联的方法和属性的信息。

*方法*是“属于”一个对象的函数。在Python中，*方法*一词并非类实例所独有：其他对象类型也可以有方法。例如，列表对象有名为`append`、`insert`、`remove`、`sort`等的方法。

为了使用通过正则表达式搜索获得的字典中指定的参数名和相应的值，我们必须通过图4.14中通过控制台展示的命名捕获组中指定的键来访问后者。

**代码清单4.6：** extract_from_raw_file.py（续）

```python
# %% extract parameters via regex
#
# define regex pattern
pattern = "(?P<parameter>[\w ]+): (?P<value>.*)"

# find pattern in string "results" as iterator "findings_parameters"
findings_parameters = re.finditer(
    pattern,
    results
    )

# initialize list of "parameters" and "values"
parameters = []
values = []

# loop over iterable to get each "parameter" and "value"
for _f in findings_parameters:
    # get dict for this finding
    _dict = _f.groupdict()
    # extract "parameter" and "value" and append to list
    parameters.append(_dict["parameter"])
    values.append(_dict["value"])

# build pd.DataFrame "information" from the extracted list
information = pd.DataFrame({
    "parameter" : parameters,
    "value" : values
    })

## alternatively: get "information" DataFrame directly from list
## of tuples
#information = pd.DataFrame(
#    re.findall(pattern, results), # structured source of data
#    columns=[ # specify column names
#        "parameter",
#        "value"
#    ],
#    dtype=float # force conversion to float
#)

# remove variables which are no longer required
del parameters, values, findings_parameters, pattern
```

经过所有这些努力，我们现在处于什么位置？简而言之，我们将一个包含一些*数据*、一些*信息*以及其他内容的、具有一定格式的实验原始数据文件，简化为了两个DataFrame：一个保存*数据*，另一个保存从原始实验原始数据文件中提取的*信息*。有了这些，继续进行数据处理和存储的剩余任务就容易多了。

如前所述，我们现在可以向我们的*信息*DataFrame添加更多信息。在我们的实际示例中，这将是介质或溶剂的类型、实验温度、处理的时间戳（即运行此脚本的时间）以及运行脚本的操作员的名称。其中一些将手动设置，另一些将通过适当的函数检索，如代码清单4.7所示。

⁶ https://www.pythonlikeyoumeanit.com/Module2_EssentialsOfPython/Iterables.html

在此，定义一个用于向现有信息添加额外行的自定义函数是一个有效的选项。

通过 `append` 函数向 DataFrame 添加额外行比向普通 Python 列表添加要稍微复杂一些。重要的是要记住，DataFrame 比列表具有更多的结构。因此，我们不能简单地将一些值“扔”给 DataFrame，并期望 Python 根据我们的需求来解决与现有列的映射问题。清单 4.7 展示了向现有 DataFrame 添加命名行的两种选项：

-   将新行作为字典添加，以及
-   将新行作为 `pd.DataFrame` 添加。

在这两种情况下，都可以实现要追加的值与现有列名之间的映射。仔细观察清单 4.7 可以发现，这种赋值必然独立于要追加的字典和 DataFrame 中指定的 `_par` 和 `_val` 变量的顺序。映射是通过列名而不是索引位置发生的。

**清单 4.7：extract_from_raw_file.py（续）**

```python
# %% add further -- considered -- relevant information
#
# import modules for adding further pieces of information
import datetime
import os

# define column names as strings
_par = "parameter"
_val = "value"

# solvent medium (add new row via dict)
information = information.append({
    _par : "Solvent medium",
    _val : "water"
    }, ignore_index=True  # increase index "automatically"
    )
# experimental temperature (add new row via pd.DataFrame)
information = information.append(pd.DataFrame({
    _par : "Experimental temperature degree C",
    _val : 23  # temperature of thermostatted room
    }, index=[len(information)+1]))  # increase index explicitly
    )
# processing timestamp (add new row via dict)
information = information.append({
    _val : datetime.datetime.now().replace(microsecond=0), # timestamp
    _par : "File processed on"
    }, ignore_index=True
    )
# operator (add new row via pd.DataFrame)
information = information.append(pd.DataFrame({
    _val : os.getlogin(), # get logged in user
    _par : "File processed by"
```

回到之前提出的高层次问题：利用正则表达式的力量从实验原始数据文件中提取*数据*和*信息*，到目前为止我们取得了什么进展：你可能有充分的理由想知道，为什么我们*没有*使用强大的 `pandas.read_...` 函数。

> 特别是，pandas 的 `read_excel` 和 `read_csv` 函数对于读取*干净*的文件非常有帮助。通过这种方法读取示例原始数据文件将在 E 章中展示。

首先，我想指出从 Python 字符串中提取相关块的稳健性。看看清单 4.1 中的 *collected data* 块。在这种情况下，我们有七对浓度和表面张力的“对”或元组。凭借我们在表面化学领域——新获得或长期积累的——领域知识，我们非常清楚，一个或多或少严谨的研究科学家或技术员会选择显著更多的浓度-表面张力对来进行她的研究。这两种情况都将通过前面描述的基于正则表达式的提取方法来涵盖（前提是实验数据行仍然匹配相应的正则表达式模式）。如果依赖于 pandas 中用于 *csv* 文件的适当读取函数 `pd.read_csv`，你需要知道文件中包含相关数据的精确行号。显然，在实际查看文件之前，你没有这些信息。用代码术语来说，这需要在通过 `pd.read_csv` 执行实际数据提取之前进行某种预读取。实际上，我们可以定义一个自定义的“查找”函数，根据本书的理解返回包含*数据*部分的行数。然后，这些数字可以进一步用于通过 `pd.read_csv` 执行实际的读取任务。正则表达式方法在实验自由度方面提供了更大的灵活性，并且不会将你或你的同事束缚于*完全*相同的实验程序，从而导致形状完全相同的实验文件。

使用正则表达式方法的第二个原因是，在几乎所有情况下，*csv* 导出选项都是可用的——无论内容的确切格式如何。只要你能够将文件内容读入字符串，你就可以使用前面描述的方法。`pd.read_csv` 函数依赖于要读取的文件具有更结构化的格式，以便充分利用该函数的功能。如果不付出额外的努力，你将无法从*任何* *csv* 文件中读取格式化的数据。

在 E 章中，将展示读取示例结果文件 *Polysorbate40.csv* 的文件内容，并与本文介绍的过程进行比较。如果 `pd.read_csv` 方法对你更有吸引力，或者对于你将要处理的特定类型的文件已经足够，请使用这种方法。

将前面描述的提取任务更进一步，一种可行的方法是定义执行已开发脚本任务的函数。同样，清单 4.8 展示了一段可能的伪代码。

**清单 4.8：pseudocode_files_to_data_via_functions.py**

```python
#
# 1) Read experimental file content

#
# 2.1) Extract "Data" from file content

#
# 2.2) Extract "Parameters" from file content
```

## 4.7 构建自定义的 file_to_data 模块

刚刚概述的每一项任务都可以通过一个待定义的自定义模块中的专用函数来执行。为了完成我们手头的任务，我们将定义一个 Python 包，用于本书涵盖的所有读取和处理步骤。为了启动，我们在目标工作目录中生成一个名为 *surface_tension* 的文件夹，并在其中放置一个名为 *__init__.py* 的空 Python 文件（参见第 2.4.6 节）。此外，我们在其中创建另一个名为 *file_to_data.py* 的 Python 文件。该文件的任务是包含处理清单 4.8 中描述的步骤的函数。此处使用的结构如图 4.15 所示。

![](img/0abb1ac849e7c71d8681e7c99bb51867_79_0.png)

**图 4.15：** 在脚本 *files_to_data_via_functions.py* 中使用用户定义包 *surface_tension* 中函数的结构。为了使脚本能够使用模块 *file_to_data* 中定义的数据处理函数，包含该模块的文件夹必须包含一个空的 *__init__.py* 文件。

简而言之，我们将重用迄今为止在文件 *extract_from_raw_file.py* 中编写的代码，以获得一个更加简洁和清晰的、迄今为止所执行步骤的版本。因此，我们从初始脚本中剪切出相应的部分，将其打包到相应的函数中，并添加一些文档以供日后参考。任务的第一部分，即将实验原始数据文件内容作为 Python 字符串读取，是通过清单 4.9 中定义的函数 `read_file_content_as_string` 实现的。在这里，我们需要在读取函数中引入一个参数：要读取的文件的路径。

**清单 4.9：surface_tension/file_to_data.py**

```python
# required imports
import re
import datetime
import os
import pandas as pd

def read_file_content_as_string(filename):
    """
    Reads the file specified via "filename" and returns its content
    as str.

    Parameters
    ----------
    filename : str
        path to experimental surface tension file to be read.

    Returns
    -------
    file content as string.
    """

    # initialize results variable of type string
    results = ""

    # open the file for reading "r" with encoding utf-8
    with open(filename, "r", encoding="utf-8") as f:
        # read file line by line
        while True:
            # read line
            line = f.readline()
            # append to string
            results = results + line
            # end of file reached
            if not line:
                print(type(line))
```

# 4 从实验文件到数据

有了我们`surface_tension`包的这个第一个函数，我们就可以像清单4.10所示那样轻松地编写纯粹的文件读取部分。

**清单 4.10:** `files_to_data_via_functions.py`

```python
# 从包 "surface_tension" 导入自定义模块
from surface_tension import file_to_data

# 指定文件名
file = "Polysorbate40.csv"

# 1) 读取实验文件内容
file_content_string = file_to_data.read_file_content_as_string(file)
```

根据清单4.8的草图，接下来需要定义的函数是从实验结果字符串`file_content_string`中提取*数据*和*信息*DataFrame。清单4.7中描述的进一步丰富我们结果信息部分的任务，应该由另一个专门的——但简单的——函数来完成，其类型为DataFrame输入，修改后的DataFrame输出。

在文件`file_to_data.py`（又名`file_to_data`模块）中根据清单4.11定义了这些函数后，我们的`surface_tension`包到目前为止就完整了。

**清单 4.11:** `surface_tension/file_to_data.py`（续）

```python
def get_data_from_experimental_string(experimental_string,
                                     show_info=True):
    """
    从实验结果字符串中提取“数据”并返回一个pd.DataFrame。

    参数
    ----------
    string : str
        保存实验文件内容的字符串。

    返回
    -------
    data : pd.DataFrame
        包含以下列的pd.DataFrame：
        - "concentration_g_l" 和
        - "surface_tension_mN_m"
    """

    # 通过 regex101.com 推导出的模式
    pattern = "(.*),(\d+.*)"

    # 在字符串 "experimental_string" 中查找模式
    findings = re.findall(
                pattern,
                experimental_string
            )

    # 导入 pandas 模块，使用别名 pd 来使用 DataFrame
    import pandas as pd

    # 初始化空的 pandas.DataFrame data
    data = pd.DataFrame()

    # 初始化空的浓度列表
    concentration_g_l = []
    # 遍历查找结果以获取浓度
    for _finding in findings:
        # 信息
        if show_info:
            print(_finding)
        # 获取 "_finding"（字符串）的第一个元素并转换为浮点数
        _c_g_l = float(_finding[0])
        # 将提取的浓度追加到浓度列表
        concentration_g_l.append(_c_g_l)

    # 使用浓度列表作为已定义DataFrame中的列
    data["concentration_g_l"] = concentration_g_l

    # 使用表面张力作为列（通过列表推导式）
    data["surface_tension_mN_m"] = [float(i[1]) for i in findings]

    # 返回保存实验“数据”的pd.DataFrame
    return data


def get_information_from_experimental_string(experimental_string,
                                            show_info=True):
    """
    从实验结果字符串中提取“信息”并返回一个pd.DataFrame。

    参数
    ----------
    experimental_string : str
        保存实验文件内容的字符串。
    show_info : bool, 可选
        用于显示更多信息的标志。默认为 True。

    返回
    -------
    information : pd.DataFrame
        包含 "parameter" 和 "value" 列的pd.DataFrame
    """

    # 定义正则表达式模式
    pattern = "(?P<parameter>[\w ]+): (?P<value>.*)"

    # 在字符串 "experimental_string" 中查找模式，作为迭代器
    # "findings_parameters"
    findings_parameters = re.finditer(
        pattern,
        experimental_string
        )

    # 初始化“参数”和“值”的列表
    parameters = []
    values = []

    # 遍历可迭代对象以获取参数名称和值
    for _f in findings_parameters:
        # 信息
        if show_info:
            print(_f)
        # 获取此查找结果的字典
        _dict = _f.groupdict()
        # 提取“parameter”和“value”并追加到列表
        parameters.append(_dict["parameter"])
        values.append(_dict["value"])

    # 从提取的列表构建pd.DataFrame "information"
    information = pd.DataFrame({
        "parameter" : parameters,
        "value" : values
        })

    # 返回保存实验“信息”的pd.DataFrame
    return information


def add_further_information(information, medium=None,
                           temperature=None):
    """
    向 "information" pd.DataFrame 添加信息片段，并返回修改后的
    pd.DataFrame "information"。

    参数
    ----------
    information : pd.DataFrame
        保存信息的DataFrame。
    medium : str, 可选
        关于样品介质（“溶剂相”）的信息。默认为 None。
    temperature : float|int, 可选
        关于实验期间温度的信息。默认为 None。

    返回
    -------
    information : pd.DataFrame
        包含附加信息片段的丰富化DataFrame。
    """

    # 定义列名
    _par = "parameter"
    _val = "value"

    # 溶剂介质（添加新行字典）
    if medium:
        information = information.append({
            _par : "Solvent medium",
            _val : medium
            }, ignore_index=True
            )
    if temperature:
        # 实验温度（添加新行pd.DataFrame）
        information = information.append(pd.DataFrame({
            _par : "Experimental temperature degree C]",
            _val : float(temperature) # 房间/实验室的温度
            }, index=[len(information)+1])
            )
    # 处理时间戳（添加新行字典）
    information = information.append({
        _val : datetime.datetime.now().replace(microsecond=0),  # 时间戳
        _par : "File processed on"
        }, ignore_index=True
        )
    # 操作员（添加新行pd.DataFrame）
    information = information.append(pd.DataFrame({
        _val : os.getlogin(),  # 获取登录用户
        _par : "File processed by"
        }, index=[len(information)+1])
        )

    # 返回修改后的（“丰富化的”）information pd.DataFrame
    return information
```

### 4.8 通过自定义模块进行数据和信息提取

利用我们在surface_tension包中定义的函数，我们数据处理和加工之旅的第一部分，即读取原始文件并提取*数据*和*信息*，只需几行代码即可完成，如清单4.12所示。

**清单 4.12:** `files_to_data_via_functions`

```python
# 从包 "surface_tension" 导入自定义模块
from surface_tension import file_to_data

# 指定文件名
file = "Polysorbate40.csv"

# 1) 读取实验文件内容
file_content_string = file_to_data.read_file_content_as_string(file)

# 2.1) 从文件内容中提取“数据”
data = file_to_data.get_data_from_experimental_string(
        file_content_string,
        show_info=False
        )

# 2.2) 从文件内容中提取“参数”
information = file_to_data.get_information_from_experimental_string(
        file_content_string,
        show_info=False
        )

# 2.3) 添加未包含在结果文件中的进一步“已知”参数
information = file_to_data.add_further_information(
        information,
        medium="water",
        temperature=23
        )

# 从脚本中删除不再需要的变量
del file, file_content_string
```

为了进一步提高可读性，我们可以在`surface_tension`包内的`file_to_data`模块中定义一个总结性函数，随后调用该模块的四个函数，只返回两个值：数据和信息DataFrame。这种方法的缺点可能是由于额外的函数层——或者更好的说是层次结构——而增加了复杂性。

### 4.9 进一步的考虑

在这个阶段，我们已经走了相当长的一段路。我们通过专门的用户定义函数从实验原始数据文件中提取了数据和信息部分，得到了两个我们可以轻松处理的DataFrame：一个保存`data`，另一个保存`information`。后者已经通过一些关于样品处理和实验程序的额外信息片段进行了丰富，这些信息`不`包含在原始结果文件中。

> 尽管制造商不断尝试包含更多字段来记录大量可能相关的参数，但无法保证所有内容都恰好是你需要的。在这种情况下，你需要找出解决这个问题的方法。

根据目前的`data`和`information`，你可以提出两个普遍性的问题：

- 我还能从我的`data`中得到什么？数据内部是否还有更多感兴趣的参数等待提取？稍微随意一点地说，`data`不会主动给你参数，即`information`。你必须通过深入分析来明确地要求它，例如峰值拾取、外推、拟合到模型函数等。选择合理甚至最佳已知参数取决于具有特定领域知识的（未来的）专家的选择。因此，与当前状态相比，你最终将得到更丰富的`information`集合。
- 我把提取的`data`和`information`放在哪里？一旦你有了目前讨论的干净的DataFrame，问接下来该去哪里是一个合理的问题。在本书的范围内，将更详细地描述两种可能的方法：
    - 一种简单的版本依赖于使用设备的文件系统或文件夹结构。在这里，文件完全通过Python在特定目录内写入和移动。这当然意味着用户方面需要一些自律。

- 一种更高级的方法依赖于通过Python管理的（本地）SQLite数据库。与文件系统方法相比，这种方法本质上更具结构性且更不易出错，然而，如果后期需要进行更改，其设置和维护会更具挑战性。

> 请注意，参数——或者更准确地说是“特征参数”——位于数据金字塔的*信息*层面。从现在起，术语*参数*和*信息*将可互换使用。

根据哪种方式看起来更自然，你可以选择阅读第5章，该章描述了*从数据到信息的步骤*，或者阅读第6章，该章探讨了*数据和信息应存放于何处*的问题。

## 4.10 总结

本章介绍了与实验原始数据文件相关的一些挑战。接着，介绍了作为本书后续讨论基础的示例性结果文件结构。随后，通过一些伪代码阐述了*从实验文件到数据*步骤的关键思想。该过程始于将结果文件作为字符串读取。为了进行*数据*和*信息*提取，引入了正则表达式的概念。此后，在用户定义的`surface_tension`包中创建了一个自定义的`file_to_data`模块，以便以一种便捷的方式访问先前定义的函数。作为一个展示，演示了如何利用自定义的`surface_tension`包，更简化、更简洁地从原始数据文件中提取*数据*和*信息*。

本章最后指出了可能的后续步骤：从*数据*中提取有意义的*参数*，或适当地存储迄今获得的*数据*和*信息*DataFrame。在实践中，实际项目中的每个步骤都是必需的。

# 5 从数据到信息

![](img/0abb1ac849e7c71d8681e7c99bb51867_88_0.png)

本章描述的数据处理流程部分，对于自然科学家来说是真正的*有趣部分*。在这里，拥有领域知识的各领域专家可以根据其特定的科学兴趣，猜测收集到的数据的哪些特征可能是相关的。在本章中，我将主要提及*参数*。在此背景下，参数是数据金字塔*信息*层面的特征值（参见第3章）。

大致来说，将采用以下*三步法*来获取并存储与样本对应的一组*参数*：

- 可视化收集到的数据，
- 提取该领域普遍接受的参数（最先进的参数）和/或提取可能对特定分析目的有趣但该领域通常不考虑的参数，以及
- 编译一组与样本对应的参数。

## 5.1 建议的文件夹组织

在实际深入分析（即参数提取部分）之前，我们需要适当地设置文件夹结构。根据我们目前所知，我们需要：

- 包含从机器获取的原始数据的文件夹（此处为*raw_from_machine*文件夹），以及
- 代表第4章开发的同名*包*的*surface_tension*文件夹。

用于从*数据*层面提取参数（即*信息*）的文件夹结构示意图如图5.1所示。

https://doi.org/10.1515/9783110788433-005

![](img/0abb1ac849e7c71d8681e7c99bb51867_89_0.png)

图5.1：用于从*数据*中提取参数（即*信息*）的文件夹结构。*surface_tension*包定义了我们处理包含在*raw_from_machine*文件夹中的实验原始数据文件所需的函数。特别是，本章涵盖了创建迄今为止不存在的模块*data_to_information*，该模块使得从迄今收集的*数据*中提取临界胶束浓度（CMC）值等功能成为可能。

与之前展示的数据读取过程（参见第4章）不同，Python脚本本身和实验原始数据文件不再位于同一文件夹层级。原始数据文件已转移到子文件夹*raw_from_machine*中。这为我们提供了更多的组织性，代价是需要额外几行代码来在文件夹结构中定位这些文件。为此，我们将依赖os模块。确保正确定位原始数据文件的一个建议初步步骤是，根据清单5.1打印可用实验原始数据文件的列表。

**清单5.1：data_to_information.py**

```python
# import for folder management
import os

# get current directory
current_dir = os.getcwd()
# derive path to data starting from the current directory of the
# script
path_to_data = current_dir + os.sep + "raw_from_machine"

# loop path to data to show list of files
for file in os.listdir(path_to_data):
    # show filename
    print(file)
    # get full filename including path
    file_path = path_to_data + os.sep + file
```

控制台输出如下：

- Polysorbate20.csv
- Polysorbate40.csv
- Polysorbate60.csv
- Polysorbate80.csv
- Polysorbate85.csv

其中采取的一个额外步骤是定义了新变量`file_path`，它表示实验原始数据文件的完整路径。在所示循环结束时，该变量将保留下来，并可在后续步骤中使用。

## 5.2 伪代码

同样，在这种情况下，建议使用伪代码以一种相当通用的方式勾勒出预期的过程。具体来说，步骤可能如清单5.2所示。

> 请记住，在逐步分析之前勾勒的伪代码仅仅是一个初步的最佳猜测。很有可能你会发现关于数据的一些进一步有趣的方面，这可能导致扩展初始伪代码和实际代码中勾勒的想法。这是一个迭代过程。此外，从同事那里获得建议或与同事交流有助于减少所需的迭代次数。

**清单5.2：pseudo_code_data_to_information.py**

```
1  #
2  # 1) 读取数据
3  
4  #
5  # 2) 可视化数据 --> 如何做？尝试多种选项
6  
7  #
8  # 3) 获取“最先进的”参数
9  
10 #
11 # 4) 获取进一步的特征参数（是时候跟随直觉了...）
12 
13 #
14 # 5) 可选：将理论模型拟合到数据
15 
16 #
17 # 6) “打包”收集到的参数并将其与样本关联
```

## 5.3 基于已有功能

显然，从我们的实验结果文件中读取*数据*是第一步，如清单5.3所述。

**清单5.3：data_to_information.py（续）**

```python
# %% 1) 读取实验文件内容，即“数据”

# 从“surface_tension”包导入自定义模块
from surface_tension import file_to_data

# 将文件内容作为字符串获取
file_content_string = file_to_data.read_file_content_as_string(
    file_path
)

# 从文件内容中提取“数据”
data = file_to_data.get_data_from_experimental_string(
    file_content_string,
    show_info=False
)

# 删除不再需要的变量
del file_path, file_content_string
```

此时，已经有一些有趣的事情值得注意。尽管我们改变了实验原始数据文件和正在运行的Python脚本的相对层级关系（回想一下图5.1所示的引入包含原始数据的子文件夹*raw_from_machine*），我们仍然可以利用*surface_tension*包中*file_to_data*模块定义的函数。*read_file_content_as_string*函数可以处理绝对路径规范，我们可以使用*os*模块轻松提供。另一个相关函数*get_data_from_experimental_string*的工作方式与之前展示的一样。它唯一的必需参数是实验原始数据文件的文件内容字符串。此步骤不需要路径信息。因此，此函数无需进行任何调整。

## 5.4 基本数据可视化以识别参数

我们议程上的下一步是基本可视化。为此，我们将使用matplotlib库。根据其网站，这是一个用于在Python中创建静态、动画和交互式可视化的综合库。“它让简单的事情变得简单，让困难的事情成为可能。”¹ 特别是，丰富的示例库是一个有用的资源。

¹ https://matplotlib.org/

在可视化自然科学数据的背景下，这几乎涵盖了你能想到的任何类型图表所需的信息。在我们的案例中，我们将绘制表面张力值与相应浓度的关系图，即y轴为表面张力，x轴为浓度。根据清单5.4，使用`matplotlib.pyplot`模块的基本绘图函数而不指定其他任何内容，我们得到了图5.2。

**清单 5.4:** data_to_information.py (续)

```python
# %% 2) 可视化数据

#  导入绘图库
import matplotlib.pyplot as plt

# 绘图
plt.plot(
    data["concentration_g_l"],  # x轴数据
    data["surface_tension_mN_m"]  # y轴数据
    )
# 显示绘图
plt.show()
```

![示例表面张力等温线图](img/0abb1ac849e7c71d8681e7c99bb51867_92_0.png)

**图 5.2:** 示例表面张力等温线图，即通过基本的`matplotlib.pyplot.plot`函数获得的表面张力与浓度关系图，未指定任何其他参数。使用默认设置时，不包含轴标签或标题。

为了了解DataFrame列的精确名称，我们可以使用变量资源管理器或在控制台中输入`data.columns`。

图5.2所示的结果一方面并不惊艳，但另一方面，对于几行代码来说也不算差。为了使其在视觉上更具吸引力，我们需要进行一些进一步的修饰：

-   通过标记突出显示数据点的位置，
-   移除数据点之间的连接线以突出*测量*数据（这些线仅作为著名的*视觉引导*才有用），
-   在浓度轴上使用对数刻度（这是表面化学/材料科学中表面张力等温线的典型表示方式），
-   添加轴标签，
-   添加标题以供将来参考，以及
-   可选：添加时间戳信息（请记住，此信息也可以从文件属性窗口中获取的文件创建日期中提取）。

考虑到建议的修改，代码稍长一些（见清单5.5），但生成的图5.3更接近我们的视觉预期。

**清单 5.5:** data_to_information.py (续)

```python
# 指定用作x轴和y轴的列名
x = "concentration_g_l"
y = "surface_tension_mN_m"

# 指定标签名称
x_label = "Concentration / [g/l]"
y_label = "Surface tension / [mN/m]"

# 绘制 "视觉引导线"
plt.plot(
    data[x],  # x轴数据
    data[y],  # y轴数据
    color="black",  # 黑色
    linestyle="-",  # 实线
    alpha=0.1  # 不透明度
    )

# 将数据绘制为点
plt.plot(
    data[x],  # x轴数据
    data[y],  # y轴数据
    marker="o",  # 设置标记符号
    linestyle=" "  # 无连接线
    )

# 添加 - 格式更好的 - 轴标签
plt.xlabel(x_label, size=14)
plt.ylabel(y_label, size=14)

# x轴使用对数刻度
plt.xscale("log")

# 导入处理日期的模块
import datetime

# 添加处理时间戳
plt.text(
    0.1,
    data[y].max()-1,
    f"Timestamp:\n{datetime.datetime.now().replace(microsecond=0)}"
    )

# 添加标题
plt.title(file)
```

![通过matplotlib使用更多自定义选项获得的示例表面张力等温线图](img/0abb1ac849e7c71d8681e7c99bb51867_94_0.png)

**图 5.3:** 通过matplotlib使用更多自定义选项获得的示例表面张力等温线图。x轴和y轴标签根据绘制在相应轴上的列名命名。为提供上下文，文件名被设置为标题，并添加了处理实验原始数据文件的时间戳。为增加视觉清晰度，实验测量的表面张力-浓度对通过蓝色标记表示，它们之间的连接线以浅灰色显示，作为*视觉引导*。

在完成了这个特定示例结果的初步可视化检查之后，下一步又有两种可能的选择：

-   按照清单5.2中伪代码概述的步骤，直接着手提取*参数*，或者
-   为*raw_from_machine*文件夹中的每个文件进行可视化，并将生成的图形保存到新目录中以供视觉检查。

同样，这可以根据你的偏好来完成。如果你预期某些对应于单个样本的数据集与其他数据集差异很大，那么先获得一个视觉概览可能有一些好处。这可能会影响我们如何从*数据*中提取*参数*，即*信息*。

请允许我向你保证，本文中使用的示例彼此足够相似，可以用相同的算法进行分析。尽管如此，我仍想展示如何使用清单5.6中的`savefig`函数保存图形以供视觉检查。

**清单 5.6:** data_to_information.py (续)

```python
# 定义输出文件夹名称
path_to_figure_export = os.getcwd() + os.sep + "_export_figures"
# 如果导出路径不存在，则创建它
if not os.path.exists(path_to_figure_export):
    # 创建文件夹
    os.mkdir(path_to_figure_export)

# 使用基本文件名但不同扩展名保存图形 --> png
plt.savefig(
    path_to_figure_export + os.sep + file.replace(".csv", ".png"),
    bbox_inches="tight",  # 移除图形周围的空白
    dpi=300  # 设置分辨率
)
```

## 5.5 逐步提取参数

现在进入本章的主要部分：从*数据*中提取*参数*。如前所述，这涉及到在各自领域中已知对描述某个样本相关（或具有特征性）的值。同样，你也可以自由地从*数据*中提取*你*认为相关的参数，例如，用于特定应用。

在我们的示例中，我们将提取临界胶束浓度。这个特征值是表面张力从较低浓度的表面活性剂溶液到较高浓度的溶液不再显著下降时的浓度，换句话说，在图5.3所示的图中从左到右。概念上容易理解，问题是如何将其“翻译”成一些Python代码。

看图5.3时你的第一印象是什么？对，有两个斜率明显不同的区域。斜率可以通过`numpy`包的`gradient`函数获得。在几乎所有情况下，`numpy`包都使用别名`np`。为了更好地了解此步骤获得的结果，我们只需将确定的梯度添加到图中，以确定区分两个范围的标准。在浓度轴上从“左到右”，根据清单5.7计算的初始负梯度在较高浓度范围内趋近于一个接近零的值，如图5.4所示。

**清单 5.7:** data_to_information.py (续)

```python
# %% 3) 获取 " 现状 " 参数

# 用于计算梯度（以及其他）的模块
import numpy as np

# 获取梯度
gradient = np.gradient(
    data[y],  # y轴数据
    data[x]   # x轴数据
    )

# 初始化图形
fig, ax = plt.subplots()

# 引入第二个轴
ax_gradient = ax.twinx()

# 将数据绘制为点在 "ax" 上
ax.plot(data[x], data[y], "ko")
# 在 "ax_gradient"（次y轴）上添加梯度
ax_gradient.plot(data[x], gradient, "rs-")

# x轴使用对数刻度
plt.xscale("log")

# 添加 - 格式更好的 - 轴标签
ax.set_xlabel(x_label, size=14)
ax.set_ylabel(y_label, size=14)
ax_gradient.set_ylabel(
    "Gradient of surface tension\n / [(mN/m)/(g/l)]",
    size=14
    )
```

为了在同一图形中更清晰地表示原始表面张力和浓度*数据*以及计算出的梯度，我们使用通过`ax`对象的`twinx`方法获得的第二个y轴。

## 5.6 从实验测定值中选择CMC

为了简化，我们首先采用第一种——更简单的——选项作为初始猜测。如果后续通过目视检查发现此过程得出的CMC值偏差过大，我们可以重新调整这部分分析。使用选择法时，我们首先将计算出的梯度作为额外一列添加到数据中。然后，根据我们目前的最佳认知对其应用过滤器。在我们的示例中，图中右侧恒定表面张力区域的计算梯度值幅度低于-1。其他点的绝对梯度值约为100或更大，这可以从Spyder的变量浏览器或通过打印语句看出。为了实现清晰的分离，我们可以使用一个阈值，例如-50。从概念图5.5中可以看出，我们丢弃所有表面张力-浓度对，即梯度高于此指定值的行。接下来，我们选择剩余DataFrame的最顶行，并最终选择在后续中用作CMC的浓度值。从实际示例中选择此值的过程如图5.7所示。

![](img/0abb1ac849e7c71d8681e7c99bb51867_99_0.png)

图5.7：示例DataFrame，其中浓度、表面张力和梯度列被突出显示，用于根据图5.5所示的方法确定CMC。为了选择感兴趣的值，我们首先丢弃梯度值较低的行，然后通过选择剩余部分最顶行的浓度值来完成分析任务。

为了在脚本中实现这一点，我们首先使用数据的query方法。在其中，我们指定只选择梯度列中值低于-1的行。在此阶段，该特定值只是一个初始的、希望是适当的猜测，目的是根据先前介绍的选项1来识别CMC。接下来，我们选择感兴趣数据（doi）的最顶行。我们使用doi的head方法，参数为1，以仅获取最顶行。唯一剩下的任务是从concentration_g_l列中选取数值。相应的代码如清单5.8所示。

### 清单5.8：data_to_information.py（续）

```python
147 # 将“gradient”列添加到数据中
148 data["gradient"] = gradient
149 
150 # 深入到“感兴趣的数据”（doi）
151 # 丢弃梯度值低于绝对阈值的行，即
152 # 选择“低于CMC”的表面张力-浓度值对
153 doi = data.query("gradient < -1")
154 
155 # 选择剩余的最顶行
156 doi = doi.head(1)
157 
158 # 假设CMC为从doi测得的浓度
159 cmc = float(doi[x])  # x = "concentration_g_l"
160 
161 # 在图中显示值
162 ax.axvline(cmc, color="green", linestyle="--", label="cmc")
163 
164 # 在位置2（“左上角”）添加图例
165 ax.legend(loc=2)
166 
167 # 使用基本文件名但其他扩展名保存图形 --> png
168 plt.savefig(
169     path_to_figure_export + os.sep + file.replace(".csv", "_cmc.png"),
170     bbox_inches="tight",
171     dpi=300
172     )
173 
174 # 显示绘图
175 plt.show()
```

接下来，另一个可视化步骤可能是一个不错的选择。我们提取并将在后续用作CMC的浓度值是否合理？到目前为止，我们的算法是否存在某种缺陷？通过垂直线突出显示这个特征浓度既简单又能提供即时反馈。查看图5.8，我们立即看到我们大致是正确的，至少对于这个示例而言。

同样，将此图保存为之前提到的目录中的图形可能有助于直观地了解此参数提取步骤的有效性。当然，在此阶段保存图像并非必须。你也可以仅在将这些特征值存储到特定文件夹结构、文件或数据库后，再执行此视觉质量控制，并随后执行此步骤。然而，这可能会导致一些额外的工作，因为它需要从存储系统中删除错误存储的特征值，重新进行评估，并再次执行保存步骤。在流程早期进行此检查的另一个原因是确保你的参数在*信息*层面的质量从一开始就得到保证。你不希望在达到实际使用它们的层面时，即从*信息*到*知识*及更进一步的步骤时，再去担心提取参数的正确性。

## 5.7 构建data_to_information模块

就像前一章一样，我们现在想要缩短代码，使其更简单、更清晰。因此，我们在surface_tension包中定义另一个模块。根据当前步骤，我们将该模块命名为data_to_information（见清单5.9），并在其中声明自定义函数plot和get_cmc。

### 清单5.9：surface_tension/data_to_information.py

```python
import matplotlib.pyplot as plt
import numpy as np
import os

#
# 绘制表面张力等温线数据
#
def plot(data, sample, cmc=None, export_path=None, show_info=True):
    """
    绘制表面张力等温线数据，可选CMC值

    参数
    ----------
```

## 5.8 使用自定义的 data_to_information 模块

有了这个模块，我们可以大幅缩短从实验原始数据中提取特征 CMC 值的代码，如清单 5.10 所示。

清单 5.10：data_to_information_via_function.py

```python
# import for folder management
import os

# get current directory
current_dir = os.getcwd()
# derive path to data starting from current directory of the script
path_to_data = current_dir + os.sep + "raw_from_machine"

# define output folder name
path_to_figure_export = os.getcwd() + os.sep + "_export_figures"
# make path if it does not exist
if not os.path.exists(path_to_figure_export):
    # make folder/directory
    os.mkdir(path_to_figure_export)

# loop path to data to show list of files
for file in os.listdir(path_to_data):
    # show filename
    print(file)

    # use filename without extension as sample name
    sample = file.split(".csv")[0]

    # get full filename including path
    file_path = path_to_data + os.sep + file

    # %% 1) Read Experimental File content, i.e. "data"

    # import custom modules "file_to_data" and "data_to_information"
    # modules from "surface_tension" package
    from surface_tension import file_to_data
    from surface_tension import data_to_information

    # get file content as string
    file_content_string = file_to_data.read_file_content_as_string(
                                                        file_path
                                                        )

    # extract "data" from file content
    data = file_to_data.get_data_from_experimental_string(
                    file_content_string,
                    show_info=False
                    )

    # get CMC
    cmc = data_to_information.get_cmc(data, show_info=False)

    # plot
    data_to_information.plot(
            data,
            sample,  # sample name
            cmc=cmc,  # add CMC information
            export_path=path_to_figure_export  # target directory
            )

    # remove no longer required variables
    del file_path, file_content_string
```

## 5.9 总结

本章介绍了一种用于存放实验原始数据文件的建议文件夹结构。为了展示所需的处理步骤，我们展示了演示主要步骤的伪代码。在已定义的 `file_to_data` 模块基础上，我们访问了 `data`，然后进行了基本可视化，以确定在 `information` 层面提取 `parameters`（即表征样品的特征值）的选项。本章基于一个实验表征的浓度（例如相应水溶液表面活性剂的 CMC）的 `selection`，逐步展示了这一过程。

本章最后介绍了基于此处开发的函数，新引入的 `data_to_information` 模块的创建和示例使用。

# 6 数据和信息放在哪里

![](img/0abb1ac849e7c71d8681e7c99bb51867_107_0.png)

既然我们能够使用专用脚本轻松访问 *data* 和 *information*，如最近几章所述，我们面临的问题是：实际上应该把它们放在哪里？换句话说：我们如何处理获得的 *data* 和 *information*？为了后续使用，我们应该将其存储和保存在哪里？建议的解决方案分为三个不同的类别：

-   依赖于一个正确排序的文件夹结构，该结构基于应用严格命名约定的脚本填充。文件不应被手动打开和修改。这种非常简单的方法的缺点是，它不容易扩展到大量的 *data* 和 *information*。然而，对于数十或数百个样品的数量，这应该是足够的。在后一种情况下，更关键的方面可能是——可能缺失的——文件处理纪律：这里的 *Should* not be modified manually（不应该手动修改）应理解为 *must* not be modified manually（绝对不能手动修改）——除非你确定你知道自己在做什么。
-   中间解决方案依赖于本地数据库，如 SQLite 或 Microsoft® Access®。这些方法使得意外修改 *data* 或 *information* 的可能性大大降低。使用 SQLite 的另一个好处是与 Python 的无缝交互。因此，本章稍后将更详细地介绍这种方法。
-   在更大的背景下，可以使用托管的关系数据库管理系统，例如 Microsoft SQL Server 或 PostgreSQL（免费开源的关系数据库管理系统），来存储可供多个用户访问的更大量的数据。

结构化查询语言（SQL）是一种用于访问和操作数据库的标准语言。¹ 它旨在管理存储在关系数据库管理系统中的数据，或用于关系数据流管理系统中的流处理。它在处理结构化数据方面特别有用。²

SQLite 是一个进程内库，它实现了一个自包含、无服务器、零配置、事务性的结构化查询语言数据库引擎。SQLite 的代码属于公共领域，因此可以免费用于任何目的，无论是商业还是私人用途。与大多数其他 SQL 数据库不同，SQLite 没有单独的服务器进程。SQLite 直接读写普通磁盘文件。一个包含多个表、索引、触发器和视图的完整 SQL 数据库包含在一个磁盘文件中。数据库文件格式是跨平台的。这些特性使得 SQLite 成为数据库引擎的热门选择。³

无论你想为你的项目使用哪种方法，其基本思想只是为你的 *data* 和 *information* *提供一些空间*，以便它们能够随时用于你的下游流程。接下来，将介绍通过脚本将结果保存到有组织的文件夹结构，以及通过 SQLAlchemy 包将结果保存到 SQLite 数据库。

## 6.1 最小化选项：有组织的文件夹结构

使用有组织的文件夹结构可能是存储原始数据、*data*、*information* 和结果的最基本方式。尽管如此，对于你的——可能较小的——项目来说，这可能是一个完全有效的选择。如果你的目标是为成千上万个样品收集大量数据，这可能不是最好的方法。另一方面，如果你只打算对数十甚至数百个样品进行测量，这可能值得一试。请记住，这种方式要求在接触（即手动修改）文件方面有严格的纪律。如果你不能确保你——以及为项目做出贡献的同事——能够避免以（不恰当的）方式打开、检查甚至编辑文件，那么这种存储方法很容易出错。除非出现这种情况，否则你可能没问题。

为了保持整洁，建议采用以下基于我们 *surface_tension* 包先前定义模块的流程。再次使用一些伪代码来确定关键步骤，如清单 6.1 所示。

¹ https://www.w3schools.com/sql/sql_intro.asp
² https://en.wikipedia.org/wiki/SQL
³ https://www.SQLite.org/about.html

## 6.1 组织文件夹结构

代码清单 6.1：pseudo_code_where_to_put_data_and_information_l.py

```
#
# 遍历原始数据文件夹中的文件

    #
    # 1) 读取

    #
    # 2) 获取并保存数据

    #
    # 3) 获取并保存信息

    #
    # 4) 可选：保存图表以供目视检查（质量控制）

    #
    # 5) 将文件从原始数据文件夹移动到原始数据归档文件夹
```

与之前展示的代码片段相比，我们现在将对目录 *raw_from_machine* 中包含的每个原始数据文件应用所有迄今为止定义的处理步骤，即读取、提取*数据*和*信息*以及绘图。此外，我们将把处理后的文件移动到新定义的归档文件夹 *raw_archive* 中。这种文件转移带来了一个优势和一个潜在风险。

-   优势：如果稍后再次运行分析脚本，将不会出现重复或对同一原始数据文件进行多次分析的情况。这是持续实验室工作的*典型*场景，例如，你期望每天有固定数量的文件被移动到原始数据文件夹 *raw_from_machine* 中。
-   风险：如果稍后再次运行分析脚本，将不会出现重复或对同一原始数据文件进行多次分析的情况。如果你修改了模块 *file_to_data* 或 *data_to_information* 中的某个函数，这种完全相同的行为也可能成为一个问题。此外，你的文件管理系统现在将允许你将一个与归档文件夹中同名的文件放入原始数据文件夹（你可以将此目录视为某种*收件箱*）。再次运行脚本将覆盖你归档文件夹中的现有文件——除非你在 Python 代码中检查此错误源并向用户发出警告或反馈消息。

撇开潜在的困难不谈，一个有组织的文件夹结构的关键组成部分如图 6.1 所示。

第一步，我们根据图 6.1 生成文件夹结构。从代码清单 6.2 可以看出，我们首先通过 *os.path.exists* 函数检查相应目录是否已存在，如果不存在则通过 *os.mkdir* 生成不存在的文件夹。当然，这部分脚本只会在代码*首次*执行时运行。

![](img/0abb1ac849e7c71d8681e7c99bb51867_110_0.png)

图 6.1：建议的有组织文件夹结构示意图，用于使用先前构建的 *surface_tension* 包将实验原始数据文件拆分为*数据*和*信息*。因此，存在包含*数据*、*信息*和*参数*的文件夹，它们与基于实验原始数据文件夹内容为其提供内容的 Python 脚本处于同一级别。每个文件夹包含同名文件，以确保易于映射。

**代码清单 6.2：** where_to_put_data_and_information_1.py

```python
# 用于文件夹管理的导入
import os
# 用于数据处理的导入
import pandas as pd
# 用于移动文件和其他文件相关任务的导入
import shutil
# 从 "surface_tension" 包导入自定义模块
from surface_tension import file_to_data
from surface_tension import data_to_information

# 获取当前目录
current_dir = os.getcwd()
# 从脚本的当前目录推导数据路径
path_to_data = current_dir + os.sep + "raw_from_machine"

# 定义输出文件夹名称
path_to_figure_export = os.getcwd() + os.sep + "_export_figures"
path_to_data_export = os.getcwd() + os.sep + "_data"
path_to_information_export = os.getcwd() + os.sep + "_information"
path_to_parameters_export = os.getcwd() + os.sep + "_parameters"
path_to_raw_archive = os.getcwd() + os.sep + "raw_archive"

# 对于每个输出/导出路径：如果路径不存在则创建
for _p in [path_to_figure_export, path_to_data_export,
           path_to_information_export, path_to_raw_archive,
           path_to_parameters_export]:
    # 检查路径是否存在
    if not os.path.exists(_p):
        # 创建文件夹
        os.mkdir(_p)
```

接下来，我们将进行循环部分，即遍历原始数据文件夹 *raw_from_machine* 中的所有文件（参见代码清单 6.3）。具体来说，我们将遍历 os.listdir 函数返回的列表。这里，该函数的返回值没有存储在变量中，而是直接在 for 循环中使用。

> 在构建循环处理时，在 for 循环末尾添加一个 break 语句，以便在第一次迭代后立即停止。当对第一个元素的处理感到满意时，移除 break 并检查整体结果。

### 代码清单 6.3：where_to_put_data_and_information_l.py（续）

```python
for file in os.listdir(path_to_data):
    # 信息
    print("Processing file", file)

    #
    # 1) 读取
    _raw_string = file_to_data.read_file_content_as_string(
        path_to_data + os.sep + file
        )

    #
    # 2) 获取并保存数据
    # 获取数据
    data = file_to_data.get_data_from_experimental_string(
        _raw_string,
        show_info=False
        )
    # 保存数据
    data.to_csv(
        path_to_data_export + os.sep + file,
        index=False  # 不导出索引
        )

    #
    # 3) 获取并保存信息
    # 获取信息
    information = file_to_data.\
                get_information_from_experimental_string(
                    _raw_string,
                    show_info=False
                )
    # 添加未在结果文件中捕获的进一步“已知”参数
    information = file_to_data.add_further_information(
        information,
        medium="water",  # 作为溶剂/介质信息
        temperature=23  # 使用“室温”作为最佳猜测
    )
    # 保存信息
    information.to_csv(
        path_to_information_export + os.sep + file,
        index=False  # 不导出索引
    )

    # 获取 CMC 作为参数（也在信息级别）
    cmc = data_to_information.get_cmc(
        data,
        show_info=False
    )
    # 将 CMC 添加到“参数”DataFrame 并保存
    parameters = pd.DataFrame({"cmc_g_l" : cmc}, index=[0])
    parameters.to_csv(
        path_to_parameters_export + os.sep + file,
        index=False  # 不导出索引
    )

    #
    # 4) 可选：保存图表以供目视检查（质量控制）
    data_to_information.plot(
        data,
        file.replace(".csv", ""),  # 清理不含扩展名的文件名
        cmc=cmc,
        export_path=path_to_figure_export
    )

    #
    # 5) 将文件从原始数据文件夹 "raw_from_machine" 移动到
    # 原始数据归档文件夹 "raw_archive"
    # 定义归档文件夹中的文件名
    file_in_archive = path_to_raw_archive + os.sep + file
    # 仅当归档文件夹中没有同名文件时才移动
    if not os.path.exists(file_in_archive):
        # 将原始文件移动到那里
        shutil.move(
            path_to_data + os.sep + file,
            file_in_archive
        )
    else:
        # 信息
        print("File", file, "already exists in", path_to_raw_archive)
```

## 6.2 调整模块函数

让我们花点时间检查导出到 _export_figures 文件夹的图表。从图 6.2 可以明显看出，仍然需要一些小的调整。对于目前考虑的两个样本，确定的临界胶束浓度（CMC）（由垂直线指示）与我们期望的视觉可观察到的“拐点”差异较大。

![](img/0abb1ac849e7c71d8681e7c99bb51867_113_0.png)

图 6.2：对先前描述的程序获得的 CMC 值进行目视检查。对于两个样本（Polysorbate60 和 Polysorbate80），我们没有看到完全预期的结果。这意味着需要进行一些参数微调。所示的 CMC 值是使用梯度阈值 -1 确定的。

为了补偿这种不期望的行为，我们必须回到与 CMC 相关的分析步骤。如图 5.8 所示，我们在分析中使用的唯一可调值是梯度的阈值或截止值，高于该值的表面张力-浓度对将被丢弃。以下调整的目标是在 data_to_information 模块的 get_cmc 函数中引入一个参数，允许在调用该函数时设置此梯度阈值。因此，我们需要在 get_cmc 函数中设置此值为可调。因此，我们向 data_to_information 模块的 get_cmc 函数引入可选参数 gradient_threshold，其默认值为 -1，即迄今为止使用的值。只需调整两行代码即可使此更改在`data_to_information` 模块，如清单 6.4 所示。我们在函数定义中引入了可选的关键字参数 `gradient_threshold`，并在所示代码片段的第 131 行的查询函数中对此值进行过滤。函数的其余部分未作改动。

> 请记住，在函数文档中也要相应地考虑额外的关键字 `gradient_threshold`。

## 清单 6.4：surface_tension/data_to_information.py

```python
def get_cmc(data, gradient_threshold=-1, show_info=True):
    """
    extract CMC value from DataFrame

    Parameters
    ----------
    data : pd.DataFrame
        data obtained from
        file_to_data.get_data_from_experimental_string.
    gradient_threshold: int, float
        gradient threshold above which values are discarded
    show_info : bool, optional
        Flag for showing information. The default is True.

    Returns
    -------
    CMC as float.

    """

    # specify column names to be used as x- and y-axes
    x = "concentration_g_l"
    y = "surface_tension_mN_m"

    # get gradient
    gradient = np.gradient(
        data[y],  # x-axis data
        data[x]  # y-axis data
        )

    # add "gradient" column to data
    data["gradient"] = gradient

    # info
    if show_info:
        print(data)

    # drill down to "data of interest" as doi
    # discard rows with gradient value below threshold
    doi = data.query("gradient < @gradient_threshold")

    # select topmost remaining row
    doi = doi.head(1)

    # assume CMC as measured concentration from doi
    cmc = float(doi[x])
    # info
    if show_info:
        print("-->", cmc)

    # return CMC-value
    return cmc
```

此外，我们的整体处理脚本只需要修改一行代码，如清单 6.5 所示：引入 `gradient_threshold` 关键字，并设置一个不同于默认值 -1 的值。

**清单 6.5：** `where_to_put_data_and_information_l_flexible_threshold.py`

```python
# get CMC as a parameter (also on information level)
cmc = data_to_information.get_cmc(
    data,
    gradient_threshold=-20,  # set threshold here
    show_info=False
)
```

通过调整新引入的参数 `gradient_threshold`，我们最终得到了图 6.3 所示的结果。显然，现在数值确定的 CMC 与表面张力-浓度图中拐点的位置更加吻合。

## 6.3 仅仅一个数据点...

当然，有人可能会认为，图 6.3 左下角（标题为 Polysorbate80 的图）确定的 CMC 并不在我们科学理解中“应该”在的位置。然而，有一些——甚至可能是很好的——理由让我们保留当前提取的 CMC 值：

- 根据梯度提取 CMC 的算法完全按预期工作。此外，它并非*明显错误*，与通过视觉观察预期的数值可能存在的偏差，可能源于通过另一种方法（如图 5.6 中描述的交点选项）对数据进行数值分析。同样，这种更复杂的方法也会受到其他误差来源的影响。
- 另一种数据收集方法可能会得到更接近预期的 CMC。更准确地说，使用更紧密的“采样频率”，即更多的表面张力-浓度数据对，会使图表的曲线更加连续，从而赋予所应用的梯度和 CMC 选择方法更高的有效性。
- 我们需要记住，我们的数据也受到实验误差的影响。数据点越少，单个误差的影响就越突出。假设图 6.4 中用方形标记突出显示的数据点要么太低，要么太靠左（由于测量错误或样品制备问题），我们会发现确定的 CMC 可能并没有那么糟糕。

为了看看仅仅*一个*数据点在视觉上对提取 CMC 的表观正确性有多大影响，请参见图 6.4。

考虑到这一点，我们可以回到实验室重新进行测量，或者直接接受提取的 CMC 值。在当前情况下，我们将选择后者。

![](img/0abb1ac849e7c71d8681e7c99bb51867_117_0.png)

图 6.4：仅仅一个数据点带来的差异。有了这个额外的值（红色方块），由垂直线指示的获得的 CMC 值似乎偏差很大。没有这个点，确定的 CMC 似乎是一个很好的拟合。

## 6.4 从多个文件中收集*数据*和*信息*

从单个原始数据文件处理的视角放大来看，我们现在处于什么位置？从我们的实验原始数据开始，我们目前在 _data、_information 和 _parameters 文件夹中得到了同名的文件。为了使这些分散的数据和信息能够方便地通过常用程序（如 Microsoft® Excel®、Origin、⁴ tableau⁵ 等）进行绘图，我们需要合并它们各自的内容。你猜对了：是时候再次遍历这些文件，并将文件夹内容合并到单独的文件中了。

根据图 6.5 所示的原理收集 _data 文件夹的内容，如清单 6.6 所示。

![](img/0abb1ac849e7c71d8681e7c99bb51867_117_1.png)

图 6.5：collect_data Python 脚本的用途。数据文件夹中各个 csv 文件的内容被收集到一个汇总文件 _DATA.csv 中。

4 https://www.originlab.com/
5 https://www.tableau.com/

## 清单 6.6：collect_data.py

```python
# import for folder management
import os
# for data handling
import pandas as pd

# get current directory
current_dir = os.getcwd()

# specify folder to be looped
path_to_data = os.getcwd() + os.sep + "_data"

# loop folder
for _file in os.listdir(path_to_data):
    # info
    print(_file)
    # read file contents as pd.DataFrame
    _this_data = pd.read_csv(
        path_to_data + os.sep + _file
        )
    # add sample or ID information
    _this_data["id"] = _file

    # build overall DataFrame
    try:
        data = data.append(_this_data)
    except:
        data = _this_data

# save collected results to csv
data.to_csv(
    current_dir + os.sep + "_DATA.csv",
    index=False  # do not export index
    )
```

结果，我们得到了一个纯 csv 文件，可以轻松导入到几乎所有其他程序中进行进一步处理。由此获得的文件 _DATA.csv 的前几行如下所示：

```
concentration_g_l,surface_tension_mN_m,id
0.40949,43.73,Polysorbate20.csv
0.14797000000000002,43.73,Polysorbate20.csv
0.087851,43.73,Polysorbate20.csv
0.040554,46.13,Polysorbate20.csv
0.019972,49.4,Polysorbate20.csv
0.019441,51.4,Polysorbate20.csv
0.0089791,55.07,Polysorbate20.csv
0.4079,43.78,Polysorbate40.csv
0.14911,43.84,Polysorbate40.csv
0.08899299999999999,43.78,Polysorbate40.csv
0.03972,46.68,Polysorbate40.csv
0.019793,49.43,Polysorbate40.csv
0.0092199,53.69,Polysorbate40.csv
0.0027936,57.4,Polysorbate40.csv
0.40602,44.6,Polysorbate60.csv
0.14911,44.58,Polysorbate60.csv
0.08899299999999999,44.67,Polysorbate60.csv
0.052587,44.74,Polysorbate60.csv
0.043003,46.37,Polysorbate60.csv
```

该文件包含三列：浓度（单位 g L⁻¹）、表面张力（单位 mN m⁻¹）以及通过文件名指定的样品名称。简而言之：这几乎包含了根据特定请求或你想到的任何想法来比较*数据*所需的一切。

> 依赖于你的计算机操作系统提供的文件/文件夹结构，可以确保样品的*唯一*命名。在给定目录（例如 *raw_from_machine*）中保存两个同名的结果文件是不可能的。这带来了拥有*唯一标识符*的好处。

相应地，可以生成收集*信息*和*参数*的文件。因此，只需要在前面的脚本中增加一层循环。相应的代码如清单 6.7 所示。其中，读取 *_data*、*_information* 和 *_parameters* 文件夹中包含的各个文件的内容，将它们合并并保存到相应的文件 *_DATA.csv*、*_INFORMATION.csv* 和 *_PARAMETERS.csv* 中。为此，应用了双重 for 循环结构：

- 一个“外部”循环遍历文件夹，以及
- 一个“内部”循环遍历其中包含的各个文件。

**清单 6.7：collect_from_all_folders.py**

```python
# import for folder management
import os
# for data handling
import pandas as pd

# get current directory
current_dir = os.getcwd()

# specify folders to be looped
```

path_to_data = os.getcwd() + os.sep + "_data"
path_to_information = os.getcwd() + os.sep + "_information"
path_to_parameters = os.getcwd() + os.sep + "_parameters"

# 循环 #1 | “外层”循环
# 将文件夹和文件名“打包”在一起
for _folder, _target in zip(
        [path_to_data, path_to_information, path_to_parameters],
        ["_DATA.csv", "_INFORMATION.csv", "_PARAMETERS.csv"]
        ):
    # 信息
    print("正在将", _folder, "的内容合并到", _target)

    # 循环 #2 | “内层”循环
    # 遍历当前文件夹
    for _file in os.listdir(_folder):
        # 信息
        print("  -", _file)
        # 将文件内容读取为 pd.DataFrame
        _this_data = pd.read_csv(
            _folder + os.sep + _file
            )
        # 添加样本或ID信息
        _this_data["id"] = _file

        # 构建整体 DataFrame
        try:
            data = data.append(_this_data)
        except Exception as e:
            # 信息
            print(e)
            data = _this_data

    # 将收集的结果保存为 csv
    data.to_csv(
        current_dir + os.sep + _target,
        index=False  # 不导出索引
        )

    # 信息
    print("--> 已保存！\n")

    # 删除 "data" 变量
    del data

更进一步，我们也可以在清单 6.5 所述的处理流程结束时，通过 *collect_from_all_folders.py* 来运行这个*收集*步骤。除了目前展示的方法，我想介绍一种将代码作为函数运行的替代方案：我们使用 `os.system` 函数来运行脚本，如清单 6.8 所示。

**清单 6.8：** `run_collection_script.py`

```python
# import
import os

# 使用 Python 运行 "收集脚本"
os.system("python collect_from_all_folders.py")

# info
print("--> Done")
```

`os.system` 函数在子 shell 中执行命令。在这里，我们希望 Python 运行脚本 `collect_from_all_folders.py`。如前所述，你也可以定义一个函数来实现 `collect_from_all_folders.py` 的功能。运行现成的文件只是你工具箱中可以考虑的另一种选择。

## 6.5 更高级：使用 SQLite

除了上一节介绍的极简*组织化文件夹结构*方法，Python 自然还提供了另一种可能性：使用 *SQLite* 数据库。它不需要安装服务器，并且基于本地文件。此外，Python 和 SQLite 之间的接口是通过 SQL 完成的。

数据库的基本结构如下：在一个数据库中，通常有多个表。每个表都有一个预先定义好的结构，也就是说，其中的变量类型必须在数据库实际填充数据*之前*定义好。使用数据库通常包括以下步骤：⁶

- 创建数据库，
- 创建一个或多个表，
- 插入条目，
- 可选：修改条目，
- 选择条目进行检查。

在本书中，我们将依赖 `SQLAlchemy` 包来操作 SQLite 数据库：这是一个为 Python 开发者提供 SQL 全部功能和灵活性的工具包。⁷ 它提供了一套完整的、众所周知的企业级持久化模式，旨在实现高效和高性能的数据库访问，并适配于一种简单的语言 [1]。

继续阅读，你很快就会遇到 SQLAlchemy 中的*数据库抽象*概念。换句话说，这意味着一个数据库通信系统，它隐藏了数据存储和查询的大部分细节。SQLAlchemy 认为开发者必须愿意考虑数据的*关系*形式。⁸

简而言之：无论你使用的是 SQLite 还是任何其他托管的 SQL 数据库系统，通过使用 SQLAlchemy，与后者的接口感觉都会非常相似。

## 6.6 数据库创建

那么，让我们首先开始创建数据库。首先，我们需要定义一个 Engine，它负责管理与数据库的连接。Engine 通过整合一个数据库连接池和一个特定于数据库的方言层来实现这一点，该方言层将 SQL 表达式语言翻译成特定于数据库的 SQL。另一个需要熟悉的类是 MetaData。它收集描述数据库表和索引等的对象。为了建立 Engine 和 MetaData 之间的连接，我们需要将它们*绑定*。设置一个空的 SQLite 数据库就像清单 6.9 所示的那样简单。

**清单 6.9：** `create_sqlite.py`

```python
# module for handling SQLite
import sqlalchemy

# create connection to the on-disk database "surface_tension.db"
engine = sqlalchemy.create_engine(
            'sqlite:///surface_tension.db',
            echo=True
            )

# create bound metadata
metadata = sqlalchemy.MetaData(engine)
```

## 6.7 创建表

接下来，我们需要定义数据库中包含的表。从上一节中，我们已经知道它们应该包含哪些内容。简而言之，我们当前步骤的任务是将文件 _DATA.csv、_INFORMATION.csv 和 _PARAMETERS.csv 的内容转移到 SQLite 数据库中的相应表中。

> 转移上述 csv 文件的内容并不一定意味着这些文件必须存在。与其收集或重新读取这些文件，相关的数据、信息和参数可以直接插入到类似清单 6.7 的脚本中的数据库里。通过这种方法，你可以摆脱中间的“.csv 步骤”。为了清晰起见，本讨论中对此步骤进行了更详细的描述。

如清单 6.10 所示，我们创建一个名为 table_parameters 的第一个表，它有两列：样本标识号（为简单起见，我们使用样本的文件名）和提取的 CMC。此外，我们将样本名称指定为主键。

> 主键是（一个或多个）包含唯一标识表中每一行的值的列。主键必须包含唯一的值，并且不能为空。主键也可以由多个列构成。

在这里，我们使用样本名称作为主键。在我们的基本示例中，仅表面活性剂的名称就足以使其在表中唯一。如果你打算研究一种表面活性剂的多个批次，那么主键将由表面活性剂名称和批次号的组合给出。同时指定了表面活性剂类型和批次，测量就被唯一定义了。如果关注的是同一种表面活性剂批次的多个重复样本，则主键必须扩展，例如，添加一个从 1 开始的序号。在所进行实验的条件下，每个样本只能有一个 CMC。因此，表将包含与样本数量相同的行数。

接下来，我们创建保存数据和信息的表。根据 csv 文件中的结构，数据表将有三列：

- 样本名称，
- 浓度，
- 表面张力。

对于 table_information 表，我们将使用文件 _INFORMATION.csv 列结构的修改版本。我们不会使用原始的 parameter、value 和 id 列，而是构建一个重新格式化的表，其中样本名称作为行，parameter 列的条目作为新的列名，以及 value 列中的相应值。简而言之，_INFORMATION.csv 的内容被透视了（详见子节 2.3.5.1 中的示例）。概念草图如图 6.6 所示。

此外，我们将 table_information 的 id 列（即我们的样本名称）声明为 table_parameters 表的外键。表之间的层次结构如图 6.7 所示。

---
⁶ https://www.informatik-aktuell.de/betrieb/datenbanken/datenbanken-mit-python-und-SQLite.html
⁷ https://www.sqlalchemy.org/
⁸ 参见 http://aosabook.org/en/sqlalchemy.html

## 6.8 填充表格

显然，接下来要解决的问题是*如何将数据导入其中？*首先，我们需要读取相应的csv文件，然后通过合适的SQL INSERT语句将其写入SQLite数据库的对应表中。因此，我们借助SQLAlchemy定义包含所需值的INSERT语句。只有这样，我们才能执行该语句，即将其写入数据库。在此过程中，我们使用获取到的DataFrame的iterrows方法来遍历或循环所有行。该迭代器返回索引（整数）和行（pd.Series）。尽管之前没有特别说明，但我们已经使用过这种类型：pd.DataFrame的一列就是一个pd.Series。

**清单 6.12：** create_sqlite.py（续）

```python
# %% get and insert "PARAMETERS"

import pandas as pd

# read parameters file
parameters = pd.read_csv("_PARAMETERS.csv")

# loop rows:
for _idx, _row in parameters.iterrows():
    # info
    print(_row)

    # define insert statement into sqlalchemy.sql.schema.Table
    # named "table_parameters"
    insert_parameters = table_parameters.insert(values={
        "id"          : _row["id"],
        "cmc_g_l"     : _row["cmc_g_l"]
    })
    # execute insert statement
    insert_parameters.execute()
```

此时你可能感兴趣的下一个问题是：*我如何知道写入数据库的操作是否按预期成功了？*这是一个很好的问题，基本上有两个成功的迹象。首先，你的脚本不会报错，即没有错误和/或警告信息。其次，我们可以查看刚刚写入的SQLite数据库中*parameters*表（table_parameters）的内容。为了获取后者的表内容，我们使用pandas的read_sql_table函数，并按照清单6.13指定表名和连接。小菜一碟。

**清单 6.13：** create_sqlite.py（续）

```python
# check contents of "parameters" table via pandas
parameters_from_sqlite = pd.read_sql_table("parameters", engine)
# print table
print(parameters_from_sqlite)
```

控制台输出如下：

```
   cmc_g_l                                        id
0  0.087851              Polysorbate20.csv
1  0.088993              Polysorbate40.csv
2  0.052587              Polysorbate60.csv
3  0.040683              Polysorbate80.csv
4  0.054204              Polysorbate85.csv
```

有了这个基本理解，我们类似地将*data*和*information* csv文件（_DATA.csv 和 _INFORMATION.csv）的内容传输到SQLite数据库的相应表中。如清单6.14所示，与清单6.12相比，我们可以更简洁。我们不再显式指定将哪一行值映射到表的哪一列，而是直接使用values=_row将我们的*data*传输到*surface_tension.db*数据库的data表中。这里之所以可行，是因为原始csv文件和SQLite数据库表中使用了相同的列名。此外，我们使用*方法链*来传输我们的*information*。我们不是定义INSERT语句、将其存储到变量中然后执行它，而是一气呵成地定义并执行它。这样就不需要定义额外的变量。

> **方法链**是一种编程风格，它按顺序调用多个方法，每个方法对同一个对象执行一个操作并返回该对象。你直接的好处是减少了变量命名，并提高了代码的可读性。

**清单 6.14：** create_sqlite.py（续）

```python
# %% get and insert "DATA" and "INFORMATION"

# read data file
data = pd.read_csv("_DATA.csv")

# loop rows:
for _idx, _row in data.iterrows():
    # define insert statement
    insert_data = table_data.insert(values=_row)
    # execute insert statement
    insert_data.execute()

# read information file
information = pd.read_csv("_INFORMATION.csv")
# reshape read DataFrame
information = information.pivot(
    index="id",
    values="value",
    columns="parameter"
)
# use index column as "regular column"
information = information.reset_index(level=0)
# ensure datetime format
for _c in ["file processed on", "Measurement performed on"]:
    # convert to datetime
    information[_c] = pd.to_datetime(information[_c])
# rename columns to match names of "table_information" (sqlalchemy)
information.columns = [i.replace(" ", "_")
                       for i in information.columns]

# loop rows:
for _idx, _row in information.iterrows():
    # define and execute insert statement ("method chaining")
    table_information.insert(values=_row).execute()
```

## 6.9 关系型结构的优势

此时，你可能会——也应该——问自己：*从我们之前的三文件CSV结构转向新的三表SQLite结构，有什么好处？* 利用表之间的关系，我们现在可以轻松回答诸如*“请显示所有CMC值低于特定值的样品的实验数据”*之类的问题和请求。在代码清单6.15中，我们以0.08 g L⁻¹的CMC值作为示例阈值。因此，我们使用`sqlalchemy.sql`的`SELECT`函数，并指定我们希望从*data*表`table_data`中获取所有列，以及从*parameters*表`table_parameters`中获取`cmc_g_l`列。我们进一步通过`WHERE`子句指定，希望将后者的查询限制在具有相同`id`列且满足与阈值CMC值相关的实际搜索条件的案例中。

代码清单6.15：create_sqlite.py（续）

```python
# %% get selected data
#

# define query
query = sqlalchemy.sql.select([ # what do we want?
                                table_data,  # all columns
                                table_parameters.c.cmc_g_l  # CMC only
                            ]).where(
        sqlalchemy.sql.and_( # which conditions should apply?
            table_data.c.id == table_parameters.c.id,
            table_parameters.c.cmc_g_l <= 0.08,
        )
    )
```

有了这个查询，我们可以回到Python世界，通过pandas的`read_sql`函数执行查询，获得如代码清单6.16所示的DataFrame。这使得我们只需几行代码就能可视化结果。本示例展示了`matplotlib`和`seaborn`的联合使用。

> seaborn是一个基于matplotlib的Python数据可视化库。它提供了一个高级接口，用于创建美观且信息丰富的统计图形[6]。换句话说，它开箱即用就能正确处理很多事情。要入门，seaborn主页也提供了丰富的有用示例画廊。⁹

代码清单6.16：create_sqlite.py（续）

```python
# get DataFrame corresponding to query
query_results = pd.read_sql(query, engine)

# show
print(query_results)
# concentration_g_l  surface_tension_mN_m id cmc_g_l
# 0 0.004732 56.57  Polysorbate60.csv  0.052587
# 1 0.004732 56.57  Polysorbate60.csv  0.052587
# 2 0.004732 56.57  Polysorbate60.csv  0.052587
# 3 0.004732 56.57  Polysorbate60.csv  0.052587
# 4 0.004732 56.57  Polysorbate60.csv  0.052587
# .. ... ... ... ...

# another plotting module
import seaborn as sns
import matplotlib.pyplot as plt

# plot
sns.lineplot(
    x="concentration_g_l",
    y="surface_tension_mN_m",
    hue="id",
    palette="Paired",
    data=query_results,
    marker="o"
    )

# set labels
plt.xlabel("Concentration / [g/l]")
plt.ylabel("Surface tension / [mN/m]")
# get axes
ax = plt.gca()
# set axes scaling
ax.set_xscale("log")

# add vertical guide to the eye at each distinct CMCs
for _cmc in query_results.cmc_g_l.unique():
    ax.axvline(
        _cmc,
        color="black",
        linestyle="--",
        linewidth=0.5,
        alpha=0.3  # opacity
        )

# save
plt.savefig(
    "selected_sns_plot.png",
    bbox_inches="tight",
    dpi=300
    )
```

生成的图形（例如可用于演示文稿）如图6.8所示。

![](img/0abb1ac849e7c71d8681e7c99bb51867_131_0.png)

类似地，我们也可以基于某些*信息*标准来选择和显示我们的实验*数据*。代码清单6.17展示了按操作员选择*数据*。其中，我们首先使用表`table_data`、`table_information`和`table_parameters`的`join`方法。同样在这一步，我们利用了之前定义的表间关系。

代码清单6.17：create_sqlite.py（续）

```python
# %% join data and information

# build join
j = table_data.join(table_parameters).join(table_information)

# build query to select specific columns from joined tables
query = sqlalchemy.sql.select([
         table_data,  # all columns from table "data"
         table_information.c.Operator  # "value" column from
                                     # "information"
     ]).select_from(j)

# get corresponding DataFrame
query_results = pd.read_sql(query, engine)
# show
print(query_results)

# plot
sns.lineplot(
    data=query_results,
    x="concentration_g_l",
    y="surface_tension_mN_m",
    hue="Operator",  # color by operator
    style="id",  # unique linestyle for each sample
    palette="Paired",
    markers=True,
    units="id",  # what is an "individual" plot
    estimator=None,  # no aggregation as mean, etc.
    )

# set labels
plt.xlabel("Concentration / [g/l]")
plt.ylabel("Surface tension / [mN/m]")

# get axes
ax = plt.gca()
# set axes scaling
ax.set_xscale("log")

# save
plt.savefig(
    "data_by_operator_sns_plot.png",
    bbox_inches="tight",
    dpi=300
    )
```

绘制查询结果提供了执行测量的操作员概览，如图6.9所示。总而言之，我们现在能够在*数据*、*信息*和*参数*这些层级之间无缝导航。这将对你可能对示例数据集提出的许多问题有所帮助。当然，如果涉及的是*你的*数据，这将变得更加有趣。

## 6.10 总结

本章介绍了在不同复杂度层级上存储*数据*、*信息*和派生*参数*的方法：

- 有组织的文件夹结构，以及
- SQLite数据库。

![](img/0abb1ac849e7c71d8681e7c99bb51867_133_0.png)

图6.9：实验表面张力等温线（*数据*层级）按操作员（*信息*层级）高亮显示。所有数据集均已显示，并按操作员进行颜色编码。此外，测量值通过线型和标记进行个性化区分。

使用SQLAlchemy与本文介绍的SQLite数据库进行接口交互，同样可以连接到MySQL或PostgreSQL数据库——如果您的机构有这些数据库的话。在浏览实验原始数据文件后，通过考虑额外的关键字`gradient_threshold`，演示了针对某些文件中发现的参数提取困难，对迄今为止开发的模块`data_to_information`进行的调整。创建SQLite数据库`surface_tension.db`及其相关表`table_data`、`table_information`和`table_parameters`之后，将已收集的值写入此结构。

本章最后介绍了根据特定请求，跨这些层级访问和过滤*数据*、*信息*和派生*参数*以进行可视化。在这一步中，通过SQLAlchemy生成查询，并通过pandas的`read_sql`函数收集相应数据，从而利用了表之间的关系。

# 7 如何可视化数据和信息

![](img/0abb1ac849e7c71d8681e7c99bb51867_134_0.png)

一旦我们将实验结果存储在如第6章所述的有组织的文件夹结构、汇总文件或数据库中，我们就来到了一个全新领域的又一个起点：*数据可视化*。也称为*数据可视化*（如果你想在线搜索的话），关于在特定背景下什么是好的或坏的可视化，已经有无数书籍进行了论述。此外，你还会遇到*用数据讲故事*这个术语，我认为这个概念为理解此过程步骤的实际目标提供了很多见解。因此，我不会参与“宗教战争”，而只是提供一些我个人在日常工作中发现有益的经验教训：

- 结合你想回答的问题来审视你的数据。
- 对设计、统计学和计算机科学形成实用的熟悉度，因为它们的交叉点是现代数据可视化的基础。
- 使你的可视化关键信息易于理解——对你的受众和你自己都是如此。
- 不要让可视化超载。少即是多。
- 了解你的数据——并加以利用！

## 7.1 数据源和可视化选项

与前面的章节一样，我想介绍多种可视化我们迄今收集的*数据*、*信息*和*参数*的选项。它们再次展现出不同的用户友好度和复杂度。我们将看看以下选项：

- Python脚本 + `matplotlib`和/或`seaborn`包，以及
- 拖放解决方案和专用软件（如Microsoft® Power BI Desktop®、Tableau）。

在深入探讨可视化部分之前，我想先说明访问目前所有已收集数据的各种选项。我们可以使用三个独立csv文件的内容，也可以直接访问我们的SQLite数据库，如图7.1所示。

![](img/0abb1ac849e7c71d8681e7c99bb51867_135_0.png)

图7.1：数据源选项。我们可以从各个csv文件中提取*数据*、*信息*和*参数*，也可以从先前生成的SQLite数据库中提取，该数据库分别在这三个表中存储了这些内容。

为了清晰起见，并根据您实际用例的需求，我将展示这两种访问方式，以突出它们对我们可视化任务的有效性。最终，这取决于个人偏好和预期的数据总量。由于两种方式都具有一定的结构，因此从基于文件的方法过渡到数据库解决方案，可以在后续时间轻松实现。

通常，您不会对绘制*所有*可用数据感兴趣，而只会根据与回答您特定问题相关的标准选择特定数据。对于这一步，我将介绍两种主要依赖pandas或SQLAlchemy的方法，如图7.2所示。几乎可以肯定，您当前的问题将与明天出现的问题不同。

![](img/0abb1ac849e7c71d8681e7c99bb51867_135_1.png)

图7.2：数据选择选项：*数据*、*信息*和*参数*可以通过SQLAlchemy或pandas（或两者的组合）进行提炼。

对于绘图部分，也将介绍两种可能性（见图7.3）。一方面，seaborn提供了丰富的功能——前提是我们的DataFrame格式“正确”。另一方面，如果我们愿意投入额外时间编写更多代码行，可以使用matplotlib，其好处是灵活性更高。当然，我们也可以使用seaborn进行一些基础绘图，并借助matplotlib进行微调。¹

![](img/0abb1ac849e7c71d8681e7c99bb51867_136_0.png)

图7.4概述了可用的源、选择和绘图选项。在接下来的章节中，将为每种可用路径提供一个示例，以展示基本思路。当然，“最佳”组合可能取决于您的偏好和具体用例。

![](img/0abb1ac849e7c71d8681e7c99bb51867_136_1.png)

¹ 其他常用的绘图库有bokeh（参见 https://docs.bokeh.org）和plotly（参见 https://plotly.com）。

## 7.2 Python脚本 + matplotlib 和/或 seaborn

### 7.2.1 通过SQLAlchemy进行数据源获取和选择

为了获取我们的*数据*、*信息*和*参数*表，我们首先必须连接到我们的*surface_tension.db*数据库。与之前的代码片段一样，我们将使用MetaData对象来进一步了解我们的数据库——以防我们在之前的页面中忘记了。具体来说，我们定义一个Inspector来根据清单7.1获取表的名称。

**清单 7.1:** sqlalchemy_matplotlib_way.py

```
1  # module for handling sqlite
2  import sqlalchemy
3  
4  # create connection to on disk database "surface_tension.db"
5  engine = sqlalchemy.create_engine(
6              'sqlite:///surface_tension.db',
7              echo=True
8              )
9  
10 # create bound metadata
11 metadata = sqlalchemy.MetaData(engine)
12 # load all available table definitions from the database.
13 metadata.reflect()
14 
15 # define "inspector"
16 inspector = sqlalchemy.inspect(engine)
17 
18 # show available tables
19 for _table_name in inspector.get_table_names():
20     # show this table
21     print("  -", _table_name)
```

控制台输出如下：

```
_-data
_-information
_-parameters
```

为了进一步处理这些表，我们必须单独访问它们，并最终利用先前定义的关系（即它们之间的连接）将它们连接起来，如清单7.2所示。

**清单 7.2:** sqlalchemy_matplotlib_way.py (续)

```
34  # %% get tables
35  #
36
37  # access database tables
38  table_data = metadata.tables["data"]
39  table_information = metadata.tables["information"]
40  table_parameters = metadata.tables["parameters"]
41
42  # join results
43  join = table_data\n44          .join(table_parameters)\n45          .join(table_information)
```

接下来，我们根据*信息*层的标准，继续选择*数据*和提取的*参数*，如清单7.3所示。在我们的示例中：*在2022年1月28日中午12点之前测量了哪些数据和相关的临界胶束浓度（CMC）值？* 为了得到相关查询，我们从SELECT语句开始，利用先前定义的JOIN，并通过WHERE子句进一步提炼。在这个冗长的语句中，您可以将select_from和where之前的点视为分隔符。它们是方法链的标记。

运行清单7.3中显示的代码，通过注释/取消注释select_from和where方法引入的限制，来感受所应用的方法链。它使得以简洁的形式编写复杂查询成为可能。

**清单 7.3:** sqlalchemy_matplotlib_way.py (续)

```
37  # specify sqlalchemy query
38  from sqlalchemy.sql import select
39  import datetime
40
41  query = select([
42              table_data,  # get all data columns
43              table_parameters.c.cmc_g_l  # get CMC column
44              ])
45          .select_from(join)\n46          .where(
47              table_information.c.Measurement_performed_on\n48                  <= datetime.datetime(2022, 1, 28, 12, 0, 0)
49              )
```

为了准备绘图任务，我们再次依赖pandas的`read_sql`函数，根据清单7.4将查询结果获取为`DataFrame`。

**清单 7.4:** sqlalchemy_matplotlib_way.py (续)

```
51  # import for DataFrame handling
52  import pandas as pd
53  
54  # get data corresponding to query
55  data = pd.read_sql(query, engine)
56  # show
57  print(data)
58  
59  # === Console output: ===
60  #     concentration_g_l  surface_tension_mN_m id cmc_g_l
61  # 0  0.004732 56.57  Polysorbate60.csv  0.052587
62  # 1  0.008944 54.14  Polysorbate60.csv  0.052587
63  # 2  0.019793 49.89  Polysorbate60.csv  0.052587
64  # 3  0.030056 47.73  Polysorbate60.csv  0.052587
65  # 4  0.043003 46.37  Polysorbate60.csv  0.052587
66  # 5  0.052587 44.74  Polysorbate60.csv  0.052587
67  # 6  0.088993 44.67  Polysorbate60.csv  0.052587
68  # 7  0.149110 44.58  Polysorbate60.csv  0.052587
69  # 8  0.406020 44.60  Polysorbate60.csv  0.052587
70  # 9  0.004837 55.50  Polysorbate80.csv  0.040683
71  # 10 0.019440 48.00  Polysorbate80.csv  0.040683
72  # 11 0.025564 45.99  Polysorbate80.csv  0.040683
73  # 12 0.033768 45.81  Polysorbate80.csv  0.040683
74  # 13 0.040683 45.47  Polysorbate80.csv  0.040683
75  # 14 0.057990 45.52  Polysorbate80.csv  0.040683
76  # 15 0.086586 45.43  Polysorbate80.csv  0.040683
77  # 16 0.147310 45.56  Polysorbate80.csv  0.040683
78  # 17 0.402270 45.41  Polysorbate80.csv  0.040683
```

从这个`DataFrame`开始，我们可以按照7.2.3或7.2.4小节中概述的方式开始绘图。

### 7.2.2 通过pandas进行数据源获取和选择

收集和选择数据以回答特定问题也可以通过pandas实现，从先前定义的包含*数据*、*信息*和*参数*的“汇总”csv文件开始。在这个例子中，我们寻找的是CMC值和相应的*数据*，这些数据研究了最小数量的浓度点。这可以理解为整体测量的某种质量标准：只有当我们的测量点之间的浓度间距足够接近时，我们才能从实验*数据*中可靠地提取CMC值。在更高的抽象层面上，我们根据原始*数据*上的条件选择*数据*和*参数*。就*数据金字塔*而言，此特定问题不涉及*信息*层级。有趣的是，所需的类结构化查询语言（SQL）连接操作可以通过 pandas 的 merge 函数在 DataFrame 之间完全执行。最后，我们将进行绘图。同样，一段相应的伪代码可以采用清单 7.5 所示的形式。

**清单 7.5：pandas_seaborn_pseudocode.py**

```
1  # %% 1) 读取 csv 文件
2
3  # %% 2) 选择相关"数据"
4
5  # %% 3) 连接到"参数"
6
7  # %% 4) 可视化
```

在清单 7.6 所示的第一步中，我们将使用 `read_csv` 函数和 `groupby` 方法来选择*数据*。在此，我们将分析限制在至少收集了八个浓度-表面张力值对的样本。变量 *number_of_observations* 是一个 `pd.Series`，它通过对样本 id 进行分组、计算条目数量，最后通过 `iloc` 方法选择结果 DataFrame 的第一列而获得。这是 Python 中强大的方法链的另一个例子。感兴趣行的选择被称为*子集化*。在我们的示例中，条件通过 *number_of_observations* >= 8 指定。这返回一个包含 True 和 False 的 `pd.Series`。剩下的工作是将此条件放入 *number_of_observations* `pd.Series` 的方括号中，获取剩余的索引值，并将这些值转换为代表满足指定条件的样本名称的列表。

**清单 7.6：pandas_seaborn_way.py**

```
1  # %% 1) 读取 csv 文件
2
3  # 用于数据处理的导入
4  import pandas as pd
5
6  # 读取数据
7  data = pd.read_csv("_DATA.csv")
8  # 读取参数
9  parameters = pd.read_csv("_PARAMETERS.csv")
10
11
12  # %% 2) 选择相关"数据"
13
```

```python
# 定义选择标准：每个样本的观测数量
number_of_observations = data.groupby(by="id").count().iloc[:,0]

# 获取满足我们标准的样本名称 / "子集化"
target_samples = number_of_observations[
    number_of_observations >= 8
].index.to_list()

# 打印满足标准的样本名称
print("TARGET SAMPLES:")
for _s in target_samples:
    print("  -", _s)
```

有了这个目标样本列表，我们可以根据清单 7.7 精简我们感兴趣的*数据*并合并相应的*参数*。为此，我们使用 DataFrame `data` 的 `id` 列的 `isin` 方法来检查之前获得的"目标样本"列表。同样，此测试的结果是一个包含 True 和 False 值的 `pd.Series`。将这些值放入 `data` DataFrame 的方括号中，可以缩小其范围以进行进一步处理。

**清单 7.7：pandas_seaborn_way.py（续）**

```python
# %% 3) 连接到"参数"

# 将"数据"精简到相关部分
data = data[data["id"].isin(target_samples)]

# 将"数据"和"参数"合并为"选择"
selection = pd.merge(
    data,  # "左" DataFrame
    parameters,  # "右" DataFrame
    left_on="id",  # 左 df 上用于合并的 id
    right_on="id",  # 右 df 上用于合并的 id
    validate="many_to_one"  # 可选！
)
```

Python 通过 pandas 的 `merge` 函数被赋予了强大的数据合并能力。除了声明要合并的 DataFrame 作为左表和右表外，我们还可以通过可选的 `left_on` 和 `right_on` 关键字进一步指定合并所依据的列。也可以基于指定的左、右 DataFrame 的两列或多列进行合并。在当前化学物质的背景下，这种场景的一个典型例子是两个表，每个表都有一个名称列和一个批次列。通过指定一个列表而不是单个字符串，可以合并这些 DataFrame。在后面的代码示例中，另一个可选的关键字参数是 `validate`，用于检查表之间所需的关系类型。如果验证条件不满足，将触发 `MergeError`。

> 检查清单 7.7 中所示代码片段在省略 `left_on` 和 `right_on` 关键字以及使用 `validate` 关键字的其他选项之一时的行为：
- `one_to_one` 或 `1:1`：检查合并键在左、右数据集中是否唯一。
- `one_to_many` 或 `1:m`：检查合并键在左数据集中是否唯一。
- `many_to_one` 或 `m:1`：检查合并键在右数据集中是否唯一。
- `many_to_many` 或 `m:m`：允许，但不进行检查。

此阶段唯一剩下的事情是可视化根据前面步骤筛选的结果。此示例在 7.2.4 小节中继续，其中主要的绘图任务通过 seaborn 完成，而一些绘图设置则由 matplotlib 处理。

### 7.2.3 通过 matplotlib 绘图

在每个可视化任务开始时，回顾我们实际想要展示的内容是一个好主意。在最理想的情况下，我们只拥有为目标表示真正需要的数据（参见前面的 7.2.1 和 7.2.2 小节）。我们可以通过打印其列名（如清单 7.8 所示）或在控制台中输入 `data.columns`（一旦数据可用）来快速查看 DataFrame 的结构。

**清单 7.8：sqlalchemy_matplotlib_way.py（续）**

```
# %% 绘图
#
# 显示可用列
for _c in data.columns:
    print(_c)
```

控制台产生以下输出：

```
concentration_g_l
surface_tension_mN_m
id
cmc_g_l
```

重申一下：为了在某个时间点之前获得测量样本的概览，我们希望为每个样本绘制表面张力与浓度的关系图（对数刻度），并额外显示相应的 CMC 值。如本描述所示，绘图任务再次需要一些循环。然而，绘图库 matplotlib *单独*无法完成此任务。因此，我们必须依次提供与特定样本对应的表面张力和浓度*数据*以及 CMC *参数*。在这种情况下，DataFrame 的 `groupby` 方法可以提供帮助。简而言之，它根据我们的分组愿望将整个 DataFrame 切割成更小的 `pd.DataFrame`。在我们的示例中，我们显然希望按样本分组，即按 id 列分组，如清单 7.9 所示。

**清单 7.9：sqlalchemy_matplotlib_way.py（续）**

```python
# 导入基本绘图库
import matplotlib.pyplot as plt

# 按样本循环
for this_sample, this_sample_data in data.groupby(by="id"):
    # 信息
    print(this_sample)
    print(this_sample_data)
```

控制台产生以下输出：

```
Polysorbate60.csv
concentration_g_l_surface_tension_mN_m____________________id__cmc_g_l
0_____________0.004732____________________56.57_Polysorbate60.csv__0.052587
1_____________0.008944____________________54.14_Polysorbate60.csv__0.052587
2_____________0.019793____________________49.89_Polysorbate60.csv__0.052587
3_____________0.030056____________________47.73_Polysorbate60.csv__0.052587
...
```

经过这个分组步骤后，我们拥有了绘制与一个样本对应的结果所需的所有*数据*，这些数据包含在名为 `this_sample_data` 的 DataFrame 中。下一步要执行的是绘制实验数据和提取的 CMC。完成绘图的最后润色包括（除其他外）添加适当的标签和标题。

> > 如果您尝试自己执行此绘图过程，将上述方法重写为伪代码形式是一个有益的练习。

执行这些步骤的代码在清单 7.10 中给出，生成的可视化如图 7.5 所示。

**清单 7.10：sqlalchemy_matplotlib_way.py（续）**

```
96     # 绘制实验数据
97     plt.plot(
98         this_sample_data["concentration_g_l"],
99         this_sample_data["surface_tension_mN_m"],
100        marker="o",
101        label=this_sample,  # 图例条目
102        )
103
104    # cmc 指示线
105    plt.axvline(
106        this_sample_data["cmc_g_l"].to_list()[0],
107        color="black",
108        linewidth=0.5
109        )
110
111    # 设置轴缩放
112    plt.xscale("log")
113
114    # 添加图例（通过 plot 函数调用中的 "label=" 填充）
115    plt.legend()
116
117    # 图形"美化"
118    plt.xlabel("Concentration / [g/l]", size=14)
119    plt.ylabel("Surface tension / [mN/m]", size=14)
120    plt.title("Surface tension isotherms measured before {}".format(
121        datetime.datetime(2022, 1, 28, 12, 0, 0),
122        ),
123        size=20
124        )
125
126    # 保存
127    plt.savefig(
128        "sqlalchemy_matplotlib_way.png",
129        bbox_inches="tight", # 移除图形周围的额外空白
130        dpi=300  # 每英寸点数（图像质量）
131        )
```

### 7.2.4 通过 seaborn 绘图

正如本章引言中提到的，seaborn 绘图库允许可视化大型数据集——如果格式正确的话——只需几行代码。请记住，与使用 matplotlib 的可视化相比，通过 seaborn 绘图往往更慢。在本示例中，我们将并排绘制*数据*（即我们的表面张力等温线）和*参数*（即从原始数据中提取的 CMC 值）作为条形图。此可视化的基本设置通过 matplotlib 实现：我们定义一个绘图布局和整体大小，如清单 7.11 所示。

# 7 如何可视化数据和信息

![](img/0abb1ac849e7c71d8681e7c99bb51867_145_0.png)

图 7.5：根据条件（2022年1月28日12:00之前测量的表面张力等温线）在信息层筛选的表面张力等温线（数据）和相应的CMC值（参数）。

代码清单 7.11：pandas_seaborn_way.py（续）

```python
# %% 4) visualize

# import plotting library
import seaborn as sns
import matplotlib.pyplot as plt

# define 1 x 2 plot grid
fig, (ax1, ax2) = plt.subplots(1, 2)
# set figure size
fig.set_size_inches(8, 4)
```

为了执行实际的绘图任务，我们将获得的 `matplotlib.axes._subplots.AxesSubplot` 类型的变量 `ax1` 和 `ax2` 作为参数传递给 seaborn 绘图函数。相应的代码如代码清单 7.12 所示。

代码清单 7.12：pandas_seaborn_way.py（续）

```python
# barplot of CMCs ("parameter" level)
sns.barplot(
    data=selection,
    y="id",  # use "id" column value as y-axis --> horizontal bars
    x="cmc_g_l",
    palette="Blues",
    ax=ax1  # place plot in "left" space
)

# lineplot of surface tension isotherms ("data" level)
sns.lineplot(
    data=selection,
    x="concentration_g_l",
    y="surface_tension_mN_m",
    hue="id",  # color by "id" column value
    palette="Blues",
    marker="o",
    ax=ax2  # place plot in "right" space
)
```

同样，我们通过应用一些“修饰性”更改来结束可视化任务。我们将右侧表面张力等温线图的轴缩放设置为对数（因为这是表面化学领域的惯例），并添加一个有意义的标题。代码清单 7.13 的最后，将图形保存为图 7.6 所示的图像文件，并指定分辨率。

**代码清单 7.13：** pandas_seaborn_way.py（续）

```python
# set log scaling on x-axis
ax2.set_xscale("log")

# set labels
ax1.set_xlabel("CMC / [g/L]")
ax2.set_xlabel("Concentration / [g/L]")
ax2.set_ylabel("Surface Tension / [mN/m]")

# add common title
plt.suptitle("Surface Tension Isotherm data and CMC values for \nsamples measured at >= 8 concentrations")

# hide legend title
plt.legend(title=None)

# adjust suplot sizes to fit them the plot area
fig.tight_layout()

# save figure
fig.savefig(
    "pandas_seaborn_way.png",
    dpi=300
)
```

在浓度 >= 8 个点测量的样品的表面张力等温线数据和 CMC 值

![](img/0abb1ac849e7c71d8681e7c99bb51867_147_0.png)

图 7.6：根据 *数据* 层的条件筛选的 CMC 值（在 *参数* 层）和相应的表面张力等温线（在 *数据* 层）。仅显示了至少收集了八个表面张力-浓度数据对的表面张力等温线。请注意，此处未考虑 *信息*（即 *元数据*）。

在图 7.6 中，使用水平条形图来可视化与样品对应的 CMC 值。有些人主张使用水平条形图而非垂直条形图。最重要的是，读取刻度标签更容易。无需转动头部、打印件或显示屏。

> 使用 `seaborn.barplot` 函数的 `x` 和 `y` 关键字参数和/或 `orient` 关键字参数，构建与图 7.6 对应的垂直条形图（在控制台中输入 `sns.barplot?` 查看此函数的文档）。

## 7.3 专用可视化软件

另一种用于展示结果——特别是用于探索性目的——的可视化方法是交互式数据可视化。这意味着你需要能够几乎即时地“切片和切块”你的 *数据*，以便随时测试你的假设。在这方面，至少有两个出色的软件解决方案：*Tableau*² 和 *Microsoft® Power BI Desktop®*，³ 但肯定还有更多替代的 *商业智能* 程序，其中一些甚至是免费的。

接下来，我将展示如何使用我们目前创建的 SQLite 数据库和一个额外的数据源在 *Microsoft® Power BI Desktop®* 中进行操作的基础知识。这个工具是免费的，并且作为 *Microsoft® Office®* 用户，你很快就能掌握它的使用方法。

2 https://www.tableau.com/
3 https://powerbi.microsoft.com/de-de/

因为 *Microsoft® Power BI Desktop®* *可以*在很大程度上无需编码即可用于我们此处展示的目的（跨这些层可视化和筛选实验 *数据*、*信息* 和 *参数*），所以我将不包含前面章节中的伪代码部分，而只提供要执行的步骤列表：

- 连接到一个或多个额外的数据源，例如 *csv* 文件、*xlsx* 文件、SQLite 数据库等等，
- 创建和/或检查数据源之间的连接（如果存在），
- 选择和指定可视化图表，
- 如果更改这些数据源，则刷新底层收集的 *数据*、*信息* 和 *参数*。

### 7.3.1 通过 Microsoft® Power BI Desktop® 连接数据

首先，我们需要使我们的 SQLite 数据库对 *Microsoft® Power BI Desktop®* 可用。这可以通过 *开放数据库连接 (ODBC)* 实现，ODBC 是数据库管理系统的标准，如图 7.7 所示。如果你的机器上尚未安装，你需要从网上下载并安装一个 ODBC 驱动程序，作为 *Microsoft® Power BI Desktop®* 和 SQLite 数据库之间的翻译层（参见附录 F）。

![](img/0abb1ac849e7c71d8681e7c99bb51867_148_0.png)

一旦将连接器类型指定为 ODBC，我们将进行更精确的指定。作为数据源名称 (DSN)，我们从下拉菜单中选择在安装 ODBC 驱动程序时预先指定的名称（参见附录 F）。我们将 `database=<path>` 声明为连接字符串，其中 `<path>` 代表我们本地 SQLite 数据库的实际路径。最后，我们指定 DSN 和连接字符串的 ODBC 配置可能如图 7.8 所示。

![](img/0abb1ac849e7c71d8681e7c99bb51867_149_0.png)

图 7.8：指定 DSN 和连接字符串的 ODBC 配置，用于使 SQLite 数据库 *surface_tension.db* 对 *Microsoft® Power BI Desktop®* 可访问。

> 请注意，除了连接到 SQLite 数据库，*数据*、*信息* 和 *参数* 也可以从前面章节介绍的相应 csv 文件中获取。与 SQLite 数据库相比，单独连接到这些 csv 文件需要的指定较少，但关系必须在 *Microsoft® Power BI Desktop®* 中明确定义。

接下来，*Microsoft® Power BI Desktop®* 会打开一个对话框窗口，显示指定数据库中所有可用的表。在我们的示例中，我们找到了 *data*、*information* 和 *parameters* 表，如图 7.9 所示。在窗口的右侧，给出了所选表的预览，该表在左侧的表列表中通过较深的背景突出显示。在我们的示例中，内容足够小，可以在预览区域中显示整个表。有趣的是，*Microsoft® Power BI Desktop®* 识别出了之前在 SQLite 数据库中使用 SQLAlchemy 定义的 *data*、*information* 和 *parameters* 表之间的关系。这可以从所选表 `parameters` 的 `data` 和 `information` 列中看出，它们在图 7.9 所示的预览窗口中持有值 `Table`。展开这些表将根据上一章中指定的键将表“粘合”在一起。因为我们希望使用所有三个可用表的内容，所以我们勾选相应表名左侧的复选框并结束对话框

![](img/0abb1ac849e7c71d8681e7c99bb51867_150_0.png)

**图 7.9：** 选择 SQLite 数据库 *surface_tension.db* 中包含的表，以便在 *Microsoft® Power BI Desktop®* 中进一步使用。

通过窗口右下角的“加载”或“转换数据”按钮。

下一步，我们要确保表之间的关系与我们最初设想并在 Python 代码中指定的数据模型一致。

> 此步骤完全是多余的，仅作为另一层“有效性检查”。

要检查通过 `id` 列连接的 `data`、`information` 和 `parameters` 表之间的连接，我们导航到图 7.10 所示的“数据模型”视图，并转到右上角的“管理关系”按钮。在此步骤中，我们将表之间的连接设置为双向。这意味着在表 A 上设置筛选器也会在表 B 上设置筛选器，*反之亦然*。此外，我们隐藏了 `data` 和 `information` 表中的 `id` 列（通过划掉的眼睛符号表示）。这样做的好处是只在一个位置提供一组特定的信息。在我们的示例中，我们仅从 `parameters` 表中获取 `id` 信息。

接下来是下一个数据源：如前所述，为了示例，我们假设从一个——神秘的——外部来源获得了关于实验表征样品的额外信息。在现实中，这可能是你在项目过程中发现的某种历史数据集合，或者是来自另一个部门、从事不同重点工作的同事收集的数据。在我们的示例中，额外的数据源以 Microsoft® Excel® 文件的形式出现，其中包含

## 7.3.2 构建数据模型

对于这类场景，或多或少具有挑战性的部分在于将我们存储在SQLite数据库*surface_tension.db*中的*数据*映射到新引入的Microsoft® Excel®文件的内容。在本例中，我们将在*Polysorbate.xlsx*的内容中“重建”SQLite数据库的*id*列，以在目前不相关的表之间建立连接。具体来说，我们需要移除*Polysorbate.xlsx*中*Product*列的空格，并添加*.csv*后缀，以便根据图7.12匹配SQLite表*data*、*information*和*parameters*的*id*模式。

图7.10：在Microsoft® Power BI Desktop®中基于SQLite数据库*surface_tension.db*指定数据模型。表*data*、*information*和*parameters*之间用指向线段末端的三角形高亮显示的线条，代表通过各自的*id*列建立的双向连接。

列*Product*、CAS、⁴ *Molar Mass*和*Chemical Formula*。获取此Microsoft® Excel®文件的内容就像点击“获取数据”按钮、导航到目标文件并指定目标工作表一样简单。图7.11的对话框窗口与之前在图7.9中指定与SQLite数据库连接时出现的界面非常相似。这里同样在右侧提供了工作表内容的预览。

⁴ CAS登记号是由化学文摘社分配给公开科学文献中描述的每种化学物质的唯一数字标识符。

图7.11：从Microsoft® Excel®文件*Polysorbate.xlsx*中选择目标工作表，以在Microsoft® Power BI Desktop®中进一步使用。

图7.12：将*Polysorbate.xlsx*的Product列映射到SQLite数据库*surface_tension.db*的id列：移除数字前的空格并添加后缀.csv。

在Microsoft® Power BI Desktop®中，我们通过复制*Polysorbate.xlsx*的原始Product列，并根据图7.13使用其中可用的工具应用后续转换步骤来实现这一点。

为了完成包含SQLite和后续获得的Microsoft® Excel®文件数据的模型构建部分，我们将通过根据前述步骤生成的id列，将新获得的*information*映射到SQLite中已存在的*information*表。请注意，我们在Microsoft® Power Query®中将该表重命名为*information (extended)*。同样，对于*information*和*information (extended)*之间的关系，我们使用如图7.14所示的双向类型。

138 — 7 如何可视化数据和信息

图7.13：复制原始Product列以从中构建映射id列。消除空格可以通过替换值来实现。添加后缀则使用“转换”部分中的格式函数完成。

图7.14：使用双向1:1关系，通过派生的id列将information (extended)表连接到已存在的information表。

## 7.3.3 可视化

现在我们终于能够将数据掌握在手中，可以开始可视化部分了。为此，Microsoft® Power BI Desktop®提供了丰富的可视化效果。尽管其主要关注商业智能，但Microsoft® Power BI Desktop®在可视化自然科学数据方面也具有优势。特别有用的可视化效果包括：

- 折线图，
- 散点图，
- 柱状图，
- 切片器和
- 表格。

这些类型的可视化效果也在图7.15中使用。可视化的核心思想是为特定数据集或数据部分选择你心中想要的表示类型，例如表面张力等温线。要在Microsoft® Power BI Desktop®中实现这一点，我们从可用的可视化效果列表中选择折线图。这将在界面左侧的绘图区域引入某种空白表单。接下来，我们声明希望将数据表的表面张力值放在y轴上，数据表的浓度放在x轴上。这是通过拖放完成的。多么简单！在这个阶段，你会得到一条相当不稳定的锯齿形曲线（此中间步骤未在图7.15中显示）。这时，Microsoft® Power BI Desktop®最初的商业焦点就显现出来了：如果未进一步指定，它将默认计算总和值。为了达到我们的目标，我们需要通过将Sample列设置为“图例”（同样通过拖放）来解开这条累积曲线。类似地，我们也可以使用CAS或id列。对于其他可用的可视化效果，过程类似：决定你想展示什么，拖放相关列，并通过丰富的格式选项进行一些偏好调整——如果你熟悉Microsoft® Excel®，那就更好了。然后你就完成了。

> 从给定的*数据模型*设置此基本可视化的过程在此未详细描述。然而，这应作为进一步在线搜索的起点。

我们的可视化效果已准备就绪且闪闪发光，让我们继续探讨Microsoft® Power BI Desktop®在自然科学中的实际益处：*切片*和*刷新*。

尽管切片器出现在可视化效果列表中，但它们并不完全符合该类别——至少，根据我的拙见。是的，你可以将一列或多列拖放到切片器的字段中，但它并不真正服务于可视化的目的。顾名思义，它更像是根据指定的维度削减可视化数据。一个典型的用例是筛选与特定特征*参数*值相关的*数据*，即对应于某个CMC阈值的表面张力等温线。这是一个非常类似SQL的查询，无需编写一行代码，只需一些拖放操作。Microsoft® Power BI Desktop®的美妙之处在于，它能够回答这类问题，甚至无需编写一行代码（在本例中），并且能够通过图形用户界面（GUI）在*数据*、*信息*和*参数*层之间无缝导航，该界面可轻松调整以满足用户的特定需求。

Microsoft® Power BI Desktop®引入的第二个益处是*刷新*。假设你又收集了十个样品的实验原始数据，再次运行之前的Python脚本以提取*数据*和*信息*，获得了特征*参数*，并将所有内容存储到SQLite数据库*surface_tension.db*中。现在你想查看你的结果。⁵ 只需点击Microsoft® Power BI Desktop®界面顶部的“刷新”按钮，你所有的结果都将可供查看。你只对最新的样品感兴趣？只需设置一个合适的切片器筛选条件，例如按测量日期或分析日期，即可根据你的需求精简数据。与木工中*测量两次，切割一次*不同，在进行实验并通过Microsoft® Power BI Desktop®进行可视化时，是*测量一次，按需切片多次*。

⁵ 当然，查看原始数据不应仅在提取*参数*之后进行，而应在整个过程的早期进行，以便发现并应对测量或处理步骤中的潜在错误。

## 7.4 总结

本章介绍了多种数据源获取方式（文件结构和SQLite数据库）、为解决特定问题选择相关部分（通过pandas和SQLAlchemy）以及绘图（依赖matplotlib和/或seaborn）的选项。此外，还演示了通过商业智能解决方案Microsoft® Power BI Desktop®可视化实验*数据*、*信息*和*参数*。介绍了连接数据源和构建*数据模型*（表之间如何关联？）的基本步骤。

本章以SQLite数据库*surface_tension.db*和额外可用的Microsoft® Excel®文件*Polysorbate.xlsx*的*组合*内容的示例性总结可视化结束。连接这些数据源可以实现跨初始数据源边界以及*数据*、*信息*和*参数*层级的筛选。

# 8 响应对经验教训的总结

> 愚者和逝者从不改变他们的观点。
> 詹姆斯·罗素·洛厄尔，1871年

在大多数现实案例中，在规划、执行、分析、思考和交流实验的过程中，总会产生一些知识。根据项目的规模，整个过程可能需要数周、数月甚至数年。你从一开始没有、也不可能考虑到所有可能与你实验相关的方面，这是完全自然的。如果你从一开始就知道结果或结局，那么（实际上）进行实验的意义何在呢？

无论如何，我在这里想强调的是，即使*那个*分析——即你最初设想的分析——已经完成，你仍然拥有一个强大的机会，可以从不同的视角审视你的数据。继续深入挖掘吧。获得洞察力通常是一个高度迭代的过程。

## 8.1 采用另一种视角

如图8.1所示，从某个特定视角对研究课题持有明确的观点完全没有错。然而，如果别人的观点同样有力，仅仅因为它与你的观点不符就拒绝它，你可能会犯错。正如这幅无可否认具有启发性的草图所指出的，你考虑的视角越多，就越容易获得一个更普遍、更少个人偏见的观点。如果能与周围的人一起做这件事，往往会容易得多——也更有趣。在最理想的情况下，这应该在一个积极、目标导向且相互尊重的共同努力中发生。你们不一定要成为朋友，但关系应该足够稳固，能够实现思想的自由交流并相互质疑彼此的假设。

![](img/0abb1ac849e7c71d8681e7c99bb51867_157_0.png)

https://doi.org/10.1515/9783110788433-008

现在，从人回到数据：理想情况下，为了本书的简洁性，我们假设已经收集了*正确的*实验原始数据。这意味着无需对样本进行任何进一步的测量，并且我们能够从以下方面提取一些额外的*参数*：

- 仅从收集的*数据*中，例如最大值、最小值、峰值位置、起始点等，或
- 从*数据*和收集的*信息*中，例如在特定条件（如温度或湿度）下测量属性的平衡行为，或
- 从*数据*和目前缺失的*信息*中。

后一种情况显然是最具挑战性的。一个典型的例子是缺少与样品制备和测量时间相对应的温度和/或湿度信息。如果你幸运的话，你的实验室配备了定期记录温度和湿度的恒温器。如果你知道样品的存储、制备和测量的时间和地点，那就太好了：将恒温器数据映射到与样品相关的相应时间。此外，你应该考虑在下一组此类实验中立即记录温度和湿度信息。

## 8.2 从数据中提取和摄取额外参数

在接下来的几页中，我们将讨论这样一种情况：某个本应从我们的*数据*中获得的*参数*，由于某种原因没有被收集。这种洞察可能源于迄今为止进行的分析、与同事的交流或神启：任何来源都欢迎。在这里，我们将为每个研究的样品提取*可获得的最小表面张力*。就像临界胶束浓度（CMC）一样，它在某些应用中是一个相关的量。通常，表面活性剂的目的是在最低浓度下达到潜在的低表面张力，即低CMC，以最小化表面活性剂的使用量，从而降低相关成本和环境风险。

有了*数据*，事后仍然可以提取额外的*参数*。这里展示了一种通过Python和SQLAlchemy使用SQLite数据库向已有的*数据*和*信息*集合中添加额外*参数*的方法。最后，清单8.1给出了以下步骤的伪代码。

**清单 8.1:** add_new_parameter_pseudocode.py

```
# %% 1) 读取相关的现有SQLite数据库表
#

# %% 2) 提取“新参数”
#

# %% 3) 将修改后的“参数”表写回数据库
#

# %% 4) 可视化新发现
#
```

为方便起见，我们将使用SQLite数据库作为单一数据源，并从中提取数据和参数表。*新参数*的提取通过pandas完成，结果值将附加到参数表中。为了维护这些表之间的预期关系，此步骤通过SQLAlchemy执行。通过最终绘制调整后的表内容来检查是否成功。首先，我们需要像上一章一样建立与SQLite数据库的连接。再次强调，这在清单8.2中明确展示，因为我们没有定义一个返回引擎和元数据的函数。

> 如果你计划在多个场合使用这个“连接数据库”部分，定义一个返回引擎和元数据对象的适当函数可能对你有用。

**清单 8.2:** add_new_parameter.py

```
# %% 1) 读取相关的现有SQLite数据库表
#

# 用于处理SQLite的模块
import sqlalchemy
# 用于DataFrame处理
import pandas as pd
#

# SQLite文件名
file_sqlite = "surface_tension.db"
#

# 生成数据库连接
engine = sqlalchemy.create_engine(
    "sqlite:///" + file_sqlite,
    echo=True
)
#

# 创建绑定的元数据
metadata = sqlalchemy.MetaData(engine)
```

通过MetaData对象metadata的reflect方法从数据库加载所有可用的表定义。有关表和列的更多详细信息可以通过Inspector对象获得。在清单8.3中，我们使用检查器通过其方法get_table_names和get_columns分别回忆我们的表名和参数表中已包含的列。

**清单 8.3:** add_new_parameter.py (续)

```
# 从数据库加载所有可用的表定义。
metadata.reflect()

# 定义“检查器”
inspector = sqlalchemy.inspect(engine)

# 显示可用的表名
for _table_name in inspector.get_table_names():
    # 显示此表
    print("  -", _table_name)

#  - data
#  - information
#  - parameters

# 显示“parameters”表中的列
for _column in inspector.get_columns("parameters"):
    # 打印列名
    print("  #", _column["name"])

#  # cmc_g_l
#  # id
```

接下来，我们将从SQLite数据库中获取表。但需要注意的是，我们可以在两个不同的层次上访问它们。相应的代码如清单8.4所示。

使用pd.read_sql_table函数，以表名和连接作为参数，返回一个DataFrame。这可以用于我们在Python世界中的常规选择、转换和其他任务。

通过metadata.tables访问返回一个sqlalchemy.sql.schema.Table。此对象仅提供有关表相对于数据库中其他表的结构、关系和约束的信息。这里不涉及内容。

**清单 8.4:** add_new_parameter.py (续)

```
# 获取“data”作为pd.DataFrame
data = pd.read_sql_table("data", engine)
# 获取“parameters”作为pd.DataFrame
parameters = pd.read_sql_table("parameters", engine)

# 获取“parameters”和“data”作为sqlalchemy.Tables
table_parameters = metadata.tables["parameters"]
table_data = metadata.tables["data"]

# 根据“表访问”类型返回类型
print("data is of type", type(data))
# data is of type <class 'pandas.core.frame.DataFrame'>
print("table_data is of type", type(table_data))
# table_data is of type <class 'sqlalchemy.sql.schema.Table'>
```

现在我们手头有了*数据*，可以继续实际任务：从收集的实验数据中提取我们的*新参数*。要直观地了解我们将在每个样品中寻找什么，请参见图8.2。我们感兴趣的是表面张力的最小可达到值，该值*大于*各自的CMC。为简单起见，我们假设（并通过图形验证此假设）目标值等于根据图8.2对应于单个样品的整个子数据集中易于获得的表面张力最小值。

![](img/0abb1ac849e7c71d8681e7c99bb51867_161_0.png)

我们将再次遍历整个数据集，即使用groupby方法对每个样品执行分析。在此过程中，我们用适当的键值对填充一个初始为空的字典，其中键是样品名称，值是我们新提取的参数。与清单8.5不同，特征参数提取任务可能——而且很可能——比这个基本示例更复杂。尽管如此，对于更复杂的情况，概念保持不变。

**清单 8.5:** add_new_parameter.py (续)

```
# %% 2) 提取“新参数”
#

# 用于可视化检查的绘图库
```

import matplotlib.pyplot as plt

# 初始化一个字典，用于存放新参数“最小表面张力”
parameter_to_add = dict()

# 循环遍历样本
for _g, _data in data.groupby(by="id"):
    # 信息输出
    print(_g)

    # 获取最小表面张力值
    min_surf_tension_mN_m = _data[
        "surface_tension_mN_m"
    ].min()

    # 信息输出
    print(min_surf_tension_mN_m)

    # 将值添加到字典中
    parameter_to_add[_g] = min_surf_tension_mN_m

    # 绘图以进行合理性检查
    # 所有测量点
    plt.plot(
        _data["concentration_g_l"],
        _data["surface_tension_mN_m"],
        marker="o"
        )
    # 水平线（---> h）用于突出显示已识别的
    # 最小表面张力
    plt.axhline(
        min_surf_tension_mN_m,  # 水平线的 y 值
        color="red",
        alpha=0.5  # 不透明度
        )
    # 设置为对数刻度
    plt.xscale("log")
    # 添加标题
    plt.title(_g)

    # 图表美化
    plt.xlabel("浓度 / [g/l]", size=14)
    plt.ylabel("表面张力 / [mN/m]", size=14)

    # 保存（最后的）图表
    plt.savefig(
        "minimum_surface_tension_example.png",
        dpi=300
        )

# 显示图表
plt.show()

作为可视化 *Polysorbate85.csv* 样本所得*最小表面张力*的一个示例，请参见图 8.3。

![](img/0abb1ac849e7c71d8681e7c99bb51867_163_0.png)

**图 8.3：** 为 *Polysorbate85.csv* 样本收集的新参数*最小表面张力*，由一条水平线标示。

## 8.3 扩展现有的数据库表 table_parameters

接下来，我们必须将这些新获得的参数值引入我们已有的数据库表 `parameters` 中。图 8.4 给出了一个示意图。仔细观察，需要执行两个连续的步骤。首先，我们必须为新参数腾出一些空间，即在现有表中追加一个新列，同时保持其他所有内容不变，特别是关系和约束。其次，我们需要适当地“归类”我们的新数据，即我们需要确保新的参数值被适当地映射到现有条目。因此，我们使用 `dict` 而不是 `list` 来存储我们新生成的参数。

为了将所需的更改导入我们的 SQLite 数据库，我们使用了 SQLAlchemy 库的一个扩展：sqlalchemy-migrate。¹ 这个包扩展了 SQLAlchemy，使其具有*数据库变更集处理*功能。另一个可选的迁移工具是 alembic。² 如清单 8.6 所示导入此模块后，我们可以使用我们表 `table_parameters` 的 `create_column` 方法来定义（或追加）一个新列。其中，要追加的列可以定义约束、主键和外键条件。请注意，这些更改在数据库中是*立即生效*的。第二次运行代码将因列名的预期重复而触发 OperationalError。

1 https://pypi.org/project/sqlalchemy-migrate/
2 https://pypi.org/project/alembic/

![](img/0abb1ac849e7c71d8681e7c99bb51867_164_0.png)

**图 8.4：** 与各个样本对应的提取参数存储在现有表 `parameters` 的一个附加列中。在此过程中，第一步是创建所需的空间。

**清单 8.6：** add_new_parameter.py（续）

```python
# %% 3) 将修改后的“参数”表写回数据库
#

# 用于修改表的模块
import migrate.changeset

# 向现有表“追加”新列
table_parameters.create_column(
    sqlalchemy.Column(
        'minimum_surface_tension_mN_m',
        sqlalchemy.Float
    )
)
```

> 如果你希望多次运行代码，请通过异常处理为前面提到的 OperationalError 找到解决方法：将列创建代码放在 try-except 块中。

## 8.4 写入扩展后的表 table_parameters

一旦为存储新的参数值创建了适当的空间，剩下的唯一工作就是将实际值写入数据库。由于条目已经部分存在，我们只需要更新一个现有条目，这在结构化查询语言（SQL）领域被称为 UPDATE。在此上下文中，一个条目是数据库中的一行。在创建新列后，它立即是空的。我们的更新任务是将这个缺失的值写入数据库的适当位置。这意味着我们将 `parameter_to_add` 字典的值写入表中新定义的 `minimum_surface_tension_mN_m` 列，其中字典的键等于表中 id 列的条目。这在清单 8.7 中表述得更清晰简洁：

**清单 8.7：** add_new_parameter.py（续）

```python
# 更新值
for key, value in parameter_to_add.items():
    # 信息输出
    print("正在为", key, "插入", value)
    # 更新表
    table_parameters.update().where(
        table_parameters.c.id == key  # 在特定行
    ).execute(
        minimum_surface_tension_mN_m=value  # 设置值
    )
```

同样，我们将通过可视化一些*数据*和*参数*来结束我们的新参数导入任务。为了利用表 `table_data` 和 `table_parameters` 之间定义的关系，我们按照清单 8.8 应用第一个表的 join 方法。请注意，结果变量的类型是 Join。

**清单 8.8：** add_new_parameter.py（续）

```python
# 根据声明的键连接“data”和“parameters”表
join = table_data.join(table_parameters)
```

为了定义我们类型为 Select 的变量查询，我们使用 SQL-Alchemy 的 SELECT 函数，指定我们希望获取的列，并将先前定义的 join 作为 select_from 方法的参数。在此示例中，我们使用 `table_data` 的所有列以及 `table_parameters` 的 `minimum_surface_tension_mN_m` 和 `cmc_g_l` 列。如清单 8.9 所示，可以通过 SELECT 语句中的列表选择列。最后，查询再次通过 pandas 的 read_sql 函数具体化，使用定义的查询和通过 engine 变量的连接作为参数。

**清单 8.9：** add_new_parameter.py（续）

```python
# 选择
query = sqlalchemy.sql.select([
    table_data,  # 使用“data”表的所有列
    table_parameters.c.minimum_surface_tension_mN_m,
    table_parameters.c.cmc_g_l  # 选择 CMC 列
]).select_from(
    join  # 使用连接后的表作为选择的“池”
)

# 获取与查询对应的 DataFrame
query_data = pd.read_sql(query, engine)
```

在 sqlalchemy.sql.schema.Table 类型的对象中，可通过 c 和 columns 属性访问列。尝试使用任一变体或它们的组合。在前面的代码片段中，table_parameters 和 table_data 是此类型的变量。

为了在*数据*和*参数*两个层面上可视化结果，我们结合使用 seaborn 库和 matplotlib。在这里，我们想创建一个包含两个子图的总图：一个是新引入的参数*最小表面张力*与 CMC 的散点图，另一个是相应的表面张力等温线。根据清单 8.10，两个图都通过 id 列进行颜色编码，该列用作绘图函数的 hue 键的值。

**清单 8.10：** add_new_parameter.py（续）

```python
import matplotlib.pyplot as plt
import seaborn as sns

# 定义 2x1 的绘图布局
fig, (ax1, ax2) = plt.subplots(1, 2)

# 定义要使用的调色板
# 参见 https://seaborn.pydata.org/tutorial/color_palettes.html
palette = "Paired"

# 最小表面张力与 CMC 的散点图
sns.scatterplot(
    data=query_data,
    x="cmc_g_l",
    y="minimum_surface_tension_mN_m",
    hue="id",  # 按 id 设置颜色
    palette=palette,
    ax=ax1,
    legend=None
)

# 相应表面张力等温线的线图
sns.lineplot(
    data=query_data,
    x="concentration_g_l",
    y="surface_tension_mN_m",
```

## 8.5 总结

本章介绍了将*数据处理与分析*视为迭代过程的概念及其必要性。我们应当理解从不同视角审视已收集的*数据*、*信息*和*参数*所带来的洞见。为此，本章演示了如何从现有*数据*中提取额外的*参数*。作为下一步，我们展示了如何通过SQLAlchemy扩展现有的SQLite数据库表，包括分配新列并将新提取的参数`minimum_surface_tension_mN_m`写入其中。

本章最后通过可视化修改后的SQLite数据库*surface_tension.db*的部分内容，来验证所做的更改并利用新引入的参数。

![](img/0abb1ac849e7c71d8681e7c99bb51867_168_0.png)

图8.5：左图：使用seaborn绘制的最低表面张力与CMC（*参数层级*）的散点图。右图：使用seaborn绘制的对应表面张力等温线（*数据层级*）。

# 9 未来展望

![](img/0abb1ac849e7c71d8681e7c99bb51867_169_0.png)

那么，你是否仍然致力于根据先前介绍的*数据金字塔*达到*知识*甚至*智慧*的层级？通过构建我们的*数据*和*信息*结构，我们确保数据符合FAIR原则[7]。FAIR数据管理与数据治理指导原则旨在提供指南，以提高数字资产的可发现性、可访问性、互操作性和可重用性。¹ 遵循这些指南对人类操作员和机器处理都特别有益。后者（机器处理）通常依赖于数据集中定义良好的结构（复杂机器学习方法除外）以达到最佳性能。FAIR原则的核心是：

可发现性：首要任务是我们需要找到数据以使用和重用。当作为人类的你很容易找到数据和元数据时，计算机很可能也是如此。

可访问性：找到数据后，你需要访问它。这可能包括身份验证和授权，具体取决于你所在组织的策略。

互操作性：通常，需要与其他数据进行集成。此外，数据需要与用于分析、存储和处理的应用程序或工作流程互操作。

可重用性：数据管理的最高准则和最终目标。*数据*和*信息*的适当组合，理想情况下允许根据各种方面（针对相应用例采用）从手头的数据中查询并解决各种问题。

牢记FAIR指南，我们至少有机会向数据金字塔的上层——*知识*和*智慧*——迈进：存在多种类型的分析，每种都与数据科学这一庞大领域所普及的技术相关。按复杂性递增排序，这些分析包括

¹ https://www.go-fair.org/fair-principles/

https://doi.org/10.1515/9783110788433-009

- 描述性分析，
- 探索性分析，
- 推断性分析，
- 预测性分析和
- 因果分析。

在自然科学领域，我们通常最常涉及并感兴趣的是后两种分析类型或阶段：预测性和因果性。我们想知道，如果我们转动隐喻的“旋钮”（预测性分析），系统会如何表现，并且在最理想的情况下，我们有时间（和资金）去探究*为什么*会出现这种行为（因果性分析）。

### 9.1 线性模型

建模变量之间关系的第一步是线性建模。尽管简单，线性模型却经常被使用。正是其简单性使得能够推导出清晰易懂的因果模式，例如，假设其他条件不变，如果物质A的浓度增加，反应产率会增加一定量。如果我们仔细观察图7.15底部行中间的图表，可以观察到临界胶束浓度（CMC）与表面活性剂摩尔质量之间存在这种关系。正如该可视化所示，较高的摩尔质量伴随着较低的CMC。从物理化学的角度来看，这也是合理的。本简约数据库中描述的结构相关的表面活性剂分子，随着摩尔质量的增加，其聚集倾向增强。这对应于较低的CMC值。换句话说：在给定浓度下，分子量较高的表面活性剂更容易聚集。请注意，在此场景中，“其他条件不变”的条件也指表面活性剂的结构类型。当然，在广阔的洗涤剂世界中，存在分子量较低的分子，其CMC值远低于所呈现的聚山梨酯。

在此阶段，至关重要的是不要盲目依赖模型的结果，而应考虑你的领域知识。或许，你可以提出一个更复杂的模型，不仅考虑分子量，还考虑表面活性剂的其他区分特征。除了你的想象力和实验获得结果的现实性之外，基本上没有限制。也许，在你的模型中引入一两个额外的可量化*参数*，可以更好地用你的模型描述实验结果。基于这个想法，我们从线性回归转向其更通用的类似方法，*多元线性回归*。其思想是基于两个或多个变量来预测一个值。Python包`scikit-learn`有助于解决此类问题。² 我不会深入探讨

² https://scikit-learn.org

这个库的细节，因为通过快速在线搜索可以找到许多有用的资源。

总而言之，对于像所描述的线性模型这样简单的模型，模型复杂度的选择也至关重要。众所周知的*偏差-方差权衡*描述了*欠拟合*和*过拟合*之间的冲突。我想举一个例子来强调关键思想：假设你被要求预测你朋友圈中一个随机成年人的身高。你的答案是什么？

最大偏差答案：如果你没有任何进一步的信息，你最好的猜测是平均值，比如1.75米。

偏差较小，方差较大：你得到进一步信息，该人是女性。据此，你可以扩展模型以获得两个不同的预测值，一个用于你的男性朋友，一个用于女性朋友。在我们的例子中，这将导致预测身高为1.67米，比方说。

偏差更小，方差更大：你进一步得到信息，该人的体重为55公斤。考虑此信息，可以使用性别和体重作为变量从模型中获得预测。在我们的例子中，这将导致体型预测值降低至1.64米，比方说。

无偏差：你得到信息，该随机人物是朱莉娅。你知道她的身高是1.70米，所以这就是你会预测的值。

显然，这不再是“预测”，而只是*从列表中读取单个值*。在实践中，确定何时停止添加越来越多的*参数*是一项具有挑战性的任务，需要领域知识和统计知识。

然而，有一些优秀的软件工具可以帮助构建多元线性回归模型，包括但不限于：

- MODDE®, ³
- MATLAB® 和⁴
- 前面提到的Python scikit-learn库。

除了线性回归模型，还有大量且不断增长的额外复杂方法，例如*神经网络*或其他*机器学习*技术，适用于分析——最好是——较大的数据集。由于本书仅旨在作为进一步活动的起点，我将把这部分内容留给专门文献[4]。

### 9.2 因果分析

在自然科学领域，一条常被忽视的分析途径可能是*形式化因果分析*，其目的是得出因果关系

> ³ https://www.sartorius.com/en/products/process-analytical-technology/data-analytics-software/support/knowledge-base/modde-regression-coefficients-used-equation-excel-550614
> ⁴ https://www.mathworks.com/help/stats/linearmodel.html

在可观测变量、可调变量与结果之间。这一点触及了科学方法的本质，因此让我举一个例子。

通常，自然科学家相较于社会科学等领域的同行处于非常有利的地位。如果我们对某种*因果关系*感兴趣，可以设计实验，改变假设的因果关系，并测量其对特定响应变量的影响。在简单的实验设置中，我们可能关注温度对特定纯液体粘度的影响，如图9.1所示。

![](img/0abb1ac849e7c71d8681e7c99bb51867_172_0.png)

让我们更进一步。假设我们将这种液体用作一个明确模型系统中的催化剂。为了确定整个系统的性能，我们通过实验获取一个性能参数来量化结果。怀疑影响该参数的变量包括实验温度、pH值和粘度。在一个基础模型中，我们进一步假设实验温度直接影响实验测定的性能值和粘度（就像前面的基础示例一样）。此外，我们假设粘度对观测到的性能值也有一定影响。对于在座的化学家和材料科学家来说，这种性能变化可能是由于粘度变化伴随的反应分子迁移率增加或降低所致。因此，图9.2所示的示意图作为我们待检验假设的图形模型。其中，从一个属性指向另一个属性的箭头表示*影响*，例如，温度影响粘度。

## 9.3 dowhy?

基于这些基本考虑，我们为系统性因果分析奠定了基础。在此，我将通过*dowhy*包（读作*do why?*）[5].<sup>5</sup> 来展示这种方法。它旨在通过一个易于访问的*四步接口*，激发非机器学习领域专家，即众所周知的*实践者*的因果思维和分析。脚注中引用的网站提供了更多详细信息，此处不作赘述。进行因果推断分析的四个步骤是：

<sup>5</sup> https://microsoft.github.io/dowhy

![](img/0abb1ac849e7c71d8681e7c99bb51867_173_0.png)

图9.2：表示实验参数与结果之间关系假设的因果图。就因果分析而言，*性能*被视为*结果*，*粘度*被视为*处理*，*温度*被视为影响粘度和性能的*共同原因*。接下来要回答的问题是，在考虑所有可用数据的情况下，粘度（*处理*）是否对观测到的性能值（*结果*）具有因果效应。

1.  使用假设对因果推断问题进行建模，即开发一个待检验的假设，
2.  在这些假设下确定因果效应的表达式，即*因果估计量*，
3.  使用统计方法（如匹配或工具变量）估计该表达式，最后
4.  使用各种稳健性检查验证估计的有效性。

总结一下：我们首先基于一个假设构建模型，该模型必须通过*图*（见图9.2）进行可视化。然后，我们使用dowhy包提供的严谨方法来检查我们的实验*数据*是否符合所概述的模型。

> > 通常，*数据*并非*拟合*到模型，而是调整或“调优”模型参数以使其与收集到的*数据*所代表的实验结果一致或“拟合”。

如果模型经受住了考验，这是一个好迹象。如果没有，则构建另一个假设，并再次运行拟合和检查步骤。这里的*拟合*更应理解为*一致*。在下面的示例中，通过dowhy生成了一组合成数据，并通过描述的四步方法进行分析。数据生成过程和结果的基本可视化见代码清单9.1。此代码片段的核心部分是使用`xy_dataset`函数生成人工数据集。在现实场景中，我们当然会使用实验测定的特征和观测参数。这里，我们使用20个样本点，这在许多用例中被认为是一个现实的数字。

### 代码清单9.1: causal_analysis_example.py

```
# based on
# https://microsoft.github.io/dowhy/example_notebooks/tutorial-causal
# inference-machinelearning-using-dowhy-econml.html
# https://microsoft.github.io/dowhy/example_notebooks/dowhy_confounder
# _example.html?highlight=slope

# imports
import matplotlib.pyplot as plt
# import two modules from "dowhy" in one line
import dowhy.datasets, dowhy.plotter
import seaborn as sns

# set treatment (viscosity) as causal for the outcome (performance)
effect = True

# build sample data set
data_dict = dowhy.datasets.xy_dataset(
    20,  # number of samples
    effect=effect,
    num_common_causes=1,
    is_linear=False,
    sd_error=0.75
    )

# get DataFrame
df = data_dict['df']
# rename columns to match the envisioned example
df.columns = ["Viscosity", "Performance", "Temperature", "pH"]
# tune values
df["Temperature"] += 20
df["Performance"] += 75
# show info / DataFrame structure
print(df.head())

# specify "outcome", "treatment" and "cause"; these are the terms
# used in causal analysis
outcome = "Performance"
treatment = "Viscosity"
# one cause
common_causes = "Temperature"
# # two causes
# common_causes = ["Temperature", "pH"]

# plot sample data via (dowhy built-in) function
dowhy.plotter.plot_treatment_outcome(
    df[treatment],
    df[outcome],
    df["pH"]
    )
# show plot
plt.show()
```

```
# make custom "plot_treatment_outcome"-like plot
x = "pH"  # use "pH" as variable on the x axis
for _c in [treatment, outcome]:
    plt.scatter(
        df[x],
        df[_c],
        label=_c
        )
# plot cosmetics
plt.xlabel(x)
plt.ylabel("\n".join([treatment, outcome]))
plt.legend(frameon=False, fontsize=12)
# save custom plot
plt.savefig(
    "modified_plotter_type.png",
    dpi=300,
    bbox_inches="tight"
    )
# show
plt.show()

# pairplot to show variable dependecies
sns.pairplot(
    df,
    height=3.5,
    corner=True,  # don't add axes to the upper triangle
    diag_kind="hist"
    )

# save pairplot
plt.savefig(
    "df_pairplot.png",
    dpi=300
    )
```

前面代码的其余部分致力于将示例调整为更符合自然科学类型的问题，并将温度和性能变量的值移动到更合理的范围。在所选示例中，我们想要确定粘度对性能的因果效应（该效应存在是因为我们设定它存在）。尽管如此，对获得的数据集进行可视化是处理*数据*的有用第一步。因此，我们可以使用dowhy.plotter的plot_treatment_outcome函数，它完全按照其名称所示执行。然而，该函数在标签命名、图例条目或进一步参数方面不允许进一步自定义。因此，使用matplotlib生成一个改编的plot_treatment_outcome类图，如图9.3所示。此外，我们使用seaborn的pairplot函数来获得数据的总体视图，如图9.4所示。

![](img/0abb1ac849e7c71d8681e7c99bb51867_176_0.png)

图9.3：为突出显示生成的人工数据集中假设的结果（性能）和处理（粘度）相对于第三个参数（pH）的行为而自定义的plot_treatment_outcome类图。此可视化旨在提供可用数据集的概览。

![](img/0abb1ac849e7c71d8681e7c99bb51867_176_1.png)

图9.4：通过seaborn的pairplot函数可视化的生成数据集。接下来，将使用dowhy包提供的因果分析方法更详细地评估性能与粘度之间的关系。

### 9.3.1 将问题建模为因果图

因果分析的第一步是指定一个*因果图*。这也是专家知识作为宝贵输入来源的地方。如果有关于哪个参数影响另一个参数的想法和经验知识，我们可以将其纳入

## 9.3.2 识别因果效应

接下来，我们进入分析的正式部分。因果图的特性允许我们在模型内识别因果效应。dowhy 中实现的算法考虑了通过因果图引入的参数之间的连通性和方向性。在代码清单 9.3 中，这个关键过程仅用几行代码就完成了。此步骤的结果是所谓的 *estimand*，即“一个解决待回答因果问题的计划”。

**代码清单 9.3:** causal_analysis_example.py (续)

```python
# %% step 2: Identify causal effect using properties of the formal
# causal graph
#

identified_estimand = model.identify_effect(
        proceed_when_unidentifiable=True
        )
print(identified_estimand)
```

## 9.3.3 估计因果效应

使用 dowhy 估计因果效应非常简单，只需向模型对象的 estimate_effect 方法提供先前确定的 estimand 和一种估计效应的方法即可。在我们的案例中，我们使用线性回归方法。
同样，对于因果效应的表示，有一个内置的可视化函数：dowhy.plotter 的 plot_causal_effect 函数。同样，这个基本的绘图工具不考虑实际的变量名，而是通过代码清单 9.4 给出结果的基本视觉表示，如图 9.5 所示。

**代码清单 9.4:** causal_analysis_example.py (续)

```python
# %% step 3: Estimate the causal effect
#

estimate = model.estimate_effect(
        identified_estimand,
        method_name="backdoor.linear_regression"
        )

print(estimate)
# ## Realized estimand
# b: Performance~Viscosity+Temperature
# Target units: ate

# ## Estimate
# Mean value: 1.876112877792039
print(f"DoWhy estimate of causal effect is {estimate.value}")
# DoWhy estimate of causal effect is 1.876112877792039

# Plot slope of line between action and outcome = causal effect
dowhy.plotter.plot_causal_effect(
    estimate,
    df[treatment],
    df[outcome]
)
# show
plt.show()
```

图 9.5：通过 dowhy 的 `plot_causal_effect` 函数直接获得的性能（y 轴上的结果）与粘度（x 轴上的处理变量）之间因果关系的可视化。

由此产生的估计值允许访问更多参数，并可根据图 9.6 进行自定义可视化。

图 9.6：通过估计对象的属性获得的修改后的因果效应图。其 interpret 方法提供了对所得结果的字面描述：将处理变量 [Viscosity] 从 0 增加到 1，会导致结果 [Performance] 的期望值增加 1.9389466838083251，这是基于数据集所代表的数据分布/总体。请注意，dowhy 将处理变量缩放到 0 到 1 的范围，如先前的结果消息所示。

为了得到此图，访问了估计对象的 value 和 intercept 属性。此外，可以通过相应的函数获取估计误差的信息，如代码清单 9.5 所示。

**代码清单 9.5:** causal_analysis_example.py (续)

```python
# %% step 3b: Getting more from the "estimate"
#

# get intercept and slope
intercept = estimate.intercept
slope = estimate.value
# get error information
std_error = estimate.get_standard_error()[0]
ci = estimate.get_confidence_intervals()[0]

# plot "experimental" data and best causal fit
plt.plot(
    df[treatment],
    df[outcome],
    "ko",  # black (k) dot markers (o)
    zorder=1  # plot markers on top layer
    )
plt.plot(
    df[treatment],
    df[treatment]*slope+intercept,
    "r-",  # red solid line
    alpha=0.5,  # opacity
    zorder=1  # plot markers on top layer
    )
# plot fit lines from each experimental point
for _i, _row in df[["Viscosity", "Performance"]].iterrows():
    # info
    for _s in ci:
        plt.axline(
            (_row["Viscosity"], _row["Performance"]),
            slope=_s,
            alpha=.10,
            zorder=0
            )

# get axes
ax = plt.gca()

# info text
plt.text(0.05, 0.1,  # x and y-coordinates
         f"Slope: {slope:.2f} $\pm$ {std_error:.2f}",  # 2-decimals
         transform=ax.transAxes  # use axes coordinate system
         )

# specify y-range
plt.ylim(bottom=0)
# label cosmetics
plt.xlabel(treatment)
plt.ylabel(outcome)

# get literal results description
estimate.interpret()

# save plot
plt.savefig(
    "modified_causal_effect.png",
    dpi=300,
    bbox_inches="tight"
    )

# show plot
plt.show()
```

## 9.3.4 驳斥估计值

因果分析过程的最后一步是 *驳斥*，即挑战估计结果。对于这个阶段，dowhy 也提供了便捷的接口和多种驳斥选项。在下文中，我们将使用 random_common_cause 和 placebo_treatment_refuter 方法，但 dowhy 中还有更多可用方法。所有驳斥选项都旨在修改提供的数据并观察估计的效应是否发生变化。

在 *随机共同原因驳斥* 的情况下，我们观察在添加一个独立的随机变量作为影响处理和结果的共同原因后，估计值是否发生变化。如果模型是稳健的，因果效应的估计将 *不会* 因添加随机共同原因变量而改变。

在 *安慰剂处理驳斥* 中，处理对结果的因果效应应趋近于零。在这种情况下，真实的处理变量被一个独立的随机变量替换。

我们示例中的基本驳斥过程如代码清单 9.6 所示。

**代码清单 9.6:** causal_analysis_example.py (续)

```python
# %% step 4: Refuting the estimate
#

# A) Adding a random common cause variable
res_random = model.refute_estimate(
    identified_estimand,
    estimate,
    method_name="random_common_cause"
    )
print(res_random)
# Refute: Add a random common cause
# Estimated effect:1.876112877792039
# New effect:1.876864110685575
# p value:0.49

# B) Replacing treatment with a random (placebo) variable
res_placebo = model.refute_estimate(
    identified_estimand,
    estimate,
    method_name="placebo_treatment_refuter",
    placebo_type="permute"
)
print(res_placebo)
# Refute: Use a Placebo Treatment
# Estimated effect:1.876112877792039
# New effect:0.025135938683012428
# p value:0.48
```

通过所选方法的驳斥证实了我们示例中粘度和性能之间的因果效应：添加随机共同原因不会导致因果效应发生变化，但使用安慰剂处理则会使因果效应接近于零。

## 9.4 总结

本章介绍了将 *数据* 和 *信息* 提升到数据金字塔更高层次——*知识* 和 *智慧* 的关键思想。展示了基于线性模型的预测分析原理，以及依赖 dowhy 包的 *形式化因果分析* 基础知识。
本章最后通过一个自然科学示例，逐步介绍了后者提供的四步接口。

# 10 结论

在本书的最后，我想重申一下本书各章所述的利用实验*数据*的步骤，并强调伴随每一步的一些挑战。

## 从实验文件到数据

假设在自然科学领域，专门用于执行高度专业化测量任务的特定设备是*数据*的主要来源，那么能够高效地处理这类结果就变得至关重要。首先，这意味着能够读取或解析相应类型的文件，并将*数据*与附带的*信息*区分开来。什么是*数据*，即文件内容中包含科学信息的部分？什么是与文件相关的*信息*部分（也称为元数据）？通常，元数据提供关于其他数据的信息，在我们的例子中，就是关于我们的科学数据的信息。元数据的典型例子包括时间戳、机器和操作员信息。它们无疑有助于筛选大量文件。但它们并未提供任何与当前科学问题相关的有用提示。正确区分*数据*与*信息*/元数据，也使得在*数据*层面上从一台机器过渡到另一台更新、更先进、性能更好的机器成为可能。通常，这类机器只有在制造商不再提供支持或出现重大故障时才会被更换。假设你被迫——或愿意——投资新设备。在这种情况下，设备的输出格式很可能不会完全匹配。除非你了解第4章描述的过程，否则你将无法立即比较来自旧设备和新设备的结果（暂时撇开精度、准确度和其他科学方面）。使用任一机器测量某个属性时，你将获得与你的科学问题相关的*数据*部分，以及另一个用于基于元数据进行筛选任务的*信息*部分。

## 从数据到信息

从实验*数据*中提取除先前讨论的元数据之外的有意义的*信息*，是专家和领域知识的用武之地。其中一个关键思想是手头有*数据*部分，以便根据某种方法提取出这个*信息*。在自然科学界，这个*信息*通常被称为*参数*。无论你怎么称呼它，它都涉及一个代表数据金字塔*信息*层面上大量实验*数据*的特征值。

它是*数据*缩减的结果。一个或多个系列的*数据*被提炼成一个单一的数字。不可避免地，这伴随着从*数据*层面向*信息*层面过渡时的一些*信息损失*。因此，能够无缝地在这些层面之间导航，对于突然的合理性检查非常重要。此外，看待同一组*数据*的方式有很多种。根据你的训练、背景和经验，你可能对与同事非常不同的*参数*感兴趣。手头有了*数据*，第5章提供了一个如何从中推导参数（即*信息*）的例子。

## 数据和信息存放何处

根据项目的范围、目标和能力，有许多以*正确*方式存储数据的选择。最简单的方法是使用一种与操作系统无关的有组织的文件结构方法。只需创建包含特定类型*数据*的文件夹或目录。在实践中，这可以是每种测量类型一个文件夹。最好你不必手动将文件移动到目标文件夹，而是在保存实验机器的结果时自动完成。这种简单的方法自然会带来一些缺点。任何拥有适当权限访问该目录的人都可能修改或删除文件——无论是无意还是有意。因此，转向数据库而不是使用有序的文件系统是应对这一挑战的一个可能解决方案。偶然修改的可能性要小得多，因为引入显著的更改需要付出一些努力。然而，拥有适当权限的用户有意删除多个甚至所有条目的问题或风险仍然存在。但是，你的机构中不应该有这样的人。此外，那些阻碍你向*数据*民主共享文化转型的人，预计将成为过去式。分享即关怀。如果你使用的是托管数据库服务而不是像SQLite这样的本地数据库，那么会有定期备份来补救潜在的数据丢失。第6章介绍了SQLAlchemy的基本用法。它允许从Python编写结构化查询语言（SQL）表。无论你的应用程序中实际使用何种类型的数据库，SQL和其他方言（如MS SQL、MySQL或PostgreSQL）的语法都保持不变。

## 如何可视化数据和信息

我们都经历过这样的情况：听同事谈论他们最近在实验室获得的令人兴奋的新结果。当然，你对实际的发现感兴趣，并想看一看。*眼见为实*，因此*数据*和*信息*的可视化可能是本书概述的交流结果过程中*决定性*的一步。如第7章所述，可视化是精心整理的数据焕发生机的地方。到目前为止所采取的步骤仅仅是为了实现可视化这一目标的手段。手头有了*数据*和*信息*，你“只需要”在脑海中有一个合适的想法，关于要讲述哪个故事来传达与你的结果相关的信息。当然，这本身就是一个挑战，市面上有许多书籍——从实用到启发——讲述如何构建引人入胜的故事。在此，展示了依赖于有序文件夹结构和SQLite数据库的可视化选项。对于实际的绘图任务，介绍了Python库matplotlib和seaborn，以及基于图形用户界面（GUI）的工具Microsoft® Power BI Desktop®。由于（实验）结果的图形表示是一个广泛的主题，因此也有数量同样庞大的工具，其复杂性和对特定方面的追求各不相同。最终，在为特定任务选择*你*偏好的工具时，也存在一定程度的个人偏好。所以，尝试多种事物，并深入钻研其中几个。

## 回应经验教训

能够随时调整或“消化”新获得的经验教训，对于个人和机构层面的发展和进步都至关重要。如第8章所示，从不同的角度——即心中带着另一个科学问题——重新审视某些实验*数据*的可能性近在咫尺。使用SQLAlchemy和/或pandas，我们可以访问特定的*数据*集。由此，我们可以轻松提取额外的*参数*，并将这些值附加到*信息*层面上对应于特定样本的现有特征表上。根据分析的复杂性，存储与参数确定/提取步骤相关的更多元数据也可能是有帮助的。典型的例子包括执行某个操作的阈值（高于或低于该阈值），或者在样本需要引用某个标准时指定参考值。然而，随着特征参数数量的增加，复杂性必然增加，清晰度也会受到影响。因此，对于数据库的未来用户（包括未来的你）来说，对列的含义有一个明确的理解是有帮助的。一列代表什么？它的测量单位是什么？如果不是直接测量的，它是如何获得的？是否使用了任何或多或少有意义的默认值？其中一部分问题可以通过正确命名列来解决，但为了简洁起见，并非所有信息都能包含在列名中。超出部分应包含在*数据字典*中。数据字典用于提供有关数据集或数据库内容的详细信息，例如测量变量的名称、它们的数据类型或格式以及描述性文本。数据字典提供了一个简洁的指南，用于理解和使用*数据*。¹ 除了手动编写字典的选项（这对前面描述的有序文件夹结构方法很有用）之外，使用SQLAlchemy创建数据库时，可以立即指定与表和列相关的注释（参见附录B）。

¹ https://data.nal.usda.gov/data-dictionary-purpose

## 接下来该做什么

掌握了*数据*和*信息*之后，我们便可以着手攀登数据金字塔的顶端：*知识*与*智慧*。在不深入探讨后两者区别的前提下，处理与分析流程的下一步可能是通过基础方法（如线性回归模型）或更复杂的机器学习工具来识别模式，从而揭示确定参数与观测参数之间的关系。最简单的情况下，这可能得出类似*当参数A较低时，参数C较高*的结论。基于这些观察，具备相应领域知识的专家将能够协助构建待评估和检验的假设。在第9章中，通过一个使用`dowhy`包的基础示例，描述了一种确定一组参数之间*因果*关系的严谨且形式化的方法。

正如本书多次强调的那样，随着我们远离实验原始*数据*，整个过程更具迭代性。请做好准备，一开始可能无法获得“正确的参数”，即*信息*。请做好准备，一开始可能无法以“正确的方式”确定正确的参数。最重要的是，请做好准备，一开始可能没有“正确的假设”引领通往*知识*与*智慧*（即对研究结果的更深入理解）的道路。即使迄今为止收集的*数据*并未与你当前的模型和假设相矛盾：请准备好根据实际结果调整你对实验发现及其相互关系的思维概念。如果操作得当，实验不会说谎。

# A 打包自定义模块

接下来，将展示如何创建一个可共享的包（例如，供你所在研究所的同事或整个社区使用）。要利用`setuptools`包进行打包，需要一个包含待生成包信息的`setup.py`文件。示意图文件夹结构如图A.1所示。

![](img/0abb1ac849e7c71d8681e7c99bb51867_188_0.png)

图A.1：通过`setuptools`打包包含模块`file_to_data`和`data_to_information`的自定义包`surface_tension`的文件结构。`__init__.py`文件使Python将`surface_tension`文件夹视为一个包。`setup.py`文件用于指定包特定信息。

`setup.py`文件用于提供包的信息，如名称、版本号、作者信息、关键词和描述。在我们的示例中，该文件可能采用清单A.1所示的形式。

**清单A.1：** setup.py

```python
# module for packaging
from setuptools import setup

setup(
    name='surface_tension',
    version='0.1.0',
    description='pip-installable package for tasks related to \n    handling surface tension data obtained from Machine X.',
    packages=['surface_tension'],
    author='Matthias Josef Hofmann',
    author_email='matthias.j.hofmann@gmail.com',
    keywords=['surface tension', 'Machine X']
)
```

最终要在项目根文件夹中创建源代码分发包，我们需要打开命令行，导航到包含`setup.py`文件的文件夹，并使用`sdist`选项通过Python运行该文件。需要在命令行中执行以下命令：

```
python setup.py sdist
```

这将在根目录中创建两个额外的子文件夹：
- *surface_tension.egg-info* 和
- *dist*。

在*dist*文件夹内，我们可以找到文件*surface_tension-0.1.0.tar.gz*。这就是我们一直在寻找的文件。你可以自己使用它，也可以与同事分享。安装过程与任何其他可通过pip安装的包相同。具体来说：从*dist*目录开始，在命令行中运行：

```
pip install surface_tension-0.1.0.tar.gz
```

如果pip安装按预期进行，命令行会通知你。此外，你可以通过在spyder的控制台中输入以下命令来请求*surface_tension*的包信息，从而验证安装：

```
pip show surface_tension
```

控制台输出：

```
Name: surface-tension
Version: 0.1.0
Summary: pip-installable package tasks related to handling
surface tension data obtained from Machine X.
Home-page: UNKNOWN
Author: Matthias Josef Hofmann
Author-email: matthias.j.hofmann@gmail.com
...
```

为了检查新包的实际运行情况，我们想从一些文件中读取原始数据并打印前几行。请注意，函数取自清单A.2中已安装的包*surface_tension*。

**清单A.2：** AppendixA/read_experimental_via_installed_user_package.py

```python
# import custom (installed) modules with alias
import surface_tension.file_to_data as st_data
import os

# get current path
path = os.getcwd()
# info
print("script path:", path)
# script path: C:\Users\LocalAdmin\Documents\_Data_and_code\AppendixA

# build path to data
path_to_data = path + os.sep + os.pardir + os.sep + "Chapter5" + \
    os.sep + "raw_from_machine"
# info
print("data path", path_to_data)
# data path C:\Users\LocalAdmin\Documents\_Data_and_code\AppendixA\..
# \Chapter5\raw_from_machine

# loop files
for _file in os.listdir(path_to_data):
    # info
    print(_file)
    # Polysorbate20.csv

    # read file as string
    file_str = st_data.read_file_content_as_string(
        path_to_data + os.sep + _file
        )
    # get data from string
    data = st_data.get_data_from_experimental_string(
        file_str,
        show_info=False
        )
    # show top columns of resulting dataframe
    print(data.head())
    #           concentration_g_l  surface_tension_mN_m
    # 0         0.409490            43.73
    # 1         0.147970            43.73
    # 2         0.087851            43.73
    # 3         0.040554            46.13
    # 4         0.019972            49.40

    # stop after first file
    break
```

对于用户定义的包，也可以通过spyder中Python控制台的`dir`和`?`命令获取更多信息。

关于如何打包和发布Python项目到Python包索引PyPI (https://pypi.org/) 的深入教程可在线获取。¹

¹ https://packaging.python.org/en/latest/tutorials/packaging-projects/

# B 通过SQLAlchemy为表和列添加注释

可以在创建表和列时添加注释。这些注释可用作*数据字典*，提供关于数据库表和列的附加信息。清单B.1展示了一个为一个表和两个列添加注释的示例。

**清单B.1：** AppendixB/create_sqlite.py

```python
# module for handling sqlite
import sqlalchemy

# create connection to on disk database "dummy.db"
engine = sqlalchemy.create_engine(
             'sqlite:///dummy.db',
             echo=True
             )

# create bound metadata
metadata = sqlalchemy.MetaData(engine)


# %% define dummy table "my_table" with comments
#

from sqlalchemy import Column

# define two table "my_table" holding columns "name" and "age"
table = sqlalchemy.Table(
    "my_table",  # table name
    metadata,  # corresponding metadata
    Column("name",
           sqlalchemy.Float,
           comment="Name of the user",  # comment on "user" column
           primary_key=True
           ),
    Column("age",
           sqlalchemy.Unicode(255),
           comment="Age of the user in years"  # column comment
           ),
    comment="A table holding information on users"  # table comment
    )

# create the table if it does not exist
table.create(checkfirst=True)


# %% get comments on table and columns
```

## 178 — B 通过 SQLAlchemy 为表和列添加注释

```python
# 表信息
print(f"Table Comment on {table.name}: {table.comment}")

# 遍历列并获取注释
for _c in table.columns:
    # 打印列名
    print(f"Column {_c}:")
    # 打印注释
    print(f"  - Comment: {_c.comment}")

# Table Comment on my_table: A table holding information on users
# Column my_table.name:
#   - Comment: Name of the user
# Column my_table.age:
#   - Comment: Age of the user in years
```

# C 关于版本控制系统

使用代码很棒。在*版本控制系统*下使用代码则更佳。用一个稍显简化的描述来说，它允许你以高度规范的方式，在特定的时间点和开发状态下为你的代码创建快照。你可以完全控制哪些更改的文件应包含在快照中，哪些不应包含。版本控制真正的好处在于，你可以为每个快照分配一个简短的注释，并在之后的任何时间点恢复到任何一个快照状态，而不会丢失其他状态。

用更技术性的术语来说，版本控制（也称为修订控制、源代码控制或源代码管理）是指一类负责管理计算机程序、文档、大型网站或其他信息集合变更的系统。¹ 这些系统是软件工程中的标准配置，但像 Dropbox™、Google Drive™ 或 Microsoft® OneDrive 这样的解决方案也具备某种版本控制功能。你将能够追溯*谁*在*何时*引入了*哪个*更改/修改。

在实践中，依赖版本控制系统意味着你可以“无所畏惧”地在代码中尝试一些新功能并进行测试。如果一切按预期工作，那就太好了；如果没有，只需跳回到上一个“安全点”重新开始。版本控制的另一个好处是能够在团队中同时处理代码。每个团队成员都可以在代码的特定部分工作，而不会干扰同事的活动。工作完成后，只需进行一次易于理解的*合并*，团队成员的工作成果就能被整体使用。当然，使用版本控制系统并不一定需要团队协作。本书本身就是使用 *Git* 来跟踪其版本历史的。在写作过程中拍摄的一些快照如图 C.1 所示。

*Git* 是一个专门用于跟踪任何文件集变更的软件工具，通常用于在软件开发过程中协调程序员协作处理源代码。其目标包括速度、数据完整性以及对分布式、非线性工作流的支持。² 根据我的个人经验，使用这类版本控制系统的一个良好起点是 *GitHub Desktop*。³ 它提供了一个简洁的界面和对会话期间所做更改的可视化表示，无需依赖命令行即可完成基本任务。

1 https://en.wikipedia.org/wiki/Version_control
2 https://en.wikipedia.org/wiki/Git
3 https://desktop.github.com/

https://doi.org/10.1515/9783110788433-013

### 提交

![](img/0abb1ac849e7c71d8681e7c99bb51867_195_0.png)

图 C.1：使用 *Git* 在撰写本书过程中拍摄的一些版本控制快照（也称为*提交*）的截图。

# D 所用 Python 和包版本概览

表 D.1 中列出的 Python 及其包的版本用于开发和运行本文中展示的代码片段。

表 D.1：本文所用包及其对应版本号列表。

| 模块 | 版本 |
|---|---|
| Python | 3.8.5 |
| dowhy | 0.7 |
| numpy | 1.19.2 |
| pandas | 1.1.3 |
| seaborn | 0.11.0 |
| setuptools | 50.3.1.post20201107 |
| SQLAlchemy | 1.3.20 |
| sqlalchemy-migrate | 0.13.0 |
| surface-tension | 0.1.0 |

请注意，通过 `pip` 安装后，我们自定义构建的包 `surface-tension` 也会出现在列表中。如果你想将这些版本与你的安装进行比较，只需在 spyder 集成开发环境（IDE）的控制台中运行 `pip list`。这将打印已安装包的摘要及其版本。

# E 通过 pd.read_csv 提取数据

作为之前介绍的依赖正则表达式从实验原始数据文件中提取*数据*和*信息*的替代方案，清单 E.1 中显示的代码提供了一个基于 pandas 函数 *read_csv* 的可能解决方案。当然，可能还有其他（或许更优雅的）方法。所提出的读取*数据*部分的过程包括以下步骤：

- 将整个文件的内容读取为所得 DataFrame 的索引列，
- 选择特征文件部分 `=== COLLECTED DATA ===` 和 `=== SUMMARY INFORMATION ===` 之间的*数据*部分，
- 将索引列解释为*原始*列，
- 使用*列表推导式*为*原始*列分离浓度和表面张力，以及
- 应用一些修饰，例如使用实验原始数据文件建议的列名以及对数值进行类型转换。

提取*信息*部分的过程非常相似。主要区别在于仅考虑 `=== COLLECTED DATA ===` 分隔符之前的文件范围。

**清单 E.1：** AppendixE\read_file_via_pd_read_csv.py

```python
# 导入用于读取数据的模块
import pandas as pd

# 指定文件
file = "Polysorbate40.csv"

# 读取
raw = pd.read_csv(
             file,
            sep="\n",  # 使用换行符作为列分隔符
            index_col=0  # 使用所有字符串作为列
            )
# 信息
print(raw)


# %% 通过索引范围获取“数据”部分
#

data = raw.loc[
        "=== COLLECTED DATA ===":
        "=== SUMMARY INFORMATION ===",  # 选择行范围
        :  # 选择所有列
]
# 信息
print(data)
# Empty DataFrame
# Columns: []
# Index: [=== COLLECTED DATA ===, Concentration / [g/L],Surface
# tension / [mN/m], 4.0790e-01,43.78, 1.4911e-01,43.84,
# 8.8993e-02,43.78, 3.9720e-02,46.68,
# 1.9793e-02,49.43, 9.2199e-03,53.69,
# 2.7936e-03,57.40, === SUMMARY INFORMATION ===]

# 使用索引作为值列
data = data.reset_index(level=0)
# 将先前索引列的名称设置为 "raw"
data.columns = ["raw"]

# 丢弃第一行和最后一行
data = data.iloc[1:-1,:]

# 通过列表推导式分离列；在 "," 处分割
data["column_1"] = [i[0] for i in data["raw"].str.split(",")]
data["column_2"] = [i[1] for i in data["raw"].str.split(",")]

# 丢弃 "raw" 列
data = data.drop(columns=["raw"])

# 使用第一行作为表头
data.columns = data.iloc[0,:]

# 使用倒数第二行作为数据部分
data = data.iloc[1:,:]

# 将列转换为浮点数
for _c in data.columns:
    data[_c] = data[_c].astype(float)

# 显示结果
print(data)
# 1  Concentration / [g/L]  Surface tension / [mN/m]
# 2                0.407900                    43.78
# 3                0.149110                    43.84
# 4                0.088993                    43.78
# 5                0.039720                    46.68
# 6                0.019793                    49.43
# 7                0.009220                    53.69
# 8                0.002794                    57.40


# %% 通过索引范围获取“信息”部分
#

information = raw.loc[
    :"=== COLLECTED DATA ===",  # 选择行范围
    :  # 选择所有列
]

# 使用索引作为列
information = information.reset_index(level=0)
# 将先前索引列的名称设置为 "raw"
information.columns = ["raw"]

# 丢弃最后一行
information = information.iloc[:-1,:]

# 通过列表推导式分离列；在 ": " 处分割
information["column_1"] = [i[0].strip() for i in
                           information["raw"].str.split(": ")]
information["column_2"] = [i[1].strip() for i in
                           information["raw"].str.split(": ")]

# 丢弃 "raw" 列
information = information.drop(columns=["raw"])

# 转置结果
information = information.T

# 使用第一行作为表头
information.columns = information.iloc[0,:]
# 使用倒数第二行作为数据部分
information = information.iloc[1:,:]

# 重置索引
information = information.reset_index(drop=True)

# 显示结果
print(information.T)
#                                         0
# column_1
# Sample                          Polysorbate40
# Measurement performed on  2022-01-28 13:37:44
# Operator                       Matthias Hofmann
# Device                         Fancy Machine X
# Device ID                          Y0139836
```

逐步浏览前面的代码片段，以详细理解该过程。与将文件内容作为字符串读取并应用正则表达式相比，这种方法有哪些优点和缺点？

# F 安装 ODBC 驱动程序

安装 SQLite-开放数据库连接（ODBC）驱动程序，可以将我们的示例数据库 *surface_tension.db* 连接到 Microsoft® Power BI Desktop®。该驱动程序可从以下地址下载，例如：

- http://www.ch-werner.de/sqliteodbc/，或
- https://www.devart.com/odbc/sqlite/。

运行安装向导后，打开 *ODBC 数据源管理器* 并“添加”新的 *用户数据源*。在此过程中，必须定义一个合适的数据源名称（DSN）。

## 图表列表

图 2.1 随 Python 发行版 Anaconda 和 WinPython 附带的 IDE *spyder* 的屏幕截图。左侧的大窗格显示脚本区域。它代表一个文本编辑器，具有额外的 Python 特定语法高亮和自动完成功能。右下角的 *控制台* 窗口允许直接运行 Python 代码。我们将在下文中使用它来访问函数和其他 Python 对象的帮助和信息。右上角提供了多个用于显示与脚本相关的信息的选项。特别是，*变量资源管理器* 将在下一节中介绍。与大多数其他 IDE 一样，*spyder* 也允许自定义其外观。窗口可以重新排列，配色方案可以根据用户偏好进行设置。使用左上角的空白页图标可以生成一个新文件（也称为 *脚本*）。文件中开发的代码可以使用播放按钮图标（F5）整体运行，在单元格限制内运行（Ctrl+Return），或仅在单行中运行（F9）。这些操作也可以通过菜单项 *文件* 和 *运行* 分别访问 —— 6

图 2.2 *spyder* IDE 中 *变量资源管理器* 的屏幕截图。它总结了当前脚本中使用的所有变量的 *名称*、*类型*、*大小* 和 *值* 信息 —— 9

图 2.3 通过 *DataFrame* 的 *plot* 方法获得的示例数据的散点图 —— 18

图 2.4 通过 *DataFrame* 的 *plot* 方法获得的示例数据的条形图 —— 18

图 2.5 *DataFrame* 的 *melt* 和 *pivot* 方法用于重塑其内容的示意图 —— 19

图 2.6 基于列 A 和 B 中的值合并两个 *DataFrame* 的示意图。有多种选项可以指定要出现在结果 *DataFrame* 中的行。此处描绘的“inner”选项仅当值同时出现在原始 *DataFrame* 的 *A* 和 *B* 列中时，才会在结果 *DataFrame* 中生成一行 —— 21

图 2.7 *for* 循环中的 *continue* 和 *break*。前者将代码导向下一个元素，后者终止循环。为了更好地理解循环执行期间的各个步骤，建议使用 https://pythontutor.com/ 提供的可视化工具 —— 24

图 2.8 用于定义自定义 *模块* *module_A.py* 和 *module_B.py* 的文件夹结构概念图，这些模块包含在自定义 *包* 中，将在 *script.py* 中使用。空文件 *__init__.py* 使 Python 能够识别 *包*/*模块* 结构 —— 31

图 3.1 DIKW 金字塔。没有知识就没有智慧，没有信息就没有知识，没有数据就没有信息。本书讨论的范围主要涉及 *数据* 和 *信息* 层面。在第 9 章中，我们展望了如何处理更高层面 —— 35

图 3.2 DIKW 模型的真实案例 —— 35

图 3.3 可视化与解释之间的相互作用。*数据*（或 *信息*）是现实世界与可视化之间的连接 —— 37

图 3.4 *数据* 和 *信息* 可视化的比较。从 *数据* 到 *信息* 的转变与简化、聚合或任何其他“提炼”过程相关（见第 5 章） —— 38

图 4.1 表面活性剂（表面活性剂）影响的示例。纯水的高表面张力支撑着回形针的重量使其漂浮，而添加少量表面活性剂则改变了这一状况。由此引起的表面张力降低导致回形针下沉 —— 42

https://doi.org/10.1515/9783110788433-017

图 4.2 临界胶束浓度概念的介绍。在低浓度下，表面活性剂分子或多或少彼此独立，并在浓度增加时导致表面张力进一步降低。在高浓度下，分子倾向于聚集，从而形成所谓的 *胶束*。CMC 标记了形成胶束的浓度，被认为是表面活性剂溶液 *信息* 层面的一个特征参数。通常，表面张力图显示在对数浓度标度上 —— 42

图 4.3 打开的实验结果文件的屏幕截图，其中突出显示了根据 DIKW 模型识别相关部分（如 *数据* 和 *信息*（此处为 *元数据*））的部分。在此背景下，还应考虑 *缺失数据* 和 *缺失信息*。或者，也可以使用物理打印件来达到此目的 —— 45

图 4.4 https://regex101.com/ 的屏幕截图。在左侧，我们选择 Python 作为语言。测试字符串，即实验原始数据文件的内容，被复制到右下角的 *测试字符串* 区域。要开发的正则表达式在右上角同名区域中指定。最初，显示占位符“在此处插入您的正则表达式” —— 51

图 4.5 我们首先允许 *任意* 单个字符 (.) 出现零次到无限次 (*)。因此，所有行都被完全高亮显示 —— 52

图 4.6 对字面逗号 (,) 的额外指定导致更少的发现，即由高亮显示指示的测试字符串的较小部分。前三行不匹配，因为其中没有逗号 —— 52

图 4.7 为了专门获取 *数据* 行，我们希望一个或多个 (+) 数字 (\d) 跟随已指定的表达式。我们感兴趣的浮点数的其余部分通过允许任意单个字符 (.) 一次或多次 (+) 来捕获 —— 53

图 4.8 为了分隔浓度和表面张力值，我们进一步引入由括号表示的 *捕获组*。在右侧的 *匹配信息* 部分中，捕获的组在各自的 *匹配* 中被高亮显示为 *组 1* 和 *组 2* —— 53

图 4.9 从 https://extendsclass.com 派生的正则表达式 (.*),(\d+.+) 的可视化表示。该正则表达式包含两个由逗号分隔的组，其中组 #1 由多次出现的任意字符组成，组 #2 由多个数字后跟多个其他字符组成 —— 54

图 4.10 从 https://extendsclass.com 获得的用于匹配示例实验原始数据文件中数据行的替代正则表达式的可视化表示 —— 55

图 4.11 用于匹配实验原始数据文件中包含的 *信息* 行的正则表达式。信息名称与其值之间的分隔由冒号后跟一个字符空格表示 —— 58

图 4.12 用于在实验原始数据文件中查找 *通用信息* 行的正则表达式模式的图形表示。后者位于数据金字塔的 *信息* 层面 —— 58

图 4.13 spyder 集成开发环境（IDE）中 iPython 控制台的屏幕截图，显示了 re 模块的 *Match* 类型的命令行帮助 —— 59

图 4.14 在控制台中工作以获取 _f 对象（它是 re.Match 类型）的方法 groupdict 的帮助以及最新字典 _dict 的键值对 —— 60

## 图表列表

图 4.15 在脚本 `files_to_data_via_functions.py` 中使用用户自定义包 `surface_tension` 中函数的结构。为了使脚本能够使用模块 `file_to_data` 中定义的数据处理函数，包含该模块的文件夹必须包含一个空的 `__init__.py` 文件 — 64

图 5.1 用于提取参数（即*从数据中获取信息*）的文件夹结构。`surface_tension` 包定义了处理包含在 `raw_from_machine` 文件夹中的实验原始数据文件所需的函数。特别是，本章涵盖了创建迄今尚不存在的模块 `data_to_information`，该模块使得从迄今收集的*数据*中提取临界胶束浓度（CMC）值等功能成为可能 — 74

图 5.2 示例表面张力等温线图，即使用基本的 `matplotlib.pyplot.plot` 函数且未指定任何其他参数获得的表面张力与浓度关系图。默认设置下未包含任何轴标签或标题 — 77

图 5.3 使用 `matplotlib` 并进行更多自定义后获得的示例表面张力等温线图。x 轴和 y 轴的标签根据各自绘制的列名命名。为提供上下文，文件名被设置为标题，并添加了处理实验原始数据文件的时间戳。为增加视觉清晰度，实验测量的表面张力-浓度数据对通过蓝色标记表示，它们之间的连接线以浅灰色显示，作为*视觉引导* — 79

图 5.4 示例表面张力等温线（黑色圆圈）和相应的表面张力梯度，梯度绘制在图右侧的第二个 y 轴上（红色方块） — 82

图 5.5 确定 CMC 的选项 1：当计算出的梯度的绝对值超过某个特定值时，该值即为 CMC。该阈值将在下文设置，并且必须在合理数量的实验收集文件上进行测试以确保稳健性 — 83

图 5.6 确定 CMC 的选项 2：CMC 是作为两条最佳拟合线的交点浓度获得的，这两条线分别对应于 CMC 以上区域 A 和 CMC 以下区域 B。在这种方法中，通过斜率区分区域 A 和 B 的标准可以处理得不那么严格。此外，获得的 CMC 很可能不会与测量的表面张力-浓度值对重合 — 83

图 5.7 示例 `DataFrame`，其中用于根据图 5.5 所示方法确定 CMC 的浓度、表面张力和梯度列被突出显示。为了选择感兴趣的值，我们首先丢弃梯度值较低的行，然后通过选择剩余部分最顶行的浓度值来完成分析任务 — 84

图 5.8 示例表面张力等温线（黑色圆圈）和第二个 y 轴上的相应梯度（红色方块）。此外，根据先前描述的程序确定的 CMC 值通过垂直虚线标出 — 86

图 6.1 使用先前构建的 `surface_tension` 包将实验原始数据文件拆分为*数据*和*信息*的拟议有组织文件夹结构示意图。因此，存在包含*数据*、*信息*和*参数*的文件夹，它们与基于实验原始数据文件夹内容为其提供内容的 Python 脚本处于同一层级。每个文件夹包含同名文件以确保易于映射 — 95

图 6.2 对先前描述的程序获得的 CMC 值进行目视检查。对于两个样品（聚山梨酯60和聚山梨酯80），我们没有看到完全预期的结果。这意味着需要进行一些参数微调。所示 CMC 值是使用梯度阈值 -1 确定的 — 98

图 6.3 进行一些参数微调后，对先前描述的程序获得的 CMC 值进行目视检查。“视觉预期”的 CMC 与修改后的 `data_to_information` 模块的 `get_cmc` 函数获得的值之间有更好的一致性。所示 CMC 值是使用梯度阈值 -20 确定的 — 101

图 6.4 仅一个数据点带来的差异。有了这个额外的值（红色方块），垂直线指示的获得的 CMC 值似乎偏差很大。没有这个点，确定的 CMC 似乎很合适 — 102

图 6.5 `collect_data` Python 脚本的用途。data 文件夹中各个 csv 文件的内容被收集到一个汇总文件 `_DATA.csv` 中 — 102

图 6.6 下文将进行的 `_INFORMATION.csv` 文件内容的示意性透视。其中，`parameter` 列的条目用作列标题。填充新表的值取自 `value` 列 — 109

图 6.7 本文中使用的表 `data`、`information` 和 `parameters` 之间的连接类型。表 `parameters` 通过一对多关系连接到 `data`，通过一对一关系连接到 `information`。此外，关于突出显示的标识列，`data` 和 `information` 之间存在多对一关系（图中未标出） — 109

图 6.8 根据特定 CMC 条件（信息层）筛选的表面张力等温线（数据层）。仅显示满足 CMC 值低于 0.08 g L⁻¹ 信息标准的数据集 — 116

图 6.9 由操作员（信息层）突出显示的实验表面张力等温线（数据层）。所有数据集均已显示，并按操作员进行颜色编码。此外，测量值通过线型和标记进行个性化区分 — 118

图 7.1 数据源选项。我们可以从各个 csv 文件中提取数据、信息和参数，也可以从先前生成的 SQLite 数据库中提取，该数据库在三个表中分别保存了这些内容 — 120

图 7.2 数据选择选项：数据、信息和参数可以使用 SQLAlchemy 或 pandas（或两者的组合）进行精简 — 120

图 7.3 绘图选项：开箱即用的 seaborn 或 matplotlib 便捷性 — 121

图 7.4 至于绘图步骤，数据和信息的来源和选择有两个选项：pandas 和 SQLAlchemy。根据喜好混合和组合 — 121

图 7.5 根据信息层上的条件（2022年1月28日12:00之前测量的表面张力等温线）筛选的表面张力等温线（数据）和相应的 CMC 值（参数） — 130

图 7.6 根据数据层上的条件筛选的 CMC 值（参数层）和相应的表面张力等温线（数据层）。仅显示至少收集了八个表面张力-浓度数据对的表面张力等温线。请注意，此处未考虑信息（元数据意义上的） — 132

图 7.7 Microsoft® Power BI Desktop® 中的数据连接选项。我们使用 ODBC 连接器访问先前创建并填充的 SQLite 数据库 — 133

图 7.8 ODBC 配置，指定了 DSN 和连接字符串，以便 Microsoft® Power BI Desktop® 可以访问 SQLite 数据库 `surface_tension.db` — 134

图 7.9 选择 SQLite 数据库 `surface_tension.db` 中包含的表，以在 Microsoft® Power BI Desktop® 中进一步使用 — 135

图 7.10 在 Microsoft® Power BI Desktop® 中指定依赖于 SQLite 数据库 `surface_tension.db` 的数据模型。突出显示的表 `data`、`information` 和 `parameters` 之间的线条，其末端指向线条的三角形表示通过各自 `id` 列的双向连接 — 136

图 7.11 从 Microsoft® Excel® 文件 `Polysorbate.xlsx` 中选择感兴趣的工作表，以在 Microsoft® Power BI Desktop® 中进一步使用 — 137

图 7.12 将 `Polysorbate.xlsx` 的 `Product` 列映射到 SQLite 数据库 `surface_tension.db` 的 `id` 列：删除数字前的空格并添加后缀 `.csv` — 137

图 7.13 复制原始 `Product` 列以从中构建映射 `id` 列。消除空格可以通过替换值来实现。添加后缀使用“转换”部分中的格式函数完成 — 138

图 7.14 使用派生的 `id` 列，通过双向 1:1 关系将信息（扩展）表连接到已存在的表 `information` — 138

图 7.15 来自第一个数据源（SQLite 数据库 `surface_tension.db`）和第二个数据源（Microsoft® Excel® 文件 `Polysorbate.xlsx`）的数据的组合可视化，在数据、信息和参数每个层级上都有各种筛选选项（参见 https://github.com/mj-hofmann/Data-Management-for-Natural-Scientists 上提供的示例文件 `surface_tension.pbix`）。在 Microsoft® Power BI Desktop® 中，来自不同类型来源的数据可以组合并联合可视化 — 139

图 8.1 对“一个”（研究）主题的不同视角 — 142

图 8.2 提取新参数“最小表面张力”的示意图 — 146

图 8.3 为 `Polysorbate85.csv` 样品收集的新参数“最小表面张力”，由水平线标出 — 148

图 8.4 与各个样品对应的提取参数存储在已存在的表 `parameters` 的附加列中。在此过程中，首先创建所需的空间 — 149

图 8.5 左：seaborn 绘制的最小表面张力与 CMC 的散点图（参数层）。右：从 seaborn 获得的相应表面张力等温线折线图（数据层） — 153

图 9.1 温度对粘度或更普遍影响的示意图：A 导致 B — 157

图 9.2 表示关于实验参数和结果之间关系假设的因果图。在因果分析中，性能被视为结果，粘度被视为处理，温度被视为影响粘度和性能的共同原因。接下来要回答的问题是，考虑所有可用数据，粘度（处理）是否对观察到的性能（结果）值具有因果效应 — 158

图 9.3 类似于自定义 `plot_treatment_outcome` 的图，用于突出显示生成的合成数据集中假设的结果（性能）和处理（粘度）相对于第三个参数（pH）的行为。此可视化旨在提供可用数据集的概览 — 161

## 图表列表

图 9.4 通过 seaborn 的 pairplot 函数可视化的生成数据集。接下来，将使用 dowhy 包提供的因果分析方法，更详细地评估性能与粘度之间的关系——161

图 9.5 通过 dowhy 的 plot_causal_effect 函数直接获得的性能（y 轴上的结果）与粘度（x 轴上的处理变量）之间因果关系的可视化——164

图 9.6 通过估计对象的属性获得的修改后的因果效应图。其 interpret 方法提供了对所得结果的文字描述：将处理变量 [粘度] 从 0 增加到 1，会导致结果 [性能] 的期望值增加 1.9389466838083251，这是基于数据集所代表的数据分布/总体。请注意，dowhy 将处理变量缩放到 0 到 1 的范围，如先前的结果消息所示——164

图 A.1 通过 setuptools 打包包含模块 file_to_data 和 data_to_information 的自定义包 surface_tension 的文件结构。__init__.py 文件使 Python 将 surface_tension 文件夹视为一个包。setup.py 文件用于指定包特定信息——173

图 C.1 使用 Git 在撰写本书过程中拍摄的一些版本控制快照（也称为提交）的截图——180

## 参考文献

[1] M. Bayer, SQLAlchemy. 载于：开源应用程序的架构，A. Brown 和 G. Wilson (编)，系列：开源应用程序的架构，第 2 卷，AOSA，2012。
[2] D. Kahneman, 思考，快与慢。载于：心理学/经济学，1 平装版。Farrar Straus and Giroux，纽约，2013。
[3] J. Pearl 和 D. Mackenzie, 因果之书：因果关系的新科学，第 1 版。Basic Books，纽约，2018。
[4] S. Raschka 和 V. Mirjalili, Python 机器学习：使用 Python、scikit-learn 和 TensorFlow 的机器学习与深度学习。专家见解。Packt Publishing，伯明翰和孟买，第二版，第四次发布，[全面修订和更新]版。
[5] A. Sharma 和 E. Kiciman, DoWhy：一个端到端的因果推断库。
[6] M. Waskom, seaborn：统计数据可视化。J. Open Sour. Softw. 6(60):3021, (2021)。
[7] M.D. Wilkinson, M. Dumontier, I. Jsbrand Jan Aalbersberg, G. Appleton, M. Axton, A. Baak, N. Blomberg, J.-W. Boiten, L. Bonino da Silva Santos, P.E. Bourne, J. Bouwman, A.J. Brookes, T. Clark, M. Crosas, I. Dillo, O. Dumon, S. Edmunds, C.T. Evelo, R. Finkers, A. Gonzalez-Beltran, A.J.G. Gray, P. Groth, C. Goble, J.S. Grethe, J. Heringa, P.A.C. 't Hoen, R. Hooft, T. Kuhn, R. Kok, J. Kok, S.J. Lusher, M.E. Martone, A. Mons, A.L. Packer, B. Persson, P. Rocca-Serra, M. Roos, R. van Schaik, S.-A. Sansone, E. Schultes, T. Sengstag, T. Slater, G. Strawn, M.A. Swertz, M. Thompson, J. van der Lei, E. van Mulligen, J. Velterop, A. Waagmeester, P. Wittenburg, K. Wolstencroft, J. Zhao 和 B. Mons, 科学数据管理与管理的 FAIR 指导原则。Sci. Data 3:160018, (2016)。
[8] N. Yau, 数据点：有意义的可视化，第 1 版。Wiley，印第安纳波利斯，2013。

## 索引

+= 赋值 14
__init__.py 30, 64

alembic 148
别名 16, 80
美国信息交换标准代码 1
属性 8, 151
坐标轴
- 重复 81

条形图
- 水平 132
- 垂直 132
偏差-方差权衡 156
break 24, 96
错误 5
商业智能 132

捕获组 53
因果分析 XI
因果数据分析 155
因果估计量 158
因果图 161
因果关系 35
因果模式 XI
单元格 5
字符编码 1
子表 109
干净数据 37
注释
- 多行 7
注释 7
提交
- 版本控制 180
复数 9
复数 9
上下文 34
continue 24
约定 27
化妆品 131
create_columns 148
临界胶束浓度 (CMC) 80

数据
- 比较 104
- 溢出 102
- 叙事 119
数据分析
- 误解 35
数据字典 170, 177
数据金字塔 34, 73, 171
数据源名称 (DSN) 133
数据可视化 37, 119
数据—信息—知识—智慧 (DIKWW) 34
数据驱动 3
数据知情 3
数据库 92, 106
- 变更集处理 148
- 关系型 107
数据库抽象 107
数据库变更集处理 148
数据库
- 表 106
调试 5, 32
def 26
定义
- 模块 30
- 包 64
定义包 64
del 57
描述性数据分析 155
方言 169
dict 14
分布 5
文档字符串 27
文档字符串 7
领域知识 37, 71, 155
领域知识 63
双引号 9
dowhy 157
重复
- 坐标轴 81
动态类型 8

enumerate 13
估计量 162
except 29
Exception 29
异常处理 149
专家知识 37
探索性数据分析 155

https://doi.org/10.1515/9783110788433-019

f-字符串 10
FAIR 154
fig
- set_size_inches 129
findall 55, 58
finditer 58
标志 26
风味 51
浮点数 8
文件夹结构 74, 93
外键 108, 109
函数 26
- 调用 26
- 名称 27

梯度 80
图 158
groupby 22
groupdict 60

head 84
启发式 36
后见之明 143
色调 151

标识符
- 唯一 104
iloc 125
不可变 13
import 32
import re 55
收件箱 94
缩进 23
索引 12
- 元组 13, 29
推断性数据分析 155
信息
- 溢出 102
信息可视化 37
插入 111
洞察 34
Inspector 122
Inspector
- get_columns 145
- get_table_names 145
int 8
isin 126
可迭代对象 58

迭代
- 伪代码 75
iterrows 111

连接 116
连接 122

left_on 126
线性回归 155
线性建模 155
线性回归
- 多元 155
列表 11
列表推导式 55
循环变量 12

机器学习 156
标记 78
匹配 53
matplotlib 76
matplotlib 114
matplotlib 114
matplotlib
- pyplot 77
matplotlib.pyplot
- plot 77
- text 79
- title 79
- xlabel 79
- ylabel 79
matplotlib.pyplot.twinx 82
意义 34
melt 19
合并
- 版本控制 179
MergeError 127
元数据 44
MetaData 122
元数据 168
MetaData
- reflect 144
方法 8, 59
方法链 112, 123, 125
胶束 42
Microsoft® Power BI Desktop® 132
- 数据模型 135
- 刷新 140
- 切片器 140
- 可视化 139

Microsoft® Power Query® 137
- 条形图 139
- 折线图 139
- 散点图 139
- 切片器 139
- 表 139
迁移工具 148
模型
- 线性 155
模块 30
模块
- 定义 30
多元线性回归 155
可变 11
命名约定 27
- 函数 27
- 变量 27
命名捕获组 57
网络 40
神经网络 156
numpy 80
面向对象 8
开放数据库连接 (ODBC) 133
开源 4
有机增长 32
有组织的文件夹结构 93, 106
os.listdir 96
os.mkdir 94
os.path.exists 94
os.system 106
过拟合 156
包 30
打包 32
pandas
- read_sql 114, 124
参数 71
父表 109
路径
- 绝对 76
模式 50
pd
- groupby 146
pd
- merge 125
pd.DataFramegroupby
- 128

pd.DataFrame
- query 84
pd.DataFrame.head
- 84
pd.DataFrame.append 62
pd.merge 126
pd.read_csv 63
pd.read_excel 63
pd.Series 111
pip 181
透视 19
安慰剂处理反驳 166
plt.subplot 129
预测性数据分析 155
主键 108
伪代码 75
伪代码 46
- 迭代 75
PyPI 175
Python 包
- 定义 64
Pythonic 4
查询 17, 84
引号
- 双 9
- 单 9
R 33
随机共同原因反驳 166
原始数据
- 在子文件夹中 74
read_file_content_as_string 65
readline 49
参考 170
被引用表 109
反驳 166
- 安慰剂处理 166
- 随机共同原因 166
正则表达式 49
- 捕获组 53
正则表达式风味 50
正则表达式 49
关系型 107
关系
- 一对多 109
- 一对一 109
return 26
right_on 126

RStudio 33
脚本 93
脚本化 VII, 5
seaborn 114
seaborn 114
第二 y 轴 81
SELECT 114
选择 150
setuptools 173
单引号 9
spyder VII
SQLAlchemy 93, 106
SQLAlchemy
- inspect 110
sqlalchemy-migrate 148
SQLite 72, 92, 106
状态参数
- 状态 73
叙事
- 数据 119
str 8
Python 代码风格指南 27
子文件夹 74
子集化 125
摘要统计 22
表面张力等温线 41
tar.gz 174
三步法 73
令牌 50
翻译层
- ODBC 133

try 29
try-except 结构 29
元组 2
元组 13, 29
twinx 81
分析类型 154
不可变 13
欠拟合 156
唯一 104
单元测试 32
更新 149
变量浏览器 8
变量浏览器 55
逐字 6
版本控制系统 32, 179
可视化 36
- 解码 37
- 编码 36
- 信息 37
WHERE 114
while 49
xy_dataset 158
y 轴
- 第二 81
Python 之禅 VII
zip 25