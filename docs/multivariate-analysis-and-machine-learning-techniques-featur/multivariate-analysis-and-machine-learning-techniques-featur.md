

# 多元分析与机器学习技术：数据科学中的特征分析


# 第一章
引言与概述

## 学习目标

-   了解数据分析的历史与发展。
-   学习数据分析的基本概念。
-   概述用于分析的数据建模。
-   熟悉分析领域的就业机会。
-   熟悉本书的内容和使用方法。
-   熟悉本书中使用的数据集的特性和访问方式。
-   了解 Python、机器学习及相关库的软件安装过程。

## 概述

从2011年开始的十年通常被称为第四次工业革命或工业4.0时代。我们正见证着由技术快速发展驱动的、前所未有的颠覆性创新——这得益于互联互通和大数据分析的巨大进步——它正在影响着商业和日常社会生活。

在本章中，我们首先对数据分析的世界进行全面而正式的介绍，讨论以下主题：数据分析的历史与发展、基本理论概念、数据建模，以及对就业机会的一瞥。随后，我们将快速浏览本书各章内容。

**补充信息** 在线版本包含补充材料，可访问 [https://doi.org/10.1007/978-981-99-0353-5_1](https://doi.org/10.1007/978-981-99-0353-5_1)。

接下来，您将找到对本书所用数据集的简要描述——数据特征、样本数据以及访问数据集的代码片段。本书旨在通过解决众多数据分析问题，为应用统计、计算和机器学习技术提供应用导向。因此，关于所用数据集的部分预计会不时地为所有读者提供便利。最后，将介绍安装 Python、TensorFlow、Keras 及其他相关软件包的指南。请读者通过自学熟悉当前趋势。为此提供了一组练习。建议将这些练习作为小组项目来完成。

## 定义

**大数据：** 大数据的特点是数据量、速度（例如，流数据）、多样性（音频、视频和文本等多种格式）以及真实性（如社交网络中出现的舆论所体现的模糊性）等因素的融合。这些属性对传统的数据处理能力提出了挑战。

**商业分析：** 商业分析指的是旨在为管理者提供对其业务运营更深入洞察的工具和技术（指标和模型），从而促进更好的基于事实的决策。商业分析一词于2007年提出，是数据分析的一个子集。

**商业智能 (BI)：** 商业智能 (BI) 在20世纪90年代受到商业高管的重视，成为有效商业决策的指导原则。BI 包括在线分析处理 (OLAP) 和数据挖掘。

**数据分析：** 数据分析涵盖了从数据收集、转换、存储、管理、提取、分析、模型构建到可视化的整个流程范围。它是一个跨学科领域，涉及运筹学、统计学、数据科学和各种商业领域。

**数据挖掘：** 数据挖掘涉及识别使用传统技术不易察觉的数据模式和趋势。

**数据模型（用于分析）：** 数据模型可根据目标分为三类——描述性、预测性和规范性。这些模型使用统计、计算和机器学习技术来表示现实世界。

**数据可视化：** 在数据可视化中，用户经历一个三步过程：获取数据概览、识别有趣的模式，以及深入到最后的细节。用于数据探索的可视化技术包括三个组成部分——待可视化的数据、可视化技术和交互技术。

**数据仓库：** 数据仓库是从多个异构来源（如运营/事务处理系统、ERP、CRM、供应链以及市场价格等外部馈送）收集的数据的历史存储库。数据在单一站点的关系数据库管理系统 (RDBMS) 模式中组织，以支持管理决策。数据仓库处理涉及提取、转换、加载 (ETL) 过程、在线分析处理 (OLAP) 和数据挖掘。

**数据流处理：** 数据流处理涉及使用专门的算法对快速到达的大型数据集进行计算，需要立即处理而不依赖于数据存储。例如卫星图像和来自传感器的数据。

**深度学习：** 深度学习专注于构建大型复杂的神经网络。

**机器学习：** 在机器学习中，随机选择数据样本的一个子集，称为“训练集”，来训练算法。剩余的数据用于测试模型。这种测试-训练组合被迭代重复，以开发出准确的模型。

## 1.1 数据分析的世界

在学术界和工业界，数据科学和数据分析这两个术语可以互换使用。然而，数据科学可以被定义为研究描述数据及其相互关系的科学原理的学科。数据工程师构建数据模型，而分析师则从商业角度充分利用数据以实现商业目标。简单来说，数据科学主要处理理论概念，而数据分析处理实际应用。本书采用应用导向的方法，先介绍一个主题的理论基础，然后介绍实际的编程应用。

本节讨论数据分析的历史与发展、数据分析中使用的基本概念和术语、用于分析的数据建模，以及分析专业人士的就业机会。

### 1.1.1 历史与发展

让我先介绍一下前沿的生成式人工智能技术及其应用之一——“ChatGPT”！我直接向 ChatGPT 本身寻求了介绍。答案如下所示。

“生成式人工智能是人工智能领域的一个卓越分支，它正在彻底改变我们与机器互动以及使用机器创造内容的方式。其核心在于，生成式人工智能指的是计算机系统在没有明确人类输入的情况下，生成具有创造性和上下文相关性内容（如文本、图像甚至音乐）的能力。这些系统能够理解模式、上下文和风格，并生成符合所需标准的内容。

生成式人工智能最著名的例子之一是 OpenAI 创建的 ChatGPT。ChatGPT 是一个基于 GPT-3.5 架构的尖端语言模型。它擅长理解和生成类人文本，使其在自然语言理解、内容创作、聊天机器人和虚拟助手等各种应用中表现出色。通过利用海量数据和复杂的算法，ChatGPT 能够进行有意义且上下文相关的对话，协助信息检索，并生成连贯且上下文适当的文本，使其成为人工智能和人机交互领域的一个强大工具”（OpenAI 2023）。

如您所知，当今世界正见证着数据科学及其旗舰人工智能 (AI) 的快速发展。然而，有趣的是，数据分析的学术项目直到2010年才开始出现（Gorman 和 Klimberg 2014）。“到2015年，仅在美国就有235万个职位被归类为数据科学与分析”（Sundararajan 2021），并且需求以15%的复合年增长率稳步增长（Markow 等人 2017）。让我们简要概述一下分析领域引人入胜的历史。

随着20世纪80年代初基于微处理器的计算系统的引入和硬件的进步，**数据仓库** (DWH) 系统在该年代后期出现。结构化的历史数据从不同的系统中收集、转换并加载到 DWH 中，用于在线分析处理 (OLAP) 和管理报告（Han 和 Kamber 2014）。OLAP 操作，如上卷、下钻、切片、切块和透视，使得从不同角度检查数据成为可能。例如，一份报告可以展示一家零售公司某产品按地区、商店和季度划分的季度销售业绩。数据仓库提供查询、定期和临时报告以及展示业务健康状况的仪表板功能。

在20世纪90年代，**商业智能** (BI) 作为有效商业决策的指导原则，在高管中获得了关注。BI 包括 OLAP 和数据挖掘。“数据挖掘是从海量数据中提取有趣的（即非平凡的、隐含的、先前未知的且潜在有用的）模式或知识。它也被称为数据库知识发现 (KDD)、知识提取、数据分析、模式分析、数据考古学和数据挖掘等”（Sundararajan 2021；Han 和 Kamber 2014）。图1.1展示了数据分析的示意图。

20世纪90年代末，商业模式发生了重大颠覆，从实体转向在线，从本地孤岛转向全球，这得益于万维网和互联网连接的出现，弥合了地理和文化之间的差距。到2000年代中期，数字移动性、社交媒体和云计算标志着大数据时代的开始（Asamoah 等人 2017；Henry 和 Venkatraman 2015）。

值得注意的是，大数据缺乏精确的定义；相反，它的特点是数据量、速度（例如，流数据）、多样性（音频、视频和文本等多种格式）以及真实性（如社交网络中出现的舆论所体现的模糊性）等因素的组合（Onofrei 等人 2004）。这些特性对传统数据处理的能力提出了挑战。计算技术——互联网、网络、社交、移动、云计算和物联网 (IoT)——与现有信息系统的融合，

## 1.1.2 数据分析——基本概念与术语

开源技术和商用硬件的普及，导致数据呈指数级增长，每18个月翻一番。1986年，全球拥有0.4泽字节（ZB）的最优压缩信息，到2007年增长至1.9 ZB（Sundararajan 2021）。根据国际数据公司的保守估计，全球数据总量在2018年底达到33泽字节，预计到2025年将超过175泽字节。图1.1展示了信息系统以及“商业数据分析”学术项目的历史与演进（Sundararajan 2021）。

自20世纪70年代起，统计学和运营管理领域的学术项目就已存在。信息系统领域的学术项目则出现在20世纪80年代（Gorman and Klimberg 2014）。数据仓库、数据挖掘和商业智能课程在21世纪初被引入（Schoenherr and Speier-Pero 2015），而商业分析课程则在2010年代开始普及。尽管分析领域的学术项目已经出现，但它们仍在不断发展以满足行业需求，提供学士（BA、BS）、硕士（MS、MBA）和博士等学位。

**数据分析**涵盖了从数据收集、转换、存储、管理、提取、分析、模型构建到可视化的所有流程（见图1.2）。如前文所述，数据分析是一个跨学科领域，涵盖了运筹学、统计学、数据科学和商业领域等广泛的学术范畴。

分析的核心是**数据挖掘**，它提供了用于建模和分析数据的工具与技术。根据目标，数据模型可分为三类：描述性、预测性和规范性。这些模型运用统计、计算和机器学习技术来描绘现实世界（Sundararajan 2021; Leskovec et al. 2020）。

**商业分析**是数据分析的一个子集，该术语于2007年创造。商业分析可定义为一套帮助管理者更深入地理解其业务运营并做出更好、基于事实的决策的工具和技术（指标与模型）（Sorger 2013）。商业分析学科侧重于解决商业问题的能力，而非底层的统计细节、算法或数据库技术。所涉及的领域各不相同；可以是任何商业领域，但以下领域提供了相对较高的就业机会——市场营销（Liu and Levin 2018）、金融服务、医疗保健（Kamble et al. 2019）、零售、保险、供应链、电信和人力资源——其排序基于美国各大招聘网站上的职位发布数量。

**数据仓库**是一个历史数据存储库，汇集了来自多个异构数据源的数据，例如运营/事务处理系统、ERP、CRM、供应链以及市场价格等外部数据馈送。数据以关系数据库管理系统（RDBMS）模式组织在单一站点，以支持管理决策。数据仓库流程包括ETL处理、在线分析处理（OLAP）和数据挖掘。输入数据经过ETL流程：提取、转换和加载。数据通过处理缺失值、噪声、异常值和不一致性进行清洗。多种格式和度量的数据被整合成一个连贯的存储。数据量通过数据缩减技术得以减少。数据通过数据转换技术进行离散化、汇总和标准化。处理后的数据被规范化并加载到数据仓库中。OLAP支持多维数据分析和决策，使用诸如上卷、下钻、切片、切块、旋转、钻取和穿透钻取等工具，根据需要提供日益精细的信息粒度。

**数据流处理**需要专门的算法来处理快速到达的大量数据，以便能够立即处理，而无需依赖数据存储——例如卫星图像、传感器数据、互联网流量和网络搜索。实现这一点需要使用高计算能力、内存、数据存储和并行化的先进算法。

统计学家是最早使用“**数据挖掘**”一词的人。传统上，数据挖掘被定义为识别数据中不易察觉的模式和趋势。统计技术包括特征化、关联、回归、分类和聚类。章节“概率与统计导论”讨论了使用描述性和推断性统计进行数据特征化。“关联”主题在“计算技术”章节中有专门论述。回归、分类和聚类的主题则在单独的章节中讨论。

在**数据可视化**中，用户通常遵循一个三步流程：获取数据概览、识别有趣的模式、下钻最终细节。见图1.3。用于数据探索的可视化技术涉及三个组成部分——待可视化的数据、可视化技术和交互技术（Berthold et al. 2007）。可视化数据可以在空间上呈现为一维/二维/多维结构。或者，数据可能具有树、图或文本的结构。可视化技术可能包括堆叠、密集像素、图标和几何变换。用户可以通过多种方式与显示进行交互，例如投影、过滤、缩放、扭曲以及链接与刷取。

R和Python通过不断增长且功能强大的免费软件库提供了出色的编程技术。同时，备受追捧的专业工具（例如用于数据可视化的Tableau）也需付费使用。常见的统计可视化技术包括直方图、箱线图、条形图、密度图、散点图和多维图。然而，通过应用由技术支持的视听技术或其他感官刺激，可以增强对有形世界的感知。这种方法通常被称为增强现实。相比之下，虚拟现实创建了一个计算机生成的模拟环境，将用户沉浸在虚拟空间中。

众所周知，使用语言描述、图片或3D模型来表达现实世界是惯例。在数据科学中，“数据模型”一词通常指使用数学模型来描绘现实世界现象。根据目标，这些模型可分为三类：描述性、预测性和规范性。描述性模型对现象进行特征化。预测模型有助于根据给定输入确定可能的结果。规范模型有助于在给定约束下确定最佳行动方案，以优化目标。

数据模型也可以根据所采用的技术进行分类——统计、计算或机器学习。统计学家将数据模型视为统计模型的构建——即可见数据所属的潜在分布的参数。当数据不符合高斯分布或其他明确定义的统计分布时，我们需要计算方法来建模数据。例子包括谷歌PageRank、购物篮分析、产品推荐和社交网络分析。例如，在亚马逊和Netflix使用的产品推荐系统中，会分析用户在少数选定特征上的偏好相似性。

机器学习应用于推荐系统、图像处理、语音识别、指纹识别和医疗诊断。机器学习方法大致分为监督学习、无监督学习和强化学习。例如，让我们考虑监督机器学习。该方法随机选择一个名为“训练数据集”的数据样本子集来训练算法，如贝叶斯网络、支持向量机、决策树和隐马尔可夫模型。其余数据用于测试模型。测试-训练组合被迭代重复以开发精确的模型。其他机器学习方法也依赖于从数据中学习潜在模式以及训练/测试方法的原则。然而，细节有所不同——请参阅第11章以获得更好的理解。

深度学习（DL）技术代表了过去十年机器学习领域的最新进展，使人工智能重焕生机。这种复兴归功于高计算能力的广泛可用性，包括GPU、CPU、内存和并行处理算法。DL专注于构建广泛而复杂的神经网络，采用诸如卷积神经网络、循环神经网络、堆叠自编码器、深度玻尔兹曼机、深度信念网络等。尽管深度学习方法在大规模数据集上表现出色，但由此产生的模型有时在可解释性方面会带来挑战。

## 1.1.3 就业机会

分析领域的职位概况大致可分为数据系统开发人员、数据科学家、数据分析师、职能分析师和数据驱动决策者，每种角色都需要不同的技能组合（Sundararajan 2021；Markow et al. 2017）。职能分析师和数据驱动决策者需要特定领域的知识以及对分析技能的理解，这对于组织消费和解读数据至关重要。

需求增长最快的颠覆性技能包括大数据、Hadoop、R、数据可视化和机器学习。Spark框架在存储和处理大数据方面比Hadoop框架快数倍。内置的机器学习框架与大数据平台相关联——例如，适用于Hadoop和Spark的Spark ML。R拥有一套出色的内置统计工具，而Python领域正在迅速追赶。Python及相关框架，如Scikit Learn、Tensorflow、Keras和PyTorch，为开发机器学习和人工神经网络模型提供了卓越的环境。

上述大多数软件栈属于FOSS（自由和开源软件），可免费使用。也有一些商业系统（数据库和软件工具）需要付费或以免费增值模式提供。它们在行业中被广泛使用，例如Tableau数据可视化工具、用于网络数据分析的Google Analytics，以及用于统计和数据可视化的SAS等。一些传统的需求技能包括ETL（数据仓库工具）、数据管理、SQL和业务数据分析（财务分析、营销分析、医疗保健、电信）。

## 1.2 如何使用本书

本书为运用统计和计算技术解决数据分析问题提供了应用导向。本书将对数据分析、计算机科学、计算机应用、统计学、商业分析、生物科学和医疗保健领域的学生有所帮助。实践方法设想通过100多个教程和练习进行循序渐进的学习。此外，每章都提供了一组描述性问题。部分章节末尾附有案例研究。

以下是给那些需要更熟悉Python编程的人的说明。你可能需要安装一个IDE，即帮助你开发和测试程序的工具集。你可以使用流行的IDE，如Spyder、PyCharm、Jupyter Notebook等。IDE可以单独安装在你的本地系统上，也可以在“anaconda”包下安装。Google Colab提供了基于互联网的Jupyter Notebook模拟环境。如果你更喜欢使用Google Colab，则无需安装任何软件；你只需要互联网连接。

如果你是编程新手，建议使用Spyder（本地安装）或Google Colab（基于互联网访问）。

全书共12章。如果读者具备初步的编程知识，可以跳过第2章“Python数据分析”。如果读者熟悉统计概念，可以跳过第3章“概率与统计导论”和第4章“假设检验”。第5-8章涵盖了多元分析技术，如回归、分类、因子分析和聚类分析。第9章讨论了统计学中一个特别有趣的主题——生存分析。第10章讨论了计算技术（频繁项集/购物篮分析、社交网络分析和推荐系统）。第11章介绍了机器学习，第12章介绍了人工智能和深度神经网络。

Python是一种通用的编程语言，可用于多种目的——通用编程、解决统计问题以及构建机器学习/深度学习模型。第2章简要概述了Python编程，包括（a）基础编程——变量和运算符、数据结构、控制流和函数，（b）对数据分析有用的库——pandas、NumPy、用于数据可视化的matplotlib/Seaborn，（c）统计包，以及（d）用于机器学习的scikit learn库。如果你完成了本节的问题，你将为解决本书其余部分的问题所需的Python编程技术打下良好的基础。

第3章通过介绍随机数和概率分布函数（如二项分布、泊松分布、正态（高斯）分布等）奠定了概率基础。随后是对描述性统计的考察。如果你具备概率的基本概念，可以跳过本章。第4章介绍了假设检验、均值检验、方差检验和类别检验。如果你具备统计学的基本概念，可以跳过本章。

第5章涵盖了相关性、回归、效度和信度以及多项式回归的概念。第6章介绍了分类，并进一步涵盖了各种分类技术，如二元逻辑回归、线性判别分析、支持向量机、决策树分类以及分类器性能比较。第7章描述了降维技术、探索性因子分析、验证性因子分析、因子分析的效度和信度，以及使用因子得分进行回归。第8章描述了各种聚类分析技术，并深入探讨了层次聚类和k-means聚类。

第9章涵盖了生存分析。生存分析是基于审查数据研究，研究事件发生预期持续时间的学科。生存概率是指个体从研究起点开始存活过某个事件的概率。这是一个专业主题，在医疗保健领域特别有用；因此，读者可以选择跳过此主题。

那么，那些不使用统计技术，或者统计技术的使用并非主要焦点的数据挖掘算法呢？此类数据挖掘技术在第10章中作为计算技术的一部分进行了介绍。本章涵盖了三种常用的计算技术——（a）频繁项集和购物篮分析，（b）社交网络分析，以及（c）推荐系统。

第11章介绍了机器学习。演示了几个关于回归和分类分析的机器学习教程。第12章介绍了人工智能、深度神经网络和深度学习。本章讨论了前馈网络、RNN、LSTM和CNN，并使用Keras框架进行了演示。

祝你阅读愉快！

## 1.3 所用数据集的简要描述

为便于快速查阅，本书所用数据集简要描述如下。部分数据集及其描述请参考Sundararajan (2023)。

### 教程 1.3.1 钻石

如何访问数据集？
参考：R文档

```
sb.get_dataset_names()
pdf = sb.load_dataset('diamonds')
pdf.info()
```

## 描述

钻石数据集包含近54,000颗钻石的价格和其他属性。变量如下：
- price：价格，单位为美元（326 - 18823）
- carat：钻石重量（0.2 - 5.01）
- cut：切割质量（Fair, Good, Very Good, Premium, Ideal）
- color：钻石颜色，从D（最佳）到J（最差）
- clarity：表示钻石的清晰度（I1, SI2,..., IF）
- x：长度，单位为毫米（0 - 10.74）
- y：宽度，单位为毫米（0 - 58.9）
- z：深度，单位为毫米（0 - 31.8）
- depth：总深度百分比 = Z / mean(X,Y)（43 - 79）
- table：钻石顶部宽度相对于最宽点的比例（43-95）

## 样本数据

| | carat | cut | color | clarity | depth | table | price | x | y | z |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 0.23 | Ideal | E | SI2 | 61.5 | 55.0 | 326 | 3.95 | 3.98 | 2.43 |
| 1 | 0.21 | Premium | E | SI1 | 59.8 | 61.0 | 326 | 3.89 | 3.84 | 2.31 |
| 2 | 0.23 | Good | E | VS1 | 56.9 | 65.0 | 327 | 4.05 | 4.07 | 2.31 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 53937 | 0.70 | Very Good | D | SI1 | 62.8 | 60.0 | 2757 | 5.66 | 5.68 | 3.56 |
| 53938 | 0.86 | Premium | H | SI2 | 61.0 | 58.0 | 2757 | 6.15 | 6.12 | 3.74 |
| 53939 | 0.75 | Ideal | D | SI2 | 62.2 | 55.0 | 2757 | 5.83 | 5.87 | 3.64 |
| [53940 行 x 10 列] | | | | | | | | | | |

### 教程 1.3.2 行星

如何访问数据集？

参考：seaborn

```
import seaborn as sb
pdf = sb.load_dataset('planets')
pdf.info()
```

## 描述

```
RangeIndex: 1035 entries, 0 to 1034
Data columns (total 6 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   method            1035 non-null   object Category with 10 labels
 1   number            1035 non-null   int64  
 2   orbital_period    992 non-null    float64 * missing values
 3   mass              513 non-null    float64 * missing values
 4   distance          808 non-null    float64 * missing values
 5   year              1035 non-null   int64  
```

## 样本数据

| | method | number | orbital_period | mass | distance | year |
|---|---|---|---|---|---|---|
| 0 | Radial Velocity | 1 | 269.300000 | 7.10 | 77.40 | 2006 |
| 1 | Radial Velocity | 1 | 874.774000 | 2.21 | 56.95 | 2008 |
| 2 | Radial Velocity | 1 | 763.000000 | 2.60 | 19.84 | 2011 |
| ... | ... | ... | ... | ... | ... | ... |
| 1032 | Transit | 1 | 3.191524 | NaN | 174.00 | 2007 |
| 1033 | Transit | 1 | 4.125083 | NaN | 293.00 | 2008 |
| 1034 | Transit | 1 | 4.187757 | NaN | 260.00 | 2008 |
| [1035 行 x 6 列] | | | | | | |

## 1.3 所用数据集简介

### 教程 1.3.3 企鹅数据集

如何获取数据集？
参考：https://github.com/allisonhorst/penguins

```python
import seaborn as sb
pdf = sb.load_dataset('penguins')
pdf.info()
```

## 描述

该数据集包含344只企鹅的信息，涵盖三个不同的物种。这些企鹅采集自南极洲帕尔默群岛的三个岛屿。

| 列名 | 非空计数 | 数据类型 |
|---|---|---|
| 0 species | 344 non-null | ['Adelie', 'Chinstrap', 'Gentoo'] |
| 1 island | 344 non-null | ['Biscoe', 'Dream', 'Torgersen'] |
| 2 bill_length_mm | 342 non-null | float64 * 2个缺失值 |
| 3 bill_depth_mm | 342 non-null | float64 * 2个缺失值 |
| 4 flipper_length_mm | 342 non-null | float64 * 2个缺失值 |
| 5 body_mass_g | 342 non-null | float64 * 2个缺失值 |
| 6 sex | 333 non-null | ['Female', 'Male'] * 9个缺失值 |

## 样本数据

| | species | island | bill_len... | flipper_len... | body_mass_g | sex |
|---|---|---|---|---|---|---|
| 0 | Adelie | Torgersen | 39.1 | 181.0 | 3750.0 | Male |
| 1 | Adelie | Torgersen | 39.5 | 186.0 | 3800.0 | Female |
| 2 | Adelie | Torgersen | 40.3 | 195.0 | 3250.0 | Female |
| ... | ... | ... | ... | ... | ... | ... |
| 341 | Gentoo | Biscoe | 50.4 | 222.0 | 5750.0 | Male |
| 342 | Gentoo | Biscoe | 45.2 | 212.0 | 5200.0 | Female |
| 343 | Gentoo | Biscoe | 49.9 | 213.0 | 5400.0 | Male |

[344行 x 7列]

### 教程 1.3.4 小鸡体重数据集

如何获取数据集？
参考：R Documentation

```python
import statsmodels.api as sm
pdf = sm.datasets.get_rdataset("ChickWeight").data
pdf.columns
pdf.info()
```

## 描述

小鸡的体重在出生时被记录，随后每隔一天记录一次，直至第20天，并在第21天进行了一次额外测量。小鸡根据不同的蛋白质饲料被分为四组。数据集包含以下变量：

- Weight：一个数值向量，表示小鸡的体重，单位为克。
- Time：一个数值向量，表示每次测量时距离出生的天数。
- Chick：一个有序因子，水平为18 ... 48，作为每只小鸡的唯一标识符。水平的排序将相同饲料的小鸡组织在一起，并根据它们在该饲料下的最终体重从轻到重进行排列。
- Diet：一个因子，水平为1 ... 4，表示每只小鸡接受的实验饲料。

```
RangeIndex: 578 entries, 0 to 577
Data columns (total 4 columns):
 #   Column      Non-Null Count  Dtype 
---  ------      --------------  ----- 
 0   weight      578 non-null    int64 
 1   Time        578 non-null    int64   # 0 ... 21
 2   Chick       578 non-null    int64 
 3   Diet        578 non-null    int64   # values 0,1,2,3
```

## 样本数据

```
      weight  Time  Chick  Diet
0         42     0      1     1
1         51     2      1     1
2         59     4      1     1
..       ...   ...    ...   ...
575      234    18     50     4
576      264    20     50     4
577      264    21     50     4
[578 rows x 4 columns]
```

### 教程 1.3.5 鸢尾花数据集

如何获取数据集？
参考：R Documentation

(a) 通用方法

```python
import seaborn as sb
pdf = sb.load_dataset('iris')
pdf.columns
pdf.info()
```

(b) 用于机器学习

```python
from sklearn import datasets
iris = datasets.load_iris()
X = iris.data
y = iris.target
```

## 描述

该数据集包含对150朵鸢尾花的测量数据，这些花属于三个类别——山鸢尾、变色鸢尾和维吉尼亚鸢尾。测量了四个特征：花萼和花瓣的长度与宽度。

| 列名 | 非空计数 | 数据类型 |
|---|---|---|
| 0 sepal_length | 150 non-null | float64 |
| 1 sepal_width | 150 non-null | float64 |
| 2 petal_length | 150 non-null | float64 |
| 3 petal_width | 150 non-null | float64 |
| 4 species | 150 non-null | object - setosa, versicolor, virginica |

## 样本数据

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| .. | ... | ... | ... | ... | ... |
| 147 | 6.5 | 3.0 | 5.2 | 2.0 | virginica |
| 148 | 6.2 | 3.4 | 5.4 | 2.3 | virginica |
| 149 | 5.9 | 3.0 | 5.1 | 1.8 | virginica |

[150行 x 5列]

### 教程 1.3.6 小费数据集

如何获取数据集？
参考：seaborn

```python
import seaborn as sb
pdf=sb.load_dataset('tips')
pdf.info( )
```

## 描述

许多因素可能影响餐厅服务员的小费。以下数据集显示了两个半月内服务的顾客信息。
RangeIndex: 244 entries, 0 to 243

```
Data columns (total 7 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   total_bill        244 non-null    float64
 1   tip               244 non-null    float64
 2   sex               244 non-null    category ['Male', 'Female']
 3   smoker            244 non-null    category ['Yes', 'No']
 4   day               244 non-null    category ['Thur', 'Fri', 'Sat', 'Sun']
 5   time              244 non-null    category ['Lunch', 'Dinner']
 6   size              244 non-null    int64
```

## 样本数据

```
    total_bill    tip     sex smoker  day    time  size
0        16.99  1.01  Female     No  Sun  Dinner     2
1        10.34  1.66    Male     No  Sun  Dinner     3
2        21.01  3.50    Male     No  Sun  Dinner     3
..         ...   ...     ...    ...  ...     ...   ...
241      22.67  2.00    Male    Yes  Sat  Dinner     2
242      17.82  1.75    Male     No  Sat  Dinner     2
243      18.78  3.00  Female     No Thur  Dinner     2

[244 rows x 7 columns]
```

### 教程 1.3.7 IT项目数据集

如何获取数据集？
参考：{{Sundararajan, 2023}}

```python
import pandas as pd
# 从GitHub下载文件
pdf=pd.read_csv('itprojects.csv')
pdf.info()
```

## 描述

进行了一项研究，以探索影响软件项目绩效（一个浮点数）的变量。假设有11个变量会影响项目绩效——它们在0..6的尺度上进行测量。从参与各种项目的IT顾问那里收集了100份回复。项目类型是一个分类变量，有三个标签——0,1,2。

```
RangeIndex: 100 entries, 0 to 99
Data columns (total 14 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   Case_No           100 non-null    int64  序列号
 1   change_mgmt       100 non-null    int64  特征
 2   project_plan      100 non-null    int64  特征
 3   tech_mentoring    100 non-null    int64  特征
 4   pm_tools          100 non-null    int64  特征
 5   dev_process       100 non-null    int64  特征
 6   system_arch       100 non-null    int64  特征
 7   design_think      100 non-null    int64  特征
 8   team_skills       100 non-null    int64  特征
 9   core_team         100 non-null    int64  特征
 10  prior_exp         100 non-null    int64  特征
 11  rewards_recog     100 non-null    int64  特征
 12  project_type      100 non-null    int64  [0, 1, 2]
 13  project_perf      100 non-null    float64 目标变量
dtypes: float64(1), int64(13)
```

## 样本数据

| Case_No | change_mgmt | ... | project_type | project_perf |
|---|---|---|---|---|
| 0 | 1 | 5 | ... | 1 | 0.374933 |
| 1 | 2 | 6 | ... | 1 | 2.131779 |
| 2 | 3 | 5 | ... | 1 | 1.679185 |
| ... | ... | ... | ... | ... | ... |
| 97 | 98 | 5 | ... | 2 | -1.192247 |
| 98 | 99 | 6 | ... | 1 | 2.401460 |
| 99 | 100 | 5 | ... | 1 | 0.383024 |

[100行 x 14列]

### 教程 1.3.8 乳腺癌 - 基因预后特征

如何获取数据集？
参考：https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE7390

```python
from sksurv.datasets import load_breast_cancer
X, Y = load_breast_cancer()
```

## 描述

对198名乳腺癌患者进行了一项生存分析研究，以预测远处转移（dm）。远处转移（dm）是指癌症从原发肿瘤扩散到远处器官/淋巴结。该研究包括了淋巴结阴性（N-）乳腺癌患者的76个基因预后特征。

- 特征（X0 ... X79）：80个特征
  - 76个基因特征
  - 年龄
  - er（雌激素受体）类别 {阳性，阴性}
    - 注意：约80%的乳腺癌是er阳性。
  - 分级（癌细胞的异常程度）类别：{中等，低分化，高分化}
  - 大小

- 生存数据（Y）：包含2个字段的结构化数组
  - e.tdm：布尔值 - True表示已发生转移；False表示事件时间是右删失的
  - t.tdm：发生远处转移的时间（天）

## 1.3 所用数据集简要描述

特征（X）
数据列（共80列）：
# 列名 非空计数 数据类型
--- ------ -------------- -----
0 X200726_at 198 非空 浮点数
1 X200965_s_at 198 非空 浮点数
2 X201068_s_at 198 非空 浮点数
3 X201091_s_at 198 非空 浮点数
4 X201288_at 198 非空 浮点数
... ... ... ...
74 X221916_at 198 非空 浮点数
75 X221928_at 198 非空 浮点数
76 年龄 198 非空 浮点数
77 雌激素受体状态 198 非空 类别 ['阴性', '阳性']
78 分级 198 非空 类别 ['低分化', '中分化', '高分化', '未知']
79 肿瘤大小 198 非空 浮点数

## 样本数据

X
X200726_at X200965_s_at ... 分级 肿瘤大小
0 10.926361 8.962608 ... 低分化 3.0
1 12.242090 9.531718 ... 低分化 3.0
2 11.661716 10.238680 ... 低分化 2.5
3 12.174021 9.819279 ... 低分化 1.8
4 11.484011 11.489233 ... 中分化 3.0
.. ... ... ... ... ...
193 12.018292 8.323876 ... 低分化 2.2
194 11.711415 10.428482 ... 低分化 3.2
195 11.939616 9.615587 ... 高分化 2.5
196 11.848449 10.528911 ... 中分化 1.2
197 11.425778 9.901486 ... 低分化 2.5
[198行 x 80列]

Y
数组([( True, 723.), (False, 6591.), ( True, 524.), (False, 6255.),
... ... ... ...
(False, 2722.), (False, 1781.)]

## 教程 1.3.9 德国乳腺癌研究组2

如何获取数据集？
参考：https://ascopubs.org/doi/abs/10.1200/jco.1994.12.10.2086

```python
from sksurv.datasets import load_gbsg2
x, y = load_gbsg2()
x.info()
```

## 描述

我们正在探索一个包含686个样本和8个特征的数据集。终点事件是无复发生存，有299名患者（43.6%）发生了该事件。该数据集是德国乳腺癌研究组（GBSG）1984年一项研究的一部分。这项随机临床试验比较了不同药物剂量对无复发生存和总生存的效果。

X（特征）
0 年龄 686 非空 浮点数
1 复发估计 686 非空 浮点数
2 激素治疗 686 非空 类别 -> ['否', '是']
3 绝经状态 686 非空 类别 -> ['绝经前', '绝经后']
4 阳性淋巴结数 686 非空 浮点数
5 孕激素受体 686 非空 浮点数
6 肿瘤分级 686 非空 类别 -> ['I', 'II', 'III']
7 肿瘤大小 686 非空 浮点数

Y（结果）
* '删失'，布尔值
* '时间'，浮点数（以天为单位的生存时间）

## 样本数据

X
年龄 复发估计 激素治疗 绝经状态 阳性淋巴结数 孕激素受体 肿瘤分级 肿瘤大小
0 70.0 66.0 否 绝经后 3.0 48.0 II 21.0
1 56.0 77.0 是 绝经后 7.0 61.0 II 12.0
2 58.0 271.0 是 绝经后 9.0 52.0 II 35.0
.. ... ... ... ... ... ... ...
683 51.0 0.0 否 绝经前 5.0 43.0 III 25.0
684 52.0 34.0 否 绝经后 3.0 15.0 II 23.0
685 55.0 15.0 否 绝经后 9.0 116.0 II 23.0
[686行 x 8列]

Y
数组([( True, 1814.), ( True, 2018.), ( True, 712.), ( True, 1807.),
... ( True, 727.), ( True, 1701.)])

## 教程 1.3.10 西弗吉尼亚大学学生兄弟会

如何获取数据集？
参考：{{Sundararajan, 2023}}

```python
import pandas as pd
# 从GitHub下载文件
d=pd.read_csv('WV-fraternity.csv')
d.shape          # (116, 58)
```

## 描述

该数据集包含西弗吉尼亚大学一个学生兄弟会中学生互动的信息——他们在一周内互动的次数。该数据集用于第10章的社会网络分析。

## 教程 1.3.11 CIFAR-10数据集和CIFAR-100数据集

如何获取数据集？
参考：https://www.cs.toronto.edu/~kriz/cifar.html

```python
from tensorflow.keras import datasets
(X_train, y_train), (X_test, y_test) = datasets.cifar10.load_data()
```

## 描述

CIFAR-10数据集包含60,000张32x32的彩色图像，分为10个类别，每个类别有6,000张图像。其中有50,000张训练图像和10,000张测试图像。图像类别为：飞机、汽车、鸟、猫、鹿、狗、青蛙、马、船和卡车。
CIFAR-100数据集有100个类别，每个类别包含600张图像。这100个类别被分为20个超类。

## 教程 1.3.12 MNIST手写字符识别

如何获取数据集？
参考：http://yann.lecun.com/exdb/mnist/
这在第12章人工神经网络中有描述

## 描述

MNIST数据库包含手写数字，包括60,000个训练样本和10,000个测试样本。这些样本是黑白（0,1）数字图像。数字已被标准化并居中放置在28x28像素的固定大小图像中。构建一个卷积神经网络来对这些图像进行分类，并阐明网络的结构和参数。

## 教程 1.3.13 电力消耗

如何获取数据集？
参考：{{Sundararajan, 2023}}

```python
import pandas as pd
# 从GitHub下载文件
d=pd.read_csv('PowerConsumption_2013_19.csv')
d.shape          # (2161, 9)
```

## 描述

该数据集包含从印度某邦电力局收集的数据，报告时间为2013年至2019年。特征包括每日电力需求、短缺、消耗、负荷、OD/UD和日期。这些是典型的时间序列/序列数据，可用于RNN/LSTM练习。

## 教程 1.3.14 银行营销

如何获取数据集？
参考：https://archive.ics.uci.edu/ml/datasets/bank+marketing

```python
import pandas as pd
# 从上述参考网址下载文件
d = pd.read_csv ('BankMarketing.csv',delimiter=';')
d.shape #(45211, 17)
```

## 描述

该数据集包含从银行营销调查中收集的数据。它有21个变量和45,211行。练习中考虑的特征变量是'年龄'、'余额'、'日期'、'时长'、'活动次数'、'上次联系后天数'、'之前联系次数'。目标（因变量）是'训练数据集中的客户是否订阅了定期存款？'，答案为二元（'是'，'否'）。

X（特征）
0 年龄 45211 非空 整数
1 工作 45211 非空 对象
2 婚姻状况 45211 非空 对象
3 教育程度 45211 非空 对象
4 是否违约 45211 非空 对象
5 余额 45211 非空 整数
6 是否有房贷 45211 非空 对象
7 是否有个人贷款 45211 非空 对象
8 联系方式 45211 非空 对象
9 日期 45211 非空 整数
10 月份 45211 非空 对象
11 时长 45211 非空 整数
12 活动次数 45211 非空 整数
13 上次联系后天数 45211 非空 整数
14 之前联系次数 45211 非空 整数
15 之前营销结果 45211 非空 对象
Y（结果）
16 y 45211 非空 对象

## 1.4 Python、软件包、TensorFlow和Keras

软件库会频繁修订。因此，安装说明也会随之变化。请参考各软件项目的主页获取当前使用方法。或者，可以参考安装说明。

Conda是一个包管理和环境管理系统，可以处理多种编程语言的包。Conda通常与Anaconda（一个Python和数据科学包发行版）相关联。我们可以使用conda命令来创建和管理Python环境并安装包。这对于管理科学计算和数据科学项目的依赖关系非常有益。它还有助于解决和管理复杂的包依赖关系。

Pip是Python的默认包管理器，专门用于Python包。它是一个用于从Python包索引（PyPI）安装、升级和管理Python包的包管理器。我们可以使用pip命令在我们的系统上安装Python包。在Google Colab、Jupyter Notebooks、Spyder和其他IDE等环境中，我们可以在Python程序代码单元格中使用‘!pip’命令来安装Python包。请注意，‘!’字符在这些IDE中用于在Python程序内运行shell命令。‘!pip’命令还有助于检查和解决路径依赖关系。

# 数据分析实战

与ChatGPT共度的一个加扎尔之夜
（我与ChatGPT（OpenAI 2023）的互动叙述，ChatGPT是OpenAI开发的一个生成式/对话式大型语言AI模型）

[我]
有些为这尘世的荣耀；
有些则为先知的乐园而叹息；

[chat.openai]
这句诗出自波斯诗人、数学家、哲学家奥马尔·海亚姆的著名诗集《鲁拜集》。这首诗反思了生命、死亡和人类境况的主题……总的来说，这首诗鼓励读者活在当下，享受生命的美好，而不是陷入世俗的野心或宗教教条之中。

[我...]
啊，既不取现金，也不赊账，
也别理会远处鼓声隆隆。

[chat.openai]
你的回应是对奥马尔·海亚姆《鲁拜集》中原始诗节的变体。虽然原始诗节暗示要拿现金并享受当下，但你的变体则暗示要避免现金和赊账，并且不要担心遥远的未来。这种变体可以被解读为呼吁活在当下，不要过分关注物质财富或未来的回报。它暗示真正的幸福可以通过过一种简单、知足的生活来找到，而不被外部压力或欲望所分心……

[我...]
接着……我自己的诗句]
让你的气息充满四月花朵的芬芳，享受河边微风的轻柔旋律

[chat.openai]
你的陈述是一种诗意而富有感染力的呼吁，去品味自然和当下的美好……你陈述中的意象生动而富有感官性，邀请读者想象一个宁静春日的景象、声音和气味……这是呼吁活在当下，从让生活有意义的小事中寻找快乐。

[我]
chat.openai，继续写几节诗

[chat.openai]
让你的忧虑随河水的轻柔流淌而飘散，
让你的烦恼如轻柔飘落的雪花般消散，
当周围的世界焕发出勃勃生机，
呼吸清新、凛冽的空气，感受你的精神飞扬，
当你沉醉于自然无限宝藏的美丽之中，
让你的心永远充满喜悦
因为生命不过是时间长河中的一个短暂瞬间，
一份珍贵的礼物，属于你和我，
去珍惜和品味，如同甜美芬芳的美酒
所以让我们深深品味生命之杯，
沉醉于它的美丽和所有纷争，
因为最终，重要的是旅程，而非最后的纷争

# 总结

数据分析的历史揭示了20世纪80年代硬件的演变，90年代数据仓库（DWH）系统和商业智能（BI）的兴起。20世纪90年代末见证了商业模式从

# 第2章
Python 数据分析

## 学习目标

- 熟悉 Python 编程环境。
- 掌握 Python 编程构造的使用——变量、运算符、数据结构、控制流以及函数与库。
- 探究 Pandas 软件包在数据操作方面的功能。
- 探究 NumPy 软件包在矩阵代数和数值运算方面的功能。
- 阐明基本的数据处理操作。

## 概述

本章将对 Python 编程进行快速概览，重点介绍完成应用统计、计算和机器学习技术的教程与练习所必需的编程概念。
已经熟悉 Python 编程环境技术细节的读者可以跳过第 2.1 节，直接进入第 2.2 节开始编程练习。第 2.1.1 节介绍 Python 软件生态系统——Python 编程语言及相关软件包。我们需要一个环境来编写和测试 Python 程序——即集成开发环境或 IDE。第 2.1.2 节讨论流行的 IDE。第 2.1.3 节提供 Python 编程语言的正式视图。

**补充信息** 在线版本包含补充材料，可访问 https://doi.org/10.1007/978-981-99-0353-5_2。

从实体到在线平台的转变，得益于万维网和互联网连接，打破了地理和文化障碍。二十一世纪见证了由技术增长驱动的颠覆性创新，影响着商业和日常生活，而大数据分析在体量、速度、多样性和真实性方面面临挑战。数据仓库、数据挖掘和商业智能的学术项目在 2000 年代兴起，分析项目仍在不断演进。

数据分析涉及从收集到可视化的流程，融合了运筹学、统计学、数据科学和商业领域。其核心是数据挖掘，为描述性、预测性和规范性模型做出贡献。商业分析一词于 2007 年提出，涉及用于更好决策的工具。数据仓库存储历史数据，利用 ETL 处理、OLAP 和数据挖掘。数据流处理需要专门的算法。

数据可视化遵循三步流程：概览、模式识别和详细探索。统计学家构建统计模型，而机器学习则使用样本数据训练算法。深度学习专注于大型神经网络。相关职位包括数据系统开发人员、科学家、分析师、职能分析师和决策者。

本书强调应用学习，包含超过 100 个教程和练习，涵盖 Python 以及 Scikit Learn、TensorFlow、Keras 和 PyTorch 等框架。数据分析中使用的大多数软件都是免费和开源的。书中提供了软件栈的安装步骤。

# 问题

### 理解题：

1. 数据科学与数据分析的区别是什么？它们在重点和应用上有何不同？
2. 数据分析领域多年来是如何演变的？哪些重要发展促进了其增长？
3. 数据模型的主要类别是什么？它们在目标和技术上有何不同？
4. 数据分析中必备的技能和技术有哪些？它们与就业机会有何关联？
5. 你能解释数据仓库和数据挖掘在数据分析中的作用，以及它们如何为决策做出贡献吗？
6. 数据可视化如何增强对数据的理解？数据可视化技术的基本组成部分是什么？
7. 与大数据相关的主要挑战是什么？从体量、速度、多样性和真实性来看，其特征是什么？
8. 数据分析有哪些不同类型？它们如何有助于解决各个领域的实际问题？
9. 定义商业分析。
10. 描述机器学习的基本原理。
11. 提供数据挖掘中三种计算技术的例子。
12. 比较深度学习与机器学习。

### 应用题：

13. 假设你正在处理一个电子商务网站的客户行为数据集。你将如何使用描述性分析来深入了解客户人口统计和浏览模式？
14. 你被要求预测基于订阅服务的客户流失。你会使用哪种类型的分析（描述性、预测性或规范性）？哪些数据和技术对于此分析至关重要？
15. 一个营销团队希望评估广告活动的效果。你会使用哪些指标和分析方法来衡量活动的成功？你将如何向利益相关者展示结果？

## 练习

注意：以下练习的目的是了解数据分析的当前趋势。此练习可作为小组作业布置。各小组应通过计划的分享交流学习成果。
建议主题：

1. 商业中的人工智能、人工智能与社会、伦理与人工智能、人工智能的未来（建议来源：索引和同行评审的学术期刊文章）
2. 数据分析/人工智能/机器学习的当前就业趋势（建议来源：招聘网站、学术期刊的同行评审文章）
3. 人工智能技术趋势
4. 颠覆性技术——社交媒体、移动性、数据分析、云计算和物联网（建议来源：IT 分析师、管理咨询公司以及同行评审学术期刊的文章）
5. 数据库：关系数据库管理系统与数据仓库、NoSQL 数据库、大数据平台——Hadoop 生态系统和 Spark 生态系统
6. 商业分析——财务、营销、人力资源、供应链、医疗保健。

# 参考文献

Asamoah DA, Sharda R, Hassan Zadeh A, Kalgotra P (2017) Preparing a data scientist: a pedagogic experience in designing a big data analytics course. Decis Sci J Innov Educ 15(2). https://doi.org/10.1111/dsji.12125
Berthold N, Fricke H, Müller A (2007) Kleine Bundesländer—Achillesferse des Föderalismus? Zeitschrift Für Wirtschaftspolitik 56(2). https://doi.org/10.1515/zfwp-2007-0203
Gorman MF, Klimberg RK (2014) Benchmarking academic programs in business analytics. Interfaces 44(3). https://doi.org/10.1287/inte.2014.0739
Henry R, Venkatraman S (2015) Big data analytics is the next big learning opportunity. J Manag Inf Decis Sci 18(2)
Han J, Micheline Kamber, Pei J (2014). Data mining: concepts and techniques (The Morgan Kaufmann Series in Data Management Systems). In Proceedings—2013 international conference on machine intelligence research and advancement, ICMIRA 2013, 3rd ed
Kamble SS, Gunasekaran A, Goswami M, Manda J (2019) A systematic perspective on the applications of big data analytics in healthcare management. Int J Healthc Manag 12(3). https://doi.org/10.1080/20479700.2018.1531606
Leskovec J, Rajaraman A, Ullman JD (2020) Mining of massive datasets. In: Biometrics (Issue 4), Cambridge University Press, Cambridge. https://doi.org/10.1111/biom.12982
Liu X, Burns AC (2018) Designing a marketing analytics course for the digital age. Mark Educ Rev 28(1):28–40. https://doi.org/10.1080/10528008.2017.1421049
Liu Y, Levin MA (2018) A progressive approach to teaching analytics in the marketing curriculum. Mark Educ Rev 28(1). https://doi.org/10.1080/10528008.2017.1421048
Markow W, Braganza S, Taska B, Miller S, Hughes D (2017) The quant crunch: how the demand for data science skills is disrupting the job market. In: Burning Glass Technologies
Onofrei M, Hunt J, Siemienczuk J, Touchette DR, Middleton B (2004) A first step towards translating evidence into practice: heart failure in a community practice-based research network. Inform Prim Care 12(3). https://doi.org/10.14236/jhi.v12i3.119
OpenAI (Nov 2023) ChatGPT personal communication
Schoenherr T, Speier-Pero C (2015) Data science, predictive analytics, and big data in supply chain management: current state and future potential. J Bus Logist 36(1). https://doi.org/10.1111/jbl.12082
Sorger S (2013) Marketing analytics: strategic models and metrics
Sundararajan S (2021) Business analytics-overview, curriculum, opportunities and skills. Researchgate.Net
Sundararajan S (2023) MVA-ML. https://github.com/sun-sri/MVA-ML

编程结构在第2.2–2.5节中讨论，并附有相关教程。这些章节包括变量与运算符、高级数据结构、控制流以及函数与库。随后是关于NumPy包的教程，该包在数值计算（如线性代数、傅里叶变换和矩阵操作）中非常高效。接着是关于Pandas包的教程，用于数据分析和操作。

理解和准备分析数据是数据分析中的一个关键步骤。最后一个子节介绍了与数据操作相关的基本概念——数据特征、数据类型和预处理技术。

## 定义

数据离散化——一个数值变量可以被分组到不同的类别中。这种方法称为离散化。
数据预处理是数据挖掘和模型构建之前的一个必要步骤。缺失值、噪声、异常值、不一致性、多种数据格式等使得数据预处理具有挑战性。数据预处理包括清洗、集成、缩减（特征和数据量）、转换、离散化、标准化和汇总。
数据标准化帮助我们比较在不同尺度上测量的变量，例如磅和千克。数据标准化有许多方法——最小-最大法、z分数法和小数定标法。数据标准化有助于提高特定算法的性能。
集成开发环境（IDE）是一套帮助程序员开发和测试计算机程序的软件工具。示例包括Spyder IDE、Jupyter Notebook IDE和Google Colab IDE。
Keras是一个用于深度学习的框架。
Matplotlib和Seaborn是用于数据可视化的软件包。
NetworkX是用于图和网络编程的软件包。
NumPy是一个流行的用于矩阵代数和数值运算的软件包。
异常值是数据集中与其余数据点偏差显著的数据点。
Pandas是一个建立在Python编程语言之上的强大、灵活且易于使用的数据分析和操作工具。
Python是一种面向对象的编程语言。它也是一种结构化语言和过程式语言。
Scikit-learn是一个用于统计和机器学习的软件包。
SciPy是一个用于统计和优化的软件包。
Statsmodels是一个用于统计的软件包。
TensorFlow是一个用于深度学习的框架。

## 2.1 Python环境

Python是最受欢迎的两种编程语言之一。它是一个免费且开源的项目，拥有众多现有和新兴的软件库，并得到全球研究人员、学生、编程爱好者和众多社区的支持。Python由Guido van Rossum于1990年代初在阿姆斯特丹的数学与计算机科学研究中心Centrum Wiskunde & Informatica创建。Python软件基金会，一个非营利组织，拥有与Python相关的知识产权，其主要办公室位于弗吉尼亚州的弗雷德里克斯堡。

本章不能替代常规的Python编程课程。本章侧重于完成本书中面向应用统计、计算和基于Python的数据分析技术的教程和练习所必需的编程概念。

### 2.1.1 Python的世界

Python是一种多用途编程语言，可用于开发商业应用、网站、科学应用、统计模型和机器学习模型。Python的标准库和不断增长的社区贡献为编程提供了无限的可能性——https://docs.python.org/。

从技术上讲，Python的功能可以总结如下：

1.  Pandas包用于数据访问、分析和处理。
2.  NumPy包（一个用于多维矩阵代数运算和数值计算的Python库）。
3.  NetworkX包用于图和网络编程。详情请参考 https://networkx.org/。
4.  Matplotlib图形库用于在Python中创建静态、动画和交互式可视化（Matplotlib的底层模块是用C编写的）。有关速查表和讲义，请参考 https://github.com/matplotlib/cheatsheets。
5.  Seaborn——一个基于matplotlib的Python数据可视化库。它提供了一个高级接口，用于快速创建丰富的统计图形。有关详细信息和示例代码，请参考 https://seaborn.pydata.org/。
6.  SciPy算法用于统计、优化和其他计算技术，用C编写并包装在Python中。详情请参考 https://scipy.github.io/devdocs/。
7.  Statsmodels Python包。它在统计计算方面补充了SciPy，包括描述性统计、估计和假设检验。有关详细信息，您可以参考 https://pypi.org/project/statsmodels/。
8.  Scikit-learn Python库用于统计和机器学习，建立在SciPy、NumPy和matplotlib库之上。
9.  TensorFlow框架用于深度学习——一个Python库（调用C++模块来构建和执行数据流图）。有关详细信息和代码示例，请参考 https://www.tensorflow.org/。
10. Keras的深度学习API是用Python编写的，运行在TensorFlow平台上。请参考 https://keras.io/guides/ 获取指导。
11. 用于Internet访问的内置库。
12. 使用基于Python的框架（如Django和Flask）进行网站开发。
13. 桌面GUI。
14. 用于商业应用开发的包。

### 2.1.2 Python编程的IDE

集成开发环境（IDE）是一套帮助程序员开发计算机程序的软件工具。以下三个组件构成了IDE的基本构建块。

-   编辑器：用于编写程序代码的文本编辑器。它具有自动格式化、语法检查、视觉提示、自动代码完成和标记简单编程错误等附加功能。
-   代码构建：将程序代码编译成二进制代码、打包并执行的命令。
-   调试器：一个帮助跟踪程序代码执行并定位错误（如果存在）的程序。图形显示帮助程序员跟踪指令并显示相关数据（例如，变量的值）。

存在许多用于开发和测试Python程序的IDE——Jupyter Notebook、Google Colab和Spyder。我们可以在本地系统中安装Spyder IDE或Jupyter Notebook IDE，并在没有互联网访问的情况下使用它们进行编程。要在Colab中工作，需要互联网访问。本书中的代码片段在Google Colab IDE和Spyder IDE中进行了测试。

作者推荐Google Colab IDE——https://Colab.research.google.com/。它是Google Research的产品。它附带一组实用程序和接口，使编程变得简单。可以访问Google Drive中的数据，并且可以通过电子邮件与他人共享程序代码。它允许使用GPU进行并行处理。程序员可以同时打开和使用多个Colab笔记本。Colab是一个托管的Jupyter Notebook服务，提供对计算资源（包括GPU）的免费访问。

这些IDE的网站提供了足够的使用帮助。如果您是编程新手，请从w3schools（https://www.w3schools.com/python/）提供的简单练习开始。您可以在可爱的弹出窗口“Try it Yourself”中尝试代码片段。然后，继续学习Google Colab的介绍和练习（https://Colab.research.google.com/）。

### 2.1.3 定义Python编程语言

首先，Python是一种面向对象的编程语言。Python还具有许多其他有趣的特性。在Python中，我们不允许使用任意转移控制流的“go to”语句——因此，Python是一种结构化编程语言。Python是一种过程式语言，因为一个Python程序模块由一系列按顺序执行的指令组成。我们可以在Python中定义和使用类和对象，支持面向对象编程。Python是一种动态类型语言——在给变量赋值之前不需要声明变量类型。Python具有适合数据操作和数值计算的高级数据类型。功能丰富的Python比大多数其他编程语言（如Fortran、C、C++、Java或R）提供了更多优势。

我们编写的Python程序首先被编译成字节码。字节码是平台无关的。解释器将字节码转换为特定于操作系统（Windows、Mac-OS等）的指令。对于程序员来说，上述两个步骤是透明的。程序员发现他的源代码可以在任何平台上运行。因此，人们认为Python是一种解释型语言。

## 2.2 变量与运算符

在Python中，变量不是显式声明的。它们是从赋值语句创建的。整数（int）、小数（float）、字符串（str）、True/False（bool）等是Python中可用的一些基本数据类型，就像任何其他编程语言一样。列表、元组、集合和字典是更高级的数据类型。主要的数据类型和运算符分别如表2.1和表2.2所示。

让我们来计算一些示例。在您选择的IDE中打开一个笔记本。输入下面的代码。使用“run”命令执行它。显示器上显示的输出在“#>>”之后。

表2.1 数据类型

| 基本数据类型 | 高级数据类型 |
| :--- | :--- |
| 整数（int） | 列表 |
| 小数（float） | 范围 |
| 字符串（str） | 元组 |
| 布尔值（True/False） | 集合 |
| 复数 | 字典 |

## 表 2.2 运算符

| 运算符 | 符号 |
| :--- | :--- |
| 赋值运算符 | =, +=, -= 等 |
| 算术运算符 | +, -, *, /, %, //, ** |
| 比较运算符 | ==, !=, >, <, <=, >= |
| 逻辑运算符 | and, or, not |
| 位运算符 | &, \|, ^, ~, <<, >> |
| 成员运算符 | in, not in |
| 身份运算符 | is, is not |

## 教程 2.2.1 变量与运算符

```
# 在屏幕上显示 "Hello"
在下面的教程中，x 是一个变量。一个字符串（字符序列）被赋值给 x。因此，x 的数据类型为 'str'。'#' 表示该行剩余部分必须视为注释
    x = "Hello"
    print(x)
    # Hello
    #
# print 函数
'print' 是一个内置函数，用于在我们的显示监视器上输出内容。
    x = "Hello"
    y = 'Python!'
    print(x,y)
    # Hello Python!

# 字符串拼接
这里，print 函数接受一组参数 x 和 y，并将它们拼接起来（将 y 追加到 x 之后）。请注意，当我们拼接两个字符串时，在结果字符串中，两者之间没有空格
    x = "Hello"
    print(x)
    y = 'Python!'
    print(x+y)
    #HelloPython!
    #
```

## 教程 2.2.2 变量名

正如我们所学，在 Python 中，当值被赋给变量时，会创建相应类型的变量。变量名必须以字母或下划线字符开头。变量名只能包含字母数字字符和下划线（A 到 Z，a 到 z，0 到 9，_）。

```
    05September = 'Mother's Day'  #无效的变量名
    September05 = 'Mother's Day'  #有效的变量名
    _05September = 'Mother's Day' #有效的变量名
```

World Bicycle Day = '2021 June 3'  #无效的变量名
World-Bicycle-Day = '2021 June 3'  #无效的变量名
World_Bicycle_Day = '2021 June 3'  #有效的变量名

## 教程 2.2.3 基本数据类型 int, float, str, bool

下面使用了四个不同数据类型的变量。print 函数接收这四个变量作为输入并全部显示（用空格分隔）。

```
i = 10          # int
f = 14.1        # float
b = True        # bool
s = 'pounds is equal to dollar' # str
print(i, s, f, b)
# 10 pounds is equal to dollar 14.1 True
```

## 教程 2.2.4 注释

我们使用 '#' 表示该行剩余部分是注释文本。我们使用 ''' 来括起多行注释（在文本主体的前后）。

```
# Bool 取以下值之一 - True 或 False。
# 请注意，True 的首字母 'T' 和 False 的首字母 'F' 是大写的
'''
基本数据类型有：   int, float, str, bool, complex,
高级数据类型有：list, tuple, range, set, dict
'''
```

## 教程 2.2.5 类型设置与转换

我们之前提到，在 Python 中我们不声明任何变量。但是，Python 允许我们在需要时设置数据类型。

```
i = 1
# 将整数 'i' 转换为浮点数并赋值给变量 f。
f = float(i)
print('i =', i, " and i after conversion =",f)
# f = 1  and f after conversion = 2
#
print('data type of f = ',f, type(f))
# data type of f =  2.54 <class 'float'>
#
# 将浮点数 'f' 转换为整数并赋值给变量 i。
i = int(f)
print('f =', f, " and f after conversion =",i)
# f = 1.0   and f after conversion = 1
# data type of i =  1 <class 'int'>
```

## 教程 2.2.6 赋值运算符

我们在前面的教程中看到了赋值运算符 '='。赋值可以更优雅地完成。例如，可以在单个语句中为多个变量赋值。这里不介绍更多的赋值运算符，如 +=, *=, /= 等。

```
#
i, f, b, s = 10, 14.1, True, 'pounds is equal to dollar'
print(i, s, f, b)
# 10 pounds is equal to a dollar 14.1 True
```

## 教程 2.2.7 算术运算符

下面演示了使用 Python 进行的算术运算。

```
#
x = 10; y =3
x +  y       # 13   : 加法
x -  y       # 7    : 减法
x *  y       # 30   : 乘法
x /  y       # 3.3333333333333335 : 除法
x %  y       # 1    : 取模（余数）
x // y       # 3    : 整除（商）
x ** y       # 1000 : 幂运算
```

## 教程 2.2.8 比较运算符

比较运算的结果将是 True 或 False。

```
x =  2; y = 3
x == y # False : 相等？
x != y # True  : 不相等？
x >  y # False : 大于？
x <  y # True  : 小于？
x >= y # False : 大于或等于？
x <= y # True  : 小于或等于？
```

## 教程 2.2.9 逻辑运算符

逻辑运算符是 'and'、'or'、'not'。它们返回 True 或 False。

```
x =  2; y = 3
x < 3 and y < 3
# False

# or: 如果其中一个语句为真，则返回 True
x < 3 or x < 3
# True

# not: 反转结果
not(x < 5 and y < 5)
# False
```

## 教程 2.2.10 字符串

Python 编译器将字符串视为字符数组。

```
#
s = 'Hello, World!'
print(s)
# Hello, World!
#
print(len(s)) # 返回字符串的长度
# 13

print(s[0]) # 返回字符串的第一个字符
# H

print("lo" in s) #返回 true 或 false
# True

s[0:5] # 从位置 0 到 2 的子串；不包括第 5 个位置
# Hello
```

## 教程 2.2.11 打印格式化 - 在字符串中插入变量

此示例展示了构建 print 输出的一种方式。字符 {} 可用作打印字符串时变量的占位符。

```
#
quantity = 4
itemNo = 1234 # 假设 1234 是纸杯蛋糕的商品编号
price = 0.99
Order = 'I want {} pieces of Cup Cakes Item# {} for $ {} each'
#
print(Order.format(quantity, itemNo, price))
# I want 4 pieces of Cup Cakes Item# 1234 for $ 0.99 each
```

## 2.3 高级数据结构

本节将探讨列表、元组、集合、范围和字典。本书广泛使用了上述两种数据类型：列表和范围。

## 列表

- 列表项是有序的、可变的，并允许重复值。
- 有序且有索引：第一项的索引为 [0]，第二项的索引为 [1]，依此类推。
- 可变：我们可以更新、添加和删除列表中的项目。
- 允许重复值（因为它们是有序且有索引的）。

## 元组

- 元组是项目的集合，是有序的且不可变（不能更改）。
- 有序且有索引：第一项的索引为 [0]，第二项的索引为 [1]，依此类推。
- 允许重复值（因为它们是有序且有索引的）。
- 元组是不可变的：我们不能更改、添加或删除项目。

## 集合

- 集合是无序、不可变且无索引的集合。
- 我们可以使用集合类的“方法”来删除和添加新项目。
- 不允许重复值。

## 范围

- range() 构造返回一个数字序列。

## 字典

- 字典将数据值存储在键：值对中。字典可以嵌套。

## 教程 2.3.1 高级数据类型

我们将首先熟悉三种相似的数据类型——列表、元组和集合。

- 列表是有序的、可变的（允许重复）
- 元组是有序的、不可变的（允许重复）
- 集合是无序的。不允许重复

```
#
list1 = ['tomato', 'beans', 'carrot', 'beans']
print(list1[0])
# 'tomato'
tuple1 = ('tomato', 'beans', 'tomato')
print(tuple1[1])
# 'beans'
set1 = {'tomato', 'beans', 'carrot'}
print(set1[0])
# TypeError: 'set' object is not subscriptable
```

## 教程 2.3.2 列表操作

列表是一种重要的数据结构。
让我们了解如何从列表中访问项目子集。请注意，我们可以使用正索引和负索引来获取子集。

```
# 计算集合中的元素数量
list1 = ['tomato', 'beans', 'carrot']
len(list1)
# 3

# 列表子集
list1 = ['tomato', 'beans', 'carrot']
# 打印最后两个项目
print(list1[1:3])
# ['beans', 'carrot']
# 请注意，list1[1:3] 表示打印项目 1..2。第 3 个项目不会被打印

# 列表 - 'append' 函数
# 将项目添加到列表末尾
list1 = ['tomato', 'beans', 'carrot']
list1.append('pear')
print(list1)
# ['tomato', 'beans', 'carrot', 'pear']

# 列表 - 查找项目
# 查找项目。返回 True/False
'tomato' in list1
# True

# 列表 - 连接两个列表
list1 = ['tomato', 'beans', 'carrot','milk']
list2 = ['bread', 'butter', 'milk']
listBig = list1 + list2
print(listBig)
# ['tomato', 'beans', 'carrot', 'milk', 'bread', 'butter', 'milk']

# 列表 - insert：在位置 0 插入项目 'plums'
list1 = ['tomato', 'beans', 'carrot', 'milk', 'beans']
list1.insert(0,'plums')
print(list1)
# ['plums', 'tomato', 'beans', 'carrot', 'milk', 'beans']

# 列表 - remove：删除指定项目的第一次出现
list1.remove('plums')
print(list1)
# ['tomato', 'beans', 'carrot', 'milk', 'beans']
```

## 教程 2.3.3 元组操作

注意：三元组数据类型在本书中仅在极少数地方使用。

```python
# 元组允许重复项
tuple1 = ('tomato', 'beans', 'tomato')
print(tuple1)
# ('tomato', 'beans', 'tomato')

# 元组中项目的数量
len -> length -> number of items
len(tuple1)
# 3

# 元组项目可以是不同的数据类型
tuple2 = (1, 5, 7, True, False, 4.75)
print(tuple2)
# (1, 5, 7, True, False, 4.75)

# 单元素元组
# 我们必须在项目后添加一个逗号来创建只有一个项目的元组。
# 否则，Python会将其视为字符串。

tuple3 = ('tomato')  # 这不是元组。这是一个字符串
print(tuple3)
# tomato

tuple4 = ('tomato',)  # -> 这是元组；注意那个逗号！
print(tuple4)
# ('tomato',)

# 元组是项目的有序集合
tuple1 = ('tomato', 'beans', 'tomato')
print(tuple1[0])
# tomato

# 元组是不可变的
tuple1[0] = 'cucumber'
# *** TypeError: 'tuple' object does not support item assignment

# 元组子集
# 从元组中访问项目的子集与列表类似。我们可以使用正索引和负索引来获取子集。

print(tuple1[0:2])
# ('tomato', 'beans')
# 注意：tuple1[0:2] 表示项目 0..1。第2个项目及之后的项目被丢弃
```

## 教程 2.3.4 Range 构造

Range 是一个基本构造。Range 对象只有三个组成部分：start、stop 和 increment。increment 可以是负数或正数。默认情况下，increment 为 1。Range 有助于创建升序或降序的数字序列。

```python
range1 = range(0, 100, 12)
type(range1)
# <class 'range'>

range1
# range(0, 100, 12)

listr = list(range(0, 100, 12))  # 这构造了一个列表
print(listr)
# [0, 12, 24, 36, 48, 60, 72, 84, 96]

# Range (Start, Stop, Increment)
# range(0,5,1) 表示从 '0' 开始，每次增加1，顺序生成整数直到5（但不包括5）

list(range(0, 5, 1))
# [0, 1, 2, 3, 4]

# range(0,5,1) 与 range(0,5) 相同。默认情况下，increment 为 1
list(range(0, 5))
# [0, 1, 2, 3, 4]
```

## 教程 2.3.5 字典

字典将数据值存储在键:值对中。字典可以嵌套。本节对于完成本书中的教程/练习是可选的。

```python
# 创建一个包含索引 'brand'、'model'、'year' 的字典
dict1 = {'brand': 'hyundai', 'model': 'i10', 'year': 2011}
print(dict1)
# {'brand': 'hyundai', 'model': 'i10', 'year': 2011}

dict1['brand']  # 这里键是 'brand'；数据值是 'hyundai'
# 'hyundai'

dict1['model']
# 'i10'

dict1['year'] = 2021  # 字典是可变的
print(dict1)
# {'brand': 'hyundai', 'model': 'i10', 'year': 2021}

# 创建一个二维字典
vegPrices = {
    'itemNo': [1, 3, 4, 8, 10],
    'itemName': ['oranges', 'apples', 'bananas', 'peaches', 'grapes'],
    'unitPrice': [3.5, 2.5, 4, 4, 2.5],
    'unitQty': [1, 1, 1, 1, 1]
}
print(vegPrices)
# {'itemNo': [1, 3, 4, 8, 10],
# 'itemName': ['oranges', 'apples', 'bananas', 'peaches', 'grapes'],
# 'unitPrice': [3.5, 2.5, 4, 4, 2.5], 'unitQty': [1, 1, 1, 1, 1]}

len(vegPrices)
# 4
len(vegPrices['itemNo'])
# 5
```

## 教程 2.3.6 集合操作

注意：本节对于完成本书中的教程/练习是可选的。

```python
# 集合是无序的，不能更新
set1 = {'tomato', 'beans', 'carrot'}
set1[0]
# TypeError: 'set' object is not subscriptable
set1[1] = 'tomato'
# TypeError: 'set' object does not support item assignment

# 计算集合中元素的数量
len(set1)
# 3

# 集合中不存储重复元素
set2 = {1, 5, 7, 9, 3, 1}
print(set2)
# {1, 3, 5, 7, 9}  # 注意项目 '1'：重复项不被存储

# 集合项目可以是不同的数据类型
set3 = {'tomato', 1, True, 40.4}

# 集合操作
set1 = {'tomato', 'beans', 'carrot'}
set2 = {1, 5, 7, 9, 3, 1}
set2.union(set3)  # 集合并集
# {1, 3, 40.4, 5, 7, 9, 'tomato'}

set4.intersection(set1)  # 集合交集
# {'beans', 'carrot', 'tomato'}

set4.difference(set1)  # 集合差集
# {1, 3, 5, 7, 9, 40.4}
```

## 2.4 控制流

### 控制流语句

控制流语句基于以下原则工作——(a) 做出逻辑决策，(b) 根据决策，决定接下来应该执行哪组语句。以下是 Python 中的控制流语句。

- if-else elif 语句用于决策
  ```python
  if condition:
      如果条件为真则执行的语句块
  elif condition:
      如果条件为真则执行的语句块
  else:
      如果条件为真则执行的语句块
  ```
- for 循环用于迭代
  ```python
  for variable in range(start, stop, step):
      如果条件为真则执行的语句块
  ```
- while condition:
  ```python
  如果条件为真则执行的语句块
  ```

### 缩进

缩进是指代码行前的空格。Python 使用缩进来识别控制结构（if、for、while）、函数定义等下的代码块。如果缩进不正确，Python 将抛出错误。

### 打破控制流

Python 支持以下语句来打破控制流语句：

- continue 语句
- break 语句
- pass 语句。

## 教程 2.4.1 控制流 - 入门示例

让我们通过演示熟悉两个不同的控制流语句。解释将在后续教程中提供。

```python
# if 示例
x, y = 20, 10
if x > y:
    print('the bigger number is x')
# the bigger number is x

# for 示例
for x in range(4):
    print(x)
# 0  1  2  3
```

## 教程 2.4.2 if

这是一个重要的构造。
下面的 if 语句中评估了逻辑表达式 x > y。如果结果为 True，则执行 print 语句。条件 'x>y' 后的 ':' 表示 'if 块' 语句紧随其后。你可以使用多个语句，所有这些语句必须具有相同的缩进。

```python
x, y = 20, 10
if x > y:
    print('the bigger number is x')
# the bigger number is x
```

在下面的示例中，第二个 print 语句必须与第一个语句缩进相同的空格。如果第二个语句在 if 块之外，那么它必须与 if 具有相同的缩进。

```python
if x > y:
    print('the bigger number is x')
        print("... indentation error!")
# *** IndentationError: unexpected indent
```

在下面的示例中，第二个 print 语句必须与第一个语句缩进相同的空格。如果第二个语句在 if 块之外，那么它必须与 if 具有相同的缩进。

```python
if x > y:
    print('the bigger number is x')
    print("... indentation error!")
# *** IndentationError: unindent does not match any outer indentation
```

下面的示例显示第二个 print 语句在 if 块之外。这是可以的。

```python
if x > y:
    print('the bigger number is x')
print("... we are outside the if block!")
# the bigger number is x
# We are outside the if block!
```

## 教程 2.4.3 if ... else ... 示例

下面的 if 语句中评估了逻辑表达式 x > y。如果结果为 True，则执行第一个 print 语句。否则，执行第二个 print 语句。

```python
x, y = 10, 10
if x > y:
    print('the bigger number is x')
else:
    print('the bigger number is y / x and y are equal')
# the bigger number is y / x and y are equal
```

## 教程 2.4.4 if ... elif ... else ... 示例

下面的 if 语句中评估了逻辑表达式 x > y。如果结果为 True，则执行第一个 print 语句，然后打印 'job over'。否则，检查 'elif' 条件。如果结果为 True，则执行第二个 print 语句，然后打印 'job over'。如果 elif 的结果为 False，则执行第三个 print 语句，然后打印 'job over'。

```python
x, y = 10, 20
if x > y:
    print('the bigger number is x')
elif y > x:
    print('the bigger number is y')
else:
    print('x and y are equal')
print('job over')
# x and y are equal
# job over
```

## 教程 2.4.5 嵌套 if

我们可以将一个 if 语句块嵌套在另一个 if 语句块中，以此类推，并逐级缩进。

```python
x = 40
if x > 0:
    print('x is a positive number')
    if x % 7 == 0:
        print('and divisible by 7')
    else:
        print('but not divisible by 7')
# x is a positive number
# but not divisible by 7
```

## 教程 2.4.6 pass（在 if 语句中使用的动词）

这是一个重要的结构。Pass 意味着什么都不做。在 for 和 while 循环中，等效的结构是 'continue'。

```python
a = 33
b = 34
if b > a:
    pass
```

## 教程 2.4.7 带有 range 的 for 循环

这是一个重要的结构。for 循环在遍历一个序列（range、字符串、列表、元组、集合或字典键/值）时，会重复执行一个代码块。在下面的示例中，`print(x)` 被重复执行了 6 次。

```python
for x in range(4):
    print(x)
# 0
# 1
# 2
# 3
```

## 教程 2.4.8 带有 range (start, stop, step) 的 for 循环

range 的参数是 (start, stop, step)。当达到 'stop' 或超过它时，循环终止。

```python
for x in range(0, 12, 4):
    print(x)
# 0
# 4        <- (0+4)
# 8        <- (0+4+4)
```

步长可以是负数，如下所示

```python
for x in range(12, 4, -3):
    print(x)
# 12
# 9          <- 12-3
# 6          <- 12-3-3
```

## 教程 2.4.9 带有字符串的 for 循环

```python
for x in 'mango':
    print(x)
# m
# a
# n
# g
# o
```

## 教程 2.4.10 带有列表、元组、集合的 for 循环

注意：- 本节对于完成本书中的教程/练习是可选的。

```python
# 遍历列表中的元素
list1 = ['books', 'pen', 'pencil']
for x in list1: print(x)
# books
# pen
# pencil

tuple1 = ('books', 'pen', 'pencil')
for x in tuple1: print(x)

set1 = {'books', 'pen', 'pencil'}
for x in tuple1: print(x)
```

## 教程 2.4.11 break 和 continue

这是一个重要的结构。当遇到 'break' 时，for 循环终止。

```python
list1 = ['books', 'pen', 'pencil', 'eraser']
for x in list1:
    if x == 'pencil':
        break
    print(x)
# books
# pen
```

当遇到 continue 时，代码块中后续的语句不会被执行；控制权跳转到下一次迭代。它类似于 if 语句中的 'pass' 动词。在下面的示例中，当遇到元素 'pen' 时，会遇到 'continue'。控制权跳转到下一次迭代，而不打印 'pen'。

```python
list1 = ['books', 'pen', 'pencil', 'eraser']
for x in list1:
    if x == 'pen':
        continue
    print(x)
# books
# pencil
# eraser
```

## 教程 2.4.12 列表推导式

数据分析专业人士经常使用这种方法。

```python
# 定义 list1
list1 = ['tomato', 'beans', 'carrot', 'beans']
print(list1)
# ['tomato', 'beans', 'carrot', 'beans']

# 获取列表中所有包含字母 'o' 的元素
list2 = [i for i in list1 if 'o' in i]
print(list2)
# ['tomato', 'carrot']

# 获取列表中所有等于 'beans' 的元素
list3 = [i for i in list1 if i == 'beans']
print(list3)
# ['beans', 'beans']

# 所有能被 7 整除的数字列表
list4 = [i for i in range(0,100,1) if i%17 == 0]
print(list4)
# [0, 17, 34, 51, 68, 85]
```

## 教程 2.4.13 遍历字典

注意：- 本节对于完成本书中的教程/练习是可选的。

```python
# 定义字典 vegPrices，包含 5 个键：
# itemNo, itemName, unitPrice 和 unitQty
vegPrices={'itemNo':    [1, 3, 4, 8, 10],
          'itemName': ['oranges','apples','bananas','peaches','grapes'],
          'unitPrice': [3.5, 2.5, 4, 4, 2.5],
          'unitQty':   [1, 1, 1, 1, 1]}

# 打印键
for i in vegPrices.keys():
    print(i)
# itemNo
# itemName
# unitPrice
# unitQty

# 打印值
for i in vegPrices.values():
    print(i)
# [1, 3, 4, 8, 10]
# ['oranges', 'apples', 'bananas', 'peaches', 'grapes']
# [3.5, 2.5, 4, 4, 2.5]
# [1, 1, 1, 1, 1]

# 打印键和值
for i in vegPrices.keys(), vegPrices.values():
    print(i)

# dict_keys(['itemNo', 'itemName', 'unitPrice', 'unitQty'])
# dict_values([[1, 3, 4, 8, 10], ['oranges', 'apples', 'bananas',
'peaches', 'grapes'], [3.5, 2.5, 4, 4, 2.5], [1, 1, 1, 1, 1]])
```

## 教程 2.4.14 while 循环

注意：- 本节对于完成本书中的教程/练习是可选的。
While 循环类似于 for 循环。区别在于条件检查是在执行之前完成的。在下面的示例中，在进入下面的语句块之前会检查 'i' 的值。如果 i 小于 5，则执行代码块；否则，while 循环终止。

```python
i = 0
while i < 5:
    print(i)
    i += 1
# 0
# 1
# 2
# 3
# 4
```

## 2.5 函数和库

函数接受一组由 ',' 分隔的参数。参数（或实参）紧跟在函数名后面，包含在括号 () 中。所有 Python 函数都返回一个值。Python 库提供了大量函数。或者，我们也可以定义自己的函数。

## 教程 2.5.1 函数和库 – 入门示例

```python
x = [7, 3, 3, 5, 3, 4, 6, 0, 6, 8, 3, 3, 5, 3, 4, 3, 3, 5, 3, 4]
```

让我们从一个常用的库开始 - 'statistics'。这个库包含许多可供所有 Python 用户使用的函数。我们需要将库导入到我们的编程环境中。让我们试试 'mode' 函数。它计算分布的统计“众数”。函数的参数在括号 () 中提供，紧跟在函数名后面。每个参数用逗号分隔。'mode' 函数接受一个参数——一个数字列表。

```python
from statistics import mode
mod = mode(x)
print ('mode is', mod)
# mode is 3
```

## 教程 2.5.2 定义你的函数

```python
# 编写一个函数，返回给定数字的平方
def square(x):
    return x * x

# 调用 'square'，传入具有适当数据类型的参数
square(3)
# 9

# 编写一个函数，返回立体的体积
def volume(l,b,h):
    return l * b * h
```

调用函数 volume，传入顺序和数据类型匹配的所需参数（实参）。这里，参数是 length=2；breadth=3；height=4；都是整数。（注意，使用数组或复杂结构时，参数的大小也必须匹配）

```python
print ('volume =>', volume(2,3,4))
# 24
```

## 教程 2.5.3 lambda - 无名函数

Lambda 函数是 Python 独有的。这个函数没有名字。像任何其他 Python 函数一样，lambda 接受多个参数（实参）并返回一个输出。区别在于 lambda 函数只能计算一个表达式。

```python
# 将 lambda 函数对象存储在变量 'volume' 中
volume = lambda l, b, h : l * b * h
# 将 'volume' 用作函数
print(volume(3, 4, 5))
# 60
```

## 教程 2.5.4 常用的内置库函数

让我们看看标准函数，如 abs、chr、format、int、input、len、max、min、pow、round、sum、type

```python
abs(-100)           # 100
int(3.1416)         # 3
round(3.1416,2)     # 3.14   #将结果四舍五入到2位小数
pow(2,10)           # 1024   (幂函数: 2^10 = 1024)
```

函数 max、min、sum 不言自明。

函数 'len' 返回列表、元组、集合、字典中的项目数量；数据集中的行数等。

```python
x = [7, 3, 3, 5, 3, 4, 6, 0, 6, 8, 3, 3, 5, 3, 4, 3, 3, 5, 3, 4]
len(x)  # 20
```

```python
# format: 对齐（调整）、逗号分隔符、符号等
format(1380004385, ',')
# '1,380,004,385'
```

```python
# input: 提示输入字符串
x = input('Enter your name:'); print('Hello, ' + x)
# Enter your name:X
# Hello, X
```

注意：- 以下关于 'chr' 的教程对于完成本书中的教程/练习是可选的。

```python
# chr: 返回整数在 Unicode 表示法中的字符值
for i in range(2309,2362): print(chr(i))  # अ, आ, इ, ई,...,झ, ञ, स, ह
for i in range(48,123): print(i,chr(i))  # 0..9, A..Z, a..z, 特殊字符
```

## 教程 2.5.5 数学库

`math` 和 `cmath`（复数数学）库提供了多种数学函数。
`math` 库内置了向上/向下取整、组合/排列、最小公倍数/最大公约数、幂运算；双曲函数；对数函数；三角函数；特殊函数以及数学常数等功能。让我们来看一些常见的 `math` 函数：

```python
import math
math.sqrt(829921)   # 911.0
math.ceil(73.27)    # 74
math.floor(73.27)   # 73
math.pow(2,10)      # 1024
```

## 教程 2.5.6 日期时间

```python
import datetime
now = datetime.datetime.now()
print ("Current date and time : ")
print (now.strftime("%Y-%m-%d %H:%M:%S"))
# Current date and time :
# 2021-11-16 01:02:32

import time
s = time.time()
print(s)
# 1637004821.3311868
```

## 教程 2.5.7 随机数

请参阅 Numpy 部分关于生成随机数的内容。

## 教程 2.5.8 高级字符串函数

注意：本节对于完成本书中的教程/练习是可选的。

```python
s  = "on May 11 1997, in midtown Manhattan, IBM's Deep Blue \nbeat the reigning world champion, Gary Kasparov, in a six-game match.\nCritics question the worth of research into computer chess. \nMIT linguist Noam Chomsky has said that \na computer program's beating a grandmaster at chess in 1997 is about as\ninteresting as a bulldozer winning an Olympic weight-lifting competition\nDeep Blue is indeed a bulldozer of sorts--its 256 parallel processors\nenable it to examine 200 million possible moves per second and to \nlook ahead as many as fourteen turns of play."
```

## 2.5 函数与库

```python
s.find('computer')   # 167
s.find('www')        # -1 表示未找到
s.count('as')        #  7
# 按空格分隔解析为单词列表
listk=list(set(s.split(' ')))
print(listk)
'''
['match.Critics', 'processorsenable', 'champion,', 'Kasparov,', ... ,
'Gary', 'per', 'possible', 'winning', 'indeed']
'''

listk.sort() # 对单词列表进行排序
'''
['11', '1997', '1997,', '200', '256', ...,
'to', 'turns', 'weight-lifting', 'winning', 'world', 'worth']
'''
print(listk)

len(listk)   # 有多少个单词？ 71
# 单词计数
for i in listk: print(i, s.count(i)) # 单词计数
'''
11 1
1997 2
...
the 2
to 4
turns 1
weight-lifting 1
winning 1
world 1
worth 1
...
'''
```

## 教程 2.5.9 正则表达式库

注意：本节对于完成本书中的教程/练习是可选的。

正则表达式允许我们匹配文本字符串，例如字符和单词，并从给定文本中提取字符串模式。在这个例子中，我们考虑在“高级字符串函数”教程中使用的字符串 `s`。

```python
import re
# 定位子字符串 'IBM' 的第一次出现
x = re.search("IBM",s)
print(x) # <re.Match object; span=(38, 41), match='IBM'>
x.span() # (38, 41)

# 定位第一个空白字符
re.search('\s',s) #<re.Match object; span=(2, 3), match=' '>

re.findall("the", s) # ['the', 'the'] - 列出两次出现

# 列出由'空格字符'分隔的项目
re.split('\s',s)
# >> ['on', 'May', '11',..., 'turns', 'of', 'play.']

re.sub("\s", ",", s) # 将空白字符替换为逗号
# on,May,11,... ,turns,of,play."

# 将前两个空白字符替换为 #
re.sub("\s", "#", s,2) # "on#May#11 1997..."
```

## 2.6 Pandas

Pandas 是一个强大、灵活且易于使用的开源数据分析和操作工具，构建在 Python 编程语言之上。Pandas 可以访问多种文件格式，例如 CSV（逗号分隔值）、Excel、JSON、HTML、固定格式的平面文件、分隔值的平面文件、剪贴板、SQL、Parquet（列式存储）、Pickle（用于序列化/反序列化对象以进行并行处理）、Google BigQuery、ORC、SAS、SPSS 和 STATA。Pandas DataFrame 是一个二维（2D）数据结构，类似于电子表格，包含行和列。Pandas 项目旨在成为**任何语言中最强大、最灵活的开源数据分析/操作工具**。Pandas 得到了全球充满活力的社区的积极支持，他们为开源 pandas 的实现做出了重大贡献。Pandas 社区专家通过 Stack Overflow 提供了巨大的支持。

话虽如此，但需注意，以下部分仅旨在对 pandas 的世界进行简单介绍，以帮助我们阅读本书——不多也不少！您可以参考 [https://pandas.pydata.org/](https://pandas.pydata.org/) 获取详细信息。

## 教程 2.6.1 pandas - 探索 'iris' 数据集

```python
# 导入库 seaborn。
# 参考：https://seaborn.pydata.org/
import seaborn as sb

# 使用 seaborn 库的 load_dataset 方法读取 iris 数据文件。
# 将其保存在 pandas DataFrame 'pdf' 中。
pdf = sb.load_dataset('iris')

# 检查 'pdf' 的数据类型。
type(pdf)
# pandas.core.frame.DataFrame

# 检查 'pdf' 的维度 - 行数，列数)
pdf.shape
# (150, 5)

pdf.columns   # 列出列名
#['sepal_length', 'sepal_width', 'petal_length', 'petal_width','species']

# 打印 DataFrame 的摘要 - 列、数据类型、非空计数
pdf.info()
#
'''
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 150 entries, 0 to 149            -> 150 行
Data columns (total 5 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   sepal_length      150 non-null    float64
 1   sepal_width       150 non-null    float64
 2   petal_length      150 non-null    float64
 3   petal_width       150 non-null    float64
 4   species           150 non-null    object 
dtypes: float64(4), object(1)
'''
```

数值数据的描述性统计 - 集中趋势、离散程度等，排除 'NaN'（非空）值

```python
pdf.describe()
#
'''
        sepal_length  sepal_width  petal_length  petal_width
count    150.000000   150.000000    150.000000   150.000000
mean       5.843333     3.057333      3.758000     1.199333
std        0.828066     0.435866      1.765298     0.762238
min        4.300000     2.000000      1.000000     0.100000
25%        5.100000     2.800000      1.600000     0.300000
50%        5.800000     3.000000      4.350000     1.300000
75%        6.400000     3.300000      5.100000     1.800000
max        7.900000     4.400000      6.900000     2.500000
'''
```

```python
#
# 打印每列的数据类型
pdf.dtypes
#
'''
sepal_length    float64
sepal_width     float64
petal_length    float64
petal_width     float64
species         object
dtype: object
'''
```

```python
#
# 打印前两行
pdf.head(2) # 打印 DataFrame 的前 2 行
'''
   sepal_length  sepal_width  petal_length  petal_width species
0           5.1          3.5           1.4          0.2  setosa
1           4.9          3.0           1.4          0.2  setosa
'''
```

```python
# 打印最后两行
pdf.tail(2) # 打印 DataFrame 的最后 2 行
#
'''
    sepal_length  sepal_width  petal_length  petal_width    species
148          6.2          3.4           5.4          2.3  virginica
149          5.9          3.0           5.1          1.8  virginica
'''
```

```python
#
pdf.species # 访问 species 列；等同于 pdf['species']
pdf['species'] # 访问 species 列；等同于 pdf.species
#
'''
0 setosa
1 setosa
..
149 virginica
Name: species, Length: 150, dtype: object
'''
```

## 教程 2.6.2 pandas - 访问行/列的子集

`iloc` 和 `loc` 可用于对 pandas 数据框进行子集选择。这里将讨论两者。不过，`iloc` 更常用。
使用 `iloc` 对 pandas 数据框进行子集选择的通用方法是 `pdf.iloc[r1:r2,[c1,c2]]`，其中选择行 `{r1 .. (r2-1)}`，然后从中选择列 `c1` 和 `c2`。

```python
# 使用 seaborn 库的 load_dataset() 方法加载 iris 数据
import seaborn as sb
pdf=sb.load_dataset('iris')
#
pdf.iloc[0:2,[1,3]] # 两行 = 第0行，第1行；第1列和第3列
```

## 教程 2.6.3 pandas - 筛选，访问数据子集

```
# 使用 seaborn 库的 load_dataset() 方法加载 iris 数据集
import seaborn as sb
pdf=sb.load_dataset('iris')

# 筛选-1：布尔值
pdf.species == 'setosa'
# 为 150 行中的每一行返回 True 或 False
'''
0       True
1       True
...
148    False
149    False
Name: species, Length: 150, dtype: bool
'''
```

```
# 筛选-2：基于逻辑条件选择一组行
pdf[pdf.species == 'setosa']
# 筛选-3：基于逻辑条件选择一组行
pdf[pdf['species'] == 'setosa'] # 筛选，与上面相同
```

| sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| .. | ... | ... | ... | ... | ... |
| 47 | 4.6 | 3.2 | 1.4 | 0.2 | setosa |
| 48 | 5.3 | 3.7 | 1.5 | 0.2 | setosa |
| 49 | 5.0 | 3.3 | 1.4 | 0.2 | setosa |

```
# 筛选-4：基于多个条件选择一组行
# 获取 species 为 setosa 或 versicolor 的所有行
pdf[(pdf['species']=='setosa') | (pdf['species']=='versicolor')]
```

| sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| .. | ... | ... | ... | ... | ... |
| 97 | 6.2 | 2.9 | 4.3 | 1.3 | versicolor |
| 98 | 5.1 | 2.5 | 3.0 | 1.1 | versicolor |
| 99 | 5.7 | 2.8 | 4.1 | 1.3 | versicolor |

[100 行 x 5 列]

```
# 筛选-5：基于不等式条件选择一组行
pdf[pdf.sepal_length > 7.5]
```

| sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|
| 105 | 7.6 | 3.0 | 6.6 | 2.1 | virginica |
| 117 | 7.7 | 3.8 | 6.7 | 2.2 | virginica |
| 118 | 7.7 | 2.6 | 6.9 | 2.3 | virginica |
| 122 | 7.7 | 2.8 | 6.7 | 2.0 | virginica |
| 131 | 7.9 | 3.8 | 6.4 | 2.0 | virginica |
| 135 | 7.7 | 3.0 | 6.1 | 2.3 | virginica |

## 教程 2.6.4 pandas - 排序

```
import seaborn as sb
pdf=sb.load_dataset('iris')
pdf.columns
```

```
'''
'sepal_length', 'sepal_width', 'petal_length', 'petal_width', 'species'
'''
```

```
# 排序可以是升序或降序，并支持多个排序键
pdf.sort_values('species',ascending=False)
pdf.sort_values(['species','sepal_length'],ascending=False)
pdf.sort_values(['species','sepal_length','sepal_width'],ascending=True)
```

| sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|
| 13 | 4.3 | 3.0 | 1.1 | 0.1 | setosa |
| 8 | 4.4 | 2.9 | 1.4 | 0.2 | setosa |
| 38 | 4.4 | 3.0 | 1.3 | 0.2 | setosa |
| .. | ... | ... | ... | ... | ... |
| 135 | 7.7 | 3.0 | 6.1 | 2.3 | virginica |
| 117 | 7.7 | 3.8 | 6.7 | 2.2 | virginica |
| 131 | 7.9 | 3.8 | 6.4 | 2.0 | virginica |

## 教程 2.6.5 变量之间的相关性（使用 pandas 函数）

```
# pandas 相关性，四舍五入到 2 位小数
round(pdf.corr(),2)
```

| | sepal_length | sepal_width | petal_length | petal_width |
|---|---|---|---|---|
| sepal_length | 1.00 | -0.12 | 0.87 | 0.82 |
| sepal_width | -0.12 | 1.00 | -0.43 | -0.37 |
| petal_length | 0.87 | -0.43 | 1.00 | 0.96 |
| petal_width | 0.82 | -0.37 | 0.96 | 1.00 |

## 2.7 Numpy

### NumPy 基础

NumPy 是 Numerical Python 的缩写。NumPy 是 Python 科学计算的基础包。作为一个 Python 库，它提供了一个多维数组对象、多种派生对象（如掩码数组和矩阵）以及一组用于快速数组操作的例程。这些操作包括数学运算、逻辑运算、形状操作、排序、选择、I/O（输入/输出）、离散傅里叶变换、基础线性代数、基本统计操作、随机模拟以及其他各种功能。详情请参考 https://numpy.org/doc/stable/user/。

NumPy 是一个由众多贡献者共同开发的社区驱动型开源项目。以下部分的目标仅限于提供一个通往 NumPy 世界的窗口，以帮助我们理解本书后续内容。

### 教程 2.7.1 NumPy - 生成随机数

让我们从 NumPy 一个流行但简单的应用开始 - 使用 numpy 库函数生成随机数

```
# 获取一个 0 到 1 范围内的随机小数
import numpy as np
np.random.rand()  # 0.44117932776647417

# 获取一个 0 到 100 范围内的随机整数
np.random.randint(100)  # 62

# 创建一个 3*5 的随机整数数组
x = np.random.randint(100, size=(3, 5))
print(x)
'''
[[98 62 99 42 23]
 [31 94 48 71 69]
 [ 2 10 46  9  5]]
'''
```

### 教程 2.7.2 NumPy - 使用数据枚举创建 ndarray

ndarray 数组是一个对象。在 ndarray 中，每一列必须是相同的数据类型。在下面的示例中，数组包含字符串、整数、浮点数和布尔值。所有这些列都将被存储为 'string' 类型

```
import numpy as np
a1 = np.array(['a','b','c',1,2.5,True])
a1.dtype    # dtype('U32')
# 'a1' 中的项目被存储为大小 <= 32 个字符的 unicode 字符串
a1.ndim     # 1          # 1 维
a1.shape    # (6,)        # 6 行
```

### 教程 2.7.3 NumPy - 使用 zeros, ones, arrange 创建 ndarray

这是创建指定维度 NumPy 数组的常用方法

```
import numpy as np
np.ones(5)  #([1., 1., 1., 1., 1.])
```

```
np.zeros((2, 9))
# array([[0., 0., 0., 0., 0., 0., 0., 0., 0.],
# [0., 0., 0., 0., 0., 0., 0., 0., 0.]])

x = np.arange(10)
x    # ([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```

### 教程 2.7.4 NumPy - 访问数组元素 / 子集选择

numpy 中子集选择的通用方法是：Xarray [r1:r2, c1:c2]，其中将选择 r1.. (r2-1) 行；c1..(c2-1) 列。（注意 NumPy 子集选择类似于 pandas DataFrame 子集选择的 iloc 命令语法。使用 'iloc' 进行 pandas 数据框子集选择的通用方法是 pdf.iloc[r1:r2,[c1,c2]]，其中从行 {r1 .. (r2-1)} 中选择，然后选择列 c1 和 c2。numpy 方法允许选择一'范围'的列。请注意区别并尽量避免混淆）

```
import numpy as np
a2 = np.array([[1,2,3,4,5], [6,7,8,9,10],['a','b','c','d','e']])

a2[0, 4]   # 5 (单元格 行:0, 列 4 中的元素)
a2[2, 0]   # a (单元格 行:3, 列 1 中的元素)
a2[1:3,]   # 选择第 1 行和第 2 行的所有元素
# ...
array([['6', '7', '8', '9', '10'],
       ['a', 'b', 'c', 'd', 'e']], dtype='<U11')
...
# 选择 (行 1 到 2 和列 2 到 3) 下的所有元素
a2[0:2,2:4]
# ...
array([['3', '4'],
       ['8', '9']], dtype='<U11')
...
```

### 教程 2.7.5 NumPy - 子集选择中设置索引的规则

```
import numpy as np
a3 =          np.array(['a','b','c','d','e'])
# 数组索引位置  0   1   2   3   4
# 数组索引位置 -5  -4  -3  -2  -1

# 选择位置 2, 3 的元素；不选择第 4 个元素
a3[2:4]   # ['c' 'd']

# 选择位置 -4, -3, -2 的元素
print(a3[-4:-1])   # ['b' 'c' 'd']
```

```
# 选择从位置 '0' 开始，直到但不包括 '6' 的元素
# 以步长 2 遍历（即 0, 2, 4）
print(a3[0:6:2])   # ['a' 'c' 'e']

# 选择位置 '5' 以下的元素
print(a3[:5])   # ['a' 'b' 'c' 'd' 'e']
print(a3[:99])  # ['a' 'b' 'c' 'd' 'e']  - 如上所述

# 选择从位置 '3' 开始的元素
print(a3[3:])   # ['d' 'e']
```

### 教程 2.7.6 NumPy - 如何复制数组

```
a4 = np.array([1, 2, 3, 4, 5])
x = a4
```

这种方法不推荐。对 a4 的更改会影响 x。但是，对 x 的更改不会影响 a4

```
a4[0] = 666   # a4 已更改
x             # [666, 2, 3, 4, 5] -> a4 的更改影响了 'x'
```

使用 copy() 方法复制数组，例如 y = a4.copy()。然后 y 拥有数据。对 a4 的更改不会影响 y

```
a4 = np.array([1, 2, 3, 4, 5])
y = a4.copy()
a4[0] = 666
y             # [1, 2, 3, 4, 5] -> a4 的更改不会影响 'y'
```

### 教程 2.7.7 NumPy - 筛选

```
import numpy as np
a8 = np.array([10,20,30,40,50,60,70,80,90,100])

filter1 = a8 > 40
a8[filter1]           # [ 50,  60,  70,  80,  90, 100]

filter2 = (a8 > 40) & (a8 < 70)
a8[filter2]           # [50, 60]

filter3 = (a8 < 20) | (a8 > 70)
a8[filter3]           # [ 10,  80,  90, 100]
```

假设我们有多种数据类型的项目 - bool, int, float, str。它们都将被指定为存在的最高数据类型 - 'str'

```
a9 = np.array([1,2,3,4,5,6,7,8,9,10,'a','b','c','d','e',
               11.0,12.0,13.0,14.0,15.0,True,False,True,False])
```

## 教程 2.7.8 NumPy 函数 - 集合、均值、中位数、标准差、四舍五入

注意：本节对于完成本书中的教程/练习是可选的。

```python
import numpy as np
x = [7, 3, 3, 5, 3, 4, 6, 0, 6, 8, 3, 3, 5, 3, 4, 3, 3, 3, 5, 3, 4]
mea = np.mean(x)
med = np.median(x)
print ('mean is', mea, 'median is',med)
# mean is 4.05 median is 3.5
```

均值和中位数函数可作为 NumPy 函数使用；NumPy 中没有众数函数。要计算众数，请参阅“函数与库”。

```python
# np.max, np.std(l) ...
# np.round, np.fix, np.ceil, np.floor, np.trunc ...

# 三角函数 / 双曲函数
import numpy as np
h = np.array([1, 2, 3, 4, 5, 6, 7, 8])
np.round(np.tanh(h),3)  # 双曲正切，四舍五入到3位小数
# ([0.762, 0.964, 0.995, 0.999, 1.   , 1.   , 1.   , 1.   ])

# 一维数组的集合操作
s1 = np.array([1, 2, 3, 4, 5, 6, 7, 8])
s2 = np.array([2, 4, 6, 8])
np.union1d(s1,s2)        # [1, 2, 3, 4, 5, 6, 7, 8]

np.intersect1d(s1,s2) # [2, 4, 6, 8]
```

## 教程 2.7.9 NumPy - 展平（重塑为一维）

```python
import numpy as np
a6 = np.array([[1,2,3,4], [5,6,7,8],['a','b','c','d']])
a6
#
array([['1', '2', '3', '4'],
       ['5', '6', '7', '8'],
       ['a', 'b', 'c', 'd']], dtype='<U11')
#
a6.reshape(-1)    #reshape(-1) 返回一维数组
#
array(['1', '2', '3', '4', '5', '6', '7', '8', 'a', 'b', 'c', 'd'],
      dtype='<U11')
#
a6.flatten()      #flatten 返回一维数组；与 reshape(-1) 相同
a6.flatten('C')   #按列展平，这是默认选项
a6.flatten('F')   #按行展平
#
array(['1', '5', 'a', '2', '6', 'b', '3', '7', 'c', '4', '8', 'd'],
      dtype='<U11')
```

## NumPy—进阶

本节的学习对于完成本书中的教程/练习是可选的。

## 教程 2.7.10 NumPy 进阶 - ndarray 重塑；维度从 MN 到 PQ

我们可以将一个 M x N 的数组重塑为任何形状 P x Q，只要所有元素都被完全覆盖（MN = PQ）。请注意，元素是按行优先填充的。

```python
import numpy as np
a2 = np.array([[1,2,3,4,5], [6,7,8,9,10],['a','b','c','d','e']])
a2
#
array([['1', '2', '3', '4', '5'],
       ['6', '7', '8', '9', '10'],
       ['a', 'b', 'c', 'd', 'e']], dtype='<U11')
# 从 3行 x 5列 重塑为 5行 x 3列
a5 = a2.reshape(5,3)
a5
#
array([['1', '2', '3'],
       ['4', '5', '6'],
       ['7', '8', '9'],
       ['10', 'a', 'b'],
       ['c', 'd', 'e']], dtype='<U11')
#
# 请注意，在上面的例子中，元素是按行优先填充的
#
```

## 教程 2.7.11 NumPy 进阶 - ndarray 重塑；维度从 MN 到 PQR

我们可以将一个 M x N 的数组重塑为任何形状 P x Q x R，只要所有元素都被完全覆盖（MN = PQR）。请注意，元素是按行优先填充的。

```python
import numpy as np
a6 = np.array([[1,2,3,4], [5,6,7,8],['a','b','c','d']])
a6
#
array([['1', '2', '3', '4'],
       ['5', '6', '7', '8'],
       ['a', 'b', 'c', 'd']], dtype='<U11')
# 从 3行 x 4列 重塑为 2 x 2 x 3
a7 = a6.reshape(2,2,3)
# 请注意，内部维度是优先填充的
a7
#
array([[['1', '2', '3'],
        ['4', '5', '6']],

       [['7', '8', 'a'],
        ['b', 'c', 'd']]], dtype='<U11')
#
a8 = np.array([[1,2,3,4,5], [6,7,8,9,10],
       ['a','b','c','d','e'], [11.0,12.0,13.0,14.0,15.0]])
a9 = a8.reshape(5,2,2)
a9
#
array([[['1', '2'],
        ['3', '4']],
       [['5', '6'],
        ['7', '8']],
       [['9', '10'],
        ['a', 'b']],
       [['c', 'd'],
        ['e', '11.0']],
       [['12.0', '13.0'],
        ['14.0', '15.0']]], dtype='<U32')
#
```

## 教程 2.7.12 NumPy 进阶 - ndarray 搜索

```python
import numpy as np
sa = np.array([1,4,5,6,7,2,3,10,8,9,11.5,12.8,13.1,14.6,15.7])

np.where(sa == 6)    # '6' 在数组 'sa' 中的什么位置？
# array([3])

np.where(sa == 11.5) # '11.5' 在数组 'sa' 中的什么位置？
# array([10])
```

## 教程 2.7.13 NumPy 进阶 - 简单排序

numpy 的排序函数提供了许多选项。为了性能，你甚至可以指定排序算法 - 'quicksort'（快速排序）, 'heapsort'（堆排序）, 'mergesort'（归并排序）, 'timsort'（时间排序）。然而，我们这里只探讨几个选项。

```python
import numpy as np

# 示例-1
sa = np.array([1,4,5,6,7,2,3,10,8,9,11.5,12.8,13.1,14.6,15.7])
sa.dtype    # dtype('float64')
np.sort(sa) # 数字顺序
#
array([ 1. ,  2. ,  3. ,  4. ,  5. ,  6. ,  7. ,  8. ,  9. , 10. , 11.5,
       12.8, 13.1, 14.6, 15.7])
#
# 示例-2
sb = np.array([1,4,5,6,7,2,3,10,8,9,'c','d','e','a','b',
              11.0,12.0,13.0,14.0,15.0])
sb.dtype    # dtype('<U32')
np.sort(sb) # 字符串顺序
#
array(['1', '10', '11.0', '12.0', '13.0', '14.0', '15.0', '2', '3', '4',
       '5', '6', '7', '8', '9', 'a', 'b', 'c', 'd', 'e'], dtype='<U32')
```

## 教程 2.7.14 NumPy 进阶 - 按维度排序

```python
import numpy as np
sd  = np.array([1,4,5,6,7,2,3,10,8,9,11.5,12.8,13.1,14.6])
len(sd) #14
sd1 = sd.reshape(2,7) # sd1 是一个有2行7列的数组
sd1
#
array([[ 1. ,  4. ,  5. ,  6. ,  7. ,  2. ,  3. ],
       [10. ,  8. ,  9. , 11.5, 12.8, 13.1, 14.6]])
```

```python
# 排序示例-1：按行排序 {这是默认方法}
np.sort(sd1, axis=0)
#
array([[ 1. ,  4. ,  5. ,  6. ,  7. ,  2. ,  3. ],
       [10. ,  8. ,  9. , 11.5, 12.8, 13.1, 14.6]])

# 排序示例-1：按列排序
np.sort(sd1, axis=1)   # 按列排序
#
array([[ 1. ,  2. ,  3. ,  4. ,  5. ,  6. ,  7. ],
       [ 8. ,  9. , 10. , 11.5, 12.8, 13.1, 14.6]])

# 排序示例-3：沿最后一个轴排序
np.sort(sd1, axis=-1)
#
array([[ 1. ,  2. ,  3. ,  4. ,  5. ,  6. ,  7. ],
       [ 8. ,  9. , 10. , 11.5, 12.8, 13.1, 14.6]])

# 排序示例-3：展平数据；然后排序
np.sort(sd1, axis=None)
#
array([ 1. ,  2. ,  3. ,  4. ,  5. ,  6. ,  7. ,  8. ,  9. , 10. , 11.5,
       12.8, 13.1, 14.6])
```

## 教程 2.7.15 NumPy 进阶 - argsort

```python
import numpy as np

chickweight = np.array([['D1', '102.65'],
                       ['D2', '122.62'],
                       ['D3', '142.95'],
                       ['D4', '135.26']])

# 对第1列进行排序并打印
np.sort(chickweight[:,1])
#
['102.65', '122.62', '135.26', '142.95']

# 第1列的排序索引
chickweight[:,1].argsort()
#
[0, 1, 3, 2]

# 第1列的排序索引，应用排序后的索引
chickweight[chickweight[:,1].argsort()]
#
array([['D1', '102.65'],
       ['D2', '122.62'],
       ['D4', '135.26'],
       ['D3', '142.95']], dtype='<U6')

# 第0列的排序索引，应用排序后的索引
chickweight[:, chickweight[0, :].argsort()]
#
array([['102.65', 'D1'],
       ['122.62', 'D2'],
       ['142.95', 'D3'],
       ['135.26', 'D4']], dtype='<U6')
```

## 教程 2.7.16 NumPy - 连接和分割数组

```python
#连接数组
j1 = np.array([1, 2, 3, 4, 5, 6])
j2 = np.array([7, 8, 9, 10, 11, 12])
# 对于n维数组，默认轴是 '0'
j3 = np.concatenate((j1,j2),axis = 0)
j3   # array([ 1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12])
#
# 将一个数组分割成三个数组
k1, k2, k3 = np.split(j3,3)
k1   #  array([1, 2, 3, 4])
k2   # array([5, 6, 7, 8])
k3   # array([ 9, 10, 11, 12])
```

## 2.8 数据处理

数据挖掘的基本原则包括——(a) 以清晰的术语识别和定义要解决的问题，以及 (b) 充分理解要处理的数据。本节介绍数据处理的基本概念和教程，这些将帮助我们理解本书的其余部分。

## 2.8.1 度量、特征和目标

图 2.1 展示了决定客户满意度的特征。我们有一组特征，包括功能性、财务性、心理性、服务性等（Sorger 2013）。这些特征决定了目标——客户满意度。特征也被称为特征变量、自变量、预测变量、输入或属性。目标有不同的名称，例如目标变量、因变量、预测变量或结果。在我们的讨论中，我们将特征表示为 k 维向量 X，目标表示为 'y'。特征和目标在数据集中表示为列。数据集中的行代表观测值、案例、数据实例或数据对象，它们有各种不同的称呼。这些数据是从各种数据源收集的。

在图2.1中，人口统计、地理和心理变量被归类在“细分”变量的范畴下。它们有助于将数据行分组为有意义的类别。测量方式有多种类型。成本是一个小数。从技术上讲，它是一个比例尺度或连续值变量。客户满意度可以在一个区间尺度上进行测量，例如1-9，其中1代表最不满意，9代表非常满意。所有这些变量（比例尺度和区间尺度）都称为数值变量。

性别是一个有两个值的分类变量。考虑学生在入学考试中获得的排名。排名是一个分类变量。从技术上讲，性别是名义子类型的分类变量；排名是顺序子类型的分类变量。

## 2.8.2 数据预处理概念

在数据挖掘和模型构建之前，数据预处理至关重要（Han and Kamber 2014）。缺失值、噪声、异常值、不一致性、多种数据格式等使得数据预处理充满挑战。数据预处理包含关键步骤，包括清洗、集成、缩减（在特征和数据量两方面）、转换、离散化、标准化和汇总。这个复杂的过程构成了典型数据挖掘项目中相当大的一部分，大约70%。鉴于其重要性，需要特别关注，但深入探讨其复杂性超出了本书的范围。

**缺失数据**会阻碍数值计算。我们可能会丢弃所有在感兴趣特征上存在缺失值的行。或者，缺失值可以用均值（或中位数或众数）、零或其他值进行填补。然而，需要注意的是，任何填补都会影响特征的原始特性。

**异常值**是数据集中与其余数据点偏差相当大的数据点。它们会显著影响统计分析、构建机器学习模型和数据可视化。异常值产生的原因多种多样，例如测量错误、数据捕获错误、可能的自然变异等。对于异常值检测，我们可以使用目视检查、四分位距（参见第3.1.3节的视觉描述）、马氏距离、数据点的z分数等。在移除异常值时必须谨慎，因为它可能导致信息丢失和分析偏差。这需要领域知识，并取决于分析目标。常用的方法包括数据转换（例如，对数转换）、填补（例如，用均值等代表性值替换数据点）、缩尾处理（用最近的值替换极端值）等。

**数据标准化**是一个涉及转换为通用格式、离散化、归一化等的过程。转换为通用格式可能包括分配标签或代码、单位转换、统一日期/时间格式等。一个数值变量可以被分组为类别——例如，价格可以被分类为低、中或高。这种方法称为**离散化**。归一化技术将数据带入特定的范围或尺度。数据**归一化**有许多方法：最小-最大、z分数、小数定标等。z分数标准化在统计数据挖掘中被广泛使用。一个变量通过减去其样本均值并除以其标准差来进行标准化。一个观测值 $x_i$ 可以转换为z分数，如下所示：

$z_i = (x_i - x_{\text{mean}}) / \text{sd}$，其中sd是样本的标准差。

数据标准化有助于提高梯度下降（机器学习中常用的优化技术）等算法的性能。

## 2.8.3 数据预处理示例

### 教程 2.8.1 预处理：将类别重新编码为整数

将类别标签重新编码为整数，以便它们可以用于计算。整数代码保存在新列'species_coded'中

```
#
# 列出'species'列下的类别标签
pdf.species.unique()
# ['setosa', 'versicolor', 'virginica']
#
# 列出每个类别中的条目（行）数量
pdf.species.value_counts()
#
setosa        50
versicolor    50
virginica     50
#
# 将类别标签重新编码为整数
pdf['species_coded'] = pdf.species.astype("category").cat.codes
Pdf

   sepal_length  sepal_width  ...    species  species_coded
0           5.1          3.5  ...     setosa              0
1           4.9          3.0  ...     setosa              0
..          ...          ...  ...       ...              ...
148         6.2          3.4  ...  virginica              2
149         5.9          3.0  ...  virginica              2

[150 rows x 6 columns]
```

### 教程 2.8.2 预处理：处理缺失值

```
# 缺失值必须被移除或重新编码。
#
import seaborn as sb
pdf  = sb.load_dataset('penguins')
pdf.info()
#
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 344 entries, 0 to 343
Data columns (total 7 columns):
 #   Column              Non-Null Count  Dtype  
---  ------              --------------  -----  
 0   species             344 non-null    object 
 1   island              344 non-null    object 
 2   bill_length_mm      342 non-null    float64 -> 2 null values
 3   bill_depth_mm       342 non-null    float64 -> 2 null values
 4   flipper_length_mm   342 non-null    float64 -> 2 null values
 5   body_mass_g         342 non-null    float64 -> 2 null values
 6   sex                 333 non-null    object -> 11 null values
dtypes: float64(4), object(3)
```

总共有344行。然而，如上所示，某些列存在缺失值。例如，在11行中，性别缺失

```
# 教程 2.8.2.1 预处理：删除包含缺失值的行
pdf1 = pdf.dropna()  # 删除了9行（从344行减少到333行）
#
# 教程 2.8.2.2 预处理：原地删除缺失值
# 使用'inplace'参数从原始数据集中删除行
pdf2 = pdf.copy()
pdf2.shape    # (344, 7)
pdf2.dropna(inplace=True)
pdf2.shape    # (333, 7)
#
# 教程 2.8.2.2 预处理：数据填补
# 将pdf复制到pdf4，这样对'pdf'的更改不会影响'pdf4'
pdf4  = pdf.copy()
#
# 用均值替换缺失值
blMean = pdf.bill_length_mm.mean()   # 计算均值
print(blMean) # 43.92
pdf4.bill_length_mm.fillna(blMean,inplace=True) # 用均值填补
#
# 用众数替换缺失值
SMode = pdf.sex.mode()   # 计算众数
print(SMode)  # Male
# 用众数替换缺失值。样本以雄性为主。
# 如果性别缺失，则将其输入为'male'
pdf4.sex.fillna(SMode,inplace=True)   # 用众数填补
```

### 教程 2.8.3 预处理：z分数标准化

数据标准化（参见本节的讨论）提高了许多算法的性能，并帮助我们评估特征的相对影响

```
#
import seaborn as sb
from   scipy import stats     # 用于z分数标准化

pdf = sb.load_dataset('iris')
X =   pdf[['sepal_length', 'sepal_width', 'petal_length', 'petal_width']]
Xz = stats.zscore(X)
X.head(2)
#
   sepal_length  sepal_width  petal_length  petal_width
0           5.1          3.5           1.4          0.2
1           4.9          3.0           1.4          0.2
#
Xz.head(2)  # z分数标准化；均值=0；标准差=1
#
   sepal_length  sepal_width  petal_length  petal_width
0     -0.900681     1.019004     -1.340227     -1.315444
1     -1.143017    -0.131979     -1.340227     -1.315444
```

### 教程 2.8.4 预处理：将数值分类

```
pdf4.body_mass_g.describe()
#
mean      4201.754386
std        801.954536
min       2700.000000
25%       3550.000000
50%       4050.000000
75%       4750.000000
max       6300.000000
#
```

我们正在按体重对企鹅进行分类。我们将根据体重的四分位数将企鹅分为四类。

```
#
pdf4['WeightCat'] = 0
for i in pdf4.index:
    if pdf4.loc[i, 'body_mass_g'] > 4750:
        pdf4.loc[i, 'WeightCat'] = 3
    elif pdf4.loc[i, 'body_mass_g'] > 4050:
        pdf4.loc[i, 'WeightCat'] = 2
    elif pdf4.loc[i, 'body_mass_g'] > 3550:
        pdf4.loc[i, 'WeightCat'] = 1
    else:
        pdf4.loc[i, 'WeightCat'] = 0
#
```

```
pdf4
#
```

   species    island  bill_length_mm  ...  body_mass_g     sex  WeightCat
0  Adelie  Torgersen        39.10000  ...       3750.0    Male        1.0
1  Adelie  Torgersen        39.50000  ...       3800.0  Female        1.0
2  Adelie  Torgersen        40.30000  ...       3250.0  Female        0.0
3  Adelie  Torgersen        43.92193  ...          NaN     NaN        0.0
..      ...         ...           ...  ...          ...     ...        ...
339  Gentoo     Biscoe        43.92193  ...          NaN     NaN        0.0
340  Gentoo     Biscoe        46.80000  ...       4850.0  Female        3.0
341  Gentoo     Biscoe        50.40000  ...       5750.0    Male        3.0
342  Gentoo     Biscoe        45.20000  ...       5200.0  Female        3.0
343  Gentoo     Biscoe        49.90000  ...       5400.0    Male        3.0

[344 rows x 8 columns]

## 教程 2.8.5 预处理：从数组创建 Pandas DataFrame

```python
# 教程 2.8.5.1 pandas - 从二维数组创建 Pandas DataFrame
import pandas as pd
a = [[3,2],[5,2]]            #数据
column_names = ['project_perf', 'project_plan']  #列名
# 创建 pdf
pdf = pd.DataFrame(columns = column_names, data=a)
pdf   # 打印 pdf 的内容
#
project_perf  project_plan
0            3            2
1            5            2
#
# 教程 2.8.5.2 pandas - 从一维数组创建 Pandas DataFrame
import pandas as pd
# 创建一个空的 pandas DataFrame
pdf = pd.DataFrame()
# 从列表加载到 pdf DataFrame，创建两个新列
pdf['project_perf'] = [3,2,5,3,2,6,1,2,5,2,3,4,3,3,4]
pdf['project_plan'] = [5,2,4,4,3,5,2,2,4,2,4,4,4,4,3]
```

## 教程 2.8.6 预处理：探索 Pandas DataFrame 数据结构

```python
# 教程 2.8.6.1 创建 pandas DataFrame 并探索它
pdf = pd.DataFrame()
pdf['project_perf'] = [3,2,5,3,2,6,1,2,5,2,3,4,3,3,4]
pdf['project_plan'] = [5,2,4,4,3,5,2,2,4,2,4,4,4,4,3]
#
pdf   # 打印 pdf 的内容
#
project_perf  project_plan
0            3            5
1            2            2
..
13           3            4
14           4            3
#
pdf.project_perf   # 打印第一列
pdf.project_plan   # 打印第二列
pdf.iloc[0]        # 打印第一行
#
project_perf    3
project_plan    5
Name: 0, dtype: int64
#
```

## 2.8 数据处理

```python
# 教程 2.8.6.2 列名和数据值
#
print (pdf.columns)   # 打印列名
# Index(['project_perf', 'project_plan'], dtype='object')
#
pdf.values    # 打印数据
#
array([[3, 5],
       [2, 2],
       [5, 4],
..
<更多数据>
..
#
# 保存列名并迭代打印
col = list(pdf.columns)   # 将列名保存到列表中
for i in col: print(i)    # 从列表中打印列名
#
# 逐列打印列值
for i in col:
    print('列',i,'的内容\n',pdf[i])
#
# 教程 2.8.6.3 使用行索引
# 以编程方式打印前两行
for i in pdf.index:
    print(i,pdf.iloc[i])
    if i == 1: break
#
0 project_perf    3
  project_plan    5
Name: 0, dtype: int64
1 project_perf    2
  project_plan    2
Name: 1, dtype: int64
#
pdf.shape    # (15, 2)
#
# 教程 2.8.6.4 移除重复项
# 移除重复项；将结果保存到另一个 pdf
pdf2 = pdf.drop_duplicates()
pdf2.shape    # (9, 2);  从 15 行减少到 9 行（删除了 6 行）
#
# “就地”删除重复项
pdf3 = pdf.copy()
# 物理删除 pdf3 DataFrame 的重复项
pdf3.drop_duplicates(inplace=True)
pdf3.shape    # (9, 2)
```

## 教程 2.8.7 预处理：Pandas 与 NumPy 互转

```python
import numpy as np
import pandas as pd
#
# 从 ndarray 创建和加载 pandas 数据框
array1 = np.zeros([15,2])
array1[:,0] = np.array([5,2,4,4,3,5,2,2,4,2,4,4,4,4,3])
array1[:,1] = np.array([3,2,5,3,2,6,1,2,5,2,3,4,3,3,4])
array1[0:2]
array([[5., 3.],
       [2., 2.]])
# 创建列名
column_names = ['performance','plan']
# 创建 DataFrame
pdf = pd.DataFrame(data = array1, columns = column_names)
pdf.head(2)
#
performance  plan
0         5.0   3.0
1         2.0   2.0
#
array2 = pdf.to_numpy() # 将 pandas DataFrame 转换回 ndarray
array2[0:2]
array([[5., 3.],
       [2., 2.]])
```

## 教程 2.8.8 预处理：NumPy 转 PDF，写入本地磁盘

```python
import pandas as pd
import numpy as np
from sklearn.datasets import load_iris
#
ndaX, nday = load_iris(return_X_y=True)
type(ndaX) #numpy.ndarray
ndaX[0:2]
#
array([[5.1, 3.5, 1.4, 0.2],
       [4.9, 3. , 1.4, 0.2]])
#
pdfX=pd.DataFrame(ndaX)  # 将 ndarray 转换为 pandas DataFrame
pdfX.iloc[0:2]
#
      0     1     2     3
0   5.1   3.5   1.4   0.2
1   4.9   3.0   1.4   0.2
# 将 PDF 写出为本地磁盘上的 CSV 文件
# 不保存“行索引”
pdfX.to_csv('pdfX.csv', index=False)
#
# 从本地磁盘读取。
pdfXread = pd.read_csv('pdfX.csv')
pdfXread.head(2)

      0     1     2     3
0   5.1   3.5   1.4   0.2
1   4.9   3.0   1.4   0.2
```

# 数据分析实战

**用于大数据分析的 Python 接口 Apache Spark**

Apache Spark 是一个用于大数据集的开源数据处理引擎，类似于 Hadoop。对于较小的工作负载，Spark 使用随机存取存储器（RAM）来缓存和处理数据，而不是文件系统，因此其执行任务的速度比 Hadoop 快 100 倍。详细信息请参阅 Apache Spark (2023)。

Spark 的 SQL 分析引擎处理分布式 SQL 查询的速度比大多数数据仓库更快。Spark 支持 PB 级别的大数据分析。Spark 平台有助于开发机器学习模型，并将其扩展部署到具有数千个核心的容错集群中。Spark 是用 Scala 编程语言编写的。Spark 提供了一个强大的平台，用于使用 Python、SQL、Scala、Java 或 R 进行流数据和批数据的实时处理。Spark 的功能包括 Spark Streaming、MLlib（机器学习）、Spark SQL 和 GraphX。

PySpark 是 Spark 的 Python API。此外，PySpark 提供了一个 Python 接口，用于处理弹性分布式数据集（RDDs），这是 Spark 的基本数据结构。PySpark 允许我们使用 Python API 编写 Spark 应用程序。PySpark shell 允许在分布式计算环境中进行交互式数据分析。PySpark 支持 Spark 的大多数功能，例如 Spark SQL、DataFrame、Streaming、MLlib（机器学习）和 Spark Core。详情请参阅 Apache Spark (2023)。

# 总结

我们对 Python 编程进行了快速概览，并涵盖了进行应用统计、计算和机器学习技术的教程和练习所必需的编程概念。

Python 是最受欢迎的两种编程语言之一。Python 的标准库和不断增长的社区贡献提供了无限的编程可能性。Python 得到流行软件包的支持，例如用于数据分析和操作的 Pandas、用于矩阵代数和数值运算的 NumPy、用于图和网络编程的 NetworkX、用于数据可视化的 Matplotlib 和 Seaborn、用于统计和优化的 SciPy 和 Statsmodels、用于统计和机器学习的 Scikit-learn、用于深度学习的 TensorFlow 和 Keras 框架等。

集成开发环境（IDE）是一组帮助程序员开发和测试计算机程序的软件工具。IDE 有很多。Spyder IDE 或 Jupyter Notebook IDE 可以安装在我们的本地系统上。Google Colab IDE 需要互联网访问。本书中的代码片段在 Google Colab IDE 和 Spyder IDE 中进行了测试。Google Colab 使代码共享变得容易，并允许通过 GPU 实现并行处理。

Python 是一种面向对象的编程语言。Python 也是一种结构化语言和过程式语言。Python 程序首先被编译成字节码。字节码是平台无关的。解释器将字节码转换为特定于操作系统（Windows、Mac-OS 等）的指令。对于程序员来说，上述两个步骤是透明的。在 Python 中，变量不是显式声明的。它们是从赋值语句创建的。主要数据类型包括整数（int）、小数（float）、字符串（str）、真/假（bool）等。列表、元组、集合和字典是高级数据结构。

Pandas 是一个强大、灵活且易于使用的数据分析和操作工具，构建在 Python 编程语言之上。Pandas 可以访问多种文件格式，例如 CSV（逗号分隔值）、excel、JSON、HTML、SQL、parquet、pickle 和 Google Big Query。Pandas DataFrame 是一个二维（2D）数据结构，类似于电子表格，具有行和列。NumPy 是 Numerical Python 的缩写。它在数组数学方面非常高效，例如线性代数、傅里叶变换、矩阵操作等。

在市场研究中，数据通常可能由三组组成——一组特征变量、一个目标变量和一组细分变量。在我们的讨论中，我们将特征表示为 k 维向量‘X’，目标表示为‘y’。特征和目标在数据集中表示为列。数据集中的行代表观察值、案例、数据实例或数据对象，它们有各种不同的称呼。这些数据是从各种数据源收集的。

有各种类型的测量——数值型（包括比率尺度和区间尺度）和分类型（名义型或顺序型）。

数据预处理是数据挖掘和模型构建之前的一个必要步骤。缺失值、噪声、异常值、不一致性、多种数据格式等

# 第三章
概率与统计导论

## 学习目标

- 描述随机数与概率论。
- 概述描述性统计。
- 探讨离散概率分布。
- 探讨连续概率分布。
- 阐明抽样与抽样方法。
- 阐明抽样分布与中心极限定理。
- 讨论点估计与区间估计。

## 概述

本章概述概率、推断统计和描述性统计的基本概念。章节探讨离散与连续概率分布函数。随后考察抽样方法、抽样分布和中心极限定理。最后介绍点估计与区间估计。

## 定义

**二项分布：** 二项分布表示在一系列‘n’次独立实验中成功次数的离散概率分布，其中每次实验是一个成功/失败（二分）事件，成功概率记为‘p’。

**箱线图：** 箱线图通过简单图形帮助我们可视化位置和离散度的度量。

**中心极限定理：** 中心极限定理指出，随着样本量增加，对于所有具有有限方差的独立同分布变量的分布，其抽样分布会紧密近似正态分布，并围绕总体均值聚集。

**卡方分布：** 卡方分布是一种连续概率分布，用于比较一个样本中分类变量的分布与另一个样本中分类变量的分布。曲线从左侧的零开始，向右延伸至无穷。

**描述性统计：** 描述性统计有两种方法——可视化和使用数字进行概括。可视化技术包括箱线图、直方图、频率分布、散点图等。概括统计包括位置或集中趋势、离散度和形状。

**事件：** 随机实验是一种结果无法确定预测的现象。所有可能结果的集合称为样本空间。事件（概率事件）是随机实验的一个或多个可能结果。

**直方图：** 直方图显示数值变量的频率分布。

**推断统计：** 从样本数据估计总体参数（例如均值和标准差）的过程称为统计推断。

**区间估计：** 从数据样本计算出的统计量（例如均值）给出了样本所来自总体的点估计。计算出的均值会因样本而异。因此，我们陈述总体均值以一定的置信度落在特定区间内。这称为区间估计。

**峰度：** 峰度表示频率分布的相对峰态或平坦度。峰度是标准化分数X的四阶矩。

**正态分布：** 正态（或高斯）分布是一种连续概率分布，其概率密度函数呈钟形。

**概率：** 概率是事件发生的可能性。概率表示为零到一之间的分数/小数。

**抽样分布：** 所有可能的样本统计量值的概率分布称为抽样分布。

**抽样：** 在实践中，调查整个总体可能不可行。因此，从总体的一部分（称为样本）收集信息。我们称这种方法为‘抽样’。

**散点图：** 散点图是两个变量的联合分布。

**偏度：** 偏度是偏离正态分布的程度。偏度是标准化分数X的三阶矩。

**标准正态分布：** 标准正态分布是正态分布的特例，其均值等于零，标准差等于1。

**统计独立性：** 如果一个事件的结果不影响另一个事件的结果，则这些事件称为独立事件。统计独立性下有三种概率——边缘概率、联合概率和条件概率。

**茎叶图：** 茎叶图显示数据集中所有项目的等级顺序和分布形状。

**t分布：** ‘t分布’是一种连续概率分布，假设为钟形对称曲线。随着样本量n增加，t分布趋近于标准正态分布。

### 3.1 引言

官方政府统计数据与有记录的历史一样古老。然而，‘统计’一词最早由戈特弗里德·阿亨瓦尔（1719–72年）使用。他用这个术语指代一个国家社会、政治和经济方面的综合概要。

虽然我们见证了机器学习和深度学习在生活各个领域带来颠覆性创新的惊人速度，但令人难以置信的是，这个领域起源于二十世纪的统计学。卡尔·皮尔逊（以卡方检验闻名，1900年）；威廉·西利·戈塞特（以t检验闻名，1908年）；以及罗纳德·A·费舍尔（以方差分析和F检验闻名，1918年），被认为是现代统计学的先驱。如今，统计学几乎应用于所有科学分支。机器学习和深度学习严重依赖统计学。

本章介绍构成本书其余部分基础的概率与统计基础知识。在概率部分，我们将学习随机事件的基础知识及其支配规则。统计方法可大致分为两类，如下所示。

- 描述性统计
- 推断统计

众所周知，图形、图表、表格和汇总使数据更易于理解。所有这些都是描述性统计的例子。虽然我们可以计算数据样本的均值或方差，但我们可能需要确定这些‘点’估计是否适用于整个总体。统计推断是从样本数据估计总体参数（例如均值‘μ’和标准差‘σ’）。统计推断的方法和技术可用于在不确定条件下做出决策。

**补充信息** 在线版本包含补充材料，可在 [https://doi.org/10.1007/978-981-99-0353-5_3](https://doi.org/10.1007/978-981-99-0353-5_3) 获取。

---

数据预处理包括清洗、集成、缩减（特征和数据量）、转换、离散化、标准化和汇总。这个过程可能使数据预处理具有挑战性。

我们可能会丢弃具有缺失值的数据实例，或用均值等值进行插补。数据标准化帮助我们比较以不同尺度测量的变量，例如磅和千克。数据标准化有许多方法——最小-最大、z分数、小数定标等。数据标准化有助于提高某些算法的性能。数值变量可以分组到类别中——这种方法称为离散化。

# 问题

### 理解

1.  你如何定义Python编程语言？它是解释型语言还是编译型语言？
2.  Python是过程式语言还是面向对象编程语言？
3.  描述Python环境（相关的包/库）。
4.  Python中字符串和数组有什么关系？
5.  描述数据预处理的基础知识。

就以下内容写简短说明，并提供合适的示例：

6.  Python变量命名
7.  Python基本数据类型
8.  Python数据结构——列表、元组、集合和字典
9.  Python编程语言中的控制流
10. Python ‘函数’
11. Python lambda函数
12. 缺失值分析与处理。
13. Python运算符‘=’和‘==’的区别
14. Range数据类型
15. 列表——子集、查找项目
16. for循环中的break和continue
17. Pandas——筛选、排序
18. ndarray——访问数组元素、子集、重塑、筛选、搜索、排序、argsort

## 应用

19. 建模一个业务应用，例如，理解客户满意度并将主要特征与结果联系起来。
20. 编写代码生成10个0到1之间的随机数。
21. 写一篇关于列表推导式的说明，并举例。
22. 写一篇关于正则表达式函数的说明，并举例。
23. 写一篇关于Pandas中缺失值处理的说明，并附代码示例。
24. 编写代码示例，展示如何将2D NumPy数组转换为Pandas DataFrame，反之亦然。

## 练习

本节的问题基于seaborn包中提供的两个数据集——钻石和行星数据集。练习2.1至2.7使用钻石数据集。练习2.8使用本章讨论的行星数据集。

**练习2.1 变量** 尝试变量教程中的学习内容。
**练习2.2 运算符** 尝试运算符教程中的学习内容。
**练习2.3 高级数据类型** 尝试高级数据类型教程中的学习内容。
**练习2.4 控制流** 尝试控制流教程中的学习内容。
**练习2.5 函数和库** 尝试函数和库教程中的学习内容。
**练习2.6 Pandas** 尝试Pandas教程中的学习内容。
**练习2.7 NumPy** 尝试NumPy教程中的学习内容。
**练习2.8 数据预处理** 使用Seaborn中的行星数据集，尝试‘数据预处理’教程中的学习内容。

# 参考文献

- Apache Spark (2023) Apache Spark. Apache Spark. https://spark.apache.org/
- Han J, Kamber M, Pei J (2014) Data mining. Concepts and techniques (The Morgan Kaufmann Series in Data Management Systems). In: Proceedings—2013 international conference on machine intelligence research and advancement, ICMIRA 2013, 3rd ed
- Sorger S (2013) Marketing analytics: strategic models and metrics

## 3.2 描述性统计

描述性统计有两种方法——可视化与数字摘要。箱线图、直方图、频率分布和散点图等可视化技术，能对数据进行直观描述。数字摘要，或称汇总统计，是从一系列广泛的测量中得出的数字，例如（Malhotra, 2020）：

- 1. 位置或集中趋势（均值、中位数、众数、四分位数……）
- 2. 离散程度（方差、标准差、范围、异常值……）
- 3. 形状（偏度、峰度……）

### 3.2.1 位置度量

均值（或算术平均值）受极端值影响很大。在处理数值随时间变化的变量时，我们观察的是平均变化率。在这种情况下，几何平均值比算术平均值更受青睐。例如，在复利和通货膨胀计算中，几何平均值显示了随时间变化的乘数效应。

中位数是数据集中的一个单一数值，用于衡量数据的中心位置。在计算中位数之前，我们必须对数据进行排序。考虑表 3.1/第 1.6 章所示的企鹅数据集。中位数质量为 4050 克。这意味着大约有 166 只企鹅的质量高于 4050 克，166 只低于 4050 克。我们需要在计算中位数之前对数据进行排序。极端值不会影响中位数。例如，可能存在一些肥胖的企鹅，但它们不会动摇我们的计算。

众数不同于均值，但与中位数相似，因为它不是通过算术过程计算出来的。众数可用于定量和定性数据的位置度量。众数不受极端值影响，可用于开放式数据。如果企鹅在 3700–3800 克范围内的频率最高（我们有 25 只企鹅属于此类），那么众数大致就在 3700–3800 克范围内。众数不受极端值影响，就像中位数一样。请注意，数据可以是多峰的——具有两个或更多众数。

表 3.1 企鹅 DataFrame

| 测量特征 | 数据类型 | 统计量 | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 物种 | object | 计数 | 333 | 333 | 333 | 333 |
| 岛屿 | object | 均值 | **43.99** | **17.16** | **200.97** | **4207.06** |
| 喙长_mm | float64 | 标准差 | **5.47** | **1.97** | **14.02** | **805.22** |
| 喙深_mm | float64 | 最小值 | 32.1 | 13.1 | 172 | 2700 |
| 鳍长 | float64 | Q1–25% | 39.5 | 15.6 | 190 | 3550 |
| 体重_g | float64 | Q2–50% | **44.5** | **17.3** | **197** | **4050** |
| 性别 | object | Q3–75% | 48.6 | 18.7 | 213 | 4775 |
| 总行数 | 333 | 最大值 | 59.6 | 21.5 | 231 | 6300 |

### 3.2.2 离散程度度量

极差是观测到的最高值和最低值之间的差。随机变量或分布的方差是每个变量值与其期望值或均值之差的平方的平均值或均值。标准差是方差的平方根。它是一种广泛使用的离散程度度量。分布中的极端值会影响标准差的值，也会影响均值。

### 3.2.3 可视化描述

箱线图帮助我们使用简单的图形来可视化位置和离散程度的度量。参见图 3.1a 和 b。方框显示四分位数（Q1，Q2 = 中位数，Q3）。须线位于距离 Q2 为 1.5 * (Q3–Q1) 的位置。须线之外的点被标记为异常值（参见第 2.8.2 节）。例如，查看图 3.2：梦幻岛的帽带企鹅物种。请注意，确定异常值的距离标准没有明确的规则；这取决于研究人员根据研究问题自行判断。

直方图显示数值变量的频率分布。它是一系列矩形，每个矩形的宽度与该类别的值范围成比例，高度与落入该类别的项目数量成比例。每个类别的条形高度对应于该类别中的项目数量。参见图 3.2a 和 b。频率曲线勾勒出数据模式的轮廓，比直方图更明显。

图 3.3a 显示了两个变量的散点图——喙长与喙宽。这是两个变量的联合分布。图 3.3b 显示了二维 KDE（核密度估计）图。由于涉及两个变量，它等同于散点图。分布通过颜色编码进一步细分为三个组，按物种划分（图 3.4 和 3.5）。

茎叶图显示了数据集中所有项目的等级顺序和分布形状。它在某种程度上类似于直方图。它用于探索性数据分析。

## 教程 3.2.1 通过可视化图表描述数据

Matplotlib 是一个用于绘图的 Python 库。Seaborn 提供了丰富的图形，它使用 matplotlib 函数 - 参考 https://seaborn.pydata.org/

```python
import matplotlib.pyplot as plt
import seaborn as sb
sb.set(font_scale=1.5)  #set font size to 150%

d=sb.load_dataset('penguins')
d.dropna(inplace=True) # drop rows having null valued cells
d.describe()    # descriptive statistics of all numeric variables
```

图 3-1(a)：按物种划分的体重箱线图

```python
sb.boxplot (data=d, x='body_mass_g', y='species')
```

图 3-1(b)：按物种和岛屿划分的体重箱线图

```python
sb.boxplot (data=d, x='body_mass_g', y='species', hue='island')
```

图 3-2(a)：按物种划分的体重直方图

```python
sb.histplot(data=d, x='body_mass_g', hue='species',multiple='stack')
```

图 3-2(b)：按岛屿划分的体重直方图

```python
sb.histplot(data=d, x='body_mass_g', hue='island',element='step' )
```

图 3-3(a) 散点图

```python
plt.scatter(data=d, x='bill_length_mm', y ='flipper_length_mm')
plt.xlabel('bill_length_mm')
plt.ylabel('flipper_length_mm')
```

图 3-3(b) KDE 图

```python
sb.kdeplot (data=d, x='bill_length_mm', y ='flipper_length_mm',
            hue='species', shade=True)
```

条形图

```python
sb.stripplot(hue='sex', y='body_mass_g', x='island', data=d)
```

## 教程 3.2.2 Pandas 绘图

```python
import seaborn as sb
pdf = sb.load_dataset('iris')
```

参见图 3-4：所有数值变量的直方图

```python
pdf.hist(bins=100)
#pdf.hist(bins=100, by='species')
```

## 教程 3.2.3 基础 Matplotlib 绘图

```python
import seaborn as sb                # for loading the iris dataset
import matplotlib.pyplot as plt     # for graphics

pdf  = sb.load_dataset('iris')
leg  = ['sl.sw', 'sl.pl', 'sl.pw', 'sw.pl', 'sw.pw', 'pl.pw' ]
```

参见图 3-5：所有数值变量对的散点图

```python
plt.scatter(pdf['sepal_length'], pdf['sepal_width'],  marker='1')
plt.scatter(pdf['sepal_length'], pdf['petal_length'], marker='2')
plt.scatter(pdf['sepal_length'], pdf['petal_width'],  marker='3')
plt.scatter(pdf['sepal_width'],  pdf['petal_length'], marker='4')
plt.scatter(pdf['sepal_width'],  pdf['petal_width'],  marker='+')
plt.scatter(pdf['petal_length'], pdf['petal_width'],  marker='x')
plt.title('iris flower features 4x4', fontsize=14)
plt.xlabel('length / width', fontsize=14)
plt.ylabel('length / width', fontsize=14)
plt.legend(leg, loc='lower right')
plt.xlim(0,11)
plt.xticks(range(0,11,1))
plt.grid()
plt.show()
```

## 3.3 概率

概率是事件发生的可能性。许多事件无法完全确定地预测。它们发生的可能性有多大，使用概率的概念来衡量。

雅各布·伯努利（1654–1705）、亚伯拉罕·棣莫弗（1667–1754）、托马斯·贝叶斯（1702–61）和约瑟夫·拉格朗日（1736–1813）被认为是概率公式和技术发展的奠基人。概率理论构成了统计应用的基础。概率是某事发生的机会。概率表示为零到一之间的分数/小数。分配概率为零意味着某事永远不会发生，概率为一表示某事一定会发生。

随机实验是一种结果无法确定预测的现象，例如抛硬币或掷骰子。参见图 3.6。

假设一个随机实验。所有可能结果的集合称为样本空间。在概率论中，事件是随机实验的一个或多个可能结果。考虑一个抛硬币实验。抛硬币得到反面是一个事件。这个事件的概率是 0.5。抛两次硬币得到两个反面是一个事件。这个事件的概率是 0.5 × 0.5 = 0.25。考虑从一副扑克牌中抽一张牌——从一副牌中抽到一张 K（52 张牌中的任意一张 K）是一个事件（概率为 4/52）。考虑掷两个骰子。有 6 × 6 种可能

## 3.3.1 概率规则

对于任意事件 A，其发生概率表示为 P(A)。P(A) 被称为边缘概率或无条件概率（见图 3.7 和 3.8）。

概率公理

- 1. 对于任意事件 A，P(A) >= 0。
- 2. 样本空间的概率 P(S) = 1。
- 3. 对于互斥事件（互不相容事件），P(A U B) = P(A) + P(B)。

概率加法法则

P(A U B) = P(A) + P(B) – P(A 且 B)。

## 3.3.2 独立事件

如果一个事件的结果不影响另一个事件的结果，则称这些事件是独立的。在统计独立性下，有三种概率类型：

A. 边缘概率
边缘概率是事件发生的简单概率。在公平的抛硬币实验中，边缘概率 P(正面) = 0.5，P(反面) = 0.5。

B. 联合概率
两个独立事件同时（或连续）发生的联合概率是它们边缘概率的乘积。P(AB) = P(A) × P(B)
在公平抛硬币的情况下，连续两次抛掷出现两次正面的概率：

P(H1 H2) = P(H1) × P(H2) = 0.5 × 0.5 = 0.25（见图 3.7）
类似地，P(HHH) = P(H) × P(H) × P(H) = 0.5 × 0.5 × 0.5 = 0.125。

C. 独立事件的条件概率
对于统计独立事件，在事件 A 已发生的条件下事件 B 发生的条件概率就是事件 B 的概率
P(A|B) = P(A)，
其中 A 和 B 是独立事件
类似地，P(B|A) = P(B)

## 3.3.3 统计依赖性与贝叶斯定理

如果一个事件的结果受另一个事件结果的影响，则这些事件是依赖的。本节我们将讨论 (a) 统计依赖事件的条件概率 和 (b) 统计依赖事件的联合概率 的规则。

如果一个事件的结果受另一个事件结果的影响，则这些事件是依赖的。假设事件 B 在统计上依赖于事件 A。

令 P(A) 为事件 A 发生的概率。

令 P(B|A) 为在事件 A 已发生的条件下事件 B 发生的概率。

令 P(BA) 为统计依赖事件 B 和 A 同时或连续发生的联合概率。

事件 B 和 A 同时或连续发生的联合概率
= 在事件 A 已发生的条件下事件 B 发生的概率 *
事件 A 发生的概率。
P(BA) = P(B|A) × P(A)

在事件 A 已发生的条件下，统计依赖事件 B 发生的条件概率
= 事件 B 和 A 同时或连续发生的联合概率 /
事件 A 发生的概率
后验概率(B|A) = P(BA)/P(A)

请注意，P(B|A) 和 P(A|B) 代表不同的条件概率。

对于任意两个事件 A 和 B，其中 P(A)<>0，贝叶斯定理指出
“后验概率等于先验概率乘以似然比”（Hutten, 1958）。

后验概率 P(B|A) =
先验概率 P(B) × 似然度 P(A|B) / 证据 P(A)

P(B|A) = P(B) × P(A|B) / P(A)

## 3.4 离散概率分布

随机实验是一种其结果无法确定预测的现象，例如抛硬币或掷骰子。假设一个随机实验。随机实验可能有数值输出，例如灯泡的寿命。在没有数值输出的情况下，可以假设它们。如果一个变量由于随机实验的结果而取不同的值，则该变量是随机的。随机变量的值是与随机实验每个可能结果相对应的数值。

离散随机变量取有限数量的值，这些值可以被枚举。连续随机变量可以在给定范围内取任何值，这些值无法被枚举，例如 f(x)=e−x。如果离散随机变量的概率分布被称为概率质量函数（PMF）。对于连续随机变量，概率分布被称为概率密度函数（PDF）。本节（第 3.4 节）将讨论离散概率分布函数——二项分布和泊松分布。

### 教程 3.4.1 随机数

```python
import numpy as np
from numpy import random

random.randint(10)    # 5: 一个介于 0 和 1 之间的随机整数
random.randint(1,6,3) # [2,3,4] 一个包含 3 个介于 1...6 之间的随机整数的数组
# 一个 2 行 3 列的二维数组，包含介于 1 和 6 之间的随机整数
random.randint(1,6,size=(2,3))
# array([[4, 5, 2],
# [3, 1, 5]])

rf = random.random(100)  #返回 100 个介于 0 和 1 之间的随机浮点数
np.round(rf,2)           #四舍五入到 2 位小数
# [0.98, 0.82, 0.38, 0.06, 0.23, 0.67,...,0.66, 0.67, 0.33,0.23]

# 一个 2 行 x 3 列的数组，填充介于 0 和 1 之间的随机浮点数
random.rand(2,3)
# array([[0.38999024, 0.30542701, 0.1800722 ],
# [0.1303612 , 0.94954896, 0.40937711]])
```

### 教程 3.4.2 掷骰子

见图 3-8(a)：掷一个公平的骰子

```python
d1 = random.randint(1,7,5000)  #随机值 1,2,3,4,5,6
plt.hist(d1)
plt.xlabel('outcome', fontsize=16)
plt.ylabel('frequency', fontsize=16)
plt.xlim(0, 7)
plt.show()
```

### 教程 3.4.3 掷两个骰子

见图 3-8(b)：掷两个公平的骰子

```python
d1 = random.randint(1,7,1000)
d2 = random.randint(1,7,1000)
plt.hist(d1+d2)
plt.xlabel('outcome', fontsize=16)
plt.ylabel('frequency', fontsize=16)
plt.xlim(1, 13)
plt.show()
```

### 教程 3.4.4 二项分布

一位研究人员对公平抛硬币进行了研究。设计了四组实验。每组实验包含 10 次实验。每次实验由 10 次伯努利试验组成。每次实验的抛掷次数在不同实验组之间有所不同——10、20、50、100。每次试验产生一个结果，例如“正面”的计数。假设公平抛硬币，上述实验设计的二项概率分布如下所示。

```python
import numpy as np
from numpy import random
import seaborn as sb
import matplotlib.pyplot as plt
nSuccess = 10

nTossesPerExpt = [10,20,50,100] # 一次实验中的抛掷次数
pSuccess = 0.5 # 公平抛硬币中得到正面的概率

# 成功次数的平均值（一次实验中正面的计数）
# = np = nTossesPerExpt x pSuccess

ls=['dashdot','dashed','dotted','solid']
i=0
for nTosses in nTossesPerExpt:
    x = random.binomial(size=nSuccess, n=nTosses, p=pSuccess)
    print(x)
    sb.kdeplot(x,linestyle=ls[i])
    i+=1
plt.title ('smoothened binomial p=0.5, n=10..100', fontsize=16)
plt.xlabel('Number of Successes' ,fontsize=16)
plt.ylabel('Probability Density', fontsize=16)
plt.xticks( list(range(0,80,10)) ,fontsize=16)
plt.yticks( list(np.arange(0,0.35,0.1)), fontsize=16)
plt.legend( nTossesPerExpt, fontsize=16)
```

见图 3-9(a)：二项分布和泊松分布；表 3.3

### 教程 3.4.5 泊松分布

```python
from numpy import random
import matplotlib.pyplot as plt
import seaborn as sb
import numpy as np
leg = ['binomial', 'poisson']
plt.title('binomial with large n, small p ~ poisson', fontsize=16)
b = random.binomial(n = 100, p = 0.05, size = 50)
sb.kdeplot(b,linestyle='solid')
p = random.poisson(lam = 5, size = 50)
sb.kdeplot(p,linestyle='dashed')
plt.xlabel('Number of Successes (np)', fontsize=16)
plt.ylabel('Probability Density', fontsize=16)
plt.legend(leg, loc='upper right', fontsize=16)
plt.ylim(0,0.21)
plt.yticks(np.arange(0,0.21,0.05))
```

见图 3-9 (b)：二项分布和泊松分布

### 3.4.1 离散随机变量的均值和标准差

离散随机变量的均值用期望值 E(X) 表示，可以表示为

$$E(X) = \frac{1}{N} \sum_{i=1}^{N} x_i P(X = x_i)$$

对于大的 N，E(X) 近似于总体均值 μ。

假设进行了 10 次实验。在每次实验中，一枚公平的硬币被抛掷十次（N = 10）。从实验中观察到的正面计数为 {5 5 4 6 7 4 7 4 8 4}。从上述结果集中，我们观察到五个事件——五次正面发生了两次，四次正面发生了四次，六次正面发生了一次，七次正面发生了两次，八次正面发生了一次。这显示在表 3.2 中。由此，计算出 E(X) 为 5.4。给定总试验次数 N = 10，观察到的成功概率为 (5.4/10 =) 0.54。这接近于公平抛硬币中正面计数的预期概率 P = 0.5。如前所述，对于大的 N，E(X) 近似于总体均值 μ。这意味着，给定试验次数很大，且抛硬币是公平的，预期的成功概率将接近 0.5（表 3.3）。

**表 3.2 期望值 E(X) 的计算**

| | 事件-1 (5 次正面) | 事件-2 (4 次正面) | 事件-3 (6 次正面) | 事件-4 (7 次正面) | 事件-5 (8 次正面) | 总和 |
|---|---|---|---|---|---|---|
| 正面次数 ($x_i$) = | 5 | 4 | 6 | 7 | 8 | 54 |
| 观察到的频数 | 2 | 4 | 1 | 2 | 1 | 10 |
| 观察到的 P (X = $x_i$) = 观察到的频数/ 试验次数 (N = 10) | 0.2 | 0.4 | 0.1 | 0.2 | 0.1 | 1 |
| $x_i$ * 观察到的 P (X = $x_i$) | 1 | 1.6 | 0.6 | 1.4 | 0.8 | 5.4 |

表 3.3 公平抛硬币实验中正面朝上的次数

| 实验设计 | 每次实验抛硬币次数 | 实验次数 | 每次实验观察到的正面次数 |
| :--- | :--- | :--- | :--- |
| 1 | 10 | 10 | [5 5 4 6 7 4 7 4 8 4] |
| 2 | 20 | 10 | [10 10 10 11 10 12 9 12 10 7] |
| 3 | 50 | 10 | [28 24 26 24 20 31 26 30 27 24] |
| 4 | 100 | 10 | [57 46 50 47 43 56 54 51 40 48] |

## 3.4.2 二项分布

二项分布是流行的统计显著性二项检验的基础。二项分布描述了由伯努利试验产生的离散数据。假设我们进行**若干次伯努利试验**。请注意：

1.  每次试验只有两种可能的结果：（例如，每次抛硬币的正面或反面；是或否；成功或失败）。
2.  任何一次试验结果的概率随时间保持不变。
3.  试验在统计上是独立的。也就是说，一次抛掷的结果不会影响另一次抛掷的结果。

设 p 为一次试验成功的概率。**在 n 次试验中成功 r 次的概率，记为 P (X=r)，被称为二项分布。** 二项分布的概率质量函数可以表示为：

```
P (X = r) = ^nC_r p^r (1 - p)^(n-r)
```

二项分布的参数是：

-   均值：μ = n.p
-   二项分布的标准差：σ = √npq。

二项分布是 n 次独立重复试验中成功次数的离散概率分布，其中每次试验给出一个二分结果（成功/失败）。二项分布通常用于建模从大小为 N 的总体中有放回地抽取大小为 n 的样本中的成功次数。

当成功概率 p 接近 0.5 时，二项分布是对称的。当 p 趋向于 1 或 0 时，偏度增加。对于二项分布，当 n 较大（>20），n.p>=5，且 n.q>=5 时，可以使用正态分布作为近似。然而，当 p 趋向于 0 或 1 时，二项分布变得越来越偏斜。当 p 接近 1 或 0 时，分布变得高度偏斜且更加不对称。

## 3.4.3 泊松分布

泊松分布是一种离散概率分布，它表示在固定时间间隔和/或空间间隔内发生给定数量事件的概率，前提是这些事件以已知的平均速率发生，并且与上一次事件发生的时间无关（Levin, 2011），（Zaki & Meira, 2014）。泊松分布的概率质量函数（PMF）可以表示为：

$P(X = k) = e^{-\lambda}\lambda^k/k!$

其中

P(X = k) 是在该间隔内观察到 k 个事件的概率，
$\lambda$ 是该间隔内事件的平均速率，
e ~ 2.718。

泊松分布也适用于其他间隔中的事件，例如距离、面积或体积。它具有一些特性，使其适用于许多需要通过抽样进行推断的情况。泊松分布的参数是：

$\lambda$：每个时间间隔内事件发生的平均次数。
$\sigma$：标准差 = $\sqrt{\lambda}$。

注意：当 n 很大且 p 非常小时，可以使用泊松分布来近似二项分布。例如，n>=20，且 p<=0.05。在这种情况下，我们可以用二项分布的均值（np）来替代泊松分布的均值（$\lambda$）。参见图 3.9(b)/教程 3.4.5。泊松分布是右偏的。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_118_0.png)

(a) 二项分布. 抛硬币, BD, p=0.5, n=10..100

(b) 二项分布与泊松分布, p=0.05, n=100

图 3.9 二项分布与泊松分布

## 3.5 连续概率分布

如前所述，概率分布函数可以是离散的，也可以是连续的。在本节中，我们将讨论三种连续值概率分布函数——正态分布、t 分布和卡方分布（Levin, 2011），（Zaki & Meira, 2014）。

### 3.5.1 正态分布

正态（或高斯）分布是一种连续概率分布，其概率密度函数呈钟形，被称为高斯函数或非正式地称为钟形曲线。卡尔·弗里德里希·高斯（1777–1855）是最早研究正态分布的研究者之一。他将其应用于分析天文观测中的误差，并推进了最小二乘近似法。

正态概率分布的均值记为 μ，标准差记为 σ。具有正态分布的连续随机变量 x 称为正态随机变量。正态分布接近拟合许多现象的观测频率分布（中心极限定理）。

正态分布的概率密度函数（PDF）表示为：

```
f(x) = \frac{1}{\sqrt{2\pi}} e^{-(1/2)x^2}
```

正态分布的累积分布函数（CDF）表示为：

```
F ( x < z ) = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^{z} e^{-(1/2)x^2} dx
```

标准正态分布代表正态分布的一个特定实例，其中均值（μ）为零，标准差（σ）为一。与标准正态分布相关的随机变量通常表示为‘z’。该分布的测量单位以 z 分数表示（参见图 3.10）。说明标准正态概率分布计算的表格广泛可用，提供了各种范围（任何正态曲线下面积）的概率。利用这些表格，我们可以确定随机分布变量落在距均值特定距离内的概率，该距离以标准差定义。

正态概率分布（正态曲线）的关键特征包括：单峰且只有一个峰值，呈现钟形对称曲线，均值位于中心，并且均值、中位数和众数重合。此外，正态曲线的两个尾部无限延伸，不接触水平轴。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_120_0.png)

图 3.10 标准正态分布的概率密度函数（PDF）

### 正态分布的参数

-   正态分布的均值是（μ），标准差是（σ）。
-   标准正态分布的 μ = 0，σ = 1。
-   标准化正态随机变量：Z = (X - μ)/σ。

### 形状度量

在统计理论中，位置和变异性被称为分布的一阶矩和二阶矩。三阶矩和四阶矩分别称为偏度和峰度。偏度是偏离正态分布的程度。偏度是 X 标准化分数的三阶矩（Fernandez-Granda, 2017）。

$$\text{Skewness (X)} = E\left[\left(\frac{(X - \mu)}{\sigma}\right)^3\right]$$

根据 Skew(X) 是正数、负数还是 0，分布可以是正偏、负偏或无偏。参见图 3.11。一个常用的经验法则是，对于正态曲线，偏度在 ±2.58 以内是可接受的。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_120_1.png)

图 3.11 形状度量 – 负偏、对称和正偏

![](img/91137c9ca9c22076d6a8198bb3ca97fa_121_0.png)

峰度表示频率分布的相对峰度或平坦度。峰度是 X 标准化分数的四阶矩。（参见图 3.12）

$$\text{Kurtosis (X)} = E\left[\left(\frac{X - \mu}{\sigma}\right)^4\right]$$

上述峰度计算总是给出一个正值。标准正态分布的峰度为 3。我们使用下面的方程来将其他曲线与标准正态分布进行比较。

$$\text{Kurtosis (X)} - \text{Kurtosis (standard normal)} = E\left[\left(\frac{X - \mu}{\sigma}\right)^4\right] - 3$$

该方程返回一个负值、零或正值，如图 3.12 所示。正峰度意味着曲线比正态分布更尖峭。负峰度意味着曲线更平坦。参见图 3.12。一个常用的经验法则是，对于标准正态曲线，峰度在 ±1.96 以内是可接受的。峰度表示分布中异常值的存在（及其影响）。

### 3.5.2 T 分布

‘t 分布’或学生 t 分布由威廉·西利·戈塞特（1876–1937）开发。作为爱尔兰都柏林吉尼斯啤酒厂的一名酿酒师，他开发了一种基于小样本的质量控制方法。由于吉尼斯禁止

## 3.5 连续概率分布

图 3.13 t分布与标准正态分布

![](img/91137c9ca9c22076d6a8198bb3ca97fa_122_0.png)

其员工发表研究成果，戈塞特以笔名“Student”发表了其工作。

t分布曲线是一条钟形对称曲线。随着样本量 n 的增加，t分布趋近于标准正态分布。参见图 3.13。t分布只有一个参数——自由度（df）。

df = n – 1，适用于t分布，其中 n 是样本量。

t分布的均值为0，其标准差为 √ [df / (df – 2)]。

### 3.5.3 卡方分布

卡方（χ2）分布是一种右偏的连续概率分布。设‘n’为正整数。一个具有卡方分布、自由度为‘df’的随机变量 x 的概率密度函数可以表示为。

```
f(x, df) = x^((df/2)-1) * e^(-x/2) / (2^(df/2) * τ(df/2)), if x > 0
if x <= 0; f(x, df) = 0.
```

（在上面的方程中，τ 是伽马函数）。

随着自由度的增加，卡方分布近似等于正态分布，如图 3.14 所示。（我们将在第4章讨论卡方分布的自由度）。曲线从左侧的零点开始，向右延伸至无穷大。卡方曲线下的总面积等于1。

图 3.14 卡方分布

![](img/91137c9ca9c22076d6a8198bb3ca97fa_123_0.png)

### 教程 3.5.1 t分布

```
import numpy as np
import seaborn as sb
import matplotlib.pyplot as plt

n = 10000
xTicks =np.arange(-5,6,1)
yTicks =list(np.arange(0,0.5,0.1))
df = [3,5,7]
df_leg = ['df=2','df=4','df=8','normal']
ls=['dashdot','dashed','dotted','solid']
l=0
for i in df:
    x = np.random.standard_t(i, size=n)
    sb.kdeplot(x,linestyle=ls[l])
    l+=1
x = np.random.normal(0, 1, size=n)
sb.kdeplot(x, color='black')
plt.legend(df_leg, fontsize=16)
plt.xlim(-5,5)
plt.xticks(xTicks, fontsize=16)
plt.yticks(yTicks, fontsize=16)
plt.xlabel('-∞ <-- t-Scores (σ) --> +∞', fontsize=16)
plt.ylabel('probability density', fontsize=16)
plt.title ('students t-Distribution for various df', fontsize=16)
plt.grid()
```

参见图 3-13：t分布与标准正态分布

### 教程 3.5.2 卡方分布

```
from scipy import stats
import numpy as np
import matplotlib.pyplot as plt

linestyles = [':', '--', '-.', '-']
yTicks =list(np.arange(0,0.19,0.03))
x = np.linspace(0, 99, 100)
deg_of_freedom = [5, 10, 15, 30]
i = 0
for df in deg_of_freedom:
    plt.plot(x, stats.chi2.pdf(x, df), linestyles[i])
    i = i+1
plt.xlim(0, 60)
plt.ylim(0, 0.18)
plt.xlabel('x')
plt.title('Chi-Square Distribution for various df', fontsize=16)
plt.legend(deg_of_freedom)
plt.xlabel(' Chi-Sqaure Scores (σ) --> +∞', fontsize=16)
plt.yticks(yTicks, fontsize=16)
plt.ylabel('probability density', fontsize=16)
plt.show()
```

参见图 3-14 卡方分布

## 3.6 抽样分布与中心极限定理

理解一个现象可以通过收集与该问题相关的整个群体（总体）中每个个体的信息来实现。这种方法通常被称为全面普查或人口普查。然而，在许多情况下，评估或测量总体中的每一项既不可行也不切实际，特别是对于成本效益分析。因此，信息是从总体的一个子集（称为样本）中获取的。这种方法被称为“抽样”。

### 3.6.1 抽样方法

用于抽样的方法分为（a）随机抽样或概率抽样，或（b）非随机抽样或判断抽样。参见图 3.15。让我们探讨各种随机抽样方法。简单随机抽样确保每个潜在样本被选中的可能性相等，并且总体中的每个项目都有同等机会成为样本的一部分。在系统抽样中，从一个随机点开始，按照时间、顺序或空间的固定间隔选择元素。在分层抽样中，总体被划分为相对同质的组（层），然后从每层中随机选择元素。整群抽样涉及将总体划分为组或群，并从这些群中随机抽取样本。这些单独的群作为整个总体的代表性子集。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_125_0.png)

图 3.15 抽样方法

### 3.6.2 中心极限定理

样本统计量所有可能值的概率分布称为抽样分布。对于正态总体，样本均值的分布遵循均值为（μ）、标准误为（σ/√n）的正态分布。

中心极限定理（CLT）指出，随着样本量的增加，对于所有具有有限方差的独立同分布变量的分布，抽样分布都近似于正态分布，并聚集在总体均值周围（Frost, n.d.; Frost 2023; Levin, 2011; Zaki & Meira, 2014）。

还应注意，对于大样本，样本比例的抽样分布将遵循均值为‘p’、标准误为‘√[pq/n]’的正态分布。

图 3.16 显示了从一大群家禽中测量鸡重量（以克为单位）的实验结果。我们抽取10个鸡的样本并计算均值（10个均值）。我们对样本量为10、50、500、1000和5000只鸡的样本重复上述实验。我们观察到，随着样本量的增大，样本均值的分布变得更接近正态分布，并且聚集得更紧密。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_126_0.png)

图 3.16 不同样本量的样本均值分布

样本统计量分布的标准差称为该统计量的标准误。标准误随样本量的增加而减小。确定适当的样本量取决于两个标准：

- 精度程度或允许误差的范围（e）。
- 对样本结果的置信程度（1 – α）。

### 教程 3.6.1 中心极限定理练习

```
import numpy as np
import matplotlib.pyplot as plt

mu, sigma, nPoultry = 100, 20, 50
samples = [50,100,1000,5000]

import seaborn as sns
mu, sigma, nPoultry = 100, 20, 50
ls=['dashdot','dashed','dotted','solid']
l=0
for nChicks in samples:
    S = 100
    for i in range(1, nPoultry):
        s = np.random.normal(mu, sigma, nChicks)
        S = np.append(S,s.mean())
plt.xlim(95,105)
sns.kdeplot(S,linestyle=ls[l])
l+=1
plt.legend(samples,loc='best',prop={"size":10}) #font size 10
t = 'distribution of the means of samples, for different sample sizes'
plt.title(t, fontweight=10)
plt.show()
```

参见图 3-16：样本均值的分布

## 3.7 点估计与区间估计

从数据样本计算出的统计量（例如均值）给出了样本所来自总体的点估计。然而，计算出的均值会因样本而异。因此，总体均值的确切值仍然难以捉摸。然而，总体均值位于某个区间内，并具有一定的置信度。研究人员根据其要求先验地选择置信水平。置信水平可以表示为

置信水平 = 100(1 - α)%

其中 α，显著性水平，用于我们的计算中。

常用的置信水平是90%、95%和99%。对应的 α 分别为0.10、0.05和0.01。

置信区间（CI）= 点估计 ± 误差范围。

误差范围包含两个实体——临界值和抽样分布变异性的度量。临界值是一个与先验设定的显著性水平 α 相对应的数字。它表示为 CV。

参见图 3.17。实线是点估计。临界值标记为点划线。在双侧检验中，总体参数的区间估计将位于临界值之间。虚线显示了在给定显著性水平下估计的可能误差。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_127_0.png)

表 3.4 样本统计量与总体参数

| 测量指标 | 样本统计量符号 | 总体参数符号 |
| :--- | :--- | :--- |
| 均值 | $\bar{x}$ | $\mu$ |
| 比例 | $p$ | $\pi$ |
| 方差 | $s^2$ | $\sigma^2$ |
| 标准差 | $s$ | $\sigma$ |
| 样本量 | $n$ | $N$ |

请注意，对于正态总体，样本均值的分布服从均值为 ($\mu$)、标准误为 ($\sigma/\sqrt{n}$) 的正态概率分布。因此，标准误 ($\sigma/\sqrt{n}$) 衡量了正态总体的变异性。误差范围可以用以下公式表示：

误差范围 $= z_{\alpha/2} * \sigma / \sqrt{n}$

样本统计量可用于推断总体的区间估计。例如，如果 $\bar{x}$ 是样本均值，我们可以根据所需的显著性水平，以一定的误差范围推断总体均值 $\mu$。更具体地说，在给定的显著性水平下，总体均值 $\mu$ 预期会落在 ($\bar{x}$ - 误差范围) 和 ($\bar{x}$ + 误差范围) 所界定的区间内。这是推断统计的基础。

表 3.4 列出了样本空间和总体中的统计量及其符号。在后续章节中，我们将探讨如何从样本统计量推断总体参数。

# 总结

本章涵盖了广泛的统计方法，将其分为描述性统计和推断性统计。描述性统计涉及通过表格、图形和图表等多种方式呈现数据，并运用箱线图、直方图和汇总统计等技术。讨论了算术平均数、几何平均数、中位数、众数和标准差等度量指标及其特点和应用。

推断性统计侧重于根据样本数据估计总体参数。概率概念包括事件、样本空间以及表示为零到一之间的分数或小数的概率。区分了离散型和连续型随机变量，并探讨了概率分布函数、二项分布、泊松分布和正态分布。偏度和峰度被解释为分布形状的度量指标。

概述了 t 分布、卡方分布及其参数和应用。介绍了抽样方法，包括随机（概率）抽样和非随机（判断）抽样。讨论了受中心极限定理 (CLT) 影响的抽样分布概念。CLT 指出，随着样本量的增加，抽样分布近似于正态分布。本章还强调了点估计、置信区间以及不同样本中计算均值的变化对于统计推断的重要性。

# 问题

### 理解题

- 1. 简要说明描述性统计中汇总统计的主要类别。
- 2. 描述偏度和峰度。
- 3. 描述以下概念，并建立适当的联系——随机实验、结果、样本空间和事件。
- 4. 定义概率。
- 5. 陈述概率公理。
- 6. 关于独立事件，定义以下内容：
    - a. 联合概率
    - b. 条件概率
- 7. 关于相互依赖事件，定义以下内容：
    - a. 统计相关事件的条件概率。
    - b. 统计相关事件的联合概率。
- 8. 陈述并解释贝叶斯定理。
- 9. 定义并解释随机变量，并举例说明。
- 10. 定义离散型随机变量的期望值。
- 11. 定义二项分布。
- 12. 定义泊松分布。
- 13. 定义正态分布。
- 14. 简要说明标准正态分布。
- 15. 简要说明随机抽样方法。
- 16. 陈述并解释中心极限定理。
- 17. 假设正态分布，定义均值的区间估计。

### 分析与应用

- 18. 描述性统计和推断性统计的关键区别是什么？每种类型的统计在何时适用？
- 19. 比较并对比均值、中位数和众数作为统计学中集中趋势度量指标的特点和用例。
- 20. 解释离散型随机变量和连续型随机变量之间的区别。提供每种类型的例子。
- 21. 解释当 n 增加而 p 保持不变时，二项分布的形状如何变化。给定一个 n=30、p=0.2 的二项分布，计算该分布的均值和标准差。结合现实场景解释结果。
- 22. 讨论泊松分布的均值 (λ) 和标准差 (σ) 之间的关系。使用泊松分布，计算在平均速率 (λ) 为 5 的区间内观察到三个或更少事件的概率。解释结果。
- 23. 给定两个独立事件 A 和 B，其中 P(A)=0.4，P(B)=0.3，计算联合概率 P(A 且 B) 以及条件概率 P(A|B) 和 P(B|A)。
- 24. 解释统计依赖性的概念及其对条件概率计算的影响。提供一个事件的结果影响另一个事件结果的例子。
- 25. 比较并对比简单随机抽样和分层抽样。在哪些研究场景下你会选择其中一种而不是另一种？为什么？
- 26. 解释整群抽样的优缺点。提供适合使用整群抽样的情境示例。
- 27. 比较正态分布数据集和非正态分布数据集的偏度和峰度值。讨论对统计分析的影响。
- 28. 描述中心极限定理及其在对总体进行统计推断中的作用。样本量如何影响中心极限定理的适用性？
- 29. 分析 t 分布和标准正态分布之间的差异。在统计分析中，何时会使用其中一种而不是另一种？
- 30. 你有一个学生成绩数据集。如何应用描述性统计来总结学生的表现？
- 31. 在一个呼叫中心，平均每小时接到 15 个电话。使用泊松分布计算下一小时恰好接到 10 个电话的概率。
- 32. 讨论泊松分布适用于建模事件（如事故率或网站流量）的情境。
- 33. 比较并对比二项分布和泊松分布的特点。在什么条件下，你会选择其中一种而不是另一种来建模特定场景？
- 34. 你正在进行一项调查以估计总体的平均收入。你将如何使用点估计和置信区间来报告你的发现？
- 35. 解释如何将正态分布的知识应用于生产环境中的质量控制。
- 36. 在一个制造过程中，产品重量服从正态分布，均值为 500 克，标准差为 10 克。计算随机选择的产品重量超过 515 克的概率。
- 37. 选取了一个由 12 名学生组成的小样本来评估他们的表现，使用 t 检验。给定样本均值为 85，样本标准差为 5，计算总体平均测试分数的 95% 置信区间。
- 38. 在一项医学研究中，研究人员检验两种治疗方法成功率不同的假设。解释如何使用卡方分布来分析数据并得出关于治疗效果的结论。
- 39. 描述一个应用卡方独立性检验的情境及其意义。

## 练习

本节的问题基于下面显示的两个数据集。数据描述请参考第 1 章。

- 企鹅（seaborn 数据集）
- ChickWeight（statsmodels 数据集 - https://www.statsmodels.org/stable/index.html）

#### 练习 3.1 箱线图

使用数据集 penguins。删除包含缺失值的行。生成箱线图：

- (a) 按物种和性别划分的质量
- (b) 按物种和岛屿划分的质量

#### 练习 3.2 直方图

使用数据集 penguins。删除包含缺失值的行。生成直方图：

- (a) 按物种划分的质量
- (b) 按岛屿划分的质量

#### 练习 3.3 散点图

使用数据集 penguins。删除包含缺失值的行。生成散点图：

- (a) 按物种划分的喙长与鳍长

#### 练习 3.4 条带图

使用数据集 penguins。删除包含缺失值的行。

- (a) 按岛屿和性别划分的体质量

#### 练习 3.5 随机数函数

- (a) 生成一个 3*2 的随机整数矩阵。
- (b) 生成一个 3*2 的随机浮点数矩阵。

## 练习 3.6 入院新冠患者的概率分布

假设在所有确诊为新冠阳性的患者中，有合并症的阳性率为 0.01。请绘制入院新冠患者的概率分布图。假设每天有 300 名患者到达，其中 100 人被检测为新冠阳性。使用二项分布和泊松分布。你更倾向于哪种分布，为什么？

# 参考文献

Fernandez-Granda C (2017) 数据科学的概率与统计。载于 *《数据科学的概率与统计》*
Frost J (n.d.) *《吉姆统计学》*。https://Statisticsbyjim.Com/Basics/Central-Limit-Theorem/
Frost, J. (2023). *《吉姆统计学》*。https://statisticsbyjim.com/basics/central-limit-theorem/
Hutten EH (1958) 概率与归纳。*《英国科学哲学杂志》*, 9(33). https://www.journals.uchicago.edu/doi/https://doi.org/10.1093/bjps/IX.33.43
Levin R (2011) 管理统计学。载于 *《统计学家》* (第 1 期). https://doi.org/10.2307/2348398
Malhotra NK (2020) 营销研究：应用导向（第七版）。*《培生教育》*
Zaki MJ, Meira W (2014) 数据挖掘与分析：基础概念与算法。剑桥大学出版社

# 第 4 章
假设检验

## 学习目标

- 理解假设检验的基础知识。
- 演示用于比较均值的 t 检验。
- 演示方差分析（ANOVA）检验。
- 演示卡方检验。

## 概述

在本章中，我们将讨论假设检验的基础知识，并探讨 t 检验、方差分析和卡方检验。

## 定义

协方差分析（ANCOVA）：如果自变量集合包含分类变量和度量变量，则该技术称为协方差分析（ANCOVA）。
方差分析（单因素方差分析）：单因素方差分析旨在比较两个或多个独立组的均值，以确定其对应的总体均值是否存在显著差异。
卡方检验：卡方独立性检验，也称为卡方关联性检验，是一种非参数统计检验。其目的是评估分类变量之间是否存在显著关联。

**补充信息** 在线版本包含补充材料，可访问 https://doi.org/10.1007/978-981-99-0353-5_4。

假设检验：在假设检验中，我们将样本数据分布的统计量与模型（t 分布、卡方分布等）的参数进行比较。如果样本与模型一致，则不拒绝原假设；否则，拒绝原假设并接受备择假设。

独立样本 t 检验：独立样本 t 检验比较样本中两个独立组的均值，以确定其对应的总体均值是否存在显著差异。

非参数检验：当变量为分类变量（名义或顺序变量）时，使用非参数检验，例如卡方检验。

单样本 t 检验：单样本 t 检验用于检验总体均值是否与假设值存在统计学上的差异。

配对样本 t 检验：配对样本 t 检验比较从同一受试者身上获得的两次测量的均值。例如，对产品的认知度和购买意愿。

参数检验：参数检验用于数值变量（比率尺度或区间尺度），例如 t 检验。

检验统计量：检验统计量是从数据样本计算得出的一个数值。

t 检验：当样本量较小或总体标准差未知时，对于均值比较，我们将优先选择 t 检验而非 z 检验。

第一类错误：假设检验中可能发生两类错误。当原假设为真时被拒绝，即发生第一类错误。

第二类错误：当原假设不应被拒绝时被拒绝，即发生第二类错误。第一类错误被认为比第二类错误更严重。

### 4.1 假设检验的基础

Jerzy Neyman 和 Egon Pearson 提出了假设检验理论。他们假设，无论对数据样本的实验结果如何，研究者永远无法确定其是否适用于总体。然而，基于两个参数——α（显著性水平）和 β（[1 − β] 称为检验功效）——研究者可以对实验成功的概率做出一定的结论。概率，或通常所说的 p 值，归功于 Ronald Fisher，他被认为是现代统计学和实验设计之父。

我们在前一章中看到，从随机样本数据计算出的统计量（例如均值）并不能给出总体参数的精确估计，因为统计量会因样本而异。然而，我们可以假设总体参数将以一定的置信度落在某个区间内。我们如何推断我们的假设是真还是假？实现这一目标的方法之一就是假设检验。

需要注意的是，检验主要有两大类。参数检验用于数值变量（比率尺度或区间尺度）。非参数检验用于分类变量（名义或顺序变量）。t 检验是参数检验；卡方检验是非参数检验。

#### 4.1.1 假设检验程序

在假设检验中（Duchesnay 2021; Levin 1984; Navidi n.d.; Rice 2007），我们将样本数据分布的统计量与模型（t 分布、卡方分布等）的参数进行比较。如果样本与模型一致，则不拒绝原假设；否则，拒绝原假设并接受备择假设。原假设是现状的陈述，即没有差异或没有效应。备择假设与原假设相反——它假设存在某种差异或效应。假设检验的一般程序如下（Malhotra 2020）。

1.  定义问题。
2.  建立原假设（H₀）和备择假设（Hₐ）。
3.  选择适当的检验。
4.  选择检验 H₀ 的显著性水平（α）。通常，α 设为 0.05。
5.  基于数据样本执行统计检验。通常，此步骤由统计软件包执行。它使用数据样本计算检验统计量，并找出与检验统计量相关的 p 值。
6.  分析检验结果。我们可以使用以下任一方法：
    -   如果计算出的统计量值落在临界区域内，则拒绝 H₀
    或者
    -   如果 p 值 <= α，则拒绝 H₀。否则，不拒绝 H₀。
7.  推断：解释结果并陈述我们的结论。

#### 4.1.2 假设的建立

假设检验从建立原假设和备择假设开始。下面给出一些关于总体均值（μ）假设检验的例子。

### 单样本 t 检验

关于总体均值（μ）的假设检验的原假设表示为
H₀: μ = μ₀，其中 μ₀ 是某个数值。

备择假设的建立取决于手头的问题。建立备择假设有三种方式。
$H_a: \mu \neq \mu_0$ (1) 双侧检验。
$H_a: \mu < \mu_0$ (2) 左尾检验。
$H_a: \mu > \mu_0$ (3) 右尾检验。

### 多样本检验

$H_0: \mu_1 = \mu_2 = \dots = \mu_k$，
其中
$\mu_1, \mu_2 \dots \mu_k$ 是不同总体的均值，
$H_a$：至少有一个均值 $\mu_i$ 与其他均值不同。

#### 4.1.3 第一类错误、第二类错误和显著性水平

如引言部分所述，无论对数据样本的实验结果如何，研究者永远无法确定其是否适用于总体。可能发生两类错误：第一类错误和第二类错误（Biau et al. 2010）。当原假设为真时被拒绝，即发生第一类错误。当原假设不应被拒绝时被拒绝，即发生第二类错误。第一类错误被认为比第二类错误更严重。用法庭类比，惩罚无辜者是第一类错误，而赦免有罪者是第二类错误。见表 4.1。

第一类错误的概率是 $\alpha$。它也称为显著性水平。研究者以使原假设被拒绝（当其为假时）的方式构建假设。第二类错误的概率是 $\beta$。检验的功效由 $(1-\beta)$ 表示。显著性水平 alpha ($\alpha$) 和检验功效 $(1-\beta)$ 成反比关系。如果功效接近 1，则假设检验在检测错误的原假设方面表现良好。理想情况下，$\alpha$ 和 $\beta$ 都应该很小。研究者可以设定 $\alpha$ 的值，但 $\beta$ 无法设定。

见图 4.1。垂直线显示临界值（CV）。在该图中，CV 设置为 z 分数 = 1.96，或 $\alpha = 0.05$（相当于右侧检验的 95% 置信水平）。这里，$\alpha$ 是临界值右侧的区域。

表 4.1 第一类和第二类错误

| | 概念 | | | 示例 | |
|---|---|---|---|---|---|
| | $H_0$ 为真 | $H_0$ 为假 | | $H_0$：被告是无辜的 | $H_0$：被告是有罪的 |
| 不拒绝 $H_0$ | 正确 | 第二类错误 | 赦免 | 正确 | 第二类错误 |
| 拒绝 $H_0$ | 第一类错误 | 正确 | 惩罚 | 第一类错误 | 正确 |

## 4.3 均值比较——独立样本 t 检验

图 4.1 H₀、Hₐ、临界值、显著性水平与检验功效

![](img/91137c9ca9c22076d6a8198bb3ca97fa_137_0.png)

零假设（H₀）曲线，β 是备择假设（Hₐ）曲线中落在临界值左侧的区域。可以观察到，如果临界值线向右移动，显著性水平（α）会增加，而检验功效（1—β）会降低。

## 4.2 均值比较概述

在后续章节中，我们将进行关于均值比较的假设检验教程。当样本量较小或总体标准差未知时，我们倾向于使用 t 检验（假设 t 分布）而非 z 检验（假设正态分布）。

我们可能关注单个总体参数，或者希望比较多个总体。在多个总体的情况下，它们可能是独立的或配对的。独立样本是从不同总体中随机抽取的——例如，不同的受访者群体，如男性和女性。如果对同一样本观察到不同的特征，则称样本是配对的——例如，受访者的身高和体重。

我们的教程将基于 t 检验和卡方检验。我们将以 0.05 作为目标显著性水平（α）。涵盖的教程如图 4.2 所示。

## 4.3 均值比较——独立样本 t 检验

独立样本 t 检验比较样本中两个独立组的均值，以确定相关的总体均值是否存在显著差异。此检验使用两个变量：

- 因变量或检验变量（企鹅的体重）应为数值变量（整数或浮点数）。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_138_0.png)

图 4.2 假设检验——均值比较——教程内容

- 自变量或分组变量（企鹅物种——‘Adelie’、‘Chinstrap’ 和 ‘Gentoo’）应为分类变量（名义或有序）。

假设两组的方差大致相等。当方差齐性假设不成立时，可以使用一种称为 Welch t 检验的变体。异常值会影响估计（参见第 2.8.2 节）。

### 两个独立样本 t 检验的假设

假设可以用两种方式表述。第一种表述易于理解。然而，通常检验的是第二种表述。

(1) H₀: μ₁ = μ₂（两个总体均值相等）。
Hₐ: μ₁ ≠ μ₂（两个总体均值不相等）。
(2) H₀: μ₁ - μ₂ = 0（两个总体均值之差 = 0）。
Hₐ: μ₁ - μ₂ ≠ 0（两个总体均值之差 ≠ 0）。

### 方差齐性的假设

独立样本 t 检验依赖于方差齐性的假设——即两组具有相同的方差。有许多检验方差齐性的方法（Bartlett 检验、Levene 检验等）。方差齐性的假设如下：

(a) H₀: σ₁² - σ₂² = 0（第 1 组和第 2 组的总体方差相等）。
(b) Hₐ: σ₁² - σ₂² ≠ 0（第 1 组和第 2 组的总体方差不相等）。

### t 检验公式，假设方差相等

当假设两个独立样本来自具有相同方差（σ₁²=σ₂²）的总体时，t 统计量可以表示如下（Malhotra 2020）。当假设方差相等时，自由度为 (n₁+n₂ −2)。

$$t = \frac{\bar{x}_1 - \bar{x}_2}{s_p\sqrt{1/n_1 + 1/n_2}}$$

其中

$\bar{x}_1, \bar{x}_2$ 是样本 1 和样本 2 的均值，
$n_1, n_2$ 是样本 1 和样本 2 的大小，
$s_1, s_2$ 是样本 1 和样本 2 的标准差，
$s_p$ 是合并标准差，表示如下：

$$S_p = \sqrt{\frac{[n_1 - 1]s_1^2 + (n_2 - 1)s_2^2}{n_1 + n_2 - 2}}$$

### t 检验公式，假设方差不相等

我们可以假设总体方差相等来合并样本方差（sp）。否则，我们不能合并样本方差。当假设两个独立样本来自具有不等方差（σ₁²≠σ₂²）的总体时。t 统计量计算如下。

$$t = \frac{\bar{x}_1 - \bar{x}_2}{\sqrt{s_1^2/n_1 + s_2^2/n_2}}$$

当不假设方差相等时，自由度是加权调和平均数，权重为样本大小 $n_1, n_2$。计算如下：

$$df = \frac{\left(\frac{s_1^2}{n_1} + \frac{s_2^2}{n_2}\right)^2}{\frac{1}{n_1-1}\left(\frac{s_1^2}{n_1}\right)^2 + \frac{1}{n_2-1}\left(\frac{s_2^2}{n_2}\right)^2}$$

### 两个独立样本 t 检验示例

企鹅数据集描述

```
来自三个岛屿、三个物种的 342 只企鹅的数据
RangeIndex: 344 entries, 0 to 343

# Column              Non-Null Count  Dtype
--- ------              --------------  -----
 0   species             344 non-null    object
 1   island              344 non-null    object
 2   bill_length_mm      342 non-null    float64
 3   bill_depth_mm       342 non-null    float64
 4   flipper_length_mm   342 non-null    float64
 5   body_mass_g         342 non-null    float64
 6   sex                 333 non-null    object
```

参考企鹅数据集。我们想知道不同企鹅物种的体重是否存在差异。

## 答案：

我们将遵循图 4.3 中的 t 检验示意图。当样本量较小或总体标准差（σ）未知时，我们倾向于使用 t 检验（否则使用 z 检验）。由于总体参数（σ）未知，本教程将使用 t 检验。我们将显著性水平 α 设置为 0.05。

我们首先需要获取描述性数据统计——参见教程第 4.1 节、图 4.4 和企鹅数据集描述。我们将遵循下面显示的假设检验详细步骤。步骤 5、6 和 7 在程序代码中作为注释进行了解释。

1.  定义问题。
    我们有关于企鹅的数据。有三种企鹅物种。我们想知道不同企鹅物种的体重是否存在差异。
2.  建立零假设（H₀）和备择假设（Hₐ）。
    H₀₁: μ₁ = μ₂, Hₐ₁: μ₁ ≠ μ₂（比较 Adelie 和 Chinstrap）。
    H₀₂: μ₁ = μ₃, Hₐ₂: μ₁ ≠ μ₃（比较 Adelie 和 Gentoo）。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_140_0.png)

![](img/91137c9ca9c22076d6a8198bb3ca97fa_141_0.png)

图 4.4 多个箱线图——按物种和岛屿划分的体重

H₀₃: μ₂ = μ₃, Hₐ₃: μ₂ ≠ μ₃（比较 Chinstrap 和 Gentoo）。

3.  选择适当的检验。
    我们需要比较三个物种企鹅总体的体重均值（三个独立样本）。
    因此，我们选择 **独立样本 t 检验**。

4.  检查方差齐性。
    t 检验的计算公式取决于总体方差是相同还是不同。有许多比较方差的检验方法。当我们确定底层总体具有正态分布时，使用 **Bartlett 检验**。对于非正态分布，使用 **Levene 检验**。
    检验的零假设是所有样本的方差相等。
    H₀: σ₁² = σ₂² = ... = σₖ²。
    备择假设是一对或多对方差不相等。
    我们将在显著性水平（α）为 0.05 下进行 **Bartlett 检验**。
    （如果 p 值 <= α，则拒绝 H₀。否则，不拒绝 H₀）。

5.  为 t 检验选择显著性水平（α）。
    α = 0.05。

6.  进行统计检验，设置方差相等 = True 或 False。

7.  分析检验结果。
    如果 p 值 <= α，则拒绝 H₀。否则，不拒绝 H₀。

8.  推断：解释结果并陈述我们的结论。

### 教程 4.3 两个独立样本 t 检验

```python
import pandas as pd
import seaborn as sb
from scipy import stats
```

### 教程 4.3.1 数据设置；描述性统计

```python
d=sb.load_dataset('penguins')
d.info()
d.columns
['species', 'island',
    'bill_length_mm', 'bill_depth_mm', 'flipper_length_mm',
    'body_mass_g', 'sex']
    species = ['Adelie', 'Chinstrap', 'Gentoo']
    island  = ['Biscoe','Dream','Torgersen']
d.dropna(inplace=True)  # 删除任何单元格为空值的行
d.shape
sb.set(font_scale=1.5)
sb.boxplot(x='species',y='body_mass_g',data=d)
sb.boxplot(x='species',y='body_mass_g',hue='island',data=d)
```

参见图 4-4：多个箱线图

### 教程 4.3.2 Bartlett 检验 - 检查方差齐性

```python
s_Ad=d[d['species']=='Adelie']    # 物种_Adelie
s_Ch=d[d['species']=='Chinstrap']  # 物种_Chinstrap
s_Ge=d[d['species']=='Gentoo']     # 物种_Gentoo
```

Bartlett 检验：用于检查方差齐性，当我们不确定分布是否为正态时
H₀：样本 body_mass 的方差相等
Hₐ：样本 body_mass 的方差不相等

```python
bts, p = stats.bartlett(s_Ad.body_mass_g,s_Ch.body_mass_g)
p
```

p = 0.097; p > 0.05; 未能拒绝 H₀
样本 _Ad 和 _Ch 的 body_mass 方差相等

```python
bts, p = stats.bartlett(s_Ad.body_mass_g,s_Ge.body_mass_g)
p
```

p = 0.307; p > 0.05; 未能拒绝 H₀
样本 _Ad 和 _Ge 的 body_mass 方差相等

```python
bts, p = stats.bartlett(s_Ch.body_mass_g,s_Ge.body_mass_g)
p
```

p = 0.017; p < 0.05; 拒绝 H₀
样本 _Ch 和 _Ge 的 body_mass 方差不相等

### 教程 4.3.3 独立样本 t 检验 - 双尾 - 方差相等

零假设 H₀：样本 s1 和 s2 的 body_mass 均值相等
备择假设 Hₐ：样本 s1 和 s2 的 body_mass 均值不相等

```python
ti_Ad_Ch, p = stats.ttest_ind(s_Ad.body_mass_g,s_Ch.body_mass_g,
    equal_var = True)
p
```

## 4.3.4 独立样本 t 检验 - 双尾 - 方差不等

零假设 H0：样本 s1、s2 的 body_mass 均值相等
备择假设 Ha：样本 s1、s2 的 body_mass 均值**不**相等

```python
ti_Ch_Ge, p = stats.ttest_ind(s_Ch.body_mass_g, s_Ge.body_mass_g,
    equal_var=False)
round(p, 3)
p
```

p ≈ 0.000。即 p < 0.05；零假设被拒绝。
样本 s_Ch、s_Ge 的 body_mass 均值**不**相等。
因此，Gentoo 和 Chinstrap 物种的体重存在差异。

推论：
1.  Adelie 和 Chinstrap 物种的体重**无**差异
2.  Adelie 和 Gentoo 物种的体重存在差异
3.  Gentoo 和 Chinstrap 物种的体重存在差异

## 4.4 单样本 T 检验

单样本 t 检验用于检验一个总体的均值是否与某个假设值存在统计学上的差异。检验变量（例如企鹅的体重）应为数值变量（整数或浮点数）。该检验假设方差齐性（即样本数据与总体的方差相同）。异常值会影响估计结果。
单样本 t 检验的检验统计量计算如下：

$$t = \frac{\bar{x} - \mu_0}{S_{\bar{x}}}$$

其中
$\bar{x}$ 是样本均值，
$\mu_0$ 是检验值。
$s_{\bar{x}}$ 是均值的估计标准误，计算公式为

$$s_{\bar{x}} = \frac{s}{\sqrt{n}}$$

s = 样本标准差，
n 是样本量。

总体均值 (μ) 的单样本检验有以下三种形式。

### (1) 假设：总体均值等于检验值 (μ = μ₀)

H₀₁: μ = μ₀; (Hₐ₁: 总体均值等于给定数值 μ₀)。
Hₐ₁: μ ≠ μ₀ (Hₐ₁: 总体均值不等于给定数值 μ₀)。
零假设期望总体均值落在 μ − α/2 和 μ + α/2 之间。如果计算出的统计量落在给定自由度的 t 统计量 (t) 的 t−α/2 和 t+α/2 之间，则不能拒绝零假设。

这在图 4.5 中有图示说明。此处 α 是显著性水平，通常设为 0.05；μ 是总体均值；μ₀ 是检验值。红线所围成的区域表示非拒绝域。位于 (μ − α/2) 红线左侧和位于 (μ + α/2) 红线右侧的区域是拒绝域。如果从数据集计算出的 t 统计量值超出了给定自由度的临界值，则拒绝零假设。注意，在 t 检验的情况下，自由度为样本量减 1（即 n − 1）。

### (2) 假设：总体均值大于检验值 (μ > μ₀)

H₀₂: μ = μ₀; (H₀₂: 总体均值等于给定数值 μ₀)。
Hₐ₂: μ > μ₀ (Hₐ₂: 总体均值大于给定数值 μ₀)。
这在图 4.6a 中有图示说明。此处 α 是显著性水平，通常设为 0.05；μ 是总体均值；μ₀ 是某个数值。如果从数据集计算出的 t 统计量小于给定自由度的临界值，则拒绝零假设。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_144_0.png)

![](img/91137c9ca9c22076d6a8198bb3ca97fa_145_0.png)

(a) H02: μ < μ0

(b) H03: μ > μ0

图 4.6 假设检验：单侧 t 检验

### (3) 假设：总体均值小于检验值 (μ < μ₀)

H03: μ = μ₀; (H02: 总体均值等于给定数值 μ₀)。
Ha3: μ > μ₀ (Ha2: 总体均值小于给定数值 μ₀)。
这在图 4.6 中有图示说明。此处 α 是显著性水平，通常设为 0.05；μ 是总体均值；μ₀ 是某个数值。如果从数据集计算出的 t 统计量值大于给定自由度的临界值，则拒绝零假设。

## 单样本 t 检验示例

参考企鹅数据集。进行以下检验：

-   探究 Adelie 物种企鹅的体重是否大于 3.6 kg。
-   探究 Adelie 物种企鹅的体重是否小于 3.6 kg。
-   给出 Adelie 物种企鹅体重的估计值。

## 答案：

我们将遵循“第 4.3 节”中阐述的方法来比较均值。查看图 4.3 中 t 检验的示意图。由于总体标准差 (σ) 未知，我们倾向于使用 t 检验，显著性水平为 α = 0.05。

## 教程 4.4 单样本 t 检验

### 教程 4.4.1 数据设置

```python
import seaborn as sb # for loading the iris dataset
import matplotlib.pyplot as plt # for graphics
from scipy import stats
import numpy as np

d = sb.load_dataset('penguins')
d.dropna(inplace=True)
s_Ad = d[d['species'] == 'Adelie'] # species_Adeline
s_Ch = d[d['species'] == 'Chinstrap'] # species_Chinstrap
s_Ge = d[d['species'] == 'Gentoo'] # species_Gentoo
```

参见图 4-4，按物种划分的体重箱线图

### 教程 4.4.2 单样本 t 检验：体重均值 > 3600 吗？

零假设 Ho：企鹅体重均值 = 3600
备择假设 Ha：企鹅体重均值 > 3600
注意参数 alternative (Ha) = 'greater'

```python
tscore, pvalue = stats.ttest_1samp(s_Ad.body_mass_g,
    popmean=3600, alternative='greater')
```

pvalue = 0.029; p < 0.05; 零假设被拒绝
因此，均值 > 3600

### 教程 4.4.3 单样本 t 检验：体重均值 < 3800 吗？

零假设 Ho：企鹅体重均值 = 3800
备择假设 Ha：企鹅体重均值 < 3800
注意参数 alternative (Ha) = 'less'

```python
tscore, pvalue = stats.ttest_1samp(s_Ad.body_mass_g,
    popmean=3800, alternative='less')
```

pvalue = 0.007; p < 0.05; 零假设被拒绝
因此，均值 < 3800

### 教程 4.4.4 单侧 t 检验的交叉验证

根据中心极限定理，总体均值预期落在样本均值 +/- 标准差 / sqrt(n) 之间，其中 n 是样本量

```python
import math
mu = np.round(s_Ad.body_mass_g.mean(), 2) # 3706.16
s = s_Ad.body_mass_g.std() # 458.62
n = len(s_Ad.body_mass_g) # 146
sigma = s / math.sqrt(n)
sigma = np.round(sigma, 2)
print('estimate of population mean: ', mu, '+/-', sigma)
```

总体均值估计：3706.16 +/- 37.96

推论：
1.  均值 > 3600
2.  均值 < 3800
3.  均值的区间估计为 3706.16 +/- 37.96

## 4.5 均值比较——配对样本

此检验比较从同一受试者身上获取的两次测量的均值。配对测量的一些应用包括：

-   对产品的认知与购买意愿。
-   对品牌的忠诚度与客户满意度。
-   处理前后的产量（在两个不同时间点）。
-   医疗处理前后的健康参数（在两个不同时间点）。

配对样本 t 检验旨在确定统计证据是否表明配对观测值之间差值的均值与零有显著差异。数据由两个连续数值变量（整数或浮点数）组成。对于非正态分布的配对均值比较，我们可以使用 Wilcoxon 符号秩检验。与其他 t 检验一样，异常值也会影响配对 t 检验的估计。

单样本 t 检验的检验统计量计算如下：

```
t = X_diff / S_x
```

其中

X_diff 是配对观测值差值的均值，

```
t = X_diff / s_x
```

s_x 是由下式给出的均值估计标准误

```
s_x = S_diff / sqrt(n)
```

S_diff 是配对观测值差值的标准差，n 是样本量。

### 假设表述

假设可以用两种方式表述。第一种表述易于理解。然而，实际检验的是第二种表述。这可以在图 4.6 中可视化。

(1) H0: μ1 = μ2（两个总体均值相等）。
Ha: μ1 ≠ μ2（两个总体均值不相等）。
(2) H₀: μ₁ - μ₂ = 0（两个总体均值之差 = 0）。
Hₐ: μ₁ - μ₂ ≠ 0（两个总体均值之差 ≠ 0）。

## 配对样本 t 检验示例

一位零售店经理为即将到来的季节性促销活动调查了 30 位顾客。测量了四个特征——购买意愿、产品认知度、品牌认知度和品牌忠诚度——均采用 {0...7} 的区间尺度。假设显著性水平为 0.05。探索影响购买决策的特征。

## 教程 4.5 配对样本 t 检验

```
from scipy import stats
import numpy as np

purchase_intent=[5,6,5,5,2,4,4,4,5,6,5,4,2,5,6,3,6,3,5,5,2,5,5,5,5,5,5,5,5,5]
product_aware=[5,6,5,5,5,3,5,5,5,2,6,4,4,5,6,3,6,6,5,5,5,4,5,5,5,5,4,5,5,6]
brand_aware=[5,6,5,5,5,4,5,5,5,6,6,6,6,6,6,6,5,5,5,4,5,5,5,5,5,5,3,6]
brand_loyal=[5,6,5,5,5,4,6,5,6,6,5,5,6,6,6,5,5,5,5,5,5,5,4,5,5,5,6,5,5]

H₀: 品牌忠诚度和购买意愿的均值相等
Hₐ: 品牌忠诚度和购买意愿的均值不相等
tps, p = stats.ttest_rel(brand_loyal,purchase_intent)
p # 0.004
p 值小于 0.05；拒绝 H₀
因此，品牌忠诚度和购买意愿不相等

H₀: 品牌认知度和购买意愿的均值相等
Hₐ: 品牌认知度和购买意愿的均值不相等
tps, p = stats.ttest_rel(brand_aware, purchase_intent)
p # 0.012
p 值小于 0.05；拒绝 H₀
因此，品牌认知度和购买意愿不相等

H0: 产品认知度和购买意愿的均值相等
Ha: 产品认知度和购买意愿的均值不相等
tps, p = stats.ttest_rel(product_aware, purchase_intent)
p # 0.284
p 值大于 0.05；未能拒绝 H₀
产品认知度和购买意愿相等
```

推论：-

- 1. 品牌忠诚度不影响购买意愿。
- 2. 品牌认知度不影响购买意愿。
- 3. 产品认知度影响购买意愿。

建议：-

开展促销活动，将品牌忠诚度和/或品牌认知度转化为购买意愿。

## 4.6 单因素方差分析

单因素方差分析的目标是比较两个或多个独立组的均值，以确定相关的总体均值是否存在显著差异。待分析的因变量应为数值型（例如，企鹅的体重）。自变量应为分类型（例如，企鹅物种）。自变量将样本划分为两个或多个互斥的因子水平或组。假设不同组表现出的方差大致相等。异常值会影响估计。

如果正态性、方差齐性或关于异常值的假设不满足，我们可以使用 Kruskal-Wallis 检验。单因素方差分析仅涉及一个分类变量或单个因子。如果涉及两个或多个因子，则分析称为“n因素方差分析”。如果自变量集包含分类变量和度量变量，则该技术称为协方差分析（ANCOVA）。在这种情况下，分类自变量仍被视为因子，而度量自变量则称为协变量。

关于单因素方差分析的假设可以表示如下：
H₀: μ₁ = μ₂ = μ₃ = ... = μₖ（“所有总体均值相等”）。
Hₐ: k 个总体均值（μᵢ）中至少有一个与其他不相等。

单因素方差分析使用 F 统计量来评估组均值是否存在显著差异。F 统计量可以表示为（Malhotra 2020）：

```
F = SSR/(k - 1) / SSE/(n - k - 1)
```

其中

SSR = 回归平方和，自由度为 k-1，
SE = 误差平方和，自由度为 n-k-1，
k 是组数（分类变量的因子水平），
n = 样本量。

130

4 假设检验

图 4.7 按饮食分类的鸡体重

![](img/91137c9ca9c22076d6a8198bb3ca97fa_150_0.png)

## 单因素方差分析示例

“ChickWeight”数据集包含从第 1 天到第 21 天鸡的体重数据。它们被分为四组，并给予四种不同的“饮食”。探索“饮食”对“鸡体重”的影响，参见图 4.7。

### 教程 4.6 方差分析

#### 教程 4.6.1 数据设置

```
import pandas as pd
import seaborn as sb
import numpy as np
import scipy.stats as ss
import matplotlib.pyplot as plt

import statsmodels.api as sm
d =sm.datasets.get_rdataset("ChickWeight").data
d.columns
d.info()
```

```
RangeIndex: 578 entries, 0 to 577
Data columns (total 4 columns):
 #   Column            Non-Null Count  Dtype
---  ------            --------------  -----
 0   weight            578 non-null    int64
 1   Time              578 non-null    int64
 2   Chick             578 non-null    int64
 3   Diet              578 non-null    int64
```

```
sb.boxplot(y='weight', x='Diet', data=d)
plt.xlabel('Diet Category', fontsize=16)
plt.ylabel('Weight', fontsize=16)
plt.title('Chicken Weight on Four Different Diet', fontsize=16)
```

参见图 4-7：按饮食分类的鸡体重

### 教程 4.6.2 单因素方差分析 / F 检验

```
c1=d[d.Diet== 1].weight
c2=d[d.Diet== 2].weight
c3=d[d.Diet== 3].weight
c4=d[d.Diet== 4].weight
```

F 检验用于检查所有分布的均值是否相等
Ho: c1均值 = c2均值 = c3均值 = c4均值
Ha: 至少有一个组的均值与其他组不同

```
f, p = ss.stats.f_oneway(c1, c2, c3, c4)
round(p,3) #0.000
```

p 值 < 0.05。拒绝原假设
至少有一个组的均值与其他组不同

### 教程 4.6.3 Bartlett 检验

Bartlett 检验：在不假设分布正态性的情况下，检查方差的齐性

```
bts, p = ss.bartlett(c1, c2, c3, c4)
round(p,3) #p = 0.000; p < 0.05
```

至少有一个组的方差与其他组不同

### 教程 4.6.4 假设正态分布，检查成对均值

```
ss.stats.f_oneway(c1,c2)    #p <=0.05;  均值相等
ss.stats.f_oneway(c1,c3)    #p <=0.05;  均值相等
ss.stats.f_oneway(c1,c4)    #p <=0.05;  均值相等
ss.stats.f_oneway(c2,c3)    #p <=0.05;  均值相等
ss.stats.f_oneway(c2,c4)    #p = 0.166; 均值不相等
ss.stats.f_oneway(c3,c4)    #p = 0.449; 均值不相等
```

### 教程 4.6.5 成对 t 检验

基于上面进行的 Bartlett 检验，设置 equal_var 为 True 或 False
Ho: mi = mj
Ha: mi != mj

```
ss.stats.ttest_ind(c1,c2,equal_var = True)  #(1) #p < 0.05
ss.stats.ttest_ind(c1,c3,equal_var = True)  #(2) #p < 0.05
ss.stats.ttest_ind(c1,c4,equal_var = True)  #(3) #p < 0.05
ss.stats.ttest_ind(c2,c3,equal_var = True)  #(4) #p < 0.05
ss.stats.ttest_ind(c2,c4,equal_var = False) #(5) #p = 0.166
ss.stats.ttest_ind(c3,c4,equal_var = False) #(6) #p = 0.448
```

解释：-
在四组成对比较中，均值差异具有统计学意义，因为 p 值 < 0.05。
然而，没有足够的证据得出以下两组均值存在显著差异的结论，因为 p 值 > 0.05。
C2-体重 不等于 C4-体重
C3-体重 不等于 C4-体重

为了进行健全性检查，让我们打印每组的平均体重。

```
print(c1.mean(),c2.mean(),c3.mean(),c4.mean())
102.64  122.61  142.95  135.26
```

根据统计检验和体重的平均值，我们观察到饮食 4 优于饮食 1。然而，饮食 3 优于饮食 1 和饮食 2。因此，推荐饮食 3。

## 4.7 卡方独立性检验

卡方独立性检验，或称卡方关联检验，是一种非参数检验。该检验的目标是确定分类变量之间是否存在关联。此检验使用列联表（交叉表或双向表）。行代表一个变量的类别，而列代表另一个变量的类别。每个变量必须有两个或更多类别。表中的每个单元格表示特定类别组合的案例总数。
卡方检验的假设可以用两种方式表达。它们在不同情况下都很有用。

- (1) H₀：“变量 1 与变量 2 独立”。
    Hₐ：“变量 1 依赖于变量 2”。
- (2) H₀：“变量 1 与变量 2 不相关”。
    Hₐ：“变量 1 与变量 2 相关”。

卡方独立性检验的检验统计量记为 χ²，计算如下（Malhotra 2020）。请参阅表 4.2 和教程 4.5 以更好地理解。

χ² = Σ (f₀ - fₑ)² / fₑ

其中
f₀ 是观测值，
fₑ 是期望值 = nᵣn_c/n，
nᵣ 是行中所有单元格的总和，
n_c 是列中所有单元格的总和，
n 是样本量。

## 4.7 独立性卡方检验

表 4.2 交叉表——按日期/性别划分的餐厅客流量

| | 男性 | 女性 | 合计 | | 男性 | 女性 | 合计 | | 男性 | 女性 | 合计 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 周四 | 30 | 32 | 62 | 周四 | 40 | 22 | 62 | 周四 | 2.50 | 4.55 | |
| 周五 | 10 | 9 | 19 | 周五 | 12 | 7 | 19 | 周五 | 0.33 | 0.57 | |
| 周六 | 59 | 28 | 87 | 周六 | 56 | 31 | 87 | 周六 | 0.16 | 0.29 | |
| 周日 | 58 | 18 | 76 | 周日 | 49 | 27 | 76 | 周日 | 1.65 | 3.00 | |
| | 157 | 87 | 244 | | 157 | 87 | 244 | | $\chi^2 = \sum \frac{(f_o-f_e)^2}{f_e} =$ | | **13.05** |

计算得到的 $\chi^2$ 值与 $\chi^2$ 分布表中的临界值进行比较，其中自由度 df = (R - 1)(C - 1)，并选择置信水平。如果计算得到的 $\chi^2$ 值 > 临界 $\chi^2$ 值（可从 $\chi^2$ 表中查得），则拒绝原假设。自由度为 10 的 $\chi^2$ 概率分布（临界值为 18.307）如图 4.8 所示。如果根据实验数据计算出的 $\chi^2$ 大于 18.307，则在 95% 的置信水平下拒绝原假设。

或者，如果与计算出的 $\chi^2$ 相关的 p 值 < 0.05，我们也拒绝原假设。拒绝意味着两个分类变量之间存在显著的关联或依赖关系。

**示例** 参见表 4.2。一位餐厅经理想知道一周内的客流量是否因性别而异。表 4.2 显示了按日期和性别划分的餐厅客流量交叉表。例如，第一个表中的第一个数据单元格值为 30，表示周四有 30 名男性顾客在餐厅。让我们应用假设检验的临界值法。

解释与推断：

- df = (r-1) * (c-1) = 3 * 1 = 3
- (df = 3) 的卡方临界值为 7.8。
- 计算得到的卡方统计量 = 13。
- 由于计算得到的卡方统计量 (13) > 临界值 (7.81)，因此拒绝独立性原假设。
- 男性客流量和女性客流量在各天的分布不同。

## 卡方检验示例

“小费”数据集包含从一家餐厅收集的两个半月的数据。变量包括服务日期（周四至周日）、按性别划分的客流量、账单金额、小费、支付账单者的性别等。调查一周内的客流量是否因性别而异。应用两种假设检验方法：(a) p 值法和 (b) 临界值法。

## 教程 4.7 卡方检验 - 餐厅小费 - 客流量

### 教程 4.7.1 数据设置

```python
from scipy import stats
import matplotlib.pyplot as plt
import seaborn as sb
import pandas as pd

d=sb.load_dataset('tips')
d.info( )
```

```
RangeIndex: 244 entries, 0 to 243
Data columns (total 7 columns):
 #   Column        Non-Null Count  Dtype  
---  ------        --------------  -----  
 0   total_bill    244 non-null    float64
 1   tip           244 non-null    float64
 2   sex           244 non-null    category
 3   smoker        244 non-null    category
 4   day           244 non-null    category
 5   time          244 non-null    category
 6   size          244 non-null    int64  
dtypes: category(4), float64(2), int64(1)
```

```python
d.columns #'total_bill','tip','sex','smoker','day','time','size']
d.day.unique()   # ['Sun', 'Sat', 'Thur', 'Fri']
d.time.unique()  # ['Dinner', 'Lunch']
d.sex.unique()   # ['Female', 'Male']
```

### 教程 4.7.2 绘制客流量与性别的交叉表

```python
ct = pd.crosstab(d.day, d.sex)
print(ct)
```

## 4.7 独立性卡方检验

sex Male Female
day
Thur 30 32
Fri 10 9
Sat 59 28
Sun 58 18
该表有 4 行 2 列。
自由度 (df) = (r-1)x(c-1) = 3x1 = 3

```python
plt.rcParams.update({'font.size': 16})
plt.plot(ct.Male,linestyle='--')
plt.plot(ct.Female,linestyle='-')
plt.legend(['Male','Female'])
```

参见图 4-9 (a)：客流量 - 相关卡方统计量

### 教程 4.7.3 卡方检验 / p 值法

Ho：客流量与性别无关

```python
chi2, p, df, exp = stats.chi2_contingency(ct)
print (chi2, df)
```

卡方统计量 = 13.22，自由度 = 3

```python
print (p) # 0.004
```

基于 p 值的推断：
由于 p < 0.05，拒绝独立性原假设。
客流量与性别相关。
男性和女性的客流量在各天有所不同。

### 教程 4.7.4 卡方检验 / 临界值法

alpha = 0.05 -> 置信区间系数 = 0.95
自由度 df 已在上文计算得出 (df=3)
计算临界值

```python
CV = stats.chi2.ppf(Confidence_Interval_Coefficient, df) # 7.814
```

基于临界值的推断：
参见图 4-9 (b)：客流量 - 相关卡方统计量
df = (r-1)*(c-1) = 3*1 =3
(df=3) 的卡方临界值为 7.81
计算得到的卡方统计量 = 13.22
由于计算得到的卡方统计量 (13.22) > 临界值 (7.81)，因此拒绝独立性原假设。因此，我们推断男性和女性客流量在各天的分布不同。
男性和女性的客流量在各天有所不同。男性客流量高于女性客流量 - 交叉表如下所示：

| | 男性 | 女性 |
|---|---|---|
| 周四 | 30 | 32 |
| 周五 | 10 | 9 |
| 周六 | 59 | 28 |
| 周日 | 58 | 18 |

# 数据分析实战

> **酿酒与农业领域的统计研究**
卡尔·皮尔逊、威廉·西利·戈塞特和罗纳德·A·费舍尔被认为是现代统计学的奠基人。卡尔·皮尔逊（1857–1936）于 1911 年在伦敦大学学院创立了世界上第一个统计系。他的贡献包括**相关系数**、矩法、**卡方**分布（1900 年）和**主成分分析**。他在生物计量学和气象学领域做出了重大贡献。
威廉·西利·戈塞特（1876–1937）是都柏林吉尼斯啤酒厂的酿酒师。他观察到，当时使用大样本量的现有统计技术对他必须处理的小样本量并不适用。这导致了 **t 检验**和 t 分布（1908 年）的发展。1906 年至 1907 年间，戈塞特受雇于皮尔逊在伦敦的实验室，专注于二项分布的泊松极限、均值、标准差和相关系数的抽样分布等课题。
罗纳德·A·费舍尔（1890–1962）于 1918 年发展了“方差分析（**ANOVA**）”方法，该方法将 t 检验推广到比较两个以上的均值。1919 年至 1933 年间，他在英国洛桑农业研究院的农业领域工作，开发了随机实验设计。1936 年，他引入了著名的鸢尾花数据集来示例判别分析。费舍尔的其他主要贡献包括最大似然法、 fiducial 推断、各种抽样分布的推导等。与 J. B. S. 霍尔丹和休厄尔·赖特一起，费舍尔是群体遗传学的三位主要奠基人之一。

# 总结

杰尔兹·内曼和埃贡·皮尔逊提出了假设检验理论。他们假设，无论数据样本的实验结果如何，研究者永远无法确定它是否适用于总体。然而，基于两个参数——显著性水平和检验功效，研究者可以对实验成功的概率做出具体结论。概率值，通常称为 p 值，通常与罗纳德·费舍尔相关联，他被公认为现代统计学和实验设计的奠基人。

在假设检验中，我们将样本数据分布的统计量与模型（t 分布、卡方分布等）的参数进行比较。如果样本与模型一致，则不拒绝原假设；否则，拒绝原假设而接受备择假设。拒绝原假设的标准涉及一个检验统计量。检验统计量是从数据样本计算出的一个数值。

检验主要分为两大类。参数检验用于数值变量（比率尺度或区间尺度）。非参数检验用于分类变量（名义尺度或顺序尺度）。t 检验是参数检验，卡方检验是非参数检验。

假设检验中可能出现两类错误。第一类错误发生在原假设为真时却被拒绝。第二类错误发生在原假设不应被拒绝时却被拒绝。第一类错误被认为比第二类错误更严重。第一类错误的概率是 α，也称为显著性水平。第二类错误的概率是 β。检验的功效由 (1 – β) 表示。

在比较均值时，当处理小样本量或未知的总体标准差时，t 检验优于 z 检验。独立样本 t 检验评估样本中两个独立组的均值是否存在显著差异，假设方差相等。当不假设方差相等时，Welch t 检验是一种替代方法。异常值会影响估计。单样本 t 检验检验总体均值是否与假设值不同。配对样本 t 检验比较同一受试者的两个测量值的均值，例如产品认知度和购买意向。

单因素方差分析旨在比较两个或多个独立组的均值，以确定相关的总体均值是否存在显著差异。如果正态性或方差齐性等假设不满足，可以使用 Kruskal-Wallis 检验。单因素方差分析涉及单个分类变量，而“n 因素方差分析”则考虑多个因素。协方差分析（ANCOVA）在自变量中纳入了分类变量和度量变量。

独立性卡方检验是一种非参数检验，它使用列联表来确定分类变量之间是否存在关联。行代表一个变量的类别，列代表另一个变量的类别。

# 问题

**理解题：**

- 1. 比较并对比检验统计量与总体参数。
- 2. 简要说明假设检验的必要性。
- 3. 描述假设检验程序的关键步骤。显著性水平（α）与假设检验有何关系？
- 4. 在假设构建的背景下，什么是原假设和备择假设？为单样本t检验和双样本t检验提供原假设和备择假设的示例。
- 5. 什么是临界值，它如何影响假设检验的结果？它与显著性水平（α）有何关系？
- 6. 进行双样本t检验时，对方差有哪些假设？如何确定是否应假设方差相等？
- 7. 在什么情况下t检验优于z检验？
- 8. 比较并对比独立样本t检验与配对样本t检验。
- 9. 在t检验中，方差齐性假设在何种背景下具有重要性？
- 10. 陈述ANOVA检验的假设并解释其假设条件。
- 11. 陈述卡方检验的假设并解释其假设条件。
- 12. 陈述各类t检验的假设并解释其假设条件。

**分析题：**

- 13. 假设检验的目的是什么，它如何帮助研究人员基于样本数据对总体参数做出结论？
- 14. 解释参数检验与非参数检验的区别。在何种情况下以及为何会选择其中一种而非另一种？
- 15. 假设检验中的第一类错误和第二类错误是什么？为什么在统计分析中理解和控制这些错误很重要？
- 16. 显著性水平（α）与统计检验的功效有何关系？解释这两个参数之间的权衡。

**应用题：**

- 17. 假设你收集了两组人群（A组和B组）的身高数据。为双样本t检验构建原假设和备择假设，以确定这两组人群的身高是否存在显著差异。
- 18. 你正在进行一项研究，比较接受辅导的学生（第1组）和未接受辅导的学生（第2组）的考试成绩。你会使用哪种类型的t检验，为什么？为该场景构建原假设和备择假设。
- 19. 给定一个包含不同种类企鹅（阿德利企鹅、帽带企鹅、巴布亚企鹅）体重测量值的数据集，解释你将如何进行双样本t检验，以确定这些物种之间的体重是否存在显著差异。
- 20. 讨论一个控制第一类错误至关重要的现实场景。提供一个需要此类控制的研究或实验示例。
- 21. 你正在进行一项调查，以测试新广告活动对消费者购买意愿的效果。你会使用哪种统计检验，如何设置显著性水平？为该检验构建原假设和备择假设。
- 22. 考虑一个你拥有在线购买客户与实体店购买客户年龄数据的情况。你会使用哪种统计检验来比较这两组的平均年龄，为什么？
- 23. 进行双样本t检验时，你发现p值小于所选的显著性水平（α）。从这个结果中你可以得出什么结论，这对你的研究或实验有何影响？
- 24. 解释假设检验中功效的概念，并提供一个高统计功效对于得出有意义结论至关重要的现实示例。

## 练习

本节的问题基于以下列出的数据集：

- 1. 企鹅（seaborn数据集—https://seaborn.pydata.org/）。
- 2. 小费（seaborn数据集—https://seaborn.pydata.org/）。
- 3. ChickWeight（https://www.statsmodels.org/stable/index.html）。
- 4. 零售商店—品牌忠诚度（数据在本章提供）。

## 练习 4.1 独立样本t检验

此练习参考企鹅数据集。企鹅的体重在不同岛屿上是否不同——使用独立样本t检验进行探究。

## 练习 4.2 单样本t检验与区间估计

此练习参考ChickWeight数据集。

- 1. 使用独立样本t检验，确定喂食饮食4的鸡的体重是否预期大于100克。使用假设检验的逐步程序。
- 2. 获得喂食饮食4的鸡的体重的区间估计。

## 练习 4.3 配对样本t检验

考虑本节讨论的零售商店案例。

```python
import pandas as pd
import seaborn as sb
from scipy import stats
#
# 教程 4.1.1 描述性统计#
```

一位零售商店经理为即将到来的季节性销售调查了30名客户。四个特征在0..7的间隔尺度上进行测量。假设显著性水平为0.05。使用配对样本t检验识别影响品牌忠诚度的特征。

## 练习 4.4 单因素方差分析

此练习参考企鹅数据集。使用单因素方差分析探究以下问题。

- 1. 企鹅的体重在不同物种间是否不同？
- 2. 企鹅的体重在不同岛屿间是否不同？
- 3. 企鹅的体重在不同性别间是否不同？

## 练习 4.5 卡方检验—按时间划分的客流量

此练习参考小费数据集。该数据集包含从一家餐厅收集的两个半月的数据。详情请参考教程4.5。使用卡方检验，识别一周内午餐/晚餐时段的客流量是否存在显著差异。演示p值法和临界值法。

## 练习 4.6 卡方检验—按性别划分的客流量

此练习参考小费数据集。该数据集包含从一家餐厅收集的两个半月的数据。详情请参考教程4.5。使用卡方检验，识别一周内男性/女性顾客的客流量是否存在显著差异。演示p值法和临界值法。

# 参考文献

Biau DJ, Jolles BM, Porcher R (2010) P值与假设检验理论：对新研究者的解释。Clin Orthop Relat Res 468(3). https://doi.org/10.1007/s11999-009-1164-4

Duchesnay ETLFY (2021) Python中的统计与机器学习：版本0.5

Levin RI (1984) 管理统计学。Prentice Hall

Malhotra NK (2020) 营销研究：应用导向，第7版。Pearson Education

Navidi W (无日期) 工程师与科学家统计学

Rice JA, RJA (2007) 数理统计与数据分析。Thomson Brooks Cole

# 第5章
回归分析

## 学习目标

- 通过实际示例解释相关性和回归的概念。
- 讨论回归分析的程序。
- 理解回归模型。
- 阐明与回归分析相关的数据验证。
- 应用回归分析解决商业案例。
- 演示逐步回归方法。
- 演示特征排序与选择。
- 探究多项式回归。

## 概述

本章首先从理论上阐述相关性和回归。随后详细讨论了回归分析程序，该程序涉及10个步骤，包括回归模型的检验、与回归分析相关的数据验证、可视化检查、逐步回归以及特征排序与选择。

上述步骤通过一个案例研究进行说明。最后，我们还讨论了多项式回归，并通过Python应用进行了演示。需要注意的是，回归在第11章——机器学习中进一步讨论。

**补充信息** 在线版本包含补充材料，可在 [https://doi.org/10.1007/978-981-99-0353-5_5](https://doi.org/10.1007/978-981-99-03353-5_5) 获取。

© 作者，根据与Springer Nature Singapore Pte Ltd的独家许可，2025
S. Sundararajan, *多元分析与机器学习技术*,
计算机系统与网络汇刊,
[https://doi.org/10.1007/978-981-99-0353-5_5](https://doi.org/10.1007/978-981-99-0353-5_5)

## 定义

赤池信息准则（AIC）：AIC 表示模型拟合度。它用于比较模型。AIC 值越低，模型越好。

自相关：自相关是指时间序列中观测值序列或观测值之间的相似性。这可能导致标准误差被低估，从而误判预测变量的显著性。

决定系数：决定系数 R² 是解释变异占总变异的比例。R² 必须根据自变量数量（k）和样本量（n）进行调整。

相关性：相关性衡量两个变量之间关联的性质和强度。

Durbin-Watson 检验统计量：Durbin-Watson 检验统计量衡量自相关。值在‘2’附近是可接受的。

特征排序：我们可能需要根据偏回归系数或与 t 统计量相关的 p 值等标准对较少的变量进行排序和选择。如果特征数量很少，可以手动挑选。然而，如果特征数量众多，我们可能需要将此过程自动化。

同方差性：同方差性假设误差项的方差是恒定的。同方差性是许多多元技术中的一个重要假设。

多重共线性：当预测变量之间的相关性非常高时，就会出现多重共线性。

普通最小二乘法（OLS）：在线性无偏估计量中，当线性回归模型中的误差不相关、具有相等方差且期望值为零时，普通最小二乘（OLS）估计量表现出最小的抽样方差。

部分相关：部分相关衡量在移除回归模型中其他自变量的影响后，单个自变量与因变量之间关联的强度。

偏相关系数：偏相关系数衡量在模型中其他自变量的影响保持不变的情况下，单个自变量与因变量之间关联的强度。它衡量自变量的增量预测效应。

多项式回归：如果预测变量和因变量之间的关系不是线性的，我们可能需要添加额外的‘交互’项来构建有效的回归模型。尽管底层关系是多项式的，但可以将其建模为线性模型。

回归分析：回归分析检验度量因变量（y）和一个或多个自变量（X）之间的关联关系。

逐步回归：逐步回归是一种舍弃不显著自变量的方法。在向后回归法中，我们从模型中的所有自变量开始，然后从回归方程中一次移除一个变量。在向前法中，我们一次向回归方程添加一个自变量。多重共线性是变量选择中的一个主要挑战。

方差膨胀因子：方差膨胀因子（VIF）衡量多重共线性。VIF 与容忍度值直接相关（VIF= 1/容忍度）。在社会科学研究中，值在 <5 左右是可接受的。

## 5.1 相关性

相关性衡量两个变量之间关联的性质和强度。皮尔逊相关系数（或积矩相关系数）r 表示两个度量（等距或比率尺度）变量之间的线性关联（Levin 2011; Zaki and Meira 2014）。

假设有一个包含 n 个变量 x 和 y 观测值的样本。相关系数 r 的计算如下所示。

$$r = \sigma(xy)/\sigma(x)\sigma(y),$$

其中

$$\sigma(xy) = \sum_{i=1}^{n} (x_i - x_{\text{mean}})(y_i - y_{\text{mean}})/(n - 1)$$ 是 x 和 y 的协方差

$$\sigma(x) = \sqrt{\sum_{i=1}^{n} (x_i - x_{\text{mean}})^2/(n - 1)}$$ 是 x 的标准差

$$\sigma(y) = \sqrt{\sum_{i=1}^{n} (y_i - y_{\text{mean}})^2/(n - 1)}$$ 是 y 的标准差

‘r’ 的值在 -1 到 +1 之间变化。在社会科学中，0.3 < |r| < 0.8 被认为是中等程度，|r| > 0.8 则是良好（Kendall 等级相关和 Spearman 等级相关是非参数检验，用于估计两个有序或度量变量之间的相关性）。在图 5.1 中，蓝线显示了两个变量之间的正相关——规划与结果；黄线显示了两个变量之间的负相关——经验与监控。

项目规划与项目结果之间的相关性。

表 5.1 展示了皮尔逊相关系数计算的一个示例。数据包括来自 15 个软件项目的两个属性——项目规划（P）和项目结果（O）的测量值。观察到它们之间存在 0.72 的正相关。这意味着项目规划对项目结果有积极影响。

为了计算样本统计量（如均值），将观测值求和，然后将总和除以样本量‘n’。我们使用除数 n - 1 而不是 n 来估计总体均值。这是为了调整自由度，可以这样解释：假设有 15 个观测值，我们可以自由选择 15 个中的 14 个；但对于选择第 15 个也是最后一个元素，我们将别无选择。在我们的示例中，请注意样本统计量——协方差、sigma 和 r，是除以 n – 1 而不是 n。相关系数的统计显著性需要根据相关的 p 值来确定。

让我们使用下面显示的 Python 代码来运行它。第一种方法使用 numpy 库，它提供相关系数。在第二种方法中，我们使用 scipy.stats 库，除了相关系数外，它还提供 p 值或显著性水平。结果显示 r=0.716，显著性水平为 0.003。由于 p 值 ≤0.05，因此相关性显著。

### 教程 5.1 相关性

### 教程 5.1.1 使用 NumPy 函数计算相关性

```python
import numpy as np

a = np.zeros([15,2])
a[:,0] = np.array([5,2,4,4,3,5,2,2,4,2,4,4,4,4,3])
a[:,1] = np.array([3,2,5,3,2,6,1,2,5,2,3,4,3,3,4])
r=np.corrcoef(a[:,0], a[:,1])
print( r) # 0.71637516 # 正相关
```

参见图 5-1 中的蓝线：正相关与负相关

### 教程 5.1.2 使用 SciPy 函数计算相关性

```python
import scipy.stats
import numpy as np

a = np.zeros([15,2])
a[:,0] = np.array([5,2,4,4,3,5,2,2,4,2,4,4,4,4,3])
a[:,1] = np.array([3,2,5,3,2,6,1,2,5,2,3,4,3,3,4])

参考：
docs.scipy.org/doc/scipy/reference/generated/scipy.stats.pearsonr.html
r, p = scipy.stats.pearsonr(a[:,0], a[:,1])
print('r=',round(r,3),'@',round(p,3),'level of significance')
```

r= 0.716，显著性水平为 0.003 -> 正相关

团队经验与监控需求之间的相关性。

表 5.2 展示了皮尔逊相关系数计算的另一个示例。数据包括来自 15 个软件项目的两个属性——项目监控（M）和经验（E）的测量值。观察到它们之间存在 -0.62 的负相关。这表明当团队经验更丰富时，监控变得不那么必要。相关的 p 值为 0.014，小于 0.05。因此，相关性显著——具有统计学意义。

## 5.2 回归分析

回归分析考察一个度量因变量与一个或多个自变量之间的关联关系。

### 5.2.1 线性回归模型的数学洞见

不特别关注数学原理的读者可以跳过本小节的剩余部分，直接进入“线性回归模型”。考虑表5.3中所示的数据点（$O_i, P_i$）。项目结果 $O_i$ 可以通过以下方程组从项目计划 $P_i$ 预测得出，即 $O_i = P_i b_1 + b_0$。

我们需要两个方程来求解包含两个变量 $b_1$ 和 $b_0$ 的方程。然而，我们有15个不同的方程。在所有点都共线的罕见情况下，可能存在唯一解！但在一般情况下，我们应该假设没有一条单一的直线 $P_i b_1 + b_0 = O_i$ 能够穿过 $P$ 和 $O$ 的散点图。我们转而寻找一个能最小化误差（残差）的解。我们将在后续章节中进一步探讨这个解。

表5.3 用于求解 $O_i = P_i b_1 + b_0$ 的15个线性方程组

| 项目结果 ($O_i$) | 项目计划 ($P_i$) | $O_i = P_i b_1 + b_0$ |
| :--- | :--- | :--- |
| 3 | 5 | 5 b1 + b0 |
| 2 | 2 | 2 b1 + b0 |
| 5 | 4 | 4 b1 + b0 |
| 3 | 4 | 4 b1 + b0 |
| 2 | 3 | 3 b1 + b0 |
| 6 | 5 | 5 b1 + b0 |
| 1 | 2 | 2 b1 + b0 |
| 2 | 2 | 2 b1 + b0 |
| 5 | 4 | 4 b1 + b0 |
| 2 | 2 | 2 b1 + b0 |
| 3 | 4 | 4 b1 + b0 |
| 4 | 4 | 4 b1 + b0 |
| 3 | 4 | 4 b1 + b0 |
| 3 | 4 | 4 b1 + b0 |
| 4 | 3 | 3 b1 + b0 |

### 5.2.2 多元线性回归模型

多元线性回归分析考察一个目标变量 ($y$) 与特征变量 $X$ {$X_1$ ... $X_k$} 之间的关联关系，其中 $k$ 是特征的数量。以下方程展示了 $y$ 的一个实例，$y^{(i)}$

$y^{(i)} = \beta_0 + \beta_1 X_1^{(i)} + \beta_2 X_2^{(i)} + \cdots + \beta_k X_k^{(i)} + \varepsilon^{(i)}$

其中
$y^{(i)}$ 是目标变量一个实例的观测值，
$X$ 是特征向量，一组 '$k$' 个自变量，
$\beta$ 是 '$k+1$' 个权重或系数，
$\varepsilon^{(i)}$ 是误差，即 $y$ 的一个实例的观测值与预测值之间的差值，$y^{(i)}$。
$i = 1 \dots n$，'$n$' 是样本中的数据点数量。
在实践中，我们使用样本数据来估计 $y$。以下方程基于从样本数据计算出的系数 $b_0$ ... $b_k$ 的最佳估计值来估计 $y$。

$y^{(i)} = b_0 + b_1 X_1^{(i)} + b_2 X_2^{(i)} + \cdots + b_k X_k^{(i)} + e^{(i)}$ (5.1)

$\widehat{y}^{(i)} = b_0 + b_1 X_1^{(i)} + b_2 X_2^{(i)} + \cdots + b_k X_k^{(i)}$

其中 $\widehat{y}^{(i)}$ 是由回归模型估计的 $y$ 值，估计误差为 $e^{(i)} = y^{(i)} - \widehat{y}^{(i)}$。

如果只存在一个自变量，则称为简单线性回归。如果自变量数量多于一个，则称为多元线性回归。要解一个包含 $k$ 个变量的方程，我们需要 $k$ 个方程。在实践中，我们有大量的观测值 $n \gg k$，解通常不是唯一的。没有一个单一的超平面 $y = f(X)$ 能够穿过由 $y$ 和向量 $X$ 形成的 $k+1$ 维超空间。我们转而寻找一个能最小化 $y$ 的观测值与由方程 $\widehat{y} = f(X)$ 估计的值之间误差（残差）的解。矩阵法、普通最小二乘法（OLS）和梯度下降法是求解线性回归的三种常用方法。

矩阵法涉及将线性回归问题表示为矩阵方程，并使用线性代数求解。它提供了一个精确的数学解，对于中小型数据集来说计算效率很高。它需要计算矩阵 $(X^T X)$ 的逆矩阵，这可能计算量很大。在普通最小二乘法（OLS）中，我们最小化预测值与实际值之间差值的平方和。它实现起来更直接，因为不涉及逆矩阵计算。然而，它不适用于变量之间存在非线性关系的情况。此外，OLS对异常值敏感。机器学习通常采用另一种方法——梯度下降法（或其变体）。梯度下降法是一种迭代优化技术，用于找到使代价函数最小化的系数。回归问题中考虑的一个典型代价函数是均方误差。梯度下降法适用于大型数据集和高维特征空间。然而，它可能需要仔细调整超参数，例如学习率以确保收敛。

我们将在后续章节中讨论矩阵法和OLS法。梯度下降法的讨论将推迟到第11章。

#### 矩阵法解

上述方程-1可以用矩阵形式表示为

$Y = XB + E$

其中
$B$ 是表示 $b_0 \dots b_k$ 的列向量，
$X$ 是 $n \times (k+1)$ 矩阵，
$Y$ 是 $n \times 1$ 列向量。
为了最小化误差 $|E|$，
令 $XB = Y$
两边同时乘以 $X^T$

$X^T XB = X^T Y$

$B = (X^TX)^{-1}X^T$

两边同时乘以 $X^T$

$X^TXB = X^TY$

$B = (X^TX)^{-1}X^TY$

#### OLS法解

最流行的方法是使误差平方和 $\Sigma(y - \widehat{y})^2$ 最小化，根据高斯的观点，这是正态总体的最佳解。高斯-马尔可夫定理断言，当线性回归模型中的误差不相关、具有相等方差且期望值为零时（见公式5.2），普通最小二乘（OLS）估计量在所有线性无偏估计量中具有最小的抽样方差。

$\widehat{y}^{(i)} = b_0 + b_1X_1^{(i)} + b_2X_2^{(i)} + \cdots + b_kX_k^{(i)}$

$e^{(i)} = y^{(i)} - \widehat{y}^{(i)}$

令 'SSE' 为误差平方和。

$\text{SSE} = \sum_{i=1}^{n} (y^{(i)} - \widehat{y}^{(i)})^2$

$\text{SSE} = \sum_{i=1}^{n} (y^{(i)} - f(x))_2$

其中

$f(x) = \widehat{y}^{(i)} = b_0 + b_1X_1^{(i)} + b_2X_2^{(i)} + \cdots + b_kX_k^{(i)} + e^{(i)}$

从上述方程，我们可以推导出系数 $b_0 \dots b_k$ 的值，并构建如公式5.1所示的线性回归模型。例如，考虑一个自变量（简单线性方程）的OLS法。

$\widehat{y}^{(i)} = b_0 + b_1x^{(i)} + e^{(i)}$

$e^{(i)} = y^{(i)} - \widehat{y}^{(i)}$

$\text{SSE} = \sum_{i=1}^{n} [y^{(i)} - (b_0 + b_1x^{(i)})]^2$

从上述方程，我们可以推导出以下公式：

$$b_1 = \frac{n(\sum xy) - \sum x \sum y}{n(\sum x^2) - (\sum x)^2}$$

$$b_0 = \frac{(\sum y)(\sum x)^2 - (\sum x)(\sum xy)}{n(\sum x^2) - (\sum x)^2}$$

### 5.2.3 决定系数

考虑教程5.1中讨论的项目计划与项目结果之间的关联。这里，“项目结果”（y）依赖于“项目计划”（x）。图5.2显示了y关于x的散点图。黄线表示y的平均值。蓝线显示了对于给定的 $x_i$ 预测 $y_i$ 的线性方程

$$y_i = b_0 + b_1x_i$$

以数据实例（4, 5）为例。这里观测到的y值是5。回归方程（蓝线）预测的相应y值是3.7，由点（4, 3.7）表示。y的平均值是3.2，由相应的点（4, 3.2）表示。换句话说，观测到的y值是5，高于预测的y值3.7，而预测值又高于y的平均值（3.2）。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_171_0.png)

图5.2 回归模型中的解释变异与未解释变异

表5.2 团队经验与监控需求之间的相关性

| M | E | $r_{(M, E)} = r_{(E, M)} = \sigma_{(M, E)} / (\sigma_M * \sigma_E)$ | | | | $-0.62$ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 项目监控 | 团队经验 | $M_i - M_{mean}$ | $(M_i - M_{mean})^2$ | $E_i - E_{mean}$ | $(E_i - E_{mean})^2$ | $(M_i - M_{mean}) * (E_i - E_{mean})$ |
| 2 | 5 | $-0.07$ | 0 | 0 | 0 | 0 |
| 2 | 4 | $-0.07$ | 0 | $-1$ | 1 | 0.07 |
| 2 | 5 | $-0.07$ | 0 | 0 | 0 | 0 |
| 2 | 5 | $-0.07$ | 0 | 0 | 0 | 0 |
| 1 | 6 | $-1.07$ | 1.14 | 1 | 1 | $-1.07$ |
| 3 | 5 | 0.93 | 0.87 | 0 | 0 | 0 |
| 2 | 5 | $-0.07$ | 0 | 0 | 0 | 0 |
| 2 | 5 | $-0.07$ | 0 | 0 | 0 | 0 |
| 2 | 5 | $-0.07$ | 0 | 0 | 0 | 0 |
| 1 | 6 | $-1.07$ | 1.14 | 1 | 1 | $-1.07$ |
| 2 | 5 | $-0.07$ | 0 | 0 | 0 | 0 |
| 2 | 4 | $-0.07$ | 0 | $-1$ | 1 | 0.07 |
| 2 | 5 | $-0.07$ | 0 | 0 | 0 | 0 |
| 2 | 6 | $-0.07$ | 0 | 1 | 1 | $-0.07$ |
| 4 | 4 | 1.93 | 3.74 | $-1$ | 1 | $-1.93$ |
| $M_{mean} = 2.07$ | $E_{mean} = 5$ | $\text{Var}_M = 0.49$ | $\sigma_M = 0.7$ | $\text{Var}_E = 0.43$ | $\sigma_E = 0.65$ | $\sigma_{(M, E)} = -0.29$ |

项目监控（$M$）与经验（$E$）之间存在显著的负相关。

决定系数 R² 表示 y 与 x 之间关联的强度。其计算方式如下：

决定系数 R²
= 解释变异 / 总变异
= 回归平方和 / (回归平方和 + 残差平方和)
= SSregression / SStotal

R² 必须根据自变量数量 (k) 和样本量 (n) 进行调整。关于数值调整的解释，请参阅第 5.1 节 (Malhotra 2020)。

调整后 R² = R² - k(1 - R²)/(n - k - 1)

## 5.2.4 R² 的手动计算

考虑教程 5.1。此处数据包含来自 15 个软件项目的两项测量——项目规划 (P) 和项目结果 (O)。这里，我们计算项目结果 (O) 的调整后 R²。详细计算见表 5.4。第一列显示项目结果 (Oᵢ)。项目结果的平均值为 Umean = 3.2。第二列显示基于项目规划评分预测的项目结果 (Opred)。相应的 Python 代码如下所示。第三列显示预测结果与项目平均值的偏差，第四列显示相应的方差。第五列是项目结果的观测值与预测值之间的偏差，第六列显示相应的方差。最后一行是各列数值的总和。

解释变异 = 回归平方和 = SSreg = 13.48
未解释变异 = 残差平方和 = SSres = 12.85
总变异 = 回归平方和 + 残差平方和
总平方和 SS Total = SSreg + SSres = 13.48 + 12.85 = 26.33
R² = SSreg/SStotal = 13.48/26.33 = 0.51

给定自变量数量 k = 1，样本量 n = 15，且 R² = 0.51。
调整后 R² = R² - k(1 - R²)/(n - k - 1)
= 0.51 - 1(1 - 0.51)/(15 - 1 - 1) = 0.47
调整后 R² 为 0.47。这意味着 project_planning 可以解释 project_outcome 方差的 0.47 或 47%。这意味着，如果我们知道 project_planning 的评分，我们可以在 47% 的情况下预测 project_outcome。下面的部分展示了计算调整后 R² 并基于 project_planning 分数预测 project_outcome 的 Python 代码。

## 表 5.4 调整后 R² 的计算

| project_outcome (Oᵢ) | project_outcome_predicted (O_pred) | O_pred - O_mean | 解释变异 = (O_pred - O_mean)² | Oᵢ - O_pred | 未解释变异 = (Oᵢ - O_pred)² |
|---|---|---|---|---|---|
| 3 | 4.62 | 1.42 | 2.02 | -1.62 | 2.62 |
| 2 | 1.84 | -1.36 | 1.85 | 0.16 | 0.03 |
| 5 | 3.69 | 0.49 | 0.24 | 1.31 | 1.72 |
| 3 | 3.69 | 0.49 | 0.24 | -0.69 | 0.48 |
| 2 | 2.77 | -0.43 | 0.18 | -0.77 | 0.59 |
| 6 | 4.62 | 1.42 | 2.02 | 1.38 | 1.90 |
| 1 | 1.84 | -1.36 | 1.85 | -0.84 | 0.71 |
| 2 | 1.84 | -1.36 | 1.85 | 0.16 | 0.03 |
| 5 | 3.69 | 0.49 | 0.24 | 1.31 | 1.72 |
| 2 | 1.84 | -1.36 | 1.85 | 0.16 | 0.03 |
| 3 | 3.69 | 0.49 | 0.24 | -0.69 | 0.48 |
| 4 | 3.69 | 0.49 | 0.24 | 0.31 | 0.10 |
| 3 | 3.69 | 0.49 | 0.24 | -0.69 | 0.48 |
| 3 | 3.69 | 0.49 | 0.24 | -0.69 | 0.48 |
| 4 | 2.77 | -0.43 | 0.18 | 1.23 | 1.51 |
| O_mean = 3.20 | | SS_reg = 13.48 | | | SS_res = 12.85 |

## 教程 5.2 线性回归 - 使用 statsmodels / ols

```python
import pandas as pd
```

参考: https://www.statsmodels.org/stable/regression.html

```python
from statsmodels.formula.api import ols
# 创建数据框
d = pd.DataFrame()
# 显式指定列名，加载数据
d['project_plan'] = [5,2,4,4,3,5,2,2,4,2,4,4,4,4,3]
d['project_outcome'] = [3,2,5,3,2,6,1,2,5,2,3,4,3,3,4]
```

ols 线性回归 (y, x)

```python
m = ols("project_outcome ~ project_plan", data=d).fit()
```

基于 Project Planning 评分预测 Project Outcome 分数

```python
m.predict(d.project_plan)
```

```python
m.rsquared_adj
```

调整后 R² = 0.47；由于该值小于 0.5，模型不显著

```python
m.fvalue    # 13.704 : F 统计量
m.f_pvalue  # 0.0027 : F 统计量的概率
m.tvalues   # 自变量 project planning 的显著性
```

## 5.2.5 整体线性回归模型的显著性

F 检验用于检验总体多重决定系数的原假设：
H₀: R²_population = 0。
检验统计量服从自由度为 k 和 (n - k - 1) 的 F 分布。

F = (SS_regression/k) / (SS_residual/(n - k - 1))

或者，F = (SS_regression / SS_residual) * ((n - k - 1) / k)

如果 F 统计量显著（例如，p 值 ≤ 0.05），则认为模型在统计上是显著的。在上面的例子中，F 统计量为 13.7，自由度为 1 和 13。相关的 p 值为 0.0027，小于或等于假设的显著性水平 '0.05'。这意味着拒绝原假设，且 R²_population > 0。回归系数是显著的。总之，基于项目规划预测项目结果的回归模型是显著的。

## 5.3 回归分析步骤

回归分析中应遵循的步骤如下所列 (Hair et al. 2010)。一些基本术语和概念将在后续章节中讨论。

### 5.3.1 回归分析结果的初步检查

回归分析中的基本检查包括整体模型的统计显著性、所涉及变量的统计显著性以及模型解释的变异百分比。如果这些检查令人满意，则可以构建回归模型（或回归方程）。我们需要按顺序执行以下步骤 [S1]–[S10]。

- [S1] 自变量是否共同以统计显著的方式解释了因变量的变异？如果我们追求 0.05 的显著性水平 (α)，请检查 F 统计量的 p 值是否 ≤ 0.05。
- [S2] 每个自变量是否与因变量具有统计显著的关联？我们可以使用以下方法之一。
    - (a) 检查系数 'bi' 的 't' 统计量的显著性水平。识别不显著的变量 (p 值 > 0.05)。根据其 p 值的高低，一次丢弃一个变量，并迭代地重新估计模型。
    - (b) 逐步回归：这是一种更严格的方法。通过增量 F 检验检查每个变量系数 bi 的显著性，保留贡献最大的变量——请参阅关于逐步回归的部分。该方法在单独的章节中讨论。需要注意的是，此方法也并非万无一失，因为多重共线性可能会影响变量选择。
- [S3] 检查决定系数。这也称为调整后 R² 或模型的解释力。这是自变量解释的因变量变异量。
- [S4] 构建回归模型（也称为回归方程）。

### 5.3.2 与回归分析相关的一些概念

研究人员需要考虑数据和模型的各个方面，以开发有效的回归模型。通常检查的方面包括观测值的自相关、变量的多重共线性、残差误差的同方差性、每个变量与结果的部分和偏相关、分布的正态性、模型拟合度等。此处将进行讨论。

### 标准化回归方程

数据标准化帮助我们比较在不同尺度上测量的变量，例如磅和千克。数据标准化有许多方法——最小-最大、z 分数、小数定标等。z 分数标准化在统计数据挖掘中被广泛使用。一个变量通过减去其样本均值并除以其标准差来进行标准化。观测值 xᵢ 可以转换为 z 分数，如下所示：

zᵢ = (xᵢ - x_mean) / s

其中 's' 是样本的标准差。

### 多重共线性与方差膨胀因子 (VIF)

当预测变量之间的相关性非常高时，就会出现多重共线性。方差膨胀因子 (VIF) 是多重共线性的一种度量 (Hair et al. 2010)。VIF 与容忍度值直接相关 (VIF = 1/Tolerance)。对于自变量，VIF 值在 3-5 之间通常是可接受的。多重共线性可能导致几个问题：

## 5.3 回归分析流程

- 偏回归系数可能无法精确估计。
- 标准误差可能较高。
- 难以评估自变量在解释因变量变异中的相对重要性。
- 在逐步回归中，预测变量可能被错误地包含或剔除。

如何应对多重共线性带来的挑战？

- 移除一些高度相关的自变量，或仅使用高度相关变量组中的一个变量。
- 将高度相关的自变量合并为一个。
- 使用针对高度相关变量设计的降维技术，例如主成分分析或偏最小二乘回归，将一组自变量转换为更少的成分。
- 使用岭回归或潜在根回归，这些是能够处理多重共线性的高级回归分析形式。

## 自相关与Durbin-Watson检验统计量

自相关是指时间序列中观测值序列或观测值之间的相似性。这可能导致标准误差被低估，从而使研究者误以为预测变量（自变量）显著，而实际上它们并不显著（Malhotra 2020）。Durbin-Watson检验统计量是统计分析中用于评估回归模型残差中是否存在自相关的一种数值度量。该统计量的取值范围及其解释的经验法则如下：

- 值为‘2’表示无自相关。
- 值在0到2之间表示正自相关（在时间序列中常见）。
- 值 >2 表示负自相关。

## 同方差性

同方差性假设误差项的方差是恒定的。否则，数据被称为异方差。同方差性是许多多元技术中的一个重要假设。

## 偏相关系数

偏相关系数衡量在模型中其他自变量的影响保持不变的情况下，单个自变量与因变量之间关联的强度。它衡量自变量的增量预测效应（Hair et al. 2010）。其表达式如下：

$$r_{xy.z} = \frac{[r_{xy} - (r_{xz}r_{yz})]}{\sqrt{(1 - r_{xz}^2)(1 - r_{yz}^2)}}$$

偏相关系数在回归模型构建过程中的变量选择中起着关键作用，包括前向添加或后向剔除等方法。它有助于识别在已纳入回归模型的自变量基础上，能增加最多预测能力的自变量。

## 部分相关

部分相关衡量在回归模型中其他自变量的影响被移除后，单个自变量与因变量之间关联的强度（Malhotra 2020）。其表达式如下：

$$r_{y(x.z)} = \frac{[r_{xy} - (r_{xz}r_{yz})]}{\sqrt{(1 - r_{xz}^2)}}$$

## 偏度/峰度

Omnibus和Jarque-Bera (JB) 检验用于检查偏度和峰度是否在正态分布预期的范围内。Jarque-Bera检验仅适用于大样本数据（>2000）。检验统计量的p值必须在可接受的范围内（例如，≤0.05）。

## 赤池信息准则 (AIC)

AIC是模型拟合度的指标。它用于比较模型。根据此准则，最佳拟合模型是使用最少可能的自变量解释最大变异量的模型。AIC值越低，模型越好。

## 5.3.3 回归分析结果的高级检验

检查观测值的自相关性、因变量的偏度/峰度、变量的多重共线性、残差误差的随机性以及自变量的相对重要性。

[S5] 观测值的自相关是否在可接受的范围内？Durbin-Watson统计量的值为2表示观测值之间没有自相关。

[S6] 因变量的偏度/峰度是否在可接受的范围内？Omnibus/JB检验的p值必须≤0.05。

[S7] 检查变量的多重共线性（变量间的交互作用）。每个变量的方差膨胀因子 (VIF) 是否在可接受的范围内？对于社会科学问题，经验法则是VIF必须≤5。

[S8] 残差图是否同方差。

[S9] 每个自变量与因变量的偏回归图是否同方差。

[S10] 确定自变量的相对重要性。

## 5.4 回归分析案例研究

进行了一项研究，以探索影响软件项目绩效（'project_perf'）的变量。假设有11个变量会影响项目绩效。从参与各种项目的IT顾问中收集了100份回复（Sundararajan et al. 2019）。11个自变量的分布如图5.3所示。数据和数据描述请参考 (Sundararajan 2023)。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_178_0.png)

图 5.3 影响软件项目绩效的变量分布

## 5.4.1 案例研究——第一部分——数值检验

执行回归分析。检查F统计量的p值以判断显著性，系数‘bi’的‘t’统计量的显著性水平，决定系数，回归模型，观测值的自相关是否在可接受范围内，因变量的偏度/峰度是否在可接受范围内，每个变量的方差膨胀因子 (VIF) 是否在可接受范围内，残差图是否同方差，自变量与因变量的偏回归图是否同方差，以及 [S10] 自变量的相对重要性。

### 教程 5.4 详细回归分析 – 使用 statsmodels / OLS

#### 教程 5.4.1 数据设置

```python
import pandas as pd
```

数据和数据描述请参考 (Sundararajan, 2023)。如果数据有缺失值，必须将其移除/插补。

```python
d=pd.read_csv('itprojects.csv')
d.columns
```

```
'Case_No',
'change_mgmt', 'project_plan', 'tech_mentoring', 'pm_tools',
'dev_process', 'system_arch', 'design_think', 'team_skills',
'core_team', 'prior_exp', 'rewards_recog',
'project_type', 'project_perf'
```

```python
X = d[['change_mgmt', 'project_plan', 'tech_mentoring', 'pm_tools',
       'dev_process', 'system_arch', 'design_think', 'team_skills',
       'core_team', 'prior_exp', 'rewards_recog']]
```

#### 教程 5.4.2 特征变量 (X) 的分布

核密度估计图显示变量的频率分布，类似于直方图。但它使用连续的概率密度函数。

```python
import matplotlib.pyplot as plt
import seaborn as sb

sb.kdeplot(data=X)
plt.xlabel('variable rating')
plt.ylabel('probability density')
plt.title ('KDE plot of independent variables', size=10)
plt.show()
```

参见图 5-3 影响软件项目绩效的变量分布

### 教程 5.4.3 线性回归 (使用 OLS)

我们将使用 'OLS'（参考 statsmodels.api）。注意模块名是大写字母，不是我们之前使用的 'ols'。

```python
import statsmodels.api as sm  # for regression
```

按照 5.4.1 进行数据设置。读入 DataFrame d，在 X 中设置特征。

添加一列常数，作为截距的占位符。

```python
X['intercept'] = 1
```

因变量是项目绩效。

```python
y = d.project_perf
```

```python
model = sm.OLS(y,X,missing='drop') #discard missing values if any
result=model.fit()
```

```python
round(result.f_pvalue,3) # 0.0 F检验的p值
round(result.pvalues,3)  # t检验的p值，最后一个是截距
```

```
change_mgmt       0.359
project_plan      0.000
tech_mentoring    0.008
pm_tools          0.614
dev_process       0.734
system_arch       0.899
design_think      0.771
team_skills       0.005
core_team         0.033
prior_exp         0.149
rewards_recog     0.243
intercept         0.000
```

```python
result.rsquared_adj   #0.536
```

讨论：
- `result.summary()` 给出完整结果。
- `result.params` 给出自变量的系数，后面是截距。

[S1] 模型的整体显著性 - p(F统计量)
F统计量的Prob < 0.05；这意味着回归模型在0.05水平上显著。

[S2] 单个预测变量的显著性 p(t统计量) 必须 < 0.05。
只有4个变量的p值小于0.05。它们是：project_plan, team_skills, tech_mentoring, core_team。截距不是变量，所以不要检查它的p值。

[S3] 关联强度 (Adj.R² = 0.536 = 53.6%) 高于50%。因此，回归模型是显著的。

## 教程 5.4.4 剔除不显著的变量

注意：这是一种简单的方法。如果任何变量之间存在相互依赖关系，该方法将无效。

```python
import statsmodels.api as sm  # 用于回归分析
```

按照 5.4.1 节进行数据设置。读入 DataFrame d；在 X 中设置特征。我们只选择之前发现显著的四个自变量。

```python
X = d[['project_plan', 'tech_mentoring','team_skills','core_team' ]]
```

添加一列常数，作为截距的占位符。

```python
X['intercept'] = 1
```

因变量是项目绩效。

```python
y = d.project_perf
```

```python
model  = sm.OLS(y,X,missing='drop') # 如果有缺失值则丢弃
result = model.fit()
print(result.summary())  # 注意 summary 后的括号。它是一个方法
```

OLS 回归结果
---------------------
R-squared:          0.562
Adj. R-squared:     0.544  (使用所有变量时为 0.536)
Method:             最小二乘法
Prob (F-statistic): 2.47e-16
No. Observations:   100
AIC:                211.1  (使用所有变量时为 219.3)
Df Residuals:       95
Df Model:           4
---------------------
                    coef    std err          t      P>|t|
---------------------
project_plan        0.7151    0.077      9.291      0.000
tech_mentoring      0.2430    0.090      2.689      0.008
team_skills         0.3196    0.107      2.996      0.003
core_team           0.2589    0.111      2.334      0.022
intercept          -6.7584    0.797     -8.484      0.000
---------------------
Durbin-Watson:      1.760
Prob(Omnibus):      0.001
Prob(JB):           0.119
Skew:              -0.111
Kurtosis:           2.014
---------------------

模型分析：

[S1] 模型的整体显著性 - F 统计量的 p 值
F 统计量的 Prob < 0.05。这意味着回归模型在 0.05 水平上是显著的。

[S2] 单个预测变量的显著性 - t 统计量的 p 值。所有 4 个自变量的 p 值都小于 0.05。（截距不是变量，因此不检查其 p 值）

[S3] 关联强度（调整后的 R²）= 0.544 或 54.4%。这高于 50%。因此，模型的解释力是可接受的。

[S4] 回归模型
project_perf =
-6.7584 + 0.7151 * project_plan + 0.2430 * tech_mentoring +
0.3196 * team_skills + 0.2589 * core_team

其他有效性检查：

[S5] Durbin-Watson 检验自相关性。理想值为 2。在本例中，值为 1.760，这是可接受的。Durbin-Watson 统计量也可以如下单独计算：

```python
from statsmodels.stats.stattools import durbin_watson
durbin_watson(x)
```

[S6] Omnibus 和 JB 指示偏度和峰度是否在正态分布预期的范围内。Jarque-Bera 检验仅适用于大数据样本（>2000）。Omnibus 检验 p 值 = 0.001，小于 0.05。因此，偏度和峰度在预期范围内。

## 教程 5.4.5 方差膨胀因子 (VIF)

[S7] 方差膨胀因子 (VIF)

参考：https://patsy.readthedocs.io/en/latest/quickstart.html

```python
from patsy import dmatrices
from statsmodels.stats.outliers_influence import variance_inflation_factor
```

按照 5.4.1 节进行数据设置。读入 DataFrame d。

使用 patsy.dmatrices 将数据拆分为 y, X。

```python
y, X = dmatrices('project_perf ~ project_plan + tech_mentoring + team_skills + core_team', data=d, return_type='dataframe')
```

创建一个空的 DataFrame。

```python
vifmatrix = pd.DataFrame()
```

将列名保存在 varlist 中，除了 intercept 列。

```python
varlist = X.columns.drop('Intercept')
nc = X.shape[1] # 列数 = 5
```

在 DataFrame vifmatrix 中创建列并命名。

```python
vifmatrix['variable'] = varlist
```

计算特征变量的 vif。我们不需要 X 的第一列（Intercept）的 vif。因此，使用 range(1,nc)。

```python
vifmatrix['vif'] = [variance_inflation_factor(X.values, i) for i in range(1,nc)]
print(vifmatrix)
```

| variable      | vif       |
|---------------|-----------|
| project_plan  | 1.109133  |
| tech_mentoring| 1.229132  |
| team_skills   | 1.383400  |
| core_team     | 1.211738  |

[S7] 所有自变量的方差膨胀因子 (VIF) 几乎等于 1。这是可接受的。

## 5.4.2 案例研究——第二部分——可视化检查

在本节中，我们将对残差图以及因变量与每个自变量的偏回归图进行可视化检查。

## 残差图与同方差性 [S8]

观测值 $y_i$ 与回归方程预测值之间的差值称为残差（误差）。为确保残差是随机的（并且不是由隐藏变量或观测顺序引起的），必须验证以下假设（Malhotra 2020）：

- 误差项服从正态分布。
- 误差项的均值为零。
- 误差项的方差是恒定的。
- 误差方差不随时间或观测序列而变化（同方差性）。

图 5.4a 显示了教程 5.10 的结果。它显示了一个具有一定同方差性的残差图，因为它没有在 x 轴的观测值上显示任何特定趋势。从图 5.4b 中，我们观察到均值为零，方差在某种程度上是恒定的（方差在观测值上没有显示任何特定趋势）。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_183_0.png)

![](img/91137c9ca9c22076d6a8198bb3ca97fa_184_0.png)

![](img/91137c9ca9c22076d6a8198bb3ca97fa_184_1.png)

图 5.5 偏回归图

![](img/91137c9ca9c22076d6a8198bb3ca97fa_184_2.png)

图 5.6 “项目计划”的偏回归图和残差图

## 偏回归图的同方差性 [S9]

因变量与每个自变量的偏回归图必须是同方差的。图 5.5 显示了四个预测变量的结果变量的偏回归图。偏回归图在某种程度上是同方差的，因为 x 轴上没有明显的趋势。

## 可视化检查

此处进行以下可视化检查。

[S8] 残差图是否具有同方差性？

[S9] 每个自变量与因变量的偏回归图是否具有同方差性？

## 教程 5.4.6 残差图

[S8] 残差图必须具有同方差性。
输入变量在所有值上的残差误差分布，预期均值为零且方差恒定。图 5-4 (a) 显示均值不为零。图 5-4 (b) 显示方差在某种程度上是正态的。
同方差性意味着回归模型中残差误差的方差是恒定的。通过对图 5-4 (a) 和图 5-4 (b) 的目视检查，残差误差图看起来具有一定的同方差性。

```python
import pandas as pd
from statsmodels.formula.api import ols
import matplotlib.pyplot as plt

d=pd.read_csv('itprojects.csv')
X = d[['project_plan', 'tech_mentoring','team_skills','core_team' ]]

# 添加一列常数，作为截距的占位符
X['intercept'] = 1

# 因变量是项目绩效
y = d.project_perf

model = ols('y ~ project_plan + tech_mentoring + team_skills + core_team', data=d).fit()

yp = model.predict(X)
residual = y - yp
plt.scatter(x=yp, y=residual)
plt.title('残差图')
plt.xlabel('预测的项目绩效')
plt.ylabel('残差')
plt.show()

mean ='均值=' + str(round(residual.mean(),4))
var = residual ** 2
plt.plot(var)
plt.title ('残差方差图，'+mean)
plt.xlabel('观测值')
plt.ylabel('方差')
plt.show()
```

参见图 5-4 残差图

## 教程 5.4.7 偏回归图 - 简介

[S9] 检查偏回归图的同方差性。
偏回归图显示了在移除所有其他解释变量（特征）的影响后，响应（目标）与一个解释变量（特征）之间的关系。
结果解释：
查看图 5-5，每个预测变量的结果变量的偏回归图。project_perf 在 project_plan 不同值上的方差在某种程度上是恒定的。因此，这个偏回归图在某种程度上是同方差的。project_perf 在 tech_mentoring 不同值上的方差不是恒定的；方差在中间较高。因此，这个偏回归图不能被认为是同方差的。

```python
import statsmodels.api as sm
import pandas as pd
import matplotlib.pyplot as plt

d=pd.read_csv('itprojects.csv')

sm.graphics.plot_partregress(
    endog='project_perf', exog_i='project_plan',
    exog_others=['tech_mentoring', 'team_skills', 'core_team'],
    data = d, obs_labels=False)
plt.show()
```

参见图 5-5：偏回归图

```python
sm.graphics.plot_partregress(
    endog='project_perf', exog_i='tech_mentoring',
    exog_others=['project_plan', 'team_skills', 'core_team'],
    data = d, obs_labels=False)
plt.show()
```

参见图 5-5：偏回归图

```python
sm.graphics.plot_partregress(
    endog='project_perf', exog_i='team_skills',
    exog_others=['project_plan', 'tech_mentoring', 'core_team'],
    data = d, obs_labels=False)
plt.show()
```

```python
sm.graphics.plot_partregress(
    endog='project_perf', exog_i='core_team',
    exog_others=['project_plan', 'team_skills', 'tech_mentoring'],
    data = d, obs_labels=False)
plt.show()
```

## 教程 5.4.8 偏回归图 – 详解

在一个 2x2 的图中绘制回归结果与单个回归变量的关系图——因变量（目标）与自变量（特征）；残差与自变量（特征）；拟合值（目标）与自变量（特征）；拟合值加残差与自变量（特征）。参见图 5-6 “项目计划”的偏回归与残差图。

```python
import statsmodels.api as sm
import statsmodels.formula.api as sf
import pandas as pd
import matplotlib.pyplot as plt

d=pd.read_csv('itprojects.csv')
variables = 'project_perf ~ project_plan'
m = sf.ols(variables, data=d).fit()

plot = sm.graphics.plot_regress_exog(m, 'project_plan')
plot.tight_layout(pad=1.0)
plt.show()

variables = 'project_perf ~ team_skills'
m = sf.ols(variables, data=d).fit()
plot = sm.graphics.plot_regress_exog(m, 'team_skills')
plot.tight_layout(pad=1.0)
plt.show()

variables = 'project_perf ~ tech_mentoring'
m = sf.ols(variables, data=d).fit()
plot = sm.graphics.plot_regress_exog(m, 'tech_mentoring')
plot.tight_layout(pad=1.0)
plt.show()
```

## 5.5 案例研究——逐步回归

假设我们的模型中有许多自变量。我们希望剔除不重要的变量，选择显著的变量。逐步回归就是实现这一目标的方法。在逐步回归中，自变量根据其对 $R^2$ 的影响，被逐个引入或移出回归方程（Hair 等人，2010）。偏相关系数是变量选择的一个良好度量。

表 5.5 项目结果与逐个变量的偏相关性

| 前向添加 | 变量 | 偏相关系数 | 增量 $R^2$ | 后向移除 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | project_plan | 0.622 | 0.387280 | |
| 2 | team_skills | 0.296 | 0.087467 | |
| 3 | tech_mentoring | 0.278 | 0.077043 | |
| 4 | core_team | 0.225 | 0.050565 | |
| | prior_exp | −0.153 | 0.023482 | 7 |
| | rewards_recog | 0.124 | 0.015476 | 6 |
| | change_mgmt | 0.098 | 0.009561 | 5 |
| | pm_tools | 0.054 | 0.002904 | 4 |
| | dev_process | 0.036 | 0.001314 | 3 |
| | design_think | 0.031 | 0.000966 | 2 |
| | system_arch | 0.014 | 0.000183 | 1 |

### 前向回归法

我们根据偏相关系数，按照“前向添加”列所示的顺序，逐个添加变量。计算偏相关系数的 Python 代码如下所示。

### 后向回归法

最初，使用全部变量集（所有自变量对因变量）进行回归分析。如果模型不显著，我们根据其偏相关系数，逐个移除自变量。我们重复此过程，直到整个模型显著。变量被移除的顺序如表 5.5 的“后向移除”列所示。最初，我们有 11 个变量。我们按顺序移除了 system_arch、design_think、pm_tools、dev_process、change_mgmt、rewards_recog 和 prior_exp 这些变量。经过 7 次迭代后，剩下 4 个自变量，它们都是显著的。被选中的变量是 project_plan、tech_mentoring、team_skills 和 core_team。

在特定的迭代中，如果移除某个变量存在冲突，我们可以查看 $b_i$ 的 t 检验的显著性（注意，$b_i$ 是回归方程中自变量的系数）。同时，检查对调整后 $R^2$ 的贡献。我们将移除对调整后 $R^2$ 贡献最低或与 t 检验相关的 p 值最高的变量。

## 教程 5.5.1 前向回归法

在逐步回归中，自变量根据其对 R² 的影响，被逐个引入或移出回归方程。偏相关系数是变量选择的一个良好度量。

```python
import pandas as pd
import numpy  as np
```

安装 pingouin 包。您可以参考：
https://pingouin-stats.org/generated/pingouin.partial_corr.html

```python
!pip install pingouin
import pingouin as pin
```

从 GitHub 下载文件（参见第 1.3 章）

```python
d = pd.read_csv('itprojects.csv')

X = d[['change_mgmt', 'project_plan', 'tech_mentoring',
       'pm_tools', 'dev_process', 'system_arch', 'design_think',
       'team_skills', 'core_team', 'prior_exp', 'rewards_recog']]

PC = pd.DataFrame()
PC['variable'] = X.columns
PC['partial_corr'] = np.ones(len(PC.variable))
PC['incremental_R2'] = np.ones(len(PC.variable))

j = 0
for i in PC.variable:
    Xcov = X.drop(i, axis=1)
    pc   = pin.partial_corr(data=d, y='project_perf', x=i,
                            covar=list(Xcov.columns))
    PC['partial_corr'][j]   = round(pc['r'][0],3)
    PC['incremental_R2'][j] = pc['r'][0] ** 2
    j = j+1

PC = PC.sort_values(by='incremental_R2',ascending=True)
print(PC)
```

结果如表 5-5 偏相关性所示。

## 教程 5.5.2 后向回归法

```python
import statsmodels.api as sm  # 用于回归

X = d[['change_mgmt','project_plan','tech_mentoring','pm_tools','dev_process'
,'system_arch','design_think','team_skills','core_team','prior_exp','rewards_
recog']]
X['intercept']=1

y= d.project_perf
```

```python
for i in PC.variable:
    X.drop(i,inplace=True,axis=1)
    print(X.columns)
    model = sm.OLS(y,X)
    result=model.fit()
    modelfit = False
    for j in range(len(result.pvalues)-1):
        # 如果 p 值 > 0.05，我们发现了一个不显著的变量
        if result.pvalues[j] > 0.05:
            break
        # 最后一个是截距项，可以被剔除
        if j == (len(result.pvalues)-2):
            # 如果其他变量都是显著的，那么整个模型就是好的！
            modelfit = True
            break
    if modelfit == True:
        # 我们发现所有自变量都是显著的！
        # 让我们退出 'for' 循环！任务完成
        break

print(X.columns)
# 'project_plan','tech_mentoring','team_skills','core_team','intercept'
```

使用逐步回归中选择的特征来构建模型。

## 5.6 案例研究——特征排序

如果你有太多的变量，你可能需要根据偏回归系数或与 t 统计量相关的 p 值等标准对变量进行排序和选择。研究者可能会保留一些变量，即使它们不太重要，如果他/她从理论或实践角度认为它们对模型很重要。如果特征数量很少，可以手动挑选。然而，如果特征数量众多，我们可以使这个过程自动化。

### 特征排序——手动确定

[S10] 确定自变量的相对重要性。下面提到了一些方法。

1.  观察变量进入或退出时对 $R^2$ 的影响。更多细节请参见逐步回归部分。
2.  检查偏相关系数。
3.  检查标准化回归方程中偏回归系数的绝对值 |$b_i$|。
4.  检查双变量（$X_i$~y）相关系数的绝对值。
5.  检查部分相关系数。

### 自动特征选择

在本教程中，我们使用 'scikitlearn' 机器学习库来对特征进行排序和选择（参考：https://scikit-learn.org/stable/modules/linear_model.html）。估计器在初始特征集上进行“训练”。根据产生的特征排名，移除一些最不突出的特征。上述过程在修剪后的特征集上递归重复，直到达到所需的特征数量。第 11 章机器学习将更深入地阐述其基本概念。

## 教程 5.6 特征排序 - 手动确定

### 教程 5.6.1：检查偏回归系数 |$b_i$|

标准化 y 和 X，并构建回归模型分析。通过检查与 t 检验相关的 p 值来比较自变量的显著性。

```python
import pandas as pd
import statsmodels.api as sm  # 用于回归
from scipy import stats        # 用于 z-score 标准化
```

按照 5.4.1 中的步骤进行数据设置。读入 DataFrame d。

在 X 中设置特征。

```python
Xz = stats.zscore(X)
y = d.project_perf

model  = sm.OLS(y,Xz,missing='drop') # 如果有缺失值则丢弃
result = model.fit()
print(result.summary())
```

| bi | p-值 |
|---|---|
| project_plan | 0.6312 | 0 |
| team_skills | 0.2489 | 0.0044 |
| tech_mentoring | 0.2218 | 0.0077 |
| core_team | 0.197 | 0.0321 |
| rewards_recog | 0.099 | 0.24 |
| change_mgmt | 0.0777 | 0.3565 |
| pm_tools | 0.0396 | 0.6119 |
| dev_process | 0.0315 | 0.733 |

## 5.6 案例研究——特征排序

```
design_think    0.0286        0.7699
system_arch     0.0133        0.8986
prior_exp      -0.1451        0.147#
```

解释：-
上述变量按重要性降序排列。

### 教程 5.6.2 双变量（X_i ~ y）相关性

检查双变量（X_i ~ y）相关系数的绝对值。
按照 5.4.1 节进行数据设置。读入 DataFrame d；在 X 中设置特征。

```python
import numpy as np
varlist = X.columns
y = d.project_perf
corrmatrix = pd.DataFrame()
corrmatrix['variable'] = varlist
nvar = len(varlist)
corrmatrix['corr'] = [np.corrcoef(y,
    d[varlist[i]])[0,1] for i in range(nvar)]
corrmatrix.sort_values(by='corr',ascending=False)
```

```
            variable      corr
1     project_plan  0.675742
0     change_mgmt   0.447929
7     team_skills   0.392090
10    rewards_recog 0.273900
8     core_team     0.217314
5     system_arch   0.217010
9     prior_exp     0.193188
6     design_think  0.167782
4     dev_process   0.116861
2     tech_mentoring -0.088914
3     pm_tools      -0.130020
```

解释：-
由于多重共线性（或特征变量之间的相互依赖），每种方法会给出不同的结果。

### 教程 5.6.3 计算偏相关

每个特征与目标变量的关系。
保存偏相关的绝对值。对其进行排序。

```python
import pandas as pd
import pingouin as pin
import numpy as np

d=pd.read_csv('itprojects.csv')
X = d[['change_mgmt', 'project_plan', 'tech_mentoring', 'pm_tools',
       'dev_process', 'system_arch', 'design_think', 'team_skills',
       'core_team', 'prior_exp', 'rewards_recog']]

PC = pd.DataFrame()
PC['variable'] = X.columns
PC['partial_corr'] = np.ones(len(PC.variable))

j = 0
for i in PC.variable:
    Xcov = X.drop(i, axis=1)
    pc   = pin.partial_corr(data=d, y='project_perf',
                            x=i,covar=list(Xcov.columns))
    PC['partial_corr'][j]   = abs(pc['r'][0])
    j = j+1

PC.sort_values(by='partial_corr',ascending=True, inplace=True)
print(PC)
```

```
          variable  partial_corr
5     system_arch      0.013543
6    design_think      0.031087
4    dev_process      0.036254
3        pm_tools      0.053885
0    change_mgmt      0.097780
10  rewards_recog      0.124403
9       prior_exp      0.153238
8       core_team      0.224867
2  tech_mentoring      0.277566
7     team_skills      0.295748
1     project_plan      0.622318
```

分析：-
请注意，从双变量相关性得到的自变量排序与从偏相关性得到的排序不同。偏相关性在控制（或考虑）其他变量影响的情况下，评估两个变量之间的关联。因此，它更可靠。

### 教程 5.6.4 递归特征消除

将所需特征数量指定为输入。

```python
import pandas as pd
import numpy as np
from scipy import stats
from sklearn.linear_model import Ridge
from sklearn.linear_model import ElasticNet
from sklearn.feature_selection import RFE
from sklearn.feature_selection import RFECV

d=pd.read_csv('itprojects.csv')

X = d[['change_mgmt', 'project_plan', 'tech_mentoring', 'pm_tools',
       'dev_process', 'system_arch', 'design_think', 'team_skills',
       'core_team', 'prior_exp', 'rewards_recog']]

# z-score 标准化
X = stats.zscore(X) # 标准化 X

y = d.project_perf
```

### 教程 5.6.5 使用弹性网络的 RFE

弹性网络是机器学习中的一种正则化方法，有助于特征消除/特征选择。它是岭回归和 Lasso 回归的结合。更多细节将在第 11 章介绍。

```python
m=RFE(estimator=ElasticNet(), n_features_to_select=4, step=1,
      importance_getter='coef_')
m.fit(X,y)
selected_var = pd.DataFrame()
selected_var ['variable'] = X.columns
selected_var ['ranking'] =  m.ranking_
selected_var ['selected'] = m.support_
selected_var
```

```
variable  ranking  selected
0  change_mgmt         8     False
1  project_plan        1      True
2  tech_mentoring      7     False
3  pm_tools            6     False
4  dev_process         5     False
5  system_arch         4     False
6  design_think        3     False
7  team_skills         2     False
8  core_team           1      True
9  prior_exp           1      True
10 rewards_recog       1      True
```

```python
selected_var[selected_var.selected == True]
```

```
selected_var
1  project_plan        1      True
8  core_team           1      True
9  prior_exp           1      True
10 rewards_recog       1      True
```

### 教程 5.6.6 使用岭回归的 RFE

岭回归是机器学习中的一种正则化方法。更多细节将在第 11 章介绍。

```python
m=RFE(estimator=Ridge(), n_features_to_select=4, step=1,
      importance_getter='coef_')
m.fit(X,y)
selected_var = pd.DataFrame()
selected_var ['variable'] = X.columns
selected_var ['ranking'] =  m.ranking_
selected_var ['selected'] = m.support_
selected_var
```

```
variable  ranking  selected
0  change_mgmt         4      False
1  project_plan        1       True
2  tech_mentoring      1       True
3  pm_tools            6      False
4  dev_process         7      False
5  system_arch         8      False
6  design_think        5      False
7  team_skills         1       True
8  core_team           1       True
9  prior_exp           2      False
10 rewards_recog       3      False
```

```python
selected_var[selected_var.selected == True]
```

```
variable  ranking  selected
1  project_plan        1       True
2  tech_mentoring      1       True
7  team_skills         1       True
8  core_team           1       True
```

### 教程 5.6.7 RFECV：排序并选择最优变量数量

RFECV（带交叉验证的递归特征消除）用于选择最佳特征数量。

```python
m=RFECV(estimator=Ridge(),step=1, importance_getter='coef_')
m.fit(X,y)

selected_var = pd.DataFrame()
selected_var ['variable'] = X.columns
selected_var ['ranking'] =  m.ranking_
selected_var ['selected'] = m.support_
selected_var[selected_var.selected == True]
```

```
variable  ranking  selected
1  project_plan        1       True
2  tech_mentoring      1       True
7  team_skills         1       True
8  core_team           1       True
9  prior_exp           1       True
```

## 5.7 多项式回归

如果预测变量与因变量之间的关系不是线性的，我们可以添加额外的“交互”项来构建线性回归模型。尽管底层关系是多项式的，但在某些情况下可以使用上述技术进行建模。假设我们有两个变量 x 和 y。如果它们之间的关系不是线性的，我们可以引入额外的项，如 $x^2$、$y^2$ 和 $xy$，作为称为交互项的附加项。我们可以用下面的二次方程来建模这种关系。

$$(x + y)^2 = x^2 + 2xy + y^2$$

上述方程可以被视为涉及五个变量 $x$、$y$、$x^2$、$y^2$ 和 $xy$ 的线性关系。类似地，如果 $x$ 和 $y$ 之间的关系是更高次的多项式，可以通过包含更多的交互项（如 $x^3$、$y^3$、$x^2y$ 和 $xy^2$）来建模。

### 教程 5.7 多项式回归

### 教程 5.7.1 钻石数据 - 数据预处理

```python
import seaborn as sb
d = sb.load_dataset('diamonds')
d = d.dropna()

d['cuti']=d.cut.astype("category").cat.codes
d['colori']=d.color.astype("category").cat.codes
d['clarityi']=d.clarity.astype("category").cat.codes

X = d[['carat', 'cuti', 'colori', 'clarityi',
       'depth','table', 'x', 'y', 'z']]
y = d.price
```

### 教程 5.7.2 钻石数据 - OLS 线性回归

```python
from scipy import stats

# 使用 zscore 变换标准化特征
Xz = stats.zscore(X)

# 添加截距列 Xz['intercept'] = 1，或标准化 y
y = stats.zscore(y)

# 执行 OLS 线性回归
import statsmodels.api as sm  # 用于回归
model = sm.OLS(y,Xz,missing='drop').fit()
model.rsquared  # 0.907
```

### 教程 5.7.3 多项式回归

```python
from sklearn.linear_model import LinearRegression
from sklearn.preprocessing import StandardScaler
from sklearn.preprocessing import PolynomialFeatures
from scipy import stats
```

按照5.14.1所示进行数据集设置。标准化特征

```
Xz = stats.zscore(X)

y = stats.zscore(y)
```

创建多项式特征 X^2

```
polynomial = PolynomialFeatures(degree=2, include_bias=False)
XzPoly = polynomial.fit_transform(Xz)
```

拟合线性回归

```
model = LinearRegression().fit(XzPoly, y)
```

执行多项式回归

```
model.score(XzPoly, y)  # 0.963 (R²)
```

观察到多项式回归的解释力（R² = 0.963）高于线性回归（R² = 0.907）。

# 总结

相关性是衡量两个变量之间关联性质和强度的指标。皮尔逊相关系数（或积矩相关系数）*r* 表示两个度量（等距或比率尺度）变量之间的线性关联。*r* 的取值范围在 -1 到 +1 之间。

回归分析考察一个度量因变量（*y*）与一个或多个自变量（*X*）之间的关联关系。我们寻找一个解，使得观测到的 *y* 值与从方程 *y* = *f*(*X*) 估计出的值之间的误差最小化。最常用的方法是最小化误差平方和。高斯-马尔可夫定理断言，当线性回归模型中的误差不相关、具有相等方差且期望值为零时，普通最小二乘（OLS）估计量在所有线性无偏估计量中具有最小的抽样方差。

决定系数 R² 是 *y* 和 *x* 关联强度的指标。它是解释变异与总变异（回归平方和 / 回归平方和 + 残差平方和）的比率。R² 需要根据自变量数量（*k*）和样本量（*n*）进行调整。

在回归分析过程中，我们检查（Hair 等人，2010）F 统计量的 p 值以判断显著性，（Levin，2011）系数“bi”的“*t*”统计量的显著性水平，（Sundararajan，2023）决定系数，（Sundararajan 等人，2019）回归模型，（Sundararajan 等人，2019）观测值的自相关是否在可接受范围内，（Zaki 和 Meira，2014）因变量的偏度/峰度是否在可接受范围内，[7] 每个变量的方差膨胀因子（VIF）是否在可接受范围内，[8] 残差图是否满足同方差性，[9] 自变量与因变量的偏回归图是否满足同方差性，以及 [10] 自变量的相对重要性。

数据标准化的方法有很多：最小-最大法、z-score 法、小数定标法等。Z-score 标准化在统计数据挖掘中被广泛使用。

当预测变量之间的相关性非常高时，就会出现多重共线性。方差膨胀因子（VIF）是衡量多重共线性的指标。VIF 与容忍度值直接相关（VIF = 1/容忍度）。在社会科学研究中，VIF 值在 5 左右是可接受的。多重共线性会带来许多挑战，例如估计值的偏斜和自变量相对重要性的偏斜。解决方案之一是使用主成分分析，将高度相关的变量转换为更少的成分。

自相关是指时间序列中观测值序列或观测值之间的相似性。它可能导致标准误差被低估，并导致对预测变量显著性的误判。Durbin-Watson 检验统计量提供了对自相关性的评估。值在“2”左右是可接受的。

同方差性假设误差项的方差是恒定的。这是许多多元技术中的一个重要假设。

偏相关系数衡量的是在模型中其他自变量的影响保持不变的情况下，单个自变量与因变量之间关联的强度。它衡量的是自变量的增量预测效应。

部分相关衡量的是在回归模型中其他自变量的影响被移除后，单个自变量与因变量之间关联的强度。

赤池信息准则（AIC）是模型拟合度的指标。它用于比较模型。根据这个准则，使用尽可能少的自变量解释最大变异量的模型是最佳拟合模型。AIC 值越低，模型越好。

逐步回归是一种剔除不显著自变量的方法。根据对 $R^2$ 的影响，自变量被逐个引入或从回归方程中移除。偏相关系数是变量选择的良好度量。在向后回归法中，我们从模型中包含所有自变量开始，然后逐个从回归方程中移除变量。在向前法中，我们开始逐个向回归方程中添加自变量。多重共线性是变量选择中的一个主要挑战。

我们可能需要根据偏回归系数或与 t 统计量相关的 p 值等标准对变量进行排序和选择较少的变量。如果特征数量很少，可以手动挑选。然而，如果特征数量众多，我们可能会将这个过程自动化。

如果预测变量和因变量之间的关系不是线性的，我们可能会添加额外的“交互”项来构建有效的回归模型。尽管底层关系是多项式的，但可以将其建模为线性模型。

# 问题

### 理解

- 1. 说明相关性和协方差之间的关系？
- 2. 提供多元线性回归的应用。
- 3. 举例解释多项式回归。
- 4. 定义标准化回归方程及其应用。
- 5. 定义多元回归系数。
- 6. 比较偏相关系数与偏回归系数。
- 7. 陈述并解释检验多元回归模型整体显著性的假设。
- 8. 解释检查残差的目标。
- 9. 写一篇关于多重共线性的简短说明。多重共线性如何影响预测准确性？
- 10. 写一篇关于评估多元回归中预测变量相对重要性的方法的简短说明。提及在具有多个变量的模型的回归分析中可以采取的方法。
- 11. 用数学术语解释线性回归模型。
- 12. 提及线性回归的基本假设。
- 13. 写一篇关于回归分析中数据验证的简短说明。
- 14. 简要说明多元回归分析过程中的10个步骤。
- 15. 描述逐步回归分析。

## 应用

- 16. 你正在处理一个房地产数据集以预测房价。你会考虑在多元线性回归模型中包含哪些自变量（特征），为什么？
- 17. 你正在分析一个随时间变化的股票价格数据集。你将如何解决自相关问题，为什么这在此背景下很重要？
- 18. 给定一个包含多个高度相关自变量的数据集，描述你在构建多元线性回归模型之前为缓解多重共线性将采取的步骤。

## 练习

### 练习 5.1 相关图

确定以下变量之间关联的强度和显著性。同时，绘制联合分布图。

```
project_plan = [5, 2, 4, 4, 3, 5, 2, 2, 4, 2, 4, 4, 4, 3]
project_outcome = [3, 2, 5, 3, 2, 6, 1, 2, 5, 2, 3, 4, 3, 3, 4]
```

### 练习 5.2 回归图

计算以下变量的决定系数及其关联的显著性。同时绘制联合分布图。

```
independent variable: project_plan = [5, 2, 4, 4, 3, 5, 2, 2, 4, 2, 4, 4, 4, 3]
dependent variable: project_outcome = [3, 2, 5, 3, 2, 6, 1, 2, 5, 2, 3, 4, 3, 3, 4]
```

### 练习 5.3 回归分析

对‘mpg’数据集进行回归分析，以确定决定油耗的因素。该数据集可以从 seaborn 库中获取。

### 练习 5.4 多重共线性

考虑在练习 5.3 中对‘mpg’数据集进行的回归分析。评论回归中涉及的自变量的多重共线性。

### 练习 5.5 预测变量的相对重要性

考虑在练习 5.3 中对‘mpg’数据集进行的回归分析。评论变量的相对重要性。

### 练习 5.6 残差图

考虑在练习 5.3 中对‘mpg’数据集进行的回归分析。绘制“残差图”并解释该图。

### 练习 5.7 偏相关图

考虑在练习 5.3 中对‘mpg’数据集进行的回归分析。绘制“偏相关图”并解释这些图。

### 练习 5.8 自动排序和选择特定数量的参数

考虑数据集‘mpg’。展示一种选择决定油耗的特定数量自变量的方法。

### 练习 5.9 自动确定最佳数量的参数

考虑数据集‘mpg’。展示一种选择决定油耗的特定数量自变量的方法。

### 练习 5.10 执行回归分析以预测钻石价格

参见第1.6节关于钻石数据集的简要描述。使用‘diamonds’数据集构建一个回归模型来预测钻石价格。执行详细的回归分析。

## 练习 5.11 每加仑英里数回归分析

在一项研究影响旧型号出租车速度（“mpg”）因素的研究中，以下因素被确定为显著预测变量：马力和重量。回归分析结果如下所示。请解释这些结果。

```
OLS Regression Results
==============================================================================
Dep. Variable:                    mpg   R-squared:                       0.706
Model:                            OLS   Adj. R-squared:                  0.705
Method:                 Least Squares   F-statistic:                     467.9
Date:                Fri, 01 Oct 2021   Prob (F-statistic):           3.06e-104
Time:                        17:44:24   Log-Likelihood:                -1121.0
No. Observations:                 392   AIC:                             2248.
Df Residuals:                     389   BIC:                             2260.
Df Model:                           2                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
horsepower    -0.0473      0.011     -4.267      0.000      -0.069      -0.026
weight        -0.0058      0.001    -11.535      0.000      -0.007      -0.005
intercept     45.6402      0.793     57.540      0.000      44.081      47.200
==============================================================================
Omnibus:                       35.336   Durbin-Watson:                   0.858
Prob(Omnibus):                  0.000   Jarque-Bera (JB):               45.973
Skew:                           0.683   Prob(JB):                     1.04e-10
Kurtosis:                       3.974   Cond. No.                     1.15e+04
==============================================================================
```

# 参考文献

Hair JF, Black WC, Babin BJ, Anderson RE (2010) Multivariate data analysis. Vectors. https://doi.org/10.1016/j.ijpharm.2011.02.019
Levin R (2011) Statistics for management. The Statistician (1). https://doi.org/10.2307/2348398
Malhotra NK (2020) Marketing research an applied orientation, 7th edn. Pearson Education
Sundararajan S (2023) MVA-ML. https://github.com/sun-sri/MVA-ML
Sundararajan S, Marath B, K. Vijayaraghavan P (2019) Variation of risk profile across software life cycle in IS outsourcing. Softw Qual J 27(4). https://doi.org/10.1007/s11219-019-09451-8
Zaki MJ, Meira W (2014) Data mining and analysis: fundamental concepts and algorithms. Cambridge University Press

# 第6章
分类

![](img/91137c9ca9c22076d6a8198bb3ca97fa_202_0.png)

## 学习目标

- 理解分类的基本概念和原理。
- 演示主要的分类方法，如逻辑回归、线性判别分析（LDA）、决策树和支持向量机，并通过基于Python的程序演示其用法。
- 熟悉其他分类方法——贝叶斯分类方法、贝叶斯信念网络、基于规则的分类、K近邻、反向传播和遗传算法。

## 概述

本章首先讨论分类的原理和概念——概述流行的分类方法、度量标准和模型性能。然后我们探讨各种分类方法，如逻辑回归、线性判别分析（LDA）、决策树和支持向量机。我们将通过基于Python的教程来演示这些方法。本章最后简要介绍了其他分类方法——贝叶斯分类、贝叶斯信念网络、基于规则的分类、K近邻、反向传播和遗传算法。分类在“机器学习”和“人工智能与深度神经网络”章节中有进一步讨论。本章的学习为这些讨论奠定了坚实的基础。

**补充信息** 在线版本包含补充材料，可在 [https://doi.org/10.1007/978-981-99-0353-5_6](https://doi.org/10.1007/978-981-99-0353-5_6) 获取。

## 定义

反向传播：神经网络通过调整权重来优化其正确预测类标签的能力，从而进行学习。

贝叶斯信念网络：特征的多重共线性是多元分析中的一个主要挑战。贝叶斯信念网络是概率图模型，表示特征子集之间的依赖关系，并基于联合条件概率分布进行建模。

分类：分类是数据挖掘中广泛使用的统计技术。它用于预测分类类标签。

决策树：决策树是排列成二叉树的节点集合。内部节点评估用于分类的逻辑条件。叶节点包含实际数据。

F1分数：分类器的常见性能度量包括——精确率、召回率和F1分数。F1分数或F分数是精确率和召回率的调和平均值。F1分数 = 2PR / (P+R)。

遗传算法：遗传算法非常适合并行化。它们在分类和各种优化问题中都有应用。在数据挖掘中，它们还可以用于评估替代算法的有效性。

基尼指数：在实践中，我们遇到具有众多特征变量的数据，需要识别、排序和选择重要的变量。信息增益和基尼指数是选择最佳特征的常用度量。

核函数：支持向量机（SVM）使用非线性映射将原始训练数据转换到更高维度，以使分类变得可行。SVM使用的数据转换函数称为核函数，包括多种函数，如多项式、径向基函数（RBF）和S形函数。

K近邻（KNN）：最近邻维护一组由n个特征或维度描述的训练数据点。给定一个未知元组，K近邻分类器搜索K个最近的训练数据点。邻近度使用距离度量（如欧几里得距离）来衡量。

线性判别分析：线性判别分析（LDA）是一种在目标变量为分类变量且特征为数值型时分析数据的技术。如果有c个目标类别，我们最多需要c-1个判别函数，使用特征变量，这些函数将最好地区分目标类别。

逻辑回归：二元逻辑回归使用一组数值特征进行二分类。这可以扩展到多类分类；如果我们有c个类别，我们最多需要c-1个分类器。

朴素贝叶斯分类：贝叶斯分类器预测类别成员概率。贝叶斯分类器假设一个特征对分类的影响独立于其他特征，这有助于简化计算。这个假设被称为类条件独立性，从而产生了“朴素”贝叶斯分类方法。

过拟合：决策树可能生长出太多分支。这可能是由于噪声或异常值等原因造成的。这种过拟合会导致对未见样本的准确性差。此外，对于大数据集，该过程在计算上可能代价高昂。有两种方法可以避免过拟合。在预剪枝中，如果拟合优度低于阈值，我们提前停止分支构建。在后剪枝中，我们从“完全生长”的树中移除分支。

精确率：分类器的常见性能度量包括——精确率、召回率和F1分数。精确率代表精确性——分类器标记为正例的案例中有多少百分比是正例？精确率 = TP / (TP + FP)。

召回率：分类器的常见性能度量包括——精确率、召回率和F1分数。召回率是完整性的度量——分类器将多少百分比的正例标记为正例？召回率 = TP / (TP + FN)。

基于规则的分类：如果决策树中间节点的条件写成 {if … then … else} 规则，则称为基于规则的分类。从根到叶的每条路径创建一条规则。规则必须是互斥且完全穷尽的。

逐步判别分析：在逐步判别分析中，特征根据其区分组的能力被逐一输入（或移除）。

支持向量机：支持向量机（SVM）使用非线性映射将初始训练数据转换到更高维空间。通过应用适当的映射到足够高的维度，总可以找到一个超平面来有效分离两类数据。SVM通过利用支持向量和间隔来确定这个超平面。支持向量表示靠近决策边界的数据点，在定义间隔方面起着关键作用。

树剪枝：参见过拟合。

## 6.1 引言

分类是数据挖掘中广泛使用的统计技术。它用于预测分类类标签。回归模型使用连续值函数进行数值预测——例如，销售额。分类模型预测分类（离散或无序）类标签——例如，信用/贷款批准、欺诈检测和医疗诊断。见图6.1。

有各种分类方法，研究人员也在不断开发用于分类大数据和网络图的新方法。下面列出了一些流行的方法。

## 6.1 数值预测与分类

- 二元逻辑回归/二分类。
- LDA——线性判别分析。
- 贝叶斯分类方法。
- 决策树归纳。
- SVM——支持向量机。
- 基于规则的分类。
- 贝叶斯信念网络。
- KNN（K近邻）。
- 反向传播（神经网络）。
- 遗传算法。

让我们考虑一个简单的分类示例。鸢尾花数据集包含对150朵属于三个类别——山鸢尾、变色鸢尾和维吉尼亚鸢尾——的鸢尾花的测量数据。测量了四个特征——花萼和花瓣的长度与宽度。基于这些特征，我们能否将一朵花正确分类到其所属类别？我们将使用各种分类方法来探索这个问题。数据的可视化描述见图6.2，相应的Python代码如下所示。

### 教程6.1 鸢尾花数据描述

```python
import pandas as pd
import seaborn as sb
pdf = sb.load_dataset('iris')
import matplotlib.pyplot as plt

pdf.info()
sb.set(font_scale = 1.5)

# 所有变量的概率密度函数，叠加显示
pdf.plot(kind='kde')
```

## 6.2 二元逻辑回归

```python
sb.scatterplot(x='petal_length', y='petal_width', data=pdf, hue='species')
sb.scatterplot(x='petal_length', y='sepal_width', data=pdf, hue='species')
sb.scatterplot(x='petal_width',  y='sepal_width', data=pdf, hue='species')
```

二元逻辑回归是一种使用一组数值特征进行二分类的分类方法。这可以扩展用于多分类问题。

假设一个二分类问题，目标变量 y ∈ {0, 1}。假设有 k 个特征（或变量或预测因子）X₁ ... Xₖ，以及相关的系数 b₁ ... bₖ

$$z = b_0 + b_1X_1 + b_2X_2 + \cdots + b_kX_k$$

在上面的方程中，‘z’可以取任何实数值。为了将‘z’用于二分类，我们可以通过*对数逆变换*将‘z’的值映射到 {0,1}。

$$P(y = 1) = \frac{1}{1 + e^{-z}}$$

其中
P(y=1) 是输入属于类别‘1’的概率，
z 是得分或对数几率（logit）。
更具体地说，*对数几率逆变换*或 Sigmoid 函数可以表示如下：

$$P(y = 1|X_i, b_i) = \frac{1}{1 + e^{-z}}$$

我们在二元逻辑回归中使用 Sigmoid 变换。在二元逻辑回归中，目标变量 $y \in \{0, 1\}$。假设 $\hat{y}$ 是 y 的最佳估计。我们可以将 $\hat{y}$ 表示如下：

$$\hat{y} = 1, \text{if } P(y = 1|X_i, \beta_i) \ge 0.5; \hat{y} = \text{otherwise}$$

Logit 模型的参数 ($b_i$) 使用最大似然法进行估计（注意，$b_i$ 是从数据样本中计算得出的，它们被期望是总体参数 $\beta_i$ 的最佳估计）。Logit、Sigmoid（或对数几率逆变换）和二元逻辑回归方法在图6.3中进行了图示说明。

逻辑回归是一种二分类算法，它对观测值属于两个类别之一的概率进行建模。这可以扩展用于多分类。让我们看看两种流行的方法。在一对多（OvA）或一对其余（OvR）方法中，我们为数据集中的每个类别创建一个单独的二元逻辑回归模型。对于每个模型，一个类别被视为“正”类，所有其他类别被归为“负”类。在预测时，我们将所有模型应用于一个输入。选择给出最高概率的模型所关联的类别作为预测类别。

在 Softmax 回归（多项逻辑回归）中，使用单个逻辑回归模型——但经过修改以直接处理多个类别。该模型不是对二元结果（0或1）建模，而是为每个类别分配一个概率，然后使用 Softmax 函数对这些概率进行归一化。Softmax 函数确保概率之和为1，并选择概率最高的类别作为预测结果。这种方法适用于类别数量较多的问题。这种方法在机器学习中被广泛使用。Softmax 函数返回一个向量，表示对象属于每个类别的概率，表达式如下：

$$P(y = i) = \frac{e^{-zi}}{\sum_{j=1}^{k} e^{-zj}}$$

其中
P(y=i) 是输入属于类别 i 的概率，
zi 是与类别 i 相关的得分或对数几率，
k 是类别总数。

## 6.3 模型性能

分类器必须能够精确预测未知对象的类别标签。有几种衡量分类器性能的指标。表6.1显示了一些常用指标。教程6.2演示了一个示例。

- 精确率（Precision）：精确率代表精确性——分类器标记为正例的案例中，实际为正例的百分比是多少？精确率 = TP / (TP+FP)。
- 召回率（Recall）：召回率是完整性的度量——分类器将多少比例的正例标记为正例？召回率 = TP / (TP+FN)。
- F1分数（F1-score）：F1分数或F分数是精确率和召回率的调和平均值。F1分数 = 2PR / (P+R)（表6.1）。

训练好的分类器在预测未知对象时必须稳健且准确。以下方法用于评估和提高模型的预测准确性——交叉验证和集成。交叉验证旨在评估单个机器学习模型的性能和泛化能力——预测模型在未见数据上的表现如何，并识别潜在问题，如过拟合或欠拟合。它涉及将训练数据集拆分为多个子集或“折”，以迭代方式训练和测试模型。集成方法结合多个基础机器学习模型的预测，以创建更稳健、更准确的预测模型。关于此主题的详细讨论见第11.6.5节，集成方法（表6.2）。

### 表6.1 分类模型中的性能度量

| | | 预测标签 | | |
|---|---|---|---|---|
| | | 1 | 0 | |
| 观测标签 | 1 | 真正例 (TP) | 假反例 (FN) | R (**召回率**) = TP / (TP+FN)<br>真正例率 |
| | 0 | 假正例 (FP) | 真反例 (TN) | **F1分数** = 2PR / (P+R) |
| | | P (**精确率**) = TP / (TP+FP) | **准确率** = (TP+TN) / (TP+TN+FP+FN) | 支持度 = (TP+TN+FP+FN) |

### 表6.2 精确率和召回率的计算

| | 预测类别 | | 实际类别 | 召回率 (R) = |
|---|---|---|---|---|
| | 变色鸢尾 | 非变色鸢尾 | | |
| 变色鸢尾 | 47 | 3 | 50 | 47 / 50 = 0.94<br>（行方向比率） |
| 非变色鸢尾 | 0 | 50 | | |
| 总计 | 47 | | | |
| 精确率 (P) = | 47 / 47 = 1 | （列方向比率） | | |

### 教程6.3.1 二元逻辑回归

在本教程中，我们使用二元逻辑回归方法将鸢尾花分为两类——变色鸢尾和维吉尼亚鸢尾。

```python
import pandas as pd
import seaborn as sb
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report, confusion_matrix

d = sb.load_dataset('iris')
d.info()

d.columns
# 'sepal_length', 'sepal_width', 'petal_length', 'petal_width', 'species'

d.species.unique() # 'setosa', 'versicolor', 'virginica'

# 选择与两个类别相关的数据 - 变色鸢尾，维吉尼亚鸢尾
d2class = d[(d.species=='versicolor') | (d.species=='virginica')]

# 用四个特征加载 X
X = d2class[['sepal_length', 'sepal_width', 'petal_length', 'petal_width']]

# 用目标标签加载 y - 'species'
y = d2class.species
```

设置分类器

```python
model = LogisticRegression(solver='liblinear', random_state=0)
```

训练模型

```python
model.fit(X, y)
```

```python
model.classes_ # ['versicolor', 'virginica']
```

```python
model.coef_.round(2) # [-1.71, -1.53, 2.47, 2.56]
```

[-1.71, -1.53, 2.47, 2.56] 是对应于四个特征 x1,x2,x3,x4 的系数 (b1, b2, b3, b4)

```python
model.intercept_.round(3) # [-1.216] # 截距或 b0
```

```python
confusion_matrix(y, model.predict(X))
```

array([[47, 3],# 47朵变色鸢尾花被正确分类
       [ 0, 50]  #  3朵变色鸢尾花被错误分类

F分数 = 2*P*R / (P + R) = 2*1* 0.94 / (1 + 0.94) = 0.97

```python
print(classification_report(y, model.predict(X)))
```

| | 精确率 | 召回率 | F1分数 | 支持度 |
|---|---|---|---|---|
| 变色鸢尾 | 1.00 | 0.94 | 0.97 | 50 |
| 维吉尼亚鸢尾 | 0.94 | 1.00 | 0.97 | 50 |
| 准确率（总体） | | | 0.97 | 100 |
| 宏平均（总体） | 0.97 | 0.97 | 0.97 | 100 |
| 加权平均 | 0.97 | 0.97 | 0.97 | 100 |

权重是根据支持度（样本量）给出的。这里选择了50个变色鸢尾和50个维吉尼亚鸢尾实例；因此，权重相等。这反映在“加权平均”中。

### 教程6.3.2 逻辑回归 - 多分类

```python
import pandas as pd
import seaborn as sb
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report, confusion_matrix
```

```python
d = sb.load_dataset('iris')
d.info()
d.columns
d.species.unique() # 'setosa', 'versicolor', 'virginica'
```

```python
X = d[['sepal_length', 'sepal_width', 'petal_length', 'petal_width']]
y = d.species
```

model.classes_ # ('setosa', 'versicolor', 'virginica')
model.coef_.round(2)
[[ 0.41,  1.46, -2.26, -1.02],   逻辑判别函数-1 系数
 [ 0.43, -1.61,  0.58, -1.41],   逻辑判别函数-2 系数
 [-1.71, -1.53,  2.47,  2.56]]   逻辑判别函数-3 系数

model.intercept_.round(3) # [ 0.264,  1.094, -1.215]
三个逻辑判别函数对应的截距

confusion_matrix(y, model.predict(X))
array([[50,  0,  0],
       [ 0, 45,  5],
       [ 0,  1, 49]])

print(classification_report(y, model.predict(X)))
              precision    recall  f1-score   support

      setosa       1.00      1.00      1.00        50
  versicolor       0.98      0.90      0.94        50
   virginica       0.91      0.98      0.94        50

    accuracy                           0.96       150

## 6.4 线性判别分析 (LDA)

判别分析是一种用于分析目标变量为分类变量而特征为数值变量的数据的技术。如果有 c 个目标类别，我们最多需要 c-1 个判别函数来区分目标类别 (Malhotra 2020)。假设我们有 k 个特征变量 (X₁ ... Xₖ)。判别分析模型可以表示如下：

Dᵢ = b₀ + b₁X₁ + b₂X₂ + ... + bₖXₖ

其中

Dᵢ 是第 i 个判别函数的判别得分，
bᵢ 是第 i 个判别函数中的判别系数或权重，
Xᵢ 是第 i 个特征变量。

系数或权重 (b) 的估计使得组间差异尽可能大。当判别函数的组间平方和与组内平方和之比达到最大时，就会出现这种情况。
我们可以在判别函数中包含所有特征。或者，我们也可以只包含关键特征。这可以通过逐步判别分析来实现，它类似于逐步多元回归。在此方法中，特征根据其区分组别的能力被逐一引入（或移除）。我们逐一分析每个特征的方差，将目标变量视为类别或分组变量。判别函数包含具有最高 F 比率的特征，前提是它在统计上显著。接下来，基于最高的调整后 F 比率添加下一个特征，同时考虑所有特征，包括先前选择的特征。这个迭代过程持续进行，直到所有特征变量都被包含在内。

### 教程 6.4.1 线性判别分析

在本教程中，我们使用线性判别分析方法对鸢尾花进行分类

```python
import pandas as pd
import seaborn as sb
from sklearn.discriminant_analysis import LinearDiscriminantAnalysis
from sklearn.metrics import classification_report, confusion_matrix

d = sb.load_dataset('iris')
d.info()

X = d[['sepal_length', 'sepal_width', 'petal_length', 'petal_width']]
y = d.species
```

设置 LDA 分类器

```python
model = LinearDiscriminantAnalysis(solver='svd')
```

关于求解器的说明

- **'svd'**：奇异值分解（默认）。SVD 不计算协方差矩阵。因此，对于具有大量特征的数据，推荐使用此求解器。
- **'lsqr'**：最小二乘解。可以与收缩或自定义协方差估计器结合使用。
- **'eigen'**：特征值分解。可以与收缩或自定义协方差估计器结合使用。

训练 LDA 分类器

```python
model.fit(X, y)

model.classes_ # ['setosa', 'versicolor', 'virginica']
```

判别函数 1 的系数

```python
model.coef_.round(2)
array([[  6.31,  12.14, -16.95, -20.77],
       [ -1.53,  -4.38,   4.7 ,   3.06], # 判别函数1 系数
       [ -4.78,  -7.76,  12.25,  17.71]]) # 判别函数1 系数
```

三个判别函数的截距

```python
model.intercept_.round(3)
# [-15.47, -2.02, -33.53]
```

```python
confusion_matrix(y, model.predict(X))
array([[50,  0,  0],   # 所有 setosa 花都被正确分类
       [ 0, 48,  2],   # 两朵 versicolor 花被错误分类
       [ 0,  1, 49]])  # 一朵 virginica 花被错误分类
```

```python
print(classification_report(y, model.predict(X)))
```

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| setosa | 1.00 | 1.00 | 1.00 | 50 |
| versicolor | 0.98 | 0.96 | 0.97 | 50 |
| virginica | 0.96 | 0.98 | 0.97 | 50 |
| accuracy | | | 0.98 | 150 |

## 6.5 决策树

决策树方法使用基于树的分类方法，利用分类或度量属性进行节点分裂。我们将讨论一个使用度量属性生成二叉树的简单算法。

### 6.5.1 基本决策树算法

二叉决策树是排列成二叉树的节点集合。树有一个根节点。从每个节点出发，有两个分支。终端节点称为叶节点，所有其他节点称为内部节点。内部节点评估用于分类的逻辑条件。如果条件为真，我们遍历到左分支；否则遍历到右分支。树遍历在叶节点结束。叶节点包含实际数据。参见图 6.4。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_213_0.png)

![](img/91137c9ca9c22076d6a8198bb3ca97fa_214_0.png)

```
|--- pl <= 2.45
|   |--- class: setosa
|--- pl > 2.45
|   |--- pw <= 1.75
|   |   |--- pl <= 4.95
|   |   |   |--- pw <= 1.65
|   |   |   |   |--- class: versicolor
|   |   |   |--- pw > 1.65
|   |   |   |   |--- class: virginica
|   |   |--- pl > 4.95
|   |   |   |--- pw <= 1.55
|   |   |   |   |--- class: virginica
|   |   |   |--- pw > 1.55
|   |   |   |   |--- pl <= 5.45
|   |   |   |   |   |--- class: versicolor
|   |   |   |   |--- pl > 5.45
|   |   |   |   |   |--- class: virginica
|   |--- pw > 1.75
|   |   |--- pl <= 4.85
|   |   |   |--- sw <= 3.10
|   |   |   |   |--- class: virginica
|   |   |   |--- sw > 3.10
|   |   |   |   |--- class: versicolor
|   |   |--- pl > 4.85
|   |   |   |--- class: virginica
```

(a) 决策树图

(b) 决策树规则

**图 6.5** 决策树图及相应规则

我们的目标是使用四个特征——花萼和花瓣的长度和宽度，将鸢尾花分为三个标签——setosa、versicolor 和 virginica。根节点评估条件——花瓣长度 <= 2.45 厘米？如果条件为真，我们遍历到左分支；否则遍历到右分支。叶节点包含数据子集和相关的目标标签（setosa、versicolor 和 virginica）。

如果叶节点中的所有数据都属于一个类别标签，那么我们将该叶节点称为纯节点。叶节点的纯度随深度增加而提高。如果分类器准确率为 100%，则完全展开的树的叶节点将全部是纯的。终止树构建的条件如下：

- 所有叶节点中的所有样本都是纯的（属于同一类别）。
- 仅当分裂节点能导致不纯度充分降低时才进行分裂。
- 设置创建叶节点的最小样本数。
- 没有剩余样本。

然而，穷尽的树构建可能导致过拟合。此外，对于大型数据集，该过程可能在计算上代价高昂。因此，需要对树进行剪枝。这将在后面讨论（图 6.5）。

### 6.5.2 特征选择

分类器的准确性由组成特征决定——给定特征集对当前现象的定义有多全面，以及特征是否不相关。在实践中，我们经常遇到具有众多特征变量的数据，需要识别、排序和选择关键特征。假设有一个带有类别标签的数据对象的数据集 D。为了构建决策树，我们必须根据分裂标准将 D 分割成子集。最终目标是获得纯分区（子集中的所有数据都属于一个类别标签）。信息增益和基尼指数是用于选择下一个节点分裂的最佳特征的一些常用度量。当类别数量很大时，基尼指数的计算成本很高。那些不特别关注数学细节的人可以跳过本小节的其余部分，直接进入“过拟合与树剪枝”。

#### 信息增益

考虑一个分类问题，其中每个对象由一组特征 {A ... K} 表征。假设有 'm' 个不同的类别。Ci (i = 1, ..., m)。设 D 是待分类的带标签对象的数据集。

D 中一个对象属于类 Ci 的概率 'pi'。
= D 中属于类-i 的对象数量 / D 中的对象总数

$$p_i = \frac{|C_i, D|}{|D|}$$

以下方程 (Jiawei Han, Micheline Kamber, 2014) 给出了分类一个对象所需的信息。Info (D) 也称为熵。

$$Info(D) = \sum_{i=1}^{m} p_i \log_2(p_i)$$

假设我们使用特征 'A' 将 D 划分为 v 个分区。进一步分类所需的信息可以表示如下：

$$Info_A(D) = \sum_{j=1}^{v} \frac{D_j}{D} Info(D_j)$$

基于上述方程，使用特征 'A' 进行分类所获得的信息增益可以表示如下：

$$Gain(A) = Info(D) - Info_A(D)$$

从给定的特征集 {A ... K} 中，选择能带来最大信息增益的特征。使用所选特征进行分类。对其余特征重复此过程，直到实现最佳分类。

## 基尼指数

考虑一个分类问题，其中每个对象由一组特征 {A ... K} 表征。假设有‘m’个不同的类别，Ci (i = 1, ..., m)。设 D 为待分类的带标签对象数据集。

对象在 D 中属于类别 Ci 的概率‘pi’。
= D 中类别-i 的对象数量 / D 中的对象总数

$$p_i = \frac{|C_i, D|}{|D|}$$

基尼指数衡量 D 的不纯度，表达式如下（Jiawei Han, Micheline Kamber, 2014）：

$$Gini(D) = 1 - \sum_{i=1}^{m} (p_i)^2$$

考虑特征 A 将对象集合 D 分割为两个分区 D1 和 D2。使用特征 A 分割后，D 的基尼指数可表示如下：

$$Gini_A(D) = \frac{|D_1|}{|D|} Gini(D_1) + \frac{|D_2|}{|D|} Gini(D_2)$$

使用特征 A 对 D 进行分区后，不纯度的减少量可表示如下：

$$\Delta Gini(A) = Gini(D) - Gini_A(D)$$

从给定的特征集 {A ... K} 中，选择能提供最大不纯度减少量的特征。使用所选特征进行分类。对其余特征重复此过程，直到实现最优分类。

## 6.5.3 过拟合与树剪枝

过拟合：决策树可能生长出过多分支。这可能归因于噪声或异常值等原因。这种过拟合会导致对未见样本的预测准确性降低。此外，对于大型数据集，穷举构建树或访问树在计算上代价高昂。因此需要进行树剪枝，这可以在树构建过程中或之后进行。避免过拟合的两种方法是预剪枝和后剪枝。

预剪枝：提前终止树构建。如果分裂节点会导致拟合优度度量低于阈值，则不分裂该节点。这里的挑战在于确定合适的阈值。

后剪枝：从“完全生长”的树中移除分支，得到一个逐步剪枝的树。我们可以从训练过程中留出一些数据，用于测试和识别最佳剪枝树。

## 6.5.4 各种决策树算法

机器学习和数据挖掘中使用了几种决策树算法。下面提到其中一些。

ID3 是最早的决策树算法之一。它使用信息增益来选择分裂节点的最佳属性。然而，它偏好具有多个值的属性，并且仅使用分类属性进行节点分裂。算法‘C4.5’是 ID3 的改进版本，它使用增益比作为属性选择的标准。该算法还可以使用连续值属性，并处理分类和回归任务。

CART（分类与回归树）是另一种广泛使用的决策树算法。它使用基尼不纯度进行分类，使用均方误差（MSE）进行回归，作为节点分裂标准来构建二叉树。CART 以其灵活性和处理各种数据类型的能力而闻名。

CHAID（卡方自动交互检测器）主要用于分类数据，使用卡方检验来发现属性与目标变量之间的显著关联。它可以处理分类和回归任务。

随机森林是一种集成方法（在第 11.6.5 节讨论），它结合多个决策树以提高预测准确性并减少过拟合。XGBoost（极端梯度提升）和 LightGBM 是其他一些使用决策树作为基础学习器的梯度提升框架。它们针对速度进行了优化，并且可扩展（能高效处理大型数据集）。CatBoost：CatBoost 是一种专注于分类特征处理的梯度提升算法。

## 教程 6.5 决策树分类

在本教程中，我们使用决策树方法对鸢尾花进行分类。

### 教程 6.5.1 决策树分类报告

```python
import pandas as pd
import seaborn as sb
from sklearn.tree import DecisionTreeClassifier
from sklearn.metrics import classification_report, confusion_matrix

d = sb.load_dataset('iris')
d.info()
```

## 6.5 决策树

```python
X = d[['sepal_length', 'sepal_width', 'petal_length', 'petal_width']]
y = d.species

model = DecisionTreeClassifier()
model.fit(X, y)

model.classes_       # ['setosa', 'versicolor', 'virginica']

confusion_matrix(y, model.predict(X))
array([[50,  0,  0],
       [ 0, 50,  0],
       [ 0,  0, 50]])

print(classification_report(y, model.predict(X)))
              precision    recall  f1-score   support

      setosa       1.00      1.00      1.00        50
  versicolor       1.00      1.00      1.00        50
   virginica       1.00      1.00      1.00        50

    accuracy                           1.00       150

model.criterion  # 'gini' index measure for node splitting

model.feature_importances_.round(3)
([0.013, 0.013, 0.051, 0.923])
'petal_width'(1), 'petal_length'(2), 'sepal_length'(3), 'sepal_width'(3)

model.score(X,y) # 1.0 (100%)
```

### 教程 6.5.2 决策树图（简单）

```python
import pandas as pd
import seaborn as sb
from sklearn.tree import DecisionTreeClassifier

d = sb.load_dataset('iris')

X = d[['sepal_length', 'sepal_width', 'petal_length', 'petal_width']]
y = d.species

model = DecisionTreeClassifier()
model.fit(X, y)

from sklearn import tree
import matplotlib.pyplot as plt
plt.figure(figsize=(16,10),dpi=100, edgecolor='black', facecolor='white')

tree.plot_tree(model,fontsize=14)
```

参见图 6-4：完整决策树图

### 教程 6.5.3 决策树文本描述

```python
from sklearn.tree import export_text
```

此处使用教程 6.5.2 决策树图中生成的模型。

```python
dtctext = export_text(model, feature_names=['sl', 'sw', 'pl', 'pw'])
print(dtctext)
```

参见图 6-5 (b)：决策树图

### 教程 6.5.4 决策树优雅图形

安装 Graphviz。
您可以参考：https://scikit-learn.org/stable/modules/tree.html
以及 https://graphviz.org/

```python
!pip install graphviz

import graphviz
```

此处使用前面决策树教程中生成的模型。

```python
tree_data = tree.export_graphviz(model, out_file=None, max_depth=2,
                                feature_names=['sl','sw','pl','pw'],
                                class_names=['setosa', 'versicolor', 'virginica'],
                                filled=True, rounded=True, special_characters=True)
tree_graph = graphviz.Source(tree_data)
tree_graph # 参见图 6-5 (a)：决策树图
tree_graph.render("iris") # 树以 pdf 格式写入磁盘
```

## 6.6 支持向量机

支持向量机采用非线性映射将初始训练数据转换到更高维空间。在这个扩展的维度中，SVM 寻找一个最优的线性分离超平面，称为“决策边界”。通过有效的非线性映射到合适的高维度，来自两个类别的数据可以始终被一个超平面分开，正如（Deisenroth 2020; Géron 2019）所指出的。SVM 使用支持向量和间隔来识别和定义这个超平面。支持向量是决策边界上的数据点，对于确定最优分离至关重要。这些支持向量定义的间隔代表了不同类别之间的空间间隙或距离（图 6.6）。

在图 6.6 中，虚线代表间隔。接触左侧虚线的蓝色和绿色点以及接触右侧虚线的橙色点称为支持向量。中间的粗线是最优超平面。虚线之间的距离就是“间隔”。可以想象，有无限多个超平面可以分离任何两个类别。SVM 搜索具有最大间隔的超平面，即最大间隔超平面（MMH）。

6.7 其他分类方法

201

图 6.6 支持向量、间隔和核技巧

![](img/91137c9ca9c22076d6a8198bb3ca97fa_220_0.png)

SVM 使用的数据转换函数称为核函数，包括多项式、径向基函数（RBF）和 sigmoid 等多种函数。用于非线性 SVM 的决策超平面与一些流行的神经网络分类器相似。例如，使用高斯径向基函数（RBF）的 SVM 会产生与 RBF 神经网络相同的决策超平面（Jiawei Han, Micheline Kamber, 2014）。使用 sigmoid 核的 SVM 等同于一个称为多层感知器的两层神经网络。我们的教程将使用最流行的核函数 RBF。

如果维度很高，将数据转换到更高维度可能代价高昂。核技巧为此提供了一个实用的解决方案。在这种情况下，核函数返回两个数据点在高维特征空间中的内积。

## 教程 6.6 支持向量分类

在本教程中，我们使用支持向量方法对鸢尾花进行分类。

```python
import pandas as pd
import seaborn as sb
from sklearn.svm import SVC  # SVM 模型导入
from sklearn.metrics import classification_report, confusion_matrix

d = sb.load_dataset('iris')

d.info()

X = d[['sepal_length', 'sepal_width', 'petal_length', 'petal_width']]
y = d.species

model = SVC(kernel = 'rbf')
model.fit(X, y)

model.classes_      # ['setosa', 'versicolor', 'virginica']
model.intercept_.round(3) # [0.126, -0.064, -0.107]
```

```
confusion_matrix(y, model.predict(X))
array([[50,  0,  0],
       [ 0, 48,  2],
       [ 0,  2, 48]])

print(classification_report(y, model.predict(X)))
              precision    recall  f1-score   support

      setosa       1.00      1.00      1.00        50
  versicolor       0.96      0.96      0.96        50
   virginica       0.96      0.96      0.96        50

    accuracy                           0.97       150
```

## 6.7 其他分类方法

本节将探讨其他流行的分类方法，如贝叶斯分类、贝叶斯信念网络、基于规则的分类、K近邻（KNN）、反向传播和遗传算法。

## 朴素贝叶斯分类

贝叶斯分类器在性能上与决策树和基于规则的分类相当。有许多基于贝叶斯定理建模的分类器。这些分类器预测类别成员概率。给定训练数据 X，假设 H 的后验概率 P(H|X) 遵循贝叶斯定理（Han et al. 2014）

其中
P(H|E) = P(E|H)P(H)/P(E)
P(H) 是先验概率，即获得证据之前的概率，
P(H|E) 是后验概率，即获得证据之后的概率。

贝叶斯分类器假设一个特征对分类的影响独立于其他特征，这有助于简化计算。这种假设被称为类条件独立性，从而产生了“朴素”贝叶斯分类方法。

## 贝叶斯信念网络

如前所述，贝叶斯分类器假设特征之间是独立的。特征的多重共线性是多元分析中的一个主要挑战。贝叶斯信念网络不假设类条件独立性。贝叶斯信念网络是概率图模型，表示特征子集之间的依赖关系，并基于联合条件概率分布进行建模。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_222_0.png)

信念网络有两个组成部分——一个有向无环图（见图 6.7）和一组条件概率表。每个节点代表一个特征（一个随机变量）——离散或连续值。边建立了特征之间的关系。

## 基于规则的分类

如果决策树中间节点的条件被写成 {if ... then ... else} 规则，则称为基于规则的分类。从根到每个叶节点的路径都会创建一条规则。规则必须是互斥且完备的。图 6.5b 给出了鸢尾花基于规则分类的一个例子。对规则进行排序的一种简单方法是根据误分类率的降序排列。叶节点保存预测的数据（理想情况下属于一个类别）。规则根据覆盖度和准确率进行评估：

- 覆盖度：规则覆盖的元组数/样本大小。
- 准确率：规则正确分类的元组数/覆盖度。

## KNN（K近邻）

KNN 维护一组由 n 个特征或维度描述的训练数据对象。给定一个未知对象，分类器在训练数据集中搜索 K 个最近的对象。接近度可以使用距离度量来衡量，例如欧几里得距离。在检查了最近邻的类别标签后，频率最高的标签将被分配给新对象。最初，选择一小部分数据对象；所有其他数据对象都根据上述过程进行分类。特征变量可以进行缩放以加快过程。

在训练期间，KNN 存储完整的数据集。计算（用于分类测试对象）被推迟到测试时间。因此，KNN 被称为惰性学习器。

KNN 算法也可以利用回归方法。在这种方法中，KNN 识别 K 个最近邻，并根据这些邻居目标值的平均值（或加权平均值）预测新数据点的数值（类别标签）。

## 反向传播（神经网络）

神经网络由多层神经元组成。神经元接受多个输入，并使用激活函数生成一个输出。两个神经元之间的连接有一个关联的权重。神经网络通过调整权重来优化其正确预测类别标签的能力。反向传播是最流行的神经网络学习算法。详细描述请参见第 12 章“人工智能”。

## 遗传算法

遗传算法受自然进化原理启发，为问题解决和优化提供了一种强大的方法。在遗传学习中，过程从创建初始种群开始。这个种群由随机生成的规则组成，表示为从 {0000 到 1111} 的位模式。这种二进制编码扩展到特征和类别，为系统地表示各种元素创建了一个框架。

遗传算法的本质在于它们通过应用遗传算子（特别是交叉和变异）来创建后代的能力。在交叉过程中，交换成对规则的子字符串，形成新的规则对。这模仿了自然进化中看到的遗传重组思想。另一方面，变异操作涉及随机选择规则字符串中的位并将其反转。这为种群引入了变异性和随机性，模拟了生物体中观察到的变异过程。

遗传算法的迭代性质涉及基于现有规则生成新种群。这个过程持续进行，直到一个种群（表示为 P）进化，其中 P 中的每个规则都达到预定的适应度阈值。适应度阈值代表规则必须达到的特定标准或性能水平，才能被视为适合给定的问题或任务。

遗传算法的一个显著优势是其固有的可并行性。这意味着该算法可以有效地利用并行处理能力，提高其计算效率和速度。遗传算法应用广泛，包括分类问题和一般优化任务。在数据挖掘中，这些算法不仅用于解决问题。然而，它们也可以作为评估工具，用于评估其他算法的适应度和性能，为更广泛的算法探索和改进做出贡献。

# 数据分析实践

**糖尿病周围感觉神经病变的危险因素（Adler et al. 1997）。**
周围神经病变是一种麻木和疼痛的情况，通常发生在手和脚，由大脑和脊髓以外的神经（周围神经）损伤引起。在周围运动神经病变中，控制运动的神经受损。在周围感觉神经病变中，感觉神经受损，这些神经将触觉、温度、疼痛和其他感觉传递到大脑。见图 6.8。
这里介绍了一项关于影响糖尿病周围感觉神经病变危险因素的研究。选择了一组 288 名没有神经病变的糖尿病退伍军人进行研究。几年后，20% 的人因糖尿病周围感觉神经病变而出现足部感觉迟钝。研究中的特征变量包括 (a) 性别和种族、年龄、身高、糖尿病病程、糖化血红蛋白（葡萄糖结合血红蛋白）水平、下肢溃疡史、胼胝、水肿、酒精评分、吸烟和白蛋白水平等因素。
进行了多变量逻辑回归分析，控制了性别和种族。结果显示与年龄、身高、糖尿病病程、糖化血红蛋白水平、下肢溃疡史、胼胝和水肿有独立且显著的关联。研究结论如下：

- 血糖控制不佳会增加神经病变的风险。
- 身高和年龄会增加神经病变的风险。
- 酒精摄入可能会加重糖尿病退伍军人的神经病变。
- 可以早期识别危险因素和易感人群。
这可能为干预或治疗提供一种手段。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_224_0.png)

图 6.8 影响周围感觉神经病变的因素
```

# 总结

分类是数据挖掘中广泛使用的统计技术，用于预测类别标签。

回归模型使用连续值函数进行数值预测——例如销售额。分类模型则预测类别（离散或无序）标签——例如信用/贷款审批、欺诈检测和医疗诊断。分类器的典型性能指标包括——精确率、召回率和F1分数。

二元逻辑回归使用一组数值特征进行二分类。这可以扩展到多类分类；如果我们有c个类别，则最多需要c-1个分类器。

线性判别分析是一种在目标变量为类别型、特征为数值型时分析数据的技术。如果有c个目标类别，我们最多需要c-1个判别函数，这些函数使用特征变量，能够最好地区分目标类别。在逐步判别分析中，特征根据其区分组别的能力被逐一引入（或移除）。

决策树是由节点组成的二叉树结构。内部节点评估用于分类的逻辑条件。叶节点包含实际数据。对于大型数据集，穷举树构建或树遍历在计算上是不可行的，会导致过拟合。这需要在树构建过程中或之后进行树剪枝。在实践中，我们经常遇到具有众多特征变量的数据，需要识别、排序并选择关键变量。信息增益和基尼指数是选择最佳特征的常用度量。决策树可能生长出过多分支。这可能是由噪声或异常值等原因造成的。这种过拟合会导致对未见样本的预测准确性降低。有两种方法可以避免过拟合。在预剪枝中，如果拟合优度低于阈值，我们提前停止分支构建。在后剪枝中，我们从“完全生长”的树中移除分支。

支持向量机利用非线性映射将原始训练数据提升到更高维空间。当映射到足够高的维度时，就有可能使用超平面一致地分离两类数据。SVM通过支持向量和间隔来识别超平面，从而实现这一点。支持向量是接触决策边界的数据点，在确定最优分离中起着关键作用，这些支持向量定义了间隔。在SVM中负责转换数据的函数称为核函数，包括多项式、径向基函数（RBF）、Sigmoid等多种类型。值得注意的是，非线性SVM中使用的决策超平面与流行的神经网络分类器中使用的超平面一致。

贝叶斯分类器预测类别成员概率。贝叶斯分类器假设一个特征对分类的影响独立于其他特征，这有助于简化计算。这个假设被称为类条件独立性，由此产生了“朴素”贝叶斯分类方法。特征的多重共线性是多元分析中的一个主要挑战。

贝叶斯信念网络是概率图模型，表示特征子集之间的依赖关系，并基于联合条件概率分布建模。如果决策树中间节点的条件写成{如果…那么…否则}规则，则称为基于规则的分类。从根到每个叶节点的路径创建一条规则。规则必须是互斥且完备的。最近邻分类器维护一组由n个特征或维度描述的训练数据点。给定一个未知元组，K近邻分类器搜索K个最近的训练数据点。接近度使用距离度量（如欧几里得距离）来衡量。神经网络通过调整权重来学习，以优化其正确预测类别标签的能力。反向传播是最流行的神经网络算法。遗传算法易于并行化。它们在分类和各种优化问题中有应用。它们可用于评估其他算法的适应度。

# 问题

### 理解

- 1. 比较并对比分类与回归。
- 2. 列举分类的一些实际应用。
- 3. 列举一些为提高预测准确性而采取的方法。
- 4. 阐述并解释logit函数与sigmoid函数之间的关系。
- 5. 简要说明使用逻辑回归开发多类分类技术的方法。
- 6. 阐述并解释线性判别分析模型。
- 7. 简要说明线性判别分析中的特征选择。
- 8. 定义信息增益、熵和基尼指数。
- 9. 简要说明过拟合与树剪枝。
- 10. 定义支持向量和核。
- 11. 简要说明支持向量机。
- 12. 讨论模型性能的各种度量指标。
- 13. 阐述并解释二元逻辑回归。
- 14. 简要说明决策树构建过程。
- 15. 解释决策树如何用于特征选择。

## 分析

- 16. 解释在分类性能测量中精确率的概念。它与假阳性和真阳性有何关系？
- 17. 在二元逻辑回归中，sigmoid函数（logit的逆函数）在将特征和系数的线性组合映射到类别概率方面起什么作用？它如何影响决策边界？
- 18. 比较并对比线性判别分析与线性回归。
- 19. 解释LDA中判别函数的概念。这些函数如何用于区分不同的目标类别？
- 20. 描述决策树的基本结构。节点、叶节点和内部节点在决策中如何使用？
- 21. 在决策树的背景下，什么是过拟合，为什么它是一个问题？如何使用预剪枝和后剪枝来避免过拟合？
- 22. 以下主题未在本书中涵盖，但我们鼓励你探索：SVM如何使用核函数将数据转换到更高维度？解释支持向量和间隔在寻找最优超平面中的作用。
- 23. 比较并对比朴素贝叶斯分类方法与决策树和基于规则的分类。朴素贝叶斯的关键假设是什么？
- 24. 特征选择的概念如何与分类准确性相关？解释信息增益和基尼指数作为特征选择的方法。
- 25. 选择一个数据分离无法线性实现的分类问题。描述如何应用SVM，特别是使用RBF核，来解决这个问题。

## 练习

本节的问题基于可以从Seaborn库访问的钻石数据集。钻石数据集包含决定钻石价格的特征。我们将价格分为三类——0、1和2——分别对应低、中、高。基于数值特征开发一个分类器，将对象分类到上述价格类别之一。应用教程中展示的各种方法。数据预处理步骤如下所示。练习列在之后。

## 钻石数据集预处理

```python
import seaborn as sb
d = sb.load_dataset('diamonds')
d = d.dropna()
d.info()
```

基于价格创建一个分类变量pCat，值为0,1,2

```python
import numpy as np
import pandas as pd
d['pCat'] = np.zeros(d.shape[0])
for i in d.index:
    if d.loc[i, 'price'] < 2000: d.loc[i, 'pCat'] = 0
    elif d.loc[i, 'price'] < 8000: d.loc[i, 'pCat'] = 1
    else: d.loc[i, 'pCat'] = 2
```

创建由预测变量组成的 DataFrame X
X = d[['carat', 'depth', 'table', 'x', 'y', 'z']]
创建用于类别标签的 DataFrame y（pCat =0,1,2）
y = d.pCat

## 练习 6.1：钻石分类

使用多种分类方法，根据给定特征预测钻石价格类别，例如

- (a) 二元逻辑回归。
- (b) 多类逻辑回归。
- (c) 线性判别分析。
- (d) 决策树。
- (e) 支持向量机。

## 练习 6.2：比较模型性能

比较上述模型的性能并解释结果。

## 练习 6.3 决策树分类

图 6.9 展示了鸢尾花的决策树分类。请解释基于基尼指数的特征选择。构建基于规则的分类（if–then-else 规则）。结合该图讨论偏差-方差权衡。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_228_0.png)

图 6.9 用于维吉尼亚鸢尾花和变色鸢尾花二分类的决策树

## 练习 6.4 分类模型性能

在对 150 朵鸢尾花进行分类时，获得了以下结果。请解释结果及其背后的计算。

```
a) 类别：setosa, versicolor, virginica

混淆矩阵

array([[50,  0,  0],
       [ 0, 45,  5],
       [ 0,  1, 49]])

b) 分类报告

              precision    recall  f1-score   support

      setosa       1.00      1.00      1.00        50
  versicolor       0.98      0.90      0.94        50
   virginica       0.91      0.98      0.94        50

    accuracy                           0.96       150
   macro avg       0.96      0.96      0.96       150
weighted avg       0.96      0.96      0.96       150
```

# 参考文献

Adler AI, Boyko EJ, Ahroni JH, Stensel VX, Forsberg RC, Smith DG (1997) Risk factors for diabetic peripheral sensory neuropathy: results of the seattle prospective diabetic foot study. Diabet Care
Deisenroth MP, FAA, OCS (2020) Mathematics for machine learning. Cambridge University Press. https://mml-book.github.io
Géron A (2019) Hands-on machine learning with scikit-Learn, keras, and tensor flow (2019, O’reilly). In: Hands-on machine learning with R
Han J, Kamber M, Pei J (2014) Data mining. Concepts and techniques, 3rd edn. (The Morgan Kaufmann series in data management systems). In: Proceedings 2013 international conference on machine intelligence research and advancement, ICMIRA 2013
Malhotra NK (2020) Marketing research an applied prientation, 7th edn. Pearson Education

# 第 7 章
## 因子分析

![](img/91137c9ca9c22076d6a8198bb3ca97fa_230_0.png)

## 学习目标

- 理解因子分析的基本原理。
- 探究特征值分析在因子提取中的应用。
- 解释主成分分析。
- 讨论因子分析过程中使用的常用术语。
- 讨论测量和数据收集的关键方面。
- 描述因子分析中进行的基本数据验证。
- 描述因子分析计算过程所涉及的步骤。
- 确定因子分析中产生的因子数量。
- 阐释验证性因子分析。
- 演示使用 Python 进行因子分析。

## 概述

在商业和工业实践中，我们可能会遇到一个现象或问题的众多测量特征。我们可能需要从中推导出一组更小的、定义该现象的有价值因子。因子分析是一个广义术语，包含一组主要用于数据缩减和汇总的技术。
本章解释了因子分析的理论背景，并介绍了两种方法——主成分分析（PCA）和公共因子分析（CFA）。随后讨论了特征值分析和主成分提取。介绍了与因子分析相关的通用概念，如量表设计、效度和旋转。之后，详细描述了因子分析的计算过程。这包括移除无关变量的迭代过程、确定所需因子数量的标准以及因子的命名/概念化。本节描述了使用结构方程模型进行验证性因子分析。随后，基于一个 IT 项目绩效的案例研究，提供了使用 Python 进行因子分析的详细教程。

**补充信息** 在线版本包含补充材料，可访问 [https://doi.org/10.1007/978-981-99-0353-5_7](https://doi.org/10.1007/978-981-99-0353-5_7)。

## 定义

巴特利特球形检验：检查变量之间是否存在足够的相关性以将其分组为因子。巴特利特检验统计量必须显著（p值<=0.05）。
共同度：这是一个变量与所有其他变量共享的方差量。
验证性因子分析（CFA）：CFA 仅考虑共同方差。这通常在主成分分析之后进行，即在我们对变量及其相关性有了一些了解之后。
克朗巴赫阿尔法：该统计量是衡量内部一致性信度的良好指标。其值预期应高于 0.6。
特征值：这代表每个因子解释的总方差。值为 1 表示该因子可以解释 1 个变量的方差，依此类推。
因子分析：因子分析是一个广义术语，包含一组主要用于数据缩减和汇总的技术。
因子载荷矩阵：该矩阵包含所有变量在所有提取因子上的因子载荷。
因子载荷：这些是变量与因子之间的简单相关性。
凯泽-梅耶-奥尔金（KMO）：一种衡量抽样充分性的指标，表示变量中潜在因子可能引起的方差比例。
正交旋转：正交旋转从因子载荷矩阵生成一组不相关的因子。这包括方差最大法、等量最大法或四次方最大法等方法。
主成分分析：主成分分析是一种流行的数据汇总和缩减技术。PCA 是一种探索性数据分析方法，考虑总方差。PCA 将一组测量特征缩减为几个概念性/潜在因子。
结构方程模型（SEM）：这种多变量统计方法使用验证性因子分析方法来分析结构理论。SEM 可以在单个模型中容纳多个相互关联的依赖关系。
方差：考虑一组特征时，有三种类型的方差。特定方差是与特定变量相关的方差。共同方差是与所有其他变量共享的方差。误差方差是由于某些数据收集错误或随机误差导致的未解释方差。方差最大旋转：这种正交旋转方法通常导致因子具有由较少变量产生的高因子载荷。同时，这些变量预期对其他变量具有低因子载荷。这增强了因子的可解释性。

## 7.1 因子分析——介绍与概述

我们经常遇到特征维度很高的情况。从这众多的特征中，辨别出真正影响所研究问题的重要特征可能具有挑战性。此外，这些特征之间存在的相关性可能导致估计膨胀。因此，总结和减少特征数量以构建一个有意义且计算高效的模型变得至关重要。

### 7.1.1 因子分析

因子分析是一个广义术语，包含一组主要用于数据缩减和汇总的技术。在这种方法中，我们检查一组观测变量之间的相互关系，并试图用少数称为构念或因子的概念来解释它们的方差。每个因子包含一组高度相关的变量，同时预期这些变量与其他因子所属的变量表现出最小的相关性。由于这些变量被映射到一组更小的因子中，数据量得以减少。

假设有‘k’个变量 {X₁ ... Xₖ}，它们映射到‘n’个潜在因子 {F₁ ... Fₙ}（其中 n<k）。以下方程表示变量与因子 Fᵢ 的关系：

```
Fᵢ = Wᵢ₁X₁ + Wᵢ₂X₂ + ... + WᵢₖXₖ
```

其中：
Fᵢ 是第 i 个因子的估计值。
Wᵢⱼ 是变量 Xⱼ 在因子 Fᵢ 上的载荷。

一个变量的总方差可以用以下方式表示（Sundararajan 等人，2019）：

- (a) 特定方差——与特定变量相关的方差。
- (b) 共同方差——与所有其他变量共享的方差。
- (c) 误差方差——由于某些数据收集错误或随机误差导致的未解释方差。

因子分析有多种方法，例如主成分分析（PCA）和共同因子分析（CFA）。PCA是一种探索性数据分析方法，它考虑总方差。当先验知识表明特定方差和误差方差可能只占总方差的较小部分，且研究者的主要目标是数据降维时，可以使用PCA。PCA是因子分析中最常用的技术。CFA是一种验证性因子分析方法，它只考虑共同方差。

## 7.1.2 PCA——理论基础

主成分分析（PCA）是一种降维技术，常用于数据分析和机器学习。它是一种数学方法，旨在将数据集转换到一个维度更少的新坐标系中，以尽可能多地捕捉数据中的方差。换句话说，PCA在降维的同时，尽可能保留所选主成分中的信息。PCA使用的主要方法是特征值分析。让我们看看其数学基础和相应的计算机算法。

### 使用特征值分析的PCA数学基础

考虑一个大小为 n × n 的矩阵 A。那么存在一个非零向量‘v’，使得，
$$Av = \lambda v, \text{ 其中 } \lambda \text{ 是 A 的一个特征值}$$
考虑一个单位矩阵 I。单位矩阵的对角线元素为1，所有其他元素为零。上述方程可以改写为，
$$Av = \lambda Iv$$
这意味着，$Av - \lambda Iv = 0$
或
$$(A - \lambda I)v = 0$$
上述方程可以使用以下方法求解（Strang 2022）。计算 $(A - \lambda I)$ 的行列式。结果将是 $\lambda$ 的一个 n 次多项式（因为 A 是一个 n × n 矩阵）。将行列式（det）设为零并求根。这 n 个根就是 A 的‘n’个特征值。
$$\text{det} (A - \lambda I)v = 0$$
对于每个特征值 $\lambda$，求解 $(A - \lambda I)v = 0$，以找到对应的特征向量 v。
这些特征向量代表因子载荷，它们传达了每个观测变量与潜在因子之间关系的强度。因子载荷可以是正的或负的，代表关系的方向。

### 使用特征值分析的PCA算法

使用特征值和特征向量执行PCA的步骤如下所示：

1.  标准化数据：此步骤确保具有不同单位和尺度的变量不会对结果产生不成比例的影响。数据标准化在第2.8.2节中讨论。例如，考虑z分数标准化。一个观测值 x_i 可以转换为z分数，如下所示：

    z_i = (x_i - x_mean)/sd，其中 sd 是样本的标准差

2.  计算协方差矩阵：协方差矩阵总结了数据集中变量之间的关系。它是一个方阵，其中对角线元素代表各个变量的方差，非对角线元素代表变量对之间的协方差。

3.  计算特征值和特征向量：在这里，我们将数据转换到不同的坐标系。特征值代表每个主成分轴所解释的方差，而特征向量是该成分轴的方向。

4.  对特征值排序：将特征值按降序排列。我们的目标是保留具有最高特征值的主成分。（相应的主成分捕捉了数据中的大部分方差。）

5.  选择主成分：决定我们需要多少个主成分来进行降维。通常，这是基于解释方差（稍后讨论）。

6.  创建投影矩阵：由所选特征向量（对应于所选主成分）组成一个矩阵。

7.  投影数据：将标准化数据乘以投影矩阵，以获得降维空间中的转换数据。

## 7.1.3 案例研究

让我们考虑第5.4节中讨论的案例研究。示例。进行了一项研究，以探索影响软件项目绩效的变量（Sundararajan 2021）。在本练习中，我们考虑11个在1-7量表上测量的变量，以及一个额外的变量‘project_type’，其值为{0,1,2}。请注意，分析中不考虑‘case number’。结果变量，项目绩效（project_perf），是根据与预估工作量的偏差来衡量的。数据收集自100个软件项目。11个变量的频率分布如图5.3所示。

## 教程 7.1 因子分析案例研究 - 基础

本教程中的代码严格遵循使用特征值分析的PCA算法中的六个步骤。具有12个特征变量的训练数据被降维到2个因子！

参考：第1.3节获取数据集或 {{Sundararajan, 2023}}

```python
import pandas as pd
import seaborn as sb
import numpy as np
import matplotlib.pyplot as plt

d=pd.read_csv('itprojects.csv')

d.columns
# 'project_perf' 是结果变量；将其删除。同时删除 'Case_No'

X=d[['change_mgmt', 'project_plan', 'tech_mentoring', 'pm_tools',
     'dev_process', 'system_arch', 'design_think', 'team_skills',
     'core_team', 'prior_exp', 'rewards_recog', 'project_type']]
```

绘制变量的频率分布图

```python
plt.title("影响软件项目绩效的特征")
sb.kdeplot(data=X)
```

参见图7.1：使用因子分析进行变量降维

```python
training_data = X.copy()
training_data.columns
['change_mgmt', 'project_plan', 'tech_mentoring', 'pm_tools',
 'dev_process', 'system_arch', 'design_think', 'team_skills',
 'core_team', 'prior_exp', 'rewards_recog', 'project_type']
```

1.  数据已经是标准化的。所有特征都在1-7的量表上。
2.  计算协方差矩阵：12个特征：12x12矩阵

```python
covariance_matrix = np.cov(training_data, rowvar=False)
print("协方差矩阵:", np.round(covariance_matrix,1))
```

协方差矩阵:
[[ 0.9  0.5 -0.1 -0.1  0.1  0.1  0.2  0.2  0.1  0.1  0.1  0.2]
 [ 0.5  0.9 -0.2 -0.1  0.1  0.1  0.1  0.2 -0.   0.1  0.2  0.2]
 [-0.1 -0.2  0.7  0.2 -0.2 -0.2 -0.2 -0.1 -0.1 -0.2 -0.3  0.2]
 [-0.1 -0.1  0.2  0.5 -0.1 -0.2 -0.1 -0.1 -0.1 -0.2 -0.2  0.2]
 [ 0.1  0.1 -0.2 -0.1  0.5  0.3  0.3  0.1  0.1  0.2  0.2 -0.2]
 [ 0.1  0.1 -0.2 -0.2  0.3  0.5  0.3  0.2  0.2  0.1  0.3 -0.2]
 [ 0.2  0.1 -0.2 -0.1  0.3  0.3  0.5  0.1  0.2  0.2  0.2 -0.2]
 [ 0.2  0.2 -0.1 -0.1  0.1  0.2  0.1  0.6  0.2  0.2  0.3 -0.1]
 [ 0.1 -0.  -0.1 -0.1  0.1  0.2  0.2  0.2  0.5  0.2  0.3 -0.2]
 [ 0.1  0.1 -0.2 -0.2  0.2  0.1  0.2  0.2  0.2  0.4  0.2 -0.2]
 [ 0.1  0.2 -0.3 -0.2  0.2  0.3  0.2  0.3  0.3  0.2  0.9 -0.3]
 [ 0.2  0.2  0.2  0.2 -0.2 -0.2 -0.2 -0.1 -0.2 -0.2 -0.3  0.5]]

3.  计算特征值和特征向量

```python
eigenvalues, eigenvectors = np.linalg.eig(covariance_matrix)
print("特征值:", np.round(eigenvalues,2))
```

特征值:
[2.47 1.36 0.66 0.11 0.16 0.19 0.23 0.28 0.51 0.38 0.42 0.47]

4.  对特征值排序：这些值已经是排序好的

5.  选择主成分：

    如果特征值 = n，则相应的主成分可以代表由 n 个变量引起的变异。选择特征值 > 1 的成分

```python
selected_eigenvalues = eigenvalues[:2]
print("所选主成分的特征值:",
np.round(selected_eigenvalues,2))
```

所选主成分的特征值: [2.47 1.36]

显示与所选主成分对应的特征向量

```python
selected_eigenvectors = eigenvectors[:2, :]
print("所选主成分的特征向量:",
np.round(selected_eigenvectors,2))
```

[-0.26 -0.62 -0.23 -0.1  -0.23  0.13  0.15 -0.12 -0.38 -0.45 -0.2   0.02]
[-0.25 -0.59  0.22  0.12 -0.16  0.16 -0.18  0.13  0.36  0.42  0.26 -0.23]]

查看原始数据

```python
print("12维的原始数据:", training_data)
```

6.  创建投影矩阵

    将数据投影到所选的主成分轴上

```python
projected_data = np.dot(training_data, selected_eigenvectors.T)
print("投影到2个主成分的数据:", np.round(projected_data,2))
```

投影到2个主成分的数据:
[[ 1.68   1.39]
 [-11.12  0.09]
 [-10.72  1.43]
 [-10.19  0.98]
 [ -9.67  2.18]
   ...     ...
 [-10.42  1.2 ]
 [-10.41  1.43]
 [ -9.5   1.41]
 [-11.96  0.96]
 [-10.81  1.54]]

表7.1显示了从12个特征到2个因子的数据降维

## 7.1 因子分析中提取的因子/特征值

| 训练数据 | | | | | | | | | | | | 投影数据 | |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 5 | 5 | 2 | 1 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 1 | 1.68 | 1.39 |
| 6 | 6 | 1 | 2 | 6 | 6 | 6 | 6 | 5 | 5 | 5 | 1 | -11.12 | 0.09 |
| 5 | 5 | 2 | 2 | 5 | 5 | 5 | 6 | 6 | 5 | 4 | 1 | -10.72 | 1.43 |
| 5 | 5 | 1 | 2 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 1 | -10.19 | 0.98 |
| 2 | 5 | 2 | 2 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 0 | -9.67 | 2.18 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 5 | 5 | 2 | 2 | 5 | 5 | 5 | 5 | 5 | 5 | 5 | 1 | -10.42 | 1.2 |
| 5 | 5 | 2 | 3 | 4 | 5 | 4 | 5 | 5 | 5 | 5 | 2 | -10.41 | 1.43 |
| 5 | 4 | 3 | 2 | 4 | 4 | 4 | 4 | 5 | 4 | 5 | 2 | -9.5 | 1.41 |
| 6 | 6 | 2 | 2 | 5 | 5 | 6 | 5 | 6 | 6 | 5 | 1 | -11.96 | 0.96 |
| 5 | 5 | 1 | 3 | 6 | 6 | 6 | 5 | 6 | 5 | 6 | 1 | -10.81 | 1.54 |

## 7.2 与因子分析相关的重要概念

在此，我们将讨论与因子分析相关的重要概念。

### 7.2.1 测量工具

要成功运用因子分析技术，工具设计（变量及其测量）需要进行审慎考量（Malhotra 2020）。工具必须设计良好，以确保所测量现象的清晰性和全面性。以下提供了一份检查清单。

1.  明确因子分析的目标。
2.  确定要测量的变量。这应基于以往的研究、理论以及研究者的判断。仅纳入与所探讨概念相关的变量。
3.  使用适当的量表（例如，等距量表或比率量表）测量变量。
4.  选择适当的样本量以反映总体。作为粗略指导，观测值数量应至少是变量数量的五倍。
5.  排除具有缺失值的变量实例。否则，如果研究者确信数据插补能将所考虑变量的特性保持在可接受水平，则应尝试插补缺失值。

### 7.2.2 数据验证

在统计数据分析中，效度和信度必须作为结果分析的第一步进行检查。收集的数据必须具有代表性且质量足够。以下标准适用于因子分析（Malhotra 2020）。

-   **巴特利特球形度检验**：变量之间存在足够的相关性，使其能够分组为因子。巴特利特检验统计量必须显著（p值 <= 0.05）。（注意：此检验的原假设是变量之间不存在显著相关性。当p <= 假定的显著性水平（例如0.05）时，该假设被拒绝。）
-   **凯撒-梅耶-奥尔金（KMO）抽样适切性度量**表明了潜在因子可能引起的变量方差比例。高值（0.6–0.9）通常表明因子分析可能对数据有帮助。
-   **克隆巴赫阿尔法（α）统计量**是衡量内部一致性信度的良好指标——其值需要高于0.6。检查所有变量整体的克隆巴赫阿尔法，然后分别检查每个因子的克隆巴赫阿尔法。

### 7.2.3 与因子分析相关的常用术语

**因子载荷**代表变量与因子（主成分）之间的直接相关性。在因子矩阵中，你可以找到所有变量在所有提取因子上的因子载荷。**共同度**表示一个变量与其他变量共享的方差程度，由推导出的因子指示。另一方面，**特征值**表示每个因子解释的总体方差。其值预期为1或更大。值为1表示该因子可以解释1个变量的方差。

### 7.2.4 旋转

在主成分分析中，已提出多种程序用于因子提取和确定因子数量（Hair et al. 2010）。因子载荷矩阵（见表7.4）表示因子与变量之间的相关性。较大的值表示变量与因子之间的关系更密切。理想情况下，每个变量应与单个因子表现出最大相关性（1.0），而与所有其他因子表现出最小相关性（0.0）。然而，实际情况很少符合这一理想状态，导致解释上的挑战。为了解决这个问题，需要对因子矩阵进行旋转——这是一个旨在简化结构并提高可解释性的过程。需要注意的是，这种旋转并不会提高主成分解释的总体方差；其目标是呈现变量之间关系更易理解且有意义的描述。

如果我们的目标是生成不相关的因子，我们使用**正交旋转**。如果坐标轴保持直角，则该旋转称为正交旋转。这包括方差最大法（Varimax）、等量最大法（Equimax）或四次方最大法（Quartimax）等方法。

正交旋转的常用方法是**方差最大法**。该方法通常导致因子具有较少变量的高因子载荷。同时，这些变量在其他变量上的因子载荷预期较低。这增强了因子的可解释性。第一个因子提供了数据中线性关系的最佳总结。第二个因子与第一个因子正交，是从第一个因子解释后剩余的方差中推导出来的。此过程重复进行，以提取最优数量的因子。

还有许多其他旋转方法。当坐标轴不保持直角且因子相关时，该旋转称为**斜交旋转**。有时，允许因子之间相关可以简化因子模式矩阵。当总体中的因子可能高度相关时，应使用斜交旋转。

要理解用于变量缩减的正交旋转，请参见图7.2，该图显示了二维（X轴和Y轴）中的数据分布。如果我们需要仅用一个维度来表征数据方差，我们会选择哪一个？X轴？Y轴？从图7.2可以直观地看出，对角线“橙色”轴比单独的X轴或Y轴更能代表数据变异。这是轴旋转应用的一个例子。假设我们有多个维度（超空间），我们将选择新坐标系中解释最大数据变异的主成分。然后，我们将寻找第二个维度（第二主成分）来进一步表征数据中的方差。选择代表大部分数据方差的“橙色”对角线作为第一主成分后，我们现在将画一条正交线，如“蓝色”对角线所示，以补充表征。蓝线是正交旋转中的第二主成分。重复上述过程，直到我们捕获相当大比例的数据方差（使用相对较少的因子数量）。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_239_0.png)

![](img/91137c9ca9c22076d6a8198bb3ca97fa_240_0.png)

### 7.2.5 因子分析的步骤

1.  执行因子分析。
2.  检查因子分析结果，并通过一次移除一个载荷较低或交叉载荷的变量来迭代地重新指定结构。
3.  变量与因子的相关性称为因子载荷。载荷绝对值小于|0.4|的变量可以被移除。相关系数r=0.4意味着解释方差r²=0.16或16%。注意，如果研究者基于理论考虑或先前经验认为有必要，可以选择保留载荷小于|0.4|的变量。检查载荷的绝对值，忽略符号。
4.  如果一个变量在多个因子上具有高载荷，则称为**交叉载荷**。如果交叉载荷之间的差异小于阈值（例如0.2），则移除该变量。
5.  重复步骤1-3，直到满足因子选择标准。
6.  从因子分析中提取的因子可以根据在其上载荷较高的变量进行解释和命名。查看因子载荷矩阵，识别出对某个因子载荷较高的变量。

### 7.2.6 如何确定因子数量

因子分析中提取的因子数量与变量数量相同。第一个因子解释数据中的最大方差，其次是第二个，依此类推。因子分析的理念是减少变量数量。因此，研究者面临的问题是选择多少个因子。下面讨论因子选择的方法。

## 7.3 项目绩效案例研究

本节是第7.2.2节所述案例研究的延续。本节末尾提供了一组教程，以演示与变量缩减的主成分分析相关的详细步骤。此处提供了详细分析的摘要。

### 7.3.1 因子分析流程

与教程7.1中的12个变量不同，我们这里从11个变量开始（我们删除了`project_type`）。我们使用了一个用于因子分析的软件包。它包含几个模块，帮助我们进行详细的因子分析。经过初步数据分析，选择了9个变量进行因子分析——`team_skills`、`core_team`、`prior_exp`、`rewards_recog`、`dev_process`、`system_arch`、`design_think`、`change_mgmt`和`project_plan`。在主成分分析过程中，出现了三个特征值>=1的因子（主成分）。（参见教程7.3.3–7.3.5）（表7.2）。

**表7.2** 因子分析中出现的因子/特征值

| 因子1 | 因子2 | 因子3 | 因子4 | 因子5 | 因子6 | 因子7 | 因子8 | 因子9 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 3.52 | 1.39 | 1.18 | 0.70 | 0.64 | 0.53 | 0.41 | 0.37 | 0.25 |

**表7.3** 3因子解的因子载荷矩阵

| 变量 ($X_i$) | $F_1$ | $F_2$ | $F_3$ | 因子（主成分） |
| :--- | :---: | :---: | :---: | :--- |
| team_skills | 0.57 | 0.16 | 0.25 | F1（团队） |
| core_team | 0.69 | 0.2 | −0.04 | |
| prior_exp | 0.76 | 0.23 | 0.09 | |
| rewards_recog | 0.5 | 0.24 | 0.14 | |
| dev_process | 0.24 | 0.64 | 0.07 | F2（开发流程） |
| system_arch | 0.26 | 0.77 | 0.12 | |
| design_think | 0.22 | 0.77 | 0.11 | |
| change_mgmt | 0.11 | 0.15 | 0.54 | F3（管理流程） |
| project_plan | 0.08 | 0.02 | 0.92 | |

特征向量代表因子载荷，它表示每个观测变量与潜在因子之间关系的强度。因子载荷可以是正数或负数，代表关系的方向。正如我们之前讨论的，因子是变量的线性组合，可以表示为

$F_i = W_{i1}X_1 + W_{i2}X_2 + ... + W_{ik}X_k$（参见公式7.1）

因子可以根据对某个因子载荷较高的变量来命名。表7.3显示，变量`prior_exp`、`core_team`、`team_skills`和`rewards_recog`构成了因子F1，可以命名为“团队”因子。变量`system_arch`和`dev_process`构成了因子F2，可以命名为“开发流程”因子。变量`project_plan`和`change_mgmt`构成了因子F3，可以命名为“管理流程”因子。

### 7.3.2 数据转换

如第7.2.1节算法中所述，最后两个步骤是：(a) 创建所选特征向量（对应于所选主成分）的投影矩阵，以及 (b) 将输入数据乘以投影矩阵，以获得降维空间中的转换数据。这种转换可以通过输入数据与投影矩阵的点积来实现，如教程7.1末尾所示。另一种方法在教程7.3.7中展示。每个100个观测值将从9个变量转换为3个因子：-

图7.4 使用因子分析进行变量缩减

```
因子1（团队） =
    0.57 × team_skills + 0.69 × core_team + 0.76 × prior_exp +
    0.5 × rewards_recog + 0.24 × dev_process + 0.26 × system_arch +
    0.22 × design_think + 0.11 × change_mgmt + 0.08 × project_plan

因子2（开发） =
    0.16 × team_skills + 0.20 × core_team + 0.23 × prior_exp +
    0.24 × rewards_recog + 0.64 × dev_process + 0.77 × system_arch +
    0.77 × design_think + 0.15 × change_mgmt + 0.02 × project_plan

因子3（管理） =
    0.25 × team_skills - 0.04 × core_team + 0.09 × prior_exp +
    0.14 × rewards_recog + 0.07 × dev_process + 0.12 × system_arch +
    0.11 × design_think + 0.54 × change_mgmt + 0.92 × project_plan
```

图7.4以图形方式描绘了3因子解。

### 7.3.3 案例研究——结论

因子分析案例研究的总结如图7.5所示。请注意，最初有11个变量，但在初步数据验证后我们丢弃了两个。从9个变量的因子分析中，得出了一个三因子解。模型解释的总方差为54%。这不是一个好模型，因为其解释力仅略高于50%。

表7.4 因子分析后的数据快照

| 行 | CM | PP | DP | SA | DT | TS | CT | PE | RR | 另外3个变量 |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5.00 | 5.00 | 5.00 | 5.00 | 5.00 | 5.00 | 5.00 | 5.00 | 5.00 | - |
| 2 | 6.00 | 6.00 | 6.00 | 6.00 | 6.00 | 6.00 | 5.00 | 5.00 | 5.00 | - |

变量到因子转换后的缩减数据（2行 x 3列）

| 行 | 因子2（管理） | 因子1（开发） | 因子3（团队） | - |
|---|---|---|---|---|
| 1 | 0.26 | -0.05 | 0.09 | - |
| 2 | 1.40 | 1.35 | 0.05 | - |

让我们看看变量到因子转换前后的数据。由于空间考虑，我们使用变量名的缩写——`team_skills` (ts), `core_team` (ct), `prior_exp` (pe), `rewards_recog` (rr), `dev_process` (dp), `system_arch` (sa), `design_think` (dt), `change_mgmt` (cm), 和 `project_plan` (pp)。表7.4显示了前两个观测值从9个变量到3个因子的转换。

## 教程7.3 因子分析案例研究 - 详细

这是教程7.1的延续。与该教程中的12个变量不同，我们这里考虑11个变量。我们使用了一个用于因子分析的软件包。它包含几个模块，帮助我们进行详细的因子分析。

### 教程7.3.1 环境设置

```
import pandas as pd
import seaborn as sb
import numpy as np
import matplotlib.pyplot as plt
```

关于数据描述，请参考教程7.1或{(Sundararajan, 2023)}
注意：- 如果数据有缺失值，必须将其删除/插补

```
d=pd.read_csv('itprojects.csv')
d.columns
```

丢弃'Case_No'、'project_type'、'project_perf'。选择其余11个特征

```
X = d[['change_mgmt', 'project_plan', 'tech_mentoring',
       'pm_tools', 'dev_process', 'system_arch', 'design_think',
       'team_skills', 'core_team', 'prior_exp', 'rewards_recog']]
```

12个变量的频率分布如图5-3所示。请注意，变量`tech_mentoring`和`pm_tools`的分布与其他变量不同。这些变量在因子分析过程中被丢弃。

图7.5 表示软件项目特征的结构方程模型

### 教程7.3.2 数据验证

你可以参考：https://factor-analyzer.readthedocs.io/en/latest/

```
!pip install scipy==1.10.1
# 快速修复；安装旧版scipy库，因为factor-analyzer模块已弃用
!pip install factor-analyzer
```

导入因子分析主库

```
from factor_analyzer import FactorAnalyzer
```

导入用于数据验证的例程

```
from factor_analyzer.factor_analyzer import calculate_bartlett_sphericity
from factor_analyzer.factor_analyzer import calculate_kmo
```

巴特利特球形检验：检验相关性的存在

```
chi_square_value,p_value=calculate_bartlett_sphericity(X)
round(p_value,3) # 0.000
```

BTS的p值 < 0.05。因此，推断存在显著相关性以形成因子

Kaiser-Meyer-Olkin (KMO) 度量

```
kmo_item,kmo_model=calculate_kmo(X)
round(kmo_model,2)    # 0.77
np.round(kmo_item,2)
```

(0.6 , 0.59, 0.87, 0.86, 0.8 , 0.75, 0.79, 0.86, 0.74, 0.74, 0.87)

Kaiser-Meyer-Olkin (KMO) 抽样充分性度量统计量表示变量中可能由潜在因子引起的方差比例。通常，值> 0.6是可接受的。这里，KMO为0.66。因此，该样本适合进行因子分析

### 教程7.3.3 因子分析：迭代 - 1

执行因子分析，每次迭代移除一个低载荷或高交叉载荷的变量

```
fa = FactorAnalyzer(rotation='varimax')
fa.fit(X)
```

检查特征值

```
ev, v = fa.get_eigenvalues()
np.round(ev,2)
```

[3.52, 1.39, 1.18, 0.7 , 0.64, 0.53, 0.41, 0.37, 0.25]

前三个因子的特征值大于1。其他因子必须丢弃，因为它们的特征值< 1。

## 通过碎石图选择因子数量

```python
x_axis = range(1,12,1)  # to accommodate 11 variables
plt.plot(x_axis,ev)
plt.title('Scree Plot')
plt.xlabel('Factors')
plt.ylabel('Eigenvalue')
plt.xlim(0,5)
plt.grid()
plt.show()
```

参见图7-2：碎石图显示了两个突出的因子。碎石图在2处急剧弯曲，表明存在一个双因子解。然而，前3个因子的特征值均大于1。因此，我们将考虑一个三因子解。请注意，11个变量被缩减为3个因子：从11个维度降至3个维度。

探索因子载荷 - 旋转成分矩阵；参见表7-4

```python
fa.loadings_.shape  # (9,3)
nFactorsSelected = fa.loadings_.shape[1]

fa.loadings_round = np.round(fa.loadings_,2)
fa.loadings_round

flmatrix = pd.DataFrame()
flmatrix['var'] = list(X.columns)
for i in range(nFactorsSelected):
    flmatrix[('Factor'+str(i+1))] = fa.loadings_round[:,i]
flmatrix
```

因子载荷矩阵

| | | | | |
|---|---|---|---|---|
| 0 | change_mgmt | 0.11 | 0.15 | 0.54 |
| 1 | project_plan | 0.1 | 0.03 | 0.89 |
| 2 | tech_mentoring | -0.4 | -0.3 | -0.23 |
| 3 | pm_tools | -0.32 | -0.29 | -0.18 |
| 4 | dev_process | 0.25 | 0.64 | 0.07 |
| 5 | system_arch | 0.26 | 0.78 | 0.11 |
| 6 | design_think | 0.22 | 0.74 | 0.1 |
| 7 | team_skills | 0.59 | 0.15 | 0.24 |
| 8 | core_team | 0.66 | 0.2 | -0.06 |
| 9 | prior_exp | 0.75 | 0.23 | 0.07 |
| 10 | rewards_recog | 0.53 | 0.24 | 0.14 |

丢弃交叉载荷或载荷较低的变量。在因子载荷矩阵中，`pm_tools`的载荷小于0.4。并且它在f1(0.32)和f2(0.29)上存在交叉载荷，两者差值小于0.2。因此，移除`pm_tools`并重新运行因子分析。

### 教程 7.3.4 因子分析：迭代 - 2

```python
X = d[['change_mgmt', 'project_plan', 'tech_mentoring',
       'dev_process', 'system_arch', 'design_think',
       'team_skills', 'core_team', 'prior_exp', 'rewards_recog']]
X.columns
```

7.3 项目绩效案例研究

229

```python
fa = FactorAnalyzer(rotation='varimax')
fa.fit(X)

fa.loadings_.shape  # (9,3)
nFactorsSelected = fa.loadings_.shape[1]

fa.loadings_round = np.round(fa.loadings_,2)
fa.loadings_round

flmatrix = pd.DataFrame()
flmatrix['var'] = list(X.columns)
for i in range(nFactorsSelected):
    flmatrix[('Factor'+str(i+1))] = fa.loadings_round[:,0]
flmatrix
```

在新的因子载荷矩阵中，`tech_mentoring`的载荷小于0.4，并且它在f1(0.39)和f2(0.29)上存在交叉载荷，两者差值小于0.2。因此，移除`tech_mentoring`并重新运行因子分析。

### 教程 7.3.5 因子分析：迭代 - 3

```python
X = d[['change_mgmt', 'project_plan',
       'dev_process', 'system_arch', 'design_think',
       'team_skills', 'core_team', 'prior_exp', 'rewards_recog']]

fa = FactorAnalyzer(rotation='varimax')
fa.fit(X)
ev, v = fa.get_eigenvalues();np.round(ev,2)
(0  3.52  1.39  1.18  0.70  0.64  0.53  0.41  0.37  0.25)

fa.loadings_.shape  # (9,3)
nFactorsSelected = fa.loadings_.shape[1]

fa.loadings_round = np.round(fa.loadings_,2)
fa.loadings_round

flmatrix = pd.DataFrame()
flmatrix['var'] = list(X.columns)
for i in range(nFactorsSelected):
    flmatrix[('Factor'+str(i+1))] = fa.loadings_round[:,0]
flmatrix
```

在新的因子载荷矩阵中，所有变量的载荷均大于0.4。不存在“大的”交叉载荷。因此，因子分析过程完成。

### 教程 7.3.6 最终检查

进行了以下测试。

- a) Bartlett球形检验用于检验相关性的存在；BTS的p值必须小于0.05。
- b) Kaiser-Meyer-Olkin (KMO) 抽样充分性度量；值大于0.6通常可接受。
- c) 检查了碎石图的拐点附近；三因子解是合适的。
- d) 因子载荷矩阵显示每个因子的特征值均大于1。因此，每个因子至少能够解释一个变量。

```python
fa.get_factor_variance()
```

载荷平方和 [1.81161258, 1.78944568, 1.25508526]
方差比例 [0.20129029, 0.1988273, 0.13945392]
累计方差解释 [0.20129029, 0.40011758, 0.5395715]
总方差解释率为54%

### 教程 7.3.7 计算因子得分

```python
F = fa.fit_transform(X)
F[0:2,]
array([[ 0.08786772, -0.05484817,  0.26012858],
       [ 0.04872067,  1.35416323,  1.3952079 ]])
```

将因子得分列添加到数据框`d`中

```python
d['team'] = F[:,0]
d['build'] = F[:,1]
d['management'] = F[:,2]
```

将包含因子得分的数据框`d`写入CSV数据文件，不包含索引

```python
d.to_csv('itprojectsWithfactors.csv',index = False)
```

### 教程 7.3.8 使用因子得分进行回归

考虑教程7.1，我们进行了主成分分析，将11个变量缩减为更易于管理的因子数量。在本教程中，我们使用因子分析得出的因子来构建回归模型，以预测`project_perf`。使用所有变量的回归模型比使用因子的回归模型具有更好的准确性。然而，当变量数量过多且其交互作用（多重共线性）较高时，变量缩减是有帮助的。

```python
import pandas as pd
import matplotlib.pyplot as plt
```

```python
dt=pd.read_csv('itprojectsWithfactors.csv') # saved in earlier tutorial
dt.columns
'Case_No',
'change_mgmt', 'project_plan',
'tech_mentoring', 'pm_tools', 'dev_process', 'system_arch',
'design_think', 'team_skills', 'core_team', 'prior_exp',
'rewards_recog',
'project_type', 'project_perf'
'team', 'build', 'management'
```

```python
import statsmodels.api as sm  # for regression
y = dt.project_perf
X = dt[['team', 'build', 'management']]
X['intercept'] = 1
model = sm.OLS(y,X,missing='drop').fit()       # build regression model
```

```python
print(model.summary())
prob(F-statistic)   <= 0.05 significant
team                0.002   significant
build               0.545 > 0.05 / not significant
management          0.000   significant
drop the factor build, as it is not significant
```

```python
# Drop the factor 'build' as it is not significant (p > 0.05)
X.drop('build',inplace=True,axis=1)
model = sm.OLS(y,X,missing='drop').fit()       # build regression model
print(model.summary())
prob(F-statistic) <= 0.05 overall model     is significant
team                0.002   sig. factor team     is significant
management          0.000   sig. factor management is significant
```

验证：
- Durbin-Watson: 1.854（约等于2，表明观测值不存在自相关）
- Prob(Omnibus) / Prob(JB) < 0.05（结果变量呈正态分布）
- 方差解释百分比：
- 调整后R方: 0.505
- 截距 -0.0000 ~ round(float(-5.551e-17),4)
- team 0.2687
- management 0.7234
- 回归模型：
- project_perf = 0.2687 * team + 0.7234 * management
- 检查因子的相对重要性：
- 系数'management' (0.7234) 大于 'team' (0.2687)。因此，因子'management'的方差对'project_perf'的影响大于因子'team'。

注意：
1) team和management均使用1到7的量表变量进行测量；否则，我们需要在回归前对其进行标准化。
2) 三因子模型（调整后R方 = 0.505）的模型性能低于九变量模型。参见教程开头的说明。

## 7.4 验证性因子分析

验证性因子分析旨在揭示影响观测变量的潜在因子，而不对特定变异或测量误差做任何假设。CFA仅关注变量间的共享方差。当研究者已经理解潜在的因子关系并希望确认其模型是否有效时，CFA是一个很好的选择。研究人员利用先验知识和理论来预测这些观测测量如何与这些潜在因子相关，然后用统计方法检验这些预测。

结构方程模型广泛应用于心理学、社会学、经济学和其他社会科学，以及生物学、市场营销和其他必须检验变量间复杂关系的学科领域。它为假设检验和模型验证提供了一个灵活而强大的工具。

SEM是一种验证结构理论的统计工具。SEM允许在单个模型中包含众多相互关联的关系。与其他统计方法相比，SEM可以同时估计和连接多个方程。这意味着一个方程的结果可以作为其他方程的输入。这种多功能性使研究人员能够分析其他方法可能难以处理的复杂关系。此外，研究人员可以使用从主成分分析中得出的因子结构作为创建其SEM模型的基础（Hair等人，2010；Malhotra，2020）。SEM的组成部分如下：

- 结构模型表示潜在变量之间的关系。
- 测量模型描述潜在变量与其观测指标之间的关系。
- 误差项解释了对观测变量的未观测影响。
- 各种拟合指数，如卡方、比较拟合指数、Tucker-Lewis指数、近似误差均方根等，用于评估模型与观测数据的拟合程度。
- 路径图通过箭头和路径直观地描绘了观测变量和潜在变量之间的关系。

让我们考虑第7.2节讨论并在第7.10节演示的软件项目，即项目绩效案例研究。我们考虑了11个输入变量和100个软件项目。然而，在当前示例中，我们考虑了影响软件项目绩效的31个变量和145个软件项目，以演示SEM建模。有关所用方法的详细信息，请参考Sundararajan等人（2019）。

最初，数据经过了带有Varimax旋转的主成分分析。发现三个变量微不足道并被丢弃。从PCA中得出了九个潜在构念（因子），它们基于28个变量。上述提出的理论模型，指定了潜在变量和观测变量之间的关系，被提交给SEM，以检验数据（来自145个项目的观测值）是否支持所提出的模型。

如图7.6所示，SEM模型得出了七个因子。它包含八个潜在因子——资源能力（1）、项目规划与治理（2）、资源动机（3）、构建质量（4）、培训（5）、测试质量（6）、变更管理（7）和项目方法（8）。变量-因子载荷显示了变量的协方差。这些因子反过来使用回归模型预测工作量方差。请注意，工作量方差是软件项目绩效的常用度量指标。

表 7.5 CFA 案例研究中拟合优度的统计量

| 统计量 | 拟合指数 | 度量指标 | 观测值 | “良好”模型拟合的可接受值 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CMIN/df | χ² 值及其相关自由度 | 1.93 | 小于 5 表示拟合良好；小于 3 表示拟合非常好 |
| 2 | CFI | 增量拟合指数；不良拟合指数 | 0.83 | 大于 0.90 表示拟合良好 |
| 3 | RMSEA | 绝对拟合指数 | 0.08 | 小于 0.08 表示拟合良好 |

如前所述，SEM 模型的整体拟合度通过多种拟合度量来评估。通常，我们会考虑一组统计量，例如 χ² 值及其相关自由度、一个绝对拟合指数、一个增量拟合指数和一个不良拟合指数。表 7.5 展示了一些重要的观测统计量（Sundararajan 等，2019）。

# 总结

因子分析是一个广义术语，涵盖了一系列主要用于浓缩和总结数据的程序。主成分分析（PCA）是因子分析中广泛使用的一种技术，它检验变量所表现出的整体方差。通过正交旋转，从因子载荷矩阵中生成不相关的因子，采用的方法包括最大方差法（Varimax）、等量最大法（Equimax）或四次最大法（Quartimax）。最大方差旋转通常会产生这样的因子：其特征是来自较小变量集的高载荷，而其他变量的预期载荷较低，从而增强了因子的可解释性。

因子载荷矩阵包含了所有变量与提取因子之间的简单相关性。共同度表示一个变量与所有其他变量共享的方差，而特征值则表示每个因子解释的总方差。在进行因子分析之前，评估数据的适用性至关重要。巴特利特球形度检验用于检查变量之间是否存在足够的相关性以进行分组。凯泽-梅尔-奥尔金（KMO）统计量通过指示变量中可能由潜在因素引起的方差比例来衡量抽样充分性。克隆巴赫阿尔法系数是衡量内部一致性的可靠指标。

验证性因子分析（CFA）不对特定方差和误差方差做任何假设。CFA 仅关注共同方差。结构方程模型（SEM）是一种多变量统计方法，采用验证性方法来分析结构理论。SEM 使研究人员能够在单个模型中纳入多个相互关联的依赖关系。

# 问题

### 理解

- 1. 描述特征值分析在主成分分析中的应用。
- 2. 简述正交旋转以及从正交旋转中产生的主成分。
- 3. 列出因子分析中用于检验效度和信度的测试。
- 4. 我们如何确定主成分分析中提取的因子数量？
- 5. 描述因子分析的步骤。
- 6. 使用 SEM 描述验证性因子分析。

## 分析

- 7. 比较和对比探索性因子分析与验证性因子分析。
- 8. 因子分析如何帮助数据缩减和总结？你能提供一个该技术有益的现实世界例子吗？
- 9. 在 PCA 中如何实现数据标准化，为什么它对分析很重要？
- 10. 描述因子载荷在因子分析中的作用。正因子载荷和负因子载荷如何影响结果的解释？
- 11. 在因子分析中，正交旋转方法（例如，最大方差法、等量最大法、四次最大法）的选择如何影响所推导因子的可解释性？
- 12. 解释克隆巴赫阿尔法系数的概念及其在因子分析中的相关性。如何用它来评估一组变量的信度？
- 13. 在因子分析中，凯泽-梅尔-奥尔金（KMO）抽样充分性度量是什么意思，它如何影响分析？
- 14. 你能在因子分析的背景下说明特定方差、共同方差和误差方差之间的区别吗？这些类型的方差之间有何关联？
- 15. 在因子分析的背景下，为什么测量工具的设计至关重要？变量的选择和测量尺度如何影响因子分析的成功？
- 16. 解释数据验证在因子分析过程中的重要性。确保数据质量和代表性的关键标准是什么，例如巴特利特球形度检验、凯泽-梅尔-奥尔金度量和克隆巴赫阿尔法系数？
- 17. 因子载荷在因子分析中的作用是什么，它们如何帮助理解变量与潜在因子之间的关系？请从案例研究中提供一个例子。
- 18. 在因子分析过程中，移除低因子载荷变量的迭代过程如何有助于完善因子结构？
- 19. 讨论确定因子分析中因子数量的方法。
- 20. 根据总解释方差评估案例研究中因子分析的成功程度。54% 的解释力被认为是好的吗？哪些因素可能影响这一结果？

## 应用

- 21. 假设你正在处理来自一项市场研究的数据集。如何应用因子分析来识别关键客户细分或影响购买决策的因素？
- 22. 假设你是一名处理股票市场数据的金融分析师。PCA 如何用于总结和分析不同股票之间的关系，并识别影响股票价格的潜在因素？
- 23. 你被要求分析一个大型组织的员工满意度数据。如何应用因子分析来揭示影响员工幸福感和敬业度的关键因素？
- 24. 假设你正在处理一家连锁餐厅的客户反馈数据。因子分析如何帮助根据客户反馈识别改进领域，例如服务质量、食品质量或环境氛围？
- 25. 你是一名心理学领域的研究人员，研究人格特质。解释如何应用因子分析来识别人格的潜在因素，并评估它们与行为和生活结果的相关性。
- 26. 在电信公司的客户流失分析中，因子分析如何帮助识别导致客户流失的因素，并为客户保留策略提供信息？
- 27. 查看下面的主成分分析结果。解释每个表格中的观察结果。写出计算因子得分的方程式（表 7.6）。

表 7.6 主成分分析练习

| KMO 和巴特利特检验 | |
| :--- | :--- |
| 凯泽-梅尔-奥尔金抽样充分性度量 | 0.69 |
| 巴特利特球形度检验显著性 | 0.04 |
| *因子载荷矩阵* | |
| 因子-> | 1 | 2 | 3 |
| Var_a | 0.49 | 0.16 | 0.46 |
| Var_b | −0.10 | 0.23 | 0.80 |
| Var_c | 0.40 | 0.57 | 0.37 |
| Var_d | 0.51 | 0.48 | 0.32 |
| Var_e | −0.06 | 0.80 | 0.08 |
| Var_f | 0.28 | 0.79 | 0.09 |
| Var_g | 0.76 | 0.10 | 0.32 |
| Var_h | 0.77 | 0.17 | 0.30 |
| Var_i | 0.86 | 0.06 | 0.02 |
| Var_j | 0.63 | 0.44 | 0.08 |
| Var_k | 0.84 | 0.17 | −0.03 |
| Var_l | 0.45 | 0.00 | 0.65 |
| *总解释方差* | |
| 因子 | 特征值 | 解释方差百分比 | 累积百分比 |
| 1.00 | 3.97 | 33.06 | 33.06 |
| 2.00 | 2.15 | 17.93 | 50.99 |
| 3.00 | 1.72 | 14.31 | 65.30 |
| *整体信度统计量* | |
| 克隆巴赫阿尔法系数 | 变量数量 |
| 0.87 | 12.00 |

## 练习

**练习 7.1 因子分析（主成分分析）**
对钻石数据集进行因子分析，使用 PCA。考虑除“价格”以外的所有变量进行 PCA。有关钻石数据集的简要描述，请参见第 1.6 节。

**练习 7.2 使用因子得分预测钻石价格**
执行回归分析，基于因子得分预测钻石价格。将结果与使用观测变量作为输入的回归分析结果进行比较。解释发现。

# 参考文献

Hair JF, Black WC, Babin BJ, Anderson RE (2010) 多元数据分析。载于：向量。https://doi.org/10.1016/j.ijpharm.2011.02.019

Malhotra NK (2020) 营销研究：应用导向，第7版。培生教育

Strang G (2022) 线性代数导论。韦尔斯利-剑桥出版社

Sundararajan S (2021) 商业分析——概述、课程、机会与技能。Researchgate.Net)

Sundararajan S (2023) MVA-ML。https://github.com/sun-sri/MVA-ML

Sundararajan S, Marath B, Vijayaraghavan PK (2019) 信息系统外包中软件生命周期风险概况的变化。软件质量期刊 27(4)。https://doi.org/10.1007/s11219-019-09451-8

# 第8章 聚类分析

![](img/91137c9ca9c22076d6a8198bb3ca97fa_257_0.png)

## 学习目标

-   探讨聚类分析的基本概念。
-   讨论并演示层次聚类分析。
-   讨论并演示划分方法。
-   讨论并演示聚类分析的性能评估。
-   熟悉高级聚类分析方法。

## 概述

聚类分析在几乎所有领域都有重要应用，例如商业（例如，客户细分）、社交网络分析、推荐系统、信息检索、信息安全、计算生物学和气候学。

本章首先概述聚类分析及其方法/流程。随后阐述层次方法、划分方法和距离度量。然后我们详细探讨聚类方法的性能评估，并讨论高级聚类分析方法。

**补充信息** 在线版本包含补充材料，可访问 https://doi.org/10.1007/978-981-99-0353-5_8。

© 作者，经 Springer Nature Singapore Pte Ltd. 独家许可，2025
S. Sundararajan, *多元分析与机器学习技术*,
计算机系统与事务网络,
https://doi.org/10.1007/978-981-99-0353-5_8

## 定义

凝聚聚类：凝聚层次聚类使用自底向上的策略。它首先将每个对象作为一个单独的簇。然后，它迭代地将这些原子簇合并成越来越大的簇，直到所有对象都在一个簇中，或者满足某些终止条件。终止条件可以是预先指定的簇数、特定的迭代次数，或者簇的直径达到某个阈值。

Calinski-Harabasz指数：Calinski-Harabasz指数是簇间离差平方和与簇内离差平方和的比值。它也称为方差比准则。分数越高意味着簇的定义越好。

CLARANS方法：k-中心点方法在处理大型数据集和众多特征时开销很大。我们可以使用数据样本而不是整个数据集。CLARANS（基于随机搜索的大规模应用聚类）是在使用样本的成本和有效性之间的一种折衷。

聚类分析：聚类分析是一类用于将对象或案例分组为相对同质的组（称为簇）的技术。每个簇中的对象往往彼此相似，而与其他簇中的对象不相似。

树状图：一种称为树状图的树形结构通常用于表示层次聚类的过程。它显示了对象如何逐步分组。树状图帮助我们了解簇的划分情况。然而，它并不能让我们了解簇的空间分布或最优簇的数量。

基于密度的聚类：基于密度的聚类在数据集中识别任意形状的簇，假设数据空间中的一个簇是数据点密度高的连续区域，与其他簇之间由数据点密度低的连续区域隔开。示例：DBSCAN、OPTICS和DENCLUE。

分裂聚类：分裂聚类从整个数据集开始，通过迭代逐步将其分割成多个组，直到每个对象都在其自身的单独簇中，或者满足某些终止条件。终止条件参见凝聚聚类。

Fowlkes-Mallow指数：Fowlkes-Mallows指数（FMI）是成对精确率和召回率的几何平均值。分数范围从0到1。高值表示一对簇之间具有良好的相似性。

层次聚类：在层次聚类中，我们将对象分组到一个簇树中。通常，有两种层次聚类方法——凝聚和分裂。

k-中心点方法：在k-均值算法中，簇中心计算为簇中所有对象坐标的算术平均值。因此，它对异常值敏感。可以考虑使用一个几乎位于中心的实际对象。这样的点称为中心点，该方法称为k-中心点方法。

归一化互信息（NMI）：互信息或归一化互信息衡量聚类结果与真实标签的一致性。

划分方法：在划分方法中，随机选择的k个对象代表初始簇中心。所有其他对象被分配到最近的簇。簇中心被重新计算，对象被迭代地重新分配到新的簇。

基于概率模型的聚类：基于概率模型的聚类方法假设簇是一个参数化分布。

兰德指数：兰德指数或调整兰德指数衡量聚类结果与真实标签的相似性。

轮廓系数：轮廓系数使用平均簇内距离和平均最近簇距离计算。分数范围从-1到+1。高的正分数表示密集且分离良好的簇。

STING方法：STING是一种基于网格的多分辨率聚类技术。在此方法中，有多个级别的单元格，从上到下分辨率级别递增。每个单元格的统计信息被预先计算和存储，并用于回答查询。

V-度量：V-度量等同于归一化互信息（NMI）。V-度量是同质性和完整性的调和平均值。

Ward方法：Ward方法是一种常用的、基于方差的凝聚聚类方法。计算每个对象到各自簇均值的欧几里得距离平方。在每个阶段，将簇内距离平方和增加最小的两个簇合并。

# 8.1 聚类分析概述

聚类分析是一类用于将对象或案例分组为相对同质的组（称为簇）的技术。每个簇中的对象往往彼此相似，而与其他簇中的对象不相似。相似性是根据特征值（X₁ ... Xₖ）之间的接近度计算的。

## 8.1.1 接近度度量

### 8.1.1.1 常用度量

以下列出了一些用于聚类的接近度度量（Han and Micheline Kamber, 2014）。

-   欧几里得距离、曼哈顿距离和闵可夫斯基距离是数值数据的常用距离度量。
-   余弦相似度有助于比较排名（例如，推荐系统、基于词频的文档排名等）。向量X和Y之间的余弦相似度计算为X和Y的点积除以X和Y的L2范数的比值。参见图8.1b。余弦相似度的使用在第10.4节推荐系统中进行了演示。余弦距离等于1减去余弦相似度。

余弦相似度(X, Y) = X.Y/||X||.||Y||

-   杰卡德距离可用于比较非对称二进制向量，显示特征的存在或不存在（作为位串）。杰卡德相似度(A, B) = (A and B)/(A or B)
-   编辑距离可用于比较两个字符串。
-   TF.IDF（词频乘以逆文档频率）用于基于所用术语的相对频率和术语的稀有性来比较文档的相似性。
-   汉明距离可用于数据通信中的纠错。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_260_0.png)

(a) 二维欧几里得距离中的鸢尾花簇

![](img/91137c9ca9c22076d6a8198bb3ca97fa_260_1.png)

(b) 三种不同距离度量的比较

图8.1 常用距离度量

## L1 范数与 L2 范数

L1 范数，也称为曼哈顿距离，衡量的是两个向量对应分量之间绝对差值的总和。一个例子是我们在城市中从一个点到另一个点的行进距离，在这种情况下，我们只能沿着网格状的街道（水平和垂直方向）移动，而不能穿过建筑物和墙壁。L2 范数或欧几里得距离计算的是两个向量对应分量之间差值的平方和的平方根。它表示笛卡尔坐标系中两点之间的直线距离。闵可夫斯基距离是一种广义的距离度量，用于衡量多维空间中两个数据点之间的不相似性。它将 L1（曼哈顿距离）和 L2（欧几里得距离）范数作为特例包含在内，使其成为一种灵活的距离度量。

欧几里得距离是最流行的距离度量（两个数据对象之间的直线距离）。图 8.1a 展示了基于两个维度——花瓣长度和宽度——的欧几里得空间中的鸢尾花聚类。图 8.1b 比较了曼哈顿距离、欧几里得距离和余弦距离度量。

设 X₁ 和 X₂ 是两个具有 k 个数值特征的数据对象。X₁ 和 X₂ 之间的欧几里得距离可以表示如下

```
Distance (X₁, X₂) = √[(X₁¹−X₂¹)² + (X₁²−X₂²)² + ⋯ + (X₁ᵏ−X₂ᵏ)²]
```

**示例** 两点 (0,1) 和 (2,3) 之间的欧几里得距离
= (0−2)² + (1−3)² = 4 + 4 = 8
两点 (1, 3, 5) 和 (4, 8, 16) 之间的欧几里得距离
= (1−4)² + (3−8)² + (5−16)²= 9 + 25 + 121 = 155

## 分类的各种方法

聚类分析有多种方法。下面提到了其中一些。在本章中，我们将重点讨论层次方法和划分方法。其他方法在第 8.6 节中简要提及。

- 层次方法
- 划分方法
- 基于密度的方法
- 基于网格的方法
- 基于概率模型的聚类
- 高维数据聚类
- 大型数据集聚类
- 图和网络数据聚类

## 8.1.2 聚类分析的挑战

让我们简要探讨一下聚类分析中的挑战（Han 和 Micheline Kamber, 2014）。许多聚类算法在小数据集和少量特征上是有效的。在实践中，我们面对的是百万行和/或高维（多个属性）的数据集。因此，我们需要可扩展的聚类算法。许多算法依赖于数值度量和欧几里得距离。然而，我们必须处理二元数据、类别、密度和网络图。常见的聚类算法倾向于在超球体中进行聚类；然而，聚类可能具有不规则的形状。

现实世界的数据集包含异常值或缺失/未知/噪声数据，这可能会扭曲结果（参见第 2.8.2 节）。聚类结果可能对输入参数和数据顺序敏感。领域知识对于确定理想的聚类数量和特征选择（特别是对于具有多个属性的对象）是必要的。聚类结果必须是可解释的，并且在实践中可用。

对于模糊数据集，数据点可能以不同程度属于多个聚类。存在各种模糊聚类算法，例如模糊 C 均值（FCM）和概率 C 均值（PCM），尽管为有意义的聚类选择合适的算法是一个挑战。可解释性和可扩展性（随着数据量的增加）是面临的其他主要挑战。

## 8.1.3 聚类分析的一般流程

### 特征选择

研究人员在选择相关特征时必须谨慎，为此必须正确理解问题的理论基础（Malhotra, 2020）。必须避免不相关的特征，因为它们可能会扭曲聚类解决方案。在可能的情况下，我们需要一组全面的特征来定义所研究的现象。例如，我们需要测量财务、功能、服务和心理特征，以研究产品如何在竞争激烈的市场中定位。所选特征必须能够描述数据对象之间的相似性和不相似性。

### 合适的聚类数量

必须结合使用层次和非层次方法来确定合适的聚类数量。首先，进行层次聚类分析以理解底层结构。请注意，解决方案可能取决于数据集中案例的顺序。

确定最佳聚类数量缺乏快速解决方案。理论和实践考虑都应指导这一过程。在层次聚类中，聚类合并时的距离作为确定聚类数量的标准，可以从凝聚计划或树状图中提取。相反，非层次聚类涉及绘制组内方差总和与组间方差的比率相对于聚类数量的图表，从而可以识别合适的聚类数量，如关于碎石图的讨论中所述。此外，评估各种解决方案中聚类的相对大小并采用不同的性能度量至关重要。聚类的形状也很重要——它随所研究的现象而变化。

## 8.2 层次方法

在层次聚类中，我们将对象分组到一个聚类树中。通常，有两种层次聚类方法——凝聚法和分裂法。

### 8.2.1 凝聚/分裂聚类

凝聚层次聚类采用自底向上的方法，开始时将每个对象分配为一个独立的聚类。随后，它系统地将这些初始聚类合并成越来越大的聚类，直到所有对象都属于一个聚类或满足特定的终止条件。相比之下，分裂聚类从整个数据集开始。它迭代地将其分成多个组，直到每个对象位于一个单独的聚类中，或者满足预定的终止条件。这些终止条件可能包括预定的聚类数量、指定的迭代次数以及聚类直径达到某个阈值等标准。

### 8.2.2 树状图

一种称为树状图的树形结构通常用于表示层次聚类的过程。它显示了对象是如何逐步分组的。例如，图 8.2 和图 8.3 显示了在鸢尾花聚类过程中生成的树状图。X 轴代表叶节点和叶节点中的对象数量。网格的水平线将数据分成特定数量的聚类。穿过 (Y = 15) 的网格线将数据分成两个聚类——黄色的和绿色的。图 8.2 和图 8.3a 以及 b 显示了数据点聚合成越来越大的聚类的过程。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_264_0.png)

图 8.2 树状图

![](img/91137c9ca9c22076d6a8198bb3ca97fa_264_1.png)

图 8.3 三个聚类的解决方案和六个聚类的解决方案

Y 轴度量有助于量化一对子聚类之间的相对距离。通过目视检查图 8.3a，我们发现包含 21 朵花的第一个聚类和包含 29 朵花的第二个聚类之间的类间距离为 4。同样，包含 24 朵花的第三个聚类和包含 12 朵花的第四个聚类之间的类间距离为 5。

树状图帮助我们了解聚类划分的情况。然而，它没有给我们提供聚类空间分布或最佳聚类数量的概念。通常，从层次聚类中获得的想法（例如，每个聚类中对象的分布）与 k 均值聚类分析结合使用，以获得更好的图景。

### 8.2.3 层次聚类中的距离度量

层次聚类和 k 均值聚类中使用的距离度量是不同的。我们将看到一些流行的层次聚类方法——质心法、连接法和方差法（Malhotra, 2020）。

## 质心法

在质心法中，两个簇之间的距离是它们质心之间的距离。簇质心是由‘k’个特征变量的均值形成的k维向量。在凝聚过程中，每次对象重新分组后都会重新计算质心。

## 连接方法

**单连接法**基于最小距离或最近邻规则——两个簇之间的距离是两个最近对象（每个对象分别来自每个簇）之间的距离。单连接法的步骤如下所示。

1.  从每个点一个簇开始（平方和 = 0）。
2.  合并两个簇之间间隙（两个最近点之间的距离）最小的簇。

重复步骤1和2，直到出现k个簇。
单连接聚类可以处理任何形状的簇。然而，它没有充分考虑簇形状的形成或簇大小的平衡。

在**完全连接**中，两个簇之间的距离是两个最远对象（每个对象分别来自每个簇）之间的距离。在**平均连接**方法中，对于两个簇，我们从每个簇中各取一个对象组成所有可能的配对；计算所有这些配对之间的平均距离。

## 方差方法

方差方法试图生成使簇内方差最小化的簇。一种常用的方差方法是沃德法。涉及的操作包括：

-   **计算簇均值：** 计算每个簇的特征变量向量的均值。该均值代表该簇内数据点的集中趋势。
-   **计算平方欧氏距离：** 对于每个对象（数据点），计算该对象与其所属簇的均值之间的平方欧氏距离。欧氏距离衡量空间中两点之间的直线距离。
-   **距离求和：** 将所有簇中所有对象计算出的平方欧氏距离求和。这提供了簇内总方差的度量，表示每个簇内数据点的分散程度。
-   **簇合并：** 在聚类过程的每个阶段，合并两个簇，这两个簇合并后导致簇内距离的总平方和增加最小。这有助于逐步形成使总簇内方差最小化的簇。

合并簇以获得最优簇的三步程序如下所示。

1.  从每个点一个簇开始（平方和 = 0）。
2.  合并两个簇，这导致平方和（对象与合并后簇均值之间的距离）增加最小。平方和可称为合并成本。我们必须考虑所有可能的簇对进行合并。
3.  重复步骤1和2，直到出现k个簇或合并成本超过限制。

在平方和方法中，距离在所有方向上被等同衡量。因此，出现的簇将是圆形或球形的。然而，在实践中，簇并非规则的球形。因此，解决方案可能不准确。

## 教程 8.2 层次聚类

### 教程 8.2.1 数据设置与可视化

```python
import pandas as pd
import seaborn as sb
pdf = sb.load_dataset('iris')
X = pdf.drop('species',axis=1)
```

散点图

```python
sb.scatterplot(x='petal_length',y='petal_width', data=pdf, hue='species')
```

所有四个度量的频率分布

```python
sb.kdeplot(data=pdf)
```

### 教程 8.2.2 树状图

```python
import scipy.cluster.hierarchy as shc
import numpy as np
import matplotlib.pyplot as plt

plt.figure(figsize=(4,4))  # default 6.4 width, 4.8 height
yTicks=np.arange(0,20,5)
plt.yticks(yTicks, fontsize=14)
plt.grid()
plt.title('3 cluster solution', fontsize=14)
dend = shc.dendrogram((shc.linkage(X, method ='ward')),
                      p = 3, truncate_mode='lastp')
```

参见图 8-3 (b)：3簇解决方案

```python
plt.title('6 cluster solution', fontsize=14)
dend = shc.dendrogram((shc.linkage(X, method ='ward')),
                      p = 6, truncate_mode='lastp')
```

参见图 8-3 (c)：6簇解决方案

```python
plt.figure(figsize=(12,4))  # default 6.4 width, 4.8 height
plt.grid()
plt.title('Dendogram', fontsize=14)
plt.ylabel('Cluster Distance', fontsize=14)
plt.xlabel('Leaf Nodes', fontsize=14)
dend = shc.dendrogram((shc.linkage(X, method ='ward')),
                      truncate_mode='lastp')

xTicks=np.arange(0,1,1)
plt.xticks(xTicks)
plt.show()
```

参见图 8-2：树状图

## 8.3 划分方法

划分方法是关于根据某些标准将数据集划分为特定数量的簇。有多种划分方法，例如k均值、k中心点和CLARANS。我们将简要讨论这些方法。

### 8.3.1 K均值方法

k均值算法通过根据每个簇内对象的均值调整簇中心来迭代地优化簇，旨在优化整体相似性或距离标准。

给定一个包含n个对象的数据集D和指定的簇数k，划分算法将对象安排到k个分区（其中k<n），每个分区代表一个簇。这些簇的形成由目标函数的优化指导，该函数通常基于相似性或距离。目的是确保簇内的对象被认为是“相似的”，而不同簇中的对象根据数据集的属性被认为是“不相似的”。

设$C_i$为一个簇，其中心为$\widehat{c_i}$。设‘o’为该簇中的任意对象。目标函数可以表示为：

最小化 $E = \Sigma_{i=1}^k \Sigma_{o \in C_i} (o - \widehat{c_i})^2$

算法概述如下：

1.  随机选择k个对象，作为k个簇的初始簇中心。
2.  将所有剩余对象分配给离它们最近的簇，由对象与簇均值之间的距离决定。
3.  重新计算每个簇的均值。
4.  迭代步骤2和3，直到标准函数收敛。收敛标准可以设置为以下之一：(a) 固定迭代次数，(b) 分区保持不变，或 (c) 簇中心不再变化。

### 8.3.2 K中心点方法

k均值算法对异常值敏感。簇中心计算为簇中所有对象坐标的算术平均值。异常值可能使均值计算产生偏差。因此，一个几乎位于中心的*实际对象*可能被视为簇的中心参考点。这样的点称为中心点，该方法称为k中心点方法。k中心点算法描述如下。

1.  **初始化：** 从数据集中随机选择‘k’个对象作为初始中心点。
2.  **分配：** 将数据集中的每个剩余对象分配给其当前中心点最近的簇（基于所选的距离度量）。
3.  **更新中心点：** 计算每个簇中所有对象到当前中心点的总成本（或距离）。对于簇中的每个对象，将其与中心点交换并计算总成本。如果交换降低了总成本，则将中心点更新为簇内总成本最小的对象。
4.  重复分配和更新中心点步骤，直到满足收敛标准（例如，中心点不再变化或达到指定的迭代次数）。

k均值和k中心点之间的关键区别在于簇中心的更新方式。在k均值中，中心是簇中点的均值，而在k中心点中，中心是实际数据点之一。这使得k中心点对异常值更稳健，因为极端值对中心点的影响较小。

### 8.3.3 CLARANS方法

k中心点方法在处理大型数据集和/或大量特征时成本很高。我们可以使用数据样本而不是整个数据集，但有效性将取决于样本大小。CLARANS（基于随机搜索的大型应用聚类）是在使用样本的成本和有效性之间的一种权衡。

该方法随机选择‘k’个对象作为中心点。然后我们随机选择一个中心点‘m_i’和一个未指定为中心点的对象‘o’。检查用‘o’替换‘m_i’是否能改善优化标准。如果是，则用‘o’替换m_i。重复此过程特定次数。结果是最佳的局部最优解。

## 8.3.4 划分方法中的距离度量

CLARANS 背后的核心思想是通过迭代考虑随机的中心点-对象对，来探索不同的潜在聚类配置。这种随机化使得算法能够逃离局部最优，并找到可能更全局最优的解。通过对数据子集进行随机采样操作，CLARANS 实现了计算效率，使其对大型数据集更为可行。CLARANS 的有效性取决于执行的迭代次数与随机采样质量之间的平衡。更多的迭代次数增加了找到更好解的可能性，但也带来了更高的计算成本。

该算法为数据集过大而无法直接使用传统 k-中心点方法处理的情况提供了一种实用的折衷方案。

如前所述，层次聚类和 k-均值聚类中使用的距离度量有所不同。k-均值聚类中使用的距离度量包括顺序阈值法、并行阈值法和优化划分法。

在顺序阈值法中，过程从任意选择一个对象作为聚类中心开始。所有与该初始对象在预定阈值距离内的对象被分组形成一个聚类。一旦聚类完成，这些对象就被视为固定。然后从剩余未聚类的对象中选择另一个对象，重复此过程。

并行阈值法涉及同时选择多个聚类中心。与每个选定中心在指定阈值距离内的对象被分组到各自最近的中心。

在优化划分法中，对象可以被重新分配到不同的聚类以优化全局准则。此方法涉及调整聚类分配以增强聚类解决方案的整体性能。

## 8.4 性能评估

有多种度量方法用于确定聚类分析的性能。如果数据标签未知，我们可以使用轮廓系数（Jiawei Han, Micheline Kamber, 2014）和 Calinski-Harabasz 指数（Halkidi et al., 2001）等度量。如果训练数据集有可用的数据标签，则可以使用 Fowlkes-Mallow 分数、兰德指数、标准化互信息（NMI）、调整互信息（AMI）、V-度量等度量。碎石图可以基于簇间方差与簇内方差的比率来确定有效的聚类数量。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_270_0.png)

图 8.4 K-均值轮廓系数得分

### 8.4.1 轮廓系数

一个对象的轮廓系数是使用平均簇内距离和平均最近簇距离计算的。可以表示为：

$$S = \frac{b - a}{\max(a, b)}$$

其中：
‘a’ 是对象与同一簇中所有其他对象的平均距离，
‘b’ 是对象与下一个最近簇中所有其他对象的平均距离。

*一个簇中所有对象的平均轮廓系数值表示该簇的拟合优度。所有簇中所有对象的轮廓系数值的平均值表示聚类解决方案的拟合度。*

得分范围从 $-1$ 到 $+1$。高的正分表示密集且分离良好的聚类。接近零的分数表示重叠的聚类。负值表示聚类不正确。图 8.4 显示 2-簇、3-簇、4-簇和 5-簇解决方案相对较好。之后，我们发现分数急剧下降。

### 8.4.2 Calinski-Harabasz 指数

Calinski-Harabasz 指数（CH）是所有簇的簇间离差平方和（SSB）与簇内离差平方和（SSW）的比率。它也称为方差比准则。更高的分数意味着定义更清晰的聚类。假设一个包含 N 个对象的数据集，$\bar{c}$ 为整体聚类中心。令 $o_j$ 为任意对象。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_271_0.png)

图 8.5 K-均值 Calinski-Harabasz 得分

SSB(SS_between) = Σ_{j=1}^N (o_j - \bar{c})^2，自由度为 k - 1

正如我们在 k-均值部分所述的准则函数中看到的，假设有 k 个聚类，令 C_i 为一个聚类，其中心为 \bar{c}_i，‘o’ 为该聚类中的任意对象。那么 SSW 可以表示如下：-

SSW(SS_within) = Σ_{i=1}^k Σ_{o∈C_i} (o - \bar{c}_i)^2，自由度为 n - k

CH = \frac{SSB}{SSW} \frac{(n - k)}{(k - 1)}

图 8.5 显示 2-簇、3-簇、4-簇和 5-簇解决方案的分数相对较好，之后分数急剧下降。观察到 3-簇解决方案是最佳的。

### 8.4.3 聚类质量评估

如果我们知道目标标签，就可以评估从聚类分析中得出的聚类解决方案的有效性。指标包括 Fowlkes-Mallow 分数、兰德指数、标准化互信息（NMI）、调整互信息（AMI）、V-度量等。我们将简要介绍这些度量。参见教程 8.5/图 8.6。

#### 混淆矩阵

让我们回顾一下在“分类”章节中介绍的混淆矩阵。见表 8.1。这里 TP 是真正例的计数，FP 是假正例的计数，FN 是假负例的计数，TN 是真负例的计数。常见的性能度量包括精确率、召回率、准确率、F1 分数和 FMI。选择适当的分数进行性能评级是研究人员的特权。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_272_0.png)

表 8.1 混淆矩阵——当真实标签已知时

| | | 预测标签 | |
|---|---|---|---|
| | | 1 | 0 |
| 观测标签 | 1 | 真正例 (TP) | 假负例 (FN) |
| | 0 | 假正例 (FP) | 真负例 (TN) |
| | | P (精确率) = TP / (TP+FP) | 算术平均 = (P+R) / 2 |
| | | | R (召回率) = TP / (TP+FN) |
| | | | FMI = √(PR) 几何平均 |
| | | | F1 分数 = 2PR / (P+R) 调和平均 |

#### Fowlkes-Mallow 指数 (FMI)

Fowlkes 和 Mallows 指数 (FMI) 定义为成对精确率和召回率的几何平均，如下所示。分数范围从 0 到 1。高值表示一对聚类之间具有良好的相似性。基于表 8.1，FMI 可以表示如下。

```
FMI = √(精确率 * 召回率)
= √(TP/(TP + FP) * TP/(TP + FN))
= TP / √((TP + FP)(TP + FN))
```

#### 兰德指数

兰德指数或调整兰德指数，衡量聚类与真实标签的相似性以及与预测聚类解决方案的相似性，忽略排列并进行机会归一化。

对于样本大小为 n，数据对象对的总数 = nC₂。
令 CG 为具有已知真实标签的数据对象的实际聚类。
令 CP 为预测的聚类解决方案。兰德指数定义如下。

兰德指数 = (已知对 + 陌生对)/nC₂

在上述方程中，‘已知对’ 是在 CG 和 CP 中出现在同一聚类中的对象对的计数，‘陌生对’ 是在 CG 和 CP 中位于不同聚类中的所有对的计数。调整兰德指数通过将兰德指数缩放到 {0 … 1} 获得，以便用于比较。

#### 标准化互信息 (NMI)

互信息或标准化互信息衡量聚类与真实标签的一致性以及与预测聚类解决方案的一致性，忽略排列。

#### V-度量

V-度量等同于标准化互信息 (NMI)。V-度量是同质性和完整性的调和平均。同质性聚类解决方案由纯聚类组成。这里，每个聚类都是纯的——它只包含一个类标签的对象。在完整的聚类解决方案中，*所有* 属于特定聚类（根据真实标签）的对象必须被分配到一个聚类。V-度量可以表示为：-

V – 度量 = (1 + β) 同质性 * 完整性 / β 同质性 + 完整性

其中：β 默认值为 2

### 8.4.4 碎石图

上述方法没有给出确定聚类数量的精确方法。图 8.7 显示了平均簇内距离平方与平均簇间距离平方比率的图。‘碎石图’ 提供了一种简单的方法来猜测最佳聚类数量。碎石图的拐点为我们提供了聚类数量的良好猜测。图 8.7 中的碎石图提供了 3-簇解决方案。

## 教程 8.4.1 K-Means 聚类

按照教程 8.2.1 数据设置与可视化中的步骤进行数据设置

```python
from sklearn.cluster import KMeans
k = 3  # 三簇解决方案
cluster = KMeans(n_clusters=3, random_state=0).fit(X)
print(np.round((cluster.cluster_centers_), 1))
[[5.9 2.7 4.4 1.4]
 [5.0 3.4 1.5 0.2]
 [6.8 3.1 5.7 2.1]]
```

预测每个对象的簇归属

```python
cluster.fit_predict(X)
```

让我们检查一些参数：

```python
cluster.get_params()  # 'max_iter': 300, 'tol': 0.0001,
```

数据点到簇中心的距离

```python
X2D = cluster.fit_transform(X)
print(np.round(X2D, 2))
[[3.42 0.14 5.06]
 [3.4  0.45 5.11]
 [3.57 0.42 5.28]
 ...
 [1.18 4.41 0.65]
 [1.51 4.6  0.84]
 [0.83 4.08 1.18]]
```

## 教程 8.4.2 通过轮廓系数和 Calinski-Harabasz 分数确定簇数

目标：
1. 绘制轮廓系数并直观比较聚类解决方案。
2. 绘制 Calinski-Harabasz 分数并直观比较聚类解决方案。

按照教程 8.2.1 数据设置与可视化中的步骤进行数据设置

```python
from sklearn.cluster import KMeans
from scipy.spatial import distance
from sklearn import metrics  # silhouette, calinski_harabasz
import matplotlib.pyplot as plt
```

分数越低越好。2、3、4、5、6、7 个簇的分数：

```python
kstop = 8
sil = [0] * (kstop - 2)
cal = [0] * (kstop - 2)
for k in range(2, kstop, 1):
    cluster = KMeans(n_clusters=k, random_state=0).fit(X)
    sil[k - 2] = metrics.silhouette_score(X, cluster.labels_, metric='euclidean')
    cal[k - 2] = metrics.calinski_harabasz_score(X, cluster.labels_)
```

绘制 2、3、4、5、6、7 个簇解决方案的轮廓系数

```python
sslabels = list(range(2, kstop, 1))
plt.plot(sslabels, sil)
plt.xticks(sslabels)
plt.grid()
plt.title('silhouette_score by the number of clusters', fontsize=14)
plt.xlabel('number of clusters', fontsize=14)
plt.ylabel('silhouette_score', fontsize=14)
```

参见图 8-4：K-Means 轮廓系数

绘制 2、3、4、5、6、7 个簇解决方案的 Calinski-Harabasz 分数

```python
sslabels = list(range(2, kstop, 1))
plt.plot(sslabels, cal)
plt.xticks(sslabels)
plt.grid()
plt.title('sum of sqr: between cluster / within cluster', fontsize=14)
plt.xlabel('number of clusters', fontsize=14)
plt.ylabel('calinski_harabasz_score:ssb/ssw', fontsize=14)
```

参见图 8-5：K-Means Calinski-Harabasz 分数

## 教程 8.4.3 碎石图确定簇数

目标：生成碎石图以确定最佳簇数。

按照教程 8.2.1 数据设置与可视化中的步骤进行数据设置

定义 ssw

```python
from sklearn.cluster import KMeans

def compute_ssw(X, centroids, predicted_class):
    ssw = 0
    for i in range(len(X)):
        xi = X.loc[i]
        xc = centroids[predicted_class[i]]
        ssw = ssw + distance.euclidean(xi, xc) ** 2
    return ssw
```

定义 ssb

```python
def compute_ssb(centroids):
    ssb = 0
    nclusters = len(centroids)
    for p in range(0, nclusters):
        for q in range(1, nclusters):
            if (p != q):
                ssb = ssb + distance.euclidean(centroids[p], centroids[q]) ** 2
    return ssb
```

计算 ssw/ssb：

设置库和参数

```python
from sklearn.cluster import KMeans
from scipy.spatial import distance
import matplotlib.pyplot as plt

kstop = 8  # 生成 7 个簇
ssratio = [0] * (kstop - 2)  # 5 个元素 [0, 0, 0, 0, 0]
```

评估 5 种不同的簇解决方案，2、3、4、5、6

```python
for k in range(2, kstop, 1):
    cluster = KMeans(n_clusters=k, random_state=0).fit(X)
    # 预测每个对象的簇归属
    predicted_class = cluster.fit_predict(X)
    centroids = cluster.cluster_centers_
    ssw = compute_ssw(X, centroids, predicted_class)
    ssb = compute_ssb(centroids)
    ssratio[k - 2] = ssw / ssb
```

```python
sslabels = list(range(2, kstop))
sslabels  # [2, 3, 4, 5, 6, 7]
```

```python
plt.plot(sslabels, ssratio)
plt.xticks(sslabels)
plt.grid()
plt.title('sum of squares ratio by the number of clusters', fontsize=14)
plt.xlabel('number of clusters', fontsize=14)
plt.ylabel('sum of squares ratio', fontsize=14)
```

参见图 8-7：确定最佳簇数的碎石图

推断：

参见图 8-7：确定最佳簇数的碎石图。碎石图在 X=3 处弯曲。（这是碎石图的拐点）。因此，3 个簇的解决方案是最佳的。

## 教程 8.4.4 当标签已知时

按照教程 8.2.1 数据设置与可视化中的步骤进行数据设置

```python
from sklearn.cluster import KMeans
import numpy as np
import matplotlib.pyplot as plt

from sklearn.cluster import KMeans
from sklearn.metrics.cluster import fowlkes_mallows_score
from sklearn.metrics.cluster import rand_score
from sklearn.metrics.cluster import adjusted_mutual_info_score
from sklearn.metrics.cluster import v_measure_score
```

计算 2 ... 9 个簇的分数：

```python
y = pdf.species
leg = ['fowl', 'rand', 'ami', 'vms']
kstop = 10
fowl = [0] * (kstop - 2)
rand = [0] * (kstop - 2)
ami = [0] * (kstop - 2)
vms = [0] * (kstop - 2)
```

鸢尾花数据集包含数据标签——'species'。预测每个对象的簇归属 (y_predicted) 并与给定标签核对模型的准确性。

```python
for k in range(2, kstop, 1):
    y_predicted = KMeans(n_clusters=k, random_state=0).fit(X).fit_predict(X)
    fowl[k - 2] = fowlkes_mallows_score(y, y_predicted)
    rand[k - 2] = rand_score(y, y_predicted)
    ami[k - 2] = adjusted_mutual_info_score(y, y_predicted)
    vms[k - 2] = v_measure_score(y, y_predicted)
```

绘制 2 ... 9 个簇的分数

```python
sslables = list(range(2, kstop, 1))
plt.plot(sslables, fowl, linestyle='solid')
plt.plot(sslables, rand, linestyle='dashdot')
plt.plot(sslables, ami, linestyle='dashed')
plt.plot(sslables, vms, linestyle='dotted')
plt.xticks(sslables)
plt.grid()
plt.title('clustering scores when labels are known', fontsize=14)
plt.xlabel('number of clusters', fontsize=14)
plt.ylabel('score', fontsize=14)
plt.legend(leg, fontsize=14)
```

参见图 8-6：当真实标签已知时的聚类分数

## 8.5 其他聚类方法

在本章中，我们探讨了两种流行的聚类分析方法——划分法和层次法。实践中还有许多其他方法。我们将简要介绍其中一些（Han and Micheline Kamber, 2014）。

### 8.5.1 算法的选择

聚类算法的基本假设和数据分布影响着簇的形状。例如，K-means 算法假设簇是球形且大小相等的，因为它最小化了点与簇质心之间的欧几里得距离平方。层次聚类构建一个簇树，簇的形状不受限制。DBSCAN 算法根据数据点的密度来识别簇。它可以发现任意形状的簇，并且对球形簇的假设不敏感。

当处理非球形簇时，选择与数据底层结构一致的算法至关重要。通常需要尝试不同的算法并在特定数据集上验证其性能，以找到最合适的方法。让我们以其他重要聚类算法的概述来结束本章。

- 基于密度的聚类
- 基于网格的聚类
- 基于概率模型的聚类
- 高维数据聚类
- 大型数据集聚类
- 图和网络数据聚类。

### 8.5.2 基于密度的聚类

基于密度的聚类在数据集中识别任意形状的簇，它假设数据空间中的簇是一个高数据点密度的连续区域，与其他簇被低数据点密度的连续区域分隔开。簇密度作为参数传递给算法。簇分离区域中的数据对象可能被视为噪声或异常值。该算法在一次数据扫描中工作。基于密度的聚类算法示例包括：

- DBSCAN——基于密度的带噪声应用空间聚类
- OPTICS——通过点排序识别聚类结构
- DENCLUE——使用统计概率密度函数。

### 8.5.3 基于网格的聚类

为了理解基于网格的聚类的基本原理，让我们以 'STING' 方法为例。STING 是一种基于网格结构的多分辨率聚类技术。空间区域最初被划分为矩形单元，组织成多个级别，分辨率从上到下递增。在较高层级，每个单元在较低层级被进一步划分为许多更小的单元。

在查询处理之前，计算并存储每个单元的统计信息，以促进高效的查询响应。计数、均值、标准差、最小值、最大值和概率分布类型等参数为高层和低层单元预先计算。网格的自顶向下方法允许基于低层单元的参数直接计算高层单元参数。

空间数据查询从上到下进行，从具有少量单元的选定层开始，并逐步识别较低层中的相关单元以获取详细信息。值得注意的是，该方法非常适合并行化，从而提高了计算效率。

### 8.5.4 基于概率模型的聚类

该方法假设簇是一个参数化分布。给定的数据集被视为一个数据样本。基于数据集，我们估计簇的参数。

## 8.5.5 高维数据聚类

当维度（特征数量）很高时，传统的距离度量可能会被噪声主导。这就需要专门的算法来处理高维数据聚类。主要有两种方法：(a) 在子空间中搜索存在的聚类，其中子空间是由属性子集构成的空间，例如 Clique、Proclus、基于相关性的聚类、双聚类等。(b) 降维，例如特征选择与摘要、主成分分析方法等。

## 8.5.6 大型数据集聚类

随着数据集规模的增加，聚类算法的计算时间扩展性较差。BIRCH 和 CHAMELEON 是针对大型数据集的先进层次聚类方法。

BIRCH 有一个两步过程。第一步，顺序扫描数据集。数据点被逐一添加到一个类似于 B+树 的结构中。新到达的数据点被添加到最近的叶条目中。中间节点包含指向叶节点的指针以及聚类特征，例如数据点数量、数据点总和以及数据点平方和（零阶、一阶和二阶矩）。随着新数据点的添加，聚类特征会更新。树构建中有两个参数——每个非叶节点的最大子节点数和叶节点处子聚类的最大直径。这些参数决定了节点的合并/分裂。第二步，使用适当的聚类算法对 CF 树的叶节点进行聚类，移除稀疏聚类并将密集聚类分组为更大的聚类。BIRCH 算法速度快，时间复杂度为 O(n)。然而，它对数据点的插入顺序敏感，就像 B+树 一样。如果数据是无序的，构建树需要更长时间。由于叶节点的大小是作为参数固定的，生成的聚类可能不是自然的。由于聚类直径是另一个使用的参数，生成的聚类往往呈球形。

CHAMELEON 是一种层次聚类算法，旨在通过结合动态建模有效地将数据分组为聚类。首先，创建小的子聚类。然后，迭代地将它们合并为更大的聚类。合并决策基于评估聚类间关系和聚类内凝聚力，促进形成有意义且平衡良好的聚类。步骤详述如下。

对象最初使用图划分算法被划分为许多小的子聚类。这一步创建了一组初始聚类，每个聚类代表一组相似对象的子集。然后，算法迭代地将这些小子聚类合并以形成更大的聚类。

合并两个聚类的决策基于对互连性和邻近性度量的仔细考虑。如果两个聚类之间的互连性（不同聚类中数据点之间的关系）和接近度（聚类内数据点的邻近性）显著高于聚类内度量（每个聚类内部的关系和邻近性），则合并这两个聚类。此标准确保合并过程保持平衡——当聚类之间的连接显著时，表明存在有意义的相似性，同时考虑每个聚类内数据点的接近度，此时聚类会被合并。

## 8.5.7 图和网络数据聚类

以图和网络形式表示的数据在当今已相当普遍，尤其是在在线社交网络、万维网（WWW）和数字图书馆中。这些网络可以表示各种实体之间的连接，例如社交网络中的人或网页。

传统聚类侧重于根据属性对相似项目进行分组。在网络数据的背景下，聚类和社区检测主要关注根据网络内的连接对实体进行分组。让我们看一些例子。在社区检测中，实体根据其在网络内的连接进行分组。引文网络根据研究论文和引用之间的关系进行聚类。在社交网络分析中，个体基于其连接（友谊、通信等）。因此，基于网络图的相似性和聚类方法需要非常不同的聚类方法。参见图 8.8。网络图聚类将在“计算技术”章节中进一步讨论。

![图 8.8 社交网络聚类](img/91137c9ca9c22076d6a8198bb3ca97fa_281_0.png)

# 数据分析实践

> *最先进的数据流聚类。大数据分析（Ghesmoune 等，2016）。*

数据流聚类应用部署在众多领域，包括网络入侵检测、事务流、电话记录、网页点击流、社交流、天气监测等。在数据流中，我们假设数据量巨大且到达速度如此之快，以至于将其存储在传统数据库中以供后续处理是不可行的。因此，如果不实时处理，数据就会丢失。进一步想象，我们假设只能对数据进行少量遍历以生成聚类。这里，CPU 时间和内存都带来了挑战。本文尝试对数据流聚类算法进行全面综述。这在图 8.9 中以图表形式展示。论文讨论了流行的开源流处理平台，如 Spark Streaming、Flink、MOA 和 SAMOA。论文还描述了数据流聚类中的开放挑战——数据隐私、数据多样性、数据真实性、数据摘要/数据采样、分布式流、自主与自诊断，以及结合离线和在线模型。

![图 8.9 流聚类](img/91137c9ca9c22076d6a8198bb3ca97fa_282_0.png)

# 总结

聚类分析是一类用于将对象或案例分组为相对同质组（称为聚类）的技术。每个聚类中的对象往往彼此相似，而与其他聚类中的对象不相似。相似性是根据特征值之间的邻近性计算的。用于聚类的邻近性度量可以是多样的——数值数据使用欧几里得距离，文档相似性使用 Jaccard 距离，字符串比较使用编辑距离，数据通信中的纠错使用汉明距离等。基于密度的聚类和网络图聚类需要不同的度量。

聚类分析存在许多挑战。对于高容量/高维数据，我们需要可扩展的聚类算法。距离度量可以是多样的。常见的聚类算法倾向于在超球体中聚类；然而，聚类具有不规则的形状。现实世界的数据集包含异常值、缺失或噪声数据。我们需要一套全面的相关特征，并具有坚实的理论基础。聚类结果必须是可解释的，并且在实践中可用。

在层次聚类中，对象被分组为聚类树。凝聚层次聚类采用自下而上的方法，逐步将单个对象组合成聚类。另一方面，分裂聚类从整个数据集开始。它迭代地将其划分为多个组，直到每个对象都在单独的聚类中或满足终止条件。树状图（dendrogram）是一种树结构，直观地表示层次聚类过程，说明对象是如何逐步分组的。虽然树状图提供了关于聚类划分的见解，但它缺乏关于聚类空间分布或最佳聚类数量的信息。凝聚聚类采用多种方法，如质心法、连接法和方差法。方差法旨在创建最小化聚类内方差的聚类。

k-means 聚类中使用的距离度量包括顺序阈值、并行阈值和优化划分。划分有多种方法，例如 k-means、k-medoids 和 clarans。在 k-means 算法中，聚类中心计算为聚类中所有对象坐标的算术平均值。因此，它对异常值敏感。可以考虑使用几乎位于中心的实际对象。这样的点称为 medoid，该方法称为 k-medoids 方法。对于大型数据集和众多特征，我们可能使用数据样本而不是整个数据集。CLARANS（基于随机搜索的大规模应用聚类）是在使用样本的成本和有效性之间的权衡。

有几种衡量聚类分析性能的方法。这包括轮廓系数、Calinski-Harabasz 指数等。如果已知真实标签，则可以使用 Fowlkes-mallow 指数、归一化互信息（NMI）、调整互信息（AMI）、V-measure 等指标。

可能被使用。碎石图可用于确定有效聚类数量，其原理基于类内方差与类间方差的比值。

本章探讨了两种流行的聚类分析方法——划分方法和层次方法。实践中还有许多其他方法，例如基于密度的聚类、基于网格的聚类、基于概率模型的聚类、高维数据聚类、大规模数据集聚类、图与网络数据聚类。

# 问题

### 理解题

1.  定义聚类分析
2.  简述聚类分析的应用
3.  如何处理聚类分析中的离群点问题？
4.  CLARANS方法背后的基本原理是什么？
5.  讨论高维数据聚类面临的挑战，并建议解决这些挑战的聚类方法。

简要说明以下概念

6.  层次方法
7.  划分方法
8.  树状图
9.  Fowlkes-Mallow分数
10. 基于密度的方法
11. 基于概率模型的聚类
12. 基于网格的聚类
13. 图与网络数据的聚类
14. 用于大规模数据集聚类的BIRCH算法
15. 聚类分析面临哪些挑战？
16. 在层次聚类和k-means聚类中，如何确定聚类邻近度（距离度量）？
17. 我们如何确定最佳聚类数量？
18. 用一个例子描述k-means聚类算法。
19. 描述聚类分析中使用的各种性能度量。

### 分析题

20. 比较并对比聚类分析与分类。
21. 余弦距离度量是如何工作的？在哪些场景下它有益？
22. 你会在何时使用Jaccard距离？它适用于哪些类型的数据？
23. 你能解释L1和L2距离范数的区别，以及它们在聚类中是如何应用的吗？
24. 你能解释领域知识在应对诸如确定正确聚类数量和选择相关特征等挑战时的关键作用吗？
25. k-medoid方法相对于传统k-means方法有哪些优势，特别是在处理含有离群点和噪声的数据时？
26. CLARANS方法在处理大规模数据集时如何平衡成本和效率？使用数据样本有哪些权衡？
27. 树状图在层次聚类中扮演什么角色？为什么它常与k-means聚类结合使用，以更全面地理解数据结构？
28. 高维数据中的聚类分析挑战与低维数据中的有何不同？可以应用哪些先进技术来应对这些挑战？
29. 在选择“正确”聚类数量时可以考虑哪些标准？层次聚类和非层次方法如何为这一决策做出贡献？
30. 根据你的经验，离群点和噪声数据如何影响聚类算法的选择和聚类结果的质量？你能提供有效处理这些问题的策略吗？
31. 当已知真实标签时，混淆矩阵在评估聚类分析结果中的意义是什么？如何从该矩阵中推导出精确率、召回率、准确率、F1分数和Fowlkes-Mallow指数？
32. 在聚类的背景下，什么是兰德指数？它如何衡量聚类与已知真实标签的相似性？你能解释兰德指数计算中“已知对”和“陌生对”的概念吗？
33. 什么是“碎石图”？它如何帮助确定聚类分析中的最佳聚类数量？是否有解释碎石图的具体指南？
34. 解释特征选择在聚类分析中的重要性。不相关的特征如何影响聚类解决方案的质量？可以采用哪些策略来解决这个问题？
35. 比较基于密度的聚类方法（例如DBSCAN）和基于网格的聚类方法（例如STING）。它们的方法有哪些关键区别？在什么情况下你会为聚类任务选择其中一种而不是另一种？
36. BIRCH和CHAMELEON是为大规模数据集设计的层次聚类方法。解释这两种方法之间的根本区别，以及它们如何处理大规模场景下的聚类。每种方法有哪些权衡？
37. 聚类算法的选择如何影响数据集中聚类的识别？具体来说，k-means算法如何影响聚类形状？K-means和DBSCAN如何处理不同的聚类形状？
38. 图与网络数据的聚类不同于传统的基于属性的聚类。讨论基于图的数据聚类的主要区别和挑战。分享一个网络图聚类带来有意义见解或应用的实例。

### 应用题

39. 简要说明k维空间中的欧几里得距离。计算两点[1, 6, 9]和[2, 4, 8]之间的曼哈顿距离、欧几里得距离和余弦距离。
40. 聚类分析如何应用于商业领域？客户细分有哪些具体用例？
41. 聚类分析如何帮助推荐系统向用户推荐产品或内容？你能举例说明这个过程吗？
42. 聚类分析如何应用于信息检索？在组织和检索信息方面它提供了哪些好处？
43. 基于密度的聚类算法（如DBSCAN）在实践中如何应用？提供一个基于密度的聚类具有价值的真实场景示例，并解释使用这种方法的好处。

## 练习

本节问题基于Seaborn库中的企鹅数据集。选择所有雄性企鹅。基于所有数值特征开发不同的聚类解决方案。

#### 企鹅数据集预处理

```python
import seaborn as sb
d = sb.load_dataset('penguins')
d = d.dropna()
dmales = d[d.sex=='Male']
X = dmales[['bill_length_mm', 'bill_depth_mm', 'flipper_length_mm',
           'body_mass_g']]
y = ground truth on species
```

#### 练习 8.1 树状图

绘制一个树状图。比较具有2-10个聚类的聚类解决方案。

#### 练习 8.2 k-Means

进行K-means聚类，给出2-10个聚类解决方案。在没有真实标签的情况下，比较各种性能分数（轮廓系数、calinski_harabasz指数）。

#### 练习 8.3 Ssw/SSB比率；碎石图；最佳聚类数

对2-10个聚类解决方案进行K-means碎石图分析。根据练习确定最佳聚类数量。解释你的理由。

#### 练习 8.4 与真实标签比较性能分数

进行K-means聚类，给出2到10个聚类解决方案。将各种性能分数与真实标签进行比较。

# 参考文献

Ghesmoune M, Lebbah M, Azzag H (2016) State-of-the-art on clustering data streams. Big Data Analytics, 1(1). https://doi.org/10.1186/s41044-016-0011-3
Halkidi M, Batistakis Y, Vazirgiannis M (2001) On clustering validation techniques. J Intelligent Inform Syst 17(2–3). https://doi.org/10.1023/A:1012801612483
Han J, Micheline Kamber JP (2014) Data mining. concepts and techniques, 3rd edn (The Morgan Kaufmann Series in Data Management Systems). In: Proceedings—2013 international conference on machine intelligence research and advancement, ICMIRA 2013
Malhotra NK (2020) Marketing research an applied orientation, 7th Edn. Pearson Education

# 第9章
## 生存分析

## 学习目标

- 理解生存分析的基本概念。
- 讨论并演示Kaplan–Meier生存估计。
- 讨论并演示用于组间比较的Log Rank检验。
- 讨论并演示Cox比例风险生存模型。
- 演示用于构建简约模型的网格搜索技术。
- 演示用于生存分析的随机森林生存分析模型。
- 说明用于评估生存模型的关键性能指标。

## 概述

本章介绍生存分析的概念和技术。我们还通过一个案例研究，利用本章介绍的各种技术，探讨乳腺癌患者的生存分析。

本章首先深入探讨删失数据和生存模型。随后，通过Kaplan–Meier方法探讨生存估计，并使用log-rank检验进行组间比较。本章随后广泛探讨了多变量生存分析，重点介绍Cox比例风险生存模型。之后，涵盖了构建简洁生存模型的网格搜索方法，进而探讨随机森林生存分析模型。最后，本章研究了生存分析中使用的各种性能指标。

**补充信息** 在线版本包含补充材料，可访问 https://doi.org/10.1007/978-981-99-0353-5_9。

本章首先讨论删失数据与生存模型。随后，探讨用于生存估计的Kaplan–Meier方法以及用于组间比较的对数秩检验。接着，详细讨论使用Cox比例风险生存模型的多变量生存分析。之后，涵盖用于构建简约生存模型的网格搜索技术，并探索随机森林生存分析模型。最后，本章研究生存分析中使用的各种性能指标。

## 定义

AUC：AUC和一致性指数是生存分析中常用的性能指标。AUC是受试者工作特征（ROC）曲线下的面积。AUC值预期介于0.5（随机预测）和1（完美预测）之间。另见ROC。

Brier评分：Brier评分用于评估在给定时间t的生存预测准确性。它表示*观测生存状态与估计生存概率之间距离平方的均值*。其值介于0（最佳）和1（最差）之间。

删失数据。在生存分析中，个体在随访期间可能未经历事件，或者我们可能与其失去联系，或者其可能退出研究。尽管进行了随访，我们可能仍需确定确切的生存时间。这导致数据不完整，称为删失。当我们不知道所研究事件的确切发生时间时，数据称为右删失。类似地，当我们不知道确切的开始时间时，数据称为左删失。当我们拥有一个时间区间而非事件的确切时间时，数据称为区间敏感或区间删失。

一致性指数：一致性指数是模型能够按生存时间正确排序的观测比例，即一致对除以所有可能评估对的总数。一致性指数是AUC的推广，适用于基于单一事件的分类以处理删失数据。

一致对：请参阅一致性指数部分下的定义及示例。

Cox比例风险模型：许多特征影响医疗状况的可能进程——例如，年龄、性别、基因组学、自发生/诊断以来的月数、既往治疗和当前治疗。Cox比例风险模型是一种多变量回归分析模型，用于研究多个数值预测变量和协变量对生存的影响。

Kaplan–Meier生存估计：Kaplan–Meier生存估计是从“生存时间”数据计算得出的简单生存概率估计。

对数秩检验：对数秩检验可用于比较分层协变量间的生存概率分布。

简约模型：简约模型具有最少的参数数量，同时提供良好的解释能力。要构建简约模型，我们需要识别关键特征。

随机森林生存分析：随机森林是决策树的集合，具有单一且聚合的结果。随机森林中的多棵树降低了过拟合的可能性。随机森林生存分析（RSF）用于右删失结果的风险预测。RSF使用多种分裂标准和方法来形成生存树的集成。

ROC：ROC（受试者工作特征曲线）是通过绘制真阳性率（y轴）与假阳性率（x轴）获得的概率分布，描述了分类器在所有分类阈值下的性能。另见AUC。

生存分析：生存分析是对时间和事件的统计研究。感兴趣的事件可能是死亡、康复或任何特定的感兴趣经历。时间是从个体开始随访到事件发生所持续的时间。我们可能不知道确切的生存时间（删失数据），这给分析带来了挑战。

生存函数：生存函数，也称为生存率函数或可靠性函数，给出了一个人存活超过某个指定时间的概率。

## 9.1 引言与概述

生存分析是对时间和事件的统计研究。感兴趣的事件可能是死亡、康复或任何特定的感兴趣经历。让我们以一项医学研究为例。时间是从个体开始随访到事件发生所持续的时间。许多特征影响医疗状况的可能进程——例如，年龄、性别、分级、基因组学（一套全面的遗传信息）、自发生/诊断以来的月数、既往治疗、当前治疗等。个体在随访期间可能未经历事件，或者我们可能与其失去联系，或者其可能退出研究。尽管进行了随访，我们可能不知道确切的生存时间。这些是进行生存分析研究的前提（David and Mitchel 2012）。

### 9.1.1 什么是删失数据？

考虑一个假设的例子——一项为期十二周的癌症受试者研究，如图9.1所示。

x轴显示以周为单位的时间。水平线代表自愿参加研究的受试者。受试者在此期间的不同时间加入研究。我们可以在研究期间跟踪同意参加研究的受试者。在12周的研究结束时，我们知道A和F经历了所研究的事件。他们的生存期是已知的（A—5周，F—4周）。然而，其他人（B、C、D、E）的生存期未知。

在某些情况下，我们可能只获得关于生存时间的部分信息。这个问题称为删失。当我们拥有关于个体生存时间的一些信息，但不知道确切的生存时间时，就会发生删失（David and Mitchel 2012）。让我们看看图9.1中显示的情况。

1.  A和F经历了事件（例如，死亡）。我们知道他们的生存时间（A—5周，F—4周）
2.  C退出了研究，我们与E失去了联系。这意味着C和E已无法进行随访。
3.  B和D在整个研究期间未遇到事件。我们不知道研究期结束后他们发生了什么。
4.  B、C、D和E被称为右删失数据。

请注意，数据也可以是左删失的。例如，假设一名受试者对某种特定疾病检测呈阳性。然而，我们不知道受试者感染该疾病的确切时间，因此我们错过了计算之前的一段时间。此类数据称为左删失。让我们考虑另一种情况，即进行了两次测试。第一次呈阴性，第二次呈阳性。在这种情况下，我们有一个时间区间，受试者在此期间感染了疾病。此类数据称为区间敏感数据。

在我们的教程中，我们只处理右删失数据。我们的数据主要由一组观测值（X，Y）组成。X是一组影响预后的特征——例如，年龄、性别、分级、基因组学；Y是一个元组（是否死亡—True/False，生存期）。例如，参见表9.1和图9.2。

### 表9.1 退伍军人肺癌生存数据

| X：6个特征（DataFrame） | Y：生存数据（结构化数组） |
|---|---|
| Age_yrs Celltype Prior_therapy Treatment | (Status, Survival-days) |
| 69.0 squamous ... no standard | ( True, 72.) |
| 64.0 squamous ... yes standard | ( True, 411.) |
| 38.0 squamous ... no standard | ( True, 228.) |
| ... ... ... ... ... | ... |
| 67.0 large ... yes test | ( True, 231.) |
| 65.0 large ... no test | ( False, 182.) |
| 37.0 large ... no test | ( True, 49.) |

### 9.1.2 生存分析的目标

生存分析的主要目标是：

1.  从生存数据中估计和解释生存函数和/或风险函数。
2.  评估解释变量与生存时间的关系。
3.  构建生存模型。

### 生存函数

生存函数S(t)，也称为生存率函数或可靠性函数，给出了一个人存活超过某个指定时间t的概率。见图9.2a。

$S(t) = P(T > t)$

(a) KM生存概率，随时间变化

(b) 不同治疗下的生存

图9.2 Kaplan–Meier生存概率——退伍军人肺癌

## 风险函数

假设‘t’是一个连续变量，f(t)是事件在时间t发生的概率。累积分布函数F(t)给出了事件在持续时间t内已经发生的概率。

$$F(t) = P\{T \leq t\}$$

$$S(t) = P(T > t)$$

$$= 1 - F(t)$$

$$= \int_{t}^{\infty} f(x)dx$$

风险函数h(t)给出了在个体存活到时间‘t’的条件下，事件在单位时间内发生的**瞬时潜在概率**（David and Mitchel 2012）。

$$h(t) = \lim_{dt \to 0} \left( P\left( t \leq T < t + \frac{dt}{T \geq t} \right) \right) / dt$$

这里的分子是事件在区间[t, t+dt]内发生的条件概率，前提是事件在之前未发生。分母是区间‘dt’的宽度。风险函数也被称为条件失效率、条件死亡率或瞬时失效率。它提供了事件发生的概率。

累积风险函数计算如下：

$$H(t) = \int_{0}^{t} h(u)du$$

生存函数与风险函数之间的关系可以表示为：

$$S(t) = \exp\left( -\int_{0}^{t} h(u)du \right)$$

## 生存分析模型

Kaplan–Meier估计量是一种非参数方法，用于根据观测数据估计生存函数。它被用于可视化和分析随时间变化的累积生存概率，从而深入了解生存概率在整个研究期间的变化情况。

对数秩检验是一种非参数检验，用于比较两个或多个组的生存曲线。它有助于确定不同组之间的生存概率是否存在显著差异，使其成为评估不同治疗或干预措施有效性的宝贵工具。例如，要比较接受‘标准治疗’和接受‘试验治疗’的受试者的生存概率——参见图9.2b。

Cox比例风险回归模型是一种半参数方法，用于评估多个协变量对生存的影响。它允许同时检查数值预测因子和已知协变量，提供风险比来量化风险随预测因子变化而变化的程度。例如，当研究人员希望同时评估数值预测因子（如血压）和已知协变量（如年龄、性别、癌症分级）对生存的影响时，通常采用Cox比例风险回归模型。它提供风险比，表明风险（事件发生的风险）随预测因子每变化一个单位而如何变化。

RSF（随机生存森林）是一种集成学习方法，它结合多个决策树来提供全面且聚合的预测。在处理同时包含数值和分类预测因子的数据集时，它非常有益。RSF功能多样，能够将分类和回归模型整合到生存分析框架中。

人工神经网络模型，如Cox-NNET，已在生物医学领域得到应用，特别是在成像分析和患者预后预测等任务中。Cox-NNET专门设计用于使用高通量转录组学数据预测患者预后。它已证明其性能与传统方法（如Cox比例风险回归方法和随机森林生存方法）相当或更优。源代码可在GitHub上获取（Ching et al. 2018）。

### 9.1.3 生存分析案例研究

生存分析软件包的安装是一个简单的一步过程。如有必要，请查阅（Sundararajan 2023）获取软件包安装说明。此外，软件包ELI5在随机森林教程中使用——请查阅上述URL获取安装说明。

对乳腺癌患者进行了一项生存分析研究，以预测远处转移（dm）。远处转移是指癌症从原发器官扩散到远处器官/淋巴结。抽样框架是报告为淋巴结阴性（N-）状况的乳腺癌患者。抽样规模为198例。测量包括76个基因特征（预后）和四个额外参数：年龄、雌激素受体、分级和大小。更多细节，请参见第1.6节。在本研究中，终点是远处转移的存在，有51名患者（25.8%）发生了远处转移。我们将使用上述数据集进行本章的所有教程。

## 9.2 Kaplan–Meier生存估计

简单的生存概率估计可以从‘生存时间’数据中计算得出，考虑已知生存时间的受试者，例如在研究期间死亡的个体，如表9.2中的‘乳腺癌转移生存数据’所示。列“Y：生存数据（转移天数）”的形式是一组元组(e.tdm, t.tdm)，每个元组代表一个受试者。让我们关注所有状态(e.tdm)=True的受试者。

超过时间t的简单生存估计，$\hat{S}(t)$，推导如下。
设 $S(t) = P(T > t)$
= 超过(t)存活的患者数/患者总数。

Kaplan–Meier生存估计可用于计算和绘制观测到的生存概率。Kaplan–Meier生存概率在失效时间$t_f$处的一般公式如下所示（David and Mitchel 2012）。

$$\hat{S}(t_f) = \hat{S}(t_{f-1})\hat{P}(T > t_f | T \geq t_f)$$

这里，$\hat{P}(T > t_f | T \geq t_f)$是存活超过时间$t_f$的条件概率，$\hat{S}(t_{f-1})$表示通过前$f-1$次失效的所有条件生存概率的乘积。这可以表示为，

$$\hat{S}(t_{f-1}) = \prod_{i=1}^{f-1} \hat{P}(T > t_i | T \geq t_i)$$

表9.2 乳腺癌转移生存——数据样本

| X：76个基因特征 + 4个其他特征（DataFrame） | Y：生存数据（转移天数） |
| :--- | :--- |
| X200726_at X200965_s_at ... 分级 大小 | (e.tdm, t.tdm) |
| 10.926361 8.962608 ... 低分化 3.0 | ( True, 723.) |
| ... | ... |
| 11.939616 9.615587 ... 高分化 2.5 | (False, 2225.) |
| 11.848449 10.528911 ... 中分化 1.2 | (False, 2722.) |
| 11.425778 9.901486 ... 低分化 2.5 | (False, 1781.) |

### 教程9.1 BC案例 - Kaplan-Meier生存估计

对乳腺癌患者进行Kaplan-Meier生存估计建模，以预测远处转移（dm）。我们可以使用以下命令安装scikit-survival包并解决任何软件包安装问题：!pip install scikit-survival 参考：(Sundararajan 2023)

### 教程9.1.1 安装软件包 / 解决问题 / 设置数据

```
!pip install scikit-survival
import matplotlib.pyplot as plt
```

加载生存分析库

```
from sksurv.datasets import load_breast_cancer
from sksurv.nonparametric import kaplan_meier_estimator
```

加载乳腺癌数据

```
X, Y = load_breast_cancer()
```

X是一组80个特征，Y是生存时间

```
Y.dtype  # [('e.tdm', '?'), ('t.tdm', '<f8')]
```

e.tdm：布尔值；True：表示已发生转移
t.tdm：到远处转移的时间（天）（参见数据描述）

### 教程9.1.2 构建KM模型；绘制KM模型

计算生存时间及相关概率

```
time, prob = kaplan_meier_estimator(Y['e.tdm'], Y['t.tdm'])
```

```
plt.rcParams['font.size'] = '14'
plt.plot(time, prob)
plt.title('Kaplan-Meier Survival Probability ')
plt.ylabel('Probability of Survival S(t) ->')
plt.xlabel('Time in Days')
```

参见图9-3：Kaplan Meier生存概率...

### 教程9.1.3 比较不同‘er’类型下的生存情况

er是雌激素受体：分类标签（阳性，阴性）

```
X['er'].value_counts() # 阳性病例：134；阴性病例：64
```

首先绘制er阳性病例的估计值

```
Filter = (X['er'] == 'positive')
time, prob = kaplan_meier_estimator(Y['e.tdm'][Filter],
    Y['t.tdm'][Filter])
```

## 9.3 对数秩检验与Cox比例风险模型

本节我们将探讨用于比较两个或多个独立组（例如，癌症分级为I级、II级或III级的受试者）的对数秩检验。随后，我们将详细讨论使用Cox比例风险生存模型进行多变量生存分析。

### 9.3.1 用于组间比较的对数秩检验

图9.5展示了我们案例研究中分类变量的分层情况。ER雌激素受体特征可分为两类：ER阳性和ER阴性。同样，癌症分级可分为三类——中分化、低分化和高分化。

有多种检验可用于比较独立组间的生存情况，其中对数秩检验是一种特别流行的选择。该检验用于比较不同参与者组之间的生存概率分布。例如，我们可能想要比较按图9.5中所示的某个协变量分层的组。另一种场景可能是在具有生存结局的临床试验中，目标是比较接受新药的参与者与接受标准治疗的参与者的生存时间。

图9.2b说明，首先使用Kaplan-Meier方法为每组分别估计生存曲线，然后使用对数秩检验进行比较。计算对数秩检验的一种常用方法与卡方检验统计量（χ²）密切相关。该方法比较随访期间每个时间点的观察事件数与预期事件数。虽然此处未提供详细推导过程（David and Mitchel 2012），但零假设和公式总结如下。

零假设（H₀）：两个或多个独立组之间的生存情况没有差异。

$$\chi^2 = \sum \frac{(\sum O - \sum E)^2}{\sum E}$$

其中，
$\sum O$ 是随时间 $t$ 的观察事件数
$\sum E$ 是随时间 $t$ 的预期事件数

### 9.3.2 Cox比例风险生存模型

当我们考虑年龄、性别、分级、基因组学等分类协变量以及血压等数值预测变量的影响时，生存估计的准确性会提高。Cox比例风险模型或Cox回归模型是一种多变量参数模型，它提供了一种在存在多个数值预测变量和协变量的情况下估计生存的方法。

该模型评估了多个特征（$X_1 \dots X_k$）对风险生存的影响。它使我们能够检查这些特征如何影响特定时间点特定事件（例如，死亡）发生的速率。这个速率通常被称为风险率。Cox PH模型公式可以表示为（David and Mitchel 2012）：

$$h(t) = h_0(t) * \exp(B_1X_1 + B_2X_2 + \dots + B_kX_k)$$

其中：

- $t$ 代表生存时间，
- $h(t)$ 是由一组 $k$ 个特征（$X_1, X_2, \dots X_k$）决定的风险函数
- 系数（$B_1, B_2, \dots, B_k$）衡量特征的影响。
- $h_0$ 称为基线风险。它对应于协变量 $X_i$ 的影响设为零时的风险率

指数部分 $B_1X_1 + B_2X_2 + \dots + B_kX_k$ 是 $k$ 个特征的线性回归。

指数量 $\exp(B_i)$ 被称为风险比（HR）。$B_i>0$ 意味着 $\exp(B_i)>1$，这反过来意味着 HR>1。以下规则确保：

- HR = 1 意味着对风险 h(t) 无影响
- HR > 1 意味着风险 h(t) 增加
- HR < 1 意味着风险 h(t) 减少

## 教程 9.3 乳腺癌案例 - Cox比例风险模型

考虑我们关于乳腺癌患者预测远处转移（dm）的案例研究。请执行以下操作：

1.  建模生存时间估计，考虑协变量的影响。
2.  计算对数风险比（HR），并解释它们。
3.  计算协变量与生存时间的双变量影响并解释它们。

### 教程 9.3.1 乳腺癌案例 - 数据设置

```python
!pip install scikit-survival
import pandas as pd
import numpy as np
```

加载生存分析库

```python
from sksurv.linear_model import CoxPHSurvivalAnalysis
from sksurv.preprocessing import OneHotEncoder
from sksurv.datasets import load_breast_cancer
```

加载乳腺癌数据

```python
X, Y = load_breast_cancer()
```

'er' 和 'grade' 是分类变量。使用独热编码（OHE）将它们转换为数值型。参见表9-3：变量 'grade' 的独热编码

```python
Xn = OneHotEncoder().fit_transform(X)
```

### 教程 9.3.2 乳腺癌案例 - 拟合Cox PH生存模型

```python
estimator = CoxPHSurvivalAnalysis()
estimator.fit(Xn, Y)
# 检查模型得分
estimator.score(Xn, Y) # 0.950
```

### 教程 9.3.3 对数风险比

```python
B = pd.DataFrame()
B['variable'] = Xn.columns
B['log_hazard_ratio'] = estimator.coef_ # 系数
print(B)
```

| 变量 | 对数风险比 | 解释 |
|---|---|---|
| 0 | X200726_at | -4.034343 | 降低 HR |
| 1 | X200965_s_at | 0.702673 | 降低 HR |
| ... | ... | ... |
| 77 | er=positive | -2.429159 | 降低 HR |
| 78 | grade=intermediate | 4.932327 | 增加 HR |
| 79 | grade=poorly differentiated | 3.362598 | 增加 HR |
| 80 | grade=unknown | -16.889889 | 未解释 |
| 81 | size | 0.804356 | 未解释 |
| [82 行 x 2 列] | | |

解释对数风险比：

- LHR = 1 意味着对风险 h(t) 无影响
- LHR > 1 意味着风险 h(t) 增加
- LHR < 1 意味着风险 h(t) 减少

研究人员必须根据理论和实践见解来解释结果。grade=unknown 具有负的 HR。其影响未知，因此留待研究人员解释。同样，说 size 降低了影响可能是不正确的。因此，我们跳过解释，因为它超出了本教程的范围。对数风险比指示了特征的影响。然而，这个度量并非无偏，因为特征可能表现出多重共线性。

### 教程 9.3.4 特征排序

定义一个函数，每次仅考虑一个特征来拟合并评分生存情况

```python
def RankFeatures(X, Y):
    FeatureCount = X.shape[1]
    scores = np.empty(FeatureCount)
    survival_model = CoxPHSurvivalAnalysis()
    for j in range(FeatureCount):
        X_j = X[:, j:j+1] # 考虑第 j 列（一个特征）
        survival_model.fit(X_j, Y)
        scores[j] = survival_model.score(X_j, Y)
    return scores
```

使用独热编码，将分类变量转换为数值变量

```python
Xn = OneHotEncoder().fit_transform(X)
```

使用我们定义的 RankFeatures 函数计算特征得分

```python
feature_scores = RankFeatures(Xn.values, Y)
```

显示得分

```python
pd.Series(feature_scores, index=Xn.columns).sort_values(ascending = False)
```

特征排序如下：

- X202240_at                0.659134
- X218883_s_at              0.647393
- X203306_s_at              0.644363
- X204014_at                0.633506
- size                      0.626373
- ...
- X218914_at                0.501704
- X217815_at                0.493498
- X221344_at                0.492110
- X205848_at                0.491983
- grade=intermediate        0.478412

长度：82，数据类型：float64

## 9.4 生存分析的简约模型

简约模型具有最少的参数数量，同时提供良好的解释力。自然地，参数的减少会导致维度降低和数据缩减。要构建一个简约模型，我们需要识别关键特征。然而，当特征数量很高时，这将是一项艰巨的任务。有多种特征选择方法（表9.3）：

-   使用Cox比例风险模型对特征进行排序和选择。
-   网格搜索。
-   随机生存森林模型。

上一节讨论了使用Cox比例风险模型进行特征选择。接下来我们将探讨网格搜索和随机生存森林模型。

### 9.4.1 使用网格搜索构建简约模型

上一节讨论了使用Cox比例风险模型进行特征选择。我们应该从特征排名列表中选择多少个变量来构建简约模型？scikit-learn软件库通过“网格搜索”提供了解决方案。

**表9.3 变量‘grade’的独热编码**

| 原始变量 | OHE | 重新编码为3个变量 |
| :--- | :--- | :--- |
| | | grade=中等分化 | grade=低分化 | grade=未知 |
| 高分化 | 000 | 0 | 0 | 0 |
| 未知 | 001 | 0 | 0 | 1 |
| 低分化 | 010 | 0 | 1 | 0 |
| 中等分化 | 100 | 1 | 0 | 0 |

### SelectKBest 参数

参数`SelectKBest`基于单变量统计检验返回k个最佳特征，并丢弃所有其他特征。请注意，对于特征选择，可以在SelectKBest中使用不同的方法。例如，SelectKBest (chi2, k=20)意味着使用卡方检验对特征进行排序，并将选择20个特征。

在本教程中，我们定义了函数`RankFeatures`。该函数使用Cox回归检验对每个特征与生存时间进行评分，一次一个特征。在估计之前，我们在管道中使用`SelectKBest`作为预处理步骤。

### 教程 9.4.1 乳腺癌案例 - 网格搜索构建简约模型

#### 设置数据和库

```python
from sksurv.datasets import load_breast_cancer
X, Y = load_breast_cancer()
from sklearn.model_selection import GridSearchCV, KFold
from sklearn.pipeline import Pipeline
from sksurv.preprocessing import OneHotEncoder
from sksurv.linear_model import CoxPHSurvivalAnalysis
from sklearn.feature_selection import SelectKBest
import numpy as np
import pandas as pd
```

#### 网格搜索最佳特征

对每个特征$X_i$逐一执行Cox回归，与生存时间进行比较。由此产生的一致性指数（survival_model.score）表示该特征的排名。

定义一个函数对给定的特征集$\{X_i \mid i=1 \text{ to } n\}$进行排序

```python
def RankFeatures(X, Y):
    FeatureCount = X.shape[1]    # 本教程中有82个特征
    scores = np.empty(FeatureCount)  # 82个C-index的占位符

    # Cox比例风险模型
    survival_model = CoxPHSurvivalAnalysis()
    for j in range(FeatureCount):
        Xj = X[:, j:j+1] # 一次选择一个特征（列）

    # 对选定的特征与生存时间执行Cox回归
        survival_model.fit(Xj, Y)

    # 保存上面计算的C-index（选定特征 vs 生存时间）
        scores[j] = survival_model.score(Xj, Y)
    return scores
```

```python
# 设置处理管道
# 参数SelectKBest在前面的章节中描述
pipe = Pipeline([('encode', OneHotEncoder()),
                ('select', SelectKBest(RankFeatures)),
                ('model',  CoxPHSurvivalAnalysis())])
```

*** 非常重要 ***
如果我们决定探索所有82个特征和协变量，计算成本将非常高。为了演示，让我们考虑最多61个特征，我们将从中筛选出更少的关键特征。

```python
feature_set = np.arange(1, 61) # 考虑1到60个特征
param_grid = {'select__k': feature_set}
```

设置5折交叉验证并打乱数据

```python
KF  = KFold(n_splits=5, random_state=1, shuffle=True)
```

设置网格搜索参数

```python
gcv = GridSearchCV(pipe,
                  param_grid,
                  cv = KF,
                  return_train_score = True)
```

执行网格搜索，特征集从1变化到60

```python
gcv.fit(X, Y)
```

显示网格搜索结果

检查选择了多少个特征。

```python
gcv.best_params_ #  {'select__k': 47}  # 选择了47个特征/协变量
gcv.best_score_ #  0.705              # 测试分数
```

根据测试数据对结果进行排序

```python
Test_Results = pd.DataFrame(gcv.cv_results_).sort_values(by='mean_test_score',
                                                    ascending=False)
```

打印测试结果

```python
Test_Results[['param_select__k','params',
'mean_test_score','mean_train_score']]
```

最佳测试分数为（0.705492），选择了47个特征。

| param_select__k | params | mean_test_score | mean_train_score |
| :--- | :--- | :--- | :--- |
| 46 | 47 | {'select__k': 47} | 0.705492 | 0.908115 |
| 47 | 48 | {'select__k': 48} | 0.698546 | 0.911145 |
| 45 | 46 | {'select__k': 46} | 0.697641 | 0.905013 |
| 42 | 43 | {'select__k': 43} | 0.694297 | 0.895746 |
| .. | | | |
| 0 | 1 | {'select__k': 1} | 0.610806 | 0.667295 |
| 56 | 57 | {'select__k': 57} | NaN | |
| 57 | 58 | {'select__k': 58} | NaN | |

对训练结果进行排序

```python
Train_Results = pd.DataFrame(gcv.cv_results_).sort_values(by='mean_train_score', ascending=False)
```

打印训练结果

```python
Train_Results[['param_select__k', 'params', 'mean_test_score','mean_train_score']]
```

最佳训练分数为（0.953682），选择了59个特征。

| param_select__k | params | mean_test_score | mean_train_score |
|---|---|---|---|
| 58 | 59 {'select__k': 59} | 0.659351 | 0.953682 |
| 59 | 60 {'select__k': 60} | 0.650626 | 0.952504 |
| ... | ... | ... | ... |
| 0 | 1 {'select__k': 1} | 0.610806 | 0.667295 |
| 56 | 57 {'select__k': 57} | NaN | NaN |
| 57 | 58 {'select__k': 58} | NaN | NaN |

#### 使用选定的模型参数运行模型

使用选定的参数，在整个数据集上运行模型。

```python
pipe.set_params(**gcv.best_params_)
pipe.fit(X, Y)
```

从‘pipe’中提取特征及其分数

```python
OHE, KBest, CoxPH = [s[1] for s in pipe.steps]
```

检查变量OHE、KBest和CoxPH的内容

```python
OHE       # OneHotEncoder()
KBest     # SelectKBest(k=47, score_func=<function RankFeatures>)
CoxPH     # CoxPHSurvivalAnalysis()
```

格式化并打印特征及其分数

```python
pd.Series(CoxPH.coef_, index=OHE.encoded_columns_[KBest.get_support()])
```

| 特征 (47) | 分数 |
|---|---|
| X200965_s_at | 0.400214 |
| X201091_s_at | -0.311317 |
| X201288_at | -0.025255 |
| X201368_at | -0.274931 |
| X201663_s_at | 1.520212 |
| X201664_s_at | -0.798827 |
| X202239_at | -0.534744 |
| X202240_at | 1.097430 |
| X202418_at | 0.045413 |
| X202687_s_at | -0.396493 |
| .. | ... |
| er=positive | -2.742841 |
| grade=poorly differentiated | -0.050478 |
| size | 0.112297 |

网格搜索模型参数解读：

1.  模型中选择的特征数量：47
2.  选定的特征及其系数如上所列
3.  最佳训练分数：0.908

### 9.4.2 随机生存森林模型

正如我们在第9.5节中讨论的，简约模型是具有最少参数数量并提供良好解释力的模型。为此，可以使用以下方法——使用Cox比例风险模型对特征进行排序和选择、网格搜索以及随机生存森林模型。在本节中，我们将讨论随机生存森林模型。本节介绍基本概念，然后是一个教程。

#### 随机生存森林

随机生存森林（RSF）是决策树的集成，提供单一的聚合结果（James等人，2021）。随机森林在第11.6.5节——集成方法中讨论。随机森林中的多棵树降低了过拟合的可能性。RSF用于生物医学研究、金融等多个领域中右删失结果的风险预测。

RSF可以使用分类和回归模型。有几种分裂标准可用于将节点分裂为子树，最流行的是对数秩检验（见第9.4节）。为了评估RSF模型的预测准确性，我们可以使用Harrell的一致性指数（或C-index）。正如我们所讨论的，一致性指数定义为预测和结果一致的所有可比对的比例（有关进一步描述，请查看关于一致性指数的部分）。随机生存森林分析试图通过采用以下措施来确保单棵树之间不相关：

-   在原始训练数据的不同自助样本上构建每棵树。
-   在每个节点，仅对随机选择的特征子集和阈值评估分裂标准。

预测是通过聚合集成中单棵树的预测形成的。分裂标准基于对数秩检验。

#### 排列重要性

为了对特征进行排序，我们可以使用基于排列的方法。这涉及一次移除一个特征，并测量模型分数（R平方，F1）的降低。移除每个特征后，我们是否应该在整个数据集上训练算法？这是昂贵的。相反，我们可以只考虑测试数据集，如下所述。取测试数据集。用随机噪声替换选定的特征。使用原始模型计算分数。

## 软件包

在处理具有大量特征的大型数据集时，控制树生长和剪枝参数的默认值至关重要，因为它们决定了处理复杂度。RandomSurvivalForest 模块目前正在开发中，预计将提供更多功能。例如，目前尚无参数可用于限制树的深度或对特征进行排序。

以下列出了一些对研究人员可能重要的参数：

- n_estimators（整数，默认值：100）—森林中树的数量。
- max_depth（整数，默认值：None）—树的最大深度。如果为 None，则节点会持续扩展，直到所有叶子节点都是纯的（所有样本属于同一类别），或者直到所有叶子节点的样本数少于‘min_samples_split’。
- min_samples_split（默认值：6）：样本数多于此参数的节点将成为分裂的候选节点。该值也可以作为样本数量的分数给出。
- minimum sample size（默认值：3）：仅当节点分裂后在左右分支中至少留下‘min_samples_leaf’个样本时，才会考虑该分裂。这会影响模型的正则化，尤其是在回归中。该值也可以作为样本数量的分数给出。
- 将参数 random_state 设置为特定整数有助于在重复试验中重现结果（图 9.7）。

## 教程 9.4.2 BC 案例 - 随机森林生存分析（RFS）模型

注意：本随机森林生存分析教程在 Google Colab 中运行。对于 RFS，请安装 scikit-survival（`!pip install scikit-survival`）。安装 eli5（`!pip install eli5`）用于特征排序。如果遇到问题，请“重启并运行”Colab。

## 教程 9.4.2.1 数据设置

```
!pip install scikit-survival
load dataset
    from sksurv.datasets import load_breast_cancer
    X, Y = load_breast_cancer()

import libraries
    from sksurv.preprocessing import OneHotEncoder
    from sksurv.ensemble import RandomSurvivalForest
    import matplotlib.pyplot as plt

Recode Covariate Categories using OHE
    X = OneHotEncoder().fit_transform(X)
    random_state_chosen = 20
```

## 教程 9.4.2.2 构建和测试 RFS 模型

设计随机森林模型

```
RFS = RandomSurvivalForest(n_estimators=256,
    min_samples_split=4,
    min_samples_leaf=2,
    max_features="sqrt",
    n_jobs=-1,
    random_state = random_state_chosen)
```

拟合随机森林模型

```
RFS.fit(X, Y)
```

检查随机森林模型在整个数据集上的得分

```
print(RFS.score(X, Y)) # 0.9760
```

## 教程 9.4.2.3 生存预测 - 绘图

选择前 4 个受试者（第 0,1,2,3 行）

```
X_test_sel = X[0:4]
```

预测所选受试者的生存概率分布

```
surv = RFS.predict_survival_function(X_test_sel, return_array=True)
```

绘制 4 个选定受试者的生存概率分布图

```
ls=['solid','dashed','dashdot','dotted']
i=0
for i, s in enumerate(surv):
    plt.step(RFS.event_times_, s, where="post",
    label=str(i),linestyle=ls[i])
    i+=1
plt.title ('Random Forest Survival Prob.- 4 Test Cases', fontsize = 14)
plt.ylabel('probability of survival S(t) ->', fontsize = 14)
plt.xlabel('time (days) -> ∞', fontsize = 14)
plt.legend()
plt.grid(True)
plt.legend(loc='best')
```

参见图 9-6：4 个受试者的曲线下面积。AUC 在第 9.5 节讨论。

## 教程 9.4.2.4 特征排序

按照教程 9.4.1 数据设置设置数据/库。
按照教程 9.4.2 构建和测试 RFS 模型构建和测试 RFS 模型。

安装 eli5：

我们将使用模块‘Permutation Importance’通过测量特征进入或退出对模型得分的影响来计算特征重要性。请注意，此方法类似于逐步回归方法。

292

9 生存分析

图 9.6 4 个受试者 {0, 1, 2, 3} 的曲线下面积

![](img/91137c9ca9c22076d6a8198bb3ca97fa_309_0.png)

图 9.7 ROC 曲线—TPR 与 FPR

![](img/91137c9ca9c22076d6a8198bb3ca97fa_309_1.png)

```
import eli5
from eli5.sklearn import PermutationImportance

features_list = list(X.columns)

Score the features:
perm = PermutationImportance(RFS, n_iter=15, random_state=0)
perm.fit(X, Y)
eli5.show_weights(perm, feature_names=features_list)
```

特征排序列表：
0.0254 ± 0.0499 X202240_at
0.0233 ± 0.0386 X204014_at
0.0183 ± 0.0181 X203306_s_at
0.0178 ± 0.0408 X219724_s_at
0.0058 ± 0.0275 X218883_s_at
0.0054 ± 0.0032 X203391_at
0.0036 ± 0.0036 X207118_s_at
0.0030 ± 0.0079 X201663_s_at
0.0030 ± 0.0106 X208180_s_at
0.0018 ± 0.0049 X204888_s_at
0.0018 ± 0.0034 X212014_x_at
0.0015 ± 0.0024 X220886_at
0.0015 ± 0.0122 X221882_s_at
0.0015 ± 0.0030 X221344_at
0.0012 ± 0.0040 X210028_s_at
0.0010 ± 0.0030 X212567_s_at
0.0010 ± 0.0044 X221816_s_at
0.0008 ± 0.0090 X221916_at
0.0008 ± 0.0082 X211040_x_at
0.0008 ± 0.0035 X201664_at
... 还有 62 个 ...

## 9.5 性能指标

生存分析中使用的一些性能指标如下所列。我们将在后续章节中讨论它们。

- 常用指标：敏感性、特异性、PPV、NPV、准确率
- Brier 分数
- 受试者工作特征（ROC）曲线、ROC 曲线下面积（AUC）
- 一致性指数（C-Index）。

## 9.5.1 基于结果计数的得分

性能度量，包括敏感性、特异性、PPV、NPV 和准确率，如表 9.4 所示。我们在分类章节中讨论了这些度量的基本概念。AUC 和一致性指数提供了判断模型拟合优度的判别性能指标。通过纳入右删失数据的约束，它们可以扩展到生存分析模型。我们将在后续章节中讨论这一点。

## 9.5.2 Brier 分数

**Brier 分数**用于评估在给定时间 t 的生存预测的准确性。它代表*观测生存状态与估计生存概率之间平方距离的平均值*。其值介于 0（最佳）和 1（最差）之间。**Brier 分数可以表示为**。

```
$$B(t) = \frac{1}{N} \sum_{i=1}^{N} (f_e - f_o)^2$$
```

其中，
$f_o$ 是观测到的生存状态
$f_e$ 是由某个模型估计的生存概率
$N$ 是观测总数

## 9.5.3 曲线下面积（ROC, AUC）

ROC 曲线下面积（AUC）和一致性指数提供了判断模型拟合优度的判别性能指标。通过纳入右删失数据的约束，它们可以扩展到生存分析模型（James 等人，2021）。

ROC（受试者工作特征曲线）是通过绘制真阳性率（y 轴）与假阳性率（x 轴）获得的概率分布，描述了分类器在所有分类阈值下的性能（参见第 11.6.6 节）。AUC 是 ROC 曲线下的面积。AUC 值预期介于 0.5（随机预测）和 1（完美预测）之间。在图 9.7 中，AUC = 0.79。这意味着模型的准确率为 79%。

从表 9.4 可以看出，

**敏感性** = 真阳性率（**TPR**） = 召回率 = TP / (TP + FN)

特异性 = 真阴性率 = TN / (TN + FP)

**1–特异性** = 1 – [TN / (TN + FP)]
= [(TN + FP)–TN]/ (TN + FP)
= FP / (TN + FP)
= 假阳性率（**FPR**）

表 9.4 分类模型的性能测量

| | | 预测标签 | |
|---|---|---|---|
| | | 1 | 0 |
| 观测标签 | 1 | 真阳性 (TP) | 假阴性 (FN) | 敏感性、召回率、命中率、真阳性率 (TPR) = TP/(TP + FN) |
| | 0 | 假阳性 (FP) | 真阴性 (TN) | 假阳性率 (FPR) =FP/(TN+FP) 特异性、选择性、真阴性率 (TNR) =TN/(TN+FP) |
| | | 精确度、阳性预测值 (PPV) = TP/(TP+FP) | 假阳性率 (FPR) = FP/(TN+FP) | 准确率 = (TP+TN)/(TP+TN+FP+FN) |

通过将敏感性（真阳性率）和特异性（真阴性率）定义为时间依赖性度量，并将数据视为右删失数据，ROC 曲线和 AUC 可以扩展到生存数据。假设累积病例为在时间 t（ti ≤ t）之前经历事件的所有个体数量，动态病例为 ti>t 的个体。相应的“累积-动态”AUC 统计量显示了模型在区分在给定时间（ti ≤ t）遇到事件的受试者与之后（ti>t）遇到事件的受试者方面的拟合优度。

scikit-learn 软件模块 sksurv.metrics.cumulative_dynamic_auc 提供了右删失时间-事件数据的累积/动态 AUC 估计。Uno 基于逆概率加权开发了删失对的一致性指数估计量。给定第 i 个受试者风险评分的估计量 $\hat{f}(X_i)$，时间 t 的累积/动态 AUC 可以使用特征的“删失逆概率加权”（IPCW）来定义。详情请参考（Brentnall 和 Cuzick 2018）。我们的教程将使用使用 Kaplan–Meier 估计器计算的 IPCW。假设删失是随机的。仅考虑时间，不考虑特征集。要估计 IPCW，需要访问训练数据的生存时间。因此，请检查并确保测试数据的生存时间在训练数据的生存时间范围内。否则，系统将抛出上述错误。

## 9.5.4 一致性指数

与 AUC 类似，一致性指数或 C-Index 也提供了判断模型拟合优度的判别性能指标。通过纳入右删失数据的约束，它们可以扩展到生存分析模型。

下面显示了一个手动识别一致性对的示例。表 9.5 显示了六行病例的生存数据。289 天后（$X_{i1}$）和 404 天后（$X_{i2}$）的生存概率分别显示在第二列和第三列。

让我们将病例 1（$X_1$）与其他病例（$X_i$, i = 1, 2, 3, 4, 5, 6）进行比较。如果两个病例的生存概率随时间增加或减少，则这两个病例称为一致性对。如果病例在时间点一和时间点二的概率都匹配，则这两个病例称为平局对。否则，这些病例构成不一致对。计算如表 9.6 所示。从表 9.6 中，我们观察到 $\{X_1, X_2\}$ 构成一个一致性对，因为它们的生存概率随时间增加。$\{X_1, X_3\}$ 也是一致性对，因为它们的生存概率随时间减少。$\{X_1, X_6\}$ 是平局对，因为它们的概率完全相同。$\{X_1, X_4\}$、$\{X_1, X_5\}$ 是不一致对。

一致性指数定义为模型能够按生存时间正确排序的观测值的比例。这可以表示为，

一致性指数 = 一致性对 / 可能的评估对总数
= 一致性对 / (一致性对 + 不一致对)

## 表 9.5 CI——六个案例在两个时间段内生存概率的比较

| 案例 X_i | 生存概率 | |
| :--- | :--- | :--- |
| | 289天后 (X_i1) | 404天后 (X_i2) |
| 1 | 0.97 | 0.94 |
| 2 | 0.99 | 0.96 |
| 3 | 0.96 | 0.92 |
| 4 | 0.95 | 0.95 |
| 5 | 0.98 | 0.93 |
| 6 | 0.97 | 0.94 |

## 表 9.6 CI——5对案例一致性调查

将案例1 (X1) 与其他案例 (Xi, i=2, 3, 4, 5, 6) 进行比较

| | X11–Xi1 | X12–Xi2 | X11–Xi1 和 X12–Xi2 是否同号？ |
| :--- | :--- | :--- | :--- |
| X1 对比 X2 | 0.97–0.99= −0.02 | 0.94–0.96= −0.02 | 是。一致对 |
| X1 对比 X3 | 0.97–0.96= 0.01 | 0.94–0.92= 0.02 | 是。一致对 |
| X1 对比 X4 | 0.97–0.95= 0.02 | 0.94–0.95= −0.01 | 否。不一致对 |
| X1 对比 X5 | 0.97–0.98= −0.01 | 0.94–0.93= 0.01 | 否。不一致对 |
| X1 对比 X6 | 0.97–0.97= 0 | 0.94–0.94= 0 | 结合对 |

一致性指数计算可以扩展到生存分析以处理删失数据，方法是将敏感性和特异性定义为时间依赖性度量。该指数根据个体风险评分提供了可靠的生存时间排序。该指数也称为Harrell's C指数，或简称C指数。一致性指数是ROC曲线下面积（AUC）的推广，可以处理删失数据。然而，我们在此不提供任何数学证明。

## 教程 9.5.1 BC案例 - 比较ROC曲线和一致性指数

```
!pip install scikit-survival
```

```
# 设置数据/库
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
from sksurv.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split
from sksurv.preprocessing import OneHotEncoder, encode_categorical
from sksurv.metrics import (
    concordance_index_censored,
    concordance_index_ipcw,
    cumulative_dynamic_auc,
    integrated_brier_score
)
```

```
x, y = load_breast_cancer()
x.columns # ['X200726_at', ... , 'age', 'er', 'grade', 'size'])
```

```
x = OneHotEncoder().fit_transform(x)
x.info()    # 总共82列
```

```
numeric_columns = list(x.columns)
```

共有82个特征。如果全部绘制，图表会很杂乱。因此我们选择教程9.4中确定的前9个特征。

```
numeric_columns = list(('X202240_at', 'X204014_at', 'X203306_s_at',
                       'X219724_s_at', 'X218883_s_at', 'X203391_at',
                       'X207118_s_at', 'X201663_at', 'X208180_s_at'))
```

### 训练集 (80%) 测试集 (20%) 划分

```
x_train, x_test, y_train, y_test = train_test_split(x, y, test_size=0.2,
                                                    random_state=0)
```

### 将 x_train/x_test 从 pandas DataFrame 转换为 NumPy 数组

```
x_train = np.array(x_train)
x_test  = np.array(x_test)
y.dtype # ('e.tdm', '?'), ('t.tdm', '<f8')
```

```
# 将生存时间划分为10个10%分位数的切片
times = np.percentile(y["t.tdm"], np.linspace(10, 91, 10))
print(times)
# [943.6 1725.3 2680.0 3602.17 ... 5015.68 5502.66 5718.86 6180.17]
```

### 计算一致性指数，并绘制ROC

```
# 绘制AUC的函数
def plot_cumulative_dynamic_auc(risk_score, label):
    auc, mean_auc = cumulative_dynamic_auc(y_train, y_test, risk_score,
                                           times)
    plt.plot(times, auc, marker="o", label=label)
    plt.xlabel("days from enrolment")
    plt.ylabel("time-dependent AUC")
    plt.axhline(mean_auc, linestyle="--", color='black',linewidth=0.5)
    plt.title('Area Under ROC Curve')
    plt.legend()
```

参见图9-8：前9个特征的ROC曲线

```
ci_ipcw_matrix = pd.DataFrame()
ci_ipcw_matrix['Co-Variate'] = list(numeric_columns)
ci_ipcw_matrix['ci_ipcw'] = 0.0
plt.rcParams['figure.figsize'] = [7.2, 4.8]  #绘图区域
```

### 对每个特征，加权计算一致性指数 (ipcw) 并调用绘图函数

```
for i, col in enumerate(numeric_columns):
    plot_cumulative_dynamic_auc(x_test[:, i], col)
    ci_ipcw = concordance_index_ipcw(y_train, y_test,
                                     x_test[:, i], tau=times[-1])
    ci_ipcw_matrix['ci_ipcw'][i] = ci_ipcw[0]
```

参见图9-8：前9个特征的ROC曲线。该图显示了时间依赖性ROC曲线下面积的估计值。所有时间点的平均值以虚线表示。

### 打印每个特征计算出的 concordance_index

```
ci_ipcw_matrix.sort_values(by='ci_ipcw',ascending=False )
```

| Co-Variate | ci_ipcw |
|---|---|
| 3 X219724_s_at | 0.566479 |
| 6 X207118_s_at | 0.562888 |
| 7 X201663_s_at | 0.542749 |
| 0 X202240_at | 0.487923 |
| 2 X203306_s_at | 0.485421 |
| 5 X203391_at | 0.405913 |
| 1 X204014_at | 0.349195 |
| 4 X218883_s_at | 0.344145 |
| 8 X208180_s_at | 0.323700 |

![](img/91137c9ca9c22076d6a8198bb3ca97fa_315_0.png)

图 9.8 前9个特征的ROC曲线及其一致性指数

## 解读ROC曲线和一致性指数

参见图9-8的ROC曲线和一致性指数 (ci_ipcw_matrix)。

- 1. 从图中可以看出，以下特征最具区分度，按顺序排列（它们覆盖更大的面积）——最具区分度的特征或最佳预测因子
    - 'X219724_s_at'
    - 'X207118_s_at', 'X201663_at'
- 2. 以下特征区分度最小，因为它们覆盖的面积较小
    - 'X218883_s_at'
    - 'X208180_s_at'
- 3. 前9个特征的一致性指数显示在图9-9旁边，按等级顺序排列。该排名对应于ROC曲线下的面积

## 教程 9.5.2 BC案例 - 比较估计器 CPH 和 RSF 的性能

### 数据设置

```
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
from sksurv.datasets import load_breast_cancer
from sklearn.model_selection import train_test_split
from sksurv.preprocessing import OneHotEncoder, encode_categorical
from sksurv.metrics import (
    concordance_index_censored,
    concordance_index_ipcw,
    cumulative_dynamic_auc,
    integrated_brier_score
)
from sksurv.linear_model import CoxPHSurvivalAnalysis
from sksurv.ensemble import RandomSurvivalForest

x, y = load_breast_cancer()
```

共有82个特征。我们选择教程9.4中确定并在教程9.5中使用的前9个特征。

```
numeric_columns = list(('X202240_at', 'X204014_at', 'X203306_s_at',
                       'X219724_s_at', 'X218883_s_at', 'X203391_at',
                       'X207118_s_at', 'X201663_at', 'X208180_at'))
```

将80%划分为训练数据（pandas数据框）；20%划分为测试数据。

```
x_train, x_test, y_train, y_test = train_test_split(x, y, test_size=0.2,
                                                    random_state=0)
x_train = np.array(x_train[numeric_columns])
x_test = np.array(x_test[numeric_columns])
y.dtype # ('e.tdm', '?'), ('t.tdm', '<f8')
times = np.percentile(y["t.tdm"], np.linspace(10, 91, 10))
```

```
print(times)
# [943.6 1725.3 2680.0 3602.17 ... 5015.68 5502.66 5718.86 6180.17]
```

### 构建 CPH 模型

```
CPH = CoxPHSurvivalAnalysis()
CPH.fit(x_train, y_train)

CPH_Risk = CPH.predict(x_test)

CPH_AUC, CPH_AUC_Mean = cumulative_dynamic_auc(
    y_train, y_test, CPH_Risk, times)
```

### 构建 RSF 模型

```
RSF = RandomSurvivalForest(n_estimators=100, min_samples_leaf=7,
random_state=0)

RSF.fit(x_train, y_train)

RSF_CH_Functions = RSF.predict_cumulative_hazard_function(
    x_test, return_array=False)
RSF_Risk = np.row_stack([chf(times) for chf in RSF_CH_Functions])
RSF_AUC, RSF_AUC_Mean= cumulative_dynamic_auc(
    y_train, y_test, RSF_Risk, times)
```

### 绘制 CoxPH 与 RSF 对比图

```
CoxPHleg ="CoxPH mean AUC = " +str(np.round(CPH_AUC_Mean,2))
RSFleg =  "RSF mean AUC = "   +str(np.round(RSF_AUC_Mean,2))
Leg = [CoxPHleg, RSFleg]
plt.plot(times, CPH_AUC, "o--")
plt.plot(times, RSF_AUC, "s-.")
plt.xlabel("days from enrolment", fontsize=14)
plt.ylabel("time-dependent AUC", fontsize=14)
plt.title("CoxPH estimate Versus RSF estimate", fontsize=14)
plt.legend(Leg)
plt.grid(True)
```

参见图9-9：Cox PH 与 RSF 模型的 AUC

### 解读模型性能（CoxPH 与 RSF）

共有82个特征和协变量。我们选择了教程9.4中确定并在教程9.5中使用的前9个特征。图9-9显示，两个估计器CoxPH（得分0.75）和随机生存森林（得分0.81）的性能相当。RSF似乎更准确，得分更高，为0.81。

## 图 9.9 Cox PH 模型与 RSF 模型的 AUC 比较

![](img/91137c9ca9c22076d6a8198bb3ca97fa_318_0.png)

一致性指数在医学和金融等领域有广泛应用，用于衡量模型根据受试者风险进行区分的能力（Ahuja and Van der Schaar 2019a, b）。简单的一致性指数针对单一事件（例如，存活出院）。然而，当涉及多种事件类型时，例如同时进行机械通气、发生器官衰竭和存活出院，它就不适合评估模型的预后能力。整合多种事件类型输入的预警系统可能需要改进的方法，例如联合一致性指数，或考虑一个协变量与所有其他协变量的组合（Ahuja and Van der Schaar 2019a, b）。

# 数据分析实践

> **印度 COVID-19 患者按人口统计因素的生存分析：定量研究（Kundu et al. 2021）。**

研究期为 2020 年 1 月 30 日至 2020 年 6 月 30 日。为遏制疫情，印度政府于 2020 年 3 月 25 日宣布封锁。尽管如此，据报道，在五个月的时间里，COVID-19 病例持续增加并超过 45 万例。从收集的数据中移除了具有缺失值和虚假/不一致的数据。分析样本量为 26,815 名受试者。

**Kaplan–Meier 生存函数**表明，在 5 个月的研究期间，COVID-19 患者的生存概率下降。**对数秩检验（P<0.001）**和 Wilcoxon 检验（P<0.001）证实了这一推测。在不同年龄组中观察到显著的变异性。年龄增加了 COVID-19 死亡的风险。Cox 比例风险模型表明，男性 COVID-19 患者比女性患者有更高的死亡风险（风险比 1.14；标准误 0.11；95% 置信区间）。观察到南部、东北部和东部的生存率依次优于北部、中部和西部地区。

# 总结

生存分析是对时间和事件的统计研究。感兴趣的事件可能是死亡、康复或任何特定的感兴趣经历。时间是从个体开始随访到事件发生所持续的时长。许多特征影响预后（医疗状况的可能进程）——例如，年龄、性别、基因组学（一套全面的遗传信息）、自发生/诊断以来的月数、既往治疗、当前治疗等。个体在随访期间可能未经历该事件，或者我们可能与其失去联系，或者他/她可能退出研究。尽管进行了随访，我们可能不知道确切的生存时间。这导致了数据的不完整性，称为删失。当我们不知道确切的结束时间时，数据称为右删失。类似地，当我们不知道确切的开始时间时，数据称为左删失。当我们有一个时间区间而不是事件的确切时间时，数据称为区间敏感或区间删失。

生存函数，也称为生存或可靠性函数，提供了个体存活超过特定时间的可能性。Kaplan–Meier 生存估计是基于“生存时间”数据对生存概率的直接计算。对数秩检验比较不同受试者组（例如，有或无合并症）之间的生存概率分布。Kaplan–Meier 估计和对数秩检验都是用于生存估计的非参数方法。为了检查多个数值预测变量和协变量的影响，可以使用生存回归模型，如 Cox 比例风险模型。另一种方法是随机生存森林，它由能够处理数值和分类预测变量的决策树集成组成。

简约模型的特点是参数数量最少，同时仍提供稳健的解释力。构建这样的模型涉及确定关键特征，当面临许多特征时，这是一项具有挑战性的工作。存在多种技术用于特征选择，例如 Cox 比例风险模型、网格搜索和随机生存森林等。虽然 Cox 比例风险模型有助于对特征进行排序，但它并未指定实现简约性所需的最佳变量数量。scikit-learn 软件库通过其“网格搜索”模块解决了这个问题，为在模型构建中确定简单性和解释有效性之间的正确平衡提供了解决方案。

随机生存森林（RSF）是一种决策树集成，提供单一的聚合结果。RSF 可以基于多个数值和分类预测变量构建，并使用分类和回归模型。评估 RSF 模型预测准确性的常用方法是 Harrell 的一致性指数。

AUC 和一致性指数是生存分析中常用的性能指标。ROC 曲线描绘了真阳性率与假阳性率的关系，构成了 AUC 的基础，代表曲线下面积。AUC 值范围从 0.5（随机预测）到 1（完美预测）。一致性指数通过考虑所有可能对中一致对的比例来衡量模型正确排序生存时间的能力。它作为一个通用指标来适应删失数据，并适用于二元分类，基于个体风险评分提供可靠的生存时间排序。然而，一致性指数仅限于评估单一事件，无法评估模型对多种事件类型的预后能力。需要像联合一致性指数这样的增强方法来有效评估预测不同类型事件时间的预警系统中的模型。

基于人工神经网络（ANN）的模型广泛应用于生物医学领域，如成像分析和诊断。生存分析中使用了各种性能指标，包括源自分类问题的指标，如敏感性、特异性、准确性、Brier 评分、AUC、一致性指数等。

# 问题

### 理解

1.  生存分析的主要目标是什么？它们如何增进我们对时间相关事件的理解？
2.  解释不同类型的删失数据（右删失、左删失、区间删失）并举例说明。每种类型如何影响分析？讨论在生存分析中处理左删失数据时的挑战和考虑因素。
3.  描述生存函数和风险函数。
4.  解释在估计生存概率时样本选择中的分层。
5.  Kaplan–Meier 生存估计如何计算给定时间点的生存概率？解释 Kaplan–Meier 生存估计公式中条件概率项的意义。
6.  详细阐述用于构建简约生存模型的网格搜索技术。这种方法在模型简单性和性能方面提供了哪些优势？
7.  描述一致性指数在生存分析中的作用。陈述并解释其公式。
8.  一致性指数与传统指标（如 ROC 曲线下面积）有何不同？
9.  什么是 Brier 评分？它如何评估生存预测的准确性？提供一个解释示例。

## 分析

10. 生存分析与传统的二元分类问题有何不同？
11. 比较并对比 Kaplan–Meier 生存估计方法与 Cox 比例风险生存模型。在什么情况下你会更倾向于使用其中一种？
12. 对数秩检验如何有助于比较生存曲线？请提供一个它有益的示例场景。
13. 描述 Cox 比例风险模型公式的关键组成部分。Cox 模型如何处理分类协变量对生存的影响？在 Cox 模型的背景下，风险比（HR）大于 1、等于 1 和小于 1 分别意味着什么？
14. 解释随机生存森林（RSF）的概念及其在生存分析中的应用。RSF 方法如何解决过拟合问题？什么是排列重要性？它在 RSF 特征排序的背景下如何使用？
15. 讨论在多重失败的情况下，我们是否可以使用一致性指数基于一组协变量来预测风险。
16. 考虑到右删失数据，受试者工作特征（ROC）曲线和曲线下面积（AUC）如何扩展到生存分析？

## 应用

17. 在临床试验环境中，如何应用生存分析来评估新疗法与标准疗法的有效性？讨论涉及的关键变量和指标。
18. 假设你在一家金融机构工作，想要预测客户贷款违约的时间。如何利用生存分析来建模这种情况？你会考虑哪些变量？
19. 在旨在降低特定疾病发病率的公共卫生运动中，如何应用生存分析来评估干预措施随时间的影响？在此类分析中可能会出现哪些挑战？
20. 假设你是一家公司的人力资源分析师，想要了解不同部门员工的平均任期。生存分析如何在此场景中帮助你？哪些因素可能影响员工保留率？

## 21. 一家制造公司希望评估其新产品在市场上的可靠性。如何运用生存分析来估计产品在特定时间段内无故障运行的概率？在此分析中，哪些考量因素至关重要？

## 22. 一家保险公司希望评估保单持有人随时间推移经历特定事件（例如健康相关事件）的风险。生存分析如何为保险行业的风险评估做出贡献？哪些因素是需要重点考虑的？

## 23. 假设你正在进行一项关于癌症患者生存情况的研究。你将如何利用Cox比例风险模型来评估各种因素对患者生存的影响？

## 24. 考虑一个包含大量特征的数据集，其中既有分类变量也有数值变量。在构建生存分析模型时，你将如何应对特征选择的挑战？讨论一个使用Cox比例风险模型进行特征选择可能特别有益的场景。

## 25. 请举例说明如何在生物医学研究中运用随机生存森林来预测特定健康事件的风险。

## 26. 假设你已经开发了一个用于预测患者预后的生存分析模型。你将如何解释Brier评分、AUC和一致性指数的值，以评估模型的性能？

## 练习

我们使用了一个包含198个样本和80个特征的数据集，基于76个基因特征对乳腺癌生存估计进行建模。在本练习中，我们有一个来自德国乳腺癌研究组的数据集，包含686个样本和8个特征（来自sksurv.datasets的gbsg2数据集）。终点事件是无复发生存，有299名患者（43.6%）发生了该事件。该数据集是德国乳腺癌研究组（GBSG）1984年一项研究的一部分。这项随机临床试验比较了不同药物剂量对无复发生存和总生存的效果。

参考：https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE7390

# 编程提示

# 编程提示 - 乳腺癌，gbsg2数据集

```
from sksurv.datasets import load_gbsg2
X, Y = load_gbsg2()
X.info()
```

```
0   age       686 non-null    float64
1   estrec    686 non-null    float64
2   horTh     686 non-null    categories -> ['no', 'yes']
3   menostat  686 non-null    category -> ['Pre', 'Post']
4   pnodes    686 non-null    float64
5   progrec   686 non-null    float64
6   tgrade    686 non-null    category -> ['I', 'II', 'III']
7   tsize     686 non-null    float64

Y.dtype      # 'cens', Boolean; 'time', float (survival in days)
```

# 练习 9.1 KM生存估计——德国乳腺癌研究组2

使用数值特征['age', 'estrec', 'pnodes', 'progrec', 'tsize']。计算总体的Kaplan-Meier生存估计并绘制其图形。计算不同类别变量之间的估计是否存在差异。

# 练习 9.2 Cox比例风险模型与风险比

对生存时间估计进行建模，考虑特征/协变量的影响。计算对数风险比并进行解释。计算特征/协变量与生存的双变量影响并进行解释。

# 练习 9.3 网格搜索

通过超参数的网格搜索，识别一个简约的生存模型。根据权重对特征/协变量进行排序。

# 练习 9.4 随机森林

构建一个随机森林模型。绘制选定受试者的生存概率。

# 练习 9.5 随机森林——特征选择

构建一个随机森林模型。识别特征/协变量的重要性。

# 练习 9.6 ROC/AUC与一致性指数

考虑数据删失情况，为研究中的特定时间段内的顶级变量绘制ROC曲线和一致性指数。解释结果。

# 练习 9.7 CPH与RFS模型的比较

进行独热编码以转换分类特征。如有缺失值，进行填补。构建并比较估计器——Cox比例风险模型和随机生存森林分析。

# 参考文献

Ahuja K, Van der Schaar M (2019a) Joint concordance index. In: 53rd Asilomar conference on signals, systems, and computers, pp 2206–2213
Ahuja K, van der Schaar M (2019b) Joint concordance index. In: 53rd Asilomar conference on signals, systems, and computers, pp 2206–2213
Brentnall AR, Cuzick J (2018) Use of the concordance index for predictors of censored survival data. Stat Methods Med Res 27(8):2359–2373
Ching T, Zhu X, Garmire LX (2018) Cox-nnet: an artificial neural network method for prognosis prediction of high-throughput omics data. PLoS Comput Biol 14(4). https://doi.org/10.1371/journal.pcbi.1006076
David GK, Mitchel K (2012) Survival analysis: a self-learning text, 3rd edn. In Public Health, Springer
James G, Witten D, Hastie T, Tibshirani R (2021) An introduction to statistical learning with applications in R. Curr Med Chem (10). Springer
Kundu S, Chauhan K, Mandal D (2021) Survival analysis of patients with covid-19 in india by demographic factors: quantitative study. JMIR Format Res 5(5). https://doi.org/10.2196/23251
Sundararajan S (2023) MVA-ML. https://github.com/sun-sri/MVA-ML

# 第10章
计算技术

## 学习目标

- 探索频繁项集挖掘、关联规则挖掘和购物篮分析，包括Apriori算法和其他处理大数据的技术。
- 理解图论基础、社会网络分析和社区检测算法及其实际应用。
- 解释推荐系统原理并在实践中应用。

## 概述

本章介绍数据分析的计算技术，分为两部分——购物篮分析和社会网络分析。第一部分探讨频繁项集和购物篮分析。我们讨论Apriori算法及其用于识别频繁项集和挖掘关联规则。然后我们探讨频繁项集挖掘的典型应用、其他算法以及处理大数据所需的改进。第10.3节介绍社会网络分析。我们讨论用于社区检测的社会网络分析算法，并使用两种流行方法演示Girvan-Newman算法和相关聚类算法。在第10.4节，我们讨论推荐系统的原理。

**补充信息** 在线版本包含补充材料，可访问 [https://doi.org/10.1007/978-981-99-0353-5_10](https://doi.org/10.1007/978-981-99-0353-5_10)。

## 定义

Apriori算法：一种用于零售分析中购物篮分析的流行工具。
Apriori剪枝原则：关联规则意味着如果项集A出现，那么项集B也会以一定的概率出现。频繁项集的任何子集也必须是频繁的。因此，如果一个项集是不频繁的，那么它的超集就不应该被生成——这被称为Apriori剪枝原则。
计算技术：数据可以根据底层概率分布的参数进行建模。当这种近似（对底层概率分布）不可能时，我们使用计算算法。其中一些算法可能使用某些统计摘要，但主要仍是非统计的。
协同过滤：协同过滤基于(a)用户对类似项目的排名或(b)具有相似档案的用户对相关项目的评分来推荐项目。前者是项目-项目协同过滤，后者是用户-用户协同过滤。
置信度：置信度是衡量项集A的存在意味着项集B存在的概率的指标。
基于内容的过滤：基于内容的过滤推荐具有与用户已评分项目相似的“特征特征”的项目。
频繁模式增长算法：一种用于零售分析中购物篮分析的流行工具。
频繁模式：数据中的一些模式可能反复出现。那些出现频率高的模式被称为频繁模式。这些模式可以是子结构、序列或项目。
同质性：同质性是指具有相似特征的个体可能形成联系的原则。
购物篮分析：频繁项集挖掘导致发现大型事务数据集中项目之间的关联和相关性。购物篮分析就是这样一个应用。在此过程中，我们通过发现客户放入其“购物篮”中的项目之间的关联和相关性来分析客户的购买习惯。
社会网络分析：图可以建模结构并捕获底层的关系/处理动态。一个常见的应用是社会网络分析，被营销人员广泛使用。
社会网络图：社会网络结构可以表示为一个图。这里，顶点是个人或组织，链接是顶点之间的相互依赖关系，代表友谊、共同兴趣或协作活动。如果关系有相关的权重，可以通过用适当的数字标记边来表示。这些图可以是有向的或无向的。
支持度：支持度表示项集在事务数据集中的频率。

UV分解：预测效用矩阵中缺失评分的一种方法是找到两个矩阵U和V，使其乘积近似于给定的效用矩阵。通过这样做，我们将特征总结并降维到d个维度，从而能够紧密地刻画用户和物品。由于矩阵乘积UV给出了所有用户-物品对的值，该值可用于预测效用矩阵中空白处的值。

## 10.1 计算技术导论

数据模型可以根据所采用的技术分为三类：统计的、计算的或机器学习的。在统计建模中，数据是基于所抽取数据背后的概率分布参数进行建模和分析的。当这种近似（对底层概率分布）不可行时，我们使用其他计算算法。其中一些算法可能使用特定的统计摘要，但主要仍是非统计的。机器学习是关于从数据中学习，它利用了统计和计算技术。

让我们看一些常见的计算技术。谷歌PageRank是网络挖掘的一种形式，它通过为每个组成页面分配一个单一数字来概括网络的复杂结构（Leskovec等人，2020）。频繁项集利用了特征提取方法。流行的市场购物篮分析（MBA）是频繁项集的一个应用。相似项集是另一种特征提取方法，用于亚马逊或Netflix等推荐系统中的产品推荐。高维聚类需要特殊算法，如BFR、CURE、GRGPF和BDMO。图模型了众多自然和人造结构，捕捉了关系和处理动态。图在计算机科学、物理、生物和社会系统中都有应用。一个流行的应用是社交网络分析。本章讨论市场购物篮分析、社交网络分析和推荐系统。

## 10.2 频繁项集与市场购物篮分析（MBA）

数据挖掘是关于分析数据中的模式和趋势。数据中的某些模式可能反复出现。那些出现频率高的模式被称为频繁模式。这些模式可以是子结构、序列或项目。这里，我们将关注一种重复模式——频繁项目。

### 10.2.1 频繁项集

一个家庭每周的购买可能包括一组物品，例如{面包，牛奶，酸奶，鸡蛋，燕麦片，玉米片}，{洋葱，土豆，菠菜，卷心菜，花椰菜，黄瓜}，或{苹果，香蕉，橙子，葡萄，石榴，菠萝}。每月的购买可能包括{小麦粉，大米，扁豆，油，泡菜}。这些都是项集的例子。如果我们检查顾客的购物篮，可能会发现某些物品组合比其他组合购买得更频繁。出现最频繁的物品集合被称为*频繁项集*。假设我们分析一家零售店所有顾客的每周购买情况。我们可能会发现以下物品集合是频繁的：{面包，鸡蛋，牛奶}，{洋葱，土豆}，或{苹果，香蕉}。见图10.1。零售商可能会将它们放在相邻的货架上以提高销售额。

频繁项集挖掘旨在发现大型事务数据集中项目之间的关联和相关性，并有助于商业决策过程，例如客户行为分析（Han & Micheline Kamber, 2014）。频繁项集挖掘的一个典型例子是*市场购物篮分析（MBA）*。在此过程中，我们通过发现顾客放入购物篮中的不同项目之间的关联和相关性来分析顾客的购买习惯。频繁项集在零售以外的许多领域也有应用。在电信领域，每个客户都与一组选定目的地之间的通话记录相关联。在金融服务中，每个借记卡/信用卡账户都与一组支付相关联。在医疗实践中，每个患者都以一组疾病和治疗为特征。

![img/91137c9ca9c22076d6a8198bb3ca97fa_328_0.png](img/91137c9ca9c22076d6a8198bb3ca97fa_328_0.png)

### 10.2.2 关联规则挖掘

关联规则意味着如果项集A出现，那么项集B也会以一定的概率出现。**关联规则挖掘过程**（Han & Micheline Kamber, 2014）可总结如下：

1.  找到所有频繁项集：根据定义，这些项集中的每一个出现的频率至少与指定的最小支持度计数一样高。
2.  从频繁项集中生成强关联规则：这些规则必须满足最小支持度和最小置信度。

让我们检查一下业务人员在关联规则挖掘中常用的一些术语，例如支持度、置信度、提升度、向下封闭性原则和Apriori剪枝原则。

#### 支持度

支持度表示项集在事务数据集中的频率。
令 'I' = {i1, i2, ..., in} 为零售店中所有物品的集合。令 't' 为一个客户事务，它由一组物品组成，使得 t ⊆ I。假设事务数据库 *TDB* 由给定时期内所有客户事务 't' 的集合组成。
令 A 为一个物品集合，称为项集，我们想要研究它。例如，A = {面包，鸡蛋} 可能是一个频繁的2-项项集，或者 A = {面包，鸡蛋，咖啡} 可能是一个频繁的3-项项集。

- 项集 A 在事务数据库 *TDB* 中的频率，称为项集 A 的支持度计数，可以表示如下：

  项集A的支持度计数 = SC<sub>A</sub> = n(A)

- 随机选择的客户事务 't' 可能包含物品集合 A 的概率可以表示如下：

  项集A的支持度 S<sub>A</sub> = n(A)/n(D)
  注意：如果项集 A 的支持度计数大于或等于业务设定的最小支持度阈值，则该项集是频繁的。

#### 置信度

置信度是项集 A 的出现意味着项集 B 出现的概率。

```
置信度 (A -> B)
= P(B/A)
= 支持度 (A ∪ B)/支持度 (A)
= 支持度计数 (A ∪ B)/支持度计数 (A)
= n (A ∪ B)/n(A)
```

#### 提升度

规则 A ⇒ B 的提升度是观测到的支持度与如果 A 和 B 独立时的预期支持度之比。提升度 >1 意味着 A 和 B 之间存在正相关；提升度 <1 意味着存在负相关。这增强了频繁项集的有趣性，超越了置信度度量，因为它计算了在 B 存在的情况下置信度 (A ⇒ B) 的后验概率。例如，考虑零售销售。A 和 B 销售的季节性上涨不会影响提升度 (A ⇒ B)。

提升度 (A ⇒ B) = 支持度 (A ∪ B)/(支持度 (A)*支持度 (B))

换句话说，支持度 (A) 表示项集 A 在事务中出现的概率，支持度 (B) 表示项集 B 在事务中出现的概率，支持度 (A ∪ B) 表示项集 A 和 B 同时出现在一个事务中的概率。提升度 (A ⇒ B) = 置信度 (A ⇒ B) / 支持度 (B)。

#### 向下封闭性原则和Apriori剪枝原则

- 频繁模式的向下封闭性原则指出，频繁项集的任何子集也必须是频繁的（Han & Micheline Kamber, 2014）。
- Apriori剪枝原则指出，如果一个项集是非频繁的，那么它的超集就不应该被生成。

### 10.2.3 Apriori算法

Apriori算法从事务数据库中识别频繁项集。频繁项集的列表可用于挖掘关联规则（项目之间的关联）。Apriori算法如下所示（Han & Micheline Kamber, 2014）：

- 假设我们有一个事务数据库 TDB。
- 令 C_k 表示大小为 k 的候选项集。
- 令 L_k 表示大小为 k 的频繁项集。
- 最初，扫描 TDB 并准备 L1，即频繁单项目列表。
- 算法迭代以下三个步骤，直到 L_k 为空。
    1. 通过 L_k 与 L_k 的连接操作，从 L_k 生成 C_{k+1}。
    2. 检查 TDB 中的所有事务 t。如果 t 包含一个或多个 C_{k+1} 中的项集，则增加 C_{k+1} 中这些项集的计数。
    3. 通过从 C_{k+1} 中选择具有最小支持度计数的项集来获得 L_{k+1}。
- 通过所有 L_k 的并集，生成 L，即所有大小为 1 ... k 的频繁项集的列表。

Apriori算法的步骤如下所述，随后将给出一个示例。
首先，我们扫描*TDB*中的所有事务，并列出所有计数超过最小支持度计数的项。这给出了一个频繁1-项项集列表*L1*。然后，我们生成*L1*连接*L1*，即每个包含两个项的候选项集 -> *C2*。例如，如果*L1*包含{A}、{B}、{C}，那么*C2*将包含{A, B}、{A, C}和{B, C}。我们遍历*TDB*，计算2-项集的数量，并丢弃*C2*中不频繁的2-项项集。这将给出一个更短的频繁2-项项集列表 -> *L2*。
让我们再迭代一次这个过程。我们生成*L2*连接*L2*，即每个包含三个项的候选项集 -> *C3*。例如，如果*L2*包含{A, B}和{C, D}，那么*C3*将包含{A, B, C}和{A, B, D}，依此类推。然后我们遍历*TDB*，计算*TDB*中3-项项集的出现次数，并丢弃*C3*中不频繁的3-项项集。这给出了一个频繁3-项项集列表 -> *L3*。
重复上述过程，直到新生成的列表*L<sub>k+1</sub>*为空，或者我们不再有任何满足支持度计数要求的频繁(*k*+1)-*项*项集。然后输出所有频繁项集*L1* ... *L<sub>k</sub>*。

## 10.2.4 频繁项集的生成——一个示例

表10.1显示了一个零售商店的事务数据库。生成最小支持度计数为2的频繁项集。

### 初始化

首先，扫描事务数据库*TDB*以获取项及其频率的列表。识别支持度为2及以上的项。表10.2显示{D}在*TDB*中只出现一次。然而，项{Apple, Bread, Coffee, Eggs}的支持度>=2。它们被选中用于下一次迭代。

- *L1* = {Apple, Bread, Coffee, Eggs}

### 迭代-1

我们从上一步得到*L1* = {Apple, Bread, Coffee, Eggs}。将*L1*与自身连接，并枚举所有2-项项集。候选项集*C2* = *L1* ⋈ *L1*

**表10.1 事务列表**

| 事务 | 项 |
| :--- | :--- |
| 1 | Apple, Coffee, Sugar |
| 2 | Bread, Coffee, Eggs |
| 3 | Apple, Bread, Coffee, Eggs |
| 4 | Bread, Eggs |

**表10.2 识别频繁1-项项集**

| 项集 | 支持度 | 项集 | 支持度 |
| :--- | :--- | :--- | :--- |
| {Apple} | 2 | {Apple} | 2 |
| {Bread} | 3 | {Bread} | 3 |
| {Coffee} | 3 | {Coffee} | 3 |
| {Sugar} | 1 | | |
| {Eggs} | 3 | {Eggs} | 3 |
| C1 (大小为1的候选项集) | | L1 (大小为1的频繁项集) | |

**表10.3 识别频繁2-项项集**

| 项集 | 支持度 | 项集 | 支持度 |
| :--- | :--- | :--- | :--- |
| {Apple, Bread} | 1 | | |
| {Apple, Coffee} | 2 | {Apple, Coffee} | 2 |
| {Apple, Eggs} | 1 | | |
| {Bread, Coffee} | 2 | {Bread, Coffee} | 2 |
| {Bread, Eggs} | 3 | {Bread, Eggs} | 3 |
| {Coffee, Eggs} | 2 | {Coffee, Eggs} | 2 |
| C2 (大小为2的候选项集) | | L2 (大小为2的频繁项集) | |

= [{Apple, Bread}, {Apple, Coffee}, {Apple, Eggs}, {Bread, Coffee}, {Bread, Eggs}, {Coffee, Eggs}].

表10.3显示了2-项项集的频率（通过扫描TDB中的所有事务获得）。我们可以观察到，项对{Apple, Coffee}、{Bread, Coffee}、{Bread, Eggs}和{Coffee, Eggs}在TDB中出现两次或更多次。它们的支持度>=2。它们被选中用于下一次迭代。

**迭代2：** 从上一步，我们得到L2 = [{Apple, Coffee}, {Bread, Coffee}, {Bread, Eggs}, {Coffee, Eggs}]。

### 自连接

- 丢弃{Apple, Coffee}，因为没有其他2-项项集以项Apple开头。
- {Bread, Coffee}和{Bread, Eggs}以公共键Bread开头。连接它们。
  L2 ⨝ L2
  -> {Bread, Coffee} ⨝ {Bread, Eggs}
  -> {Bread, Coffee, Eggs}
- 丢弃{Coffee, Eggs}，因为没有其他项集以项Coffee开头。

### 剪枝

- {Bread, Coffee, Eggs}的直接子集是{Bread, Coffee}、{Bread, Eggs}、{Coffee, Eggs}。
- 所有这些3-项项集都在L2（大小为2的频繁项集）中。
- 因此{Bread, Coffee, Eggs}是一个大小为3的候选3-项项集。C3 = {Bread, Coffee, Eggs}。

**表10.4 识别频繁3-项项集**

| 项集 | 支持度 |
| :--- | :--- |
| {Bread, Coffee, Eggs} | 2 |

### 扫描TDB并计数

参见表10.4。我们发现{Bread, Coffee, Eggs}在TDB中出现两次。因此，{Bread, Coffee, Eggs}被选为频繁3-项项集。L3 = {Bread, Coffee, Eggs}。

### 算法终止

当没有更多频繁项集可以生成时，算法终止。L3中只剩下一个项。无法再进行连接。因此，我们终止进一步的迭代。输出（所有最小支持度为2的频繁项集列表）如下所示：

1. 频繁1-项项集：L1 = {Apple}, {Bread}, {Coffee}, {Eggs}
2. 频繁2-项项集：L2 = {Apple, Coffee}, {Bread, Coffee}, {Bread, Eggs}, {Coffee, Eggs}
3. 频繁3-项项集：L3 = {Bread, Coffee, Eggs}

## 10.2.5 剪枝——一个3-项项集的示例

设L3 = {abc, abd, acd, ace, bcd}为一组大小为3的频繁项集。识别大小为4的候选项集（C4）。

1. 自连接：L3 ⋈ L3

需要考虑连接的项对：

{abc}, {abd}：可以连接，因为它们有公共前缀{ab}
{abc}, {acd}：丢弃，因为它们没有3-项公共前缀
{abc}, {ace}：丢弃，因为它们没有3-项公共前缀
{abc}, {bcd}：丢弃，因为它们没有3-项公共前缀
{abd}, {acd}：丢弃，因为它们没有3-项公共前缀
{abd}, {ace}：丢弃，因为它们没有3-项公共前缀
{abd}, {bcd}：丢弃，因为它们没有3-项公共前缀
{acd}, {ace}：可以连接，因为它们有公共前缀{ac}
{acd}, {bcd}：丢弃，因为它们没有3-项公共前缀
{ace}, {bcd}：丢弃，因为它们没有3-项公共前缀

因此我们缩小到以下项对：

{abc}和{abd}可以连接，因为前缀**ab**是两个集合的公共部分
**abc**, **abd** -> **abcd**
{acd}和{ace}可以连接，因为前缀**ac**是两个集合的公共部分
**acd**, **ace** -> **acde**

2. 剪枝

{abcd}的直接子集是：{abc}, {abd}, {acd}, {bcd}。
所有上述子集都在*L3*（大小为3的频繁项集）中。因此，
{abcd}是进一步处理的候选。
{acde}的直接子集是：{acd}, {ace}, {ade}, {cde}
{ade}不在*L3*中。因此，丢弃{acde}

3. 结果：大小为4的候选项集（*C4*）：{acde}

## 10.2.6 关联规则挖掘——一个示例

表10.5显示了从事务数据库TDB中挖掘出的项集的频率。
考虑频繁项集{I1, I2, I5}。生成关联规则。
1. 枚举子集：I1, I2, I5, {I1, I2}, {I1, I5}, {I2, I5}, {I1, I2, I5}。
2. 生成大小为1、2、3的频繁项集列表。
3. 生成关联规则，s => (l–s)
I1 => {I2, I5}, I2 => {I1, I5}, I5 => {I1, I2}
{I1, I2} => I5, {I1, I5} => I2, {I2, I5} => I1
（参见表10.5）。
4. 枚举关联规则。从表10.5获取支持度计数并计算各自的置信度。
置信度 A => B= 支持度计数 (A U B)/支持度计数 (A)
从表10.5获取支持度计数。结果如表10.6所示。

**表10.5** 识别频繁项集

| *L1* (大小为1的频繁项集) | | *L2* (大小为2的频繁项集) | | *L3* (大小为3的频繁项集) | |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 项集 | 支持度 | 项集 | 支持度 | 项集 | 支持度 |
| I1 | 6 | I1, I2 | 4 | I1, I2, I3 | 2 |
| I2 | 7 | I1, I3 | 4 | I1, I2, I5 | 2 |
| I3 | 6 | I1, I5 | 2 | | |
| I4 | 2 | I2, I3 | 4 | | |

**表10.6 枚举关联规则**

| {I1, I2, I5}的关联规则 | 置信度 = SC (A U B)/SC (A) | 置信度 |
|---|---|---|
| {I1, I2} => I5 | SC (I1,I2,I5) / SC (I1,I2) | 2/4 = 50% |
| {I1, I5} => I2 | SC (I1,I2,I5) / SC (I1,I5) | 2/2 = 100% |
| {I2, I5} => I1 | SC (I1,I2,I5) / SC (I2,I5) | 2/2 = 100% |
| I1 => {I2, I5} | SC (I1,I2,I5) / SC (I1) | 2/6 = 33% |
| I2 => {I1, I5} | SC (I1,I2,I5) / SC (I2) | 2/7 = 29% |
| I5 => {I1, I2} | SC (I1,I2,I5) / SC (I5) | 2/2 = 100% |

## 教程10.2 识别频繁项集

一家水果店的顾客购买记录如下。识别满足最小支持度0.3的频繁项集。

```
['Litchi', 'Banana', 'Plum'],
['Litchi', 'Grapes'],
['Grapes', 'Orange'],
['Litchi', 'Banana', 'Plum'],
['Pears', 'Plum'],
['Pears'],
['Pears', 'Grapes'],
['Litchi', 'Banana', 'Mango', 'Plum'],
['Mango', 'Orange'],
['Litchi', 'Banana']
```

### 教程10.2.1 Apriori算法

使用以下python命令安装apyori包
!pip install apyori. 参考：https://pypi.org/project/apyori/

```
import numpy as np
from apyori import apriori

TxnDB = [
['Litchi', 'Banana', 'Plum'],
['Litchi', 'Grapes'],
['Grapes', 'Orange'],
['Litchi', 'Banana', 'Plum'],
['Pears', 'Plum'],
['Pears'],
['Pears', 'Grapes'],
['Litchi', 'Banana', 'Mango', 'Plum'],
['Mango', 'Orange'],
['Litchi', 'Banana']
]
```

## 10.2 频繁项集与购物篮分析（MBA）

设置最小支持度阈值后，调用 Apriori 算法。设 min_support 为 0.3（即 TxnDB 中 10 笔交易中有 3 笔）。

```
mba_results = list(apriori(TxnDB, min_support = 0.3))
```

探索结果 mba_results，以熟悉其结构

```
mba_results[0]
mba_results[0].support
mba_results[0].ordered_statistics
set(mba_results[0].ordered_statistics[0][1])
```

打印 Apriori 算法的结果

```
nTxn = len(TxnDB)
for i in mba_results:
    MarketBasket = set(i.ordered_statistics[0][1])
    if (len(MarketBasket) > 0):
        print(
            MarketBasket,
            'support=', round(i.support,2),
            'support count=', int(i.support*nTxn)
            )
```

最终结果：-

```
{'Banana'} support= 0.4 support count= 4
{'Grapes'} support= 0.3 support count= 3
{'Litchi'} support= 0.5 support count= 5
{'Pears'}  support= 0.3 support count= 3
{'Plum'}   support= 0.4 support count= 4

{'Litchi', 'Banana'} support= 0.4 support count= 4
{'Banana', 'Plum'}   support= 0.3 support count= 3
{'Litchi', 'Plum'}   support= 0.3 support count= 3

{'Litchi', 'Banana', 'Plum'} support= 0.3 support count= 3
```

解释：-

第一轮：1-项项集

```
{'Banana'} sup-count= 4 (>= 最小支持度计数 3) #选择
{'Grapes'} sup-count= 3 (>= 最小支持度计数 3) #选择
{'Litchi'} sup-count= 5 (>= 最小支持度计数 3) #选择
{'Mango'}  sup-count= 2 (小于最小支持度计数 3) #丢弃
{'Orange'} sup-count= 2 (小于最小支持度计数 3) #丢弃
{'Pears'}  sup-count= 3 (>= 最小支持度计数 3) #选择
{'Plum'}   sup-count= 4 (>= 最小支持度计数 3) #选择
```

第二轮：2-项项集

```
{'Banana', 'Litchi'} sup-count= 4 (>= 最小支持度计数 3) #选择
{'Banana', 'Mango'}  sup-count= (小于最小支持度计数 3)   #丢弃
{'Plum', 'Banana'}   sup-count= 3 (>= 最小支持度计数 3) #选择
{'Grapes', 'Litchi'} sup-count= (小于最小支持度计数 3)   #丢弃
{'Orange', 'Grapes'} sup-count= (小于最小支持度计数 3)   #丢弃
{'Pears', 'Grapes'}  sup-count= (小于最小支持度计数 3)   #丢弃
{'Litchi', 'Mango'}  sup-count= (小于最小支持度计数 3)   #丢弃
{'Plum', 'Litchi'}   sup-count= 3 (>= 最小支持度计数 3) #选择
{'Orange', 'Mango'}  sup-count= 1 (小于最小支持度计数 3) #丢弃
{'Plum', 'Mango'}    sup-count= 1 (小于最小支持度计数 3) #丢弃
{'Pears', 'Plum'}    sup-count= 1 (小于最小支持度计数 3) #丢弃
```

第三轮：3-项项集

```
{'Litchi','Banana','Mango'} sup-count=1(<最小支持度计数 3)     #丢弃
{'Plum','Banana','Litchi'}  sup-count=3(>=最小支持度计数 3)    #选择
{'Plum','Banana','Mango'}   sup-count=1(<最小支持度计数 3)     #丢弃
{'Plum','Litchi','Mango'}   sup-count=1(<最小支持度计数 3)     #丢弃
{'Mango','Plum','Banana','Litchi'} sup-count=1(<最小支持度计数 3) #丢弃
```

## 教程 10.2.2 关联规则挖掘

执行满足最小支持度 0.3 的关联规则挖掘

导入库

```
import numpy as np
from apyori import apriori

TxnDB = [
['Litchi', 'Banana', 'Plum'],
['Litchi', 'Grapes'],
['Grapes', 'Orange'],
['Litchi', 'Banana', 'Plum'],
['Pears', 'Plum'],
['Pears'],
['Pears', 'Grapes'],
['Litchi', 'Banana', 'Mango', 'Plum'],
['Mango', 'Orange'],
['Litchi', 'Banana']
]
```

设置最小支持度阈值：最小支持度 = 0.3（即 TxnDB 中 10 笔交易中有 3 笔）。调用 Apriori 算法，获取所有频繁项集

```
mba = apriori(TxnDB,min_support =0.3)
mba_results = list(mba)
```

探索结果 mba_results，以熟悉其结构

```
mba_results[0]
mba_results[0].support
mba_results[0].ordered_statistics
set(mba_results[0].ordered_statistics[0][1])
```

打印关联规则挖掘的结果

```
for i in mba_results:
    MarketBasket = set(i.ordered_statistics[0][1])
    # 对于所有频繁项集，打印其支持度
    if (len(MarketBasket) > 0):
        print('\nItemset ', MarketBasket, 'support=', i.support)
```

如果频繁项集中的项目数 > 1，则列出该选定项集的所有关联规则。打印相应的置信度和提升度

```
if (len(MarketBasket) > 1):
    print('Association Rules for the Itemset:-')
    rule_set=list(i.ordered_statistics)
    for r in rule_set:
        if r[3] > 1:
            print(set(r[0]), '->', set(r[1]),
                  ' confidence:', round(r[2],2),
                  ' lift:', round(r[3],2))
```

最终结果：-

项集 {'Banana'} 支持度= 0.4
项集 {'Grapes'} 支持度= 0.3
项集 {'Litchi'} 支持度= 0.5
项集 {'Pears'} 支持度= 0.3
项集 {'Plum'} 支持度= 0.4

项集 {'Litchi', 'Banana'} 支持度= 0.4
该项集的关联规则：-
{'Banana'} -> {'Litchi'} 置信度: 1.0 提升度: 2.0
{'Litchi'} -> {'Banana'} 置信度: 0.8 提升度: 2.0

项集 {'Banana', 'Plum'} 支持度= 0.3
该项集的关联规则：-
{'Banana'} -> {'Plum'} 置信度: 0.75 提升度: 1.87
{'Plum'} -> {'Banana'} 置信度: 0.75 提升度: 1.87

项集 {'Litchi', 'Plum'} 支持度= 0.3
该项集的关联规则：-
{'Litchi'} -> {'Plum'} 置信度: 0.6 提升度: 1.5
{'Plum'} -> {'Litchi'} 置信度: 0.75 提升度: 1.5

项集 {'Litchi', 'Banana', 'Plum'} 支持度= 0.3
该项集的关联规则：-
{'Banana'} -> {'Litchi', 'Plum'} 置信度: 0.75 提升度: 2.5
{'Litchi'} -> {'Banana', 'Plum'} 置信度: 0.6 提升度: 2.0
{'Plum'} -> {'Litchi', 'Banana'} 置信度: 0.75 提升度: 1.87
{'Litchi', 'Banana'} -> {'Plum'} 置信度: 0.75 提升度: 1.87
{'Banana', 'Plum'} -> {'Litchi'} 置信度: 1.0 提升度: 2.0
{'Litchi', 'Plum'} -> {'Banana'} 置信度: 1.0 提升度: 2.5

## 10.2.7 购物篮分析中使用的算法

Apriori 算法是零售分析中用于购物篮分析的流行工具。MBA 可用于：(a) 识别可能一起购买的产品，并在实体店、网站或目录中将它们放置在附近，以鼓励顾客购买相关商品；(b) 交叉销售、向上销售和捆绑销售机会，以便当某些产品捆绑在一起时，顾客可能购买更多商品；以及 (c) 基于购买行为的促销活动以留住客户，等等。

与 Apriori 算法类似，频繁模式增长算法也提供了一种从大型事务日志数据集中提取关联规则的有效方法。这些算法现在通常应用于点击流分析、交叉销售推荐引擎、信息安全、生物信息学等领域。

在处理大型数据集时，Apriori 算法需要大量的内存和处理时间（Leskovec 等人，2020）。PCY（Park-Chen-Yu）算法通过在第一遍扫描中创建哈希表、对项目对进行哈希并识别频繁项目对来改进 Apriori。多阶段算法通过在 PCY 算法的第一遍和第二遍扫描之间添加额外的扫描来哈希项目对，从而进一步改进。多哈希算法通过创建多个哈希表来修改 PCY 算法的第一遍扫描。Toivonen 算法是 PCY 的另一种改进。Toivonen 算法的主要重点是通过处理随机数据样本而非整个数据集来减少内存需求。该算法分两个阶段工作。第一阶段，对事务进行随机抽样，并发现频繁项集。根据样本中发现的频繁项集，算法为整个数据集生成候选项集。第二阶段，算法根据整个数据集验证生成的候选项集，以确保在抽样阶段没有遗漏任何频繁项集。

随机化算法选择适合主内存大小的篮子随机样本。SON 算法通过为篮子分配多个段来改进这一点，以便每个段的所有频繁项集都可以在主内存中找到。衰减窗口技术用于计算流中的频繁项集（例如 IMDB 用于电影评分的那种）。

## 10.3 社交网络分析

社交媒体是营销人员和其他研究人员广泛使用的主要渠道。本节概述了社交网络分析，这是社交媒体分析不可或缺的一部分，并说明了一些用于社区检测的算法。

## 10.3.1 社交网络——简介与概述

一个由实体（通常是人或组织）组成的集合参与社交网络。网络有多种类别，例如友谊网络（Facebook）、关注者网络（Twitter、LinkedIn）、偏好相似性网络（Instagram）、交互网络（电子邮件、WhatsApp）以及合著网络（Wikibooks）。

网络结构可以用图来表示。这里，顶点是个人或组织，边是顶点之间的相互依赖关系，代表友谊、共同兴趣或协作活动。如果关系有相关权重，可以通过在边上标注适当的数字来表示。这些图可以是有向的或无向的。例如，Facebook用户的友谊网络图是无向的。在Twitter上，一个人‘A’可能关注另一个人‘B’，但‘B’可能不关注‘A’。这体现了一种单向（或‘有向’）关系。

网络分析中常见的测量类别包括以下（Al-Taie, 2017）：

- **网络连接**包括传递性、多重性、同质性、相互性和互惠性。
- **网络分布**包括节点间距离、度、中心性、测地距离和密度。
- **网络分割**，包括凝聚子群、派系、聚类系数、k-核和块模型。

网络图可能非常复杂，涉及边权重/概率、有向/无向图等特征。一个图可以有多个顶点，这导致了高维度。一个大图可能是稀疏的。所有这些情况可能需要非穷尽且非精确的解决方案。常用聚类分析中使用的距离度量包括欧几里得距离、杰卡德距离、余弦距离等。然而，在社交网络中，我们使用不同的度量，如节点的度、边的介数、节点的接近中心性、网络连接、网络分布和网络分割。由此可见，我们之前学习的常见聚类技术不能直接应用于社交网络图的聚类。

## 10.3.2 图论基础

图是一种有助于指定对象及其关系的数据结构。图由有限个节点（或顶点）和边组成。边是节点对的集合。图可以大致分类如下。图示表示见图10.2。

- 完全图包含所有节点对之间的边。
- 符号图包含带有正号或负号的边。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_341_0.png)

图 10.2 图的类型

![](img/91137c9ca9c22076d6a8198bb3ca97fa_341_1.png)

图 10.3 图、关联矩阵、邻接矩阵

- 有向图包含具有指定方向的边。边 e (u, v) 表示方向是从 u 到 v。边 e (u, v) 与 e (v, u) 不同。
- 加权图在边上包含权重。

在本章中，我们将对无向且无权重的完全符号图进行计算。

我们如何表示一个图以进行计算？方法有很多。让我们看看一些可能性——邻接表、邻接矩阵（见图10.3）和关联矩阵（见图10.3）。邻接表是表示有限图的无序列表的集合。邻接表中的每个无序列表描述了图中特定顶点的邻居集合。虽然所需空间较少，但元素的访问时间较长。邻接矩阵是一个二维矩阵，其中行代表源顶点，列代表目标顶点。关联矩阵是一个二维矩阵，其中行代表顶点，列代表边。条目表示行顶点与列边之间的关联关系。

## 10.3.3 理解 NetworkX 包

NetworkX 是一个 Python 库，旨在构建、操作和分析复杂网络的结构、动态和功能。在 NetworkX 中，节点可以是任何可哈希对象，例如文本字符串、图像、XML 对象、另一个图、自定义节点对象等。让我们通过各种教程深入了解 NetworkX。

### 教程 10.3.1 NetworkX 图示例

导入 NetworkX Python 包。参考：https://networkx.org/

```
import networkx as nx
```

创建一个没有节点和边的空图。

```
G = nx.Graph()
```

从库中构建一个标准图 - petersen_graph

```
G = nx.petersen_graph()
```

绘制图 - 图 10-4

```
nx.draw(G, with_labels=True, font_weight='bold')
nx.draw_shell(G, nlist=[range(5, 10), range(5)],
              with_labels=True, font_weight='bold')
```

熟悉 NetworkX 命令：

```
import matplotlib.pyplot as plt
import networkx as nx
```

从库中构建一个标准图 - karate_club_graph

```
G = nx.karate_club_graph()
nx.density(G)   # 0.139
nx.info(G)      # 34 nodes and 78 edges
G.nodes()
(0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20,
21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33))
```

找到具有最大度的节点

```
n = len(G.nodes())
for i in range(n):
    deg = nx.degree(G,i)
    if (maxDeg < deg):
        maxDeg = deg
        nn = i
    print(i, nx.degree(G,i))
print('node number', nn, 'has the maximum degree', maxDeg)
```

节点编号 33 的最大度为 17

绘制节点度的直方图

```
plt.plot(nx.degree_histogram(G))
plt.xticks(range(0,19,2))
plt.ylabel('frequency',fontsize=14)
plt.xlabel('degree of node',fontsize=14)
```

见图 10-5：节点度的直方图

```
G._adj # 邻接矩阵
```

常用的 NetworkX 函数如下所列（networkx, 2023）。这些教程有助于更好地理解其中一些 NetworkX 函数（图 10.4）。

- degree(G[, nbunch, weight])：图中单个节点或一组节点的度视图。
- degree_histogram(G)：生成一个列表，详细说明图中每个度值的频率。
- density(G)：计算并返回图的密度。
- info(G[, n])：提供整个图 G 或特定节点 \(n\) 的信息摘要。
- is_empty(G)：返回一个布尔值，指示图 G 是否没有边。
- number_of_nodes(G)：确定并返回图中存在的节点数量。
- neighbors(G, n)：提供图中与指定节点 \(n\) 相连的节点列表。
- common_neighbors(G, u, v)：识别并返回图中两个节点 u 和 v 的共同邻居。
- number_of_edges(G)：提供图 G 中的边数。
- density(G)：计算并返回图的密度。
- is_weighted(G[, edge, weight])：返回一个布尔值，指示图 G 是否具有加权边。
- is_negatively_weighted(G[, edge, weight])：确定图 G 是否具有负权重边，并相应返回布尔值。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_343_0.png)

![](img/91137c9ca9c22076d6a8198bb3ca97fa_344_0.png)

- is_path(G, path)：检查并返回一个布尔值，指示图中是否存在指定路径。
- path_weight(G, path, weight)：计算并返回与指定路径相关的总成本，考虑指定的权重（图 10.5）。

## 10.3.4 社交网络分析

社交媒体为全球数十亿人提供了互动、分享、发帖和参与众多活动的机会。社交媒体实现了随时随地的连接和互动。这使得营销研究人员能够以传统营销中闻所未闻的规模和程度，密切且不引人注目地观察人类情感和行为（Zafarani et al., 2014）。社交网络分析有助于理解社交网络中的实体、它们的关系及其行为。同质性是相似个体倾向于建立联系的趋势。影响是一个个体影响另一个个体的过程。混淆是环境使个体变得相似的影响。社交网络中的相似性基于许多因素——社会学、经济学、文化、地理、兴趣、活动、行为等。

社交网络分析的一项主要任务是社区检测。本节旨在熟悉社区检测算法，并讨论/演示两种算法。

在社交网络中，个体（节点）通常参与多个社区，这对传统聚类算法在社区检测中构成了挑战。一种将节点划分为社区的实用方法涉及评估边的介数，这是 Girvan-Newman 算法的核心概念。完全二部图由两组节点组成，所有可能的边连接不同组中的节点。检测完全二部图使用的技术类似于用于识别频繁项集的技术。

另一种社区识别方法涉及将图迭代划分为大小大致相等的部分。谱方法利用

## 10.3.5 边的介数

将节点划分为社区的一种方法是测量边的介数。让我们假设一个简单的情况——一个无向无权图 G。假设图 G 中所有可能的节点对 {a1 ... an} 之间总共有 P 条最短路径。假设 ‘p’ 是经过给定节点对 {ai, aj} 的最短路径数量。边 {ai, aj} 的介数可以表示为分数 p/P。

图 10.6a 展示了一个社区成员之间的连接性。表 10.7a 显示了每对节点之间的最短路径。注意共有 21 条最短路径（P = 21）。表 10.7b 显示了每条边的介数，根据上述公式（p/P）计算得出。例如，如表 10.7a 所示，边 AC 位于五条最短路径中。它们是 AC、ACD、ACDE、ACDF 和 ACDFG。因此（p = 5）。
所以，边 AC 的介数 = p/P = 5/21 = 0.24
边 CD 具有最高的介数 0.57。因此，将其移除，生成两个簇，如图 10.6b 所示。
对各个簇重复上述过程，直到我们得到最优数量的簇。

## 表 10.7 边的介数——一个示例

| | (a) 每对节点间的最短路径 | | | (b) 每条边的介数 | | | |
|---|---|---|---|---|---|---|---|
| | 起始节点 | 目标节点 | 最短路径 | 边 | p | P | 介数 = p/P |
| 1 | A | B | AB | AB | 1 | 21 | 0.05 |
| 2 | A | C | AC | AC | 5 | 21 | 0.24 |
| 3 | A | D | ACD | BC | 5 | 21 | 0.24 |
| 4 | A | E | ACDE | CD | 12 | 21 | 0.57 |
| 5 | A | F | ACDF | DE | 4 | 21 | 0.19 |
| 6 | A | G | ACDFG | DF | 10 | 21 | 0.48 |
| 7 | B | C | BC | FG | 6 | 21 | 0.28 |
| 8 | B | D | BCD | | | | |
| 9 | B | E | BCDE | | | | |
| 10 | B | F | BCDF | | | | |
| 11 | B | G | BCDFG | | | | |
| 12 | C | D | CD | | | | |
| 13 | C | E | CDE | | | | |
| 14 | C | F | CDF | | | | |
| 15 | C | G | CDFG | | | | |
| 16 | D | E | DE | | | | |
| 17 | D | F | DF | | | | |
| 18 | D | G | DFG | | | | |
| 19 | E | F | EDF | | | | |
| 20 | E | G | EDFG | | | | |
| 21 | F | G | FG | | | | |

## 10.3.6 社区检测：Girvan-Newman 算法

Girvan-Newman 算法（Girvan & Newman, 2002）提供了一种使用广度优先搜索计算边介数的有效技术。然后，逐一移除介数最高的边。网络分解成更小的部分或社区（图 10.7）。

(a) 原始图

(b) 两个簇的解决方案

**图 10.7** Girvan-Newman 算法

## 教程 10.3.2 社区检测教程 – Girvan Newman 算法

```python
import networkx as nx
from networkx.algorithms.community.centrality import girvan_newman
import matplotlib.pyplot as plt
```

从库中构建一个标准图 - karate_club_graph

```python
kClubGraph = nx.karate_club_graph()
```

用于识别簇的 Girvan_newman 算法

```python
community_structure = girvan_newman(kClubGraph)
clusters = []
for cluster in next(community_structure):
    clusters.append(list(cluster))
    color_map = []
```

绘制原始图 - 图 10-7 (a)

```python
nx.draw(kClubGraph, node_color=color_map, with_labels=True, font_size=16)
plt.show()
```

标记社区簇

```python
color_map = []
for node in kClubGraph:
    if node in clusters[0]:
        color_map.append('cyan')
    else:
        color_map.append('orange')
```

显示出现的簇 - 图 10-7 (b)

```python
nx.draw(kClubGraph, node_color=color_map, with_labels=True, font_size=16)
plt.show()
```

## 10.3.7 社区检测：相关性聚类

相关性聚类旨在根据项目之间的相似性对项目进行聚类。目标可以是最小化不一致的数量（流行方法）或最大化一致的数量。

相关性聚类（CC）使用基于网络图的解决方案。给定一个具有 n 个顶点的图，每条边 u-v 被标记为 '+'（节点 u, v 相似）或 '-'（节点 u, v 不相似）。产生一个节点划分，使其尽可能与边标签一致。目的是最大化簇内 '+' 边的数量和簇间 '-' 边的数量。与其他聚类算法（如 k-means 和 k-median）不同，相关性聚类中的簇数量无需事先指定。这也可以扩展到现实场景，我们部署相似性度量来识别数据集中相似和不相似的实体，并相应地对它们进行分组。我们将讨论 Ailon 等人（2008）提出的 CC-Pivot 相关性聚类算法，并通过教程进行演示。

## CC-Pivot 算法

1.  在图 G 中随机选择一个节点。
2.  与其所有具有 '+' 边的节点形成一个簇。
3.  从图 G 中移除上述簇以形成 G'。
4.  对 G' 重复步骤 1 到 3，直到不再有正边。

## CC-Pivot—示例

在以下教程中，我们分析西弗吉尼亚州一个学生兄弟会的亲密程度。单元格值表示他们在一周内互动的次数。我们打算为不同的新年派对学生分组。我们希望派对的组织方式是学生们彼此最熟悉（图 10.8 和 10.9）。

图 10.9 西弗吉尼亚学生兄弟会-聚类

## 教程 10.3.3 社区检测 - 西弗吉尼亚学生兄弟会

数据设置

```python
import pandas as pd
```

从 GitHub 下载文件；参考 {{Sundararajan, 2023}} 获取数据文件

```python
d=pd.read_csv('WV-fraternity.csv')
d.shape           # (116, 58)
dataset = d.iloc[0:58]
dataset.shape   # (58, 58)
```

我们取矩阵中所有值的平均值。

```python
mean = dataset.mean().mean()   # 1.892
```

## 教程 10.3.3.1 构建显示学生连接性的图

构建一个包含 58 个节点的图，每个节点代表一名学生

```python
import networkx as nx
G=nx.Graph()           # 创建一个空图
for i in range(58):    # 创建 58 个节点，每个节点表示一名学生
    G.add_node(i)
```

检查数据集的每个单元格（58x58 个单元格）。值大于平均值表示学生之间存在友谊。如果单元格值 > 平均值，则添加连接所表示节点的边

```python
friendship_threshold = 2
for i in range(len(dataset)):
    for j in range(len(dataset)):
        if dataset.iloc[i][j] >= friendship_threshold:
            G.add_edge(i,j)
G.number_of_edges() # 图中有 596 条边。
```

绘制图

```python
nx.draw(G, with_labels=True, font_weight='bold', font_size=10,
        font_color='w',
        node_size=1024)
```

参见图 10-8：西弗吉尼亚学生兄弟会社区
可能有 58x58 = 3364 条可能的边。其中，我们形成了 596 条边，这些边的连接强度 >= 平均值

## 教程 10.3.3.2 CC-Pivot 聚类算法

现在，我们使用一个简单的聚类算法处理此数据集（算法由 Ailon 和 Charikar 提出）。我们随机选取节点，并按顺序围绕其邻居构建簇。

```python
import random
class charikar:
    def __init__(self,G):
        self.clusters = []
        self.G = G
    def ccpivot(self):
        " Treats existing edge as '+' and non-existing edge as '-'"
        while len(self.G.nodes())>0:
            # Randomly picks a node as the pivot
            vs = random.sample(self.G.nodes(),1)
            v  = vs[0]
            # Obtain the cluster from its set of positive neighbors
            Av = [v]
            # Note: neighbors() returns a list of nodes connected to node n.
            for u in self.G.neighbors(v):
                Av.append(u)
            self.clusters.append(Av)
            # Remove this cluster from the graph
            self.G.remove_nodes_from(Av)
            # the loop now iterates on v'
        return self.clusters
```

返回每个节点的簇编号：

```python
def clusterise(cluster):
    clusternumber={}
    c=0
    for i in cluster:
        c=c+1
        for v in i:
            clusternumber[v]=c
    return clusternumber
```

## 教程 10.3.3.3 使用 CC-Pivot 算法对节点进行聚类

生成的簇表示根据特定学生的连接关系，可以将其分配到的社团组别。

```python
T=G.copy()
# Random seed helps in the reproducibility of results on repeated trials
random.seed(0)
test=charikar(T)
c=test.ccpivot()
# Check the number of clusters that emerge
print(len(test.clusters))  # ~ 7
```

仅对具有 1 或 2 条边的节点进行聚类。移除仅有一条/两条边的节点，并将它们组成一个簇。

```python
clusters = test.clusters.copy()
to_be_added=[]
for i in clusters:
    if len(i)>2:
        pass
    else :
        print(i)
        for j in i:
            to_be_added.append(j)
        test.clusters.remove(i)
test.clusters.append(to_be_added)
```

## 教程 10.3.3.4 性能指标

```python
TP=0
FP=0
TN=0
FN=0
```

`clusternumber` 是一个列表，存储每个节点的簇编号。

```python
clusternumber=clusterise(test.clusters)
for n in G.nodes():
    for v in G.nodes():
        if v!=n:
            # neighbors(): Returns a list of nodes connected to node n.
            if v in G.neighbors(n):
                if clusternumber[n]==clusternumber[v]:
                    TP=TP+1
                else :
                    FN=FN+1
            else:
                if clusternumber[n]==clusternumber[v]:
                    FP=FP+1
                else:
                    TN=TN+1
```

打印模型的准确率。

```python
Accuracy=(TP+TN)/(TP+TN+FP+FN)
print('Accuracy of the model= ',Accuracy) # 0.70
```

绘制簇以进行可视化理解。

```python
import numpy as np
cp =['b','g','r','c','m','y','b']
ClusterLabel = list(np.arange(0,58))
nNum   = list(np.arange(0,58))
for i in nNum:
    ClusterLabel[i] = clusternumber[i]
nx.draw(G, with_labels=True,
        font_weight='bold', font_color='w', font_size=10,
        node_color = ClusterLabel, node_size=1024)
```

参见图 10-9：西弗吉尼亚学生兄弟会 - 聚类。

```
ClusterLabel
Cluster Labels for Nodes 0..57, in order
[7, 3, 1, 1, 4, 1, 1, 4, 1, 6, 1, 5, 3, 1, 1, 1, 1, 1, 5, 1, 1, 3, 2, 7,
3, 7, 1, 7, 4, 7, 5, 7, 6, 1, 1, 1, 2, 2, 1, 6, 5, 7, 7, 4, 4, 7, 2, 3, 1,
5, 2, 7, 2, 1, 1, 1, 1, 5]
```

## 10.4 推荐系统

货架空间的限制使得实体零售商无法在商店中储存所有类型的产品。畅销品可以被展示，而其他产品则会被遗忘。在线购物网站则不受此限制，因为它们可以维护一个包含大量商品及其特征的在线目录。

网站根据个人偏好为电影、书籍、产品、服务或内容等项目提供推荐。这些网站根据我们之前的评分、购买记录、网站行为等建立个人档案；或者基于具有相似档案的人群所表现出的兴趣。它们使用推荐系统来帮助用户发现新的、旧的、流行的或小众的内容、产品、服务等。推荐系统主要有两种类型——协同过滤和基于内容的过滤。

## 10.4.1 基于内容的推荐

基于内容的过滤推荐具有与用户已评分项目相似的“特征属性”的项目。参见表 10.8。即使没有其他用户对这些项目进行评分，你也可以进行推荐。然而，这种方法倾向于只推荐与当前用户已评分项目相似的项目。这导致推荐缺乏多样性和新颖性。此外，基于内容的推荐系统依赖于对项目相关特征的捕捉，这具有挑战性。

表 10.8 基于内容的推荐

| 特征 | Samsung M13 | Realme 50A | Nokia G21 | Redmi Note 11 |
| :--- | :--- | :--- | :--- | :--- |
| 屏幕尺寸 | 6.6 | 6.6 | 6.5 | 6.43 |
| 屏幕类型 | LCD | LCD | TFT | Amoled |
| 内存 (GB) | 6 | 4 | 6 | 6 |
| 存储 (GB) | 128 | 64 | 128 | 128 |
| 重量 (g) | 207 | 193 | 191 | 179 |
| 价格 (₹) | 13,000 | 11,500 | 13,300 | 15,000 |
| 用户评分 | 7 | 6 | 8 | 9 |

表 10.8 显示每个特征的量纲不同。在计算之前，必须使用最小-最大标准化 (x−μ)/范围、z 分数标准化 (x−μ)/σ 等方法将特征缩放到单一量纲。这是为了避免具有较大值范围的特征产生偏差，并真实地表示特征的变化。

## 10.4.2 协同过滤

协同过滤基于 (a) 用户对*相似项目*的*评分*（实际上是排名），或 (b) 对该项目进行过评分的*具有相似档案的用户*的评分来推荐项目（Leskovec 等人，2020）。前者被称为基于项目的协同过滤，后者被称为基于用户的协同过滤。

协同过滤算法使用一个用户-项目矩阵来表示用户对项目（例如电影、新闻、产品等）的评分。参见表 10.9。这个*效用矩阵*可用于识别用户和项目之间的相似性。基于此信息，算法可以为特定用户进行个性化推荐。这些矩阵通常是稀疏的，因为用户可能不知道绝大多数项目，即使知道，他们可能也只对少数项目进行了评分。如果用户对相似项目进行了评分，那么基于项目的协同过滤比基于用户的协同过滤算法更有效且更易于实现。它在计算上也更高效，因为相似性矩阵可以预先计算并存储以供快速查找。

协同过滤可以被表述为一个依赖于迭代优化的机器学习问题。用户 X 的预测评分，表示为 Rx，是效用（用户 × 项目）的函数：

用户 X 的预测评分 = Rₓ = f [效用 (用户 × 项目)]

假设，
G-Mean = 项目的全局平均评分，

表 10.9 效用矩阵 y（用户-项目）

| | KP-1 | KP-2 | KP-3 | KP-4 | EX-1 | EX-2 | Omen-1 | Omen-2 | Schindler's List | Forrest Gump |
|---|---|---|---|---|---|---|---|---|---|---|
| User1 | 7.6 | | | | 8.1 | 3.8 | | | ? | |
| User2 | 6.0 | 7.2 | 7.1 | ? | | | | | 8.0 | |
| User3 | 8.0 | | | | | | 7.5 | 6.2 | 9.2 | |
| User4 | 7.5 | | | | | | | | 9.0 | 8.8 |

U-Mean-Diff = 用户 X 的平均评分与关于相似类别项目的全局平均值的差值。

K 个最近邻评分的加权平均值 = Σi=1..k 相似度 (Ux, Ui) * 评分 (Ui)

协同过滤的一般公式可以表示如下：

X 的预测评分 = Rx = G – Mean + U-Mean-Diff + 相似度 (U, Ui) * 评分 (Ui)。

## 10.4.3 协同过滤（用户-用户）— 示例

让我们进行一个基于用户-用户的协同过滤练习，根据表 10.10 所示的效用矩阵（评分范围为 0 到 10），预测 User1 对《辛德勒的名单》的评分。步骤如下所述。

### 步骤 I 中心化和缩放

用户在评分项目时的心理不同。有些用户慷慨地给出较高评分，例如 5–10，而有些用户可能比较吝啬，给出较低范围的评分。

表 10.10 用户-用户协同过滤—数据预处理

(a) 求行均值（用户平均评分）

| | KP-1 | KP-2 | KP-3 | KP-4 | EX-1 | EX-2 | Omen-1 | Omen-2 | Schindler's List | Forrest Gump | Mean |
|---|---|---|---|---|---|---|---|---|---|---|---|
| User1 | 7.6 | | | | 8.1 | 3.8 | | | | | 6.5 |
| User2 | 6 | 7.2 | 7.1 | | 9 | | | | 8 | | 7.46 |
| User3 | 8 | | | | 8 | | 7.5 | 6.2 | 9.2 | | 7.64 |
| User4 | 7.5 | | | | 8 | | | | 9 | 8.8 | 8.325 |

(b) 中心化 (X-μ)

| | KP-1 | KP-2 | KP-3 | KP-4 | EX-1 | EX-2 | Omen-1 | Omen-2 | Schindler's List | Forrest Gump | Row Sum |
|---|---|---|---|---|---|---|---|---|---|---|---|
| User1 | 1.1 | | | | 1.6 | -2.7 | | | | | 0 |
| User2 | -1.46 | -0.26 | -0.36 | | 1.54 | | | | 0.54 | | 0 |
| User3 | 0.36 | | | | 0.36 | | -0.14 | -1.44 | 0.86 | | 0 |
| User4 | -0.825 | | | | -0.325 | | | | 0.675 | 0.475 | 0 |

(c) 用新的行均值（零）填充缺失值

| | KP-1 | KP-2 | KP-3 | KP-4 | EX-1 | EX-2 | Omen-1 | Omen-2 | Schindler's List | Forrest Gump |
|---|---|---|---|---|---|---|---|---|---|---|
| User1 | 1.1 | 0 | 0 | 0 | 1.6 | -2.7 | 0 | 0 | 0 | 0 |
| User2 | -1.46 | -0.26 | -0.36 | 0 | 1.54 | 0 | 0 | 0 | 0.54 | 0 |
| User3 | 0.36 | 0 | 0 | 0 | 0.36 | 0 | -0.14 | -1.44 | 0.86 | 0 |
| User4 | -0.825 | 0 | 0 | 0 | -0.325 | 0 | 0 | 0 | 0.675 | 0.475 |

范围，例如3–7。对于习惯给出5–10分评价的用户，‘6’分可能意味着负面评价。然而，对于习惯给出3–7分评价的用户，‘6’分可能被视为正面评价。为避免此类偏差，我们将首先通过从单元格值中减去其平均评分（X–μ）来对评分进行中心化处理。表10.10a显示了用户维度（行维度）的平均值。表10.10b显示了每个非空单元格值X围绕均值中心化后的结果。表10.10c显示了用零填充的缺失值。（注意，零是中心化后数据的行平均值。）如果使用不同的量纲，我们必须将数据标准化到同一尺度。

## 第二步：计算用户1与评价了所讨论项目的其他用户之间的余弦相似度

下一步是计算用户1与评价了电影《辛德勒的名单》的其他用户之间的相似度。如第8章示例所示，余弦相似度表示如下：
余弦（用户1，用户2）= 用户1·用户2 / ||用户1||·||用户2||
余弦相似度值范围从−1到1，值越高表示相似度越大。表10.11a显示了用户维度评分的L2范数||用户-X||的计算。这是通过用户评分的行平方和的平方根计算得出的。表10.11b显示了点积——用户1·用户2、用户1·用户3和用户1·用户4的计算。表10.11c显示了用户1与用户2、用户3和用户4的余弦相似度计算。

表10.11 用户-用户协同过滤——余弦相似度
(a) ||用户X||

| | 功夫熊猫-1 | 功夫熊猫-2 | 功夫熊猫-3 | 功夫熊猫-4 | 驱魔人-1 | 驱魔人-2 | 凶兆-1 | 凶兆-2 | 辛德勒的名单 | 阿甘正传 | √(平方和) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 用户1 | 1.210 | 0.000 | 0.000 | 0.000 | 2.560 | 7.290 | 0.000 | 0.000 | 0.000 | 0.000 | 3.326 |
| 用户2 | 2.132 | 0.068 | 0.130 | 0.000 | 2.372 | 0.000 | 0.000 | 0.000 | 0.292 | 0.000 | 2.234 |
| 用户3 | 0.130 | 0.000 | 0.000 | 0.000 | 0.130 | 0.000 | 0.020 | 2.074 | 0.740 | 0.000 | 1.758 |
| 用户4 | 0.681 | 0.000 | 0.000 | 0.000 | 0.106 | 0.000 | 0.000 | 0.000 | 0.456 | 0.226 | 1.211 |

(b) U1与U2、U3和U4的点积

| | 总和 |
|---|---|
| U1.U2 | -1.606 | 0.000 | 0.000 | 0.000 | 2.464 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.858 |
| U1.U3 | 0.396 | 0.000 | 0.000 | 0.000 | 0.576 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | 0.972 |
| U1.U4 | -0.907 | 0.000 | 0.000 | 0.000 | -0.520 | 0.000 | 0.000 | 0.000 | 0.000 | 0.000 | -1.428 |

(c) U1与U2、U3和U4的余弦相似度
图例：功夫熊猫：KP；驱魔人：Ex；用户-用户评分；余弦相似度 = U1.U2/||U1||.||U2||

| | 功夫熊猫-1 | 功夫熊猫-2 | 功夫熊猫-3 | 功夫熊猫-4 | 驱魔人-1 | 驱魔人-2 | 凶兆-1 | 凶兆-2 | 辛德勒的名单 | 阿甘正传 | 余弦相似度 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 用户1 | 7.6 | | | | 8.1 | 3.8 | | | 8.6 | | |
| 用户2 | 6 | 7.2 | 7.1 | ? | 9 | | | | 8 | | 0.115 |
| 用户3 | 7 | | | | 8 | | 7.5 | 6.2 | 9.2 | | 0.166 |
| 用户4 | 7.5 | | | | 8 | | | | 9 | 8.8 | -0.354 |

例如，

```
||用户1|| = 用户1所有评分的平方和的平方根
= √ (1.1**2 + 1.6**2 + (-2.7)**2)
= √ (1.21 + 2.56 + 7.29) = 3.326
||用户2|| = 用户2所有评分的平方和的平方根
= √ ((-1.46)**2 + (-0.26)**2 + (-0.36)**2 + 1.54**2 +0.54**2)
= √ (2.132 + 0.068 + 0.13 + 2.732 + 0.292) = 2.234
用户1·用户2 = 点积 {对应单元格相乘并求和}
= 1.1 * (-1.46) + 1.6 * 1.54 = 0.858
余弦（用户1，用户2）= 用户1·用户2 / ||用户1||·||用户2||
= 0.858/ (3.326 x 2.234) = 0.115
同理，
余弦（用户1，用户3）= 0.972/ (3.326 x 1.758) = 0.166
余弦（用户1，用户4）= - 1.428/ (3.326 x 1.211) = - 0.354
```

## 第三步：基于K个最近邻的评分预测用户1的评分

考虑‘k’个最近邻的相似度评分。设‘k’ = 2。从表10.11c中，我们观察到用户2和用户3似乎与用户1最接近，相似度度量分别为0.115和0.166。通过加权平均，我们可以预测用户1对《辛德勒的名单》的评分如下：

```
用户1对《辛德勒的名单》的评分 =
[用户2对《辛德勒的名单》的评分 * 余弦（用户1，用户2） +
用户3对《辛德勒的名单》的评分 * 余弦（用户1，用户3）] / [余弦（用户1，用户2） +
余弦（用户1，用户3）]= [8 * 0.115 + 9.2 * 0.166] / [0.115 + 0.166] = 8.6
因此，预测用户1对《辛德勒的名单》的评分为8.6！
```

解释：对《辛德勒的名单》的预测评分为8.6，这表明，基于协同过滤模型，用户1很可能对该电影持正面看法。此预测是基于具有相似偏好的用户评分的统计估计。个人品味和主观因素可能会影响用户体验，预测评分作为推荐而非确定性结果。

## 10.4.4 协同过滤（基于项目）

在上述基于用户的协同过滤练习中，我们通过计算‘k’个行维度可用评分之间的余弦相似度，来获取所讨论用户与k个用户之间的相似度。类似地，如果我们计算‘k’个列维度评分之间的相似度，就可以计算基于项目的协同过滤。这种方法有助于基于用户先前评价过的k个相似项目来预测用户的评分。例如，我们可以基于用户2对《功夫熊猫-1》、《功夫熊猫-2》和《功夫熊猫-3》的评分，来预测其对《功夫熊猫-4》的评分。

## 10.4.5 UV分解

请注意，电影评分基于众多特征，如类型、语言、导演、演员、摄影、音乐和故事。这些评分可能是显式获取的，也可能来自用户评论文本。无论如何，用于分析的多产品或服务特征的综合评分是不可用的。UV分解方法从底层特征总结的角度来处理这个问题。

假设一个具有m行n列的效用矩阵M。我们的任务是找到两个矩阵U（n行d列）和V（d行m列），使得U.V能很好地近似M。

$[M]_{n \times m} \approx [U]_{n \times d}[V]_{d \times m}$

通过这样做，我们将特征总结并降维到d维，使我们能够紧密地表征用户和项目。维度d通过迭代试验得出。机器学习技术可以有效地实现这一点。一旦确定了U和V矩阵，我们就可以从中计算M的缺失值。

在我们的例子中，M是4×10，U是10×2，V是2×4；2是我们期望计算的底层特征的降维维度。见表10.12。最初，我们用随机值填充U和V矩阵。我们将计算U.V，并找出与矩阵M实际值的偏差。前一步将被多次处理以最小化偏差或误差。一旦误差收敛，我们就得到了每个单元格都有非空值的U和V。由此，我们可以计算矩阵M中缺失值（评分）的预测值。

表10.12 UV分解

| 7.6 | | | 8.1 | 3.8 | | | ? | | | U01 | U02 | | V11 | V12 | V13 | V14 |
| 6 | 7.2 | 7.1 | ? | 9 | | | | 8 | = | U11 | U12 | x | V21 | V22 | V23 | V24 |
| 7 | | | 8 | | 7.5 | 6.2 | 9.2 | | | U21 | U22 | | | | | |
| 7.5 | | | 8 | | | | 9 | 8.8 | | U31 | U32 | | | | | |
| | | | | | | | | | | U41 | U42 | | | | | |
| | | | | | | | | | | U51 | U52 | | | | | |
| | | | | | | | | | | U61 | U62 | | | | | |
| | | | | | | | | | | U71 | U72 | | | | | |
| | | | | | | | | | | U81 | U82 | | | | | |
| | | | | | | | | | | U91 | U92 | | | | | |

# 总结

数据可以基于底层概率分布的参数进行建模。当这种近似（到某个底层概率分布）不可能时，我们使用通用的计算算法。其中一些算法可能使用某些统计摘要，但主要仍是非统计性的。计算技术的常见例子包括谷歌PageRank、购物篮分析、推荐系统、社交网络分析等。

# 购物篮分析

数据中的某些模式可能反复出现。那些出现频率高的模式被称为频繁模式。模式可以是子结构、序列或项目。频繁项集挖掘旨在发现大型事务数据集中项目之间的关联和相关性。购物篮分析（MBA）就是这样一个应用。在此过程中，我们通过分析客户“购物篮”中物品之间的关联和相关性，来研究客户的购买习惯。

支持度表示项集在事务数据集中出现的频率。置信度是项集A的存在意味着项集B也存在的概率。关联规则意味着如果项集A发生，那么项集B也会以一定的概率发生。频繁项集的任何子集必须是频繁的。因此，如果一个项集是非频繁的，那么它的超集就不应该被生成——这条规则被称为Apriori剪枝原则。

Apriori算法是零售分析中用于购物篮分析的流行工具。与Apriori算法类似，频繁模式增长算法也提供了一种从大型事务日志数据集中提取关联规则的有效方法。两者现在都广泛应用于点击流分析、交叉销售推荐引擎、信息安全、生物信息学等领域。

Apriori算法在处理大型数据集时需要大量内存和处理时间。因此，开发了增强算法，如PCY、多阶段、多哈希、随机化和SON，以处理大数据，特别是数据流。

# 社交网络分析

社交网络分析帮助我们理解社区中的实体及其关系。社交网络结构可以表示为一个图。这里，顶点是个人或组织，链接是顶点之间的相互依赖关系，代表友谊、共同兴趣或协作活动。如果关系有权重，可以通过在边上标记适当的数字来表示。这些图可以是有向的或无向的。

社会网络分析中常见的测量类别包括——网络连接、网络分布和网络分割。社会网络关系往往呈现聚集性。然而，网络图聚类面临诸多挑战，使其计算成本高昂。此外，聚类中常用的统计方法在此可能并不适用。

社会网络中有多种社区检测方法。Girvan-Newman算法通过逐步移除原始网络中的边来检测社区。相关聚类旨在根据项目间的相似性进行聚类。其目标可以是最小化不一致的数量（常用方法）或最大化一致的数量。完全二部图包含两组节点。我们可以使用寻找频繁项集的技术，从一组节点中找出完全二部图。

# 推荐系统

货架空间的限制使得实体零售商无法在店内存储所有类型的产品。畅销品可以被展示，而其他产品则被遗忘。在线购物网站不受此限制，因为它们可以维护包含大量商品及其特征的在线目录。网站根据个人偏好为电影、书籍、产品、服务或内容等项目提供推荐。这些网站根据我们之前的评分、购买行为、网站行为等建立个人档案；或者基于具有相似档案的人群所表现出的兴趣。它们采用推荐系统来帮助用户发现新的、旧的、流行的或小众的内容、产品、服务等。

推荐系统主要有两种类型——协同过滤和基于内容的过滤。基于内容的过滤推荐具有与用户已评分项目相似的“特征”的项目。然而，它们往往只推荐与当前用户已评分项目相似的项目。这导致推荐缺乏多样性和新颖性。此外，基于内容的推荐系统依赖于捕获项目的相关特征，这具有挑战性。

协同过滤基于以下方式推荐项目：(a) 用户对相似项目的评分（实际上是排名），这些项目是用户已评分的；或 (b) 具有相似档案的用户对相关项目的评分。前者称为项目-项目协同过滤，后者称为用户-用户协同过滤。如果用户对相似项目进行了评分，项目-项目协同过滤比用户-用户协同过滤算法更有效且更易于实现。它在计算上也更高效，因为相似性矩阵可以预先计算并存储以供快速查找。

产品或服务基于众多特征进行评分。多个特征的综合评分通常无法用于分析。UV分解方法从底层特征总结的角度来处理这个问题。一旦确定了U和V矩阵，我们就可以从中计算出X的缺失值。

# 问题

### 理解

- 1. 提供数据挖掘中计算技术的示例。
- 2. 描述频繁项集及其在各个领域的应用。
- 3. 用几句话总结购物篮分析的关键概念和应用。
- 4. 定义Apriori原理。
- 5. 描述Apriori算法。
- 6. 使用Apriori算法列出关联规则挖掘的基本原则。
- 7. 讨论高维数据空间中的关联规则挖掘。
- 8. 解释关联规则挖掘中支持度、置信度和提升度的概念。这些指标如何帮助理解数据中的模式？
- 9. 列出不同类型的社交网络并说明它们的区别。
- 10. 定义加权图。
- 11. 如何找到图中节点的邻居？
- 12. 用一个例子描述边的介数。
- 13. 简要说明关联矩阵和邻接矩阵。
- 14. 简要说明二部图。
- 15. 描述用于社区检测的Girvan-Newman算法。边的介数在此算法中扮演什么角色？
- 16. 简要说明相关聚类。
- 17. 简要说明用于相关聚类的CC pivot算法。
- 18. 定义距离度量Jaccard、余弦和TF-IDF，并给出合适的示例和应用。
- 19. 描述推荐系统中的UV分解。

## 分析

- 20. Apriori剪枝原理如何提高Apriori算法的效率？
- 21. 比较并对比Apriori算法、PCY算法、多阶段算法、多哈希算法和Toivonen算法在内存需求和效率方面的异同。
- 22. 解释与传统聚类相比，社会网络聚类面临的挑战。
- 23. 在聚类分析中，传统数据集与社会网络图在距离度量的选择上有何不同？
- 24. 解释社会网络中社区检测的概念，以及为什么传统聚类技术可能不直接适用。
- 25. 比较并对比用于计算的图的三种表示方式：邻接表、邻接矩阵和关联矩阵。
- 26. 讨论长尾现象为何需要推荐系统。
- 27. 描述推荐系统中的基于内容的过滤和协同过滤。比较并对比它们的优缺点。

## 应用

- 28. 假设你是一名零售经理。你将如何应用购物篮分析来改善商店布局并提升销售额？基于购物篮分析，你能提出交叉销售、向上销售和产品捆绑的具体策略吗？
- 29. 考虑金融服务中的一个场景，其中每个借记卡/信用卡账户都与一组支付相关联。在这种情况下，频繁项集可能有何价值？请举例说明。
- 30. 假设你是一名营销策略师。从Girvan-Newman算法等社区检测算法中获得的见解，如何帮助制定在社交媒体上进行定向广告或产品推广的策略？
- 31. 讨论社区检测算法如何增强社交媒体平台上的内容推荐系统。这可能给用户和内容创作者带来哪些好处？
- 32. 如何为销售多样化产品的电子商务平台实施基于内容的推荐系统？
- 33. 你将如何为一个用户基础有限的新在线书店实施协同过滤系统？
- 34. 在哪些场景下，用户-用户协同过滤可能优于项目-项目协同过滤，反之亦然？
- 35. 你能提供协同过滤被成功应用的真实世界应用示例吗？
- 36. 描述为电影推荐网站构建协同过滤算法的步骤。

## 练习

### 练习 10.1 用于识别频繁项集的Apriori算法

一家零售店的顾客购买记录如下。进行关联规则挖掘，满足最小支持度0.5和最小置信度0.5。（注意：强关联规则需同时满足最小支持度和最小置信度）。

```
['A', 'C', 'D'],
['B', 'C', 'E'],
['A', 'B', 'C', 'E'],
['B', 'E']
```

### 练习 10.2 关联规则挖掘——零食店

考虑一家零售店零食区的顾客购买记录如下。进行关联规则挖掘，满足最小支持度0.15和最小置信度0.6。

```
['cashews', 'cookies', 'chocolate'],
['cake', 'mixture', 'cookies'],
['dates', 'peanuts'],
['biscuits', 'peanuts'],
['crackers', 'peanuts'],
['cookies', 'dates'],
['mixture', 'apricots', 'peanuts', 'chocolate'],
['peanuts', 'cashews', 'cake', 'crackers'],
['apricots', 'dates', 'crackers', 'chocolate', 'cashews', 'peanuts']
```

### 练习 10.3 西弗吉尼亚大学兄弟会——最具影响力个体

参考教程10.6，我们分析了西弗吉尼亚大学一个学生兄弟会的亲密程度。这里我们有一个类似的数据集，其中单元格值表示学生的亲密程度，按1 ... 5的等级评分（无互动 ... 非常高互动）。找出网络中最具影响力的个体。

```
# 从GitHub下载数据集‘WV-fraternity.csv’
# 数据文件 - (Sundararajan, 2023)
```

### 练习 10.4 社会网络分析

计算图10.10中边的介数，并将网络图划分为两个聚类。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_362_0.png)

## 练习 10.5 推荐系统

使用下面的效用矩阵，预测用户2对《功夫熊猫4》的评分。

| 图例：功夫熊猫：KP；驱魔人：Ex；基于物品的评分 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| | KP-1 | KP-2 | KP-3 | KP-4 | EX-1 | EX-2 | Omen-1 | Omen-2 | 辛德勒的名单 | 阿甘正传 |
| 用户1 | 7.6 | | | | 8.1 | 3.8 | | | | |
| 用户2 | 6 | 7.2 | 7.1 | ? | 9 | | | | 8 | |
| 用户3 | 8 | 8.5 | 8.3 | 7.8 | 8 | | 7.5 | 6.2 | 9.2 | |
| 用户4 | 7.5 | 8 | 7.8 | 7.3 | 8 | | | | 9 | 8.8 |

# 参考文献

Ailon, N., Charikar, M., & Newman, A. (2008). 聚合不一致信息：排序与聚类。*ACM杂志, 55*(5). [https://doi.org/10.1145/1411509.1411513](https://doi.org/10.1145/1411509.1411513)
Girvan, M., & Newman, M. E. J. (2002). 社会与生物网络中的社区结构。*美国国家科学院院刊, 99*(12). [https://doi.org/10.1073/pnas.122653799](https://doi.org/10.1073/pnas.122653799)
Han, J., & Micheline Kamber, J. P. (2014). 数据挖掘。概念与技术，第3版（摩根考夫曼数据管理系统丛书）。载于*论文集——2013年国际机器智能研究与进展会议，ICMIRA 2013*。
Leskovec, J., Rajaraman, A., & Ullman, J. D. (2020). 大规模数据集挖掘。载于*生物计量学（第4期）*。剑桥大学出版社。[https://doi.org/10.1111/biom.12982](https://doi.org/10.1111/biom.12982)
networkx. (2023). *networkx*. [https://networkx.org/documentation/stable/tutorial.html](https://networkx.org/documentation/stable/tutorial.html)
Sundararajan, S. (2023). *MVA-ML*. [https://github.com/sun-sri/MVA-ML](https://github.com/sun-sri/MVA-ML)
Zafarani R, Abbasi MA, Liu H (2014) 社交媒体挖掘：导论。剑桥大学出版社

# 第11章
## 机器学习

![](img/91137c9ca9c22076d6a8198bb3ca97fa_364_0.png)

## 学习目标

- 理解监督机器学习技术的基础知识。
- 描述优化技术。
- 解释回归和分类中的梯度下降优化技术并演示其应用。
- 解释回归和分类中的正则化技术并演示其应用。
- 演示回归和分类中的交叉验证技术。
- 探索偏差-方差权衡、测试-训练收敛性和超参数调优。
- 理解用于提升模型性能的集成方法。

## 概述

本章将讨论监督机器学习技术及其在回归和分类中的应用。主题包括监督机器学习简介、优化、梯度下降、正则化、重采样、偏差-方差权衡、测试-训练收敛性、超参数调优和集成方法。我们将运用所学知识，使用Python解决回归和分类问题。

**补充信息** 在线版本包含补充材料，可访问 [https://doi.org/10.1007/978-981-99-0353-5_11](https://doi.org/10.1007/978-981-99-0353-5_11)。

© 作者，根据与Springer Nature Singapore Pte Ltd.的独家许可，2025
S. Sundararajan, *多元分析与机器学习技术*,
计算机系统与事务网络,
[https://doi.org/10.1007/978-981-99-0353-5_11](https://doi.org/10.1007/978-981-99-0353-5_11)

## 定义

偏差-方差权衡：增加模型的复杂度通常会增加其方差并减少其偏差。降低模型复杂度会增加其偏差并减少其方差。因此，两者之间存在权衡。

自助法：自助法通过随机有放回的方式进行重采样。另见“重采样”。

数据管道：一个机器学习任务可能由一系列任务组成。管道是scikit-learn软件包中提供的函数，用于定义和自动化此类工作流。

弹性网正则化：弹性网正则化结合了L1和L2正则化。当多个特征彼此相关时，弹性网很有用。另见“正则化”。

梯度下降：梯度下降是一种迭代优化技术，用于寻找可微函数的局部最小值。该技术可以找到优化指定损失函数的模型参数（系数）。

超参数：机器学习模型是一个数学模型，其参数从数据中学习。另一组参数在模型开发阶段手动设置，以促进有效的模型开发。这些被称为超参数。示例包括正则化参数、学习率α、k近邻中的k、支持向量机的超参数C和σ等。

K折交叉验证：K折交叉验证是一种重采样过程。在此过程中，我们将整个数据集随机划分为k个子集。我们进行k次训练。在每次训练中，我们使用一个子集作为测试样本，而其他k-1个子集组合形成训练样本。另见“重采样”。

Lasso回归是一种正则化方法，它通过添加惩罚项来求解系数绝对值（L1范数）之和的最小化。该方法有助于特征消除或特征选择。另见“正则化”。

机器学习：人类从经验中学习，而机器从数据中学习，并随时间推移提高其准确性，而无需被显式编程。机器学习涉及通过从可用数据中提取信息来识别优化预测能力的正确模型参数。

小批量梯度下降：这是一种优化技术。在小批量梯度下降方法中，每次迭代随机选择m个（1 < m < n）数据点的子集。该方法是随机梯度下降（SGD）的速度与批量梯度下降的拟合优度之间的折衷。梯度下降方法重复多次以达到指定的收敛标准。另见“梯度下降”。

正则化：正则化是一类降低模型复杂度并防止过拟合的技术。岭回归和Lasso回归是正则化方法的例子。

重采样：重采样过程基于在原始数据集的不同随机选择的子集或划分上重复训练和测试。
岭回归是一种正则化方法，它通过添加惩罚项来求解最小二乘（L2范数）的最小化。另见“正则化”。
随机梯度下降：这是一种优化技术。在随机梯度下降（SGD）中，我们每次迭代从可用的n个数据点中随机选择一个数据点。梯度下降方法重复多次以达到指定的收敛标准。另见梯度下降。
监督学习：在机器学习中，样本数据由输入特征和期望输出（目标）组成。基于数据样本，算法学习在给定一组特征的情况下预测输出（目标）。

## 11.1 探索监督机器学习

众所周知，计算机系统根据存储在其中的指令来执行一系列操作。然而，机器“学习”（ML）系统从其接触的数据中学习。
人工智能（AI）代理和系统旨在匹配或超越人类在信息分析和复杂决策方面的能力。机器学习是AI中的一种特定方法，专注于开发能够从数据中学习并随时间推移提高其准确性的算法和模型，而无需显式编程。机器学习涉及识别优化预测能力的正确模型参数，并从可用数据中提取信息。学习过程可大致分类如下：

- 监督学习，其中训练数据包含期望输出。
- 无监督学习，其中训练数据不包含期望输出。
- 半监督学习，其中训练数据包含少量期望输出。
- 强化学习（RL），其中代理通过与环境交互来学习决策，以最大化累积奖励。

在本章中，我们的主要焦点集中在一个突出的机器学习范式——监督学习上。下一章将深入探讨人工智能领域，并探索一个特定的机器学习子集，称为深度学习。

### 监督学习

在监督学习中，样本数据由输入特征和期望输出（目标）组成。样本被分为两个集合——训练数据集和测试数据集。训练数据集用于训练算法，如贝叶斯信念网络、线性判别分析、决策树、支持向量机等。然后，在测试数据集上测试该模型。训练-测试过程会重复进行，直到产生一个准确的模型。

用于分类的算法经过训练，以预测类别标签（名义型或序数型）。参见图11.1a——鸢尾花分类。典型应用包括医学诊断（根据生化或组织病理学检测结果，判断患者对某种疾病的检测结果是阳性还是阴性）、手写数字识别（在这种情况下，有10个类别，标记为0到9）、信用/贷款审批、欺诈检测（判断金融交易是否为欺诈）、网页分类和电子邮件垃圾邮件过滤。回归算法是经过训练以预测数值（实数）的连续值函数。典型应用包括年销售额、收入或农作物产量。

## 11.2 通过梯度下降优化进行学习

机器学习的基本组成部分包括：(a) 模型，如分类器或回归器；(b) 学习方法，例如梯度下降或其变体。

梯度下降是机器学习和深度学习中一种流行的优化策略。它是一种用于回归和分类问题的迭代技术。梯度下降的变体包括随机梯度下降、小批量梯度下降、批量梯度下降、Adagrad和Adam。让我们首先看看纯代数解在优化中的局限性，以及为什么需要迭代技术。

图11.2 线性回归

### 11.2.1 回归分析：从精确解到梯度下降

回归分析考察目标变量（y）与特征变量X {X₁ ... Xₖ}之间的关联关系，其中k是特征的数量。以下方程展示了y的一个实例：

$y^{(i)} = W_0 + W_1X_1^{(i)} + W_2X_2^{(i)} + \cdots + W_kX_k^{(i)} + error$

其中w是与特征变量相关的权重或系数。上述方程可以重写为

$y^{(i)} = \mathbf{W}^T\mathbf{X}^{(i)} + error$

我们可以通过改变（W）来优化上述方程。要解出k个变量，我们至少需要k个不同的方程。在实践中，我们可能有大量的观测值n>>k。如第5章所述，我们可以使用精确解，如矩阵法。然而，该解并不能保证精确的结果。例如，在图11.2的散点图中，没有一条单一的直线y=f(X)能够预测所有数据点。

我们不寻求精确解，而是寻找一个能使观测值y与方程估计值（$\hat{y}$）之间差异最小化的解。这个差异被称为误差或残差。我们假设特征（X₁ ... Xₖ）是不相关的。

$\text{残差平方和 (RSS)} = \sum_{i=1}^{n} (y^{(i)} - \hat{y}^{(i)})^2$ (11.1)

$\text{均方误差 (MSE)} = \sum_{i=1}^{n} (y^{(i)} - \hat{y}^{(i)})^2 / n$ (11.2)

平均绝对误差 (MAE) = $\sum_{i=1}^{n} |y^{(i)} - \hat{y}^{(i)}| / n$ (11.3)

Huber损失结合了MSE和MAE的优点，在处理异常值（见第2.8.2节）数据方面比MSE更稳健。

Huber损失 = $\frac{1}{n} \sum_{i=1}^{n} \left(y^{(i)} - \hat{y}^{(i)}\right)^2$, 如果 $\left|y^{(i)} - \hat{y}^{(i)}\right| \leq \delta$ (~MSE)

$= \frac{1}{n} \sum_{i=1}^{n} \delta \left(\left|y^{(i)} - \hat{y}^{(i)}\right| - \frac{1}{2} \delta\right)$, 如果 $\left|y^{(i)} - \hat{y}^{(i)}\right| > \delta$ (~MAE)

其中‘$\delta$’决定了从MSE过渡到MAE的误差（或损失）阈值。

普通最小二乘法，或线性最小二乘法，通过最小化平方误差之和来估计回归模型的参数。我们假设了k个特征和样本量n。给定X是一个大小为（n, k）的矩阵，如果我们寻求穷举的代数解，OLS的计算成本为O ($nk^2$)。

优化通常可以表述为通过改变W来最小化或最大化某个函数f(W, X)。我们想要优化的函数称为目标函数或准则（或代价函数、损失函数或误差函数）。换句话说，损失函数给出了误差的度量，即模型预测输出与实际输出之间的差异。上面讨论的损失函数RSS、MSE和MAE用于开发基于回归的机器学习模型。在训练期间，我们的目标是最小化预测误差。

当数据量很大时，穷举的数学解可能是不可行的。此外，它可能无法自动保证可靠的模型拟合，因为噪声、异常值和其他因素的存在可能妨碍我们洞察底层分布的实际参数。另一种方法是使用迭代解，例如梯度下降法，同时充分考虑模型的可靠性。

### 11.2.2 梯度下降优化技术

机器学习中使用了多种代价函数（或损失函数）。例如，回归中使用的损失函数，如绝对误差、平方误差和Huber损失；以及分类中使用的函数，如交叉熵、对数损失、指数损失和铰链损失。在本节中，我们将探讨一种优化代价函数（或最小化损失函数）的迭代方法——梯度下降。

梯度下降是一种**迭代优化**技术，用于寻找**可微函数**的**局部最小值**（Chollet 2019）。梯度下降用于寻找函数参数（系数）的值，以优化代价函数。参见图11.3a。**梯度下降**方法一次选取一个训练样本。计算平均预测误差。基于此，调整每个系数值（W_i）。调整基于预测误差和参数α。此过程重复多次直至收敛。

假设我们有1个数据点（样本量为1）和1个特征（X）。观测结果为y，而估计或计算结果为ŷ。残差为（y − ŷ）。我们将对（y − ŷ）²关于W求导，并进行一次权重调整（从W到W'）。假设我们有10个特征（X_i, i=1 ... 10）和相应的系数（W_i, i=1 ... 10）。我们必须对每个W_i计算10个偏导数d(y − ŷ)²/dW_i，并调整相应的系数W_i。因此，我们需要进行10次调整。

现在让我们考虑**批量梯度下降**。假设我们有100,000个数据点（样本量 = 100,000）和10个特征（X_i, i=1 ... 10）。我们将有100,000个残差。我们需要计算100,000 * 10个偏导数。然后在一次迭代中进行100万次调整。在随机梯度下降（**SGD**）方法中，在一次迭代中，我们从可用的100,000个数据点中**随机**选取一个数据点。因此，它会很快。

在**小批量梯度下降**方法中，在每次迭代中，随机选取一个大小为‘m’的数据点子集（样本量 = m；1<m<100,000）。这是在SGD中随机选取一个数据点和批量梯度下降中选取所有100,000个数据点之间的一种折衷。这导致了在SGD的速度和批量梯度下降的拟合优度之间的折衷。

#### 小批量梯度下降算法

梯度下降算法涉及的一般步骤如下：
考虑一个k个变量的回归模型，
$$\hat{y}^{(i)} = W_0 + W_1X_1^{(i)} + W_2X_2^{(i)} + \cdots + W_kX_k^{(i)}$$

1.  初始步骤：用随机值初始化系数（W_0 ... W_k）。（有关初始化的指南将在下一章讨论。）打乱数据。将数据分成固定数量的‘m’个小批量，每个批量大小为m。
2.  对每个小批量1 ... m重复。
    a.  代价评估：计算小批量中所有数据实例的代价总和。例如，假设代价函数是平方误差之和，Σ (y − ŷ)²。
    b.  导数计算：计算代价函数每个变量W_i的偏导数之和Σ [δ(代价函数)/δW_i]，对所有

## 11.2 通过梯度下降优化进行学习

小批量中的数据实例。（求和 Σ [δ(代价函数)/δWᵢ] 也被称为 Wᵢ 的梯度。）

c. 更新系数。将权重沿梯度的反方向移动，以小步长减少损失。

Wᵢ = Wᵢ − r * [ Σ δ(代价函数)/δWᵢ]，
其中 r 是一个分数，也称为“学习率”。

3. 迭代：重复步骤 2，直到达到终止标准。该标准可设定如下——损失或不匹配在可接受的范围内，损失在一系列迭代中没有显著差异，或者迭代次数达到设定的上限。

SGD、小批量或批量梯度下降会重复多次以达到指定的收敛标准。如果学习率（r）非常低，收敛过程将会延长。如果 r 非常高，则可能发生振荡，因此模型可能无法收敛。参见图 11.3b。当整个训练数据集通过机器学习算法时，我们称完成了一个**epoch**。在全批量梯度下降中，每个 epoch 都使用整个训练数据集。在小批量梯度下降中，训练数据集被分成小批量，每个 epoch 由多次迭代组成，每次迭代基于一个小批量更新模型。遍历所有小批量即完成一个 epoch。

SGD 需要的内存少且收敛非常快。因此，对于大数据，此方法是首选。SGD 给出一个令人满意的解，但它可能不是最优的。然而，它可以快速跳出局部最小值。参见图 11.4。样本是随机选择的；因此，在每个 epoch 开始之前，数据必须被打乱。批量梯度下降方法需要大量内存且计算时间长。因此，对于大数据，此方法不是首选。收敛速度慢，无法快速逃离局部最小值。然而，该方法最终会收敛到最优解。如前所述，小批量梯度下降方法是 SGD 的速度和批量梯度下降的拟合优度之间的折衷。

还有其他几种梯度下降算法变体。自适应学习率方法根据历史记录调整学习率以改善收敛性。例如 **Adagrad、RMSProp 和 Adam**。这些方法在深度学习中非常流行，将在下一章讨论。

## 数据标准化与管道

一个机器学习任务可能由一系列任务组成。在 Python scikit-learn 中，**管道**有助于定义和自动化此类工作流。参见图 11.5。数据**标准化是一项推荐在使用学习算法之前执行的任务**。标准化或归一化将特征转换到某个选定的尺度，例如 [0.0: 1.0] 或 [-1.0: +1.0]。z-score 归一化是机器学习中常用的一种技术。它重新缩放特征，使其均值为 0，标准差为 1。一些标准化方法在第 2 章中讨论。许多算法，尤其是 SGD，对缩放很敏感。因此，通常提供标准化数据作为输入。

### 11.2.3 随机梯度下降回归器

在上一节中，我们看到随机梯度下降（SGD）是梯度下降优化方法的一个子类别，其中训练样本一次随机选取一个（样本大小 = 1）。SGD 在大规模和稀疏的机器学习问题中找到了成功的应用，尤其是深度学习。一些应用包括文本分类和自然语言处理。

SGD 需要超参数，例如正则化方法（L2、弹性网络）；α；epoch 数量。为了获得良好的结果，在开始任何 epoch 之前打乱训练数据。SGD 对特征缩放敏感。通常，在使用前对特征进行标准化。通过标准化，SGD 在更少的迭代次数内收敛。请注意，SGD 回归和 SGD 分类的参数是不同的。

### scikit-learn 随机梯度下降回归器的参数

下面提到了一些适用于 SGD 回归的参数。它们仅供参考。你可以完全跳过本节。想了解 SGD 参数的人可以参考 scikit-learn 文档。

损失函数（'loss' 参数）在回归中默认值为 'squared_loss'。允许的损失函数包括用于普通最小二乘的 'squared_error'；'huber'，是 'squared_error' 的一种修改，以减少异常值的影响；用于线性 SVM 回归的 'epsilon_insensitive'；以及忽略小于 epsilon 的误差的 'epsilon_sensitive'。

在机器学习中，我们使用正则化进行平滑处理（在下一节讨论）。参数 'alpha' 表示正则化率或正则化项中的乘法因子。学习率可以是独立的，也可以与 alpha 参数相关。参数 alpha 默认为 0.0001。参数 'penalty' 指的是正则化方法（见下一节）。可能的值为 ['l2' 用于岭回归，'l1' 用于 Lasso 回归，以及 'elasticnet' 用于两者的组合]。'l1_ratio' 仅在 penalty 为 'elasticnet' 时使用；默认值为 0.15，这意味着 15% 的 Lasso 和 84% 的岭回归。

参数 'max_iter' 是 epoch 数量，默认为 1000。'shuffle' 参数表示是否在每个 epoch 后打乱训练数据。默认为 True。'epsilon' 是预测中的容差。默认为 0.1。

多个参数影响提前停止。根据几个参数，对照训练或验证损失检查收敛性。如果性能没有变化，训练将停止。这些参数包括 early_stopping、validation_fraction、n_iter_no_change、‘tol’（容差）。

## 教程 11.2 回归：随机梯度下降（SGD）

我们演示使用随机梯度下降构建回归模型。我们使用钻石数据集。目标是根据其特征（X）预测钻石价格（y）：‘carat’、‘cut’、‘color’、‘clarity’、‘depth’、‘table’、‘x’、‘y’、‘z’。数据集 diamonds 在第 1 章中描述。我们将在本章中广泛使用 scikit 库。你可以参考 https://scikit-learn.org/stable/

### 教程 11.2.1 回归数据设置 / 标准化

```python
import seaborn as sb
from sklearn.preprocessing import StandardScaler
import numpy as np

d = sb.load_dataset('diamonds')
d = d.dropna()  # drop null valued rows

# Convert category labels to integers for use in the regression model
d['cuti'] = d.cut.astype("category").cat.codes
d['colori'] = d.color.astype("category").cat.codes
d['clarityi'] = d.clarity.astype("category").cat.codes

X = d[['carat', 'cuti', 'colori', 'clarityi',
       'depth','table', 'x', 'y', 'z']]
y = d.price

# Standardize features using z score transformation
Xz = StandardScaler().fit(X).transform(X)
```

### 教程 11.2.2 使用 SGD 构建回归模型

```python
import numpy as np

# Import stochastic gradient descent regressor (SGDRegressor model)
from sklearn.linear_model import SGDRegressor

# Setup SGD regressor
regressor = SGDRegressor(max_iter=50)

# Run regression
model = regressor.fit(Xz, y)

# Check the regression score and regression results
model.score(Xz,y) # 0.907
np.round(model.intercept_,1) # 3926.1
np.round(model.coef_,1)

# [5090.6, -138.4, -525.5, -794.4, -121.5, -54.3, -943.5, 38.3, -16.3]

model.get_params()

# 'alpha': 0.0001,
# 'epsilon': 0.1,
# 'eta0': 0.01,
# 'l1_ratio': 0.15,
# 'learning_rate': 'invscaling',
# 'loss': 'squared_loss',
# 'max_iter': 50,
# 'n_iter_no_change': 5,
# 'penalty': 'l2',
# 'power_t': 0.25,
# 'shuffle': True,
# 'tol': 0.001,
# 'validation_fraction': 0.1,
# ..

model.intercept_  # 3947.012
model.score(Xz,y) # 0.907
model.n_iter_     # 30
```

推断：
上面列出了 SGD 方法参数和模型系数。SGD 在 30 次迭代后收敛。分数为 0.907

## 11.3 用于平滑的正则化

正则化是一类用于降低模型复杂度和防止过拟合的技术。例如，参见图 11.6，它显示了 y=f(X) 回归模型。蓝线代表线性回归（degree=1）。这是一个欠拟合。我们用 6 次多项式得到了精确拟合，如红线所示，它触及了所有数据点。然而，我们称这个模型为过拟合模型。这个模型将“记忆”并“回忆”给定的七组数据点，没有任何误差。然而，它可能无法预测未知数据的结果。黑线（degree=2）被认为是最佳拟合。

让我们在（degree=1）线性模型的背景下考虑正则化。岭回归和 Lasso 回归是降低模型复杂度和防止过拟合的简单技术，这种过拟合可能由线性回归导致。岭回归通过迭代地应用称为 L2 范数（权重平方和）的惩罚项来收缩权重。在这个过程中，对目标贡献较小的特征的权重会减小，并可能接近零。在 Lasso 回归中，权重较小的特征会被完全丢弃。当某些特征本身具有相对较高的权重时，Lasso 很适合用于特征选择。

## 11.3 用于平滑的正则化

图 11.6 多项式回归中的正则化

![](img/91137c9ca9c22076d6a8198bb3ca97fa_376_0.png)

### 11.3.1 岭回归

岭回归是一种用于线性模型的正则化技术，也称为‘L2 正则化’。岭回归使用一个带有附加正则化项——‘惩罚项’——的损失函数。

L2 惩罚 = $\sum_{i=1}^{k} W_i^2 = W_1^2 + W_2^2 + \cdots + W_k^2$

岭回归求解的是添加了 L2 惩罚的最小二乘问题。岭回归的目标可以表述为

最小化（损失函数 + $\alpha$ * L2 惩罚）。

最小化（均方误差 + $\alpha$ * 系数平方和）

最小化 [MSE (y, f(W, X)) + $\alpha \sum_{i=1}^{k} W_i^2$]

其中

MSE 是预测的均方误差（见公式 11.2），
X {X_i ... X_k} 是一组 k 个特征，
W_i 是 X_i 的系数，
$\alpha$ 是决定学习率的乘法因子。

需要注意的是，‘$\alpha$’是学习过程中手动确定的模型超参数之一（0<$\alpha$<$\infty$）。

### 11.3.2 Lasso 回归

Lasso 回归是另一种用于线性模型的正则化技术。Lasso 代表 *最小绝对收缩和选择算子*，也称为‘L1 正则化’。与岭回归类似，Lasso 回归使用一个带有附加正则化项——‘L1 惩罚’——的损失函数。

$$\text{L1 惩罚} = \sum_{i=1}^{k} |W_i| = |W_1| + |W_2| + \cdots + |W_k|$$

Lasso 回归可能导致某些系数变为零，从而实现特征缩减。换句话说，Lasso 回归有助于特征选择以及减少过拟合。对于具有大量特征的大型数据集，使用逐步回归或其他方法进行特征缩减具有挑战性。在此背景下，Lasso 的特征缩减能力在某些应用中被认为特别有用。Lasso 回归的目标可以表述为

最小化（损失函数 + $\alpha$ * L1 惩罚）。

最小化（均方误差 + $\alpha$ * 系数绝对值之和）

$$\text{最小化} [\text{MSE} (y, f(w, X)) + \alpha \sum_{i=1}^{k} |W_i|]$$

其中

MSE 是预测的均方误差（见公式 11.2），
X {X_i ... X_k} 是一组 k 个特征，
W_i 是 X_i 的系数，
$\alpha$ 是决定学习率的乘法因子。

### 11.3.3 弹性网络回归

假设在最小化函数中引入 *L1* 正则化（Lasso）和 *L2* 正则化（Ridge）的结合作为惩罚项，这种组合称为弹性网络正则化。当多个特征彼此相关时，弹性网络非常有用。Lasso 惩罚有助于丢弃一些高度相关的特征。岭回归在旋转下提供稳定性。弹性网络回归的目标可以表述为

最小化（损失函数 + $\alpha1$ * L1 惩罚 + $\alpha2$ * L2 惩罚）。

$$\text{最小化} [\text{MSE} (y, f(W, X)) + \alpha_1 \sum_{i=1}^{k} |W_i| + \alpha_2 \sum_{i=1}^{k} w_i^2]$$

其中

MSE 是预测的均方误差（见公式 11.2），
X {X_i ... X_k} 是一组 k 个特征，
W_i 是 X_i 的系数，
α_1 = L1 比率 {惩罚项}，
α_2 = (1 - L1 比率) {惩罚项}。

## 教程 11.3 回归：正则化

使用 diamonds 数据集，我们将演示正则化。
首先按照教程 11.2.1 回归器的数据设置进行数据准备。

### 教程 11.3.1 岭回归：（L2 正则化）

```python
import numpy as np
# 导入 Ridge（带有 L2 惩罚的线性回归模型）
from sklearn.linear_model import Ridge

regressor = Ridge(alpha=0.5)
model = regressor.fit(Xz, y)
model.score(Xz,y) # 0.907
np.round(model.intercept_,1) # 3932.8
np.round(model.coef_,1)
# [5091.5, -134.8, -548.9, -826.6, -114.2, -59.8, -983 , 49.8, -20.9]
```

推断：
岭回归模型系数如上所列。得分为 0.907（与 SGD 相同）。

### 教程 11.3.2 Lasso 回归：（L1 正则化）

首先，按照教程 11.2.1 回归器的数据设置进行数据准备。

```python
import numpy as np
# 导入 Lasso（带有 L1 惩罚的线性回归模型）
from sklearn.linear_model import Lasso

regressor = Lasso(alpha=0.5)
model = regressor.fit(Xz, y)
model.score(Xz,y) # 0.907
np.round(model.intercept_,1) # 3932.8
np.round(model.coef_,1)
# [5070.7, -134.7, -548, -826.7, -112.9, -59.2, -946.5, 30.7, -18.3]
```

推断：
Lasso 回归模型系数如上所列。得分为 0.907（与 SGD 回归和岭回归相同）。

## 11.4 分类

如前所述，回归和分类都属于监督学习方法。回归中的结果变量是连续的，而分类中的结果是一组离散值（对应于类别标签）。正如我们在回归案例中讨论的，以下内容在分类中同样适用。

- 学习方法——梯度下降或其变体。
- 正则化技术（L1、L2、弹性网络……）以降低模型复杂度并防止过拟合。

然而，主要区别在于选择分类器和相应的损失函数。回顾我们在第 6 章关于分类方法的讨论。我们讨论了线性分类器，如逻辑回归和线性判别分析（LDA）。我们还讨论了一些非线性分类器，如支持向量机（SVM）和决策树归纳。

损失函数量化了模型预测输出与实际输出之间的差异。在整个训练过程中，目标是减少这种损失，即最小化预测误差。分类问题中常用的损失函数包括用于二元分类问题的二元交叉熵（对数损失），用于多类分类问题的分类交叉熵，以及用于支持向量机（SVM）的铰链损失。

### 用于二元分类的二元交叉熵

二元交叉熵损失用于目标变量只有两个类别的二元分类问题。它衡量正类的预测概率与实际概率之间的差异。二元交叉熵也称为对数损失或逻辑回归损失函数，用于二元分类（Han 等人，2014）。

假设有‘n’个对象要分为两类 {1, 0}。
用于二元分类的二元交叉熵或对数损失 =

$$-\frac{1}{n} \sum_{i=1}^{n} [y_i \log(p_i) + (1 - y_i) \log(1 - p_i)]$$

其中

- $y_i$ 是待分类对象的标签 {1 或 0}，
- $p_i$ 是 $y_i$ 属于类别 1 的预测概率，
- $\therefore (1 - p_i)$ 是 $y_i$ 属于类别 0 的概率，
- $n$ 是样本量。

### 用于多类分类的分类交叉熵

假设有‘n’个对象要分为 c 个类别 {1 ... m}。我们可以将二元分类的公式扩展到包含所有‘m’个类别，如下所示：
用于多类分类的分类交叉熵损失 =
所有类别标签 c = {1 ... m} 的（二元交叉熵或对数损失）之和

$$= -\frac{1}{n} \sum_{c=1}^{m} \sum_{i=1}^{n} [y_i \log(p_i) + (1 - y_i) \log(1 - p_i)]$$

### 铰链损失（SVM）

铰链损失用于支持向量机（SVM）分类问题。它衡量正类的预测分数与真实分数之间的差异。铰链损失的公式为

$$\text{铰链损失} = \max(0, 1 - y * f(x)),$$

其中
y 是真实标签（+1 或 -1），
f(x) 是输入 x 的预测分数，
max (0, ...) 意味着如果真实标签和预测分数符号相同，则损失为 0；否则，损失是它们之间的差值。

### 11.4.1 分类中的正则化

正则化的主要目标是在良好拟合训练数据（最小化训练误差）和确保模型有效泛化到新的、未见过的数据（最小化测试误差）之间取得平衡。如果没有正则化，模型往往会变得过于复杂，捕捉训练数据中的噪声，从而降低其识别底层参数或模式的能力。
正则化技术有助于减少过拟合。第 11.3 节讨论了岭回归、Lasso 回归和弹性网络回归。L1 正则化（Lasso）通过将系数绝对值之和的一部分作为惩罚项引入损失函数。它通过将某些系数驱动到绝对零来促进特征选择。当我们怀疑只有部分特征相关时，L1 正则化非常有价值。L2 正则化（岭回归）通过将系数平方和的一部分添加到损失函数来施加惩罚。它倾向于将系数收缩到零，但不会强制它们精确为零。当我们认为所有特征都对模型性能有显著贡献时，L2 正则化是有效的。教程 11.4.1 和 11.4.2 演示了应用于分类问题的正则化技术。

## 教程 11.4 使用岭回归和Lasso回归进行线性分类

### 教程 11.4.1 分类数据设置 | 价格 -> 3个类别

```python
import seaborn as sb
d = sb.load_dataset('diamonds')
d = d.dropna()
```

创建一个分类变量 pCat - 价格的三个类别 - 0（低）、1（中）、2（高）

```python
import numpy as np
import pandas as pd
d['pCat'] = np.zeros(d.shape[0])
for i in d.index:
    if d.loc[i, 'price'] < 2000: d.loc[i, 'pCat'] = 0
    elif d.loc[i, 'price'] < 8000: d.loc[i, 'pCat'] = 1
    else: d.loc[i, 'pCat'] = 2
```

创建由特征变量组成的 DataFrame X

```python
X = d[['carat', 'depth', 'table', 'x', 'y', 'z']]
```

创建用于类别标签（pCat =0,1,2）的 DataFrame y

```python
y = d.pCat
```

### 教程 11.4.2 使用岭回归进行线性分类

按照教程 11.4.1 分类数据设置 | 价格 -> 3个类别进行数据设置

标准化特征

```python
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
Xz = scaler.fit_transform(X)
```

设置带有 L2 正则化的分类器（岭回归）。在 L2 正则化中，我们尝试最小化 RSS + α ΣWj^2

```python
from sklearn.linear_model import RidgeCV
classifier = RidgeCV()
```

拟合分类器

```python
model = classifier.fit(Xz, y)
```

查看结果

```python
model.alpha_        # 0.1
model.score(Xz,y)   # 0.807
np.round(model.coef_,3)
```

```
0.087,    0.009,  -0.011, 0.484, 0.049, 0.018
'carat', 'depth', 'table', 'x',    'y',    'z'
```

排名：x, carat, y, z, depth, table

推断：
模型得分为 0.807。列出了模型系数。特征按其重要性顺序排名 - x, carat, y, z, depth, table

### 教程 11.4.3 使用Lasso回归进行线性分类

按照教程 11.4.1 分类数据设置 | 价格 -> 3个类别进行数据设置

标准化特征

```python
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
Xz = scaler.fit_transform(X)
```

设置带有 Lasso 回归正则化的分类器。在 Lasso 正则化中，我们尝试最小化 RSS + α ΣWj。

```python
from sklearn.linear_model import Lasso
classifier = Lasso(alpha=0.5)
```

拟合线性分类器

```python
model = classifier.fit(Xz, y)
```

查看系数

```python
model.alpha   # 0.5
model.score(Xz,y)   # 0.2996
np.round(model.coef_,3)
```

```
[0.    , 0.    , 0.    , 0.131, 0.    , 0.    ])
'carat', 'depth', 'table',  'x',  'y',  'z'
```

推断：
模型得分为 0.299（非常低）。列出了模型系数。只有一个变量出现 - x。除了 'x' 之外的所有特征都被消除了！值得注意的是，当变量数量非常大时，Lasso 正则化在变量缩减方面很有用。

## 11.4.2 随机梯度下降分类器

第 11.2 节讨论了梯度下降优化技术及其子类别——批量、小批量和随机梯度下降。我们了解到梯度下降是一种用于寻找可微函数局部最小值的迭代优化技术。这是通过调整权重（系数）来优化代价（损失）函数来实现的。我们还看到随机梯度下降（SGD）是梯度下降优化方法的一个子类别，其中训练样本一次随机选取一个（样本大小= 1）。

SGD 需要超参数，例如正则化方法（$L2$，弹性网络）；$\alpha$；迭代次数。为了获得良好的结果，在开始任何迭代之前打乱训练数据。SGD 对特征缩放敏感。通常，在使用前对特征进行标准化。通过标准化，SGD 在更少的迭代次数内收敛。

### scikit-learn 随机梯度下降分类器的参数

请注意，SGD 回归和 SGD 分类的参数不同。下面提到了一些适用于分类的参数。它们仅供参考。你可以完全跳过本节。想了解 SGD 参数的人可以参考 scikit-learn 文档。

**损失**函数（'loss' 参数）在分类中默认值为 'hinge'。允许的损失函数有：用于线性 SVM 的 'hinge'；用于逻辑回归的 'log'；用于平滑损失的 'modified_huber'，它对异常值和估计具有容忍度；'squared_hinge'，即带有平方损失的 hinge；以及 'perceptron'，即感知器算法使用的线性损失。在适当的情况下，也可以使用回归损失函数。这包括用于普通最小二乘的 'squared_error'；'huber'，是 'squared_error' 的一种修改，以减少异常值的影响；用于线性 SVM 回归的 'epsilon_insensitive'；以及忽略小于 epsilon 的误差的 'epsilon_insensitive'。

参数 'alpha' 表示正则化率或正则化项中的乘法因子。学习率可以是独立的，也可以与 alpha 参数相关。参数 alpha 默认为 0.0001。参数 'penalty' 指的是正则化方法（见下一节）。可能的值有 {'l2' 用于岭回归，'l1' 用于 Lasso 回归，以及 'elasticnet' 用于两者的组合}。'l1_ratio' 仅在 penalty 为 'elasticnet' 时使用；默认值为 0.15，这意味着 15% 的 Lasso 和 84% 的岭回归。

参数 'max_iter' 是迭代次数，默认为 1000。'shuffle' 参数表示是否在每次迭代后打乱训练数据。默认为 True。'epsilon' 是预测中的容差。默认为 0.1。

多个参数影响提前停止。根据几个参数，针对训练或验证损失检查收敛性。如果性能没有变化，训练将停止。这些参数包括 early_stopping、validation_fraction、n_iter_no_change、'tol'（容差）。

### 教程 11.4.4 分类：随机梯度下降

使用 diamonds 数据集，使用随机梯度下降构建一个分类模型来预测钻石价格类别。
请注意，SGD 分类器对尺度敏感。通过标准化，SGD 在更少的迭代次数内收敛。

按照教程 11.4.1 分类数据设置 | 价格 -> 3个类别进行数据设置

## 11.4 分类

```python
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import confusion_matrix
from sklearn.metrics import accuracy_score, f1_score
```

SGD 分类器对尺度敏感。如果不进行标准化，SGD 需要太多次迭代才能收敛。然而，通过标准化，SGD 在更少的迭代次数内收敛。

```python
# 标准化特征
Xz = StandardScaler().fit_transform(X)
# 测试 - 训练集划分 - 80% 数据用于训练，20% 用于测试
X_train, X_test, y_train, y_test = train_test_split(
    Xz, y, train_size= 0.8, random_state=1)
```

```python
# 导入 SGD 分类器
from sklearn.linear_model import SGDClassifier
# 设置 SGD 分类器
classifier = SGDClassifier(alpha=0.001,
                           loss="hinge",
                           penalty="l2",
                           max_iter=20)
model = classifier.fit(X_train,y_train) # 训练模型
```

```python
# 使用模型预测类别
y_predicted = model.predict(X_test)
# 生成混淆矩阵报告
report = confusion_matrix(y_test, y_predicted)
print(report)
```

```
[[4513  185    0]
 [ 235 4193  154]
 [   0  393 1115]]
```

```python
ac = accuracy_score(y_test,y_predicted)
f1 = f1_score(y_test,y_predicted, average = 'weighted')
print('accuracy =', round(ac,4),'; wtd. f1 score =', round(f1,4))
```

```
accuracy = 0.91 ; wtd. f1 score = 0.91
```

```python
model.n_iter_       # 11
model.get_params() # 模型参数
{'alpha': 0.001,
 'average': False,
 'class_weight': None,
 'early_stopping': False,
 'epsilon': 0.1,
 'eta0': 0.0,
 'fit_intercept': True,
 'l1_ratio': 0.15,
 'learning_rate': 'optimal',
 'loss': 'hinge',
 'max_iter': 20,
 'n_iter_no_change': 5,
 'n_jobs': None,
 'penalty': 'l2',
 'power_t': 0.5,
 'random_state': None,
 'shuffle': True,
 'tol': 0.001,
 'validation_fraction': 0.1,
 'verbose': 0,
 'warm_start': False}
```

观察：
上面列出了 SGD 方法参数和模型系数。使用了带有弹性网络正则化的铰链损失。（SGD 在 11 次迭代内收敛。F1 分数为 0.91。有关参数的更多信息，请参阅 https://scikit-learn.org/stable/modules/sgd.html

## 11.5 交叉验证

重采样是一个**评估机器学习模型性能和泛化能力并识别问题**（如过拟合或欠拟合）的迭代过程。重采样技术涉及从可用数据中随机抽取多个样本，并探索模型性能。重采样技术计算成本高，并重用可用样本进行统计推断。然而，当训练数据集较小时，它们很有帮助。本节讨论两种常见的重采样技术。

- 交叉验证。
- 自助法。

### 交叉验证

K 折交叉验证通常将整个数据集随机分成 k 个子集。我们进行 k 次训练。在每次训练中，我们使用一个子集作为测试样本，而其他 k − 1 个子集组合形成训练样本（见表 11.1）。交叉验证涉及的步骤如下所示：

- 将数据分成 K 个大致相等的部分。
- 将第 k 部分指定为测试样本。
- 使用其他 K − 1 部分（训练样本）估计模型。

## 11.5 交叉验证

表 11.1 交叉验证划分

| 0 | 1 | 2 | 3 | 4 | | 6 | 14 | 0 | 2 | 8 | 划分 1 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 5 | 6 | 7 | 8 | 9 | | 15 | 13 | 22 | 18 | 11 | 划分 2 |
| 10 | 11 | 12 | 13 | 14 | | 3 | 1 | 21 | 17 | 19 | 划分 3 |
| 15 | 16 | 17 | 18 | 19 | | 10 | 24 | 23 | 12 | 9 | 划分 4 |
| 20 | 21 | 22 | 23 | 24 | | 5 | 16 | 20 | 4 | 7 | 划分 5 |

-   计算其在测试样本（被留出的部分）上的预测误差。
-   重复上述过程 K 次，并合并（通常是取平均）K 次预测误差的估计值。

如果 K=n，即数据中的实例数量，则称为**留一交叉验证**。请注意，测试数据集将只包含一个数据实例，其余部分用于训练。**分层交叉验证**是另一种变体。在这种方法中，每个折的创建方式都保持与原始数据集相同的类别分布。例如，在一个二元分类问题中，20% 的样本属于 A 类，80% 属于 B 类，分层交叉验证中的每个折也将具有类似的类别分布。

交叉验证的一些目标如下所列：

-   交叉验证用于估计预测误差（或模型性能）。
-   交叉验证会产生 k 个模型。研究人员可以根据某个标准（例如中位数性能）选择一个模型。目标是选择一个在所有折上平均表现良好，且不太可能对单个数据划分过拟合的模型。
-   它有时会将特征变量的数量限制在相关的少数几个。我们可以通过观察在每个折中使用不同特征子集时模型性能的变化来分析特征的重要性。

## 自助法

自助法通过随机有放回抽样进行重采样。参见表 11.2。由于我们是有放回地抽取数据，一个自助数据集可能包含同一原始案例的多个实例（例如，9 和 14），并完全省略其他原始案例（例如，19 和 23）。然而，从统计学的角度来看，这种方法被认为是更优的。

表 11.2 自助法划分

| 0 | 1 | 2 | 3 | 4 | | 6 | 10 | 9 | 4 | 20 | 划分 1（1 项重复） |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 5 | 6 | 7 | 8 | 9 | | 7 | 0 | 24 | 5 | 1 | 划分 2（无重复） |
| 10 | 11 | 12 | 13 | 14 | | 3 | 12 | 14 | 13 | 19 | 划分 3（1 项重复） |
| 15 | 16 | 17 | 18 | 19 | | 17 | 18 | 22 | 9 | 11 | 划分 4（1 项重复） |
| 20 | 21 | 2 | 23 | 24 | | 14 | 21 | 4 | 2 | 15 | 划分 5（1 项重复） |

尽管它们看起来相似，但自助法主要用于统计推断和评估总体参数估计的不确定性。相比之下，交叉验证主要用于机器学习中，以评估和比较预测模型的性能。

## 教程 11.5.1 回归：k 折交叉验证

我们演示钻石价格（y）预测模型的 k 折交叉验证。特征（X），即 'carat'、'cut'、'color'、'clarity'、'depth'、'table'、'x'、'y'、'z'。数据集 diamonds 在第 1 章中描述。注意：以下参数对于微调和配置用于模型评估的交叉验证过程非常重要。

1.  参数 `n_splits` 决定了在交叉验证期间数据集将被分割成多少个子集或“折”。
2.  如果 `Shuffle` 设置为 'True'，数据集将在创建折之前进行洗牌。这有助于通过改变顺序或结构来减少数据中固有的偏差。
3.  将 `random_state` 设置为一个整数值可确保洗牌或其他操作中涉及的随机过程是可重现的。使用相同的 `random_state` 值将在每次运行中产生相同的结果。

按照教程 11.2.1 回归器的数据设置进行数据设置

```
from sklearn import linear_model
from sklearn.model_selection import cross_validate, KFold

regressor = linear_model.LinearRegression()
```

### K 折交叉验证

```
KF = KFold(n_splits=5, shuffle=True, random_state=1)
CV_results = cross_validate(regressor, Xz, y, cv=KF, return_estimator=True)

np.round(CV_results['test_score'],3)
[0.909, 0.904, 0.905, 0.909, 0.907]

np.median(CV_results['test_score'])  # 0.907
CV_results['test_score'].max()       # 0.909

for model in CV_results['estimator']:
    print(np.round(model.coef_,1))
```

```
carat       cuti  colori  clarity   depth  table       x       y       z
[5e+03 -1.3e+02 -5.4e+02 -8.2e+02 -1.0e+02 -5.5e+01 -9.3e+02 3.4e+01 -3.7]
[5e+03 -1.3e+02 -5.5e+02 -8.3e+02 -1.1e+02 -6.5e+01 -9.7e+02 3.3e+01 -2.2]
[5155.1  -136.9  -550.4  -821.9  -119.3   -57.4 -1192.4   198.8   -19.0]
[5101.4  -139.6  -554.8  -826.5  -105.0   -55.5  -915.7    57.0  -105.8]
[5074.2  -130.1  -540.8  -824.7  -114.6   -64.0  -948.9    45.7   -42.7]
```

推断：
上图显示了来自 5 个划分中每一个的系数估计值。这里，第 5 个模型，得分 0.907，具有中位数得分。系数为：
[5074.2, -130.1, -540.8, -824.7, -114.6, -64.0, -948.9, 45.7, -42.7]
交叉验证用于比较不同模型的性能及其泛化能力（模型在未知数据上的表现准确度）。

## 教程 11.5.2 分类：cross_val_score 方法

我们演示钻石价格（y）预测模型的 k 折交叉验证。特征（X），即 'carat'、'cut'、'color'、'clarity'、'depth'、'table'、'x'、'y'、'z'。数据集 diamonds 在第 1 章中描述。

按照教程 11.4.1 分类数据设置 | 价格 -> 3 个类别进行数据设置

```
from sklearn.model_selection import KFold, cross_val_score
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
```

导入分类器 'LogisticRegression'

```
from sklearn.linear_model import LogisticRegression
classifier = LogisticRegression()
```

设置一个包含两个步骤的管道：(1) 标准化和 (2) 分类

```
pipeline = make_pipeline(StandardScaler(), classifier)
```

设置 k 折交叉验证

```
KF = KFold(n_splits=10, shuffle=True, random_state=1)
```

执行 k 折交叉验证

```
CV_results = cross_val_score(
    pipeline,  # 管道
    X,         # 特征变量的 DataFrame
    y,         # 类别标签的 DataFrame
    cv = KF,   # 交叉验证技术
    scoring = "accuracy", # 损失函数
    n_jobs=-1  # 使用所有 CPU 核心
    )
```

```
for acc in CV_results: print(np.round(acc,3))
# 0.91  0.912  0.907  0.912  0.902  0.906  0.911  0.91  0.907  0.911
```

```
# 计算平均准确率
print(CV_results.mean()) # 0.909
```

推断：
数据标准化有助于快速收敛。这将在后续教程中解释。
中位数得分通常可视为分类模型的预期准确率。在这种情况下，它是 0.909。
交叉验证用于比较不同模型的性能及其泛化能力（模型在未知数据上的表现准确度）。

## 教程 11.5.3 分类：cross_validate 方法

我们正在演示使用 `cross_validate` 方法，根据钻石的特征（X），'carat'、'depth'、'table'、'x'、'y'、'z'，对钻石价格（y）进行分类的 k 折交叉验证。
在此方法中，如果参数 `return_estimator` 设置为 'True'，则将返回分类器的系数。

### 分类：未标准化

按照教程 11.4.1 分类数据设置 | 价格 -> 3 个类别进行数据设置

```
from sklearn.model_selection import cross_validate
import numpy as np
```

导入分类器 'LogisticRegression'

```
from sklearn import datasets, linear_model
classifier = linear_model.LogisticRegression(
    tol=0.01, max_iter = 500)
```

执行 5 折交叉验证，设置 return_estimator=True

```
CV_results = cross_validate(classifier,
                           X,
                           y,
                           cv=5,
                           return_estimator=True)
```

警告：
程序执行可能耗时很长或过早结束。数据标准化有助于快速收敛。这将在下面的教程中说明。

```
sorted(CV_results.keys())
# ['estimator', 'fit_time', 'score_time', 'test_score']

np.round(CV_results['test_score'],3)
# [0.902, 0.937, 0.956, 0.841, 0.846]
```

获取 5 个估计器

```
for model in CV_results['estimator']:
    print(np.round(model.coef_,1))
```

## 11.5 交叉验证

第一次交叉验证得到的模型参数
有三个判别函数，对应三个类别
六个特征 ['carat', 'depth', 'table', 'x', 'y', 'z']
它们的系数如下所示

```
[[-11.   0.2  0.1  0.3 -2.3 -0.1]
 [  3.2  0.   0.  -0.4  0.4 -0.1]
 [  7.8 -0.2 -0.2  0.1  1.9  0.1]]
```

第二次交叉验证得到的模型参数

```
[[-11.2  0.1  0.1  0.5 -2.6 -0.1]
 [  3.3 -0.   0.  -0.1  0.5 -0.1]
 [  7.9 -0.1 -0.2 -0.4  2.2  0.2]]
```

第三次交叉验证得到的模型参数

```
[[-10.7  0.2  0.2 -0.3 -2.1 -0. ]
 [  3.6 -0.   0.  -0.5  0.7 -0. ]
 [  7.1 -0.2 -0.2  0.8  1.4  0. ]]
```

第四次交叉验证得到的模型参数

```
[[-10.5  0.2  0.2  0.1 -2.8 -0.1]
 [  1.8 -0.   0.  -0.4  0.8 -0.1]
 [  8.6 -0.2 -0.2  0.2  2.   0.2]]
```

第五次交叉验证得到的模型参数

```
[[-10.2  0.3  0.2  0.3 -4.5 -0.7]
 [  4.7 -0.  -0.   1.2 -0.4 -0.7]
 [  5.5 -0.3 -0.2 -1.5  4.9  1.4]]
```

警告：
程序执行可能提前终止了。数据标准化有助于快速收敛。请参阅下一个教程。

推断：
列出了五次交叉验证的模型参数。得分为 [0.902, 0.937, 0.956, 0.841, 0.846]。中位数得分可作为模型性能的估计值。
每次交叉验证都有三个判别函数。有六个特征 ['carat', 'depth', 'table', 'x', 'y', 'z']。

## 分类：使用标准化

按照教程 11.4.1 进行数据设置（价格->3个类别）

```
from sklearn.model_selection import cross_validate
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
```

导入分类器 ‘LogisticRegression’
```
from sklearn import linear_model
classifier = linear_model.LogisticRegression(tol=0.01, max_iter = 500)
```

设置一个包含两个步骤的管道：(a) 标准化 X，(b) 然后运行分类器
```
pipeline = make_pipeline(StandardScaler(), classifier)
```

执行5折交叉验证
```
CV_results = cross_validate(pipeline,
                            X,
                            y,
                            cv=5,
                            return_estimator=True)
```

```
sorted(CV_results.keys())
# ['estimator', 'fit_time', 'score_time', 'test_score']
np.round(CV_results['test_score'],3)
# [0.901, 0.937, 0.956, 0.842, 0.849]
```

获取5个估计器
```
for model in CV_results['estimator']:
    print(np.round(model[1].coef_,3))
```

推断：
数据标准化有助于快速收敛。因此，与之前的教程不同，本次执行正常完成。
列出了五次交叉验证的模型参数。得分为 [0.901, 0.937, 0.956, 0.842, 0.849]。中位数得分可作为模型性能的估计值。
每次交叉验证都有三个判别函数。

## 11.6 构建稳健的机器学习模型

机器学习工程师在构建稳健的机器学习模型时需要考虑几个因素。模型构建过程中涉及的典型步骤可总结如下：

- 1. 数据预处理：处理缺失值、处理异常值、对分类变量进行编码，并在需要时对特征进行缩放/归一化（参见第 2.8 节）。请注意，在典型的机器学习项目中，数据预处理大约占总工作量的 70%。
- 2. 超参数调优：使用网格搜索（参见第 9.4 节）等技术为模型找到最佳的超参数组合，以确定能产生最佳性能的组合。
- 3. 模型训练：使用选定的超参数在训练数据集上训练模型。
- 4. 集成方法：通过组合多个模型（如 bagging（例如随机森林）或 boosting（例如 AdaBoost、梯度提升））来提高模型性能。Bagging 依赖于平均值或其他集中趋势。Boosting 专注于顺序学习。
- 5. 交叉验证：通过评估模型在不同数据子集上的泛化能力，提供更稳健的模型性能估计，以识别潜在问题，如过拟合（参见第 11.5 节）。
- 6. 模型评估：评估模型的性能。指标包括准确率、精确率、召回率和 F1 分数（参见第 6.3 节）。
- 7. 测试集评估：获得模型对新的、未见过数据的泛化能力的最终无偏评估，确保其在现实场景中表现良好。
- 8. ROC/AUC 分析：特别适用于分类模型，ROC/AUC 分析提供了模型在不同阈值下区分不同类别的能力的见解（参见第 9.5.3 节）。这有助于研究敏感性和特异性之间的权衡。
- 9. 偏差-方差分析：有助于平衡模型的简单性和复杂性，指导决策以避免欠拟合（高偏差）或过拟合（高方差）。

其中一些主题已在前面介绍过。本节涵盖的主题包括使用偏差-方差权衡来缓解过拟合和欠拟合、测试-训练收敛、训练-验证-分割、超参数调优、集成方法和 ROC/AUC 分析。

### 11.6.1 超参数调优

在机器学习中，模型本质上是一个数学表示，它从数据中学习模式和关系。这个学习过程涉及根据输入数据调整参数，以做出准确的预测或分类。然而，除了这些参数之外，还有另一组参数被称为超参数。

超参数不是从数据中学习的。它们是在模型开发阶段手动设置的。它们在促进有效的模型开发和训练方面起着至关重要的作用。以下是提到的超参数的细分：

- 1. 训练-测试分割比例：定义用于训练模型与测试其性能的数据集比例。
- 2. 代价或损失函数的选择：决定模型如何评估其预测值与实际值之间的差异。示例包括绝对误差、平方误差、Huber 损失、交叉熵、对数损失、指数损失和铰链损失。
- 3. 优化算法的选择：规定模型在训练期间如何调整其参数以最小化定义的损失函数。选项包括小批量梯度下降、随机梯度下降、Adagrad 和 Adam 等。
- 4. 训练中的迭代次数（周期）：指定在训练期间整个数据集通过机器学习模型向前和向后传递的次数。
- 5. 优化算法中的学习率：一个关键的超参数，控制优化过程中采取的步长大小。它影响模型学习的快慢。
- 6. 正则化项的乘法因子（α）：与正则化技术相关，其中在损失函数中添加惩罚项以防止过拟合。乘法因子（α）决定了这种正则化的强度。
- 7. 惩罚——例如，L2 正则化：指定应用的正则化的类型和强度。L2 正则化对模型中的大权重进行惩罚。
- 8. 支持向量机的 C 和 σ 超参数：在支持向量机（SVM）的背景下，这些参数控制实现平滑决策边界和正确分类训练点之间的权衡。
- 9. k 近邻中的 k：在 k 近邻算法中，‘k’ 表示在进行预测时要考虑的最近邻的数量。

理解和适当调整这些超参数对于实现最佳模型性能并避免过拟合或欠拟合等问题至关重要。这通常涉及一个称为超参数调优或优化的过程，其中测试不同的超参数组合，以找到针对给定机器学习任务最有效的配置。

### 11.6.2 集成方法

集成方法涉及使用一组多个分类器或**模型**，并结合它们的预测来做出**具有更高准确性和稳健性**的决策。集成部署了诸如 bagging、boosting、随机森林以及使用不同分类模型等方法。集成旨在提高预测的准确性（Han 等人，2014）。

## Bagging

Bagging 使用重采样技术。从给定的数据集中随机选择一个数据样本（有放回）。基于该样本构建一个合适的分类模型。这个采样和模型构建的过程重复进行，以开发 k 个分类器。待预测的数据对象被传递给 k 个模型的集成。检查 k 个分类器预测的目标标签，并且

## Bagging

![](img/91137c9ca9c22076d6a8198bb3ca97fa_394_0.png)

图 11.7 Bagging

![](img/91137c9ca9c22076d6a8198bb3ca97fa_394_1.png)

图 11.8 Boosting

将出现频率最高的标签分配给新对象。我们也可以将此方法用于回归，方法是计算 k 个预测的平均值。与单个分类器相比，Bagging 提高了准确性，并且受噪声影响较小。

## Boosting

Boosting 是 Bagging 的一种改进。在按顺序从数据样本 s₁ ... sₖ 构建模型 m₁ ... mₖ 的过程中，每次模型构建/测试后，被错误分类的数据会被赋予额外的权重。准确率更高的模型从新兴分类器的集成中获得更高的投票权重。Boosting 的预期准确率更高，但可能倾向于对错误分类的数据过拟合（图 11.7 和 11.8）。

## Random Forest

我们讨论了通过根据属性对分类的贡献进行排序和选择来构建决策树分类器。我们不是构建一棵树，而是可以使用以下方法构建多棵树：

- 随机数据采样：为每棵决策树随机选择训练数据的不同子集。此过程称为自助法。
- 特征随机性：在构建每棵决策树时，在每个分裂点考虑特征的随机子集。这有助于降低过拟合的风险，并使树之间去相关。

我们将要预测的数据对象传递给所有单棵树，并选择获得最多投票的目标标签。这种决策树的集成称为随机森林。它是机器学习中部署的一种流行方法（图 11.9 和 11.10）。

## Hard Voting Classifier

另一种技术是构建一组不同的分类模型（例如，逻辑回归、线性判别分析、随机森林、支持向量机）。我们可以将要预测的数据传递给所有这些分类器，并选择获得最多投票的目标标签。这称为硬投票分类器（图 11.11）。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_395_0.png)

![](img/91137c9ca9c22076d6a8198bb3ca97fa_396_0.png)

图 11.10 通过特征随机性实现的随机森林

![](img/91137c9ca9c22076d6a8198bb3ca97fa_396_1.png)

图 11.11 硬投票

### 11.6.3 偏差-方差权衡

模型预测中的误差由三个部分组成——噪声、偏差和方差。噪声是由于数据收集错误、异常值和未知特征导致的不可解释的误差。当模型做出简单的假设，而特征到目标的实际映射很复杂时，就会发生偏差。例如，提出一个线性模型，而底层分布是二次或更高次多项式。高偏差可能导致欠拟合模型。高偏差模型的例子包括线性回归、逻辑回归和线性判别分析。这些模型学习速度快，但灵活性较低。低偏差模型的例子包括决策树、k-近邻和支持向量机。

方差指的是对数据波动的响应性。具有复杂结构的模型，如高次多项式，通常表现出较高的方差，这可能源于训练数据集中的随机噪声。通常，非线性模型如决策树、k-近邻和支持向量机具有较高的灵活性和方差，导致过拟合。相反，具有低方差特征的模型，如线性回归、逻辑回归和线性判别分析，则不太容易过拟合。为了减轻过拟合，一种策略涉及正则化，即平滑或约束模型。例如，减少变量的次数（见图 11.6）是多项式模型中的一种正则化方法。在线性模型中，可以通过使用岭回归、lasso 回归和弹性网络技术施加权重约束来实现正则化。

增加模型的复杂性通常会增加其方差，同时降低其偏差。相反，降低复杂性会增加偏差并降低方差。在两者之间取得平衡至关重要，下一节将探讨实现这种权衡的解决方案之一。图 11.7 阐述了这一思想。

### 11.6.4 训练-测试收敛

这是一种确保模型能够很好地泛化到新的、未见过的数据的方法，确保模型的可靠性和有效性。我们将数据集随机分为两部分——一个大的训练数据集（包含 80% 的数据）和一个较小的测试数据集（包含其余数据）。使用训练数据集构建的模型在测试数据集上进行测试。训练和测试性能使用诸如“损失”或“准确率”等指标进行比较（图 11.12）。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_397_0.png)

图 11.12 训练-测试收敛

如果模型在训练数据上表现良好，但在测试数据上表现不佳，则表明存在过拟合，这意味着模型已经学会过于紧密地拟合训练数据，可能无法很好地泛化到新的、未见过的数据。为了实现测试-训练收敛，我们使用交叉验证、正则化、早停和仔细的超参数调优等技术来找到模型复杂性和泛化之间的适当平衡。其思想是避免过拟合，并确保模型在训练和测试阶段的性能保持一致。我们重复训练-测试迭代以实现训练和测试性能的收敛。换句话说，收敛发生在多个周期之后，如图 11.7 所示。

### 11.6.5 训练、验证、测试划分

我们可以在训练期间将样本数据划分为三个数据集——训练集、验证集和测试集。见图 11.8。训练-验证-测试的过程会重复进行，以实现性能的收敛。这种系统化的方法评估了模型在新的、未见过的数据上的可能表现。让我们深入了解此过程的不同阶段：

1.  训练阶段：在此阶段，模型从训练数据集中获取知识。训练数据作为主要集合，通过各种算法来优化模型的权重和偏差，使其能够掌握数据中的模式和关系。
2.  验证阶段：利用称为验证数据的子集，此阶段微调模型的超参数。超参数是控制学习过程的关键配置设置，与数据驱动的参数不同。通过使用单独的验证集，可以进行调整以提高模型性能，而不会导致过拟合。
3.  测试阶段：在训练和微调之后，必须在全新的数据上评估模型，以评估其泛化能力。测试数据是最终性能的无偏度量，用于应用模型并衡量其有效性。

整个训练、验证和测试过程通常会迭代重复，直到模型达到令人满意的性能水平。这种迭代性质允许进行动态调整，例如修改超参数或引入额外数据，以提高模型的整体有效性（图 11.13）。

评估后，模型将应用于现实世界的数据以供实际使用。这可能涉及产品推荐、欺诈检测、医疗诊断或驾驶中的自主决策等任务。在现实场景中持续监控模型的性能对于其持续有效性至关重要。随着现实世界数据分布随时间演变，模型可能需要定期更新或重新训练。持续监控确保模型在动态环境中保持有效和相关。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_399_0.png)

图 11.13 训练、验证、测试

本质上，训练-验证-测试方法系统地开发能够泛化新数据的机器学习模型。它确保模型不仅从训练数据中学习，而且在实际部署之前经过微调和验证。该过程的迭代性质允许进行持续调整，确保模型在动态、现实条件下的适应性和有效性。

### 11.6.6 受试者工作特征：ROC/AUC 分析

受试者工作特征分析通常与逻辑回归模型一起使用，特别是在二元分类问题中。在二元逻辑回归中，模型输出观测值属于正类的概率。概率大于或等于 0.5（阈值）的观测值被分类为正类，低于 0.5 的被分类为负类。ROC 分析涉及改变分类阈值，以产生一系列真正例率（灵敏度）和假正例率（1 - 特异度）。ROC 曲线是这种权衡的图形表示，曲线上的每个点代表不同的阈值。ROC 曲线下面积是一个标量指标，总结了模型在所有可能阈值下的性能。其范围从 0 到 1，值越高表示对正类和负类的区分能力越好。图 11.14 说明了 ROC/AUC，比较了三个分类器在任意数据集上的性能。

图 11.14 ROC/AUC 分析

![](img/91137c9ca9c22076d6a8198bb3ca97fa_399_1.png)

ROC/AUC分析也可扩展至其他分类问题。第9.5.3节展示了将ROC/AUC分析扩展至生存分析的示例。

# 数据分析实战

> **典型的机器学习应用：YouTube广告（Zappin等人，2021年）**

数字营销指的是在电子设备上进行的广告活动，例如在线视频、社交媒体帖子。与杂志广告、广告牌、直邮和电视等传统营销方式相比，它更具成本效益且针对性更强。YouTube拥有数十亿用户，每天观看的视频时长高达数十亿小时。互联网审查是指互联网监管机构对信息发布或访问实施的控制或压制。YouTube通过三种主要方式审查内容——内容移除、频道移除和取消获利。在取消获利的情况下，内容创作者在其YouTube视频中无法获得付费广告。公司对其广告所关联的内容类型更为敏感。YouTube的审查算法并未公开。

上述论文提出了一种方法，该方法采用四种机器学习算法，即C4.5、随机森林、线性回归和支持向量机，来预测YouTube视频元数据的变化是否会导致审查。

# 总结

人类从经验中学习，而机器则从数据中学习，并随着时间的推移提高准确性，无需被编程来执行此操作。机器学习涉及识别优化预测能力的正确模型参数，并从可用数据中提取信息。机器学习过程大致可分为监督学习、无监督学习、半监督学习和强化学习。

在监督学习中，样本数据包含输入特征和期望输出（目标）。数据样本被分为两个集合——训练数据集和测试数据集。训练数据集用于训练线性判别分析、决策树和支持向量机等算法。然后，模型在测试数据集上进行测试。训练-测试过程会重复进行，直到产生一个准确的模型。分类算法经过训练以预测分类类别标签（名义型或有序型）。回归算法是经过训练以预测数值（实数）的连续值函数。

对于大数据集，详尽的代数优化解决方案在计算上是不可行的。替代方案是使用迭代解决方案，同时充分考虑模型拟合度。梯度下降是一种迭代优化技术，用于寻找可微函数的局部最小值。该技术可用于寻找优化指定成本函数的模型参数（系数）。变体包括随机梯度下降、小批量梯度下降、批量梯度下降、Adagrad、Adam等。

批量梯度下降在每次迭代中使用整个数据集（大小为‘n’）。在随机梯度下降（SGD）中，每次迭代仅从‘n’个可用点中随机选择一个数据点。小批量梯度下降是SGD速度和批量梯度下降拟合优度之间的折衷方案，在每次迭代中随机选择‘m’个数据点的子集（1 < m < n）。它会多次重复梯度下降过程，直到满足指定的收敛标准。SGD内存效率高且收敛速度快，使其成为大数据集的首选。虽然它能快速提供令人满意的解决方案，但可能不是最优的，但它能有效地逃离局部最小值。学习率对收敛速度的影响至关重要，因为过低或过高的学习率分别会导致收敛缓慢或振荡。缩放，尤其是在SGD中，非常敏感，因此标准化数据输入是一种常见做法。SGD应用于大规模和稀疏机器学习，特别是在文本分类和自然语言处理等任务中。

正则化技术，包括岭回归和Lasso回归，旨在降低模型复杂度并防止过拟合。岭回归通过添加惩罚项来最小化L2范数，以解决多重共线性问题。Lasso回归使用L1范数，将系数绝对值之和作为惩罚项添加，有助于特征消除。弹性网络正则化结合了L1和L2正则化，在处理相关特征时很有帮助。这些技术有助于提高模型泛化能力和特征选择。

预测误差的组成部分包括噪声、偏差和方差。噪声源于数据收集中的错误和异常值，导致不可解释的误差。当模型对复杂的特征到目标映射做出过于简单的假设时，就会产生偏差，这可能导致欠拟合模型。高偏差模型包括线性回归、逻辑回归和线性判别分析，它们以速度快但灵活性有限而闻名。相反，低偏差模型提供更多的灵活性，例如决策树、k近邻和支持向量机。方差代表对数据变化的敏感性，与模型复杂度相关。复杂的模型，如高阶多项式，可能表现出高方差，导致过拟合。非线性模型，如决策树、k近邻和支持向量机，通常具有高灵活性和高方差。正则化技术，如岭回归和Lasso回归，被用来缓解过拟合。该笔记强调需要在模型复杂度和方差之间进行权衡，倡导达到最佳平衡。

训练-测试收敛是一种确保模型能够泛化到新的、未见过的数据的方法。将数据集随机分为较大的训练集（80%）和较小的测试集，通过比较训练和测试结果来评估模型的性能。当模型在训练集上表现优异但在测试集上表现不佳时，就识别出过拟合，这促使采用交叉验证、正则化、早停和超参数调优等技术来实现收敛。训练-验证-测试划分扩展了这一概念，在训练过程中将样本数据分为三个集合：训练集、验证集和测试集。训练阶段专注于学习模型参数，验证数据用于微调超参数。在应用阶段，测试数据提供了模型在现实场景中性能的最终、无偏估计。

超参数是手动设置的、影响模型开发的参数。关键的超参数包括训练-测试划分比例、成本或损失函数选择、优化算法、训练中的迭代次数、学习率、正则化项以及其他特定于模型的参数。

集成方法，以bagging、boosting和随机森林等技术为例，将多个模型结合起来以增强准确性和鲁棒性。Bagging涉及重采样，而boosting则为错误分类的数据分配更高的权重，两者都有助于提高准确性，尽管可能存在过拟合挑战。受试者工作特征曲线和AUC-ROC指标为模型在不同阈值下区分各类别的能力提供了有价值的见解。

# 问题

理解——简要说明：

- 1. 交叉验证。
- 2. 自助法。
- 3. 重采样。
- 4. 正则化。
- 5. 弹性网络。
- 6. 小批量梯度下降。
- 7. 训练-验证-测试模型。
- 8. 惩罚项与学习率。
- 9. 回归中使用的损失函数。
- 10. 分类中使用的损失函数。
- 11. 梯度下降算法。
- 12. 超参数调优。
- 13. 偏差-方差权衡。

## 分析

14. 解释监督学习、无监督学习、半监督学习和强化学习之间的根本区别。为每种机器学习范式提供现实世界应用的例子。

15. 正则化技术，如岭回归和Lasso回归，通常用于线性模型以防止过拟合。比较并对比岭回归和Lasso回归之间的主要区别。在什么情况下你会选择其中一种而不是另一种，为什么？

16. 讨论机器学习中梯度下降优化的概念。有哪些不同的梯度下降技术，如随机梯度下降和小批量梯度下降？梯度下降方法的选择如何影响模型的收敛性和计算效率？

17. 解释超参数在机器学习模型中的重要性。请提供不同机器学习算法中使用的超参数的具体例子，并描述它们在模型开发和优化中的作用。

18. 重采样技术，如K折交叉验证和自助法，对于评估机器学习模型的性能至关重要。描述K折交叉验证的工作原理及其在评估模型性能方面的优势。在什么情况下你会更倾向于使用自助重采样？

19. 在机器学习模型的背景下定义偏差-方差权衡。增加模型复杂度如何影响偏差和方差？提供实际例子，说明不同的建模选择如何影响现实世界应用中的偏差-方差权衡。

20. 讨论机器学习中的数据标准化过程，以及为什么在训练某些算法之前它是必不可少的。提供显著受益于数据标准化的机器学习模型的例子，并解释原因。

21. 集成方法在机器学习中被广泛使用。解释集成方法的概念，并提供随机森林和梯度提升等算法的例子。这些方法如何提高预测性能，它们适合哪些类型的问题？

22. 在集成方法的背景下解释bagging和boosting之间的区别。这些方法如何提高预测准确性，每种方法的潜在缺点是什么？

23. 为什么在讨论训练-测试收敛时，模型必须在训练集和测试集上都表现良好？当模型在训练数据上表现良好但在测试数据上表现不佳时，这表明了什么？

24. 考虑训练-验证-测试划分的概念。为什么除了训练集和测试集之外，还需要一个单独的验证集？这些子集在机器学习过程中的各自目的是什么？

25. 在随机森林的背景下，解释随机采样和特征随机性如何有助于提高预测准确性。与单个决策树相比，使用随机森林有哪些优势？

## 练习

# I. 回归

### 用于回归的IMDB电影用户评分

此处的目标是根据一组特征预测用户评分。
IMDB数据库是由电影制片厂和影迷提供的电影数据集合，可能是网络上最大的电影数据库，由亚马逊运营。我们考虑一个包含58,788行和24个变量的电影用户评分数据库。
我们想要预测的目标是电影的‘评分’。
特征选择包括了大部分的数值变量。我们将排除非数值变量，如标题和MPAA分级。我们还将排除预算，因为它有大量空值条目。
参考：
https://vincentarelbundock.github.io/Rdatasets/articles/data.html—ggplot2movies
文档 https://vincentarelbundock.github.io/Rdatasets/doc/ggplot2movies/movies.html
CSV https://vincentarelbundock.github.io/Rdatasets/csv/ggplot2movies/movies.csv

### 练习 11.1 交叉验证

对钻石价格与特征进行回归分析。使用交叉验证方法预测模型性能。

### 练习 11.2 使用L2惩罚的正则化

对钻石价格与特征进行回归分析，使用L2惩罚进行正则化。

### 练习 11.3 使用L1惩罚的正则化

对钻石价格与特征进行回归分析，使用L1惩罚进行正则化。这有助于特征选择吗？

### 练习 11.4 随机梯度下降

对钻石价格与特征进行回归分析，使用随机梯度下降。结果与不使用梯度下降方法的线性回归有何不同？

### 练习 11.5 网格搜索以确定最佳模型参数

对钻石价格与特征进行回归分析。使用网格搜索选择最佳模型参数。

# II. 分类

以下练习使用鸢尾花数据集。

### 练习 11.7 交叉验证

构建一个基于四个特征对鸢尾花物种进行分类的分类模型。使用交叉验证方法预测模型准确率。

### 练习 11.8 使用L2惩罚的正则化

构建一个基于四个特征对鸢尾花物种进行分类的分类模型，使用L2惩罚进行正则化。

### 练习 11.9 使用L1惩罚进行特征选择的正则化

构建一个基于四个特征对鸢尾花物种进行分类的分类模型，使用L1惩罚进行正则化。这有助于特征选择吗？

### 练习 11.10 随机梯度下降

构建一个基于四个特征对鸢尾花物种进行分类的分类模型，使用随机梯度下降。结果与不使用梯度下降方法的分类模型有何不同？

### 练习 11.11 网格搜索以确定最佳模型参数

构建一个基于四个特征对鸢尾花物种进行分类的分类模型。使用网格搜索选择最佳模型参数。

# 参考文献

Chollet F (2019) Chollet—2018—Deep learning with Python. In: Manning, vol 53, Issue 9
Géron A (2019) Hands-on machine learning with Scikit-Learn, Keras, and TensorFlow (2019, O’reilly). In: Hands-on machine learning with R
Han J, Kamber M, Pei J (2014) Data mining. Concepts and techniques, 3rd edn. The Morgan Kaufmann series in data management systems. In: Proceedings—2013 international conference on machine intelligence research and advancement, ICMIRA 2013
Zappin A, Malik H, Shakshuki EM, Dampier DA (2021) YouTube monetization and censorship by proxy: a machine learning prospective. Procedia Comput Sci 198. https://doi.org/10.1016/j.procs.2021.12.207

# 第12章
人工智能与深度神经网络

![](img/91137c9ca9c22076d6a8198bb3ca97fa_406_0.png)

## 学习目标

- 理解人工智能和人工神经网络的基本概念。
- 熟悉机器学习模型——监督学习、无监督学习、半监督学习和强化学习。
- 详细了解人工神经网络架构、组件、概念及相关软件框架。
- 讨论前馈神经网络（FFNN）并演示其应用。
- 讨论卷积神经网络（CNN）并演示其应用。
- 理解循环神经网络（RNN）。
- 讨论长短期记忆网络（LSTM）并演示其应用。

## 概述

本章首先从认知科学的角度介绍人工智能及其前沿。然后我们概述人工神经网络——概念、组件、架构和软件包。我们详细探讨多层前馈网络及其使用Python和Keras框架的实现。接着讨论卷积神经网络及其实现。最后，我们探索循环神经网络、LSTM及其实现。

**补充信息** 在线版本包含补充材料，可在 [https://doi.org/10.1007/978-981-99-0353-5_12](https://doi.org/10.1007/978-981-99-0353-5_12) 获取。

© 作者，经Springer Nature Singapore Pte Ltd.独家许可，2025
S. Sundararajan, *Multivariate Analysis and Machine Learning Techniques*,
Transactions on Computer Systems and Networks,
[https://doi.org/10.1007/978-981-99-0353-5_12](https://doi.org/10.1007/978-981-99-0353-5_12)

391

## 定义

激活函数：激活函数是神经元中的一个变换函数，它使用sigmoid、双曲正切、softmax和修正线性单元等函数，将输入的加权和转换为输出。

AdaGrad：AdaGrad是一种采用梯度下降的优化算法，它为每个变量定制步长。这种调整由优化函数相对于该特定变量的偏导数决定。

人工智能（AI）：AI是‘制造智能机器的科学与工程’。AI有两种方法——符号主义和连接主义。基于规则的医疗专家系统是符号系统的例子。人工神经网络是连接主义系统的例子。

反向传播：在人工神经网络的学习过程中，使用损失函数计算输出与目标之间的偏差。权重根据其对误差的贡献进行调整，应用链式法则，通过一个从输出层反向遍历的算法进行。这在多层神经网络中称为反向传播。

卷积：卷积是将一个滤波器（F）迭代地应用于图像（I）的所有像素。滤波器（F）携带一组使用反向传播算法学习到的权重。滤波器可以被视为存储一个单一模式。当我们将此滤波器在相应的输入上进行卷积时，我们发现滤波器与输入中不同位置之间的相似程度。此原理用于边缘检测。

卷积神经网络架构（CNN）：CNN是适用于图像处理的前馈神经网络的特例。CNN由以下部分组成——特征提取和分类。

代价函数：与损失函数相同。

深度学习：深度学习强调使用连接主义设计的神经元，通过逐层学习越来越有意义的表示。

特征检测：特征检测是图像处理的第一阶段。有各种特征——边缘、角点、脊线和斑点/区域。小的连续区域通常描述这些特征。特征的识别，例如边缘，不依赖于它们在边缘内的位置。

特征提取：特征提取部分由许多卷积层组成，后接池化层。

前馈神经网络（FFNN）：前馈神经网络是一种简单的多层神经网络架构。输入数据通过隐藏层单向移动到输出层。这些层不会向任何先前的层提供反馈。节点之间的连接在任何阶段都不会形成循环。

梯度下降：在神经网络中，学习过程涉及发现一组模型参数配置，以在给定的训练数据样本集上最小化指定的损失函数。随机选择数据批次，并计算模型参数相对于损失的梯度。然后，参数会按照由学习率确定的比例进行调整，方向与梯度相反。这个过程通过多次遍历整个数据集反复进行，旨在根据预定义的标准实现收敛。

学习过程：在神经网络中，学习涉及寻找一组模型参数，使得对于给定的训练数据样本，损失函数最小化。

损失函数，也称为代价函数或目标函数，是一种数学函数，用于量化机器学习模型预测值与实际目标值之间的差异。损失函数衡量模型性能。

机器学习：机器学习涉及根据可用数据中的信息，识别出能够优化预测能力的正确模型参数。

网络层：深度学习神经网络将包含多个层，每层都有一组神经元。除输入层外，每一层都包含 (a) 一个激活函数——它接受一个张量输入并生成一个张量输出，以及 (b) 当前状态——存储在 TensorFlow 变量中的（系数）权重。

神经网络：神经网络由按层排列的神经元组成，通过其输入层处理外部输入，并从其输出层产生最终输出。中间的隐藏层通常经过训练，以识别对确定最终输出至关重要的中间概念。

神经元：一个神经元接受一个或多个输入，将每个输入乘以一个权重参数，将它们求和，并在总和上添加一个偏置项。加权和作为输入传递给激活函数，激活函数对其进行转换。神经元的输出被发送到下一层的神经元。

优化技术：优化技术有助于最小化损失函数（或优化代价函数）。优化器指定了如何使用损失的梯度来更新参数。以下是一些常用的优化器——梯度下降、AdaGrad、RMSProp 和 Adam。

循环神经网络 (RNN)：循环神经网络 (RNN) 是一种反馈神经网络。它也被称为自联想网络。RNN 旨在识别序列，例如由单词序列组成的自然语言句子，或由一系列股票价格组成的公司股票市场状况。

正则化通过引入各种技术来抵消过拟合。这些技术包括惩罚较大的权重（系数）、在每次梯度下降迭代中随机排除某些节点，以及利用验证集在验证集上的损失达到收敛时停止训练过程等。

RMSProp：RMSProp（均方根传播）是一种优化算法，它吸收了梯度下降和 AdaGrad 的特性——它使用部分梯度的衰减平均值来确定每个变量的步长。

LSTM 模型是用于学习长距离关联的改进型 RNN。LSTM 可以将选定的信息保存到记忆中，通过清除信息来遗忘信息，并专注于与上下文相关的记忆。

## 12.1 人工智能

人工智能 (AI) 一词由斯坦福大学计算机科学名誉教授 John McCarthy 于 1955 年提出。他将 AI 定义为“制造智能机器的科学与工程”（Andresen 2002）。AI 研究与学习（记忆和泛化）、推理（归纳和演绎）、问题解决、感知和语言相关。

随着能够处理大数据和支持机器智能的强大系统的出现，AI 研究在 2010 年代获得了巨大推动。追溯 AI 的历史，有两点观察值得提及，因为它们揭示了该领域的深刻思想。数学家、计算机科学家和逻辑学家 Allan M Turing 被认为是 AI 的创始人之一，他预测计算机终有一天会下出极其出色的国际象棋。1997 年，IBM 的国际象棋计算机 Deep Blue 在六局比赛中击败了当时的卫冕世界冠军 Garry Kasparov。Deep Blue 是一台 256 核的机器，每秒可检查 2 亿种可能的走法，并能前瞻多达 14 步棋。麻省理工学院名誉教授、世界上最伟大的认知科学家和语言学家之一 Noam Chomsky 发表了发人深省的评论——“计算机在国际象棋上击败特级大师，就像推土机赢得奥运会举重比赛一样有趣”（Copeland 2023）。

然而，另一端的许多人，如尤瓦尔·诺亚·哈拉里，对人工智能的可能性感到敬畏。“一旦人工智能在大多数认知任务上超越人类，就业市场会发生什么？一个庞大的、经济上无用的新阶级会产生什么政治影响？当纳米技术和再生医学将八十岁变成新的五十岁时，人际关系、家庭和养老基金会发生什么？当生物技术使我们能够设计婴儿并在富人和穷人之间打开前所未有的鸿沟时，人类社会会发生什么？”（Harari 2016）。他继续说，这样的发展可能在 2040 年左右发生。

虽然撇开社会学家提出的深刻问题，我们可能需要承认 AI 提出了一些哲学的基本问题——特别是认识论（知识理论）和价值论（原则和价值理论）。什么是智能？它是如何工作的？人类智能与动物智能有何不同？语言能力的基础是什么？什么是“推理”？什么是伦理？这些都是当今科学研究的重大问题。所有生物都拥有基因编码的本能。动物（包括人类）通过与环境的互动发展行为模式。然而，人类似乎拥有一种独特的官能，“推理”，它导致自我意识和对生命“意义”和“真理”的抽象追求。人类心智的构成和规则仍然难以捉摸，从释迦牟尼和芝诺的时代到诺贝尔奖得主弗朗西斯·克里克（生物物理学家和神经科学家），他假设所有人类的情感、思想、行为和意识本身都是大脑神经活动的产物。AI 能在多大程度上模拟人类心智？还需要多少年的科学研究才能让我们达到如此有效的模型？这些是留给后人的问题（图 12.1）。

现在让我们审视一下当今机器智能的现状。众所周知，AI 在众多领域都有应用，例如生物信息学、医疗保健、自然语言处理、数字图像处理、自动化、商业、政府和公共服务等。

探索基因数据有助于检测异常、识别因果基因型-表型联系、预测潜在问题，并提供个性化药物推荐以增强医疗干预。单个人类基因组序列的数据量约为 200 GB！研究人员构建概率模型，如马尔可夫链和隐马尔可夫模型来研究 DNA 序列。制药公司使用 AI 进行具有成本效益的药物发现。AI 系统支持医疗诊断、预防保健以及基于历史数据的故障预测。

自然语言处理 (NLP) 技术有助于理解书面或口语形式的人类语言，并将其翻译成另一种语言或响应命令。一些应用包括语音操作的 GPS 系统、翻译工具、语音转文本听写和客户服务聊天机器人。

卷积神经网络 (CNN) 架构被广泛用于构建数字图像处理模型。其中一个应用是生物医学

![](img/91137c9ca9c22076d6a8198bb3ca97fa_410_0.png)

图像处理，它帮助医疗从业者可视化、检查、识别和治疗内部器官和系统的畸形。遥感研究侧重于对难以直接获取或人工评估的大量信息进行自动化和高效分析，例如卫星图像、地理传感器数据、风暴、野火等。计算机视觉使计算设备和系统能够从数字图像中收集有意义的信息并据此采取行动。

人工智能的一个蓬勃发展的领域是生成式人工智能，包括利用强化学习、生成对抗网络（GAN）和基于Transformer的模型进行跨多种媒介（如文本、代码、音频、图像和视频）内容创建的算法。该领域的一个典范应用是OpenAI的ChatGPT，它能熟练地编写计算机程序、创作音乐以及撰写短篇故事和文章。该应用由大型语言模型（LLM）驱动，代表了Transformer模型最成功的应用之一。LLM从海量数据集中获取知识，并正在广泛的主题领域进行探索，从增强AI的语言能力到解码蛋白质。

## 12.2 机器学习模型

机器学习在20世纪90年代末成为一个流行词。虽然人工智能是创建智能机器的更广泛概念，但机器学习（ML）是人工智能中的一种特定方法，涉及使用算法使机器能够从数据中学习。机器学习涉及识别优化预测能力的正确模型参数，并从可用数据中提取信息。数据样本预期由一组特征和可能的相应目标组成。从数据样本中，随机选择子集并进一步划分为训练集和测试集。训练和测试反复迭代进行，以开发出具有准确性能的模型。我们还看到，机器学习可以大致分类如下：

- 监督学习：训练数据包含期望的结果。
- 无监督学习：训练数据不包含期望的结果。
- 半监督学习：训练数据包含少量期望的结果。
- 强化学习：来自一系列行动的奖励。

### 12.2.1 监督学习

我们在上一章详细讨论了监督学习及其应用。如我们所知，在这种方法中，训练数据包括输入特征和期望的目标。基于数据样本，算法学习在给定一组特征的情况下预测输出（目标）。如果目标是一组离散类别，则该任务称为分类。如果目标是连续变量，则该任务称为回归。一些监督学习应用包括图像分类、医疗诊断、语言翻译、语音识别、情感分析、自动驾驶、客户流失预测、股价预测、推荐系统、天气预报、市场细分等。

### 12.2.2 无监督学习

在这种学习方法中，训练数据包括输入特征，但不包括期望的结果。一些无监督学习方法旨在发现数据中具有相似特征的组。称为聚类分析，它提供了多种技术将对象划分为称为簇的同质组。每个簇中的对象往往相似，而与其他簇中的对象不同（Han等人，2014）。无监督学习的一些应用包括社交网络分析、推荐系统（协同过滤）、客户细分、市场篮子分析、图像压缩、基因组测序等。

ChatGPT和其他使用GPT架构的模型通过无监督学习进行预训练。预训练阶段涉及利用互联网上广泛且多样化的公开文本，根据前文上下文预测句子中的下一个词。然而，必须注意以下几点。在预训练阶段之后，这些模型使用监督学习或替代方法针对特定任务进行微调。就ChatGPT而言，微调过程结合了自定义数据集和来自人类反馈的强化学习，增强了模型在交互式应用中的控制和安全性。

### 12.2.3 半监督学习

半监督学习使我们能够构建标记训练数据可能稀疏或成本高昂的系统。在这种学习方法中，训练数据由少量标记数据和大量未标记数据组成。首先，在有限的数据集上训练一个神经网络模型，其中聚类算法对相似项目进行分组和标记。这些标记随后用于分类其他数据点。

一个例子是谷歌应用程序——“收件箱智能回复”。这个由谷歌“Expander机器学习系统”开发的应用程序用于构建“（包含数十亿个节点和数万亿条边的）”大规模图并进行处理，以识别“自然语言、图像和查询中的概念”。谷歌用于提醒、问答、语言翻译、视觉对象识别、对话理解等应用的产品（Sujith 2016）都利用了这个无监督机器学习平台。

### 12.2.4 强化学习

这种学习方法构成了一系列行动的奖励。问题是在每种情况下找到合适的行动以最大化奖励。与监督学习不同，训练数据不包含每种情况下的期望输出。相反，它们是通过试错过程发现的。

Richard S. Sutton是DeepMind的杰出研究科学家和阿尔伯塔大学计算科学教授，被认为是现代计算强化学习的创始人之一。强化学习依赖于马尔可夫决策过程（MDP）。MDP是一个完全可观察的随机环境中的序列决策问题，具有马尔可夫状态转移模型和相关奖励{Sutton}。动态规划方法的思想被用来构建近似解决方案，以处理大型随机状态-动作空间{Sutton}。强化学习在游戏、机器人、交通、能源、医疗保健、制造和金融等多个领域都有应用。

强化学习（RL）和深度学习（DL）是机器学习中两个强大的范式。它们被结合起来创建深度学习技术的强化学习，通常称为深度强化学习（DRL）。在经典强化学习中，重点是使用明确表示和更新环境价值函数、策略或模型的算法。

深度强化学习涉及使用深度神经网络来近似复杂函数，例如价值函数或策略，以处理高维状态空间和复杂的决策场景。DRL通常支持端到端学习，智能体直接从原始感官输入学习到动作，几乎不需要手动特征工程。DRL已经成功地玩转了复杂游戏，例如DeepMind的AlphaGo（参见本章末尾的故事）。DRL被应用于计算机视觉和机器人技术。此类模型通过自学习适应各种环境和不断变化的条件。在自然语言处理中，DRL用于对话系统、语言理解和生成。DRL用于迁移学习，其中人工神经网络模型被构建、在相关任务上进行预训练，然后针对特定应用进行微调，从而增强泛化能力。

## 12.3 深度学习

如前所述，智能与学习、推理、问题解决、感知和语言相关。科学家们开发了两种人工智能方法——符号主义和连接主义。见图12.2。在上个世纪，研究人员相信智能可以通过连接事实和规则来模拟。这种方法被称为符号人工智能。20世纪80年代的专家系统（具有![](img/91137c9ca9c22076d6a8198bb3ca97fa_414_0.png)

微处理器芯片的出现）是这一运动的顶峰。尽管符号人工智能被证明适用于解决定义明确、逻辑清晰的问题，例如下棋，但它未能处理复杂、模糊的问题，例如模式识别和语言翻译。

人工神经网络（ANN）基于连接主义设计，试图模拟人脑中的神经元及其相互连接。深度学习（DL）是人工神经网络的一个专门变体，包含具有多层的神经网络，通常称为深度神经网络。深度学习依赖于通过逐层学习输入数据的、日益有意义的表示。

深度学习的起源可以追溯到控制论（1940年代–1960年代）和连接主义（1980年代–1990年代）。人工智能的当前复兴发生在2006年，当时出现了能够处理大数据的廉价而强大的系统。例如，图形处理单元（GPU）内置了便于高度并行化线性代数运算的电路。该领域最早的一些学习算法旨在模拟神经生物学学习。因此，深度学习获得了其流行的昵称——人工神经网络（ANNs）。然而，值得注意的是，深度学习模型并非大脑模型，并且没有证据表明大脑实现了任何类似于现代深度学习模型中使用的学习机制。

深度学习是机器学习的一种特定类型，因为它涉及通过从数据中学习模式和关系来构建模型。深度学习与其他ML模型的不同之处在于其架构，即多层神经网络架构。深度学习方法在所有类别的高级机器学习中都有应用——监督学习（例如，本章涵盖的FFNN、CNN和RNN/LSTM）、半监督学习（例如，生成对抗网络或GANs）、无监督学习（例如，用于定向营销的客户细分中的聚类分析）和强化学习（游戏、机器人、自主代理等）。

本章的其余部分将致力于阐述使用Keras框架，通过深度学习架构（如前馈神经网络、卷积神经网络、循环神经网络和LSTM）进行监督学习。

## 12.4 人工神经网络

神经网络由排列成层的神经元组成，其中一层的输出作为下一层的输入（Goodfellow et al. 2016）。输入层接收外部输入，而输出层生成最终输出。它们之间的中间层，称为隐藏层，通常被训练来识别和理解对确定最终输出至关重要的中间概念。

### 12.4.1 神经元

一个神经元接受一个或多个输入，将每个输入乘以一个权重参数，将它们求和，并向总和添加一个偏置项。加权和作为输入传递给非线性激活函数，该函数对其进行转换。神经元的输出被发送到下一层的神经元（见图12.3）。

输入特征在层间顺序传播，经历反复的变换。最终产生的输出预期代表目标值。最终输出与实际目标的偏差使用损失函数计算。所有层中的权重都会进行调整以减少误差。这是通过一个从输出层开始、反向遍历网络的算法实现的（François 2019）。权重根据其对误差的贡献进行调整，应用了导数的链式法则。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_415_0.png)

人工神经元可以与生物神经元模型相比较。在生物神经元中，树突从其他神经元的轴突接收电信号（输入）。在树突和轴突之间的突触处，电信号以不同程度被调制（应用权重）。当神经元达到阈值时，它就会放电。

### 12.4.2 激活函数

确定神经网络中节点的输出涉及两个步骤。首先，系统计算分配给该节点的输入的加权和。请注意，这些权重在训练过程中通过学习过程动态调整。这一步发展了网络为不同输入分配不同重要性的能力。在第二步中，将激活函数应用于加权和。激活函数对于向模型引入非线性至关重要，使神经网络能够学习和表示数据中的复杂关系。

神经网络中常用几种激活函数，每种都有特定用途。Sigmoid函数通常产生介于0和1之间的输出分布。双曲正切函数产生介于-1和1之间的输出，有助于缓解梯度消失问题。SoftMax函数用于输出层进行多类分类，提供多个类别的概率分布。最后，修正线性单元（ReLU）函数计算效率高，通常用于隐藏层，通过输出正值的输入和负值的零来引入非线性。ReLU和Sigmoid分布如下图所示（图12.4）。

Relu (X) = maximum (0, X) 见图12.4(a)
Sigmoid (X) = 1/ (1 + e^-X) – 见图12.4(b)

![](img/91137c9ca9c22076d6a8198bb3ca97fa_416_0.png)

![](img/91137c9ca9c22076d6a8198bb3ca97fa_416_1.png)

图12.4 激活函数——ReLU和Sigmoid

### 12.4.3 网络层

深度学习神经网络由多个层组成，每层都有一组神经元。见图12.5。除输入层外的每一层都由功能如下的神经元组成。每个神经元在权重向量（W）中维护其*当前状态*，接受一个*输入向量*（X），并使用非线性*激活函数*生成一个*输出*（y）。

### 12.4.4 学习过程

深度学习的三个重要特征是（a）神经网络架构，（b）学习方法——梯度下降或其变体，以及（c）通过使用正则化技术降低模型复杂性。在神经网络中，学习涉及找到一组**模型参数**的组合，使得对于给定的训练数据样本集，**损失函数**最小化。

假设我们随机抽取数据样本批次，并计算模型参数相对于损失（输出—实际目标）的**梯度**

![](img/91137c9ca9c22076d6a8198bb3ca97fa_417_0.png)

图12.5 带有误差反向传播的前馈网络

。参数通过一个由**学习率**定义的分数，沿梯度相反的方向进行修改。这个过程在整个数据集上重复多次，以根据设定的标准收敛。有关所涉及步骤的详细描述，请参见第11章。

人工神经网络的学习过程可以总结如下：
假设，$y = W_0 + W_1X_1 + \cdots + W_kX_k$。

1.  抽取一个“小批量”训练样本和相应的目标值 $y$。
2.  将样本数据通过网络运行，获得预测值 $\hat{y}$。
3.  计算损失 $= (y - \hat{y})^2$。
4.  计算损失相对于 $W_i$ 的梯度。这是通过从最后一层开始，依次向第一层反向遍历每一层来完成的。在任何一层，梯度都是损失 $(y - \hat{y})^2$ 相对于每个权重 $W_i$ 的一组偏导数，即 $\delta(\text{损失函数})/\delta(W_i)$。
5.  将参数（$W_i$）沿梯度相反方向移动一个*步长*，以在小批量上减少损失。

$$W_i = W_i - (步长 * 梯度).$$

6.  重复步骤1—5，直到达到终止标准。标准可以是以下一个或多个：损失或不匹配在可接受的范围内；在一组迭代中损失没有显著差异；迭代次数达到设定限制；等等。

神经网络是可微张量运算的链。这使得应用**导数链式法则**来找到将当前参数和当前数据批次映射到梯度值的梯度函数成为可能（Goodfellow et al. 2016）。这构成了神经网络学习的基础。

假设一个简单的纯顺序**前馈网络**场景（Goodfellow et al. 2016）。输入特征向量‘X’依次通过隐藏层到达输出层。在学习过程中，我们需要通过最小化损失来纠正预测误差。因此，我们从输出层开始，反向依次将误差传播回隐藏层，使用每个节点、每层中的偏导数来调整权重。这被称为多层神经网络中的**反向传播**。

### 12.4.5 损失函数（代价函数）

我们在第11章讨论了损失函数（或代价函数）。损失函数是误差或网络产生的输出与模型预测的输出之间差异的函数。在训练期间，我们的目标是最小化预测误差。

预测误差 = $\frac{1}{n} \sum |y - \hat{y}|$

其中
$y$ 是观测值，
$\hat{y}$ 是模型预测值，
$n$ 是样本量。

损失函数 = f(预测误差)

众多损失函数，如绝对误差、平方误差和Huber损失，适用于回归模型。分类模型则使用交叉熵损失、对数损失、指数损失和铰链损失等损失函数。详细描述请参阅第11章。

## 12.4.6 优化技术（用于学习）

我们在第11章讨论了优化技术。优化技术有助于最小化损失函数或优化代价函数（Géron 2019）。假设以下回归方程：

$y = W_0 + W_1X_1 + \cdots + W_kX_k$

其中 $k$ 是特征数量。

优化器指定了如何使用损失的梯度来更新参数。以下是一些常用的优化器（Goodfellow 2016）：

- 梯度下降。
- 自适应学习率方法——AdaGrad、RMSProp、Adam。

梯度下降是一种优化算法，它利用目标函数的负梯度来定位最小值（Chollet 2017）。它对每个特征（输入变量）使用相同的学习率（步长）。我们在上一章详细讨论了梯度下降。AdaGrad使用梯度下降。然而，对于每个变量（$X_j$），其步长（系数 $w_j$ 的变化量）是不同的。该步长基于优化函数相对于该变量的偏导数。损失偏导数较大的参数，其学习率会被赋予更快的衰减。RMSProp（均方根传播）融合了梯度下降和AdaGrad的特性——它使用偏导数的衰减平均值来确定每个变量的步长。Adam是另一种非常流行的自适应学习率优化算法。Adam代表自适应矩估计，是对RMSProp的改进。它基于一阶和二阶矩的自适应估计使用随机梯度下降。每个参数的梯度是不同的。它通过利用梯度的移动平均来借助动量（Chollet 2017）。

## 12.4.7 正则化技术（用于平滑）

我们在第11章详细讨论了正则化技术。正则化有助于防止过拟合。专门的技术被用来避免深度神经网络的过拟合。这些技术包括惩罚大权重（系数或Wi）、在每次应用梯度下降步骤时随机丢弃一些节点，以及使用验证集，以便在验证集上的损失收敛时停止训练（Géron 2019）。

## 12.4.8 神经网络架构、训练挑战与迁移学习

神经网络架构构成了深度学习模型的基础。不同的架构适用于不同的任务（Goodfellow 2016）。卷积神经网络（CNN）在图像相关任务中表现出色，循环神经网络（RNN）处理序列数据，而Transformer则主导自然语言处理。自编码器和生成对抗网络（GAN）分别应用于无监督学习和数据生成。选择正确的架构取决于数据的性质和手头的问题。我们将在后续讨论其中一些架构。

训练神经网络面临若干挑战。梯度消失和梯度爆炸会阻碍收敛，尤其是在深层网络中。选择合适的权重初始化技术、激活函数和优化算法可以解决这些问题。过拟合是另一个挑战，促使了Dropout和权重衰减等正则化方法的出现。选择最优的学习率以及有效管理计算资源是额外的挑战。通常需要持续的实验和微调来克服这些障碍。

优化和权重初始化技术、Dropout、正则化和批量归一化是训练深度神经网络的关键组成部分。

2010年提出的Xavier初始化旨在解决使用各种激活函数（包括sigmoid和双曲正切（tanh））训练深度神经网络的挑战。其目标是保持所有层的梯度尺度大致相同。2015年提出的Kaiming初始化则专为ReLU激活函数设计。这两种方法都有助于解决与传统权重初始化方法相关的梯度消失问题。它们是提高深度神经网络收敛性和性能的重要工具，选择哪种方法通常取决于网络中使用的具体激活函数。

Dropout是一种正则化技术，在训练过程中随机忽略选定的神经元。它通过向网络添加噪声来帮助防止过拟合。L1和L2等正则化方法向损失函数添加惩罚项，以抑制过于复杂的模型。批量归一化对每一层的输入进行归一化，减少内部协变量偏移，并可能加速训练。

迁移学习利用预训练模型来提升在特定任务上的性能。在大型数据集（如ImageNet）上训练的模型可以作为特征提取器，用于标记数据有限的任务。微调允许将预训练模型适应到任务特定的细微差别。领域适应将迁移学习扩展到不同但相关的领域，以解决领域偏移的挑战。当由于数据或计算资源有限而无法从头训练深度模型时，这种方法尤其有益。

## 12.4.9 Keras与TensorFlow

Keras是一个用Python实现的深度学习API，可在TensorFlow机器学习平台上无缝运行。它旨在促进快速实验。TensorFlow是一个端到端的开源机器学习平台，起源于Google Brain团队的工作，利用Python、C++和CUDA。其首次发布于2015年，CUDA是NVIDIA为通用GPU计算设计的并行计算平台和编程模型。

TensorFlow简化了为新手和专家创建机器学习模型的过程。Keras作为高级API，构建在TensorFlow之上，并支持多种后端，包括TensorFlow和Theano。Keras起源于MIT，强调在深度学习中进行快速实验。此外，Keras提供了一个通用的应用程序库，包含各种预构建的深度学习模型。这些模型对于特征提取和预测任务非常宝贵，配备了预训练权重，提供了微调以适应特定需求的灵活性。

## 12.5 简单前馈神经网络（FFNN）

前馈神经网络是一种简单的多层神经网络架构。输入数据通过隐藏层单向移动到输出层。这些层不会向任何先前层提供反馈。节点之间的连接在任何阶段都不会形成循环。例如，参见图12.5。

### 12.5.1 FFNN——基本操作

让我们详细阐述图12.5所示的神经网络，包括与每个节点相关的权重。网络架构如图12.6所示，并描述如下。有三个输入变量——X₁、X₂和X₃。每个节点有一个额外的输入——偏置——一个类似于回归模型中截距的数值。

有两个隐藏层——隐藏层-1和隐藏层-2。每个隐藏层各有三个节点。隐藏层使用ReLU激活函数，表示为Relu (W, X)。观察权重向量w_LNF。这里L表示隐藏层，N表示节点，F表示特征。权重因特征、节点和层的不同而不同。

ReLU激活函数生成一个输出。在输出层，使用的激活函数是sigmoid。在输出层，sigmoid (W₃₁, X) 表示应用于特征向量X和相应权重向量W点积的sigmoid函数，它生成一个二元输出 {0, 1}。

![图 12.6 带有权重向量的前馈神经网络](img/91137c9ca9c22076d6a8198bb3ca97fa_422_0.png)

## 隐藏层-1，节点-1的操作

观察隐藏层-1，节点-1，它显示了 Relu(W11, X)。这里涉及的操作是

-   取特征向量 X 与对应权重向量 W11 的点积。

$$W11 \cdot X = W11_1X_1 + W11_2X_2 + W11_3X_3$$

-   加上偏置项，Bias11。
-   应用 ReLU 函数。

这些操作可以总结如下：

$$Relu ([W11_1X_1 + W11_2X_2 + W11_3X_3] + Bias11)$$

## 输出层的操作

在输出层，我们使用 sigmoid 激活函数，它生成一个二元结果 0 或 1。这些操作可以总结如下：

-   Sigmoid (W31, X)：函数描述
-   Sigmoid (W31.X + Bias3)：点积 W.X + 偏置
-   Sigmoid ([W31_1X_1 + W31_2X_2 + W31_3X_3] + Bias3)

## 12.5.2 用于钻石价格预测的 FFNN

让我们演示一个简单的多层神经网络，用于预测钻石价格。我们将使用‘diamonds’数据集。本教程中需要遵循的主要步骤如下所列：

1.  数据预处理/设置。
2.  设置神经网络架构。
3.  训练神经网络。
4.  评估模型性能。

## 1. 数据预处理/设置

我们考虑钻石的九个特征来进行价格预测。回归模型需要数值变量。其中三个特征，切割、颜色和净度是类别型变量。我们将它们重新编码为整数，分别对应变量 cuti、colori 和 clarityi。我们选择作为神经网络输入的特征是 (X1 ... X9)，

![](img/91137c9ca9c22076d6a8198bb3ca97fa_424_0.png)

图 12.7 用于钻石价格预测的神经网络

分别表示‘carati’、‘cuti’、‘colori’、‘clarityi’、‘depth’、‘table’、‘x’、‘y’、‘z’。我们将对这些特征进行标准化，因为梯度下降对尺度敏感。钻石价格 (y) 被分为二元类别 {0, 1}，存储在变量 pCat 中。这里，0 代表‘低价’，1 代表‘高价’。图 12.7 展示了一个基于上述九个输入特征的钻石价格预测（低价或高价）神经网络模型。

## 2. 设置神经网络架构

首先设置一个随机种子。这有助于在重复试验中重现结果。设置输入特征的数量——我们有九个特征。构建神经网络。编译神经网络。神经网络架构摘要如表 12.1 所示。摘要显示需要 46 个参数。这意味着网络需要 46 个变量来存储权重和偏置项。

神经网络架构中的层如下所列：

-   添加一个带有 ReLU 激活函数的全连接层。
-   添加一个带有 ReLU 激活函数的全连接层。
-   在最后一层添加一个带有 sigmoid 激活函数的全连接层，以方便进行二元分类。

## 表 12.1 神经网络架构摘要

| 层 | 每层节点数 | 输入/节点 | 偏置/节点 | 参数描述 | 参数数量 | 输出/节点 |
|---|---|---|---|---|---|---|
| 隐藏层-1 | 3 | 9 | 1 | 3 x (9+1) | 30 | 3 |
| 隐藏层-2 | 3 | 3 | 1 | 3 x (3+1) | 12 | 3 |
| 输出层 | 1 | 3 | 1 | 1 x (3+1) | 4 | 1 |
| 总计 | | | | | 46 | |

## 3. 训练神经网络

-   训练神经网络。
-   总结准确率的训练历史（绘图）。
-   总结损失值的训练历史（绘图）。

## 4. 评估模型性能

-   在整个数据集上预测类别。
-   打印混淆矩阵。
-   打印分类报告。

## 教程 12.5 用于钻石价格类别预测的神经网络

开发一个用于预测钻石价格的多层前馈神经网络。数据集 diamonds 在第 1 章中描述。
让我们考虑钻石的九个特征来进行价格预测。回归模型需要数值输入变量。其中三个特征，切割、颜色和净度是类别型变量。我们将它们重新编码为整数，分别对应变量 cuti、colori 和 clarityi。我们选择作为神经网络输入的特征是 (X1 .. X9)，分别表示 'carati'、'cuti'、'colori'、'clarityi'、'depth'、'table'、'x'、'y'、'z'。我们将对这些特征进行标准化，因为梯度下降对尺度敏感。
钻石价格 (y) 被分为二元类别 {0, 1}，存储在变量 pCat 中。这里，0 代表 '低价'，1 代表 '高价'。

## 教程 12.5.1 钻石价格 - 数据预处理 / 设置

```python
import seaborn as sb
import numpy as np
from sklearn.preprocessing import StandardScaler
from sklearn.model_selection import train_test_split
```

从 seaborn 库读取钻石数据集

```python
d = sb.load_dataset('diamonds')
d = d.dropna() # 删除包含空值的行
```

## 12.5 简单前馈神经网络 (FFNN)

将类别型输入特征重新编码为整数

```python
d['cuti'] = d.cut.astype("category").cat.codes
d['colori'] = d.color.astype("category").cat.codes
d['clarityi'] = d.clarity.astype("category").cat.codes
```

选择输入特征

```python
X = d[['carat', 'cuti', 'colori', 'clarityi',
       'depth','table', 'x', 'y', 'z']]
```

标准化特征

```python
Xz = StandardScaler().fit_transform(X)
X.columns
```

```python
d['pCat'] = np.zeros(d.shape[0])
for i in d.index:
    if    d.loc[i, 'price'] < 2000: d.loc[i, 'pCat'] = 0
    else: d.loc[i, 'pCat'] = 1
```

设置目标数据 - y，作为二元类别变量 (pCat = 0,1)

```python
y = d.pCat      # 目标向量
y[y==0].count() # 标签-0: 24203
y[y==1].count() # 标签-1: 29737
```

测试-训练集划分；80% 训练，20% 测试

```python
X_train, X_test, y_train, y_test = train_test_split(
    Xz, y, train_size= 0.8, random_state=1)
```

## 教程 12.5.2 钻石价格 - 设置神经网络架构

查看图 12-7：用于钻石价格预测的神经网络

加载库

```python
from keras import models
from keras import layers
```

随机种子 - 有助于在重复试验中重现结果

```python
np.random.seed(0)
```

设置输入特征的数量

```python
input_features_count = 9
```

Sequential 类：将线性层堆栈组合成一个 tf.keras.Model。

```python
ann = models.Sequential()
```

添加一个带有 ReLU 激活函数的全连接层。全连接或 'Dense' 层意味着，该层的每个输入都连接到该层的每个节点。

在第一个隐藏层中，我们必须指定输入特征维度

```python
ann.add(layers.Dense(units=3, activation="relu", input_shape=(
    input_features_count,)))
```

添加另一个带有 ReLU 激活函数的全连接层

```python
ann.add(layers.Dense(units=3, activation="relu"))
```

在最后一层添加带有 sigmoid 激活函数的全连接层，以方便进行二元分类

```python
ann.add(layers.Dense(units=1, activation="sigmoid"))
```

编译神经网络
使用均方根误差传播，准确率作为性能指标；以及二元交叉熵（二元分类器）。

```python
ann.compile(loss="binary_crossentropy",
            optimizer="rmsprop",
            metrics=["accuracy"])
```

```python
ann.summary()
```

```
Layer (type)   OutputShape Parameters 备注 - 权重
dense_1 (Dense) (None, 3)    30         3 节点 x (9 个输入 + 1 个偏置项)
dense_2 (Dense) (None, 3)    12         3 节点 x (3 个输入 + 1 个偏置项)
dense_3 (Dense) (None, 1)    4          1 节点 x (3 个输入 + 1 个偏置项)
Total params: 46
```

详见表 12-1

## 教程 12.5.3 钻石价格 - 训练神经网络

训练神经网络

```python
history = ann.fit(X_train, # 特征
                  y_train,       # 目标向量
                  epochs=5,      # 迭代次数
                  verbose=2,     # 描述迭代过程
                  batch_size=100, # 每批观测值数量
                  validation_data=(X_test, y_test)) # 测试数据
```

```
Epoch 1/5 - 2s - loss:0.431 - acc:0.852 - val_loss:0.307 - val_acc: 0.947
Epoch 2/5 - 1s - loss:0.266 - acc:0.954 - val_loss:0.220 - val_acc: 0.962
Epoch 3/5 - 1s - loss:0.198 - acc:0.964 - val_loss:0.169 - val_acc: 0.967
Epoch 4/5 - 1s - loss:0.156 - acc:0.968 - val_loss:0.138 - val_acc: 0.968
Epoch 5/5 - 1s - loss:0.129 - acc:0.968 - val_loss:0.117 - val_acc: 0.970
```

让我们熟悉一下 history 变量

```python
print(history.history.keys())
# dict_keys(['loss', 'accuracy', 'val_loss', 'val_accuracy'])
```

绘制准确率随迭代次数变化的训练历史摘要

```python
import matplotlib.pyplot as plt
plt.title('model accuracy', fontsize=16)
plt.plot(history.history['accuracy'])
plt.plot(history.history['val_accuracy'])
plt.ylabel('accuracy', fontsize=16)
```

plt.yticks(np.arange(0.85, 1, 0.05), fontsize=16)
plt.xlabel('epoch', fontsize=16)
plt.xticks(np.arange(0, 6), fontsize=16)
plt.legend(['train', 'test'], loc='best', fontsize=16)
plt.show()

## 参见图 12-8 (a)：ANN 迭代性能——准确率与损失

绘制训练历史摘要，展示损失随迭代次数的变化

```python
import matplotlib.pyplot as plt
plt.title('train/test performance convergence', fontsize=16)
plt.plot(history.history['loss'])
plt.plot(history.history['val_loss'])
plt.ylabel('loss', fontsize=16)
plt.yticks(np.arange(0.05, 0.61, 0.1), fontsize=16)
plt.xlabel('epoch', fontsize=16)
plt.xticks(np.arange(0, 6), fontsize=16)
plt.legend(['train', 'test'], loc='best', fontsize=16)
plt.show()
```

参见图 12-8 (b)：ANN 迭代性能——准确率与损失

## 教程 12.5.4 钻石价格——评估模型性能

```python
from sklearn.metrics import confusion_matrix, classification_report
```

显示混淆矩阵

```python
y_pred = ann.predict(Xz)
print('Confusion Matrix')
print(confusion_matrix(y, np.round(y_pred,0)))
```

混淆矩阵
[[23510   693]
 [  945 28792]]

显示分类报告

```python
print('Classification Report')
category_labels = ['low-price', 'high-price']
print(classification_report(y, np.round(y_pred,0),
                            target_names = category_labels))
```

分类报告

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| low-price | 0.96 | 0.97 | 0.97 | 24203 |
| high-price | 0.98 | 0.97 | 0.97 | 29737 |
| avg / total | 0.97 | 0.97 | 0.97 | 53940 |

![](img/91137c9ca9c22076d6a8198bb3ca97fa_429_0.png)

图 12.8 ANN 迭代性能——准确率与损失

## 12.6 卷积神经网络 (CNN)

CNN 是一种适用于图像处理的前馈神经网络的特殊形式。CNN 由以下部分组成：特征提取和分类。图 12.9 展示了一个用于图像检测的简单 CNN 架构，该架构在教程 12.2 中进行了演示。著名的 CNN 架构包括 LeNet-5、AlexNet、VGGNet、GoogLeNet (Inception)、ResNet 和 DenseNet。

LeNet-5（1998年）由七层组成，包括三个卷积层和两个全连接层。这些层按顺序排列：C1（卷积层）、S2（子采样或池化层）、C3（卷积层）、S4（子采样或池化层）、C5（卷积层）、F6（全连接层）和输出层。卷积层使用 Sigmoid 激活函数。输出层使用 SoftMax 函数。

AlexNet（2012年）由八层组成，包括五个卷积层和三个全连接层。它是最早利用大量参数的深度神经网络之一，这对其成功做出了贡献。在每个卷积层和全连接层之后使用修正线性单元（ReLU）激活函数。ReLU 有助于解决梯度消失问题，并加速了深度神经网络的训练。

VGGNet 使用小的 $3 \times 3$ 卷积滤波器，并在整个架构中堆叠了多层。GoogLeNet 的特点是其深而宽的架构，多个 inception 模块相互堆叠。ResNet 的关键特征是残差块，它允许梯度在训练过程中更容易地流动，从而能够训练极深的网络。

![](img/91137c9ca9c22076d6a8198bb3ca97fa_429_1.png)

图 12.9 CNN 架构

## 卷积——基本概念

特征检测是图像处理中的一项具有挑战性的任务。特征有多种类型——边缘、角点、脊线和斑点/区域。小的连续区域通常描述这些特征。边缘等特征的识别不依赖于它们在边缘内的位置。卷积利用了这些概念。

卷积是将一个滤波器（F）迭代地应用于图像（I）的整个像素上。从数学上讲，卷积是一个积分，它表示一个函数“F”（滤波器）在另一个函数“I”（图像）上移动时的重叠量（Leskovec 等人，2020）。滤波器扫描图像类似于光栅扫描。滤波器可以以一个或多个像素的步长移动，从左到右（跨列）和从上到下（跨行）。这些步长称为步幅。

滤波器（F）携带一组使用反向传播算法学习的权重。滤波器可以被视为存储了一个单一模式。当我们将此滤波器在相应的输入上进行卷积时，我们发现滤波器与输入中不同位置之间的相似程度。这个原理可以用于边缘检测。

在 CNN 中，多个携带不同模式的滤波器应用于整个图像。初始卷积层有助于检测简单的特征，如边缘的片段。后续层有助于逐步组装复杂的结构，例如腿或眼睛。

### 12.6.1 卷积

让我们考虑表 12.2 中所示的示例。输入图像 $6 \times 6$ 如表 12.2a 所示；滤波器（或内核）向量 F [1, 0, 0, −1] 如表 12.2b 所示，卷积输出如表 12.2c 所示。表 12.2d 显示了三个卷积运算的示例。

让我们考虑对图像片段 B [0, 1, 0, 1] 的卷积运算。它被计算为这些向量 B（图像片段）和 F（卷积滤波器）的点积。这在表 12.2d 中显示如下：

$$Q = B.F,$$

其中 Q 是 B 和 F 的卷积结果
B = [0,1,0,1]
F = [1, 0, 0, −1]
Q = B.F = [0,1,0,1]. [1, 0, 0, −1] = 0 × 1 + 1 × 0 + 0 × 0 + 1 × (−1) = −1.

参见表 12.2a。考虑一个尺寸为 6 × 6 的图像“A”。假设一个尺寸为 (2 × 2) 的窗口“F”水平滑动穿过图像。它从左到右移动过第一行，并对每一后续行继续此过程。这将产生输出 P，它有 5 × 5 = 25 个窗口。参见表 12.2c。
A (6 × 6) − > P (5 × 5)。

因此，对 6 × 6 输入的卷积运算产生 5 × 5 的输出。
注意，在实践中，全部 25 个卷积可以并行完成。
在上面的讨论中，我们假设我们以一步的步幅滑动窗口。然而，在实践中，步幅（s）可以是不同的数字。如果步幅 = 1，6 × 6 的图像将卷积成 5 × 5。

如果步幅是 2，6 × 6 的图像将卷积成 3 × 3。参见表 12.3。
在这种情况下，滤波器每次移动 2 个像素，从左到右和从上到下。2 × 2 的滤波器移动九次以覆盖 6 × 6 的图像。滤波器位置由颜色表示——依次为紫色、绿蓝色、蓝色、绿色、黄色、浅橙色、深橙色、红色，最后是阴影白色。这导致将 6 × 6 输入映射到 3 × 3 输出，如下所示：
A (6 × 6)stride=2 − > P (3 × 3)。

表 12.3 将 2 × 2 滤波器应用于 6 × 6 图像，步幅 2

![](img/91137c9ca9c22076d6a8198bb3ca97fa_431_1.png)

正如我们所看到的，对于尺寸为 (6 × 6) 的输入图像 A，输出是 P(5 × 5)。为了在卷积过程中保持图像尺寸（m）恒定，我们可以添加额外的零列和零行。这称为**零填充**。对于填充大小 p，我们在顶部和底部各添加“p”行，在左侧和右侧各添加“p”列。

让我们总结一下我们的讨论。

假设输入图像尺寸为 m × m 像素，输出为 n × n，滤波器尺寸为 (f × f)，步幅为 s，填充为 p。输出尺寸“n”可以用以下公式表示：

n = (m − f + 2p)/s + 1 (12.1)

假设我们使用 k 个滤波器（并且我们约束所有滤波器具有相同的尺寸、步幅和填充）。那么输出包含 k 个激活图。输出层将是。

n × n × k，其中 n 的公式由公式 (12.1) 给出

在上面的讨论中，我们假设输入图像的像素值为 {0, 1}，即黑/白。图像像素的常见格式是一组三个值，代表颜色通道 R、G、B，R、G 或 B 的值在 0 ... 255 之间变化。考虑 (RGB)，一个 2 × 2 的滤波器将具有维度 2 × 2 × 3。输入图像和输出都将包含一个额外的维度——输入 (6 × 6 × 3) 和输出 (5 × 5 × 3)。考虑 RGB，输出层将是

n × n × k × 3

### 12.6.2 特征提取

特征提取部分由大量卷积层组成，后面跟着池化层。下面给出一个简单的例子：

- 输入层馈送特征矩阵，例如，由 [32 × 32] 像素矩阵表示的手写图像。
- 在卷积层中，一组滤波器（例如，3 × 3 像素窗口；f = 3）以大小为 1 的步幅（s = 1）滑动穿过输入特征矩阵；对窗口进行卷积并使用非线性函数（ReLU）进行变换。我们应用多个滤波器并同时进行多次卷积（可能并行），从中识别出重要的滤波器并在训练过程中赋予适当的权重。
- 在最大池化层中，卷积后的数据被分成小段（例如，2 × 2 像素窗口），并选择该段中的最大值作为该段的表示。

## 12.6.3 分类

该层接收提取的特征，并将其展平为更少的维度。然后，它使用全连接神经网络进行分类（例如，使用SoftMax多分类激活函数）。输出将是类别标签。

## 教程 12.2 CIFAR-10 图像特征提取与分类

CIFAR-10数据集包含60,000张32×32的彩色图像，分为10个类别，每个类别有6,000张图像。其中有50,000张训练图像和10,000张测试图像。图像类别为飞机、汽车、鸟、猫、鹿、狗、青蛙、马、船和卡车（参考：https://www.cs.toronto.edu/~kriz/cifar.html）。开发一个卷积神经网络来提取特征并对图像进行分类。注意：图12.9展示了用于CIFAR-10图像特征提取和分类的CNN架构。

## 教程 12.6 CIFAR-10 图像特征提取与分类

### 教程 12.6.1 数据设置

以下代码在google colab上运行。

```
from tensorflow.keras import datasets, layers, models, losses
import matplotlib.pyplot as plt
```

下载并准备CIFAR10数据集。该数据集包含10个类别的60,000张彩色图像。数据加载可能需要时间。

```
(X_train, y_train), (X_test, y_test) = datasets.cifar10.load_data()
Image shape X(32, 32, 3): (image_height, image_width, color_channels). Color_channels have 3 components (R,G,B), each with a value 0..255
```

熟悉数据

```
X_train[0].shape  # (32, 32, 3)   one image
X_train[0][0][0]  # [59, 62, 63]  (R,G,B) values of one pixel of the first image

y_train[0].shape  # (1,)
y_train[0][0]     # (6) the target label of one object
# target labels are 0..9; corresponding names are given below
target_labels = ['airplane', 'automobile', 'bird', 'cat', 'deer',
                 'dog', 'frog', 'horse', 'ship', 'truck']
```

将像素值归一化到0和1之间

```
X_train, X_test = X_train / 255.0, X_test / 255.0
```

显示12张样本图像 # 参见图12-10

```
plt.figure(figsize=(12,12))
for i in range(12):
    plt.subplot(6,6,i+1)
    plt.xticks([])
    plt.yticks([])
    plt.grid(False)
    plt.imshow(X_train[i])
    plt.xlabel(target_labels[y_train[i][0]])
plt.show()
```

参见图12-10 样本图像

### 教程 12.6.2 构建CNN模型 – 特征提取

通常，CNN是一个使用线性层堆栈构建的序列模型

```
model = models.Sequential()
```

卷积：添加32个滤波器，核大小 = (f,f) = (3,3)
选择激活函数relu。输入图像为32x32像素。每个像素有3个数据点来表示RGB颜色。因此输入大小为32x32x3

```
model.add(layers.Conv2D(32, (3, 3), activation='relu',
    input_shape=(32, 32, 3)))
```

计算卷积后的图像大小

```
m = 32 (input image is 32x32)
f = 3 (3x3 filter)
p = 0 (no padding)
s = 1 (stride by 1 pixel)
output shape is n.n
n = (m - f + 2p)/s + 1 = (32 - 3 + 2x0)/1 + 1 = 30 (equation 12.1)
Output image from one filter after convolution (n, n) = (30, 30)
```

计算卷积层中的参数数量

滤波器大小 = (3x3)
包含颜色通道（R,G,B）的滤波器大小 = = 3 x (3x3)
偏置 = 1
每个滤波器的参数 = 3 x (3x3) + 1 = 27 + 1 =28
滤波器数量（当前层） = 32
总参数数量 = 28 x 32 = 896

最大池化，池化大小 = (w,w) = (2,2)；填充 = 0；步幅 = 1
model.add(layers.MaxPooling2D((2, 2)))
最大池化后的输出图像 (n/w, n/w) = (30/2, 30/2) = (15, 15)。
最大池化没有任何参数，因为它是一个简单的算术运算

卷积：添加64个滤波器，核大小 = (f,f) = (3,3)
model.add(layers.Conv2D(64, (3, 3), activation='relu'))
计算卷积后的图像大小
m = 15 (输入图像是15x15，来自上一个最大池化层)
f = 3 (3x3滤波器)
p = 0 (无填充)
s = 1 (步幅为1像素)
输出形状为nxn
n = (m - f + 2p)/s + 1 = (15 - 3 + 2x0)/1 + 1 = 13 (公式 12.1)
一个滤波器卷积后的输出图像 (n, n) = (13, 13)
滤波器数量 = 64
总参数数量 = (13, 13) x 64 = 18496

计算卷积层中的参数数量
上一层的滤波器数量 = 32
滤波器大小 = (3x3)
偏置 = 1
每个滤波器的参数 = 32 x (3x3) + 1 = 288 + 1 =289
滤波器数量（当前层） = 64
总参数数量 = 289 x 64 = 18496

最大池化，池化大小 = (w,w) = (2,2)；填充 = 0；步幅 = 1
model.add(layers.MaxPooling2D((2, 2)))
最大池化后的输出图像 (n/w, n/w) = (13/2, 13/2) = (6, 6)
最大池化没有任何参数，因为它是一个简单的算术运算

卷积：添加64个滤波器，核大小 = (f,f) = (3,3)
model.add(layers.Conv2D(128, (3, 3), activation='relu'))
计算卷积后的图像大小
m = 6 (输入图像是15x15，来自上一个最大池化层)
f = 3 (3x3滤波器)
p = 0 (无填充)
s = 1 (步幅为1像素)
输出形状为nxn
n = (m - f + 2p)/s + 1 = (6 - 3 + 2x0)/1 + 1 = 4 (公式 12.1)
一个滤波器卷积后的输出图像 (n, n) = (4, 4)
滤波器数量 = 128

## 12.6 卷积神经网络 (CNN)

计算卷积层中的参数数量
上一层的滤波器数量 = 64
滤波器大小 = (3x3)
偏置 = 1
每个滤波器的参数 = 64 x (3x3) + 1 = 576 + 1 = 577
滤波器数量（当前层） = 128
总参数数量 = 577 x 128 = 73856

将3D数组展平为1D

```
model.add(layers.Flatten())
```

上一个卷积层的输出 = (4, 4, 128)
展平后的输出 = 4 x 4 x 128 = 2048
展平只是重塑数组。因此，没有参数

你可以在每个卷积层之后使用dropout，这是一种防止过拟合的技术。在训练期间，随机选择的神经元会被忽略。要忽略的节点百分比被指定为一个参数。
随机丢弃20%的节点。

```
model.add(layers.Dropout(0.2))
```

### 教程 12.6.3 构建CNN模型 - 分类

添加全连接层

```
model.add(layers.Dense(128, activation='relu'))
```

全连接层的输出 = 128
上一个展平层的输出 = 2048
偏置 = 1
全连接层：全连接层中的每个节点将接收2048个输入 + 1个偏置
因此，全连接层中每个节点的参数 = 2048 +1
全连接层中的节点数量 = 128
总参数数量 = (2048+1) * 128 = 262272

图像有10个标签。因此我们将使用一个具有10个输出的最终全连接层

```
model.add(layers.Dense(10))
```

当前全连接层的输出 = 10
上一个全连接层的输出 = 128
偏置 = 1
全连接：10个节点中的每一个将接收128个输入 + 1个偏置
因此，全连接层中每个节点的参数 = 128 +1
总参数数量 = (128+1) * 10 = 1290

```
model.summary()
```

| 层 (类型) | 输出形状 | 参数数量 |
|---|---|---|
| conv2d (Conv2D) | (None, 30, 30, 32) | 896 |
| max_pooling2d (MaxPooling2D) | (None, 15, 15, 32) | 0 |
| conv2d_1 (Conv2D) | (None, 13, 13, 64) | 18496 |
| max_pooling2d_1 (MaxPooling2D) | (None, 6, 6, 64) | 0 |
| conv2d_2 (Conv2D) | (None, 4, 4, 128) | 73856 |
| flatten (Flatten) | (None, 2048) | 0 |
| dense (Dense) | (None, 128) | 262272 |
| dense_1 (Dense) | (None, 10) | 1290 |
| 总参数: | | 356,810 |
| 可训练参数: | | 356,810 |
| 不可训练参数: | | 0 |

### 教程 12.6.4 编译并运行模型

编译CNN模型。使用优化器：adam；分类损失函数：交叉熵

```
model.compile(optimizer='adam',
              loss=losses.SparseCategoricalCrossentropy(from_logits=True),
              metrics=['acc'])
```

运行CNN模型5个周期

```
run_history = model.fit(X_train, y_train, epochs=5,
                       validation_data=(X_test, y_test))
```

保存CNN模型以备将来使用

```
model.save('Cifar10_CNN_Model_version01')
```

加载保存的CNN模型

```
from keras.models import load_model
saved_model=load_model('Cifar10_CNN_Model_version01')
```

### 教程 12.6.5 绘制训练-测试收敛历史

```
plt.plot(run_history.history['acc'],
         label='model accuracy on training dataset',linestyle='--')
plt.plot(run_history.history['val_acc'],
         label = 'model acuracy on test dataset',linestyle='-.')
plt.xlabel('Epoch',fontsize=14)
plt.ylabel('Accuracy',fontsize=14)
plt.ylim([0.5, 1])
plt.legend(fontsize=14)
```

参见图12-11：训练-测试收敛

## 12.7 循环神经网络（RNN）与LSTM

循环神经网络（RNN）是一种反馈神经网络，与CNN不同。RNN也被称为自联想网络。RNN旨在识别序列，例如由单词序列组成的自然语言句子，或由一系列股票价格组成的公司股市行情。

LSTM模型是RNN的一种改进，用于学习长距离关联。LSTM可以将选定的信息保存到记忆中，通过清除信息来遗忘信息，并专注于与上下文相关的记忆。

### 12.7.1 RNN

RNN常用于自然语言处理（Leskovec et al. 2020）。考虑一个英语句子。在处理句子的初始单词集（“前缀”）后，我们可以预测句子中的下一个单词。下一个单词可以从一组单词中抽取，每个单词都有相关的概率。

RNN是一种特殊类型的神经网络。图12.12描绘了RNN架构。它有三种类型的层：输入层x（例如，句子中的一组单词）、隐藏层h和输出层o。时间实例由上标（t）表示。U、V和W是权重向量，隐藏层包含一个激活函数（例如，sigmoid）。

RNN以一组单词作为输入。假设一个固定长度的n个单词序列x₁, x₂,..., xₙ作为RNN的输入。每个输入单词通常进行独热编码（OHE），作为一个大小等于我们词典中单词数量的向量。输出也是一个单词序列o₁, o₂,... oₙ。每个输出oᵢ是一个带有分配概率的单词向量，我们从中预测句子中的下一个单词。在每个步骤t，我们有一个记忆向量h<sub>t</sub>，它在隐藏层中生成，基于它已经观察到的单词序列和时间t的输入x<sub>t</sub>。记忆向量可以表示为

$$h_t = f(Wh_{t-1} + UX_t + b_h)$$

其中

- $f$可以是输出（0 ... 1）的sigmoid函数或输出{-1 ... +1}的tanh函数，
- $W$和$U$是权重矩阵，
- $h_{t-1}$是当前隐藏状态，
- $X_t$是输入，
- $b_h$是偏置向量。

类似地，时间t的输出是

$$o_t = g(Vh_t + b_0)$$

其中

- $g$可以是SoftMax函数，用于生成概率和为1的向量，
- $V$是权重矩阵，
- $h_t$是新的隐藏状态，
- $b_o$是偏置向量。

一般神经网络和RNN之间的主要区别可以总结如下：

- 每个点的输出取决于直到该点的整个句子前缀。因此，网络需要在内存中保留前缀单词。
- 语言遵循给定的语法，并且在句子的单词之间不会改变。因此，模型参数（权重——U、V、W）在节点之间是相同的。

### 12.7.2 长短期记忆（LSTM）

LSTM是RNN的一种演进，能够学习和记忆序列中的依赖关系，并将其用于预测（Leskovec et al. 2020）。这对于语言翻译和语音识别等应用非常有用。例如，考虑谷歌的预测搜索功能来预测用户的搜索查询。如果有人输入“what is pop ...”，它可能以“corn”（what is popcorn）或“music”（what is pop music）结尾。LSTM应用在此类上下文中非常有益。

LSTM模型被组织成一个链式结构，包含三个门——遗忘门、输入门和输出门。典型的LSTM网络包含称为单元的记忆块。在每个时间实例t，将计算两个状态并传输到下一个单元——对应于工作记忆的隐藏状态（h_t）和对应于长期记忆内容的单元状态（c_t）。Sigmoid门添加（新）数据或移除（旧）数据。这些概念在图12.13 LSTM架构的帮助下描述如下。

#### 当前状态和输入

| 当前单元状态 | $c_{t-1}$ {当前长期记忆} |
| :--- | :--- |
| 当前隐藏状态 | $h_{t-1}$ {当前工作记忆} |
| 输入 | $x_t$ |
| 遗忘门、输入门和输出门的权重矩阵 | $W$ {$W_f$, $W_i$, $W_o$} |
| 遗忘门、输入门和输出门的偏置 | $b$ {$b_f$, $b_i$, $b_o$} |

#### 遗忘门

遗忘门确定要从长期记忆中丢弃的数据。注意，sigmoid函数σ生成输出（0 ... 1）。

$$f_t = \sigma(W_f h_{t-1}, W_f X_t + b_f)$$

#### 输入门

输入门确定对长期记忆的更新。sigmoid函数σ生成输出（0 ... 1）

$$i_t = \sigma(W_i h_{t-1}, U_i X_t + b_i)$$

#### 单元状态（C_t）

单元状态（c_t）对应于网络的长期记忆内容。长期记忆基于输入门i_t和遗忘门f_t进行更新，如下所示：

$$c_t = c_{t-1}.f_t + h_t.i_t)$$

#### 输出门

输出门从当前单元状态（h_{t-1}）中提取有意义的数据。

$$o_t = \sigma(W_0 h_{t-1} + U_0 X_t + b_0)$$

然后更新工作记忆：

$$h_t = \tanh(c_t.o_t)$$

注意，tanh函数生成范围在{-1 ... +1}的输出。

### 12.7.3 用于电力需求预测的LSTM

数据集“PowerConsumption_2013_19.csv”包含印度某邦从2013年到2019年的州电力委员会数据。特征包括每日电力需求、短缺、消耗、负荷、OD/UD和日期。从GitHub下载文件——（Sundararajan 2023）。开发一个LSTM来预测电力需求。

## 教程 12.7 用于电力需求预测的LSTM

### 教程 12.7.1 导入库

```python
import numpy as np
import matplotlib.pyplot as plt
import pandas as pd
import math

from keras.models import Sequential
from keras.layers import Dense
from keras.layers import LSTM
from sklearn.preprocessing import MinMaxScaler
from sklearn.metrics import mean_squared_error
```

### 教程 12.7.2 数据设置

数据集包括每日电力需求、短缺、消耗、负荷。下载数据（参考：{{Sundararajan, 2023}}）并在以下指令中提供路径

```python
d = pd.read_csv(r'PowerConsumption_2013_19.csv')
d.columns
['Max_Demand_Day_MW', 'Shortage_During_Max_Demand_MW','Energy_Met_MU',
'Draw_Schedule_MU', 'OD_UD_MU', 'Max_OD_MU', 'Year', 'Month', 'Date']
```

将“Draw_Schedule_MU”转换为浮点格式

```python
d = d.Draw_Schedule_MU.astype('float32')
```

删除具有空值的行（如果有）

```python
d.dropna(inplace=True)
```

将值数组转换为Numpy中的2D数组 - 'ElectricPowerLoad'

```python
def create_ElectricPowerLoad(ElectricPowerLoad, look_back=1):
    dataX, dataY = [], []
    for i in range(len(ElectricPowerLoad)-look_back-1):
        a = ElectricPowerLoad[i:(i+look_back), 0]
        dataX.append(a)
        dataY.append(ElectricPowerLoad[i + look_back, 0])
    return np.array(dataX), np.array(dataY)
```

标准化ElectricPowerLoad

```python
scaler = MinMaxScaler(feature_range=(0, 1))
```

将数组重塑为1维

```python
d=np.array(d).reshape(-1,1)
```

如果我们给出-1作为参数，例如reshape (-1,1)，numpy将隐式计算行数

```python
ElectricPowerLoad = scaler.fit_transform(d)
len(d) # 2161
```

随机种子有助于在重复试验中获得可重现的结果

```python
np.random.seed(0)
```

分割为训练集和测试集

```python
TrainSize = int(len(ElectricPowerLoad) * 0.67)
TestSize = len(ElectricPowerLoad) - TrainSize
TrainSplit, TestSplit = ElectricPowerLoad[0:TrainSize,:], ElectricPowerLoad[TrainSize:len(ElectricPowerLoad),:]
```

重塑为X=t和Y=t+1

```python
look_back = 1 # 参见表12-4
X_Train, Y_Train = create_ElectricPowerLoad(TrainSplit, look_back)
X_Test, Y_Test = create_ElectricPowerLoad(TestSplit, look_back)
X_Train.shape # (1445, 1)
```

将输入重塑为LSTM所需的格式：从[样本，特征]到[样本，时间步，特征]。从(1445, 1)到(1445, 1, 1)

```python
X_Train = np.reshape(X_Train, (X_Train.shape[0], 1, X_Train.shape[1]))
X_Test.shape # 从(712, 1)重塑为(712, 1, 1)
X_Test = np.reshape(X_Test, (X_Test.shape[0], 1, X_Test.shape[1]))
```

### 教程 12.7.3 配置和编译LSTM网络

```python
model = Sequential()
```

IDE可能会抛出关于GPU使用的错误。但是，我们不需要GPU来执行本教程，因为数据量很小。

添加具有1个输入和4个LSTM块的LSTM层

```python
model.add(LSTM(4, input_shape=(1, look_back)))
```

我们需要1个输出

```python
model.add(Dense(1))
```

LSTM的默认激活函数是sigmoid；损失函数是MSE；优化器是adam。网络训练100个epoch；使用批量大小为1

```python
model.compile(loss='mean_squared_error', optimizer='adam')
model.fit(X_Train, Y_Train, epochs=100, batch_size=1, verbose=2)
```

### 教程 12.7.4 预测电力需求

进行预测 - 使用训练数据

```python
TrgPredictions = model.predict(X_Train)
# [[0.2129], [0.2405], [0.2401], ..., [0.5037], [0.5392], [0.4887]]
```

## 12.7 循环神经网络（RNN）与LSTM

反归一化或获取原始尺度的预测值

```
TrgPredictions = scaler.inverse_transform(TrgPredictions)
# [[ 61.91], [70.05], [69.95], ..., [147.79], [158.29], [143.38]]
```

训练集Y值：反归一化或获取原始尺度的值

```
Y_Train = scaler.inverse_transform([Y_Train])
```

进行预测 - 使用测试数据

```
TestPredictions = model.predict(X_Test)
```

测试集X值 - 反归一化或获取原始尺度的预测值

```
TestPredictions = scaler.inverse_transform(TestPredictions)
```

测试集Y值 - 反归一化或获取原始尺度的值

```
Y_Test = scaler.inverse_transform([Y_Test])
```

分别计算训练集和测试集的RMSE误差

计算训练集的RMSE误差

```
TrainScore = math.sqrt(mean_squared_error(Y_Train[0],
TrgPredictions[:,0]))
print('Train Score: %.2f RMSE' % (TrainScore)) # Train Score: 10.61 RMSE
```

计算测试集的RMSE误差

```
TestScore = math.sqrt(mean_squared_error(Y_Test[0],
TestPredictions[:,0]))
print('Test Score: %.2f RMSE' % (TestScore)) # Test Score: 11.54 RMSE
```

## 教程 12.7.5 电力需求绘图

调整训练集预测值以用于绘图

```
TrainingPredForPlot = np.zeros(ElectricPowerLoad.shape)
TrainingPredForPlot[look_back:len(TrgPredictions)+look_back, :] =
TrgPredictions
TestPredForPlot = np.zeros(ElectricPowerLoad.shape)
TestPredForPlot[len(TrgPredictions)+(look_back*2)+1:len(ElectricPowerLoad
)-1, :] = TestPredictions
```

绘制基线与预测值

```
leg = ['entire data',' training predictions','test predictions']
plt.title('Electrical Load Schedule 2013-2018')
plt.plot(scaler.inverse_transform(ElectricPowerLoad),
linestyle='dotted',color='black')
plt.plot(TrainingPredForPlot,linestyle='dashdot',color='blue')
plt.plot(TestPredForPlot,linestyle='dashed',color='green')
plt.xlabel('Time Step in Days')
plt.ylabel('Million Units')
plt.legend(leg)
plt.show()
```

参见图12-14 LSTM用于电力需求预测

430

12 人工智能与深度神经网络

表12.4 从序列（$X_0 \dots X_t$）预测下一个值（$Y_{t+1}$）

| 行号 | X_Train (t时刻的值) | Y_Train (t+1时刻的值) |
|---|---|---|
| 0 | **0.2207** | **0.2464** |
| 1 | **0.2464** | **0.2461** |
| 2 | **0.2461** | ... |
| ... | | **0.5297** |
| 1442 | **0.5297** | **0.5795** |
| 1443 | **0.5795** | **0.5101** |
| 1444 | **0.5101** | **0.5304** |

图12.14 用于电力需求预测的LSTM

![](img/91137c9ca9c22076d6a8198bb3ca97fa_445_0.png)

# 数据分析实践

> “围棋”是一项有3000年历史的中国策略游戏。两名玩家轮流将黑白棋子放置在棋盘上。目标是包围并吃掉对手的棋子，或战略性地围出领地。当所有可能的着法都下完后，棋盘上的棋子和空点会被计算。数量最多者获胜（brainpool.ai 2021）。围棋大约有10条简单规则。然而，这却产生了$10^{170}$种可能的棋盘布局！

> AlphaGo是由谷歌子公司DeepMind Technologies开发的计算机程序。AlphaGo的研究工作始于2014年。它在2015年击败了当时的欧洲冠军。在击败多位世界冠军的多场比赛后，于2017年退役。AlphaGo使用树搜索来评估局面，并使用深度神经网络来选择着法。这些神经网络通过监督学习从人类专家那里进行训练。然后，AlphaGo通过自我对弈，使用强化学习进行自我训练。

# 总结

人工智能（AI）一词被定义为“制造智能机器的科学与工程”。AI研究与学习（记忆与泛化）、推理（归纳与演绎）、问题解决、感知和语言相关。随着能够处理大数据和支持机器智能的强大系统的出现，AI研究在2010年代得到了极大推动。

人类从经验中学习，而机器从数据中学习，并随时间推移提高其准确性，而无需被编程如此。机器学习涉及识别能够优化预测能力的正确模型参数，并从可用数据中提取信息。机器学习大致可分为四类——监督学习、无监督学习、半监督学习和强化学习。

科学家们开发了两种AI方法——符号主义和连接主义——专家系统是符号主义的；深度学习是连接主义的。深度学习强调通过逐层学习越来越有意义的表示，使用连接主义的神经元层设计。

神经网络是按层组织的神经元集合。一层的输出为下一层提供输入。输入层接收外部输入。最终输出从输出层产生。中间的其他层称为隐藏层，通常被训练来识别确定输出所需的中间概念。一个神经元接受一个或多个输入，将每个输入乘以一个权重参数，将它们求和，并在总和上添加一个偏置项。加权和作为输入传递给激活函数，激活函数对其进行转换。常见的激活函数包括Sigmoid函数、双曲正切、SoftMax和修正线性单元函数。

深度学习神经网络将有多个层，每层都有一组神经元。除输入层外的每一层都包含（a）一个激活函数——它接受一个张量输入并生成一个张量输出，以及（b）当前状态——存储在TensorFlow变量中的（系数）权重。

在神经网络中，学习涉及找到一组模型参数的组合，以最小化给定训练数据样本集的损失函数。随机抽取数据样本批次，并计算模型参数相对于损失（输出-实际目标）的梯度。参数通过一个由学习率定义的分数，沿着与梯度相反的方向进行修改。这是通过一个从输出层开始、反向遍历整个网络的算法实现的。权重根据其对误差的贡献进行调整，应用导数的链式法则。这被称为多层神经网络中的反向传播。这个过程在整个数据集上重复多次，直到满足设定的收敛标准。

优化技术有助于最小化损失函数（或优化代价函数）。优化器指定了如何使用损失的梯度来更新参数。一些常用的优化器包括梯度下降、AdaGrad、RMSProp和Adam。梯度下降是一种优化算法，它使用目标函数的负梯度来定位最小值。其他方法是对梯度下降的改进。

正则化有助于防止过拟合。使用专门的技术来避免深度神经网络过拟合。这些技术包括惩罚大权重（系数）、在每次应用梯度下降步骤时随机丢弃一些节点，以及使用验证集在验证集上的损失收敛时停止训练。

前馈神经网络（FFNN）是一种简单的多层神经网络，其中输入数据仅沿一个方向通过隐藏层到达输出层。这些层不会向任何先前的层提供反馈。卷积神经网络（CNN）是一种前馈神经网络，通常用于图像处理。CNN由以下部分组成——特征提取和分类。特征提取部分由许多卷积层组成，后面跟着池化层。卷积层有助于检测边缘等特征，从而逐步组合成眼睛等复杂结构。这些特征被传递到分类层以确定类别标签。循环神经网络（RNN）是一种反馈网络，通常用于序列/自然语言处理。长短期记忆（LSTM）改进了RNN架构，用于学习长距离关联。LSTM可以将选定的信息保存到记忆中，通过清除信息来遗忘信息，并专注于与上下文相关的记忆。

# 问题

### 理解

简要说明：

- 1. 人工神经网络（ANN）中如何实现学习？
- 2. 无监督学习。
- 3. 强化学习。
- 4. 人工神经元的架构。
- 5. 激活函数。
- 6. 回归模型中使用的损失函数。
- 7. 分类模型中使用的损失函数。
- 8. 各种优化技术。
- 9. 前馈神经网络。
- 10. 卷积神经网络中的卷积。
- 11. 特征提取方法。
- 12. 用合适的例子描述深度神经网络。
- 13. 描述正则化技术。

## 分析

- 14. 描述卷积神经网络（CNN）架构。
- 15. 描述循环神经网络（RNN）架构。
- 16. 描述长短期记忆（LSTM）架构。
- 17. 撰写一篇关于当今人工智能能力的说明。
- 18. 撰写一篇关于人工智能当前应用的说明。
- 19. 关于人工智能的历史预测，例如图灵的下棋计算机和乔姆斯基的怀疑论，是如何多年来塑造人们对人工智能的认知和发展的？
- 20. 人工智能在哪些方面引发了哲学中的根本性问题，尤其是在认识论和价值论领域？人工智能的发展如何影响我们对智能、推理和伦理的理解？
- 21. 探索机器学习在生物信息学、医疗保健、自然语言处理和图像处理中的多样化应用。机器学习如何促进了这些领域的进步？
- 22. 比较和对比人工智能与人类智能的能力。
- 23. 探索训练深度神经网络的挑战，包括梯度消失/爆炸和过拟合等问题。Dropout和正则化等技术如何应对这些挑战？
- 24. 用于图像处理的卷积神经网络（CNN）的主要组成部分是什么？解释CNN中每个部分的目的，例如特征提取和分类。
- 25. 比较和对比LeNet-5、AlexNet、VGGNet、GoogLeNet、ResNet和DenseNet的关键特征和贡献。
- 26. 描述图像处理中卷积的基本概念。解释CNN中特征提取的工作原理及其在图像分析中的重要性。
- 27. 解释使用卷积将滤波器（核）应用于图像的过程。
- 28. RNN与其他类型的神经网络有何不同，尤其是在处理序列数据方面？
- 29. 描述长短期记忆（LSTM）模型及其与传统RNN相比的目的。
- 30. 解释遗忘门、输入门和输出门在LSTM中的作用。这些门如何有助于LSTM的记忆管理？

## 应用

- 31. 2010年代出现的强大大数据处理系统如何影响了人工智能在商业、医疗保健和政府服务等各个领域的实际应用？
- 32. 探讨尤瓦尔·诺亚·赫拉利提出的社会影响，例如对就业市场的影响以及经济上无用个体的出现。到2040年，这些情景可能会如何发展？
- 33. 探索卷积神经网络（CNN）在数字图像处理中的应用，特别是在生物医学图像处理和遥感等领域。
- 34. 探索生成式人工智能的实际应用，重点关注ChatGPT等模型。它如何在编码、音乐创作和各种媒介的内容创作中被利用？
- 35. 探索强化学习（RL）在游戏、机器人和医疗保健等各个领域应用的成功案例。具体的成就是什么？面临哪些挑战？

## 练习

### 练习 12.1 构建用于定期存款预测的神经网络

参考第1章描述的银行营销数据集。构建一个神经网络模型来预测客户是否会订阅定期存款。
数据集参考：https://archive.ics.uci.edu/ml/datasets/bank+marketing/

### 练习 12.2 构建用于手写字符识别的神经网络

MNIST手写数字数据库包含60,000个训练样本和10,000个测试样本，这些样本是黑白{0, 1}的手写数字图像。数字已被大小归一化并居中于28×28的固定大小图像中。开发一个卷积神经网络来对图像进行分类。描述网络结构和参数。
数据集参考：http://yann.lecun.com/exdb/mnist/

### 练习 12.3 构建用于视觉图像检测的神经网络

我们在之前的教程中使用过CIFAR-10。CIFAR-100数据集与CIFAR-10类似。它有100个类别，每个类别包含600张图像。每个类别有500张训练图像和100张测试图像。CIFAR-100中的100个类别被分为20个超类。每张图像都有一个“细”标签（它所属的类别）和一个“粗”标签（它所属的超类）。
参考：https://www.cs.toronto.edu/~kriz/cifar.html

### 练习 12.4 开发用于能源需求预测的神经网络

数据集‘PowerConsumption_2013_19.csv’包含印度某邦电力委员会2013年至2019年的数据。有九个特征和2161行。从GitHub下载文件。（# 数据文件—Sundararajan 2023）。开发一个LSTM来预测电力短缺。

# 参考文献

Andresen SL (2002) John McCarthy: father of AI. IEEE Intell Syst 17(5):84–85
brainpool.ai. (2021) Reinforcement learning: optimising data-driven decision-making by rewarding positive Outcomes. https://blog.brainpool.ai/reinforcement-learning-optimising-data-driven-decision-making-by-rewarding-positive-outcomes/
Chollet F (2017) Deep learning with Python. Simon and Schuster
François C (2019) Chollet—2018—Deep learning with Python. In: Manning, vol 53, issue 9
Copeland BJ (2023) Artificial intelligence. https://kids.britannica.com/scholars/article/artificial-intelligence/9711
Géron A (2019) Hands-on machine learning with Scikit-Learn, Keras, and TensorFlow (2019, O’reilly). In: Hands-On Machine Learning with R
Goodfellow I, Bengio Y, Courville A (2016) Deep learning. MIT press
Harari YN (2016) Homo Deus: a brief history of tomorrow. random house
Han J, Micheline Kamber JP (2014) Data mining. concepts and techniques, 3rd edn (The Morgan Kaufmann Series in Data management systems). In: Proceedings—2013 international conference on machine intelligence research and advancement, ICMIRA 2013
Leskovec J, Rajaraman A, Ullman JD (2020) Mining of massive datasets. Cambridge. In: Biometrics, issue 4. Cambridge University Press. https://doi.org/10.1111/biom.12982
Sujith R (2016) Graph-powered Machine Learning at Google. Google Research. https://blog.research.google/2016/10/graph-powered-machine-learning-at-google.html
Sundararajan S (2023) MVA-ML. https://github.com/sun-sri/MVA-ML