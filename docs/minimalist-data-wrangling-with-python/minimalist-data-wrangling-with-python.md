

# Python 极简数据整理指南


这本开放获取的教科书是一个独立的非营利项目。它根据知识共享署名-非商业性使用-禁止演绎 4.0 国际许可协议 (CC BY-NC-ND 4.0) 发布。请传播关于它的信息。

本项目未获得迪肯大学、华沙理工大学、波兰科学院或任何其他来源的资金、行政、技术或编辑支持。

有些人决定沉浸其中的世界是奇怪的，所以这里有一条陈述显而易见事实的信息。在本书的编写过程中，已尽一切努力确保所提供信息的准确性。但是，本书所包含的信息不附带任何明示或暗示的保证。当然，作者不对因本书直接或间接造成的或据称造成的任何损害负责。

欢迎提交任何错误报告/更正/功能请求。为了使这本教科书变得更好，请在 https://github.com/gagolews/datwranglingpy 提交它们。

使用XeLaTeX排版。请理解：这是一个算法过程。因此，结果处于∈ [足够好，完美) 之间。

主页：https://datawranglingpy.gagolewski.com/

数据集：https://github.com/gagolews/teaching-data

版本：v1.0.3.9107 (2024-01-25T13:11:50+1100)

ISBN：978-0-6455719-1-2 (v1.0; 2022; Melbourne: Marek Gagolewski)

DOI：10.5281/zenodo.6451068


*《Python极简数据整理》*被设想为学生**数据科学入门**的第一本书，提供高层次的概述并详细讨论关键概念。我们探索了从不同来源收集的数据进行清洗、转换、选择和提取特征、执行探索性数据分析和降维、识别自然形成的数据簇、建模数据中的模式、比较组间数据以及报告结果的方法。

对于世界各地的许多学生来说，教育资源几乎难以负担。因此，我决定这本书应该**保持为一个独立的、非营利的、开放获取的项目**（提供PDF¹和HTML²两种形式）。虽然对某些人来说，来自主要出版商的“设计师标签”可能仍然是质量的代理，但我希望本出版物能对那些为知识本身而寻求知识的人有所帮助。

任何错误/拼写错误报告/修复都欢迎。请通过本项目的[GitHub仓库](https://github.com/gagolews/datawranglingpy/issues)³提交。谢谢。

引用：Gagolewski M. (2024), *Minimalist Data Wrangling with Python*, Melbourne, DOI: [10.5281/zenodo.6451068](https://dx.doi.org/10.5281/zenodo.6451068)⁴, ISBN:978-0-6455719-1-2, URL: [https://datawranglingpy.gagolewski.com/](https://datawranglingpy.gagolewski.com/).

请务必也查看*《Deep R Programming》*⁵ [35]。

¹ https://datawranglingpy.gagolewski.com/datawranglingpy.pdf
² https://datawranglingpy.gagolewski.com/
³ https://github.com/gagolews/datawranglingpy/issues
⁴ https://dx.doi.org/10.5281/zenodo.6451068
⁵ https://deepr.gagolewski.com/

## 前言

## 0.1 数据整理的艺术

数据科学$^6$旨在理解并从从各种来源（例如物理传感器、调查、在线表单、访问日志和（伪）随机数生成器等）收集的大量数据中生成预测。它们可以采取多种形式，例如，以向量、矩阵或其他张量、图/网络、音频/视频流或文本的形式给出。

心理学、经济学、社会学、农业工程、网络安全、生物技术、药学、运动科学、医学和遗传学等众多领域的研究人员需要统计方法来做出新发现并证实或证伪现有假设。更重要的是，随着开放数据的日益普及，每个人都可以为共同利益做出卓越贡献，例如，通过为非营利性非政府组织做志愿者，或揭穿政治光谱任何一方的虚假新闻和过度热切的一厢情愿行为。

数据科学家、机器学习工程师、统计学家和商业分析师是收入最高的专家$^8$。这是因为数据驱动的决策、建模和预测在许多领域被证明特别有效，包括医疗保健、食品生产、制药、运输、金融服务（银行、保险、投资基金）、房地产和零售。

总的来说，数据科学（及其各种分支，包括运筹学、机器学习、商业和人工智能）可以应用于我们手头有一些相关数据并且需要改进或理解底层过程的任何地方。

**练习 0.1** *小型化、计算能力的提升、更便宜的存储以及各种互联网服务的普及都导致数据变得无处不在。想想人们在手机上与新闻源或社交媒体互动时消耗和生成了多少信息。*

数据通常不是以*整洁*和*驯服*的形式出现的。*数据整理*是一个非常广泛的过程，包括适当地整理原始信息块，然后探索底层数据结构，使其变得*可分析*。

$^6$ 传统上称为*统计学*。
$^7$ 是的，*data*是复数（*datum*是单数）。
$^8$ https://survey.stackoverflow.co/2023/#salary-comp-total

## 0.2 目标、范围和设计哲学

本课程被设想为学生首次接触数据科学⁹，提供高层次的概述并以适当的详细程度讨论关键概念。

我们绝不打算对我们涵盖的任何主题进行全面介绍。这将在以后关于微积分、矩阵代数、概率、数学统计、连续和组合优化、信息论、随机过程、统计/机器学习、算法和数据结构（深呼吸）、数据库和大数据分析、运筹学、图和网络、微分方程和动力系统、时间序列分析、信号处理等的单独讲座中进行。

相反，我们通过以适当的通用性水平介绍所有对象，并在它们之间建立最关键的联系，为上述内容奠定坚实的基础。我们为更高级的方法和概念提供必要的直觉。这样，后续课程就不需要浪费时间介绍最基本的定义和回答诸如“但我们首先为什么需要那个（例如矩阵乘法）”之类的形而上学问题。

因此，在本书中，我们探索以下方法：

- 执行探索性数据分析（例如，聚合和可视化），
- 处理各种类型的数据（例如，数值、分类、文本、时间序列），
- 清洗从结构化和非结构化来源收集的数据，例如，通过识别异常值、规范化字符串、从文本中提取数字、填补缺失数据，
- 转换、选择和提取特征、降维，
- 识别自然形成的数据簇，
- 通过使用最流行的概率分布和最容易理解的统计/机器学习算法的近似/建模方法发现数据中的模式，
- 测试两个数据分布是否显著不同，
- 报告数据分析结果。

我们主要关注那些经受住时间考验并继续启发研究人员和实践者的方法和算法。它们都通过了由以下三个属性组成的现实检验，我们认为这些属性在实践中至关重要：

⁹ 我们可能将其命名为*《数据科学导论（使用Python）》*。

- 简单性（因此具有可解释性，没有或只有少数几个底层可调参数；基于一些可以用我们自己的话解释的合理直觉），
- 数学可分析性（至少在某种程度上；以便我们可以理解它们的优势和局限性），
- 可实现性（一方面不太抽象，另一方面也不需要任何高级计算机戏法）。

> **注意** 许多*更复杂*的算法只是更基本算法的变体或巧妙组合。这就是为什么我们需要非常详细地研究这些基础知识。我们现在可能看不到，但随着我们的进展，这将变得显而易见。

### 0.2.1 我们需要数学

我们引入的数学是最基本的，从好的意义上说。也就是说，我们不超出：

- 简单的解析函数（仿射映射、对数、余弦），
- 实数线上点的自然线性顺序（以及在多维数据情况下缺乏这种顺序），
- 事物之间平方差的总和（包括点之间的欧几里得距离），
- 线性向量/矩阵代数，例如，用于表示最有用的几何变换（旋转、缩放、平移），
- 某些常见概率论和统计对象的频率论解释（例如：*在大样本中，我们期望……*）。

我们相信，这是每位未来数据科学家*不可或缺*的工具包。我们无法逃避爱上它。

### 0.2.2 我们需要一些计算环境

我们不再仅仅使用纸和铅笔进行数据分析[^10]。多年来，开发了专门的计算机程序来解决最直接场景中出现的*最常见*问题，例如，类似电子表格的点击此处点击那里的独立统计软件包。尽管如此，我们需要一个工具，使我们能够以科学严谨的方式（即组织良好且可重现）应对*任何*挑战。

[^10] 我们承认一些更偏理论的读者可能会问：*但我们为什么需要编程呢？*不幸的是，一些数学家忘记了概率和统计深深植根于所谓的现实世界。理论完美地补充了实践，并为我们提供了非常深刻的见解，但我们仍然需要不时亲自动手。

本课程使用Python语言，我们将从零开始介绍。因此，我们不要求任何先前的编程经验。

2023年StackOverflow开发者调查¹¹将Python列为第二受欢迎的编程语言（略低于主要用于Web开发的JavaScript）。在过去几年中，它已被证明是学习和应用数据整理技术的一个相当稳健的选择。这得益于由开源程序员组成的专注社区，他们编写了著名的高质量包，如**numpy**、**scipy**、**matplotlib**、**pandas**、**seaborn**和**scikit-learn**。

尽管如此，Python及其第三方包只是*众多*可以帮助从数据中提取知识的软件工具之一。当然，这个生态系统并非适用于所有应用，也不是最完善的。R¹²环境[35, 63, 93, 99]是¹³值得考虑的推荐替代方案之一。

> **重要提示** 我们将专注于培养*可迁移技能*：我们在这里学到的大部分内容都可以应用到其他环境中（使用不同的语法，但相同的推理方式）。因此，这是一门关于数据整理（*使用*Python）的课程，而不是一门*关于*Python的课程（附带数据整理示例）。

我们希望读者成为这个计算环境的*独立*用户。一个在面对任何中级数据分析问题时不会不知所措的人。一个在面对新挑战时，即使在最简单的情况下，也不会习惯性地去网上查找所有东西的用户。一个在未来不会被愚蠢的人工“智能”取代的人。

我们相信，我们已经找到了需要掌握的最小工具集与那些不太常用、但可以在文档或在线找到的工具之间的一个健康平衡点。换句话说，读者将发现编程的乐趣，并运用逻辑推理来动手实践。

## 0.2.3 我们需要数据和领域知识

没有*数据*就没有数据科学或机器学习，而数据的目的是代表一个给定的问题领域。数学使我们能够在抽象性/具体性的健康水平上研究不同的过程。然而，我们需要熟悉我们手头数字背后的现实，例如，通过与各种专家密切合作或在相关领域进行自己的研究。

像这样的课程，出于必要性，必须使用一些大多数读者都相当熟悉的数据集（例如，按国家划分的预期寿命和GDP，完成马拉松的时间，年度家庭收入）。

遗憾的是，许多教科书使用精心构造的数据集来介绍统计概念，其中一切顺利，所有模型都能开箱即用。这给人一种虚假的安全感，并建立了过于自负的信心水平。然而，在实践中，大多数数据集不仅未经打磨；即使经过一些仔细处理，它们也很乏味。生活就是如此。在我们的学习过程中，我们将不会回避*更困难且不那么吸引人*的问题。

## 0.3 结构

本书是一个完整的课程。我们建议从头到尾阅读。材料分为五个部分。

1.  **介绍Python：**
    - 第1章讨论如何设置Python环境，包括Jupyter Notebooks，这是一个用于从数据分析中可复现地生成报告的灵活工具。
    - 第2章介绍Python基础中的基本标量类型、调用现有函数和编写我们自己的函数的方法，以及控制代码块的执行流程。
    - 第3章提及Python基础中的序列和其他可迭代类型。更高级的数据结构（向量、矩阵、数据框）将建立在这些概念之上。
2.  **一维数据：**
    - 第4章介绍numpy中的向量，我们用它来存储实数线上的数据（可以理解为：表格数据集中的单个列）。然后，我们查看最常见的经验数据分布类型，例如，钟形、右偏、重尾分布。
    - 在第5章中，我们列出了处理数字序列的最基本方法，包括数据聚合、转换（例如，标准化）和过滤的方法。我们还提到计算机的浮点运算是不精确的，以及我们可以对此做些什么。
    - 第6章回顾最常见的概率分布（正态分布、对数正态分布、帕累托分布、均匀分布及其混合分布），评估它们与经验数据拟合程度的方法。它还涵盖了伪随机数生成，这在基于模拟的实验中至关重要。
3.  **多维数据：**
    - 第7章介绍numpy中的矩阵。它们是存储多维定量数据的便捷方式，即由可能多个数值特征描述的多个点。我们还介绍了一些可视化方法（以及我们作为三维生物所带来的问题）。
    - 第8章致力于矩阵的基本操作。我们将看到其中一些操作只是扩展了我们在第5章学到的内容，但还有更多：例如，我们讨论如何确定每个点的最近邻集合。
    - 第9章讨论探索数据集中变量之间最基本关系的方法：皮尔逊和斯皮尔曼相关系数（以及相关不等于因果意味着什么）、k近邻和线性回归（包括模型矩阵病态的糟糕情况），以及找到可以帮助降低问题维度的值得注意的变量组合（通过主成分分析）。
4.  **异构数据：**
    - 第10章介绍pandas中的Series和DataFrame对象，我们可以将它们视为增强版的向量和矩阵。例如，它们允许行和列被标记，并且列可以是不同类型。我们强调，我们在前面章节学到的大部分内容仍然适用，但现在我们可以做更多事情：运行连接（合并）多个数据集、在长格式和宽格式之间转换等方法。
    - 在第11章中，我们介绍表示和处理分类数据的方法，以及如何（不）用统计数据说谎。
    - 第12章涵盖按一个或多个定性变量定义的分组聚合、转换和可视化数据的情况。它介绍了一种使用k近邻方案进行数据分类的方法，这在我们被要求填补分类变量中的空白时很有用。我们还将使用k-means方法发现自然发生的划分，这是一个计算上困难的优化问题的例子，需要使用一些不完美的启发式方法来解决。
    - 第13章是一个插曲，我们在其中解决一些关于数据框的愉快练习，并学习SQL的基础知识。当我们的数据集无法放入计算机内存时，这将派上用场。
5.  **其他数据类型：**
    - 第14章讨论处理文本数据并从中提取信息的方法，例如，通过正则表达式。我们还简要提及处理非英语文本相关的挑战，包括像*pozdro dla ziomali z Bródna*、*Viele Grüße und viel Spaß*和*χαίρετε*这样的短语。
    - 第15章强调一些数据可能缺失或有问题（例如，删失、不正确、罕见），以及我们可以对此做些什么。
    - 在第16章中，我们涵盖时间序列处理的最基本方法，因为最终，一切都在变化，我们应该能够跟踪事物的演变。

> 注意 (*) 标有单星号或双星号的部分（例如，某些章节或示例）可以在第一次阅读时跳过，因为它们重要性较低或难度较大。

## 0.4 规则

我们在这里的长远目标是，亲爱的读者，让你成为一个熟练的专家，独立、有道德、具备批判性思维能力；希望你能为让这个世界变得稍微好一点做出一些贡献。为了指导你完成这段充满挑战的旅程，我们有几点建议。

1.  遵守规则。
2.  技术教科书不是纯文学——纯粹为了浅薄的娱乐。有时一页内容会非常密集。不要试图一次消化太多。去散散步，反思你所学的内容，并在不同概念之间建立联系。如有疑问，请回到前面的章节。学习是一个迭代的过程，而不是线性的。
3.  解决所有建议的练习。我们可能在那里也会引入想法或培养关键的直觉。此外，尝试实现你学到的大部分方法，而不是在网上寻找复制粘贴的解决方案。否则，你将如何掌握材料并发展必要的编程技能？
4.  代码是文本不可或缺的一部分。每一段好代码平均值1234个字。不要跳过它。相反，我们鼓励你去玩转和实验它。运行每一行主要代码，检查生成的结果，并在官方文档中阅读更多关于你使用的函数的信息。返回对象的类型（类）是什么？如果它是一个数组或数据框，它的形状是什么？如果我们用Y替换X会发生什么？不要担心；你的计算机不会爆炸。
5.  坚强起来¹⁴。你通往专业之路将花费数年时间，没有捷径，但偶尔会相当愉快，所以不要放弃。然而，整天坐在电脑前是不健康的。每月锻炼和社交28到31次，因为你不是，也永远不会是机器人。
6.  学习数学。我们的领域有着非常悠久的历史，站在许多巨人的肩膀上；我们今天使用的许多方法只是对可追溯到牛顿、莱布尼茨、高斯和拉普拉斯的经典基础结果的微小变体。

¹¹ https://survey.stackoverflow.co/2023
¹² https://www.r-project.org/
¹³ Julia也值得一提。市场上也有一些商业解决方案，但我们相信最终所有软件都应该是自由的。因此，我们在这里完全不会谈论它们。
¹⁴ 骑行者懂。

最终，你需要掌握一些数学基础知识才能理解它们（线性代数、微积分、概率与统计）。请记住，软件产品/API 似乎变化频繁，但它们只是表象，是我们长期以来使用的方法的华丽包装。

7. *只使用你能解释的方法。* 你应该避免使用那些你不了解、不理解或无法用自己的话复述其定义（伪代码、数学公式、试图优化的目标函数）和性质的算法/方法/模型。它们可能易于获取或使用，但这不应影响你的选择。同时，优先选择简单模型而非黑箱。

8. *妥协不可避免*<sup>15</sup>。永远不会有单一的最佳指标、算法或解决所有问题的方法。即使某些解决方案在某些标准上可能优于其他方案，这也仅在非常特定的假设下成立（如果它们符合理论模型）。请注意，过度关注某一方面会导致其他因素（尤其是那些难以衡量的因素）产生不良后果。有时，停止改进可能比过度推进更好。始终运用常识。

9. *保持科学和道德。* 使你的报告可复现，工具包组织有序，并明确你所做的所有假设。对一切事物培养一种怀疑和公正的态度，从营销口号、你的意识形态偏见，到所有备受争议的话题。大多数数据分析练习最终得出的结论是：“现在下结论还为时过早”、“数据显示不出倾向”、“存在差异，但几乎不显著”、“是的，但我们的样本不能代表整个总体”——这并没有错。请精确地沟通[85]。请记住，利用统计数据说谎是极不道德的[95]；这包括只呈现过于复杂的现实的一面而完全忽略其他方面（参见规则#8）。利用统计数据做可怕的事情（跟踪用户以发现其漏洞，开发令人上瘾的产品和服务）是绝对禁止的！

10. *生活中最美好的事物是免费的。* 这包括我们在学习过程中使用的开源软件和开放获取的教科书（如本书）。传播关于它们的好消息，并且——如果你可以的话——不要只做一个索取者：贡献一些有价值的东西（哪怕小到报告文档中的拼写错误或在论坛上帮助遇到困难的他人）。毕竟，这是我们共同的责任。

<sup>15</sup> 有些人会将此规则称为*天下没有免费的午餐*，但在我们——总体友好的——世界里，许多东西实际上是免费的（参见规则#10）。因此，这个名称具有误导性。

## 0.5 关于作者

我，Marek Gagolewski$^{16}$（发音类似 Ma\'a\'rek (Mark) Gong-o-leaf-ski），目前是澳大利亚维多利亚州墨尔本迪肯大学数据科学/应用人工智能的高级讲师，同时也是波兰科学院系统研究所的副教授。

我的研究兴趣与数据科学相关，特别是：复杂现象建模、开发可用的通用算法、研究其分析特性，以及了解人们在研究、商业和决策环境中如何使用、误用、理解和误解数据分析方法。我是90多篇出版物的作者，包括发表在*《美国国家科学院院刊》(PNAS)*、*《统计软件杂志》*、*《R杂志》*、*《信息融合》*、*《国际预测杂志》*、*《统计建模》*、*《Physica A：统计力学及其应用》*、*《信息科学》*、*《基于知识的系统》*、*《IEEE模糊系统汇刊》*和*《信息计量学杂志》*等期刊上的论文。

在我的“空闲”时间，我为我的学生写书：请查看我的*《Deep R Programming》*$^{17}$ [35]。我还开发$^{18}$用于数据分析的开源软件，例如*stringi*$^{19}$（下载量最高的R包之一）和*genieclust*$^{20}$（一个快速且稳健的聚类算法，同时支持Python和R）。

## 0.6 致谢

*《Python极简数据处理》*基于我作为一本相当成功的教科书*《Przetwarzanie i analiza danych w j\'ezyku Python》*[36]作者的经验，该书是我与我以前的（成功的）博士生Maciej Bartoszuk和Anna Cena合著的——感谢他们！尽管当前这本书是一部完全不同的作品，但它的前身作为许多在此传达的想法的优秀试验场。

本书中实践的教学风格在我负责的许多类似课程中已被证明是成功的，包括在华沙理工大学、Data Science Retreat（柏林）和迪肯大学（墨尔本）。我感谢所有学生和同事在过去10多年里提供的反馈。

感谢我们在本课程中使用的所有Python包的作者和贡献者：**numpy** [46]、**scipy** [94]、**matplotlib** [52]、**pandas** [64]和**seaborn** [96]，以及其他许多包（以及它们提供的许多C/C++/Fortran库的包装器）。它们的版本号在第1.4节中给出。

$^{16}$ https://www.gagolewski.com/
$^{17}$ https://deepr.gagolewski.com/
$^{18}$ https://github.com/gagolews
$^{19}$ https://stringi.gagolewski.com/
$^{20}$ https://genieclust.gagolewski.com/

本书是用一种称为MyST<sup>21</sup>、Sphinx<sup>22</sup>和TeX (XeLaTeX)的Markdown超集编写的。Python代码块是用R（没错！）包**knitr** [103]处理的。Makefiles、自定义shell脚本和Sphinx插件（*sphinxcontrib-bibtex*<sup>23</sup>、*sphinxcontrib-proof*<sup>24</sup>）提供了一点帮助，使细节更加完善。代码显示使用Ubuntu Mono<sup>25</sup>字体。正文排版依赖于*Alegreya*<sup>26</sup>字体。

本作品未获得迪肯大学、华沙理工大学、波兰科学院或任何其他来源的资金、行政、技术或编辑支持。

## 0.7 你可以让这本书变得更好

在质量保证方面，开放的非营利项目不得不依赖读者社区的慷慨。

如果你发现一个拼写错误、一个错误，或者一段可以重写或扩展以提高可读性/清晰度的文字，请不要犹豫，通过https://github.com/gagolews/datawranglingpy上的*Issues*跟踪器报告。也欢迎提出新功能请求。

<sup>21</sup> https://myst-parser.readthedocs.io/en/latest/index.html
<sup>22</sup> https://www.sphinx-doc.org/
<sup>23</sup> https://pypi.org/project/sphinxcontrib-bibtex
<sup>24</sup> https://pypi.org/project/sphinxcontrib-proof
<sup>25</sup> https://design.ubuntu.com/font
<sup>26</sup> https://www.huertatipografica.com/en

# 第一部分

# Python入门

# 1
Python入门

## 1.1 安装Python

Python¹由荷兰程序员Guido van Rossum在1980年代末设计并实现。它是一种极其流行²的面向对象的编程语言。多年来，它被证明特别适合快速原型开发。它的名字是为了向有史以来最有趣的英国喜剧团体致敬。我们在这段旅程中肯定会开怀大笑³。

在本课程中，我们将依赖Python语言的参考实现（称为CPython⁴），版本3.11（或任何更高版本）。

类UNIX操作系统（GNU/Linux⁵、FreeBSD等）的用户可以通过其原生包管理器下载Python（例如，在Debian和Ubuntu中使用`sudo apt install python3`）。然后，可以通过该管理器或直接通过`pip`工具从Python包索引（PyPI⁷）安装额外的Python包（参见第1.4节）。

其他操作系统的用户可以从项目网站或市场上其他可用的发行版下载Python，例如Anaconda或Miniconda。

**练习1.1** *在你的计算机上安装Python。*

¹ https://www.python.org/
² https://survey.stackoverflow.co/2023/#most-popular-technologies-language
³ 当我们因数学和编程而泪流满面时，我们流下的往往是喜悦的泪水。
⁴ (*) CPython是用C编程语言编写的。许多Python包只是围绕用C、C++或Fortran编写的代码的便捷包装器。
⁵ GNU/Linux是机器学习工程师和数据科学家在桌面和云端的首选操作系统。在某个时候切换到免费系统是强烈推荐的。
⁶ https://packaging.python.org/en/latest/tutorials/installing-packages
⁷ https://pypi.org/

## 1.2 使用 Jupyter notebooks

Jupyter<sup>8</sup> 提供了一个基于网页浏览器的开发环境，支持众多<sup>9</sup>编程语言。尽管从长远来看，它并非进行 Python 数据科学实践最便捷的空间（在更高级的编辑器中编写独立脚本是首选方案），但我们在此选择它，是因为其教育优势（交互性、对初学者友好等）。

![](img/b42e1a7cd7379b89aa232eff22c40592_25_0.png)

在 Jupyter 中，我们可以使用：

- Jupyter notebooks<sup>10</sup> — 结合了代码、文本、图表、表格和其他丰富输出的 `.ipynb` 文档；重要的是，代码块可以被创建、修改和运行，这使其成为满足我们基本数据科学需求的良好报告工具；参见图 1.1；
- 代码控制台 — 以交互方式（读取-求值-打印循环）执行代码块的终端；
- 多种编程语言的源文件 — 具有语法高亮功能，并能将代码发送到关联的控制台；
- 以及更多功能。

**练习 1.2** 前往 Jupyter 项目的官方文档<sup>11</sup>。观看“Get Started”部分链接的介绍视频。

> 注意 (*) 更高级的学生可以考虑，例如，使用 `jupytext`<sup>12</sup> 作为直接从 Markdown 文档创建 `.ipynb` 文件的工具。

### 1.2.1 启动 JupyterLab

我们如何启动 JupyterLab（或其轻量级版本 Jupyter Notebook）会因系统而异。我们都需要自己确定最佳方式。

一些用户可以通过其开始菜单/应用程序启动器启动 JupyterLab。或者，我们可以打开系统终端（`bash`、`zsh` 等）并输入：

```
cd our/favourite/directory  # 更改目录
jupyter lab  # 或 jupyter-lab，取决于系统
```

这应该会启动 JupyterLab 服务器，并在我们喜欢的网页浏览器中打开相应的应用程序。

> 注意 市场上有一些商业云托管实例或开源 JupyterLab 项目的分支，但我们不推荐其中任何一个；即使它们可能是免费提供的，也总是有附加条件。最好在本地运行我们的应用程序，在那里我们可以自由<sup>13</sup>地完全控制软件环境。与前一种解决方案相反，我们不必保持在线状态即可使用它。

### 1.2.2 第一个 notebook

按照以下步骤创建你的第一个 notebook。

1. 从 JupyterLab 中，创建一个运行 Python 3 内核的新 notebook，例如，通过从应用程序菜单中选择 File → New → Notebook。
2. 选择 File → Rename Notebook，并将文件名更改为 `HelloWorld.ipynb`。

> 重要 文件是相对于正在运行的 JupyterLab 服务器实例的当前工作目录存储的。确保你可以使用文件资源管理器在磁盘上找到 `HelloWorld.ipynb`。顺便提一下，.ipynb 只是一个 JSON 文件，也可以使用普通文本编辑器进行编辑。

3. 在第一个代码单元格中，输入：

```
print("G'day!")
```

4. 按 Ctrl+Enter（或在 macOS 上按 Cmd+Return）执行代码单元格并显示结果；参见图 1.2。

![](img/b42e1a7cd7379b89aa232eff22c40592_27_0.png)

### 1.2.3 更多单元格

我们正势如破竹。现在不能停下。

1. 通过按 Enter 键，我们进入编辑模式。修改当前单元格的内容，使其变为：

```
# My first code cell (this is a comment)
print("G'day!")  # prints a message (this is a comment too)
print(2+5)  # prints a number
```

2. 按 Ctrl+Enter 执行整个代码块，并用更新后的输出替换之前的输出。

3. 输入另一个打印你想与世界分享的消息的命令。请注意，Python 中的字符字符串必须用双引号或单引号括起来。

4. 按 Shift+Enter 执行当前代码单元格，在其下方创建一个新单元格，然后进入编辑模式。

5. 在新单元格中，输入并执行：

```
import matplotlib.pyplot as plt  # the main plotting library
plt.bar(
    ["Python", "JavaScript", "HTML", "CSS"],  # a list of strings
    [80, 30, 10, 15]  # a list of integers (the respective bar heights)
)
plt.title("What makes you happy?")
plt.show()
```

6. 再添加三个代码单元格，显示一些文本或创建其他条形图。

**练习 1.3** *将 `print(2+5)` 改为 `PRINT(2+5)`。运行相应的代码单元格，看看会发生什么。*

> **注意** 在*编辑*模式下，JupyterLab 的行为类似于普通文本编辑器。大多数从其他地方知道的键盘快捷键都可用，例如：

- Shift+左箭头、下箭头、上箭头或右箭头 – 选择文本，
- Ctrl+c – 复制，
- Ctrl+x – 剪切，
- Ctrl+v – 粘贴，
- Ctrl+z – 撤销，
- Ctrl+] – 增加缩进，
- Ctrl+[ – 减少缩进，
- Ctrl+/ – 切换注释。

### 1.2.4 编辑模式与命令模式

通过按 ESC 键，我们可以进入*命令模式*。

1. 使用向下箭头和向上箭头键在代码单元格之间移动。
2. 按 d,d（先按 d 再按一次 d）删除当前选定的单元格。
3. 按 z 撤销上一个操作。
4. 分别按 a 和 b 在当前单元格的上方和下方插入一个新的空白单元格。
5. 注意简单的拖放可以重新定位单元格。

> **重要** ESC 和 Enter 分别在*命令*模式和*编辑*模式之间切换。

**示例 1.4** *在 Jupyter notebooks 中，代码块的线性执行顺序并非严格强制。例如：*

```
## In [2]:
    x = [1, 2, 3]
## In  [10]:
        sum(x)
## Out [10]:
##         18

## In  [7]:
        sum(y)
## Out [7]:
##         6

## In  [6]:
        x = [5, 6, 7]

## In  [5]:
        y = x
```

代码块 ID 揭示了作者实际执行它们的真实顺序。通过相当随意地编辑单元格，我们最终可能会得到从头到尾阅读时意义不大的内容。因此，最好始终从 Kernel 菜单中选择 Restart Kernel and Run All Cells，以确保逐步评估内容能产生符合我们预期的结果。

### 1.2.5 Markdown 单元格

到目前为止，我们只在使用*代码*单元格。然而，Notebooks 不仅仅是编写代码。它们也旨在供人类阅读。因此，我们需要某种方法来创建格式化文本。

Markdown 是一种轻量级但功能足够强大的标记（双关语）语言，广泛用于许多流行平台（例如 *Stack Overflow* 和 *GitHub*）。我们可以通过在*命令模式*下按 m 键将当前单元格转换为 Markdown 块（注意，按 y 键可以将其转回*代码*单元格）。

1. 在一个新的 Markdown 单元格中，输入：

```
# Section

## Subsection

This is the first paragraph. It ~~was~~ *is* **very** nice.
Great success.

This is the second paragraph. Note that a blank line separates
it from the previous one. And now for something completely different:
a bullet list:

* one
* two
    1. aaa
    2. bbbb
* [three](https://en.wikipedia.org/wiki/3)

```python
# some code to display (but not execute)
2+2
```
```

![](img/b42e1a7cd7379b89aa232eff22c40592_30_0.png)

2. 按 Ctrl+Enter 显示格式化后的文本。

3. 注意 Markdown 单元格可以在*编辑模式*下像往常一样进行修改（按 *Enter* 键）。

**练习 1.5** *阅读 Markdown 语法的官方介绍*<sup>14</sup>。

**练习 1.6** *跟随这个*<sup>15</sup> *交互式 Markdown 教程。*

**练习 1.7** *应用你所学的知识，使当前的 Jupyter notebook 更具可读性。在报告开头，添加一个包含你姓名和电子邮件地址的标题。在每个代码单元格之前和之后，解释其目的以及如何解释获得的结果。*

## 1.3 最佳笔记应用

如果我们不*好好*记录在本课程中遇到的概念，尤其是那些对我们来说是新的概念，我们的学习将不会有效。我们常常会发现自己需要写下我们讨论的方法的定义和关键属性，绘制简单的图表和思维导图以建立不同主题之间的联系，验证某些结果的有效性，或者自己推导简单的数学公式。

让我们不要浪费时间去寻找适合我们电脑、手机或平板电脑的最佳应用。一个通用的笔记解决方案就是一张普通的 A4 纸和一支笔或铅笔。松散的纸张，带有 5 毫米网格线的，用于绘制图表和示意图，效果很好。它们可以使用便宜的横向夹子文件夹（长边带夹子的那种）装订在一起。

<sup>14</sup> https://daringfireball.net/projects/markdown/syntax
<sup>15</sup> https://commonmark.org/help/tutorial

这样，它就可以像普通笔记本一样浏览。此外，可以在任何地方添加新页面，并且可以任意更改它们的顺序。

## 1.4 初始化每个会话并获取示例数据

从现在开始，我们假设在每个 Python 会话开始时都会发出以下命令。

```python
# import key packages (required):
import numpy as np
import scipy.stats
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# further settings (optional):
pd.set_option("display.notebook_repr_html", False)  # disable "rich" output

import os
os.environ["COLUMNS"] = "74"  # output width, in characters
np.set_printoptions(linewidth=74)
pd.set_option("display.width", 74)

import sklearn
sklearn.set_config(display="text")

plt.style.use("seaborn-v0_8")  # plot style template

_colours = [  # the "R4" palette from R
    "#000000f0", "#DF536Bf0", "#61D04Ff0", "#2297E6f0",
    "#28E2E5f0", "#CD0BBCf0", "#F5C710f0", "#999999f0"
]

_linestyles = [
    "solid", "dashed", "dashdot", "dotted"
]

plt.rcParams["axes.prop_cycle"] = plt.cycler(
    # each plotted line will have a different plotting style
    color=_colours, linestyle=_linestyles*2
)
plt.rcParams["patch.facecolor"] = _colours[0]

np.random.seed(123)  # initialise the pseudorandom number generator
```

首先，我们导入了最常用的包（连同它们通常的别名，我们稍后会讲到）。然后，我们设置了一些本人特别喜欢的额外选项。顺便提一下，第 6.4.2 节讨论了可重现伪随机数生成中的问题。

开源软件经常享有功能扩展、API 更改和错误修复。了解使用哪个版本的 Python 环境来执行本书中列出的所有代码是值得的：

```python
import sys
print(sys.version)
## 3.11.4 (main, Dec  7 2023, 15:43:41) [GCC 12.3.0]
```

下面列出了我们将依赖的包的版本。通常可以通过调用 `print(package.__version__)` 来访问此信息。

| 包 | 版本 |
|---|---|
| numpy | 1.26.3 |
| scipy | 1.11.4 |
| matplotlib | 3.8.2 |
| pandas | 2.1.4 |
| seaborn | 0.13.1 |
| sklearn (scikit-learn) (*) | 1.4.0 |
| icu (PyICU) (*) | 2.12 |
| IPython (*) | 8.20.0 |
| mplfinance (*) | 0.12.10b0 |

我们预计 99% 的代码将在（近）未来的环境版本中运行。如果勤奋的读者发现情况并非如此，为了其他学生的利益，我们非常感谢您在 https://github.com/gagolews/datawranglingpy 提交错误报告。

> **重要** 本课程中使用的所有示例数据集均可在 https://github.com/gagolews/teaching-data 下载。

**练习 1.8** *确保您知道如何从我们的教学数据仓库访问文件。选择任何文件，例如 marek 文件夹中的 nhanes_adult_female_height_2020.txt，然后单击 Raw。您被重定向到的 URL（而不是之前的那个）包含了可在 Python 会话中使用的链接。另外，请注意每个数据集都以几行注释行开头，解释其结构、变量的含义等。*

## 1.5 练习

**练习 1.9** *Jupyter 中的编辑模式和命令模式有什么区别？*

**练习 1.10** *我们如何在 Markdown 中格式化表格？如何插入图像、超链接和编号列表？*

# 2 Python 中的标量类型和控制结构

在本部分，我们介绍 Python 语言本身的基础知识。作为一个通用工具，各种支持数据整理操作的包作为第三方扩展提供。在后续章节中，基于这里讨论的概念，我们将能够相当自信地使用 numpy、scipy、matplotlib、pandas、seaborn 和其他包。

## 2.1 标量类型

标量是单个或原子值。它们的五种常见类型是：

- bool – 逻辑型，
- int, float, complex – 数值型，
- str – 字符型。

让我们详细讨论它们。

### 2.1.1 逻辑值

只有两种可能的逻辑（布尔）值：True 和 False。通过输入：

```python
True
## True
```

我们实例化了前者。除非我们陷入了下述陷阱，否则这是一个枯燥的练习。

> **重要** Python 是一种区分大小写的语言。将 “TRUE” 或 “true” 写成 “True” 是错误的。

### 2.1.2 数值

三种数值标量类型是：

- int – 整数，例如 1, -42, 1_000_000；
- float – 浮点（实）数，例如 -1.0, 3.14159, 1.23e-4；
- (*) complex – 复数，例如 1+2j。

实际上，int 和 float 类型的数字通常可以无缝互操作。我们通常不必将它们视为不同的类型。另一方面，复数在基础数据科学应用中很少使用（但请参见第 4.1.4 节）。

**练习 2.1** 1.23e-4 和 9.8e5 是科学计数法数字的例子，其中 “e” 代表 “… 乘以 10 的 … 次方”。此外，1_000_000 是 1000000 的装饰（更易于阅读）版本。使用 print 函数检查它们的值。

### 算术运算符

以下是可用的算术运算符列表：

```python
1 + 2    # addition
## 3
1 - 7    # subtraction
## -6
4 * 0.5  # multiplication
## 2.0
7 / 3    # float division (results are always of the type float)
## 2.3333333333333335
7 // 3   # integer division
## 2
7 % 3    # division remainder
# 1
2 ** 4   # exponentiation
## 16
```

这些运算符的优先级是相当可预测的¹，例如，指数运算的优先级高于乘法和除法，而乘法和除法又比加法和减法结合得更紧密。因此，

```python
1 + 2 * 3 ** 4
## 163
```

等同于 1+(2*(3**4))，并且不同于，例如 ((1+2)*3)**4)。

> **注意** 请记住，计算机的浮点运算仅精确到大约一打有效数字。因此，7/3 的结果只是近似的；因此上面的 2.3333333333333335。我们将在第 5.5.6 节讨论这个主题。

¹ https://docs.python.org/3/reference/expressions.html#operator-precedence

### 创建命名变量

可以通过 *赋值运算符* `=` 引入一个命名变量。它可以存储任意 Python 对象，我们可以在以后的任何时间回忆起它。变量名可以包含任何大小写字母、下划线和（除了开头）数字。

为了使我们的代码更容易被人类理解，最好使用不言自明的名称，例如：

```python
x = 7  # read: let `x` from now on be equal to 7 (or: `x` becomes 7)
```

“x” 是一个很好的名字：它在数学中表示 *具有普遍兴趣的东西*。让我们打印出它绑定的值：

```python
print(x)  # or just `x`
# 7
```

可以轻松地基于现有变量创建新变量：

```python
my_2nd_variable = x/3 - 2  # creates `my_2nd_variable`
print(my_2nd_variable)
## 0.33333333333333335
```

现有变量可以自由地重新绑定到任何其他值：

```python
x = x/3  # let the new `x` be equal to the old `x` (7) divided by 3
print(x)
## 2.3333333333333335
```

**练习 2.2** *定义两个命名变量 `height`（以厘米为单位）和 `weight`（以千克为单位）。计算相应的身体质量指数（BMI²）。*

**注意** (*) 增强赋值也是可用的。例如：

```python
x *= 3
print(x)
## 7.0
```

在此上下文中，上述内容等同于 `x = x*3`。换句话说，它创建了一个新对象。然而，在某些情况下，增强赋值可能会 *就地* 修改它们作用的对象；参见第 3.5 节。

### 2.1.3 字符串

字符串（`str` 类型的对象）存储文本数据。它们使用单引号或双引号创建：

² https://en.wikipedia.org/wiki/Body_mass_index

```python
print("spam, spam, #, bacon, and spam")
## spam, spam, #, bacon, and spam
print('Cześć! ¿Qué tal?')
## Cześć! ¿Qué tal?
print('"G\'day, how\'s it goin\'," he asked.\n"All good," she responded.')
## "G'day, how's it goin'," he asked.\n## "All good," she responded.
```

我们在这里看到了一些 *转义序列*³ 的例子：

- "\'" 是在单引号分隔的字符串中包含单引号的一种方式，
- "\\" 输入一个反斜杠，
- "\n" 输入一个换行符。

多行字符串使用三个单引号或双引号创建：

```python
"""
spam\spam
tasty\t"spam"
lovely\t'spam'
"""
## '\nspam\spam\ntasty\t"spam"\nlovely\t'spam'\n'
```

**练习 2.3** *对上述对象调用 print 函数，以揭示所包含转义序列的含义。*

> **重要** 许多字符串操作是可用的，例如用于格式化和模式搜索。它们在数据整理的艺术中尤其重要，因为信息通常以文本形式到达。第 14 章详细介绍了这个主题。

### F-字符串（格式化字符串字面量）

*F-字符串* 是格式化字符串字面量：

```python
x = 2
f"x is equal to {x}"
## 'x is equal to 2'
```

注意 “f” 前缀。 “{x}” 部分被替换为存储在 x 变量中的值。项目的格式可以进行微调。通常，最好查阅文档⁴ 以寻找值得注意的特性。在这里，我们只提到我们将经常引用像 “{value:width}” 和 “{value:width.precision}” 这样的占位符，用于指定数字的字段宽度和小数位数。这样，我们就能将一系列数值美观地对齐输出。

```
n = 3.14159265358979323846
e = 2.71828182845904523536
print(f"""
n    = {n:10.8f}
e    = {e:10.8f}
ne²  = {(n*e**2):10.8f}
""")
```

```
n    = 3.14159265
e    = 2.71828183
ne²  = 23.21340436
```

“10.8f”表示该值应格式化为浮点数，宽度至少为十个字符（文本列），并使用八位小数。

## 2.2 调用内置函数

我们有一些基础函数可供使用。例如，要将欧拉常数 e 四舍五入到两位小数，我们可以调用：

```
e = 2.718281828459045
round(e, 2)
```

```
2.72
```

**练习 2.4** 调用 `help("round")` 来查阅该函数的手册。注意第二个参数 `ndigits`（我们将其设置为 2）默认为 `None`。检查一下在调用时省略它会发生什么。

### 2.2.1 位置参数和关键字参数

`round` 函数有两个参数：`number` 和 `ndigits`。因此，以下调用是等效的：

```
print(
    round(e, 2),                # 两个参数按位置匹配
    round(e, ndigits=2),        # 位置参数和关键字参数
    round(number=e, ndigits=2), # 两个关键字参数
    round(ndigits=2, number=e)  # 关键字参数的顺序无关紧要
)
```

```
2.72 2.72 2.72 2.72
```

验证不允许其他调用方式（即位置匹配的参数必须列在关键字参数之前）留作练习。

### 2.2.2 模块和包

Python 模块和包（模块的集合）定义了数千个额外的函数。例如，`math` 模块提供了最常见的数学例程：

```
import math  # 必须先导入 math 模块才能使用它
print(math.log(2.718281828459045))  # 自然对数（以 e 为底）
print(math.floor(-7.33))  # 向下取整函数
print(math.sin(math.pi))  # sin(pi) 等于 0（存在微小的数值误差）
```

```
1.0
-8
1.2246467991473532e-16
```

有关可用对象的完整列表，请参阅官方文档⁵。顺便提一下，任何编程语言中的所有浮点计算都会受到舍入误差和其他不精确性的影响。这就是为什么 sin π 的结果不是精确的 0，而是非常接近的值。我们将在第 5.5.6 节详细讨论这个主题。

为了代码可读性或出于懒惰，可以为包指定别名。例如，在第 4 章中，我们将习惯于以 `np` 作为别名导入 `numpy` 包：

```
import numpy as np
```

现在，我们不必写 `numpy.random.rand()`，而是可以调用：

```
np.random.rand()  # [0.0, 1.0) 区间内的伪随机值
```

```
0.6964691855978616
```

### 2.2.3 槽位和方法

Python 是一种面向对象的编程语言。每个对象都是某个 `class`（类）的实例，我们可以通过调用 `type` 函数来揭示其名称：

```
x = 1+2j
type(x)
```

```
<class 'complex'>
```

> **重要** 类定义了两种*属性*：
> * `slots`（槽位）——关联的数据，
> * `methods`（方法）——关联的函数。

**练习 2.5** 调用 `help("complex")` 来揭示 `complex` 类定义了（除其他外）`conjugate` 方法以及 `real` 和 `imag` 槽位。

以下是我们读取两个槽位的方法：

```
print(x.real)  # 访问类 `complex` 的对象 `x` 的 `real` 槽位
print(x.imag)
```

```
1.0
2.0
```

这是一个方法调用的示例：

```
x.conjugate()  # 等效于：complex.conjugate(x)
```

```
(1-2j)
```

值得注意的是，可以通过输入 `help("complex.conjugate")`（类名-点-方法名）来访问此函数的文档。

## 2.3 控制程序流程

### 2.3.1 关系和逻辑运算符

我们有几个返回单个逻辑值的运算符：

```
1 == 1.0  # 是否相等？
2 != 3  # 是否不相等？
"spam" < "egg" # 是否小于？（按字典顺序）
```

```
True
True
False
```

更多示例：

```
math.sin(math.pi) == 0.0  # 嗯，数值误差...
abs(math.sin(math.pi)) <= 1e-9  # 是否接近 0？
```

```
False
True
```

逻辑结果可以使用 `and`（合取；用于测试两个操作数是否都为真）和 `or`（析取；用于确定是否至少有一个操作数为真）进行组合。同样，`not` 表示否定。

```
3 <= math.pi and math.pi <= 4  # 是否在 3 和 4 之间？
not (1 > 2 and 2 < 3) and not 100 <= 3
```

```
True
True
```

注意 `not 100 <= 3` 等价于 `100 > 3`。此外，根据德摩根定律，`not (1 > 2 and 2 < 3)` 为真当且仅当 `1 <= 2 or 2 >= 3` 成立。

**练习 2.6** 假设 *p*、*q*、*r* 是逻辑值，*a*、*b*、*c*、*d* 是 *float* 类型的变量，简化以下表达式：

- *not not p*，
- *not p and not q*，
- *not (not p or not q or not r)*，
- *not a == b*，
- *not (b > a and b < c)*，
- *not (a>=b and b>=c and a>=c)*，
- *(a>b and a<c) or (a<c and a>d)*。

### 2.3.2 if 语句

`if` 语句根据提供的表达式是否为真来*有条件地*执行一段代码。例如，给定某个变量：

```
x = np.random.rand()  # [0.0, 1.0) 区间内的伪随机值
```

我们可以对其小于 0.5 的情况做出热情的反应：

```
if x < 0.5: print("spam!")  # 注意测试条件后的冒号
```

实际上，我们保持了冷静（什么也没打印），因为 x 等于：

```
print(x)
```

```
0.6964691855978616
```

也可以添加多个 `elif`（else-if）部分。它们会逐一执行，直到其中一个测试成功。最后，可以包含一个可选的 `else` 部分，当所有测试条件都为假时执行。

```
if   x < 0.25: print("spam!")
elif x < 0.5:  print("ham!")    # 即 x 在 [0.25, 0.5) 区间
elif x < 0.75: print("bacon!")  # 即 x 在 [0.5, 0.75) 区间
else:          print("eggs!")   # 即 x >= 0.75
```

```
bacon!
```

注意，如果我们把第二个条件写成 `x >= 0.25` 和 `x < 0.5`，就会引入一些冗余；当考虑它时，我们已经知道 `x < 0.25`（第一个测试）*不*成立。同样，`else` 部分仅在所有测试失败时执行，在我们的情况下，当 `x < 0.25`、`x < 0.5` 和 `x < 0.75` 都不成立时，即 `x >= 0.75` 时发生。

当需要有条件地执行多条语句时，可以引入*缩进的代码块*。

```
if x >= 0.25 and x <= 0.75:
    print("bacon!")
    print("I love it!")
else:
    print("I'd rather eat spam!")
print("more spam!")  # 无论条件状态如何都会执行
```

```
bacon!
I love it!
more spam!
```

**重要** 缩进必须整洁且一致。我们建议使用*四个空格*。注意尝试执行以下代码时产生的错误类型：

```
if x < 0.5:
    print("spam!")
    print("ham!")    # :(
```

```
IndentationError: unindent does not match any outer indentation level
```

**练习 2.7** 对于给定的 BMI，打印出 WHO 定义的相应类别（低于 18.5 kg/m² 为体重过轻，最高 25.0 kg/m² 为正常范围等）。请记住，BMI 是一种简化的衡量标准。医学界和统计界都指出了其固有的局限性。阅读维基百科上的相关文章以获取更多细节（并欣赏为准备它所需的数据处理量：表格、图表、计算；当然，有了高质量的参考数据，我们很快就能执行这些操作）。

**练习 2.8** (*) 检查在互联网上（在可靠来源中）是否容易找到一些与体重研究相关的原始数据集，例如测量受试者的身高、体重、体脂和肌肉质量等。

### 2.3.3 while 循环

while 循环在给定条件为真时执行给定的语句或一系列语句。例如，这里有一个简单的模拟器，用于确定在单位区间内生成数字时，*直到*抽取出第一个*不*大于 0.01 的值需要等待多久：

```
count = 0
while np.random.rand() > 0.01:
    count = count + 1
print(count)
```

```
117
```

**练习 2.9** 使用 while 循环，确定 100 个随机生成数字的算术平均值（即这些数字的总和除以 100）。

## 2.4 定义函数

作为*代码重用*的一种手段，我们可以定义*自己的*函数。例如，下面是一个计算三个给定对象最小值（基于`<`关系）的过程：

```python
def min3(a, b, c):
    """
    A function to determine the minimum of three given inputs.

    By the way, this is a docstring (documentation string);
    call help("min3") later to view it.
    """
    if a < b:
        if a < c:
            return a
        else:
            return c
    else:
        if b < c:
            return b
        else:
            return c
```

调用示例：

```python
print(min3(10, 20, 30),
      min3(10, 30, 20),
      min3(20, 10, 30),
      min3(20, 30, 10),
      min3(30, 10, 20),
      min3(30, 20, 10))
## 10 10 10 10 10 10
```

请注意，`min3`会*返回*一个值。其产生的结果可以在后续计算中使用：

```python
x = min3(np.random.rand(), 0.5, np.random.rand())  # minimum of 3 numbers
x = round(x, 3)  # transform the result somehow
print(x)
## 0.5
```

**练习 2.10** *编写一个名为`bmi`的函数，根据给定的体重（千克）和身高（厘米）计算并返回一个人的BMI。由于为函数编写文档是良好的开发实践，请不要忘记包含文档字符串。*

可以在函数体内引入新的变量。这有助于函数执行其职责。

```python
def min3(a, b, c):
    """
    A function to determine the minimum of three given inputs
    (alternative version).
    """
    m = a  # a local (temporary/auxiliary) variable
    if b < m:
        m = b
    if c < m:  # be careful! no `else` or `elif` here - it's a separate `if`
        m = c
    return m
```

调用示例：

```python
m = 7
n = 10
o = 3
min3(m, n, o)
## 3
```

所有*局部变量*在函数调用后都会停止存在。请注意，函数内部的`m`是一个独立于全局（调用）作用域中`m`的变量。

```python
print(m)  # this is still the global `m` from before the call
# 7
```

**练习 2.11** 实现一个函数`max3`，用于确定三个给定值中的最大值。

**练习 2.12** 编写一个函数`med3`，用于定义三个给定值的中位数（介于另外两个值之间的那个值）。

**练习 2.13** (*) 编写一个函数`min4`来计算四个值中的最小值。

> **注意** *Lambda表达式*为我们提供了一种使用单行代码定义函数的简便方法。它们使用语法`lambda argument_name: return_expression`来定义。

```python
square = lambda x: x**2  # i.e., def square(x): return x**2
square(4)
## 16
```

通过lambda表达式生成的对象不必被赋予名称：它们可以保持匿名。当调用一个以另一个函数作为参数的方法时，这很有用。使用lambda，后者可以即时生成。

```python
def print_x_and_fx(x, f):
    """
    Arguments: x - some object; f - a function to be called on x
    """
    print(f"x = {x} and f(x) = {f(x)}")

print_x_and_fx(4, lambda x: x**2)
## x = 4 and f(x) = 16
print_x_and_fx(math.pi/4, lambda x: round(math.cos(x), 5))
## x = 0.7853981633974483 and f(x) = 0.70711
```

## 2.5 练习

- **练习 2.14** `import xxxxxx as x`是什么意思？
- **练习 2.15** `if`和`while`有什么区别？
- **练习 2.16** 列出本章介绍的标量类型。
- **练习 2.17** 什么是文档字符串，我们如何创建和访问它？
- **练习 2.18** 什么是关键字参数？

# 3 Python中的序列类型及其他类型

## 3.1 序列类型

*序列*对象存储可以通过索引（位置）访问的数据项。三种主要的序列类型是：列表、元组和范围。

事实上，字符串（我们通常将其视为标量）也可以被视为这一类。因此，序列对象包括以下各种类：

- 列表，
- 元组，
- 范围，以及
- 字符串。

这出乎所有人的意料。

### 3.1.1 列表

*列表*由任意的Python对象组成。可以使用独立的方括号创建：

```python
x = [True, "two", 3, [4j, 5, "six"], None]
print(x)
## [True, 'two', 3, [4j, 5, 'six'], None]
```

前面是一个示例列表，包含以下类型的对象：bool、str、int、list（是的，列表内部可以包含另一个列表）和None（None对象是唯一的此类对象，它代表空无的占位符），按此顺序排列。

> **注意** 我们在**numpy**中创建向量或在**pandas**中创建数据框列时，经常会依赖列表。此外，长度相等的列表的列表可以用来创建矩阵。

每个列表都是*可变的*。因此，其状态可以自由更改。例如，我们可以在其末尾追加一个新对象：

```python
x.append("spam")
print(x)
## [True, 'two', 3, [4j, 5, 'six'], None, 'spam']
```

对`list.append`方法的调用就地修改了x。

### 3.1.2 元组

接下来，*元组*类似于列表，但它们是*不可变的*（只读的）：一旦创建，就不能更改。

```python
("one", [], (3j, 4))
## ('one', [], (3j, 4))
```

这给了我们一个*三元组*（一个3元组），包含一个字符串、一个空列表和一个*二元组*（一个2元组）。让我们强调一下，我们可以省略圆括号，仍然得到一个元组：

```python
1, 2, 3  # the same as `(1, 2, 3)`
## (1, 2, 3)
```

还有：

```python
42,  # equivalently: `(42, )`
## (42,)
```

注意尾随的逗号；我们定义了一个*单元素元组*（一个1元组）。它与标量42或(42)不同，后者是一个`int`类型的对象。

> **注意** 在某些上下文中，拥有一个单独的数据类型来表示不可变序列是有意义的。例如，数据框的*形状*是其固有属性，不应被随意修改。如果一个表格数据集有10行5列，我们不允许用户将前者设置为15（在没有进一步假设、提供额外数据等情况下）。

在创建项目集合时，我们通常更喜欢列表，因为它们是更灵活的数据类型。然而，第3.4.2节将提到许多函数返回元组。因此，我们需要能够自信地处理它们。

### 3.1.3 范围

通过调用`range(from, to)`或`range(from, to, by)`定义的对象表示整数的算术级数。

```python
list(range(0, 5))  # i.e., range(0, 5, 1) - from 0 to 5 (exclusive) by 1
## [0, 1, 2, 3, 4]
list(range(10, 0, -1))  # from 10 to 0 (exclusive) by -1
## [10, 9, 8, 7, 6, 5, 4, 3, 2, 1]
```

我们将两个范围转换为普通列表，否则它们的显示效果并不特别显著。让我们指出，最右边的边界（to）是*排他的*，并且by默认为1。

### 3.1.4 字符串（再次）

回想一下，我们已经在第2.1.3节讨论过字符串。

```python
print("lovely\nspam")
## lovely
## spam
```

字符串通常被视为标量（原子实体，即：一个字符串作为一个整体）。然而，我们很快就会发现，它们的单个字符也可以通过索引访问。此外，第14章将讨论对字符串*部分*的大量操作。

## 3.2 使用序列

### 3.2.1 提取元素

*索引*运算符`[...]`可以应用于任何序列对象，以提取由单个整数指定的位置的元素。

```python
x = ["one", "two", "three", "four", "five"]
x[0]  # the first element
## 'one'
x[1]  # the second element
## 'two'
x[len(x)-1]  # the last element
## 'five'
```

有效的索引是0, 1, ..., n - 2, n - 1，其中n是序列的长度（大小），可以通过调用`len`获取。

> **重要** 将索引视为从序列开始处的距离。例如，x[3]表示“距离开头三个项目”，即第四个元素。

负索引从末尾开始计数：

```python
x[-1]  # the last element (ultimate)
## 'five'
x[-2]  # the next to last (the last but one, penultimate)
## 'four'
x[-len(x)]  # the first element
## 'one'
```

索引运算符可以应用于任何序列对象：

```python
"string"[3]
## 'i'
```

更多示例：

```python
range(0, 10)[-1]  # the last item in an arithmetic progression
## 9
(1, )[0]  # extract from a 1-tuple
# 1
```

> **重要** 同一个“东西”在不同的上下文中可能有不同的含义。因此，我们必须始终保持警惕。

例如，原始方括号用于创建列表（例如，[1, 2, 3]），而它们在序列对象之后的出现表示某种形式的索引（例如，x[1]甚至[1, 2, 3][1]）。类似地，(1, 2)创建一个2元组，而f(1, 2)表示调用一个带有两个参数的函数f。

### 3.2.2 切片

我们还可以使用形式为from:to或from:to:by的切片来选择给定序列的子序列。切片类似于范围，但`:`只能在方括号内使用。

```python
x = ["one", "two", "three", "four", "five"]
x[1:4]  # from the second to the fifth (exclusive)
## ['two', 'three', 'four']
x[-1:0:-2]  # from the last to first (exclusive) by every second backwards
## ['five', 'three']
```

事实上，切片的from和to部分是可选的。省略时，它们默认为序列的边界之一。

```python
x[3:]  # from the third element to the end
## ['four', 'five']
x[:2]  # the first two
## ['one', 'two']
x[:0]  # none (the first zero)
## []
x[::2]  # every second element from the start
```

### 3.2.3 修改可变序列的元素

列表是*可变的*：其状态可以改变。索引运算符可以替换给定索引处的元素。

```python
x = ["one", "two", "three", "four", "five"]
x[0] = "spam"  # replace the first element
x[-3:] = ["bacon", "eggs"]  # replace last three with given two
print(x)
## ['spam', 'two', 'bacon', 'eggs']
```

**练习 3.1** 有不少方法可以修改列表元素：不仅包括前面提到的 `append`，还有 `insert`、`remove`、`pop` 等。调用 `help("list")`，阅读它们的描述，并在一些示例列表上调用它们。

**练习 3.2** 验证类似的操作无法在元组、范围和字符串上执行。换句话说，检查这些类型是否是不可变的。

### 3.2.4 搜索特定元素

`in` 运算符及其否定形式 `not in` 用于确定一个元素是否存在于给定序列中：

```python
7 in range(0, 10)
## True
[2, 3] in [1, [2, 3], [4, 5, 6]]
## True
```

对于字符串，`in` 测试一个字符串是否包含特定的*子字符串*：

```python
"spam" in "lovely spams"
## True
```

**练习 3.3** *在 `list` 和其他类的文档中，查看 `count` 和 `index` 方法。*

### 3.2.5 算术运算符

某些算术运算符对于特定的序列类型被*重载*了。然而，它们与用于整数和浮点数的含义不同。特别是，`+` 用于连接（拼接）字符串、列表和元组：

```python
"spam" + " " + "bacon"
## 'spam bacon'
[1, 2, 3] + [4]
## [1, 2, 3, 4]
```

此外，`*` 用于复制（循环）给定的序列：

```python
"spam" * 3
## 'spamspamspam'
(1, 2) * 4
## (1, 2, 1, 2, 1, 2, 1, 2)
```

在每种情况下，都返回了一个新对象。

## 3.3 字典

字典是键值对的集合，其中值（任何 Python 对象）可以通过键（通常是¹ 一个字符串）来访问。换句话说，它们将键映射到值。

¹ 总体而言，*可哈希的*数据类型可以用作字典键，例如整数、浮点数、字符串、元组和范围；参见 `hash`。要求可哈希对象是不可变的。

```python
x = {
    "a": [1, 2, 3],
    "b": 7,
    "z": "spam!"
}
print(x)
## {'a': [1, 2, 3], 'b': 7, 'z': 'spam!'}
```

我们也可以使用 `dict` 函数创建一个具有字符串键的字典，该函数接受任何关键字参数：

```python
dict(a=[1, 2, 3], b=7, z="spam!")
## {'a': [1, 2, 3], 'b': 7, 'z': 'spam!'}
```

索引运算符从字典中提取一个特定的元素，该元素由给定的键唯一标识：

```python
x["a"]
## [1, 2, 3]
```

在这种情况下，`x[0]` 是无效的并会引发错误：字典不是序列类型的对象；键 0 在 x 中不存在。如果我们不确定是否定义了特定的键，可以使用 `in` 运算符：

```python
"a" in x, 0 not in x, "z" in x, "w" in x  # a tuple of four tests' results
## (True, True, True, False)
```

还有一个名为 `get` 的方法，它返回与给定键关联的元素，或者在键不匹配时返回其他内容（默认情况下是 None）：

```python
x.get("a")
## [1, 2, 3]
x.get("c")  # if missing, returns None by default
x.get("c") is None  # indeed
## True
x.get("c", "unknown")
## 'unknown'
```

我们也可以使用索引运算符向字典添加新元素：

```python
x["f"] = "more spam!"
print(x)
## {'a': [1, 2, 3], 'b': 7, 'z': 'spam!', 'f': 'more spam!'}
```

**示例 3.4** (*) 在实践中，我们经常以 Python 字典的形式导入 JSON 文件（这是互联网上流行的数据交换格式）。让我们简要演示一下：

```python
import requests
x = requests.get("https://api.github.com/users/gagolews/starred").json()
```

现在 x 是一个字典序列，提供了关于本人在 GitHub 上加星标仓库的信息。作为练习，鼓励读者检查其结构。

## 3.4 可迭代类型

我们在这里讨论的所有对象都是*可迭代的*。换句话说，我们可以遍历其中包含的每个元素。特别是，**list** 和 **tuple** *函数*接受任何可迭代对象并将其转换为相应类型的序列。例如：

```python
list("spam")
## ['s', 'p', 'a', 'm']
tuple(range(0, 10, 2))
## (0, 2, 4, 6, 8)
list({ "a": 1, "b": ["spam", "bacon", "spam"] })
## ['a', 'b']
```

**练习 3.5** 查看 **list** 类的 **extend** 方法的文档。手册页面表明此操作接受任何可迭代对象。用列表、元组、范围和字符串作为输入，看看会发生什么。

可迭代对象的概念至关重要，因为它们出现在许多上下文中。还存在许多其他可迭代类型，例如非序列类型：我们无法使用索引运算符随机访问它们的元素。

**练习 3.6** (*) 查看 **enumerate**、**zip** 和 **reversed** 函数以及它们返回什么样的可迭代对象。

### 3.4.1 for 循环

**for** 循环允许对可迭代对象中的每个元素执行特定操作。例如，我们可以按如下方式访问列表中的连续项：

```python
x = [1, "two", ["three", 3j, 3], False]  # some iterable object
for el in x:   # for each element in `x`, let's call it `el`...
    print(el)  # ... do something on `el`
# 1
## two
## ['three', 3j, 3]
## False
```

另一种常见的模式是通过元素索引遍历序列对象：

```python
for i in range(len(x)):  # for i = 0, 1, ..., len(x)-1
    print(i, x[i], sep=": ")  # sep (label separator) defaults to " "
## 0: 1
## 1: two
## 2: ['three', 3j, 3]
## 3: False
```

**示例 3.7** 让我们计算两个等长向量的逐元素乘积，即它们对应元素的乘积：

```python
x = [1, 2, 3, 4, 5]  # for testing
y = [1, 10, 100, 1000, 10000]  # just a test
z = []  # result list - start with an empty one
for i in range(len(x)):
    tmp = x[i] * y[i]
    print(f"The product of {x[i]:6} and {y[i]:6} is {tmp:6}")
    z.append(tmp)
## The product of      1 and      1 is      1
## The product of      2 and     10 is     20
## The product of      3 and    100 is    300
## The product of      4 and   1000 is   4000
## The product of      5 and  10000 is  50000
```

这些项目借助字符串格式化进行了打印；参见第 2.1.3 节。以下是结果列表：

```python
print(z)
## [1, 20, 300, 4000, 50000]
```

**示例 3.8** 字典可用于重新编码标签列表：

```python
map = dict(  # from=to
    apple="red",
    pear="yellow",
    kiwi="green",
)
```

现在：

```python
x = ["apple", "pear", "apple", "kiwi", "apple", "kiwi"]
recoded_x = []
for fruit in x:
    recoded_x.append(map[fruit])  # or, e.g., map.get(fruit, "unknown")

print(recoded_x)
## ['red', 'yellow', 'red', 'green', 'red', 'green']
```

**练习 3.9** 这是一个确定给定可迭代对象最小值的函数（与内置的 `min` 函数比较，参见 `help("min")`）。

```python
import math
def mymin(x):
    """
    Fetches the smallest element in an iterable object x.
    We assume that x consists of numbers only.
    """
    curmin = math.inf  # infinity is greater than any other number
    for e in x:
        if e < curmin:
            curmin = e  # a better candidate for the minimum
    return curmin

mymin([0, 5, -1, 100])
## -1
mymin(range(5, 0, -1))
# 1
mymin((1,))
# 1
```

注意，由于使用了 math.inf，该函数假设 x 中的所有元素都是数字。重写它，使其在字符串列表等情况下也能正确工作。

**练习 3.10** 编写内置 max、sum、any 和 all 函数的基本版本（使用 for 循环）。

**练习 3.11** (*) glob 模块中的 glob 函数列出给定目录中所有名称匹配特定通配符的文件，例如 glob.glob("~/Music/*.mp3") 给出当前用户主目录中的 MP3 文件列表；参见第 13.6.1 节。此外，os.path 模块中的 getsize 返回文件的大小（以字节为单位）。编写一个函数来确定给定目录中所有文件的总大小。

### 3.4.2 元组赋值

我们可以使用语法 tuple_of_ids = iterable_object 在一行代码中创建多个变量，这会将赋值运算符右侧的可迭代对象解包：

```python
a, b, c = [1, "two", [3, 3j, "three"]]
print(a)
# 1
print(b)
## two
print(c)
## [3, 3j, 'three']
```

这在需要交换两个元素时很有用：

```python
a, b = 1, 2  # the same as (a, b) = (1, 2) - parentheses are optional
a, b = b, a  # swap a and b
```

print(a)
## 2
print(b)
# 1

另一个用例是当我们获取返回多个对象的函数的输出时。例如，稍后我们将学习 `numpy.unique`，它（取决于传递的参数）可能返回一个数组的元组：

```python
import numpy as np
result = np.unique([1, 2, 1, 2, 1, 1, 3, 2, 1], return_counts=True)
print(result)
## (array([1, 2, 3]), array([5, 3, 1]))
```

这是一个长度为二的元组，可以通过以下方式验证²：

```python
type(result), len(result)
## (<class 'tuple'>, 2)
```

现在，与其这样写：

```python
values = result[0]
counts = result[1]
```

我们可以这样写：

```python
values, counts = np.unique([1, 2, 1, 2, 1, 1, 3, 2, 1], return_counts=True)
```

这给出了两个独立的变量，每个变量存储一个不同的数组：

```python
print(values)
## [1 2 3]
print(counts)
## [5 3 1]
```

如果我们只对第二项感兴趣，可以这样写：

```python
counts = np.unique([1, 2, 1, 2, 1, 1, 3, 2, 1], return_counts=True)[1]
print(counts)
## [5 3 1]
```

因为元组是一个顺序对象。

**示例 3.12.** (*) *`dict.items` 方法生成一个可迭代对象，可用于遍历所有（键，值）对：*

> ² 我们本应仅通过查看结果就能判断出来：注意圆括号和由逗号分隔的两个对象。

```python
x = { "a": 1, "b": ["spam", "bacon", "spam"] }
print(list(x.items()))  # 仅作演示
## [('a', 1), ('b', ['spam', 'bacon', 'spam'])]
```

因此，我们可以在如下场景中利用元组赋值：

```python
for k, v in x.items():  # 或者：for (k, v) in x.items()...
    print(k, v, sep=": ")
## a: 1
## b: ['spam', 'bacon', 'spam']
```

注意 (**) 如果要解包的值多于标识符的数量，我们可以在赋值运算符左侧的元组标识符中使用像 `*name` 这样的记法。这个占位符会以列表的形式收集所有剩余的对象：

```python
for a, b, *c, d in [range(4), range(10), range(3)]:
    print(a, b, c, d, sep="; ")
## 0; 1; [2]; 3
## 0; 1; [2, 3, 4, 5, 6, 7, 8]; 9
## 0; 1; []; 2
```

### 3.4.3 参数解包 (*)

有时我们需要用许多参数调用一个函数，或者用相似的参数调用一系列函数，例如，当使用相同的绘图样式（如颜色、形状、字体）绘制多个对象时。在这种情况下，在实际调用之前预先准备要作为输入传递的数据可能很方便。

考虑一个接受四个参数并直接打印它们的函数：

```python
def test(a, b, c, d):
    "It is just a test - print the given arguments"
    print("a = ", a, ", b = ", b, ", c = ", c, ", d = ", d, sep="")
```

需要按位置匹配的参数可以包装在任何可迭代对象中，然后使用星号运算符解包：

```python
args = [1, 2, 3, 4]  # 仅作示例
test(*args)  # 就像 test(1, 2, 3, 4)
## a = 1, b = 2, c = 3, d = 4
```

关键字参数可以包装在字典中，并使用双星号解包：

```python
kwargs = dict(a=1, c=3, d=4, b=2)
test(**kwargs)
## a = 1, b = 2, c = 3, d = 4
```

解包可以交织使用。因此，以下调用是等效的：

```python
test(1, *range(2, 4), 4)
## a = 1, b = 2, c = 3, d = 4
test(1, **dict(d=4, c=3, b=2))
## a = 1, b = 2, c = 3, d = 4
test(*range(1, 3), **dict(d=4, c=3))
## a = 1, b = 2, c = 3, d = 4
```

### 3.4.4 可变参数：*args 和 **kwargs (*)

我们也可以通过在参数列表中包含 `*args` 或 `**kwargs`（这些是约定俗成的名称）来构造一个接受任意数量位置参数或关键字参数的函数：

```python
def test(a, b, *args, **kwargs):
    "simply prints the arguments passed"
    print(
        "a = ", a, ", b = ", b,
        ", args = ", args, ", kwargs = ", kwargs, sep=""
    )
```

例如：

```python
test(1, 2, 3, 4, 5, spam=6, eggs=7)
## a = 1, b = 2, args = (3, 4, 5), kwargs = {'spam': 6, 'eggs': 7}
```

我们看到 `*args` 将所有按位置匹配的参数（除了明确设置的 `a` 和 `b`）收集到一个元组中。另一方面，`**kwargs` 是一个字典，存储所有未在函数参数列表中提及的关键字参数。

> 练习 3.13 我们会不时在各种上下文中遇到 `*args` 和 `**kwargs`。研究 `matplotlib.pyplot.plot` 使用它们的目的（通过调用 `help(plt.plot)`）。

## 3.5 对象引用与复制 (*)

### 3.5.1 复制引用

始终牢记这一点很重要：当编写

```python
x = [1, 2, 3]
y = x
```

时，赋值运算符*不会*创建 `x` 的副本；`x` 和 `y` 都指向计算机内存中的同一个对象。

> **重要** 如果 `x` 是可变的，对其所做的任何更改都会影响 `y`（因为，再次强调，它们是访问*同一个*对象的两种不同方式）。这对于 **numpy** 数组和 **pandas** 数据帧也是如此。

例如：

```python
x.append(4)
print(y)
## [1, 2, 3, 4]
```

### 3.5.2 按赋值传递

参数也是*按赋值*传递给函数的。换句话说，它们的行为就像使用了 `=` 一样：我们得到的是对现有对象的另一个引用。

```python
def myadd(z, i):
    z.append(i)
```

现在：

```python
myadd(x, 5)
myadd(y, 6)
print(x)
## [1, 2, 3, 4, 5, 6]
```

### 3.5.3 对象复制

如果我们发现上述行为不可取，我们总是可以复制一个易变对象。通常，可变类型都配备有相关的方法：

```python
x = [1, 2, 3]
y = x.copy()
x.append(4)
print(y)
## [1, 2, 3]
```

这没有改变 `y` 所引用的对象，因为它现在是一个不同的实体。

### 3.5.4 就地修改还是返回修改后的副本？

我们现在知道，我们*可以*拥有改变给定对象状态的函数或方法。因此，对于我们应用的所有函数，阅读它们的文档以确定它们是*就地*修改输入还是返回一个全新的对象，这一点很重要。

特别是，**sorted** 函数返回一个可迭代对象的排序版本：

```python
x = [5, 3, 2, 4, 1]
print(sorted(x))  # 返回 x 的排序副本（不改变 x）
## [1, 2, 3, 4, 5]
print(x)  # 未改变
## [5, 3, 2, 4, 1]
```

**list.sort** 方法就地修改它所应用的对象：

```python
x = [5, 3, 2, 4, 1]
x.sort()  # 就地修改 x，不返回任何内容
print(x)
## [1, 2, 3, 4, 5]
```

此外，**random.shuffle** 是一个*函数*（不是方法），它改变参数的状态：

```python
x = [5, 3, 2, 4, 1]
import random
random.shuffle(x)  # 就地修改 x，不返回任何内容
print(x)
## [2, 1, 4, 3, 5]
```

稍后我们将学习 **pandas** 中的 Series 类，它表示数据帧的列。它有 **sort_values** 方法，默认情况下，返回其作用对象的排序副本：

```python
import pandas as pd
x = pd.Series([5, 3, 2, 4, 1])
print(list(x.sort_values()))  # inplace=False
## [1, 2, 3, 4, 5]
print(list(x))  # 未改变
## [5, 3, 2, 4, 1]
```

然而，这种行为可以改变：

```python
x = pd.Series([5, 3, 2, 4, 1])
x.sort_values(inplace=True)  # 注意现在的参数
print(list(x))  # 已改变
## [1, 2, 3, 4, 5]
```

**重要** 我们始终建议研究我们调用的每个函数的官方³文档。尽管肯定会有一些模式出现（例如：一个方法更*可能*就地修改对象，而类似的独立函数将返回一个副本），但最终，函数的开发者如果认为更合理或更方便，可以自由地提出一些例外情况。

### 3.6 延伸阅读

我们对 Python 语言的概述绝非详尽无遗。尽管如此，它从数据处理的角度触及了最重要的主题。

我们将在本课程后面提到一些额外的标准库特性：第 5.5.7 节的列表推导式，第 13.6.3 节的异常处理，第 13.6.4 节的文件连接，第 14.3.1 节的字符串格式化，第 14.4 节的正则表达式模式搜索等。

我们特意决定*不*介绍一些我们完全可以不用的语言构造（例如，**for** 和 **while** 循环上的 **else** 子句，**match** 语句），或者对于入门课程来说可能过于技术性的构造（**yield**、**iter** 和 **next**、集合、名称绑定作用域、对象的深拷贝、定义新类、运算符重载、函数工厂和闭包）。

此外，我们跳过了那些与我们即将使用的第三方包配合不佳的构造（例如，如果涉及的三个变量是长度大于一的 **numpy** 向量，像 `x < y < z` 这样的记法是无效的）。

引入这些简化是为了让学生不至于不堪重负。我们强烈主张软件开发中的极简主义。Python 是众多可能用于实践数据科学的编程环境之一的基础。从长远来看，最好专注于培养最*可迁移*的技能，因为其他软件解决方案可能无法享受 Python 的所有语法糖，反之亦然。

鼓励读者至少浏览以下官方 Python 3 教程⁴的章节：

- 3. Python 非正式简介⁵,
- 4. 更多控制流工具⁶,
- 5. 数据结构⁷.

³ 而不是互联网上某个显示大量广告的随机教程。
⁴ https://docs.python.org/3/tutorial/index.html
⁵ https://docs.python.org/3/tutorial/introduction.html
⁶ https://docs.python.org/3/tutorial/controlflow.html
⁷ https://docs.python.org/3/tutorial/datastructures.html

## 3.7 练习

**练习 3.14** *列出我们介绍过的顺序对象。*

**练习 3.15** *每个可迭代对象都是顺序对象吗？*

**练习 3.16** *`dict` 是顺序类型的实例吗？*

**练习 3.17** *字符串和列表上的 `+` 和 `*` 运算有什么含义？*

**练习 3.18** *给定一个由数值标量组成的列表 `x`，我们如何创建一个相同长度的新列表，其中包含原列表所有元素的平方？*

**练习 3.19** *(*) 我们如何进行对象复制，以及何时应该这样做？*

**练习 3.20** *当 `x` 是一个顺序对象时，`x[0]`、`x[1]`、`x[:0]` 和 `x[:1]` 之间有什么区别？*

# 第二部分

# 一维数据

# 4
一维数值数据及其经验分布

我们的数据处理之旅始于我们获得大量代表某些测量值的数据点，例如来自某些工业传感器的读数、医疗诊所患者的体征测量值、员工的薪水、城市的规模等等。

例如，考虑美国疾病控制与预防中心进行的名为“国家健康与营养检查调查”（NHANES$^1$）的纵向研究中成年女性的身高（以厘米为单位）。

```
heights = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/nhanes_adult_female_height_2020.txt")
```

让我们预览一些观测值：

```
heights[:6]  # 前六个值
## array([160.2, 152.7, 161.2, 157.4, 154.6, 144.7])
```

这是一个*定量*（数值）数据的例子。它们以一系列数字的形式呈现。对它们应用各种数学运算是有意义的，包括减法、除法、取对数、比较等等。

最重要的是，这里所有的观测值都是*相互独立*的。每个值代表一个不同的人。我们的数据样本由实数线上的 4221 个点组成：一个*点集*，其实际顺序并不重要。我们在图 4.1 中描绘了它们。然而，我们看到仅仅查看*原始*数字本身并不能告诉我们任何信息。它们太多了。

这就是为什么我们有兴趣研究大量能够揭示数字背后现实的方法。例如，检查它们的分布。

$^1$ https://wwwn.cdc.gov/nchs/nhanes/search/datapage.aspx

![](img/b42e1a7cd7379b89aa232eff22c40592_67_0.png)

图 4.1。身高数据集由实数线上的独立点组成。我们仅为了戏剧效果在 y 轴上添加了一些抖动。

## 4.1 在 numpy 中创建向量

在本章中，我们介绍创建 numpy 向量的基本方法，这是一种用于存储和操作数值数据的高效数据结构。

numpy² [46] 是由 Travis Oliphant 和其他开发者于 2005 年编写的用于数值计算的开源附加组件。然而，该项目有着更长的历史³，并且站在许多巨人的肩膀上（例如，来自 APL 和 Fortran 语言的概念）。

numpy 实现了类似于 R、S、GNU Octave、Scilab、Julia、Perl（通过 Perl Data Language）以及一些数值分析库（如 LAPACK、GNU GSL 等）中可用的多维数组。

本书讨论的许多其他 Python 包都构建在 numpy 之上，包括：scipy [94]、pandas [64] 和 scikit-learn [73]。这就是为什么我们将如此详细地研究它。特别是，我们关于向量的任何知识都将完美地转移到处理数据框⁴中的列的情况。

通常使用 np 别名导入 numpy 包：

```
import numpy as np
```

我们的代码现在可以将其中定义的对象称为 np.spam、np.bacon 或 np.spam。

### 4.1.1 枚举元素

创建向量的一种方法是调用 numpy.array 函数：

```
x = np.array([10, 20, 30, 40, 50, 60])
x
## array([10, 20, 30, 40, 50, 60])
```

这里，向量元素是通过一个普通列表指定的。范围（ranges）和元组（tuples）也可以用作内容提供者。鼓励认真的读者现在自己检查一下。

长度（大小）为 n 的向量通常用于表示 n 维空间中的一个点（例如，地球上某个位置的 GPS 坐标假设 n = 2）或某个一维量的 n 次读数（例如，n 个人的记录身高）。上述长度可以使用前面提到的 len 函数读取：

```
len(x)
## 6
```

向量是一个一维数组。因此，它的形状存储为一个长度为 1 的元组（维度数通过查询 x.ndim 给出）。

```
x.shape
## (6,)
```

因此，我们也可以通过访问 x.shape[0] 来获取其长度。顺便提一下，矩阵——第 7 章讨论的二维数组——的形状将类似于（行数，列数）。

> **重要** 回想一下，Python 列表，例如 [1, 2, 3]，表示任何类型对象的简单序列。它们的用例非常广泛，这既是优点，也是相当相反的一点。numpy 中的向量就像列表，但更加强大。它们在科学计算中很强大，因为其底层假设是它们存储的每个对象都是相同类型⁵。在大多数情况下，我们将处理逻辑值、整数和浮点数的向量。因此，可以定义大量

⁵ (*) 向量在 C 编程语言中可以直接表示为简单数组，numpy 方法就是用 C 编写的。只要我们依赖于将它们作为整体处理的函数，向量上的操作就非常快。具有其他一些低级语言背景的读者需要改掉使用 for 循环处理单个元素的习惯。

用于执行最流行数学运算的方法。

因此，上面我们创建了一个整数序列：

```
x.dtype  # 数据类型
## dtype('int64')
```

为了表明其他元素类型也是可用的，我们可以将其转换为元素类型为 float 的向量：

```
x.astype(float)  # 或 np.array(x, dtype=float)
## array([10., 20., 30., 40., 50., 60.])
```

让我们强调一下，这个向量的打印方式与其基于 int 的对应物不同：注意小数分隔符。此外：

```
np.array([True, False, False, True])
## array([ True, False, False,  True])
```

给出一个逻辑向量，因为数组构造函数检测到所有元素的公共类型是 bool。同样：

```
np.array(["spam", "spam", "bacon", "spam"])
## array(['spam', 'spam', 'bacon', 'spam'], dtype='<U5')
```

生成一个 Unicode 字符串数组（即能够存储任何字母表中的任何字符、表情符号、数学符号等），每个字符串长度不超过五个⁶个码点。

### 4.1.2 算术级数

numpy 的 arange 类似于内置的 range 函数，但输出一个向量：

```
np.arange(0, 10, 2)  # 从 0 到 10（不包括），步长为 2
## array([0, 2, 4, 6, 8])
```

numpy.linspace 在给定区间内创建线性尺度上等距点的序列：

```
np.linspace(0, 1, 5)  # 从 0 到 1（包括），5 个等距值
## array([0.  , 0.25, 0.5 , 0.75, 1.  ])
```

练习 4.1 调用 help(np.linspace) 或 help("numpy.linspace") 来研究 endpoint 参数的含义。在 numpy 项目的网站⁷上找到相同的文档页面。另一种方法是使用你最喜欢的搜索引擎，如 DuckDuckGo，并查询 "linspace site:numpy.org⁸"。始终记住从第一手来源收集信息。你应该成为这个页面（以及类似页面）的常客。特别是，建议不时查看 https://numpy.org/news 上的重大更新。

### 4.1.3 重复值

numpy.repeat 将*每个*给定值重复指定次数：

```
np.repeat(3, 6)  # 六个 3
## array([3, 3, 3, 3, 3, 3])
np.repeat([1, 2], 3)  # 三个 1，三个 2
## array([1, 1, 1, 2, 2, 2])
np.repeat([1, 2], [3, 5])  # 三个 1，五个 2
## array([1, 1, 1, 2, 2, 2, 2, 2])
```

在最后一种情况下，作为第一个参数传递的列表中的每个元素都根据第二个参数定义的*相应*次数重复。

另一方面，numpy.tile 以*循环*方式重复整个序列：

```
np.tile([1, 2], 3)  # 将 [1, 2] 重复三次
## array([1, 2, 1, 2, 1, 2])
```

注意上述结果与 numpy.repeat([1, 2], 3) 结果之间的区别。另见⁹ numpy.zeros 和 numpy.ones，它们是上述函数的一些特化版本。

### 4.1.4 numpy.r_[*]

numpy.r_ 提供了创建向量的最灵活方式，涉及上述许多场景，尽管其语法有些奇特。例如：

```
np.r_[1, 2, 3, np.nan, 5, np.inf]
## array([ 1., 2., 3., nan, 5., inf])
```

这里，nan 代表*非数字*，用作缺失值（在第 15.1 节讨论）或*错误*结果的占位符，例如实数域中 -1 的平方根。另一方面，inf 对象表示*无穷大*，∞。我们可以将其视为一个太大而无法在浮点数集合中表示的值。

我们看到 numpy.r_ 使用方括号而不是圆括号。这是明智的，因为我们在第 3.2.2 节中提到过，切片（`:`）不能在它们之外使用。因此：

> ⁸ DuckDuckGo 也支持*搜索快捷方式*，如 "!numpy linspace"。它们会自动将我们重定向到官方文档。
⁹ 当我们写“另见”时，意思是这是给读者的一个练习（规则 #3），在这种情况下：在官方文档中查找某些内容。

`np.r_[0:10:2]`  # 类似于 `np.arange(0, 10, 2)`
## array([0, 2, 4, 6, 8])

此外，它还接受以下语法糖：

```
np.r_[0:1:5j]  # 类似于 np.linspace(0, 1, 5)
## array([0.  , 0.25, 0.5 , 0.75, 1.  ])
```

这里，`5j` 并没有其字面意义（一个复数）。根据一种任意的约定，并且仅在此上下文中，它指定了要生成的序列的输出长度。NumPy 的作者们能这样做吗？嗯，他们能，而且他们确实这么做了。故事到此结束。

我们还可以将多种类型的序列组合成一个：

```
np.r_[1, 2, [3]*2, 0:3, 0:3:3j]
## array([1. , 2. , 3. , 3. , 0. , 1. , 2. , 0. , 1.5, 3. ])
```

### 4.1.5 生成伪随机变量

自动附加的 `numpy.random` 模块定义了许多生成伪随机数的函数。我们将在第 6.4 节讨论使用“伪”前缀的原因，因此现在我们只关注一种从单位区间上的均匀分布中抽样的方法：

```
np.random.rand(5)  # 五个在 [0, 1] 中的伪随机观测值
## array([0.49340194, 0.41614605, 0.69780667, 0.45278338, 0.84061215])
```

以及从给定集合中有放回地选取几个值（允许多次选择相同的值）：

```
np.random.choice(np.arange(1, 10), 20)  # replace=True
## array([7, 7, 4, 6, 6, 2, 1, 7, 2, 1, 8, 9, 5, 5, 9, 8, 1, 2, 6, 6])
```

### 4.1.6 从文件加载数据

我们通常使用 `pandas.read_csv` 读取整个异构表格数据集，这将是我们在第 10 章讨论的主题。不过，值得了解的是，使用 `numpy.genfromtxt` 可以从文本文件（例如 CSV）中高效地读取元素类型相同的数组。本章开头的代码块就是一个例子。

**练习 4.2** 直接从 GitHub 读取 `population_largest_cities_unnamed` 数据集（点击 Raw 以访问其内容，并使用你重定向到的 URL，而不是原始 URL）。

## 4.2 一些数学符号

在数学上，我们将一个数字序列表示为：
$$\boldsymbol{x} = (x_1, x_2, \dots, x_n),$$
其中 $x_i$ 是其第 $i$ 个元素，$n$ 是其长度（大小）。使用编程语法，$x_i$ 是 `x[i-1]`（因为第一个元素在索引 0 处），而 $n$ 对应于 `len(x)` 或等效地，`x.shape[0]`。

粗体（希望清晰可见）是为了强调 $\boldsymbol{x}$ 不是一个原子实体（$x$），而是一个项目的集合。为了简洁，我们可以不写“令 $\boldsymbol{x}$ 是一个长度为 $n$ 的实数值序列”，而陈述“令 $\boldsymbol{x} \in \mathbb{R}^n$”。这里：

- “$\in$”符号代表“属于”或“是……的成员”，
- $\mathbb{R}$ 表示实数集（包括 0、$-358745.2394$、42 和 $\pi$ 等在内的不可数多个数），以及
- $\mathbb{R}^n$ 是长度为 $n$ 的实数值序列的集合（即一次考虑 $n$ 个这样的数）；例如，$\mathbb{R}^2$ 包括像 $(1, 2)$、$(\pi/3, \sqrt{2}/2)$ 和 $(1/3, 10^3)$ 这样的数对。

总的来说，如果 $\boldsymbol{x} \in \mathbb{R}^n$，那么我们通常说 $\boldsymbol{x}$ 是一个 *$n$ 个数的序列*，一个 *（数值）$n$ 元组*，一个 *$n$ 维实向量*，一个 *$n$ 维实空间中的点*，或者一个 *实 $n$ 空间的元素*，等等。在许多上下文中，它们是同义的（尽管在数学上，细节决定成败）。

> **注意** 数学符号在 $\boldsymbol{x}$ 可以是任何东西的意义上是令人愉悦的 *抽象*（通用）的，例如，家庭收入数据、某个国家最大城市的人口规模，或某些纵向研究参与者的身高。乍一看，这种对所谓 *现实世界* 中对象的表示可能显得过于简单，特别是如果我们希望存储关于非常复杂实体的信息。尽管如此，在大多数情况下，将它们表示为 *向量*（即建立一组在当前任务中最好地描述它们的数值属性）不仅是自然的，而且对于实现我们的任何目标都是完全足够的。

**练习 4.3** *考虑以下问题：*

- 你将如何表示医疗诊所中的患者（目的是进行营养学和运动科学的研究）？
- 你将如何表示保险公司数据库中的汽车（以确定驾驶员每年应为强制保险支付多少费用）？
- 你将如何表示大学中的学生（以授予他们奖学金）？

在每种情况下，列出几个最能描述当前现实的数值特征。顺便提一下，描述性（分类、定性）标签总是可以编码为数字，例如，*女性* = 1，*男性* = 2，但这将是 *第 11 章* 的主题。

我们用 $x_{(i)}$（注意括号$^{11}$）表示第 $i$ 个 *顺序统计量*，即 $\boldsymbol{x}$ 中第 $i$ 小的值。特别地，$x_{(1)}$ 是样本最小值，$x_{(n)}$ 是最大值。以下是 Python 中的相同操作：

```
x = np.array([5, 4, 2, 1, 3])  # 只是一个例子
x_sorted = np.sort(x)
x_sorted[0], x_sorted[-1]  # 最小值和最大值
## (1, 5)
```

为了避免符号混乱，在某些公式中（例如，在第 5.1.1 节中第 7 类分位数的定义中），我们将假设 $x_{(0)}$ 与 $x_{(1)}$ 相同，而 $x_{(n+1)}$ 等同于 $x_{(n)}$。

## 4.3 用直方图检查数据分布

*直方图* 是描绘数据样本经验分布最直观的工具之一。我们将使用经典的绘图库 `matplotlib`$^{12}$ [52]（最初由 John D. Hunter 开发）来绘制它们。让我们使用其传统别名导入它：

```
import matplotlib.pyplot as plt
```

### 4.3.1 身高：钟形分布

让我们绘制身高数据集的直方图；参见图 4.2。

```
counts, bins, __not_important = plt.hist(heights, bins=11,
    color="lightgray", edgecolor="black")
plt.ylabel("Count")
plt.show()
```

数据被分成 11 个箱。然后，它们被绘制出来，使得条形的高度与落入这 11 个区间中每个区间的观测值数量成正比。这些箱是不重叠的、彼此相邻的，并且长度相等。我们可以通过查看每个矩形条的底部来读取它们的坐标。例如，大约有 1200 个观测值落入区间 [158, 163]（或多或少），大约 400 个落入 [168, 173]（大约）。为了获得更精确的信息，我们可以查询返回对象：

```
bins  # 12 个区间边界；给出 11 个箱
## array([131.1       , 136.39090909, 141.68181818, 146.97272727,
##        152.26363636, 157.55454545, 162.84545455, 168.13636364,
## 173.42727273, 178.71818182, 184.00909091, 189.3 ])
counts # 对应的 11 个计数
## array([ 2., 11., 116., 409., 992., 1206., 948., 404., 110.,
## 20., 3.])
```

这个分布在大约 160 厘米周围对称性很好。传统上，我们习惯说它的形状像一个 *钟*。最典型（*正态*、常见）的观测值在中间某处，而概率质量在两侧迅速减少。

事实上，在 *第 6 章* 中，我们将使用 *正态* 分布来建模这个数据集，并获得非常好的拟合。特别是，我们将提到区间 [139, 181] 之外的观测值非常罕见（概率小于 1%；通过 *3σ* 规则，即期望值 ± 3 个标准差）。

### 4.3.2 收入：右偏分布

对我们中的一些人来说，正态分布通常是一个 *原型*：我们可能期望（一厢情愿地认为）许多现象都具有类似的规律性。而情况大致如此¹³，例如，在标准化测试（智商和其他能力分数或人格特质）、生理学（上述身高）或量化物理对象的属性时。

¹³ 事实上，我们有一个命题指出，许多观测值或某个更复杂实体的其他更简单组成部分的总和或平均值，假设它们是独立的并遵循相同的（任何！）具有有限方差的分布，则近似服从正态分布。这被称为中心极限定理，它是一个非常强大的数学结果。

在使用精度不高的设备时（测量误差的分布）。我们可能会倾向于认为*所有*事物都呈正态分布，但这大错特错。

考虑另一个数据集。图4.3描绘了一个模拟<sup>14</sup>样本的分布，该样本包含1000个随机选择的英国家庭在截至2020年的财政年度的可支配收入（单位：英镑）。

```python
income = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" + 
    "teaching-data/master/marek/uk_income_simulated_2020.txt")
plt.hist(income, bins=20, color="lightgray", edgecolor="black")
plt.ylabel("Count")
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_75_0.png)

图4.3. 收入数据集的直方图：分布呈右偏态。

我们注意到概率密度迅速增加，在约£15,500–£35,000处达到峰值，然后缓慢下降。我们说它具有*右侧长尾*，或者说是*右偏或正偏*。相应地，有相当一部分人收入可观。这是一种非常非正态的分布。大多数人并不富裕：他们的收入远低于典型的人均收入（即全体人口的平均收入）。

在第6.3.1节中，我们将注意到这种分布在生物学和医学、社会科学或技术领域经常遇到。例如，性伴侣数量或人类体重被认为也符合这种分布。

> **注意** 观察图4.3，我们可能注意到在约£100,000和£120,000处，相对于其邻近条形，有相对较高的条形。尽管我们可能倾向于尝试编造一个*故事*来解释为什么相对概率质量会存在差异，但我们应该避免这样做。由于我们的数据样本相当小，这些差异可能仅仅是由于某些自然变异性（第6.4.4节）。当然，理论上可能存在一些原因，但我们不能仅通过观察单个直方图就得出结论。换句话说，直方图是我们用来识别数据分布某些相当普遍特征（如整体形状）的工具，而不是具体细节。

<sup>14</sup> 由于隐私和其他原因，英国国家统计局不提供个人纳税人的详细收入信息。这就是为什么我们需要根据https://www.ons.gov.uk/peoplepopulationandcommunity上发布的一份报告中更粗略的数据进行估算。

**练习4.4** *我们的数据仓库中还有一个`nhanes_adult_female_weight_2020`<sup>15</sup>数据集，提供了NHANES研究参与者的体重（单位：千克）。绘制其直方图。它的形状更类似于`income`还是`heights`分布？*

### 4.3.3 多少个箱？

除非对数据分布做出更强的假设，否则选择正确的箱数更像是艺术而非科学：

- 箱数太多会导致直方图崎岖不平，
- 箱数太少可能会使我们错过一些重要细节。

图4.4说明了这一点。

```python
plt.subplot(1, 2, 1)  # one row, two columns; the first plot
plt.hist(income, bins=5, color="lightgray", edgecolor="black")
plt.ylabel("Count")
plt.subplot(1, 2, 2)  # one row, two columns; the second plot
plt.hist(income, bins=200, color="lightgray", edgecolor="black")
plt.ylabel(None)
plt.show()
```

例如，在有五个箱的直方图中，我们错过了约£20,000的收入比约£10,000的收入更普遍的信息（如图4.3中的前两个条形所示）。另一方面，有200个箱的直方图似乎已经过于精细了。

> **重要** 通常，“真相”可能介于两者之间。在为出版物（例如报告或网页）准备直方图时，我们可能会倾向于认为“必须选择一个且仅一个箱数”。事实上，我们不必如此（尽管有些人会抱怨）。请记住，我们有责任以尽可能明确的方式呈现数据。提供两个或三个直方图有时可能是一个好得多的主意。

此外，我们应该意识到，当研究对象稍微复杂一些时，有人可能会通过选择箱数来美化现实，从而试图欺骗我们。例如，图4.4左侧的直方图将最贫困的家庭隐藏在第一个条形中：第一个收入区间非常宽。如果我们无法请求访问原始数据，我们能做的最好的事情就是简单地忽略这样的数据可视化实例，并警告其他人不要相信它。真正的数据科学家必须持怀疑态度。

另外，请注意，在右侧的直方图中，我们确切地知道最富有人的收入是多少。从隐私的角度来看，这可能有点不敏感。

`matplotlib.pyplot.hist`的文档指出，`bins`参数被传递给`numpy.histogram_bin_edges`以确定数据要被分割成的区间。`numpy.histogram`使用相同的函数，但它返回相应的箱计数而不绘制它们。

```python
counts, bins = np.histogram(income, 20)
counts
## array([131, 238, 238, 147,  95,  55,  29,  23,  10,  12,   5,   7,   4,
##         3,   2,   0,   0,   0,   0,   1])
bins
## array([  5750.  ,  15460.95,  25171.9 ,  34882.85,  44593.8 ,  54304.75,
##         64015.7 ,  73726.65,  83437.6 ,  93148.55, 102859.5 , 112570.45,
##        122281.4 , 131992.35, 141703.3 , 151414.25, 161125.2 , 170836.15,
##        180547.1 , 190258.05, 199969.  ])
```

因此，在[15,461, 25,172)和[25,172, 34,883)区间内各有238个观测值。

**注意** 一个包含区间和相应计数的表格对于数据报告可能很有效。它比一系列原始数字更具信息量且占用空间更少，特别是当我们像下表那样呈现它们时。

表4.1. 选定英国家庭的收入；箱边界是令人愉快的整数

| 收入区间 [£1000s] | 计数 |
|---|---|
| 0–20 | 236 |
| 20–40 | 459 |
| 40–60 | 191 |
| 60–80 | 64 |
| 80–100 | 26 |
| 100–120 | 11 |
| 120–140 | 10 |
| 140–160 | 2 |
| 160–180 | 0 |
| 180–200 | 1 |

以表格形式报告数据也可以增加研究对象的隐私性（使对象更难识别，这是好事）或隐藏一些令人不快的事实（这就不太好了；“我们公司有十个人年薪*超过*£200,000”——这可能高达£10,000,000，但嘘）。

**练习4.5** *找出如何为`matplotlib.pyplot.hist`和`numpy.histogram`函数提供自定义箱断点。绘制一个箱边界为0, 20,000, 40,000等的直方图（就像上面的表格一样）。同时让我们强调箱不必等宽：将最后一个箱设置为[140,000, 200,000]。*

**练习4.6** (*) *有不少启发式方法可以自动确定箱数，参见`numpy.histogram_bin_edges`了解一些公式。检查`bins`参数的不同值（例如“sturges”、“fd”）如何影响`income`和`heights`数据集上的直方图形状。每种方法都有其局限性，没有完美的，但有些可能是进一步微调的合理起点。*

我们将在第11.1.4节回到手动数据分箱的主题。

### 4.3.4 行人计数：双峰分布（已分箱）

以下是2019年12月墨尔本南十字车站附近的每小时平均`行人计数`[^16]：

```python
peds = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" + \
    "teaching-data/master/marek/southern_cross_station_peds_2019_dec.txt")
peds
```

[^16]: http://www.pedestrian.melbourne.vic.gov.au/

```python
## array([  31.22580645,   18.38709677,   11.77419355,    8.48387097,
##         8.58064516,   58.70967742,  332.93548387, 1121.96774194,
##      2061.87096774, 1253.41935484,  531.64516129,  502.35483871,
##       899.06451613,  775.        ,  614.87096774,  825.06451613,
##      1542.74193548, 1870.48387097,  884.38709677,  345.83870968,
##       203.48387097,  150.4516129 ,  135.67741935,   94.03225806])
```

这一次，数据已经被其他人分箱了。因此，我们不能使用**matplotlib.pyplot.hist**来描绘它们。相反，我们可以依赖一个更底层的函数**matplotlib.pyplot.bar**；参见图4.5。

```python
plt.bar(np.arange(24)+0.5, width=1, height=peds,
        color="lightgray", edgecolor="black")
plt.xticks([0, 6, 12, 18, 24])
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_79_0.png)

这是一个双峰（甚至三峰）分布的例子。有一个早高峰和一个晚高峰（一些分析师可能还会区分出一个午间高峰）。

### 4.3.5 matura：一个（几乎是）钟形分布

图4.6展示了另一个有趣数据集的直方图，该数据集同样以预汇总的形式呈现。它给出了2019年波兰中学毕业考试（matura）成绩（以百分比计）的分布情况<sup>17</sup>——具体是基础级别的波兰文学<sup>18</sup>。

```python
matura = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" + 
    "teaching-data/master/marek/matura_2019_polish.txt")
plt.bar(np.arange(0, 71), width=1, height=matura,
    color="lightgray", edgecolor="black")
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_80_0.png)

我们可能预期这个分布是钟形的。然而，很明显有人对它进行了“修饰”。不过，考虑到以下几点：

-   考官们都是好人：我们老师爱我们的学生，
-   及格需要20分，
-   作文占50分，而美丑见仁见智，

这一切就开始说得通了。如果没有图形化地描绘这个数据集，我们不会知道出现了一些异常情况：一些学生“幸运地”通过了考试。

### 4.3.6 marathon（截断版——最快跑者）：一个左偏分布

接下来，让我们看看第37届PZU华沙马拉松（2015年）的成绩。

```python
marathon = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/37_pzu_warsaw_marathon_mins.txt")
```

以下是前五名的枪声成绩（以分钟计）：

```python
marathon[:5]  # preview the first five (data are already sorted increasingly)
## array([129.32, 130.75, 130.97, 134.17, 134.68])
```

图4.7展示了在三小时内完成42.2公里跑的参赛者的直方图，即该数据集的*截断*版本（关于使用逻辑索引器对向量子集化的更多信息将在第5.4节给出）。

```python
plt.hist(marathon[marathon < 180], color="lightgray", edgecolor="black")
plt.ylabel("Count")
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_81_0.png)

图4.7. 马拉松数据集截断版的直方图：该分布是左偏的。

我们发现数据是高度*左偏*的。这并不意外。比赛中只有少数精英跑者，但是，天哪，他们跑得真快。本人希望有朝一日个人最好成绩能低于180分钟。我们拭目以待。跑步很有趣，散步也是；何不休息一小时，到外面走走？

**练习4.7** *绘制该数据集未截断（完整）版本的直方图。*

### 4.3.7 对数尺度和重尾分布

考虑2000年美国城市人口的数据集：

```python
cities = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" + 
    "teaching-data/master/other/us_cities_2000.txt")
```

让我们只关注人口不少于10,000的城市（这是另一种截断，这次是在分布的另一侧）。尽管它们大约只占美国所有定居点的14%，但却居住着大约84%的美国公民。

```python
large_cities = cities[cities >= 10000]
len(large_cities) / len(cities)
## 0.13863320820692138
np.sum(large_cities) / np.sum(cities)  # more on aggregation functions later
## 0.8351248599553305
```

以下是五个最大城市的人口（我们能猜出是哪些城市吗？）：

```python
large_cities[-5:]  # preview last five - data are sorted increasingly
## array([1517550., 1953633., 2896047., 3694742., 8008654.])
```

直方图如图4.8所示。

```python
plt.hist(large_cities, bins=20, color="lightgray", edgecolor="black")
plt.ylabel("Count")
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_82_0.png)

这个直方图几乎无法阅读，因为该分布不仅是右偏的；它还是极端*重尾*的。大多数城市规模较小，而那些人口密集的城市，如纽约，则*真的*非常庞大。如果我们绘制整个数据集（所有城市而非*large_cities*），结果的可读性会更差。因此，我们更应该在*对数尺度*上绘制这样的分布；参见图4.9。

```python
logbins = np.geomspace(np.min(large_cities), np.max(large_cities), 21)
plt.hist(large_cities, bins=logbins, color="lightgray", edgecolor="black")
plt.xscale("log")
plt.ylabel("Count")
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_83_0.png)

对数尺度导致x轴标签不再线性递增：它不再基于等大小的步长，如0, 1,000,000, 2,000,000, ... 等等。相反，现在的增长是*几何级数*的：10,000, 100,000, 1,000,000，等等。

即使在对数尺度上，当前数据集仍然呈现右偏分布。许多现实世界的数据集表现类似；例如，书籍中单词出现的频率。顺便提一下，*第6章*将讨论帕累托分布族，它会产生类似的直方图。

> 注意 (*) 我们依赖`numpy.geomspace`来手动生成分箱边界：

```python
np.round(np.geomspace(np.min(large_cities), np.max(large_cities), 21))
## array([ 10001., 13971., 19516., 27263., 38084., 53201.,
## 74319., 103818., 145027., 202594., 283010., 395346.,
## 552272., 771488., 1077717., 1505499., 2103083., 2937867.,
## 4104005., 5733024., 8008654.])
```

由于自然对数是指数函数的反函数，反之亦然（参见第5.2节），对数尺度上的等距点也可以如下生成：

```python
np.round(np.exp(
    np.linspace(
        np.log(np.min(large_cities)),
        np.log(np.max(large_cities)),
        21
    )))
## array([  10001.,   13971.,   19516.,   27263.,   38084.,   53201.,
##         74319.,  103818.,  145027.,  202594.,  283010.,  395346.,
##        552272.,  771488., 1077717., 1505499., 2103083., 2937867.,
##       4104005., 5733024., 8008654.]))
```

**练习4.8** *在对数尺度上绘制收入的直方图。它看起来像钟形分布吗？我们将在第6.3.1节回到这个话题。*

### 4.3.8 累积概率与经验累积分布函数

图4.2中身高数据集的直方图揭示了，除其他信息外，28.6%（4,221名女性中有1,206名）的女性身高大约在160.2 ± 2.65厘米之间。然而，有时我们可能更关心*累积概率*。它们有不同的解释：从图4.10中，我们可以读出，例如，80%的女性*身高不超过大约166厘米*（或者说只有20%的女性高于这个身高）。

```python
plt.hist(heights, bins=20, cumulative=True, density=True,
         color="lightgray", edgecolor="black")
plt.ylabel("Cumulative probability")
plt.show()
```

与之非常相似的是*经验累积分布函数*（ECDF）的图，对于样本$\boldsymbol{x} = (x_1, \ldots, x_n)$，我们将其记为$\hat{F}_n$。因此，在任意给定点$t \in \mathbb{R}$，$\hat{F}_n(t)$是一个阶梯函数$^{19}$，它给出了*样本中不大于$t$的观测值的比例*：

$$\hat{F}_n(t) = \frac{|\{i = 1, \ldots, n : x_i \le t\}|}{n}.$$

我们将$|\{i = 1, \ldots, n : x_i \le t\}|$读作满足对应$x_i$小于或等于$t$的索引$i$的数量。给定有序输入$x_{(1)} < x_{(2)} < \cdots < x_{(n)}$，我们有：

$$\hat{F}_n(t) = \begin{cases} 0 & \text{for } t < x_{(1)}, \\ k/n & \text{for } x_{(k)} \le t < x_{(k+1)}, \\ 1 & \text{for } t \ge x_{(n)}. \end{cases}$$

$^{19}$ 在图4.11中我们看不到阶梯，因为点太密集了。

![](img/b42e1a7cd7379b89aa232eff22c40592_85_0.png)

让我们强调一点：绘制ECDF不涉及分箱；我们只需要将观测值按升序排列。然后，假设所有观测值都是唯一的（没有并列），将算术级数$1/n, 2/n, \dots, n/n$对它们作图；参见图4.11$^{20}$。

```python
n = len(heights)
heights_sorted = np.sort(heights)
plt.plot(heights_sorted, np.arange(1, n+1)/n, drawstyle="steps-post")
plt.xlabel("$t$")  # LaTeX maths
plt.ylabel("$\hat{F}_n(t)$, i.e., Prob(height $\leq$ t)")
plt.show()
```

因此，例如，10%的女性身高不超过150厘米。

> 注意 $^{(\ast)}$ 分位数（我们将在第5.1.1节介绍）可以被视为ECDF的广义逆。

## 4.4 练习

**练习4.9** *`numpy.arange`和`numpy.linspace`有什么区别？*

$^{20}$ ($\ast$) 我们在"$...$"中使用（La）TeX数学排版以获得漂亮的图表标签，参见[70]获取全面介绍。

## 5 处理一维数据

我们的数据集很少能开箱即用，直接带来有效且有价值的洞见。本书第一部分用于说明目的的数据集已经过预先处理。毕竟，这是一门入门课程。我们需要逐步建立必要的技能，注意不要一次性用过多信息压垮不知疲倦的读者。我们先学习简单的内容，学好之后，再带着足够的信心转向更复杂的主题。

在现实生活中，需要应用各种*数据清洗*和*特征工程技术*。其中大部分技术基于本章介绍的向量简单操作：

-   汇总数据（例如，计算中位数或总和），
-   转换数值（对每个元素应用数学运算，如减去标量或取自然对数），
-   过滤（选择或移除满足特定条件的观测值，例如，那些大于算术平均值 ± 3 倍标准差的值）。

> **重要提示** 第10章将对单个数据框列应用相同的操作。

### 5.1 聚合数值数据

回想一下，我们在上一章讨论了身高和收入数据集，其直方图分别在图4.2和图4.3中给出。这类图形摘要基于分箱数据。它们为我们提供了数据域不同部分概率质量分配情况的快照。

我们没有处理大型数据集，而是得到了一些计数。分箱过程及其文本或可视化描述对于确定分布是单峰还是多峰、是偏斜还是围绕某点对称、哪个数值范围包含大部分观测值以及极端值有多小或多大，都非常有价值。

过于精细的信息粒度有时可能令人难以承受。此外，出于隐私或保密原因¹，揭示过多信息可能并非明智之举。因此，我们可能对更粗略的描述感兴趣：数据聚合，它将整个数据集缩减为反映其某些特征的*单个*数字。这类摘要可以让我们鸟瞰数据集的某些方面。

在本部分，我们讨论几个值得注意的*度量*：

-   *位置*；例如，中心趋势度量，如算术平均值和中位数；
-   *离散度*；例如，标准差和四分位距；
-   分布*形状*；例如，偏度。

我们还介绍*箱线图*。

#### 5.1.1 位置度量

##### 算术平均值和中位数

两个主要的*中心趋势*度量是：

-   *算术平均值*（有时为简便起见称为平均值或简称*均值*），定义为所有观测值之和除以样本量：

$$\bar{x} = \frac{(x_1 + x_2 + \cdots + x_n)}{n} = \frac{1}{n} \sum_{i=1}^{n} x_i,$$

-   *中位数*，如果样本长度为奇数，则是排序后样本中的中间值；否则是两个中间值的算术平均值：

$$m = \begin{cases} x_{((n+1)/2)} & \text{if } n \text{ is odd}, \\ \frac{x_{(n/2)} + x_{(n/2+1)}}{2} & \text{if } n \text{ is even}. \end{cases}$$

可以使用 `numpy.mean` 和 `numpy.median` 函数计算它们。

```python
heights = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/nhanes_adult_female_height_2020.txt")
np.mean(heights), np.median(heights)
## (160.13679222932953, 160.1)

income = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/uk_income_simulated_2020.txt")
np.mean(income), np.median(income)
## (35779.994, 30042.0)
```

让我们强调以下几点：

-   对于对称分布，算术平均值和中位数预期大致相等；
-   对于偏斜分布，算术平均值会偏向较重的尾部。

**练习 5.1** *获取第4章提到的 37_pzu_warsaw_marathon_mins 数据集的算术平均值和中位数。*

**练习 5.2** (*) *编写一个函数，根据其数学定义和 numpy.sort 计算中位数。*

**注意** (*) 从技术上讲，算术平均值也可以使用 numpy.ndarray 类的 *mean 方法* 计算。有时我们会发现有多种方法可以执行相同的操作。我们甚至可以使用 *sum 函数* 手动组合它。因此，以下所有表达式都是等效的：

```python
print(
    np.mean(income),
    income.mean(),
    np.sum(income)/len(income),
    income.sum()/income.shape[0]
)
## 35779.994 35779.994 35779.994 35779.994
```

不幸的是，向量没有 *median 方法*。由于函数在 numpy 中更具通用性，我们倾向于坚持使用它们。

##### 对异常值敏感 vs. 稳健

算术平均值受非常大或非常小的观测值影响很大，在某些情况下，我们可能称这些值为*异常值*；参见第15.4节。让我们邀请一位亿万富翁来我们的*收入流*中游泳，看看平均值如何变化：

```python
income2 = np.append(income, [1_000_000_000])
print(np.mean(income), np.mean(income2))
## 35779.994 1034745.2487512487
```

将这个新结果与之前的结果比较，哦，我们现在都感觉更富有了，不是吗？事实上，算术平均值反映了如果将所有财富收集到一个圣诞老人（罗宾汉或约瑟夫·斯大林）的袋子里，然后在我们所有人之间平均分配，我们每个人将得到的收入。这是一个高尚的想法，前提是每个人都对社会做出了同等贡献，但不幸的是，情况并非如此。

另一方面，中位数是这样一个值：50%的观测值小于或等于它，50%的剩余观测值不小于它。因此，它对分布左右两侧的大多数数据点完全不敏感：

```python
print(np.median(income), np.median(income2))
## 30042.0 30076.0
```

我们通常不能说一个度量优于另一个。这取决于上下文（数据的性质、要求等）。当然，对于没有异常值的对称分布（例如身高），均值会更好，因为它使用了*所有*数据（并且其效率可以在某些统计模型中得到证明）。对于偏斜分布（例如收入），中位数有一个很好的解释，因为它给出了有序样本中的中间值。请记住，这些数据摘要只允许我们查看*单个数据方面*，并且可能存在许多不同的、有效的视角。现实是复杂的。

##### 样本分位数

分位数推广了样本中位数和经验累积分布函数的逆（第4.3.8节）的概念。它们为我们提供了在给定样本中不超过某个元素的值，该值具有预定义的概率。在继续其相当技术性的正式定义之前，让我们指出，对于较大的样本量，我们有以下经验法则。

> **重要提示** 对于0到1之间的任何 *p*，*p*-分位数，记为 *q_p*，是一个将样本划分的值，使得大约 100*p*% 的观测值不大于 *q_p*，而剩余的大约 100(1 − *p*)% 不小于 *q_p*。

分位数以许多不同的名称出现，但它们都指代相同的概念。特别是，我们可以谈论 100*p*-th *百分位数*，例如，0.5-分位数与第50百分位数相同。此外：

-   0-分位数 (*q_0*) 是最小值（也：`numpy.min`），
-   0.25-分位数 (*q_0.25*) 等于第一四分位数（记为 *Q_1*），
-   0.5-分位数 (*q_0.5*) 是第二四分位数，即中位数（记为 *Q_2* 或 *m*），
-   0.75-分位数 (*q_0.75*) 是第三四分位数（记为 *Q_3*），
-   1.0-分位数 (*q_1*) 是最大值（也：`numpy.max`）。

以下是我们两个示例数据集的这五个聚合值：

```python
np.quantile(heights, [0, 0.25, 0.5, 0.75, 1])
## array([131.1, 155.3, 160.1, 164.8, 189.3])
np.quantile(income, [0, 0.25, 0.5, 0.75, 1])
## array([ 5750. , 20669.75, 30042. , 44123.75, 199969. ])
```

**示例 5.3** 让我们使用 f-string 整齐地打印聚合值；参见第2.1.3节：

```python
wh = [0, 0.25, 0.5, 0.75, 1]
qheights = np.quantile(heights, wh)
qincome = np.quantile(income, wh)
print(" heights income")
for i in range(len(wh)):
```

print(f"q_{wh[i]:<4g} {qheights[i]:10.2f} {qincome[i]:10.2f}")
##          heights      income
## q_0       131.10     5750.00
## q_0.25    155.30    20669.75
## q_0.5     160.10    30042.00
## q_0.75    164.80    44123.75
## q_1       189.30   199969.00

**练习 5.4** *95%的最典型英国纳税人的收入区间是多少？换句话说，确定第2.5百分位数和第97.5百分位数。*

**练习 5.5** *计算收入和身高中程，即最小值和最大值的算术平均值（此度量对异常值极其敏感）。*

> 注 (*) 由于我们不喜欢前述“渐近定义”中的*近似*部分，在本课程中，我们将假设对于任何 $p \in [0, 1]$，$p$-分位数由下式给出：

$$q_p = x_{(\lfloor k \rfloor)} + (k - \lfloor k \rfloor)(x_{(\lfloor k \rfloor + 1)} - x_{(\lfloor k \rfloor)}),$$

其中 $k = (n - 1)p + 1$，$\lfloor k \rfloor$ 是向下取整函数，即小于或等于 $k$ 的最大整数（例如，$\lfloor 2.0 \rfloor = \lfloor 2.001 \rfloor = \lfloor 2.999 \rfloor = 2$，$\lfloor 3.0 \rfloor = \lfloor 3.999 \rfloor = 3$，$\lfloor -3.0 \rfloor = \lfloor -2.999 \rfloor = \lfloor -2.001 \rfloor = -3$，以及 $\lfloor -2.0 \rfloor = \lfloor -1.001 \rfloor = -2$）。

$q_p$ 是一个函数，它在连续顺序统计量对应的点 $((k - 1)/(n - 1), x_{(k)})$（$k = 1, \dots, n$）之间进行线性插值。例如，对于 $n = 5$，我们连接点 $(0, x_{(1)})$、$(0.25, x_{(2)})$、$(0.5, x_{(3)})$、$(0.75, x_{(4)})$、$(1, x_{(5)})$。对于 $n = 6$，我们同样连接 $(0, x_{(1)})$、$(0.2, x_{(2)})$、$(0.4, x_{(3)})$、$(0.6, x_{(4)})$、$(0.8, x_{(5)})$、$(1, x_{(6)})$；参见图 5.1。

请注意，对于 $p = 0.5$，无论 $n$ 是偶数还是奇数，我们都能得到中位数。

> 注 (**) 统计软件包中使用的分位数定义有很多种；参见 `numpy.quantile` 的 method 参数。它们在 [54] 以及相应的 Wikipedia$^2$ 文章中得到了很好的总结。对于大样本量（即渐近地），它们都是近似等价的，但最佳实践是在报告数据分析结果时明确说明我们在计算中使用的是哪种变体。因此，在我们的案例中，我们说我们依赖于 [54] 中描述的第7类分位数；另见 [45]。

事实上，简单地提到我们的计算是使用 `numpy` 版本 1.xx（如第 1.4 节所述）完成的，就隐含地意味着在所有地方都使用了默认的方法参数，除非另有说明。在许多情况下，这就足够了。

$^2$ https://en.wikipedia.org/wiki/Quantile

![](img/b42e1a7cd7379b89aa232eff22c40592_93_0.png)

图 5.1. 长度为 5（左子图）和 6（右子图）的示例向量的 $q_p$ 作为 $p$ 的函数。

#### 5.1.2 离散度度量

集中趋势度量量化了最*典型*值的位置（无论这意味着什么，我们已经知道这很复杂）。而离散度（分布）度量则会告诉我们数据中有多少*变异性*或*多样性*。毕竟，当我说一组人的身高是 160 厘米（平均）± 14 厘米（这里，2 个标准差）时，后一条信息是一个有价值的补充（并且与虚构的 ± 4 厘米情况非常不同）。

在某些情况下，一定程度的变异性可能是受欢迎的，而在其他情况下则可能是灾难性的。螺栓工厂应尽可能保持紧固件直径的方差最小：这就是我们定义产品质量的方式（假设它们平均都满足所需规格）。然而，人类行为中过多的多样性，让每个人都觉得自己很特别，实际上并不可持续（但缺乏多样性又会极其无聊）。

让我们探索量化数据这一方面的不同方法。

##### 标准差（和方差）

标准差³ 是到算术平均值的均方根距离：

$$s = \sqrt{\frac{(x_1 - \bar{x})^2 + (x_2 - \bar{x})^2 + \cdots + (x_n - \bar{x})^2}{n}} = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (x_i - \bar{x})^2}.$$

让我们用 numpy 计算它：

```
np.std(heights), np.std(income)
## (7.062021850008261, 22888.77122437908)
```

标准差量化了围绕算术平均值的典型离散程度。总体而言，它适用于比较测量相似事物的不同样本（例如，男性身高 vs 女性身高，英国收入 vs 南非收入）。

然而，在没有进一步假设的情况下，很难解释特定 $s$ 值的含义：例如，收入标准差为 22,900 英镑的说法很难解释。因此，这个度量对于围绕均值对称的数据分布最有意义。

> **注** ($^*$) 对于钟形数据，如身高（更精确地说：对于正态分布的样本；参见下一章），我们有时会报告 $\bar{x} \pm 2s$。根据所谓的 $2\sigma$ 法则，理论预期是大约 95% 的数据点落在 $[\bar{x} - 2s, \bar{x} + 2s]$ 区间内。

此外，*方差*是标准差的平方，$s^2$。请注意，如果数据以厘米为单位，那么方差就是平方厘米，这不是很直观。标准差没有这个缺点。然而，出于多种原因，数学家发现 $s$ 定义中的平方根很烦人；这就是为什么我们也会不时遇到 $s^2$ 度量。

##### 四分位距

四分位距 (IQR) 是量化数据离散度的另一种流行方式。它定义为第三四分位数和第一四分位数之差：

$$IQR = q_{0.75} - q_{0.25} = Q_3 - Q_1.$$

计算它毫不费力：

³ ($^{**}$) 我们指的是基于所谓的*未校正统计偏差*版本的样本方差。我们在这里选择它是为了教学原因（简单、可解释性）。此外，它是 numpy 中的默认值。向 `numpy.std` 传递 `ddof=1`（*自由度增量*）将应用除以 $n - 1$ 而不是除以 $n$（我们稍后会注意到 `pandas` 中的 `std` 方法默认启用了此功能）。当用作分布标准差的估计量时，后者具有稍好的统计特性，我们通常在数学统计课程中探讨这些特性，而本课程并非如此。

```
np.quantile(heights, 0.75) - np.quantile(heights, 0.25)
## 9.5
np.quantile(income, 0.75) - np.quantile(income, 0.25)
## 23454.0
```

IQR 有一个吸引人的解释：它包含了 50% *最典型*值的范围。它是一个相当稳健的度量，因为它忽略了 25% 最小和 25% 最大的观测值。另一方面，标准差对异常值敏感得多。

此外，*范围*（或支撑集）我们将指基于极值分位数的度量：它是最大观测值和最小观测值之差。

#### 5.1.3 形状度量

从直方图中，我们可以轻松读出数据集是对称的还是偏斜的。事实证明，这种数据特征可以很容易地量化。即，*偏度*由下式给出：

$$g = \frac{\frac{1}{n} \sum_{i=1}^{n} (x_i - \bar{x})^3}{\left(\sqrt{\frac{1}{n} \sum_{i=1}^{n} (x_i - \bar{x})^2}\right)^3}.$$

对于对称分布，偏度近似为零。正偏度和负偏度分别表示较重的右尾和左尾。

例如，身高是几乎对称分布的一个实例：

```
import scipy.stats
scipy.stats.skew(heights)
## 0.0811184528074054
```

而收入是右偏的：

```
scipy.stats.skew(income)
## 1.9768735693998942
```

> 注 (*) 值得强调的是，$g > 0$ 并不一定意味着样本均值大于中位数。作为偏度的替代度量，从业者有时使用：
$$g' = \frac{\bar{x} - m}{s}.$$
*尤尔系数*是一个稳健偏度度量的例子：
$$g'' = \frac{Q_3 + Q_1 - 2m}{Q_3 - Q_1}.$$

我们示例数据集上的相关计算留作练习。

此外，*峰度*（Fisher 超额峰度）描述经验分布是重尾还是轻尾；可参考 `scipy.stats.kurtosis`。

#### 5.1.4 箱线图（和须线图）

*箱线图*（简称*箱图*）能同时展示数据样本的许多显著特征。

```python
plt.subplot(2, 1, 1)  # two rows, one column; the first subplot
plt.boxplot(heights, vert=False)
plt.yticks([1], ["heights"])  # label at y=1
plt.subplot(2, 1, 2)  # two rows, one column; the second subplot
plt.boxplot(income, vert=False)
plt.yticks([1], ["income"])  # label at y=1
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_96_0.png)

每个箱线图（参见图 5.2）由以下部分组成：

- 箱体，其范围在第一四分位数和第三四分位数之间：
  - 中位数由箱体内的垂直线清晰标出；
  - 箱体的宽度对应于四分位距（IQR）；
- 须线，其范围在以下两者之间：
  - 最小观测值（最小值）或 $Q_1 - 1.5\text{IQR}$（箱体左侧减去其宽度的 3/2），取两者中较大者，以及
  - 最大观测值（最大值）或 $Q_3 + 1.5\text{IQR}$（箱体右侧加上其宽度的 3/2），取两者中较小者。

此外，所有小于 $Q_1 - 1.5\text{IQR}$（如果有的话）或大于 $Q_3 + 1.5\text{IQR}$（如果有的话）的观测值会被单独标记。

> ⁴ 1.5IQR 规则在统计文献中最为流行，但某些绘图软件可能使用不同的须线范围。进一步讨论请参见第 15.4.1 节。

> **注意** 我们习惯将这些单独标记的点称为*异常值*，但这并不自动意味着它们有任何*异常*之处。它们*非典型*在于它们距离箱体相当远。这可能表明数据质量存在问题（例如，有人输入数据时打错了字），但并非必然。实际上，箱线图是通过一个巧妙的整数魔法常数 1.5 进行校准的，使得我们期望在数据正态分布时没有或只有少数异常值。对于偏态分布，自然会在任一侧出现许多异常值；更多细节请参见第 15.4 节。

箱线图仅基于样本分位数。大多数统计软件包*不会*绘制算术平均值。如果绘制，会用特殊符号标记。

**练习 5.6** 调用 `matplotlib.pyplot.plot(numpy.mean(..data..), 0, "bX")` 用蓝色十字标记算术平均值。或者，向 `matplotlib.pyplot.boxplot` 传递 `showmeans=True`（以及其他参数）。

箱线图在比较数据样本时特别有益（例如，分别比较男性和女性的身体测量数据），无论是相对位置（位置）还是离散度和偏度；例如，参见图 12.1。

**示例 5.7** $(^*)$ 小提琴图（见图 5.3）表示核密度估计器，它是直方图的平滑版本；参见第 15.4.2 节。

```python
plt.subplot(2, 1, 1)  # two rows, one column; the first subplot
plt.violinplot(heights, vert=False, showextrema=False)
plt.boxplot(heights, vert=False)
plt.yticks([1], ["heights"])
plt.subplot(2, 1, 2)  # two rows, one column; the second subplot
plt.violinplot(income, vert=False, showextrema=False)
plt.boxplot(income, vert=False)
plt.yticks([1], ["income"])
plt.show()
```

#### 5.1.5 其他聚合方法 $(^*)$

我们说过算术平均值对极端观测值过于敏感。样本中位数是*稳健*聚合的一个例子：它忽略了除 1-2 个中间观测值之外的所有值（我们说它具有高*击穿点*）。介于平均值-中位数极端之间的一些集中趋势度量包括：

![](img/b42e1a7cd7379b89aa232eff22c40592_98_0.png)

- *截尾均值* – 除去若干个（比如 *p* 个）最小和最大观测值后，其余所有观测值的算术平均值，
- *Winsorized 均值* – 将 *p* 个最小和 *p* 个最大观测值分别替换为第 (*p* + 1) 个最小和第 (*p* + 1) 个最大观测值后计算的算术平均值。

另外两个著名的均值是*几何*均值和*调和*均值。前者在平均增长率和加速比时更有意义，而后者可用于从等长路段的速度测量值计算平均速度；另见第 12.3.2 节中的 F 度量概念。此外，*二次*均值在标准差的定义中出现（它是到均值距离的二次均值）。

就离散度度量而言，四分位距（IQR）是一个稳健统计量。如有必要，标准差可以用以下指标替代：

- 平均绝对偏差（相对于均值）：$\frac{1}{n} \sum_{i=1}^{n} |x_i - \bar{x}|$，
- 平均绝对偏差（相对于中位数）：$\frac{1}{n} \sum_{i=1}^{n} |x_i - m|$，
- 中位数绝对偏差（相对于中位数）：$(|x_1 - m|, |x_2 - m|, \dots, |x_n - m|)$ 的中位数。

*变异系数*，即标准差除以算术平均值，是*相对*（或归一化）离散度度量的一个例子。它适用于比较不同尺度的数据，因为它是无量纲的（想想当你在米和厘米之间转换时标准差如何变化）。

*基尼系数*，在经济学中广泛使用，也可以作为相对离散度的度量，但假设所有数据点都是非负的：

$$G = \frac{\sum_{i=1}^n \sum_{j=1}^n |x_i - x_j|}{2(n-1)n\bar{x}} = \frac{\sum_{i=1}^n (n-2i+1)x_{(n-i+1)}}{(n-1)\sum_{i=1}^n x_i}.$$

它被归一化，使其取值在单位区间内。指数为 0 反映了样本中所有值相同的情况（0 方差；完全平等）。如果有一个实体拥有所有“财富”，其余为 0，则指数等于 1。

关于一维数据聚合函数的更通用（代数）处理；例如，参见 [12, 31, 32, 44]。在某些（通常是严格的）假设下，某些度量可能更受青睐，这些假设通常在数学统计课程中探讨，例如 [41]。

总的来说，数值聚合可用于数据为单峰的情况。对于多峰混合或分组数据，应分别应用于总结每个聚类/类别；参见第 12 章。此外，第 8 章将扩展一些摘要以处理多维数据的情况。

### 5.2 向量化数学函数

numpy，就像任何其他全面的数值计算环境（例如 R、GNU Octave、Scilab 和 Julia）一样，提供了许多数学函数：

- 绝对值：`numpy.abs`，
- 平方和平方根：分别为 `numpy.square` 和 `numpy.sqrt`，
- （自然）指数函数：`numpy.exp`，
- 对数：`numpy.log`（自然对数，即以 $e$ 为底）和 `numpy.log10`（以 10 为底），
- 三角函数：`numpy.cos`、`numpy.sin`、`numpy.tan` 等，以及它们的反函数：`numpy.arccos` 等。
- 舍入和截断：`numpy.round`、`numpy.floor`、`numpy.ceil`、`numpy.trunc`。

> **重要** 经典的数学函数手册及其相关的（不）等式是 [1]；其更新版本参见 [71]。

上述每个函数都是*向量化的*。将，比如 $f$，应用于向量 $\boldsymbol{x} = (x_1, \dots, x_n)$，我们得到一个相同长度的序列，其中所有元素都经过了适当的变换：

$$f(\boldsymbol{x}) = (f(x_1), f(x_2), \dots, f(x_n)).$$

换句话说，$f$ 对整个数组进行*逐元素*操作。向量化操作常用于调整数据，例如，如图 6.8 所示，我们发现英国收入的*对数*呈钟形分布。

以下是调用舍入函数向量化版本的示例：

```python
np.round([-3.249, -3.151, 2.49, 2.51, 3.49, 3.51], 1)
## array([-3.2, -3.2,  2.5,  2.5,  3.5,  3.5])
```

输入列表已自动转换为 `numpy` 向量。

> **重要** 得益于向量化函数，我们的代码不仅更具可读性，而且运行更快：我们不必使用通常较慢的 Python 级 `while` 或 `for` 循环来遍历给定序列中的每个元素。

#### 5.2.1 对数和指数函数

让我们列出自然对数及其反函数——指数函数的一些众所周知的性质。按照惯例，欧拉数 $e \approx 2.718$，$\log x = \log_e x$，且 $\exp(x) = e^x$。

- $\log 1 = 0$，$\log e = 1$，
- $\log x^y = y \log x$，因此 $\log e^x = x$，
- $\log(xy) = \log x + \log y$，因此 $\log(x/y) = \log x - \log y$，
- $e^0 = 1$，$e^1 = e$，
- $e^{\log x} = x$，
- $e^{x+y} = e^x e^y$，因此 $e^{x-y} = e^x / e^y$，
- $e^{xy} = (e^x)^y$。

对数仅对 $x > 0$ 有定义。两个函数都是严格递增的。对于 $x \ge 1$，对数增长非常缓慢，而指数函数增长非常迅速；参见图 5.4。当 $x \to 0$ 时，极限情况下，我们有 $\log x \to -\infty$。另一方面，当 $x \to -\infty$ 时，$e^x \to 0$。

```python
plt.subplot(1, 2, 1)
x = np.linspace(np.exp(-2), np.exp(3), 1001)
plt.plot(x, np.log(x), label="$y=\log x$")
plt.legend()
plt.subplot(1, 2, 2)
x = np.linspace(-2, 3, 1001)
plt.plot(x, np.exp(x), label="$y=\exp(x)$")
plt.legend()
plt.show()
```

#### 5.2.2 三角函数

NumPy 中的三角函数接受弧度制的角度。如果 $x$ 是角度制的度数，那么要计算其余弦值，我们应该写成 $\cos(x\pi/180)$。

图 5.5 描绘了余弦和正弦函数。

```python
x = np.linspace(-2*np.pi, 4*np.pi, 1001)
plt.plot(x, np.cos(x), label="cos")  # black solid line (default style)
plt.plot(x, np.sin(x), 'r:', label="sin")  # red dotted line
plt.xticks(
    [-2*np.pi, -np.pi, 0, np.pi/2, np.pi, 3*np.pi/2, 2*np.pi, 4*np.pi],
    ["$-2\pi$", "$-\pi$", "$0$", "$\pi/2$", "$\pi$",
     "$3\pi/2$", "$2\pi$", "$4\pi$"]
)
plt.legend()
plt.show()
```

一些值得记忆的恒等式，我们稍后会用到：

- $\sin x = \cos(\pi/2 - x)$,
- $\cos(-x) = \cos x$,
- $\cos^2 x + \sin^2 x = 1$，其中 $\cos^2 x = (\cos x)^2$,
- $\cos(x + y) = \cos x \cos y - \sin x \sin y$,
- $\cos(x - y) = \cos x \cos y + \sin x \sin y$.

### 5.3 算术运算符

我们也可以对向量应用标准的二元（双参数）算术运算符 `+`、`-`、`*`、`/`、`**`、`%` 和 `//`。下面我们讨论操作数长度可能的情况。

#### 5.3.1 向量-标量情况

通常，我们会在一个操作数是向量而另一个是单个值（标量）的上下文中引用二元运算符。例如：

```python
np.array([-2, -1, 0, 1, 2, 3])**2
## array([4, 1, 0, 1, 4, 9])
(np.array([-2, -1, 0, 1, 2, 3])+2)/5
## array([0. , 0.2, 0.4, 0.6, 0.8, 1. ])
```

每个元素都被转换了（例如，平方、除以 5），我们得到了一个相同长度的向量作为返回。在这些情况下，运算符的工作方式与前面提到的向量化数学函数类似。

从数学上讲，我们通常假设标量乘法是这样进行的。在本书中，我们还将这种行为扩展到标量加法。因此：

$$cx + t = (cx_1 + t, cx_2 + t, \dots, cx_n + t).$$

我们也会习惯于写 $(x - t)/c$，这等价于 $(1/c)x + (-t/c)$。

#### 5.3.2 应用：特征缩放

向量-标量运算和聚合函数是我们将在后续讨论的流行*特征缩放器*的基础：

- 标准化，
- 最小-最大缩放和裁剪，
- 归一化。

它们可以通过将数据点置于一个共同的、无单位的尺度上来增加数据点的可解释性。在计算多维点之间的成对距离时，它们也可能是必不可少的；参见第 8.4 节。

这些变换是*线性*的，即形式为 $y = cx + t$。我们可以从几何上将其解释为缩放（拉伸或收缩）和平移（移动）；参见图 5.6 的说明。

> **注意** 设 $y = cx + t$，并设 $\bar{x}, \bar{y}, s_x, s_y$ 表示向量的算术平均值和标准差。以下性质成立。

- 算术平均值对于平移和缩放是*等变*的；我们有 $\bar{y} = c\bar{x} + t$。这对于所有分位数（当然包括中位数）也成立。
- 标准差对于平移是*不变*的，对于缩放是*等变*的：$s_y = cs_x$。四分位距和极差也是如此。

作为副产品，对于方差，我们得到 $s_y^2 = c^2s_x^2$。

## 标准化和 z 分数

向量 $x = (x_1, \dots, x_n)$ 的*标准化*版本包括从每个元素中减去样本算术平均值（我们称之为*中心化*），然后除以标准差，即 $z = (x - \bar{x})/s$。换句话说，我们转换每个 $x_i$ 以得到：

$$z_i = \frac{x_i - \bar{x}}{s}.$$

再次考虑女性身高数据集：

```python
heights[-5:]  # preview
## array([157. , 167.4, 159.6, 168.5, 147.8])
```

其平均值 $\bar{x}$ 和标准差 $s$ 等于：

```python
np.mean(heights), np.std(heights)
## (160.13679222932953, 7.062021850008261)
```

使用 `numpy`，标准化就像应用两个聚合函数和两个算术运算一样简单：

```python
heights_std = (heights-np.mean(heights))/np.std(heights)
heights_std[-5:]  # preview
## array([-0.44417764,  1.02848843, -0.07601113,  1.18425119, -1.74692071])
```

我们得到的结果有时被称为 *z 分数*。它们具有很好的可解释性：

- z 分数为 0 对应于等于样本平均值的观测值（完全平均）；
- z 分数为 1 是对于高于平均值 1 个标准差的数据点；
- z 分数为 -2 意味着它是低于平均值 2 个标准差的值；
以此类推。

由于它们的产生方式，z 分数的平均值始终为 0，它们的标准差为 1（通常存在微小的数值误差；参见第 5.5.6 节）：

```python
np.mean(heights_std), np.std(heights_std)
## (1.8920872660373198e-15, 1.0)
```

尽管原始身高是以厘米为单位测量的，但 z 分数是*无单位*的（厘米除以厘米）。

> **重要** 标准化使得在不同尺度上的测量值可以进行比较（想想：以厘米为单位的身高与以千克为单位的体重，或者苹果与橘子）。它对于钟形分布最有意义，特别是正态分布。第 6.1.2 节将介绍正态族的 2σ 规则（但不一定是其他模型！）。我们将了解到，我们可以*预期* 95% 的观测值的 z 分数在 -2 和 2 之间。此外，小于 -3 和大于 3 的 z 分数是极不可能的。

**练习 5.9** *我们有一位患者，其身高 z 分数为 1，体重 z 分数为 -1。我们如何解释这条信息？*

*对于一位体重 z 分数为 0 但 BMI z 分数为 2 的患者呢？*

顺便提一下，有时我们可能对执行某种形式的*稳健*标准化感兴趣（例如，对于有异常值或偏斜的数据）。在这种情况下，我们可以用中位数代替平均值，用四分位距代替标准差。

## 最小-最大缩放和裁剪

一种不太常见但仍然值得注意的变换称为*最小-最大缩放*，它涉及减去最小值然后除以极差，$(x - x_{(1)}) / (x_{(n)} - x_{(1)})$。

```python
x = np.array([-1.5, 0.5, 3.5, -1.33, 0.25, 0.8])
(x - np.min(x))/(np.max(x)-np.min(x))
## array([0.   , 0.4  , 1.   , 0.034, 0.35 , 0.46 ])
```

这里，最小值被映射到 0，最大值变为 1。我们要强调的是，在这种情况下，0.5 并不代表等于平均值的值（除非我们极其幸运）。

此外，*裁剪*可用于将所有小于 0 的值替换为 0，将大于 1 的值替换为 1。

```python
np.clip(x, 0, 1)
## array([0. , 0.5 , 1. , 0. , 0.25, 0.8 ])
```

当然，这个函数是灵活的：另一个常见的选择是裁剪到 [-1, 1]。请注意，此操作也可以通过向量化的成对最小值和最大值函数来组合：

```python
np.minimum(1, np.maximum(0, x))
## array([0. , 0.5 , 1. , 0. , 0.25, 0.8 ])
```

## 归一化（$l_2$；除以模长）

*归一化*是缩放给定向量使其具有*单位长度*。通常，我们所说的*长度*是指平方和的平方根，即欧几里得（$l_2$）范数，也称为*模长*：

$$\|(x_1, \dots, x_n)\| = \sqrt{x_1^2 + x_2^2 + \dots + x_n^2} = \sqrt{\sum_{i=1}^n x_i^2}.$$

它在 $n = 2$ 时的特例我们从学校就知道：向量 $(a, b)$ 的长度是 $\sqrt{a^2 + b^2}$，例如 $\|(1, 2)\| = \sqrt{5} \simeq 2.236$。此外，我们建议训练我们的大脑，以便下次看到 $\|\mathbf{x}\|^2$ 时，我们立即想到*平方和*。

因此，一个归一化的向量：

$$\frac{\mathbf{x}}{\|\mathbf{x}\|} = \left(\frac{x_1}{\|\mathbf{x}\|}, \frac{x_2}{\|\mathbf{x}\|}, \dots, \frac{x_n}{\|\mathbf{x}\|}\right),$$

可以通过以下方式确定：

```python
x = np.array([1, 5, -4, 2, 2.5])  # example vector
x/np.sqrt(np.sum(x**2))  # x divided by the Euclidean norm of x
## array([ 0.13834289,  0.69171446, -0.55337157,  0.27668579,  0.34585723])
```

**练习 5.10** *如果数据已经中心化（减去了平均值），归一化类似于标准化。证明我们可以通过缩放 $\sqrt{n}$ 从一个得到另一个。*

> **重要** 一个常见的误解是归一化应该使数据*更接近正态*分布。事实并非如此$^5$，因为我们在这里只是缩放（拉伸或收缩）观测值。

$^5$ (*) Box–Cox 变换 [11] 可以在某些数据集中帮助实现这一点。第 6 章将应用其特例：结果将发现 `incomes` 的对数服从正态分布（因此，`incomes` 服从对数正态分布）。通常，数据不服从正态分布并没有什么“错误”或“不好”。这只是在某些情况下具有的一个良好特性。

## 归一化（$l_1$；除以总和）

有时，我们可能对考虑曼哈顿（$l_1$）范数感兴趣：

$\|(x_1, \dots, x_n)\|_1 = |x_1| + |x_2| + \dots + |x_n| = \sum_{i=1}^n |x_i|$

即绝对值之和。

```python
x / np.sum(np.abs(x))
## array([ 0.06896552,  0.34482759, -0.27586207,  0.13793103,  0.17241379])
```

$l_1$ 归一化常用于非负值向量，其归一化后的版本可解释为*概率*或*比例*：介于0和1之间且总和为1（或等价地，100%）的值。

**示例 5.11** 给定一些分箱数据：

```python
c, b = np.histogram(heights, [-np.inf, 150, 160, 170, np.inf])
print(c)  # counts
## [ 306 1776 1773  366]
```

我们可以将计数转换为经验概率：

```python
p = c/np.sum(c)  # np.abs is not needed here
print(p)
## [ 0.07249467  0.42075338  0.42004264  0.08670931]
```

我们没有应用 `numpy.abs`，因为这些值已经是非负的。

#### 5.3.3 向量-向量情况

到目前为止，我们只在向量和标量上应用了 `*`、`+` 等运算符。所有算术运算符也可以应用于两个长度相等的向量。在这种情况下，它们将*逐元素*作用：从第一个操作数中取出每个元素，并与第二个参数中的*对应*元素组合：

```python
np.array([2, 3, 4, 5]) * np.array([10, 100, 1000, 10000])
## array([    20,    300,   4000,  50000])
```

我们看到左操作数中的第一个元素（2）乘以了右操作数中的第一个元素（10）。然后，我们将3乘以100（第二个对应元素），依此类推。二元运算符的这种行为源于向量代数中的常规约定，其中对 $x = (x_1, \dots, x_n)$ 和 $y = (y_1, \dots, y_n)$ 应用 +（或 -）恰好意味着：

$x + y = (x_1 + y_1, x_2 + y_2, \dots, x_n + y_n)$。

以这种方式（逐元素）使用其他运算符在数学中不太标准（例如，乘法可能表示点积），但在 `numpy` 中确实非常方便。

**示例 5.12** 让我们计算表达式 $h = -(p_1 \log p_1 + \cdots + p_n \log p_n)$ 的值，即 $h = -\sum_{i=1}^n p_i \log p_i$（熵）：

```python
p = np.array([0.1, 0.3, 0.25, 0.15, 0.12, 0.08])  # example vector
-np.sum(p*np.log(p))
## 1.6790818544987114
```

它涉及使用一元向量化减法（改变符号）、聚合函数（求和）、向量化数学函数（log）以及两个相同长度向量的逐元素乘法。

**示例 5.13** 假设我们想绘制两个数学函数：正弦函数 $f(x) = \sin x$ 和一个7次多项式 $g(x) = x - x^3/6 + x^5/120 - x^7/5040$，其中 $x$ 在区间 $[-\pi, 3\pi/2]$ 内。为此，我们可以使用向量化操作在足够多的点上探测 $f$ 和 $g$ 的值，然后使用 `matplotlib.pyplot.plot` 函数绘制图5.7中所示的内容。

```python
x = np.linspace(-np.pi, 1.5*np.pi, 1001)  # many points in the said interval
yf = np.sin(x)
yg = x - x**3/6 + x**5/120 - x**7/5040
plt.plot(x, yf, 'k-', label="f(x)")  # black solid line
plt.plot(x, yg, 'r:', label="g(x)")  # red dotted line
plt.legend()
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_108_0.png)

减少 $x$ 中的点数将揭示绘图函数实际上只是绘制了一系列直线段。计算机图形学本质上是离散的。

**练习 5.14** 使用单行代码，计算 nhanes_adult_female_height_2020⁶ 和 nhanes_adult_female_weight_2020⁷ 数据集中所有人的BMI向量。假设其中的第i个元素都指向同一个人。

## 5.4 向量索引

回顾第3.2.1节和第3.2.2节，Python中的序列对象（列表、元组、字符串、范围）支持标量和切片索引：

```python
x = [10, 20, 30, 40, 50]
x[1]  # scalar index: extract
## 20
x[1:2]  # slice index: subset
## [20]
```

numpy向量支持两种*额外的*索引器类型：整数序列和布尔序列。

### 5.4.1 整数索引

使用单个整数索引会*提取*特定元素：

```python
x = np.array([10, 20, 30, 40, 50])
x[0]  # the first
# 10
x[1]  # the second
## 20
x[-1]  # the last
## 50
```

我们也可以使用整数索引的向量列表，它返回一个包含指定索引处元素的子向量：

```python
x[ [0] ]
## array([10])
x[ [0, 1, -1, 0, 1, 0, 0] ]
## array([10, 20, 50, 10, 20, 10, 10])
x[ [] ]
## array([], dtype=int64)
```

方括号之间的空格只是为了提高可读性，因为 x[[0]] 看起来稍微晦涩一些。（这些双括号是什么？不，它是索引运算符内的一个列表。）

### 5.4.2 逻辑索引

也可以使用与被索引向量长度相同的逻辑向量进行子集化：

```python
x[ [True, False, True, True, False] ]
## array([10, 30, 40])
```

它返回了第一个、第三个和第四个元素（选择第一个，省略第二个，选择第三个，选择第四个，跳过第五个）。

这种索引类型作为*数据过滤*技术特别有用。知道关系向量运算符 `<`、`<=`、`==`、`!=`、`>=` 和 `>` 是逐元素执行的，就像 `+`、`*` 等一样，例如：

```python
x >= 30  # elementwise comparison
## array([False, False, True, True, True])
```

我们可以写：

```python
x[ x >= 30 ]  # indexing by a logical vector
## array([30, 40, 50])
```

表示“选择x中不小于30的元素”。当然，被索引的向量和指定过滤器的向量不必⁸相同：

```python
y = (x/10) % 2  # whatever
y  # equal to 0 if a number is a multiply of 10 times an even number
## array([1., 0., 1., 0., 1.])
x[ y == 0 ]
## array([20, 40])
```

> **重要** 遗憾的是，如果我们希望组合多个逻辑向量，我们不能使用 `and`、`or` 和 `not` 运算符。它们不是向量化的（这是语言层面的限制）。相反，在 `numpy` 中，我们使用 `&`、`|` 和 `~` 运算符。不幸的是，它们的优先级低于 `<`、`<=`、`==` 等。因此，必须对比较进行括号分组。

例如：

```python
x[ (20 <= x) & (x <= 40) ]  # check what happens if we skip the brackets
## array([20, 30, 40])
```

表示“x中介于20和40之间的元素”（大于等于20且小于等于40）。另外：

⁸ (*) 索引器首先被计算，其值作为参数传递给索引运算符。Python既不是符号编程语言，也不具备任何非标准求值技术。换句话说，[...] 不关心索引器是如何获得的。

```python
len(x[ (x < 15) | (x > 35) ])
## 3
```

计算x中小于15或大于35（不在15和35之间）的元素数量。

**练习 5.15** *仅计算身高在150至170厘米之间的女性的BMI。*

### 5.4.3 切片

就像普通列表一样，使用 `:` 进行切片可以获取给定范围内的索引处的元素，例如 from:to 或 from:to:by。

```python
x[:3]  # the first three elements
## array([10, 20, 30])
x[::2]  # every second element
## array([10, 30, 50])
x[1:4]  # from the second (inclusive) to the fifth (exclusive)
## array([20, 30, 40])
```

> **重要** 出于效率原因，切片返回现有数据的视图。它不必创建子集元素的独立副本：根据定义，切片范围是*规则的*。

换句话说，x及其切片版本共享相同的内存。当我们应用就地修改给定向量的操作时，这一点很重要，例如我们后续提到的 `sort` 方法。

```python
y = np.array([6, 4, 8, 5, 1, 3, 2, 9, 7])
y[::2] *= 10  # modifies parts of y in place
y  # has changed
## array([60, 4, 80, 5, 10, 3, 20, 9, 70])
```

这将y中的每个第二个元素乘以10（即 [6, 8, 1, 2, 7]）。另一方面，使用整数或逻辑向量索引总是返回一个副本。

```python
y[ [1, 3, 5, 7] ] *= 10  # modifies a new object and then forgets about it
y  # has not changed since the last modification
## array([60, 40, 80, 50, 10, 30, 20, 90, 70])
```

原始向量*没有*被修改，因为我们在一个*新的*（临时）对象上应用了 `*=`。

## 5.5 其他操作

### 5.5.1 累积和与迭代差分

回顾一下，`+` 运算符对两个向量进行逐元素操作，而 `numpy.sum` 函数将所有值聚合为一个值。我们有一个类似的函数，但向量化方式略有不同：`numpy.cumsum` 返回一个*累积和*向量：

```
np.cumsum([5, 3, -4, 1, 1, 3])
## array([5, 8, 4, 5, 6, 9])
```

它按顺序返回：第一个元素、前两个元素的和、前三个元素的和，……，直到所有元素的和。

*迭代差分*是某种逆操作：

```
np.diff([5, 8, 4, 5, 6, 9])
## array([ 3, -4, 1, 1, 3])
```

它返回第二个与第一个元素的差，然后是第三个与第二个的差，依此类推。结果向量比输入向量短一个元素。

在处理时间序列时，我们经常使用累积和和迭代差分，例如股票交易数据（例如，价格自前一天以来变化了多少？；第16.3.1节）或确定累积分布函数（第4.3.8节）。

### 5.5.2 排序

`numpy.sort` 函数返回给定向量的排序副本，即确定顺序统计量。

```
x = np.array([50, 30, 10, 40, 20, 30, 50])
np.sort(x)
## array([10, 20, 30, 30, 40, 50, 50])
```

另一方面，`sort` 方法对向量进行原地排序（并且不返回任何内容）。

```
x  # 排序前
## array([50, 30, 10, 40, 20, 30, 50])
x.sort()
x  # 排序后
## array([10, 20, 30, 30, 40, 50, 50])
```

**练习 5.16** 更关注混乱而非秩序的读者应该尝试一下 `numpy.random.permutation`：它会打乱给定向量中的元素。

### 5.5.3 处理并列观测值

一些统计方法，特别是针对连续数据⁹，假设向量中的所有观测值都是唯一的，即没有*并列*。然而，在现实生活中，某些值可能会被记录多次。例如，两名马拉松运动员可能以完全相同的时间完成比赛，数据可能被四舍五入到一定数量的小数位，或者观测值本身就是整数。因此，我们应该能够检测重复的条目。

**numpy.unique** 是处理并列观测值的主力工具。

```
x = np.array([40, 10, 20, 40, 40, 30, 20, 40, 50, 10, 10, 70, 30, 40, 30])
np.unique(x)
## array([10, 20, 30, 40, 50, 70])
```

它返回一个*排序*¹⁰的给定向量副本，并移除了重复项。

我们还可以获得相应的计数：

```
np.unique(x, return_counts=True)  # 返回一个长度为2的元组
## (array([10, 20, 30, 40, 50, 70]), array([3, 2, 3, 5, 1, 1]))
```

这可以帮助确定向量中的所有值是否唯一：

```
np.all(np.unique(x, return_counts=True)[1] == 1)
## False
```

> **练习 5.17** 试用 **numpy.unique** 的 *return_index* 参数。它允许精确定位每个唯一值首次出现的索引。

### 5.5.4 确定排序置换和排名

**numpy.argsort** 返回一个索引序列，该序列可以得到给定向量的有序版本（即一个排序置换）。

```
x = np.array([50, 30, 10, 40, 20, 30, 50])
np.argsort(x)
## array([2, 4, 1, 5, 3, 0, 6])
```

这意味着最小的元素在索引2处，然后第二小的在索引4处，第三小的在索引1处，等等。因此：

```
x[np.argsort(x)]
## array([10, 20, 30, 30, 40, 50, 50])
```

等同于 **numpy.sort(x)**。

> 注意 (**) 如果 x 中存在并列观测值，`numpy.argsort(x, kind="stable")` 将使用*稳定*排序算法（timsort¹¹，归并排序的一种变体），这保证了排序置换是唯一的：并列元素按出现顺序排列。

接下来，`scipy.stats.rankdata` 返回一个*排名*向量。

```
x = np.array([50, 30, 10, 40, 20, 30, 50])
scipy.stats.rankdata(x)
## array([6.5, 3.5, 1. , 5. , 2. , 3.5, 6.5])
```

元素10是最小的（比如说，“获胜者”，最快的选手）。因此，它排名第一。两个并列的30是领奖台上的第三/第四名（并列）。因此，它们获得平均排名3.5。依此类推。

顺便提一下，*非参数*统计（我们不对底层数据分布做任何特定假设）中有许多方法是基于排名的。特别是，第9.1.4节将涵盖斯皮尔曼相关系数。

**练习 5.18** *查阅 `scipy.stats.rankdata` 的手册页，并测试处理并列的各种方法。*

**练习 5.19** *排名除以样本长度有什么解释？*

> 注意 (**) 对表示索引置换的向量调用 `numpy.argsort` 会生成其逆置换。特别是，`np.argsort(np.argsort(x, kind="stable"))+1` 等同于 `scipy.stats.rankdata(x, method="ordinal")`。

### 5.5.5 搜索特定索引（argmin, argmax）

`numpy.argmin` 和 `numpy.argmax` 返回可以在给定向量中找到最小和最大观测值的索引。

```
x = np.array([50, 30, 10, 40, 20, 30, 50])
np.argmin(x), np.argmax(x)
## (2, 0)
```

使用数学符号，前者表示为：

$$i = \arg \min_j x_j,$$

我们读作“令 *i* 为序列中最小元素的索引”。或者，它是*最小值的自变量*，当：

$$x_i = \min_j x_j,$$

即第 *i* 个元素是最小的。

如果有多个最小值或最大值，则返回最左边的索引。

我们可以使用 `numpy.flatnonzero` 来获取逻辑向量中元素等于 `True` 的索引（第11.1.2节提到，值等于零被视为逻辑 `False`，在所有其他情况下视为 `True`）。例如：

```
np.flatnonzero(x == np.max(x))
## array([0, 6])
```

这是 `numpy.argmax` 的一个版本，让我们决定如何处理并列的最大值（这里有两个）。

**练习 5.20** *设 x 是一个可能有并列的向量。创建一个表达式，返回一个随机选择的索引，该索引指向样本最大值之一。*

### 5.5.6 处理舍入和测量误差

数学告诉我们（简单的证明留给读者作为练习），给定向量 $x$ 的中心化版本 $y = x - \bar{x}$ 的算术平均值为0，即 $\bar{y} = 0$。当然，在计算机上也是如此。但是，真的如此吗？

```
heights_centred = (heights - np.mean(heights))
np.mean(heights_centred) == 0
## False
```

平均值实际上等于：

```
np.mean(heights_centred)
## 1.3359078775153175e-14
```

这*几乎*是零（0.0000000000000134），但不是*精确*零（对工程师来说是零，对数学家来说不是）。我们在第5.3.2节标准化向量（涉及中心化）时看到了类似的结果。

> **重要** 计算机上的所有浮点运算$^{12}$（不仅在Python中）都是以15-17位十进制数字的*有限*精度执行的。

我们从学校就知道这一点。例如，某些分数不能表示为小数。当要求将它们相加或相乘时，我们总是必须应用一些舍入，最终导致精度损失。我们知道 1/3 + 1/3 + 1/3 = 1，但使用一位小数的十进制表示，我们得到 0.3 + 0.3 + 0.3 = 0.9。使用两位精度，我们得到 0.33 + 0.33 + 0.33 = 0.99。依此类推。当使用有限精度时，这个和永远不会精确等于1。

$^{12}$ IEEE浮点算术标准（IEEE 754）定义的双精度 `float64` 格式。

> **注意** 我们的数据本质上通常是不精确的。当被问及人们的身高时，他们很少会提供非整数答案（假设他们知道自己的身高并且没有撒谎，但这是另一回事）。我们很可能得到四舍五入到0位小数的数据。在我们的身高数据集中，精度稍高一些：

```
heights[:6]  # 预览
## array([160.2, 152.7, 161.2, 157.4, 154.6, 144.7])
```

但仍然，我们预期存在一些固有的*观测误差*。

此外，一个阶段引入的误差会传播到后续操作中。例如，身高数据不一定准确，这使得它们的聚合（如均值）也是*近似*的。大多数情况下，误差应该或多或少会相互抵消，但在极端情况下，它们可能导致不良后果（例如线性回归中的某些模型矩阵；参见第9.2.9节）。

**练习 5.21** 计算NHANES研究中所有女性的BMI。确定它们的算术平均值。将其与四舍五入到1、2、3、4等位小数的BMI计算出的算术平均值进行比较。

不过，没有理由恐慌。要记住的规则如下。

> **重要** 由于浮点值精确到几位小数，我们必须避免使用 `==` 运算符进行比较，该运算符测试*精确相等性*。

当需要比较时，我们需要考虑一些误差范围 ε > 0。理想情况下，我们不是测试 x == y，而是检查*绝对误差*：

$$|x - y| \leq \varepsilon,$$

或者，假设 y ≠ 0，检查*相对误差*：

$$\frac{|x - y|}{|y|} \leq \varepsilon.$$

例如，`numpy.allclose(x, y)` 检查（默认情况下）对于两个向量中的所有对应元素，是否满足 `numpy.abs(x-y) <= 1e-8 + 1e-5*numpy.abs(y)`，这是两种测试的组合。

```
np.allclose(np.mean(heights_centred), 0)
## True
```

为了避免意外的错误，即使是像 x >= 0 这样的不等式测试，也应该以例如 x >= 1e-8 的方式进行。

> 注意 (*) 另一个问题是，计算机上的浮点数使用二进制而非十进制。因此，一些我们认为可以精确表示的分数，实际上需要无限多位二进制位。因此，它们会受到舍入误差的影响。

```python
0.1 + 0.1 + 0.1 == 0.3  # 显然
## False
```

这是因为 0.1、0.1+0.1+0.1 和 0.3 在计算机中的实际表示分别是：

```python
print(f"{0.1:.19f}, {0.1+0.1+0.1:.19f}, and {0.3:.19f}.")
## 0.1000000000000000056, 0.3000000000000000444, and 0.2999999999999999889.
```

关于数值不精确性主题的推荐入门参考文献是 [42]；更全面的数值分析处理可参见 [49, 57]。

### 5.5.7 使用列表推导式向量化标量操作

形如 [ expression for name in iterable ] 的列表推导式是 Python 的基础部分。它们基于给定可迭代对象中各个元素的转换版本来创建列表。因此，当手头的任务无法通过向量化的 numpy 函数解决时，它们可能会派上用场。

例如，以下是生成一些正自然数平方的方法：

```python
[ i**2 for i in range(1, 11) ]
## [1, 4, 9, 16, 25, 36, 49, 64, 81, 100]
```

结果可以传递给 numpy.array 以将其转换为向量。此外，给定一个示例向量：

```python
x = np.round(np.random.rand(9)*2-1, 2)
x
## array([ 0.86, -0.37, -0.63, -0.59,  0.14,  0.19,  0.93,  0.31,  0.5 ])
```

如果我们希望过滤掉所有非正元素，可以这样写：

```python
[ e for e in x if e > 0 ]
## [0.86, 0.14, 0.19, 0.93, 0.31, 0.5]
```

我们也可以使用形如 x_true if cond else x_false 的三元运算符，根据 cond 的真假值返回 x_true 或 x_false。

```python
e = -2
e**0.5 if e >= 0 else (-e)**0.5
## 1.4142135623730951
```

结合列表推导式，我们可以这样写：

```python
[ round(e**0.5 if e >= 0 else (-e)**0.5, 2) for e in x ]
## [0.93, 0.61, 0.79, 0.77, 0.37, 0.44, 0.96, 0.56, 0.71]
```

这计算了绝对值的平方根。

还有一个工具可以将标量函数向量化，使其能够应用于 numpy 向量：

```python
def clip01(x):
    """clip to the unit interval"""
    if x < 0:    return 0
    elif x > 1:  return 1
    else:        return x

clip01s = np.vectorize(clip01)  # returns a function object
clip01s([0.3, -1.2, 0.7, 4, 9])
## array([0.3, 0. , 0.7, 1. , 1. ])
```

总的来说，向量化的 numpy 函数能带来更快、更易读的代码。然而，如果相应的操作不可用（例如字符串处理、读取多个文件），列表推导式可以作为其合理的替代方案。

**练习 5.22** 使用向量化的 numpy 函数编写上述表达式的等效版本。此外，使用基础 Python 列表、for 循环和 list.append 方法（从一个空列表开始存储结果）来实现它们。使用 timeit 模块比较不同方法在大型向量上的运行时间。

## 5.6 练习

**练习 5.23** 使用 numpy 向量而非普通 Python 列表有哪些好处？有哪些缺点？

**练习 5.24** 在比较男性和女性身高时，如何解释算术平均数、中位数、标准差、四分位距和偏度可能不同的值？

**练习 5.25** 数字具有某种科学性和神奇性，使我们以某种尊重的态度对待它们。然而，考虑到有许多可能的数据聚合方式，存在一种风险，即某方可能会进行选择性报告：报告能将分析对象描绘得好或坏的值，例如，选择平均数而不是中位数，反之亦然。对此有什么办法吗？

**练习 5.26** 尽管从数学上讲，所有度量都可以在所有数据上计算，但这并不意味着这样做总是有意义的。例如，某些分布的偏度为 0。然而，我们不应自动假设它们是令人愉悦的对称钟形分布（例如，这可能是一个双峰分布）。我们始终应该可视化我们的数据。请给出一些需要对所得聚合值持批判态度的数据集示例。

**练习 5.27** 给出一些应用简单数据整理可以显著改变所选样本聚合值的例子。

**练习 5.28** 给出标准化、归一化和最小-最大缩放的数学定义、用例和解释。

**练习 5.29** `numpy.log` 和 `numpy.exp` 之间有什么关系？`numpy.log` 与 `numpy.log10`、`numpy.cumsum` 与 `numpy.diff`、`numpy.min` 与 `numpy.argmin`、`numpy.sort` 与 `numpy.argsort`，以及 `scipy.stats.rankdata` 与 `numpy.argsort` 呢？

**练习 5.30** `numpy.trunc`、`numpy.floor`、`numpy.ceil` 和 `numpy.round` 之间有什么区别？

**练习 5.31** 当我们对两个不同长度的向量应用 `+` 时会发生什么？

**练习 5.32** 列出索引向量的四种通用方式。

**练习 5.33** 表达式 `x[ x >= 0 and x <= 1 ]`（其中 x 是数值向量）有什么问题？`x[ x >= 0 & x <= 1 ]` 呢？

**练习 5.34** 切片返回现有数据的视图意味着什么？

**练习 5.35** (**) 思考这句著名的<sup>13</sup>名言：并非所有能被计数的东西都重要，也并非所有重要的东西都能被计数。

**练习 5.36** (**) 成为数据科学家可能是一份令人沮丧的工作，尤其是当你关心某些事业时。思考：一些重要的东西可以被计数，但我们不会去计数它们，因为我们超出了预算，或者因为我们愚蠢的公司经理根本不在乎。

**练习 5.37** (**) 成为数据科学家可能是一份令人沮丧的工作，尤其是当你关心真相时。思考：一些重要的东西可以被计数，但我们不会去计数它们，因为某些人可能会被冒犯或感到不快。

**练习 5.38** (**) 假设你成为了一个生活在某个偏远岛屿上的国家的仁慈独裁者。你将如何衡量你的人民是否幸福？假设你需要提出三个量化度量（关键绩效指标）。如果你的政策制定完全专注于优化这些 KPI，会发生什么？同样的问题放在你的公司和员工的背景下呢？思考一下在生活的其他领域可能会出什么问题。

# 6 连续概率分布

成功的数据分析师在其职业生涯中会处理数百或数千个数据集。从长远来看，在某种程度上，其中大多数会被认为是*无聊的*（指数据集，而非分析师）。这是因为只有少数几种常见的模式会反复出现。特别是，前面提到的钟形和右偏度在所谓的现实世界中相当普遍。然而，令人惊讶的是，这正是事情变得科学和有趣的时候，使我们能够在*适当的概括层次*上研究各种现象。

从数学上讲，直方图形状中的这种理想化模式可以使用*连续实值随机变量*的*概率密度函数*的概念来形式化。直观地说¹，如果我们为整个*总体*（例如，目前生活在地球及以外的所有女性，或者通过独立查询相同底层数据生成过程获得的极大数据样本）绘制直方图，使得所有条形的总面积等于 1 且分箱大小非常小，那么就会出现一条平滑的曲线，即 PDF。另一方面，*实值随机变量*是一个生成定量数据的理论过程。从这个角度来看，手头的*样本*被假定为从给定分布中*抽取*；它是底层过程的*实现*。

我们不打算将本书写成概率论和数学统计的课程。相反，是一门为它们做铺垫并激发兴趣的课程（例如，[22, 39, 41, 80]）。因此，我们的定义必须简化，以便易于理解。因此，我们将考虑以下特征描述。

> **重要** (*) 我们称一个可积函数 $f : \mathbb{R} \to \mathbb{R}$ 为*概率密度函数*，如果对所有 $x$ 有 $f(x) \geq 0$ 且 $\int_{-\infty}^{\infty} f(x) \, dx = 1$。换句话说，$f$ 是非负的，并且经过归一化，使得整个曲线下的总面积为 1。

对于任何 $a < b$，我们将 $\int_{a}^{b} f(x) \, dx$（即 $f(x)$ 曲线在 $x$ 介于 $a$ 和 $b$ 之间部分下的面积）视为底层实值随机变量落入区间 $[a, b]$ 的概率。

某些分布比其他分布出现得更频繁，并且似乎特别适合经验数据或其部分 [28]。在本章中，我们回顾一些值得注意的概能力分布：正态、对数正态、帕累托和均匀分布族（本课程中我们也会提及卡方、柯尔莫哥洛夫和指数分布）。

## 6.1 正态分布

*正态（高斯）分布*具有典型的、对称的钟形密度曲线。它由两个参数描述：

- $\mu \in \mathbb{R}$ 是其期望值，概率密度函数以该值为中心，
- $\sigma > 0$ 是标准差，表示分布围绕 $\mu$ 的离散程度。

$N(\mu, \sigma)$ 的概率密度函数（参见图 6.1）由下式给出：

$$f(x) = \frac{1}{\sqrt{2\pi\sigma^2}} \exp\left(-\frac{(x-\mu)^2}{2\sigma^2}\right).$$

![](img/b42e1a7cd7379b89aa232eff22c40592_121_0.png)

### 6.1.1 参数估计

一门数理统计课程可能会告诉我们，样本算术平均值 $\bar{x}$ 和标准差 $s$ 是上述参数的自然、统计性质良好的*估计量*。如果所有观测值确实都是独立地从 $N(\mu, \sigma)$ 中抽取的，那么我们*预期* $\bar{x}$ 和 $s$ 会大致等于 $\mu$ 和 $\sigma$。此外，样本量越大，误差越小。

回顾身高数据集（来自 NHANES 研究的女性）及其在图 4.2 中的钟形直方图。

```python
heights = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/nhanes_adult_female_height_2020.txt")
n = len(heights)
n
## 4221
```

让我们估计正态分布的上述参数：

```python
mu = np.mean(heights)
sigma = np.std(heights, ddof=1)
mu, sigma
## (160.13679222932953, 7.062858532891359)
```

在数学上，我们将这两个量记为 $\hat{\mu}$ 和 $\hat{\sigma}$（带帽子的 mu 和 sigma），以强调它们仅仅是描述整个总体的未知理论参数 $\mu$ 和 $\sigma$ 的粗略估计。顺便提一下，在此上下文中，所要求的 `ddof=1` 估计量具有稍好的统计性质。

图 6.2 显示了拟合的密度函数，即我们使用 `scipy.stats.norm.pdf` 计算的 $N(160.1, 7.06)$ 的概率密度函数，叠加在直方图之上。

```python
plt.hist(heights, density=True, color="lightgray", edgecolor="black")
x = np.linspace(np.min(heights), np.max(heights), 1000)
plt.plot(x, scipy.stats.norm.pdf(x, mu, sigma), "r--",
    label=f"PDF of N({mu:.1f}, {sigma:.2f})")
plt.ylabel("Density")
plt.legend()
plt.show()
```

我们向 `matplotlib.pyplot.hist` 传递了 `density=True`，以将条形的高度归一化，使其总面积为 1。

乍一看，密度曲线与直方图匹配得非常好。在继续概述更严格地评估拟合优度的方法之前，我们应该大力赞扬获得数据集理想化*模型*的潜在好处。

### 6.1.2 数据模型很有用

如果（假设，假定，条件是）我们的样本*确实*是遵循给定分布的独立随机变量的一个实现，或者数据分析师判断这种近似可能是合理或有益的，那么我们可以将它们*简化*为仅仅几个参数。

![](img/b42e1a7cd7379b89aa232eff22c40592_123_0.png)

图 6.2. 身高数据集的直方图和拟合正态分布的概率密度函数。

我们可以冒险假设身高数据遵循参数为 $\mu = 160.1$ 和 $\sigma = 7.06$ 的正态分布（假设 1 和假设 2）。请注意，选择分布族是一回事，而我们估计底层参数的方式$^2$（在我们的例子中，我们使用上述的 $\hat{\mu}$ 和 $\hat{\sigma}$）是另一回事。

创建数据模型不仅节省存储空间和计算时间，而且——基于我们从概率与统计课程中学到的知识（通过对正态概率密度函数进行适当的积分）——我们可以推断出诸如以下事实：

- 约 68% 的女性（即*大多数*）身高在 $\mu \pm \sigma$ 范围内（$1\sigma$ 法则），
- 约 95% 的女性（即*最典型*的）身高在 $\mu \pm 2\sigma$ 范围内（$2\sigma$ 法则），
- 约 99.7% 的女性（即*几乎全部*）身高在 $\mu \pm 3\sigma$ 范围内（$3\sigma$ 法则）。

此外，如果我们知道男性的身高分布也是正态的，只是参数不同（剧透：$N(173.8, 7.66)$），我们就可以对两个样本进行一些比较。例如，我们可以计算一个身高 155 厘米的路人实际上是男性的概率。

> $^2$ (*) 有时我们会有多个点估计量可供选择，如果数据质量不高（例如包含异常值），其中一些可能比其他更合适。例如，在正态模型中，可以证明我们也可以通过样本中位数和 IQR/1.349 来估计 $\mu$ 和 $\sigma$。
>
> (**) 也有可能我们必须通过数值优化来获得概率分布参数的估计值，因为没有已知的显式公式。例如，对于正态分布族，最大似然估计问题涉及最小化 $\mathcal{L}(\mu, \sigma) = \sum_{i=1}^n \left( \frac{(x_i - \mu)^2}{\sigma^2} + \log \sigma^2 \right)$ 关于 $\mu$ 和 $\sigma$（这里，我们很幸运，其解恰好是样本均值和标准差）。

**练习 6.1** *不同的制造业（例如服装业）如何利用此类模型？在处理现实世界的复杂性时，简化是必要的吗？替代方案是什么？*

此外，假设一个特定模型使我们能够使用一系列*参数化*统计方法（这些方法是为相应的概率分布族推导出来的），例如，用于比较期望值的 t 检验。

> **重要提示** 我们在实践中应用任何工具之前，都应该始终验证其假设。特别是，我们很快就会发现英国的年收入不是正态分布的。因此，在它们的情况下，我们绝不能引用上述的 $2\sigma$ 法则。锤子既不会吠叫，也不能用作螺丝刀。就是这样。

## 6.2 评估拟合优度

### 6.2.1 比较累积分布函数

钟形直方图在现实世界的数据中相当常见：例如，物理实验中的测量误差和标准化测试（如 IQ 和其他能力分数）的结果往往至少近似地呈这种分布。如果我们渴望更精确，有一种更好的方法来评估样本偏离假设分布的程度。即，我们可以测量某个理论*累积分布函数*（CDF）与经验累积分布函数（ECDF，我们在第 4.3.8 节中定义过）之间的差异。

> **重要提示** 如果 $f$ 是概率密度函数，那么相应的理论累积分布函数定义为 $F(x) = \int_{-\infty}^{x} f(t)\,dt$，即相应随机变量小于或等于 $x$ 的概率。根据定义$^3$，每个累积分布函数的值域在单位区间（$[0, 1]$）内，并且是非递减的。

对于正态分布族，理论累积分布函数的值可以通过调用 `scipy.stats.norm.cdf` 来计算；参见下面的图 6.4。

图 6.3 描绘了 $N(160.1, 7.06)$ 的累积分布函数和身高数据集的经验累积分布函数。这看起来匹配得非常好。

```python
x = np.linspace(np.min(heights), np.max(heights), 1001)
probs = scipy.stats.norm.cdf(x, mu, sigma)  # 在多个点上采样 CDF
```

$^3$ 任何实值随机变量 $X$ 的概率分布都可以通过一个非递减、右（向上）连续函数 $F : \mathbb{R} \to [0, 1]$ 唯一定义，使得 $\lim_{x \to -\infty} F(x) = 0$ 且 $\lim_{x \to \infty} F(x) = 1$，此时 $\Pr(X \leq x) = F(x)$。概率密度函数仅对连续随机变量存在，并定义为 $F$ 的导数。

```python
plt.plot(x, probs, "r--", label=f"CDF of N({mu:.1f}, {sigma:.2f})")
heights_sorted = np.sort(heights)
plt.plot(heights_sorted, np.arange(1, n+1)/n,
    drawstyle="steps-post", label="Empirical CDF")
plt.xlabel("$x$")
plt.ylabel("Prob(height $\leq x$)")
plt.legend()
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_125_0.png)

图 6.3. 身高数据集的经验累积分布函数和拟合的正态累积分布函数：拟合得非常好。

**示例 6.2** $F(b) - F(a) = \int_a^b f(t) dt$ 是生成一个值在区间 $[a, b]$ 内的概率。让我们计算与 $3\sigma$ 法则相关的概率：

```python
F = lambda x: scipy.stats.norm.cdf(x, mu, sigma)
F(mu+3*sigma) - F(mu-3*sigma)
## 0.9973002039367398
```

总结经验累积分布函数 $\hat{F}_n$ 与给定理论累积分布函数 $F$ 之间差异的一种常用方法是计算最大绝对偏差：

$$\hat{D}_n = \sup_{t \in \mathbb{R}} |\hat{F}_n(t) - F(t)|,$$

其中上确界是最大值的连续版本。我们有：

$$\hat{D}_n = \max \left\{ \max_{k=1,\dots,n} \left\{ \left| \frac{k-1}{n} - F(x_{(k)}) \right| \right\}, \max_{k=1,\dots,n} \left\{ \left| \frac{k}{n} - F(x_{(k)}) \right| \right\} \right\},$$

即，$F$ 只需要在排序后的输入样本的 $n$ 个点上进行探测。

def compute_Dn(x, F):  # 等价于 scipy.stats.kstest(x, F)[0]
    Fx = F(np.sort(x))
    n = len(x)
    k = np.arange(1, n+1)  # 1, 2, ..., n
    Dn1 = np.max(np.abs((k-1)/n - Fx))
    Dn2 = np.max(np.abs(k/n - Fx))
    return max(Dn1, Dn2)

如果差异足够小，那么我们可以认为正态模型能够很好地描述数据。

```
Dn = compute_Dn(heights, F)
Dn
## 0.010470976524201148
```

这里的情况确实如此：我们可以估计某人身高达到任意给定高度的概率，其误差小于约1.05%。

### 6.2.2 比较分位数

Q-Q图（分位数-分位数图或概率图）是另一种用于比较两个分布的图形方法。这一次，我们不再处理累积分布函数F，而是处理相关的分位数函数Q。

> **重要提示** 给定一个连续累积分布函数F，对应的分位数函数Q恰好是其反函数，即对于所有p ∈ (0, 1)，我们有Q(p) = F⁻¹(p)。

理论分位数可以通过`scipy.stats.norm.ppf`函数生成；参见图6.4。这里，`ppf`代表百分点函数，这是上述Q的另一个（尽管相当晦涩的）名称。

**示例6.3** 在我们的N(160.1, 7.06)分布的身高数据集中，Q(0.9)是90%女性人口未超过的身高。换句话说，只有10%的美国女性身高高于：

```
scipy.stats.norm.ppf(0.9, mu, sigma)
## 169.18820963937648
```

Q-Q图将样本分位数与相应的理论分位数进行对比绘制。在第5.1.1节中，我们提到文献中存在几种可能的定义。因此，我们有一定的灵活性。为简单起见，我们不使用

⁴ 样本量越大，我们对这种差异的容忍度就越低；参见第6.2.3节。
⁵ 更一般地，对于任意F，Q是其广义逆，定义为对于任何p ∈ (0, 1)，Q(p) = inf{x : F(x) ≥ p)}，即使得抽取值不大于x的概率至少为p的最小x。

![](img/b42e1a7cd7379b89aa232eff22c40592_127_0.png)

图6.4. 一些正态分布的累积分布函数（左）和分位数函数（作为累积分布函数的反函数；右）。

numpy.quantile，我们将假设$i/(n+1)$分位数$^6$等于$x_{(i)}$，即给定样本$(x_1, x_2, ..., x_n)$中第$i$小的值，并且只考虑$i = 1, 2, ..., n$。这样，我们缓解了当理论分布的0-或1-分位数，即$Q(0)$或$Q(1)$，不是有限值时出现的问题（对于正态分布族来说就是这种情况）。

```python
def qq_plot(x, Q):
    """
    绘制Q-Q图，给定：
    * x - 数据样本（向量）
    * Q - 理论分位数函数
    """
    n = len(x)
    q = np.arange(1, n+1)/(n+1)    # 1/(n+1), 2/(n+2), ..., n/(n+1)
    x_sorted = np.sort(x)          # 样本分位数
    quantiles = Q(q)                # 理论分位数
    plt.plot(quantiles, x_sorted, "o")
    plt.axline((x_sorted[n//2], x_sorted[n//2]), slope=1,
               linestyle=":", color="gray")  # 恒等线
```

图6.5描绘了我们示例数据集的Q-Q图。

```python
qq_plot(heights, lambda q: scipy.stats.norm.ppf(q, mu, sigma))
plt.xlabel(f"N({mu:.1f}, {sigma:.2f})的分位数")
plt.ylabel("样本分位数")
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_128_0.png)

理想情况下，我们希望点都排列在$y = x$线上。在我们的案例中，尾部存在一些小的差异$^7$（例如，最小的观测值略小于预期，最大的观测值大于预期），尽管对于小样本和某些分布族来说，这是一种相当*常见*的行为。然而，总体而言，我们可以说观察到了良好的拟合。

### 6.2.3 柯尔莫哥洛夫-斯米尔诺夫检验（$^*$）

为了更科学，我们可以引入一种更正式的方法来评估拟合质量。它将使我们能够检验零假设，即给定的经验分布$\hat{F}_n$与理论连续累积分布函数$F$没有*显著*差异：

> $$\begin{cases} H_0 : & \hat{F}_n = F & (\text{零假设}) \\ H_1 : & \hat{F}_n \neq F & (\text{双侧备择假设}) \end{cases}$$

流行的柯尔莫哥洛夫和斯米尔诺夫拟合优度检验可以为我们提供一个保守区间，该区间给出了经验累积分布函数与理论累积分布函数之间最大偏差$\hat{D}_n$的可接受值，作为$n$的函数。

也就是说，如果*检验统计量*$\hat{D}_n$小于某个*临界值*$K_n$，那么我们将认为

$^7$ ($^*$) 我们可以使用皮尔逊线性相关系数来（非正式地）量化拟合优度；参见第9.1.1节。

差异不显著。这是为了考虑到现实可能偏离理想情况。第6.4.4节提到，即使对于真正来自假设分布的样本，也存在一些固有的变异性。我们需要有一定的容忍度。

一本权威的数理统计教科书会告诉我们（并证明），在假设$\hat{F}_n$是来自*真正*由连续累积分布函数$F$生成的$n$个独立变量的样本的经验累积分布函数的情况下，随机变量$\hat{D}_n = \sup_{t \in \mathbb{R}} |\hat{F}_n(t) - F(t)|$服从参数为$n$的柯尔莫哥洛夫分布。

换句话说，如果我们从$F$生成许多长度为$n$的样本，并为每个样本计算$\hat{D}_n$，我们期望其分布如图6.6所示，该图是通过参考`scipy.stats.kstwo`获得的。

![](img/b42e1a7cd7379b89aa232eff22c40592_129_0.png)

临界值$K_n$的选择涉及我们以下愿望之间的权衡：

- 当零假设为真时接受它（数据*确实*来自$F$），以及
- 当它为假时拒绝它（数据遵循其他分布，即差异足够显著）。

不幸的是，这两个需求是相互排斥的。

在频率派假设检验的框架中，我们假设犯前一种错误的某个固定上限（*显著性水平*），我们称之为*第一类错误*。我们建议采用的一个很好的保守（以好的方式）值是$\alpha = 0.001 = 0.1\%$，即每1000个真正来自$F$的样本中，只有1个会被错误地拒绝为不来自$F$。

这样的$K_n$可以通过考虑柯尔莫哥洛夫分布的累积分布函数的反函数$\Xi_n$来确定。即，$K_n = \Xi_n^{-1}(1-\alpha)$：

```
alpha = 0.001  # 显著性水平
scipy.stats.kstwo.ppf(1-alpha, n)
## 0.029964456376393188
```

在我们的案例中，$\hat{D}_n < K_n$，因为$0.01047 < 0.02996$。我们得出结论，我们的经验（身高）分布与假设的分布$N(160.1, 7.06)$没有显著差异（在0.1%的显著性水平下）。换句话说，我们没有足够的证据反对数据是正态分布的陈述。这是无罪推定：它们足够正态。

我们将在第6.4.4节和第12.2.6节回到这个讨论。

## 6.3 其他值得注意的分布

### 6.3.1 对数正态分布

我们说一个样本是*对数正态分布*的，如果它的对数是正态分布的。这种行为在生物学和医学（活体组织大小）、社会科学（性伴侣数量）或技术（文件大小）中经常观察到。图6.7表明，对于英国纳税人的收入$^8$，情况可能也是如此。

```
income = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/uk_income_simulated_2020.txt")
plt.hist(np.log(income), bins=30, color="lightgray", edgecolor="black")
plt.ylabel("计数")
plt.show()
```

因此，让我们继续拟合对数正态模型$LN(\mu, \sigma)$。该过程类似于正态情况，但这次我们基于观测值的对数来确定均值和标准差：

```
lmu = np.mean(np.log(income))
lsigma = np.std(np.log(income), ddof=1)
lmu, lsigma
## (10.314409794364623, 0.5816585197803816)
```

$^8$ 除了少数极其富有的人，他们本身就很有趣；参见第6.3.2节，我们讨论帕累托分布。

### 6.3.2 帕累托分布

让我们再次审视美国城市的人口数据：

```python
cities = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" + 
    "teaching-data/master/other/us_cities_2000.txt")
len(cities), sum(cities)  # 城市数量，总人口
## (19447, 175062893.0)
```

图6.10展示了城市规模的对数尺度直方图。它看起来又像是一个对数正态分布，读者们可以在闲来无事、兴致盎然时自行拟合。（不过，说真的，还有什么比做统计更令人愉快的事吗？嗯，可能还真有。）

```python
logbins = np.geomspace(np.min(cities), np.max(cities), 21)
plt.hist(cities, bins=logbins, color="lightgray", edgecolor="black")
plt.xscale("log")
plt.ylabel("Count")
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_134_0.png)

图6.10. 完整城市数据集的直方图。注意x轴采用的是对数尺度。

然而，这次我们关注的不是*典型*情况，而是某种意义上*异常*或*极端*的情况。就像在第4.3.7节中一样，让我们通过考虑人口在10,000或以上的城市，来观察城市规模分布的*截断*版本。

```python
s = 10_000
large_cities = cities[cities >= s]  # 原始数据集的右尾部分
len(large_cities), sum(large_cities)  # 城市数量，总人口
## (2696, 146199374.0)
```

在双对数尺度上绘制它，可以通过额外调用`plt.yscale("log")`来实现，这留作练习。这样做会得到一个类似于图6.11的图形，它揭示了一些显著的现象。在双对数尺度上，柱状图的顶部大致排列成一条直线。有许多数据集都表现出这种行为。我们说它们遵循*幂律*（这里的幂是算术意义上的，而非政治意义上的）。

*帕累托分布*（I型）族具有典型的类幂律密度。它由两个参数标识：

- （`scipy`所称的）尺度参数 $s > 0$，等于从0点的偏移量，
- 形状参数 $\alpha > 0$，控制着上述直线在双对数尺度上的斜率。

$P(\alpha, s)$ 的概率密度函数对于 $x \ge s$ 由下式给出：

$$f(x) = \frac{\alpha s^\alpha}{x^{\alpha+1}},$$

且当 $x < s$ 时，$f(x) = 0$。

$s$ 通常取样本最小值（在我们的案例中即为10,000）。$\alpha$ 可以通过观测值缩放对数的均值的倒数来估计：

```python
alpha = 1/np.mean(np.log(large_cities/s))
alpha
## 0.9496171695997675
```

图6.11的左侧在双对数尺度上比较了理论密度和经验直方图。右侧给出了相应的双对数尺度Q-Q图。我们看到，最大城市的人口被高估了。模型本可以更好，但城市仍在发展，不是吗？

```python
plt.subplot(1, 2, 1)
logbins = np.geomspace(s, np.max(large_cities), 21)  # 分箱边界
plt.hist(large_cities, bins=logbins, density=True,
         color="lightgray", edgecolor="black")
plt.plot(logbins, scipy.stats.pareto.pdf(logbins, alpha, scale=s),
         "r--", label=f"PDF of P({alpha:.3f}, {s})")
plt.ylabel("Density")
plt.xscale("log")
plt.yscale("log")
plt.legend()

plt.subplot(1, 2, 2)
qq_plot(large_cities, lambda q: scipy.stats.pareto.ppf(q, alpha, scale=s))
plt.xlabel(f"Quantiles of P({alpha:.3f}, {s})")
plt.ylabel("Sample quantiles")
plt.xscale("log")
plt.yscale("log")

plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_136_0.png)

图6.11. large_cities数据集与拟合的帕累托分布密度在双对数尺度上的直方图（左）和Q-Q图（右）。

**示例 6.7** (*) 我们可能也热衷于验证，随机选择一个城市其规模至少达到给定值的概率预测得有多准确。让我们用 $S(x) = 1 - F(x)$ 表示互补累积分布函数（CCDF；有时也称为生存函数），用 $\hat{S}_n(x) = 1 - \hat{F}_n(x)$ 表示其经验版本。图6.12在概率的线性尺度和对数尺度上比较了经验CCDF和拟合的CCDF。

```python
x = np.geomspace(np.min(large_cities), np.max(large_cities), 1001)
probs = scipy.stats.pareto.cdf(x, alpha, scale=s)
n = len(large_cities)
for i in [1, 2]:
    plt.subplot(1, 2, i)
    plt.plot(x, 1-probs, "r--", label=f"CCDF of P({alpha:.3f}, {s})")
    plt.plot(np.sort(large_cities), 1-np.arange(1, n+1)/n,
             drawstyle="steps-post", label="Empirical CCDF")
    plt.xlabel("$x$")
    plt.xscale("log")
```

图6.7. 收入对数的直方图。

不直观的是，`scipy.stats.lognorm` 通过参数 `s`（等于 $\sigma$）和 `scale`（等于 $e^\mu$）来标识分布。因此，计算不同点的PDF必须如下进行：

```python
x = np.linspace(np.min(income), np.max(income), 101)
fx = scipy.stats.lognorm.pdf(x, s=lsigma, scale=np.exp(lmu))
```

图6.8描绘了对数尺度和原始尺度上的直方图以及拟合的概率密度函数。总体而言，拟合效果还不错；毕竟，我们处理的只是一个1000户家庭的样本。英国国家统计局的原始数据$^9$或许能告诉我们更多关于这个模型整体质量的信息，但这超出了我们简单练习的范围。

```python
plt.subplot(1, 2, 1)
logbins = np.geomspace(np.min(income), np.max(income), 31)
plt.hist(income, bins=logbins, density=True,
         color="lightgray", edgecolor="black")
plt.plot(x, fx, "r--")
plt.xscale("log")  # x轴采用对数尺度
plt.ylabel("Density")

plt.subplot(1, 2, 2)
plt.hist(income, bins=30, density=True, color="lightgray", edgecolor="black")
plt.plot(x, fx, "r--", label=f"PDF of LN({lmu:.1f}, {lsigma:.2f})")
plt.ylabel("Density")

plt.legend()
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_132_0.png)

接下来，图6.9的左侧给出了上述对数正态模型的分位数-分位数图（注意双对数尺度）。此外，在右侧，我们检查了正态性假设的合理性（使用的是“普通”正态分布，而非其“对数”版本）。

```python
plt.subplot(1, 2, 1)
qq_plot(  # 定义见上文
    income,
    lambda q: scipy.stats.lognorm.ppf(q, s=lsigma, scale=np.exp(lmu))
)
plt.xlabel(f"Quantiles of LN({lmu:.1f}, {lsigma:.2f})")
plt.ylabel("Sample quantiles")
plt.xscale("log")
plt.yscale("log")

plt.subplot(1, 2, 2)
mu = np.mean(income)
sigma = np.std(income, ddof=1)
qq_plot(income, lambda q: scipy.stats.norm.ppf(q, mu, sigma))
plt.xlabel(f"Quantiles of N({mu:.1f}, {sigma:.2f})")

plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_133_0.png)

图6.9. 收入数据集与拟合的对数正态分布（拟合良好；左）和正态分布（拟合不佳；右）的Q-Q图。

**练习 6.4** *图形化地比较收入的经验累积分布函数（ECDF）与LN(10.3, 0.58)的累积分布函数（CDF）。*

**练习 6.5** (*) *按照第6.2.3节的方法执行柯尔莫哥洛夫-斯米尔诺夫拟合优度检验，以验证在α = 0.001的显著性水平下，对数正态性的假设未被拒绝。与此同时，收入分布与正态分布存在显著差异。*

我们的数据遵循正态分布的假设很可能是错误的。另一方面，对数正态模型可能是合适的。我们可以再次将整个数据集简化为两个数字，μ和σ，基于此（以及概率理论），我们可以推断出：

- 预期平均（均值）收入为 $e^{\mu+\sigma^2/2}$，
- 中位数为 $e^{\mu}$，
- 最可能的值（众数）为 $e^{\mu-\sigma^2}$，
等等。

> **注意** 再次提醒，对于像对数正态分布这样的偏态分布，报告均值可能会产生误导。这就是为什么*大多数人*在读到关于我们经济繁荣的新闻时持怀疑态度（“是啊，我们倒希望看到那种钱进到我们口袋里”）。重要的不仅是μ，还有量化贫富差距的σ。

对于正态分布，情况则大不相同。均值、中位数和最可能的结果是相同的：分布关于μ对称。

**练习 6.6** *在我们的LN(10.3, 0.58)模型中，收入低于均值的人所占比例是多少？提示：使用`scipy.stats.lognorm.cdf`来获得答案。*

> $^9$ https://www.ons.gov.uk/peoplepopulationandcommunity/personalandhouseholdfinances/incomeandwealth/bulletins/householddisposableincomeandinequality/financialyear2020

plt.yscale(["linear", "log"][i-1])
if i == 1:
    plt.ylabel("Prob(city size > x)")
    plt.legend()
plt.show()

![](img/b42e1a7cd7379b89aa232eff22c40592_137_0.png)

就两个函数之间的最大绝对距离 $\bar{D}_n$ 而言，从左侧图中我们看到拟合似乎是可接受的。不过，我们还是要强调，对数尺度会过度强调右尾的相对微小差异，因此不应将其用于判断 $\bar{D}_n$ 的值。

然而，Kolmogorov–Smirnov 拟合优度检验拒绝了帕累托分布假设（在 0.1% 的显著性水平下），这一点留待读者作为练习。

### 6.3.3 均匀分布

在波兰乐透彩票中，从一个瓮中不放回地抽取六个编号球 {1, 2, ..., 49}。以下是一个数据集，总结了 1957–2016 年期间所有游戏中每个球被抽中的次数：

```
lotto = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/lotto_table.txt")
lotto
## array([720., 720., 714., 752., 719., 753., 701., 692., 716., 694., 716.,
##        668., 749., 713., 723., 693., 777., 747., 728., 734., 762., 729.,
##        695., 761., 735., 719., 754., 741., 750., 701., 744., 729., 716.,
##        768., 715., 735., 725., 741., 697., 713., 711., 744., 652., 683.,
##        744., 714., 674., 654., 681.])
```

所有事件似乎都以大致相同的概率发生。当然，球上的数字是整数，但在我们理想化的场景中，我们可以尝试使用连续*均匀分布* $U(a, b)$ 来建模这个数据集，该分布在给定区间 $(a, b)$ 上产生任意实数，即介于某个 $a$ 和 $b$ 之间。其概率密度函数对于 $x \in (a, b)$ 由下式给出：

$$f(x) = \frac{1}{b-a},$$

否则 $f(x) = 0$。请注意，`scipy.stats.uniform` 使用参数 $a$ 和 `scale`，后者等于我们的 $b - a$。

在乐透案例中，设定 $a = 1$ 和 $b = 50$ 是合理的，并且像 49.1253 这样的结果可以解释为代表第 49 个球（比较取整函数 $\lfloor x \rfloor$ 的概念）。

```
x = np.linspace(1, 50, 1001)
plt.bar(np.arange(1, 50), width=1, height=lotto/np.sum(lotto),
        color="lightgray", edgecolor="black", alpha=0.8, align="edge")
plt.plot(x, scipy.stats.uniform.pdf(x, 1, scale=49), "r--",
         label="PDF of U(1, 50)")
plt.ylim(0, 0.025)
plt.legend()
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_138_0.png)

从视觉上看，参见图 6.13，这个模型很有道理，但同样，需要更严格的统计检验来确定是否有人篡改了彩票结果，即数据是否显著偏离均匀分布。不幸的是，我们不能使用前述版本的 Kolmogorov–Smirnov 检验，因为数据不是连续的。但是，请参阅第 11.4.3 节关于 Pearson 卡方检验的内容，该检验在此处适用。

**练习 6.8** *从个人玩家的角度来看，玩彩票和参与赌博真的有理性意义吗？嗯，我们看到 16 是乐透中出现频率最高的结果，也许它有什么魔力？而且，有些人有时成了百万富翁，不是吗？*

> **注意** 在数据建模（例如贝叶斯统计）中，有时会选择均匀分布作为“我们对某个现象一无所知，所以就假设每个事件都同样可能发生”的占位符。尽管如此，最终现实世界往往是有结构的，这一点相当引人入胜。出现的模式比比皆是，而且大多数情况下它们远非均匀分布。更引人注目的是，它们可以进行定量分析。

### 6.3.4 分布混合 (*)

某些数据集可能无法通过简单的概率模型拟合。这有时可能是由于其非随机行为：统计学提供了创建数据理想化的多种手段之一，但在数据科学中，我们也可以使用偏微分方程、图和复杂网络、基于代理的建模、元胞自动机等等。它们都值得研究（然后尝试）。

也可能发生的情况是，我们观察到的实际上是一个更简单过程的*混合*。代表 2021 年 12 月墨尔本南十字车站附近每小时平均行人数量的数据集很可能就是这种情况的一个实例；参见图 4.5。

```
peds = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/southern_cross_station_peds_2019_dec.txt")
```

尝试拟合三个正态分布 $f_1, f_2, f_3$ 的概率（凸）组合可能不是个坏主意，这三个分布分别对应于早晨、午餐时间和傍晚的行人数量高峰。这给出了概率密度函数：

$$f(x) = w_1 f_1(x) + w_2 f_2(x) + w_3 f_3(x),$$

其中系数 $w_1, w_2, w_3 \ge 0$ 且满足 $w_1 + w_2 + w_3 = 1$。

图 6.14 描绘了 N(8.4, 0.9)、N(14.2, 4) 和 N(17.3, 0.9) 的混合，对应的权重分别为 0.27、0.53 和 0.2。这个数据集相当粗粒度：我们只有 24 个条形高度可用。因此，估计的<sup>10</sup>系数应该持保留态度。

```
plt.bar(np.arange(24)+0.5, width=1, height=peds/np.sum(peds),
        color="lightgray", edgecolor="black", alpha=0.8)
x = np.linspace(0, 24, 101)
p1 = scipy.stats.norm.pdf(x, 8.4, 0.9)
p2 = scipy.stats.norm.pdf(x, 14.2, 4.0)
p3 = scipy.stats.norm.pdf(x, 17.3, 0.9)
p = 0.27*p1 + 0.53*p2 + 0.20*p3  # a weighted combination of three densities
plt.plot(x, p, "r--", label="PDF of a normal mixture")
plt.xticks([0, 6, 12, 18, 24])
plt.legend()
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_140_0.png)

图 6.14. peds 数据集的直方图和估计的三个正态分布的混合。

> **重要** 更复杂的实体（模型、方法）通常作为更简单（原始）组件的组合而出现。这就是为什么我们应该花大量时间研究*基础知识*。

**注意** 一些数据聚类技术（特别是我们将在本课程后面简要讨论的 *k*-均值算法）可用于将数据样本分割成对应于不同混合成分的不相交块。此外，也可能是子总体由另一个分类变量识别，该变量将数据集划分为自然组；参见第 12 章。

<sup>10</sup> 估计值是通过在 R 中运行 `mixtools::normalMixEM` 获得的（用于单变量正态混合的期望最大化算法；[6]）。请注意，为了将 peds（一个计数表）转换为实数值样本，我们必须调用 `numpy.repeat(numpy.arange(24)+0.5, peds)`。

## 6.4 生成伪随机数

概率分布不仅用于描述数据集。它还使我们能够对目前没有但未来可能获得的数据进行许多实验，以测试各种场景和假设。因此，让我们讨论一些生成独立（彼此不相关）观测值的随机样本的方法。

### 6.4.1 均匀分布

当大多数人说*随机*时，他们隐含的意思是*均匀分布*。例如：

```
np.random.rand(5)
## array([0.69646919, 0.28613933, 0.22685145, 0.55131477, 0.71946897])
```

给出了五个从单位区间上的均匀分布（即 U(0, 1)）中独立采样的观测值。以下是使用 **scipy** 的相同操作，但这次支撑集是 (-10, 15)。

```
scipy.stats.uniform.rvs(-10, scale=25, size=5)  # from -10 to -10+25
## array([ 0.5776615 , 14.51910496,  7.12074346,  2.02329754, -0.19706205])
```

或者，我们可以使用公式 **numpy.random.rand(5)*25-10** 来平移和缩放单位区间上随机数生成器的输出。

### 6.4.2 并非完全随机

我们使用计算机生成数字，而计算机是一台纯粹的确定性机器。尽管它们在经过严格的随机性测试时与真正的随机数无法区分，但我们称它们为*伪随机*或类随机数。

为了证明它们不是真正的随机数，让我们设置生成器的特定初始状态（*种子*），并检查产生了哪些值：

```
np.random.seed(123)  # set the seed (the ID of the initial state)
np.random.rand(5)
## array([0.69646919, 0.28613933, 0.22685145, 0.55131477, 0.71946897])
```

现在，让我们设置相同的种子，看看下一个值有多“随机”：

np.random.seed(123)  # 设置种子
np.random.rand(5)
## array([0.69646919, 0.28613933, 0.22685145, 0.55131477, 0.71946897])

没人预料到这一点。不过，这种行为非常受欢迎。它使我们能够进行完全*可重复*的数值实验，而真正的科学探究往往在相同条件下产生相同的结果。

> **注意** 如果我们不手动设置种子，它将基于当前的墙钟时间进行初始化，而这个时间每次...都不同。因此，这些数字对我们来说*似乎*是随机的，但这仅仅是因为我们有些无知。

我们在后续内容中提到的许多Python包，包括**pandas**和**scikit-learn**，都依赖于numpy的随机数生成器。为了使用它们，我们将不得不习惯调用`numpy.random.seed`。此外，其中一些包（例如`sklearn.model_selection.train_test_split`或`pandas.DataFrame.sample`）会配备`random_state`参数，其行为就像我们*临时*更改了种子（仅对该函数的一次调用）。例如：

```
scipy.stats.uniform.rvs(size=5, random_state=123)
## array([0.69646919, 0.28613933, 0.22685145, 0.55131477, 0.71946897])
```

我们再次得到了相同的序列。

### 6.4.3 从其他分布中抽样

从其他分布生成数据也是可能的；`scipy.stats`中实现了许多`rvs`方法。例如，以下是从N(160.1, 7.06)中抽取的一个样本：

```
scipy.stats.norm.rvs(160.1, 7.06, size=3, random_state=50489)
## array([166.01775384, 136.7107872 , 185.30879579])
```

来自*标准*正态分布，即N(0, 1)的伪随机偏差也可以使用`numpy.random.randn`生成。由于N(160.1, 7.06)是其缩放和平移版本，因此上述操作等同于：

```
np.random.seed(50489)
np.random.randn(3)*7.06 + 160.1
## array([166.01775384, 136.7107872 , 185.30879579])
```

> **重要** 基于模拟数据的结论是可信的，因为它们无法被操纵。或者，它们真的不能吗？

上述伪随机数生成器的种子50489相当可疑。它可能暗示有人想要*证明*某个观点（在这种情况下，是违反了3σ规则）。这就是为什么我们建议只使用一个种子，例如123，或者——在执行模拟时——在for循环的每次迭代中设置连续的自然种子：1, 2, ...。

**练习 6.9** *从对数正态分布生成1000个伪随机数，并绘制其直方图。*

**注意** (*) 拥有一个可靠的、来自单位区间均匀分布的伪随机数生成器至关重要，因为从其他分布抽样通常涉及对独立的U(0, 1)变量进行变换。例如，遵循任何连续累积分布函数*F*的随机变量的实现可以通过*逆变换抽样*来构造：

1. 从U(0, 1)中独立生成一个样本 $x_1, \dots, x_n$。
2. 通过应用分位数函数 $y_i = F^{-1}(x_i)$ 来变换每个 $x_i$。

现在 $y_1, \dots, y_n$ 遵循累积分布函数*F*。

**练习 6.10** (*) *使用逆变换抽样从对数正态分布生成1000个伪随机数。*

**练习 6.11** (***) *从第6.3.4节讨论的分布混合中生成1000个伪随机数。*

### 6.4.4 自然变异性

即使是从特定分布中真正生成的样本也会偏离该分布，有时偏离程度相当大。这种效应在样本量较小时尤其明显，但当数据量增加时，它们通常会消散$^{11}$。

例如，图6.15描绘了九个不同样本的直方图，每个样本大小为100，均独立地从标准正态分布中抽取。

```
plt.figure(figsize=(plt.rcParams["figure.figsize"][0], )*2)  # 宽度=高度
for i in range(9):
    plt.subplot(3, 3, i+1)
    sample = scipy.stats.norm.rvs(size=100, random_state=i+1)
    plt.hist(sample, density=True, bins=10,
             color="lightgray", edgecolor="black")
    plt.ylabel(None)
    plt.xlim(-4, 4)
    plt.ylim(0, 0.6)
plt.legend()
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_144_0.png)

条形图的大小存在一定的粗糙度，天真的观察者会试图将其解释为有意义的东西。称职的数据科学家训练他们的眼睛去忽略这种杂质。在这种情况下，它们仅仅是由随机效应引起的。然而，我们必须始终准备好检测那些值得关注的、偏离假设模型的*偏差*。

**练习 6.12** *对样本量为10、1 000和10 000的情况重复上述实验。*

**示例 6.13** (\*) *使用简单的蒙特卡洛模拟，我们可以（近似地）验证第6.2.3节引入的Kolmogorov-Smirnov拟合优度检验已经过适当校准，即对于真正遵循假设分布的样本，原假设确实在大约0.1%的情况下被拒绝。*

*假设我们感兴趣的原假设涉及标准正态分布N(160.1, 7.06)，样本量n = 4221。我们需要生成许多（我们假设下面为10 000个）这样的样本。对于每个样本，我们计算并存储与理论累积分布函数的最大绝对偏差，即 $\hat{D}_n$。*

```
n = 4221
distrib = scipy.stats.norm(160.1, 7.06)  # 假设的分布
Dns = []
for i in range(10000):  # 增加此值以获得更好的精度
    x = distrib.rvs(size=n, random_state=i+1)  # 真正遵循该分布
    Dns.append(compute_Dn(x, distrib.cdf))
Dns = np.array(Dns)
```

现在让我们计算导致 $\hat{D}_n$ 大于临界值 $K_n$ 的情况的比例：

```
len(Dns[Dns >= scipy.stats.kstwo.ppf(1-0.001, n)]) / len(Dns)
## 0.0008
```

其期望值是0.001。但我们的近似必然是不精确的，因为我们依赖于随机性。将试验次数从10 000增加到，比如说，1 000 000应该会使上述估计更接近理论期望。

同样值得检查的是，Dns的密度直方图是否类似于我们可以通过**scipy.stats.kstwo.pdf**计算的Kolmogorov分布。

**练习 6.14** (*) 验证检验的功效（即当原假设为假时，它实际上被拒绝的概率）也可能很有趣。修改上述代码，使得for循环中的 $x$ 不是从N(160.1, 7.06)生成，而是从N(140, 7.06)、N(141, 7.06)等生成，并检查我们认为样本分布与N(160.1, 7.06)显著不同的情况的比例。对真实位置参数 $\mu$ 的小偏差通常会被忽略，但这会随着样本量 $n$ 的增加而改善。

### 6.4.5 添加抖动（白噪声）

我们提到测量可能受到观测误差的影响。舍入也可能在数据收集阶段就发生。特别是，我们的身高数据集精确到小数点后一位。然而，在统计学中，当我们说数据遵循连续分布时，样本中出现两个相同值的概率为0。因此，一些数据分析方法可能假设输入向量中没有结，即所有值都是唯一的。

处理这种数值不便的最简单方法是添加一些期望值为0的白噪声，可以是均匀分布或正态分布。

例如，对于身高，添加来自U[-0.05, 0.05]的抖动是有意义的：

```
heights_jitter = heights + (np.random.rand(len(heights))*0.1-0.05)
heights_jitter[:6]  # 预览
## array([160.21704623, 152.68870195, 161.24482407, 157.3675293 ,
##        154.61663465, 144.68964596])
```

添加噪声也可能是出于美学原因，例如在绘制散点图时。

### 6.4.6 独立性假设

让我们以伪随机方式生成九个二进制数字：

```
np.random.choice([0, 1], 9)
## array([1, 1, 1, 1, 1, 1, 1, 1, 1])
```

我们可以认为自己非常幸运；所有数字都相同。所以，下一个数字*必须*最终是“零”，对吧？

```
np.random.choice([0, 1], 1)
## array([1])
```

错了。我们生成的数字彼此*独立*。没有历史记录。在当前的随机性模型（伯努利试验；两种可能的结果具有相同的概率）中，获得“一”的概率是50%，*无论*之前观察到多少个“一”。

我们不应该在不存在规律性的地方寻找模式。我们的大脑对世界形成期望，而克服这些期望是艰苦的工作。必须这样做，因为现实根本不在乎我们认为它是什么样子。

## 6.5 延伸阅读

关于概率和统计的优秀通用入门课程，请参阅[39, 41]以及[80]。更高级的学生可能会喜欢其他经典著作，如[4, 8, 18, 27]。要超越基础知识，请查看[25]。随机数生成的主题在[38, 57, 79]中有所涵盖。

关于探索性数据分析的更详细介绍，请参阅Tukey [89, 90]、Tufte [88]和Wainer [95]的经典著作。

我们对对数正态分布的收入取了对数，并得到了一个正态分布的样本。在统计实践中，在数据预处理阶段对输入向量应用不同的非线性变换并不罕见（例如，参见第9.2.6节）。特别是，Box-Cox（幂）变换[11]的形式为 $x \mapsto (x^\lambda - 1)/\lambda$，其中 $\lambda$ 为某个值。有趣的是，在 $\lambda \to 0$ 的极限情况下，该公式得到 $x \mapsto \log x$，这正是我们在本章中应用的内容。

Newman等人[15, 69]很好地概述了某些“富人”或其他极端数据集的幂律行为。值得注意的是，Pareto样本除以最小值的对数遵循指数分布（我们（在第16章讨论）。关于统计分布的全面目录、其性质以及它们之间的关系，请参阅[28]。

## 6.6 练习

- **练习 6.15** *为什么平均收入的概念会让普通公众感到困惑？*
- **练习 6.16** *在什么情况下手动设置随机数生成器的种子是有意义的？*
- **练习 6.17** *给定一个对数正态分布的样本 x，我们如何将其转换为正态分布的样本，即 y=f(x)，其中 f 是……什么？*
- **练习 6.18** *对于正态分布的数据，3σ 规则是什么？*
- **练习 6.19** *3σ 规则可以应用于对数正态分布的数据吗？*
- **练习 6.20** (*) *我们如何通过图形方式验证一个样本是否遵循假设的理论分布？*
- **练习 6.21** (*) *解释第一类错误、显著性水平和检验功效的含义。*

# 第三部分

# 多维数据

# 7
## 从一维到多维数值数据

从结构化数据集的角度来看，一个向量通常表示对同一量化属性的 $n$ 次独立测量，例如，$n$ 个不同患者的身高、$n$ 个随机选择家庭的收入，或 $n$ 名马拉松选手的完赛时间。更一般地说，这些都是实数线上 $n$ 个点的集合的实例。到目前为止$^1$，我们应该已经相当熟练地掌握了处理此类一维数组的方法。

让我们通过用 $m$ 个特征来描述 $n$ 个实体来增加复杂度，其中 $m \ge 1$。换句话说，我们将处理 $m$ 维空间 $\mathbb{R}^m$ 中的 $n$ 个点。

我们可以将所有观测值排列在一个有 $n$ 行和 $m$ 列的表格中（就像在电子表格中一样）。我们可以用 `numpy` 将其表示为一个二维数组，我们称之为*矩阵*。借助矩阵，我们可以将 $n$ 个长度为 $m$ 的元组保存在一个对象中（或者 $m$ 个长度为 $n$ 的元组，取决于我们如何看待它们），并一次性处理它们。多么方便。

> **重要提示** 就像向量一样，矩阵被设计用来存储相同类型的数据。第10章将介绍 `pandas` *数据框*，它支持混合数据类型，例如数值型和分类型。此外，它们允许为行和列命名。`pandas` 构建在 `numpy` 之上，并为最*流行*的数据整理任务实现了许多方法。然而，我们希望能够处理*任何*计算问题。值得注意的是，许多数据分析和机器学习算法会自动将数据框的数值部分转换为矩阵，以便 `numpy` 能够完成大部分繁重的数学计算。

### 7.1 创建矩阵
#### 7.1.1 读取 CSV 文件

表格数据通常以一种非常便携的纯文本格式存储和分发，称为 CSV（逗号分隔值）或其变体之一。我们可以使用 `numpy.genfromtxt`（或稍后使用 `pandas.read_csv`）轻松地读取它们。

$^1$ 假设我们已经解决了所有建议的练习，我们确实解决了（参见规则 #3），不是吗？

```
body = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" + 
    "teaching-data/master/marek/nhanes_adult_female_bmx_2020.csv",
    delimiter=", ")[1:, :]  # 跳过第一行（列名）
```

该文件在第一个非注释行中指定了列名（我们建议在网页浏览器中查看它）。因此，我们必须手动省略它（关于矩阵索引的更多内容稍后介绍）。以下是前几行的预览：

```
body[:6, :]  # 前六行，所有列
## array([[ 97.1, 160.2,  34.7,  40.8,  35.8, 126.1, 117.9],
##        [ 91.1, 152.7,  33.5,  33. ,  38.5, 125.5, 103.1],
##        [ 73. , 161.2,  37.4,  38. ,  31.8, 106.2,  92. ],
##        [ 61.7, 157.4,  38. ,  34.7,  29. , 101. ,  90.5],
##        [ 55.4, 154.6,  34.6,  34. ,  28.3,  92.5,  73.2],
##        [ 62. , 144.7,  32.5,  34.2,  29.8, 106.7,  84.8]])
```

这是来自国家健康与营养检查调查（NHANES²）的摘录，其中连续的列给出了成年女性的七项身体测量值：

```
body_columns = np.array([
    "weight (kg)",
    "standing height (cm)",  # 我们从前面的章节知道 `heights`
    "upper arm len. (cm)",
    "upper leg len. (cm)",
    "arm circ. (cm)",
    "hip circ. (cm)",
    "waist circ. (cm)",
])
```

我们记下了列名，因为 numpy 矩阵没有提供存储列标签的方法。这只是一个小小的不便。

body 是一个 numpy 数组：

```
type(body)  # 此对象的类
## <class 'numpy.ndarray'>
```

但这次它是一个二维数组：

```
body.ndim  # 维度数
## 2
```

这意味着它的 shape 属性现在是一个长度为二的元组：

```
body.shape
## (4221, 7)
```

> ² https://www.cdc.gov/nchs/nhanes/search/datapage.aspx

我们分别获得了总行数和总列数。

#### 7.1.2 枚举元素

numpy.array 可以接受一系列相同长度的类向量对象来指定矩阵的连续行。例如：

```
np.array([  # 列表的列表
    [ 1,  2,  3,  4 ],  # 第一行
    [ 5,  6,  7,  8 ],  # 第二行
    [ 9, 10, 11, 12 ]   # 第三行
])
## array([[ 1,  2,  3,  4],
##        [ 5,  6,  7,  8],
##        [ 9, 10, 11, 12]])
```

得到一个 3 × 4（3行4列）的矩阵。接下来：

```
np.array([ [1], [2], [3] ])
## array([[1],
##        [2],
##        [3]])
```

产生一个 3 × 1 的数组。这种只有一列的二维数组将被称为列向量（它们仍然是矩阵）。此外：

```
np.array([ [1, 2, 3, 4] ])
## array([[1, 2, 3, 4]])
```

产生一个 1 × 4 的数组（一个行向量）。

> 注意 普通向量（一维数组）只显示一对方括号：

```
np.array([1, 2, 3, 4])
## array([1, 2, 3, 4])
```

#### 7.1.3 重复数组

前面提到的 numpy.tile 和 numpy.repeat 也可以生成一些不错的矩阵。例如：

```
np.repeat([[1, 2, 3, 4]], 3, axis=0)  # 沿第一个轴
## array([[1, 2, 3, 4],
##        [1, 2, 3, 4],
##        [1, 2, 3, 4]])
```

按行重复一个行向量，即沿第一个轴（0）。按列复制一个列向量也是可能的：

```
np.repeat([[1], [2], [3]], 4, axis=1)  # 沿第二个轴
## array([[1, 1, 1, 1],
##        [2, 2, 2, 2],
##        [3, 3, 3, 3]])
```

**练习 7.1** 生成以下类型的矩阵：

$$\begin{bmatrix} 1 & 2 \\ 1 & 2 \\ 1 & 2 \\ 3 & 4 \\ 3 & 4 \\ 3 & 4 \\ 3 & 4 \end{bmatrix}, \quad \begin{bmatrix} 1 & 2 & 1 & 2 & 1 & 2 \\ 1 & 2 & 1 & 2 & 1 & 2 \end{bmatrix}, \quad \begin{bmatrix} 1 & 1 & 2 & 2 & 2 \\ 3 & 3 & 4 & 4 & 4 \end{bmatrix}.$$

#### 7.1.4 堆叠数组

`numpy.column_stack` 和 `numpy.row_stack` 接受一个类数组对象的元组，并按列或按行将它们绑定以形成一个新的矩阵：

```
np.column_stack(([10, 20], [30, 40], [50, 60]))  # 一个列表的元组
## array([[10, 30, 50],
##        [20, 40, 60]])
np.row_stack(([10, 20], [30, 40], [50, 60]))
## array([[10, 20],
##        [30, 40],
##        [50, 60]])
np.column_stack((
    np.row_stack(([10, 20], [30, 40], [50, 60])),
    [70, 80, 90]
))
## array([[10, 20, 70],
##        [30, 40, 80],
##        [50, 60, 90]])
```

注意双圆括号：我们是在元组类型的对象上调用这些函数。

**练习 7.2** 使用 `numpy.append`、`numpy.vstack`、`numpy.hstack`、`numpy.concatenate` 和 (*) `numpy.c_` 执行类似操作。它们值得记住吗，还是多余的？

**练习 7.3** 使用 `numpy.insert`，在数组的开头、结尾和中间添加新的行/列。需要强调的是，此函数返回一个新数组。

#### 7.1.5 其他函数

许多内置函数可以生成任意形状的数组（不仅仅是向量）。例如：

```
np.random.seed(123)
np.random.rand(2, 5)  # 注意：不是 rand((2, 5))
## array([[0.69646919, 0.28613933, 0.22685145, 0.55131477, 0.71946897],
##        [0.42310646, 0.9807642 , 0.68482974, 0.4809319 , 0.39211752]])
```

使用 scipy 也一样：

```
scipy.stats.uniform.rvs(0, 1, size=(2, 5), random_state=123)
## array([[0.69646919, 0.28613933, 0.22685145, 0.55131477, 0.71946897],
##        [0.42310646, 0.9807642 , 0.68482974, 0.4809319 , 0.39211752]])
```

我们指定输出形状的方式可能因函数和包而异。因此，一如既往，最好参考它们的文档。

**练习 7.4** 查看以下函数的文档：*numpy.eye*、*numpy.diag*、*numpy.zeros*、*numpy.ones* 和 *numpy.empty*。

### 7.2 重塑矩阵

让我们考虑一个示例 3 × 4 矩阵：

```
A = np.array([
    [ 1,  2,  3,  4],
    [ 5,  6,  7,  8],
    [ 9, 10, 11, 12]
])
```

在内部，矩阵是使用一个*长*的扁平向量表示的，其中元素按行优先³顺序存储：

```
A.size  # 元素总数
## 12
A.ravel()  # 底层的扁平数组
## array([ 1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12])
```

正是 shape 属性导致这12个元素被当作排列在 3 × 4 网格上一样处理，例如在不同的代数运算和矩阵打印过程中。这种虚拟排列可以随时更改，而无需修改底层数组：

> ³ (*) 有时被称为 C 风格数组，与 Fortran 风格相对，后者用于例如 R 语言中。

A.shape = (4, 3)
A
## array([[ 1,  2,  3],
##        [ 4,  5,  6],
##        [ 7,  8,  9],
##        [10, 11, 12]])

这样，我们获得了同一数据的不同视图。

为了方便，**reshape** 方法返回的是其应用对象的一个修改版本：

```
A.reshape(-1, 6)  # A.reshape(don't make me compute this for you mate!, 6)
## array([[ 1,  2,  3,  4,  5,  6],
##        [ 7,  8,  9, 10, 11, 12]])
```

这里，**占位符 "-1"** 意味着 **numpy** 必须自行推断我们希望结果中有多少行。十二个元素要排列成六列，所以背后的数学运算并非难事。因此，生成行向量或列向量非常直接：

```
np.linspace(0, 1, 5).reshape(1, -1)  # one row, guess the number of columns
## array([[0.  , 0.25, 0.5 , 0.75, 1.  ]])
np.array([9099, 2537, 1832]).reshape(-1, 1)  # one column, guess row count
## array([[9099],
##        [2537],
##        [1832]])
```

**注意** (*) 也存在更高维度的数组。例如：

```
np.arange(24).reshape(2, 4, 3)
## array([[[ 0,  1,  2],
##         [ 3,  4,  5],
##         [ 6,  7,  8],
##         [ 9, 10, 11]],
##
##        [[12, 13, 14],
##         [15, 16, 17],
##         [18, 19, 20],
##         [21, 22, 23]]])
```

这是一个“深度”为2、“高度”为4、“宽度”为3的数组；我们可以将其视为两个 4 × 3 矩阵堆叠在一起。

多维数组可用于表示多因素乘积的列联表，但我们通常更倾向于使用*长*数据框（第10.6.2节），因为它们的显示更美观，并且能更好地处理稀疏数据。

## 7.3 数学符号

数学上，一个具有 $n$ 行和 $m$ 列的矩阵（一个 $n \times m$ 矩阵）$\mathbf{X}$ 可以写成：

$$\mathbf{X} = \begin{bmatrix} x_{1,1} & x_{1,2} & \cdots & x_{1,m} \\ x_{2,1} & x_{2,2} & \cdots & x_{2,m} \\ \vdots & \vdots & \ddots & \vdots \\ x_{n,1} & x_{n,2} & \cdots & x_{n,m} \end{bmatrix}.$$

我们将其记为 $\mathbf{X} \in \mathbb{R}^{n \times m}$。电子表格以类似方式显示数据。我们看到 $x_{i,j} \in \mathbb{R}$ 是第 $i$ 行（例如，第 $i$ 个*观测*或*案例*）和第 $j$ 列（例如，第 $j$ 个*特征*或*变量*）的元素。

**重要** 矩阵可以编码许多不同类型的数据：

- $m$ 维空间中的 $n$ 个点，例如有 $m$ 个测量值/特征被记录的 $n$ 个观测，其中每一行描述一个不同的对象；这是最常见的情况（特别是，如果 $\mathbf{X}$ 代表人体数据集，那么 $x_{5,2}$ 就是第五个人的身高）；
- 在 $n$ 个时间点采样的 $m$ 个时间序列（例如，$m$ 种不同货币在 $n$ 个连续交易日的价格；见第16章）；
- $m$ 组数据中每种测量值的单一类型，每组包含 $n$ 个受试者（例如，$n$ 名男性和 $n$ 名女性的身高）；这里，每列中元素的顺序通常不重要，因为观测不是*配对*的；对于 $j \neq k$，$x_{i,j}$ 和 $x_{i,k}$ 之间没有关系；矩阵仅用作存储几个相同大小的不相关向量的便捷容器；我们将在第12章处理更通用的可能非同质组的情况；
- 双向列联表（见第11.2.2节），其中元素 $x_{i,j}$ 给出了同时处于第一个分类变量的第 $i$ 个水平和第二个变量的第 $j$ 个水平的项目出现次数（例如，蓝眼睛*且*金发）；
- 图和其他对象之间的关系，例如，$x_{i,j} = 0$ 可能意味着第 $i$ 个对象与第 $j$ 个对象没有连接$^4$，而 $x_{k,l} = 1$ 意味着 $k$ 和 $l$ 之间存在连接（例如，谁是谁的朋友，用户是否推荐特定物品）；
- 图像，其中 $x_{i,j}$ 表示位于第 $(n - i + 1)$ 行和第 $j$ 列的像素的某种颜色分量（例如，红色、绿色、蓝色或灰度阴影，或色调、饱和度、亮度；参见第16.4节）的强度。

$^4$ (*) 这类矩阵通常是稀疏的，即有许多元素等于0。我们有专门的、内存高效的数据结构来处理此类数据；参见 `scipy.sparse`。

实际上，更复杂且结构化程度较低的数据通常可以映射到表格形式。例如，一组音频录音可以通过测量每首歌的整体响度、音色和可舞性来描述。同样，一组文档可以通过对某些自动发现的主题的归属程度来描述（例如，有人可能声称《*指环王*》是80%的游记文学、70%的喜剧和50%的英雄奇幻，但我们不要想当然）。

### 7.3.1 转置

矩阵 $\mathbf{X} \in \mathbb{R}^{n \times m}$ 的*转置*是一个 $(m \times n)$ 矩阵 $\mathbf{Y}$，由下式给出：

$$\mathbf{Y} = \mathbf{X}^T = \begin{bmatrix} x_{1,1} & x_{2,1} & \cdots & x_{m,1} \\ x_{1,2} & x_{2,2} & \cdots & x_{m,2} \\ \vdots & \vdots & \ddots & \vdots \\ x_{1,n} & x_{2,n} & \cdots & x_{m,n} \end{bmatrix},$$

即，它满足 $y_{i,j} = x_{j,i}$。例如：

```
A  # before
## array([[ 1,  2,  3],
##        [ 4,  5,  6],
##        [ 7,  8,  9],
##        [10, 11, 12]])
A.T  # the transpose of A
## array([[ 1,  4,  7, 10],
##        [ 2,  5,  8, 11],
##        [ 3,  6,  9, 12]])
```

行变成了列，反之亦然。这与前述的重塑不同，重塑不会改变底层数组中元素的顺序：

### 7.3.2 行向量和列向量

此外，我们有时会使用以下符号来强调 $\mathbf{X}$ 由 $n$ 行组成：

$$\mathbf{X} = \begin{bmatrix} \mathbf{x}_{1,.} \\ \mathbf{x}_{2,.} \\ \vdots \\ \mathbf{x}_{n,.} \end{bmatrix}.$$

这里，$\mathbf{x}_{i,.}$ 是一个长度为 $m$ 的*行向量*，即一个 $(1 \times m)$ 矩阵：

$$\mathbf{x}_{i,.} = \begin{bmatrix} x_{i,1} & x_{i,2} & \cdots & x_{i,m} \end{bmatrix}.$$

或者，我们可以指定 $m$ 列：

$$\mathbf{X} = \begin{bmatrix} \mathbf{x}_{.,1} & \mathbf{x}_{.,2} & \cdots & \mathbf{x}_{.,m} \end{bmatrix},$$

其中 $\mathbf{x}_{\cdot j}$ 是一个长度为 $n$ 的*列向量*，即一个 $(n \times 1)$ 矩阵：

$$\mathbf{x}_{\cdot j} = \left[\begin{array}{cccc} x_{1,j} & x_{2,j} & \cdots & x_{n,j}\end{array}\right]^T = \left[\begin{array}{c} x_{1,j} \\ x_{2,j} \\ \vdots \\ x_{n,j}\end{array}\right],$$

得益于矩阵转置 $\cdot^T$ 的使用，我们可以节省一些垂直空间（我们希望这个愉快的过程尽可能长，但也许不是这种方式）。

另外，请记住，我们习惯用 $\boldsymbol{x} = (x_1, \ldots, x_m)$ 表示长度为 $m$ 的*向量*。向量是一维数组（不是二维的），因此使用了略有不同的粗体，这在任何歧义都可能造成麻烦的地方至关重要。

> **注意** 为了避免符号混乱，我们通常会隐式地将像 $\boldsymbol{x} = (x_1, \ldots, x_m)$ 这样的向量提升为行向量 $\mathbf{x} = [x_1 \cdots x_m]$。这是 numpy$^5$ 使用的行为；见第8章。

### 7.3.3 单位矩阵和其他对角矩阵

$\mathbf{I}$ 表示*单位矩阵*，是一个 $n \times n$ 的方阵（$n$ 通常从上下文中明确），除了主对角线上是1外，其他位置都是0。

```
np.eye(5)  # I
## array([[1., 0., 0., 0., 0.],
##        [0., 1., 0., 0., 0.],
##        [0., 0., 1., 0., 0.],
##        [0., 0., 0., 1., 0.],
##        [0., 0., 0., 0., 1.]]))
```

单位矩阵是矩阵乘法（第8.3节）的中性元素。

更一般地，任何对角矩阵 $\operatorname{diag}(a_1, \ldots, a_n)$ 都可以通过调用以下命令从给定的元素序列构造：

```
np.diag([1, 2, 3, 4])
## array([[1, 0, 0, 0],
##        [0, 2, 0, 0],
##        [0, 0, 3, 0],
##        [0, 0, 0, 4]]))
```

$^5$ 不过，一些教科书假设所有向量都是*列向量*。

## 7.4 多维数据的可视化

让我们回到我们的身体数据集：

```
body[:6, :]  # 预览
## array([[ 97.1, 160.2,  34.7,  40.8,  35.8, 126.1, 117.9],
##        [ 91.1, 152.7,  33.5,  33. ,  38.5, 125.5, 103.1],
##        [ 73. , 161.2,  37.4,  38. ,  31.8, 106.2,  92. ],
##        [ 61.7, 157.4,  38. ,  34.7,  29. , 101. ,  90.5],
##        [ 55.4, 154.6,  34.6,  34. ,  28.3,  92.5,  73.2],
##        [ 62. , 144.7,  32.5,  34.2,  29.8, 106.7,  84.8]])
body.shape
## (4221, 7)
```

这是一个表格（“结构化”）数据的例子，其重要特性是：任何选定行中的元素都描述同一个人。我们可以同时自由地重新排列所有列（改变参与者的顺序），而这个数据集的意义保持不变。然而，对单列进行排序而保持其他列不变，在语义上是无效的。

从数学上讲，我们可以将上述数据视为七维空间 $\mathbb{R}^7$ 中的 4221 个点。让我们讨论如何可视化其不同的自然投影。

### 7.4.1 二维数据

*散点图*可视化一个变量与另一个变量的关系。

```
plt.plot(body[:, 1], body[:, 3], "o", c="#00000022")
plt.xlabel(body_columns[1])
plt.ylabel(body_columns[3])
plt.show()
```

图 7.1 以点云的形式描绘了大腿长度（y 轴）与（versus; against; as a function of）站立身高（x 轴）的关系，其中 $(x, y)$ 坐标为 $(body[i, 1], body[i, 3])$，对应所有 $i = 1, \dots, 4221$。

**示例 7.5** *以下是身高最矮的人对应的点的精确坐标：*

```
body[np.argmin(body[:, 1]), [1, 3]]
## array([131.1,  30.8])
```

在图 7.1 中定位它。同时，找出大腿最长的人：

```
body[np.argmax(body[:, 3]), [1, 3]]
## array([168.9,  49.1])
```

![](img/b42e1a7cd7379b89aa232eff22c40592_160_0.png)

图 7.1. 散点图示例。

由于点数众多，通常我们无法轻易看出*大部分*点位于何处。作为简单的补救措施，我们使用半透明颜色绘制了点。这提供了一种点密度估计。颜色说明符的形式为 #rrggbbaa，以四组两位十六进制数字（介于 00 = 0 和 ff = 255 之间）给出红、绿、蓝和 alpha（不透明度）通道的强度。

总体而言，该图揭示了一个*普遍趋势*：身高较矮和大腿较短的情况经常同时出现。一个人越高，其腿平均而言也越长，反之亦然。

但存在一些自然的变异性：例如，观察身高大约为 160 厘米的人，他们的大腿长度可能在 25 到 50 厘米（范围）之间的任何位置，但我们预计大多数人的大腿长度在 35 到 40 厘米之间。第 9 章将探讨两种相关性度量，使我们能够量化变量对之间关联的程度（强度）。

### 7.4.2 三维数据及更高维度

随着需要可视化的变量增多，我们可能会倾向于使用三维散点图，如图 7.2 所示。

```
fig = plt.figure()
ax = fig.add_subplot(projection="3d", facecolor="#ffffff00")
ax.scatter(body[:, 1], body[:, 3], body[:, 0], color="#00000011")
ax.view_init(elev=30, azim=60, vertical_axis="y")
ax.set_xlabel(body_columns[1])
ax.set_ylabel(body_columns[3])
ax.set_zlabel(body_columns[0])
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_161_0.png)

然而，这样的三维图很少能提供可读的结果。我们将三维现实投影到二维屏幕或平面页面上。一些信息必然会丢失。我们所看到的是相对于虚拟摄像机的位置，某些角度可能比其他角度更有意义。

**练习 7.6** (*) *尝试通过调整传递给 `mpl_toolkits.mplot3d.axes3d.Axes3D.view_init` 函数的参数来找到有趣的仰角和方位角。同时，在三维图上描绘臂围、臀围和体重。*

> **注意** (*) 我们可能有创建*交互式散点图*的工具（从 Python 控制台运行上述代码可以启用此功能），其中虚拟摄像机可以使用鼠标/触摸板自由重新定位。这可以让我们对数据有更深入的了解。此外，还有创建动画序列的方法，我们可以在数据场景中“飞行”。有些人觉得很酷，有些人觉得很烦，但最大的问题是它们无法包含在印刷材料中。如果我们只针对 Web 显示（包括移动设备），我们可以尝试一些输出 HTML+CSS+JavaScript 代码的 Python 库，这些代码指示浏览器引擎创建更复杂的交互式图形，例如 **bokeh** 或 **plotly**。

**示例 7.7** *与其绘制三维图，不如尝试使用二维散点图*，该图使用不同的标记颜色（有时是大小：将它们视为气泡）。合适的*颜色映射*<sup>7</sup> 可以区分第三个变量的低值和高值。

```
plt.scatter(
    body[:, 4],    # x
    body[:, 5],    # y
    c=body[:, 0],  # "z" - 颜色
    cmap=plt.colormaps.get_cmap("copper"),  # 颜色映射
    alpha=0.5  # 不透明度级别，介于 0 和 1 之间
)
plt.xlabel(body_columns[4])
plt.ylabel(body_columns[5])
plt.axis("equal")
plt.rcParams["axes.grid"] = False
cbar = plt.colorbar()
plt.rcParams["axes.grid"] = True
cbar.set_label(body_columns[0])
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_162_0.png)

在*图 7.3* 中，我们看到随着臂围和臀围的增加，体重有增加的趋势。

**练习 7.8** 尝试不同的调色板。但是，要警惕每 12 名男性中有 1 名（8%）和每 200 名女性中有 1 名（0.5%）存在色觉缺陷，尤其是在红-绿或蓝-黄光谱中。因此，某些发散颜色映射可能比其他映射更差。

一张纸是二维的：它只有高度和宽度。通过环顾四周，我们也感知到深度的概念。到目前为止都很好。但对于更高维度的数据，嗯，只需说我们是三维生物，任何试图可视化它们的尝试都不会奏效，甚至别费劲了。

幸运的是，这正是数学拯救我们的地方。凭借更多的知识和直觉（本书帮助我们培养这些），*考虑*一个通用的 *m* 维空间，然后假设，比如 *m* = 7 或 42，将变得容易$^8$。这正是数据科学依赖自动化方法进行知识/模式发现的原因。多亏了它们，我们可以识别、描述和分析可能存在于数据中但无法用我们不完美的感官*体验*到的结构。

> **注意** 线性和非线性降维技术可以应用于以二维（或三维）图的形式可视化高维数据的某些方面。特别是，主成分分析（PCA；第 9.3 节）找到一个潜在*值得注意*的角度，我们可以尝试从这个角度观察数据。

### 7.4.3 散点图矩阵（配对图）

我们也可以尝试以散点图矩阵的形式描绘所有选定变量对。

```
def pairplot(X, labels, bins=21, alpha=0.1):
    """
    绘制散点图矩阵，给定：
    * X - 数据矩阵，
    * labels - 列名列表
    """
    assert X.shape[1] == len(labels)

    k = X.shape[1]
    fig, axes = plt.subplots(nrows=k, ncols=k, sharex="col", sharey="row",
                            figsize=(plt.rcParams["figure.figsize"][0], )*2)
    for i in range(k):
        for j in range(k):
            ax = axes[i, j]
            if i == j:  # 对角线
                ax.text(0.5, 0.5, labels[i], transform=ax.transAxes,
                        ha="center", va="center", size="x-small")
            else:
                ax.plot(X[:, j], X[:, i], ".", color="black", alpha=alpha)
```

现在：

```
which = [1, 0, 4, 5]
pairplot(body[:, which], body_columns[which])
plt.show()
```

<sup>7</sup> https://matplotlib.org/stable/tutorials/colors/colormaps.html

<sup>8</sup> 这是一个大多数有趣的数学家都觉得有趣的古老笑话。哈。

## 7.5 练习

练习 7.12 在数组创建的语境下，`[1, 2, 3]`、`[[1, 2, 3]]` 和 `[[1], [2], [3]]` 之间有什么区别？

练习 7.13 如果 A 是一个有五行六列的矩阵，`A.reshape(6, 5)` 和 `A.T` 之间有什么区别？

练习 7.14 如果 A 是一个有五行六列的矩阵，以下各项的含义是什么：`A.reshape(-1)`、`A.reshape(3, -1)`、`A.reshape(-1, 3)`、`A.reshape(-1, -1)`、`A.shape = (3, 10)` 和 `A.shape = (-1, 3)`？

练习 7.15 列举一些向现有矩阵添加新行或新列的方法。

练习 7.16 给出一些可视化三维数据的方法。

练习 7.17 在绘制散点图时，我们如何设置点的不透明度/透明度？我们会在什么时候对此感兴趣？

## 8 处理多维数据

### 8.1 将向量化操作扩展到矩阵

第5章中的向量操作是*少写代码，多做事情*原则在实践中的绝佳范例。让我们看看它们是如何扩展到矩阵的。

#### 8.1.1 向量化数学函数

应用向量化函数，如 `numpy.round`、`numpy.log` 和 `numpy.exp`，会返回一个形状相同的数组，其中所有元素都经过了相应的转换：

$$f(\mathbf{X}) = \begin{bmatrix} f(x_{1,1}) & f(x_{1,2}) & \cdots & f(x_{1,m}) \\ f(x_{2,1}) & f(x_{2,2}) & \cdots & f(x_{2,m}) \\ \vdots & \vdots & \ddots & \vdots \\ f(x_{n,1}) & f(x_{n,2}) & \cdots & f(x_{n,m}) \end{bmatrix}.$$

```python
A = np.array([
    [0.2, 0.6, 0.4, 0.4],
    [0.0, 0.2, 0.4, 0.7],
    [0.8, 0.8, 0.2, 0.1]
])  # 示例矩阵
```

例如，要计算每个元素的平方，我们可以调用：

```python
np.square(A)
## array([[0.04, 0.36, 0.16, 0.16],
##        [0.  , 0.04, 0.16, 0.49],
##        [0.64, 0.64, 0.04, 0.01]])
```

#### 8.1.2 逐分量聚合

一维聚合函数（例如 `numpy.mean`、`numpy.quantile`）可用于汇总：

- 所有数据为单个数字（`axis=None`，这是默认值），
- 每列的数据（`axis=0`），以及
- 每行的数据（`axis=1`）。

以下是相应的示例：

```python
np.mean(A)
## 0.39999999999999997
np.mean(A, axis=0)
## array([0.33333333, 0.53333333, 0.33333333, 0.4       ])
np.mean(A, axis=1)
## array([0.4   , 0.325, 0.475])
```

> **重要** 我们要强调，`axis=1` 并不意味着我们得到的是列均值（尽管列构成了第二个轴，而且我们从0开始计数）。它表示的是矩阵被*沿着*哪个轴切分。遗憾的是，即使是本人有时也会搞错。

**练习 8.1** 给定 `nhanes_adult_female_bmx_2020`[^1] 数据集，计算每个身体测量指标的均值、标准差、最小值和最大值。

我们将在第8.4节回到多维数据聚合的主题。

#### 8.1.3 算术、逻辑和关系运算

回想一下，对于向量，如果两个输入长度相同，则可以应用二元运算符，如 `+`、`*`、`==`、`<=` 和 `&`，以及类似的逐元素函数（例如 `numpy.minimum`）。例如：

```python
np.array([1, 10, 100, 1000]) * np.array([7, -6, 2, 8])  # 逐元素
## array([    7,   -60,   200,  8000])
```

或者，其中一个输入可以是标量：

```python
np.array([1, 10, 100, 1000]) * -3
## array([   -3,    -30,   -300,  -3000])
```

更一般地，**numpy** 手册中称为*广播*[^2]的一组规则描述了此包如何处理不同形状的数组。

> **重要** 通常，对于两个矩阵，它们的列数/行数必须匹配或等于1。此外，如果一个操作数是一维数组，它将被提升为行向量。

让我们探讨所有可能的情况。

[^1]: https://github.com/gagolews/teaching-data/raw/master/marek/nhanes_adult_female_bmx_2020.csv
[^2]: https://numpy.org/devdocs/user/basics.broadcasting.html

#### 矩阵与标量

如果一个操作数是标量，那么它将被传播到所有矩阵元素。例如：

```python
(-1)*A
## array([[-0.2, -0.6, -0.4, -0.4],
##        [-0. , -0.2, -0.4, -0.7],
##        [-0.8, -0.8, -0.2, -0.1]])
```

它改变了每个元素的符号，这在数学上是矩阵 **X** 乘以标量 *c* 的一个实例：

此外，我们可以计算每个元素的平方³：

```python
A**2
## array([[0.04, 0.36, 0.16, 0.16],
##        [0.  , 0.04, 0.16, 0.49],
##        [0.64, 0.64, 0.04, 0.01]])
```

或者将每个元素与0.25进行比较。

```python
A >= 0.25
## array([[False,  True,  True,  True],
##        [False, False,  True,  True],
##        [ True,  True, False, False]])
```

#### 矩阵与矩阵

对于两个大小相同的矩阵，我们对*对应*的元素进行操作：

```python
B = np.tri(A.shape[0], A.shape[1])  # 仅作示例
B  # 一个下三角0-1矩阵
## array([[1., 0., 0., 0.],
##        [1., 1., 0., 0.],
##        [1., 1., 1., 0.]])
```

现在：

```python
A * B
## array([[0.2, 0. , 0. , 0. ],
##        [0. , 0.2, 0. , 0. ],
##        [0.8, 0.8, 0.2, 0. ]])
```

> ³ 这与矩阵自身相乘（我们将在第8.3节介绍）不同。

将每个 $a_{i,j}$ 乘以对应的 $b_{i,j}$。

这种行为扩展了代数中的一个概念：给定具有 $n$ 行和 $m$ 列的 **A** 和 **B**，+ 的结果是：

$$\mathbf{A} + \mathbf{B} = \begin{bmatrix} a_{1,1} + b_{1,1} & a_{1,2} + b_{1,2} & \cdots & a_{1,m} + b_{1,m} \\ a_{2,1} + b_{2,1} & a_{2,2} + b_{2,2} & \cdots & a_{2,m} + b_{2,m} \\ \vdots & \vdots & \ddots & \vdots \\ a_{n,1} + b_{n,1} & a_{n,2} + b_{n,2} & \cdots & a_{n,m} + b_{n,m} \end{bmatrix}.$$

得益于矩阵-矩阵和矩阵-标量运算，我们可以对每个元素执行各种测试，例如，

```python
(A >= 0.25) & (A <= 0.75)  # 逻辑矩阵 & 逻辑矩阵
## array([[False,  True,  True,  True],
##        [False, False,  True,  True],
##        [False, False, False, False]])
```

**示例 8.2** (*) 图8.1描绘了Himmelblau函数 $f(x, y) = (x^2 + y - 11)^2 + (x + y^2 - 7)^2$ 在 $x \in [-5, 5]$ 和 $y \in [-4, 4]$ 范围内的（填充）等高线图。为了绘制它，我们从这两个区间中探测了250个点，并调用 **numpy.meshgrid** 生成两个矩阵，形状均为250乘250，给出了相应二维网格上所有点的x和y坐标。借助于此，我们能够使用向量化数学运算来计算其上的值。

```python
x = np.linspace(-5, 5, 250)
y = np.linspace(-4, 4, 250)
xg, yg = np.meshgrid(x, y)
z = (xg**2 + yg - 11)**2 + (xg + yg**2 - 7)**2
plt.contourf(x, y, z, levels=20)
CS = plt.contour(x, y, z, levels=[1, 5, 10, 20, 50, 100, 150, 200, 250])
plt.clabel(CS, colors="black")
plt.show()
```

为了理解 **numpy.meshgrid** 生成的结果，让我们检查一下它在较少探测点下的输出：

```python
x = np.linspace(-5, 5, 3)
y = np.linspace(-4, 4, 5)
xg, yg = np.meshgrid(x, y)
xg
## array([[-5.,  0.,  5.],
##        [-5.,  0.,  5.],
##        [-5.,  0.,  5.],
##        [-5.,  0.,  5.],
##        [-5.,  0.,  5.]])
```

这里，每一列都是相同的。

## 8.1.3 矩阵与任意向量

一个 $n \times m$ 矩阵也可以与一个 $n \times 1$ 列向量组合：

```
A * np.array([1, 10, 100]).reshape(-1, 1)
## array([[ 0.2,  0.6,  0.4,  0.4],
##        [ 0. ,  2. ,  4. ,  7. ],
##        [80. , 80. , 20. , 10. ]])
```

它将列向量传播到所有列（从左到右）。类似地，将矩阵与一个 1×m 行向量组合，会将后者传播到所有行（从上到下）。

```
A + np.array([1, 2, 3, 4]).reshape(1, -1)
## array([[1.2, 2.6, 3.4, 4.4],
##        [1. , 2.2, 3.4, 4.7],
##        [1.8, 2.8, 3.2, 4.1]])
```

如果其中一个操作数是一维数组或长度为 m 的列表，它将被视为行向量。例如，下面是一个对每列进行*中心化*的例子：

```
np.round(A - np.mean(A, axis=0), 3)  # matrix - vector
## array([[-0.133,  0.067,  0.067, -0.   ],
##        [-0.333, -0.333,  0.067,  0.3  ],
##        [ 0.467,  0.267, -0.133, -0.3  ]])
```

这里不需要显式的 `.reshape(1, -1)`。
从数学上讲，虽然这不一定是标准记法，但我们允许将行向量与大小兼容的矩阵进行加减运算：

$$\mathbf{X} + \mathbf{t} = \mathbf{X} + [t_1\ t_2\ \dots\ t_m] = \begin{bmatrix} x_{1,1} + t_1 & x_{1,2} + t_2 & \dots & x_{1,m} + t_m \\ x_{2,1} + t_1 & x_{2,2} + t_2 & \dots & x_{2,m} + t_m \\ \vdots & \vdots & \ddots & \vdots \\ x_{n,1} + t_1 & x_{n,2} + t_2 & \dots & x_{n,m} + t_m \end{bmatrix}.$$
这对应于将矩阵中的每一行进行平移（移动）。

**练习 8.3** 在 `nhanes_adult_female_bmx_2020` 数据集中，对每一列进行标准化、归一化和最小-最大缩放（参见第 5.3.2 节）。每种情况只需一行代码即可完成。

#### 8.1.4 行向量与列向量 (*)

行向量与列向量组合，会导致对两个数组中*所有*元素对的每个*组合*执行操作（即，叉积；而不仅仅是*对应*的元素对）。

```
np.arange(1, 8).reshape(1, -1) * np.array([1, 10, 100]).reshape(-1, 1)
## array([[  1,   2,   3,   4,   5,   6,   7],
##        [ 10,  20,  30,  40,  50,  60,  70],
##        [100, 200, 300, 400, 500, 600, 700]])
```

**练习 8.4** 了解 `numpy.nonzero` 依赖于与我们这里讨论的二元运算符类似的形状广播规则，但并非针对所有三个参数。

**示例 8.5** (*) 示例 8.2 中的 Himmelblau 函数仅通过算术运算符定义，这些运算符都依赖于我们在本节讨论的形状广播。因此，调用 `numpy.meshgrid` 在点网格上计算 $f$ 并非真正必要：

```
x = np.linspace(-5, 5, 3)
y = np.linspace(-4, 4, 5)
xg = x.reshape(1, -1)
yg = y.reshape(-1, 1)
(xg**2 + yg - 11)**2 + (xg + yg**2 - 7)**2
## array([[116., 306., 296.],
##        [208., 178., 148.],
##        [340., 170., 200.],
##        [320.,  90., 260.],
##        [340., 130., 520.]])
```

另请参阅 `numpy.meshgrid` 中的 `sparse` 参数，以及第 12.3.1 节，该函数最终证明是有用的。

#### 8.1.5 其他行和列变换 (*)

本课程前面部分讨论的一些函数配备了 `axis` 参数，该参数支持独立处理每一行或每一列。例如，要计算每列中元素的秩，我们可以调用：

```
scipy.stats.rankdata(A, axis=0)  # columnwisely (along the rows)
## array([[2. , 2. , 2.5, 2. ],
##        [1. , 1. , 2.5, 3. ],
##        [3. , 3. , 1. , 1. ]])
```

一些函数的默认参数是 `axis=-1`，这意味着它们沿着最后一个轴应用（即，在矩阵情况下是列）：

```
np.diff(A)  # means axis=1 in this context (along the columns)
## array([[ 0.4, -0.2,  0. ],
##        [ 0.2,  0.2,  0.3],
##        [ 0. , -0.6, -0.1]])
```

将上述与分别计算每列的迭代差分（沿着行）进行比较：

```
np.diff(A, axis=0)
## array([[-0.2, -0.4,  0. ,  0.3],
##        [ 0.8,  0.6, -0.2, -0.6]])
```

如果向量化函数没有配备 `axis` 参数，我们可以通过调用 `numpy.apply_along_axis` 将其传播到所有行或列。例如，这里是另一种（你解决练习 8.3 了吗？）计算矩阵每列 z 分数的方法：

```
def standardise(x):
    return (x-np.mean(x))/np.std(x)

np.round(np.apply_along_axis(standardise, 0, A), 2)  # round for readability
## array([[-0.39,  0.27,  0.71, -0.  ],
##        [-0.98, -1.34,  0.71,  1.22],
##        [ 1.37,  1.07, -1.41, -1.22]])
```

但是，当然，我们更喜欢 (x-np.mean(x, axis=0))/np.std(x, axis=0)。

> 注意 (*) 矩阵是可迭代的（在第 3.4 节的意义上），但方式很有趣。也就是说，迭代器遍历矩阵中的每一行。编写：

```
r1, r2, r3 = A  # A has three rows
```

创建三个变量，每个变量代表 A 中的一个单独行，其中第二个是：

```
r2
## array([0. , 0.2, 0.4, 0.7])
```

## 8.2 矩阵索引

回想一下，对于一维数组，我们有四种可能的索引器选择（即，执行像 x[i] 这样的过滤时）：

- 标量（提取单个元素），
- 切片（选择规则的子序列，例如，每隔一个元素或前六个项目；返回现有数据的视图：它不会创建子集元素的独立副本），
- 整数向量（选择给定索引处的元素），
- 逻辑向量（选择索引器中对应于 True 的元素）。

矩阵是二维数组。因此，子集化需要两个索引。通过编写 A[i, j]，我们选择由 i 给出的行和由 j 给出的列。i 和 j 都可以是上述四种类型之一，因此我们有十种不同的情况需要考虑（跳过对称的情况）。

> 重要 一般来说：
- 每个标量索引将子集化对象的维度减少 1；
- 切片-切片和切片-标量索引返回现有数组的视图，因此在修改结果对象时需要小心；
- 通常，索引返回一个子矩阵（子块），它是给定行和列处元素的组合；
- 使用两个整数或逻辑向量进行索引是逐元素执行的，如果觉得形状广播的规则太复杂，应避免使用。

### 8.2.1 基于切片的索引

我们最喜欢的示例矩阵再次出现：

```
A = np.array([
    [0.2, 0.6, 0.4, 0.4],
    [0.0, 0.2, 0.4, 0.7],
    [0.8, 0.8, 0.2, 0.1]
])
```

基于两个切片的索引选择一个子矩阵：

```
A[::2, 3:]  # every second row, skip the first three columns
## array([[0.4],
##        [0.1]])
```

空切片选择对应轴上的所有元素：

```
A[:, ::-1]  # all rows, reversed columns
## array([[0.4, 0.4, 0.6, 0.2],
##        [0.7, 0.4, 0.2, 0. ],
##        [0.1, 0.2, 0.8, 0.8]])
```

让我们强调，结果*总是*以矩阵的形式呈现。

### 8.2.2 基于标量的索引

使用标量索引选择给定的行或列，减少输出对象的维度：

```
A[:, 3]  # one scalar: from two to one dimensions
## array([0.4, 0.7, 0.1])
```

它选择了第四列并给出了一个扁平向量（我们总是可以使用 **reshape** 方法将结果对象转换回矩阵）。此外：

```
A[0, -1]  # two scalars: from two to zero dimensions
## 0.4
```

它产生了第一行和最后一列的元素（标量）。

### 8.2.3 混合逻辑/整数向量与标量/切片索引器

逻辑和整数向量类对象也可用于元素选择。如果另一个索引器是切片或标量，结果是相当可预测的。例如：

```
A[ [0, -1, 0], ::-1 ]
## array([[0.4, 0.4, 0.6, 0.2],
##        [0.1, 0.2, 0.8, 0.8],
##        [0.4, 0.4, 0.6, 0.2]])
```

它选择了第一行、最后一行，然后又是第一行。接着，它反转了列的顺序。

```
A[ A[:, 0] > 0.1, : ]
## array([[0.2, 0.6, 0.4, 0.4],
##        [0.8, 0.8, 0.2, 0.1]])
```

它选择了A中第一列值大于0.1的行。

```
A[np.mean(A, axis=1) > 0.35, : ]
## array([[0.2, 0.6, 0.4, 0.4],
##        [0.8, 0.8, 0.2, 0.1]])
```

它获取了均值大于0.35的行。

```
A[np.argsort(A[:, 0]), : ]
## array([[0. , 0.2, 0.4, 0.7],
##        [0.2, 0.6, 0.4, 0.4],
##        [0.8, 0.8, 0.2, 0.1]])
```

它根据第一列的值对矩阵进行了排序（所有行以相同方式一起置换）。

**练习 8.6** 在 `nhanes_adult_female_bmx_2020` 数据集中，选择所有身高在均值 ± 2 个标准差范围内的参与者。

### 8.2.4 两个向量作为索引器 (*)

基于两个逻辑或整数向量的索引稍微更复杂一些，因为在这种情况下，不仅涉及某种形式的*形状广播*，还涉及*numpy*手册中可能写得不是最清晰的*高级索引*部分列出的所有令人头疼的例外情况。不过，振作起来：第10.5节指出，*pandas*中的索引甚至更麻烦。

为了保持理智，在实践中，使用两个向量索引器时最好格外小心，并且只坚持下面讨论的场景。首先，使用两个扁平整数索引器，我们逐个元素地选取：

```
A[ [0, -1, 0, 2, 0], [1, 2, 0, 2, 1] ]
## array([0.6, 0.2, 0.2, 0.2, 0.6])
```

它生成了A[0, 1], A[-1, 2], A[0, 0], A[2, 2], 和 A[0, 1]。

其次，要使用整数索引选择子矩阵（*子块*），最好确保第一个索引器是列向量，第二个是行向量（或类似对象，例如兼容的列表的列表）。

```
A[ [[0], [-1]], [[1, 3]] ]  # 类列向量列表，类行向量列表
## array([[0.6, 0.4],
##        [0.8, 0.1]])
```

第三，如果索引涉及逻辑向量，最好先将它们转换为整数向量（例如，通过调用 **numpy.flatnonzero**）。

```
A[ np.flatnonzero(np.mean(A, axis=1) > 0.35).reshape(-1, 1), [[0, 2, 3, 0]] ]
## array([[0.2, 0.4, 0.4, 0.2],
##        [0.8, 0.2, 0.1, 0.8]])
```

必要的重塑可以外包给 **numpy.ix_** 函数：

```
A[ np.ix_( np.mean(A, axis=1) > 0.35, [0, 2, 3, 0] ) ]  # np.ix_(行, 列)
## array([[0.2, 0.4, 0.4, 0.2],
##        [0.8, 0.2, 0.1, 0.8]])
```

或者，我们总是可以应用两次索引：

```
A[np.mean(A, axis=1) > 0.45, :][:, [0, 2, 3, 0]]
## array([[0.8, 0.2, 0.1, 0.8]])
```

这只是一个轻微的不便。在**pandas**中，每当需要*按位置*选择行和*按名称*选择列时，我们将被迫应用这种双重索引；参见第10.5节。

### 8.2.5 现有数组的视图 (*)

只有涉及两个切片或一个切片和一个标量的索引才会返回现有数组的*视图*<sup>8</sup>。例如：

```
B = A[:, ::2]
B
## array([[0.2, 0.4],
##        [0. , 0.4],
##        [0.8, 0.2]])
```

现在B和A共享内存。通过就地修改B，例如：

<sup>8</sup> https://numpy.org/devdocs/user/basics.copies.html

```
B *= -1
```

更改在A中也将可见：

```
A
## array([[-0.2,  0.6, -0.4,  0.4],
##        [-0. ,  0.2, -0.4,  0.7],
##        [-0.8,  0.8, -0.2,  0.1]])
```

这既节省时间又节省内存，但如果我们相当心不在焉，可能会导致一些意想不到的结果。读者已被警告。

在所有其他情况下，我们得到的是子集数组的副本。

### 8.2.6 添加和修改行与列

使用基于切片和标量的索引器，可以自然地用新内容替换行、列或单个元素：

```
A[:, 0] = A[:, 0]**2
```

然而，对于numpy数组，无法通过索引运算符添加全新的行或列。相反，需要从头开始创建整个数组，例如使用第7.1.4节讨论的函数之一。例如：

```
A = np.column_stack((A, np.sqrt(A[:, 0])))
A
## array([[ 0.04,  0.6 , -0.4 ,  0.4 ,  0.2 ],
##        [ 0.  ,  0.2 , -0.4 ,  0.7 ,  0.  ],
##        [ 0.64,  0.8 , -0.2 ,  0.1 ,  0.8 ]])
```

## 8.3 矩阵乘法、点积和欧几里得范数 (*)

矩阵代数是数据分析中使用的所有方法的核心，其中矩阵乘法通常是最基本的操作（例如，[21, 40]）。给定 A ∈ R^{n×p} 和 B ∈ R^{p×m}，它们的乘积是一个矩阵 C = AB ∈ R^{n×m}，其中 c_{i,j} 是 A 的第 i 行和 B 的第 j 列逐元素相乘后的和：

$$c_{i,j} = a_{i,1}b_{1,j} + a_{i,2}b_{2,j} + \cdots + a_{i,p}b_{p,j} = \sum_{k=1}^{p} a_{i,k}b_{k,j},$$

对于 i = 1, ..., n 和 j = 1, ..., m。例如：

```
A = np.array([
    [1, 0, 1],
    [2, 2, 1],
    [3, 2, 0],
    [1, 2, 3],
    [0, 0, 1],
])
B = np.array([
    [1, 0, 0, 0],
    [0, 4, 1, 3],
    [2, 0, 3, 1],
])
```

现在：

```
C = A @ B  # 或：A.dot(B)
C
## array([[ 3,  0,  3,  1],
##        [ 4,  8,  5,  7],
##        [ 3,  8,  2,  6],
##        [ 7,  8, 11,  9],
##        [ 2,  0,  3,  1]])
```

数学上，我们可以将其表示为：

![](img/b42e1a7cd7379b89aa232eff22c40592_178_0.png)

例如，第四行第三列的元素 $c_{4,3}$ 取左边矩阵的第四行 $\mathbf{a}_{4,.} = [1\ 2\ 3]$ 和右边矩阵的第三列 $\mathbf{b}_{.,3} = [0\ 1\ 3]^T$（用粗体强调），将对应元素相乘，并计算它们的和，即 $c_{4,3} = 1 \cdot 0 + 2 \cdot 1 + 3 \cdot 3 = 11$。

> **重要** 矩阵乘法只能在两个*尺寸兼容*的矩阵上执行：左边矩阵的列数必须与右边操作数的行数匹配。

另一个例子：

```
A = np.array([
    [1, 2],
    [3, 4]
])
I = np.array([  # np.eye(2)
    [1, 0],
    [0, 1]
])
A @ I  # 或 A.dot(I)
## array([[1, 2],
##        [3, 4]])
```

我们将矩阵 **A** 乘以单位矩阵 **I**，它是该运算的中性元素。这就是为什么结果与 **A** 相同。

> **重要** 在大多数教科书中，就像在本书中一样，**AB** 总是表示*矩阵乘法*。这与*逐元素乘法*是完全不同的运算。

将上述与以下内容进行比较：

```
A * I  # 逐元素乘法（哈达玛积）
## array([[1, 0],
##        [0, 4]])
```

> **练习 8.7** (*) 证明 (**AB**)<sup>T</sup> = **B**<sup>T</sup>**A**<sup>T</sup>。同时注意，通常矩阵乘法不满足交换律，即 **AB** ≠ **BA**。

> **注** 根据定义，矩阵乘法便于表示许多对向量中对应元素的乘积之和，我们称之为点积。更正式地说，给定两个向量 **x**, **y** ∈ ℝ<sup>p</sup>，它们的*点（或标量）积*是：

**x** · **y** = ∑<sub>i=1</sub><sup>p</sup> x<sub>i</sub>y<sub>i</sub>.

用矩阵乘法术语来说，如果 **x** 是行向量，**y**<sup>T</sup> 是列向量，那么上述可以写成 **xy**<sup>T</sup>。结果是一个单一的数字。

特别是，一个向量与自身的点积：

**x** · **x** = ∑<sub>i=1</sub><sup>p</sup> x<sub>i</sub><sup>2</sup>,

是 **x** 的欧几里得范数的平方（简单地说就是平方和），用于测量向量的*大小*（第5.3.2节）：

‖**x**‖ = √(∑<sub>i=1</sub><sup>p</sup> x<sub>i</sub><sup>2</sup>) = √(**x** · **x**) = √(**xx**<sup>T</sup>).

值得指出的是，欧几里得范数满足（除其他外）条件：‖**x**‖ = 0 当且仅当 **x** = **0** = (0, 0, ..., 0)。其平方自然也满足同样的条件。

**练习 8.8** 证明 $\mathbf{A}^T\mathbf{A}$ 给出的矩阵由 $\mathbf{A}$ 中所有列对的点积组成，而 $\mathbf{A}\mathbf{A}^T$ 存储了所有行对的点积。

第 9.3.2 节将指出，矩阵乘法可用于表示数据集中点的某些几何变换，例如缩放和旋转。此外，第 9.3.3 节简要讨论了矩阵逆的概念。第 9.3.4 节则介绍了其奇异值分解。

## 8.4 成对距离及相关方法 ($^*$)

许多数据分析方法依赖于*距离*的概念，它量化了两个点（例如，矩阵中的两行）彼此不同的程度。这里，我们将处理最自然的$^9$距离，称为欧几里得度量。我们在学校就知道它，当时我们用尺子来测量它。

### 8.4.1 欧几里得度量 ($^*$)

给定 $\mathbb{R}^m$ 中的两个点，$\boldsymbol{u} = (u_1, \dots, u_m)$ 和 $\boldsymbol{v} = (v_1, \dots, v_m)$，*欧几里得度量*根据相应的欧几里得范数定义：

$$\|\boldsymbol{u} - \boldsymbol{v}\| = \sqrt{(u_1 - v_1)^2 + (u_2 - v_2)^2 + \cdots + (u_m - v_m)^2} = \sqrt{\sum_{i=1}^m (u_i - v_i)^2},$$

即，对应坐标差的平方和的平方根。

特别地，对于一维数据 ($m=1$)，我们有 $\|\boldsymbol{u} - \boldsymbol{v}\| = |u_1 - v_1|$，即差的绝对值。

> **重要** 给定两个等长向量 $\boldsymbol{x}, \boldsymbol{y} \in \mathbb{R}^m$，它们差的点积：
>
> $$(\boldsymbol{x} - \boldsymbol{y}) \cdot (\boldsymbol{x} - \boldsymbol{y}) = (\boldsymbol{x} - \boldsymbol{y})(\boldsymbol{x} - \boldsymbol{y})^T = \sum_{i=1}^m (x_i - y_i)^2,$$
>
> 正是它们之间欧几里得距离的平方。

$^9$ 存在许多可能的距离，不仅可以衡量 $\mathbb{R}^m$ 中点的相似性，还可以衡量字符串（例如，Levenshtein 度量）、评分（例如，余弦不相似性）等。甚至有一本距离百科全书，[24]。

**练习 8.9** 考虑以下矩阵 $\mathbf{X} \in \mathbb{R}^{4 \times 2}$：

$$\mathbf{X} = \begin{bmatrix} 0 & 0 \\ 1 & 0 \\ -3/2 & 1 \\ 1 & 1 \end{bmatrix}.$$

计算（手动）：$\|\mathbf{x}_{1,\cdot} - \mathbf{x}_{2,\cdot}\|$、$\|\mathbf{x}_{1,\cdot} - \mathbf{x}_{3,\cdot}\|$、$\|\mathbf{x}_{1,\cdot} - \mathbf{x}_{4,\cdot}\|$、$\|\mathbf{x}_{2,\cdot} - \mathbf{x}_{4,\cdot}\|$、$\|\mathbf{x}_{2,\cdot} - \mathbf{x}_{3,\cdot}\|$、$\|\mathbf{x}_{1,\cdot} - \mathbf{x}_{1,\cdot}\|$ 和 $\|\mathbf{x}_{2,\cdot} - \mathbf{x}_{1,\cdot}\|$。

`scipy.spatial.distance.cdist` 计算两个矩阵 $\mathbf{X} \in \mathbb{R}^{n \times m}$ 和 $\mathbf{Y} \in \mathbb{R}^{k \times m}$ 中所有可能行对之间的距离。不过，我们需要小心。它会产生一个大小为 $n \times k$ 的距离矩阵，这可能会变得相当大。例如，对于 $n = k = 100\,000$，我们大约需要 80 GB 的 RAM 来存储它。

以下是同一数据集中所有点对之间的距离。

```python
X = np.array([
    [0,    0],
    [1,    0],
    [-1.5, 1],
    [1,    1]
])
import scipy.spatial.distance
D = scipy.spatial.distance.cdist(X, X)
D
## array([[0.        , 1.        , 1.80277564, 1.41421356],
##        [1.        , 0.        , 2.6925824 , 1.        ],
##        [1.80277564, 2.6925824 , 0.        , 2.5       ],
##        [1.41421356, 1.        , 2.5       , 0.        ]])
```

因此，$d_{i,j} = \|\mathbf{x}_{i,\cdot} - \mathbf{x}_{j,\cdot}\|$。对角线上为零是因为 $\|\mathbf{u} - \mathbf{v}\| = 0$ 当且仅当 $\mathbf{u} = \mathbf{v}$。此外，$\|\mathbf{u} - \mathbf{v}\| = \|\mathbf{v} - \mathbf{u}\|$，这意味着 $\mathbf{D}$ 的对称性，即 $\mathbf{D}^T = \mathbf{D}$。

图 8.2 展示了六个非平凡的成对距离。在左侧子图中，我们对距离的感知受到了干扰，因为纵横比（x 轴范围与 y 轴范围之比）不是 1:1。因此，为了能够评估空间关系，调用 `matplotlib.pyplot.axis("equal")` 非常重要。

```python
for s in range(2):
    plt.subplot(1, 2, s+1)
    if s == 1: plt.axis("equal")  # right subplot
    plt.plot(X[:, 0], X[:, 1], "ko")
    for i in range(X.shape[0]-1):
        for j in range(i+1, X.shape[0]):
            plt.plot(X[[i,j], 0], X[[i,j], 1], "k-", alpha=0.2)
            plt.text(
                np.mean(X[[i,j], 0]),
                np.mean(X[[i, j], 1]),
                np.round(D[i, j], 2)
            )
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_182_0.png)

图 8.2. 四个示例点之间的距离。在左侧图中，由于纵横比不是 1:1，它们的感知受到了干扰。

> **练习 8.10** (*) *每种度量也满足三角不等式：对所有 $u, v, w$，有 $\|u - v\| \leq \|u - w\| + \|w - v\|$。通过研究示例距离矩阵中的每个三元组来验证此性质是否成立。*

**重要** 一些流行的数据科学技术依赖于成对距离，例如：

- 多维数据聚合（下文提及），
- $k$-均值聚类（第 12.4 节），
- $k$-近邻回归（第 9.2.1 节）和分类（第 12.3.1 节），
- 缺失值插补（第 15.1 节），
- 密度估计（可用于异常值检测，见第 15.4 节）。

它们假设数据已经过适当预处理；例如，参见 [2]。特别是，矩阵列应处于相同的尺度（例如，标准化），否则计算其平方差之和可能根本没有意义。

### 8.4.2 质心 (*)

到目前为止，我们只讨论了聚合一维数据的方法，例如，分别处理每个矩阵列。一些引入的摘要可以推广到多维情况。

例如，可以证明向量 $(x_1, \dots, x_n)$ 的算术平均值是一个点 $c$，它最小化了自身与所有 $x_i$ 之间*平方*一维距离之和，即最小化 $\sum_{i=1}^n \|x_i - c\|^2 = \sum_{i=1}^n (x_i - c)^2$。更一般地，我们可以将数据集 $\mathbf{X} \in \mathbb{R}^{n \times m}$ 的*质心*定义为点 $\mathbf{c} \in \mathbb{R}^m$，使得总体*平方*距离最小：

$$\text{minimise} \sum_{i=1}^n \|\mathbf{x}_{i,\cdot} - \mathbf{c}\|^2 \quad \text{w.r.t. } \mathbf{c}.$$

其解为：

$$\mathbf{c} = \frac{1}{n} (\mathbf{x}_{1,\cdot} + \mathbf{x}_{2,\cdot} + \cdots + \mathbf{x}_{n,\cdot}) = \frac{1}{n} \sum_{i=1}^n \mathbf{x}_{i,\cdot},$$

即逐分量（逐列）的算术平均值。换句话说，其第 $j$ 个分量由下式给出：

$$c_j = \frac{1}{n} \sum_{i=1}^n x_{i,j}.$$

例如，图 8.2 中描绘的数据集的质心是：

```python
c = np.mean(X, axis=0)
c
## array([0.125, 0.5  ])
```

质心是我们在第 12.4 节讨论的 $k$-均值聚类方法的基础。

### 8.4.3 多维离差及其他聚合量 (**)

此外，作为多维离差的度量，我们可以考虑标准差的自然推广：

$$s = \sqrt{\frac{1}{n} \sum_{i=1}^n \|\mathbf{x}_{i,\cdot} - \mathbf{c}\|^2},$$

即到质心的平均平方距离的平方根。注意 $s$ 是一个单一的数字。

```python
np.sqrt(np.mean(scipy.spatial.distance.cdist(X, c.reshape(1, -1))**2))
## 1.1388041973930374
```

**注意** (**) 推广其他聚合函数并非易事，因为，除其他原因外，多维空间中没有自然的线性序关系（例如，参见 [76]）。例如，数据集凸包上的任何点都可以作为最小和最大观测值的类似物。

此外，逐分量中位数表现不佳（例如，它可能落在凸包之外）。相反，我们通常考虑中位数的不同推广：点 $\boldsymbol{m}$，它最小化距离（非平方）之和，$\sum_{i=1}^n \|\boldsymbol{x}_{i,\cdot} - \boldsymbol{m}\|$。尽管它没有解析解，但可以通过算法确定。

**注意** (**) 箱线图 [81] 是箱线图的可能多维推广之一。不幸的是，由于其在从业者中普及度较低，其使用相当有限。

### 8.4.4 固定半径和 $k$-近邻搜索 (**)

几种数据分析技术依赖于聚合关于给定点*局部邻域*中发生情况的信息。设 $\mathbf{X} \in \mathbb{R}^{n \times m}$ 是一个数据集，$\boldsymbol{x}' \in \mathbb{R}^m$ 是某个点，不一定来自 $\mathbf{X}$。我们有两个选择：

- *固定半径搜索*：对于某个半径 $r > 0$，我们寻找 $\mathbf{X}$ 中所有到 $\boldsymbol{x}'$ 的距离不大于 $r$ 的点的索引：

$$B_r(\boldsymbol{x}') = \{i : \|\boldsymbol{x}_{i,\cdot} - \boldsymbol{x}'\| \le r\};$$

- *k-近邻搜索*：对于某个（通常较小的）整数 $k \ge 1$，我们寻找 $\mathbf{X}$ 中最接近 $\boldsymbol{x}'$ 的 $k$ 个点的索引：

$$N_k(\boldsymbol{x}') = (i_1, i_2, \ldots, i_k),$$

使得对于所有 $j \notin \{i_1, \ldots, i_k\}$：

$$\|\boldsymbol{x}_{i_1,\cdot} - \boldsymbol{x}'\| \le \|\boldsymbol{x}_{i_2,\cdot} - \boldsymbol{x}'\| \le \ldots \le \|\boldsymbol{x}_{i_k,\cdot} - \boldsymbol{x}'\| \le \|\boldsymbol{x}_{j,\cdot} - \boldsymbol{x}'\|.$$

**注意** 集合 $S_r(\boldsymbol{x}') = \{\boldsymbol{u} : \|\boldsymbol{u} - \boldsymbol{x}'\| \le r\}$ 是以 $\boldsymbol{x}'$ 为中心、半径为 $r$ 的 $m$ 维欧几里得球（一个实心超球体）。特别地，在 $\mathbb{R}^1$ 中，$S_r(\boldsymbol{x}')$ 是以 $\boldsymbol{x}'$ 为中心、长度为 $2r$ 的区间，即 $[x'_1 - r, x'_1 + r]$。在 $\mathbb{R}^2$ 中，$S_r(\boldsymbol{x}')$ 是以 $(x'_1, x'_2)$ 为中心、半径为 $r$ 的圆。

这是一个示例数据集，由一些随机生成的点组成；参见图 8.3。

np.random.seed(777)
X = np.random.randn(25, 2)

让我们通过计算点 $x' = (0,0)$ 到 $\mathbf{X}$ 中每个点的距离，来考察该点的局部邻域。

```
x_test = np.array([0, 0])
import scipy.spatial.distance
D = scipy.spatial.distance.cdist(X, x_test.reshape(1, -1))
```

例如，以下是位于 $B_{0.75}(x')$ 内的点的索引：

```
r = 0.75
B = np.flatnonzero(D <= r)
B
## array([ 1, 11, 14, 16, 24])
```

以下是 11 个最近邻点，即 $N_{11}(x')$：

```
k = 11
N = np.argsort(D.reshape(-1))[:k]
N
## array([14, 24, 16, 11,  1, 22,  7, 19,  0,  9, 15])
```

请注意，为了绘制图 8.3，我们需要将纵横比设置为 1:1，否则圆形会看起来像椭圆。

```
fig, ax = plt.subplots()
ax.add_patch(plt.Circle(x_test, r, color="red", alpha=0.1))
for i in range(k):
    plt.plot(
        [x_test[0], X[N[i], 0]],
        [x_test[1], X[N[i], 1]],
        "r:", alpha=0.4
    )
plt.plot(X[:, 0], X[:, 1], "bo", alpha=0.1)
for i in range(X.shape[0]):
    plt.text(X[i, 0], X[i, 1], str(i), va="center", ha="center")
plt.plot(x_test[0], x_test[1], "rX")
plt.text(x_test[0], x_test[1], "$\mathbf{x}'$", va="center", ha="center")
plt.axis("equal")
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_186_0.png)

### 8.4.5 使用 K-d 树进行空间搜索 (**)

出于效率考虑，与其计算所有成对距离，不如依赖专用的数据结构，特别是当我们有大量的邻域相关查询时。scipy 实现了一种基于所谓 K 维树（K-d 树¹⁰）的空间搜索算法。

> 注意 (*) 在 K-d 树中，数据空间沿着笛卡尔坐标系（标准基）的轴被划分为超矩形。得益于这种表示方式，所有距离查询点过远的子区域都可以被剪枝，从而加速搜索。

让我们创建一个用于相对于 X 矩阵进行搜索的数据结构。

```
import scipy.spatial
T = scipy.spatial.KDTree(X)
```

假设我们想针对三个枢轴点进行查询：

```
X_test = np.array([
    [0,  0],
    [2,  2],
    [2, -2]
])
```

¹⁰ 在我们的上下文中，我们希望称它们为 m-d 树，但我们决定沿用传统名称。

以下是固定半径搜索（$r = 0.75$）的结果：

```
T.query_ball_point(X_test, 0.75)
## array([list([1, 11, 14, 16, 24]), list([20]), list([])], dtype=object)
```

我们看到该方法具有良好的向量化特性。我们同时对三个点进行了查询。结果，我们收到了一个类似列表的对象，其中存储了三个列表，代表感兴趣的索引。请注意，对于第三个点，在请求的范围（圆）内没有 **X** 中的元素，因此索引列表为空。

以下是五个最近邻点：

```
distances, indexes = T.query(X_test, 5)  # returns a tuple of length two
```

我们获得了到最近邻点的距离：

```
distances
## array([[0.31457701, 0.44600012, 0.54848109, 0.64875661, 0.71635172],
##        [0.20356263, 1.45896222, 1.61587605, 1.64870864, 2.04640408],
##        [1.2494805 , 1.35482619, 1.93984334, 1.95938464, 2.08926502]])
```

以及索引：

```
indexes
## array([[14, 24, 16, 11,  1],
##        [20,  5, 13,  2,  9],
##        [17,  3, 21, 12, 22]])
```

每个都是一个具有三行（对应于枢轴点的数量）和五列（所寻求的邻居数量）的矩阵。

> 注意 (*) 我们期望 $K$-d 树在低维空间中比暴力方法（我们计算所有成对距离）快得多。然而，由于所谓的*维度灾难*现象，有时当 $m \ge 5$ 时，速度提升可能非常小；例如，参见 [10]。

## 8.5 练习

**练习 8.11** *`numpy.mean(A, axis=0)` 计算的是 A 的行均值还是列均值？*

**练习 8.12** *形状广播是如何工作的？列出执行加法或乘法等算术运算时最常见的形状对情况。*

**练习 8.13** *索引矩阵的可能方式有哪些？*

**练习 8.14** *哪些类型的矩阵索引器返回现有数组的视图？*

**练习 8.15** (*) *如何选择一个由第一行和最后一行以及第一列和最后一列组成的子矩阵？*

**练习 8.16** *为什么在计算矩阵中点之间的欧几里得距离时需要适当的数据预处理？*

**练习 8.17** *点积、欧几里得范数和欧几里得距离之间有什么关系？*

**练习 8.18** *什么是质心？如何通过数据集中点之间的欧几里得距离来定义它？*

**练习 8.19** *固定半径搜索和少数最近邻搜索之间有什么区别？*

**练习 8.20** (*) *在什么情况下，K-d 树或其他空间搜索数据结构可能优于基于 `scipy.spatial.distance.cdist` 的暴力搜索？*

**练习 8.21** (**) *查看以下包中提供了哪些向量和矩阵处理功能：`TensorFlow`、`PyTorch`、`Theano` 和 `tinygrad`。它们的 API 是否与 `numpy` 的类似？*

# 9 探索变量之间的关系

回顾第 7.4 节，我们对美国国家健康与营养调查记录的身体测量数据进行了一些图形化探索性分析：

```
body = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/nhanes_adult_female_bmx_2020.csv",
    delimiter=",")[1:, :]  # skip the first row (column names)
body[:6, :]  # preview: the first six rows, all columns
## array([[ 97.1, 160.2,  34.7,  40.8,  35.8, 126.1, 117.9],
##        [ 91.1, 152.7,  33.5,  33. ,  38.5, 125.5, 103.1],
##        [ 73. , 161.2,  37.4,  38. ,  31.8, 106.2,  92. ],
##        [ 61.7, 157.4,  38. ,  34.7,  29. , 101. ,  90.5],
##        [ 55.4, 154.6,  34.6,  34. ,  28.3,  92.5,  73.2],
##        [ 62. , 144.7,  32.5,  34.2,  29.8, 106.7,  84.8]])
body.shape
## (4221, 7)
```

我们已经知道，$n = 4221$ 名成年女性参与者由七个不同的数值特征描述，顺序如下：

```
body_columns = np.array([
    "weight",      # weight (kg)
    "height",      # standing height (cm)
    "arm len.",    # upper arm length (cm)
    "leg len.",    # upper leg length (cm)
    "arm circ.",   # arm circumference (cm)
    "hip circ.",   # hip circumference (cm)
    "waist circ."  # waist circumference (cm)
])
```

不同列中的数据彼此之间存在某种*关联*。图 7.4 表明，较大的臀围*往往*伴随着较大的臂围，而后者指标并不能真正告诉我们太多关于身高的信息。在本章中，我们将讨论描述变量之间可能关系的方法。

## 9.1 度量相关性

让我们探索一些基本方法，用于度量（表示为单个数字）*两个*特征之间的关联程度。

### 9.1.1 皮尔逊线性相关系数

皮尔逊*线性相关*系数由下式给出：

$$r(\boldsymbol{x}, \boldsymbol{y}) = \frac{1}{n} \sum_{i=1}^{n} \frac{x_i - \bar{x}}{s_x} \frac{y_i - \bar{y}}{s_y},$$

其中 $s_x, s_y$ 表示两个序列 $\boldsymbol{x} = (x_1, \dots, x_n)$ 和 $\boldsymbol{y} = (y_1, \dots, y_n)$ 的标准差，$\bar{x}, \bar{y}$ 分别是它们的均值。

$r$ 是两个向量标准化版本的成对乘积$^1$的均值。它是它们*共同变化*（协方差）程度的归一化度量。以下是我们如何在两个示例向量上手动计算它：

```
x = body[:, 4]  # arm circumference
y = body[:, 5]  # hip circumference
x_std = (x-np.mean(x))/np.std(x)  # z-scores for x
y_std = (y-np.mean(y))/np.std(y)  # z-scores for y
np.mean(x_std*y_std)
## 0.8680627457873239
```

以下是实现相同公式的内置函数：

```
scipy.stats.pearsonr(x, y)[0]  # the function returns more than we need
## 0.868062745787324
```

**重要** 皮尔逊 $r$ 的性质包括：

1.  $r(\boldsymbol{x}, \boldsymbol{y}) = r(\boldsymbol{y}, \boldsymbol{x})$（它是对称的）；
2.  $|r(\boldsymbol{x}, \boldsymbol{y})| \leq 1$（它下界为 $-1$，*上界*为 $1$）；
3.  $r(\boldsymbol{x}, \boldsymbol{y}) = 1$ 当且仅当 $\boldsymbol{y} = a\boldsymbol{x} + b$，其中 $a > 0$ 且 $b$ 为任意值（当一个变量是另一个变量的递增*线性*函数时，它达到最大值）；
4.  $r(\boldsymbol{x}, -\boldsymbol{y}) = -r(\boldsymbol{x}, \boldsymbol{y})$（一个变量的负缩放（反射）会改变其符号）；
5.  $r(\boldsymbol{x}, a\boldsymbol{y} + b) = r(\boldsymbol{x}, \boldsymbol{y})$，对于任意 $a > 0$ 和 $b$（只要不改变元素的符号，它对输入的平移和缩放是不变的）。

$^1$ 第 9.3.1 节提到，$r$ 是向量中心化和标准化版本之间夹角的余弦值。

为了帮助建立一些直觉，我们使用一个辅助函数来绘制散点图并打印出皮尔逊相关系数 *r*（以及第 9.1.4 节讨论的斯皮尔曼相关系数 *ρ*；我们暂时忽略它），以此来说明几个值得注意的*相关性*：

```python
def plot_corr(x, y, axes_eq=False):
    r = scipy.stats.pearsonr(x, y)[0]
    rho = scipy.stats.spearmanr(x, y)[0]
    plt.plot(x, y, "o")
    plt.title(f"$r = {r:.3f}$, $\rho = {rho:.3f}$",
        fontdict=dict(fontsize=10))
    if axes_eq: plt.axis("equal")
```

## 完全线性相关

上述性质意味着，当且仅当 **y** = *a***x** + *b*（其中 *a* < 0 且 *b* 为任意值）时，*r*(**x**, **y**) = -1（当变量是彼此的线性递减函数时达到最小值）。此外，一个变量与其自身显然完全相关，即 *r*(**x**, **x**) = 1。因此，当一个变量是另一个变量的缩放和平移版本（线性函数）时，我们得到完全*线性相关*（-1 或 1）；参见图 9.1。

```python
x = np.random.rand(100)
plt.subplot(1, 2, 1); plot_corr(x, -0.5*x+3, axes_eq=True)  # 负斜率
plt.subplot(1, 2, 2); plot_corr(x,    3*x+10, axes_eq=True)  # 正斜率
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_192_0.png)

**重要提示** 负相关意味着当一个变量增加时，另一个变量减少，反之亦然（例如：体重与预期寿命）。

## 强线性相关

接下来，如果两个变量*近似*是彼此的线性函数，相关性将接近 -1 或 1。随着线性关系变得不那么明显，关联程度会趋向于 0；参见图 9.2。

```python
plt.figure(figsize=(plt.rcParams["figure.figsize"][0], )*2)  # 宽=高
x = np.random.rand(100)       # 随机 x（任意值）
y = 0.5*x                     # y 是 x 的线性函数
e = np.random.randn(len(x))   # 随机高斯噪声（期望值为 0）
plt.subplot(2, 2, 1); plot_corr(x, y)          # 原始 y
plt.subplot(2, 2, 2); plot_corr(x, y+0.05*e)  # 向 y 添加一些噪声
plt.subplot(2, 2, 3); plot_corr(x, y+0.1*e)   # 更多噪声
plt.subplot(2, 2, 4); plot_corr(x, y+0.25*e)  # 甚至更多噪声
plt.show()
```

回想一下，臂围和臀围具有相当高的正线性相关程度（$r \simeq 0.868$）。它们的散点图（图 7.4）看起来与这里描绘的某个情况有些相似。

**练习 9.1** *绘制一系列类似的图，但针对负相关的点对情况，例如 $y = -2x + 5$。*

**重要提示** 根据经验法则，线性相关程度为 0.9 或更大（或 -0.9 或更小）是相当强的。当接近 -0.8 和 0.8 时，我们就应该开始怀疑两个变量是否可能存在线性相关。一些统计学家更宽松；特别是在社会科学中，认为 0.6 是一个不错的相关程度并不少见，但这就像在沙子上建立你的证据基础。难怪如今一些领域正遭受可重复性危机（尽管这一普遍观察也有美好的例外）。

如果手头的数据集没有给我们太强的信心，我们有道德责任克制自己，避免做出不合理的陈述。绝不能误导我们数据分析练习的接收者。

![](img/b42e1a7cd7379b89aa232eff22c40592_194_0.png)

图 9.2. 直线上的数据，但带有不同数量噪声的线性相关系数。

## 无线性相关不意味着独立

对于两个*独立*变量，我们期望相关系数近似等于 0。然而，接近 0 的相关性并不一定意味着两个变量无关。皮尔逊 *r* 是一个*线性*相关系数，因此我们只量化了²这些类型的关系；参见图 9.3 的说明。

```python
plt.figure(figsize=(plt.rcParams["figure.figsize"][0], )*2)  # 宽=高
plt.subplot(2, 2, 1)
plot_corr(x, np.random.rand(100))  # 独立（不相关）
plt.subplot(2, 2, 2)
plot_corr(x, (2*x-1)**2-1)    # 二次依赖
plt.subplot(2, 2, 3)
plot_corr(x, np.abs(2*x-1))    # 绝对值
plt.subplot(2, 2, 4)
plot_corr(x, np.sin(10*np.pi*x))    # 正弦
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_195_0.png)

> ² 注意，在第 6.2.3 节中，我们也在检验*一个*非常具体的假设：一个分布是正态的，还是其他任何分布。我们只知道，如果数据确实遵循那个特定的分布，那么在 0.1% 的情况下，原假设不会被拒绝。其余的都是沉默。

## 虚假线性相关

更重要的是，有时我们可能会陷入*虚假*相关的陷阱。当数据实际上是函数依赖的，关系不是线性的，但点却排列在离一条线不远的地方时，就会发生这种情况；参见图 9.4 的一些示例。

```python
plt.figure(figsize=(plt.rcParams["figure.figsize"][0], )*2)  # 宽=高
plt.subplot(2, 2, 1)
plot_corr(x, np.sin(0.6*np.pi*x))  # 正弦
plt.subplot(2, 2, 2)
plot_corr(x, np.log(x+1))          # 对数
plt.subplot(2, 2, 3);
plot_corr(x, np.exp(x**2))         # 平方的指数
plt.subplot(2, 2, 4)
plot_corr(x, 1/(x/2+0.2))          # 倒数
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_196_0.png)

图 9.4. 看起来像线性的非线性关系示例，至少对皮尔逊 $r$ 而言是这样。

单一的度量不可能是完美的：我们试图将 $n$ 个数据点压缩成一个数字。很明显，有许多不同的数据集，有时差异显著，却产生相同的相关程度。

## 相关不等于因果

高相关程度（无论是正相关还是负相关）并不意味着两个变量之间存在任何*因果*关系。我们不能说拥有大的臂围会影响臀围大小，反之亦然。可能存在某个*潜在*变量影响着这两个变量（例如，可能也与体重有关？）。

**练习 9.2** 医疗建议通常是基于相关性和类似的关联测量工具制定的。我们需要知道如何解释它们，因为它从来不是真正的因果关系；相反，它都是关于在更大的群体中检测共同模式。例如，在“肥胖会增加腰痛和糖尿病的可能性”中，我们并不是说一个必然意味着另一个，或者如果你不超重，就没有患上这两种疾病的风险。情况也可能反过来，因为腰痛可能导致锻炼减少，然后体重增加。现实是复杂的。在健康状况集合中寻找类似的模式。

> **注意** 相关性分析有助于构建回归模型，我们希望在其中识别出一个变换，将一个变量表示为一个或多个其他特征的函数。例如，当我们说 *y* 可以用 *ax + b* 近似建模时，回归分析可以识别出最佳匹配的 *a* 和 *b* 系数；更多细节请参见第 9.2.3 节。

### 9.1.2 相关性热力图

调用 `numpy.corrcoef(body, rowvar=False)` 可以确定我们数据集中所有变量对之间的线性相关系数。我们可以通过一个经过美化的 `matplotlib.pyplot.imshow` 调用，将它们漂亮地描绘在热力图上。

```python
def corrheatmap(R, labels):
    """
    绘制相关性热力图，给定：
    * R - 所有变量对的相关系数矩阵，
    * labels - 列名列表
    """
    assert R.shape[0] == R.shape[1] and R.shape[0] == len(labels)
    k = R.shape[0]

    # 使用自定义调色板绘制热力图
    # （相关性在 [-1, 1] 范围内）
    plt.imshow(R, cmap=plt.colormaps.get_cmap("RdBu"), vmin=-1, vmax=1)

    # 添加文本标签
    for i in range(k):
        for j in range(k):
            plt.text(i, j, f"{R[i, j]:.2f}", ha="center", va="center",
                     color="black" if np.abs(R[i, j])<0.5 else "white")
```

plt.xticks(np.arange(k), labels=labels, rotation=30)
plt.tick_params(axis="x", which="both",
                labelbottom=True, labeltop=True, bottom=False, top=False)

plt.yticks(np.arange(k), labels=labels)
plt.tick_params(axis="y", which="both",
                labelleft=True, labelright=True, left=False, right=False)

plt.grid(False)

参见图9.5的绘图。

plt.figure(figsize=(plt.rcParams["figure.figsize"][0], )*2)  # width=height
R = np.corrcoef(body, rowvar=False)
order = [4, 5, 6, 0, 2, 1, 3]  # chiefly for aesthetics
corrheatmap(R[np.ix_(order, order)], body_columns[order])
plt.show()

请注意，我们对列进行了排序³，以揭示一些自然出现的变量*聚类*：例如，臂围、臀围、腰围和体重都具有相当强的相关性。

当然，主对角线上都是1.0，因为一个变量与自身显然完全相关。这个热力图是对称的，这源于性质 *r*(**x**, **y**) = *r*(**y**, **x**)。

**示例 9.3** (*) 要获取相关性最强（无论是正相关还是负相关）的一对变量的行和列索引，我们应首先取相关矩阵的上（或下）三角部分（参见 *numpy.triu* 或 *numpy.tril*），以忽略无关和重复的项：

Ru = np.triu(np.abs(R), 1)
np.round(Ru, 2)
## array([[0.  , 0.35, 0.55, 0.19, 0.91, 0.95, 0.9 ],
##        [0.  , 0.  , 0.67, 0.66, 0.15, 0.2 , 0.13],
##        [0.  , 0.  , 0.  , 0.48, 0.45, 0.46, 0.43],
##        [0.  , 0.  , 0.  , 0.  , 0.08, 0.1 , 0.03],
##        [0.  , 0.  , 0.  , 0.  , 0.  , 0.87, 0.85],
##        [0.  , 0.  , 0.  , 0.  , 0.  , 0.  , 0.9 ],
##        [0.  , 0.  , 0.  , 0.  , 0.  , 0.  , 0.  ]])

然后找到最大值的位置：

pos = np.unravel_index(np.argmax(Ru), Ru.shape)
pos  # (row, column)
## (0, 5)
body_columns[ list(pos) ]  # indexing by a tuple has a different meaning
## array(['weight', 'hip circ.'], dtype='<U11')

> ³ (*) 这可以通过将相关矩阵转换为距离矩阵（例如，1 − |**R**| 或 1 − **R**²）后，应用某些层次聚类算法自动完成。

![](img/b42e1a7cd7379b89aa232eff22c40592_199_0.png)

体重和臀围是相关性最强的一对。

请注意，`numpy.argmax` 返回的是扁平化（一维）数组中的索引。我们必须使用 `numpy.unravel_index` 将其转换为二维索引。

**示例 9.4** (*) 使用 `seaborn.heatmap` 绘制相关热力图。

### 9.1.3 变换数据上的线性相关系数

皮尔逊系数也可以应用于变量的非线性变换版本，例如对数（还记得收入吗？）、平方、平方根等。

让我们考虑2020年CIA世界概况⁴的一个摘录，其中我们有许多国家的数据：

⁴ https://www.cia.gov/the-world-factbook

人均国内生产总值（基于购买力平价）和出生时预期寿命。

world = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" + \
    "teaching-data/master/marek/world_factbook_2020_subset1.csv",
    delimiter=",")[1:, :]  # skip the first row (column names)
world[:6, :]  # preview
## array([[ 2000. ,    52.8],
##        [12500. ,    79. ],
##        [15200. ,    77.5],
##        [11200. ,    74.8],
##        [49900. ,    83. ],
##        [ 6800. ,    61.3]]))

图9.6在散点图上描绘了这些数据。

plt.subplot(1, 2, 1)
plot_corr(world[:, 0], world[:, 1])
plt.xlabel("per capita GDP PPP")
plt.ylabel("life expectancy (years)")
plt.subplot(1, 2, 2)
plot_corr(np.log(world[:, 0]), world[:, 1])
plt.xlabel("log(per capita GDP PPP)")
plt.yticks()
plt.show()

![](img/b42e1a7cd7379b89aa232eff22c40592_200_0.png)

图9.6. 预期寿命与国内生产总值（购买力平价）的散点图，分别在线性（左）和对数尺度（右）上。

如果我们计算这两者之间的皮尔逊 *r*，我们会注意到线性相关性相当弱：

scipy.stats.pearsonr(world[:, 0], world[:, 1])[0]
## 0.6564719454863747

然而，GDP的对数与预期寿命已经具有相当强的线性相关性：

scipy.stats.pearsonr(np.log(world[:, 0]), world[:, 1])[0]
## 0.8066505089380016

这意味着通过 $y = a \log x + b$ 来建模我们的数据可能是一个值得考虑的想法。

### 9.1.4 斯皮尔曼等级相关系数

有时我们可能热衷于衡量任何类型的*单调相关*的程度——一个变量在多大程度上是另一个变量的递增或递减函数（在正域上是线性、对数、二次等）。在这种情况下，斯皮尔曼*等级相关*系数经常被使用：

$\rho(\boldsymbol{x}, \boldsymbol{y}) = r(R(\boldsymbol{x}), R(\boldsymbol{y})),$

它$^5$是在 $\boldsymbol{x}$ 和 $\boldsymbol{y}$ 中所有元素的对应等级向量（分别记为 $R(\boldsymbol{x})$ 和 $R(\boldsymbol{y})$）上计算的皮尔逊线性系数。因此，以下两次调用是等效的：

scipy.stats.spearmanr(world[:, 0], world[:, 1])[0]
## 0.8275220380818622
scipy.stats.pearsonr(
    scipy.stats.rankdata(world[:, 0]),
    scipy.stats.rankdata(world[:, 1])
)[0]
## 0.8275220380818622

让我们指出，这个度量对输入变量的单调变换（符号除外）是不变的。这是因为它们不会改变观测值的等级（或者只是反转它们）。

scipy.stats.spearmanr(np.log(world[:, 0]), -np.sqrt(world[:, 1]))[0]
## -0.8275220380818622

**练习 9.5** 我们在 `plot_corr` 函数生成的所有输出中都包含了 $\rho$ 值。回顾所有前面的图形。

**练习 9.6** 应用 `numpy.corrcoef` 和 `scipy.stats.rankdata`（使用适当的 `axis` 参数）来计算 `body` 中所有变量对的斯皮尔曼相关矩阵。将其绘制在热力图上。

$^5$ 如果方法 Y 只不过是应用于变换数据的 X，我们不认为它是一个全新的方法。

**练习 9.7** (*) 绘制 world 和 body 数据集中每列等级的散点图。

## 9.2 回归任务 (*)

假设我们被给定一个 $m$ 维空间中的 $n$ 个点的*训练/参考*集，表示为矩阵 $\mathbf{X} \in \mathbb{R}^{n \times m}$，以及一组 $n$ 个对应的数值结果 $\mathbf{y} \in \mathbb{R}^n$。*回归*旨在找到 $m$ 个*独立/解释/预测*变量与一个选定的*依赖/响应/预测*变量之间的函数，该函数可以应用于任何测试点 $\mathbf{x}' \in \mathbb{R}^m$：

$$\hat{y}' = f(x'_1, x'_2, \dots, x'_m),$$

并且以一种*可用*的方式*近似*参考结果。

### 9.2.1 K近邻回归 (*)

一种相当直接的回归方法依赖于聚合与测试点 $\mathbf{x}'$ 的几个最近邻相关的参考输出；参见第8.4.4节。

在 $k$ 近邻回归中，对于固定的 $k \ge 1$ 和任何给定的 $\mathbf{x}' \in \mathbb{R}^m$，$\hat{y} = f(\mathbf{x}')$ 的计算如下。

1.  找到 $\mathbf{X}$ 中与 $\mathbf{x}'$ 最近的 $k$ 个点的索引 $N_k(\mathbf{x}') = \{i_1, \dots, i_k\}$，即满足对所有 $j \notin \{i_1, \dots, i_k\}$：

$$\|\mathbf{x}_{i_1, \cdot} - \mathbf{x}'\| \le \dots \le \|\mathbf{x}_{i_k, \cdot} - \mathbf{x}'\| \le \|\mathbf{x}_{j, \cdot} - \mathbf{x}'\|.$$

2.  返回 $(y_{i_1}, \dots, y_{i_k})$ 的算术平均值作为结果。

这是一个直接的实现，为 X_test 中的每个点生成预测：

def knn_regress(X_test, X_train, y_train, k):
    t = scipy.spatial.KDTree(X_train.reshape(-1, 1))
    i = t.query(X_test.reshape(-1, 1), k)[1]  # indices of NNs
    y_nn_pred = y_train[i]  # corresponding reference outputs
    return np.mean(y_nn_pred, axis=1)

例如，让我们在 body 数据集中将体重（第一列）表示为臀围（第六列）的函数：

$$\text{weight} = f_1(\text{hip circumference}) \quad (+\text{some error}).$$

我们也可以将不同国家的出生时预期寿命（world 数据集）建模为一个关于其人均GDP（PPP）的函数：

$$\text{预期寿命} = f_2(\text{人均GDP}) \quad (+\text{一些误差}).$$

两者都是*简单*回归问题的实例，即只有一个自变量（$m = 1$）。我们可以通过以下函数轻松创建其吸引人的可视化：

```python
def knn_regress_plot(x, y, K, num_test_points=1001):
    """
    x - 1D vector - reference inputs
    y - 1D vector - corresponding outputs
    K - numbers of near neighbours to test
    num_test_points - number of points to test at
    """
    plt.plot(x, y, "o", alpha=0.1)
    _x = np.linspace(x.min(), x.max(), num_test_points)
    for k in K:
        _y = knn_regress(_x, x, y, k)  # see above
        plt.plot(_x, _y, label=f"$k={k}$")
    plt.legend()
```

图9.7描绘了几个不同$k$值下的拟合函数。

```python
plt.subplot(1, 2, 1)
knn_regress_plot(body[:, 5], body[:, 0], [5, 25, 100])
plt.xlabel("hip circumference")
plt.ylabel("weight")

plt.subplot(1, 2, 2)
knn_regress_plot(world[:, 0], world[:, 1], [5, 25, 100])
plt.xlabel("per capita GDP PPP")
plt.ylabel("life expectancy (years)")

plt.show()
```

我们得到了原始数据集的*平滑*版本。我们没有精确地再现参考数据点这一事实，反映在上述方程中的（比喻性）误差项中。它的作用是强调存在一些自然的数据变异性；毕竟，一个人的体重并非完全由其臀围决定，生活也并非只关乎金钱。

对于较小的$k$，我们更紧密地适应数据点。除非数据噪声很大，否则这可能是值得的。$k$越大，近似越平滑，但代价是丢失精细细节，并且在定义域边界处（此处：图的左右部分）可用性受限。

通常，邻居的数量是通过试错法选择的（就像直方图中的分箱数一样；参见第4.3.3节）。

![](img/b42e1a7cd7379b89aa232eff22c40592_204_0.png)

图9.7. 示例数据集的*k*近邻回归曲线。*k*越大，近似越粗糙。

> **注意** (**) 一些方法使用加权算术平均值来聚合*k*个参考输出，权重与到邻居的距离成反比（更近的输入被认为更重要）。

此外，我们可以通过简单地将$N_k(\mathbf{x}')$替换为$B_r(\mathbf{x}')$来轻松构建某种形式的固定半径搜索回归，而不是使用少数最近邻；参见第8.4.4节。然而，请注意，这样我们可能会使函数在定义域的稀疏区域变得未定义。

### 9.2.2 从数据到（线性）模型 (*)

不幸的是，要为新数据点生成预测，*k*近邻回归要求训练样本始终可用。它不会*综合*或*简化*输入；相反，它就像一个黑匣子一样工作。如果我们为生成的预测提供一个数学方程，它将会是冗长且晦涩的。

在这种情况下，为了强调$f$依赖于训练样本，我们有时使用更明确的符号$f(\mathbf{x}'|\mathbf{X}, \mathbf{y})$或$f_{\mathbf{X}, \mathbf{y}}(\mathbf{x}')$。

在许多情况下，我们可能更愿意创建一个数据*模型*，其形式为易于解释的数学函数。一个简单但仍然相当灵活的选择是通过以下形式的仿射映射来解决回归问题：

$$y = f(x_1, x_2, \dots, x_m) = c_1 x_1 + c_2 x_2 + \dots + c_m x_m + c_{m+1},$$

或者，用矩阵乘法表示：

$$y = \mathbf{c}\mathbf{x}^T + c_{m+1},$$

其中$\mathbf{c} = [c_1\ c_2\ \cdots\ c_m]$且$\mathbf{x} = [x_1\ x_2\ \cdots\ x_m]$。

对于$m = 1$，上述公式简单地定义了一条直线，我们传统上将其表示为：

$$y = ax + b,$$

即，我们将$x_1 \mapsto x$，$c_1 \mapsto a$（斜率），以及$c_2 \mapsto b$（截距）。

对于$m > 1$，我们得到不同的超平面（平面概念的高维推广）。

> **重要** 定义方程中单独的截距项“$+c_{m+1}$”可能处理起来相当不便。因此，我们将自己限制在线性映射，如：

$$y = \mathbf{c}\mathbf{x}^T,$$

但其中我们可以在$\mathbf{x}$*内部*的某个地方有一个显式的常数-1分量。例如：

$$\mathbf{x} = [x_1\ x_2\ \cdots\ x_m\ 1].$$

与$\mathbf{c} = [c_1\ c_2\ \cdots\ c_m\ c_{m+1}]$一起，由于$c_{m+1} \cdot 1 = c_{m+1}$，这个新设置等同于原始设置。

不失一般性，从现在起我们假设$\mathbf{x}$是$m$维的，无论其内部是否有常数-1。

### 9.2.3 最小二乘法 ($^*$)

一个线性模型唯一$^6$地由系数$c_1, \dots, c_m$编码。为了找到它们，对于输入（训练）集中的每个点$\mathbf{x}_i$，我们通常期望*预测*值：

$$\hat{y}_i = f(x_{i,1}, x_{i,2}, \dots, x_{i,m}) = f(\mathbf{x}_i|\mathbf{c}) = \mathbf{c}\mathbf{x}_i^T,$$

尽可能*接近*对应的参考值$y_i$。

有许多衡量*接近度*的方法，但最流行的一种$^7$使用*残差平方和*（真实输出减去预测输出）的概念：

$$\text{SSR}(\mathbf{c}|\mathbf{X}, \mathbf{y}) = \sum_{i=1}^n (y_i - \hat{y}_i)^2 = \sum_{i=1}^n \left(y_i - (c_1 x_{i,1} + c_2 x_{i,2} + \cdots + c_m x_{i,m})\right)^2,$$

$^6$ 为了将模型存储以供进一步参考，我们只需要序列化其$m$个系数，例如，存储在JSON或CSV文件中。

$^7$ 由于可计算性和数学可分析性，我们通常在更高级的统计数据分析课程中探索这些，例如[9, 23, 48]。

它是$\boldsymbol{c} = (c_1, \dots, c_m)$的函数（对于固定的$\mathbf{X}, \mathbf{y}$）。

所述线性回归问题的*最小二乘*解将由使SSR最小化的系数向量$\boldsymbol{c}$定义。基于我们关于矩阵乘法的讨论，这等同于解决优化任务：

$$\text{minimise } (\mathbf{y} - \boldsymbol{c}\mathbf{X}^T)(\mathbf{y} - \boldsymbol{c}\mathbf{X}^T)^T \quad \text{w.r.t. } (c_1, \dots, c_m) \in \mathbb{R}^m,$$

因为$\hat{\mathbf{y}} = \boldsymbol{c}\mathbf{X}^T$以行向量的形式给出预测值（勤奋的读者现在可以鼓励在纸上检查一下），$\mathbf{r} = \mathbf{y} - \hat{\mathbf{y}}$计算所有$n$个残差，而$\mathbf{r}\mathbf{r}^T$给出它们的平方和。

最小二乘法是回归分析（曲线拟合）中最简单和最自然的方法之一。其理论基础（微积分...）由高斯在200多年前发展，后来由勒让德完善。

> 注意 ($^*$) 如果点恰好位于一个超平面上（插值问题），$\mathbf{y} = \boldsymbol{c}\mathbf{X}^T$将有一个精确解，等同于求解线性方程组$\mathbf{y} - \boldsymbol{c}\mathbf{X}^T = \mathbf{0}$。然而，在我们的设置中，我们假设现实与理论模型之间可能存在一些测量误差或其他差异。为了解决这个问题，我们试图解决一个更一般的问题，即找到一个超平面，使得$\|\mathbf{y} - \boldsymbol{c}\mathbf{X}^T\|^2$尽可能小。

这个优化任务可以解析地解决（计算SSR关于每个$c_1, \dots, c_m$的偏导数，将它们设为0，并求解一个简单的线性方程组）。这产生了$\boldsymbol{c} = \mathbf{y}\mathbf{X}(\mathbf{X}^T\mathbf{X})^{-1}$，其中$\mathbf{A}^{-1}$是矩阵$\mathbf{A}$的逆，即满足$\mathbf{A}\mathbf{A}^{-1} = \mathbf{A}^{-1}\mathbf{A} = \mathbf{I}$的矩阵；参见`numpy.linalg.inv`。由于直接对较大的矩阵求逆在数值上不太稳健，我们宁愿依赖更专业的算法。

下面提到的`scipy.linalg.lstsq`函数提供了一个相当数值稳定（但见第9.2.9节）的过程，该过程基于模型矩阵的奇异值分解。

让我们回到NHANES研究摘录，再次将体重（第一列）表示为臀围（第六列）的函数，但这次使用形式为$^8$的仿射映射：

$$\text{体重} = a \cdot \text{臀围} + b \quad (+\text{一些误差}).$$

*设计（模型）矩阵*$\mathbf{X}$和参考$\mathbf{y}$是：

$^8$ 我们有时会明确列出对应于残差的误差项。这是为了向读者保证我们并不天真，并且我们知道我们在做什么。我们从相关变量的散点图中看到，数据并不完全位于一条直线上。每个模型都只是所描述现实的理想化/简化。明智的做法是不时提醒自己这一点。

### 9.2.4 残差分析 (*)

所选6个观测值的残差（即估计误差——我们的预期值与实际值之差）在图9.9中进行了可视化。

```python
r = y_train - y_pred  # residuals
np.round(r[preview_indices], 2)  # preview
## array([ -0.23, -12.17,   5.61,   9.17,   5.56,  -5.36])
```

我们希望平方残差（在所有点上的平均值）尽可能小。最小二乘法确保了这一点*相对于所选模型*（即线性模型）成立。然而，这仍然不意味着我们得到的结果构成了对训练数据的良好拟合。因此，我们需要进行*残差分析*。

有趣的是，残差的平均值总是为零：

$$\frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i) = 0.$$

因此，如果我们想将残差总结为一个数字，我们可以使用例如均方根误差：

$$\text{RMSE}(\mathbf{y}, \hat{\mathbf{y}}) = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2}.$$

```python
np.sqrt(np.mean(r**2))
## 6.948470091176111
```

希望我们能看到，RMSE是我们已经试图最小化的SSR（残差平方和）的函数。

或者，我们可以计算平均绝对误差：

$$\text{MAE}(\mathbf{y}, \hat{\mathbf{y}}) = \frac{1}{n} \sum_{i=1}^{n} |y_i - \hat{y}_i|.$$

```python
np.mean(np.abs(r))
## 5.207073583769202
```

MAE具有很好的可解释性：它衡量了我们*平均*误差多少千克。还不错。

**练习 9.9** *拟合一条回归线，将体重解释为腰围的函数，并计算相应的RMSE和MAE。它们是否比使用臀围作为解释变量时更好？*

> **注意** 通常，拟合简单（涉及一个自变量）的线性模型仅对高度线性相关的变量有意义。有趣的是，如果*y*和*x*都经过标准化，且*r*是它们的皮尔逊系数，那么最小二乘解由*y = rx*给出。

为了验证拟合的模型是否不是极其错误（例如，当我们对明显遵循不同函数关系的数据拟合线性模型时），残差与拟合值的散点图会有所帮助；参见图9.10。理想情况下，点应完全随机地分布其中，没有任何依赖结构（同方差性）。

```python
plt.plot(y_pred, r, "o", alpha=0.1)
plt.axhline(0, ls="--", color="red")  # horizontal line at y=0
plt.xlabel("fitted values")
plt.ylabel("residuals")
plt.show()
```

**练习 9.10** *比较¹⁰图9.7左侧所示的k近邻回归曲线的RMSE和MAE。同时，绘制残差与拟合值的散点图。*

对于使用最小二乘法拟合的线性模型，我们有：

$$\frac{1}{n} \sum_{i=1}^{n} (y_i - \bar{y})^2 = \frac{1}{n} \sum_{i=1}^{n} (\hat{y}_i - \bar{y})^2 + \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2.$$

换句话说，因变量的方差（左侧）可以分解为预测值的方差与平均平方残差之和。将其乘以*n*，我们得到*总*平方和等于*解释*平方和加上*残差*平方和：

TSS = ESS + RSS.

¹⁰ 在*k*近邻回归中，我们并非旨在最小化任何特定目标。如果模型在某些指标（如RMSE或MAE）上表现良好，我们可以认为自己很幸运。然而，一些渐近结果保证了在大样本量下生成结果的最优性（例如，一致性）；参见，例如，[23]。

我们渴望ESS尽可能接近TSS。同样地，如果RSS等于0，那就太好了。

*决定系数*（未调整的R平方，有时简称为*分数*）是一个流行的标准化、无量纲的度量，当我们对建模问题没有特定领域知识时，它比原始的ESS或RSS更容易解释。其计算公式为：

$$R^2(\mathbf{y}, \hat{\mathbf{y}}) = \frac{\text{ESS}}{\text{TSS}} = 1 - \frac{\text{RSS}}{\text{TSS}} = 1 - \frac{s_r^2}{s_y^2}.$$

```python
1 - np.var(y_train-y_pred)/np.var(y_train)
## 0.8959634726270759
```

在当前上下文中<sup>11</sup>，决定系数是模型中自变量所解释的因变量方差的比例。它越接近1越好。一个总是返回$y$均值的虚拟模型的R平方为0。

在我们的例子中，$R^2 \approx 0.9$相当高，这表明拟合效果相当好。

> **注意** ($^*$) 有一些统计结果可以依赖，前提是

<sup>11</sup> 对于*非*通过最小二乘法生成的模型，决定系数也可能为负，特别是当拟合效果极差时。另外，请注意此度量依赖于数据集。因此，它不应用于比较解释不同因变量的模型。

残差是独立的随机变量，其期望为零且方差相同（例如，高斯-马尔可夫定理）。此外，如果它们服从正态分布，那么我们就可以使用多种假设检验（例如，检验系数的显著性）。这就是为什么在各种教科书中会额外验证这些假设。但在这门入门课程中，我们不会深入探讨这些。

### 9.2.5 多元回归 (*)

作为另一个例子，让我们拟合一个涉及两个自变量的模型：臂围和臀围：

```python
X_train = np.insert(body[:, [4, 5]], 2, 1, axis=1)  # append a column of 1s
res = scipy.linalg.lstsq(X_train, y_train)
c = res[0]
np.round(c, 2)
## array([  1.3 ,   0.9 , -63.38])
```

我们拟合出的平面方程为：

体重 = 1.3 × 臂围 + 0.9 × 臀围 – 63.38。

我们跳过可视化部分，因为我们不期望它能生成一个可读的图表：这些是多维数据。决定系数为：

```python
y_pred = c @ X_train.T
r = y_train - y_pred
1-np.var(r)/np.var(y_train)
## 0.9243996585518783
```

均方根误差：

```python
np.sqrt(np.mean(r**2))
## 5.923223870044695
```

平均绝对误差：

```python
np.mean(np.abs(r))
## 4.431548244333898
```

这是一个比之前模型稍好的模型。我们可以更准确地预测参与者的体重，代价是模型复杂度的增加。

### 9.2.6 变量变换与可线性化模型 (**)

我们并不局限于输入变量的线性函数。通过对设计矩阵的列应用任意变换，我们可以涵盖许多不同的场景。

例如，一个涉及两个变量的多项式模型：

$$g(v_1, v_2) = \beta_0 + \beta_1 v_1 + \beta_2 v_1^2 + \beta_3 v_1 v_2 + \beta_4 v_2 + \beta_5 v_2^2,$$

可以通过代入 $x_1 = 1, x_2 = v_1, x_3 = v_1^2, x_4 = v_1 v_2, x_5 = v_2, x_6 = v_2^2$，然后拟合一个涉及六个变量的线性模型来得到：

$$f(x_1, x_2, \dots, x_6) = c_1 x_1 + c_2 x_2 + \dots + c_6 x_6.$$

设计矩阵就像橡皮泥一样，它几乎可以处理任何情况。如果我们有一个线性模型，但针对的是变换后的数据，算法并不在意。这就是底层数学的美妙之处；另见 [11]。

一个有创意的建模者也可以通过替换 $y = \log u, x = v$ 和 $b = \log c$，将模型如 $u = ce^{av}$ 转化为 $y = ax + b$。基于第 5.2 节列出的对数和指数函数的性质，有无数种可能性。我们称它们为*可线性化模型*。

例如，让我们将不同国家的出生时预期寿命建模为其人均 GDP（PPP）的函数。

我们将考虑四种不同的模型：

1.  $y = c_1 + c_2 x$（线性），
2.  $y = c_1 + c_2 x + c_3 x^2$（二次），
3.  $y = c_1 + c_2 x + c_3 x^2 + c_4 x^3$（三次），
4.  $y = c_1 + c_2 \log x$（对数）。

以下是创建模型矩阵的辅助函数：

```python
def make_model_matrix1(x):
    return x.reshape(-1, 1)**[0, 1]

def make_model_matrix2(x):
    return x.reshape(-1, 1)**[0, 1, 2]

def make_model_matrix3(x):
    return x.reshape(-1, 1)**[0, 1, 2, 3]

def make_model_matrix4(x):
    return (np.log(x)).reshape(-1, 1)**[0, 1]

make_model_matrix1.__name__ = "linear model"
make_model_matrix2.__name__ = "quadratic model"
make_model_matrix3.__name__ = "cubic model"
make_model_matrix4.__name__ = "logarithmic model"

model_matrix_makers = [
    make_model_matrix1,
    make_model_matrix2,
    make_model_matrix3,
    make_model_matrix4
]
x_original = world[:, 0]
Xs_train = [ make_model_matrix(x_original)
    for make_model_matrix in model_matrix_makers ]
```

拟合模型：

```python
y_train = world[:, 1]
cs = [ scipy.linalg.lstsq(X_train, y_train)[0]
    for X_train in Xs_train ]
```

它们的决定系数等于：

```python
for i in range(len(Xs_train)):
    R2 = 1 - np.var(y_train - cs[i] @ Xs_train[i].T)/np.var(y_train)
    print(f"{model_matrix_makers[i].__name__:20} R2={R2:.3f}")
## linear model          R2=0.431
## quadratic model       R2=0.567
## cubic model           R2=0.607
## logarithmic model     R2=0.651
```

因此，对数模型是最佳的（在我们考虑的模型中）。这四种模型如图 9.11 所示。

```python
plt.plot(x_original, y_train, "o", alpha=0.1)
_x = np.linspace(x_original.min(), x_original.max(), 101).reshape(-1, 1)
for i in range(len(model_matrix_makers)):
    _y = cs[i] @ model_matrix_makers[i](_x).T
    plt.plot(_x, _y, label=model_matrix_makers[i].__name__)
plt.legend()
plt.xlabel("per capita GDP PPP")
plt.ylabel("life expectancy (years)")
plt.show()
```

**练习 9.11** *为每个模型绘制残差的箱线图和直方图，以及残差与拟合值的散点图。*

### 9.2.7 描述性与预测能力 (**)

我们使用几个不同的函数*近似*了预期寿命与 GDP 的关系。然而，我们看到，从语义上讲，前面的二次和三次模型可能没有太大意义。当然，就*训练集*中的单个点而言，它们确实比线性模型更贴合数据。毕竟，它们的均方误差更小（再次强调：在这些给定的点上）。观察它们的行为方式，不需要经济学/社会政策的大学学位就能得出结论：它们不是对现实行为（平均而言）的最佳*描述*。

> **重要提示** 自然地，模型对观测数据的拟合优度往往会随着模型复杂度的增加而提高。奥卡姆剃刀原则（由奥卡姆的威廉等人提出）建议，如果某种现象可以用多种不同的方式解释，那么应该选择最简单的解释（*不要无故增加实体* [此处：引入自变量]）。

特别是，模型中的自变量越多，$R^2$ 系数就越大。我们可以通过考虑*调整后的 $R^2$* 来尝试修正这一现象：

$$\bar{R}^2(\mathbf{y}, \hat{\mathbf{y}}) = 1 - (1 - R^2(\mathbf{y}, \hat{\mathbf{y}})) \frac{n - 1}{n - m - 1},$$

它在某种程度上惩罚了更复杂的模型。

> **注意** ($^{**}$) 根据模型参数数量 $m$ 调整的模型质量度量，在自动变量选择中也很有用。例如，赤池信息准则是一个流行的度量，其定义为：

$$\text{AIC} = 2m + n \log(\text{SSR}) - n \log n.$$

此外，贝叶斯信息准则定义为：

$$\text{BIC} = m \log n + n \log(\text{SSR}) - n \log n.$$

不幸的是，它们都依赖于 y 的尺度。

我们还应该关注量化模型的*预测能力*，即它对当前没有（或假装没有）但未来可能遇到的数据点的泛化能力如何。由于我们只在几个不同的点上观察到建模的现实，问题在于模型在填充它所连接的点之间的空白时表现如何。

特别是，当*外推*数据时，即在其通常范围之外进行预测时，我们必须小心。例如，线性模型预测一个假想国家的人均 GDP 为 $500,000 时的预期寿命为：

```python
cs[0] @ model_matrix_makers[0](np.array([500000])).T
## array([164.3593753])
```

而二次模型给出：

```python
cs[1] @ model_matrix_makers[1](np.array([500000])).T
## array([-364.10630779])
```

毫无意义。

**示例 9.12** 考虑一个理论说明，其中某个现实的真实模型是 $y = 5 + 3x^3$。

```python
def true_model(x):
    return 5 + 3*(x**3)
```

然而，由于某种原因，我们只能从这个模型中收集到一个小样本（$n = 25$）。更糟糕的是，它受到一些测量误差的影响：

```python
np.random.seed(42)
x = np.random.rand(25)                    # random xs on [0, 1]
y = true_model(x) + 0.2*np.random.randn(len(x))  # true_model(x) + noise
```

对 $y = c_1 + c_2x^3$ 进行最小二乘拟合得到：

```python
X03 = x.reshape(-1, 1)**[0, 3]
c03 = scipy.linalg.lstsq(X03, y)[0]
ssr03 = np.sum((y-c03 @ X03.T)**2)
np.round(c03, 2)
## array([5.01, 3.13])
```

这与真实系数 5 和 3 相差不远，但仍然有些$^{12}$距离。

我们也可以拟合一个更灵活的三次多项式，$y = c_1 + c_2x + c_3x^2 + c_4x^3$：

$^{12}$ 对于大的 $n$，我们期望能精确地确定真实系数。在我们的场景中（独立、正态分布的误差，期望为 0），最小二乘法是模型参数的最大似然估计量。因此，它是相合的。

### 9.2.8 使用 scikit-learn 拟合回归模型 (*)

scikit-learn<sup>13</sup> (sklearn; [73]) 是一个基于 numpy、scipy 和 matplotlib 构建的大型 Python 包。它具有一致的 API，并实现或提供了许多回归、分类、聚类和降维算法（以及其他算法）的封装。

> **重要提示** scikit-learn 非常方便。然而，它允许我们在不理解其背后数学原理的情况下拟合模型。这是危险的：这就像在没有必要技能的同时，还蒙着眼睛驾驶跑车。高年级学生和从业者会欣赏它，但如果初学者使用，则需要谨慎处理。我们不应将某物的易用性与其安全性混为一谈。请记住，如果我们被给予一个无法提供其定义/数学属性/无法使用伪代码解释其理想化版本的程序，我们应避免使用它（参见规则#7）。

<sup>13</sup> https://scikit-learn.org/stable/index.html

因此，我们只展示 **scikit-learn** API 的快速演示。我们将再次通过拟合一个多元线性回归模型来实现，该模型将体重作为臂围和臀围的函数：

```
X_train = body[:, [4, 5]]
y_train = body[:, 0]
```

在 **scikit-learn** 中，一旦我们构建了一个代表待拟合模型的对象，**fit** 方法就会确定最优参数。

```
import sklearn.linear_model
lm = sklearn.linear_model.LinearRegression(fit_intercept=True)
lm.fit(X_train, y_train)
lm.intercept_, lm.coef_
## (-63.38342541094772, array([1.30457807, 0.8986582 ]))
```

我们当然得到了与 **scipy.linalg.lstsq** 相同的解。
计算预测值可以通过 **predict** 方法完成。例如，我们可以计算决定系数：

```
y_pred = lm.predict(X_train)
import sklearn.metrics
sklearn.metrics.r2_score(y_train, y_pred)
## 0.9243996585518783
```

这个函数很方便，但我们真的能回忆起该分数的公式及其真正衡量的是什么吗？

### 9.2.9 病态模型矩阵 (**)

我们的回归分析方法依赖于求解一个优化问题（最小二乘法）。然而，有时算法返回的“最优”解可能与*真正的*最小值毫无关系。尽管我们有理论结果表明解是唯一的¹⁴（目标函数是凸的）。问题源于我们使用计算机的有限精度浮点运算；参见第 5.5.6 节。

让我们将一个 4 次多项式拟合到预期寿命与人均 GDP 的数据集上。

```
x_original = world[:, 0]
X_train = (x_original.reshape(-1, 1))**[0, 1, 2, 3, 4]
y_train = world[:, 1]
cs = dict()
```

我们将估计的模型系数存储在一个字典中，因为接下来会有很多方法。首先是 **scipy**：

> ¹⁴ 在统计学习中，有些方法可能存在多个局部最小值——这更加困难；参见第 12.4.4 节。

X0123 = x.reshape(-1, 1)**[0, 1, 2, 3]
c0123 = scipy.linalg.lstsq(X0123, y)[0]
ssr0123 = np.sum((y-c0123 @ X0123.T)**2)
np.round(c0123, 2)
## array([4.89, 0.32, 0.57, 2.23])
```

就 SSR 而言，这个更复杂的模型当然能更准确地解释训练数据：

```
ssr03, ssr0123
## (1.061211115402956, 0.9619488226837543)
```

然而，它离真相更远（尽管在仅基于给定的 *x* 和 *y* 执行拟合任务时，真相是未知的）。因此，我们可以说第一个模型在未观测数据上的泛化能力更好；参见图 9.12 的说明。

```
_x = np.linspace(0, 1, 101)
plt.plot(x, y, "o")
plt.plot(_x, true_model(_x), "--", label="true model")
plt.plot(_x, c0123 @ (_x.reshape(-1, 1)**[0, 1, 2, 3]).T,
    label="fitted model y=x**[0, 1, 2, 3]")
plt.plot(_x, c03 @ (_x.reshape(-1, 1)**[0, 3]).T,
    label="fitted model y=x**[0, 3]")
plt.legend()
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_217_0.png)

图 9.12. 真实（理论）模型与一些猜测估计（基于噪声数据拟合）的对比。更多的自由度并不总是更好。

**示例 9.13** (**) 我们通过与参考值的平均偏差来定义残差平方和（及其函数，均方根误差）。然而，它们本身也受误差影响。尽管它们是我们对真相的最佳近似，但也应持一定程度的怀疑态度。

在前面的例子中，给定在定义域 $D$ 上定义的真实（参考）模型 $f$（在我们的例子中，$f(x) = 5 + 3x^3$ 且 $D = [0, 1]$）和一个经验拟合的模型 $\hat{f}$，我们可以计算在整个 $D$ 上的积分平方误差的平方根：

$$\text{RMSE}(f, \hat{f}) = \sqrt{\int_D (f(x) - \hat{f}(x))^2 \, dx}.$$

对于多项式和其他简单函数，RMSE 可以解析计算。更一般地，我们可以通过在足够多的点上采样上述积分并应用梯形法则（例如，[75]）来数值近似它。由于这可能是一个有教育意义的编程练习，让我们考虑一系列不同次数的多项式模型。

```
cs, rmse_train, rmse_test = [], [], []  # 结果容器
ps = np.arange(1, 10)  # 多项式次数
for p in ps:  # 对于每个多项式次数：
    c = scipy.linalg.lstsq(x.reshape(-1, 1)**np.arange(p+1), y)[0]  # 拟合
    cs.append(c)

    y_pred = c @ (x.reshape(-1, 1)**np.arange(p+1)).T  # 预测
    rmse_train.append(np.sqrt(np.mean((y-y_pred)**2)))  # RMSE

    _x = np.linspace(0, 1, 101)  # 许多 _x 值
    _y = c @ (_x.reshape(-1, 1)**np.arange(p+1)).T  # f(_x)
    _r = (true_model(_x) - _y)**2  # 残差
    rmse_test.append(np.sqrt(0.5*np.sum(
        np.diff(_x)*(_r[1:]+_r[:-1]))  # 用于积分的梯形法则
    ))

plt.plot(ps, rmse_train, label="RMSE (training set)")
plt.plot(ps, rmse_test, label="RMSE (theoretical)")
plt.legend()
plt.yscale("log")
plt.xlabel("model complexity (polynomial degree)")
plt.show()
```

图 9.13 表明，模型在未见数据上做出正确泛化的能力随着复杂度的增加而提高，至少在最初是这样。然而，之后它会变差。这是一种相当典型的行为。事实上，在训练集上 RMSE 最小的模型，会对输入样本过拟合，参见图 9.14。

```
plt.plot(x, y, "o")
plt.plot(_x, true_model(_x), "--", label="true model")
for i in [0, 1, 8]:
    plt.plot(_x, cs[i] @ (_x.reshape(-1, 1)**np.arange(ps[i]+1)).T,
             label=f"fitted degree-{ps[i]} polynomial")
```

![](img/b42e1a7cd7379b89aa232eff22c40592_219_0.png)

图 9.13. 训练数据上的小 RMSE 并不一定意味着良好的泛化能力。

```
plt.legend()
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_219_1.png)

图 9.14. 对训练数据的欠拟合与过拟合。

**重要提示** 当评估模型在未见数据上的预测能力时，我们不应仅仅检查其在训练样本点上的行为。由于*真相*通常未知（如果已知，我们就不需要任何猜测），在拥有相当规模数据集的情况下，一个常见的方法是将其（随机地；参见第 10.5.4 节）分为两部分：

- 训练样本（例如，60%）——用于拟合模型，
- 测试样本（剩余的 40%）——用于评估其质量（例如，通过 RMSE）。

这可以*模拟*稍后有新数据到达的环境，更多细节请参见第 12.3.3 节。

此外，如果需要模型选择，我们可以应用训练/验证/测试集划分（例如，60/20/20%；参见第 12.3.4 节）。这里，在训练集上构建许多模型，验证集用于计算指标并选择最佳模型，然后测试集给出最终模型的评估，以确保其有用性/无用性（因为我们不希望它对测试集过拟合）。

总的来说，绝不能盲目信任模型。必须始终运用常识。我们使用复杂的程序在难以获得的数据集上拟合了某个东西，这一事实并不能证明其使用的合理性。平庸的模型必须被丢弃，无论我们在开发它们时投入了多少时间/资源，我们都应该继续前进。太多糟糕的模型投入生产，使我们的日常生活更加艰难。我们需要结束这种疯狂。

res = scipy.linalg.lstsq(X_train, y_train)
cs["scipy_X"] = res[0]
cs["scipy_X"]
## array([ 2.33103950e-16,  6.42872371e-12,  1.34162021e-07,
##        -2.33980973e-12,  1.03490968e-17])

如果我们现在绘制拟合的多项式（见图9.15），会发现拟合效果差得令人难以置信。**scipy.linalg.lstsq** 返回的结果现在完全不是最优的。所有系数都近似等于0。

事实证明，拟合问题是极其*病态*的（而且这不是算法的错）：GDP的取值范围从非常小到非常大。此外，将它们取四次方会产生范围更大的数字。寻找最小二乘解涉及某种形式的矩阵求逆（不一定是直接的），而我们的模型矩阵可能接近奇异（不可逆）。

作为模型矩阵病态程度的度量，我们通常使用*条件数*，记为 $\kappa(\mathbf{X}^T)$。它是 $\mathbf{X}^T$ 的最大*奇异值*<sup>15</sup>与最小奇异值的比值，这些奇异值由 **scipy.linalg.lstsq** 方法本身返回：

```
s = res[3]  # X_train.T 的奇异值
s
## array([5.63097211e+20, 7.90771769e+14, 4.48366565e+09, 6.77575417e+04,
##        5.76116462e+00])
```

注意它们已经按非递增顺序排序。条件数 $\kappa(\mathbf{X}^T)$ 等于：

```
s[0] / s[-1]  # 条件数（最大奇异值/最小奇异值）
## 9.774017021683106e+19
```

根据经验法则，如果条件数是 $10^k$，那么在执行底层计算时，我们会损失 $k$ 位数字的精度。由于上述数字异常大，我们目前面临的是一个非常病态的问题。如果 $\mathbf{X}$ 或 $\mathbf{y}$ 中的值即使有微小的扰动，我们也可以预期计算出的回归系数会发生显著变化。

> **注意** (**) 最小二乘回归问题可以通过模型矩阵的奇异值分解来解决，参见第9.3.4节。令 $\mathbf{USQ}$ 是 $\mathbf{X}^T$ 的SVD。那么 $\mathbf{c} = \mathbf{US}^{-1}\mathbf{Qy}$，其中 $\mathbf{S}^{-1} = \text{diag}(1/s_{1,1}, \dots, 1/s_{m,m})$。由于 $s_{1,1} \ge \dots \ge s_{m,m}$ 给出了 $\mathbf{X}^T$ 的奇异值，上述条件数可以简单地计算为 $s_{1,1}/s_{m,m}$。

<sup>15</sup> (**) 它们本身是 $\mathbf{X}^T\mathbf{X}$ 的特征值的平方根。等价地，$\kappa(\mathbf{X}^T) = \|(\mathbf{X}^T)^{-1}\|\|\mathbf{X}^T\|$ 是关于谱范数的。说真的，我们确实需要很好地掌握线性代数才能成为成功的数据科学家。

让我们验证一下 **scikit-learn** 使用的方法。由于它单独拟合截距，我们预计它的表现会稍好一些；不过，它只是 **scipy.linalg.lstsq** 的一个包装器，只是API不同。

```
import sklearn.linear_model
lm = sklearn.linear_model.LinearRegression(fit_intercept=True)
lm.fit(X_train[:, 1:], y_train)
cs["sklearn"] = np.r_[lm.intercept_, lm.coef_]
cs["sklearn"]
## array([ 6.92257708e+01,  5.05752755e-13,  1.38835643e-08,
##        -2.18869346e-13,  9.09347772e-19])
```

这是底层模型矩阵的条件数：

```
lm.singular_[0] / lm.singular_[-1]
## 1.402603229842854e+16
```

条件数同样巨大。尽管如此，**scikit-learn** 并没有警告我们情况是这样的（此处插入皱眉表情符号）。如果我们信任它返回的解，我们最终会得出建立在沙子上的数据分析结论。正如我们在第9.2.8节所说，该包的设计者假设用户知道自己在做什么。这没问题，我们都是成年人，尽管我们中的一些人仍在学习。

总的来说，如果模型矩阵接近奇异，其逆矩阵的计算容易产生巨大的数值误差。解决这个问题的一种方法是移除高度相关的变量（多重共线性问题）。有趣的是，标准化*有时*可以使拟合在数值上更稳定。

令 **Z** 是模型矩阵 **X** 的标准化版本，不包括截距部分（全1列），即 $\mathbf{z}_{\cdot j} = (\mathbf{x}_{\cdot j} - \bar{x}_j)/s_j$，其中 $\bar{x}_j$ 和 $s_j$ 表示 **X** 中第 $j$ 列的算术平均值和标准差。如果 $(d_1, \dots, d_{m-1})$ 是 **Z** 的最小二乘解，那么底层原始回归问题的最小二乘解是：

$$\mathbf{c} = \left( \bar{y} - \sum_{j=1}^{m-1} \frac{d_j}{s_j} \bar{x}_j, \frac{d_1}{s_1}, \frac{d_2}{s_2}, \dots, \frac{d_{m-1}}{s_{m-1}} \right),$$

其中第一项对应于截距。

让我们用 **scipy.linalg.lstsq** 测试这种方法：

```
means = np.mean(X_train[:, 1:], axis=0)
stds = np.std(X_train[:, 1:], axis=0)
Z_train = (X_train[:, 1:]-means)/stds
resZ = scipy.linalg.lstsq(Z_train, y_train)
c_scipyZ = resZ[0]/stds
cs["scipy_Z"] = np.r_[np.mean(y_train) - (c_scipyZ @ means.T), c_scipyZ]
```

```
cs["scipy_Z"]
## array([ 6.35946784e+01,  1.04541932e-03, -2.41992445e-08,
##        2.39133533e-13, -8.13307828e-19])
```

条件数是：

```
s = resZ[3]
s[0] / s[-1]
## 139.42792257372344
```

它仍然远非完美（我们更希望一个接近1的值），但与之前相比已经有了显著的改善。

图9.15描绘了三个拟合模型，每个都声称是原始回归问题的*唯一*解。请注意，幸运的是，我们知道在我们的案例中，对数模型比多项式模型更好。

```
plt.plot(x_original, y_train, "o", alpha=0.1)
_x = np.linspace(x_original.min(), x_original.max(), 101).reshape(-1, 1)
_X = _x**[0, 1, 2, 3, 4]
for lab, c in cs.items():
    ssr = np.sum((y_train - c @ X_train.T)**2)
    plt.plot(_x, c @ _X.T, label=f"{lab:10} SSR={ssr:.2f}")
plt.legend()
plt.ylim(20, 120)
plt.xlabel("per capita GDP PPP")
plt.ylabel("life expectancy (years)")
plt.show()
```

> **重要** 始终检查模型矩阵的条件数。

**练习 9.14** *通过最小二乘法检查本章中迄今为止拟合的所有模型的条件数。*

严格来说，如果我们阅读一篇论文，例如在社会科学或医学科学（以及其他领域）中，研究人员拟合了一个回归模型但没有提供模型矩阵的条件数，那么值得怀疑他们得出的结论。

最后一点，我们可能会想知道为什么最小二乘求解器不自动进行标准化。与大多数数值方法一样，没有一种万能的解决方案：例如，当存在方差极小的列或数据中存在异常值时。这就是为什么我们需要深入研究所有主题：以便能够灵活地应对许多不同的场景。

![](img/b42e1a7cd7379b89aa232eff22c40592_225_0.png)

图9.15. 病态的模型矩阵可能导致非常错误的模型。

## 9.3 寻找有趣的变量组合 (*)

### 9.3.1 点积、角度、共线性和正交性 (*)

让我们注意点积（第8.3节）有一个很好的几何解释：

$$\boldsymbol{x} \cdot \boldsymbol{y} = \|\boldsymbol{x}\| \|\boldsymbol{y}\| \cos \alpha,$$

其中 $\alpha$ 是两个给定向量 $\boldsymbol{x}, \boldsymbol{y} \in \mathbb{R}^n$ 之间的夹角。用通俗的话说，它是两个向量的大小与它们之间夹角的余弦的乘积。

我们可以通过计算*归一化*向量的点积来得到余弦部分，即它们的大小等于1：

$$\cos \alpha = \frac{\boldsymbol{x}}{\|\boldsymbol{x}\|} \cdot \frac{\boldsymbol{y}}{\|\boldsymbol{y}\|}.$$

例如，考虑 $\mathbb{R}^2$ 中的两个向量，$\boldsymbol{u} = (1/2, 0)$ 和 $\boldsymbol{v} = (\sqrt{2}/2, \sqrt{2}/2)$，它们在图9.16中描绘。

```
u = np.array([0.5, 0])
v = np.array([np.sqrt(2)/2, np.sqrt(2)/2])
```

它们的点积等于：np.sum(u*v)
## 0.3535533905932738

它们归一化版本的点积，即它们之间夹角的余弦值为：

```
u_norm = u/np.sqrt(np.sum(u*u))
v_norm = v/np.sqrt(np.sum(v*v))  # BTW: this vector is already normalised
np.sum(u_norm*v_norm)
## 0.7071067811865476
```

夹角本身可以通过反余弦函数（即 arccosine）来确定。

```
np.arccos(np.sum(u_norm*v_norm)) * 180/np.pi
## 45.0
```

请注意，我们将角度从弧度转换为了度数。

![](img/b42e1a7cd7379b89aa232eff22c40592_226_0.png)

图 9.16. 示例向量及其夹角。

> **重要提示** 如果两个向量共线（*同向*，一个是另一个的缩放版本，夹角为 0），则 cos 0 = 1。如果它们指向相反方向（±π = ±180° 夹角），则 cos ±π = −1。对于*正交*（垂直，±π/2 = ±90° 夹角）的向量，我们得到 cos ±π/2 = 0。

> **注意** (**) 一个已经中心化（其分量的均值为 0）的向量 *x* ∈ ℝⁿ 的标准差 *s* 是其模长的缩放版本，即 $s = \|\mathbf{x}\| / \sqrt{n}$。回顾皮尔逊线性相关系数的定义（第 9.1.1 节），我们看到它是两个向量 $\mathbf{x}$ 和 $\mathbf{y}$ 的标准化版本的点积除以其中的元素数量。如果向量是中心化的，我们可以将公式等价地重写为 $r(\mathbf{x}, \mathbf{y}) = \frac{\mathbf{x}}{\|\mathbf{x}\|} \cdot \frac{\mathbf{y}}{\|\mathbf{y}\|}$，因此 $r(\mathbf{x}, \mathbf{y}) = \cos \alpha$。想象高维空间中的向量并不容易，但根据这一观察，我们至少可以推断出 $r$ 的值被限制在 -1 和 1 之间。在此背景下，不存在线性相关对应于向量的正交性。

### 9.3.2 点的几何变换 (*)

对于某些大小为 $m \times m$ 的方阵，矩阵乘法可以被视为对 $\mathbb{R}^m$ 中点的相应几何变换的应用。

设 $\mathbf{X}$ 是一个形状为 $n \times m$ 的矩阵，我们将其视为表示 $m$ 维空间中 $n$ 个点的坐标。例如，如果我们给定一个对角矩阵：

$$\mathbf{S} = \operatorname{diag}(s_1, s_2, \dots, s_m) = \begin{bmatrix} s_1 & 0 & \dots & 0 \\ 0 & s_2 & \dots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \dots & s_m \end{bmatrix},$$

那么 $\mathbf{X}\mathbf{S}$ 表示相对于坐标系各个轴的*缩放*（拉伸），因为：

$$\mathbf{X}\mathbf{S} = \begin{bmatrix} s_1 x_{1,1} & s_2 x_{1,2} & \dots & s_m x_{1,m} \\ s_1 x_{2,1} & s_2 x_{2,2} & \dots & s_m x_{2,m} \\ \vdots & \vdots & \ddots & \vdots \\ s_1 x_{n-1,1} & s_2 x_{n-1,2} & \dots & s_m x_{n-1,m} \\ s_1 x_{n,1} & s_2 x_{n,2} & \dots & s_m x_{n,m} \end{bmatrix}.$$

上述内容可以在 numpy 中表示，而无需引用矩阵乘法。像 `X * np.array([s1, s2, ..., sm]).reshape(1, -1)` 这样的表示法就足够了（逐元素乘法和适当的形状广播）。

此外，设 $\mathbf{Q}$ 是一个*正交归一*$^{16}$ 矩阵，即一个方阵，其列和行都是单位向量（归一化），并且彼此正交：

- 对于所有 $i$，$\|\mathbf{q}_{i,}\| = 1$，
- 对于所有 $i, k$，$\mathbf{q}_{i,} \cdot \mathbf{q}_{k,} = 0$，
- 对于所有 $j$，$\|\mathbf{q}_{,j}\| = 1$，
- 对于所有 $j, k$，$\mathbf{q}_{,j} \cdot \mathbf{q}_{,k} = 0$。

$^{16}$ 正交归一矩阵有时简称为正交矩阵。

在这种情况下，**XQ** 表示旋转和反射的组合。

> **重要提示** 根据定义，矩阵 **Q** 是*正交归一*的，当且仅当 **Q**^T**Q** = **QQ**^T = **I**。这是由于归一化正交向量的点积的 cos ±π/2 = 0 解释。

特别是，表示在 ℝ² 中绕原点 (0, 0) 逆时针旋转角度 α 的矩阵：

**R**(α) = [ cos α   sin α ; -sin α   cos α ],

是正交归一的（可以使用基本三角恒等式轻松验证）。此外：

[ 1   0 ; 0  -1 ] 和 [ -1   0 ; 0   1 ],

分别表示两个反射，一个关于 x 轴，另一个关于 y 轴。两者也都是正交归一矩阵。

考虑 ℝ² 中的一个数据集 **X'**：

```
np.random.seed(12345)
Xp = np.random.randn(10000, 2) * 0.25
```

及其缩放、旋转和平移（移动）后的版本：

**X** = **X'** [ 2   0 ; 0   0.5 ] [ cos π/6   sin π/6 ; -sin π/6   cos π/6 ] + [ 3   2 ].

```
t = np.array([3, 2])
S = np.diag([2, 0.5])
S
## array([[2. , 0. ],
##        [0. , 0.5]])
alpha = np.pi/6
Q = np.array([
    [ np.cos(alpha), np.sin(alpha)],
    [-np.sin(alpha), np.cos(alpha)]
])
Q
## array([[ 0.8660254,  0.5      ],
##        [-0.5      ,  0.8660254]])
X = Xp @ S @ Q + t
```

我们可以将 **X** = **X'SQ** + **t** 视为 **X'** 在新坐标系（基）中的一个版本，参见

![](img/b42e1a7cd7379b89aa232eff22c40592_229_0.png)

图 9.17. 一个数据集及其缩放、旋转和平移后的版本。

图 9.17. 变换后矩阵中的每一列都是原始矩阵列的平移线性组合：

$$\mathbf{x}_{\cdot j} = t_j + \sum_{k=1}^{m} (s_{k,k} q_{k,j}) \mathbf{x}'_{\cdot k}.$$

在数据集的预处理步骤中，计算这种列的线性组合并不罕见，特别是当它们处于相同尺度或无单位时。事实上，标准化本身就是一种缩放和平移的形式。

**练习 9.15** *假设我们有一个包含两列的数据集，分别表示客户篮子中的苹果数量和橙子数量。应该应用什么样的正交归一和缩放变换，才能得到一个给出水果总数和苹果剩余量（例如，将一行 (4, 7) 转换为 (11, −3)）的矩阵？*

### 9.3.3 矩阵逆 ($^*$)

方阵 $\mathbf{A}$ 的*逆*（如果存在）记为 $\mathbf{A}^{-1}$。它是满足以下恒等式的矩阵：

$$\mathbf{A}^{-1}\mathbf{A} = \mathbf{A}\mathbf{A}^{-1} = \mathbf{I}.$$

注意到单位矩阵 $\mathbf{I}$ 是矩阵乘法的单位元，因此上述等式类似于标量的逆：类似于 $3 \cdot 3^{-1} = 3 \cdot \frac{1}{3} = \frac{1}{3} \cdot 3 = 1$。

> **重要提示** 对于任何形状合适的可逆矩阵，可以证明以下值得注意的性质成立：

- $(\mathbf{A}^{-1})^T = (\mathbf{A}^T)^{-1}$，
- $(\mathbf{AB})^{-1} = \mathbf{B}^{-1}\mathbf{A}^{-1}$，
- 矩阵等式 $\mathbf{A} = \mathbf{BC}$ 成立当且仅当 $\mathbf{AC}^{-1} = \mathbf{BCC}^{-1} = \mathbf{B}$；这也等价于 $\mathbf{B}^{-1}\mathbf{A} = \mathbf{B}^{-1}\mathbf{BC} = \mathbf{C}$。

矩阵逆可用于识别几何变换的逆。已知 $\mathbf{X} = \mathbf{X}'\mathbf{SQ} + \mathbf{t}$，我们可以通过应用以下公式重建原始矩阵：

$$\mathbf{X}' = (\mathbf{X} - \mathbf{t})(\mathbf{SQ})^{-1} = (\mathbf{X} - \mathbf{t})\mathbf{Q}^{-1}\mathbf{S}^{-1}.$$

值得了解的是，如果 $\mathbf{S} = \text{diag}(s_1, s_2, \dots, s_m)$ 是一个对角矩阵，那么它的逆是 $\mathbf{S}^{-1} = \text{diag}(1/s_1, 1/s_2, \dots, 1/s_m)$，我们可以将其表示为 $(1/\mathbf{S})$。此外，正交归一矩阵 $\mathbf{Q}$ 的逆总是等于其转置，$\mathbf{Q}^{-1} = \mathbf{Q}^T$。幸运的是，在这门入门课程中，我们不会求其他矩阵的逆。

因此：

$$\mathbf{X}' = (\mathbf{X} - \mathbf{t})\mathbf{Q}^T(1/\mathbf{S}).$$

让我们通过数值验证这一点（测试等式在某些固有舍入误差范围内成立）：

```
np.allclose(Xp, (X-t) @ Q.T @ np.diag(1/np.diag(S)))
## True
```

### 9.3.4 奇异值分解 (*)

事实证明，给定任何实数 $n \times m$ 矩阵 $\mathbf{X}$，其中 $n \geq m$，我们可以找到一个有趣的缩放和正交归一变换，当应用于列已经归一化的数据集时，恰好得到 $\mathbf{X}$。

即，奇异值分解（SVD，所谓的紧凑形式）是一种分解：

$$\mathbf{X} = \mathbf{USQ},$$

其中：

- $\mathbf{U}$ 是一个 $n \times m$ 的半正交归一矩阵（其列是正交归一向量；满足 $\mathbf{U}^T\mathbf{U} = \mathbf{I}$），
- $\mathbf{S}$ 是一个 $m \times m$ 的对角矩阵，满足 $s_{1,1} \geq s_{2,2} \geq \dots \geq s_{m,m} \geq 0$，
- $\mathbf{Q}$ 是一个 $m \times m$ 的正交归一矩阵。

**重要提示** 在数据分析中，我们通常对已经中心化（即列均值均为0）的矩阵应用SVD。

例如：

```python
import scipy.linalg
n = X.shape[0]
X_centred = X - np.mean(X, axis=0)
U, s, Q = scipy.linalg.svd(X_centred, full_matrices=False)
```

现在：

```python
U[:6, :]  # 预览前几行
## array([[-0.00195072,  0.00474569],
##        [-0.00510625, -0.00563582],
##        [ 0.01986719,  0.01419324],
##        [ 0.00104386,  0.00281853],
##        [ 0.00783406,  0.01255288],
##        [ 0.01025205, -0.0128136 ]])
```

**U** 中所有列的范数都等于1（因此标准差为1/√n）。因此，它们处于相同的尺度上：

```python
np.std(U, axis=0), 1/np.sqrt(n)  # 比较
## (array([0.01, 0.01]), 0.01)
```

更重要的是，它们是正交的：它们的点积都等于0。结合我们之前关于皮尔逊线性相关系数及其与归一化向量点积关系的讨论，这意味着 **U** 中的列是线性不相关的。在某种意义上，它们构成了*独立*的维度。

现在，**S** = diag(s₁,...,sₘ)，其对角线上的元素为：

```python
s
## array([49.72180455, 12.5126241 ])
```

**S** 主对角线上的元素用于缩放 **U** 中对应的列。它们按递减排列的事实意味着 **US** 的第一列具有最大的标准差，第二列具有第二大的变异性，依此类推。

```python
S = np.diag(s)
US = U @ S
np.std(US, axis=0)  # 等于 s/np.sqrt(n)
## array([0.49721805, 0.12512624])
```

将 **US** 乘以 **Q** 只是旋转和/或反射数据集。这将 **US** 带到一个新的坐标系中，在该坐标系中，根据构造，投影到 **Q** 第一行（即 **q**₁）所确定方向上的数据集具有最大的方差，投影到 **q**₂ 上具有第二大的方差，依此类推。

```python
Q
## array([[ 0.86781968,  0.49687926],
##        [-0.49687926,  0.86781968]])
```

这就是为什么我们将 **Q** 中的行称为*主方向*（或*主成分*）。它们的缩放版本（与沿它们的标准差成比例）如图9.18所示。请注意，我们或多或少地重现了从 **X**' 构造 **X** 所需的步骤（根据我们生成 **X**' 的方式，我们期望它具有线性不相关的列；然而，**X**' 和 **U** 具有不同的列方差）。

```python
plt.plot(X_centred[:, 0], X_centred[:, 1], "o", alpha=0.1)
plt.arrow(
    0, 0, Q[0, 0]*s[0]/np.sqrt(n), Q[0, 1]*s[0]/np.sqrt(n), width=0.02,
    facecolor="red", edgecolor="white", length_includes_head=True, zorder=2)
plt.arrow(
    0, 0, Q[1, 0]*s[1]/np.sqrt(n), Q[1, 1]*s[1]/np.sqrt(n), width=0.02,
    facecolor="red", edgecolor="white", length_includes_head=True, zorder=2)
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_232_0.png)

图9.18. 示例数据集的主方向（缩放后与沿它们的标准差成比例）。

### 9.3.5 使用SVD进行降维 (*)

考虑一个三维数据集示例：

```python
chainlink = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/clustering/fcps_chainlink.csv")
```

第7.4节提到，绘图总是在二维表面上进行（无论是计算机屏幕还是书页）。我们一次只能从一个*角度*观察数据集。

具体来说，散点图矩阵仅从笛卡尔坐标系（标准基）轴的角度描绘数据集；参见图9.19（我们使用了在第7.4.3节中定义的函数）。

```python
pairplot(chainlink, ["axis1", "axis2", "axis3"])  # 我们的函数
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_233_0.png)

这些视角绝不一定能揭示数据集的真实几何结构。

然而，我们知道我们可以旋转虚拟摄像机并找到一些更*有趣*的角度。事实证明，我们的数据集代表两个不相交的环，希望在图9.20中可见。

```python
fig = plt.figure()
ax = fig.add_subplot(1, 3, 1, projection="3d", facecolor="#ffffff00")
ax.scatter(chainlink[:, 0], chainlink[:, 1], chainlink[:, 2])
ax.view_init(elev=45, azim=45, vertical_axis="z")
ax = fig.add_subplot(1, 3, 2, projection="3d", facecolor="#ffffff00")
ax.scatter(chainlink[:, 0], chainlink[:, 1], chainlink[:, 2])
ax.view_init(elev=37, azim=0, vertical_axis="z")
ax = fig.add_subplot(1, 3, 3, projection="3d", facecolor="#ffffff00")
ax.scatter(chainlink[:, 0], chainlink[:, 1], chainlink[:, 2])
ax.view_init(elev=10, azim=150, vertical_axis="z")
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_234_0.png)

图9.20. 同一数据集的不同视图。

事实证明，我们可以使用SVD找到一个值得注意的视角。具体来说，我们可以对中心化数据集（我们记为 **X**）进行分解：

**X** = **USQ**。

```python
import scipy.linalg
X_centered = chainlink-np.mean(chainlink, axis=0)
U, s, Q = scipy.linalg.svd(X_centered, full_matrices=False)
```

然后，考虑其旋转/反射版本：

**P** = **XQ**⁻¹ = **US**。

我们知道它的第一列具有最高的方差，第二列具有第二高的变异性，依此类推。从那个*信息最丰富*的角度观察该数据集可能确实值得。

图9.21给出了 $\mathbf{p}_{\cdot,1}$ 和 $\mathbf{p}_{\cdot,2}$ 的散点图。也许它没有揭示数据集的真实几何结构（没有单一的二维投影能做到这一点），但至少它比最初的（来自配对图的）要好。

```python
P2 = U[:, :2] @ np.diag(s[:2])  # 与 (U@np.diag(s))[:, :2] 相同
plt.plot(P2[:, 0], P2[:, 1], "o")
plt.axis("equal")
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_235_0.png)

图9.21. 从两个主轴观察的视图。

我们刚才所做的是一种*降维*。我们找到了一个视角（以正交矩阵的形式，是旋转和反射的混合）来观察 $\mathbf{X}$，使得其在笛卡尔坐标系前两个轴上的正交投影是信息最丰富的$^{17}$（就沿这些轴具有最高方差而言）。

### 9.3.6 主成分分析 (*)

*主成分分析*（PCA）是我们对投影到最高变异性维度上发生的情况进行头脑风暴的整个过程的一个花哨名称。它不仅可以用于数据可视化和去重，还可以用于

> $^{17}$ (*) Eckart-Young-Mirsky定理指出，$\mathbf{U}_{\cdot, :k}\mathbf{S}_{:k, :k}\mathbf{Q}_{:k, \cdot}$（其中“: $k$”表示“前 $k$ 行或列”）是 $\mathbf{X}$ 在Frobenius范数和谱范数下的最佳秩 $k$ 近似。

特征工程（因为它创建了现有列的线性组合的新列）。

考虑一些选定的国家2016年可持续社会指数<sup>18</sup>：

```python
ssi = pd.read_csv("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/ssi_2016_indicators.csv",
    comment="#")  # 关于数据框的更多信息将在下一章介绍
X = np.array(ssi.iloc[:, [3, 5, 13, 15, 19] ])  # 选择列，制作矩阵
n = X.shape[0]
X[:6, :]  # 预览
## array([[ 9.32      ,  8.13333333,  8.386     ,  8.5757    ,  5.46249573],
##        [ 8.74      ,  7.71666667,  7.346     ,  6.8426    ,  6.2929302 ],
##        [ 5.11      ,  4.31666667,  8.788     ,  9.2035    ,  3.91062849],
##        [ 9.61      ,  7.93333333,  5.97      ,  5.5232    ,  7.75361284],
##        [ 8.95      ,  7.81666667,  8.032     ,  8.2639    ,  4.42350654],
##        [10.        ,  8.65      ,  1.        ,  1.        ,  9.66401848]])
```

每个指数的范围是0到10。按此顺序，它们是：

- 1. 安全卫生设施，
- 2. 健康生活，
- 3. 能源使用，
- 4. 温室气体，
- 5. 国内生产总值。

上面我们显示了对应于六个国家的数据：

```python
countries = list(ssi.iloc[:, 0])  # 从数据框中选择第1列
countries[:6]  # 预览
## ['Albania', 'Algeria', 'Angola', 'Argentina', 'Armenia', 'Australia']
```

这是一个五维数据集。我们无法轻松地可视化它。观察配对图没有揭示太多信息，这留作练习。因此，让我们对这个数据集的标准化版本 **Z** 进行SVD分解（回想一下，至少需要中心化）。

```python
Z = (X - np.mean(X, axis=0))/np.std(X, axis=0)
U, s, Q = scipy.linalg.svd(Z, full_matrices=False)
```

投影到连续主成分（**US** 中的列）上的数据的标准差为：

```python
s/np.sqrt(n)
## array([2.02953531, 0.7529221 , 0.3943008 , 0.31897889, 0.23848286])
```

通常，我们会检查连续主成分所解释的累积方差比例，这是衡量其重要性的归一化指标。我们可以通过调用以下代码来计算：

```python
np.cumsum(s**2)/np.sum(s**2)
## array([0.82380272, 0.93718105, 0.96827568, 0.98862519, 1.        ])
```

由于前两个成分在某种意义上涵盖了整个数据集约94%的变异性，我们可以将分析限制在该数据集的二维投影上（实际上，我们相当幸运——或者说，有人以非常巧妙的方式为我们选择了这些国家级指标）。

**Q** 的行定义了*载荷*，它们给出了定义 **Z** 中行的线性组合的系数，这些线性组合对应于主成分。

让我们尝试解读它们的含义。

```python
np.round(Q[0, :], 2)  # 载荷 - 第一主轴
## array([-0.43, -0.43,  0.44,  0.45, -0.47])
```

**Q** 的第一行由相似但符号不同的值组成。我们可以将其视为平均能源使用量（第3列）、温室气体（第4列）以及负向的安全卫生设施（第1列）、负向的健康预期寿命（第2列）、负向的国内生产总值（第5列）的缩放版本。我们可以称之为衡量一个国家整体生态不友好程度（？）的指标，因为健康预期寿命低而温室气体排放高的国家在此量表上得分会很高。

```python
np.round(Q[1, :], 2)  # 载荷 - 第二主轴
## array([ 0.52,  0.5 ,  0.52,  0.45, -0.02])
```

**Q** 的第二行定义了安全卫生设施（第1列）、健康预期寿命（第2列）、能源使用量（第3列）和温室气体（第4列）平均值的缩放版本，几乎完全忽略了国内生产总值（第5列）。我们能称之为工业化程度的衡量指标吗？差不多是这样。但这个命名只是为了好玩<sup>19</sup>。

图9.22是各国投影到上述两个主方向上的散点图。为了可读性，我们只显示了一些选定的标签。这仅仅是一个投影/近似，但对于某些决策者来说，它可能是一个有趣的视角。

```python
P2 = U[:, :2] @ np.diag(s[:2])  # == Y @ Q[:2, :].T
plt.plot(P2[:, 0], P2[:, 1], "o", alpha=0.1)
which = [  # 手工挑选/精心策划
    141, 117, 69, 123, 35, 80, 93, 45, 15, 2, 60, 56, 14,
    104, 122, 8, 134, 128, 0, 94, 114, 50, 34, 41, 33, 77,
    64, 67, 152, 135, 148, 99, 149, 126, 111, 57, 20, 63
]
for i in which:
    plt.text(P2[i, 0], P2[i, 1], countries[i], ha="center")
plt.axis("equal")
plt.xlabel("第一主成分（生态不友好程度？）")
plt.ylabel("第二主成分（工业化程度？）")
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_238_0.png)

图9.22. 一个关于国家的主成分分析示例。

<sup>19</sup> 尽管如此，有些人可能会认真对待这些结果，并据此草草写一篇研究论文。数学，与普通人的大脑不同，并不需要我们不完美的解释/童话故事才能正常运作。我们的生活中需要更多的数学。

**练习9.16** 对身体数据集进行主成分分析。将点投影到二维平面上。

## 9.4 延伸阅读

通过线性模型进行回归的其他方法包括岭回归和套索回归，后者具有自动从模型中移除非信息性变量的优良特性。此外，除了最小化残差平方和，我们也可以考虑，例如，最小绝对偏差。

降维还有许多其他方法，包括非线性方法，如核主成分分析、通过层次聚类进行特征聚合、自编码器、t-SNE等。

统计学习领域一本流行的入门教材是[48]。我们推荐[2, 9, 10, 23, 25]给更高级的学生。以计算为导向的学生可以查阅[66]获益。

## 9.5 练习

**练习9.17** *为什么相关性不等于因果关系？*

**练习9.18** *线性相关系数为0.9意味着什么？那么，秩相关系数为0.9呢？线性相关系数为0.0呢？*

**练习9.19** *斯皮尔曼系数与皮尔逊系数有何关系？*

**练习9.20** *阐述线性模型最小二乘拟合背后的优化问题。*

**练习9.21** *数值化总结残差有哪些不同的方式？*

**练习9.22** *为什么残差的同方差性很重要？*

**练习9.23** *更复杂的模型总是更好吗？*

**练习9.24** *为什么必须谨慎处理外推？*

**练习9.25** *为什么我们说新手用户应避免使用scikit-learn？*

**练习9.26** *什么是模型矩阵的条件数，为什么值得总是检查它？*

**练习9.27** *两个归一化向量的点积的几何解释是什么？*

**练习9.28** *我们如何验证两个向量是否正交归一？什么是正交归一投影？正交归一矩阵的逆是什么？*

**练习9.29** *对角矩阵的逆是什么？*

**练习9.30** *描述对给定形状为 n × m 的矩阵进行奇异值分解后得到的三个矩阵的一般性质。*

**练习9.31** *我们如何获得给定中心化矩阵的第一主成分？*

**练习9.32** *我们如何计算连续主成分所解释的方差比例？*

# 第四部分

# 异构数据

# 10
介绍数据框

numpy数组是执行数据分析活动和各种其他数值计算的极其通用的工具。尽管理论上可以存储不同类型的数据，但在实践中，我们通常只在其中存储相同类型的元素：最常见的是数字。

pandas¹ [64]是超过十万个²使用numpy提供额外数据操作功能的开源包和仓库之一。它最初由Wes McKinney编写，但深受S和R语言中的data.frame³对象以及关系型（想想：SQL）数据库和电子表格中的表的影响。

pandas定义了几个类，其中最重要的是：

- DataFrame – 用于表示具有可能不同类型的列的表格数据（类似矩阵），特别是数值型和分类型变量的混合，
- Series – 类向量对象，用于存储单个列，
- Index及其派生类 – 类向量（通常是）对象，用于标记DataFrame中的单个行和列以及Series对象中的项，
- SeriesGroupBy和DataFrameGroupBy – 对由分类变量或因子组合分组的观测进行建模（第12章），

以及许多用于以下操作的方法：

- 转换/聚合/处理数据，也包括由分类变量或其乘积确定的分组数据，
- 重塑（例如，从宽格式到长格式）和连接数据集，
- 从/向各种来源和格式导入/导出数据，例如CSV和HDF5文件或关系型数据库，
- 处理缺失数据，

所有这些我们都将在本部分介绍。

通常，我们使用以下别名导入pandas包：

> ¹ https://pandas.pydata.org/
> ² https://libraries.io/pypi/numpy
> ³ 数据框最早在1991年版本的S语言[14]中引入。

```python
import pandas as pd
```

**重要** 让我们重申：**pandas**构建在**numpy**之上，其中的大多数对象也可以由**numpy**函数处理。许多其他函数，例如**scikit-learn**中的函数，同时接受DataFrame和ndarray对象，但通常会将前者转换为后者，以便使用快速的、底层的C/C++/Fortran例程进行数据处理。

我们目前所学⁴的内容仍然适用。但还有更多内容，因此有了本部分。

## 10.1 创建数据框

数据框可以通过多种方式创建，其中包括使用DataFrame类构造函数，例如，可以传入一个**numpy**矩阵：

```python
np.random.seed(123)
pd.DataFrame(
    np.random.rand(4, 3),
    columns=["a", "b", "c"]
)
##           a         b         c
## 0  0.696469  0.286139  0.226851
## 1  0.551315  0.719469  0.423106
## 2  0.980764  0.684830  0.480932
## 3  0.392118  0.343178  0.729050
```

注意行和列都有标签（以及其可读性）。

一个由等长类向量对象组成的字典是另一种常见的数据源：

```python
np.random.seed(123)
df = pd.DataFrame(dict(
    a = np.round(np.random.rand(5), 2),
    b = [1, 2.5, np.nan, 4, np.nan],
    c = [True, True, False, False, True],
    d = ["A", "B", "C", None, "E"],
    e = ["spam", "spam", "bacon", "spam", "eggs"],
    f = np.array([
        "2021-01-01", "2022-02-02", "2023-03-03", "2024-04-04", "2025-05-05"
    ], dtype="datetime64[D]"),
    g = [
        ["spam"], ["bacon", "spam"], None, ["eggs", "bacon", "spam"], ["han"]
    ]
))
```

*（接下页）*

⁴ 如果，碰巧，一些过于热情的读者决定从本章开始阅读这本极好的书，那么现在是时候回到*前言*并按正确顺序学习所有内容了。回头见。

### 10.1.1 数据框类似于矩阵

数据框通过 numpy 矩阵建模。因此，我们对它们已经感到相当熟悉。

例如，对于一个数据框，可以轻松获取其行数和列数：

```
df.shape
## (5, 7)
```

或者每列的类型：

```
df.dtypes  # 返回一个 Series 对象；见下文
## a            float64
## b            float64
## c               bool
## d             object
## e             object
## f    datetime64[s]
## g             object
## dtype: object
```

回想一下，numpy 数组配备了 `dtype` 插槽。

### 10.1.2 Series

有一个单独的类用于存储数据框的各个列：它被称为 Series。

```
s = df.loc[:, "a"]  # 提取 `a` 列；或者：df.a
s
## 0    0.70
## 1    0.29
## 2    0.23
## 3    0.55
## 4    0.72
## Name: a, dtype: float64
```

单列数据框的打印方式略有不同。我们在顶部得到列名，但在底部没有 `dtype` 信息。

```
s.to_frame()  # 或者：pd.DataFrame(s)
##            a
## 0  0.70
## 1  0.29
## 2  0.23
## 3  0.55
## 4  0.72
```

索引将在后面讨论。

> **重要** 了解我们何时处理 Series 以及何时处理 DataFrame 对象至关重要，因为它们各自定义了一组略有不同的方法。

我们现在将比以前更频繁地依赖面向对象的语法（参见第 2.2.3 节）。

### 示例 10.4

通过调用：

```
s.mean()
## 0.49800000000000005
```

我们指的是 *pandas.Series.mean*（返回一个标量），而：

```
df.mean(numeric_only=True)
## a    0.498
## b    2.500
## c    0.600
## dtype: float64
```

使用的是 *pandas.DataFrame.mean*（产生一个 Series）。

在 **pandas** 手册中查找这两个方法。注意它们的参数列表略有不同。

Series 类的对象是向量式的：

```
s.shape
## (5,)
s.dtype
## dtype('float64')
```

它们是 **numpy** 数组的包装器。

```
s.values
## array([0.7 , 0.29, 0.23, 0.55, 0.72])
```

最重要的是，可以直接在它们上面调用 **numpy** 函数：

```
np.mean(s)
## 0.49800000000000005
```

因此，我们在本书中涉及向量处理的部分所涵盖的内容对于数据框列仍然适用（但会有更多内容）。

Series 也可以有*名称*。

```
s.name
## 'a'
```

这很方便，特别是当我们将它们转换为数据框时，因为名称设置了新创建列的标签：

```
s.rename("spam").to_frame()
##    spam
## 0  0.70
## 1  0.29
## 2  0.23
## 3  0.55
## 4  0.72
```

### 10.1.3 索引

另一个重要的类称为 Index⁶。我们用它来存储元素或轴标签。数据框的 `index`（小写）插槽存储一个 Index 类（或其派生类之一）的对象，该对象给出行名：

```
df.index  # 行标签
## RangeIndex(start=0, stop=5, step=1)
```

它表示一个序列 (0, 1, 2, 3, 4)。此外，`columns` 插槽给出：

```
df.columns  # 列标签
## Index(['a', 'b', 'c', 'd', 'e', 'f', 'g'], dtype='object')
```

同样，我们可以为 Series 对象中的各个元素设置标签：

```
s.index
## RangeIndex(start=0, stop=5, step=1)
```

可以应用 `set_index` 方法使数据框的一列充当行标签序列：

```
df2 = df.set_index("e")
df2
##           a    b      c    d          f              g
## e                                                       
## spam   0.70  1.0    True    A  2021-01-01        [spam]
## spam   0.29  2.5    True    B  2022-02-02  [bacon, spam]
## bacon  0.23  NaN   False    C  2023-03-03          None
## spam   0.55  4.0   False  None  2024-04-04  [eggs, bacon, spam]
## eggs   0.72  NaN    True    E  2025-05-05         [ham]
```

这个 Index 对象是有名称的：

```
df2.index.name
## 'e'
```

我们也可以动态重命名轴：

```
df2.rename_axis(index="ROWS", columns="COLS")
## COLS     a    b      c    d          f              g
## ROWS                                                  
## spam  0.70  1.0    True    A  2021-01-01        [spam]
## spam  0.29  2.5    True    B  2022-02-02  [bacon, spam]
## bacon 0.23  NaN   False    C  2023-03-03          None
## spam  0.55  4.0   False  None  2024-04-04  [eggs, bacon, spam]
## eggs  0.72  NaN    True    E  2025-05-05         [ham]
```

> ⁶ 名称 Index 令人困惑，不仅因为它与索引运算符（方括号）冲突，还因为关系数据库中的索引概念。在 pandas 中，我们可以有非唯一的行名。

当我们决定要将行标签向量转换回独立列时，拥有一个命名的 `index` 插槽很方便：

```
df2.rename_axis(index="NEW_COLUMN").reset_index()
## NEW_COLUMN a b c d f g
## 0 spam 0.70 1.0 True A 2021-01-01 [spam]
## 1 spam 0.29 2.5 True B 2022-02-02 [bacon, spam]
## 2 bacon 0.23 NaN False C 2023-03-03 None
## 3 spam 0.55 4.0 False None 2024-04-04 [eggs, bacon, spam]
## 4 eggs 0.72 NaN True E 2025-05-05 [ham]
```

还有一个选项可以摆脱当前索引，并用默认标签序列（即 0, 1, 2, ...）替换它：

```
df2.reset_index(drop=True)
## a b c d f g
## 0 0.70 1.0 True A 2021-01-01 [spam]
## 1 0.29 2.5 True B 2022-02-02 [bacon, spam]
## 2 0.23 NaN False C 2023-03-03 None
## 3 0.55 4.0 False None 2024-04-04 [eggs, bacon, spam]
## 4 0.72 NaN True E 2025-05-05 [ham]
```

请注意，`reset_index` 以及我们到目前为止使用的许多其他方法不会就地修改数据框。

> **重要** 我们很快就会习惯于相当频繁地调用 `reset_index(drop=True)`，有时在一系列命令中会多次调用。

**练习 10.5** 使用 `pandas.DataFrame.rename` 方法将 `df` 中 `a` 列的名称更改为 `spam`。

此外，*分层索引*——由多个级别组成的索引——也是可能的。例如，这是一个排序的（参见第 10.6.1 节）`df` 版本，其新索引同时基于两列：

```
df.sort_values("e", ascending=False).set_index(["e", "c"])
## a b d f g
## e c
## spam True 0.70 1.0 A 2021-01-01 [spam]
## True 0.29 2.5 B 2022-02-02 [bacon, spam]
```

以上说明了拥有不同类型列的可能性。

**练习 10.1** 查看文档中的 *pandas.DataFrame.from_dict* 和 *from_records*[^5]。使用它们创建一些示例数据框。

此外，数据框可以从不同格式的文件中读取，例如 CSV：

```
body = pd.read_csv("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/nhanes_adult_female_bmx_2020.csv",
    comment="#")
body.head()  # 显示前几行（默认为五行）
##    BMXWT  BMXHT  BMXARML  BMXLEG  BMXARMC  BMXHIP  BMXWAIST
## 0   97.1  160.2     34.7    40.8     35.8   126.1     117.9
## 1   91.1  152.7     33.5    33.0     38.5   125.5     103.1
## 2   73.0  161.2     37.4    38.0     31.8   106.2      92.0
## 3   61.7  157.4     38.0    34.7     29.0   101.0      90.5
## 4   55.4  154.6     34.6    34.0     28.3    92.5      73.2
```

也支持从 URL 和本地文件读取；参见第 13.6.1 节。

**练习 10.2** 查看 *pandas* 文档中的其他 *pandas.read_\** 函数，例如用于导入电子表格、Apache Parquet 和 HDF5 文件、从 HTML 文档中抓取表格或从关系数据库中读取数据。我们将在后面更详细地讨论其中一些。

**练习 10.3** (*) 无法放入计算机内存（但不是太大）的大文件仍然可以使用 *pandas.read_csv* 读取。查看 *usecols*、*dtype*、*skiprows* 和 *nrows* 参数的含义。顺便提一下，抽样在第 10.5.4 节中提到，分块在第 13.2 节中提到。

[^5] https://pandas.pydata.org/docs

## 10.2 聚合数据框

这是一个新的示例数据框：

```
np.random.seed(123)
df = pd.DataFrame(dict(
    u = np.round(np.random.rand(5), 2),
    v = np.round(np.random.randn(5), 2),
    w = ["spam", "bacon", "spam", "eggs", "sausage"]
), index=["a", "b", "c", "d", "e"])
df
##       u     v       w
## a  0.70  0.32     spam
## b  0.29 -0.05    bacon
## c  0.23 -0.20     spam
## d  0.55  1.98     eggs
## e  0.72 -1.62  sausage
```

所有 **numpy** 函数都可以应用于单个列，即 `Series` 类型的对象，因为它们是向量化的。

```
u = df.loc[:, "u"]  # 提取 `u` 列（得到一个 Series；见下文）
np.quantile(u, [0, 0.5, 1])
## array([0.23, 0.55, 0.72])
```

大多数 numpy 函数在输入数据框时也能工作，但我们需要手动提取数值列。

```
uv = df.loc[:, ["u", "v"]]  # 选择两列（一个 DataFrame；见下文）
np.quantile(uv, [0, 0.5, 1], axis=0)
## array([[ 0.23, -1.62],
##        [ 0.55, -0.05],
##        [ 0.72,  1.98]])
```

有时结果会自动转换为一个 `Series` 对象，并相应地设置索引槽：

```
np.mean(uv, axis=0)
## u    0.498
## v    0.086
## dtype: float64
```

为了方便，许多操作也可以作为 `Series` 和 `DataFrame` 类的方法使用，例如 **mean**、**median**、**min**、**max**、**quantile**、**var**、**std** 和 **skew**。

```
df.mean(numeric_only=True)
## u    0.498
## v    0.086
## dtype: float64
df.quantile([0, 0.5, 1], numeric_only=True)
##        u     v
## 0.0  0.23 -1.62
## 0.5  0.55 -0.05
## 1.0  0.72  1.98
```

还要注意 **describe** 方法，它同时返回多个统计量。

```
df.describe()
##           u          v
## count  5.000000  5.000000
## mean   0.498000  0.086000
## std    0.227969  1.289643
## min    0.230000 -1.620000
## 25%    0.290000 -0.200000
## 50%    0.550000 -0.050000
## 75%    0.700000  0.320000
## max    0.720000  1.980000
```

**练习 10.7** *查阅 `pandas.DataFrame.agg` 方法，该方法可以应用由函数列表给出的所有聚合。编写一个与 `df.describe()` 等效的调用。*

> **注意** (*) 让我们强调一下，上面我们看到的是经过偏差校正（但仍然是渐近无偏）的标准差版本，由 $\sqrt{\frac{1}{n-1} \sum_{i=1}^{n} (x_i - \bar{x})^2}$ 给出；参见第 5.1 节。在 **pandas** 中，**std** 方法默认假设 `ddof=1`，而我们回忆一下 **numpy** 使用 `ddof=0`。

```
np.round([u.std(), np.std(u), np.std(np.array(u)), u.std(ddof=0)], 3)
## array([0.228, 0.204, 0.204, 0.204])
```

这是两个包之间一个不幸的不一致，但请不要责怪信使。

## 10.3 转换数据框

通过应用 **numpy** 中已经广为人知的向量化数学函数，我们可以转换每个数据单元格，并返回与输入相同类型的对象。

```
np.exp(df.loc[:, "u"])
## a    2.013753
## b    1.336427
## c    1.258600
## d    1.733253
## e    2.054433
## Name: u, dtype: float64
np.exp(df.loc[:, ["u", "v"]])
##            u          v
## a  2.013753  1.377128
## b  1.336427  0.951229
## c  1.258600  0.818731
## d  1.733253  7.242743
## e  2.054433  0.197899
```

当对 `Series` 类的对象与标量或 numpy 向量应用二元算术、关系和逻辑运算符时，操作是逐元素执行的——这是一种我们已经熟悉的风格。

例如，这是 `u` 列的标准化版本：

```
u = df.loc[:, "u"]
(u - np.mean(u)) / np.std(u)
## a    0.990672
## b   -1.020098
## c   -1.314357
## d    0.255025
## e    1.088759
## Name: u, dtype: float64
```

二元运算符作用于具有相应标签的元素。对于两个具有相同索引槽的对象（这是最常见的情况），这与逐元素向量化相同。例如：

```
df.loc[:, "u"] > df.loc[:, "v"]  # 这里：逐元素比较
## a     True
## b     True
## c     True
## d    False
## e     True
## dtype: bool
```

要一次转换多个数值列，值得将它们显式转换为数值矩阵，然后使用基本的 numpy 函数：

```
uv = np.array(df.loc[:, ["u", "v"]])
uv2 = (uv-np.mean(uv, axis=0))/np.std(uv, axis=0)
uv2
## array([[ 0.99067229,  0.20286225],
##        [-1.0200982 , -0.11790285],
##        [-1.3143573 , -0.24794275],
##        [ 0.25502455,  1.64197052],
##        [ 1.08875866, -1.47898717]])
```

或者使用 `pandas.DataFrame.apply` 方法，该方法对每一列分别调用给定的函数：

```
uv2 = df.loc[:, ["u", "v"]].apply(lambda x: (x-np.mean(x))/np.std(x))
uv2
##          u         v
## a  0.990672  0.202862
## b -1.020098 -0.117903
## c -1.314357 -0.247943
## d  0.255025  1.641971
## e  1.088759 -1.478987
```

预见到我们将在下一节介绍的内容，在这两种情况下，我们都可以写 `df.loc[:, ["u", "v"]] = uv2` 来替换旧内容。此外，还可以基于现有列的转换版本添加新列。例如：

```
df.loc[:, "uv_squared"] = (df.loc[:, "u"] * df.loc[:, "v"])**2
df
##          u     v         w  uv_squared
## a  0.70  0.32      spam  0.050176
## b  0.29 -0.05      bacon  0.000210
## c  0.23 -0.20      spam  0.002116
## d  0.55  1.98      eggs  1.185921
## e  0.72 -1.62   sausage  1.360489
```

### 示例 10.8 (*) 具有不同索引槽的对象上的二元运算是按标签向量化的：

```
x = pd.Series([1, 10, 1000, 10000, 100000], index=["a", "b", "a", "a", "c"])
x
## a         1
## b        10
## a      1000
## a     10000
## c    100000
## dtype: int64
y = pd.Series([1, 2, 3, 4, 5], index=["b", "b", "a", "d", "c"])
y
## b    1
## b    2
## a    3
## d    4
## c    5
## dtype: int64
```

现在：

```
x * y
## a    3.0
## a        3000.0
## a       30000.0
## b          10.0
## b          20.0
## c      500000.0
## d          NaN
## dtype: float64
```

这里，第一个 `Series` 中每个名为 *a* 的元素都乘以了第二个 `Series` 中每个（只有一个）标签为 *a* 的元素。对于 *d*，没有匹配项，因此结果被标记为缺失值；参见 *第 15 章*。因此，它的行为类似于完全外连接类型的操作；参见 *第 10.6.3 节*。

以上与 *numpy* 中的逐元素向量化*不同*：

```
np.array(x) * np.array(y)
## array([     1,     20,   3000,  40000, 500000])
```

按标签向量化在某些情况下可能很有用。然而，我们需要意识到这两个包之间的这种（又一个）不兼容性。

## 10.4 索引 Series 对象

回想一下，每个 `DataFrame` 和 `Series` 对象都有一个名为 *index* 的槽，它是一个 `Index` 类（或其子类）的对象，分别给出行和元素标签。事实证明，我们不仅可以应用 *numpy* 部分中已知的 *索引器*（例如，数值索引，即按位置）来通过 *索引* 运算符 `[...]` 对这些对象进行子集化，还可以通过标签来定位项目。因此，我们有很多索引需要讨论。

为了说明，我们将使用两个 `Series` 类型的对象：

```
np.random.seed(123)
b = pd.Series(np.round(np.random.rand(10), 2))
b.index = np.random.permutation(np.arange(10))
b
## 2    0.70
## 1    0.29
## 8    0.23
## 7    0.55
## 9    0.72
## 4    0.42
## 5    0.98
## 6    0.68
## 3    0.48
```

### 10.4.1 不要直接使用 [...]（在当前版本的 pandas 中）

直接对 Series 应用索引操作符 [...] 目前并非明智之举：

```
b[0]  # 不要使用
## 0.39
b[ [0] ]  # 不要使用
## 0    0.39
## dtype: float64
```

两者都不会选择第一个元素，而是选择标签为 0 的元素。然而，下面的两个调用则回退到基于位置的索引。

```
b[:1]  # 不要使用：未来版本中将会改变！
## 2    0.7
## dtype: float64
```

```
c[0]  # 没有标签 `0`（不要使用：未来版本中将会改变！）
## 0.7
```

感到困惑？嗯，只要稍加自律，解决方案很简单：

> **重要** 在当前版本的 **pandas** 中，我们建议避免直接对 Series 和 DataFrame 对象应用 [...]。我们应该显式地使用 `loc[...]` 和 `iloc[...]` 访问器分别进行基于标签和基于位置的过滤。

未来，直接对 Series 调用 [...] 将使用基于标签的索引（正如我们将在下面看到的，`b[:5]` 因此将不再意味着“选择前五行”）。同时，目前 [...] 对 DataFrame 的作用仅限于基于标签的列选择器。

### 10.4.2 loc[...]

`Series.loc[...]` 实现基于标签的索引。

```
b.loc[0]
## 0.39
```

这返回了标签为 0 的元素。另一方面，`c.loc[0]` 将引发 KeyError，因为 `c` 仅包含字符串标签。但在这种情况下，我们可以这样写：

```
c.loc["j"]
## 0.39
```

接下来，我们可以使用标签列表来选择一个*子集*。

```
b.loc[ [0, 1, 0] ]
## 0    0.39
## 1    0.29
## 0    0.39
## dtype: float64
c.loc[ ["j", "b", "j"] ]
## j    0.39
## b    0.29
## j    0.39
## dtype: float64
```

结果始终是 Series 类型。

切片的行为有所不同，因为范围在两端都是*包含*的（确实如此！？）：

> 7 不一致；但在选择列范围时是合理的。

```
b.loc[1:7]
## 1    0.29
## 8    0.23
## 7    0.55
## dtype: float64
b.loc[0:4:-1]
## 0    0.39
## 3    0.48
## 6    0.68
## 5    0.98
## 4    0.42
## dtype: float64
c.loc["d":"g"]
## d    0.55
## e    0.72
## f    0.42
## g    0.98
## dtype: float64
```

它们返回两个指定标签之间的所有元素。

> **注意** 请注意，如果存在重复标签，那么我们将返回*所有*（确实如此！）匹配的项：

```
d = pd.Series([1, 2, 3, 4], index=["a", "b", "a", "c"])
d.loc["a"]
## a    1
## a    3
## dtype: int64
```

结果不是标量，而是一个 Series 对象。

### 10.4.3 iloc[...]

以下是使用 `iloc[...]` 访问器进行基于位置索引的一些示例。值得强调的是，幸运的是，它的行为与其 numpy 对应物一致，即应用于 `ndarray` 类对象的普通方括号。例如：

```
b.iloc[0]  # 相同：c.iloc[0]
## 0.7
```

返回第一个元素。

8 不一致；但对于具有重复项的层次索引是合理的。

```
b.iloc[1:7]  # 相同：b.iloc[1:7]
## 1    0.29
## 8    0.23
## 7    0.55
## 9    0.72
## 4    0.42
## 5    0.98
## dtype: float64
```

返回第二个、第三个、...、第七个元素（不包括 b.iloc[7]，即第八个）。

### 10.4.4 逻辑索引

也可以使用类似逻辑向量的对象进行索引。为此，我们通常将使用 `loc[...]`，其参数可以是与被索引对象具有相同索引槽的逻辑 Series 对象，或者是一个布尔 numpy 向量。

```
b.loc[(b > 0.4) & (b < 0.6)]
## 7    0.55
## 4    0.42
## 3    0.48
## dtype: float64
```

对于 `iloc[...]`，索引器必须是无标签的，例如，一个普通的 numpy 向量。

## 10.5 索引数据框

### 10.5.1 loc[...] 和 iloc[...]

对于数据框，也可以应用 iloc 和 loc。然而，现在它们需要两个参数：一个行选择器和一个列选择器。例如：

```
np.random.seed(123)
df = pd.DataFrame(dict(
    u = np.round(np.random.rand(5), 2),
    v = np.round(np.random.randn(5), 2),
    w = ["spam", "bacon", "spam", "eggs", "sausage"],
    x = [True, False, True, False, True]
))
```

现在：

```
df.loc[ df.loc[:, "u"] > 0.5, "u":"w" ]
##       u     v     w
## 0  0.70  0.32      spam
## 3  0.55  1.98      eggs
## 4  0.72 -1.62  sausage
```

它选择了 u 列中值大于 0.5 的行，然后返回 u 到 w 之间的所有列（包含两端！）。

此外：

```
df.iloc[:3, :].loc[:, ["u", "w"]]
##       u      w
## 0  0.70    spam
## 1  0.29    bacon
## 2  0.23    spam
```

它获取了前三行（按位置；必须使用 iloc），然后选择了两个指定的列。

与之比较：

```
df.loc[:3, ["u", "w"]]  # df[:3, ["u", "w"]] 甚至无法工作；请不要这样做
##       u      w
## 0  0.70    spam
## 1  0.29    bacon
## 2  0.23    spam
## 3  0.55    eggs
```

这有四（！）行。

**重要** 很容易得到一个与物理位置不匹配的混乱数字索引，例如，在数据框排序的上下文中（第 10.6.1 节）：

```
df2 = df.sort_values("v")
df2
##       u      v          w      x
## 4  0.72 -1.62    sausage   True
## 2  0.23 -0.20        spam   True
## 1  0.29 -0.05       bacon  False
## 0  0.70  0.32        spam   True
## 3  0.55  1.98        eggs  False
```

注意以下结果有多么不同：

```
df2.loc[:3, :]  # 直到标签 3，包含
##       u      v          w      x
## 4  0.72 -1.62    sausage   True
## 2  0.23 -0.20        spam   True
## 1  0.29 -0.05       bacon  False
## 0  0.70  0.32     spam  True
## 3  0.55  1.98     eggs  False
df2.iloc[:3, :]  # 始终是：前三行
##       u     v       w     x
## 4  0.72 -1.62  sausage  True
## 2  0.23 -0.20     spam  True
## 1  0.29 -0.05     bacon  False
```

**重要** 我们经常可以将 `df.u` 作为 `df.loc[:, "u"]` 的简写。这提高了在诸如以下上下文中的可读性：

```
df.loc[(df.u >= 0.5) & (df.u <= 0.7), ["u", "w"]]
##       u     w
## 0  0.70  spam
## 3  0.55  eggs
```

遗憾的是，这个访问器并非通用。我们可以通过考虑一个列名例如为 mean 的数据框来验证这一点：它与内置方法冲突。作为解决方法，我们应该使用 `loc[ . . . ]` 或重命名该列，例如，命名为 Mean 或 MEAN。

**练习 10.9** 使用 `pandas.DataFrame.drop` 选择 *df* 中除 *v* 之外的所有列。

**练习 10.10** 使用 `pandas.Series.isin`（以及其他方法）选择 *df* 菜单中包含 *spam* 和 *bacon* 的所有行。

**练习 10.11** 在 *tips*<sup>9</sup> 数据集中，选择总账单在 [10, 20] 区间内的男性客户数据。同时，选择小费大于 5 美元的周六和周日记录。

### 10.5.2 添加行和列

`loc[ . . . ]` 也可用于向现有数据框添加新列：

```
df.loc[:, "y"] = df.loc[:, "u"]**2  # 或 df.loc[:, "y"] = df.u**2
df
##       u     v       w     x       y
## 0  0.70  0.32     spam  True  0.4900
## 1  0.29 -0.05     bacon  False  0.0841
## 2  0.23 -0.20     spam  True  0.0529
## 3  0.55  1.98     eggs  False  0.3025
## 4  0.72 -1.62  sausage  True  0.5184
```

<sup>9</sup> https://github.com/gagolews/teaching-data/raw/master/other/tips.csv

**重要提示** 像 `df.new_column = ...` 这样的记法是无效的。正如我们之前所说，只有 `loc` 和 `iloc` 是通用的。对于其他访问器，情况未必如此。

**练习 10.12** 使用 *pandas.DataFrame.insert* 添加一个新列，不一定放在 `df` 的末尾。

**练习 10.13** 使用 *pandas.DataFrame.append* 向 `df` 添加更多行。

### 10.5.3 修改元素

在当前版本的 **pandas** 中，修改特定元素会产生警告：

```
df.loc[:, "u"].iloc[0] = 7  # the same as df.u.iloc[0] = 7
## SettingWithCopyWarning:
## A value is trying to be set on a copy of a slice from a DataFrame
df.loc[:, "u"].iloc[0]  # testing
## 7.0
```

为了解决这个问题，最好先创建列的副本，对其进行修改，然后用新内容替换旧内容。

```
u = df.loc[:, "u"].copy()
u.iloc[0] = 42  # or a whole for loop to process them all, or whatever
df.loc[:, "u"] = u
df.loc[:, "u"].iloc[0]  # testing
## 42.0
```

### 10.5.4 伪随机采样与数据分割

作为我们目前所涵盖内容的一个简单应用，让我们考虑一些从现有数据框中采样若干行的方法。我们可能需要这样做，例如，当我们的数据集太大无法装入内存，或者数据分析运行得太慢时。在最基本的场景中，我们可以使用 **pandas.DataFrame.sample** 方法，例如，用于：

-   选择五行，不放回抽样，
-   选择 20% 的行，有放回抽样，
-   重新排列所有行。

例如：

```
body = pd.read_csv("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/nhanes_adult_female_bmx_2020.csv",
    comment="#")
body.sample(5, random_state=123)  # 5 rows without replacement
##    BMXWT  BMXHT  BMXARML  BMXLEG  BMXARMC  BMXHIP  BMXWAIST
## 4214  58.4  156.2    35.2    34.7     27.2    99.5      77.5
## 3361  73.7  161.0  36.5  34.5  29.0  107.6  98.2
## 3759  61.4  164.6  37.5  40.4  26.9  93.5  84.4
## 3733 120.4  158.8  33.5  34.6  40.5 147.2 129.3
## 1121 123.5  157.5  35.5  29.0  50.5 143.0 136.4
```

注意 `random_state` 参数，它控制伪随机数生成器的种子，以便我们获得可复现的结果。或者，我们也可以调用 `numpy.random.seed`。

**练习 10.14** *展示如何使用 `iloc[...]` 和 `numpy.random.permutation` 或 `numpy.random.choice` 手动实现上述三种场景。*

**练习 10.15** *`pandas.read_csv` 能否用于仅从 CSV 文件中读取随机样本行？*

在机器学习实践中，我们习惯于在整个数据框的不同（互不相交）子集上训练和评估机器学习模型。

例如，第 12.3.3 节提到，我们可能对执行所谓的 *训练/测试集划分*（分区）感兴趣，其中随机选择的 80%（或 60% 或 70%）的行将构成第一个新数据框，而剩余的 20%（或 40% 或 30%）将构成第二个数据框。

给定一个数据框如下：

```
df = body.head(10)  # this is just an example
df
##    BMXWT  BMXHT  BMXARML  BMXLEG  BMXARMC  BMXHIP  BMXWAIST
## 0   97.1  160.2    34.7    40.8     35.8   126.1     117.9
## 1   91.1  152.7    33.5    33.0     38.5   125.5     103.1
## 2   73.0  161.2    37.4    38.0     31.8   106.2      92.0
## 3   61.7  157.4    38.0    34.7     29.0   101.0      90.5
## 4   55.4  154.6    34.6    34.0     28.3    92.5      73.2
## 5   62.0  144.7    32.5    34.2     29.8   106.7      84.8
## 6   66.2  166.5    37.5    37.6     32.0    96.3      95.7
## 7   75.9  154.5    35.4    37.6     32.7   107.7      98.7
## 8   77.2  159.2    38.5    40.5     35.7   102.0      97.5
## 9   91.6  174.5    36.1    45.9     35.2   121.3     100.3
```

执行上述划分的一种方法是生成行索引集合的随机排列：

```
np.random.seed(123)  # reproducibility matters
idx = np.random.permutation(df.shape[0])
idx
## array([4, 0, 7, 5, 8, 3, 1, 6, 9, 2])
```

然后选取前 80% 的索引来构建第一个数据框：

```
k = int(df.shape[0]*0.8)
df.iloc[idx[:k], :]
##    BMXWT  BMXHT  BMXARML  BMXLEG  BMXARMC  BMXHIP  BMXWAIST
## 4   55.4  154.6    34.6    34.0     28.3    92.5      73.2
## 0   97.1  160.2    34.7    40.8     35.8   126.1     117.9
## 7   75.9  154.5    35.4    37.6     32.7   107.7      98.7
## 5   62.0  144.7    32.5    34.2     29.8   106.7      84.8
## 8   77.2  159.2    38.5    40.5     35.7   102.0      97.5
## 3   61.7  157.4    38.0    34.7     29.0   101.0      90.5
## 1   91.1  152.7    33.5    33.0     38.5   125.5     103.1
## 6   66.2  166.5    37.5    37.6     32.0    96.3      95.7
```

并使用剩余的索引来生成第二个数据集：

```
df.iloc[idx[k:], :]
##    BMXWT  BMXHT  BMXARML  BMXLEG  BMXARMC  BMXHIP  BMXWAIST
## 9   91.6  174.5    36.1    45.9     35.2   121.3     100.3
## 2   73.0  161.2    37.4    38.0     31.8   106.2      92.0
```

**练习 10.16** 在 *wine_quality_all*<sup>10</sup> 数据集中，只保留白葡萄酒。将得到的数据框随机划分为三个数据框：*wines_train*（60% 的行）、*wines_validate*（另外 20% 的行）和 *wines_test*（剩余的 20%）。

**练习 10.17** 编写一个函数 *kfold*，它接受一个数据框 *df* 和一个整数 *k* > 1 作为参数。返回一个数据框列表，这些数据框是通过将 *df* 随机划分为 *k* 个大小相等（或尽可能相等）的不相交块而得到的。

### 10.5.5 层级索引（*）

考虑一个具有层级索引的数据框：

```
np.random.seed(123)
df = pd.DataFrame(dict(
    year = np.repeat([2023, 2024, 2025], 4),
    quarter = np.tile(["Q1", "Q2", "Q3", "Q4"], 3),
    data = np.round(np.random.rand(12), 2)
)).set_index(["year", "quarter"])
df
##              data
## year quarter    
## 2023 Q1        0.70
##      Q2        0.29
##      Q3        0.23
##      Q4        0.55
## 2024 Q1        0.72
##      Q2        0.42
##      Q3        0.98
##      Q4        0.68
## 2025 Q1        0.48
##      Q2        0.39
##      Q3        0.34
##      Q4        0.73
```

索引的两个层级都有命名，但这纯粹是为了美观。

使用 `loc[...]` 进行索引默认关联到层级的第一级：

```
df.loc[2023, :]
##          data
## quarter
## Q1        0.70
## Q2        0.29
## Q3        0.23
## Q4        0.55
```

注意，我们选择了与给定标签对应的所有行，并移除了（！）这一层级。

另一个例子：

```
df.loc[ [2023, 2025], : ]
##              data
## year quarter
## 2023 Q1      0.70
##      Q2      0.29
##      Q3      0.23
##      Q4      0.55
## 2025 Q1      0.48
##      Q2      0.39
##      Q3      0.34
##      Q4      0.73
```

要访问更深层级，我们可以使用元组作为索引器：

```
df.loc[ (2023, "Q1"), : ]
## data    0.7
## Name: (2023, Q1), dtype: float64
df.loc[ [(2023, "Q1"), (2024, "Q3")], : ]
##              data
## year quarter
## 2023 Q1      0.70
## 2024 Q3      0.98
```

然而，在某些场景下，通过创造性地使用 `reset_index` 和 `set_index`（结合 `loc[...]` 和 `pandas.Series.isin` 等）来对层级索引进行子集划分可能会容易得多。

我们再次强调，`:` 运算符只能*直接*在方括号内使用。尽管如此，我们总是可以使用 `slice` 构造函数在任何上下文中创建切片：

```
df.loc[ (slice(None), ["Q1", "Q3"]), : ]  # :, ["Q1", "Q3"]
##              data
## year quarter
## 2023 Q1      0.70
##      Q3      0.23
## 2024 Q1      0.72
##      Q3      0.98
## 2025 Q1      0.48
##      Q3      0.34
df.loc[ (slice(None, None, -1), slice("Q2", "Q3")), : ]  # ::-1, "Q2":"Q3"
##              data
## year quarter
## 2025 Q3      0.34
##      Q2      0.39
## 2024 Q3      0.98
##      Q2      0.42
## 2023 Q3      0.23
##      Q2      0.29
```

## 10.6 数据框的进一步操作

数据框的众多作用之一是表示数值表格，以便于美观地呈现，例如，在数据分析报告或研究论文中。以下是一些有助于格式化的函数。

### 10.6.1 排序

考虑另一个示例数据集：澳大利亚维多利亚州 2018 年的年度平均空气质量数据¹。

```
air = pd.read_csv("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/air_quality_2018_means.csv",
    comment="#")
air = (
    air.
    loc[air.param_id.isin(["BPM2.5", "NO2"]), :].
    reset_index(drop=True)
)
```

我们使用 `pandas.Series.isin` 选择了两个空气质量参数，该方法确定了

¹ https://discover.data.vic.gov.au/dataset/epa-air-watch-all-sites-air-quality-hourly-averages-yearly

判断 Series 中的每个元素是否出现在给定序列中。我们也可以使用 `set_index` 和 `loc[...]` 来实现这一点。

请注意，前面的代码跨越了多行。我们需要将其用圆括号括起来以避免语法错误。或者，我们也可以在每行末尾使用反斜杠。

无论如何，以下是数据框：

```
air
##    sp_name param_id    value
## 0 Alphington BPM2.5 7.848758
## 1 Alphington NO2 9.558120
## 2 Altona North NO2 9.467912
## 3 Churchill BPM2.5 6.391230
## 4 Dandenong NO2 9.800705
## 5 Footscray BPM2.5 7.640948
## 6 Footscray NO2 10.274531
## 7 Geelong South BPM2.5 6.502762
## 8 Geelong South NO2 5.681722
## 9 Melbourne CBD BPM2.5 8.072998
## 10 Moe BPM2.5 6.427079
## 11 Morwell East BPM2.5 6.784596
## 12 Morwell South BPM2.5 6.512849
## 13 Morwell South NO2 5.124430
## 14 Traralgon BPM2.5 8.024735
## 15 Traralgon NO2 5.776333
```

**`sort_values`** 是一种便捷的方法，可以根据一个标准对行进行排序，无论是数值型还是分类型。

```
air.sort_values("value", ascending=False)
##    sp_name param_id    value
## 6 Footscray NO2 10.274531
## 4 Dandenong NO2 9.800705
## 1 Alphington NO2 9.558120
## 2 Altona North NO2 9.467912
## 9 Melbourne CBD BPM2.5 8.072998
## 14 Traralgon BPM2.5 8.024735
## 0 Alphington BPM2.5 7.848758
## 5 Footscray BPM2.5 7.640948
## 11 Morwell East BPM2.5 6.784596
## 12 Morwell South BPM2.5 6.512849
## 7 Geelong South BPM2.5 6.502762
## 10 Moe BPM2.5 6.427079
## 3 Churchill BPM2.5 6.391230
## 15 Traralgon NO2 5.776333
## 8 Geelong South NO2 5.681722
## 13 Morwell South NO2 5.124430
```

也可以考虑多个排序标准：

```
air.sort_values(["param_id", "value"], ascending=[True, False])
##          sp_name param_id     value
## 9   Melbourne CBD  BPM2.5  8.072998
## 14      Traralgon  BPM2.5  8.024735
## 0      Alphington  BPM2.5  7.848758
## 5       Footscray  BPM2.5  7.640948
## 11    Morwell East  BPM2.5  6.784596
## 12   Morwell South  BPM2.5  6.512849
## 7    Geelong South  BPM2.5  6.502762
## 10            Moe  BPM2.5  6.427079
## 3       Churchill  BPM2.5  6.391230
## 6       Footscray      NO2 10.274531
## 4      Dandenong      NO2  9.800705
## 1      Alphington      NO2  9.558120
## 2    Altona North      NO2  9.467912
## 15      Traralgon      NO2  5.776333
## 8    Geelong South      NO2  5.681722
## 13   Morwell South      NO2  5.124430
```

这里，在每个相同参数的组内，我们得到了一个按值降序排列的顺序。

**练习 10.18** 比较按 *param_id* 和 *value* 排序与先按 *value* 再按 *param_id* 排序的结果。

> **注意** (*) 遗憾的是，`DataFrame.sort_values` 默认不使用稳定排序算法。如果一个数据框先按一个标准排序，然后我们再按另一个标准重新排序，不能保证相等的观测值会按原始顺序列出：

```
(pd.read_csv("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/air_quality_2018_means.csv",
    comment="#")
    .sort_values("sp_name")
    .sort_values("param_id")
    .set_index("param_id")
    .loc[["BPM2.5", "NO2"], :]
    .reset_index())
##    param_id          sp_name     value
## 0    BPM2.5    Melbourne CBD  8.072998
## 1    BPM2.5              Moe  6.427079
## 2    BPM2.5        Footscray  7.640948
## 3    BPM2.5     Morwell East  6.784596
## 4    BPM2.5        Churchill  6.391230
## 5    BPM2.5    Morwell South  6.512849
## 6    BPM2.5        Traralgon  8.024735
## 7    BPM2.5       Alphington  7.848758
## 8    BPM2.5    Geelong South  6.502762
## 9        NO2    Morwell South  5.124430
## 10       NO2        Traralgon  5.776333
## 11       NO2    Geelong South  5.681722
## 12       NO2    Altona North  9.467912
## 13       NO2      Alphington  9.558120
## 14       NO2      Dandenong  9.800705
## 15       NO2       Footscray 10.274531
```

我们丢失了基于站点名称在两个子组中的排序。要切换到类似归并排序的方法（timsort），我们应该传递 `kind="stable"`。

```
(pd.read_csv("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/air_quality_2018_means.csv",
    comment="#")
    .sort_values("sp_name")
    .sort_values("param_id", kind="stable")  # !
    .set_index("param_id")
    .loc[["BPM2.5", "NO2"], :]
    .reset_index())
##    param_id       sp_name      value
## 0    BPM2.5    Alphington  7.848758
## 1    BPM2.5     Churchill  6.391230
## 2    BPM2.5     Footscray  7.640948
## 3    BPM2.5 Geelong South  6.502762
## 4    BPM2.5 Melbourne CBD  8.072998
## 5    BPM2.5           Moe  6.427079
## 6    BPM2.5   Morwell East  6.784596
## 7    BPM2.5 Morwell South  6.512849
## 8    BPM2.5      Traralgon  8.024735
## 9        NO2    Alphington  9.558120
## 10       NO2   Altona North  9.467912
## 11       NO2     Dandenong  9.800705
## 12       NO2     Footscray 10.274531
## 13       NO2 Geelong South  5.681722
## 14       NO2 Morwell South  5.124430
## 15       NO2      Traralgon  5.776333
```

**练习 10.19** (*) 执行相同的重排序，但仅使用 `loc[...]`、`iloc[...]` 和 `numpy.argsort`。

### 10.6.2 堆叠与解堆叠（长/高格式与宽格式）

让我们讨论一些进一步的数据框转换方法，这些方法得益于、因数据框可以拥有各种类型的列而变得有意义或成为可能。

`air` 数据集是*长*（*高*）格式。所有测量值一个接一个地*堆叠*在一起。这种形式对于数据存储非常方便，尤其是在记录的值很少但可能的水平组合很多（稀疏数据）的情况下。

然而，长格式在所有数据处理活动中可能并非最优；参见 [98]。在本书关于矩阵处理的部分，对我们来说更自然的是每行包含一个*观测值*（例如，每个测量站的数据）。

我们可以相当容易地*解堆叠* air 数据框：

```
air_wide = air.set_index(["sp_name", "param_id"]).unstack().loc[:, "value"]
air_wide
## param_id          BPM2.5        NO2
## sp_name
## Alphington      7.848758  9.558120
## Altona North          NaN  9.467912
## Churchill       6.391230        NaN
## Dandenong             NaN  9.800705
## Footscray       7.640948 10.274531
## Geelong South   6.502762  5.681722
## Melbourne CBD   8.072998        NaN
## Moe             6.427079        NaN
## Morwell East    6.784596        NaN
## Morwell South   6.512849  5.124430
## Traralgon       8.024735  5.776333
```

这就是所谓的*宽*格式。

缺失值用 NaN（非数字）表示；更多细节请参见第 15.1 节。有趣的是，我们在列（注意！）槽中得到了一个分层索引。因此，为了删除层次结构的最后一级，我们必须添加 `loc[...]` 部分。还要注意索引和列槽是有名称的。

反过来，我们可以使用 *stack* 方法：

```
air_wide.T.rename_axis(index="location", columns="param").\
    stack().rename("value").reset_index()
##     location        param     value
## 0    BPM2.5    Alphington  7.848758
## 1    BPM2.5     Churchill  6.391230
## 2    BPM2.5     Footscray  7.640948
## 3    BPM2.5 Geelong South  6.502762
## 4    BPM2.5 Melbourne CBD  8.072998
## 5    BPM2.5          Moe  6.427079
## 6    BPM2.5 Morwell East  6.784596
## 7    BPM2.5 Morwell South  6.512849
## 8    BPM2.5     Traralgon  8.024735
## 9        NO2    Alphington  9.558120
## 10       NO2 Altona North  9.467912
## 11       NO2    Dandenong  9.800705
## 12       NO2    Footscray 10.274531
## 13       NO2 Geelong South  5.681722
## 14       NO2 Morwell South  5.124430
## 15       NO2     Traralgon  5.776333
```

我们使用了数据框转置 (T) 来获得以位置为主的顺序（在这种情况下结果不那么枯燥）。缺失值现在消失了。我们不再需要它们了。尽管如此，传递 `dropna=False` 将帮助我们识别那些未提供读数的位置和参数组合。

### 10.6.3 连接（合并）

在数据库设计中，通常会对数据集进行规范化。我们这样做是为了避免信息重复以及由此产生的问题（例如，[20]）。

**示例 10.20** 空气质量参数在另一个数据框中单独描述：

```
param = pd.read_csv("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/air_quality_2018_param.csv",
    comment="#")
param = param.rename(dict(param_std_unit_of_measure="unit"), axis=1)
param
##    param_id                          param_name  unit  param_short_name
## 0       API          Airborne particle index  none  Visibility Reduction
## 1     BPM2.5  BAM  Particles < 2.5 micron  ug/m3               PM2.5
## 2        CO                  Carbon Monoxide   ppm                  CO
## 3      HPM10                   Hivol PM10  ug/m3                 NaN
## 4       NO2                  Nitrogen Dioxide   ppb                 NO2
## 5        O3                         Ozone   ppb                  O3
## 6      PM10  TEOM Particles <10micron  ug/m3                 PM10
## 7    PPM2.5              Partisol PM2.5  ug/m3                 NaN
## 8       SO2                  Sulfur Dioxide   ppb                 SO2
```

我们本可以将它们与 air 数据框一起存储，但那会浪费空间。此外，如果我们想修改某个数据点（注意，例如，BPM2.5 的 param_name 中烦人的双空格），我们就必须更新所有相关记录。

相反，我们总是可以匹配两个数据框中具有相同 param_ids 的记录，并且只在真正需要时才连接（合并）这些数据集。

让我们通过研究两个示例数据集来讨论可能的连接操作：

```
A = pd.DataFrame({
    "x": ["a0", "a1", "a2", "a3"],
    "y": ["b0", "b1", "b2", "b3"]
})
A
##    x  y
## 0  a0  b0
## 1  a1  b1
## 2  a2  b2
## 3  a3  b3
```

以及：

```python
B = pd.DataFrame({
    "x": ["a0", "a2", "a2", "a4"],
    "z": ["c0", "c1", "c2", "c3"]
})
B
##    x    z
## 0  a0   c0
## 1  a2   c1
## 2  a2   c2
## 3  a4   c3
```

它们都有一个*共同*的列，x。

*内连接（自然连接）*返回在两个数据集中都有匹配的记录：

```
pd.merge(A, B, on="x")
##    x    y    z
## 0  a0   b0   c0
## 1  a2   b2   c1
## 2  a2   b2   c2
```

*A*与*B*的*左连接*保证返回*A*中的所有记录，即使那些在*B*中没有匹配项的记录。

```
pd.merge(A, B, how="left", on="x")
##    x    y    z
## 0  a0   b0   c0
## 1  a1   b1   NaN
## 2  a2   b2   c1
## 3  a2   b2   c2
## 4  a3   b3   NaN
```

*A*与*B*的*右连接*等同于*B*与*A*的左连接：

```
pd.merge(A, B, how="right", on="x")
##    x    y    z
## 0  a0   b0   c0
## 1  a2   b2   c1
## 2  a2   b2   c2
## 3  a4   NaN  c3
```

最后，*全外连接*是左连接和右连接的集合论并集：

```
pd.merge(A, B, how="outer", on="x")
##    x    y    z
## 0  a0   b0   c0
## 1  a1   b1   NaN
## 2  a2   b2   c1
## 3  a2   b2   c2
## 4  a3   b3   NaN
## 5  a4   NaN  c3
```

练习 10.21 将 `air_quality_2018_value` 与 `air_quality_2018_point` 进行连接，然后再与 `air_quality_2018_param` 进行连接。

练习 10.22 规范化 `air_quality_2018`，使其得到前一个练习中提到的三个独立数据框（value、point 和 param）。

练习 10.23 (*) 在国家健康与营养检查调查中，每个参与者都由其序列号（SEQN）唯一标识。此标识符在许多数据集中都有提及，包括：

- `人口统计变量`
- `身体测量`
- `听力测量`
- `以及更多`。

连接几个你认为有趣的数据集。

### 10.6.4 集合论操作与去重

以下是两个完全不相交的虚构人物集合：

```
A = pd.read_csv("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/some_birth_dates1.csv",
    comment="#")
A
##                   Name  BirthDate
## 0     Paitoon Ornwimol  26.06.1958
## 1          Antónia Lata  20.05.1935
## 2    Bertoldo Mallozzi  17.08.1972
## 3      Nedeljko Bukv  19.12.1921
## 4       Micha Kitchen  17.09.1930
## 5    Mefodiy Shachar  01.10.1914
## 6        Paul Meckler  29.09.1968
## 7    Katarzyna Lasko  20.10.1971
## 8        Age Trelstad  07.03.1935
## 9  Duchanee Panomyaong  19.06.1952
```

12 https://github.com/gagolews/teaching-data/raw/master/marek/air_quality_2018_value.csv.gz
13 https://github.com/gagolews/teaching-data/raw/master/marek/air_quality_2018_point.csv
14 https://github.com/gagolews/teaching-data/raw/master/marek/air_quality_2018_param.csv
15 https://github.com/gagolews/teaching-data/raw/master/marek/air_quality_2018.csv.gz
16 https://www.cdc.gov/Nchs/Nhanes/2017-2018/P_DEMO.htm
17 https://www.cdc.gov/Nchs/Nhanes/2017-2018/P_BMX.htm
18 https://www.cdc.gov/Nchs/Nhanes/2017-2018/AUX_J.htm
19 https://www.cdc.gov/Nchs/continuousnhanes/default.aspx?BeginYear=2017

以及：

```
B = pd.read_csv("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/some_birth_dates2.csv",
    comment="#")
B
##                  Name  BirthDate
## 0  Hushang Naigamwala  25.08.1991
## 1            Zhen Wei  16.11.1975
## 2        Micha Kitchen  17.09.1930
## 3         Jodoc Alwin  16.11.1969
## 4          Igor Mazal  14.05.2004
## 5     Katarzyna Lasko  20.10.1971
## 6  Duchanee Panomyaong  19.06.1952
## 7    Mefodiy Shachar  01.10.1914
## 8        Paul Meckler  29.09.1968
## 9       Noe Tae-Woong  11.07.1970
## 10       Age Trelstad  07.03.1935
```

在这两个数据集中，都有一个分类列，其元素唯一标识每条记录（即 Name）。在关系数据库的语言中，我们称之为*主键*。在这种情况下，实现集合论操作相对容易，因为我们可以参考 `pandas.Series.isin` 方法。

首先，$A \cap B$（交集），仅包含*同时*在 $A$ 和 $B$ 中的行：

```
A.loc[A.Name.isin(B.Name), :]
##                  Name  BirthDate
## 4        Micha Kitchen  17.09.1930
## 5    Mefodiy Shachar  01.10.1914
## 6        Paul Meckler  29.09.1968
## 7     Katarzyna Lasko  20.10.1971
## 8        Age Trelstad  07.03.1935
## 9  Duchanee Panomyaong  19.06.1952
```

其次，$A \setminus B$（差集），给出所有在 $A$ 中*但不在* $B$ 中的行：

```
A.loc[~A.Name.isin(B.Name), :]
##                  Name  BirthDate
## 0     Paitoon Ornwimol  26.06.1958
## 1         Antónia Lata  20.05.1935
## 2  Bertoldo Mallozzi  17.08.1972
## 3      Nedeljko Bukv  19.12.1921
```

第三，$A \cup B$（并集），返回存在于 $A$ *或* $B$ 中的行：

```
pd.concat((A, B.loc[~B.Name.isin(A.Name), :]))
##                  Name  BirthDate
## 0     Paitoon Ornwimol  26.06.1958
## 1         Antónia Lata  20.05.1935
## 2    Bertoldo Mallozzi  17.08.1972
## 3        Nedeljko Bukv  19.12.1921
## 4         Micha Kitchen  17.09.1930
## 5       Mefodiy Shachar  01.10.1914
## 6         Paul Meckler  29.09.1968
## 7       Katarzyna Lasko  20.10.1971
## 8         Åge Trelstad  07.03.1935
## 9  Duchanee Panomyaong  19.06.1952
## 0  Hushang Naigamwala  25.08.1991
## 1            Zhen Wei  16.11.1975
## 3         Jodoc Alwin  16.11.1969
## 4          Igor Mazal  14.05.2004
## 9        Noe Tae-Woong  11.07.1970
```

以上输出中没有重复的行。

**练习 10.24** 确定 $(A \cup B) \setminus (A \cap B) = (A \setminus B) \cup (B \setminus A)$（对称差）。

**练习 10.25** ($^*$) 确定 `wine_sample1`$^{20}$ 和 `wine_sample2`$^{21}$ 数据集的并集、交集和差集，其中没有唯一标识观测值的列。提示：考虑使用 `pandas.concat` 和 `pandas.DataFrame.duplicated` 或 `pandas.DataFrame.drop_duplicates`。

### 10.6.5 ...以及（太多）更多

查看 **pandas** 包文档$^{22}$中 DataFrame 和 Series 类的方法列表，我们可以看到它们非常丰富。结合面向对象的语法，我们常常会欣赏到即使相当复杂的操作链也具有很高的可读性，例如 `data.drop_duplicates().groupby(["year", "month"]).mean().reset_index()`；参见第 12 章。

然而，这些方法可能多得超出了我们的喜好。它们的开发者过于慷慨。他们希望包含所有可能与数据分析相关的*动词*，即使它们可以通过组合 **numpy** 或 **scipy** 中 2-3 个更简单的操作来简单表达。

作为极简主义的坚定倡导者，我们宁愿避免被过多的新信息所淹没。这就是为什么本书的重点在于培养最具*可迁移性*$^{23}$的技能。我们的方法也稍微更卫生一些。我们不希望读者养成一种无望的心态，即在面对最简单的问题时也习惯于在网上查找一切。我们有大脑是有原因的。

$^{20}$ https://github.com/gagolews/teaching-data/raw/master/other/wine_sample1.csv
$^{21}$ https://github.com/gagolews/teaching-data/raw/master/other/wine_sample2.csv
$^{22}$ https://pandas.pydata.org/pandas-docs/stable/reference/index.html
$^{23}$ 这也符合一个观察，即使用 **pandas** 的 Python 并不是我们处理数据框的唯一环境；例如，基础 R 和使用 **DataFrame.jl** 的 Julia 也支持这一点。

## 10.7 练习

**练习 10.26** *数据框与矩阵有何不同？*

**练习 10.27** *Series 和 Index 对象中的 name 槽位有哪些用例？*

**练习 10.28** *`set_index` 和 `reset_index` 的目的是什么？*

**练习 10.29** *为什么学习 numpy 对于想要成为 pandas 熟练用户的人来说至关重要？*

**练习 10.30** *`iloc[...]` 和 `loc[...]` 之间有什么区别？*

**练习 10.31** *为什么不鼓励直接在 Series 或 DataFrame 对象上应用索引运算符 `[...]`？*

**练习 10.32** *index、Index 和 columns 之间有什么区别？*

**练习 10.33** *如何使用单行代码计算数据框中所有数值列的算术平均值和中位数？*

**练习 10.34** *什么是训练/测试集划分，以及如何使用 numpy 和 pandas 执行此操作？*

**练习 10.35** *堆叠和拆堆之间有什么区别？哪一个产生宽格式（相对于长格式）？*

**练习 10.36** *列举不同的数据框连接（合并）操作并解释它们的工作原理。*

**练习 10.37** *如何根据多个标准进行排序？*

**练习 10.38** *列举数据框上的基本集合论操作。*

## 11 处理分类数据

到目前为止，我们主要处理的是*定量*（数值型）数据，可以对它们进行各种数学运算，例如计算算术平均值或取其平方。当然，并非每种变换在任何情境下都有意义（例如，温度相乘——当我们说今天的温度是昨天的两倍时，这意味着什么？），但可能性仍然很多。

另一方面，*定性*数据（也称为分类数据、因子或枚举类型），例如眼睛颜色、血型或患者是否患病的标志，只取少量的唯一值。它们支持的可接受操作极其有限。也就是说，我们只能确定两个实体是否相等。

在涉及多个特征的数据集中（第12章），分类变量常用于观测*分组*（例如，以便我们可以计算每个年龄段马拉松选手的最佳和平均成绩，或分别绘制男性和女性完赛时间的箱线图）。此外，它们也可以作为统计分类任务中的目标变量（例如，以便我们可以确定一封电子邮件是“垃圾邮件”还是“非垃圾邮件”）。

### 11.1 表示和生成分类数据

表示具有 $l$ 个不同水平 $\{L_1, L_2, \dots, L_l\}$ 的分类变量的常见方式是将其存储为：

-   字符串向量，
-   介于0（包含）和 $l$（不包含$^1$）之间的整数向量。

这两种表示方式可以轻松互换。

对于 $l = 2$（二元数据），另一种方便的表示方式是使用逻辑向量。这可以扩展为所谓的独热编码表示，使用长度为 $l$ 的逻辑向量。

> $^1$ 这与长度为 $l$ 的数组的可能索引一致。在其他一些语言中，例如R，我们会使用介于1和 $l$（包含）之间的整数。尽管如此，数据集创建者可以自由地以任何他们想要的方式编码标签。例如，NHANES中的DMDBORN4有：1（出生在美国50个州或华盛顿特区），2（其他），77（拒绝回答），和99（不知道）。

考虑前16名马拉松选手原始国籍的数据（第37届PZU华沙马拉松数据集）：

```
marathon = pd.read_csv("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/37_pzu_warsaw_marathon_simplified.csv",
    comment="#")
cntrs = np.array(marathon.country, dtype="str")
cntrs16 = cntrs[:16]
cntrs16
## array(['KE', 'KE', 'KE', 'ET', 'KE', 'KE', 'ET', 'MA', 'PL', 'PL', 'IL',
##        'PL', 'KE', 'KE', 'PL', 'PL'], dtype='<U2')
```

这些是编码为字符串的ISO 3166两位国家代码（注意 `dtype="str"` 参数）。

调用 `pandas.unique` 可以确定不同类别的集合：

```
cat_cntrs16 = pd.unique(cntrs16)
cat_cntrs16
## array(['KE', 'ET', 'MA', 'PL', 'IL'], dtype='<U2')
```

因此，`cntrs16` 是一个长度为 $n = 16$（`len(cntrs16)`）的分类向量，其数据取 $l = 5$ 个不同水平（`len(cat_cntrs16)`）之一。

> **注意** 我们也可以使用 `numpy.unique`（第5.5.3节），但它会按字典顺序对唯一值进行排序。换句话说，它们*不会*按出现顺序列出。

#### 11.1.1 编码和解码因子

要使用一组连续的非负整数*编码*标签向量，我们可以调用 `pandas.factorize`：

```
codes_cntrs16, cat_cntrs16 = pd.factorize(cntrs16)  # sort=False
cat_cntrs16
## array(['KE', 'ET', 'MA', 'PL', 'IL'], dtype='<U2')
codes_cntrs16
## array([0, 0, 0, 1, 0, 0, 1, 2, 3, 3, 4, 3, 0, 0, 3, 3])
```

代码序列0, 0, 0, 1, ... 对应于 `cat_cntrs16` 中的第一个、第一个、第一个、第二个、... 水平，即肯尼亚、肯尼亚、肯尼亚、埃塞俄比亚、...

> **重要** 当我们使用数字代码表示分类数据时，可以引入未出现的水平。此类信息可能有用，例如，我们可以明确指出前16名中没有来自澳大利亚的选手。

尽管我们可以使用一组整数来*表示*分类变量，但这并不意味着它们变成了定量类型的实例。对其进行算术运算实际上没有意义。

介于0（包含）和5（不包含）之间的值可用于索引给定的长度为 $l = 5$ 的数组。因此，要*解码*我们的因子，我们可以调用：

```
cat_cntrs16[codes_cntrs16]
## array(['KE', 'KE', 'KE', 'ET', 'KE', 'KE', 'ET', 'MA', 'PL', 'PL', 'IL',
##        'PL', 'KE', 'KE', 'PL', 'PL'], dtype='<U2')
```

我们现在可以使用任何其他标签集：

```
np.array(["Kenya", "Ethiopia", "Morocco", "Poland", "Israel"])[codes_cntrs16]
## array(['Kenya', 'Kenya', 'Kenya', 'Ethiopia', 'Kenya', 'Kenya',
##        'Ethiopia', 'Morocco', 'Poland', 'Poland', 'Israel', 'Poland',
##        'Kenya', 'Kenya', 'Poland', 'Poland'], dtype='<U8')
```

这是分类变量*重新标记*的一个实例。

**练习 11.1** (**) 这里有一种重新编码变量的方法，即改变标签顺序并置换数字代码：

```
new_codes = np.array([3, 0, 2, 4, 1])  # 标签的一个示例置换
new_cat_cntrs16 = cat_cntrs16[new_codes]
new_cat_cntrs16
## array(['PL', 'KE', 'MA', 'IL', 'ET'], dtype='<U2')
```

然后我们利用这样一个事实：对表示置换的向量应用 *numpy.argsort* 可以确定其逆置换：

```
new_codes_cntrs16 = np.argsort(new_codes)[codes_cntrs16]
new_codes_cntrs16
## array([1, 1, 1, 4, 1, 1, 4, 2, 0, 0, 3, 0, 1, 1, 0, 0])
```

验证：

```
np.all(cntrs16 == new_cat_cntrs16[new_codes_cntrs16])
## True
```

**练习 11.2** (**) 确定 *cntrs16* 中唯一值的集合，按出现顺序（而非字典顺序排序），但不使用 *pandas.unique* 或 *pandas.factorize*。然后，使用此水平集对 *cntrs16* 进行编码。

提示：查看 *numpy.unique* 的 *return_index* 参数和 *numpy.searchsorted*。

此外，**pandas** 包含$^2$ 一个用于存储分类数据的特殊数据类型。也就是说，我们可以写：

$^2$ https://pandas.pydata.org/pandas-docs/stable/user_guide/categorical.html

```
cntrs16_series = pd.Series(cntrs16, dtype="category")
```

或者，等价地：

```
cntrs16_series = pd.Series(cntrs16).astype("category")
```

这两者都生成一个Series对象，其显示方式就像使用字符串标签表示一样：

```
cntrs16_series.head()  # 预览
## 0    KE
## 1    KE
## 2    KE
## 3    ET
## 4    KE
## dtype: category
## Categories (5, object): ['ET', 'IL', 'KE', 'MA', 'PL']
```

相反，它使用上述数字表示进行编码：

```
np.array(cntrs16_series.cat.codes)
## array([2, 2, 2, 0, 2, 2, 0, 3, 4, 4, 1, 4, 2, 2, 4, 4], dtype=int8)
cntrs16_series.cat.categories
## Index(['ET', 'IL', 'KE', 'MA', 'PL'], dtype='object')
```

这次标签按字典顺序排序。

大多数时候，我们将分类数据作为普通字符串存储在数据框中，除非需要即时重新标记：

```
(marathon.iloc[:16, :].country.astype("category")
    .cat.reorder_categories(
        ["KE", "IL", "MA", "ET", "PL"]
    )
    .cat.rename_categories(
        ["Kenya", "Israel", "Morocco", "Ethiopia", "Poland"]
    ).astype("str")
).head()
## 0        Kenya
## 1        Kenya
## 2        Kenya
## 3    Ethiopia
## 4        Kenya
## Name: country, dtype: object
```

#### 11.1.2 二元数据作为逻辑和概率向量

二元数据是定性设置的一种特殊情况，其中我们只有 $l = 2$ 个类别。例如：

-   0，例如，健康/失败/关闭/非垃圾邮件/缺席/...），
-   1，例如，患病/成功/开启/垃圾邮件/出席/...）。

通常，*有趣*或*值得注意*的类别用1表示。

> **重要** 将逻辑值转换为数值时，`False` 变为0，`True` 变为1。反过来，0转换为 `False`，其他任何值（包括-0.326）转换为 `True`。

因此，我们可能等价地使用逻辑数组而不是处理0和1的向量。例如：

```
np.array([True, False, True, True, False]).astype(int)
## array([1, 0, 1, 1, 0])
```

反过来：

```
np.array([-2, -0.326, -0.000001, 0.0, 0.1, 1, 7643]).astype(bool)
## array([ True, True, True, False, True, True, True])
```

或者，等价地：

```
np.array([-2, -0.326, -0.000001, 0.0, 0.1, 1, 7643]) != 0
## array([ True, True, True, False, True, True, True])
```

> **重要** 使用概率向量并不罕见，其中第 *i* 个元素，例如 p[i]，表示观测值属于类别1的可能性。因此，属于类别0的概率是 1-p[i]。在我们更愿意处理*明确*类别的情况下，我们可以简单地应用转换 (p>=0.5) 来获得逻辑向量。

> **练习 11.3** 给定一个数值向量 *x*，创建一个与 *x* 长度相同的向量，其第 *i* 个元素在 *x*[i] 属于单位区间时等于“yes”，否则等于“no”。使用 *numpy.where*，它可以作为 *if* 语句的向量化版本。

#### 11.1.3 独热编码 (*)

设 *x* 是一个包含 *n* 个整数标签的向量，标签取值于 {0,..., *l* - 1}。其*独热编码*版本是一个形状为 *n* x *l* 的0/1（或等价地，逻辑）矩阵 **R**，使得当且仅当 *x*<sub>*i*</sub> = *j* 时，*r*<sub>*i,j*</sub> = 1。

例如，如果 *x* = (0, 1, 2, 1) 且 *l* = 4，则：

![](img/b42e1a7cd7379b89aa232eff22c40592_280_0.png)

可以很容易地验证，每一行由且仅由一个1组成（1的数量每行一个1。这种表示方法在通过$l$个二元分类器解决多分类问题时是足够的。例如，如果菜单上有*火腿*、*培根*和*热狗*，那么*火腿*被编码为(1, 0, 0)，即：是-火腿，否-培根，否-热狗。我们可以构建三个二元分类器，每个分类器专门负责识别一种特定的食物。

**示例 11.4** *编写一个函数，将给定的字符字符串表示的类别向量进行独热编码。*

**示例 11.5** *编写一个函数，解码一个独热编码矩阵。*

**示例 11.6** ($^*$) *我们也可以处理像$\mathbf{P} \in [0, 1]^{n \times l}$这样的矩阵，其中$p_{i,j}$表示第$i$个对象属于第$j$类的概率。给定一个这样的示例矩阵，验证每行的概率之和为1（允许微小的数值误差）。然后，通过选择每行中的最大元素来解码这样的矩阵。*

#### 11.1.4 数值数据的分箱（重访）

数值数据可以通过分箱（量化）转换为类别数据。尽管这会导致信息损失，但它可能带来一些新的可能性。事实上，我们在第4章绘制所有直方图时就需要分箱。此外，报告每个箱中的观测计数而不是原始数据，使我们能够将它们包含在打印报告中（以表格形式）。

> **注意** 我们是开放性和透明度的坚定支持者。因此，我们始终鼓励所有实体（政府、大学、非营利组织、公司等）在某种开放数据许可条款下共享其数据集的原始、完整版本。这是为了便于公众审查，并充分利用它们可能为社区带来的利益。

当然，有时共享未经处理的信息可能会侵犯主体的隐私。在这种情况下，以分箱形式传达它们可能是值得的。

> **注意** 四舍五入是一种分箱。特别是，`numpy.round`会四舍五入到最近的十分位、百分位……以及十位、百位……。如果数据本身就不精确，而我们不想给人造成相反的印象，这很有用。尽管如此，四舍五入很容易引入重复的观测值，这本身就有问题；参见第5.5.3节。

考虑16个最佳马拉松完赛时间（以分钟计）：

```python
mins = np.array(marathon.mins)
mins16 = mins[:16]
mins16
```

```
## array([129.32, 130.75, 130.97, 134.17, 134.68, 135.97, 139.88, 143.2 ,
##        145.22, 145.92, 146.83, 147.8 , 149.65, 149.88, 152.65, 152.88])
```

**numpy.searchsorted** 可以确定 `mins` 中每个值所在的区间。

```python
bins = [130, 140, 150]
codes_mins16 = np.searchsorted(bins, mins16)
codes_mins16
```

```
## array([0, 1, 1, 1, 1, 1, 1, 2, 2, 2, 2, 2, 2, 3, 3])
```

默认情况下，区间的形式为 (a, b]（不包括a，包括b）。代码0对应于小于第一个箱边界的值，而代码3表示大于或等于最后一个边界的项目。

**pandas.cut** 为我们提供了相同分箱方法的另一个接口。它返回一个dtype="category"的类向量对象，带有自动生成的非常易读的标签（并且是有序的；参见第11.4.7节）：

```python
cut_mins16 = pd.Series(pd.cut(mins16, [-np.inf, 130, 140, 150, np.inf]))
cut_mins16.iloc[ [0, 1, 6, 7, 13, 14, 15] ].astype("str")  # 预览
```

```
## 0       (-inf, 130.0]
## 1      (130.0, 140.0]
## 6      (130.0, 140.0]
## 7      (140.0, 150.0]
## 13     (140.0, 150.0]
## 14      (150.0, inf]
## 15      (150.0, inf]
## dtype: object
```

```python
cut_mins16.cat.categories.astype("str")
```

```
## Index(['(-inf, 130.0]', '(130.0, 140.0]', '(140.0, 150.0]',
##        '(150.0, inf]'],
##       dtype='object')
```

**示例 11.7** (*) 我们可以手动创建一组对应的类别，例如，如下所示：

```python
bins2 = np.r_[-np.inf, bins, np.inf]
np.array(
    [f"({bins2[i]}, {bins2[i+1]}]" for i in range(len(bins2)-1)]
)
```

```
## array(['(-inf, 130.0]', '(130.0, 140.0]', '(140.0, 150.0]',
##        '(150.0, inf]'], dtype='<U14')
```

**练习 11.8** (*) 查看 **numpy.histogram_bin_edges** 函数，它尝试根据一些简单的启发式方法确定一些信息丰富的区间边界。回想一下，**numpy.linspace** 和 **numpy.geomspace** 可以分别用于在线性尺度和对数尺度上生成等距的箱边界。

#### 11.1.5 生成伪随机标签

`numpy.random.choice` 创建一个伪随机样本，其中类别以给定的概率被选中：

```python
np.random.seed(123)
np.random.choice(
    a=["spam", "bacon", "eggs", "tempeh"],
    p=[0.7, 0.1, 0.15, 0.05],
    replace=True,
    size=16
)
```

```
## array(['spam', 'spam', 'spam', 'spam', 'bacon', 'spam', 'tempeh', 'spam',
##        'spam', 'spam', 'spam', 'bacon', 'spam', 'spam', 'spam', 'bacon'],
##       dtype='<U6')
```

如果我们生成一个足够长的向量，我们期望“spam”出现的概率大约为70%，“tempeh”被抽中的概率为5%，依此类推。

### 11.2 频率分布

#### 11.2.1 计数

`pandas.Series.value_counts` 创建一个频率表，形式为一个带有可读索引（元素标签）的Series对象：

```python
pd.Series(cntrs16).value_counts()  # sort=True, ascending=False
```

```
## KE    7
## PL    5
## ET    2
## MA    1
## IL    1
## Name: count, dtype: int64
```

默认情况下，数据按计数降序排列。
如果我们已经有一个介于0和l - 1之间的整数代码数组，`numpy.bincount` 将返回每个代码在其中出现的次数。

```python
counts_cntrs16 = np.bincount(codes_cntrs16)
counts_cntrs16
```

```
## array([7, 2, 1, 5, 1])
```

计数向量可以很容易地转换为比例（分数）向量或百分比（如果我们乘以100）：

```python
counts_cntrs16 / np.sum(counts_cntrs16) * 100
```

```
## array([43.75, 12.5 ,  6.25, 31.25,  6.25])
```

几乎31.25%的顶尖跑者来自波兰（毕竟这场马拉松是在华沙举行的……）。

**练习 11.9** 使用 *numpy.argsort*，将 *counts_cntrs16* 与 *cat_cntrs16* 中对应的项目一起按升序排序。

#### 11.2.2 双向列联表：因子组合

一些数据集可能包含许多类别列，每列可能具有不同的水平。现在让我们考虑马拉松数据集中的所有跑者：

```python
marathon.loc[:, "age"] = marathon.category.str.slice(1)  # 前两个字符
marathon.loc[marathon.age >= "60", "age"] = "60+"  # 70岁以上的跑者不够多
marathon = marathon.loc[:, ["sex", "age", "country"]]
marathon.head()
```

```
##    sex age country
## 0   M  20      KE
## 1   M  20      KE
## 2   M  20      KE
## 3   M  20      ET
## 4   M  30      KE
```

这三列是：性别、年龄（以10年为区间）和国家。当然，我们可以单独分析每列的数据分布，但我们将其留作练习。相反，我们注意到，当我们研究不同变量水平的*组合*时，也可能出现一些有趣的模式。

以下是性别和年龄变量的水平：

```python
pd.unique(marathon.sex)
```

```
## array(['M', 'F'], dtype=object)
```

```python
pd.unique(marathon.age)
```

```
## array(['20', '30', '50', '40', '60+'], dtype=object)
```

我们有2 · 5 = 10种组合。我们可以使用 **pandas.DataFrame.value_counts** 来确定每个二维水平上的观测数量：

```python
counts2 = marathon.loc[:, ["sex", "age"]].value_counts()
counts2
```

```
## sex  age
## M    30     2200
##      40     1708
##      20      879
##      50      541
## F    30      449
##      40      262
##      20      240
## M    60+     170
## F    50       43
##      60+      19
## Name: count, dtype: int64
```

这些可以转换为一个双向*列联表*，这是一个矩阵，给出了两个因子中每对值的出现次数：

```python
V = counts2.unstack(fill_value=0)
V
```

```
## age  20   30    40   50  60+
## sex
## F    240  449   262   43   19
## M    879  2200  1708  541  170
```

例如，在马拉松跑者中有19名年龄至少60岁的女性。非常好。

*边际*（一维）频率分布可以通过计算V的行和与列和来重新创建：

```python
np.sum(V, axis=1)
```

```
## sex
## F    1013
## M    5498
## dtype: int64
```

```python
np.sum(V, axis=0)
```

```
## age
## 20     1119
## 30     2649
## 40     1970
## 50      584
## 60+     189
## dtype: int64
```

#### 11.2.3 更多因子的组合

`pandas.DataFrame.value_counts` 也可以用于两个以上类别变量的组合：

```python
counts3 = (marathon
    .loc[
        marathon.country.isin(["PL", "UA", "SK"]),
        ["country", "sex", "age"]
    ]
    .value_counts()
)
```

.rename("count")
.reset_index()
)
counts3
##    country sex age count
## 0       PL   M  30  2081
## 1       PL   M  40  1593
## 2       PL   M  20   824
## 3       PL   M  50   475
## 4       PL   F  30   422
## 5       PL   F  40   248
## 6       PL   F  20   222
## 7       PL   M  60+  134
## 8       PL   F  50    26
## 9       PL   F  60+    8
## 10      UA   M  20     8
## 11      UA   M  30     8
## 12      UA   M  50     3
## 13      UA   F  30     2
## 14      UA   M  40     2
## 15      SK   F  50     1
## 16      SK   M  40     1
## 17      SK   M  60+    1

显示格式为*长*格式（参见第10.6.2节），因为我们无法很好地打印三维数组。然而，出于美观考虑，我们总是可以部分地取消数据集的堆叠：

```
counts3.set_index(["country", "sex", "age"]).unstack()
##              count
## age            20     30     40     50    60+
## country sex
## PL      F    222.0  422.0  248.0   26.0    8.0
##         M    824.0 2081.0 1593.0  475.0  134.0
## SK      F      NaN    NaN    NaN    1.0    NaN
##         M      NaN    NaN    1.0    NaN    1.0
## UA      F      NaN    2.0    NaN    NaN    NaN
##         M      8.0    8.0    2.0    3.0    NaN
```

让我们再次欣赏数据框概念的多功能性。我们不仅可以表示待研究的数据（每行一个观测值，变量可能具有混合类型），还可以存储此类分析的结果（格式整齐的表格）。

### 11.3 可视化因子

可视化分类数据的方法绝非引人入胜（除非我们将其用作更复杂数据集中的分组变量，但这是我们在第12章中涵盖的主题）。

#### 11.3.1 条形图

示例数据：

```
x = (marathon.age.astype("category")
    .cat.reorder_categories(["20", "30", "40", "50", "60+"])
    .value_counts(sort=False)
)
x
## age
## 20     1119
## 30     2649
## 40     1970
## 50      584
## 60+     189
## Name: count, dtype: int64
```

条形图不言自明，因此在大多数情况下都能奏效；参见图11.1。

```
ind = np.arange(len(x))  # 0, 1, 2, 3, 4
plt.bar(ind, height=x, color="lightgray", edgecolor="black", alpha=0.8)
plt.xticks(ind, x.index)
plt.show()
```

`ind`向量给出了条形的x坐标；这里是连续整数。通过调用`matplotlib.pyplot.xticks`，我们为它们分配了可读的标签。

**练习11.10** *绘制五个最常见的外国（即不包括波兰）马拉松运动员原始所在地的条形图。添加一个代表“所有其他国家”的条形。描绘百分比而非计数，以便条形总高度为100%。为每个条形分配不同的颜色。*

条形图是可视化计数的多功能工具，在双变量情况下也是如此；参见图11.2。现在让我们使用名为`seaborn`[96]（由Michael Waskom编写）的统计数据可视化包提供的`matplotlib.pyplot.bar`的便捷包装器。

![](img/b42e1a7cd7379b89aa232eff22c40592_288_0.png)

图11.1. 跑步者的年龄类别。

```
python
import seaborn as sns
v = (marathon.loc[:, ["sex", "age"]].value_counts(sort=False)
     .rename("count").reset_index()
)
sns.barplot(x="age", hue="sex", y="count", data=v)
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_288_1.png)

图11.2. 按年龄类别和性别划分的跑步者数量。

**注意** 通常的做法是调用**seaborn**的一个函数，然后执行一系列额外的**matplotlib**调用来调整显示细节。我们应该记住，前者使用后者来实现其目标，而不是相反。**seaborn**对于绘制分组数据特别方便。

**练习11.11** (*) *使用`matplotlib.pyplot.bar`绘制类似的图表。*

**练习11.12** (**) *创建一个类似于图11.3的堆叠条形图，其中我们有水平条形，数据已归一化，使得每个性别的总和为100%。*

![](img/b42e1a7cd7379b89aa232eff22c40592_289_0.png)

图11.3. 堆叠条形图示例：所有跑步者中不同性别的年龄分布。

#### 11.3.2 政治营销与统计

即使是像条形图这样简单的图表也可以被操纵。在2020年波兰举行的总统选举第二轮中，安杰伊·杜达击败了拉法乌·特扎斯科夫斯基。图11.4给出了亲政府媒体可能公布的官方结果：

```
python
plt.bar([1, 2], height=[51.03, 48.97], width=0.25,
        color="lightgray", edgecolor="black", alpha=0.8)
plt.xticks([1, 2], ["Duda", "Trzaskowski"])
plt.ylabel("%")
plt.xlim(0, 3)
plt.ylim(48.9, 51.1)
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_290_0.png)

图11.4. 如此伟大的胜利！等等...看看y轴的刻度线...

另一个媒体集团可能会像图11.5那样报道：

```
plt.bar([1, 2], height=[51.03, 48.97], width=0.25,
        color="lightgray", edgecolor="black", alpha=0.8)
plt.xticks([1, 2], ["Duda", "Trzaskowski"])
plt.ylabel("%")
plt.xlim(0, 3)
plt.ylim(0, 250)
plt.yticks([0, 100])
plt.show()
```

> **重要** 我们必须始终阅读轴刻度线。此外，在绘制条形图时，我们绝不能欺骗读者，因为这是不道德的；参见规则#9。更多关于统计欺骗的问题，例如在[95]中探讨。

#### 11.3.3 .

我们绝对不会讨论臭名昭著的饼图，因为它们在数据分析中的使用长期以来一直受到广泛批评（很难判断其扇形面积的比例）。不要画它们。永远不要。早上好。

![](img/b42e1a7cd7379b89aa232eff22c40592_291_0.png)

#### 11.3.4 帕累托图 (*)

通常，大多数事件的发生（通常为70-90%）仅由少数几个原因（10-30%）引起。这就是*帕累托原则*（80%对20%是一个经常被引用的经验法则）。

**示例11.13** *第6章使用帕累托分布对美国城市人口数据集进行了建模（同一个帕累托，但一个不同但相关的数学对象）。我们发现只有约14%的定居点（那些拥有10,000或更多居民的定居点）居住着多达84%的人口。因此，我们可以说这个数据领域遵循帕累托法则。*

这是澳大利亚新南威尔士州临床卓越委员会编制的数据集⁴，列出了最常见的用药错误原因：

```
cat_med = np.array([
    "Unauthorised drug", "Wrong IV rate", "Wrong patient", "Dose missed",
    "Underdose", "Wrong calculation","Wrong route", "Wrong drug",
    "Wrong time", "Technique error", "Duplicated drugs", "Overdose"
])
counts_med = np.array([1, 4, 53, 92, 7, 16, 27, 76, 83, 3, 9, 59])
np.sum(counts_med)  # total number of medication errors
## 430
```

让我们按计数降序显示数据集：

```
med = pd.Series(counts_med, index=cat_med).sort_values(ascending=False)
med
```

（接上页）

```
## Dose missed          92
## Wrong time           83
## Wrong drug           76
## Overdose             59
## Wrong patient        53
## Wrong route          27
## Wrong calculation    16
## Duplicated drugs      9
## Underdose             7
## Wrong IV rate         4
## Technique error       3
## Unauthorised drug     1
## dtype: int64
```

帕累托图有助于可视化那些帕累托原则可能成立（至少近似成立）的数据集。它们包括带有额外内容的条形图：

- 条形按降序排列，
- 添加了累积百分比曲线。

绘制帕累托图有点棘手，因为它涉及使用两个不同的Y轴（通常，微调图形和研究**matplotlib**包的手册留作练习。）

```
x = np.arange(len(med))  # 0, 1, 2, ...
p = 100.0*med/np.sum(med)  # percentages

fig, ax1 = plt.subplots()
ax1.set_xticks(x-0.5, med.index, rotation=60)
ax1.set_ylabel("%")
ax1.bar(x, height=p, color="lightgray", edgecolor="black")

ax2 = ax1.twinx()  # creates a new coordinate system with a shared x-axis
ax2.plot(x, np.cumsum(p), "ro-")
ax2.grid(visible=False)
ax2.set_ylabel("cumulative %")

fig.tight_layout()
plt.show()
```

图11.6显示，前五个原因（不到40%）对应于约85%的用药错误。更准确地说，累积概率为：

```
med.cumsum()/np.sum(med)
## Dose missed          0.213953
## Wrong time           0.406977
## Wrong drug           0.583721
## Overdose             0.720930
```

（接下页）

#### 11.3.5 热力图

双向列联表可以通过热力图来描绘，其中每个计数会影响对应单元格的颜色强度；参见图11.7。

```python
V = marathon.loc[:, ["sex", "age"]].value_counts().unstack(fill_value=0)
sns.heatmap(V, annot=True, fmt="d", cmap=plt.colormaps.get_cmap("copper"))
plt.show()
```

作为练习，请使用 `matplotlib.pyplot.imshow` 绘制一个类似的热力图。

### 11.4 聚合与比较因子

#### 11.4.1 众数

对于分类数据，我们唯一可以依赖的操作是计数。

```python
counts = marathon.country.value_counts()
counts.head()
## country
## PL    6033
## GB      71
## DE      38
## FR      33
## SE      30
## Name: count, dtype: int64
```

因此，就定性数据聚合而言，我们剩下的就是*众数*，即出现频率最高的值。

```python
counts.index[0]  # counts are sorted
## 'PL'
```

> **重要提示** 众数可能是不明确的。

事实证明，在最快的22名跑者（一个很整的数字）中，肯尼亚和波兰并列——两者都符合我们对众数的定义：

```python
counts = marathon.country.iloc[:22].value_counts()
counts
## country
## KE    7
## PL    7
## ET    3
## IL    3
## MA    1
## MD    1
## Name: count, dtype: int64
```

为避免任何偏差，最好报告所有潜在的众数候选者：

```python
counts.loc[counts == counts.max()].index
## Index(['KE', 'PL'], dtype='object', name='country')
```

但如果需要一个值，我们可以随机选择一个（调用 `numpy.random.choice`）。

#### 11.4.2 二元数据作为逻辑向量

回想一下，我们习惯于将二元数据表示为逻辑向量，或者等价地，表示为0和1的向量。

逻辑向量上最有用的算术运算可能是求和。例如：

```python
np.sum(marathon.country == "PL")
## 6033
```

这给出了等于"PL"的元素数量，因为0和1的和等于序列中1的数量。注意，`(country == "PL")` 是一个逻辑向量，它表示一个二元分类变量，其水平为：非波兰（False）和波兰（True）。

如果我们将前面的结果除以向量的长度，我们将得到比例：

```python
np.mean(marathon.country == "PL")
## 0.9265857779142989
```

大约93%的跑者来自波兰。由于这大于0.5，"PL"绝对是众数。

**练习 11.14** *将 numpy.all、numpy.any、numpy.min、numpy.max、numpy.cumsum 和 numpy.cumprod 应用于逻辑向量时，它们的含义是什么？*

> 注意 (**) 拥有0/1（或零/非零）与 False/True 的对应关系，使我们能够使用整数算术执行一些逻辑运算。在数学中，0是乘法的零元和加法的单位元，而1是乘法的单位元。特别地，假设 p 和 q 是逻辑值，a 和 b 是数值，我们有以下结论：

- p+q != 0 意味着至少有一个值为 True，而 p+q == 0 当且仅当两者都为 False；
- 更一般地，如果两个元素都为 True，则 p+q == 2；如果只有一个为 True（我们称之为异或，XOR），则 p+q == 1；如果两者都为 False，则 p+q == 0；
- p*q != 0 意味着两个值都为 True，而 p*q == 0 在至少一个为 False 时成立；
- 1-p 对应于 p 的否定（将1变为0，0变为1）；
- p*a + (1-p)*b 在 p 为 True 时等于 a，否则等于 b。

#### 11.4.3 皮尔逊卡方检验 (*)

第6.2.3节描述的柯尔莫哥洛夫-斯米尔诺夫检验用于验证给定样本是否与假设的连续分布有显著差异，即它适用于数值数据。

对于分箱/分类数据，我们可以使用卡尔·皮尔逊在1900年开发的经典且易于理解的检验。它旨在判断观测比例 p̂₁, ..., p̂ₗ 与理论比例 p₁, ..., pₗ 之间的差异是否显著过大：

```
H₀ : p̂ᵢ = pᵢ for all i = 1, ..., l (null hypothesis)
H₁ : p̂ᵢ ≠ pᵢ for some i = 1, ..., l (alternative hypothesis)
```

拥有这样的检验是有益的，例如，当我们手头的数据基于小规模调查，而这些调查旨在估计更大群体中可能发生的情况时。

回到第11.3.2节的政治例子，事实表明，其中一项选前民意调查显示，在 n = 1017 人中，有 c = 516 人会投票给第一位候选人。我们有 p̂₁ = 50.74%（杜达）和 p̂₂ = 49.26%（特扎斯科夫斯基）。如果我们想检验观测比例是否彼此显著不同，我们可以将它们与理论分布 $p_1 = 50\%$ 和 $p_2 = 50\%$ 进行检验，该分布表明竞争者之间势均力敌（在抽样误差范围内）。

一个自然的检验统计量基于相对平方差：

$$\hat{T} = n \sum_{i=1}^{l} \frac{(\hat{p}_i - p_i)^2}{p_i}.$$

```python
c, n = 516, 1017
p_observed = np.array([c, n-c]) / n
p_expected = np.array([0.5, 0.5])
T = n * np.sum( (p_observed-p_expected)**2 / p_expected )
T
## 0.2212389380530986
```

类似于第6.2.3节中的连续情况，如果满足以下条件，我们拒绝原假设：

$$\hat{T} \geq K.$$

临界值 $K$ 基于以下事实计算：如果原假设成立，$\hat{T}$ 服从自由度为 $l-1$ 的 $\chi^2$（卡方，因此得名）分布，参见 `scipy.stats.chi2`。

因此，我们需要查询理论分位数函数，以确定在99.9%的试验中（在原假设下）不会超过的检验统计量：

```python
alpha = 0.001  # significance level
scipy.stats.chi2.ppf(1-alpha, len(p_observed)-1)
## 10.827566170662733
```

由于 $\hat{T} < K$（因为 0.22 < 10.83），我们不能认为两个比例有显著差异。换句话说，这项民意调查没有（在0.1%的显著性水平下）表明任何一位候选人是明确的赢家。

**练习 11.15** *假设 $n = 1017$，确定最小的 $c$，即声称会投票给杜达的受访者数量，使得原假设被拒绝。*

#### 11.4.4 双样本皮尔逊卡方检验 (*)

让我们考虑图11.3中描绘的数据，并检验跑者的年龄分布在男性和女性之间是否存在显著差异。

```python
V = marathon.loc[:, ["sex", "age"]].value_counts().unstack(fill_value=0)
c1, c2 = np.array(V)  # the first row, the second row
c1  # women
## array([240, 449, 262,  43,  19])
c2  # men
## array([ 879, 2200, 1708,  541,  170])
```

有 $l = 5$ 个年龄类别。首先，用 $n'$ 和 $n''$ 表示两组中的观测总数。

```python
n1 = c1.sum()
n2 = c2.sum()
n1, n2
## (1013, 5498)
```

第一组（女性）的观测比例，记为 $\hat{p}'_1, \dots, \hat{p}'_l$，分别为：

```python
p1 = c1/n1
p1
## array([0.23692004, 0.44323791, 0.25863771, 0.04244817, 0.01875617])
```

以下是第二组（男性）的比例，$\hat{p}''_1, \dots, \hat{p}''_l$：

```python
p2 = c2/n2
p2
## array([0.15987632, 0.40014551, 0.31065842, 0.09839942, 0.03092033])
```

我们想验证相应的比例是否相等（在一定的抽样误差范围内）：

> $$\begin{cases} H_0 : & \hat{p}'_i = \hat{p}''_i \text{ for all } i = 1, \dots, l & (\text{null hypothesis}) \\ H_1 : & \hat{p}'_i \neq \hat{p}''_i \text{ for some } i = 1, \dots, l & (\text{alternative hypothesis}) \end{cases}$$

换句话说，我们想确定两组中的分类数据是否来自相同的离散概率分布。

取估计的期望比例：

> $$\bar{p}_i = \frac{n' \hat{p}'_i + n'' \hat{p}''_i}{n' + n''},$$

对于所有 $i = 1, \dots, l$，这次的检验统计量等于：

> $$\hat{T} = n' \sum_{i=1}^{l} \frac{(\hat{p}'_i - \bar{p}_i)^2}{\bar{p}_i} + n'' \sum_{i=1}^{l} \frac{(\hat{p}''_i - \bar{p}_i)^2}{\bar{p}_i},$$

这是对前一小节中单样本主题的一个变体。

```python
pp = (n1*p1+n2*p2)/(n1+n2)
T = n1 * np.sum( (p1-pp)**2 / pp ) + n2 * np.sum( (p2-pp)**2 / pp )
T
## 75.31373854741857
```

可以证明，如果原假设成立，检验统计量*近似*服从自由度为 $l - 1$ 的 $\chi^2$ 分布$^6$。临界值 $K$ 等于：

#### 11.4.5 衡量关联性 (*)

让我们以澳大利亚统计局2018年全国健康调查$^7$数据为例，该数据展示了某些疾病的患病率随年龄变化的情况。以下是提取出的列联表：

```python
l = [
    ["Arthritis", "Asthma", "Back problems", "Cancer (malignant neoplasms)",
     "Chronic obstructive pulmonary disease", "Diabetes mellitus",
     "Heart, stroke and vascular disease", "Kidney disease",
     "Mental and behavioural conditions", "Osteoporosis"],
    ["15-44", "45-64", "65+"]
]
C = 1000*np.array([
    [ 360.2,     1489.0,     1772.2],
    [1069.7,      741.9,      433.7],
    [1469.6,     1513.3,      955.3],
    [  28.1,      162.7,      237.5],
    [ 103.8,      207.0,      251.9],
    [ 135.4,      427.3,      607.7],
    [  94.0,      344.4,      716.0],
    [  29.6,       67.7,      123.3],
    [2218.9,     1390.6,      725.0],
    [  36.1,      312.3,      564.7],
]).astype(int)
pd.DataFrame(C, index=l[0], columns=l[1])
```

| | 15-44 | 45-64 | 65+ |
|---|---|---|---|
| 关节炎 | 360000 | 1489000 | 1772000 |
| 哮喘 | 1069000 | 741000 | 433000 |
| 背部问题 | 1469000 | 1513000 | 955000 |
| 癌症（恶性肿瘤） | 28000 | 162000 | 237000 |
| 慢性阻塞性肺病 | 103000 | 207000 | 251000 |
| 糖尿病 | 135000 | 427000 | 607000 |
| 心脏病、中风和血管疾病 | 94000 | 344000 | 716000 |
| 肾病 | 29000 | 67000 | 123000 |
| 精神和行为障碍 | 2218000 | 1390000 | 725000 |
| 骨质疏松症 | 36000 | 312000 | 564000 |

克莱默系数$V$是衡量两个分类变量之间关联程度的少数方法之一。如果两个变量独立（它们之间没有关联），则其值为0（可能的最小值）；如果它们完全相关，则其值为1（可能的最大值）。

给定一个具有$n$行和$m$列的双向列联表C，并假设：

$$T = \sum_{i=1}^{n} \sum_{j=1}^{m} \frac{(c_{i,j} - e_{i,j})^2}{e_{i,j}},$$

其中：

$$e_{i,j} = \frac{(\sum_{k=1}^{m} c_{i,k})(\sum_{k=1}^{n} c_{k,j})}{\sum_{i=1}^{n} \sum_{j=1}^{m} c_{i,j}},$$

克莱默系数由下式给出：

$$V = \sqrt{\frac{T}{\min\{n-1, m-1\} \sum_{i=1}^{n} \sum_{j=1}^{m} c_{i,j}}}.$$

这里，$c_{i,j}$表示实际观察到的计数，$e_{i,j}$表示如果两个变量确实独立时我们预期看到的数值。

```python
scipy.stats.contingency.association(C)
## 0.316237999724298
```

因此，年龄与某些疾病的患病率之间可能存在微弱的关联。换句话说，某些疾病在某些年龄组中的患病率可能高于其他年龄组。

**练习 11.16** 仅使用*numpy*函数计算克莱默系数$V$。

**示例 11.17** (**) 我们可以轻松验证$V$是否与0没有显著差异的假设，即变量是否独立。观察$T$，我们发现这本质上是皮尔逊卡方拟合优度检验的检验统计量。

```python
E = C.sum(axis=1).reshape(-1, 1) * C.sum(axis=0).reshape(1, -1) / C.sum()
T = np.sum((C-E)**2 / E)
T
## 3715440.465191512
```

如果数据确实是独立的，$T$服从自由度为$n + m - 1$的卡方分布。因此，临界值$K$等于：

```python
alpha = 0.001  # 显著性水平
scipy.stats.chi2.ppf(1-alpha, C.shape[0] + C.shape[1] - 1)
## 32.90949040736021
```

由于$T$远大于$K$，我们得出结论（在0.1%的显著性水平下），健康状况与年龄并非独立。

**练习 11.18** (*) 查看表19：2018年全国健康调查$^8$中选定慢性病的共病情况，我们清楚地看到许多疾病同时发生。在热图和条形图（包括按性别和年龄分组的数据）上对它们进行可视化。

#### 11.4.6 分箱数值数据

通常，众数对于连续数据没有意义，因为重复值——至少在理论上——极不可能出现。不过，对分箱数据计算众数可能是有意义的。

观察直方图，例如图4.2，众数是对应于最高条形的区间（希望只有一个）。如果我们想得到一个单一的数字，我们可以选择这个区间的中点作为众数。

对于数值数据，众数将严重依赖于分箱的粗细和类型；比较图4.4和图6.8。因此，“最受欢迎的收入是多少”这个问题总体上是一个相当难以回答的问题。

**练习 11.19** 为uk_income_simulated_2020$^9$数据集计算一些有信息量的众数。尝试在线性和对数尺度上使用不同数量的分箱，看看它们如何影响众数。

#### 11.4.7 有序数据 (*)

类别可以线性排序的情况称为有序数据。例如，澳大利亚大学的成绩等级为：F（不及格）< P（及格）< C（良好）< D（优秀）< HD（卓越）；一些问卷使用李克特量表，如“强烈不同意”<“不同意”<“中立”<“同意”<“强烈同意”等。

由于存在线性排序，我们可以超越众数。由于存在顺序统计量和观测秩，我们也可以轻松定义样本分位数。然而，解决并列的标准方法将不起作用：我们需要小心。

例如，学生成绩样本（P, P, C, D, HD）的中位数是C，但（P, P, C, D, HD, HD）的中位数可以是C或D——我们可以随机选择一个，或者直接报告解是模糊的（C+? D-? C/D?）。

当然，另一种选择是将有序数据视为数字（例如，F = 0，P = 1，...，HD = 4）。在后一个例子中，中位数将等于2.5。

然而，在某些情况下，将标签转换为连续整数远非最优。例如，它会给人一种不同级别之间的“距离”总是相等（线性）的印象。

**练习 11.20** (**) grades_results$^{10}$数据集代表了100名学生在澳大利亚一所虚拟大学参加一门课程的成绩（F, P, C, D, HD）。你可以通过调用以下命令将其加载为有序分类Series：

```python
grades = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/grades_results.txt", dtype="str")
grades = pd.Series(pd.Categorical(grades,
    categories=["F", "P", "C", "D", "HD"], ordered=True))
grades.value_counts()  # 注意标签的顺序
## F      30
## P      29
## C      23
## HD     22
## D      19
## Name: count, dtype: int64
```

考虑到P需要至少50%，C需要≥60%，D需要≥70%，而HD仅需要（！）80%的分数，你将如何确定表示为0到100之间数字的平均成绩？提出一个悲观的、乐观的和最佳的估计，然后将你的结果与*grades_scores*$^{11}$数据集中列出的真实对应分数进行比较。

## 11.5 练习

**练习 11.21** 计算分类变量的算术平均值有意义吗？

**练习 11.22** 列举分类数据的基本用例。

**练习 11.23** (*) 什么是帕累托图？

**练习 11.24** 我们如何处理众数不唯一的情况？

**练习 11.25** 二元数据（逻辑向量）的和与均值有什么意义？

**练习 11.26** `numpy.mean((x > 0) & (x < 1))`的含义是什么，其中`x`是一个数值向量？

**练习 11.27** 列举一些可视化多维分类数据（两个或多个因素的组合）的方法。

**练习 11.28** (*) 陈述单样本和双样本卡方拟合优度检验所验证的原假设。

**练习 11.29** (*) 克莱默系数V是如何定义的，它取哪些值？

$^7$ https://www.abs.gov.au/statistics/health/health-conditions-and-risks/national-health-survey-first-results/2017-18

$^8$ https://www.abs.gov.au/statistics/health/health-conditions-and-risks/national-health-survey-first-results/2017-18

$^9$ https://github.com/gagolews/teaching-data/raw/master/marek/uk_income_simulated_2020.txt

$^{10}$ https://github.com/gagolews/teaching-data/raw/master/marek/grades_results.txt

$^{11}$ https://github.com/gagolews/teaching-data/raw/master/marek/grades_scores.txt

## 12 分组处理数据

考虑美国疾病控制与预防中心国家健康与营养调查的另一个子集，这次包含一些身体测量指标（P_BMX¹）以及人口统计学数据（P_DEMO²）。

```python
nhanes = pd.read_csv("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/nhanes_p_demo_bmx_2020.csv",
    comment="#")
nhanes = (
    nhanes
    .loc[
        (nhanes.DMDBORN4 <= 2) & (nhanes.RIDAGEYR >= 18),
        ["RIDAGEYR", "BMXWT", "BMXHT", "BMXBMI", "RIAGENDR", "DMDBORN4"]
    ]  # 年龄 >= 18 且仅限美国出生和非美国出生
    .rename({
        "RIDAGEYR": "age",
        "BMXWT": "weight",
        "BMXHT": "height",
        "BMXBMI": "bmival",
        "RIAGENDR": "gender",
        "DMDBORN4": "usborn"
    }, axis=1)  # 重命名列
    .dropna()  # 移除缺失值
    .reset_index(drop=True)
)
```

我们仅考虑成年（至少18岁）参与者，其出生国家（美国或非美国）定义明确。让我们重新编码 `usborn` 和 `gender` 变量（为了可读性）并引入BMI类别：

```python
nhanes.loc[:, "usborn"] = (  # 注意：nhanes.usborn = ... 这样写不行
    nhanes.usborn.astype("category")
    .cat.rename_categories(["yes", "no"]).astype("str")  # 重新编码 usborn
)
nhanes.loc[:, "gender"] = (
    nhanes.gender.astype("category")
    .cat.rename_categories(["male", "female"]).astype("str")  # 重新编码 gender
)
```

```python
nhanes.loc[:, "bmicat"] = pd.cut(
    nhanes.bmival,
    bins=[0, 18.5, 25, 30, np.inf],
    labels=["underweight", "normal", "overweight", "obese"]
)
```

以下是该数据框的预览：

```python
nhanes.head()
##    age  weight  height  bmival  gender  usborn      bmicat
## 0   29    97.1   160.2    37.8  female      no       obese
## 1   49    98.8   182.3    29.7    male     yes  overweight
## 2   36    74.3   184.2    21.9    male     yes      normal
## 3   68   103.7   185.3    30.2    male     yes       obese
## 4   76    83.3   177.1    26.6    male     yes  overweight
```

我们拥有混合的分类变量（性别、是否美国出生、BMI类别）和数值变量（年龄、体重、身高、BMI）。除非我们将定性变量编码为整数，否则仅用普通矩阵是无法处理的，至少无法用单个矩阵处理。

在本节中，我们将把分类列视为分组变量。这样，我们就能分别对*每个组*的数据进行汇总或可视化。可以想见，数据分布在不同因子水平上很可能存在差异。这就像在一个对象中存储了多个数据框，例如，分别存储女性和男性的身高。

因此，`nhanes` 是异构数据的最佳示例。

### 12.1 基本方法

DataFrame 和 Series 对象都配备了 **groupby** 方法，这些方法有助于执行由一个或多个数据框列定义的数据组中的各种操作（参见 [97]）。它们返回 DataFrameGroupBy 和 SeriesGroupBy 类的对象：

```python
type(nhanes.groupby("gender"))
## <class 'pandas.core.groupby.generic.DataFrameGroupBy'>
type(nhanes.groupby("gender").height)  # 或者 (..)["height"]
## <class 'pandas.core.groupby.generic.SeriesGroupBy'>
```

> **重要提示** 在浏览 **pandas** 手册中可用的属性列表时，值得了解的是 DataFrameGroupBy 和 SeriesGroupBy 是不同的类型。尽管如此，它们有许多共同的方法和槽位。

#### 练习 12.1
浏览上述类的文档³。

例如，`pandas.DataFrameGroupBy.size` 方法确定每个组中的观测数量：

```python
nhanes.groupby("gender").size()
## gender
## female    4514
## male      4271
## dtype: int64
```

它返回一个 Series 类型的对象。我们也可以根据两个定性列中水平的组合进行分组：

```python
nhanes.groupby(["gender", "bmicat"], observed=False).size()
## gender  bmicat
## female  underweight       93
##         normal          1161
##         overweight      1245
##         obese           2015
## male    underweight       65
##         normal          1074
##         overweight      1513
##         obese           1619
## dtype: int64
```

这会产生一个具有层次化索引的 Series（第 10.1.3 节）。不过，我们总是可以调用 `reset_index` 将其转换为独立的列：

```python
nhanes.groupby(
    ["gender", "bmicat"], observed=True
).size().rename("counts").reset_index()
##    gender      bmicat  counts
## 0  female  underweight      93
## 1  female       normal    1161
## 2  female   overweight    1245
## 3  female        obese    2015
## 4    male  underweight      65
## 5    male       normal    1074
## 6    male   overweight    1513
## 7    male        obese    1619
```

注意 `rename` 部分。它给了我们一些可读的列名。

此外，可以使用任何 Series 对象的列表（而不仅仅是给定数据框中的列名）对数据框中的行进行分组；示例见第 16.2.3 节。

#### 练习 12.2 (*)
注意 `pandas.GroupBy.count` 和 `pandas.GroupBy.size` 方法之间的区别（通过阅读它们的文档）。

³ https://pandas.pydata.org/pandas-docs/stable/reference/groupby.html

#### 12.1.1 分组聚合数据

DataFrameGroupBy 和 SeriesGroupBy 类配备了几个众所周知的聚合函数。例如：

```python
nhanes.groupby("gender").mean(numeric_only=True).reset_index()
##    gender        age     weight      height     bmival
## 0  female  48.956580  78.351839  160.089189  30.489189
## 1    male  49.653477  88.589932  173.759541  29.243620
```

算术平均值仅在数值列⁴上计算。或者，我们可以仅对特定列应用聚合：

```python
nhanes.groupby("gender")[["weight", "height"]].mean().reset_index()
##    gender     weight      height
## 0  female  78.351839  160.089189
## 1    male  88.589932  173.759541
```

另一个例子：

```python
nhanes.groupby(["gender", "bmicat"], observed=False)["height"].\
    mean().reset_index()
##    gender       bmicat      height
## 0  female  underweight  161.976344
## 1  female       normal  160.149182
## 2  female   overweight  159.573012
## 3  female        obese  160.286452
## 4    male  underweight  174.073846
## 5    male       normal  173.443855
## 6    male   overweight  173.051685
## 7    male        obese  174.617851
```

此外，我们在第 5.1 节中描述的最常见聚合可以通过调用 **describe** 方法生成：

```python
nhanes.groupby("gender").height.describe().T
## gender          female          male
## count     4514.000000    4271.000000
## mean       160.089189     173.759541
## std          7.035483       7.702224
## min        131.100000     144.600000
## 25%        155.300000     168.500000
## 50%        160.000000     173.800000
## 75%        164.800000     178.900000
## max        189.300000     199.600000
```

> ⁴ (*) 在这个例子中，我们调用了 **pandas.GroupBy.mean**。注意它的功能与 **pandas.DataFrame.mean** 和 **pandas.Series.mean** 略有不同，这些都需要单独实现，以便我们可以在复杂的操作链中使用它们。尽管如此，它们都调用了底层的 **numpy.mean** 函数。面向对象编程有其优点（更具表现力的语法）和缺点（有时在 API 设计中存在更多冗余）。

我们应用了转置（T）以获得更可读的（“纵向”）结果。

如果需要不同的聚合，我们可以调用 **aggregate** 来应用自定义的函数列表：

```python
(nhanes.
    groupby("gender")[["height", "weight"]].
    aggregate(["mean", len, lambda x: (np.max(x)+np.min(x))/2]).
    reset_index()
)
##    gender    height                          weight
##              mean    len <lambda_0>        mean    len <lambda_0>
## 0  female  160.089189  4514     160.2  78.351839  4514     143.45
## 1    male  173.759541  4271     172.1  88.589932  4271     139.70
```

有趣的是，结果的列槽位使用了层次化索引。

> **注意** 输出对象中的列名是通过读取应用函数的 `__name__` 槽位生成的；例如，参见 `print(np.mean.__name__)`。

```python
mr = lambda x: (np.max(x)+np.min(x))/2
mr.__name__ = "midrange"
(nhanes.
    loc[:, ["gender", "height", "weight"]].
    groupby("gender").
    aggregate(["mean", mr]).
    reset_index()
)
##    gender    height              weight
##              mean midrange    mean midrange
## 0  female  160.089189   160.2  78.351839   143.45
## 1    male  173.759541   172.1  88.589932   139.70
```

#### 12.1.2 分组转换数据

我们可以通过 GroupBy 对象的 `transform` 方法轻松地相对于不同的数据组转换单个列。

```python
def std0(x, axis=None):
    return np.std(x, axis=axis, ddof=0)
std0.__name__ = "std0"

def standardise(x):
    return (x-np.mean(x, axis=0))/std0(x, axis=0)

nhanes.loc[:, "height_std"] = (
    nhanes.
```

#### 12.1.3 手动拆分子组 (*)

事实证明，GroupBy 对象及其派生对象是*可迭代的*；参见第 3.4 节。因此，当内置方法不足时（这种情况并不少见），可以轻松地手动处理分组后的数据框和序列。

让我们考虑数据框的一个小样本。

```python
grouped = (nhanes.head()
    .loc[:, ["gender", "weight", "height"]].groupby("gender")
)
list(grouped)
## [('female',    gender  weight  height
## 0 female 97.1 160.2), ('male', gender weight height
## 1 male 98.8 182.3
## 2 male 74.3 184.2
## 3 male 103.7 185.3
## 4 male 83.3 177.1)]
```

输出的格式并不完美，所以我们需要花点时间思考一下。我们看到，当遍历 GroupBy 对象时，我们获得的是成对的数据，其中包含分组变量的所有层级以及输入数据框中对应于这些类别的子集。

这是一个利用上述事实的简单示例：

```python
for level, df in grouped:
    # level 是一个字符串标签
    # df 是一个数据框 - 我们可以做任何想做的事情
    print(f"There are {df.shape[0]} subject(s) with gender=`{level}`.")
## There are 1 subject(s) with gender=`female`.
## There are 4 subject(s) with gender=`male`.
```

我们看到，如果我们只是想计算一些基本的聚合值，那么先拆分然后在循环中手动处理这些块是相当繁琐的。这些场景极其常见。难怪 pandas 开发者引入了方便的接口，即 `pandas.DataFrame.groupby` 和 `pandas.Series.groupby` 方法以及 `DataFrameGroupBy` 和 `SeriesGroupby` 类。尽管如此，对于更复杂的任务，执行拆分的底层方法仍然会派上用场。

**练习 12.4** (**) 使用手动拆分和 `matplotlib.pyplot.boxplot`，绘制按 BMI 类别分组的身高箱线图（四个箱子并排）。

**练习 12.5** (**) 使用手动拆分，分别计算每个 BMI 类别中身高列的相对 z 分数。

**示例 12.6** 让我们也演示一下，可以不使用 pandas 来手动完成拆分。具体来说，调用 `numpy.split(a, ind)` 会返回一个列表，其中 `a`（一个类数组对象，例如向量、矩阵或数据框）按行被分割成 `len(ind)+1` 个块，分割点由 `ind` 给出。例如：

```python
a = ["one", "two", "three", "four", "five", "six", "seven", "eight", "nine"]
for e in np.split(a, [2, 6]):
    print(repr(e))
## array(['one', 'two'], dtype='<U5')
## array(['three', 'four', 'five', 'six'], dtype='<U5')
## array(['seven', 'eight', 'nine'], dtype='<U5')
```

要将数据框按分类列定义的组进行拆分，我们可以首先根据该标准对其进行排序，例如：

```python
nhanes_srt = nhanes.sort_values("gender", kind="stable")
```

然后，我们可以使用 **numpy.unique** 来获取每个相同标签序列首次出现的索引：

```python
levels, where = np.unique(nhanes_srt.gender, return_index=True)
levels, where
## (array(['female', 'male'], dtype=object), array([    0, 4514]))
```

现在可以使用这些索引来将排序后的数据框分割成块：

```python
nhanes_grp = np.split(nhanes_srt, where[1:])  # where[0] 不相关
## /home/gagolews/.virtualenvs/python3-default/lib/python3.11/site-packages/numpy/core/from
##     return bound(*args, **kwds)
```

我们得到了一个数据框列表，它们在 `where[1:]` 指定的行处被分割。以下是每个块中第一行和最后一行的预览：

```python
for i in range(len(levels)):
    # 处理 (levels[i], nhanes_grp[i])
    print(f"level='{levels[i]}'; preview:")
    print(nhanes_grp[i].iloc[ [0, -1], : ], end="\n\n")
## level='female'; preview:
##        age  weight  height  bmival  gender usborn bmicat  height_std
## 0      29    97.1   160.2    37.8  female     no  obese    0.015752
## 8781   67    82.8   147.8    37.9  female     no  obese   -1.746938
##
## level='male'; preview:
##        age  weight  height  bmival  gender usborn      bmicat  height_std
## 1      49    98.8   182.3    29.7    male    yes  overweight    1.108960
## 8784   74    59.7   167.5    21.3    male     no      normal   -0.812788
```

在每个子组内，我们可以应用迄今为止学到的任何操作：我们的想象力是主要的限制因素。例如，我们可以聚合某些列：

```python
nhanes_agg = [
    dict(
        level=t.gender.iloc[0],  # 这里它们都相同；取第一个
        height_mean=np.round(np.mean(t.height), 2),
        weight_mean=np.round(np.mean(t.weight), 2)
    )
    for t in nhanes_grp
]
print(nhanes_agg[0])
## {'level': 'female', 'height_mean': 160.09, 'weight_mean': 78.35}
print(nhanes_agg[1])
## {'level': 'male', 'height_mean': 173.76, 'weight_mean': 88.59}
```

```python
pd.DataFrame(nhanes_agg)
##    level  height_mean  weight_mean
## 0  female      160.09        78.35
## 1    male      173.76        88.59
```

此外，有一个简单的技巧可以实现按多列分组。我们可以对一个组合了分组变量层级的字符串向量应用 `numpy.unique`，例如，通过像 `nhanes_srt.gender + "_" + nhanes_srt.bmicat` 这样连接它们（假设 `nhanes_srt` 已按这两个标准排序）。

### 12.2 分组绘图

**seaborn** 包对于绘制分组数据特别方便——它与 **pandas** 具有高度的互操作性。

#### 12.2.1 箱线图系列

图 12.1 描绘了一个包含四个并排箱子的箱线图：

```python
sns.boxplot(x="bmival", y="gender", hue="usborn",
            data=nhanes, palette="Paired")
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_312_0.png)

让我们思考一下，现在比较不同组中的 BMI 分布是多么容易。这里，我们有两个分组变量，由 `y` 和 `hue` 参数指定。

**练习 12.7** *创建一个类似的提琴图系列。*

**练习 12.8** *(*) 使用 `matplotlib.pyplot.plot` 将每个组的平均 BMI 添加到上面的箱线图中。检查 `ylim` 以确定 y 轴的范围。*

#### 12.2.2 条形图系列

另一方面，图 12.2 显示了一个表示列联表的条形图。它的获取方式与第 11 章中使用的方式不同：

```python
sns.barplot(
    y="counts", x="gender", hue="bmicat", palette="Paired",
    data=(
        nhanes.
        groupby(["gender", "bmicat"], observed=False).
        size().
        rename("counts").
        reset_index()
    )
)
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_313_0.png)

图 12.2. 每个性别和 BMI 类别的人数。

**练习 12.9** *绘制一个类似的条形图，其中每个性别的条形高度总和为 100%。*

**练习 12.10** *使用双样本卡方检验，验证男性和女性的 BMI 类别分布是否存在显著差异。*

#### 12.2.3 半透明直方图

图12.3展示了使用半透明对象可以使比较更加直观（alpha参数）。

```python
sns.histplot(data=nhanes, x="weight", hue="usborn", alpha=0.33,
             element="step", stat="density", common_norm=False)
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_314_0.png)

图12.3. 美国出生参与者的体重分布具有更高的均值和方差。

通过传递`common_norm=False`，我们分别缩放每个直方图，使其代表一个密度函数（每条曲线下的面积为1）。当样本长度不同时，这正是我们期望的行为。

#### 12.2.4 带分组信息的散点图

分组数据的散点图可以使用不同颜色和/或样式的点来显示类别信息，参见图12.4。

```python
sns.scatterplot(x="height", y="weight", hue="gender", style="gender",
                data=nhanes, alpha=0.2, markers=["o", "v"])
plt.show()
```

#### 12.2.5 网格（格栅）图

网格图（也称为格栅图、面板图、条件图或格点图）是一种为每个因子水平单独可视化数据的方法。所有图表共享相同的坐标范围

![](img/b42e1a7cd7379b89aa232eff22c40592_315_0.png)

图12.4. 按性别分组的体重与身高关系图。

这使得它们易于比较。例如，图12.5描绘了一系列按两个分类变量组合分组的体重直方图。

```python
grid = sns.FacetGrid(nhanes, col="gender", row="usborn")
grid = grid.map(sns.histplot, "weight", stat="density", color="lightgray")
plt.show()
```

**练习 12.11** *在`seaborn.FacetGrid`中额外传递`hue="bmicat"`。*

> **重要提示** 网格图可以包含我们迄今为止讨论过的任何类型的数据可视化（例如，直方图、条形图、散点图）。

**练习 12.12** *绘制一个格栅图，其中包含按BMI类别和性别分组的体重与身高散点图。*

#### 12.2.6 用于比较ECDF的Kolmogorov–Smirnov检验（*）

图12.6比较了美国和非美国出生参与者的体重分布的经验累积分布函数。

```python
for usborn, weight in nhanes.groupby("usborn").weight:
    sns.ecdfplot(data=weight, legend=False, label=usborn)
plt.legend(title="usborn")
plt.show()
```

我们手动将体重列拆分为子组，然后分别绘制了两个ECDF，因为调用`seaborn.ecdfplot(data=nhanes, x="weight", hue="usborn")`未能满足我们使用交替线条样式的愿望（很可能是由于一个bug）。

![](img/b42e1a7cd7379b89aa232eff22c40592_316_0.png)

双样本Kolmogorov–Smirnov检验可用于检查两个ECDF $\hat{F}'_n$（例如，美国出生参与者的体重）和 $\hat{F}''_m$（例如，非美国出生参与者的体重）是否存在显著差异：

> $$\begin{cases} H_0 : \hat{F}'_n = \hat{F}''_n & (\text{原假设}) \\ H_1 : \hat{F}'_n \neq \hat{F}''_n & (\text{双侧备择假设}) \end{cases}$$

检验统计量将是第6.2.3节中讨论的单样本情况的一个变体。即，令：

> $$\hat{D}_{n,m} = \sup_{t \in \mathbb{R}} |\hat{F}'_n(t) - \hat{F}''_m(t)|.$$

![](img/b42e1a7cd7379b89aa232eff22c40592_317_0.png)

图12.6. 不同出生地体重分布的经验累积分布函数。

计算它比前一种情况稍微复杂一些⁵。幸运的是，**scipy.stats**中提供了相应的程序：

```python
x12 = nhanes.set_index("usborn").weight
x1 = x12.loc["yes"]  # 第一个样本
x2 = x12.loc["no"]   # 第二个样本
Dnm = scipy.stats.ks_2samp(x1, x2)[0]
Dnm
## 0.22068075889911914
```

假设显著性水平 $\alpha = 0.001$，临界值（对于较大的 $n$ 和 $m$）近似等于：

$$K_{n,m} = \sqrt{-\frac{\log(\alpha/2)(n+m)}{2nm}}.$$

```python
alpha = 0.001
np.sqrt(-np.log(alpha/2) * (len(x1)+len(x2)) / (2*len(x1)*len(x2)))
## 0.04607410479813944
```

通常，当 $\hat{D}_{n,m} \geq K_{n,m}$ 时，我们拒绝原假设，这正是此处的情况（在0.1%的显著性水平下）。换句话说，美国和非美国出生参与者的体重存在显著差异。

> ⁵ 请记住，这是一门入门课程，我们在这里仍然非常宽容。我们鼓励读者（当然，是在以后）不仅在数学方面，而且在编程方面（例如，算法和数据结构）提升自己。

**重要提示** 频率派假设检验仅考虑由于抽样效应（数据生成过程的假设随机性）可解释的分布之间的偏差。对于大样本量，即使是非常小的偏差⁶也会被认为具有*统计显著性*，但这并不意味着我们认为它们具有*实际显著性*。

例如，我们可能会发现，一个非常昂贵、对环境不友好且通常对每个人都不方便的升级带来了流程的改进：我们拒绝了两个分布相等的原假设。然而，仔细检查告诉我们，收益大约只有0.5%。在这种情况下，运用我们良好的旧常识并避免实施它是值得的。

**练习 12.13** *比较18至25岁男性和女性的体重ECDF。确定它们是否存在显著差异。*

**重要提示** 一些统计教科书和许多社会科学（以及其他许多领域）的研究论文采用α = 5%的显著性水平，这经常被批评为过高⁷。许多利益相关者积极推动在发明更大、更好、更快、更高效的事物方面不断改进。在这种背景下，较大的α会产生更多*轰动性*的发现：它认为较小的差异已经显著。所有这些都加剧了我们所谓的经验科学中的可重复性危机。

另一方面，我们主张谨慎行事更好。从长远来看，这更具可持续性。

#### 12.2.7 比较分位数

将两个样本的分位数相互绘制也可以为我们提供一些关于可能分布差异的进一步（非正式）见解。图12.7描绘了一个示例Q-Q图（另见第6.2.2节中的单样本版本），我们看到分布具有相似的形状（点大致位于一条直线上），但它们发生了偏移和/或缩放（如果它们是，它们将位于恒等线上）。

```python
x = nhanes.weight.loc[nhanes.usborn == "yes"]
y = nhanes.weight.loc[nhanes.usborn == "no"]
xd = np.sort(x)
yd = np.sort(y)
if len(xd) > len(yd):  # 在较长样本的分位数之间进行插值
    xd = np.quantile(xd, np.arange(1, len(yd)+1)/(len(yd)+1))
else:
    yd = np.quantile(yd, np.arange(1, len(xd)+1)/(len(xd)+1))
plt.plot(xd, yd, "o")
plt.axline((xd[len(xd)//2], xd[len(xd)//2]), slope=1,
    linestyle=":", color="gray")  # 恒等线
plt.xlabel(f"样本分位数 (体重; usborn=yes)")
plt.ylabel(f"样本分位数 (体重; usborn=no)")
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_319_0.png)

请注意，我们在较大样本的分位数之间进行了插值，以匹配较短向量的长度。

⁶ 包括那些仅仅由于舍入误差造成的偏差。
⁷ 出于类似原因，我们不引入p值的概念。大多数从业者无论如何都倾向于误解它们。

### 12.3 分类任务（*）

考虑一个来自更大的葡萄酒质量数据集的少量白葡萄酒样本，这些酒相当甜。

```python
wine_train = pd.read_csv("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/other/sweetwhitewine_train2.csv",
    comment="#")
wine_train.head()
```

8 http://archive.ics.uci.edu/ml/datasets/Wine+Quality

```
##     alcohol     sugar  bad
## 0  10.625271  10.340159    0
## 1   9.066111  18.593274    1
## 2  10.806395   6.206685    0
## 3  13.432876   2.739529    0
## 4   9.578162   3.053025    0
```

我们已知每种葡萄酒的酒精和残糖含量，以及一个二元分类变量，表明一组品酒师是否认为给定饮料相当差（1）或不差（0）。图12.8显示，质量较差的葡萄酒酒精含量相当低……在某种程度上，糖分也较低。

```python
sns.scatterplot(x="alcohol", y="sugar", data=wine_train,
                hue="bad", style="bad", markers=["o", "v"], alpha=0.5)
plt.xlabel("alcohol")
plt.ylabel("sugar")
plt.legend(title="bad")
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_320_0.png)

有人应门！我们收到了几瓶新葡萄酒的送货。有趣的是，它们的酒精和糖分含量已标注在各自的标签上。

```python
wine_test = pd.read_csv("https://raw.githubusercontent.com/gagolews/" +
                        "teaching-data/master/other/sweetwhitewine_test2.csv",
                        comment="#").iloc[:, :-1]
```

## 12.3.1 *K*近邻分类（$^{\star}$）

分类最简单的方法之一，是基于测试点在训练样本中的最近邻信息；参见第8.4.4节。

固定 $k \ge 1$。具体来说，要对某个 $\boldsymbol{x}' \in \mathbb{R}^m$ 进行分类：

1.  找到 $\mathbf{X}$ 中与 $\boldsymbol{x}'$ 最近的 $k$ 个点的索引 $N_k(\boldsymbol{x}') = \{i_1, \dots, i_k\}$，即满足对所有 $j \notin \{i_1, \dots, i_k\}$：

    $\|\mathbf{x}_{i_1, \cdot} - \mathbf{x}'\| \le \dots \le \|\mathbf{x}_{i_k, \cdot} - \mathbf{x}'\| \le \|\mathbf{x}_{j, \cdot} - \mathbf{x}'\|$。

2.  将 $\mathbf{x}'$ 分类为 $\hat{y}' = \text{mode}(y_{i_1}, \dots, y_{i_k})$，即赋予其 $k$ 个最近邻中出现频率最高的标签。如果众数不唯一，则随机解决平局。

因此，这是一个类似于 $k$ 近邻回归（第9.2.1节）的算法。我们只是将*定量*的均值替换为了*定性*的众数。

这是主题的一个变体：如果你在特定情况下不知道该怎么做，就试着模仿周围大多数人正在做或正在说的事情。例如，如果你不知道对某款特定葡萄酒有何看法，可以发现，在最相似的五款（在酒精和糖分含量方面）中，有三款被评为糟糕。现在你可以声称你不喜欢它，因为它不够甜。多亏了这一点，别人会认为你是一位非常有品味的葡萄酒品鉴师。

让我们在标准化版本的数据集上应用一个5近邻分类器。由于我们即将使用一种基于成对距离的技术，最好让变量处于相同的尺度上。因此，我们首先计算训练集的z分数：

```python
X_train = np.array(wine_train.loc[:, ["alcohol", "sugar"]])
means = np.mean(X_train, axis=0)
sds = np.std(X_train, axis=0)
Z_train = (X_train-means)/sds
```

然后，我们确定测试集的z分数：

```python
Z_test = (np.array(wine_test.loc[:, ["alcohol", "sugar"]])-means)/sds
```

需要强调的是，我们指的是为训练集计算的统计量。这是一个典型的例子，说明我们不能简单地使用`pandas`的内置方法。相反，我们应用了所学的`numpy`知识。

为了进行预测，我们将使用以下函数：

```python
def knn_class(X_test, X_train, y_train, k):
    nnis = scipy.spatial.KDTree(X_train).query(X_test, k)[1]
    nnls = y_train[nnis]  # same as: y_train[nnis.reshape(-1)].reshape(-1, k)
    return scipy.stats.mode(nnls.reshape(-1, k), axis=1, keepdims=False)[0]
```

首先，我们获取了每个测试点最近邻（在训练集的点中）的索引。然后，我们读取它们对应的标签；这些标签存储在一个有 $k$ 列的矩阵中。最后，我们计算了每一行的众数。结果，测试集中的每个点都被分类了。

现在：

```python
k = 5
y_train = np.array(wine_train.bad)
y_pred = knn_class(Z_test, Z_train, y_train, k)
y_pred[:10]  # preview
## array([1, 0, 0, 1, 1, 0, 1, 0, 0, 1])
```

> **注意** 不幸的是，`scipy.stats.mode`不会随机解决可能的平局：例如，(1, 1, 1, 2, 2, 2)的众数总是1。然而，在我们的情况下，$k$是奇数，且可能的类别数为 $l = 2$，所以众数总是唯一的。

图12.9展示了近邻分类如何对二维平面某个区域的不同部分进行分类。$k$ 越大，决策边界越平滑。自然地，在对应于较少训练点的区域，我们不期望分类精度是可接受的$^9$。

```python
x1 = np.linspace(Z_train[:, 0].min(), Z_train[:, 0].max(), 100)
x2 = np.linspace(Z_train[:, 1].min(), Z_train[:, 1].max(), 100)
xg1, xg2 = np.meshgrid(x1, x2)
Xg12 = np.column_stack((xg1.reshape(-1), xg2.reshape(-1)))
ks = [5, 25]
for i in range(len(ks)):
    plt.subplot(1, len(ks), i+1)
    yg12 = knn_class(Xg12, Z_train, y_train, ks[i])
    plt.scatter(Z_train[y_train == 0, 0], Z_train[y_train == 0, 1],
        c="black", marker="o", alpha=0.5)
    plt.scatter(Z_train[y_train == 1, 0], Z_train[y_train == 1, 1],
        c="#DF536B", marker="v", alpha=0.5)
    plt.contourf(x1, x2, yg12.reshape(len(x2), len(x1)),
        cmap="gist_heat", alpha=0.5)
    plt.title(f"$k={ks[i]}$", fontdict=dict(fontsize=10))
    plt.xlabel("alcohol")
    if i == 0: plt.ylabel("sugar")
plt.show()
```

**示例 12.15** (*) *使用scikit-learn包实现相同功能：*

```python
import sklearn.neighbors
knn = sklearn.neighbors.KNeighborsClassifier(k)
knn.fit(Z_train, y_train)
y_pred2 = knn.predict(Z_test)
```

我们可以通过调用以下代码来验证结果是否匹配：

```python
np.all(y_pred2 == y_pred)
## True
```

![](img/b42e1a7cd7379b89aa232eff22c40592_324_0.png)

图12.9. 对于不同的 *k*，*k*近邻分类对整个密集二维点网格的分类结果。

#### 12.3.2 评估预测质量（*）

是时候揭示真相了：事实证明，我们的测试葡萄酒已经由一些专家评估过了。

```python
y_test = pd.read_csv("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/other/sweetwhitewine_test2.csv",
    comment="#")
y_test = np.array(y_test.bad)
y_test[:10]  # preview
## array([1, 0, 0, 1, 0, 0, 1, 0, 1, 1])
```

*准确率*分数是衡量这些真实标签（记为 $y' = (y'_1, \dots, y'_{n'})$）与分类器预测标签（记为 $\hat{y}' = (\hat{y}'_1, \dots, \hat{y}'_{n'})$）之间相似性最直接的度量。它被定义为正确分类的实例与所有实例之间的比率：

$$\text{Accuracy}(y', \hat{y}') = \frac{\sum_{i=1}^{n'} \mathbf{1}(y'_i = \hat{y}'_i)}{n'},$$

其中*指示函数* $\mathbf{1}(y'_i = \hat{y}'_i) = 1$ 当且仅当 $y'_i = \hat{y}'_i$，否则为0。为我们的测试样本计算它得到：

```python
np.mean(y_test == y_pred)
## 0.706
```

因此，就其真实质量而言，71%的葡萄酒被正确分类了。在我们过于兴奋之前，请注意我们的数据集在标签计数分布方面略有*不平衡*：

```python
pd.Series(y_test).value_counts()  # contingency table
## 0    330
## 1    170
## Name: count, dtype: int64
```

事实证明，我们样本中的大多数葡萄酒（500款中的330款）*确实美味*。请注意，一个将*所有*葡萄酒都标记为优质的虚拟分类器的准确率将达到66%。我们的*k*近邻葡萄酒质量评估方法毕竟不是那么可用。

因此，分析相应的*混淆矩阵*总是有益的，这是一个总结我们做出的正确决策和错误的双向列联表。

```python
C = pd.DataFrame(
    dict(y_pred=y_pred, y_test=y_test)
).value_counts().unstack(fill_value=0)
C
## y_test    0    1
## y_pred
## 0        272  89
## 1         58  81
```

在像这样的二元分类情况（$l = 2$）中，其条目通常被称为（另见下表）：

-   TN – 真实 $y'_i = 0$ 且预测 $\hat{y}'_i = 0$ 的情况数量（真阴性），
-   TP – 真实 $y'_i = 1$ 且预测 $\hat{y}'_i = 1$ 的实例数量（真阳性），
-   FN – 真实 $y'_i = 1$ 但预测 $\hat{y}'_i = 0$ 的次数（假阴性），
-   FP – 真实 $y'_i = 0$ 但预测 $\hat{y}'_i = 1$ 的次数（假阳性）。

术语*阳性*和*阴性*指的是分类器预测的输出，即它们分别表示某个 $\hat{y}'_i$ 等于1还是0。

表12.1. 二元分类任务（$l = 2$）中真实标签与预测标签的不同情况

| | $y'_i = 0$ | $y'_i = 1$ |
|---|---|---|
| $\hat{y}'_i = 0$ | **真阴性** | 假阴性（第二类错误） |
| $\hat{y}'_i = 1$ | 假阳性（第一类错误） | **真阳性** |

理想情况下，假阳性和假阴性的数量应尽可能低。准确率分数仅考虑真阴性（TN）和真阳性（TP）的原始数量：

$$\text{Accuracy}(y', \hat{y}') = \frac{\text{TN} + \text{TP}}{\text{TN} + \text{TP} + \text{FN} + \text{FP}}.$$

因此，在不平衡分类问题中，它可能不是一个有效的度量标准。

幸运的是，在类别1出现频率较低且将其误判比对类别0做出不准确预测更危险的情况下，存在一些更有意义的度量指标。毕竟，大多数人都会同意，与其对一个被高度推荐、我们已对其抱有期望的产品感到失望，不如对一瓶被错误标记为劣质的葡萄酒感到意外。此外，当我们真正生病时，未能识别病毒感染可能比仅仅因为头痛而被要求待在家里对周围的人更危险。

*精确率*回答了这样一个问题：如果分类器输出1，这确实是真实的概率是多少？

$$\text{Precision}(y', \hat{y}') = \frac{\text{TP}}{\text{TP} + \text{FP}} = \frac{\sum_{i=1}^{n'} y'_i \hat{y}'_i}{\sum_{i=1}^{n'} \hat{y}'_i}.$$

```python
C = np.array(C)  # convert to matrix
C[1,1]/(C[1,1]+C[1,0])  # precision
## 0.5827338129496403
np.sum(y_test*y_pred)/np.sum(y_pred)  # equivalently
## 0.5827338129496403
```

当分类器将一瓶葡萄酒标记为劣质时，有58%的情况它确实不可饮用。

*召回率*（敏感度、命中率或真阳性率）解决了这样一个问题：如果真实类别是1，分类器检测到它的概率是多少？

$$\text{Recall}(y', \hat{y}') = \frac{\text{TP}}{\text{TP} + \text{FN}} = \frac{\sum_{i=1}^{n'} y'_i \hat{y}'_i}{\sum_{i=1}^{n'} y'_i}.$$

```python
C[1,1]/(C[1,1]+C[0,1])  # recall
## 0.4764705882352941
np.sum(y_test*y_pred)/np.sum(y_test)  # equivalently
## 0.4764705882352941
```

只有48%的真正劣质葡萄酒会被分类器过滤掉。

$F$度量（或$F_1$度量）是精确率和召回率的调和$^{10}$平均值，适用于我们希望将它们合并为一个数字的情况：

$$F(y', \hat{y}') = \frac{1}{\frac{\frac{1}{\text{Precision}} + \frac{1}{\text{Recall}}}{2}} = \left(\frac{1}{2}\left(\text{Precision}^{-1} + \text{Recall}^{-1}\right)\right)^{-1} = \frac{\text{TP}}{\text{TP} + \frac{\text{FP}+\text{FN}}{2}}.$$

```python
C[1,1]/(C[1,1]+0.5*C[0,1]+0.5*C[1,0])  # F
## 0.5242718446601942
```

总的来说，我们可以得出结论，我们的分类器相当弱。

**练习 12.16** *在以下场景中，你会使用精确率还是召回率：*

- 医疗诊断，
- 医疗筛查，
- 约会应用中的潜在匹配建议，
- 抄袭检测，
- 葡萄酒推荐？

#### 12.3.3 划分为训练集和测试集 ($^*$)

训练集被用作了解我们问题领域的知识来源。$k$-近邻分类器在技术上是*无模型*的。因此，为了生成新的预测，我们需要能够每次查询数据库中的所有点。

尽管如此，大多数统计/机器学习算法，通过设计，将数据集中发现的模式概括为数学函数（通常是非常复杂的函数），这些函数通过最小化某些误差度量来拟合。通过最小二乘近似进行的线性回归分析正是使用了这种方法。用于二元响应变量的逻辑回归将是一个概念上相似的分类器，但它超出了我们的入门课程范围。

无论如何，我们使用了一个单独的*测试集*来验证我们的分类器在迄今为止*未观测*数据上的质量，即其*预测*能力。我们不希望我们的模型过于紧密地拟合训练数据。这可能导致它在填补其接触过的点之间的空白时完全无用。这就像一个只能重复老师所说的话的学生，当面对一个略有不同的现实世界问题时，他们会惊慌失措，说出完全胡言乱语的话。

在前面的例子中，训练集和测试集是由本人创建的。然而，通常数据科学家会自己将单个数据框分成两部分；参见第10.5.4节。这样，他们可以*模拟*在学习阶段完成后一些*测试*观测值变得可用的情况。

$^{10}$ ($^*$) 对于任何非负值向量，其最小值 $\le$ 其调和平均值 $\le$ 其算术平均值。

#### 12.3.4 验证多个模型（参数选择）(**)

在统计建模中，通常有许多*超参数*需要调整。例如：

- 应该使用哪些自变量来构建模型，
- 预处理它们的最佳方式是什么；例如，其中哪些应该被标准化，
- 如果算法有一些可调参数，它们的最佳组合是什么；例如，在*k*-近邻搜索中我们应该使用哪个*k*。

在数据分析的初始阶段，我们通常通过试错来调整它们。后来，但这已经超出了本入门课程的范围，我们习惯于探索所有可能的组合（穷举网格搜索）或利用一些基于局部搜索的启发式方法（例如，贪婪优化器，如爬山法）。

这总是涉及验证*许多*不同分类器的性能，例如，基于1、3、9和15-近邻的分类器。对于每一个，我们需要计算单独的质量度量，例如F度量。然后，我们提升得分最高的分类器。不幸的是，如果我们鲁莽地这样做，这可能导致*过拟合*，这次是针对测试集。获得的度量可能过于乐观，并且可能无法很好地反映解决方案在真实数据上的性能。

假设我们的数据集包含相当数量的观测值，为了克服这个问题，我们可以执行随机的*训练/验证/测试集划分*：

- *训练样本*（例如，随机选择的行的60%）——用于模型构建，
- *验证样本*（例如，20%）——用于调整多个分类器的超参数并选择最佳的一个，
- *测试（留出）样本*（例如，剩余的20%）——用于评估最佳分类器的拟合优度。

这种基于常识的方法不仅限于分类。我们可以用同样的方式验证不同的回归模型。

> **重要** 我们希望获得分类器在先前未观测数据上性能的有效估计。因此，测试（留出）样本既不能用于训练阶段，也不能用于验证阶段。

**练习 12.17** *基于`wine_quality_all`<sup>11</sup>数据集中葡萄酒的一些理化特征（选定列）的标准化版本，确定`color`变量k-近邻分类的最佳参数设置。创建一个60/20/20%的数据集划分。对于每个k = 1, 3, 5, 7, 9，在验证集上计算相应的F度量。在测试集上评估最佳分类器的质量。*

<sup>11</sup> https://github.com/gagolews/teaching-data/raw/master/other/wine_quality_all.csv

注意 (*) 除了训练/验证/测试集划分，我们可以使用各种交叉验证技术，特别是在较小的数据集上。例如，在5折交叉验证中，我们将原始训练集随机分成五个不相交的部分：A、B、C、D、E（大小大致相同）。我们使用每四个部分的组合作为训练集，剩余部分作为验证集，我们为其生成预测，然后计算，例如，F度量：

| 训练集 | 验证集 | F度量 |
| :--- | :--- | :--- |
| B ∪ C ∪ D ∪ E | A | F_A |
| A ∪ C ∪ D ∪ E | B | F_B |
| A ∪ B ∪ D ∪ E | C | F_C |
| A ∪ B ∪ C ∪ E | D | F_D |
| A ∪ B ∪ C ∪ D | E | F_E |

最后，我们可以确定平均F度量，(F_A + F_B + F_C + F_D + F_E)/5，作为评估不同分类器质量的基础。

一旦选择了最佳分类器，我们可以使用整个训练样本来拟合最终模型，然后考虑单独的测试样本来评估其质量。

此外，对于高度不平衡的标签，可能需要某种形式的分层抽样。这类问题通常在更高级的统计学习课程中探讨。

**练习 12.18** (**) 重做练习12.17，但这次最大化通过5折交叉验证获得的F度量。

### 12.4 聚类任务 (*)

到目前为止，我们一直隐含地假设每个数据集来自单一的同质分布，或者我们有一个分类变量自然地定义了我们可以将数据集划分成的组。然而，情况可能是我们得到一个来自混合分布的样本，其中一些子集表现不同，但根本没有提供分组变量（例如，我们有身高和体重数据，但没有关于受试者性别的信息）。

聚类方法（也称为分割或量化；参见，例如，[2, 100]）仅基于点的相对密度的空间结构将数据集划分为组。在下面提到的k-均值方法中，聚类结构是基于点到k个精心选择的组质心的接近程度来确定的；参见第8.4.2节。

#### 12.4.1 K-means 方法 (*)

固定 $k \geq 2$。在 $k$-means 方法$^{12}$中，我们寻找 $k$ 个枢轴点，$\boldsymbol{c}_1, \boldsymbol{c}_2, \dots, \boldsymbol{c}_k \in \mathbb{R}^m$，使得 $\boldsymbol{X} \in \mathbb{R}^{n \times m}$ 中的输入点与其最近枢轴点之间的平方距离之和最小化：

$$\text{minimise} \sum_{i=1}^n \min \left\{ \|\boldsymbol{x}_{i, \cdot} - \boldsymbol{c}_1\|^2, \|\boldsymbol{x}_{i, \cdot} - \boldsymbol{c}_2\|^2, \dots, \|\boldsymbol{x}_{i, \cdot} - \boldsymbol{c}_k\|^2 \right\} \quad \text{w.r.t. } \boldsymbol{c}_1, \boldsymbol{c}_2, \dots, \boldsymbol{c}_k.$$

让我们引入*标签向量* $\boldsymbol{l}$，使得：

$$l_i = \arg \min_j \|\boldsymbol{x}_{i, \cdot} - \boldsymbol{c}_j\|^2,$$

即，它是离 $\boldsymbol{x}_{i, \cdot}$ 最近的枢轴点的索引。

我们将所有满足 $l_i = j$ 的点 $\boldsymbol{x}_{i, \cdot}$ 视为属于同一个、第 $j$ 个*簇*（点组）。这样，$\boldsymbol{l}$ 定义了将原始数据集划分为 $k$ 个非空、互不相交子集的*划分*。

现在，上述优化任务可以等价地重写为：

$$\text{minimise} \sum_{i=1}^n \|\boldsymbol{x}_{i, \cdot} - \boldsymbol{c}_{l_i}\|^2 \quad \text{w.r.t. } \boldsymbol{c}_1, \boldsymbol{c}_2, \dots, \boldsymbol{c}_k.$$

我们将目标函数称为（总）*簇内平方和*（WCSS）。这个版本看起来更容易，但这只是一种错觉：$l_i$ 依赖于 $\boldsymbol{c}_j$。它们*一起*变化。我们只是让它们变得不那么显式了。

可以证明，给定一个表示划分的固定标签向量 $\boldsymbol{l}$，$\boldsymbol{c}_j$ 必须是分配给它的点的*质心*（第 8.4.2 节）：

$$\boldsymbol{c}_j = \frac{1}{n_j} \sum_{i: l_i = j} \boldsymbol{x}_{i, \cdot},$$

其中 $n_j = |\{i : l_i = j\}|$ 给出了满足 $l_i = j$ 的 $i$ 的数量，即第 $j$ 个簇的大小。

这里有一个示例数据集（散点图见下文）：

```python
X = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/blobs1.txt", delimiter=",")
```

我们可以调用 `scipy.cluster.vq.kmeans2` 来寻找 $k = 2$ 个簇：

> 12 我们不必用 $k$ 来表示簇的数量。我们也可以讨论 2-means、3-means、$l$-means 或 $\bar{u}$-means 方法。然而，一些主流从业者将 $k$-means 视为一种品牌名称，因此我们最好避免增加他们的困惑。另一个广为人知的算法称为模糊（加权）$c$-means [7]。

```python
import scipy.cluster.vq
C, l = scipy.cluster.vq.kmeans2(X, 2)
```

发现的簇中心存储在一个具有 $k$ 行和 $m$ 列的矩阵中，即第 $j$ 行给出 $\mathbf{c}_j$。

```python
C
## array([[ 0.99622971,  1.052801  ],
##        [-0.90041365, -1.08411794]])
```

标签向量是：

```python
l
## array([1, 1, 1, ..., 0, 0, 0], dtype=int32)
```

像 Python 中通常一样，索引从 0 开始。所以对于 $k = 2$，我们只得到标签 0 和 1。

图 12.10 描绘了两个簇以及簇质心。我们使用 $l$ 作为 `my_colours[l]` 中的颜色选择器（这是基于整数向量索引的一个巧妙实例）。看起来我们正确地发现了这个数据集非常自然的划分为两个簇。

```python
plt.scatter(X[:, 0], X[:, 1], c=np.array(["black", "#DF536B"])[l])
plt.plot(C[:, 0], C[:, 1], "yX")
plt.axis("equal")
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_331_0.png)

图 12.10. 由 $k$-means 方法发现的两个簇。簇质心被单独标记。

以下是簇的大小：

```python
np.bincount(l)  # 或者，例如，pd.Series(l).value_counts()
## array([1017, 1039])
```

标签向量 l 可以作为新列添加到数据集中。以下是预览：

```python
Xl = pd.DataFrame(dict(X1=X[:, 0], X2=X[:, 1], l=l))
Xl.sample(5, random_state=42)  # 一些随机选择的行
##          X1        X2  l
## 184  -0.973736 -0.417269  1
## 1724  1.432034  1.392533  0
## 251  -2.407422 -0.302862  1
## 1121  2.158669 -0.000564  0
## 1486  2.060772  2.672565  0
```

我们现在可以享受我们到目前为止讨论的所有分组数据处理技术。特别是，计算按列的平均值得到的正是上述簇质心：

```python
Xl.groupby("l").mean()
##          X1        X2
## l
## 0  0.996230  1.052801
## 1 -0.900414 -1.084118
```

标签向量 l 可以通过计算所有点与质心之间的距离，然后选择最近枢轴点的索引来重新创建：

```python
l_test = np.argmin(scipy.spatial.distance.cdist(X, C), axis=1)
np.all(l_test == l)  # 验证它们是否相同
## True
```

> **重要** 根据构造<sup>13</sup>，*k*-means 方法只能检测凸形簇（如高斯斑点）。

**练习 12.19** 对 *wut_isolation*<sup>14</sup> 数据集执行聚类，并注意从几何角度来看，返回的簇是多么荒谬。

**练习 12.20** 确定 *wut_twosplashes*<sup>15</sup> 数据集的聚类，并在散点图上显示结果。将它们与在数据集标准化版本上获得的结果进行比较。回顾我们关于欧几里得距离及其在图表宽高比不是 1:1 时感知受到干扰的说法。

> **注意** (*) 一个比 *k*-最近邻更简单的分类器建立在最近质心的概念之上。也就是说，它首先确定每个类别中点的质心（按分量计算的算术平均值）。然后，一个新点（来自测试集）被分配到其质心最近的类别。这种分类器的实现留给读者作为一个相当直接的练习。作为一个应用，我们建议使用它来将 $k$-means 方法（对于不同的 $k$）生成的结果外推到以前未观察到的数据，例如密集等距网格上的所有点。

<sup>13</sup> (*) 以及它与 Voronoi 图的关系。
<sup>14</sup> https://github.com/gagolews/teaching-data/raw/master/clustering/wut_isolation.csv
<sup>15</sup> https://github.com/gagolews/teaching-data/raw/master/clustering/wut_twosplashes.csv

#### 12.4.2 求解 $k$-means 是困难的 ($^*$)

不幸的是，$k$-means 方法——识别使总簇内平方和最小化的标签向量/簇中心——依赖于解决一个计算上困难的组合优化问题（例如，[59]）。换句话说，对于较大的 $n$ 和 $k$，寻找*真正*（即全局）最优解需要不切实际的长时间。

因此，我们必须依赖一些近似算法，它们都有一个共同的缺点。也就是说，无论它们返回什么，都可能是*次优的*。因此，它们可能构成一个可能无意义的解决方案。

`scipy.cluster.vq.kmeans2` 的文档当然是诚实的。它指出该方法*试图最小化观测值与质心之间的欧几里得距离*。此外，实现类似算法的 `sklearn.cluster.KMeans` 提到该过程*非常快 [...]，但它会陷入局部最小值*。*这就是为什么多次重启它可能有用*。

为了理解这一切意味着什么，更详细地研究这个问题将非常有教育意义。这是因为所讨论的聚类方法并不是数据科学中唯一的难题（在 AIC 或 BIC 方面选择线性回归中独立变量的最优集是另一个例子）。

#### 12.4.3 Lloyd 算法 ($^*$)

从技术上讲，不存在所谓的 *$k$-means 算法*。有许多基于众多不同启发式方法的程序试图解决 $k$-means *问题*。不幸的是，它们都不完美。这是不可能的。

也许最广为人知且最容易理解的方法传统上归功于 Lloyd [62]。它基于不动点迭代。对于给定的 $\mathbf{X} \in \mathbb{R}^{n \times m}$ 和 $k \geq 2$：

1.  随机选择初始簇中心 $\boldsymbol{c}_1, \dots, \boldsymbol{c}_k$。
2.  对于数据集中的每个点 $\mathbf{x}_{i, \cdot}$，确定其最近中心的索引 $l_i$：
    $$l_i = \arg \min_j \|\mathbf{x}_{i, \cdot} - \boldsymbol{c}_j\|^2.$$
3.  计算由标签向量 $l$ 定义的簇的质心，即对于每个$j = 1, 2, \dots, k:$

$$c_j = \frac{1}{n_j} \sum_{i: l_i = j} x_{i, \cdot},$$

其中 $n_j = |\{i : l_i = j\}|$ 给出了第 $j$ 个簇的大小。

4.  如果目标函数（簇内平方和）自上次迭代以来没有显著变化（例如，上一次与当前损失值的绝对差小于 $10^{-9}$），则停止并返回当前的 $c_1, \dots, c_k$ 作为结果。否则，转到步骤 2。

**练习 12.21** ($^*$) 以函数 `kmeans(X, C)` 的形式实现 Lloyd 算法，其中 $X$ 是数据矩阵（$n \times m$），而 $C$ 是一个 $k \times m$ 矩阵，其行给出了初始聚类中心。

#### 12.4.4 局部最小值 ($^*$)

上述算法的构建方式意味着以下内容。

> **重要** Lloyd 方法保证其返回的中心 $c_1, \dots, c_k$ 无法通过重复算法的步骤 2 和 3 来显著改进。然而，这并不一定意味着它们产生了*全局*最优（可能的最好）的 WCSS。我们可能陷入一个*局部*最小值，在那里，在当前聚类中心的*邻域*内没有更好的定位；参见图 12.11。然而，如果我们放眼其外，我们可能会找到一个更优的解。

Lloyd 方法的一个变体在 `scipy.cluster.vq.kmeans2` 中给出，其中初始聚类中心是随机选择的。让我们通过分析 2016 年*可持续社会指数*<sup>16</sup> 数据集中的三个选定类别来测试其行为。

```python
ssi = pd.read_csv("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/ssi_2016_categories.csv",
    comment="#")
X = ssi.set_index("Country").loc[:,
    ["PersonalDevelopmentAndHealth", "WellBalancedSociety", "Economy"]
].rename({
        "PersonalDevelopmentAndHealth": "Health",
        "WellBalancedSociety": "Balance",
        "Economy": "Economy"
    }, axis=1)  # 重命名列
n = X.shape[0]
X.loc[["Australia", "Germany", "Poland", "United States"], :]  # 预览
```

```
##                Health    Balance    Economy
## Country
## Australia    8.590927  6.105539  7.593052
## Germany      8.629024  8.036620  5.575906
## Poland       8.265950  7.331700  5.989513
## United States 8.357395  5.069076  3.756943
```

这是一个三维数据集，其中每个点（行）对应一个不同的国家。让我们将其划分为 $k = 3$ 个簇。

```python
k = 3
np.random.seed(123)  # 可重复性很重要
C1, l1 = scipy.cluster.vq.kmeans2(X, k)
C1
```

```
## array([[7.99945084, 6.50033648, 4.36537659],
##        [7.6370645 , 4.54396676, 6.89893746],
##        [6.24317074, 3.17968018, 3.60779268]])
```

在返回的聚类中心处的目标函数（簇内平方和）等于：

```python
import scipy.spatial.distance
def get_wcss(X, C):
    D = scipy.spatial.distance.cdist(X, C)**2
    return np.sum(np.min(D, axis=1))
```

```python
get_wcss(X, C1)
```

```
## 446.5221283436733
```

这是可接受的还是不一定？我们无法判断。然而，我们能做的是再次运行算法，这次从一个不同的起点开始：

```python
np.random.seed(1234)  # 不同的种子 - 不同的初始中心
C2, l2 = scipy.cluster.vq.kmeans2(X, k)
C2
```

```
## array([[7.80779013, 5.19409177, 6.97790733],
##        [6.31794579, 3.12048584, 3.84519706],
##        [7.92606993, 6.35691349, 3.91202972]])
```

```python
get_wcss(X, C2)
```

```
## 437.51120966832775
```

这是一个更好的解（我们很幸运；它也可能更差）。但这是可能的最好解吗？同样，我们无法独自在黑暗中判断。

潜在的次优性是否会影响数据点的分组方式？在这里确实如此。让我们看看两个标签向量的列联表：

```python
pd.DataFrame(dict(l1=l1, l2=l2)).value_counts().unstack(fill_value=0)
```

```
## l2    0   1   2
## l1
## 0     8   0  43
## 1    39   6   0
## 2     0  57   1
```

> **重要** 聚类本质上是无序的。标签向量 (1, 1, 2, 2, 1, 3) 代表的聚类与标签向量 (3, 3, 2, 2, 3, 1) 和 (2, 2, 3, 3, 2, 1) 相同。

通过查看列联表，我们看到 l1 中的簇 0、1 和 2 分别对应于 l2 中的簇 2、0 和 1（通过某种多数投票）。我们可以重新标记 l1 中的元素以获得更可读的结果：

```python
l1p = np.array([2, 0, 1])[l1]
pd.DataFrame(dict(l1p=l1p, l2=l2)).value_counts().unstack(fill_value=0)
```

```
## l2    0   1   2
## l1p
## 0    39   6   0
## 1     0  57   1
## 2     8   0  43
```

这是一个改进。结果发现有 8+6+1 个国家被归类不同。我们绝对希望避免因不知道算法可能返回次优解而引发的外交危机。

**练习 12.22** (*) 确定哪些国家受到影响。

#### 12.4.5 随机重启 (*)

永远不会有保证，但我们可以通过简单地从许多随机选择的点多次重启该方法，并选择最佳<sup>17</sup>解（具有最小 WCSS 的那个）作为结果，来增加生成满意解的概率。

让我们进行 1000 次这样的*重启*：

```python
wcss, Cs = [], []
for i in range(1000):
    C, l = scipy.cluster.vq.kmeans2(X, k, seed=i)
    Cs.append(C)
    wcss.append(get_wcss(X, C))
```

局部最小值中的最佳值（再次，不保证是全局最小值）是：

```python
np.min(wcss)
```

```
## 437.51120966832775
```

它对应的聚类中心是：

```python
Cs[np.argmin(wcss)]
```

```
## array([[7.80779013, 5.19409177, 6.97790733],
##        [7.92606993, 6.35691349, 3.91202972],
##        [6.31794579, 3.12048584, 3.84519706]])
```

它们与上面的 C2 相同（标签排列除外）。我们毕竟很幸运<sup>18</sup>。

观察已识别的局部最小值处的目标函数分布非常有教育意义，可以看到，按比例来说，在这个数据集中，最终陷入一个相当差的解并不罕见；参见图 12.12。

```python
plt.hist(wcss, bins=100)
plt.show()
```

此外，图 12.13 描绘了算法收敛到的所有聚类中心。我们看到，我们不应该信任启发式求解器对 *k*-means 问题单次运行生成的结果。

> 示例 12.23 (*) *scikit-learn 包有一个类似于 Lloyd 的算法。该方法配备了 n_init 参数（默认为 10），该参数自动应用上述重启。*

<sup>17</sup> 如果我们有许多不同的启发式方法，每种方法都旨在逼近 *k*-means 问题的解，从实际角度来看，哪一个返回最佳解并不重要——它们只是我们实现更高目标的工具。理想情况下，我们可以多次运行所有这些方法，并获得对应于最小 WCSS 的结果。*尽最大努力*找到最优的聚类中心集至关重要——我们测试的方法越多，成功的机会就越大。

<sup>18</sup> 注意谁是伪随机数生成器种子的仁慈独裁者。

```python
import sklearn.cluster
np.random.seed(123)
km = sklearn.cluster.KMeans(k, n_init=10)
km.fit(X)
```

```
## KMeans(n_clusters=3, n_init=10)
```

```python
km.inertia_  # WCSS - 不是最优的！
```

```
## 437.5467188958928
```

尽管如此，仍然没有保证：这个解也是次优的。作为练习，传递 *n_init=100*、*n_init=1000* 和 *n_init=10000* 并确定返回的 WCSS。

> **注意** 理论上，**scikit-learn** 团队的开发人员在看到前面的结果时，可能会对算法进行调整，以便在包更新后，返回的最小值会更好。然而，这不能被视为错误修复，因为这里没有错误。改进此示例中的方法行为将导致其在其他示例中的退化。优化中没有免费午餐。

> **注意** 有些数据集比其他数据集表现更好。*k*-means 方法总体上相当可用，但我们必须始终保持谨慎。

我们建议至少执行 100 次随机重启。此外，如果数据分析报告没有说明执行的尝试次数，我们建议

![](img/b42e1a7cd7379b89aa232eff22c40592_339_0.png)

图 12.13. 我们的 k-means 算法收敛到的不同聚类中心的轨迹。其中一些显然不是最优的，因此必须多次重启该方法，以增加找到真正解的可能性。

假设结果是无意义的<sup>19</sup>。人们会抱怨我们太麻烦，但我们更清楚；可与规则#9进行比较。

**练习 12.24** 在 *sipu_unbalance*<sup>20</sup> 数据集上，从多个随机聚类中心集运行 *k*-means 方法，其中 *k* = 8。注意总簇内平方和的值。同时，绘制发现的聚类中心。它们合理吗？将这些结果与从以下接近全局最小值的聚类中心开始运行该方法的情况进行比较。

<sup>19</sup> 例如，R 的 `stats::kmeans` 自动使用 `nstart=1`。不幸的是，数据分析师只坚持使用默认参数的情况并不少见。
<sup>20</sup> https://github.com/gagolews/teaching-data/raw/master/clustering/sipu_unbalance.csv

$$\mathbf{C} = \left[\begin{array}{rr} -15 & 5 \\ -12 & 10 \\ -10 & 5 \\ 15 & 0 \\ 15 & 10 \\ 20 & 5 \\ 25 & 0 \\ 25 & 10 \end{array}\right].$$

## 12.5 延伸阅读

关于分类的总体性重要导论是 [48] 和 [9]。然而，正如我们之前所说，我们建议首先学习扎实的矩阵代数和数理统计课程，例如 [21, 40] 和 [22, 39, 41]。关于高级理论（概率论、信息论）结果，可参见 [10, 23] 等。

层次聚类算法（例如，参见 [33, 67]）也值得关注，因为它们不需要指定固定的聚类数量。此外，基于密度的算法（DBSCAN 及其变体）[13, 26, 60] 利用了我们在第 8.4.4 节介绍的固定半径搜索概念。

评估聚类结果质量的方法有很多，但它们的意义有限；相关讨论可参见 [37]。

## 12.6 练习

- **练习 12.25** *说出 `DataFrame.groupby` 方法返回的对象的数据类型。*
- **练习 12.26** *`GroupBy`、`DataFrameGroupBy` 和 `SeriesGroupBy` 类之间是什么关系？*
- **练习 12.27** *什么是相对 z 分数？我们如何计算它们？*
- **练习 12.28** *为什么以及何时准确率分数可能不是量化分类器性能的最佳方式？*
- **练习 12.29** *召回率和精确率有什么区别，从定义和最适用场景两方面说明。*
- **练习 12.30** *解释 k 近邻分类和回归算法是如何工作的。为什么我们说它们是无模型的？*
- **练习 12.31** *在 k 近邻分类的背景下，为什么在计算邻居标签的众数时，随机解决潜在的平局可能很重要？*
- **练习 12.32** *训练/测试集和训练/验证/测试集划分的目的是什么？*
- **练习 12.33** *给出总簇内平方和的公式。*
- **练习 12.34** *是否存在 k-means 方法无法检测到的聚类形状？*
- **练习 12.35** *为什么我们说求解 k-means 问题是困难的？*
- **练习 12.36** *为什么需要多次重启 Lloyd 算法？为什么不提及重启次数的数据分析报告不可信？*

# 13 访问数据库

**pandas** 便于处理适合内存且可以存储在单个 CSV 文件中的数据。然而，共享环境中的大型信息库通常会通过关系型（结构化）数据库（如 PostgreSQL 或 MariaDB）或各种商业产品提供给我们。

最常见的是，我们使用 SQL（结构化查询语言）来定义我们想要分析的数据块<sup>1</sup>。然后，我们以 **pandas** 数据框的形式从数据库驱动程序中获取它们。这使我们能够执行已经熟悉的操作，例如各种转换或可视化。

下面我们使用 SQLite<sup>2</sup> 快速介绍 SQL 的基础知识，SQLite 是一个轻量级、平面文件、无服务器的开源数据库管理系统。总的来说，SQLite 是适合存储在单台计算机磁盘上的数百或数千 GB 数据的合理选择。这对于我们的数据科学项目或构建更复杂的解决方案原型来说绰绰有余。

> **重要** 在本章中，我们将学习 SQL 的语法非常易读：它是基于自然（英语）语言建模的。本介绍的目的不是编写自己的查询或设计新的数据库。后者由单独的数据库系统课程涵盖；例如，参见 [16, 20]。

## 13.1 示例数据库

在本章中，我们将使用问答网站 Travel Stack Exchange<sup>3</sup> 的简化数据转储，我们于 2017-10-31 下载<sup>4</sup>了它。它由五个独立的数据框组成。

<sup>1</sup> 从技术上讲，有方法可以使用 **pandas** 处理不适合内存的数据。然而，SQL 通常是更通用的选择。如果我们数据太多，我们总是可以获取它们的随机样本（这就是统计学的用途）或在服务器端预聚合信息。这对于大多数中级用户来说应该足够了。
<sup>2</sup> https://sqlite.org/
<sup>3</sup> https://travel.stackexchange.com/
<sup>4</sup> https://archive.org/details/stackexchange

首先，Tags 提供了主题类别（TagName）以及有多少问题提及它们（Count）：

```
Tags = pd.read_csv("https://raw.githubusercontent.com/gagolews/" + 
    "teaching-data/master/travel_stackexchange_com_2017/Tags.csv.gz",
    comment="#")
Tags.head(3)
##    Count  ExcerptPostId  Id    TagName  WikiPostId
## 0    104         2138.0   1    cruising      2137.0
## 1     43          357.0   2   caribbean       356.0
## 2     43          319.0   4   vacations       318.0
```

其次，Users 提供了注册用户的信息。

```
Users = pd.read_csv("https://raw.githubusercontent.com/gagolews/" + 
    "teaching-data/master/travel_stackexchange_com_2017/Users.csv.gz",
    comment="#")
Users.head(3)
##    AccountId  Age            CreationDate  ...  Reputation  UpVotes  Views
## 0       -1.0  NaN  2011-06-21T15:16:44.253  ...         1.0   2472.0    0.0
## 1        2.0  40.0  2011-06-21T20:10:03.720  ...       101.0      1.0   31.0
## 2     7598.0  32.0  2011-06-21T20:11:02.490  ...       101.0      1.0   14.0
##
## [3 rows x 11 columns]
```

第三，Badges 记录了授予用户（UserId）的所有奖励，以表彰他们参与各种值得称赞的活动：

```
Badges = pd.read_csv("https://raw.githubusercontent.com/gagolews/" + 
    "teaching-data/master/travel_stackexchange_com_2017/Badges.csv.gz",
    comment="#")
Badges.head(3)
##    Class                    Date  Id           Name  TagBased  UserId
## 0      3  2011-06-21T20:16:48.910   1  Autobiographer     False       2
## 1      3  2011-06-21T20:16:48.910   2  Autobiographer     False       3
## 2      3  2011-06-21T20:16:48.910   3  Autobiographer     False       4
```

第四，Posts 列出了所有问题和答案（后者的 ParentId 未设置为 NaN）。

```
Posts = pd.read_csv("https://raw.githubusercontent.com/gagolews/" + 
    "teaching-data/master/travel_stackexchange_com_2017/Posts.csv.gz",
    comment="#")
Posts.head(3)
##    AcceptedAnswerId  ...  ViewCount
## 0             393.0  ...      419.0
## 1               NaN  ...     1399.0
## 2               NaN  ...        NaN
##
## [3 rows x 17 columns]
```

第五，Votes 列出了所有帖子的所有赞成票（VoteTypeId 等于 2）和反对票（VoteTypeId 为 3）。

```
Votes = pd.read_csv("https://raw.githubusercontent.com/gagolews/" + 
    "teaching-data/master/travel_stackexchange_com_2017/Votes.csv.gz",
    comment="#")
Votes.head(3)
##    BountyAmount          CreationDate  Id  PostId  UserId  VoteTypeId
## 0          NaN  2011-06-21T00:00:00.000   1       1     NaN           2
## 1          NaN  2011-06-21T00:00:00.000   2       1     NaN           2
## 2          NaN  2011-06-21T00:00:00.000   3       2     NaN           2
```

**练习 13.1** 有关每列的详细描述，请参阅 README<sup>5</sup> 文件。注意，行由其各自的 Id 唯一定义。它们是数据框之间的关系，例如 Users.Id 与 Badges.UserId，Posts.Id 与 Votes.PostId 等。此外，出于隐私原因，某些用户 Id 可能缺失。在这种情况下，它们被编码为非数字；参见第 15 章。

## 13.2 将数据导出到数据库

让我们与一个新的 SQLite 数据库建立连接。在我们的例子中，这将是存储在计算机磁盘上的一个普通文件：

```
import tempfile, os.path
dbfile = os.path.join(tempfile.mkdtemp(), "travel.db")
print(dbfile)
## /tmp/tmpc7497eu4/travel.db
```

它定义了数据库将要存储的文件路径（参见第 13.6.1 节）。我们使用本地文件系统（我们在 Linux 上）临时目录 /tmp 中的一个随机生成的文件名。这只是一个愉快的练习，我们之后不会使用这个数据库。读者可能更喜欢设置相对于当前工作目录（由 os.getcwd 给出）的文件名，例如 dbfile = "travel.db"。

我们现在可以连接到数据库：

```
import sqlite3
conn = sqlite3.connect(dbfile)
```

现在可以查询数据库：我们可以添加新表、插入新行和检索记录。

<sup>5</sup> https://github.com/gagolews/teaching-data/raw/master/travel_stackexchange_com_2017/README.md

**重要提示** 最后，我们不能忘记调用 `conn.close()`。

我们的数据已经是 **pandas** 数据框的形式。因此，将它们导出到数据库非常简单。我们只需要对 **pandas.DataFrame.to_sql** 方法进行一系列调用。

```python
Tags.to_sql("Tags", conn, index=False)
Users.to_sql("Users", conn, index=False)
Badges.to_sql("Badges", conn, index=False)
Posts.to_sql("Posts", conn, index=False)
Votes.to_sql("Votes", conn, index=False)
```

> **注意** (*) 可以通过以相当大但不过大的分块读取数据，来导出不适合内存的数据。特别是 **pandas.read_csv** 有 `nrows` 参数，允许我们从文件连接中读取若干行；参见第 13.6.4 节。然后，可以使用 `pandas.DataFrame.to_sql(..., if_exists="append")` 将新行追加到现有表中。

导出数据也可以不使用 **pandas** 完成，例如，当数据需要从 XML 或 JSON 文件中获取（参见第 13.5 节）并逐行手动处理时。中级 SQL 用户可以调用 `conn.execute("CREATE TABLE t...")`，然后调用 `conn.executemany("INSERT INTO t VALUES(?, ?, ?)", l)`，最后调用 `conn.commit()`。这将创建一个新表（此处命名为 `t`），并用记录列表（例如，以元组或 **numpy** 向量的形式）填充。更多详情，请参阅 **sqlite3** 包的手册<sup>6</sup>。

## 13.3 SQL 与 pandas 练习

我们可以使用 **pandas** 以数据框的形式获取任何 SQL 查询的结果。例如：

```python
pd.read_sql_query("""
    SELECT * FROM Tags LIMIT 3
""", conn)
##    Count  ExcerptPostId  Id    TagName  WikiPostId
## 0    104         2138.0   1    cruising      2137.0
## 1     43          357.0   2   caribbean       356.0
## 2     43          319.0   4   vacations       318.0
```

<sup>6</sup> https://docs.python.org/3/library/sqlite3.html

此查询从 Tags 表中选择了所有列（SELECT *）和前三行（LIMIT 3）。

**练习 13.2** 对于上述及下文所有 SQL 查询，编写使用 *pandas* 函数和方法生成相同结果的等效 Python 代码。在每种情况下，可能有不止一种同样好的解决方案。如果对查询的含义有任何疑问，请参阅 [SQLite 文档](https://sqlite.org/lang.html)。示例解答在本节末尾提供。

**示例 13.3** 对于参考查询：

```python
res1a = pd.read_sql_query("""
    SELECT * FROM Tags LIMIT 3
""", conn)
```

等效的 *pandas* 实现可能如下所示：

```python
res1b = Tags.head(3)
```

要验证结果是否相等，我们可以调用：

```python
pd.testing.assert_frame_equal(res1a, res1b)  # 无错误 == 通过
```

没有错误消息意味着测试通过。*assert_frame_equal* 函数的优点在于它忽略了算术运算引入的小的舍入误差。

尽管如此，*pandas* 生成的结果可能在行顺序上有所不同。在这种情况下，在调用 *pandas.testing.assert_frame_equal* 之前，我们可以对两个数据框都调用 *DataFrame.sort_values*，根据一个或两个选定的列进行排序。

### 13.3.1 过滤

**练习 13.4** 从 Tags 中，选择 TagName 和 Count 两列，以及 TagName 等于提供的三个选项之一的行。

```python
res2a = pd.read_sql_query("""
    SELECT TagName, Count
    FROM Tags
    WHERE TagName IN ('poland', 'australia', 'china')
""", conn)
res2a
##          TagName  Count
## 0          china    443
## 1      australia    411
## 2         poland    139
```

提示：使用 *pandas.Series.isin*。

**练习 13.5** 从 Posts 中选择一组列，其行满足给定的一组条件。

```python
res3a = pd.read_sql_query("""
    SELECT Title, Score, ViewCount, FavoriteCount
    FROM Posts
    WHERE PostTypeId=1 AND
        ViewCount>=10000 AND
        FavoriteCount BETWEEN 35 AND 100
""", conn)
res3a
```

```
## Title ... FavoriteCount
## 0 When traveling to a country with a different c... ... 35.0
## 1 How can I do a "broad" search for flights? ... 49.0
## 2 Tactics to avoid getting harassed by corrupt p... ... 42.0
## 3 Flight tickets: buy two weeks before even duri... ... 36.0
## 4 OK we're all adults here, so really, how on ea... ... 79.0
## 5 How to intentionally get denied entry to the U... ... 53.0
## 6 How do you know if Americans genuinely/literal... ... 79.0
## 7 OK, we are all adults here, so what is a bidet... ... 38.0
## 8 How to cope with too slow Wi-Fi at hotel? ... 41.0
##
## [9 rows x 4 columns]
```

### 13.3.2 排序

**练习 13.6** 从 Posts 中选择 Title 和 Score 列，其中 ParentId 为空（即该帖子实际上是一个问题）且 Title 已定义。然后，按 Score 列降序（降序）对结果进行排序。最后，只返回前五行（例如，得分最高的五个问题）。

```python
res4a = pd.read_sql_query("""
    SELECT Title, Score
    FROM Posts
    WHERE ParentId IS NULL AND Title IS NOT NULL
    ORDER BY Score DESC
    LIMIT 5
""", conn)
res4a
```

```
## Title Score
## 0 OK we're all adults here, so really, how on ea... 306
## 1 How do you know if Americans genuinely/literal... 254
## 2 How to intentionally get denied entry to the U... 219
## 3 Why are airline passengers asked to lift up wi... 210
## 4 Why prohibit engine braking? 178
```

提示：使用 pandas.DataFrame.sort_values 和 numpy.isnan 或 pandas.isnull。

### 13.3.3 去除重复项

**练习 13.7** 获取 Id=23 用户的所有唯一徽章名称。

```python
res5a = pd.read_sql_query("""
    SELECT DISTINCT Name
    FROM Badges
    WHERE UserId=23
""", conn)
res5a
```

```
##                     Name
## 0              Supporter
## 1                Student
## 2                Teacher
## 3                Scholar
## 4                  Beta
## 5         Nice Question
## 6                 Editor
## 7           Nice Answer
## 8              Yearling
## 9      Popular Question
## 10           Taxonomist
## 11      Notable Question
```

提示：使用 pandas.DataFrame.drop_duplicates。

**练习 13.8** 对于授予 Id=23 用户的每个徽章，提取授予年份并将其存储在名为 Year 的新列中。然后，只选择唯一的 (Name, Year) 对。

```python
res6a = pd.read_sql_query("""
    SELECT DISTINCT
        Name,
        CAST(strftime('%Y', Date) AS FLOAT) AS Year
    FROM Badges
    WHERE UserId=23
""", conn)
res6a
```

```
##                     Name    Year
## 0              Supporter  2011.0
## 1                Student  2011.0
## 2                Teacher  2011.0
## 3                Scholar  2011.0
## 4                  Beta  2011.0
## 5         Nice Question  2011.0
## 6                 Editor  2012.0
## 7           Nice Answer  2012.0
## 8              Yearling  2012.0
## 9         Nice Question  2012.0
## 10        Nice Question  2013.0
## 11             Yearling  2013.0
## 12      Popular Question  2014.0
## 13             Yearling  2014.0
## 14           Taxonomist  2014.0
## 15      Notable Question  2015.0
## 16         Nice Question  2017.0
```

提示：使用 `Badges.Date.astype("datetime64[s]").dt.strftime("%Y").astype("float")`；参见第 16 章。

### 13.3.4 分组与聚合

**练习 13.9** 统计 Id=23 用户获得的每种类型徽章的数量。同时，对于每种徽章类型，计算获得年份的最小值、平均值和最大值。只返回前四个徽章（按数量排序）。

```python
res7a = pd.read_sql_query("""
    SELECT
        Name,
        COUNT(*) AS Count,
        MIN(CAST(strftime('%Y', Date) AS FLOAT)) AS MinYear,
        AVG(CAST(strftime('%Y', Date) AS FLOAT)) AS MeanYear,
        MAX(CAST(strftime('%Y', Date) AS FLOAT)) AS MaxYear
    FROM Badges
    WHERE UserId=23
    GROUP BY Name
    ORDER BY Count DESC
    LIMIT 4
""", conn)
res7a
```

```
##                     Name  Count  MinYear  MeanYear  MaxYear
## 0          Nice Question      4   2011.0   2013.25   2017.0
## 1              Yearling      3   2012.0   2013.00   2014.0
## 2      Popular Question      3   2014.0   2014.00   2014.0
## 3      Notable Question      2   2015.0   2015.00   2015.0
```

**练习 13.10** 统计 Id=23 用户获得的徽章中，(Name, Year) 对的唯一组合有多少个。然后，只返回 Count 大于 1 的行，并按 Count 降序对结果排序。换句话说，列出在任何给定年份中获得超过一次的徽章。

```python
res8a = pd.read_sql_query("""
    SELECT
        Name,
        CAST(strftime('%Y', Date) AS FLOAT) AS Year,
        COUNT(*) AS Count
    FROM Badges
    WHERE UserId=23
    GROUP BY Name, Year
```

HAVING Count > 1
ORDER BY Count DESC
""", conn)
res8a
##    Name  Year  Count
## 0  Popular Question  2014.0  3
## 1  Notable Question  2015.0  2

请注意，WHERE 在 GROUP BY 之前执行，而 HAVING 则在其后应用。

### 13.3.5 连接

练习 13.11 连接（合并）Tags、Posts 和 Users 表，筛选出所有 OwnerUserId 不等于 -1（即由“活跃”用户创建的标签）的帖子。返回 Tags.Count 最高的前六条记录。

```python
res9a = pd.read_sql_query("""
    SELECT Tags.TagName, Tags.Count, Posts.OwnerUserId,
           Users.Age, Users.Location, Users.DisplayName
    FROM Tags
    JOIN Posts ON Posts.Id=Tags.WikiPostId
    JOIN Users ON Users.AccountId=Posts.OwnerUserId
    WHERE OwnerUserId != -1
    ORDER BY Tags.Count DESC, Tags.TagName ASC
    LIMIT 6
""", conn)
res9a
##    TagName  Count  ...  Location  DisplayName
## 0  canada  802  ...  Mumbai, India  hitec
## 1  europe  681  ...  Philadelphia, PA  Adam Tuttle
## 2  visa-refusals  554  ...  New York, NY  Benjamin Pollack
## 3  australia  411  ...  Mumbai, India  hitec
## 4  eu  204  ...  Philadelphia, PA  Adam Tuttle
## 5  new-york-city  204  ...  Mumbai, India  hitec
##
## [6 rows x 6 columns]
```

练习 13.12 首先，创建一个名为 UpVotesTab 的辅助（临时）表，用于存储每个帖子收到的点赞数（VoteTypeId=2）信息。然后，将此表与 Posts 表连接（合并），并获取获得最多点赞的五个问题（PostTypeId=1）的一些详细信息。

```python
res10a = pd.read_sql_query("""
    SELECT UpVotesTab.*, Posts.Title FROM
    (
        SELECT PostId, COUNT(*) AS UpVotes
        FROM Votes
        WHERE VoteTypeId=2
        GROUP BY PostId
    ) AS UpVotesTab
    JOIN Posts ON UpVotesTab.PostId=Posts.Id
    WHERE Posts.PostTypeId=1
    ORDER BY UpVotesTab.UpVotes DESC LIMIT 5
""", conn)
res10a
##    PostId  UpVotes                                              Title
## 0    3080      307  OK we're all adults here, so really, how on ea...
## 1   38177      254  How do you know if Americans genuinely/literal...
## 2   24540      221  How to intentionally get denied entry to the U...
## 3   20207      211  Why are airline passengers asked to lift up wi...
## 4   96447      178                          Why prohibit engine braking?
```

### 13.3.6 练习解答

本节提供上述练习的示例解答。

**示例 13.13** *要获得与 res2a 等效的结果，我们仅需基本过滤：*

```python
res2b = (
    Tags.
    loc[
        Tags.TagName.isin(["poland", "australia", "china"]),
        ["TagName", "Count"]
    ].
    reset_index(drop=True)
)
```

让我们验证两个数据框是否相同：

```python
pd.testing.assert_frame_equal(res2a, res2b)  # no error == OK
```

**示例 13.14** *要仅用 pandas 生成 res3a，我们需要使用 loc[...] 进行一些更复杂的过滤：*

```python
res3b = (
    Posts.
    loc[
        (Posts.PostTypeId == 1) & (Posts.ViewCount >= 10000) &
        (Posts.FavoriteCount >= 35) & (Posts.FavoriteCount <= 100),
        ["Title", "Score", "ViewCount", "FavoriteCount"]
    ].
    reset_index(drop=True)
)
pd.testing.assert_frame_equal(res3a, res3b)  # no error == OK
```

**示例 13.15** *对于 res4a，我们只需进行一些过滤和排序：*

```python
res4b = (
    Posts.
    loc[
        Posts.ParentId.isna() & (~Posts.Title.isna()),
        ["Title", "Score"]
    ].
    sort_values("Score", ascending=False).
    head(5).
    reset_index(drop=True)
)
pd.testing.assert_frame_equal(res4a, res4b)  # no error == OK
```

**示例 13.16** res5a 的关键是 pandas.DataFrame.drop_duplicates 方法：

```python
res5b = (
    Badges.
    loc[Badges.UserId == 23, ["Name"]].
    drop_duplicates().
    reset_index(drop=True)
)
pd.testing.assert_frame_equal(res5a, res5b)  # no error == OK
```

**示例 13.17** 对于 res6a，我们首先需要在 Badges 的副本中添加一个新列：

```python
Badges2 = Badges.copy()  # otherwise we would destroy the original object
Badges2.loc[:, "Year"] = (
    Badges2.Date.astype("datetime64[s]").dt.strftime("%Y").astype("float")
)
```

然后，我们应用一些基本过滤并移除重复行：

```python
res6b = (
    Badges2.
    loc[Badges2.UserId == 23, ["Name", "Year"]].
    drop_duplicates().
    reset_index(drop=True)
)
pd.testing.assert_frame_equal(res6a, res6b)  # no error == OK
```

**示例 13.18** 对于 res7a，我们可以使用 pandas.DataFrameGroupBy.aggregate：

```python
Badges2 = Badges.copy()
Badges2.loc[:, "Year"] = (
    Badges2.Date.astype("datetime64[s]").dt.strftime("%Y").astype("float")
)
res7b = (
    Badges2.
    loc[Badges2.UserId == 23, ["Name", "Year"]].
    groupby("Name")["Year"].
    aggregate([len, "min", "mean", "max"]).
    sort_values("len", ascending=False).
    head(4).
    reset_index()
)
res7b.columns = ["Name", "Count", "MinYear", "MeanYear", "MaxYear"]
```

如果我们没有将 Year 转换为浮点数，我们将得到一个无意义的平均年份，且不会有任何警告。

不幸的是，res7a 和 res7b 中的行顺序不同。为了测试，我们需要以相同的方式重新排序它们：

```python
pd.testing.assert_frame_equal(
    res7a.sort_values(["Name", "Count"]).reset_index(drop=True),
    res7b.sort_values(["Name", "Count"]).reset_index(drop=True)
)  # no error == OK
```

**示例 13.19** 对于 res8a，我们首先计算每个组中的值数量：

```python
Badges2 = Badges.copy()
Badges2.loc[:, "Year"] = (
    Badges2.Date.astype("datetime64[s]").dt.strftime("%Y").astype("float")
)
res8b = (
    Badges2.
    loc[ Badges2.UserId == 23, ["Name", "Year"] ].
    groupby(["Name", "Year"]).
    size().
    rename("Count").
    reset_index()
)
```

HAVING 部分在 WHERE 和 GROUP BY 之后执行。

```python
res8b = (
    res8b.
    loc[ res8b.Count > 1, : ].
    sort_values("Count", ascending=False).
    reset_index(drop=True)
)
pd.testing.assert_frame_equal(res8a, res8b)  # no error == OK
```

**示例 13.20** 要获得与 res9a 等效的结果，我们需要将 Posts 与 Tags 合并，然后将结果与 Users 合并：

```python
res9b = pd.merge(Posts, Tags, left_on="Id", right_on="WikiPostId")
res9b = pd.merge(Users, res9b, left_on="AccountId", right_on="OwnerUserId")
```

然后，进行一些过滤和排序即可：

```python
res9b = (
    res9b.
    loc[
        (res9b.OwnerUserId != -1) & (~res9b.OwnerUserId.isna()),
        ["TagName", "Count", "OwnerUserId", "Age", "Location", "DisplayName"]
    ].
    sort_values(["Count", "TagName"], ascending=[False, True]).
    head(6).
    reset_index(drop=True)
)
```

在 SQL 中，“不等于 -1”意味着 IS NOT NULL。

```python
pd.testing.assert_frame_equal(res9a, res9b)  # no error == OK
```

**示例 13.21** 要获得与 res10a 等效的结果，我们首先需要创建一个对应于子查询的辅助数据框。

```python
UpVotesTab = (
    Votes.
    loc[Votes.VoteTypeId==2, :].
    groupby("PostId").
    size().
    rename("UpVotes").
    reset_index()
)
```

现在：

```python
res10b = pd.merge(UpVotesTab, Posts, left_on="PostId", right_on="Id")
res10b = (
    res10b.
    loc[res10b.PostTypeId==1, ["PostId", "UpVotes", "Title"]].
    sort_values("UpVotes", ascending=False).
    head(5).
    reset_index(drop=True)
)
pd.testing.assert_frame_equal(res10a, res10b)  # no error == OK
```

## 13.4 关闭数据库连接

我们说过不应该忘记：

```python
conn.close()
```

这给人一种了结的感觉。真是如释重负。

## 13.5 Web 的常见数据序列化格式

CSV 文件是在不同编程和数据分析环境之间交换*表格*数据的通用方式。

对于非结构化或非表格结构的数据，XML 和 JSON（及其超集 YAML）是常见的选择格式，特别是用于与不同的 Web API 通信。

为确保我们能够获取这些格式的数据，我们建议解决以下练习。遗憾的是，这通常需要一些相当繁琐的劳动，既非艺术也非科学；另见 [92] 和 [19]。

**练习 13.22** *考虑用于访问<sup>8</sup>澳大利亚维多利亚州墨尔本路边停车位传感器数据的 Web API。使用 `json` 包，将 JSON 格式的数据<sup>9</sup>转换为数据框。*

**练习 13.23** *澳大利亚辐射防护与核安全局发布<sup>10</sup>不同澳大利亚城市的紫外线数据。使用 `xml` 包，将此 XML 数据集<sup>11</sup>转换为数据框。*

**练习 13.24** (*) *查看包含 20 世纪古典作曲家列表<sup>12</sup>的英文维基百科文章。使用 `pandas.read_html`，将其中包含的气候数据表转换为数据框。*

**练习 13.25** (*) *使用 `lxml` 包，编写一个函数，将给定维基百科文章（例如，此文章<sup>13</sup>）中的每个项目符号列表转换为字符串列表。*

**练习 13.26** (***) *导入一个你感兴趣的 Stack Exchange<sup>14</sup> 站点的存档版本，并将其存储在 SQLite 数据库中。你可以在此处<sup>15</sup>找到相关的数据转储。*

**练习 13.27** (***) *下载<sup>16</sup>并导入一个由维基媒体基金会<sup>17</sup>托管的维基（例如，整个英文维基百科）的存档版本，以便将其存储在 SQLite 数据库中。*

<sup>8</sup> https://data.melbourne.vic.gov.au/explore/dataset/on-street-parking-bay-sensors/api
<sup>9</sup> https://data.melbourne.vic.gov.au/api/explore/v2.1/catalog/datasets/on-street-parking-bay-sensors/exports/json
<sup>10</sup> https://www.arpansa.gov.au/our-services/monitoring/ultraviolet-radiation-monitoring/ultraviolet-radiation-data-information
<sup>11</sup> https://uvdata.arpansa.gov.au/xml/uvvalues.xml
<sup>12</sup> https://en.wikipedia.org/wiki/List_of_20th-century_classical_composers
<sup>13</sup> https://en.wikipedia.org/wiki/Category:Fr%C3%A9d%C3%A9ric_Chopin
<sup>14</sup> https://stackexchange.com/
<sup>15</sup> https://archive.org/details/stackexchange
<sup>16</sup> https://meta.wikimedia.org/wiki/Data_dumps
<sup>17</sup> https://wikimediafoundation.org/

## 13.6 处理多个文件

对于批量处理多个文件，了解处理文件路径、搜索文件等最基本的功能是很有价值的。通常，我们会查找完成手头特定任务的方法，例如，如何从类似ZIP的归档文件中读取数据，或者在网上搜索。毕竟，与向量、矩阵和数据框的基本操作不同，这些操作并非我们经常执行的。

与数据存储相关的良好开发实践在[47]中有描述。

### 13.6.1 文件路径

类UNIX操作系统，包括GNU/Linux和macOS，**使用斜杠"/"作为路径分隔符**，例如"/home/marek/file.csv"。然而，**Windows**使用反斜杠"\"，它在字符串中具有特殊含义（转义序列；参见第2.1.3节）。因此，它们应该输入为，例如"c:\users\marek\file.csv"。或者，我们可以使用*原始*字符串，其中反斜杠按字面意思处理，例如r"c:\users\marek\file.csv"。

因此，在以编程方式构建文件路径时，最好依赖**os.path.join**，它会处理系统特定的细微差别。

```python
import os.path
os.path.join("~", "Desktop", "file.csv")  # 我们在GNU/Linux上
## '~/Desktop/file.csv'
```

波浪号"~"表示当前用户的*主*目录。

为了存储辅助数据，我们可以使用系统的临时目录。有关在其中生成适当文件路径的函数，请参见**tempfile**模块。例如，可以通过调用**tempfile.mkdtemp**在临时目录内创建一个子目录。

> **重要** 我们将经常引用相对于当前执行的Python会话工作目录的文件路径（例如，从哪个IPython/Jupyter notebook服务器启动）；参见**os.getcwd**。

所有非绝对文件名（那些不以"~"、"/"、"c:"等开头的文件名），例如"filename.csv"或**os.path.join("subdir", "filename.csv")**，总是*相对于*当前工作目录。

例如，如果工作目录是"/home/marek/projects/python"，那么"filename.csv"指的是"/home/marek/projects/python/filename.csv"。

同样，".."表示当前工作目录的父目录。因此，"../filename2.csv"解析为"/home/marek/projects/filename2.csv"。

**练习13.28** 通过调用`os.getcwd`打印当前工作目录。接下来，下载文件`air_quality_2018_param`[^18]并将其保存在当前Python会话的工作目录中（例如，在你的网络浏览器中，右键单击网页画布并选择"另存为..."）。通过传递"air_quality_2018_param.csv"作为输入路径，使用`pandas.read_csv`加载。

**练习13.29** (*) 使用`requests`模块以编程方式下载上述文件（如果你尚未这样做）。

### 13.6.2 文件搜索

`glob.glob`和`os.listdir`生成给定目录（以及可能的所有子目录）中的文件列表。

`os.path.isdir`和`os.path.isfile`确定文件系统中给定对象的类型。

**练习13.30** 编写一个函数，计算给定目录及其所有子目录中所有文件的总大小。

### 13.6.3 异常处理

访问磁盘或互联网上的资源可能导致错误，例如，当文件未找到时。如果我们希望对任何预想的错误做出反应，可以使用`try..except`语句。

```python
try:
    # 要执行的语句
    x = pd.read_csv("file_not_found.csv")
    print(x.head())  # 如果上面引发错误则不执行
except OSError:
    # 如果发生异常，我们可以在这里处理它
    print("File has not been found")
## File has not been found
```

更多细节，请参阅文档[^19]。

### 13.6.4 文件连接 (*)

Python文档[^20]描述了打开和从文件连接读取/写入的基本方法。第14.3.5节展示了一个我们手动创建Markdown文件的示例。

它们可能对分块处理大文件很有用。特别是，`pandas.read_csv`接受一个文件处理器（参见`open`和`numpy.DataSource`）。然后，通过传递`nrows`参数，我们可以请求在当前位置读取特定数量的记录。

使用pandas.to_csv，我们也可以将数据框的部分内容追加到文件中。

## 13.7 延伸阅读

pandas并不是唯一将数据框引入Python世界的包；可以看看polars。此外，Dask和modin对于不适合内存的数据（以及当我们不想依赖采样或分块时）可能很有帮助。

## 13.8 练习

**练习13.31** *找一个XML和JSON文件的例子。哪个更易于人类阅读？它们在功能方面有区别吗？*

**练习13.32** *像"~" + "\" + "filename.csv"这样构建文件路径有什么问题？*

**练习13.33** *在数据科学活动中使用SQL数据库管理系统有什么好处？*

**练习13.34** (*) *我们如何用从许多CSV文件中读取的千兆字节数据填充数据库？*

# 第五部分

# 其他数据类型

# 14

# 文本数据

在[34]中指出，在数据分析管道的各个阶段都需要有效的字符串处理：从数据清洗和准备，到信息提取，再到报告生成；例如，比较[92]和[19]。*模式搜索、字符串整理和排序、规范化、音译和格式化在文本挖掘、自然语言处理和生物信息学中无处不在。*处理字符串数据的方法应该成为每个统计学家或数据科学家技能库的一部分，以补充他们的数值计算和数据整理技能。

在本章中，我们讨论Python基础中最方便的字符串操作，以及它们在**numpy**和**pandas**中的向量化版本。我们还提到了Unicode ICU库的一些更高级特性。

## 14.1 基本字符串操作

回顾第2.1.3节，`str`类表示单个字符串：

```python
x = "spam"
type(x)
## <class 'str'>
```

有几个二元运算符被重载用于字符串，例如，`+`表示字符串连接：

```python
x + " and eggs"
## 'spam and eggs'
```

`*`复制给定的字符串：

```python
x * 3
## 'spamspamspam'
```

第3章指出`str`是一个序列类型。因此，我们可以使用索引运算符提取单个码点并创建子字符串：

```python
x[-1]  # 最后一个字母
## 'm'
```

字符串是不可变的，但其部分总是可以与连接运算符结合重用：

```python
x[:2] + "ecial"
## 'special'
```

### 14.1.1 Unicode作为通用编码

值得知道的是，Python（从3.0版本开始）中的所有字符串都使用Unicode¹，这是一种通用编码，能够表示约150,000个字符，涵盖当代和历史字母/文字中的字母和数字、数学、政治、语音和其他符号、表情符号等。

> **注意** 尽管Unicode得到了广泛支持，但有时我们自己或其他读者的显示（例如，查看输出报告的HTML版本时的网络浏览器）可能无法正确*渲染*所有码点，例如，由于缺少字体。不过，我们可以放心，如果对其应用字符串函数，它们会被正确处理。

### 14.1.2 规范化字符串

脏文本数据是一个痛点，特别是当相似（语义上）的标记以许多不同方式编码时。为了字符串匹配，我们可能希望，例如，德语的"groß"、"GROSS"和" gross "比较时都相等。

**str.strip**移除字符串两端的空白字符（空格、制表符、换行符）（另请参见**str.lstrip**和**str.rstrip**了解其非对称版本）。

**str.lower**和**str.upper**更改字母大小写。对于不区分大小写的比较/匹配，**str.casefold**可能是一个稍好的选择，因为它展开了更多的码点序列：

```python
"Groß".lower(), "Groß".upper(), "Groß".casefold()
## ('groß', 'GROSS', 'gross')
```

> **注意** (*) 更高级的字符串音译²可以通过ICU³（国际组件用于Unicode）库执行。其Python绑定由PyICU包提供。不幸的是，该包在Windows上不容易获得。

例如，当需要将所有码点转换为ASCII（英语）时，可能需要这样做。

¹ (*) 更准确地说，Python字符串是UTF-8编码的。如今大多数网页和API都以UTF-8提供。但我们仍然偶尔会遇到以ISO-8859-1（西欧）、Windows-1250（东欧）、Windows-1251（西里尔文）、GB18030和Big5（中文）、EUC-KR（韩文）、Shift-JIS和EUC-JP（日文）等编码的文件。可以使用**str.decode**方法进行转换。
² https://unicode-org.github.io/icu/userguide/transforms/general
³ https://icu.unicode.org/

标识符通常会省略一些本应包含的变音符号（例如“Gagolewski”与“Gagolewski”的区别）：

```python
import icu  # PyICU package
(icu.Transliterator
    .createInstance("Lower; Any-Latin; Latin-ASCII")
    .transliterate(
        "Χαίρετε! Groß gżegżółka – © La Niña – köszönöm – Gagolewski"
    )
)
## 'chairete! gross gzegzolka - (c) la nina - koszonom - gagolewski'
```

在不同的Unicode规范化形式⁴之间转换（也可通过**unicodedata**包和**pandas.Series.str.normalize**实现）可用于移除某些格式细节：

```python
icu.Transliterator.createInstance("NFKD; NFC").transliterate("%qr²")
## '%qr2'
```

### 14.1.3 子串搜索与替换

判断字符串是否包含特定固定子串可通过多种方式实现。
例如，**in**运算符用于验证特定子串是否至少出现一次：

```python
food = "bacon, spam, spam, srapatapam, eggs, and spam"
"spam" in food
## True
```

**str.count**方法用于确定子串出现的次数：

```python
food.count("spam")
## 3
```

要定位首次出现的模式，我们调用**str.index**：

```python
food.index("spam")
# 7
```

**str.replace**将匹配的子串替换为新内容：

```python
food.replace("spam", "veggies")
## 'bacon, veggies, veggies, srapatapam, eggs, and veggies'
```

**练习14.1** 阅读以下方法的手册：**str.startswith**、**str.endswith**、**str.find**、**str.rfind**、**str.rindex**、**str.removeprefix**和**str.removesuffix**。

在特定固定分隔符处拆分长字符串可通过以下方式完成：

```python
food.split(", ")
## ['bacon', 'spam', 'spam', 'srapatapam', 'eggs', 'and spam']
```

另见`str.partition`。`str.join`方法实现逆操作：

```python
", ".join(["spam", "bacon", "eggs", "spam"])
## 'spam, bacon, eggs, spam'
```

此外，第14.4节将讨论使用正则表达式进行模式匹配。它们在从字符串中提取更抽象的数据块（数字、URL、电子邮件地址、ID）等方面非常有用。

### 14.1.4 ICU中的区域设置感知服务（*）

回顾一下，关系运算符如`<`和`>=`执行字符串的词典序比较（类似于字典或百科全书中的排序）：

```python
"spam" > "egg"
## True
```

我们有："a" < "aa" < "aaaaaaaaaaaa" < "ab" < "aba" < "abb" < "b" < "ba" < "baaaaaa" < "bb" < "Spanish Inquisition"。

词典序排序（逐字符从左到右）对于包含数字的字符串不一定合适：

```python
"a9" < "a123"  # 1 小于 9
## False
```

此外，它仅考虑每个Unicode字符对应的数字代码（见第14.4.3节）。因此，它对非英语字母表效果不佳：

```python
"MIELONECZKA" < "MIELONECZKI"
## False
```

在波兰语中，*带尾钩的A*（Ą）应排在A之后、B之前，更不用说I了。然而，它们在Unicode表中的对应数字代码是：260（Ą）、65（A）、66（B）和73（I）。因此，就自然语言处理而言，由此产生的排序是不正确的。

最好使用ICU提供的服务执行字符串排序。以下是德语电话簿式排序的示例，其中"ö"被视为与"oe"相同：

```python
c = icu.Collator.createInstance(icu.Locale("de_DE@collation=phonebook"))
c.setStrength(0)  # 忽略大小写和某些变音符号
c.compare("Löwe", "loewe")
## 0
```

结果为0表示字符串被视为相等。

在某些语言中，会出现连字现象，例如在斯洛伐克语和捷克语中，两个码点"ch"被视为一个整体，并排在"h"之后：

```python
icu.Collator.createInstance(icu.Locale("sk_SK")).compare("chladný", "hladný")
# 1
```

这意味着"chladný" > "hladný"（第一个参数大于第二个）。将上述与波兰语中的类似情况比较：

```python
icu.Collator.createInstance(icu.Locale("pl_PL")).compare("chłodny", "hardy")
## -1
```

即"chłodny" < "hardy"（第一个参数小于第二个）。

此外，使用ICU可以实现数字排序：

```python
c = icu.Collator.createInstance()
c.setAttribute(
    icu.UCollAttribute.NUMERIC_COLLATION,
    icu.UCollAttributeValue.ON
)
c.compare("a9", "a123")
## -1
```

这是正确结果："a9"小于"a123"（与使用普通`<`的示例比较）。

### 14.1.5 pandas中的字符串操作

pandas.Series中的字符串序列默认⁵使用尽可能宽泛的对象数据类型：

```python
pd.Series(["spam", "bacon", "spam"])
## 0     spam
## 1    bacon
## 2     spam
## dtype: object
```

这允许使用None对象（类型为None，而非str）编码缺失值；参见第15.1节。

基础字符串操作的向量化版本可通过pandas.Series.str访问器使用。因此我们有pandas.Series.str.strip、pandas.Series.str.split、pandas.Series.str.find等。例如：

```python
x = pd.Series(["spam", "bacon", None, "buckwheat", "spam"])
x.str.upper()
## 0          SPAM
## 1         BACON
## 2         None
## 3    BUCKWHEAT
## 4          SPAM
## dtype: object
```

但还有更多功能。例如，计算每个字符串长度的函数：

```python
x.str.len()
## 0    4.0
## 1    5.0
## 2    NaN
## 3    9.0
## 4    4.0
## dtype: float64
```

字符串的向量化连接可使用重载的`+`运算符执行：

```python
x + " and spam"
## 0          spam and spam
## 1         bacon and spam
## 2                 NaN
## 3    buckwheat and spam
## 4          spam and spam
## dtype: object
```

要将所有项目连接成单个字符串，我们调用：

```python
x.str.cat(sep="; ")
## 'spam; bacon; buckwheat; spam'
```

转换为数值类型：

```python
pd.Series(["1.3", "-7", None, "3523"]).astype(float)
## 0      1.3
## 1     -7.0
## 2      NaN
## 3    3523.0
## dtype: float64
```

选择子串：

```python
x.str.slice(2, -1)  # 类似于对所有i执行 x.iloc[i][2:-1]
## 0         a
## 1         co
## 2        None
## 3     ckwhea
## 4          a
## dtype: object
```

替换子串：

```python
x.str.slice_replace(0, 2, "tofu")  # 类似于对所有i执行 x.iloc[i][2:-1] = "tofu"
## 0        tofuam
## 1      tofucon
## 2         None
## 3  tofuckwheat
## 4        tofuam
## dtype: object
```

**练习14.2** 考虑*nasaweather_glaciers*<sup>6</sup>数据框。所有冰川都分配了11/12个字符的唯一标识符，这些标识符遵循WGMS约定，通过组合以下五个元素形成冰川ID号：

1. 2个字符的政治单位（ID的前两个字母），
2. 1位数字的洲代码（第三个字母），
3. 4个字符的流域代码（接下来的四个），
4. 2位数字的自由位置代码（接下来的两个），
5. 2或3位数字的本地冰川代码（剩余部分）。

提取这五个部分并将其作为独立列存储在数据框中。

### 14.1.6 numpy中的字符串操作（*）

**numpy**和**pandas**在字符串处理方面有大量重叠，后者功能更强大。毕竟，**numpy**是*数值*计算的主力工具。不过，以下内容对某些读者可能仍有用。

正如我们在**numpy**向量介绍中提到的，*ndarray*类型的对象不仅可以存储数值和逻辑数据，还可以存储字符串。例如：

```python
x = np.array(["spam", "bacon", "egg"])
x
## array(['spam', 'bacon', 'egg'], dtype='<U5')
```

这里，数据类型"<U5"表示我们处理的是长度不超过五个字符的Unicode字符串。不幸的是，用过长的内容替换元素会产生截断的字符串：

```python
x[2] = "buckwheat"
x
## array(['spam', 'bacon', 'buckw'], dtype='<U5')
```

为了解决这个问题，我们首先需要手动重新转换向量：

```python
x = x.astype("<U10")
x[2] = "buckwheat"
x
## array(['spam', 'bacon', 'buckwheat'], dtype='<U10')
```

也可以进行数值转换：

```python
np.array(["1.3", "-7", "3523"]).astype(float)
## array([ 1.300e+00, -7.000e+00,  3.523e+03])
np.array([1, 3.14, -5153]).astype(str)
## array(['1.0', '3.14', '-5153.0'], dtype='<U32')
```

`numpy.char`模块包含多个字符串例程的向量化版本，其中大部分我们已经讨论过。例如：

```python
x = np.array([
    "spam", "spam, bacon, and spam",
    "spam, eggs, bacon, spam, spam, and spam"
])
np.char.split(x, ", ")
## array([list(['spam']), list(['spam', 'bacon', 'and spam']),
##        list(['spam', 'eggs', 'bacon', 'spam', 'spam', 'and spam'])],
##       dtype=object)
np.char.count(x, "spam")
## array([1, 2, 4])
```

我们通常通过二元运算符（即`+`、`*`、`<`等）执行的向量化操作，可通过独立函数使用：

```python
np.char.add(["spam", "bacon"], " and spam")
## array(['spam and spam', 'bacon and spam'], dtype='<U14')
np.char.equal(["spam", "bacon", "spam"], "spam")
## array([ True, False,  True])
```

返回每个字符串长度的函数也值得注意：

```python
np.char.str_len(x)
## array([ 4, 21, 39])
```

<sup>6</sup> https://github.com/gagolews/teaching-data/raw/master/other/nasaweather_glaciers.csv
<sup>7</sup> https://numpy.org/doc/stable/reference/routines.char.html

## 14.2 处理字符串列表

pandas 能很好地支持长度不一的字符串列表。例如：

```python
x = pd.Series([
    "spam",
    "spam, bacon, spam",
    "potatoes",
    None,
    "spam, eggs, bacon, spam, spam"
])
xs = x.str.split(", ", regex=False)
xs
```

```
## 0                          [spam]
## 1              [spam, bacon, spam]
## 2                       [potatoes]
## 3                           None
## 4    [spam, eggs, bacon, spam, spam]
## dtype: object
```

现在，例如，查看最后一个元素：

```python
xs.iloc[-1]
```

```
## ['spam', 'eggs', 'bacon', 'spam', 'spam']
```

这揭示了它确实是一个字符串列表。
有一些向量化操作使我们能够处理这种可变长度的列表，例如连接所有字符串：

```python
xs.str.join("; ")
```

```
## 0                          spam
## 1              spam; bacon; spam
## 2                       potatoes
## 3                           None
## 4    spam; eggs; bacon; spam; spam
## dtype: object
```

选择，比如，每个列表中的第一个字符串：

```python
xs.str.get(0)
```

```
## 0         spam
## 1         spam
## 2    potatoes
## 3         None
## 4         spam
## dtype: object
```

或者切片：

```python
xs.str.slice(0, -1)  # like xs.iloc[i][0:-1] for all i
```

```
## 0                   []
## 1          [spam, bacon]
## 2                   []
## 3                 None
## 4  [spam, eggs, bacon, spam]
## dtype: object
```

**练习 14.3** (*) 使用 `pandas.merge`，基于国家名称连接 `countries`[^8]、`world_factbook_2020`[^9] 和 `ssi_2016_dimensions`[^10] 数据集。注意，事先需要进行一些手动数据清洗。

**练习 14.4** (**) 给定一个包含字符串列表的 Series 对象 `xs`，将其转换为 0/1 表示。

1.  确定所有唯一字符串的列表；我们称之为 `xu`。
2.  创建一个数据框 `x`，其行数为 `xs.shape[0]`，列数为 `len(xu)`，使得 `x.iloc[i, j]` 在 `xu[j]` 属于 `xs.iloc[i]` 时等于 1，否则等于 0。将列名设置为 `xs`。
3.  给定 `x`（且仅给定 `x`：既不是 `xs` 也不是 `xu`），执行逆操作。

例如，对于上述 `xs` 对象，`x` 应该如下所示：

```
##    bacon  eggs  potatoes  spam
## 0      0     0         0     1
## 1      1     0         0     1
## 2      0     0         1     0
## 3      0     0         0     0
## 4      1     1         0     1
```

## 14.3 用于可复现报告生成的格式化输出

一些与可复现报告生成相关的良好开发实践在 [83, 101, 102] 中进行了讨论。注意，文学化编程的范式是由 D. Knuth 在 [56] 中引入的。

数据分析报告可以准备，例如，在 Jupyter Notebooks 中，或直接写入 Markdown 文件，我们稍后可以将其编译为 PDF 或 HTML。下面我们简要讨论如何以编程方式输出格式良好的对象。

[^8]: https://github.com/gagolews/teaching-data/raw/master/other/countries.csv
[^9]: https://github.com/gagolews/teaching-data/raw/master/marek/world_factbook_2020.csv
[^10]: https://github.com/gagolews/teaching-data/raw/master/marek/ssi_2016_dimensions.csv

### 14.3.1 格式化字符串

使用 f-strings（格式化字符串字面量；参见第 2.1.3 节）可以轻松地将存储在现有对象中的数据的文本表示包含进来，其形式为 f"...{expression}..."。例如：

```python
pi = 3.14159265358979323846
f"n = {pi:.2f}"
```

```
## 'n = 3.14'
```

创建一个字符串，显示变量 pi 的值，格式化为四舍五入到小数点后两位的浮点数。

> **注意** (**) 类似的功能可以使用 str.format 方法实现：

```python
"n = {:.2f}".format(pi)
```

```
## 'n = 3.14'
```

以及为字符串重载的 `%` 运算符，它使用类似 sprintf 的值占位符，一些读者可能从其他编程语言（如 C）中了解：

```python
"n = %.2f" % pi
```

```
## 'n = 3.14'
```

### 14.3.2 str 和 repr

str 和 repr 函数可以为许多对象创建字符串表示：

```python
x = np.array([1, 2, 3])
str(x)
```

```
## '[1 2 3]'
```

```python
repr(x)
```

```
## 'array([1, 2, 3])'
```

前者更具可读性，后者则稍微技术性一些。注意，repr 通常返回的输出可以被解释为可执行的 Python 代码，无需或只需很少调整。尽管如此，pandas 对象是这条规则的众多例外之一。

### 14.3.3 对齐字符串

str.center、str.ljust、str.rjust 可用于居中、左对齐或右对齐字符串，使其至少具有给定的宽度。这可能会使显示更加美观。非常长的字符串，可能包含整个文本段落，可以使用 textwrap 包中的 wrap 和 shorten 函数来处理。

### 14.3.4 Jupyter 中的直接 Markdown 输出

此外，使用 IPython/Jupyter，我们可以输出将被直接解释为 Markdown 格式的字符串：

```python
import IPython.display
x = 2+2
out = f"*Result*: $2^2=2\cdot 2={x}$."  # LaTeX math
IPython.display.Markdown(out)
```

结果：$2^2 = 2 \cdot 2 = 4$。

回顾第 1.2.5 节，Markdown 是一种非常灵活的标记语言¹，允许我们定义项目符号和编号列表、数学公式、表格、图像等。

顺便提一下，可以使用 `pandas.DataFrame.to_markdown` 为报告中的显示准备格式良好的数据框。

### 14.3.5 手动 Markdown 文件输出 (*)

我们也可以以独立的 .md 文件形式以编程方式生成 Markdown 代码：

```python
import tempfile, os.path
filename = os.path.join(tempfile.mkdtemp(), "test-report.md")
f = open(filename, "w")  # open for writing (overwrite if exists)
f.write("**Yummy Foods** include, but are not limited to:\n\n")
x = ["spam", "bacon", "eggs", "spam"]
for e in x:
    f.write(f"* {e}\n")
f.write("\nAnd now for something *completely* different:\n\n")
f.write("Rank | Food\n")
f.write("-----|-----\n")
for i in range(len(x)):
    f.write(f"{i+1:4} | {x[i][::-1]:10}\n")
f.close()
```

以下是生成的原始 Markdown 源文件：

```python
with open(filename, "r") as f:  # will call f.close() automatically
    out = f.read()
print(out)
```

```
## **Yummy Foods** include, but are not limited to:
##
## * spam
## * bacon
## * eggs
## * spam
##
## And now for something *completely* different:
##
## Rank | Food
## -----|-----
##     1 | maps
##     2 | nocab
##     3 | sgge
##     4 | maps
```

我们可以通过运行<sup>12</sup> `pandoc`<sup>13</sup> 工具将其转换为其他格式，包括 HTML、PDF、EPUB、ODT，甚至演示文稿。我们也可以将其直接嵌入 IPython/Jupyter notebook 中：

```python
IPython.display.Markdown(out)
```

**Yummy Foods** include, but are not limited to:

- spam
- bacon
- eggs
- spam

And now for something *completely* different:

| Rank | Food |
|------|------|
| 1    | maps |
| 2    | nocab |
| 3    | sgge |
| 4    | maps |

> **注意** 在 `matplotlib` 中创建的图形可以使用 `matplotlib.pyplot.savefig` 函数导出为 PNG、SVG 或 PDF 文件。我们可以使用 `![description](filename)` 语法将它们手动包含在 Markdown 文档中。

> **注意** (*) IPython/Jupyter Notebooks 可以使用 jupyter-nbconvert<sup>14</sup> 命令行工具转换为不同的格式。jupytext<sup>15</sup> 可以从普通文本文件创建 notebooks。使用 R 包 knitr<sup>16</sup> 和 reticulate<sup>17</sup> 可以实现混合 R 和 Python 的文学化编程。有关更多选项的概述，请参见 [74]。

<sup>12</sup> 可以使用 `subprocess.run` 执行外部程序。
<sup>13</sup> https://pandoc.org/
<sup>14</sup> https://pypi.org/project/nbconvert
<sup>15</sup> https://jupytext.readthedocs.io/en/latest
<sup>16</sup> https://yihui.org/knitr
<sup>17</sup> https://rstudio.github.io/reticulate

## 14.4 正则表达式 (*)

本节包含大量摘自本人另一部作品 [34] 的内容。

正则表达式（regexes）提供了一种简洁的语法，用于定义可以在字符串中搜索的系统性模式。此类模式的示例包括：特定的固定子字符串、任何类型的表情符号、独立的小写拉丁字母序列（“单词”）、可解释为实数的子字符串（带或不带小数部分，也包括科学计数法）、电话号码、电子邮件地址或 URL。

理论上，正则模式匹配的概念可以追溯到所谓的正则语言和有限状态自动机 [55]；另见 [77] 和 [50]。我们今天所知形式的正则表达式，已经出现在命令行文本编辑器 qed [78]（著名的 sed 的前身）的某个 UNIX 之前的实现中。

### 14.4.1 使用 re 进行正则表达式匹配 (*)

在 Python 中，`re` 模块实现了正则表达式匹配引擎。它接受遵循与 Perl 语言中可用语法类似的模式。

事实上，大多数编程语言和文本编辑器（包括 Kate<sup>18</sup>、Eclipse<sup>19</sup> 和 VSCodium<sup>20</sup>）都支持使用正则表达式查找和替换模式。这就是为什么它们应该成为每位数据科学家可用工具的一部分。

在我们详细讨论如何读写正则表达式之前，让我们先回顾一些识别匹配子字符串的方法。下面我们以正则表达式 `r "\bni+\b"` 为例。它捕获一个 "n" 后跟至少一个 "i"，并且在单词边界处开始和结束。换句话说，我们寻找 "ni"、"nii"、"niii" 等，这些可以被视为独立的单词。

特别是，`re.findall` 提取给定正则表达式的所有非重叠匹配：

```python
import re
x = "We're the knights who say ni! niiii! ni! niiiiiiii!"
```

<sup>18</sup> https://kate-editor.org/
<sup>19</sup> https://www.eclipse.org/ide
<sup>20</sup> https://vscodium.com/

### 14.4.2 使用 pandas 进行正则表达式匹配（*）

`pandas.Series.str` 访问器还定义了一系列向量化函数，这些函数利用了 `re` 包的匹配器。

示例 Series 对象：

```python
x = pd.Series(["ni!", "niiii, ni, nii!", None, "spam, bacon", "nii, ni!"])
x
## 0              ni!
## 1    niiii, ni, nii!
## 2              None
## 3       spam, bacon
## 4         nii, ni!
## dtype: object
```

以下是最常用的函数：

```python
x.str.contains(r"\bni+\b")
## 0     True
## 1     True
## 2     None
## 3    False
## 4     True
## dtype: object

x.str.count(r"\bni+\b")
## 0    1.0
## 1    3.0
## 2    NaN
## 3    0.0
## 4    2.0
## dtype: float64

x.str.replace(r"\bni+\b", "nu", regex=True)
## 0              nu!
## 1    nu, nu, nu!
## 2              None
## 3       spam, bacon
## 4         nu, nu!
## dtype: object

x.str.findall(r"\bni+\b")
## 0                [ni]
## 1    [niiii, ni, nii]
## 2                None
## 3                  []
## 4          [nii, ni]
## dtype: object

x.str.split(r",\s+")  # 一个逗号，后跟一个或多个空白字符
## 0              [ni!]
## 1    [niiii, ni, nii!]
## 2                None
## 3      [spam, bacon]
## 4          [nii, ni!]
## dtype: object
```

在最后两种情况下，我们得到的结果是字符串列表。

此外，我们稍后会提到 `pandas.Series.str.extract` 和 `pandas.Series.str.extractall`，它们适用于包含捕获组的正则表达式。

> 注意 (*) 如果我们打算在不使用 `pandas` 的情况下，在许多不同的字符串中查找相同模式的匹配项，预先编译一个正则表达式，然后使用 `re.Pattern.findall` 方法或 `re.findall` 可能会更快：

```python
p = re.compile(r"\bni+\b")  # 返回一个 `re.Pattern` 类的对象
p.findall("We're the Spanish Inquisition ni! ni! niiii! nininiiiiiiii!")
## ['ni', 'ni', 'niiii']
```

### 14.4.3 匹配单个字符（*）

在接下来的小节中，我们将回顾正则表达式语法中最基本的元素，正如我们在 [34] 中所做的那样。关于正则表达式的一个通用介绍是 [30]。`re` 模块的风格在官方手册 [21] 中有总结，另见 [58]。

我们首先讨论定义字符集的不同方法。在这一部分，确定所有匹配子串的长度将非常直接。

> 重要提示 以下字符对正则表达式引擎具有特殊含义：".", "", "|", "(", ")", "[", "]", "{", "}", "^", "$", "*", "+", 和 "?"。

任何不包含上述字符的正则表达式都表现得像一个固定模式：

```python
re.findall("spam", "spam, eggs, spam, bacon, sausage, and spam")
## ['spam', 'spam', 'spam']
```

模式由四个码点组成，即“s”后跟“p”，然后是“a”，最后是“m”，该模式出现了三次。

如果我们想将一个特殊字符作为正则表达式的一部分，使其按字面意义匹配，我们需要用反斜杠“\”对其进行转义。

```python
re.findall(r"\.", "spam...")
## ['.', '.', '.']
```

### 匹配几乎任何内容（*）

（未转义的）点号“.”匹配除换行符以外的任何码点。

```python
x = "Spam, ham,\njam, SPAM, eggs, and spam"
re.findall("..am", x, re.IGNORECASE)
## ['Spam', ' ham', 'SPAM', 'spam']
```

它提取了长度为四、以“am”结尾的非重叠子串，不区分大小写。

点号对换行符不敏感，这是为了保持与 grep 等工具（在逐行搜索文本文件时）的兼容性。可以通过设置 DOTALL 标志来改变此行为。

```python
re.findall("..am", x, re.DOTALL|re.IGNORECASE)  # `|` 是按位或运算符
## ['Spam', ' ham', '\njam', 'SPAM', 'spam']
```

### 定义字符集（*）

字符集可以通过在方括号内列举其成员来引入。例如，“[abc]”表示集合 {a, b, c}——这样的正则表达式匹配该集合中的一个（且仅一个）符号。此外，在：

```python
re.findall("[hj]am", x)
## ['ham', 'jam']
```

中，正则表达式“[hj]am”匹配：“h”或“j”，后跟“a”，再后跟“m”。换句话说，只有“ham”和“jam”这两个字符串能被此模式匹配（除非不区分大小写进行匹配）。

要将它们原样包含在字符集中，必须使用反斜杠转义。例如，“[\[\]\]”匹配反斜杠或方括号。

### 补集（*）

在左方括号后使用“^”（脱字符）表示集合的补集。因此，“[^abc]”匹配除“a”、“b”和“c”以外的任何码点。以下示例中，我们查找任何由四个非空格字符组成的子串：

```python
x = "Nobody expects the Spanish Inquisition!"
re.findall("[^ ][^ ][^ ][^ ]", x)
## ['Nobo', 'expe', 'Span', 'Inqu', 'isit', 'ion!']
```

### 定义码点范围（*）

每个 Unicode 字符都可以通过其唯一的数字代码²²来引用。例如，“a”被分配代码 U+0061，“z”被映射到 U+007A。在 Unicode 之前的时代（主要涉及 ASCII 码，≤ U+007F，代表英文字母、十进制数字以及一些标点符号和控制字符），我们习惯于依赖特定的代码范围。例如，“[a-z]”表示由代码在 U+0061 到 U+007A 之间的所有字符组成的集合，即英文字母（拉丁字母）的小写字母。

```python
re.findall("[0-9A-Za-z]", "Gągolewski")
## ['G', 'g', 'o', 'l', 'e', 'w', 's', 'k', 'i']
```

此模式表示三个代码范围的并集：ASCII 大写和小写字母以及数字。如今，在处理自然语言文本时，应避免使用此表示法。注意结果中缺少了“ą”（波兰语带尾钩的“a”）。

### 使用预定义字符集（*）

考虑一个字符串：

```python
x = "ąąbß€ÅÅß12ąą,.;'! \t-+=\n[]€ąą""
```

由于我们未安装所需字体，本书的 PDF 版本中无法显示某些字形，例如阿拉伯数字 4 或左右箭头。然而，它们在程序层面是明确定义的。

值得注意的 Unicode 感知码点类包括*单词*字符：

```python
re.findall(r"\w", x)
## ['ą', 'ą', 'b', 'ß', '€', 'Å', 'Å', 'ß', '1', '2', 'ą', 'ą']
```

十进制数字：

`re.findall(r"\d", x)`
## ['1', '2', '□', '□']

以及空白字符：

`re.findall(r"\s", x)`
## [' ', '\t', '\n']

此外，例如，"\w" 等价于 "[^\w]"，即表示该集合的补集。

### 14.4.4 交替与分组子表达式 (*)

### 交替运算符 (*)

交替运算符 "|"（管道符或竖线）匹配其左侧或右侧的分支。例如：

```
x = "spam, egg, ham, jam, algae, and an amalgam of spam, all al dente"
re.findall("spam|ham", x)
## ['spam', 'ham', 'spam']
```

### 分组子表达式 (*)

"|" 运算符的优先级非常低（否则，上面的例子会匹配 "spam" 或 "spaham"）。如果我们想引入子表达式的交替，需要使用 "(?:...)" 语法对它们进行分组。例如，"(?:sp|h)am" 匹配 "spam" 或 "ham"。

请注意，直接使用圆括号 "(...)"（即不带 "?:" 部分）会产生创建新捕获组的副作用；更多详情请参见下文。

此外，匹配总是从左到右进行，遵循先到先得（贪婪）的原则。因此，如果左分支是右分支的子集，则后者永远不会被匹配。特别是，"(?:al|alga|algae)" 只能匹配 "al"。要解决这个问题，我们可以写成 "(?:algae|alga|al)"。

### 非分组括号 (*)

一些带括号的子表达式——即左括号后跟问号的那些——具有特殊的含义。特别是，"(?#. . .)" 表示一个自由格式的注释，会被正则表达式解析器忽略：

```
re.findall(
    "(?# match 'sp' or 'h')(?:sp|h)(?# and 'am')am|(?# or match 'egg')egg",
    x
)
## ['spam', 'egg', 'ham', 'spam']
```

这简直太糟糕了。幸运的是，通过连接子片段来构建更复杂的正则表达式更具可读性：

```
re.findall(
    "(?:sp|h)" +   # 匹配 'sp' 或 'h'
    "am" +          # 后跟 'am'
    "|" +           # ... 或 ...
    "egg",          # 只匹配 'egg'
    x
)
## ['spam', 'egg', 'ham', 'spam']
```

更重要的是，例如，"(?i)" 启用不区分大小写的模式。

```
re.findall("(?i)spam", "Spam spam SPAMITY spAm")
## ['Spam', 'spam', 'SPAM', 'spAm']
```

### 14.4.5 量词 (*)

通常需要捕获同一子表达式的可变数量实例。有时我们想使其存在是可选的。这些可以通过以下量词实现：

- "?" 匹配 0 次或 1 次；
- "*" 匹配 0 次或多次；
- "+" 匹配 1 次或多次；
- "{n,m}" 匹配 n 到 m 次；
- "{n,}" 匹配至少 n 次；
- "{n}" 恰好匹配 n 次。

这些运算符应用于直接在其前面的原子。例如，"ni+" 捕获 "ni"、"nii"、"niii" 等，但不捕获单独的 "n" 或整体的 "ninini"。

默认情况下，量词是贪婪的——它们会尽可能多地匹配重复的子表达式。后缀 "?"（形成量词如 "??"、"*?"、"+?" 等）则尝试尽可能少的出现次数（以获得匹配）。

贪婪：

```
x = "sp(AM)(maps)(SP)am"
re.findall(r"\(.+\)", x)
## ['(AM)(maps)(SP)']
```

懒惰：

```
re.findall(r"\(.+?\)", x)
## ['(AM)', '(maps)', '(SP)']
```

贪婪（但聪明）：

```
re.findall(r"\([^)]+\)", x)
## ['(AM)', '(maps)', '(SP)']
```

第一个正则表达式是贪婪的：它匹配一个左括号，然后是尽可能多的字符（包括 ")"），后面跟着一个右括号。另外两个模式在找到第一个右括号时就终止。

更多示例：

```
x = "spamamamnomnomnomamamamamamamam"
re.findall("sp(?:am|nom)+", x)
## ['spamamamnomnomnomam']
re.findall("sp(?:am|nom)+?", x)
## ['spam']
```

以及：

```
re.findall("sp(?:am|nom)+?m*", x)
## ['spam']
re.findall("sp(?:am|nom)+?m+", x)
## ['spamamamnomnomnomamamamamamamam']
```

让我们强调一下，量词应用于直接在其前面的子表达式。如果需要，可以使用分组括号。

```
x = "12, 34.5, 678.901234, 37...629, ..."
re.findall(r"\d+\.\d+", x)
## ['34.5', '678.901234']
```

匹配数字、一个点和另一系列数字。

```
re.findall(r"\d+(?:\.\d+)?", x)
## ['12', '34.5', '678.901234', '37', '629']
```

查找数字，这些数字可能（但不一定）后跟一个点和一个数字序列。

**练习 14.5** *编写一个正则表达式，从字符串 #omg #SoEasy 中提取所有 #标签。*

### 14.4.6 捕获组及其引用 (**)

带圆括号的子表达式（不带 "?:" 前缀）构成所谓的 *捕获组*，可以单独提取或在同一正则表达式的其他部分中引用。

### 提取捕获组匹配 (**)

前面的陈述可以通过调用 **re.findall** 很好地验证：

```
x = "name='Sir Launcelot', quest='Seek Grail', favcolour='blue'"
re.findall(r"(\w+)='(.+?)'", x)
## [('name', 'Sir Launcelot'), ('quest', 'Seek Grail'), ('favcolour', 'blue')]
```

它返回的是各个捕获组的匹配项，而不是整个匹配的子字符串。

**re.find** 和 **re.finditer** 可以精确定位每个组成部分：

```
r = re.search(r"(\w+)='(.+?)'", x)
print("whole (0):", (r.start(), r.end(), r.group()))
print("        1 :", (r.start(1), r.end(1), r.group(1)))
print("        2 :", (r.start(2), r.end(2), r.group(2)))
## whole (0): (0, 20, "name='Sir Launcelot'")
##         1 : (0, 4, 'name')
##         2 : (6, 19, 'Sir Launcelot')
```

以下是使用 **pandas** 的向量化版本，返回第一个匹配项：

```
y = pd.Series([
    "name='Sir Launcelot'",
    "quest='Seek Grail'",
    "favcolour='blue', favcolour='yel.. Aaargh!'"
])
y.str.extract(r"(\w+)='(.+?)'")
##              0              1
## 0         name  Sir Launcelot
## 1        quest      Seek Grail
## 2   favcolour           blue
```

我们看到结果以数据框的形式方便地呈现。第一列给出了第一个捕获组的匹配项。也可以提取所有匹配项：

```
y.str.extractall(r"(\w+)='(.+?)'")
##                   0              1
##   match
## 0 0         name  Sir Launcelot
## 1 0        quest      Seek Grail
## 2 0   favcolour           blue
##    1   favcolour  yel.. Aaargh!
```

回想一下，如果我们只需要 "(...)" 的分组部分，即不带捕获功能，可以使用 "(?:...)"。

此外，还支持像 "(?P<name>...)" 这样定义的命名捕获组。

```
y.str.extract(r"(?:\w+)='(?P<value>.+?)'")
##              value
## 0  Sir Launcelot
## 1      Seek Grail
## 2          blue
```

### 使用捕获组匹配进行替换 (**)

当使用 **re.sub** 和 **pandas.Series.str.replace** 时，可以在替换字符串中引用特定捕获组的匹配项。整个匹配项用 "\g<0>" 表示，然后 "\g<1>" 存储第一个捕获组捕获的内容，"\g<2>" 是第二个捕获组的匹配项，依此类推。

```
re.sub(r"(\w+)='(.+?)'", r"\g<2> is a \g<1>", x)
## 'Sir Launcelot is a name, Seek Grail is a quest, blue is a favcolour'
```

也可以引用命名捕获组：

```
re.sub(r"(?P<key>\w+)='(?P<value>.+?)'",
  r"\g<value> is a \g<key>", x)
## 'Sir Launcelot is a name, Seek Grail is a quest, blue is a favcolour'
```

### 反向引用 (**)

捕获组的匹配项也可以成为正则表达式本身的一部分。在这种情况下，例如，"\1" 表示第一个捕获组所消耗的内容。
通常，不建议使用正则表达式解析 HTML 代码，除非它结构良好（如果是程序化生成的，可能是这种情况；但我们总是可以使用 **xml** 包）。尽管如此，让我们考虑以下示例：

```
x = "<p><em>spam</em></p><code>eggs</code>"
re.findall(r"<[a-z]+>.*?</[a-z]+>", x)
## ['<p><em>spam</em>', '<code>eggs</code>']
```

它没有匹配到正确的闭合 HTML 标签。但我们可以通过编写以下内容来实现：

```
re.findall(r"(([a-z]+)>.*?</\2>)", x)
## [('<p><em>spam</em></p>', 'p'), ('<code>eggs</code>', 'code')]
```

这个正则表达式保证匹配将包括从开标签 "<tag>" 到相应的（而不是任意的）闭标签 "</tag>" 之间的所有字符。
可以使用 "(?P=name)" 语法引用命名捕获组：

```
re.findall(r"((?P<tagname>[a-z]+)>.*?</(?P=tagname)>)", x)
## [('<p><em>spam</em></p>', 'p'), ('<code>eggs</code>', 'code')]
```

尖括号是标记的一部分。

### 14.4.7 锚点 (*)

最后，我们来讨论在字符串中给定抽象位置匹配模式的方法。

### 在字符串开头或结尾匹配 (*)

`"^"` 和 `"$"` 分别匹配字符串的开头和结尾（如果设置了 `re.MULTILINE` 标志，则匹配字符串中的每一行）。

```python
x = pd.Series(["spam egg", "bacon spam", "spam", "egg spam bacon", "milk"])
rs = ["spam", "^spam", "spam$", "spam$|^spam", "^spam$"]  # 要测试的正则表达式
```

这五个正则表达式分别匹配字符串中的任意位置、开头、结尾、开头或结尾，以及与模式本身相等的字符串中的 "spam"。我们可以通过调用以下代码来验证：

```python
pd.concat([x.str.contains(r) for r in rs], axis=1, keys=rs)
##       spam  ^spam  spam$  spam$|^spam  ^spam$
## 0     True   True  False         True   False
## 1     True  False   True         True   False
## 2     True   True   True         True    True
## 3     True  False  False        False   False
## 4    False  False  False        False   False
```

**练习 14.6** *编写一个与 `str.strip` 功能相同的正则表达式。*

### 在单词边界匹配 (*)

此外，`"\b"` 匹配 "单词边界"，例如在空格、标点符号附近，或在字符串的开头/结尾（即在单词 `"\w"` 和非单词字符 `"\W"` 之间发生转换的任何地方，反之亦然）。

在下面的例子中，我们匹配所有独立的数字（尽管这个正则表达式并不完美）：

```python
re.findall(r"[-+]?\b\d+(?:\.\d+)?\b", "+12, 34.5, -5.3243")
## ['+12', '34.5', '-5.3243']
```

### 向前和向后查找 (**)

有一种方法可以保证模式的出现以子表达式的匹配开始或结束：`"(?<=...)"` 表示 *向后查找*，而 `"...(?=...)"` 表示 *向前查找*。

```python
x = "I like spam, spam, eggs, and spam."
re.findall(r"\b\w+\b(?=[,.])", x)
## ['spam', 'spam', 'eggs', 'spam']
```

这个正则表达式捕获了以逗号或句点结尾的单词。

此外，`"(?<! ...)"` 和 `"... (?!\ ...)"` 是它们的 *否定* 版本（否定向后/向前查找）。

```python
re.findall(r"\b\w+\b(?![,.])", x)
## ['I', 'like', 'and']
```

这次，我们匹配了既不以逗号也不以句点结尾的单词。

## 14.5 练习

- **练习 14.7** 列出一些规范化字符串的方法。
- **练习 14.8** (**) 处理非英语文本有哪些挑战？
- **练习 14.9** 字符集 `"[A-Za-z]"` 和 `"[A-z]"` 有什么问题？
- **练习 14.10** 说出两种开启不区分大小写正则表达式匹配的方法。
- **练习 14.11** 什么是单词边界？
- **练习 14.12** `"^"` 和 `"$"` 锚点有什么区别？
- **练习 14.13** 什么时候我们更倾向于使用 `"[0-9]"` 而不是 `"\d"`？
- **练习 14.14** `"?"`, `"??"`, `"*"`, `"*?"`, `"+"`, 和 `"+?"` 量词之间有什么区别？
- **练习 14.15** `"."` 是否匹配所有字符？
- **练习 14.16** 什么是命名捕获组，我们如何在 `re.sub` 中引用它们的匹配？
- **练习 14.17** 编写一个正则表达式，提取 Python 接受的所有独立数字，包括 12, 123, -53, +1e-9, -1.2423e10, 4, 和 .2。
- **练习 14.18** 编写一个匹配所有电子邮件地址的正则表达式。
- **练习 14.19** 编写一个匹配所有以 `http://` 或 `https://` 开头的 URL 的正则表达式。
- **练习 14.20** 清洗 warsaw_weather<sup>23</sup> 数据集，使其包含可分析的数值数据。

## 15 缺失、审查和可疑数据

到目前为止，我们大多假设观测数据质量良好，即值得信赖。如果情况总是如此就好了，但事实并非如此。
在本章中，我们简要介绍处理 *可疑* 观测数据的最基本方法：异常值、缺失数据、审查数据、不精确数据和错误数据。

### 15.1 缺失数据

考虑我们在 *第 12 章* 中使用过的美国国家健康与营养调查数据的一个摘录：

```python
nhanes = pd.read_csv("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/nhanes_p_demo_bmx_2020.csv",
    comment="#")
nhanes.loc[:, ["BMXWT", "BMXHT", "RIDAGEYR", "BMIHEAD", "BMXHEAD"]].head()
##    BMXWT  BMXHT  RIDAGEYR  BMIHEAD  BMXHEAD
## 0    NaN    NaN         2      NaN      NaN
## 1   42.2  154.7        13      NaN      NaN
## 2   12.0   89.3         2      NaN      NaN
## 3   97.1  160.2        29      NaN      NaN
## 4   13.6    NaN         2      NaN      NaN
```

某些列包含 NaN（非数字）值。它们在这里用于编码 *缺失*（不可用）的数据。之前，我们决定不去理会它们：简单地调用 `dropna` 就将它们移除了。但现在我们感到好奇了。
某些项目缺失的原因可能有很多，特别是：

- 参与者不知道某个问题的答案；
- 有人拒绝回答某个问题；
- 某人不再参与研究（流失、死亡等）；
- 某个项目不适用（例如，当有人回答他们还没学会骑自行车时，每周骑自行车的分钟数）；
- 某条信息未被收集，例如，由于缺乏资金或设备故障。

#### 15.1.1 表示和检测缺失值

有时缺失值会被特殊编码，尤其是在 CSV 文件中，例如用 -1、0、9999、numpy.inf、-numpy.inf 或 None，字符串如 "NA"、"N/A"、"Not Applicable"、"---"。这就是为什么我们必须始终仔细检查我们的数据集。为了确保表示的一致性，我们可以在数值（浮点数）列中将它们转换为 NaN（即 numpy.nan），否则转换为 Python 的 None。

向量化函数如 numpy.isnan（或更通用的 numpy.isfinite）以及 pandas.isnull 和 DataFrame 与 Series 类的 isna 方法用于验证项目是否缺失。

例如，以下是 nhanes 中选定列的缺失值计数和比例：

```python
nhanes.isna().apply([np.sum, np.mean]).T.nlargest(5, "sum")  # 仅前 5 个
##              sum      mean
## BMIHEAD  14300.0  1.000000
## BMIRECUM 14257.0  0.996993
## BMIHT    14129.0  0.988042
## BMXHEAD  13990.0  0.978322
## BMIHIP   13924.0  0.973706
```

查看数据提供者网站¹上的列描述，例如，BMIHEAD 代表 "头部围长注释"，而 BMXHEAD 是 "头部围长（厘米）"，但这些数据仅为婴儿收集。

**练习 15.1** 阅读列描述（参见 CSV 文件中的注释以获取相关 URL），以确定 nhanes 中某些记录缺失的可能原因。

**练习 15.2** 了解 pandas.DataFrameGroupBy.size 和 pandas.DataFrameGroupBy.count 方法之间的区别。

#### 15.1.2 使用缺失值进行计算

我们使用 NaN 来表示缺失信息仅仅是一个丑陋（但有效）的变通方法²。非数字的原始用例是表示不正确操作的结果，例如负数的对数或两个无限实体的减法。因此，我们在处理它们时需要格外小心。

通常，对缺失值进行算术运算也会产生未定义的结果：

```python
np.nan + 2  # "不知道" + 2 == "不知道"
## nan
np.mean([1, np.nan, 2, 3])
## nan
```

某些聚合函数有忽略缺失值的版本：numpy.nanmean、numpy.nanmin、numpy.nanmax、numpy.nanpercentile、numpy.nanstd 等。

```python
np.nanmean([1, np.nan, 2, 3])
## 2.0
```

遗憾的是，直接在 Series 对象上运行这些聚合函数默认会忽略缺失实体。比较在 Series 实例上应用 numpy.mean 与在向量上应用：

```python
x = nhanes.head().loc[:, "BMXHT"]  # 一些示例 Series，无所谓
np.mean(x), np.mean(np.array(x))
## (134.73333333333332, nan)
```

这是相当不幸的行为，因为这样我们可能会错过（sic!）缺失值的存在。因此，提前仔细检查数据集至关重要。

此外，NaN 是浮点类型。因此，它不能存在于逻辑向量等中。

```python
x  # 预览
## 0        NaN
## 1    154.7
## 2     89.3
## 3    160.2
## 4        NaN
## Name: BMXHT, dtype: float64
y = (x > 100)
y
## 0    False
## 1     True
## 2    False
## 3     True
## 4    False
## Name: BMXHT, dtype: bool
```

不幸的是，与缺失值的比较会产生 False，而不是语义上更有效的缺失值。因此，如果我们想保留缺失信息（我们不知道缺失值是否大于 100），我们需要手动操作：

```python
y = y.astype("object")  # 对于 numpy 向量是必需的，对于 pandas Series 则不是
y[np.isnan(x)] = None
y
## 0     None
## 1     True
## 2    False
## 3     True
```

## 4    None
## 名称: BMXHT, 数据类型: object

**练习 15.3** *阅读关于缺失值处理的 pandas 文档³。*

#### 15.1.3 随机缺失还是非随机缺失？

从一般层面（从数学建模的角度）来看，我们可以区分几种缺失模式 [82]：

- *完全随机缺失*：原因与数据无关，且各案例缺失的概率相同；
- *随机缺失*：不同组别内存在不同的缺失概率（例如，有道德的数据科学家可能倾向于拒绝回答特定问题）；
- *非随机缺失*：由于我们未知的原因（例如，数据在不同时间收集，组内可能存在我们不易识别的显著差异，例如，在我们未询问教育或职业背景的数学背景参与者中）。

尝试确定缺失的原因很重要。这通常意味着在特定情况下适合使用何种技术。

#### 15.1.4 丢弃缺失值

我们可以尝试移除（丢弃）至少包含一个、一些或过多缺失值的行或列。然而，这种方案显然不适用于小型数据集，因为其中的每个观测值都很珍贵⁴。

此外，我们*不*应该在缺失是条件性的（例如，数据仅对婴儿可用）或以其他方式依赖于组别（非完全随机）的情况下进行数据移除。否则，例如，可能导致数据集不平衡。

**练习 15.4** *使用 nhanes_p_demo_bmx_2020⁵ 数据集，执行以下操作。*

1. 移除所有仅由缺失值组成的列。
2. 移除所有缺失值超过 20% 的列。
3. 移除所有仅由缺失值组成的行。
4. 移除所有至少包含一个缺失值的行。
5. 移除所有至少包含一个缺失值的列。

> ³ https://pandas.pydata.org/pandas-docs/stable/user_guide/missing_data.html
> ⁴ 另一方面，如果我们想从小型数据集中进行推断，我们应该问问自己这是否是个好主意……与其得出可能不合理的结论，不如避免进行任何数据分析。
> ⁵ https://github.com/gagolews/teaching-data/raw/master/marek/nhanes_p_demo_bmx_2020.csv

提示：在最简单的情况下，`pandas.DataFrame.dropna` 可能有用，否则可以使用 `numpy.isnan` 或 `pandas.DataFrame.isna` 配合 `loc[...]` 或 `iloc[...]`。

#### 15.1.5 均值插补

当我们无法承担或不适合/不方便移除缺失观测值或列时，我们可以尝试应用一些缺失值*插补*技术。不过，需要明确的是：这只是用一些*希望*足够好的估计值来替换它们。

> **重要** 在所有数据分析报告中，我们需要明确说明处理缺失值的方式。有时它们可能强烈影响结果。

考虑一个包含缺失值的示例向量，由 NHANES 研究的成年参与者身高组成。

```
x = nhanes.loc[nhanes.loc[:, "RIDAGEYR"] >= 18, "BMXHT"]
```

最简单的方法是用相应列的均值替换每个缺失值。这不会改变总体平均值，但会降低方差。

```
xi = x.copy()
xi[np.isnan(xi)] = np.nanmean(xi)
```

类似地，我们可以考虑用中位数替换缺失值，或者——在分类数据的情况下——用众数替换。

此外，我们预期身高在性别之间平均存在差异。因此，另一种基本的插补选项是用相应的组内平均值替换缺失值：

```
xg = x.copy()
g = nhanes.loc[nhanes.loc[:, "RIDAGEYR"] >= 18, "RIAGENDR"]
xg[np.isnan(xg) & (g == 1)] = np.nanmean(xg[g == 1])  # 男性
xg[np.isnan(xg) & (g == 2)] = np.nanmean(xg[g == 2])  # 女性
```

不幸的是，无论我们选择哪种插补方法，都会人为地扭曲数据分布并引入某种偏差；参见图 15.1 中 x、xi 和 xg 的直方图。如果我们增加直方图箱的宽度，这些影响可能会被掩盖，但它们仍然存在于数据中。这并不奇怪：我们向样本中添加了许多相同的值。

**练习 15.5** *使用 nhanes_p_demo_bmx_2020*<sup>6</sup> *数据集，执行以下操作。*

<sup>6</sup> https://github.com/gagolews/teaching-data/raw/master/marek/nhanes_p_demo_bmx_2020.csv

![](img/b42e1a7cd7379b89aa232eff22c40592_393_0.png)

图 15.1. 均值插补扭曲了数据分布。

1. 对于每个数值列，用列平均值替换所有缺失值。
2. 对于每个分类列，用列众数替换所有缺失值。
3. 对于每个数值列，用患者性别（由 RIAGENDR 列给出）对应的平均值替换所有缺失值。

#### 15.1.6 基于分类和回归的插补 (*)

我们可以轻松地构建一个缺失值插补器，基于观测值非缺失最近邻的数据平均值；参见第 9.2.1 节和第 12.3.1 节。这是简单想法的扩展：找到与给定观测值最相似的观测值（根据选定标准），然后借用其非缺失测量值。

更一般地，可以在非缺失数据（训练样本）上构建不同的回归或分类模型，然后用这些模型预测的值替换缺失观测值。

> 注 (*) Rubin（例如，在 [61] 中）建议使用一种称为多重插补的程序（另见 [91]），其中创建原始数据集的副本，通过从某些估计分布中抽样来插补缺失值，进行推断，然后汇总结果。此类算法的一个示例实现可在 sklearn.impute.IterativeImputer 中找到。

### 15.2 删失数据和区间数据 (*)

删失数据经常出现在可靠性、风险分析和生物统计学的背景下，其中观测对象可能*失效*（例如，损坏、死亡、退出；例如，参见 [65]）。我们的入门课程显然无法涵盖所有内容。然而，初学者分析师至少需要意识到以下情况的存在：

- *右删失*数据：我们只知道实际值大于记录值（例如，我们在 1000 小时后停止了灯泡可靠性实验，因此那些仍在工作的灯泡的失效时间不会被精确知道）；
- *左删失*数据：真实观测值小于记录值，例如，我们观察到一个组件失效，但我们不知道它在研究开始前已经运行了多长时间。

在这种情况下，例如，记录的数据 1000 本质上可能意味着 $[1000, \infty)$、$[0, 1000]$ 或 $(-\infty, 1000]$。

也可能存在我们知道某个值在某个区间 $[a, b]$ 内的情况。有一些数值库处理*区间计算*，并且存在一些数据分析方法来处理这种情况。

### 15.3 不正确数据

*缺失数据*可能已经在给定样本中被标记。但我们也可能愿意将一些现有值标记为缺失，例如，当它们不正确时。例如：

- 对于文本数据，拼写错误的单词；
- 对于空间数据，不属于现实世界的 GPS 坐标、不存在的邮政编码或无效地址；
- 对于日期时间数据，格式错误的日期时间字符串、不正确的日期（如“2011年2月29日”）、事件的开始日期在结束日期之后；
- 对于物理测量，不符合特定约束的观测值，例如，负年龄或身高超过 300 厘米的人；
- 根本不存在的实体的 ID（例如，未注册或已删除的客户账户）；

等等。

为了能够识别和处理不正确数据，我们需要特定领域的专门知识。理想情况下，基本的数据验证技术已经在数据收集阶段就已应用。例如，当用户提交在线表单时。

有许多工具可以帮助我们识别错误的观测值，例如 hunspell 等拼写检查器。

对于较小的数据集，也可以手动检查观测值。在其他情况下，我们可能需要开发自定义算法来检测数据中的此类错误。

**练习 15.6** 给定一个仅包含数值列的数据框，执行以下操作。

1.  检查每列中的所有数值是否都在 0 到 1000 之间。
2.  检查每列中的所有值是否唯一。
3.  验证所有行的总和是否等于 1.0（允许存在微小的数值误差）。
4.  检查数据框是否仅由 0 和 1 组成。如果确实如此，验证对于每一行，如果某一列中存在 1，则其右侧的所有列也都填充了 1。

许多数据验证方法可以归结为字符串操作；参见第 14 章。它们可能像编写单个正则表达式或检查标签是否在可能值的字典中一样简单，也可能像为自定义上下文无关文法编写自己的解析器一样困难。

**练习 15.7** 一旦我们导入从脏数据源获取的数据，就必须从原始文本中提取相关信息，例如，像 "1" 这样的字符串应转换为浮点数。接下来，我们建议几个任务，这些任务有助于培养涉及一些文本操作的数据验证技能。

给定一个包含文本列的示例数据框（手动创建，请发挥创意），执行以下操作。

1.  删除每个字符串的前导和尾随空格。
2.  检查所有字符串是否可以解释为数字，例如 "23.43"。
3.  验证 YYYY-MM-DD 格式的日期字符串是否正确。
4.  判断 YYYY-MM-DD hh:mm:ss 格式的日期时间字符串是否正确。
5.  检查所有字符串是否为 (+NN) NNN-NNN-NNN 或 (+NN) NNNN-NNN-NNN 的形式，其中 N 表示任意数字（有效的电话号码）。
6.  检查所有字符串是否为有效的国家名称。
7.  (*) 给定一个人的出生日期、性别和波兰身份证号码 PESEL，检查该身份证是否正确。
8.  (*) 判断一个字符串是否代表正确的国际银行账号（IBAN）（注意 IBAN 有两个校验位）。
9.  (*) 将文本音译为 ASCII，例如 "żółty ©" 转换为 "zolty (C)"。
10. (**) 使用外部拼写检查器，判断每个字符串是否为有效的英文单词。
11. (**) 使用外部拼写检查器，确定每个字符串是否为有效的英文单数名词。
12. (**) 使用自定义词典解析所有缩写，例如 "Kat. " → "Katherine"，"Gr. " → "Grzegorz"。

### 15.4 异常值

另一组值得检查的观测值是*异常值*。我们可以将其定义为位于密度显著低于其邻域的区域中的样本。

异常值可能是由于错误或其本身异常而存在，但它们也可能仅仅是有趣的、原创的或新颖的。毕竟，统计学并不赋予数据项任何意义；是人类赋予的。

我们如何处理异常值是一个单独的决定。我们可以丢弃它们、更正它们、用缺失值替换它们（然后可能进行插补），或者单独分析它们。特别是，统计学中有一个单独的子领域，称为极值理论，它关注于预测非常大的观测值的分布（例如，用于模拟洪水、极端降雨或气温）；参见，例如 [5]。但这是一个更高级课程的主题；参见，例如 [51]。在那之前，让我们坚持一些更简单的设置。

#### 15.4.1 用于正态分布数据的 3/2 IQR 规则

对于一维数据（或矩阵和数据框中的单个列），通常应手动检查前几个最小和最大的观测值。例如，可能有人意外地将患者的身高以米为单位输入，而不是厘米：这种情况很容易检测到。数据科学家就像侦探。

让我们回顾一下在箱线图部分（第 5.1.4 节）讨论的经验法则。对于预期来自正态分布的数据，任何不落在区间 $[Q_1 - 1.5\text{IQR}, Q_3 + 1.5\text{IQR}]$ 内的值都可以被视为可疑。此定义仅基于四分位数，因此不受潜在异常值的影响（它们是稳健的统计量；比较 [51]）。此外，神奇的常数 1.5 是一个很好的整数，因此容易记忆（一个有吸引力的特点）。它既不太小也不太大；对于正态分布 $N(\mu, \sigma)$，上述区间大致对应于 $[\mu - 2.698\sigma, \mu + 2.698\sigma]$，获得区间外值的概率约为 0.7%。换句话说，对于一个*真正*正态分布（未被任何东西污染）的大小为 1000 的样本，只有七个观测值会被标记出来。手动检查它们不是问题。

> 注意 (*) 我们可以选择不同的阈值。例如，对于正态分布 N(10, 1)，尽管观察到大于 15 的值的概率*理论上*不为零，但它小于 0.000029%，因此将此观测值视为可疑是合理的。另一方面，我们不想将太多观测值标记为异常值：手动检查它们可能过于费力。

**练习 15.8** *检查 `nhanes_p_demo_bmx_2020`[^10] 中每一列的几个最小和最大观测值，看看它们是否合理。*

**练习 15.9** *根据 RIA-GENDR 列定义的每个组，分别执行上述操作。*

#### 15.4.2 一维密度估计 (*)

对于偏态分布，例如代表收入的分布，非常大的孤立观测值可能没有任何问题，至少在统计学上是这样。

对于实数线上分离良好的多峰分布，异常值有时也可能落在高密度区域之间。

**示例 15.10** *图 15.2 说明了箱线图本身或 1.5IQR 规则可能不是多峰数据的理想工具。这里，我们有一个 N(10, 1) 和 N(25, 1) 样本的混合，以及四个潜在的异常值 0、15、45 和 50。*

```python
x = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/blobs2.txt")
plt.subplot(1, 2, 1)
plt.boxplot(x, vert=False)
plt.yticks([])
plt.subplot(1, 2, 2)
plt.hist(x, bins=50, color="lightgray", edgecolor="black")
plt.ylabel("Count")

plt.show()
```

第 8.4 节讨论的固定半径搜索技术可用于估计底层的概率密度函数。给定一个数据样本 $\boldsymbol{x} = (x_1, \dots, x_n)$，考虑[^11]：

$$\hat{f}_r(z) = \frac{1}{2rn} \sum_{i=1}^n |B_r(z)|,$$

其中 $|B_r(z)|$ 表示 $\boldsymbol{x}$ 中与 $z$ 的距离不大于 $r$ 的观测值数量，即落在区间 $[z-r, z+r]$ 内。

```python
n = len(x)
r = 1  # 半径 - 可以尝试不同的值
```

![](img/b42e1a7cd7379b89aa232eff22c40592_398_0.png)

图 15.2. 使用箱线图，我们可能无法检测到一些异常值。

（接上页）

```python
import scipy.spatial
t = scipy.spatial.KDTree(x.reshape(-1, 1))
dx = pd.Series(t.query_ball_point(x.reshape(-1, 1), r)).str.len() / (2*r*n)
dx[:6]  # 预览
## 0    0.000250
## 1    0.116267
## 2    0.116766
## 3    0.166667
## 4    0.076098
## 5    0.156188
## dtype: float64
```

然后，位于低密度区域的样本点（即所有满足 $\hat{f}_r(x_i)$ 较小的 $x_i$）可以被标记出来以供进一步检查：

```python
x[dx < 0.001]
## array([ 0.        , 13.57157922, 15.        , 45.        , 50.        ])
```

参见图 15.3 了解 $\hat{f}_r$ 的说明。当然，$r$ 必须谨慎选择，就像直方图中的分箱数一样。

```python
z = np.linspace(np.min(x)-5, np.max(x)+5, 1001)
dz = pd.Series(t.query_ball_point(z.reshape(-1, 1), r)).str.len() / (2*r*n)
plt.plot(z, dz, label=f"density estimator ($r={r}$)")
plt.hist(x, bins=50, color="lightgray", edgecolor="black", density=True)
plt.ylabel("Density")
plt.show()
```

#### 15.4.3 多维密度估计（*）

到目前为止，我们应该已经习惯了一个事实：一维数据投影可能会导致我们丢失太多信息。某些值在单独考虑时可能看起来完全正常，但将它们绘制在二维图中就会揭示现实情况比这更复杂。

图15.4展示了一个示例数据集的两个自然投影的分布：

```python
X = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/blobs1.txt", delimiter=",")
plt.figure(figsize=(plt.rcParams["figure.figsize"][0], )*2)  # width=height
plt.subplot(2, 2, 1)
plt.boxplot(X[:, 0], vert=False)
plt.yticks([1], ["X[:, 0]"])
plt.subplot(2, 2, 2)
plt.hist(X[:, 0], bins=20, color="lightgray", edgecolor="black")
plt.title("X[:, 0]")
plt.subplot(2, 2, 3)
plt.boxplot(X[:, 1], vert=False)
plt.yticks([1], ["X[:, 1]"])
plt.subplot(2, 2, 4)
plt.hist(X[:, 1], bins=20, color="lightgray", edgecolor="black")
plt.title("X[:, 1]")
plt.show()
```

这里没有什么可疑之处。真的吗？

图15.5中的散点图揭示了数据由两个相当容易分离的簇组成：

```python
plt.plot(X[:, 0], X[:, 1], "o")
plt.axis("equal")
plt.show()
```

有一些观测值可能被标记为异常值。事实是，作者本人在数据集的最后注入了八个垃圾点。哈。

```python
X[-8:, :]
## array([[-3. ,  3. ],
##        [ 3. ,  3. ],
##        [ 3. , -3. ],
##        [-3. , -3. ],
##        [-3.5,  3.5],
##        [-2.5,  2.5],
##        [-2. ,  2. ],
##        [-1.5,  1.5]])
```

图15.5. blobs1数据集的散点图。

处理多维数据需要稍微更复杂的方法；参见，例如，[2]。一个相当直接的方法是检查在某个假定大小 $r > 0$ 的半径内是否存在任何点。如果不存在，我们可以将其视为异常值。这是前述一维密度估计方法的一个变体$^{12}$。

**示例15.11** 考虑以下代码块：

```python
t = scipy.spatial.KDTree(X)
n = t.query_ball_point(X, 0.2)  # r=0.2 (半径) - 自己尝试调整
c = np.array(pd.Series(n).str.len())
c[[0, 1, -2, -1]]  # 预览
## array([42, 30,  1,  1])
```

$c[i]$ 给出了在 $X[i, :]$ 的 $r$-半径内（相对于欧几里得距离）的点的数量，包括该点本身。因此，$c[i]==1$ 表示一个潜在的异常值，参见图15.6的说明。

> 12 (**) 我们可以很容易地将输出归一化以获得真正的二维核密度估计器，但多元统计超出了本课程的范围。特别是，数据可能具有固定的边际分布（投影到一维），但它们的多维图像可能非常不同，这在copula理论[68]中有精彩的描述。

```python
plt.plot(X[c > 1, 0], X[c > 1, 1], "o", label="normal point")
plt.plot(X[c == 1, 0], X[c == 1, 1], "v", label="outlier")
plt.axis("equal")
plt.legend()
plt.show()
```

图15.6. 基于固定半径搜索的blobs1数据集异常值检测。

## 15.5 练习

**练习15.12** *在numpy和pandas中如何表示缺失值？*

**练习15.13** *解释处理数值向量中缺失值的一些基本策略。*

**练习15.14** *为什么我们必须非常明确地说明我们处理缺失值和其他可疑数据的方式？将我们不喜欢或认为不合适、有争议、危险、与我们政治观点不相容的观测值标记为缺失（或完全删除）是否可取？*

**练习15.15** *用样本算术平均值替换收入数据（如uk_income_simulated_2020<sup>13</sup>数据集）中的缺失值是否是一个明智的策略？*

**练习15.16** *完全随机缺失、随机缺失和非随机缺失之间有什么区别？*

<sup>13</sup> https://github.com/gagolews/teaching-data/raw/master/marek/uk_income_simulated_2020.txt

**练习15.17** *列出处理可能包含异常值的数据的一些基本策略。*

# 16 时间序列

到目前为止，我们主要使用`numpy`和`pandas`来存储：

- *独立*测量值，其中每一行给出，例如，不同受试者的体重、身高……记录；我们通常将这些视为一个或多个总体的代表性子集的样本，每个样本在特定时间点记录；
- 以表格或图形形式报告的数据摘要，例如，给出相应类别或标签计数的频率分布。

在本章中，我们将探索与*时间序列*处理相关的最基本概念，即由离散时间索引的信号。通常，时间序列是在等间隔时刻采样的测量序列，例如，每秒探测一次的患者心率、每日平均汇率或在某个地点记录的最高年温度。

## 16.1 时间顺序和折线图

考虑斯波坎国际机场（美国华盛顿州斯波坎）在1889-08-01（第一个观测值）至2021-12-31（最后一个观测值）之间的每日温度中值[^1]（单位：摄氏度）。

```python
temps = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/spokane_temperature.txt")
```

让我们预览2021年12月的数据：

```python
temps[-31:]  # 最后31天
## array([ 11.9,   5.8,   0.6,   0.8,  -1.9,  -4.4,  -1.9,   1.4,  -1.9,
##        -1.4,   3.9,   1.9,   1.9,  -0.8,  -2.5,  -3.6, -10. ,  -1.1,
##        -1.7,  -5.3,  -5.3,  -0.3,   1.9,  -0.6,  -1.4,  -5. ,  -9.4,
##       -12.8, -12.2, -11.4, -11.4])
```

以下是整个样本的一些数据汇总。首先是常用的分位数：

> [^1] 注意，中值是给定日期观测到的最低和最高温度的平均值，并不是每日平均读数的一个特别好的估计值。此数据集仅用于说明目的。

```python
np.quantile(temps, [0, 0.25, 0.5, 0.75, 1])
## array([-26.9,   2.2,   8.6,  16.4,  33.9])
```

然后是算术平均值和标准差：

```python
np.mean(temps), np.std(temps)
## (8.990273958441023, 9.16204388619955)
```

数据分布的图形摘要如图16.1所示。

```python
plt.violinplot(temps, vert=False, showextrema=False)
plt.boxplot(temps, vert=False)
plt.show()
```

在计算数据汇总或绘制直方图时，元素的顺序并不重要。与*独立*测量值的情况相反，表示时间序列的向量不必简单地被视为无关项目的混合包。

> **重要** 在时间序列中，对于任何给定的项目 $x_i$，其相邻元素 $x_{i-1}$ 和 $x_{i+1}$ 表示直接在其之前和之后发生的记录。我们可以利用这种*时间顺序*来建模*连续测量如何相互依赖*，描述它们随时间的变化，预测未来值，检测季节性和长期趋势，等等。

图16.2描绘了2021年的数据，绘制为时间的函数。我们所看到的通常被称为*折线图*（线形图）：数据点由直线段连接。存在一些可见的季节性变化，例如，显然，冬天比夏天冷。在北半球典型的季节性模式之上，还有一些自然的变异性。

```python
plt.plot(temps[-365:])
plt.xticks([0, 181, 364], ["2021-01-01", "2021-07-01", "2021-12-31"])
plt.show()
```

图16.2. 斯波坎2021年每日温度中值的折线图。

## 16.2 处理日期时间和时间差

### 16.2.1 表示：UNIX纪元

`numpy.datetime64`是一种表示日期时间的类型。通常，我们将从字符串创建日期。例如：

```python
d = np.array([
    "1889-08-01", "1970-01-01", "1970-01-02", "2021-12-31", "today"
], dtype="datetime64[D]")
d
## array(['1889-08-01', '1970-01-01', '1970-01-02', '2021-12-31',
##        '2024-01-23'], dtype='datetime64[D]')
```

2 https://numpy.org/doc/stable/reference/arrays.datetime.html

日期时间的处理方式类似：

```python
dt = np.array(["1970-01-01T02:01:05", "now"], dtype="datetime64[s]")
dt
## array(['1970-01-01T02:01:05', '2024-01-23T03:16:21'],
##        dtype='datetime64[s]')
```

> **重要提示** 在内部，日期时间被表示为自UNIX纪元（1970-01-01T00:00:00 UTC时区）以来的天数（datetime64[D]）或秒数（datetime64[s]）。

让我们验证一下前面的说法：

```python
d.astype(int)
## array([-29372,       0,       1,   18992,   19745])
dt.astype(int)
## array([       7265, 1705979781])
```

稍加思考，这正是我们所预期的。

**练习 16.1** (*) 编写一个正则表达式，从一个（可能很长的）字符串中提取所有YYYY-MM-DD格式的日期，并将其转换为datetime64。

### 16.2.2 时间差

得益于`numpy.timedelta64`对象，计算日期时间差（时间增量）成为可能：

```python
d - np.timedelta64(1, "D")  # 减去1天
## array(['1889-07-31', '1969-12-31', '1970-01-01', '2021-12-30',
##        '2024-01-22'], dtype='datetime64[D]')
dt + np.timedelta64(12, "h")  # 加上12小时
## array(['1970-01-01T14:01:05', '2024-01-23T15:16:21'],
##        dtype='datetime64[s]')
```

此外，`numpy.arange`（另见`pandas.date_range`）可以生成等间隔的日期时间序列：

```python
dates = np.arange("1889-08-01", "2022-01-01", dtype="datetime64[D]")
dates[:3]  # 预览
## array(['1889-08-01', '1889-08-02', '1889-08-03'], dtype='datetime64[D]')
dates[-3:]  # 预览
## array(['2021-12-29', '2021-12-30', '2021-12-31'], dtype='datetime64[D]')
```

### 16.2.3 数据框中的日期时间

日期和日期时间可以嵌入到pandas数据框中：

```python
spokane = pd.DataFrame(dict(
    date=np.arange("1889-08-01", "2022-01-01", dtype="datetime64[D]"),
    temp=temps
))
spokane.head()
##         date  temp
## 0 1889-08-01  21.1
## 1 1889-08-02  20.8
## 2 1889-08-03  22.2
## 3 1889-08-04  21.7
## 4 1889-08-05  18.3
```

当我们要求`date`列成为数据框的索引（即行标签）时，我们就可以非常容易地使用`loc[...]`和字符串切片来选择日期范围（更多细节请参考`pandas.DatetimeIndex`的手册）。

```python
spokane.set_index("date").loc["2021-12-25":, :].reset_index()
##         date  temp
## 0 2021-12-25  -1.4
## 1 2021-12-26  -5.0
## 2 2021-12-27  -9.4
## 3 2021-12-28 -12.8
## 4 2021-12-29 -12.2
## 5 2021-12-30 -11.4
## 6 2021-12-31 -11.4
```

**示例 16.2** *图16.3描绘了过去五年的温度：*

```python
x = spokane.set_index("date").loc["2017-01-01":, "temp"].reset_index()
plt.plot(x.date, x.temp)
plt.show()
```

`pandas.to_datetime`函数也可以将任意格式的日期字符串（例如"MM/DD/YYYY"或"DD.MM.YYYY"）转换为`datetime64`的Series。

```python
dates = ["05.04.1991", "14.07.2022", "21.12.2042"]
dates = pd.Series(pd.to_datetime(dates, format="%d.%m.%Y"))
dates
## 0    1991-04-05
## 1    2022-07-14
## 2    2042-12-21
## dtype: datetime64[ns]
```

**练习 16.3** *从`birth_dates`<sup>3</sup>数据集中，选择所有年龄小于18岁（截至当前日期）的人。*

一些日期时间函数和相关属性可以通过`pandas.Series.dt`访问器来引用，这类似于*第14章*中讨论的`pandas.Series.str`。

<sup>3</sup> https://github.com/gagolews/teaching-data/raw/master/marek/birth_dates.csv

![](img/b42e1a7cd7379b89aa232eff22c40592_409_0.png)

图16.3. 2017–2021年斯波坎市每日温度中值折线图。

例如，可以使用以下方式将日期时间对象按照自定义格式说明符转换为字符串：

```python
dates.dt.strftime("%d.%m.%Y")
## 0    05.04.1991
## 1    14.07.2022
## 2    21.12.2042
## dtype: object
```

我们还可以提取不同的日期或时间字段，例如日期、时间、年、月、日、一年中的第几天、小时、分钟、秒等。例如：

```python
dates_ymd = pd.DataFrame(dict(
    year  = dates.dt.year,
    month = dates.dt.month,
    day   = dates.dt.day
))
dates_ymd
##    year  month  day
## 0  1991      4    5
## 1  2022      7   14
## 2  2042     12   21
```

反过来，我们应该注意，**pandas.to_datetime**可以将包含名为year、month、day等列的数据框转换为日期时间对象：

```python
pd.to_datetime(dates_ymd)
## 0    1991-04-05
## 1    2022-07-14
## 2    2042-12-21
## dtype: datetime64[ns]
```

**示例 16.4** 让我们提取日期的月份和年份部分，以计算过去50年左右的月平均温度：

```python
x = spokane.set_index("date").loc["1970":, ].reset_index()
mean_monthly_temps = x.groupby([
    x.date.dt.year.rename("year"),
    x.date.dt.month.rename("month")
]).temp.mean().unstack()
mean_monthly_temps.head().round(1)  # 预览
## month    1    2    3    4    5    6    7    8    9    10    11    12
## year
## 1970  -3.4  2.3  2.8  5.3  12.7  19.0  22.5  21.2  12.3  7.2  2.2  -2.4
## 1971  -0.1  0.8  1.7  7.4  13.5  14.6  21.0  23.4  12.9  6.8  1.9  -3.5
## 1972  -5.2  -0.7  5.2  5.6  13.8  16.6  20.0  21.7  13.0  8.4  3.5  -3.7
## 1973  -2.8  1.6  5.0  7.8  13.6  16.7  21.8  20.6  15.4  8.4  0.9  0.7
## 1974  -4.4  1.8  3.6  8.0  10.1  18.9  19.9  20.1  15.8  8.9  2.4  -0.8
```

图16.4在热力图上描绘了这些数据。我们重新发现了终极真理：冬天寒冷，而夏天生活轻松，多么美好的世界。

```python
sns.heatmap(mean_monthly_temps)
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_410_0.png)

图16.4. 月平均温度。

## 16.3 基本操作

### 16.3.1 重新审视差分与累积和

回顾第5.5.1节中的`numpy.diff`函数及其几乎逆运算`numpy.cumsum`。前者可以将时间序列转换为相对变化（增量）向量，$\Delta_i = x_{i+1} - x_i$。

```python
x = temps[-7:]  # 最后7天
x
## array([ -1.4,  -5. ,  -9.4, -12.8, -12.2, -11.4, -11.4])
```

迭代差分（增量）为：

```python
d = np.diff(x)
d
## array([-3.6, -4.4, -3.4,  0.6,  0.8,  0. ])
```

例如，在上周的第二天和第一天之间，温度中值下降了-3.6°C。

反过来，这里是增量的累积和：

```python
np.cumsum(d)
## array([ -3.6,  -8. , -11.4, -10.8, -10. , -10. ])
```

这将增量转换回了原始序列的平移版本。但我们需要其中的第一个（根）观测值来完整地恢复数据集：

```python
x[0] + np.append(0, np.cumsum(d))
## array([ -1.4,  -5. ,  -9.4, -12.8, -12.2, -11.4, -11.4])
```

**练习 16.5** 考虑euraud-20200101-20200630-no-na数据集，该数据集列出了2020年上半年（还记得COVID-19吗？）的每日EUR/AUD汇率，已移除缺失观测值。使用`numpy.diff`计算每日价格变化的最小值、中位数、平均值和最大值。同时，为这些增量绘制一个箱线图。

**示例 16.6** (*) 指数分布族有时用于对不同事件之间的时间（增量）进行建模。在假设系统平均产生恒定数量的事件且它们彼此独立发生的情况下，这可能是一个合理的选择，例如，用于计算高峰时段云服务请求之间的时间、在墨尔本南十字星车站附近路口等待下一个行人出现的时间，或者银行柜员与客户互动所需的时间（有一整个应用数学分支叫做排队论，专门处理这类建模）。

4 https://github.com/gagolews/teaching-data/raw/master/marek/euraud-20200101-20200630-no-na.txt

指数族由尺度参数$s > 0$标识，它同时也是其期望值。$\text{Exp}(s)$的概率密度函数对于$x \geq 0$由下式给出：

$$f(x) = \frac{1}{s}e^{-x/s},$$

否则$f(x) = 0$。我们需要注意：有些教科书选择用$\lambda = 1/s$而不是$s$作为参数。**scipy**包也使用这种约定。

这是一个伪随机样本，平均每分钟有五个事件：

```python
np.random.seed(123)
l = 60/5  # 平均每60秒5个事件
d = scipy.stats.expon.rvs(size=1200, scale=l)
np.round(d[:8], 3)  # 预览
## array([14.307,  4.045,  3.087,  9.617, 15.253,  6.601, 47.412, 13.856])
```

这给出了事件之间的等待时间，单位为秒。

尺度参数的一个自然样本估计量是：

```python
np.mean(d)
## 11.839894504211724
```

结果接近我们的预期，即事件之间的间隔$s = 12$秒。

我们可以将当前样本转换为日期时间（从一个固定的日历日期开始），如下所示。注意，我们将以毫秒为单位测量增量，以避免精度损失；datetime64基于整数，而非浮点数。

```python
t0 = np.array("2022-01-01T00:00:00", dtype="datetime64[ms]")
d_ms = np.round(d*1000).astype(int)  # 单位为毫秒
t = t0 + np.array(np.cumsum(d_ms), dtype="timedelta64[ms]")
t[:8]  # 预览
## array(['2022-01-01T00:00:14.307', '2022-01-01T00:00:18.352',
##        '2022-01-01T00:00:21.439', '2022-01-01T00:00:31.056',
##        '2022-01-01T00:00:46.309', '2022-01-01T00:00:52.910',
##        '2022-01-01T00:01:40.322', '2022-01-01T00:01:54.178'],
##       dtype='datetime64[ms]')
t[-2:]  # 预览
## array(['2022-01-01T03:56:45.312', '2022-01-01T03:56:47.890'],
##        dtype='datetime64[ms]')
```

作为练习，让我们应用分箱并计算每小时发生的事件数量：

```python
b = np.arange(  # 四个1小时间隔（五个时间点）
    "2022-01-01T00:00:00", "2022-01-01T05:00:00",
    1000*60*60,  # 1小时的毫秒数
    dtype="datetime64[ms]"
)
np.histogram(t, bins=b)[0]
## array([305, 300, 274, 321])
```

我们预计每秒发生5个事件，即每小时300个事件。另外，从统计学课程中我们知道，对于指数分布的事件间隔时间，单位时间内的事件数服从泊松分布。

**练习 16.7** ($^*$) 考虑 `wait_times`$^5$ 数据集，它给出了某些连续事件之间的时间间隔（以秒为单位）。估计每小时的事件发生率。绘制一个直方图来表示每小时的事件数量。

**练习 16.8** ($^*$) 考虑 `btcusd_ohlcv_2021_dates`$^6$ 数据集，它给出了2021年每日的BTC/USD汇率：

```python
btc = pd.read_csv("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/btcusd_ohlcv_2021_dates.csv",
    comment="#").loc[:, ["Date", "Close"]]
btc["Date"] = btc["Date"].astype("datetime64[s]")
btc.head(12)
```

|          Date |     Close |
| :----------- | --------: |
| 2021-01-01   | 29374.152 |
| 2021-01-02   | 32127.268 |
| 2021-01-03   | 32782.023 |
| 2021-01-04   | 31971.914 |
| 2021-01-05   | 33992.430 |
| 2021-01-06   | 36824.363 |
| 2021-01-07   | 39371.043 |
| 2021-01-08   | 40797.609 |
| 2021-01-09   | 40254.547 |
| 2021-01-10   | 38356.441 |
| 2021-01-11   | 35566.656 |
| 2021-01-12   | 33922.961 |

编写一个函数，将其转换为滞后表示形式，这是某些机器学习算法的一种便捷形式。

1. 添加 `Change` 列，给出价格相对于前一天的变化量。
2. 添加 `Dir` 列，指示变化是正向还是负向。
3. 添加 `Lag1`、...、`Lag5` 列，给出前五天的变化量。

结果数据框的前几行应如下所示（假设我们不希望有任何缺失值）：

|          Date |  Close |   Change | Dir |     Lag1 |     Lag2 |     Lag3 |     Lag4 |     Lag5 |
| :----------- | -----: | -------: | :-- | -------: | -------: | -------: | -------: | -------: |
| 2021-01-07   |  39371 |  2546.68 | inc |  2831.93 |  2020.52 |  -810.11 |   654.76 |  2753.12 |
| 2021-01-08   |  40798 |  1426.57 | inc |  2546.68 |  2831.93 |  2020.52 |  -810.11 |   654.76 |
| 2021-01-09   |  40255 |  -543.06 | dec |  1426.57 |  2546.68 |  2831.93 |  2020.52 |  -810.11 |
| 2021-01-10   |  38356 | -1898.11 | dec |  -543.06 |  1426.57 |  2546.68 |  2831.93 |  2020.52 |
| 2021-01-11   |  35567 | -2789.78 | dec | -1898.11 |  -543.06 |  1426.57 |  2546.68 |  2831.93 |
| 2021-01-12   |  33923 | -1643.69 | dec | -2789.78 | -1898.11 |  -543.06 |  1426.57 |  2546.68 |

在第六行（代表2021-01-12），*Lag1* 对应于2021-01-11的 *Change*，*Lag2* 给出2021-01-10的 *Change*，依此类推。

为了增加趣味性，请确保你的代码能够生成任意数量（由函数的另一个参数定义）的滞后变量。

### 16.3.2 使用移动平均进行平滑

对于时间序列，考虑处理整个连续点批次是有意义的，因为它们之间存在时间依赖性。特别是，我们可以考虑在特定大小的*滚动窗口*内计算不同的聚合值。例如，给定序列 $(x_1, x_2, \dots, x_n)$ 的 *k-移动平均* 是一个向量 $(y_1, y_2, \dots, y_{n-k+1})$，满足：

$$y_i = \frac{1}{k} (x_i + x_{i+1} + \dots + x_{i+k-1}) = \frac{1}{k} \sum_{j=1}^{k} x_{i+j-1},$$

即从 $x_i$ 开始的 $k \leq n$ 个连续观测值的算术平均值。

例如，以下是2011年12月最后七天的温度：

```python
x = spokane.set_index("date").iloc[-7:, :]
x
```

|            date |  temp |
| :------------- | ----: |
| 2021-12-25     |  -1.4 |
| 2021-12-26     |  -5.0 |
| 2021-12-27     |  -9.4 |
| 2021-12-28     | -12.8 |
| 2021-12-29     | -12.2 |
| 2021-12-30     | -11.4 |
| 2021-12-31     | -11.4 |

3-移动（滚动）平均：

```python
x.rolling(3, center=True).mean().round(2)
```

|            date |   temp |
| :------------- | -----: |
| 2021-12-25     |    NaN |
| 2021-12-26     |  -5.27 |
| 2021-12-27     |  -9.07 |
| 2021-12-28     | -11.47 |
| 2021-12-29     | -12.13 |
| 2021-12-30     | -11.67 |
| 2021-12-31     |    NaN |

我们依次得到：前三个观测值的平均值；第二、第三和第四个项目的平均值；然后是第三、第四和第五个的平均值；依此类推。注意，观测值是以中心化的方式处理的，使得序列的开头和结尾具有相同数量的缺失值。这样，我们将第一个三天移动平均（前三天温度的平均值）视为第二天的代表值。

现在来点完全不同的；5-移动平均：

```python
x.rolling(5, center=True).mean().round(2)
```

|            date |   temp |
| :------------- | -----: |
| 2021-12-25     |    NaN |
| 2021-12-26     |    NaN |
| 2021-12-27     |  -8.16 |
| 2021-12-28     | -10.16 |
| 2021-12-29     | -11.44 |
| 2021-12-30     |    NaN |
| 2021-12-31     |    NaN |

应用移动平均有一个很好的效果，即*平滑*掉各种广义上的噪声。为了说明这一点，请将图16.3中过去五年的温度数据与其平均版本（图16.5）进行比较。

```python
x = spokane.set_index("date").loc["2017-01-01":, "temp"]
x30 = x.rolling(30, center=True).mean()
x100 = x.rolling(100, center=True).mean()
plt.plot(x30, label="30-day moving average")
plt.plot(x100, "r--", label="100-day moving average")
plt.legend()
plt.show()
```

**练习 16.9** (\*) 其他聚合函数也可以应用于滚动窗口。在同一图中绘制一年移动最小值、中位数和最大值的图。

### 16.3.3 检测趋势和季节性模式

得益于窗口化聚合，我们也可以检测总体趋势（当使用较长的窗口时）。例如，让我们计算过去50多年数据的十年移动平均：

```python
x = spokane.set_index("date").loc["1970-01-01":, "temp"]
x10y = x.rolling(3653, center=True).mean()
```

基于此，我们可以计算去趋势序列：

```python
xd = x - x10y
```

季节性模式可以通过平滑去趋势后的数据来揭示，例如使用一年移动平均：

```python
xd1y = xd.rolling(365, center=True).mean()
```

图16.6说明了这一点。

```python
plt.plot(x10y, label="trend")
plt.plot(xd1y, "r--", label="seasonal pattern")
plt.legend()
plt.show()
```

此外，如果我们知道季节性模式的长度（在我们的例子中，大约365天），我们可以绘制季节性图，其中每个季节（这里：年）有一条单独的曲线，并且所有序列共享相同的x轴（这里：一年中的第几天）；参见图16.7。

```python
cmap = plt.colormaps.get_cmap("coolwarm")
x = spokane.set_index("date").loc["1970-01-01":, :].reset_index()
for year in range(1970, 2022, 5):  # selected years only
    y = x.loc[x.date.dt.year == year, :]
    plt.plot(y.date.dt.dayofyear, y.temp,
             c=cmap((year-1970)/(2021-1970)), alpha=0.3,
             label=year if year % 10 == 0 else None)
avex = x.temp.groupby(x.date.dt.dayofyear).mean()
plt.plot(avex.index, avex, "g-", label="Average")  # all years
plt.legend()
plt.xlabel("Day of year")
plt.ylabel("Temperature")
plt.show()
```

**练习 16.10** 为整个数据范围（即1889–2021年）绘制类似的图。

**练习 16.11** 尝试使用 `pd.Series.dt.strftime` 和自定义格式化器，而不是 `pd.Series.dt.dayofyear`。

### 16.3.4 填补缺失值

时间序列中的缺失值可以根据相邻非缺失观测值的信息进行填补。毕竟，通常情况下，例如，今天的天气与昨天和明天的天气“相似”。

处理时间序列中缺失值最直接的方法是：

- 前向填充 – 传播最后一个非缺失观测值，
- 后向填充 – 获取下一个非缺失值，
- 在两个相邻非缺失值之间进行线性插值 – 特别是，单个缺失值将被其邻居的平均值替换。

**示例 16.12** 经典的 `air_quality_1973` 数据集给出了1973年5月至9月期间纽约的一些每日空气质量测量值。让我们填补太阳辐射列中的前几个观测值：

```python
air = pd.read_csv("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/r/air_quality_1973.csv",
    comment="#")
x = air.loc[:, "Solar.R"].iloc[:12]
pd.DataFrame(dict(
    original=x,
    ffilled=x.ffill(),
    bfilled=x.bfill(),
    interpolated=x.interpolate(method="linear")
))
```

|    | original | ffilled | bfilled | interpolated |
| :- | -------: | ------: | ------: | -----------: |
| 0  |    190.0 |   190.0 |   190.0 |   190.000000 |
| 1  |    118.0 |   118.0 |   118.0 |   118.000000 |
| 2  |    149.0 |   149.0 |   149.0 |   149.000000 |
| 3  |    313.0 |   313.0 |   313.0 |   313.000000 |
| 4  |      NaN |   313.0 |   299.0 |   308.333333 |
| 5  |      NaN |   313.0 |   299.0 |   303.666667 |
| 6  |    299.0 |   299.0 |   299.0 |   299.000000 |
| 7  |     99.0 |    99.0 |    99.0 |    99.000000 |
| 8  |     19.0 |    19.0 |    19.0 |    19.000000 |
| 9  |    194.0 |   194.0 |   194.0 |   194.000000 |
| 10 |      NaN |   194.0 |   256.0 |   225.000000 |
| 11 |    256.0 |   256.0 |   256.0 |   256.000000 |

**练习 16.13** (*) 使用 `air_quality_2018` 数据集：

7 https://github.com/gagolews/teaching-data/raw/master/r/air_quality_1973.csv
8 https://github.com/gagolews/teaching-data/raw/master/marek/air_quality_2018.csv.gz

### 16.3.5 绘制多维时间序列

以 $n \times m$ 矩阵形式存储的多维时间序列，最好视为 $m$ 个时间序列——它们可能相关，也可能不相关——但都在相同的 $n$ 个时间点上采样（例如，$n$ 个连续交易日上的 $m$ 支不同股票）。

考虑2020年上半年的货币汇率：

```python
eurxxx = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/eurxxx-20200101-20200630-no-na.csv",
    delimiter=",")
eurxxx[:6, :]  # preview
## array([[1.6006 , 7.7946 , 0.84828, 4.2544 ],
##        [1.6031 , 7.7712 , 0.85115, 4.2493 ],
##        [1.6119 , 7.8049 , 0.85215, 4.2415 ],
##        [1.6251 , 7.7562 , 0.85183, 4.2457 ],
##        [1.6195 , 7.7184 , 0.84868, 4.2429 ],
##        [1.6193 , 7.7011 , 0.85285, 4.2422 ]])
```

这给出了EUR/AUD（1欧元兑换多少澳元）、EUR/CNY（人民币）、EUR/GBP（英镑）和EUR/PLN（波兰兹罗提）的汇率，顺序如上。让我们绘制这四个时间序列；参见图16.8。

```python
dates = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/euraud-20200101-20200630-dates.txt",
    dtype="datetime64[s]")
labels = ["AUD", "CNY", "GBP", "PLN"]
styles = ["solid", "dotted", "dashed", "dashdot"]
for i in range(eurxxx.shape[1]):
    plt.plot(dates, eurxxx[:, i], ls=styles[i], label=labels[i])
plt.legend(loc="upper right", bbox_to_anchor=(1, 0.9))  # a bit lower
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_420_0.png)

图16.8. 2020年上半年的EUR/AUD、EUR/CNY、EUR/GBP和EUR/PLN汇率。

不幸的是，它们的量纲各不相同。这就是为什么该图不一定易于阅读。最好将这些时间序列绘制在四个独立的图上（参见第12.2.5节中的网格图）。

另一个想法是描绘相对于某一天（比如第一天）价格的*相对*汇率；参见图16.9。

```python
for i in range(eurxxx.shape[1]):
    plt.plot(dates, eurxxx[:, i]/eurxxx[0, i],
             ls=styles[i], label=labels[i])
plt.legend()
plt.show()
```

这样，例如，3月中旬的相对EUR/AUD汇率约为1.15，意味着如果一个澳大利亚人在第一天购买了一些欧元，然后在大约三个月后卖出，他们的财富将增加15%（欧元相对于澳元升值了15%）。

**练习16.14** *基于EUR/AUD和EUR/PLN的记录，计算并绘制AUD/PLN以及PLN/AUD的汇率。*

**练习16.15** *（*）在单个图上绘制EUR/AUD和EUR/GBP的汇率，但每个系列使用自己的y轴。*

**练习16.16** *（*）绘制你最喜欢的货币在更长时期内的EUR/xxx汇率。*

9 https://matplotlib.org/stable/gallery/subplots_axes_and_figures/secondary_axis.html

![](img/b42e1a7cd7379b89aa232eff22c40592_421_0.png)

图16.9. 相对于第一天价格的EUR/AUD、EUR/CNY、EUR/GBP和EUR/PLN汇率。

使用从欧洲中央银行下载的*数据*<sup>10</sup>。添加几条移动平均线。对于每一年，找出最低和最高汇率。

### 16.3.6 K线图（*）

考虑2021年的BTC/USD数据：

```python
btcusd = np.genfromtxt("https://raw.githubusercontent.com/gagolews/" +
    "teaching-data/master/marek/btcusd_ohlcv_2021.csv",
    delimiter=",")
btcusd[:6, :4]  # preview (we skip the Volume column for readability)
## array([[28994.01 , 29600.627, 28803.586, 29374.152],
##        [29376.455, 33155.117, 29091.182, 32127.268],
##        [32129.408, 34608.559, 32052.316, 32782.023],
##        [32810.949, 33440.219, 28722.756, 31971.914],
##        [31977.041, 34437.59 , 30221.188, 33992.43 ],
##        [34013.613, 36879.699, 33514.035, 36824.363]])
```

这给出了连续365天的开盘价、最高价、最低价和收盘价（OHLC），这是总结每日汇率的常用方式。

*mplfinance*<sup>11</sup>（*matplotlib-finance*）包定义了一些与金融数据绘图相关的函数。让我们简要描述一下著名的K线图。

<sup>10</sup> https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html
<sup>11</sup> https://github.com/matplotlib/mplfinance

```python
import mplfinance as mpf
dates = np.arange("2021-01-01", "2022-01-01", dtype="datetime64[D]")
mpf.plot(
    pd.DataFrame(
        btcusd,
        columns=["Open", "High", "Low", "Close", "Volume"]
    ).set_index(dates).iloc[:31, :],
    type="candle",
    returnfig=True
)
plt.show()
```

![](img/b42e1a7cd7379b89aa232eff22c40592_422_0.png)

图16.10. 2021年1月BTC/USD汇率的K线图。

图16.10描绘了2021年1月的数据。需要强调的是，它*不是*箱线图。K线实体表示市场开盘价和收盘价之间的差值。影线（上下影线）给出了价格范围（最高到最低）。白色K线代表看涨日——收盘价高于开盘价（上涨趋势）。黑色K线代表看跌（下跌）。

**练习16.17** 绘制全年的BTC/USD汇率，并添加10日移动平均线。

**练习16.18** （*）手动绘制K线图，不使用*mplfinance*包。提示：*matplotlib.pyplot.fill*可能会有帮助。

**练习16.19** （*）使用`matplotlib.pyplot.fill_between`添加一个半透明的多边形，填充所有交易日最低价和最高价之间的区域。

## 16.4 延伸阅读

数据科学经典地处理那些可以或能够以表格形式表示的信息，其中特定的观测值（可以是多维的）通常是相互独立的，但在某种程度上彼此相似。我们经常将它们视为来自不同更大总体的样本，我们希望在某个概括层面上描述或比较这些总体（想想：接受两种治疗方案的患者的健康数据，我们希望评估这些方案）。

从这个角度来看，时间序列已经相当独特：在时间域上观察到某种依赖性。例如，我们今天观察到的股票价格受到昨天发生情况的影响。底层可能还存在一些季节性模式或趋势。关于预测的全面介绍，请参见[53, 72]。此外，对于这类数据，采用统计建模技术（*随机过程*）可能非常有意义；例如，参见[87]。

*信号*，如音频、图像和视频，则不同，因为*结构化随机性*在那里并不占主导地位（除非是我们想要过滤掉的噪声）。相反，更有趣的是发生在频率域（想想：听音乐时感知音高）或空间域（在照片中看到绿草和天空）的模式。

因此，信号处理需要一套不同的工具，例如傅里叶分析和有限脉冲响应（离散卷积）滤波器。这门课程显然不可能涵盖所有内容（也因为它需要一些更高级的微积分技能，而我们目前并未假定读者具备）；但例如，参见[84, 86]。

然而，请记住，这些并非完全独立的领域。例如，我们可以提取音频信号的各种特征（例如，大型歌曲数据库中每首录音的整体响度、音色和可舞性），然后将它们视为表格数据，使用本课程中描述的技术进行分析。此外，机器学习（例如，卷积神经网络）算法也可用于图像目标检测或光学字符识别等任务；例如，参见[43]。

## 16.5 练习

**练习16.20** 假设我们有一个包含 *n* 个观测值的时间序列。什么是1-移动平均和 *n*-移动平均？哪一个更平滑，是 (0.01*n*)-移动平均还是 (0.1*n*)-移动平均？

## 练习 16.21
*什么是 UNIX 时间戳？*

## 练习 16.22
*当我们已知一个序列的 `numpy.diff` 变换版本时，如何重建原始序列？*

## 练习 16.23
(*) *请用自己的话描述蜡烛图的关键要素。*

# 更新日志

**重要** 欢迎报告任何错误/拼写错误/修复<sup>12</sup>。本书的最新版本可在 https://datawranglingpy.gagolewski.com/ 找到。

以下是最重要的变更列表。

- **开发中 (v1.0.3.9xxx):**
    - 新的 HTML 主题（包含亮色和暗色模式）。
    - 在可以轻松用 1-3 次对底层 `matplotlib` 的调用替代 `seaborn` 的地方，不再使用 `seaborn`，尤其是在 `numpy` 章节中。这样，我们可以学习如何从零开始创建一些流行的图表。特别是，我们现在使用自己的函数来显示热力图和配对图。
    - 更积极地使用 `numpy.genfromtxt`。
    - 增加了更多使用 f-string 进行结果美化打印的示例。
    - 错误修复和大量其他小扩展。
    - (...) 待办 (...) 进行中 (...) 即将推出 (...)
- **2023-02-06 (v1.0.3):**
    - 数字引用格式；更新了参考文献。
    - 以轻微降低某些图表质量为代价，减小了屏幕优化 PDF 的文件大小。
    - 打印优化的 PDF 现在对图表的部分内容进行选择性光栅化，而不是对包含它们的整个页面进行光栅化。这应该会提高本书打印版本的质量。
    - 错误修复。
    - 小扩展，包括：`pandas.Series.dt.strftime`，更多关于如何避免数据框索引陷阱的细节等。
- **2022-08-24 (v1.0.2):**
    - 第一个印刷版（平装本）可从 Amazon<sup>13</sup> 订购。
    - 修复了页边距和页眉大小。
    - 小的排版和其他修复。
- **2022-08-12 (v1.0.1):**
    - 封面。
    - 分配了 ISBN 978-0-6455719-1-2。
- **2022-07-16 (v1.0.0):**
    - 前言完成。
    - 处理并列观测值。
    - 图表在黑白打印时看起来更好。
    - 异常处理。
    - 文件连接。
    - 其他小扩展和材料重新排序：更多聚合函数、`pandas.unique`、`pandas.factorize`、表示二元分类变量的概率向量等。
    - 最终校对和文字编辑。
- **2022-06-13 (v0.5.1):**
    - 柯尔莫哥洛夫-斯米尔诺夫检验（单样本和双样本）。
    - 皮尔逊卡方检验（单样本、双样本和独立性检验）。
    - 处理舍入误差和测量误差。
    - 添加白噪声（抖动）。
    - Lambda 表达式。
    - 矩阵是可迭代的。
- **2022-05-31 (v0.4.1):**
    - 规则。
    - 矩阵乘法、点积。
    - 欧几里得距离、最近邻搜索和固定半径搜索。
    - 多维数据聚合。
    - 使用 $k$ 近邻的回归。
    - 线性回归模型的最小二乘拟合。
    - 几何变换；正交矩阵。
    - SVD 和降维/PCA。
    - 使用 $k$ 近邻的分类。
    - 使用 $k$ 均值的聚类。
    - 文本处理和正则表达式章节合并。
    - 单维数据聚合和转换章节合并。
    - `pandas.GroupBy` 对象是可迭代的。
    - 半透明直方图。
    - 等高线图。
    - 参数解包和可变参数（`*args`，`**kwargs`）。
- **2022-05-23 (v0.3.1):**
    - 更轻量级的数学符号。
    - 一些与我们所依赖的数学函数（自然对数、余弦等）相关的等式。
    - 一种计算最相关变量对的方法。
    - 关于修改数组元素以及添加新行和列的说明。
    - 时间序列章节中的一个季节性图示例。
    - 添加了 SQL 练习的解决方案；为忽略小的舍入误差，请使用 `pandas.testing.assert_frame_equal` 而不是 `pandas.DataFrame.equals`。
    - 关于文件路径的更多细节。
- **2022-04-12 (v0.2.1):**
    - 许多章节合并或重新定位。
    - 为所有图表添加了标题。
    - 改进了元素（信息框，如 *注意*、*重要*、*练习*、*示例*）的格式。
- **2022-03-27 (v0.1.1):**
    - 首次公开发布：大多数章节已或多或少完成。
    - 使用 `Sphinx` 进行构建。
- **2022-01-05 (v0.0.0):**
    - 项目启动。

<sup>12</sup> https://github.com/gagolews/datawranglingpy
<sup>13</sup> https://www.amazon.com/dp/0645571911

## 参考文献

[1] Abramowitz, M. and Stegun, I.A., editors. (1972). *Handbook of Mathematical Functions with Formulas, Graphs, and Mathematical Tables*. Dover Publications. URL: https://personal.math.ubc.ca/~cbm/aands/intro.htm.
[2] Aggarwal, C.C. (2015). *Data Mining: The Textbook*. Springer.
[3] Arnold, T.B. and Emerson, J.W. (2011). Nonparametric goodness-of-fit tests for discrete null distributions. *The R Journal*, 3(2):34–39. DOI: 10.32614/RJ-2011-016.
[4] Bartoszyński, R. and Niewiadomska-Bugaj, M. (2007). *Probability and Statistical Inference*. Wiley.
[5] Beirlant, J., Goedegebur, Y., Teugels, J., and Segers, J. (2004). *Statistics of Extremes: Theory and Applications*. Wiley. DOI: 10.1002/0470012382.
[6] Benaglia, T., Chauveau, D., Hunter, D.R., and Young, D.S. (2009). Mixtools: An R package for analyzing mixture models. *Journal of Statistical Software*, 32(6):1–29. DOI: 10.18637/jss.v032.i06.
[7] Bezdek, J.C., Ehrlich, R., and Full, W. (1984). FCM: The fuzzy c-means clustering algorithm. *Computer and Geosciences*, 10(2–3):191–203. DOI: 10.1016/0098-3004(84)90020-7.
[8] Billingsley, P. (1995). *Probability and Measure*. John Wiley & Sons.
[9] Bishop, C. (2006). *Pattern Recognition and Machine Learning*. Springer-Verlag. URL: https://www.microsoft.com/en-us/research/people/cmbishop.
[10] Blum, A., Hopcroft, J., and Kannan, R. (2020). *Foundations of Data Science*. Cambridge University Press. URL: https://www.cs.cornell.edu/jeh/book.pdf.
[11] Box, G.E.P. and Cox, D.R. (1964). An analysis of transformations. *Journal of the Royal Statistical Society. Series B (Methodological)*, 26(2):211–252.
[12] Bullen, P.S. (2003). *Handbook of Means and Their Inequalities*. Springer Science+Business Media.
[13] Campello, R.J.G.B., Moulavi, D., Zimek, A., and Sander, J. (2015). Hierarchical density estimates for data clustering, visualization, and outlier detection. *ACM Transactions on Knowledge Discovery from Data*, 10(1):5:1–5:51. DOI: 10.1145/2733381.
[14] Chambers, J.M. and Hastie, T. (1991). *Statistical Models in S*. Wadsworth & Brooks/Cole.
[15] Clauset, A., Shalizi, C.R., and Newman, M.E.J. (2009). Power-law distributions in empirical data. *SIAM Review*, 51(4):661–703. DOI: 10.1137/070710111.
[16] Connolly, T. and Begg, C. (2015). *Database Systems: A Practical Approach to Design, Implementation, and Management*. Pearson.
[17] Conover, W.J. (1972). A Kolmogorov goodness-of-fit test for discontinuous distributions. *Journal of the American Statistical Association*, 67(339):591–596. DOI: 10.1080/01621459.1972.10481254.
[18] Cramér, H. (1946). *Mathematical Methods of Statistics*. Princeton University Press. URL: https://archive.org/details/in.ernet.dli.2015.223699.
[19] Dasu, T. and Johnson, T. (2003). *Exploratory Data Mining and Data Cleaning*. John Wiley & Sons.
[20] Date, C.J. (2003). *An Introduction to Database Systems*. Pearson.
[21] Deisenroth, M.P., Faisal, A.A., and Ong, C.S. (2020). *Mathematics for Machine Learning*. Cambridge University Press. URL: https://mml-book.github.io/.
[22] Dekking, F.M., Kraaikamp, C., Lopuhaä, H.P., and Meester, L.E. (2005). *A Modern Introduction to Probability and Statistics: Understanding Why and How*. Springer.
[23] Devroye, L., Györfi, L., and Lugosi, G. (1996). *A Probabilistic Theory of Pattern Recognition*. Springer. DOI: 10.1007/978-1-4612-0711-5.
[24] Deza, M.M. and Deza, E. (2014). *Encyclopedia of Distances*. Springer.
[25] Efron, B. and Hastie, T. (2016). *Computer Age Statistical Inference: Algorithms, Evidence, and Data Science*. Cambridge University Press.
[26] Ester, M., Kriegel, H.P., Sander, J., and Xu, X. (1996). A density-based algorithm for discovering clusters in large spatial databases with noise. In: *Proc. KDD'96*, pp. 226–231.
[27] Feller, W. (1950). *An Introduction to Probability Theory and Its Applications: Volume I*. Wiley.
[28] Forbes, C., Evans, M., Hastings, N., and Peacock, B. (2010). *Statistical Distributions*. Wiley.
[29] Freedman, D. and Diaconis, P. (1981). On the histogram as a density estimator: L2 theory. *Zeitschrift für Wahrscheinlichkeitstheorie und Verwandte Gebiete*, 57:453–476.
[30] Friedl, J.E.F. (2006). *Mastering Regular Expressions*. O'Reilly.
[31] Gagolewski, M. (2015). *Data Fusion: Theory, Methods, and Applications*. Institute of Computer Science, Polish Academy of Sciences. DOI: 10.5281/zenodo.6960306.
[32] Gagolewski, M. (2015). Spread measures and their relation to aggregation functions. *European Journal of Operational Research*, 241(2):469–477. DOI: 10.1016/j.ejor.2014.08.034.

## 参考文献

[33] Gagolewski, M. (2021). genieclust：快速且稳健的层次聚类。*SoftwareX*, 15:100722. URL: https://genieclust.gagolewski.com/, DOI: 10.1016/j.softx.2021.100722.

[34] Gagolewski, M. (2022). stringi：R中快速且可移植的字符串处理。*Journal of Statistical Software*, 103(2):1–59. URL: https://stringi.gagolewski.com/, DOI: 10.18637/jss.v103.i02.

[35] **deepr中缺少出版商信息**

[36] Gagolewski, M., Bartoszuk, M., and Cena, A. (2016). *Przetwarzanie i analiza danych w języku Python (Python中的数据处理与分析)*. PWN. 波兰语。

[37] Gagolewski, M., Bartoszuk, M., and Cena, A. (2021). 聚类有效性度量是否（不）有效？*Information Sciences*, 581:620–636. DOI: 10.1016/j.ins.2021.10.004.

[38] Gentle, J.E. (2003). *随机数生成与蒙特卡洛方法*. Springer.

[39] Gentle, J.E. (2009). *计算统计学*. Springer-Verlag.

[40] Gentle, J.E. (2017). *矩阵代数：理论、计算及其在统计学中的应用*. Springer.

[41] Gentle, J.E. (2020). *统计理论*. 书籍草稿. URL: https://mason.gmu.edu/~jgentle/books/MathStat.pdf.

[42] Goldberg, D. (1991). 每个计算机科学家都应该知道的浮点运算知识。*ACM Computing Surveys*, 21(1):5–48. URL: https://perso.ens-lyon.fr/jean-michel.muller/goldberg.pdf.

[43] Goodfellow, I., Bengio, Y., and Courville, A. (2016). *深度学习*. MIT Press. URL: https://www.deeplearningbook.org/.

[44] Grabisch, M., Marichal, J.-L., Mesiar, R., and Pap, E. (2009). *聚合函数*. Cambridge University Press.

[45] Gumbel, E.J. (1939). 假设的概率。*Comptes Rendus de l'Académie des Sciences Paris*, 209:645–647.

[46] Harris, C.R. 等人. (2020). 使用NumPy进行数组编程。*Nature*, 585(7825):357–362. DOI: 10.1038/s41586-020-2649-2.

[47] Hart, E.M. 等人. (2016). 数字数据存储的十条简单规则。*PLOS Computational Biology*, 12(10):1–12. DOI: 10.1371/journal.pcbi.1005097.

[48] Hastie, T., Tibshirani, R., and Friedman, J. (2017). *统计学习要素*. Springer-Verlag. URL: https://hastie.su.domains/ElemStatLearn.

[49] Higham, N.J. (2002). *数值算法的精度与稳定性*. SIAM. DOI: 10.1137/1.9780898718027.

[50] Hopcroft, J.E. and Ullman, J.D. (1979). *自动机理论、语言与计算导论*. Addison-Wesley.

[51] Huber, P.J. and Ronchetti, E.M. (2009). *稳健统计学*. Wiley.

[52] Hunter, J.D. (2007). Matplotlib：一个二维图形环境。*Computing in Science & Engineering*, 9(3):90–95.

[53] Hyndman, R.J. and Athanasopoulos, G. (2021). *预测：原理与实践*. OTexts. URL: https://otexts.com/fpp3.

[54] Hyndman, R.J. and Fan, Y. (1996). 统计软件包中的样本分位数。*American Statistician*, 50(4):361–365. DOI: 10.2307/2684934.

[55] Kleene, S.C. (1951). 神经网络和有限自动机中的事件表示。技术报告 RM-704, The RAND Corporation, Santa Monica, CA. URL: https://www.rand.org/content/dam/rand/pubs/research_memoranda/2008/RM704.pdf.

[56] Knuth, D.E. (1992). *文学化编程*. CSLI.

[57] Knuth, D.E. (1997). *计算机程序设计艺术 II：半数值算法*. Addison-Wesley.

[58] Kuchling, A.M. (2023). *正则表达式指南*. URL: https://docs.python.org/3/howto/regex.html.

[59] Lee, J. (2011). *组合优化入门*. Cambridge University Press.

[60] Ling, R.F. (1973). 聚类分析的概率理论。*Journal of the American Statistical Association*, 68(341):159–164. DOI: 10.1080/01621459.1973.10481356.

[61] Little, R.J.A. and Rubin, D.B. (2002). *缺失数据的统计分析*. John Wiley & Sons.

[62] Lloyd, S.P. (1957 (1982)). PCM中的最小二乘量化。*IEEE Transactions on Information Theory*, 28:128–137. 最初为1957年贝尔电话实验室研究报告；1982年重印。DOI: 10.1109/TIT.1982.1056489.

[63] Matloff, N.S. (2011). *R编程艺术：统计软件设计之旅*. No Starch Press.

[64] McKinney, W. (2022). *Python数据分析*. O'Reilly. URL: https://wesmckinney.com/book.

[65] Modarres, M., Kaminskiy, M.P., and Krivtsov, V. (2016). *可靠性工程与风险分析：实用指南*. CRC Press.

[66] Monahan, J.F. (2011). *统计数值方法*. Cambridge University Press.

[67] Müllner, D. (2011). 现代层次聚类、凝聚聚类算法。arXiv:1109.2378 [stat.ML]. URL: https://arxiv.org/abs/1109.2378v1.

[68] Nelsen, R.B. (1999). *Copula导论*. Springer-Verlag.

[69] Newman, M.E.J. (2005). 幂律、帕累托分布和齐普夫定律。*Contemporary Physics*, pages 323–351. DOI: 10.1080/00107510500052444.

[70] Oetiker, T. 等人. (2021). *LaTeX 2e简明教程*. URL: https://tobi.oetiker.ch/lshort/lshort.pdf.

[71] Olver, F.W.J. 等人. (2023). *NIST数学函数数字图书馆*. URL: https://dlmf.nist.gov/.

[72] Ord, J.K., Fildes, R., and Kourentzes, N. (2017). *商业预测原理*. Wessex Press.

[73] Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., Blondel, M., Prettenhofer, P., Weiss, R., Dubourg, V., Vanderplas, J., Passos, A., Cournapeau, D., Brucher, M., Perrot, M., and Duchesnay, E. (2011). Scikit-learn：Python中的机器学习。*Journal of Machine Learning Research*, 12:2825–2830.

[74] Poore, G.M. (2019). Codebraid：在pandoc Markdown中使用实时代码。收录于：*第18届Python科学会议论文集*, pp. 54–61. URL: https://conference.scipy.org/proceedings/scipy2019/pdfs/geoffrey_poore.pdf.

[75] Press, W.H., Teukolsky, S.A., Vetterling, W.T., and Flannery, B.P. (2007). *数值算法大全：科学计算的艺术*. Cambridge University Press.

[76] Pérez-Fernández, R., Baets, B. De, and Gagolewski, M. (2019). 多维数据聚合的单调性性质分类。*Information Fusion*, 52:322–334. DOI: 10.1016/j.inffus.2019.05.006.

[77] Rabin, M. and Scott, D. (1959). 有限自动机及其判定问题。*IBM Journal of Research and Development*, 3:114–125.

[78] Ritchie, D.M. and Thompson, K.L. (1970). QED文本编辑器。技术报告 70107-002, Bell Telephone Laboratories, Inc. URL: https://wayback.archive-it.org/all/20150203071645/http://cm.bell-labs.com/cm/cs/who/dmr/qedman.pdf.

[79] Robert, C.P. and Casella, G. (2004). *蒙特卡洛统计方法*. Springer-Verlag.

[80] Ross, S.M. (2020). *工程师与科学家概率统计导论*. Academic Press.

[81] Rousseeuw, P.J., Ruts, I., and Tukey, J.W. (1999). 袋状图：一种双变量箱线图。*The American Statistician*, 53(4):382–387. DOI: 10.2307/2686061.

[82] Rubin, D.B. (1976). 推断与缺失数据。*Biometrika*, 63(3):581–590.

[83] Sandve, G.K., Nekrutenko, A., Taylor, J., and Hovig, E. (2013). 可重复计算研究的十条简单规则。*PLOS Computational Biology*, 9(10):1–4. DOI: 10.1371/journal.pcbi.1003285.

[84] Smith, S.W. (2002). *科学家与工程师的数字信号处理指南*. Newnes. URL: https://www.dspguide.com/.

[85] Spicer, A. (2018). *商业废话*. Routledge.

[86] Steiglitz, K. (1996). *数字信号处理入门：应用于数字音频与计算机音乐*. Pearson.

[87] Tijms, H.C. (2003). *随机模型入门*. Wiley.

[88] Tufte, E.R. (2001). *定量信息的视觉展示*. Graphics Press.

[89] Tukey, J.W. (1962). 数据分析的未来。*Annals of Mathematical Statistics*, 33(1):1–67. URL: https://projecteuclid.org/journalArticle/Download?urlId=10.1214%2Faoms%2F1177704711, DOI: 10.1214/aoms/1177704711.

[90] Tukey, J.W. (1977). *探索性数据分析*. Addison-Wesley.

[91] van Buuren, S. (2018). *缺失数据的灵活插补*. CRC Press. URL: https://stefvanbuuren.name/fimd.

[92] van der Loo, M. and de Jonge, E. (2018). *统计数据清洗及其在R中的应用*. John Wiley & Sons.

[93] Venables, W.N., Smith, D.M., and R Core Team. (2023). *R导论*. URL: https://cran.r-project.org/doc/manuals/r-release/R-intro.pdf.

[94] Virtanen, P. 等人. (2020). SciPy 1.0：Python科学计算基础算法。*Nature Methods*, 17:261–272. DOI: 10.1038/s41592-019-0686-2.

[95] Wainer, H. (1997). *视觉启示录：从拿破仑·波拿巴到罗斯·佩罗的命运与欺骗的图形故事*. Copernicus.

[96] Waskom, M.L. (2021). seaborn：统计数据可视化。*Journal of Open Source Software*, 6(60):3021. DOI: 10.21105/joss.03021.

[97] Wickham, H. (2011). 数据分析的拆分-应用-合并策略。*Journal of Statistical Software*, 40(1):1–29. DOI: 10.18637/jss.v040.i01.

[98] Wickham, H. (2014). 整洁数据。*Journal of Statistical Software*, 59(10):1–23. DOI: 10.18637/jss.v059.i10.

[99] Wickham, H., Çetinkaya-Rundel, M., and Grolemund, G. (2023). *R数据科学*. O'Reilly. URL: https://r4ds.hadley.nz/.

[100] Wierzchoń, S.T. and Kłopotek, M.A. (2018). *聚类分析现代算法*. Springer. DOI: 10.1007/978-3-319-69308-8.

[101] Wilson, G. 等人. (2014). 科学计算的最佳实践。*PLOS Biology*, 12(1):1–7. DOI: 10.1371/journal.pbio.1001745.

[102] Wilson, G. 等人. (2017). 科学计算中的足够好的实践。*PLOS Computational Biology*, 13(6):1–20. DOI: 10.1371/journal.pcbi.1005510.

[103] Xie, Y. (2015). *使用R和knitr制作动态文档*. Chapman and Hall/CRC.