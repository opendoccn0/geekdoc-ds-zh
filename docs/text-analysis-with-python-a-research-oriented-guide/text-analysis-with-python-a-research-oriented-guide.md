

# Python 文本分析：研究导向指南


## 前言

本书聚焦于使用Python代码进行文本挖掘领域的最新研究。本书的主要目标是将各种机器学习和深度学习技术应用于文本数据。书中还详细讨论了自然语言处理和模糊规则生成，并对Python基础、数据处理与塑形进行了介绍。本书使用了多种数据集，以展示在不同研究领域中各种文本挖掘技术的应用。本书适合希望从事文本挖掘相关工作的读者。在书中，作者通过逐步实现不同的算法，以简单易懂的方式向读者呈现了本书的内容。本书将从零开始教授文本挖掘概念，共分为八章。

第1章涵盖了自然语言处理的基础和预备知识。本章介绍了文本挖掘工作流程、信息检索和提取的基本概念。

第2章简要介绍了Python编程语言。本章重点介绍了核心Python语言以及使用Anaconda和Google Colab等不同IDE进行自然语言处理的重要库。

第3章讨论了数据分析，重点介绍了使用Python语言进行文本挖掘的数据加载和预处理概念，学习导入一些预定义的Python库以及使用Python各种模块进行可视化技术。

第4章讨论了文本挖掘的基础知识，并使用NLP开源库编写Python程序。本章还通过详细示例讨论了不同的文本挖掘技术，如预处理、特征选择、特征提取和文本摘要。

第5章详细介绍了文本分类和文本预测技术。在本章中，我们提供了真实的电影评论数据集，并详细讨论了四种分类器：朴素贝叶斯、随机森林、k-近邻和支持向量机。

第6章详细介绍了如何使用无监督机器学习技术在Python中进行文本聚类。为了解释这一点，我们采用了UCI机器学习库中著名的IRIS数据集，并使用Python脚本进行了良好的展示。

第7章讨论了模糊逻辑、不同的隶属函数、它们的应用、挑战，以及如何使用模糊隶属函数和模糊规则实现不同的文本挖掘概念，如预处理、特征提取、聚类、关联规则和分类。

第8章详细介绍了使用Python进行文本挖掘的深度学习。本章清晰地介绍和解释了深度学习的基础知识、不同的激活函数、它们的应用、挑战以及如何使用深度学习编写Python程序。

## 出版同意

不适用。

## 利益冲突

作者声明无任何财务或其他利益冲突。

## 致谢

未声明。

**Mamta Mittal**
德里技能与创业大学，
新德里，印度

**Gopi Battineni**
卡梅里诺大学，
卡梅里诺，
意大利

**Ms Bhimavarapu Usharani**
计算机科学与工程系，
科内鲁·拉克什马亚教育基金会，
瓦德斯瓦拉姆，
安得拉邦，印度

&

**Lalit Mohan Goyal**
计算机工程系，
J.C. Bose科学技术大学，
YMCA法里达巴德（哈里亚纳邦），印度

## 第一章

## 引言

**摘要：** 本章清晰地阐述了文本数据的基本概念，包括自然语言的定义及其涉及的技术。此外，还解释了文本挖掘的框架及其工作流程。

**关键词：** 数据挖掘，语言学，自然语言处理，情感分析，文本数据。

### 1.1. 引言

网络和个人计算机上可访问的文本信息正在快速增长，但处理这些文本数据并非易事。为了应对这一任务，引入了智能算法，以便从数据档案中恢复重要数据[1]。这种数据恢复被称为文本挖掘。文本挖掘并非新概念，它是数据挖掘的一个高级概念，数据挖掘的所有算法都可以应用于文本数据[2]。实际数据挖掘与文本挖掘理念之间的区别在于，数据挖掘仅适用于结构化数据，而文本挖掘既可应用于单结构数据，也可应用于半结构化数据。如今，文本挖掘取决于我们是寻找文本的上下文还是文本的内容。

正如我们所说，文本挖掘主要作用于非结构化数据，但实际上，为了使其成为可能，数据必须转换为半结构化或结构化的方式，以便基于数据挖掘的机器学习算法（ML）能够轻松应用[3]。这种数据转换是通过数据预处理技术完成的。文本数据的预处理是至关重要的一步，因为为挖掘准备的文本数据就绪。如果不这样做，可能会发生数据冲突，并且可能无法获得全面的调查结果。因此，在数据预处理期间，所有强调词和无关词都会被移除。单词可以分组，并可以从其词根派生。所有缺失的特征可以用平均值替换。文本大小写可以用唯一值替换。根据应用程序的需要，我们可以应用各种高级处理[4]。数据预处理后，数据需要转换为向量空间模型，不同的算法在该向量空间模型上运行。

如果用户需要文本内容方面的支持，可以应用聚类操作、导航和可视化来收集相似的模式。发现关联、识别关系和总结文本需要内容分析，包括数据恢复、数据提取和自然语言处理（NLP）[5]。在本章中，我们将探讨NLP的概念及其原理。此外，我们将了解什么是文本数据及其语法、文本预处理步骤以及文本在现实世界中的应用。

### 1.2. 自然语言

自然语言是我们彼此交谈的方式。口头和书面交流都是自然语言。我们的日常生活大部分都充满了文本数据，我们可以想象我们经常遇到以菜单、电子邮件、短信、标志、网页等形式出现的文本数据[6]。作为一个物种，我们彼此交谈可能多于书写。学习说话可能比学习写作更容易。我们主要通过语音和文本进行交流。由于这类数据的重要性，我们应该拥有使用和理解自然语言的技术，就像我们处理其他类型的信息一样。

自然语言的问题在于它是混乱的，并且规则很少。大多数时候，我们仍然可以通过看着彼此来理解对方。然而，人类语言是相当可疑的。它们也在不断变化和发展。人类在产生和理解语言方面非常出色，能够以细微的方式表达、解释和理解他人的含义。尽管我们在一种语言方面拥有非凡的能力，但我们也很不擅长理解和描述支配言语的规则。

目前仍然无法在文本数据上使用自然语言进行操作。半个世纪的研究都致力于此，这很难理解。从年轻人的角度来看，他们花多年时间学习一门语言，这对语言学的高年级学生来说很难，对使用假设实验来证明重要现象的研究人员来说很难，对构建处理自然语言输出的框架的架构师来说也很难。因此，图灵在他著名的测试中，让用普通语言进行的对话脱颖而出[7]。

#### 1.2.1. 从语言学到自然语言处理（NLP）

语言是科学研究的对象，包括标点、语义和语音学。传统的语音学涉及制定和评估语言规则[8]。然而，总的来说，与理解自然语言相关的困难与清晰的数学形式主义相悖。

语言学家一词可以指任何研究语言的人。然而，自称的语言专家可能更专注于实地考察。科学包括数学，处理自然语言的数学家可能会将他们的工作称为数学语义学，专注于可以应用于自然语言的离散数学公式和假设。

另一方面，计算语言学利用计算机知识来研究语言学。使用计算工具和思维已经超越了大多数领域。语言学可能是当前的计算语言专家。计算语义学的研究是计算机在自然语言生成和理解中的应用。在语法测试中使用计算语言学是理论语言学的一个自然目标。

通过编写和运行软件，可以挖掘大型文本数据集，并发现新的和不同的东西。由于其改进的结果、鲁棒性和速度，统计技术和事实机器学习在20世纪90年代基本上取代了传统的基于层次结构原理的语言处理方法。目前，自然语言研究领域主要由统计方法主导。

如今，处理自然语言的数据驱动方法已经变得如此流行，以至于它们应该被视为计算语言学的标准方法。毫无疑问，电子数据的广泛可用性和可访问性促进了这一发展；另一个因素可能是主要基于现有手动规则的方法的脆弱性。

不仅可以使用基本的统计方法来处理自然语言，还可以使用应用机器学习中使用的推导技术。理解自然语言涉及形态学、语法、语义、语用学和世界知识的许多方面。开发成功语言框架的基本知识要求之一是收集和编码所有这些数据的能力。

#### 1.2.2. 自然语言处理（NLP）

与文本和语音一样，NLP是软件对自然语言的自动控制。在过去的50年里，随着计算机的发展，NLP的研究已经超越了语义学领域。本节将讨论自然语言处理背后的理念及其如此重要的原因。

阅读本章后，读者可以回答以下问题：

- 什么是NLP，它与其他数据类型有何不同？
- 什么使得处理自然语言具有挑战性。
- NLP领域从何而来，以及当前专业人士如何定义它。

为了反映统计方法或基于工程师的策略所采取的经验方法，计算语言学通常被称为NLP技术。由于该领域的统计主导地位，它通常被称为统计NLP，也许是为了将其与计算语言学技术区分开来。

计算语义学既有逻辑的一面，也有设计的一面。计算语义学的设计方面，通常被称为NLP知识，专注于为语言构建计算工具，如机器翻译、摘要、问答等。NLP与其他工程学科一样，涵盖了广泛的科学学科。尽管NLP的统计方法在某些领域取得了巨大成功，但传统的自上而下的方法仍有空间和巨大益处。

总的来说，统计NLP在分析表达式或文本时遇到的选项上关联概率，将最可能的结果确定为正确的。作为处理文本信息的ML专业人员，我们关注来自NLP的工具和策略。从语言学到NLP是上一节的主题。现在，我们需要确定研究人员和专业人士如何定义这个问题。这可能是由该领域顶尖科学家撰写的更通用的教科书之一，他们称之为语言科学，允许讨论传统的语义学和现代的统计技术。

语言科学旨在描述和阐明围绕我们的许多语言感知，例如在对话、文学、音乐和其他媒体中的那些。它与人们如何习得、创造和理解语言的心理维度有关，认识到语言表达与上下文之间的联系，并理解语言传递的语义结构。

统计分析用于推导自然语言处理中的推论。统计NLP期望对自然语言做出可测量的推断。每天，统计推断涉及获取一些数据（根据

## 1.3. 文本分析

我们首先需要认识到，文本分析和文本挖掘是两回事。然后，这些术语再次被用来解释通过统计模式学习获取信息的类似模式[9]。

文本调查的结果是主观的，而文本分析的结果是量化的。当机器执行消息检查时，它会在内容中查找关键信息。然而，如果它执行文本分析，它会在大量文本中查找示例，生成图表、报告、表格等。例如，一位客户关怀主管想要了解工单的紧急程度。这样的模型会利用文本分析来绘制图表，描述每个工单的目标紧急程度。尽管如此，主管必须了解工单的正面和负面结果吗？

当一位客户关怀主管检查每个工单的内容以及由此产生的交流时，他们可以看到每位客服人员是如何处理这些工单的。通过文本挖掘，很难解释人类语言的不确定性，但文本调查也涉及从数值结果中分离示例和模式。

### 1.3.1. 优势

当我们让机器负责分析和整合信息时，其带来的好处和见解是巨大的。以下将进一步讨论。

- **可扩展性：** 像文本挖掘这样的工具允许组织在几秒钟内处理海量信息，例如消息、聊天记录、支持工单、社交媒体、报告等，而不是几天，从而将更多资源投入到我们的核心业务需求中。
- **实时文本分析：** 如今，公司被数据淹没，客户评论遍布网络，但跟踪所有这些信息不应该很困难。这是一个识别新出现问题的绝佳方法，无论它们何时出现，全天候、逐渐地。组织可以迅速响应推文、帖子、评论和工单，使用一个模型来识别表明紧急性和消极性的观点和表述。
- **基于机器学习的文本分析提供一致的标准：** 人会犯错。此外，任务越长、越重复，他们犯的错误就越多。通过根据客户需求和标准准备文本分析模型，算法可以比人类更精确地研究、理解和分离信息。

### 1.3.2. 方法与技术

在进行文本分析之前，我们需要了解文本分析中的一些概念。它们是：

a. 文本分类
b. 词频
c. 词义消歧
d. 文本提取
e. 一致性
f. 搭配
g. 聚类

#### a) 文本分类

非结构化内容可以使用预定义的标记或类别进行分类。考虑到它具有灵活性，可以收集、组织和请求任何类型的文本以发送消息和解决问题，它可能是最典型的语言规划方法之一。

文本分类首先确定该类型文本属于哪些主题。文档可以按其主题或不同的标签（例如作者、文档类型、出版年份等）进行分类。例如，用于识别网络增长药物中问题（恶性）癌症治疗的信息准备模型。自然语言处理是一种基于机器学习的方法，用于分离和理解文本，就像人类可以做到的那样。具体来说，我们将研究情感分析、语言检测、意图检测和主题建模。

### 1.3.3. 情感分析 (SA)

在网络上，客户和用户会立即在客户评论中留下他们对公司及其产品的感受。为了对客户反馈进行自动化分析，情感分析 (SA) 使用强大的机器学习技术将客户评价分类为正面或负面、中立或非中立。SA 还展示了对作者情感、情绪和讽刺的深入理解。

使用 SA，组织可以管理紧急请求或标记投诉——甚至可以使用社交媒体平台来扭转公关危机。一个概念分类器可以评估品牌的声誉，进行统计分析，并帮助利用客户反馈改进产品。

### 1.3.4. 主题建模

主题分析或主题建模，即按主题或学科自动收集文本，也是文本分类的一个例子。让我们看一个例子。

> “苹果的设备易于使用且操作简单”

因此，我们应用基于主题的文本分类，例如质量、流程、价格、易用性和客户服务。

### 1.3.5. 意图识别

同样，文本分类器可用于确定内容的意图或思考过程。客户输入通常会根据意图或分类进行分析。这条评论是打算表达不满吗？还是客户在写信购买它？机器学习能够阅读和理解聊天机器人对话或消息，并将其路由到相应的部门或专家。

#### b) 文本提取

在文本调查的背景下，文本提取是一种广泛使用的技术，用于分离随机文本中普遍存在的信息关系。我们可以提取诸如成本、产品规格、公司名称、关键词和产品评论等项目。通过用这些信息填写会计页面或提取数据，我们可以同时获得见解并分离数据。

### 1.3.6. 关键词提取

关键词是文本中使用最频繁和最丰富的术语，是总结内容的单词和短语。可以使用名为 'keyword_extraction' 的函数来提取和生成词云。

### 1.3.7. 实体识别

测试推文的命名实体识别：识别和分类文本中预定义类别中的元素，例如人名、公司、地区、时间、质量、数量等。

#### c) 词频

在文本分析中，词频是一种计算文本中高频词的方法。它通过 TF-IDF（词频-逆文档频率）进行数学计算。

使用这个框架，我们可以调查在帮助访问期间最常使用的客户对话术语。在大量负面支持工单中，“movement”一词可能表明用户对公司的交付管理不满意。

#### d) 搭配

通常，这研究一起出现的单词。就酒店预订网站上的客户评论而言，“air”和“conditioning”等词经常以单数形式出现。二元组（两个相邻的单词，例如“客户支持”或“空调”）和三元组（三个相邻的单词，例如“外出办公”或“继续”）是最常见的搭配类型。

#### e) 一致性

一个单词或一组单词可能具有特殊的情况或事件与之相关联。一致性显示每个被寻址单词出现的设置和上下文。单个结果可能来自同一文档。

#### f) 词义消歧

词义消歧是自然语言处理中的一个主要挑战，原因是单词通常有多个含义，这是很正常的。以“light”这个词为例。这个词描述的是“颜色”、“重量”还是“电气设备”的重要性？

在模型准备好执行所有考虑的操作后，具备词义消歧功能的智能文本分析可以识别出具有特殊重要性的单词。

## g) 聚类

聚类对象使得它们（在某种意义上）比来自不同组（簇）的对象更具可比性。维护日志包含文本挖掘、分类和聚类等过程。

文本簇可以存储海量非结构化数据。虽然分组方法的准确性低于特征计算，但其执行速度更快，因为模型在准备阶段无需被标记。不使用标记数据进行数据挖掘的机器学习算法也被称为无监督算法。

## 1.3.8. 文本分析功能

机器学习文献的要点对于理解定制文本分析如何运作至关重要。具体来说，Tom Mitchell [10] 提出，一个计算机程序应基于先前经验（E）来整理出执行任务（T）的最佳方式。

最终，如果我们需要文本分析软件执行特定任务，我们就应该展示机器学习算法来检查、理解并确定文本的含义。因此，如何执行是一个问题，而文本模型的标注就是答案。一旦机器开始积累足够多的已标注文本实例，它就能开始分离和连接文本片段，并自主进行预测。

例如，在识别紧急问题时，我们会搜索诸如“请尽快同情地帮助我！”或“情况严重：工人倒下了！”之类的表达。而在处理低需求问题时，我们自然会寻找积极的词语，比如“感谢您的帮助”或“目前运行良好”。

关于文本分析，它已将人工智能（AI）知识探索到了新的维度，这基于其旨在实现的结果。

-   完整文档：从完整报告或部分获取数据：例如，客户调查的总体描述。
-   子句：从句子中的子表述获取数据：*例如*，客户调查中每个评估单元的神秘结尾。
-   单句：从明确的句子获取数据：*例如*，客户评论中每个句子的更精确评估。

一旦我们理解了如何分离给定信息，我们就可以检查它。我们必须逐步分析内容检查的工作原理，并拓宽我们对不同机器学习模型和开放方法的认识。

正如文本挖掘可能改变的那样，文本分析通过提供分类学家可以编辑的建议术语来生成科学分类。文本挖掘的例子包括分类学开发。

## 1.4. 文本摘要

在摘要过程中，内容部分通过减少基本内容同时保留关键信息片段和内容含义，被合并成一个更紧凑的版本。手动创建文本摘要可能既困难又耗时[11]。因此，由于手动内容布局是一项昂贵且耗时的工作，该项目的自动化正变得越来越主流，并由此产生了强大的研究动力。

文本摘要可应用于各种与自然语言处理（NLP）相关的概念，例如文本特征描述、问答、授权作品摘要、新闻概要和特征生成。此外，摘要阶段可以作为临时阶段集成到这些系统中，从而缓解文档的冗长问题[12]。

如今，来自各种来源的海量信息触手可及。为了有用，这大量的文本应该能够综合广泛的数据和信息。在这一领域，由于文档的这种不断扩大的可访问性，定制文本图表在NLP领域获得了全面评估。修改后的内容框架提供了一个简洁明了的摘要，而不影响原始内容记录的含义。

这极其困难，因为当我们总结一段文本时，我们将其作为相关内容来阅读以理解它，然后通过突出其核心事实来总结它。提供定制文本摘要是一项非常紧张且重要的任务，因为超级计算机需要人工验证和语言限制。

已经有许多针对此任务的模型被提出，这些模型需要机器学习计算。其中大多数技术将此建模为一个表征问题，如果你将一个文本句子添加到摘要中，这个问题会得到优化。

作为分析的一部分，我们使用了多种策略，包括潜在语义分析（LSA）、强化学习、序列到序列模型和对抗性措施。

与自动文本摘要相关的有两种明确的方法，即抽取式和生成式。最终，定制摘要有两种不同的程序：抽取式和生成式。

### 1.4.1. 抽取式摘要

抽取式摘要通过一个评分功能来形成平衡的摘要，直接从文本文档中获取句子。该技术通过识别内容中的关键部分，修剪并拼接片段以传达一个更小的版本。

换句话说，它们只是从实际内容中提取句子。在当今大多数摘要工作中，抽取式摘要更受青睐，因为它更简单，并且通常生成需要最少语言评估的语法图表。抽取式摘要也包含输入的基本句子，因为它们可以是单个或多个报告。

抽取式摘要框架的基本工作流程包括：

1.  构建输入文本的中间表示，旨在发现主要句子。通常，它通过为给定矩阵的每个语句计算TF度量来工作。
2.  根据表示对句子进行评分，为每个句子分配一个值，表示其被选入文本摘要的可能性。
3.  根据前k个最重要的句子生成摘要。大多数研究工作应用LSA来区分语义上重要的句子[13, 14]。

最近的出版物应用了深度学习技术。最近的研究也在抽取式摘要中应用了哲学学习。例如，Sukriti V等人将深度学习技术与事实报告相结合，并研究了句子摘要的不同特征[15]。Yong Zhang提出了一种利用卷积神经网络（CNN）构建句子模型的文档摘要框架[16]。根据另一项研究，采用了一个分类器，通过整合预训练词向量的单个神经网络和最大池化层来对句子进行排序[17]。这些研究中的作者使用单文档和多文档摘要评估了模型。与基线相比，实验结果显示了合理的执行结果。

### 1.4.2. 生成式摘要

生成式摘要方法的目标是基于使用先进的NLP程序解码内容，呈现另一个原创的简短内容片段。这可能看起来不像实际记录的一部分，它传递了主要内容中最基本的信息，需要重新措辞句子并连接全文信息以创建摘要。例如，一个由人撰写的原创作品通常如此。合适的生成式摘要涵盖信息的中间信息，并且在语义上可识别。因此，它们不仅限于从主要内容中挑选和更改段落。

生成式技术的发展得益于深度学习的进步。因为它通常被视为一个序列到序列的规划系统，其中源文本被规划到目标摘要，生成式系统利用了序列到序列模型的最新突破。还有一个解码器，其中神经网络分析内容，对其进行编码，然后稍后生成目标文本。

构建理论框架通常是一项繁琐的任务，这比数据驱动的程序（例如句子提取）要困难得多，并且集成了复杂的语言模型。因此，它们距离达到统一生成中的人类水平质量还有很长的路要走，这延迟了通过神经机器翻译和序列到序列建模的进步而由神经网络发起的进展。

Alexander *等人* [18] 使用基于思想的编码器-解码器方法创建了一个用于生成式句子的神经注意力模型（NAMAS）。生成式摘要可能受到重点和语义不重要性问题的限制，导致语言错误并缺乏对源文本主要思想的理解。为了避免这个问题，Junyang Lin *等人* [19] 提议在每个时间步的编码器结果顶部执行一个门控单元，这是一个对所有编码器结果进行卷积的CNN。

此外，深度学习模型使用抽取器专家来挑选或包含显著句子，然后生成器使用编码器-对齐器-解码器模型来修正所有这些被移除的句子。该模型连接了抽取和生成。

## 1.5. 文本挖掘与工作流程

文本挖掘的过程也被称为信息挖掘，它涉及将非结构化内容转换为结构化格式，以便能够感知示例和新经验的相关性。组织可以通过应用朴素贝叶斯（NB）、支持向量机（SVM）和其他深度学习方法来检测其非结构化数据中隐藏的关联。

在挖掘内容之前，重要的是要理解文本是数据集中最常见的信息类型之一。这些信息可以使用信息库进行探索，分为：

- *结构化：* 信息被标准化为包含不同片段和行的页面，简化了其存储，并便于进行检查和机器学习的量化。诸如姓名、地点和电话号码等信息源可以合并到这种有组织的信息中。
- *非结构化：* 这类信息没有预定义的数据计划。它可以组合来自各种来源的内容，例如网络媒体或视频或音频文件等富媒体组织。
- *半结构化：* 它是结构化和非结构化信息的混合体。存在一些关联，但它需要更多的设计以满足社交数据库的要求。半结构化的信息模型包括HTML、JSON和XML。

全球80%的信息以非结构化格式存在，因此文本挖掘是组织内部一项极其重要的实践。我们的NLP和文本挖掘技术，如内容分类、情感分析和文本摘要，使我们能够通过仔细分析和长期经验，将非结构化内容信息组织成结构化形式。因此，它提高了组织效率并带来更高的盈利能力。计算机算法用于将文本文档缩减为包含最重要要点的摘要。在深入研究文本挖掘之前，必须可视化文本挖掘的工作流程。该工作流程如图（1）所示。文本挖掘涉及不同的步骤，包括数据检索、数据提取和文本挖掘。让我们分别讨论这些子任务。

![文本挖掘工作流程。](img/fbe3584684971afd5cb5957e1c909c5e_26_0.png)

图（1）. 文本挖掘工作流程。

### 1.5.1. 数据检索

它根据预定义的查询或语句集合来收集重要信息或报告。数据检索系统使用算法来跟踪用户行为并识别有效信息。这种格式常用于图书馆记录系统和像谷歌这样的知名搜索引擎。在检索数据时，有几个任务需要记住。

- 分词：使用“标记”，我们可以将长结构化文本分解为句子和单词。然后，这些单词被用于文档分类和文本分组，就像它们是单词一样。
- 词干提取：在此过程中，后缀和前缀从单词中分离出来，以确定词根结构和意义。此外，此技术减少了文件记录大小，以便创建信息检索。

### 1.5.2. 数据提取

它在你浏览不同报告时呈现关键信息片段。除了从自由文本中提取结构化信息外，它还将这些属性、特征和相关信息存储在数据库中。

与数据提取相关的任务是：

*特征（属性）选择*：这是一个选择关键特征或度量的过程，这些特征或度量对预测分析模型的输出贡献最大。

*特征提取*：是选择特征子集以处理分类任务精度的过程。这对于降维尤为重要。

*命名实体识别（NER）*：此过程也称为实体识别或实体提取，旨在查找和分类内容中的明确元素，例如名称或区域。例如，NER将“California”识别为地名，将“Mary”识别为女性名字。

### 1.5.3. 数据挖掘

因此，可以从大型数据集中识别出有用的信息片段。该技术评估结构化和非结构化信息以识别新信息，通常用于分析营销和销售中实践的消费者行为。尽管上述策略是信息挖掘的形式，但它们属于文本信息分析的范畴。我们将在接下来的章节中探讨更多关于文本挖掘和Python库的内容。

## 结论

在当今的网络世界中，文本分析和文本挖掘有很多应用。我们可以通过分析社交媒体评论（例如推文）来检查人们对特定事件和热门新闻的反应。使用客户反馈，像亚马逊这样的在线商店可以建立客户关系。与此类似，YouTube分析和理解人们的意见和观点。在本章中，我们简要回顾了文本分析的技术和概念，这些技术在实时数据分析中可以发挥重要作用。

## 参考文献

- [1] Z. Zhang, and X. Li, "Deciphering word-of-mouth in social media: Text-based metrics of consumer reviews", dl.acm.org [http://dx.doi.org/10.1145/2151163.2151168]
- [2] R. Martinec, "A system for image–text relations in new (and old) media", journals.sagepub.com [http://dx.doi.org/10.1177/1470357205055928]
- [3] C. Van Hee, G. Jacobs, C. Emmery, B. Desmet, E. Lefever, B. Verhoeven, G. De Pauw, W. Daelemans, and V. Hoste, "Automatic detection of cyberbullying in social media text", *PLoS One*, vol. 13, no. 10, p. e0203794, 2018. [http://dx.doi.org/10.1371/journal.pone.0203794] [PMID: 30296299]
- [4] X. Hu, and H. Liu, "Text analytics in social media", *Min. Text Data*, vol. 9781461432234, pp. 385-414, 2012. [http://dx.doi.org/10.1007/978-1-4614-3223-4_12]
- [5] G.G. Chowdhury, "Natural language processing", *Annu. Rev. Inform. Sci. Tech.*, vol. 37, no. 1, pp. 51-89, 2003. [http://dx.doi.org/10.1002/aris.1440370103]
- [6] P.M. Nadkarni, L. Ohno-Machado, and W.W. Chapman, "Natural language processing: an introduction", *J. Am. Med. Inform. Assoc.*, vol. 18, no. 5, pp. 544-551, 2011. [http://dx.doi.org/10.1136/amiajnl-2011-000464] [PMID: 21846786]
- [7] "The Growing Importance of Natural Language Processing | WIRED", https://www.wired.com/insights/2014/02/growing-importance-natural-language-processing/
- [8] E.M. Ponti, H. O’Horan, Y. Berzak, I. Vulić, R. Reichart, T. Poibeau, E. Shutova, and A. Korhonen, "Modeling Language Variation and Universals: A Survey on Typological Linguistics for Natural Language Processing", *Comput. Linguist.*, vol. 45, no. 3, pp. 559-601, 2019. [http://dx.doi.org/10.1162/coli_a_00357]
- [9] H. R. Bernard, "Text Analysis: Qualitative and Quantitative Methods Related papers Text Analysis: Qualitative and Quantitative Methods Introduction Raushan Alina Techniques to Identify themes".
- [10] E. Davis, T. Mitchell, I.H. Witten, and E. Frank, "Two machine learning textbooks: An instructor’s perspective", *Artif. Intell.*, vol. 131, no. 1-2, pp. 191-198, 2001. [http://dx.doi.org/10.1016/S0004-3702(01)00124-2]
- [11] M. Gambhir, and V. Gupta, "Recent automatic text summarization techniques: a survey", *Artif. Intell. Rev.*, vol. 47, pp. 1-66, 2016. [http://dx.doi.org/10.1007/s10462-016-9475-9]
- [12] A. Nenkova, and K. McKeown, "A Survey of Text Summarization Techniques", *Min. Text Data*, vol. 9781461432234, pp. 43-76, 2012. [http://dx.doi.org/10.1007/978-1-4614-3223-4_3]
- [13] P.W. Foltz, "ANALYSIS OF SEMANTIC AND CLINICAL DATA Latent semantic analysis for text-based research", *Behav. Res. Methods Instrum. Comput.*, vol. 28, no. 2, pp. 197-202, 1996. [http://dx.doi.org/10.3758/BF03204765]
- [14] E. Ercan, Ç.T. Dülgergil, M. Soyman, M. Dalli, and I. Yildirim, "A field-trial of two restorative materials used with atraumatic restorative treatment in rural Turkey: 24-month results", *J. Appl. Oral Sci.*, vol. 17, no. 4, pp. 307-314, 2009. [http://dx.doi.org/10.1590/S1678-77572009000400008] [PMID: 19668990]
- [15] S. Verma, and V. Nidhi, "Extractive Summarization using Deep Learning", https://arxiv.org/abs/1708.04439v2 Online

## 第2章

## Python简介

**摘要：** 本章简要介绍了Python编程语言、Python核心语言以及用于自然语言处理的重要库，并展示了如何使用Anaconda和Google Colaboratory等不同的集成开发环境。

**关键词：** Anaconda，Google colab，数学运算，Python特性。

## 2.1. 简介

Python是一种高级、面向对象的解释型脚本语言[1]。Python由Guido Van Rossum于1991年开发[2]。它源自多种其他编程语言，如ABC、Modula 3、C、CPP、Smalltalk、Unix以及脚本语言。Python有多个版本，包括CPython、Cython、Jython、PyPy和Rpython[3]。

以下是Python编程的基本属性：

- Python是开源的；它有助于代码的开发。
- Python易于理解，如同简单的英语。
- Python支持函数式、结构化以及面向对象的编程方法。
- Python支持自动垃圾回收。
- Python源代码可以转换为字节码。

Python的优点包括：

- **可移植性：** Python可以在所有平台上运行，如Unix、Windows和Macintosh。
- **可扩展性：** 开发者可以增强模块，巧妙地适应他们的Python解释器。
- **数据库：** Python为商业数据库提供了接口。
- **GUI编程：** Python通过系统调用、库和窗口系统支持图形用户界面应用程序。

## 2.2. Python的工作环境

Python代码编辑器旨在开发代码和调试Python程序。集成开发环境（IDE）是专门用于软件开发的程序。下面讨论一些用于Python编程的IDE：

## Google Colab

Google Colab是Google的产品，它是一个免费的笔记本环境，可以在云端运行Python程序。Google Colab内置了支持现有文本挖掘算法的功能。笔记本是一个固定功能，程序员可以将Python代码与格式化文本混合。要在Google Colab中创建Python笔记本，首先用户必须拥有一个Google账户，并使用以下网址 https://colab.research.google.com。Google Colab完全构建在云端，是Jupyter笔记本的免费版本。Google Colab环境如图（1）所示。

![](img/fbe3584684971afd5cb5957e1c909c5e_31_0.png)

## Google Collaboratory (COLAB) 的功能

1. 创建新的笔记本。
2. 编写和执行Python程序。
3. 上传现有的笔记本。
4. 将笔记本导入GitHub。
5. 提供免费的云服务，支持GPU。
6. 将笔记本上传到Google Drive。

## 2.3. 使用Anaconda

Anaconda是一个开源的编程语言平台，支持Python和R。Anaconda包含超过300个库，涵盖机器学习、深度学习和数据科学等领域。

## Anaconda安装步骤

- 我们需要访问Anaconda网页。选择支持您计算机的版本并点击下载，如图（2）所示。

![](img/fbe3584684971afd5cb5957e1c909c5e_32_0.png)

图（2）。Python版本。

- 打开安装程序并按照安装说明操作。安装结束时，将出现如图（3）所示的窗口。默认情况下，Anaconda会自动安装约250个包，使用conda install命令可以单独安装约7500个开源包。

![](img/fbe3584684971afd5cb5957e1c909c5e_33_0.png)

图（3）。Anaconda安装完成窗口。

- 转到Windows开始菜单，打开Anaconda Navigator → Jupyter notebook（如图4所示）。

![](img/fbe3584684971afd5cb5957e1c909c5e_33_1.png)

图（4）。Anaconda Navigator。

- Jupyter notebook在新浏览器中打开（见图5）。

![](img/fbe3584684971afd5cb5957e1c909c5e_34_0.png)

选择项目以对其执行操作。

图（5）。Jupyter窗口。

- 要创建新笔记本，请点击网页顶部的“新建”按钮，如图（6）所示。

![](img/fbe3584684971afd5cb5957e1c909c5e_34_1.png)

图（6）。从Jupyter窗口打开笔记本。

- Jupyter笔记本的默认扩展名是 **.ipynb**。初始笔记本界面的说明如图（7）所示。

![](img/fbe3584684971afd5cb5957e1c909c5e_35_0.png)

图（7）。笔记本页面。

- 内核执行存在于笔记本单元格中的代码。单元格包含代码，当代码运行时，输出将显示在代码单元格下方，如图（8）所示。

![](img/fbe3584684971afd5cb5957e1c909c5e_35_1.png)

图（8）。Python代码及其输出。

## 2.4. 在Google Colab中创建第一个项目

以下是在Google Colab中创建新项目的步骤：

1. 登录Gmail。
2. 搜索Google Colab并打开Google Colab。
3. 打开新笔记本。在窗口屏幕底部选择“新建笔记本”选项，如图（9）所示。

![](img/fbe3584684971afd5cb5957e1c909c5e_36_0.png)

图（9）。Google Colab窗口。

4. 默认情况下，笔记本的名称是untitled.ipynb。要更改笔记本名称，请点击名称并编辑笔记本名称。

5. 在笔记本单元格中写下Python代码并检查Colab环境，如图（10）所示。

![](img/fbe3584684971afd5cb5957e1c909c5e_36_1.png)

图（10）。Google Colab环境。

6. 要运行单元格，请按笔记本单元格左侧的播放按钮，或转到“运行时”菜单并选择“全部运行”选项。

7. 默认情况下，Colab笔记本中只有一个单元格。要添加额外单元格，请按笔记本菜单下的选项，或转到“插入”菜单并选择“代码单元格”选项。

8. 要在Google Colab中上传文件

- 转到笔记本顶部的三条水平线。
- 选择“上传会话存储”以上传图像或数据集文件。

Google Colab上传环境如图（11）所示。

![](img/fbe3584684971afd5cb5957e1c909c5e_37_0.png)

图（11）。在Google Colab中上传文件。

9. 要删除特定的代码单元格，请点击特定单元格右侧的选项，或点击垂直的三个点，然后选择“剪切单元格”选项。

10. 要更改单元格顺序，*即*，将单元格向上或向下移动，请选择单元格右侧的选项。

11. 要保存笔记本

- 转到“文件”菜单。
- 将笔记本保存到GitHub或Google Drive，如图（12）所示。

12. 要上传现有笔记本

- 转到“文件”菜单。
- 选择“打开笔记本”或“上传笔记本”选项，如图（12）所示。

13. 要下载笔记本

- 转到“文件”菜单。
- 选择“下载”选项，如图（12）所示。

![](img/fbe3584684971afd5cb5957e1c909c5e_38_0.png)

## 2.5. 数学运算

Python [2, 3] 将运算符分为以下几组：

1. 算术运算符
2. 赋值运算符
3. 比较运算符
4. 逻辑运算符
5. 身份运算符
6. 成员运算符
7. 位运算符等。

表 **1**、**2** 和 **3** 列出了不同运算符的列表及其描述，包括示例表示。

### 表1. 算术运算符。

| 运算符 | 名称 | 示例 |
| :---: | :---: | :---: |
| + | 加法 | x+y |
| - | 减法 | x-y |
| * | 乘法 | x*y |
| / | 除法 | x/y |
| % | 取模 | x%y |
| ** | 幂运算 | x**y |
| // | 整除 | x//y |

### 表2. 比较运算符。

| 运算符 | 名称 | 示例 |
| :---: | :---: | :---: |
| == | 等于 | x==y |
| != | 不等于 | x!=y |
| > | 大于 | x>y |
| < | 小于 | x<y |
| >= | 大于或等于 | x>=y |
| <= | 小于或等于 | x<=y |

### 表3. 赋值运算符。

| 运算符 | 示例 | 示例 |
| :---: | :---: | :---: |
| = | x=y | x=y |
| += | x+=y | x=x+y |
| -= | x-=y | x=x-y |
| *= | x*=y | x=x*y |
| /= | x/=y | x=x/y |
| %= | x%=y | x=x%y |
| //= | x//=y | x=x//y |

借助库，可以在Python编程中执行更多数学运算。在Python中，库允许我们无需编写代码即可执行操作，即只需导入库，我们就可以使用点运算符调用库的方法。例如，要找到一个数的平方根，无需编写完整的平方根代码。程序员必须导入math库，并可以直接使用Math.sqrt(number)来找到一个数的平方根。多个Python库

## 2.6. PYTHON 库与概念

在开始使用 Python 编程之前，我们需要了解一些 Python 库的关键点，例如数组、数学运算、数据库、循环等。在接下来的章节中，我们将逐一探讨它们。

### 库

#### a). *Math 和 CMath 库*

Math 是处理数学运算（如求和、平均值、指数等）的基础数学模块。然而，该库对于矩阵乘法等复杂数学运算并不适用。其缺点在于使用 math 库执行的数学运算速度非常慢。例如，如果我们考虑下面的示例，我们执行了基本的数学运算。语句 math.exp 用于求一个数的指数。例如，*math.exp(5)* 表示 e 的 5 次方，即 e⁵。e 的值约为 2.17。语句 math.pi 返回约等于 3.14 的值。常量 *math.e* 返回值为 2.17。ceil 返回不大于该数的上取整值。floor 返回给定数的下取整值。*math.trunc* 方法返回该数的截断部分。

```python
import math
print("exp(5)", math.exp(5))
print("Pi", math.pi)
print("Exponent", math.e)
print("factorial(5)", math.factorial(5))
print("ceil(-5)", math.ceil(-5))
print("ceil(5)", math.ceil(5))
print("ceil(5.8)", math.ceil(5.8))
print("floor(-5)", math.floor(-5))
print("floor(5)", math.floor(5))
print("floor(5.8)", math.floor(5.8))
print("trunc(-5.43)", math.trunc(-5.43))
print("pow(3,4)", math.pow(3, 4))
print("pow(3,4.5)", math.pow(3, 4.5))
print("pow(math.pi,4)", math.pow(math.pi, 4))
print("log(4)", math.log(4))
print("log(3,4)", math.log(3, 4))
print("log(math.pi,4)", math.log(math.pi, 4))
print("sqrt(8)", math.sqrt(8))
```

类似地，复数的数学运算可以通过 Python 中的 CMath 模块获得。CMath 中的方法总是返回一个复数，如果返回值可以表示为实数，则虚部的返回值为零。以下命令行对复数执行数学运算。

```python
import cmath
print("cmath.pi", cmath.pi)
print("cmath.e", cmath.e)
print("sqrt(4+j5)", cmath.sqrt(4+5j))
print("cos(4+5j)", cmath.cos(4+5j))
print("sin(4+5j)", cmath.sin(4+5j))
print("tan(4+5j)", cmath.tan(4+5j))
print("asin(4+5j)", cmath.asin(4+5j))
print("acos(4+5j)", cmath.acos(4+5j))
print("atan(4+5j)", cmath.atan(4+5j))
print("sinh(4+5j)", cmath.sinh(4+5j))
print("cosh(4+5j)", cmath.cosh(4+5j))
print("tanh(4+5j)", cmath.tanh(4+5j))
print("rect(3,4)", cmath.rect(3, 4))
print("log(1+2j)", cmath.log(1+2j))
print("exp(1+2j)", cmath.exp(1+2j))
```

#### b). SciPy 库

SciPy Python 库执行数学运算、数学优化、线性代数等。SciPy 代表科学 Python，它是一个依赖于 NumPy 的科学计算库，提供了用户友好且高效的优化和数值积分功能。执行 SciPy 库的命令行如下：

```python
from scipy.stats import describe
import numpy as np
x = np.random.normal(size=50)
r = describe(x)
print(r)
```

#### c). ScikitLearn 库

对于机器学习算法，Python 提供了用于分类、回归、聚类和降维的统计建模。Scikit 库基于 NumPy、SciPy 和 Matplotlib。执行 Scikit 库的命令行如下：

```python
from sklearn import svm
from sklearn import datasets
d = datasets.load_iris()
s = svm.LinearSVC()
s.fit(d.data, d.target)
s.predict([[1.5, 3.5, 2.0, 0.3]])
print(s.coef_)
```

```
[[ 0.18424342  0.45123667 -0.80794047 -0.45071689]
 [ 0.05392299 -0.89447107  0.40647581 -0.95676998]
 [-0.85077921 -0.98678344  1.38106016  1.86547418]]
```

#### d). NumPy 库

NumPy 用于创建同质的 n 维数组。NumPy 代表数值 Python。NumPy 库用于科学计算，处理 n 维数组。NumPy 数组的优点是占用内存空间少且执行速度快。执行 NumPy 的命令行如下：

```python
import numpy as np
A = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
print("Rank", np.linalg.matrix_rank(A))
print("Trace", np.trace(A))
print("Determinant", np.linalg.det(A))
print("Power", np.linalg.matrix_power(A, 4))
```

```
Rank 2
Trace 15
Determinant 0.0
Power [[ 7560  9288 11016]
 [17118 21033 24948]
 [26676 32778 38880]]
```

## 2.7. PYTHON 基本概念

### a). 数组

Python 中的数组可以通过导入 array 模块来创建。数组是可变的，其元素可以更改或添加到数组中。导入数组的语法如下：

创建一维数组的语法：

`np.array([元素列表])`

创建二维数组的语法：

`np.array([[元素列表], [元素列表]])`

> *注意：* NumPy 数组的主要优点是与 Python 列表相比，它占用的内存更少。

### b). 数据框

数据框是一种二维结构，数据以表格形式排列。数据框可以通过利用多种方式形成，例如列表、字典、序列、NumPy 数组。例如，考虑以下代码，我们检查四个单词的列表，如 ‘this’、‘is’、‘to’ 和 ‘test’，以准备一个数据框表，每个单词自动分配一个从 0 到 3 的数字代码，并以表格格式呈现。

```python
import pandas as pd
list = ['this', 'is', 'to', 'test']
df = pd.DataFrame(list)
print(df)
dict = {'RollId': [1, 2, 3, 4], 'Name': ['test', 'python', 'data', 'frame']}
df1 = pd.DataFrame(dict)
print(df1)
```

```
      0
0  this
1    is
2    to
3  test
  RollId     Name
0      1     test
1      2   python
2      3     data
3      4    frame
```

### c). 循环

Python 编程语言提供了控制结构来执行一条语句或一组语句。Python 编程语言提供两种类型的循环，例如 for 循环和 while 循环。

#### For 循环

for 循环遍历序列，如列表、元组、字典和可迭代对象。for 循环持续直到序列中的最后一项被访问。for 循环的语法是 *for 变量 in range(大小)*。

关键字后的变量是循环的控制变量，它自动计算循环次数。*range()* 函数只接受整数作为其参数，并生成整数序列。有时循环体内的 pass 关键字只是一个空的循环体。循环体可以包含 if 语句、if-else 语句、elif 语句或 while 循环。

*注意：* range() 函数可以接受三个参数：起始值、结束值和增量。增量的默认值为 1。for 循环程序的示例如下所示：

```python
for x in range(2, 30, 3):
    print(x)
```

我们也可以考虑下面的另一个例子。这里，初始值和最终值是 2 和 30。步长为 3，该程序的输出是 2,5,8,11,14.... for 循环中的 else 关键字表示当 for 循环完成时要执行的代码块。

类似地，下面的程序是嵌套 for 循环的示例。

```python
for i in range(1, 10):
    for j in range(1, 10):
        print(i * j, end=' ')
```

为了在使用空代码时避免错误，Python 提供了 pass 关键字。当执行以下程序中的 pass 语句时，什么也不会发生。pass 语句用于替换空块，如下所示：

```python
for c in 'usharani':
    if c == 'n':
        pass
        print('This is pass block')
```

#### While 循环和 Else 分支

while 和 for 循环在 Python 中具有有趣的特性。else 块无论循环是否进入其循环体都会执行一次，但 while 的 else 块只执行一次。while 循环的语法如下：

```
while 条件:
    语句
else:
    语句
```

如果条件在第一次迭代时就变为假，则 while 循环体永远不会执行。

> *注意：* 如果循环没有被 break 语句终止，则 else 块在循环完成执行后执行。如果我们考虑下面的例子，当 while 条件变为假时，程序的 else 块会被执行。

**程序：**

```python
for x in range(6):
    print(x)
else:
    print("Finished!")
```

## 结论

本章简要介绍了 Python 编程语言、核心 Python 语言以及使用不同 IDE（如 Anaconda 和 Google Colaboratory）进行自然语言处理的重要库。对于 Python 数学运算和 Python 决策，给出了带有清晰解释的 Python 示例。

## 参考文献

- [1] D.M. Beazley, *Python: essential Reference*. 4th ed. Addison-Wesley, 2009.
- [2] M. Lutz, *Learning Python: Powerful Object-oriented Programming*. 4th ed. O'Reilly, 2009.
- [3] G. Van Rossum, "Python Tutorial", *Release 3.7.0*. Python Software Foundation, 2018.

## 第三章

## 数据加载与预处理

**摘要：** 本章详细介绍了如何导入一些预定义的Python库，以及使用Python中的各种模块进行多种数据预处理和可视化技术。

**关键词：** 独热编码，预处理，堆叠，解堆叠，可视化。

## 3.1. 引言

运行Python程序时，我们需要使用数据集进行数据分析。Python拥有许多与数据科学和机器学习相关的重要库，用于执行各种数据操作。在本章中，我们将学习如何将各种格式的数据导入Python程序。

在数据科学和机器学习中，我们有预定义的库，可以让我们对数据执行各种操作，包括数学运算、可视化和绘图。

*NumPy*：用于数学和矩阵相关运算的库。

*Matplotlib*：用于绘图的库，包括散点图、直方图和条形图。

*Pandas*：用于对数据集执行操作的库。

导入这些库的命令行如下所示

```
import NumPy
import pandas
```

## 3.1. 导入数据集

现在是时候将数据集导入我们的编程环境以对其进行操作了。这些编程环境格式支持多种可用格式。

现在要导入数据集，我们在pandas库[1]中有一个名为read.csv()的函数；我们可以将URL或文件路径传递给这个函数，它将在我们的编码环境中打开该文件。

## 3.2. 数据重塑

数据重塑是指对数据集进行所需的更改，以便我们可以轻松地使用和应用我们的方法[2 - 4]。执行此操作的方法和技术数量取决于我们需要的数据类型，是宽数据还是长数据。图（1）展示了数据重塑的概念。

![](img/fbe3584684971afd5cb5957e1c909c5e_48_0.png)

图（1）。数据重塑的简单表示。

在Python中，我们有许多函数可以根据需要查看数据；例如，如果我们只想查看数据集中的行数和列数，我们有shape函数，它返回这两个值。如果我们想查看数据集的起始行以了解数据的样子，我们有*head()*，它给出数据集的前五行。如果我们看下面的超市销售数据表示例，可以观察到数据集的前五行。

```
citydailydata.head()
```

| | City | Date | PM2.5 | PM10 | NO | NO2 | NOx |
|---|---|---|---|---|---|---|---|
| 0 | Ahmedabad | 2015-01-01 | NaN | NaN | 0.92 | 18.22 | 17.15 |
| 1 | Ahmedabad | 2015-01-02 | NaN | NaN | 0.97 | 15.69 | 16.46 |
| 2 | Ahmedabad | 2015-01-03 | NaN | NaN | 17.40 | 19.30 | 29.70 |

在数据科学和机器学习的语言中，上述数据集中的行被称为观测值，因为它显示了为构建此数据集进行了多少次观测。数据中的列被称为变量，因为它显示了数据依赖于多少个因素。

## 3.3. 数据透视与融合函数

数据透视表帮助我们了解数据集，无论提供的数据是宽格式还是长格式。它根据行和列对数据进行分组，以获得一些有意义的结果。它接受三个参数：数据、我们希望应用透视的变量索引，以及第三个是值；值是我们希望聚合的列。

```
import pandas as pd
data = {"City": ["test", ], "ID": [1]}
dataf = pd.DataFrame(data)
melt_df = pd.melt(dataf, id_vars=["ID"], value_vars=["City"])
print("After melting..")
print(melt_df)

After melting..
  ID variable value
0  1     City  test
```

## 3.4. 堆叠与解堆叠

Stack()是pandas中一个非常重要的函数，当每个变量有多个内部变量时，它用于堆叠数据。它使数据更有条理。可以通过一个学生成绩单的例子来理解，每个学生有三个进一步的内部变量，称为科目，如数学、英语和语言，因此执行stack()后，它将根据内部变量组织数据。

```
unstacked_df=pivot_table_df.unstack()
unstacked_df.stack()
```

| Region | Segment | Discount | Profit | Quantity | Sales |
|---|---|---|---|---|---|
| Central | Consumer | 0.252030 | 7.066046 | 3.728548 | 207.946728 |
| | Corporate | 0.239822 | 27.791831 | 3.869242 | 234.763466 |
| | Home Office | 0.208858 | 28.398202 | 3.783105 | 208.248046 |
| East | Consumer | 0.147447 | 28.040153 | 3.639891 | 238.875539 |
| | Corporate | 0.144356 | 26.935666 | 3.828962 | 228.516929 |
| | Home Office | 0.141036 | 53.205611 | 3.810757 | 253.911805 |
| South | Consumer | 0.142124 | 32.116435 | 3.792363 | 233.390180 |
| | Corporate | 0.157745 | 29.833771 | 3.952941 | 238.992025 |
| | Home Office | 0.143382 | 16.987626 | 3.731618 | 272.996329 |
| West | Consumer | 0.107506 | 34.360409 | 3.873804 | 217.033955 |
| | Corporate | 0.113958 | 35.872323 | 3.781250 | 235.265911 |
| | Home Office | 0.106918 | 28.949939 | 3.781086 | 239.442692 |

pandas中的Unstack()函数正好是stack()函数的反向操作。它将数据转换为解堆叠格式。

```
pivot_table_df=pd.pivot_table(selective_df,index=['Region','Segment'])
pivot_table_df.unstack()
```

| | Discount | | | Profit | | | Quantity | | | Sales | | |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Segment | Consumer | Corporate | Home Office | Consumer | Corporate | Home Office | Consumer | Corporate | Home Office | Consumer | Corporate | Home Office |
| Region | | | | | | | | | | | | |
| Central | 0.252030 | 0.239822 | 0.208858 | 7.066046 | 27.791831 | 28.398202 | 3.728548 | 3.869242 | 3.783105 | 207.946728 | 234.763466 | 208.248046 |
| East | 0.147447 | 0.144356 | 0.141036 | 28.040153 | 26.935666 | 53.205611 | 3.639891 | 3.828962 | 3.810757 | 238.875539 | 228.516929 | 253.911805 |
| South | 0.142124 | 0.157745 | 0.143382 | 32.116435 | 29.833771 | 16.987626 | 3.792363 | 3.952941 | 3.731618 | 233.390180 | 238.992025 | 272.996329 |
| West | 0.107506 | 0.113958 | 0.106918 | 34.360409 | 35.872323 | 28.949939 | 3.873804 | 3.781250 | 3.781086 | 217.033955 | 235.265911 | 239.442692 |

## 3.5. 数据预处理

### 异常值

异常值是数据集中不遵循与其他数据点相同规律的数据点。异常值的存在可能有很多原因。可能是数据收集过程中的错误或其他错误，因此，目前我们不关心原因，但我们关心它们的存在，所以我们总是会尝试从数据中移除它们，但我们如何知道是否存在异常值呢？为此，我们需要绘制每个数据点，这时散点图就派上用场了。散点图将所有数据点绘制在单个图上，如图（2）所示。

```
sns.jointplot(x='n_hot_rooms',y='price',data=df)
<seaborn.axisgrid.JointGrid at 0x7f914ba9d210>
```

![](img/fbe3584684971afd5cb5957e1c909c5e_51_0.png)

图（2）。用于查看异常值的散点图。

# 缺失值填充

那么，下一步是查找数据是否有任何缺失值。缺失值可以是任何东西：可能是数据获取过程中的错误，也可能是错误填写的值。要了解数据集中是否有缺失值，主要有两个函数通常用于此目的：一个是*info()*函数，它返回许多重要参数，包括每个变量的名称和其中的数据值数量、每个变量的值类型，如下所示。

```
df.info()

<class 'pandas.core.frame.DataFrame'>
RangeIndex: 506 entries, 0 to 505
Data columns (total 19 columns):
 #   Column        Non-Null Count  Dtype  
---  ------        --------------  -----  
 0   price         506 non-null    float64
 1   crime_rate    506 non-null    float64
 2   resid_area    506 non-null    float64
 3   air_qual      506 non-null    float64
 4   room_num      506 non-null    float64
 5   age           506 non-null    float64
 6   dist1         506 non-null    float64
 7   dist2         506 non-null    float64
 8   dist3         506 non-null    float64
 9   dist4         506 non-null    float64
 10  teachers      506 non-null    float64
 11  poor_prop     506 non-null    float64
 12  airport       506 non-null    object 
 13  n_hos_beds    498 non-null    float64
 14  n_hot_rooms   506 non-null    float64
 15  waterbody     506 non-null    object 
 16  rainfall      506 non-null    int64  
 17  bus_ter       506 non-null    object 
 18  parks         506 non-null    float64
dtypes: float64(15), int64(1), object(3)
memory usage: 75.2+ KB
```

我们还有另一种类型的函数，即*null()*，它返回空值，但我们将为此函数添加更多细节。我们将对所有空值求和，然后除以总值数，之后乘以100。这将为我们提供所有变量的空值百分比。null()函数的示例如下所示。

## 缺失值的处理

缺失值的处理可以通过以下方式进行

## 均值计算

这种方法是简单地用该列的均值替换空值。如果数据量足够大且空值非常少，此技术适用。以下是均值计算的一个示例。

```python
# 缺失值填充
df.n_hos_beds = df.n_hos_beds.fillna(df.n_hos_beds.mean())
df.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 506 entries, 0 to 505
Data columns (total 19 columns):
 #   Column        Non-Null Count  Dtype  
---  ------        --------------  -----  
 0   price         506 non-null    float64
 1   crime_rate    506 non-null    float64
 2   resid_area    506 non-null    float64
 3   air_qual      506 non-null    float64
 4   room_num      506 non-null    float64
 5   age           506 non-null    float64
 6   dist1         506 non-null    float64
 7   dist2         506 non-null    float64
 8   dist3         506 non-null    float64
 9   dist4         506 non-null    float64
 10  teachers      506 non-null    float64
 11  poor_prop     506 non-null    float64
 12  airport       506 non-null    object 
 13  n_hos_beds    506 non-null    float64
 14  n_hot_rooms   506 non-null    float64
 15  waterbody     506 non-null    object 
 16  rainfall      506 non-null    int64  
 17  bus_ter       506 non-null    object 
 18  parks         506 non-null    float64
dtypes: float64(15), int64(1), object(3)
memory usage: 75.2+ KB
```

## 删除特定行

如果空值大量存在，我们可以简单地从数据集中移除该特定行或列。这是一个代价高昂的操作，因为我们会丢失一些非常重要的数据，所以并不总是使用。执行删除行的命令行如下所示

```python
df['avg_dist'] = (df.dist1 + df.dist2 + df.dist3 + df.dist4) / 4
del df['dist1']
del df['dist2']
del df['dist3']
del df['dist4']

df.describe()
```

## 虚拟变量

因此，在机器学习中，可能会有很多情况你会发现数据是分类形式的，但分类变量有一个问题，那就是我们不能将数学函数应用于这些分类变量来将分类数据转换为数值数据，这就是为什么引入了一个新术语“虚拟变量”。它将变量转换为0或1的布尔格式，表示存在或不存在。

```python
df = pd.get_dummies(df)
del df['airport_NO']
del df['waterbody_None']
df.head()
```

| airport_YES | waterbody_Lake | waterbody_Lake and River | waterbody_River | bus_ter_YES |
|---|---|---|---|---|
| 1 | 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 | 1 |
| 0 | 0 | 0 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 |

## 独热编码

有时，机器学习无法很好地处理分类数据，因此有许多技术可以将标签数据转换为1和0的数值形式，这种技术称为独热编码。一旦我们将数据转换为独热编码形式，我们就可以轻松地将其应用于机器学习算法。图（3）描述了独热编码的过程。

![](img/fbe3584684971afd5cb5957e1c909c5e_55_0.png)

图（3）。独热编码。

独热编码技术的演示如下所示。

```python
# 导入库
import numpy as np
import pandas as pd

# 导入所需数据
data = pd.read_csv("employee_data.csv")
print(data.head())
```

| Emploee_ID | Gender | Remarks |
| :--- | :--- | :--- |
| 0 | 45 | Male | Nice |
| 1 | 78 | Female | Good |
| 2 | 56 | Female | Great |
| 3 | 12 | Male | Great |
| 4 | 7 | Female | Nice |

```python
one_hot_encoded_data = pd.get_dummies(data, columns=['Remarks', 'Gender'])
print(one_hot_encoded_data)
```

| Employee_ID | Remarks_Good | Remarks_Great | Remarks_Nice | Gender_Female | Gender_Male |
|---|---|---|---|---|---|
| 0 | 45 | 0 | 0 | 1 | 0 | 1 |
| 1 | 78 | 1 | 0 | 0 | 1 | 0 |
| 2 | 56 | 0 | 1 | 0 | 1 | 0 |
| 3 | 12 | 0 | 1 | 0 | 0 | 1 |
| 4 | 7 | 0 | 0 | 1 | 1 | 0 |
| 5 | 68 | 0 | 1 | 0 | 1 | 0 |
| 6 | 23 | 1 | 0 | 0 | 0 | 1 |
| 7 | 45 | 0 | 0 | 1 | 1 | 0 |
| 8 | 89 | 0 | 1 | 0 | 0 | 1 |
| 9 | 75 | 0 | 0 | 1 | 1 | 0 |
| 10 | 47 | 1 | 0 | 0 | 1 | 0 |
| 11 | 62 | 0 | 0 | 1 | 0 | 1 |

## 3.6. 数据可视化

数据可视化意味着将数据置于视觉上下文中，并使用模式、趋势和关联来揭示数据。这种可视化有助于通过简洁地呈现大数据集，以一种易于理解的格式来理解数据的结果。Python编程语言提供了各种具有多种功能的绘图库。Python中的各种绘图库有matplotlib、seaborn、ggplot和plotly。

- **Matplotlib**

Matplotlib是Python中第一个可视化数据库。一些库如seaborn、pandas是matplotlib的封装器。而seaborn建立在matplotlib之上，其优点是只需几行代码即可创建图表。库中另一个名为ggplot的命令有助于创建与pandas紧密集成的绘图。以下是一些用于图形表示的术语描述。

**data：** 数据集，其中一些变量映射到一些值。

**geom：** 你在图上看到的几何对象可以是点、线或多边形。

**stats：** 是统计转换或数据的摘要，以许多信息性的方式，如平均值。

**scale：** 描述我们的图有多大。

**coord：** 坐标系告诉数据如何在平面或空间上分布。

**facet：** 如何将我们的图分解为子图。

## ggplot可视化

通过ggplot结果进行数据可视化的示例编程可视化如下所示。

```python
import numpy as np
import pandas as pd
from plotnine import *
%matplotlib inline
survs_df = pd.read_csv('surveys.csv').dropna()
ggplot(survs_df, aes(x='weight', y='hindfoot_length')) + geom_point()
```

![](img/fbe3584684971afd5cb5957e1c909c5e_57_0.png)

## 地理绘图可视化

它是一个Python地图绘制库，在地理绘图方面非常有用。它使得地理绘图的数据绘制变得非常简单和清晰。下面给出一个示例来理解地理绘图的实现。

```python
%matplotlib inline
import geopandas as gpd
import geoplot as gplt
cities = gpd.read_file(gplt.datasets.get_path('usa_cities'))
gplt.pointplot(cities)
```

![](img/fbe3584684971afd5cb5957e1c909c5e_58_0.png)

## 回归图

回归图有助于可视化两个参数之间的线性关系。这些图是因变量和自变量之间的线性和可加性相关，自变量之间不相关。以下是在Python中绘制回归图的示例编程命令。

```python
import numpy as ny
import matplotlib.pyplot as pt
from sklearn.linear_model import LinearRegression
a = 20 * ny.random.random((30, 1))
b = 0.5 * a + 1.0 + ny.random.normal(size=a.shape)
m = LinearRegression()
m.fit(a, b)
p = ny.linspace(0, 30, 100)
q = m.predict(p[:, ny.newaxis])
pt.figure(figsize=(4, 3))
ax = pt.axes()
ax.scatter(p, q)
ax.set_xlabel('x')
ax.set_ylabel('y')
ax.axis('tight')
pt.show()
```

![](img/fbe3584684971afd5cb5957e1c909c5e_59_0.png)

## 结论

在本章中，用户可以学习文本挖掘的基础知识以及使用Python开源库编写Python程序。文本挖掘技术如预处理通过示例和清晰的解释进行了详细说明。另一部分涉及数据重塑、透视与融合函数、堆叠与拆堆叠。最后一部分让用户了解如何使用geopandas、地理绘图和回归图来绘制图形。

## 参考文献

- [1] G. Van Rossum, "Python Tutorial", Release 3.7.0. Python Software Foundation, 2018.
- [2] sakurai. Shigeaki, "Theory and Applications for Advanced Text Mining", Intech, 2012.
- [3] R. Feldman, and J. Sanger, The Text Mining Handbook: Advanced Approaches in Analysing Unstructured Data. Cambridge University Press, 2007.
- [4] Spiros Sirmakessis, "Text Mining and its Applications", In: Studies in Fuzziness and Soft Computing Springer, 2004. [http://dx.doi.org/10.1007/978-3-540-45219-5]

## 第四章

## 文本挖掘

**摘要：** 本章介绍文本挖掘及其重要性，用于自然语言处理的不同开源库，数据收集、预处理概念、特征选择和特征提取技术，以及可视化技术。

**关键词：** 数据收集，特征提取，特征选择，自然语言处理，预处理概念。

## 引言

在世界上，80%的数据是非结构化数据。文本挖掘[1]允许将非结构化数据转换为结构化数据。非结构化数据没有任何格式，而结构化数据具有预定义的格式，易于存储和处理。非结构化文本的例子包括社交媒体帖子、音频、视频、评论、*等等*，而结构化数据包括信用卡号码、股票信息、地址、地理位置、*等等*。

**定义：** 文本挖掘是将非结构化数据转换为结构化数据的过程，用于描述性、规范性或预测性分析。

原始文本是非结构化数据，必须处理成结构化数据。需要定义特征，然后从作为语料库的结构化和组织化的文本中提取这些特征。然后分析这些提取的特征。如今，商业组织正在保存更多的文本数据；在数据驱动的决策中，当文本作为输入时，应该使用文本挖掘。简而言之，文本挖掘是从非结构化数据到理解结构化数据的过渡。数据的过渡如图（1）所示。

![](img/fbe3584684971afd5cb5957e1c909c5e_60_0.png)

图（1）。数据的过渡。

文本挖掘利用自然语言处理，通过将非结构化数据转换为机器可理解的格式，并根据内容对文本进行分类，从而从非结构化数据中获取有用信息。文本挖掘和文本分析不是同义词；它们之间的区别在于，文本挖掘在文本中识别适当的数据，而文本分析在数据中识别模式，并产生比文本挖掘更定量的结果，并有助于创建图形和可视化报告。文本分析基于使用文本挖掘模型产生的结果创建图形和可视化。文本挖掘流程如图（2）所示。

![](img/fbe3584684971afd5cb5957e1c909c5e_61_0.png)

非结构化数据以电子表格、电子邮件、调查、数据库、社交媒体帖子、评论、新闻、聊天和网站信息的形式存在。为了将非结构化数据转换为结构化数据，文本挖掘使用文本挖掘算法、高级分析、识别模式和自然语言处理（NLP）。常见的NLP[2]技术包括分词、词形还原、解析、词干提取、停用词移除、句法解析、分块等。处理数据后，文本挖掘分析数据，最常见的分析技术是文本分类和文本提取。

## 文本挖掘遵循的步骤是：

- 1. 识别并提取要分析的相关文本数据
- 2. 运行算法对数据进行分类、总结和组织
- 3. 使用模式和分析模型
- 4. 使用情感分析等技术分析和查找数据
- 5. 共享结果并可视化数据

## 为什么我们应该使用文本挖掘？

文本挖掘重要性的原因如下：

- 1. 随着文本数据在数量和来源上的增长，处理和存储的并行发展转向了海量文本数据。
- 2. 成功的科技公司很大程度上依赖于分类数据，并且需要存储大量的文本数据。
- 3. 来自博客、聊天和社交媒体帖子的在线内容持续增长。
- 4. 数字化正在所有领域发生，如医疗保健、汽车等。
- 5. 文本挖掘通过使海量文本更容易处理，有助于确保决策的可信度。文本挖掘技术正在发展以满足技术组织的需求并提供益处，从而实现数据驱动的决策。

## 文本挖掘的好处

以下是文本挖掘的好处：

- 1. 根据相关信息识别新的或强化现有的见解。
- 2. 无需抽样即可提取信息，并且可以快速应用方法。
- 3. 能够更有效地分析深入的知识。
- 4. 探索更广泛的科学研究基础和生产力提升。

## 实时文本分析

商业组织在网络上持续接收评论。在实时情况下，文本分析通过训练文本分析[3]模型来检测紧急事项，检测诸如负面情绪等表达，商业组织会自动标记评论、视频和推文，并可以尽快采取行动。

## 文本挖掘应用

- 1. 医疗保健
- 2. 垃圾邮件过滤
- 3. 客户服务
- 4. 风险管理

## 文本挖掘中的问题

- 1. 文本挖掘结果中的噪声
- 2. 文档格式
- 3. 缺乏透明度
- 4. 缺乏对小型研究小组的支持

## 4.1. 使用Python进行文本挖掘

Python[4]是科学计算的最佳编程语言，完成某些任务所需的时间和精力更少。语法和代码可读性使Python高效，易于处理和学习。Python提供开源库，如NLTK、SpaCy、Keras和TensorFlow。

自然语言工具包（NLTK）[5]是使用Python执行自然语言处理的标准库。要使用库NLTK的预定义函数，用户必须导入该库。

```
语法：import nltk
```

程序：

```
text = "Natural Language Toolkit (NLTK) is the standard library
sentences = nltk.sent_tokenize(text)
for sentence in sentences:
    print(sentence)
    print()
```

上述程序表示句子分词，即在给定输入中遇到标点符号时分割句子。

程序：

```
import nltk
import string
import re
def remove_punctuation(text):
    translator = str.maketrans('', '', string.punctuation)
    return text.translate(translator)

input_str = "this, is ; to / test"
remove_punctuation(input_str)
```

上述程序移除文本中间的标点符号，以及上述程序的输出。

程序：

```
import nltk
import string
import re
def remove_whitespace(text):
    return " ".join(text.split())

input_str = " this      is      to      test"
remove_whitespace(input_str)
```

上述程序移除给定输入中不必要的空格。

## Gensim库

Gensim[6]是Python中的一个开源库，可用于无监督建模和自然语言处理。其主要功能是从文档中提取语义标记，并且可以处理大型文本文档集合。该库的主要优点是它提高了处理速度，并比Python中的其他自然处理包提供更方便的设施。要使用库genism的预定义函数，用户必须导入该库。

**语法：** import gensim

程序：

```
import gensim
import os
from gensim.utils import simple_preprocess
doc = open('test.txt', encoding ='utf-8')
tokenized =[]
for sentence in doc.read().split('.'):
    tokenized.append(simple_preprocess(sentence, deacc = True))
print(tokenized)
```

输出：

```
[['the', 'project', 'gutenberg', 'ebook', 'of', 'alice', 'adventures', 'in',
```

函数simple_process()在分词后返回一个标记列表，并规范化输入。

程序：

```
from gensim import corpora
t = corpora.Dictionary(tokenized)
print(t)
```

输出：

```
Dictionary(3005 unique tokens: ['adventures', 'alice', 'almost', 'and', 'anyone']...)
```

在上述程序中，可以使用corpora.dictionary函数将文本转换为字典。字典用于存储唯一的标记。

## 4.2. 数据收集

用户可以从内部和外部来源[7]收集数据。文本由电子邮件、调查、客户查询或评论等生成。用户可以将文本导出为CSV或Excel文件，或者可以附加API以快速检索文本。用户可以利用网络抓取工具和框架从社交媒体、新闻报道、在线评论、论坛等收集外部数据。主要组织，如《纽约时报》，使用其API搜索文本并收集用户评论和其他文本信息。

## 读取文本文件

```
with open('mining.txt') as f:
    lines = f.readlines()
    print(lines)
```

## 在Python中读取文本文件的步骤

- 1. 使用open()打开文本文件。
- 2. 使用命令read()、readline()、readlines()从文件中读取文本。
- 3. 使用close()关闭文件。

## Open()函数

### 语法

```
open(文件路径, 模式)
```

访问模式执行在打开文件中可能的操作。这些模式揭示了文件句柄在文件中的位置。不同的模式有r-从文件读取，w-写入文件，a-追加到现有文件。

## 读取文本文件

-   read() - 以字符串形式返回读取的字节，如果指定了 n 的值则读取 n 行，否则读取整个文件。
-   readline() - 如果指定了 n 的值，则最多读取 n 个字节，即使 n 的值超过行的长度，也不会读取超过一行。
-   readlines() - 读取文件中的所有行，并将它们作为每一行返回。

## Close()

用户必须显式关闭文件。close() 函数关闭文件并释放分配给指定文件的内存空间。当不再需要该文件时，用户必须调用 close() 函数。

语法：close()

程序：

```
with open('mining.txt') as f:
    contents = f.read()
    print(contents)
```

程序：

```
lines = []
with open('mining.txt') as f:
    lines = f.readlines()

count = 0
for line in lines:
    count += 1
    print(f'line {count}: {line}')
```

程序：

```
with open('mining.txt') as f:
    line = f.readline()
    while line:
        line = f.readline()
        print(line)
```

## 读取 CSV 文件

CSV 代表逗号分隔值。要读取 CSV 文件，你需要导入 CSV 模块。CSV 文件以表格格式存储文本。CSV 文件的每一行是一条数据记录，CSV 文件由一个或多个字段组成，字段之间用逗号分隔。可以使用 reader 对象读取 CSV 文件，然后通过第一行提取字段名，逐行提取每个测试。

语法：import CSV

### 步骤

1.  使用 open() 打开 CSV 文件
2.  将文件指针传递给 reader 函数。

```
import csv
with open('Iris.csv', 'r') as f:
    csv_reader = csv.reader(f)
    for line in csv_reader:
        print(line)
```

在上面的程序中，CSV 文件以读模式打开。在这个例子中，考虑 Iris 数据集。文件对象命名为 f，并遍历该文件。默认情况下，CSV 文件使用与电子表格兼容的 excel 方言。

## 从 PDF 文件中读取文本

要从 PDF 文件中提取文本，python 包 PyPDF 从 PDF 文件中提取文本。该包还用于解密和合并 PDF 文件。首先，为 PyPDF2 模块的 PdfFile Reader 类创建一个对象，并传递指定的 pdf 文件对象，获取 PDF reader 对象。

import PyPDF2

程序

```
import PyPDF2
pdfFileObj = open('test.pdf', 'rb')
pdfReader = PyPDF2.PdfFileReader(pdfFileObj)
print(pdfReader.numPages)
pageObj = pdfReader.getPage(0)
print(pageObj.extractText())
pdfFileObj.close()
```

## 4.3. 文本挖掘预处理技术

为了获得最佳特征，数据应该被清洗和预处理 [8]。文本挖掘的基本元素是文档。单个文档由句子、单词、短语、元素组成，文本挖掘的主要任务是识别文档特征。常用的文档特征是字符、单词和术语。术语是从文档中提取的单个单词和多个短语。需要应用几个预处理步骤将单词转换为特征。

程序：

```
import nltk
from nltk.tokenize import word_tokenize
str = "this is to test the textmining in python"
print(word_tokenize(str))
```

输出：

```
['this', 'is', 'to', 'test', 'the', 'textmining', 'in', 'python']
```

变量 str 被初始化为句子 “this is to test the text mining in python”，并在 python 的 **word_tokenize** 模块的帮助下被分割成单词。word_tokenize 模块从 NLTK 库导入。字符串变量 str 被传递到 word_tokenize 模块中，以打印每个标记作为输出。

程序：

```
import nltk
from nltk.probability import FreqDist
from nltk.tokenize import word_tokenize
str="this is to test the test"
t = word_tokenize(str)
fdist = FreqDist(t)
fdist
```

输出

```
FreqDist({'is': 1, 'test': 2, 'the': 1, 'this': 1, 'to': 1})
```

这个程序输出一个特定术语在句子或文档中重复了多少次。预定义函数 **FreqDist** 用于计算句子中每个单词的频率。在给定的字符串中，test 重复了两次，其余单词只出现了一次。

程序：

```
import nltk
import string
import re
def text_lowercase(text):
    return text.lower()

str = "THIS IS TO TEST"
text_lowercase(str)
```

上述程序的输出是给定输入的小写字母。text.lower() 是将给定文本转换为小写的预定义方法。

**程序：**

```
import nltk
def remove_numbers(text):
    result = re.sub(r'\d+', '', text)
    return result
str = "This is my 1 test mining example"
remove_numbers(str)
```

上述程序的输出是 “my text mining” 示例。数字 1 从给定输入中被移除。通过使用正则表达式，数字值被移除，并在给定文本中进行预处理。

**程序：**

```
from nltk.tokenize import word_tokenize
from nltk import pos_tag
def pos_tagging(text):
    word_tokens = word_tokenize(text)
    return pos_tag(word_tokens)
pos_tagging('this is to test')
```

**输出**

```
[('this', 'DT'), ('is', 'VBZ'), ('to', 'TO'), ('test', 'VB')]
```

词性说明了一个单词在句子中的用法。通过使用词性，用户可以通过根据视角将单词标记为其词性标签来提取单词之间的关系。在上面的程序中，输出定义该单词是可选限定词。

程序：

```
from nltk.corpus import stopwords
from nltk.tokenize import word_tokenize
example_sent = """This is a sample sentence,
                that is going to remove stopwords"""
stop_words = set(stopwords.words('english'))
word_tokens = word_tokenize(example_sent)
filtered_sentence = [w for w in word_tokens
                            if not w.lower() in stop_words]
filtered_sentence = []
for w in word_tokens:
    if w not in stop_words:
        filtered_sentence.append(w)
print(word_tokens)
print(filtered_sentence)
```

输出：

['This', 'sample', 'sentence', 'going', 'remove', 'stopwords', '.']

程序：

```
from nltk.stem import WordNetLemmatizer
from nltk.tokenize import word_tokenize
lemmatizer = WordNetLemmatizer()
# lemmatize string
def lemmatize_word(text):
    word_tokens = word_tokenize(text)
    # provide context i.e. part-of-speech
    lemmas = [lemmatizer.lemmatize(word, pos ='v') for word in word_tokens]
    return lemmas
text = 'The topic of most of the early research in the TC field is text indexing.'
lemmatize_word(text)
```

词形还原将短语转换为根形式，并确保根属于该语言，结果是有效的单词。在上面的程序中，使用 WordNet Lemmatizer 来获取单词的词元。

程序：

```
from nltk.tokenize import word_tokenize
from nltk import pos_tag, ne_chunk
def named_entity_recognition(text):
    word_tokens = word_tokenize(text)
    word_pos = pos_tag(word_tokens)
    print(ne_chunk(word_pos))
text = 'A large variety of text mining preprocessing techniques exist'
named_entity_recognition(text)
```

命名实体识别用于从非结构化文本中获取数据。它用于将给定输入文本中存在的实体分类到不同的类别中。这为我们提供了关于文本和不同标记之间关系的详细知识。

## 4.4. 文本挖掘中的特征选择

有必要选择特征来描述文档 [9 - 12]。需要将文本与更多结构化数据结合进行量化。在 python 中，可以使用 Text Feature Selection 库实现特征选择，该库为每个单词、标记、二元组、*等等* 提供判别形式的分数。有一些预定义的方法，如比例差异、信息增益、卡方和互信息来选择特征。

程序

```
from TextFeatureSelection import TextFeatureSelection

#Multiclass classification problem
input_doc_list=['i am very happy','i just had an awesome weekend',
                'this is a very difficult terrain to trek.
                i wish i stayed back at home.',
                'i just had lunch','Do you want chips?']
target=['Positive','Positive','Negative','Neutral','Neutral']
fsOBJ=TextFeatureSelection(target=target,input_doc_list=input_doc_list)
result_df=fsOBJ.getScore()
print(result_df)
```

## 二元分类

```python
input_doc_list = ['i am content with this location',
                  'i am having the time of my life',
                  'you cannot learn machine learning without linear algebra',
                  'i want to go to mars']
target = [1, 1, 0, 1]
fsOBJ = TextFeatureSelection(target=target, input_doc_list=input_doc_list)
result_df = fsOBJ.getScore()
print(result_df)
```

输出：

| 词列表 | 词出现次数 | ... | 卡方值 | 信息增益 |
|---|---|---|---|---|
| 0 | am | 1 | ... | 1.875000 | 0.089257 |
| 1 | an | 1 | ... | 1.875000 | 0.089257 |
| 2 | at | 1 | ... | 5.000000 | 0.000000 |
| 3 | awesome | 1 | ... | 1.875000 | 0.089257 |
| 4 | back | 1 | ... | 5.000000 | 0.000000 |

此示例遵循遗传算法和基于种群的元启发式搜索算法。它返回能给出最佳分数的最优词集。

## 4.5. 文本摘要

在不丢失关键信息的情况下从原始文本中提取摘要的方法被称为文本摘要[13]。它总结连续文本并阐明其重要性。

## 程序

```python
from gensim.summarization.summarizer import summarize
from gensim.summarization import keywords
import wikipedia
import en_core_web_sm

wikisearch = wikipedia.page("Text mining")
wikicontent = wikisearch.content
nlp = en_core_web_sm.load()
doc = nlp(wikicontent)
f = open("test.txt", "w")
f.write(wikicontent)
f.close()

summ_per = summarize(wikicontent, ratio=0.05)
print("Percent summary")
print(summ_per)

summ_words = summarize(wikicontent, word_count=200)
print("Word count summary")
print(summ_words)
```

上面给出的示例是用于抽取式摘要，它使用了Python中的gensim库。上述程序使用PageRank算法对搜索结果进行排序。首先，通过应用停用词移除、标点移除和词干提取技术进行了预处理。然后，应用PageRank算法，接着找到最高分的词数并将其附加到摘要中。

# 程序：

```python
# 导入库
import nltk
from nltk.corpus import stopwords
from nltk.tokenize import word_tokenize, sent_tokenize

# 输入文本 - 用于摘要
text = """CSV stands for comma separated values.
To read a csv file need to import csv module.
The CSV file stores the text in a tabular format. """

# 对文本进行分词
stopWords = set(stopwords.words("english"))
words = word_tokenize(text)

# 创建一个频率表来保存
# 每个词的分数
freqTable = dict()
for word in words:
    word = word.lower()
    if word in stopWords:
        continue
    if word in freqTable:
        freqTable[word] += 1
    else:
        freqTable[word] = 1

# 创建一个字典来保存
# 每个句子的分数
sentences = sent_tokenize(text)
sentenceValue = dict()

for sentence in sentences:
    for word, freq in freqTable.items():
        if word in sentence.lower():
            if sentence in sentenceValue:
                sentenceValue[sentence] += freq
            else:
                sentenceValue[sentence] = freq

sumValues = 0
for sentence in sentenceValue:
    sumValues += sentenceValue[sentence]

# 原始文本中句子的平均值
average = int(sumValues / len(sentenceValue))

# 将句子存储到我们的摘要中。
summary = ''
for sentence in sentences:
    if (sentence in sentenceValue) and (sentenceValue[sentence] > (1.2 * average)):
        summary += " " + sentence

print(summary)
```

上面给出的示例是用于摘要，它使用了Python中的nltk库。给定的输入被分成一系列标记。在上面的示例中应用了词和句子分词器。首先，通过应用停用词移除进行了预处理，结果文本被存储为单独的单词数组。然后，对每个句子使用字典来了解整个输入中每个句子的相关内容。实现了`sent_tokenize()`方法来创建句子数组，并使用字典来维护句子中单词的频率。最后，应用阈值，并将句子顺序存储在摘要中。

## 4.6. 文本抽取

文本抽取[14]是一种文本分析过程，它移除先前存在于提供的输入中的数据。关键词是文本、单词和短语中适当的术语，用于总结文本内容。文本抽取用于索引待检查的数据，并有助于可视化文本。用于抽取文本的技术讨论如下。

### 4.6.1. 词袋模型

词袋模型[15]是一种从文本文档中获取特征并在文档中创建唯一词的技术。词袋技术在自然语言处理、信息检索和文档分类中被广泛使用。

# 程序：

```python
import pandas as pd
from sklearn.feature_extraction.text import CountVectorizer, TfidfVectorizer

sentence_1 = "we are going to implement a bag of words algorithm with Python"
sentence_2 = "This is to test bag of words algorithm"

CountVec = CountVectorizer(ngram_range=(1, 1), stop_words='english')
Count_data = CountVec.fit_transform([sentence_1, sentence_2])
cv_dataframe = pd.DataFrame(Count_data.toarray(), columns=CountVec.get_feature_names())
print(cv_dataframe)
```

输出：

```
algorithm  bag  going  implement  python  test  words
0         1    1      1          1       1     0      1
1         1    1      0          0       0     1      1
```

### 词袋模型的局限性

词袋模型的局限性包括：

- 1. 语义含义：它不考虑文档中术语的语义。一个相似的词可以根据不同的视角在多个地方使用。
- 2. 向量大小：大型文档可能需要更多的计算时间。

### 4.6.2. TF-IDF

词频（TF）表示一个术语在文档中出现的频率。词频的公式为：

![](img/fbe3584684971afd5cb5957e1c909c5e_77_0.png)

逆文档频率（IDF）计算文档中稀有词的权重，出现频率低的词具有更高的IDF值。TF-IDF将文档转换为数值形式。

idf(t) = log(文档总数 / 包含术语t的文档总数)

TF-IDF = TF(t,d) * IDF(t) = log((1+n) / (1+df(d,t))) + 1

- n - 文档数量
- d - 特定文档
- t - 术语

## 程序

```python
from sklearn.feature_extraction.text import TfidfVectorizer

str = ['text mining'] * 5
tfidf = TfidfVectorizer()
result = tfidf.fit_transform(str)

print('\nWord indexes:')
print(tfidf.vocabulary_)
print('\ntf-idf values:')
print(result)
```

### 输出

```
Word indexes:
{'text': 1, 'mining': 0}

tf-idf values:
  (0, 0)	0.7071067811865475
  (0, 1)	0.7071067811865475
  (1, 0)	0.7071067811865475
  (1, 1)	0.7071067811865475
  (2, 0)	0.7071067811865475
  (2, 1)	0.7071067811865475
  (3, 0)	0.7071067811865475
  (3, 1)	0.7071067811865475
  (4, 0)	0.7071067811865475
  (4, 1)	0.7071067811865475
```

# 程序：

```python
import pandas as pd
from sklearn.feature_extraction.text import CountVectorizer, TfidfVectorizer

sentence_1 = "we are going to implement a TF-IDF algorithm with Python"
sentence_2 = "This is to test TF-IDF algorithm"

tf_idf_vec_smooth = TfidfVectorizer(use_idf=True, smooth_idf=True,
                                    ngram_range=(1, 1), stop_words='english')
tf_idf_data_smooth = tf_idf_vec_smooth.fit_transform([sentence_1, sentence_2])
tf_idf_dataframe_smooth = pd.DataFrame(tf_idf_data_smooth.toarray(),
                                       columns=tf_idf_vec_smooth.get_feature_names())
print(tf_idf_dataframe_smooth)
```

### 输出：

```
  algorithm     going       idf  implement     python        test         tf
0  0.334712  0.470426  0.334712  0.470426  0.470426  0.000000  0.334712
1  0.448321  0.000000  0.448321  0.000000  0.000000  0.630099  0.448321
```

### Word2vec

Word2vec包含一个生成词嵌入的模型。Word2vec利用了连续词袋和skip-gram的架构。要在Python中创建词嵌入，需要nltk和gensim模块。

# 程序：

```python
from nltk.tokenize import sent_tokenize, word_tokenize
from gensim.models import Word2Vec

sample = open("test.txt", "r")
s = sample.read()
f = s.replace("\n", " ")
data = []
for i in sent_tokenize(f):
    temp = []
    for j in word_tokenize(i):
        temp.append(j.lower())
    data.append(temp)

model1 = gensim.models.Word2Vec(data, min_count=1, size=100, window=5)

print("Cosine similarity between 'project' and 'eBooks' - CBOW : ",
      model1.similarity('alice', 'wonderland'))
print("Cosine similarity between 'project' and 'machines' - CBOW : ",
```

## 4.7. 文本可视化

文本的可视化表示是文本挖掘中的重要任务之一 [16, 17]。文本可视化并非精确地表示文本，而是刻画了语言模型中词频统计和字符长度的结果。

## 程序

```python
from nltk.tokenize import sent_tokenize
from nltk.tokenize import word_tokenize
from nltk.probability import FreqDist
import matplotlib.pyplot as plt
text="""Text mining is the procedure of transforming
the unstructured data into the structured data and used
for descriptive, prescriptive, or predictive analytics. """
tokenized_text=sent_tokenize(text)
tokenized_word=word_tokenize(text)
from nltk.probability import FreqDist
fdist = FreqDist(tokenized_word)
fdist.plot(30,cumulative=False)
plt.show()
```

### 输出

上述程序的输出如图 (3) 所示。`plot()` 函数用于将文本中频繁出现的词元的频率分布绘制为图表。该分布包含非内容词，如“that”、“of” *等*，以及标点符号（'）。要从频率分布中消除所有非内容词，用户必须移除所有停用词。`FreqDist()` 函数用于统计给定样本文本中每个词出现的次数。

![](img/fbe3584684971afd5cb5957e1c909c5e_83_0.png)

图 (3). 频率分布。

## 程序

```python
import networkx as nx
G = nx.Graph()
G.add_edges_from([('A', 'B'), ('A', 'K'), ('B', 'K'), ('A', 'C'),
                  ('B', 'C'), ('C', 'D'), ('F', 'G'), ('C', 'I'),
                  ('E', 'F'), ('E', 'D'), ('E', 'K'), ('I', 'J')])
nx.draw_networkx(G, with_labels = True, node_color ='green')
print(nx.is_connected(G))
print(nx.number_connected_components(G))
print(list(nx.connected_components(G)))
print(nx.node_connected_component(G, 'I'))
print(nx.node_connectivity(G))
print(nx.edge_connectivity(G))
```

**输出：**

上述程序的输出如图 (4) 所示。为了统计词语彼此相邻出现的次数，然后利用这些计数来评估关联程度。给定的样本文本被分割成词元，并使用条件频率分布来统计它们的出现次数。

![](img/fbe3584684971afd5cb5957e1c909c5e_84_0.png)

图 (4). 关联程度。

# 程序：

```python
import numpy as np
import matplotlib.pyplot as plt
from wordcloud import WordCloud
text = "textmining"
x, y = np.ogrid[:300, :300]
mask = (x - 150) ** 2 + (y - 150) ** 2 > 130 ** 2
mask = 255 * mask.astype(int)
wc = WordCloud(background_color="white", repeat=True, mask=mask)
wc.generate(text)
plt.axis("off")
plt.imshow(wc, interpolation="bilinear")
plt.show()
```

### 输出

![](img/fbe3584684971afd5cb5957e1c909c5e_85_0.png)

词云是一种展示给定文本中重复出现最多的词语的方法。首先，提取文本文档，然后使用 matplotlib 库函数生成词云图像。参数 `bilinear` 使图像显示在屏幕上。在上面的例子中，取了“text mining”这个词，并在给定的样本文本上生成了词云。

## 程序

```python
import matplotlib.pyplot as plt
from wordcloud import WordCloud, STOPWORDS
text = 'this is to test text mining application'
def generate_wordcloud(text):
    wordcloud = WordCloud( width=800, height=400,
                          relative_scaling = 1.0,
                          stopwords = {'to', 'of'}).generate(text)
    fig = plt.figure(1, figsize=(8, 4))
    plt.axis('off')
    plt.imshow(wordcloud)
    plt.axis("off")
    plt.show()
generate_wordcloud(text)
```

### 输出

![](img/fbe3584684971afd5cb5957e1c909c5e_86_0.png)

可以将停用词应用于词云，为此，需要将停用词参数传递给词云函数（）。它们在创建词云时会移除所有停用词。

## 程序

```python
import wikipedia
result= wikipedia.page("MachineLearning")
final_result = result.content
result= wikipedia.summary("MachineLearning", sentences=5)
from wordcloud import WordCloud, STOPWORDS
import matplotlib.pyplot as plt
def plot_cloud(wordcloud):
    plt.figure(figsize=(10, 10))
    plt.imshow(wordcloud)
    plt.axis("off");
wordcloud = WordCloud(width = 500, height = 100,
                      background_color='yellow',
                      random_state=10).generate(final_result)
plot_cloud(wordcloud)
```

### 输出

![](img/fbe3584684971afd5cb5957e1c909c5e_87_0.png)

在这个例子中，我们使用维基百科内容来创建词云。要使用维基百科内容，你需要导入 Wikipedia 库。搜索函数用于检索页面内容。它返回维基百科页面的所有原始数据，然后使用 `wordcloud()` 函数创建词云。`background_color` 参数作为参数传递给词云，以将背景颜色应用于词云。

## 程序

```python
import os
from PIL import Image
import numpy as np
import matplotlib.pyplot as plt
from scipy.ndimage import gaussian_gradient_magnitude
from wordcloud import WordCloud, ImageColorGenerator
d = os.path.dirname(__file__)
    if "__file__" in locals() else os.getcwd()
text = open(os.path.join(d, 'mining.txt'),
            encoding="utf-8").read()
color = np.array(Image.open(os.path.join(d, "ap.png")))
color = color[::3, ::3]
mask = color.copy()
mask[mask.sum(axis=2) == 0] = 255
edges = np.mean([gaussian_gradient_magnitude(
    parrot_color[:, :, i] / 255., 2) for i in range(3)], axis=0)
mask[edges > .08] = 255
wc = WordCloud(max_words=2000, mask=mask,
               max_font_size=40, random_state=42, relative_scaling=0)
```

model1.similarity('alice', 'wonderland'))
print("Cosine similarity between 'project' " +
      "and 'machines' - CBOW : ",
      model1.similarity('alice', 'machines'))
model2 = gensim.models.Word2Vec(data, min_count = 1,
                                size = 100,window = 5, sg = 1)
print("Cosine similarity between 'project' " +
      "and 'eBooks' - Skip Gram : ",
      model2.similarity('project', 'wonderland'))
print("Cosine similarity between 'project' " +
      "and 'machines' - Skip Gram : ",
      model2.similarity('alice', 'machines'))
```

### 输出

```
Cosine similarity between 'project' and 'eBooks' - CBOW :  0.9993385
Cosine similarity between 'project' and 'machines' - CBOW :  0.9867607
Cosine similarity between 'project' and 'eBooks' - Skip Gram :  0.74022484
Cosine similarity between 'project' and 'machines' - Skip Gram :  0.79473364
Cosine similarity between 'project' and 'eBooks' - CBOW :  0.99900424
Cosine similarity between 'project' and 'machines' - CBOW :  0.9424606
Cosine similarity between 'project' and 'eBooks' - Skip Gram :  0.7574885
Cosine similarity between 'project' and 'machines' - Skip Gram :  0.8193089
```

通过读取文件 test.txt，将每个字符替换为空格，然后遍历文件 test.txt 中的每个句子。接着，创建连续词袋模型，并打印 project、eBooks 和 machines 之间的余弦相似度。之后，创建一个 Skip-gram 模型，并打印 project、eBooks 和 machines 之间的余弦相似度。输出显示了不同模型下词向量 project、eBooks 和 machines 之间的余弦相似度。

# 文档-词项矩阵

文档-词项矩阵是一个矩阵，其中文档标记为行，词语标记为列，元素是计数或通过 TF-IDF 计算的权重。

# 程序：

```python
import pandas as pd
from sklearn.feature_extraction.text import TfidfVectorizer
data1 = "we are going to implement a Term document matrix algorithm with Python"
data2 = "This is to test Term document matrix algorithm"
data3 = "Term document matrix"
df1 = pd.DataFrame({'Term': [data1], 'document': [data2], 'matrix': [data2]})
vectorizer = TfidfVectorizer()
doc_vec = vectorizer.fit_transform(df1.iloc[0])
df2 = pd.DataFrame(doc_vec.toarray().transpose(), index=vectorizer.get_feature_names())
df2.columns = df1.columns
print(df2)
```

### 输出

| | Term | document | matrix |
|---|---|---|---|
| algorithm | 0.212236 | 0.316634 | 0.316634 |
| are | 0.359347 | 0.000000 | 0.000000 |
| document | 0.212236 | 0.316634 | 0.316634 |
| going | 0.359347 | 0.000000 | 0.000000 |
| implement | 0.359347 | 0.000000 | 0.000000 |
| is | 0.000000 | 0.407724 | 0.407724 |
| matrix | 0.212236 | 0.316634 | 0.316634 |
| python | 0.359347 | 0.000000 | 0.000000 |
| term | 0.212236 | 0.316634 | 0.316634 |
| test | 0.000000 | 0.407724 | 0.407724 |
| this | 0.000000 | 0.407724 | 0.407724 |
| to | 0.212236 | 0.316634 | 0.316634 |
| we | 0.359347 | 0.000000 | 0.000000 |
| with | 0.359347 | 0.000000 | 0.000000 |

Tfidf Transformer 对出现次数矩阵应用 TF-IDF 归一化。Count vectorizer 对文档进行分词并统计词元的出现次数，并将它们作为矩阵返回。

### 输出

```python
wc.generate(text)
plt.imshow(wc)
image_colors = ImageColorGenerator(color)
wc.recolor(color_func=image_colors)
plt.figure(figsize=(10, 10))
plt.imshow(wc, interpolation="bilinear")
wc.to_file("new.png")
plt.figure(figsize=(10, 10))
```

![](img/fbe3584684971afd5cb5957e1c909c5e_88_0.png)

在上述程序中，使用了一张外部图像作为蒙版，这里使用安得拉邦地图作为外部图像，为词云赋予特定的形状。给定的文本存储在文件 `mining.txt` 中。文件中出现频率最高的单词被外部图像蒙版覆盖，即以安得拉邦地图的形式呈现。

## 结论

本章讨论了文本挖掘的基础知识以及使用NLP开源库编写Python程序的方法。通过详细的示例，解释了文本挖掘技术，如预处理、特征选择、特征提取和文本摘要。本章最后一节让读者了解如何绘制各种文本挖掘概念的图表。

## 参考文献

- [1] T. Jo, *Text mining*, *Studies in Big Data*. Springer International Publishing: Cham, 2019.
- [2] M. Bates, "Models of natural language understanding", *Proc. Natl. Acad. Sci. USA*, vol. 92, no. 22, pp. 9977-9982, 1995. [http://dx.doi.org/10.1073/pnas.92.22.9977] [PMID: 7479812]
- [3] U.H. Graneheim, and B. Lundman, "Qualitative content analysis in nursing research: concepts, procedures and measures to achieve trustworthiness", *Nurse Educ. Today*, vol. 24, no. 2, pp. 105-112, 2004. [http://dx.doi.org/10.1016/j.nedt.2003.10.001] [PMID: 14769454]
- [4] "General Python FAQ — Python 3.9.2 documentation", docs.python.org
- [5] S. Bird, E. Klein, and E. Loper, *Natural Language Processing with Python*. O'Reilly Media Inc, 2009.
- [6] "Software framework for topic modelling with large corpora", *Proc. LREC Workshop on New Challenges for NLP Frameworks*, 2010
- [7] "Data Collection and Analysis By Dr. Roger Sapsford", *Victor Jupp*, 1999.
- [8] Pyle, D., *Data Preparation for Data Mining*. Morgan Kaufmann Publishers: Los Altos, 1999.
- [9] G. James, D. Witten, T. Hastie, and R. Tibshirani, *An Introduction to Statistical Learning*. Springer, 2013, p. 204. [http://dx.doi.org/10.1007/978-1-4614-7138-7]
- [10] J. Brank, D. Mladenič, M. Grobelnik, H. Liu, D. Mladenič, P.A. Flach, G.C. Garriga, H. Toivonen, and H. Toivonen, "Feature Selection", In: *Encyclopedia of Machine Learning*., C. Sammut, G.I. Webb, Eds., Springer US: Boston, MA, 2011, pp. 402-406.
- [11] M.A. Kramer, "Nonlinear principal component analysis using autoassociative neural networks", *AIChE J.*, vol. 37, no. 2, pp. 233-243, 1991. [http://dx.doi.org/10.1002/aic.690370209]
- [12] A. Kratsios, and C. Hyndman, "NEU: A Meta-Algorithm for Universal UAP-Invariant Feature Representation", *J. Mach. Learn. Res.*, vol. 22, no. 92, pp. 1-51, 2021.
- [13] *Summarizing Conceptual Graphs for Automatic Summarization Task*. vol. 7735. Conceptual Structures for STEM Research and Education, 2013, pp. 245-253. S. Miranda-Jiménez, A. Gelbukh, and G. Sidorov, Lecture Notes in Computer Science [http://dx.doi.org/10.1007/978-3-642-35786-2_18]
- [14] Dayne Freitag, "Machine Learning for Information Extraction in Informal Domains",
- [15] J. Sivic, Efficient visual search of videos cast as text retrieval.(PDF). *IEEE Transactions on Pattern Analysis and Machine Intelligence*, Vol. 31, No. 4. IEEE, 2009, pp. 591-605. [http://dx.doi.org/10.1109/TPAMI.2008.111]
- [16] W.S. Cleveland, *Visualizing Data*. Hobart Press, 1993.
- [17] S. Evergreen, *Effective Data Visualization: The Right Chart for the Right Data*. Sage, 2016.

# 第5章

## Python中的文本分类

**摘要：** 文本分类是一种机器学习技术，它将一组预定义的标签分配给开放文本。文本分类器已被用于构建、组织和分类各种文本数据，从文档、文件、医学研究到整个网络。本章将向您介绍Python中的文本分类技术。此外，它还重点介绍了如何通过一个实时案例研究来训练一个监督学习模型以进行文本分类。

**关键词：** 决策树，KNN，朴素贝叶斯，支持向量机，文本分类。

## 5.1. 引言

文本分类是自然语言处理（NLP）在不同业务问题中广泛使用的方法或任务之一。文本分类旨在将文本档案自然地安排到至少一个分类类别中。文本分类的一些例子包括：

- 从社交媒体中理解个人情绪。
- 检测垃圾邮件和非垃圾邮件，
- 自动标记客户咨询，以及
- 将新闻故事分类到定义的主题中

如果读者是Python初学者，并希望成为一名数据科学家，本章将提供机器学习（ML）工具的全面回顾，并给予充足的时间。之后，我们将一起学习使用Python实现文本分类的逐步方法。

根据行业报告，只有21%的可用信息是以结构化形式存在的。信息正在不断产生，就像我们发推文、在WhatsApp、Twitter和其他平台上发消息一样。这些信息中的大部分以基于文本的形式存在，这是非常非结构化的。一些著名的例子包括——通过社交媒体发布的推文/帖子、用户对用户的聊天讨论、新闻、博客和文章、产品评论或服务评论，以及医疗保健行业中的患者记录。一些最新的进展包括聊天机器人和其他语音驱动的机器人。

然而，拥有高维数据，其中的数据除非经过处理（读取和查看）或由计算机化系统分析，否则无法直接访问。为了从文本数据中产生巨大而有意义的见解，有必要了解NLP的方法和原则。但事实上，文本挖掘的分类并非易事，因为它涉及许多挑战，例如选择正确的模型并适当调整超参数。

文本分类属于监督学习方法，因为标记的数据集包含带有标签的文本文档，并用于模型训练。简而言之，文本分类是NLP的传统方法之一。著名的例子包括检测电子邮件中的垃圾邮件、对特定主题的新闻进行分类、情感分类以及通过搜索引擎对页面进行关联。它被定义为一种系统地将文本对象（记录或句子）分类到适当类别中的方法。当数据量极其庞大时，它非常有用，特别是为了整理、信息过滤和有限的目的。一个典型的NLP分类器包含两个部分：（a）训练（b）预测，如下图（1）所示。首先，输入文本由可以评估的特征组成。

![](img/fbe3584684971afd5cb5957e1c909c5e_91_0.png)

**图（1）。** 自然语言编程。

## 5.2. 文本分类

机器学习的简单技术要求我们根据学习部分的先前观察进行分类。最初，我们提供带有标记标签文本的数据集，然后我们鼓励ML模型在输入数据上自行学习，这将为我们提供关于输入文本类别的更好有用的见解。图（2）展示了机器进行文本分类的示例表示。

![](img/fbe3584684971afd5cb5957e1c909c5e_92_0.png)

**图（2）。** 机器进行文本分类的示例表示。

例如，如果我们举一个简单短语“今天可能会下雨”的例子。在这个例子中，文本分类器将这个短语作为输入，执行内容分析，然后它将分配相应的标签，比如“下雨”和“今天”。文本分类的一般工作流程可以在图（3）中观察到。

![](img/fbe3584684971afd5cb5957e1c909c5e_92_1.png)

**图（3）。** 文本分类的一般工作流程。

我们可以通过手动或自动的方式进行文本分类。在手动文本分类中，由人工标注员执行操作，由人解读内容实质并进行相应归类。这种方法能产生更好的结果，但成本高昂且耗时。因此，计算机科学家尝试利用机器学习算法来整合自主文本分类技术。

如前所述，自动分类技术可以应用不同的计算技术，包括自然语言处理、机器学习和其他人工智能模型，以实现快速、更准确且低成本的文本分类。文本分类技术有多种方式，但都属于以下三种系统类型：

- a. 基于机器学习的系统
- b. 混合系统
- c. 基于规则的系统

在本章中，我们只能专注于基于机器学习的文本分类系统，其余两种系统不在本文讨论范围内。

## 5.3. 基于机器学习的文本分类

基于机器学习的文本分类技术，不是依赖于人工创建的规则，而是根据先前的观察来学习如何进行分类。

通过利用预标记的模型作为训练数据集，机器学习算法可以学习文本片段之间的各种关系，这些关系以标签的形式作为特定输入（即文本数据）的预期输出。标签是任何给定文本可能归属的预定义特征或类别。

### 分步解释

- *数据集准备*：在此步骤中，我们处理给定的数据集并进行初步的数据预处理。随后，数据将被分割用于训练和验证目的。
- *特征提取*：特征提取也称为特征工程，即将原始数据集转换为将在机器学习模型中使用的平滑特征。此外，特征工程还包括从旧数据集中开发新特征的过程。

在使用训练好的基于机器学习的自然语言处理分类器之前，所有特征都必须转换为称为向量的数值表示。一种常用的方法是词袋模型，其中每个向量表示在预定义目录中的词频。

例如，考虑一篇基于不同主题（如政治、事故和商业）的新闻文章。当我们提供这些文本文档时，机器学习模型会根据给定的三个具有不同词频的标签对这些文本数据进行分类（图 4A）。

一旦它用足够的训练样本测试准备好，机器学习模型就可以开始做出足够准确的预测（图 4B）。使用类似的特征提取器将隐藏内容转换为包含集合，这些集合可以被输入到分类模型中，以获得诸如体育、政治等标签的预测。

![图 (4A). 使用给定文本进行模型训练。](img/fbe3584684971afd5cb5957e1c909c5e_94_0.png)

### B) 预测

![图 (4B). 使用机器进行文本预测。](img/fbe3584684971afd5cb5957e1c909c5e_94_1.png)

基于机器学习系统的文本分类，在复杂的自然语言处理分类查询中，其准确率可以高于人工规则系统。基于机器学习的分类器易于维护，并且我们总是可以标记新的样本来学习新任务。

## 5.4. 文本挖掘的应用

文本分类在实时应用中有广泛的用途，以下列举其中一些：

- 电子邮件垃圾邮件检测
- 社交媒体评论的情感分析
- 谷歌翻译应用
- 基于内容的文本标注

### 5.4.1. 电子邮件垃圾邮件检测

如今，被称为垃圾邮件的不受欢迎的高商业邮件已成为网络上的一个巨大问题。发送垃圾邮件的人被称为垃圾邮件发送者。特定的个人从不同来源、病毒和聊天室收集电子邮件地址 [1]。垃圾邮件阻碍用户充分利用时间、网络带宽和存储容量。

通过计算机网络发送的大量垃圾邮件，有效影响了电子邮件服务器的内存、通信带宽、用户时间和计算机处理能力。垃圾邮件的威胁逐年上升，占全球所有电子邮件流量的 77% 以上。收到未请求垃圾邮件的用户会觉得这非常烦人。

用于过滤垃圾邮件的两种常用方法是机器学习和知识工程。在知识工程中，使用一组规则将电子邮件分类为垃圾邮件或正常邮件。使用过滤器的用户或指定特定基于规则的垃圾邮件过滤工具的软件公司必须制定一组规则。使用这种方法不能保证产生有效的结果，因为需要不断更新规则。这可能导致时间浪费，特别是对于未知用户来说并不合适。

基于机器学习的文本分类方法已被证明比知识工程方法更有效。不需要展示标准，而是提供大量预先收集的电子邮件消息作为准备好的样本。然后使用特定的机器学习算法从这些电子邮件消息中学习分类规则。

已经对基于机器学习的分类过程进行了许多研究，其中大量的算法正被应用于过滤电子邮件垃圾邮件的领域 [2]。用于电子邮件垃圾邮件检测的一些示例包括朴素贝叶斯、K-近邻、随机森林、支持向量机、深度学习技术和神经网络。这些算法的详细描述将在下一节中给出。

### 5.4.2. 社交媒体评论

像 Twitter 这样的社交媒体网站允许企业与客户互动。然而，Twitter 上有如此多的信息，品牌可能难以关注可能损害其业务的特定细节。

情感分析是识别和分类文本信息中的情感数据。这可能是关于特定主题或所包含项目的观点、判断或倾向。最常见的极性标注形式是将给定文本分类为负面、正面或中性。在这种情况下，使用情感分析的文本分类可以自动监控网络媒体平台上讨论中的用户情绪，这已成为社交媒体中的一个关键工具。

### 5.4.3. 谷歌翻译

谷歌允许网站提供商通过在其网站上展示广告来赚钱。谷歌会根据发布者的内容或受众投放有针对性的广告。具体来说，基于上下文的定位利用关键词分析和词频来确定内容主题，并将谷歌广告与每个页面精确匹配。这项特定任务将网页分类为文本分类，并且这是为多种语言的页面完成的，将其归类为许多类别，如体育、健康、旅行等。

谷歌构建具有高精度（预测分类准确）和高召回率（所有重要类别都被预测）的文本分类器非常重要。持续改进文本分类对谷歌至关重要，因为它对发布商和广告商有巨大的积极影响，并且能改善用户体验。

由于分类与语言无关，一种获取不同语言训练数据的方法是利用谷歌的机器翻译将一种语言（例如英语）的训练数据转换为另一种语言的训练数据。

### 5.4.4. 基于内容的文本标注

通常，文本分类器是根据标记的训练样本构建的。标注通常由人工专家（或用户）手动完成，这是一个劳动密集且耗时的过程。在过去的十年里，数据科学家一直在研究半监督算法的不同形式，以了解如何减少人工标注的价值。

## 5.5. 分类算法

文本分类可以在不同的网络中广泛研究，例如数据库、数据挖掘、机器学习和数据检索，并应用于不同领域的某些应用，包括健康诊断、图像处理、文档安排等。文本分类的目标是将预定义的类别分配给文本报告 [3]。分类问题可以定义如下。

如果我们有一组训练文档集 T= {t1, t2, t3, ..........., tn}，每个单独的文档 ti 被标记为来自集合 L= {l1, l2, ........., ln} 的 ℓi。寻找文本分类器（分类模型）z 的目标是

Z: T -> L z(t)= ℓ

它可以将正确的类别名称分配给新的测试文档 t。如果标签被明确分配给测试实例，或者如果可能性值被分配给测试实例，则称为硬分类。不同的分类类型允许将不同的标签分配给测试实例。关于不同分类方法的广泛概述，请参见。Yang *等人* 评估了不同类型的文本分类算法 [4]。

许多分类算法已经在不同的编程框架中实现并公开可用，例如 Mallet [5]、BOW 工具 [6] 和 WEKA4。为了评估

在分类算法中，我们会预留一部分已标记的记录（测试集）。在使用训练集准备好分类器后，我们将测试集进行分组，比较评估的名称与实际标签，并衡量模型性能。

正确分类的文档占总文档数的比例被称为准确率[7]。文本排序的常规评估指标包括准确率、召回率和F-1分数。Charu等人[8]将这些指标描述如下：准确率是识别出的正例中正确示例所占的小部分。召回率是所有正例中正确案例的比例。此外，F-1分数是召回率和准确率的数学平均值。其数学表达式为：

$$F1 = 2 * \frac{Precision * recall}{Precision + recall}$$

在文本分类中，有许多算法可用于区分给定文档中的文本。本节将进一步解释其中一些算法。

## 5.5.1 朴素贝叶斯（NB）分类器

朴素贝叶斯分类过程是一种监督机器学习算法，它依赖于应用贝叶斯理论，并基于朴素假设，即在给定类变量值的情况下，自主特征对之间是相互独立的。贝叶斯理论通过特征向量y1到yn表达了类变量x与给定关系：

$$P(x|y1, ..., yn) = \frac{P(x) P(y1, ..., yn/x)}{P(y1, ..., yn)}$$

通过应用朴素独立条件：

$$p(yi|x, y1, ..., yi - 1, yi + 1, ..., yn) = p(yi|x)$$

对于所有i值，上述方程可以简化为：

$$P(x | y1, ..., yn) = \frac{P(x) \prod_{i=1}^{n} P(yi|x)}{P(y1, ..., yn)}$$

因为对于任何给定的输入，P (y₁, ..., yₙ) 是常数，因此我们可以应用以下分类规则：

$$P(x \mid y_1, \dots, y_n) \propto P(x) \prod_{i=1}^{n} P(y_i \mid x)$$
$$\Downarrow$$
$$\hat{x} = \arg \max_{x} P(x) \prod_{i=1}^{n} P(y_i \mid x)$$

此外，我们也可以应用最大后验概率（MAP）估计来评估P (x) 和P (yi | x)；前者是训练数据集中x类的出现频率。朴素贝叶斯文本分类器的主要区别可能在于对P (yi | x) 分布的假设。

然而，由于其简单的假设，朴素贝叶斯分类器在一些实际情况下表现良好，广泛应用于文档分类和垃圾邮件过滤。它们需要少量的训练信息来估计重要特征。

与更复杂的技术相比，朴素贝叶斯学习器和分类器的训练速度可能非常快。类条件项分布的解耦意味着每个特征都可以作为一维分布独立评估。因此，它有助于缓解维度灾难带来的问题。

在文本分类中，通常有两种模型用于NB分类[9]。这两种模型的目标都是根据文档词的分布来追踪一个类的后验概率。这两种模型的区别在于，一种模型考虑词的频率，而另一种则不考虑。

- **多元伯努利模型**

在此模型中，文本文档由二元向量特征表示，这些特征指示文档中单词的存在与否。因此，词的频率被忽略。

- **多项式模型**

我们通过用词袋表示文档来捕获文档中单词（术语）的频率。多项式模型的各种变体已在[10 - 12]中提出。

朴素贝叶斯的优点是训练时间短，所需训练数据少，内存消耗低，CPU使用率低。另一方面，尽管朴素贝叶斯（NB）以良好的分类能力而闻名，但它也以较差的概率估计而著称。因此，来自 *predict_proba* 的概率结果不能过于当真。关于此分类器的更多文献可在[13]中找到。

## 案例研究：使用朴素贝叶斯进行文本分类

### 电影评论分类数据集

我们通过一个实际例子来学习如何将这种朴素贝叶斯分类器应用于文本分类，进而进行文本预测。为此，我们考虑一个真实的数据集示例，该数据集呈现电影评论是负面还是正面。最初，我们训练一个机器学习模型，该模型根据观众评论预测电影评论。这个例子是一个通用的案例研究，用于进行带有情感分析的文本分类，其中关于特定实体的不同情感被分类为不同的类别。

本工作使用的数据集从[14]下载。该数据集包含2000个文本文档，其中50%包含正面评论，另外50%包含负面评论。有关此数据集的更多详细信息可从[15, 16]中找到。

### 步骤1：导入库

下载数据集后，我们评估不同电影的用户情感预测。为了执行这些任务，我们引入了Python的Scikit-learn机器学习库来进行模型训练以完成文本分类。

让我们考虑一个评论语句，将句子分类为正面或负面。这里有两个二元类别：正面（1）和负面（0）。我们可以用给定的训练集训练NB分类器，从而自动对新句子进行分类。首先，我们需要导入库。

```python
# importing libraries
import numpy as np
import re
import nltk
nltk.download('wordnet')
from sklearn.datasets import load_files
nltk.download('stopwords')
import pickle
from nltk.corpus import stopwords
```

[nltk_data] Downloading package wordnet to
[nltk_data]    C:\Users\Utente\AppData\Roaming\nltk_data...
[nltk_data]   Package wordnet is already up-to-date!
[nltk_data] Downloading package stopwords to
[nltk_data]    C:\Users\Utente\AppData\Roaming\nltk_data...
[nltk_data]   Package stopwords is already up-to-date!

### 步骤2：导入数据集

导入库后，我们将数据集上传到Jupyter Notebook应用程序中，通过sklearn_dataset的 *load_files* 函数进行可视化，该函数名为 *load_files*，它会自动将给定的数据集分类为目标集和数据。在此模型中，我们将数据集传递给txt_sentoken目录。load_files可以将txt_sentoken组织器内的每个文件夹视为一个类别，文件夹内的所有报告都将被归入其对应的分类。

```python
# uploading data file
movie_data = load_files(r"E:\txt_sentoken")
X, y = movie_data.data, movie_data.target
```

### 步骤3：文本预处理

导入数据集后，我们需要进行文本预处理。这些文本可能包含数字、特殊字符和符号。

```python
# data preprocessing techniques
documents = []

from nltk.stem import WordNetLemmatizer

stemmer = WordNetLemmatizer()

for sen in range(0, len(X)):
    # Remove all the special characters
    document = re.sub(r'\W', ' ', str(X[sen]))

    # remove all single characters
    document = re.sub(r'\s+[a-zA-Z]\s+', ' ', document)
```

在此示例中，使用正则表达式来处理不同的预处理技术。我们首先移除所有非单词字符，如数字、特殊字符等。

然后，我们删除所有单个字符。例如，当我们从David's中移除撇号并用空格替换时，它会变成David和一个没有意义的单个字符s。为了移除这些单个字符，我们使用 \s+[a-zA-Z]\s+ 正则表达式，它可以将所有两侧有空格的单个字符替换为一个空格。

```python
# Remove single characters from the start
document = re.sub(r'\^[a-zA-Z]\s+', ' ', document)

# Substituting multiple spaces with single space
document = re.sub(r'\s+', ' ', document, flags=re.I)

# Removing prefixed 'b'
document = re.sub(r'^b\s+', '', document)

# Converting to Lowercase
document = document.lower()

# Lemmatization
document = document.split()

document = [stemmer.lemmatize(word) for word in document]
document = ' '.join(document)

documents.append(document)
```

之后，可以进行词形还原。在此过程中，单词可以被还原为词根参考结构。例如，canines 被转换为 canine。进行词形还原是为了避免创建语义上几乎相同但语音上不同的词元。例如，我们不需要两个语义上等价的、名为 feline 和 felines 的不同特征，因此，我们执行词形还原。

## 步骤 4：通过定义分类参数将文本转换为数字

与人类不同，机器无法理解原始数据。机器只能识别数字。特别是，实际的方法，例如机器学习，只能处理数字。因此，我们需要将文本转换为数字。

存在多种将文本转换为相应数字格式的方法。词袋模型和词嵌入模型是两种最常用的方法。

```python
# define classification parameters
```

```python
from sklearn.feature_extraction.text import CountVectorizer
vectorizer = CountVectorizer(max_features=1000, min_df=10, max_df=0.9, stop_words=stopwords.words('english'))
X = vectorizer.fit_transform(documents).toarray()
```

上述内容使用了来自 `sklearn.feature_extraction.text` 库的 `CountVectorizer` 类。主要参数是 `max_features`，设置为 1000。下一个参数是 `min_df`，设置为 10。同样，`max_df` 特征设置为 0.9；其中该值对应其比率。这里 0.9 意味着我们只想包含那些在相关文档中出现频率不超过 90% 的单词。

*CountVectorizer* 类的 `fit_transform` 函数将文档文本转换为相应的数学特征。

如前所述，词袋方法在将文本转换为数字方面非常有效。TFIDF 通过逆文档频率来增加单词的词频。TF 代表词频，而 IDF 代表逆文档频率。计算 TF 和 IDF 的公式表示如下。

TF = \frac{\text{单词出现次数}}{\text{文档总词数}}

IDF = \text{Log} \left( \frac{\text{文档总数}}{\text{包含该单词的文档数}} \right)

对于每个单词，如果在特定文档中该单词的出现频率较高，而在其他所有文档中较低，则该单词在该特定文档中的 TFIDF 值就较高。要将通过词袋模型获得的值转换为 TFIDF 值，可以通过以下文本实现。

```python
from sklearn.feature_extraction.text import TfidfTransformer
tfidfconverter = TfidfTransformer()
X = tfidfconverter.fit_transform(X).toarray()
```

无需先将文档转换为词袋特征组，我们可以直接使用以下脚本将文本文档转换为 TFIDF 特征。

```python
from sklearn.feature_extraction.text import TfidfVectorizer
tfidfconverter = TfidfVectorizer(max_features=1000, min_df=10, max_df=0.9, stop_words=stopwords.words('english'))
X = tfidfconverter.fit_transform(documents).toarray()
```

## 步骤 5：训练和测试数据集

与任何监督机器学习算法一样，我们需要将数据集拆分为训练集和测试集。为此，我们使用来自默认库 `sklearn.model_selection` 的 `train_test_split` 函数。下面的脚本提到我们使用了 20% 的数据集进行测试，80% 用于训练。

```python
# splitting given text dataset into train and test
```

```python
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=0)
```

## 步骤 6：模型训练和情感预测

一旦数据集准备好用于训练，就可以通过从 `sklearn.naive_bayes` 库导入 `GaussianNB` 来开始模型训练，如下脚本所示。

```python
# import naive bayes algorithms
```

```python
from sklearn.naive_bayes import GaussianNB
```

`fit` 方法用于训练模型，我们需要向该方法传递训练数据和目标训练集。

```python
classifier = GaussianNB()
classifier.fit(X_train, y_train)
```

```
GaussianNB(priors=None, var_smoothing=1e-09)
```

最后，为了预测给定测试数据集中每个文档的情感，我们使用下面引用的 `NaïveBayesClassifier` 类的 `predict` 方法。

```python
y_pred = classifier.predict(X_test)
```

## 步骤 7：模型评估

模型的性能通过验证其参数来评估，例如 *precision*、*accuracy*、*recall*、*f-score* 等。所有这些参数都是基于 *confusion matrix* 的构建来评估的。为此，我们可以使用来自 *sklearn_metrics* 库的 `confusion_matrix`、`classification_report` 和 `accuracy_score` 工具。这可以通过以下命令执行。

```python
from sklearn.metrics import classification_report, confusion_matrix, accuracy_score

print(confusion_matrix(y_test,y_pred))
print(classification_report(y_test,y_pred))
print(accuracy_score(y_test, y_pred))
```

上述命令的输出如下所示

```
[[60 32]
 [17 52]]
```

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0 | 0.78 | 0.65 | 0.71 | 92 |
| 1 | 0.62 | 0.75 | 0.68 | 69 |
| accuracy | | | 0.70 | 161 |
| macro avg | 0.70 | 0.70 | 0.69 | 161 |
| weighted avg | 0.71 | 0.70 | 0.70 | 161 |

0.6956521739130435

从上表可以看出，朴素模型在文档分类准确率方面达到了 69.56%，考虑到 *CountVectorizer* 和我们的朴素贝叶斯算法的所有参数都是随机选择的，这个结果是可以接受的。

## 步骤 8：模型保存和加载

执行上述脚本时，模型在不到五秒的时间内完成，因为在这个例子中我们使用了较少的数据，只有 1000 个文档。其中 80%（800 个）仅用于模型训练。但在实际应用中，可能会出现超过一百万个文档。对于这种情况，模型可能需要数小时甚至数天才能完成分类。为了不丢失你的工作，我们需要保存工作。为了保存模型，我们在 Python 中使用 `pickle` 对象，并使用给定的脚本。

```python
with open('text_classifier', 'wb') as picklefile:
        pickle.dump(classifier,picklefile)
```

如果我们查看上面的脚本，函数 `text_classifier` 文件在 Python 目录中，这意味着我们已经成功保存了模型，并且可以在没有训练的情况下执行预测。要加载已保存的模型，使用以下脚本。

```python
with open('text_classifier', 'rb') as training_model:
    model = pickle.load(training_model)
```

因此，我们的模型已加载并保存为 `model` 变量。

## 步骤 9：文本预测

在步骤 7 中，我们训练了用于文本分类的模型。类似地，我们也可以通过以下脚本执行文本预测。

```python
y_pred2 = model.predict(X_test)

print(confusion_matrix(y_test, y_pred2))
print(classification_report(y_test, y_pred2))
print(accuracy_score(y_test, y_pred2))
```

上述脚本的输出可以显示为

```
[[60 32]
 [17 52]]

              precision    recall  f1-score   support

           0       0.78      0.65      0.71        92
           1       0.62      0.75      0.68        69

    accuracy                           0.70       161
   macro avg       0.70      0.70      0.69       161
weighted avg       0.71      0.70      0.70       161

0.6956521739130435
```

分类和预测的输出结果相同，这证明我们成功地保存和加载了模型。然而，对于二元分类的不平衡数据集，模型性能不能仅由准确率决定。为此，我们添加了一个额外的参数，称为受试者工作特征曲线下面积（AU-ROC）值。要执行此操作，我们需要从 `sklearn.metrics` 库导入 `roc_curve` 工具。执行这些功能的脚本如下所述。

```python
from sklearn.metrics import roc_curve
from sklearn.metrics import roc_auc_score
import matplotlib.pyplot as plt
```

导入库后，我们需要定义 roc 曲线的绘图指标，例如 x 轴上的假阳性率（fpr）和 y 轴上的真阳性率（tpr）。我们还可以为标签指定线条颜色，这里我们提到橙色，阈值线标记为深蓝色。执行此操作的脚本如下

```python
def plot_roc_curve(fpr, tpr):
    plt.plot(fpr, tpr, color='orange', label='ROC')
    plt.plot([0, 1], [0, 1], color='darkblue', linestyle='--')
    plt.xlabel('False Positive Rate')
    plt.ylabel('True Positive Rate')
    plt.title('Receiver Operating Characteristic (ROC) Curve')
    plt.legend()
    plt.show()
```

```python
auc = roc_auc_score(y_test, y_pred2)
print('AUC: %.2f' % auc)
```

AUC: 0.70

AUC 值的结果记录为 0.7，可以说在二元分类研究中取得了较好的分类效果。

要绘制 AUROC 曲线，必须应用下面提到的脚本，并且可以观察到具有 70% 分类率的输出曲线。

```python
fpr, tpr, thresholds = roc_curve(y_test, y_pred2)
```

```python
plot_roc_curve(fpr, tpr)
```

## 5.5.2. 决策树分类器

决策树本质上是训练实例的渐进式树结构[17]，其中利用对属性值的假设来逐步隔离信息。归根结底，决策树根据在每个节点或分支上定义的一组测试，递归地将训练数据集划分为更小的部分。每个树节点都是训练样本的一个测试属性，每个分支都是根据其中一个属性值从树节点派生出来的。

一个示例的分类过程从根节点开始，通过该分支进行属性测试，并根据给定案例中的属性值向下遍历树分支。此外，这个过程会递归地重复进行。

对于文本数据，决策树节点上的条件通常根据文档文本中的术语来定义。例如，父节点可以根据文本文档中特定术语的存在与否，被划分为其子节点（子节点）。更多关于决策树的文献可以从[17 - 20]中获取。

决策树算法可以与提升技术结合使用。提升方法可以提高决策树的性能[21]。

如果我们考虑一个文本文档的例子，它发布于2020年，但我们的模型声称它发布于2016年。在这种情况下，我们如何证明我们的决策树模型是准确的？因此，决策树的准确性是用均方误差（MSE）值来定义的，这个值在直观衡量上并不十分明显。

为了生成一个简单的值，让我们找出β，即为以下准确性方程设定的年度容差。

$$\Delta (y \text{ predicted}) = \begin{cases} 1, & \text{if } |y \text{ predicted} - y \text{ actual}| < \beta ; \ 0, & \text{otherwise} \end{cases}$$

简单来说，如果模型在β年内预测准确，我们就称其为准确模型，否则称之为不准确模型。与朴素贝叶斯算法类似，这里我们可以应用决策树算法，并遵循上一节中执行的类似步骤。

## 案例研究：使用决策树算法进行文本分类

在本案例研究中，我们使用了与朴素贝叶斯分类中提到的类似数据集。使用决策树执行分类步骤的脚本直到第5步都是相同的。

### 步骤1：导入所需库

```
[i]: import numpy as np
import re
import nltk
nltk.download('wordnet')
from sklearn.datasets import load_files
nltk.download('stopwords')
import pickle
from nltk.corpus import stopwords
```

```
[nltk_data] Downloading package wordnet to
[nltk_data]    C:\Users\Utente\AppData\Roaming\nltk_data...
[nltk_data]   Package wordnet is already up-to-date!
[nltk_data] Downloading package stopwords to
[nltk_data]    C:\Users\Utente\AppData\Roaming\nltk_data...
[nltk_data]   Package stopwords is already up-to-date!
```

### 步骤2：上传数据集

```
[2]: movie_data = load_files(r"E:\txt_sentoken")
X, y = movie_data.data, movie_data.target
```

### 步骤3：执行数据预处理技术

```
[3]: documents = []

from nltk.stem import WordNetLemmatizer

stemmer = WordNetLemmatizer()

for sen in range(0, len(X)):
    # Remove all the special characters
    document = re.sub(r'\W', ' ', str(X[sen]))

    # remove all single characters
    document = re.sub(r'\s+[a-zA-Z]\s+', ' ', document)

    # Remove single characters from the start
    document = re.sub(r'^[a-zA-Z]\s+', ' ', document)

    # Substituting multiple spaces with single space
    document = re.sub(r'\s+', ' ', document, flags=re.I)

    # Removing prefixed 'b'
    document = re.sub(r'^b\s+', '', document)

    # Converting to Lowercase
    document = document.lower()

    # Lemmatization
    document = document.split()

    document = [stemmer.lemmatize(word) for word in document]
    document = ' '.join(document)

    documents.append(document)
```

### 步骤4：定义最大特征数和向量化矩阵

```
[4]: from sklearn.feature_extraction.text import CountVectorizer
vectorizer = CountVectorizer(max_features=1000, min_df=10, max_df=0.9,
    stop_words=stopwords.words('english'))
X = vectorizer.fit_transform(documents).toarray()
```

```
[5]: from sklearn.feature_extraction.text import TfidfTransformer
tfidfconverter = TfidfTransformer()
X = tfidfconverter.fit_transform(X).toarray()
```

```
[6]: from sklearn.feature_extraction.text import TfidfVectorizer
tfidfconverter = TfidfVectorizer(max_features=1000, min_df=10, max_df=0.9,
    stop_words=stopwords.words('english'))
X = tfidfconverter.fit_transform(documents).toarray()
```

### 步骤5：为训练和测试目的划分数据

```
[7]: from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2,
    random_state=0)
```

### 步骤6：导入具有不同估计器的随机森林分类器

执行上述步骤后，可以通过从*sklearn.ensemble*库导入*RandomForestClassifier*来进行模型训练。定义了多个随机树（此处为2），并使用fit方法执行模型训练，该方法需要同时传入训练数据和目标训练集。执行这些条件的脚本定义如下。

```
[8]: from sklearn.ensemble import RandomForestClassifier
classifier = RandomForestClassifier(n_estimators=2, random_state=0)
classifier.fit(X_train, y_train)
```

上述脚本的输出结果为

```
[8]: RandomForestClassifier(bootstrap=True, class_weight=None, criterion='gini',
            max_depth=None, max_features='auto', max_leaf_nodes=None,
            min_impurity_decrease=0.0, min_impurity_split=None,
            min_samples_leaf=1, min_samples_split=2,
            min_weight_fraction_leaf=0.0, n_estimators=2,
            n_jobs=None, oob_score=False, random_state=0, verbose=0,
            warm_start=False)
```

### 步骤7：模型评估

与朴素贝叶斯分类器中执行的步骤类似，为了获得模型性能，下面提到了输入脚本和相应的输出。

```
[9]: y_pred = classifier.predict(X_test)
```

```
[10]: from sklearn.metrics import classification_report, confusion_matrix, accuracy_score

print(confusion_matrix(y_test,y_pred))
print(classification_report(y_test,y_pred))
print(accuracy_score(y_test, y_pred))
```

```
[[78 14]
 [45 24]]

              precision    recall  f1-score   support

           0       0.63      0.85      0.73        92
           1       0.63      0.35      0.45        69

    accuracy                           0.63       161
   macro avg       0.63      0.60      0.59       161
weighted avg       0.63      0.63      0.61       161

0.6335403726708074
```

从上表可以看出，随机森林模型以63.35%的准确率执行了文档分类，该准确率相对低于朴素贝叶斯算法。

### 步骤8：模型保存与加载

模型保存、加载以及预测输出的命令如下所示

```
[11]: with open('text_classifier', 'wb') as picklefile:
    pickle.dump(classifier,picklefile)
```

```
[12]: with open('text_classifier', 'rb') as training_model:
    model = pickle.load(training_model)
```

```
[ ]: # text prediction
```

```
[13]: y_pred2 = model.predict(X_test)

print(confusion_matrix(y_test, y_pred2))
print(classification_report(y_test, y_pred2))
print(accuracy_score(y_test, y_pred2))
```

```
[[78 14]
 [45 24]]
```

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| 0 | 0.63 | 0.85 | 0.73 | 92 |
| 1 | 0.63 | 0.35 | 0.45 | 69 |
| accuracy | | | 0.63 | 161 |
| macro avg | 0.63 | 0.60 | 0.59 | 161 |
| weighted avg | 0.63 | 0.63 | 0.61 | 161 |

```
0.6335403726708074
```

### 步骤9：绘制ROC曲线

## 5.5.3. 最近邻分类器

这类分类器是基于邻域的分类器，使用基于距离的度量进行分类。其核心思想是，属于同一类别的文本文档，基于相似的度量，更可能彼此相似或接近。文本文档的分组是从训练数据集中相似文档的已标记类别中得出的。

如果我们考虑训练数据集中的k个最近邻，这种方法被称为k近邻（KNN）分类，这k个邻居中最常见的类别被报告为标记类别。

我们将在后续章节中学习如何使用Python进行文本分组的KNN算法。KNN模型用于在测试数据中找到K个最匹配的项，然后利用最近匹配项的标签进行预测。两个最近匹配项之间的距离可以通过多种方式找到。其中，欧几里得距离（直线距离）是最常用的方法。

欧几里得距离通过下面给出的公式计算

![](img/fbe3584684971afd5cb5957e1c909c5e_116_0.png)

其中x,y是欧几里得n空间中的两个点

y_i, x_i是欧几里得向量，从初始点（空间原点）出发

n = n空间

- 通常，邻居共享相同类型的行为和特征，这就是为什么可以将它们视为属于同一组。
- 这是使用简单监督学习算法进行分类的基本思想。
- 目前，对于KNN算法中的K，我们研究未知数据中的K-最近邻，我们将这些数据分类并标记到在这些K邻居中出现最多的组中。
- 对于K=1，未标记或未知的数据将被赋予其最近邻的类别。
- 我们需要选择一个实际可行且不太大的K值（因为它会预测给定数据样本中的多数类）或一个非常小的值。

## KNN在文本分类中如何工作

文本分类的主要问题是它们是字符和单词的组合。我们需要这些单词的数值表示，以便将它们保存到我们的K-NN模型中，以评估距离并进行预测。

进行这种数值表示的一种方法是使用带有t<sub>f</sub> - id<sub>f</sub>（词频-逆文档频率）的词袋模型

例如，如果我们的文本数据集可以用表1中所示的特征向量形式表示。

表1. 特征向量。

| ID | 类别 | 单词 1 | 单词 2 | 单词 3 |
|---|---|---|---|---|
| 1 | 1 | 1 | 4 | 1 |
| 2 | 0 | 3 | 3 | 0 |
| 3 | 0 | 2 | 0 | 2 |
| 4 | 0 | 1 | 1 | 4 |
| 5 | 1 | 0 | 2 | 2 |

在上表中，我们有未标记文本数据的特征向量，并且已经从给定数据集的特征向量计算了距离。从中，将选择K个最近的向量，并且可以将高频类别标记给未标记的信息。

## KNN的有用信息

在K-NN中，我们需要根据验证集调整K边界。K的值将简化类别之间的边界。因此，K值可以取为$\sqrt{n}$；其中n = 信息样本的数量。

与KNN相比，朴素贝叶斯在速度分类方面更有效，因为它在实时中具有条件独立性，并且通过近似获得更好的解决方案。

每次需要考虑为昂贵预测时，每个数据集的距离计算开销。因此，大多数研究人员不建议在实时预测类别中使用K-NN。

K-NN对于相对较小的数据集是关键。此外，我们应该将所有特征缩放到标准化度量，因为我们不希望一个特征的单位对另一个特征的单位产生根本性影响。

## 案例研究：使用KNN进行文本分类

在案例研究中，我们使用了朴素贝叶斯分类中提到的类似数据集。使用决策树执行分类步骤的脚本直到第5步都是相同的。

### 步骤1：导入所需库

```python
import numpy as np
import re
import nltk
nltk.download('wordnet')
from sklearn.datasets import load_files
nltk.download('stopwords')
import pickle
from nltk.corpus import stopwords
```

```
[nltk_data] Downloading package wordnet to
[nltk_data]     C:\Users\Utente\AppData\Roaming\nltk_data...
[nltk_data]   Package wordnet is already up-to-date!
[nltk_data] Downloading package stopwords to
[nltk_data]     C:\Users\Utente\AppData\Roaming\nltk_data...
[nltk_data]   Package stopwords is already up-to-date!
```

### 步骤2：上传数据集

```python
movie_data = load_files(r"E:\txt_sentoken")
X, y = movie_data.data, movie_data.target
```

### 步骤3：执行数据预处理技术

```python
documents = []

from nltk.stem import WordNetLemmatizer

stemmer = WordNetLemmatizer()

for sen in range(0, len(X)):
    # Remove all the special characters
    document = re.sub(r'\W', ' ', str(X[sen]))

    # remove all single characters
    document = re.sub(r'\s+[a-zA-Z]\s+', ' ', document)

    # Remove single characters from the start
    document = re.sub(r'\^[a-zA-Z]\s+', ' ', document)

    # Substituting multiple spaces with single space
    document = re.sub(r'\s+', ' ', document, flags=re.I)

    # Removing prefixed 'b'
    document = re.sub(r'^b\s+', '', document)

    # Converting to Lowercase
    document = document.lower()

    # Lemmatization
    document = document.split()

    document = [stemmer.lemmatize(word) for word in document]
    document = ' '.join(document)

    documents.append(document)
```

### 步骤4：定义最大特征数和向量化矩阵

```python
from sklearn.feature_extraction.text import CountVectorizer
vectorizer = CountVectorizer(max_features=1000, min_df=10, max_df=0.9,
    stop_words=stopwords.words('english'))
X = vectorizer.fit_transform(documents).toarray()
```

```python
from sklearn.feature_extraction.text import TfidfTransformer
tfidfconverter = TfidfTransformer()
X = tfidfconverter.fit_transform(X).toarray()
```

```python
from sklearn.feature_extraction.text import TfidfVectorizer
tfidfconverter = TfidfVectorizer(max_features=1000, min_df=10, max_df=0.9,
    stop_words=stopwords.words('english'))
X = tfidfconverter.fit_transform(documents).toarray()
```

### 步骤5：用于训练和测试目的的数据拆分

```python
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2,
    random_state=0)
```

### 步骤6：导入具有不同估计器的KNN

与上述分类器类似，KNeighboursClassifier是从sklearn.neighbours库中导入的。在此设置中，我们将K值保持为2并将其固定为均匀分布。应用fit方法执行模型训练，并且需要将训练数据和目标训练集传递给此方法。执行这些操作的脚本如下所述。

```python
from sklearn.neighbors import KNeighborsClassifier
```

## 步骤 7：模型评估

由 KNN 执行的文本分类和预测输出步骤，达到了 62.73% 的分类准确率。这个值甚至低于其他两种算法，这也是提到 KNN 是一种懒惰算法的原因之一。

```python
[9]: classifier = KNeighborsClassifier(n_neighbors=2, weights='uniform')
classifier.fit(X_train, y_train)
```

```
[9]: KNeighborsClassifier(algorithm='auto', leaf_size=30, metric='minkowski',
                       metric_params=None, n_jobs=None, n_neighbors=2, p=2,
                       weights='uniform')
```

```python
[10]: y_pred = classifier.predict(X_test)
```

```python
[11]: from sklearn.metrics import classification_report, confusion_matrix, accuracy_score

print(confusion_matrix(y_test,y_pred))
print(classification_report(y_test,y_pred))
print(accuracy_score(y_test, y_pred))
```

```
[[70 22]
 [38 31]]
              precision    recall  f1-score   support

           0       0.65      0.76      0.70        92
           1       0.58      0.45      0.51        69

    accuracy                           0.63       161
   macro avg       0.62      0.61      0.60       161
weighted avg       0.62      0.63      0.62       161

0.6273291925465838
```

## 步骤 8：模型保存与加载

模型保存、加载以及预测输出的命令如下所示。

```python
[12]: with open('text_classifier', 'wb') as picklefile:
    pickle.dump(classifier,picklefile)
```

```python
[13]: with open('text_classifier', 'rb') as training_model:
    model = pickle.load(training_model)
```

```python
[ ]: # 文本预测
```

```python
[14]: y_pred2 = model.predict(X_test)

print(confusion_matrix(y_test, y_pred2))
print(classification_report(y_test, y_pred2))
print(accuracy_score(y_test, y_pred2))
```

```
[[70 22]
 [38 31]]
```

| | 精确率 | 召回率 | F1分数 | 支持度 |
|---|---|---|---|---|
| 0 | 0.65 | 0.76 | 0.70 | 92 |
| 1 | 0.58 | 0.45 | 0.51 | 69 |
| 准确率 | | | 0.63 | 161 |
| 宏平均 | 0.62 | 0.61 | 0.60 | 161 |
| 加权平均 | 0.62 | 0.63 | 0.62 | 161 |

```
0.6273291925465838
```

## 步骤 9：ROC 曲线绘制

AUC 值的结果记录为 0.61，可以说在二元分类研究中进行的分类效果并不好。

要绘制 AUROC 曲线，必须应用下面提到的脚本，并且可以观察到一条具有 61% 分类能力的输出曲线（图 5）。

```python
[15]: from sklearn.metrics import roc_curve
from sklearn.metrics import roc_auc_score
import matplotlib.pyplot as plt
```

```python
[16]: def plot_roc_curve(fpr, tpr):
    plt.plot(fpr, tpr, color='orange', label='ROC')
    plt.plot([0, 1], [0, 1], color='darkblue', linestyle='--')
    plt.xlabel('假正率')
    plt.ylabel('真正率')
    plt.title('受试者工作特征 (ROC) 曲线')
    plt.legend()
    plt.show()
```

```python
[17]: auc = roc_auc_score(y_test, y_pred2)
print('AUC: %.2f' % auc)
```

```
AUC: 0.61
```

```python
[18]: fpr, tpr, thresholds = roc_curve(y_test, y_pred2)
```

```python
[19]: plot_roc_curve(fpr, tpr)
```

![](img/fbe3584684971afd5cb5957e1c909c5e_123_0.png)

图 (5). KNN 的 AUC 曲线。

## 5.5.4. 支持向量机

支持向量机 (SVM) 是另一种用于文本分类的机器学习算法形式。SVM 算法是一种监督式机器学习模型，已广泛线性地应用于文本分类。

关于文本文档的线性分类器是根据给定文档特征的线性组合值来决定分类的模型。因此，线性分类器的输出被描述为

$$z = \vec{a}.\vec{y} + b ;$$

其中 $\vec{y} = (y1, y2, \ldots, yn)$ 是标准化的词文档频率向量，$\vec{a} = (a1, a2, \ldots, an)$ 是系数向量，'b' 是一个标量。我们可以将预测器 $z = \vec{a}.\vec{y} + b$ 在类别标签中定义为不同类别之间的隔离超平面。

SVM 的概念最初在一篇被引用为 [22] 的研究中提出。这是为了发现不同类别之间的最优超平面。一个单独的 SVM 只能分离两个类别，一个正类和一个负类 [23]。SVM 模型设法找到一个与正负模型具有最大距离 $\Psi$（即间隔）的超平面。

与超平面距离为 $\Psi$ 的文档被称为支持向量，并决定了实际的超平面位置。如果两类文档向量不是线性可分的，则确定一个超平面。

### 从文本到向量

如前所述，SVM 算法决定了属于给定组（或类别）的向量与不属于该组的向量之间的最佳决策边界。它可以应用于编码任何数据类型的任何类型的向量。这意味着要使用 SVM 文本分类，必须将文本转换为向量。

另一方面，向量只是数字列表，表示给定空间中的一组坐标。因此，当 SVM 确定决策边界（如上所述）时，SVM 选择在哪里绘制最佳直线（或最佳超平面），将空间分为两个子空间：一个用于属于给定分类的向量，另一个用于不属于该分类的向量。

因此，如果我们能找到尽可能多地编码我们文本信息的向量表示，我们将能够应用 SVM 模型来解决文本分类问题并获得更好的结果。

如果我们看下图的左侧，蓝色圆圈表示有标签的训练文本，红色三角形表示没有标签数据的训练文本。然后，SVM 将根据提供的标签文本类型确定最佳决策边界或最优超平面（图 6）。

![](img/fbe3584684971afd5cb5957e1c909c5e_125_0.png)

图 (6). SVM 超平面分类。

#### 优点

SVM 算法的一个好处是它对高维性非常敏感，例如，学习几乎独立于特征空间的维度。它几乎不需要特征选择，因为它选择分类所需的数据点。数据科学家提到，由于文本具有稀疏高维且无关特征很少的特性，SVM 算法最适合文本分类 [24]。SVM 策略已广泛应用于许多应用领域，如人脸检测、垃圾邮件分类和模式识别 [25]。

### 案例研究：使用 KNN 进行文本分类

在案例研究中，我们使用了与朴素贝叶斯分类中提到的相同数据集。使用决策树执行分类步骤的脚本直到步骤 5 都是相同的。

## 步骤 1：导入所需库

```python
[1]: import numpy as np
import re
import nltk
nltk.download('wordnet')
from sklearn.datasets import load_files
nltk.download('stopwords')
import pickle
from nltk.corpus import stopwords

[nltk_data] Downloading package wordnet to
[nltk_data]    C:\Users\Utente\AppData\Roaming\nltk_data...
[nltk_data]    Package wordnet is already up-to-date!
[nltk_data] Downloading package stopwords to
[nltk_data]    C:\Users\Utente\AppData\Roaming\nltk_data...
[nltk_data]    Package stopwords is already up-to-date!
```

## 步骤 2：上传数据集

```python
[2]: movie_data = load_files(r"E:\txt_sentoken")
X, y = movie_data.data, movie_data.target
```

## 步骤 3：执行数据预处理技术

```python
[3]: documents = []

from nltk.stem import WordNetLemmatizer

stemmer = WordNetLemmatizer()

for sen in range(0, len(X)):
    # 移除所有特殊字符
    document = re.sub(r'\W', ' ', str(X[sen]))

    # 移除所有单个字符
    document = re.sub(r'\s+[a-zA-Z]\s+', ' ', document)

    # 从开头移除单个字符
    document = re.sub(r'^[a-zA-Z]\s+', ' ', document)

    # 用单个空格替换多个空格
    document = re.sub(r'\s+', ' ', document, flags=re.I)

    # 移除前缀 'b'
    document = re.sub(r'^b\s+', '', document)

    # 转换为小写
    document = document.lower()

    # 词形还原
    document = document.split()

    document = [stemmer.lemmatize(word) for word in document]
    document = ' '.join(document)

    documents.append(document)
```

## 步骤 4：定义最大特征数和向量化矩阵

```python
[4]: from sklearn.feature_extraction.text import CountVectorizer
vectorizer = CountVectorizer(max_features=1000, min_df=10, max_df=0.9, stop_words=stopwords.words('english'))
X = vectorizer.fit_transform(documents).toarray()
```

```python
[5]: from sklearn.feature_extraction.text import TfidfTransformer
tfidfconverter = TfidfTransformer()
X = tfidfconverter.fit_transform(X).toarray()
```

```python
[6]: from sklearn.feature_extraction.text import TfidfVectorizer
tfidfconverter = TfidfVectorizer(max_features=1000, min_df=10, max_df=0.9, stop_words=stopwords.words('english'))
X = tfidfconverter.fit_transform(documents).toarray()
```

## 步骤 5：用于训练和测试目的的数据划分

## 第6步：使用不同估计器导入KNN

我们从`sklearn.svm`库中导入SVC工具。在此设置中，我们采用线性核并将其固定为均匀分布。应用`fit`方法进行模型训练，需要将此方法同时应用于训练数据和目标训练集。执行上述操作的命令行如下所示。

```python
from sklearn.svm import SVC
```

```python
classifier = SVC(kernel='linear')
classifier.fit(X_train, y_train)
```

```
SVC(C=1.0, cache_size=200, class_weight=None, coef0=0.0,
    decision_function_shape='ovr', degree=3, gamma='auto_deprecated',
    kernel='linear', max_iter=-1, probability=False, random_state=None,
    shrinking=True, tol=0.001, verbose=False)
```

## 第7步：模型评估

由SVM分类器执行的文本分类输出步骤达到了74.53%的准确率。应用SVM所达到的准确率优于其他三个模型。

```python
y_pred = classifier.predict(X_test)
```

```python
from sklearn.metrics import classification_report, confusion_matrix, accuracy_score

print(confusion_matrix(y_test,y_pred))
print(classification_report(y_test,y_pred))
print(accuracy_score(y_test, y_pred))
```

```
[[66 26]
 [15 54]]
```

```
              precision    recall  f1-score   support

           0       0.81      0.72      0.76        92
           1       0.68      0.78      0.72        69

    accuracy                           0.75       161
   macro avg       0.74      0.75      0.74       161
weighted avg       0.75      0.75      0.75       161
```

```
0.7453416149068323
```

## 第8步：模型保存与加载

模型保存、加载以及预测输出的命令如下所示。

```python
with open('text_classifier', 'wb') as picklefile:
    pickle.dump(classifier,picklefile)
```

```python
with open('text_classifier', 'rb') as training_model:
    model = pickle.load(training_model)
```

```python
# test prediction
```

```python
y_pred2 = model.predict(X_test)

print(confusion_matrix(y_test, y_pred2))
print(classification_report(y_test, y_pred2))
print(accuracy_score(y_test, y_pred2))
```

```
[[66 26]
 [15 54]]
```

```
              precision    recall  f1-score   support

           0       0.81      0.72      0.76        92
           1       0.68      0.78      0.72        69

    accuracy                           0.75       161
   macro avg       0.74      0.75      0.74       161
weighted avg       0.75      0.75      0.75       161
```

```
0.7453416149068323
```

## 第9步：ROC曲线绘制

AUC值的结果记录为0.75，证明SVM的分类性能优于其他算法。要绘制AUROC曲线，需要应用下面提到的脚本，并且可以观察到一条具有75%分类能力的输出曲线（图7）。

![](img/fbe3584684971afd5cb5957e1c909c5e_130_0.png)

图（7）。SVM的AUC曲线。

## 结论

在本章中，我们实际学习了如何将上述提到的机器学习分类器应用于文本分类，进而进行文本预测。为此，我们考虑了一个真实的数据集示例，该数据集呈现了电影评论是负面还是正面。最初，我们训练了一个机器学习模型，该模型根据观众评论预测电影评论。电影评论数据集是一个通用示例，用于通过情感分析进行文本分类，因为个体情感与特定实体相关，并被划分为不同的类别。使用了四种机器学习分类器：朴素贝叶斯、决策树、KNN和支持向量机。

## 章节要点

-   解释了文本分类背后的基本思想，包括其在实时场景中的应用。
-   使用实时数据集介绍了四种文本分类器：朴素贝叶斯、决策树（随机森林）、k近邻和支持向量机。
-   SVM分类器呈现的实验结果以74.53%的准确率优于其他模型，而KNN分类器产生了62.73%的较低准确率。

## 参考文献

[1] M. Awad, and M. Foqaha, *Email spam classification using hybrid approach of rbf neural network and particle swarm optimization*, 2016.

[2] M. Thangaraj, and M. Sivakami, "Text classification techniques: A literature review, Interdiscip. J. Information, Knowledge", *Manag.*, vol. 13, pp. 117-135, 2018. [http://dx.doi.org/10.28945/4066]

[3] K. Kowsari, K.J. Meimandi, M. Heidarysafa, S. Mendu, L. Barnes, and D. Brown, *Text classification algorithms: A survey* vol. 10, Switzerland, 2019. [http://dx.doi.org/10.3390/info10040150]

[4] Y. Yang, and X. Liu, "A re-examination of text categorization methods", *Proceedings of the 22nd Annual International ACM SIGIR Conference on Research and Development in Information Retrieval*, 1999pp. 42-29 [http://dx.doi.org/10.1145/312624.312647]

[5] "Mallet homepage", http://mallet.cs.umass.edu/

[6] "Bow: A toolkit for statistical language modeling, text retrieval, classification and clustering - Google Search", https://www.google.com/search?q=Bow%3A+A+toolkit+for+statistical+language+modeling%2C+text+retrieval%2C+classification+and+clustering&rlz=1C1CHBF_itIT845IT845&oq=Bow%3A+A+toolkit+for+statistical+language+modeling%2C+text+retrieval%2C+classification+and+clustering&aqs=chrome.69i57j69i58.302j0j7&sourceid=chrome&ie=UTF-8

[7] A. Hotho, A. Hotho, A. Nürnberger, and G. Paaß, "A brief survey of text mining", *LDV FORUM - Gld. J. Comput. Linguist. Lang. Technol.*, 2005. Available: http://citeseerx.ist.psu.edu/viewdoc/summary?doi=10.1.1.153.6679

[8] C.C. Aggarwal, and C.X. Zhai, "An introduction to text mining", In: *Mining Text Data*, vol. Springer US, 2013, pp. 1-10. [http://dx.doi.org/10.1007/978-1-4614-3223-4_1]

[9] A. McCallum, and K. Nigam, *A comparison of event models for naive bayes text classification*, 1998.

[10] W.B. Croft, *A new probabilistic model of text classification and retrieval*. Available: https://www.academia.edu/2787991/A_new_probabilistic_model_of_text_classification_and_retrieval

[11] A. McCallum, R. Rosenfeld, T. M. Mitchell, and A. Y. Ng, *Improving Text Classification by Shrinkage in a Hierarchy of Classes*, 1998.

[12] K. Nigam, A.K. Mccallum, S. Thrun, and T. Mitchell, "Text classification from labeled and unlabeled documents using EM", *Mach. Learn.*, vol. 39, no. 2, pp. 103-134, 2000. [http://dx.doi.org/10.1023/A:1007692713085]

[13] H. Zhang, *The Optimality of Naive Bayes*. Available: www.aaai.org

[14] "Data", https://www.cs.cornell.edu/people/pabo/movie-review-data/

[15] B. Pang, L. Lee, and S. Vaithyanathan, *Thumbs up? Sentiment Classification Using Machine Learning Techniques*, 2002, pp. 79-86. [http://dx.doi.org/10.3115/1118693.1118704]

[16] B. Pang, and L. Lee, *A Sentimental Education: Sentiment Analysis Using Subjectivity Summarization Based on Minimum Cuts*.. Available: www.cs.cornell.edu/people/pabo/movie- [http://dx.doi.org/10.3115/1218955.1218990]

[17] H.H. Patel, and P. Prajapati, "Study and Analysis of Decision Tree Based Classification Algorithms", *Int. J. Comput. Sci. Eng.*, vol. 6, no. 10, pp. 74-78, 2018. [http://dx.doi.org/10.26438/ijcse/v6i10.7478]

[18] G. De'ath, and K. E. Fabricius, *Classification And Regression Trees: A Powerful Yet Simple Technique For Ecological Data Analysis*, 2000. [http://dx.doi.org/10.1890/0012-9658(2000)081[3178:CARTAP]2.0.CO;2]

[19] W.-Y. Loh, *Article type: Overview Classification and Regression Trees Cross-References*..

[20] W.Y. Loh, "Classification and regression trees", *Wiley Interdiscip. Rev. Data Min. Knowl. Discov.*, vol. 1, no. 1, pp. 14-23, 2011. [http://dx.doi.org/10.1002/widm.8]

[21] Y. Freund, and R.E. Schapire, "A Decision-Theoretic Generalization of On-Line Learning and an Application to Boosting", *J. Comput. Syst. Sci.*, vol. 55, no. 1, pp. 119-139, 1997. [http://dx.doi.org/10.1006/jcss.1997.1504]

[22] C. Cortes, and V. Vapnik, "Support-vector networks", *Mach. Learn.*, vol. 20, no. 3, pp. 273-297, 1995. [http://dx.doi.org/10.1007/BF00994018]

[23] M. Wang, H. Zhang, and R. Ding, "Research of text categorization based on SVM", *Adv. Intell. Soft Comput.*, vol. 111, pp. 69-77, 2011. [http://dx.doi.org/10.1007/978-3-642-25188-7_9]

[24] T. Joachims, *Text categorization with Support Vector Machines: Learning with many relevant features*. Springer: Berlin, Heidelberg, 1998, pp. 137-142.

[25] T. Evgeniou, and M. Pontil, *Support vector machines: Theory and applications, in Lecture Notes in Computer Science (including subseries Lecture Notes in Artificial Intelligence and Lecture Notes in Bioinformatics)*. vol. Vol. 2049. LNAI, 2001, pp. 249-257. [http://dx.doi.org/10.1007/3-540-44673-7_12]

## Python中的文本聚类

**摘要：** 本章我们将学习聚类以及如何进行文档和文本聚类。本章解释了文本聚类的实时应用以及软聚类和硬聚类类型之间的区别。我们使用了包括KNN、层次聚类和模糊聚类在内的聚类算法。从性能角度来看，模糊聚类或软聚类类型可能比其他两种聚类算法带来更好的价值。此外，我们还介绍了如何使用无监督机器学习技术在Python中进行文本聚类。为了详细说明这一点，我们考虑了UCI机器学习库中著名的IRIS数据集，并用Python脚本进行了良好的展示。

**关键词：** 聚类，模糊，IRIS数据集，KNN，软聚类。

## 6.1. 引言

聚类或分组可能是信息科学中的关键主题，任何人都可以找到大量关于其每个细节的书籍。文本分组的子主题也不例外。因此，本章不深入探讨其深层见解，而是涵盖其基本观点。话虽如此，让我们从聚类的基本概念开始，了解它是什么以及不是什么。

聚类简单地定义为将相似项目分组，每个组称为一个单独的簇。简单来说，关键在于隔离具有可比属性的组，并将它们转换为簇。每个簇包含彼此相似的数据项。如前所述，聚类算法或分组对象是通过无监督机器学习模型完成的。有许多用于分组的聚类算法，包括K-means、谱聚类、DBSCAN、层次聚类、渐进式聚类等。每种算法都有其优点和缺点。

算法的选择本质上取决于用户是否已经知道要生成的簇的数量。一些算法，如K-means，要求我们确定要生成的簇的数量，而DBSCAN则没有这样的要求。另一个考虑是，我们是否需要开发的模型能够预测普通数据集中的簇。K-means可用于对新数据集进行簇预测，而DBSCAN则不能用于新数据集。

聚类的主要目标是在未标记的数据集中发现模式（例如，目标数据内部的相似性）并将它们聚集在一起。然而，我们如何判断什么是好的聚类？没有完美的聚类方法能够自动确定聚类的最终目标。结果通常取决于用户类型和所选特征集，重点关注用于聚类的关键特征。

聚类可以用两种方式解释：硬聚类或软聚类。

**硬聚类：** 在这种聚类中，每个数据点要么属于一个完整的簇，要么不属于。例如，在上述租赁商店示例中，每个客户被放入10个组中的一个。

**软聚类：** 在这种聚类中，不是将每个数据点放入一个单独的组，而是为该元素特征属于该簇的概率或可能性分配一个值。例如，从上述情况中，每个客户被分配了一个属于零售商店十个组中任何一个的可能性。

## 6.2. 聚类过程

聚类的基本概念已经很清楚了。在理论解释中，我们获取任何数据集并执行任何聚类算法以实现分组结果。然后，我们展示结果，但在现实中，这与我们想象的不同。特别是在处理文本时，我们需要在聚类之前和之后采取几个步骤。文本的聚类过程有时是混乱的，并且被一些无效的初步尝试所搁置。但如果我们计划以理想的方式，以线性方式勾勒它，它看起来就像图（1）所示。

![](img/fbe3584684971afd5cb5957e1c909c5e_134_0.png)

图（1）。聚类阶段。

上图中提到的五个步骤可能有助于提供问题可能存在的不同解决方案。

### 6.2.1. 词聚类

聚类如何对不同的词起作用？对于这个问题，只需想象下面提到的词组

<< 斑马，大象，上，椅子，下，桌子 >>

在上述六个词中，可以观察到三个词组：

- 组1：动物 <<<斑马，大象 >>
- 组2：副词 <<<上，下>>
- 组3：物品 <<<椅子，桌子 >>

但挑战在于机器将如何理解这种分组。

在语义学中，我们经常读到关于具有相似意义的词的分布假设。该假设指出，具有相同意义的词将出现在相同的词上下文中。短语“书在架子上”或“书在架子下”没有显著意义。在这种情况下，两者都有一定的有效性。词嵌入是根据给定的假设创建的。所有词嵌入都映射到一个n维向量空间。具有相似上下文的词将出现在向量的相似区域。2008年，计算机研究人员Weston、Ratle和Collobert创建了其中一种嵌入[1, 2]。

### 6.2.2. 文档聚类

通常，文档聚类也可以通过将每个文档视为一个向量来完成。然而，文档并不总是有上下文。通常，我们不将大量高级文档（也称为语料库）视为一堆书籍。

处理文档向量化的一种简单（通常无关紧要）的方法是为词典中的每个词分配一个向量值，然后计算每个文档中每个词的出现次数。词的重排方法忽略了词序。《牛津英语词典》包含超过300,000个主要条目，不包括同形异义词。有很多值，而且大多数是无用的。

可以从给定的文档组（例如，语料库）中提取词值，但我们将得到许多维度。同样，如果我们看到另一个文档中有一个以前未使用的词，我们应该通过添加这个新维度（值为零）来修改每个文档向量。

### 6.2.3. 词频-逆文档频率（tf-idf）

如果我们检查两个不同文档（d1和d2）的简单示例，结果是词向量的包（集合）。

d1：“我喜欢冰淇淋”

d2：“我喜欢甜食，甜食也喜欢我。”

| | d1 | d2 |
|---|---|---|
| 喜欢 | 1 | 2 |
| 甜食 | 0 | 2 |
| 我 | 1 | 1 |
| 我（宾格） | 0 | 1 |
| 冰淇淋 | 1 | 1 |
| 和 | 0 | 1 |

从上表可以看出，这些词非常明确，例如，“我”和“喜欢”与出现在两个文档中的词（如“冰淇淋”和“甜食”）的权重相似。为了抵消这些行为，可以使用TF-IDF，这是一种用作权重因子的数值估计。

tf-idft,d=tft,d.idf (t,D); 其中 D= {d1, d2--------, dn}

词频（t_f）是一个词在单个文档中出现的次数，如果文档是“我喜欢甜食，甜食也喜欢我”，那么“甜食”和“喜欢”的词频都是2。这个值通常通过除以文档中最高频率的词来进行归一化，从而得到介于0（对于未出现在文档中的词）和1（对于文档中最常出现的词）之间的词频。该值是根据每个词和文档确定的。

tf (t, d) = 词t在文档d中出现的次数 / d中词出现的最大次数

相反，逆文档频率（idf）是根据每个词确定的。它表示一个词在整个语料库中出现的频率。这个数字通过对数取倒数来计算。

$$idf(t, D) = \ln(\frac{\text{词t在文档d中出现的次数}}{\text{d中词出现的最大次数}})$$

基于上述公式，上述文档的tf和idf值可以给出如下。

d1：“我喜欢冰淇淋”；d2：“我喜欢甜食，甜食也喜欢我”

| | Tf (d1) | Tf (d2) | idf | Tf-idf (d1) | Tf-idf (d2) |
|---|---|---|---|---|---|
| 喜欢 | 1 | 1 | 0 | 0 | 0 |
| 甜食 | 0 | 1 | 0.301 | 0 | 0.301 |
| 我 | 1 | 0.5 | 0 | 0 | 0 |
| 我（宾格） | 0 | 0.5 | 0.301 | 0 | 0 |
| 冰淇淋 | 1 | 0.5 | 0.301 | 0.301 | 0 |
| 和 | 0 | 0.5 | 0.301 | 0 | 0.1505 |

如果我们观察图（2），很明显，最相关的词具有较高的tf-idf值。其他停用词，在文档集合中具有普遍意义的词，其值接近于0。

![](img/fbe3584684971afd5cb5957e1c909c5e_137_0.png)

图（2）。tf-idf与特定词的重要性。

即使使用tf-idf向量，结果仍然具有很高的维度，类似于给定的词袋向量。因此，通常使用潜在语义索引（LSI）等降维技术来简化它们以便管理。与聚类文本文档类似，K-means、EM和DBSCAN算法可以应用于文档向量。距离可以使用欧几里得距离和余弦距离来衡量。

## 6.3. 文本聚类在实时中的应用

文本聚类分析在文本分析中具有广泛的应用。机器学习和自然语言处理（NLP）都用于分类和理解非结构化的文本数据。以下是实时文本聚类应用的一些示例。

### 识别假新闻

使用假新闻广播，你可以大量制造假新闻，使其看起来像真的一样。由于Twitter、Facebook、Instagram等社交媒体平台的存在[3]，假新闻正以极高的速度被制造和传播。这个问题在2016年美国官方任务期间被曝光。在此任务期间，“假新闻”一词被提及了四次。使用聚类算法，据报道，自动假新闻检测能够根据内容区分假新闻[5]。

该算法的工作原理是接收一些不可接受的报告文章或语料库的内容，评估单词，然后将它们分组。通过识别这些组，算法可以确定哪些元素传递真实数据，哪些不传递。在耸人听闻、误导性的文章中，某些单词更加突出。如果一份记录包含大量模棱两可的术语，那么它成为虚假记录的可能性就更高。

### 垃圾邮件过滤器

如果我们查看垃圾邮件文件夹，可以在电子邮件收件箱中看到大量垃圾邮件。一些邮件已被算法标记为垃圾邮件。例如，Andrew Ng在Coursera上的一门著名课程就将垃圾邮件过滤器作为无监督学习和聚类的一个例子。

在最佳情况下，垃圾邮件是高级营销策略的令人沮丧的滥用，即使从负面角度来看，它们也代表着人们在窃取我们的个人信息。邮件公司使用这些算法来防止这些消息出现在我们的收件箱中。这些算法旨在确定一封电子邮件是否是垃圾邮件。这个问题可以通过使用K-Means聚类来解决。使用这些分组可以分离垃圾邮件数据。正如我们回忆的那样，聚类在文本分类中可以达到近97%的准确率[6]。带有需要过滤的垃圾邮件建议的大型文本数据集对用户来说是一个巨大的机会。

### 营销与销售

企业应专注于个性化和推广。这是通过查看个人的明确属性，并为他们分配对其他类似个人成功的活动来实现的。

如果一家公司希望从其知名产品中获得最大利润，它必须正确地定位其受众。如果错过这一点，企业可能会失去客户交易，或者更糟的是损害客户信任。聚类算法可以识别最有可能购买的客户。拥有这些有价值的客户群体，我们可以用各种推广替代方案测试每个群体，这将帮助企业在未来更好地了解他们。

### 分类网站流量

网页设计师会有兴趣了解哪些类型的流量可能流向该网站。网站所有者特别感兴趣的是了解哪些流量是垃圾邮件或机器人。随着使用给定应用程序上API的应用程序数量不断增加，或者随着网站的增长，了解流量来自何处非常重要[7]。例如，我们应该能够阻止不安全的流量，并在强大发展的领域投入更多。因此，很难确定流量聚类的位置。

### 识别欺诈或犯罪活动

考虑假出租车司机的例子。因此，该程序已被应用于不同的情况[8]。我们能否调查虚假的驾驶行为？换句话说，我们如何判断一份文件是否有效？使用GPS日志，该算法可以将类似的操作分组。由于聚类的属性，我们可以将它们分类为真实或虚假。

### 文档分析

出于多种原因需要文档分析。在这种情况下，我们需要能够快速有效地组装记录。我们无法同时监控所有文档[9]。为了完成这项工作，我们需要理解内容，对比它，并安排不同的记录。使用层次聚类，你可以查看内容概览，并根据不同的主题对其进行聚类。该方法允许对相关文档进行随机聚类和排序。

## 6.4. 带代码实现的聚类算法

在本节中，我们重点介绍三种著名的聚类算法，即模糊、K-means和层次类型。

### 6.4.1. K-means聚类

像K-means聚类这样的无监督机器学习算法是最令人印象深刻的。K-means是最简单和最标准的聚类算法之一。作为一种基于模型的分区分组过程，该算法试图找到一个聚类数（k），该数可以由它们的质心表示。使用K-means聚类，我们首先选择k个初始质心，其中k是由用户指定的边界，表示所需的聚类数。然后将点分配给最近的质心，每个归属于一个质心的中心组称为一个聚类。然后根据分配给它的中心重新建立每个聚类的质心。重复这些步骤和任务，直到没有点改变聚类，或者质心保持不变。

#### 优点

- 通常，K-means聚类易于执行和实现，无需结构——只需简单的编程语言指示最近特征。
- 该算法以有效适应新模型而闻名。
- 它通过尝试在多次重复中将完整的SSE作为目标工作来最小化，从而确保组合。
- 就计算知识而言，该算法快速且高效。

#### K-means聚类的缺点

- 需要手动选择k。
- 该算法在处理不同形状和大小的聚类时表现不佳。
- 随着测量数量的增加，由于上述维度诅咒，使算法满足的难度增加。
- 但是聚类之间存在空间；该算法没有固有的脆弱性度量；因此，很难确定重叠区域中的哪些焦点必须分配给哪个类别。

### Scikit-learn中的K-means聚类

为了说明K-means聚类，我们考虑来自UCI机器学习存储库[10]的Iris数据集。该数据集在模式识别文献中很著名且最为人所知。该数据集包含150个实例，分为三个类别的鸢尾花植物，每个类别有50个实例。k=2是理想值。让我们从KNN算法的逐步解释开始。

#### 步骤1导入库

作为基础，通过导入库开始我们的脚本

```python
#Import libraries
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
%matplotlib inline
from sklearn.cluster import KMeans
```

#### 步骤2数据准备

之后我们需要导入数据集

```python
client_data = pd.read_csv("E:\Iris.csv") #iris data

client_data.isnull().any().any()
# Output: False

client_data.shape
# Output: (150, 6)
```

我们也可以使用命令.head(10)可视化前十个实例

```python
client_data.head(10)
```

|    |   Id |   SepalLengthCm |   SepalWidthCm |   PetalLengthCm |   PetalWidthCm | Species     |
|---:|-----:|----------------:|---------------:|----------------:|---------------:|:------------|
|  0 |    1 |            5.1  |            3.5 |             1.4 |            0.2 | Iris-setosa |
|  1 |    2 |            4.9  |            3.0 |             1.4 |            0.2 | Iris-setosa |
|  2 |    3 |            4.7  |            3.2 |             1.3 |            0.2 | Iris-setosa |
|  3 |    4 |            4.6  |            3.1 |             1.5 |            0.2 | Iris-setosa |
|  4 |    5 |            5.0  |            3.6 |             1.4 |            0.2 | Iris-setosa |
|  5 |    6 |            5.4  |            3.9 |             1.7 |            0.4 | Iris-setosa |
|  6 |    7 |            4.6  |            3.4 |             1.4 |            0.3 | Iris-setosa |
|  7 |    8 |            5.0  |            3.4 |             1.5 |            0.2 | Iris-setosa |
|  8 |    9 |            4.4  |            2.9 |             1.4 |            0.2 | Iris-setosa |
|  9 |   10 |            4.9  |            3.1 |             1.5 |            0.1 | Iris-setosa |

## 第三步 肘部法则

之后，我们可以实施“肘部法则”，它允许我们选择若干个簇。在这个例子中，我们选择 k=5，这执行起来仍然很有趣。

```python
[6]: data = client_data.iloc[:, 3:5].values
```

```python
[7]: kmeans = KMeans(n_clusters=5)
    y_kmeans = kmeans.fit_predict(data)
    print(y_kmeans)
```

```
[1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

## 6.4.2. 层次聚类

层次聚类算法可以形成一个聚类链[11]。它首先确定每个聚类中数据中心的总数。然后，基于两个相近的聚类定义一个比较聚类[11, 12]。当只剩下一个聚类时，算法结束。

### 工作原理

在层次聚类中，每个观测值都被视为一个不同的聚类。然后，它持续执行以下两个阶段：（1）区分最近的聚类，以及（2）合并最近的聚类。如图（3）所示，迭代过程持续进行，直到所有聚类都被合并。层次聚类生成一个树状图，显示两个聚类之间的层次关系，如图（4）所示。

![](img/fbe3584684971afd5cb5957e1c909c5e_145_0.png)

图（3）。层次聚类功能。

![](img/fbe3584684971afd5cb5957e1c909c5e_146_0.png)

图（4）。层次聚类输出。

两个聚类之间的距离可以根据从一个聚类到另一个聚类绘制的直线来计算。这被称为欧几里得距离。也开发了其他距离度量。距离度量应根据研究领域的假设性考虑来选择。距离是一种用于描述相似性的度量，其方式对于研究领域是合理的。

### 层次聚类应用

随机分配每个数据特征的聚类在不同领域有大量用途。层次聚类的常见应用包括

- 推荐引擎
- 市场细分
- 社交网络分析
- 搜索结果聚类
- 医学成像
- 图像分割
- 异常检测

### 使用 Scikit-learn 进行层次聚类

使用与 k 均值聚类中相同的示例数据集，我们将尝试了解如何使用 scikit-learn 通过层次聚类实现相同的功能。

像往常一样，我们将从导入库开始

```python
import matplotlib.pyplot as plt
import pandas as pd
%matplotlib inline
import numpy as np
```

下一步是加载鸢尾花数据集

```python
client_data = pd.read_csv("E:\Iris.csv") #iris data
```

```python
client_data.isnull().any().any()
```

```
False
```

```python
client_data.shape
```

```
(150, 6)
```

```python
client_data.head(10)
```

| Id | SepalLengthCm | SepalWidthCm | PetalLengthCm | PetalWidthCm | Species |
|---|---|---|---|---|---|
| 0 | 1 | 5.1 | 3.5 | 1.4 | 0.2 | Iris-setosa |
| 1 | 2 | 4.9 | 3.0 | 1.4 | 0.2 | Iris-setosa |
| 2 | 3 | 4.7 | 3.2 | 1.3 | 0.2 | Iris-setosa |
| 3 | 4 | 4.6 | 3.1 | 1.5 | 0.2 | Iris-setosa |
| 4 | 5 | 5.0 | 3.6 | 1.4 | 0.2 | Iris-setosa |
| 5 | 6 | 5.4 | 3.9 | 1.7 | 0.4 | Iris-setosa |
| 6 | 7 | 4.6 | 3.4 | 1.4 | 0.3 | Iris-setosa |
| 7 | 8 | 5.0 | 3.4 | 1.5 | 0.2 | Iris-setosa |
| 8 | 9 | 4.4 | 2.9 | 1.4 | 0.2 | Iris-setosa |
| 9 | 10 | 4.9 | 3.1 | 1.5 | 0.1 | Iris-setosa |

上述数据集的尺度几乎相似，绘制树状图似乎不错，这有助于决定该特定问题的聚类数量。绘制树状图的命令是

输入

```python
data = client_data.iloc[:, 3:5].values
```

```python
import scipy.cluster.hierarchy as shc

plt.figure(figsize=(10, 7))
plt.title("Customer Dendograms")
dend = shc.dendrogram(shc.linkage(data, method='ward'))
```

输出树状图

![](img/fbe3584684971afd5cb5957e1c909c5e_148_0.png)

在上图中，x 轴代表数据样本，y 轴表示样本之间的距离。蓝色垂直线代表最大距离。

接下来，我们需要导入聚类类，并使用 *fit_predict* 方法来预测每个数据点所属的聚类。我们可以通过下面的脚本来观察这一点

```python
from sklearn.cluster import AgglomerativeClustering

cluster = AgglomerativeClustering(n_clusters=5, affinity='euclidean', linkage='ward')
cluster.fit_predict(data)
```

在上面的脚本中，我们从 sklearn.cluster 库导入了 AgglomerativeClustering 类。聚类参数的数量通过 n_clusters 参数设置为 5。亲和度设置为 'euclidean'，即两个数据点之间的距离，linkage 参数设置为 'ward'，可以减少聚类之间的方差。

分配给 64 个数据整数点的五个聚类的多维数组输出

```
array([3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3,
       3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3, 3,
       3, 3, 3, 3, 3, 3, 4, 4, 1, 2, 4, 4, 4, 2, 4, 2, 2, 4, 2, 4, 2, 4,
       4, 2, 4, 2, 1, 2, 1, 4, 4, 4, 4, 1, 4, 2, 2, 2, 2, 1, 4, 4, 4, 4,
       2, 2, 4, 4, 2, 2, 4, 4, 4, 4, 2, 2, 0, 1, 0, 0, 0, 0, 4, 0, 0, 0,
       1, 1, 0, 1, 1, 1, 0, 0, 0, 1, 0, 1, 0, 1, 0, 0, 1, 1, 0, 0, 0, 0,
       0, 1, 0, 0, 0, 0, 1, 1, 0, 1, 1, 0, 0, 1, 1, 1, 1, 1], dtype=int64)
```

从上面的输出中，我们可以看到 5 个聚类的数字表示，范围从 0 到 4。

最后，使用代码绘制上述五个聚类。

```python
plt.figure(figsize=(10, 7))
plt.scatter(data[:,0], data[:,1], c=cluster.labels_, cmap='rainbow')
```

![](img/fbe3584684971afd5cb5957e1c909c5e_150_0.png)

因此，我们可以观察到五个不同颜色的聚类的可视化。这就是我们在 Python 中实现层次聚类的方法。

## 6.4.3. 模糊 C 均值聚类

在引言部分，我们讨论了聚类可以采用硬聚类或软聚类的形式。在这种模糊 C 均值聚类中，每个数据点被分配一个与特定聚类相关的概率或相似性分数。

### 执行模糊 C 均值聚类的分步方法

- 确定 c 值（c 是聚类的数量），选择 m 值（其中 1.25<m<2），并启动分区矩阵 U

分区矩阵 = $\begin{bmatrix} 1 & 0 & 1 & 1 & 0 \\ 0 & 1 & 0 & 0 & 1 \end{bmatrix}$

- 此外，我们需要使用给定的公式计算称为质心的聚类中心

$V_{ij} = \frac{\sum_{1}^{n} (\gamma_{jk}^m * x_k)}{\sum_{1}^{n} \gamma_{jk}^m}$

这里 $\gamma$ 是模糊隶属度值，m 是模糊参数

- 更新分区矩阵

$$\gamma = \sum_{1}^{n} (d_{ki}^2 / (d_{ji}^2)^{\frac{1}{m-1}})^{-1}$$

- 重复这些步骤直到收敛

### 通过 Scikit-learn 实现模糊 C 均值聚类

我们使用相同的鸢尾花数据集进行此聚类，因此让我们弄清楚为什么模糊 C 均值聚类被认为优于 k 均值聚类。

我们将从导入库和鸢尾花数据集开始

```python
import pandas as pd # reading all required header files
import numpy as np
import random
import operator
import math
import matplotlib.pyplot as plt
from scipy.stats import multivariate_normal # for generating pdf
```

```python
df_full = pd.read_csv("E:\Iris.csv") #iris data
```

```python
df_full.head()
```

| Id | SepalLengthCm | SepalWidthCm | PetalLengthCm | PetalWidthCm | Species |
|---|---|---|---|---|---|
| 0 | 1 | 5.1 | 3.5 | 1.4 | 0.2 | Iris-setosa |
| 1 | 2 | 4.9 | 3.0 | 1.4 | 0.2 | Iris-setosa |
| 2 | 3 | 4.7 | 3.2 | 1.3 | 0.2 | Iris-setosa |
| 3 | 4 | 4.6 | 3.1 | 1.5 | 0.2 | Iris-setosa |
| 4 | 5 | 5.0 | 3.6 | 1.4 | 0.2 | Iris-setosa |

```python
df_full = df_full.drop(['Id'], axis=1)
```

```python
df_full.shape
```

```
(100, 5)
```

```python
columns = list(df_full.columns)
features = columns[:len(columns)-1]
class_labels = list(df_full[columns[-1]])
df = df_full[features]
```

在下一步中，我们需要定义参数。为此，我们定义了聚类数（k）为3，并将最大迭代次数（MAX_ITER）设为100以防止模型陷入无限循环，同时将模糊参数m设为大于1的值，因为当m=1时，其行为与KNN相同。

```python
# Number of Clusters
k = 3

# Maximum number of iterations
MAX_ITER = 100

# Number of data points
n = len(df)

# Fuzzy parameter
m = 1.7 #Select a value greater than 1 else it will be knn
```

接下来，我们将通过绘制散点图来可视化数据点。绘制图表的输入命令如下所示

```python
plt.figure(figsize=(10,10)) #scatter plot of sepal length vs sepal width
plt.scatter(list(df.iloc[:,0]), list(df.iloc[:,1]), marker='o')
plt.axis('equal')
plt.xlabel('Sepal Length', fontsize=16)
plt.ylabel('Sepal Width', fontsize=16)
plt.title('Sepal Plot', fontsize=22)
plt.grid()
plt.show()
```

输出散点图

![](img/fbe3584684971afd5cb5957e1c909c5e_153_0.png)

上图是花萼长度*与*花萼宽度的散点图。类似地，我们也可以使用给定的命令可视化花瓣长度*与*花瓣宽度的关系

```python
plt.figure(figsize=(10,10)) #scatter plot of petal length vs sepal width
plt.scatter(list(df.iloc[:,2]), list(df.iloc[:,3]), marker='o')
plt.axis('equal')
plt.xlabel('Petal Length', fontsize=16)
plt.ylabel('Petal Width', fontsize=16)
plt.title('Petal Plot', fontsize=22)
plt.grid()
plt.show()
```

输出散点图

![](img/fbe3584684971afd5cb5957e1c909c5e_154_0.png)

在下一步中，我们将尝试计算鸢尾花数据集的准确率。初始正确预测数设为0，并定义聚类标签。每个类别的准确率定义为正确预测数与总预测数的比率，并使用函数 *return* 打印该值。计算准确率的脚本如下所示。

```python
#Calculating the accuracy
# P.S. The accuracy calculation is for iris data only
def accuracy(cluster_labels, class_labels):
    correct_pred = 0
    #print(cluster_labels)
    seto = max(set(labels[0:34]), key=labels[0:34].count)
    vers = max(set(labels[34:67]), key=labels[34:67].count)
    virg = max(set(labels[67:]), key=labels[67:].count)

    for i in range(len(df)):
        if cluster_labels[i] == seto and class_labels[i] == 'Iris-setosa':
            correct_pred = correct_pred + 1
        if cluster_labels[i] == vers and class_labels[i] == 'Iris-versicolor' and vers!=seto:
            correct_pred = correct_pred + 1
        if cluster_labels[i] == virg and class_labels[i] == 'Iris-virginica' and virg!=seto and virg!=vers:
            correct_pred = correct_pred + 1

    accuracy = (correct_pred/len(df))*100
    return accuracy
```

如前所述，我们需要初始化模糊隶属度矩阵，也称为划分矩阵U。执行此操作的脚本是

```python
def initializeMembershipMatrix(): # initializing the membership matrix
    membership_mat = []
    for i in range(n):
        random_num_list = [random.random() for i in range(k)]
        summation = sum(random_num_list)
        temp_list = [x/summation for x in random_num_list]

        flag = temp_list.index(max(temp_list))
        for j in range(0,len(temp_list)):
            if(j == flag):
                temp_list[j] = 1
            else:
                temp_list[j] = 0

        membership_mat.append(temp_list)
    return membership_mat
```

```python
membership_mat = initializeMembershipMatrix()
```

之后，我们需要计算聚类中心

```python
def calculateClusterCenter(membership_mat): # calculating the cluster center
    cluster_mem_val = list(zip(*membership_mat))
    cluster_centers = []
    for j in range(k):
        x = list(cluster_mem_val[j])
        xraised = [p ** m for p in x]
        denominator = sum(xraised)
        temp_num = []
        for i in range(n):
            data_point = list(df.iloc[i])
            prod = [xraised[i] * val for val in data_point]
            temp_num.append(prod)
        numerator = map(sum, list(zip(*temp_num)))
        center = [z/denominator for z in numerator]
        cluster_centers.append(center)
    return cluster_centers
```

```python
#cluster_centers = calculateClusterCenter(membership_mat)
calculateClusterCenter(membership_mat)
```

```python
[[5.708823529411766,
  3.0441176470588234,
  3.5647058823529414,
  1.1205882352941174],
 [5.765789473684211,
  3.0736842105263156,
  3.6105263157894725,
  1.1342105263157896],
 [6.257142857142857,
  3.0857142857142854,
  4.242857142857143,
  1.3285714285714287]]
```

我们需要更新隶属度值以适应范围

```python
def updateMembershipValue(membership_mat, cluster_centers): # Updating the membership value
    p = float(2/(m-1))
    for i in range(n):
        x = list(df.iloc[i])
        distances = [np.linalg.norm(np.array(list(map(operator.sub, x, cluster_centers[j])))) for j in range(k)]
        for j in range(k):
            den = sum([math.pow(float(distances[j]/distances[c]), p) for c in range(k)])
            membership_mat[i][j] = float(1/den)
    return membership_mat
```

通过get clusters方法定义或获取聚类

```python
def getClusters(membership_mat): # getting the clusters
    cluster_labels = list()
    for i in range(n):
        max_val, idx = max((val, idx) for (idx, val) in enumerate(membership_mat[i]))
        cluster_labels.append(idx)
    return cluster_labels
```

由此，我们将开始三次独立的迭代。在这个例子中，我们考虑了k=3个聚类。当第一次迭代的中心位于0时，所有数据点都加入到一个聚类中，而在其他两次迭代中，我们得到了之前初始化的其他聚类。

### 让我们从聚类中心位于原点 (0) 的第一次迭代开始

```python
def fuzzyCMeansClustering(): #First Iteration with centers at 0
    # Membership Matrix
    membership_mat = initializeMembershipMatrix()
    curr = 0
    acc=[]
    cent_temp = [[0, 0, 0, 0],[0, 0, 0, 0],[0, 0, 0, 0]]
    while curr < MAX_ITER:
        if(curr == 0):
            cluster_centers = cent_temp
            print("Cluster Centers:")
            print(np.array(cluster_centers))
        else:
            cluster_centers = calculateClusterCenter(membership_mat)
            #cluster_centers = calculateClusterCenter(membership_mat)
            membership_mat = updateMembershipValue(membership_mat, cluster_centers)
            cluster_labels = getClusters(membership_mat)
            acc.append(cluster_labels)
            curr += 1
    print("-----------------------------")
    print("Membership Matrix:")
    print(np.array(membership_mat))
    return cluster_labels, cluster_centers, acc
```

### 第二次迭代：相同算法，聚类中心位于随机位置
我们应用了均值为零、方差为单位的多元高斯分布

```python
def fuzzyCMeansClustering(): #Second Iteration Multivariate Gaussian
    # Membership Matrix
    membership_mat = initializeMembershipMatrix()
    curr = 0
    acc=[]
    mean = [0, 0]
    cov = [[1, 0], [0, 1]]

    lis1,cent_temp=[],[]

    for i in range(0,k):
        Z = list(np.random.multivariate_normal(mean, cov))
        Z1 = list(np.random.multivariate_normal(mean, cov))
        lis1 = Z+Z1
        cent_temp.append(lis1)


    while curr < MAX_ITER:
        if(curr == 0):
            cluster_centers = cent_temp
            print("Cluster Centers:")
            print(np.array(cluster_centers))
        else:
            cluster_centers = calculateClusterCenter(membership_mat)
        #cluster_centers = calculateClusterCenter(membership_mat)
        membership_mat = updateMembershipValue(membership_mat, cluster_centers)
        cluster_labels = getClusters(membership_mat)
        acc.append(cluster_labels)
        curr += 1
    print("-----------------------------")
    print("Membership Matrix:")
    print(np.array(membership_mat))
    return cluster_labels, cluster_centers, acc
```

### 第三次迭代：模糊c均值，聚类中心从鸢尾花数据中选取

## 初始随机聚类（花萼）

![](img/fbe3584684971afd5cb5957e1c909c5e_163_0.png)

```python
petal_df = df_full.iloc[:,2:4]
petal_df = np.array(petal_df)
```

```python
#first initialization
#m1 = [0,0]
#m2 = [0,0]
#m3 = [0,0]
#second initialization
#m1 = [-0.8005044 , -0.7017542]
#m2 = [-2.17962154, -0.96475807]
#m3 = [-0.68988961,  0.54596565]
#third initialization
m1 = random.choice(petal_df)
m2 = random.choice(petal_df)
m3 = random.choice(petal_df)
cov1 = np.cov(np.transpose(petal_df))
cov2 = np.cov(np.transpose(petal_df))
cov3 = np.cov(np.transpose(petal_df))
```

之后，我们可以绘制另一张图，展示花瓣的随机聚类及其高斯多元分布。执行此操作的输入命令如下

```python
#x1 = np.linspace(0.5,7,150)
#x2 = np.linspace(-1,4,150)
x1 = np.linspace(-1,7,150)
x2 = np.linspace(-1,4,150)
X, Y = np.meshgrid(x1,x2)

Z1 = multivariate_normal(m1, cov1)
Z2 = multivariate_normal(m2, cov2)
Z3 = multivariate_normal(m3, cov3)

pos = np.empty(X.shape + (2,))            # a new array of given shape and type, without initializing entries
pos[:, :, 0] = X; pos[:, :, 1] = Y

plt.figure(figsize=(10,10))
    # creating the figure and assigning the size
plt.scatter(petal_df[:,0], petal_df[:,1], marker='o')
plt.contour(X, Y, Z1.pdf(pos), colors="r" ,alpha = 0.5)
plt.contour(X, Y, Z2.pdf(pos), colors="b" ,alpha = 0.5)
plt.contour(X, Y, Z3.pdf(pos), colors="g" ,alpha = 0.5)
plt.axis('equal')
    # making both the axis equal
plt.xlabel('Petal Length', fontsize=16)
    # X-Axis
plt.ylabel('Petal Width', fontsize=16)
    # Y-Axis
plt.title('Initial Random Clusters(Petal)', fontsize=22)
    # Title of the plot
plt.grid()
    # displaying gridlines
plt.show()
```

上述代码的输出图形

## 初始随机聚类（花瓣）

![](img/fbe3584684971afd5cb5957e1c909c5e_165_0.png)

要确定最终的花萼聚类，可以遵循以下输入命令

```python
#finding mode
seto = max(set(labels[0:34]), key=labels[0:34].count)
vers = max(set(labels[34:67]), key=labels[34:67].count)
virg = max(set(labels[67:]), key=labels[67:].count)
```

```python
#sepal
s_mean_clus1 = np.array([centers[seto][0],centers[seto][1]])
s_mean_clus2 = np.array([centers[vers][0],centers[vers][1]])
s_mean_clus3 = np.array([centers[virg][0],centers[virg][1]])
```

154 *Text Analysis with Python: A Research Oriented Guide* Mamta et al.

```python
values = np.array(labels) #label

#search all 3 species
searchval_seto = seto
searchval_vers = vers
searchval_virg = virg

#index of all 3 species
ii_seto = np.where(values == searchval_seto)[0]
ii_vers = np.where(values == searchval_vers)[0]
ii_virg = np.where(values == searchval_virg)[0]
ind_seto = list(ii_seto)
ind_vers = list(ii_vers)
ind_virg = list(ii_virg)
```

```python
sepal_df = df_full.iloc[:,0:2]
```

```python
seto_df = sepal_df[sepal_df.index.isin(ind_seto)]
vers_df = sepal_df[sepal_df.index.isin(ind_vers)]
virg_df = sepal_df[sepal_df.index.isin(ind_virg)]
```

```python
cov_seto = np.cov(np.transpose(np.array(seto_df)))
cov_vers = np.cov(np.transpose(np.array(vers_df)))
cov_virg = np.cov(np.transpose(np.array(virg_df)))
```

```python
sepal_df = np.array(sepal_df)
```

```python
x1 = np.linspace(4,8,150)
x2 = np.linspace(1.5,4.5,150)
X, Y = np.meshgrid(x1,x2)

Z1 = multivariate_normal(s_mean_clus1, cov_seto)
Z2 = multivariate_normal(s_mean_clus2, cov_vers)
Z3 = multivariate_normal(s_mean_clus3, cov_virg)

pos = np.empty(X.shape + (2,))
pos[:, :, 0] = X; pos[:, :, 1] = Y

plt.figure(figsize=(10,10))
plt.scatter(sepal_df[:,0], sepal_df[:,1], marker='o')
plt.contour(X, Y, Z1.pdf(pos), colors="r" ,alpha = 0.5)
plt.contour(X, Y, Z2.pdf(pos), colors="b" ,alpha = 0.5)
plt.contour(X, Y, Z3.pdf(pos), colors="g" ,alpha = 0.5)
plt.axis('equal')
plt.xlabel('Sepal Length', fontsize=16)
plt.ylabel('Sepal Width', fontsize=16)
plt.title('Final Clusters(Sepal)', fontsize=22)
plt.grid()
plt.show()
```

![](img/fbe3584684971afd5cb5957e1c909c5e_167_0.png)

可以显示具有给定形状和类型且未初始化条目的新数组。

为了绘制花瓣类别的最终聚类，我们执行了之前用于花萼的相同命令。

```python
#petal
p_mean_clus1 = np.array([centers[seto][2],centers[seto][3]])
p_mean_clus2 = np.array([centers[vers][2],centers[vers][3]])
p_mean_clus3 = np.array([centers[virg][2],centers[virg][3]])
```

```python
petal_df = df_full.iloc[:,2:4]
```

```python
petal_df = df_full.iloc[:,2:4]
```

```python
seto_df = petal_df[petal_df.index.isin(ind_seto)]
vers_df = petal_df[petal_df.index.isin(ind_vers)]
virg_df = petal_df[petal_df.index.isin(ind_virg)]
```

```python
cov_seto = np.cov(np.transpose(np.array(seto_df)))
cov_vers = np.cov(np.transpose(np.array(vers_df)))
cov_virg = np.cov(np.transpose(np.array(virg_df)))
```

```python
petal_df = np.array(petal_df)
```

```python
x1 = np.linspace(0.5,7,150)
x2 = np.linspace(-1,4,150)
X, Y = np.meshgrid(x1,x2)

Z1 = multivariate_normal(p_mean_clus1, cov_seto)
Z2 = multivariate_normal(p_mean_clus2, cov_vers)
Z3 = multivariate_normal(p_mean_clus3, cov_virg)

pos = np.empty(X.shape + (2,))
    # a new array of given shape and
    #type, without initializing entries
pos[:, :, 0] = X; pos[:, :, 1] = Y

plt.figure(figsize=(10,10))
    # creating the figure and assigning the size
plt.scatter(petal_df[:,0], petal_df[:,1], marker='o')
plt.contour(X, Y, Z1.pdf(pos), colors='r' ,alpha = 0.5)
plt.contour(X, Y, Z2.pdf(pos), colors='b' ,alpha = 0.5)
plt.contour(X, Y, Z3.pdf(pos), colors='g' ,alpha = 0.5)
plt.axis('equal')
    # making both the axis equal
plt.xlabel('Petal Length', fontsize=16)
    # X-Axis
plt.ylabel('Petal Width', fontsize=16)
    # Y-Axis
plt.title('Final Clusters(Petal)', fontsize=22)
    # Title of the plot
plt.grid()
    # displaying gridlines
plt.show()
```

## 结论

模糊C均值聚类可被视为优于K均值聚类的算法，因为在K均值聚类中，数据点仅被分配到一个簇，而在模糊C均值聚类中，数据点可以属于多个簇。此外，它对于重叠的数据集能提供比较性的结果。

## 参考文献

- [1] J. Weston, F Ratle, and R Collobert, "Deep Learning *via* Semi-Supervised Embedding".
- [2] "t-SNE – Laurens van der Maaten", https://lvdmaaten.github.io/tsne/
- [3] K. Englmeier, "The role of text mining in mitigating the threats from fake news and misinformation in times of corona", *Procedia Comput. Sci.*, vol. 181, pp. 149-156, 2021. [http://dx.doi.org/10.1016/j.procs.2021.01.115]
- [4] US Presidential Election 2016: Fake News, Foreign Influence and Social Media, https://aceproject.org/ace-en/topics/me/annex/case-studies/us-presidential-election-2016-2018fake-news2019
- [5] H. Ahmed, I. Traore, and S. Saad, "Detecting opinion spams and fake news using text classification", *Secur. Priv.*, vol. 1, no. 1, p. e9, 2018. [http://dx.doi.org/10.1002/spy2.9]
- [6] S. Tan, "Binary k-nearest neighbor for text categorization", *Online Inf. Rev.*, vol. 29, no. 4, pp. 391-399, 2005. [http://dx.doi.org/10.1108/14684520510617839]
- [7] J. Erman, M. Arlitt, and A. Mahanti, "Traffic classification using clustering algorithms", *Proceedings of the 2006 SIGCOMM Workshop on Mining Network Data, MineNet'06*, vol. vol. 2006, 2006pp. 281-286 [http://dx.doi.org/10.1145/1162678.1162679]
- [8] S. Maddila, S. Ramasubbareddy, and K. Govinda, "*Crime and Fraud Detection Using Clustering Techniques,*" in *Lecture Notes in Networks and Systems*. vol. Vol. 103. Springer, 2020, pp. 135-143.
- [9] S.A. Salloum, M. Al-Emran, A.A. Monem, and K. Shaalan, "*Using text mining techniques for extracting information from research articles,*" in *Studies in Computational Intelligence*. vol. Vol. 740. Springer Verlag, 2018, pp. 373-397.
- [10] "UCI Machine Learning Repository: Iris Data Set", http://archive.ics.uci.edu/ml/datasets/Iris
- [11] F. Murtagh, P. Contreras, and W. Place, ""Methods of Hierarchical Clustering, "Computer (Long. Beach. Calif)., vol. 38, no.2", http://arxiv.org/abs/1105.0121
- [12] F. Zolfaghari, H. Khosravi, A. Shahriyari, M. Jabbari, and A. Abolhasani, "Hierarchical cluster analysis to identify the homogeneous desertification management units", *PLoS One*, vol. 14, no. 12, p. e 0226355, 2019. [http://dx.doi.org/10.1371/journal.pone.0226355] [PMID: 31851718]

## 第7章

## 使用Python进行文本挖掘中的模糊逻辑

**摘要：** 本章介绍了模糊逻辑、其隶属函数以及使用Python进行模糊逻辑的各种文本挖掘概念所遵循的规则。内容涵盖了不同的模糊逻辑开源库、模糊逻辑文本挖掘中的预处理概念、不同的特征提取技术、模糊聚类概念、模糊文本挖掘中的分类、模糊关联规则挖掘概念以及模糊文本挖掘中的可视化。

**关键词：** 模糊关联规则，模糊聚类，模糊逻辑，模糊文本挖掘。

## 7.1. 模糊逻辑简介

模糊逻辑由Lotfi Zadeh于1965年提出。术语“模糊”指的是不清晰或模糊的事物。模糊逻辑为推理提供了处理不精确性和模糊性的能力。模糊逻辑的架构如图（1）所示。

图（1）. 模糊逻辑系统架构。

1.  模糊器 - 将输入转换为模糊值。输入值被划分为正大、正中、小、负中、负大。
2.  控制器 - 知识库和推理引擎的组合。知识库控制模糊规则和隶属函数。推理引擎处理模糊规则和隶属函数。
3.  解模糊器 - 执行模糊器的逆操作。将模糊值转换为数值并传回系统。

在一个集合中，一个元素是否属于该集合可以表示为[0,1]，其中1表示该元素在集合中，0表示该特定元素不在集合中。例如，集合S= {a, b, c}，如果我们考虑集合r= {a, t}相对于S，元素a存在于集合s中，而元素t不存在于集合s中。因此，集合r相对于集合S可以表示为[1,0]。术语“隶属度”应用于表示元素在集合中的程度。集合的隶属函数由两个值组成，即零和一。

在图（2）中，对于清晰集表示，元素a和b属于集合A，但在模糊逻辑表示中，元素c部分地表示在集合A中。在清晰表示中，元素要么在集合中，要么不在集合中，没有部分表示，但在模糊逻辑中，部分表示是可能的。

在模糊集中，一个元素可以部分地属于该集合。模糊集是一个元素可以处于集合内、集合外以及部分处于集合内的集合。模糊逻辑隶属函数的值介于一和零之间，但在普通集合中，隶属函数只能是一或零。集合和模糊集的隶属函数如图（3）所示。

图（3）. 集合与模糊集的表示。

在模糊逻辑中，一表示元素完全符合模糊集，零表示元素不符合模糊集，而零和一之间的值表示元素部分属于该集合。模糊集的值是零和一之间的连续值，但普通集合只取二进制值，即零或一。

## 模糊系统中应遵循的步骤

1.  描述输入和输出的语言变量及其关系。
2.  创建隶属函数。
3.  为知识库开发一组规则。
4.  模糊器将输入转换为语言变量，然后应用制定的规则执行模糊集运算，以计算模糊输出隶属函数。
5.  使用输出集，重新构建隶属函数。
6.  解模糊器利用输出隶属函数来计算输出。

## 模糊隶属函数

隶属函数表示真实度。模糊集中的模糊隶属函数可以表示为：

A= {(x, μA(x))|x ε X}, μA(x) 称为模糊集A的隶属函数。

有5种基本类型的隶属函数。

## 1. 三角形隶属函数

模糊函数A称为三角形函数（A=a, α, β），峰值在a，α>0且β >0。三角形隶属函数的图形和公式如图（4）所示。

## 梯形隶属函数

梯形隶属函数是线性的，将模糊信息转换为数值。梯形表示的图形表示和公式如图（5）所示。

## 高斯隶属函数

高斯隶属函数能实现平滑性，但无法规定非对称隶属函数。高斯表示的图形表示和公式如图（6）所示。

$$f(x; \sigma, c) = e^{\frac{-(x-c)^2}{2\sigma^2}}$$

图（6）. 高斯隶属函数图。

## 广义钟形隶属函数

钟形隶属函数具有不变性和傅里叶变换的性质，并提供了模糊集的平滑性和简洁表示。梯形表示的图形表示和公式如图（7）所示。

$$f(x; a, b, c) = \frac{1}{1 + \left| \frac{x-c}{a} \right|^{2b}}$$

图（7）. 广义钟形隶属函数图。

## Sigmoid 隶属函数

Sigmoid 隶属函数在神经网络中被广泛用作激活函数。Sigmoid 隶属函数适用于表示诸如“非常大”、“非常正”和“非常负”等概念。其图形表示和梯形表示的公式如图 (8) 所示。

![](img/fbe3584684971afd5cb5957e1c909c5e_176_0.png)

图 (8). Sigmoid 隶属函数图。

## 模糊集运算

模糊集运算是对模糊集执行的操作。对模糊集执行的最常见运算包括：

- 1. 并集：合并所有模糊集
  结果=max(μ_A(x), μ_B(x))
- 2. 交集：仅提取共同的模糊集
  结果=min(μ_A(x), μ_B(x))
- 3. 补集：给定模糊集的否定
  结果=1-μ_A(x)
- 4. 差集：两个模糊集之间的差
  结果=min(μ_A(x), 1-μ_B(x))

## 为什么使用模糊逻辑？

- 1. 模糊逻辑处理不确定性
- 2. 捕捉不完全真理的重要性
- 3. 在科学基础上接受真理的程度

## 模糊逻辑在文本挖掘中的应用

- 1. 处理设计中的不确定性
- 2. 非常灵活，允许修改现有规则
- 3. 包含推理和决策，因此为复杂结构提供解决方案

## 模糊系统的应用

- 1. 在汽车系统中运用模糊逻辑
- 2. 用于开发家用电器，如空调、洗衣机、微波炉 *等*。
- 3. 用于音响系统、加湿器 *等* 应用。
- 4. 在神经语言处理中实现
- 5. 运用模糊专家系统和模糊推理系统
- 6. 运用预测和诊断系统
- 7. 用于开发微控制器和超大规模集成电路。

## 模糊逻辑中的问题

- 1. 稳定性是一个重要问题
- 2. 确定模糊规则和模糊隶属函数是一项至关重要的任务
- 3. 基于知识系统的验证和确认需要与硬件进行广泛的测试

## 7.2. 使用 Python 的模糊逻辑

## FuzzyWuzzy 库

FuzzyWuzzy 是一个用于字符串匹配的 Python 库。该库用于定位与给定模式匹配的字符串。FuzzyWuzzy 是一个用于字符串匹配的 Python 库。该库用于获取符合给定序列的字符串。该库的方法不是返回字符串匹配的 true 或 false，而是返回一个 0 到 100 的分数。模糊匹配是一种匹配相似数据的字符串匹配技术。模糊匹配算法检查字符串之间的接近程度 [1]。该库包含预定义的方法，这些方法返回一个 0 到 100 的分数。

**语法：** from fuzzy-wuzzy import fuzz

## 程序

```
from fuzzywuzzy import fuzz
from fuzzywuzzy import process
fuzz.ratio('this is to test', 'THIS IS TO TEST ')
```

输出 19

函数 fuzz.ratio 返回 0 到 100 之间的相似度分数值。如果值为 100，则两个字符串非常相似。返回的值表示它们彼此的相似程度。字符串 this is to test 和 THIS IS TO TEST，较高的值意味着这两个字符串高度相似，较低的值表示字符串之间差异更大。

## 程序

```
from fuzzywuzzy import fuzz
from fuzzywuzzy import process
fuzz.partial_ratio('this is to test', 'THIS IS TO TEST ')
```

输出 20

为了评估具有部分匹配的字符串之间的相似性，fuzzy-wuzzy 包含了 partial_ratio 函数。

## 程序

```
from fuzzywuzzy import fuzz
from fuzzywuzzy import process
fuzz.token_set_ratio('this is to test', 'THIS IS TO TEST ')
```

输出 100

在 token set 函数中，首先，将两个字符串分词并将标记分成组，然后执行交集和余集。这些集合用于比较字符串。

## 程序

```
from fuzzywuzzy import fuzz
from fuzzywuzzy import process
fuzz.token_sort_ratio('this is to test', 'THIS IS TO TEST ')
```

输出 100

为了评估顺序不同的字符串，fuzzy-wuzzy 提供了 token_sort_ratio 函数，该函数返回一个有用的相似度分数。上面的代码返回结果 100。首先，对给定的字符串进行分词，然后重新排序，并使用 fuzz.ratio 函数进行评估。上面的代码返回结果 100。首先，对给定的字符串进行分词，然后重新排序，并使用 fuzz.ratio 函数进行评估。

## 程序

```
from fuzzywuzzy import fuzz
from fuzzywuzzy import process
query = 'this is to test'
choices = ['this is to test', 'THIS IS TO TEST', 'This Is To Test']
process.extract(query, choices)
[('THIS IS TO TEST', 95), ('this is to test', 95), ('This Is To Test', 93)]
process.extractOne(query, choices)
('This Is To Test', 95)
```

函数 process.extract 默认使用 ERatio() 函数，这是所有 fuzz 比率的加权组合，即 base-ratio、partial_ration、token_sort_ratio、token_set_ration。使用 extract 的 scorer 参数指定字符串比较函数。extractOne 函数将返回一个包含最高匹配字符串及其对应分数的元组。

输出：

```
('This Is To Test', 95)
```

## 程序

```
from fuzzywuzzy import fuzz
from fuzzywuzzy import process
query = 'this is to test'
fuzz.WRatio('this is to test', 'This Is To Test')
fuzz.WRatio('this is to testtt','this is to test')
fuzz.ratio('this is to test!!!','this is to test')
```

输出：91

fuzzy-wuzzy 库中的 WRatio 函数优于同一库中的简单 ratio 函数。Wratio 处理大小写，并处理一些其他参数。

## 7.3. 预处理

预处理 [2] 步骤主要取决于领域和问题本身。我们给出了一些关于使用 fuzzy-wuzzy 库在模糊逻辑中进行预处理的示例。

## 程序

```
import nltk.corpus
import nltk.tokenize.punkt
import string
from nltk.tokenize import WordPunctTokenizer
stopwords = nltk.corpus.stopwords.words('english')
stopwords.extend(string.punctuation)
stopwords.append('')
tokenizer = nltk.tokenize.punkt.PunktWordTokenizer()
def is_ci_token_stopword_match(a, b):
    """Check if a and b are matches."""
    tokens_a = [token.lower().strip(string.punctuation) for token in tokenizer.tokenize(a) \
                if token.lower().strip(string.punctuation) not in stopwords]
    tokens_b = [token.lower().strip(string.punctuation) for token in tokenizer.tokenize(b) \
                if token.lower().strip(string.punctuation) not in stopwords]
    return (tokens_a == tokens_b)
```

在上面的程序中，首先，从输入中移除停用词和重复词，然后将剩余的字符串转换为小写。

## 程序

```
from fuzzywuzzy import fuzz
from fuzzywuzzy import process
s1 = "this is to test"
s2 = "This Is To Test"
print( "FuzzyWuzzy Ratio: ", fuzz.ratio(s1, s2))
print ("FuzzyWuzzy PartialRatio: ", fuzz.partial_ratio(s1, s2))
print ("FuzzyWuzzy TokenSortRatio: ", fuzz.token_sort_ratio(s1, s2))
print ("FuzzyWuzzy TokenSetRatio: ", fuzz.token_set_ratio(s1, s2))
print ("FuzzyWuzzy WRatio: ", fuzz.WRatio(s1, s2),'\n\n')
query = 'this is to test'
choices = ['this is to test', 'THIS IS TO TEST', 'This Is To Test']
print ("List of ratios: ")
print (process.extract(query, choices), '\n')
print ("Best among the above list: ",process.extractOne(query, choices))
```

### 输出

```
FuzzyWuzzy Ratio: 73
FuzzyWuzzy PartialRatio: 73
FuzzyWuzzy TokenSortRatio: 100
FuzzyWuzzy TokenSetRatio: 100
FuzzyWuzzy WRatio: 100

List of ratios:
[('this is to test', 100), ('THIS IS TO TEST', 100), ('This Is To Test', 100)]

Best among the above list: ('this is to test', 100)
```

函数 fuzz.ratio 返回 0 到 100 之间的相似度分数值。如果值为 100，则两个字符串非常相似。返回的值表示它们彼此的相似程度。字符串 this is to test 和 THIS IS TO TEST，较高的值意味着这两个字符串高度相似，较低的值表示字符串之间差异更大。为了评估具有部分匹配的字符串之间的相似性，fuzzy-wuzzy 包含了 partial_ratio 函数。在 token set 函数中，首先，将两个字符串分词并将标记分成组，然后执行交集和余集。这些集合用于比较字符串。为了评估顺序不同的字符串，fuzzy-wuzzy 提供了 token_sort_ratio 函数，该函数返回一个有用的相似度分数。上面的代码返回结果 100。首先，对给定的字符串进行分词，然后重新排序，并使用 fuzz.ratio 函数进行评估。上面的代码返回结果 100。首先，对给定的字符串进行分词，然后重新排序，并使用 fuzz_ratio 函数进行评估。fuzzy-wuzzy 库中的 WRatio 函数优于同一库中的简单 ratio 函数。Wratio 处理大小写，并处理一些其他参数。

## 程序

```python
from fuzzywuzzy import fuzz
from fuzzywuzzy import process
from collections import Counter

A_title_file = "A_titles.txt"
B_title_file = "B_titles.txt"

A_titles = []
with open(A_title_file) as f:
    A_titles = f.readlines()

B_titles = []
with open(B_title_file) as f:
    B_titles = f.readlines()

best_matches_t = list()
for A_t in A_titles:
    A_t = A_t.strip()
    max_simil = 0
    max_match_t = ""
    for B_t in B_titles:
        B_t = B_t.strip()
        simil = fuzz.token_sort_ratio(A_t, B_t)
        if simil > max_simil:
            max_simil = simil
            max_match_t = B_t
    print("%i: %s | %s" % (max_simil, A_t, max_match_t))
    best_matches_t.append(max_match_t)

top_n_most_common = 3
c = Counter(best_matches_t)
most_common = c.most_common(top_n_most_common)
print("\nTop %i most common matches in B: " % top_n_most_common)
print(most_common)
```

输出：

```
100: this is to test | This Is To Test

Top 3 most common matches in B:
[('This Is To Test', 1)]
```

在上述程序中，已在文件中执行了相似度匹配。该函数返回一个包含匹配元素及其分数的元组列表。

## 7.4. 特征提取

提取一组可以使用模糊规则处理轻微变化的规则[3, 4]。要列出提取的特征和模糊逻辑中的最接近匹配，请使用Python中的处理模块。

## 程序

```python
from fuzzysearch import find_near_matches
from fuzzywuzzy import process

large_string = "In the fuzzy set, an element can be partially in the set."
query_string = "fuzzy"

def fuzzy_extract(qs, ls, threshold):
    for word, _ in process.extractBests(qs, (ls,), score_cutoff=threshold):
        print('word {}'.format(word))
        for match in find_near_matches(qs, word, max_l_dist=1):
            match = word[match.start:match.end]
            print('match {}'.format(match))
            index = ls.find(match)
            yield (match, index)

query_string = "set"
print('query: {}\nstring: {}'.format(query_string, large_string))
for match,index in fuzzy_extract(query_string, large_string, 30):
    print('match: {}\nindex: {}'.format(match, index))
```

### 输出

```
query: set
string: In the fuzzy set, an element can be partially in the set.
word In the fuzzy set, an element can be partially in the set.
match set
match: set
index: 13
match set
match: set
index: 13
```

上述代码使用了处理模块，其中的`process.extract`默认使用`WRatio`函数，这是模糊比率的一种组合。该函数返回一个包含匹配元素及其分数的元组列表。

## 程序

```python
import pandas as pd
from fuzzywuzzy import fuzz
from fuzzywuzzy import process

dict1 = {'name': ["mango", "coco", "choco", "peanut", "apple"]}
dict2 = {'name': ["mango fruit", "coconut", "chocolate",
                  "mangoes", "chocos", "peanuts", "appl"]}

dframe1 = pd.DataFrame(dict1)
dframe2 = pd.DataFrame(dict2)

mat1 = []
mat2 = []
p = []

print("First dataframe:\n", dframe1,"\nSecond dataframe:\n", dframe2)

list1 = dframe1['name'].tolist()
list2 = dframe2['name'].tolist()
threshold = 82

for i in list1:
    mat1.append(process.extract(i, list2, limit=2))

dframe1['matches'] = mat1

for j in dframe1['matches']:
    for k in j:
        if k[1] >= threshold:
            p.append(k[0])
    mat2.append(",".join(p))

dframe1['matches'] = mat2
print("\nDataFrame after Fuzzy matching:",dframe1)
```

输出：

```
DataFrame after Fuzzy matching:     name          matches
0    mango  mango fruit,mangoes
1     coco              coconut
2    choco    chocos,chocolate
3   peanut              peanuts
4    apple                appl
```

上述程序根据用户指定的阈值提取所有匹配项，并基于列合并数据框。

## 7.5. 模糊聚类

聚类根据数据点的相似性将数据分配到不同的簇中。在聚类中，数据点的值要么是零，要么是1，*即*，一个数据点只存在于一个簇中；但在模糊逻辑中，一个数据点可以存在于多个簇中。执行模糊聚类算法的步骤：

- 1. 确定簇的数量
- 2. 随机将数据点分配给簇
- 3. 评估每个簇的质心
- 4. 将每个数据点重新分配到新的簇
- 5. 重复步骤3和4，直到质心值变为常数

## 模糊C均值聚类

模糊C均值算法[5]使用概率值计算所有簇的隶属度。要在Python中实现模糊C均值，需要导入`skfuzzy`库。模糊C均值可以通过使用`skfuzzy`库中预定义的`cmeans`函数来实现。

## 执行模糊C均值聚类算法的步骤

- 1. 初始化数据点并随机将该数据点分配给簇
- 2. 计算质心
- 3. 计算每个数据点到质心的距离
- 4. 修正隶属度值
- 5. 重复步骤2到4，直到获得恒定的质心值
- 6. 对隶属度值进行去模糊化

## 程序

```python
import numpy as np
from fcmeans import FCM

n_samples = 3000
X = np.concatenate((
    np.random.normal((-2, -2), size=(n_samples, 2)),
    np.random.normal((2, 2), size=(n_samples, 2))
))

fcm = FCM(n_clusters=2)
fcm.fit(X)
cm_centers = fcm.centers
print(cm_centers)
```

输出：

```
[[ 2.020784  2.025242 ]
 [-2.0073984 -2.008924 ]]
```

聚类结果包含提供目标值簇中心信息的输出，通过给出最小目标值获得最佳解决方案。上述程序中采用的簇数为两个。要实现模糊C均值聚类算法，用户需要导入`FCM`库，并且必须指定簇的数量。

## 程序

```python
import pandas as pd
import numpy as np

df_full = pd.read_csv("Iris.csv")
columns = list(df_full.columns)
features = columns[:len(columns)-1]
class_labels = list(df_full[columns[-1]])
df = df_full[features]

k = 3
MAX_ITER = 100
n = len(df)
m = 1.7

def initializeMembershipMatrix():
    membership_mat = []
    for i in range(n):
        random_num_list = [random.random() for i in range(k)]
        summation = sum(random_num_list)
        temp_list = [x/summation for x in random_num_list]
        flag = temp_list.index(max(temp_list))
        for j in range(0,len(temp_list)):
            if(j == flag):
                temp_list[j] = 1
            else:
                temp_list[j] = 0

        membership_mat.append(temp_list)
    return membership_mat

def calculateClusterCenter(membership_mat):
    cluster_mem_val = list(zip(*membership_mat))
    cluster_centers = []
    for j in range(k):
        x = list(cluster_mem_val[j])
        xraised = [p ** m for p in x]
        denominator = sum(xraised)
        temp_num = []
        for i in range(n):
            data_point = list(df.iloc[i])
            prod = [xraised[i] * val for val in data_point]
            temp_num.append(prod)
        numerator = map(sum, list(zip(*temp_num)))
        center = [z/denominator for z in numerator]
        cluster_centers.append(center)
    return cluster_centers
```

输出

```
[[75.98113207547169,
  5.928301886792452,
  3.020754716981132,
  3.773584905660376,
  1.192452830188679],
 [72.06122448979592,
  5.8265306122448965,
  3.0734693877551025,
  3.7693877551020405,
  1.1938775510204078],
 [78.47916666666667,
  5.766666666666666,
  3.0708333333333333,
  3.7312499999999997,
  1.2104166666666665]]
```

上述代码使用了鸢尾花数据集，并在此数据集上实现了模糊C均值聚类。采用的簇数为三个，在计算质心之前，我们评估了隶属度函数，并在程序中初始化了最大迭代次数。

## 模糊K均值聚类

模糊K均值算法类似于K均值，不同之处在于K均值算法将一个点分配给单个簇，而在模糊K均值中，一个点可以重叠在两个或多个簇之间。K均值寻求硬聚类，而模糊K均值寻求用于重叠的软聚类，并且可以在n维向量空间中表示。模糊K均值簇中的一个点属于多个簇，与簇中的每个点以及与簇质心具有一定的亲和比例。

## 程序

```python
import numpy as np
import sklearn_extensions as ske
from sklearn_extensions.fuzzy_kmeans import KMedians, FuzzyKMeans, KMeans
from sklearn.datasets.samples_generator import make_blobs

np.random.seed(0)
batch_size = 45
centers = [[1, 1], [-1, -1], [1, -1]]
n_clusters = len(centers)
X, labels_true = make_blobs(n_samples=1200,
                            centers=centers, cluster_std=0.3)

fuzzy_kmeans = FuzzyKMeans(k=5, m=3)
fuzzy_kmeans.fit(X)
print('FUZZY_KMEANS')
print(fuzzy_kmeans.cluster_centers_)
```

### 输出

```
FUZZY_KMEANS
[[-0.80873909 -0.90308475]
 [ 0.97827095  1.02673245]
 [ 0.96087578 -0.70370712]
 [ 1.01157035 -1.11720355]
 [-1.10968477 -1.04841955]]
```

模糊K-均值算法作用于那些具有距离度量的向量，这些向量可以表示为n维向量空间。模糊K-均值算法的输出返回灵活的聚类中心。

## 7.6. 分类

模糊规则可用于文本分类[6, 7]。该系统允许用户将术语指定为内容的层次结构。这些内容可以实现为一组规则。

## 程序

```python
from fuzzy_text_classifier import TextClassifier
tc = TextClassifier()
doc1 = 'In the fuzzy set, an element can be partially in the set'
doc2 = 'A fuzzy set is a set for which elements are being in the set'
doc3 = 'out of the set and partially in the set'
tc.train(doc1, 'fuzzy')
tc.train(doc2, 'elements')
tc.train(doc3, 'set')
doc = 'The values of the member function of the fuzzy logic are in between the one and zero but in the normal set '
ranking = tc.classify(doc)
print(ranking)
```

输出：

```
[{'set': 1.0, 'fuzzy': 0.8219873150105708, 'elements': 0.5034963978829818}]
```

在上面的程序中，我们使用了模糊文本分类器来对文档进行分类。输出是一个列表，包含文本相似度，其中键是类别，值是文档与术语列表之间的相似度程度。

## 程序

```python
from fuzzywuzzy import process
from textblob.classifiers import NaiveBayesClassifier
choices = ['tires', 'doors', 'windows']
userInput = 'spiked tires'
process.extract(userInput, choices, limit=2)
train = [ ('studded tyres', 'studded tires'),
          ('spike tires', 'studded tires'),
          ('spiked tires', 'studded tires'),
          ('blinded windows', 'windows'),
          ('widows', 'windows') ]
test = [('studded tyres', 'studded tires'),
        ('dark windows', 'windows'),
        ('big window', 'windows')]
cl = NaiveBayesClassifier(train)
print(cl.classify('big windows'))
cl.accuracy(test)
```

输出：

```
windows
0.6666666666666666
```

在上面的程序中，我们使用了朴素贝叶斯分类器，通过应用模糊规则来对文档进行分类。输出是一个列表，包含文本相似度，其中键是类别，值是文档与术语列表之间的相似度程度。这种分类技术速度快，适用于处理大量数据，并且可以成功地应用于文本分类。

## 7.7. 模糊关联规则

模糊关联规则[8]利用模糊规则将数值属性转换为模糊属性。模糊关联规则挖掘表示了词频的不同级别阈值。为了从输入中提取模糊关联规则，需要为每个属性创建并评估一个模糊划分。

## 程序

```python
from frules.expressions import Expression as E
from frules.rules import Rule as R
from frules.expressions import ltrapezoid, trapezoid, rtrapezoid
old = E(ltrapezoid(2001, 2008), "old")
new = E(rtrapezoid(2013, 2014), "new")
not_so_old = - (old & new)
strong = E(rtrapezoid(50, 100), "strong")
weak = E(ltrapezoid(50, 100), "weak")
expensive = E(rtrapezoid(25000, 30000), "expensive")
cheap = - expensive
yes = E(lambda yes: float(yes), "yes") |
is_attractive = R(production_year=not_so_old) & R(horsepower=strong)
should_buy = is_attractive & R(price=cheap)
print(should_buy)
```

### 输出

```
((production_year = !(old & new) & horsepower = strong) & price = !expensive)
```

关联规则是通过使用隶属函数来构建的。关联规则可以通过使用`&`和`|`等运算符进行混合，以创建更显著的规则，从而允许模糊推理。输出是以列表形式表示的模糊规则。

## 程序

```python
import numpy as np
import skfuzzy as fuzz
from skfuzzy import control as ctrl
quality = ctrl.Antecedent(np.arange(0, 11, 1), 'quality')
service = ctrl.Antecedent(np.arange(0, 11, 1), 'service')
tip = ctrl.Consequent(np.arange(0, 26, 1), 'tip')
quality.automf(3)
service.automf(3)
tip['low'] = fuzz.trimf(tip.universe, [0, 0, 13])
tip['medium'] = fuzz.trimf(tip.universe, [0, 13, 25])
tip['high'] = fuzz.trimf(tip.universe, [13, 25, 25])
rule1 = ctrl.Rule(quality['poor'] | service['poor'], tip['low'])
rule2 = ctrl.Rule(service['average'], tip['medium'])
rule3 = ctrl.Rule(service['good'] | quality['good'], tip['high'])
for r in (rule1,rule2,rule3):
    print(r)
```

输出：

```
IF quality[poor] OR service[poor] THEN tip[low]
    AND aggregation function : fmin
    OR aggregation function : fmax
IF service[average] THEN tip[medium]
    AND aggregation function : fmin
    OR aggregation function : fmax
IF service[good] OR quality[good] THEN tip[high]
    AND aggregation function : fmin
    OR aggregation function : fmax
```

模糊关联规则是使用IF-THEN规则构建的。构建的规则是：如果服务好，那么质量就好；如果服务差，那么质量就差。模糊关联规则是通过使用上述给定的规则构建的。

## 7.8. 模糊可视化

实现了不同的可视化技术来绘制模糊逻辑和模糊系统。

## 程序

```python
import numpy as np
import skfuzzy as fuzz
import matplotlib.pyplot as plt
x_qual = np.arange(0, 11, 1)
x_serv = np.arange(0, 11, 1)
qual_lo = fuzz.trimf(x_qual, [0, 0, 5])
qual_md = fuzz.trimf(x_qual, [0, 5, 10])
qual_hi = fuzz.trimf(x_qual, [5, 10, 10])
serv_lo = fuzz.trimf(x_serv, [0, 0, 5])
serv_md = fuzz.trimf(x_serv, [0, 5, 10])
serv_hi = fuzz.trimf(x_serv, [5, 10, 10])
fig, (ax0, ax1) = plt.subplots(nrows=2, figsize=(8, 6))
ax0.plot(x_qual, qual_lo, 'b', linewidth=1.5, label='Low')
ax0.plot(x_qual, qual_md, 'g', linewidth=1.5, label='Medium')
ax0.plot(x_qual, qual_hi, 'r', linewidth=1.5, label='High')
ax0.set_title('Fuzzy Rule-1')
ax0.legend()
ax1.plot(x_serv, serv_lo, 'b', linewidth=1.5, label='Low')
ax1.plot(x_serv, serv_md, 'g', linewidth=1.5, label='Medium')
ax1.plot(x_serv, serv_hi, 'r', linewidth=1.5, label='High')
ax1.set_title('Fuzzy Rule-2')
ax1.legend()
for ax in (ax0, ax1):
    ax.spines['top'].set_visible(False)
    ax.spines['right'].set_visible(False)
    ax.get_xaxis().tick_bottom()
    ax.get_yaxis().tick_left()
plt.tight_layout()
```

### 输出

上述程序的输出如图（9）所示。在上面的程序中，绘制了模糊逻辑的隶属函数。这里需要导入`skfuzzy`库。为了绘制这些隶属函数，我们实现了输入和输出数据之间的模糊关系。应用了模糊规则，并将规则映射到已定义的规则中。

![](img/fbe3584684971afd5cb5957e1c909c5e_196_0.png)

图（9）。模糊逻辑的隶属函数。

## 程序

```python
import numpy as np
import matplotlib.pyplot as plt
import skfuzzy as fuzz
x = np.arange(0, 5.05, 0.1)
mfx = fuzz.trapmf(x, [2, 2.5, 3, 4.5])
defuzz_centroid = fuzz.defuzz(x, mfx, 'centroid')
defuzz_bisector = fuzz.defuzz(x, mfx, 'bisector')
defuzz_mom = fuzz.defuzz(x, mfx, 'mom')
defuzz_som = fuzz.defuzz(x, mfx, 'som')
defuzz_lom = fuzz.defuzz(x, mfx, 'lom')
labels = ['centroid', 'bisector', 'mean of maximum',
          'min of maximum','max of maximum']
xvals = [defuzz_centroid,defuzz_bisector,
         defuzz_mom,defuzz_som,defuzz_lom]
colors = ['r', 'b', 'g', 'c', 'm']
ymax = [fuzz.interp_membership(x, mfx, i) for i in xvals]
plt.figure(figsize=(8, 5))
plt.plot(x, mfx, 'k')
for xv, y, label, color in zip(xvals, ymax, labels, colors):
    plt.vlines(xv, 0, y, label=label, color=color)
plt.ylabel('Fuzzy membership')
plt.xlabel('Universe variable (arb)')
plt.ylim(-0.1, 1.1)
plt.legend(loc=2)
plt.show()
```

输出

上述程序的输出如图（10）所示。上述程序与去模糊化相关。模糊逻辑计算用于将模糊值转换回数值。实现了去模糊化技术并进行了绘制。

![](img/fbe3584684971afd5cb5957e1c909c5e_197_0.png)

图（10）。去模糊化。

## 程序

```python
import numpy as np
import skfuzzy as fuzz
from skfuzzy import control as ctrl

quality = ctrl.Antecedent(np.arange(0, 11, 1), 'quality')
service = ctrl.Antecedent(np.arange(0, 11, 1), 'service')
tip = ctrl.Consequent(np.arange(0, 26, 1), 'tip')

quality.automf(3)
service.automf(3)

tip['low'] = fuzz.trimf(tip.universe, [0, 0, 13])
tip['medium'] = fuzz.trimf(tip.universe, [0, 13, 25])
tip['high'] = fuzz.trimf(tip.universe, [13, 25, 25])

rule1 = ctrl.Rule(quality['poor'] | service['poor'], tip['low'])
rule2 = ctrl.Rule(service['average'], tip['medium'])
rule3 = ctrl.Rule(service['good'] | quality['good'], tip['high'])

rule1.view()
```

输出：

上述程序的输出如图（11）所示。为了将这些模糊规则绘制为图形，我们实现了输入与输出数据之间的模糊关系。应用了模糊规则，并将规则映射到已定义的规则中。隶属函数允许有效分辨率提高，并对输入的任意微小变化做出响应。

![](img/fbe3584684971afd5cb5957e1c909c5e_198_0.png)

图（11）。输入与输出之间的模糊关系。

## 程序

```python
import skfuzzy as fuzz
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

sns.set_style("white")
plt.rcParams['font.size'] = 12
plt.rcParams['axes.labelsize'] = 20
plt.rcParams['axes.labelweight'] = 'bold'
plt.rcParams['axes.titlesize'] = 20
plt.rcParams['xtick.labelsize'] = 15
plt.rcParams['ytick.labelsize'] = 15
plt.rcParams['legend.fontsize'] = 15
plt.rcParams['figure.titlesize'] = 20
plt.rcParams['figure.figsize'] = (8, 7)

colors = ['b', 'orange', 'g', 'r', 'c', 'm', 'y',
          'k', 'Brown', 'ForestGreen']
centers = [[1, 3], [2, 2], [3, 8]]
sigmas = [[0.3, 0.5], [0.5, 0.8], [0.5, 0.3]]

np.random.seed(42)  # Set seed for reproducibility

xpts = np.zeros(1)
ypts = np.zeros(1)
labels = np.zeros(1)

for i, ((xmu, ymu), (xsigma, ysigma)) in enumerate(zip(centers, sigmas)):
    xpts = np.hstack((xpts, np.random.standard_normal(200) *
                      xsigma + xmu))
    ypts = np.hstack((ypts, np.random.standard_normal(200) *
                      ysigma + ymu))
    labels = np.hstack((labels, np.ones(200) * i))

fig0, ax0 = plt.subplots()
for label in range(3):
    ax0.plot(xpts[labels == label], ypts[labels == label], '.')
ax0.set_title('Test data')
plt.show()
```

输出：

上述程序的输出如图（12）所示。模糊聚类可用于对多维数据进行聚类，方法是将数据点分配到每个聚类中心的隶属函数中，范围从0到100。输出呈现三个不同的簇。

![](img/fbe3584684971afd5cb5957e1c909c5e_200_0.png)

图（12）。模糊聚类。

## 结论

在本章中，用户可以学习模糊逻辑的基础知识、不同的隶属函数、它们的应用以及挑战。清晰地给出并解释了如何使用模糊逻辑编写Python程序。通过详细的示例，清晰地解释了如何使用模糊隶属函数和模糊规则实现不同的文本挖掘概念，如预处理、特征提取、聚类、关联规则和分类。接下来，还解释了如何使用模糊规则绘制模糊文本挖掘的图表。

## 章节要点

- 使用带有详细解释的示例解释了模糊逻辑、隶属函数、模糊化和去模糊化的基本概念。
- 使用详细的示例解释了Python中用于模糊逻辑的开源库。
- 解释了在Python模糊逻辑文本挖掘中，预处理概念如停用词移除、相似度评分和重复词移除。
- 使用详细的示例解释了如何在模糊文本挖掘中使用模糊规则执行特征提取技术。
- 提供了模糊逻辑文本挖掘中各种模糊聚类概念的算法和详细解释。
- 提供了在模糊文本挖掘中使用模糊规则的不同分类技术。
- 使用Python示例解释了如何在文本挖掘概念中使用模糊规则提取模糊关联规则。
- 使用示例解释了使用隶属函数和模糊规则进行绘图。

## 参考文献

[1] B.C. Arabacioglu, "Using fuzzy inference system for architectural space analysis", *Appl. Soft Comput.*, vol. 10, no. 3, pp. 926-937, 2010. [http://dx.doi.org/10.1016/j.asoc.2009.10.011]

[2] D. Pyle, *Data Preparation for Data Mining*. vol. 1. Morgan Kaufmann Publishers: Los Altos, California, 1999, no. 1, pp. 1-10.

[3] S. Sarangi, M. Sahidullah, and G Saha, "(September 2020). Optimization of data-driven filterbank for automatic speaker verification," *Digital Signal Processing*, vol. 104, no. 1, pp. 10729-10825, 2007.

[4] *Alpaydin, Ethem (2010). Introduction to Machine Learning*. The MIT Press: London, 2017, pp. 110-115.

[5] E. El-Khamy, and A. Rowayda, "Sadek; Mohamed A El-Khoreby. An efficient brain mass detection with adaptive clustered based fuzzy C-mean and thresholding", *2015 IEEE International Conference on Signal and Image Processing Applications (ICSIPA)*, 2015pp. 429-433 [http://dx.doi.org/10.1109/ICSIPA.2015.7412229]

[6] A. Del Amo, J. Montero, and V. Cutello, "On the principles of fuzzy classification", *Proc. 18th North American Fuzzy Information Processing Society Annual Conf*, 1999pp. 675-679 [http://dx.doi.org/10.1109/NAFIPS.1999.781779]

[7] A. Meier, G. Schindler, and N. Werro, "Fuzzy classification on relational databases", In: *Handbook of research on fuzzy information processing in databases Information Science Reference*., pags:586-614., M. Galindo, Ed., , 2008.

190 *Text Analysis with Python: A Research Oriented Guide* Mamta et al.

[http://dx.doi.org/10.4018/978-1-59904-853-6.ch023]

[8] Delgado, Miguel and Marn, Nicols and Snchez, and Daniel and Vila, "Fuzzy association rules: general model and applications", *IEEE*, vol. 11, no. 2, pp. 214-225, 2003.

# 第8章

## 用于文本挖掘的深度学习

**摘要：** 本章介绍深度学习基础、Python中的深度学习实现，以及利用多种深度学习模型（如前馈神经网络、卷积神经网络、多层感知器、循环神经网络和长短期记忆网络）的文本挖掘概念。

**关键词：** 卷积神经网络，前馈神经网络，长短期记忆网络，多层感知器，循环神经网络。

### 8.1. 深度学习基础

深度学习[1]使用多层非处理单元进行特征提取和转换。每一层利用前一层的输出作为输入。使用深度学习处理文本的过程如图（1）所示。

![](img/fbe3584684971afd5cb5957e1c909c5e_203_0.png)

深度学习模型是连续连接的层。第一层称为输入层，最后一层称为输出层，中间的层称为隐藏层。每个隐藏层由神经元组成，这些神经元相互关联。

深度学习分为两种类型。

1. 浅层神经网络：它仅由输入层和输出层之间的一个隐藏层组成。
2. 深度神经网络：它由多于一层组成。

### 神经元

深度学习的基本单元是感知器，即神经网络上的单个神经元。神经元[2]是神经网络的基本组成部分。神经元架构如图（2）所示。

![](img/fbe3584684971afd5cb5957e1c909c5e_204_0.png)

神经元的功能可以通过两个步骤来解释：

1. 加权和计算
2. 将激活函数应用于加权和以对和进行归一化。

神经元根据激活函数线性或非线性工作。

每个网络都有一个输入层、一个输出层和隐藏层。输入层中的神经元数量是数据集中输入变量的数量，输出层中的神经元数量是与每个输入相关的输出数量。隐藏层中的神经元数量是网络中建立的连接数量。

## 激活函数

激活函数[3]是一种数学函数，它在将输出传递到下一层之前，将其转换为非线性格式。激活函数的表示如图（3）所示。表1中给出了与图形和方程相对应的不同激活函数。

![](img/fbe3584684971afd5cb5957e1c909c5e_205_0.png)

图（3）。激活函数。

表1. 不同激活函数对应的图形和方程。

| 名称 | 图形 | 方程 |
| --- | --- | --- |
| 恒等函数 | ![恒等函数图形](image.png) | f(x)=x |
| 二元阶跃函数 | ![二元阶跃函数图形](image.png) | f(x)=\begin{cases} 0, x < 0 \\ 1, x \ge 0 \end{cases} |
| Logistic函数 | ![Logistic函数图形](image1) | $f(x) = \frac{1}{1 + e^{-x}}$ |
| 双曲正切函数 | ![双曲正切函数图形](image2) | $f(x) = \frac{2}{1 + e^{-2x}} - 1$ |
| 反正切函数 | ![反正切函数图形](image3) | $F(x) = \tan^{-1}(x)$ |
| 修正线性单元 | ![ReLU图形](image4) | $f(x) = \begin{cases} 0, & x < 0 \\ 1, & x \ge 0 \end{cases}$ |
| 参数化修正线性单元 | ![PReLU图形](image5) | $f(x) = \begin{cases} \alpha x, & x < 0 \\ x, & x \ge 0 \end{cases}$ |
| 指数线性单元 | ![ELU图形](image6) | $f(x) = \begin{cases} \alpha(e^x - 1), & x < 0 \\ x, & x \ge 0 \end{cases}$ |
| Soft plus函数 | ![图形](plot_image) | f(x)=log_e(1+e^x) |

## 为什么选择深度学习？

1.  当数据集规模增大时，机器学习算法在准确性和性能方面可能变得低效，但深度学习表现更佳。
2.  深度学习在基于图像数据集的分析和预测方面非常有效。
3.  深度学习优于传统方法，因为深度学习技术在图像分类、人脸识别、语音识别等方面比机器学习算法更高效。

## 深度学习的局限性

- 1. 数据标注
- 2. 巨大的训练数据集
- 3. 仅通过观察进行学习。
- 4. 存在偏见问题。

## 深度学习的应用

- 1. 自动驾驶汽车
- 2. 语音控制
- 3. 机器翻译
- 4. 图像生成

## 8.2. 使用Python进行深度学习

Python是一种高级编程语言，广泛应用于生成深度学习算法。

## Keras库

Keras是一个深度学习框架，使实验运行更容易。Keras的特点是简单、灵活和可扩展。它是开源软件，并作为TensorFlow库的接口。导入Keras库的语法是

## 导入Keras

## 程序

### 步骤1. 导入必要的Python Keras库

```python
# Import Keras modules
import numpy as np
from sklearn import datasets
from sklearn.model_selection import train_test_split
from keras import models
from keras import layers
from tensorflow.keras.utils import to_categorical
```

### 步骤2. 加载数据集。在本程序中，使用鸢尾花数据集

```python
## Load the iris dataset
iris = datasets.load_iris()
X = iris.data
y = iris.target
```

### 步骤3. 将数据集划分为训练和测试数据。在本程序中，划分比例为百分之七十七和百分之三十三。

```python
# Create training and test split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.3,
                                                    stratify=y, random_state=42)

# Create categorical labels
train_labels = to_categorical(y_train)
test_labels = to_categorical(y_test)
```

### 步骤4. 构建Keras模型。创建顺序模型并逐层累积。使用dense类设计全连接层。将该层的神经元数量指定为第一个参数，然后指定激活函数。在本示例中，密集层使用的神经元数量为512，并使用ReLU激活函数。

```python
# Create the network
network = models.Sequential()
network.add(layers.Dense(512, activation='relu', input_shape=(4,)))
network.add(layers.Dense(3, activation='softmax'))
```

### 步骤5. 编译Keras模型。指定用于评估权重集的损失函数。在本示例中，使用categorical_crossentropy作为损失函数。如果程序处理分类问题，则使用准确率作为度量标准。

```python
# Compile the network
network.compile(optimizer='rmsprop',
                loss='categorical_crossentropy',
                metrics=['accuracy'])
```

### 步骤6. 拟合Keras模型。使用fit函数在上述构建的模型上拟合模型。此方法使用参数epochs和batch size。Epoch遍历数据集中的所有行。Batch在更新权重之前考虑一个或多个样本数据。本程序的损失为0.36，准确率为87.6。

```python
# Fit the neural network
network.fit(X_train, train_labels, epochs=5, batch_size=40)
```

Epoch 1/5
3/3 [==============================] - 0s 3ms/step - loss: 0.3685 - accuracy: 0.9524
Epoch 2/5
3/3 [==============================] - 0s 3ms/step - loss: 0.3761 - accuracy: 0.8762
Epoch 3/5
3/3 [==============================] - 0s 4ms/step - loss: 0.3639 - accuracy: 0.8857
Epoch 4/5
3/3 [==============================] - 0s 5ms/step - loss: 0.3453 - accuracy: 0.9429
Epoch 5/5
3/3 [==============================] - 0s 4ms/step - loss: 0.3647 - accuracy: 0.8762

## 程序

### 步骤1. 导入必要的Python Keras库

```python
from keras.datasets import imdb
from keras.models import Sequential
from keras.layers import Dense
from keras.layers import LSTM
from keras.layers.embeddings import Embedding
from keras.preprocessing import sequence
```

### 步骤2. 将数据划分为训练和测试数据集，并将数据集限制为5000个单词。训练集和测试集各占50%。

```python
top_words = 5000
(X_train, y_train), (X_test, y_test) = imdb.load_data(num_words=top_words)
```

### 步骤3. 截断和填充输入序列，以便所有序列具有相同的长度以进行建模。学习零值不携带信息，但相同长度的向量可以执行计算。

```python
max_review_length = 50
X_train = sequence.pad_sequences(X_train, maxlen=max_review_length)
X_test = sequence.pad_sequences(X_test, maxlen=max_review_length)
```

### 步骤4. 将单词嵌入为高维数据中的向量。将每个单词映射到一个长度为32的向量。使用具有一个神经元和sigmoid激活函数的密集层作为输出，并预测零或一。本程序中实现的损失和优化器是用于二元分类的二元交叉熵和Adam优化器。

```python
embedding_vecor_length = 16
model = Sequential()
model.add(Embedding(top_words,
                    embedding_vecor_length,
                    input_length=max_review_length))
model.add(LSTM(100))
model.add(Dense(1, activation='sigmoid'))
model.compile(loss='binary_crossentropy',
              optimizer='adam', metrics=['accuracy'])
print(model.summary())
model.fit(X_train, y_train, validation_data=
          (X_test, y_test), epochs=3, batch_size=64)
```

### 步骤5. 使用评估技术来估计程序的执行情况。这留下了90%的准确率，数据的损失为0.25%。

```python
# Final evaluation of the model
scores = model.evaluate(X_test, y_test, verbose=0)
print("Accuracy: %.2f%%" % (scores[1]*100))
```

200 *使用Python进行文本分析：面向研究的指南* Mamta 等人。

```
Model: "sequential"

Layer (type)                 Output Shape              Param #
=================================================================
embedding (Embedding)        (None, 50, 16)            8000
-----------------------------------------------------------------
lstm (LSTM)                   (None, 100)               46800
-----------------------------------------------------------------
dense (Dense)                 (None, 1)                 101
=================================================================
Total params: 54,901
Trainable params: 54,901
Non-trainable params: 0
```

```
Epoch 1/3
16750/16750 [==============================] - 107s - loss: 0.5570 - acc: 0.7149
Epoch 2/3
16750/16750 [==============================] - 107s - loss: 0.3530 - acc: 0.8577
Epoch 3/3
16750/16750 [==============================] - 107s - loss: 0.2559 - acc: 0.9019
Accuracy: 86.79%
```

## 8.3. 前馈神经网络

前馈神经网络[4]是第一个也是最简单的神经网络，是人工神经网络最简单的形式。单隐藏层前馈神经网络如图（4）所示。

![](img/fbe3584684971afd5cb5957e1c909c5e_212_0.png)

图（4）。前馈神经网络。

前馈神经网络由输入层、输出层和多个隐藏层组成，网络中不存在循环结构。输入层的特征数量等于数据集的总维度。训练数据通过前馈神经网络传递，每一层处理数据后，将获得的输出与实际输出进行比较。前馈神经网络通过三个步骤计算数据。

1. 输入与权重的乘法运算
2. 偏置的加法运算
3. 激活

## 1. 输入与权重的乘法运算：

输入值与权重值相乘。假设数据具有输入 (x1, x2, x3)、前馈权重 (w1, w2, w3) 和偏置 (b1, b2, b3)。

结果 = x1*w1 + x2*w2 + x3*w3

## 2. 偏置的加法运算：

在上一步中，已经计算出结果，将该乘积数据与偏置相加。

加权和 = (x1*w1) + b1 + (x2*w2) + b2 + (x3*w3) + b3

## 3. 激活：

此函数将加权和输入映射到神经元的输出结果。

步骤 1. 导入所需的 Python 库

```python
from math import exp
from random import seed
from random import random
```

步骤 2. `initialize_network` 函数创建一个模型，它接受三个参数。第一个参数是输入数量，第二个参数是隐藏层中的神经元数量，第三个参数是输出数量。输出层中的每个神经元都与隐藏层中的每个神经元相连。

```python
# Initialize a network
def initialize_network(n_inputs, n_hidden, n_outputs):
    network = list()
    hidden_layer = [{'weights':[random()
        for i in range(n_inputs + 1)]} for i in range(n_hidden)]
    network.append(hidden_layer)
    output_layer = [{'weights':[random()
        for i in range(n_hidden + 1)]} for i in range(n_outputs)]
    network.append(output_layer)
    return network
```

步骤 3. `activate` 函数计算输入的加权和，其中 weight 是网络权重，inputs 是一个输入，i 是权重的索引。

```python
# Calculate neuron activation for an input
def activate(weights, inputs):
    activation = weights[-1]
    for i in range(len(weights)-1):
        activation += weights[i] * inputs[i]
    return activation
```

步骤 4. 需要在神经元激活后分配激活值。在传递函数中，使用了 sigmoid 激活函数。

```python
# Transfer neuron activation
def transfer(activation):
    return 1.0 / (1.0 + exp(-activation))
```

步骤 5. `forward_propagate` 函数对数据集中的每一行执行前向传播。此函数给出最后一层的输出，名为 `new_inputs` 的数组收集该层的输出，并用作后续层的输入。

```python
# Forward propagate input to a network output
def forward_propagate(network, row):
    inputs = row
    for layer in network:
        new_inputs = []
        for neuron in layer:
            activation = activate(neuron['weights'], inputs)
            neuron['output'] = transfer(activation)
            new_inputs.append(neuron['output'])
        inputs = new_inputs
    return inputs
```

步骤 6. `transfer_derivative` 函数计算导数，该函数将在反向传播误差时使用。

```python
# Calculate the derivative of an neuron output
def transfer_derivative(output):
    return output * (1.0 - output)
```

步骤 7. `backward_propagate_error` 函数实现了反向传播算法。反向传播误差是根据观察到的输出和网络生成的计算输出来评估的。误差从输出层反向传播到隐藏层，分配误差并更新权重。变量 `expected` 是预期输出，索引 output 是神经元的预期值。每个神经元的计算误差存储在变量 `delta` 中。

```python
# Backpropagate error and store in neurons
def backward_propagate_error(network, expected):
    for i in reversed(range(len(network))):
        layer = network[i]
        errors = list()
        if i != len(network)-1:
            for j in range(len(layer)):
                error = 0.0
                for neuron in network[i + 1]:
                    error += (neuron['weights'][j] * neuron['delta'])
                errors.append(error)
        else:
            for j in range(len(layer)):
                neuron = layer[j]
                errors.append(expected[j] - neuron['output'])
        for j in range(len(layer)):
            neuron = layer[j]
            neuron['delta'] = errors[j] * transfer_derivative(neuron['output'])
```

步骤 8. `update_weights` 函数更新网络权重。在完成误差的反向传播后，需要更新网络权重。`l_rate` 是学习率，用于控制权重变化以纠正误差。学习率决定了给定算法的学习速度。

```python
# Update network weights with error
def update_weights(network, row, l_rate):
    for i in range(len(network)):
        inputs = row[:-1]
        if i != 0:
            inputs = [neuron['output'] for neuron in network[i - 1]]
        for neuron in network[i]:
            for j in range(len(inputs)):
                neuron['weights'][j] += l_rate * neuron['delta'] * inputs[j]
            neuron['weights'][-1] += l_rate * neuron['delta']
```

步骤 9. `train_network` 函数训练网络并更新网络。通过考虑预期输出和网络输出来计算平方误差和。

```python
# Train a network for a fixed number of epochs
def train_network(network, train, l_rate, n_epoch, n_outputs):
    for epoch in range(n_epoch):
        sum_error = 0
        for row in train:
            outputs = forward_propagate(network, row)
            expected = [0 for i in range(n_outputs)]
            expected[row[-1]] = 1
            sum_error += sum([(expected[i]-outputs[i])**2
                              for i in range(len(expected))])
            backward_propagate_error(network, expected)
            update_weights(network, row, l_rate)
        print('>epoch=%d, lrate=%.3f, error=%.3f'
              % (epoch, l_rate, sum_error))
```

步骤 10. 以下代码包含一个小数据集，用于测试训练神经网络。

```python
# Test training backprop algorithm
seed(1)
dataset = [[2.7810836,2.550537003,0],
    [1.465489372,2.362125076,0],
    [3.396561688,4.400293529,0],
    [1.38807019,1.850220317,0],
    [3.06407232,3.005305973,0],
    [7.627531214,2.759262235,1],
    [5.332441248,2.088626775,1],
    [6.922596716,1.77106367,1],
    [8.675418651,-0.242068655,1],
    [7.673756466,3.508563011,1]]
```

步骤 11. 训练网络被训练了二十个周期，学习率为 0.5。由于此代码用于二分类，输出层使用了两个神经元。

```python
n_inputs = len(dataset[0]) - 1
n_outputs = len(set([row[-1] for row in dataset]))
network = initialize_network(n_inputs, 2, n_outputs)
train_network(network, dataset, 0.5, 20, n_outputs)
for layer in network:
    print(layer)
```

```
>epoch=0, lrate=0.500, error=6.350
>epoch=1, lrate=0.500, error=5.531
>epoch=2, lrate=0.500, error=5.221
>epoch=3, lrate=0.500, error=4.951
>epoch=4, lrate=0.500, error=4.519
>epoch=5, lrate=0.500, error=4.173
>epoch=6, lrate=0.500, error=3.835
>epoch=7, lrate=0.500, error=3.506
>epoch=8, lrate=0.500, error=3.192
>epoch=9, lrate=0.500, error=2.898
>epoch=10, lrate=0.500, error=2.626
>epoch=11, lrate=0.500, error=2.377
>epoch=12, lrate=0.500, error=2.153
>epoch=13, lrate=0.500, error=1.953
>epoch=14, lrate=0.500, error=1.774
>epoch=15, lrate=0.500, error=1.614
>epoch=16, lrate=0.500, error=1.472
>epoch=17, lrate=0.500, error=1.346
>epoch=18, lrate=0.500, error=1.233
>epoch=19, lrate=0.500, error=1.132
[{'weights': [-1.4688375095432327, 1.850887325439514, 1.0858178629550297], 'output': 0.029980305604426185, 'delta': -0.0059546604162323625},
{'weights': [2.515394649397849, -0.3391927502445985, -0.9671565426390275], 'output': 0.23648794202357587, 'delta': -0.04270059278364587}]
```

当网络训练完成后，结果显示了学习到的权重。

## 8.4. 卷积神经网络（CNN）

CNN [5] 输出固定大小的向量，使其天然适用于分类任务。CNN 中使用的滤波器每次在几个词上滑动。第一个隐藏层将词嵌入一维向量，卷积层使用不同的滤波器大小对嵌入的词向量进行卷积。基本的 CNN 如图（5）所示。

![](img/fbe3584684971afd5cb5957e1c909c5e_219_0.png)

使用 CNN 进行文本挖掘的过程如图（6）所示。CNN 中的初始层显示六个滤波器；第二层每次处理两个词，两个滤波器处理三个词，最后两个滤波器每次处理四个词。第一层学习特征并捕获滤波器。

![](img/fbe3584684971afd5cb5957e1c909c5e_219_1.png)

## 程序

**步骤 1.** 导入基础 Python 库

```
from string import punctuation
from os import listdir
from numpy import array
from keras.preprocessing.text import Tokenizer
from keras.preprocessing.sequence import pad_sequences
from keras.models import Sequential
from keras.layers import Dense
from keras.layers import Flatten
from keras.layers import Embedding
from keras.layers.convolutional import Conv1D
from keras.layers.convolutional import MaxPooling1D
```

**步骤 2.** 加载和清理数据在 `load_doc` 和 `clean_doc` 方法中实现。`load_doc` 加载数据集并准备数据以清理不必要的标记。

```
# load doc into memory
def load_doc(filename):
    # open the file as read only
    file = open(filename, 'r')
    # read all text
    text = file.read()
    # close the file
    file.close()
    return text
```

**步骤 3.** 清理数据包括分割标记、从数据集中删除所有标点符号、删除所有非词典顺序的词、删除停用词，以及从数据集中删除长度小于一个字符的词。`clean_doc` 以数据集中的原始文本作为参数，并返回清理后的标记。

```
# turn a doc into clean tokens
def clean_doc(doc, vocab):
    # split into tokens by white space
    tokens = doc.split()
    # remove punctuation from each token
    table = str.maketrans('', '', punctuation)
    tokens = [w.translate(table) for w in tokens]
    # filter out tokens not in vocab
    tokens = [w for w in tokens if w in vocab]
    tokens = ' '.join(tokens)
    return tokens
```

**步骤 4.** `process_docs` 函数为文档添加一个计数器；它是一个词的字典映射，便于轻松更新和查询。

```
# load all docs in a directory
def process_docs(directory, vocab, is_trian):
    documents = list()
    # walk through all files in the folder
    for filename in listdir(directory):
        # skip any reviews in the test set
        if is_trian and filename.startswith('cv9'):
            continue
        if not is_trian and not filename.startswith('cv9'):
            continue
        # create the full path of the file to open
        path = directory + '/' + filename
        # load the doc
        doc = load_doc(path)
        # clean doc
        tokens = clean_doc(doc, vocab)
        # add to list
        documents.append(tokens)
    return documents
```

**步骤 5.** 词汇表中的每个词都可以用高维数据中的一个向量来表示。词的向量表示可以在训练网络时学习。整数输入映射到单个标记作为向量表示，这些向量是随机的，但在训练过程中，它们会变得更有意义。

```
# load the vocabulary
vocab_filename = 'vocab.txt'
vocab = load_doc(vocab_filename)
vocab = vocab.split()
vocab = set(vocab)
```

```
# load all training reviews
positive_docs = process_docs('txt_sentoken/pos', vocab, True)
negative_docs = process_docs('txt_sentoken/neg', vocab, True)
train_docs = negative_docs + positive_docs
```

**步骤 6.** 使用 `Tokenizer` 类将训练数据编码为整数序列。首先，创建该类的一个实例，然后训练所有被视为训练数据的数据。最后，为训练数据集中的所有标记建立从词到整数的一致映射。

```
# create the tokenizer
tokenizer = Tokenizer()
# fit the tokenizer on the documents
tokenizer.fit_on_texts(train_docs)
```

**步骤 7.** 编码训练数据集中的评论。删除存在频率低的词。检索在评论中出现两次或两次以上的词。将所有电影评论填充到训练数据中最长电影评论的长度。为此，首先使用训练数据上的 `max` 函数找到最长的电影评论。`pad_sequences` 函数通过在末尾累积零值将序列填充到最大长度。然后定义训练数据的类标签，并需要拟合模型以预测电影评论。

```
# sequence encode
encoded_docs = tokenizer.texts_to_sequences(train_docs)
# pad sequences
max_length = max([len(s.split()) for s in train_docs])
Xtrain = pad_sequences(encoded_docs,
                       maxlen=max_length, padding='post')
# define training labels
ytrain = array([0 for _ in range(900)] +
               [1 for _ in range(900)])
```

**步骤 8.** 编码数据，然后填充测试数据，并在训练后评估模型。词汇表的大小是词汇表中的总词数加上一个用于未知词的值。

```
# load all test reviews
positive_docs = process_docs('txt_sentoken/pos', vocab, False)
negative_docs = process_docs('txt_sentoken/neg', vocab, False)
test_docs = negative_docs + positive_docs
# sequence encode
encoded_docs = tokenizer.texts_to_sequences(test_docs)
# pad sequences
Xtest = pad_sequences(encoded_docs, maxlen=max_length, padding='post')
# define test labels
ytest = array([0 for _ in range(100)] + [1 for _ in range(100)])

# define vocabulary size (largest integer value)
vocab_size = len(tokenizer.word_index) + 1
```

**步骤 9.** 使用一个具有 32 个滤波器、ReLU 激活函数和核大小为 8 的 CNN 模型，使用池化层将卷积层的输出减半。然后将模型展平以获取 CNN 提取的特征。最后一层实现 sigmoid 激活函数，对负面评论输出零值，对正面评论输出一值。

```
# define model
model = Sequential()
model.add(Embedding(vocab_size, 100, input_length=max_length))
model.add(Conv1D(filters=32, kernel_size=8, activation='relu'))
model.add(MaxPooling1D(pool_size=2))
model.add(Flatten())
model.add(Dense(10, activation='relu'))
model.add(Dense(1, activation='sigmoid'))
print(model.summary())
```

**步骤 10.** 编译模型，以文档作为输入，然后编码测试数据中的每个词。接下来，用训练数据拟合模型。由于这是一个二元分类问题，它使用二元交叉熵函数和 Adam 优化器来跟踪训练过程中的准确性。

```
# compile network
model.compile(loss='binary_crossentropy',
              optimizer='adam', metrics=['accuracy'])
```

**步骤 11.** 该模型在训练数据上训练 10 个周期。

```
# fit network
model.fit(Xtrain, ytrain, epochs=10, verbose=2)
```

**步骤 12.** 在拟合测试数据后评估模型。此测试数据应包含训练期间未见过的词。

```
# evaluate
loss, acc = model.evaluate(Xtest, ytest, verbose=0)
print('Test Accuracy: %f' % (acc*100))
```

## 程序

**步骤 1.** 导入所需的 Python 库

```
from keras.utils import np_utils
from keras.models import Sequential
from keras.layers import Dense, Flatten, Conv1D, MaxPool1D, Dropout
import matplotlib.pyplot as plt
```

**步骤 2.** 加载数据集。在此程序中，使用鸢尾花数据集。将数据集拆分为训练和测试数据。在此程序中，拆分比例为百分之七十七和百分之三十三。

```
# load iris data
iris = load_iris()
x_train, x_test, y_train, y_test = train_test_split(iris.data,
                                                    iris.target, test_size=0.33, random_state=1)

# The known number of output classes.
num_classes = 3
```

**步骤 3.**

```
# label encoding
encoder = LabelEncoder()
y_train = encoder.fit_transform(y_train)
y_test = encoder.fit_transform(y_test)

# one hot encoding
y_train = keras.utils.to_categorical(y_train, num_classes)
y_test = keras.utils.to_categorical(y_test, num_classes)

# reshape 2D to 3D
x_train = x_train.reshape(100, 4, 1)
x_test = x_test.reshape(50, 4, 1)
```

步骤 4. 构建 Keras 模型。创建顺序模型，并逐层向构建好的模型中添加层。全连接层使用 `dense` 类设计。将该层的神经元数量指定为第一个参数，然后指定激活函数。在此示例中，全连接层使用的神经元数量为 128，并使用 ReLU 激活函数。

```python
# build CNN model
model = Sequential()
model.add(Conv1D(64, 2, input_shape=(4, 1), activation='relu'))
model.add(MaxPool1D(pool_size=2))  # pooling
model.add(Flatten())  # flatten
model.add(Dense(128, activation='relu'))  # fc
model.add(Dropout(0.3))  # dropout
model.add(Dense(num_classes, activation='softmax'))
```

步骤 5. 编译 Keras 模型。指定用于评估权重集的损失函数。在此示例中，使用 `categorical_crossentropy` 作为损失函数。如果程序处理的是分类问题，则使用准确率作为度量指标。本程序中使用的优化器是 Adadelta。

```python
# model compile
model.compile(loss=keras.losses.categorical_crossentropy,
              optimizer=keras.optimizers.Adadelta(),
              metrics=['accuracy'])
```

步骤 6. 训练 Keras 模型。通过在模型上调用 `fit` 函数来训练模型。此方法使用 `epochs` 和 `batch size` 参数。`epoch` 遍历数据集中的所有行。`batch` 在更新权重之前考虑一个或多个样本数据。本程序中使用的 `epochs` 为 5，`batch size` 为 64。

```python
# model.summary()
batch_size = 64
epochs = 5
model = model.fit(x_train, y_train,
                  batch_size=batch_size,
                  epochs=epochs,
                  verbose=2,
                  validation_data=(x_test, y_test))
```

Epoch 1/5
2/2 - 1s - loss: 1.1148 - accuracy: 0.3500 - val_loss: 1.1059 - val_accuracy: 0.2800
Epoch 2/5
2/2 - 0s - loss: 1.0951 - accuracy: 0.4400 - val_loss: 1.1058 - val_accuracy: 0.2800
Epoch 3/5
2/2 - 0s - loss: 1.1019 - accuracy: 0.3900 - val_loss: 1.1056 - val_accuracy: 0.2800
Epoch 4/5
2/2 - 0s - loss: 1.1081 - accuracy: 0.3700 - val_loss: 1.1055 - val_accuracy: 0.2800
Epoch 5/5
2/2 - 0s - loss: 1.0741 - accuracy: 0.3700 - val_loss: 1.1054 - val_accuracy: 0.2800

# 步骤 7. 绘制训练损失

```python
# draw loss
plt.plot(model.history['loss'])
plt.plot(model.history['val_loss'])
plt.title('model train vs validation loss')
plt.ylabel('loss')
plt.xlabel('epoch')
plt.legend(['train', 'validation'], loc='upper right')
plt.show()
```

![](img/fbe3584684971afd5cb5957e1c909c5e_228_0.png)

步骤 8. 评估模型后，打印损失和准确率。

```python
loss, accuracy = model.evaluate(x_test, y_test, verbose=0)
print('Test loss:', loss)
print('Test accuracy:', accuracy)
```

```python
y_pred = model.predict(x_test)
y_pred
```

```
array([[0.48643908, 0.319948  , 0.19361301],
       [0.4624728 , 0.33440676, 0.20312048],
       [0.5007049 , 0.33370772, 0.16558743],
       [0.47881353, 0.32131585, 0.19987065],
       [0.53858244, 0.32445234, 0.13696522],
       [0.4968258 , 0.33090279, 0.1722714 ]])
```

步骤 9. 打印观测值和预测值。

```python
actual = np.argmax(y_test, axis=1)
predicted = np.argmax(y_pred, axis=1)
print(f"Actual: {actual}")
print(f"Predicted: {predicted}")
```

Actual: [0 1 1 0 2 1 2 0 0 2 1 0 2 1 1 0 1 1 0 0 1 1 1 0 2 1 0 0 1 2 1 2 1 2 2 0 1 0 1 2 2 0 2 2 1 2 0 0 0 1

在前向传播中，输入文本通过隐藏层从输入层传递到输出层，并根据观测值测量输出。在反向传播中，通过应用反向传播、链式法则微积分和误差函数的偏导数来反向传播权重和偏置。图 (8) 讨论了使用多层感知器进行文本处理。

![](img/fbe3584684971afd5cb5957e1c909c5e_230_0.png)

图 (8). 使用多层感知器进行文本挖掘。

## 程序

步骤 1. 导入必要的库

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

import keras
from keras.models import Sequential
from keras.layers import Dense, Activation
from keras.optimizers import SGD

from sklearn.metrics import classification_report, confusion_matrix
```

步骤 2. 加载数据集。本程序使用鸢尾花数据集。

```python
df = pd.read_csv("Iris.csv")
```

```python
datos_x = df[['SepalLengthCm', 'SepalWidthCm', 'PetalLengthCm', 'PetalWidthCm']]
datos_y = df['species']
df_sin_escalar = datos_x
```

步骤 3. 对鸢尾花数据集执行必要的预处理。使用 `Standardscaler` 来拟合数据。

```python
from sklearn.preprocessing import StandardScaler
scaler = StandardScaler()
```

```python
datos_x_escalado = scaler.fit_transform(datos_x.values)
df_escalado = pd.DataFrame(datos_x_escalado, index = datos_x.index,
                        columns = datos_x.columns)
```

步骤 4. 将数据集划分为训练数据和测试数据。本程序的划分比例为百分之八十和百分之二十。

```python
from sklearn.model_selection import train_test_split
X_train, X_test, y_train, y_test = \
    train_test_split(df_escalado.values,
                     datos_y, test_size = 0.2, random_state=42)
```

步骤 5. 使用编码器转换数据。

```python
from sklearn import preprocessing
le = preprocessing.LabelEncoder()
y_train = le.fit_transform(y_train)
y_test = le.fit_transform(y_test)
```

```python
y_train = keras.utils.to_categorical(y_train, num_classes = 3)
y_test = keras.utils.to_categorical(y_test, num_classes = 3)
```

步骤 6. 构建 Keras 模型。创建顺序模型并逐层累积。全连接层使用 `dense` 类设计。将该层的神经元数量指定为第一个参数，然后指定激活函数。在此示例中，全连接层使用的神经元数量为 100，并使用 ReLU 激活函数。

```python
model = Sequential()
model.add(Dense(100, activation='relu', input_dim=4))
model.add(Dense(3, activation='softmax'))
sgd = SGD(lr = 0.01, decay = 1e-6, momentum = 0.9, nesterov=True)
model.compile(optimizer=sgd,
              loss='categorical_crossentropy',
              metrics=['accuracy'])
```

步骤 7. 编译 Keras 模型。指定用于评估权重集的损失函数。在此示例中，使用 `categorical_crossentropy` 作为损失函数。如果程序处理的是分类问题，则使用准确率作为度量指标。

步骤 8. 训练 Keras 模型。通过在上述构建的模型上调用 `fit` 函数来训练模型。此方法使用 `epochs` 和 `batch size` 参数。`epoch` 遍历数据集中的所有行。`batch` 在更新权重之前考虑一个或多个样本数据。本程序的损失为 0.37，准确率为 85.27。

```python
history = model.fit(X_train, y_train, epochs = 5, batch_size = 16)
```

```
Epoch 1/5
8/8 [==============================] - 1s 2ms/step - loss: 1.2359 - accuracy: 0.1105
Epoch 2/5
8/8 [==============================] - 0s 3ms/step - loss: 0.8274 - accuracy: 0.6660
Epoch 3/5
8/8 [==============================] - 0s 3ms/step - loss: 0.5876 - accuracy: 0.7476
Epoch 4/5
8/8 [==============================] - 0s 3ms/step - loss: 0.4530 - accuracy: 0.7742
Epoch 5/5
8/8 [==============================] - 0s 3ms/step - loss: 0.3708 - accuracy: 0.8527
```

# 步骤 9. 评估模型

```python
score = model.evaluate(X_test, y_test, verbose = 0)
```

```python
print('Test score:', score[0])
print('Test accuracy:', score[1])
```

```
Test score: 0.3138943016529083
Test accuracy: 0.8999999761581421
```

步骤 10. 模型训练完成后，使用它来进行预测。在测试数据上进行预测以估计未见过的数据。通过执行前向传播来进行预测，从而生成输出作为预测结果。

```python
y_pred = model.predict(X_test)
```

```python
y_test_class = np.argmax(y_test, axis=1)
y_pred_class = np.argmax(y_pred, axis=1)
```

```python
print(classification_report(y_test_class, y_pred_class))
print(confusion_matrix(y_test_class, y_pred_class))
```

## 使用Python进行文本分析：面向研究的指南 Mamta 等人

```
precision    recall  f1-score   support

           0       1.00      1.00      1.00        10
           1       1.00      0.67      0.80         9
           2       0.79      1.00      0.88        11

    accuracy                           0.90        30
   macro avg       0.93      0.89      0.89        30
weighted avg       0.92      0.90      0.90        30

[[10  0  0]
 [ 0  6  3]
 [ 0  0 11]]
```

## 步骤9：绘制准确率和损失

```
df_resultados = pd.DataFrame.from_dict(history.history)
acc = history.history['accuracy']

df_resultados['accuracy'].plot()
```

![](img/fbe3584684971afd5cb5957e1c909c5e_234_0.png)

```
df_resultados['loss'].plot()
```

![](img/fbe3584684971afd5cb5957e1c909c5e_235_0.png)

## 8.6. 循环神经网络 (RNN)

RNN [7 - 9] 具有内部记忆，能够利用先前的输入并进行有效的预测。在RNN中，数据通过一个循环进行驱动：它会考虑当前的输入，以及从先前接收到的输入中所获取的信息。RNN有两个输入，*即*当前输入和最近的过去输入。RNN架构如图（9）所示。

![](img/fbe3584684971afd5cb5957e1c909c5e_235_1.png)

图（9）。RNN架构。

语言模型通过观察文本的过去数据来预测下一个词。用于猜测下一个词的语言模型如图（10）所示。在上面的例子中，语言模型通过考虑最后三个词“students”、“opened”、“their”来预测下一个词。需要记住之前的文本才能预测下一个词。深度学习技术RNN、LSTM、GRU之所以效果良好，是因为这些模型内置了记忆单元。

![](img/fbe3584684971afd5cb5957e1c909c5e_236_0.png)

图（10）。使用RNN预测下一个词。

对于情感分析，RNN通过识别其平台上的不当内容来给出正面或负面的结果。识别过程如图（11）所示。

![](img/fbe3584684971afd5cb5957e1c909c5e_236_1.png)

图（11）。在情感分析中识别不当内容。

语言翻译器使用循环神经网络，循环神经网络中的编码器接收英语句子，然后将其转换为特征向量，RNN解码器输出相应的泰卢固语翻译。序列翻译系统如图（12）所示。

![](img/fbe3584684971afd5cb5957e1c909c5e_237_0.png)

图（12）。编码器RNN和解码器翻译。

## 使用RNN进行文本分类。

要使用RNN对文本进行分类，步骤流程如图（13）所示，遵循以下Python代码。

![](img/fbe3584684971afd5cb5957e1c909c5e_237_1.png)

图（13）。使用RNN进行文本分类。

## 程序

**步骤1.** 导入必要的Python库

```
import numpy as np

import tensorflow_datasets as tfds
import tensorflow as tf

import matplotlib.pyplot as plt
```

```
def plot_graphs(history, metric):
  plt.plot(history.history[metric])
  plt.plot(history.history['val_'+metric], '')
  plt.xlabel("Epochs")
  plt.ylabel(metric)
  plt.legend([metric, 'val_'+metric])
```

**步骤2.** 加载数据集。在此程序中，使用的是iris数据集

```
dataset, info = tfds.load('imdb_reviews', with_info=True,
                        as_supervised=True)
train_dataset, test_dataset = dataset['train'], dataset['test']
```

```
BUFFER_SIZE = 10000
BATCH_SIZE = 64
```

**步骤3.** 将数据集划分为训练数据和测试数据。

```
train_dataset = train_dataset.shuffle(BUFFER_SIZE).
    batch(BATCH_SIZE).prefetch(tf.data.AUTOTUNE)
test_dataset = test_dataset.batch(BATCH_SIZE).
    prefetch(tf.data.AUTOTUNE)
```

**步骤4.** adapt方法设置词汇表层。设置词汇表后，该层可以将文本转换为索引。批次中的扩展序列是索引的零填充张量。上传的原始文本在使用于模型之前需要进行处理。为了处理文本，使用了文本向量化。

```
VOCAB_SIZE = 1000
encoder = tf.keras.layers.experimental.preprocessing.TextVectorization(
    max_tokens=VOCAB_SIZE)
encoder.adapt(train_dataset.map(lambda text, label: text))
```

**步骤5.** Lower_and_strip_punctuation是TextVectorization参数的默认值。缺乏基于字符的处理和有限的词汇表大小会导致未知标记。

```
vocab = np.array(encoder.get_vocabulary())
encoded_example = encoder(example)[:3].numpy()
```

**步骤6.** 使用Sequential构建模型。第一层编码器将文本转换为一系列标记索引。第二层是嵌入层，它为每个词存储一个向量。然后将词索引序列转换为向量序列。RNN通过重复所有数据元素来处理输入。RNN将数据从一个时间步传递到下一个时间步，并从输出传递到下一层的输入。密集层最终处理数据，将向量表示转换为logit，最后对输出进行分类。

```
model = tf.keras.Sequential([
    encoder,
    tf.keras.layers.Embedding(
        input_dim=len(encoder.get_vocabulary()),
        output_dim=64,
        # Use masking to handle the variable sequence lengths
        mask_zero=True),
    tf.keras.layers.Bidirectional(tf.keras.layers.LSTM(64)),
    tf.keras.layers.Dense(64, activation='relu'),
    tf.keras.layers.Dense(1)
])
```

**步骤7.** 在嵌入层中使用掩码来处理变化的序列长度

```
sample_text = ('The movie was cool. The animation and the graphics '
               'were out of this world. I would recommend this movie.')
predictions = model.predict(np.array([sample_text]))
print(predictions[0])
```

```
[0.00924817]
```

```
padding = "the " * 2000
predictions = model.predict(np.array([sample_text, padding]))
print(predictions[0])
```

```
[0.00924817]
```

**步骤8.** 编译Keras模型。指定用于评估权重集的损失函数。在此示例中，使用binary_crossentropy作为损失函数。如果程序处理分类问题，则使用准确率作为度量标准。

```
model.compile(loss=tf.keras.losses.BinaryCrossentropy(from_logits=True),
              optimizer=tf.keras.optimizers.Adam(1e-4),
              metrics=['accuracy'])
```

**步骤9.** 拟合Keras模型。使用fit函数在上述构建的模型上拟合模型。此方法使用参数epochs和batch size。Epoch遍历数据集中的所有行。Batch在更新权重之前考虑一个或多个样本数据。此程序的损失为0.33，准确率为85.68。

```
history = model.fit(train_dataset, epochs=5,
                    validation_data=test_dataset,
                    validation_steps=30)
```

```
Epoch 1/5
391/391 [==============================] - 738s 2s/step - loss: 0.6385 - accuracy: 0.5932 - val_loss: 0.5188 - val_accuracy: 0.7495
Epoch 2/5
391/391 [==============================] - 736s 2s/step - loss: 0.4182 - accuracy: 0.8187 - val_loss: 0.3739 - val_accuracy: 0.8339
Epoch 3/5
391/391 [==============================] - 732s 2s/step - loss: 0.3462 - accuracy: 0.8466 - val_loss: 0.3392 - val_accuracy: 0.8526
Epoch 4/5
391/391 [==============================] - 733s 2s/step - loss: 0.3230 - accuracy: 0.8602 - val_loss: 0.3481 - val_accuracy: 0.8536
Epoch 5/5
391/391 [==============================] - 735s 2s/step - loss: 0.3171 - accuracy: 0.8642 - val_loss: 0.3354 - val_accuracy: 0.8568
```

```
test_loss, test_acc = model.evaluate(test_dataset)
```

```
print('Test Loss:', test_loss)
print('Test Accuracy:', test_acc)
```

```
Test Loss: 0.32952433824539185
Test Accuracy: 0.8638399839401245
```

## 步骤10. 绘制准确率和损失

```
plt.figure(figsize=(16, 8))
plt.subplot(1, 2, 1)
plot_graphs(history, 'accuracy')
plt.ylim(None, 1)
plt.subplot(1, 2, 2)
plot_graphs(history, 'loss')
plt.ylim(0, None)
```

![](img/fbe3584684971afd5cb5957e1c909c5e_242_0.png)

**步骤11.** 模型训练完成后，使用它来进行预测。在测试数据上进行预测以评估未见过的数据。预测是通过执行前向传播来完成的，该传播生成输出作为预测。

```
sample_text = ('This is to test '
               'were out of this world. I would recommend this movie.')
predictions = model.predict(np.array([sample_text]))
```

## 使用RNN生成文本

要使用RNN生成文本，步骤流程如图（14）所示。RNN维护一个内部状态来存储先前的元素。

## 程序

步骤 1. 导入 TensorFlow 和 Keras 库

```python
import tensorflow as tf
from tensorflow.keras.layers.experimental import preprocessing
import numpy as np
import os
import time
```

步骤 2. 从文件中获取数据

```python
path_to_file = tf.keras.utils.get_file('shakespeare.txt')
```

步骤 3. 查找文件长度

```python
# Read, then decode for py2 compat.
text = open(path_to_file, 'rb').read().decode(encoding='utf-8')
# length of text is the number of characters in it
print(f'Length of text: {len(text)} characters')
```

文本长度：1115394 个字符

步骤 4. 对文件进行排序

```python
#The unique characters in the file
vocab = sorted(set(text))
print(f'{len(vocab)} unique characters')
```

65 个唯一字符

步骤 5. 在此步骤中，我们正在对文本进行向量化。在开始训练之前，需要将字符串转换为数值形式。字符串查找层通过将文本分割为标记，将每个字符转换为数字 ID。

```python
example_texts = ['abcdefg', 'xyz']
chars = tf.strings.unicode_split(example_texts, input_encoding='UTF-8')
ids_from_chars = preprocessing.StringLookup(
    vocabulary=list(vocab), mask_token=None)
ids = ids_from_chars(chars)
chars_from_ids = tf.keras.layers.experimental.preprocessing.StringLookup(
    vocabulary=ids_from_chars.get_vocabulary(), invert=True, mask_token=None)
chars = chars_from_ids(ids)
tf.strings.reduce_join(chars, axis=-1).numpy()
```

步骤 6. 将标记转换为字符 ID

```python
def text_from_ids(ids):
    return tf.strings.reduce_join(chars_from_ids(ids), axis=-1)
```

步骤 7. 为了预测字符序列，你需要训练模型。为了猜测结果，需要向模型输入一个字符序列。

```python
all_ids = ids_from_chars(tf.strings.unicode_split(text, 'UTF-8'))
```

步骤 8. 将字符从向量恢复为 ID，并返回 Ragged Tensor 字符。

reduce_join 将字符重新连接成字符串。将文本分割成序列；每个序列包含来自输入文本的 seq_length 个字符，将结果文本分割成 seq_length+1 大小的块。from_tensor_slices 函数将文本向量转换为字符索引序列。

```python
ids_dataset = tf.data.Dataset.from_tensor_slices(all_ids)
```

```python
seq_length = 100
examples_per_epoch = len(text)//(seq_length+1)
```

步骤 9. batch 函数将单个字符转换为所需的大小。

```python
sequences = ids_dataset.batch(seq_length+1, drop_remainder=True)
```

步骤 10. 数据应以（输入，标签）的形式来训练模型，其中输入是现有字符，标签是下一个字符。

```python
def split_input_target(sequence):
    input_text = sequence[:-1]
    target_text = sequence[1:]
    return input_text, target_text
```

步骤 10. 用户定义的函数接受输入序列，复制并移位以对齐每个时间步的标签和输入。

```python
split_input_target(list("Tensorflow"))

dataset = sequences.map(split_input_target)
```

步骤 11. 在将数据输入模型之前，分割数据、打乱数据并将数据分成批次。

```python
# Batch size
BATCH_SIZE = 64
BUFFER_SIZE = 10000
dataset = (
    dataset
    .shuffle(BUFFER_SIZE)
    .batch(BATCH_SIZE, drop_remainder=True)
    .prefetch(tf.data.experimental.AUTOTUNE))
```

```python
# Length of the vocabulary in chars
vocab_size = len(vocab)
# The embedding dimension
embedding_dim = 256
# Number of RNN units
rnn_units = 1024
```

步骤 12. 使用预定义的 Model 子类构建模型。该类有三个层。第一层是嵌入层。它使用具有 embedding_dim 维度的可训练查找表将每个字符 ID 表示为一个向量。第二层是 RNN。第三层是输出 vocab_size 的 Dense 层。

```python
class MyModel(tf.keras.Model):
  def __init__(self, vocab_size, embedding_dim, rnn_units):
    super().__init__(self)
    self.embedding = tf.keras.layers.Embedding(vocab_size,
                                              embedding_dim)
    self.gru = tf.keras.layers.GRU(rnn_units,
                                   return_sequences=True,
                                   return_state=True)
    self.dense = tf.keras.layers.Dense(vocab_size)
  def call(self, inputs, states=None, return_state=False, training=False):
    x = inputs
    x = self.embedding(x, training=training)
    if states is None:
      states = self.gru.get_initial_state(x)
    x, states = self.gru(x, initial_state=states, training=training)
    x = self.dense(x, training=training)
    if return_state:
      return x, states
    else:
      return x
```

步骤 13. 模型查找每个字符的嵌入，以嵌入作为输入运行 RNN，然后利用 Dense 层生成下一个字符。

```python
model = MyModel(
    # Be sure the vocabulary size matches the `StringLookup` layers.
    vocab_size=len(ids_from_chars.get_vocabulary()),
    embedding_dim=embedding_dim,
    rnn_units=rnn_units)

for input_example_batch, target_example_batch in dataset.take(1):
    example_batch_predictions = model(input_example_batch)

model.summary()
```

模型："my_model"

| 层（类型） | 输出形状 | 参数数量 |
| :--- | :--- | :--- |
| embedding (Embedding) | multiple | 16896 |
| gru (GRU) | multiple | 3938304 |
| dense (Dense) | multiple | 67650 |

总参数：4,022,850
可训练参数：4,022,850
不可训练参数：0

步骤 14. 为了获得实际的字符索引，尝试输出分布以从模型中找到预测结果。

```python
sampled_indices = tf.random.categorical(
    example_batch_predictions[0], num_samples=1)
sampled_indices = tf.squeeze(sampled_indices,
                            axis=-1).numpy()
```

步骤 15. 损失函数 `sparse_categorical_crossentropy` 应用于预测的最后一个维度。

```python
loss = tf.losses.SparseCategoricalCrossentropy(from_logits=True)
```

```python
example_batch_loss = loss(target_example_batch,
                         example_batch_predictions)
mean_loss = example_batch_loss.numpy().mean()
print("Prediction shape: ",
      example_batch_predictions.shape,
      " # (batch_size, sequence_length, vocab_size)")
print("Mean loss:        ", mean_loss)

Prediction shape:  (64, 100, 66)
Mean loss:         4.189605
```

```python
tf.exp(mean_loss).numpy()
```

65.996735

步骤 16. compile 方法配置训练过程。

```python
model.compile(optimizer='adam', loss=loss)
```

```
Epoch 1/5
172/172 [==============================] - 885s 5s/step - loss: 2.5340
Epoch 2/5
172/172 [==============================] - 924s 5s/step - loss: 1.9623
Epoch 3/5
172/172 [==============================] - 938s 5s/step - loss: 1.7013
Epoch 4/5
172/172 [==============================] - 905s 5s/step - loss: 1.5485
Epoch 5/5
172/172 [==============================] - 897s 5s/step - loss: 1.4533
```

步骤 17. 为了生成文本，你需要在循环中运行模型并跟踪内部状态。作为新的状态，模型预测下一个字符。

```python
class OneStep(tf.keras.Model):
  def __init__(self, model, chars_from_ids,
                    ids_from_chars, temperature=1.0):
    super().__init__()
    self.temperature = temperature
    self.model = model
    self.chars_from_ids = chars_from_ids
    self.ids_from_chars = ids_from_chars

    # Create a mask to prevent "[UNK]" from being generated.
    skip_ids = self.ids_from_chars(['[UNK]'])[:, None]
    sparse_mask = tf.SparseTensor(
        # Put a -inf at each bad index.
        values=[-float('inf')]*len(skip_ids),
        indices=skip_ids,
        # Match the shape to the vocabulary
        dense_shape=[len(ids_from_chars.get_vocabulary())])
    self.prediction_mask = tf.sparse.to_dense(sparse_mask)
```

@tf.function
def generate_one_step(self, inputs, states=None):
    # 将字符串转换为token ID。
    input_chars = tf.strings.unicode_split(inputs, 'UTF-8')
    input_ids = self.ids_from_chars(input_chars).to_tensor()

    # 运行模型。
    # predicted_logits.shape 是 [batch, char, next_char_logits]
    predicted_logits, states = self.model(inputs=input_ids, states=states,
                                          return_state=True)

    # 只使用最后一个预测。
    predicted_logits = predicted_logits[:, -1, :]
    predicted_logits = predicted_logits/self.temperature
    # 应用预测掩码：防止生成 "[UNK]"。
    predicted_logits = predicted_logits + self.prediction_mask

    # 从输出logits中采样以生成token ID。
    predicted_ids = tf.random.categorical(predicted_logits, num_samples=1)
    predicted_ids = tf.squeeze(predicted_ids, axis=-1)

    predicted_chars = self.chars_from_ids(predicted_ids)

    # 返回字符和模型状态。
    return predicted_chars, states

one_step_model = OneStep(model, chars_from_ids, ids_from_chars)

步骤 18. 为了提高模型准确性，添加另一个RNN层。

```
start = time.time()
states = None
next_char = tf.constant(['ROMEO:'])
result = [next_char]

for n in range(1000):
    next_char, states = one_step_model.generate_one_step(
        next_char, states=states)
    result.append(next_char)

result = tf.strings.join(result)
end = time.time()
print(result[0].numpy().decode('utf-8'), '\n\n' + '_'*80)
print('\nRun time:', end - start)
```

运行时间：2.7064738273620605

Saved_model可以轻松恢复。Saved_model用于恢复步骤模型。

```
tf.saved_model.save(one_step_model, 'one_step')
one_step_reloaded = tf.saved_model.load('one_step')
```

运行时间：4.6916539669036865

## 8.7. 长短期记忆网络 (LSTM)

```
start = time.time()
states = None
next_char = tf.constant(['ROMEO:'])
result = [next_char]

for n in range(1000):
    next_char, states = one_step_model.generate_one_step(
        next_char, states=states)
    result.append(next_char)

result = tf.strings.join(result)
end = time.time()
print(result[0].numpy().decode('utf-8'), '\n\n' + '_'*80)
print('\nRun time:', end - start)
```

RNN的主要缺点是使用短期记忆，因此它们无法保持长期依赖关系，并且在处理较长序列时性能不佳。LSTM [10] 接受三个输入：当前输入数据、来自前一个隐藏状态的短期记忆以及单元状态数据。为了调节数据，单元在将长期和短期数据传递给下一个单元之前使用门控机制。LSTM中有三个门：输入门、遗忘门和输出门。输入门选择哪些数据将被存入长期记忆。遗忘门决定哪些数据应该保留或丢弃。输出门接收当前输入、先前的记忆以及新计算的记忆，以生成新的隐藏状态，该状态将在下一步传递给单元。LSTM的门控信息如图（15）所示，其处理过程如图（16）所示。

![](img/fbe3584684971afd5cb5957e1c909c5e_252_0.png)

图（15）。LSTM门控。

![](img/fbe3584684971afd5cb5957e1c909c5e_252_1.png)

图（16）。使用LSTM进行文本挖掘。

## LSTM中的文本生成

**步骤 1.** 导入TensorFlow和Keras库

```
python
import sys
import numpy
from keras.models import Sequential
from keras.layers import Dense
from keras.layers import Dropout
from keras.layers import LSTM
from keras.callbacks import ModelCheckpoint
from keras.utils import np_utils
```

**步骤 2.** 加载数据集的ASCII形式，并将所有单词转换为小写，以减少训练期间词汇表的学习时间。

```
# 加载ASCII文本并转换为小写
filename = "wonderland.txt"
raw_text = open(filename, 'r', encoding='utf-8').read()
raw_text = raw_text.lower()
# 创建唯一字符到整数的映射，以及反向映射
chars = sorted(list(set(raw_text)))
char_to_int = dict((c, i) for i, c in enumerate(chars))
int_to_char = dict((i, c) for i, c in enumerate(chars))
```

步骤 3. 为了训练数据，需要将字符转换为整数。为此，从数据集中创建一组不同的字符，然后将每个字符映射到整数。为了加快处理速度，我们仍然需要清理数据集。这种清理减少了词汇量并改进了建模过程。

```
# 总结加载的数据
n_chars = len(raw_text)
n_vocab = len(chars)
```

步骤 4. 将数据集分割成预定大小为100个字符长度的子序列，并填充序列，缩短较大的序列。

```
# 准备编码为整数的输入输出对数据集
seq_length = 100
dataX = []
dataY = []
for i in range(0, n_chars - seq_length, 1):
    seq_in = raw_text[i:i + seq_length]
    seq_out = raw_text[i + seq_length]
    dataX.append([char_to_int[char] for char in seq_in])
    dataY.append(char_to_int[seq_out])
n_patterns = len(dataX)
```

步骤 5. 将输入序列转换为LSTM期望的形式。为此使用了reshape函数，并且需要重新缩放整数，以使模式更容易被LSTM网络理解。最后，将输出模式转换为独热编码。配置模型以预测词汇表中字符的概率，从而预测下一个字符。

```
# 将X重塑为 [samples, time steps, features]
X = numpy.reshape(dataX, (n_patterns, seq_length, 1))
# 归一化
X = X / float(n_vocab)
# 对输出变量进行独热编码
y = np_utils.to_categorical(dataY)
```

**步骤 6.** 在此程序中，单个隐藏LSTM层有256个单元，并使用dropout正则化，概率为0.2。全连接层使用SoftMax激活函数来预测字符，并使用Adam优化器来加速过程。

```
# 定义LSTM模型
model = Sequential()
model.add(LSTM(256, input_shape=(X.shape[1], X.shape[2]), return_sequences=True))
model.add(Dropout(0.2))
model.add(LSTM(256))
model.add(Dropout(0.2))
model.add(Dense(y.shape[1], activation='softmax'))
```

**步骤 7.** 将模型拟合到测试数据。使用20个epoch和128个模式的批量大小。

```
model.compile(loss='categorical_crossentropy', optimizer='adam')
```

**步骤 8.** 要进行预测，你需要将随机种子作为输入，创建下一个字符，然后修改种子以生成字符。重复此过程直到预测出新字符。选择一个随机输入模式，然后生成字符。

```
# 选择一个随机种子
start = numpy.random.randint(0, len(dataX)-1)
pattern = dataX[start]

# 生成字符
for i in range(1000):
    x = numpy.reshape(pattern, (1, len(pattern), 1))
    x = x / float(n_vocab)
    prediction = model.predict(x, verbose=0)
    index = numpy.argmax(prediction)
    result = int_to_char[index]
    seq_in = [int_to_char[value] for value in pattern]
    sys.stdout.write(result)
    pattern.append(index)
    pattern = pattern[1:len(pattern)]
```

## 使用LSTM进行文本分类

步骤 1. 导入所需的python库

```
import numpy as np

import tensorflow_datasets as tfds
import tensorflow as tf

import matplotlib.pyplot as plt
```

```
def plot_graphs(history, metric):
    plt.plot(history.history[metric])
    plt.plot(history.history['val_'+metric], '')
    plt.xlabel("Epochs")
    plt.ylabel(metric)
    plt.legend([metric, 'val_'+metric])
```

**步骤 2.** 加载数据集。在此程序中使用电影评论数据集。

```
dataset, info = tfds.load('imdb_reviews', with_info=True,
                        as_supervised=True)
train_dataset, test_dataset = dataset['train'], dataset['test']
```

```
BUFFER_SIZE = 10000
BATCH_SIZE = 64
```

**步骤 3.** 将数据集分割为训练和测试数据。

```
train_dataset = train_dataset.shuffle(BUFFER_SIZE).
            batch(BATCH_SIZE).prefetch(tf.data.AUTOTUNE)
test_dataset = test_dataset.batch(BATCH_SIZE).
            prefetch(tf.data.AUTOTUNE)
```

```
VOCAB_SIZE = 1000
encoder = tf.keras.layers.experimental.
preprocessing.TextVectorization(
    max_tokens=VOCAB_SIZE)
encoder.adapt(train_dataset.map(lambda text, label: text))
```

```
vocab = np.array(encoder.get_vocabulary())
encoded_example = encoder(example)[:3].numpy()
```

**步骤 4.** 构建Keras模型。创建顺序模型并逐层累积。全连接层使用dense类设计。将该层的神经元数量指定为第一个参数，然后指定激活函数。在此示例中，全连接层使用的神经元数量为64，并使用ReLU激活函数。

model = tf.keras.Sequential([
    encoder,
    tf.keras.layers.Embedding(len(encoder.get_vocabulary()),
                              64, mask_zero=True),
    tf.keras.layers.Bidirectional(tf.keras.layers.LSTM(64,
                                                       return_sequences=True)),
    tf.keras.layers.Bidirectional(tf.keras.layers.LSTM(32)),
    tf.keras.layers.Dense(64, activation='relu'),
    tf.keras.layers.Dropout(0.5),
    tf.keras.layers.Dense(1)
])

**步骤 5.** 编译 Keras 模型。指定用于评估权重集的损失函数。在此示例中，实现的损失函数和优化器分别是二元交叉熵和 Adam 优化器。如果程序处理的是分类问题，则使用准确率作为度量指标。

model.compile(loss=tf.keras.losses.BinaryCrossentropy(from_logits=True),
              optimizer=tf.keras.optimizers.Adam(1e-4),
              metrics=['accuracy'])

**步骤 6.** 拟合 Keras 模型。使用 fit 函数对上述构建的模型进行拟合。此方法使用参数 epochs 和 batch size。Epoch 遍历数据集中的所有行。Batch 在更新权重之前考虑一个或多个样本数据。此程序的损失为 0.32，准确率为 88.4。

history = model.fit(train_dataset, epochs=5,
                    validation_data=test_dataset,
                    validation_steps=30)

Epoch 1/5
391/391 [==============================] - 1423s 4s/step - loss: 0.6125 - accuracy: 0.6028 - val_loss: 0.4072 - val_accuracy:
Epoch 2/5
391/391 [==============================] - 1394s 4s/step - loss: 0.3794 - accuracy: 0.8345 - val_loss: 0.3592 - val_accuracy:
Epoch 3/5
391/391 [==============================] - 1388s 4s/step - loss: 0.3336 - accuracy: 0.8582 - val_loss: 0.3409 - val_accuracy:
Epoch 4/5
391/391 [==============================] - 1370s 4s/step - loss: 0.3213 - accuracy: 0.8625 - val_loss: 0.3207 - val_accuracy:
Epoch 5/5
391/391 [==============================] - 1375s 4s/step - loss: 0.3117 - accuracy: 0.8700 - val_loss: 0.3204 - val_accuracy:

test_loss, test_acc = model.evaluate(test_dataset)

print('Test Loss:', test_loss)
print('Test Accuracy:', test_acc)

Test Loss: 0.31587105989456177
Test Accuracy: 0.8516799807548523

**步骤 7.** 模型训练完成后，使用它来进行预测。在测试数据上进行预测，以估计未见过的数据。预测是通过执行前向传播来完成的，该传播生成输出作为预测结果。

sample_text = ('The movie was not good. The animation and the graphics '
               'were terrible. I would not recommend this movie.')
predictions = model.predict(np.array([sample_text]))
print(predictions)

[[-1.4672244]]

**步骤 8.** 绘制准确率和损失图

plt.figure(figsize=(16, 6))
plt.subplot(1, 2, 1)
plot_graphs(history, 'accuracy')
plt.subplot(1, 2, 2)
plot_graphs(history, 'loss')

![](img/fbe3584684971afd5cb5957e1c909c5e_259_0.png)

## 结论

本章将向您介绍使用 Python 进行文本挖掘的深度学习。在本章中，您将学习深度学习的基础知识、不同的激活函数、应用和挑战。清晰地解释了如何使用深度学习编写 Python 程序。通过详细的示例，清晰地解释了使用深度学习激活函数实现文本挖掘概念，如预处理、特征提取、聚类和分类。接下来，解释了深度学习图表的绘制。

## 章节要点

- 深度学习的基本概念、不同的激活函数、其应用和挑战。
- 通过详细示例解释了用于 Python 深度学习的开源库。
- 通过示例清晰地解释了用于文本挖掘的前馈神经网络及其反向传播。
- 解释了多层感知器模型，并使用鸢尾花数据集给出了示例。
- 通过实际应用（*即*，电影评论数据集）解释了用于文本挖掘的卷积神经网络。
- 通过示例清晰地解释了使用循环神经网络进行文本生成和文本分类。
- 通过电影评论数据集清晰地解释了使用长短期记忆网络进行文本挖掘的文本生成和文本分类。

## 参考文献

[1] Yann LeCun, Yoshua Bengio, and Geoffrey Hinton, "Deep learning", *Nature Publishing Group*, vol. 521, no. 7553, pp. 436-444, 2015.
[2] A. Iqbal, A. Sheikh, and T. Karayannis, "DeNeRD: high-throughput detection of neurons for brain-wide analysis with deep learning" *Scientific report*, *Sci. Rep.*, vol. 9, no. 1, pp. 1-13, 2019. [http://dx.doi.org/10.1038/s41598-019-50137-9]
[3] Prajit Ramachandran, Barret Zoph, and Quoc V Le, "Searching for activation functions", *arXiv*, vol. 1, no. 1, 2017.
[4] G. Bebis, and M. Georgiopoulos, "Feed-forward neural networks", *IEEE Potentials*, vol. 13, no. 4, pp. 27-31, 1994. [http://dx.doi.org/10.1109/45.329294]
[5] Alueva MV, Nagornov N.N, Lyakhov PA, Valuev GV, and Chervyakov NI, "Application of the residue number system to reduce hardware costs of the convolutional neural network implementation", *Mathematics and Computers in Simulation*, vol. 177, pp. 232-243, 2020.
[6] T. Hastie, *The Elements of Statistical Learning: Data Mining, Inference, and Prediction*. Springer: New York, NY, 2009. [http://dx.doi.org/10.1007/978-0-387-84858-7]
[7] S. Dupond, "A thorough review on the current advance of neural network structures", *Annu. Rev. Contr.*, vol. 14, pp. 200-230, 2019.
[8] O.I. Abiodun, A. Jantan, A.E. Omolara, K.V. Dada, N.A. Mohamed, and H. Arshad, "State-of-the-art in artificial neural network applications: A survey", *Heliyon*, vol. 4, no. 11, p. e00938, 2018. [http://dx.doi.org/10.1016/j.heliyon.2018.e00938] [PMID: 30519653]
[9] A. Tealab, "Tealab, Ahmed)., “Time series forecasting using artificial neural networks methodologies: A systematic review", *Future Comput. Inform. J.*, vol. 3, no. 2, pp. 334-340, 2018. [http://dx.doi.org/10.1016/j.fcij.2018.10.003]
[10] S. Hochreiter, and J. Schmidhuber, "Long short-term memory", *Neural Comput.*, vol. 9, no. 8, pp. 1735-1780, 1997. [http://dx.doi.org/10.1162/neco.1997.9.8.1735] [PMID: 9377276]

Text Analysis with Python: A Research Oriented Guide, 2022, 249-254

249

## 主题索引

A

算法 1, 5, 9, 13, 62, 81, 84, 86, 88, 118, 121, 126, 127, 128, 132, 203

反向传播 203

计算机 13

遗传 62

智能 1

全聚类成员 175

Anaconda 18, 20, 34

和 Google Co 18, 34

安装 20

苹果设备 7

应用 1, 2, 3, 15, 83, 85, 118, 121, 126, 127, 165, 188, 247

国内 165

文本聚类 126

实时 121, 247

实时文本聚类 126

应用的深度学习技术 11

模糊逻辑系统架构 159

算术运算符 26, 27

汽车 50

B

反向传播误差 203

贝叶斯理论 86

贝尔成员函数 163

二元 87, 212

交叉熵函数 212

向量特征 87

构建计算工具 4

商业组织 48, 51

C

分类问题，二元 212

分类技术 180, 189

自动 81

分类器，朴素贝叶斯 87, 88

聚类预测 122

聚类 6, 9, 121, 122, 126, 127, 128, 129, 134, 138, 139, 159, 174, 177, 188

模糊 121, 159, 174, 188

软 121, 122, 138

聚类算法 121, 122, 126, 127, 128, 132

层次 132

CNN 模型 211

概念，模糊关联规则挖掘 159

卷积神经网络 (CNN) 11, 12, 207, 211, 247

用于文本挖掘 247

清晰集表示 160

交叉熵 197, 214, 220, 228, 236, 245

Cython 18

D

数据 1, 15, 44, 45, 85, 137

档案 1

整数点 137

挖掘 1, 15, 85

可视化 44, 45

数据集 81, 122

准备 81

无标签 122

DBSCAN 算法 126

深度学习 13, 20, 84, 191, 192, 195, 196, 217, 247

激活函数 247

算法 196

框架 196

实现 191

方法 13

优于 195

技术 84, 195, 217

深度神经网络 192

文档 57, 85, 94, 123

排列 85

分类准确率 94

聚类 123

Mamta Mittal, Gopi Battineni, Bhimavarapu Usharani & Lalit Mohan Goyal

版权所有-© 2022 Bentham Science Publishers

## E

肘部法则 130
电子数据 3
元素 15, 31, 155
- 提取 15
- 特征 122
- 列表 31
编码器 12, 225
- 结果 12
- RNN 225
编码，独热 35, 43

## F

人脸识别 195
FCM 库 176
特征 48, 105, 159, 189, 225
- 提取技术 48, 159, 189
- 向量 105, 225
文件路径 36
公式 3, 65, 104, 125, 162, 163, 164
- 离散数学 3
前馈神经网络 200
框架 1, 2, 8, 54, 85, 79
- 计算机化 79
- 编程 85
函数 32, 33, 36, 37, 38, 40, 53, 54, 55, 56, 91, 162, 167, 168, 170, 172, 201, 202
- 网络 201
- 传递 202
- 变换 91
- 三角 162
模糊 121, 128, 139, 174, 175, 177, 181
- 聚类算法 174
- 划分 181
模糊关联规则 159, 181, 182
- 挖掘 181
模糊逻辑 159, 185, 189
- 计算 185
- 系统 159
- 文本挖掘 159, 189
模糊匹配 166
- 算法 166

## G

高斯 152, 163
- 隶属函数 163
- 多元分布 152
谷歌 19, 24, 83, 84
- Colab 窗口 24
- 协作实验室 19
- 翻译应用 83
- 翻译器 84
谷歌的机器翻译 85
GPS 日志 127

## H

层次聚类 133, 134
- 应用 134
- 功能 133
层次关系 133
混合系统 81
超参数 79

## I

图像处理 85
实现文本挖掘概念 247
导入数据集 36
信息 13, 15, 49
- 挖掘 13, 15
- 网站 49
输入 192, 198, 218, 233, 241
- 序列 198, 233, 241
- 文本传递 218
- 变量 192
集成开发环境 (IDEs) 18, 19, 34
逆文档频率 65, 91, 105, 125
鸢尾花 121, 129, 135, 139, 142, 177, 196, 213, 219, 226, 247
- 数据集 121, 129, 135, 139, 142, 177, 196, 213, 219, 226, 247
- 植物 129
- 分类器 118
- 解释，神经 12
- 翻译 195
- 清洗 165

## J

Jupyter notebook 应用 89
Jupyter 21, 22
- notebook 21, 22
- 窗口 22

## K

KNN 算法 104, 105, 129
知识 3, 5, 9, 79, 83, 84, 128
- 计算 128
- 计算机 3
- 基于挖掘 1
- 操作 18, 26, 27, 28, 29, 35

## L

语言 2, 3, 4, 37, 38, 60, 85, 224
- 核心 Python 18, 34
- 框架 3
- 翻译器 224
- 传递 4
潜在语义分析 (LSA) 11
潜在语义索引 (LSI) 126
学习 11, 13
- 应用哲学 11
- 基于过程的支持 13
库，gensim 53, 63
语言学 1, 2, 3, 4
- 计算 3
- 计算机 4
- 感知 4
- 科学 4
- 理论 3
长短期记忆 (LSTM) 191, 224, 239, 240, 241, 243, 247
LSTM 网络 241

## M

机器 5, 9, 12, 68, 80, 81, 82, 91, 118, 123, 165, 195
机器学习 3, 13, 20, 35, 37, 42, 43, 78, 80, 81, 83, 126
- 应用 3
- 基于文本分类 81
- 事实 3
机器学习算法 1, 18, 26, 27, 28, 29, 30, 35, 42, 43, 81, 112, 193, 195
- 计算 128
- 数学函数 42, 193
Matplotlib 库函数 73
均方误差 (MSE) 98
医疗 79, 134
- 成像 134
- 服务行业 79
隶属函数，模糊 161, 165, 188
记忆 31, 83, 88, 239
- 计算 239
- 消耗，低 88
- 长期 239
方法论 6, 11, 50, 84, 85, 104
- 工程 84
- 语言规划 6
方法 98, 195
- 提升 98
- 传统 195
多层感知机 (MLP) 191, 217, 218

## N

朴素贝叶斯 94, 98, 106, 113
- 算法 94
- 分类 98, 106, 113
命名实体识别 (NER) 15
自然语言 3, 51, 79
- 编程 79
- 研究 3
- 工具包 51
自然语言处理 (NLP) 1, 2, 3, 4, 5, 6, 8, 48, 49, 51, 53, 76, 78, 79, 126
- 基于统计 5
k-近邻 (KNN) 78, 84, 104, 105, 106, 108, 109, 111, 113, 116, 118, 119, 121
神经 12, 165, 192
- 语言处理 165
- 网络分析 12
- 网络 192
神经网络 5, 84, 164, 192, 200, 201, 205, 207, 247
- 基于深度学习 5
- 前馈 201
NLP 4, 5, 10, 13
- 和文本挖掘技术 13
- 领域 10
- 知识 4
- 描绘 5
- 系统 5
- 技术 4
NLTK 库 58, 64
文本挖掘结果中的噪声 51
Notebook 19, 20, 22, 23, 24, 25
- Colab 24
数值 5, 30
- 结果 5
- Python 30
NumPy 库 30

## O

独热编码 43, 242
开源库 47, 48, 51, 53, 76, 159, 189, 247
- 用于 Python 深度学习 247
- 用于 Python 模糊逻辑 189

## P

PC 网络 83
PdfFile Reader 57
绘图 44, 96
- 库 44
- 指标 96
极性表示 84
基于种群的元启发式搜索算法 62
公关危机 7
基于原则的垃圾邮件分离设备 83
问题 2, 4, 12, 42, 78, 113, 123, 127, 135, 169, 217
- 不同的业务 78
- 非线性可分 217
流程 12, 49
- 高级 NLP 12
- 文本挖掘流程 49
过程 7, 9, 39, 48, 51, 53, 81, 133, 160, 209, 227, 241, 242
- 推理引擎 160
- 迭代 133
程序 5, 9, 33, 34, 52, 53, 55, 56, 57, 58, 59, 60, 61, 63, 67, 70, 167, 169, 184, 196, 213, 214
- 计算机 5, 9
编程语言 18, 20, 128
Python 18, 19, 34, 45, 78, 94, 121, 196
- 目录 94
- 特性 18
- 实现 78
- Keras 库 196
- 地图绘制库 45
- 数学运算 34
- notebook 19
- 脚本 121
Python 代码 19, 23, 24, 225
- 编辑器 19
Python 库 5, 15, 27, 28, 166, 201, 226
- 主流 NLTK 5
Python 程序 19, 35, 47, 76, 188, 247
- 运行 35
Python 编程 18, 19, 27, 32, 34, 44
- 语言 18, 32, 34, 44

## R

读取文本文件 55
实时预测类别 106
风险管理 51
RNN 过程 227
词干构建 14
Rpython 18
基于规则的系统 81

## S

ScikitLearn 库 30
SciPy 29
- 库 29
- Python 库 29
评分能力 11
屏幕，窗口 23
脚本语言 18
搜索 14, 23
- 引擎 14
- 用于 Google Colab 23
片段，保留关键启发性 10
语义 2, 3, 4, 65, 123
- 计算 3, 4
- 传统 4
- 结构 4
语义含义 65
情感分析 1, 7, 84, 88, 118
情感 7, 50, 92, 224
- 分析 7, 50, 224
- 预测 92
Sentoken 89
- 组织器 89
- 注册表 89
花萼 141
- 长度 141
- 宽度 141
浅层神经网络 192
Sigmoid 隶属函数 164
社交媒体 48, 49, 50, 126
- 平台 126
- 帖子 48, 49, 50
社交网络分析 134
SoftMax 激活函数 242
软件 3, 19, 196
- 开发 19
- 开源 196
空间 15, 30, 44, 55, 68, 90, 112, 113, 128, 134
- 应用领域 113
- 内存 30, 55
- 奇异 90
垃圾邮件 51, 83
- 过滤 51
- 邮件，分离 83
统计 NLP 4
- 关联概率 4
统计技术 3, 4
- 当代 4
统计变换 44
超市销售数据表 36
支持向量机 (SVM) 13, 78, 84, 112, 113, 118, 119
SVM 112, 113
- 算法 112, 113
- 单独 112
系统 10, 81, 83, 160, 165, 179
- 汽车 165
- 诊断 165
- 模糊专家 165
- 模糊推理 165

## T

技术 1, 2, 4, 7, 14, 15, 36, 41, 43, 49, 50, 63, 64, 90, 91, 93, 98, 185
- 提升 98
- 计算语言学 4
- 去模糊化 185
- 不同的预处理 90
- 独热编码 43
- 词干提取 63
文本分析 9, 64
- 功能 9
- 流程 64
- 软件 9
文本分类 78, 81, 85
- 算法 85
- 技术 78, 81
文本聚类分析 126
文本挖掘 13, 159, 188, 189, 207
- 模糊 159, 188, 189
- 过程 13, 207
- 抓取 54
文本挖掘 1, 13, 47, 49, 50, 57, 76
- 算法 49
- 分析 49
- 函数 1
- 预处理技术 57
- 技术 13, 47, 76
- 技术 50
交通聚类 127
训练 92, 206, 237
- 和测试数据集 92
- 网络 206
- 流程 237
Twitter 允许组织 84

## V

验证目的 81
值 28, 33, 36, 37, 40, 55, 85, 86, 105, 106, 125, 138, 145, 159, 160, 161, 162, 166, 170, 174, 175, 185, 227
- 二进制 161
- 上限 28
- 质心 174
- 默认 33, 227
- 模糊 159, 160, 185
- 隶属 145, 175
- 数值 160, 162, 185
变量 37, 38, 46, 58, 161
- 独立 46
- 内部 37, 38
- 语言 161
- str 58
可视化数据库 44
漏洞 128, 165
- 模糊逻辑管理 165

## W

网络 1, 6, 7, 20, 51, 54, 78, 79, 83
- 引擎 79
- 增长药物 6
- 页面，Anaconda 20
加权因子 124
权重 65, 68, 197, 201, 202, 214, 218, 220, 228, 229, 245
- 前馈 201
维基百科 75
- 内容 75
- 库 75
- 页面 75
Windows 18, 20, 21
- 系统 18
词 6, 8, 9, 14, 57, 58, 59, 64, 65, 82, 87, 91, 92, 105, 123, 124, 125, 126, 169, 199, 207, 209, 210, 212
- 词袋 64, 65, 82
- 云 75
- 聚类 123
- 重复 169
- 嵌入模型 91
- 模型，词袋 91, 92
- 词义消歧 6, 8, 9
- 技术 64
词云 8, 73, 74, 75, 76
- 函数 74
- 图像 73
工作流框架 1
在文本分类中的工作 105
WRatio 函数 168, 170, 173

## Z

零填充张量 227

## Mamta Mittal

Mamta Mittal博士目前在德里技能与创业大学（隶属德里国家首都区政府）担任数据与数据科学系主任及副教授。她于2001年获得帕蒂亚拉塔帕尔大学计算机科学与工程博士学位、法里达巴德YMCA计算机科学与工程硕士（荣誉学位）以及库鲁克谢特拉大学库鲁克谢特拉分校计算机科学与工程学士学位。她拥有20年教学经验，专注于数据挖掘、机器学习、数据库管理系统和数据结构领域。Mittal博士是计算机学会终身会员，在SCI、SCIE和Scopus索引期刊上发表及投稿超过100篇研究论文。她在人工智能、物联网和深度学习领域持有五项专利和两项著作权。Mittal博士曾与施普林格、IOS出版社、爱思唯尔和CRC出版社等知名出版机构合作编撰/撰写多部著作，并正在主持德里科学技术部批准的项目“基于物联网的中型自动驾驶车辆混合导航模块开发”，获得250万印度卢比研究资助。目前，她指导机器学习、计算机视觉和深度学习方向的博士研究生。她担任美国泰勒弗朗西斯集团旗下CRC出版社《健康信息学与医疗保健：运用人工智能与智能计算》及《未来计算中的边缘人工智能》丛书系列编辑。Mittal博士是InterScience、Bentham Science、施普林格和爱思唯尔的编委会成员，并多次担任国际会议主席。她同时担任SCI索引期刊《地球信息科学》（施普林格）和《Dyna》（西班牙）的副主编。

## Gopi Battineni

Gopi Battineni博士是意大利卡梅里诺大学医药与健康产品科学学院研究员。他先后获得贾瓦哈拉尔·尼赫鲁科技大学卡基纳达分校电子与通信工程学士学位（一等荣誉）、英国谢菲尔德哈勒姆大学计算机科学与工程硕士学位（荣誉）、法国波尔多大学企业工程硕士学位（荣誉）以及卡梅里诺大学“同一健康”方向博士学位。其研究领域涵盖远程医疗、流程挖掘、自然语言处理、数据挖掘、大数据和机器学习。Battineni博士是欧洲研究委员会成员，在SCI、SCIE和Scopus索引期刊发表超过65篇研究论文，并多次出席国际学术会议、研讨会及特邀讲座。他担任爱思唯尔、MDPI、Wiley、Dove、Plus One等多家知名出版机构国际期刊审稿人，并主持国际会议。

## Bhimavarapu Usharani

B. Usharani博士目前在安得拉邦瓦德斯瓦拉姆科内鲁·拉克什马亚教育基金会计算机科学与工程系任职。她正在该基金会攻读计算机科学与工程博士学位，此前已完成贾瓦哈拉尔·尼赫鲁技术大学卡基纳达分校计算机科学与工程硕士学位。她拥有13年教学经验，专注于数据挖掘、机器学习、深度学习和数据结构领域，在SCI、SCIE和Scopus索引期刊发表及投稿超过40篇研究论文。她曾撰写12本关于CPP、Java、Python、HTML、CSS等编程语言的著作。

## Lalit Mohan Goyal

Lalit Mohan Goyal博士毕业于新德里贾米亚米利亚伊斯兰尼亚大学计算机工程专业，此前获得新德里古鲁·戈宾德·辛德拉德拉普拉沙大学信息技术硕士（荣誉学位）以及库鲁克谢特拉大学库鲁克谢特拉分校计算机工程学士（荣誉学位）。他在计算理论、并行与随机算法、分布式数据挖掘及云计算领域拥有19年教学经验。他曾主持印度医学研究委员会（德里）资助项目，在SCI和Scopus索引期刊及会议发表多篇研究论文，两项专利已在线公开。他担任多家知名期刊与会议审稿人，多次在教师发展计划和会议上发表特邀演讲。目前任职于法里达巴德YMCA J.C. Bose科技大学计算机工程系。