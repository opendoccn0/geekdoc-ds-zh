

# Python 数据科学入门指南


*《数据科学：Python入门指南》* 专注于使用Python编程语言在Jupyter笔记本中进行数据操作与清洗、创建有效的可视化图表，并利用分类、回归、聚类和推断从数据中提取洞察。本书强调清晰、可复现、可共享的工作流程，并涵盖了版本控制的基础知识。基于教育研究和主动学习原则，本书采用现代Python教学方法，并附带自动评分的Jupyter练习册，以支持互动式、自主学习。本书将使读者为数据科学项目做好充分准备。它面向所有学科的学习者，对数学和编程的先验知识要求极低。作者通过在英属哥伦比亚大学多年教授数千名本科生的经验，对内容进行了精心打磨。

主要特点：

- 包含用于互动式、自主学习的自动评分练习册。
- 向读者介绍现代数据分析和工作流工具，如Jupyter笔记本和GitHub，并涵盖前沿的数据分析和操作Python库，如pandas、scikit-learn和altair。
- 面向来自所有背景和学科的广泛学习者群体。



## 前言

本教材旨在成为数据科学领域一本平易近人的入门读物。在本书中，我们将**数据科学**定义为通过**可复现**和**可审计**的流程从数据中产生洞察的过程。如果你分析了一些数据并将分析结果交给朋友或同事，他们应该能够从头到尾重新运行分析并得到与你相同的结果（*可复现性*）。他们还应该能够看到并理解分析中的所有步骤，以及分析是如何逐步发展的历史（*可审计性*）。创建可复现和可审计的分析，可以让你和他人都能轻松地复核和验证你的工作。

从宏观层面看，在本书中，你将学习如何
- 1. 识别数据科学中的常见问题，以及
- 2. 使用可复现和可审计的工作流程来解决这些问题。

**图 1** 总结了你将在本书每一章中学到的内容。贯穿全书，你将学习如何使用 Python 编程语言[^1] 来执行与数据分析相关的所有任务。你将用前四章学习如何使用 Python 来加载、清洗、整理（即，将数据重构为可用格式）和可视化数据，同时回答描述性和探索性数据分析问题。在接下来的六章中，你将学习如何使用数据科学中的常见方法（包括分类、回归、聚类和估计）来回答预测性、探索性和推断性数据分析问题。在最后几章中，你将学习如何使用 Jupyter 将 Python 代码、格式化文本和图像组合成一个连贯的文档，使用版本控制进行协作，以及在你自己的计算机上安装和配置数据科学所需的软件。如果你是作为课程的一部分阅读本书，讲师可能已经为你设置好了所有这些工具；在这种情况下，你可以按顺序继续阅读本书的各章。但如果你是独立阅读，你可能希望在继续之前先跳到最后三章，以确保你的计算机设置正确，这样你就可以尝试我们在全书中包含的示例代码。

[^1]: https://www.python.org/

**图 1** 我们将走向何方？

本书的每一章都附有一个工作表，提供练习以帮助你实践将要学到的概念。我们强烈建议你在读完每一章后，在进入下一章之前完成该章的工作表。所有工作表均可在 https://worksheets.python.datasciencebook.ca 获取；每章末尾的“练习”部分会指引你找到该章对应的工作表。对于每个工作表，你可以通过点击“launch binder”按钮在浏览器中启动交互式版本，或者通过点击“view worksheet”预览非交互式版本。如果你决定下载工作表并在自己的机器上运行，请务必遵循第 13 章中关于计算机设置的说明。这将确保工作表提供的自动反馈和指导能够按预期工作。

## 序言

Roger D. Peng
约翰斯·霍普金斯大学彭博公共卫生学院
2023-11-30

近年来，数据科学领域已经显著扩展和增长，吸引了来自许多不同方向的兴奋和兴趣。随着领域本身的发展，对入门教育材料的需求也在同步增长，导致教科书、课程、博客文章和教程的激增。本书是对这一快速增长文献的重要贡献，但鉴于材料的广泛可用性，读者可能会倾向于问：“*这*本书的独特贡献是什么？”为了回答这个问题，退一步思考过去几年数据科学领域的发展是有益的。

在思考数据科学时，考虑两个问题很重要：“什么是数据科学？”以及“应该如何做数据科学？”前一个问题在广泛的社区研究者和实践者中正在积极讨论，目前似乎还没有太多共识。然而，人们似乎普遍理解数据科学更侧重于用数据回答问题的更“主动”的元素——数据整理、清洗和分析。这些元素通常高度特定于问题，可能看起来难以跨应用泛化。尽管如此，随着时间的推移，我们看到一些核心元素出现，它们作为有用的概念在不同问题中反复出现。鉴于对数据科学定义缺乏明确的共识，非常需要像本书这样的书来提出对该领域是什么以及对该领域成员所从事活动有何影响的愿景。

本书阐述的第一个重要概念是整洁数据，这是一种表格数据格式，由 Hadley Wickham 在 2014 年的一篇论文中正式引入统计学界。虽然最初通过 Tidyverse 包集合在 R 编程语言社区中普及，但整洁数据格式是一个与语言无关的概念，它促进了强大的通用数据清洗和整理工具的应用。第二个关键概念是开发可复现和可审计的数据分析工作流程。由于数据的可用性以及我们实施复杂数据分析程序的便利性，现代数据分析的复杂性只增不减。此外，这些数据分析通常是决策过程的一部分，可能对个人和社区产生重大影响。因此，迫切需要构建可复现的分析，以便他人能够以可靠的方式研究和重复。统计方法显然是数据科学的一个重要元素，用于构建预测和分类模型，以及对未观察到的总体进行推断。最后，因为一个领域只有培养一个活跃和协作的社区才能成功，所以很明显，熟练掌握协作工具是数据科学的核心要素。

本书以这些核心概念为基础，专注于如何以严谨的方式应用它们来*做*数据科学。从本书学习的学生将精通从数据中产生可靠证据背后的技术和原则。本书以在 Python 编程语言中实现整洁数据框架为中心，因此采用了数据分析编码的最新进展。使用 Jupyter notebooks 进行练习立即将学生置于一个鼓励分析可审计性和可复现性的环境中。将 git 和 GitHub 集成到课程中是教授协作和社区的关键工具，这些关键概念对数据科学至关重要。

对数据科学培训的需求持续增长。大量数据的可用性以回答各种问题、比以往任何时候都更多的人可用的计算能力，以及公众对数据在决策中重要性的认识，都促成了对高质量数据科学工作的需求。本书为数据科学领域提供了一个精妙的入门介绍，并提供了实践技能与可泛化原则的平衡结合。随着我们继续向学生介绍数据科学并训练他们应对不断扩大的数据科学问题，他们将从这里提出的想法中受益匪浅。

## 致谢

## R 版致谢

我们感谢所有为《数据科学：入门指南》² 的开发做出贡献的人。这是一本开源教科书，最初是为不列颠哥伦比亚大学（UBC）新开设的入门数据科学课程 DSCI 100 收集的课程阅读材料。UBC 统计系的几位教员在塑造该课程方向方面发挥了关键作用，因此对本书的整体结构和主题列表做出了巨大贡献。我们特别感谢 Matías Salibán-Barrera 在 DSCI 100 和本书的初始开发和推出期间给予的指导。当我们需要讨论如何最好地向一年级学生介绍和教授数据科学时，他的大门总是敞开的。我们还要感谢 Gabriela Cohen Freue 提供的 UBC 数据科学硕士项目 DSCI 561（回归 I）教学材料，我们的一些线性回归图表灵感来源于此。

我们还要感谢所有为本书出版过程做出贡献的人。特别感谢所有审稿人的反馈和建议：Rohan Alexander、Isabella Ghement、Virgilio Gómez Rubio、Albert Kim、Adam Loy、Maria Prokofieva、Emily Riederer 和 Greg Wilson。他们的见解极大地改进了本书。我们要特别感谢 Jim Zidek 在整个过程中给予的支持和鼓励，以及 Roger Peng 慷慨地为本书撰写前言。

最后，我们要感谢过去几年所有 DSCI 100 的学生。他们对本书和练习册提供了宝贵的反馈；他们为我们发现了错误（并在我们疯狂修复这些错误时非常耐心地在课堂上等待）；他们为课堂带来了极大的热情，支撑着我们度过创建新课程和编写教科书的艰辛工作。与他们的互动教会了我们如何教授数据科学，这种学习反映在本书的内容中。

²https://datasciencebook.ca

## Python 版致谢

我们感谢所有为《数据科学：入门指南（Python 版）》³ 的开发做出贡献的人。这是原书（侧重于 R 编程语言）的开源 Python 翻译版。这两本书都用于在不列颠哥伦比亚大学（UBC）教授 DSCI 100。我们要特别感谢 Navya Dahiya 和 Gloria Ye 完成了将 R 材料翻译成 Python 的第一轮工作，并感谢 Philip Austin 在整个翻译过程中的领导和指导。我们还要衷心感谢 UBC 开放教育资源基金、UBC 统计系以及 UBC 地球、海洋和大气科学系支持将原版 R 教科书和练习翻译成 Python 编程语言。

³https://python.datasciencebook.ca

## 关于作者

本教科书的原始版本由 Tiffany Timbers、Trevor Campbell 和 Melissa Lee 为 R 编程语言开发。R 教科书的内容由 Trevor Campbell、Joel Ostblom 和 Lindsey Heagy 改编为 Python。

**Tiffany Timbers**⁴ 是不列颠哥伦比亚大学统计系的教学副教授和数据科学硕士项目（温哥华选项）的联合主任。在这些职位上，她教授并开发围绕负责任地应用数据科学解决现实世界问题的课程。她教授的最喜欢的课程之一是关于协作软件开发的研究生课程，重点是教授如何使用现代工具和工作流创建 R 和 Python 包。

**Trevor Campbell**⁵ 是不列颠哥伦比亚大学统计系的副教授。他的研究重点是自动化、可扩展的贝叶斯推断算法、贝叶斯非参数、流数据和贝叶斯理论。他之前是麻省理工学院计算机科学与人工智能实验室（CSAIL）和数据、系统与社会研究所（IDSS）的博士后研究员，师从 Tamara Broderick；是麻省理工学院信息与决策系统实验室（LIDS）Jonathan How 指导下的博士候选人；在此之前，他在多伦多大学工程科学项目学习。

**Melissa Lee**⁶ 是不列颠哥伦比亚大学统计系的教学助理教授。她教授并开发本科统计和数据科学课程。她的工作重点是以学生为中心的教学方法、开发和评估开放教育资源，以及促进公平、多样性和包容性倡议。

**Joel Ostblom**⁷ 是不列颠哥伦比亚大学统计系的教学助理教授。在攻读博士学位期间，Joel 通过开发用于研究干细胞和发育生物学的定量图像分析流程，对数据科学和可重复性产生了浓厚的兴趣。此后，他在多伦多大学共同创建或领导开发了多门课程和研讨会，现在是不列颠哥伦比亚大学统计系的教学助理教授。Joel 非常关心传播数据素养和对程序化数据分析的热情，这体现在他对开源项目和数据科学学习资源的贡献中。

**Lindsey Heagy**⁸ 是不列颠哥伦比亚大学地球、海洋和大气科学系的副教授，也是地球物理反演设施的主任。她的研究结合了数值模拟、反演和机器学习中的计算方法，以回答关于地球地下结构的问题。主要应用包括矿产勘探、碳封存、地下水和环境研究。她在阿尔伯塔大学获得学士学位，在不列颠哥伦比亚大学获得博士学位，并在开始目前在 UBC 的职位之前，在加州大学伯克利分校担任博士后研究职位。

⁴https://www.tiffanytimbers.com/
⁵https://trevorcampbell.me/
⁶https://www.stat.ubc.ca/users/melissa-lee
⁷https://joelostblom.com/
⁸https://lindseyjh.ca/

## 1 Python 和 Pandas

### 1.1 概述

本章介绍数据科学和 Python 编程语言。目标是让你从一开始就动手实践。我们将引导你完成整个数据分析过程，并在此过程中介绍不同类型的数据分析问题、Python 中的一些基本编程概念，以及加载、清理和可视化数据的基础知识。在接下来的章节中，我们将更详细地深入探讨这些步骤中的每一步，但现在，让我们直接开始，看看我们能用数据科学做多少事情。

### 1.2 章节学习目标

在本章结束时，读者将能够做到以下几点：

- 识别不同类型的数据分析问题，并将问题归类到正确的类型。
- 将 `pandas` 包加载到 Python 中。
- 使用 `read_csv` 读取表格数据。
- 使用赋值符号在 Python 中创建新变量和对象。
- 使用 `[]`、`loc[]`、`sort_values` 和 `head` 创建和组织表格数据的子集。
- 使用列赋值在表格数据中添加和修改列。
- 将多个操作链接在一起。
- 使用 `altair` 条形图可视化数据。
- 使用 `help()` 和 `?` 访问 Python 中的帮助和文档工具。

### 1.3 加拿大语言数据集

在本章中，我们将对一个关于加拿大居民家庭使用语言的数据集进行完整分析（图 1.1）。加拿大有许多原住民，他们有自己的文化和语言；这些语言通常是加拿大独有的，在世界其他地方不使用 [Statistics Canada, 2018]。可悲的是，殖民化导致了其中许多语言的消失。例如，几代儿童在加拿大寄宿学校不被允许说他们的母语（个人在童年时期学习的第一语言）。殖民者还重新命名了他们“发现”的地方 [Wilson, 2018]。此类行为严重损害了加拿大原住民语言的延续性，一些语言被认为是“濒危的”，因为很少有人报告使用它们。要了解更多信息，请参阅《加拿大国家地理》的文章“绘制加拿大原住民语言地图” [Walker, 2017]、《他们为孩子而来：加拿大、原住民和寄宿学校》 [Truth and Reconciliation Commission of Canada, 2012] 以及加拿大真相与和解委员会的《行动呼吁》 [Truth and Reconciliation Commission of Canada, 2015]。

![加拿大地图。](img/5b368d32226263d46af1c79e942ab764_22_0.png)

图 1.1 加拿大地图。

## 1.3. 加拿大语言数据集

本章我们将研究的数据集来自 `canlang` R 数据包<sup>1</sup> [Timbers, 2020]，其中包含了2016年加拿大人口普查期间收集的人口语言数据 [Statistics Canada, 2016]。该数据记录了214种语言，每种语言有六个不同的属性：

1. `category`：高级语言类别，描述该语言是加拿大官方语言、原住民（即土著）语言，还是非官方且非原住民语言。
2. `language`：语言的名称。
3. `mother_tongue`：报告该语言为母语的加拿大居民人数。母语通常定义为一个人自出生起就接触的语言。
4. `most_at_home`：报告该语言为家中最常用语言的加拿大居民人数。
5. `most_at_work`：报告该语言为工作中最常用语言的加拿大居民人数。
6. `lang_known`：报告通晓该语言的加拿大居民人数。

根据人口普查，有超过60种原住民语言被报告在加拿大使用。假设我们想知道哪些语言最常见；那么我们可能会提出以下问题，并希望用我们的数据来回答：

> 2016年，加拿大最常被报告为母语的十种原住民语言是哪些，每种语言有多少人使用？

**注意：** 没有对数据和问题领域的深刻理解，就无法进行数据科学。在本书中，我们简化了示例中使用的数据集，以专注于方法和基本概念。但在现实生活中，你不能也不应该在没有领域专家的情况下实践数据科学。或者，在你自己的专业领域实践数据科学是很常见的。请记住，当你处理数据时，思考数据是*如何*收集的至关重要，这会影响你能得出的结论。如果你的数据有偏差，那么你的结果也会有偏差。

<sup>1</sup>https://ttimbers.github.io/canlang/

## 1.4 提出问题

每一个好的数据分析都始于一个*问题*——就像上面那个——你旨在用数据来回答。事实上，关于数据实际上有几种不同*类型*的问题：描述性、探索性、预测性、推断性、因果性和机制性，所有这些都在表1.1中定义。[Leek and Peng, 2015; Peng and Matsui, 2015] 尽早仔细地在分析中提出问题——并正确识别它属于哪种类型——将指导你的整体分析方法以及适当工具的选择。

表1.1 数据分析问题的类型。

| 问题类型 | 描述 | 示例 |
|---|---|---|
| 描述性 | 询问数据集的汇总特征而不进行解释（即报告一个事实）的问题。 | 加拿大每个省和地区有多少人居住？ |
| 探索性 | 询问单个数据集中是否存在模式、趋势或关系的问题。通常用于为未来研究提出假设。 | 在收集的2000名加拿大居民数据中，政党投票是否随财富指标而变化？ |
| 预测性 | 询问预测个体（人或物）的测量值或标签的问题。重点是什么能预测某个结果，而不是什么导致了结果。 | 某人在下一次加拿大选举中会投票给哪个政党？ |
| 推断性 | 寻找单个数据集中的模式、趋势或关系**并**询问这些发现对更广泛人群的适用性量化的问题。 | 对于所有生活在加拿大的人，政党投票是否随财富指标而变化？ |
| 因果性 | 询问在更广泛人群中，平均而言，改变一个因素是否会导致另一个因素变化的问题。 | 财富是否导致在加拿大选举中投票给某个政党？ |
| 机制性 | 询问观察到的模式、趋势或关系的底层机制的问题（即它是如何发生的？） | 财富如何导致在加拿大选举中投票给某个政党？ |

## 1.4. 提出问题

在本书中，你将学习回答前四种类型问题的技术：描述性、探索性、预测性和推断性；因果性和机制性问题超出了本书的范围。特别是，你将学习如何应用以下分析工具：

1.  **汇总：** 计算和报告与数据集相关的聚合值。汇总最常用于回答描述性问题，偶尔也有助于回答探索性问题。例如，你可以使用汇总来回答以下问题：*这个数据集中跑步者的平均比赛时间是多少？* 汇总工具在第2章和第3章中有详细介绍，但在全书中会经常出现。
2.  **可视化：** 以图形方式绘制数据。可视化通常用于回答描述性和探索性问题，但在回答表1.1中的所有类型问题时都起着关键的辅助作用。例如，你可以使用可视化来回答以下问题：*这个数据集中跑步者的比赛时间与年龄之间是否存在任何关系？* 这在第4章中有详细介绍，但在全书中也会经常出现。
3.  **分类：** 预测新观测值的类别或分类。分类用于回答预测性问题。例如，你可以使用分类来回答以下问题：*给定肿瘤的平均细胞面积和周长测量值，该肿瘤是良性还是恶性？* 分类在第5章和第6章中介绍。
4.  **回归：** 预测新观测值的定量值。回归也用于回答预测性问题。例如，你可以使用回归来回答以下问题：*一个20岁、体重50公斤的跑步者的比赛时间会是多少？* 回归在第7章和第8章中介绍。
5.  **聚类：** 在数据集中发现先前未知/未标记的子组。聚类通常用于回答探索性问题。例如，你可以使用聚类来回答以下问题：*在亚马逊上，哪些产品经常被一起购买？* 聚类在第9章中介绍。
6.  **估计：** 从一个大群体中抽取少量项目的测量值，并对该大群体的平均值或比例进行良好的猜测。估计用于回答推断性问题。例如，你可以使用估计来回答以下问题：*给定对100名加拿大人手机拥有情况的调查，整个加拿大人口中拥有安卓手机的比例是多少？* 估计在[第10章](#)中介绍。

参考[表1.1](#)，我们关于原住民语言的问题是一个*描述性问题*的例子：我们正在总结数据集的特征，而没有进一步的解释。并且参考上面的列表，看起来我们应该使用可视化，也许还有一些汇总来回答这个问题。因此，在本章的剩余部分，我们将致力于制作一个可视化图表，展示根据2016年人口普查，加拿大最常见的十种原住民语言及其相关计数。

## 1.5 加载表格数据集

数据集的核心本质是数字和字符的结构化集合。除此之外，真的没有严格的规则；数据集可以有多种形式。然而，你在野外可能遇到的最常见的数据集形式是*表格数据*。想想Microsoft Excel中的电子表格：表格数据是矩形的，类似于电子表格，如[图1.2](#)所示。在本书中，我们将主要关注表格数据。

由于我们在本书中使用Python进行数据分析，我们的第一步是将数据加载到Python中。当我们把表格数据加载到Python中时，它被表示为一个*数据框*对象。[图1.2](#)显示Python数据框与电子表格非常相似。我们将行称为**观测值**；这些是我们收集数据的单个对象。在[图1.2](#)中，观测值是语言。我们将列称为**变量**；这些是每个观测值的特征。在[图1.2](#)中，变量是语言的类别、名称、母语使用者人数等。

我们将学习如何作为数据框加载到Python中的第一种数据文件是*逗号分隔值*格式（简称`.csv`）。这些文件的名称以`.csv`结尾，可以使用常见的电子表格程序（如Microsoft Excel和Google Sheets）打开和保存。例如，名为`can_lang.csv`的`.csv`文件包含在本书的代码中[^2]。如果我们用纯文本编辑器（像记事本这样的程序，只显示文本而没有格式）打开这个数据，我们会看到每一行都在自己的行上，表格中的每个条目都用逗号分隔：

[^2]: https://github.com/UBC-DSCI/introduction-to-datascience-python/tree/main/source/data

## 1.5. 加载表格数据集

![](img/5b368d32226263d46af1c79e942ab764_27_0.png)

![](img/5b368d32226263d46af1c79e942ab764_27_1.png)

**图 1.2** 电子表格与 Python 数据框的对比。

```
category,language,mother_tongue,most_at_home,most_at_work,lang_known
Aboriginal languages,"Aboriginal languages, n.o.s.",590,235,30,665
Non-Official & Non-Aboriginal languages,Afrikaans,10260,4785,85,23415
Non-Official & Non-Aboriginal languages,"Afro-Asiatic languages, n.i.e.",1150,445,10,2775
Non-Official & Non-Aboriginal languages,Akan (Twi),13460,5985,25,22150
Non-Official & Non-Aboriginal languages,Albanian,26895,13135,345,31930
Aboriginal languages,"Algonquian languages, n.i.e.",45,10,0,120
Aboriginal languages,Algonquin,1260,370,40,2480
Non-Official & Non-Aboriginal languages,American Sign Language,2685,3020,1145,21
Non-Official & Non-Aboriginal languages,Amharic,22465,12785,200,33670
```

要将这些数据加载到 Python 中以便进行处理（例如，执行分析或创建数据可视化），我们需要使用一个*函数*。函数是 Python 中的一个特殊词汇，它接收指令（我们称之为*参数*）并执行某些操作。我们将用于将 .csv 文件加载到 Python 中的函数叫做 `read_csv`。在其最基本的用例中，`read_csv` 期望数据文件：

-   包含列名（或*表头*），
-   使用逗号 (,) 分隔各列，并且

![](img/5b368d32226263d46af1c79e942ab764_28_0.png)

**图 1.3** `read_csv` 函数的语法。

-   没有行名。

下面你将看到使用 `read_csv` 函数将数据加载到 Python 中的代码。请注意，`read_csv` 函数并未包含在 Python 的基础安装中，这意味着它不是安装 Python 后即可使用的主要函数之一。因此，你需要先从其他地方加载它才能使用。我们将从一个叫做 Python *包*的地方加载它。Python 包是一个函数集合，一旦加载，就可以在 Python 内置包函数之外使用。特别是 `read_csv` 函数，可以通过使用 `import` 命令加载 pandas Python 包³ [The Pandas Development Team, 2020, Wes McKinney, 2010] 来使其可访问。`pandas` 包包含许多函数，我们将在本书中使用它们来加载、清理、整理和可视化数据。

```python
import pandas as pd
```

这个命令有两部分。第一部分是 `import pandas`，它加载 `pandas` 包。第二部分是 `as pd`，它为 `pandas` 包赋予了一个更短的*别名*（另一个名字）`pd`。我们现在可以通过编写 `pd.read_csv` 来使用 `read_csv` 函数，即包名，然后一个点，然后是函数名。你可以理解为什么我们给 `pandas` 一个更短的别名；如果我们必须在每个要使用的函数前都输入 `pandas`，我们的代码会变得更长且更难阅读。

现在 `pandas` 包已加载，我们可以通过向 `read_csv` 函数传递一个参数来使用它：文件名 "can_lang.csv"。我们必须在文件名以及我们在代码中使用的其他字母和单词周围加上引号，以将其与构成 Python 编程语言的特殊词汇（如函数！）区分开来。文件名是我们需要提供的唯一参数，因为我们的文件满足了 `read_csv` 函数在默认用例中期望的所有其他条件。图 1.3 描述了我们如何使用 `read_csv` 将数据读入 Python。

³https://pypi.org/project/pandas/

## 1.6. 在 Python 中命名事物

```python
pd.read_csv("data/can_lang.csv")
```

| | category | language |
|---|---|---|
| 0 | Aboriginal languages | Aboriginal languages, n.o.s. |
| 1 | Non-Official & Non-Aboriginal languages | Afrikaans |
| 2 | Non-Official & Non-Aboriginal languages | Afro-Asiatic languages, n.i.e. |
| 3 | Non-Official & Non-Aboriginal languages | Akan (Twi) |
| 4 | Non-Official & Non-Aboriginal languages | Albanian |
| ... | ... | ... |
| 209 | Non-Official & Non-Aboriginal languages | Wolof |
| 210 | Aboriginal languages | Woods Cree |
| 211 | Non-Official & Non-Aboriginal languages | Wu (Shanghainese) |
| 212 | Non-Official & Non-Aboriginal languages | Yiddish |
| 213 | Non-Official & Non-Aboriginal languages | Yoruba |

| | mother_tongue | most_at_home | most_at_work | lang_known |
|---|---|---|---|---|
| 0 | 590 | 235 | 30 | 665 |
| 1 | 10260 | 4785 | 85 | 23415 |
| 2 | 1150 | 445 | 10 | 2775 |
| 3 | 13460 | 5985 | 25 | 22150 |
| 4 | 26895 | 13135 | 345 | 31930 |
| ... | ... | ... | ... | ... |
| 209 | 3990 | 1385 | 10 | 8240 |
| 210 | 1840 | 800 | 75 | 2665 |
| 211 | 12915 | 7650 | 105 | 16530 |
| 212 | 13555 | 7085 | 895 | 20985 |
| 213 | 9080 | 2615 | 15 | 22415 |

[214 行 x 6 列]

## 1.6 在 Python 中命名事物

当我们使用 `read_csv` 加载 2016 年加拿大人口普查语言数据时，我们没有给这个数据框命名。因此，数据只是打印在屏幕上，我们无法对其进行任何其他操作。这不太有用。更有用的是给 `read_csv` 输出的数据框一个名称，以便我们稍后可以引用它进行分析和可视化。

在 Python 中为值分配名称的方法是通过*赋值符号* =。在赋值符号的左侧放置你想要使用的名称，在赋值符号的右侧放置你希望该名称引用的值。名称可以用来引用 Python 中的几乎所有事物，例如数字、单词（也称为字符*字符串*）和数据框。下面，我们将 `my_number` 设置为 3（1+2 的结果），并将 `name` 设置为字符串 "Alice"。

```python
my_number = 1 + 2
name = "Alice"
```

请注意，当我们使用赋值符号 = 在 Python 中命名某物时，我们不需要在我们创建的名称周围加上引号。这是因为我们正式地告诉 Python，这个特殊词汇表示右侧任何内容的值。只有作为赋值符号右侧值的字符和单词——例如，我们之前指定的文件名 "data/can_lang.csv"，或上面的 "Alice"——才需要加上引号。

进行赋值后，我们可以在其值的位置使用我们创建的特殊名称单词。例如，如果我们稍后想对值 3 做些什么，我们可以直接使用 `my_number` 代替。让我们尝试将 2 加到 `my_number`；你会看到 Python 只是将其解释为将 2 和 3 相加：

```python
my_number + 2
```

```
5
```

对象名称可以由字母、数字和下划线 (_) 组成。其他符号将不起作用，因为它们在 Python 中有自己的含义。例如，- 是减法符号；如果我们尝试使用 - 符号分配一个名称，Python 会报错，我们将得到一个错误。

```python
my-number = 1
```

```
SyntaxError: cannot assign to expression here. Maybe you meant '==' instead of '='?
```

Python 中命名对象有某些约定。在命名对象时，我们建议仅使用小写字母、数字和下划线 _ 来分隔名称中的单词。Python 区分大小写，这意味着 `Letter` 和 `letter` 在 Python 中将是两个不同的对象。你还应该尝试给你的对象起有意义的名称。例如，你可以将一个数据框命名为 `x`。然而，使用更有意义的术语，如 `language_data`，将帮助你记住代码中每个名称代表什么。我们建议遵循 *PEP 8* [Guido van Rossum, 2001] 中概述的 **PEP 8** 命名约定。现在让我们使用赋值符号为从 `read_csv` 得到的 2016 年加拿大人口普查语言数据框赋予名称 `can_lang`。

```python
can_lang = pd.read_csv("data/can_lang.csv")
```

⁴https://peps.python.org/pep-0008/

等一下，这次什么都没发生。我们的数据在哪里？实际上，发生了一些事情：数据已被加载，现在与名称 `can_lang` 关联。我们可以使用该名称来访问数据框并对其进行操作。例如，我们可以输入数据框的名称来打印前几行和后几行。三个点 (...) 表示还有未打印的额外行。你还会看到观测值（即行）和变量（即列）的数量打印在数据框下方（本例中为 214 行和 6 列）。像这样打印数据框的几行是快速了解其内容的便捷方法。

```python
can_lang
```

| | category | language |
|---|---|---|
| 0 | Aboriginal languages | Aboriginal languages, n.o.s. |
| 1 | Non-Official & Non-Aboriginal languages | Afrikaans |
| 2 | Non-Official & Non-Aboriginal languages | Afro-Asiatic languages, n.i.e. |
| 3 | Non-Official & Non-Aboriginal languages | Akan (Twi) |
| 4 | Non-Official & Non-Aboriginal languages | Albanian |
| ... | ... | ... |
| 209 | Non-Official & Non-Aboriginal languages | Wolof |
| 210 | Aboriginal languages | Woods Cree |
| 211 | Non-Official & Non-Aboriginal languages | Wu (Shanghainese) |
| 212 | Non-Official & Non-Aboriginal languages | Yiddish |
| 213 | Non-Official & Non-Aboriginal languages | Yoruba |

| | mother_tongue | most_at_home | most_at_work | lang_known |
|---|---|---|---|---|
| 0 | 590 | 235 | 30 | 665 |
| 1 | 10260 | 4785 | 85 | 23415 |
| 2 | 1150 | 445 | 10 | 2775 |
| 3 | 13460 | 5985 | 25 | 22150 |
| 4 | 26895 | 13135 | 345 | 31930 |
| ... | ... | ... | ... | ... |
| 209 | 3990 | 1385 | 10 | 8240 |
| 210 | 1840 | 800 | 75 | 2665 |
| 211 | 12915 | 7650 | 105 | 16530 |
| 212 | 13555 | 7085 | 895 | 20985 |
| 213 | 9080 | 2615 | 15 | 22415 |

[214 行 x 6 列]

## 1.7 使用 [] 和 loc[] 创建数据框的子集

现在我们已经将数据加载到 Python 中，我们可以开始整理数据，以找出 2016 年加拿大最常被报告为母语的十种原住民语言。具体来说，我们想要构建一个表格，其中包含 `mother_tongue` 列中计数最大的十种原住民语言。第一步是从我们的 `can_lang` 数据中提取

## 1.7. 使用 [] 和 loc[] 创建数据框的子集

第一步是筛选出仅对应原住民语言的行，第二步是仅保留 `language` 和 `mother_tongue` 列。`pandas` 数据框上的 `[]` 和 `loc[]` 操作将在此处帮助我们。`[]` 允许你获取数据框行的子集（即*筛选*），或获取数据框列的子集（即*选择*）。`loc[]` 操作允许你同时筛选行*和*选择列。我们将首先研究使用 `[]` 操作筛选行和选择列，然后在分析原住民语言数据时使用 `loc[]` 来同时完成这两项操作。

> **注意：** `pandas` 中的 `[]` 和 `loc[]` 操作及相关操作，比我们在本章中描述的要强大得多。你将在[第 3 章](#chapter-3)中学习更复杂的数据框索引方法。

### 1.7.1 使用 [] 筛选行

查看上面的 `can_lang` 数据，我们看到 `category` 列包含不同的语言高级类别，包括“Aboriginal languages”（原住民语言）、“Non-Official & Non-Aboriginal languages”（非官方及非原住民语言）和“Official languages”（官方语言）。为了回答我们的问题，我们希望筛选数据集，将注意力限制在“Aboriginal languages”类别中的语言。

我们可以使用 `[]` 操作从数据框中获取具有所需值的行子集。图 1.4 显示了使用 `[]` 操作筛选行所需的语法。首先，我们输入数据框的名称——这里是 `can_lang`——后跟方括号。在方括号内，我们编写一个*逻辑语句*，用于筛选行。逻辑语句对数据框中的每一行求值为 `True` 或 `False`；`[]` 操作仅保留那些逻辑语句求值为 `True` 的行。例如，在我们的分析中，我们只对保留“Aboriginal languages”高级类别中的语言感兴趣。我们可以使用*等值运算符* `==` 将 `category` 列的值——表示为 `can_lang["category"]`——与值“Aboriginal languages”进行比较。你将在[第 3 章](#chapter-3)中学习许多其他类型的逻辑语句。类似于我们加载数据文件并在文件名周围加引号，这里我们需要在“Aboriginal languages”和“category”周围都加上引号。使用引号告诉 Python 这是一个*字符串值*（例如，列名或单词数据），而不是构成 Python 编程语言的特殊单词之一，也不是我们已经在编写的代码中赋予对象的名称之一。

![](img/5b368d32226263d46af1c79e942ab764_33_0.png)

图 1.4 使用 [] 操作筛选行的语法。

> 注意：在 Python 中，单引号 (') 和双引号 (") 通常被视为相同。因此，我们本可以写 'Aboriginal languages' 而不是 "Aboriginal languages"，或者写 'category' 而不是 "category"。你可以自己尝试两种写法。

此操作返回一个数据框，该数据框包含输入数据框的所有列，但仅包含我们在逻辑语句中要求的、对应于原住民语言的那些行。

```python
can_lang[can_lang["category"] == "Aboriginal languages"]
```

| | category | language | mother_tongue | most_at_home | most_at_work | lang_known |
|---|---|---|---|---|---|---|
| 0 | Aboriginal languages | Aboriginal languages, n.o.s. | 590 | 235 | 30 | 665 |
| 5 | Aboriginal languages | Algonquian languages, n.i.e. | 45 | 10 | 0 | 120 |
| 6 | Aboriginal languages | Algonquin | 1260 | 370 | 40 | 2480 |
| 12 | Aboriginal languages | Athabaskan languages, n.i.e. | 50 | 10 | 0 | 85 |
| 13 | Aboriginal languages | Atikamekw | 6150 | 5465 | 1100 | 6645 |
| ... | ... | ... | ... | ... | ... | ... |
| 191 | Aboriginal languages | Thompson (Ntlakapamux) | 335 | 20 | 0 | 450 |
| 195 | Aboriginal languages | Tlingit | 95 | 0 | 10 | 260 |
| 196 | Aboriginal languages | Tsimshian | 200 | 30 | 10 | 410 |
| 206 | Aboriginal languages | Wakashan languages, n.i.e. | 10 | 0 | 0 | 25 |
| 210 | Aboriginal languages | Woods Cree | 1840 | 800 | 75 | 2665 |

[67 行 x 6 列]

![](img/5b368d32226263d46af1c79e942ab764_34_0.png)

图 1.5 使用 [] 操作选择列的语法。

### 1.7.2 使用 [] 选择列

我们也可以使用 [] 操作从数据框中选择列。图 1.5 显示了选择列所需的语法。我们再次首先输入数据框的名称——这里是 `can_lang`——后跟方括号。在方括号内，我们提供一个列名的*列表*。在 Python 中，我们使用方括号表示*列表*，其中每个项目用逗号 (,) 分隔。因此，如果我们只对从原始 `can_lang` 数据框中选择 `language` 和 `mother_tongue` 列感兴趣，我们将包含这两个列名的列表 ["language", "mother_tongue"] 放入 [] 操作的方括号内。

此操作返回一个数据框，该数据框包含输入数据框的所有行，但仅包含我们在选择列表中命名的那些列。

```python
can_lang[["language", "mother_tongue"]]
```

| | language | mother_tongue |
|---|---|---|
| 0 | Aboriginal languages, n.o.s. | 590 |
| 1 | Afrikaans | 10260 |
| 2 | Afro-Asiatic languages, n.i.e. | 1150 |
| 3 | Akan (Twi) | 13460 |
| 4 | Albanian | 26895 |
| ... | ... | ... |
| 209 | Wolof | 3990 |
| 210 | Woods Cree | 1840 |
| 211 | Wu (Shanghainese) | 12915 |
| 212 | Yiddish | 13555 |
| 213 | Yoruba | 9080 |

[214 行 x 2 列]

### 1.7.3 使用 loc[] 筛选行和选择列

[] 操作仅在你想要筛选行*或*选择列时使用；它不能同时执行这两个操作。但为了在本章中回答我们最初的数据分析问题，我们需要*既*筛选原住民语言的行，*又*选择 `language` 和 `mother_tongue` 列。幸运的是，`pandas` 提供了 `loc[]` 操作，它让我们可以做到这一点。其语法与我们已经

![](img/5b368d32226263d46af1c79e942ab764_35_0.png)

图 1.6 使用 `loc[]` 操作筛选行和选择列的语法。

介绍的 [] 操作非常相似：我们本质上将之前的行筛选和列选择步骤结合起来。具体来说，我们首先写数据框的名称——再次是 can_lang——然后跟上 .loc[] 操作。在方括号内，我们写出行筛选的逻辑语句，然后是一个逗号，接着是我们要选择的列的列表（图 1.6）。

```python
aboriginal_lang = can_lang.loc[can_lang["category"] == "Aboriginal languages", ["language", "mother_tongue"]]
```

在这个代码示例中，有一件非常重要的事情需要注意。首先，我们通过编写 `can_lang.loc[]` 在 `can_lang` 数据框上使用了 `loc[]` 操作——先是数据框名称，然后是一个点，接着是 `loc[]`。又是那个点。如果你回忆一下，本章前面我们使用了 `pandas`（别名为 `pd`）的 `read_csv` 函数，并编写了 `pd.read_csv`。这个点意味着左边的东西（`pd`，即 `pandas` 包）*提供*了右边的东西（`read_csv` 函数）。对于 `can_lang.loc[]`，左边的东西（`can_lang` 数据框）*提供*了右边的东西（`loc[]` 操作）。在 Python 中，包（如 `pandas`）*和*对象（如我们的 `can_lang` 数据框）都可以提供函数和其他对象，我们使用点语法来访问它们。

> **注意：** 关于术语的说明：当一个对象 `obj` 使用点语法提供一个函数 `f`（如 `obj.f()`）时，有时我们称该函数 `f` 为 `obj` 的*方法*或 `obj` 上的*操作*。类似地，当一个对象 `obj` 使用点语法提供另一个对象 `x`（如 `obj.x`）时，有时我们称对象 `x` 为 `obj` 的*属性*。我们将在整本书中使用所有这些术语，因为你会看到它们在社区中被普遍使用。而且，仅仅因为我们程序员喜欢毫无理由地制造混淆：当指代来自包（如 `pandas`）的函数和对象时，我们*不*使用“方法”、“操作”或“属性”这些术语。因此，例如，`pd.read_csv` 通常只被称为一个函数，而不是方法或操作，即使它使用了点语法。

此时，如果我们操作正确，`aboriginal_lang` 应该是一个数据框，其中*仅*包含类别为“Aboriginal languages”的行，并且*仅*包含 `language` 和 `mother_tongue` 两列。在数据分析的每一步，通过打印结果来检查输出是一个良好的实践。

```
aboriginal_lang
```

```
          language  mother_tongue
0   Aboriginal languages, n.o.s.            590
5   Algonquian languages, n.i.e.             45
6              Algonquian            1260
12  Athabaskan languages, n.i.e.             50
13             Atikamekw            6150
..                  ...              ...
191  Thompson (Ntlakapamux)             335
195              Tlingit              95
196            Tsimshian             200
206  Wakashan languages, n.i.e.             10
210             Woods Cree            1840

[67 rows x 2 columns]
```

我们可以看到，原始的 `can_lang` 数据集包含214行，具有多种 `category`。而数据框 `aboriginal_lang` 仅包含67行，并且看起来只包含原住民语言。因此，`loc[]` 操作似乎给出了我们想要的结果。

## 1.8 使用 `sort_values` 和 `head` 按排序值选择行

我们已经使用了数据框上的 `[]` 和 `loc[]` 操作，获得了数据集中仅包含原住民语言及其相关计数的表格。然而，我们想知道使用频率最高的**十种**语言。作为下一步，我们将按 `mother_tongue` 列的值从大到小排序，然后仅提取前10行。这就是 `sort_values` 和 `head` 函数派上用场的地方。

`sort_values` 函数允许我们按特定列的值对数据框的行进行排序。我们需要通过 `by` 参数指定要排序的列名。由于我们想选择作为母语报告频率最高的十种原住民语言，我们将使用 `sort_values` 函数按 `mother_tongue` 列对 `selected_lang` 数据框的行进行排序。我们希望按降序（从大到小）排列行，因此我们将 `ascending` 参数指定为 `False`（图1.7）。

![](img/5b368d32226263d46af1c79e942ab764_37_0.png)

```
arranged_lang = aboriginal_lang.sort_values(by="mother_tongue", ascending=False)
arranged_lang
```

| | language | mother_tongue |
|---|---|---|
| 40 | Cree, n.o.s. | 64050 |
| 89 | Inuktitut | 35210 |
| 138 | Ojibway | 17885 |
| 137 | Oji-Cree | 12855 |
| 48 | Dene | 10700 |
| ... | ... | ... |
| 5 | Algonquian languages, n.i.e. | 45 |
| 32 | Cayuga | 45 |
| 179 | Squamish | 40 |
| 90 | Iroquoian languages, n.i.e. | 35 |
| 206 | Wakashan languages, n.i.e. | 10 |

[67 rows x 2 columns]

接下来，我们将通过仅选择 `arranged_lang` 数据框的前10行来获取最常见的十种原住民语言。我们使用 `head` 函数并指定参数 `10` 来完成此操作。

```
ten_lang = arranged_lang.head(10)
ten_lang
```

| | language | mother_tongue |
|---|---|---|
| 40 | Cree, n.o.s. | 64050 |
| 89 | Inuktitut | 35210 |
| 138 | Ojibway | 17885 |
| 137 | Oji-Cree | 12855 |
| 48 | Dene | 10700 |
| 125 | Montagnais (Innu) | 10235 |
| 119 | Mi'kmaq | 6690 |
| 13 | Atikamekw | 6150 |
| 149 | Plains Cree | 3065 |
| 180 | Stoney | 3025 |

## 1.9 添加和修改列

回想一下，我们的数据分析问题涉及的是将报告频率最高的十种原住民语言作为母语的加拿大人的*数量*，而 `ten_lang` 数据框确实包含了这些数量……但是，看到这些数字，我们可能对与每个数量相关的加拿大人口*百分比*产生了好奇。在回答第一个问题的过程中，提出新的数据分析问题是很常见的——所以不要害怕，大胆探索。为了顺便回答这个小问题，我们需要将 `mother_tongue` 列中的每个计数除以2016年人口普查的加拿大总人口——即35,151,728——然后乘以100。我们可以使用代码 `100 * ten_lang["mother_tongue"] / canadian_population` 来执行此计算。然后，要将结果存储在新列中（或覆盖现有列），我们指定要创建的新列（或要修改的旧列）的名称，然后是赋值符号 `=`，最后是要存储在该列中的计算。在这种情况下，我们将选择创建一个名为 `mother_tongue_percent` 的新列。

> **注意：** 您将在下面看到，我们在Python中将加拿大人口写为 `35_151_728`。下划线（`_`）只是为了提高可读性，不影响Python对数字的解释。换句话说，`35151728` 和 `35_151_728` 在Python中被视为相同，尽管后者清晰得多。

```
canadian_population = 35_151_728
ten_lang["mother_tongue_percent"] = 100 * ten_lang["mother_tongue"] / canadian_population
ten_lang
```

| | language | mother_tongue | mother_tongue_percent |
|---|---|---|---|
| 40 | Cree, n.o.s. | 64050 | 0.182210 |
| 89 | Inuktitut | 35210 | 0.100166 |
| 138 | Ojibway | 17885 | 0.050879 |
| 137 | Oji-Cree | 12855 | 0.036570 |
| 48 | Dene | 10700 | 0.030439 |
| 125 | Montagnais (Innu) | 10235 | 0.029117 |
| 119 | Mi'kmaq | 6690 | 0.019032 |
| 13 | Atikamekw | 6150 | 0.017496 |
| 149 | Plains Cree | 3065 | 0.008719 |
| 180 | Stoney | 3025 | 0.008606 |

`ten_lang_percent` 数据框显示，`ten_lang` 数据框中的十种原住民语言作为母语的使用者占加拿大人口的0.008%到0.18%之间。

## 1.10 使用链式调用和多行表达式组合步骤

我们花了3个步骤才找到2016年加拿大报告频率最高的十种原住民母语。从 `can_lang` 数据框开始，我们：

- 1) 使用 `loc` 过滤行，仅保留原住民语言类别，并选择 `language` 和 `mother_tongue` 列，
- 2) 使用 `sort_values` 按 `mother_tongue` 降序对行进行排序，以及
- 3) 使用 `head` 仅获取前10个值。

执行这些步骤的一种方法是编写多行代码，并在过程中存储临时的中间对象。

```
aboriginal_lang = can_lang.loc[can_lang["category"] == "Aboriginal languages", ["language", "mother_tongue"]]
arranged_lang_sorted = aboriginal_lang.sort_values(by="mother_tongue", ascending=False)
ten_lang = arranged_lang_sorted.head(10)
```

你可能会觉得这段代码难以阅读。你没有错；确实如此。这里有两个主要的可读性问题。首先，每行代码都很长。很难跟踪调用了哪些方法以及使用了哪些参数。其次，每行都引入了一个新的临时对象。在这种情况下，`aboriginal_lang` 和 `arranged_lang_sorted` 都只是生成 `ten_lang` 数据框过程中的临时结果。这使得代码难以阅读，因为必须追踪每个临时对象的去向，也难以理解，因为引入许多命名对象也暗示了它们的重要性，而实际上它们只是中间步骤。按顺序调用多个方法来处理数据框的需求相当普遍，因此这是一个需要解决的重要问题。

为了解决第一个问题，我们实际上可以将上面的长表达式拆分成多行。虽然在大多数情况下，Python中的单个表达式必须包含在单行代码中，但有少数情况允许我们这样做。让我们使用多行表达式以更易读的格式重写这段代码。

```
aboriginal_lang = can_lang.loc[
    can_lang["category"] == "Aboriginal languages",
    ["language", "mother_tongue"]
]
arranged_lang_sorted = aboriginal_lang.sort_values(
    by="mother_tongue",
    ascending=False
)
ten_lang = arranged_lang_sorted.head(10)
```

这段代码与我们之前展示的代码相同；你可以看到使用了相同的方法和参数序列。但是，当表达式变得冗长且难以处理时，将其拆分成多行可以提高代码的可读性。Python如何知道何时在下一行继续读取单个表达式？对于以 `aboriginal_lang = ...` 开头的行，Python看到该行以左方括号 `[` 结尾，并知道我们的表达式在用相应的右方括号 `]` 关闭之前不能结束。我们放入与之前相同的两个参数，然后在 `["language", "mother_tongue"]` 之后出现相应的右方括号。对于以 `arranged_lang_sorted = ...` 开头的行，Python看到该行以左圆括号 `(` 结尾，并知道表达式在用相应的右圆括号 `)` 关闭之前不能结束。同样，我们使用与之前相同的两个参数，然后在 `ascending=False` 之后立即出现相应的右圆括号。在这两种情况下，Python都会继续读取下一行以确定表达式的其余部分。当然，我们可以将所有代码放在一行中，但将其拆分成多行对代码可读性有很大帮助。

我们仍然需要处理每行代码——即分析中的每一步——都引入一个新的临时对象的问题。为了解决这个问题，我们可以将多个操作*链式*调用在一起，而无需分配中间对象。链式调用的关键思想是，分析中每一步的*输出*都是一个数据框，这意味着你可以直接连续调用操作于每一步输出的方法。这简化了代码并使其更易于阅读。下面的代码演示了多行表达式和链式调用的结合使用。代码现在干净多了，我们得到的 `ten_lang` 数据框与上面杂乱代码中的等效。

```
# obtain the 10 most common Aboriginal languages
ten_lang = (
    can_lang.loc[
        can_lang["category"] == "Aboriginal languages",
        ["language", "mother_tongue"]
    ]
    .sort_values(by="mother_tongue", ascending=False)
    .head(10)
)
```

## 1.10. 使用链式调用和多行表达式组合步骤

```python
ten_lang
```

| | language | mother_tongue |
|---|---|---|
| 40 | 克里语，未另分类 | 64050 |
| 89 | 因纽特语 | 35210 |
| 138 | 奥吉布瓦语 | 17885 |
| 137 | 奥吉-克里语 | 12855 |
| 48 | 德内语 | 10700 |
| 125 | 蒙塔涅语（因努语） | 10235 |
| 119 | 米克马克语 | 6690 |
| 13 | 阿提卡梅克语 | 6150 |
| 149 | 平原克里语 | 3065 |
| 180 | 斯托尼语 | 3025 |

让我们逐块解析这段新代码。上面的代码以左括号 `(` 开头，因此 Python 知道要继续读取后续行，直到找到对应的右括号 `)`。`loc` 方法执行与之前相同的过滤和选择步骤。其后的行以句点（`.`）开头，它将 `loc` 步骤的输出与下一个操作 `sort_values` “链接”起来。由于 `loc` 的输出是一个数据框，我们可以直接对其使用 `sort_values` 方法，而无需先为其命名。这就是下一行 `.sort_values` 所做的。最后，我们再次将 `sort_values` 的输出与 `head` “链接”起来，以请求最常用的 10 种语言。最终，与第一个左括号对应的右括号 `)` 出现在倒数第二行，完成了这个多行表达式。通过链式调用，我们无需创建中间对象，而是将一个操作的输出作为下一个操作的输入。这样做，我们消除了创建和存储中间变量的需要。这可以通过简化代码来提高可读性。

既然我们已经向你展示了链式调用作为存储临时对象和组合代码的替代方案，这是否意味着你*永远*不应该存储临时对象或组合代码？不一定。有时保留临时对象会很方便。例如，你可能会在将数据输入绘图函数之前存储一个临时对象，这样你就可以迭代地更改图表，而无需重新执行所有数据转换。链接多个函数可能会让人不知所措且难以调试；你可能希望在中途存储一个临时对象，以便在继续下一步之前检查你的结果。

## 1.11 使用可视化探索数据

`ten_lang` 表回答了我们最初的数据分析问题。我们完成了吗？嗯，还没有；表格几乎从来不是向受众展示分析结果的最佳方式。即使是只有两列的 `ten_lang` 表也带来了一些困难：例如，你必须非常仔细地查看表格才能了解每种语言使用者的相对数量。当你进行更复杂的分析时，这个问题只会变得更糟。相比之下，*可视化*将以一种更容易理解的格式传达这些信息。可视化是总结信息以帮助你与受众有效沟通的绝佳工具，创建有效的数据可视化是任何数据分析的重要组成部分。在本节中，我们将创建一个可视化图表，展示 2016 年加拿大最常被报告为母语的十种原住民语言，以及每种语言的使用人数。

### 1.11.1 使用 `altair` 创建条形图

在我们的数据集中，我们可以看到 `language` 和 `mother_tongue` 位于不同的列（或变量）中。此外，每种语言对应一行（或一个观测值）。因此，数据处于我们所谓的*整洁数据*格式。整洁数据是一个基本概念，将在本书的后续部分成为重点：`pandas` 的许多函数需要整洁数据，我们即将用于可视化的 `altair` 包也是如此。我们将在[第 3 章](#chapter-3)正式介绍整洁数据。

我们将制作一个条形图来可视化我们的数据。条形图是一种图表，其中条形的长度代表某些值，如计数或比例。我们将使用 `ten_lang` 数据框中的 `mother_tongue` 和 `language` 列来制作条形图。要使用 `altair` 包创建这两个变量的条形图，我们必须指定数据框、将哪些变量放在 x 轴和 y 轴上，以及要创建哪种类型的图表。首先，我们需要导入 `altair` 包。

```python
import altair as alt
```

`altair` 中的基本对象是 `Chart`，它接受一个数据框作为参数：`alt.Chart(ten_lang)`。有了图表对象，我们现在可以指定希望如何可视化数据。我们首先指明希望使用哪种图形*标记*来表示数据。这里我们使用 `Chart.mark_bar` 函数设置图表对象的标记属性，因为我们要创建条形图。接下来，我们需要使用 x 和 y *通道*（代表点的 x 轴和 y 轴位置）来*编码*数据框的变量。我们使用 `encode()` 函数来处理这个问题：我们指定 `language` 列应对应 x 轴，`mother_tongue` 列应对应 y 轴（图 1.8–1.9）。

```python
barplot_mother_tongue = (
    alt.Chart(ten_lang).mark_bar().encode(x="language", y="mother_tongue")
)
```

**图 1.8** 使用 `altair` 制作条形图的语法。
1. 创建一个 altair 图表对象
2. 提供数据框
3. 指定我们要创建条形图
4. 调用 encode 函数指定哪些列对应 x 轴和 y 轴

### 1.11.2 格式化 `altair` 图表

能够可视化我们的数据以帮助回答问题令人兴奋，但我们还没有完成。我们可以（也应该）做更多工作来提高我们创建的数据可视化的可解释性。例如，默认情况下，Python 使用列名作为轴标签。通常这些列名没有提供足够的关于列中变量的信息。我们确实应该用更具信息性的标签替换这个默认值。对于上面的例子，Python 使用列名 `mother_tongue` 作为 y 轴的标签，但大多数人不知道那是什么。即使他们知道，他们也不知道我们如何测量这个变量，或者测量是在哪个人群上进行的。一个写着“母语（加拿大居民人数）”的轴标签会提供更多信息。为了使代码更易于阅读，我们将其分布在多行上，就像我们在上一节使用 pandas 时所做的那样。

在我们使用 `altair` 创建的可视化中添加额外的标签，是改进和完善数据可视化的一种常见且简单的方法。我们可以使用 `alt.X` 和 `alt.Y` 的 `title` 方法为 `altair` 对象中的轴添加标题，使轴标题更具信息性（你将在第 4 章了解更多关于 `alt.X` 和 `alt.Y` 的内容）。同样，由于我们指定的是单词（例如，“母语（加拿大居民人数）”）作为 `title` 方法的参数，我们用引号将它们括起来。我们可以进行许多其他修改来进一步格式化图表，我们将在[第 4 章](Chapter 4)中探讨这些内容。

```python
barplot_mother_tongue = alt.Chart(ten_lang).mark_bar().encode(
    x=alt.X("language").title("Language"),
    y=alt.Y("mother_tongue").title("Mother Tongue (Number of Canadian Residents)")
)
```

结果如[图 1.10](Fig. 1.10)所示。这已经是一个很大的改进。让我们解决[图 1.10](Fig. 1.10)中可视化的下一个主要问题：垂直的 x 轴标签，目前使得阅读不同的语言名称变得困难。一个解决方案是旋转图表，使条形是水平的而不是垂直的。为了实现这一点，我们将交换 x 和 y 坐标轴：

```python
barplot_mother_tongue_axis = alt.Chart(ten_lang).mark_bar().encode(
    x=alt.X("mother_tongue").title("Mother Tongue (Number of Canadian Residents)"),
    y=alt.Y("language").title("Language")
)
```

**图 1.9** 加拿大居民最常报告为母语的十种原住民语言的条形图。

![](img/5b368d32226263d46af1c79e942ab764_45_0.png)

**图 1.10** 加拿大居民最常报告为母语的十种原住民语言的条形图，包含 x 轴和 y 轴标签。请注意，此可视化尚未完成；仍有改进空间。

如图 1.11 所示，这是另一个重大进步。可视化不再存在严重问题。现在需要对其进行精炼，使其更贴合本章前面提出的问题。例如，可以通过根据报告每种语言的加拿大居民数量（而非按字母顺序）来组织条形，使可视化更加清晰。我们可以使用 `sort` 方法对条形进行重新排序，该方法根据 x 轴上的变量值（此处为 `mother_tongue`）对变量（此处为 `language`）进行排序。

```python
ordered_barplot_mother_tongue = alt.Chart(ten_lang).mark_bar().encode(
    x=alt.X("mother_tongue").title("Mother Tongue (Number of Canadian Residents)"),
    y=alt.Y("language").sort("x").title("Language")
)
```

![](img/5b368d32226263d46af1c79e942ab764_46_0.png)

**图 1.11** 加拿大居民最常报告为母语的十种原住民语言的水平条形图。此可视化不再存在严重问题，但可以进一步精炼。

![](img/5b368d32226263d46af1c79e942ab764_46_1.png)

**图 1.12** 加拿大居民最常报告为母语的十种原住民语言的条形图，条形已重新排序。

图 1.12 为我们最初的问题提供了一个非常清晰且组织良好的答案；根据 2016 年加拿大人口普查，我们可以看到十种最常被报告的原住民语言是什么，以及每种语言的使用人数。例如，我们可以看到最常被报告的原住民语言是克里语（未另作说明），有超过 60,000 名加拿大居民将其报告为母语。

注：“n.o.s.”意为“未另作说明”，因此克里语（未另作说明）指的是将克里语报告为母语的个人。在此数据集中，克里语包括以下类别：克里语（未另作说明）、沼泽克里语、平原克里语、林地克里语以及一个“未包含在其他地方的克里语”类别（包括驼鹿克里语、东北克里语和东南克里语）[加拿大统计局，2016]。

### 1.11.3 综合运用

在下面的代码块中，我们将本章的所有内容综合起来，并进行了一些修改。具体来说，我们使用左括号和右括号符号 ( 和 ) 将所有步骤合并为一个跨多行的表达式。我们还在下面许多代码行旁边使用井号 # 提供了注释。当 Python 看到 # 符号时，它会忽略该行中符号之后的所有文本。因此，你可以使用注释向他人解释代码行，或许更重要的是，向未来的自己解释。养成注释代码的习惯以提高其可读性是一个好习惯。

这个练习展示了 Python 的强大功能。在相对较少的代码行中，我们执行了整个数据科学工作流程，并创建了一个高效的数据可视化。我们提出了一个问题，将数据加载到 Python 中，处理了数据（使用 []、loc[]、sort_values 和 head），并创建了一个数据可视化来帮助回答我们的问题（图 1.13）。在本章中，你快速体验了数据科学工作流程；继续阅读接下来的几章，以更详细地了解每个步骤！

```python
# load the data set
can_lang = pd.read_csv("data/can_lang.csv")

# obtain the 10 most common Aboriginal languages
ten_lang = (
    can_lang.loc[can_lang["category"] == "Aboriginal languages", ["language",
    "mother_tongue"]]
    .sort_values(by="mother_tongue", ascending=False)
    .head(10)
)

# create the visualization
ten_lang_plot = alt.Chart(ten_lang).mark_bar().encode(
    x=alt.X("mother_tongue").title("Mother Tongue (Number of Canadian Residents)"),
    y=alt.Y("language").sort("x").title("Language")
)
```

![](img/5b368d32226263d46af1c79e942ab764_48_0.png)

**图 1.13** 加拿大居民最常报告为母语的十种原住民语言的条形图。

## 1.12 访问文档

`pandas` 包（以及更多包！）中有许多 Python 函数，没有人能记住每个函数的作用或必须提供的所有参数。幸运的是，Python 提供了 `help` 函数，它提供了一种简便的方法来快速调出大多数函数的文档。要使用 `help` 函数访问文档，只需将你感兴趣的函数名称作为参数放在 `help` 函数内即可。例如，如果你忘记了 `pd.read_csv` 函数的作用或确切需要传递哪些参数，你可以运行以下代码：

```python
help(pd.read_csv)
```

图 1.14 显示了将弹出的文档，包括函数的高级描述、其参数、每个参数的描述等。请注意，你现在可能会觉得文档中的一些文本有点过于技术性。别担心：随着你学习本书，许多术语将被介绍给你，你将逐渐但肯定地变得更擅长理解和浏览如图 1.14 所示的文档。但请记住，文档不是用来*教授*你关于函数的知识；它只是作为参考，用来*提醒*你关于在其他地方已经学过的函数的不同参数和用法。

### 1.12.1 `pd.read_csv` 的文档

将逗号分隔值 (csv) 文件读入 DataFrame。

还支持可选地迭代或将文件分块。

更多帮助可在 `IO 工具 <https://pandas.pydata.org/pandas-docs/stable/user_guide/io.html>`_ 的在线文档中找到。

参数
============
`filepath_or_buffer` : str, path object or file-like object
    任何有效的字符串路径都是可接受的。字符串可以是 URL。有效的 URL 方案包括 http、ftp、s3、gs 和 file。对于文件 URL，需要主机。本地文件可以是：`file://localhost/path/to/table.csv`。

    如果你想传递路径对象，pandas 接受任何 ``os.PathLike``。

    我们所说的类文件对象是指具有 ``read()`` 方法的对象，例如文件句柄（例如通过内置 ``open`` 函数）或 ``StringIO``。
`sep` : str, default ','
    要使用的分隔符。如果 sep 为 None，C 引擎无法自动检测分隔符，但 Python 解析引擎可以，这意味着将使用后者，并通过 Python 的内置嗅探工具 ``csv.Sniffer`` 自动检测分隔符。此外，长度大于 1 个字符且不同于 ``'\s+'`` 的分隔符将被解释为正则表达式，并且还将强制使用 Python 解析引擎。请注意，正则表达式分隔符容易忽略带引号的数据。正则表达式示例：``'\r\t'``。
`delimiter` : str, default ``None``
    sep 的别名。
`header` : int, list of int, None, default 'infer'
    用作列名和数据起始的行号。默认行为是推断列名：如果未传递名称，则行为与 ``header=0`` 相同，并且列名从文件的第一行推断；如果明确传递了列名，则行为与 ``header=None`` 相同。显式传递 ``header=0`` 以能够替换现有名称。header 可以是一个整数列表，指定列上多级索引的行位置，例如 [0,1,3]。未指定的中间行将被跳过（例如，此示例中的 2 被跳过）。请注意，如果 ``skip_blank_lines=True``，此参数会忽略注释行和空行，因此 ``header=0`` 表示数据的第一行。

**图 1.14** read_csv 函数的文档，包括高级描述、参数列表及其含义等。

如果你在 Jupyter Lab 环境中工作，有一些便利功能可以帮助你查找函数名称和访问文档。首先，你可以使用更简洁的 ? 字符代替 help。因此，例如，要阅读 pd.read_csv 函数的文档，你可以运行以下代码：

```python
?pd.read_csv
```

## 1.13 练习

本章涵盖内容的练习题可在配套的练习题仓库[^5]的“Python and Pandas”行中找到。你可以通过点击“launch binder”按钮在浏览器中启动练习题的交互式版本。你也可以通过点击“view worksheet”预览练习题的非交互式版本。如果你选择下载练习题并在自己的机器上运行，请务必遵循第13章中关于计算机设置的说明。这将确保练习题提供的自动反馈和指导能够按预期工作。

[^5] https://worksheets.python.datasciencebook.ca

# 2

# 从本地和网络读取数据

## 2.1 概述

在本章中，你将学习如何从本地设备（例如你的笔记本电脑）和网络将各种格式的表格数据读入Python。“读取”（或“加载”）是将数据（存储为纯文本、数据库、HTML等）转换为Python可以轻松访问和操作的对象（例如数据框）的过程。因此，读取数据是任何数据分析的入口；除非你先加载数据，否则无法分析数据。并且由于存储数据的方式多种多样，将数据读入Python的方式也同样多样。你前期在匹配数据读取方法与数据类型上花费的时间越多，你在重新格式化、清洗和整理数据（所有数据分析的第二步）上需要投入的时间就越少。这就像在跑步前确保鞋带系好，以免之后绊倒。

## 2.2 章节学习目标

在本章结束时，读者将能够做到以下几点：

- 定义路径类型并使用它们来定位文件：
    - 绝对文件路径
    - 相对文件路径
    - 统一资源定位符（URL）
- 使用以下方法从各种类型的路径将数据读入Python：
    - `read_csv`
    - `read_excel`
- 比较和对比 `read_csv` 和 `read_excel`。
- 描述何时使用以下 `read_csv` 函数参数：
    - `skiprows`
    - `sep`
    - `header`
    - `names`
- 选择合适的 `read_csv` 函数参数，将给定的纯文本表格数据集加载到Python中。
- 使用 `rename` 函数重命名数据框中的列。
- 使用 pandas 包的 `read_excel` 函数和参数，将Excel文件中的工作表加载到Python中。
- 使用 `ibis` 包中的函数处理数据库：
    - 使用 `connect` 连接到数据库。
    - 使用 `list_tables` 列出数据库中的表。
    - 使用 `table` 创建对数据库表的引用。
    - 使用 `execute` 将数据从数据库引入Python。
- 使用 `to_csv` 将数据框保存为 `.csv` 文件。
- *（可选）* 通过网络爬虫和应用程序编程接口（API）从网络获取数据：
    - 使用 `BeautifulSoup` 包从URL读取HTML源代码。
    - 使用 `requests` 包从NASA“每日天文图片”读取数据。
    - 比较从纯文本文件（例如 `.csv`）下载表格数据、通过API访问数据以及从网站爬取HTML源代码。

DOI: [10.1201/9781003438397-2](https://doi.org/10.1201/9781003438397-2)

## 2.3 绝对和相对文件路径

本章将讨论我们可以用来将数据导入Python的不同函数，但在讨论*如何*使用这些函数将数据读入Python之前，我们首先需要讨论数据*存放的位置*。当你将数据集加载到Python中时，你首先需要告诉Python这些文件存放的位置。文件可能存放在你的计算机上（*本地*），也可能存放在互联网上的某个地方（*远程*）。

文件在你计算机上存放的位置被称为其“路径”。你可以将路径想象为指向文件的指引。路径有两种：*相对*路径和*绝对*路径。相对路径表示文件相对于你计算机上*当前工作目录*（即“你当前所在的位置”）的位置。另一方面，绝对路径表示文件相对于计算机文件系统基础（或*根*）文件夹的位置，无论你当前在何处工作。

假设我们计算机的文件系统如图2.1所示。我们正在处理一个名为 `project3.ipynb` 的文件，我们当前的工作目录是 `project3`；通常情况下，如本例所示，工作目录就是包含你当前正在处理的文件的目录。

假设我们想要打开 `happiness_report.csv` 文件。我们有两种方式来指定文件的位置：使用相对路径，或使用绝对路径。文件的绝对路径总是以斜杠 `/` 开头——代表计算机上的根文件夹——然后依次列出你需要进入以到达该文件的文件夹序列，每个文件夹之间用另一个斜杠 `/` 分隔。因此，在这种情况下，要到达 `happiness_report.csv`，需要从根目录开始，进入 `home` 文件夹，然后是 `dsci-100` 文件夹，接着是 `project3` 文件夹，最后是 `data` 文件夹。所以它的绝对路径是 `/home/dsci-100/project3/data/happiness_report.csv`。我们可以使用其绝对路径作为字符串传递给 `pandas` 的 `read_csv` 函数来加载该文件。

```python
happy_data = pd.read_csv("/home/dsci-100/project3/data/happiness_report.csv")
```

如果我们想使用相对路径，我们需要列出从当前工作目录到达该文件所需的步骤序列，每个步骤之间用斜杠 `/` 分隔。由于我们当前在 `project3` 文件夹中，我们只需要进入 `data` 文件夹即可到达目标文件。因此相对路径是 `data/happiness_report.csv`，我们可以使用其相对路径作为字符串传递给 `read_csv` 来加载该文件。

```python
happy_data = pd.read_csv("data/happiness_report.csv")
```

请注意，相对路径的开头没有前导斜杠；如果我们不小心输入了 `"/data/happiness_report.csv"`，Python会在计算机的根文件夹中寻找名为 `data` 的文件夹——但该文件夹并不存在。

## 第二章 从本地和网络读取数据

![](img/5b368d32226263d46af1c79e942ab764_55_0.png)

**图 2.1** 文件系统示例。

除了在路径中使用文件夹名称（如 `data` 和 `project3`）来指定位置外，我们还可以指定两个额外的特殊位置：*当前目录*和*上一级目录*。我们用单个点 `.` 表示当前工作目录，用两个点 `..` 表示上一级目录。因此，例如，如果我们想从 `project3` 文件夹到达 `bike_share.csv` 文件，可以使用相对路径 `../project2/bike_share.csv`。我们甚至可以将这两者结合起来；例如，我们可以使用（非常冗长的）路径 `../project2/../project2/./bike_share.csv` 到达 `bike_share.csv` 文件，其中包含许多多余的指示：它表示返回上一级文件夹，然后打开 `project2`，再返回上一级文件夹，然后再次打开 `project2`，接着停留在当前目录，最后到达 `bike_share.csv`。呼，真是漫长的旅程。

那么，你应该使用哪种路径：相对路径还是绝对路径？一般来说，你应该使用相对路径。使用相对路径有助于确保你的代码可以在不同的计算机上运行（而且作为额外的好处，相对路径通常更短——更容易输入！）。这是因为文件的相对路径在不同的计算机上通常是相同的，而文件的绝对路径（从计算机的根目录（用 / 表示）到文件之间的所有文件夹名称）在不同的计算机上通常不同。例如，假设法蒂玛和杰登正在一起处理一个关于 `happiness_report.csv` 数据的项目。法蒂玛的文件存储在

```
/home/Fatima/project3/data/happiness_report.csv
```

而杰登的文件存储在

```
/home/Jayden/project3/data/happiness_report.csv
```

尽管法蒂玛和杰登将文件存储在他们计算机上的相同位置（在他们的主文件夹中），但由于用户名不同，绝对路径是不同的。如果杰登的代码使用绝对路径加载 `happiness_report.csv` 数据，该代码在法蒂玛的计算机上将无法工作。但是，从 `project3` 文件夹内部的相对路径（`data/happiness_report.csv`）在两台计算机上是相同的；任何使用相对路径的代码在两台计算机上都可以工作。在附加资源部分，我们提供了一个关于绝对路径和相对路径区别的短视频链接。

除了存储在你计算机上的文件（即本地文件）外，我们还需要一种方法来定位存储在互联网其他地方（即远程）的资源。为此，我们使用统一资源定位符（URL），即一个看起来像 `https://python.datasciencebook.ca/` 的网络地址。URL 指示资源在互联网上的位置，以网络域名开头，后跟一个正斜杠 `/`，然后是资源在远程机器上的路径。

## 2.4 从纯文本文件读取表格数据到 Python

### 2.4.1 使用 read_csv 读取逗号分隔值文件

既然我们已经了解了数据可能存储的位置，我们将学习如何使用各种函数将数据导入 Python。具体来说，我们将学习如何从纯文本文件（仅包含文本的文档）读取表格数据到 Python，以及如何将表格数据从 Python 写入文件。我们用来执行此操作的函数取决于文件的格式。例如，在上一章中，我们学习了在读取 `.csv`（逗号分隔值）文件时使用 `pandas` 中的 `read_csv` 函数。在那种情况下，分隔列的*分隔符*是逗号（`,`）。我们只学习了数据符合 `read_csv` 函数预期默认值的情况（存在列名，并且使用逗号作为列之间的分隔符）。在本节中，我们将学习如何读取不满足 `read_csv` 默认预期的文件。

在我们深入探讨数据不符合 `pandas` 和 `read_csv` 预期默认格式的情况之前，让我们回顾一下更直接的情况，即默认值成立，我们只需要给函数提供文件路径 `data/can_lang.csv`。`can_lang` 数据集包含来自 2016 年加拿大人口普查的语言数据。我们在加载数据集时在文件名前加上 `data/`，因为该数据集位于相对于我们运行 Python 代码位置的子文件夹 `data` 中。以下是文件 `data/can_lang.csv` 中文本的样子。

```
category,language,mother_tongue,most_at_home,most_at_work,lang_known
Aboriginal languages,"Aboriginal languages, n.o.s.",590,235,30,665
Non-Official & Non-Aboriginal languages,Afrikaans,10260,4785,85,23415
Non-Official & Non-Aboriginal languages,"Afro-Asiatic languages, n.i.e.",1150,445,10,2775
Non-Official & Non-Aboriginal languages,Akan (Twi),13460,5985,25,22150
Non-Official & Non-Aboriginal languages,Albanian,26895,13135,345,31930
Aboriginal languages,"Algonquian languages, n.i.e.",45,10,0,120
Aboriginal languages,Algonquin,1260,370,40,2480
Non-Official & Non-Aboriginal languages,American Sign Language,2685,3020,1145,21930
Non-Official & Non-Aboriginal languages,Amharic,22465,12785,200,33670
```

以下是关于如何使用 `read_csv` 将其加载到 Python 中的回顾。首先，我们加载 `pandas` 包以获得用于读取数据的有用函数。

```
import pandas as pd
```

接下来，我们使用 `read_csv` 将数据加载到 Python 中，并在该调用中指定文件的相对路径。

```
canlang_data = pd.read_csv("data/can_lang.csv")
canlang_data
```

| | category | language | mother_tongue | most_at_home | most_at_work | lang_known |
|---|---|---|---|---|---|---|
| 0 | Aboriginal languages | Aboriginal languages, n.o.s. | 590 | 235 | 30 | 665 |
| 1 | Non-Official & Non-Aboriginal languages | Afrikaans | 10260 | 4785 | 85 | 23415 |
| 2 | Non-Official & Non-Aboriginal languages | Afro-Asiatic languages, n.i.e. | 1150 | 445 | 10 | 2775 |
| 3 | Non-Official & Non-Aboriginal languages | Akan (Twi) | 13460 | 5985 | 25 | 22150 |
| 4 | Non-Official & Non-Aboriginal languages | Albanian | 26895 | 13135 | 345 | 31930 |
| ... | ... | ... | ... | ... | ... | ... |
| 209 | Non-Official & Non-Aboriginal languages | Wolof | 3990 | 1385 | 10 | 8240 |
| 210 | Aboriginal languages | Woods Cree | 1840 | 800 | 75 | 2665 |
| 211 | Non-Official & Non-Aboriginal languages | Wu (Shanghainese) | 12915 | 7650 | 105 | 16530 |
| 212 | Non-Official & Non-Aboriginal languages | Yiddish | 13555 | 7085 | 895 | 20985 |
| 213 | Non-Official & Non-Aboriginal languages | Yoruba | 9080 | 2615 | 15 | 22415 |

[214 行 x 6 列]

### 2.4.2 读取数据时跳过行

通常，关于数据如何收集的信息或其他相关信息包含在数据文件的顶部。这些信息通常以句子和段落形式编写，没有分隔符，因为它没有组织成列。下面显示了一个示例。这些信息为数据科学家提供了关于数据的有用背景和信息，然而，它的格式不佳，或者并非旨在与文件后面跟随的表格数据一起读入数据框单元格。

```
Data source: https://ttimbers.github.io/canlang/
Data originally published in: Statistics Canada Census of Population 2016.
Reproduced and distributed on an as-is basis with their permission.
category,language,mother_tongue,most_at_home,most_at_work,lang_known
Aboriginal languages,"Aboriginal languages, n.o.s.",590,235,30,665
Non-Official & Non-Aboriginal languages,Afrikaans,10260,4785,85,23415
Non-Official & Non-Aboriginal languages,"Afro-Asiatic languages, n.i.e.",1150,445,10,2775
Non-Official & Non-Aboriginal languages,Akan (Twi),13460,5985,25,22150
Non-Official & Non-Aboriginal languages,Albanian,26895,13135,345,31930
Aboriginal languages,"Algonquian languages, n.i.e.",45,10,0,120
Aboriginal languages,Algonquin,1260,370,40,2480
Non-Official & Non-Aboriginal languages,American Sign Language,2685,3020,1145,21930
Non-Official & Non-Aboriginal languages,Amharic,22465,12785,200,33670
```

由于文件顶部存在这些额外信息，像之前那样使用 `read_csv` 无法让我们正确地将数据加载到 Python 中。对于这个文件，Python 只是打印一条 `ParserError` 消息，表明它无法读取该文件。

```
canlang_data = pd.read_csv("data/can_lang_meta-data.csv")
```

## 2.4. 从纯文本文件读取表格数据到Python中

```
ParserError: Error tokenizing data. C error: Expected 1 fields in line 4, saw... 6
```

要成功将此类数据读入Python，`skiprows`参数会很有用，它能告诉Python在开始读取数据之前需要跳过多少行。在上面的例子中，我们会将此值设置为3，以便正确读取和加载数据。

```
canlang_data = pd.read_csv("data/can_lang_meta-data.csv", skiprows=3)
canlang_data
```

| | category | language |
|---|---|---|
| 0 | Aboriginal languages | Aboriginal languages, n.o.s. |
| 1 | Non-Official & Non-Aboriginal languages | Afrikaans |
| 2 | Non-Official & Non-Aboriginal languages | Afro-Asiatic languages, n.i.e. |
| 3 | Non-Official & Non-Aboriginal languages | Akan (Twi) |
| 4 | Non-Official & Non-Aboriginal languages | Albanian |
| ... | ... | ... |
| 209 | Non-Official & Non-Aboriginal languages | Wolof |
| 210 | Aboriginal languages | Woods Cree |
| 211 | Non-Official & Non-Aboriginal languages | Wu (Shanghainese) |
| 212 | Non-Official & Non-Aboriginal languages | Yiddish |
| 213 | Non-Official & Non-Aboriginal languages | Yoruba |

| | mother_tongue | most_at_home | most_at_work | lang_known |
|---|---|---|---|---|
| 0 | 590 | 235 | 30 | 665 |
| 1 | 10260 | 4785 | 85 | 23415 |
| 2 | 1150 | 445 | 10 | 2775 |
| 3 | 13460 | 5985 | 25 | 22150 |
| 4 | 26895 | 13135 | 345 | 31930 |
| ... | ... | ... | ... | ... |
| 209 | 3990 | 1385 | 10 | 8240 |
| 210 | 1840 | 800 | 75 | 2665 |
| 211 | 12915 | 7650 | 105 | 16530 |
| 212 | 13555 | 7085 | 895 | 20985 |
| 213 | 9080 | 2615 | 15 | 22415 |

[214 rows x 6 columns]

我们怎么知道要跳过三行？我们查看了数据。数据的前三行包含了我们不需要导入的信息：

> 数据来源：https://ttimbers.github.io/canlang/
数据最初发布于：加拿大统计局2016年人口普查。
经许可复制并按原样分发。

列名从第4行开始，所以我们跳过了前三行。

### 2.4.3 使用 `sep` 参数处理不同的分隔符

另一种常见的数据存储方式是使用制表符作为分隔符。请注意，数据文件 `can_lang.tsv` 在列之间使用的是制表符而不是逗号。

## 第2章 从本地和网络读取数据

| category | language | mother_tongue | most_at_home | most_at_work | lang_known |
|---|---|---|---|---|---|
| Aboriginal languages | Aboriginal languages, n.o.s. | 590 | 235 | 30 | 665 |
| Non-Official & Non-Aboriginal languages | Afrikaans | 10260 | 4785 | 85 | 23415 |
| Non-Official & Non-Aboriginal languages | Afro-Asiatic languages, n.i.e. | 1150 | 445 | 10 | 2775 |
| Non-Official & Non-Aboriginal languages | Akan (Twi) | 13460 | 5985 | 25 | 22150 |
| Non-Official & Non-Aboriginal languages | Albanian | 26895 | 13135 | 345 | 31930 |
| Aboriginal languages | Algonquian languages, n.i.e. | 45 | 10 | 0 | 120 |
| Aboriginal languages | Algonquin | 1260 | 370 | 40 | 2480 |
| Non-Official & Non-Aboriginal languages | American Sign Language | 2685 | 3020 | 1145 | 21930 |
| Non-Official & Non-Aboriginal languages | Amharic | 22465 | 12785 | 200 | 33670 |

要读取 .tsv（制表符分隔值）文件，我们可以将 `read_csv` 函数中的 `sep` 参数设置为制表符 `\t`。

> **注意：** \t 是一个*转义字符*的例子，它总是以反斜杠（\）开头。转义字符用于表示非打印字符（如制表符）或具有特殊含义的字符（如引号）。

```
canlang_data = pd.read_csv("data/can_lang.tsv", sep="\t")
canlang_data
```

| | category | language | mother_tongue | most_at_home | most_at_work | lang_known |
|---|---|---|---|---|---|---|
| 0 | Aboriginal languages | Aboriginal languages, n.o.s. | 590 | 235 | 30 | 665 |
| 1 | Non-Official & Non-Aboriginal languages | Afrikaans | 10260 | 4785 | 85 | 23415 |
| 2 | Non-Official & Non-Aboriginal languages | Afro-Asiatic languages, n.i.e. | 1150 | 445 | 10 | 2775 |
| 3 | Non-Official & Non-Aboriginal languages | Akan (Twi) | 13460 | 5985 | 25 | 22150 |
| 4 | Non-Official & Non-Aboriginal languages | Albanian | 26895 | 13135 | 345 | 31930 |
| ... | ... | ... | ... | ... | ... | ... |
| 209 | Non-Official & Non-Aboriginal languages | Wolof | 3990 | 1385 | 10 | 8240 |
| 210 | Aboriginal languages | Woods Cree | 1840 | 800 | 75 | 2665 |
| 211 | Non-Official & Non-Aboriginal languages | Wu (Shanghainese) | 12915 | 7650 | 105 | 16530 |
| 212 | Non-Official & Non-Aboriginal languages | Yiddish | 13555 | 7085 | 895 | 20985 |
| 213 | Non-Official & Non-Aboriginal languages | Yoruba | 9080 | 2615 | 15 | 22415 |

[214 rows x 6 columns]

如果你将这里的数据框与我们在2.4.1节使用 `read_csv` 获得的数据框进行比较，你会注意到它们看起来完全相同：它们具有相同的列数和行数、相同的列名以及相同的条目。因此，尽管我们需要根据文件格式使用不同的参数，但在这两种情况下，我们最终得到的数据框（`canlang_data`）是相同的。

### 2.4.4 使用 `header` 参数处理缺失的列名

`can_lang_no_names.tsv` 文件包含此数据集的一个略有不同的版本，只是没有列名，并使用制表符作为分隔符。以下是该文件在文本编辑器中的样子：

```
Aboriginal languages          Aboriginal languages, n.o.s.
	590	235	30	665
Non-Official & Non-Aboriginal languages	Afrikaans	10260	4785	85	23415
Non-Official & Non-Aboriginal languages	Afro-Asiatic languages, n.i.e.
	1150	445	10	2775
Non-Official & Non-Aboriginal languages	Akan (Twi)	13460	5985	25	22150
Non-Official & Non-Aboriginal languages	Albanian	26895	13135	345	31930
Aboriginal languages	Algonquian languages, n.i.e.
	45	10	0	120
Aboriginal languages	Algonquin	1260	370	40	2480
Non-Official & Non-Aboriginal languages	American Sign Language	2685	3020	1145	21930
Non-Official & Non-Aboriginal languages	Amharic	22465	12785	200	33670
```

Python中的数据框需要有列名。因此，如果你读入的数据没有列名，Python会自动分配名称。在这个例子中，Python将列名分配为0, 1, 2, 3, 4, 5。要将此数据读入Python，我们将第一个参数指定为文件路径（与使用 `read_csv` 时一样），然后为 `sep` 参数提供值（这里是制表符，我们用 `"\t"` 表示），最后设置 `header = None` 来告诉pandas数据文件不包含自己的列名。

```
canlang_data = pd.read_csv(
    "data/can_lang_no_names.tsv",
    sep="\t",
    header=None
)
canlang_data
```

| | 0 | 1 |
|---|---|---|
| 0 | Aboriginal languages | Aboriginal languages, n.o.s. |
| 1 | Non-Official & Non-Aboriginal languages | Afrikaans |
| 2 | Non-Official & Non-Aboriginal languages | Afro-Asiatic languages, n.i.e. |
| 3 | Non-Official & Non-Aboriginal languages | Akan (Twi) |
| 4 | Non-Official & Non-Aboriginal languages | Albanian |
| ... | ... | ... |
| 209 | Non-Official & Non-Aboriginal languages | Wolof |
| 210 | Aboriginal languages | Woods Cree |
| 211 | Non-Official & Non-Aboriginal languages | Wu (Shanghainese) |
| 212 | Non-Official & Non-Aboriginal languages | Yiddish |
| 213 | Non-Official & Non-Aboriginal languages | Yoruba |

| | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| 0 | 590 | 235 | 30 | 665 |
| 1 | 10260 | 4785 | 85 | 23415 |
| 2 | 1150 | 445 | 10 | 2775 |
| 3 | 13460 | 5985 | 25 | 22150 |
| 4 | 26895 | 13135 | 345 | 31930 |
| ... | ... | ... | ... | ... |
| 209 | 3990 | 1385 | 10 | 8240 |
| 210 | 1840 | 800 | 75 | 2665 |
| 211 | 12915 | 7650 | 105 | 16530 |
| 212 | 13555 | 7085 | 895 | 20985 |
| 213 | 9080 | 2615 | 15 | 22415 |

[214 rows x 6 columns]

在这种情况下，最好手动重命名你的列。当前的列名（0, 1等）存在两个问题：首先，它们不是描述性很强的名字，这会使你的分析变得混乱；其次，你的列名通常应该是*字符串*，但目前是*整数*。要重命名列，你可以使用pandas包的 `rename` 函数[^1]。`rename` 函数的参数是 `columns`，它接受一个旧列名到新列名的映射。在这个例子中，我们希望将 `canlang_data` 数据框中的旧列（0, 1, ..., 5）重命名为更具描述性的名称。

要指定映射，我们创建一个*字典*：一个表示从*键*到*值*映射的Python对象。我们可以通过使用一对花括号 { } 来创建字典，并在花括号内放置用逗号分隔的 `key : value` 对。下面，我们创建一个名为 `col_map` 的字典，它将 `canlang_data` 中的旧列名映射到新列名，然后将其传递给 `rename` 函数。

```
col_map = {
    0 : "category",
    1 : "language",
    2 : "mother_tongue",
    3 : "most_at_home",
```

[^1]: https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.rename.html#

## 2.4. 从纯文本文件读取表格数据到Python

```python
col_map = {
    "category": "category",
    "language": "language",
    "mother_tongue": "mother_tongue",
    "most_at_home": "most_at_home",
    "most_at_work": "most_at_work",
    "lang_known": "lang_known"
}
canlang_data_renamed = canlang_data.rename(columns=col_map)
canlang_data_renamed
```

| | category | language |
|---|---|---|
| 0 | Aboriginal languages | Aboriginal languages, n.o.s. |
| 1 | Non-Official & Non-Aboriginal languages | Afrikaans |
| 2 | Non-Official & Non-Aboriginal languages | Afro-Asiatic languages, n.i.e. |
| 3 | Non-Official & Non-Aboriginal languages | Akan (Twi) |
| 4 | Non-Official & Non-Aboriginal languages | Albanian |
| ... | ... | ... |
| 209 | Non-Official & Non-Aboriginal languages | Wolof |
| 210 | Aboriginal languages | Woods Cree |
| 211 | Non-Official & Non-Aboriginal languages | Wu (Shanghainese) |
| 212 | Non-Official & Non-Aboriginal languages | Yiddish |
| 213 | Non-Official & Non-Aboriginal languages | Yoruba |

| | mother_tongue | most_at_home | most_at_work | lang_known |
|---|---|---|---|---|
| 0 | 590 | 235 | 30 | 665 |
| 1 | 10260 | 4785 | 85 | 23415 |
| 2 | 1150 | 445 | 10 | 2775 |
| 3 | 13460 | 5985 | 25 | 22150 |
| 4 | 26895 | 13135 | 345 | 31930 |
| ... | ... | ... | ... | ... |
| 209 | 3990 | 1385 | 10 | 8240 |
| 210 | 1840 | 800 | 75 | 2665 |
| 211 | 12915 | 7650 | 105 | 16530 |
| 212 | 13555 | 7085 | 895 | 20985 |
| 213 | 9080 | 2615 | 15 | 22415 |

[214 rows x 6 columns]

也可以在从文件读取数据时，通过向 `read_csv` 的 `names` 参数传递列名列表，立即将列名赋值给数据框。

```python
canlang_data = pd.read_csv(
    "data/can_lang_no_names.tsv",
    sep="\t",
    header=None,
    names=[
        "category",
        "language",
        "mother_tongue",
        "most_at_home",
        "most_at_work",
        "lang_known",
    ],
)
canlang_data
```

| | category | language |
|---|---|---|
| 0 | Aboriginal languages | Aboriginal languages, n.o.s. |
| 1 | Non-Official & Non-Aboriginal languages | Afrikaans |
| 2 | Non-Official & Non-Aboriginal languages | Afro-Asiatic languages, n.i.e. |
| 3 | Non-Official & Non-Aboriginal languages | Akan (Twi) |
| 4 | Non-Official & Non-Aboriginal languages | Albanian |
| ... | ... | ... |
| 209 | Non-Official & Non-Aboriginal languages | Wolof |
| 210 | Aboriginal languages | Woods Cree |
| 211 | Non-Official & Non-Aboriginal languages | Wu (Shanghainese) |
| 212 | Non-Official & Non-Aboriginal languages | Yiddish |
| 213 | Non-Official & Non-Aboriginal languages | Yoruba |

| | mother_tongue | most_at_home | most_at_work | lang_known |
|---|---|---|---|---|
| 0 | 590 | 235 | 30 | 665 |
| 1 | 10260 | 4785 | 85 | 23415 |
| 2 | 1150 | 445 | 10 | 2775 |
| 3 | 13460 | 5985 | 25 | 22150 |
| 4 | 26895 | 13135 | 345 | 31930 |
| ... | ... | ... | ... | ... |
| 209 | 3990 | 1385 | 10 | 8240 |
| 210 | 1840 | 800 | 75 | 2665 |
| 211 | 12915 | 7650 | 105 | 16530 |
| 212 | 13555 | 7085 | 895 | 20985 |
| 213 | 9080 | 2615 | 15 | 22415 |

[214 rows x 6 columns]

## 2.4.5 直接从URL读取表格数据

我们也可以使用 `read_csv` 直接从包含表格数据的**统一资源定位符 (URL)** 读取数据。这里，我们将远程文件的URL提供给 `read_csv`，而不是本地计算机上的文件路径。我们需要像指定本地计算机路径一样，用引号将URL括起来。我们使用的所有其他参数与使用本地文件时相同。

```python
url = "https://raw.githubusercontent.com/UBC-DSCI/introduction-to-datascience-python/reading/source/data/can_lang.csv"
pd.read_csv(url)
canlang_data = pd.read_csv(url)

canlang_data
```

| | category | language |
|---|---|---|
| 0 | Aboriginal languages | Aboriginal languages, n.o.s. |
| 1 | Non-Official & Non-Aboriginal languages | Afrikaans |
| 2 | Non-Official & Non-Aboriginal languages | Afro-Asiatic languages, n.i.e. |
| 3 | Non-Official & Non-Aboriginal languages | Akan (Twi) |
| 4 | Non-Official & Non-Aboriginal languages | Albanian |
| ... | ... | ... |
| 209 | Non-Official & Non-Aboriginal languages | Wolof |
| 210 | Aboriginal languages | Woods Cree |
| 211 | Non-Official & Non-Aboriginal languages | Wu (Shanghainese) |
| 212 | Non-Official & Non-Aboriginal languages | Yiddish |
| 213 | Non-Official & Non-Aboriginal languages | Yoruba |

| | mother_tongue | most_at_home | most_at_work | lang_known |
|---|---|---|---|---|
| 0 | 590 | 235 | 30 | 665 |
| 1 | 10260 | 4785 | 85 | 23415 |
| 2 | 1150 | 445 | 10 | 2775 |
| 3 | 13460 | 5985 | 25 | 22150 |
| 4 | 26895 | 13135 | 345 | 31930 |
| ... | ... | ... | ... | ... |
| 209 | 3990 | 1385 | 10 | 8240 |
| 210 | 1840 | 800 | 75 | 2665 |
| 211 | 12915 | 7650 | 105 | 16530 |
| 212 | 13555 | 7085 | 895 | 20985 |
| 213 | 9080 | 2615 | 15 | 22415 |

[214 rows x 6 columns]

## 2.4.6 在将数据文件读入Python之前预览数据

在上面的许多示例中，我们在将数据文件读入Python之前，先向您展示了数据预览。预览数据对于查看是否存在列名、分隔符是什么以及是否有需要跳过的行至关重要。在尝试读取数据文件时，您应该自己这样做：在将文件读入Python之前，用您喜欢的任何文本编辑器打开文件以检查其内容。

## 2.5 从Microsoft Excel文件读取表格数据

除了纯文本文件，还有许多其他方式存储表格数据集，同样，也有许多方式将这些数据集加载到Python中。例如，经常会遇到并需要将存储为Microsoft Excel电子表格（文件扩展名为.xlsx）的数据加载到Python中。要能够做到这一点，一个关键点是，尽管.csv和.xlsx文件在Excel中加载时看起来几乎完全相同，但数据本身的存储方式完全不同。.csv文件是纯文本文件，您在文本编辑器中打开文件时看到的字符就是它们所代表的数据，而.xlsx文件则不是这样。看看.xlsx文件在文本编辑器中的片段是什么样子：

```
,?'O
    _rels/.rels???J1???>E?{7?
<?V????w8?'J????'QrJ????Tf?d??d?o?wZ'????@>?'?|??hlIo??F
t
????t??u"/                                                                 8f???3wn
            %~Ed2??<?w??
                        ?Pd(??J-?E?????'t(?-GZ?????y???c~N?g[^_r?4
                                                                 yG?O
```

?K??G?

]TUEe??O??c[???????6q??s??d?m???\????H?^????3} ?rZY? ?:L60?^?????XTP+?|?
X?a??4VT?,D?Jq

这种文件表示类型允许Excel文件存储.csv文件无法存储的额外内容，例如字体、文本格式、图形、多个工作表等。尽管在纯文本编辑器中看起来很奇怪，但我们可以使用pandas包专门为读取Excel电子表格而开发的 `read_excel` 函数将其读入Python。

```python
canlang_data = pd.read_excel("data/can_lang.xlsx")
canlang_data
```

| category | language |
|---|---|
| Aboriginal languages | Aboriginal languages, n.o.s. |
| Non-Official & Non-Aboriginal languages | Afrikaans |
| Non-Official & Non-Aboriginal languages | Afro-Asiatic languages, n.i.e. |
| Non-Official & Non-Aboriginal languages | Akan (Twi) |
| Non-Official & Non-Aboriginal languages | Albanian |
| ... | ... |
| Non-Official & Non-Aboriginal languages | Wolof |
| Aboriginal languages | Woods Cree |
| Non-Official & Non-Aboriginal languages | Wu (Shanghainese) |
| Non-Official & Non-Aboriginal languages | Yiddish |
| Non-Official & Non-Aboriginal languages | Yoruba |

| mother_tongue | most_at_home | most_at_work | lang_known |
|---|---|---|---|
| 590 | 235 | 30 | 665 |
| 10260 | 4785 | 85 | 23415 |
| 1150 | 445 | 10 | 2775 |
| 13460 | 5985 | 25 | 22150 |
| 26895 | 13135 | 345 | 31930 |
| ... | ... | ... | ... |
| 3990 | 1385 | 10 | 8240 |
| 1840 | 800 | 75 | 2665 |
| 12915 | 7650 | 105 | 16530 |
| 13555 | 7085 | 895 | 20985 |
| 9080 | 2615 | 15 | 22415 |

[214 rows x 6 columns]

如果.xlsx文件有多个工作表，您必须使用 `sheet_name` 参数来指定工作表编号或名称。当单个工作表包含多个表格时（这在许多Excel电子表格中都会发生，因为这会使数据读取变得更加困难），此功能非常有用。您还可以使用 `usecols` 参数指定单元格范围（例如，`usecols="A:D"` 用于包含从A到D的列）。

与纯文本文件一样，在将数据文件导入Python之前，您应该始终先探索数据文件。事先探索数据有助于您决定使用哪些成功将数据加载到Python所需的参数。如果你的电脑上没有安装Excel程序，可以使用其他程序预览文件，例如Google Sheets或Libre Office。

表2.1总结了本章介绍的`read_csv`和`read_excel`函数。我们还包含了分号`;`分隔数据的参数，这在某些数据集中可能会遇到，其中小数点用逗号而非句点表示（例如一些欧洲国家的数据集）。

**表2.1** read_csv和read_excel函数总结

| 数据文件类型 | Python函数 | 参数 |
| :--- | :--- | :--- |
| 逗号(,)分隔文件 | `read_csv` | 仅文件路径 |
| 制表符(\t)分隔文件 | `read_csv` | `sep="\t"` |
| 缺少表头 | `read_csv` | `header=None` |
| 欧洲风格数字，分号(;)分隔符 | `read_csv` | `sep=";", thousands=".", decimal=","` |
| Excel文件(.xlsx) | `read_excel` | `sheet_name, usecols` |

## 2.6 从数据库读取数据

另一种非常常见的数据存储形式是关系型数据库。当你拥有大型数据集或多个用户在同一项目上工作时，数据库非常有用。有许多关系型数据库管理系统，例如SQLite、MySQL、PostgreSQL、Oracle等等。这些不同的关系型数据库管理系统各有其优势和局限性。几乎所有系统都使用SQL（*结构化查询语言*）从数据库中获取数据。但你不需要了解SQL就能分析数据库中的数据；已经编写了多个包，允许你连接到关系型数据库并使用Python编程语言获取数据。在本书中，我们将给出使用Python与SQLite和PostgreSQL数据库进行操作的示例。

### 2.6.1 从SQLite数据库读取数据

SQLite可能是可以与Python结合使用的最简单的关系型数据库系统。SQLite数据库是自包含的，通常存储在本地计算机上，并通过扩展名为`.db`（有时是`.sqlite`）的文件进行访问。与Excel文件类似，这些不是纯文本文件，无法在纯文本编辑器中读取。

要将数据从数据库读入Python，首先需要连接到数据库。对于SQLite数据库，我们将使用`ibis`包中`sqlite`后端的`connect`函数来完成此操作。此命令不会读取数据，而只是告诉Python数据库的位置，并打开一个通信通道，Python可以通过该通道向数据库发送SQL命令。

> **注意：** Python中还有另一个名为`sqlalchemy`的数据库包。该包比`ibis`更成熟一些，因此如果你想深入了解在Python中使用数据库，这是一个值得学习的下一个包。我们将在本书中使用`ibis`，因为它提供了更现代、更友好的语法，更类似于`pandas`的数据分析代码。

```python
import ibis

conn = ibis.sqlite.connect("data/can_lang.db")
```

通常关系型数据库包含多个表；因此，要从数据库中检索数据，你需要知道数据存储在哪个表中。你可以使用`list_tables`函数获取数据库中所有表的名称：

```python
tables = conn.list_tables()
tables
```

```
['can_lang']
```

`list_tables`函数只返回了一个名称——"`can_lang`"——这告诉我们该数据库中只有一个表。要引用数据库中的表（以便我们可以执行选择列和过滤行等操作），我们使用`conn`对象的`table`函数。`table`函数返回的对象允许我们像处理常规`pandas`数据框一样处理存储在数据库中的数据；但暗地里，`ibis`会将你的命令转换为SQL查询。

```python
canlang_table = conn.table("can_lang")
canlang_table
```

```
DatabaseTable: can_lang
  category    string
  language    string
  mother_tongue float64
  most_at_home  float64
  most_at_work  float64
  lang_known    float64
```

虽然看起来我们可能已经从数据库中获取了整个数据框，但实际上并没有。这是一个*引用*；数据仍然只存储在SQLite数据库中。`canlang_table`对象是一个`DatabaseTable`，打印时会告诉你表中有哪些列可用。但与常规的`pandas`数据框不同，我们无法立即知道表中有多少行。为了找出有多少行，我们必须向数据库发送SQL查询（即命令）。在`ibis`中，我们可以使用表对象的`count`函数来完成此操作。

```python
canlang_table.count()
```

```
r0 := DatabaseTable: can_lang
  category      string
  language      string
  mother_tongue float64
  most_at_home  float64
  most_at_work  float64
  lang_known    float64

CountStar(can_lang): CountStar(r0)
```

等等……这不是数据库中的行数。事实上，我们实际上还没有将SQL查询发送到数据库。我们需要明确告诉`ibis`何时发送查询。这样做的原因是，数据库在处理（即选择、过滤、连接等）大型数据集时通常比Python更高效。而且通常数据库甚至不会存储在你的计算机上，而是存储在网络上的某台更强大的机器上。因此`ibis`是惰性的，它会等待直到你明确使用`execute`函数告诉它将数据带入内存。`execute`函数实际上将SQL查询发送到数据库，并给你结果。让我们通过执行`count`命令来查看表中的行数。

```python
canlang_table.count().execute()
```

```
214
```

好了。`can_lang`表中有214行。如果你有兴趣查看`ibis`发送到数据库的SQL查询的*实际*文本，可以使用`compile`函数代替`execute`。但请注意，你必须先将`compile`的结果传递给`str`函数，将其转换为人类可读的字符串。

```python
str(canlang_table.count().compile())
```

```
'SELECT count(*) AS "CountStar(can_lang)" \nFROM can_lang AS t0'
```

上面的输出显示了发送到数据库的SQL代码。当我们在Python中编写`canlang_table.count().execute()`时，在后台，`execute`函数正在将Python代码转换为SQL，将该SQL发送到数据库，然后为我们翻译响应。因此`ibis`为我们完成了从Python到SQL再返回的所有艰苦工作；我们只需要坚持使用Python即可。

`ibis`包提供了许多类似`pandas`的工具来处理数据库表。例如，我们可以使用`head`函数查看表的前几行，然后使用`execute`来检索响应。

```python
canlang_table.head(10).execute()
```

| | category | language | mother_tongue | most_at_home | most_at_work | lang_known |
|---|---|---|---|---|---|---|
| 0 | Aboriginal languages | Aboriginal languages, n.o.s. | 590.0 | 235.0 | 30.0 | 665.0 |
| 1 | Non-Official & Non-Aboriginal languages | Afrikaans | 10260.0 | 4785.0 | 85.0 | 23415.0 |
| 2 | Non-Official & Non-Aboriginal languages | Afro-Asiatic languages, n.i.e. | 1150.0 | 445.0 | 10.0 | 2775.0 |
| 3 | Non-Official & Non-Aboriginal languages | Akan (Twi) | 13460.0 | 5985.0 | 25.0 | 22150.0 |
| 4 | Non-Official & Non-Aboriginal languages | Albanian | 26895.0 | 13135.0 | 345.0 | 31930.0 |
| 5 | Aboriginal languages | Algonquian languages, n.i.e. | 45.0 | 10.0 | 0.0 | 120.0 |
| 6 | Aboriginal languages | Algonquin | 1260.0 | 370.0 | 40.0 | 2480.0 |
| 7 | Non-Official & Non-Aboriginal languages | American Sign Language | 2685.0 | 3020.0 | 1145.0 | 21930.0 |
| 8 | Non-Official & Non-Aboriginal languages | Amharic | 22465.0 | 12785.0 | 200.0 | 33670.0 |
| 9 | Non-Official & Non-Aboriginal languages | Arabic | 419890.0 | 223535.0 | 5585.0 | 629055.0 |

你可以看到，在执行查询后，`ibis`实际上返回了一个`pandas`数据框给我们，这对于从数据库获取数据后处理数据非常方便。现在我们已经获得了2016年加拿大人口普查数据的`canlang_table`表引用，我们可以像处理常规数据框一样继续操作。例如，让我们进行与[第1章](https://datasciencebook.ca/chapters.html)相同的练习：我们只获取对应于原住民语言的行，并只保留`language`和`mother_tongue`列。我们可以使用`[]`操作和逻辑语句来获取特定行。下面我们过滤数据以仅包含原住民语言。

## 2.6. 从数据库中读取数据

```python
canlang_table_filtered = canlang_table[canlang_table["category"] == "Aboriginal languages"]
canlang_table_filtered
```

```
r0 := DatabaseTable: can_lang
  category      string
  language      string
  mother_tongue float64
  most_at_home  float64
  most_at_work  float64
  lang_known    float64

Selection[r0]
  predicates:
    r0.category == 'Aboriginal languages'
```

上面你可以看到我们尚未执行此命令；`canlang_table_filtered` 仅显示了我们查询的第一部分（即从 `Selection[r0]` 开始的部分）。我们没有调用 `execute`，因为我们还没有准备好将数据导入 Python。我们仍然可以使用数据库来完成一些工作，以获取*仅*我们想要在 Python 本地处理的少量数据。让我们添加 SQL 查询的第二部分：仅选择 `language` 和 `mother_tongue` 列。

```python
canlang_table_selected = canlang_table_filtered[["language", "mother_tongue"]]
canlang_table_selected
```

```
r0 := DatabaseTable: can_lang
  category      string
  language      string
  mother_tongue float64
  most_at_home  float64
  most_at_work  float64
  lang_known    float64

r1 := Selection[r0]
  predicates:
    r0.category == 'Aboriginal languages'

Selection[r1]
  selections:
    language:      r1.language
    mother_tongue: r1.mother_tongue
```

现在你可以看到 `ibis` 查询将有两个步骤：它首先找到对应于原住民语言的行，然后提取我们感兴趣的 `language` 和 `mother_tongue` 列。现在让我们实际执行查询，将数据作为 `pandas` 数据框导入 Python，并打印结果。

```python
aboriginal_lang_data = canlang_table_selected.execute()
aboriginal_lang_data
```

| | language | mother_tongue |
|---|---|---|
| 0 | Aboriginal languages, n.o.s. | 590.0 |
| 1 | Algonquian languages, n.i.e. | 45.0 |
| 2 | Algonquin | 1260.0 |
| 3 | Athabaskan languages, n.i.e. | 50.0 |
| 4 | Atikamekw | 6150.0 |
| ... | ... | ... |
| 62 | Thompson (Ntlakapamux) | 335.0 |
| 63 | Tlingit | 95.0 |
| 64 | Tsimshian | 200.0 |
| 65 | Wakashan languages, n.i.e. | 10.0 |
| 66 | Woods Cree | 1840.0 |

[67 行 x 2 列]

ibis 提供了更多函数（不仅仅是 [] 操作），你可以在调用 execute 将数据获取到 Python 之前，使用它们来操作数据库中的数据。但 ibis 并未提供我们分析所需的*所有*函数；我们最终确实需要调用 execute。例如，ibis 没有提供 tail 函数来查看数据库中的最后几行，尽管 pandas 有。

```python
canlang_table_selected.tail(6)
```

```
---------------------------------------------------------------------------
AttributeError                            Traceback (most recent call last)
Cell In[24], line 1
----> 1 canlang_table_selected.tail(6)

File /opt/conda/lib/python3.11/site-packages/ibis/expr/types/relations.py:645, in Table.__getattr__(self, key)
    641     hint = common_typos[key]
    642     raise AttributeError(
    643         f"{type(self).__name__} object has no attribute {key!r}, did"
--> 644         f"you mean {hint!r}?"
    645     )

AttributeError: 'Table' object has no attribute 'tail'
```

```python
aboriginal_lang_data.tail(6)
```

| | language | mother_tongue |
|---|---|---|
| 61 | Tahltan | 95.0 |
| 62 | Thompson (Ntlakapamux) | 335.0 |
| 63 | Tlingit | 95.0 |
| 64 | Tsimshian | 200.0 |
| 65 | Wakashan languages, n.i.e. | 10.0 |
| 66 | Woods Cree | 1840.0 |

因此，一旦你完成了对数据库引用对象的数据整理，建议使用 execute 函数将其作为 pandas 数据框导入 Python。但在使用 execute 时要非常小心：数据库通常*非常*大，将整个表读入 Python 可能需要很长时间运行，甚至可能使你的机器崩溃。因此，在使用 `execute` 将数据读入 Python 之前，请确保你已选择并过滤了数据库表，将数据缩减到合理的大小。

### 2.6.2 从 PostgreSQL 数据库读取数据

PostgreSQL（也称为 Postgres）是一种非常流行且开源的关系型数据库软件选项。与 SQLite 不同，PostgreSQL 使用客户端-服务器数据库引擎，因为它被设计为在网络上使用和访问。这意味着在连接到 Postgres 数据库时，你必须向 Python 提供更多信息。调用 `connect` 函数时需要包含的附加信息如下：

- `database`：数据库的名称（单个 PostgreSQL 实例可以托管多个数据库）
- `host`：指向数据库所在位置的 URL（如果在本地机器上，则为 `localhost`）
- `port`：Python 与 PostgreSQL 数据库之间的通信端点（通常为 5432）
- `user`：访问数据库的用户名
- `password`：访问数据库的密码

下面我们演示如何连接到一个包含加拿大电影信息的 `can_mov_db` 数据库版本。请注意，下面的主机（`fakeserver.stat.ubc.ca`）、用户（`user0001`）和密码（`abc123`）*不是真实的*；你实际上无法使用此信息连接到数据库。

```python
conn = ibis.postgres.connect(
    database="can_mov_db",
    host="fakeserver.stat.ubc.ca",
    port=5432,
    user="user0001",
    password="abc123"
)
```

除了需要提供这些附加信息外，`ibis` 使得连接和操作 Postgres 数据库与连接和操作 SQLite 数据库完全相同。例如，我们可以再次使用 `list_tables` 来查看 `can_mov_db` 数据库中有哪些表：

```python
conn.list_tables()
```

```
["themes", "medium", "titles", "title_aliases", "forms", "episodes", "names",
"names_occupations", "occupation", "ratings"]
```

我们看到这个数据库中有 10 个表。让我们首先查看 "ratings" 表，以找到 can_mov_db 数据库中存在的最低评分。

```python
ratings_table = conn.table("ratings")
ratings_table
```

```
AlchemyTable: ratings
  title            string
  average_rating   float64
  num_votes        int64
```

要找到数据库中存在的最低评分，我们首先需要选择 average_rating 列：

```python
avg_rating = ratings_table[["average_rating"]]
avg_rating
```

```
r0 := AlchemyTable: ratings
  title            string
  average_rating   float64
  num_votes        int64

Selection[r0]
  selections:
    average_rating: r0.average_rating
```

接下来，我们使用 ibis 的 order_by 函数按 average_rating 对表进行排序，然后使用 head 函数选择第一行（即最低分）。

```python
lowest = avg_rating.order_by("average_rating").head(1)
lowest.execute()
```

```
   average_rating
0             1.0
```

我们看到电影获得的最低评分为 1，这表明它一定是一部非常糟糕的电影……

### 2.6.3 为什么我们应该费心使用数据库？

打开数据库比仅仅打开一个 .csv 或任何其他纯文本或 Excel 格式要复杂得多。我们必须打开一个到数据库的连接，然后使用 ibis 将类似 pandas 的命令（[] 操作、head 等）翻译成数据库能理解的 SQL 查询，最后执行它们。而且并非所有 pandas 命令目前都可以通过 ibis 翻译成数据库查询。所以你可能想知道：我们为什么应该使用数据库？

数据库在大规模场景中是有益的：

- 它们支持在多台计算机上存储大型数据集并进行备份。
- 它们提供了确保数据完整性和验证输入的机制。
- 它们提供安全性和数据访问控制。
- 它们允许多个用户同时远程访问数据而不会发生冲突和错误。例如，2021 年每天进行数十亿次 Google 搜索 [Real Time Statistics Project, 2021]。你能想象如果 Google 将所有这些搜索数据存储在一个 .csv 文件中会怎样吗？那将会是一片混乱。

## 2.7 将数据从 Python 写入 .csv 文件

在数据分析的中期和结束时，我们经常希望将一个已经改变（通过选择列、过滤行等）的数据框写入文件，以便与他人共享或用于分析的下一步。最直接的方法是使用 pandas 包中的 to_csv 函数。默认参数是使用逗号 (,) 作为分隔符，并在第一行包含列名。我们还指定 index = False 来告诉 pandas 不要在 .csv 文件中打印行号。下面我们演示根据加拿大 2016 年人口普查数据，创建一个不包含“官方语言”类别的加拿大语言数据集的新版本，然后将其写入 .csv 文件：

```python
no_official_lang_data = canlang_data[canlang_data["category"] != "Official languages"]
no_official_lang_data.to_csv("data/no_official_languages.csv", index=False)
```

## 2.8 从网络获取数据

> **注意：** 本节不是本教材后续内容的必读部分。它包含在内是为了让那些有兴趣了解更多关于如何从网络获取不同类型数据的读者参考。

## 第二章 从本地和网络读取数据

数据不会神奇地出现在你的电脑上；你需要从某个地方获取它。在本章前面，我们向你展示了如何使用 `pandas` 中的 `read_csv` 函数，从网页 URL 访问以纯文本、类似电子表格格式（例如，逗号或制表符分隔）存储的数据。但随着时间的推移，从 URL 下载这种格式的数据（尤其是大量数据）变得越来越不常见。相反，网站现在通常提供一种称为**应用程序编程接口（API）**的东西，它提供了一种编程方式来请求数据集的子集。这允许网站所有者控制*谁*可以访问数据，他们可以访问数据的*哪一部分*，以及他们可以访问*多少*数据。通常，网站所有者会给你一个*令牌*或*密钥*（一串秘密字符，有点像密码），你在访问 API 时必须提供它。

另一个有趣的想法：网站本身就是数据。当你在浏览器窗口中输入 URL 时，你的浏览器会向*网络服务器*（互联网上的另一台计算机，其工作是响应网站的请求）请求网站的数据，然后你的浏览器将这些数据转换为你能看到的内容。如果网站向你显示了一些你感兴趣的信息，你可以通过复制和粘贴这些信息到文件中来*创建*一个数据集。这种直接从网站显示的信息中获取信息的过程称为*网络抓取*（或有时称为*屏幕抓取*）。当然，手动复制和粘贴信息是一个费力且容易出错的过程，尤其是在需要收集大量信息时。因此，与其让你的浏览器将网络服务器提供的信息转换为你能看到的内容，不如以**超文本标记语言（HTML）**和**级联样式表（CSS）**代码的形式编程收集这些数据，并处理它以提取有用的信息。HTML 提供了网站的基本结构，并告诉网页如何显示内容（例如，标题、段落、项目符号列表等），而 CSS 有助于设置内容样式，并告诉网页应如何呈现 HTML 元素（例如，颜色、布局、字体等）。

本小节将向你展示使用 `BeautifulSoup` Python 包[^2]进行网络抓取的基础知识，以及使用 `requests` Python 包[^3]访问 NASA“每日天文图片”API 的基础知识。

[^2]: https://beautiful-soup-4.readthedocs.io/en/latest/
[^3]: https://requests.readthedocs.io/en/latest/

## 2.8. 从网络获取数据

![图 2.2 Craigslist 上一居室公寓广告的网页。](img/5b368d32226263d46af1c79e942ab764_77_0.png)

### 2.8.1 网络抓取

#### 2.8.1.1 HTML 和 CSS 选择器

当你在浏览器中输入 URL 时，你的浏览器会连接到该 URL 的网络服务器，并请求网站的*源代码*。这是浏览器转换为你能看到的内容的数据；因此，如果我们打算通过抓取网站来创建自己的数据，我们必须首先了解这些数据是什么样子的。例如，假设我们有兴趣了解温哥华 Craigslist[^4]上最近可用的一居室公寓的平均租金（每平方英尺）。当我们访问温哥华 Craigslist 网站并搜索一居室公寓时，我们应该会看到类似图 2.2 的内容。

根据浏览器向我们显示的内容，很容易找到每个列出公寓的面积和价格。但我们希望能够使用 Python 获取这些信息，而无需任何人工操作或复制粘贴。我们通过检查网络服务器实际发送给浏览器显示的*源代码*来实现这一点。我们在下面展示了一个片段；完整的源代码包含在本书的代码中[^5]：

[^4]: https://vancouver.craigslist.org
[^5]: https://github.com/UBC-DSCI/introduction-to-datascience-python/blob/main/source/data/website_source.txt

```html
<span class="result-meta">
    <span class="result-price">$800</span>
    <span class="housing">
        1br -
    </span>
    <span class="result-hood"> (13768 108th Avenue)</span>
    <span class="result-tags">
        <span class="maptag" data-pid="6786042973">map</span>
    </span>
    <span class="banish icon icon-trash" role="button">
        <span class="screen-reader-text">hide this posting</span>
    </span>
    <span class="unbanish icon icon-trash red" role="button"></span>
    <a href="#" class="restore-link">
        <span class="restore-narrow-text">restore</span>
        <span class="restore-wide-text">restore this posting</span>
    </a>
    <span class="result-price">$2285</span>
</span>
```

哎呀……你可以看出网页的源代码并不是为人类轻松理解而设计的。然而，如果你仔细查看，你会发现我们感兴趣的信息隐藏在杂乱的内容中。例如，在上面片段的顶部附近，你可以看到一行看起来像

```html
<span class="result-price">$800</span>
```

这个片段肯定存储了某个公寓的价格。经过进一步调查，你应该能够找到诸如列表的日期和时间、列表的地址等信息。因此，这个源代码很可能包含我们感兴趣的所有信息。

让我们更深入地研究上面的那行代码。你可以看到那段代码有一个*开始标签*（介于 < 和 > 之间的单词，如 <span>）和一个*结束标签*（相同但带斜杠，如 </span>）。HTML 源代码通常将数据存储在像这样的开始和结束标签之间。标签是告诉网络浏览器如何显示或格式化内容的关键词。在上面，你可以看到我们想要的信息（$800）存储在开始和结束标签（<span> 和 </span>）之间。在开始标签中，你还可以看到一个非常有用的“class”（有时包含在开始标签中的一个特殊词）：class="result-price"。因为我们希望 R 以编程方式遍历网站的所有源代码以查找公寓价格，所以也许我们可以查找所有具有 "result-price" 类的标签，并获取开始和结束标签之间的信息。确实，看看上面源代码片段的另一行：

```html
span class="result-price">$2285</span>
```

这是另一个公寓列表的价格，围绕它的标签具有 "result-price" 类。太好了！现在我们知道要寻找的模式了——在具有 "result-price" 类的开始和结束标签之间的美元金额——我们应该能够使用代码从源代码中提取所有匹配的模式以获取我们的数据。这种“模式”称为 *CSS 选择器*（其中 CSS 代表**级联样式表**）。

以上是“寻找要查找的模式”的一个简单示例；许多网站要大得多、复杂得多，它们的网站源代码也是如此。幸运的是，有一些工具可以使这个过程更容易。例如，SelectorGadget[^6] 是一个开源工具，可以简化识别和查找 CSS 选择器的过程。在本章末尾的附加资源部分，我们提供了一个简短视频的链接，介绍如何安装和使用 SelectorGadget 工具来获取用于网络抓取的 CSS 选择器。安装并启用该工具后，你可以单击你想要相应选择器的网站元素。例如，如果我们单击公寓列表的价格，我们会发现 SelectorGadget 在其工具栏中向我们显示选择器 `.result-price`，并突出显示使用该选择器将获取的所有其他公寓价格（图 2.3）。

如果我们然后单击公寓列表的面积，SelectorGadget 会向我们显示 `span` 选择器，并突出显示页面上的许多行；这表明 `span` 选择器不够具体，无法仅捕获公寓面积（图 2.4）。

为了缩小选择器的范围，我们可以单击我们*不*想要的突出显示元素之一。例如，我们可以取消选择“图片/地图”链接，结果只有我们想要的数据使用 `.housing` 选择器突出显示（图 2.5）。

因此，要抓取有关公寓列表面积和租金价格的信息，我们需要分别使用两个 CSS 选择器 `.housing` 和 `.result-price`。选择器小工具将它们作为逗号分隔的列表返回给我们（这里是 `.housing`, `.result-price`），这正是如果我们使用多个 CSS 选择器时需要提供给 Python 的格式。

### 注意：你被允许抓取该网站吗？

在从网络抓取数据*之前*，你应该始终检查是否*允许*抓取它。有两份文件很重要

[^6]: https://selectorgadget.com/

## 第二章 从本地和网络读取数据

![](img/5b368d32226263d46af1c79e942ab764_80_0.png)

图 2.3 在 Craigslist 网页上使用 SelectorGadget 获取用于获取公寓价格的 CSS 选择器。

![](img/5b368d32226263d46af1c79e942ab764_80_1.png)

图 2.4 在 Craigslist 网页上使用 SelectorGadget 获取用于获取公寓面积的 CSS 选择器。

## 2.8. 从网络获取数据

![](img/5b368d32226263d46af1c79e942ab764_81_0.png)

图 2.5 在 Craigslist 网页上使用 SelectorGadget 将 CSS 选择器细化为最适合获取公寓面积的选择器。

这涉及到两个关键文件：`robots.txt` 文件和服务条款文档。如果我们查看 Craigslist 的服务条款文档<sup>7</sup>，会发现以下文字：“*您同意不通过机器人、爬虫、脚本、抓取器、爬行器或任何自动化或手动等效方式（例如，手动）复制/收集 CL 内容*”。因此，很遗憾，未经明确许可，我们不允许抓取该网站。

现在该怎么办？嗯，我们*可以*请求 Craigslist 的所有者允许抓取。然而，我们不太可能得到回复，即使得到回复，他们也不太可能给予许可。更现实的答案是，我们根本无法抓取 Craigslist。如果我们仍然想获取温哥华的租金数据，就必须另寻他处。为了继续学习如何从网络抓取数据，让我们改为从维基百科抓取加拿大城市的人口数据。我们已经检查了服务条款文档<sup>8</sup>，其中并未提及禁止网络抓取。我们将使用 SelectorGadget 工具选择我们感兴趣的元素（城市名称和人口数量），并取消选择其他元素以表明我们不感兴趣（省份名称），如图 2.6 所示。

<sup>7</sup>https://www.craigslist.org/about/terms.of.use
<sup>8</sup>https://foundation.wikimedia.org/wiki/Terms_of_Use/en

![](img/5b368d32226263d46af1c79e942ab764_82_0.png)

图 2.6 在维基百科网页上使用 SelectorGadget。

我们将在本章末尾的附加资源部分提供一个关于此过程的简短视频教程链接。SelectorGadget 在其工具栏中提供了以下 CSS 选择器列表供使用：

```
td:nth-child(8) ,
td:nth-child(4) ,
.largestCities-cell-background+ td a
```

现在我们已经获得了描述目标元素属性的 CSS 选择器，就可以使用它们在网页中查找特定元素并提取数据。

### 2.8.1.2 使用 BeautifulSoup 进行抓取

我们将使用 requests 和 BeautifulSoup Python 包从维基百科页面抓取数据。加载这些包后，我们通过将 URL 以引号形式传递给 requests.get 函数来告诉 Python 我们想要抓取哪个页面。该函数获取页面的原始 HTML，然后我们将其传递给 BeautifulSoup 函数进行解析：

```
import requests
import bs4

wiki = requests.get("https://en.wikipedia.org/wiki/Canada")
page = bs4.BeautifulSoup(wiki.content, "html.parser")
```

requests.get 函数会下载指定 URL 页面的 HTML 源代码，就像你的浏览器访问该网站时所做的那样。但 `requests.get` 函数不会向你显示网站，而是直接返回 HTML 源代码本身——存储在 `wiki.content` 变量中——然后我们使用 `BeautifulSoup` 进行解析，并将其存储在 `page` 变量中。接下来，我们将从 SelectorGadget 获得的 CSS 选择器传递给 `page` 对象的 `select` 方法。请确保用引号将选择器括起来；`select` 期望参数是字符串。我们将 `select` 函数的结果存储在 `population_nodes` 变量中。请注意，`select` 返回一个列表；为了清晰起见，下面我们只打印列表的前 5 个元素。

```
population_nodes = page.select(
    "td:nth-child(8) , td:nth-child(4) , .largestCities-cell-background+ td a"
)
population_nodes[:5]
```

```
[<a href="/wiki/Greater_Toronto_Area" title="Greater Toronto Area">Toronto</a>,
 <td style="text-align:right;">6,202,225</td>,
 <a href="/wiki/London,_Ontario" title="London, Ontario">London</a>,
 <td style="text-align:right;">543,551
 </td>,
 <a href="/wiki/Greater_Montreal" title="Greater Montreal">Montreal</a>]
```

`population_nodes` 列表中的每个项目都是 HTML 文档中与你指定的 CSS 选择器匹配的*节点*。一个*节点*是一个 HTML 标签对（例如，定义表格单元格的 `<td>` 和 `</td>`）与存储在标签之间的内容的组合。对于我们指定的 CSS 选择器 `td:nth-child(4)`，一个会被选中的示例节点是：

```
<td style="text-align:left;">
<a href="/wiki/London,_Ontario" title="London, Ontario">London</a>
</td>
```

接下来，我们使用 `get_text` 函数从节点中提取有意义的数据——换句话说，我们去除了 HTML 代码语法和标签。对于上面的示例节点，`get_text` 函数返回 "London"。为了清晰起见，我们再次只显示前 5 个元素。

```
[row.get_text() for row in population_nodes[:5]]
```

```
['Toronto', '6,202,225', 'London', '543,551\n', 'Montreal']
```

太棒了！我们似乎已经从原始 HTML 源代码中提取出了感兴趣的数据。但我们还没有完全完成；数据尚未处于数据分析的最佳格式。城市名称和人口都编码为单个向量中的字符，而不是位于一个数据框中，其中一列是城市（字符型），另一列是人口（数值型）（就像电子表格一样）。此外，人口数据包含逗号（对程序化处理数字没有用），有些甚至在末尾包含换行符（\n）。在第三章中，我们将学习更多关于如何使用 Python 将此类数据整理成更适合数据分析的格式。

### 2.8.1.3 使用 read_html 进行抓取

使用 requests 和 BeautifulSoup 基于 CSS 选择器提取数据是从网络抓取数据的一种非常通用的方法，尽管可能有点复杂。幸运的是，pandas 提供了 `read_html` 函数，当数据在网页上已经以表格格式呈现时，这是一种更简单的尝试方法。`read_html` 函数接受一个参数——要抓取的页面的 URL——并返回一个数据框列表，对应于它在该 URL 找到的所有表格。我们可以在下面看到，`read_html` 在加拿大的维基百科页面上找到了 17 个表格。

```
canada_wiki_tables = pd.read_html("https://en.wikipedia.org/wiki/Canada")
len(canada_wiki_tables)
```

17

在手动浏览这些表格后，我们发现包含加拿大最大都市区人口数量的表格位于索引 1。我们使用 `droplevel` 方法来简化结果数据框中的列名：

```
canada_wiki_df = canada_wiki_tables[1]
canada_wiki_df.columns = canada_wiki_df.columns.droplevel()
canada_wiki_df
```

| 排名 | 名称 | 省份 | 人口 | 排名.1 | \n |
|---|---|---|---|---|---|
| 0 | 1 | Toronto | Ontario | 6202225 | 11 |
| 1 | 2 | Montreal | Quebec | 4291732 | 12 |
| 2 | 3 | Vancouver | British Columbia | 2642825 | 13 |
| 3 | 4 | Ottawa-Gatineau | Ontario-Quebec | 1488307 | 14 |
| 4 | 5 | Calgary | Alberta | 1481806 | 15 |
| 5 | 6 | Edmonton | Alberta | 1418118 | 16 |
| 6 | 7 | Quebec City | Quebec | 839311 | 17 |
| 7 | 8 | Winnipeg | Manitoba | 834678 | 18 |
| 8 | 9 | Hamilton | Ontario | 785184 | 19 |
| 9 | 10 | Kitchener-Cambridge-Waterloo | Ontario | 575847 | 20 |
| 名称.1 | 省份.1 | 人口.1 | 未命名: 8_level_1 | \n |
|---|---|---|---|---|
| 0 | London | Ontario | 543551 | NaN |
| 1 | Halifax | Nova Scotia | 465703 | NaN |
| 2 | St. Catharines-Niagara | Ontario | 433604 | NaN |
| 3 | Windsor | Ontario | 422630 | NaN |
| 4 | Oshawa | Ontario | 415311 | NaN |
| 5 | Victoria | British Columbia | 397237 | NaN |

（续下页）

> https://pandas.pydata.org/docs/reference/api/pandas.read_html.html

我们再次成功从原始HTML源代码中提取了感兴趣的数据——但这次使用的是便捷的`read_html`函数，无需显式使用CSS选择器。然而，我们仍需对结果进行一些清理。回顾图2.6，可以看到表格包含两组列（例如`Name`和`Name.1`），我们需要设法将它们合并。在第3章中，我们将进一步学习如何将数据*整理*成适合数据分析的有用格式。

### 2.8.2 使用API

如今，许多网站不再通过URL提供数据文件供下载，而是提供可通过Python等编程语言访问的API。使用API的好处在于数据提供者能更好地控制其向用户提供的数据。然而，与网络爬取不同，访问API没有跨网站的统一方式。每个网站通常都有为其特定用例设计的专属API。因此，本书仅提供一个通过API获取数据的示例，希望能让你掌握基本概念，以便在需要时学习使用其他API。具体而言，本书将展示如何使用Python的`requests`包从NASA“每日天文图片”API获取数据的基础知识（顺便说一句，这是获取桌面背景的绝佳资源——请查看图2.7中2023年7月13日的Rho-Ophiuchi星云复合体的震撼图片[NASA *et al.*, Accessed Online: 2023]！）。

首先，你需要访问NASA API页面<sup>10</sup>并生成API密钥（即用于在访问API时识别你的密码）。请注意，需要提供有效的电子邮件地址与密钥关联。注册表单如图2.8所示。填写基本信息后，你将通过邮件收到令牌。请务必将密钥存放在安全位置并保密。

<sup>10</sup>https://api.nasa.gov/

**注意：请谨慎考虑你的API使用方式。**

当你访问API时，你正在启动从网络服务器到计算机的数据传输。网络服务器运行成本高昂且资源有限。如果你试图一次性请求*过多数据*，可能会消耗服务器大量带宽。如果你请求数据*过于频繁*——例如快速连续向服务器发送大量请求——也可能导致服务器过载，无法与其他用户通信。大多数服务器设有机制，若你操作不当会撤销访问权限，但你应通过格外谨慎地编写和运行代码来预防问题发生。同时请记住，当网站所有者授予你API访问权限时，通常也会规定你可以请求的数据量限制（或*配额*）。注意不要超出配额！因此，在尝试使用API之前，我们将先访问NASA网站[^1]，了解使用API时应遵守的限制。这些限制在图2.9中概述。

[^1] https://api.nasa.gov/

查阅NASA网站后，似乎我们每小时最多可发送1,000次请求。这对于本节的目的来说应该绰绰有余。

#### 2.8.2.1 访问NASA API

NASA API是一种*HTTP API*：这是一种特别常见的API类型，你可以像访问普通网站一样通过访问特定URL获取数据。要向NASA API发起查询，我们需要指定三件事。首先，指定API的URL*端点*，这只是一个帮助远程服务器理解你试图访问哪个API的URL。NASA提供多种API，每种都有自己的端点；对于NASA“每日天文图片”API，URL端点是https://api.nasa.gov/planetary/apod。其次，我们编写`?`，表示后面将列出*查询参数*。最后，我们指定一系列`parameter=value`形式的查询参数，用`&`字符分隔。NASA“每日天文图片”API接受图2.10所示的参数。

例如，要获取2023年7月13日的每日图片，API查询将包含两个参数：`api_key=YOUR_API_KEY`和`date=2023-07-13`。记得将`YOUR_API_KEY`替换为你从NASA邮件中收到的API密钥。将所有内容组合起来，查询将如下所示：

```
https://api.nasa.gov/planetary/apod?api_key=YOUR_API_KEY&date=2023-07-13
```

如果你尝试将此URL放入网页浏览器，实际上会发现服务器用一些文本响应你的请求：

```
{"date":"2023-07-13","explanation":"A mere 390 light-years away, Sun-like stars and future planetary systems are forming in the Rho Ophiuchi molecular cloud complex, the closest star-forming region to our fair planet. The James Webb Space Telescope's NIRCam peered into the nearby natal chaos to capture this infrared image at an inspiring scale. The spectacular cosmic snapshot was released to celebrate the successful first year of Webb's exploration of the Universe. The frame spans less than a light-year across the Rho Ophiuchi region and contains about 50 young stars. Brighter stars clearly sport Webb's characteristic pattern of diffraction spikes. Huge jets of shocked molecular hydrogen blasting from newborn stars are red in the image, with the large, yellowish dusty cavity carved out by the energetic young star near its center. Near some stars in the stunning image are shadows cast by their protoplanetary disks.","hdurl":"https://apod.nasa.gov/apod/image/2307/STScI-01_RhoOph.png","media_type":"image","service_version":"v1","title":"Webb's Rho Ophiuchi","url":"https://apod.nasa.gov/apod/image/2307/STScI-01_RhoOph1024.png"}
```

太棒了！这里确实有一些数据，但有点难以看清全部内容。事实证明，这是一种称为*JSON*（JavaScript对象表示法）的常见数据格式。本书中我们不会经常遇到这种数据，但目前你可以像解释Python字典一样解释这些数据：这些是用逗号分隔的`键` : `值`对。例如，如果你仔细观察，会发现第一条记录的 `"date":"2023-07-13"`，这表明我们确实成功接收到了对应2023年7月13日的数据。

因此，我们现在的工作是用Python以编程方式完成所有这些操作。我们将加载 `requests` 包，并使用 `get` 函数进行查询，该函数接受一个URL参数；你会认出这个查询URL与我们之前粘贴到浏览器中的相同。然后，我们将使用 `json` 方法获取响应的JSON表示形式。

```python
import requests

nasa_data_single = requests.get(
    "https://api.nasa.gov/planetary/apod?api_key=YOUR_API_KEY&date=2023-07-13"
).json()
nasa_data_single
```

```python
{'date': '2023-07-13',
 'explanation': "A mere 390 light-years away, Sun-like stars and future planetary systems are forming in the Rho Ophiuchi molecular cloud complex, the closest star-forming region to our fair planet. The James Webb Space Telescope's NIRCam peered into the nearby natal chaos to capture this infrared image at an inspiring scale. The spectacular cosmic snapshot was released to celebrate the successful first year of Webb's exploration of the Universe. The frame spans less than a light-year across the Rho Ophiuchi region and contains about 50 young stars. Brighter stars clearly sport Webb's characteristic pattern of diffraction spikes. Huge jets of shocked molecular hydrogen blasting from newborn stars are red in the image, with the large, yellowish dusty cavity carved out by the energetic young star near its center. Near some stars in the stunning image are shadows cast by their protoplanetary disks.",
 'hdurl': 'https://apod.nasa.gov/apod/image/2307/STScI-01_RhoOph.png',
 'media_type': 'image',
 'service_version': 'v1',
 'title': "Webb's Rho Ophiuchi",
 'url': 'https://apod.nasa.gov/apod/image/2307/STScI-01_RhoOph1024.png'}
```

我们可以通过使用 `start_date` 和 `end_date` 参数一次性获取更多记录，如图2.10中的参数表所示。让我们获取2023年5月1日至2023年7月13日之间的所有记录，并将结果存储在一个名为 `nasa_data` 的对象中；现在响应将以Python列表的形式呈现。列表中的每个项目将对应一天的记录（就像 `nasa_data_single` 对象一样），总共有74个项目，对应起始日期和结束日期之间的每一天：

```python
nasa_data = requests.get(
    "https://api.nasa.gov/planetary/apod?api_key=YOUR_API_KEY&start_date=2023-05-01&end_date=2023-07-13"
).json()
len(nasa_data)
```

## 第2章 从本地和网络读取数据

为了使用本书中的技术进行进一步的数据处理，你需要将这个字典列表转换为pandas数据框。在这里，我们将从JSON数据中提取日期、标题、版权和url变量，并使用提取的信息构建一个pandas DataFrame。

> 注意：理解此代码对于本书的后续内容并非必需。它是为了那些希望在自己的数据分析中将JSON数据解析为pandas数据框的读者而包含的。

```python
data_dict = {
    "date":[],
    "title": [],
    "copyright" : [],
    "url": []
}

for item in nasa_data:
    if "copyright" not in item:
        item["copyright"] = None
    for entry in ["url", "title", "date", "copyright"]:
        data_dict[entry].append(item[entry])

nasa_df = pd.DataFrame(data_dict)
nasa_df
```

```
        date                                          title
0  2023-05-01                              Carina Nebula North
1  2023-05-02                          Flat Rock Hills on Mars
2  2023-05-03       Centaurus A: A Peculiar Island of Stars
3  2023-05-04  The Galaxy, the Jet, and a Famous Black Hole
4  2023-05-05                      Shackleton from ShadowCam
..        ...                                             ...
69 2023-07-09                          Doomed Star Eta Carinae
70 2023-07-10          Stars, Dust and Nebula in NGC 6559
71 2023-07-11                    Sunspots on an Active Sun
72 2023-07-12       Rings and Bar of Spiral Galaxy NGC 1398
73 2023-07-13                       Webb's Rho Ophiuchi

                                          copyright
0                                    \nCarlos Taylor\n
1  \nNASA, \nJPL-Caltech, \nMSSS;\nProcessing: Ne...
2  \nMarco Lorenzi,\nAngus Lau & Tommy Tse; \nTex...
3                                               None
4                                               None
..                                                ...
69  \nNASA, \nESA, \nHubble;\n Processing & \nLice...
70                  \nAdam Block,\nTelescope Live\n
71                                               None
72                                               None
73                                               None

                                                url
0  https://apod.nasa.gov/apod/image/2305/CarNorth...
1  https://apod.nasa.gov/apod/image/2305/FlatMars...
2  https://apod.nasa.gov/apod/image/2305/NGC5128_...
3   https://apod.nasa.gov/apod/image/2305/pia23122...
4   https://apod.nasa.gov/apod/image/2305/shacklet...
..  ...
69  https://apod.nasa.gov/apod/image/2307/EtaCarin...
70  https://apod.nasa.gov/apod/image/2307/NGC6559_...
71  https://apod.nasa.gov/apod/image/2307/SpottedS...
72  https://apod.nasa.gov/apod/image/2307/Ngc1398_...
73  https://apod.nasa.gov/apod/image/2307/STScI-01...

[74 rows x 4 columns]
```

成功——我们使用NASA API创建了一个小型数据集。这些数据也与我们通过网络抓取获得的数据大不相同；提取的信息以JSON格式提供，而不是原始HTML代码（尽管并非*每个*API都会以如此好的格式提供数据）。从现在开始，`nasa_df` 数据框存储在你的机器上，你可以随心所欲地操作它。例如，你可以使用 `pandas.to_csv` 将其保存到文件，并使用 `pandas.read_csv` 在以后再次将其读入Python；在阅读接下来的几章之后，你将掌握做更有趣事情的技能。如果你决定要向各种NASA API请求更多数据（有关可能实现的更多示例，请参阅此处的精彩NASA API列表[^12]），请像往常一样注意你请求的数据量以及请求的频率。

## 2.9 练习

本章涵盖材料的实践练习可以在随附的工作表仓库[^13]的“从本地和网络读取数据”行中找到。你可以通过点击“launch binder”按钮在浏览器中启动工作表的交互式版本。你也可以通过点击“view worksheet”预览工作表的非交互式版本。如果你决定下载工作表并在自己的机器上运行，请确保遵循[第13章](https://worksheets.python.datasciencebook.ca)中找到的计算机设置说明。这将确保工作表提供的自动反馈和指导能够按预期运行。

[^12]: https://api.nasa.gov/
[^13]: https://worksheets.python.datasciencebook.ca

## 2.10 附加资源

- pandas文档<sup>14</sup>提供了本章涵盖函数的文档。如果你想了解更多关于这些函数、可以使用的完整参数集以及其他相关函数，应该查看此处。
- 有时你可能会遇到格式非常糟糕的数据，以至于本章涵盖的读取函数无法工作。在这种情况下，你可以参考《Python for Data Analysis》<sup>16</sup> [McKinney, 2012] 的数据加载章节<sup>15</sup>，其中详细介绍了Python如何将文件中的文本解析为数据框。
- Udacity课程《Linux Command Line Basics》中的一个视频<sup>17</sup>很好地解释了绝对路径与相对路径的区别。
- 如果你阅读了关于通过抓取和API从网络获取数据的小节，我们提供了两个配套教程视频链接，介绍如何使用SelectorGadget工具获取所需的CSS选择器，用于：
    - 提取Craigslist上的公寓列表数据<sup>18</sup>，以及
    - 从维基百科提取加拿大城市名称和人口<sup>19</sup>。

<sup>14</sup> https://pandas.pydata.org/docs/getting_started/index.html
<sup>15</sup> https://wesmckinney.com/book/accessing-data.html#io_flat_files
<sup>16</sup> https://wesmckinney.com/book/
<sup>17</sup> https://www.youtube.com/embed/ephId3mYu9o
<sup>18</sup> https://www.youtube.com/embed/YdIWI6K64zo
<sup>19</sup> https://www.youtube.com/embed/O9HKbdhqYzk

## 3 清洗与整理数据

### 3.1 概述

本章的核心是定义整洁数据——一种适合分析的数据格式——以及将原始数据转换为该格式所需的工具。我们将结合一个真实的数据科学应用案例来讲解，以提供更完整的案例实践练习。

### 3.2 章节学习目标

学完本章后，读者将能够：

- 定义“整洁数据”这一术语。
- 讨论以整洁数据格式存储数据的优势。
- 定义Python中的序列和数据框，并描述它们之间的关系。
- 描述Python中常见的数据类型及其用途。
- 使用以下函数完成相应的数据整理任务：
    - `melt`
    - `pivot`
    - `reset_index`
    - `str.split`
    - `agg`
    - `assign` 和常规列赋值
    - `groupby`
    - `merge`
- 使用以下运算符完成相应的数据整理任务：
    - `==`, `!=`, `<`, `>`, `<=`, 和 `>=`
    - `isin`
    - `&` 和 `|`
    - `[]`, `loc[]`, 和 `iloc[]`

### 3.3 数据框与序列

在第1章和第2章中，我们重点介绍了数据框：我们学习了如何将数据作为数据框导入Python，以及如何在Python中对数据框执行基本操作。在本书的剩余部分，我们将继续沿用这一模式。我们将使用的绝大多数工具都要求数据在Python中以pandas数据框的形式表示。因此，在本节中，我们将更深入地探讨数据框是什么以及它们在Python中如何表示。这些知识将有助于我们在数据分析中有效地利用这些对象。

#### 3.3.1 什么是数据框？

数据框是Python中用于存储数据的类表格结构。学习数据框很重要，因为实践中遇到的大多数数据都可以自然地存储为表格。为了精确定义数据框，我们需要引入几个技术术语：

- **变量**：可以测量的特征、数字或量。
- **观测**：针对给定实体的所有测量值。
- **值**：针对给定实体的单个变量的单次测量值。

根据这些定义，**数据框**是Python中一种设计用于存储观测、变量及其值的表格数据结构。最常见的是，数据框中的每一列对应一个变量，每一行对应一个观测。例如，图3.1展示了一个城市人口数据集。这里的变量是“地区、年份、人口”；这些都是可以收集或测量的属性。第一个观测是“Toronto, 2016, 2235145”；这些是数据集中第一个实体对应的三个变量的值。数据集中总共有13个实体，对应图3.1中的13行。

![](img/5b368d32226263d46af1c79e942ab764_95_0.png)

**图3.1** 一个存储加拿大各地区人口数据的数据框。在此示例数据框中，对应温哥华市观测的行被标记为黄色，对应人口变量的列被标记为蓝色。

#### 3.3.2 什么是序列？

在Python中，`pandas` **序列**是可以包含一个或多个元素（类似列表）的对象。它们是单列的、有序的、可索引的，并且可以包含任何数据类型。`pandas`包使用`Series`对象来表示数据框中的列。`Series`可以包含混合数据类型，但良好的实践是在一个序列中只包含单一类型，因为一个变量的所有观测值应该是相同类型。Python有几种不同的基本数据类型，如[表3.1](#)所示。你可以使用`pd.Series()`函数创建一个`pandas`序列。例如，要创建如[图3.2](#)所示的`region`序列，你可以编写以下代码。

```python
import pandas as pd

region = pd.Series(["Toronto", "Montreal", "Vancouver", "Calgary", "Ottawa"])
region
```

```
0     Toronto
1    Montreal
```

![](img/5b368d32226263d46af1c79e942ab764_96_0.png)

**图3.2** 一个类型为字符串的pandas序列示例。

（接上页）

```
2    Vancouver
3    Calgary
4    Ottawa
dtype: object
```

在Python中，确保使用正确的类型表示数据非常重要。我们在本书中使用的许多pandas函数对不同数据类型的处理方式不同。你应该使用`int`和`float`类型来表示数字并进行算术运算。`int`类型用于没有小数点的整数，而`float`类型用于有小数点的数字。`bool`类型是布尔变量，只能取两个值之一：`True`或`False`。字符串类型用于表示应被视为“文本”的数据，例如单词、名称、路径、URL等。`NoneType`是Python中的一种特殊类型，用于表示无值；例如，当数据缺失时可能会出现这种情况。Python中还有其他基本数据类型，但我们在本教材中通常不会使用它们。

**表3.1** Python中的基本数据类型

| 数据类型 | 缩写 | 描述 | 示例 |
| :--- | :--- | :--- | :--- |
| 整数 | int | 正/负/零整数 | 42 |
| 浮点数 | float | 十进制形式的实数 | 3.14159 |
| 布尔值 | bool | 真或假 | True |
| 字符串 | str | 文本 | "Hello World" |
| 空值 | None-Type | 表示无值 | None |

![](img/5b368d32226263d46af1c79e942ab764_97_0.png)

**图3.3** 数据框与序列类型。

#### 3.3.3 这与数据框有什么关系？

数据框实际上就是一组粘合在一起的序列，每个序列对应一列，并且所有序列必须具有相同的长度。但数据框中的列并不都需要是相同类型。图3.3展示了一个列是不同类型序列的数据框。但通常，一个列*内部*的每个元素应该是相同类型，因为单个变量的值通常都是相同类型。例如，如果变量是城市名称，那么该名称应该是字符串；而如果变量是年份，那么它应该是整数。所以，尽管序列允许你放入不同类型的数据，但最常见（也是良好实践！）的做法是每列只包含一种类型。

> **注意：** 你可以对数据对象使用`type`函数。例如，我们可以检查前几章中使用的加拿大语言数据集`can_lang`的类型，我们看到它是一个`pandas.core.frame.DataFrame`。

```python
can_lang = pd.read_csv("data/can_lang.csv")
type(can_lang)
```

```
pandas.core.frame.DataFrame
```

#### 3.3.4 Python中的数据结构

`Series`和`DataFrame`类型是Python中的*数据结构*，是大多数数据分析的核心。我们使用的`pandas`函数通常根据操作返回一个`DataFrame`或一个`Series`。因为`Series`本质上是简单的`DataFrame`，我们将在文中将`DataFrame`和`Series`统称为“数据框”。Python中还有其他表示数据结构的类型。我们在表3.2中总结了最常见的几种。

**表3.2** Python中的基本数据结构

| 数据结构 | 描述 |
| :--- | :--- |
| list | 一个有序的值集合，可以同时存储多种数据类型。 |
| dict | 一个带标签的数据结构，其中`键`与`值`配对。 |
| Series | 一个*带标签*的有序值集合，可以同时存储多种数据类型。 |
| DataFrame | 一个带标签的数据结构，包含可能不同类型的`Series`列。 |

`list`是一个有序的值集合。要创建一个列表，我们将列表内容放在方括号`[]`内，列表中的每个项目用逗号分隔。`list`可以包含不同类型的值。下面的示例包含六个`str`条目。

```python
cities = ["Toronto", "Vancouver", "Montreal", "Calgary", "Ottawa", "Winnipeg"]
cities
```

```
['Toronto', 'Vancouver', 'Montreal', 'Calgary', 'Ottawa', 'Winnipeg']
```

列表可以直接转换为pandas `Series`。

```python
cities_series = pd.Series(cities)
cities_series
```

```
0      Toronto
1    Vancouver
2     Montreal
3      Calgary
4       Ottawa
5    Winnipeg
dtype: object
```

`dict`，或字典，包含“键”和“值”的配对。你使用键来查找其对应的值。字典使用花括号创建

## 3.3. 数据框与序列

每个条目以左侧的键开始，后跟冒号符号 `:`，然后是值。一个字典可以有多个键值对，每个键值对之间用逗号分隔。键可以采用多种类型（`int` 和 `str` 是常用的），值可以是任何类型；字典中的键值对也可以全部是不同类型。在下面的示例中，我们创建了一个包含两个键的字典："cities" 和 "population"。与每个键关联的值是列表。

```python
population_in_2016 = {
    "cities": ["Toronto", "Vancouver", "Montreal", "Calgary", "Ottawa", "Winnipeg"],
    "population": [2235145, 1027613, 1823281, 544870, 571146, 321484]
}
population_in_2016
```

```
{'cities': ['Toronto',
            'Vancouver',
            'Montreal',
            'Calgary',
            'Ottawa',
            'Winnipeg'],
 'population': [2235145, 1027613, 1823281, 544870, 571146, 321484]}
```

字典可以转换为数据框。键成为列名，值成为这些列中的条目。字典本身是相当简单的对象；使用数据框更为可取，因为这样我们就可以访问 `pandas` 中的内置功能（例如 `loc[]`、`[]` 以及我们将在后续章节中讨论的许多函数）。

```python
population_in_2016_df = pd.DataFrame(population_in_2016)
population_in_2016_df
```

```
         cities  population
0      Toronto     2235145
1    Vancouver     1027613
2     Montreal     1823281
3      Calgary      544870
4       Ottawa      571146
5    Winnipeg      321484
```

当然，无需在传递给 `pd.DataFrame` 之前单独命名字典；我们可以在调用内部直接构造字典。这通常是创建新数据框最方便的方式。

```python
population_in_2016_df = pd.DataFrame({
    "cities": ["Toronto", "Vancouver", "Montreal", "Calgary", "Ottawa", "Winnipeg"],
    "population": [2235145, 1027613, 1823281, 544870, 571146, 321484]
})
population_in_2016_df
```

```
      cities  population
0    Toronto     2235145
1  Vancouver     1027613
2   Montreal     1823281
3    Calgary      544870
4    Ottawa      571146
5  Winnipeg      321484
```

### 3.4 整洁数据

表格数据集可以有多种组织方式。到目前为止，我们看到的数据框都使用了**整洁数据**的组织格式。本章将重点介绍整洁数据格式以及如何将你的原始（且可能杂乱的）数据整理整洁。一个整洁的数据框满足以下三个标准 [Wickham, 2014]：

- 每行是一个单一的观测值，
- 每列是一个单一的变量，
- 每个值是一个单一的单元格（即，它在数据框中的条目不与其他值共享）。

图 3.4 展示了一个满足这三个标准的整洁数据集。

确保数据整洁作为分析的第一步有很多充分的理由。最重要的是，它是一种单一、一致的格式，`pandas` 中几乎每个函数都能识别。无论你的数据中的变量和观测值代表什么，只要数据框是整洁的，你就可以使用相同的工具对其进行操作、绘图和分析。如果你的数据*不*整洁，你就必须在分析中编写特殊的定制代码，这不仅容易出错，而且其他人也难以理解。除了使你的分析更易于他人理解且不易出错之外，整洁的数据通常也更容易被人解读。鉴于这些好处，值得花时间提前将数据整理成整洁的格式。幸运的是，有许多设计精良的 `pandas` 数据清理/整理工具可以帮助你轻松地整理数据。让我们在下面探索它们。

> **注意：** 对于给定的数据集，整洁数据只有一种形式吗？不一定！这取决于你提出的统计问题以及该问题的变量是什么。对于整洁数据，每个变量都应该是自己的列。因此，正如将你的统计问题与适当的数据分析工具相匹配至关重要一样，将你的统计问题与适当的变量相匹配并确保它们作为单独的列呈现以使数据整洁也很重要。

#### 行 = 观测值

| region | year | population |
|---|---|---|
| Toronto | 2016 | 2235145 |
| Vancouver | 2016 | 1027613 |
| Montreal | 2016 | 1823281 |
| Calgary | 2016 | 544870 |
| Ottawa | 2016 | 571146 |
| Winnipeg | 2016 | 321484 |

#### 列 = 变量

| region | year | population |
|---|---|---|
| Toronto | 2016 | 2235145 |
| Vancouver | 2016 | 1027613 |
| Montreal | 2016 | 1823281 |
| Calgary | 2016 | 544870 |
| Ottawa | 2016 | 571146 |
| Winnipeg | 2016 | 321484 |

#### 单元格 = 值

| region | year | population |
|---|---|---|
| Toronto | 2016 | 2235145 |
| Vancouver | 2016 | 1027613 |
| Montreal | 2016 | 1823281 |
| Calgary | 2016 | 544870 |
| Ottawa | 2016 | 571146 |
| Winnipeg | 2016 | 321484 |

图 3.4 整洁数据满足三个标准。

##### 3.4.1 整理数据：使用 `melt` 从宽格式转为长格式

将数据整理成整洁格式的一项常见任务是将存储在不同列中但实际上是同一变量一部分的值合并到一列中。数据通常以这种方式存储，因为这种格式有时更符合人类的阅读和理解习惯，而数据集是由人创建的。在图 3.5 中，左侧的表格是不整洁的“宽”格式，因为年份值（2006、2011、2016）被存储为列名。因此，各城市在这些年份的人口值也被分散在多个列中。

对于人类来说，这个表格易于阅读，这就是为什么你经常会发现数据以这种宽格式存储。然而，当使用 Python 进行数据可视化或统计分析时，这种格式很难处理。例如，如果我们想找到最近的年份，这将具有挑战性，因为年份值被存储为列名，而不是单个列中的值。因此，在应用函数查找最近的年份（例如，使用 `max`）之前，我们必须先提取列名以获取它们的列表，然后应用函数提取最近的年份。如果你想找到给定区域在最近一年的人口值，问题只会变得更糟。一旦数据被整理整洁，这两项任务都会大大简化。

这种格式的数据的另一个问题是，我们不知道每个年份下的数字实际代表什么。这些数字代表人口规模吗？土地面积吗？这并不清楚。为了解决这两个问题，我们可以通过创建一个名为“year”的列和一个名为“population”的列，将此数据集重塑为整洁数据格式。这种使数据“变长”的转换显示为图 3.5 中的右表。请注意，在此转换过程中，我们数据框中的条目数量可能会发生变化。“不整洁”的数据有 5 行和 3 列，总共 15 个条目，而右侧的“整洁”数据有 15 行和 2 列，总共 30 个条目。

我们可以使用 `pandas` 包中的 `melt` 函数在 Python 中实现这种效果。`melt` 函数用于合并列，通常在整理数据时使用，当我们需要使数据框变得更长更窄时。为了学习如何使用 `melt`，我们将通过一个使用 `region_lang_top5_cities_wide.csv` 数据集的示例进行讲解。此数据集包含 2016 年加拿大人口普查中，五个主要加拿大城市（多伦多、蒙特利尔、温哥华、卡尔加里和埃德蒙顿）中将每种语言作为母语的加拿大人数量。首先，我们将使用 `pd.read_csv` 加载（不整洁的）数据。

```python
lang_wide = pd.read_csv("data/region_lang_top5_cities_wide.csv")
lang_wide
```

| | category | language |
|---|---|---|
| 0 | Aboriginal languages | Aboriginal languages, n.o.s. |
| 1 | Non-Official & Non-Aboriginal languages | Afrikaans |
| 2 | Non-Official & Non-Aboriginal languages | Afro-Asiatic languages, n.i.e. |
| 3 | Non-Official & Non-Aboriginal languages | Akan (Twi) |
| 4 | Non-Official & Non-Aboriginal languages | Albanian |
| ... | ... | ... |
| 209 | Non-Official & Non-Aboriginal languages | Wolof |
| 210 | Aboriginal languages | Woods Cree |
| 211 | Non-Official & Non-Aboriginal languages | Wu (Shanghainese) |
| 212 | Non-Official & Non-Aboriginal languages | Yiddish |
| 213 | Non-Official & Non-Aboriginal languages | Yoruba |

| | Toronto | Montréal | Vancouver | Calgary | Edmonton |
|---|---|---|---|---|---|
| 0 | 80 | 30 | 70 | 20 | 25 |
| 1 | 985 | 90 | 1435 | 960 | 575 |
| 2 | 360 | 240 | 45 | 45 | 65 |
| 3 | 8485 | 1015 | 400 | 705 | 885 |

（接下页）

## 3.4. 整洁数据

图3.6左侧的表格以“宽”（杂乱）格式呈现数据。从数据分析的角度来看，这种格式并不理想，因为变量*地区*（多伦多、蒙特利尔、温哥华、卡尔加里和埃德蒙顿）的值被存储为列名。因此，它们不易被我们将应用于数据集的数据分析函数访问。此外，*母语*变量的值分散在多个列中，这将阻止我们进行任何期望的可视化或统计任务，直到我们将它们合并到一个列中。例如，假设我们想知道在所有五个地区中，有多少加拿大人报告其母语是哪种语言。这个问题在当前格式的数据中很难回答。我们*可以*在当前格式的数据中找到答案，但如果我们先整理数据，回答起来会容易得多。如果母语被存储为一个列，如图3.6右侧的整洁数据所示，我们只需使用一行代码（`df["mother_tongue"].max()`）即可获得最大值。

![](img/5b368d32226263d46af1c79e942ab764_104_0.png)

**图3.6** 使用`melt`函数从宽格式转换为长格式。

![](img/5b368d32226263d46af1c79e942ab764_105_0.png)

1. 我们想要重塑的数据框对象
2. 用作标识符变量的列
3. 要创建的新列的名称，其值将来自我们想要合并的**列名**
4. 要创建的新列的名称，其值将来自我们想要合并的**列值**

图3.7 `melt`函数的语法。

图3.7详细说明了我们需要在`melt`函数中指定的参数，以完成此数据转换。

我们使用`melt`将多伦多、蒙特利尔、温哥华、卡尔加里和埃德蒙顿列合并到一个名为`region`的列中，并创建一个名为`mother_tongue`的列，其中包含每个大都市区有多少加拿大人报告每种语言为其母语的计数。

```python
lang_mother_tidy = lang_wide.melt(
    id_vars=["category", "language"],
    var_name="region",
    value_name="mother_tongue",
)
lang_mother_tidy
```

| | category | language | region | mother_tongue |
|---|---|---|---|---|
| 0 | Aboriginal languages | Aboriginal languages, n.o.s. | Toronto | 80 |
| 1 | Non-Official & Non-Aboriginal languages | Afrikaans | | |
| 2 | Non-Official & Non-Aboriginal languages | Afro-Asiatic languages, n.i.e. | | |
| 3 | Non-Official & Non-Aboriginal languages | Akan (Twi) | | |
| 4 | Non-Official & Non-Aboriginal languages | Albanian | | |
| ... | ... | ... | | |
| 1065 | Non-Official & Non-Aboriginal languages | Wolof | | |
| 1066 | Aboriginal languages | Woods Cree | | |
| 1067 | Non-Official & Non-Aboriginal languages | Wu (Shanghainese) | | |
| 1068 | Non-Official & Non-Aboriginal languages | Yiddish | | |
| 1069 | Non-Official & Non-Aboriginal languages | Yoruba | | |

```
1       Toronto           985
2       Toronto           360
3       Toronto          8485
4       Toronto         13260
...     ...              ...
1065    Edmonton          130
1066    Edmonton          155
1067    Edmonton          235
1068    Edmonton           55
1069    Edmonton          700

[1070 rows x 4 columns]
```

> **注意：** 在上面的代码中，对`melt`函数的调用被分成了几行。回顾[第1章](https://example.com)，这在某些情况下是允许的。例如，在调用如上所示的函数时，输入参数位于括号`()`内，Python知道要继续在下一行读取。每行以逗号`,`结尾，使其更易于阅读。像这样将长行拆分成多行是鼓励的，因为它显著提高了代码的可读性。一般来说，你应该将每行代码限制在大约80个字符。

上面的数据现在是整洁的，因为整洁数据的所有三个标准现在都已满足：

1. 所有变量（`category`、`language`、`region`和`mother_tongue`）现在都是数据框中的独立列。
2. 每个观察值，即每个`category`、`language`、`region`以及报告该语言为母语的加拿大人计数，都在单独的一行中。
3. 每个值都是一个单独的单元格，即其在数据框中的行、列位置不与其他值共享。

##### 3.4.2 整理：使用`pivot`从长格式转换为宽格式

假设我们的观察值分布在多行而不是单行中。例如，在[图3.8](https://example.com)中，左侧的表格处于不整洁的长格式，因为`count`列包含三个变量（人口、通勤者和注册公司数量），并且每个观察值（这里是一个地区的人口、通勤者和注册公司数量）的信息被分成了三行。记住：整洁数据的标准之一是每个观察值必须在单独的一行中。

使用这种格式的数据——其中两个或多个变量混合在同一列中——使得应用许多常用的`pandas`函数变得更加困难。

![](img/5b368d32226263d46af1c79e942ab764_107_0.png)

图3.8 从长格式数据转换为宽格式数据。

例如，要找到最大通勤者数量，需要在计算最大值之前增加一个过滤通勤者值的步骤。相比之下，如果数据是整洁的，我们只需要计算通勤者列的最大值。要将这个不整洁的数据集重塑为整洁（在这种情况下，更宽）的格式，我们需要创建名为“population”、“commuters”和“incorporated”的列。这在图3.8的右侧表格中进行了说明。

要在Python中整理这类数据，我们可以使用`pivot`函数。`pivot`函数通常会增加列数（变宽）并减少数据集中的行数。为了学习如何使用`pivot`，我们将通过`region_lang_top5_cities_long.csv`数据集进行一个示例。该数据集包含五个主要城市（多伦多、蒙特利尔、温哥华、卡尔加里和埃德蒙顿）中报告在家和工作时主要语言的加拿大人数量。

```python
lang_long = pd.read_csv("data/region_lang_top5_cities_long.csv")
lang_long
```

| | region | category |
|---|---|---|
| 0 | Montréal | Aboriginal languages |
| 1 | Montréal | Aboriginal languages |
| 2 | Toronto | Aboriginal languages |
| 3 | Toronto | Aboriginal languages |
| 4 | Calgary | Aboriginal languages |

```
...          ...          ...
2135    Calgary  Non-Official & Non-Aboriginal languages
2136  Edmonton  Non-Official & Non-Aboriginal languages
2137  Edmonton  Non-Official & Non-Aboriginal languages
2138 Vancouver  Non-Official & Non-Aboriginal languages
2139 Vancouver  Non-Official & Non-Aboriginal languages

          language          type  count
0   Aboriginal languages, n.o.s.  most_at_home     15
1   Aboriginal languages, n.o.s.  most_at_work      0
2   Aboriginal languages, n.o.s.  most_at_home     50
3   Aboriginal languages, n.o.s.  most_at_work      0
4   Aboriginal languages, n.o.s.  most_at_home      5
...                          ...          ...    ...
2135                      Yoruba  most_at_work      0
2136                      Yoruba  most_at_home    280
2137                      Yoruba  most_at_work      0
2138                      Yoruba  most_at_home     40
2139                      Yoruba  most_at_work      0

[2140 rows x 5 columns]
```

是什么让上面显示的数据集不整洁？在这个例子中，每个观察值是某个地区的一种语言。然而，每个观察值被分成了多行：一行记录`most_at_home`的计数，另一行记录`most_at_work`的计数。假设这个数据的目标是可视化报告在家和工作时主要语言的加拿大人数量之间的关系。使用当前形式的数据进行此操作将很困难，因为这两个变量存储在同一列中。图3.9展示了如何使用`pivot`函数整理这些数据。

图3.10详细说明了我们需要在`pivot`函数中指定的参数。我们将按照图3.10的详细说明应用该函数，然后重命名列。

![](img/5b368d32226263d46af1c79e942ab764_108_0.png)

**图3.9** 使用`pivot`函数从长格式转换为宽格式。

## 3.4. 整洁数据

![](img/5b368d32226263d46af1c79e942ab764_109_0.png)

1.  我们想要重塑的数据框对象
2.  用于创建新数据框索引的列
3.  包含变量名称的列名
4.  包含数值的列名
5.  重置索引

图 3.10 `pivot` 函数的语法。

```python
lang_home_tidy = lang_long.pivot(
    index=["region", "category", "language"],
    columns=["type"],
    values=["count"]
).reset_index()

lang_home_tidy.columns = [
    "region",
    "category",
    "language",
    "most_at_home",
    "most_at_work",
]
lang_home_tidy
```

| | region | category | language | most_at_home | most_at_work |
|---|---|---|---|---|---|
| 0 | Calgary | Aboriginal languages | Aboriginal languages, n.o.s. | 5 | 0 |
| 1 | Calgary | Aboriginal languages | Algonquian languages, n.i.e. | 0 | 0 |
| 2 | Calgary | Aboriginal languages | Algonquin | 0 | 0 |
| ... | ... | ... | ... | ... | ... |
| 1065 | Vancouver | Non-Official & Non-Aboriginal languages | | | |
| 1066 | Vancouver | Non-Official & Non-Aboriginal languages | | | |
| 1067 | Vancouver | Non-Official & Non-Aboriginal languages | | | |
| 1068 | Vancouver | Official languages | | | |
| 1069 | Vancouver | Official languages | | | |

| | | | |
|---|---|---|---|
| 3 | Athabaskan languages, n.i.e. | 0 | 0 |
| 4 | Atikamekw | 0 | 0 |
| ... | ... | ... | ... |
| 1065 | Wu (Shanghainese) | 2495 | 45 |
| 1066 | Yiddish | 10 | 0 |
| 1067 | Yoruba | 40 | 0 |
| 1068 | English | 1622735 | 1330555 |
| 1069 | French | 8630 | 3245 |

[1070 行 x 5 列]

在第一步中，请注意我们添加了对 `reset_index` 的调用。当使用多个列名调用 `pivot` 并传递给 `index` 参数时，这些条目将成为每行的“名称”，当你使用 `[]` 或 `loc` 筛选行时会用到这些名称，而不仅仅是简单的数字。这可能会让人困惑……`reset_index` 的作用是让我们恢复到通常预期的行为，即每行都用一个整数来“命名”。这是一个微妙之处，但主要要点是，当你调用 `pivot` 之后，最好再调用 `reset_index`。

我们应用的第二个操作是重命名列。当我们执行 `pivot` 操作时，它保留了原始列名 "count"，并将 "type" 作为第二个列名添加。一个列有两个名称可能会让人困惑。因此我们重命名，使每个列只有一个名称。

我们可以使用 `info` 函数打印出关于数据框的一些有用信息。第一行告诉我们 `lang_home_tidy` 的类型（它是一个 pandas DataFrame）。第二行告诉我们有多少行：1070，并且要索引这些行，你可以使用 0 到 1069 之间的数字（记住 Python 从 0 开始计数！）。接下来，是关于数据列的打印输出。这里总共有 5 列。它打印出的小表格告诉你每一列的名称、非空值的数量（例如，不是缺失值的条目数量）以及条目的类型。最后两行总结了每一列的类型以及数据框在你的计算机上使用了多少内存。

```python
lang_home_tidy.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 1070 entries, 0 to 1069
Data columns (total 5 columns):
 #   Column          Non-Null Count  Dtype 
---  ------          --------------  ----- 
 0   region          1070 non-null   object
 1   category        1070 non-null   object
 2   language        1070 non-null   object
 3   most_at_home    1070 non-null   int64 
 4   most_at_work    1070 non-null   int64 
dtypes: int64(2), object(3)
memory usage: 41.9+ KB
```

数据现在是整洁的。我们可以再次检查三个标准，以确认这组数据是整洁数据集。

1.  所有统计变量都是数据框中独立的列（即，`most_at_home` 和 `most_at_work` 已被分离到数据框中各自的列中）。
2.  每个观测值（即，每个区域中的每种语言）都在单独的一行中。
3.  每个值都是一个单独的单元格（即，它在数据框中的行、列位置不与其他值共享）。

你可能注意到，整洁数据集中的列数与杂乱数据集中的列数相同。因此，`pivot` 并没有真正“加宽”数据。这只是因为原始的 `type` 列中只有两个类别。如果它有超过两个类别，`pivot` 就会创建更多的列，我们就会看到数据集“加宽”。

##### 3.4.3 整理数据：使用 `str.split` 处理多个分隔符

当多个值存储在同一个单元格中时，数据也不被视为整洁。我们下面展示的数据集比我们之前处理的更杂乱：`Toronto`、`Montréal`、`Vancouver`、`Calgary` 和 `Edmonton` 列将报告其在家和工作主要语言的加拿大人数包含在一列中，由分隔符（`/`）分隔。列名是变量的值，*并且*每个值没有自己的单元格。要将这些杂乱数据转换为整洁数据，我们必须解决这些问题。

```python
lang_messy = pd.read_csv("data/region_lang_top5_cities_messy.csv")
lang_messy
```

| | category | language |
|---|---|---|
| 0 | Aboriginal languages | Aboriginal languages, n.o.s. |
| 1 | Non-Official & Non-Aboriginal languages | Afrikaans |
| 2 | Non-Official & Non-Aboriginal languages | Afro-Asiatic languages, n.i.e. |
| 3 | Non-Official & Non-Aboriginal languages | Akan (Twi) |
| 4 | Non-Official & Non-Aboriginal languages | Albanian |
| ... | ... | ... |
| 209 | Non-Official & Non-Aboriginal languages | Wolof |
| 210 | Aboriginal languages | Woods Cree |
| 211 | Non-Official & Non-Aboriginal languages | Wu (Shanghainese) |
| 212 | Non-Official & Non-Aboriginal languages | Yiddish |
| 213 | Non-Official & Non-Aboriginal languages | Yoruba |

| | Toronto | Montréal | Vancouver | Calgary | Edmonton |
|---|---|---|---|---|---|
| 0 | 50/0 | 15/0 | 15/0 | 5/0 | 10/0 |
| 1 | 265/0 | 10/0 | 520/10 | 505/15 | 300/0 |
| 2 | 185/10 | 65/0 | 10/0 | 15/0 | 20/0 |
| 3 | 4045/20 | 440/0 | 125/10 | 330/0 | 445/0 |
| 4 | 6380/215 | 1445/20 | 530/10 | 620/25 | 370/10 |
| ... | ... | ... | ... | ... | ... |
| 209 | 75/0 | 770/0 | 5/0 | 65/0 | 90/10 |
| 210 | 0/10 | 0/0 | 5/0 | 0/0 | 20/0 |
| 211 | 3130/30 | 760/15 | 2495/45 | 210/0 | 120/0 |
| 212 | 350/20 | 6665/860 | 10/0 | 10/0 | 0/0 |
| 213 | 1080/10 | 45/0 | 40/0 | 350/0 | 280/0 |

[214 行 x 7 列]

首先，我们将使用 `melt` 创建两列，`region` 和 `value`，类似于我们之前所做的。新的 `region` 列将包含区域名称，新的 `value` 列将作为我们需要进一步分离的数据的临时存放位置，即报告在家和工作主要语言的加拿大人数。

```python
lang_messy_longer = lang_messy.melt(
    id_vars=["category", "language"],
    var_name="region",
    value_name="value",
)

lang_messy_longer
```

| | category | language | region | value |
|---|---|---|---|---|
| 0 | Aboriginal languages | Aboriginal languages, n.o.s. | Toronto | 50/0 |
| 1 | Non-Official & Non-Aboriginal languages | Afrikaans | Toronto | 265/0 |
| 2 | Non-Official & Non-Aboriginal languages | Afro-Asiatic languages, n.i.e. | Toronto | 185/10 |
| 3 | Non-Official & Non-Aboriginal languages | Akan (Twi) | Toronto | 4045/20 |
| 4 | Non-Official & Non-Aboriginal languages | Albanian | Toronto | 6380/215 |
| ... | ... | ... | ... | ... |
| 1065 | Non-Official & Non-Aboriginal languages | Wolof | Edmonton | 90/10 |
| 1066 | Aboriginal languages | Woods Cree | Edmonton | 20/0 |
| 1067 | Non-Official & Non-Aboriginal languages | Wu (Shanghainese) | Edmonton | 120/0 |
| 1068 | Non-Official & Non-Aboriginal languages | Yiddish | Edmonton | 0/0 |
| 1069 | Non-Official & Non-Aboriginal languages | Yoruba | Edmonton | 280/0 |

## 3.4. 整洁数据

![](img/5b368d32226263d46af1c79e942ab764_113_0.png)

```
[1070 rows x 4 columns]
```

接下来，我们将把 `value` 列拆分为两列。在基础 Python 中，如果想将字符串 "50/0" 拆分为两个数字 ["50", "0"]，我们会使用字符串的 `split` 方法，并指定在斜杠字符 "/" 处进行拆分。

```
"50/0".split("/")
```

```
['50', '0']
```

`pandas` 包提供了类似的功能，我们可以通过 `str` 方法来访问。因此，要拆分数据框中整个列的所有条目，我们将使用 `str.split` 方法。该方法的输出是一个包含两列的数据框：一列仅包含在家中最常使用每种语言的加拿大人数量，另一列仅包含在工作场所最常使用每种语言的加拿大人数量（按地区划分）。我们从 `lang_messy_longer` 数据框中删除不再需要的 `value` 列，然后将 `str.split` 产生的两列赋值给两个新列。图 3.11 概述了使用 `str.split` 需要指定的内容。

```
tidy_lang = lang_messy_longer.drop(columns=["value"])
tidy_lang[["most_at_home", "most_at_work"]] = lang_messy_longer["value"].str.split("/", expand=True)
tidy_lang
```

| | category | language |
|---|---|---|
| 0 | Aboriginal languages | Aboriginal languages, n.o.s. |
| 1 | Non-Official & Non-Aboriginal languages | Afrikaans |
| 2 | Non-Official & Non-Aboriginal languages | Afro-Asiatic languages, n.i.e. |
| 3 | Non-Official & Non-Aboriginal languages | Akan (Twi) |
| 4 | Non-Official & Non-Aboriginal languages | Albanian |
| ... | ... | ... |
| 1065 | Non-Official & Non-Aboriginal languages | Wolof |
| 1066 | Aboriginal languages | Woods Cree |
| 1067 | Non-Official & Non-Aboriginal languages | Wu (Shanghainese) |
| 1068 | Non-Official & Non-Aboriginal languages | Yiddish |
| 1069 | Non-Official & Non-Aboriginal languages | Yoruba |

```
[1070 rows x 5 columns]
```

这个数据集现在是整洁的吗？如果我们回顾整洁数据的三个标准：

- 每一行是一个单独的观测值，
- 每一列是一个单独的变量，
- 每个值是一个单独的单元格。

我们可以看到，这个数据现在满足了所有三个标准，使其更易于分析。但我们还没有完成。虽然在上面的数据框中看不到，但所有变量实际上都是 `object` 数据类型。我们可以使用 `info` 方法来检查这一点。

```
tidy_lang.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 1070 entries, 0 to 1069
Data columns (total 5 columns):
 #   Column          Non-Null Count  Dtype 
---  ------          --------------  ----- 
 0   category        1070 non-null   object
 1   language        1070 non-null   object
 2   region          1070 non-null   object
 3   most_at_home    1070 non-null   object
 4   most_at_work    1070 non-null   object
dtypes: object(5)
memory usage: 41.9+ KB
```

`pandas` 数据框中的对象列是字符串列或混合类型列。在 [第 3.4.2 节](https://example.com) 的前面示例中，`most_at_home` 和 `most_at_work` 变量是 `int64`（整数），这是一种数值数据类型。这种变化是由于我们读取这个杂乱数据集时的分隔符（`/`）造成的。Python 将这些列作为字符串类型读入，而默认情况下，`str.split` 将返回具有 `object` 数据类型的列。

`region`、`category` 和 `language` 存储为对象类型是有意义的，因为它们包含分类值。然而，假设我们想应用任何将 `most_at_home` 和 `most_at_work` 列视为数字的函数（例如，查找列中数值超过阈值的行）。如果变量存储为 `object`，这将无法实现。幸运的是，`pandas` 中的 `astype` 方法提供了一种自然的方式来解决此类问题：它会将列转换为选定的数据类型。在这种情况下，我们选择 `int` 数据类型来表示这些变量包含整数计数。请注意，下面我们将新的数值序列*赋值*给 `tidy_lang` 中的 `most_at_home` 和 `most_at_work` 列；我们之前在 [第 1.9 节](#) 中见过这种语法，并且我们将在本章后面的 [第 3.11 节](#) 中更深入地讨论它。

```
tidy_lang["most_at_home"] = tidy_lang["most_at_home"].astype("int")
tidy_lang["most_at_work"] = tidy_lang["most_at_work"].astype("int")
tidy_lang
```

| | category | language |
|---|---|---|
| 0 | Aboriginal languages | Aboriginal languages, n.o.s. |
| 1 | Non-Official & Non-Aboriginal languages | Afrikaans |
| 2 | Non-Official & Non-Aboriginal languages | Afro-Asiatic languages, n.i.e. |
| 3 | Non-Official & Non-Aboriginal languages | Akan (Twi) |
| 4 | Non-Official & Non-Aboriginal languages | Albanian |
| ... | ... | ... |
| 1065 | Non-Official & Non-Aboriginal languages | Wolof |
| 1066 | Aboriginal languages | Woods Cree |
| 1067 | Non-Official & Non-Aboriginal languages | Wu (Shanghainese) |
| 1068 | Non-Official & Non-Aboriginal languages | Yiddish |
| 1069 | Non-Official & Non-Aboriginal languages | Yoruba |

| | region | most_at_home | most_at_work |
|---|---|---|---|
| 0 | Toronto | 50 | 0 |
| 1 | Toronto | 265 | 0 |
| 2 | Toronto | 185 | 10 |
| 3 | Toronto | 4045 | 20 |
| 4 | Toronto | 6380 | 215 |
| ... | ... | ... | ... |
| 1065 | Edmonton | 90 | 10 |
| 1066 | Edmonton | 20 | 0 |
| 1067 | Edmonton | 120 | 0 |
| 1068 | Edmonton | 0 | 0 |
| 1069 | Edmonton | 280 | 0 |

```
[1070 rows x 5 columns]
```

```
tidy_lang.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 1070 entries, 0 to 1069
Data columns (total 5 columns):
 #   Column        Non-Null Count  Dtype 
---  ------        --------------  ----- 
 0   category      1070 non-null   object
 1   language      1070 non-null   object
 2   region        1070 non-null   object
 3   most_at_home  1070 non-null   int64
 4   most_at_work  1070 non-null   int64
dtypes: int64(2), object(3)
memory usage: 41.9+ KB
```

现在我们看到 `most_at_home` 和 `most_at_work` 列是 `int64` 数据类型，表明它们是整数数据类型（即数字）。

### 3.5 使用 [] 提取行或列

既然 `tidy_lang` 数据确实是*整洁的*，我们就可以开始使用 `pandas` 强大的函数套件来操作它了。我们将首先回顾 [第 1 章](https://datasciencebook.ca/chapters.html#tidy) 中的 `[]`，它允许我们获取数据框的行**或**列的子集。本节将重点介绍 `[]` 函数的更高级用法，包括深入探讨可以在 `[]` 中用于选择行子集的各种逻辑语句。

#### 3.5.1 按名称提取列

回想一下，如果我们提供一个列名列表，`[]` 会返回一个包含这些列名对应列的数据框子集。假设我们想从 `tidy_lang` 数据集中选择 `language`、`region`、`most_at_home` 和 `most_at_work` 列。使用我们在 [第 1 章](https://datasciencebook.ca/chapters.html#tidy) 中学到的知识，我们可以将所有这些列名传递到方括号中。

```
tidy_lang[["language", "region", "most_at_home", "most_at_work"]]
```

| | language | region | most_at_home | most_at_work |
|---|---|---|---|---|
| 0 | Aboriginal languages, n.o.s. | Toronto | 50 | 0 |
| 1 | Afrikaans | Toronto | 265 | 0 |
| 2 | Afro-Asiatic languages, n.i.e. | Toronto | 185 | 10 |
| 3 | Akan (Twi) | Toronto | 4045 | 20 |
| 4 | Albanian | Toronto | 6380 | 215 |
| ... | ... | ... | ... | ... |
| 1065 | Wolof | Edmonton | 90 | 10 |
| 1066 | Woods Cree | Edmonton | 20 | 0 |
| 1067 | Wu (Shanghainese) | Edmonton | 120 | 0 |
| 1068 | Yiddish | Edmonton | 0 | 0 |
| 1069 | Yoruba | Edmonton | 280 | 0 |

```
[1070 rows x 4 columns]
```

同样，如果我们传递一个包含单个列名的列表，将返回一个包含该列的数据框。

## 3.5. 使用 [] 提取行或列

```python
tidy_lang[["language"]]
```

```
        language
0    Aboriginal languages, n.o.s.
1                      Afrikaans
2    Afro-Asiatic languages, n.i.e.
3                      Akan (Twi)
4                      Albanian
...                          ...
1065                      Wolof
1066                  Woods Cree
1067          Wu (Shanghainese)
1068                    Yiddish
1069                    Yoruba

[1070 rows x 1 columns]
```

当我们只需要提取单列时，也可以将列名作为字符串而非列表传递。返回的数据类型现在将是一个序列。在本教材中，我们将主要以这种方式提取单列，但也会指出一些将单列提取为数据框更为有利的情况。

```python
tidy_lang["language"]
```

```
0    Aboriginal languages, n.o.s.
1                      Afrikaans
2    Afro-Asiatic languages, n.i.e.
3                      Akan (Twi)
4                      Albanian
...                          ...
1065                      Wolof
1066                  Woods Cree
1067          Wu (Shanghainese)
1068                    Yiddish
1069                    Yoruba
Name: language, Length: 1070, dtype: object
```

#### 3.5.2 使用 == 提取具有特定值的行

假设我们只对 `tidy_lang` 中对应加拿大官方语言（英语和法语）的行子集感兴趣。我们可以通过使用等值运算符（==）将 `category` 列的值与值 "Official languages" 进行比较来提取这些行。使用这些参数，`[]` 返回一个数据框，该数据框包含输入数据框的所有列，但仅包含逻辑语句中要求的行，即 `category` 列值为 "Official languages" 的行。我们将此数据框命名为 `official_langs`。

```python
official_langs = tidy_lang[tidy_lang["category"] == "Official languages"]
official_langs
```

| category | language | region | most_at_home | most_at_work |
| --- | --- | --- | --- | --- |
| Official languages | English | Toronto | 3836770 | 3218725 |
| Official languages | French | Toronto | 29800 | 11940 |
| Official languages | English | Montréal | 620510 | 412120 |
| Official languages | French | Montréal | 2669195 | 1607550 |
| Official languages | English | Vancouver | 1622735 | 1330555 |
| Official languages | French | Vancouver | 8630 | 3245 |
| Official languages | English | Calgary | 1065070 | 844740 |
| Official languages | French | Calgary | 8630 | 2140 |
| Official languages | English | Edmonton | 1050410 | 792700 |
| Official languages | French | Edmonton | 10950 | 2520 |

#### 3.5.3 使用 != 提取不具有特定值的行

如果我们想要数据集中除 "Official languages" 类别之外的所有其他语言类别怎么办？我们可以使用 `!=` 运算符来实现这一点，它表示“不等于”。因此，如果我们想找到所有 `category` *不*等于 "Official languages" 的行，我们编写如下代码。

```python
tidy_lang[tidy_lang["category"] != "Official languages"]
```

| | category | language | region | most_at_home | most_at_work |
| --- | --- | --- | --- | --- | --- |
| 0 | Aboriginal languages | Aboriginal languages, n.o.s. | Toronto | 50 | 0 |
| 1 | Non-Official & Non-Aboriginal languages | Afrikaans | Toronto | 265 | 0 |
| 2 | Non-Official & Non-Aboriginal languages | Afro-Asiatic languages, n.i.e. | Toronto | 185 | 10 |
| 3 | Non-Official & Non-Aboriginal languages | Akan (Twi) | Toronto | 4045 | 20 |
| 4 | Non-Official & Non-Aboriginal languages | Albanian | Toronto | 6380 | 215 |
| ... | ... | ... | ... | ... | ... |
| 1065 | Non-Official & Non-Aboriginal languages | Wolof | Edmonton | 90 | 10 |
| 1066 | Aboriginal languages | Woods Cree | Edmonton | 20 | 0 |
| 1067 | Non-Official & Non-Aboriginal languages | Wu (Shanghainese) | Edmonton | 120 | 0 |
| 1068 | Non-Official & Non-Aboriginal languages | Yiddish | Edmonton | 0 | 0 |
| 1069 | Non-Official & Non-Aboriginal languages | Yoruba | Edmonton | 280 | 0 |

[1060 rows x 5 columns]

#### 3.5.4 使用 & 提取满足多个条件的行

假设我们现在只想查看蒙特利尔法语的行。为此，我们需要过滤数据集以找到同时满足多个条件的行。我们可以使用与符号（&）来实现这一点，Python 将其解释为“与”。我们编写如下代码来过滤 `official_langs` 数据框，以提取 `region == "Montréal"` *且* `language == "French"` 的行子集。

```python
tidy_lang[
    (tidy_lang["region"] == "Montréal") &
    (tidy_lang["language"] == "French")
]
```

| category | language | region | most_at_home | most_at_work |
|---|---|---|---|---|
| Official languages | French | Montréal | 2669195 | 1607550 |

#### 3.5.5 使用 | 提取满足至少一个条件的行

假设我们只对 `official_langs` 数据集中对应阿尔伯塔省城市（埃德蒙顿和卡尔加里）的行感兴趣。我们不能像上面那样使用 &，因为 `region` 不可能同时是埃德蒙顿*和*卡尔加里。相反，我们可以使用竖线（|）逻辑运算符，它为我们提供满足一个条件*或*另一个条件*或*两者都满足的情况。在下面的代码中，我们要求 Python 返回 `region` 列等于 "Calgary" *或* "Edmonton" 的行。

```python
official_langs[
    (official_langs["region"] == "Calgary") |
    (official_langs["region"] == "Edmonton")
]
```

| category | language | region | most_at_home | most_at_work |
|---|---|---|---|---|
| Official languages | English | Calgary | 1065070 | 844740 |
| Official languages | French | Calgary | 8630 | 2140 |
| Official languages | English | Edmonton | 1050410 | 792700 |
| Official languages | French | Edmonton | 10950 | 2520 |

#### 3.5.6 使用 `isin` 提取列表中具有值的行

接下来，假设我们想查看我们五个城市的人口。让我们读入来自 2016 年加拿大人口普查的 `region_data.csv` 文件，因为它包含了不同区域的家庭数量、土地面积、人口和住宅数量的统计数据。

```python
region_data = pd.read_csv("data/region_data.csv")
region_data
```

| | region | households | area | population | dwellings |
|---|---|---|---|---|---|
| 0 | Belleville | 43002 | 1354.65121 | 103472 | 45050 |
| 1 | Lethbridge | 45696 | 3046.69699 | 117394 | 48317 |
| 2 | Thunder Bay | 52545 | 2618.26318 | 121621 | 57146 |
| 3 | Peterborough | 50533 | 1636.98336 | 121721 | 55662 |
| 4 | Saint John | 52872 | 3793.42158 | 126202 | 58398 |
| .. | ... | ... | ... | ... | ... |
| 30 | Ottawa - Gatineau | 535499 | 7168.96442 | 1323783 | 571146 |
| 31 | Calgary | 519693 | 5241.70103 | 1392609 | 544870 |
| 32 | Vancouver | 960894 | 3040.41532 | 2463431 | 1027613 |
| 33 | Montréal | 1727310 | 4638.24059 | 4098927 | 1823281 |
| 34 | Toronto | 2135909 | 6269.93132 | 5928040 | 2235145 |

[35 rows x 5 columns]

为了获取五个城市的人口，我们可以使用 `isin` 方法过滤数据集。`isin` 方法用于查看一个元素是否属于一个列表。这里我们过滤 `region` 列的值与我们感兴趣的五个城市（多伦多、蒙特利尔、温哥华、卡尔加里和埃德蒙顿）中的任何一个匹配的行。

```python
city_names = ["Toronto", "Montréal", "Vancouver", "Calgary", "Edmonton"]
five_cities = region_data[region_data["region"].isin(city_names)]
five_cities
```

| | region | households | area | population | dwellings |
|---|---|---|---|---|---|
| 29 | Edmonton | 502143 | 9857.77908 | 1321426 | 537634 |
| 31 | Calgary | 519693 | 5241.70103 | 1392609 | 544870 |
| 32 | Vancouver | 960894 | 3040.41532 | 2463431 | 1027613 |
| 33 | Montréal | 1727310 | 4638.24059 | 4098927 | 1823281 |
| 34 | Toronto | 2135909 | 6269.93132 | 5928040 | 2235145 |

> **注意：** `==` 和 `isin` 有什么区别？假设我们有两个序列，`seriesA` 和 `seriesB`。如果你在 Python 中输入 `seriesA == seriesB`，它将逐个元素地比较这两个序列。Python 会检查 `seriesA` 的第一个元素是否等于 `seriesB` 的第一个元素，`seriesA` 的第二个元素是否等于 `seriesB` 的第二个元素，依此类推。另一方面，`seriesA.isin(seriesB)` 将 `seriesA` 的第一个元素与 `seriesB` 中的所有元素进行比较。然后将 `seriesA` 的第二个元素与 `seriesB` 中的所有元素进行比较，依此类推。注意下面示例中 `==` 和 `isin` 的区别。

```python
pd.Series(["Vancouver", "Toronto"]) == pd.Series(["Toronto", "Vancouver"])
```

| | |
|---|---|
| 0 | False |
| 1 | False |
| dtype: bool |

```python
pd.Series(["Vancouver", "Toronto"]).isin(pd.Series(["Toronto", "Vancouver"]))
```

#### 3.5.7 使用 > 和 < 提取高于或低于阈值的行

我们在第 3.5.4 节中看到，有 2,669,195 人报告在蒙特利尔家中主要使用法语。如果我们感兴趣的是找出那些家中主要使用该语言的人数高于蒙特利尔法语使用人数的地区中的官方语言，那么我们可以使用 [] 来获取 `most_at_home` 值大于 2,669,195 的行。我们使用 > 符号来查找*高于*阈值的值，使用 < 符号来查找*低于*阈值的值。>= 和 <= 符号则分别用于查找*等于或高于*阈值和*等于或低于*阈值的值。

```
official_langs[official_langs["most_at_home"] > 2669195]
```

| category | language | region | most_at_home | most_at_work |
|---|---|---|---|---|
| Official languages | English | Toronto | 3836770 | 3218725 |

此操作返回一个只有一行的数据框，表明在考虑官方语言时，根据 2016 年加拿大人口普查，只有多伦多的英语被报告为家中主要使用语言的人数多于蒙特利尔的法语。

#### 3.5.8 使用 query 提取行

你也可以使用 `query` 方法来提取高于、低于、等于或不等于某个阈值的行。例如，以下代码给出的结果与我们使用 `official_langs[official_langs["most_at_home"] > 2669195]` 时相同。

```
official_langs.query("most_at_home > 2669195")
```

| category | language | region | most_at_home | most_at_work |
|---|---|---|---|---|
| Official languages | English | Toronto | 3836770 | 3218725 |

查询（我们用于选择值的标准）以字符串形式输入。`query` 方法不如我们之前介绍的方法常用，但它在使长链过滤操作更易于阅读方面会派上用场。

### 3.6 使用 loc[] 过滤行和选择列

[] 操作仅在你想要过滤行**或**选择列时使用；它不能同时执行这两个操作。这就是 `loc[]` 的用武之地。对于第一个例子，回顾一下 [第 1 章](https://example.com) 中的 `loc[]`，它允许我们创建 `tidy_lang` 数据框中行和列的子集。在 `loc[]` 的第一个参数中，我们指定一个逻辑语句，将行过滤到仅与多伦多地区相关的行，第二个参数指定要保留的列名列表。

```
tidy_lang.loc[
    tidy_lang["region"] == "Toronto",
    ["language", "region", "most_at_home", "most_at_work"]
]
```

| | language | region | most_at_home | most_at_work |
|---|---|---|---|---|
| 0 | Aboriginal languages, n.o.s. | Toronto | 50 | 0 |
| 1 | Afrikaans | Toronto | 265 | 0 |
| 2 | Afro-Asiatic languages, n.i.e. | Toronto | 185 | 10 |
| 3 | Akan (Twi) | Toronto | 4045 | 20 |
| 4 | Albanian | Toronto | 6380 | 215 |
| ... | ... | ... | ... | ... |
| 209 | Wolof | Toronto | 75 | 0 |
| 210 | Woods Cree | Toronto | 0 | 10 |
| 211 | Wu (Shanghainese) | Toronto | 3130 | 30 |
| 212 | Yiddish | Toronto | 350 | 20 |
| 213 | Yoruba | Toronto | 1080 | 10 |

[214 rows x 4 columns]

除了同时进行行和列的子集选择外，`loc[]` 还有两个超出 `[]` 的特殊功能。首先，`loc[]` 能够指定行和列的*范围*。例如，请注意列列表 `language`、`region`、`most_at_home`、`most_at_work` 对应于从 `language` 到 `most_at_work` 的*范围*。我们不必像上面那样明确列出所有列名，而是可以请求列范围 `"language":"most_at_work"`；`:` 语法表示一个范围，由 `loc[]` 函数支持，但 `[]` 不支持。

```
tidy_lang.loc[
    tidy_lang["region"] == "Toronto",
    "language":"most_at_work"
]
```

| | language | region | most_at_home | most_at_work |
|---|---|---|---|---|
| 0 | Aboriginal languages, n.o.s. | Toronto | 50 | 0 |
| 1 | Afrikaans | Toronto | 265 | 0 |
| 2 | Afro-Asiatic languages, n.i.e. | Toronto | 185 | 10 |
| 3 | Akan (Twi) | Toronto | 4045 | 20 |
| 4 | Albanian | Toronto | 6380 | 215 |
| .. | ... | ... | ... | ... |
| 209 | Wolof | Toronto | 75 | 0 |
| 210 | Woods Cree | Toronto | 0 | 10 |
| 211 | Wu (Shanghainese) | Toronto | 3130 | 30 |
| 212 | Yiddish | Toronto | 350 | 20 |
| 213 | Yoruba | Toronto | 1080 | 10 |

[214 rows x 4 columns]

我们可以单独传递 `:`——前面或后面没有任何内容——来表示我们想要检索所有内容。例如，要获取所有行以及从 language 到 most_at_work 的列的子集，我们可以使用以下表达式。

```
tidy_lang.loc[:, "language":"most_at_work"]
```

| | language | region | most_at_home | most_at_work |
|---|---|---|---|---|
| 0 | Aboriginal languages, n.o.s. | Toronto | 50 | 0 |
| 1 | Afrikaans | Toronto | 265 | 0 |
| 2 | Afro-Asiatic languages, n.i.e. | Toronto | 185 | 10 |
| 3 | Akan (Twi) | Toronto | 4045 | 20 |
| 4 | Albanian | Toronto | 6380 | 215 |
| ... | ... | ... | ... | ... |
| 1065 | Wolof | Edmonton | 90 | 10 |
| 1066 | Woods Cree | Edmonton | 20 | 0 |
| 1067 | Wu (Shanghainese) | Edmonton | 120 | 0 |
| 1068 | Yiddish | Edmonton | 0 | 0 |
| 1069 | Yoruba | Edmonton | 280 | 0 |

[1070 rows x 4 columns]

我们也可以省略 `:` 范围表达式的开头或结尾，来表示我们想要“直到某个元素的所有内容”或“某个元素之后的所有内容”。例如，如果我们想要包括 language 在内的所有列，我们可以写：

```
tidy_lang.loc[:, "language":]
```

| | language | region | most_at_home | most_at_work |
|---|---|---|---|---|
| 0 | Aboriginal languages, n.o.s. | Toronto | 50 | 0 |
| 1 | Afrikaans | Toronto | 265 | 0 |
| 2 | Afro-Asiatic languages, n.i.e. | Toronto | 185 | 10 |
| 3 | Akan (Twi) | Toronto | 4045 | 20 |
| 4 | Albanian | Toronto | 6380 | 215 |
| ... | ... | ... | ... | ... |
| 1065 | Wolof | Edmonton | 90 | 10 |
| 1066 | Woods Cree | Edmonton | 20 | 0 |
| 1067 | Wu (Shanghainese) | Edmonton | 120 | 0 |
| 1068 | Yiddish | Edmonton | 0 | 0 |
| 1069 | Yoruba | Edmonton | 280 | 0 |

[1070 rows x 4 columns]

通过在 `:` 后面不放任何内容，Python 将其解读为“从 `language` 到最后一列”。类似地，我们可以通过编写以下表达式来指定我们想要包括 `language` 在内的所有列：

```
tidy_lang.loc[:, :"language"]
```

| | category | language |
|---|---|---|
| 0 | Aboriginal languages | Aboriginal languages, n.o.s. |
| 1 | Non-Official & Non-Aboriginal languages | Afrikaans |
| 2 | Non-Official & Non-Aboriginal languages | Afro-Asiatic languages, n.i.e. |
| 3 | Non-Official & Non-Aboriginal languages | Akan (Twi) |
| 4 | Non-Official & Non-Aboriginal languages | Albanian |
| ... | ... | ... |
| 1065 | Non-Official & Non-Aboriginal languages | Wolof |
| 1066 | Aboriginal languages | Woods Cree |
| 1067 | Non-Official & Non-Aboriginal languages | Wu (Shanghainese) |
| 1068 | Non-Official & Non-Aboriginal languages | Yiddish |
| 1069 | Non-Official & Non-Aboriginal languages | Yoruba |

[1070 rows x 2 columns]

通过在 `:` 前面不放任何内容，Python 将其解读为“从第一列到 `language`”。虽然使用 `:` 选择范围的表示法很方便，因为它需要的代码更少，但必须谨慎使用。如果你重新排序列或向数据框添加一列，输出将会改变。使用列表更明确，且不易引起潜在的混淆，但有时需要输入更多代码。

`.loc[]` 相对于 `[]` 的第二个特殊功能是它能够使用逻辑语句*选择列*。`[]` 运算符只能使用逻辑语句来过滤行；`.loc[]` 则两者都能做到。例如，假设我们只想选择 `most_at_home` 和 `most_at_work` 这两列。那么我们可以使用 `.str.startswith` 方法来选择仅以单词“most”开头的列。`str.startswith` 表达式返回一个由 `True` 或 `False` 值组成的列表，对应于以所需字符开头的列名。

```
tidy_lang.loc[:, tidy_lang.columns.str.startswith("most")]
```

| | most_at_home | most_at_work |
|---|---|---|
| 0 | 50 | 0 |
| 1 | 265 | 0 |
| 2 | 185 | 10 |
| 3 | 4045 | 20 |
| 4 | 6380 | 215 |
| ... | ... | ... |
| 1065 | 90 | 10 |
| 1066 | 20 | 0 |
| 1067 | 120 | 0 |
| 1068 | 0 | 0 |
| 1069 | 280 | 0 |

我们也可以通过使用`.str.contains("_")`来选择包含下划线`_`的列，因为我们注意到我们想要的列包含下划线，而其他列则没有。

```python
tidy_lang.loc[:, tidy_lang.columns.str.contains("_")]
```

```
   most_at_home  most_at_work
0            50             0
1           265             0
2           185            10
3          4045            20
4          6380           215
...          ...           ...
1065          90            10
1066          20             0
1067         120             0
1068           0             0
1069         280             0

[1070 rows x 2 columns]
```

### 3.7 使用 `iloc[]` 按位置提取行和列

选择行和列的另一种方法是使用 `iloc[]`，它提供了按位置而非列标签进行索引的能力。例如，`tidy_lang` 数据框的列标签是 `["category", "language", "region", "most_at_home", "most_at_work"]`。使用 `iloc[]`，你可以通过请求索引为 1 的列来获取 `language` 列（请记住，Python 从 0 开始计数，因此第二列 "language" 的索引为 1！）。

```python
tidy_lang.iloc[:, 1]
```

```
0        Aboriginal languages, n.o.s.
1                            Afrikaans
2        Afro-Asiatic languages, n.i.e.
3                            Akan (Twi)
4                            Albanian
...
1065                            Wolof
1066                        Woods Cree
1067              Wu (Shanghainese)
1068                          Yiddish
1069                          Yoruba
Name: language, Length: 1070, dtype: object
```

你也可以请求多个列。我们在逗号后传递 `1:`，表示我们想要索引 1 及之后的列（即 `language`）。

```python
tidy_lang.iloc[:, 1:]
```

| | language | region | most_at_home | most_at_work |
|---|---|---|---|---|
| 0 | Aboriginal languages, n.o.s. | Toronto | 50 | 0 |
| 1 | Afrikaans | Toronto | 265 | 0 |
| 2 | Afro-Asiatic languages, n.i.e. | Toronto | 185 | 10 |
| 3 | Akan (Twi) | Toronto | 4045 | 20 |
| 4 | Albanian | Toronto | 6380 | 215 |
| ... | ... | ... | ... | ... |
| 1065 | Wolof | Edmonton | 90 | 10 |
| 1066 | Woods Cree | Edmonton | 20 | 0 |
| 1067 | Wu (Shanghainese) | Edmonton | 120 | 0 |
| 1068 | Yiddish | Edmonton | 0 | 0 |
| 1069 | Yoruba | Edmonton | 280 | 0 |

[1070 rows x 4 columns]

我们也可以使用 `iloc[]` 来选择行的范围，或者使用类似的语法同时选择行和列的范围。例如，要选择前五行和索引 1 及之后的列，我们可以使用以下代码：

```python
tidy_lang.iloc[:5, 1:]
```

| | language | region | most_at_home | most_at_work |
|---|---|---|---|---|
| 0 | Aboriginal languages, n.o.s. | Toronto | 50 | 0 |
| 1 | Afrikaans | Toronto | 265 | 0 |
| 2 | Afro-Asiatic languages, n.i.e. | Toronto | 185 | 10 |
| 3 | Akan (Twi) | Toronto | 4045 | 20 |
| 4 | Albanian | Toronto | 6380 | 215 |

请注意，`iloc[]` 方法并不常用，必须谨慎使用。例如，很容易意外地输入错误的整数索引。如果你没有正确记住 `language` 列的索引是 1，而使用了 2，你的代码最终可能会出现一个相当难以追踪的错误。

### 3.8 数据聚合

#### 3.8.1 计算单列的汇总统计量

作为许多数据分析的一部分，我们需要为数据计算一个汇总值（一个*汇总统计量*）。我们可能想要计算的汇总统计量示例包括观测值数量、列的平均值/均值、最小值等。通常，这个汇总统计量是从数据框的一列或多列的值中计算出来的，如图 3.12 所示。

![图 3.12 在 pandas 中对一列或多列计算汇总统计量通常会创建一个包含每个被汇总列的汇总统计量的序列或数据框。每个表格中较深的顶部行代表列标题。](img/5b368d32226263d46af1c79e942ab764_127_0.png)

我们将首先展示如何计算报告某种语言为家庭主要语言的加拿大人的最小和最大数量。首先，回顾一下 `region_lang` 的样子：

```python
region_lang = pd.read_csv("data/region_lang.csv")
region_lang
```

| | region | category | language | mother_tongue | most_at_home | most_at_work | lang_known |
|---|---|---|---|---|---|---|---|
| 0 | St. John's | Aboriginal languages | Aboriginal languages, n.o.s. | 5 | 0 | 0 | 0 |
| 1 | Halifax | Aboriginal languages | Aboriginal languages, n.o.s. | 5 | 0 | 0 | 0 |
| 2 | Moncton | Aboriginal languages | Aboriginal languages, n.o.s. | 0 | 0 | 0 | 0 |
| 3 | Saint John | Aboriginal languages | Aboriginal languages, n.o.s. | 0 | 0 | 0 | 0 |
| 4 | Saguenay | Aboriginal languages | Aboriginal languages, n.o.s. | 5 | 5 | 0 | 0 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 7485 | Ottawa - Gatineau | Non-Official & Non-Aboriginal languages | Yoruba | 265 | 65 | 10 | 0 |
| 7486 | Kelowna | Non-Official & Non-Aboriginal languages | Yoruba | 5 | 0 | 0 | 0 |
| 7487 | Abbotsford - Mission | Non-Official & Non-Aboriginal languages | Yoruba | 20 | 0 | 0 | 0 |
| 7488 | Vancouver | Non-Official & Non-Aboriginal languages | Yoruba | 190 | 40 | 0 | 0 |
| 7489 | Victoria | Non-Official & Non-Aboriginal languages | Yoruba | 20 | 0 | 0 | 0 |

```
3          0
4          0
...        ...
7485     910
7486       0
7487      50
7488     505
7489      90

[7490 rows x 7 columns]
```

我们使用 `.min` 来计算最小值，使用 `.max` 来计算报告某种语言为家庭主要语言的加拿大人的最大数量，适用于任何地区。

```python
region_lang["most_at_home"].min()
```

```
0
```

```python
region_lang["most_at_home"].max()
```

```
3836770
```

由此我们看到，数据集中有一些语言没有人将其作为家庭主要语言使用。我们还看到，最常用的家庭主要语言有 3,836,770 人使用。如果我们想知道调查中的总人数，我们可以使用 `sum` 汇总统计方法。

```python
region_lang["most_at_home"].sum()
```

```
23171710
```

其他方便的汇总统计量包括 `mean`、`median` 和 `std`，分别用于计算观测值的均值、中位数和标准差。我们也可以使用 `agg` 来“聚合”结果，一次性计算多个统计量。例如，如果我们想同时计算 `min` 和 `max`，我们可以使用 `agg` 并传入参数 `["min", "max"]`。请注意，`agg` 输出一个 Series 对象。

```python
region_lang["most_at_home"].agg(["min", "max"])
```

```
min          0
max    3836770
Name: most_at_home, dtype: int64
```

`pandas` 包还提供了 `describe` 方法，这是一个方便的函数，可以一次性计算许多常见的汇总统计量；它给出了一个变量的*摘要*。

```python
region_lang["most_at_home"].describe()
```

```
count    7.490000e+03
mean     3.093686e+03
std      6.401258e+04
min      0.000000e+00
25%      0.000000e+00
50%      0.000000e+00
75%      3.000000e+01
max      3.836770e+06
Name: most_at_home, dtype: float64
```

除了我们之前介绍的汇总方法外，`describe` 方法还输出一个 `count`（数据框中观测值或行的总数），以及第 25、50 和 75 百分位数。表 3.3 概述了你可以使用 `pandas` 计算的一些有用的汇总统计量。

#### 表 3.3 基本汇总统计量

| 函数 | 描述 |
| :--- | :--- |
| `count` | 观测值（行）的数量 |
| `mean` | 观测值的均值 |
| `median` | 观测值的中位数 |
| `std` | 观测值的标准差 |
| `max` | 列中的最大值 |
| `min` | 列中的最小值 |
| `sum` | 所有观测值的总和 |
| `agg` | 将多个统计量聚合在一起 |
| `describe` | 一个摘要 |

> **注意：** 在 `pandas` 中，值 `NaN` 通常用于表示缺失数据。默认情况下，当 `pandas` 计算汇总统计量（例如 `max`、`min`、`sum` 等）时，它会忽略这些值。如果你查看这些函数的文档，你会看到一个输入变量 `skipna`，它默认设置为 `skipna=True`。这意味着 `pandas` 在计算统计量时会跳过 `NaN` 值。

#### 3.8.2 在数据框上计算汇总统计量

如果你想对整个数据框计算汇总统计量怎么办？事实证明，表3.3中的函数可以应用于整个数据框。例如，我们可以使用`max`来获取每一列的最大值。

```
region_lang.max()
```

```
region                  Winnipeg
category        Official languages
language                  Yoruba
mother_tongue           3061820
most_at_home            3836770
most_at_work            3218725
lang_known              5600480
dtype: object
```

我们可以看到，对于包含像"Vancouver"和"Halifax"这样的字符串数据的列，最大值是通过按字母顺序对字符串排序并返回最后一个值来确定的。如果我们只想获取数值列的最大值，可以提供`numeric_only=True`：

```
region_lang.max(numeric_only=True)
```

```
mother_tongue           3061820
most_at_home            3836770
most_at_work            3218725
lang_known              5600480
dtype: int64
```

我们也可以要求计算数据框中每一列的平均值。计算字符串列的平均值没有意义，因此在这种情况下，我们必须提供关键字`numeric_only=True`，以便仅对具有数值的列计算平均值。

```
region_lang.mean(numeric_only=True)
```

```
mother_tongue      3200.341121
most_at_home       3093.686248
most_at_work       1853.757677
lang_known         5127.499332
dtype: float64
```

如果你只想获取某些列的汇总统计量，可以先使用`[]`或`.loc[]`选择这些列，然后像之前对单列所做的那样请求汇总统计量。例如，如果我们想知道"mother_tongue"和"lang_known"之间所有列的平均值和标准差，我们使用`.loc[]`选择这些列，然后使用`agg`同时请求平均值和标准差。

![](img/5b368d32226263d46af1c79e942ab764_131_0.png)

**图3.13** 汇总统计函数与`groupby`配对，可用于计算每个组在一个或多个列上的该统计量。它创建一个新的数据框，其中每个组一行，每个汇总统计量一列。每个表格中较深的顶部行代表列标题。橙色、蓝色和绿色的行对应于本卡通示例中表示的三个组中的每一组所属的行。

```python
region_lang.loc[:, "mother_tongue":"lang_known"].agg(["mean", "std"])
```

| | mother_tongue | most_at_home | most_at_work | lang_known |
|---|---|---|---|---|
| mean | 3200.341121 | 3093.686248 | 1853.757677 | 5127.499332 |
| std | 55231.640268 | 64012.578320 | 48574.532066 | 94001.162338 |

### 3.9 使用`groupby`对行组执行操作

如果我们想知道语言如何因地区而异，该怎么办？在这种情况下，我们需要一个新工具，让我们可以按地区对行进行分组。这可以使用`pandas`中的`groupby`函数来实现。将汇总函数与`groupby`配对，可以让你汇总数据集中子组的值，如**图3.13**所示。例如，我们可以使用`groupby`对`tidy_lang`数据框的地区进行分组，然后计算数据集中每个地区报告该语言为家庭主要语言的加拿大人的最小和最大数量。

`groupby`函数至少接受一个参数——用于分组的列。这里我们只使用一列进行分组（`region`）。

```python
region_lang.groupby("region")
```

```
output
<pandas.core.groupby.generic.DataFrameGroupBy object at 0x7fe56d8f9950>
```

注意，`groupby`将DataFrame对象转换为DataFrameGroupBy对象，该对象包含有关数据框分组的信息。然后，我们可以将聚合函数应用于`DataFrameGroupBy`对象。这里我们首先选择`most_at_home`列，然后使用`agg`按最小值和最大值汇总分组数据。

```
region_lang.groupby("region")["most_at_home"].agg(["min", "max"])
```

| region | min | max |
|---|---|---|
| Abbotsford - Mission | 0 | 137445 |
| Barrie | 0 | 182390 |
| Belleville | 0 | 97840 |
| Brantford | 0 | 124560 |
| Calgary | 0 | 1065070 |
| ... | ... | ... |
| Trois-Rivières | 0 | 149835 |
| Vancouver | 0 | 1622735 |
| Victoria | 0 | 331375 |
| Windsor | 0 | 270715 |
| Winnipeg | 0 | 612595 |

[35 rows x 2 columns]

生成的数据框以`region`作为索引名称。这类似于我们在[第3.4.2节](#section-3-4-2)中使用`pivot`函数时发生的情况；就像我们当时所做的那样，你可以使用`reset_index`恢复为以`region`作为列名的常规数据框。

```
region_lang.groupby("region")["most_at_home"].agg(["min", "max"]).reset_index()
```

| index | region | min | max |
|---|---|---|---|
| 0 | Abbotsford - Mission | 0 | 137445 |
| 1 | Barrie | 0 | 182390 |
| 2 | Belleville | 0 | 97840 |
| 3 | Brantford | 0 | 124560 |
| 4 | Calgary | 0 | 1065070 |
| ... | ... | ... | ... |
| 30 | Trois-Rivières | 0 | 149835 |
| 31 | Vancouver | 0 | 1622735 |
| 32 | Victoria | 0 | 331375 |
| 33 | Windsor | 0 | 270715 |
| 34 | Winnipeg | 0 | 612595 |

[35 rows x 3 columns]

你也可以将多个列名传递给`groupby`。例如，如果我们想知道不同类别的语言（原住民语言、非官方及非原住民语言、官方语言）在不同地区家庭中的使用情况，我们会将包含`region`和`category`的列表传递给`groupby`。

```
region_lang.groupby(["region", "category"])["most_at_home"].agg(["min", "max"]).reset_index()
```

```
region category min max
0 Abbotsford - Mission Aboriginal languages 0 5
1 Abbotsford - Mission Non-Official & Non-Aboriginal languages 0 23015
2 Abbotsford - Mission Official languages 250 137445
3 Barrie Aboriginal languages 0 0
4 Barrie Non-Official & Non-Aboriginal languages 0 875
.. ... ... ... ...
100 Windsor Non-Official & Non-Aboriginal languages 0 8235
101 Windsor Official languages 2695 270715
102 Winnipeg Aboriginal languages 0 365
103 Winnipeg Non-Official & Non-Aboriginal languages 0 23565
104 Winnipeg Official languages 11185 612595

[105 rows x 4 columns]
```

你也可以对整个数据框请求分组汇总统计量。

```
region_lang.groupby("region").agg(["min", "max"]).reset_index()
```

```
region category min max
0 Abbotsford - Mission Aboriginal languages Official languages
1 Barrie Aboriginal languages Official languages
2 Belleville Aboriginal languages Official languages
3 Brantford Aboriginal languages Official languages
4 Calgary Aboriginal languages Official languages
.. ...
30 Trois-Rivières Aboriginal languages Official languages
31 Vancouver Aboriginal languages Official languages
32 Victoria Aboriginal languages Official languages
33 Windsor Aboriginal languages Official languages
34 Winnipeg Aboriginal languages Official languages

language mother_tongue most_at_home min max min max min
0 Aboriginal languages, n.o.s. Yoruba 0 122100 0
1 Aboriginal languages, n.o.s. Yoruba 0 168990 0
2 Aboriginal languages, n.o.s. Yoruba 0 93655 0
3 Aboriginal languages, n.o.s. Yoruba 0 116645 0
4 Aboriginal languages, n.o.s. Yoruba 0 937055 0
.. ... ... ... ... ...
30 Aboriginal languages, n.o.s. Yoruba 0 147805 0
31 Aboriginal languages, n.o.s. Yoruba 0 1316635 0
32 Aboriginal languages, n.o.s. Yoruba 0 302690 0
33 Aboriginal languages, n.o.s. Yoruba 0 235990 0
34 Aboriginal languages, n.o.s. Yoruba 0 530570 0
```

（续下页）

| | most_at_work | | lang_known | | |
|---|---|---|---|---|---|
| | max | min | max | min | max |
| 0 | 137445 | 0 | 93495 | 0 | 167835 |
| 1 | 182390 | 0 | 115125 | 0 | 193445 |
| 2 | 97840 | 0 | 54150 | 0 | 100855 |
| 3 | 124560 | 0 | 73910 | 0 | 130835 |
| 4 | 1065070 | 0 | 844740 | 0 | 1343335 |
| .. | ... | ... | ... | ... | ... |
| 30 | 149835 | 0 | 78610 | 0 | 149805 |
| 31 | 1622735 | 0 | 1330555 | 0 | 2289515 |
| 32 | 331375 | 0 | 211705 | 0 | 354470 |
| 33 | 270715 | 0 | 166220 | 0 | 318540 |
| 34 | 612595 | 0 | 437460 | 0 | 749285 |

[35 rows x 13 columns]

如果你只想获取某些列，例如"most_at_home"和"lang_known"之间的列，你可能会考虑先应用`groupby`，然后使用`["most_at_home":"lang_known"]`；但`groupby`返回一个DataFrameGroupBy对象，该对象不支持在`[]`内使用范围。另一种选择是反过来做：先使用`["most_at_home":"lang_known"]`，然后使用`groupby`。这可以工作，但你必须小心！例如，在我们的例子中，我们会得到一个错误。

```
region_lang["most_at_home":"lang_known"].groupby("region").max()
```

```
KeyError: "region"
```

这是因为当我们使用`[]`时，我们只选择了"most_at_home"和"lang_known"之间的列，这不包括"region"。相反，我们需要先使用`groupby`，然后使用包含region的列名列表调用`[]`；这种方法总是有效的。

```
region_lang.groupby("region")[["most_at_home", "most_at_work", "lang_known"]].max().reset_index()
```

| | region | most_at_home | most_at_work | lang_known |
|---|---|---|---|---|
| 0 | Abbotsford - Mission | 137445 | 93495 | 167835 |
| 1 | Barrie | 182390 | 115125 | 193445 |
| 2 | Belleville | 97840 | 54150 | 100855 |
| 3 | Brantford | 124560 | 73910 | 130835 |
| 4 | Calgary | 1065070 | 844740 | 1343335 |
| .. | ... | ... | ... | ... |
| 30 | Trois-Rivières | 149835 | 78610 | 149805 |
| 31 | Vancouver | 1622735 | 1330555 | 2289515 |
| 32 | Victoria | 331375 | 211705 | 354470 |
| 33 | Windsor | 270715 | 166220 | 318540 |
| 34 | Winnipeg | 612595 | 437460 | 749285 |

[35 rows x 4 columns]

要查看每个组中有多少个观测值，我们可以使用 `value_counts`。

```
region_lang.value_counts("region")
```

```
region
Abbotsford - Mission                    214
St. Catharines - Niagara                 214
Québec                                   214
Regina                                   214
Saguenay                                 214
...
Kitchener - Cambridge - Waterloo         214
Lethbridge                               214
London                                   214
Moncton                                  214
Winnipeg                                 214
Name: count, Length: 35, dtype: int64
```

它接受 `normalize` 参数，以显示比例而非计数。

```
region_lang.value_counts("region", normalize=True)
```

```
region
Abbotsford - Mission                    0.028571
St. Catharines - Niagara                 0.028571
Québec                                   0.028571
Regina                                   0.028571
Saguenay                                 0.028571
...
Kitchener - Cambridge - Waterloo         0.028571
Lethbridge                               0.028571
London                                   0.028571
Moncton                                  0.028571
Winnipeg                                 0.028571
Name: proportion, Length: 35, dtype: float64
```

### 3.10 跨多列应用函数

计算汇总统计量并非我们需要在数据框中跨列应用函数的唯一情况。还有另外两种常见的数据整理任务也需要跨列应用函数。第一种情况是，当我们想对多个列应用转换，例如单位转换时。我们在图 3.14 中说明了这种数据转换；请注意，它不会改变数据框的形状。

例如，假设我们想使用 `astype` 函数将 `region_lang` 数据框中的所有数值列从 `int64` 类型转换为 `int32` 类型。当我们再次查看 `region_lang` 数据框时，可以看到这将是从 `mother_tongue` 到 `lang_known` 的列。

```
region_lang
```

| | region | category | language | mother_tongue | most_at_home | most_at_work | lang_known |
|---|---|---|---|---|---|---|---|
| 0 | St. John's | Aboriginal languages | Aboriginal languages, n.o.s. | 5 | 0 | 0 | 0 |
| 1 | Halifax | Aboriginal languages | Aboriginal languages, n.o.s. | 5 | 0 | 0 | 0 |
| 2 | Moncton | Aboriginal languages | Aboriginal languages, n.o.s. | 0 | 0 | 0 | 0 |
| 3 | Saint John | Aboriginal languages | Aboriginal languages, n.o.s. | 0 | 0 | 0 | 0 |
| 4 | Saguenay | Aboriginal languages | Aboriginal languages, n.o.s. | 5 | 5 | 0 | 0 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 7485 | Ottawa - Gatineau | Non-Official & Non-Aboriginal languages | Yoruba | 265 | 65 | 10 | 910 |
| 7486 | Kelowna | Non-Official & Non-Aboriginal languages | Yoruba | 5 | 0 | 0 | 0 |
| 7487 | Abbotsford - Mission | Non-Official & Non-Aboriginal languages | Yoruba | 20 | 0 | 0 | 50 |
| 7488 | Vancouver | Non-Official & Non-Aboriginal languages | Yoruba | 190 | 40 | 0 | 505 |
| 7489 | Victoria | Non-Official & Non-Aboriginal languages | Yoruba | 20 | 0 | 0 | 90 |

[7490 行 x 7 列]

我们可以简单地调用 `.astype` 函数，将其应用于所需的列范围。

```
region_lang_nums = region_lang.loc[:, "mother_tongue":"lang_known"].astype("int32")
region_lang_nums.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 7490 entries, 0 to 7489
Data columns (total 4 columns):
 #   Column            Non-Null Count  Dtype 
---  ------            --------------  ----- 
 0   mother_tongue     7490 non-null   int32 
 1   most_at_home      7490 non-null   int32 
 2   most_at_work      7490 non-null   int32 
 3   lang_known        7490 non-null   int32 
dtypes: int32(4)
memory usage: 117.2 KB
```

你现在可以看到，从 `mother_tongue` 到 `lang_known` 的列类型为 `int32`，并且我们获得了一个与输入数据框具有相同列数和行数的数据框。

第二种情况发生在你想在每一行内跨列应用函数时，即*逐行*操作。此操作如图 3.15 所示，将生成一个单列，其条目总结了原始数据框中的每一行；这个新列可以添加回原始数据中。

例如，假设我们想知道 `region_lang_nums` 数据集中每种语言和地区的 `mother_tongue` 和 `lang_known` 之间的最大值。换句话说，我们想*逐行*应用 `max` 函数。为了告诉 `max` 我们想逐行工作（而不是默认的逐列操作），我们只需指定参数 `axis=1`。

```
region_lang_nums.max(axis=1)
```

```
0    5
1    5
2    0
3    0
4    5
...
7485   910
7486     5
7487    50
7488   505
7489    90
Length: 7490, dtype: int32
```

我们看到，我们获得了一个序列，其中包含数据框中每一行 `mother_tongue`、`most_at_home`、`most_at_work` 和 `lang_known` 之间的最大值。通常，我们希望将逐行操作的结果列作为新列包含在数据框中，以便我们可以绘图或继续分析。为了实现这一点，我们将使用列赋值或 `assign` 函数来创建一个新列。这将在下一节中讨论。

> **注意：** 虽然 `pandas` 提供了许多可以应用于数据框的方法（如 `max`、`astype` 等），但有时你可能想将自定义函数应用于数据框中的多列。在这种情况下，你可以使用更通用的 `apply`<sup>1</sup> 方法。

### 3.11 修改和添加列

当我们计算汇总统计量或应用函数时，会创建一个新的数据框或序列。但如果我们想将该信息附加到现有数据框呢？例如，假设我们想计算 `region_lang_nums` 数据框中每一行的最大值，并将其作为 `region_lang` 数据框的附加列。在这种情况下，我们有两个选择：我们可以在 `region_lang` 数据框本身内创建一个新列，或者使用 `assign` 方法创建一个全新的数据框。第一种选择我们在前面的章节中已经见过，并且是实践中更常用的模式：

```
region_lang["maximum"] = region_lang_nums.max(axis=1)
region_lang
```

| | region | category | language | mother_tongue | most_at_home | most_at_work | lang_known | maximum |
|---|---|---|---|---|---|---|---|---|
| 0 | St. John's | Aboriginal languages | Aboriginal languages, n.o.s. | 5 | 0 | 0 | 0 | 5 |
| 1 | Halifax | Aboriginal languages | Aboriginal languages, n.o.s. | 5 | 0 | 0 | 0 | 5 |
| 2 | Moncton | Aboriginal languages | Aboriginal languages, n.o.s. | 0 | 0 | 0 | 0 | 0 |
| 3 | Saint John | Aboriginal languages | Aboriginal languages, n.o.s. | 0 | 0 | 0 | 0 | 0 |
| 4 | Saguenay | Aboriginal languages | Aboriginal languages, n.o.s. | 5 | 5 | 0 | 0 | 5 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 7485 | Ottawa - Gatineau | Non-Official & Non-Aboriginal languages | Yoruba | 265 | 65 | 10 | 910 | 910 |
| 7486 | Kelowna | Non-Official & Non-Aboriginal languages | Yoruba | 5 | 0 | 0 | 0 | 5 |
| 7487 | Abbotsford - Mission | Non-Official & Non-Aboriginal languages | Yoruba | 20 | 0 | 0 | 50 | 50 |
| 7488 | Vancouver | Non-Official & Non-Aboriginal languages | Yoruba | 190 | 40 | 0 | 505 | 505 |
| 7489 | Victoria | Non-Official & Non-Aboriginal languages | Yoruba | 20 | 0 | 0 | 90 | 90 |

[7490 行 x 8 列]

你可以看到上面的 `region_lang` 数据框现在有一个名为 `maximum` 的附加列。`maximum` 列包含每种语言和地区 `mother_tongue`、`most_at_home`、`most_at_work` 和 `lang_known` 之间的最大值，正如我们指定的那样。

要创建一个全新的数据框，我们可以使用 `assign` 方法，并为要创建的每一列指定一个参数。在这种情况下，我们想创建一个名为 `maximum` 的新列，因此 assign 的参数以 `maximum=` 开头。然后在 `=` 之后，我们指定该新列的内容应该是什么。在这种情况下，我们像之前一样使用 `max` 来获取最大值。记住在 `max` 方法中指定 `axis=1`，以便我们计算逐行的最大值。

```
region_lang.assign(
```

<sup>1</sup>https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.apply.html

## 第三章 数据清洗与整理

```python
maximum=region_lang_nums.max(axis=1)
)
```

| | region | category | language | mother_tongue | most_at_home | most_at_work | lang_known | maximum |
|---|---|---|---|---|---|---|---|---|
| 0 | St. John's | Aboriginal languages | Aboriginal languages, n.o.s. | 5 | 0 | 0 | 0 | 5 |
| 1 | Halifax | Aboriginal languages | Aboriginal languages, n.o.s. | 5 | 0 | 0 | 0 | 5 |
| 2 | Moncton | Aboriginal languages | Aboriginal languages, n.o.s. | 0 | 0 | 0 | 0 | 0 |
| 3 | Saint John | Aboriginal languages | Aboriginal languages, n.o.s. | 0 | 0 | 0 | 0 | 0 |
| 4 | Saguenay | Aboriginal languages | Aboriginal languages, n.o.s. | 5 | 5 | 0 | 0 | 5 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 7485 | Ottawa - Gatineau | Non-Official & Non-Aboriginal languages | Yoruba | 265 | 65 | 10 | 910 | 910 |
| 7486 | Kelowna | Non-Official & Non-Aboriginal languages | Yoruba | 5 | 0 | 0 | 0 | 5 |
| 7487 | Abbotsford - Mission | Non-Official & Non-Aboriginal languages | Yoruba | 20 | 0 | 0 | 50 | 50 |
| 7488 | Vancouver | Non-Official & Non-Aboriginal languages | Yoruba | 190 | 40 | 0 | 505 | 505 |
| 7489 | Victoria | Non-Official & Non-Aboriginal languages | Yoruba | 20 | 0 | 0 | 90 | 90 |

[7490 行 x 8 列]

这个数据框看起来和前一个很像，只不过它是 `region_lang` 的一个副本，而不是 `region_lang` 本身；对这个数据框进行进一步的修改不会影响原始的 `region_lang` 数据框。

再举一个例子，我们可能会问：“在2016年人口普查中，报告英语为主要家庭语言的人口比例是多少？”例如，在多伦多，有3,836,770人报告在家主要说英语，而多伦多的人口据报道为5,928,040人。因此，在2016年人口普查中，多伦多报告英语为主要语言的人口比例是0.65。我们如何从 `region_lang` 数据框开始计算出这个结果呢？

### 3.11 修改和添加列

首先，我们需要筛选 `region_lang` 数据框，只保留语言为英语的行。我们还将把注意力限制在 `five_cities` 数据框中的五个主要城市：多伦多、蒙特利尔、温哥华、卡尔加里和埃德蒙顿。我们将筛选出与英语语言以及上述五个城市相关的行。为了组合这两个逻辑语句，我们将使用 `&` 符号。配合 `[]` 操作，以 "English" 作为语言条件来筛选行，并将新数据框命名为 `english_langs`。

```python
english_lang = region_lang[
    (region_lang["language"] == "English") &
    (region_lang["region"].isin(five_cities["region"]))
]
english_lang
```

| | region | category | language | mother_tongue | most_at_home | most_at_work | lang_known |
|---|---|---|---|---|---|---|---|
| 1898 | Montréal | Official languages | English | 444955 | 620510 | 412120 | 2500590 |
| 1903 | Toronto | Official languages | English | 3061820 | 3836770 | 3218725 | 5600480 |
| 1918 | Calgary | Official languages | English | 937055 | 1065070 | 844740 | 1343335 |
| 1919 | Edmonton | Official languages | English | 930405 | 1050410 | 792700 | 1275265 |
| 1923 | Vancouver | Official languages | English | 1316635 | 1622735 | 1330555 | 2289515 |

好的，现在我们有了一个仅包含英语语言和前面提到的五个城市的数据框。为了计算每个城市中说英语的人口比例，我们需要从 `five_cities` 数据框中添加人口数据。

```python
five_cities
```

| | region | households | area | population | dwellings |
|---|---|---|---|---|---|
| 29 | Edmonton | 502143 | 9857.77908 | 1321426 | 537634 |
| 31 | Calgary | 519693 | 5241.70103 | 1392609 | 544870 |
| 32 | Vancouver | 960894 | 3040.41532 | 2463431 | 1027613 |
| 33 | Montréal | 1727310 | 4638.24059 | 4098927 | 1823281 |
| 34 | Toronto | 2135909 | 6269.93132 | 5928040 | 2235145 |

上面的数据框显示，2016年五个城市的人口分别为5928040（多伦多）、4098927（蒙特利尔）、2463431（温哥华）、1392609（卡尔加里）和1321426（埃德蒙顿）。接下来，我们将把这些信息添加到一个名为 `city_pops` 的新数据框列中。我们将再次演示如何使用 `assign` 方法和常规列赋值来完成此操作。我们将新列名（`city_pops`）指定为参数，后跟等号 `=`，最后是列中的数据。请注意，`english_lang` 数据框中行的顺序是蒙特利尔、多伦多、卡尔加里、埃德蒙顿、温哥华。因此，我们将创建一个名为 `city_pops` 的列，按此顺序列出这些城市的人口，并将其添加到我们的数据框中。请记住，默认情况下，与其他 `pandas` 函数一样，`assign` 不会直接修改原始数据框，因此 `english_lang` 数据框保持不变。

```python
english_lang.assign(
    city_pops=[4098927, 5928040, 1392609, 1321426, 2463431]
)
```

```
          region          category language  mother_tongue  most_at_home  \
1898   Montréal  Official languages  English         444955       620510   
1903     Toronto  Official languages  English        3061820      3836770   
1918     Calgary  Official languages  English         937055      1065070   
1919   Edmonton  Official languages  English         930405      1050410   
1923  Vancouver  Official languages  English        1316635      1622735   

     most_at_work  lang_known  city_pops  
1898        412120     2500590    4098927  
1903       3218725     5600480    5928040  
1918        844740     1343335    1392609  
1919        792700     1275265    1321426  
1923       1330555     2289515    2463431
```

除了使用 `assign` 方法，我们还可以使用常规列赋值直接修改 `english_lang` 数据框。在这种特定情况下，这可能是更自然的选择，因为其语法对于简单的列修改和添加更为方便。

```python
english_lang["city_pops"] = [4098927, 5928040, 1392609, 1321426, 2463431]
english_lang
```

```
/tmp/ipykernel_12/2654974267.py:1: SettingWithCopyWarning: 
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  english_lang["city_pops"] = [4098927, 5928040, 1392609, 1321426, 2463431]
```

```
          region          category language  mother_tongue  most_at_home  \
1898   Montréal  Official languages  English         444955       620510   
1903     Toronto  Official languages  English        3061820      3836770   
1918     Calgary  Official languages  English         937055      1065070   
1919   Edmonton  Official languages  English         930405      1050410   
1923  Vancouver  Official languages  English        1316635      1622735   

     most_at_work  lang_known  city_pops  
1898        412120     2500590    4098927  
1903       3218725     5600480    5928040  
1918        844740     1343335    1392609  
1919        792700     1275265    1321426  
1923       1330555     2289515    2463431
```

等一下……那条警告信息是什么？它似乎暗示出了什么问题，但如果我们检查上面的 `english_lang` 数据框，城市人口看起来已经添加成功了。事实证明，这是由我们之前从 `region_lang` 筛选以生成原始 `english_lang` 的操作引起的。细节有点技术性，但 pandas 有时不喜欢你使用 `[]` 或 `loc[]` 对数据框进行子集筛选后紧接着进行列赋值。就你自己的数据分析而言，如果你看到 `SettingWithCopyWarning`，只需确保在继续之前仔细检查列赋值的结果是否符合你的预期。在本书的其余部分，我们将禁用该警告以提高可读性。

> **注意：** 像我们上面那样手动插入数据列 `[4098927, 5928040, ...]` 通常非常容易出错，不推荐这样做。我们在这里这样做是为了演示 `assign` 和常规列赋值的另一种用法。但在更高级的数据整理中，人们会使用 `merge` 函数以一种更不易出错的方式解决这个问题，该函数允许你合并两个数据框。我们将在本章末尾向你展示一个使用 `merge` 的例子。

现在我们有了一个包含每个城市人口的新列。最后，我们可以通过将所有数值列与 `city_pops` 取比值，将所有数值列转换为说英语的人口比例。让我们直接修改 `english_lang` 列；在这种情况下，我们可以直接赋值给数据框。这类似于我们在 [第3.4.3节](https://example.com) 中所做的，当时我们首次读入 "region_lang_top5_cities_messy.csv" 数据，并且需要将几个变量转换为数值类型。这里我们使用 `loc[]` 同时对一系列列进行赋值。请注意，也可以使用 `assign` 函数在修改现有列时生成一个新数据框，尽管这并不常见。另请注意，我们使用 `div` 方法并指定参数 `axis=0` 来将数据框中的一系列列除以单个列中的值——在这种情况下，基本的除法符号 `/` 不起作用。

```python
english_lang.loc[:, "mother_tongue":"lang_known"] = english_lang.loc[
    :, "mother_tongue":"lang_known"
].div(english_lang["city_pops"], axis=0)
english_lang
```

| | region | category | language | mother_tongue | most_at_home | most_at_work | lang_known | city_pops |
|---|---|---|---|---|---|---|---|---|
| 1898 | Montréal | Official languages | English | 0.108554 | 0.151384 | 0.100543 | 0.610060 | 4098927 |
| 1903 | Toronto | Official languages | English | 0.516498 | 0.647224 | 0.542891 | 0.944609 | 5928040 |
| 1918 | Calgary | Official languages | English | 0.672877 | 0.764802 | 0.606593 | 0.964621 | 1392609 |
| 1919 | Edmonton | Official languages | English | 0.704092 | 0.794906 | 0.599882 | 0.965064 | 1321426 |
| 1923 | Vancouver | Official languages | English | 0.534472 | 0.658730 | 0.540125 | 0.929399 | 2463431 |

### 3.12 使用 merge 合并数据框

让我们回到在将多伦多、蒙特利尔、温哥华、卡尔加里和埃德蒙顿这五个城市的人口数据添加到 `english_lang` 数据框之前的情况。在添加新列之前，我们已经对 `region_lang` 进行了筛选，创建了仅包含这五个目标城市中英语使用者的 `english_lang` 数据框。

```
english_lang
```

| region | category | language | mother_tongue | most_at_home | most_at_work | lang_known |
|---|---|---|---|---|---|---|
| Montréal | Official languages | English | 444955 | 620510 | 412120 | 2500590 |
| Toronto | Official languages | English | 3061820 | 3836770 | 3218725 | 5600480 |
| Calgary | Official languages | English | 937055 | 1065070 | 844740 | 1343335 |
| Edmonton | Official languages | English | 930405 | 1050410 | 792700 | 1275265 |
| Vancouver | Official languages | English | 1316635 | 1622735 | 1330555 | 2289515 |

然后，我们将这些城市的人口作为一列添加进去（多伦多：5928040，蒙特利尔：4098927，温哥华：2463431，卡尔加里：1392609，埃德蒙顿：1321426）。我们必须小心地按正确的顺序添加这些人口数据；这是一个容易出错的过程。我们在这里演示一种替代方法：（1）创建一个包含城市名称和人口的新数据框，（2）使用 `merge` 合并这两个数据框，并识别出“区域”是相同的。

我们通过调用 `pd.DataFrame` 并传入一个字典作为参数来创建一个新的数据框。该字典将要创建的数据框中的每个列名与一个条目列表关联起来。这里，我们在一个名为 "region" 的列中列出城市名称，在一个名为 "population" 的列中列出它们的人口。

```
city_populations = pd.DataFrame({
    "region" : ["Toronto", "Montréal", "Vancouver", "Calgary", "Edmonton"],
    "population" : [5928040, 4098927, 2463431, 1392609, 1321426]
})
city_populations
```

```
      region  population
0    Toronto     5928040
1  Montréal      4098927
2  Vancouver     2463431
3    Calgary     1392609
4  Edmonton      1321426
```

这个新数据框与 `english_lang` 数据框具有相同的 `region` 列。城市的顺序不同，但这没关系。我们可以使用 `pandas` 中的 `merge` 函数来合并这两个数据框，方法是匹配它们之间的 `region`。参数 `on="region"` 告诉 pandas 我们希望使用 `region` 列来匹配条目。

```
english_lang = english_lang.merge(city_populations, on="region")
english_lang
```

```
      region          category language  mother_tongue  most_at_home  most_at_work  lang_known  population
0  Montréal  Official languages  English         444955       620510        412120     2500590     4098927
1    Toronto  Official languages  English        3061820      3836770       3218725     5600480     5928040
2    Calgary  Official languages  English         937055      1065070        844740     1343335     1392609
3  Edmonton  Official languages  English         930405      1050410        792700     1275265     1321426
4  Vancouver  Official languages  English        1316635      1622735       1330555     2289515     2463431
```

你可以看到每个城市的人口数据都是正确的（例如，蒙特利尔：4098927，多伦多：5928040），我们可以从这里继续进行分析。

### 3.13 总结

清理和整理数据可能是一个非常耗时的过程。然而，这是任何数据分析中的关键步骤。我们已经探索了许多不同的函数，用于将数据清理和整理成整洁的格式。表 3.4 总结了我们在本章学到的一些关键整理函数。在接下来的章节中，你将学习如何利用这些整洁的数据做更多的事情，以回答你迫切关心的数据科学问题。

#### 表 3.4 整理函数总结

| 函数 | 描述 |
| :--- | :--- |
| agg | 计算输入的聚合摘要 |
| assign | 在数据框中添加或修改列 |
| groupby | 允许你对行组应用函数 |
| iloc | 使用整数索引对数据框的列/行进行子集选择 |
| loc | 使用标签对数据框的列/行进行子集选择 |
| melt | 通常使数据框变得更长、更窄 |
| merge | 合并两个数据框 |
| pivot | 通常使数据框变宽并减少行数 |
| str.split | 将字符串列拆分为多个列 |

### 3.14 练习

本章涵盖内容的练习可以在配套的练习册仓库<sup>2</sup>中的“清理和整理数据”部分找到。你可以通过点击“launch binder”按钮在浏览器中启动练习册的交互式版本。你也可以通过点击“view worksheet”预览练习册的非交互式版本。如果你决定下载练习册并在自己的机器上运行，请务必遵循第 13 章中找到的计算机设置说明。这将确保练习册提供的自动反馈和指导能够按预期工作。

### 3.15 附加资源

- pandas 包文档<sup>3</sup>是另一个资源，可以了解更多关于本章函数的信息、你可以使用的完整参数集以及其他相关函数。
- 《Python for Data Analysis》<sup>4</sup> [McKinney, 2012] 有几章与数据整理相关，比本书更深入。例如，数据整理章节<sup>5</sup>涵盖了整洁数据、`melt` 和 `pivot`，但也涵盖了缺失值和额外的整理函数（如 `stack`）。数据聚合章节<sup>6</sup>涵盖了 `groupby`、聚合函数、`apply` 等。
- 你偶尔会遇到需要遍历数据框中项目的情况，但上述函数都不够灵活，无法完成你想要的操作。在这种情况下，你可以考虑使用 for 循环<sup>7</sup> [McKinney, 2012]。

<sup>2</sup>https://worksheets.python.datasciencebook.ca
<sup>3</sup>https://pandas.pydata.org/docs/reference/index.html
<sup>4</sup>https://wesmckinney.com/book/
<sup>5</sup>https://wesmckinney.com/book/data-wrangling.html
<sup>6</sup>https://wesmckinney.com/book/data-aggregation.html
<sup>7</sup>https://wesmckinney.com/book/python-basics.html#control_for

# 4 有效的数据可视化

## 4.1 概述

本章将介绍超出我们目前所见和实践范围的数据可视化相关概念和工具。我们将重点介绍有效数据可视化的指导原则，并解释独立于任何特定工具或编程语言的可视化方法。在此过程中，我们将介绍使用 Python 为数据创建可视化（散点图、条形图、折线图和直方图）的一些具体细节。

## 4.2 章节学习目标

在本章结束时，读者将能够做到以下几点：

- 描述何时使用以下类型的可视化来回答使用数据集的特定问题：
    - 散点图
    - 折线图
    - 条形图
    - 直方图
- 给定一个数据集和一个问题，从上述图表类型中选择，并使用 Python 创建最能回答该问题的可视化。
- 评估可视化的有效性，并提出改进建议以更好地回答给定问题。
- 参考可视化，用非技术性术语传达结论。
- 识别创建有效可视化经验法则。
- 使用 Python 中的 `altair` 库创建和优化上述可视化，使用：
    - 图形标记：`mark_point`、`mark_line`、`mark_circle`、`mark_bar`、`mark_rule`
    - 编码通道：`x`、`y`、`color`、`shape`
    - 标签：`title`
    - 转换：`scale`
    - 子图：`facet`
- 定义 `altair` 图表的两个关键方面：
    - 图形标记
    - 编码通道
- 描述光栅和矢量输出格式的区别。
- 使用 `chart.save()` 将可视化保存为 `.png` 和 `.svg` 格式。

## 4.3 选择可视化

提出问题，并回答它

可视化的目的是回答关于感兴趣数据集的问题。因此，很自然地，在创建可视化**之前**要做的第一件事是制定你试图回答的关于数据的问题。一个好的可视化会清晰地回答你的问题，没有干扰；一个*出色的*可视化甚至无需额外解释就能暗示问题本身是什么。想象你的可视化是项目海报展示的一部分；即使你没有站在海报前解释，一个有效的可视化也会向观众传达你的信息。

回想一下[第 1 章](https://example.com)中不同的数据分析问题类型。使用我们将在本章介绍的可视化，我们只能回答*描述性和探索性*问题。小心不要用这里介绍的可视化来回答任何*预测性、推断性、因果性或机制性*问题，因为我们还没有学习正确完成这些任务所需的工具。

与大多数编码任务一样，犯错并迭代几次以找到适合你的数据和问题的正确可视化是完全正常（且相当常见）的。有许多不同类型的绘图图形

![](img/5b368d32226263d46af1c79e942ab764_150_0.png)

**图 4.1** 散点图、折线图和条形图以及直方图的示例。

可供使用的图表类型（详见《*数据可视化基础*》[Wilke, 2019]的[第5章](https://bookdown.org/rdpeng/exploratory-data-analysis-book/chapter-5.html)获取目录）。本书介绍的图表类型如图4.1所示；选择哪种图表取决于你的数据和你想要回答的问题。通常，使用每种图表类型的指导原则如下：

- **散点图**用于可视化两个定量变量之间的关系
- **折线图**用于可视化相对于独立有序量（如时间）的趋势
- **条形图**用于可视化数量的比较
- **直方图**用于可视化一个定量变量的分布（即其所有可能的值及其出现频率）

所有类型的可视化都有其（误）用，但有三种通常难以理解或容易被更好的替代方案所取代。特别是，你应该避免使用**饼图**；通常使用条形图更好，因为比较条形高度比比较饼图切片大小更容易。你也不应该使用**3D可视化**，因为当转换为静态2D图像格式时，它们通常难以理解。最后，不要使用表格进行数值比较；人类处理视觉信息的速度远快于处理文本和数学信息。条形图通常也是更好的替代方案。

## 4.4 优化可视化

传达信息，减少噪音

仅仅能够使用`altair`（或任何其他工具）在Python中创建可视化，并不意味着它能有效地向他人传达你的信息。一旦你选择了大致的可视化类型，你就需要对其进行优化以满足你的特定需求。下面列出了一些经验法则。它们通常分为两类：你希望*让你的可视化传达你的信息*，并且你希望尽可能*减少视觉噪音*。人类处理信息的认知能力有限；这两种优化都旨在减少观众在观看你的可视化时的认知负担，使他们更容易快速理解和记住你的信息。

### 传达信息

- 确保可视化尽可能简单明了地回答你提出的问题。
- 使用图例和标签，使你的可视化无需阅读周围文本即可理解。
- 确保可视化上的文本、符号、线条等足够大，易于阅读。
- 确保数据清晰可见；不要将数据的形状/分布隐藏在其他对象（例如条形）后面。
- 确保使用色盲人群也能理解的配色方案（色盲人群在总人口中占相当大的比例——根据性别和祖先不同，大约从1%到10%不等[Deeb, 2005]）。例如，Color Schemes¹提供了选择此类配色方案的功能，你可以在创建可视化后通过上传到在线工具（如色盲模拟器²）来检查你的可视化。
- 冗余可能有所帮助；有时以多种方式传达相同的信息可以强化观众的印象。

¹https://altair-viz.github.io/user_guide/customization.html#customizing-colors
²https://www.color-blindness.com/coblis-color-blindness-simulator/

### 减少噪音

- 谨慎使用颜色。太多不同的颜色会分散注意力，产生虚假模式，并削弱信息。
- 警惕过度绘制。过度绘制是指代表数据的标记重叠，这会阻止你看到可视化中发生重叠的区域代表了多少数据点，从而产生问题。如果你的图表有太多的点或线条，开始看起来一团糟，你需要采取不同的方法。
- 仅使绘图区域（点、线条、条形所在的位置）达到所需的大小。简单的图表可以做得很小。
- 不要调整坐标轴以放大微小的差异。如果差异很小，就展示它很小。

## 4.5 使用altair创建可视化

迭代构建可视化

本节将介绍如何根据数据集和你想要回答的问题来选择和优化可视化，然后如何使用`altair`在Python中创建可视化。要使用`altair`包，我们需要先导入它。我们还将导入`pandas`用于读取数据。

```
import pandas as pd
import altair as alt
```

> **注意：** 在本章中，我们将使用相对较小的数据集提供示例可视化，因此使用`altair`的默认设置即可。但是，如果你尝试绘制超过5,000行的数据框，`altair`会报错。绘制较大数据集的最简单方法是在导入`altair`包后立即启用`vegafusion`数据转换器：`alt.data_transformers.enable("vegafusion")`。这将允许你绘制最多100,000个图形对象（例如，包含100,000个点的散点图）。要可视化*更大*的数据集，请参阅`altair`文档[^3]。

### 4.5.1 散点图和折线图：Mauna Loa CO2数据集

Mauna Loa CO2数据集[^4]由NOAA/GML的Pieter Tans博士和Scripps海洋研究所的Ralph Keeling博士整理，记录了自1959年以来夏威夷Mauna Loa研究站的大气二氧化碳浓度（CO2，单位为百万分之一）[Tans and Keeling, 2020]。在本书中，我们将重点关注1980年至2020年。

**问题：** 大气CO2浓度是否随时间变化？是否有任何有趣的模式值得注意？

首先，我们将读取并检查数据：

```
# mauna loa carbon dioxide data
co2_df = pd.read_csv(
    "data/mauna_loa_data.csv",
    parse_dates=["date_measured"]
)
co2_df
```

```
          date_measured    ppm
0       1980-02-01  338.34
1       1980-03-01  340.01
2       1980-04-01  340.93
3       1980-05-01  341.48
4       1980-06-01  341.33
..            ...    ...
479     2020-02-01  414.11
480     2020-03-01  414.51
481     2020-04-01  416.21
482     2020-05-01  417.07
483     2020-06-01  416.39

[484 rows x 2 columns]
```

```
co2_df.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 484 entries, 0 to 483
Data columns (total 2 columns):
 #   Column            Non-Null Count  Dtype         
---  ------            --------------  -----         
 0   date_measured     484 non-null    datetime64[ns]
 1   ppm               484 non-null    float64       
dtypes: datetime64[ns](1), float64(1)
memory usage: 7.7 KB
```

[^3]: https://altair-viz.github.io/user_guide/large_datasets
[^4]: https://www.esrl.noaa.gov/gmd/ccgg/trends/data.html

我们看到`co2_df`数据框中有两列：`date_measured`和`ppm`。`date_measured`列保存测量日期，类型为`datetime64`。`ppm`列保存每个日期测量的CO2值（单位为百万分之一），类型为`float64`；这是小数的常用类型。

> **注意：** `read_csv`能够将`date_measured`列解析为datetime向量类型，是因为它采用了国际标准日期格式（称为ISO 8601），该格式将日期列为`年-月-日`，并且我们使用了`parse_dates=True`。datetime向量是具有特殊属性的双精度向量，允许它们正确处理日期。例如，datetime类型向量允许`altair`等函数将其视为数字日期而非字符向量，即使它们包含非数字字符（例如`co2_df`数据框中的`date_measured`列）。这意味着Python不会意外地以错误的顺序绘制日期（即不会像字符向量那样按字母顺序排列）。更多关于日期和时间的信息可以在这里查看[^5]。

由于我们正在研究两个变量（CO2浓度和日期）之间的关系，散点图是一个很好的起点。散点图将数据显示为具有x（水平轴）和y（垂直轴）坐标的单个点。在这里，我们将使用测量日期作为x坐标，CO2浓度作为y坐标。我们使用`alt.Chart()`函数创建图表。我们需要指定图表的几个基本方面：

- 要可视化的**数据框**的名称。
    - 这里，我们将`co2_df`数据框指定为`alt.Chart`的参数
- **图形标记**，指定映射数据应如何显示。
    - 要创建图形标记，我们使用`Chart.mark_*`方法（有关图形标记的列表，请参阅altair参考[^6]）。
    - 这里，我们使用`mark_point`函数将数据显示为散点图。
- **编码通道**，告诉`altair`数据框中的列如何映射到图表中的视觉属性。

[^5]: https://wesmckinney.com/book/time-series.html
[^6]: https://altair-viz.github.io/user_guide/marks/index.html

## 4.5. 使用 Altair 创建可视化

- 要创建编码，我们使用 `encode` 函数。
- `encode` 方法在编码通道（如 x、y）与数据集中的字段（通过字段名，即列名访问）之间建立键值映射。
- 在这里，我们将图表的 x 轴设置为 `date_measured` 变量，在 y 轴上绘制 `ppm` 变量。
- 对于 y 轴，我们还提供了 `scale(zero=False)` 方法。默认情况下，`altair` 会根据数据选择 y 轴的范围，并保持 y=0 在视图中。这通常是一个有用的默认设置，但在这里它使得我们难以看清数据中的任何趋势，因为最小值大于 300 ppm。因此，通过提供 `scale(zero=False)`，我们告诉 altair 根据我们的数据选择一个合理的下限，而这个下限不必是零。
- 要更改编码通道的属性，我们需要利用辅助函数 `alt.Y` 和 `alt.X`。这些辅助函数的作用是自定义诸如顺序、标题和比例尺等事项。在这里，我们使用 `alt.Y` 来更改 y 轴的范围，使其从 `date_measured` 列中的最低值开始，而不是从零开始。

```python
co2_scatter = alt.Chart(co2_df).mark_point().encode(
    x="date_measured",
    y=alt.Y("ppm").scale(zero=False)
)
```

图 4.2 中的可视化显示了大气中 CO₂ 浓度随时间推移的明显上升趋势。该图表肯定地回答了我们问题的第一部分，但这似乎是从散点可视化中能得出的唯一结论。

关于这些数据，一个需要注意的重要事项是，我们正在探索的变量之一是时间。时间是一种特殊的定量变量，因为它对数据施加了额外的结构——数据点具有自然的顺序。具体来说，数据集中的每个观测值都有一个前驱和一个后继，并且观测值的顺序很重要；改变它们的顺序会改变其含义。在这种情况下，我们通常使用折线图来可视化数据。折线图通过线段连接观测值的 x 和 y 坐标序列，从而强调它们的顺序。

我们可以使用 `mark_line` 函数在 `altair` 中创建折线图。现在让我们尝试仅使用默认参数将 `co2_df` 可视化为折线图：

```python
co2_line = alt.Chart(co2_df).mark_line().encode(
    x="date_measured",
    y=alt.Y("ppm").scale(zero=False)
)
```

**图 4.2** 大气中 CO₂ 浓度随时间变化的散点图。

啊哈！图 4.3 向我们展示了数据中*确实*存在另一个有趣的现象：除了随时间增加外，浓度似乎还在振荡。鉴于目前的可视化，仍然很难判断振荡的速度，但尽管如此，折线图似乎比散点图更能回答问题。这两种可视化之间的比较也说明了散点图的一个常见问题：通常，点显示得过于接近，甚至相互重叠，从而混淆了原本清晰的信息（*过度绘制*）。

既然我们已经确定了可视化的粗略细节，现在是时候进行细化了。这个图表相当直接，没有太多视觉噪音需要移除。但为了提高清晰度，我们必须做几件事，例如添加信息丰富的轴标签，并使字体大小更易读。要添加轴标签，我们使用 `title` 方法以及 `alt.X` 和 `alt.Y` 函数。要更改字体大小，我们使用带有 `titleFontSize` 参数的 `configure_axis` 函数（图 4.4）。

**图 4.3** 大气中 CO₂ 浓度随时间变化的折线图。

```python
co2_line_labels = alt.Chart(co2_df).mark_line().encode(
    x=alt.X("date_measured").title("Year"),
    y=alt.Y("ppm").scale(zero=False).title("Atmospheric CO2 (ppm)")
).configure_axis(titleFontSize=12)
```

> **注意：** `altair` 中的 `configure_*` 函数支持额外的自定义，例如更新图表大小、更改字体颜色以及许多其他选项，可以在此处查看<sup>7</sup>。

最后，让我们看看是否可以通过稍微改变可视化来更好地理解振荡。请注意，使用少量可视化来回答你试图回答的问题的不同方面是完全可以的。我们将通过使用 `scale` 来实现这一点，这是 `altair` 的另一个重要特性，可以轻松地转换不同的变量并设置限制。特别是，这里我们将使用 `alt.Scale` 函数来放大仅几年的数据（例如，1990-1995 年）（图 4.5）。`domain` 参数接受一个长度为 2 的列表来指定限制轴的上下限。我们还向 `mark_line` 添加了参数 `clip=True`。这告诉 `altair` “裁剪”（移除）超出我们设置的指定范围的数据，使其不会延伸到绘图区域之外。由于我们在编码上同时使用了 `scale` 和 `title` 方法，我们将它们堆叠在不同的行上，以使代码更易于阅读（图 4.5）。

**图 4.4** 大气中 CO₂ 浓度随时间变化的折线图，具有更清晰的轴和标签。

```python
co2_line_scale = alt.Chart(co2_df).mark_line(clip=True).encode(
    x=alt.X("date_measured")
        .scale(domain=["1990", "1995"])
        .title("Measurement Date"),
    y=alt.Y("ppm")
        .scale(zero=False)
        .title("Atmospheric CO2 (ppm)")
).configure_axis(titleFontSize=12)
```

有趣！似乎每年，大气中的 CO₂ 都会增加，直到在四月左右达到峰值，然后减少直到九月底左右，最后再次增加直到年底。在夏威夷，有两个季节：从五月到十月的夏季，以及从十一月到四月的冬季。因此，CO₂ 的振荡模式与这两个季节相当吻合。

构建数据可视化的一个有用类比是绘画。我们从一块空白的画布开始，我们要做的第一件事是通过添加底漆来为绘画准备表面。在我们的数据可视化中，这类似于调用 `alt.Chart` 并指定我们将使用的数据集。接下来，我们勾勒出绘画的背景。在我们的数据可视化中，这将是我们在 `encode` 函数中将数据映射到轴的时候。然后我们将关键的视觉主题添加到绘画中。在我们的数据可视化中，这将是图形标记（例如，`mark_point`、`mark_line` 等）。最后，我们致力于为绘画添加细节和修饰。在我们的数据可视化中，这将是当我们微调轴标签、更改字体、调整点大小以及执行其他相关操作时。

**图 4.5** 1990 年至 1995 年大气中 CO₂ 浓度的折线图。

### 4.5.2 散点图：老忠实泉喷发时间数据集

`faithful` 数据集包含美国怀俄明州黄石国家公园老忠实泉喷发前的等待时间以及随后的喷发持续时间（以分钟为单位）的测量值。首先，我们将读取数据，然后回答以下问题：

**问题：** 喷发前的等待时间与喷发持续时间之间是否存在关系？

```python
faithful = pd.read_csv("data/faithful.csv")
faithful
```

| | eruptions | waiting |
|---|---|---|
| 0 | 3.600 | 79 |
| 1 | 1.800 | 54 |
| 2 | 3.333 | 74 |
| 3 | 2.283 | 62 |
| 4 | 4.533 | 85 |
| .. | ... | ... |
| 267 | 4.117 | 81 |
| 268 | 2.150 | 46 |
| 269 | 4.417 | 90 |
| 270 | 1.817 | 46 |
| 271 | 4.467 | 74 |

[272 行 x 2 列]

在这里，我们再次研究两个定量变量（等待时间和喷发时间）之间的关系。但如果你查看数据框的输出，你会注意到，与莫纳罗亚 CO₂ 数据集中的时间不同，这里的两个变量都没有自然的顺序。因此，散点图可能是最合适的可视化方式。让我们使用 `altair` 包创建一个散点图，将 `waiting` 变量放在水平轴上，`eruptions` 变量放在垂直轴上，并使用 `mark_point` 作为图形标记。结果如图 4.6 所示。

```python
faithful_scatter = alt.Chart(faithful).mark_point().encode(
    x="waiting",
    y="eruptions"
)
```

我们可以在图 4.6 中看到，数据倾向于分为两组：一组等待时间和喷发时间都短，另一组等待时间和喷发时间都长。

**图 4.6** 等待时间和喷发时间的散点图。

<sup>7</sup> https://altair-viz.github.io/user_guide/configuration.html

### 4.5.3 轴变换与彩色散点图：加拿大语言数据集

回顾第1、2、3章中使用的 `can_lang` 数据集 [Timbers, 2020]。它包含了2016年加拿大人口普查中的语言使用人数统计。

**图 4.7** 等待时间与喷发时间的散点图，坐标轴和标签更清晰。

请注意，在此图中不存在过度绘制的问题：数据点在视觉上通常分离良好，其形成的模式清晰可见。为了优化可视化效果，我们只需添加坐标轴标签并使字体更易读（图 4.7）。

```python
faithful_scatter_labels = alt.Chart(faithful).mark_point().encode(
    x=alt.X("waiting").title("Waiting Time (mins)"),
    y=alt.Y("eruptions").title("Eruption Duration (mins)")
)
```

我们可以通过指定 `mark_point(size=10, color="black")` 来改变点的大小和绘图的颜色（图 4.8）。

```python
faithful_scatter_labels_black = alt.Chart(faithful).mark_point(size=10, color="black").encode(
    x=alt.X("waiting").title("Waiting Time (mins)"),
    y=alt.Y("eruptions").title("Eruption Duration (mins)")
)
```

**图 4.8** 等待时间与喷发时间的散点图，点为黑色。

问题：将某种语言作为母语的人口比例与将其作为家庭主要语言的人口比例之间是否存在关系？在更高层级的语言类别（官方语言、原住民语言，或非官方且非原住民语言）中，这种关系的强度是否存在某种模式？

首先，我们将读取并检查数据：

```python
can_lang = pd.read_csv("data/can_lang.csv")
can_lang
```

| | category | language | mother_tongue | most_at_home | most_at_work | lang_known |
|---|---|---|---|---|---|---|
| 0 | Aboriginal languages | Aboriginal languages, n.o.s. | 590 | 235 | 30 | 665 |
| 1 | Non-Official & Non-Aboriginal languages | Afrikaans | 10260 | 4785 | 85 | 23415 |
| 2 | Non-Official & Non-Aboriginal languages | Afro-Asiatic languages, n.i.e. | 1150 | 445 | 10 | 2775 |
| 3 | Non-Official & Non-Aboriginal languages | Akan (Twi) | 13460 | 5985 | 25 | 22150 |
| 4 | Non-Official & Non-Aboriginal languages | Albanian | 26895 | 13135 | 345 | 31930 |
| ... | ... | ... | ... | ... | ... | ... |
| 209 | Non-Official & Non-Aboriginal languages | Wolof | 3990 | 1385 | 10 | 8240 |
| 210 | Aboriginal languages | Woods Cree | 1840 | 800 | 75 | 2665 |
| 211 | Non-Official & Non-Aboriginal languages | Wu (Shanghainese) | 12915 | 7650 | 105 | 16530 |
| 212 | Non-Official & Non-Aboriginal languages | Yiddish | 13555 | 7085 | 895 | 20985 |
| 213 | Non-Official & Non-Aboriginal languages | Yoruba | 9080 | 2615 | 15 | 22415 |

[214 rows x 6 columns]

我们将从数据框中的 `mother_tongue` 和 `most_at_home` 列的散点图开始。正如我们在上一节的散点图中所见，`mark_point` 的默认行为是绘制每个点的轮廓。如果我们想填充它们，可以向 `mark_point` 传递参数 `filled=True`，或使用快捷方式 `mark_circle`。是否填充点主要取决于个人偏好，尽管当图表中有许多重叠点时，空心点可以更容易地看到单个点。生成的图如图 4.9 所示。

```python
can_lang_plot = alt.Chart(can_lang).mark_circle().encode(
    x="most_at_home",
    y="mother_tongue"
)
```

为了初步提高图 4.9 的可解释性，我们应该用更具信息量的标签替换默认的轴名称。为了使图表上的轴标签更易读，我们可以将长标签打印在多行上。为此，我们将标题指定为字符串列表，其中列表中的每个字符串对应一行新文本。我们还可以增加字体大小以进一步提高可读性。

```python
can_lang_plot_labels = alt.Chart(can_lang).mark_circle().encode(
    x=alt.X("most_at_home")
        .title(["Language spoken most at home", "(number of Canadian residents)"]),
    y=alt.Y("mother_tongue")
        .scale(zero=False)
        .title(["Mother tongue", "(number of Canadian residents)"])
).configure_axis(titleFontSize=12)
```

好的！图 4.10 中的坐标轴和标签现在更易读和可解释了。然而，散点本身还有待改进；214个数据点中的大多数都聚集在可视化的左下角。数据聚集是因为加拿大说英语或法语（右上角的两个点）的人数远多于说其他语言的人数。特别是，最常见的母语有19,460,850名使用者，而最不常见的只有10名使用者。这两个数字的数量级相差六个数量级。我们可以通过过滤数据来确认右上角的两个点对应加拿大的两种官方语言：

```python
can_lang.loc[
    (can_lang["language"]=="English")
    | (can_lang["language"]=="French")
]
```

| category | language | mother_tongue | most_at_home | most_at_work | lang_known |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Official languages | English | 19460850 | 22162865 | 15265335 | 29748265 |
| Official languages | French | 7166700 | 6943800 | 3825215 | 10242945 |

回顾一下，我们关于此数据的问题涉及*所有*语言；因此，为了正确回答我们的问题，我们需要调整坐标轴的刻度，以便能够清晰地看到所有的散点。具体来说，我们将通过调整水平轴和垂直轴，使其采用**对数**（或**log**）刻度来改进图表。当你的数据同时包含*非常大*和*非常小*的值时，对数缩放非常有用，因为它有助于分散小值并将较大的值挤压在一起。例如，log₁₀(1) = 0，log₁₀(10) = 1，log₁₀(100) = 2，log₁₀(1000) = 3；在对数刻度上，值1、10、100和1000之间的距离都是相等的。所以我们看到，应用这个函数会使大值更接近，小值更分散。请注意，如果你的数据可能取值为0，对数缩放可能不合适（因为在Python中log10(0)是-inf）。在这种情况下，还有其他转换数据的方法，但这些超出了本书的范围。

我们可以在 `altair` 可视化中使用 scale 方法中的参数 `type="log"` 来实现对数缩放。

```python
can_lang_plot_log = alt.Chart(can_lang).mark_circle().encode(
    x=alt.X("most_at_home")
        .scale(type="log")
        .title(["Language spoken most at home", "(number of Canadian residents)"]),
    y=alt.Y("mother_tongue")
        .scale(type="log")
        .title(["Mother tongue", "(number of Canadian residents)"])
).configure_axis(titleFontSize=12)
```

你会注意到图 4.11 中的图表有两点变化：将坐标轴改为对数刻度会产生许多坐标轴刻度和网格线，这使得图表的外观相当杂乱，难以专注于数据。你还可以看到x轴上倒数第二个刻度标签缺失了；Altair将其省略了，因为

#### 4.3.2 对数坐标轴

![](img/5b368d32226263d46af1c79e942ab764_166_0.png)

**图 4.11** 散点图，展示将语言作为母语的加拿大人数与家庭主要语言的关系，x轴和y轴均采用对数调整。

由于空间有限，所有大数字无法并排显示。同时，也很难判断100,000,000的标签是对应最后一个还是倒数第二个刻度。为了解决这些问题，我们可以将刻度线和网格线的数量限制为仅包含七个主要刻度，并更改数字格式以包含后缀，从而使标签更短（图 4.12）。

```python
can_lang_plot_log_revised = alt.Chart(can_lang).mark_circle().encode(
    x=alt.X("most_at_home")
        .scale(type="log")
        .title(["Language spoken most at home", "(number of Canadian residents)"])
        .axis(tickCount=7, format="s"),
    y=alt.Y("mother_tongue")
        .scale(type="log")
        .title(["Mother tongue", "(number of Canadian residents)"])
        .axis(tickCount=7, format="s")
).configure_axis(titleFontSize=12)
```

与第3章中的一些示例类似，我们可以将计数转换为百分比，以提供上下文并使其更易于理解。我们可以通过将报告某种语言为母语或家庭主要语言的人数除以加拿大总人口数，再乘以100%来实现。例如，2016年加拿大人口普查中报告母语为英语的人数百分比为 19,460,850 / 35,151,728 × 100% = 55.36%

![](img/5b368d32226263d46af1c79e942ab764_167_0.png)

**图 4.12** 散点图，展示将语言作为母语的加拿大人数与家庭主要语言的关系，x轴和y轴均采用对数调整。仅显示主要网格线。后缀“k”表示1,000（“千”），而后缀“M”表示1,000,000（“百万”）。

下面我们将报告某种语言为母语和家庭主要语言的人数百分比分配给 `can_lang` 数据框中的两个新列。由于新列被追加到数据表的末尾，我们在转换后选择了新列，以便您能清晰地看到表格的变异输出。请注意，我们使用 `_` 格式化了加拿大人口数字，使其更易于阅读；这不会影响Python对数字的解释，仅为提高可读性而添加。

```python
canadian_population = 35_151_728
can_lang["mother_tongue_percent"] = can_lang["mother_tongue"]/canadian_population*100
can_lang["most_at_home_percent"] = can_lang["most_at_home"]/canadian_population*100
can_lang[["mother_tongue_percent", "most_at_home_percent"]]
```

| | mother_tongue_percent | most_at_home_percent |
|---|---|---|
| 0 | 0.001678 | 0.000669 |
| 1 | 0.029188 | 0.013612 |
| 2 | 0.003272 | 0.001266 |
| 3 | 0.038291 | 0.017026 |
| 4 | 0.076511 | 0.037367 |
| .. | ... | ... |
| 209 | 0.011351 | 0.003940 |
| 210 | 0.005234 | 0.002276 |
| 211 | 0.036741 | 0.021763 |
| 212 | 0.038561 | 0.020155 |
| 213 | 0.025831 | 0.007439 |

[211 行 x 2 列]

接下来，我们将编辑可视化以使用我们刚刚计算的百分比（并更改轴标签以反映单位的变化）。图 4.13 展示了最终结果。这里所有刻度标签默认都适合显示，因此我们没有更改标签以包含后缀。请注意，后缀也可能更难理解，因此通常建议避免使用它们（特别是对于小数量），除非您是向技术受众传达信息。

```python
can_lang_plot_percent = alt.Chart(can_lang).mark_circle().encode(
    x=alt.X("most_at_home_percent")
        .scale(type="log")
        .axis(tickCount=7)
        .title(["Language spoken most at home", "(percentage of Canadian residents)"]),
    y=alt.Y("mother_tongue_percent")
        .scale(type="log")
        .axis(tickCount=7)
        .title(["Mother tongue", "(percentage of Canadian residents)"]),
).configure_axis(titleFontSize=12)
```

图 4.13 是用于回答本节第一个问题的合适可视化，即，将某种语言作为母语的人口百分比与将其作为家庭主要语言的人口百分比之间是否存在关系。要完全回答这个问题，我们需要使用图 4.13 来评估数据的几个关键特征：

- **方向：** 如果当x变量增加时，y变量倾向于增加，则y与x具有**正**关系。如果当x增加时，y倾向于减少，则y与x具有**负**关系。如果当x增加时，y没有显著增加或减少，则y与x具有**很小或没有**关系。
- **强度：** 如果当x增加时，y变量*可靠地*增加、减少或保持平稳，则关系是**强**的。否则，关系是**弱**的。直观地说，当散点聚集在一起，看起来更像一条“线”或“曲线”而不是一团“云”时，关系就是强的。
- **形状：** 如果你可以画一条直线大致穿过数据点，则关系是**线性**的。否则，它是**非线性**的。

![](img/5b368d32226263d46af1c79e942ab764_169_0.png)

**图 4.13** 散点图，展示将语言作为母语的加拿大人百分比与家庭主要语言的关系。

在图 4.13 中，我们看到，随着将某种语言作为母语的人口百分比增加，将其作为家庭主要语言的人口百分比也随之增加。因此，这两个变量之间存在**正**关系。此外，由于图 4.13 中的点相当接近，并且这些点看起来更像一条“线”而不是一团“云”，我们可以说这是一个**强**关系。最后，由于在图 4.13 中画一条直线穿过这些点会很好地拟合我们观察到的模式，我们说这种关系是**线性**的。

接下来是我们探索性数据分析问题的第二部分。回想一下，我们感兴趣的是了解图 4.13 中揭示的关系强度是否取决于更高层次的语言类别（官方语言、原住民语言以及非官方、非原住民语言）。一种常见的探索方法是按组对我们已创建的散点图中的数据点进行着色。例如，鉴于我们拥有2016年加拿大人口普查中记录的每种语言的更高层次语言类别，我们可以为之前散点图中的点着色，以代表每种语言的更高层次语言类别。

![](img/5b368d32226263d46af1c79e942ab764_170_0.png)

**图 4.14** 散点图，展示将语言作为母语的加拿大人百分比与家庭主要语言的关系，按语言类别着色。

这里我们想根据它们所属的 `category` 组来区分值。我们可以在 `encode` 方法中添加 `color` 参数，指定 `category` 列应该为点着色。添加此参数将根据组为点着色，并在图侧添加图例。由于语言类别的标签具有描述性，我们可以移除图例标题以减少视觉杂乱，而不会降低图表的有效性（图 4.14）。

```python
can_lang_plot_category=alt.Chart(can_lang).mark_circle().encode(
    x=alt.X("most_at_home_percent")
        .scale(type="log")
        .axis(tickCount=7)
        .title(["Language spoken most at home", "(percentage of Canadian residents)"]),
    y=alt.Y("mother_tongue_percent")
        .scale(type="log")
        .axis(tickCount=7)
        .title(["Mother tongue", "(percentage of Canadian residents)"]),
    color="category"
).configure_axis(titleFontSize=12)
```

我们可以调整的另一件事是图例的位置。这是一个偏好问题，对可视化并非至关重要。我们使用 `alt.Legend` 方法移动图例标题，并指定我们希望它位于顶部图表。这会自动将图例项改为水平布局，而非垂直布局，但我们也可以通过在 `alt.Legend` 中指定 `direction="vertical"` 来保持垂直布局。

```
can_lang_plot_legend = alt.Chart(can_lang).mark_circle().encode(
    x=alt.X("most_at_home_percent")
        .scale(type="log")
        .axis(tickCount=7)
        .title(["Language spoken most at home", "(percentage of Canadian residents)"]),
    y=alt.Y("mother_tongue_percent")
        .scale(type="log")
        .axis(tickCount=7)
        .title(["Mother tongue", "(percentage of Canadian residents)"]),
    color=alt.Color("category")
        .legend(orient="top")
        .title("")
).configure_axis(titleFontSize=12)
```

在图 4.15 中，数据点使用了 Altair 默认的配色方案，即 "tableau10"。这在大多数情况下都是一个合适的选择，并且对于色觉减弱的人群来说也易于阅读。通常，Altair 默认使用的配色方案是根据所显示的数据类型进行调整的，并且被选为对色觉正常和色觉减弱的人群都易于解读。如果你对某种颜色组合不确定，可以使用这个色盲模拟器<sup>8</sup>来检查你的可视化是否对色盲友好。

所有可用的配色方案以及如何创建自定义配色方案的信息，都可以在 Altair 文档<sup>9</sup>中查看。要更改我们图表的配色方案，我们可以在 `color` 编码的 `scale` 中添加 `scheme` 参数。下面我们选择 "dark2" 主题，结果如图 4.16 所示。我们还将 `shape` 美学映射也设置为 `category` 变量；这使得每个语言类别的散点形状各不相同。这种视觉冗余——即同时通过散点颜色和形状传达相同信息——可以进一步提高你可视化的清晰度和可访问性，但如果形状和颜色种类繁多，也可能增加视觉噪声，因此应谨慎使用。请注意，我们这里切换回使用 `mark_point`，因为 `mark_circle` 不支持 `shape` 编码，并且始终显示为实心圆。

```
can_lang_plot_theme = alt.Chart(can_lang).mark_point(filled=True).encode(
    x=alt.X("most_at_home_percent")
        .scale(type="log")
        .axis(tickCount=7)
        .title(["Language spoken most at home", "(percentage of Canadian residents)"]),
    y=alt.Y("mother_tongue_percent")
        .scale(type="log")
        .axis(tickCount=7)
        .title(["Mother tongue", "(percentage of Canadian residents)"]),
    color=alt.Color("category")
        .legend(orient="top")
        .title("")
        .scale(scheme="dark2"),
    shape="category"
).configure_axis(titleFontSize=12)
```

上面的图表很好地展示了不同语言类别之间的差异，这些信息足以回答我们的研究问题。但如果我们想知道图表中哪个点具体对应哪种语言呢？使用常规的可视化库这是不可能的，因为为每种语言添加文本标签会增加大量视觉噪声，使图表难以解读。然而，由于 Altair 是一个交互式可视化库，我们可以通过 Tooltip 编码通道按需添加信息，这样当我们将鼠标指针悬停在某个点上时，该点的文本标签就会显示出来。这里我们还将 x 轴和 y 轴变量的精确值也添加到了工具提示中。

<sup>8</sup>https://www.color-blindness.com/coblis-color-blindness-simulator/
<sup>9</sup>https://altair-viz.github.io/user_guide/customization.html#customizing-colors

## 4.5. 使用 ALTAIR 创建可视化

153

```
python
can_lang_plot_tooltip = alt.Chart(can_lang).mark_point(filled=True).encode(
    x=alt.X("most_at_home_percent")
        .scale(type="log")
        .axis(tickCount=7)
        .title(["Language spoken most at home", "(percentage of Canadian residents)"]),
    y=alt.Y("mother_tongue_percent")
        .scale(type="log")
        .axis(tickCount=7)
        .title(["Mother tongue", "(percentage of Canadian residents)"]),
    color=alt.Color("category")
        .legend(orient="top")
        .title("")
        .scale(scheme="dark2"),
    shape="category",
    tooltip=alt.Tooltip(["language", "mother_tongue", "most_at_home"])
).configure_axis(titleFontSize=12)
```

从图 4.17 的可视化中，我们现在可以清楚地看到，绝大多数加拿大人报告其母语和在家最常使用的语言是两种官方语言之一。当我们考虑探索性问题的第二部分时，我们看到了什么？我们是否看到在更高层次的语言类别中，母语与在家主要使用语言之间的关系存在差异？根据图 4.17，似乎没有太大的差异。对于每个更高层次的语言类别，将某种语言作为母语的人口百分比与将其作为在家主要使用语言的人口百分比之间，似乎都存在强烈的、正向的线性关系。无论类别如何，这种关系看起来都很相似。

这是否意味着这种关系对世界上所有语言都是正向的？进一步说，如果我们知道有多少人将某种语言作为在家主要使用的语言，我们能否仅凭这个数据可视化来预测有多少人将该语言作为母语？这两个问题的答案都是“不能！”然而，通过探索性数据分析，我们可以创建新的假设、想法和问题（就像本段开头提出的那些）。回答这些问题通常需要进行更复杂的分析，有时甚至需要收集额外的数据。我们将在本书后面看到更多此类复杂分析。

### 4.5.4 条形图：岛屿陆地面积数据集

`islands.csv` 数据集包含地球陆地面积列表及其面积（以千平方英里为单位）[McNeil, 1977]。

**问题：** 大洲（北美/南美、非洲、欧洲、亚洲、澳洲、南极洲）是地球上最大的七个陆地吗？如果是，那么紧随其后的几个最大陆地是什么？

首先，我们将读取并检查数据：

```
islands_df = pd.read_csv("data/islands.csv")
islands_df
```

| | landmass | size | landmass_type |
|---|---|---|---|
| 0 | Africa | 11506 | Continent |
| 1 | Antarctica | 5500 | Continent |
| 2 | Asia | 16988 | Continent |
| 3 | Australia | 2968 | Continent |
| 4 | Axel Heiberg | 16 | Other |
| 5 | Baffin | 184 | Other |
| 6 | Banks | 23 | Other |
| 7 | Borneo | 280 | Other |
| 8 | Britain | 84 | Other |
| 9 | Celebes | 73 | Other |
| 10 | Celon | 25 | Other |
| 11 | Cuba | 43 | Other |
| 12 | Devon | 21 | Other |
| 13 | Ellesmere | 82 | Other |
| 14 | Europe | 3745 | Continent |
| 15 | Greenland | 840 | Other |
| 16 | Hainan | 13 | Other |
| 17 | Hispaniola | 30 | Other |
| 18 | Hokkaido | 30 | Other |
| 19 | Honshu | 89 | Other |
| 20 | Iceland | 40 | Other |
| 21 | Ireland | 33 | Other |
| 22 | Java | 49 | Other |
| 23 | Kyushu | 14 | Other |
| 24 | Luzon | 42 | Other |
| 25 | Madagascar | 227 | Other |
| 26 | Melville | 16 | Other |
| 27 | Mindanao | 36 | Other |
| 28 | Moluccas | 29 | Other |
| 29 | New Britain | 15 | Other |
| 30 | New Guinea | 306 | Other |
| 31 | New Zealand (N) | 44 | Other |
| 32 | New Zealand (S) | 58 | Other |
| 33 | Newfoundland | 43 | Other |
| 34 | North America | 9390 | Continent |
| 35 | Novaya Zemlya | 32 | Other |
| 36 | Prince of Wales | 13 | Other |
| 37 | Sakhalin | 29 | Other |
| 38 | South America | 6795 | Continent |
| 39 | Southampton | 16 | Other |
| 40 | Spitsbergen | 15 | Other |
| 41 | Sumatra | 183 | Other |
| 42 | Taiwan | 14 | Other |
| 43 | Tasmania | 26 | Other |
| 44 | Tierra del Fuego | 19 | Other |
| 45 | Timor | 13 | Other |
| 46 | Vancouver | 12 | Other |
| 47 | Victoria | 82 | Other |

这里，我们有一个包含地球陆地面积的数据框，并试图比较它们的大小。回答这个问题的正确可视化类型是条形图

## 4.5.4 条形图：地球陆地面积大小

![](img/5b368d32226263d46af1c79e942ab764_176_0.png)

**图 4.18** 地球陆地面积大小的条形图。在默认设置下，该图过于宽泛。

在条形图中，每个条形的高度代表一个*数量*（如大小、计数、比例、百分比等）的值。它们对于比较分类变量不同组别的计数或比例特别有用。然而需要注意的是，条形图通常不应用于显示平均值或中位数，因为它们会隐藏数据变异的重要信息。更好的做法是展示所有单个数据点的分布，例如使用直方图，我们将在[第 4.5.5 节](#section-4.5.5)中进一步讨论。

我们通过 `altair` 中的 `mark_bar` 函数指定使用条形图。结果如[图 4.18](#fig-4.18)所示。

```python
islands_bar = alt.Chart(islands_df).mark_bar().encode(
    x="landmass",
    y="size"
)
```

好的，不错！[图 4.18](#fig-4.18)中的图表绝对是正确的可视化类型，因为我们可以清晰地看到并比较陆地面积的大小。主要问题是较小的陆地面积难以区分，而且图表太宽，无法全部比较。但请记住，我们提出的问题只涉及最大的陆地；让我们通过仅保留最大的 12 个陆地来使图表更清晰一些。我们使用 `nlargest` 函数来实现：第一个参数是我们想要的行数，第二个参数是我们用于比较大小的列名。然后，为了帮助陆地标签更易读，我们将交换 x 和 y 变量，这样标签就在 y 轴上，我们就不必歪着头阅读了。

**注意：** 回想一下，在第 1 章中，我们使用了 `sort_values` 后跟 `head` 来获取某个变量值最大的十行。我们本可以使用 pandas 的 `nlargest` 函数来达到此目的。`nsmallest` 和 `nlargest` 函数实现了与 `sort_values` 后跟 `head` 相同的目标，但效率略高，因为它们是为此目的专门设计的。通常，当有更专业的函数可用时，最好使用它们。

```python
islands_top12 = islands_df.nlargest(12, "size")

islands_bar_top = alt.Chart(islands_top12).mark_bar().encode(
    x="size",
    y="landmass"
)
```

图 4.19 中的图表现在肯定更清晰了，并且让我们能够回答最初的问题：“七大洲是地球上最大的陆地吗？”以及“接下来最大的几个陆地是哪些？”。然而，我们仍然可以通过根据条形是否对应于大陆来为其着色，以及按陆地面积大小而非字母顺序组织条形来改进此可视化。用于条形着色的数据存储在 `landmass_type` 列中，因此我们将 `color` 编码设置为 `landmass_type`。为了按 `size` 变量组织陆地，我们将在图表的 y 编码中使用 altair 的 `sort` 函数。由于 `size` 变量编码在图表的 x 通道中，我们在 `alt.Y` 上指定 `sort("x")`。这将按 x 轴值的升序绘制 y 轴上的值。这创建了一个图表，其中最大的条形最靠近轴线，这在对条形排序时通常在视觉上最吸引人。如果我们想按 x 轴的降序对 y 轴上的值进行排序，我们可以添加一个负号来反转顺序并指定 `sort="-x"`。

![](img/5b368d32226263d46af1c79e942ab764_177_0.png)

**图 4.19** 地球最大 12 个陆地面积的条形图。

为了最终确定此图表，我们将使用 `title` 方法自定义轴和图例标签，并通过指定 `alt.Chart` 的 `title` 参数为图表添加标题。图表标题并非总是必需的，特别是当它与已有的标题或周围上下文（例如，在带有注释的幻灯片演示中）冗余时。但如果你决定包含一个，一个好的图表标题应该提供你希望读者关注的核心信息，例如“地球的七大洲是最大的陆地”，或者对所显示信息的更一般性总结，例如“地球的十二大洲”。

```python
islands_plot_sorted = alt.Chart(
    islands_top12,
    title="Earth's seven largest landmasses are continents"
).mark_bar().encode(
    x=alt.X("size").title("Size (1000 square mi)"),
    y=alt.Y("landmass").sort("x").title("Landmass"),
    color=alt.Color("landmass_type").title("Type")
)
```

图 4.20 中的图表现在是一个有效的可视化，可以回答我们最初的问题。陆地按其大小组织，大陆与其他陆地着色不同，这使得七大洲都是大陆这一点非常清楚。

![](img/5b368d32226263d46af1c79e942ab764_178_0.png)

**图 4.20** 地球最大 12 个陆地面积的条形图，按陆地类型着色，轴和标签更清晰。

### 4.5.5 直方图：迈克耳孙光速数据集

`morley` 数据集包含 1879 年实验中收集的光速测量值。进行了五次实验，每次实验进行 20 次运行——这意味着每次实验收集了 20 个光速测量值 [Michelson, 1882]。由于光速是一个非常大的数字（真实值为 299,792.458 公里/秒），数据被编码为测量光速减去 299,000。这种编码使我们能够专注于测量中的变化，这些变化通常远小于 299,000。如果我们使用完整的光速测量值，测量中的变化将不明显，使得研究实验之间的差异变得困难。

**问题：** 鉴于我们现在对光速的了解（299,792.458 公里/秒），每个实验的准确性如何？

首先，我们读取数据。

```python
morley_df = pd.read_csv("data/morley.csv")
morley_df
```

| | Expt | Run | Speed |
|---|---|---|---|
| 0 | 1 | 1 | 850 |
| 1 | 1 | 2 | 740 |
| 2 | 1 | 3 | 900 |
| 3 | 1 | 4 | 1070 |
| 4 | 1 | 5 | 930 |
| .. | ... | ... | ... |
| 95 | 5 | 16 | 940 |
| 96 | 5 | 17 | 950 |
| 97 | 5 | 18 | 800 |
| 98 | 5 | 19 | 810 |
| 99 | 5 | 20 | 870 |

[100 行 x 3 列]

在这个实验数据中，迈克耳孙试图测量一个单一的定量数值（光速）。该数据集包含这个单一量的许多测量值。为了了解实验的准确性，我们需要可视化测量值的分布（即，所有可能的值以及每个值出现的频率）。我们可以使用*直方图*来实现这一点。直方图通过将值分组到区间中，然后使用垂直条显示每个区间中有多少数据点，帮助我们可视化数据集中特定变量的分布情况。

为了理解如何在 `altair` 中创建直方图，让我们从创建一个像上一节那样的条形图开始。注意，这次我们将 y 编码设置为 "count()"。`morley_df` 中没有 "count()" 列名；我们使用 "count()" 来告诉 `altair` 我们想要计算沿 x 轴（我们编码为 Speed 列）每个值的出现次数（图 4.21）。

![](img/5b368d32226263d46af1c79e942ab764_180_0.png)

**图 4.21** 迈克耳孙光速数据的条形图。

```python
morley_bars = alt.Chart(morley_df).mark_bar().encode(
    x="Speed",
    y="count()"
)
```

上面的条形图让我们了解了哪些值比其他值更常见，但由于条形非常细，很难把握数据的整体分布。我们并不真正关心每个确切的 Speed 值出现了多少次，而是关心大多数 Speed 值通常落在哪里。为了更有效地传达此信息，我们可以使用 `bin` 方法将 x 轴分组到区间（或“桶”）中，然后计算每个区间内有多少个 Speed 值。表示分组定量变量值计数的条形图称为直方图。

```python
morley_hist = alt.Chart(morley_df).mark_bar().encode(
    x=alt.X("Speed").bin(),
    y="count()"
)
```

#### 4.5.5.1 为 Altair 图表添加图层

图 4.22 是一个很好的起点。然而，除非我们能看到真实值，否则仅凭此可视化无法判断测量的准确性。为了可视化真实的光速，我们将使用 `mark_rule` 函数添加一条垂直线。要使用 `mark_rule` 绘制垂直线，我们需要指定该线在 x 轴上的位置。我们可以通过提供 `x=alt.datum(792.458)` 来实现，其中 792.458 是真实光速减去 299,000 的值，而 `alt.datum` 告诉 Altair 我们有一个希望绘制的单一数据点（数字），而不是数据框中的一列。类似地，可以使用 y 轴编码和包含单个值的数据框绘制一条水平线，该值将作为 y 截距。请注意，*垂直线*用于表示*水平轴*上的量，而*水平线*用于表示*垂直轴*上的量。

为了微调这条垂直线的外观，我们可以使用 `strokeDash=[5]` 将其从实线改为虚线，其中 5 表示每段虚线的长度。我们还通过指定 `size=2` 来改变线条的粗细。要将虚线添加到直方图的顶部，我们使用 `+` 运算符将 `mark_rule` 图表**添加**到 `morley_hist` 中。在 `altair` 中，使用 `+` 运算符向图表添加功能被称为*图层叠加*。这是 `altair` 的一个强大功能；你可以持续迭代单个图表，一次添加和优化一个图层。如果你使用赋值符号 (=) 将图表存储为变量，你可以使用 + 运算符向其添加内容。下面我们向之前创建的 `morley_hist` 添加一条使用 `mark_rule` 创建的垂直线。

> **注意：** 严格来说，在创建规则图时我们可以省略数据参数，因为我们没有使用 `morley_df` 数据框中的任何值，但稍后当我们对这个分层图表进行分面时会需要它，所以我们现在就将其包含在内。

```python
v_line = alt.Chart(morley_df).mark_rule(strokeDash=[6], size=1.5).encode(
    x=alt.datum(792.458)
)

morley_hist_line = morley_hist + v_line
```

在图 4.23 中，我们仍然无法分辨哪些实验（由 `Expt` 列表示）导致了哪些测量结果；也许某些实验比其他实验更准确。为了完全回答我们的问题，我们需要在视觉上将测量结果彼此分开。我们可以尝试使用*彩色*直方图来实现这一点，其中不同实验的计数以不同颜色堆叠在一起。我们可以通过将 `Expt` 变量添加到 `color` 参数中，创建一个按该变量着色的直方图。

**图 4.23** 带有垂直线（指示真实光速）的迈克尔逊光速数据直方图。

**图 4.24** 按实验着色的迈克尔逊光速数据直方图。

```python
morley_hist_colored = alt.Chart(morley_df).mark_bar().encode(
    x=alt.X("Speed").bin(),
    y="count()",
    color="Expt"
)

morley_hist_colored = morley_hist_colored + v_line
```

好的，很好，图 4.24 看起来……等一下！我们无法轻易区分直方图中不同实验的颜色。这是怎么回事？嗯，如果你还记得第 3 章的内容，你为每个变量使用的*数据类型*会影响 Python 和 `altair` 处理它的方式。这里，我们确实遇到了 `morley` 数据框中的数据类型问题。具体来说，`Expt` 列目前是一个*整数*——具体来说，是 `int64` 类型。但我们希望将其视为一个*类别*，即每种实验类型应该有一个类别。

```python
morley_df.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 100 entries, 0 to 99
Data columns (total 3 columns):
 #   Column  Non-Null Count  Dtype  
---  ------  --------------  -----  
 0   Expt    100 non-null    int64  
 1   Run     100 non-null    int64  
 2   Speed   100 non-null    int64
dtypes: int64(3)
memory usage: 2.5 KB
```

为了解决这个问题，我们可以通过在 `Expt` 变量后添加后缀 `:N`，将其转换为 `nominal`（即分类）类型变量。添加 `:N` 后缀可确保 `altair` 将变量视为分类变量，从而在可视化中使用离散颜色映射（在 altair 文档中阅读更多关于数据类型的信息<sup>10</sup>）。我们还在 y 编码上添加了 `stack(False)` 方法，这样条形就不会彼此堆叠，而是共享相同的基线。我们尝试通过将 `mark_bar` 中的 `opacity` 参数设置为 0.5 来使条形略微半透明，以确保不同的颜色即使在彼此前面也能被看到。

```python
morley_hist_categorical = alt.Chart(morley_df).mark_bar(opacity=0.5).encode(
    x=alt.X("Speed").bin(),
    y=alt.Y("count()").stack(False),
    color="Expt:N"
)

morley_hist_categorical = morley_hist_categorical + v_line
```

不幸的是，试图在视觉上区分实验编号造成了一点混乱。图 4.25 中的所有颜色都混合在一起，尽管从中可以得出*一些*见解（例如，实验 1 和 3 有一些最不准确的测量），但这并不是传达信息和回答问题的最清晰方式。让我们尝试一种不同的策略，创建一个独立的直方图网格。

我们可以使用 `facet` 函数创建一个包含多个子图的图表，这些子图排列成网格。`facet` 的参数指定用于将绘图拆分为子图的变量（下面代码中的 `Expt`），以及网格中应该有多少列。在这个例子中，我们选择将绘图排列成单列（`columns=1`），因为这使我们更容易比较不同子图中直方图在 x 轴上的位置。我们还减少了每个图表的高度，以便它们都能适应同一个视图。请注意，我们重用了刚刚创建的图表，而不是从头开始重新创建相同的图表。我们还明确指定 `facet` 是一个分类变量，因为分面应该只对分类变量进行。

```python
morley_hist_facet = morley_hist_categorical.properties(
    height=100
).facet(
    "Expt:N",
    columns=1
)
```

图 4.26 中的可视化清晰地展示了不同实验彼此之间的准确性。变异性最大的测量来自实验 1，其测量范围大约在 650–1050 km/sec 之间。变异性最小的测量来自实验 2，其测量范围大约在 750–950 km/sec 之间。即使是最不同的实验，其整体结果也相当相似。

有三个最后的润色可以使这个可视化更加清晰。首先，也是最重要的，我们需要使用 `alt.X` 和 `alt.Y` 函数添加信息丰富的轴标签，并使用 `configure_axis` 函数增大字体大小以使其可读。我们还可以添加标题；对于 `facet` 图，这是通过向 facet 函数提供 `title` 来完成的。最后，也许也是最微妙的一点，尽管在这个图上很容易比较各个实验，但很难把握所有实验整体的准确性。例如，图上的值 800 相对于真实光速有多准确？为了回答这个问题，我们将把数据转换为相对误差度量，而不是绝对测量值。

```python
speed_of_light = 299792.458
morley_df["RelativeError"] = (
    100 * (299000 + morley_df["Speed"] - speed_of_light) / speed_of_light
)
morley_df
```

<sup>10</sup> https://altair-viz.github.io/user_guide/encodings/index.html#encoding-data-types

## 第四章 有效的数据可视化

![](img/5b368d32226263d46af1c79e942ab764_186_0.png)

图 4.26 迈克尔逊光速数据的直方图，按实验垂直分割。

## 4.5 使用 Altair 创建可视化

| Expt | Run | Speed | RelativeError |
|------|-----|-------|---------------|
| 0    | 1   | 1     | 850           | 0.019194 |
| 1    | 1   | 2     | 740           | -0.017498 |
| 2    | 1   | 3     | 900           | 0.035872 |
| 3    | 1   | 4     | 1070          | 0.092578 |
| 4    | 1   | 5     | 930           | 0.045879 |
| ..   | ... | ...   | ...           | ...      |
| 95   | 5   | 16    | 940           | 0.049215 |
| 96   | 5   | 17    | 950           | 0.052550 |
| 97   | 5   | 18    | 800           | 0.002516 |
| 98   | 5   | 19    | 810           | 0.005851 |
| 99   | 5   | 20    | 870           | 0.025865 |

[100 行 x 4 列]

```python
morley_hist_rel = alt.Chart(morley_df).mark_bar().encode(
    x=alt.X("RelativeError")
        .bin()
        .title("Relative Error (%)")
    y=alt.Y("count()").title("# Measurements"),
    color=alt.Color("Expt:N").title("Experiment ID")
)

# Recreating v_line to indicate that the speed of light is at 0% relative error
v_line = alt.Chart(morley_df).mark_rule(strokeDash=[6], size=1.5).encode(
    x=alt.datum(0)
)

morley_hist_relative = (morley_hist_rel + v_line).properties(
    height=100
).facet(
    "Expt:N",
    columns=1,
    title="Histogram of relative error of Michelson's speed of light data"
)
```

哇，令人印象深刻！这些来自 1879 年的光速测量值，其误差大约在真实光速的 0.05% 左右。图 4.27 向你展示，尽管实验 2 和 5 可能是最准确的，但考虑到当时可用的技术，所有实验都做得相当出色。

#### 4.5.5.2 为直方图选择箱宽

当你在 Altair 中创建直方图时，它会尝试选择一个合理的箱数。我们可以通过在 `bin` 方法中使用 `maxbins` 参数来改变箱数（图 4.28）。

```python
morley_hist_maxbins = alt.Chart(morley_df).mark_bar().encode(
    x=alt.X("RelativeError").bin(maxbins=30),
    y="count()"
)
```

但是，使用多少个箱才是正确的呢？不幸的是，对于正确的箱数或箱宽，并没有硬性规定。这完全取决于你的问题；正确的箱数或箱宽是能帮助你回答所提问题的那个。为你的问题选择正确的设置通常需要迭代尝试。通常，尝试几个不同的 `maxbins` 值，看看哪个在你想回答的问题背景下最清晰地捕捉到你的数据，是个好主意。

为了了解不同的箱如何影响可视化，让我们用本节一直在处理的直方图进行实验。在图 4.29 中，我们将默认设置与另外三个直方图进行了比较，其中我们将 `maxbins` 分别设置为 200、70 和 5。在这种情况下，我们可以看到默认箱数和 `maxbins=70` 都能有效地帮助回答我们的问题。另一方面，`maxbins=200` 和 `maxbins=5` 分别太小和太大了。

## 4.6 解释可视化

*讲述一个故事*

通常，你的可视化不会完全独立展示，而是作为更大演示的一部分。此外，可视化可以为演示的任何方面提供支持信息，从开头到结尾。例如，你可以在演示开头使用探索性可视化来激发你选择更详细的数据分析/模型，在分析结果处使用可视化来展示你的分析发现了什么，甚至在演示结束时使用可视化来帮助建议未来工作的方向。

无论它出现在哪里，讨论你的可视化的一个好方法是将其作为一个故事：

1.  确立背景和范围，并描述你为什么这样做。
2.  提出你的可视化所回答的问题。说明为什么回答这个问题很重要。
3.  使用你的可视化来回答问题。确保你描述了可视化的*所有*方面（包括描述坐标轴）。但你可以根据回答问题的重要性强调不同方面：
    * **趋势（折线）：** 折线是否很好地描述了趋势？如果是，趋势是*线性的*；如果不是，趋势是*非线性的*。趋势是上升、下降还是两者都不是？趋势中是否存在周期性振荡（波动）？趋势是嘈杂的（折线是否“跳动”很大）还是平滑的？
    * **分布（散点图、直方图）：** 数据分布有多分散？它们大致集中在哪里？是否有明显的“聚类”或“子组”，这会在直方图中显示为多个凸起？
    * **两个变量的分布（散点图）：** 变量之间是否存在清晰/强的关系（点落在明显的模式中）、弱关系（点落在模式中但有一些噪声）或无法辨别关系（数据太嘈杂，无法得出任何结论）？
    * **数量（条形图）：** 条形之间相对大小如何？不同组的条形是否存在模式？
4.  总结你的发现，并用它们来激发你接下来要讨论的任何内容。

以下是两个例子，说明如何在描述本章前面出现的示例可视化时采取这四个步骤。每个步骤都用其括号中的数字表示，例如 (3)。

**莫纳罗亚大气 CO₂ 测量：** (1) 许多当前形式的能源生产和转换——从汽车发动机到天然气发电厂——都依赖于燃烧化石燃料，并产生温室气体，通常主要是二氧化碳 (CO₂) 作为副产品。地球大气中这些气体过多会导致其捕获更多来自太阳的热量，从而导致全球变暖。(2) 为了评估大气中 CO₂ 浓度随时间增长的速度，我们 (3) 使用了来自夏威夷莫纳罗亚天文台的数据集，包含 1980 年至 2020 年的 CO₂ 测量值。我们绘制了测量到的 CO₂ 浓度（在纵轴上）随时间（在横轴上）的变化图。从这个图中，你可以看到一个清晰的、上升的、总体上随时间线性的趋势。还有一个每年发生一次的周期性振荡，与夏威夷的季节一致，其振幅相对于整体趋势的增长来说很小。这表明大气中的 CO₂ 显然在随时间增加，(4) 值得进一步调查其原因。

**迈克尔逊光速实验：** (1) 我们对光物理学的现代理解自 19 世纪末以来取得了显著进步，当时迈克尔逊和莫雷的实验首次证明光具有有限的速度。我们现在根据现代实验知道，它的速度大约是每秒 299,792.458 公里。(2) 但是，我们最初测量这个基本物理常数的准确度如何？某些实验是否比其他实验产生了更准确的结果？(3) 为了更好地理解这一点，我们绘制了迈克尔逊在 1879 年进行的 5 个实验的数据，每个实验有 20 次试验，作为堆叠在一起的直方图。横轴显示测量值相对于当今我们所知的真实光速的误差，以百分比表示。从这个可视化中，你可以看到大多数结果的相对误差最多为 0.05%。你还可以看到实验 1 和 3 的测量值离真实值最远，而实验 5 往往提供最一致准确的结果。(4) 值得进一步研究这些实验之间的差异，看看为什么它们产生了不同的结果。

## 4.7 保存可视化

*根据你的需求选择正确的输出格式*

就像存储数据集有许多方法一样，存储可视化和图像也有许多方法。你选择哪一种可能取决于几个因素，例如文件大小/类型限制（例如，如果你将可视化作为会议论文的一部分提交或提交给海报印刷店）以及它将在哪里显示（例如，在线、在论文中、在海报上、在广告牌上、在演讲幻灯片中）。

## 4.7. 保存可视化结果

一般来说，图像有两种主要格式：*光栅*格式和*矢量*格式。

**光栅**图像以二维像素网格的形式表示，每个像素都有自己的颜色。光栅图像在存储前通常会进行*压缩*，以减少占用空间。如果压缩格式在加载和显示时无法完美重建图像（但希望这种变化不易察觉），则称为*有损*格式。而*无损*格式则允许完美显示原始图像。

- *常见文件类型：*
    - JPEG<sup>11</sup> (.jpg, .jpeg)：有损，通常用于照片
    - PNG<sup>12</sup> (.png)：无损，通常用于图表/线条图
    - BMP<sup>13</sup> (.bmp)：无损，原始图像数据，无压缩（很少使用）
    - TIFF<sup>14</sup> (.tif, .tiff)：通常无损，无压缩，主要用于平面设计、出版
- *开源软件：* GIMP<sup>15</sup>

**矢量**图像以数学对象（线条、曲面、形状、曲线）的集合形式表示。当计算机显示图像时，它会使用这些对象的数学公式重新绘制所有元素。

- *常见文件类型：*
    - SVG<sup>16</sup> (.svg)：通用格式
    - EPS<sup>17</sup> (.eps)：通用格式（很少使用）
- *开源软件：* Inkscape<sup>18</sup>

光栅图像和矢量图像的优缺点正好相反。一个固定宽度/高度的光栅图像，无论其内容如何，占用的空间和加载时间都是相同的（唯一的例外是压缩算法可能对某些图像压缩得更多或运行得更快）。矢量图像占用的空间和加载时间则与其复杂程度相对应，因为计算机每次显示时都必须绘制所有元素。例如，如果你有一个包含100万个点的散点图并将其存储为SVG文件，你的计算机可能需要一些时间才能打开该图像。另一方面，你可以随意放大/缩放矢量图形而不会使图像变差，而光栅图像最终会开始显得“像素化”。

> **注意：** 便携式文档格式 PDF<sup>19</sup> (.pdf) 通常用于存储*光栅和矢量*两种格式。如果你尝试打开一个PDF文件但加载时间很长，可能是因为其中包含一个复杂的矢量图形图像，计算机正在对其进行渲染。

让我们学习如何使用我们之前创建的旧忠实数据集<sup>20</sup> [Hardle, 1991] 的 `faithful_scatter_labels` 散点图（如图4.7所示），将绘图保存为 .png 和 .svg 文件格式。要将绘图保存到文件，我们可以使用 `save` 方法。`save` 方法接受你希望保存文件的路径（例如，`img/viz/filename.png` 将文件保存为 `filename.png` 到 `img/viz/` 目录）。要保存的图像类型由文件扩展名指定。例如，要创建PNG图像文件，我们指定文件扩展名为 .png。下面我们演示如何为 `faithful_scatter_labels` 绘图保存PNG和SVG文件类型。

```
faithful_scatter_labels.save("img/viz/faithful_plot.png")
faithful_scatter_labels.save("img/viz/faithful_plot.svg")
```

**表 4.1** 旧忠实数据集散点图保存为不同文件格式时的文件大小。

| 图像类型 | 文件类型 | 图像大小 |
| :--- | :--- | :--- |
| 光栅 | PNG | 0.07 MB |
| 矢量 | SVG | 0.09 MB |

看看表4.1中的文件大小。哇，差别真大！在这种情况下，.png 图像几乎比 .svg 图像小4倍。由于绘图中有相当多的点，矢量图形格式图像 (.svg) 比光栅图像 (.png) 更大，后者只存储图像数据本身。在图4.30中，我们展示了当放大到一个仅包含3个数据点的矩形区域时，图像的样子。你可以看到为什么矢量图形格式如此有用：因为它们只是基于数学公式，矢量图形可以放大到任意尺寸。这使得它们非常适合各种尺寸的演示媒体，从论文到海报再到广告牌。

**图 4.30** 放大后的 `faithful`，光栅（PNG，左）和矢量（SVG，右）格式。

## 4.8 练习

本章涵盖内容的练习题可以在配套的练习册仓库<sup>21</sup>中的“有效数据可视化”部分找到。你可以通过点击“launch binder”按钮在浏览器中启动交互式版本的练习册。你也可以通过点击“view worksheet”预览非交互式版本。如果你决定下载练习册并在自己的机器上运行，请确保遵循[第13章](https://worksheets.python.datasciencebook.ca)中找到的计算机设置说明。这将确保练习册提供的自动反馈和指导能够按预期工作。

## 4.9 附加资源

- altair 文档<sup>22</sup> [VanderPlas et al., 2018] 是你想了解更多关于本章函数、可用完整参数集以及其他相关函数时应该查阅的地方。
- *数据可视化基础*<sup>23</sup> [Wilke, 2019] 包含了大量关于设计有效可视化效果的信息。它不特定于任何特定的编程语言或库。如果你想提高自己的可视化技能，这是下一个应该查阅的地方。
- *利用Python进行数据分析*<sup>25</sup> [McKinney, 2012] 的日期和时间<sup>24</sup>章节是你想了解 `date` 和 `time` 时应该查阅的地方，包括如何创建它们，以及如何使用它们来有效处理时间间隔等。

# 5 分类 I：训练与预测

## 5.1 概述

在前面的章节中，我们只关注描述性和探索性数据分析问题。本章和下一章将共同构成我们首次尝试回答关于数据的*预测性*问题。具体来说，我们将关注*分类*，即使用一个或多个变量来预测感兴趣的分类变量的值。本章将涵盖分类的基础知识，如何预处理数据使其适合在分类器中使用，以及如何使用我们观察到的数据进行预测。下一章将重点讨论如何评估分类器预测的准确性，以及如何（在可能的情况下）改进分类器以最大化其准确性。

## 5.2 章节学习目标

在本章结束时，读者将能够做到以下几点：

- 识别适合使用分类器进行预测的情况。
- 描述什么是训练数据集以及它在分类中如何使用。
- 解释分类器的输出。
- 当有两个预测变量时，手动计算图上点之间的直线（欧几里得）距离。
- 解释K近邻分类算法。
- 使用 `scikit-learn` 在Python中执行K近邻分类。
- 使用 `scikit-learn` 中的方法作为预处理步骤来中心化、缩放、平衡和填充数据。
- 使用 `make_pipeline` 将预处理和模型训练组合成一个 `Pipeline`。

## 5.3 分类问题

在许多情况下，我们希望根据当前情况以及过去的经验进行预测。例如，医生可能想根据患者的症状和医生过去的经验来诊断患者是患病还是健康；电子邮件提供商可能想根据电子邮件的文本和过去的电子邮件文本数据将给定电子邮件标记为“垃圾邮件”或“非垃圾邮件”；或者信用卡公司可能想根据当前购买的物品、金额和地点以及过去的购买记录来预测一次购买是否是欺诈性的。所有这些任务都是**分类**的例子，即根据观察值的其他变量（有时称为*特征*）为其预测一个分类类别（有时称为*标签*）。

通常，分类器将一个没有已知类别（例如，一个新患者）的观察值分配到一个类别（例如，患病或健康），这是基于它与我们已知类别的其他观察值（例如，已知疾病和症状的先前患者）的相似程度。这些我们用作预测基础的已知类别的观察值称为**训练集**；这个名称来源于我们使用这些数据来训练或教导我们的分类器。一旦训练完成，我们就可以使用分类器对类别未知的新数据进行预测。

有许多可能的方法可以用来预测观察值的分类类别/标签。在本书中，我们将重点关注广泛使用的**K近邻**算法 [Cover and Hart, 1967; Fix and Hodges, 1951]。在你未来的学习中，你可能会遇到决策树、支持向量机（SVM）、逻辑回归、神经网络等；关于从哪里开始学习这些其他方法，请参阅下一章末尾的附加资源部分。值得一提的是，基本分类问题有许多变体。例如，我们关注的是只涉及两个类别的**二元分类**设置（例如，诊断为健康或患病），但你也可能遇到涉及两个以上类别的多类别分类问题（例如，诊断为健康、支气管炎、肺炎或普通感冒）。

## 5.4 探索数据集

在本章及下一章中，我们将研究一个由威廉·H·沃尔伯格博士、W·尼克·斯特里特和奥尔维·L·曼加萨里安创建的数字化乳腺癌图像特征数据集¹ [Street et al., 1993]。数据集中的每一行代表一个肿瘤样本的图像，包括诊断结果（良性或恶性）以及其他多项测量指标（细胞核纹理、周长、面积等）。每张图像的诊断均由医生完成。

与所有数据分析一样，我们首先需要提出一个明确的问题。这里的问题是*预测性*的：我们能否利用现有的肿瘤图像测量数据，来预测未来一张（诊断未知的）肿瘤图像显示的是良性还是恶性肿瘤？回答这个问题很重要，因为传统的、非数据驱动的肿瘤诊断方法相当主观，且依赖于诊断医生的技能和经验。此外，良性肿瘤通常不危险；细胞停留在原位，肿瘤在变得很大之前就会停止生长。相比之下，恶性肿瘤的细胞会侵犯周围组织并扩散到邻近器官，造成严重损害 [Stanford Health Care, 2021]。因此，快速准确地诊断肿瘤类型以指导患者治疗至关重要。

### 5.4.1 加载癌症数据

我们的第一步是加载、整理数据，并通过可视化进行探索，以便更好地理解我们正在处理的数据。我们首先加载分析所需的 `pandas` 和 `altair` 包。

```
import pandas as pd
import altair as alt
```

在这种情况下，包含乳腺癌数据集的文件是一个带有表头的 `.csv` 文件。我们将使用不带额外参数的 `read_csv` 函数，然后检查其内容：

```
cancer = pd.read_csv("data/wdbc.csv")
cancer
```

| | ID | Class | Radius | Texture | Perimeter | Area | Smoothness |
|---|---|---|---|---|---|---|---|
| 0 | 842302 | M | 1.096100 | -2.071512 | 1.268817 | 0.983510 | 1.567087 |
| 1 | 842517 | M | 1.828212 | -0.353322 | 1.684473 | 1.907030 | -0.826235 |
| 2 | 84300903 | M | 1.578499 | 0.455786 | 1.565126 | 1.557513 | 0.941382 |
| 3 | 84348301 | M | -0.768233 | 0.253509 | -0.592166 | -0.763792 | 3.280667 |
| 4 | 84358402 | M | 1.748758 | -1.150804 | 1.775011 | 1.824624 | 0.280125 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 564 | 926424 | M | 2.109139 | 0.720838 | 2.058974 | 2.341795 | 1.040926 |
| 565 | 926682 | M | 1.703356 | 2.083301 | 1.614511 | 1.722326 | 0.102368 |
| 566 | 926954 | M | 0.701667 | 2.043775 | 0.672084 | 0.577445 | -0.839745 |
| 567 | 927241 | M | 1.836725 | 2.334403 | 1.980781 | 1.733693 | 1.524426 |
| 568 | 92751 | B | -1.806811 | 1.220718 | -1.812793 | -1.346604 | -3.109349 |

| Compactness | Concavity | Concave_Points | Symmetry | Fractal_Dimension |
|---|---|---|---|---|
| 3.280628 | 2.650542 | 2.530249 | 2.215566 | 2.253764 |
| -0.486643 | -0.023825 | 0.547662 | 0.001391 | -0.867889 |
| 1.052000 | 1.362280 | 2.035440 | 0.938859 | -0.397658 |
| 3.399917 | 1.914213 | 1.450431 | 2.864862 | 4.906602 |
| 0.538866 | 1.369806 | 1.427237 | -0.009552 | -0.561956 |
| ... | ... | ... | ... | ... |
| 564 | 0.218868 | 1.945573 | 2.318924 | -0.312314 | -0.930209 |
| 565 | -0.017817 | 0.692434 | 1.262558 | -0.217473 | -1.057681 |
| 566 | -0.038646 | 0.046547 | 0.105684 | -0.808406 | -0.894800 |
| 567 | 3.269267 | 3.294046 | 2.656528 | 2.135315 | 1.042778 |
| 568 | -1.149741 | -1.113893 | -1.260710 | -0.819349 | -0.560539 |

[569 行 x 12 列]

### 5.4.2 描述癌症数据集中的变量

乳腺肿瘤可以通过*活检*来诊断，这是一个从身体中取出组织并检查是否存在疾病的过程。传统上，这些手术相当具有侵入性；而现代方法，如用于收集本数据集的细针穿刺，只提取少量组织，侵入性较小。基于为本数据集收集的每个乳腺组织样本的数字图像，对图像中每个细胞核测量了十个不同的变量（见下方变量列表的第3-12项），然后记录了每个变量在所有细胞核上的平均值。作为数据准备的一部分，这些值已经过*标准化（中心化和缩放）*；我们将在本章后面讨论这意味着什么以及为什么这样做。此外，每张图像都被赋予了一个唯一的ID和医生的诊断。因此，本数据集中每张图像的总变量集为：

1.  ID：识别码
2.  Class：诊断结果（M = 恶性 或 B = 良性）
3.  Radius：从中心到边界点的距离的平均值
4.  Texture：灰度值的标准差
5.  Perimeter：周围轮廓的长度
6.  Area：轮廓内的面积
7.  Smoothness：半径长度的局部变化
8.  Compactness：周长平方与面积的比值
9.  Concavity：轮廓凹陷部分的严重程度
10. Concave Points：轮廓凹陷部分的数量
11. Symmetry：细胞核镜像后的相似程度
12. Fractal Dimension：衡量边界“粗糙度”的指标

下面我们使用 `info` 方法预览数据框。当列很多时，此方法可以使数据检查更容易：它只纵向打印列名（而不是横向），以及它们的数据类型和非缺失条目的数量。

```
cancer.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 569 entries, 0 to 568
Data columns (total 12 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   ID                569 non-null    int64  
 1   Class             569 non-null    object 
 2   Radius            569 non-null    float64
 3   Texture           569 non-null    float64
 4   Perimeter         569 non-null    float64
 5   Area              569 non-null    float64
 6   Smoothness        569 non-null    float64
 7   Compactness       569 non-null    float64
 8   Concavity         569 non-null    float64
 9   Concave_Points    569 non-null    float64
 10  Symmetry          569 non-null    float64
 11  Fractal_Dimension 569 non-null    float64
dtypes: float64(10), int64(1), object(1)
memory usage: 53.5+ KB
```

从上面的数据摘要中，我们可以看到 `Class` 的类型是 `object`。我们可以对 `Class` 列使用 `unique` 方法来查看该列中存在的所有唯一值。我们看到有两个诊断结果：良性，用 "B" 表示；恶性，用 "M" 表示。

```
cancer["Class"].unique()
```

```
array(['M', 'B'], dtype=object)
```

我们将使用 `replace` 方法将 "M" 重命名为 "Malignant"，将 "B" 重命名为 "Benign"，以提高分析的可读性。`replace` 方法接受一个参数：一个将旧值映射到所需新值的字典。我们将使用 `unique` 方法验证结果。

```
cancer["Class"] = cancer["Class"].replace({
    "M" : "Malignant",
    "B" : "Benign"
})

cancer["Class"].unique()
```

```
array(['Malignant', 'Benign'], dtype=object)
```

### 5.4.3 探索癌症数据

在开始建模之前，让我们先探索一下数据集。下面我们使用 `groupby` 和 `size` 方法来查找数据集中良性与恶性肿瘤观察值的数量和百分比。当与 `groupby` 配对使用时，`size` 会计算 `Class` 变量每个值的观察值数量。然后，我们通过除以总观察值数量并乘以100来计算每个组的百分比。总观察值数量等于数据框的行数，我们可以通过数据框的 `shape` 属性访问（`shape[0]` 是行数，`shape[1]` 是列数）。我们有357个（63%）良性肿瘤观察值和212个（37%）恶性肿瘤观察值。

```
100 * cancer.groupby("Class").size() / cancer.shape[0]
```

```
Class
Benign        62.741652
Malignant     37.258348
dtype: float64
```

`pandas` 包还有一个更方便的专用 `value_counts` 方法，用于计算列中每个值的出现次数。如果我们不向该方法传递任何参数，它会输出一个包含每个值出现次数的序列。如果我们传递参数 `normalize=True`，它则会打印每个值出现的比例。

```
cancer["Class"].value_counts()
```

```
Class
Benign        357
Malignant     212
Name: count, dtype: int64
```

```
cancer["Class"].value_counts(normalize=True)
```

```
Class
Benign        0.627417
Malignant     0.372583
Name: proportion, dtype: float64
```

¹https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+%28Diagnostic%29

## 5.4. 探索数据集

![](img/5b368d32226263d46af1c79e942ab764_203_0.png)

**图 5.1** 按诊断标签着色的凹度与周长散点图。

接下来，让我们绘制一个彩色散点图，以可视化周长和凹度变量之间的关系。回想一下，`altair` 的默认调色板是色盲友好的，因此我们可以继续使用它。

```
perim_concav = alt.Chart(cancer).mark_circle().encode(
    x=alt.X("Perimeter").title("Perimeter (standardized)"),
    y=alt.Y("Concavity").title("Concavity (standardized)"),
    color=alt.Color("Class").title("Diagnosis")
)
perim_concav
```

在图 5.1 中，我们可以看到恶性观察点通常落在绘图区域的右上角。相比之下，良性观察点通常落在绘图的左下角。换句话说，良性观察点往往具有较低的凹度和周长值，而恶性观察点则往往具有较大的值。假设我们获得了一个不在当前数据集中的新观察点，该点测量了所有变量，但没有标签（即，一张没有医生对肿瘤类别诊断的图像）。我们可以计算其标准化的周长和凹度值，假设结果为 1 和 1。我们能否利用这些信息将该观察点分类为良性或恶性？根据散点图，你会如何分类这个新观察点？如果标准化的凹度和周长值分别为 1 和 1，该点将位于恶性点橙色云团的中间，因此我们可能会将其分类为恶性。基于我们的可视化，似乎有可能对诊断未知的肿瘤图像的 `Class` 变量（即诊断结果）做出准确的预测。

## 5.5 K近邻分类

为了在实践中实际对新观察点进行预测，我们需要一个分类算法。在本书中，我们将使用 K近邻分类算法。为了预测新观察点的标签（这里，将其分类为良性或恶性），K近邻分类器通常在训练集中找到 $K$ 个“最近”或“最相似”的观察点，然后使用它们的诊断结果来预测新观察点的诊断。$K$ 是一个我们必须预先选择的数字；目前，我们将假设有人已经为我们选择了 $K$。我们将在下一章介绍如何自己选择 $K$。

为了说明 K近邻分类的概念，我们将通过一个例子来讲解。假设我们有一个新观察点，其标准化周长为 2.0，标准化凹度为 4.0，其诊断类别“Class”未知。这个新观察点在图 5.2 中用红色菱形点表示。

图 5.3 显示，离这个新观察点最近的点是**恶性**的，位于坐标 (2.1, 3.6)。这里的想法是，如果一个点在散点图中靠近另一个点，那么它们的周长和凹度值就相似，因此我们可能预期它们具有相同的诊断结果。

假设我们有另一个新观察点，其标准化周长为 0.2，凹度为 3.3。观察图 5.4 中的散点图，你会如何分类这个红色菱形观察点？这个新点的最近邻是一个位于 (0.2, 2.7) 的**良性**观察点。考虑到其他附近的点，这似乎是对该观察点的正确预测吗？可能不是。

为了改进预测，我们可以考虑几个邻近点，比如 $K = 3$，即离新观察点最近的三个点，来预测其诊断类别。在这三个最近的点中，我们使用*多数类*作为对新观察点的预测。如图 5.5 所示，我们看到新观察点的三个最近邻中有两个的诊断结果是恶性。因此，我们采取多数投票，将我们的新红色菱形观察点分类为恶性。

![](img/5b368d32226263d46af1c79e942ab764_205_0.png)

**图 5.2** 凹度与周长的散点图，新观察点用红色菱形表示。

![](img/5b368d32226263d46af1c79e942ab764_205_1.png)

**图 5.3** 凹度与周长的散点图。新观察点用红色菱形表示，并有一条线连接到其最近邻，该邻居具有恶性标签。

![](img/5b368d32226263d46af1c79e942ab764_206_0.png)

**图 5.4** 凹度与周长的散点图。新观察点用红色菱形表示，并有一条线连接到其最近邻，该邻居具有良性标签。

![](img/5b368d32226263d46af1c79e942ab764_206_1.png)

**图 5.5** 凹度与周长的散点图，包含三个最近邻。

这里我们选择了 $K = 3$ 个最近的观察点，但 $K = 3$ 并没有什么特别之处。我们本可以使用 $K = 4, 5$ 或更多（尽管我们可能希望选择一个奇数以避免平局）。我们将在下一章讨论更多关于选择 $K$ 的内容。

### 5.5.1 点之间的距离

我们使用*直线距离*（我们通常简称为*距离*）来决定哪些点是离我们新观察点最近的 $K$ 个点。假设有两个观察点 $a$ 和 $b$，每个都有两个预测变量 $x$ 和 $y$。用 $a_x$ 和 $a_y$ 表示观察点 $a$ 的变量 $x$ 和 $y$ 的值；$b_x$ 和 $b_y$ 对观察点 $b$ 有类似的定义。那么，观察点 $a$ 和 $b$ 在 x-y 平面上的直线距离可以使用以下公式计算：

$$\text{距离} = \sqrt{(a_x - b_x)^2 + (a_y - b_y)^2}$$

为了找到离我们新观察点最近的 $K$ 个邻居，我们计算该新观察点到训练数据中每个观察点的距离，然后选择对应于 $K$ 个*最小*距离值的 $K$ 个观察点。例如，假设我们想使用 $K = 5$ 个邻居来分类一个周长为 0.0、凹度为 3.5 的新观察点，该点在图 5.6 中显示为红色菱形。让我们计算我们的新点与训练集中每个观察点之间的距离，以找到离我们新点最近的 $K = 5$ 个邻居。你将在下面的代码中看到，我们使用上述公式计算直线距离：我们对两个观察点的周长和凹度坐标差值进行平方，将平方差相加，然后取平方根。为了找到 $K = 5$ 个最近邻，我们将使用 `pandas` 中的 `nsmallest` 函数。

```
new_obs_Perimeter = 0
new_obs_Concavity = 3.5
cancer["dist_from_new"] = (
    (cancer["Perimeter"] - new_obs_Perimeter) ** 2
    + (cancer["Concavity"] - new_obs_Concavity) ** 2
) ** (1/2)
cancer.nsmallest(5, "dist_from_new")[[
    "Perimeter",
    "Concavity",
    "Class",
    "dist_from_new"
]]
```

| | Perimeter | Concavity | Class | dist_from_new |
|---|---|---|---|---|
| 112 | 0.241202 | 2.653051 | Benign | 0.880626 |
| 258 | 0.750277 | 2.870061 | Malignant | 0.979663 |
| 351 | 0.622700 | 2.541410 | Malignant | 1.143088 |
| 430 | 0.416930 | 2.314364 | Malignant | 1.256806 |
| 152 | -1.160091 | 4.039155 | Benign | 1.279258 |

![](img/5b368d32226263d46af1c79e942ab764_208_0.png)

**图 5.6** 凹度与周长的散点图，新观察点用红色菱形表示。

在表 5.1 中，我们详细展示了如何计算训练数据中 5 个最近邻的 `dist_from_new` 变量（到新观察点的距离）。

**表 5.1** 评估新观察点到其 5 个最近邻的距离

| Perimeter | Concavity | Distance | Class |
|---|---|---|---|
| 0.24 | 2.65 | $\sqrt{(0 - 0.24)^2 + (3.5 - 2.65)^2} = 0.88$ | Benign |
| 0.75 | 2.87 | $\sqrt{(0 - 0.75)^2 + (3.5 - 2.87)^2} = 0.98$ | Malignant |
| 0.62 | 2.54 | $\sqrt{(0 - 0.62)^2 + (3.5 - 2.54)^2} = 1.14$ | Malignant |
| 0.42 | 2.31 | $\sqrt{(0 - 0.42)^2 + (3.5 - 2.31)^2} = 1.26$ | Malignant |
| -1.16 | 4.04 | $\sqrt{(0 - (-1.16))^2 + (3.5 - 4.04)^2} = 1.28$ | Benign |

计算结果表明，离我们新观察点最近的 5 个邻居中有 3 个是恶性的；由于这是多数，我们将新观察点分类为恶性。这 5 个邻居在图 5.7 中被圈出。

### 5.5.2 超过两个解释变量

尽管上述描述针对的是两个预测变量，但当你有更高

### 5.5.3 K近邻算法总结

为了使用K近邻分类器对新的观测值进行分类，我们需要执行以下步骤：

1.  计算新观测值与训练集中每个观测值之间的距离。
2.  找出对应于$K$个最小距离的$K$行数据。
3.  根据邻居类别的多数投票对新观测值进行分类。

## 5.6 使用scikit-learn实现K近邻算法

我们自己用Python编写K近邻算法可能会变得复杂，特别是当我们想要处理多类别、超过两个变量，或者为多个新观测值预测类别时。幸运的是，在Python中，K近邻算法已在`scikit-learn` Python包 [Buitinck et al., 2013] 中实现，该包还包含了许多你将在本书及后续章节中遇到的其他模型。使用`scikit-learn`包（在Python中名为`sklearn`）中的函数将有助于保持我们的代码简洁、可读且准确；我们自己需要编写的代码越少，可能犯的错误就越少。在开始使用K近邻之前，我们需要通过`set_config`函数告诉`sklearn`包，我们更喜欢使用`pandas`数据框而不是普通数组。

> 注意：你会在下面的代码中注意到一种新的函数导入方式：`from ... import ...`。这让我们可以从`sklearn`中*仅*导入`set_config`，然后无需任何包前缀即可调用`set_config`。在本章及后续章节中，我们将广泛使用`from`来导入函数，以避免scikit-learn中那些会使代码显得冗长的名称（例如`sklearn.neighbors.KNeighborsClassifier`，它有38个字符！）。

```python
from sklearn import set_config

# Output dataframes instead of arrays
set_config(transform_output="pandas")
```

我们现在可以开始使用K近邻了。第一步是从`sklearn.neighbors`模块导入`KNeighborsClassifier`。

```python
from sklearn.neighbors import KNeighborsClassifier
```

让我们逐步了解如何使用`KNeighborsClassifier`执行K近邻分类。我们将使用上面的`cancer`数据集，以周长和凹度作为预测变量，$K = 5$个邻居来构建分类器。然后，我们将使用该分类器预测一个周长为0、凹度为3.5、诊断标签未知的新观测值的诊断标签。让我们选出所需的两个预测变量和类别标签，并将它们存储为`cancer_train`：

```python
cancer_train = cancer[["Class", "Perimeter", "Concavity"]]
cancer_train
```

```
          Class  Perimeter  Concavity
0     Malignant   1.268817   2.650542
1     Malignant   1.684473  -0.023825
2     Malignant   1.565126   1.362280
3     Malignant  -0.592166   1.914213
4     Malignant   1.775011   1.369806
..          ...        ...        ...
564   Malignant   2.058974   1.945573
565   Malignant   1.614511   0.692434
566   Malignant   0.672084   0.046547
567   Malignant   1.980781   3.294046
568      Benign  -1.812793  -1.113893

[569 rows x 3 columns]
```

接下来，我们通过创建一个`KNeighborsClassifier`实例来创建一个用于K近邻分类的*模型对象*，并指定我们希望使用$K = 5$个邻居；我们将在下一章讨论如何选择$K$。

> **注意：** 你可以指定`weights`参数来控制邻居在对新观测值进行分类时如何投票。默认值是"uniform"，即如上所述，$K$个最近邻中的每一个都恰好获得1票。其他选择（对每个邻居的投票赋予不同的权重）可以在scikit-learn网站上找到。

```python
knn = KNeighborsClassifier(n_neighbors=5)
knn
```

```
KNeighborsClassifier()
```

为了在乳腺癌数据上拟合模型，我们需要在模型对象上调用`fit`。`x`参数用于指定预测变量的数据，而`y`参数用于指定响应变量的数据。因此，在下面的代码中，我们设置`X=cancer_train[["Perimeter", "Concavity"]]`和`y=cancer_train["Class"]`，以指定`Class`是响应变量（我们想要预测的变量），而`Perimeter`和`Concavity`都将用作预测变量。注意，`fit`函数从外部看可能似乎没做什么，但它实际上承担了训练K近邻模型的所有繁重工作，并修改了`knn`模型对象。

```python
knn.fit(X=cancer_train[["Perimeter", "Concavity"]], y=cancer_train["Class"]);
```

使用`fit`函数后，我们可以通过在分类器对象上调用`predict`并传入新观测值本身，来对新观测值进行预测。如上所述，当我们手动运行K近邻分类算法时，`knn`模型对象将新观测值分类为"Malignant"。注意，`predict`函数输出一个包含模型预测结果的`array`；实际上，你可以使用`predict`函数同时进行多次预测，这就是为什么输出存储为`array`的原因。

```python
new_obs = pd.DataFrame({"Perimeter": [0], "Concavity": [3.5]})
knn.predict(new_obs)
```

```
array(['Malignant'], dtype=object)
```

这个预测的恶性标签是该观测值的实际类别吗？嗯，我们不知道，因为我们没有这个观测值的诊断结果——这正是我们试图预测的。分类器的预测不一定正确，但在下一章中，我们将学习量化我们认为预测有多准确的方法。

## 5.7 使用 scikit-learn 进行数据预处理

### 5.7.1 中心化与缩放

在使用 K 近邻分类时，每个变量的*尺度*（即其大小和值范围）很重要。由于分类器通过识别最近的观测点来预测类别，任何具有大尺度的变量都会比具有小尺度的变量产生大得多的影响。但仅仅因为一个变量具有大尺度*并不意味着*它对于做出准确预测更重要。例如，假设你有一个包含两个特征的数据集：薪水（以美元计）和受教育年限，你想预测相应的工作类型。当我们计算邻居距离时，1000 美元的差异与 10 年受教育年限的差异相比是巨大的。但对于我们概念上的理解和问题的回答，情况恰恰相反；10 年受教育年限与 1000 美元年薪的差异相比是巨大的。

在许多其他预测模型中，每个变量的*中心*（例如，其均值）也很重要。例如，如果我们有一个以开尔文度为单位测量温度的数据集，以及同一个以摄氏度为单位测量温度的数据集，这两个变量将相差一个 273 的常数偏移（尽管它们包含完全相同的信息）。同样，在我们假设的工作分类示例中，我们可能会看到薪水变量的中心在数万，而受教育年限变量的中心在个位数。虽然这不会影响 K 近邻分类算法，但这种大的偏移可能会改变使用许多其他预测模型的结果。

为了缩放和中心化我们的数据，我们需要找到变量的*均值*（平均值，量化一组数字的“中心”值）和*标准差*（量化数值分散程度的数字）。对于变量的每个观测值，我们减去均值（即中心化变量）并除以标准差（即缩放变量）。当我们这样做时，数据被称为*标准化*，数据集中的所有变量的均值将为 0，标准差将为 1。为了说明标准化对 K 近邻算法可能产生的影响，我们将读入原始的、未标准化的威斯康星乳腺癌数据集；到目前为止，我们一直使用的是该数据集的标准化版本。我们将应用与之前相同的初始整理步骤，为了简单起见，我们只使用 `Area`、`Smoothness` 和 `Class` 变量：

```python
unscaled_cancer = pd.read_csv("data/wdbc_unscaled.csv")[["Class", "Area",
    "Smoothness"]]
unscaled_cancer["Class"] = unscaled_cancer["Class"].replace({
    "M" : "Malignant",
    "B" : "Benign"
})
unscaled_cancer
```

| | Class | Area | Smoothness |
|---|---|---|---|
| 0 | Malignant | 1001.0 | 0.11840 |
| 1 | Malignant | 1326.0 | 0.08474 |
| 2 | Malignant | 1203.0 | 0.10960 |
| 3 | Malignant | 386.1 | 0.14250 |
| 4 | Malignant | 1297.0 | 0.10030 |
| .. | ... | ... | ... |
| 564 | Malignant | 1479.0 | 0.11100 |
| 565 | Malignant | 1261.0 | 0.09780 |
| 566 | Malignant | 858.1 | 0.08455 |
| 567 | Malignant | 1265.0 | 0.11780 |
| 568 | Benign | 181.0 | 0.05263 |

[569 行 x 3 列]

查看上面未缩放和未中心化的数据，你可以看到面积测量值之间的差异远大于平滑度测量值之间的差异。这会影响预测吗？为了找出答案，我们将为刚刚加载的未标准化数据和该数据的标准化版本创建这两个预测变量（按诊断结果着色）的散点图。但首先，我们需要使用 `scikit-learn` 对 `unscaled_cancer` 数据集进行标准化。

`scikit-learn` 框架在 `preprocessing` 模块<sup>5</sup>中提供了一系列用于操作数据的*预处理器*。这里我们将使用 `StandardScaler` 转换器来标准化 `unscaled_cancer` 数据中的预测变量。为了告诉 `StandardScaler` 要标准化哪些变量，我们使用 `make_column_transformer`<sup>7</sup> 函数将其包装在 `ColumnTransformer`<sup>6</sup> 对象中。`ColumnTransformer` 对象还允许同时使用多个预处理器，这在你想对每个预测变量应用不同的预处理时特别方便。`make_column_transformer` 函数的主要参数是一个 (1) 预处理器和 (2) 你想应用该预处理器的列的配对序列。在当前情况下，我们只有一个 `StandardScaler` 预处理器要应用于 `Area` 和 `Smoothness` 列。

<sup>5</sup> https://scikit-learn.org/stable/modules/preprocessing.html
<sup>6</sup> https://scikit-learn.org/stable/modules/generated/sklearn.compose.ColumnTransformer.html#sklearn.compose.ColumnTransformer
<sup>7</sup> https://scikit-learn.org/stable/modules/generated/sklearn.compose.make_column_transformer.html#sklearn.compose.make_column_transformer

```python
from sklearn.preprocessing import StandardScaler
from sklearn.compose import make_column_transformer

preprocessor = make_column_transformer(
    (StandardScaler(), ["Area", "Smoothness"]),
)
preprocessor
```

```
ColumnTransformer(transformers=[('standardscaler', StandardScaler(),
                                ['Area', 'Smoothness'])])
```

你可以看到预处理器包含一个应用于 Area 和 Smoothness 列的单一标准化步骤。请注意，这里我们通过单独的名称指定了要应用预处理步骤的列；当有许多预测变量时，这种方法可能变得相当困难。我们可以使用 make_column_selector<sup>8</sup> 函数来代替单独写出列名。例如，如果我们想标准化所有数值预测变量，我们将使用 make_column_selector 并指定 dtype_include 参数为 "number"。这将创建一个与我们之前创建的等效的预处理器。

```python
from sklearn.compose import make_column_selector

preprocessor = make_column_transformer(
    (StandardScaler(), make_column_selector(dtype_include="number")),
)
preprocessor
```

```
ColumnTransformer(transformers=[('standardscaler', StandardScaler(),
                                <sklearn.compose._column_transformer.make_
                                column_selector object at 0x7f667429b910>)])
```

我们现在准备标准化 unscaled_cancer 数据框中的数值预测列。这分两步进行。我们首先使用 fit 函数计算应用标准化所需的值（每个变量的均值和标准差），将 unscaled_cancer 数据作为参数传递。然后我们使用 transform 函数实际应用标准化。使用两个步骤——fit 和 transform——来标准化数据可能看起来有点不必要。然而，我们这样做是为了在 transform 步骤中可以指定不同的数据集（如果需要的话）。这使我们能够使用一个数据集计算标准化所需的量，然后将该标准化应用于另一个数据集。

```python
preprocessor.fit(unscaled_cancer)
scaled_cancer = preprocessor.transform(unscaled_cancer)
scaled_cancer
```

<sup>8</sup> https://scikit-learn.org/stable/modules/generated/sklearn.compose.make_column_selector.html#sklearn.compose.make_column_selector

| | standardscaler__Area | standardscaler__Smoothness |
|---|---|---|
| 0 | 0.984375 | 1.568466 |
| 1 | 1.908708 | -0.826962 |
| 2 | 1.558884 | 0.942210 |
| 3 | -0.764464 | 3.283553 |
| 4 | 1.826229 | 0.280372 |
| .. | ... | ... |
| 564 | 2.343856 | 1.041842 |
| 565 | 1.723842 | 0.102458 |
| 566 | 0.577953 | -0.840484 |
| 567 | 1.735218 | 1.525767 |
| 568 | -1.347789 | -3.112085 |

[569 行 x 2 列]

看起来我们的 Smoothness 和 Area 变量已经被标准化了。太好了！但关于新的 scaled_cancer 数据框，有两件重要的事情需要注意。首先，它只保留了输入到 transform 的列（这里是 unscaled_cancer）中应用了预处理步骤的列。我们使用 make_column_transformer 构建的 ColumnTransformer 的默认行为是丢弃剩余的列。这个默认行为与 sklearn 的其余部分配合得很好（我们将在下面的第 5.8 节中看到），但对于可视化预处理的结果，保留原始数据框中的其他列（例如这里的 Class 变量）可能很有用。要保留其他列，我们需要在 make_column_transformer 函数中将 remainder 参数设置为 "passthrough"。此外，你可以看到新的列名——"standardscaler__Area" 和 "standardscaler__Smoothness"——包含了由下划线分隔的预处理步骤名称。这个默认行为在 sklearn 中很有用，因为我们有时想对同一列应用多个不同的预处理步骤；但同样，对于可视化，保留原始列名可能很有用。要保留原始列名，我们需要将 verbose_feature_names_out 参数设置为 False。

> 注意：仅在你想检查预处理步骤的结果时才指定 remainder 和 verbose_feature_names_out 参数。在大多数情况下，你应该将这些参数保留为默认值。

```python
preprocessor_keep_all = make_column_transformer(
    (StandardScaler(), make_column_selector(dtype_include="number")),
    remainder="passthrough",
    verbose_feature_names_out=False
)
preprocessor_keep_all.fit(unscaled_cancer)
scaled_cancer_all = preprocessor_keep_all.transform(unscaled_cancer)
scaled_cancer_all
```

| | 面积 | 平滑度 | 类别 |
|---|---|---|---|
| 0 | 0.984375 | 1.568466 | 恶性 |
| 1 | 1.908708 | -0.826962 | 恶性 |
| 2 | 1.558884 | 0.942210 | 恶性 |
| 3 | -0.764464 | 3.283553 | 恶性 |
| 4 | 1.826229 | 0.280372 | 恶性 |
| ... | ... | ... | ... |
| 564 | 2.343856 | 1.041842 | 恶性 |
| 565 | 1.723842 | 0.102458 | 恶性 |
| 566 | 0.577953 | -0.840484 | 恶性 |
| 567 | 1.735218 | 1.525767 | 恶性 |
| 568 | -1.347789 | -3.112085 | 良性 |

[569 行 x 3 列]

你可能会想，为什么我们要费这么大劲仅仅是为了对变量进行中心化和缩放。我们难道不能在构建K近邻模型之前，手动对`Area`和`Smoothness`变量进行缩放和中心化吗？从技术上讲，*可以*；但这样做容易出错。特别是，我们可能会在预测时意外忘记应用相同的中心化/缩放，或者意外应用与训练时*不同*的中心化/缩放。正确使用`ColumnTransformer`有助于保持我们的代码简洁、可读且无错误。此外，请注意，只有在你想自己检查预处理步骤的结果时，才需要对预处理器使用`fit`和`transform`。你将在[第5.8节](https://example.com)中进一步看到，`scikit-learn`提供了工具来自动简化预处理器和模型，这样你就可以根据需要对`Pipeline`调用`fit`和`transform`，而无需额外的编码工作。

[图5.9](https://example.com)并排显示了两个散点图——一个用于`unscaled_cancer`，一个用于`scaled_cancer`。每个图都标注了相同的新的观测点及其$K = 3$个最近邻。在原始未标准化的数据图中，你可以看到三个最近邻的选择有些奇怪。特别是，这些“邻居”在视觉上完全位于良性观测点的云团内，并且这些邻居几乎都与新的观测点垂直对齐（这就是为什么在这个图上看起来只有一条黑线）。[图5.10](https://example.com)显示了未标准化图中该区域的特写。在这里，最近邻的计算被尺度大得多的面积变量所主导。[图5.9](https://example.com)中右侧的标准化数据图显示了更直观合理的最近邻选择。因此，当我们使用预测算法时，标准化数据可以以重要的方式改变结果。标准化数据应该是你在预测建模之前进行的预处理的一部分，你应该始终仔细思考你的问题领域以及是否需要标准化数据。

## 5.7. 使用SCIKIT-LEARN进行数据预处理

![](img/5b368d32226263d46af1c79e942ab764_219_0.png)

**图5.9** 使用未标准化和标准化数据的K = 3最近邻比较。

![](img/5b368d32226263d46af1c79e942ab764_219_1.png)

**图5.10** 未标准化数据的三个最近邻特写。

### 5.7.2 平衡

分类器数据集中的另一个潜在问题是*类别不平衡*，即一个标签比另一个标签常见得多。由于像K近邻算法这样的分类器使用附近点的标签来预测新点的标签，如果总体上某个标签的数据点多得多，那么算法通常更有可能选择该标签（即使数据的“模式”表明并非如此）。类别不平衡实际上是一个相当常见且重要的问题：从罕见疾病诊断到恶意电子邮件检测，有许多情况下需要识别的“重要”类别（疾病存在、恶意电子邮件）比“不重要”类别（无疾病、正常电子邮件）罕见得多。

为了更好地说明这个问题，让我们重新审视缩放后的乳腺癌数据`cancer`；只是现在我们将移除许多恶性肿瘤的观测点，模拟如果癌症很罕见时数据会是什么样子。我们将通过仅从恶性组中选择3个观测点，并保留所有良性观测点来实现这一点。我们使用`.head()`方法选择这3个观测点，该方法接受从顶部选择的行数。然后，我们将使用`pandas`的`concat`<sup>9</sup>函数将两个过滤后的数据框重新粘合在一起。`concat`函数沿一个轴*连接*数据框。默认情况下，它沿`axis=0`垂直连接数据框，生成一个*更高*的数据框，这正是我们这里想要做的。如果我们想水平连接以产生一个*更宽*的数据框，我们将指定`axis=1`。新的不平衡数据如图5.11所示，我们使用`value_counts`函数打印类别的计数。

```python
rare_cancer = pd.concat((
    cancer[cancer["Class"] == "Benign"],
    cancer[cancer["Class"] == "Malignant"].head(3)
))

rare_plot = alt.Chart(rare_cancer).mark_circle().encode(
    x=alt.X("Perimeter").title("Perimeter (standardized)"),
    y=alt.Y("Concavity").title("Concavity (standardized)"),
    color=alt.Color("Class").title("Diagnosis")
)
rare_plot
```

```python
rare_cancer["Class"].value_counts()
```

```
Class
Benign       357
Malignant      3
Name: count, dtype: int64
```

<sup>9</sup>https://pandas.pydata.org/docs/reference/api/pandas.concat.html

![](img/5b368d32226263d46af1c79e942ab764_221_0.png)

**图5.11** 不平衡数据。

假设我们现在决定在K近邻分类中使用$K = 7$。由于只有3个恶性肿瘤的观测点，分类器将*总是预测肿瘤是良性的，无论其凹度和周长如何*。这是因为在7个观测点的多数投票中，最多有3个是恶性的（我们总共有3个恶性观测点），所以至少有4个必须是良性的，而良性票将总是获胜。例如，图5.12显示了当一个新的肿瘤观测点与训练数据中标记为恶性的三个观测点非常接近时会发生什么。

图5.13显示了如果我们设置每个区域的背景颜色为K近邻分类器在该位置对新观测点做出的预测时会发生什么。我们可以看到决策总是“良性”，对应于蓝色。

尽管问题很简单，但以统计上合理的方式解决它实际上相当微妙，仔细处理需要比本教材涵盖的更多细节和数学知识。就目前而言，通过*过采样*稀有类别来重新平衡数据就足够了。换句话说，我们将在数据集中多次复制稀有观测点，以赋予它们在K近邻算法中更大的投票权。为了做到这一点，我们将首先通过过滤将类别分离到各自的数据框中。然后，我们将对稀有类别的数据框使用`sample`方法，将`Malignant`观测点的数量增加到与良性观测点的数量相同。我们将`n`参数设置为我们想要的恶性观测点数量，并设置`replace=True`表示我们进行有放回抽样。最后，我们使用`value_counts`方法查看我们的类别现在是否平衡。注意`sample`随机选择要复制的数据；我们将在第6章中学习更多关于在数据分析中正确处理随机性的知识。

![](img/5b368d32226263d46af1c79e942ab764_222_0.png)

**图5.12** 不平衡数据，突出显示了新观测点的7个最近邻。

![](img/5b368d32226263d46af1c79e942ab764_222_1.png)

**图5.13** 不平衡数据，背景颜色表示分类器的决策，点代表标记的数据。

```python
malignant_cancer = rare_cancer[rare_cancer["Class"] == "Malignant"]
benign_cancer = rare_cancer[rare_cancer["Class"] == "Benign"]
malignant_cancer_upsample = malignant_cancer.sample(
    n=benign_cancer.shape[0], replace=True
)
upsampled_cancer = pd.concat((malignant_cancer_upsample, benign_cancer))
upsampled_cancer["Class"].value_counts()
```

```
Class
Malignant    357
Benign       357
Name: count, dtype: int64
```

现在假设我们在这个平衡数据上使用$K = 7$训练我们的K近邻分类器。图5.14显示了现在当我们设置散点图每个区域的背景颜色为K近邻分类器做出的决策时会发生什么。我们可以看到决策更加合理；当点靠近标记为恶性的点时，分类器预测为恶性肿瘤，反之，当它们更靠近良性肿瘤观测点时，则预测为良性。

### 5.7.3 缺失数据

现实数据集中最常见的问题之一是缺失数据，即某些变量的值未被记录的观测点。不幸的是，尽管很常见，但正确处理缺失数据非常具有挑战性，并且通常依赖于关于数据、环境以及数据如何收集的专家知识。缺失数据的一个典型挑战是缺失条目可能具有信息性：条目缺失这一事实本身就与其他变量的值相关。例如，来自边缘化群体的调查参与者如果担心诚实回答会带来负面后果，可能不太可能回答某些类型的问题。在这种情况下，如果我们简单地丢弃有缺失条目的数据，我们将无意中移除该群体中的许多成员，从而导致调查结论产生偏差。因此，在实际问题中忽视这个问题很容易导致误导性的分析，并产生有害影响。在本书中，我们将仅涵盖那些在缺失条目只是“随机缺失”的情况下处理缺失条目的技术，即![](img/5b368d32226263d46af1c79e942ab764_224_0.png)

**图 5.14** 上采样后的数据，背景颜色表示分类器的决策。

某些条目缺失的事实*与其他任何关于该观测的信息无关*。

让我们加载并检查一个修改过的肿瘤图像数据子集，其中包含一些缺失条目：

```
missing_cancer = pd.read_csv("data/wdbc_missing.csv")[["Class", "Radius",
    "Texture", "Perimeter"]]
missing_cancer["Class"] = missing_cancer["Class"].replace({
    "M" : "Malignant",
    "B" : "Benign"
})
missing_cancer
```

| | Class | Radius | Texture | Perimeter |
|---|---|---|---|---|
| 0 | Malignant | NaN | NaN | 1.268817 |
| 1 | Malignant | 1.828212 | -0.353322 | 1.684473 |
| 2 | Malignant | 1.578499 | NaN | 1.565126 |
| 3 | Malignant | -0.768233 | 0.253509 | -0.592166 |
| 4 | Malignant | 1.748758 | -1.150804 | 1.775011 |
| 5 | Malignant | -0.475956 | -0.834601 | -0.386808 |
| 6 | Malignant | 1.169878 | 0.160508 | 1.137124 |

回顾一下，K近邻分类通过计算到附近训练观测的直线距离来进行预测，因此需要访问训练数据中*所有*观测的*所有*变量值。那么，在存在缺失数据的情况下，我们如何进行K近邻分类呢？嗯，由于缺失条目的观测数量不多，一个选择是在构建K近邻分类器之前简单地移除这些观测。我们可以通过在处理数据之前使用`dropna`方法来实现这一点。

```
no_missing_cancer = missing_cancer.dropna()
no_missing_cancer
```

| | Class | Radius | Texture | Perimeter |
|---|---|---|---|---|
| 1 | Malignant | 1.828212 | -0.353322 | 1.684473 |
| 3 | Malignant | -0.768233 | 0.253509 | -0.592166 |
| 4 | Malignant | 1.748758 | -1.150804 | 1.775011 |
| 5 | Malignant | -0.475956 | -0.834601 | -0.386808 |
| 6 | Malignant | 1.169878 | 0.160508 | 1.137124 |

然而，当许多行都有缺失条目时，这种策略将不起作用，因为我们最终可能会丢弃太多数据。在这种情况下，另一种可能的方法是*插补*缺失条目，即根据数据集中的其他观测值填充合成值。一个合理的选择是进行*均值插补*，其中缺失条目使用每个变量中现有条目的均值来填充。为了执行均值插补，我们使用带有默认参数的`SimpleImputer`转换器，并使用`make_column_transformer`来指示哪些列需要插补。

```
from sklearn.impute import SimpleImputer

preprocessor = make_column_transformer(
    (SimpleImputer(), ["Radius", "Texture", "Perimeter"]),
    verbose_feature_names_out=False
)
preprocessor
```

```
ColumnTransformer(transformers=[('simpleimputer', SimpleImputer(),
                               ['Radius', 'Texture', 'Perimeter'])],
                  verbose_feature_names_out=False)
```

为了直观地展示均值插补的作用，让我们直接使用`fit`和`transform`函数将转换器应用于`missing_cancer`数据框。插补步骤使用其对应变量的均值来填充缺失条目。

```
preprocessor.fit(missing_cancer)
imputed_cancer = preprocessor.transform(missing_cancer)
imputed_cancer
```

| | Radius | Texture | Perimeter |
|---|---|---|---|
| 0 | 0.846860 | -0.384942 | 1.268817 |
| 1 | 1.828212 | -0.353322 | 1.684473 |
| 2 | 1.578499 | -0.384942 | 1.565126 |
| 3 | -0.768233 | 0.253509 | -0.592166 |
| 4 | 1.748758 | -1.150804 | 1.775011 |
| 5 | -0.475956 | -0.834601 | -0.386808 |
| 6 | 1.169878 | 0.160508 | 1.137124 |

许多其他缺失数据插补选项可以在scikit-learn文档<sup>10</sup>中找到。无论你决定如何在数据分析中处理缺失数据，批判性地思考背景、数据收集方式以及你正在回答的问题总是至关重要的。

## 5.8 在Pipeline中整合

scikit-learn包集合还提供了Pipeline<sup>11</sup>，这是一种将多个数据分析步骤链接在一起的方法，无需编写大量中间步骤所需的代码。为了说明整个工作流程，让我们从wdbc_unscaled.csv数据开始。首先，我们将加载数据，创建一个模型，并为数据指定一个预处理器。

```
# load the unscaled cancer data, make Class readable
unscaled_cancer = pd.read_csv("data/wdbc_unscaled.csv")
unscaled_cancer["Class"] = unscaled_cancer["Class"].replace({
    "M" : "Malignant",
    "B" : "Benign"
})
unscaled_cancer

# create the K-NN model
knn = KNeighborsClassifier(n_neighbors=7)

# create the centering / scaling preprocessor
preprocessor = make_column_transformer(
    (StandardScaler(), ["Area", "Smoothness"]),
)
```

接下来，我们使用make_pipeline<sup>12</sup>函数将这些步骤放入一个Pipeline中。make_pipeline函数接受一个数据分析中要应用的步骤列表；在本例中，我们只有预处理器和knn步骤。最后，我们在pipeline上调用fit。注意，我们不需要单独对预处理器调用fit和transform；pipeline会为我们正确处理。还要注意，当我们对pipeline调用fit时，可以将整个unscaled_cancer数据框传递给X参数，因为预处理步骤会删除除我们列出的两个变量（Area和Smoothness）之外的所有变量。对于y响应变量参数，我们像以前一样传递unscaled_cancer["Class"]序列。

```
from sklearn.pipeline import make_pipeline

knn_pipeline = make_pipeline(preprocessor, knn)
knn_pipeline.fit(
    X=unscaled_cancer,
    y=unscaled_cancer["Class"]
)
knn_pipeline
```

```
Pipeline(steps=[('columntransformer',
                 ColumnTransformer(transformers=[('standardscaler',
                                                StandardScaler(),
                                                ['Area', 'Smoothness'])])),
                ('kneighborsclassifier', KNeighborsClassifier(n_neighbors=7))])
```

像以前一样，fit对象列出了训练模型的函数。但现在fit对象还包含有关整个工作流程的信息，包括标准化预处理步骤。换句话说，当我们使用predict函数对knn_pipeline对象进行新观测的预测时，它会首先对新观测应用相同的预处理步骤。例如，我们将预测两个新观测的类别标签：一个Area = 500且Smoothness = 0.075，另一个Area = 1500且Smoothness = 0.1。

```
new_observation = pd.DataFrame({"Area": [500, 1500], "Smoothness": [0.075, 0.1]})
prediction = knn_pipeline.predict(new_observation)
prediction
```

```
array(['Benign', 'Malignant'], dtype=object)
```

分类器预测第一个观测是良性的，而第二个是恶性的。图5.15可视化了这个训练好的K近邻模型将在大量新观测上做出的预测。虽然你已经见过几次像这样的彩色预测图可视化，但我们没有包含生成它们的代码，因为它有点复杂。对于有兴趣并想挑战学习的读者，我们现在将其包含在下面。基本思想是使用numpy的meshgrid函数创建一个合成新观测的网格，预测每个观测的标签，并使用具有非常高透明度（低不透明度值）和大点半径的彩色散点图来可视化预测。看看你是否能弄清楚每一行在做什么。

> 注意：理解此代码对于后续内容不是必需的。

<sup>10</sup> https://scikit-learn.org/stable/modules/impute.html
<sup>11</sup> https://scikit-learn.org/stable/modules/generated/sklearn.pipeline.Pipeline.html?highlight=pipeline#sklearn.pipeline.Pipeline
<sup>12</sup> https://scikit-learn.org/stable/modules/generated/sklearn.pipeline.make_pipeline.html#sklearn.pipeline.make_pipeline

教科书。包含此内容是为了方便那些希望在自己的数据分析中使用类似可视化的读者。

```python
import numpy as np

# create the grid of area/smoothness vals, and arrange in a data frame
are_grid = np.linspace(
    unscaled_cancer["Area"].min() * 0.95, unscaled_cancer["Area"].max() * 1.05,
    50
)
smo_grid = np.linspace(
    unscaled_cancer["Smoothness"].min() * 0.95, unscaled_cancer["Smoothness"].max() * 1.05, 50
)
asgrid = np.array(np.meshgrid(are_grid, smo_grid)).reshape(2, -1).T
asgrid = pd.DataFrame(asgrid, columns=["Area", "Smoothness"])

# use the fit workflow to make predictions at the grid points
knnPredGrid = knn_pipeline.predict(asgrid)

# bind the predictions as a new column with the grid points
prediction_table = asgrid.copy()
prediction_table["Class"] = knnPredGrid

# plot:
# 1. the colored scatter of the original data
unscaled_plot = alt.Chart(unscaled_cancer).mark_point(
    opacity=0.6,
    filled=True,
    size=40
).encode(
    x=alt.X("Area")
        .scale(
            nice=False,
            domain=(
                unscaled_cancer["Area"].min() * 0.95,
                unscaled_cancer["Area"].max() * 1.05
            )
        ),
    y=alt.Y("Smoothness")
        .scale(
            nice=False,
            domain=(
                unscaled_cancer["Smoothness"].min() * 0.95,
                unscaled_cancer["Smoothness"].max() * 1.05
            )
        ),
    color=alt.Color("Class").title("Diagnosis")
)

# 2. the faded colored scatter for the grid points
prediction_plot = alt.Chart(prediction_table).mark_point(
    opacity=0.05,
    filled=True,
    size=300
).encode(
    x="Area",
    y="Smoothness",
    color=alt.Color("Class").title("Diagnosis")
)
unscaled_plot + prediction_plot
```

![](img/5b368d32226263d46af1c79e942ab764_229_0.png)

**图 5.15** 平滑度与面积的散点图，其中背景颜色表示分类器的决策。

## 5.9 练习

本章涵盖内容的练习题可在配套的练习册仓库<sup>13</sup>中的“分类 I：训练与预测”部分找到。你可以通过点击“launch binder”按钮在浏览器中启动交互式练习册。你也可以通过点击“view worksheet”预览非交互式版本。如果你选择下载练习册并在自己的机器上运行，请确保遵循[第 13 章](https://worksheets.python.datasciencebook.ca)中的计算机设置说明。这将确保练习册提供的自动反馈和指导能够按预期工作。

<sup>13</sup>https://worksheets.python.datasciencebook.ca

# 6 分类 II：评估与调优

## 6.1 概述

本章继续介绍通过分类进行预测建模。前一章涵盖了训练和数据预处理，本章则重点介绍如何评估分类器的性能，以及如何（在可能的情况下）改进分类器以最大化其准确性。

## 6.2 章节学习目标

在本章结束时，读者将能够：

- 描述什么是训练集、验证集和测试集，以及它们在分类中的用途。
- 将数据拆分为训练集、验证集和测试集。
- 描述什么是随机种子及其在可重复数据分析中的重要性。
- 使用 `numpy.random.seed` 函数在 Python 中设置随机种子。
- 描述并解释准确率、精确率、召回率和混淆矩阵。
- 使用测试集、单个验证集和交叉验证在 Python 中评估分类准确率、精确率和召回率。
- 在 Python 中生成混淆矩阵。
- 通过最大化估计的交叉验证准确率来选择 K 近邻分类器中的邻居数量。
- 描述欠拟合和过拟合，并将其与 K 近邻分类中的邻居数量联系起来。
- 描述 K 近邻分类算法的优缺点。

## 6.3 评估性能

![](img/5b368d32226263d46af1c79e942ab764_231_0.png)

**图 6.1** 将数据拆分为训练集和测试集。

有时我们的分类器可能会做出错误的预测。分类器不需要 100% 正确才有用，但我们不希望分类器做出太多错误的预测。我们如何衡量分类器的“好坏”？让我们重新审视乳腺癌图像数据¹ [Street et al., 1993]，并思考我们的分类器在实践中将如何使用。将对一位*新*患者的肿瘤进行活检，分析所得图像，并要求分类器判断肿瘤是良性还是恶性。这里的关键词是*新*：如果分类器能在*训练期间未见过*的数据上提供准确的预测，那么它就是“好”的，因为这表明它实际上已经学习了预测变量和响应变量之间的关系，而不仅仅是记住了各个训练数据示例的标签。但是，我们如何在不亲自去医院收集更多肿瘤图像的情况下评估我们的分类器呢？

诀窍在于将数据拆分为**训练集**和**测试集**（图 6.1），并且在构建分类器时仅使用**训练集**。然后，为了评估分类器的性能，我们首先保留**测试集**的标签，然后使用分类器预测**测试集**中的标签。如果我们的预测与**测试集**中观测值的实际标签相符，那么我们就有理由相信，我们的分类器也可能准确预测那些没有已知类别标签的新观测值的类别标签。

¹https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+%28Diagnostic%29

**注意：** 如果机器学习有一条黄金法则，那可能是：*你不能使用测试数据来构建模型。* 如果你这样做了，模型就会“提前看到”测试数据，使其看起来比实际更准确。想象一下，在预测患者的肿瘤是恶性还是良性时，高估分类器的准确性会有多糟糕。

我们究竟如何评估我们的预测与测试集中观测值的实际标签的匹配程度？一种方法是计算预测**准确率**。这是分类器做出正确预测的样本比例。为了计算这个，我们将正确预测的数量除以进行的预测总数。评估我们的预测是否与测试集中的实际标签匹配的过程如图 6.2 所示。

$$准确率 = \frac{\text{正确预测的数量}}{\text{预测总数}}$$

准确率是一种方便、通用的方法，可以用一个数字来总结分类器的性能。但仅凭预测准确率并不能说明全部情况。特别是，准确率本身只告诉我们分类器通常犯错的频率，但没有告诉我们分类器犯错的*类型*。通过额外检查**混淆矩阵**，可以获得更全面的性能视图。混淆矩阵显示了每种类型的测试集标签被正确和错误预测的数量，这为我们提供了关于分类器倾向于犯错的类型的更多细节。

![](img/5b368d32226263d46af1c79e942ab764_232_0.png)

**图 6.2** 拆分数据并计算预测准确率的过程。

表 6.1 显示了一个混淆矩阵的示例，该示例针对的是拥有 65 个观测值的测试集的肿瘤图像数据。

**表 6.1** 肿瘤图像数据的混淆矩阵示例。

| | 预测为恶性 | 预测为良性 |
|---|---|---|
| **实际为恶性** | 1 | 3 |
| **实际为良性** | 4 | 57 |

在表 6.1 的示例中，我们看到有 1 个恶性观测值被正确分类为恶性（左上角），57 个良性观测值被正确分类为良性（右下角）。然而，我们也可以看到分类器犯了一些错误：它将 3 个恶性观测值分类为良性，将 4 个良性观测值分类为恶性。该分类器的准确率约为 89%，由以下公式给出：

$$准确率 = \frac{\text{正确预测的数量}}{\text{预测总数}} = \frac{1 + 57}{1 + 57 + 4 + 3} = 0.892.$$

但我们也可以看到，分类器仅识别出 4 个恶性肿瘤中的 1 个；换句话说，它错误分类了数据集中 75% 的恶性病例。在这个例子中，错误分类一个恶性肿瘤可能是一个灾难性的错误，因为它可能导致需要治疗的患者得不到治疗。由于我们特别关注识别恶性病例，即使准确率为 89%，这个分类器也可能无法接受。

在分类问题中，更关注一个标签而不是另一个标签是很常见的。在这种情况下，我们通常将我们更感兴趣识别的标签称为*正*标签，另一个称为*负*标签。在肿瘤示例中，我们将恶性观测值称为*正*，良性观测值称为*负*。然后我们可以使用以下术语来讨论分类器可以做出的四种预测，对应于混淆矩阵中的四个条目：

- **真阳性：** 被分类为恶性的恶性观测值（表 6.1 左上角）。
- **假阳性：** 被分类为恶性的良性观测值（表 6.1 左下角）。
- **真阴性：** 被分类为良性的良性观测值（表 6.1 右下角）。
- **假阴性：** 被分类为良性的恶性观测值（表 6.1 右上角）。

一个完美的分类器将具有零假阴性和假阳性（因此，准确率为100%）。然而，实际中的分类器几乎总会犯一些错误。因此，你应该思考在你的应用中哪种错误最重要，并使用混淆矩阵来量化和报告它们。我们可以使用混淆矩阵计算两个常用的指标，即分类器的**精确率**和**召回率**。这些指标通常与准确率一起报告。*精确率*量化了分类器做出的正预测中有多少实际上是正例。直观地说，我们希望分类器具有*高*精确率：对于一个高精确率的分类器，如果它报告一个新观测值为正例，我们可以相信这个新观测值确实是正例。我们可以使用混淆矩阵中的条目来计算分类器的精确率，公式为

$$\text{精确率} = \frac{\text{正确正预测的数量}}{\text{正预测的总数}}.$$

*召回率*量化了测试集中有多少正观测值被识别为正例。直观地说，我们希望分类器具有*高*召回率：对于一个高召回率的分类器，如果测试数据中存在一个正观测值，我们可以相信分类器会找到它。我们也可以使用混淆矩阵中的条目来计算分类器的召回率，公式为

$$\text{召回率} = \frac{\text{正确正预测的数量}}{\text{测试集中正观测值的总数}}.$$

在表6.1所示的例子中，我们得到精确率和召回率分别为

$$\text{精确率} = \frac{1}{1+4} = 0.20, \quad \text{召回率} = \frac{1}{1+3} = 0.25.$$

因此，即使准确率达到89%，分类器的精确率和召回率都相对较低。在这个数据分析的背景下，召回率尤其重要：如果某人患有恶性肿瘤，我们当然希望识别出来。仅仅25%的召回率可能是不可接受的。

> **注意：** 很难同时实现高精确率和高召回率；具有高精确率的模型往往召回率较低，反之亦然。举个例子，我们可以很容易地创建一个具有*完美召回率*的分类器：只需*总是*猜测为正例。这个分类器当然会找到测试集中的每一个正观测值，但在此过程中会做出许多错误的正预测，从而精确率较低。同样，我们可以很容易地创建一个具有*完美精确率*的分类器：*从不*猜测为正例。这个分类器永远不会错误地将观测值识别为正例，但在此过程中会做出许多错误的负预测。事实上，这个分类器的召回率将为0%。当然，大多数真实的分类器都介于这两个极端之间。但这些例子表明，在其中一个类别（即存在*正*标签）是关注重点的情况下，设计分类器时必须在精确率和召回率之间进行权衡。

## 6.4 随机性与种子

从本章开始，我们的数据分析将经常涉及*随机性*的使用。每当我们需要在分析中做出公平、无偏且不受人为输入影响的决策时，我们就会使用随机性。例如，在本章中，我们需要将数据集拆分为训练集和测试集以评估我们的分类器。我们当然不想手动选择如何拆分数据，因为我们希望避免意外影响评估结果。因此，我们让Python*随机*拆分数据。在未来的章节中，我们将在许多其他方面使用随机性，例如，帮助我们从较大的数据集中选择一个小的子集，选择数据的分组等等。

然而，随机性的使用与良好数据分析实践的主要原则之一——*可重复性*——相悖。回想一下，可重复的分析每次运行都会产生相同的结果；如果我们在分析中包含随机性，我们难道不会每次得到不同的结果吗？诀窍在于，在Python（以及其他编程语言）中，随机性实际上并非随机。相反，Python使用一个*随机数生成器*，它产生一个完全由*种子值*决定的数字序列。一旦你设置了种子值，之后的一切可能*看起来*是随机的，但实际上完全可重复。只要你选择相同的种子值，你就会得到相同的结果。

让我们用一个例子来研究随机性在Python中是如何工作的。假设我们有一个包含从0到9的整数的Series对象。我们想从该列表中随机挑选10个数字，但我们希望它是可重复的。在随机挑选10个数字之前，我们调用`numpy`包中的`seed`函数，并传递任何整数作为参数。下面我们使用种子数1。此时，Python将跟踪代码中发生的所有随机性。例如，我们可以对数字序列调用`sample`方法，传递参数n=10表示我们想要10个样本。`to_list`方法将生成的Series转换为基本的Python列表，使输出更易于阅读。

```python
import numpy as np
import pandas as pd

np.random.seed(1)

nums_0_to_9 = pd.Series([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])

random_numbers1 = nums_0_to_9.sample(n=10).to_list()
random_numbers1
```

```
[2, 9, 6, 4, 0, 3, 1, 7, 8, 5]
```

你可以看到`random_numbers1`是一个包含从0到9的10个数字的列表，从所有方面看，它看起来是随机的。如果我们再次运行`sample`方法，我们将得到另一批看起来随机的10个数字。

```python
random_numbers2 = nums_0_to_9.sample(n=10).to_list()
random_numbers2
```

```
[9, 5, 3, 0, 8, 4, 2, 1, 6, 7]
```

如果我们想强制Python产生相同的随机数序列，我们只需用与之前相同的种子值1调用`np.random.seed`函数，然后再次调用`sample`方法。

```python
np.random.seed(1)
random_numbers1_again = nums_0_to_9.sample(n=10).to_list()
random_numbers1_again
```

```
[2, 9, 6, 4, 0, 3, 1, 7, 8, 5]
```

```python
random_numbers2_again = nums_0_to_9.sample(n=10).to_list()
random_numbers2_again
```

```
[9, 5, 3, 0, 8, 4, 2, 1, 6, 7]
```

注意，在调用`np.random.seed`之后，我们得到了相同的两个数字序列，顺序也相同。`random_numbers1`和`random_numbers1_again`产生了相同的数字序列，`random_numbers2`和`random_numbers2_again`也是如此。如果我们为种子选择一个不同的值——比如4235——我们会得到一个不同的随机数序列。

```python
np.random.seed(4235)
random_numbers1_different = nums_0_to_9.sample(n=10).to_list()
random_numbers1_different
```

```
[6, 7, 2, 3, 5, 9, 1, 4, 0, 8]
```

```python
random_numbers2_different = nums_0_to_9.sample(n=10).to_list()
random_numbers2_different
```

```
[6, 0, 1, 3, 2, 8, 4, 9, 5, 7]
```

换句话说，尽管Python生成的数字序列*看起来*是随机的，但当我们设置种子值时，它们是完全确定的。

那么这对数据分析意味着什么呢？嗯，`sample`当然不是Python中使用随机性的唯一地方。我们在`scikit-learn`及更广泛领域中使用的许多函数都使用随机性——其中一些甚至没有告诉你。还要注意，当Python启动时，它会创建自己的种子来使用。因此，如果你没有显式调用`np.random.seed`函数，你的结果可能无法重复。最后，请注意只在数据分析的*开始*设置一次种子。每次设置种子时，你都在插入自己的人为输入，从而影响分析。例如，如果你在分析中多次使用`sample`但每次都设置种子，Python使用的随机性将不会像应有的那样随机。

总之：如果你希望你的分析是可重复的，即每次运行都产生*相同的结果*，请确保在分析开始时*恰好*使用一次`np.random.seed`。`np.random.seed`中不同的参数值会导致不同的随机性模式，但只要你选择相同的值，你的分析结果就会相同。在本教科书的剩余部分，我们将在每章开始时设置一次种子。

> **注意：** 当你使用`np.random.seed`时，你实际上是在为`numpy`包的*默认随机数生成器*设置种子。使用全局默认随机数生成器比其他方法更容易，但有一些潜在的缺点。例如，你可能没有注意到的其他代码（例如，隐藏在其他包中的代码）可能*也*会调用`np.random.seed`，从而以不希望的方式修改你的分析。此外，并非*所有*函数都使用`numpy`的随机数生成器；有些可能使用完全不同的生成器。在这种情况下，设置`np.random.seed`可能实际上并不能使你的整个分析可重复。

在本书中，我们将通常只使用与`numpy`默认随机数生成器配合良好的包，因此我们将坚持使用`np.random.seed`。你可以通过以下方式实现对分析中随机性的更仔细控制在分析开始时创建一个numpy Generator对象²，并将其传递给许多pandas和scikit-learn函数中可用的`random_state`参数。这些函数随后将使用你的Generator来生成随机数，而不是使用numpy的默认生成器。例如，我们可以通过使用一个种子值设置为1的Generator对象来重现我们之前的例子；我们将再次得到相同的数字列表。

```python
from numpy.random import Generator, PCG64
rng = Generator(PCG64(seed=1))
random_numbers1_third = nums_0_to_9.sample(n=10, random_state=rng).to_list()
random_numbers1_third
```

```
array([2, 9, 6, 4, 0, 3, 1, 7, 8, 5])
```

```python
random_numbers2_third = nums_0_to_9.sample(n=10, random_state=rng).to_list()
random_numbers2_third
```

```
array([9, 5, 3, 0, 8, 4, 2, 1, 6, 7])
```

## 6.5 使用scikit-learn评估性能

现在回到评估分类器。在Python中，我们不仅可以使用`scikit-learn`包来执行K近邻分类，还可以评估我们的分类效果如何。让我们通过一个例子来学习如何使用`scikit-learn`中的工具，利用上一章的乳腺癌数据集来评估一个分类器。我们首先加载所需的包，读取乳腺癌数据，然后如图6.3所示，快速绘制一个肿瘤细胞凹凸度与平滑度的散点图，并按诊断结果着色。你还会注意到，我们使用`np.random.seed`函数设置了随机种子，如第6.4节所述。

```python
# load packages
import altair as alt
import pandas as pd
from sklearn import set_config

# Output dataframes instead of arrays
set_config(transform_output="pandas")

# set the seed
np.random.seed(1)
```

![](img/5b368d32226263d46af1c79e942ab764_239_0.png)

**图 6.3** 按诊断标签着色的肿瘤细胞凹凸度与平滑度散点图。

```python
# load data
cancer = pd.read_csv("data/wdbc_unscaled.csv")
# re-label Class "M" as "Malignant", and Class "B" as "Benign"
cancer["Class"] = cancer["Class"].replace({
    "M" : "Malignant",
    "B" : "Benign"
})

# create scatter plot of tumor cell concavity versus smoothness,
# labeling the points be diagnosis class

perim_concav = alt.Chart(cancer).mark_circle().encode(
    x=alt.X("Smoothness").scale(zero=False),
    y="Concavity",
    color=alt.Color("Class").title("Diagnosis")
)
perim_concav
```

### 6.5.1 创建训练/测试集划分

一旦我们决定了要回答的预测问题并进行了一些初步探索，接下来要做的就是将数据划分为训练集和测试集。通常，训练集占数据的50%到95%，而测试集占剩余的5%到50%；其直觉在于，你需要在训练一个精确模型（通过使用更大的训练数据集）和获得对其性能的准确评估（通过使用更大的测试数据集）之间进行权衡。在这里，我们将使用75%的数据进行训练，25%的数据进行测试。

`scikit-learn`中的`train_test_split`函数为我们处理了划分数据的过程。在使用`train_test_split`时，我们可以指定两个非常重要的参数，以确保从测试数据获得的准确性估计是合理的。首先，设置`shuffle=True`（这是默认值）意味着数据在划分前会被打乱，这确保了数据中存在的任何排序不会影响最终进入训练集和测试集的数据。其次，通过指定`stratify`参数为训练集中的响应变量，它会根据类别标签对数据进行**分层**，以确保每个类别大致相同比例的数据最终进入训练集和测试集。例如，在我们的数据集中，大约63%的观测值来自良性类别（Benign），37%来自恶性类别（Malignant），因此将`stratify`指定为类别列可确保训练数据中大约63%是良性的，37%是恶性的，并且测试数据中也存在相同的比例。

让我们使用`train_test_split`函数来创建训练集和测试集。我们首先需要从`sklearn`包中导入该函数。然后我们将指定`train_size=0.75`，以便我们原始数据集的75%最终进入训练集。我们还将`stratify`参数设置为分类标签变量（此处为`cancer["Class"]`），以确保训练和测试子集包含每个观测类别的正确比例。

```python
from sklearn.model_selection import train_test_split

cancer_train, cancer_test = train_test_split(
    cancer, train_size=0.75, stratify=cancer["Class"]
)
cancer_train.info()
```

```
<class 'pandas.core.frame.DataFrame'>
Index: 426 entries, 196 to 296
Data columns (total 12 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   ID                426 non-null    int64  
 1   Class             426 non-null    object 
 2   Radius            426 non-null    float64
 3   Texture           426 non-null    float64
 4   Perimeter         426 non-null    float64
 5   Area              426 non-null    float64
 6   Smoothness        426 non-null    float64
 7   Compactness       426 non-null    float64
 8   Concavity         426 non-null    float64
 9   Concave_Points    426 non-null    float64
 10  Symmetry          426 non-null    float64
 11  Fractal_Dimension  426 non-null     float64
dtypes: float64(10), int64(1), object(1)
memory usage: 43.3+ KB
```

```python
cancer_test.info()
```

```
<class 'pandas.core.frame.DataFrame'>
Index: 143 entries, 116 to 15
Data columns (total 12 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   ID                143 non-null     int64  
 1   Class             143 non-null     object 
 2   Radius            143 non-null     float64
 3   Texture           143 non-null     float64
 4   Perimeter         143 non-null     float64
 5   Area              143 non-null     float64
 6   Smoothness        143 non-null     float64
 7   Compactness       143 non-null     float64
 8   Concavity         143 non-null     float64
 9   Concave_Points    143 non-null     float64
 10  Symmetry          143 non-null     float64
 11  Fractal_Dimension 143 non-null     float64
dtypes: float64(10), int64(1), object(1)
memory usage: 14.5+ KB
```

从上面的`info`方法我们可以看到，训练集包含426个观测值，而测试集包含143个观测值。这对应于我们期望的75%/25%的训练/测试划分比例。回顾第5章，我们使用`info`方法来预览数据框的行数、变量名、它们的数据类型以及缺失条目。

我们可以使用`value_counts`方法，并将`normalize`参数设置为`True`，来查找`cancer_train`中恶性和良性类别的百分比。我们看到大约63%的训练数据是良性的，37%是恶性的，这表明在划分数据时，我们的类别比例大致得到了保留。

```python
cancer_train["Class"].value_counts(normalize=True)
```

```
Class
Benign       0.626761
Malignant    0.373239
Name: proportion, dtype: float64
```

### 6.5.2 预处理数据

正如我们在上一章提到的，K近邻对预测变量的尺度很敏感，因此我们应该执行一些预处理来标准化它们。在执行此操作时，我们需要考虑的一个额外因素是，我们应该**仅使用训练数据**来创建标准化预处理器。这确保了我们的测试数据不会影响模型训练的任何方面。一旦我们创建了标准化预处理器，我们就可以分别将其应用于训练和测试数据集。

幸运的是，`scikit-learn`帮助我们正确处理了这一点，只要我们将分析步骤包装在`Pipeline`中，就像[第5章](#)那样。因此，下面我们像之前一样使用`make_column_transformer`来构建和准备预处理器。

```python
from sklearn.preprocessing import StandardScaler
from sklearn.compose import make_column_transformer

cancer_preprocessor = make_column_transformer(
    (StandardScaler(), ["Smoothness", "Concavity"]),
)
```

### 6.5.3 训练分类器

现在我们已经将原始数据集划分为训练集和测试集，我们可以使用上一章学到的技术，仅使用训练集来创建我们的K近邻分类器。目前，我们将选择邻居数$K$为3，并仅使用凹凸度和平滑度预测变量，通过从`cancer_train`数据框中选择它们。我们将首先从sklearn导入`KNeighborsClassifier`模型和`make_pipeline`。然后像之前一样，我们将创建一个模型对象，使用`make_pipeline`函数将模型对象和预处理器组合成一个`Pipeline`，最后使用`fit`方法来构建分类器。

```python
from sklearn.neighbors import KNeighborsClassifier
from sklearn.pipeline import make_pipeline

knn = KNeighborsClassifier(n_neighbors=3)

X = cancer_train[["Smoothness", "Concavity"]]
y = cancer_train["Class"]

knn_pipeline = make_pipeline(cancer_preprocessor, knn)
knn_pipeline.fit(X, y)

knn_pipeline
```

```
Pipeline(steps=[('columntransformer',
                 ColumnTransformer(transformers=[('standardscaler',
                                                StandardScaler(),
                                                ['Smoothness',
                                                 'Concavity'])])),
                ('kneighborsclassifier', KNeighborsClassifier(n_neighbors=3))])
```

²https://numpy.org/doc/stable/reference/random/generator.html

### 6.5.4 预测测试集中的标签

现在我们已经有了一个K近邻分类器对象，可以用它来预测测试集的类别标签，并在原始测试数据中添加一列预测结果。`Class`变量包含实际诊断结果，而`predicted`变量包含分类器预测的诊断结果。注意，下面我们在输出数据框中仅打印`ID`、`Class`和`predicted`变量。

```python
cancer_test["predicted"] = knn_pipeline.predict(cancer_test[["Smoothness",
    "Concavity"]])
cancer_test[["ID", "Class", "predicted"]]
```

```
          ID       Class predicted
116   864726      Benign  Malignant
146   869691   Malignant  Malignant
86   86135501  Malignant  Malignant
12    846226   Malignant  Malignant
105   863030   Malignant  Malignant
...       ...        ...        ...
244   884180   Malignant  Malignant
23    851509   Malignant  Malignant
125    86561      Benign     Benign
281  8912055      Benign     Benign
15   84799002  Malignant  Malignant

[143 rows x 3 columns]
```

### 6.5.5 评估性能

最后，我们可以评估分类器的性能。首先，我们将检查准确率。为此，我们将使用`score`方法，并指定两个参数：预测变量和实际标签。我们传入与最初进行预测时相同的测试数据作为预测变量，并通过`cancer_test["Class"]`序列提供实际标签。

```python
knn_pipeline.score(
    cancer_test[["Smoothness", "Concavity"]],
    cancer_test["Class"]
)
```

```
0.8951048951048951
```

输出显示，分类器在测试数据上的估计准确率为90%。为了计算精确率和召回率，我们可以使用`scikit-learn`中的`precision_score`和`recall_score`函数。我们将`Class`变量中的真实标签指定为`y_true`参数，将`predicted`变量中的预测标签指定为`y_pred`参数，并通过`pos_label`参数指定哪个标签应被视为正类。

```python
from sklearn.metrics import recall_score, precision_score

precision_score(
    y_true=cancer_test["Class"],
    y_pred=cancer_test["predicted"],
    pos_label="Malignant"
)
```

```
0.8275862068965517
```

```python
recall_score(
    y_true=cancer_test["Class"],
    y_pred=cancer_test["predicted"],
    pos_label="Malignant"
)
```

```
0.9056603773584906
```

输出显示，分类器在测试数据上的估计精确率和召回率分别为83%和91%。最后，我们可以使用pandas的crosstab函数查看分类器的混淆矩阵。crosstab函数接受两个参数：首先是实际标签，然后是预测标签。注意，crosstab按字母顺序排列其列，但正类仍然是Malignant，即使它不在本章前面示例混淆矩阵的左上角位置。

```python
pd.crosstab(
    cancer_test["Class"],
    cancer_test["predicted"]
)
```

```
predicted  Benign  Malignant
Class
Benign          80        10
Malignant        5        48
```

混淆矩阵显示，有48个观测值被正确预测为恶性，80个被正确预测为良性。它还显示分类器犯了一些错误；特别是，它将5个实际为恶性的观测值分类为良性，将10个实际为良性的观测值分类为恶性。使用我们之前的公式，我们看到准确率、精确率和召回率与Python报告的结果一致。

$$accuracy = \frac{\text{number of correct predictions}}{\text{total number of predictions}} = \frac{80 + 48}{80 + 48 + 10 + 5} = 89.51$$

$$precision = \frac{\text{number of correct positive predictions}}{\text{total number of positive predictions}} = \frac{48}{48 + 10} = 82.76$$

$$recall = \frac{\text{number of correct positive predictions}}{\text{total number of positive test set observations}} = \frac{48}{48 + 5} = 90.57$$

### 6.5.6 批判性分析性能

我们现在知道分类器在测试数据集上的准确率为90%，精确率为83%，召回率为91%。这听起来相当不错！等等，这*真的*好吗？还是我们需要更高的数值？

一般来说，准确率（以及精确率和召回率，如果适用）的*好*值取决于具体应用；你必须在解决问题的背景下批判性地分析你的准确率。例如，如果我们正在为一种99%情况下为良性的肿瘤构建分类器，那么99%准确率的分类器并不令人印象深刻（只需总是猜测良性即可！）。而且，除了准确率，我们还需要考虑精确率和召回率：如前所述，在许多应用中，分类器犯错的*类型*也很重要。在前面99%为良性观测值的例子中，当实际类别为“恶性”时，分类器预测为“良性”（假阴性）可能非常糟糕，因为这可能导致患者得不到适当的医疗关注。换句话说，在这种情况下，我们需要分类器具有*高召回率*。另一方面，当实际类别为“良性”时，分类器猜测为“恶性”（假阳性）可能没那么糟糕，因为患者随后可能会去看医生，从而获得专家诊断。换句话说，为了实现高召回率，我们愿意牺牲一些精确率。这就是为什么不仅要看准确率，还要看混淆矩阵很重要的原因。

然而，对于任何分类问题，总有一个简单的基准可以比较：*多数分类器*。多数分类器*总是*猜测训练数据中的多数类标签，而不管预测变量的值如何。它有助于在考虑准确率时提供一个尺度感。如果多数分类器在某个问题上获得了90%的准确率，那么你可能希望你的K近邻分类器能做得更好。如果你的分类器比多数分类器有显著的改进，这至少意味着你的方法从预测变量中提取了一些有用的信息。但要小心：在多数分类器基础上的改进并*不一定*意味着分类器在你的应用中表现得足够好。

例如，在乳腺癌数据中，回顾训练数据中良性和恶性观测值的比例如下：

```python
cancer_train["Class"].value_counts(normalize=True)
```

```
Class
Benign      0.626761
Malignant   0.373239
Name: proportion, dtype: float64
```

由于良性类别占训练数据的大多数，多数分类器将*总是*预测新观测值为良性。多数分类器的估计准确率通常与训练数据中多数类的比例非常接近。在这种情况下，我们预计多数分类器的准确率约为63%。我们构建的K近邻分类器比这好得多，准确率为90%。这意味着从准确率的角度来看，K近邻分类器在基本的多数分类器基础上有了相当大的改进。太好了！但我们仍然需要谨慎；在这个应用中，不误诊任何恶性肿瘤可能非常重要，以避免遗漏真正需要医疗护理的患者。上面的混淆矩阵显示，分类器确实将相当数量的恶性肿瘤误诊为良性（53个恶性肿瘤中有5个，即9%！）。因此，尽管准确率在多数分类器基础上有所提高，但我们的批判性分析表明，该分类器可能没有适合该应用的性能。

## 6.6 调优分类器

统计学和机器学习中的绝大多数预测模型都有*参数*。*参数*是你必须预先选择的一个数字，它决定了模型行为的某些方面。例如，在K近邻分类算法中，*K*是一个我们必须选择的参数，它决定了有多少邻居参与类别投票。通过选择不同的*K*值，我们创建了不同的分类器，它们会做出不同的预测。

那么，我们如何选择*K*的*最佳*值，即*调优*模型呢？是否有可能以一种有原则的方式进行这种选择？在本书中，我们将专注于最大化分类器的准确率。理想情况下，我们希望以某种方式最大化分类器在*它尚未见过的数据*上的准确率。但我们不能在构建模型的过程中使用测试数据集。因此，我们将使用之前评估分类器时相同的技巧：我们将*训练数据本身*分成两个子集，一个用于训练模型，另一个用于评估它。在本节中，我们将介绍此过程的详细信息，以及如何使用它来帮助你为分类器选择一个好的参数值。

**请记住：** 在调优过程中不要碰测试集。调优是模型训练的一部分。

### 6.6.1 交叉验证

选择参数 $K$ 的第一步是能够仅使用训练数据来评估分类器。如果这可行，那么我们就可以仅使用训练数据来比较分类器在不同 $K$ 值下的性能——并选出最佳值。正如本节开头所建议的，我们将通过分割训练数据、在一个子集上训练、在另一个子集上评估来实现这一点。用于评估的训练数据子集通常被称为**验证集**。

然而，这与我们之前进行的训练/测试分割有一个关键区别。具体来说，我们只能对数据进行*单次分割*。这是因为最终，我们必须生成一个单一的分类器。如果我们有多个不同的训练/测试数据分割，我们就会生成多个不同的分类器。但是，在调整分类器时，我们可以自由地基于训练数据的多个分割创建多个分类器，评估它们，然后基于**所有**不同的结果选择一个参数值。如果我们只将整体训练数据分割*一次*，我们最佳的参数选择将强烈依赖于那些幸运地进入验证集的数据。也许使用多个不同的训练/验证分割，我们将获得更准确的精度估计，从而为整体训练数据集选择更好的邻居数量 $K$。

让我们在 Python 中研究这个想法。具体来说，我们将生成五个不同的整体训练数据的训练/验证分割，训练五个不同的 K-近邻模型，并评估它们的准确性。我们将从单个分割开始。

```python
# create the 25/75 split of the *training data* into sub-training and validation
cancer_subtrain, cancer_validation = train_test_split(
    cancer_train, train_size=0.75, stratify=cancer_train["Class"]
)

# fit the model on the sub-training data
knn = KNeighborsClassifier(n_neighbors=3)
X = cancer_subtrain[["Smoothness", "Concavity"]]
y = cancer_subtrain["Class"]
knn_pipeline = make_pipeline(cancer_preprocessor, knn)
knn_pipeline.fit(X, y)

# compute the score on validation data
acc = knn_pipeline.score(
    cancer_validation[["Smoothness", "Concavity"]],
    cancer_validation["Class"]
)
acc
```

```
0.897196261682243
```

使用此分割的精度估计为 89.7%。现在我们再重复上述代码 4 次，这将生成另外 4 个分割。因此我们得到五个不同的数据洗牌，从而得到五个不同的精度值：[89.7%, 88.8%, 87.9%, 86.0%, 87.9%]。这些值中没有一个必然比其他值“更正确”；它们只是对我们使用整体训练数据构建的分类器的真实、潜在精度的五次估计。我们可以通过取它们的平均值（这里是 88.0%）来组合这些估计，以尝试获得对分类器精度的单一评估；这样做可以减少任何一个（不）幸运的验证集对估计的影响。

在实践中，我们不使用随机分割，而是使用一个更结构化的分割程序，以便数据集中的每个观测值仅在验证集中使用一次。这种策略的名称是**交叉验证**。在**交叉验证**中，我们将**整体训练数据**分成 $C$ 个大小相等的块。然后，迭代地使用 1 个块作为**验证集**，并将剩余的 $C - 1$ 个块组合为**训练集**。此过程如图 6.4 所示。这里，使用了数据集的 $C = 5$ 个不同的块，导致**验证集**有 5 种不同的选择；我们称之为*5 折*交叉验证。

![5-fold cross-validation.](img/5b368d32226263d46af1c79e942ab764_248_0.png)

图 6.4 5 折交叉验证。

## 6.6. 调整分类器

要在 Python 中使用 `scikit-learn` 执行 5 折交叉验证，我们使用另一个函数：`cross_validate`。此函数要求我们指定一个建模 `Pipeline` 作为 `estimator` 参数，折数作为 `cv` 参数，以及训练数据的预测变量和标签作为 `x` 和 `y` 参数。由于 `cross_validate` 函数输出一个字典，我们使用 `pd.DataFrame` 将其转换为 pandas 数据框以便更好地可视化。请注意，`cross_validate` 函数会自动处理在每个训练和验证折中对类别进行分层。

```python
from sklearn.model_selection import cross_validate

knn = KNeighborsClassifier(n_neighbors=3)
cancer_pipe = make_pipeline(cancer_preprocessor, knn)
X = cancer_train[["Smoothness", "Concavity"]]
y = cancer_train["Class"]
cv_5_df = pd.DataFrame(
    cross_validate(
        estimator=cancer_pipe,
        cv=5,
        X=X,
        y=y
    )
)

cv_5_df
```

```
   fit_time  score_time  test_score
0  0.007128     0.009620    0.837209
1  0.006880     0.009117    0.870588
2  0.006588     0.009156    0.894118
3  0.006859     0.009262    0.870588
4  0.006076     0.009073    0.882353
```

我们感兴趣的验证分数包含在 `test_score` 列中。然后我们可以聚合分类器在各折中验证精度的*均值*和*标准误差*。你应该将均值 (`mean`) 视为估计的精度，而标准误差 (`sem`) 是衡量我们对该均值不确定性的指标。对此的详细讨论超出了本章的范围；但大致来说，如果你的估计均值是 0.87，标准误差是 0.01，你可以预期分类器的*真实*平均精度大致在 86% 到 88% 之间（尽管它可能超出此范围）。你可以忽略指标数据框中的其他列。

```python
cv_5_metrics = cv_5_df.agg(["mean", "sem"])
cv_5_metrics
```

```
       fit_time  score_time  test_score
mean  0.006706     0.009246    0.870971
sem   0.000179     0.000099    0.009501
```

## 第 6 章 分类 II：评估与调整

我们可以选择任意数量的折，通常我们使用的折数越多，我们的精度估计就越好（标准误差越低）。然而，我们受限于计算能力：我们选择的折数越多，计算量就越大，因此运行分析所需的时间就越长。因此，当你进行交叉验证时，你需要考虑数据的大小、算法的速度（例如，K-近邻）以及计算机的速度。在实践中，这是一个试错过程，但通常 $C$ 被选择为 5 或 10。这里我们将尝试 10 折交叉验证，看看是否能得到更低的标准误差。

```python
cv_10 = pd.DataFrame(
    cross_validate(
        estimator=cancer_pipe,
        cv=10,
        X=X,
        y=y
    )
)

cv_10_df = pd.DataFrame(cv_10)
cv_10_metrics = cv_10_df.agg(["mean", "sem"])
cv_10_metrics
```

```
          fit_time  score_time  test_score
mean  0.006202    0.007249    0.884939
sem   0.000178    0.000156    0.006718
```

在这种情况下，使用 10 折而不是 5 折交叉验证确实略微降低了标准误差。事实上，由于数据分割方式的随机性，有时增加折数甚至可能导致*更高*的标准误差。我们可以通过大幅增加折数来使标准误差的降低更加显著。在下面的代码中，我们展示了 $C = 50$ 时的结果；在实践中选择如此大的折数可能需要很长时间运行，因此我们通常坚持使用 5 或 10。

```python
cv_50_df = pd.DataFrame(
    cross_validate(
        estimator=cancer_pipe,
        cv=50,
        X=X,
        y=y
    )
)
cv_50_metrics = cv_50_df.agg(["mean", "sem"])
cv_50_metrics
```

```
          fit_time  score_time  test_score
mean  0.006529    0.005576    0.888056
sem   0.000104    0.000099    0.003005
```

### 6.6.2 参数值选择

使用 5 折和 10 折交叉验证，我们估计分类器的预测精度大约在 88% 左右。这是否良好完全取决于数据分析的下游应用。在当前情况下，我们试图预测肿瘤诊断，误判的潜在后果是昂贵、有害的化疗/放射治疗或患者死亡。因此，对于这个应用，我们可能希望做得比 88% 更好。

为了改进我们的分类器，我们有一个参数选择：邻居数量 $K$。由于交叉验证帮助我们评估分类器的精度，我们可以使用交叉验证来计算合理范围内每个 $K$ 值的精度，然后选择给我们最佳精度的 $K$ 值。`scikit-learn` 包集合提供了名为 `GridSearchCV` 的内置功能，可以自动为我们处理细节。在使用 `GridSearchCV` 之前，我们需要创建一个新的管道，其中包含一个未指定邻居数量的 `KNeighborsClassifier`。

```python
knn = KNeighborsClassifier()
cancer_tune_pipe = make_pipeline(cancer_preprocessor, knn)
```

接下来，我们指定我们想要尝试的每个可调参数的参数值网格。我们通过一个 Python 字典来完成：键是要调整的参数的标识符，值是在调整时要尝试的参数值列表。我们可以通过在管道上使用 `get_params` 方法来找到参数的“标识符”。

```python
cancer_tune_pipe.get_params()
```

```
{'memory': None,
 'steps': [('columntransformer',
            ColumnTransformer(transformers=[('standardscaler', StandardScaler(),
                                            ['Smoothness', 'Concavity'])])),
           ('kneighborsclassifier', KNeighborsClassifier())],
 'verbose': False,
 'columntransformer': ColumnTransformer(transformers=[('standardscaler',
                                                       StandardScaler(),
                                                       ['Smoothness', 'Concavity'])]),
 'kneighborsclassifier': KNeighborsClassifier(),
 'columntransformer__n_jobs': None,
 'columntransformer__remainder': 'drop',
 'columntransformer__sparse_threshold': 0.3,
 'columntransformer__transformer_weights': None,
 'columntransformer__transformers': [('standardscaler',
                                      StandardScaler(),
                                      ['Smoothness', 'Concavity'])],
 'columntransformer__verbose': False,
 'columntransformer__verbose_feature_names_out': True,
 'columntransformer__standardscaler': StandardScaler(),
 'columntransformer__standardscaler__copy': True,
```

哇，这里信息量真不少！如果你稍微梳理一下，就会发现一个突出的参数标识符："kneighborsclassifier__n_neighbors"。这个标识符结合了我们流程中K近邻分类步骤的名称`kneighborsclassifier`和参数名称`n_neighbors`。现在我们来构建`parameter_grid`字典，它将告诉`GridSearchCV`尝试哪些参数值。请注意，你可以通过创建包含多个键值对的字典来指定多个可调参数，但这里我们只需要调整邻居的数量。

```python
parameter_grid = {
    "kneighborsclassifier__n_neighbors": range(1, 100, 5),
}
```

我们上面使用的Python `range`函数允许我们指定一个值序列。第一个参数是起始数字（这里是1），第二个参数是*比*最终数字*大1*的数（这里是100），第三个参数是序列中每步跳过的数值（这里是5）。因此，在这个例子中，我们生成的序列是1, 6, 11, 16, ..., 96。如果我们改为指定`range(0, 100, 5)`，我们将得到序列0, 5, 10, 15, ..., 90, 95。数字100不被包含在内，因为第三个参数是*比*序列中最终可能数字*大1*的数。`range`还有两种额外的有用用法。如果我们只用一个参数调用`range`，Python会从0开始计数到该数字。所以`range(4)`等同于`range(0, 4, 1)`，生成序列0, 1, 2, 3。如果我们用两个参数调用`range`，Python会从第一个数字开始计数到第二个数字。所以`range(1, 4)`等同于`range(1, 4, 1)`，生成序列1, 2, 3。

好了！我们终于准备好创建`GridSearchCV`对象了。首先，我们从`sklearn`包中导入它。然后，我们在`estimator`参数中传入`cancer_tune_pipe`流程，在`param_grid`参数中传入`parameter_grid`，并指定`cv=10`折交叉验证。请注意，这实际上还没有开始调优；就像之前一样，我们需要使用`fit`方法。

## 6.6. 调优分类器

```python
from sklearn.model_selection import GridSearchCV

cancer_tune_grid = GridSearchCV(
    estimator=cancer_tune_pipe,
    param_grid=parameter_grid,
    cv=10
)
```

现在我们对`GridSearchCV`对象使用`fit`方法来开始调优过程。我们照常将训练数据的预测变量和标签作为两个参数传递给`fit`。输出的`cv_results_`属性包含了每个`n_neighbors`选择对应的交叉验证准确率估计结果，但其格式不易使用。我们将把它包装在`pd.DataFrame`中以便于理解，并打印结果的`info`。

```python
cancer_tune_grid.fit(
    cancer_train[["Smoothness", "Concavity"]],
    cancer_train["Class"]
)
accuracies_grid = pd.DataFrame(cancer_tune_grid.cv_results_)
accuracies_grid.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 20 entries, 0 to 19
Data columns (total 19 columns):
 #   Column                            Non-Null Count  Dtype  
---  ------                            --------------  -----  
 0   mean_fit_time                     20 non-null     float64
 1   std_fit_time                      20 non-null     float64
 2   mean_score_time                   20 non-null     float64
 3   std_score_time                    20 non-null     float64
 4   param_kneighborsclassifier__n_neighbors  20 non-null     object 
 5   params                            20 non-null     object 
 6   split0_test_score                 20 non-null     float64
 7   split1_test_score                 20 non-null     float64
 8   split2_test_score                 20 non-null     float64
 9   split3_test_score                 20 non-null     float64
 10  split4_test_score                 20 non-null     float64
 11  split5_test_score                 20 non-null     float64
 12  split6_test_score                 20 non-null     float64
 13  split7_test_score                 20 non-null     float64
 14  split8_test_score                 20 non-null     float64
 15  split9_test_score                 20 non-null     float64
 16  mean_test_score                   20 non-null     float64
 17  std_test_score                    20 non-null     float64
 18  rank_test_score                   20 non-null     int32  
dtypes: float64(16), int32(1), object(2)
memory usage: 3.0+ KB
```

这里有很多信息需要查看，但我们最感兴趣的三个量是：邻居数量（`param_kneighborsclassifier__n_neighbors`）、交叉验证准确率估计（`mean_test_score`）以及准确率估计的标准误差。不幸的是，`GridSearchCV`没有直接输出每个交叉验证准确率的标准误差；但它*确实*输出了标准*差*（`std_test_score`）。我们可以通过将标准差除以折数的平方根来计算标准误差，即：

$$\text{标准误差} = \frac{\text{标准差}}{\sqrt{\text{折数}}}.$$

我们还将参数名列重命名得更易读一些，并删除现在不再使用的`std_test_score`列。

```python
accuracies_grid["sem_test_score"] = accuracies_grid["std_test_score"] / 10**(1/2)
accuracies_grid = (
    accuracies_grid[[
        "param_kneighborsclassifier__n_neighbors",
        "mean_test_score",
        "sem_test_score"
    ]]
    .rename(columns={"param_kneighborsclassifier__n_neighbors": "n_neighbors"})
)
accuracies_grid
```

| n_neighbors | mean_test_score | sem_test_score |
|---|---|---|
| 0 | 1 | 0.845127 | 0.019966 |
| 1 | 6 | 0.873200 | 0.015680 |
| 2 | 11 | 0.861517 | 0.019547 |
| 3 | 16 | 0.861573 | 0.017787 |
| 4 | 21 | 0.866279 | 0.017889 |
| 5 | 26 | 0.875637 | 0.016026 |
| 6 | 31 | 0.885050 | 0.015406 |
| 7 | 36 | 0.887375 | 0.013694 |
| 8 | 41 | 0.887375 | 0.013694 |
| 9 | 46 | 0.887320 | 0.013314 |
| 10 | 51 | 0.882669 | 0.014523 |
| 11 | 56 | 0.878018 | 0.014414 |
| 12 | 61 | 0.880343 | 0.014299 |
| 13 | 66 | 0.873200 | 0.015416 |
| 14 | 71 | 0.877962 | 0.013660 |
| 15 | 76 | 0.873200 | 0.014698 |
| 16 | 81 | 0.873200 | 0.014698 |
| 17 | 86 | 0.880288 | 0.011277 |
| 18 | 91 | 0.875581 | 0.012967 |
| 19 | 96 | 0.875581 | 0.008193 |

我们可以通过绘制准确率与$K$的关系图来决定哪个邻居数量最佳，如图6.5所示。这里我们使用快捷方式`point=True`来叠加点图和折线图。

```python
accuracy_vs_k = alt.Chart(accuracies_grid).mark_line(point=True).encode(
    x=alt.X("n_neighbors").title("Neighbors"),
    y=alt.Y("mean_test_score")
        .scale(zero=False)
        .title("Accuracy estimate")
)

accuracy_vs_k
```

![估计准确率与邻居数量关系图。](img/5b368d32226263d46af1c79e942ab764_255_0.png)

**图6.5** 估计准确率与邻居数量关系图。

我们也可以通过访问拟合后的`GridSearchCV`对象的`best_params_`属性，以编程方式获得具有最高准确率的邻居数量。请注意，像上面那样可视化结果仍然很有用，因为它提供了关于模型性能如何变化的额外信息。

```python
cancer_tune_grid.best_params_
```

```
{'kneighborsclassifier__n_neighbors': 36}
```

将邻居数量设置为$K = 36$可获得最高的交叉验证准确率估计值（88.7%）。但这里没有精确或完美的答案；从$K = 30$到80左右的任何选择都是相当合理的，因为所有这些选择在分类器准确率上的差异都很小。请记住：你在此图上看到的值是我们分类器真实准确率的*估计值*。尽管$K = 36$的值在此图上高于其他值，但这并不意味着分类器在此参数值下实际上更准确。通常，在选择$K$（以及其他预测模型的其他参数）时，我们寻找的是这样一个值：

- 我们能获得大致最优的准确率，这样我们的模型很可能就是准确的；
- 将值更改为附近的值（例如，增加或减少一个小数字）不会使准确率下降太多，这样我们的选择在存在不确定性时是可靠的；

- 训练模型的成本并非高不可攀（例如，在我们的情况下，如果 $K$ 值过大，预测就会变得昂贵！）。

我们知道 $K = 36$ 能提供最高的估计准确率。此外，图 6.5 显示，当 $K$ 值在 $K = 36$ 附近增减时，估计准确率的变化很小。最后，$K = 36$ 不会产生高得令人望而却步的训练计算成本。考虑到这三点，我们确实会选择 $K = 36$ 作为分类器的参数。

### 6.6.3 欠拟合与过拟合

为了建立更直观的理解，如果我们持续增加近邻数 $K$ 会发生什么？实际上，交叉验证的准确率估计值实际上会开始下降。让我们在 `GridSearchCV` 的 `param_grid` 参数中指定一个更大的 $K$ 值范围进行尝试。图 6.6 显示了当 $K$ 从 1 变化到接近数据集中观测值数量时，估计准确率的变化图。

```python
large_param_grid = {
    "kneighborsclassifier__n_neighbors": range(1, 385, 10),
}

large_cancer_tune_grid = GridSearchCV(
    estimator=cancer_tune_pipe,
    param_grid=large_param_grid,
    cv=10
)

large_cancer_tune_grid.fit(
    cancer_train[["Smoothness", "Concavity"]],
    cancer_train["Class"]
)

large_accuracies_grid = pd.DataFrame(large_cancer_tune_grid.cv_results_)

large_accuracy_vs_k = alt.Chart(large_accuracies_grid).mark_line(point=True).encode(
    x=alt.X("param_kneighborsclassifier__n_neighbors").title("Neighbors"),
    y=alt.Y("mean_test_score")
        .scale(zero=False)
        .title("Accuracy estimate")
)

large_accuracy_vs_k
```

**欠拟合：** 我们的分类器实际上发生了什么导致了这种情况？随着我们增加近邻数，越来越多的训练观测点（包括那些离预测点越来越远的点）开始对新观测点的类别判定产生“影响”。这导致了一种“平均效应”，使得分类器预测肿瘤是恶性还是良性的边界变得平滑，从而变得*更简单*。如果将此推向极端，将 $K$ 设置为整个训练数据集的大小，那么无论新观测点是什么样子，分类器都将始终预测相同的标签。通常，如果模型*受训练数据的影响不够*，则称其**欠拟合**数据。

**过拟合：** 相反，当我们减少近邻数时，每个单独的数据点对附近点的“投票”权重越来越强。由于数据本身存在噪声，这导致边界更加“锯齿状”，对应一个*更复杂*的模型。如果将这种情况推向极端，设置 $K = 1$，那么分类器本质上只是将每个新观测点与训练数据集中最近的邻居进行匹配。这与 $K$ 值过大的情况同样有问题，因为分类器在新数据上变得不可靠：如果我们使用不同的训练集，预测结果将完全不同。通常，如果模型*受训练数据的影响过大*，则称其**过拟合**数据。

过拟合和欠拟合都是有问题的，会导致模型无法很好地泛化到新数据。在构建模型时，我们需要在两者之间取得平衡。你可以在图 6.7 中看到这两种效应，该图展示了当我们将近邻数 $K$ 设置为 1、7、20 和 300 时，分类器的变化情况。

![不同K值下准确率估计与近邻数的关系图。](img/5b368d32226263d46af1c79e942ab764_257_0.png)

**图 6.6** 不同K值下准确率估计与近邻数的关系图。

![K值在过拟合和欠拟合中的作用。](img/5b368d32226263d46af1c79e942ab764_258_0.png)

![K值在过拟合和欠拟合中的作用。](img/5b368d32226263d46af1c79e942ab764_258_1.png)

![K值在过拟合和欠拟合中的作用。](img/5b368d32226263d46af1c79e942ab764_258_2.png)

![K值在过拟合和欠拟合中的作用。](img/5b368d32226263d46af1c79e942ab764_258_3.png)

诊断结果
- 良性
- 恶性

**图 6.7** K值在过拟合和欠拟合中的作用。

### 6.6.4 在测试集上评估

现在我们已经调整了 K-NN 分类器并设置了 $K = 36$，模型构建完成，是时候评估其在保留测试数据上的预测质量了，就像我们在第 6.5.5 节中所做的那样。我们首先需要使用选定的近邻数在整个训练数据集上重新训练 K-NN 分类器。幸运的是，我们不必手动执行此操作；`scikit-learn` 会自动为我们完成。为了进行预测并评估最佳模型在测试数据上的估计准确率，我们可以使用已拟合的 `GridSearchCV` 对象的 `score` 和 `predict` 方法。然后，我们可以将这些预测结果传递给 `precision`、`recall` 和 `crosstab` 函数，以评估估计的精确率和召回率，并打印混淆矩阵。

```python
cancer_test["predicted"] = cancer_tune_grid.predict(
    cancer_test[["Smoothness", "Concavity"]]
)

cancer_tune_grid.score(
    cancer_test[["Smoothness", "Concavity"]],
    cancer_test["Class"]
)
```

```
0.9090909090909091
```

```python
precision_score(
    y_true=cancer_test["Class"],
    y_pred=cancer_test["predicted"],
    pos_label='Malignant'
)
```

```
0.8846153846153846
```

```python
recall_score(
    y_true=cancer_test["Class"],
    y_pred=cancer_test["predicted"],
    pos_label='Malignant'
)
```

```
0.8679245283018868
```

```python
pd.crosstab(
    cancer_test["Class"],
    cancer_test["predicted"]
)
```

```
predicted  Benign  Malignant
Class                         
Benign          84          6
Malignant        7         46
```

乍一看，这有点令人惊讶：尽管调整了近邻数，分类器的准确率并没有太大变化。我们最初的模型（$K = 3$，在我们知道如何调参之前）的估计准确率为 90%，而调整后的模型（$K = 36$）的估计准确率为 91%。再次查看图 6.5，观察一系列近邻数的交叉验证准确率估计值，这个结果就变得不那么令人惊讶了。从 1 到大约 96 个近邻，交叉验证准确率估计值仅变化了约 3%，每个估计值的标准误差约为 1%。由于交叉验证准确率估计的是测试集准确率，因此测试集准确率变化不大是预期之中的。还要注意，$K = 3$ 的模型精确率为 83%，召回率为 91%，而调整后的模型精确率为 88%，召回率为 87%。考虑到召回率下降了——记住，在这个应用中，召回率对于确保我们找到所有恶性肿瘤患者至关重要——调整后的模型在这个场景下可能实际上*更不*受青睐。无论如何，批判性地思考调参结果非常重要。为最大化准确率而调整的模型对于特定应用来说不一定更好。

![K-NN分类概述。](img/5b368d32226263d46af1c79e942ab764_260_0.png)

**图 6.8** K-NN分类概述。

## 6.7 总结

分类算法使用一个或多个定量变量来预测另一个分类变量的值。具体来说，K-近邻算法通过首先找到训练数据中与新观测点最近的 $K$ 个点，然后返回这些训练观测点中的多数类别投票来实现这一点。我们可以通过将数据随机分为训练集和测试集来调整和评估分类器。训练集用于构建分类器，我们可以通过交叉验证最大化估计准确率来调整分类器（例如，在 K-近邻中选择近邻数）。在调整模型之后，我们可以使用测试集来估计其准确率。整个过程总结在图 6.8 中。

使用 `scikit-learn` 执行 K-近邻分类的整体工作流程如下：

1. 使用 `train_test_split` 函数将数据分为训练集和测试集。将 `stratify` 参数设置为数据框的类别标签列。暂时将测试集放在一边。
2. 创建一个 `Pipeline`，指定预处理步骤和分类器。
3. 通过传递你想要调整的 $K$ 值集合来定义参数网格。
4. 使用 `GridSearchCV` 估计一系列 $K$ 值下分类器的准确率。将步骤 2 和 3 中定义的管道和参数网格分别作为 `estimator` 参数和 `param_grid` 参数传递。
5. 通过将训练数据传递给步骤 4 中创建的 `GridSearchCV` 实例的 `fit` 方法来执行网格搜索。
6. 选择一个 $K$ 值，使其具有较高的交叉验证准确率估计值，并且当 $K$ 值在附近变化时，该值变化不大。
7. 为最佳参数值（即 $K$）创建一个新的模型对象，并通过调用 `fit` 方法重新训练分类器。
8. 使用 `score` 方法评估分类器在测试集上的估计准确率。

在最后两章中，我们重点介绍了 K-近邻算法，但还有许多其他方法可用于预测分类标签。所有算法都有其优缺点，我们在此总结 K-NN 的优缺点。

**优点：** K-近邻分类

1. 是一种简单、直观的算法，
2. 对数据必须呈现的形式要求很少，并且
3. 适用于二分类（两类）和多分类（多于两类）问题。

**缺点：** K-近邻分类

1. 随着训练数据量的增加，速度会变得非常慢，

## 6.8 预测变量选择

> **注意：** 本节内容并非教材后续部分的必读内容。它面向那些有兴趣了解无关变量如何影响分类器性能，以及如何选择有用的变量子集作为预测变量的读者。

调整分类器的另一个潜在重要部分是选择数据中的哪些变量将被视为预测变量。从技术上讲，你可以选择从使用单个预测变量到使用数据中的所有变量；K近邻算法接受任意数量的预测变量。然而，使用更多的预测变量**并不**总是能带来更好的预测效果。事实上，有时包含无关的预测变量实际上会对分类器性能产生负面影响。

### 6.8.1 无关预测变量的影响

让我们来看一个例子，其中K近邻算法在获得更多预测变量时表现更差。在这个例子中，我们修改了乳腺癌数据，只保留原始数据中的`Smoothness`、`Concavity`和`Perimeter`变量。然后，我们使用随机数生成器添加了自己创建的无关变量。这些无关变量对每个观测值都以相等的概率取值0或1，无论`Class`变量的值是什么。换句话说，这些无关变量与`Class`变量没有有意义的关系。

```
cancer_irrelevant[[
    "Class", "Smoothness", "Concavity", "Perimeter", "Irrelevant1", "Irrelevant2"
]]
```

| | Class | Smoothness | Concavity | Perimeter | Irrelevant1 | Irrelevant2 |
|---|---|---|---|---|---|---|
| 0 | Malignant | 0.11840 | 0.30010 | 122.80 | 0 | 1 |
| 1 | Malignant | 0.08474 | 0.08690 | 132.90 | 0 | 1 |
| 2 | Malignant | 0.10960 | 0.19740 | 130.00 | 1 | 0 |
| 3 | Malignant | 0.14250 | 0.24140 | 77.58 | 1 | 0 |
| 4 | Malignant | 0.10030 | 0.19800 | 135.10 | 1 | 0 |

![](img/5b368d32226263d46af1c79e942ab764_263_0.png)

**图 6.9** 包含无关预测变量的影响。

```
564 Malignant 0.11100 0.24390 142.00 0 0
565 Malignant 0.09780 0.14400 131.20 0 1
566 Malignant 0.08455 0.09251 108.30 1 1
567 Malignant 0.11780 0.35140 140.10 0 0
568 Benign 0.05263 0.00000 47.92 1 1

[569 rows x 6 columns]
```

接下来，我们构建一系列K-NN分类器，这些分类器包含`Smoothness`、`Concavity`和`Perimeter`作为预测变量，但也包含越来越多的无关变量。具体来说，我们创建了6个数据集，分别包含0、5、10、15、20和40个无关预测变量。然后，我们为每个数据集构建一个通过5折交叉验证调整的模型。图6.9显示了估计的交叉验证准确率与无关预测变量数量的关系。随着我们添加更多无关的预测变量，分类器的估计准确率下降。这是因为无关变量为每对观测值之间的距离增加了随机量；无关变量越多，它们的（随机）影响就越大，它们对投票决定新观测值类别的最近邻集合的破坏也越大。

尽管准确率如预期那样下降，但图6.9中一个令人惊讶的地方是，它显示即使有40个无关变量，该方法仍然优于基线多数分类器（准确率约为63%）。这怎么可能呢？图6.10给出了答案：K近邻分类器的调优过程通过增加邻居数量来对抗无关变量带来的额外随机性。当然，由于无关变量给数据带来的所有额外噪声，邻居数量并非平滑增加；但总体趋势是增加的。图6.11证实了这一证据；如果我们固定邻居数量为$K = 3$，准确率下降得更快。

![](img/5b368d32226263d46af1c79e942ab764_264_0.png)

**图 6.10** 不同数量无关预测变量下的调优邻居数量。

![](img/5b368d32226263d46af1c79e942ab764_265_0.png)

**图 6.11** 调优与未调优邻居数量下，准确率与无关预测变量数量的关系。

### 6.8.2 寻找良好的预测变量子集

那么，如果不加考虑地将所有变量用作预测变量并不理想，我们该如何选择*应该*使用哪些变量呢？一个简单的方法是依靠你对数据的科学理解来告诉你哪些变量不太可能是有用的预测变量。例如，在我们一直在研究的癌症数据中，ID变量只是观测值的唯一标识符。由于它与细胞的任何测量属性无关，因此ID变量不应被用作预测变量。这当然是一个非常明确的情况。但对于其余变量的决定就不那么明显了，因为所有变量似乎都是合理的候选者。不清楚其中哪个子集能创建最佳分类器。可以使用可视化和其他探索性分析来尝试帮助理解哪些变量可能相关，但当有许多变量需要考虑时，这个过程既耗时又容易出错。因此，我们需要一种更系统化和程序化的方法来选择变量。这是一个普遍很难解决的问题，并且已经开发了许多适用于特定感兴趣情况的方法。这里我们将讨论两种基本的选择方法作为该主题的入门。有关变量选择的更多信息，包括更高级的方法，请参阅本章末尾的附加资源。

你可能想到的第一个系统化选择预测变量的想法是尝试所有可能的预测变量子集，然后选择产生“最佳”分类器的子集。这个过程确实是一种众所周知的变量选择方法，称为*最优子集选择* [Beale *et al.*, 1967, Hocking and Leslie, 1967]。具体来说，你需要：

1.  为每个可能的预测变量子集创建一个单独的模型，
2.  使用交叉验证调整每个模型，以及
3.  选择能给你最高交叉验证准确率的预测变量子集。

最优子集选择适用于任何分类方法（K-NN或其他）。然而，即使你有中等数量的预测变量可供选择（比如大约10个），它也会变得非常慢。这是因为可能的预测变量子集数量随着预测变量数量的增加而快速增长，而且你必须为每个子集训练模型（这本身就是一个缓慢的过程！）。例如，如果我们有2个预测变量——我们称之为A和B——那么我们有3个变量集需要尝试：单独的A、单独的B，以及A和B一起。如果我们有3个预测变量——A、B和C——那么我们有7个需要尝试：A、B、C、AB、BC、AC和ABC。通常，对于$m$个预测变量，我们需要训练的模型数量是$2^m - 1$；换句话说，当我们有10个预测变量时，我们需要训练超过*一千个*模型，而当有20个预测变量时，我们需要训练超过*一百万个*模型。所以，尽管它是一个简单的方法，但最优子集选择在实践中通常计算成本过高而无法使用。

另一个想法是通过一次添加一个预测变量来迭代地构建模型。这种方法——称为*前向选择* [Draper and Smith, 1966, Eforymson, 1966]——也广泛适用且相当直接。它涉及以下步骤：

1.  从一个没有预测变量的模型开始。
2.  运行以下3个步骤，直到用完所有预测变量：
    1.  对于每个未使用的预测变量，将其添加到模型中以形成一个*候选模型*。
    2.  调整所有候选模型。
    3.  将模型更新为具有最高交叉验证准确率的候选模型。
3.  选择在准确性和简洁性之间提供最佳权衡的模型。

假设你总共有$m$个预测变量可供使用。在第一次迭代中，你必须创建$m$个候选模型，每个模型有1个预测变量。然后在第二次迭代中，你必须创建$m-1$个候选模型，每个模型有2个预测变量（你之前选择的那个和一个新的）。这种模式会持续你想要的迭代次数。如果你一直运行该方法直到没有预测变量可选，你最终将训练$\frac{1}{2}m(m+1)$个单独的模型。这比最优子集选择要求你训练的$2^m - 1$个模型有了*巨大*的改进。例如，虽然最优子集选择在10个预测变量时需要训练超过1000个候选模型，但前向选择只需要训练55个候选模型。因此，我们将在本节的剩余部分继续使用前向选择。

> **注意：** 在我们继续之前，有一点需要提醒。每增加一个模型你训练的模型越多，就越有可能不幸遇到一个在交叉验证中准确率估计值很高，但在测试数据和其他未来观测中真实准确率却很低的模型。由于前向选择法需要训练大量模型，因此发生这种情况的风险相当高。为了将这种风险保持在较低水平，只有在你拥有大量数据且预测变量总数相对较少时，才应使用前向选择法。更高级的方法受此问题的影响较小；有关如何了解更多高级预测变量选择方法的信息，请参阅本章末尾的附加资源。

### 6.8.3 Python 中的前向选择

我们现在转向在 Python 中实现前向选择。首先，我们将提取一个较小的预测变量子集用于本示例——`Smoothness`、`Concavity`、`Perimeter`、`Irrelevant1`、`Irrelevant2` 和 `Irrelevant3`——以及作为标签的 `Class` 变量。我们还将提取完整预测变量集的列名。

```python
cancer_subset = cancer_irrelevant[
    [
        "Class",
        "Smoothness",
        "Concavity",
        "Perimeter",
        "Irrelevant1",
        "Irrelevant2",
        "Irrelevant3",
    ]
]

names = list(cancer_subset.drop(
    columns=["Class"]
).columns.values)

cancer_subset
```

| | Class | Smoothness | Concavity | Perimeter | Irrelevant1 | Irrelevant2 | Irrelevant3 |
|---|---|---|---|---|---|---|---|
| 0 | Malignant | 0.11840 | 0.30010 | 122.80 | 0 | 1 | 0 |
| 1 | Malignant | 0.08474 | 0.08690 | 132.90 | 0 | 1 | 0 |
| 2 | Malignant | 0.10960 | 0.19740 | 130.00 | 1 | 0 | 0 |
| 3 | Malignant | 0.14250 | 0.24140 | 77.58 | 1 | 0 | 0 |
| 4 | Malignant | 0.10030 | 0.19800 | 135.10 | 1 | 0 | 0 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 564 | Malignant | 0.11100 | 0.24390 | 142.00 | 0 | 0 | 0 |
| 565 | Malignant | 0.09780 | 0.14400 | 131.20 | 0 | 1 | 0 |
| 566 | Malignant | 0.08455 | 0.09251 | 108.30 | 1 | 1 | 0 |
| 567 | Malignant | 0.11780 | 0.35140 | 140.10 | 0 | 0 | 0 |
| 568 | Benign | 0.05263 | 0.00000 | 47.92 | 1 | 1 | 0 |

```python
2          0
3          0
4          1
..         ...
564        0
565        0
566        0
567        0
568        1

[569 rows x 7 columns]
```

要执行前向选择，我们可以使用 `scikit-learn` 中的 `SequentialFeatureSelector`；但这种方法很难与参数调优相结合，以找到每组特征的最佳邻居数。因此，我们将手动编写前向选择算法。具体来说，我们需要代码来尝试将每个可用的预测变量添加到模型中，找到最佳的，并进行迭代。如果你还记得数据整理章节的结尾，我们提到过有时需要比我们之前使用的更灵活的迭代形式，在这些情况下通常需要使用 *for 循环*；请参阅《Python for Data Analysis》[McKinney, 2012] 中的控制流部分。这里我们将使用两个 for 循环：一个用于递增的预测变量集大小（即你下面看到的 `for i in range(1, n_total + 1):`），另一个用于检查每轮要添加哪个预测变量（即你下面看到的 `for j in range(len(names))`）。对于要尝试的每组预测变量，我们提取预测变量子集，将其传递给预处理器，构建一个使用 10 折交叉验证调优 K-NN 分类器的 `Pipeline`，最后记录估计的准确率。

```python
from sklearn.compose import make_column_selector

accuracy_dict = {"size": [], "selected_predictors": [], "accuracy": []}

# store the total number of predictors
n_total = len(names)

# start with an empty list of selected predictors
selected = []

# create the pipeline and CV grid search objects
param_grid = {
    "kneighborsclassifier__n_neighbors": range(1, 61, 5),
}
cancer_preprocessor = make_column_transformer(
    (StandardScaler(), make_column_selector(dtype_include="number"))
)
cancer_tune_pipe = make_pipeline(cancer_preprocessor, KNeighborsClassifier())
```

```python
cancer_tune_grid = GridSearchCV(
    estimator=cancer_tune_pipe,
    param_grid=param_grid,
    cv=10,
    n_jobs=-1
)

# for every possible number of predictors
for i in range(1, n_total + 1):
    accs = np.zeros(len(names))
    # for every possible predictor to add
    for j in range(len(names)):
        # Add remaining predictor j to the model
        X = cancer_subset[selected + [names[j]]]
        y = cancer_subset["Class"]

        # Find the best K for this set of predictors
        cancer_tune_grid.fit(X, y)
        accuracies_grid = pd.DataFrame(cancer_tune_grid.cv_results_)

        # Store the tuned accuracy for this set of predictors
        accs[j] = accuracies_grid["mean_test_score"].max()

    # get the best new set of predictors that maximize cv accuracy
    best_set = selected + [names[accs.argmax()]]

    # store the results for this round of forward selection
    accuracy_dict["size"].append(i)
    accuracy_dict["selected_predictors"].append(", ".join(best_set))
    accuracy_dict["accuracy"].append(accs.max())

    # update the selected & available sets of predictors
    selected = best_set
    del names[accs.argmax()]

accuracies = pd.DataFrame(accuracy_dict)
accuracies
```

| size | selected_predictors | accuracy |
|---|---|---|
| 1 | Perimeter | 0.891103 |
| 2 | Perimeter, Concavity | 0.917450 |
| 3 | Perimeter, Concavity, Smoothness | 0.931454 |
| 4 | Perimeter, Concavity, Smoothness, Irrelevant1 | 0.926253 |
| 5 | Perimeter, Concavity, Smoothness, Irrelevant1,... | 0.926253 |
| 6 | Perimeter, Concavity, Smoothness, Irrelevant1,... | 0.906955 |

有趣的是！前向选择过程首先添加了三个有意义的变量 `Perimeter`、`Concavity` 和 `Smoothness`，然后是无关变量。图 6.12 可视化了准确率与模型中预测变量数量的关系。你可以看到，随着有意义的预测变量被添加，估计的准确率显著提高；而当你添加无关变量时，准确率要么表现出小幅波动，要么在模型试图调整邻居数以考虑额外噪声时下降。为了从序列中选出合适的模型，你必须在高准确率和模型简洁性（即拥有更少的预测变量和更低的过拟合风险）之间取得平衡。找到这种平衡的方法是寻找图 6.12 中的拐点，即图中准确率停止急剧增加并趋于平稳或开始下降的位置。图 6.12 中的拐点似乎出现在具有 3 个预测变量的模型处；在此之后，准确率趋于平稳。因此，这里准确率和预测变量数量的正确权衡出现在 3 个变量时：`Perimeter`、`Concavity`、`Smoothness`。换句话说，我们已经成功地从模型中移除了无关的预测变量。然而，值得永远记住的是，交叉验证给你的是真实准确率的 *估计值*；在查看此图以决定拐点在哪里，以及添加一个变量是否能带来有意义的准确率提升时，你必须运用自己的判断。

> **注意：** 由于选择哪些变量作为预测变量是调优分类器的一部分，你 *不能使用测试数据* 来进行此过程。

## 6.9 练习

本章涵盖材料的练习题可以在配套的练习册仓库[^5]中的“分类 II：评估与调优”部分找到。你可以通过点击“launch binder”按钮在浏览器中启动练习册的交互式版本。你也可以通过点击“view worksheet”预览练习册的非交互式版本。如果你决定下载练习册并在自己的机器上运行，请确保遵循第 13 章中的计算机设置说明。这将确保练习册提供的自动反馈和指导能够按预期工作。

[^5]: https://worksheets.python.datasciencebook.ca

## 6.10 附加资源

- `scikit-learn` 网站<sup>6</sup> 是了解过去两章中函数和包更多细节及高级用法的绝佳参考。除此之外，它还提供了许多有用的教程<sup>7</sup>帮助你入门。值得注意的是，`scikit-learn` 包的功能远不止分类，因此网站上的示例同样也超越了分类范畴。在接下来的两章中，你将学习另一种预测建模场景，因此或许在阅读完那些章节后再访问该网站会更有价值。
- *An Introduction to Statistical Learning*<sup>8</sup> [James et al., 2013] 为学习分类提供了很好的下一步。第 4 章讨论了我们未涵盖的其他基本分类技术，如逻辑回归、线性判别分析和朴素贝叶斯。第 5 章更详细地介绍了交叉验证。第 8 章和第 9 章涵盖了决策树和支持向量机，这是两种非常流行但更高级的分类方法。最后，第 6 章涵盖了许多选择预测变量的方法。请注意，虽然这本书仍然是一本非常易懂的入门教材，但它比我们要求的需要更多的数学基础。

<sup>6</sup>https://scikit-learn.org/stable/
<sup>7</sup>https://scikit-learn.org/stable/tutorial/index.html
<sup>8</sup>https://www.statlearning.com/

## 7 回归 I：K近邻算法

### 7.1 概述

本章将继续我们对预测性问题的探索。这里我们将重点预测*数值*变量，并使用*回归*来执行此任务。这与前两章不同，前两章侧重于通过分类预测分类变量。然而，回归与分类确实有许多相似之处：例如，就像分类的情况一样，我们将数据分为训练集、验证集和测试集，我们将使用`scikit-learn`工作流程，我们将使用K近邻（K-NN）方法进行预测，并且我们将使用交叉验证来选择K。由于这些过程非常相似，请务必在阅读本章之前先阅读[第5章和第6章](https://datasciencebook.ca/)——对于已经涵盖的概念，我们将在这里稍微加快一点进度。本章将主要关注只有一个预测变量的情况，但本章末尾将展示如何使用多个预测变量进行回归，即*多变量回归*。需要注意的是，回归也可用于回答推断性和因果性问题，但这超出了本书的范围。

### 7.2 章节学习目标

在本章结束时，读者将能够做到以下几点：

- 识别适合使用回归分析进行预测的情况。
- 解释K-NN回归算法，并描述其与K-NN分类的区别。
- 解释K-NN回归的输出。
- 在包含两个或更多变量的数据集中，使用Python执行K-NN回归。
- 在Python中使用均方根预测误差（RMSPE）评估K-NN回归的预测质量。
- 在Python中使用交叉验证或测试集估计RMSPE。
- 通过最小化估计的交叉验证RMSPE来选择K-NN回归中的邻居数量。
- 描述欠拟合和过拟合，并将其与K-NN回归中的邻居数量联系起来。
- 描述K-NN回归的优缺点。

### 7.3 回归问题

回归与分类一样，是一种预测性问题设置，我们希望利用过去的信息来预测未来的观测值。但在回归的情况下，目标是预测*数值*值而不是*分类*值。你想要预测的变量通常被称为*响应变量*。例如，我们可以尝试使用一个人每周锻炼的小时数来预测他们在年度波士顿马拉松比赛中的比赛时间。另一个例子是，我们可以尝试使用房屋的大小来预测其售价。这两个响应变量——比赛时间和售价——都是数值型的，因此根据过去的数据预测它们被认为是回归问题。

就像在分类设置中一样，有许多可能的方法可以用来预测数值响应变量。在本章中，我们将重点介绍**K-NN**算法 [Cover and Hart, 1967, Fix and Hodges, 1951]，在下一章我们将学习**线性回归**。在你未来的学习中，你可能会遇到回归树、样条函数和一般局部回归方法；有关如何开始学习这些其他方法，请参阅下一章末尾的附加资源部分。

分类中的许多概念都适用于回归设置。例如，回归模型基于过去观测数据集中相似观测的响应变量来预测新观测的响应变量。在构建回归模型时，我们首先将数据分为训练集和测试集，以确保我们在训练期间未见过的观测上评估我们方法的性能。最后，我们可以使用交叉验证来评估模型参数的不同选择（例如，K-NN模型中的K）。主要区别在于我们现在预测的是数值变量而不是分类变量。

> **注意：** 你通常可以通过取数据中两个观测X和Y的响应变量，并问“响应变量X是否*大于*响应变量Y？”来判断一个变量是数值型还是分类型——从而判断你需要执行回归还是分类。如果变量是分类的，这个问题将没有意义。（蓝色比红色大吗？良性比恶性大吗？）如果变量是数值型的，它就有意义。（1.5小时比2.25小时多吗？500,000美元比400,000美元多吗？）但在应用这个启发式方法时要小心：有时分类变量在你的数据中会被编码为数字（例如，“1”代表“良性”，“0”代表“恶性”）。在这些情况下，你必须询问标签的*含义*（“良性”和“恶性”），而不是它们的值（“1”和“0”）。

### 7.4 探索数据集

在本章和下一章中，我们将研究一个包含932笔加利福尼亚州萨克拉门托房地产交易的数据集¹，该数据最初发表在《萨克拉门托蜜蜂报》上。我们首先需要制定一个我们想要回答的精确问题。在这个例子中，我们的问题再次是预测性的：我们能否使用加利福尼亚州萨克拉门托地区房屋的大小来预测其售价？一个严格、定量的答案可能有助于房地产经纪人向客户建议特定房源的价格是否公平，或者如何为新房源定价。我们通过加载和检查数据以及设置种子值来开始分析。

```python
import altair as alt
import numpy as np
import pandas as pd
from sklearn.model_selection import GridSearchCV, train_test_split
from sklearn.compose import make_column_transformer
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn import set_config

# Output dataframes instead of arrays
set_config(transform_output="pandas")
```

```python
np.random.seed(10)

sacramento = pd.read_csv("data/sacramento.csv")
sacramento
```

| | city | zip | beds | baths | sqft | type | price |
|---|---|---|---|---|---|---|---|
| 0 | SACRAMENTO | z95838 | 2 | 1.0 | 836 | Residential | 59222 |
| 1 | SACRAMENTO | z95823 | 3 | 1.0 | 1167 | Residential | 68212 |
| 2 | SACRAMENTO | z95815 | 2 | 1.0 | 796 | Residential | 68880 |
| 3 | SACRAMENTO | z95815 | 2 | 1.0 | 852 | Residential | 69307 |
| 4 | SACRAMENTO | z95824 | 2 | 1.0 | 797 | Residential | 81900 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 927 | SACRAMENTO | z95829 | 4 | 3.0 | 2280 | Residential | 232425 |
| 928 | SACRAMENTO | z95823 | 3 | 2.0 | 1477 | Residential | 234000 |
| 929 | CITRUS_HEIGHTS | z95610 | 3 | 2.0 | 1216 | Residential | 235000 |
| 930 | ELK_GROVE | z95758 | 4 | 2.0 | 1685 | Residential | 235301 |
| 931 | EL_DORADO_HILLS | z95762 | 3 | 2.0 | 1362 | Residential | 235738 |

| | latitude | longitude |
|---|---|---|
| 0 | 38.631913 | -121.434879 |
| 1 | 38.478902 | -121.431028 |
| 2 | 38.618305 | -121.443839 |
| 3 | 38.616835 | -121.439146 |
| 4 | 38.519470 | -121.435768 |
| ... | ... | ... |
| 927 | 38.457679 | -121.359620 |
| 928 | 38.499893 | -121.458890 |
| 929 | 38.708824 | -121.256803 |
| 930 | 38.417000 | -121.397424 |
| 931 | 38.655245 | -121.075915 |

[932 行 x 9 列]

科学问题指导我们的初步探索：我们感兴趣的数据列是`sqft`（房屋大小，以可居住平方英尺为单位）和`price`（房屋售价，以美元（USD）为单位）。第一步是将数据可视化为散点图，其中我们将预测变量（房屋大小）放在x轴上，将我们想要预测的响应变量（售价）放在y轴上。

> **注意：** 鉴于图7.1中y轴的单位是美元，我们格式化轴标签，在房屋价格前加上美元符号，并为较大的数字添加逗号以提高可读性。我们可以通过在y编码通道上使用`.axis(format="$,.0f")`在`altair`中实现这一点。

```python
scatter = alt.Chart(sacramento).mark_circle().encode(
    x=alt.X("sqft")
        .scale(zero=False)
        .title("House size (square feet)"),
    y=alt.Y("price")
        .axis(format="$,.0f")
```

¹https://support.spatialkey.com/spatialkey-sample-csv-data/

## 7.5 K近邻回归

与分类情况类似，我们也可以在回归中使用基于K近邻的方法进行预测。让我们先取图7.1中的一个小样本数据，了解K近邻在回归场景中是如何工作的，然后再深入创建模型并评估其对房屋销售价格的预测效果。选取这个子样本是为了用少量数据点来说明K近邻回归的机制；本章稍后我们将使用全部数据。

图7.1展示了该图。我们可以看到，在加利福尼亚州萨克拉门托市，随着房屋面积的增大，其销售价格也随之上升。因此，我们可以推断，或许可以利用尚未售出房屋的面积（我们不知道其销售价格）来预测其最终售价。请注意，我们并非在此暗示更大的房屋面积*导致*更高的售价；只是说房价往往随房屋面积增加而上涨，并且我们或许可以利用后者来预测前者。

![](img/5b368d32226263d46af1c79e942ab764_276_0.png)

**图 7.1** 价格（美元）与房屋面积（平方英尺）的散点图。

为了抽取一个大小为30的小随机样本，我们将对`sacramento`数据框使用`sample`方法，并指定我们希望选择n=30行。

```
small_sacramento = sacramento.sample(n=30)
```

接下来，假设我们在萨克拉门托看中了一套2000平方英尺的房子，标价为35万美元。我们是否应该按要价购买这套房子？还是说它定价过高，我们应该出价更低？在没有其他信息的情况下，我们可以利用已有的数据，根据已观察到的销售价格来预测销售价格，从而对这个问题的答案有个初步判断。但在图7.2中，你可以看到我们没有*恰好*2000平方英尺房屋的观测数据。我们该如何预测其销售价格呢？

```
small_plot = alt.Chart(small_sacramento).mark_circle(opacity=1).encode(
    x=alt.X("sqft")
        .scale(zero=False)
        .title("House size (square feet)"),
    y=alt.Y("price")
        .axis(format="$,.0f")
        .title("Price (USD)")
)

# add an overlay to the base plot
line_df = pd.DataFrame({"x": [2000]})
rule = alt.Chart(line_df).mark_rule(strokeDash=[6], size=1.5, color="black").
    encode(x="x")

small_plot + rule
```

我们将沿用第5章和第6章的相同思路，利用新关注点附近的邻近点来建议/预测其可能的销售价格。对于图7.2所示的示例，我们找到并标记了与我们关注的2000平方英尺房屋观测点最近的5个邻居。

```
small_sacramento["dist"] = (2000 - small_sacramento["sqft"]).abs()
nearest_neighbors = small_sacramento.nsmallest(5, "dist")
nearest_neighbors
```

| | city | zip | beds | baths | sqft | type | price |
|---|---|---|---|---|---|---|---|
| 298 | SACRAMENTO | z95823 | 4 | 2.0 | 1900 | Residential | 361745 |
| 718 | ANTELOPE | z95843 | 4 | 2.0 | 2160 | Residential | 290000 |
| 748 | ROSEVILLE | z95678 | 3 | 2.0 | 1744 | Residential | 326951 |
| 252 | SACRAMENTO | z95835 | 3 | 2.5 | 1718 | Residential | 250000 |
| 211 | RANCHO_CORDOVA | z95670 | 3 | 2.0 | 1671 | Residential | 175000 |

| | latitude | longitude | dist |
|---|---|---|---|
| 298 | 38.487409 | -121.461413 | 100 |
| 718 | 38.704554 | -121.354753 | 160 |
| 748 | 38.771917 | -121.304439 | 256 |
| 252 | 38.676658 | -121.528128 | 282 |
| 211 | 38.591477 | -121.315340 | 329 |

![](img/5b368d32226263d46af1c79e942ab764_278_0.png)

**图 7.2** 价格（美元）与房屋面积（平方英尺）的散点图，垂直线表示x轴上的2000平方英尺。

图7.3展示了我们关注的2000平方英尺新房与5个最近邻居（按房屋面积计算）在房屋面积上的差异。既然我们已经获得了这些最近邻居，就可以利用它们的值来预测新房的销售价格。具体来说，我们可以取这5个值的平均值作为我们的预测值，如图7.4中的红点所示。

```
prediction = nearest_neighbors["price"].mean()
prediction
```

```
280739.2
```

我们的预测价格是280,739美元（在图7.4中显示为红点），远低于35万美元；也许我们想出价低于房屋的广告标价。但这仅仅是故事的开始。在K近邻回归中，我们仍然面临着与K近邻分类相同的所有未解问题：我们应该选择哪个$K$值？我们的模型在预测方面表现如何？在接下来的几节中，我们将在K近邻回归的背景下解决这些问题。

![](img/5b368d32226263d46af1c79e942ab764_279_0.png)

**图 7.3** 价格（美元）与房屋面积（平方英尺）的散点图，线条连接至5个最近邻居（以橙色高亮显示）。

![](img/5b368d32226263d46af1c79e942ab764_279_1.png)

**图 7.4** 价格（美元）与房屋面积（平方英尺）的散点图，基于5个最近邻居预测的2000平方英尺房屋价格以红点表示。

我们在此想强调K近邻回归算法的一个优势，即它能够很好地处理非线性关系（即，如果关系不是一条直线）。这源于使用最近邻来预测值。该算法对数据必须呈现何种形态才能工作几乎没有假设。

## 7.6 训练、评估和调优模型

像往常一样，我们必须首先将一些测试数据锁起来，只在选定最终模型后才回来使用。我们现在就来处理这件事。请注意，在本章的剩余部分，我们将使用整个萨克拉门托数据集，而不是本章前面使用的30个点的小样本（图7.2）。

> 注意：我们没有像第6章那样在这里指定`stratify`参数，因为`train_test_split`函数无法基于定量变量进行分层。

```
sacramento_train, sacramento_test = train_test_split(
    sacramento, train_size=0.75
)
```

接下来，我们将使用交叉验证来选择$K$。在K近邻分类中，我们使用准确率来查看我们的预测与真实标签的匹配程度。在回归设置中，我们不能使用相同的指标，因为我们的预测几乎永远不会*完全*匹配真实的响应变量值。因此，在K近邻回归的背景下，我们将使用均方根预测误差（RMSPE）来代替。计算RMSPE的数学公式为：

$$\text{RMSPE} = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2}$$

其中：

- $n$ 是观测值的数量，
- $y_i$ 是第 $i^{\text{th}}$ 个观测值的观测值，以及
- $\hat{y}_i$ 是第 $i^{\text{th}}$ 个观测值的预测值。

![](img/5b368d32226263d46af1c79e942ab764_281_0.png)

**图 7.5** 价格（美元）与房屋面积（平方英尺）的散点图，包含示例预测（橙色线）以及这些预测与真实响应值相比的误差（垂直线）。

换句话说，我们计算测试（或验证）集中每个观测值的预测值与真实响应值之间的*平方*差，计算平均值，然后最后取平方根。我们使用*平方*差（而不仅仅是差值）的原因是，差值可以是正的也可以是负的，也就是说，我们可能高估或低估了真实响应值。图7.5展示了预测值与真实响应值之间的正负差异。因此，如果我们想衡量误差——即我们的预测值与真实响应值之间的距离概念——我们希望确保只累加正值，其中较大的正值代表较大的错误。如果预测值非常接近真实值，那么RMSPE就会很小。另一方面，如果预测值与真实值相差很大，那么RMSPE就会相当大。当我们使用交叉验证时，我们将选择使RMSPE最小的$K$值。

> **注意：** 当使用许多代码包时，我们将获得用于评估K近邻回归模型预测质量的评估输出，其标签为“RMSE”，即“均方根误差”。为什么会这样，而不是RMSPE？在统计学中，我们试图用非常精确的语言来表明我们是在计算训练数据上的预测误差（*样本内*预测）与在测试数据上（*样本外*预测）的表现相对。当在训练数据上进行预测并评估预测质量时，我们称之为 RMSE。相比之下，当在测试或验证数据上进行预测并评估预测质量时，我们称之为 RMSPE。计算 RMSE 和 RMSPE 的公式完全相同；唯一的区别在于 *ys* 是训练数据还是测试数据。但许多人对两者都只使用 RMSE，并依赖上下文来表示正在计算均方根误差的数据是哪种。

既然我们知道了如何评估模型对数值的预测效果，现在让我们用 Python 来执行交叉验证并选择最优的 *K*。首先，我们将创建一个列转换器来预处理数据。请注意，我们在预处理中包含标准化是为了养成好习惯，但由于我们只有一个预测变量，这在技术上并非必要；不存在比较两个不同尺度预测变量的风险。接下来，我们为 K-NN 回归创建一个模型管道。请注意，我们现在使用 `KNeighborsRegressor` 模型对象来表示回归问题，这与前几章的分类问题不同。使用 `KNeighborsRegressor` 本质上是告诉 `scikit-learn`，我们需要使用不同的指标（而不是准确率）来进行调优和评估。接下来，我们指定一个参数网格，包含从 1 到 200 的邻居数量。然后我们创建一个 5 折的 `GridSearchCV` 对象，并传入管道和参数网格。这里有一个额外的轻微复杂之处：与 `scikit-learn` 中的分类模型（默认使用准确率进行调优，正如我们所期望的）不同，`scikit-learn` 中的回归模型默认不使用 RMSPE 进行调优。因此，我们需要通过将 `scoring` 参数设置为 `"neg_root_mean_squared_error"` 来指定我们希望使用 RMSPE 进行调优。

> **注意：** 我们通过检查 `sacr_pipeline.get_params()` 的输出获得了表示邻居数量的参数标识符 `"kneighborsregressor__n_neighbors"`，正如我们在**第 5 章**中所做的那样。

```python
# import the K-NN regression model
from sklearn.neighbors import KNeighborsRegressor

# preprocess the data, make the pipeline
sacr_preprocessor = make_column_transformer((StandardScaler(), ["sqft"]))
sacr_pipeline = make_pipeline(sacr_preprocessor, KNeighborsRegressor())

# create the 5-fold GridSearchCV object
param_grid = {
    "kneighborsregressor__n_neighbors": range(1, 201, 3),
}
sacr_gridsearch = GridSearchCV(
    estimator=sacr_pipeline,
    param_grid=param_grid,
    cv=5,
    scoring="neg_root_mean_squared_error",
)
```

接下来，我们通过调用 sacr_gridsearch 的 fit 方法来运行交叉验证。请注意输入特征使用了两个方括号（sacramento_train[["sqft"]]），这会创建一个单列的数据框。正如我们在第 3 章学到的，我们可以通过传递列名列表来获取包含列子集的数据框；["sqft"] 是一个包含一个项目的列表，因此我们获得了一个单列的数据框。如果我们只使用一个方括号（sacramento_train["sqft"]），我们将获得一个序列。在 scikit-learn 中，将输入特征作为数据框处理比作为序列更容易，因此我们这里选择使用两个方括号。另一方面，响应变量可以是一个序列，所以我们那里只使用一个方括号（sacramento_train["price"]）。

与第 6 章一样，一旦模型拟合完成，我们将把 cv_results_ 输出包装在一个数据框中，仅提取相关列，基于 5 折计算标准误差，并将参数列重命名以使其更具可读性。

```python
# fit the GridSearchCV object
sacr_gridsearch.fit(
    sacramento_train[["sqft"]],  # A single-column data frame
    sacramento_train["price"]  # A series
)

# Retrieve the CV scores
sacr_results = pd.DataFrame(sacr_gridsearch.cv_results_)
sacr_results["sem_test_score"] = sacr_results["std_test_score"] / 5**(1/2)
sacr_results = (
    sacr_results[[
        "param_kneighborsregressor__n_neighbors",
        "mean_test_score",
        "sem_test_score"
    ]]
    .rename(columns={"param_kneighborsregressor__n_neighbors": "n_neighbors"})
)
sacr_results
```

| n_neighbors | mean_test_score | sem_test_score |
|---|---|---|
| 0 | 1 | -117365.988307 | 2715.383001 |
| 1 | 4 | -93956.523683 | 2466.200227 |
| 2 | 7 | -89859.401722 | 2739.713448 |
| 3 | 10 | -87893.534919 | 2958.587153 |
| 4 | 13 | -86444.413831 | 3383.712997 |
| ... | ... | ... | ... |
| 62 | 187 | -92909.550051 | 2562.784826 |
| 63 | 190 | -93137.289780 | 2511.564001 |
| 64 | 193 | -93395.588763 | 2492.272799 |
| 65 | 196 | -93671.588088 | 2473.312705 |
| 66 | 199 | -93986.752272 | 2473.048651 |

[67 rows x 3 columns]

在 `sacr_results` 结果数据框中，我们看到 `n_neighbors` 变量包含 $K$ 的值，而 `mean_test_score` 变量包含通过交叉验证估计的 RMSPE 值……等一下！RMSPE 不应该是非负的吗？回想一下，当我们在 `GridSearchCV` 对象中指定 `scoring` 参数时，我们使用了值 "neg_root_mean_squared_error"。看到开头的 `neg_` 了吗？那代表*负的*。事实证明，`scikit-learn` 在调优模型时总是试图*最大化*分数。但我们在调优回归模型时希望*最小化* RMSPE。因此，`scikit-learn` 通过使用*负的* RMSPE 来解决这个问题。这有点绕，但我们需要再添加一个步骤将负的 RMSPE 转换回常规的 RMSPE。

```python
sacr_results["mean_test_score"] = -sacr_results["mean_test_score"]
sacr_results
```

| n_neighbors | mean_test_score | sem_test_score |
|---|---|---|
| 0 | 1 | 117365.988307 | 2715.383001 |
| 1 | 4 | 93956.523683 | 2466.200227 |
| 2 | 7 | 89859.401722 | 2739.713448 |
| 3 | 10 | 87893.534919 | 2958.587153 |
| 4 | 13 | 86444.413831 | 3383.712997 |
| ... | ... | ... | ... |
| 62 | 187 | 92909.550051 | 2562.784826 |
| 63 | 190 | 93137.289780 | 2511.564001 |
| 64 | 193 | 93395.588763 | 2492.272799 |
| 65 | 196 | 93671.588088 | 2473.312705 |
| 66 | 199 | 93986.752272 | 2473.048651 |

[67 rows x 3 columns]

好了，现在 `mean_test_score` 变量实际上包含了不同邻居数量对应的 RMSPE 值。最后，`sem_test_score` 变量包含我们交叉验证 RMSPE 估计的标准误差，这是衡量我们对均值不确定性的指标。粗略地说，如果你估计的平均 RMSPE 是 $100,000，标准误差是 $1,000，你可以预期*真实*的 RMSPE 大致在 $99,000 到 $101,000 之间（尽管它可能超出这个范围）。

图 7.6 可视化了 RMSPE 如何随邻居数量 $K$ 的变化而变化。我们取*最小*的 RMSPE 来找到邻居数量的最佳设置。最小的 RMSPE 出现在 $K$ 为 55 时。

要查看哪个参数值对应于最小的 RMSPE，我们也可以访问原始拟合的 `GridSearchCV` 对象的 `best_params_` 属性。请注意，像我们上面那样可视化结果仍然很有用，因为它提供了关于模型性能如何变化的额外信息。

```python
sacr_gridsearch.best_params_
```

```
{'kneighborsregressor__n_neighbors': 55}
```

## 7.7 欠拟合与过拟合

与分类的情况类似，通过将邻居数量设置得过小或过大，会导致 RMSPE 增加，如图 7.6 所示。这里发生了什么？

图 7.7 可视化了不同 $K$ 设置对回归模型的影响。每个图显示了我们的 K-NN 回归模型对房屋销售价格的预测值，对应于 6 个不同的 $K$ 值：1、3、25、55、250 和 699（即所有训练数据）。对于每个模型，我们预测数据集中观察到的可能房屋大小范围（这里是 500 到 5,000 平方英尺）的价格，并将预测价格绘制为橙色线。

图 7.7 显示，当 $K = 1$ 时，橙色线完美地穿过（几乎）我们所有的训练观测点。这是因为我们的预测

## 第七章 回归 I：K-近邻算法

![](img/5b368d32226263d46af1c79e942ab764_286_0.png)

![](img/5b368d32226263d46af1c79e942ab764_286_1.png)

![](img/5b368d32226263d46af1c79e942ab764_286_2.png)

![](img/5b368d32226263d46af1c79e942ab764_286_3.png)

![](img/5b368d32226263d46af1c79e942ab764_286_4.png)

![](img/5b368d32226263d46af1c79e942ab764_286_5.png)

图 7.7 展示了针对六个不同$K$值，K-NN回归模型预测的房价（以橙色线表示）。

对于给定区域的预测值（通常）仅依赖于单个观测值。一般来说，当$K$值过小时，预测线会非常贴近训练数据，即使它并非完美匹配。如果我们使用来自萨克拉门托房地产市场的另一组不同的房价和面积训练数据集，我们最终会得到完全不同的预测结果。换句话说，模型*过度受*数据影响。由于模型如此紧密地跟随训练数据，它将无法对新的观测值做出准确的预测，而这些新观测值通常不会具有与原始训练数据相同的波动。回顾分类章节，这种模型受噪声数据影响过大的行为被称为*过拟合*；我们在回归的语境中也使用这个术语。

那么图 7.7 中$K$值相当大的情况呢，比如$K = 250$或 699？在这种情况下，橙色线变得极其平滑，实际上当$K$等于整个数据集中的数据点数量时，它会变成一条水平线。这是因为对于给定的x值（此处为房屋面积），我们的预测值依赖于许多邻近的观测值；在$K$等于数据集大小的情况下，预测值仅仅是数据集中房价的平均值（完全忽略了房屋面积）。与$K = 1$的例子相反，这条平滑、不灵活的橙色线并没有非常紧密地跟随训练观测值。换句话说，模型*受*训练数据的影响*不足*。回顾分类章节，这种行为被称为*欠拟合*；我们在回归的语境中再次使用这个术语。

理想情况下，我们想要的既不是上述两种情况之一。相反，我们希望一个模型能够（1）遵循训练数据的整体“趋势”，这样模型实际上利用训练数据学习到了有用的东西，并且（2）不跟随噪声波动，这样我们才能有信心地认为我们的模型能够很好地迁移/泛化到其他新数据。如果我们探索其他$K$值，特别是$K = 55$（如交叉验证所建议的），我们可以看到它实现了这个目标：它遵循了房价随面积增加的趋势，但又没有过多地受到价格特异性波动的影响。所有这些都类似于$K$值的选择如何影响K-NN分类，正如前一章所讨论的那样。

## 7.8 在测试集上评估

为了评估我们的模型在预测未见数据时的表现，我们将在测试数据上评估其RMSPE。为此，我们首先需要使用$K = 55$个邻居在整个训练数据集上重新训练K-NN回归模型。正如我们在第6章所看到的，我们不必手动完成这项工作；`scikit-learn`会自动为我们完成。为了使用最佳模型在测试数据上进行预测，我们可以使用拟合好的`GridSearchCV`对象的`predict`方法。然后，我们使用`mean_squared_error`函数（传入`y_true`和`y_pred`参数）来计算均方预测误差，最后取平方根得到RMSPE。我们不直接使用`score`方法（如第6章那样）的原因是，`KNeighborsRegressor`模型使用的默认评分指标与RMSPE不同。

```python
from sklearn.metrics import mean_squared_error

sacramento_test["predicted"] = sac_gridsearch.predict(sacramento_test)
RMSPE = mean_squared_error(
    y_true=sacramento_test["price"],
    y_pred=sacramento_test["predicted"]
) ** (1/2)
RMSPE
```

87498.86808211416

我们最终模型的测试误差（通过RMSPE评估）为$87,499。请注意，RMSPE的单位与响应变量相同。换句话说，在新的观测值上，我们预计预测误差*大约*为$87,499。从一个角度来看，这是个好消息：这与我们调优模型的交叉验证RMSPE估计值（$85,578）大致相同，因此我们可以说该模型似乎能够很好地泛化到它从未见过的新数据。然而，就像K-NN分类的情况一样，这个RMSPE值是否*好*——即大约$87,499的误差是否可接受——完全取决于具体应用。在这个应用中，这个误差并非大到无法接受，但也不可忽略；$87,499可能代表了购房者预算的很大一部分，可能会决定他们是否有能力对一栋房子出价。

最后，图 7.8 展示了我们的最终模型在萨克拉门托地区可能遇到的房屋面积范围内所做的预测。请注意，我们并非只为数据中恰好出现的那些房屋面积进行预测，而是为数据集中最小值到最大值之间（大约500到5000平方英尺）均匀分布的数值进行预测。我们将这条预测线叠加在原始房价数据的散点图上，以便我们能够定性地评估模型是否似乎很好地拟合了数据。你已经在本章中看到过一些类似的图，但这里我们也提供了生成它的代码作为学习机会。

```python
# Create a grid of evenly spaced values along the range of the sqft data
sqft_prediction_grid = pd.DataFrame({
    "sqft": np.arange(sacramento["sqft"].min(), sacramento["sqft"].max(), 10)
})
# Predict the price for each of the sqft values in the grid
sqft_prediction_grid["predicted"] = sacr_gridsearch.predict(sqft_prediction_grid)

# Plot all the houses
base_plot = alt.Chart(sacramento).mark_circle(opacity=0.4).encode(
    x=alt.X("sqft")
        .scale(zero=False)
        .title("House size (square feet)"),
    y=alt.Y("price")
        .axis(format="$,.0f")
        .title("Price (USD)")
)

# Add the predictions as a line
sacr_preds_plot = base_plot + alt.Chart(
    sqft_prediction_grid,
    title=f"K = {best_k_sacr}"
).mark_line(
    color="#ff7f0e"
).encode(
    x="sqft",
    y="predicted"
)

sacr_preds_plot
```

![](img/5b368d32226263d46af1c79e942ab764_289_0.png)

**图 7.8** 最终K-NN回归模型的房价预测值（橙色线）。

## 7.9 多变量K-NN回归

与K-NN分类一样，我们可以在K-NN回归中使用多个预测变量。在这种情况下，我们对预测变量的尺度存在同样的担忧。同样，预测是通过识别与我们想要预测的新点最近的$K$个观测值来做出的；任何尺度较大的变量都会比尺度较小的变量产生大得多的影响。因此，我们应该重新定义管道中的预处理器，以包含所有预测变量。

请注意，在K-NN回归中，我们对预测变量选择的担忧与K-NN分类相同：拥有更多的预测变量**并不**总是更好，选择使用哪些预测变量对预测质量有潜在的巨大影响。幸运的是，我们也可以在K-NN回归中使用第6章的预测变量选择算法。由于算法相同，我们将在本章中不再重复介绍。

我们现在将使用`scikit-learn`演示对萨克拉门托房地产数据的多变量K-NN回归分析。这次我们将使用房屋面积（以平方英尺为单位）以及卧室数量作为我们的预测变量，并继续使用房屋售价作为我们试图预测的响应变量。在开始建模数据之前，进行探索性数据分析（例如可视化数据）总是一个好习惯。图 7.9 显示，卧室数量可能提供有用的信息来帮助预测房屋的售价。

```python
plot_beds = alt.Chart(sacramento).mark_circle().encode(
    x=alt.X("beds").title("Number of Bedrooms"),
    y=alt.Y("price").title("Price (USD)").axis(format="$,.0f"),
)

plot_beds
```

图 7.9 显示，随着卧室数量的增加，房屋售价也趋于增加，但这种关系相当弱。将卧室数量添加到我们的模型中是否能提高我们预测价格的能力？要回答这个问题，我们将需要创建一个新的K-NN回归模型，使用房屋面积和卧室数量，然后我们可以将其与我们之前仅使用房屋面积的模型进行比较。我们现在就开始做。

首先，我们将为分析构建一个新的模型对象和预处理器。请注意，我们将列表`["sqft", "beds"]`传递给`make_column_transformer`函数，以表示我们有两个预测变量。

## 7.9 房屋售价与卧室数量的散点图

此外，我们在`KNeighborsRegressor`中未指定`n_neighbors`，这意味着我们希望该参数由`GridSearchCV`来调优。

```python
sacr_preprocessor = make_column_transformer((StandardScaler(), ["sqft", "beds"]))
sacr_pipeline = make_pipeline(sacr_preprocessor, KNeighborsRegressor())
```

接下来，我们将使用`GridSearchCV`对象进行5折交叉验证，通过最小化RMSPE来选择邻居数量：

```python
# 创建5折GridSearchCV对象
param_grid = {
    "kneighborsregressor__n_neighbors": range(1, 50),
}

sacr_gridsearch = GridSearchCV(
    estimator=sacr_pipeline,
    param_grid=param_grid,
    cv=5,
    scoring="neg_root_mean_squared_error"
)

sacr_gridsearch.fit(
    sacramento_train[["sqft", "beds"]],
    sacramento_train["price"]
)

# 获取交叉验证分数
sacr_results = pd.DataFrame(sacr_gridsearch.cv_results_)
```

```python
sacr_results["sem_test_score"] = sacr_results["std_test_score"] / 5**(1/2)
sacr_results["mean_test_score"] = -sacr_results["mean_test_score"]
sacr_results = (
    sacr_results[[
        "param_kneighborsregressor__n_neighbors",
        "mean_test_score",
        "sem_test_score"
    ]]
    .rename(columns={"param_kneighborsregressor__n_neighbors" : "n_neighbors"})
)

# 仅显示RMSPE最小的那一行
sacr_results.nsmallest(1, "mean_test_score")
```

| n_neighbors | mean_test_score | sem_test_score |
| :--- | :--- | :--- |
| 29 | 85156.027067 | 3376.143313 |

这里我们看到，交叉验证得出的最小估计RMSPE出现在$K = 29$时。如果我们想将这个多元K-NN回归模型与仅使用单一预测变量的模型进行比较（*作为模型调优过程的一部分*，例如，我们正在运行评估和调优分类模型章节中描述的前向选择），那么我们必须比较仅使用训练数据通过交叉验证估计的RMSPE。回顾一下，单一预测变量模型的估计交叉验证RMSPE为$85,578。多元模型的估计交叉验证RMSPE为$85,156。因此，在这种情况下，通过添加这个额外的预测变量，我们并没有大幅度地改进模型。

无论如何，让我们继续分析，看看如何使用多元K-NN回归模型进行预测，并评估其在测试数据上的性能。与之前一样，我们将使用最佳模型，通过拟合好的`GridSearchCV`对象的`predict`方法对测试数据进行预测。最后，我们将使用`mean_squared_error`函数来计算RMSPE。

```python
sacramento_test["predicted"] = sacr_gridsearch.predict(sacramento_test)
RMSPE_mult = mean_squared_error(
    y_true=sacramento_test["price"],
    y_pred=sacramento_test["predicted"]
)**(1/2)
RMSPE_mult
```

```
85083.2902421959
```

这一次，当我们在相同的数据集上执行K-NN回归，但同时将卧室数量作为预测变量包含进来时，我们得到了$85,083的RMSPE测试误差。图7.10将模型的预测可视化，叠加在数据之上。这一次，预测结果是三维空间中的一个曲面，而不是二维空间中的一条线，因为我们有2个预测变量而不是1个。

**图7.10** K-NN回归模型的预测结果表示为三维空间中的一个曲面，使用三个预测变量（价格、房屋面积和卧室数量）叠加在数据之上。请注意，通常我们不建议使用三维可视化；这里我们使用三维可视化仅用于说明预测曲面的样子，以供学习之用。

我们可以看到，在这种情况下，当我们有2个预测变量时，预测结果形成一个曲面而不是一条线。因为新添加的预测变量（卧室数量）与价格相关（随着价格变化，卧室数量也会变化），并且不完全由房屋面积（我们的另一个预测变量）决定，所以我们获得了用于进行预测的额外有用信息。例如，在这个模型中，我们预测一个面积为2,500平方英尺的房屋的成本通常会随着卧室数量的增加而略有增加。如果没有卧室数量这个额外的预测变量，我们将对这两栋房屋预测相同的价格。

## 7.10 K-NN回归的优势与局限性

与K-NN分类（或任何预测算法）一样，K-NN回归既有优势也有劣势。以下列出一些：

**优势：** K-NN回归

- 是一种简单、直观的算法，
- 对数据必须呈现的形态要求很少，并且
- 能很好地处理非线性关系（即，如果关系不是一条直线）。

**劣势：** K-NN回归

- 随着训练数据量的增加，速度会变得非常慢，
- 在预测变量数量很多时可能表现不佳，并且
- 可能无法很好地预测超出训练数据输入值范围的情况。

## 7.11 练习

本章涵盖内容的练习题可以在配套的练习册仓库²中的“回归 I：K近邻”部分找到。你可以通过点击“launch binder”按钮在浏览器中启动练习册的交互式版本。你也可以通过点击“view worksheet”预览练习册的非交互式版本。如果你决定下载练习册并在自己的机器上运行，请务必遵循第13章中找到的计算机设置说明。这将确保练习册提供的自动反馈和指导能够按预期工作。

²https://worksheets.python.datasciencebook.ca

# 8 回归 II：线性回归

## 8.1 概述

到目前为止，我们已经使用基于K近邻（K-NN）的方法解决了所有的预测问题——包括分类和回归。在回归的背景下，还有另一种常用的方法，称为*线性回归*。本章将介绍线性回归的基本概念，展示如何在Python中使用`scikit-learn`执行线性回归，并将其与K-NN回归相比的优势和劣势进行描述。重点一如既往地放在只有一个预测变量和一个感兴趣的响应变量的情况上；但本章最后会给出一个使用*多元线性回归*的例子，当存在多个预测变量时。

## 8.2 章节学习目标

在本章结束时，读者将能够做到以下几点：

- 使用Python在训练数据上拟合简单和多元线性回归模型。
- 在测试数据上评估线性回归模型。
- 比较和对比从K-NN回归获得的预测与从相同数据集使用线性回归获得的预测。
- 描述线性回归如何受到异常值和多重共线性的影响。

## 8.3 简单线性回归

在上一章的结尾，我们指出了K-NN回归的一些局限性。虽然该方法简单易懂，但K-NN回归在超出训练数据中预测变量范围时预测效果不佳，并且随着训练数据集的增长，该方法的速度会显著变慢。幸运的是，有一种替代K-NN回归的方法——*线性回归*——它解决了这两个局限性。线性回归在实践中也非常常用，因为它提供了一个可解释的数学方程，描述了预测变量和响应变量之间的关系。在本章的第一部分，我们将重点介绍*简单*线性回归，它只涉及一个预测变量和一个响应变量；稍后，我们将考虑*多元*线性回归，它涉及多个预测变量。与K-NN回归类似，简单线性回归涉及预测一个数值响应变量（如比赛时间、房屋价格或身高）；但它为新观测值进行预测的*方式*与K-NN回归截然不同。简单线性回归不是查看K个最近邻并对其值进行平均来预测，而是通过训练数据创建一条最佳拟合直线，然后使用这条直线“查找”预测值。

> **注意：** 虽然我们在前面的章节中没有涉及，但还有另一种流行的分类方法叫做*逻辑回归*（尽管名称有些令人困惑地包含“回归”一词，但它用于分类）。在逻辑回归中——类似于线性回归——你将模型“拟合”到训练数据，然后为每个新观测值“查找”预测值。逻辑回归和K-NN分类的优缺点比较与线性回归和K-NN回归的比较类似。在学习逻辑回归之前，很好地理解线性回归是很有用的。阅读本章后，请参阅分类章节末尾的“其他资源”部分以了解更多关于逻辑回归的信息。

让我们回到第7章的萨克拉门托住房数据，学习如何应用线性回归并将其与K-NN回归进行比较。目前，我们将考虑一个较小版本的住房数据，以帮助使我们的可视化更清晰。回想一下我们的预测问题：我们能否使用加利福尼亚州萨克拉门托地区房屋的面积来预测其售价？具体来说，回想一下我们遇到了一栋新的2,000平方英尺的房子，我们有兴趣购买，广告标价为$350,000。我们应该提供标价吗？还是这个价格过高/过低？为了使用简单线性回归回答这个问题，我们使用我们拥有的数据，在现有的数据点上绘制一条最佳拟合直线。这个小子集数据以及最佳拟合直线如图8.1所示。

![](img/5b368d32226263d46af1c79e942ab764_297_0.png)

**图 8.1** 萨克拉门托房地产数据子集的销售价格与面积散点图，附有最佳拟合线。

该直线的方程为：

$$\text{房屋销售价格} = \beta_0 + \beta_1 \cdot (\text{房屋面积}),$$

其中

- $\beta_0$ 是直线的*纵截距*（当房屋面积为0时的价格）
- $\beta_1$ 是直线的*斜率*（房屋面积每增加一个单位，价格增加的速度）

因此，利用数据找到最佳拟合线，等同于找到*参数化*（对应于）最佳拟合线的系数 $\beta_0$ 和 $\beta_1$。当然，在这个特定问题中，0平方英尺房屋的概念有点荒谬；但你可以将 $\beta_0$ 视为“基础价格”，将 $\beta_1$ 视为每平方英尺空间的价格增量。让我们进一步思考：如果你试图评估一个面积为6*百万*平方英尺的房屋价格，直线方程会发生什么？或者*负*2,000平方英尺呢？事实证明，公式本身不会出错；如果你要求，线性回归会很乐意为这些疯狂的预测值进行预测。但即使你*可以*做出这些大胆的预测，也不应该这样做。你应该只在原始数据范围内进行预测，或许在合理的情况下稍微超出一点。例如，

![](img/5b368d32226263d46af1c79e942ab764_298_0.png)

**图 8.2** 销售价格与面积散点图，附有最佳拟合线，并在2,000平方英尺房屋的预测销售价格处标有一个红点。

图8.1中的数据在低端只达到约600平方英尺，但使用线性回归模型预测500平方英尺的价格可能是合理的。

回到例子。一旦我们有了系数 $\beta_0$ 和 $\beta_1$，我们就可以使用上面的方程，根据我们已有的预测变量值（这里是2,000平方英尺）来评估预测的销售价格。图8.2演示了这个过程。

通过在这个小数据集上使用简单线性回归来预测2,000平方英尺房屋的销售价格，我们得到的预测值是276,027美元。但是等等……简单线性回归究竟是如何选择最佳拟合线的？许多不同的直线都可以穿过数据点。图8.3展示了一些合理的例子。

简单线性回归通过选择一条直线来作为最佳拟合线，这条直线使得其与训练数据中每个观测数据点之间的**平均垂直距离平方**最小化（等同于最小化RMSE）。图8.4将这些垂直距离表示为直线。最后，为了评估简单线性回归模型的预测准确性，我们使用RMSPE——这与我们在K-NN回归中使用的预测性能度量相同。

![](img/5b368d32226263d46af1c79e942ab764_299_0.png)

**图 8.3** 销售价格与面积散点图，展示了多条可能穿过数据点的直线。

![](img/5b368d32226263d46af1c79e942ab764_299_1.png)

**图 8.4** 销售价格与面积散点图，直线表示预测值与观测数据点之间的垂直距离。

## 8.4 Python中的线性回归

我们可以使用`scikit-learn`在Python中执行简单线性回归，其方式与我们执行K-NN回归非常相似。为此，我们不创建`KNeighborsRegressor`模型对象，而是使用`LinearRegression`模型对象；并且像往常一样，我们首先需要从`sklearn`导入它。另一个区别是，在线性回归的背景下，我们不需要选择$K$，因此不需要执行交叉验证。下面我们说明如何使用常规的`scikit-learn`工作流程，根据房屋面积预测房屋销售价格。我们在完整的萨克拉门托房地产数据集上使用简单线性回归方法。

像往常一样，我们从加载包、设置种子、加载数据开始，并将一些测试数据保存在一个锁箱中，以便在选择最终模型后可以回来查看。我们现在就处理这些。

```python
import numpy as np
import altair as alt
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error
from sklearn import set_config

# Output dataframes instead of arrays
set_config(transform_output="pandas")

np.random.seed(1)

sacramento = pd.read_csv("data/sacramento.csv")

sacramento_train, sacramento_test = train_test_split(
    sacramento, train_size=0.75
)
```

现在我们有了训练数据，我们将创建并拟合线性回归模型对象。我们还将通过`coef_[0]`属性提取直线的斜率，以及通过`intercept_`属性提取直线的截距。

```python
# fit the linear regression model
lm = LinearRegression()
lm.fit(
    sacramento_train[["sqft"]],  # A single-column data frame
    sacramento_train["price"]  # A series
)

# make a dataframe containing slope and intercept coefficients
pd.DataFrame({"slope": [lm.coef_[0]], "intercept": [lm.intercept_]})
```

```
slope    intercept
0  137.285652  15642.309105
```

> **注意：** 你在这里会注意到的另一个区别是，我们没有对预测变量进行标准化（即缩放和中心化）。在K-NN模型中，回想一下，模型拟合会根据我们是否先进行标准化而改变。在线性回归中，标准化不会影响拟合（但它*确实*会影响方程中的系数！）。所以如果你想标准化也可以——这不会有什么坏处——但如果你保持预测变量的原始形式，最佳拟合系数通常更容易解释。

我们的系数是（截距）$\beta_0 = 15642$ 和（斜率）$\beta_1 = 137$。这意味着最佳拟合线的方程是

房屋销售价格 $= 15642 + 137 \cdot$ (房屋面积)。

换句话说，该模型预测房屋从0平方英尺的15,642美元开始，每增加一平方英尺，房屋成本增加137美元。最后，我们在测试数据集上进行预测，以评估我们的模型表现如何。

```python
# make predictions
sacramento_test["predicted"] = lm.predict(sacramento_test[["sqft"]])

# calculate RMSPE
RMSPE = mean_squared_error(
    y_true=sacramento_test["price"],
    y_pred=sacramento_test["predicted"]
) ** (1/2)

RMSPE
```

```
85376.59691629931
```

我们最终模型的测试误差（通过RMSPE评估）是85,377美元。请记住，这是响应变量的单位，这里是美元（USD）。这是否意味着我们的模型在基于房屋面积预测销售价格方面“很好”？同样，回答这个问题很棘手，需要了解你打算如何使用预测结果。

为了可视化简单线性回归模型，我们可以绘制在所有可能遇到的房屋面积下的预测销售价格。由于我们的模型是线性的，我们只需要计算最小和最大房屋面积的预测价格，然后用一条直线连接它们。我们将这条预测线叠加在原始房价数据的散点图上，以便我们可以定性地评估模型是否似乎很好地拟合了数据。图8.5展示了结果。

![](img/5b368d32226263d46af1c79e942ab764_302_0.png)

**图 8.5** 完整萨克拉门托房地产数据的销售价格与面积散点图，附有最佳拟合线。

```python
sqft_prediction_grid = sacramento[["sqft"]].agg(["min", "max"])
sqft_prediction_grid["predicted"] = lm.predict(sqft_prediction_grid)

all_points = alt.Chart(sacramento).mark_circle().encode(
    x=alt.X("sqft")
        .scale(zero=False)
        .title("House size (square feet)"),
    y=alt.Y("price")
        .axis(format="$,.0f")
        .scale(zero=False)
        .title("Price (USD)")
)

sacr_preds_plot = all_points + alt.Chart(sqft_prediction_grid).mark_line(
    color="#ff7f0e"
).encode(
    x="sqft",
    y="predicted"
)

sacr_preds_plot
```

## 8.5 比较简单线性回归和K-NN回归

既然我们对简单线性回归和K-NN回归都有了基本的了解，我们可以开始比较和对比这些方法，并且## 8.5. 比较简单线性回归与K-NN回归

![](img/5b368d32226263d46af1c79e942ab764_303_0.png)

![](img/5b368d32226263d46af1c79e942ab764_303_1.png)

**图 8.6** 简单线性回归与K-NN回归的比较。

它们所做的预测。首先，让我们看看简单线性回归模型对萨克拉门托房地产数据（根据房屋面积预测价格）的预测可视化，以及从同一问题中获得的“最佳”K-NN回归模型，如图8.6所示。

我们在图8.6中观察到了哪些差异？一个明显的差异是橙色线条的形状。在简单线性回归中，我们被限制为一条直线，而在K-NN回归中，我们的线条要灵活得多，可以相当曲折。但是，将模型限制为直线有一个主要的可解释性优势。一条直线可以由两个数字定义：垂直截距和斜率。截距告诉我们当所有预测变量都等于0时的预测值；斜率告诉我们，给定预测变量增加一个单位，我们预测响应变量会增加多少单位。K-NN回归，尽管实现和理解起来很简单，但其曲折的线条没有这种可解释性。

然而，在某些情况下，使用简单线性回归模型也可能存在缺点，特别是当响应变量与预测变量之间的关系不是线性的，而是其他形状（例如，曲线或振荡）时。在这些情况下，简单线性回归的预测模型会欠拟合，意味着模型/预测值与实际观测值不太匹配。这样的模型在训练数据上评估模型拟合优度时可能具有相当高的RMSE，在测试数据集上评估模型预测质量时可能具有相当高的RMSPE。在这样的数据集上，K-NN回归可能表现更好。此外，还有其他类型的回归，你可以在未来的书籍中学习，它们可能在预测此类数据时表现得更好。

这两个模型在萨克拉门托房价数据集上的表现如何？在图8.6中，我们还打印了使用未用于训练/拟合模型的测试数据集进行预测计算出的RMSPE。简单线性回归模型的RMSPE略低于K-NN回归模型的RMSPE。考虑到简单线性回归模型也更具可解释性，如果我们在实践中比较这些模型，我们可能会选择使用简单线性回归模型。

最后，请注意，K-NN回归模型在数据的左右边界处变得“平坦”，而线性模型预测的是恒定的斜率。在观测数据范围之外进行预测被称为*外推*；K-NN和线性模型在外推时的行为大不相同。根据应用的不同，平坦或恒定斜率的趋势可能更有意义。例如，如果我们的住房数据略有不同，线性模型实际上可能会为小房子预测一个*负*价格（如果截距$\beta_0$为负），这显然与现实不符。另一方面，房屋面积增加对应房价上涨的趋势可能对大房子也成立，因此K-NN的“平坦”外推可能不符合现实。

## 8.6 多元线性回归

与K-NN分类和K-NN回归一样，我们可以从只有一个预测变量的简单情况扩展到有多个预测变量的情况，这被称为*多元线性回归*。为此，我们采用与K-NN回归非常相似的方法：我们只需通过添加更多预测变量来指定训练数据。但请记住，我们不需要使用交叉验证来选择任何参数，也不需要为线性回归标准化（即，中心化和缩放）数据。再次注意，我们对多个预测变量的担忧与多元K-NN回归和分类中的情况相同：拥有更多的预测变量**并不**总是更好。但由于第6章中的相同预测变量选择算法可以扩展到线性回归的设置，本章将不再重复介绍。

我们将使用萨克拉门托房地产数据来演示多元线性回归，其中房屋面积（以平方英尺为单位）和卧室数量作为我们的预测变量，并继续使用房屋销售价格作为我们的响应变量。`scikit-learn`框架使这变得容易：我们只需将`sqft`和`beds`变量都设置为预测变量，然后照常使用`fit`方法。

```python
mlm = LinearRegression()
mlm.fit(
    sacramento_train[["sqft", "beds"]],
    sacramento_train["price"]
)

LinearRegression()
```

最后，我们在测试数据集上进行预测，以评估模型的质量。

```python
sacramento_test["predicted"] = mlm.predict(sacramento_test[["sqft","beds"]])

lm_mult_test_RMSPE = mean_squared_error(
    y_true=sacramento_test["price"],
    y_pred=sacramento_test["predicted"]
) ** (1/2)
lm_mult_test_RMSPE

82331.04630202598
```

我们的模型通过RMSPE评估的测试误差为$82,331。在有两个预测变量的情况下，我们可以绘制线性回归创建的*最佳拟合平面*，如图8.7所示。

![](img/5b368d32226263d46af1c79e942ab764_305_0.png)

**图 8.7** 线性回归最佳拟合平面叠加在数据之上（使用价格、房屋面积和卧室数量作为预测变量）。请注意，通常我们建议不要使用3D可视化；这里我们使用3D可视化仅用于说明回归平面的样子，以供学习。

我们看到，具有两个预测变量的线性回归的预测形成一个平坦的平面。这是线性回归的标志，不同于我们从K-NN回归等其他方法得到的曲折、灵活的表面。如前所述，这在一个方面可能是有利的，即对于每个预测变量，我们可以从线性回归中获得斜率/截距，从而用数学方式描述该平面。我们可以从模型对象的`coef_`属性中提取这些斜率值，从`intercept_`属性中提取截距，如下所示。

```python
mlm.coef_

array([ 154.59235377, -20333.43213798])

mlm.intercept_

53180.26906624224
```

当我们有多个预测变量时，不容易知道哪个变量对应`mlm.coef_`中的哪个系数。特别是，你会看到上面的`mlm.coef_`只是一个值数组，没有任何变量名。不幸的是，你必须自己进行这种映射：`mlm.coef_`中的系数出现的*顺序*与你训练时使用的预测数据框的列顺序*相同*。因此，由于我们在训练时使用了`sacramento_train[["sqft", "beds"]]`，所以`mlm.coef_[0]`对应于`sqft`，`mlm.coef_[1]`对应于`beds`。一旦你弄清楚了对应关系，你就可以使用这些斜率来编写一个数学方程来描述预测平面：

房屋销售价格 = $\beta_0 + \beta_1 \cdot (\text{房屋面积}) + \beta_2 \cdot (\text{卧室数量})$，

其中：

- $\beta_0$ 是超平面的*垂直截距*（当房屋面积和卧室数量都为0时的价格）
- $\beta_1$ 是第一个预测变量的*斜率*（当你增加房屋面积时，价格增加的速度）
- $\beta_2$ 是第二个预测变量的*斜率*（当你增加卧室数量时，价格增加的速度）

最后，我们可以从上面的模型输出中填入$\beta_0$、$\beta_1$和$\beta_2$的值，以创建数据最佳拟合平面的方程：

房屋销售价格 = $53,180 + 155 \cdot (\text{房屋面积}) - 20,333 \cdot (\text{卧室数量})$

## 8.7. 多重共线性与异常值

这个模型比多元K-NN回归模型更具可解释性；我们可以编写一个数学方程来解释每个预测变量如何影响预测。但一如既往，我们应该质疑多元线性回归与其他工具（如简单线性回归和多元K-NN回归）相比表现如何。如果这种比较是模型调优过程的一部分——例如，如果我们正在尝试多元线性回归和K-NN回归的许多不同预测变量组合——我们必须仅在训练数据上使用交叉验证来执行此比较。但如果我们已经确定了少数（例如，2或3个）调优后的候选模型，并且我们想进行最终比较，我们可以通过比较这些方法在测试数据上的预测误差来进行。

```python
lm_mult_test_RMSPE
```

```
82331.04630202598
```

我们得到多元线性回归模型的RMSPE为$82,331。这个预测误差小于多元K-NN回归模型的预测误差，表明我们可能应该选择线性回归来预测此数据集上的房屋销售价格。回顾本章前面仅具有单个预测变量的简单线性回归模型，我们看到该模型的RMSPE为$85,377，略高于我们更复杂模型的RMSPE。我们具有两个预测变量的模型在测试数据上的拟合略优于仅有一个预测变量的模型。如前所述，情况并非总是如此：有时包含更多预测变量可能会对未见过的测试数据的预测性能产生负面影响。

## 8.7 多重共线性与异常值

执行（可能是多元的）线性回归时可能出什么问题？本节将介绍两个常见问题——*异常值*和*共线性预测变量*——并说明它们对预测的影响。

### 8.7.1 异常值

异常值是不遵循其余数据通常模式的数据点。在线性回归的背景下，这些点到最佳拟合线的垂直距离要么比根据其余数据预期的要高得多，要么低得多。异常值的问题在于它们可能对最佳拟合线产生*过大的影响*。一般来说，在没有超出本书范围的高级技术的情况下，很难准确判断哪些数据是异常值。

但为了说明存在异常值时可能发生的情况，图8.8再次展示了萨克拉门托住房数据的一个小子集，只是我们添加了*一个*数据点（以红色突出显示）。这栋房子面积为5,000平方英尺，但售价仅为50,000美元。数据分析师并不知道，这栋房子是以极低的价格由父母卖给孩子的。当然，这并不代表其他数据点所遵循的真实房地产市场价值；该数据点是一个*异常值*。橙色线是我们绘制的原始最佳拟合线，红色线是包含该异常值后的新最佳拟合线。你可以看到红线与橙线有多大不同，这完全是由那一个额外的异常值数据点造成的。

![](img/5b368d32226263d46af1c79e942ab764_308_0.png)

**图 8.8** 数据子集的散点图，异常值以红色突出显示。

幸运的是，如果你有足够的数据，包含一两个异常值——只要它们的值不是*太*离谱——通常不会对最佳拟合线产生很大影响。图8.9展示了当使用整个原始萨克拉门托训练数据时，之前那个异常值数据点如何影响最佳拟合线。你可以看到，在这个更大的数据集上，添加异常值后线条的变化要小得多。然而，在使用线性回归时，批判性地思考任何单个数据点对模型的影响程度仍然很重要。

![](img/5b368d32226263d46af1c79e942ab764_309_0.png)

**图 8.9** 完整数据的散点图，异常值以红色突出显示。

### 8.7.2 多重共线性

第二个，也是更微妙的问题，可能在执行多变量线性回归时出现。特别是，如果你包含多个彼此之间存在强线性关系的预测变量，描述最佳拟合平面的系数可能非常不可靠——数据的微小变化可能导致系数发生巨大变化。考虑一个使用萨克拉门托住房数据的极端例子，其中房子被两个人测量了两次。由于两个人各自都有轻微的不准确，两次测量可能不完全一致，但它们彼此之间存在非常强的线性关系，如图8.10所示。

如果我们再次在这个数据上拟合多变量线性回归模型，那么最佳拟合平面的回归系数对数据中的确切值非常敏感。例如，如果我们对数据进行极其微小的更改——例如，通过运行交叉验证，它将数据随机分成不同的块——系数会发生很大变化：

最佳拟合 1：房屋售价 = 17,238 + 169 ·(房屋面积 1 (平方英尺)) + -32 ·(房屋面积 2 (平方英尺))。

最佳拟合 2：房屋售价 = 7,041 + -28 ·(房屋面积 1 (平方英尺)) + 166 ·(房屋面积 2 (平方英尺))。

![](img/5b368d32226263d46af1c79e942ab764_310_0.png)

**图 8.10** 人员1测量的房屋面积（平方英尺）与人员2测量的房屋面积（平方英尺）的散点图。

最佳拟合 3：房屋售价 = 15,539 + 135 ·(房屋面积 1 (平方英尺)) + 2 ·(房屋面积 2 (平方英尺))。

因此，在执行多变量线性回归时，避免包含线性关系非常强的预测变量非常重要。然而，这样做的技术超出了本书的范围；请参阅本章末尾的附加资源列表，了解在哪里可以学到更多。

## 8.8 设计新的预测变量

我们在初步探索中非常幸运地找到了一个预测变量（房屋面积），它似乎与我们的响应变量（售价）存在有意义的、近乎线性的关系。但如果我们不能立即找到这样一个好的变量该怎么办呢？嗯，有时事实就是数据中的变量与响应变量的关系不够强，无法提供有用的预测。例如，如果唯一可用的预测变量是“当前房主最喜欢的冰淇淋口味”，我们可能几乎无法使用该变量来预测房屋的售价（除非未来有重大科学发现揭示房地产市场与房主冰淇淋偏好之间的关系）。在这种情况下，唯一的选择是获取更有用变量的测量值。

然而，在许多情况下，预测变量确实与响应变量存在有意义的关系，但这种关系不符合你所选择的回归方法的假设。例如，一个包含两个变量x和y的数据框`df`，如果这两个变量之间存在非线性关系，简单线性回归将无法完全捕捉，如图8.11所示。

```
df

    x          y
0   0.5994     0.288853
1   0.1688     0.092090
2   0.9859     1.021194
3   0.9160     0.812375
4   0.6400     0.212624
..  ...        ...
95  0.7341     0.333609
96  0.8434     0.656970
97  0.3329     0.106273
98  0.7170     0.311442
99  0.7895     0.567003

[100 rows x 2 columns]
```

![](img/5b368d32226263d46af1c79e942ab764_311_0.png)

**图 8.11** 预测变量与响应变量之间存在非线性关系的数据集示例。

![](img/5b368d32226263d46af1c79e942ab764_312_0.png)

**图 8.12** 变换后的预测变量与响应变量之间的关系。

我们不必尝试使用x的线性回归来预测响应变量y，而是可能有一些关于问题的科学背景表明y应该是x的三次函数。因此，在执行回归之前，我们可能*创建一个新的预测变量z*：

```python
df["z"] = df["x"] ** 3
```

然后我们可以使用预测变量z对y进行线性回归，如图8.12所示。在这里你可以看到，变换后的预测变量z帮助线性回归模型做出了更准确的预测。请注意，在图8.11和图8.12之间，y响应值都没有改变；唯一的变化是x值被z值替换了。

变换预测变量（并可能在此过程中组合多个预测变量）的过程被称为*特征工程*。在实际的数据分析问题中，你将需要依靠对问题的深入理解——以及前面章节的数据处理工具——来设计有用的新特征，以提高预测性能。

> **注意：** 特征工程是*调整模型的一部分*，因此你不得使用测试数据来评估你所产生特征的质量。不过，你可以自由使用交叉验证。

## 8.9 回归的其他方面

到目前为止，在本教科书中，我们仅在预测的背景下使用回归。然而，回归也可以被视为一种理解和量化单个变量对感兴趣响应变量影响的方法。在本章的住房示例中，除了使用过去的数据预测未来的售价外，我们可能还对描述房屋面积和卧室数量与房价的个体关系感兴趣，量化这些关系的强度，并评估我们估计其大小的准确性。甚至除此之外，我们可能还对理解预测变量是否*导致*价格变化感兴趣。回归的这些方面远远超出了本书的范围；但你在这里学到的材料应该为你提供一个知识基础，当你转向该主题更高级的书籍时，这将对你大有裨益。

## 8.10 练习

本章涵盖材料的练习题可以在随附的练习册仓库[^1]中的“回归 II：线性回归”行中找到。你可以通过点击“launch binder”按钮在浏览器中启动练习册的交互式版本。你也可以通过点击“view worksheet”预览练习册的非交互式版本。如果你决定下载练习册并在自己的机器上运行，请确保遵循第13章中找到的计算机设置说明。这将确保练习册提供的自动反馈和指导能够按预期运行。

## 8.11 附加资源

- `scikit-learn`网站[^2]是了解过去两章中函数和包的更多细节以及高级用法的绝佳参考。除此之外，它还提供了许多有用的教程[^3]和一份广泛的

[^1]: https://worksheets.python.datasciencebook.ca
[^2]: https://scikit-learn.org/stable/
[^3]: https://scikit-learn.org/stable/tutorial/index.html

## 9. 聚类

### 9.1 概述

作为探索性数据分析的一部分，查看数据中是否存在有意义的子组（或*簇*）通常很有帮助。这种分组可用于多种目的，例如生成新问题或改进预测分析。本章将介绍使用K-means算法进行聚类，包括选择簇数的技术。

### 9.2 章节学习目标

学完本章后，读者将能够：

- 描述聚类技术适用的场景，以及它可能从数据中提取的见解。
- 解释K-means聚类算法。
- 解读K-means分析的输出结果。
- 区分聚类、分类和回归。
- 识别在聚类前何时需要对变量进行缩放，并使用Python完成此操作。
- 使用`scikit-learn`在Python中执行K-means聚类。
- 使用肘部法则为K-means选择簇数。
- 使用彩色散点图在Python中可视化K-means聚类的输出结果。
- 描述K-means聚类算法的优点、局限性和假设。

### 9.3 聚类

聚类是一种数据分析任务，涉及将数据集划分为相关数据的子组。例如，我们可以使用聚类将文档数据集分成对应于主题的组，将人类遗传信息数据集分成对应于祖先亚群的组，或者将在线客户数据集分成对应于购买行为的组。一旦数据被分离，我们就可以，例如，利用这些子组生成关于数据的新问题，并进行预测建模练习。在本课程中，聚类仅用于探索性分析，即揭示数据中的模式。

请注意，聚类与分类或回归是根本不同的任务类型。特别是，分类和回归都是*监督任务*，存在*响应变量*（类别标签或值），并且我们有带有标签/值的过去数据示例，这些示例帮助我们预测未来数据的标签/值。相比之下，聚类是一种*无监督任务*，因为我们试图在没有任何响应变量标签或值帮助的情况下理解和检查数据的结构。这种方法既有优点也有缺点。聚类不需要对数据进行额外的标注或输入。例如，虽然几乎不可能用人工主题标签标注维基百科上的所有文章，但我们可以在没有这些信息的情况下对文章进行聚类，以自动找到对应于主题的分组。然而，由于没有响应变量，评估聚类的“质量”就不那么容易了。对于分类，我们可以使用测试数据集来评估预测性能。在聚类中，没有单一的好的评估方法。在本书中，我们将使用可视化来确定聚类的质量，而将严格的评估留给更高级的课程。

由于没有响应变量，评估聚类的“质量”就不那么容易了。对于分类，我们可以使用测试数据集来评估预测性能。在聚类中，没有单一的好的评估方法。在本书中，我们将使用可视化来确定聚类的质量，而将严格的评估留给更高级的课程。

与分类的情况一样，有许多可能的方法可以用来聚类我们的观测值以寻找子组。在本书中，我们将重点介绍广泛使用的K-means算法 [Lloyd, 1982]。在你未来的学习中，你可能会遇到层次聚类、主成分分析、多维缩放等；有关于从哪里开始学习这些其他方法的更多信息，请参阅本章末尾的附加资源部分。

**注意：** 还有所谓的*半监督*任务，其中只有一部分数据带有响应变量标签/值，但绝大多数没有。目标是尝试揭示数据中的潜在结构，从而能够猜测缺失的标签。这种任务是有益的，例如，当有一个未标记的数据集太大而无法手动标记，但愿意提供一些有信息量的示例标签作为“种子”来猜测所有数据的标签时。

### 9.4 一个说明性示例

在本章中，我们将重点介绍来自`palmerpenguins` R包¹ [Horst *et al.*, 2020] 的一个数据集。该数据集由Kristen Gorman博士和帕尔默站南极长期生态研究站收集，包括在该地区发现的成年企鹅（图9.1）的测量数据 [Gorman *et al.*, 2014]。我们的目标是使用两个变量——企鹅的喙长和鳍长（均以毫米为单位）——来确定我们的数据中是否存在不同类型的企鹅。理解这一点可能有助于我们以数据驱动的方式进行物种发现和分类。请注意，我们将数据集的大小缩减为18个观测值和2个变量；这将帮助我们制作清晰的可视化图表，以说明聚类如何用于学习目的。

在开始之前，我们将设置一个随机种子。这将确保我们的分析是可重复的。正如我们将在本章后面更详细地了解到的，在这里设置种子很重要，因为K-means聚类算法在为每个簇选择起始位置时使用了随机性。

```python
import numpy as np

np.random.seed(6)
```

现在我们可以加载并预览企鹅数据。

```python
import pandas as pd

penguins = pd.read_csv("data/penguins.csv")
penguins
```

¹https://allisonhorst.github.io/palmerpenguins/

![](img/5b368d32226263d46af1c79e942ab764_318_0.png)

图9.1 一只巴布亚企鹅。

| | bill_length_mm | flipper_length_mm |
|---|---|---|
| 0 | 39.2 | 196 |
| 1 | 36.5 | 182 |
| 2 | 34.5 | 187 |
| 3 | 36.7 | 187 |
| 4 | 38.1 | 181 |
| 5 | 39.2 | 190 |
| 6 | 36.0 | 195 |
| 7 | 37.8 | 193 |
| 8 | 46.5 | 213 |
| 9 | 46.1 | 215 |
| 10 | 47.8 | 215 |
| 11 | 45.0 | 220 |
| 12 | 49.1 | 212 |
| 13 | 43.3 | 208 |
| 14 | 46.0 | 195 |
| 15 | 46.7 | 195 |
| 16 | 52.2 | 197 |
| 17 | 46.8 | 189 |

我们将首先使用一个标准化后的数据版本，penguins_standardized，来说明K-means聚类的工作原理（回顾第5章的标准化）。在本章后面，我们将回到原始的企鹅数据，看看如何在聚类流程中自动包含标准化。

```python
penguins_standardized
```

| | bill_length_standardized | flipper_length_standardized |
|---|---|---|
| 0 | -0.641361 | -0.189773 |
| 1 | -1.144917 | -1.328412 |
| 2 | -1.517922 | -0.921755 |
| 3 | -1.107617 | -0.921755 |
| 4 | -0.846513 | -1.409743 |
| 5 | -0.641361 | -0.677761 |
| 6 | -1.238168 | -0.271104 |
| 7 | -0.902464 | -0.433767 |
| 8 | 0.720106 | 1.192860 |
| 9 | 0.645505 | 1.355522 |
| 10 | 0.962559 | 1.355522 |
| 11 | 0.440353 | 1.762179 |
| 12 | 1.205012 | 1.111528 |
| 13 | 0.123299 | 0.786203 |
| 14 | 0.626855 | -0.271104 |
| 15 | 0.757407 | -0.271104 |
| 16 | 1.783170 | -0.108442 |
| 17 | 0.776057 | -0.759092 |

接下来，我们可以使用这个数据集创建一个散点图，看看是否能检测到数据集中的子类型或组。

```python
import altair as alt

scatter_plot = alt.Chart(penguins_standardized).mark_circle().encode(
    x=alt.X("flipper_length_standardized").title("Flipper Length (standardized)"),
    y=alt.Y("bill_length_standardized").title("Bill Length (standardized)")
)
```

根据图9.2中的可视化，我们可能会怀疑数据集中存在几种企鹅子类型。在图9.2中，我们可以大致看到3组观测值，包括：

1.  一个喙长和鳍长都较小的组，
2.  一个鳍长较小但喙长较大的组，以及
3.  一个喙长和鳍长都较大的组。

当我们只有少量变量时，数据可视化是让我们粗略感知此类模式的好工具。但如果我们要对数据进行分组——并选择组数——作为可重复分析的一部分，我们需要一些更自动化的方法。此外，随着聚类时考虑的变量数量增加，通过可视化寻找组变得更加困难。将数据严格分组的方法是使用聚类算法。在本章中，我们将重点介绍*K-means*算法，这是一种广泛使用且通常非常有效的聚类方法，结合用于选择簇数的*肘部法则*。此过程将数据分成组；图9.3显示了这些组，用彩色散点表示。

更高级的示例⁴，你可以用来在本书范围之外继续学习。

- *统计学习导论* [James et al., 2013] 为学习回归提供了很好的下一步。第3章以比我们这里稍高的数学水平涵盖了线性回归，但这不是一个太大的飞跃，因此应该提供一个很好的垫脚石。第6章讨论了当你的数据集有许多预测变量，而你预期只有少数几个相关时，如何选择一个“有信息量”的预测变量子集。第7章涵盖了比线性回归模型更灵活的回归模型，但仍然享有线性回归的计算效率。相比之下，我们之前介绍的K-NN方法确实更灵活，但在处理大量数据时会变得非常慢。

⁴https://scikit-learn.org/stable/auto_examples/index.html#general-examples

![](img/5b368d32226263d46af1c79e942ab764_320_0.png)

**图 9.2** 标准化喙长与标准化鳍长的散点图。

![](img/5b368d32226263d46af1c79e942ab764_320_1.png)

**图 9.3** 按组着色的标准化喙长与标准化鳍长的散点图。

这些组的标签是什么？不幸的是，我们没有任何标签。K-means，像几乎所有聚类算法一样，只输出无意义的“聚类标签”，通常是整数：0、1、2、3等。但在像这样简单的案例中，我们可以轻松地在散点图上可视化聚类，我们可以根据它们在图上的位置为这些组赋予人工标签：

-   鳍长较小且喙长较小（橙色聚类），
-   鳍长较小但喙长较大（蓝色聚类），
-   以及鳍长较大且喙长较大（红色聚类）。

一旦我们做出了这些判断，我们就可以利用它们来指导我们的物种分类，或者对我们的数据提出进一步的问题。例如，我们可能对理解鳍长和喙长之间的关系感兴趣，而这种关系可能因企鹅的类型而异。

## 9.5 K-means

### 9.5.1 衡量聚类质量

K-means算法是一种将数据分组为K个聚类的过程。它从数据的初始聚类开始，然后通过调整数据到聚类的分配来迭代改进，直到无法进一步改进为止。但是，我们如何衡量聚类的“质量”，改进又意味着什么？在K-means聚类中，我们通过聚类的*簇内平方距离和*（WSSD），也称为*惯性*来衡量其质量。计算这个涉及两个步骤。首先，我们通过计算聚类中每个变量在数据点上的均值来找到聚类中心。例如，假设我们有一个包含四个观测值的聚类，并且我们使用两个变量，$x$ 和 $y$，来对数据进行聚类。那么我们将通过以下公式计算聚类中心的坐标，$\mu_x$ 和 $\mu_y$：

$$\mu_x = \frac{1}{4}(x_1 + x_2 + x_3 + x_4) \quad \mu_y = \frac{1}{4}(y_1 + y_2 + y_3 + y_4)$$

在示例的第一个聚类中，有4个数据点。这些点及其聚类中心（标准化鳍长 -0.35，标准化喙长 0.99）在图9.4中突出显示。

计算WSSD的第二步是将聚类中每个点到聚类中心的平方距离相加。我们使用第5章中学到的直线/欧几里得距离公式。在

![](img/5b368d32226263d46af1c79e942ab764_322_0.png)

**图 9.4** `penguins_standardized`数据集示例中的聚类0。观测值是小蓝点，聚类中心突出显示为带有黑色轮廓的大蓝点。

上面的4个观测值聚类示例中，我们将通过以下公式计算WSSD $S^2$：

$$S^2 = ((x_1 - \mu_x)^2 + (y_1 - \mu_y)^2) + ((x_2 - \mu_x)^2 + (y_2 - \mu_y)^2)$$
$$+ ((x_3 - \mu_x)^2 + (y_3 - \mu_y)^2) + ((x_4 - \mu_x)^2 + (y_4 - \mu_y)^2)$$

这些距离在图9.5中用线条表示，对应于企鹅数据示例的第一个聚类。

$S^2$ 的值越大，聚类就越分散，因为大的 $S^2$ 意味着点远离聚类中心。然而，请注意，“大”是相对于聚类变量的*尺度*和聚类中点的数量*两者*而言的。一个点非常接近中心的聚类，如果聚类中有很多数据点，其 $S^2$ 仍然可能很大。

在我们计算了所有聚类的WSSD之后，我们将它们相加得到*总WSSD*。对于我们的示例，这意味着将18个观测值的所有平方距离相加。这些距离在图9.6中用黑线表示。

由于K-means使用直线距离来衡量聚类的质量，它仅限于基于定量变量的聚类。然而，请注意，K-means算法存在变体，以及其他

![](img/5b368d32226263d46af1c79e942ab764_323_0.png)

**图 9.5** `penguins_standardized`数据集示例中的聚类0。观测值是小蓝点，聚类中心突出显示为带有黑色轮廓的大蓝点。观测值到聚类中心的距离用黑线表示。

聚类算法，它们使用其他距离度量来允许对非定量数据进行聚类。这些超出了本书的范围。

### 9.5.2 聚类算法

我们开始K-means算法时，先选择K，并随机将大致相等数量的观测值分配给K个聚类中的每一个。一个随机初始化的示例如图9.7所示。

然后K-means包含两个主要步骤，旨在最小化所有聚类的WSSD之和，即*总WSSD*：

1.  **中心更新：** 计算每个聚类的中心。
2.  **标签更新：** 将每个数据点重新分配到最近的中心所在的聚类。

这两个步骤重复进行，直到聚类分配不再改变。我们在图9.8中展示了K-means的前三次迭代会是什么样子。每一行对应一次迭代，其中左列描绘了中心

![](img/5b368d32226263d46af1c79e942ab764_324_0.png)

**图 9.6** `penguins_standardized`数据集示例中的所有聚类。观测值是小橙点、蓝点和黄点，聚类中心用带有黑色轮廓的较大点表示。观测值到各自聚类中心的距离用黑线表示。

更新，右列描绘了标签更新（即数据到聚类的重新分配）。

请注意，此时我们可以终止算法，因为在第三次迭代中没有任何分配发生变化；从此时起，中心和标签都将保持不变。

> **注意：** K-means是否*保证*在某个时刻停止，还是可能永远迭代下去？事实证明，幸运的是，答案是K-means保证在*某个*迭代次数后停止。对于感兴趣的读者，其逻辑有三个步骤：（1）标签更新和中心更新在每次迭代中都会减少总WSSD，（2）总WSSD始终大于或等于0，以及（3）将数据分配到聚类的方式只有有限种可能。因此，在某个时刻，总WSSD必须停止减少，这意味着没有任何分配发生变化，算法终止。

![](img/5b368d32226263d46af1c79e942ab764_325_0.png)

**图 9.7** 标签的随机初始化。每个聚类用不同的颜色和形状表示。

### 9.5.3 随机重启

与我们在前几章研究的分类和回归模型不同，K-means可能会“陷入”一个糟糕的解决方案。例如，图9.9展示了K-means一次不幸运的随机初始化。

图9.10展示了使用图9.9所示的不幸运随机初始化时，K-means的迭代过程。

这看起来像是对数据的一个相对较差的聚类，但K-means无法改进它。为了解决使用K-means聚类数据时的这个问题，我们应该随机重新初始化标签几次，对每次初始化运行K-means，并选择具有最低最终总WSSD的聚类。

### 9.5.4 选择K

为了使用K-means对数据进行聚类，我们还必须选择聚类的数量K。但与分类不同，我们没有响应变量，也无法使用某种模型预测误差度量进行交叉验证。此外，如果K选择得太小，那么多个聚类会被合并在一起；如果K太大，那么聚类会被细分。在这两种情况下，我们都有可能错过数据中有趣的结构。图9.11说明了K对

第9章. 聚类

306

中心更新

标签更新

迭代 1

喙长（标准化）

迭代 2

喙长（标准化）

迭代 3

喙长（标准化）

鳍长（标准化）

鳍长（标准化）

![](img/5b368d32226263d46af1c79e942ab764_326_0.png)

图 9.8 K-means聚类在penguins_standardized示例数据集上的前三次迭代。每对图对应一次迭代。在每对图中，第一幅图描绘中心更新，第二幅图描绘数据到聚类的重新分配。聚类中心用带有黑色轮廓的较大点表示。

## 9.6 Python 中的 K-means

我们可以在 Python 中使用与前面分类和回归章节类似的工作流程来执行 K-means。回到原始（未标准化的）`penguins` 数据，回顾一下，K-means 聚类使用直线距离来决定哪些点彼此相似。因此，数据中每个变量的*尺度*将影响数据点最终被分配到哪个簇。尺度大的变量在决定簇分配时，其影响将远大于尺度小的变量。为了解决这个问题，我们通常在聚类前对数据进行标准化，以确保每个变量的均值为 0，标准差为 1。scikit-learn 中的 `StandardScaler` 函数可用于实现此目的。

```python
from sklearn.preprocessing import StandardScaler
from sklearn.compose import make_column_transformer
from sklearn import set_config

# Output dataframes instead of arrays
set_config(transform_output="pandas")

preprocessor = make_column_transformer(
    (StandardScaler(), ["bill_length_mm", "flipper_length_mm"]),
    verbose_feature_names_out=False,
)
preprocessor
```

```
ColumnTransformer(transformers=[('standardscaler', StandardScaler(),
                               ['bill_length_mm', 'flipper_length_mm'])],
                  verbose_feature_names_out=False)
```

为了表明我们正在执行 K-means 聚类，我们将创建一个 `KMeans` 模型对象。它至少需要一个参数：簇的数量 `n_clusters`，我们将其设置为 3。

```python
from sklearn.cluster import KMeans

kmeans = KMeans(n_clusters=3)
kmeans
```

```
KMeans(n_clusters=3)
```

为了实际运行 K-means 聚类，我们将预处理器和模型对象组合在一个 `Pipeline` 中，并使用 `fit` 函数。请注意，K-means 算法使用随机初始化分配，但由于我们在本章开头设置了随机种子，因此聚类结果是可重现的。

```python
from sklearn.pipeline import make_pipeline

penguin_clust = make_pipeline(preprocessor, kmeans)
penguin_clust.fit(penguins)
penguin_clust
```

```
Pipeline(steps=[('columntransformer',
                 ColumnTransformer(transformers=[('standardscaler',
                                                StandardScaler(),
                                                ['bill_length_mm',
                                                 'flipper_length_mm'])],
                                  verbose_feature_names_out=False)),
                ('kmeans', KMeans(n_clusters=3))])
```

拟合后的 `KMeans` 对象——即管道中的第二个项目，可通过 `penguin_clust[1]` 访问——包含大量可用于可视化簇、选择 K 值和评估总 WSSD 的信息。让我们首先将簇可视化为彩色散点图。为此，我们首先需要用簇分配来扩充原始的 `penguins` 数据框。我们可以使用聚类对象的 `labels_` 属性（“标签”是聚类中“分配”的常用替代术语）来访问这些分配，并将它们添加到数据框中。

```python
penguins["cluster"] = penguin_clust[1].labels_
penguins
```

| | bill_length_mm | flipper_length_mm | cluster |
|---|---|---|---|
| 0 | 39.2 | 196 | 1 |
| 1 | 36.5 | 182 | 1 |
| 2 | 34.5 | 187 | 1 |
| 3 | 36.7 | 187 | 1 |
| 4 | 38.1 | 181 | 1 |
| 5 | 39.2 | 190 | 1 |
| 6 | 36.0 | 195 | 1 |
| 7 | 37.8 | 193 | 1 |
| 8 | 46.5 | 213 | 2 |
| 9 | 46.1 | 215 | 2 |
| 10 | 47.8 | 215 | 2 |
| 11 | 45.0 | 220 | 2 |
| 12 | 49.1 | 212 | 2 |
| 13 | 43.3 | 208 | 2 |
| 14 | 46.0 | 195 | 0 |
| 15 | 46.7 | 195 | 0 |
| 16 | 52.2 | 197 | 0 |
| 17 | 46.8 | 189 | 0 |

现在我们已经将簇分配包含在 `penguins` 数据框中，我们可以如图 9.13 所示进行可视化。请注意，我们这里绘制的是*未标准化*的数据；如果出于某种原因我们想可视化*标准化*的数据，我们需要先直接使用 `StandardScaler` 预处理器的 `fit` 和 `transform` 函数来获取它。与第 4 章一样，添加 `:N` 后缀可确保 `altair` 将 `cluster` 变量视为名义/分类变量，从而使用离散颜色映射进行可视化。

```python
cluster_plot=alt.Chart(penguins).mark_circle().encode(
    x=alt.X("flipper_length_mm").title("Flipper Length").scale(zero=False),
    y=alt.Y("bill_length_mm").title("Bill Length").scale(zero=False),
    color=alt.Color("cluster:N").title("Cluster"),
)
```

**图 9.13** 根据 K-means 返回的簇分配着色的数据。

如上所述，我们还需要通过找到总 WSSD 与簇数量关系图中的“肘部”位置来选择 K。总 WSSD 存储在聚类对象的 `.inertia_` 属性中（“惯性”是 `scikit-learn` 用来表示 WSSD 的术语）。

```python
penguin_clust[1].inertia_
```

```
4.730719092276117
```

为了计算不同 K 值的总 WSSD，我们将创建一个数据框，其中包含不同的 k 值以及使用每个 k 值运行 K-means 得到的 WSSD。为了创建这个数据框，我们将使用 Python 中所谓的“列表推导式”，我们重复执行一个操作多次并返回一个包含结果的列表。这是一个将数字 0–2 存储在列表中的列表推导式示例：

```python
[n for n in range(3)]
```

```
[0, 1, 2]
```

我们可以将变量 `n` 更改为任何我们喜欢的名称，并且我们也可以在列表推导式中执行任何我们想要的操作。例如，我们可以将 1 到 4 的所有数字平方并存储在列表中：

```python
[number**2 for number in range(1, 5)]
```

```
[1, 4, 9, 16]
```

接下来，我们将使用这种方法计算 K 值从 1 到 9 的 WSSD。对于每个 K 值，我们创建一个新的 `KMeans` 模型，并将其与我们之前创建的预处理器一起包装在 `scikit-learn` 管道中。我们将 WSSD 值存储在一个列表中，该列表将用于创建包含 K 值及其对应 WSSD 的数据框。

> **注意：** 我们创建变量 `ks` 来存储可能的 k 值范围，这样如果我们决定更改要探索的 k 值范围，我们只需要在一个地方更改此范围。否则，很容易忘记在列表推导式或数据框赋值中更新它。如果你多次使用一个值，将其分配给一个变量名以供重用总是最安全的。

```python
ks = range(1, 10)
wssds = [
    make_pipeline(
```

预处理器，
    KMeans(n_clusters=k)  # 创建一个具有 `k` 个簇的新KMeans模型
).fit(penguins)[1].inertia_
for k in ks
]

penguin_clust_ks = pd.DataFrame({
    "k": ks,
    "wssd": wssds,
})

penguin_clust_ks
```

| k | wssd |
|---|---|
| 0 | 1 | 36.000000 |
| 1 | 2 | 11.576264 |
| 2 | 3 | 4.730719 |
| 3 | 4 | 3.343613 |
| 4 | 5 | 2.362131 |
| 5 | 6 | 1.678383 |
| 6 | 7 | 1.293320 |
| 7 | 8 | 0.975016 |
| 8 | 9 | 0.785232 |

现在我们有了包含 `wssd` 和 `k` 列的数据框，我们可以绘制折线图（图 9.14）并寻找“肘部”来确定使用哪个 K 值。

```
elbow_plot = alt.Chart(penguin_clust_ks).mark_line(point=True).encode(
    x=alt.X("k").title("Number of clusters"),
    y=alt.Y("wssd").title("Total within-cluster sum of squares"),
)
```

对于这个数据集，三个簇似乎是正确的选择，因为那是折线“肘部”最明显的地方。在图中，你还可以看到 WSSD 总是递减的，正如我们增加簇数时所预期的那样。然而，肘部图中也可能出现 WSSD 在某一步增加的情况，导致折线上出现一个小凸起。这是因为 K-means 可能由于初始中心位置的不幸初始化而“陷入”一个糟糕的解，正如我们本章前面提到的那样。

> **注意：** scikit-learn 中的 K-means 实现很少陷入糟糕的解，因为 scikit-learn 会尝试仔细选择初始中心以防止这种情况发生。如果你仍然发现自己处于肘部图出现凸起的情况，可以在创建 KMeans 对象时增加 `n_init` 参数，例如 `KMeans(n_clusters=k, n_init=10)`，以尝试更多不同的随机中心初始化。从分析的角度来看，该值越大越好，但进行多次聚类可能需要很长时间，这是一个权衡。

![](img/5b368d32226263d46af1c79e942ab764_335_0.png)

**图 9.14** 显示总 WSSD 与簇数量关系的图。

## 9.7 练习

本章涵盖材料的练习题可以在配套的练习册仓库²的“聚类”行中找到。你可以通过点击“launch binder”按钮在浏览器中启动练习册的交互式版本。你也可以通过点击“view worksheet”预览练习册的非交互式版本。如果你决定下载练习册并在自己的机器上运行，请确保遵循第 13 章中的计算机设置说明。这将确保练习册提供的自动反馈和指导能够按预期工作。

## 9.8 附加资源

- *An Introduction to Statistical Learning* [James et al., 2013] 的第 10 章为学习聚类和一般无监督学习的过程提供了一个很好的下一步。在聚类领域，它提供了对 K-means 的精彩配套介绍，但也涵盖了*层次*聚类，适用于当你预期数据中存在子组，然后子组中又有子组等情况。在更一般的无监督学习领域，它涵盖了*主成分分析 (PCA)*，这是一种非常流行的数据集预测变量降维技术。

²https://worksheets.python.datasciencebook.ca

# 10 统计推断

## 10.1 概述

实践中一个典型的数据分析任务是根据从感兴趣的总体中抽样得到的观测数据，对该总体的某些未知方面做出结论；我们通常无法获得*整个*总体的数据。关于数据集中的摘要、模式、趋势或关系如何推广到更广泛总体的数据分析问题被称为*推断性问题*。本章将从总体抽样的基本概念开始，然后介绍统计推断中的两种常用技术：*点估计*和*区间估计*。

## 10.2 章节学习目标

在本章结束时，读者将能够做到以下几点：

- 描述可以用统计推断回答的现实世界问题示例。
- 定义通常使用抽样数据估计的常见总体参数（例如，均值、比例、标准差），并从样本中估计这些参数。
- 定义以下统计抽样术语：总体、样本、总体参数、点估计和抽样分布。
- 解释总体参数和样本点估计之间的区别。
- 使用 Python 从有限总体中抽取随机样本。
- 使用 Python 从有限总体创建抽样分布。
- 描述样本量如何影响抽样分布。
- 定义自助法。
- 使用 Python 创建自助分布以近似抽样分布。
- 对比自助分布和抽样分布。

## 10.3 为什么我们需要抽样？

我们经常需要理解在数据子集中观察到的量如何与更广泛总体中的相同量相关。例如，假设一家零售商正在考虑销售 iPhone 配件，他们想估计市场可能有多大。此外，他们想制定如何在北美大学校园推广其产品的策略。这家零售商可能会提出以下问题：

> 北美所有本科生中拥有 iPhone 的比例是多少？

在上述问题中，我们感兴趣的是对*所有*北美本科生做出结论；这被称为**总体**。一般来说，总体是我们感兴趣研究的个体或案例的完整集合。此外，在上述问题中，我们感兴趣的是基于整个总体计算一个量——iPhone 拥有者的比例。这个比例被称为**总体参数**。一般来说，总体参数是整个总体的数值特征。要计算上述示例中的这个数字，我们需要询问北美的每一位本科生是否拥有 iPhone。在实践中，直接计算总体参数通常耗时、昂贵，有时甚至不可能。

一个更实际的方法是对**样本**进行测量，即从总体中收集的个体子集。然后我们可以计算一个**样本估计量**——样本的数值特征——来估计总体参数。例如，假设我们随机选择了十名北美本科生（样本），并计算了这些学生中拥有 iPhone 的比例（样本估计量）。在这种情况下，我们可能会怀疑这个比例是整个总体中拥有 iPhone 的学生比例的合理估计。图 10.1 说明了这个过程。一般来说，使用样本对从中抽取样本的更广泛总体做出结论的过程被称为**统计推断**。

请注意，比例并不是我们可能感兴趣的*唯一*总体参数类型。例如，假设一名在加拿大不列颠哥伦比亚大学学习的本科生正在寻找公寓出租。他们需要制定预算，因此他们想了解温哥华单间公寓的租金情况。这名学生可能会提出以下问题：

> *加拿大温哥华单间公寓的平均月租金是多少？*

在这种情况下，总体由温哥华所有单间公寓租赁组成，总体参数是*平均月租金*。这里我们使用平均值作为中心度量来描述单间公寓租金的“典型值”。但即使在这个例子中，我们也可能对许多其他总体参数感兴趣。例如，我们我们知道，并非温哥华的每一套单间公寓的月租金都相同。学生可能对月租金的差异程度感兴趣，并希望找到衡量租金离散度（或变异性）的指标，例如标准差。或者，学生可能对月租金超过1000美元的单间公寓所占的比例感兴趣。我们想要回答的问题将帮助我们确定需要估计的参数。如果我们能够观察到温哥华所有单间公寓出租房源的总体，我们就可以精确计算出这些数字；因此，这些都是总体参数。在实践中，你会遇到许多种观测值和总体参数，但在本章中，我们将重点关注两种情况：

1.  使用分类观测值来估计某一类别的比例
2.  使用定量观测值来估计平均值（或均值）

## 10.4 抽样分布

### 10.4.1 比例的抽样分布

我们将看一个使用 Inside Airbnb¹ [Cox, n.d.] 数据的例子。Airbnb 是一个安排度假租赁和住宿的在线市场。该数据集包含2020年9月加拿大温哥华的房源信息。我们的数据包括ID号、社区、房间类型、租赁可容纳人数、浴室数量、卧室数量、床铺数量以及每晚价格。

```python
import pandas as pd

airbnb = pd.read_csv("data/listings.csv")
airbnb
```

| | id | neighbourhood | room_type | accommodates | bathrooms | bedrooms | beds | price |
|---|---|---|---|---|---|---|---|---|
| 0 | 1 | Downtown | Entire home/apt | 5 | 2 baths | 2 | 2 | 150.00 |
| 1 | 2 | Downtown Eastside | Entire home/apt | 4 | 2 baths | 2 | 2 | 132.00 |
| 2 | 3 | West End | Entire home/apt | 2 | 1 bath | 1 | 1 | 85.00 |
| 3 | 4 | Kensington-Cedar Cottage | Entire home/apt | 2 | 1 bath | 1 | 0 | 146.00 |
| 4 | 5 | Kensington-Cedar Cottage | Entire home/apt | 4 | 1 bath | 1 | 2 | 110.00 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 4589 | 4590 | Downtown Eastside | Entire home/apt | 5 | 1 bath | 1 | 1 | 99.00 |
| 4590 | 4591 | Oakridge | Private room | 2 | 1.5 baths | 1 | 1 | 42.51 |
| 4591 | 4592 | Dunbar Southlands | Private room | 2 | 1.5 shared baths | 1 | 1 | 53.29 |
| 4592 | 4593 | West End | Entire home/apt | 4 | 1 bath | 2 | 2 | 145.00 |
| 4593 | 4594 | Shaughnessy | Entire home/apt | 6 | 1 bath | 3 | 4 | 135.00 |

[4594 rows x 8 columns]

¹http://insideairbnb.com/

假设温哥华市希望获取有关 Airbnb 租赁的信息，以帮助规划城市法规，并且他们想知道有多少 Airbnb 房源被列为整套房屋和公寓（而不是私人或合住房间）。因此，他们可能希望估计所有 Airbnb 房源中房间类型列为“整套房屋或公寓”的真实比例。当然，我们通常无法获取真实的总体，但在这里，让我们想象一下（出于学习目的），我们的数据集代表了加拿大温哥华所有 Airbnb 租赁房源的总体。我们可以通过使用 `value_counts` 函数并设置 `normalize` 参数，就像我们在前面章节中所做的那样，来找到每种房间类型的房源比例。

```python
airbnb["room_type"].value_counts(normalize=True)
```

```
room_type
Entire home/apt    0.747497
Private room       0.246408
Shared room        0.005224
Hotel room         0.000871
Name: proportion, dtype: float64
```

我们可以看到，数据集中 `Entire home/apt` 房源的比例为 0.747。这个值 0.747 就是总体参数。请记住，在实际数据分析问题中，这个参数值通常是未知的，因为通常不可能对整个总体进行测量。

相反，也许我们可以用一小部分数据来近似它。为了研究这个想法，让我们尝试随机选择40个房源（即从我们的总体中抽取一个大小为40的随机样本），并计算该样本的比例。我们将使用 `DataFrame` 对象的 `sample` 方法来抽取样本。`sample` 的参数 `n` 是要抽取的样本大小，由于我们开始在这里使用随机性，我们还通过 numpy 设置随机种子，以使结果可重现。

```python
import numpy as np

np.random.seed(155)

airbnb.sample(n=40)["room_type"].value_counts(normalize=True)
```

```
room_type
Entire home/apt    0.725
Private room       0.250
Shared room        0.025
Name: proportion, dtype: float64
```

在这里，我们看到这个随机样本中整套房屋/公寓房源的比例是 0.725。哇——这很接近我们真实的总体值！但请记住，我们是使用一个大小为40的随机样本来计算比例的。这有两个后果。首先，这个值只是一个*估计值*，即我们使用这个样本对总体参数的最佳猜测。鉴于我们在这里估计的是一个单一值，我们通常称之为**点估计**。其次，由于样本是随机的，如果我们再抽取*另一个*大小为40的随机样本并计算该样本的比例，我们不会得到相同的答案：

```python
airbnb.sample(n=40)["room_type"].value_counts(normalize=True)
```

```
room_type
Entire home/apt    0.625
Private room       0.350
Shared room        0.025
Name: proportion, dtype: float64
```

确认了！这次我们得到了一个不同的估计值。这意味着我们的点估计可能不可靠。确实，由于**抽样变异性**，估计值会因样本而异。但是，我们应该期望随机样本的估计值变化多大呢？或者换句话说，基于单个样本的点估计，我们到底能信任多少？

为了理解这一点，我们将从我们的房源总体中模拟许多样本（远不止两个），大小为40，并计算每个样本中整套房屋/公寓房源的比例。这个模拟将创建许多样本比例，我们可以使用直方图来可视化它们。对于给定大小（我们通常称之为 *n*）的所有可能样本，其估计值的分布称为**抽样分布**。抽样分布将帮助我们了解，对于大小为40的样本，我们期望来自该总体的样本比例变化多大。

我们再次使用 `sample` 从我们的 Airbnb 房源总体中抽取大小为40的样本。但这次我们使用列表推导式来重复操作多次（就像我们在第9章中所做的那样）。在这种情况下，我们重复操作20,000次，以获得20,000个大小为40的样本。为了清楚数据框中的哪些行来自20,000个样本中的哪一个，我们还使用 `assign` 函数（在第3章中介绍过）添加了一个名为 `replicate` 的列来包含此信息。调用 `concat` 将列表推导式返回的所有20,000个数据框连接成一个大的数据框。

```python
samples = pd.concat([
    airbnb.sample(40).assign(replicate=n)
    for n in range(20_000)
])
samples
```

| | id | neighbourhood | room_type | accommodates | bathrooms | bedrooms | beds | price | replicate |
|---|---|---|---|---|---|---|---|---|---|
| 605 | 606 | Marpole | Entire home/apt | 3 | 1 bath | 1 | 1 | 91.0 | 0 |
| 4579 | 4580 | Downtown | Entire home/apt | 3 | 1 bath | 1 | 2 | 160.0 | 0 |
| 1739 | 1740 | West End | Entire home/apt | 2 | 1 bath | 1 | 2 | 151.0 | 0 |
| 3904 | 3905 | Oakridge | Private room | 6 | 1 private bath | 3 | 3 | 185.0 | 0 |
| 1596 | 1597 | Kitsilano | Entire home/apt | 1 | 1 bath | 1 | 1 | 99.0 | 0 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 3060 | 3061 | Hastings-Sunrise | Private room | 2 | 3.5 shared baths | 1 | 1 | 78.0 | 19999 |
| 527 | 528 | Kitsilano | Private room | 4 | 1 private bath | 1 | 1 | 99.0 | 19999 |
| 1587 | 1588 | Downtown | Entire home/apt | 6 | 1 bath | 1 | 3 | 169.0 | 19999 |
| 3860 | 3861 | Downtown | Entire home/apt | 3 | 1 bath | 1 | 1 | 100.0 | 19999 |
| 2747 | 2748 | Downtown | Entire home/apt | 3 | 1 bath | 1 | 1 | 285.0 | 19999 |

[800000 rows x 9 columns]

由于 `replicate` 列表示重复/样本编号，我们可以验证我们确实有20,000个样本，从样本0开始，到样本19,999结束。

现在我们已经获得了样本，我们需要计算每个样本中整套房屋/公寓房源的比例。我们首先按 `replicate` 变量对数据进行分组——将每个样本中的房源集合分组在一起——然后使用 `value_counts` 并设置 `normalize=True` 来计算每个样本中的比例。下面打印了结果数据框的前几项和后几项，以显示我们最终得到了20,000个点估计值，每个样本一个。

(
    samples
    .groupby("replicate")
    ["room_type"]
    .value_counts(normalize=True)
)

```
replicate  room_type
0          Entire home/apt    0.750
           Private room       0.250
1          Entire home/apt    0.775
           Private room       0.225
2          Entire home/apt    0.750
           ...
19998       Entire home/apt    0.700
           Private room       0.275
           Shared room        0.025
19999       Entire home/apt    0.750
           Private room       0.250
Name: proportion, Length: 44552, dtype: float64
```

返回的对象是一个序列（Series），正如我们之前所学，我们可以使用 `reset_index` 将其转换为数据框。然而，这里有一个需要注意的地方：当我们对一个分组序列使用 `value_counts` 函数并尝试 `reset_index` 时，最终会得到两个同名列，从而导致错误（在本例中，`room_type` 会出现两次）。幸运的是，有一个简单的解决方案：当我们调用 `reset_index` 时，可以使用 `name` 参数指定新列的名称：

```
(
    samples
    .groupby("replicate")
    ["room_type"]
    .value_counts(normalize=True)
    .reset_index(name="sample_proportion")
)
```

```
      replicate        room_type  sample_proportion
0             0  Entire home/apt              0.750
1             0     Private room              0.250
2             1  Entire home/apt              0.775
3             1     Private room              0.225
4             2  Entire home/apt              0.750
...         ...              ...                ...
44547     19998  Entire home/apt              0.700
44548     19998     Private room              0.275
44549     19998      Shared room              0.025
44550     19999  Entire home/apt              0.750
44551     19999     Private room              0.250

[44552 rows x 3 columns]
```

下面我们把所有步骤整合起来，并筛选数据框，只保留我们感兴趣的房间类型。

```
sample_estimates = (
    samples
    .groupby("replicate")
    ["room_type"]
    .value_counts(normalize=True)
    .reset_index(name="sample_proportion")
)

sample_estimates = sample_estimates[sample_estimates["room_type"] == "Entire home/apt"]
sample_estimates
```

| replicate | room_type | sample_proportion |
|---|---|---|
| 0 | 0 | Entire home/apt | 0.750 |
| 2 | 1 | Entire home/apt | 0.775 |
| 4 | 2 | Entire home/apt | 0.750 |
| 6 | 3 | Entire home/apt | 0.675 |
| 8 | 4 | Entire home/apt | 0.725 |
| ... | ... | ... | ... |
| 44541 | 19995 | Entire home/apt | 0.775 |
| 44543 | 19996 | Entire home/apt | 0.750 |
| 44545 | 19997 | Entire home/apt | 0.725 |
| 44547 | 19998 | Entire home/apt | 0.700 |
| 44550 | 19999 | Entire home/apt | 0.750 |

[20000 rows x 3 columns]

我们现在可以使用图 10.2 中的直方图来可视化样本量为 40 的样本比例的抽样分布。请记住：在现实世界中，我们无法获取完整的总体。因此，我们无法抽取许多样本，也无法实际构建或可视化抽样分布。我们创建这个特定示例，是因为我们*确实*可以访问完整总体，这让我们能够直接可视化抽样分布以用于学习目的。

```
sampling_distribution = alt.Chart(sample_estimates).mark_bar().encode(
    x=alt.X("sample_proportion")
        .bin(maxbins=20)
        .title("Sample proportions"),
    y=alt.Y("count()").title("Count"),
)

sampling_distribution
```

图 10.2 中的抽样分布呈钟形，大致对称，并且有一个峰值。它以 0.75 为中心，样本比例范围大约从 0.55 到 0.95。事实上，我们可以计算样本比例的均值。

```
sample_estimates["sample_proportion"].mean()
```

0.74848375

![](img/5b368d32226263d46af1c79e942ab764_346_0.png)

**图 10.2** 样本量为 40 的样本比例的抽样分布。

我们注意到样本比例以总体比例值 0.748 为中心。一般来说，抽样分布的均值应等于总体比例。这是一个好消息，因为它意味着样本比例既不是对总体比例的高估，也不是低估。换句话说，如果你像我们上面那样抽取许多样本，没有高估或低估总体比例的趋势。在你只能访问单个样本的真实数据分析场景中，这意味着你会怀疑你的样本点估计值大致同等可能高于或低于真实的总体比例。

### 10.4.2 均值的抽样分布

在上一节中，我们的关注变量——`room_type`——是*分类*变量，总体参数是一个比例。正如章节引言中提到的，对于每种类型的变量，总体参数都有多种选择。如果我们想推断的是*定量*变量的总体情况呢？例如，一位访问加拿大温哥华的旅行者可能希望估计 Airbnb 房源每晚价格的总体*均值*（或平均值）。了解平均价格可以帮助他们判断某个特定房源是否定价过高。我们可以用直方图来可视化每晚价格的总体分布。

```
population_distribution = alt.Chart(airbnb).mark_bar().encode(
    x=alt.X("price")
        .bin(maxbins=30)
        .title("Price per night (dollars)"),
    y=alt.Y("count()", title="Count"),
)

population_distribution
```

在图 10.3 中，我们看到总体分布有一个峰值。它也是偏斜的（即不对称）：大多数房源每晚价格低于 250 美元，但少数房源价格高得多，在直方图右侧形成一个长尾。除了可视化总体，我们还可以计算总体均值，即所有 Airbnb 房源每晚的平均价格。

```
airbnb["price"].mean()
```

```
154.5109773617762
```

加拿大不列颠哥伦比亚省温哥华所有 Airbnb 租赁房源的每晚平均价格为 154.51 美元。这个值是我们的总体参数，因为它是使用总体数据计算得出的。

![](img/5b368d32226263d46af1c79e942ab764_347_0.png)

**图 10.3** 加拿大温哥华所有 Airbnb 房源每晚价格（美元）的总体分布。

现在假设我们无法访问总体数据（通常情况如此！），但我们想估计每晚的平均价格。我们可以通过随机抽取尽可能多的 Airbnb 房源样本来回答这个问题，样本量取决于我们的时间和资源。假设我们可以抽取 40 个房源的样本。这样的样本会是什么样子？让我们利用我们确实可以访问总体数据这一事实，在 Python 中模拟抽取一个包含 40 个房源的随机样本，再次使用 `sample`。

```
python
one_sample = airbnb.sample(n=40)
```

我们可以创建一个直方图来可视化样本中观测值的分布（图 10.4），并计算样本的均值。

```
python
sample_distribution = alt.Chart(one_sample).mark_bar().encode(
    x=alt.X("price")
        .bin(maxbins=30)
        .title("Price per night (dollars)"),
    y=alt.Y("count()").title("Count"),
)

sample_distribution
```

```
python
one_sample["price"].mean()
```

153.48225

样本量为 40 的样本平均值为 153.48 美元。这个数字是总体均值的点估计。回想一下，总体均值是 154.51 美元。所以我们的估计与总体参数相当接近：均值偏差约为 0.7%。请注意，在实践中我们通常无法计算估计的准确性，因为我们无法获取总体参数；如果我们能获取，就不需要估计了。

另外，回想上一节的内容，点估计值可能会变化；如果我们从总体中抽取另一个随机样本，我们估计值的值可能会改变。那么，我们上面的点估计只是运气好吗？在这个例子中，我们的估计在不同样本量为 40 的样本之间变化有多大？同样，由于我们可以访问总体，我们可以抽取许多样本并绘制样本均值的抽样分布，以了解这种变化。在这种情况下，我们将使用已经存储在 `samples` 变量中的 20,000 个样本量为 40 的样本。首先，我们将计算每个重复的样本均值，然后绘制样本量为 40 的样本均值的抽样分布。

```
sample_estimates = (
    samples
    .groupby("replicate")
    ["price"]
    .mean()
    .reset_index()
    .rename(columns={"price": "mean_price"})
)
sample_estimates
```

```
      replicate  mean_price
0             0  187.000000
1             1  148.560750
2             2  165.505000
3             3  140.939250
4             4  139.146500
...         ...         ...
19995     19995  198.500000
19996     19996  192.664250
19997     19997  144.886000
19998     19998  146.088000
19999     19999  156.250000

[20000 rows x 2 columns]
```

```
sampling_distribution = alt.Chart(sample_estimates).mark_bar().encode(
    x=alt.X("mean_price")
        .bin(maxbins=30)
        .title("Sample mean price per night (dollars)"),
    y=alt.Y("count()").title("Count")
)

sampling_distribution
```

![](img/5b368d32226263d46af1c79e942ab764_350_0.png)

**图 10.5** 样本量为40时，样本均值的抽样分布。

在图10.5中，均值的抽样分布呈单峰钟形。大部分估计值介于约140美元到170美元之间；但也有相当一部分情况落在这个范围之外（即点估计值与总体参数不接近）。因此，当我们仅用0.7%的误差估计总体均值时，我们确实看起来相当幸运。

让我们在图10.6中，将总体分布、样本分布和抽样分布绘制在同一张图上进行比较。比较这三种分布，它们的中心都围绕在相同的价格附近（约150美元）。原始的总体分布有一个长右尾，样本分布的形状与总体分布相似。然而，抽样分布的形状既不像总体分布，也不像样本分布。相反，它呈钟形，并且其离散程度低于总体或样本分布。样本均值的变异小于单个观测值，因为在任何随机样本中都会有一些高值和一些低值，这会使平均值不至于过于极端。

鉴于样本均值的抽样分布存在相当大的变异性——也就是说，我们获得的点估计值不是非常可靠——有什么方法可以改进估计呢？改进点估计的一种方法是抽取*更大*的样本。为了说明这会带来什么效果，我们将抽取许多样本量为20、50、100和500的样本，并绘制样本均值的抽样分布。我们用一条垂直线标示抽样分布的均值。

![](img/5b368d32226263d46af1c79e942ab764_351_0.png)

![](img/5b368d32226263d46af1c79e942ab764_351_1.png)

![](img/5b368d32226263d46af1c79e942ab764_351_2.png)

**图 10.6** 总体分布、样本分布和抽样分布的比较。

基于图10.7的可视化，关于样本均值的三点变得清晰：

1.  样本均值的均值（跨所有样本）等于总体均值。换句话说，抽样分布以总体均值为中心。
2.  增加样本量会减小抽样分布的离散程度（即变异性）。因此，更大的样本量会导致对总体参数的点估计更可靠。
3.  样本均值的分布大致呈钟形。

> **注意：** 你可能注意到，在图10.7中n=20的情况下，分布*并不完全*是钟形的。它有一点向右的偏斜。你可能还注意到，在n=50及更大的情况下，这种偏斜似乎消失了。一般来说，抽样分布——无论是均值还是比例——只有在*样本量足够大时*才会变成钟形。多大才算“足够大”？不幸的是，这完全取决于手头的问题。但作为一个经验法则，通常至少20的样本量就足够了。

### 10.4.3 总结

1.  点估计是使用来自总体的样本计算出的单个值（例如，均值或比例）。
2.  估计量的抽样分布是该估计量对于来自同一总体的所有可能样本（固定样本量）的分布。
3.  抽样分布的形状通常是钟形的，有一个峰值，并以总体均值或比例为中心。
4.  抽样分布的离散程度与样本量有关。随着样本量的增加，抽样分布的离散程度减小。

![](img/5b368d32226263d46af1c79e942ab764_353_0.png)

![](img/5b368d32226263d46af1c79e942ab764_353_1.png)

![](img/5b368d32226263d46af1c79e942ab764_353_2.png)

![](img/5b368d32226263d46af1c79e942ab764_353_3.png)

样本每晚平均价格（美元）

**图 10.7** 抽样分布的比较，均值用垂直线突出显示。

## 10.5 自举法

### 10.5.1 概述

*为什么如此强调抽样分布？*

我们在上一节看到，我们可以使用来自总体的观测样本计算总体参数的**点估计**。并且，由于我们构建的示例可以访问总体，我们可以评估估计的准确性，甚至可以了解对于来自总体的不同样本，估计值会有多大差异。但在实际的数据分析环境中，我们通常只有来自总体的*一个样本*，并且无法访问总体本身。因此，我们无法像上一节那样构建抽样分布。而且正如我们所看到的，我们的样本估计值可能与总体参数有显著差异。因此，仅报告单个样本的点估计可能还不够。我们还需要报告点估计值的某种*不确定性*概念。

不幸的是，没有完全访问总体，我们无法构建精确的抽样分布。然而，如果我们能以某种方式*近似*一个样本的抽样分布会是什么样子，我们就可以利用这个近似来报告我们的样本点估计有多不确定（就像我们上面使用*精确*抽样分布所做的那样）。有几种方法可以实现这一点；在本书中，我们将使用*自举法*。我们将讨论**区间估计**，并仅使用来自总体的单个样本来构建**置信区间**。置信区间是我们的总体参数的一个合理值范围。

这是核心思想。首先，如果你抽取一个足够大的样本，它*看起来就像*总体。注意图10.8中从总体抽取的不同大小样本的直方图形状。我们看到，对于足够大的样本，样本的分布看起来就像总体的分布。

在上一节中，我们从*总体*中抽取了许多相同大小的样本，以了解样本估计的变异性。但如果我们的样本足够大，看起来就像我们的总体，我们可以假装我们的样本*就是*总体，并从中抽取更多（有放回的）相同大小的样本。这种非常聪明的技术被称为**自举法**。请注意，通过从我们单个的、已观测的样本中抽取许多样本，我们并没有获得真实的抽样分布，而是获得了一个我们称之为**自举分布**的近似。

![](img/5b368d32226263d46af1c79e942ab764_355_0.png)

**图 10.8** 来自总体的不同大小样本的比较。

> 注意：使用自举法时，我们必须*有放回*地抽样。否则，如果我们有一个大小为*n*的样本，并从中*无放回*地抽取一个大小为*n*的样本，它只会返回我们原始的样本。

本节将探讨如何使用Python从单个样本创建自举分布。该过程在图10.9中可视化。对于一个大小为*n*的样本，你需要执行以下操作：

1.  从原始样本（该样本是从总体中抽取的）中随机选择一个观测值。
2.  记录该观测值的值。
3.  将该观测值放回。

![](img/5b368d32226263d46af1c79e942ab764_356_0.png)

**图 10.9** 自举过程概述。

4.  重复步骤1-3（*有放回*抽样），直到你拥有*n*个观测值，这些观测值构成一个自举样本。
5.  计算你的自举样本中*n*个观测值的自举点估计（例如，均值、中位数、比例、斜率等）。
6.  重复步骤1-5多次，以创建点估计的分布（自举分布）。
7.  计算围绕我们观测到的点估计的合理值范围。

### 10.5.2 Python中的自举法

让我们继续使用我们的Airbnb示例，来说明如何仅使用来自总体的单个样本来创建和使用自举分布。再次假设我们感兴趣的是使用单个大小为40的样本来估计加拿大温哥华所有Airbnb房源的总体每晚平均价格。回想一下我们的点估计是153.48美元。样本中价格的直方图显示在图10.10中。

```
one_sample

   id  neighbourhood  room_type  accommodates
4025  4026  Renfrew-Collingwood  Private room  1
1977  1978  Fairview  Private room  1
4008  4009  Downtown  Entire home/apt  4
1543  1544  Kensington-Cedar Cottage  Entire home/apt  6
```

## 10.5. 自助法

| | | | | |
|---|---|---|---|---|
| 3350 | 3351 | 市中心 | 整套公寓/住宅 | 2 |
| 804 | 805 | 蒙特普莱森特 | 独立房间 | 2 |
| 2286 | 2287 | 马波尔 | 整套公寓/住宅 | 4 |
| 1010 | 1011 | 斯特拉斯科纳 | 整套公寓/住宅 | 2 |
| 1878 | 1879 | 费尔维尤 | 独立房间 | 2 |
| 1644 | 1645 | 市中心 | 整套公寓/住宅 | 4 |
| 4579 | 4580 | 市中心 | 整套公寓/住宅 | 3 |
| 2771 | 2772 | 邓巴-南lands | 整套公寓/住宅 | 5 |
| 4151 | 4152 | 基斯兰诺 | 整套公寓/住宅 | 2 |
| 4495 | 4496 | 莱利公园 | 整套公寓/住宅 | 2 |
| 1308 | 1309 | 莱利公园 | 整套公寓/住宅 | 2 |
| 2246 | 2247 | 蒙特普莱森特 | 整套公寓/住宅 | 4 |
| 2335 | 2336 | 肯辛顿-雪松小屋 | 整套公寓/住宅 | 3 |
| 4059 | 4060 | 市中心 | 整套公寓/住宅 | 5 |
| 1280 | 1281 | 黑斯廷斯-日出区 | 整套公寓/住宅 | 6 |
| 4324 | 4325 | 伦弗鲁-科林伍德 | 独立房间 | 1 |
| 3403 | 3404 | 阿尔伯特斯岭 | 整套公寓/住宅 | 15 |
| 1729 | 1730 | 伦弗鲁-科林伍德 | 整套公寓/住宅 | 6 |
| 3722 | 3723 | 市中心 | 整套公寓/住宅 | 4 |
| 241 | 242 | 黑斯廷斯-日出区 | 独立房间 | 2 |
| 3955 | 3956 | 邓巴-南lands | 独立房间 | 2 |
| 1042 | 1043 | 基斯兰诺 | 独立房间 | 1 |
| 649 | 650 | 日落区 | 整套公寓/住宅 | 5 |
| 1995 | 1996 | 莱利公园 | 独立房间 | 2 |
| 363 | 364 | 肯辛顿-雪松小屋 | 整套公寓/住宅 | 3 |
| 1783 | 1784 | 市中心东区 | 独立房间 | 2 |
| 805 | 806 | 蒙特普莱森特 | 整套公寓/住宅 | 4 |
| 254 | 255 | 市中心 | 整套公寓/住宅 | 4 |
| 3365 | 3366 | 日落区 | 独立房间 | 1 |
| 4562 | 4563 | 市中心 | 独立房间 | 1 |
| 2124 | 2125 | 市中心 | 整套公寓/住宅 | 4 |
| 18 | 19 | 市中心 | 整套公寓/住宅 | 4 |
| 1997 | 1998 | 市中心 | 整套公寓/住宅 | 6 |
| 4329 | 4330 | 西端区 | 整套公寓/住宅 | 2 |
| 3408 | 3409 | 市中心 | 整套公寓/住宅 | 2 |
| 635 | 636 | 格兰维尔-伍德兰 | 整套公寓/住宅 | 6 |

| | 浴室 | 卧室 | 床铺 | 价格 |
|---|---|---|---|---|
| 4025 | 1 间共用浴室 | 1 | 1 | 40.00 |
| 1977 | 2 间浴室 | 3 | 1 | 70.00 |
| 4008 | 1 间浴室 | 1 | 1 | 269.00 |
| 1543 | 2 间浴室 | 3 | 5 | 320.00 |
| 3350 | 1 间浴室 | 1 | 1 | 140.00 |
| 804 | 1 间独立浴室 | 1 | 1 | 77.00 |
| 2286 | 1 间浴室 | 2 | 2 | 105.00 |
| 1010 | 1 间浴室 | 1 | 1 | 120.00 |
| 1878 | 1 间独立浴室 | 1 | 1 | 175.00 |
| 1644 | 2 间浴室 | 2 | 1 | 150.00 |
| 4579 | 1 间浴室 | 1 | 2 | 160.00 |
| 2771 | 1 间浴室 | 2 | 2 | 130.00 |
| 4151 | 1 间浴室 | 1 | 1 | 289.00 |
| 4495 | 1 间浴室 | 1 | 1 | 115.00 |
| 1308 | 1 间浴室 | 1 | 1 | 105.00 |
| 2246 | 1 间浴室 | 1 | 2 | 105.00 |
| 2335 | 1 间浴室 | 2 | 2 | 85.00 |
| 4059 | 2 间浴室 | 2 | 3 | 250.00 |
| 1280 | 1 间浴室 | 2 | 3 | 100.00 |
| 4324 | 1 间共用浴室 | 1 | 0 | 25.00 |
| 3403 | 4 间浴室 | 6 | 8 | 664.00 |
| 1729 | 1 间浴室 | 2 | 3 | 93.00 |
| 3722 | 1 间浴室 | 3 | 6 | 275.00 |
| 241 | 1 间共用浴室 | 1 | 1 | 50.00 |
| 3955 | 1.5 间共用浴室 | 1 | 1 | 60.00 |
| 1042 | 1 间共用浴室 | 1 | 1 | 66.00 |
| 649 | 1 间浴室 | 2 | 2 | 196.00 |
| 1995 | 1 间共用浴室 | 1 | 1 | 70.00 |
| 363 | 1 间浴室 | 1 | 2 | 120.00 |
| 1783 | 1 间独立浴室 | 1 | 1 | 60.00 |
| 805 | 1 间浴室 | 2 | 2 | 150.00 |
| 254 | 1.5 间浴室 | 2 | 2 | 300.00 |
| 3365 | 1 间独立浴室 | 1 | 1 | 100.00 |
| 4562 | 1 间共用浴室 | 1 | 1 | 64.29 |
| 2124 | 1 间浴室 | 2 | 3 | 200.00 |
| 18 | 2 间浴室 | 2 | 2 | 200.00 |
| 1997 | 2 间浴室 | 3 | 3 | 257.00 |
| 4329 | 1 间浴室 | 1 | 0 | 92.00 |
| 3408 | 2 间浴室 | 2 | 2 | 189.00 |
| 635 | 2 间浴室 | 1 | 2 | 103.00 |

```
one_sample_dist = alt.Chart(one_sample).mark_bar().encode(
    x=alt.X("price")
        .bin(maxbins=30)
        .title("Price per night (dollars)"),
    y=alt.Y("count()").title("Count"),
)

one_sample_dist
```

样本的直方图是偏态的，右侧有一些观测值。样本的均值为153.48美元。记住，在实践中，我们通常只有来自总体的这一个样本。因此，这个样本和估计值是我们唯一可以使用的数据。

我们现在执行上面列出的步骤1-5，在Python中生成一个自助样本，并从该自助样本计算一个点估计值。我们将继续使用数据框的`sample`函数。关键要注意的是，我们现在设置`frac=1`（“比例”），表示我们希望抽取与数据框行数一样多的样本（我们也可以设置`n=40`，但那样就需要手动跟踪有多少行）。由于在自助法中需要有放回抽样，我们将`replace`参数更改为`True`。

```
boot1 = one_sample.sample(frac=1, replace=True)
boot1_dist = alt.Chart(boot1).mark_bar().encode(
    x=alt.X("price")
        .bin(maxbins=30)
        .title("Price per night (dollars)"),
    y=alt.Y("count()", title="Count"),
)

boot1_dist
```

```
boot1["price"].mean()
```

132.65

注意图10.11中，我们自助样本的直方图与原始样本直方图具有相似的形状。虽然分布的形状相似，但并不完全相同。你还会注意到原始样本均值和自助样本均值不同。这是怎么发生的呢？记住，我们是从原始样本中有放回抽样，所以我们最终得到的样本值并不相同。我们*假装*我们的单个样本接近总体，并试图通过从原始样本中抽取一个样本来模拟从总体中抽取另一个样本。

现在让我们从原始样本（one_sample）中抽取20,000个自助样本，并计算每个重复样本的均值。回想一下，这假设one_sample*看起来像*我们的原始总体；但由于我们无法访问总体本身，这通常是我们能做到的最好程度。注意，这里我们将列表推导式分成多行，以便于阅读。

```
boot20000 = pd.concat([
    one_sample.sample(frac=1, replace=True).assign(replicate=n)
    for n in range(20_000)
])
boot20000
```

| id | 社区 | 房间类型 | 可容纳人数 | 浴室 |
|---|---|---|---|---|
| 2286 2287 | 马波尔 | 整套公寓/住宅 | 4 | 1 间浴室 |
| 254 255 | 市中心 | 整套公寓/住宅 | 4 | 1.5 间浴室 |
| 2246 2247 | 蒙特普莱森特 | 整套公寓/住宅 | 4 | 1 间浴室 |
| 4579 4580 | 市中心 | 整套公寓/住宅 | 3 | 1 间浴室 |
| 4495 4496 | 莱利公园 | 整套公寓/住宅 | 2 | 1 间浴室 |
| ... | ... | ... | ... | ... |
| 1997 1998 | 市中心 | 整套公寓/住宅 | 6 | 2 间浴室 |
| 241 242 | 黑斯廷斯-日出区 | 独立房间 | 2 | 1 间共用浴室 |
| 1878 1879 | 费尔维尤 | 独立房间 | 2 | 1 间独立浴室 |
| 1783 1784 | 市中心东区 | 独立房间 | 2 | 1 间独立浴室 |
| 4495 4496 | 莱利公园 | 整套公寓/住宅 | 2 | 1 间浴室 |

| 卧室 | 床铺 | 价格 | 重复样本编号 |
|---|---|---|---|
| 2286 | 2 | 2 | 105.0 | 0 |
| 254 | 2 | 2 | 300.0 | 0 |
| 2246 | 1 | 2 | 105.0 | 0 |
| 4579 | 1 | 2 | 160.0 | 0 |
| 4495 | 1 | 1 | 115.0 | 0 |
| ... | ... | ... | ... | ... |
| 1997 | 3 | 3 | 257.0 | 19999 |
| 241 | 1 | 1 | 50.0 | 19999 |
| 1878 | 1 | 1 | 175.0 | 19999 |
| 1783 | 1 | 1 | 60.0 | 19999 |
| 4495 | 1 | 1 | 115.0 | 19999 |

[800000 行 x 9 列]

让我们看看我们自助样本的前六个重复样本的直方图。

```
six_bootstrap_samples = boot20000.query("replicate < 6")
six_bootstrap_fig = alt.Chart(six_bootstrap_samples, height=150).mark_bar().
    encode(
        x=alt.X("price")
            .bin(maxbins=20)
            .title("Price per night (dollars)"),
        y=alt.Y("count()").title("Count")
    ).facet(
        "replicate:N",  # 回想一下 `:N` 将变量转换为分类类型
        columns=2
    )
six_bootstrap_fig
```

我们在图10.12中看到自助样本的分布如何不同。如果我们计算这六个样本中每个样本的样本均值，我们可以看到

**图10.12** 自助样本前六个重复样本的直方图。

这些样本之间也存在差异。为了计算每个样本的均值，我们首先按“replicate”列进行分组，该列包含样本/重复编号。然后我们计算`price`列的均值，并将其重命名为`mean_price`，使其更具描述性。最后，我们使用`reset_index`将`replicate`值作为数据框中的一列恢复。

```
(
    six_bootstrap_samples
    .groupby("replicate")
    ["price"]
    .mean()
    .reset_index()
    .rename(columns={"price": "mean_price"})
)
```

```
   replicate  mean_price
0          0  155.67175
1          1  154.42500
2          2  149.35000
3          3  169.13225
4          4  179.79675
5          5  188.28225
```

自助样本的分布和均值之所以不同，是因为我们进行的是*有放回抽样*。如果我们改为*无放回抽样*，那么每次抽样得到的值将完全相同。

现在，我们将计算20,000个自助样本的均值点估计，并生成这些点估计的自助分布。自助分布（图10.13）表明，如果我们进行多次抽样，点估计可能会如何变化。

```
boot20000_means = (
    boot20000
    .groupby("replicate")
    ["price"]
    .mean()
    .reset_index()
    .rename(columns={"price": "mean_price"})
)

boot20000_means
```

```
   replicate  mean_price
0          0  155.67175
1          1  154.42500
2          2  149.35000
3          3  169.13225
4          4  179.79675
...        ...        ...
19995  19995  159.29675
```

![](img/5b368d32226263d46af1c79e942ab764_363_0.png)

**图 10.13** 自助样本均值的分布。

```
19996     19996  137.20000
19997     19997  136.55725
19998     19998  161.93950
19999     19999  170.22500

[20000 rows x 2 columns]
```

```
python
boot_est_dist = alt.Chart(boot20000_means).mark_bar().encode(
    x=alt.X("mean_price")
        .bin(maxbins=20)
        .title("Sample mean price per night (dollars)"),
    y=alt.Y("count()").title("Count"),
)

boot_est_dist
```

让我们比较一下自助分布——我们通过从原始样本（大小为40）中抽取许多样本构建而成——与真实的抽样分布——对应于从总体中抽取许多样本。

从图10.14中，我们可以得出两个要点。首先，真实抽样分布和自助分布的形状和离散度相似；自助分布让我们能够了解点估计的变异性。第二个重要点是，这两个分布的均值略有不同。抽样分布以总体均值$154.51为中心。然而，自助

![](img/5b368d32226263d46af1c79e942ab764_364_0.png)

![](img/5b368d32226263d46af1c79e942ab764_364_1.png)

**图 10.14** 自助样本均值分布与抽样分布的比较。

分布以原始样本的每晚平均价格$153.48为中心。由于我们是从原始样本中反复重抽样，我们看到自助分布以原始样本的均值为中心（不同于以总体参数值为中心的样本均值抽样分布）。

图10.15总结了自助法的过程。这里的思想是，当我们只有一个样本时，我们可以使用这个自助样本均值的分布来近似样本均值的抽样分布。由于自助分布能很好地近似抽样分布的离散度，我们可以利用自助离散度来帮助我们为总体参数建立一个合理的范围，连同我们的估计值一起。

### 10.5.3 使用自助法计算合理范围

既然我们已经构建了自助分布，让我们用它来创建一个近似的95%百分位数自助置信区间。**置信区间**是总体参数的一组合理值范围。我们将

![](img/5b368d32226263d46af1c79e942ab764_365_0.png)

**图 10.15** 自助法过程总结。

找到覆盖自助分布中间95%的值范围，从而得到一个95%置信区间。你可能想知道，“95%置信度”是什么意思？如果我们抽取100个随机样本并计算100个95%置信区间，那么大约95%的区间会包含总体参数的值。请注意，95%并没有什么特别之处。我们也可以使用其他水平，例如90%或99%。我们的置信水平和精确度之间存在权衡。更高的置信水平对应更宽的区间范围，而更低的置信水平对应更窄的范围。因此，我们选择的水平是基于我们愿意承担的错误风险，这取决于错误对我们应用的影响。通常，我们选择置信水平时，既要对我们的不确定性程度感到满意，又不能过于严格以至于区间变得无用。例如，如果我们的决策影响到人类生命，而错误的后果是致命的，我们可能希望非常有把握，从而选择更高的置信水平。

要计算一个95%百分位数自助置信区间，我们将执行以下步骤：

1.  将自助分布中的观测值按升序排列。
2.  找到这样一个值，使得2.5%的观测值低于它（第2.5百分位数）。将该值用作区间的下限。
3.  找到这样一个值，使得97.5%的观测值低于它（第97.5百分位数）。将该值用作区间的上限。

要在Python中执行此操作，我们可以使用DataFrame的`quantile`函数。分位数以比例而非百分比表示，因此第2.5和第97.5百分位数分别是0.025和0.975分位数。

```
ci_bounds = boot20000_means["mean_price"].quantile([0.025, 0.975])
ci_bounds
```

```
0.025    121.607069
0.975    191.525362
Name: mean_price, dtype: float64
```

我们的区间，$121.61到$191.53，包含了自助分布中样本平均价格的中间95%。我们可以在图10.16的分布图上可视化这个区间。

![](img/5b368d32226263d46af1c79e942ab764_366_0.png)

**图 10.16** 带有百分位数上下限的自助样本均值分布。

为了完成我们对总体参数的估计，我们将报告点估计值以及置信区间的下限和上限。这里，40个Airbnb房源的样本平均价格为$153.48，我们有95%的“把握”认为温哥华所有Airbnb房源的真实总体平均价格在$121.61到$191.53之间。请注意，我们的区间确实包含了真实的总体均值$154.51。然而，在实践中，我们不知道我们的区间是否捕获了总体参数，因为我们通常只有一个样本，而不是整个总体。当我们只有一个样本时，这是我们能做的最好的了。

本章只是进入统计推断之旅的起点。我们可以将这里学到的概念扩展到远不止报告点估计和置信区间，例如检验总体之间的真实差异、检验变量之间的关联等等。我们只是触及了统计推断的皮毛；然而，这里介绍的内容将为你将来可能学习的更高级统计技术奠定基础。

## 10.6 练习

本章涵盖内容的练习题可以在配套的练习册仓库²中找到，位于两个“Statistical inference”行中。你可以通过点击“launch binder”按钮在浏览器中启动每个练习册的交互式版本。你也可以通过点击“view worksheet”预览每个练习册的非交互式版本。如果你决定下载练习册并在自己的机器上运行，请确保遵循第13章中的计算机设置说明。这将确保练习册提供的自动反馈和指导能够按预期工作。

## 10.7 附加资源

-   *OpenIntro Statistics* [Diez *et al.*, 2019] 的第4至7章为学习推断提供了良好的下一步。虽然它仍然是一本入门教材，但这里的内容会更具数学性。根据你的背景，你可能实际上想先从第1至3章开始，你将学习一些概率论的基本概念。

²https://worksheets.python.datasciencebook.ca

## 第十章 统计推断

尽管看似有些偏离主题，但概率论是*统计学的语言*；如果你能扎实掌握概率论，更高级的统计学知识对你来说将水到渠成。

## 第十一章 结合代码与文本的 Jupyter

### 11.1 概述

典型的数据分析不仅涉及编写和执行代码，还包括撰写文本和展示图像，以帮助讲述分析的故事。事实上，理想情况下，我们希望将这三种媒介*交织*在一起，让文本和图像作为代码及其输出的叙述。在本章中，我们将向你展示如何使用 Jupyter notebooks（数据科学中一个常见的编码平台）来实现这一点。Jupyter notebooks 恰好满足我们的需求：它们允许你在单个文档中结合文本、图像和（可执行的！）代码。在本章中，我们将重点介绍 Jupyter notebooks 的*使用*，即通过 Web 界面使用 Python 编程和撰写文本。这些技能对于运行你的分析至关重要；可以将其想象成早晨穿衣打扮。请注意，我们假设你已经设置好 Jupyter 并准备就绪。如果尚未设置，请先阅读[第十三章](https://example.com)以了解如何在你自己的计算机上安装和配置 Jupyter。

### 11.2 本章学习目标

学完本章后，读者将能够：

- 创建新的 Jupyter notebooks。
- 在 Jupyter notebook 中编写、编辑和执行 Python 代码。
- 在 Jupyter notebook 中编写、编辑和查看文本。
- 在 Jupyter 中打开和查看纯文本数据文件。
- 将 Jupyter notebooks 导出为其他标准文件类型（例如 .html、.pdf）。

![](img/5b368d32226263d46af1c79e942ab764_370_0.png)

图 11.1 Jupyter Notebook 的截图。

### 11.3 Jupyter

Jupyter [Kluyver et al., 2016] 是一个基于 Web 的交互式开发环境，用于创建、编辑和执行称为 Jupyter notebooks 的文档。Jupyter notebooks 是包含计算机代码（及其输出）和可格式化文本的混合文档。鉴于它们将这两种分析产物结合在单个文档中——代码与输出或书面报告并非分离——notebooks 是创建可复现数据分析的主要工具之一。可复现的数据分析是指在分析相同数据时，能够可靠且轻松地重新创建相同结果的分析。尽管这听起来应该是任何数据分析都应具备的特性，但现实中情况并非如此；人们需要有意识地努力以可复现的方式进行数据分析。图 11.1 展示了一个 Jupyter notebook 的示例。

#### 11.3.1 访问 Jupyter

开始使用 Jupyter 最简单的方法之一是使用名为 JupyterHub 的基于 Web 的平台。JupyterHubs 通常预装并配置好了 Jupyter、Python、多个 Python 包以及协作工具，开箱即用。JupyterHubs 通常由组织创建和提供，需要身份验证才能访问。例如，如果你正在阅读本书作为课程的一部分，你的讲师可能已经为你设置好了一个 JupyterHub。Jupyter 也可以安装在你自己的计算机上；请参阅[第十三章](#)了解说明。

![](img/5b368d32226263d46af1c79e942ab764_371_0.png)

**图 11.2** Jupyter 中一个尚未执行的代码单元格。

### 11.4 代码单元格

Jupyter notebook 中包含代码的部分称为代码单元格。尚未执行的代码单元格，其左侧方括号内没有数字（图 11.2）。运行一个代码单元格将执行其中包含的所有代码，输出（如果存在）将直接显示在生成它的代码下方。输出可能包括打印的文本或数字、数据框和数据可视化。已执行的单元格左侧方括号内也会有一个数字。这个数字表示单元格运行的顺序（图 11.3）。

#### 11.4.1 执行代码单元格

代码单元格可以独立运行，也可以作为使用 Jupyter 中 **Run** 或 **Kernel** 菜单中的“全部运行”命令执行整个 notebook 的一部分。独立运行单个代码单元格是编辑或编写自己的 Python 代码时常用的工作流程。执行整个 notebook 是一种常用的工作流程，用于确保在与他人共享之前分析能够完整运行，以及在将 notebook 作为自动化流程的一部分时使用。

![](img/5b368d32226263d46af1c79e942ab764_372_0.png)

图 11.3 Jupyter 中一个已执行的代码单元格。

要独立运行代码单元格，首先需要激活该单元格。这可以通过用光标点击它来完成。Jupyter 会通过在单元格左侧用蓝色矩形高亮显示来指示单元格已被激活。单元格激活后（图 11.4），可以通过按工具栏上的 **Run (▶)** 按钮或使用键盘快捷键 *Shift* + *Enter* 来运行它。

要执行整个 notebook 中的所有代码单元格，你有三个选项：

1. 从菜单中选择 **Run** » **Run All Cells**。
2. 从菜单中选择 **Kernel** » **Restart Kernel and Run All Cells ...**（图 11.5）。
3. 点击工具栏上的 **(▶▶)** 按钮。

所有这些命令都会运行 notebook 中的所有代码单元格。然而，它们之间存在细微差别。特别是，只有上面的选项 2 和 3 会在运行所有单元格之前重新启动 Python 会话；选项 1 不会重新启动会话。重新启动 Python 会话意味着在此命令运行之前通过运行单元格创建的所有先前对象都将被删除。换句话说，重新启动会话然后运行所有单元格（选项 2 或 3）模拟了如果你在执行整个 notebook 之前完全重新启动 Jupyter，你的 notebook 代码将如何运行。

![](img/5b368d32226263d46af1c79e942ab764_373_0.png)

图 11.4 一个已激活、准备运行的单元格。红色箭头指向单元格左侧的蓝色矩形。蓝色矩形表示它已准备好运行。这可以通过点击运行按钮（红色圈出）来完成。

![](img/5b368d32226263d46af1c79e942ab764_373_1.png)

图 11.5 可以通过点击 Restart Kernel and Run All Cells 来重新启动 Python 会话。

#### 11.4.2 内核

内核是执行 notebook 中代码并输出结果的程序。Jupyter 已经为许多不同的编程语言创建了内核，这意味着 Jupyter 可以解释和执行许多不同编程语言的代码。要运行 Python 代码，你的 notebook 需要一个 Python 内核。在窗口的右上角，你可以看到一个指示内核状态的圆圈。如果圆圈是空的（ ），则内核空闲并准备执行代码。如果圆圈是实心的（ ），则内核正忙于运行某些代码。

你可能会遇到内核卡住时间过长、notebook 运行缓慢且无响应，或者内核失去连接等问题。如果发生这种情况，请尝试以下步骤：

1. 在屏幕顶部，点击 **Kernel**，然后点击 **Interrupt Kernel**。
2. 如果这没有帮助，点击 **Kernel**，然后点击 **Restart Kernel** ... 如果这样做，你将需要从 notebook 的开头重新运行代码单元格，直到你暂停工作的地方。
3. 如果仍然没有帮助，请重新启动 Jupyter。首先，通过点击屏幕左上角的 **File**，然后点击 **Save Notebook** 来保存你的工作。接下来，如果你是通过 JupyterHub 服务器访问 Jupyter，请从 **File** 菜单点击 **Hub Control Panel**。选择 **Stop My Server** 来关闭它，然后点击 **My Server** 按钮重新启动它。如果你是在自己的计算机上运行 Jupyter，请从 **File** 菜单点击 **Shut Down**，然后重新启动 Jupyter。最后，导航回你正在处理的 notebook。

#### 11.4.3 创建新的代码单元格

要在 Jupyter 中创建一个新的代码单元格（图 11.6），请点击工具栏上的 + 按钮。默认情况下，Jupyter 中所有新单元格都以代码单元格开始，因此之后，你只需在刚创建的新单元格中编写 Python 代码即可。

### 11.5 Markdown 单元格

Jupyter notebook 中的文本单元格称为 Markdown 单元格。Markdown 单元格是富格式文本单元格，这意味着你可以**加粗**和*斜体化*文本，

#### 11.5.1 编辑 Markdown 单元格

要在 Jupyter 中编辑一个 Markdown 单元格，你需要双击该单元格。执行此操作后，将显示未格式化（或*未渲染*）的文本版本（图 11.7）。然后，你可以使用键盘编辑文本。要查看格式化（或*已渲染*）的文本（图 11.8），请点击工具栏上的 **Run** (▶) 按钮，或使用 `Shift + Enter` 键盘快捷键。

#### 11.5.2 创建新的 Markdown 单元格

要在 Jupyter 中创建一个新的 Markdown 单元格，请点击工具栏上的 + 按钮。默认情况下，Jupyter 中所有新单元格都以代码单元格开始，因此需要更改单元格格式，才能将其识别并渲染为 Markdown 单元格。为此，请用光标点击单元格以确保其被激活。然后点击工具栏上显示“Code”的下拉框（它位于 ⏵ 按钮旁边），并将其从“**Code**”更改为“**Markdown**”（图 11.9）。

## 11.6 保存你的工作

与处理任何文件一样，经常保存你的工作至关重要，这样你就不会丢失进度。Jupyter 具有自动保存功能，会定期保存打开的文件。默认设置为每两分钟保存一次。你也可以通过从 **File** 菜单中选择 **Save Notebook**、点击工具栏上的磁盘图标，或使用键盘快捷键（Windows 为 `Control + S`，Mac OS 为 `Command + S`）来手动保存 Jupyter notebook。

## 11.7 运行 notebook 的最佳实践

### 11.7.1 执行代码单元格的最佳实践

正如你现在可能知道（或至少想象）的那样，Jupyter notebook 非常适合交互式地编辑、编写和运行 Python 代码；这正是它们的设计目的。因此，Jupyter notebook 在代码单元格执行顺序方面具有灵活性。这种灵活性意味着可以使用 **Run (▶)** 按钮以任何任意顺序运行代码单元格。但这种灵活性也有一个缺点：它可能导致 Jupyter notebook 的代码无法按线性顺序（从 notebook 的顶部到底部）执行。非线性 notebook 是有问题的，因为线性顺序是运行代码文档的常规方式，其他人在运行你的 notebook 时也会有这种期望。最后，如果代码用于某些自动化过程，它将需要按线性顺序从 notebook 的顶部到底部运行。

无意中创建非线性 notebook 最常见的方式是仅依赖使用 (▶) 按钮来执行单元格。例如，假设你编写了一些 Python 代码来创建一个 Python 对象，比如一个名为 y 的变量。当你执行该单元格并创建 y 时，它将一直存在，直到使用 Python 代码有意删除它，或者 Jupyter notebook 的 Python 会话（即内核）停止或重启。它也可以在另一个不同的代码单元格中被引用（图 11.10）。总之，这意味着你可以在 notebook 中更靠上的位置编写一个引用 y 的代码单元格，并在当前会话中无错误地执行它（图 11.11）。如果并且只有当你以相同的非常规顺序运行单元格时，这在未来的会话中也可以成功完成。然而，很难记住这种非常规顺序，而且这也不是其他人期望你的代码被执行的顺序。因此，将来当 notebook 按常规线性顺序运行时，这将导致错误（图 11.12）。

你也可以通过在一个单元格中创建一个对象，而该对象后来被删除，从而意外地创建一个无法工作的 notebook。在这种情况下，该对象仅存在于该特定的 Python 会话中，一旦 notebook 重启并再次运行，它就不再存在。如果该对象在该 notebook 的另一个单元格中被引用，那么在新会话中再次运行 notebook 时会发生错误。

这些事件在编写代码时可能不会对当前的 Python 会话产生负面影响；但正如你现在可能看到的，当该 notebook 在未来的会话中运行时，它们很可能会导致错误。定期在全新的 Python 会话中执行整个 notebook 将有助于防止这种情况。如果你重启会话，并且在线性顺序运行所有单元格时似乎出现了新的错误，你至少可以意识到存在问题。尽早知道这一点将使你能够修复问题，并确保你的 notebook 可以从头到尾线性运行。

我们建议的最佳实践是，在任何工作期间内，至少在全新的 Python 会话中运行整个 notebook 2-3 次。请注意，关键的是，你*必须在全新的 Python 会话中执行此操作*，方法是重启你的内核。我们建议使用菜单中的 **Kernel » Restart Kernel and Run All Cells ...** 命令或工具栏上的 **▶▶** 按钮。请注意，**Run » Run All Cells** 菜单项不会重启内核，因此不足以防止这些错误。

### 11.7.2 在 notebook 中包含 Python 包的最佳实践

如今，大多数数据分析都依赖于外部 Python 包中的函数，这些函数并非 Python 内置。一个例子是我们在本书中大量依赖的 `pandas` 包。该包为我们提供了诸如用于读取数据的 `read_csv` 函数，以及用于子集化行和列的 `loc[]` 函数。我们还使用 `altair` 包来创建高质量的图形。

正如本书前面提到的，外部 Python 包需要在使用其包含的函数之前加载。我们推荐的方法是通过 `import package_name`，也许还可以给它一个更短的别名，如 `import package_name as pn`。但是，这行代码应该在 Jupyter notebook 中的哪里编写呢？一个想法是在 notebook 中使用该函数之前立即加载库。然而，尽管这在技术上可行，但当其他人查看或尝试运行 notebook 时，这会导致隐藏的或至少不明显的 Python 包依赖关系。如果所需的 Python 包未安装，当在另一台计算机上执行 notebook 时，这些隐藏的依赖关系可能会导致错误。此外，如果数据分析代码运行时间很长，发现需要安装的隐藏依赖关系以便分析能够无错误地运行，可能需要花费大量时间。

因此，我们建议你在 Jupyter notebook 顶部附近的代码单元格中加载所有 Python 包。在开始时加载所有包可确保在调用其函数之前加载所有包，假设 notebook 按照上述建议从顶部到底部线性运行。它还使其他查看或运行 notebook 的人能够轻松地看到分析中使用了哪些外部 Python 包，从而知道他们应该在计算机上安装哪些包才能成功运行分析。

### 11.7.3 运行 notebook 最佳实践总结

1.  编写代码使其能够按线性顺序执行。
2.  在 Jupyter notebook 中编写代码时，经常（每个工作会话 2-3 次）通过 Jupyter 菜单中的 **Kernel » Restart Kernel and Run All Cells ...** 命令或工具栏上的 **▶▶** 按钮，按线性顺序并完整地运行 notebook。
3.  将加载外部 Python 包的代码写在 Jupyter notebook 的顶部附近。

## 11.8 探索数据文件

在尝试将数据文件读入 Python 之前，预览它们至关重要，以查看是否有列名、分隔符是什么，以及是否有需要跳过的行。在 Jupyter 中，你可以通过右键单击 Jupyter 文件浏览器中的文件名，选择 **Open with**，然后选择 **Editor**（图 11.13），以纯文本格式（图 11.14）预览存储为纯文本文件（例如，逗号分隔和制表符分隔文件）的数据文件。假设你

## 11.8 探索数据文件

![](img/5b368d32226263d46af1c79e942ab764_381_0.png)

**图 11.13** 在 Jupyter 中使用编辑器打开数据文件。

如果未指定使用编辑器打开数据文件，Jupyter 会为你呈现一个漂亮的表格。这样你就无法看到列分隔符，因此也就不知道该使用哪个函数，以及该使用哪些参数和值。

![](img/5b368d32226263d46af1c79e942ab764_381_1.png)

**图 11.14** 在 Jupyter 编辑器中查看的数据文件。

## 11.9 导出为不同的文件格式

在 Jupyter 中，查看、编辑和运行 Python 代码是在扩展名为 `.ipynb` 的 Jupyter notebook 文件格式中完成的。这种文件格式在 Jupyter 之外不易打开和查看。因此，为了与不常使用 Jupyter 的人分享你的分析，建议你将执行后的分析导出为更常见的文件类型，例如 `.html` 文件或 `.pdf` 文件。我们建议在执行分析后导出 Jupyter notebook，这样你也可以分享代码的输出结果。但请注意，你的受众将无法使用 `.html` 或 `.pdf` 文件来*运行*你的分析。如果你希望受众能够重现分析，你必须为他们提供 `.ipynb` Jupyter notebook 文件。

### 11.9.1 导出为 HTML

导出为 `.html` 将生成一个可共享的文件，任何人都可以使用网页浏览器（例如 Firefox、Safari、Chrome 或 Edge）打开。`.html` 输出将生成一个在视觉上与 Jupyter notebook 在 Jupyter 中显示效果相似的文档。需要注意的一点是，如果你的 Jupyter notebook 中包含图片，你需要同时分享图片文件和 `.html` 文件才能看到它们。

### 11.9.2 导出为 PDF

导出为 `.pdf` 将生成一个可共享的文件，任何人都可以使用多种程序打开，包括 Adobe Acrobat、Preview、网页浏览器等。导出为 PDF 的好处在于它是一个独立的文档，即使 Jupyter notebook 中包含了对图片文件的引用。遗憾的是，默认设置会导致生成的文档在视觉上与 Jupyter notebook 的显示效果有很大不同。字体、页边距和其他细节在 `.pdf` 输出中会显得不同。

## 11.10 创建新的 Jupyter notebook

在某个时候，你可能希望为自己的项目创建一个全新的 Jupyter notebook，而不是查看、运行或编辑由他人开始的 notebook。为此，请导航到 **Launcher** 选项卡，然后点击 **Notebook** 标题下的 Python 图标。如果没有可见的 **Launcher** 选项卡，

![](img/5b368d32226263d46af1c79e942ab764_383_0.png)

**图 11.15** 点击 Notebook 标题下的 Python 图标将创建一个带有 Python 内核的新 Jupyter notebook。

你可以通过点击 Jupyter 文件浏览器顶部的 + 按钮来获取一个新的（图 11.15）。

创建新的 Jupyter notebook 后，请务必为其指定一个描述性的名称，因为默认文件名是 `Untitled.ipynb`。你可以通过首先右键单击刚刚创建的 notebook 文件名，然后单击 **Rename** 来重命名文件。这将使文件名变为可编辑状态。使用键盘更改名称。按 `Enter` 键或在 Jupyter 界面中的任何其他位置单击将保存更改后的文件名。

我们建议不要在文件名中使用空格或非标准字符。这样做不会阻止你在 Jupyter 中使用该文件。然而，当你开始进行涉及重复和自动化的更高级数据科学项目时，这类事情会变得很麻烦。我们建议使用小写字母命名文件，并用连字符 (-) 或下划线 (_) 分隔单词。

## 11.11 附加资源

- JupyterLab 文档[^1] 是查找有关在 Jupyter notebook 中工作的更多信息的下一个好去处。该文档对我们本章涵盖的所有主题进行了更详细的介绍，并涵盖了更高级的主题。

[^1]: https://jupyterlab.readthedocs.io/en/latest/

- 如果你热衷于学习用于富文本格式的 Markdown 语言，两个好的起点是 CommonMark 的 Markdown 速查表[^2] 和 Markdown 教程[^3]。

[^2]: https://commonmark.org/help/
[^3]: https://commonmark.org/help/tutorial/

# 12 使用版本控制进行协作

> 你主要是在与自己协作，而两个月前的我从不回复邮件。
>
> ——Mark T. Holder

## 12.1 概述

本章将介绍使用版本控制系统来跟踪项目在其生命周期中的变化、在协作团队中共享和编辑代码，以及将完成的项目分发给目标受众的概念。本章还将介绍如何使用两种最常见的版本控制工具：用于本地版本控制的 Git 和用于远程版本控制的 GitHub。我们将重点介绍在标准数据科学项目中日常使用的最常见的版本控制操作。Git 有许多用户界面；在本章中，我们将介绍 Jupyter Git 界面。

## 12.2 章节学习目标

在本章结束时，读者将能够做到以下几点：

- 描述什么是版本控制，以及数据分析项目为何能从中受益。
- 在 GitHub 上创建远程版本控制仓库。
- 使用 Jupyter 的 Git 版本控制工具进行项目版本管理和协作：
    - 克隆远程版本控制仓库以创建本地仓库。
    - 将更改提交到本地版本控制仓库。
    - 将本地更改推送到远程版本控制仓库。
    - 从远程版本控制仓库拉取更改到本地版本控制仓库。
    - 解决合并冲突。
- 为协作者提供对远程 GitHub 仓库的访问权限。
- 使用 GitHub issues 与协作者沟通。
- 在与他人协作项目时遵循最佳实践。

## 12.3 什么是版本控制，为什么我应该使用它？

数据分析项目通常需要迭代和修订，才能从最初的想法发展到准备就绪、可供目标受众使用的产品。如果没有有意识地努力跟踪对分析所做的更改，项目往往会变得混乱。这种混乱可能对分析项目产生严重的负面影响，包括你的代码无法重现的结果、包含想法片段的临时文件被遗忘或不易找到、令人困惑的文件名导致不清楚哪个是当前的工作版本（例如 `document_final_draft_final.txt`、`to_hand_in_final_v2.txt` 等），等等。

此外，数据分析项目的迭代性质意味着大多数时候，与受众分享的最终分析版本只是在开发该分析过程中探索内容的一小部分。数据可视化和建模方法的变化，以及一些负面结果，通常无法仅通过审查最终、完善的分析来观察到。分析开发过程中这些部分的不可观察性可能导致其他人重复那些效果不佳的事情，而不是看到哪些效果不佳，并将其作为通往新的、更富有成效的方法的跳板。

最后，数据分析通常由一个团队而非单个人完成。这意味着文件需要在多台计算机之间共享，并且通常最终会有多人同时编辑项目。在这种情况下，确定谁拥有项目的最新版本——以及如何解决冲突的编辑——可能是一个真正的挑战。

*版本控制*有助于解决这些挑战。版本控制是在文档开发历史中记录更改的过程，包括更改的时间和执行者。它还提供了查看项目早期版本和还原更改的手段。版本控制最常用于软件开发，但可用于任何类型项目的任何电子文件，包括数据分析。能够记录和查看数据分析项目的历史对于理解如何以及为何做出使用某种方法而非另一种方法的决策等至关重要。版本控制还通过与他人共享编辑和解决冲突编辑的工具来促进协作。但即使你独自进行项目，你也应该使用版本控制。它帮助你跟踪你做了什么、何时做的以及你计划下一步做什么。

要对项目进行版本控制，你通常需要两样东西：一个*版本控制系统*和一个*仓库托管服务*。版本控制系统是负责跟踪更改、与他人共享你所做的更改、从他人那里获取更改以及解决冲突编辑的软件。仓库托管服务负责在线存储版本控制项目的副本（一个*仓库*），你和你的协作者可以远程访问它、讨论问题和错误，并分发你的最终产品。对于这两项，都有多种选择。在本教材中，我们将使用 Git 进行版本控制，使用 GitHub 进行仓库托管，因为两者目前都是使用最广泛的平台。在本章末尾的附加资源部分，我们列出了当今使用的许多常见版本控制系统和仓库托管服务。

> **注意：** 从技术上讲，你*不必*使用仓库托管服务。例如，你可以对仅存储在计算机文件夹中的项目进行版本控制——从不在仓库托管服务上共享它。但使用仓库托管服务有几个主要好处，包括管理协作者访问权限、讨论和跟踪错误的工具，以及让外部协作者贡献工作的能力，更不用说将你的工作备份在云端的安全性了。由于大多数仓库托管服务现在都提供免费账户，因此很少有情况你会不想为你的项目使用它。

## 第十二章 使用版本控制进行协作

![](img/5b368d32226263d46af1c79e942ab764_388_0.png)

**图 12.1** 本地与远程版本控制仓库示意图。

## 12.4 版本控制仓库

通常，当我们为一个数据分析项目启用版本控制时，我们会创建仓库的两个副本（图 12.1）。一个副本用作我们的主要工作区，我们在此创建、编辑和删除文件。这个副本通常被称为**本地仓库**。本地仓库最常见于我们的计算机或笔记本电脑上，但也可以存在于服务器（例如 JupyterHub）的工作区中。另一个副本通常存储在仓库托管服务（例如 GitHub）中，我们可以轻松地与协作者共享。这个副本通常被称为**远程仓库**。

仓库的两个副本都有一个**工作目录**，你可以在其中创建、存储、编辑和删除文件（例如图 12.1 中的 `analysis.ipynb`）。两个副本也都维护着完整的项目历史（图 12.1）。这个历史记录是项目文件所有已创建版本的记录。仓库历史不是自动生成的；必须明确告知 Git 何时记录项目的版本。这些记录被称为**提交**。它们是文件内容的快照，以及记录创建时关于仓库的元数据（谁进行了提交、何时提交等）。在图 12.1 所示的本地和远程仓库中，“仓库历史”部分内有两个矩形代表提交。白色矩形代表最近的提交，而较浅的矩形代表之前的提交。每个提交都可以通过一个易于阅读的**消息**（你在提交时编写）和一个 Git 自动为你添加的**提交哈希**来标识。

消息的目的是包含自上次提交以来所做工作的简要、丰富的描述。消息在项目生命周期中充当非常有用的变更叙述。如果你想查看或恢复到项目的早期版本，消息可以帮助你确定要查看或恢复到哪个提交。在图 12.1 中，你可以看到两个这样的消息，每个提交一个：`Created README.md` 和 `Added analysis draft`。

哈希是一个由大约 40 个字母和数字组成的字符串。哈希的目的是作为提交的唯一标识符，Git 使用它来索引项目历史。尽管哈希相当长——想象一下需要输入 40 个精确的字符来查看旧项目版本！——Git 能够使用较短版本的哈希。在图 12.1 中，你可以看到两个这样的缩短哈希，每个提交一个：`Daa29d6` 和 `884c7ce`。

## 12.5 版本控制工作流

当你在本地版本控制仓库中工作时，通常需要在常规工作流程中采取三个额外的步骤。除了像往常一样处理文件——创建、编辑和删除文件——你必须：

1.  告诉 Git 何时在本地仓库中提交你自己的更改。
2.  告诉 Git 何时将你的新提交发送到远程 GitHub 仓库。
3.  告诉 Git 何时从远程 GitHub 仓库检索任何新的更改（由他人做出）。

在本节中，我们将详细讨论这三个步骤。

### 12.5.1 将更改提交到本地仓库

在本地版本控制仓库中处理文件（例如使用 Jupyter）并保存你的工作时，这些更改最初只会存在于本地仓库的工作目录中（图 12.2）。

![](img/5b368d32226263d46af1c79e942ab764_390_0.png)

**图 12.2** 包含文件更改的本地仓库。

一旦你达到希望 Git 记录当前工作版本的节点，你就需要**提交**（即快照）你的更改。此操作的前提是告诉 Git 哪些文件应包含在该快照中。我们将此步骤称为将文件**添加**到**暂存区**。请注意，暂存区不是计算机上真实的物理位置；它是在文件被提交之前的一个概念性占位符。Git 版本控制系统使用暂存区的好处在于，你可以选择只提交某些文件的更改。例如，在图 12.3 中，我们只添加了对分析项目重要的两个文件（`analysis.ipynb` 和 `README.md`），而没有添加我们个人的项目草稿笔记（`notes.txt`）。

一旦我们希望提交的文件被添加到暂存区，我们就可以将这些文件提交到仓库历史中（图 12.4）。当我们这样做时，我们需要包含一个有用的*提交消息*，以告知协作者（通常包括未来的你！）所做的更改。在图 12.4 中，消息是 `Message about changes . . .`；在你的工作中，你应该确保将其替换为关于更改内容的详实消息。这里还需要注意的是，这些更改仅被提交到本地仓库的历史中。GitHub 上的远程仓库尚未更改，协作者还无法看到你的新更改。

![](img/5b368d32226263d46af1c79e942ab764_391_0.png)

**图 12.3** 在本地仓库中将修改后的文件添加到暂存区。

### 12.5.2 将更改推送到远程仓库

一旦你进行了一次或多次希望与协作者共享的提交，你就需要**推送**（即发送）这些提交回 GitHub（图 12.5）。这会更新远程仓库（即 GitHub）中的历史记录，使其与你本地仓库中的内容匹配。现在，当协作者与远程仓库交互时，他们将能够看到你所做的更改。你也可以放心，你的工作现在已在云端备份。

![](img/5b368d32226263d46af1c7c942ab764_391_1.png)

**图 12.4** 将暂存区中的修改文件提交到本地仓库历史，并附上关于更改内容的详实消息。

![](img/5b368d32226263d46af1c79e942ab764_392_0.png)

**图 12.5** 推送提交以将更改发送到 GitHub 上的远程仓库。

### 12.5.3 从远程仓库拉取更改

如果你与协作者一起处理一个项目，他们也会对文件进行更改（例如，修改 Jupyter notebook 中的分析代码和项目的 README 文件），将这些更改提交到他们自己的本地仓库，并将他们的提交推送到远程 GitHub 仓库以与你共享。当他们推送更改时，这些更改最初只会存在于远程 GitHub 仓库中，而不会出现在你的本地仓库中（图 12.6）。

要从 GitHub 上的远程仓库获取新的更改，你需要将这些更改**拉取**到你自己的本地仓库。通过拉取更改，你可以将本地仓库与 GitHub 上的内容同步（图 12.7）。

![](img/5b368d32226263d46af1c79e942ab764_393_0.png)

**图 12.6** 协作者推送的更改，或直接在 GitHub 上创建的更改，不会自动发送到你的本地仓库。

此外，在你从远程仓库拉取更改之前，你将无法再推送任何更改（尽管你仍然可以在自己的本地仓库中工作和进行提交）。

## 12.6 使用 GitHub 处理远程仓库

既然你已经了解了 Git 版本控制的一些关键通用概念和工作流程，我们将逐步介绍实际操作步骤。有几种不同的方法可以开始在新项目中使用版本控制。为了简单和易于设置，我们建议首先创建一个远程仓库。本节介绍如何在 GitHub 上创建和编辑远程仓库。一旦你设置好了远程仓库，我们建议**克隆**（或复制）该仓库以创建一个本地仓库，你主要在此进行工作。你可以在自己的计算机上或服务器（例如 JupyterHub 服务器）的工作区中克隆仓库。下面的[第 12.7 节](#section-12.7)将详细介绍这第二步。

## 第12章 使用版本控制进行协作

![](img/5b368d32226263d46af1c79e942ab764_394_0.png)

图12.7 从远程GitHub仓库拉取更改以同步你的本地仓库。

### 12.6.1 在GitHub上创建远程仓库

在GitHub上创建远程仓库之前，你需要一个GitHub账户；你可以在github.com¹上注册一个免费账户。登录账户后，你可以通过点击右上角的“+”图标，然后选择“New Repository”来创建一个新仓库以托管你的项目，如图12.8所示。

仓库可以设置多种配置，包括名称、可选描述，以及是否包含几个模板文件。最重要的配置项之一是选择对外可见性，即公开或私有。*公开*仓库可被任何人查看。*私有*仓库仅可被你本人查看。公开和私有仓库都只能由你编辑，但你可以通过授予其他协作者访问权限来改变这一点。

要开始使用一个包含模板README.md文件的*公开*仓库，请按照图12.9所示的步骤操作：

¹https://github.com/

![](img/5b368d32226263d46af1c79e942ab764_395_0.png)

图12.8 可以通过点击+菜单中的“New Repository”在GitHub上创建新仓库。

- 1. 输入你的项目仓库名称。在下面的示例中，我们使用`canadian_languages`。大多数仓库遵循类似的命名约定，仅使用小写字母单词，并用下划线或连字符分隔。
- 2. 为你的仓库选择隐私选项。
- 3. 选择“Add a README file”。这将在你的仓库根文件夹中创建一个模板`README.md`文件。
- 4. 当你对仓库名称和配置满意时，点击绿色的“Create Repository”按钮。

一个新创建的、包含`README.md`模板文件的公开仓库，其外观应类似于图12.10所示。

### 12.6.2 使用笔形工具在GitHub上编辑文件

笔形工具可用于编辑现有的纯文本文件。当你点击笔形工具时，文件将在一个文本框中打开，你可以使用键盘进行更改（图12.11和图12.12）。

完成编辑后，可以通过*提交*更改来“保存”它们。当你在仓库中*提交文件*时，版本控制系统会记录该文件当时的快照。随着你继续处理项目，你可能会对单个文件进行多次提交；这会为该文件生成有用的历史版本记录。在GitHub上，如果你点击绿色的“Commit changes”按钮，它将保存文件并进行提交（图12.13）。

回顾第12.5.1节，通常你需要在提交文件之前将它们添加到暂存区。为什么在GitHub上直接操作时我们不需要这样做？在后台，当你点击绿色的“Commit changes”按钮时，GitHub*确实*在提交之前将该文件添加到了暂存区。但请注意，在GitHub上，你一次只能提交对一个文件的更改。当你在自己的本地仓库中工作时，你可以同时提交对多个文件的更改。当项目的一个“改进”涉及修改多个文件时，这尤其有用。你还可以在本地仓库中运行代码等操作，而这些在GitHub上是无法做到的。总的来说，在GitHub上的编辑仅限于对纯文本文件的小幅修改。

![](img/5b368d32226263d46af1c79e942ab764_398_0.png)

**图12.13** 使用笔形工具保存更改需要提交这些更改，并附带相关的提交信息。

![](img/5b368d32226263d46af1c79e942ab764_399_0.png)

图12.14 可以直接在GitHub上创建新的纯文本文件。

### 12.6.3 使用“Add file”菜单在GitHub上创建文件

“Add file”菜单可用于创建新的纯文本文件和从你的计算机上传文件。要创建新的纯文本文件，请点击“Add file”下拉菜单并选择“Create new file”选项（图12.14）。

将打开一个页面，其中有一个用于输入文件名的小文本框，以及一个用于输入所需文件内容文本的较大文本框。注意两个选项卡：“Edit new file”和“Preview”。在它们之间切换可以让你分别输入和编辑文本，以及查看文本渲染后的效果（图12.15）。请注意，GitHub使用与Jupyter notebooks非常相似的markdown语法来理解和渲染.md文件，因此“Preview”选项卡对于检查markdown代码的正确性特别有帮助。

通过点击页面底部的绿色“Commit changes”按钮来保存并提交你的更改（图12.16）。

你也可以使用“Add file”下拉菜单并选择“Upload files”来上传你在本地计算机上创建的文件（图12.17）。要从本地计算机选择要上传的文件，你可以将它们拖放到图12.18所示的灰色框区域，或者点击“choose your files”链接以访问文件浏览器对话框。选择要上传的文件后，点击页面底部的绿色“Commit changes”按钮（图12.18）。

![](img/5b368d32226263d46af1c79e942ab764_400_0.png)

图12.15 新的纯文本文件需要在红色圆圈标出的文本框中输入文件名，并在较大的文本框（红色箭头）中输入文件内容。

![](img/5b368d32226263d46af1c79e942ab764_400_1.png)

图12.16 为了保存，新创建的文件需要连同相关的提交信息一起提交。

![](img/5b368d32226263d46af1c79e942ab764_401_0.png)

图12.17 任何类型的新文件都可以上传到GitHub。

![](img/5b368d32226263d46af1c79e942ab764_401_1.png)

图12.18 通过将文件拖放到GitHub网站（红色圆圈）或点击“choose your files”来指定要上传的文件。上传的文件也需要连同相关的提交信息一起提交。

请注意，Git和GitHub旨在跟踪单个文件的更改。**不要**将整个项目以归档文件（例如`.zip`）的形式上传。如果你这样做，Git只能跟踪整个`.zip`文件的更改，而这将是不可读的。提交一个大的归档文件违背了使用版本控制的全部目的：你将无法查看、解释或找到项目任何实际内容历史记录中的更改。

## 12.7 使用Jupyter处理本地仓库

尽管有几种方法可以在GitHub上创建和编辑文件，但它们对于高效创建和编辑复杂文件，或需要执行以评估其是否工作的文件（例如包含代码的文件）来说，功能还不够强大。例如，你无法直接在GitHub上运行用Python编写的分析。因此，能够将GitHub上创建的远程仓库连接到本地编码环境非常有用。这可以通过创建并使用仓库的本地副本来实现。在本章中，我们重点介绍如何通过Jupyter Git扩展在Jupyter中与Git交互。Jupyter Git扩展可以在你本地计算机上的Jupyter中运行，也可以在JupyterHub服务器上运行。我们建议在阅读本章之前先阅读[第11章](https://example.com)以学习如何使用Jupyter。

### 12.7.1 生成GitHub个人访问令牌

为了在你的本地仓库和GitHub上的远程仓库之间发送和检索工作，你经常需要向GitHub进行身份验证以证明你拥有必要的权限。有几种方法可以做到这一点，但对于初学者，我们建议使用HTTPS方法，因为它更简单且需要更少的设置。为了使用HTTPS方法，GitHub要求你提供一个*个人访问令牌*。个人访问令牌就像密码——所以要保密！——但它让你能更精细地控制令牌可用于访问账户的哪些部分，并允许你为身份验证设置过期日期。要生成个人访问令牌，你必须首先访问[https://github.com/settings/tokens](https://github.com/settings/tokens)，这将带你到账户设置中的“Personal access tokens”页面。到达后，点击“Generate new token”（图12.19）。请注意，你可能需要使用用户名和密码重新进行身份验证才能继续。

你将被要求添加一个备注来描述你的个人访问令牌的用途。接下来，你需要为令牌选择权限；在这里你可以控制令牌可用于访问账户的哪些部分。请确保只选择你绝对需要的权限。

### 12.7.2 使用 Jupyter 克隆仓库

将远程仓库从 GitHub 克隆到本地，会创建一个本地副本，该副本知道其来源，因此知道向何处发送/接收新的提交编辑。为此，首先从 GitHub 上“Code”下拉菜单的 HTTPS 标签页复制 URL（图 12.22）。

打开 Jupyter，然后点击文件浏览器标签页上的 Git+ 图标（图 12.23）。

粘贴你创建的 GitHub 项目仓库的 URL，然后点击蓝色的“CLONE”按钮（图 12.24）。

在文件浏览器标签页上，你现在会看到一个用于该仓库的文件夹。此文件夹内将包含 GitHub 上存在的所有文件（图 12.25）。

### 12.7.3 指定要提交的文件

既然你已经从 GitHub 克隆了远程仓库以创建本地仓库，你就可以开始编辑、创建和删除文件了。例如，假设你创建并保存了一个新文件（名为 `eda.ipynb`），并希望将其发送回 GitHub 上的项目仓库（图 12.26）。要将此修改后的文件“添加”到暂存区（即，标记这是一个我们希望提交其更改的文件），请点击 Jupyter 最左侧的 Jupyter Git 扩展图标（图 12.26）。

这将打开 Jupyter Git 图形用户界面窗格。接下来，点击你想要“添加”的文件旁边的加号（+）（图 12.27）。请注意，由于这是该文件的首次更改，它位于“未跟踪”标题下。但是，下次你编辑此文件并希望添加更改时，你会在“已更改”标题下找到它。

你还会在“未跟踪”标题下看到一个 `eda-checkpoint.ipynb` 文件。这是当你处理 `eda.ipynb` 时，Jupyter 创建的临时“检查点文件”。你通常不希望将自动生成的文件添加到 Git 仓库中；只添加你直接创建和编辑的文件。

点击加号（+）会将文件从“未跟踪”标题移动到“已暂存”标题，这样 Git 就知道你想要一个其当前状态的快照作为提交（图 12.28）。现在你准备好“提交”更改了。请务必包含一个（清晰且有用的！）关于更改了什么的消息，以便你的协作者（以及未来的你）知道这次提交中发生了什么。

### 12.7.4 进行提交

要使用关联的提交消息对更改进行快照，你必须在 Git 窗格底部的文本框中输入一条消息，然后点击蓝色的“Commit”按钮（图 12.29）。强烈建议编写关于更改内容的有用且有意义的消息。这些提交消息，以及给定提交的时间戳，是在你需要查看或检索文件的过去版本，或将项目恢复到较早状态时，浏览项目历史记录的主要方式。当你第一次点击“Commit”按钮时，系统会提示你输入你的姓名和电子邮件。这只需要在你使用 Git 的每台机器上执行一次。

“提交”文件后，你会看到有 0 个“已暂存”文件。你现在准备好将更改推送到 GitHub 上的远程仓库（图 12.30）。

### 12.7.5 将提交推送到 GitHub

要将已提交的更改发送回 GitHub 上的远程仓库，你需要*推送*它们。为此，请点击 Jupyter Git 标签页上带有向上箭头的云图标（图 12.31）。

然后系统会提示你输入你的 GitHub 用户名和你之前生成的个人访问令牌（而不是你的账户密码！）。点击蓝色的“OK”按钮以启动推送（图 12.32）。

如果文件成功推送到 GitHub 上的项目仓库，你将看到一条成功消息（图 12.33）。点击“Dismiss”以继续在 Jupyter 中工作。

如果你访问 GitHub 上的远程仓库，你会看到更改现在也存在于那里（图 12.34）。

## 12.8 协作

### 12.8.1 授予协作者访问你项目的权限

如前所述，GitHub 允许你控制谁可以访问你的项目。公共和私有项目的默认设置都是只有创建 GitHub 仓库的人拥有创建、编辑和删除文件的权限（*写入权限*）。要授予你的协作者对项目的写入权限，请导航到“Settings”标签页（图 12.35）。

然后点击“Manage access”（图 12.36）。

然后点击绿色的“Invite a collaborator”按钮（图 12.37）。

输入协作者的 GitHub 用户名或电子邮件，并在其出现时选择他们的名字（图 12.38）。

最后，点击绿色的“Add <COLLABORATORS_GITHUB_USER_NAME> to this repository”按钮（图 12.39）。

此后，你应该会在“Manage access”标签页下看到你新添加的协作者。他们应该会收到一封邀请加入的电子邮件

## 第12章 与版本控制协作

![](img/5b368d32226263d46af1c79e942ab764_414_0.png)

图12.36 GitHub网页界面中的“管理访问权限”标签页。

![](img/5b368d32226263d46af1c79e942ab764_414_1.png)

图12.37 GitHub网页界面中的“邀请协作者”按钮。

![](img/5b368d32226263d46af1c79e942ab764_415_0.png)

图12.38 可以输入协作者GitHub用户名或邮箱的文本框。

![](img/5b368d32226263d46af1c79e942ab764_451_1.png)

图12.39 GitHub网页界面中用于确认将协作者添加到仓库的按钮。

![](img/5b368d32226263d46af1c79e942ab764_416_0.png)

图12.40 GitHub界面显示了最近一次向远程仓库推送提交的人员姓名、关联提交信息的预览、唯一的提交标识符以及提交快照的时间。

GitHub仓库作为协作者。他们需要接受此邀请才能获得写入权限。

### 12.8.2 使用Jupyter从GitHub拉取更改

现在我们将介绍如何使用Jupyter Git扩展工具，拉取协作者对我们的`eda.ipynb`分析文件所做的更改（图12.40）。

你可以通过点击Jupyter中带有向下箭头的云图标来告诉Git执行“拉取”操作（图12.41）。

一旦文件成功从GitHub拉取，你需要点击“关闭”以继续工作（图12.42）。

然后，当你打开（或刷新）你刚刚拉取了更改的文件时，你应该能够看到这些更改（图12.43）。

查看项目更改历史记录非常有用。你可以直接在Jupyter中通过点击Git标签页中的“历史记录”来完成（图12.44）。

![](img/5b368d32226263d46af1c79e942ab764_417_0.png)

图12.41 Jupyter Git扩展克隆按钮。

![](img/5b368d32226263d46af1c79e942ab764_417_1.png)

图12.42 成功从远程仓库拉取更改后的提示。

![](img/5b368d32226263d46af1c79e942ab764_418_0.png)

图12.43 协作者对eda.ipynb所做的更改（红色箭头高亮显示的代码）。

![](img/5b368d32226263d46af1c79e942ab764_418_1.png)

图12.44 使用Jupyter Git扩展查看版本控制仓库历史记录。

![](img/5b368d32226263d46af1c79e942ab764_419_0.png)

**图12.45** 错误消息，表明远程仓库上有你本地没有的更改。

一个良好的实践是在*每次*开始工作会话时，在开始处理本地副本之前，先拉取任何更改。如果你不这样做，而你的协作者已经将一些更改推送到GitHub上的项目，那么在你拉取之前，你将无法将你的更改推送到GitHub。这种情况可以通过[图12.45](#fig-12-45)中显示的错误消息来识别。

通常，摆脱这种情况并不太麻烦。首先，你需要拉取存在于GitHub上但你本地仓库中还没有的更改。通常当这种情况发生时，Git可以自动为你合并更改，即使你和你的协作者在处理同一文件的不同部分。

然而，如果你和你的协作者对同一文件的同一行进行了更改，Git将无法自动合并更改——它将不知道是保留你的版本、你的协作者的版本，还是两者的某种混合。当这种情况发生时，Git会告诉你在某些文件中存在合并冲突（[图12.46](#fig-12-46)）。

![](img/5b368d32226263d46af1c79e942ab764_420_0.png)

图12.46 错误消息，表明你和你的协作者对同一文件的同一行进行了更改，Git将无法自动合并更改。

### 12.8.3 处理合并冲突

要修复合并冲突，你需要在纯文本编辑器中打开有问题的文件，并查找Git在文件中放置的特殊标记，这些标记会告诉你合并冲突发生的位置（图12.47）。

合并冲突的开始以<<<<<<< HEAD为前缀，结束以>>>>>>>为标记。在这些标记之间，Git还插入了一个分隔符（=======）。分隔符之前的版本是你的更改，分隔符之后的版本是GitHub上存在的更改。在图12.48中，你可以看到在你的本地仓库中，有一行代码将轴缩放设置为“sqrt”。看起来你的协作者也编辑了那一行，只是将轴缩放设置为“log”。

一旦你决定保留哪个版本的更改（或什么组合！），你需要使用纯文本编辑器删除Git添加的特殊标记（图12.49）。

文件必须保存、添加到暂存区，然后提交，之后你才能将更改推送到GitHub。

![](img/5b368d32226263d46af1c79e942ab764_421_0.png)

图12.47 如何在Jupyter中将Jupyter笔记本作为纯文本文件视图打开。

![](img/5b368d32226263d46af1c79e942ab764_421_1.png)

图12.48 合并冲突标识符（红色高亮显示）。

![](img/5b368d32226263d46af1c79e942ab764_422_0.png)

图12.49 已解决合并冲突的文件。

### 12.8.4 使用GitHub Issues进行沟通

在团队中处理项目时，你不仅希望记录谁在何时更改了项目的哪个文件——你还希望记录所做的决定、提出的想法、识别和解决的问题，以及围绕项目的所有其他沟通。电子邮件和消息应用程序都非常适合一般沟通，但并非为特定项目的沟通而设计：它们通常都没有按项目子主题组织对话、搜索与特定错误或软件版本相关的对话等功能。

GitHub *Issues*是电子邮件和消息应用程序的替代书面沟通媒介，专门设计用于促进特定项目的沟通。Issues从项目GitHub页面的“Issues”标签页*创建*，即使在对话结束且Issue被*关闭*后，它们仍然保留在那里（与电子邮件不同，Issues通常不会被删除）。通常每个主题创建一个Issue线程，并且可以使用GitHub的搜索工具轻松搜索。所有Issue对所有项目协作者都可访问，因此没有人会被排除在对话之外。最后，可以设置Issues，以便团队成员在创建新Issue或在Issue线程中发布新帖子时收到电子邮件通知。也可以通过电子邮件回复Issues。鉴于所有这些优势，我们强烈建议使用Issues进行项目相关沟通。

![](img/5b368d32226263d46af1c79e942ab764_423_0.png)

**图12.50** GitHub网页界面中的“Issues”标签页。

要创建GitHub Issue，首先点击“Issues”标签页（图12.50）。
接下来点击“New issue”按钮（图12.51）。
添加Issue标题（类似于电子邮件主题行），然后在较大的文本框中输入消息正文。最后，点击“Submit new issue”将Issue发布给其他人共享（图12.52）。
你可以通过在较大的文本框中添加你的书面回复并点击评论来回复某人创建的Issue（图12.53）。
当对话解决后，你可以点击“Close issue”。关闭的Issue可以稍后通过点击“Issue”标签页中的“Closed”标题链接来查看（图12.54）。

## 12.9 练习

本章涵盖材料的实践练习可以在随附的工作表仓库⁴的“与版本控制协作”行中找到。你可以在你的

⁴https://worksheets.python.datasciencebook.ca

## 第12章 使用版本控制进行协作

![](img/5b368d32226263d46af1c79e942ab764_424_0.png)

图12.51 GitHub网页界面上的“New issues”按钮。

![](img/5b368d32226263d46af1c79e942ab764_424_1.png)

图12.52 创建新GitHub issue的对话框和提交按钮。

## 12.9 练习

405

![](img/5b368d32226263d46af1c79e942ab764_425_0.png)

图12.53 回复GitHub issue的对话框。

![](img/5b368d32226263d46af1c79e942ab764_425_1.png)

图12.54 GitHub网页界面上的“Closed” issues标签页。

通过点击“launch binder”按钮在浏览器中启动。你也可以点击“view worksheet”来预览工作表的非交互版本。如果你选择下载工作表并在自己的机器上运行，请务必遵循第13章中关于计算机设置的说明。这将确保工作表提供的自动反馈和指导能够按预期工作。

## 12.10 附加资源

既然你已经掌握了使用Git和GitHub进行版本控制的基础知识，你可以通过以下列出的资源来扩展你的知识：

- GitHub的指南网站⁵是学习Git和GitHub下一步知识的绝佳来源。
- 科学计算中的“足够好”实践⁶ [Wilson et al., 2017] 提供了更多关于数据分析项目中有用工作流和“足够好”实践的建议。
- 除了GitHub⁷，还有其他流行的Git仓库托管服务，如GitLab⁸和BitBucket⁹。比较所有这些选项超出了本书的范围，在你成为更高级的用户之前，完全坚持使用GitHub是完全可以的。只是要知道你有其他选择！
- GitHub关于创建个人访问令牌¹⁰的文档是一个极好的附加资源，如果你在生成和使用个人访问令牌方面需要帮助，可以参考。

⁵ https://guides.github.com/
⁶ https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005510#sec014
⁷ https://github.com
⁸ https://gitlab.com
⁹ https://bitbucket.org
¹⁰ https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token

# 第13章
设置你的计算机

## 13.1 概述

在本章中，你将学习如何在自己的计算机上设置跟随本书学习所需的软件。鉴于安装说明可能因计算机设置而异，我们提供了适用于多个操作系统（Ubuntu Linux、MacOS和Windows）的说明。尽管本章中的说明可能在许多系统上有效，但我们已特别验证它们在以下计算机上有效：

- 运行Windows 10 Home、MacOS 13 Ventura或Ubuntu 22.04，
- 使用64位CPU，
- 连接到互联网，
- 使用英语作为默认语言。

## 13.2 章节学习目标

在本章结束时，读者将能够做到以下几点：

- 下载随附本书的工作表。
- 安装Docker虚拟化引擎。
- 使用在Docker容器中运行的JupyterLab编辑和运行工作表。
- 安装Git、JupyterLab Desktop和Python包。
- 使用JupyterLab Desktop编辑和运行工作表。

## 13.3 获取本书的工作表

包含本书练习的工作表在线地址为 https://worksheets.python.datasciencebook.ca。可以使用表格最右列中的Binder链接直接从该页面启动工作表。这是访问工作表最简单的方式，但请注意，你将无法保存你的工作并在以后返回继续。为了保存你的进度，你需要将工作表下载到自己的计算机并在本地处理。你可以使用页面顶部的链接¹将工作表下载为压缩的zip文件。解压下载的文件后，你将获得一个包含随附本书所有Jupyter notebook工作表的文件夹。有关使用Jupyter notebook的说明，请参见第11章。

## 13.4 使用Docker

下载工作表后，你接下来需要安装并运行在自己的计算机上处理Jupyter notebook所需的软件。手动进行此设置可能相当棘手，因为它涉及许多不同的软件包，更不用说获得所有软件的正确版本——除非所有版本都完全正确，否则工作表和自动评分测试可能无法工作。为了简化，我们建议你安装Docker²。Docker允许你在预构建的*容器*中运行你的Jupyter notebook，该容器附带了运行本书工作表所需的所有软件包的精确正确版本。

> **注意：** *容器*是你计算机内的一个虚拟用户空间。在容器内，你可以隔离运行软件，而不会干扰你机器上已存在的其他软件。在本书中，我们使用容器来运行特定版本的Python编程语言以及其他必要的包。该容器确保工作表正常运行，即使你的计算机上安装了不同版本的Python——或者即使你根本没有安装Python。

¹https://github.com/UBC-DSCI/data-science-a-first-intro-python-worksheets/archive/refs/heads/main.zip
²https://docker.com

### 13.4.1 Windows

**安装** 要在Windows上安装Docker，请访问在线Docker文档[^3]，并下载 `Docker Desktop Installer.exe` 文件。双击该文件打开安装程序，并按照安装向导的说明操作，在提示时选择 **WSL-2** 而不是 **Hyper-V**。

> **注意：** 有时，当你第一次在Windows上运行Docker时，会遇到错误消息。你可能看到的一些常见错误：

- 如果你需要更新WSL，可以在开始菜单中输入 `cmd.exe` 来运行命令行。输入 `wsl --update` 来更新WSL。
- 如果你计算机上的管理员帐户与你的用户帐户不同，你必须将用户添加到“docker-users”组。以管理员身份运行计算机管理，并导航到 `Local Users and Groups -> Groups -> docker-users`。右键单击将用户添加到该组。注销并重新登录以使更改生效。
- 如果你需要启用虚拟化，你需要编辑你的BIOS。重新启动计算机，并使用热键（通常是Delete、Esc和/或F#键之一）进入BIOS。查找“Advanced”菜单，并在CPU设置下，将“Virtualization”选项设置为“enabled”。然后保存更改并重新启动你的机器。如果你不熟悉BIOS编辑，你可能需要找专家来帮助你，因为编辑BIOS可能很危险。有关此操作的详细说明超出了本书的范围。

**运行JupyterLab** 运行Docker Desktop。一旦它运行起来，你需要下载并运行我们为工作表提供的Docker *镜像*（*镜像*就像一个预装了所有正确软件包的计算机“快照”）。你只需要执行此步骤一次；下次运行Docker Desktop时，镜像将保留。在Docker Desktop搜索栏中，输入 `ubcdsci/py-dsci-100`，因为这是镜像的名称。你将在列表中看到 `ubcdsci/py-dsci-100` 镜像（图13.1），并在Tag下拉菜单中看到“latest”。在继续之前，我们需要将“latest”更改为正确的镜像版本。要找到正确的标签，请打开工作表仓库中的 `Dockerfile`[^4]，并查找 `FROM ubcdsci/py-dsci-100:` 后跟由数字和字母序列组成的标签。回到

[^3]: https://docs.docker.com/desktop/install/windows-install/
[^4]: https://raw.githubusercontent.com/UBC-DSCI/data-science-a-first-intro-python-worksheets/main/Dockerfile

# 第13章 设置你的计算机

![](img/5b368d32226263d46af1c79e942ab764_430_0.png)

**图13.1** Docker Desktop搜索窗口。确保点击Tag下拉菜单并找到正确的镜像版本，然后再点击Pull按钮进行下载。

Docker Desktop，在“Tag”下拉菜单中，单击该标签以选择正确的镜像版本。然后单击“Pull”按钮下载镜像。

镜像下载完成后，单击Docker Desktop窗口左侧的“Images”按钮（图13.2）。你将在“Local”标签页下看到最近下载的镜像。

要使用该镜像启动一个*容器*，请单击镜像旁边的播放按钮。这将打开运行配置菜单（图13.3）。展开“Optional settings”下拉菜单。在“Host port”文本框中，输入8888。在“Volumes”部分，单击“Host path”框并导航到存储Jupyter工作表的文件夹。在“Container path”文本框中，输入/home/jovyan/work。然后单击“Run”按钮启动容器。

单击“Run”按钮后，你将看到一个终端。终端将在Docker容器启动时打印一些文本。一旦文本停止滚动，在终端中找到以http://127.0.0.1:8888开头的URL（在图13.4中用红框突出显示），并将其粘贴到浏览器中以启动JupyterLab。

完成工作后，请务必通过单击红色垃圾桶符号（在图13.4的右上角）来关闭并移除容器。你

## 13.4. 使用 Docker

![](img/5b368d32226263d46af1c79e942ab764_431_0.png)

图 13.2 Docker Desktop 的镜像标签页。

![](img/5b368d32226263d46af1c79e942ab764_431_1.png)

图 13.3 Docker Desktop 的容器运行配置菜单。

![](img/5b368d32226263d46af1c79e942ab764_432_0.png)

图 13.4 运行 Docker 容器后的终端文本。红框标出了你应该粘贴到浏览器中以打开 JupyterLab 的 URL。

在你执行此操作之前，将无法再次启动容器。更多关于在 Windows 上安装和运行 Docker 的信息，以及故障排除提示，可以在在线 Docker 文档<sup>5</sup>中找到。

### 13.4.2 MacOS

**安装** 要在 MacOS 上安装 Docker，请访问在线 Docker 文档<sup>6</sup>，并下载适合你计算机的 `Docker.dmg` 安装文件。要确定哪个安装程序适合你的机器，你需要知道你的计算机是 Intel 处理器（较旧的机器）还是 Apple 处理器（较新的机器）；Apple 支持页面<sup>7</sup>提供了帮助你确定处理器类型的信息。下载后，双击文件打开安装程序，然后将 Docker 图标拖到 Applications 文件夹。双击 Applications 文件夹中的图标以启动 Docker。在安装窗口中，使用推荐的设置。

**运行 JupyterLab** 运行 Docker Desktop。一旦它运行起来，请按照上面 Windows 部分中关于 *运行 JupyterLab* 的说明进行操作（用户界面相同）。更多关于在 MacOS 上安装和运行 Docker 的信息，以及故障排除提示，可以在在线 Docker 文档<sup>8</sup>中找到。

### 13.4.3 Ubuntu

**安装** 要在 Ubuntu 上安装 Docker，请打开终端并输入以下五个命令。

```
sudo apt update
sudo apt install ca-certificates curl gnupg
curl -fsSL https://get.docker.com -o get-docker.sh
sudo chmod u+x get-docker.sh
sudo sh get-docker.sh
```

**运行 JupyterLab** 首先，在 worksheets 仓库<sup>9</sup>中打开 `Dockerfile`，找到 `FROM ubcdsci/py-dsci-100:` 这一行，其后跟着一个由数字和字母组成的标签。然后在终端中，导航到你想要运行 JupyterLab 的目录，并运行以下命令，将 `TAG` 替换为你之前找到的 `tag`。

```
docker run --rm -v $(pwd):/home/jovyan/work -p 8888:8888 ubcdsci/py-dsci-100:TAG_↵jupyter lab
```

然后，随着 Docker 容器的启动，终端会打印一些文本。一旦文本停止滚动，在你的终端中找到以 `http://127.0.0.1:8888` 开头的 URL（如图 13.5 中红框所示），并将其粘贴到浏览器中以启动 JupyterLab。更多关于在 Ubuntu 上安装和运行 Docker 的信息，以及故障排除提示，可以在在线 Docker 文档<sup>10</sup>中找到。

## 13.5 使用 JupyterLab Desktop

你也可以使用 JupyterLab Desktop<sup>11</sup> 在你的计算机上运行本书附带的 worksheets。JupyterLab Desktop 相对于 Docker 的优势在于它可能更容易安装；Docker 有时可能会遇到一些相当技术性的问题（尤其是在 Windows 计算机上），需要专家进行故障排除。JupyterLab Desktop 的缺点是，你最终可能无法获得所有 worksheets 所需的正确版本的 Python 包，尽管这种可能性（非常）小。另一方面，Docker *保证* worksheets 将完全按预期工作。

在本节中，我们将介绍如何安装 JupyterLab Desktop、Git 和 JupyterLab Git 扩展（用于版本控制，如[第 12 章](https://example.com/chapter12)所述），以及运行本书代码所需的所有 Python 包。

### 13.5.1 Windows

**安装** 首先，我们将安装 Git 用于版本控制。前往 Git 下载页面[^12]并下载 Windows 版本的 Git。下载完成后，运行安装程序并接受所有页面的默认配置。接下来，访问 JupyterLab Desktop 主页的“安装”部分[^13]。下载适用于 Windows 的 `JupyterLab-Setup-Windows.exe` 安装程序文件。双击安装程序运行它，使用默认设置。通过点击桌面上的图标运行 JupyterLab Desktop。

**配置 JupyterLab Desktop** 接下来，在出现的 JupyterLab Desktop 图形界面中（图 13.6），你会在底部看到文本“Python environment not found”。点击“Install using the bundled installer”来设置环境。

接下来，我们需要添加 JupyterLab Git 扩展（以便我们可以直接在 JupyterLab Desktop 中使用版本控制）、IPython 内核（以启用 Python 编程语言）以及各种 Python 软件包。在 JupyterLab Desktop 用户界面中点击“New session...”，

![](img/5b368d32226263d46af1c79e942ab764_435_0.png)

图 13.6 JupyterLab Desktop 图形用户界面。

![](img/5b368d32226263d46af1c79e942ab764_435_1.png)

图 13.7 一个 JupyterLab Desktop 会话，显示了底部的终端选项。

然后滚动到底部，在“Other”标题下点击“Terminal”（图 13.7）。

在此终端中，运行以下命令：

```
pip install --upgrade jupyterlab-git
conda env update --file https://raw.githubusercontent.com/UBC-DSCI/data-science-a-first-intro-python-worksheets/main/environment.yml
```

第二个命令安装了 worksheets 仓库<sup>14</sup>中 `environment.yml` 文件指定的特定 Python 和包版本。我们将始终更新 `environment.yml` 文件中的版本，以确保它们与本书附带的练习 worksheets 兼容。一旦所有软件安装完成，最好在继续进行数据分析之前完全重启 JupyterLab Desktop。这将确保你设置的所有软件和配置都已正确设置并准备就绪。

### 13.5.2 MacOS

**安装** 首先，我们将安装 Git 用于版本控制。打开终端（操作视频<sup>15</sup>）并输入以下命令：

```
xcode-select --install
```

接下来，访问 JupyterLab Desktop 主页的“安装”部分<sup>16</sup>。下载 `JupyterLab-Setup-MacOS-x64.dmg` 或 `JupyterLab-Setup-MacOS-arm64.dmg` 安装程序文件。要确定哪个安装程序适合你的机器，你需要知道你的计算机是 Intel 处理器（较旧的机器）还是 Apple 处理器（较新的机器）；Apple 支持页面<sup>17</sup>提供了帮助你确定处理器类型的信息。下载后，双击文件打开安装程序，然后将 JupyterLab Desktop 图标拖到 Applications 文件夹。双击 Applications 文件夹中的图标以启动 JupyterLab Desktop。

**配置 JupyterLab Desktop** 从现在开始，在 JupyterLab Desktop 运行的情况下，按照 Windows 部分中关于 *配置 JupyterLab Desktop* 的说明来设置环境、安装 JupyterLab Git 扩展以及安装 worksheets 所需的各种 Python 软件包。

### 13.5.3 Ubuntu

**安装** 首先，我们将安装 Git 用于版本控制。打开终端并输入以下命令：

```
sudo apt update
sudo apt install git
```

接下来，访问 JupyterLab Desktop 主页的“安装”部分<sup>18</sup>。下载适用于 Ubuntu/Debian 的 `JupyterLab-Setup-Debian.deb` 安装程序文件。打开一个终端，导航到安装程序文件下载的位置，并运行命令

[^12]: https://git-scm.com/download/win
[^13]: https://github.com/jupyterlab/jupyterlab-desktop#installation
<sup>5</sup> https://docs.docker.com/desktop/install/windows-install/
<sup>6</sup> https://docs.docker.com/desktop/install/mac-install/
<sup>7</sup> https://support.apple.com/en-ca/HT211814
<sup>8</sup> https://docs.docker.com/desktop/install/mac-install/
<sup>9</sup> https://worksheets.python.datasciencebook.ca
<sup>10</sup> https://docs.docker.com/desktop/install/ubuntu/
<sup>11</sup> https://github.com/jupyterlab/jupyterlab-desktop
<sup>14</sup> https://worksheets.python.datasciencebook.ca
<sup>15</sup> https://youtu.be/5AJbWEWwnbY
<sup>16</sup> https://github.com/jupyterlab/jupyterlab-desktop#installation
<sup>17</sup> https://support.apple.com/en-ca/HT211814
<sup>18</sup> https://github.com/jupyterlab/jupyterlab-desktop#installation

sudo dpkg -i JupyterLab-Setup-Debian.deb

使用以下命令运行 JupyterLab Desktop

```
jlab
```

**配置 JupyterLab Desktop** 从现在开始，在 JupyterLab Desktop 运行时，请按照 Windows 部分关于 *配置 JupyterLab Desktop* 的说明来设置环境、安装 JupyterLab Git 扩展，以及安装工作表所需的各种 Python 软件包。

![](img/5b368d32226263d46af1c79e942ab764_438_0.png)

Taylor & Francis
Taylor & Francis Group
http://taylorandfrancis.com

## 参考文献

[GvR01] Nick Coghlan Guido van Rossum, Barry Warsaw. *PEP 8 – Python 代码风格指南*. 2001. URL: [https://peps.python.org/pep-0008/](https://peps.python.org/pep-0008/).

[LP15] Jeffrey Leek and Roger Peng. What is the question? *Science*, 347(6228):1314–1315, 2015.

[PM15] Roger D Peng and Elizabeth Matsui. *The Art of Data Science: A Guide for Anyone Who Works with Data*. Skybrude Consulting, LLC, 2015. URL: [https://bookdown.org/rdpeng/artofdatascience/](https://bookdown.org/rdpeng/artofdatascience/).

[Tim20] Tiffany Timbers. *canlang: Canadian Census language data*. 2020. R package version 0.0.9. URL: [https://ttimbers.github.io/canlang/](https://ttimbers.github.io/canlang/).

[Wal17] Nick Walker. Mapping indigenous languages in Canada. *Canadian Geographic*, 2017. URL: [https://www.canadiangeographic.ca/article/mapping-indigenous-languages-canada](https://www.canadiangeographic.ca/article/mapping-indigenous-languages-canada) (visited on 2021-05-27).

[Wil18] Kory Wilson. *Pulling Together: Foundations Guide*. BCcampus, 2018. URL: [https://opentextbc.ca/indigenizationfoundations/](https://opentextbc.ca/indigenizationfoundations/) (visited on 2021-05-27).

[StatisticsCanada16a] Statistics Canada. Population census. 2016. URL: [https://www12.statcan.gc.ca/census-recensement/2016/dp-pd/index-eng.cfm](https://www12.statcan.gc.ca/census-recensement/2016/dp-pd/index-eng.cfm).

[StatisticsCanada16b] Statistics Canada. The Aboriginal languages of First Nations people, Métis and Inuit. 2016. URL: [https://www12.statcan.gc.ca/census-recensement/2016/as-sa/98-200-x/2016022/98-200-x2016022-eng.cfn](https://www12.statcan.gc.ca/census-recensement/2016/as-sa/98-200-x/2016022/98-200-x2016022-eng.cfn).

[StatisticsCanada18] Statistics Canada. The evolution of language populations in Canada, by mother tongue, from 1901 to 2016. 2018. URL: [https://www150.statcan.gc.ca/n1/pub/11-630-x/11-630-x2018001-eng.htm](https://www150.statcan.gc.ca/n1/pub/11-630-x/11-630-x2018001-eng.htm) (visited on 2021-05-27).

[ThePDTeam20] The Pandas Development Team. *pandas-dev/pandas: Pandas*. February 2020. URL: [https://doi.org/10.5281/zenodo.3509134](https://doi.org/10.5281/zenodo.3509134), doi:[10.5281/zenodo.3509134](https://doi.org/10.5281/zenodo.3509134)<sup>19</sup>.

[TruthaRCoCanada12] Truth and Reconciliation Commission of Canada. *They Came for the Children: Canada, Aboriginal Peoples, and the Residential Schools*. Public Works & Government Services Canada, 2012.

[TruthaRCoCanada15] Truth and Reconciliation Commission of Canada. Calls to Action. 2015. URL: [https://www2.gov.bc.ca/assets/gov/british-columbians-our-governments/indigenous-people/aboriginal-peoples-documents/calls_to_action_english2.pdf](https://www2.gov.bc.ca/assets/gov/british-columbians-our-governments/indigenous-people/aboriginal-peoples-documents/calls_to_action_english2.pdf).

[WesMcKinney10] Wes McKinney. Data Structures for Statistical Computing in Python. In Stéfan van der Walt and Jarrod Millman, editors, *Proceedings of the 9th Python in Science Conference*, 56 – 61. 2010. doi:[10.25080/Majora-92bf1922-00a](https://doi.org/10.25080/Majora-92bf1922-00a)<sup>20</sup>.

[McK12] Wes McKinney. *Python for data analysis: Data wrangling with Pandas, NumPy, and IPython.* " O'Reilly Media, Inc.", 2012.

[RThePSFoundation23] Kenneth Reitz and The Python Software Foundation. Requests: http for humans. *URL: [https://requests.readthedocs.io/en/latest/](https://requests.readthedocs.io/en/latest/)*, Accessed Online: 2023.

[Ric07] Leonard Richardson. Beautiful soup documentation. *April*, 2007.

[NASAESACSA+23] NASA, ESA, CSA, STScI, K. Pontoppidan (STScI), and A. Pagan (STScI). Rho ophiuchi cloud complex. *URL: [https://esawebb.org/images/weic2316a/](https://esawebb.org/images/weic2316a/)*, Accessed Online: 2023.

[RealTSProject21] Real Time Statistics Project. Internet live stats: google search statistics. 2021. URL: [https://www.internetlivestats.com/google-search-statistics/](https://www.internetlivestats.com/google-search-statistics/).

[McK12] Wes McKinney. *Python for data analysis: Data wrangling with Pandas, NumPy, and IPython.* " O'Reilly Media, Inc.", 2012.

[Wic14] Hadley Wickham. Tidy data. *Journal of Statistical Software*, 59(10):1–23, 2014.

[Dee05] Sameer Deeb. The molecular basis of variation in human color vision. *Clinical Genetics*, 67:369–377, 2005.

<sup>19</sup>[https://doi.org/10.5281/zenodo.3509134](https://doi.org/10.5281/zenodo.3509134)
<sup>20</sup>[https://doi.org/10.25080/Majora-92bf1922-00a](https://doi.org/10.25080/Majora-92bf1922-00a)

[Har91] Wolfgang Hardle. *Smoothing Techniques with Implementation in S*. Springer, New York, 1991.

[McK12] Wes McKinney. *Python for data analysis: Data wrangling with Pandas, NumPy, and IPython.* " O'Reilly Media, Inc.", 2012.

[McN77] Donald R. McNeil. *Interactive Data Analysis: A Practical Primer*. Wiley, 1977.

[Mic82] Albert Michelson. Experimental determination of the velocity of light made at the United States Naval Academy, Annapolis. *Astronomic Papers*, 1:135–8, 1882.

[TK20] Pieter Tans and Ralph Keeling. Trends in atmospheric carbon dioxide. 2020. URL: [https://gml.noaa.gov/ccgg/trends/data.html](https://gml.noaa.gov/ccgg/trends/data.html) (visited on 2020-07-04).

[Tim20] Tiffany Timbers. *canlang: Canadian Census language data*. 2020. R package version 0.0.9. URL: [https://ttimbers.github.io/canlang/](https://ttimbers.github.io/canlang/).

[VGH+18] Jacob VanderPlas, Brian Granger, Jeffrey Heer, Dominik Moritz, Kanit Wongsuphasawat, Arvind Satyanarayan, Eitan Lees, Ilia Timofeev, Ben Welsh, and Scott Sievert. Altair: interactive statistical visualizations for python. *Journal of Open Source Software*, 3(32):1057, 2018. URL: [https://doi.org/10.21105/joss.01057](https://doi.org/10.21105/joss.01057), doi:[10.21105/joss.01057](https://doi.org/10.21105/joss.01057)²¹.

[Wil19] Claus Wilke. *Fundamentals of Data Visualization*. O'Reilly Media, 2019. URL: [https://clauswilke.com/dataviz/](https://clauswilke.com/dataviz/).

[BLB+13] Lars Buitinck, Gilles Louppe, Mathieu Blondel, Fabian Pedregosa, Andreas Mueller, Olivier Grisel, Vlad Niculae, Peter Prettenhofer, Alexandre Gramfort, Jaques Grobler, Robert Layton, Jake VanderPlas, Arnaud Joly, Brian Holt, and Gaël Varoquaux. API design for machine learning software: experiences from the scikit-learn project. In *ECML PKDD Workshop: Languages for Data Mining and Machine Learning*, 108–122. 2013.

[CH67] Thomas Cover and Peter Hart. Nearest neighbor pattern classification. *IEEE Transactions on Information Theory*, 13(1):21–27, 1967.

[FH51] Evelyn Fix and Joseph Hodges. Discriminatory analysis. nonparametric discrimination: consistency properties. Technical Report, USAF School of Aviation Medicine, Randolph Field, Texas, 1951.

²¹[https://doi.org/10.21105/joss.01057](https://doi.org/10.21105/joss.01057)

[SWM93] William Nick Street, William Wolberg, and Olvi Mangasarian. Nuclear feature extraction for breast tumor diagnosis. In *International Symposium on Electronic Imaging: Science and Technology*. 1993.

[StanfordHCare21] Stanford Health Care. What is cancer? 2021. URL: [https://stanfordhealthcare.org/medical-conditions/cancer/cancer.html](https://stanfordhealthcare.org/medical-conditions/cancer/cancer.html).

[BKM67] Evelyn Martin Lansdowne Beale, Maurice George Kendall, and David Mann. The discarding of variables in multivariate analysis. *Biometrika*, 54(3-4):357–366, 1967.

[DS66] Norman Draper and Harry Smith. *Applied Regression Analysis*. Wiley, 1966.

[Efo66] M. Eforymson. Stepwise regression—a backward and forward look. In *Eastern Regional Meetings of the Institute of Mathematical Statistics*. 1966.

[HL67] Ronald Hocking and R. N. Leslie. Selection of the best subset in regression analysis. *Technometrics*, 9(4):531–540, 1967.

[JWHT13] Gareth James, Daniela Witten, Trevor Hastie, and Robert Tibshirani. *An Introduction to Statistical Learning*. Springer, 1st edition, 2013. URL: [https://www.statlearning.com/](https://www.statlearning.com/).

[McK12] Wes McKinney. *Python for data analysis: Data wrangling with Pandas, NumPy, and IPython.* " O'Reilly Media, Inc.", 2012.

[SWM93] William Nick Street, William Wolberg, and Olvi Mangasarian. Nuclear feature extraction for breast tumor diagnosis. In *International Symposium on Electronic Imaging: Science and Technology*. 1993.

[CH67] Thomas Cover and Peter Hart. Nearest neighbor pattern classification. *IEEE Transactions on Information Theory*, 13(1):21–27, 1967.

[FH51] Evelyn Fix and Joseph Hodges. Discriminatory analysis. nonparametric discrimination: consistency properties. Technical Report, USAF School of Aviation Medicine, Randolph Field, Texas, 1951.

[JWHT13] Gareth James, Daniela Witten, Trevor Hastie, and Robert Tibshirani. *An Introduction to Statistical Learning*. Springer, 1st edition, 2013. URL: [https://www.statlearning.com/](https://www.statlearning.com/).

[GWF14] Kristen Gorman, Tony Williams, and William Fraser. Ecological sexual dimorphism and environmental variability within a community of Antarctic penguins (genus pygoscelis). *PLoS ONE*, 2014.

## 索引

!=, *参见* 逻辑运算符
., *参见* 链式调用, *参见* 路径
..., *参见* 路径
:, *参见* 列范围
<, *参见* 逻辑运算符
<=, *参见* 逻辑运算符
=, *参见* 赋值符号
==, *参见* 逻辑运算符
>, *参见* 逻辑运算符
>=, *参见* 逻辑运算符
#, *参见* 注释
&, *参见* 逻辑运算符
__doc__, *参见* 文档
|, *参见* 逻辑运算符
[], *参见* DataFrame

准确率, 212
评估, 225
添加列, 18
Airbnb, 320
altair, 22, 132, 300
+, 161
:N, 164, 312
alt.Legend, 151
alt.Scale, 137
alt.Tooltip, 152
alt.X, 23, 136, 165
alt.Y, 23, 136, 165
configure_axis, 136, 165
计数, 159
编码通道, 22, 134
分面, 165
图形标记, 134
直方图, 159
图层, 161
对数缩放, 145
mark_bar, 22, 156, 328
mark_circle, 143, 255, 300
mark_line, 135
mark_point, 134
mark_rule, 161
maxbins, 167
多行标签, 143
排序, 25, 158
刻度计数, 146
刻度格式化, 146
标题, 23
API, 55, 65
端点, 67
HTTP, 67
查询参数, 67
令牌, 65
应用程序编程接口, *参见* API
参数, 7
赋值, 118
赋值符号, 9
可审计的, i

平衡, 200
BeautifulSoup, 62
位图, *参见* 光栅图形
布尔值, *参见* 数据类型
自助法, 334
分布, 334
Python中的实现, 339
乳腺癌, 179, 211

加拿大语言, 2, 82, 141
canlang数据, 37
层叠样式表, *参见* CSS
分类变量, 178, 254
因果问题
    定义, 4
居中, 194
链式调用, 20
类, 178
分类, 178, 240, 296
    二元分类, 178
    与回归的比较, 253
    多数类, 225
    概述, 5
聚类, 296
    概述, 5
色盲模拟器, 151
调色板, 151
列赋值, 118
列范围, 85, 105
逗号分隔值, *参见 csv*
注释, 27
编译, *参见 ibis*
连接, 200
置信区间, 334, 344
混淆矩阵, 212
容器, 408
计数, *参见 ibis*, *参见 altair*
Craiglist, 57
交叉验证, 228, 240, 260
    cross_validate, 228
    折, 230
    GridSearchCV, 232
交叉表, 224, 239
CSS, 56
    选择器, 57
csv, 6, 36
数据框, *参见 DataFrame*
    定义, 74, 77
    概述, 6
数据科学
    定义, i
    最佳实践, 3
数据结构
    字典 (dict), 78
    列表, 78
    集合, 78
    元组, 78
数据类型
    布尔值 (bool), 76
    浮点数 (float), 76
    整数 (int), 76
    空值类型 (none), 76
    字符串 (str), 76
数据库, 47, *参见 ibis*
    连接, 48
    筛选行, 50
    排序, 54
    PostgreSQL, 53
    使用原因, 54
    选择列, 51
    SQLite, 47
    表, 48
DataFrame, 74
    [], 11, 12, 14, 96, 118, 147, 321, 346
    abs, 257
    agg, 229
    apply, 117
    astype, 117
    列赋值, 147
    groupby, 111, 182, 323, 342
    head, 16
    iloc[], 105
    info, 90, 181, 221
    loc[], 11, 14, 102, 117, 145
    melt, 82
    merge, 123, 124
    nlargest, 157
    nsmallest, 157, 257
    pivot, 86
    quantile, 346
    rename, 42, 342
    reset_index, 90, 323, 342
    sample, 201, 257, 321, 322, 327
    sample (bootstrap), 339
    sort_values, 16
    tail, 52
    to_csv, 55
    value_counts, 115, 321, 322
日期和时间, 134
分隔符, *参见* 分隔符
描述性问题
    定义, 4
字典, *参见* 数据结构
距离
    K-均值, 301
    K-近邻, 187
    多于两个变量, 189
分布, 130, 159
Docker, 408
    镜像, 409
    安装, 409
    标签, 409
文档, 28
肘部法则, 300, 307
转义字符, 40
估计
    概述, 5
Excel电子表格, 45
    读取, 46
探索性问题
    定义, 4
外推, 284
假阴性, 213
假阳性, 213
特征, *参见* 预测变量
特征工程, *参见* 预测变量设计
筛选行, 12
拟合, *参见* scikit-learn
浮点数, *参见* 数据类型
函数, 7
git, 365
    add, 369, 387
    clone, 373, 383
    commit, 368, 369, 388
    安装, 414
    Jupyter扩展, 382
    合并冲突, 400
    pull, 372, 396
    push, 371, 390
GitHub, 365, 373
    添加文件, 379
    协作者访问权限, 393
    提交, 375
    问题, 402
    钢笔工具, 375
    个人访问令牌, 382
机器学习的黄金法则, 211
哈希, 369
帮助, *参见* 文档
HTML, 56
    选择器, 57
    标签, 58
超文本标记语言, *参见* HTML
ibis, *参见* 数据库
    [], 50, 54
    compile, 49
    connect, 48, 53
    count, 49
    execute, 49
    head, 50, 54
    list_tables, 48, 53
    order_by, 54
    postgres, 53
    sqlite, 48
    table, 48, 54
不平衡, 200
导入, 8
推断, 318
推断性问题
    定义, 4
整数, *参见* 数据类型
整数, 163
区间, *参见* 置信区间
无关预测变量, 242
isin, *参见* 逻辑运算符
岛屿陆地, 154
JavaScript对象表示法, *参见* JSON
JSON, 68
Jupyter notebook, 350
    最佳实践, 357
    单元格执行, 351
    代码单元格, 351
    导出, 362
    内核, 354
    Markdown单元格, 354
JupyterHub, 350
JupyterLab Desktop, 414
K-均值, 296, 300, 307
    算法, 303
    重启, 305
    标准化, 310
    终止, 304
K-近邻, 178, 256
    分类, 184, 240
    多元回归, 270
    回归, 256
内核, 354
    中断, 354
    重启, 354
KMeans, *参见* scikit-learn
    inertia_, 311, 312
    labels_, 311
    n_clusters, 310
    n_init, 314
直线, *参见* 直线
列表推导式, 313
加载, *参见* 读取
位置, *参见* 路径
loc[], *参见* DataFrame
对数尺度, 145
逻辑运算符
    与 (&), 98
    包含 (isin), 99
    等价 (==), 12, 97
    大于 (> 和 >=), 101
    不等价 (!=), 98
    小于 (< 和 <=), 101
    或 (|), 99
逻辑语句, 12, *参见* 逻辑运算符, 96
    查询, 101
make_column_transformer, *参见* scikit-learn
make_pipeline, *参见* scikit-learn
markdown, 354, 379
莫纳罗亚火山, 133, 171
mean_squared_error, *参见* scikit-learn
机制性问题
    定义, 4
迈克尔逊光速, 159, 172
微软Excel, *参见* Excel电子表格
缺失数据, 109, 203
    dropna, 205
    均值插补, 205
修改列, 18
多行表达式, 19
多重共线性, 289
多元线性方程, *参见* 平面方程
NaN, *参见* 缺失数据
NASA, 65
负标签, 213
名义变量, 164
NoneType, *参见* 数据类型
nsmallest, 187
数值变量, 254
对象, 10
    命名约定, 10
观测值, 6, 74
老忠实泉, 139
异常值, 287
过拟合

## 索引

分类，237
回归，265
过度绘图，136
过采样，201
包，8
帕尔默企鹅，297
pandas，8，37，42
参数，226
ParserError，39
路径
    绝对路径，33
    当前路径，34
    本地路径，33
    上一级路径，34
    相对路径，33
    远程路径，33
PDF，174
百分位数，346
Pipeline，*参见* scikit-learn
平面方程，286
绘图，*参见* 可视化
    坐标轴标签，23
    标签，23
总体，318
    分布，327
    参数，318，327
可移植文档格式，*参见* PDF
正标签，213
精确率，214
    评估，225
预测，*参见* scikit-learn
预测准确率，*参见* 准确率
预测性问题，178，253
    定义，4
预测器设计，291
预测器选择，*参见* 变量选择
问题
    分类，179
    数据分析，4
    回归，254，276
可视化，129，133，139，141，154，159
随机，215
随机种子，*参见* 种子
RandomState，*参见* 种子，217
栅格图形，172
    文件类型，173
读取函数
    header 参数，41
    names 参数，43
    read_csv，7，36，179，297
    read_excel，46
    read_html，64
    sep 参数，40
    skiprows 参数，39
读取
    定义，32
    分隔符，36，41
召回率，214
    评估，225
回归，296
    方法比较，282
    与分类的比较，253
    线性，275
    逻辑，276
    多元线性，284
    多元线性方程，284
    概述，5
关系
    线性，148
    负相关，148
    无，148
    非线性，148
    正相关，148
    强，148
    弱，148
仓库，*参见* 版本控制，368
    本地，368
    私有，374
    公共，374
    远程，368，373
可复现，i，215，350
请求，62，65
    get，68
    json，68
响应变量，253
RMSPE，260，278，281，287
    与 RMSE 的比较，261
均方根预测误差，*参见* RMSPE
萨克拉门托房地产，254，270，276，284
样本，215，318
    估计，318
抽样分布，322，329
    与自助法分布的比较，343
    与总体分布的比较，330
    样本量的影响，332
    形状，325，329
缩放，194
scikit-learn，191，218，262，280
    cross_validate，228
    fit，193，196，206，280，311
    GridSearchCV，232，262
    KMeans，307，310
    KNeighborsClassifier，192
    make_column_selector，196
    make_column_transformer，195，196，222，262
    make_pipeline，206，231，262，311
    response，193
    score，223，239
    SimpleImputer，205
    StandardScaler，196，222，310
    train_test_split，220
    transform，196
种子，215
    numpy.random.seed，215，254，280，297，321
选择列，11，14
sem，*参见* 标准误差
半监督，296
分隔符，91，360
Series，75
    astype，117
    max，108
    mean，108，342
    median，108
    min，108
    replace，181
    size，182
    std，108
    str.contains，105
    str.split，91
    str.startswith，106
    sum，108
    unique，181
    value_counts，182，221
SettingWithCopyWarning，122
洗牌，220
暂存区，*参见* git，369
标准误差，229
标准化，281
    K-means，310
    K-近邻，194
StandardScaler，*参见* scikit-learn
统计推断，*参见* 推断
str，49，*参见* 数据类型
直线
    距离，187
    方程，276
分层，220
字符串，9，12
汇总
    概述，5
汇总，106
汇总统计量，108
有监督，296
    条形图，22，130
    解释，171
    直方图，130
    折线图，130
    概述，5
    散点图，130，183，218，255
制表符分隔值，*参见* tsv
表格，48
表格数据，6
测试集，211，260
整洁数据
    论据，80
    定义，80
to_list，215
训练集，178，211，260
真负例，213
真正例，213
tsv，40
调优参数，*参见* 参数
类型，77
网络抓取，56，57
    许可，59
    维基百科，61
簇内平方距离和，*参见* WSSD
工作目录，368
写入函数
    to_csv，55
WSSD，301，*参见* KMeans
    总计，303，312
xlsx，*参见* Excel 电子表格
欠拟合
    分类，236
    回归，267，283
无监督，296
URL，36
    从中读取，44
验证集，227
值，74
变量，6，74
变量选择
    最优子集，245
    肘部法则，249
    向前选择，246
    实现，247
矢量图形，172
    文件类型，173
版本控制，367
    仓库托管，367
    系统，367
可视化，*参见* altair，22