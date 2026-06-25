# Python 文本分析蓝图：基于机器学习的常见现实世界（NLP）应用解决方案






![](img/2a74631bb6f3184c0f288fb668d3a3ca_0_0.png)



将文本转化为有价值的信息，对于寻求竞争优势的企业至关重要。随着自然语言处理（NLP）的最新进展，用户现在有许多选项来解决复杂的挑战。但并非总是清楚哪些NLP工具或库适合企业的需求——或者应该使用哪些技术以及按什么顺序使用。

> “这正是我希望在研究初期就拥有的书。内容扎实，研究深入，并辅以可复制的实践案例，这些案例适用于各种需要机器学习的业务场景。”
— K.V.S. Dileep
GreyAtom 项目开发主管

这本实用的书籍为数据科学家和开发人员提供了文本分析和自然语言处理常见任务的最佳实践解决方案蓝图。作者 Jens Albrecht、Sidharth Ramachandran 和 Christian Winkler 提供了真实世界的案例研究和详细的Python代码示例，帮助您快速上手。

- 从API和网页中提取数据
- 为统计分析和机器学习准备文本数据
- 使用机器学习进行分类、主题建模和摘要生成
- 解释AI模型和分类结果
- 使用词嵌入探索和可视化语义相似性
- 识别产品评论中的客户情感
- 基于命名实体及其关系创建知识图谱

**Jens Albrecht** 是纽伦堡技术学院计算机科学系的全职教授。他的工作领域是数据管理和分析，重点是文本。

**Sidharth Ramachandran** 领导一个数据科学家团队，为消费品行业构建数据产品。他在电信、银行和市场营销领域拥有超过10年的软件工程和数据科学经验。

**Christian Winkler** 是一名数据科学家和机器学习架构师。他拥有理论物理学博士学位，并在大数据和人工智能领域工作了20年。

# 对《使用Python进行文本分析的蓝图》的赞誉

> 这正是我希望在研究初期就拥有的书。内容扎实，研究深入，并辅以可复制的实践案例，这些案例适用于各种需要机器学习的业务场景。

—K.V.S. Dileep, GreyAtom 项目开发主管

> 对于任何希望高效进入文本分析世界的人来说，这都是一本极好的书。书中充满了精心设计的示例，可以快速启动使用文本分析和自然语言处理开发实际应用程序的过程。

—Marcus Bender, 杰出解决方案工程师兼Oracle Fellow

> 作者全面介绍了当今任何生产系统中使用的所有与文本分析和NLP相关的有用方法和技术。所有数据集和用例都源于现实生活中的问题，这将帮助读者理解大型组织如何解决复杂的业务问题。

—Dr. Soudip Roy Chowdhury, Eugenie.ai 联合创始人兼首席执行官

> 文本分析作为一个领域正在取得巨大进展，这要求在构建文本相关应用程序时具备坚实的基础。本书通过详细的概念和蓝图，帮助在现实数据集上实现多个应用程序，从而实现这一目标。

—Kishore Ayyadevara, ML和AI书籍作者

> 将工程学科的系统性要求与数据科学的响应性本质无缝融合。本文献给认真的数据工程师，并在企业项目的规范性与创新技术和探索性场景之间取得了平衡。

—Craig Trim, Causality Link 高级工程师

> 这本书弥合了狂热地谷歌搜索并希望它有效，与直接知道它会有效之间的鸿沟。极其代码驱动的布局，结合清晰的方法和方法名称，是节省您大量时间和精力的完美组合。

—Nirant Kashlwal, Verloop.io

> 这本书质量很高，非常实用，并教授了必要的基础知识。

—Oliver Zeigermann, 书籍和视频课程作者及机器学习实践者





![](img/2a74631bb6f3184c0f288fb668d3a3ca_4_0.png)











































## 前言

文字是一种强大的东西。古代苏美尔人发明了第一种书面语言，而古腾堡印刷机的引入使得文字能够将知识和启蒙传播到世界各地。语言对人类思维实际上如此重要，以至于人类学家声称，我们进行复杂推理的能力与我们发展语言的能力是同步进化的。以文本形式表达的语言捕捉了人类大部分的思想、行为和行动，我们的生活正日益被其主导。我们通过电子邮件与同事沟通，通过即时通讯工具与朋友和家人交流，并使用社交媒体工具与志同道合的人互动。领导者通过被记录为文本的演讲（和推文）激励着庞大的人群，领先的科研人员通过发表的研究论文传达他们的发现，公司通过季度报告传达其经营状况。甚至这本书也是通过文字来传播知识的。分析和理解文本使我们能够获取知识并做出决策。文本分析是关于编写能够分析以文本形式存在的大量信息的计算机程序。在购买产品或光顾餐厅之前，我们会阅读客户评论。然后，公司可以利用这些相同的评论来改进他们的产品或服务。出版商可以分析互联网上的讨论，以在委托编写某本关于特定编程语言的书籍之前评估其需求。

与其它类型的数据相比，计算机理解文本要困难得多。虽然存在语法规则和句子构成指南，但这些规则往往没有被严格遵守，并且在很大程度上依赖于上下文。即使语法正确，机器也很难正确解释文本。一个人在发推文时选择的词语与撰写电子邮件表达相同想法时会大不相同。统计技术和机器学习算法的最新进展使我们能够克服许多这样的障碍，从文本数据中提取价值。新模型能够比以前仅基于词频的方法更好地捕捉文本的语义含义。但也有许多商业任务，这些简单的模型表现得出奇地好。

例如，在我们一个客户项目中，一家家电制造商通过分析产品评论，了解了影响客户购买的关键主题，并调整了他们的营销信息以聚焦于这些方面。在另一个案例中，一家电子商务零售商使用深度神经网络对客户查询进行分类，并将其路由到正确的部门以加快解决速度。一家研发公司通过分析科学期刊的摘要，检测到了新材料的趋势，并相应地调整了他们的研究方向。一家时尚公司通过查看社交网络上的帖子，识别出了其客户群体中的主要话题。通过这本书，我们试图将我们在这些以及许多其他项目中的经验转化为蓝图，你可以轻松地在自己的项目中重用。

## 本书的方法

本书旨在支持数据科学家和开发人员，使他们能够快速进入文本分析和自然语言处理领域。因此，我们将重点放在开发实用的解决方案上，这些方案可以作为你日常业务中的蓝图。根据我们的定义，蓝图是针对常见问题的最佳实践解决方案。它是一个模板，你可以轻松复制并调整以供重用。对于这些蓝图，我们使用了用于数据分析、自然语言处理和机器学习的生产就绪型Python框架。尽管如此，我们也介绍了底层的模型和算法。

我们不期望你在自然语言处理领域有任何先验知识，但会为你提供必要的背景知识，以便你快速入门。在每一章中，我们都会解释和讨论针对相应任务的不同解决方案及其潜在的优势和劣势。因此，你不仅将获得关于如何解决某类问题的知识，还将获得一套即用型蓝图，你可以根据自己的数据和需求进行定制。

13章中的每一章都包含一个针对文本分析特定方面的独立用例（见表P-1）。基于一个示例数据集，我们逐步开发和解释这些蓝图。

表P-1. 章节概览

| 章节 | 数据集 | 库 |
| :--- | :--- | :--- |
| **第1章，*从文本数据中获取早期洞察***<br>开始对文本数据进行统计探索 | 联合国大会辩论 | Pandas, Regex |
| **第2章，*使用API提取文本洞察***<br>使用不同的Python模块从流行的API中提取数据 | GitHub, Twitter, 和 Wikipedia API | Requests, Tweepy |
| **第3章，*抓取网站并提取数据***<br>使用Python库下载网页并提取内容 | 路透社网站 | Requests, Beautiful Soup, Readability-lxml, Scrapy |
| **第4章，*为统计和机器学习准备文本数据***<br>数据清洗和语言处理简介 | Reddit自我帖子 | Regex, spaCy |
| **第5章，*特征工程与句法相似性***<br>特征和向量化简介 | ABC新闻的100万条标题 | scikit-learn, NumPy |
| **第6章，*文本分类算法***<br>使用机器学习算法对软件缺陷进行分类 | Java开发工具缺陷报告 | scikit-learn |
| **第7章，*如何解释文本分类器***<br>解释模型和分类结果 | Java开发工具缺陷报告 | scikit-learn, Lime, Anchor, ELI5 |
| **第8章，*无监督方法：主题建模与聚类***<br>使用无监督方法获取对文本的无偏见洞察 | 联合国大会辩论 | scikit-learn, Gensim |
| **第9章，*文本摘要***<br>使用基于规则和机器学习的方法创建新闻文章和论坛帖子的简短摘要 | 路透社新闻文章, 旅游论坛帖子 | Sumy, scikit-learn |
| **第10章，*使用词嵌入探索语义关系***<br>使用词嵌入探索和可视化特定数据集中的语义相似性 | Reddit自我帖子 | Gensim |
| **第11章，*对文本数据执行情感分析***<br>识别亚马逊产品评论中的客户情感 | 亚马逊产品评论 | Transformers, scikit-learn, NLTK |
| **第12章，*构建知识图谱***<br>如何使用预训练模型和自定义规则抽取命名实体及其关系 | 关于并购的路透社新闻 | spaCy |
| **第13章，*在生产环境中使用文本分析***<br>将情感分析蓝图作为API部署和扩展到Google云平台 | | FastAPI, Docker, conda, Kubernetes, gcloud |

主题的选择反映了我们日常文本分析工作中最常见的问题类型。典型任务包括数据获取、统计数据探索以及监督和无监督机器学习的使用。业务问题范围从内容分析（“人们在谈论什么？”）到自动文本分类。

## 前提条件

在本书中，你将学习如何使用Python生态系统高效地解决文本分析问题。我们将详细解释所有特定于文本分析和机器学习的概念，但假设你已经具备Python的基础知识，包括像Pandas这样的基础库。你还应该熟悉Jupyter笔记本，以便在阅读本书时可以尝试代码。如果不熟悉，请查看 [learnpython.org](https://learnpython.org)、[docs.python.org](https://docs.python.org) 或 [DataCamp](https://www.datacamp.com) 上的教程。

尽管我们解释了所使用算法的一般思想，但我们不会过多地深入细节。你应该能够理解示例并重用代码。

## 需要了解的一些重要库

每个数据分析项目都始于数据探索和数据处理。对于这些任务，最流行的Python库无疑是*Pandas*。它提供了丰富的功能来访问、转换、分析和可视化数据。如果你从未使用过这个框架，我们建议在阅读本书之前，先查看官方介绍*10分钟入门Pandas*，或互联网上其他可用的免费教程。

多年来，*scikit-learn*一直是Python的机器学习工具包。它实现了大量监督和无监督机器学习算法，以及许多用于数据预处理的函数。我们在多个章节中使用scikit-learn将文本转换为数值向量，并进行文本分类。

然而，当涉及到深度神经网络模型时，像PyTorch或TensorFlow这样的框架显然优于scikit-learn。我们没有直接使用这些库，而是在第11章中使用了Hugging Face的*Transformers库*进行情感分析。自BERT发布以来，¹基于Transformer的模型在需要理解文本含义的任务上超越了以往的方法，而Transformers库提供了对许多预训练模型的便捷访问。

我们最喜欢的自然语言处理库是*spaCy*。自2016年首次发布以来，spaCy的用户群不断增长。尽管是开源的，但它主要由Explosion公司开发。针对词性标注、依存句法分析和命名实体识别的预训练神经语言模型支持多种语言。我们使用spaCy 2.3.2版本开发了本书，特别是用于数据准备（第4章）和知识抽取（第12章）。在本书出版时，spaCy 3.0将会发布，它包含全新的、基于Transformer的模型，支持在PyTorch和TensorFlow中使用自定义模型，以及定义端到端工作流的模板。

我们使用的另一个NLP库是Gensim，由Radim Řehůřek维护。Gensim专注于语义分析，并提供了学习主题模型（第8章）和词嵌入（第10章）所需的一切。

还有许多其他自然语言处理库可能很有帮助，但在本书中未提及或仅简要提及。这些包括NLTK（功能丰富的Python NLP库鼻祖）、TextBlob（易于上手）、斯坦福大学的Stanza和CoreNLP，以及Flair（用于高级任务的最先进模型）。我们的目标不是对所有现有库进行概述，而是选择并解释那些在我们项目中效果最好的库。

> 1 Devlin, Jacob, et al., “BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding.” 2018. https://arxiv.org/abs/1810.04805.

## 推荐阅读书籍

由于我们专注于针对用例的实用解决方案，你可能希望查阅一些额外的书籍以获取更多细节或我们未涵盖的主题。以下是一些与本书配合阅读的推荐书籍：

- *Practical Natural Language Processing* by Sowmya Vajjala, Bodhisattwa Majumder, Anuj Gupta, and Harshit Surana (O’Reilly, 2020), ISBN 978-1-492-05405-4.
- *Natural Language Processing in Action* by Hobson Lane, Cole Howard, and Hannes Hapke (Manning Publications, 2019), ISBN 978-1-617-29463-1.
- *Mining the Social Web, 3rd Edition* by Matthew A. Russell and Mikhail Klassen (O’Reilly, 2019), ISBN 978-1-491-98504-5.
- *Applied Text Analysis with Python* by Benjamin Bengfort, Rebecca Bilbro, and Tony Ojeda (O’Reilly 2018), ISBN 978-1-491-96304-3.
- *Python for Data Analysis, 2nd Edition* by Wes McKinney (O’Reilly, 2017), ISBN 978-1-491-95766-0.

## 本书使用的约定

本书使用以下排版约定：

- *斜体*
    表示新术语、URL、电子邮件地址、文件名和文件扩展名。
- **等宽字体**
    用于程序清单，以及在段落中引用程序元素，如变量或函数名、数据库、数据类型、环境变量、语句和关键字。
- **等宽粗体**
    显示用户应原样输入的命令或其他文本。
- *等宽斜体*
    显示应替换为用户提供的值或由上下文确定的值的文本。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_19_0.png)

此元素表示提示或建议。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_19_1.png)

此元素表示一般性说明。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_19_2.png)

此元素表示警告或注意事项。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_19_3.png)

此元素表示蓝图。

## 使用代码示例

蓝图的全部目的就是被复制。因此，我们在我们的[GitHub仓库](https://github.com)中提供了本书开发的所有代码。

对于每一章，你都会找到一个可执行的Jupyter笔记本，其中包含本书的代码，以及可能省略的一些额外函数或蓝图。该仓库还包含必要的数据集和一些额外信息。

运行笔记本最简单的方法是在[Google Colab](https://colab.research.google.com)上，这是Google的公共机器学习云平台。你甚至不需要在本地计算机上安装Python；只需点击GitHub上相应章节的Colab链接（需要Google账户）。但是，我们也在GitHub仓库中添加了设置自己的（虚拟）Python环境的说明。我们设计Jupyter笔记本的方式允许你在本地和Google Colab上运行它们。

库、数据和网站都在不断变化。因此，书中逐字逐句的代码在未来可能无法正常运行。为了克服这一点，我们将保持仓库的更新。如果你发现任何技术问题或对如何改进代码有建议，请毫不犹豫地在仓库中创建问题或向我们发送拉取请求。

如果你有技术问题或使用代码示例时遇到问题，请发送电子邮件至*bookquestions@oreilly.com*。对于技术问题，我们建议[在GitHub仓库中创建问题](https://github.com/)，并参考O’Reilly的勘误页面以获取书中的错误。

本书旨在帮助你完成工作。一般来说，如果本书提供了示例代码，你可以在你的程序和文档中使用它。除非你复制了大部分代码，否则你不需要联系我们获得许可。例如，编写一个使用本书中多个代码块的程序不需要许可。销售或分发O’Reilly书籍中的示例需要许可。通过引用本书和引用示例代码来回答问题不需要许可。将本书中大量的示例代码纳入你的产品文档中需要许可。

你可以在自己的项目中自由使用我们的代码，无需请求许可。特别是如果你公开重新发布我们的代码，我们感谢注明出处。注明出处通常包括标题、作者、出版商和ISBN。例如：“*Blueprints for Text Analytics Using Python* by Jens Albrecht, Sidharth Ramachandran, and Christian Winkler (O’Reilly, 2021), 978-1-492-07408-3。”

如果你觉得你对代码示例的使用超出了合理使用或上述许可的范围，请随时通过*permissions@oreilly.com*联系我们。

## O’Reilly在线学习

![](img/2a74631bb6f3184c0f288fb668d3a3ca_20_0.png)

40多年来，*O’Reilly Media*一直提供技术和商业培训、知识和见解，以帮助公司取得成功。

我们独特的专家和创新者网络通过书籍、文章和我们的在线学习平台分享他们的知识和专业知识。O’Reilly的在线学习平台为你提供按需访问的实时培训课程、深入的学习路径、交互式编码环境，以及来自O’Reilly和200多家其他出版商的大量文本和视频。更多信息，请访问[http://oreilly.com](http://oreilly.com)。

## 联系我们

请将有关本书的评论和问题寄给出版商：

O’Reilly Media, Inc.
1005 Gravenstein Highway North
Sebastopol, CA 95472
800-998-9938 (in the United States or Canada)

我们为本书设有一个网页，用于列出勘误、示例以及任何补充信息。您可以通过 [https://oreil.ly/text-analytics-with-python](https://oreil.ly/text-analytics-with-python) 访问此页面。

如需对本书发表评论或提出技术问题，请发送电子邮件至 [bookquestions@oreilly.com](mailto:bookquestions@oreilly.com)。

有关我们图书和课程的新闻与信息，请访问 [http://oreilly.com](http://oreilly.com)。

在 Facebook 上找到我们：[http://facebook.com/oreilly](http://facebook.com/oreilly)

在 Twitter 上关注我们：[http://twitter.com/oreillymedia](http://twitter.com/oreillymedia)

在 YouTube 上观看我们：[http://youtube.com/oreillymedia](http://youtube.com/oreillymedia)

## 致谢

撰写一本书是一项挑战，不仅对作者如此，对他们的家人和朋友也是如此。我们所有人都预料到这需要大量时间，但当我们为每一章构思内容时，所需时间之多仍让我们感到惊讶。由于我们都有全职工作，讨论、编码、写作和修改的时间只能从陪伴家人的时间中挤出。

与 O'Reilly 合作对我们所有人来说都是一件非常愉快的事。从最初的提案、写作期间到制作阶段，我们享受与专业人士合作的过程，并从他们的提示和建议中受益匪浅。对我们而言，最紧张的时期是撰写各个章节。在此期间，我们的开发编辑 Amelia Blevins 给予了我们完美的支持。没有她的帮助和改进，这本书可能会停留在可读性较差的状态。

我们还要向我们的审稿人 Oliver Zeigermann、Benjamin Bock、Alexander Schneider 和 Darren Cook 表示感谢。他们运用自己的专业知识和大量时间，提出了出色的建议和改进意见，并在文本和笔记本中发现了错误。

由于我们使用了库的尖端特性，有时会遇到问题或兼容性问题。spaCy 作为我们分析流程的核心组件，与 Explosion 团队（Ines Montani、Sofie Van Landeghem 和 Adriane Boyd）的超级响应团队合作是一件非常愉快的事。他们对涵盖 spaCy 的章节的评论非常有帮助。同时感谢 textacy 背后的开发者 Burton DeWilde 对部分代码的检查。

## 第 1 章

## 从文本数据中获取早期洞察

每个数据分析和机器学习项目的首要任务之一就是熟悉数据。事实上，要获得稳健的结果，对数据有基本的理解总是至关重要的。描述性统计提供了可靠且稳健的洞察，有助于评估数据质量和分布。

在考虑文本时，单词和短语的频率分析是数据探索的主要方法之一。虽然绝对词频通常不太有趣，但相对或加权词频却很有趣。例如，在分析关于政治的文本时，最常见的词可能包含许多明显且不令人惊讶的术语，如 *people, country, government* 等。但如果你比较不同政党甚至同一政党政治家的文本中的相对词频，你可以从差异中学到很多东西。

## 你将学到什么以及我们将构建什么

本章介绍了文本统计分析的蓝图。它让你快速入门，并介绍了后续章节中需要了解的基本概念。我们将从分析分类元数据开始，然后重点关注词频分析和可视化。

学习完本章后，你将具备文本处理和分析的基础知识。你将知道如何对文本进行分词、过滤停用词，以及使用频率图和词云分析文本内容。我们还将介绍 TF-IDF 加权，这是一个重要的概念，将在本书后面用于文本向量化。

本章的蓝图侧重于快速获得结果，并遵循 *KISS* 原则：“保持简单，愚蠢！”因此，我们主要使用 Pandas 作为数据分析的首选库，结合正则表达式和 Python 核心功能。第 4 章将讨论用于数据准备的高级语言学方法。

## 探索性数据分析

探索性数据分析是在聚合层面上系统性地检查数据的过程。典型方法包括数值特征的摘要统计以及分类特征的频率计数。直方图和箱线图将说明值的分布，时间序列图将显示其演变。

由文本文档（如新闻、推文、电子邮件或服务呼叫）组成的数据集在自然语言处理中称为 *语料库*。对此类语料库的统计探索有不同的方面。一些分析侧重于元数据属性，而另一些则处理文本内容。图 1-1 显示了文本语料库的典型属性，其中一些包含在数据源中，而另一些可以计算或推导出来。文档元数据包含多个描述性属性，这些属性对于聚合和过滤很有用。时间类属性对于理解语料库的演变至关重要。如果可用，作者相关属性允许你分析作者群体，并将这些群体相互进行基准比较。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_23_0.png)

内容的统计分析基于单词和短语的频率。通过第 4 章描述的语言数据预处理方法，我们将把分析空间扩展到特定的词类和命名实体。除此之外，文档的描述性分数可以包含在数据集中，或者通过某种特征建模推导出来。例如，用户帖子的回复数量可以作为受欢迎程度的度量。最后，有趣软事实，如情感或情绪分数，可以通过本书后面描述的方法之一来确定。

请注意，在处理文本时，绝对数字通常不太有趣。仅仅 *problem* 这个词出现一百次并不包含任何相关信息。但 *problem* 的相对频率在一周内翻倍的事实可能值得注意。

## 介绍数据集

分析政治文本，无论是新闻、政党纲领还是议会辩论，都能对国家和国际议题提供有趣的见解。通常，多年的文本是公开可用的，因此可以获得对时代精神的洞察。让我们扮演一个政治分析师的角色，想要感受一下此类数据集的分析潜力。

为此，我们将使用 [联合国大会辩论数据集](https://www.kaggle.com/unitednations/un-general-debates)。该语料库包含 1970 年至 2016 年联合国大会年会上发表的 7,507 篇演讲。它由 Mikhaylov、Baturo 和 Dasandi 于 2017 年在哈佛大学创建，“用于理解和衡量世界政治中国家的偏好”。联合国近 200 个成员国每年都有机会在年度大会辩论中就国际冲突、恐怖主义或气候变化等全球议题阐述其观点。

Kaggle 上的原始数据集以两个 CSV 文件的形式提供，一个较大的文件包含演讲内容，一个较小的文件包含演讲者信息。为简化起见，我们准备了一个包含所有信息的单个压缩 CSV 文件。你可以在我们的 [GitHub 仓库](https://github.com/welovedata/UN-Debates) 中找到准备代码以及生成的文件。

在 Pandas 中，可以使用 `pd.read_csv()` 加载 CSV 文件。让我们加载文件并显示 DataFrame 的两条随机记录：

```
file = "un-general-debates-blueprint.csv"
df = pd.read_csv(file)
df.sample(2)
```

Out:

| | session | year | country | country_name | speaker | position | text |
|---|---|---|---|---|---|---|---|
| 3871 | 51 | 1996 | PER | Peru | Francisco Tudela Van Breughel Douglas | Minister for Foreign Affairs | At the outset, allow me,\nSir, to convey to you and to this Assembly the greetings\nand congratulations of the Peruvian people, as well as\ntheir... |
| 4697 | 56 | 2001 | GBR | United Kingdom | Jack Straw | Minister for Foreign Affairs | Please allow me\nwarmly to congratulate you, Sir, on your assumption of\nthe presidency of the fifty-sixth session of the General\nAssembly.\nThi... |

第一列包含记录的索引。会议编号和年份的组合可以视为表的逻辑主键。country 列包含标准化的三字母国家 ISO 代码，其后是

## 处理大型数据集

不要从数百万甚至数十亿条记录开始数据探索。相反，应先使用一小部分数据样本入手。这样你可以快速开发所需的语句和可视化图表。一旦分析准备就绪，你就可以在大型数据集上重新运行所有内容，以获得完整的视图。

有多种方法可以选择数据样本。最简单且最有用的是 Pandas 的 `sample` 函数，以下命令使用该函数将 DataFrame 替换为其记录的 10% 随机样本：

```python
df = df.sample(frac=0.1)
```

这种方法的缺点是必须先将完整数据集加载到主内存中才能进行采样。或者，你可以只加载数据的一个子集。例如，`pd.read_csv` 有两个可选参数 `nrows` 和 `skiprows`，可用于读取整个文件的一部分。然而，这将选择一系列连续的行，而不是随机样本。如果你的数据存储在关系型数据库中，你应该检查它是否支持随机采样。你也可以使用一些简单的 SQL 进行随机采样，如下所示：

```sql
ORDER BY Rand() LIMIT 10000
```

或者：

```sql
WHERE id%10 = 0
```

![](img/2a74631bb6f3184c0f288fb668d3a3ca_25_0.png)

### 蓝图：使用 Pandas 获取数据概览

在我们的第一个蓝图中，我们仅使用元数据和记录计数来探索数据分布和质量；我们暂时不查看文本内容。我们将通过以下步骤进行：

1.  计算摘要统计信息。
2.  检查缺失值。
3.  绘制感兴趣属性的分布图。
4.  比较不同类别的分布。
5.  可视化随时间的变化。

在开始分析数据之前，我们至少需要一些关于 DataFrame 结构的信息。表 1-1 展示了一些重要的描述性属性或函数。

表 1-1. 获取 DataFrame 信息的 Pandas 命令

| df.columns | 列名列表 | |
| df.dtypes | 元组（列名，数据类型） | 在 Pandas 1.0 之前的版本中，字符串表示为 object。 |
| df.info() | 数据类型及内存消耗 | 使用 `memory_usage='deep'` 可以获得文本内存的良好估计。 |
| df.describe() | 摘要统计信息 | 对分类数据使用 `include='0'`。 |

### 计算列的摘要统计信息

Pandas 的 `describe` 函数计算 DataFrame 各列的统计摘要。它既适用于单个 Series，也适用于整个 DataFrame。在后一种情况下，默认输出仅限于数值列。目前，我们的 DataFrame 只包含会话编号和年份作为数值数据。让我们向 DataFrame 添加一个新的数值列，包含文本长度，以获取有关演讲长度分布的一些额外信息。我们建议使用 `describe().T` 转置结果，以在表示中交换行和列：

```python
df['length'] = df['text'].str.len()

df.describe().T
```

输出：

| | count | mean | std | min | 25% | 50% | 75% | max |
|---|---|---|---|---|---|---|---|---|
| session | 7507.00 | 49.61 | 12.89 | 25.00 | 39.00 | 51.00 | 61.00 | 70.00 |
| year | 7507.00 | 1994.61 | 12.89 | 1970.00 | 1984.00 | 1996.00 | 2006.00 | 2015.00 |
| length | 7507.00 | 17967.28 | 7860.04 | 2362.00 | 12077.00 | 16424.00 | 22479.50 | 72041.00 |

不带额外参数的 `describe()` 计算值的总数、均值和标准差，以及仅数值列的五数概括。DataFrame 包含 7,507 条会话、年份和长度的条目。均值和标准差对于年份和会话意义不大，但最小值和最大值仍然有趣。显然，我们的数据集包含从第 25 届到第 70 届联合国大会辩论会议的演讲，时间跨度从 1970 年到 2015 年。

可以通过指定 `include='O'`（`np.object` 的别名）来生成非数值列的摘要。在这种情况下，我们还会得到计数、唯一值的数量、出现次数最多的元素（如果多个元素出现次数相同，则为其中之一）及其频率。由于唯一值的数量对于文本数据没有用处，让我们只分析国家和演讲者列：

```python
df[['country', 'speaker']].describe(include='O').T
```

输出：

| | count | unique | top | freq |
|---|---|---|---|---|
| country | 7507 | 199 | ITA | 46 |
| speaker | 7480 | 5428 | Seyoum Mesfin | 12 |

数据集包含来自 199 个不同国家的数据，显然有 5,428 位演讲者。国家数量是有效的，因为此列包含标准化的 ISO 代码。但是，计算像 `speaker` 这样的文本列的唯一值通常不会得到有效的结果，我们将在下一节中展示。

### 检查缺失数据

通过查看上表中的计数，我们可以看到 `speaker` 列有缺失值。因此，让我们使用 `df.isna()`（`df.isnull()` 的别名）检查所有列的空值，并计算结果的摘要：

```python
df.isna().sum()
```

输出：

```
session           0
year              0
country           0
country_name      0
speaker          27
position       3005
text              0
length            0
dtype: int64
```

使用 `speaker` 和 `position` 列时需要小心，因为输出告诉我们这些信息并非总是可用！为了防止任何问题，我们可以用一些通用值替换缺失值，例如 `unknown speaker` 或 `unknown position`，或者直接使用空字符串。

Pandas 提供了 `df.fillna()` 函数来实现此目的：

```python
df['speaker'].fillna('unknown', inplace=True)
```

但即使是现有的值也可能存在问题，因为同一个演讲者的名字有时拼写不同，甚至模棱两可。以下语句计算所有包含 `speaker` 列中 `Bush` 的文档中每位演讲者的记录数：

```python
df[df['speaker'].str.contains('Bush')]['speaker'].value_counts()
```

输出：

```
George W. Bush          4
Mr. George W. Bush      2
George Bush             1
Mr. George W Bush       1
Bush                    1
Name: speaker, dtype: int64
```

除非我们解决这些歧义，否则任何关于演讲者姓名的分析都会产生错误的结果。因此，我们最好检查分类属性的不同值。知道这一点后，我们将在此忽略演讲者信息。

### 绘制值分布

可视化数值分布的五数概括的一种方法是箱线图。它可以轻松地通过 Pandas 的内置绘图功能生成。让我们看看 `length` 列的箱线图：

```python
df['length'].plot(kind='box', vert=False)
```

输出：

![](img/2a74631bb6f3184c0f288fb668d3a3ca_28_0.png)

如图所示，50% 的演讲（中间的方框）长度大约在 12,000 到 22,000 个字符之间，中位数约为 16,000，右侧有一个长尾，包含许多异常值。分布明显左偏。我们可以通过绘制直方图来获取更多细节：

```python
df['length'].plot(kind='hist', bins=30)
```

输出：

![](img/2a74631bb6f3184c0f288fb668d3a3ca_29_0.png)

对于直方图，`length` 列的值范围被划分为 30 个等宽区间，即分箱。Y 轴显示落入每个分箱的文档数量。

### 比较不同类别的值分布

当检查数据的不同子集时，数据的特性通常会变得可见。比较不同类别分布的一个很好的可视化工具是 Seaborn 的 `catplot`。

我们展示箱线图和小提琴图，以比较联合国安理会五个常任理事国的演讲长度分布（图 1-2）。因此，`sns.catplot` 的 x 轴类别是国家：

```python
where = df['country'].isin(['USA', 'FRA', 'GBR', 'CHN', 'RUS'])
sns.catplot(data=df[where], x="country", y="length", kind='box')
sns.catplot(data=df[where], x="country", y="length", kind='violin')
```

![](img/2a74631bb6f3184c0f288fb668d3a3ca_29_1.png)

图 1-2. 箱线图（左）和小提琴图（右）可视化选定国家的演讲长度分布。

小提琴图是箱线图的“平滑”版本。频率通过小提琴体的宽度来可视化，而箱体仍然在小提琴内部可见。两种图表揭示了俄罗斯演讲长度的数值离散程度远大于英国。但只有在小提琴图中，俄罗斯数据中存在多个峰值的现象才变得明显。

## 可视化随时间的变化

如果你的数据包含日期或时间属性，可视化数据随时间的变化总是很有趣的。第一个时间序列可以通过分析每年的演讲数量来创建。我们可以使用 Pandas 的分组函数 `size()` 来返回每个分组的行数。只需附加 `plot()`，我们就可以可视化生成的 DataFrame（图 1-3，左）：

```
df.groupby('year').size().plot(title="Number of Countries")
```

时间线反映了联合国国家数量的发展，因为每个国家每年只有资格发表一次演讲。实际上，联合国今天有 193 个成员国。有趣的是，随着更多国家加入辩论，演讲长度需要减少，正如以下分析所揭示的（图 1-3，右）：

```
df.groupby('year').agg({'length': 'mean'}) \
    .plot(title="Avg. Speech Length", ylim=(0,30000))
```

![](img/2a74631bb6f3184c0f288fb668d3a3ca_30_0.png)

Pandas 数据框不仅可以在 Jupyter 笔记本中轻松可视化，还可以通过内置函数导出为 Excel (.xlsx)、HTML、CSV、LaTeX 和许多其他格式。甚至还有一个 `to_clipboard()` 函数。详情请查阅文档。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_30_1.png)

## 时间重采样

在联合国数据集中，我们已经有了年度数据；整数列 `year` 包含可用于分组的离散值。但通常数据集包含更细粒度的日期或时间值，需要聚合到适当的粒度以进行可视化。根据场景，这可以从每小时到每年甚至每十年不等。幸运的是，Pandas 具有内置功能，可以访问不同级别的日期时间值。例如，你可以使用底层 Pandas Series 对象的 `dt` 访问器直接访问某些属性，如 `dt.year`。下表显示了一些示例：¹

| 日期时间属性 | 描述 | 日期时间属性 | 描述 |
|---|---|---|---|
| dt.date | 日期时间的日期部分 | dt.hour | 日期时间的小时部分 |
| dt.year | 年份 | dt.month | 年中的月份（数字） |
| dt.quarter | 年中的季度（数字） | dt.week | 年中的周数（数字） |

假设我们数据框中的日期时间列实际上具有我们蓝图建议的名称 `time`。那么你可以使用以下命令在任何 DataFrame 中创建一个额外的 `year` 列：

```
df['year'] = df['time'].dt.year
```

通常你需要组合值，如 `2020/Week 24`，以绘制带有适当标签的时间序列。实现这一点的一种灵活方法是使用 `dt.strftime()`，它提供了对 Pandas 中常用 `strftime`（字符串格式化时间）功能的访问：

```
df['week'] = df['time'].dt.strftime("%Y/Week %W")
```

Pandas 甚至有一个名为 `resample()` 的内置函数用于时间序列重采样。然而，它聚合数据，因此在处理文本时并不有用。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_31_0.png)

## 蓝图：构建简单的文本预处理管道

对元数据（如类别、时间、作者和其他属性）的分析提供了对语料库的一些初步见解。但更有趣的是深入挖掘实际内容，并探索不同子集或时间段中的高频词。在本节中，我们将开发一个基本的蓝图，为快速初步分析准备文本，该分析由一系列简单的步骤组成（图 1-4）。由于一个操作的输出构成了下一个操作的输入，这样的序列也称为处理管道，它将原始文本转换为一系列标记。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_32_0.png)

图 1-4. 简单的预处理管道。

这里提出的管道由三个步骤组成：折叠为小写、分词和停用词移除。这些步骤将在第 4 章中深入讨论和扩展，届时我们将使用 spaCy。为了保持快速和简单，我们在这里构建自己的基于正则表达式的分词器，并展示如何使用任意的停用词列表。

## 使用正则表达式进行分词

分词是从字符序列中提取单词的过程。在西方语言中，单词通常由空格和标点字符分隔。因此，最简单和最快的分词器是 Python 原生的 `str.split()` 方法，它按空格分割。更灵活的方法是使用正则表达式。

正则表达式和 Python 库 `re` 和 `regex` 将在第 4 章中更详细地介绍。在这里，我们想应用一个匹配单词的简单模式。根据我们的定义，单词由至少一个字母以及数字和连字符组成。纯数字被跳过，因为它们在这个语料库中几乎只代表日期或演讲或会议标识符。

常用的表达式 `[A-Za-z]` 不是匹配字母的好选择，因为它遗漏了像 ä 或 á 这样的重音字母。更好的选择是 POSIX 字符类 `\p{L}`，它选择所有 Unicode 字母。注意，我们需要 `regex` 库而不是 `re` 来处理 POSIX 字符类。以下表达式匹配由至少一个字母 (`\p{L}`) 组成的标记，前后可以跟任意序列的字母数字字符（`\w` 包括数字、字母和下划线）和连字符 (`-`)：

```python
import regex as re

def tokenize(text):
    return re.findall(r'[\w-]*\p{L}[\w-]*', text)
```

让我们用语料库中的一个示例句子来试试：

```python
text = "Let's defeat SARS-CoV-2 together in 2020!"
tokens = tokenize(text)
print("|".join(tokens))
```

输出：

```
Let|s|defeat|SARS-CoV-2|together|in
```

## 处理停用词

文本中最常见的词是常用词，如限定词、助动词、代词、副词等。这些词被称为 *停用词*。停用词通常不携带太多信息，但由于其高频出现，会隐藏有趣的内容。因此，在数据分析或模型训练之前，通常会移除停用词。

在本节中，我们将展示如何丢弃包含在预定义列表中的停用词。许多语言都有常见的停用词列表，并且几乎集成在任何 NLP 库中。我们将在这里使用 NLTK 的停用词列表，但你可以使用任何单词列表作为过滤器。² 为了快速查找，你应该始终将列表转换为集合。集合是基于哈希的结构，类似于字典，具有近乎恒定的查找时间：

```python
import nltk

stopwords = set(nltk.corpus.stopwords.words('english'))
```

我们从给定列表中移除停用词的方法，封装在此处显示的小函数中，包含一个简单的列表推导式。为了检查，标记被转换为小写，因为 NLTK 的列表只包含小写单词：

```python
def remove_stop(tokens):
    return [t for t in tokens if t.lower() not in stopwords]
```

通常你需要将特定领域的停用词添加到预定义列表中。例如，如果你正在分析电子邮件，术语 *dear* 和 *regards* 可能几乎出现在每个文档中。另一方面，你可能希望将预定义列表中的某些词不视为停用词。我们可以使用 Python 的两个集合运算符 `|`（并集/或）和 `-`（差集）来添加额外的停用词并从列表中排除其他词：

```python
include_stopwords = {'dear', 'regards', 'must', 'would', 'also'}
exclude_stopwords = {'against'}

stopwords |= include_stopwords
stopwords -= exclude_stopwords
```

NLTK 的停用词列表是保守的，只包含 179 个词。令人惊讶的是，*would* 不被视为停用词，而 *wouldn't* 是。这说明了预定义停用词列表的一个常见问题：不一致性。请注意，移除停用词可能会显著影响语义定向分析的性能，如第 13 页“为什么移除停用词可能很危险”中所述。

## 为什么移除停用词可能很危险

停用词移除是一种基于规则的粗粒度方法。请谨慎使用你所采用的停用词列表，并确保不会删除有价值的信息。看看这个简单的例子：“I don't like ice cream.”

NLTK 和 spaCy 的停用词列表中都包含 *I* 和 *don't*（与 *do not* 相同）。如果移除这些停用词，剩下的就只有 *like ice cream*。这种预处理会严重扭曲任何类型的情感分析。本节稍后介绍的 TF-IDF 权重会自动降低高频词的权重，但会将这些词保留在词汇表中。

除了使用固定的停用词列表，或者作为其替代，将出现在超过，比如 80% 文档中的每个词都视为停用词，可能会很有帮助。这类常见词使得区分内容变得困难。第 5 章将介绍的 scikit-learn 向量化器的 `max_df` 参数正是执行此操作。另一种方法是根据词性（part of speech）过滤词语。这个概念将在第 4 章中解释。

## 用一行代码处理流水线

让我们回到包含语料库文档的 `DataFrame`。我们想创建一个名为 `tokens` 的新列，其中包含每个文档的、已转换为小写、分词且不含停用词的文本。为此，我们使用一个可扩展的处理流水线模式。在我们的例子中，我们将把所有文本转换为小写，进行分词，并移除停用词。其他操作可以通过简单地扩展流水线来添加：

```python
pipeline = [str.lower, tokenize, remove_stop]

def prepare(text, pipeline):
    tokens = text
    for transform in pipeline:
        tokens = transform(tokens)
    return tokens
```

如果我们把所有这些放入一个函数中，它就成为 Pandas 的 `map` 或 `apply` 操作的完美用例。像 `map` 和 `apply` 这样接受其他函数作为参数的函数，在数学和计算机科学中被称为*高阶函数*。

*表 1-2. Pandas 高阶函数*

| 函数 | 描述 |
| :--- | :--- |
| `Series.map` | 对 Pandas Series 逐元素操作 |
| `Series.apply` | 与 `map` 相同，但允许附加参数 |
| `DataFrame.applymap` | 对 Pandas DataFrame 逐元素操作（与 Series 上的 map 相同） |
| `DataFrame.apply` | 对 DataFrame 的行或列操作，并支持聚合 |

Pandas 支持在 Series 和 DataFrame 上使用不同的高阶函数（表 1-2）。这些函数不仅允许你以易于理解的方式指定一系列函数式数据转换，而且还可以轻松地并行化。例如，Python 包 pandarallel 提供了 map 和 apply 的并行版本。

像 Apache Spark 这样的可扩展框架甚至更优雅地支持在 DataFrame 上进行类似操作。事实上，分布式编程中的 map 和 reduce 操作基于相同的函数式编程原理。此外，许多编程语言，包括 Python 和 JavaScript，都为列表或数组提供了原生的 map 操作。

使用 Pandas 的高阶操作之一，应用函数式转换就变成了一行代码：

```python
df['tokens'] = df['text'].apply(prepare, pipeline=pipeline)
```

tokens 列现在由包含每个文档提取出的词元的 Python 列表组成。当然，这个额外的列基本上使 DataFrame 的内存消耗翻倍，但它允许你快速直接访问词元以进行进一步分析。尽管如此，以下蓝图的设计使得分词也可以在分析过程中即时执行。这样，可以在性能和内存消耗之间进行权衡：要么在分析前一次性分词并消耗内存，要么即时分词并等待。

我们还添加了另一个列，包含词元列表的长度，以便后续进行汇总：

```python
df['num_tokens'] = df['tokens'].map(len)
```

![](img/2a74631bb6f3184c0f288fb668d3a3ca_35_0.png)

tqdm（发音为 *taqadum*，阿拉伯语中意为“进度”）是一个用于在 Python 中显示进度条的优秀库。它支持常规循环，例如，使用 tqdm_range 代替 range，并且通过提供 progress_map 和 progress_apply 操作来支持 Pandas。³ 我们在 GitHub 上的配套笔记本使用了这些操作，但本书中我们坚持使用普通的 Pandas。

³ 请查阅文档以获取更多详细信息。

## 词频分析蓝图

常用的词语和短语可以让我们对讨论的主题有一些基本的理解。然而，词频分析忽略了词语的顺序和上下文。这就是著名的词袋模型（bag-of-words model，另见第 5 章）的思想：所有的词都被扔进一个袋子里，它们在里面混杂成一团。文本中的原始排列顺序丢失了；只考虑了词项的频率。这个模型对于情感分析或问答等复杂任务效果不佳，但对于分类和主题建模却出奇地好。此外，它是理解文本内容的一个良好起点。

在本节中，我们将开发一些蓝图来计算和可视化词频。由于原始频率会过度强调不重要但频繁出现的词，我们将在过程结束时介绍 TF-IDF。我们将使用 Counter 来实现频率计算，因为它简单且速度极快。

## 蓝图：使用 Counter 计数词语

Python 标准库有一个内置的 Counter 类，它完全按照你可能想到的那样工作：它计数事物。⁴ 使用 Counter 最简单的方法是从一个项目列表（在我们的例子中是代表词语或词元的字符串）创建它。生成的 Counter 基本上是一个字典对象，其中这些项目作为键，它们的频率作为值。

让我们用一个简单的例子来说明其功能：

```python
from collections import Counter

tokens = tokenize("She likes my cats and my cats like my sofa.")

counter = Counter(tokens)
print(counter)
```

输出：

```
Counter({'my': 3, 'cats': 2, 'She': 1, 'likes': 1, 'and': 1, 'like': 1,
         'sofa': 1})
```

Counter 需要一个列表作为输入，因此任何文本都需要预先分词。Counter 的优点在于，它可以使用第二个文档的词元列表进行增量更新：

⁴ NLTK 的 FreqDist 类派生自 Counter，并添加了一些便捷函数。

```python
more_tokens = tokenize("She likes dogs and cats.")
counter.update(more_tokens)
print(counter)
```

输出：

```
Counter({'my': 3, 'cats': 3, 'She': 2, 'likes': 2, 'and': 2, 'like': 1,
        'sofa': 1, 'dogs': 1})
```

要在语料库中找到最常见的词，我们需要从所有文档的所有词列表中创建一个 Counter。一个简单的方法是将所有文档连接成一个巨大的词元列表，但这对于较大的数据集来说效率不高。更有效的方法是为每个单独的文档调用 Counter 对象的 update 函数。

```python
counter = Counter()

df['tokens'].map(counter.update)
```

我们在这里使用了一个小技巧，将 counter.update 放在 map 函数中。魔法发生在底层的 update 函数内部。整个 map 调用运行得非常快；对于 7,500 篇联合国演讲稿，它只需要大约三秒钟，并且随着词元总数的增加而线性扩展。原因是字典，特别是 Counter，是作为哈希表实现的。与整个语料库相比，单个 Counter 相当紧凑：它只包含每个词一次及其频率。

现在我们可以使用相应的 Counter 函数检索文本中最常见的词：

```python
print(counter.most_common(5))
```

输出：

```
[('nations', 124508),
 ('united', 120763),
 ('international', 117223),
 ('world', 89421),
 ('countries', 85734)]
```

为了进一步处理和分析，将 Counter 转换为 Pandas DataFrame 会方便得多，这也是以下蓝图函数最终要做的事情。词元构成 DataFrame 的索引，而频率值存储在名为 freq 的列中。行被排序，以便最常见的词出现在开头：

```python
def count_words(df, column='tokens', preprocess=None, min_freq=2):

    # 处理词元并更新 counter
    def update(doc):
        tokens = doc if preprocess is None else preprocess(doc)
```

## 蓝图：创建频率图

在Python中生成表格和图表的方法有数十种。我们更倾向于使用Pandas及其内置的绘图功能，因为它比纯Matplotlib更易于使用。我们假设有一个由前一个蓝图生成的DataFrame `freq_df`用于可视化。基于这样的DataFrame创建频率图现在基本上只需一行代码。我们再添加两行用于格式化：

```python
ax = freq_df.head(15).plot(kind='barh', width=0.95)
ax.invert_yaxis()
ax.set(xlabel='Frequency', ylabel='Token', title='Top Words')
```

输出：

| token | freq |
|---|---|
| nations | 124508 |
| united | 120763 |
| international | 117223 |
| world | 89421 |
| countries | 85734 |

使用水平条形图（barh）来展示词频大大提高了可读性，因为单词以可读的形式水平显示在y轴上。y轴被反转，以便将高频词置于图表顶部。坐标轴标签和标题可以根据需要进行修改。

## 蓝图：创建词云

像前面展示的频率分布图提供了关于词频的详细信息。但是，要比较不同时期、类别、作者等的频率图相当困难。相比之下，词云通过不同的字体大小来可视化频率。它们更容易理解和比较，但缺乏表格和条形图的精确性。你应该记住，长单词或大写开头的单词会获得不成比例的高关注度。

Python模块wordCloud可以从文本或计数器生成漂亮的词云。使用它的最简单方法是实例化一个词云对象并设置一些选项，例如最大单词数和停用词列表，然后让词云模块处理分词和停用词移除。以下代码展示了如何为2015年美国演讲文本生成词云，并使用Matplotlib显示生成的图像：

```python
from wordcloud import WordCloud
from matplotlib import pyplot as plt

text = df.query("year==2015 and country=='USA'")['text'].values[0]

wc = WordCloud(max_words=100, stopwords=stopwords)
wc.generate(text)
plt.imshow(wc, interpolation='bilinear')
plt.axis("off")
```

然而，这仅适用于单个文本，而不适用于（可能很大的）文档集合。对于后一种用例，更快的方法是先创建一个频率计数器，然后使用`generate_from_frequencies()`函数。

我们的蓝图是围绕这个函数的一个小包装器，以支持包含由`count_words`创建的频率值的Pandas Series。WordCloud类已经拥有大量选项来微调结果。我们在下面的函数中使用其中一些来演示可能的调整，但你应该查看文档了解详情：

```python
def wordcloud(word_freq, title=None, max_words=200, stopwords=None):

    wc = WordCloud(width=800, height=400,
                   background_color= "black", colormap="Paired",
                   max_font_size=150, max_words=max_words)

    # 将DataFrame转换为字典
    if type(word_freq) == pd.Series:
        counter = Counter(word_freq.fillna(0).to_dict())
    else:
        counter = word_freq

    # 在频率计数器中过滤停用词
    if stopwords is not None:
        counter = {token:freq for (token, freq) in counter.items()
                   if token not in stopwords}
    wc.generate_from_frequencies(counter)

    plt.title(title)

    plt.imshow(wc, interpolation='bilinear')
    plt.axis("off")
```

该函数有两个便捷参数用于过滤单词。`skip_n`跳过列表中的前*n*个单词。显然，在联合国语料库中，像*united*、*nations*或*international*这样的词会排在列表前列。可视化接下来的内容可能更有趣。第二个过滤器是一个（额外的）停用词列表。有时，为了可视化目的，过滤掉特定频繁但不有趣的单词会很有帮助。⁵

那么，让我们看看2015年的演讲（图1-5）。左边的词云可视化了未过滤的最频繁单词。右边的词云则将整个语料库中50个最频繁的单词视为停用词：

```python
freq_2015_df = count_words(df[df['year']==2015])
plt.figure()
wordcloud(freq_2015_df['freq'], max_words=100)
wordcloud(freq_2015_df['freq'], max_words=100, stopwords=freq_df.head(50).index)
```

图1-5. 2015年演讲的词云，包括所有单词（左）和不包括50个最频繁单词（右）。

显然，右边不包含语料库中最频繁单词的词云能更好地反映2015年的主题，但仍然存在像*today*或*challenges*这样频繁且不具体的单词。我们需要一种方法来降低这些单词的权重，如下一节所示。

## 蓝图：使用TF-IDF进行排序

如图1-5所示，可视化最频繁的单词通常不能揭示太多见解。即使移除了停用词，最常见的单词通常是明显的领域特定术语，在数据的任何子集（切片）中都相当相似。但我们希望赋予那些在给定数据切片中出现频率比“通常”更高的单词更多重要性。这样的切片可以是语料库的任何子集，例如，单个演讲、某个十年的演讲或来自一个国家的演讲。

我们希望突出那些在切片中的实际词频高于其总概率所暗示的单词。有许多算法可以衡量一个单词的“意外”因素。最简单但效果最好的方法之一是将词频与逆文档频率相结合（见侧边栏）。

### 逆文档频率

*逆文档频率*（IDF）是一个权重因子，用于衡量一个术语在语料库中的“不寻常性”。它通常用于减少常见术语对数据分析或机器学习的影响。为了解释它，我们首先定义一个术语*t*的*文档频率*。给定一个语料库（文档集合）*C*，文档频率*df(t)*就是*C*中包含术语*t*的文档*d*的数量。数学上表示如下：

$$df(t) = |\{d \in C | t \in d\}|$$

出现在许多文档中的术语具有较高的文档频率。基于此，我们可以定义*逆文档频率 idf(t)*如下：

$$idf(t) = \log\left(\frac{|C|}{df(t)}\right)$$

使用对数是为了进行亚线性缩放。否则，罕见的单词会获得极高的IDF分数。注意，对于出现在所有文档中的术语，即*df(t) = |C|*，*idf(t) = 0*。为了不完全忽略这些术语，一些库会向整个术语添加一个常数。⁶我们添加0.1这个项，这大约是出现在90%文档中的标记的值（*log(1/0.9)*）。⁷

对于一组文档*D ⊆ C*中术语*t*的权重，我们计算TF-IDF分数为词频*tf(t, D)*和术语*t*的IDF的乘积：

$$tfidf(t, D) = tf(t, D) \cdot idf(t)$$

这个分数对于在选定文档*D*中频繁出现但在语料库其他文档中很少出现的术语会产生高值。

⁶ 例如，scikit-learn的`TfIdfVectorizer`添加+1。

⁷ 另一个选项是在分母中添加+1，以防止对于未见过的术语（*df(t) = 0*）出现除以零的情况。这种技术称为*平滑*。

让我们定义一个函数来计算语料库中所有术语的 IDF。它与 `count_words` 几乎相同，只是每个令牌在每个文档中只计数一次（`counter.update(set(tokens))`），并且 IDF 值在计数后计算。参数 `min_df` 用作过滤低频词长尾的过滤器。此函数的结果再次是一个 DataFrame：

```python
def compute_idf(df, column='tokens', preprocess=None, min_df=2):

    def update(doc):
        tokens = doc if preprocess is None else preprocess(doc)
        counter.update(set(tokens))

    # count tokens
    counter = Counter()
    df[column].map(update)

    # create DataFrame and compute idf
    idf_df = pd.DataFrame.from_dict(counter, orient='index', columns=['df'])
    idf_df = idf_df.query('df >= @min_df')
    idf_df['idf'] = np.log(len(df)/idf_df['df'])+0.1
    idf_df.index.name = 'token'
    return idf_df
```

IDF 值需要为整个语料库计算一次（此处不要使用子集！），然后可用于各种分析。我们使用此函数创建一个包含每个令牌 IDF 值的 DataFrame（`idf_df`）：

```python
idf_df = compute_idf(df)
```

由于 IDF 和频率 DataFrame 的索引都由令牌组成，我们可以简单地将两个 DataFrame 的列相乘来计算术语的 TF-IDF 分数：

```python
freq_df['tfidf'] = freq_df['freq'] * idf_df['idf']
```

让我们比较一下仅基于词频（术语频率）和 TF-IDF 分数的词云，针对语料库中第一年和最后一年的演讲。我们移除了一些代表各自辩论会议编号的停用词。

```python
freq_1970 = count_words(df[df['year'] == 1970])
freq_2015 = count_words(df[df['year'] == 2015])

freq_1970['tfidf'] = freq_1970['freq'] * idf_df['idf']
freq_2015['tfidf'] = freq_2015['freq'] * idf_df['idf']

#wordcloud(freq_df['freq'], title='All years', subplot=(1,3,1))
wordcloud(freq_1970['freq'], title='1970 - TF',
          stopwords=['twenty-fifth', 'twenty-five'])
wordcloud(freq_2015['freq'], title='2015 - TF',
          stopwords=['seventieth'])
wordcloud(freq_1970['tfidf'], title='1970 - TF-IDF',
          stopwords=['twenty-fifth', 'twenty-five', 'twenty', 'fifth'])
wordcloud(freq_2015['tfidf'], title='2015 - TF-IDF',
          stopwords=['seventieth'])
```

图 1-6 中的词云令人印象深刻地展示了 TF-IDF 加权的威力。虽然 1970 年和 2015 年最常见的词几乎相同，但 TF-IDF 加权的可视化强调了政治主题的差异。

![图 1-6. 两个选定年份演讲中，按简单计数（上）和 TF-IDF（下）加权的词语。](img/2a74631bb6f3184c0f288fb668d3a3ca_44_0.png)

有经验的读者可能会想知道，为什么我们自己实现函数来计数词和计算 IDF 值，而不是使用 scikit-learn 的 `CountVectorizer` 和 `TfidfVectorizer` 类。实际上，有两个原因。首先，向量化器为每个单独的文档生成一个带有加权词频的向量，而不是数据集的任意子集。其次，结果是矩阵（适合机器学习）而不是数据框（适合切片、聚合和可视化）。我们最终需要编写大约相同数量的代码行来生成图 1-6 中的结果，但错过了从头开始介绍这个重要概念的机会。scikit-learn 的向量化器将在第 5 章详细讨论。

## 蓝图：查找上下文关键词

词云和频率图是直观总结文本数据的绝佳工具。然而，它们也经常引发关于为什么某个术语如此突出的问题。例如，前面讨论的 *2015 TF-IDF* 词云显示了 *pv*、*sdgs* 或 *sids* 等术语，你可能不知道它们的含义。为了找出答案，我们需要一种方法来检查这些词在原始、未处理文本中的实际出现情况。一种简单而巧妙的检查方法是上下文关键词（KWIC）分析。它生成一个等长的文本片段列表，显示关键词的左右上下文。以下是 *sdgs* 的 KWIC 列表示例，它为我们解释了该术语：

```
5 random samples out of 73 contexts for 'sdgs':
of our planet and its people. The SDGs are a tangible manifestation of th
nd, we are expected to achieve the SDGs and to demonstrate dramatic develo
ead by example in implementing the SDGs in Bangladesh. Attaching due impor
the Sustainable Development Goals ( SDGs ). We applaud all the Chairs of the
new Sustainable Development Goals ( SDGs ) aspire to that same vision. The A
```

显然，*sdgs* 是 SDGs 的小写版本，代表“可持续发展目标”。通过同样的分析，我们可以了解到 *sids* 代表“小岛屿发展中国家”。这是解释 2015 年主题的重要信息！然而，*pv* 是一个分词伪影。它实际上是像（*A/70/PV.28*）这样的引用参考文献的剩余部分，代表“第 70 届大会，会议记录 28”，即第 70 届大会的第 28 次发言。

> 当遇到不认识或对你没有意义的令牌时，一定要深入研究细节！它们通常携带重要信息（如 *sdgs*），作为分析师你应该能够解释。但你也经常会发现像 *pv* 这样的伪影。如果无关，应该丢弃；如果相关，则应正确处理。

KWIC 分析在 NLTK 和 textacy 中都有实现。我们将使用 textacy 的 [KWIC 函数](https://textacy.readthedocs.io/en/latest/api_reference/text_utils.html#textacy.text_utils.kwic)，因为它速度快，并且适用于未分词的文本。因此，我们可以搜索跨越多个令牌的字符串，如“气候变化”，而 NLTK 则不能。NLTK 和 textacy 的 KWIC 函数都只适用于单个文档。为了将分析扩展到 DataFrame 中的多个文档，我们提供了以下函数：

```python
from textacy.text_utils import KWIC

def kwic(doc_series, keyword, window=35, print_samples=5):
    def add_kwic(text):
        kwic_list.extend(KWIC(text, keyword, ignore_case=True,
            window_width=window, print_only=False))

    kwic_list = []
    doc_series.map(add_kwic)

    if print_samples is None or print_samples==0:
        return kwic_list
    else:
        k = min(print_samples, len(kwic_list))
        print(f"{k} random samples out of {len(kwic_list)} " +
              f"contexts for '{keyword}':")
        for sample in random.sample(list(kwic_list), k):
            print(re.sub(r'[\n\t]', ' ', sample[0])+'  '+
                  sample[1]+'  '+
                  re.sub(r'[\n\t]', ' ', sample[2]))
```

该函数通过使用 `map` 将 `add_kwic` 函数应用于每个文档来迭代收集关键词上下文。这个技巧我们在词频蓝图中已经使用过，非常高效，也使得对大型语料库进行 KWIC 分析成为可能。默认情况下，该函数返回一个元组列表，形式为 `(左上下文, 关键词, 右上下文)`。如果 `print_samples` 大于 0，则会打印结果的随机样本。⁸ 当处理大量文档时，采样特别有用，否则列表中的前几项可能来自单个或非常少的文档。

前面 *sdgs* 的 KWIC 列表是通过以下调用生成的：

```python
kwic(df[df['year'] == 2015]['text'], 'sdgs', print_samples=5)
```

## 蓝图：分析 N-Grams

仅仅知道 *climate* 是一个高频词并不能告诉我们太多关于讨论主题的信息，因为例如 *climate change*（气候变化）和 *political climate*（政治气候）的含义完全不同。即使是 *change climate*（改变气候）也与 *climate change* 不同。因此，将频率分析从单个词扩展到两个或三个词的短序列可能会有所帮助。

基本上，我们寻找两种类型的词序列：复合词和搭配。*复合词* 是两个或多个具有特定含义的词的组合。在英语中，我们发现复合词有封闭形式，如 *earthquake*（地震）；连字符形式，如 *self-confident*（自信的）；以及开放形式，如 *climate change*（气候变化）。因此，我们可能需要考虑两种

⁸ textacy 的 KWIC 函数中的 `print_only` 参数工作方式类似，但不进行采样。

tokens 作为一个语义单元。相比之下，*搭配*（Collocations）是经常一起使用的词语。它们通常由形容词或动词与名词组成，例如 *red carpet* 或 *united nations*。

在文本处理中，我们通常使用二元组（长度为2的序列），有时甚至使用三元组（长度为3）。大小为1的 *n*-gram 是单个词，也称为 *unigrams*。之所以坚持使用 *n* ≤ 3，是因为不同的 *n*-gram 数量随 *n* 呈指数增长，而它们的频率则以相同方式下降。迄今为止，大多数三元组在语料库中只出现一次。

以下函数可以优雅地生成一个 token 序列的 *n*-gram 集合：⁹

```
def ngrams(tokens, n=2, sep=' '):
    return [sep.join(ngram) for ngram in zip(*[tokens[i:] for i in range(n)])]

text = "the visible manifestation of the global climate change"
tokens = tokenize(text)
print("|".join(ngrams(tokens, 2)))
```

输出：

the visible|visible manifestation|manifestation of|of the|the global|global climate|climate change

如你所见，大多数二元组包含停用词，如介词和限定词。因此，建议在构建二元组时排除停用词。但我们需要小心：如果我们先移除停用词，然后再构建二元组，就会生成原始文本中不存在的二元组，例如示例中的“manifestation global”。因此，我们在所有 token 上创建二元组，但使用这个修改后的 ngrams 函数只保留那些不包含任何停用词的二元组：

```
def ngrams(tokens, n=2, sep=' ', stopwords=set()):
    return [sep.join(ngram) for ngram in zip(*[tokens[i:] for i in range(n)])
            if len([t for t in ngram if t in stopwords])==0]

print("Bigrams:", "|".join(ngrams(tokens, 2, stopwords=stopwords)))
print("Trigrams:", "|".join(ngrams(tokens, 3, stopwords=stopwords)))
```

输出：

Bigrams: visible manifestation|global climate|climate change
Trigrams: global climate change

使用这个 ngrams 函数，我们可以向数据框添加一列包含所有二元组的列，并应用词频统计蓝图来确定前五个二元组：

9 参见 Scott Triglia 的[博客文章](https://example.com)了解解释。

```
df['bigrams'] = df['text'].apply(prepare, pipeline=[str.lower, tokenize]) \
    .apply(ngrams, n=2, stopwords=stopwords)

count_words(df, 'bigrams').head(5)
```

输出：

| token | freq |
|---|---|
| united nations | 103236 |
| international community | 27786 |
| general assembly | 27096 |
| security council | 20961 |
| human rights | 19856 |

你可能已经注意到，我们在分词时忽略了句子边界。因此，我们会生成由一个句子的最后一个词和下一个句子的第一个词组成的无意义二元组。这些二元组的频率不会很高，所以对于数据探索来说并不重要。如果我们想防止这种情况，就需要识别句子边界，这比分词复杂得多，在这里不值得费力。

现在，让我们扩展上一节基于 TF-IDF 的单字分析，并加入二元组。我们添加二元组的 IDF 值，计算 2015 年所有演讲的 TF-IDF 加权二元组频率，并从结果数据框生成词云：

```
### 将现有的 IDF 数据框与二元组 IDF 值连接
idf_df = pd.concat([idf_df, compute_idf(df, 'bigrams', min_df=10)])

freq_df = count_words(df[df['year'] == 2015], 'bigrams')
freq_df['tfidf'] = freq_df['freq'] * idf_df['idf']
wordcloud(freq_df['tfidf'], title='all bigrams', max_words=50)
```

正如我们在图 1-7 左侧的词云中看到的，*climate change* 是 2015 年一个频繁出现的二元组。但为了理解 *climate* 的不同语境，只查看包含 *climate* 的二元组可能很有趣。我们可以使用文本过滤器筛选 *climate* 来实现这一点，并再次将结果绘制为词云（图 1-7 右侧）：

```
where = freq_df.index.str.contains('climate')
wordcloud(freq_df[where]['freq'], title='"climate" bigrams', max_words=50)
```

![](img/2a74631bb6f3184c0f288fb668d3a3ca_49_0.png)

图 1-7. 所有二元组和包含单词 climate 的二元组的词云。

这里介绍的方法创建并加权所有不包含停用词的 n-gram。对于初步分析，结果看起来相当不错。我们只是不关心那些不常见的二元组的长尾部分。更复杂但计算成本也更高的算法可用于识别搭配，例如 NLTK 的搭配查找器。我们将在第 4 章和第 10 章展示识别有意义短语的替代方法。

## 蓝图：比较不同时间间隔和类别的频率

你肯定知道 Google Trends，你可以在那里跟踪许多搜索词随时间的发展。这种趋势分析按天计算频率，并用折线图进行可视化。我们希望跟踪联合国辩论数据集中某些关键词在多年间的发展，以了解气候变化、恐怖主义或移民等主题重要性的增长或萎缩。

### 创建频率时间线

我们的方法是计算给定关键词在每个文档中的频率，然后使用 Pandas 的 groupby 函数聚合这些频率。以下函数用于第一个任务。它从一个 token 列表中提取给定关键词的计数：

```
def count_keywords(tokens, keywords):
    tokens = [t for t in tokens if t in keywords]
    counter = Counter(tokens)
    return [counter.get(k, 0) for k in keywords]
```

让我们用一个小例子来演示其功能：

```
keywords = ['nuclear', 'terrorism', 'climate', 'freedom']
tokens = ['nuclear', 'climate', 'climate', 'freedom', 'climate', 'freedom']

print(count_keywords(tokens, keywords))
```

输出：

```
[1, 0, 3, 2]
```

如你所见，该函数返回一个词频计数的列表或向量。实际上，它是一个非常简单的关键词计数向量化器。如果我们对数据框中的每个文档应用此函数，就会得到一个计数矩阵。接下来的蓝图函数 count_keywords_by 正是首先执行此操作。然后，该矩阵再次被转换为数据框，最后按提供的分组列进行聚合和排序。

```
def count_keywords_by(df, by, keywords, column='tokens'):
    freq_matrix = df[column].apply(count_keywords, keywords=keywords)
    freq_df = pd.DataFrame.from_records(freq_matrix, columns=keywords)
    freq_df[by] = df[by] # 复制分组列
    return freq_df.groupby(by=by).sum().sort_values(by)
```

这个函数非常快，因为它只需要处理关键词。在联合国语料库中统计之前提到的四个关键词，在笔记本电脑上只需两秒钟。让我们看看结果：

```
freq_df = count_keywords_by(df, by='year', keywords=keywords)
```

输出：

| nuclear | terrorism | climate | freedom | year |
|---|---|---|---|---|
| 1970 | 192 | 7 | 18 | 128 |
| 1971 | 275 | 9 | 35 | 205 |
| ... | ... | ... | ... | ... |
| 2014 | 144 | 404 | 654 | 129 |
| 2015 | 246 | 378 | 662 | 148 |

![](img/2a74631bb6f3184c0f288fb668d3a3ca_50_0.png)

尽管在我们的示例中只使用了 year 属性作为分组标准，但蓝图函数允许你跨任何离散属性比较词频，例如国家、类别、作者——随你选择。事实上，你甚至可以指定一个分组属性列表来计算，例如按国家和年份的计数。

结果数据框已经为绘图做好了完美准备，因为我们每个关键词都有一个数据系列。使用 Pandas 的 plot 函数，我们可以得到一个类似于 Google Trends 的漂亮折线图（图 1-8）：

```
freq_df.plot(kind='line')
```

![](img/2a74631bb6f3184c0f288fb668d3a3ca_51_0.png)

注意 *nuclear* 在 1980 年代的峰值，这表明了军备竞赛，以及恐怖主义在 2001 年的高峰。值得注意的是，*climate* 这个主题在 1970 年代和 1980 年代就已经受到了一些关注。真的吗？嗯，如果你用 KWIC 分析（“蓝图：查找上下文中的关键词”，第 24 页）检查一下，你会发现那个年代的 *climate* 一词几乎完全是比喻性地使用的。

### 创建频率热力图

假设我们想分析全球危机的历史发展，如冷战、恐怖主义和气候变化。我们可以挑选一些重要的词语，并像前面的例子一样用折线图可视化它们的时间线。但是，如果你有超过四到五条线，折线图就会变得混乱。一种没有此限制的替代可视化方式是热力图，由 Seaborn 库提供。因此，让我们向过滤器中添加更多关键词，并将结果显示为热力图（图 1-9）：

```
keywords = ['terrorism', 'terrorist', 'nuclear', 'war', 'oil',
           'syria', 'syrian', 'refugees', 'migration', 'peacekeeping',
           'humanitarian', 'climate', 'change', 'sustainable', 'sdgs']

freq_df = count_keywords_by(df, by='year', keywords=keywords)

### 基于每年的总 token 数计算相对频率
freq_df = freq_df.div(df.groupby('year')['num_tokens'].sum(), axis=0)
### 应用平方根作为次线性过滤器以获得更好的对比度
freq_df = freq_df.apply(np.sqrt)
```

## 结语

我们演示了如何开始分析文本数据。为了快速获得结果，文本准备和分词过程保持了简单。在第4章中，我们将介绍更复杂的方法，并讨论不同方法的优缺点。

数据探索不仅应提供初步见解，还应有助于建立对数据的信心。你需要记住的一点是，对于出现的任何奇怪词元，都应始终找出其根本原因。关键词上下文分析是搜索此类词元的好工具。

对于内容的初步分析，我们介绍了几种词频分析的蓝图。术语的加权要么仅基于术语频率，要么基于术语频率与逆文档频率的组合。这些概念将在第5章中进一步探讨，因为TF-IDF加权是用于机器学习文档向量化的标准方法。

文本分析有许多方面，我们在本章中并未涵盖：

-   与作者相关的信息可以帮助识别有影响力的作家，如果这是你的项目目标之一。作者可以通过活跃度、社交评分、写作风格等进行区分。
-   有时，通过可读性来比较同一主题的作者或不同语料库是很有趣的。textacy库有一个名为textstats的函数，可以在一次遍历文本的过程中计算不同的可读性分数和其他统计数据。
-   一个用于识别和可视化类别（例如政党）之间区分性术语的有趣工具是Jason Kessler的Scattertext库。
-   除了纯Python，你也可以使用交互式可视化工具进行数据分析。微软的PowerBI有一个不错的词云插件以及许多其他生成交互式图表的选项。我们提到它是因为其桌面版免费使用，并支持Python和R进行数据准备和可视化。
-   对于较大的项目，我们建议设置一个搜索引擎，如Apache SOLR、Elasticsearch或Tantivy。这些平台会创建专门的索引（也使用TF-IDF加权）以实现快速全文搜索。所有这些平台都提供Python API。

## 第2章

## 使用API提取文本洞察

当你想要确定研究问题的方法或开始处理文本分析项目时，数据的可用性往往是第一个绊脚石。简单的Google搜索或更具体的数据集搜索会提供精选的数据集，我们将在本书后续章节中使用其中一些。根据你的项目，这些数据集可能过于通用，不适合你的用例。你可能需要创建自己的数据集，而应用程序编程接口（API）是以自动化方式以编程方式提取数据的一种方法。

## 你将学到什么以及我们将构建什么

在本章中，我们将概述API，并介绍从GitHub和Twitter等热门网站为你的项目提取数据的蓝图。你将学习使用身份验证令牌、处理分页、理解速率限制以及自动化数据提取。在本章结束时，你将能够通过向任何已识别的服务发出API调用来创建自己的数据集。虽然蓝图是用GitHub和Twitter等具体示例说明的，但它们可以用于任何API。

## 应用程序编程接口

API是允许软件应用程序或组件相互通信而无需了解其实现方式的接口。API提供了一组定义和协议，包括可以发出的请求类型、要使用的数据格式以及预期的响应。API是一组软件接口，开发人员在构建网站、应用程序和服务时通常会使用。例如，当你在几乎任何服务上注册新账户时，你会被要求通过一次性代码或链接验证你的电子邮件地址或电话号码。通常，开发人员会使用身份验证服务提供的API来实现此功能，而不是构建整个流程。这允许将服务提供的核心功能解耦，并使用API构建其他必要但非独特的功能。你可以阅读Zapier提供的直观非技术性API介绍以获得更好的理解。

编程API如何与文本分析项目的数据相关联？除了启用身份验证等基本功能外，网站上的常见功能也作为API提供，为我们提供了访问数据的替代方式。例如，第三方工具利用API在社交媒体上创建帖子或添加评论。我们可以使用这些相同的API来读取和存储这些信息到本地，以创建我们的数据集。例如，假设你是一名在快速消费品公司工作的分析师，想要评估一次营销活动的表现。你可以使用Twitter搜索API提取数据，过滤包含活动标语或标签的推文，并分析文本以了解人们的反应。或者考虑你被培训提供商要求帮助确定新课程的未来技术领域。一种方法可以是使用StackOverflow API提取被提出的问题的数据，并使用文本分析识别新兴主题。

使用API是优于网站抓取的首选方法。它们被设计为可调用的函数，易于使用，并且可以自动化。当处理频繁变化的数据或项目需要反映最新信息时，特别推荐使用它们。在使用任何API时，花时间仔细阅读文档非常重要。它提供了关于特定API调用、数据格式和参数以及其他详细信息（如用户权限、速率限制等）的详细信息。

并非所有API都是免费提供的，一些提供商有不同的计划来支持不同类型的客户。例如，Twitter API有标准版、高级版和企业版。标准API是公共API（任何拥有开发者账户的人都可以使用），而高级版和企业版API仅适用于付费客户。本章我们将只使用公共API。

## 蓝图：使用Requests模块从API提取数据

随着HTTP标准驱动的Web的普及，URL通常是API的主要规范。我们将使用标准Python发行版中包含的requests库作为访问和从API提取数据的主要方式。为了说明这个蓝图，我们将使用GitHub API。GitHub是一个流行的代码托管平台，许多开源项目（如Python、scikit-learn和TensorFlow）以及本书的代码都托管在那里。假设你想确定不同编程语言（如Python、Java和JavaScript）的流行度。我们可以从GitHub提取关于流行仓库所使用语言的数据，并确定每种语言的普及程度。或者考虑你的组织在GitHub上托管一个项目，并希望确保用户和贡献者遵守行为准则。我们可以提取贡献者撰写的议题和评论，并确保没有使用冒犯性语言。在这个蓝图中，我们将阅读和理解API的文档，发出请求，解析输出，并创建一个可用于解决我们用例的数据集。

## SOAP与REST与GraphQL

API作为软件接口和通信的标准已经存在很长时间，用于实现它们的技术多年来也发生了变化。简单对象访问协议（SOAP）是最早的允许不同软件模块使用标准接口相互通信的方法之一。SOAP使用使用可扩展标记语言（XML）封装的标准消息格式，并且可以使用任何通信协议（如HTTP、TCP）来传输消息。XML中包含的SOAP信封遵循标准定义，包括数据类型、错误代码等的定义。另一方面，表示状态转移（REST）依赖于HTTP作为通信协议，包括使用状态码来确定调用成功或失败。它对数据类型的定义要宽松得多，并且大量使用JSON，尽管也支持其他格式。SOAP通常被认为是一种较旧的协议，通常用于大型企业中的遗留应用程序，而REST是许多基于Web的服务采用的首选格式。图查询语言（GraphQL）是一个相对较新的规范，它定义了一种与API交互的方式，类似于编写SQL查询。REST架构的一个缺点是，检索单条信息可能需要对不同资源进行多次调用。这取决于资源的组织方式；例如，要确定用户的电话号码是否有效，需要先调用/user端点以检索所有详细信息，然后调用另一个端点（如/contacts）。

## 分页

这是许多 API 用来限制响应中元素数量的一种技术。一个仓库中的评论总数可能非常庞大，试图一次性返回所有评论既耗时又成本高昂。因此，GitHub API 实现了分页的概念，即一次只返回一页数据，在这种情况下，每页包含 30 条结果。响应对象中的 `links` 字段提供了关于响应中总页数的详细信息。

```
response.links
```

输出：

```
{'next': {'url': 'https://api.github.com/repositories/65600975/issues/comments?page=2',
    'rel': 'next'},
    'last': {'url': 'https://api.github.com/repositories/65600975/issues/comments?page=1334',
    'rel': 'last'}}
```

`next` 字段为我们提供了下一页的 URL，其中将包含接下来的 30 条结果，而 `last` 字段则提供了指向最后一页的链接，这可以让我们了解总共有多少条搜索结果。每页 30 条结果的数量也在文档中有所说明，通常可以配置到某个最大值。这对我们意味着什么？要获取所有结果，我们必须实现一个函数，该函数将解析一页上的所有结果，然后调用下一个 URL，直到到达最后一页。这通过递归函数实现，我们检查是否存在 `next` 链接，如果存在则递归调用同一函数。每一页的评论都会被追加到 `output_json` 对象中，最后返回该对象。为了限制我们检索的评论数量，我们使用一个过滤参数来仅获取 2020 年 7 月之后的评论。根据文档，日期必须使用 ISO 8601 格式指定，并通过 `since` 关键字作为参数提供：

```
def get_all_pages(url, params=None, headers=None):
    output_json = []
    response = requests.get(url, params=params, headers=headers)
    if response.status_code == 200:
        output_json = response.json()
        if 'next' in response.links:
            next_url = response.links['next']['url']
            if next_url is not None:
                output_json += get_all_pages(next_url, params, headers)
    return output_json
```

```
out = get_all_pages(
    "https://api.github.com/repos/pytorch/pytorch/issues/comments",
    params={
        'since': '2020-07-01T10:00:01Z',
        'sorted': 'created',
        'direction': 'desc'
    },
    headers={'Accept': 'application/vnd.github.v3+json'})
df = pd.DataFrame(out)

print (df['body'].count())
df[['id','created_at','body']].sample(1)
```

输出：

3870

（此处原文似乎有缺失或错位，关于电话号码的句子与上下文不符，故未翻译）

虽然 GraphQL 自 2015 年被 Facebook 开源以来日益流行，但 REST API 要常见得多。例如，GitHub 将其 API 的第三版维护为 REST API，我们将在蓝图中使用它，而最新的第四版则是 GraphQL API。

我们想要调用的第一个 API 是列出 GitHub 上的所有仓库。REST API 文档的入口点可以在 GitHub 上找到。你可以搜索特定的方法（也称为 *端点*），或者导航到 GitHub 页面查看其详细信息，如图 2-1 所示。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_57_0.png)

如文档所述，这是一个 GET 方法，它将按创建顺序为你提供仓库列表。让我们使用 `requests.get` 方法进行调用，并查看响应状态：

```
python
import requests

response = requests.get('https://api.github.com/repositories',
                       headers={'Accept': 'application/vnd.github.v3+json'})
print(response.status_code)
```

输出：

200

响应代码 200 表示对 API 的调用成功。我们还可以评估响应对象的编码，以确保我们正确处理它。响应对象中包含的一个重要元素是 `headers` 对象。

它是一个字典，包含更详细的信息，例如服务器名称、响应时间戳、状态等。在下面的代码中，我们只提取 API 返回的内容类型和服务器详细信息，但鼓励你查看此对象的所有元素。这些信息大部分都存在于详细的 API 文档中，但检查响应是确保你准确解析响应的另一种方式：

```
print (response.encoding)
print (response.headers['Content-Type'])
print (response.headers['server'])
```

输出：

```
utf-8
application/json; charset=utf-8
GitHub.com
```

查看响应参数，我们了解到响应遵循 UTF-8 编码，内容以 JSON 格式返回。内容可以直接使用 `content` 元素访问，它以字节形式提供有效负载。由于我们已经知道响应是一个 JSON 对象，我们也可以使用 `json()` 命令来读取响应。这会创建一个列表对象，其中每个元素都是一个仓库。我们显示响应中的第一个元素，它标识了创建的第一个 GitHub 仓库。为了简洁起见，我们将输出限制为前 200 个字符：

```
import json
print (json.dumps(response.json()[0], indent=2)[:200])
```

输出：

```
{
  "id": 1,
  "node_id": "MDEwOlJlcG9zaXRvcnkx",
  "name": "grit",
  "full_name": "mojombo/grit",
  "private": false,
  "owner": {
    "login": "mojombo",
    "id": 1,
    "node_id": "MDQ6VXNlcjE=",
```

虽然前面的响应包含一个仓库列表，但在查找特定编程语言时并不实用。使用搜索 API 可能会更好，我们接下来将使用它：

```
response = requests.get('https://api.github.com/search/repositories')
print (response.status_code)
```

输出：

422

之前的请求未成功，因为它返回了状态码 422。此代码表示请求是正确的，但服务器无法处理该请求。这是因为我们没有按照文档中的规定提供任何搜索查询参数。在继续查看响应之前，始终检查并理解状态非常重要。你可以在 HTTP 规范中查看每个状态代码的详细定义。

假设我们想要识别与数据科学相关的、用 Python 编写的 GitHub 仓库。我们将通过添加一个名为 `params` 的第二个参数来修改请求，其中包含搜索词。搜索查询需要按照 GitHub 文档中描述的规则构建。根据这些规则，我们的搜索查询被编码为查找 `data_science`，按语言过滤为 Python (`language:python`)，并将两者组合 (`+`)。这个构建好的查询作为查询参数 `q` 传递给 `params`。我们还传递了包含 `Accept` 参数的 `headers` 参数，其中我们指定 `text-match+json`，以便响应包含匹配的元数据并以 JSON 格式提供响应：

```
response = requests.get('https://api.github.com/search/repositories',
    params={'q': 'data_science+language:python'},
    headers={'Accept': 'application/vnd.github.v3.text-match+json'})
print(response.status_code)
```

输出：

200

如 API 文档中 `/search/repositories` 端点的示例所述，响应包含一个字典，其中包含 `total_count`、`incomplete_results` 和 `items`。需要注意的是，此响应格式与我们之前看到的 `/repositories` 端点不同，我们必须相应地解析此结构。这里我们列出搜索返回的前五个仓库的名称：

```
for item in response.json()['items'][:5]:
    printmd('**' + item['name'] + '**' + ': repository ' +
            item['text_matches'][0]['property'] + ' - "' +
            item['text_matches'][0]['fragment'] + '*" matched with ' + '**' +
            item['text_matches'][0]['matches'][0]['text'] + '**')
```

输出：

**DataCamp**: repository description - "DataCamp data-science courses" matched with **data**

**data-science-from-scratch**: repository description - "code for Data Science From Scratch book" matched with **Data Science**

**data-science-blogs**: repository description - "A curated list of data science blogs" matched with **data science**

**galaxy**: repository description - "Data intensive science for everyone." matched with **Data**

**data-scientist-roadmap**: repository description - "Tutorial coming with "data science roadmap" graphe." matched with **data science**

我们已经了解了如何发出请求和解析响应。让我们考虑一个用例：监控仓库中的评论并确保它们遵守社区准则。我们将为此使用 [列出仓库问题](https://docs.github.com/en/rest/issues/issues?apiVersion=2022-11-28#list-repository-issues) 端点。这里我们必须指定所有者和仓库名称以获取所有问题评论，响应将包含该仓库中所有评论的列表。让我们对 PyTorch 仓库（一个流行的深度学习框架）发出此请求：

```
response = requests.get(
    'https://api.github.com/repos/pytorch/pytorch/issues/comments')
print('Response Code', response.status_code)
print('Number of comments', len(response.json()))
```

输出：

Response Code 200
Number of comments 30

虽然我们看到响应成功了，但返回的评论数量只有 30 条。PyTorch 是一个流行的框架，拥有大量的协作者和用户。在浏览器中查看该仓库的问题页面会显示评论数量要高得多。那么，我们遗漏了什么？

| id | created_at | body |
|---|---|---|
| 2176 | 286601372 | 2017-03-15T00:09:46Z | @soumith 你能解释一下哪个依赖项被破坏了吗？我找不到你提到的 PR。 |

我们通过使用递归分页功能，为 PyTorch 仓库捕获了大约 3,800 条评论，我们在前面的表格中看到了其中一条评论的示例。我们在此创建的数据集可用于应用文本分析蓝图，例如，识别不符合社区准则的评论并标记以供审核。它还可以通过按设定的时间间隔运行来增强，以确保始终捕获最新的评论。

## 速率限制

你在提取评论时可能注意到的一个问题是，我们只能检索到 3,800 条评论。然而，实际评论数量远不止于此。这是 API 应用速率限制的结果。为确保 API 能够持续为所有用户服务并避免其基础设施负载过高，提供商通常会强制执行速率限制。速率限制规定了在特定时间范围内可以向端点发出的请求数量。GitHub 的速率限制政策规定如下：

> 对于未经身份验证的请求，速率限制允许每小时最多 60 次请求。未经身份验证的请求与发起请求的 IP 地址相关联，而不是发出请求的用户。

使用情况信息包含在响应对象的标头部分。我们可以使用 head 方法仅检索标头，然后查看 X-Ratelimit-Limit、X-Ratelimit-Remaining 和 X-RateLimit-Reset 标头元素，从而向 API 发出调用：

```python
response = requests.head(
    'https://api.github.com/repos/pytorch/pytorch/issues/comments')
print('X-Ratelimit-Limit', response.headers['X-Ratelimit-Limit'])
print('X-Ratelimit-Remaining', response.headers['X-Ratelimit-Remaining'])

### Converting UTC time to human-readable format
import datetime
print(
    'Rate Limits reset at',
    datetime.datetime.fromtimestamp(int(
        response.headers['X-RateLimit-Reset'])).strftime('%c'))
```

输出：

```
X-Ratelimit-Limit 60
X-Ratelimit-Remaining 0
Rate Limits reset at Sun Sep 20 12:46:18 2020
```

X-Ratelimit-Limit 表示每单位时间（本例中为一小时）可以发出的请求数量，X-RateLimit-Remaining 是在不违反速率限制的情况下仍可发出的请求数量，X-RateLimit-Reset 表示速率将被重置的时间。不同的 API 端点可能具有不同的速率限制。例如，GitHub Search API 具有每分钟的速率限制。如果你通过发出超出速率限制的请求而超出限制，那么 API 将以 403 状态进行响应。

在进行 API 调用时，我们必须遵守速率限制，并调整调用方式以确保不会使服务器过载。在从仓库中提取评论时（如前面的示例），我们每小时被允许进行 60 次 API 调用。我们可以一个接一个地发出请求，从而迅速耗尽限制，这就是我们早期蓝图的工作方式。接下来显示的函数 `handle_rate_limits` 会减慢请求速度，以确保它们在整个持续时间内均匀分布。它通过应用 sleep 函数将剩余请求均匀分配到剩余时间来实现这一点。这将确保我们的数据提取蓝图遵守速率限制，并合理安排请求间隔，以便下载所有请求的数据：

```python
from datetime import datetime
import time

def handle_rate_limits(response):
    now = datetime.now()
    reset_time = datetime.fromtimestamp(
        int(response.headers['X-RateLimit-Reset']))
    remaining_requests = response.headers['X-Ratelimit-Remaining']
    remaining_time = (reset_time - now).total_seconds()
    intervals = remaining_time / (1.0 + int(remaining_requests))
    print('Sleeping for', intervals)
    time.sleep(intervals)
    return True
```

包括 API 调用在内的网络通信可能因多种原因而失败，例如连接中断、DNS 查找失败、连接超时等。默认情况下，`requests` 库不实现任何重试，因此对我们蓝图的一个很好的补充是实现重试策略。这将允许在指定的失败条件下重试 API 调用。它可以使用 HTTPAdapter 库实现，该库允许对底层 HTTP 连接进行更细粒度的控制。这里我们初始化一个适配器，其重试策略指定对失败尝试进行五次重试。我们还指定这些重试仅应在收到错误状态码 500、503 和 504 时进行。此外，我们指定了 `backoff_factor`¹ 值，该值决定了第二次尝试后尝试之间指数级增加的时间延迟，以确保我们不会频繁冲击服务器。

每个请求对象都会创建一个默认的 Sessions 对象，该对象管理和持久化跨不同请求的连接设置，例如应保持无状态的 cookie、身份验证和代理。到目前为止，我们依赖于默认的 Sessions 对象，但要用我们的重试策略覆盖连接行为，我们必须指定一个自定义适配器，使我们能够使用重试策略。这意味着我们将使用新的 http Session 对象来发出请求，如以下代码所示：

```python
from requests.adapters import HTTPAdapter
from requests.packages.urllib3.util.retry import Retry

retry_strategy = Retry(
    total=5,
    status_forcelist=[500, 503, 504],
    backoff_factor=1
)

retry_adapter = HTTPAdapter(max_retries=retry_strategy)

http = requests.Session()
http.mount("https://", retry_adapter)
http.mount("http://", retry_adapter)

response = http.get('https://api.github.com/search/repositories',
                    params={'q': 'data_science+language:python'})

for item in response.json()['items'][:5]:
    print (item['name'])
```

输出：

```
DataCamp
data-science-from-scratch
data-science-blogs
galaxy
data-scientist-roadmap
```

将所有这些整合在一起，我们可以修改蓝图以处理分页、速率限制和重试，如下所示：

```python
from requests.adapters import HTTPAdapter
from requests.packages.urllib3.util.retry import Retry

retry_strategy = Retry(
    total=5,
    status_forcelist=[500, 503, 504],
    backoff_factor=1
)

retry_adapter = HTTPAdapter(max_retries=retry_strategy)

http = requests.Session()
http.mount("https://", retry_adapter)
http.mount("http://", retry_adapter)

def get_all_pages(url, param=None, header=None):
    output_json = []
    response = http.get(url, params=param, headers=header)
    if response.status_code == 200:
        output_json = response.json()
        if 'next' in response.links:
            next_url = response.links['next']['url']
            if (next_url is not None) and (handle_rate_limits(response)):
                output_json += get_all_pages(next_url, param, header)
    return output_json
```

如果你仔细查看速率限制文档，你会观察到基于所使用的身份验证类型存在不同的速率限制。到目前为止，我们所有的请求都是未经身份验证的请求，速率限制要低得多。我们可以通过注册一个账户来向 GitHub 标识我们的数据提取应用程序。然后我们可以向 API 发出经过身份验证的请求，从而提高速率限制。这种做法确保了未识别的用户或欺诈性应用程序不会滥用 API，并且大多数 API 提供商不允许在没有某种身份验证的情况下访问 API。

这个蓝图向你展示了如何使用简单的 Python `requests` 模块从任何 API 中提取数据并创建你自己的数据集。这是大多数 API 请求工作的基本方式，对于一次性分析和新数据源的初步探索非常有用。回到我们的用例，如果你想确定流行的深度学习框架以便开始学习，那么这个蓝图将是一个不错的选择。或者假设你的组织已经有一个销售预测模型，你想评估添加金融市场新闻对这个模型准确性的益处。假设有一个提供金融新闻的 API，你可以轻松创建一个数据集，应用文本分析蓝图，并测试其与模型的相关性。

---
¹ 在后续调用之间引入的延迟定义为 time_delay={backoff factor} * (2 ** ({number of total retries} - 1))。

## 蓝图：使用 Tweepy 提取 Twitter 数据

为了方便开发者使用其 API，许多流行的服务提供了多种编程语言的软件包，或者至少有一个或多个社区支持的模块。虽然 API 是官方支持的，但这些软件包是维护良好的 Python 模块，它们整合了额外的功能，使其易于使用。这意味着你可以专注于想要提取的数据类型，而不是 API 调用、身份验证等技术细节。在这个蓝图中，我们将使用一个由社区开发和维护的、名为 [Tweepy](https://www.tweepy.org/) 的 Twitter Python 模块。Twitter 维护着一个[不同语言的库列表](https://developer.twitter.com/en/docs/twitter-api/getting-started/about-twitter-api)，其中包括几个 Python 库。我们选择 Tweepy 是因为它被积极维护，并且被许多研究人员使用。虽然这个蓝图使用 Tweepy 从 Twitter API 提取数据，但描述的步骤对于任何其他 API 都是类似的。

我们之前描述了如何使用 Twitter 来分析新营销活动的效果。另一个用例可能是进行文本分析，以了解加密货币的受欢迎程度和情绪，从而预测它们在经济中的采用率和价值。Twitter 是一个社交媒体网络，用户自发地分享简短信息，通常实时对世界事件（如重大灾难或流行的体育赛事）做出反应。用户还可以选择添加地理位置，这使我们能够了解某个城市或地理区域最热门的时事。在 COVID-19 期间政府实施封锁时，一些研究人员使用 Twitter 数据来了解病毒的传播情况以及[封锁的影响](https://www.nature.com/articles/s41467-020-17314-5)，并将其用作经济健康的预测变量。

> 请注意，当使用像 Twitter 这样的公共 API 时，你将从许多用户的公共时间线中检索数据，其中可能包含强烈的、甚至可能具有冒犯性的语言，包括脏话。请意识到这一点，并确保根据你的用例适当处理数据。

## 获取凭证

使用任何 API 的第一步是验证你或你的应用程序的身份。Twitter 要求其 API 的所有用户注册为开发者，并提供他们希望使用 API 的原因的详细信息。这有助于他们识别你并防止任何未经授权的访问。你必须[注册为开发者](https://developer.twitter.com/en/portal/signup)。如果你还没有 Twitter 账户，那么你还需要创建一个。你将被问及创建开发者账户的目的，以及关于你打算如何使用 Twitter API 的其他问题。图 2-2 显示了这些屏幕的一些示例。请提供详细的回答，以确保 Twitter 完全理解你创建开发者账户的目的。例如，在这个蓝图中，我们希望使用 API 提取推文来说明如何操作。由于我们只打算使用提取功能，因此问题“你的应用是否使用推文、转推、点赞、关注或私信功能？”不适用，可以取消选择。在继续之前，你必须阅读并理解每个问题。请注意，此要求因 API 而异，并且可能会更改。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_67_0.png)

现在你有了开发者账户，下一步是创建一个应用。应用的凭证用于进行 API 调用，指定创建应用的原因非常重要。你必须提供应用名称、创建应用的目的以及与应用关联的网站 URL 等详细信息。如果你将此应用用于研究和学习目的，那么你可以在应用描述中说明这一点，并提供与你的项目相关的大学页面或 GitHub 仓库的 URL。一旦应用获得 Twitter 的批准，你可以导航到 *Keys and tokens* 选项卡，如图 2-3 所示，你将找到 *API key* 和 *API secret key* 字段。请注意，这些是进行 API 调用时用于身份验证的凭证，不要泄露它们非常重要。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_68_0.png)

图 2-3. 创建 Twitter 应用并获取凭证。

## 安装和配置 Tweepy

Tweepy 的项目仓库和文档是关于使用 Tweepy 所有信息的最佳来源。我们可以通过在终端中输入 `pip install tweepy` 来安装 Tweepy。接下来，我们必须使用 Twitter API 对应用进行身份验证，我们借助 `tweepy.AppAuthHandler` 模块来完成此操作，我们向其传递上一步获得的 API 密钥和 API 密钥密钥。最后，我们实例化 `tweepy.API` 类，该类将用于进行所有后续的 Twitter API 调用。建立连接后，我们可以确认 API 对象的主机和版本。请注意，由于我们只对公共信息进行只读访问，因此我们使用仅限应用程序的身份验证：

```python
import tweepy

app_api_key = 'YOUR_APP_KEY_HERE'
app_api_secret_key = 'YOUR_APP_SECRET_HERE'

auth = tweepy.AppAuthHandler(app_api_key, app_api_secret_key)
api = tweepy.API(auth)

print ('API Host', api.host)
print ('API Version', api.api_root)
```

输出：

```
API Host api.twitter.com
API Version /1.1
```

## 从搜索 API 提取数据

假设我们想分析对加密货币的看法并确定其受欢迎程度。我们将使用搜索 API 来检索所有提及此内容的推文，以创建我们的数据集。Twitter API 还使用分页来返回多页结果，但我们将使用 Tweepy 库提供的 Cursor 对象来遍历结果，而不是实现我们自己的管理方式。我们将搜索查询传递给 API 对象，并另外指定要提取的推文的语言（本例中为英语）。我们选择仅检索 100 个项目，并通过将结果作为 JSON 对象加载来创建 DataFrame：

```python
search_term = 'cryptocurrency'

tweets = tweepy.Cursor(api.search,
                       q=search_term,
                       lang="en").items(100)

retrieved_tweets = [tweet._json for tweet in tweets]
df = pd.json_normalize(retrieved_tweets)

df[['text']].sample(3)
```

| text |
|---|
| 59 Hi! I've been using OKEx which makes it really easy and safe to buy |

让我们扩展搜索范围，包括与加密货币主题相关的另一个关键词，如 crypto，并暂时过滤掉转推。这是通过在搜索词中附加带有减号的 filter 关键字来完成的。我们还指定希望使用 `tweet_mode=extended` 参数获取推文，这确保我们检索所有推文的完整文本。标准搜索 API 仅搜索过去七天内发布的近期推文的样本，但即使这样也可能数量庞大，为了避免运行蓝图时等待时间过长，我们将自己限制在 12,000 条推文。我们指定参数 `count=30`，这是一次调用中可以检索的最大推文数。因此，考虑到速率限制，我们必须进行 400 次这样的调用才能获得我们的数据集。这在 API 规定的每 15 分钟 450 次请求的速率限制范围内。在尝试这个蓝图时，你可能会超过此速率限制，因此我们通过设置 `wait_on_rate_limit` 参数启用 Tweepy 提供的自动等待功能。我们还设置 `wait_on_rate_limit_notify`，以便在出现此类等待时间时得到通知。如果你在速率限制内，以下函数应在大约五分钟内执行：

```python
api = tweepy.API(auth,
                  wait_on_rate_limit=True,
                  wait_on_rate_limit_notify=True,
                  retry_count=5,
                  retry_delay=10)

search_term = 'cryptocurrency OR crypto -filter:retweets'

tweets = tweepy.Cursor(api.search,
                        q=search_term,
                        lang="en",
                        tweet_mode='extended',
                        count=30).items(12000)

retrieved_tweets = [tweet._json for tweet in tweets]

df = pd.json_normalize(retrieved_tweets)
print('Number of retrieved tweets ', len(df))
df[['created_at','full_text','entities.hashtags']].sample(2)
```

输出：

```
Number of retrieved tweets 12000
```

| created_at | full_text | entities.hashtags |
| :--- | :--- | :--- |
| 10505 Sat Sep 19 22:30:12 +0000 2020 | Milk was created to let liquidity providers (people who have LP tokens) benefit because they can stake LP tokens at SpaceSwap, they get MILK token as a reward as well as 0.3% UniSwap commission.\n\n\n\n\nhttps://t.co/M7sGbIDq4W\n#DeFi #cryptocurrency #UniSwap #altcoin | [{'text': 'DeFi', 'indices': [224, 229]}, {'text': 'cryptocurrency', 'indices': [230, 245]}, {'text': 'UniSwap', 'indices': [246, 254]}, {'text': 'altcoin', 'indices': [256, 264]}] |

| created_at | full_text | entities.hashtags |
| :--- | :--- | :--- |
| 11882 Sat Sep 19 20:57:45 +0000 2020 | 你可以从我们的策展活动中获得股息。参与的最低要求是2000 #steem 委托...通过委托，你不会损失本金的风险。我们可以用 #bitcoin 和所有主要 #cryptocurrencies 支付收益... #cryptocurrency \nhttps://t.co/4b3iH2Al45 | [{'text': 'steem', 'indices': [86, 92]}, {'text': 'bitcoin', 'indices': [195, 203]}, {'text': 'cryptocurrencies', 'indices': [218, 235]}, {'text': 'cryptocurrency', 'indices': [239, 254]}] |

API提供了大量信息，如前面两条推文的示例所示，其中包含重要元素，例如推文发送的日期、推文内容等。Twitter还会返回推文中包含的多个实体，例如话题标签，看看在讨论加密货币时哪些话题标签被大量使用会很有趣：

```python
def extract_entities(entity_list):
    entities = set()
    if len(entity_list) != 0:
        for item in entity_list:
            for key,value in item.items():
                if key == 'text':
                    entities.add(value.lower())
    return list(entities)

df['Entities'] = df['entities.hashtags'].apply(extract_entities)
pd.Series(np.concatenate(df['Entities'])).value_counts()[:25].plot(kind='barh')
```

前面的代码创建了图2-4所示的图表，向我们展示了与加密货币相关的重要话题标签。它包括*bitcoin*和*ethereum*等加密货币的示例，以及它们的交易代码*btc*和*eth*。它还揭示了相关活动，如*trading*和*airdrops*。还提到了*fintech*和*applecash*等实体。乍一看，它已经让你深入了解了正在讨论的各种术语和实体，而交易代码的存在表明这些推文中可能包含一些市场信息。虽然这只是对实体的简单计数，但我们可以使用这个数据集应用更高级的文本分析技术，来确定关于加密货币的流行情绪，并推导实体之间的关系。请注意，结果可能因Twitter搜索运行的时间和API的随机选择而异。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_72_0.png)

图2-4. 讨论加密货币时常用的话题标签。

## 从用户时间线提取数据

搜索并不是与Twitter交互的唯一方式，我们也可以使用API提取特定用户或账户的推文。这可能是一个人，如著名名人或世界领导人，也可能是一个组织，如运动队。例如，如果我们想比较两支受欢迎的一级方程式车队——梅赛德斯和法拉利的推文呢？我们可以提取他们发送的所有推文，并对比他们各自的风格和关注的主要主题。我们提供账户的屏幕名称（MercedesAMGF1）来检索该账户发送的所有推文：

```python
api = tweepy.API(auth, wait_on_rate_limit=True, wait_on_rate_limit_notify=True)

tweets = tweepy.Cursor(api.user_timeline,
                       screen_name='MercedesAMGF1',
                       lang="en",
                       tweet_mode='extended',
                       count=100).items(5000)

retrieved_tweets = [tweet._json for tweet in tweets]
df = pd.io.json.json_normalize(retrieved_tweets)
print ('Number of retrieved tweets ', len(df))
```

输出：

Number of retrieved tweets 3232

如你所见，尽管我们请求了5,000条推文，但只能检索到大约3,200条。这是API施加的限制。让我们也使用他们的屏幕名称（ScuderiaFerrari）检索法拉利车队的推文：

```python
def get_user_timeline(screen_name):
    api = tweepy.API(auth,
                     wait_on_rate_limit=True,
                     wait_on_rate_limit_notify=True)
    tweets = tweepy.Cursor(api.user_timeline,
                           screen_name=screen_name,
                           lang="en",
                           tweet_mode='extended',
                           count=200).items()
    retrieved_tweets = [tweet._json for tweet in tweets]
    df = pd.io.json.json_normalize(retrieved_tweets)
    df = df[~df['retweeted_status.id'].isna()]
    return df

df_mercedes = get_user_timeline('MercedesAMGF1')
print ('Number of Tweets from Mercedes', len(df_mercedes))
df_ferrari = get_user_timeline('ScuderiaFerrari')
print ('Number of Tweets from Ferrari', len(df_ferrari))
```

输出：

Number of Tweets from Mercedes 180
Number of Tweets from Ferrari 203

![](img/2a74631bb6f3184c0f288fb668d3a3ca_73_0.png)

Tweepy实现的一个特点是，在转发的情况下，full_text列会被截断，必须使用retweeted_status.full_text列来检索推文的所有字符。对于我们的用例，转发并不重要，我们通过检查retweeted_status.id是否为空来过滤它们。然而，根据用例，你可以添加一个条件，在转发的情况下用retweeted_status.full_text替换full_text列。

当我们移除转发时，每个车队账户发布的推文数量显著下降。我们将重用第1章的词云蓝图和wordcloud函数，快速可视化两个车队的推文，并确定他们关注的关键词。梅赛德斯的推文似乎非常关注车队参加的比赛，如*tuscangp*、*britishgp*和*race*、*day*。另一方面，法拉利的推文则推广他们的商品，如*ferraristore*，以及车手，如*enzofitti*和*schumachermick*：

```python
from blueprints.exploration import wordcloud

plt.figure()
wordcloud(df_mercedes['full_text'],
          max_words=100,
          stopwords=df_mercedes.head(5).index)

wordcloud(df_ferrari['full_text'],
          max_words=100,
          stopwords=df_ferrari.head(5).index)
```

输出：

![](img/2a74631bb6f3184c0f288fb668d3a3ca_74_0.png)

## 从流式API提取数据

一些API提供近乎实时的数据，这也可以称为*流式数据*。在这种情况下，API会*推送*数据给我们，而不是像我们之前那样等待*get*请求。Twitter流式API就是一个例子。这个API为我们提供实时发送的推文样本，并可以根据多个标准进行过滤。由于这是一个连续的数据流，我们必须以不同的方式处理数据提取过程。Tweepy已经在`StreamListener`类中提供了基本功能，其中包含`on_data`函数。每次流式API推送新推文时，都会调用此函数，我们可以自定义它来实现特定用例的逻辑。

继续以加密货币用例为例，假设我们希望获得不同加密货币的持续更新的情绪度量，以做出交易决策。在这种情况下，我们将跟踪提及加密货币的实时推文，并持续更新流行度分数。另一方面，作为研究人员，我们可能对分析用户在关键直播事件（如超级碗或选举结果公布）期间的反应感兴趣。在这种情况下，我们会在整个事件期间进行监听，并存储结果以供后续分析。为了保持蓝图的通用性，我们创建了`FileStreamListener`类，如下所示，它将管理对传入推文流采取的所有操作。对于Twitter API推送的每条推文，都会调用on_data方法。在我们的实现中，我们将传入的推文收集到100条一批，然后写入带有时间戳的文件。100的选择可以根据系统可用内存进行调整：

```python
from datetime import datetime
import math

class FileStreamListener(tweepy.StreamListener):

    def __init__(self, max_tweets=math.inf):
        self.num_tweets = 0
        self.TWEETS_FILE_SIZE = 100
        self.num_files = 0
        self.tweets = []
        self.max_tweets = max_tweets

    def on_data(self, data):
        while (self.num_files * self.TWEETS_FILE_SIZE < self.max_tweets):
            self.tweets.append(json.loads(data))
            self.num_tweets += 1
            if (self.num_tweets < self.TWEETS_FILE_SIZE):
                return True
            else:
                filename = 'Tweets_' + str(datetime.now().time()) + '.txt'
                print (self.TWEETS_FILE_SIZE, 'Tweets saved to', filename)
                file = open(filename, "w")
                json.dump(self.tweets, file)
                file.close()
                self.num_files += 1
                self.tweets = []
                self.num_tweets = 0
                return True
        return False

    def on_error(self, status_code):
        if status_code == 420:
            print ('Too many requests were made, please stagger requests')
            return False
        else:
            print ('Error {}'.format(status_code))
            return False
```

要访问流式API，基本的应用程序身份验证是不够的。我们还必须提供用户身份验证，这可以在之前显示的同一页面上找到。这意味着流式API请求是由我们代表用户（在本例中是我们自己的账户）创建的应用程序发出的。这也意味着我们必须使用OAuthHandler类，而不是我们之前使用的AppAuthHandler：

user_access_token = 'YOUR_USER_ACCESS_TOKEN_HERE'
user_access_secret = 'YOUR_USER_ACCESS_SECRET_HERE'

auth = tweepy.OAuthHandler(app_api_key, app_api_secret_key)
auth.set_access_token(user_access_token, user_access_secret)
api = tweepy.API(auth, wait_on_rate_limit=True, wait_on_rate_limit_notify=True)

在初始化 `FileStreamListener` 对象时，我们还指定了希望提取的最大推文数量。这相当于一个停止条件，如果未指定，该过程将一直运行，直到被用户终止或因服务器错误而停止。我们通过传入认证对象 (`api.auth`) 和将管理流的对象 (`fileStreamListener`) 来初始化 Twitter 流。我们还请求提供扩展推文。完成后，我们可以使用 `filter` 函数并提供要跟踪的关键词，开始从流中跟踪实时推文：

fileStreamlistener = FileStreamListener(5000)
fileStream = tweepy.Stream(auth=api.auth,
                           listener=fileStreamListener,
                           tweet_mode='extended')
fileStream.filter(track=['cryptocurrency'])

如果您希望在单独的线程中运行提取器，可以向 `filter` 函数传递关键字 `async=True`，这将在一个单独的线程中持续运行。运行一段时间并存储推文后，我们可以像之前一样将其读入 Pandas DataFrame。当发生错误时，`FileStreamListener` 不会尝试重试，而只是打印错误状态码。我们鼓励您实现故障处理并自定义 `on_data` 方法以适应具体用例。

这些蓝图仅提供了访问流行 API 进行数据提取的指导。由于每个 API 都不同，相应 Python 模块提供的功能也会不同。例如，Wikipedia 是另一个用于提取文本数据的流行来源，而 `wikipediaapi` 是支持提取此数据的 Python 模块之一。可以使用命令 `pip install wikipediaapi` 进行安装，由于这是一个公开可用的数据源，因此无需进行身份验证和生成访问令牌。您只需指定 Wikipedia 的版本（语言）和要提取数据的主题名称。以下代码片段展示了下载“Cryptocurrency” Wikipedia 条目的步骤，并显示了该文章的前几行：

import wikipediaapi

wiki_wiki = wikipediaapi.Wikipedia(
        language='en',
        extract_format=wikipediaapi.ExtractFormat.WIKI
)

p_wiki = wiki_wiki.page('Cryptocurrency')
print (p_wiki.text[:200], '....')

输出：

> A cryptocurrency (or crypto currency) is a digital asset designed to work as a medium of exchange wherein individual coin ownership records are stored in a ledger existing in a form of computerized da ....

## 结语

在本章中，我们首先介绍了利用 Python `requests` 库进行 API 调用和数据提取的蓝图。我们还介绍了处理分页结果、速率限制和重试的方法。这些蓝图适用于任何类型的 API，如果您想控制和自定义数据提取的多个方面，它们非常有用。在下一组蓝图中，我们使用了 Tweepy 从 Twitter API 提取数据。这是一个社区开发的 Python 库支持流行 API 并提供经过测试的功能的示例。您通常不必担心实现自己的分页或退避策略，因此少了一件需要担心的事情。如果您的用例需要从流行 API 获取数据，那么使用这样的现有包会很方便。

## 第 3 章

## 抓取网站和提取数据

通常，您会访问一个网站并发现其内容很有趣。如果只有几个页面，您可能可以自己阅读所有内容。但一旦内容量相当大，自己阅读所有内容就变得不可能了。

要使用本书中描述的强大文本分析蓝图，您必须首先获取内容。大多数网站不会有一个“下载所有内容”的按钮，因此我们必须找到一种巧妙的方法来下载（“抓取”）页面。

通常，我们主要对每个单独网页的内容部分感兴趣，对导航等兴趣较小。一旦数据在本地可用，我们就可以使用强大的提取技术将页面分解为标题、内容以及一些元信息（发布日期、作者等）等元素。

## 您将学到什么以及我们将构建什么

在本章中，我们将向您展示如何从网站获取 HTML 数据，并使用强大的工具从这些 HTML 文件中提取内容。我们将通过一个特定数据源——路透社新闻档案的内容来展示这一点。

在第一步中，我们将下载单个 HTML 文件，并使用不同的方法从每个文件中提取数据。

通常，您不会对单个页面感兴趣。因此，我们将构建一个蓝图解决方案。我们将下载并分析一个新闻档案页面（其中包含指向所有文章的链接）。完成后，我们就知道了引用文档的 URL。然后您可以下载这些 URL 处的文档，并将其内容提取到 Pandas DataFrame 中。

学习完本章后，您将对下载 HTML 和提取数据的方法有一个很好的概述。您将熟悉 Python 提供的不同内容提取方法。我们将看到一个下载和提取数据的完整示例。对于您自己的工作，您将能够选择一个合适的框架。在本章中，我们将提供用于提取常用元素的标准蓝图，您可以重复使用。

## 抓取和数据提取

抓取网站是一个复杂的过程，通常包括三个不同的阶段，如图 3-1 所示。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_79_0.png)

在第一步中，我们必须生成网站的所有感兴趣 URL。之后，我们可以使用不同的工具从相应的 URL 下载页面。最后，我们将从下载的页面中提取“净”数据；在这个阶段我们也可以使用不同的策略。当然，永久保存提取的数据至关重要。在本章中，我们使用 Pandas DataFrame，它提供了多种持久化机制。

> ### 抓取并非总是必要：现有数据集的来源
通常，数据集已经可用，您可以将它们作为一个整体下载。这可能是专注于特定内容或用例的特殊数据集。如果您对情感检测感兴趣，来自互联网电影数据库的评论数据集和用于电影的 Rotten Tomatoes 数据集都经常被使用。使用更结构化的数据，Yelp 数据集包含文本和元数据。

除了这些特定领域的数据集，还有更多通用的数据集，如 Common Crawl。为了生成这个数据集，几乎每个月都会爬取整个互联网的部分内容并存储。出于压缩目的，数据以一种称为 WARC 的特殊格式存储。该数据集非常庞大，包含大约二十亿个网页。您可以自由下载存档，或通过 Amazon Web Services (AWS) 上的 S3 存储桶直接访问。

对于实验来说，最简单且可直接访问的数据集之一是所谓的新闻组数据集，它直接内置于 scikit-learn 中。尽管它相当过时，但拥有一个无需下载和转换任何内容即可立即进行实验的数据集非常有用。

由于我们想在本章中展示如何从互联网下载和提取 HTML 内容，因此不会使用这些现有数据集。

## 介绍路透社新闻档案

假设我们对分析当前和过去的政治局势感兴趣，并正在寻找合适的数据集。我们想发现一些趋势，揭示一个词或主题首次出现的时间等等。为此，我们的目标是将文档转换为 Pandas DataFrame。

显然，新闻标题和文章非常适合满足这些需求的数据库。如果可能，我们应该找到一个可以追溯几年，甚至几十年的档案。

一些报纸有这样的档案，但其中大多数也有一定的政治倾向，如果可能的话，我们希望避免这种情况。我们正在寻找尽可能中立的内容。

这就是为什么我们决定使用路透社新闻档案。路透社是一个国际新闻组织，作为新闻机构运作；换句话说，它向许多不同的出版物提供新闻。它成立于一百多年前，其档案中拥有大量新闻文章。由于多种原因，它是内容的良好来源：

- 它在政治上是中立的。
- 它拥有庞大的新闻档案。
- 新闻文章按版块分类。
- 重点不在于特定地区。
- 几乎每个人都能在那里找到一些有趣的标题。
- 它有宽松的数据下载政策。
- 它连接性非常好，网站本身速度也很快。

## 搜索数据

如果我们对新闻感兴趣，使用大型报纸或通讯社的档案库是一个显而易见的解决方案。然而，有时找到合适的内容并不容易。假设我们对“挖掘者”感兴趣，并想下载相关内容。由于我们不知道哪些网站包含相应内容，我们必须先找到它们。

幸运的是，如今的互联网搜索引擎使用极其复杂的算法，当你提供具体的搜索查询时，它们能给出良好的结果。如果数据在（公开）网络上可用，搜索引擎几乎肯定能找到它。搜索数据最困难的部分之一是知道使用哪些搜索词。

通过在不同的搜索引擎上运行各种搜索词，我们可以使用统计（或更复杂的方法）来找到最相关的网站。这需要重复许多搜索请求并计算结果数量。API 对于运行这些搜索很有帮助，并且大型搜索引擎（如 Google 和 Bing）都提供 API。

找到有用的数据源后，你必须检查其页面数量。在这种情况下，搜索引擎也可以提供帮助，使用专门的习语作为搜索词：

- 使用 `site:domain` 将搜索限制在单个域名内。
- 在更具体的情况下，`inurl:/path/` 也可能有帮助，但语法在不同搜索引擎之间有所不同。
- 这些方法可以组合使用；假设你想搜索 URL 中包含 NumPy 的 Python 文章，并比较 stackoverflow.com 和 quora.com。相应的搜索词将是 `site:quora.com python inurl:numpy` 与 `site:stackoverflow.com python inurl:numpy`。
- 更多信息可在搜索引擎的帮助页面上找到，例如 [Google 的可编程搜索引擎页面](https://programmablesearchengine.google.com/about/)。

请注意，搜索引擎是为交互式操作而构建的。如果你执行太多（自动化的）搜索，引擎将开始发送验证码，并最终阻止你。

## URL 生成

要从路透社的档案库下载内容，我们需要知道内容页面的 URL。在我们知道 URL 之后，下载本身很容易，因为有强大的 Python 工具可以完成这项任务。

乍一看，找到 URL 似乎很容易，但在实践中通常并非如此简单。这个过程被称为 *URL 生成*，在许多爬虫项目中，这是最困难的任务之一。我们必须确保不会系统性地遗漏 URL；因此，在开始时仔细思考这个过程至关重要。正确执行 URL 生成也可以极大地节省时间。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_82_0.png)

## 下载之前

要小心：有时下载数据是非法的。规则和法律情况可能取决于数据托管的国家以及数据被下载到的国家。通常，网站有一个名为“使用条款”或类似名称的页面，值得一看。

如果数据只是临时保存，搜索引擎的相同规则可能适用。由于像 Google 这样的搜索引擎无法阅读和理解它们索引的每个页面的使用条款，因此有一个非常古老的协议叫做机器人排除标准。使用此协议的网站在顶级目录中有一个名为 robots.txt 的文件。该文件可以自动下载和解释。对于单个网站，也可以手动阅读并解释数据。经验法则是，如果没有 Disallow: *，你应该被允许下载并（临时）保存内容。

有许多不同的可能性：

*爬虫*
从网站的主页（或某个部分）开始，下载同一网站上的所有链接。爬虫可能需要一些时间。

*URL 生成器*
编写 URL 生成器是一个稍微复杂一点的解决方案。这最适合用于像论坛、博客等分层组织的内容。

*搜索引擎*
向搜索引擎询问特定的 URL，并仅下载这些特定的 URL。

*站点地图*
一个名为 sitemap.xml 的标准最初是为搜索引擎设计的，这是一个有趣的替代方案。一个名为 sitemap.xml 的文件包含网站上所有页面的列表（或对子站点地图的引用）。与 *robots.txt* 不同，文件名不是固定的，有时可以在 *robots.txt* 本身中找到。最好的猜测是在网站的顶级目录中查找 *sitemap.xml*。

*RSS*
RSS 格式最初是为新闻源设计的，目前仍广泛用于订阅频繁更改的内容源。它通过 XML 文件工作，不仅包含 URL，还包含文档标题，有时还有文章摘要。

*专用程序*
从社交网络和类似内容下载数据通常通过使用 GitHub 上可用的专用程序来简化（例如用于 Facebook 聊天的 Facebook Chat Downloader，用于 Instagram 的 Instaloader 等）。

在接下来的章节中，我们将重点介绍 *robots.txt*、*sitemaps.xml* 和 RSS 源。在本章后面，我们将展示一个使用 URL 生成器的多阶段下载。

> **注意：如果可用，请使用 API 下载数据**
> 与生成 URL、下载内容并提取数据相比，使用 API 要容易得多，也更稳定。你将在第 2 章中找到更多信息。

## 蓝图：下载和解释 robots.txt

在网站上找到内容通常并不容易。为了看看前面提到的技术如何实际应用，我们将看看路透社的新闻档案库。当然，（几乎）任何其他网站的工作方式都类似。

如前所述，*robots.txt* 是一个很好的起点：

```
### robots_allow.txt for www.reuters.com
### Disallow: /*/key-developments/article/*

User-agent: *
Disallow: /finance/stocks/option
[...]
Disallow: /news/archive/commentary

SITEMAP: https://www.reuters.com/sitemap_index.xml
SITEMAP: https://www.reuters.com/sitemap_news_index.xml
SITEMAP: https://www.reuters.com/sitemap_video_index.xml
SITEMAP: https://www.reuters.com/sitemap_market_index.xml
SITEMAP: https://www.reuters.com/brandfeature/sitemap

User-agent: Pipl
Disallow: /
[...]
```

一些用户代理不允许下载任何内容，但其余的可以。我们可以在 Python 中以编程方式检查这一点：

```python
import urllib.robotparser
rp = urllib.robotparser.RobotFileParser()
rp.set_url("https://www.reuters.com/robots.txt")
rp.read()
rp.can_fetch("*", "https://www.reuters.com/sitemap.xml")
```

输出：

```
True
```

## 蓝图：从 sitemap.xml 查找 URL

路透社甚至很贴心地提到了[新闻站点地图](https://www.reuters.com/sitemap.xml)的 URL，它实际上只包含对[其他站点地图文件](https://www.reuters.com/sitemap-news.xml)的引用。让我们下载它。撰写本文时的摘录如下所示：<sup>1</sup>

```xml
[...]
<url>
  <loc>https://www.reuters.com/article/us-health-vaping-marijuana-idUSKBN1WG4KT</loc>
  <news:news>
    <news:publication>
      <news:name>Reuters</news:name>
      <news:language>eng</news:language>
    </news:publication>
    <news:publication_date>2019-10-01T08:37:37+00:00</news:publication_date>
    <news:title>Banned in Boston: Without vaping, medical marijuana patients must adapt</news:title>
    <news:keywords>Headlines,Credit RSS</news:keywords>
  </news:news>
</url>
[...]
```

<sup>1</sup> 路透社是一个新闻网站，每天都在变化。因此，运行代码时请期待完全不同的结果！

最有趣的部分是包含 `<loc>` 的行，因为它包含文章的 URL。过滤出所有这些 `<loc>` 行会得到一个新闻文章的 URL 列表，之后可以下载。

由于 Python 拥有极其丰富的库生态系统，找到站点地图解析器并不难。有几个可用的，例如 `ultimate-sitemap-parser`。然而，这个解析器会下载整个站点地图层次结构，这对我们来说有点过于复杂，因为我们只想要 URL。

将 `sitemap.xml` 转换为关联数组（哈希）很容易，在 Python 中称为 dict：<sup>2</sup>

```python
import xmltodict
import requests

sitemap = xmltodict.parse(requests.get(
    'https://www.reuters.com/sitemap_news_index1.xml').text)
```

让我们在实际下载文件之前检查一下 dict 中的内容：<sup>3</sup>

```python
urls = [url["loc"] for url in sitemap["urlset"]["url"]]
### 只打印前几个 URL 以避免占用太多空间
print("\n".join(urls[0:3]))
```

输出：

```
https://www.reuters.com/article/us-japan-fukushima/ex-tepco-bosses-cleared-over-fukushima-nuclear-disaster-idUSKBN1W40CP
https://www.reuters.com/article/us-global-oil/oil-prices-rise-as-saudi-supply-risks-come-into-focus-idUSKBN1W405X
https://www.reuters.com/article/us-saudi-aramco/iran-warns-against-war-as-us-and-saudi-weigh-response-to-oil-attack-idUSKBN1W40VN
```

我们将在下一节中使用这个 URL 列表并下载其内容。

<sup>2</sup> 你可能需要先使用 `pip install xmltodict` 安装该包。

<sup>3</sup> 路透社是一个新闻网站，内容不断更新。请注意，你的结果肯定会有所不同！

## 蓝图：从RSS中查找URL

由于路透社是一个新闻网站，它也通过RSS订阅源提供文章访问。几年前，如果你可以订阅某个来源，浏览器会在URL旁边显示一个RSS图标。虽然那个时代已经过去，但找到RSS订阅源的URL仍然不太困难。在网站底部，我们可以看到一行导航图标，如图3-2所示。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_86_0.png)

那个看起来像WIFI指示器的图标就是指向RSS订阅源页面的链接。通常（有时更容易）可以通过查看相应网页的源代码并搜索RSS来找到它。

世界新闻RSS订阅源的URL是 http://feeds.reuters.com/Reuters/worldNews⁴ ，并且可以很容易地在Python中解析，如下所示：

```
import feedparser
feed = feedparser.parse('http://feeds.reuters.com/Reuters/worldNews')
```

RSS文件的具体格式可能因网站而异。然而，大多数时候我们会发现标题和链接作为字段⁵：

```
[(e.title, e.link) for e in feed.entries]
```

输出：

```
[('Cambodian police search for British woman, 21, missing from beach',
 'http://feeds.reuters.com/~r/Reuters/worldNews/~3/xq6Hy6R9lxo/cambodian-police-search-for-british-woman-21-missing-from-beach-idUSKBN1X70HX'),
 ('Killing the leader may not be enough to stamp out Islamic State',
 'http://feeds.reuters.com/~r/Reuters/worldNews/~3/jbDXkbcQFPA/killing-the-leader-may-not-be-enough-to-stamp-out-islamic-state-idUSKBN1X7203'), [...]
]
```

在我们的案例中，我们更感兴趣的是“真实”的URL，它们包含在id字段中：

```
[e.id for e in feed.entries]
```

输出：

```
['https://www.reuters.com/article/us-cambodia-britain-tourist/cambodian-police-search-for-british-woman-21-missing-from-beach-idUSKBN1X70HX?feedType=RSS&feedName=worldNews',
 'https://www.reuters.com/article/us-mideast-crisis-baghdadi-future-analysis/killing-the-leader-may-not-be-enough-to-stamp-out-islamic-state-idUSKBN1X7203?feedType=RSS&feedName=worldNews',
 'https://www.reuters.com/article/us-britain-eu/eu-approves-brexit-delay-until-january-31-as-pm-johnson-pursues-election-idUSKBN1X70NT?feedType=RSS&feedName=worldNews', [...]
]
```

太好了，我们找到了一种替代方法来获取URL列表，当没有*sitemap.xml*可用时可以使用。

有时你仍然会遇到所谓的*Atom订阅源*，它们基本上以不同的格式提供与RSS相同的信息。

如果你想实现一个网站监控工具，定期查看路透社新闻（或其他新闻来源）或RSS（或Atom）将是一个很好的前进方向。

如果你对整个网站感兴趣，寻找*sitemap.xml*是一个极好的主意。有时它可能很难找到（提示可能在*robots.txt*中），但几乎总是值得付出额外努力去找到它。

如果你找不到*sitemap.xml*并且你计划定期下载内容，那么选择RSS是一个不错的第二选择。

只要有可能，尽量避免通过爬取网站来获取URL。这个过程在很大程度上是不可控的，可能需要很长时间，并且可能产生不完整的结果。

⁴ 就在撰写本文后不久，路透社停止了提供RSS订阅源，这引起了公众的强烈抗议。我们希望RSS订阅源能够恢复。GitHub上本章的Jupyter笔记本使用了来自互联网档案馆的RSS订阅源的存档版本。

⁵ 如前所述，路透社是一个动态生成的网站，你的结果会有所不同！

## 下载数据

乍一看，下载数据似乎是爬取过程中最困难和最耗时的部分。通常，事实并非如此，因为你可以以高度标准化的方式完成它。

在本节中，我们展示了下载数据的不同方法，包括使用Python库和外部工具。特别是对于大型项目，使用外部程序有一些优势。

与几年前相比，今天的互联网速度要快得多。大型网站通过使用内容分发网络来应对这一发展，这可以将它们的速度提高几个数量级。这对我们帮助很大，因为实际的下载过程不像以前那么慢，而更多地受限于我们自己的带宽。

## 高效下载的技巧

以下策略将帮助你高效地下载网站：

*压缩*
HTML通常非常冗长，可以轻松地被压缩几个数量级。为了节省带宽，支持gzip压缩（deflate或brotli也是可能的）的下载程序将节省大量的带宽和时间。

*内容分发网络（CDN）*
像AWS这样的云服务器拥有极其强大的互联网连接。为了避免服务器过载，应谨慎使用并行下载。务必使用“宽限期”，并在请求之间等待一段时间。为了使流量看起来更像人类（并避免被服务器自动排除），随机化这个间隔通常是个好主意。

*保持连接*
在过去的几年里，大多数服务器已经开始使用HTTPS/TLS协议进行安全数据传输。该协议的握手过程相当复杂。它包括检查公钥/私钥，并在实际加密传输开始之前创建对称会话密钥（Diffie-Hellman密钥交换）。

浏览器相当聪明，为此会话密钥有一个特殊的缓存。在寻找专门的下载程序时，选择一个也有这种缓存的程序。为了实现更小的延迟，可以使用HTTP keep-alive来回收TCP连接。Python requests库通过Session抽象支持此功能。

*保存文件*
在许多项目中，将下载的HTML页面（临时）保存在文件系统中已被证明是有用的。当然，结构化内容可以即时提取，但如果出现问题或页面结构与预期不同，将很难找到和调试。这在开发过程中尤其有用。

*从简单开始*
在大多数蓝图中，requests非常适合下载页面。它提供了一个不错的接口，并且在Python环境中工作。

*避免被封禁*
大多数网站不喜欢被爬取，并且相当多的网站已经实施了反爬措施。如果你计划下载许多页面，请保持礼貌并在请求之间添加宽限期。

> 如果你无论如何都被封禁了，你应该通过检查内容和响应代码来主动发现这一点。然后，更改IP地址或使用IPv6、代理服务器、VPN，甚至Tor网络都是可能的选项。

*法律方面*
根据你居住的地方和网站的使用条款，爬取可能根本不被允许。

## 蓝图：使用Python下载HTML页面

要下载HTML页面，需要知道URL。正如我们所看到的，URL包含在站点地图中。让我们使用这个列表来下载内容：

```
%%time
s = requests.Session()
for url in urls[0:10]:
    # get the part after the last / in URL and use as filename
    file = url.split("/")[-1]

    r = s.get(url)
    if r.ok:
        with open(file, "w+b") as f:
            f.write(r.text.encode('utf-8'))
    else:
        print("error with URL %s" % url)
```

输出：
CPU times: user 117 ms, sys: 7.71 ms, total: 124 ms
Wall time: 314 ms

根据你的互联网连接，可能需要更长时间，但这相当快。使用会话抽象，我们通过利用keep-alive、SSL会话缓存等确保最高速度。

## 下载URL时使用适当的错误处理

下载URL时，你正在使用网络协议与远程服务器通信。可能会发生许多种错误，例如URL更改、服务器无响应等。示例只是显示了一条错误消息；在现实生活中，你的解决方案可能应该更复杂。

## 蓝图：使用wget下载HTML页面

一个用于批量下载页面的好工具是`wget`，它是一个命令行工具，几乎适用于所有平台。在Linux和macOS上，`wget`应该已经安装，或者可以使用包管理器轻松安装。在Windows上，有一个移植版本可在[https://oreil.ly/2Nl0b](https://oreil.ly/2Nl0b)找到。

`wget`支持URL列表下载和HTTP keep-alive。通常，每个HTTP请求需要一个单独的TCP连接（或Diffie-Hellman密钥交换；参见第67页的“高效下载的技巧”）。`wget`的`-nc`选项将检查文件是否已经下载。这样，我们可以避免重复下载内容。我们现在可以随时停止进程并重新启动而不会丢失数据，这在Web服务器阻止我们、我们的互联网连接中断等情况下非常重要。让我们将上一个蓝图中的URL列表保存到一个文件中，并将其用作下载模板：

```
with open("urls.txt", "w+b") as f:
    f.write("\n".join(urls).encode('utf-8'))
```

现在转到你的命令行（或Jupyter中的终端标签页）并调用`wget`：

```
wget -nc -i urls.txt
```

`-i`选项告诉`wget`要下载的URL列表。看到`wget`如何跳过现有文件（由于`-nc`选项）以及下载速度有多快是很有趣的。

`wget`也可以使用`-r`选项递归下载网站。

> **锁定风险！**
小心，这可能导致长时间运行的进程，最终你可能会被网站锁定。在尝试递归下载时，将`-r`与`-l`（递归级别）结合使用通常是个好主意。

有几种不同的方法可以下载数据。对于中等数量的页面（比如几百到一千页），直接在Python程序中下载是标准方法。我们推荐`requests`库，因为它易于使用。

下载超过几千页通常通过多阶段过程效果更好，首先生成URL列表，然后通过专用程序（如`wget`）在外部下载它们。

## 提取半结构化数据

在接下来的章节中，我们将探索从路透社文章中提取数据的不同方法。我们将从使用正则表达式开始，然后转向使用功能完备的HTML解析器。

最终，我们将关注不止一篇文章的数据，但作为第一步，我们将专注于单篇文章。让我们以“波士顿禁令：无电子烟，医用大麻患者必须适应”作为示例。

## 蓝图：使用正则表达式提取数据

浏览器将是剖析文章最重要的工具之一。首先打开URL并使用“查看源代码”功能。第一步，我们可以看到标题很有趣。查看HTML，标题被`<title>`和`<h1>`标签包围。

```
[...]
<title>Banned in Boston: Without vaping, medical marijuana patients must adapt - Reuters</title>
[...]
<h1 class="ArticleHeader_headline">Banned in Boston: Without vaping, medical marijuana patients must adapt</h1>
[...]
```

## HTML代码随时间变化

本节描述的程序使用的是本书编写时的HTML代码。然而，发布者可以随时更改其网站结构，甚至删除内容。一个替代方案是使用Wayback Machine的数据。路透社网站在那里有镜像，并保存了保留布局和HTML结构的快照。

也请查看本书的GitHub存档。如果布局发生变化且程序不再可用，那里将提供替代链接（和站点地图）。

从程序上讲，提取标题可以通过正则表达式实现，无需使用任何其他库。让我们先下载文章并将其保存到名为*us-health-vaping-marijuana-idUSKBN1WG4KT.html*的本地文件中。

```python
import requests

url = 'https://www.reuters.com/article/us-health-vaping-marijuana-idUSKBN1WG4KT'

### use the part after the last / as filename
file = url.split("/")[-1] + ".html"
r = requests.get(url)
with open(file, "w+b") as f:
    f.write(r.text.encode('utf-8'))
```

提取标题的Python蓝图可能如下所示：

```python
import re

with open(file, "r") as f:
    html = f.read()
    g = re.search(r'<title>(.*)</title>', html, re.MULTILINE|re.DOTALL)
    if g:
        print(g.groups()[0])
```

输出：
Banned in Boston: Without vaping, medical marijuana patients must adapt - Reuters

`re`库并未完全集成到Python字符串处理中。换句话说，它不能作为字符串的方法来调用。由于我们的HTML文档包含多行，我们必须使用`re.MULTILINE|re.DOTALL`。有时需要级联调用`re.search`，但这确实会使代码更难阅读。

在Python中使用`re.search`而不是`re.match`至关重要，这与许多其他编程语言不同。后者尝试匹配整个字符串，由于`<title>`之前和`</title>`之后都有数据，因此它会失败。

## 蓝图：使用HTML解析器进行提取

文章还有更多有趣的部分，使用正则表达式提取会很繁琐。文章中有文本，有相关的发布日期，还有作者署名。使用HTML解析器可以更容易地完成这些。⁶ 幸运的是，通过名为Beautiful Soup的Python包，我们拥有一个处理此问题的极其强大的库。如果你还没有安装Beautiful Soup，请立即使用`pip install bs4`或`conda install bs4`进行安装。Beautiful Soup具有容错性，也可以解析在管理不善的网站上常见的“糟糕”HTML。

⁶ HTML无法用正则表达式解析。

接下来的几节将利用新闻档案中所有文章都具有相同结构这一事实。幸运的是，对于大多数大型网站来说确实如此，因为页面不是手工制作的，而是由内容管理系统从数据库生成的。

## 提取标题/大标题

在Beautiful Soup中选择内容使用所谓的选择器，这些选择器需要在Python程序中给出。找到它们有点棘手，但有一些结构化的方法。几乎所有现代浏览器都支持Web Inspector，这对于查找CSS选择器很有用。在文章加载时，在浏览器中打开Web Inspector（通常通过按F12实现），然后单击Web Inspector图标，如图3-3所示。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_93_0.png)

将鼠标悬停在标题上，您将看到相应的元素被高亮显示，如图3-4所示。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_93_1.png)

单击标题以在Web Inspector中显示它。它应该看起来像这样：

```html
<h1 class="ArticleHeader_headline">Banned in Boston: Without vaping, medical marijuana patients must adapt</h1>
```

使用CSS表示法，⁷ 可以使用`h1.ArticleHeader_headline`选择此元素。Beautiful Soup理解这一点：

```python
from bs4 import BeautifulSoup
soup = BeautifulSoup(html, 'html.parser')
soup.select("h1.ArticleHeader_headline")
```

输出：

```html
[<h1 class="ArticleHeader_headline">Banned in Boston: Without vaping, medical marijuana patients must adapt</h1>]
```

> ⁷ 参见Eric A. Meyer和Estelle Weyl所著的《CSS权威指南（第4版）》（O'Reilly，2017年）

Beautiful Soup使其更加简单，允许我们直接使用标签名称：

```python
soup.h1
```

输出：

```html
<h1 class="ArticleHeader_headline">Banned in Boston: Without vaping, medical marijuana patients must adapt</h1>
```

通常，前面HTML片段中最有趣的部分是去除周围HTML杂乱内容后的实际文本。Beautiful Soup可以提取它：

```python
soup.h1.text
```

输出：

```
'Banned in Boston: Without vaping, medical marijuana patients must adapt'
```

请注意，与正则表达式解决方案相比，Beautiful Soup已经去除了不必要的空白。

不幸的是，对于标题，这效果不佳：

```python
soup.title.text
```

输出：

```
'\n            Banned in Boston: Without vaping, medical marijuana patients must adapt - Reuters'
```

在这里，我们需要手动清理数据并去除`- Reuters`后缀。

## 提取文章正文

与前面描述的查找标题选择器的过程类似，您可以轻松找到选择器`div.StandardArticleBody_body`处的文本内容。使用`select`时，Beautiful Soup返回一个列表。通常，从底层HTML结构可以清楚地看出列表只包含一个项目，或者我们只对第一个元素感兴趣。我们可以使用便捷方法`select_one`：

```python
soup.select_one("div.StandardArticleBody_body").text
```

输出：

```
"WASHINGTON (Reuters) - In the first few days of the four-month ban [...]"
```

## 提取图片说明

但是等等，除了文本之外，这一部分还包含带有说明文字的图片，这些说明文字可能单独相关。因此，再次使用Web Inspector将鼠标悬停在图片上，找到相应的CSS选择器。所有图片都包含在`<figure>`元素中，所以让我们选择它们：

```python
soup.select("div.StandardArticleBody_body figure img")
```

输出：

```html
[<img aria-label="FILE PHOTO: An employee puts down an eighth of an ounce marijuana after letting a customer smell it outside the Magnolia cannabis lounge in Oakland, California, U.S. April 20, 2018. REUTERS/Elijah Nouvelage" src="//s3.reutersmedia.net/resources/r/?m=02&amp;d=20191001&amp;t=2&amp;i=1435991144&amp;r=LYNXMPEF9039L&amp;w=20"/>, <img src="//s3.reutersmedia.net/resources/r/?m=02&amp;d=20191001&amp;t=2&amp;i=1435991145&amp;r=LYNXMPEF9039M"/>]
```

仔细检查结果，此代码仅包含一张图片，而浏览器显示了许多图片。这是网页中常见的模式。图片的代码不在页面本身中，而是由客户端JavaScript稍后添加的。从技术上讲这是可能的，尽管这不是最佳实践。从内容的角度来看，如果图片源包含在原始服务器生成的页面中，并通过CSS稍后使其可见，那会更好。这也将有助于我们的提取过程。无论如何，我们对图片的说明文字更感兴趣，因此正确的选择器是将`img`替换为`figcaption`。

```python
soup.select("div.StandardArticleBody_body figcaption")
```

输出：

```html
[<figcaption><div class="Image_caption"><span>FILE PHOTO: An employee puts down an eighth of an ounce marijuana after letting a customer smell it outside the Magnolia cannabis lounge in Oakland, California, U.S. April 20, 2018. REUTERS/Elijah Nouvelage</span></div></figcaption>,

<figcaption class="Slideshow_caption">Slideshow<span class="Slideshow_count">(2 Images)</span></figcaption>]
```

## 提取URL

下载许多HTML文件时，如果文件没有单独保存，通常很难找到文件的原始URL。此外，URL可能会更改，通常最好使用标准（称为规范）URL。幸运的是，有一个名为`<link rel="canonical">`的HTML标签可以用于此目的。该标签不是强制性的，但它非常常见，因为它也被搜索引擎考虑在内，并有助于获得良好的排名：

```python
soup.find("link", {'rel': 'canonical'})['href']
```

输出：

```
'https://www.reuters.com/article/us-health-vaping-marijuana-idUSKBN1WG4KT'
```

## 提取列表信息（作者）

查看源代码，文章的作者在 `<meta name="Author">` 标签中提及。

```python
soup.find("meta", {'name': 'Author'})['content']
```

输出：

```
'Jacqueline Tempera'
```

然而，这仅返回一位作者。阅读正文，会发现还有另一位作者，遗憾的是，该信息并未包含在页面的元数据中。当然，可以通过在浏览器中选择元素并使用 CSS 选择器来再次提取：

```python
sel = "div.BylineBar_first-container.ArticleHeader_byline-bar \n      div.BylineBar_byline span"
soup.select(sel)
```

输出：

```
[<span><a href="/journalists/jacqueline-tempera" target="_blank">
  Jacqueline Tempera</a>, </span>,
 <span><a href="/journalists/jonathan-allen" target="_blank">
  Jonathan Allen</a></span>]
```

提取作者姓名则非常直接：

```python
[a.text for a in soup.select(sel)]
```

输出：

```
['Jacqueline Tempera, ', 'Jonathan Allen']
```

## 语义与非语义内容

与前面的示例不同，`sel` 选择器并非*语义化*的。选择是基于类似布局的类名进行的。这目前效果良好，但如果布局发生变化，很可能会失效。因此，如果代码可能不仅执行一次或批量执行，而且未来还需要运行，那么最好避免使用这类选择器。

## 提取链接文本（栏目）

栏目很容易提取。再次使用 Web 检查器，我们可以找到以下 CSS 选择器：

```python
soup.select_one("div.ArticleHeader_channel a").text
```

输出：

```
'Politics'
```

## 提取阅读时间

阅读时间可以通过 Web 检查器轻松找到：

```python
soup.select_one("p.BylineBar_reading-time").text
```

输出：

```
'6 Min Read'
```

## 提取属性（ID）

拥有一个唯一标识文章的主键很有帮助。ID 也存在于 URL 中，但可能需要一些启发式方法和高级分割才能找到它。使用浏览器的“查看源代码”功能并搜索此 ID，我们看到它是文章容器的 `id` 属性：

```python
soup.select_one("div.StandardArticle_inner-container")['id']
```

输出：

```
'USKBN1WG4KT'
```

## 提取署名信息

除了作者，文章还包含更多署名信息。它们位于文本末尾，并驻留在一个特殊的容器中：

```python
soup.select_one("p.Attribution_content").text
```

输出：

```
'Reporting Jacqueline Tempera in Brookline and Boston, Massachusetts, and Jonathan Allen in New York; Editing by Frank McGurty and Bill Berkrot'
```

## 提取时间戳

对于许多统计目的来说，了解文章发布的时间至关重要。这在栏目旁边有提及，但遗憾的是，它被构造成人类可读的格式（如“3 天前”）。这可以解析，但很繁琐。要了解真实的发布时间，可以在 HTML 的 `head` 元素中找到正确的元素：

```python
ptime = soup.find("meta", { 'property': "og:article:published_time"})['content']
print(ptime)
```

输出：

```
2019-10-01T19:23:16+0000
```

字符串本身已经很有用（特别是这种表示法，我们稍后会看到），但 Python 提供了轻松将其转换为 `datetime` 对象的功能：

```python
from dateutil import parser
parser.parse(ptime)
```

输出：

```
datetime.datetime(2019, 10, 1, 19, 23, 16, tzinfo=tzutc())
```

如果 `modified_time` 比 `published_time` 更相关，也可以对 `modified_time` 进行同样的操作。

仅将正则表达式用于粗略提取。HTML 解析器虽然较慢，但更易于使用且更稳定。

通常，查看文档的语义结构，并使用具有语义类名的 HTML 标签来查找结构化元素的值是很有意义的。这些标签的优势在于，它们在大量网页中是相同的。因此，提取其内容只需实现一次，并且可以重复使用。

除了极其简单的情况外，请尽可能尝试使用 HTML 解析器。以下侧边栏讨论了几乎在任何 HTML 文档中都能找到的一些标准结构。

## 标准化提取

通常，提取每个文档的至少这些标准化部分是一个好主意：

-   标题：使用 `<title>` 或 `<h1>` 标签。
-   网页摘要：查找 `<meta name="description">`。
-   结构化头部信息：在 OpenGraph 中标准化。在页面源代码中搜索 `og:`。
-   网页的 URL：URL 本身可能包含有价值的信息，可以在 `<link rel="canonical">` 中找到。
-   URL 结构：现代 URL 通常不是加密的，而是包含大量信息，例如组织在文件夹中的类别（栏目）、ID，甚至是博客中的时间戳。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_99_0.png)

## 蓝图：爬取

到目前为止，我们已经了解了如何下载网页并使用 HTML 解析技术提取内容。从商业角度来看，查看单个页面通常并不那么有趣，但您希望看到全貌。为此，您需要更多的内容。

幸运的是，我们可以将所学知识结合起来，下载内容存档或整个网站。这通常是一个多阶段过程，您需要先生成 URL，下载内容，找到更多 URL，依此类推。

本节详细介绍了其中一个“爬取”示例，并创建了一个可扩展的蓝图，可用于下载数千（或数百万）个页面。

## 用例介绍

解析单篇路透社文章是一个不错的练习，但路透社的存档要大得多，包含许多文章。也可以使用我们涵盖的技术来解析更大量的内容。想象一下，您想要下载并提取，例如，一个包含用户生成内容的整个论坛或一个包含科学文章的网站。如前所述，找到文章的正确 URL 通常是最困难的。

不过，这种情况并非如此。可以使用 *sitemap.xml*，但路透社非常慷慨地提供了一个专门的存档页面 [https://www.reuters.com/news/archive](https://www.reuters.com/news/archive)。还提供了分页功能，因此可以回溯时间。

图 3-5 展示了下载部分存档（称为*爬取*）的步骤。该过程如下：

1.  定义应下载多少页存档。
2.  将存档的每一页下载到名为 *page-000001.html*、*page-000002.html* 等的文件中，以便于检查。如果文件已存在，则跳过此步骤。
3.  对于每个 *page-*.html* 文件，提取所引用文章的 URL。
4.  对于每个文章 URL，将文章下载到本地 HTML 文件中。如果文章文件已存在，则跳过此步骤。
5.  对于每个文章文件，将内容提取到一个 `dict` 中，并将这些 `dict` 组合成一个 Pandas DataFrame。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_99_1.png)

## 错误处理与生产级软件

为简化讨论，本章所有示例程序均未使用错误处理。但对于生产级软件，你应当使用异常处理。由于HTML可能频繁变动且页面可能不完整，错误随时可能发生，因此建议大量使用`try/except`并记录错误日志。若出现系统性错误，应追溯根源并消除之。若错误仅零星出现或由畸形HTML导致，通常可以忽略，因为它们也可能源于服务器软件。

采用前述的下载与保存文件机制，提取过程可随时重启，也可单独应用于特定问题文件。这通常是一大优势，有助于快速获得干净的提取数据集。

生成URL的难度常与内容提取相当，且二者密切相关。许多情况下，为下载分层内容等数据，此过程需重复多次。

下载数据时，务必为每个URL确定文件名并保存至文件系统。你重启流程的次数将超出预期。无需反复下载所有内容极具价值，尤其在开发过程中。

若已下载并提取数据，你可能希望将其持久化以备后用。简便方法是保存为独立JSON文件。若文件众多，采用目录结构或许是不错的选择。但随着页面数量增加，即便此法也可能扩展性不足，此时使用数据库或其他列式数据存储更为适宜。

## 基于密度的文本提取

从HTML中提取结构化数据并不复杂，但过程繁琐。若需从整个网站提取数据，此努力非常值得，因为你只需为有限数量的页面类型实现提取逻辑。

然而，你可能需要从众多不同网站提取文本。为每个网站实现提取逻辑扩展性不佳。某些元数据（如标题、描述等）易于获取，但文本本身却不易定位。

观察信息密度，存在一些启发式方法可实现文本提取。其背后的算法衡量*信息密度*，从而自动消除页眉、导航、页脚等重复信息。实现虽不简单，但幸运的是已有名为`python-readability`的库可用。该名称源于现已停止维护的浏览器插件Readability，其设计初衷正是移除网页杂乱内容，使其易于阅读——这正是此处所需。为开始使用，我们必须先安装python-readability（`pip install readability-lxml`）。

## 使用Readability提取路透社内容

让我们看看在路透社示例中如何运作。我们保留已下载的HTML，当然你也可以使用文件或URL：

```python
from readability import Document

doc = Document(html)
doc.title()
```

输出：

'Banned in Boston: Without vaping, medical marijuana patients must adapt - Reuters'

如你所见，这很简单。标题可通过相应元素提取。此外，该库还能执行一些额外操作，如查找页面标题或摘要：

```python
doc.short_title()
```

输出：

'Banned in Boston: Without vaping, medical marijuana patients must adapt'

这已相当不错。让我们检查其对实际内容的处理效果：

```python
doc.summary()
```

输出：

```html
<html><body><div><div class="StandardArticleBody_body"><p>BOSTON (Reuters) - In the first few days of [...] </p>

<div class="Attribution_container"><div class="Attribution_attribution">
<p class="Attribution_content">Reporting Jacqueline Tempera in Brookline and Boston, Massachusetts, and Jonathan Allen in New York; Editing by Frank McGurty and Bill Berkrot</p></div></div></div></div></body></html>
```

数据仍保留部分HTML结构，保留这些结构可能有用，因为段落信息包含其中。当然，正文部分可再次使用Beautiful Soup提取：

```python
density_soup = BeautifulSoup(doc.summary(), 'html.parser')
density_soup.body.text
```

输出：

```
'BOSTON (Reuters) - In the first few days of the four-month ban on all vaping products in Massachusetts, Laura Lee Medeiros, a medical marijuana patient, began to worry.\xa0 FILE PHOTO: An employee puts down an eighth of an ounce marijuana after letting a customer smell it outside the Magnolia cannabis lounge in Oakland, California, U.S. [...]

Reporting Jacqueline Tempera in Brookline and Boston, Massachusetts, and Jonathan Allen in New York; Editing by Frank McGurty and Bill Berkrot'
```

此例中结果极佳。多数情况下，python-readability表现良好，无需实现过多特殊情况。然而，使用此库的代价是不确定性：它是否总能按预期方式工作？且无法提取时间戳、作者等结构化数据（尽管可能存在其他启发式方法）？

## 总结：基于密度的文本提取

基于密度的文本提取在结合启发式方法与HTML页面信息分布统计信息时功能强大。需谨记，与实现特定提取器相比，其结果几乎总是稍逊一筹。但若需从众多不同页面类型或完全无固定布局的存档中提取内容，此方法或许非常值得采用。

与结构化方法相比，后续执行详细质量保证更为关键，因为启发式方法与统计分析有时可能产生偏差。

## 一体化方法

*Scrapy* 是另一个 Python 包，它提供了一体化的网络爬取和内容提取方法。其方法与前面章节描述的方法类似，尽管 Scrapy 更适合下载*整个*网站，而不仅仅是部分内容。

Scrapy 面向对象的整体方法确实不错，代码可读性也强。然而，事实证明，在不重新下载整个网站的情况下，重新启动爬取和提取过程相当困难。

与前面描述的方法相比，下载也必须在 Python 中进行。对于页面数量巨大的网站，无法使用 HTTP 保持连接，gzip 编码也难以实现。通过使用 wget 等工具将下载过程外部化，这两种功能都可以轻松地集成到模块化方法中。

## 蓝图：使用 Scrapy 爬取路透社档案

让我们看看使用 Scrapy 下载档案和文章会是什么样子。请先安装 Scrapy（可以通过 `conda install scrapy` 或 `pip install scrapy`）。

```python
import scrapy
import logging

class ReutersArchiveSpider(scrapy.Spider):
    name = 'reuters-archive'

    custom_settings = {
        'LOG_LEVEL': logging.WARNING,
        'FEED_FORMAT': 'json',
        'FEED_URI': 'reuters-archive.json'
    }

    start_urls = [
        'https://www.reuters.com/news/archive/',
    ]

    def parse(self, response):
        for article in response.css("article.story div.story-content a"):
            yield response.follow(article.css("a::attr(href)").extract_first(),
                                 self.parse_article)
        next_page_url = response.css('a.control-nav-next::attr(href)').extract_first()
        if (next_page_url is not None) & ('page=2' not in next_page_url):
            yield response.follow(next_page_url, self.parse)

    def parse_article(self, response):
        yield {
            'title': response.css('h1::text').extract_first().strip(),
            'section': response.css('div.ArticleHeader_channel a::text').extract_first().strip(),
            'text': "\n".join(response.css('div.StandardArticleBody_body p::text').extract())
        }
```

Scrapy 以面向对象的方式工作。对于每个所谓的爬虫，都需要实现一个从 `scrapy.Spider` 派生的类。Scrapy 添加了大量的调试输出，在前面的示例中通过 `logging.WARNING` 减少了输出。基类会自动使用 `start_urls` 调用 `parse` 函数。此函数提取文章的链接，并使用 `yield` 调用 `parse_article` 函数作为参数。此函数又从文章中提取一些属性，并以字典形式 yield 出来。最后，会爬取下一页的链接，但我们在获取第二页之前就停止了。

`yield` 在 Scrapy 中具有双重功能。如果 yield 一个字典，它会被添加到结果中。如果 yield 一个 Request 对象，则会获取该对象并进行解析。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_106_0.png)

## Scrapy 与 Jupyter

Scrapy 针对命令行使用进行了优化，但也可以在 Jupyter notebook 中调用。由于 Scrapy 使用（古老的）Twisted 环境，爬取无法重新启动，因此如果你在 notebook 中尝试，只有一次机会（否则你必须重新启动 notebook）：

```python
### this can be run only once from a Jupyter notebook
### due to Twisted
from scrapy.crawler import CrawlerProcess
process = CrawlerProcess()

process.crawl(ReutersArchiveSpider)
process.start()
```

有几点值得提及：

- 一体化方法看起来优雅而简洁。
- 由于大部分编码工作都花在提取文章中的数据上，这段代码需要频繁更改。为此，必须重新启动爬取（如果你在 Jupyter 中运行脚本，还需要重新启动 Jupyter notebook 服务器），这大大增加了周转时间。
- 可以直接生成 JSON 文件，这很好。但要小心，JSON 文件是追加写入的，如果你在开始爬取过程之前不删除该文件，可能会导致 JSON 无效。这可以通过使用所谓的 jl 格式（JSON lines）来解决，但这只是一个变通方法。
- Scrapy 有一些不错的思路。在我们的日常工作中，我们不使用它，主要是因为调试困难。如果需要持久化 HTML 文件（我们强烈建议这样做），它会失去很多优势。面向对象的方法很有用，可以在 Scrapy 之外不费太多力气实现。

由于 Scrapy 也使用 CSS 选择器来提取 HTML 内容，其基本技术与其他方法相同。然而，在下载方法上存在显著差异。使用 Twisted 作为后端会产生一些开销，并强制采用特殊的编程模型。

请仔细考虑一体化方法是否适合你的项目需求。对于某些网站，可能已经有现成的 Scrapy 爬虫可供重用。

## 爬取可能遇到的问题

在爬取内容之前，始终值得考虑可能的版权和数据保护问题。

越来越多的 Web 应用程序使用 React 等框架构建。它们只有一个页面，数据通过 API 传输。这通常导致网站在没有 JavaScript 的情况下无法工作。有时会为搜索引擎构建专门的 URL，这些 URL 对爬取也很有用。通常，这些可以在 `sitemap.xml` 中找到。你可以尝试在浏览器中禁用 JavaScript，然后看看网站是否仍然有效。

如果需要 JavaScript，你可以通过使用浏览器的 Web 检查器并在应用程序上点击，在“网络”选项卡中找到请求。有时，JSON 用于传输数据，这通常比 HTML 更容易提取。然而，仍然需要生成各个 JSON URL，并且可能有额外的参数来防止跨站请求伪造（CSRF）。

请求可能变得相当复杂，例如在 Facebook 时间线、Instagram 或 Twitter 上。显然，这些网站试图保留其内容并避免被爬取。

对于复杂的情况，使用 Selenium（一个最初为 Web 应用程序自动化测试而设计的框架）或无头浏览器来“远程控制”浏览器可能会很有用。

像 Google 这样的网站会尝试检测自动下载尝试并开始发送验证码。其他网站也可能发生这种情况。大多数情况下，这与特定的 IP 地址绑定。然后必须使用普通浏览器“解锁”该网站，并且自动请求之间应发送更大的间隔。

另一种避免内容提取的方法是混淆 HTML 代码，其中 CSS 类具有完全随机的名称。如果名称不改变，最初找到正确的选择器需要更多工作，但之后应该可以自动工作。如果名称每天（例如）改变，内容提取将变得极其困难。

## 结语与建议

网络爬取是一种强大且可扩展的内容获取技术。必要的 Python 基础设施以卓越的方式支持爬取项目。requests 库和 Beautiful Soup 的组合使用起来很舒适，对于中等规模的爬取任务效果良好。

正如我们在本章中所看到的，我们可以系统地将大型爬取项目分解为 URL 生成和下载阶段。如果文档数量真的很大，外部工具如 wget 可能比 requests 更合适。一旦所有内容都下载完毕，就可以使用 Beautiful Soup 来提取内容。

如果你想最小化等待时间，所有阶段都可以并行运行。

无论如何，你应该意识到法律方面的问题，并通过遵守 `robots.txt` 中的规则来做一个“有道德的爬取者”。

## 第四章
为统计和机器学习准备文本数据

从技术上讲，任何文本文档都只是一系列字符。为了基于内容构建模型，我们需要将文本转换为单词序列，或者更一般地，称为 *token* 的有意义的字符序列。但这还不够。想想单词序列 *New York*，它应该被视为一个单一的命名实体。正确识别这样的单词序列作为复合结构需要复杂的语言处理。

数据准备或数据预处理通常不仅涉及将数据转换为可以作为分析基础的形式，还包括去除干扰噪声。什么是噪声，什么不是，总是取决于你将要进行的分析。处理文本时，噪声以不同的形式出现。原始数据可能包含 HTML 标签或特殊字符，在大多数情况下应该删除。但频繁出现且意义不大的词，即所谓的 *停用词*，会给机器学习和数据分析引入噪声，因为它们使检测模式变得更加困难。

## 你将学到什么以及我们将构建什么

在本章中，我们将开发一个文本预处理管道的蓝图。该管道将原始文本作为输入，对其进行清理、转换，并提取文本内容的基本特征。我们从用于数据清理和分词的正则表达式开始，然后重点介绍使用 *spaCy* 进行语言处理。*spaCy* 是一个强大的 NLP 库，具有现代化的 API 和最先进的模型。对于某些操作，我们将利用 *textacy*，这是一个提供一些不错的附加功能的库，特别适用于数据预处理。我们还将指出 NLTK 和其他库，只要它们看起来有帮助。

学习完本章后，你将了解数据准备的必需步骤和可选步骤。你将知道如何使用正则表达式进行数据清洗，以及如何使用 spaCy 进行特征提取。借助提供的蓝图，你将能够为自己的项目快速搭建数据准备流程。

## 数据预处理流程

数据预处理通常涉及一系列步骤。这个序列常被称为*流程*，因为你将原始数据输入流程，然后从中获得转换和预处理后的数据。在**第 1 章**中，我们已经构建了一个简单的数据处理流程，包括分词和停用词移除。本章中，我们将使用*流程*一词作为一系列处理步骤的通用术语。**图 4-1** 概览了我们将在本章为预处理流程构建的蓝图。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_111_0.png)

我们流程中的第一个主要操作块是*数据清洗*。我们首先识别并移除文本中的噪声，如 HTML 标签和不可打印字符。在*字符规范化*过程中，特殊字符（如重音符号和连字符）被转换为标准表示形式。最后，如果标识符（如 URL 或电子邮件地址）与分析无关或存在隐私问题，我们可以将其屏蔽或移除。现在文本已足够干净，可以开始语言处理。

在这里，*分词*将文档分割成单独的标记列表，如单词和标点符号。*词性标注*是确定词类的过程，判断它是名词、动词、冠词等。*词形还原*将屈折变化的词映射到其未屈折的词根，即词元（例如，“are” → “be”）。*命名实体识别*的目标是识别文本中对人物、组织、地点等的引用。

最终，我们希望创建一个包含已准备好数据的数据库，以便进行分析和机器学习。因此，所需的准备步骤因项目而异。你需要决定将以下哪些蓝图包含在特定问题的流程中。

## 数据集介绍：Reddit 自发帖子

处理用户生成内容时，文本数据的准备尤其具有挑战性。与来自专业报告、新闻和博客的精心编辑的文本相比，社交媒体中的用户贡献通常很短，并且包含大量缩写、标签、表情符号和拼写错误。因此，我们将使用托管在 Kaggle 上的 Reddit 自发帖子数据集。完整数据集包含约 100 万条用户帖子，包括标题和内容，分布在 1,013 个不同的子版块中，每个子版块有 1,000 条记录。我们将使用仅包含 20,000 条帖子的 autos 类别子集。本章准备的数据集是第 10 章中词嵌入分析的基础。

## 将数据加载到 Pandas

原始数据集由两个独立的 CSV 文件组成，一个包含帖子，另一个包含子版块的一些元数据，包括类别信息。两个文件都通过 `pd.read_csv()` 加载到 Pandas DataFrame 中，然后合并为一个 DataFrame。

```python
import pandas as pd

posts_file = "rspct.tsv.gz"
posts_df = pd.read_csv(posts_file, sep='\t')

subred_file = "subreddit_info.csv.gz"
subred_df = pd.read_csv(subred_file).set_index(['subreddit'])

df = posts_df.join(subred_df, on='subreddit')
```

![](img/2a74631bb6f3184c0f288fb668d3a3ca_112_0.png)

## 蓝图：标准化属性名称

在开始处理数据之前，我们将把特定于数据集的列名更改为更通用的名称。我们建议始终将主 DataFrame 命名为 `df`，并将包含要分析文本的列命名为 `text`。这种常见变量和属性的命名约定使得在不同项目中重用蓝图代码更容易。

让我们看一下此数据集的列列表：

```python
print(df.columns)
```

输出：

```
Index(['id', 'subreddit', 'title', 'selftext', 'category_1', 'category_2',
       'category_3', 'in_data', 'reason_for_exclusion'],
      dtype='object')
```

对于列重命名和选择，我们定义了一个字典 `column_mapping`，其中每个条目定义了从当前列名到新名称的映射。映射到 `None` 的列和未提及的列将被删除。字典是此类转换的完美文档，并且易于重用。然后使用此字典选择并重命名我们要保留的列。

```python
column_mapping = {
    'id': 'id',
    'subreddit': 'subreddit',
    'title': 'title',
    'selftext': 'text',
    'category_1': 'category',
    'category_2': 'subcategory',
    'category_3': None, # no data
    'in_data': None, # not needed
    'reason_for_exclusion': None # not needed
}

### define remaining columns
columns = [c for c in column_mapping.keys() if column_mapping[c] != None]

### select and rename those columns
df = df[columns].rename(columns=column_mapping)
```

如前所述，我们将数据限制为 autos 类别：

```python
df = df[df['category'] == 'autos']
```

让我们简要查看一条样本记录，以对数据有一个初步印象：

```python
df.sample(1).T
```

| | 14356 |
|---|---|
| **id** | 7jc2k4 |
| **subreddit** | volt |
| **title** | Dashcam for 2017 volt |
| **text** | Hello.<lb>I'm looking into getting a dashcam. <lb>Does anyone have any recommendations?<lb><lb>I'm generally looking for a rechargeable one so that I don't have to route wires down to the cigarette lighter. <lb>Unless there are instructions on how to wire it properly without wires showing.<lb><lb><lb>Thanks! |
| **category** | autos |
| **subcategory** | chevrolet |

## 保存和加载 DataFrame

在每个数据准备步骤之后，将相应的 DataFrame 写入磁盘作为检查点是有帮助的。Pandas 直接支持多种序列化选项。基于文本的格式（如 CSV 或 JSON）可以轻松导入到大多数其他工具中。但是，数据类型信息会丢失（CSV）或仅被基本保存（JSON）。Python 的标准序列化格式 pickle 被 Pandas 支持，因此是一个可行的选择。它速度快并保留所有信息，但只能由 Python 处理。“腌制”一个 DataFrame 很容易；你只需指定文件名：

```python
df.to_pickle("reddit_dataframe.pkl")
```

然而，我们更喜欢将 DataFrame 存储在 SQL 数据库中，因为它们提供了 SQL 的所有优势，包括过滤、连接以及从许多工具轻松访问。但与 pickle 相比，仅支持 SQL 数据类型。例如，包含对象或列表的列无法简单地以这种方式保存，需要手动序列化。

在我们的示例中，我们将使用 SQLite 来持久化 DataFrame。SQLite 与 Python 集成良好。此外，它只是一个库，不需要服务器，因此文件是自包含的，可以轻松在不同团队成员之间交换。为了更强大的功能和安全性，我们建议使用基于服务器的 SQL 数据库。

我们使用 `pd.to_sql()` 将 DataFrame 保存为 SQLite 数据库中的 `posts` 表。DataFrame 索引不会被存储，任何现有数据都将被覆盖：

```python
import sqlite3

db_name = "reddit-selfposts.db"
con = sqlite3.connect(db_name)
df.to_sql("posts", con, index=False, if_exists="replace")
con.close()
```

可以使用 `pd.read_sql()` 轻松恢复 DataFrame：

```python
con = sqlite3.connect(db_name)
df = pd.read_sql("select * from posts", con)
con.close()
```

## 清洗文本数据

处理用户请求或评论（与精心编辑的文章相对）时，你通常需要处理许多质量问题：

- *特殊格式和程序代码*
文本可能仍包含特殊字符、HTML 实体、Markdown 标签等。这些伪影应提前清理，因为它们会使分词复杂化并引入噪声。

- *问候语、签名、地址等*
个人通信通常包含无意义的礼貌用语和按姓名问候，这些通常与分析无关。

- *回复*
如果你的文本包含重复问题文本的答案，你需要删除重复的问题。保留它们会扭曲任何模型和统计。

在本节中，我们将演示如何使用正则表达式来识别和移除数据中不需要的模式。请查看以下侧边栏，了解有关 Python 中正则表达式的更多详细信息。

> ### 正则表达式

正则表达式是文本数据准备的基本工具。它们不仅可用于分词和数据清洗，还可用于识别和处理电子邮件地址、问候语、程序代码等。

Python 有用于正则表达式的标准库 `re`，以及更新的、向后兼容的库 `regex`，它支持 POSIX 字符类和更多灵活性。

关于可用元字符（如 `^`）以及字符类（如 `\w`）的良好概述可在 [W3Schools](https://www.w3schools.com) 上找到。还有许多交互式网站可用于开发和测试正则表达式，例如 [https://regex101.com](https://regex101.com)（确保将模式设置为 Python）。

在许多包中，你会找到预编译的正则表达式，如下所示：

```python
RE_BRACKET = re.compile('\[\^\[\]\]*\]')
text = RE_BRACKET.sub(' ', text)
```

预编译最初是一种提高性能的机制，但现代 Python 会自动缓存正则表达式的编译版本。然而，对于频繁访问的表达式，它仍然提供一些好处并提高可读性。

请看以下来自Reddit数据集的文本示例：

```
text = """
After viewing the [PINKIEPOOL Trailer](https://www.youtube.com/watch?v=ieHRoHUg)
it got me thinking about the best match ups.
<lb>Here's my take:<lb><lb>[][(/sp)][][ppseesyou) Deadpool<lb>[][(/sp)][][ajsly)
Captain America<lb>"""
```

如果对这段文本进行一些清理和润色，结果肯定会有所改善。有些标签只是网络抓取产生的伪影，因此我们会将其移除。同时，由于我们对URL和其他链接不感兴趣，也会一并丢弃。

## 蓝图：使用正则表达式识别噪声

在大型数据集中识别质量问题可能颇具挑战。当然，你可以也应该查看数据样本。但很可能你无法发现所有问题。更好的方法是定义指示潜在问题的粗略模式，然后通过程序检查整个数据集。

以下函数可以帮助你识别文本数据中的噪声。这里的*噪声*指的是所有非纯文本的内容，它们可能会干扰后续分析。该函数使用正则表达式搜索一系列可疑字符，并返回它们在所有字符中的占比作为不纯度分数。非常短的文本（少于`min_len`个字符）会被忽略，因为单个特殊字符就会导致显著的不纯度并扭曲结果。

```
import re

RE_SUSPICIOUS = re.compile(r'[&#<>{}\[\]\]')

def impurity(text, min_len=10):
    """returns the share of suspicious characters in a text"""
    if text == None or len(text) < min_len:
        return 0
    else:
        return len(RE_SUSPICIOUS.findall(text))/len(text)

print(impurity(text))
```

输出：

0.09009009009009009

在格式良好的文本中，你几乎不会发现这些字符，因此分数通常应该非常小。对于前面的示例文本，根据我们的定义，大约9%的字符是“可疑”的。当然，对于包含标签或类似特殊字符标记的语料库，搜索模式可能需要调整。然而，它不需要完美；只需足够好以指示潜在的质量问题即可。

对于Reddit数据，我们可以通过以下两条语句获取最“不纯”的记录。注意，我们使用Pandas的`apply()`而不是类似的`map()`，因为它允许我们将额外的参数（如`min_len`）传递给应用的函数。¹

```
### add new column to data frame
df['impurity'] = df['text'].apply(impurity, min_len=10)

### get the top 3 records
df[['text', 'impurity']].sort_values(by='impurity', ascending=False).head(3)
```

| | text | impurity |
|---|---|---|
| 19682 | Looking at buying a 335i with 39k miles and 11 months left on the CPO warranty. I asked the deal... | 0.21 |
| 12357 | I'm looking to lease an a4 premium plus automatic with the nav package.<lb><lb>Vehicle Price:<ta... | 0.17 |
| 2730 | Breakdown below:<lb><lb>Elantra GT<lb><lb>2.0L 4-cylinder<lb><lb>6-speed Manual Transmission<lb>... | 0.14 |

显然，其中包含了许多像`<lb>`（换行）和`<tab>`这样的标签。让我们结合第1章的词数统计蓝图和一个简单的正则表达式分词器来检查是否还有其他标签：

```
from blueprints.exploration import count_words
count_words(df, column='text', preprocess=lambda t: re.findall(r'<[\w/]*>', t))
```

| freq | token |
|---|---|
| 100729 | <lb> |
| 642 | <tab> |

现在我们知道，尽管这两个标签很常见，但它们是唯一的。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_117_0.png)

## 蓝图：使用正则表达式移除噪声

我们的数据清理方法包括定义一组正则表达式，识别问题模式并制定相应的替换规则。² 蓝图函数首先将所有HTML转义字符（例如`&amp;`）转换为其纯文本表示，然后将某些模式替换为空格。最后，修剪连续的空白字符：

```
import html

def clean(text):
    # convert html escapes like &amp; to characters.
    text = html.unescape(text)
    # tags like <tab>
    text = re.sub(r'<[^>]*>', ' ', text)
    # markdown URLs like [Some text](https://....)
    text = re.sub(r'\[([^\[\]]*)\]\([^\(\)]*\)', r'\1', text)
    # text or code in brackets like [0]
    text = re.sub(r'\[[^\[\]]*\]', ' ', text)
    # standalone sequences of specials, matches &# but not #cool
    text = re.sub(r'(?:^|\s)[&#<>{}\[\]|\:-]{1,}(?:\s|$)', ' ', text)
    # standalone sequences of hyphens like --- or ==
    text = re.sub(r'(?:^|\s)[\-=+]{2,}(?:\s|$)', ' ', text)
    # sequences of white spaces
    text = re.sub(r'\s+', ' ', text)
    return text.strip()
```

![](img/2a74631bb6f3184c0f288fb668d3a3ca_118_0.png)

请注意：如果你的正则表达式定义不够精确，你可能会在不知不觉中意外删除有价值的信息！重复符`+`和`*`尤其危险，因为它们匹配无界长度的字符序列，可能会移除大段文本。

让我们将`clean`函数应用于前面的示例文本并检查结果：

```
clean_text = clean(text)
print(clean_text)
print("Impurity:", impurity(clean_text))
```

输出：

After viewing the PINKIEPOOL Trailer it got me thinking about the best match ups. Here's my take: Deadpool Captain America
Impurity: 0.0

看起来效果很好。一旦你处理了最初的模式，你应该再次检查清理后文本的不纯度，并在必要时添加进一步的清理步骤：

```
df['clean_text'] = df['text'].map(clean)
df['impurity'] = df['clean_text'].apply(impurity, min_len=20)

df[['clean_text', 'impurity']].sort_values(by='impurity', ascending=False) \
    .head(3)
```

| clean_text | impurity |
|---|---|
| **14058** Mustang 2018, 2019, or 2020? Must Haves!! 1. Have a Credit score of 780\+ for the best low interest rates! 2. Join a Credit Union to finance the vehicle! 3. Or Find a Lender to finance the vehicle... | 0.03 |
| **18934** At the dealership, they offered an option for foot-well illumination, but I cannot find any reference to this online. Has anyone gotten it? How does it look? Anyone have pictures. Not sure if this... | 0.03 |
| **16505** I am looking at four Caymans, all are in a similar price range. The major differences are the miles, the years, and one isn't a S. https://www.cargurus.com/Cars/inventorylisting/viewDetailsFilterV... | 0.02 |

即使根据我们的正则表达式，最“脏”的记录现在看起来也相当干净了。但是，除了我们搜索的那些粗略模式之外，还有更细微的字符变体也可能导致问题。

## 蓝图：使用textacy进行字符规范化

请看以下句子，它包含了与字母变体和引号字符相关的典型问题：

```
text = "The café “Saint-Raphaël” is loca-\nted on Côte d’Azur."
```

带重音的字符可能是个问题，因为人们使用它们并不一致。例如，标记`Saïnt-Raphaël`和`Saint-Raphael`不会被识别为相同。此外，文本中经常包含由于自动换行而被连字符分隔的单词。文本中使用的花哨Unicode连字符和撇号（如文本中所示）可能会给分词带来问题。对于所有这些问题，规范化文本并将重音和花哨字符替换为ASCII等效字符是有意义的。

我们将为此目的使用*textacy*。textacy是一个为与spaCy配合使用而构建的NLP库。它将语言学部分交给spaCy，专注于预处理和后处理。因此，它的预处理模块包含了一系列很好的函数，用于规范化字符和处理常见模式，如URL、电子邮件地址、电话号码等，我们接下来将使用这些函数。表4-1展示了textacy预处理函数的一部分。所有这些函数都适用于纯文本，完全独立于spaCy。

表4-1. textacy预处理函数子集

| 函数 | 描述 |
|---|---|
| normalize_hyphenated_words | 重新组合被换行符分隔的单词 |
| normalize_quotation_marks | 将所有类型的花哨引号替换为ASCII等效字符 |
| normalize_unicode | 统一Unicode中带重音字符的不同编码 |
| remove_accents | 将带重音的字符替换为ASCII（如果可能），或直接删除 |
| replace_urls | 类似地处理URL，如https://xyz.com |

¹ Pandas的`map`和`apply`操作在第10页的“蓝图：构建简单的文本预处理管道”中进行了解释。
² 专门用于HTML数据清理的库（如Beautiful Soup）在第3章中进行了介绍。

| 函数 | 描述 |
| --- | --- |
| replace_emails | 将电子邮件替换为 _EMAIL_ |
| replace_hashtags | 类似地处理标签，如 #sunshine |
| replace_numbers | 类似地处理数字，如 1235 |
| replace_phone_numbers | 类似地处理电话号码，如 +1 800 456-6553 |
| replace_user_handles | 类似地处理用户句柄，如 @pete |
| replace_emojis | 将表情符号等替换为 _EMOJI_ |

此处展示的蓝图函数借助 textacy 标准化了花式连字符和引号，并移除了重音符号：

```
import textacy.preprocessing as tprep

def normalize(text):
    text = tprep.normalize_hyphenated_words(text)
    text = tprep.normalize_quotation_marks(text)
    text = tprep.normalize_unicode(text)
    text = tprep.remove_accents(text)
    return text
```

将其应用于前面的示例句子，我们得到以下结果：

```
print(normalize(text))
```

输出：

```
The cafe "Saint-Raphael" is located on Cote d'Azur.
```

![](img/2a74631bb6f3184c0f288fb668d3a3ca_120_0.png)

由于 Unicode 标准化涉及多个方面，你可以查看其他库。例如，*unidecode* 在这方面做得非常出色。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_120_1.png)

## 蓝图：使用 textacy 进行基于模式的数据脱敏

文本，尤其是用户撰写的内容，通常不仅包含普通单词，还包含多种标识符，例如 URL、电子邮件地址或电话号码。有时我们特别关注这些项目，例如分析最常提及的 URL。但在许多情况下，移除或屏蔽这些信息可能更好，要么是因为它们不相关，要么是出于隐私原因。

textacy 提供了一些方便的替换函数用于数据脱敏（见表 4-1）。大多数函数基于正则表达式，这些表达式可以通过开源代码轻松获取。因此，每当你需要处理这些项目时，textacy 都有一个正则表达式可供直接使用或根据需要调整。让我们通过一个简单的调用来说明这一点，以查找语料库中最常用的 URL：

```
from textacy.preprocessing.resources import RE_URL

count_words(df, column='clean_text', preprocess=RE_URL.findall).head(3)
```

| 词元 | 频率 |
|---|---|
| www.getlowered.com | 3 |
| http://www.ecolamautomotive.com/#l2/kv7fq | 2 |
| https://www.reddit.com/r/Jeep/comments/4ux232/just_ordered_an_android_head_unit_joying_jeep/ | 2 |

对于我们要用此数据集执行的分析（在第 10 章），我们对这些 URL 不感兴趣。它们反而代表了一种干扰性伪影。因此，我们将使用 replace_urls 替换文本中的所有 URL，这实际上只是调用了 RE_URL.sub。所有 textacy 替换函数的默认替换是用下划线括起来的通用标签，如 _URL_。你可以通过指定 replace_with 参数来选择自己的替换内容。通常，不完全移除这些项目是有意义的，因为它保持了句子结构的完整性。以下调用说明了其功能：

```
from textacy.preprocessing.replace import replace_urls

text = "Check out https://spacy.io/usage/spacy-101"

### 使用默认替换 _URL_
print(replace_urls(text))
```

输出：

Check out _URL_

为了完成数据清理，我们将规范化和数据脱敏函数应用于我们的数据：

```
df['clean_text'] = df['clean_text'].map(replace_urls)
df['clean_text'] = df['clean_text'].map(normalize)
```

数据清理就像打扫房子。你总会发现一些脏角落，而且你永远无法让房子完全干净。所以当它足够干净时，你就停止清理。这就是我们目前对数据的假设。在后续过程中，如果分析结果受到残留噪声的影响，我们可能需要回到数据清理。

我们最后重命名文本列，使 clean_text 变为 text，删除 impurity 列，并将新版本的 DataFrame 存储到数据库中。

```
df.rename(columns={'text': 'raw_text', 'clean_text': 'text'}, inplace=True)
df.drop(columns=['impurity'], inplace=True)

con = sqlite3.connect(db_name)
df.to_sql("posts_cleaned", con, index=False, if_exists="replace")
con.close()
```

## 分词

我们已经在第 1 章介绍了一个正则表达式分词器，它使用了一个简单的规则。然而，在实践中，如果我们想正确处理所有内容，分词可能相当复杂。考虑以下文本片段作为示例：

```
text = """
2019-08-10 23:32: @pete/@louis - I don't have a well-designed
solution for today's problem. The code of module AC68 should be -1.
Have to think a bit... #goodnight ;-) 😊😊"""
```

显然，定义单词和句子边界的规则并不那么简单。那么，一个词元到底是什么？不幸的是，没有明确的定义。我们可以说，词元是一个对分析在语义上有用的语言单位。这个定义意味着分词在某种程度上是依赖于应用的。例如，在许多情况下，我们可以简单地丢弃标点符号，但如果我们想保留像 :-) 这样的表情符号用于情感分析，则不行。对于包含数字或标签的词元也是如此。尽管大多数分词器，包括 NLTK 和 spaCy 中使用的分词器，都基于正则表达式，但它们应用了相当复杂且有时是特定于语言的规则。

在简要介绍 NLTK 的分词器之前，我们将首先开发我们自己的基于正则表达式的分词蓝图。spaCy 中的分词将在本章下一节作为 spaCy 集成流程的一部分进行介绍。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_122_0.png)

### 蓝图：使用正则表达式进行分词

用于分词的有用函数是 re.split() 和 re.findall()。第一个函数在匹配的表达式处拆分字符串，而后者提取所有匹配特定模式的字符序列。例如，在第 1 章中，我们使用了正则表达式库，其 POSIX 模式为 [\w-]*\p{L}[\w-]*，用于查找至少包含一个字母的字母数字字符序列。scikit-learn 的 CountVectorizer 使用模式 \w\w+ 作为其默认分词。它匹配所有由两个或更多字母数字字符组成的序列。应用于我们的示例句子，这会产生以下结果：³

```
tokens = re.findall(r'\w\w+', text)
print(*tokens, sep='|')
```

输出：

```
2019|08|10|23|32|pete|louis|don|have|well|designed|solution|for|today
problem|The|code|of|module|AC68|should|be|Have|to|think|bit|goodnight
```

不幸的是，所有特殊字符和表情符号都丢失了。为了改进结果，我们为表情符号添加了一些额外的表达式，并创建了一个可重用的正则表达式 RE_TOKEN。VERBOSE 选项允许对复杂表达式进行可读的格式化。以下 tokenize 函数和示例说明了其用法：

```
RE_TOKEN = re.compile(r"""
    ( [#]?[@\w'\.\-\:]*\w     # 单词、标签和电子邮件地址
    | [:;<]\-?[(\)]{3}        # 基本文本表情符号的粗略模式
    | [\U0001F100-\U0001FFFF]  # Unicode 表情符号的粗略代码范围
    )
    """, re.VERBOSE)

def tokenize(text):
    return RE_TOKEN.findall(text)

tokens = tokenize(text)
print(*tokens, sep='|')
```

输出：

```
2019-08-10|23:32|@pete|@louis|I|don't|have|a|well-designed|solution
for|today's|problem|The|code|of|module|AC68|should|be|-1|Have|to|think
a|bit|#goodnight|;-)|☺|☹
```

这个表达式应该在大多数用户生成的内容上产生相当好的结果。它可以用于快速分词文本以进行数据探索，如第 1 章所述。它也是 scikit-learn 向量化器默认分词的一个很好的替代方案，这将在下一章介绍。

### 使用 NLTK 进行分词

让我们简要了解一下 NLTK 的分词器，因为 NLTK 经常用于分词。标准的 NLTK 分词器可以通过快捷方式 word_tokenize 调用。它在我们的示例文本上产生以下结果：

> ³ 星号运算符 (*) 将列表解包为 print 的单独参数。

import nltk

tokens = nltk.tokenize.word_tokenize(text)
print(*tokens, sep='|')

Out:

```
2019-08-10|23:32|:|@|pete/|@|louis|-|I|do|n't|have|a|well-designed
solution|for|today|'s|problem|.|The|code|of|module|AC68|should|be|-1|.
Have|to|think|a|bit|...|#|goodnight|;|-|)||||😊
```

该函数内部结合使用了 `TreebankWordTokenizer` 和 `PunktSentenceTokenizer`。它对标准文本效果良好，但在处理标签或文本表情符号时存在缺陷。NLTK 还提供了 `RegexpTokenizer`，它本质上是 `re.findall()` 的一个封装，并增加了一些便捷功能。除此之外，NLTK 中还有其他基于正则表达式的分词器，例如 `TweetTokenizer` 或多语言的 `ToktokTokenizer`，你可以在本章的 GitHub 笔记本中查看它们。

## 分词建议

如果你的目标是针对特定领域的分词模式实现高精度，你可能需要使用自定义的正则表达式。幸运的是，你可以在开源库中找到许多常见模式的正则表达式，并根据你的需求进行调整。⁴

通常，你应该意识到应用程序中以下有问题的情况，并定义如何处理它们：⁵

-   包含句点的词元，例如 Dr.、Mrs.、U.、xyz.com
-   连字符，如 rule-based 中的
-   附着词（连接词缩写），如 couldn't、we've 或 je t'aime
-   数字表达式，例如电话号码 ((123) 456-7890) 或日期 (August 7th, 2019)
-   表情符号、标签、电子邮件地址或 URL

常见库中的分词器在这些词元的处理上尤其不同。

4 例如，查看 NLTK 的推文分词器以获取文本表情符号和 URL 的正则表达式，或参阅 textacy 的 compile regexes。
5 一个很好的概述是 Craig Trim 的《分词的艺术》。

## 使用 spaCy 进行语言处理

spaCy 是一个强大的语言数据处理库。它提供了一个集成的处理组件管道，默认包括一个分词器、一个词性标注器、一个依存句法分析器和一个命名实体识别器（见图 4-2）。分词基于复杂的语言相关规则和正则表达式，而所有后续步骤都使用预训练的神经网络模型。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_125_0.png)

图 4-2. spaCy 的 NLP 管道。

spaCy 的理念是在整个过程中保留原始文本。它不是转换文本，而是添加信息层。表示处理后文本的主要对象是一个 `Doc` 对象，它本身包含一个 `Token` 对象列表。任何词元的范围选择都会创建一个 `Span`。这些对象类型中的每一个都有逐步确定的属性。

在本节中，我们将解释如何使用 spaCy 处理文档，如何使用词元及其属性，如何使用词性标签，以及如何提取命名实体。我们将在第 12 章更深入地探讨 spaCy 的更高级概念，届时我们将编写自己的管道组件、创建自定义属性，并使用解析器生成的依存树进行知识提取。

> 为了开发本书中的示例，我们使用了 spaCy 2.3.2 版本。如果你使用的是 spaCy 3.0（在撰写本文时仍在开发中），你的结果可能看起来略有不同。

### 实例化管道

让我们开始使用 spaCy。第一步，我们需要通过调用 `spacy.load()` 并指定要使用的模型文件名来实例化 spaCy 的 `Language` 类的一个对象。⁶ 在本章中，我们将使用小型英语模型 `en_core_web_sm`。`Language` 对象的变量通常称为 `nlp`：

```python
import spacy
nlp = spacy.load('en_core_web_sm')
```

6 可用模型列表请参见 spaCy 网站。

这个 `Language` 对象现在包含了共享词汇表、模型和处理管道。你可以通过该对象的这个属性检查管道组件：

```python
nlp.pipeline
```

Out:

```
[('tagger', <spacy.pipeline.pipes.Tagger at 0x7fbd766f84c0>),
 ('parser', <spacy.pipeline.pipes.DependencyParser at 0x7fbd813184c0>),
 ('ner', <spacy.pipeline.pipes.EntityRecognizer at 0x7fbd81318400>)]
```

默认管道包括一个标注器、一个解析器和一个命名实体识别器（ner），所有这些都依赖于语言。分词器没有明确列出，因为这一步总是必需的。

spaCy 的分词器相当快，但所有其他步骤都基于神经网络模型，会消耗大量时间。不过，与其他库相比，spaCy 的模型是最快的之一。处理整个管道所需的时间大约是仅分词的 10-20 倍，其中每一步所占的时间大致相同。例如，如果分词 1,000 个文档需要一秒钟，那么标注、解析和 NER 可能各需要额外的五秒钟。如果你处理大型数据集，这可能会成为一个问题。因此，最好关闭你不需要的部分。

通常你只需要分词器和词性标注器。在这种情况下，你应该像这样禁用解析器和命名实体识别：

```python
nlp = spacy.load("en_core_web_sm", disable=["parser", "ner"])
```

如果你只想要分词器而不需要其他任何东西，你也可以简单地对文本调用 `nlp.make_doc`。

### 处理文本

通过调用 `nlp` 对象来执行管道。该调用返回一个 `spacy.tokens.doc.Doc` 类型的对象，这是一个用于访问词元、跨度（词元范围）及其语言注释的容器。

```python
nlp = spacy.load("en_core_web_sm")
text = "My best friend Ryan Peters likes fancy adventure games."
doc = nlp(text)
```

spaCy 是面向对象且非破坏性的。原始文本始终被保留。当你打印 `doc` 对象时，它使用 `doc.text`，即包含原始文本的属性。但 `doc` 也是词元的容器对象，你可以将其用作词元的迭代器：

```python
for token in doc:
    print(token, end="|")
```

Out:

```
My|best|friend|Ryan|Peters|likes|fancy|adventure|games|.|
```

每个词元实际上是 spaCy 的 `Token` 类的一个对象。词元以及文档都有许多用于语言处理的有趣属性。表 4-2 显示了这些属性中哪些是由每个管道组件创建的。⁷

表 4-2. spaCy 内置管道创建的属性选择

| 组件 | 创建 |
| :--- | :--- |
| 分词器 | Token.is_punct, Token.is_alpha, Token.like_email, Token.like_url |
| 词性标注器 | Token.pos_ |
| 依存句法分析器 | Token.dep_, Token.head, Doc.sents, Doc.noun_chunks |
| 命名实体识别器 | Doc.ents, Token.ent_iob_, Token.ent_type_ |

我们提供了一个小的实用函数 `display_nlp`，用于生成包含词元及其属性的表格。在内部，我们为此创建了一个 DataFrame，并使用词元在文档中的位置作为索引。在此函数中，默认跳过标点字符。表 4-3 显示了此函数对我们的示例句子的输出：

```python
def display_nlp(doc, include_punct=False):
    """Generate data frame for visualization of spaCy tokens."""
    rows = []
    for i, t in enumerate(doc):
        if not t.is_punct or include_punct:
            row = {'token': i, 'text': t.text, 'lemma_': t.lemma_,
                   'is_stop': t.is_stop, 'is_alpha': t.is_alpha,
                   'pos_': t.pos_, 'dep_': t.dep_,
                   'ent_type_': t.ent_type_, 'ent_iob_': t.ent_iob_}
            rows.append(row)

    df = pd.DataFrame(rows).set_index('token')
    df.index.name = None
    return df
```

表 4-3. 由 display_nlp 生成的 spaCy 文档处理结果

| text | lemma_ | is_stop | is_alpha | pos_ | dep_ | ent_type_ | ent_iob_ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | My | -PRON- | True | True | DET | poss | 0 |
| 1 | best | good | False | True | ADJ | amod | 0 |
| 2 | friend | friend | False | True | NOUN | nsubj | 0 |
| 3 | Ryan | Ryan | False | True | PROPN | compound | PERSON | B |

7 完整列表请参见 spaCy 的 API。

| text | lemma_ | is_stop | is_alpha | pos_ | dep_ | ent_type_ | ent_iob_ |
|---|---|---|---|---|---|---|---|
| 4 Peters | Peters | False | True | PROPN | appos | PERSON | I |
| 5 likes | like | False | True | VERB | ROOT | | 0 |
| 6 fancy | fancy | False | True | ADJ | amod | | 0 |
| 7 adventure | adventure | False | True | NOUN | compound | | 0 |
| 8 games | game | False | True | NOUN | dobj | | 0 |

对于每个词元，你会找到词元还原形式、一些描述性标志、词性标注、依存关系标注（此处未使用，但在第12章中会用到），以及可能的实体类型信息。`is_<something>` 标志是基于规则创建的，但所有的词性、依存关系和命名实体属性都基于神经网络模型。因此，这些信息总是存在一定程度的不确定性。用于训练的语料库混合了新闻文章和在线文章。如果你的数据具有相似的语言特征，模型的预测相当准确。但如果你的数据非常不同——例如，你正在处理Twitter数据或IT服务台工单——你应该意识到这些信息是不可靠的。

> spaCy 使用这样的约定：带有下划线的词元属性（如 `pos_`）返回可读的文本表示。不带下划线的 `pos` 返回 spaCy 的词性标注的数字标识符。⁸ 这些数字标识符可以作为常量导入，例如 `spacy.symbols.VERB`。请确保不要混淆它们！

## 蓝图：自定义分词

分词是处理流程的第一步，一切都依赖于正确的词元。spaCy 的分词器在大多数情况下表现良好，但它会在井号、连字符和下划线处分割，这有时并非你所期望的。因此，可能需要调整其行为。让我们看以下文本作为示例：

```
text = "@Pete: choose low-carb #food #eat-smart. _url_ ;-) 😋"
doc = nlp(text)

for token in doc:
    print(token, end="|")
```

8 有关完整属性列表，请参阅 spaCy 的 API。

输出：

@Pete|:|choose|low|-|carb|#|food|#|eat|-|smart|.|_|url|_|;->)|@|@|

spaCy 的分词器完全基于规则。首先，它在空白字符处分割文本。然后，它使用由正则表达式定义的前缀、后缀和中缀分割规则来进一步分割剩余的词元。异常规则用于处理特定语言的例外情况，例如 *can't*，它应该被分割为 *ca* 和 *n't*，词元还原形式为 *can* 和 *not*。⁹

正如你在示例中看到的，spaCy 的英语分词器包含一个用于在连字符处分割的中缀规则。此外，它还有一个前缀规则来分割像 # 或 _ 这样的字符。不过，它对于以 @ 为前缀的词元和表情符号效果很好。

一个选项是在后处理步骤中使用 `doc.retokenize` 合并词元。然而，这不会修复任何错误计算的词性标注和句法依存关系，因为这些都依赖于分词。因此，最好从一开始就更改分词规则并创建正确的词元。

最好的方法是创建你自己的分词器变体，为中缀、前缀和后缀分割设置单独的规则。¹⁰ 以下函数以“最小侵入”的方式创建一个带有单独规则的分词器对象：我们只是从 spaCy 的默认规则中删除相应的模式，但保留主要的逻辑部分：

```
from spacy.tokenizer import Tokenizer
from spacy.util import compile_prefix_regex, \
                    compile_infix_regex, compile_suffix_regex

def custom_tokenizer(nlp):

    # 使用默认模式，但排除那些被 re.search 匹配的模式
    prefixes = [pattern for pattern in nlp.Defaults.prefixes
                if pattern not in ['-', '_', '#']]
    suffixes = [pattern for pattern in nlp.Defaults.suffixes
                if pattern not in ['_']]
    infixes  = [pattern for pattern in nlp.Defaults.infixes
                if not re.search(pattern, 'xx-xx')]

    return Tokenizer(vocab            = nlp.vocab,
                     rules            = nlp.Defaults.tokenizer_exceptions,
                     prefix_search    = compile_prefix_regex(prefixes).search,
                     suffix_search    = compile_suffix_regex(suffixes).search,
                     infix_finditer   = compile_infix_regex(infixes).finditer,
                     token_match      = nlp.Defaults.token_match)

nlp = spacy.load('en_core_web_sm')
```

9 有关详细信息和说明性示例，请参阅 [spaCy 的分词使用文档](https://spacy.io/usage/linguistic-features#tokenization)。

10 有关详细信息，请参阅 [spaCy 的分词器使用文档](https://spacy.io/api/tokenizer)。

```
nlp.tokenizer = custom_tokenizer(nlp)

doc = nlp(text)
for token in doc:
    print(token, end="|")
```

输出：

@Pete|:|choose|low-carb|#food|#eat-smart|.|_url_|;-)|☺|§|

![](img/2a74631bb6f3184c0f288fb668d3a3ca_130_0.png)

请谨慎修改分词，因为其影响可能很微妙，修复一组情况可能会破坏另一组情况。例如，通过我们的修改，像 Chicago-based 这样的词元将不再被分割。此外，有几种用于连字符和破折号的 Unicode 字符，如果它们没有被规范化，可能会导致问题。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_130_1.png)

## 蓝图：处理停用词

spaCy 使用特定语言的停用词列表，在分词后直接为每个词元设置 `is_stop` 属性。因此，过滤停用词（以及类似的标点词元）很容易：

```
text = "Dear Ryan, we need to sit down and talk. Regards, Pete"
doc = nlp(text)

non_stop = [t for t in doc if not t.is_stop and not t.is_punct]
print(non_stop)
```

输出：

[Dear, Ryan, need, sit, talk, Regards, Pete]

包含超过 300 个条目的英语停用词列表可以通过导入 `spacy.lang.en.STOP_WORDS` 来访问。当创建 `nlp` 对象时，此列表被加载并存储在 `nlp.Defaults.stop_words` 下。我们可以通过设置 spaCy 词汇表中相应词的 `is_stop` 属性来修改 spaCy 的默认行为：¹¹

```
nlp = spacy.load('en_core_web_sm')
nlp.vocab['down'].is_stop = False
```

11 以这种方式修改停用词列表在 spaCy 3.0 中可能会被弃用。相反，建议创建相应语言类的修改子类。有关详细信息，请参阅本章的 GitHub 笔记本。

```
nlp.vocab['Dear'].is_stop = True
nlp.vocab['Regards'].is_stop = True
```

如果我们重新运行前面的示例，会得到以下结果：

```
[Ryan, need, sit, down, talk, Pete]
```

## 蓝图：基于词性提取词元还原形式

*词元还原* 是将一个词映射到其未屈折的词根。将 *housing*、*housed* 和 *house* 这样的词视为相同，对于统计、机器学习和信息检索有许多优势。它不仅可以提高模型的质量，还可以减少训练时间和模型大小，因为如果只保留未屈折形式，词汇表会小得多。此外，将使用的词类型限制为某些类别（如名词、动词和形容词）通常很有帮助。这些词类型称为 *词性标注*。

让我们首先仔细看看词元还原。词元或文本段的词元还原形式可以通过 `lemma_` 属性访问，如下例所示：

```
text = "My best friend Ryan Peters likes fancy adventure games."
doc = nlp(text)

print(*[t.lemma_ for t in doc], sep='|')
```

输出：

```
-PRON-|good|friend|Ryan|Peters|like|fancy|adventure|game|.
```

正确的词元还原分配需要查找词典和关于词的词性的知识。例如，名词 *meeting* 的词元还原形式是 *meeting*，而动词的词元还原形式是 *meet*。在英语中，spaCy 能够做出这种区分。然而，在大多数其他语言中，词元还原纯粹基于词典，忽略了词性依赖关系。请注意，像 *I*、*me*、*you* 和 *her* 这样的人称代词在 spaCy 中总是得到词元还原形式 -PRON-。

我们在此蓝图中将使用的另一个词元属性是词性标注。表 4-3 显示，spaCy 文档中的每个词元都有两个词性属性：`pos_` 和 `tag_`。`tag_` 是用于训练模型的标注集中的标注。对于在 OntoNotes 5 语料库上训练的 spaCy 英语模型，这是宾夕法尼亚树库标注集。对于德语模型，这将是斯图加特-图宾根标注集。`pos_` 属性包含通用词性标注集的简化标注。¹²

¹² 有关更多信息，请参阅 [通用词性标注](https://universaldependencies.org/u/pos/)。

我们建议使用此属性，因为其值在不同模型间保持稳定。表4-4展示了完整的词性标签集描述。

表4-4. 通用词性标签

| 标签 | 描述 | 示例 |
|---|---|---|
| ADJ | 形容词（描述名词） | big, green, African |
| ADP | 介词（前置词和后置词） | in, on |
| ADV | 副词（修饰动词或形容词） | very, exactly, always |
| AUX | 助动词（伴随动词） | can (do), is (doing) |
| CCONJ | 并列连词 | and, or, but |
| DET | 限定词（与名词相关） | the, a, all (things), your (idea) |
| INTJ | 感叹词（独立词，感叹，表达情感） | hi, yeah |
| NOUN | 名词（普通和专有） | house, computer |
| NUM | 基数词 | nine, 9, IX |
| PROPN | 专有名词、名称或名称的一部分 | Peter, Berlin |
| PRON | 代词，名词的替代 | I, you, myself, who |
| PART | 小品词（仅与其他词组合时有意义） | |
| PUNCT | 标点符号 | ., ; |
| SCONJ | 从属连词 | before, since, if |
| SYM | 符号（类词） | $, © |
| VERB | 动词（所有时态和语态） | go, went, thinking |
| X | 无法归类的任何内容 | grimpf |

词性标签是停用词过滤的绝佳替代方案。在语言学中，代词、介词、连词和限定词被称为*功能词*，因为它们的主要功能是在句子中建立语法关系。名词、动词、形容词和副词是实词，句子的意义主要取决于它们。

通常，我们只对实词感兴趣。因此，我们可以使用词性标签来选择我们感兴趣的词类型并丢弃其余部分，而不是使用停用词列表。例如，可以这样生成仅包含文档中名词和专有名词的列表：

```
text = "My best friend Ryan Peters likes fancy adventure games."
doc = nlp(text)

nouns = [t for t in doc if t.pos_ in ['NOUN', 'PROPN']]
print(nouns)

Out:

[friend, Ryan, Peters, adventure, games]
```

我们可以轻松地为此目的定义一个更通用的过滤函数，但textacy的extract.words函数方便地提供了此功能。它还允许我们根据词性和其他词元属性（如is_punct或is_stop）进行过滤。因此，该过滤函数同时支持词性选择和停用词过滤。其内部工作原理与我们之前展示的名词过滤器类似。

以下示例展示了如何从示例句子中提取形容词和名词的词元：

```
import textacy

tokens = textacy.extract.words(doc,
    filter_stops = True,        # 默认 True，不包含停用词
    filter_punct = True,        # 默认 True，不包含标点
    filter_nums = True,         # 默认 False，不包含数字
    include_pos = ['ADJ', 'NOUN'], # 默认 None = 包含所有
    exclude_pos = None,         # 默认 None = 不排除任何
    min_freq = 1)               # 词的最小频率

print(*[t for t in tokens], sep='|')
```

Out:
best|friend|fancy|adventure|games

我们用于提取过滤后的词元列表的蓝图函数最终只是该函数的一个小包装器。通过转发关键字参数（**kwargs），此函数接受与textacy的extract.words相同的参数。

```
def extract_lemmas(doc, **kwargs):
    return [t.lemma_ for t in textacy.extract.words(doc, **kwargs)]

lemmas = extract_lemmas(doc, include_pos=['ADJ', 'NOUN'])
print(*lemmas, sep='|')
```

Out:
good|friend|fancy|adventure|game

使用词元而非屈折变化形式通常是个好主意，但并非总是如此。例如，在情感分析中，它可能产生负面影响，因为“good”和“best”是有区别的。

## 蓝图：提取名词短语

在第1章中，我们展示了如何使用n-gram进行分析。n-gram是句子中*n*个词的子序列的简单枚举。例如，我们之前使用的句子包含以下双词组：

My_best|best_friend|friend_Ryan|Ryan_Peters|Peters_likes|likes_fancy
fancy_adventure|adventure_games

其中许多双词组对分析用处不大，例如likes_fancy或my_best。对于三词组情况会更糟。但我们如何检测具有实际意义的词序列呢？一种方法是对词性标签应用模式匹配。spaCy有一个相当强大的基于规则的匹配器，textacy则提供了一个方便的基于模式的短语提取包装器。以下模式提取带有前置形容词的名词序列：

```
text = "My best friend Ryan Peters likes fancy adventure games."
doc = nlp(text)

patterns = ["POS:ADJ POS:NOUN:+"]
spans = textacy.extract.matches(doc, patterns=patterns)
print(*[s.lemma_ for s in spans], sep='|')
```

Out:

good friend|fancy adventure|fancy adventure game

或者，你可以使用spaCy的doc.noun_chunks进行名词短语提取。然而，由于返回的块也可能包含代词和限定词，此函数不太适合特征提取：

```
print(*doc.noun_chunks, sep='|')
```

Out:

My best friend|Ryan Peters|fancy adventure games

因此，我们基于词性模式定义了名词短语提取的蓝图。该函数接受一个文档、一个词性标签列表和一个用于连接名词短语中单词的分隔符字符。构建的模式搜索由具有指定词性标签之一的词元前置的名词序列。返回的是词元。我们的示例提取所有由形容词或名词后跟一系列名词组成的短语：

```
def extract_noun_phrases(doc, preceding_pos=['NOUN'], sep='_'):
    patterns = []
    for pos in preceding_pos:
        patterns.append(f"POS:{pos} POS:NOUN:+")
    spans = textacy.extract.matches(doc, patterns=patterns)
    return [sep.join([t.lemma_ for t in s]) for s in spans]

print(*extract_noun_phrases(doc, ['ADJ', 'NOUN']), sep='|')
```

Out:
good_friend|fancy_adventure|fancy_adventure_game|adventure_game

## 蓝图：提取命名实体

命名实体识别是指检测文本中人物、地点或组织等实体的过程。每个实体可以由一个或多个词元组成，例如*San Francisco*。因此，命名实体由Span对象表示。与名词短语一样，检索命名实体列表以进行进一步分析可能很有帮助。

如果你再次查看表4-3，你会看到用于命名实体识别的词元属性：ent_type_和ent_iob_。ent_iob_包含词元是实体的开始（B）、在实体内部（I）还是在外部（O）的信息。我们也可以直接通过doc.ents访问命名实体，而无需遍历词元。这里，实体类型的属性称为label_。让我们用一个例子来说明：

```
text = "James O'Neill, chairman of World Cargo Inc, lives in San Francisco."
doc = nlp(text)

for ent in doc.ents:
    print(f"({ent.text}, {ent.label_})", end=" ")
```

Out:
(James O'Neill, PERSON) (World Cargo Inc, ORG) (San Francisco, GPE)

spaCy的displacy模块还提供了命名实体识别的可视化，这使得结果更易于阅读，并在视觉上支持识别错误分类的实体：

```
from spacy import displacy

displacy.render(doc, style='ent')
```

命名实体被正确识别为人物、组织和地缘政治实体（GPE）。但请注意，如果你的语料库缺乏清晰的语法结构，命名实体识别的准确性可能不高。有关详细讨论，请参阅第327页的“命名实体识别”。

对于提取特定类型的命名实体，我们再次利用textacy的便捷函数之一：

```
def extract_entities(doc, include_types=None, sep='_'):
    ents = textacy.extract.entities(doc,
                                    include_types=include_types,
                                    exclude_types=None,
                                    drop_determiners=True,
                                    min_freq=1)
    return [sep.join([t.lemma_ for t in e])+'/'+e.label_ for e in ents]
```

使用此函数，我们可以例如检索PERSON和GPE（地缘政治实体）类型的命名实体，如下所示：

```
print(extract_entities(doc, ['PERSON', 'GPE']))
```

Out:

```
["James_O'Neill/PERSON", 'San_Francisco/GPE']
```

## 大型数据集上的特征提取

现在我们知道了spaCy提供的工具，我们终于可以构建我们的语言特征提取器了。图4-3说明了我们将要做的事情。最终，我们希望创建一个可以作为统计分析和各种机器学习算法输入的数据集。一旦提取出来，我们将把预处理后的数据“准备就绪”地持久化到数据库中。

图4-3. 使用spaCy从文本中提取特征。

## 蓝图：创建一个函数以获取所有内容

这个蓝图函数结合了上一节中的所有提取函数。它将我们想要提取的所有内容整齐地放在代码中的一个位置，这样如果你在这里添加或更改某些内容，后续步骤就不需要调整：

```python
def extract_nlp(doc):
    return {
        'lemmas'           : extract_lemmas(doc,
                                            exclude_pos = ['PART', 'PUNCT',
                                                           'DET', 'PRON', 'SYM', 'SPACE'],
                                            filter_stops = False),
        'adjs_verbs'       : extract_lemmas(doc, include_pos = ['ADJ', 'VERB']),
        'nouns'            : extract_lemmas(doc, include_pos = ['NOUN', 'PROPN']),
        'noun_phrases'     : extract_noun_phrases(doc, ['NOUN']),
        'adj_noun_phrases' : extract_noun_phrases(doc, ['ADJ']),
        'entities'         : extract_entities(doc, ['PERSON', 'ORG', 'GPE', 'LOC'])
    }
```

该函数返回一个包含我们想要提取的所有内容的字典，如本例所示：

```python
text = "My best friend Ryan Peters likes fancy adventure games."
doc = nlp(text)
for col, values in extract_nlp(doc).items():
    print(f"{col}: {values}")
```

输出：

```
lemmas: ['good', 'friend', 'Ryan', 'Peters', 'like', 'fancy', 'adventure', 'game']
adjs_verbs: ['good', 'like', 'fancy']
nouns: ['friend', 'Ryan', 'Peters', 'adventure', 'game']
noun_phrases: ['adventure_game']
adj_noun_phrases: ['good_friend', 'fancy_adventure', 'fancy_adventure_game']
entities: ['Ryan_Peters/PERSON']
```

返回的列名列表在后续步骤中是必需的。我们无需硬编码它，只需使用一个空文档调用 `extract_nlp` 来检索列表：

```python
nlp_columns = list(extract_nlp(nlp.make_doc('')).keys())
print(nlp_columns)
```

输出：

```
['lemmas', 'adjs_verbs', 'nouns', 'noun_phrases', 'adj_noun_phrases', 'entities']
```

## 蓝图：在大型数据集上使用 spaCy

现在我们可以使用这个函数从数据集的所有记录中提取特征。我们获取本章开头创建并保存的清理后的文本，并添加标题：

```python
db_name = "reddit-selfposts.db"
con = sqlite3.connect(db_name)
df = pd.read_sql("select * from posts_cleaned", con)
con.close()

df['text'] = df['title'] + ': ' + df['text']
```

在开始 NLP 处理之前，我们初始化要填充值的新 DataFrame 列：

```python
for col in nlp_columns:
    df[col] = None
```

spaCy 的神经网络模型在 GPU 上运行时性能更佳。因此，我们尝试在开始前将模型加载到 GPU 上：

```python
if spacy.prefer_gpu():
    print("Working on GPU.")
else:
    print("No GPU found, working on CPU.")
```

现在我们必须决定使用哪个模型以及哪些管道组件。请记住禁用不必要的组件以提高运行时性能！我们坚持使用带有默认管道的小型英语模型，并使用我们自定义的在连字符处分割的分词器：

```python
nlp = spacy.load('en_core_web_sm', disable=[])
nlp.tokenizer = custom_tokenizer(nlp) # optional
```

处理较大数据集时，建议使用 spaCy 的批处理以获得显著的性能提升（在我们的数据集上大约是 2 倍）。函数 `nlp.pipe` 接受一个文本的可迭代对象，在内部以批处理方式处理它们，并按与输入数据相同的顺序生成一个处理过的 Doc 对象列表。

要使用它，我们首先必须定义批处理大小。然后我们可以循环遍历批处理并调用 `nlp.pipe`。

```python
batch_size = 50

for i in range(0, len(df), batch_size):
    docs = nlp.pipe(df['text'][i:i+batch_size])

    for j, doc in enumerate(docs):
        for col, values in extract_nlp(doc).items():
            df[col].iloc[i+j] = values
```

在内部循环中，我们从处理过的文档中提取特征，并将值写回 DataFrame。在不使用 GPU 的情况下，整个过程在数据集上大约需要六到八分钟，在 Colab 上使用 GPU 大约需要三到四分钟。

新创建的列非常适合使用第 1 章中的函数进行频率分析。让我们检查汽车类别中最常提到的名词短语：

```python
count_words(df, 'noun_phrases').head(10).plot(kind='barh').invert_yaxis()
```

输出：

![](img/2a74631bb6f3184c0f288fb668d3a3ca_139_0.png)

## 保存结果

最后，我们将完整的 DataFrame 保存到 SQLite。为此，我们需要将提取的列表序列化为空格分隔的字符串，因为大多数数据库不支持列表：

```python
df[nlp_columns] = df[nlp_columns].applymap(lambda items: ' '.join(items))

con = sqlite3.connect(db_name)
df.to_sql("posts_nlp", con, index=False, if_exists="replace")
con.close()
```

生成的表为后续分析提供了坚实且可用的基础。事实上，我们将在第 10 章再次使用这些数据，在提取的词元上训练词嵌入。当然，预处理步骤取决于你打算如何处理数据。使用我们蓝图生成的词集非常适合任何类型的词频统计分析和基于词袋向量化的机器学习。对于依赖词序列知识的算法，你需要调整这些步骤。

## 关于执行时间的说明

完整的语言处理*确实*非常耗时。事实上，仅使用 spaCy 处理 20,000 篇 Reddit 帖子就需要几分钟。相比之下，一个简单的正则表达式分词器在相同的机器上对所有记录进行分词只需几秒钟。即使 spaCy 与其他库相比速度非常快，但标注、解析和命名实体识别仍然很昂贵。因此，如果你不需要命名实体，你绝对应该禁用解析器和命名实体识别，以节省超过 60% 的运行时间。

使用 `nlp.pipe` 进行批处理和使用 GPU 是加速 spaCy 数据处理的一种方式。但数据准备通常也是并行化的绝佳候选。在 Python 中并行化任务的一个选项是使用 `multiprocessing` 库。特别是对于数据框操作的并行化，有一些可扩展的替代方案值得研究，即 `Dask`、`Modin` 和 `Vaex`。`pandarallel` 是一个直接向 Pandas 添加并行应用操作符的库。

无论如何，监控进度并获得运行时间估计是有帮助的。正如第 1 章已经提到的，`tqdm` 库是一个很好的工具，因为它为迭代器和数据框操作提供了 `进度条`。我们在 GitHub 上的笔记本尽可能使用 tqdm。

## 还有更多

我们从数据清理开始，经历了一个完整的语言处理流程。尽管如此，还有一些我们没有详细涵盖但可能在你的项目中有所帮助甚至必要的方面。

## 语言检测

许多语料库包含不同语言的文本。每当你处理多语言语料库时，你必须决定以下选项之一：

- 如果其他语言代表可忽略不计的少数，则忽略它们，并将每个文本视为语料库的主要语言（例如英语）。
- 将所有文本翻译成主要语言，例如使用 Google 翻译。
- 识别语言并在后续步骤中进行依赖于语言的预处理。

有很好的语言检测库。我们推荐 Facebook 的 `fastText library`。fastText 提供了一个预训练模型，可以非常快速且准确地识别 176 种语言。我们在本章的 `GitHub 仓库` 中提供了一个使用 fastText 进行语言检测的额外蓝图。

textacy 的 `make_spacy_doc` 函数允许你在可用时自动加载相应的语言模型进行语言处理。默认情况下，它使用基于 [Google's Compact Language Detector v3](https://github.com/CLD2Owners/cld2) 的语言检测模型，但你也可以接入任何语言检测函数（例如 fastText）。

## 拼写检查

用户生成的内容存在大量拼写错误。如果拼写检查器能自动纠正这些错误就好了。[SymSpell](https://github.com/wolfgarbe/SymSpell) 是一个流行的拼写检查器，有一个 [Python 移植版](https://github.com/wolfgarbe/SymSpell)。然而，正如你从智能手机中所知，自动拼写纠正本身可能会引入有趣的错误。因此，你绝对应该检查质量是否真的有所提高。

## 词元规范化

通常，相同的术语有不同的拼写，或者你希望以相同方式处理和计数的术语变体。在这种情况下，规范化这些术语并将它们映射到一个共同的标准是有用的。以下是一些例子：

- U.S.A. 或 U.S. → USA
- dot-com bubble → dotcom bubble
- München → Munich

你可以使用 spaCy 的短语匹配器将这种规范化作为后处理步骤集成到其管道中。如果你不使用 spaCy，你可以使用一个简单的 Python 字典将不同的拼写映射到它们的规范化形式。

## 结束语和建议

“垃圾进，垃圾出”是数据项目中经常被引用的问题。对于本质上嘈杂的文本数据尤其如此。因此，数据清理是任何文本分析项目中最重要的任务之一。投入足够的精力确保高质量的数据并系统地检查它。我们在本节中展示了许多识别和解决质量问题的解决方案。

可靠分析和稳健模型的第二个先决条件是规范化。许多用于文本的机器学习算法都基于词袋模型，该模型基于词频生成文档之间的相似性概念。通常，当你进行文本分类、主题建模或基于 TF-IDF 的聚类时，使用词元化的文本会更好。对于更复杂的机器学习任务，如文本摘要、机器翻译或问答，其中模型需要反映语言的多样性，你应该避免或仅谨慎使用这类规范化或停用词移除。

## 第五章
特征工程与句法相似性

正如我们在第一章所见，文本与结构化数据存在显著差异。最引人注目的差异之一在于：文本由词语构成，而结构化数据（主要）使用数字表示。从科学角度看，数百年的数学研究使我们对数字有了极其深刻的理解，并发展出精密的方法。信息科学继承了这些数学研究成果，并在此基础上发明了许多创新算法。近年来，机器学习的进步将许多原本非常特定的算法进行了泛化，使其适用于多种不同的应用场景。这些方法直接从数据中“学习”，并提供无偏见的视角。

为了使用这些工具，我们必须找到一种将文本映射为数字的方法。考虑到文本的丰富性和复杂性，显然单个数字不足以表示文档的含义。我们需要更复杂的表示方法。数学中实数的自然扩展是实数元组，称为*向量*。文本分析和机器学习中几乎所有文本表示都使用向量；更多内容请参见第六章。

向量存在于向量空间中，大多数向量空间具有额外的属性，如范数和距离，这些对我们很有帮助，因为它们蕴含了相似性的概念。正如后续章节将看到的，衡量文档间的相似性对大多数文本分析应用至关重要，但其本身也很有趣。

## 你将学到什么以及我们将构建什么

本章我们将讨论文档的向量化。这意味着我们将把非结构化文本转换为包含数字的向量。

向量化文档的方法有很多。由于文档向量化是所有机器学习任务的基础，我们将花一些时间设计并实现自己的向量化器。如果你需要为自己的项目构建专用向量化器，可以将其作为蓝图。

之后，我们将重点介绍scikit-learn中已实现的两种流行模型：词袋模型及其TF-IDF改进版本。我们将下载一个大型文档数据集，并使用这些方法进行向量化。正如你将看到的，数据量和可扩展性可能会带来许多问题。

虽然向量化是更复杂机器学习算法的基础技术，但它本身也可用于计算文档间的相似性。我们将详细探讨其工作原理、如何优化以及如何使其可扩展。关于更丰富的词语表示，请参见第十章；关于更具上下文的方法，请参见第十一章。

学习本章后，你将理解如何使用词语或组合作为*特征*将文档转换为数字（*向量*）。[^1] 我们将尝试不同的文档向量化方法，你将能够为你的用例确定正确的方法。你将了解文档相似性的重要性以及计算相似性的标准方法。我们将通过一个包含大量文档的示例详细说明，展示如何有效地向量化它们并计算相似性。

第一部分通过实际构建一个简单的向量化器来介绍向量化器的概念。这可以作为你在自己项目中可能需要构建的更复杂向量化器的蓝图。统计词语出现次数并将其用作向量称为*词袋*，这已经能创建非常通用的模型。

结合数据集（包含超过1,000,000条新闻标题），我们介绍一个用例，并在TF-IDF部分展示一个可扩展的蓝图架构。我们将构建一个用于文档向量化和文档相似性搜索的蓝图。更具挑战性的是，我们将尝试在这个语料库中识别最相似（但不完全相同）的标题。

[^1] 在后续章节中，我们将探讨其他向量化词语（第十章）和文档（第十一章）的可能性。

## 用于实验的玩具数据集

令人惊讶的是，许多实验表明，对于许多文本分析问题，只需知道哪些词语出现在文档中就足够了。无需理解词语的含义或考虑词序。由于底层映射特别容易且快速计算，我们将从这些映射开始，并将词语用作特征。

对于第一个蓝图，我们将专注于方法，因此使用查尔斯·狄更斯小说《双城记》中的几个句子作为玩具数据集。我们将使用以下句子：

- 这是最好的时代。
- 这是最坏的时代。
- 这是智慧的时代。
- 这是愚蠢的时代。

由于文档向量化是本书几乎所有后续章节的基础，我们将深入探讨向量化器的工作原理。这最好通过实现我们自己的向量化器来完成。如果你需要在自己的项目中实现自定义向量化器或需要调整现有向量化器以满足特定要求，可以使用本节中的方法。

为了尽可能简单，我们将实现一个所谓的*独热向量化器*。该向量化器通过记录词语是否出现在文档中来创建二进制向量，分别产生1或0。

我们将首先创建词汇表并为词语分配数字，然后执行向量化，最后在这个二进制空间中分析相似性。

## 枚举词汇表

以词语作为特征，我们必须找到一种将词语转换为向量维度的方法。从文本中提取词语通过分词完成，如第二章所述。²

> ² 有更复杂的算法用于确定词汇表，如SentencePiece和BPE，如果你想减少特征数量，值得一看。

由于我们只关心词语是否出现在文档中，我们可以直接枚举词语：

```python
sentences = ["It was the best of times",
            "it was the worst of times",
            "it was the age of wisdom",
            "it was the age of foolishness"]

tokenized_sentences = [[t for t in sentence.split()] for sentence in sentences]
vocabulary = set([w for s in tokenized_sentences for w in s])

import pandas as pd
pd.DataFrame([[w, i] for i,w in enumerate(vocabulary)])
```

输出：

| | |
|---|---|
| It | 0 |
| age | 1 |
| best | 2 |
| foolishness | 3 |
| it | 4 |
| of | 5 |
| the | 6 |
| times | 7 |
| was | 8 |
| wisdom | 9 |
| worst | 10 |

如你所见，词语已根据其首次出现顺序编号。这就是我们所说的*字典*，由词语（词汇表）及其对应的数字组成。现在我们可以使用数字而不是直接引用词语，并将它们排列在以下向量中。

## 向量化文档

为了比较向量、计算相似性等，我们必须确保每个文档的向量具有相同数量的维度。为此，我们对所有文档使用相同的字典。如果文档不包含某个词，我们就在相应位置放0；否则放1。按照惯例，文档使用行向量。向量的维度与字典的长度相同。在我们的例子中，这不是问题，因为我们只有几个词。然而，在大型项目中，词汇表很容易超过100,000个词。

在实际使用库之前，让我们计算所有句子的独热编码：

```python
def onehot_encode(tokenized_sentence):
    return [1 if w in tokenized_sentence else 0 for w in vocabulary]

onehot = [onehot_encode(tokenized_sentence)
          for tokenized_sentence in tokenized_sentences]

for (sentence, oh) in zip(sentences, onehot):
    print("%s: %s" % (oh, sentence))
```

输出：

```
[0, 1, 1, 0, 0, 1, 1, 0, 0, 1, 1]: It was the best of times
[1, 1, 1, 0, 0, 0, 1, 1, 0, 1, 0]: it was the worst of times
[0, 1, 1, 0, 1, 0, 0, 1, 1, 1, 0]: it was the age of wisdom
[0, 1, 1, 1, 1, 0, 0, 1, 0, 1, 0]: it was the age of foolishness
```

对于每个句子，我们现在计算了向量表示。将文档转换为独热向量后，我们丢失了关于词语在文档中出现频率和顺序的信息。

## 词汇表外文档

如果我们尝试保持词汇表固定并添加新文档会发生什么？这取决于文档的词语是否已包含在字典中。当然，所有词语都已知的情况是可能的：

```python
onehot_encode("the age of wisdom is the best of times".split())
```

输出：

```
[0, 1, 0, 0, 1, 0, 1, 0, 1, 1, 1]
```

然而，相反的情况也很可能。如果我们尝试向量化一个只包含未知词语的句子，我们会得到一个零向量：

```python
onehot_encode("John likes to watch movies. Mary likes movies too.".split())
```

输出：

```
[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
```

这个句子与语料库中的其他句子没有“交互”。从严格意义上说，这个句子与语料库中的任何句子都不相似。对于单个句子来说这不是问题；如果这种情况更频繁发生，则需要调整词汇表或语料库。

## 文档-词项矩阵

将每个文档的行向量排列成一个矩阵，其中行对应文档，我们就得到了文档-词项矩阵。文档-词项矩阵是所有文档的向量表示，也是本书中几乎所有机器学习任务的最基本构建模块。在本章中，我们将用它来计算文档相似度：

```python
pd.DataFrame(onehot, columns=vocabulary)
```

输出：

| It | Age | Best | Foolishness | It | Of | The | Times | Was | Wisdom | Worst |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 0 | 1 | 0 | 0 | 1 | 1 | 1 | 1 | 0 | 0 |
| 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 | 1 | 1 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 1 | 1 | 1 | 1 | 0 | 1 | 0 | 0 |

请注意：使用列表和数组来表示文档-词项矩阵在词汇表较小时效果最好。对于大型词汇表，我们必须找到更巧妙的表示方法。Scikit-learn 会处理这个问题，并使用来自 SciPy 的所谓稀疏向量和矩阵。

## 计算相似度

计算文档之间的相似度，是通过计算对应位置上共同出现的 1 的数量来实现的。在独热编码中，这是一个极其快速的操作，因为它可以在位级别上通过向量的与运算并计算结果向量中 1 的数量来完成。让我们计算前两个句子的相似度：

```python
sim = [onehot[0][i] & onehot[1][i] for i in range(0, len(vocabulary))]
sum(sim)
```

输出：

4

另一种我们经常遇到的计算相似度的方法是使用两个文档向量的*标量积*（通常称为*点积*）。标量积是通过将两个向量的对应分量相乘，然后将这些乘积相加来计算的。通过观察到只有当两个因子都为 1 时乘积才为 1 这一事实，我们实际上计算了向量中共同出现的 1 的数量。让我们试一试：

```python
np.dot(onehot[0], onehot[1])
```

输出：

4

## 相似度矩阵

如果我们想找出所有文档彼此之间的相似度，有一个绝妙的捷径，只需一条命令就能计算出所有数值！将上一节的公式推广，我们发现文档 $i$ 和文档 $j$ 的相似度如下：

$S_{ij} = \mathbf{d}_i \cdot \mathbf{d}_j$

如果我们想使用之前的文档-词项矩阵，可以将标量积写成求和形式：

$S_{ij} = \sum_k D_{ik} D_{jk} = \sum_k D_{ik} (D^T)_{kj} = (D \cdot D^T)_{ij}$

所以，这仅仅是我们的文档-词项矩阵与其转置矩阵的矩阵乘积。在 Python 中，现在很容易计算（输出中的句子是为了方便检查相似度而添加的）：$^3$

```python
np.dot(onehot, np.transpose(onehot))
```

输出：

```
array([[6, 4, 3, 3],       # It was the best of times
       [4, 6, 4, 4],       # it was the worst of times
       [3, 4, 6, 5],       # it was the age of wisdom
       [3, 4, 5, 6]])      # it was the age of foolishness
```

显然，对角线上的数字最高，因为每个文档与自身的相似度最高。该矩阵必须是对称的，因为文档 $A$ 与 $B$ 的相似度与 $B$ 与 $A$ 的相似度相同。除此之外，我们可以看到第二个句子与其他所有句子的平均相似度最高，而第三个和最后一个文档在成对比较时相似度最高（它们只差一个词）。如果我们忽略大小写，第一个和第二个文档也是如此。

> 3 令人困惑的是，numpy.dot 既用于点积（内积），也用于矩阵乘法。如果 Numpy 检测到两个维度相同的行向量或列向量（即一维数组），它会计算点积并返回一个标量。否则，如果传递的二维数组适合矩阵乘法，它会执行该操作并返回一个矩阵。所有其他情况都会产生错误。这很方便，但其中包含大量启发式判断。

## 使用 scikit-learn 进行独热编码

如前所述，使用 scikit-learn 可以实现相同的向量化。不要被诱惑去使用 `OneHotEncoder`，它只适用于分类特征。由于每个句子包含多个单词，在这种情况下应使用的正确类是 `MultiLabelBinarizer`：

```python
from sklearn.preprocessing import MultiLabelBinarizer
lb = MultiLabelBinarizer()
lb.fit([vocabulary])
lb.transform(words)
```

输出：

```
array([[1, 0, 1, 0, 0, 1, 1, 1, 1, 0, 0],
       [0, 0, 0, 0, 1, 1, 1, 1, 1, 0, 1],
       [0, 1, 0, 0, 1, 1, 1, 0, 1, 1, 0],
       [0, 1, 0, 1, 1, 1, 1, 0, 1, 0, 0]])
```

在这里我们已经可以看到 scikit-learn 的一个典型模式。所有向量化器（以及许多其他类）都有一个 `fit` 方法和一个 `transform` 方法。`fit` 方法“学习”词汇表，而 `transform` 方法将文档转换为向量。幸运的是，我们得到了与自己的向量化器相同的结果。

理解文档向量化器的工作原理对于实现自己的向量化器至关重要，但也有助于理解现有向量化器的所有功能和参数。这就是为什么我们实现了自己的向量化器。我们详细研究了向量化的不同阶段，从构建词汇表开始，然后将文档转换为二进制向量。

之后，我们分析了文档的相似度。结果表明，它们对应向量的点积是衡量这种相似度的一个好指标。

独热向量在实践中也有使用，例如在文档分类和聚类中。然而，scikit-learn 还提供了更复杂的向量化器，我们将在接下来的章节中使用它们。

## 词袋模型

独热编码已经为我们提供了文档作为向量的基本表示。然而，它没有考虑单词在文档中多次出现的情况。如果我们想计算每个文档中单词的频率，那么我们应该使用所谓的*词袋*表示。

尽管有些简单，但这些模型被广泛使用。对于分类和情感检测等情况，它们效果相当好。此外，还有像潜在狄利克雷分配（LDA）这样的主题建模方法，它明确要求使用词袋模型。⁴

## 蓝图：使用 scikit-learn 的 CountVectorizer

我们不自己实现词袋模型，而是使用 scikit-learn 提供的算法。

注意相应的类叫做 `CountVectorizer`，这是我们第一次接触 scikit-learn 中的特征提取。我们将详细研究这些类的设计以及它们的方法应该按什么顺序调用：

```python
from sklearn.feature_extraction.text import CountVectorizer
cv = CountVectorizer()
```

我们来自独热编码器的示例句子确实非常简单，因为我们的数据集中没有句子包含重复的单词。让我们添加一些句子，并以此作为 `CountVectorizer` 的基础：

```python
more_sentences = sentences + \
    ["John likes to watch movies. Mary likes movies too.",
     "Mary also likes to watch football games."]
```

`CountVectorizer` 在两个不同的阶段工作：首先它必须学习词汇表；之后它可以将文档转换为向量。

## 拟合词汇表

首先，它需要学习词汇表。现在这更简单了，因为我们只需传递包含句子的数组：

```python
cv.fit(more_sentences)
CountVectorizer(analyzer='word', binary=False, decode_error='strict',
                dtype=<class 'numpy.int64'>, encoding='utf-8', input='content',
                lowercase=True, max_df=1.0, max_features=None, min_df=1,
                ngram_range=(1, 1), preprocessor=None, stop_words=None,
                strip_accents=None, token_pattern='(?u)\\b\\w\\w+\\b',
                tokenizer=None, vocabulary=None)
```

不要担心所有这些参数；我们稍后会讨论重要的那些。让我们先看看 `CountVectorizer` 使用了什么作为词汇表，这里称为*特征名称*：

```python
print(cv.get_feature_names())
```

输出：

```
['age', 'also', 'best', 'foolishness', 'football', 'games',
'it', 'john', 'likes', 'mary', 'movies', 'of', 'the', 'times',
'to', 'too', 'was', 'watch', 'wisdom', 'worst']
```

我们使用 `CountVectorizer` 创建了一个词汇表和所谓的特征。方便的是，词汇表按字母顺序排序，这使我们更容易判断一个特定的单词是否被包含在内。

## 将文档转换为向量

在第二步中，我们将使用 `CountVectorizer` 将文档转换为向量表示：

```python
dt = cv.transform(more_sentences)
```

结果就是我们在上一节中已经遇到过的文档-词项矩阵。然而，它是一个不同的对象，因为 `CountVectorizer` 创建了一个稀疏矩阵。让我们检查一下：

```python
dt
```

输出：

```
<6x20 sparse matrix of type '<class 'numpy.int64'>'
with 38 stored elements in Compressed Sparse Row format>
```

稀疏矩阵效率极高。它不需要存储 6 × 20 = 120 个元素，而只需保存 38 个！稀疏矩阵通过跳过所有零元素来实现这一点。

让我们尝试恢复之前的文档-词项矩阵。为此，我们必须将稀疏矩阵转换为（稠密的）数组。为了便于阅读，我们将其转换为 Pandas DataFrame：

```python
pd.DataFrame(dt.toarray(), columns=cv.get_feature_names())
```

⁴ 关于 LDA 的更多信息，请参见第 8 章。

输出：

| 年龄 | 也 | 最佳 | 愚蠢 | 足球 | 游戏 | 它 | 约翰 | 喜欢 | 许多 | 电影 | 的 | 这 | 时代 | 去 | 也 | 是 | 观看 | 智慧 | 西 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 0 | 1 |
| 1 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 2 | 1 | 2 | 0 | 0 | 0 | 1 | 1 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 0 | 1 | 1 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 1 | 1 | 0 |

这个文档-词项矩阵看起来与我们使用独热向量化器得到的非常相似。然而，请注意，列是按字母顺序排列的，并且观察第五行中有几个2。这源于文档“John likes to watch movies. Mary likes movies too.”，其中包含许多重复的单词。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_152_0.png)

## 蓝图：计算相似度

现在，寻找文档之间的相似度变得更加困难，因为仅仅计算文档中共同的1是不够的。通常，每个单词的出现次数可能更多，我们必须考虑到这一点。点积不能用于此目的，因为它也对向量的长度（文档中的单词数量）敏感。此外，欧几里得距离在高维向量空间中不太有用。这就是为什么最常用文档向量之间的角度作为相似度的度量。两个向量之间角度的余弦由以下公式定义：

$$\cos(\mathbf{a}, \mathbf{b}) = \frac{\mathbf{a} \cdot \mathbf{b}}{||\mathbf{a}|| \cdot ||\mathbf{b}||} = \frac{\sum a_i b_i}{\sqrt{\sum a_i a_i} \sqrt{\sum b_i b_i}}$$

Scikit-learn通过提供`cosine_similarity`实用函数简化了此计算。让我们检查前两个句子的相似度：

```
from sklearn.metrics.pairwise import cosine_similarity
cosine_similarity(dt[0], dt[1])
```

输出：

```
array([[0.83333333]])
```

与我们之前章节中手工计算的相似度相比，cosine_similarity提供了一些优势，因为它经过了适当的归一化，并且只能取0到1之间的值。

当然，计算所有文档的相似度也是可能的；scikit-learn已经优化了cosine_similarity，因此可以直接传递矩阵：

```
pd.DataFrame(cosine_similarity(dt, dt)))
```

输出：

| | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| 0 | 1.000000 | 0.833333 | 0.666667 | 0.666667 | 0.000000 | 0.000000 |
| 1 | 0.833333 | 1.000000 | 0.666667 | 0.666667 | 0.000000 | 0.000000 |
| 2 | 0.666667 | 0.666667 | 1.000000 | 0.833333 | 0.000000 | 0.000000 |
| 3 | 0.666667 | 0.666667 | 0.833333 | 1.000000 | 0.000000 | 0.000000 |
| 4 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 1.000000 | 0.524142 |
| 5 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.524142 | 1.000000 |

同样，矩阵是对称的，对角线上的值最高。也很容易看出，文档对0/1和2/3最相似。文档4/5与其他文档完全没有相似性，但彼此之间有一些相似性。回顾一下句子，这正是人们所期望的。

词袋模型适用于各种用例。对于分类、情感检测和许多主题模型，它们会对最频繁的单词产生偏向，因为它们在文档-词项矩阵中具有最高的数字。通常，这些单词不承载太多意义，可以被定义为停用词。

由于这些词具有高度的领域特异性，一种更通用的方法会“惩罚”在所有文档语料库中出现过于频繁的单词。这被称为TF-IDF模型，将在下一节中讨论。

## TF-IDF模型

在我们之前的例子中，许多句子以“it was the time of”开头。这对它们的相似度贡献很大，但实际上，你从这些单词中获得的实际信息是最小的。TF-IDF将通过计算单词的总出现次数来解决这个问题。它会降低频繁单词的权重，同时增加不常见单词的权重。除了信息论度量之外，⁵ 这也是你在阅读文档时可以观察到的：如果你遇到不常见的单词，作者很可能想用它们传达重要信息。

## 使用TfidfTransformer优化文档向量

正如我们在第2章中看到的，与计数相比，更好的信息度量是计算逆文档频率，并对非常常见的单词使用惩罚。TF-IDF权重可以从词袋模型计算得出。让我们再次使用之前的模型尝试一下，看看文档-词项矩阵的权重如何变化：

```
from sklearn.feature_extraction.text import TfidfTransformer
tfidf = TfidfTransformer()
tfidf_dt = tfidf.fit_transform(dt)
pd.DataFrame(tfidf_dt.toarray(), columns=cv.get_feature_names())
```

输出：

| 年龄 | 也 | 最佳 | 愚蠢 | 足球 | 游戏 | 它 | 约翰 | 喜欢 | 许多 | 电影 | 的 | 这 | 时代 | 去 | 也 | 是 | 观看 | 智慧 | 最差 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0.00 | 0.00 | 0.57 | 0.00 | 0.00 | 0.00 | 0.34 | 0.00 | 0.00 | 0.00 | 0.00 | 0.34 | 0.34 | 0.47 | 0.00 | 0.00 | 0.34 | 0.00 | 0.00 | 0.00 |
| 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.34 | 0.00 | 0.00 | 0.00 | 0.00 | 0.34 | 0.34 | 0.47 | 0.00 | 0.00 | 0.34 | 0.00 | 0.00 | 0.57 |
| 0.47 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.34 | 0.00 | 0.00 | 0.00 | 0.00 | 0.34 | 0.34 | 0.00 | 0.00 | 0.00 | 0.34 | 0.00 | 0.57 | 0.00 |
| 0.47 | 0.00 | 0.00 | 0.57 | 0.00 | 0.00 | 0.34 | 0.00 | 0.00 | 0.00 | 0.00 | 0.34 | 0.34 | 0.00 | 0.00 | 0.00 | 0.34 | 0.00 | 0.00 | 0.00 |
| 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.31 | 0.50 | 0.25 | 0.61 | 0.00 | 0.00 | 0.00 | 0.25 | 0.35 | 0.00 | 0.25 | 0.00 | 0.00 |
| 0.00 | 0.42 | 0.00 | 0.00 | 0.42 | 0.42 | 0.00 | 0.00 | 0.34 | 0.34 | 0.00 | 0.00 | 0.00 | 0.00 | 0.34 | 0.00 | 0.00 | 0.34 | 0.00 | 0.00 |

如你所见，一些单词的值被缩放得更小（如“it”），而其他单词则没有被缩放那么多（如“wisdom”）。让我们看看对相似度矩阵的影响：

```
pd.DataFrame(cosine_similarity(tfidf_dt, tfidf_dt))
```

输出：

| | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| 0 | 1.000000 | 0.675351 | 0.457049 | 0.457049 | 0.000000 | 0.000000 |
| 1 | 0.675351 | 1.000000 | 0.457049 | 0.457049 | 0.000000 | 0.000000 |
| 2 | 0.457049 | 0.457049 | 1.000000 | 0.675351 | 0.000000 | 0.000000 |
| 3 | 0.457049 | 0.457049 | 0.675351 | 1.000000 | 0.000000 | 0.000000 |
| 4 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 1.000000 | 0.430760 |
| 5 | 0.000000 | 0.000000 | 0.000000 | 0.000000 | 0.430760 | 1.000000 |

我们得到了我们所期望的效果！文档对0/1和2/3仍然非常相似，但由于文档对在*重要单词*上存在差异，该数值也下降到了更合理的水平。现在，更常见的单词具有更低的权重。

## 介绍ABC数据集

作为一个真实世界的用例，我们将采用来自[Kaggle的数据集](https://www.kaggle.com/therohk/million-headlines)，其中包含新闻标题。标题来源于澳大利亚新闻来源ABC，时间跨度为2003年至2017年。CSV文件仅包含时间戳和不带标点符号的小写标题。我们将CSV文件加载到Pandas DataFrame中，并查看前几个文档：

```
headlines = pd.read_csv("abcnews-date-text.csv", parse_dates=["publish_date"])
print(len(headlines))
headlines.head()
```

输出：

1103663

| | publish_date | headline_text |
|---|---|---|
| 0 | 2003-02-19 | aba decides against community broadcasting lic... |
| 1 | 2003-02-19 | act fire witnesses must be aware of defamation |
| 2 | 2003-02-19 | a g calls for infrastructure protection summit |
| 3 | 2003-02-19 | air nz staff in aust strike for pay rise |
| 4 | 2003-02-19 | air nz strike to affect australian travellers |

该数据集中有1,103,663个标题。请注意，标题不包含标点符号，并且全部转换为小写。除了文本之外，数据集还包括每个标题的发布日期。

正如我们之前看到的，TF-IDF向量可以使用词袋模型（scikit-learn术语中的*计数向量*）计算。由于使用TF-IDF文档向量非常普遍，scikit-learn创建了一个“快捷方式”来跳过计数向量，直接计算TF-IDF向量。相应的类称为TfidfVectorizer，我们接下来将使用它。

⁵ 例如，参见熵作为不确定性和信息度量的定义。基本上，这意味着低概率值比更可能的值携带更多信息。

在下文中，我们还将`fit`和`transform`的调用合并为`fit_transform`，这很方便：

```
from sklearn.feature_extraction.text import TfidfVectorizer
tfidf = TfidfVectorizer()
dt = tfidf.fit_transform(headlines["headline_text"])
```

这可能需要一些时间，因为需要分析和向量化大量文档。让我们看看文档-词项矩阵的维度：

```
dt
```

输出：

```
<1103663x95878 sparse matrix of type '<class 'numpy.float64'>'
	with 7001357 stored elements in Compressed Sparse Row format>
```

行数在预料之中，但列数（词汇量）确实很大，有近100,000个词。简单计算一下，如果采用朴素的数据存储方式，将会有1,103,663 * 95,878个元素，每个浮点数占8字节，大约需要788 GB的内存。这显示了稀疏矩阵的惊人效率，因为实际使用的内存“仅”为56,010,856字节（约0.056 GB；通过`dt.data.nbytes`得出）。这仍然很多，但尚可管理。

然而，计算两个向量之间的相似度则是另一回事。Scikit-learn（以及作为基础的SciPy）针对稀疏向量操作进行了高度优化，但进行示例计算（前10,000个文档的相似度）仍需要一些时间：

```
%%time
cosine_similarity(dt[0:10000], dt[0:10000])
```

输出：

```
CPU times: user 154 ms, sys: 261 ms, total: 415 ms

Wall time: 414 ms

array([[1.       , 0.       , 0.       , ..., 0.       , 0.       , 0.       ],
       [0.       , 1.       , 0.       , ..., 0.       , 0.       , 0.       ],
       [0.       , 0.       , 1.       , ..., 0.       , 0.       , 0.       ],
       ...,
       [0.       , 0.       , 0.       , ..., 1.       , 0.16913596, 0.16792138],
       [0.       , 0.       , 0.       , ..., 0.16913596, 1.       , 0.33258708],
       [0.       , 0.       , 0.       , ..., 0.16792138, 0.33258708, 1.       ]])
```

对于后续章节的机器学习，许多这样的线性代数计算是必要的，并且需要反复进行。通常，操作的复杂度与特征数量呈二次方关系（O(N²)）。因此，通过移除不必要的特征来优化向量化，不仅有助于计算相似度，对于可扩展的机器学习也至关重要。

## 蓝图：降低特征维度

我们现在已为文档找到了特征，并用它们来计算文档向量。正如我们在示例中看到的，特征数量可能变得非常大。许多机器学习算法计算密集，且其复杂度随特征数量增长，甚至常常是多项式级别的。因此，特征工程的一部分重点在于将这些特征缩减到真正必要的那些。

在本节中，我们将展示一个实现此目标的蓝图，并衡量它们对特征数量的影响。

### 移除停用词

首先，我们可以考虑移除那些承载意义最少的词。尽管这取决于领域，但存在一些最常见的英语单词列表，常识告诉我们通常可以忽略这些词。这些词被称为*停用词*。常见的停用词包括限定词、助动词和代词。更详细的讨论请参见第4章。移除停用词时要小心，因为它们可能包含在某些特殊文本中具有特定领域含义的词！

这并不会极大地减少维度数量，因为几乎任何语言中都只有几百个常见的停用词。然而，由于停用词非常常见，它应该能显著减少存储的元素数量。这将导致更少的内存消耗和更快的计算速度，因为需要相乘的数字更少了。

让我们使用标准的spaCy停用词，并检查其对文档-词项矩阵的影响。注意，我们将停用词作为命名参数传递给`TfidfVectorizer`：

```
from spacy.lang.en.stop_words import STOP_WORDS as stopwords
print(len(stopwords))
tfidf = TfidfVectorizer(stop_words=stopwords)
dt = tfidf.fit_transform(headlines["headline_text"])
dt
```

输出：

```
305
<1103663x95600 sparse matrix of type '<class 'numpy.float64'>'>
with 5644186 stored elements in Compressed Sparse Row format>
```

仅使用305个停用词，我们就成功将存储的元素数量减少了20%。矩阵的维度几乎相同，列数减少了95,878 – 95,600 = 278个，这些是实际出现在标题中的停用词。

### 最小频率

看一下余弦相似度的定义，我们可以很容易地看到，只有当两个向量在对应索引处都有非零值时，该分量才会产生贡献。这意味着我们可以忽略所有出现次数少于两次的词！`TfidfVectorizer`（和`CountVectorizer`）有一个名为`min_df`的参数用于此目的。

```
tfidf = TfidfVectorizer(stop_words=stopwords, min_df=2)
dt = tfidf.fit_transform(headlines["headline_text"])
dt
```

输出：

```
<1103663x58527 sparse matrix of type '<class 'numpy.float64'>'
with 5607113 stored elements in Compressed Sparse Row format>
```

显然，有很多词只出现了一次（95,600 – 58,527 = 37,073）。这些词也应该只存储一次；通过检查存储的元素数量，我们应该得到相同的结果：5,644,186 – 5,607,113 = 37,073。执行此类转换时，整合这种合理性检查总是有用的。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_158_0.png)

### 信息丢失

请注意：通过使用`min_df=2`，我们在向量化此文档语料库的标题时没有丢失任何信息。如果我们计划稍后使用相同的词汇表向量化更多文档，我们可能会丢失信息，因为新文档中再次出现的、在原始文档中只出现一次的词将不会在词汇表中找到。

`min_df`也可以接受浮点值。这意味着一个词必须在文档中出现的最小比例。通常，即使`min_df`的值很低，这也会大幅减少词汇量：

```
tfidf = TfidfVectorizer(stop_words=stopwords, min_df=.0001)
dt = tfidf.fit_transform(headlines["headline_text"])
dt
```

输出：

```
<1103663x6772 sparse matrix of type '<class 'numpy.float64'>'
with 4816381 stored elements in Compressed Sparse Row format>
```

这个转换可能过于严格，将词汇量缩减得太多。根据文档数量，你应该将`min_df`设置为一个较小的整数，并检查其对词汇量的影响。

### 最大频率

有时，一个文本语料库可能具有特殊的词汇表，其中包含许多重复的、过于具体而无法包含在停用词列表中的术语。对于这种用例，scikit-learn提供了`max_df`参数，它可以消除在语料库中出现过于频繁的术语。让我们检查一下，当我们消除所有至少在10%的标题中出现的词时，维度是如何减少的：

```
tfidf = TfidfVectorizer(stop_words=stopwords, max_df=0.1)
dt = tfidf.fit_transform(headlines["headline_text"])
dt
```

输出：

```
<1103663x95600 sparse matrix of type '<class 'numpy.float64'>'>
with 5644186 stored elements in Compressed Sparse Row format>
```

将`max_df`设置为10%的低值并没有消除任何一个词！^6 我们的新闻标题非常多样化。根据你拥有的语料库类型，尝试使用`max_df`可能非常有用。无论如何，你都应该始终检查维度是如何变化的。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_159_0.png)

## 蓝图：通过使特征更具体来改进特征

到目前为止，我们只使用了标题的原始词语，并通过停用词和频率计数减少了维度数量。我们还没有改变特征本身。使用语言分析，还有更多的可能性。

### 执行语言分析

使用spaCy，我们可以对所有标题进行词形还原，并只保留词元。这需要一些时间，但我们期望能找到更小的词汇表。首先，我们必须执行语言分析，这可能需要一些时间才能完成（更多细节请参见第4章）：

```
import spacy

nlp = spacy.load("en")
nouns_adjectives_verbs = ["NOUN", "PROPN", "ADJ", "ADV", "VERB"]
```

6 这当然与已经使用的停用词列表有关。在新闻文章中，最常见的词是停用词。在特定领域的文本中，情况可能完全不同。使用停用词通常是更安全的选择，因为这些列表是经过整理的。

for i, row in headlines.iterrows():
    doc = nlp(str(row["headline_text"]))
    headlines.at[i, "lemmas"] = " ".join([token.lemma_ for token in doc])
    headlines.at[i, "nav"] = " ".join([token.lemma_ for token in doc
        if token.pos_ in nouns_adjectives_verbs])

### 方案：使用词元而非单词进行文档向量化

现在，我们可以使用词元对数据进行向量化，并查看词汇量如何减少：

```
tfidf = TfidfVectorizer(stop_words=stopwords)
dt = tfidf.fit_transform(headlines["lemmas"].map(str))
dt
```

输出：

```
<1103663x71921 sparse matrix of type '<class 'numpy.float64'>'
    with 5053610 stored elements in Compressed Sparse Row format>
```

节省了近25,000个维度，这是一个巨大的数字。在新闻标题中，对数据进行词形还原可能不会丢失任何信息。但在其他用例中，比如第11章讨论的那些，情况就完全不同了。

> 特征、维度与精确率/召回率

词形还原显著减少了词汇量。对于新闻标题，例如，时态并不重要。然而，在解读小说时，时态可能起着至关重要的作用。根据你的用例，你应该仔细思考哪些文本/NLP转换是有用的。

使用 `min_df` 和 `max_df` 减少特征维度也是一把双刃剑。移除不常见的特征可能对语料库有益，但如果你添加额外的文档，特征可能会变得太少。

在后面的章节中，我们将介绍精确率和召回率作为信息检索的质量指标。然后，我们可以通过观察这些指标的影响，来量化减少维度（通过NLP和向量化调优）和增加维度（例如，通过二元语法）的效果。

### 方案：限制词类型

使用之前生成的数据，我们可以限制自己只考虑名词、形容词和动词进行向量化，因为介词、动词变位等被认为承载的意义较少。这再次减少了词汇量：

```
tfidf = TfidfVectorizer(stop_words=stopwords)
dt = tfidf.fit_transform(headlines["nav"].map(str))
dt
```

输出：

```
<1103663x68426 sparse matrix of type '<class 'numpy.float64'>'
with 4889344 stored elements in Compressed Sparse Row format>
```

这里没有太多收益，这可能是因为标题主要包含名词、形容词和动词。但在你自己的项目中，情况可能完全不同。根据你分析的文本类型，限制词类型不仅会减少词汇量，还会大大降低噪声。最好先用一小部分语料库尝试，以避免因昂贵的语言分析而导致长时间等待。

### 方案：移除最常见单词

正如我们所学，移除高频词可以生成条目少得多的文档-词项矩阵。这在执行无监督学习时尤其有帮助，因为你通常对那些本来就常见的常见词不感兴趣。

为了移除更多噪声，我们现在将尝试消除最常见的英语单词。要小心，因为通常也会涉及一些可能承载重要含义的单词。有各种包含这些单词的列表；它们很容易在网上找到。Google的列表相当流行，可以直接在GitHub上获取。如果我们告诉Pandas这是一个没有列标题的CSV文件，Pandas可以直接读取该列表。然后我们将指示TfidfVectorizer使用该列表作为停用词：

```
top_10000 = pd.read_csv("https://raw.githubusercontent.com/first20hours/
google-10000-english/master/google-10000-english.txt", header=None)
tfidf = TfidfVectorizer(stop_words=set(top_10000.iloc[:,0].values))
dt = tfidf.fit_transform(headlines["nav"].map(str))
dt
```

输出：

```
<1103663x61630 sparse matrix of type '<class 'numpy.float64'>'
with 1298200 stored elements in Compressed Sparse Row format>
```

如你所见，矩阵现在少了350万个存储元素。词汇量从68,426个缩减到61,630个，减少了6,796个词，因此超过3,000个最常见的英语单词甚至没有在ABC新闻标题中使用过。

移除高频词是从数据集中移除噪声并专注于不常见词的绝佳方法。然而，你应该谨慎使用此方法，因为即使是高频词也有其含义，并且在你的文档语料库中可能具有特殊意义。我们建议额外但非排他性地进行此类分析。

### 方案：通过N-Grams添加上下文

到目前为止，我们只使用单个单词作为特征（我们文档向量的维度）作为向量化的基础。使用这种策略，我们丢失了大量的上下文信息。使用单个单词作为特征并不考虑单词出现的上下文。在后面的章节中，我们将学习如何使用复杂的模型（如词嵌入）来克服这一限制。在我们当前的例子中，我们将使用一种更简单的方法，并利用单词组合，即所谓的 *n-grams*。两个单词的组合称为 *bigrams*；三个单词的组合称为 *trigrams*。

幸运的是，`CountVectorizer` 和 `TfidfVectorizer` 有相应的选项。与我们之前几节试图减少词汇量相反，我们现在通过单词组合来增强词汇量。这样的组合有很多；它们的数量（以及词汇量）随着 *n* 的增加几乎呈指数增长。<sup>7</sup> 因此我们将谨慎行事，从二元语法开始：

```
tfidf = TfidfVectorizer(stop_words=stopwords, ngram_range=(1,2), min_df=2)
dt = tfidf.fit_transform(headlines["headline_text"])
print(dt.shape)
print(dt.data.nbytes)
tfidf = TfidfVectorizer(stop_words=stopwords, ngram_range=(1,3), min_df=2)
dt = tfidf.fit_transform(headlines["headline_text"])
print(dt.shape)
print(dt.data.nbytes)
```

输出：

<sup>7</sup> 如果所有单词组合都是可能的并且都会被使用，那么它将呈指数增长。但这种情况不太可能，因此维度是亚指数增长的。

(1103663, 559961)
67325400
(1103663, 747988)
72360104

将特征维度从95,600增加到2,335,132甚至5,339,558是相当痛苦的，尽管RAM大小增长不大。对于一些需要上下文特定信息（如情感分析）的任务，n-grams非常有用。不过，始终关注维度总是有用的。

将n-grams与语言特征和常见词结合也是可能的，并且可以显著减少词汇量：

```
tfidf = TfidfVectorizer(ngram_range=(1,2),
                       stop_words=set(top_10000.iloc[:,0].values))
dt = tfidf.fit_transform(headlines["nav"].map(str))
dt
```

输出：

```
<1103663x385857 sparse matrix of type '<class 'numpy.float64'>'
  with 1753239 stored elements in Compressed Sparse Row format>
与上面使用 min_df=2 的原始二元语法向量化相比，
  从 67,325,400 个维度只剩下 82,370 个维度
```

Scikit-learn提供了许多不同的向量化器。通常，从TfidfVectorizer开始是个好主意，因为它是最通用的之一。

## TfidfVectorizer的选项

TF-IDF甚至可以关闭，从而无缝回退到CountVectorizer。由于参数众多，找到完美的选项组合可能需要一些时间。

找到正确的特征集通常很繁琐，需要尝试TfidfVectorizer的（许多）参数，如 `min_df`、`max_df` 或通过NLP简化文本。在我们的工作中，我们通过将 `min_df` 设置为5，`max_df` 设置为0.7，获得了良好的经验。最终，这段时间投入是极好的，因为结果将严重依赖于正确的向量化。然而，没有万能药，这种特征工程在很大程度上取决于用例和向量的计划用途。

TF-IDF方法本身可以通过使用次正规词频或对结果向量进行归一化来改进。后者对于快速计算相似性很有用，我们将在本章后面演示其用法。前者主要对长文档感兴趣，以避免重复的单词获得过高的权重。

仔细考虑特征维度。在我们之前的例子中，我们使用了单个单词和二元语法作为特征。根据用例，这可能已经这已经足够了。这种方法对于词汇常见的文本（如新闻）效果很好。但通常你会遇到特殊词汇（例如科学出版物或给保险公司的信件），这将需要更复杂的特征工程。

**牢记维度数量。** 正如我们所看到的，使用像 `ngram_range` 这样的参数可能导致巨大的特征空间。除了内存使用问题，这还会因为过拟合而成为许多机器学习算法的问题。因此，在更改参数或向量化方法时，始终考虑特征维度的（增加）是个好主意。

## ABC 数据集中的句法相似性

相似性是机器学习和文本分析中最基本的概念之一。在本节中，我们将探讨在 ABC 数据集中查找相似文档的一些挑战性问题。

在上一节了解了可能的向量化方法后，我们现在将使用其中一种来计算相似性。我们将展示一个蓝图，说明如何从 CPU 和内存的角度高效地执行这些计算。由于我们处理的是大量数据，必须广泛使用 NumPy 库。

第一步，我们使用停用词和二元组对数据进行向量化：

```
### 语料库中存在 "test" 标题
stopwords.add("test")
tfidf = TfidfVectorizer(stop_words=stopwords, ngram_range=(1,2), min_df=2, norm='l2')
dt = tfidf.fit_transform(headlines["headline_text"])
```

现在我们已准备好将这些向量用于我们的蓝图。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_164_0.png)

## 蓝图：查找与虚构标题最相似的标题

假设我们想在数据中找到一个与我们记忆中（但只是模糊记得）的标题最匹配的标题。这很容易解决，因为我们只需对新文档进行向量化：

```
made_up = tfidf.transform(["australia and new zealand discuss optimal apple size"])
```

现在我们需要计算它与语料库中每个标题的余弦相似度。我们可以在循环中实现，但使用 scikit-learn 的 `cosine_similarity` 函数更简单：

```
sim = cosine_similarity(made_up, dt)
```

结果是一个“语料库中的标题数量” × 1 的矩阵，其中每个数字代表与语料库中某个文档的相似度。使用 `np.argmax` 可以得到最相似文档的索引：

```
headlines.iloc[np.argmax(sim)]
```

输出：

```
publish_date    2011-08-17 00:00:00
headline_text    new zealand apple imports
Name: 633392, dtype: object
```

最相似的标题中没有出现苹果的*尺寸*，也没有*澳大利亚*，但它确实与我们虚构的标题有某种相似性。

## 蓝图：在大型语料库中查找两个最相似的文档（困难得多）

处理包含大量文档的语料库时，你可能会经常被问到诸如“有重复吗？”或“这个之前提到过吗？”之类的问题。它们都归结为在语料库中查找最相似（甚至可能完全相同）的文档。我们将解释如何完成这项工作，并再次以 ABC 数据集为例。标题的数量将被证明是一个挑战。

你可能认为在语料库中查找最相似的文档就像计算所有文档之间的 `cosine_similarity` 一样简单。然而，这是不可能的，因为 1,103,663 × 1,103,663 = 1,218,072,017,569。超过一万亿个元素即使在最先进的计算机的内存中也放不下。完全有可能执行必要的矩阵乘法而无需等待很长时间。

显然，这个问题需要优化。由于文本分析经常需要处理大量文档，这是一个非常典型的挑战。通常，第一个优化是仔细查看所有需要的数字。我们可以很容易地观察到文档相似性关系是对称的且归一化的。

换句话说，我们只需要计算相似性矩阵的下三角元素（图 5-1）

![](img/2a74631bb6f3184c0f288fb668d3a3ca_166_0.png)

图 5-1. 相似性矩阵中需要计算的元素。只需要计算对角线以下的元素，因为它们的数量与对角线上镜像的元素相同。对角线元素都是 1。

这将元素数量减少到 1,103,663 × 1,103,662 / 2 = 609,035,456,953，可以通过循环迭代计算，只保留最相似的文档。然而，单独计算所有这些元素不是一个好选择，因为必要的 Python 循环（每次迭代只计算一个矩阵元素）会消耗大量 CPU 性能。

我们不是计算相似性矩阵的单个元素，而是将问题分成不同的块，通过从文档矩阵中取 10,000 个 TF-IDF 向量块，一次计算 10,000 × 10,000 的相似性子矩阵⁸。每个这样的矩阵包含 1 亿个相似度，仍然可以放入内存。当然，这会导致计算过多的元素，我们需要对 111 × 110 / 2 = 6,105 个子矩阵执行此操作（见图 5-2）。

从上一节我们知道，迭代计算大约需要 500 毫秒。这种方法的另一个优点是，利用数据局部性，我们有更大的机会让必要的矩阵元素已经在 CPU 缓存中。我们估计一切应该在大约 3,000 秒内运行，大约一小时。

8 我们选择 10,000 维，因为生成的矩阵可以保存在内存中（即使在中等硬件上使用大约 1 GB 也是可能的）。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_167_0.png)

图 5-2. 将矩阵划分为子矩阵，我们可以更容易地计算；问题被分成块（这里是 4 × 4），块内的白色和对角线元素被冗余计算。

我们能改进这个吗？是的，实际上可以再实现 10 倍的加速。这可以通过 TfidfVectorizer 的相应选项对 TF-IDF 向量进行归一化来实现。之后，相似度可以用 `np.dot` 计算：⁹

```
%%time
np.dot(dt[0:10000], np.transpose(dt[0:10000]))
```

输出：

```
CPU times: user 16.4 ms, sys: 0 ns, total: 16.4 ms
Wall time: 16 ms
<10000x10000 sparse matrix of type '<class 'numpy.float64'>'
with 1818931 stored elements in Compressed Sparse Row format>
```

在每次迭代中，我们保存最相似的文档及其相似度，并在迭代过程中调整它们。为了跳过相同的文档（或者更准确地说，具有相同文档向量的文档），我们只考虑相似度 < 0.9999。事实证明，对稀疏矩阵使用 < 关系效率极低，因为所有不存在的元素都被假定为 0。因此，我们必须发挥创造力，找到另一种方法：

```
%%time
batch = 10000
max_sim = 0.0
max_a = None
max_b = None
for a in range(0, dt.shape[0], batch):
    for b in range(0, a+batch, batch):
        print(a, b)
        r = np.dot(dt[a:a+batch], np.transpose(dt[b:b+batch]))
        # 通过将相同向量的相似度设置为 np.nan 来消除它们
        # np.nan 会被排序排除
        r[r > 0.9999] = np.nan
        sim = r.max()
        if sim > max_sim:
            # argmax 返回一个值，我们需要将其映射到两个维度
            (max_a, max_b) = np.unravel_index(np.argmax(r), r.shape)
            # 调整语料库中的偏移量（这是一个子矩阵）
            max_a += a
            max_b += b
            max_sim = sim
```

输出：

```
CPU times: user 6min 12s, sys: 2.11 s, total: 6min 14s
Wall time: 6min 12s
```

幸运的是，这并没有花太长时间！`max_a` 和 `max_b` 包含具有最大相似度的标题的索引（避免了相同的标题）。让我们看看结果：

```
print(headlines.iloc[max_a])
print(headlines.iloc[max_b])
```

输出：

```
publish_date                     2014-09-18 00:00:00
headline_text    vline fails to meet punctuality targets report
Name: 904965, dtype: object
publish_date                     2008-02-15 00:00:00
headline_text    vline fails to meet punctuality targets
Name: 364042, dtype: object
```

使用分块计算方法，我们仅在几分钟内就计算了近一万亿个相似度。结果是可解释的，因为我们找到了相似但不完全相同的文档。不同的日期表明这些绝对是不同的标题。

9 所有计算都可以通过使用特定于处理器的库来显著加速，例如，通过在 Anaconda 中订阅 Intel 频道。这将使用 AVX2、AVX-512 和类似指令，并使用并行化。MKL 和 OpenBlas 是线性代数库的良好候选者。

## 蓝图：寻找相关词汇

到目前为止，我们已经分析了文档之间的相似性。但语料库实际上蕴含着更多信息，特别是关于相关词汇的信息。在我们看来，如果两个词出现在相同的文档中，它们就是相关的。如果它们在文档中频繁共同出现，那么它们应该“更”相关。例如，考虑单词 *zealand*，它几乎总是与 *new* 一起出现；因此，这两个词是*相关的*。

我们不想使用文档-词项矩阵，而是想使用词项-文档矩阵，这只是它的转置形式。我们现在不再取行向量，而是取列向量。然而，我们需要重新向量化数据。假设两个词很少使用，并且它们恰好都在同一篇标题中出现过一次。那么它们的向量将是相同的，但这并不是我们想要的。例如，让我们想想一个名叫 *Zaphod Beeblebrox* 的人，他在两篇文章中被提及。我们的算法会给这些词分配 100% 的相关性分数。虽然这是正确的，但意义不大。因此，我们只考虑至少出现 1,000 次的词，以获得合理的统计显著性：

```python
tfidf_word = TfidfVectorizer(stop_words=stopwords, min_df=1000)
dt_word = tfidf_word.fit_transform(headlines["headline_text"])
```

词汇表相当小，我们可以直接计算余弦相似度。将行向量改为列向量，我们只需转置矩阵，使用 NumPy 方便的 `.T` 方法：

```python
r = cosine_similarity(dt_word.T, dt_word.T)
np.fill_diagonal(r, 0)
```

要找到最大的条目，最简单的方法是将其转换为一维数组，通过 `np.argsort` 获取排序元素的索引，并恢复原始索引以进行词汇表查找：

```python
voc = tfidf_word.get_feature_names()
size = r.shape[0] # 二次方
for index in np.argsort(r.flatten())[::-1][0:40]:
    a = int(index/size)
    b = index%size
    if a > b:  # 避免重复
        print("%s" related to "%s"' % (voc[a], voc[b]))
```

输出：

```
"sri" related to "lanka"
"hour" related to "country"
"seekers" related to "asylum"
"springs" related to "alice"
"pleads" related to "guilty"
"hill" related to "broken"
"trump" related to "donald"
"violence" related to "domestic"
"climate" related to "change"
"driving" related to "drink"
"care" related to "aged"
"gold" related to "coast"
"royal" related to "commission"
"mental" related to "health"
"wind" related to "farm"
"flu" related to "bird"
"murray" related to "darling"
"world" related to "cup"
"hour" related to "2014"
"north" related to "korea"
```

这些结果很容易解释。对于像 *climate change* 这样的词组，我们恢复了常见的二元组。另一方面，我们也可以看到在标题中不相邻出现的相关词，比如 *drink* 和 *driving*。通过使用转置的文档-词项矩阵，我们执行了一种*共现分析*。

### 改进相似度度量

使用 n-gram、特定词性或组合来寻找最相似的文档会改变结果吗？

具有高相似度且发布时间大致相同的文档可能描述的是同一个事件。找到一种方法从相似度中移除这些文档，或者——反过来——专注于这些事件以检测新闻重复。

## 长时间运行程序（如句法相似性）的技巧

以下是一些针对长时间运行程序的效率技巧：

- *在等待太久之前进行基准测试*

在对整个数据集进行计算之前，运行单个计算并推断整个算法将运行多长时间以及需要多少内存通常很有用。你绝对应该尝试理解运行时间和内存如何随复杂度增加而增长（线性、多项式、指数）。否则，你可能不得不等待很长时间，然后发现几个小时（甚至几天）后只完成了 10% 的进度，内存就耗尽了。

- *尝试将问题分解成更小的部分*

将问题分解成更小的块在这里可以极大地帮助。正如我们在新闻语料库中最相似文档中看到的，这只需要大约 20 分钟运行，并且没有使用显著的内存。与朴素方法相比，我们会在相当长的运行时间后发现 RAM 不够用。此外，通过将问题分解成部分，你可以利用多核架构，甚至将问题分布到许多计算机上。

## 总结与结论

在本节中，我们为向量化和句法相似性准备了蓝图。几乎所有涉及文本的机器学习项目（如分类、主题建模和情感检测）在其最基础层面都需要文档向量。

事实证明，特征工程是使用这些复杂的机器学习算法实现卓越性能的最强大杠杆之一。因此，尝试不同的向量化器、调整其参数并观察生成的特征空间是一个极好的想法。确实有很多可能性，而且理由充分：尽管优化这需要一些时间，但通常是非常值得的，因为分析流程后续步骤的结果将受益匪浅。

本章中使用的相似度度量只是文档相似度的一个例子。对于更复杂的需求，有更复杂的相似度算法，你将在后续章节中学习到。

寻找相似文档是信息检索中的一个众所周知的问题。有更复杂的评分方法，例如 BM25。如果你想要一个可扩展的解决方案，非常流行的 Apache Lucene 库（它是 Apache Solr 和 Elasticsearch 等搜索引擎的基础）利用了这一点，并在生产场景中用于处理非常大的文档集合。

在接下来的章节中，我们将经常重新审视相似性。我们将探讨整合词汇语义和文档语义，并利用迁移学习来利用在超大文档语料库上预训练的语言模型，以实现最先进的性能。

## 第 6 章
## 文本分类算法

互联网通常被称为伟大的赋能者：它让我们能够借助在线工具和平台在日常生活中完成很多事情。另一方面，它也可能是信息过载和无尽搜索的来源。无论是与同事、客户、合作伙伴还是供应商沟通，电子邮件和其他消息工具都是我们日常工作生活中不可或缺的一部分。品牌通过 Facebook 和 Twitter 等社交媒体渠道与客户互动，并获得关于其产品的宝贵反馈。软件开发人员和产品经理使用 Trello 等工单应用程序进行沟通，以跟踪开发任务，而开源社区则使用 GitHub Issues 和 Bugzilla 来跟踪需要修复的软件错误或需要添加的新功能。

虽然这些工具对于完成工作很有用，但它们也可能变得令人不知所措，并迅速变成信息的洪流。许多电子邮件包含促销内容、垃圾邮件和营销通讯，这些通常会分散注意力。同样，软件开发人员很容易被大量的错误报告和功能请求所淹没，从而降低他们的生产力。为了充分利用这些工具，我们还必须使用技术来对更重要的信息与不太相关的内容进行分类、过滤和优先级排序，而文本分类就是可以帮助我们实现这一目标的技术之一。

最常见的例子是电子邮件提供商提供的垃圾邮件检测。在这个文本分类应用中，每封传入的电子邮件都会被分析，以确定它是否包含有意义且有用的内容，或者不相关且无用的信息。这使得电子邮件应用程序能够只显示相关且重要的电子邮件，并过滤掉大量不太有用的信息。另一个应用是对传入的客户服务请求或软件错误报告进行分类。如果我们能够将它们分类并分配给合适的人员或部门，那么它们将得到更快的解决。文本分类有许多应用，

在本章中，我们将开发一个可应用于多个领域的蓝图。

## 你将学到什么以及我们将构建什么

在本章中，我们将使用监督学习技术构建一个文本分类的蓝图。我们将使用一个包含软件应用程序错误报告的数据集，并利用该蓝图来预测这些错误的优先级以及特定错误所属的具体模块。学习完本章后，你将了解如何应用监督学习技术、将数据划分为训练集和测试集、使用准确率指标验证模型性能，以及应用交叉验证技术。你还将了解不同类型的文本分类，例如二分类和多分类。

## 介绍 Java 开发工具错误数据集

软件技术产品通常很复杂，由多个相互交互的组件组成。例如，假设你是一个开发播客播放 Android 应用程序的团队成员。除了播放器本身，可能还有单独的组件，如库管理器、搜索和发现等。如果用户报告他们无法播放任何播客，那么重要的是要认识到这是一个需要立即关注的关键错误。另一个用户可能会报告他们喜欢的播客没有显示的问题。这可能不那么关键，但重要的是要确定这是否需要由库管理器团队处理，或者实际上是否是搜索和发现团队的问题。为了确保快速响应时间，准确地对问题进行分类并将其分配给正确的团队非常重要。错误是任何软件产品的不可避免的一部分，但快速响应将确保客户满意并继续使用你的产品。

在本章中，我们将使用蓝图来对 Java 开发工具（JDT）开源项目开发过程中提出的错误和问题进行分类。JDT 项目是 Eclipse 基金会的一部分，该基金会开发 Eclipse 集成开发环境（IDE）。JDT 提供了软件开发人员在 Eclipse IDE 中使用 Java 编写代码所需的所有功能。JDT 的用户使用错误跟踪软件 Bugzilla 报告错误和跟踪问题。Bugzilla 也被其他开源项目使用，如 Firefox 和 Eclipse 平台。包含所有这些项目错误的数据集可以在 GitHub 上找到，我们将使用 JDT 项目的错误数据集。

以下部分加载一个包含 JDT 错误数据集的 CSV 文件。该数据集包含 45,296 个错误以及每个错误的一些可用特征。我们打印出错误报告中所有特征的列表，并更详细地查看其中一些，以了解错误报告的样子：

```python
df = pd.read_csv('eclipse_jdt.csv')
print(df.columns)
df[['Issue_id','Priority','Component','Title','Description']].sample(2)
```

输出：

```
Index(['Issue_id', 'Priority', 'Component', 'Duplicated_issue', 'Title',
       'Description', 'Status', 'Resolution', 'Version', 'Created_time',
       'Resolved_time'],
      dtype='object')
```

| | Issue_id | Priority | Component | Title | Description |
|---|---|---|---|---|---|
| 38438 | 239715 | P3 | UI | No property tester for TestCaseElement for property projectNature | I20080613-2000; ; Not sure if this belongs to JDT/Debug or Platform/Debug.; ; I saw this error message several times today in my error log but Im not yet sure how to reproduce it.; ; -- Error Deta... |
| 44129 | 395007 | P3 | UI | [package explorer] Refresh action not available on Java package folders | M3.; ; F5 (Refresh) is available as a context menu entry for ordinary source folders but not for Java package folders in the e4 Java Package explorer.; ; Please restore the 3.x functionality. |

根据上表中显示的详细信息，我们可以看到每个错误报告包含以下重要特征：

*Issue_id*
用于跟踪错误的主键。

*Priority*
从 P1（最关键）到 P5（最不关键）不等，定义了错误的严重程度（一个分类字段）。

*Component*
指错误发生的具体项目架构部分。这可能是 UI、APT 等（一个分类字段）。

*Title*
这是用户输入的简短摘要，简要描述错误（一个全文字段）。

*Description*
这是对产生错误的软件行为及其对使用影响的更详细描述（一个全文字段）。

在创建错误报告时，用户遵循 JDT Bugzilla 网站上提到的指南。这描述了用户在提出错误时需要提供哪些信息，以便开发人员能够快速找到解决方案。该网站还包括帮助用户确定特定错误应给予何种优先级的指南。我们的蓝图将使用这些错误报告来开发一个监督学习算法，该算法可用于自动为未来提出的任何错误分配优先级。

在上一节中，我们对数据集和每个错误报告的各种特征有了高层次的理解。现在让我们更详细地探索单个错误报告。我们随机抽取一个错误（你可以为 `random_state` 选择不同的值以查看不同的错误）并转置结果，以便可以更详细地显示结果。如果不转置，Description 特征将以截断的方式显示，而现在我们可以看到所有内容：

```python
df.sample(1).T
```

输出：

| | 11811 |
|---|---|
| **Issue_id** | 33113 |
| **Priority** | P3 |
| **Component** | Debug |
| **Title** | Evaluating for loop suspends in URLClassLoader |
| **Description** | Debug to a breakpoint in some HelloWorld program. In the DisplayView; highlight and ; Display the following code snippet:; ; for (int i = 0; i < 10; i++) {}; System.out.println(i);; }; Instead of just reporting No explicit return value; the debugger suspends in the ; URLClassLoader; apparently trying to load the class int. You have hit Resume several ; more times before the evaluation completes. The DebugView does not indicate why it ; has stopped (the thread is just labeled Evaluating). This behavior does not happen if ; you turn off the Suspend on uncaught exceptions preference. |
| **Status** | VERIFIED |
| **Resolution** | FIXED |
| **Version** | 2.1 |
| **Created_time** | 2003-02-25 15:40:00 -0500 |
| **Resolved_time** | 2003-03-05 17:11:17 -0500 |

从上表中我们可以看到，这个错误是在 Debug 组件中提出的，程序在评估 for 循环时会崩溃。我们还可以看到用户分配了中等优先级（P3），并且这个错误在一周内就修复了。我们可以看到这个错误的报告者遵循了指南，并提供了大量信息，这些信息也有助于软件开发人员理解和识别问题并提供修复方案。大多数软件用户都知道，他们提供的信息越多，开发人员就越容易理解问题并提供修复方案。因此，我们可以假设大多数错误报告包含足够的信息，让我们可以创建一个监督学习模型。

输出图描述了不同优先级错误报告的分布。我们可以看到大多数错误被分配了 P3 级别。虽然这可能是因为 Bugzilla 将 P3 作为默认选项，但这更可能反映了用户为其错误报告选择中等级别的自然倾向。他们认为该错误没有高优先级（P1），同时又不想因为选择 P5 而导致他们的错误完全不被查看。这反映在许多现实世界的现象中，通常被称为正态分布，其中许多观察值集中在中心或均值附近，而两端的观察值较少。这也可以可视化为钟形曲线。

```python
df['Priority'].value_counts().sort_index().plot(kind='bar')
```

输出：

![](img/2a74631bb6f3184c0f288fb668d3a3ca_176_0.png)

优先级为 P3 的错误数量与其他优先级之间的巨大差异是构建监督学习模型的一个问题，被称为*类别不平衡*。因为 P3 类别的观察值数量比其他类别高出一个数量级，文本分类算法将比其他优先级（P1、P2、P4 和 P5）拥有更多关于 P3 错误的信息。我们将在蓝图的后面部分看到优先级特征的类别不平衡如何影响我们的解决方案，并尝试克服它。这类似于人类学习。如果你看到更多某种结果的例子，你就会“预测”更多相同的结果。

在下面的代码片段中，我们可以看到针对 JDT 每个组件报告了多少错误。UI 和 Core 组件的错误数量远多于 Doc 或 APT 组件。这是预料之中的，因为软件系统的某些组件比其他组件更大、更重要。例如，Doc 组件由软件的文档部分组成，供软件开发人员了解功能，但可能不是一个工作组件。另一方面，Core组件是JDT的一个重要功能组件，因此被分配了更多的缺陷：

```
df['Component'].value_counts()
```

输出：

```
UI       17479
Core     13669
Debug     7542
Text      5901
APT        406
Doc        299
Name: Component, dtype: int64
```

## 蓝图：构建文本分类系统

我们将采用循序渐进的方法来构建一个文本分类系统，然后将所有这些步骤整合起来，呈现一个统一的蓝图。这个*文本分类*系统属于更广泛的*监督学习*模型类别。*监督学习*是指机器学习算法的一个领域，它使用带标签的数据点作为训练数据来学习自变量与目标变量之间的关系。学习这种关系的过程也被称为*训练机器学习模型*。如果目标变量是连续的数值变量，如距离、销售单位或交易金额，我们将训练一个*回归*模型。然而，在我们的案例中，目标变量（优先级）是一个分类变量，如优先级或组件，我们将选择*分类*方法来训练一个监督学习模型。该模型将使用自变量，如标题或描述，来预测缺陷的优先级或组件。监督机器学习方法旨在学习从输入到输出变量的映射函数，其数学定义如下：

$$y = f(X)$$

在上述方程中，$y$是输出或目标变量，$f$是映射函数，$X$是输入变量或变量集。

由于我们使用的是包含带标签目标变量的数据，这被称为*监督学习*。图6-1说明了监督学习模型的工作流程。该工作流程有两个阶段：训练阶段和预测阶段。训练阶段从包含训练观测值（可以是文本数据，如缺陷报告）和相关标签（我们想要预测的内容，如优先级或软件组件）的训练数据开始。虽然训练观测值的许多特征可以直接使用，但这本身可能不足以学习映射函数，我们希望添加领域知识以帮助模型更好地理解关系。例如，我们可以添加一个特征，显示缺陷是在星期几报告的，因为如果缺陷在一周的早期报告，它们可能更快被修复。这一步被称为*特征工程*，其结果是每个文档的一组*特征向量*。监督学习模型的训练步骤接受特征向量及其相关标签作为输入，并尝试学习映射函数。在训练步骤结束时，我们得到了映射函数，也称为训练好的模型，可用于生成预测。

在预测阶段，模型接收一个新的输入观测值（例如，一个缺陷报告），并以与训练阶段相同的方式转换文档以生成特征向量。新的特征向量被输入到训练好的模型中以生成预测（例如，缺陷优先级）。通过这种方式，我们实现了预测标签的自动化方法。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_178_0.png)

图6-1. 用于分类的监督学习算法工作流程。

文本分类是监督学习算法的一个例子，我们使用文本数据和NLP技术（如文本向量化）将分类目标变量分配给给定文档。分类算法可以分为以下几类：

- **二元分类**：这实际上是多类分类的一个特例，其中观测值可以是两个值（二元）中的任何一个。例如，给定的电子邮件可以被标记为垃圾邮件或非垃圾邮件。但每个观测值只有一个标签。
- **多类分类**：在这类分类算法中，每个观测值与一个标签相关联。例如，一个缺陷报告可以有一个来自五个类别P1、P2、P3、P4或P5中的单一优先级值。同样，当试图识别缺陷报告所在的软件组件时，每个缺陷可以属于六个类别（UI、Core、Debug、Text、APT或Doc）之一。
- **多标签分类**：在这类分类算法中，每个观测值可以被分配多个标签。例如，一篇新闻文章可以被标记多个标签，如安全、科技和区块链。有多种策略可用于解决多标签分类问题，包括使用多个二元分类模型来生成最终结果，但我们的蓝图中不会涵盖这一点。

### 步骤1：数据准备

在开始构建文本分类模型之前，我们必须执行一些必要的预处理步骤来清理数据，并将其格式化为适合应用机器学习算法的形式。由于我们的目标是根据缺陷报告的标题和描述来识别其优先级，我们只选择与文本分类模型相关的列。我们还使用dropna函数移除任何包含空值的行。最后，我们合并标题和描述列以创建单个文本值，并应用第4章的文本清理蓝图来移除特殊字符。移除特殊字符后，我们过滤掉那些文本字段少于50个字符的观测值。这些缺陷报告没有正确填写，包含的问题描述非常少，对训练模型没有帮助：

```
df = df[['Title','Description','Priority']]
df = df.dropna()
df['text'] = df['Title'] + ' ' + df['Description']
df = df.drop(columns=['Title','Description'])
df.columns
```

输出：
Index(['Priority', 'text'], dtype='object')

然后：

```
df['text'] = df['text'].apply(clean)
df = df[df['text'].str.len() > 50]
df.sample(2)
```

输出：

| Priority | text |
|---|---|
| 28311 P3 | Need to re-run APT on anti-dependencies when files are generated If a generated file satisfies a missing type in another file we should rerun APT on the file which would be fixed by the new type. Currently java compilation does the correct thing but APT does not. Need to keep track of files with missing types and recompile at the end of the round if new types are generated. For good perf need to track the names and only compile those missing types that were generated |
| 25026 P2 | Externalize String wizard: usability improvements M6 Test pass Since most of the Java developers will not be faces with the Eclipses mode I would move the check box down to the area of the Accesor class. Furthermore the wizard shouldnt provide the option if org.eclipse.osgi.util.NLS isnt present in the workspace. This will avoid that normal Java developers are faces with the option at all |

从前面两个缺陷报告的文本特征摘要中，我们可以看到我们的清理步骤已经移除了许多特殊字符；我们仍然保留了许多构成描述部分的代码结构和语句。这是模型可以用来理解缺陷的有用信息，并将影响它是否属于更高优先级。

## 步骤2：训练-测试集划分

在训练监督学习模型的过程中，我们试图学习一个最接近现实世界行为的函数。我们使用训练数据中可用的信息来学习这个函数。之后，评估我们学习到的函数与现实世界的接近程度非常重要，我们将整个数据划分为训练集和测试集来实现这一点。我们通常使用百分比来划分数据，较大的份额分配给训练集。例如，如果我们有一个包含100个观测值的数据集，并应用80-20的训练-测试集划分比例，那么80个观测值将成为训练集的一部分，20个观测值将成为测试集的一部分。模型现在在训练集上进行训练，仅使用这80个观测值来学习函数。我们将使用20个观测值的测试集来评估学习到的函数。图6-2展示了这一点。

在训练阶段：

$$y_{train} = F(X_{train})$$

在评估阶段：

$$y_{prediction} = F(X_{test})$$

![](img/2a74631bb6f3184c0f288fb668d3a3ca_181_0.png)

图 6-2. 按 80-20 比例进行的训练-测试划分。

模型仅在训练划分的 80 个观测值上进行过学习，现在将学习到的函数应用于完全独立且未见过的测试划分以生成预测。我们知道测试划分中目标变量的真实值，将这些真实值与预测值进行比较，将为我们提供一个关于学习函数性能及其与现实世界行为接近程度的真实度量：

$$accuracy = error\_metric(y_{prediction}, y_{true})$$

在测试划分上评估学习到的模型，可以为文本分类模型的误差提供一个无偏估计，因为测试划分中的观测值是从训练观测值中随机抽样得到的，并且不参与学习过程。测试划分将在模型评估阶段使用，并且有多种指标可用于衡量此误差，这将在第 163 页的“步骤 4：模型评估”中讨论。

我们使用 `sklearn.model_selection.train_test_split` 函数来实现训练-测试划分，并为 `test_size` 参数提供 0.2（表示将我们数据的 20% 作为测试划分）。此外，我们还必须指定我们的自变量和因变量，该函数返回给我们一个包含四个元素的列表；前两个元素是划分为训练集和测试集的自变量，接下来的两个元素是因变量的划分。该函数的一个重要参数是 `random_state`。这个数字影响行的抽样方式，因此决定了哪些观测值集合进入训练划分，哪些进入测试划分。如果你提供不同的数字，80-20 的划分比例将保持不变，但不同的观测值集合将被选入训练集和测试集。重要的是要记住，为了重现相同的结果，你必须选择相同的 `random_state` 值。例如，如果你想检查在添加一个新的自变量后模型会发生什么变化，你必须能够比较添加新变量前后的准确性。因此，你必须使用相同的 random_state，以便确定是否发生了变化。最后一个需要注意的参数是 stratify，它确保目标变量的分布在训练集和测试集中得以保持。如果未保持这一点，那么训练集中某个类别的观测值数量可能远高于其他类别，这不能反映训练数据中的真实分布，并导致模型学习到一个不切实际的函数：

```
X_train, X_test, Y_train, Y_test = train_test_split(df['text'],
    df['Priority'],
    test_size=0.2,
    random_state=42,
    stratify=df['Priority'])

print('Size of Training Data ', X_train.shape[0])
print('Size of Test Data ', X_test.shape[0])
```

Out:
Size of Training Data  36024
Size of Test Data  9006

## 步骤 3：训练机器学习模型

我们创建文本分类蓝图的下一步是使用合适的算法训练一个监督机器学习模型。SVM 是处理文本分类时常用的流行算法之一，我们将首先介绍该方法，然后说明为什么它非常适合我们的任务。

考虑 X-Y 平面上的一组点，每个点属于两个类别之一：叉号或圆圈，如图 6-3 所示。SVM 的工作原理是选择一条能清晰分隔两个类别的直线。当然，可能存在多条这样的线（由虚线选项表示），算法会选择能提供最大间隔的那条线，这个间隔位于最近的叉号点和圆圈点之间（用方框标出）。这些最近的叉号点和圆圈点被称为支持向量。在图示中，我们能够找到一个清晰分隔叉号点和圆圈点的超平面，但在现实中，可能很难实现这一点。例如，可能有几个圆圈点位于最左侧，这样就无法生成一个超平面。算法通过容忍参数 `tol` 来处理这种情况，该参数允许一定的灵活性，并在决定超平面时接受以误分类点形式出现的误差。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_183_0.png)

图 6-3. 一个简单的二维分类示例中的超平面和支持向量。

在运行 SVM 模型之前，我们必须以算法可用的合适格式准备我们的文本数据。这意味着我们必须找到一种以数字格式表示文本数据的方法。最简单的方法是计算每个单词在错误报告中出现的次数，并将所有单词的计数组合起来，为每个观测值创建一个数字表示。这种技术的缺点是，常见单词的计数值会很大，可能被误认为是重要特征，而实际上并非如此。因此，我们使用首选的选项，即使用词频-逆文档频率（TF-IDF）向量化来表示文本，这在第 5 章中有更详细的解释：

```
tfidf = TfidfVectorizer(min_df = 10, ngram_range=(1,2), stop_words="english")
X_train_tf = tfidf.fit_transform(X_train)
```

上一步执行的 TF-IDF 向量化会产生一个稀疏矩阵。在处理文本数据时，SVM 算法更受青睐，因为它比随机森林等其他算法更适合处理稀疏数据。它们也更适合处理纯数字的输入特征（如我们的情况），而其他算法则能够处理数字和分类输入特征的混合。对于我们的文本分类模型，我们将使用 scikit-learn 库提供的 `sklearn.svm.LinearSVC` 模块。SVM 实际上可以用不同的核函数初始化，对于文本数据，推荐使用线性核，因为存在大量可以被认为是线性可分的特征。它也更快，因为需要优化的参数更少。scikit-learn 包提供了线性 SVM 的不同实现，如果你感兴趣，可以学习它们之间的区别，如第 163 页的“SVC 与 LinearSVC 与 SGDClassifier”所述。

在下面的代码中，我们用特定的 `random_state` 初始化模型，并指定一个 0.00001 的容忍值。这些参数特定于我们使用的模型类型，我们将在本章后面展示如何为这些参数找到最优值。现在我们先指定一些默认值，然后调用 `fit` 方法，确保使用我们在上一步创建的向量化自变量：

```
model1 = LinearSVC(random_state=0, tol=1e-5)
model1.fit(X_train_tf, Y_train)
```

Out:

```
LinearSVC(C=1.0, class_weight=None, dual=True, fit_intercept=True,
          intercept_scaling=1, loss='squared_hinge', max_iter=1000,
          multi_class='ovr', penalty='l2', random_state=0, tol=1e-05,
          verbose=0)
```

执行上述代码后，我们使用训练数据拟合了一个模型，结果显示了生成模型的各种参数。其中大部分是默认值，因为我们只指定了 `random_state` 和容忍值。

### SVC 与 LinearSVC 与 SGDClassifier

`sklearn.svm.SVC` 是 scikit-learn 提供的支持向量机算法的通用实现。它可以用于构建具有不同核函数的模型，包括线性核、多项式核和径向基函数核。`sklearn.svm.LinearSVC` 是线性 SVM 的一个特定实现。理想情况下，它应该产生与使用线性核的 SVC 相同的结果。然而，关键区别在于 LinearSVC 使用 `liblinear` 实现，而 SVC 基于 `libsvm` 实现。两者都是流行的 C++ 开源库，实现了 SVM 算法，但使用不同的方法。LinearSVC 速度更快，而 SVC 更通用，支持多种核函数。`sklearn.linear_model.SGDClassifier` 实际上是一种称为*随机梯度下降*（SGD）的优化算法，用于优化给定的目标函数。当我们指定 SGDClassifier 的损失函数为“hinge”时，这等同于一个线性 SVM，并且应该得到相同的结果。同样，方法不同，因此结果可能不完全相同。总结一下，所有三种方法都可以用于实现具有线性核的 SVM，但 LinearSVC 通常是最快的，而其他两种方法更通用。

## 步骤 4：模型评估

我们现在有一个模型，可以用来预测测试划分中所有观测值的目标变量。对于这些观测值，我们也知道真实的目标变量，因此我们可以计算模型的性能。有许多可用于量化模型准确性的指标有很多，本节将介绍其中三种。

验证文本分类模型最简单的方法是准确率：模型预测正确的数量与总观测数之比。其数学表达式如下：

$$Accuracy = \frac{Number\ of\ correct\ predictions}{Total\ number\ of\ predictions\ made}$$

为衡量模型的准确率，我们使用训练好的模型生成预测值，并与真实值进行比较。要生成预测值，必须对自变量的测试集应用相同的向量化处理，然后调用训练模型的 `predict` 方法。获得预测值后，我们可以使用下面所示的 `accuracy_score` 方法，该方法通过比较测试集的真实值和模型预测值自动生成该指标：

```
X_test_tf = tfidf.transform(X_test)

Y_pred = model1.predict(X_test_tf)
print ('Accuracy Score - ', accuracy_score(Y_test, Y_pred))
```

输出：
Accuracy Score - 0.8748612036420165

如您所见，我们取得了87.5%的高准确率，这表明我们拥有一个能够准确预测缺陷优先级的良好模型。请注意，如果您使用不同的 `random_state` 初始化模型，可能不会得到完全相同的分数，但结果会相似。将训练模型的性能与基于简单经验法则或业务知识的简单基线方法进行比较始终是一个好主意。目的是检查训练模型是否优于基线，从而增加价值。我们可以使用 `sklearn.svm.DummyClassifier` 模块，它提供了简单的策略，如 `most_frequent`（基线模型总是预测频率最高的类别）或 `stratified`（生成符合训练数据分布的预测）：

```
clf = DummyClassifier(strategy='most_frequent')
clf.fit(X_train, Y_train)
Y_pred_baseline = clf.predict(X_test)
print ('Accuracy Score - ', accuracy_score(Y_test, Y_pred_baseline))
```

输出：
Accuracy Score - 0.8769709082833667

我们可以清楚地看到，我们的训练模型没有增加任何价值，因为它的表现与总是选择P3类别的基线一样好。另一个我们必须深入调查的方面是模型在不同优先级上的表现如何。它在预测P1还是P5优先级时表现更好？为了分析这一点，我们可以使用另一种称为 *混淆矩阵* 的评估工具。混淆矩阵是一个网格，它将所有分类观测的预测值与实际值进行比较。混淆矩阵最常见的表示形式是针对只有两个标签的二元分类问题。

我们可以通过将一个类别视为P3，其他所有类别视为另一类，来修改我们的多分类问题以适应这种表示。让我们看一下图6-4，这是一个预测特定缺陷是否为P3优先级的混淆矩阵示例表示。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_186_0.png)

行表示预测值，列表示实际值。矩阵中的每个单元格是落入该单元格的观测计数：

*真正例*
预测为正且实际为正的观测计数。

*真负例*
预测为负且实际为负的观测计数。

*假正例*
预测为正但实际为负的观测计数。

*假负例*
预测为负但实际为正的观测计数。

基于此列表，我们可以使用以下公式自动推导出准确率度量：

$$Accuracy = \frac{(True\ Positive \ + \ True\ Negative)}{(True\ Positive \ + \ True\ Negative \ + \ False\ Positive \ + \ False\ Negative)}$$

这不过是所有正确预测与总预测数之比。

## 精确率与召回率

使用混淆矩阵的真正价值在于其他度量，如精确率和召回率，它们让我们更深入地了解模型在不同类别上的表现。

以正类（P3）为例，考虑精确率：

$$Precision = \frac{True\ Positive}{(True\ Positive \ + \ False\ Positive)}$$

该指标告诉我们预测为正的样本中有多少比例实际上是正的，或者说我们的模型在预测正类时有多准确。如果我们想确保正预测的准确性，那么这就是我们必须最大化的指标。例如，如果我们将电子邮件分类为垃圾邮件（正类），那么我们必须准确；否则，一封好的邮件可能会被意外地发送到垃圾邮件文件夹。

另一个从混淆矩阵导出的指标是召回率：

$$Recall = \frac{True\ Positive}{(True\ Positive \ + \ False\ Negative)}$$

该指标告诉我们实际的正样本中有多少比例被我们的模型识别出来。高召回率意味着我们的模型能够捕获现实中大多数的正分类。当未能识别出正例的成本非常高时，这一点尤其重要，例如，如果病人患有癌症但我们的模型未能识别出来。

从前面的讨论中，我们可以得出结论，精确率和召回率都是重要的指标，具体取决于模型的应用场景。*F1分数* 是一个将这两个度量创建为调和平均值的指标，也可用作评估模型整体准确性的代理指标：

$$F1\ Score = \frac{2\ *\ (Precision\ *\ Recall)}{(Precision\ +\ Recall)}$$

现在我们已经对混淆矩阵有了理解，让我们回到我们的蓝图，添加评估训练模型混淆矩阵的步骤。请注意，前面的表示被简化为二元分类，而我们的模型实际上是一个多分类问题，因此混淆矩阵将相应地改变。例如，我们的模型的混淆矩阵可以使用 `confusion_matrix` 函数生成，如下所示：

```
Y_pred = model1.predict(X_test_tf)
confusion_matrix(Y_test, Y_pred)
```

输出：

```
array([[  17,    6,  195,    5,    0],
       [   7,   14,  579,    7,    0],
       [  21,   43, 7821,   13,    0],
       [   0,    7,  194,   27,    0],
       [   0,    0,   50,    0,    0]])
```

这也可以通过使用 `plot_confusion_matrix` 函数以热图的形式可视化，如下所示：

```
plot_confusion_matrix(model1,X_test_tf,
                     Y_test, values_format='d',
                     cmap=plt.cm.Blues)
plt.show()
```

![](img/2a74631bb6f3184c0f288fb668d3a3ca_188_0.png)

我们可以使用与前面描述的相同方法为每个类别定义精确率和召回率，但现在将包括被错误分类到其他类别的观测计数。

例如，类别P3的精确率可以计算为正确预测的P3值（7,821）与所有预测的P3值（195 + 579 + 7,821 + 194 + 50）之比，结果如下：

*精确率 (P3) = 7,821 / 8,839 = 0.88*

类似地，P3的召回率可以计算为正确预测的P3值与所有实际P3值（21 + 43 + 7,821 + 13 + 0）之比，结果如下：

*召回率 (P3) = 7,821 / 7,898 = 0.99*

直接确定这些度量的更简单方法是使用scikit-learn中的 `classification_report` 函数，它会自动为我们计算这些值：

```
print(classification_report(Y_test, Y_pred))
```

输出：

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| P1 | 0.38 | 0.08 | 0.13 | 223 |
| P2 | 0.20 | 0.02 | 0.04 | 607 |
| P3 | 0.88 | 0.99 | 0.93 | 7898 |
| P4 | 0.52 | 0.12 | 0.19 | 228 |
| P5 | 0.00 | 0.00 | 0.00 | 50 |
| accuracy | | | 0.87 | 9006 |
| macro avg | 0.40 | 0.24 | 0.26 | 9006 |
| weighted avg | 0.81 | 0.87 | 0.83 | 9006 |

根据我们的计算和前面的分类报告，一个问题变得非常明显：虽然P3类别的召回率和精确率值相当高，但其他类别的这些值很低，有些情况下甚至为0（P5）。模型的整体准确率为88%，但如果我们硬编码预测结果始终为P3，那么在88%的情况下也会是正确的。这清楚地表明，我们的模型没有学到太多有意义的东西，而仅仅是在预测多数类别。这突显了一个事实：在模型评估期间，我们必须分析多个指标，而不能仅仅依赖准确率。

## 类别不平衡

模型表现如此的原因是我们在前面观察到的优先级类别中的 *类别不平衡*。虽然有近36,000个缺陷的优先级为P3，但其他优先级类别的缺陷数量仅约4,000个。

甚至在其他情况下更少。这意味着当我们训练模型时，它能够单独学习P3类别的特征。

有几种技术可以用来解决类别不平衡问题。它们属于上采样和下采样两大类技术。上采样技术指的是用于人为增加少数类别（在我们的例子中是非P3类别）观测数量的方法。这些技术可以从简单地添加多个副本到使用SMOTE¹等方法生成新观测值不等。下采样技术指的是用于减少多数类别（在我们的例子中是P3）观测数量的方法。我们将选择随机下采样P3类别，使其观测数量与其他类别相似：

```python
### Filter bug reports with priority P3 and sample 4000 rows from it
df_sampleP3 = df[df['Priority'] == 'P3'].sample(n=4000)

### Create a separate DataFrame containing all other bug reports
df_sampleRest = df[df['Priority'] != 'P3']

### Concatenate the two DataFrame to create the new balanced bug reports dataset
df_balanced = pd.concat([df_sampleRest, df_sampleP3])

### Check the status of the class imbalance
df_balanced['Priority'].value_counts()
```

输出：

```
P3    4000
P2    3036
P4    1138
P1    1117
P5     252
Name: Priority, dtype: int64
```

请注意，在执行下采样时，我们正在丢失信息，这通常不是一个好主意。然而，每当我们遇到类别不平衡问题时，这会阻碍我们的模型学习到正确的信息。我们尝试通过使用上采样和下采样技术来克服这个问题，但这总是涉及到数据质量方面的妥协。虽然我们选择了一种简单的方法，但请参阅以下侧边栏，了解处理这种情况的各种方法。

¹ Nitesh Chawla 等人。"Synthetic Minority Over-Sampling Technique." *Journal of Artificial Intelligence Research* 16 (June 2002). https://arxiv.org/pdf/1106.1813.pdf.

## 处理类别不平衡

处理类别不平衡的一种直接方法是随机上采样或下采样。然而，有几种更具创造性的方法来处理这种情况，第一种是*合成少数类过采样技术*（SMOTE）。使用这种方法，我们不只是创建相同观测值的副本，而是合成生成与少数类别相似的新观测值。根据论文，我们有以下简单描述：

> 取所考虑的特征向量（样本）与其最近邻之间的差值。将此差值乘以0到1之间的随机数，并将其添加到所考虑的特征向量中。这导致在两个特定特征之间的线段上随机选择一个点。

这创建了靠近现有少数类样本但不完全相同的新样本。处理类别不平衡最有用的Python包是*imbalanced-learn*，它也与scikit-learn兼容。除了讨论的方法外，它还提供额外的采样技术，如*NearMiss*（用于使用最近邻进行欠采样）。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_191_0.png)

## 文本分类的最终蓝图

我们现在将结合到目前为止列出的所有步骤，创建我们的文本分类蓝图：

```python
### Loading the balanced DataFrame

df = df_balanced[['text', 'Priority']]
df = df.dropna()

### Step 1 - Data Preparation

df['text'] = df['text'].apply(clean)

### Step 2 - Train-Test Split
X_train, X_test, Y_train, Y_test = train_test_split(df['text'],
                                                    df['Priority'],
                                                    test_size=0.2,
                                                    random_state=42,
                                                    stratify=df['Priority'])

print('Size of Training Data ', X_train.shape[0])
print('Size of Test Data ', X_test.shape[0])

### Step 3 - Training the Machine Learning model

tfidf = TfidfVectorizer(min_df=10, ngram_range=(1, 2), stop_words="english")
X_train_tf = tfidf.fit_transform(X_train)

model1 = LinearSVC(random_state=0, tol=1e-5)
model1.fit(X_train_tf, Y_train)

### Step 4 - Model Evaluation

X_test_tf = tfidf.transform(X_test)
Y_pred = model1.predict(X_test_tf)
print('Accuracy Score - ', accuracy_score(Y_test, Y_pred))
print(classification_report(Y_test, Y_pred))
```

输出：

```
Size of Training Data  7634
Size of Test Data  1909
Accuracy Score -  0.4903090623363017
            precision    recall  f1-score   support

          P1       0.45      0.29      0.35       224
          P2       0.42      0.47      0.44       607
          P3       0.56      0.65      0.61       800
          P4       0.39      0.29      0.33       228
          P5       0.00      0.00      0.00        50

    accuracy                           0.49      1909
   macro avg       0.37      0.34      0.35      1909
weighted avg       0.47      0.49      0.48      1909
```

根据结果，我们可以看到我们的准确率现在是49%，这并不好。进一步分析，我们可以看到优先级P1和P2的精确率和召回率有所提高，表明我们能够更好地预测具有这些优先级的缺陷。然而，同样明显的是，对于优先级为P5的缺陷，这个模型没有任何作用。我们看到这个模型确实比使用*分层*策略的简单基线表现更好，如下所示。尽管之前的模型准确率更高，但它实际上不是一个好模型，因为它无效。这个模型也不好，但至少呈现了真实的画面，并告知我们不应使用它来生成预测：

```python
clf = DummyClassifier(strategy='stratified')
clf.fit(X_train, Y_train)
Y_pred_baseline = clf.predict(X_test)
print ('Accuracy Score - ', accuracy_score(Y_test, Y_pred_baseline))
```

输出：

```
Accuracy Score -  0.30434782608695654
```

以下是一些我们的模型对这些优先级预测准确的例子：

```python
### Create a DataFrame combining the Title and Description,
### Actual and Predicted values that we can explore
frame = { 'text': X_test, 'actual': Y_test, 'predicted': Y_pred }
result = pd.DataFrame(frame)

result[((result['actual'] == 'P1') | (result['actual'] == 'P2')) &
        (result['actual'] == result['predicted'])].sample(2)
```

输出：

| text | actual | predicted |
|---|---|---|
| 64 Java launcher: Dont prompt for element to launch if theres only one I went to debug a CU by selecting it and clicking the debug tool item. I was prompted to select a launcher and I also had to select the only available class on the second page. The second step shouldnt be necessary. The next button on the first page should be disabled. NOTES: DW The first time you launch something in your workspace you must go through this pain...This is due to the debugger being pluggable for different languages. In this case the launcher selection is generic debug support and the choosing of a class to launch is java specific debug support. To promote lazy plugin loading and to avoid launchers doing exhaustive searching for launchable targets the launcher selection page does not poll the pluggable launch page to see if it can finish with the current selection. Once you have selected a defualt launcher for a project the launcher selection page will not bother you again. Moved to inactive for post-June consideratio | P2 | P2 |
| 5298 Rapid stepping toString When you do rapid stepping and have an object selected displaying details we get exceptions in the log. This is because the toString attempts an evaluation while a step is in progress. We have to allow stepping during evaluations so this is a tricky timing issue. </log-entr | P1 | P1 |

以下是一些模型预测不准确的情况：

```python
result[((result['actual'] == 'P1') | (result['actual'] == 'P2')) &
        (result['actual'] != result['predicted'])].sample(2)
```

输出：

| text | actual | predicted |
|---|---|---|
| 4707 Javadoc wizard: Problems with default package 20020328 1. empty project. create A.java in default package 2. Start export wizard select the default package press Finish 3. Creation fails javadoc: No source files for package A Loading source files for package A... 1 error Dont know if this is a general javadoc probl | P1 | P2 |
| 16976 Breakpoint condition compiler should not matter about NON-NLS strings Ive a project in which Ive set compiler option usage of non-externalized strings to Warning. When I want to set a condition on a breakpoint which contains a string object.equals for example I break all the time at this point due to a compilation error... Then Im obliged to write my condition as: boolean cond = object.equals //$NON-NLS-1$ return cond to avoid this problem. Wont it be possible that debugger uses a specific compiler which would ignore current project/workspace compiler options but only uses default one | P2 | P3 |

我们的模型不够准确，从预测结果来看，描述与优先级之间是否存在关系尚不明确。为了提高模型的准确性，我们必须执行额外的数据清洗步骤，并进行诸如词形还原、移除噪声词元、调整`min_df`和`max_df`、包含三元组等操作。我们建议你修改第115页“大型数据集上的特征提取”中提供的当前清洗函数，并检查其性能。另一个选择是确定所选模型的合适超参数，在下一节中，我们将介绍交叉验证和网格搜索技术，这些技术可以帮助我们更好地理解模型性能并获得一个优化的模型。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_194_0.png)

## 蓝图：使用交叉验证估算真实的准确率指标

在训练模型之前，我们创建了训练-测试集划分，以便准确评估模型。基于测试集划分，我们得到了48.7%的准确率。然而，我们希望提高这个准确率。我们可以使用的一些技术包括添加额外的特征（如三元组）、添加额外的文本清洗步骤、选择不同的模型参数，然后在测试集划分上检查性能。我们的结果总是基于使用训练-测试集划分创建的单个留出数据集。如果我们回去更改`random_state`或打乱数据，我们可能会得到不同的测试集划分，这可能导致相同模型的准确率不同。因此，我们严重依赖于给定的测试集划分来确定模型的准确率。

*交叉验证*是一种技术，它允许我们在不同的数据划分上进行训练，并在不同的数据划分上进行重复验证，从而使最终训练的模型在*欠拟合*和*过拟合*之间达到适当的平衡。欠拟合是指我们训练的模型未能很好地学习潜在关系，并对每个观测值做出远离真实值的相似预测。这是因为所选模型不够复杂，无法建模该现象（模型选择错误），或者没有足够的观测值来学习该关系。过拟合是指所选模型很复杂，在训练期间很好地拟合了潜在模式，但在测试数据上产生了显著偏差。这表明训练的模型不能很好地泛化到未见过的数据。通过使用交叉验证技术，我们通过在多个数据划分上进行训练和测试来意识到这些缺点，并可以得出更真实的模型性能。

交叉验证有许多变体，最广泛使用的是K折交叉验证。图6-5展示了一种K折策略，我们首先将整个训练数据集分成K折。在每次迭代中，模型在不同的K-1折数据上进行训练，并在留出的第K折上进行验证。整体性能取为所有留出K折上性能的平均值。这样，我们的模型准确率就不是基于单个测试集划分，而是基于多个这样的划分；同样，我们也在训练数据的多个划分上训练模型。这使我们能够使用所有观测值来训练模型，因为我们不需要单独的留出测试集划分。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_195_0.png)

图6-5. 一种K折交叉验证策略，每次训练模型时选择不同的留出集（阴影部分）。其余集合构成训练数据的一部分。

为了执行交叉验证，我们将使用scikit-learn中的`cross_val_score`方法。该方法接受需要拟合的模型、训练数据集以及我们希望使用的折数作为参数。在这种情况下，我们使用五折交叉验证策略，根据训练观测值的数量和计算基础设施的可用性，这可以在5到10之间变化。该方法返回交叉验证每次迭代的验证分数，我们可以计算所有验证折上获得的平均值。从结果中，我们可以看到验证分数从36%到47%不等。这表明我们之前在测试数据集上报告的模型准确率是乐观的，是训练-测试集划分特定方式的产物。我们从这个模型中可以期待的更真实的准确率实际上是交叉验证得出的44%的平均分数。执行此练习以了解任何模型的真实潜力非常重要。我们再次执行向量化步骤，因为我们将使用整个数据集，而不仅仅是训练集划分：

```python
### Vectorization

tfidf = TfidfVectorizer(min_df = 10, ngram_range=(1,2), stop_words="english")
df_tf = tfidf.fit_transform(df['text']).toarray()

### Cross Validation with 5 folds

scores = cross_val_score(estimator=model1,
                        X=df_tf,
                        y=df['Priority'],
                        cv=5)

print ("Validation scores from each iteration of the cross validation ", scores)
print ("Mean value across of validation scores ", scores.mean())
print ("Standard deviation of validation scores ", scores.std())
```

Out:

Validation scores from each iteration of the cross validation
[0.47773704 0.47302252 0.45468832 0.44054479 0.3677318 ]
Mean value across of validation scores  0.44274489261393396
Standard deviation of validation scores  0.03978852971586144

![](img/2a74631bb6f3184c0f288fb668d3a3ca_196_0.png)

使用交叉验证技术使我们能够使用所有观测值，我们不需要创建单独的留出测试集划分。这为模型提供了更多的学习数据。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_196_1.png)

## 蓝图：使用网格搜索执行超参数调优

网格搜索是一种有用的技术，通过评估用作模型参数的不同参数来提高模型的准确性。它通过尝试不同的超参数组合来实现这一点，这些组合可以最大化机器学习模型的给定指标（例如，准确率）。例如，如果我们使用sklearn.svm.SVC模型，它有一个名为kernel的参数，可以取多个值：linear、rbf（径向基函数）、poly（多项式）等。此外，通过设置预处理管道，我们还可以测试TF-IDF向量化中ngram_range的不同值。当我们进行网格搜索时，我们提供希望评估的参数值集合，并结合交叉验证的模型训练方法，这可以识别出最大化模型准确率的超参数集合。这种技术的最大缺点是它对CPU和时间要求很高；在某种程度上，我们正在测试许多可能的超参数组合，以找到表现最佳的参数值集合。

为了测试模型的正确超参数选择，我们首先创建一个training_pipeline，其中定义了我们希望运行的步骤。在这种情况下，我们指定了TF-IDF向量化和LinearSVC模型训练。然后我们定义一组希望使用变量grid_param测试的参数。由于参数值特定于管道中的某个步骤，我们在指定grid_param时使用步骤名称作为前缀。例如，min_df是向量化步骤使用的参数，因此被称为tfidf__min_df。最后，我们使用GridSearchCV方法，该方法提供了使用不同超参数集测试整个管道多个版本的功能，并生成交叉验证分数，我们从中选择表现最佳的版本：

```python
training_pipeline = Pipeline(
    steps=[('tfidf', TfidfVectorizer(stop_words="english")),
           ('model', LinearSVC(random_state=42, tol=1e-5))])

grid_param = [{
    'tfidf__min_df': [5, 10],
    'tfidf__ngram_range': [(1, 3), (1, 6)],
    'model__penalty': ['l2'],
    'model__loss': ['hinge'],
    'model__max_iter': [10000]
}, {
    'tfidf__min_df': [5, 10],
    'tfidf__ngram_range': [(1, 3), (1, 6)],
    'model__C': [1, 10],
    'model__tol': [1e-2, 1e-3]
}]

gridSearchProcessor = GridSearchCV(estimator=training_pipeline,
                                  param_grid=grid_param,
                                  cv=5)
gridSearchProcessor.fit(df['text'], df['Priority'])

best_params = gridSearchProcessor.best_params_
print("Best alpha parameter identified by grid search ", best_params)

best_result = gridSearchProcessor.best_score_
print("Best result identified by grid search ", best_result)
```

Out:

Best alpha parameter identified by grid search  {'model__loss': 'hinge', 'model__max_iter': 10000, 'model__penalty': 'l2', 'tfidf__min_df': 10,

我们评估了两个 `min_df` 和 `ngram_range` 值，并使用了两组不同的模型参数。在第一组中，我们尝试了 `l2` 模型惩罚项和 `hinge` 模型损失函数，最大迭代次数为 1,000。在第二组中，我们尝试改变正则化参数 `C` 的值和模型的容差值。虽然我们之前已经看到了最佳模型的参数，但我们也可以检查所有其他生成模型的性能，以了解参数值如何相互作用。你可以看到前五个模型及其参数值，如下所示：

```python
gridsearch_results = pd.DataFrame(gridSearchProcessor.cv_results_)
gridsearch_results[['rank_test_score', 'mean_test_score',
                    'params']].sort_values(by=['rank_test_score'])[:5]
```

| rank_test_score | mean_test_score | params |
|---|---|---|
| 1 | 0.46 | {'model__loss': 'hinge', 'model__max_iter': 10000, 'model__penalty': 'l2', 'tfidf__min_df': 10, 'tfidf__ngram_range': (1, 6)} |
| 2 | 0.46 | {'model__loss': 'hinge', 'model__max_iter': 10000, 'model__penalty': 'l2', 'tfidf__min_df': 10, 'tfidf__ngram_range': (1, 3)} |
| 3 | 0.46 | {'model__loss': 'hinge', 'model__max_iter': 10000, 'model__penalty': 'l2', 'tfidf__min_df': 5, 'tfidf__ngram_range': (1, 3)} |
| 4 | 0.46 | {'model__loss': 'hinge', 'model__max_iter': 10000, 'model__penalty': 'l2', 'tfidf__min_df': 5, 'tfidf__ngram_range': (1, 6)} |
| 5 | 0.45 | {'model__C': 1, 'model__tol': 0.01, 'tfidf__min_df': 5, 'tfidf__ngram_range': (1, 6)} |

## 蓝图回顾与结论

让我们回顾一下文本分类蓝图的步骤，并将其应用于一个不同的分类任务。如果你还记得，我们在本章开头提到，为了能够快速修复错误，我们必须确定错误的优先级，并将其分配给正确的团队。通过识别错误属于软件的哪个部分，可以自动完成分配。我们已经看到，错误报告中有一个名为 `Component` 的特征，其值包括 `Core`、`UI` 和 `Doc`。这有助于将错误分配给正确的团队或个人，从而加快解决速度。这个任务类似于识别错误优先级，将帮助我们理解如何将蓝图应用于任何其他应用。

我们根据以下更改更新了蓝图：

-   增加了一个步骤，包括网格搜索以识别最佳超参数，并限制测试选项的数量以增加运行时间
-   增加了一个选项，使用 `sklearn.svm.SVC` 函数来比较性能并尝试非线性核

```python
### Flag that determines the choice of SVC and LinearSVC
runSVC = True

### Loading the DataFrame
df = pd.read_csv('eclipse_jdt.csv')
df = df[['Title', 'Description', 'Component']]
df = df.dropna()
df['text'] = df['Title'] + df['Description']
df = df.drop(columns=['Title', 'Description'])

### Step 1 - Data Preparation
df['text'] = df['text'].apply(clean)
df = df[df['text'].str.len() > 50]

if (runSVC):
    # Sample the data when running SVC to ensure reasonable run-times
    df = df.groupby('Component', as_index=False).apply(pd.DataFrame.sample,
                                                       random_state=21,
                                                       frac=.2)

### Step 2 - Train-Test Split
X_train, X_test, Y_train, Y_test = train_test_split(df['text'],
                                                    df['Component'],
                                                    test_size=0.2,
                                                    random_state=42,
                                                    stratify=df['Component'])
print('Size of Training Data ', X_train.shape[0])
print('Size of Test Data ', X_test.shape[0])

### Step 3 - Training the Machine Learning model
tfidf = TfidfVectorizer(stop_words="english")

if (runSVC):
    model = SVC(random_state=42, probability=True)
    grid_param = [{
        'tfidf__min_df': [5, 10],
        'tfidf__ngram_range': [(1, 3), (1, 6)],
        'model__C': [1, 100],
        'model__kernel': ['linear']
    }]
else:
    model = LinearSVC(random_state=42, tol=1e-5)
    grid_param = {
        'tfidf__min_df': [5, 10],
        'tfidf__ngram_range': [(1, 3), (1, 6)],
        'model__C': [1, 100],
        'model__loss': ['hinge']
    }

training_pipeline = Pipeline(
    steps=[('tfidf', TfidfVectorizer(stop_words="english")), ('model', model)])

gridSearchProcessor = GridSearchCV(estimator=training_pipeline,
                                   param_grid=grid_param,
                                   cv=5)

gridSearchProcessor.fit(X_train, Y_train)

best_params = gridSearchProcessor.best_params_
print("Best alpha parameter identified by grid search ", best_params)

best_result = gridSearchProcessor.best_score_
print("Best result identified by grid search ", best_result)

best_model = gridSearchProcessor.best_estimator_

### Step 4 - Model Evaluation

Y_pred = best_model.predict(X_test)
print('Accuracy Score - ', accuracy_score(Y_test, Y_pred))
print(classification_report(Y_test, Y_pred))
```

输出：
Size of Training Data 7204
Size of Test Data 1801
Best alpha parameter identified by grid search {'model__C': 1, 'model__kernel': 'linear', 'tfidf__min_df': 5, 'tfidf__ngram_range': (1, 6)}
Best result identified by grid search 0.739867279666898
Accuracy Score - 0.7368128817323709

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| APT | 1.00 | 0.25 | 0.40 | 16 |
| Core | 0.74 | 0.77 | 0.75 | 544 |
| Debug | 0.89 | 0.77 | 0.82 | 300 |
| Doc | 0.50 | 0.17 | 0.25 | 12 |
| Text | 0.61 | 0.45 | 0.52 | 235 |
| UI | 0.71 | 0.81 | 0.76 | 694 |
| accuracy | | | 0.74 | 1801 |
| macro avg | 0.74 | 0.54 | 0.58 | 1801 |
| weighted avg | 0.74 | 0.74 | 0.73 | 1801 |

根据准确率和分类报告，我们达到了 73% 的准确率，我们可以得出结论，该模型能够比预测优先级更准确地预测错误所指的软件组件。虽然部分改进归功于网格搜索和交叉验证的额外步骤，但大部分改进仅仅是因为模型能够识别出错误描述与其所指组件之间存在某种关系。`Component` 特征没有表现出我们之前注意到的同等程度的类别不平衡问题。然而，即使在 `Component` 内部，我们也可以看到软件组件 `Doc` 的结果较差，与其他组件相比，其观测值较少。此外，与基线相比，我们可以看到该模型的性能有所提高。我们可以尝试平衡数据，或者做出明智的业务决策，即模型预测那些有更多错误的软件组件更为重要：

```python
clf = DummyClassifier(strategy='most_frequent')
clf.fit(X_train, Y_train)
Y_pred_baseline = clf.predict(X_test)
print ('Accuracy Score - ', accuracy_score(Y_test, Y_pred_baseline))
```

输出：
Accuracy Score -  0.38534147695724597

让我们也尝试通过观察模型在哪些地方表现良好以及在哪些地方失败，来理解该模型如何做出预测。我们将首先抽样两个预测准确的观测值：

```python
### Create a DataFrame combining the Title and Description,
### Actual and Predicted values that we can explore
frame = { 'text': X_test, 'actual': Y_test, 'predicted': Y_pred }
result = pd.DataFrame(frame)

result[result['actual'] == result['predicted']].sample(2)
```

输出：

| | text | actual | predicted |
|---|---|---|---|
| 28225 | Move static initializer lacks atomic undo.When a method is moved the move can be atomically undone with a single Undo command. But when a static initializer is moved it can only be undone with an Undo command issued in both the source and destination files | UI | UI |
| 30592 | Debug view steals focus when breakpoint hit5 - 120060217-1115 When you debug a program that has breakpoints when the debugger hits a breakpoint pressing Ctrl+Shft+B does not remove the breakpoint even though the line looks like it has the focus. To actually remove the breakpoint one has to click in the editor on the proper line and repress the keys | Debug | Debug |

我们可以看到，当一个错误被归类为属于 `Debug` 组件时，描述中使用了诸如 *debugger* 和 *breakpoint* 之类的术语，而当一个错误被归类为 `UI` 时，我们看到了 *Undo* 和 *movement* 的迹象。这似乎表明，经过训练的模型能够学习描述中的单词与相应软件组件之间的关联。让我们也看看一些预测不正确的观测值：

```python
result[result['actual'] != result['predicted']].sample(2)
```

## 如何解释文本分类器

在前面的章节中，我们学习了许多关于非结构化文本数据的高级分析方法。从统计学入手，并运用自然语言处理技术，我们从文本中发现了有趣的洞见。

通过使用监督方法进行分类，我们通过训练算法将文本文档分配到已给定的类别中。尽管我们已经检查了分类过程的质量，但我们忽略了一个重要方面：我们不知道模型*为什么*决定将某个类别分配给一段文本。

如果类别是正确的，这听起来可能并不重要。然而，在日常生活中，你经常需要*解释*自己的决定，并使其对他人*透明*。机器学习算法也是如此。

在实际项目中，你经常会听到这样的问题：“为什么算法将这个类别/情感分配给了这个文本？”甚至在此之前，理解算法是如何学习到某些东西的，将有助于你通过使用不同的算法、添加特征、调整权重等方式来改进分类。与结构化数据相比，这个问题对于文本来说更为重要，因为人类可以解读文本本身。此外，文本有许多人为痕迹，比如电子邮件中的签名，你最好避免它们，并确保它们不是分类中的主导特征。

除了技术视角，还有一些法律方面需要牢记。你可能需要负责证明你的算法没有偏见或歧视。欧盟的《通用数据保护条例》甚至要求，对于在公共网站上做出决策（如只允许某种支付方式）的算法，必须满足这一要求。

最后但同样重要的是，信任需要信息。如果你的结果尽可能透明，你将极大地增加别人对你方法的信心和信任。

## 你将学到什么以及我们将构建什么

在本章中，我们将探讨几种解释监督机器学习模型结果的方法。在可能的情况下，我们将基于前面章节中的分类示例进行讲解。

我们将首先回顾第6章中对缺陷报告的分类。一些报告被正确分类，一些则没有。我们将退一步，分析分类是否总是一个二元决策。对于某些模型来说并非如此，我们将计算缺陷报告属于某个类别的概率，并与正确值（即所谓的*真实值*）进行核对。

在下一节中，我们将分析哪些特征对模型的决策负责。我们可以使用支持向量机来计算这一点。我们将尝试解释结果，并看看是否可以利用这些知识来改进方法。

之后，我们将采取更通用的方法，介绍*局部可解释模型无关解释*。LIME（几乎）与特定的机器学习模型无关，可以解释许多算法的结果。

近年来，人们一直在大量研究可解释人工智能，并提出了一个更复杂的模型，称为*Anchor*，我们将在本章的最后一部分介绍它。

学习完本章后，你将了解解释监督机器学习模型结果的不同方法。你将能够将这些方法用于自己的项目，并决定哪种方法最适合你的具体需求。你将能够解释结果，并创建直观的可视化图表，使非专家也能轻松理解。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_205_0.png)

## 蓝图：使用预测概率确定分类置信度

你可能还记得第6章中的例子，我们尝试根据组件对缺陷报告进行分类。我们现在将使用在该章中找到的最佳参数来训练一个支持向量机。其余的符号保持不变：

```
svc = SVC(kernel="linear", C=1, probability=True, random_state=42)
svc.fit(X_train_tf, Y_train)
```

如果你还记得分类报告，我们有75%的平均精确率和召回率，所以分类效果相当好。但也有一些情况，预测值与实际值不同。我们现在将更详细地查看这些预测的结果，以了解是否存在某种模式，使我们能够在不查看实际结果的情况下区分“好”和“坏”的预测，因为在实际分类场景中，实际结果是未知的。

为此，我们将使用支持向量机模型的`predict_proba`函数，它告诉我们SVM的内部信息，即它为各个类别计算的概率（显然，预测本身具有最高的概率）。¹ 作为参数，它需要一个由文档向量组成的矩阵。结果是不同类别的概率。第一步，我们将从预测结果构建一个DataFrame：

```
X_test_tf = tfidf.transform(X_test)
Y_pred = svc.predict(X_test_tf)
result = pd.DataFrame({ 'text': X_test.values, 'actual': Y_test.values,
                        'predicted': Y_pred })
```

让我们用测试数据集中的一个文档来试试，并假设我们想要优化我们的分类，并且主要对预测错误的情况感兴趣：

```
result[result["actual"] != result["predicted"]].head()
```

| text | actual | predicted |
|---|---|---|
| 2 | NPE in Delta processor while executing JDT/UI ... | Core | UI |
| 15 | Inserting a block of text in editor badly alig... | UI | Text |
| 16 | Differences when debugging identical objects W... | Debug | Core |
| 20 | Foreach template doesnt work for class members... | Core | UI |
| 21 | exchange left and right operands for compariso... | UI | Core |

文档21看起来是一个很好的候选。预测的类别“Core”是错误的，但“left”和“right”听起来也像UI（这将是正确的）。让我们更深入地看看：

```
text = result.iloc[21]["text"]
print(text)
```

> ¹ 从图形上看，你可以将概率视为样本到SVM定义的超平面的距离。

---

在这里，识别错误分类的原因变得更加困难，但如果我们想提高模型的准确性，就必须进一步分析。在构建模型之后，我们必须研究我们的预测，并理解模型为什么做出这些预测。有几种技术可以用来解释模型预测，这将在第7章中更详细地介绍。

## 结束语

在本章中，我们提出了一个蓝图，用于执行构建监督文本分类模型的不同步骤。它从数据准备步骤开始，包括在需要时平衡类别。然后我们展示了创建训练集和测试集的步骤，包括使用交叉验证作为获得准确模型精度度量的首选技术。接着我们介绍了网格搜索，作为验证不同超参数设置以找到最佳组合的技术之一。监督机器学习是一个广泛的领域，有多种应用，如贷款违约预测、广告点击预测等。这个蓝图提供了一个端到端的技术来构建监督机器学习模型，并且可以扩展到文本分类之外的问题。

## 延伸阅读

- Bergstra, James, and Yoshua Bengio. “Random Search for Hyper-Parameter Optimization.” 2012. http://www.jmlr.org/papers/volume13/bergstra12a/bergstra12a.pdf.
- Berwick, R. “An Idiot’s guide to Support Vector Machines.” http://web.mit.edu/6.034/wwwbob/svm-notes-long-08.pdf.
- Kohavi, Ron. “A Study of CrossValidation and Bootstrap for Accuracy Estimation and Model Selection.” http://ai.stanford.edu/~ronnyk/accEst.pdf.
- Raschka, Sebastian. “Model Evaluation, Model Selection, and Algorithm Selection in Machine Learning.” 2018. https://arxiv.org/pdf/1811.12808.pdf.

输出：

    交换比较运算符的左右操作数会改变语义
    针对 Bug 149803 的修复并不完善。正确的修复应如下所示：
    if --> if --> if ; if ; if

这看起来是一个值得更详细分析的案例，因为它包含的词汇可能同时指向 Core 和 UI。也许我们可以通过查看概率来更深入地理解这一点。计算概率相当简单：

```python
svc.predict_proba(X_test_tf[21])
```

```
输出：

    array([[0.002669, 0.46736578, 0.07725225, 0.00319434, 0.06874877,
            0.38076986]])
```

记住类别顺序为 APT、Core、Debug、Doc、Text 和 UI，算法对 Core 的置信度略高于 UI（UI 是其第二选择）。

情况总是如此吗？我们将尝试找出答案，计算测试集中所有文档的决策概率并将其添加到 DataFrame 中：

```python
class_names = ["APT", "Core", "Debug", "Doc", "Text", "UI"]
prob = svc.predict_proba(X_test_tf)
### 用于可解释结果的新数据框
er = result.copy().reset_index()
for c in enumerate(class_names):
    er[c] = prob[:, i]
```

让我们查看数据框的一些样本，看看当算法对其决策相当确信时（即所选类别的概率远高于其他类别），预测是否更准确：

```python
er[["actual", "predicted"] + class_names].sample(5, random_state=99)
```

```
输出：
```

| | actual | predicted | APT | Core | Debug | Doc | Text | UI |
|---|---|---|---|---|---|---|---|---|
| 266 | UI | UI | 0.000598 | 0.000929 | 0.000476 | 0.001377 | 0.224473 | 0.772148 |
| 835 | Text | Text | 0.002083 | 0.032109 | 0.001481 | 0.002085 | 0.696666 | 0.265577 |
| 998 | Text | Text | 0.000356 | 0.026525 | 0.003425 | 0.000673 | 0.942136 | 0.026884 |
| 754 | Core | Text | 0.003862 | 0.334308 | 0.011312 | 0.015478 | 0.492112 | 0.142927 |
| 686 | UI | UI | 0.019319 | 0.099088 | 0.143744 | 0.082969 | 0.053174 | 0.601705 |

观察表格，只有一个错误预测（754）。在这种情况下，算法相当“不确定”，选择该类别的概率低于 50%。我们能找到其中的规律吗？

让我们尝试构建两个 DataFrame，一个包含正确预测，另一个包含错误预测。之后，我们将分析最高概率的分布，看看是否能找到任何差异：

```python
er['max_probability'] = er[class_names].max(axis=1)
correct = (er[er['actual'] == er['predicted']])
wrong   = (er[er['actual'] != er['predicted']])
```

现在我们将绘制直方图：

```python
correct["max_probability"].plot.hist(title="Correct")
wrong["max_probability"].plot.hist(title="Wrong")
```

输出：

![](img/2a74631bb6f3184c0f288fb668d3a3ca_208_0.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_208_1.png)

我们可以看到，在正确预测的情况下，模型通常以高概率做出决策，而当决策错误时，概率则明显较低。正如我们稍后将看到的，错误类别中高概率的小峰值是由于文本过短或缺少单词造成的。

最后，我们将看看如果只考虑概率超过 80% 的决策，结果是否能有所改善：

```python
high = er[er["max_probability"] > 0.8]
print(classification_report(high["actual"], high["predicted"]))
```

输出：

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| APT | 0.90 | 0.75 | 0.82 | 12 |
| Core | 0.94 | 0.89 | 0.92 | 264 |
| Debug | 0.94 | 0.99 | 0.96 | 202 |
| Doc | 1.00 | 0.67 | 0.80 | 3 |
| Text | 0.78 | 0.75 | 0.77 | 72 |
| UI | 0.90 | 0.92 | 0.91 | 342 |
| accuracy | | | 0.91 | 895 |
| macro avg | 0.91 | 0.83 | 0.86 | 895 |
| weighted avg | 0.91 | 0.91 | 0.91 | 895 |

将其与原始结果进行比较，如下所示：

```python
print(classification_report(er["actual"], er["predicted"]))
```

输出：

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| APT | 0.90 | 0.56 | 0.69 | 16 |
| Core | 0.76 | 0.77 | 0.76 | 546 |
| Debug | 0.90 | 0.78 | 0.84 | 302 |
| Doc | 1.00 | 0.25 | 0.40 | 12 |
| Text | 0.64 | 0.51 | 0.57 | 236 |
| UI | 0.72 | 0.82 | 0.77 | 699 |
| accuracy | | | 0.75 | 1811 |
| macro avg | 0.82 | 0.62 | 0.67 | 1811 |
| weighted avg | 0.75 | 0.75 | 0.75 | 1811 |

我们可以看到，预测 Core、Debug、Text 和 UI 组件的精确度有了显著提高，同时召回率也有所提升。这很棒，因为对 SVM 的解释引导我们找到了一个更小的数据子集，分类器在其中表现更好。然而，在样本较少的组件（Apt、Doc）中，结果实际上只提高了召回率。似乎这些类别的样本太少，算法没有足够的信息来基于文本进行决策。在 Doc 的情况下，我们只是移除了属于该类的大部分文档，从而提高了召回率。

然而，这种改进是有代价的。我们排除了超过 900 个文档，大约占数据集的一半。因此，总体而言，我们在较小的数据集中实际找到的文档更少了！在某些项目中，让模型只在相当“确定”的情况下做出决策，并丢弃模糊情况（或手动分类）可能是有用的。这通常取决于业务需求。

在本节中，我们发现了预测概率与结果质量之间的相关性。然而，我们尚未理解模型是如何预测的（即使用了哪些单词）。我们将在下一节中分析这一点。

## 蓝图：衡量预测模型的特征重要性

在本节中，我们想找出哪些特征对于模型找到正确类别是相关的。幸运的是，我们的 SVM 类可以告诉我们必要的参数（称为*系数*）：

```python
svc.coef_
```

输出：

```
<15x6403 sparse matrix of type '<class 'numpy.float64'>'
    with 64451 stored elements in Compressed Sparse Row format>
```

6403 是词汇表的大小（可通过 `len(tfidf.get_feature_names())` 检查），但 15 是从哪里来的呢？这有点复杂。从技术上讲，系数被组织在一个矩阵中，因为每个类别都以一对一的方式相互竞争。由于我们有六个类别，且类别不必与自身竞争，因此有 15 种组合（二项式系数 6 选 2）。这 15 个系数的组织方式如表 7-1 所述。

表 7-1. 多类 SVC 分类器的系数布局

| | APT | Core | Debug | Doc | Text | UI |
|---|---|---|---|---|---|---|
| **APT** | 0 | 1 | 2 | 3 | 4 | |
| **Core** | | 5 | 6 | 7 | 8 | |
| **Debug** | | | 9 | 10 | 11 | |
| **Doc** | | | | 12 | 13 | |
| **Text** | | | | | 14 | |
| **UI** | | | | | | |

![](img/2a74631bb6f3184c0f288fb668d3a3ca_211_0.png)

### 系数结构取决于机器学习模型

如果你使用其他分类器，系数的组织方式可能完全不同。即使是 SVM，使用非线性模型（由 SGDClassifier 创建）也只会为每个类别创建一个系数集。我们将在讨论 ELI5 时看到一些例子。

应首先读取行，因此如果我们想找出模型如何区分 APT 和 Core，我们应该取系数的索引 0。然而，我们更感兴趣的是 Core 和 UI 之间的差异，因此我们取索引 8。第一步，我们按值对系数进行排序并保留索引，这些索引是词汇表中的位置：

```python
### coef_[8] 产生一个矩阵，A[0] 转换为数组并取第一行
coef = svc.coef_[8].A[0]
vocabulary_positions = coef.argsort()
vocabulary = tfidf.get_feature_names()
```

之后，我们现在取正向和负向贡献最大的部分：

```python
top_words = 10
top_positive_coef = vocabulary_positions[-top_words:].tolist()
top_negative_coef = vocabulary_positions[:top_words].tolist()
```

然后我们将这些聚合到一个 DataFrame 中，以便更轻松地显示结果：

```python
core_ui = pd.DataFrame([[vocabulary[c],
                        coef[c]] for c in top_positive_coef + top_negative_coef],
                       columns=["feature", "coefficient"]).sort_values("coefficient")
```

我们希望可视化系数的贡献，以便于理解。正值有利于 Core 组件，负值则倾向于 UI，如图 7-1 所示。为此，我们使用以下代码：

```python
core_ui.set_index("feature").plot.barh()
```

这些结果很容易解释。SVM 模型很好地学习了 *compiler* 和 *ast* 这些词是 Core 组件特有的，而 *wizard*、*ui* 和 *dialog* 则用于识别 UI 组件中的错误。看起来“快速修复”在 UI 中更受欢迎，这强调了核心的长期稳定性。

我们刚刚找到了对整个 SVM 模型在 Core 和 UI 之间进行选择重要的特征。但这并不表明哪些特征对于识别可归类为 Core 的错误（给定任何错误报告）是重要的。如果我们想获得 Core 组件的这些特征并考虑前面的矩阵，我们需要索引 5、6、7 和 8。通过这种策略，我们忽略了 APT 和 Core 之间的差异。为了考虑这一点，我们需要减去索引 0：

```python
c = svc.coef_
coef = (c[5] + c[6] + c[7] + c[8] - c[0]).A[0]
vocabulary_positions = coef.argsort()
```

## 蓝图：使用LIME解释分类结果

LIME是“Local Interpretable Model-Agnostic Explanations”（局部可解释模型无关解释）的缩写，是一个流行的可解释机器学习框架。它诞生于华盛顿大学，并在GitHub上公开可用。

让我们来看看LIME的定义特征。它通过*局部*地单独查看每个预测来工作。这是通过修改输入向量来实现的，以找到预测所敏感的局部组件。

**可解释性需要计算时间**

运行解释器代码可能需要相当长的时间。我们尝试调整示例，以便在普通计算机上等待时间不超过10分钟。然而，通过增加样本大小，这很容易需要数小时。

从向量附近的行为中，它将得出关于哪些组件更重要或更不重要的结论。LIME将可视化贡献，并*针对单个文档*解释算法的决策机制。

LIME不依赖于特定的机器学习模型，可以应用于多种问题。并非每个模型都符合条件；模型需要预测类别的概率。并非所有支持向量机模型都能做到这一点。此外，在文本分析中常见的高维特征空间中使用预测需要相当长时间的复杂模型并不实用。由于LIME试图局部修改特征向量，它需要执行大量预测，在这种情况下需要很长时间才能完成。

最后，LIME将为模型生成基于每个样本的解释，并让您理解模型。您可以使用它来改进模型，也可以解释分类是如何工作的。虽然模型仍然是一个黑匣子，但您将获得一些关于盒子内部可能发生什么的知识。

让我们回到上一节的分类问题，并尝试为几个样本找到LIME解释。由于LIME需要文本作为输入，分类概率作为输出，我们将向量化器和分类器安排在一个*管道*中：

```python
from sklearn.pipeline import make_pipeline
pipeline = make_pipeline(tfidf, best_model)
```

如果我们给它一些文本，管道应该能够进行预测，就像这里做的：

```python
pipeline.predict_proba(["compiler not working"])
```

输出：

```
array([[0.00240522, 0.95605684, 0.00440957, 0.00100242, 0.00971824,
        0.02640771]])
```

分类器以非常高的概率建议将其放入第2类，即Core。因此，我们的管道完全按照我们想要的方式工作：我们可以将文本文档作为参数传递给它，它返回文档属于每个类别的概率。现在是时候通过首先导入包（您可能需要先使用pip或conda安装包）来启动LIME。之后，我们将创建一个解释器，这是LIME的核心元素之一，负责解释单个预测：

```python
from lime.lime_text import LimeTextExplainer
explainer = LimeTextExplainer(class_names=class_names)
```

我们检查DataFrame中被错误预测的类别：

```python
er[er["predicted"] != er["actual"]].head(5)
```

输出：

| index | text | actual | predicted | APT | Core | Debug | Doc | Text | UI |
|---|---|---|---|---|---|---|---|---|---|
| 2 | 2 | NPE in Delta processor while executing JDT/UI ... | Core | UI | 0.003357 | 0.309548 | 0.046491 | 0.002031 | 0.012309 | 0.626265 |
| 15 | 15 | Inserting a block of text in editor badly align... | UI | Text | 0.001576 | 0.063076 | 0.034610 | 0.003907 | 0.614473 | 0.282356 |
| 16 | 16 | Differences when debugging identical objects W... | Debug | Core | 0.002677 | 0.430862 | 0.313465 | 0.004193 | 0.055838 | 0.192965 |
| 20 | 20 | Foreach template doesnt work for class members... | Core | UI | 0.000880 | 0.044018 | 0.001019 | 0.000783 | 0.130766 | 0.822535 |
| 21 | 21 | exchange left and right operands for compariso... | UI | Core | 0.002669 | 0.467366 | 0.077252 | 0.003194 | 0.068749 | 0.380770 |

查看相应的记录（在我们的例子中是第21行）：

```python
id = 21
print('Document id: %d' % id)
print('Predicted class =', er.iloc[id]["predicted"])
print('True class: %s' % er.iloc[id]["actual"])
```

输出：

```
Document id: 21
Predicted class = Core
True class: UI
```

现在是时候让LIME向我们解释这个了！

```python
exp = explainer.explain_instance(result.iloc[id]["text"],
    pipeline.predict_proba, num_features=10, labels=[1, 5])
print('Explanation for class %s' % class_names[1])
print('\n'.join(map(str, exp.as_list(label=1))))
print()
print('Explanation for class %s' % class_names[5])
print('\n'.join(map(str, exp.as_list(label=5))))
```

输出：

```
Explanation for class Core
('fix', -0.14306948642919184)
('Bug', 0.14077384623641856)
('following', 0.11150012169630388)
('comparison', 0.10122423126000728)
('Fix', -0.0884162779420967)
('right', 0.08315255286108318)
('semantics', 0.08143857054730141)
('changes', -0.079427782008582)
('left', 0.03188240169394561)
('good', -0.0027133756042246504)

Explanation for class UI
('fix', 0.15069083664026453)
('Bug', -0.14853911521141774)
('right', 0.11283930406785869)
('comparison', -0.10654654371478504)
('left', -0.10391669738035045)
('following', -0.1003931859632352)
('semantics', -0.056644426928774076)
('Fix', 0.05365037666619837)
('changes', 0.040806391076561165)
('good', 0.0401761761717476)
```

LIME向我们展示了它认为哪些词支持（正向）或反对（负向）某个类别。这非常简单，类似于我们在SVM示例中所实现的。更好的是，现在它独立于模型本身；它只需要支持predict_proba（这对于随机森林等也适用）。

使用LIME，您可以将分析扩展到更多类别，并创建它们特定词语的图形表示：

```python
exp = explainer.explain_instance(result.iloc[id]["text"],
    pipeline.predict_proba, num_features=6, top_labels=3)
exp.show_in_notebook(text=False)
```

输出：

![](img/2a74631bb6f3184c0f288fb668d3a3ca_217_0.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_217_1.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_217_2.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_217_3.png)

这看起来很直观，更适合解释，甚至可以包含在演示文稿中。我们可以清楚地看到，*fix*和*right*对于分配UI类别至关重要，同时反对Core。然而，Bug支持Core，*comparison*和*semantics*也是如此。不幸的是，这不是人类会接受的分类规则；它们似乎太具体了，没有抽象。换句话说，我们的模型看起来*过拟合*了。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_217_4.png)

## 改进模型

有了这些知识和熟悉工单的人员的专业知识，您可以改进模型。例如，我们可以询问*Bug*是否真的特定于Core，或者我们最好将其设为停用词。将所有内容转换为小写也可能被证明是有用的。

LIME 甚至可以支持你找到有助于整体解释模型性能的代表性样本。这个功能被称为 *子模选择*，其工作原理如下：

```python
from lime import submodular_pick
import numpy as np
np.random.seed(42)
lsm = submodular_pick.SubmodularPick(explainer, er["text"].values,
                                      pipeline.predict_proba,
                                      sample_size=100,
                                      num_features=20,
                                      num_exps_desired=5)
```

各个“选择”可以像之前在笔记本中展示的那样进行可视化，并且现在通过高亮显示变得更加完整。我们这里只展示第一个选择：

```python
lsm.explanations[0].show_in_notebook()
```

输出：

![](img/2a74631bb6f3184c0f288fb668d3a3ca_218_0.png)

在以下情况下，我们可以解释结果，但看起来模型并没有学到抽象概念，这再次表明了 *过拟合*。

## 带有高亮单词的文本

重命名 **参数** - 应该 **保留** 现有 **参数** **名称** 以供 **编辑**。当对参数执行 **重命名** 时；会呈现一个 **参数** **名称** 的 **映射**；这很好。然而，当选择一个进行 **重命名** 时；其 **新** 名称会被清空，这有点令人不便。我 **更倾向于** 让它被完全选中；以便轻松 **选择** **重命名** 或放弃；即 **旧** 名称可以被 **视为** 一个建议。；；**注意**；；；AK；**已修复**

LIME 软件模块适用于 scikit-learn 中的线性支持向量机，但不适用于具有更复杂核函数的那些。图形化呈现很好，但并不直接适合演示。因此，我们将看看 ELI5，它是一个替代实现，试图克服这些问题。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_219_0.png)

## 蓝图：使用 ELI5 解释分类结果

ELI5（“像我五岁一样解释给我听”）是另一个流行的机器学习解释软件库，也使用 LIME 算法。由于它可以用于非线性 SVM 并且具有不同的 API，我们将简要了解一下，并展示如何在我们的案例中使用它。

ELI5 需要一个使用 `libsvm` 训练的模型，而我们之前的 SVC 模型不幸不是。幸运的是，训练 SVM 非常快，因此我们可以使用相同的数据创建一个新的分类器，但使用基于 `libsvm` 的模型，并检查其性能。你可能还记得第 6 章的分类报告，它很好地总结了模型的质量：

```python
from sklearn.linear_model import SGDClassifier
svm = SGDClassifier(loss='hinge', max_iter=1000, tol=1e-3, random_state=42)
svm.fit(X_train_tf, Y_train)
Y_pred_svm = svm.predict(X_test_tf)
print(classification_report(Y_test, Y_pred_svm))
```

输出：

| | precision | recall | f1-score | support |
|---|---|---|---|---|
| APT | 0.89 | 0.50 | 0.64 | 16 |
| Core | 0.77 | 0.78 | 0.77 | 546 |
| Debug | 0.85 | 0.84 | 0.85 | 302 |
| Doc | 0.75 | 0.25 | 0.38 | 12 |
| Text | 0.62 | 0.59 | 0.60 | 236 |
| UI | 0.76 | 0.79 | 0.78 | 699 |
| accuracy | | | 0.76 | 1811 |
| macro avg | 0.77 | 0.62 | 0.67 | 1811 |
| weighted avg | 0.76 | 0.76 | 0.76 | 1811 |

看一下最后一行，这大致与我们使用 SVC 取得的结果一样好。因此，解释它是有意义的！使用 ELI5，为这个模型找到解释很容易：

```python
import eli5
eli5.show_weights(svm, top=10, vec=tfidf, target_names=class_names)
```

| y=APT 顶级特征 | y=Core 顶级特征 | y=Debug 顶级特征 | y=Doc 顶级特征 | y=Text 顶级特征 | y=UI 顶级特征 |
|---|---|---|---|---|---|
| 权重 特征 | 权重 特征 | 权重 特征 | 权重 特征 | 权重 特征 | 权重 特征 |
| +3.972 apt | +4.208 compiler | +6.390 debug | +1.732 htm | +3.196 javadoc | +4.683 junit |
| +2.573 history path | +4.147 java | +4.434 breakpoint | +1.242 guide | +4.477 java | +4.427 refactoring |
| +1.844 processor | +2.829 javac | +3.950 debugger | +1.092 help | +3.222 folded | +3.222 quickfix |
| +1.435 factory | +2.460 formatter | +3.921 console | +1.052 whats | +2.543 dictionary | +3.148 wizard |
| +1.229 jdt apt | +2.428 compile | +3.206 variables | +0.927 jdt doc | +2.501 iface text | +2.947 working set |
| +1.147 code style | +2.427 build | +3.140 view | +0.917 tutorial | +2.478 breadcrumb | +2.918 extract |
| +0.969 testing | +2.418 internal | +3.099 internal | +0.881 jdt | +2.474 hover | +2.909 organize |
| +0.884 annotation | +2.365 compiler | +2.804 debug | +0.880 developer | +2.330 workaround | +2.857 template |
| processing | working | ui | | | |
| ...还有 998 个更正向 ... | ...还有 3162 个更负向 ... | ...还有 2500 个更正向 ... | ...还有 822 个更正向 ... | ...还有 2255 个更负向 ... | ...还有 3028 个更正向 ... |
| -0.881 jdt core | -2.578 wizard | ...还有 3750 个更负向 ... | -1.385 <BIAS> | -2.255 gui | ...还有 3318 个更负向 ... |
| -1.329 <BIAS> | -2.893 refactoring | | | -2.296 notes | -3.118 breakpoint |
| | | | | -2.355 debug | -4.042 debug |

正特征（即单词）以绿色显示。绿色越深，表示该单词对相应类别的贡献越大。红色的作用正好相反：以红色出现的单词“排斥”这些类别（例如，第二行下半部分的“refactoring”强烈拒绝 Core 类别）。<BIAS> 是一个特殊情况，包含所谓的截距，即模型的系统性错误。

如你所见，我们现在得到了各个类别的权重。这是由于非线性 SVM 模型在多类别场景中的工作方式与 SVC 不同。每个类别都单独“评分”，没有竞争。乍一看，这些单词看起来非常合理。

ELI5 也可以解释单个观察结果：

```python
eli5.show_prediction(svm, X_test.iloc[21], vec=tfidf, target_names=class_names)
```

y=APT（得分 -1.603）顶级特征

| 贡献？ | 特征 |
|---|---|
| -0.273 | 文本中高亮部分（总和） |
| -1.329 | <BIAS> |

交换比较运算符的左右操作数会改变语义。针对 bug 149803 的修复不好。；；正确的修复应该做以下事情；如果 --> 如果 --> 如果；如果；如果

### y=Core（得分 -0.342）顶级特征

| 贡献？ | 特征 |
|---|---|
| +0.530 | 文本中高亮部分（总和） |
| -0.872 | <BIAS> |

交换比较运算符的左右操作数会改变语义。针对 bug 149803 的修复不好。；；正确的修复应该做以下事情；如果 --> 如果 --> 如果；如果；如果

### y=Debug（得分 -0.835）顶级特征

| 贡献？ | 特征 |
|---|---|
| +0.017 | 文本中高亮部分（总和） |
| -0.852 | <BIAS> |

交换比较运算符的左右操作数会改变语义。针对 bug 149803 的修复不好。；；正确的修复应该做以下事情；如果 --> 如果 --> 如果；如果；如果

### y=Doc（得分 -1.434）顶级特征

| 贡献？ | 特征 |
|---|---|
| -0.050 | 文本中高亮部分（总和） |
| -1.385 | <BIAS> |

交换比较运算符的左右操作数会改变语义。针对 bug 149803 的修复不好。；；正确的修复应该做以下事情；如果 --> 如果 --> 如果；如果；如果

### y=Text（得分 -1.221）顶级特征

| 贡献？ | 特征 |
|---|---|
| -0.126 | 文本中高亮部分（总和） |
| -1.095 | <BIAS> |

交换比较运算符的左右操作数会改变语义。针对 bug 149803 的修复不好。；；正确的修复应该做以下事情；如果 --> 如果 --> 如果；如果；如果

### y=UI（得分 -0.838）顶级特征

| 贡献？ | 特征 |
|---|---|
| -0.363 | <BIAS> |
| -0.476 | 文本中高亮部分（总和） |

交换比较运算符的左右操作数会改变语义。针对 bug 149803 的修复不好。；；正确的修复应该做以下事情；如果 --> 如果 --> 如果；如果；如果

这是一个很好的可视化，有助于理解哪些单词对算法决定类别做出了贡献。与原始 LIME 包相比，使用 ELI5 你需要的代码要少得多，并且你可以将 ELI5 用于非线性 SVM 模型。根据你的分类器和用例，你可能会选择 LIME 或 ELI5。由于使用相同的方法，结果应该是可比的（即使不完全相同）。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_222_0.png)

**进行中**

ELI5 仍在积极开发中，你可能会在使用新版 scikit-learn 时遇到困难。我们在本章中使用的是 ELI5 版本 0.10.1。

ELI5 是一个易于使用的软件库，用于理解和可视化分类器的决策逻辑，但它也受到底层 LIME 算法缺点的影响，例如仅通过示例进行解释。为了使黑盒分类更加透明，能够获取模型使用的“规则”将很有启发性。这就是华盛顿大学团队创建后续项目 Anchor 的动机。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_222_1.png)

## 蓝图：使用 Anchor 解释分类结果

与 LIME 一样，[Anchor](https://github.com/marcotcr/anchor) 与模型无关，适用于任何黑盒模型。作为一个解释工具，它创建规则，即所谓的 *锚点*，来解释模型的行为。阅读这些规则，你将不仅能够解释模型的预测，还能以与模型学习到的相同方式进行预测。

与 LIME 相比，Anchor 在使用规则更好地解释模型方面具有相当大的优势。然而，该软件本身相当新，仍在开发中。并非所有示例都对我们有效，因此我们选择了一些有助于解释分类模型的方法。

## 使用带有掩码单词的分布

Anchor 有不同的使用方式。我们从所谓的 *未知* 分布开始。Anchor 将通过将现有标记（这些标记被认为对预测不重要）替换为单词 *unknown* 来解释模型如何做出决策。

同样，我们将使用ID为21的文档。在这种情况下，分类器面临一个艰巨的任务：在两个概率大致相同的类别之间做出选择。这应该会成为一个值得研究的有趣案例。

为了在文本中创建（语义）变体，Anchor使用spaCy的词向量，并需要一个包含这些向量的spaCy模型，例如`en_core_web_lg`。

因此，作为前提条件，你应该安装`anchor-exp`和`spacy`（使用`conda`或`pip`），并通过以下命令加载模型：

```
python -m spacy download en_core_web_lg
```

在第一步中，我们可以实例化我们的解释器。解释器包含一些概率性元素，因此最好同时重启随机数生成器：

```
np.random.seed(42)
explainer_unk = anchor_text.AnchorText(nlp, class_names,
                                    use_unk_distribution=True)
```

让我们检查预测结果和备选结果，并将它们与真实标签进行比较。`predicted_class_ids`包含按概率降序排列的预测类别索引，因此元素0是预测结果，元素1是其最接近的竞争者：

```
text = er.iloc[21]["text"]
actual = er.iloc[21]["actual"]
### 我们需要概率最高的类别，因此必须反转顺序
predicted_class_ids = np.argsort(pipeline.predict_proba([text])[0])[::-1]
pred = explainer_unk.class_names[predicted_class_ids[0]]
alternative = explainer_unk.class_names[predicted_class_ids[1]]
print(f'predicted {pred}, alternative {alternative}, actual {actual}')
```

输出：

```
predicted Core, alternative UI, actual UI
```

在下一步中，我们将让算法找出预测的规则。参数与之前LIME的相同：

```
exp_unk = explainer_unk.explain_instance(text, pipeline.predict, threshold=0.95)
```

计算可能需要长达60分钟，具体取决于你的CPU速度。
现在所有信息都包含在解释器中，因此我们可以查询解释器以了解模型的内部工作原理：

```
print(f'Rule: {" AND ".join(exp_unk.names())}')
print(f'Precision: {exp_unk.precision()}')
```

输出：

```
Rule: following AND comparison AND Bug AND semantics AND for
Precision: 0.9865771812080537
```

因此，该规则告诉我们，单词 *following* 和 *comparison* 与 *Bug* 和 *semantic* 的组合出现，会导致以超过98%的精确度预测为“Core”，但不幸的是，这是错误的。我们现在也可以找出模型会分类为Core的典型示例：

```
print(f'Made-up examples where anchor rule matches and model predicts {pred}\n')
print('\n'.join([x[0] for x in exp_unk.examples(only_same_prediction=True)]))
```

接下来显示的UNK标记代表“未知”，意味着相应位置的单词不重要：

锚点规则匹配且模型预测为Core的虚构示例

UNK left UNK UNK UNK UNK comparison operators UNK semantics Fix for Bug UNK UNK exchange left UNK UNK operands UNK comparison operators changes semantics Fix fo exchange UNK and UNK operands UNK comparison UNK UNK semantics UNK for Bug UNK U exchange UNK and right UNK for comparison UNK UNK semantics UNK for Bug 149803 U UNK left UNK UNK operands UNK comparison UNK changes semantics UNK for Bug 14980 exchange left UNK right UNK UNK comparison UNK UNK changes semantics Fix for Bug UNK UNK UNK and right operands for comparison operators UNK semantics Fix for Bug 14 UNK left and right operands UNK comparison operators changes semantics UNK for B exchange left UNK UNK operands UNK comparison operators UNK semantics UNK for Bu UNK UNK UNK UNK operands for comparison operators changes semantics Fix for Bug

我们也可以要求提供规则匹配但模型预测错误类别的示例：

```
print(f'Made-up examples where anchor rule matches and model predicts \n    {alternative}\n')
print('\n'.join([x[0] for x in exp_unk.examples(partial_index=0,
    only_different_prediction=True)]))
```

输出：

锚点规则匹配且模型预测为UI的虚构示例

exchange left and right UNK for UNK UNK UNK UNK Fix for UNK 149803 was not UNK . exchange left UNK UNK UNK for UNK UNK UNK semantics Fix for Bug 149803 UNK not U exchange left UNK UNK operands for comparison operators UNK UNK Fix UNK Bug 1498 exchange left UNK right operands UNK comparison UNK UNK UNK Fix for UNK UNK UNK exchange left and right operands UNK UNK operators UNK UNK Fix UNK UNK UNK UNK U UNK UNK and UNK UNK UNK comparison UNK UNK UNK Fix for UNK UNK was not good UNK exchange left and UNK UNK UNK UNK operators UNK UNK Fix UNK Bug 149803 was not U exchange left and right UNK UNK UNK operators UNK UNK UNK for Bug 149803 UNK UNK exchange left UNK right UNK for UNK operators changes UNK Fix UNK UNK UNK was no UNK left UNK UNK operands UNK UNK operators changes UNK UNK for UNK 149803 was n

老实说，这对模型来说不是一个好结果。我们原本期望模型学习到的底层规则会对特定于不同组件的单词敏感。然而，没有明显理由表明 *following* 和 *Bug* 会特定于Core。这些或多或少是通用词汇，对任一类别都不具备很强的特征性。

UNK标记有点误导性。即使它们在此样本中不重要，它们也可能被其他现实的单词替换，从而影响算法的决策。Anchor也可以帮助我们说明这一点。

## 使用真实单词

通过在解释器的原始构造函数中将`use_unk_distribution=False`替换，我们可以告诉Anchor使用真实单词（类似于它使用spaCy词向量替换的单词）并观察模型的行为：

```
np.random.seed(42)
explainer_no_unk = anchor_text.AnchorText(nlp, class_names,
                                        use_unk_distribution=False, use_bert=False)
exp_no_unk = explainer_no_unk.explain_instance(text, pipeline.predict,
                                              threshold=0.95)
print(f'Rule: {" AND ".join(exp_no_unk.names())}')
print(f'Precision: {exp_no_unk.precision()}')
```

输出：

```
Rule: following AND Bug AND comparison AND semantics AND left AND right
Precision: 0.9601990049751243
```

规则与之前的未知分布略有不同。似乎有些单词对Core来说变得更加具体，比如 *left* 和 *right*，而其他单词如 *for* 则消失了。

我们还可以让Anchor生成替代文本，这些文本也会（错误地）被分类为Core，因为之前的规则适用：

```
锚点规则适用**且**模型预测为Core的示例：

exchange left **and** right suffixes **for** comparison operators affects semantics NEED
exchange left **and** right operands **for** comparison operators depends semantics UPDA
exchange left **and** right operands **for** comparison operators indicates semantics so
exchange left **and** right operands **for** comparison operators changes semantics Firm
exchange left **and** right operands into comparison dispatchers changes semantics F
exchange left **and** right operands **with** comparison operators changes semantics Fix
exchange left **and** right operands beyond comparison operators changes semantics M
exchange left **and** right operands though comparison representatives changes seman
exchange left **and** right operands before comparison operators depends semantics M
exchange left **and** right operands **as** comparison operators changes semantics THING
```

一些单词发生了变化，但并未影响分类结果。在某些情况下，只是介词发生了变化，通常这不应该对结果产生影响。然而，*operators* 也可以被 *dispatchers* 替换而不影响结果。Anchor向你展示，它对这些修改是稳定的。

将之前的结果与模型（正确）预测为“UI”的情况进行比较。同样，差异影响单个单词，如 *changes*、*metaphors* 等，这些单词肯定比之前较小的修改承载了更多的意义。

## 结语

运用本章介绍的技术将使你的模型预测更加透明。

从技术角度来看，这种透明度大有裨益，因为它能帮助你在竞争模型中做出选择，或改进你的特征模型。本章介绍的技术让你得以洞察模型的“内部运作”，并有助于检测和改进不可靠的模型。

从商业角度考虑，可解释性是项目的一大卖点。如果你不一味追求黑箱模型，而是让模型变得透明，那么讨论和展示模型就会容易得多。《福布斯》和《VentureBeat》最近的文章都聚焦于这一有趣的发展。当你想要构建可信赖的机器学习解决方案时，能够“信任”模型将变得越来越重要。

可解释性AI是一个年轻的领域。我们可以期待未来取得巨大进步、出现更好的算法和改进的工具。

在本书的大部分内容中，机器学习方法作为黑箱模型运行良好。只要结果一致且我们无需为模型辩护，这没问题。但如果这两者受到挑战——这种情况正变得越来越常见——那么可解释性AI的时代就已到来。

## 第8章
## 无监督方法：主题建模与聚类

处理大量文档时，无需通读所有内容，你首先想问的问题之一就是“它们在谈论什么？”。你感兴趣的是文档的一般主题，即哪些（理想情况下是语义相关的）词语经常一起出现。

主题建模试图通过统计技术从文档语料库中发现主题来解决这一挑战。根据你的向量化方法（见第5章），你可能会发现不同类型的主题。主题由特征（词语、n-gram等）的概率分布组成。

主题通常相互重叠，并非清晰分离。文档也是如此：无法将一个文档唯一地分配给单个主题；一个文档总是包含不同主题的混合。主题建模的主要目的并非将主题分配给任意文档，而是发现语料库的全局结构。

通常，一组文档具有由类别、关键词等给出的明确结构。如果我们想查看语料库的有机构成，那么主题建模将大有帮助，可以揭示其潜在结构。

主题建模由来已久，在过去15年中获得了巨大普及，这主要归功于LDA¹的发明，这是一种用于发现主题的随机方法。LDA灵活且允许多种修改。然而，它并非主题建模的唯一方法（尽管你可能通过阅读文献会这么认为，因为许多文献偏向于LDA）。概念上更简单的方法包括非负矩阵分解、奇异值分解（有时称为LSI）以及其他一些方法。

> ¹ Blei, David M., et al. “Latent Dirichlet Allocation.” *Journal of Machine Learning Research* 3 (4–5): 993–1022. doi:10.1162/jmlr.2003.3.4-5.993.

## 你将学到什么以及我们将构建什么

在本章中，我们将深入探讨主题建模的各种方法，尝试找出方法之间的异同，并在同一个用例上运行它们。根据你的需求，不仅尝试单一方法，而是比较几种方法的结果，可能也是一个好主意。

学完本章后，你将了解主题建模的不同方法及其特定优势和缺点。你将理解如何应用主题建模不仅用于发现主题，还用于创建文档语料库的快速摘要。你将了解为计算主题模型选择正确实体粒度的重要性。你将通过实验许多参数来找到最优的主题模型。你将能够通过定量方法和数字来判断生成的主题模型的质量。

## 我们的数据集：联合国大会辩论

我们的用例是对联合国大会辩论的语料库进行语义分析。你可能在前面关于文本统计的章节中已经了解过这个数据集。

这次我们更感兴趣的是演讲的含义和语义内容，以及我们如何从主题上对它们进行排列。我们想知道演讲者在谈论什么，并回答诸如这样的问题：文档语料库中是否存在结构？主题是什么？其中哪个最突出？这是否会随时间变化？

## 检查语料库的统计信息

在开始主题建模之前，检查底层文本语料库的统计信息总是一个好主意。根据此分析的结果，你通常会选择分析不同的实体，例如文档、章节或文本段落。

我们对作者和附加信息不太感兴趣，因此使用提供的CSV文件之一就足够了：

```python
import pandas as pd
debates = pd.read_csv("un-general-debates.csv")
debates.info()
```

输出：

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 7507 entries, 0 to 7506
Data columns (total 4 columns):
 #   Column    Non-Null Count  Dtype 
---  ------    --------------  ----- 
 0   session   7507 non-null   int64 
 1   year      7507 non-null   int64 
 2   country   7507 non-null   object
 3   text      7507 non-null   object
dtypes: int64(2), object(2)
memory usage: 234.7+ KB
```

结果看起来不错。文本列中没有空值；我们可能会在后面用到年份和国家信息，它们也只有非空值。

演讲篇幅相当长，涵盖的主题也很广泛，因为每个国家每年只被允许发表一次演讲。演讲的不同部分几乎总是通过段落来分隔。不幸的是，数据集存在一些格式问题。比较两篇选定演讲的文本：

```
print(repr(df.iloc[2666]["text"][0:200]))
print(repr(df.iloc[4729]["text"][0:200]))
```

输出：

```
'\ufeffIt is indeed a pleasure for me and the members of my delegation to extend to Ambassador Garba our sincere congratulations on his election to the presidency of the forty-fourth session of the General '
'\ufeffOn behalf of the State of Kuwait, it\ngives me pleasure to congratulate Mr. Han Seung-soo,\nand his friendly country, the Republic of Korea, on his\nelection as President of the fifty-sixth session of t'
```

如你所见，在一些演讲中，换行符用于分隔段落。而在其他演讲的转录中，换行符用于分隔行。因此，为了恢复段落结构，我们不能简单地按换行符分割。事实证明，在行尾的句号、感叹号或问号处进行分割效果足够好。我们忽略句号后的空格：

```
import re
df["paragraphs"] = df["text"].map(lambda text: re.split('[.?!]\s*\n', text))
df["number_of_paragraphs"] = df["paragraphs"].map(len)
```

从第2章的分析中，我们已经知道每年的演讲数量变化不大。段落数量是否也是如此呢？

```
%matplotlib inline
debates.groupby('year').agg({'number_of_paragraphs': 'mean'}).plot.bar()
```

输出：

![](img/2a74631bb6f3184c0f288fb668d3a3ca_231_0.png)

平均段落数量随时间推移显著下降。我们本可以预料到这一点，因为每年的演讲者数量增加了，而演讲的总时间是有限的。

除此之外，统计分析显示数据集没有系统性问题。语料库仍然相当新；没有任何年份的数据缺失。我们现在可以安全地开始揭示潜在结构并检测主题了。

## 准备工作

主题建模是一种机器学习方法，需要向量化的数据。所有主题建模方法都从文档-词项矩阵开始。回顾这个矩阵的含义（在第4章中介绍过），其元素是相应文档（行）中单词（列）的词频（或通常缩放为TF-IDF权重）。该矩阵是稀疏的，因为大多数文档只包含词汇表的一小部分。

让我们为演讲和演讲的段落都计算TF-IDF矩阵。首先，我们需要从scikit-learn导入必要的包。我们从一个简单的方法开始，使用标准的spaCy停用词：

```
from sklearn.feature_extraction.text import TfidfVectorizer
from spacy.lang.en.stop_words import STOP_WORDS as stopwords
```

计算演讲的文档-词项矩阵很容易；我们也包含二元组：

```
tfidf_text = TfidfVectorizer(stop_words=stopwords, min_df=5, max_df=0.7)
vectors_text = tfidf_text.fit_transform(debates['text'])
vectors_text.shape
```

输出：

(7507, 24611)

对于段落，情况稍微复杂一些，因为我们必须先展平列表。在同一步骤中，我们省略空段落：

```
### 展平段落并保留年份
paragraph_df = pd.DataFrame([{"text": paragraph, "year": year }
                            for paragraphs, year in
                            zip(df["paragraphs"], df["year"])
                            for paragraph in paragraphs if paragraph])
```

```
tfidf_para_vectorizer = TfidfVectorizer(stop_words=stopwords, min_df=5,
                                        max_df=0.7)
tfidf_para_vectors = tfidf_para_vectorizer.fit_transform(paragraph_df["text"])
tfidf_para_vectors.shape
```

输出：

(282210, 25165)

当然，段落矩阵的行数要多得多。列数（单词）也不同，因为min_df和max_df在选择特征时会产生影响，而文档数量已经改变了。

## 非负矩阵分解（NMF）

在文档语料库中寻找潜在结构的最简单概念化方法是对文档-词项矩阵进行分解。幸运的是，文档-词项矩阵的元素都是正值；因此，我们可以使用线性代数中的方法，将矩阵表示为另外两个非负矩阵的乘积。通常，原始矩阵称为V，因子称为W和H：

V ≈ W · H

或者我们可以用图形表示（可视化矩阵乘法所需的维度），如图8-1所示。

根据维度的不同，分解可以精确进行。但由于计算成本高得多，近似分解就足够了。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_233_0.png)

在文本分析的背景下，W和H都有解释意义。矩阵W的行数与文档-词项矩阵相同，因此将文档映射到主题（文档-主题矩阵）。H的列数与特征数相同，因此它显示了主题如何由特征构成（主题-特征矩阵）。主题的数量（W的列数和H的行数）可以任意选择。这个数字越小，分解就越不精确。

## 蓝图：使用NMF为文档创建主题模型

在scikit-learn中为演讲执行这种分解非常容易。由于（几乎）所有主题模型都需要主题数量作为参数，我们任意选择10个主题（这后来被证明是一个不错的选择）：

```
from sklearn.decomposition import NMF

nmf_text_model = NMF(n_components=10, random_state=42)
W_text_matrix = nmf_text_model.fit_transform(tfidf_text_vectors)
H_text_matrix = nmf_text_model.components_
```

与TfidfVectorizer类似，NMF也有一个fit_transform方法，返回一个正因子矩阵。另一个因子可以通过NMF类的components_成员变量访问。

主题是单词分布。我们现在将分析这个分布，看看是否能找到主题的解释。看一下图8-1，我们需要考虑H矩阵，并找到每行（主题）中最大值的索引，然后将其用作词汇表中的查找索引。由于这对所有主题模型都有帮助，我们定义一个输出摘要的函数：

```
def display_topics(model, features, no_top_words=5):
    for topic, word_vector in enumerate(model.components_):
        total = word_vector.sum()
        largest = word_vector.argsort()[::-1] # 反转排序顺序
        print("\nTopic %02d" % topic)
        for i in range(0, no_top_words):
            print("  %s (%2.2f)" % (features[largest[i]],
                                   word_vector[largest[i]]*100.0/total))
```

调用此函数，我们得到NMF在演讲中检测到的主题的很好摘要（数字是单词对各自主题的百分比贡献）：

```
display_topics(nmf_text_model, tfidf_text_vectorizer.get_feature_names())
```

输出：

**主题 00**
co (0.79)
operation (0.65)
disarmament (0.36)
nuclear (0.34)
relations (0.25)

**主题 01**
terrorism (0.38)
challenges (0.32)
sustainable (0.30)
millennium (0.29)
reform (0.28)

**主题 02**
africa (1.15)
african (0.82)
south (0.63)
namibia (0.36)
delegation (0.30)

**主题 03**
arab (1.02)
israel (0.89)
palestinian (0.60)
lebanon (0.54)
israeli (0.54)

**主题 04**
american (0.33)
america (0.31)
latin (0.31)
panama (0.21)
bolivia (0.21)

**主题 05**
pacific (1.55)
islands (1.23)
solomon (0.86)
island (0.82)
fiji (0.71)

**主题 06**
soviet (0.81)
republic (0.78)
nuclear (0.68)
viet (0.64)
socialist (0.63)

**主题 07**
guinea (4.26)
equatorial (1.75)
bissau (1.53)
papua (1.47)
republic (0.57)

**主题 08**
european (0.61)
europe (0.44)
cooperation (0.39)
bosnia (0.34)
herzegovina (0.30)

**主题 09**
caribbean (0.98)
small (0.66)
bahamas (0.63)
saint (0.63)
barbados (0.61)

主题00和主题01看起来非常有前景，因为人们在谈论核裁军和恐怖主义。这些绝对是联合国大会辩论中的真实主题。

然而，随后的主题或多或少地聚焦于世界不同地区。这是由于演讲者主要提及自己的国家和邻国。这在主题03中尤为明显，它反映了中东的冲突。

看看单词对主题的贡献百分比也很有趣。由于单词数量众多，除了主题07中的*guinea*，单个贡献相当小。正如我们稍后将看到的，主题内单词的百分比是主题模型质量的一个良好指标。如果主题内的百分比迅速下降，则该主题定义良好，而缓慢下降的单词概率则表明主题不够突出。直观地找出主题分离得有多好要困难得多；我们稍后会看看这一点。

找出主题有多“大”会很有趣，即有多少文档可以主要分配给每个主题。这可以使用文档-主题矩阵计算，通过对所有文档的各个主题贡献求和。将它们除以总和并乘以100，即可得到百分比值：

```
W_text_matrix.sum(axis=0)/W_text_matrix.sum()*100.0
```

输出：

```
array([11.13926287, 17.07197914, 13.64509781, 10.18184685, 11.43081404,
       5.94072639,  7.89602474,  4.17282682, 11.83871081,  6.68271054])
```

我们可以很容易地看到，主题有大有小，但基本上没有异常值。分布均匀是一个质量指标。如果你的主题模型中，例如，有一两个主题比其他所有主题都大得多，你可能应该调整主题的数量。

在下一节中，我们将使用演讲的段落作为主题建模的实体，并尝试找出这是否会改善主题。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_235_0.png)

## 蓝图：使用NMF为段落创建主题模型

在联合国大会辩论中，与许多其他文本一样，不同的主题常常混合在一起，主题建模算法很难找到单个演讲的共同主题。尤其是在较长的文本中，文档经常不只涵盖一个主题，而是多个主题。我们该如何处理这个问题？一个想法是在文档中找到更小的、从主题角度看更连贯的实体。

在我们的语料库中，段落是演讲的自然细分，我们可以假设演讲者试图在一个段落内坚持一个主题。在许多文档中，段落是一个很好的候选（如果它们可以被识别为段落的话），而且我们已经准备好了相应的TF-IDF向量。让我们尝试计算它们的主题模型：

```
nmf_para_model = NMF(n_components=10, random_state=42)
W_para_matrix = nmf_para_model.fit_transform(tfidf_para_vectors)
H_para_matrix = nmf_para_model.components_
```

我们之前开发的`display_topics`函数可以用来查找主题的内容：

```
display_topics(nmf_para_model, tfidf_para_vectorizer.get_feature_names())
```

输出：

| 主题 00 | 主题 01 | 主题 02 | 主题 03 | 主题 04 |
|---|---|---|---|---|
| 国家 (5.63) | 大会 (2.87) | 国家 (4.44) | 人民 (1.36) | 核 (4.93) |
| 联合 (5.52) | 会议 (2.83) | 发展中 (2.49) | 和平 (1.34) | 武器 (3.27) |
| 组织 (1.27) | 大会 (2.81) | 经济 (1.49) | 东方 (1.28) | 裁军 (2.01) |
| 国家 (1.03) | 先生 (1.98) | 发达 (1.35) | 中部 (1.17) | 条约 (1.70) |
| 宪章 (0.93) | 主席 (1.81) | 贸易 (0.92) | 巴勒斯坦 (1.14) | 扩散 (1.46) |
| **主题 05** | **主题 06** | **主题 07** | **主题 08** | **主题 09** |
| 权利 (6.49) | 非洲 (3.83) | 安全 (6.13) | 国际 (2.05) | 发展 (4.47) |
| 人权 (6.18) | 南部 (3.32) | 理事会 (5.88) | 世界 (1.50) | 可持续 (1.18) |
| 尊重 (1.15) | 非洲 (1.70) | 常任 (1.50) | 社区 (0.92) | 经济 (1.07) |
| 基本 (0.86) | 纳米比亚 (1.38) | 改革 (1.48) | 新 (0.77) | 社会 (1.00) |
| 普遍 (0.82) | 种族隔离 (1.19) | 和平 (1.30) | 和平 (0.67) | 目标 (0.93) |

与之前对演讲进行主题建模的结果相比，我们几乎失去了除南非和中东以外的所有国家或地区。这些是由于地区冲突引起了世界其他地区的兴趣。段落中的主题，如“人权”、“国际关系”、“发展中国家”、“核武器”、“安全理事会”、“世界和平”和“可持续发展”（最后一个可能只是最近才出现），与演讲的主题相比，看起来合理得多。看一下单词的百分比值，我们可以观察到它们下降得更快，主题也更加突出。

## 潜在语义分析/索引

另一种执行主题建模的算法基于所谓的奇异值分解（SVD），这是线性代数中的另一种方法。

从图形上看，可以将SVD构想为重新排列文档和单词，以揭示文档-词矩阵中的块结构。在topicmodels.info上有一个关于该过程的很好的可视化。图8-2展示了文档-词矩阵的起始状态和最终得到的块对角形式。

利用主轴定理，正交的$n \times n$矩阵具有特征值分解。不幸的是，我们没有正交的方阵文档-词矩阵（除了罕见的情况）。因此，我们需要一种称为*奇异值分解*的推广。在其最一般的形式中，该定理指出，任何$m \times n$矩阵$\mathbf{V}$都可以分解如下：

```
$$\mathbf{V} = \mathbf{U} \cdot \mathbf{\Sigma} \cdot \mathbf{V}^*$$
```

![](img/2a74631bb6f3184c0f288fb668d3a3ca_237_0.png)

图8-2. 使用SVD进行主题建模的可视化。

$U$是一个$m \times m$的酉矩阵，$V^*$是一个$n \times n$矩阵，$\Sigma$是一个$m \times n$的对角矩阵，包含奇异值。这个方程有精确解，但由于它们需要大量的时间和计算能力来寻找，我们寻找可以快速找到的近似解。近似解通过只考虑最大的奇异值来实现。这导致$\Sigma$成为一个$t \times t$矩阵；相应地，$U$具有$m \times t$维度，$V^*$具有$t \times n$维度。从图形上看，这与非负矩阵分解相似，如图8-3所示。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_238_0.png)

奇异值是$\Sigma$的对角元素。文档-主题关系包含在$U$中，而单词到主题的映射由$V^*$表示。请注意，$U$的元素和$V^*$的元素都不保证为正。贡献的相对大小仍然可以解释，但概率解释不再有效。

## 蓝图：使用SVD为段落创建主题模型

在scikit-learn中，SVD的接口与NMF相同。这次我们直接从段落开始：

```
from sklearn.decomposition import TruncatedSVD

svd_para_model = TruncatedSVD(n_components = 10, random_state=42)
W_svd_para_matrix = svd_para_model.fit_transform(tfidf_para_vectors)
H_svd_para_matrix = svd_para_model.components_
```

我们之前定义的用于评估主题模型的函数也可以使用：

```
display_topics(svd_para_model, tfidf_para_vectorizer.get_feature_names())
```

输出：

**主题 00**
国家 (0.67)
联合 (0.65)
国际 (0.58)
和平 (0.46)
世界 (0.46)

**主题 01**
大会 (14.04)
大会 (13.09)
会议 (12.94)
先生 (10.02)
主席 (8.59)

**主题 02**
国家 (19.15)
发展 (14.61)
经济 (13.91)
发展中 (13.00)
会议 (10.29)

**主题 03**
国家 (4.41)
联合 (4.06)
发展 (0.95)
组织 (0.84)
宪章 (0.80)

**主题 04**
核 (21.13)
武器 (14.01)
裁军 (9.02)
条约 (7.23)
扩散 (6.31)

**主题 05**
权利 (29.50)
人权 (28.81)
核 (9.20)
武器 (6.42)
尊重 (4.98)

**主题 06**
非洲 (8.73)
南部 (8.24)
联合 (3.91)
非洲 (3.71)
国家 (3.41)

**主题 07**
理事会 (14.96)
安全 (13.38)
非洲 (8.50)
南部 (6.11)
非洲 (3.94)

**主题 08**
世界 (48.49)
国际 (41.03)
和平 (32.98)
社区 (23.27)
非洲 (22.00)

**主题 09**
发展 (63.98)
可持续 (20.78)
和平 (20.74)
目标 (15.92)
非洲 (15.61)

大多数结果主题与非负矩阵分解的主题惊人地相似。然而，中东冲突这次没有作为一个单独的主题出现。由于主题-单词映射也可能有负值，归一化因主题而异。只有构成主题的单词的相对大小是相关的。

不要担心负百分比。这些出现是因为SVD不保证W中的值为正，因此单个单词的贡献可能是负的。这意味着出现在文档中的单词“拒绝”相应的主题。

如果我们想确定主题的大小，我们现在需要查看分解的奇异值：

```
svd_para.singular_values_
```

输出：

```
array([68.21400653, 39.20120165, 36.36831431, 33.44682727, 31.76183677,
       30.59557993, 29.14061799, 27.40264054, 26.85684195, 25.90408013])
```

主题的大小也与NMF方法对段落的结果相当吻合。

NMF和SVD都使用文档-词矩阵（应用了TF-IDF变换）作为主题分解的基础。此外，$U$矩阵的维度与$W$相同；$V^*$和$H$也是如此。因此，这两种方法产生相似且可比较的结果也就不足为奇了。由于这些方法计算速度非常快，对于实际项目，我们建议从线性代数方法开始。

我们现在将转向这些基于线性代数的方法，重点关注概率主题模型，这些模型在过去20年中变得非常流行。

## 潜在狄利克雷分配

LDA可以说是当今最突出的主题建模方法。它在过去15年中广受欢迎，并能灵活适应不同的使用场景。

它是如何工作的？

LDA将每篇文档视为由不同主题组成。换句话说，每篇文档是不同主题的混合。同样，主题也是由词语混合而成。为了保持每篇文档的主题数量较少，并且只有少数重要的词语构成主题，LDA最初使用狄利克雷分布，即所谓的狄利克雷先验。这既用于将主题分配给文档，也用于为主题寻找词语。狄利克雷分布确保文档只有少量主题，且主题主要由少量词语定义。假设LDA生成了如前所述的主题分布，一个主题可能由核、条约和裁军等词语组成，而另一个主题则可能由可持续、发展等词语采样而来。

初始分配之后，生成过程开始。它使用主题和词语的狄利克雷分布，并尝试通过随机抽样重新创建原始文档中的词语。这个过程需要迭代多次，因此计算密集。² 另一方面，生成的结果可用于为任何已识别的主题生成文档。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_240_0.png)

## 实践指南：使用LDA为段落创建主题模型

Scikit-learn隐藏了所有这些差异，并使用与其他主题建模方法相同的API：

```python
from sklearn.feature_extraction.text import CountVectorizer

count_para_vectorizer = CountVectorizer(stop_words=stopwords, min_df=5,
                                        max_df=0.7)
count_para_vectors = count_para_vectorizer.fit_transform(paragraph_df["text"])

from sklearn.decomposition import LatentDirichletAllocation

lda_para_model = LatentDirichletAllocation(n_components = 10, random_state=42)
W_lda_para_matrix = lda_para_model.fit_transform(count_para_vectors)
H_lda_para_matrix = lda_para_model.components_
```

² 更详细的描述，请参见维基百科页面。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_241_0.png)

## 等待时间

由于概率抽样，这个过程比NMF和SVD花费的时间要长得多。预计运行时间至少几分钟，甚至几小时。

我们的实用函数可以再次用于可视化段落语料库的潜在主题：

```python
display_topics(lda_para_model, tfidf_para.get_feature_names())
```

输出：

| 主题 00 | 主题 01 | 主题 02 | 主题 03 | 主题 04 |
| :--- | :--- | :--- | :--- | :--- |
| africa (2.38) | republic (1.52) | general (4.22) | human (3.62) | world (2.22) |
| people (1.86) | government (1.39) | assembly (3.63) | rights (3.48) | people (1.14) |
| south (1.57) | united (1.21) | session (3.38) | international (1.83) | countries (0.94) |
| namibia (0.88) | peace (1.16) | president (2.33) | law (1.01) | years (0.88) |
| regime (0.75) | people (1.02) | mr (2.32) | terrorism (0.99) | today (0.66) |
| 主题 05 | 主题 06 | 主题 07 | 主题 08 | 主题 09 |
| peace (1.76) | countries (3.19) | nuclear (3.14) | nations (5.50) | international (1.96) |
| security (1.63) | development (2.70) | weapons (2.32) | united (5.11) | world (1.91) |
| east (1.34) | economic (2.22) | disarmament (1.82) | international (1.46) | peace (1.60) |
| middle (1.34) | developing (1.61) | states (1.47) | security (1.45) | economic (1.00) |
| israel (1.24) | international (1.45) | arms (1.46) | organization (1.44) | relations (0.99) |

有趣的是，与之前描述的线性代数方法相比，LDA生成了完全不同的主题结构。*People*（人民）是三个相当不同的主题中最突出的词语。在主题04中，南非与以色列和巴勒斯坦相关，而在主题00中，塞浦路斯、阿富汗和伊拉克相关。这不容易解释。这也反映在主题词语权重缓慢下降的趋势上。

其他主题更容易理解，例如气候变化、核武器、选举、发展中国家和组织问题。

在这个例子中，LDA并没有比NMF或SVD产生好得多的结果。然而，由于抽样过程，LDA不仅限于抽样仅由词语组成的主题。有几种变体，例如作者-主题模型，也可以抽样分类特征。此外，由于LDA领域有大量研究进行，其他想法发布得相当频繁，这大大扩展了该方法的关注范围，远超文本分析（例如，参见Minghui Qiu等人的“It Is Not Just What We Say, But How We Say Them: LDA-based Behavior-Topic Model”或Rahji Abdurehman的“Keyword-Assisted LDA: Exploring New Methods for Supervised Topic Modeling”）。

## 实践指南：可视化LDA结果

由于LDA如此流行，Python中有一个很好的包叫做pyLDAvis，用于可视化LDA结果。³ 幸运的是，它可以直接使用scikit-learn的结果进行可视化。

请注意，这需要一些时间：

```python
import pyLDAvis.sklearn

lda_display = pyLDAvis.sklearn.prepare(lda_para_model, count_para_vectors,
                                       count_para_vectorizer, sort_topics=False)
pyLDAvis.display(lda_display)
```

输出：

![](img/2a74631bb6f3184c0f288fb668d3a3ca_242_0.png)

可视化中提供了大量信息。让我们从主题“气泡”开始，点击一个主题。现在看看红色条形图，它们象征着当前选中主题中的词语分布。由于条形长度没有快速下降，主题2不是很突出。这与你在第219页“实践指南：使用LDA为段落创建主题模型”表格中看到的效果相同（查看主题1，我们使用了数组索引，而pyLDAvis从1开始枚举主题）。

为了可视化结果，主题从其原始维度（词语数量）通过主成分分析（PCA）映射到两个维度，PCA是一种标准的降维方法。这产生了一个点；添加圆圈是为了看到主题的相对大小。可以通过在准备阶段传递参数`mds="tsne"`来使用T-SNE代替PCA。这会改变主题间距离图，并显示更少重叠的主题气泡。然而，这仅仅是将许多词语维度投影到两个维度进行可视化的产物。因此，查看主题的词语分布，而不是完全信任低维可视化，总是一个好主意。

有趣的是，主题4、6和10（“international”）有很强的重叠，而主题3（“general assembly”）似乎远离所有其他主题。通过将鼠标悬停在其他主题气泡上或点击它们，你可以在右侧查看它们各自的词语分布。虽然并非所有主题都完美分离，但有些主题（如主题1和主题7）远离其他主题。尝试将鼠标悬停在它们上面，你会发现它们的词语内容也彼此不同。对于这样的主题，提取最具代表性的文档并将其用作监督学习的训练集可能是有用的。

pyLDAvis是一个很好的工具，适合在演示文稿中截图使用。尽管它看起来具有探索性，但主题模型中的真正探索是通过修改特征和算法的超参数来进行的。

使用pyLDAvis让我们很好地了解了主题之间的排列关系以及哪些单个词语是重要的。然而，如果我们需要对主题有更定性的理解，我们可以使用额外的可视化。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_243_0.png)

## 实践指南：使用词云显示和比较主题模型

到目前为止，我们使用列表来显示主题模型。通过这种方式，我们可以很好地识别不同主题的突出程度。然而，在许多情况下，主题模型用于让你对语料库的有效性有一个初步印象，并提供更好的可视化。正如我们在第1章中看到的，词云是展示这一点的定性和直观工具。

我们可以直接使用词云来展示我们的主题模型。代码很容易从之前定义的`display_topics`函数推导出来：

³ pyLDAvis必须单独安装，使用`pip install pyldavis`或`conda install pyldavis`。

```python
import matplotlib.pyplot as plt
from wordcloud import WordCloud

def wordcloud_topics(model, features, no_top_words=40):
    for topic, words in enumerate(model.components_):
        size = {}
        largest = words.argsort()[::-1] # 反转排序顺序
        for i in range(0, no_top_words):
            size[features[largest[i]]] = abs(words[largest[i]])
        wc = WordCloud(background_color="white", max_words=100,
                       width=960, height=540)
        wc.generate_from_frequencies(size)
        plt.figure(figsize=(12,12))
        plt.imshow(wc, interpolation='bilinear')
        plt.axis("off")
        # 如果不想保存主题模型，请注释掉下一行
        plt.savefig(f'topic{topic}.png')
```

通过使用此代码，我们可以定性地比较NMF模型（图8-4）和LDA模型（图8-5）的结果。词语越大，表示其在各自主题中越重要。如果许多词语的大小大致相同，则说明该主题不够突出：

```python
wordcloud_topics(nmf_para_model, tfidf_para_vectorizer.get_feature_names())
wordcloud_topics(lda_para_model, count_para_vectorizer.get_feature_names())
```

![](img/2a74631bb6f3184c0f288fb668d3a3ca_244_0.png)

## 词云使用独立缩放

词云中的字体大小在每个主题内独立缩放，因此在得出最终结论之前，用实际数字进行验证非常重要。

现在的展示效果更具说服力。匹配两种方法之间的主题变得容易得多，例如0-NMF与8-LDA。对于大多数主题，这一点相当明显，但也存在差异。1-LDA（“people republic”）在NMF中没有对应项，而9-NMF（“sustainable development”）在LDA中也找不到。

既然我们已经找到了一种很好的主题定性可视化方法，我们现在感兴趣的是主题分布随时间的变化情况。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_245_0.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_245_1.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_245_2.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_245_3.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_245_4.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_245_5.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_245_6.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_245_7.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_245_8.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_245_9.png)

图8-4. 代表NMF主题模型的词云。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_246_0.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_246_1.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_246_2.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_246_3.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_246_4.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_246_5.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_246_6.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_246_7.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_246_8.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_246_9.png)

图8-5. 代表LDA主题模型的词云。

## 蓝图：计算文档的主题分布和时间演变

正如你在本章开头的分析中所看到的，演讲元数据随时间而变化。这引出了一个有趣的问题：主题分布如何随时间变化。事实证明，这很容易计算，并且很有启发性。

与scikit-learn的向量化器类似，主题模型也有一个`transform`方法，该方法在保持已拟合主题模型不变的情况下，计算现有文档的主题分布。让我们利用这一点，首先将1990年之前的演讲与之后的演讲分开。为此，我们为1990年前后的文档创建NumPy数组：

```python
import numpy as np
before_1990 = np.array(paragraph_df["year"] < 1990)
after_1990 = ~ before_1990
```

然后我们可以计算各自的$W$矩阵：

```python
W_para_matrix_early = nmf_para_model.transform(tfidf_para_vectors[before_1990])
W_para_matrix_late  = nmf_para_model.transform(tfidf_para_vectors[after_1990])
print(W_para_matrix_early.sum(axis=0)/W_para_matrix_early.sum()*100.0)
print(W_para_matrix_late.sum(axis=0)/W_para_matrix_late.sum()*100.0)
```

输出：

```
['9.34', '10.43', '12.18', '12.18', '7.82', '6.05', '12.10', '5.85', '17.36',
 '6.69']
['7.48', '8.34', '9.75', '9.75', '6.26', '4.84', '9.68', '4.68', '13.90',
 '5.36']
```

结果很有趣，因为一些百分比发生了显著变化；具体来说，倒数第二个主题的大小在后期年份要小得多。我们现在将尝试更深入地研究这些主题及其随时间的变化。

让我们尝试计算单个年份的分布，看看是否能找到一种可视化方法来揭示可能的模式：

```python
year_data = []
years = np.unique(paragraph_years)
for year in tqdm(years):
    W_year = nmf_para_model.transform(tfidf_para_vectors[paragraph_years == year])
    year_data.append([year] + list(W_year.sum(axis=0)/W_year.sum()*100.0))
```

为了使图表更直观，我们首先创建一个包含每个主题及其两个最重要词语的列表：

```python
topic_names = []
voc = tfidf_para_vectorizer.get_feature_names()
for topic in nmf_para_model.components_:
    important = topic.argsort()
    top_word = voc[important[-1]] + " " + voc[important[-2]]
    topic_names.append("Topic " + top_word)
```

然后我们将结果与之前的主题作为列名组合到一个DataFrame中，这样我们就可以轻松地进行如下可视化：

```python
df_year = pd.DataFrame(year_data,
                      columns=["year"] + topic_names).set_index("year")
df_year.plot.area()
```

输出：

![](img/2a74631bb6f3184c0f288fb668d3a3ca_248_0.png)

在生成的图表中，你可以看到主题分布如何逐年变化。我们可以认识到，“sustainable development”主题在持续增加，而“south africa”在种族隔离制度结束后失去了关注度。

与展示单个（猜测的）词语的时间发展相比，主题似乎是一个更自然的实体，因为它们源于文本语料库本身。请注意，此图表完全是用无监督方法生成的，因此没有偏差。所有信息都已存在于辩论数据中；我们只是将其揭示出来。

到目前为止，我们一直专门使用scikit-learn进行主题建模。在Python生态系统中，有一个专门用于主题建模的库叫做Gensim，我们现在将对其进行研究。

## 使用Gensim进行主题建模

除了scikit-learn，*Gensim*是另一个在Python中执行主题建模的流行工具。与scikit-learn相比，它提供了更多用于计算主题模型的算法，并且还可以提供关于模型质量的估计。

## 蓝图：为Gensim准备数据

在我们开始计算Gensim模型之前，我们必须准备数据。不幸的是，其API和术语与scikit-learn不同。第一步，我们必须准备词汇表。Gensim没有内置的分词器，它期望文档语料库的每一行都已经被分词：

```python
### 创建已分词的文档
gensim_paragraphs = [[w for w in re.findall(r'\b\w+\b', paragraph.lower())
                     if w not in stopwords]
                    for paragraph in paragraph_df["text"]]
```

分词后，我们可以用这些已分词的文档初始化Gensim词典。可以将词典视为从词语到列的映射（就像我们在第2章中使用的特征）：

```python
from gensim.corpora import Dictionary
dict_gensim_para = Dictionary(gensim_paragraphs)
```

类似于scikit-learn的TfidfVectorizer，我们可以通过过滤出现频率不够高或过高的词语来缩减词汇量。为了保持维度较低，我们选择一个最小值5，即词语必须至少出现在5个文档中，但不能超过70%的文档。正如我们在第2章中看到的，这些参数可以优化，并且需要一些实验。

在Gensim中，这是通过参数`no_below`和`no_above`的过滤器实现的（在scikit-learn中，类似的是`min_df`和`max_df`）：

```python
dict_gensim_para.filter_extremes(no_below=5, no_above=0.7)
```

词典准备好后，我们现在可以使用Gensim来计算词袋矩阵（在Gensim中称为*语料库*，但我们将坚持使用当前的术语）：

```python
bow_gensim_para = [dict_gensim_para.doc2bow(paragraph)
                   for paragraph in gensim_paragraphs]
```

最后，我们可以执行TF-IDF转换。第一行拟合词袋模型，而第二行转换权重：
```

from gensim.models import TfidfModel
tfidf_gensim_para = TfidfModel(bow_gensim_para)
vectors_gensim_para = tfidf_gensim_para[bow_gensim_para]

`vectors_gensim_para` 矩阵是我们将在所有后续使用 Gensim 进行主题建模任务中使用的矩阵。

## 蓝图：使用 Gensim 执行非负矩阵分解

让我们首先检查 NMF 的结果，看看我们是否能复现 scikit-learn 的结果：

```
from gensim.models.nmf import Nmf
nmf_gensim_para = Nmf(vectors_gensim_para, num_topics=10,
                     id2word=dict_gensim_para, kappa=0.1, eval_every=5)
```

评估可能需要一些时间。虽然 Gensim 提供了 `show_topics` 方法来直接显示主题，但我们有一个不同的实现，使其看起来像 scikit-learn 的结果，以便于比较：

```
display_topics_gensim(nmf_gensim_para)
```

输出：

主题 00
nations (0.03)
united (0.02)
human (0.02)
rights (0.02)
role (0.01)

主题 01
africa (0.02)
south (0.02)
people (0.02)
government (0.01)
republic (0.01)

主题 02
economic (0.01)
development (0.01)
countries (0.01)
social (0.01)
international (0.01)

主题 03
countries (0.02)
developing (0.02)
resources (0.01)
sea (0.01)
developed (0.01)

主题 04
israel (0.02)
arab (0.02)
palestinian (0.02)
council (0.01)
security (0.01)

主题 05
organization (0.02)
charter (0.02)
principles (0.02)
member (0.01)
respect (0.01)

主题 06
problem (0.01)
solution (0.01)
east (0.01)
situation (0.01)
problems (0.01)

主题 07
nuclear (0.02)
co (0.02)
operation (0.02)
disarmament (0.02)
weapons (0.02)

主题 08
session (0.02)
general (0.02)
assembly (0.02)
mr (0.02)
president (0.02)

主题 09
world (0.02)
peace (0.02)
peoples (0.02)
security (0.01)
states (0.01)

NMF 也是一种统计方法，因此结果不应该与我们用 scikit-learn 计算的结果完全相同，但它们足够相似。Gensim 有计算主题模型连贯性分数的代码，这是一个质量指标。让我们试试：

```
from gensim.models.coherencemodel import CoherenceModel

nmf_gensim_para_coherence = CoherenceModel(model=nmf_gensim_para,
    texts=gensim_paragraphs,
    dictionary=dict_gensim_para,
    coherence='c_v')
nmf_gensim_para_coherence_score = nmf_gensim_para_coherence.get_coherence()
print(nmf_gensim_para_coherence_score)
```

输出：

0.6500661701098243

分数随主题数量而变化。如果你想找到最优的主题数量，一个常见的方法是运行不同值的 NMF，计算连贯性分数，并取使分数最大化的主题数量。

让我们对 LDA 做同样的事情，并比较质量指标。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_251_0.png)

## 蓝图：使用 Gensim 的 LDA

如果我们准备好数据，使用 Gensim 运行 LDA 就像使用 NMF 一样简单。`LdaModel` 类有很多参数用于调整模型；我们这里使用推荐的值：

```
from gensim.models import LdaModel
lda_gensim_para = LdaModel(corpus=bow_gensim_para, id2word=dict_gensim_para,
    chunksize=2000, alpha='auto', eta='auto', iterations=400, num_topics=10,
    passes=20, eval_every=None, random_state=42)
```

我们对主题的词分布感兴趣：

```
display_topics_gensim(lda_gensim_para)
```

输出：

| 主题 00 | 主题 01 | 主题 02 | 主题 03 | 主题 04 |
|---|---|---|---|---|
| climate (0.12) | country (0.05) | nations (0.10) | international (0.03) | africa (0.06) |
| convention (0.03) | people (0.05) | united (0.10) | community (0.01) | african (0.06) |
| pacific (0.02) | government (0.03) | human (0.04) | efforts (0.01) | continent (0.02) |
| environmental (0.02) | national (0.02) | security (0.03) | new (0.01) | terrorist (0.02) |
| sea (0.02) | support (0.02) | rights (0.03) | global (0.01) | crimes (0.02) |
| **主题 05** | **主题 06** | **主题 07** | **主题 08** | **主题 09** |
| world (0.05) | peace (0.03) | south (0.10) | general (0.10) | development (0.07) |
| years (0.02) | conflict (0.02) | sudan (0.05) | assembly (0.09) | countries (0.05) |
| today (0.02) | region (0.02) | china (0.04) | session (0.05) | economic (0.03) |
| peace (0.01) | people (0.02) | asia (0.04) | president (0.04) | sustainable (0.02) |
| time (0.01) | state (0.02) | somalia (0.04) | secretary (0.04) | 2015 (0.02) |

这些主题不像 NMF 生成的那样容易解释。如前所述检查连贯性分数，我们发现一个较低的分数 0.45270703180962374。Gensim 还允许我们计算 LDA 模型的困惑度分数。困惑度衡量概率模型预测样本的好坏。当我们执行 `lda_gensim_para.log_perplexity(vectors_gensim_para)` 时，我们得到一个困惑度分数 -9.70558947109483。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_252_0.png)

## 蓝图：计算连贯性分数

Gensim 也可以计算主题连贯性。该方法本身是一个四阶段过程，包括分割、概率估计、确认度量计算和聚合。幸运的是，Gensim 有一个 `CoherenceModel` 类封装了所有这些单一任务，我们可以直接使用它：

```
from gensim.models.coherencemodel import CoherenceModel

lda_gensim_para_coherence = CoherenceModel(model=lda_gensim_para,
    texts=gensim_paragraphs, dictionary=dict_gensim_para, coherence='c_v')
lda_gensim_para_coherence_score = lda_gensim_para_coherence.get_coherence()
print(lda_gensim_para_coherence_score)
```

输出：

0.5444930496493174

用 NMF 替换 LDA，我们可以为我们的 NMF 模型计算相同的分数：

```
nmf_gensim_para_coherence = CoherenceModel(model=nmf_gensim_para,
    texts=gensim_paragraphs, dictionary=dict_gensim_para, coherence='c_v')
nmf_gensim_para_coherence_score = nmf_gensim_para_coherence.get_coherence()
print(nmf_gensim_para_coherence_score)
```

输出：

0.6505110480127619

分数要高得多，这意味着 NMF 模型比 LDA 更好地近似了真实主题。

计算 LDA 各个主题的连贯性分数甚至更容易，因为它直接由 LDA 模型支持。让我们先看看平均值：

```
top_topics = lda_gensim_para.top_topics(vectors_gensim_para, topn=5)
avg_topic_coherence = sum([t[1] for t in top_topics]) / len(top_topics)
print('Average topic coherence: %.4f.' % avg_topic_coherence)
```

输出：

Average topic coherence: -2.4709.

我们也对各个主题的连贯性分数感兴趣，这包含在 `top_topics` 中。然而，输出很冗长（检查一下！），所以我们尝试通过只打印连贯性分数和主题中最重要的词来稍微压缩一下：

```
[(t[1], " ".join([w[1] for w in t[0]])) for t in top_topics]
```

输出：

```
[(-1.5361194241843663, 'general assembly session president secretary'),
 (-1.7014902754187737, 'nations united human security rights'),
 (-1.8485895463251694, 'country people government national support'),
 (-1.9729985026779555, 'peace conflict region people state'),
 (-1.9743434414778658, 'world years today peace time'),
 (-2.0202823396586433, 'international community efforts new global'),
 (-2.7269347656599225, 'development countries economic sustainable 2015'),
 (-2.9089975883502706, 'climate convention pacific environmental sea'),
 (-3.8680684770508753, 'africa african continent terrorist crimes'),
 (-4.1515707817343195, 'south sudan china asia somalia')]
```

使用 Gensim 可以轻松计算主题模型的连贯性分数。绝对值难以解释，但改变方法（NMF 与 LDA）或主题数量可以让你了解在主题模型中想要采取的方向。连贯性分数和连贯性模型是 Gensim 的一大优势，因为它们（尚未）包含在 scikit-learn 中。

由于很难估计“正确”的主题数量，我们现在来看一种创建层次模型且不需要固定主题数量作为参数的方法。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_253_0.png)

## 蓝图：寻找最优主题数量

在前面的部分中，我们一直使用 10 个主题。到目前为止，我们还没有将这个主题模型的质量与具有更低或更高主题数量的不同模型进行比较。我们希望以结构化的方式找到最优的主题数量，而无需深入解释每种组合。

事实证明有一种方法可以实现这一点。主题模型的“质量”可以通过之前引入的连贯性分数来衡量。为了找到最佳的连贯性分数，我们现在将使用 LDA 模型计算不同主题数量的分数。我们将尝试找到最高分数，这应该能给我们最优的主题数量：

from gensim.models.ldamulticore import LdaMulticore
lda_para_model_n = []
for n in tqdm(range(5, 21)):
    lda_model = LdaMulticore(corpus=bow_gensim_para, id2word=dict_gensim_para,
                             chunksize=2000, eta='auto', iterations=400,
                             num_topics=n, passes=20, eval_every=None,
                             random_state=42)
    lda_coherence = CoherenceModel(model=lda_model, texts=gensim_paragraphs,
                                   dictionary=dict_gensim_para, coherence='c_v')
    lda_para_model_n.append((n, lda_model, lda_coherence.get_coherence()))

![](img/2a74631bb6f3184c0f288fb668d3a3ca_254_0.png)

## 一致性计算耗时较长

计算LDA模型（以及一致性）在计算上代价高昂，因此在实际应用中，最好优化算法，只计算最少量的模型和困惑度。有时，只计算少数几个主题数的一致性分数可能是有意义的。

现在我们可以选择哪个主题数能产生良好的一致性分数。请注意，通常分数会随着主题数的增加而增长。选择过多的主题会使解释变得困难：

```
pd.DataFrame(lda_para_model_n, columns=["n", "model", "coherence"]).set_index("n")[["coherence"]].plot(figsize=(16,9))
```

输出：

![](img/2a74631bb6f3184c0f288fb668d3a3ca_254_1.png)

总体而言，图表随着主题数的增加而增长，这几乎总是如此。然而，我们可以看到在13和17个主题处出现了“峰值”，因此这些数字看起来是不错的选择。我们将可视化17个主题的结果：

```
display_topics_gensim(lda_para_model_n[12][1])
```

输出：

| 主题 00 | 主题 01 | 主题 02 | 主题 03 | 主题 04 | 主题 05 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| peace (0.02) | general (0.05) | united (0.04) | nations (0.07) | development (0.03) | international (0.03) |
| international (0.02) | assembly (0.04) | nations (0.04) | united (0.07) | general (0.02) | terrorism (0.03) |
| cooperation (0.01) | session (0.03) | states (0.03) | security (0.03) | conference (0.02) | states (0.01) |
| countries (0.01) | president (0.03) | european (0.02) | council (0.02) | assembly (0.02) | iraq (0.01) |
| region (0.01) | mr (0.03) | union (0.02) | international (0.02) | sustainable (0.01) | acts (0.01) |
| **主题 06** | **主题 07** | **主题 08** | **主题 09** | **主题 10** | **主题 11** |
| peace (0.03) | africa (0.08) | states (0.04) | world (0.03) | human (0.07) | climate (0.03) |
| east (0.02) | south (0.05) | small (0.04) | international (0.02) | rights (0.06) | change (0.03) |
| middle (0.02) | african (0.05) | island (0.03) | problems (0.01) | law (0.02) | global (0.02) |
| israel (0.02) | namibia (0.02) | sea (0.02) | war (0.01) | respect (0.02) | environment (0.01) |
| solution (0.01) | republic (0.01) | pacific (0.02) | peace (0.01) | international (0.01) | energy (0.01) |
| **主题 12** | **主题 13** | **主题 14** | **主题 15** | **主题 16** | |
| world (0.03) | people (0.03) | people (0.02) | countries (0.05) | nuclear (0.06) | |
| people (0.02) | independence (0.02) | country (0.02) | development (0.03) | weapons (0.04) | |
| future (0.01) | peoples (0.02) | government (0.02) | economic (0.03) | disarmament (0.03) | |
| years (0.01) | struggle (0.01) | humanitarian (0.01) | developing (0.02) | arms (0.03) | |
| today (0.01) | countries (0.01) | refugees (0.01) | trade (0.01) | treaty (0.02) | |

大多数主题都易于解释，但也有不少主题（如0、3、8）比较困难，因为它们包含许多权重较小但差异不大的词语。那么，17个主题的主题模型是否更容易解释呢？并非如此。一致性度量更高，但这并不一定意味着解释性更明显。换句话说，如果主题数变得太大，仅仅依赖一致性分数可能是危险的。尽管理论上更高的一致性应该有助于提高可解释性，但这往往是一个权衡，选择较小的主题数可以使事情变得更容易。回顾一致性图表，10似乎是一个不错的值，因为它是一致性分数的一个*局部最大值*。

由于显然很难找到“正确”的主题数，我们现在将介绍一种创建层次模型的方法，这种方法不需要将固定的主题数作为参数。

## 蓝图：使用Gensim创建层次狄利克雷过程

退一步，回顾一下第230页“蓝图：使用Gensim进行LDA”中的主题可视化。主题的大小差异很大，有些主题有很大的重叠。如果结果能先给出一些宽泛的主题，然后在其下给出一些子主题，那就太好了。这正是层次狄利克雷过程（HDP）的核心思想。层次主题模型应该先给出几个分离良好的宽泛主题，然后通过添加更多词语并获得更细分的主题定义来深入细节。

HDP仍然相当新，尚未得到广泛分析。Gensim也常用于研究，并集成了一个实验性的HDP实现。由于我们可以直接使用已有的向量化，尝试它并不复杂。请注意，我们再次使用词袋向量化，因为狄利克雷过程本身能正确处理高频词：

```
from gensim.models import HdpModel
hdp_gensim_para = HdpModel(corpus=bow_gensim_para, id2word=dict_gensim_para)
```

HDP可以估计主题数，并能显示它识别出的所有主题：

```
hdp_gensim_para.print_topics(num_words=10)
```

输出：

| prob0 | word0 | prob1 | word1 | prob2 | word2 | prob3 | word3 | prob4 | word4 | prob5 | word5 | prob6 | word6 | prob7 | word7 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 0.015 | nations | 0.014 | united | 0.012 | international | 0.010 | world | 0.009 | countries | 0.009 | peace | 0.007 | states | 0.006 | security |
| 1 | 0.010 | united | 0.009 | international | 0.009 | nations | 0.008 | nuclear | 0.008 | world | 0.008 | states | 0.008 | people | 0.007 | countries |
| 2 | 0.017 | countries | 0.013 | development | 0.012 | international | 0.011 | economic | 0.011 | world | 0.009 | nations | 0.008 | united | 0.007 | developing |
| 3 | 0.010 | nations | 0.010 | united | 0.009 | international | 0.009 | countries | 0.009 | general | 0.009 | world | 0.007 | assembly | 0.007 | session |
| 4 | 0.011 | international | 0.010 | peace | 0.009 | united | 0.009 | nations | 0.008 | people | 0.007 | world | 0.007 | countries | 0.006 | security |
| 5 | 0.010 | international | 0.010 | united | 0.010 | nations | 0.009 | peace | 0.008 | countries | 0.007 | world | 0.006 | people | 0.006 | security |
| 6 | 0.012 | international | 0.010 | nations | 0.010 | united | 0.008 | countries | 0.008 | world | 0.006 | peace | 0.006 | people | 0.006 | states |
| 7 | 0.011 | international | 0.010 | nations | 0.010 | united | 0.009 | countries | 0.009 | world | 0.007 | peace | 0.006 | economic | 0.006 | states |
| 8 | 0.011 | international | 0.010 | nations | 0.010 | united | 0.008 | world | 0.008 | countries | 0.007 | peace | 0.006 | people | 0.006 | states |
| 9 | 0.011 | international | 0.010 | nations | 0.010 | united | 0.008 | world | 0.008 | countries | 0.007 | peace | 0.006 | states | 0.006 | people |
| 10 | 0.010 | international | 0.010 | nations | 0.010 | united | 0.008 | world | 0.007 | peace | 0.007 | countries | 0.006 | people | 0.006 | states |
| 11 | 0.011 | nations | 0.011 | united | 0.010 | international | 0.008 | world | 0.007 | peace | 0.007 | countries | 0.006 | states | 0.006 | people |
| 12 | 0.011 | nations | 0.010 | united | 0.010 | international | 0.008 | world | 0.007 | countries | 0.007 | peace | 0.005 | people | 0.005 | states |
| 13 | 0.011 | nations | 0.010 | united | 0.010 | international | 0.008 | world | 0.007 | countries | 0.007 | peace | 0.005 | people | 0.005 | development |
| 14 | 0.010 | nations | 0.010 | international | 0.010 | united | 0.008 | world | 0.008 | countries | 0.007 | peace | 0.005 | development | 0.005 | states |
| 15 | 0.011 | nations | 0.011 | united | 0.010 | international | 0.008 | world | 0.007 | peace | 0.007 | countries | 0.006 | states | 0.005 | security |
| 16 | 0.011 | nations | 0.011 | united | 0.010 | international | 0.008 | world | 0.007 | peace | 0.007 | countries | 0.005 | security | 0.005 | states |
| 17 | 0.011 | nations | 0.010 | united | 0.010 | international | 0.008 | world | 0.007 | countries | 0.007 | peace | 0.005 | development | 0.005 | states |
| 18 | 0.011 | nations | 0.010 | united | 0.010 | international | 0.008 | world | 0.007 | peace | 0.007 | countries | 0.005 | development | 0.005 | security |
| 19 | 0.011 | nations | 0.010 | united | 0.010 | international | 0.008 | world | 0.007 | peace | 0.007 | countries | 0.005 | security | 0.005 | development |

结果有时难以理解。可以先执行一个仅包含少量主题的“粗略”主题建模作为选项。如果你发现某个主题非常大，或者怀疑它可能包含子主题，你可以创建一个原始语料库的子集，其中仅包含那些显著混合了该主题的文档。这需要一些手动交互，但通常比HDP能产生更好的结果。在目前的发展阶段，我们不建议完全依赖HDP。

主题建模专注于揭示大量文档语料库的主题结构。由于所有文档都被建模为不同主题的混合，它们并不适合将文档精确分配到一个主题。这可以通过聚类来实现。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_257_0.png)

## 蓝图：使用聚类揭示文本数据的结构

除了主题建模，还有许多其他无监督方法。并非所有方法都适用于文本数据，但许多聚类算法可以使用。与主题建模相比，重要的是要知道每个文档（或段落）都被分配到**恰好一个**聚类。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_257_1.png)

## 聚类适用于单一典型文本

在我们的案例中，一个合理的假设是每个文档属于恰好一个聚类，因为一个段落中可能不包含太多不同的内容。对于较大的文本片段，我们更倾向于使用主题建模来考虑可能的混合情况。

大多数聚类方法需要将聚类数量作为参数，而少数方法（如均值漂移）可以猜测正确的聚类数量。后者的大多数方法在处理稀疏数据时效果不佳，因此不适合文本分析。在我们的案例中，我们决定使用k-means聚类，但birch或谱聚类应该也能以类似方式工作。关于k-means算法如何工作，有一些很好的解释。⁴

> 4 例如，参见Andrey A. Shabalin的[k-means聚类页面](http://shabal.in/visuals/kmeans/1.html)或Naftali Harris的[“可视化K-Means聚类”](http://www.naftaliharris.com/blog/visualizing-k-means-clustering/)。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_258_0.png)

## 聚类比主题建模慢得多

对于大多数算法，聚类需要相当长的时间，甚至比LDA还要长得多。因此，在执行下一个代码片段中的聚类时，请准备好等待大约一个小时。

scikit-learn的聚类API与我们之前在主题模型中看到的类似：

```
from sklearn.cluster import KMeans
k_means_text = KMeans(n_clusters=10, random_state=42)
k_means_text.fit(tfidf_para_vectors)

KMeans(n_clusters=10, random_state=42)
```

但现在要找出有多少段落属于哪个聚类要容易得多。所有必要的信息都在`k_means_para`对象的`labels_`字段中。对于每个文档，它包含聚类算法分配的标签：

```
np.unique(k_means_para.labels_, return_counts=True)
```

输出：

```
(array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9], dtype=int32),
array([133370, 41705, 12396, 9142, 12674, 21080, 19727, 10563,
       10437, 11116]))
```

在许多情况下，你可能已经发现了一些概念性问题。如果数据异质性太强，大多数聚类往往很小（包含相对较小的词汇表），并伴随一个吸收所有其余部分的大聚类。幸运的是（并且由于段落较短），这里的情况并非如此；聚类0比其他聚类大得多，但并非数量级上的差异。让我们用y轴显示聚类大小来可视化分布（图8-6）：

```
sizes = []
for i in range(10):
    sizes.append({"cluster": i, "size": np.sum(k_means_para.labels_==i)})
pd.DataFrame(sizes).set_index("cluster").plot.bar(figsize=(16,9))
```

可视化聚类的方式与主题模型类似。然而，我们必须手动计算各个特征的贡献。为此，我们将聚类中所有文档的TF-IDF向量相加，并仅保留最大的值。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_259_0.png)

图8-6. 聚类大小的可视化。

这些是它们对应单词的权重。事实上，与之前的代码相比，这是唯一的更改：

```
python
def wordcloud_clusters(model, vectors, features, no_top_words=40):
    for cluster in np.unique(model.labels_):
        size = {}
        words = vectors[model.labels_ == cluster].sum(axis=0).A[0]
        largest = words.argsort()[::-1] # 反转排序顺序
        for i in range(0, no_top_words):
            size[features[largest[i]]] = abs(words[largest[i]])
        wc = WordCloud(background_color="white", max_words=100,
                       width=960, height=540)
        wc.generate_from_frequencies(size)
        plt.figure(figsize=(12,12))
        plt.imshow(wc, interpolation='bilinear')
        plt.axis("off")
        # 如果你不想保存主题模型，请注释掉下一行
        plt.savefig(f'cluster{cluster}.png')

wordcloud_clusters(k_means_para, tfidf_para_vectors,
                   tfidf_para_vectorizer.get_feature_names())
```

输出：

![](img/2a74631bb6f3184c0f288fb668d3a3ca_260_0.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_260_1.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_260_2.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_260_3.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_260_4.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_260_5.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_260_6.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_260_7.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_260_8.png)

![](img/2a74631bb6f3184c0f288fb668d3a3ca_260_9.png)

如你所见，结果（幸运地）与各种主题建模方法没有太大差异；你可能会识别出核武器、南非、联合国大会等主题。然而，请注意聚类更为突出。换句话说，它们有更具体的单词。不幸的是，对于最大的聚类1来说并非如此，它没有明确的方向，但有许多大小相似的单词。这是聚类算法与主题建模相比的典型现象。

聚类计算可能需要相当长的时间，尤其是与NMF主题模型相比。积极的一面是，我们现在可以自由选择某个聚类中的文档（与主题模型相比，这是明确定义的），并执行额外的、更复杂的操作，例如层次聚类等。

聚类的质量可以通过使用一致性或Calinski-Harabasz分数来计算。这些指标并非针对稀疏数据优化，并且计算时间很长，因此我们在此跳过。

## 进一步思路

在本章中，我们展示了执行主题建模的不同方法。然而，我们只是触及了可能性的皮毛：

- 在向量化过程中添加n-gram是可能的。在scikit-learn中，通过使用`ngram_range`参数可以轻松实现。Gensim有一个专门的Phrases类用于此目的。由于n-gram具有更高的TF-IDF权重，它们可以对主题的特征做出相当大的贡献，并添加大量上下文信息。
- 正如我们使用年份来获得时间相关的主题模型一样，你也可以使用国家或大洲，并找出在其大使演讲中最相关的主题。
- 使用整个演讲而不是段落来计算LDA主题模型的一致性分数，并比较分数。

## 总结与建议

在你的日常工作中，可能会发现无监督方法（如主题建模或聚类）经常被用作理解未知文本语料库内容的首选方法。进一步检查是否选择了正确的特征或是否仍可优化是有用的。

最重要的决策之一是你将计算主题的实体。正如我们的蓝图示例所示，文档并不总是必须是最佳选择，尤其是当它们相当长且由算法可确定的子实体组成时。

找到正确的主题数量始终是一个挑战。通常，这必须通过计算质量指标来迭代解决。一种常用且更务实的方法是尝试一个合理的主题数量，并观察结果是否可以解释。

使用（远）更高的主题数量（如几百个），主题模型通常被用作文本文档降维的技术。通过得到的向量化，可以在潜在空间中计算相似度分数，并且通常比TF-IDF空间中的朴素距离产生更好的结果。

## 结论

主题模型是一种强大的技术，且计算成本不高。因此，它们可以在文本分析中广泛使用。使用它们的首要原因是揭示文档语料库的潜在结构。

主题模型也有助于获取大型未知文本的摘要和结构概览。因此，它们经常在分析开始时被常规使用。

由于存在大量不同的算法和实现，尝试不同的方法并观察哪种方法能为给定的文本语料库产生最佳结果是有意义的。基于线性代数的方法相当快，通过改变主题数量并结合计算相应的质量指标，使得分析成为可能。

在执行主题建模之前以不同方式聚合数据可以导致有趣的变化。正如我们在联合国大会辩论数据集中看到的，段落更合适，因为演讲者一个接一个地谈论一个主题。如果你有一个包含许多作者文本的语料库，将每个作者的所有文本连接起来将为你提供不同类型作者的个性化模型。

## 第9章

## 文本摘要

互联网上每个主题都有海量信息。一次谷歌搜索会返回数百万条包含文本、图片、视频等的搜索结果。即使我们只考虑文本内容，也不可能全部阅读。文本摘要方法能够将文本信息浓缩成几行或一段的简短摘要，使其易于大多数用户消化。文本摘要的应用不仅可以在互联网上找到，还可以在律师助理案件摘要、书籍概要等领域找到。

## 你将学到什么以及我们将构建什么

在本章中，我们将从文本摘要的介绍开始，并概述所使用的方法。我们将分析不同类型的文本数据及其特定特征，这些特征对于确定摘要方法的选择很有用。我们将提供将这些方法应用于不同用例并分析其性能的蓝图。在本章结束时，你将很好地理解不同的文本摘要方法，并能够为任何应用选择正确的方法。

## 文本摘要

你很可能在生活中的某个时刻有意或无意地进行过摘要任务。例如，向朋友讲述你昨晚看过的电影，或者试图向家人解释你的工作。我们都喜欢向外界简要总结我们的经历，分享我们的感受并激励他人。*文本摘要*被定义为用于生成较长文本的简洁摘要，同时传达有用信息且不丢失整体上下文的方法。这是我们非常熟悉的一种方法：在阅读课程教科书、讲义甚至本书时，许多学生会尝试突出重要句子或做简短笔记以捕捉重要概念。自动文本摘要方法允许我们使用计算机来完成这项任务。

摘要方法可以大致分为*抽取式*和*生成式*方法。在抽取式摘要中，识别给定文本中的重要短语或句子，并将它们组合起来形成整个文本的摘要。这些方法通过正确分配权重来识别文本的重要部分，删除可能传达冗余信息的句子，对文本的不同部分进行排序，并将最重要的部分组合成摘要。这些方法选择原始文本的一部分作为摘要，因此虽然每个句子在语法上是准确的，但它可能无法形成一个连贯的段落。

另一方面，生成式摘要方法试图像人类一样进行转述并生成摘要。这通常涉及使用深度神经网络，这些网络能够生成提供文本语法准确摘要的短语和句子，而不仅仅是挑选出重要的单词或句子。然而，训练深度神经网络的过程需要大量的训练数据，并涉及自然语言处理中的多个子领域，如自然语言生成、语义分割等。

生成式摘要方法是一个活跃的研究领域，有多种[方法](https://example.com)旨在改进当前的技术水平。Hugging Face的[Transformers库](https://example.com)提供了一个使用预训练模型执行摘要任务的实现。我们将在[第11章](https://example.com)中更详细地探讨预训练模型和Transformers库的概念。抽取式摘要在许多用例中更受青睐，因为这些方法实现简单且运行速度快。在本章中，我们将重点介绍使用抽取式摘要的蓝图。

假设你正在与一家律师事务所合作，他们希望审查历史案例以帮助准备当前案件。由于案件程序和判决非常长，他们希望生成摘要，并且只在相关时才审查整个案件。这样的摘要有助于他们快速查看多个案件并有效分配时间。我们可以将其视为应用于长篇文本的文本摘要示例。另一个用例可能是媒体公司希望每天早上向其订阅者发送一份通讯，突出前一天的重要事件。客户不喜欢长邮件，因此为每篇文章创建简短摘要对于保持他们的参与度很重要。在这个用例中，你需要总结较短的文本。在处理这些项目时，也许你必须在一个使用Slack或Microsoft Teams等聊天通信工具的团队中工作。有共享的聊天群组（或频道），所有团队成员可以在其中相互通信。如果你离开几个小时去开会，它可能会迅速被大量消息和讨论淹没。作为用户，很难浏览100多条未读消息，而且你无法确定是否错过了重要的内容。在这种情况下，借助自动化机器人来总结这些错过的讨论可能是有益的。

在每个用例中，我们都看到了不同类型的文本，我们希望对其进行摘要。让我们简要地再次介绍它们：

-   以结构化方式编写的长篇文本，包含段落，并分布在多个页面上。示例包括案件程序、研究论文、教科书等。
-   短篇文本，如新闻文章和博客，其中可能包含图像、数据和其他图形元素。
-   多个短篇文本，以对话形式呈现，可能包含表情符号等特殊字符，且结构不太规整。示例包括Twitter讨论串、在线讨论论坛和群组消息应用程序。

每种类型的文本数据呈现信息的方式不同，因此用于摘要一种文本的方法可能不适用于另一种。在我们的蓝图中，我们介绍了适用于这些文本类型的方法，并提供了确定适当方法的指导。

## 抽取式方法

所有抽取式方法都遵循以下三个基本步骤：

1.  创建文本的中间表示。
2.  基于所选表示对句子/短语进行评分。
3.  对句子进行排序和选择，以创建文本的摘要。

虽然大多数蓝图将遵循这些步骤，但它们用于创建中间表示或评分的具体方法会有所不同。

## 数据预处理

在进入实际蓝图之前，我们将重用第3章的蓝图来读取我们想要摘要的给定URL。在这个蓝图中，我们将重点介绍使用文本生成摘要，但你可以学习第3章以获取从URL提取数据的详细概述。文章的输出为了简洁而被缩短；要查看整篇文章，你可以访问该URL：

```python
import reprlib
r = reprlib.Repr()
r.maxstring = 800

url1 = "https://www.reuters.com/article/us-qualcomm-m-a-broadcom-5g/\n        what-is-5g-and-who-are-the-major-players-idUSKCN1GR1IN"
```

article_name1 = download_article(url1)
article1 = parse_article(article_name1)
print ('Article Published on', r.repr(article1['time']))
print (r.repr(article1['text']))

Out:

Article Published on '2018-03-15T11:36:28+0000'
'伦敦/旧金山（路透社）——美国总统唐纳德·特朗普阻止了芯片制造商博通有限公司（AVGO.O）以1170亿美元收购竞争对手高通公司（QCOM.O）的交易，理由是担心这将使中国在下一代移动通信（即5G）领域占据上风。2018年2月28日，在西班牙巴塞罗那举行的世界移动通信大会上，可以看到一个5G标志。路透社/Yves Herman以下是一些事实... 4G无线技术，并且有望在进入5G周期时成为专利持有者的领头羊。华为、诺基亚、爱立信等公司也在竞相积累5G专利，这推动了复杂的交叉许可协议的达成，例如去年年底诺基亚和华为就手机达成的协议。编辑：新加坡的Kim Miyoung和伦敦的Jason Neely我们的标准：汤森路透信托原则。'

![](img/2a74631bb6f3184c0f288fb668d3a3ca_267_0.png)

我们使用`reprlib`包，它允许我们自定义`print`语句的输出。在这种情况下，打印整篇文章的内容没有意义。我们将输出大小限制为800个字符，`reprlib`包会重新格式化输出，显示文章开头和结尾的选定词序列。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_267_1.png)

## 蓝图：使用主题表示法总结文本

让我们先尝试自己总结这篇示例路透社文章。通读之后，我们可以提供以下手动生成的摘要：

5G是下一代无线技术，它将依赖更密集的小型天线阵列，提供比当前4G网络快50或100倍的数据速度。这些新网络不仅应该为手机和计算机提供更快的数据，还应该为汽车、货物、农作物设备等中的整个传感器阵列提供数据。高通公司是当今智能手机通信芯片的主导者，人们担心的是，总部位于新加坡的博通公司的收购可能会导致高通公司削减研发支出，或将公司具有战略重要性的部分剥离给其他买家，包括中国的买家。这将削弱高通公司，从而在5G竞赛中使中国相对于美国占据优势。

作为人类，我们理解文章传达的内容，然后生成我们理解的摘要。然而，算法没有这种理解，因此必须依靠识别重要主题来确定一个句子是否应包含在摘要中。在示例文章中，主题可以是技术、电信和5G等广泛主题，但对算法来说，这不过是一组重要词汇的集合。我们的第一种方法试图区分重要和不那么重要的词汇，从而让我们能够给包含重要词汇的句子赋予更高的排名。

## 使用TF-IDF值识别重要词汇

最简单的方法是根据句子中所有词汇的TF-IDF值的总和来识别重要句子。TF-IDF的详细解释在第5章提供，但在这个蓝图中，我们应用TF-IDF向量化，然后将值聚合到句子级别。我们可以为每个句子生成一个分数，作为该句子中每个词汇的TF-IDF值的总和。这意味着一个高分句子与文章中的其他句子相比，包含许多重要词汇：

```
from sklearn.feature_extraction.text import TfidfVectorizer
from nltk import tokenize

sentences = tokenize.sent_tokenize(article1['text'])
tfidfVectorizer = TfidfVectorizer()
words_tfidf = tfidfVectorizer.fit_transform(sentences)
```

在这种情况下，文章中大约有20个句子，我们选择创建一个仅占原文10%大小的精简摘要（大约两到三个句子）。我们计算每个句子的TF-IDF值总和，并使用`np.argsort`进行排序。此方法按升序对每个句子的索引进行排序，我们使用`[::-1]`反转返回的索引。为了确保与文章呈现的思路流程相同，我们按它们在文章中出现的顺序打印选定的摘要句子。我们可以看到生成的摘要结果，如下所示：

```
### 指定所需摘要句子数量的参数
num_summary_sentence = 3

### 按TF-IDF值总和降序排列句子
sent_sum = words_tfidf.sum(axis=1)
important_sent = np.argsort(sent_sum, axis=0)[::-1]

### 按它们在文章中出现的顺序打印三个最重要的句子
for i in range(0, len(sentences)):
    if i in important_sent[:num_summary_sentence]:
        print (sentences[i])
```

Out:

> 伦敦/旧金山（路透社）——美国总统唐纳德·特朗普阻止了芯片制造商博通有限公司（AVGO.O）以1170亿美元收购竞争对手高通公司（QCOM.O）的交易，理由是担心这将使中国在下一代移动通信（即5G）领域占据上风。
5G网络目前处于最终测试阶段，将依赖更密集的小型天线阵列和云技术，提供比当前4G网络快50或100倍的数据速度，并成为一系列行业的关键基础设施。
美国官员和分析师表示，人们担心的是，总部位于新加坡的博通公司的收购可能会导致高通公司削减研发支出，或将公司具有战略重要性的部分剥离给其他买家，包括中国的买家。

在这种方法中，我们使用TF-IDF值创建文本的中间表示，基于此对句子进行评分，并选择得分最高的三个句子。使用此方法选择的句子与我们之前编写的手动摘要一致，并涵盖了文章的主要观点。一些细微差别，如高通公司在行业中的重要性和5G技术的具体应用，被遗漏了。但这种方法作为一个很好的蓝图，可以快速识别重要句子并自动生成新闻文章的摘要。我们将此蓝图封装为一个函数`tfidf_summary`，该函数在附带的笔记本中定义，并在本章后面重用。

## LSA算法

抽取式摘要中使用的现代方法之一是*潜在语义分析*（LSA）。LSA是一种通用方法，用于主题建模、文档相似性和其他任务。LSA假设意义相近的词汇会出现在相同的文档中。在LSA算法中，我们首先以句子-词矩阵的形式表示整篇文章。文档-词矩阵的概念在第8章中已介绍，我们可以调整该概念以适应句子-词矩阵。每一行代表一个句子，每一列代表一个词汇。此矩阵中每个单元格的值是词频，通常缩放为TF-IDF权重。此方法的目标是通过创建句子-词矩阵的修改表示，将所有词汇缩减为几个主题。为了创建修改后的表示，我们应用非负矩阵分解方法，将该矩阵表示为两个新的、行/列更少的分解矩阵的乘积。您可以参考第8章以更详细地理解此方法。在矩阵分解步骤之后，我们可以通过选择前N个重要主题，然后为每个主题选择最重要的句子来形成摘要，从而生成摘要。

我们不是从头开始应用LSA，而是使用`sumy`包，可以通过命令`pip install sumy`安装。它在同一库中提供了多种摘要方法。该库使用集成的停用词列表，以及来自NLTK的分词器和词干提取器功能，但使其可配置。此外，它还能够从纯文本、HTML和文件中读取输入。这使我们能够快速测试不同的摘要方法，并更改默认配置以适应特定用例。目前，我们将使用默认选项，包括识别前三个句子：¹

```
from sumy.parsers.plaintext import PlaintextParser
from sumy.nlp.tokenizers import Tokenizer
from sumy.nlp.stemmers import Stemmer
from sumy.utils import get_stop_words

from sumy.summarizers.lsa import LsaSummarizer

LANGUAGE = "english"
stemmer = Stemmer(LANGUAGE)

parser = PlaintextParser.from_string(article1['text'], Tokenizer(LANGUAGE))
summarizer = LsaSummarizer(stemmer)
summarizer.stop_words = get_stop_words(LANGUAGE)

for sentence in summarizer(parser.document, num_summary_sentence):
    print (str(sentence))
```

Out:

> 伦敦/旧金山（路透社）——美国总统唐纳德·特朗普阻止了芯片制造商博通有限公司（AVGO.O）以1170亿美元收购竞争对手高通公司（QCOM.O）的交易，理由是担心这将使中国在下一代移动通信（即5G）领域占据上风。
转向新网络有望实现新的移动服务甚至全新的商业模式，但对于未准备好投资转型的国家和行业来说，可能会带来挑战。
美国官员和分析师表示，人们担心的是，总部位于新加坡的博通公司的收购可能会导致高通公司削减研发支出，或将公司具有战略重要性的部分剥离给其他买家，包括中国的买家。

通过分析结果，我们看到与TF-IDF的结果相比，只有一个句子不同，那就是第二个句子。虽然LSA方法选择突出一个关于挑战主题的句子，但TF-IDF方法选择了一个提供更多关于5G信息的句子。在这种情况下，两种方法生成的摘要差异不大，但让我们分析一下这种方法在更长的文章上如何工作。

¹ 您可以在[GitHub](https://github.com)上找到有关该包的更多信息，包括我们在设计此蓝图时使用的使用指南。

我们将这个蓝图封装成一个函数 `lsa_summary`，该函数在随附的笔记本中定义，并且可以重复使用：

```python
r.maxstring = 800
url2 = "https://www.reuters.com/article/us-usa-economy-watchlist-graphic/predicting-the-next-u-s-recession-idUSKCN1V31JE"
article_name2 = download_article(url2)
article2 = parse_article(article_name2)
print('Article Published', r.repr(article1['time']))
print(r.repr(article2['text']))
```

输出：

Article Published '2018-03-15T11:36:28+0000'
'纽约 中美这两个全球最大经济体之间旷日持久的贸易战，以及不断恶化的全球增长前景，让投资者对美国历史上最长一轮经济扩张的终结感到忧虑。资料图片：2019年1月30日，美国加利福尼亚州长滩港的船舶和集装箱。路透社/Mike Blake最近……hton在6月份的Cass货运指数报告中写道。12. 痛苦指数 所谓的痛苦指数是将失业率和通货膨胀率相加。它通常在经济衰退期间上升，有时在经济低迷之前就会上升。2019年它有所下降，看起来并不十分“痛苦”。路透社Saqib Iqbal Ahmed报道；野上千代编辑。我们的标准：汤森路透信托原则。'

然后：

```python
summary_sentence = tfidf_summary(article2['text'], num_summary_sentence)
for sentence in summary_sentence:
    print(sentence)
```

输出：

路透社/Mike Blake根据路透社对多数经济学家的调查，中美贸易战紧张局势的近期升级已将下一次美国经济衰退的时间点提前，这些经济学家现在预计美联储将在9月再次降息，并在明年再降一次。
周二，美国股市大幅上涨，日元和黄金等避险资产回落，此前美国贸易代表表示，对包括手机和笔记本电脑在内的一些中国商品加征的关税将推迟至12月15日。
美国供应管理协会表示，其全国工厂活动指数上月降至51.2，为2016年8月以来的最低水平，因美国制造业活动在7月放缓至近三年低点，工厂招聘步伐放缓，表明第三季度初经济增长势头进一步减弱。

最后：

```python
summary_sentence = lsa_summary(article2['text'], num_summary_sentence)
for sentence in summary_sentence:
    print(sentence)
```

输出：

纽约 中美这两个全球最大经济体之间旷日持久的贸易战，以及不断恶化的全球增长前景，让投资者对美国历史上最长一轮经济扩张的终结感到忧虑。
路透社/Mike Blake根据路透社对多数经济学家的调查，中美贸易战紧张局势的近期升级已将下一次美国经济衰退的时间点提前，这些经济学家现在预计美联储将在9月再次降息，并在明年再降一次。
摩根士丹利分析师在最近的一份报告中表示，贸易紧张局势已将企业信心和全球增长拉至多年低点，而美国总统唐纳德·特朗普宣布加征更多关税则显著增加了下行风险。

在这里，所选摘要句子的差异变得更加明显。两种方法都捕捉到了贸易战紧张局势这一主要主题，但LSA摘要器还突出了投资者忧虑和企业信心等重要话题。虽然TF-IDF试图在其选择的句子中表达相同的观点，但它没有选择正确的句子，因此未能传达该观点。还有其他基于主题的摘要方法，但我们选择突出LSA作为一种简单且广泛使用的方法。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_272_0.png)

有趣的是，sumy库还提供了最早的自动文本摘要方法之一（LuhnSummarizer）的实现，该方法由Hans Peter Luhn于1958年创建。该方法也基于主题表示，通过识别重要词汇（使用其词频）并设置阈值来去除出现频率极高和极低的词汇。你可以将此方法作为摘要实验的基线方法，并与其他方法提供的改进进行比较。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_272_1.png)

## 蓝图：使用指示符表示法进行文本摘要

指示符表示法旨在通过使用句子的特征及其与文档中其他句子的关系，而不是仅使用句子中的词语，来创建句子的中间表示。TextRank是最流行的基于指示符的方法之一。TextRank的灵感来源于PageRank，这是一种“基于图的排序算法，最初由Google用于对搜索结果进行排名。根据TextRank论文的作者，基于图的算法依赖于网络架构师的集体知识，而不是对网页的单独内容分析”，从而提高了性能。应用到我们的场景中，我们将依赖句子的特征及其之间的联系，而不是每个句子中包含的主题。

我们将首先尝试理解PageRank算法的工作原理，然后将该方法应用于文本摘要问题。让我们考虑一个网页列表——（A、B、C、D、E和F）以及它们之间的链接。在图9-1中，页面A包含一个指向页面D的链接。页面B包含指向A和D的链接，依此类推。我们也可以用矩阵的形式来表示，其中行对应每个页面，列对应来自其他页面的传入链接。图中显示的矩阵代表了我们的图，其中行表示每个节点，列表示来自其他节点的传入链接，单元格的值表示它们之间边的权重。我们从一个简单的表示开始（1表示有传入链接，0表示没有）。然后，我们可以通过除以每个网页的传出链接总数来对这些值进行归一化。例如，页面C有两个传出链接（指向页面E和F），因此每个传出链接的值为0.5。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_273_0.png)

图9-1. 网页链接及相应的PageRank矩阵。

给定页面的PageRank是所有指向它的其他页面的PageRank的加权和。这也意味着计算PageRank是一个迭代函数，我们必须从每个页面的一些假设PageRank值开始。如果我们假设所有初始值为1，并按照图9-2所示的方式相乘矩阵，我们就能得到一次迭代后每个页面的PageRank（此说明未考虑阻尼因子）。

Brin和Page的研究论文表明，在多次重复此计算后，值会趋于稳定，因此我们得到了每个页面的PageRank或重要性。TextRank通过将文本中的每个句子视为类似于一个页面（因此是图中的一个节点）来调整前述方法。节点之间边的权重由句子之间的相似度决定，TextRank的作者建议了一种简单的方法：计算共享词汇标记的数量，并按两个句子的大小进行归一化。也可以使用其他相似度度量，如余弦距离和最长公共子串。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_274_0.png)

由于sumy包也提供了TextRank的实现，我们将使用它来为之前看到的关于美国经济衰退的文章生成摘要句子：

```python
from sumy.summarizers.text_rank import TextRankSummarizer

parser = PlaintextParser.from_string(article2['text'], Tokenizer(LANGUAGE))
summarizer = TextRankSummarizer(stemmer)
summarizer.stop_words = get_stop_words(LANGUAGE)

for sentence in summarizer(parser.document, num_summary_sentence):
    print(str(sentence))
```

路透社/Mike Blake根据路透社对多数经济学家的调查，中美贸易战紧张局势的近期升级已将下一次美国经济衰退的时间点提前，这些经济学家现在预计美联储将在9月再次降息，并在明年再降一次。
就经济衰退信号而言，这种所谓的收益率曲线倒挂在预测经济衰退方面有着可靠的记录。
市场在2001年经济衰退前下跌，并在2008年经济衰退开始时暴跌。

虽然其中一个摘要句子保持不变，但该方法选择返回另外两个可能与本文得出的主要结论相关的句子。虽然这些句子本身可能看起来并不重要，但使用基于图的方法导致选择了高度关联的句子，这些句子支持文章的主要主题。我们将这个蓝图封装为一个函数 `textrank_summary`，以便我们可以重复使用它。

我们还想看看这种方法在之前研究过的关于5G技术的较短文章上的表现：

```python
parser = PlaintextParser.from_string(article1['text'], Tokenizer(LANGUAGE))
summarizer = TextRankSummarizer(stemmer)
summarizer.stop_words = get_stop_words(LANGUAGE)

for sentence in summarizer(parser.document, num_summary_sentence):
    print(str(sentence))
```

输出：

收购高通将成为博通通信芯片组合中的皇冠明珠，这些芯片为智能手机提供Wi-Fi、电源管理、视频和其他功能，与高通的核心基带芯片——将手机无线连接到网络的无线电调制解调器——并驾齐驱。
高通（QCOM.O）是智能手机通信芯片领域的主导者，生产了智能手机中一半的核心基带无线电芯片。
幻灯片（2张图片）标准由一个全球性机构制定，以确保所有手机能在不同的移动网络上工作，而任何人的基本专利最终被纳入标准，都将获得巨额的专利许可收入流。

我们看到，结果捕捉到了高通收购的核心思想，但没有提及5G作为LSA方法所选择的技术。TextRank通常在较长文本内容的情况下效果更好，因为它能够利用图链接来识别最重要的句子。在较短文本内容的情况下，图并不大，因此网络智慧发挥的作用较小。让我们使用一个来自维基百科的更长内容的例子来进一步说明这一点。我们将重用第2章的蓝图来下载维基百科文章的文本内容。在这种情况下，我们选择一篇描述历史事件或一系列事件的文章：蒙古入侵欧洲。由于这是更长的文本，我们选择总结大约10个句子以提供更好的摘要：

```python
p_wiki = wiki_wiki.page('Mongol_invasion_of_Europe')
print(repr(p_wiki.text))
```

输出：

'13世纪蒙古入侵欧洲发生在1220年代至1240年代。在东欧，蒙古人摧毁了伏尔加保加利亚、库曼尼亚、阿兰尼亚和基辅罗斯联盟。在中欧，蒙古军队发动了两次入侵...注释\n参考文献\nSverdrup, Carl (2010). "Numbers in Mongol Warfare". Journal of Medieval Military History. Boydell Press. 8: 109-17 [p. 115]. ISBN 978-1-84383-596-7.\n\n延伸阅读\n外部链接\nThe Islamic World to 1600: The Golden Horde'

然后：

```python
r.maxstring = 200

num_summary_sentence = 10
summary_sentence = textrank_summary(p_wiki.text, num_summary_sentence)

for sentence in summary_sentence:
    print(sentence)
```

我们将结果作为原始维基百科页面中的高亮句子（图9-3）来展示，以表明使用TextRank算法通过从文章的每个部分挑选最重要的句子，提供了几乎准确的文章摘要。我们可以比较这与LSA方法的工作方式，但我们将其作为练习留给读者使用之前的蓝图。根据我们的经验，当我们想要总结大段文本内容时，例如科学研究论文、文集、世界领导人的演讲或多个网页，我们会选择像TextRank这样的基于图的方法。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_276_0.png)

## 衡量文本摘要方法的性能

到目前为止，在蓝图中，我们已经看到了许多生成给定文本摘要的方法。每个摘要之间都有细微的差别，我们必须依赖主观评估。这在选择最适合特定用例的方法时无疑是一个挑战。在本节中，我们将介绍常用的准确性指标，并展示如何使用它们来经验性地选择最佳的摘要方法。

我们必须理解，要自动评估给定文本的摘要，必须有一个可以与之比较的参考摘要。通常，这是一个由人类编写的摘要，被称为*黄金标准*。每个自动生成的摘要都可以与黄金标准进行比较，以获得准确性度量。这也让我们有机会轻松比较多种方法并选择最佳方法。然而，我们经常会遇到一个问题，即并非每个用例都有人类生成的摘要。在这种情况下，我们可以选择一个代理度量作为黄金标准。例如，对于新闻文章，标题可以作为一个例子。虽然它是由人类编写的，但它是一个较差的代理，因为它可能相当短，并且不是准确的摘要，而更像是吸引用户的引导性陈述。虽然这可能不会给我们最好的结果，但它仍然有助于比较不同摘要方法的性能。

*面向召回的摘要评估替身*（ROUGE）是衡量摘要准确性最常用的方法之一。有几种类型的ROUGE指标，但基本思想很简单。它通过比较自动生成的摘要和黄金标准之间共享术语的数量来得出准确性度量。ROUGE-N是一个衡量共同n-gram数量的指标（ROUGE-1比较单个单词，ROUGE-2比较双词组，依此类推）。

最初的ROUGE论文比较了黄金标准中出现的单词有多少也出现在自动生成的摘要中。这就是我们在第6章中介绍的召回率。因此，如果黄金标准中的大部分单词也出现在生成的摘要中，我们就会获得高分。然而，仅凭这个指标并不能说明全部情况。考虑一下我们生成了一个冗长的摘要，它很长但包含了黄金标准中的大部分单词。这个摘要会得到高分，但它不是一个好的摘要，因为它没有提供简洁的表示。这就是为什么ROUGE度量被扩展到同时比较共享单词的数量与生成摘要中的总单词数。这表示了精确率：生成摘要中实际有用的单词数量。我们可以将这些度量结合起来生成F分数。

让我们看看我们生成的摘要之一的ROUGE示例。由于我们没有黄金标准的人类生成摘要，我们使用文章的标题作为黄金标准的代理。虽然可以独立计算这个，但我们使用一个名为`rouge_scorer`的Python包来简化我们的工作。这个包实现了我们稍后将使用的所有ROUGE度量，可以通过执行命令`pip install rouge_scorer`来安装。我们使用一个打印实用函数`print_rouge_score`来简洁地展示分数：

```python
num_summary_sentence = 3
gold_standard = article2['headline']
summary = ""

summary = ''.join(textrank_summary(article2['text'], num_summary_sentence))
scorer = rouge_scorer.RougeScorer(['rouge1'], use_stemmer=True)
scores = scorer.score(gold_standard, summary)
print_rouge_score(scores)
```

输出：

rouge1 Precision: 0.06 Recall: 0.83 fmeasure: 0.11

之前的结果显示，TextRank生成的摘要具有高召回率但低精确率。这是我们的黄金标准是一个极短标题的产物，这本身不是最佳选择，但这里用于说明。我们指标最重要的用途是与另一种摘要方法进行比较，在这种情况下，让我们将其与LSA生成的摘要进行比较：

```python
summary = ''.join(lsa_summary(article2['text'], num_summary_sentence))
scores = scorer.score(gold_standard, summary)
print_rouge_score(scores)
```

输出：

rouge1 Precision: 0.04 Recall: 0.83 fmeasure: 0.08

以上结果表明，在这种情况下TextRank是更优的方法，因为它具有更高的精确率，而两种方法的召回率相同。我们可以轻松地将ROUGE-1扩展到ROUGE-2，后者将比较两个单词的共同序列（双词组）的数量。另一个重要指标是ROUGE-L，它通过识别最长公共子序列来衡量参考摘要和生成摘要之间的共同序列数量。句子的子序列是一个新句子，可以通过从原始句子中删除一些单词而不改变剩余单词的相对顺序来生成。这个指标的优点在于它不关注精确序列匹配，而是关注反映句子级词序的序列内匹配。让我们分析维基百科页面的ROUGE-2和ROUGE-L指标。同样，我们没有黄金标准，因此我们将使用介绍性段落作为黄金标准的代理：

```python
num_summary_sentence = 10
gold_standard = p_wiki.summary

summary = ''.join(textrank_summary(p_wiki.text, num_summary_sentence))

scorer = rouge_scorer.RougeScorer(['rouge2','rougeL'], use_stemmer=True)
scores = scorer.score(gold_standard, summary)
print_rouge_score(scores)
```

输出：

rouge2 Precision: 0.18 Recall: 0.46 fmeasure: 0.26
rougeL Precision: 0.16 Recall: 0.40 fmeasure: 0.23

然后：

```python
summary = ''.join(lsa_summary(p_wiki.text, num_summary_sentence))

scorer = rouge_scorer.RougeScorer(['rouge2','rougeL'], use_stemmer=True)
```

scores = scorer.score(gold_standard, summary)
print_rouge_score(scores)

Out:
rouge2 Precision: 0.04 Recall: 0.08 fmeasure: 0.05
rougeL Precision: 0.12 Recall: 0.25 fmeasure: 0.16

根据结果，我们看到 TextRank 被证明比 LSA 更准确。我们可以使用与前面相同的方法，来看看哪种方法对较短的维基百科条目效果最好，这将留作读者的练习。在将此方法应用于你的具体用例时，选择正确的摘要进行比较非常重要。例如，在处理新闻文章时，你可以不使用标题，而是寻找文章中包含的摘要部分，或者为少量文章自己生成一个摘要。这将使你能够在不同方法之间进行公平的比较。

## 蓝图：使用机器学习总结文本

你们中的许多人可能参与过关于旅行规划、编程等主题的在线讨论论坛。这些平台上的用户以帖子串的形式进行交流。任何人都可以发起一个帖子串，其他成员则在这个帖子串上提供他们的回复。帖子串可能会变得很长，关键信息可能会丢失。在这个蓝图中，我们将使用从研究论文²中提取的旅行论坛数据，该数据包含了一个帖子串中所有帖子的文本以及该帖子串的摘要，如图9-4所示。

在这个蓝图中，我们将使用机器学习来帮助我们自动识别整个帖子串中最重要的帖子，这些帖子能准确地概括帖子串。我们将首先使用标注者提供的摘要来为我们的数据集创建目标标签。然后，我们将生成有助于确定某个特定帖子是否应包含在摘要中的特征，最后训练一个模型并评估其准确性。手头的任务类似于文本分类，但执行级别是帖子级别。

虽然这里使用论坛帖子串来说明这个蓝图，但它可以轻松地用于其他用例。例如，考虑 CNN 和每日邮报新闻摘要任务、DUC 或 SUMMAC 数据集。在这些数据集中，你都会找到每篇文章的文本和突出显示的摘要句子。这些与本蓝图中呈现的每个帖子串的文本和摘要是类似的。

> ² Sansiri Tarnpradab, et al. “Toward Extractive Summarization of Online Forum Discussions via Hierarchical Attention Networks.” https://arxiv.org/abs/1805.10390. 也请参阅数据集（.zip）。

![img/2a74631bb6f3184c0f288fb668d3a3ca_280_0.png](img/2a74631bb6f3184c0f288fb668d3a3ca_280_0.png)

图9-4. 旅行论坛中一个帖子串的帖子和相应的摘要。

## 步骤1：创建目标标签

第一步是加载数据集，理解其结构，并使用提供的摘要创建目标标签。我们已经执行了初步的数据准备步骤，创建了一个格式良好的DataFrame，如下所示。有关步骤的详细信息，请参阅本书GitHub仓库中的Data_Preparation笔记本：

```python
import pandas as pd
import numpy as np
```

```python
df = pd.read_csv('travel_threads.csv', sep='|', dtype={'ThreadID': 'object'})
df[df['ThreadID']=='60763_5_3122150'].head(1).T
```

| | |
|---|---|
| **170** | |
| **Date** | 29 September 2009, 1:41 |
| **Filename** | thread41_system20 |
| **ThreadID** | 60763_5_3122150 |
| **Title** | which attractions need to be pre booked? |
| **postNum** | 1 |
| **text** | Hi I am coming to NY in Oct! So excited&quot; Have wanted to visit for years. We are planning on doing all the usual stuff so wont list it all but wondered which attractions should be pre booked and which can you just turn up at> I am plannin on booking ESB but what else? thanks x |
| **userID** | musicqueenLon... |
| **summary** | A woman was planning to travel NYC in October and needed some suggestions about attractions in the NYC. She was planning on booking ESB. Someone suggested that the TOTR was much better compared to ESB. The other suggestion was to prebook the show to avoid wasting time in line. Someone also suggested her New York Party Shuttle tours. |

此数据集中的每一行指的是一个帖子串中的一个帖子。每个帖子串由一个唯一的ThreadID标识，DataFrame中可能有多行具有相同的ThreadID。Title列指的是用户发起帖子串时使用的名称。每个帖子的内容在text列中，以及附加的详细信息，如创建帖子的用户名（userID）、帖子创建的时间（Date）及其在帖子串中的位置（postNum）。对于此数据集，每个帖子串的人工生成摘要在summary列中提供。

我们将重用第4章的正则表达式清理和spaCy管道蓝图，以从帖子中移除特殊格式、URL和其他标点符号。我们还将生成文本的词形还原表示，我们将使用它进行预测。你可以在本章的配套笔记本中找到函数定义。由于我们使用了spaCy的词形还原函数，执行可能需要几分钟时间：

```python
### 应用基于正则表达式的清理函数
df['text'] = df['text'].apply(regex_clean)
### 使用spacy管道提取词元
df['lemmas'] = df['text'].apply(clean)
```

我们数据集中的每个观测值都包含一个属于某个帖子串的帖子。如果我们在这一级别应用训练-测试拆分，那么属于同一帖子串的两个帖子可能会分别进入训练集和测试集，这将导致训练不准确。因此，我们使用GroupShuffleSplit将所有帖子按其所属的帖子串分组，然后随机选择80%的帖子串来创建训练数据集，其余的帖子串构成测试数据集。此函数确保属于同一帖子串的帖子属于同一数据集。GroupShuffleSplit函数实际上并不拆分数据，而是提供一组索引，这些索引将数据划分为由train_split和test_split标识的部分。我们使用这些索引来创建两个数据集：

```python
from sklearn.model_selection import GroupShuffleSplit

gss = GroupShuffleSplit(n_splits=1, test_size=0.2)
train_split, test_split = next(gss.split(df, groups=df['ThreadID']))

train_df = df.iloc[train_split]
test_df = df.iloc[test_split]
```

```python
print ('Number of threads for Training ', train_df['ThreadID'].nunique())
print ('Number of threads for Testing ', test_df['ThreadID'].nunique())
```

Out:

Number of threads for Training  559
Number of threads for Testing  140

我们的下一步是确定每个帖子的目标标签。目标标签定义了某个特定帖子是否应包含在摘要中。我们通过将每个帖子与标注者摘要进行比较，并选择最相似的帖子来包含在摘要中，从而确定这一点。有几种指标可以用来确定两个句子的相似性，但在我们的用例中，我们处理的是短文本，因此选择了Jaro-Winkler距离。我们使用textdistance包，它也提供了其他距离度量的实现。可以使用命令 `pip install textdistance` 轻松安装。你也可以轻松地修改蓝图，并根据你的用例选择一个度量标准。

在接下来的步骤中，我们根据选定的度量标准确定相似性并排名一个帖子串中的所有帖子。然后，我们创建名为summaryPost的目标标签，其中包含True或False值，指示该帖子是否是摘要的一部分。这是基于帖子的排名和压缩因子。我们选择30%的压缩因子，这意味着我们按相似度排序，选择所有帖子中前30%的帖子包含在摘要中：

```python
import textdistance

compression_factor = 0.3

train_df['similarity'] = train_df.apply(
    lambda x: textdistance.jaro_winkler(x.text, x.summary), axis=1)
train_df["rank"] = train_df.groupby("ThreadID")["similarity"].rank(
    "max", ascending=False)

topN = lambda x: x <= np.ceil(compression_factor * x.max())
train_df['summaryPost'] = train_df.groupby('ThreadID')['rank'].apply(topN)

train_df[['text','summaryPost']][train_df['ThreadID']=='60763_5_3122150'].head(3)
```

Out:

| | text | summaryPost |
|---|---|---|
| 170 | Hi I am coming to NY in Oct! So excited" Have wanted to visit years. We are planning on doing all the usual stuff so wont list it all but wondered which attractions should be pre booked and which can you just turn up at> I am plannin on booking ESB but what else? thanks x | True |
| 171 | I wouldnt bother doing the ESB if I was you TOTR is much better. What other attractions do you have in mind? | False |

## 第二步：添加特征以辅助模型预测

由于本蓝图处理的是论坛帖子，我们可以生成一些额外特征来帮助模型进行预测。帖子标题能简洁地传达主题，有助于识别哪些帖子应被选入摘要。我们不能直接将标题作为特征（因为同一帖子在该线程中标题相同），而是计算帖子与标题的相似度作为特征之一：

```
train_df['titleSimilarity'] = train_df.apply(
    lambda x: textdistance.jaro_winkler(x.text, x.Title), axis=1)
)
```

另一个有用的特征可能是帖子长度。较短的帖子可能是在提出澄清性问题，无法捕捉线程中最有价值的知识。较长的帖子可能意味着分享了大量有用信息。帖子在该线程中的位置也可能是判断其是否应纳入摘要的有用指标。这可能因论坛帖子的组织方式而异。以旅游论坛为例，帖子按时间顺序排列，帖子的出现顺序由`post Num`列表示，我们可以直接将其用作特征：

```
### 将帖子长度添加为特征
train_df['textLength'] = train_df['text'].str.len()
```

最后一步，让我们使用`TfidfVectorizer`为之前提取的词元创建向量化表示。然后创建一个新的DataFrame `train_df_tf`，其中包含向量化的词元和我们之前创建的额外特征：

```
feature_cols = ['titleSimilarity','textLength','postNum']

train_df['combined'] = [
    ' '.join(map(str, l)) for l in train_df['lemmas'] if l is not '']
tfidf = TfidfVectorizer(min_df=10, ngram_range=(1, 2), stop_words="english")
tfidf_result = tfidf.fit_transform(train_df['combined']).toarray()

tfidf_df = pd.DataFrame(tfidf_result, columns=tfidf.get_feature_names())
tfidf_df.columns = ["word_" + str(x) for x in tfidf_df.columns]
tfidf_df.index = train_df.index
train_df_tf = pd.concat([train_df[feature_cols], tfidf_df], axis=1)
```

添加特征这一步可以根据用例进行扩展或定制。例如，如果我们需要对更长的文本进行摘要，那么句子所属的段落将变得重要。通常，每个段落或章节试图阐述一个观点，该层级的句子相似度度量将具有相关性。如果我们需要生成科学论文的摘要，那么引用次数和用于这些引用的句子已被证明是有用的。我们还必须在测试数据集上重复相同的特征工程步骤，这在配套的笔记本中展示，但此处省略。

## 第三步：构建机器学习模型

现在我们已经生成了特征，我们将重用第六章的文本分类蓝图，但使用随机森林分类器模型代替支持向量机模型。在构建用于摘要的机器学习模型时，我们可能拥有除向量化文本表示之外的额外特征。特别是在同时存在数值特征和类别特征的情况下，基于树的分类器可能表现更好：

```
from sklearn.ensemble import RandomForestClassifier

model1 = RandomForestClassifier()
model1.fit(train_df_tf, train_df['summaryPost'])
```

输出：

```
RandomForestClassifier(bootstrap=True, ccp_alpha=0.0, class_weight=None,
                       criterion='gini', max_depth=None, max_features='auto',
                       max_leaf_nodes=None, max_samples=None,
                       min_impurity_decrease=0.0, min_impurity_split=None,
                       min_samples_leaf=1, min_samples_split=2,
                       min_weight_fraction_leaf=0.0, n_estimators=100,
                       n_jobs=None, oob_score=False, random_state=20, verbose=0,
                       warm_start=False)
```

让我们将此模型应用于测试线程并预测摘要帖子。为了确定准确性，我们将所有识别出的摘要帖子连接起来，并通过与标注者摘要进行比较来生成ROUGE-1分数：

```
### 计算每个线程rouge_score的函数
def calculate_rouge_score(x, column_name):
    # 获取原始摘要 - 仅取第一个值，因为它们是重复的
    ref_summary = x['summary'].values[0]

    # 连接所有被预测为摘要的帖子
    predicted_summary = ''.join(x['text'][x[column_name]])

    # 返回每个ThreadID的rouge分数
    scorer = rouge_scorer.RougeScorer(['rouge1'], use_stemmer=True)
    scores = scorer.score(ref_summary, predicted_summary)
    return scores['rouge1'].fmeasure

test_df['predictedSummaryPost'] = model1.predict(test_df_tf)
print('Mean ROUGE-1 Score for test threads',
      test_df.groupby('ThreadID')[['summary','text','predictedSummaryPost']] \
      .apply(calculate_rouge_score, column_name='predictedSummaryPost').mean())
```

输出：

Mean ROUGE-1 Score for test threads 0.3439714323225145

我们看到测试集中所有线程的平均ROUGE-1分数为0.34，这与其他公共摘要任务上的抽取式摘要分数相当。您还会在排行榜上注意到，使用BERT等预训练模型可以提高分数，我们将在第11章详细探讨这项技术。

```
random.seed(2)
random.sample(test_df['ThreadID'].unique().tolist(), 1)
```

输出：

['60974_588_2180141']

让我们也看看此模型生成的一个摘要结果，以了解其可能的实用性：

```
example_df = test_df[test_df['ThreadID'] == '60974_588_2180141']
print('Total number of posts', example_df['postNum'].max())
print('Number of summary posts',
      example_df[example_df['predictedSummaryPost']].count().values[0])
print('Title: ', example_df['Title'].values[0])
example_df[['postNum', 'text']][example_df['predictedSummaryPost']]
```

输出：

Total number of posts 9
Number of summary posts 2
Title:  What's fun for kids?

| postNum | text |
|---|---|
| 551 4 | Well, you're really in luck, because there's a lot going on, including the Elmwood Avenue Festival of the Arts (http://www.elmwoodartfest.org), with special activities for youngsters, performances (including one by Nikki Hicks, one of my favorite local vocalists), and food of all kinds. Elmwood Avenue is one of the area's most colorful and thriving neighborhoods, and very walkable. The Buffalo Irish Festival is also going on that weekend in Hamburg, as it happens, at the fairgrounds: www.buf... |
| 552 5 | Depending on your time frame, a quick trip to Niagara Falls would be great. It is a 45 minute drive from Hamburg and well worth the investment of time. Otherwise you have some beaches in Angola to enjoy. If the girls like to shop you have the Galleria, which is a great expansive Mall. If you enjoy a more eclectic afternoon, lunch on Elmwood Avenue, a stroll through the Albright Know Art gallery, and hitting some of the hip shops would be a cool afternoon. Darien Lake Theme Park is 40 minutes... |

在前面的示例中，原始线程包含九个帖子，其中两个被选中用于总结该线程，如前所示。阅读摘要帖子可以看出，该线程是关于青少年活动的，并且已经有一些具体的建议，例如Elmwood大道、Darien湖主题公园等。想象一下，在浏览论坛搜索结果时，鼠标悬停时就会提供此信息。它为用户提供了足够准确的摘要，以决定是否感兴趣并点击查看更多详情，或者继续查看其他搜索结果。您也可以轻松地将此蓝图与其他数据集一起使用，如开头所述，并自定义距离函数、引入额外特征，然后训练模型。

## 结语

在本章中，我们介绍了文本摘要的概念，并提供了可用于为不同用例生成摘要的蓝图。如果您需要从网页、博客和新闻文章等短文本生成摘要，那么基于主题表示使用LSA摘要器的第一个蓝图将是一个不错的选择。如果您处理的是演讲、书籍章节或科学文章等更长的文本，那么使用TextRank的蓝图将是更好的选择。这些蓝图作为您迈向自动文本摘要之旅的第一步非常棒，因为它们简单且快速。然而，使用机器学习的第三个蓝图为您的特定用例提供了更定制的解决方案。只要您拥有必要的标注数据，就可以通过添加特征和优化机器学习模型来定制此方法以提高性能。例如，您的公司或产品可能有多个管理用户数据、条款和条件以及其他此类流程的政策文档，您希望为新用户或员工进行摘要。您可以从第三个蓝图开始，并通过添加诸如条款数量、大写字母的使用、粗体或下划线文本的存在等特征来定制第二步，这将有助于模型总结政策文档中的要点。

## 延伸阅读

Allahyari, Mehdi, 等. “文本摘要技术：简要综述.” https://arxiv.org/pdf/1707.02268.pdf.

Bhatia, Sumit, 等. “总结在线论坛讨论——单条消息的对话行为能提供帮助吗？” http://sumitbhatia.net/papers/emnlp14.pdf.

Collins, Ed, 等. “一种监督式科学论文抽取摘要方法.” https://arxiv.org/pdf/1706.03946.pdf.

Tarnpradab, Sansiri, 等. “通过层次注意力网络实现在线论坛讨论的抽取式摘要.” https://aaai.org/ocs/index.php/FLAIRS/FLAIRS17/paper/viewFile/15500/14945.

## 第10章

## 使用词嵌入探索语义关系

相似性的概念是所有机器学习任务的基础。在第5章中，我们解释了如何基于词袋模型计算文本相似性。给定两个文档的TF-IDF向量，可以轻松计算它们的余弦相似度，我们可以利用这些信息来搜索、聚类或分类相似文档。

然而，词袋模型中的相似性概念完全基于两个文档中共同词汇的数量。如果文档不共享任何词汇，文档向量的点积以及余弦相似度将为零。考虑以下两条关于一部新电影的评论，它们可能出现在某个社交平台上：

> “多么精彩的电影。”
> “这部电影很棒。”

显然，尽管这两条评论使用了完全不同的词汇，但它们的含义相似。在本章中，我们将介绍词嵌入作为一种捕捉词语语义的方法，并利用它来探索语料库中的语义相似性。

## 你将学到什么以及我们将构建什么

在我们的用例中，我们假设自己是市场研究人员，希望利用关于汽车的文本更好地理解汽车市场中的某些关系。具体来说，我们想探索汽车品牌和型号之间的相似性。例如，品牌A的哪些型号与品牌B的某个给定型号最相似？

我们的语料库由Reddit自我发布数据集中汽车类别的20个子版块组成，该数据集已在第4章中使用过。每个子版块包含1000篇关于汽车和摩托车的帖子，涉及梅赛德斯、丰田、福特和哈雷戴维森等品牌。由于这些帖子是用户撰写的问题、答案和评论，我们实际上可以了解这些用户隐含地*认为*哪些事物是相似的。

我们将再次使用在第8章中介绍的Gensim库。它提供了一个优秀的API来训练不同类型的嵌入，并使用这些模型进行语义推理。

学习完本章后，你将能够使用词嵌入进行语义分析。你将知道如何使用预训练嵌入，如何训练自己的嵌入，如何比较不同的模型，以及如何可视化它们。你可以在我们的GitHub仓库中找到本章的源代码以及一些图片。

## 语义嵌入的必要性

在前面的章节中，我们使用了TF-IDF向量化来构建模型。它易于计算，但存在一些严重的缺点：

- 文档向量具有非常高的维度，该维度由词汇表的大小定义。因此，向量极其稀疏；即大多数条目为零。
- 它对于短文本（如Twitter消息、服务评论和类似内容）效果不佳，因为短文本中常见词汇的概率较低。
- 高级应用（如情感分析、问答或机器翻译）需要捕捉词语的真实含义才能正确工作。

尽管如此，词袋模型在分类或主题建模等任务上表现得出奇地好，但前提是文本足够长且有足够的训练数据可用。请记住，词袋模型中的相似性完全基于重要共同词汇的存在。

相比之下，*嵌入*是一种对象的密集数值向量表示，它捕捉某种*语义*相似性。当我们在文本分析的语境中谈论嵌入时，我们必须区分词嵌入和文档嵌入。*词嵌入*是单个词的向量表示，而*文档嵌入*是代表文档的向量。这里的*文档*指任何词序列，可以是短语、句子、段落甚至长篇文章。在本章中，我们将重点关注词的密集向量表示。

## 词嵌入

嵌入算法的目标可以定义如下：给定维度$d$，找到词语的向量表示，使得含义相似的词语具有相似的向量。维度$d$是任何词嵌入算法的一个超参数。它通常设置为50到300之间的值。

维度本身没有预定义或人类可理解的含义。相反，模型从文本中学习词语之间的潜在关系。图10-1（左）说明了这个概念。我们为每个词有一个五维向量。这些维度中的每一个都代表词语之间的某种关系，使得在该方面相似的词语在该维度上具有相似的值。所示的维度名称是这些值的可能解释。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_290_0.png)

训练的基本思想是：出现在相似上下文中的词语具有相似的含义。这被称为*分布假设*。以描述*tesgüino*（一种墨西哥玉米酒）的以下句子为例：

- 桌上有一瓶___。
- 人人都喜欢___。
- 开车前不要喝___。
- 我们用玉米制作___。

即使不知道*tesgüino*这个词，通过分析典型的上下文，你也能很好地理解它的含义。你也可以识别出语义相似的词，因为你知道它是一种酒精饮料。

## 使用词嵌入进行类比推理

真正令人惊叹的是，以这种方式构建的词向量允许我们使用向量代数检测类比，如“queen之于king就像woman之于man”（图10-1，右）。设$v(w)$为词$w$的词嵌入。那么这个类比可以用数学表达如下：

$v(queen) - v(king) \approx v(woman) - v(man)$

如果这个近似等式成立，我们可以将这个类比重新表述为一个问题：什么词之于*king*就像“woman”之于“man”？或者用数学表示：³

$v(woman) + [v(king) - v(man)] \approx ?$

这允许某种模糊推理来回答这样的类比问题：“已知巴黎是法国的首都，那么德国的首都是什么？”或者在我们即将探讨的市场研究场景中：“已知F-150是福特的一款皮卡，那么丰田的类似车型是什么？”

## 嵌入的类型

已经开发了几种算法来训练词嵌入。Gensim允许你训练Word2Vec和FastText嵌入。GloVe嵌入可用于相似性查询，但不能用Gensim训练。我们将介绍这些算法的基本思想，并简要解释更先进但也更复杂的上下文化嵌入方法。你可以在本章末尾找到原始论文的引用和进一步的解释。

## Word2Vec

尽管之前已有词嵌入的方法，但谷歌的Tomáš Mikolov的工作（Mikolov等人，2013）标志着一个里程碑，因为它显著优于以前的方法，特别是在刚刚解释的类比任务上。Word2Vec存在两个变体：*连续词袋模型*（CBOW）和*跳字模型*（见图10-2）。

> ³ Jay Alammar的博客文章“The Illustrated Word2Vec”对这个方程给出了精彩的可视化解释。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_292_0.png)

图10-2. 连续词袋模型（左）与跳字模型（右）。

两种算法都使用一个在文本上滑动的窗口，由目标词$w_t$和上下文窗口大小$c$定义。在示例中，$c = 2$，即训练样本由五个词$w_{t-2}, \cdots, w_{t+2}$组成。其中一个训练样本以粗体打印：... **is trying things to see** .... 在CBOW架构（左）中，模型被训练来根据上下文词预测目标词。这里，一个训练样本由上下文词的独热编码向量的总和或平均值以及作为标签的目标词组成。相比之下，跳字模型（右）被训练来根据目标词预测上下文词。在这种情况下，每个目标词为每个上下文词生成一个单独的训练样本；没有向量平均。因此，跳字模型训练较慢（对于大的窗口大小要慢得多！），但对于不常见的词通常能给出更好的结果。

两种嵌入算法都使用一个简单的单层神经网络和一些技巧来实现快速和可扩展的训练。学习到的嵌入实际上由隐藏层的权重矩阵定义。因此，如果你想学习100维的向量表示，隐藏层必须由100个神经元组成。输入和输出词由独热向量表示。嵌入的维度和上下文窗口大小$c$是本文介绍的所有嵌入方法中的超参数。我们将在本章后面探讨它们对嵌入的影响。

## GloVe

GloVe（全局向量）方法由斯坦福大学的NLP小组于2014年开发，它使用全局共现矩阵来计算词向量，而不是预测任务（Pennington等人，2014）。一个大小为$V$的词汇表的共现矩阵具有维度$V \times V$。矩阵中的每个单元格$(i, j)$包含基于固定上下文窗口大小的词$w_i$和$w_j$的共现次数。嵌入是使用类似于主题建模或降维中使用的矩阵分解技术推导出来的。

该模型被称为*全局*模型，是因为其共现矩阵捕获了全局语料库统计信息，这与Word2Vec仅使用局部上下文窗口进行预测任务形成对比。GloVe通常并不比Word2Vec表现更好，但根据训练数据和任务的不同，能产生相似的好结果（相关讨论见Levy等人，2014年）。

## FastText

我们介绍的第三个模型同样由Tomáš Mikolov所在的团队开发，这次是在Facebook（Joulin等人，2017年）。其主要动机是处理词汇表外的单词。Word2Vec和GloVe都只为训练语料库中包含的单词生成词嵌入。相比之下，FastText使用字符n-gram形式的子词信息来推导向量表示。例如，*fasttext*的字符三元组是*fas*、*ast*、*stt*、*tte*、*tex*和*ext*。所使用的n-gram长度（最小值和最大值）是模型的超参数。

任何词向量都是由其字符n-gram的嵌入构建而成。即使对于模型之前未见过的单词，这种方法也有效，因为大多数字符n-gram都有嵌入。例如，*fasttext*的向量会与*fast*和*text*相似，因为它们有共同的n-gram。因此，FastText在为通常属于词汇表外的拼写错误单词寻找嵌入方面表现相当出色。

## 深度上下文化嵌入

一个单词的语义含义通常取决于其上下文。想想“我是对的”和“请向右转”中*right*这个词的不同含义。⁴ 所有这三个模型（Word2Vec、GloVe和FastText）每个单词只有一个向量表示；它们无法区分依赖于上下文的语义。

像*来自语言模型的嵌入*（ELMo）这样的上下文化嵌入会考虑上下文，即前面和后面的单词（Peters等人，2018年）。它不是为每个单词存储一个可以简单查找的词向量。相反，ELMo将整个句子通过一个多层双向长短期记忆神经网络（LSTM），并从内部层的权重中组装每个单词的向量。像BERT及其后续模型这样的最新模型通过使用注意力转换器（attention transformers）而不是双向LSTM来改进了这种方法。所有这些模型的主要好处是迁移学习：能够使用预训练的语言模型，并针对特定的下游任务（如分类或问答）进行微调。我们将在第11章更详细地介绍这个概念。

> ⁴ 发音相同但意义不同的词称为*同音异义词*。如果拼写也相同，则称为*同形异义词*。

## 实践蓝图：在预训练模型上使用相似性查询

在了解了所有这些理论之后，让我们开始一些实践。在我们的第一个示例中，我们将使用预训练嵌入。它们的优势在于，其他人已经完成了训练工作，通常是在像维基百科或新闻文章这样的大型语料库上。在我们的实践蓝图中，我们将查看可用的模型，加载其中一个，并使用词向量进行一些推理。

## 加载预训练模型

有几个模型可以公开下载。⁵ 我们稍后将描述如何加载自定义模型，但这里我们将使用Gensim便捷的下载器API。

默认情况下，Gensim将模型存储在~/gensim-data下。如果你想将其更改为自定义路径，可以在导入下载器API之前设置环境变量`GENSIM_DATA_DIR`。我们将所有模型存储在本地目录`models`中：

```
import os
os.environ['GENSIM_DATA_DIR'] = './models'
```

现在让我们看看可用的模型。以下几行代码将`api.info()['models']`返回的字典转换为DataFrame，以获得格式良好的列表，并显示总共13个条目中的前五个：

```
import gensim.downloader as api

info_df = pd.DataFrame.from_dict(api.info()['models'], orient='index')
info_df[['file_size', 'base_dataset', 'parameters']].head(5)
```

| | file_size | base_dataset | parameters |
|---|---|---|---|
| **fasttext-wiki-news-subwords-300** | 1005007116 | Wikipedia 2017, UMBC webbase corpus and statmt.org news dataset (16B tokens) | {'dimension': 300} |
| **conceptnet-numberbatch-17-06-300** | 1225497562 | ConceptNet, word2vec, GloVe, and OpenSubtitles 2016 | {'dimension': 300} |
| **word2vec-ruscorpora-300** | 208427381 | Russian National Corpus (about 250M words) | {'dimension': 300, 'window_size': 10} |
| **word2vec-google-news-300** | 1743563840 | Google News (about 100 billion words) | {'dimension': 300} |
| **glove-wiki-gigaword-50** | 69182535 | Wikipedia 2014 + Gigaword 5 (6B tokens, uncased) | {'dimension': 50} |

⁵ 例如，来自RaRe Technologies和3Top。

我们将使用*glove-wiki-gigaword-50*模型。这个具有50维词向量的模型体积小，但仍然相当全面，完全满足我们的目的。它是在大约60亿个全小写标记上训练的。`api.load`会在需要时下载模型，然后将其加载到内存中：

```
model = api.load("glove-wiki-gigaword-50")
```

我们下载的文件实际上并不包含完整的GloVe模型，而只是纯词向量。由于不包含模型的内部状态，这种精简模型无法进一步训练。

## 相似性查询

给定一个模型，可以通过属性`model.wv['king']`或更简单的快捷方式`model['king']`来访问单个单词（如*king*）的向量。让我们看看*king*和*queen*的50维向量的前10个分量。

```
v_king = model['king']
v_queen = model['queen']

print("Vector size:", model.vector_size)
print("v_king  =", v_king[:10])
print("v_queen =", v_queen[:10])
print("similarity:", model.similarity('king', 'queen'))
```

输出：

```
Vector size: 50
v_king  = [ 0.5   0.69 -0.6  -0.02  0.6  -0.13 -0.09  0.47 -0.62 -0.31]
v_queen = [ 0.38  1.82 -1.26 -0.1   0.36  0.6  -0.18  0.84 -0.06 -0.76]
similarity: 0.7839043
```

正如预期的那样，许多维度的值相似，导致相似度得分超过0.78。所以*queen*与*king*相当相似，但它是最相似的单词吗？嗯，让我们通过调用相应函数来检查与*king*最相似的三个单词：

```
model.most_similar('king', topn=3)
```

输出：

```
[('prince', 0.824), ('queen', 0.784), ('ii', 0.775)]
```

事实上，男性*prince*比*queen*更相似，但*queen*在列表中排第二，后面是罗马数字II，因为许多国王被称为“二世”。

词向量上的相似度分数通常通过余弦相似度计算，这在第5章已介绍。Gensim提供了几种相似度函数的变体。例如，`cosine_similarities`方法计算一个词向量与一组其他词向量之间的相似度。让我们将*king*与更多单词进行比较：

```
v_lion = model['lion']
v_nano = model['nanotechnology']

model.cosine_similarities(v_king, [v_queen, v_lion, v_nano])
```

输出：

```
array([ 0.784,  0.478, -0.255], dtype=float32)
```

基于模型的训练数据（维基百科和Gigaword），模型认为单词*king*与*queen*相似，与*lion*仍有一点相似，但与*nanotechnology*完全不相似。请注意，与非负的TF-IDF向量相比，词嵌入在某些维度上也可以是负数。因此，相似度值范围从+1到-1。

之前使用的函数`most_similar()`也允许两个参数：`positive`和`negative`，每个都是向量列表。如果$positive = [pos_1, \cdots, pos_n]$且$negative = [neg_1, \cdots, neg_m]$，那么这个函数会找到与$\sum_{i=1}^n pos_i - \sum_{j=1}^m neg_j$最相似的词向量。

因此，我们可以在Gensim中这样表述关于皇室成员的类比查询：

```
model.most_similar(positive=['woman', 'king'], negative=['man'], topn=3)
```

输出：

```
[('queen', 0.852), ('throne', 0.766), ('prince', 0.759)]
```

以及关于德国首都的问题：

```
model.most_similar(positive=['paris', 'germany'], negative=['france'], topn=3)
```

输出：

```
[('berlin', 0.920), ('frankfurt', 0.820), ('vienna', 0.818)]
```

我们也可以省略`negative`列表，以找到最接近*france*和*capital*之和的单词：

```
model.most_similar(positive=['france', 'capital'], topn=1)
```

这确实是巴黎！这非常惊人，展示了词向量的强大威力。然而，正如机器学习中常见的情况一样，模型并非完美。它们只能学习数据中包含的信息。因此，远非所有相似度查询都能产生如此惊人的结果，正如下面的例子所示：

```
model.most_similar(positive=['greece', 'capital'], topn=3)
```

输出：

```
[('central', 0.797), ('western', 0.757), ('region', 0.750)]
```

显然，模型没有足够的训练数据来推导出雅典与希腊之间的关系。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_297_0.png)

Gensim 还提供了余弦相似度的一个变体，`most_similar_cosmul`。与之前展示的方法相比，它应该在类比查询中表现更好，因为它平滑了某个大相似度项主导方程的影响（Levy 等人，2015）。然而，对于之前的例子，返回的词语将是相同的，但相似度分数会更高。

如果你使用来自维基百科和新闻文章的编辑文本训练嵌入，你的模型将能够很好地捕捉到诸如首都-国家之类的事实关系。但是，对于比较不同品牌产品的市场调研问题呢？通常你不会在维基百科上找到这些信息，而是在人们讨论产品的最新社交平台上。如果你在社交平台的用户评论上训练嵌入，你的模型将从用户讨论中学习词语关联。这样，它就成为了人们对某种关系*看法*的表征，无论这在客观上是否真实。这是一个你应该意识到的有趣副作用。通常你恰恰想捕捉这种特定应用的偏差，这正是我们接下来要做的。但要注意，每个训练语料库都包含一些偏差，这也可能导致不希望出现的副作用（参见“男人之于程序员如同女人之于家庭主妇”）。

> **男人之于程序员如同女人之于家庭主妇**

大多数最先进的自然语言处理任务方法，从分类到机器翻译，都使用语义嵌入以获得更好的结果。因此，嵌入的质量直接影响最终模型的质量。不幸的是，机器学习算法倾向于放大训练数据中存在的偏差。词嵌入也是如此。

> Bolukbasi 等人表明，“即使在谷歌新闻文章上训练的词嵌入也表现出令人不安程度的女性/男性性别刻板印象。”这是有问题的，因为一种常见的方法是使用预训练的词嵌入进行下游任务，如分类。因此，训练数据的去偏差是当今研究的一个热门话题。

## 训练和评估你自己的嵌入的蓝图

在本节中，我们将使用 Reddit Selfposts 数据集中 20,000 条关于汽车的用户帖子来训练和评估领域特定的嵌入。在开始训练之前，我们必须考虑数据准备的选项，因为它们总是对模型在特定任务上的有用性产生重大影响。

## 数据准备

Gensim 需要标记序列作为训练输入。除了分词之外，数据准备还需要考虑其他一些方面。基于分布式假设，经常一起出现或在相似上下文中出现的词语将获得相似的向量。因此，我们应该确保共现关系确实被识别出来。如果你没有很多训练句子，就像我们这里的例子一样，你应该在预处理中包含以下步骤：

1.  从文本中清除不需要的标记（符号、标签等）。
2.  将所有单词转换为小写。
3.  使用词元。

所有这些都使词汇量保持较小，训练时间缩短。当然，如果我们根据这些规则修剪训练数据，屈折变化和大写的单词将超出词汇表。对于我们想要进行的名词语义推理来说，这不是问题，但如果我们想分析情感，这可能是个问题。此外，你还应该考虑这些标记类别：

*停用词*
停用词可以携带有关非停用词上下文的宝贵信息。因此，我们倾向于保留停用词。

*数字*
根据应用的不同，数字可能是有价值的，也可能只是噪声。在我们的例子中，我们查看的是汽车数据，肯定希望保留像 328 这样的标记，因为它是宝马的车型名称。如果数字携带相关信息，你应该保留它们。

另一个问题是我们应该按句子分割，还是直接保留帖子原样。考虑一个虚构的帖子“我喜欢宝马 328。但奔驰 C300 也很棒。”对于我们的相似度任务，这些句子应该被视为两个不同的帖子吗？可能不应该。因此，我们将一个用户帖子中所有词元的列表视为训练的单个“句子”。

我们在第 4 章已经为 20,000 条关于汽车的 Reddit 帖子准备了词元。因此，我们可以跳过这里的数据准备部分，只需将词元加载到 Pandas DataFrame 中：

```
db_name = "reddit-selfposts.db"
con = sqlite3.connect(db_name)
df = pd.read_sql("select subreddit, lemmas, text from posts_nlp", con)
con.close()

df['lemmas'] = df['lemmas'].str.lower().str.split() # lower case tokens
sents = df['lemmas'] # our training "sentences"
```

## 短语

特别是在英语中，如果一个词是复合短语的一部分，它的意思可能会改变。例如，*正时皮带*、*安全带*或*锈带*。所有这些复合词都有不同的含义，即使它们都可以在我们的语料库中找到。因此，最好将这些复合词视为单个标记。

我们可以使用任何算法来检测这样的短语，例如，spaCy 的名词块检测（参见第 104 页的“使用 spaCy 进行语言处理”）。也存在许多统计算法来识别这样的搭配，例如异常频繁的 n-gram。原始的 Word2Vec 论文（Mikolov 等人，2013）使用了一个简单但有效的算法，基于*逐点互信息*（PMI），它基本上衡量两个词出现之间的统计依赖性。

对于我们现在训练的模型，我们使用一个更高级的版本，称为*归一化逐点互信息*（NPMI），因为它给出更稳健的结果。并且考虑到其有限的值范围从 -1 到 +1，它也更容易调整。我们初始运行中的 NPMI 阈值设置为相当低的 0.3。我们选择连字符作为分隔符来连接短语中的单词。这会生成像 *harley-davidson* 这样的复合标记，这些标记无论如何都会在文本中找到。默认的下划线分隔符会导致不同的标记：

```
from gensim.models.phrases import Phrases, npmi_scorer

phrases = Phrases(sents, min_count=10, threshold=0.3,
                  delimiter=b'-', scoring=npmi_scorer)
```

使用这个短语模型，我们可以识别出一些有趣的复合词：

```
sent = "I had to replace the timing belt in my mercedes c300".split()
phrased = phrases[sent]
print('|'.join(phrased))
```

输出：

```
I|had|to|replace|the|timing-belt|in|my|mercedes-c300
```

*timing-belt* 很好，但我们不想为品牌和车型名称的组合构建复合词，比如 *mercedes c300*。因此，我们将分析短语模型以找到一个好的阈值。显然，选择的值太低了。以下代码导出在我们语料库中找到的所有短语及其分数，并将结果转换为 DataFrame 以便于检查：

```
phrase_df = pd.DataFrame(phrases.export_phrases(sents),
                        columns =['phrase', 'score'])
phrase_df = phrase_df[['phrase', 'score']].drop_duplicates() \
            .sort_values(by='score', ascending=False).reset_index(drop=True)
phrase_df['phrase'] = phrase_df['phrase'].map(lambda p: p.decode('utf-8'))
```

现在我们可以检查 *mercedes* 的合适阈值是多少：

```
phrase_df[phrase_df['phrase'].str.contains('mercedes')]
```

| phrase | score |
|---|---|
| mercedes benz | 0.80 |
| mercedes c300 | 0.47 |

如我们所见，它应该大于 0.5 且小于 0.8。通过检查其他一些品牌，如 *bmw*、*ford* 或 *harley davidson*，我们确定 0.7 是一个很好的阈值，可以识别复合厂商名称，同时保持品牌和车型分开。事实上，即使使用相当严格的阈值 0.7，短语模型仍然保留了许多相关的词语组合，例如，*street glide*（哈雷戴维森）、*land cruiser*（丰田）、*forester xt*（斯巴鲁）、*water pump*、*spark plug* 或 *timing belt*。

我们重建短语模型，并在 DataFrame 中创建一个新列，其中复合词用单个标记表示：

```
phrases = Phrases(sents, min_count=10, threshold=0.7,
                  delimiter=b'-', scoring=npmi_scorer)

df['phrased_lemmas'] = df['lemmas'].map(lambda s: phrases[s])
sents = df['phrased_lemmas']
```

我们数据准备步骤的结果是包含词元和短语的句子。我们现在将训练不同的嵌入模型，并检查我们可以从中获得哪些见解。

## 蓝图：使用 Gensim 训练模型

Word2Vec 和 FastText 词向量可以通过 Gensim 方便地进行训练。以下对 Word2Vec 的调用将在语料库上训练 100 维的 Word2Vec 词向量，窗口大小为 2，即目标词 ±2 个上下文词。为了说明，还传递了其他一些相关超参数。我们使用 skip-gram 算法，并在四个线程上训练网络五个周期：

```python
from gensim.models import Word2Vec

model = Word2Vec(sents,           # tokenized input sentences
                 size=100,        # size of word vectors (default 100)
                 window=2,        # context window size (default 5)
                 sg=1,            # use skip-gram (default 0 = CBOW)
                 negative=5,      # number of negative samples (default 5)
                 min_count=5,     # ignore infrequent words (default 5)
                 workers=4,       # number of threads (default 3)
                 iter=5)          # number of epochs (default 5)
```

对于 20,000 个句子，在 i7 笔记本电脑上这大约需要 30 秒，因此速度相当快。更多的样本、更多的周期，以及更长的向量和更大的上下文窗口，都会增加训练时间。例如，在此设置下，使用 skip-gram 训练 100 维向量，上下文窗口大小为 30 时，大约需要 5 分钟。相比之下，CBOW 的训练时间与上下文窗口大小基本无关。

以下调用将完整模型保存到磁盘。*完整模型*指完整的神经网络，包括所有内部状态。这样，模型可以再次加载并进一步训练：

```python
model.save('./models/autos_w2v_100_2_full.bin')
```

算法的选择以及这些超参数对最终模型有很大影响。因此，我们提供了一个蓝图来训练和检查不同的模型。参数网格定义了将为 Word2Vec 或 FastText 训练哪些算法变体（CBOW 或 skip-gram）和窗口大小。我们也可以在这里改变向量大小，但该参数的影响没有那么大。根据我们的经验，50 维或 100 维的向量在较小的语料库上效果良好。因此，我们在实验中将向量大小固定为 100：

```python
from gensim.models import Word2Vec, FastText

model_path = './models'
model_prefix = 'autos'

param_grid = {'w2v': {'variant': ['cbow', 'sg'], 'window': [2, 5, 30]},
              'ft': {'variant': ['sg'], 'window': [5]}}
size = 100

for algo, params in param_grid.items():
    for variant in params['variant']:
        sg = 1 if variant == 'sg' else 0
        for window in params['window']:
            if algo == 'w2v':
                model = Word2Vec(sents, size=size, window=window, sg=sg)
            else:
                model = FastText(sents, size=size, window=window, sg=sg)

            file_name = f"{model_path}/{model_prefix}_{algo}_{variant}_{window}"
            model.wv.save_word2vec_format(file_name + '.bin', binary=True)
```

由于我们只想分析语料库内的相似性，因此这里不保存完整模型，只保存纯词向量。这些词向量由 KeyedVectors 类表示，可以通过模型属性 model.wv 访问。这会生成小得多的文件，并且完全满足我们的目的。

> 警惕信息丢失！当你重新加载仅包含词向量的模型时，它们无法进一步训练。此外，FastText 模型会失去为词汇表外单词生成词向量的能力。

## 蓝图：评估不同模型

实际上，要通过算法为特定领域和语料库识别最佳超参数是相当困难的。因此，手动检查模型并查看它们的表现以识别一些已知的关系并不是一个坏主意。

保存的仅包含词向量的文件很小（每个约 5 MB），因此我们可以将许多文件加载到内存中并进行一些比较。我们使用五个模型的子集来说明我们的发现。模型存储在一个以模型名称为索引的字典中。你可以添加任何你想要比较的模型，甚至是之前预训练的 GloVe 模型：

```python
from gensim.models import KeyedVectors

names = ['autos_w2v_cbow_2', 'autos_w2v_sg_2',
         'autos_w2v_sg_5', 'autos_w2v_sg_30', 'autos_ft_sg_5']
models = {}

for name in names:
    file_name = f"{model_path}/{name}.bin"
    models[name] = KeyedVectors.load_word2vec_format(file_name, binary=True)
```

我们提供了一个用于比较的小蓝图函数。它接受一个模型列表和一个单词，并生成一个 DataFrame，其中包含根据每个模型得出的最相似单词：

```python
def compare_models(models, **kwargs):
    df = pd.DataFrame()
    for name, model in models:
        df[name] = [f"{word} {score:.3f}"
                    for word, score in model.most_similar(**kwargs)]
    df.index = df.index + 1 # let row index start at 1
    return df
```

现在让我们看看参数对我们计算的模型有什么影响。由于我们将分析汽车市场，我们查看与 *bmw* 最相似的单词：

```python
compare_models([(n, models[n]) for n in names], positive='bmw', topn=10)
```

| | autos_w2v_cbow_2 | autos_w2v_sg_2 | autos_w2v_sg_5 | autos_w2v_sg_30 | autos_ft_sg_5 |
|---|---|---|---|---|---|
| 1 | mercedes 0.873 | mercedes 0.772 | mercedes 0.808 | xdrive 0.803 | bmws 0.819 |
| 2 | lexus 0.851 | benz 0.710 | 335i 0.740 | 328i 0.797 | bmwfs 0.789 |
| 3 | vw 0.807 | porsche 0.705 | 328i 0.736 | f10 0.762 | m135i 0.774 |
| 4 | benz 0.806 | lexus 0.704 | benz 0.723 | 335i 0.760 | 335i 0.773 |
| 5 | volvo 0.792 | merc 0.695 | x-drive 0.708 | 535i 0.755 | mercedes_benz 0.765 |
| 6 | harley 0.783 | mercede 0.693 | 135i 0.703 | bmws 0.745 | mercedes 0.760 |
| 7 | porsche 0.781 | mercedes-benz 0.680 | mercede 0.690 | x-drive 0.740 | 35i 0.747 |
| 8 | subaru 0.777 | audi 0.675 | e92 0.685 | 5-series 0.736 | merc 0.747 |
| 9 | mb 0.769 | 335i 0.670 | mercedes-benz 0.680 | 550i 0.728 | 135i 0.746 |
| 10 | volkswagen 0.768 | 135i 0.662 | merc 0.679 | 435i 0.726 | 435i 0.744 |

有趣的是，窗口大小为 2 的前几个模型主要产生其他汽车品牌，而窗口大小为 30 的模型基本上产生的是不同 BMW 型号的列表。事实上，较短的窗口强调聚合关系，即可以在句子中相互替换的单词。在我们的例子中，由于我们正在搜索与 *bmw* 相似的单词，这将是品牌。较大的窗口捕获更多的组合关系，如果单词经常出现在相同的上下文中，则它们是相似的。窗口大小为 5（默认值）产生了两者的混合。对于我们的数据，聚合关系由 CBOW 模型最好地表示，而组合关系需要较大的窗口大小，因此由 skip-gram 模型更好地捕获。FastText 模型的输出展示了其特性，即拼写相似的单词会得到相似的分数。

## 寻找相似概念

窗口大小为 2 的 CBOW 向量在聚合关系上相当精确。从一些已知术语开始，我们可以使用这样的模型来识别领域的核心术语和概念。表 10-1 显示了在模型 autos_w2v_cbow_2 上进行一些相似性查询的输出。我们添加了 concept 列来突出我们期望作为输出的单词类型。

表 10-1. 使用窗口大小为 2 的 CBOW 模型，选定单词的最相似邻居

| 单词 | 概念 | 最相似 |
|---|---|---|
| toyota | 汽车品牌 | ford mercedes nissan certify dodge mb bmw lexus chevy honda |
| camry | 汽车型号 | corolla f150 f-150 c63 is300 ranger 335i 535i 328i rx |
| spark-plug | 汽车零件 | water-pump gasket thermostat timing-belt tensioner throttle-body serpentine-belt radiator intake-manifold fluid |
| washington | 地点 | oregon southwest ga ottawa san_diego valley portland mall chamber county |

当然，答案并不总是符合我们的预期；它们只是相似的单词。例如，toyota 的列表不仅包含汽车品牌，还包含几个型号。然而，在实际项目中，业务部门的领域专家可以轻松识别错误的术语，并仍然发现有趣的新关联。但是，当你以这种方式使用词向量时，人工筛选绝对是必要的。

## 在我们自己的模型上进行类比推理

现在让我们看看我们不同的模型在检测类比概念方面的能力如何。我们想找出丰田是否有与福特的 F-150 皮卡相当的产品。所以我们的问题是：什么对于“toyota”就像“f150”对于“ford”一样？我们使用之前的函数 compare_models 并转置结果，以比较不同模型的 wv.most_similar() 的结果：

```python
compare_models([(n, models[n]) for n in names],
               positive=['f150', 'toyota'], negative=['ford'], topn=5).T
```

输出：

| | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| autos_w2v_cbow_2 | f-150 0.850 | 328i 0.824 | s80 0.820 | 93 0.819 | 4matic 0.817 |
| autos_w2v_sg_2 | f-150 0.744 | f-250 0.727 | dodge-ram 0.716 | tacoma 0.713 | ranger 0.708 |
| autos_w2v_sg_5 | tacoma 0.724 | tundra 0.707 | f-150 0.664 | highlander 0.644 | 4wd 0.631 |
| autos_w2v_sg_30 | 4runner 0.742 | tacoma 0.739 | 4runners 0.707 | 4wd 0.678 | tacomas 0.658 |
| autos_ft_sg_5 | toyotas 0.777 | toyo 0.762 | tacoma 0.748 | tacomas 0.745 | f150s 0.744 |

实际上，丰田Tacoma是F-150以及丰田Tundra的直接竞争对手。考虑到这一点，窗口大小为5的skip-gram模型给出了最佳结果。⁶ 事实上，如果你将*toyota*替换为*gmc*，你会得到*sierra*；如果你询问*chevy*，那么与该模型最相似的是*silverado*。所有这些都是相互竞争的全尺寸皮卡。这对于其他品牌和型号也相当有效，当然，对于那些在Reddit论坛上被广泛讨论的型号效果最好。

## 可视化嵌入的蓝图

如果我们像本章所做的那样，基于词嵌入来探索语料库，我们并不关心实际的相似度分数，因为整个概念本质上是模糊的。我们想要理解的是基于接近度和相似度概念的语义关系。因此，可视化表示对于探索词嵌入及其关系非常有帮助。在本节中，我们将首先使用不同的降维技术来可视化嵌入。之后，我们将展示如何可视化地探索给定关键词的语义邻域。正如我们将看到的，这种类型的数据探索可以揭示领域特定术语之间相当有趣的关系。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_305_0.png)

## 蓝图：应用降维

高维向量可以通过将数据投影到二维或三维空间来进行可视化。如果投影效果良好，就有可能在视觉上检测到相关术语的聚类，并对语料库中的语义概念有更深入的理解。我们将在窗口大小为30的模型中寻找相关词的聚类，并探索某些关键词的语义邻域，该模型倾向于组合关系。因此，我们期望看到一个包含宝马术语的“宝马”聚类，一个包含丰田术语的“丰田”聚类，等等。

降维在机器学习领域也有许多用例。一些学习算法在处理高维且通常稀疏的数据时存在问题。降维技术，如PCA、t-SNE或UMAP（参见第285页的“降维技术”），试图通过投影来保留甚至突出数据分布的重要方面。其总体思想是以一种方式投影数据，使得在高维空间中彼此接近的对象在投影中也接近，同样，距离较远的对象保持距离。在我们的示例中，我们将使用UMAP算法，因为它为可视化提供了最佳结果。但是，由于umap库实现了scikit-learn估计器接口，你可以轻松地用scikit-learn的PCA或TSNE类替换UMAP降维器。

⁶ 如果你自己运行代码，由于随机初始化，结果可能与书中打印的结果略有不同。

## 降维技术

有许多不同的降维算法。常用于可视化的是PCA、t-SNE和UMAP。

主成分分析（PCA）对数据进行线性投影，使得数据点中的大部分方差得以保留。从数学上讲，它基于协方差矩阵最大特征值的特征向量（主成分）。PCA只考虑全局数据分布。与局部结构无关，所有数据点都以相同的方式进行转换。除了目标空间中的维度数（n_components）之外，PCA没有需要调整的超参数。

非线性算法，如t-SNE和UMAP，试图在映射中平衡局部和全局方面。因此，原始空间的不同区域会根据局部数据分布以不同的方式进行投影。这两种算法都提供了需要仔细选择才能产生良好结果的超参数。对于t-SNE，这是困惑度（perplexity，大致是每个点的有效最近邻数）。对于UMAP，你需要指定局部邻域的大小（n_neighbors），此外还有投影中点的最小距离（min_dist）。t-SNE于2008年发布，非常流行，但有一些严重的局限性。它比全局结构更好地保留了局部结构，它不能很好地扩展，并且实际上只适用于二维或三维。UMAP于2018年发布，速度更快，并且更好地保留了全局数据结构。

以下代码块包含使用UMAP将嵌入投影到二维空间的基本操作，如图10-3所示。在选择嵌入模型和要绘制的单词（在本例中我们取整个词汇表）之后，我们实例化目标维度为n_components=2的UMAP降维器。我们通常使用余弦距离度量代替标准的欧几里得距离度量。然后通过调用reducer.fit_transform(wv)将嵌入投影到二维。

```
from umap import UMAP

model = models['autos_w2v_sg_30']
words = model.vocab
wv = [model[word] for word in words]

reducer = UMAP(n_components=2, metric='cosine', n_neighbors = 15, min_dist=0.1)
reduced_wv = reducer.fit_transform(wv)
```

![](img/2a74631bb6f3184c0f288fb668d3a3ca_307_0.png)

我们在这里使用Plotly Express进行可视化，而不是Matplotlib，因为它有两个很好的特性。首先，它生成交互式图表。当鼠标悬停在一个点上时，将显示相应的单词。此外，你可以放大和缩小，并选择区域。Plotly Express的第二个优点是它的简单性。你需要准备的只是一个包含坐标和要显示的元数据的DataFrame。然后你只需实例化图表，在本例中是散点图（px.scatter）：

```
import plotly.express as px

plot_df = pd.DataFrame.from_records(reduced_wv, columns=['x', 'y'])
plot_df['word'] = words
params = {'hover_data': {c: False for c in plot_df.columns},
          'hover_name': 'word'}

fig = px.scatter(plot_df, x="x", y="y", opacity=0.3, size_max=3, **params)
fig.show()
```

你可以在我们GitHub仓库的embeddings包中找到一个更通用的蓝图函数plot_embeddings。它允许你选择降维算法，并在低维投影中突出显示选定的搜索词及其最相似的邻居。对于图10-3中的图表，我们事先手动检查了一些聚类，然后明确命名了一些典型的搜索词来为聚类着色。⁷ 在交互视图中，当你将鼠标悬停在点上时，你可以看到这些单词。

⁷ 你可以在电子版本和GitHub上找到着色的图表。

以下是生成此图表的代码：

```
from blueprints.embeddings import plot_embeddings

search = ['ford', 'lexus', 'vw', 'hyundai',
          'goodyear', 'spark-plug', 'florida', 'navigation']

plot_embeddings(model, search, topn=50, show_all=True, labels=False,
                algo='umap', n_neighbors=15, min_dist=0.1)
```

对于数据探索，可能更有趣的是只可视化搜索词集及其最相似的邻居，而不包括所有其他点。图10-4显示了由以下几行生成的示例。显示的是搜索词及其前10个最相似的邻居：

```
search = ['ford', 'bmw', 'toyota', 'tesla', 'audi', 'mercedes', 'hyundai']

plot_embeddings(model, search, topn=10, show_all=False, labels=True,
                algo='umap', n_neighbors=15, min_dist=10, spread=25)
```

![](img/2a74631bb6f3184c0f288fb668d3a3ca_308_0.png)

图10-5显示了相同的关键词，但作为三维图，包含了更多相似的邻居。Plotly允许你旋转和放大点云，这很好。这样可以轻松地研究有趣的区域。以下是生成该图表的调用：

```
plot_embeddings(model, search, topn=30, n_dims=3,
                algo='umap', n_neighbors=15, min_dist=.1, spread=40)
```

要可视化类比，例如*tacoma is to toyota like f150 is to ford*，你应该使用线性PCA变换。UMAP和t-SNE都以非线性方式扭曲原始空间。因此，投影空间中差异向量的方向可能与原始方向完全无关。即使是PCA也会因为剪切而失真，但效果不如UMAP或t-SNE强烈。

## 蓝图：使用 TensorFlow 嵌入投影器

一个不错的替代方案是使用 TensorFlow 嵌入投影器，它替代了自行实现的可视化功能。它同样支持 PCA、t-SNE 和 UMAP，并提供了一些便捷的数据过滤和高亮选项。你甚至无需安装 TensorFlow 即可使用它，因为有一个在线版本可用。其中已经加载了一些数据集作为演示。

要使用 TensorFlow 嵌入投影器展示我们自己的词嵌入，我们需要创建两个制表符分隔值的文件：一个包含词向量的文件，以及一个可选的嵌入元数据文件，在我们的例子中，元数据就是单词本身。这可以通过几行代码实现：

```python
import csv

name = 'autos_w2v_sg_30'
model = models[name]

with open(f'{model_path}/{name}_words.tsv', 'w', encoding='utf-8') as tsvfile:
    tsvfile.write('\n'.join(model.vocab))

with open(f'{model_path}/{name}_vecs.tsv', 'w', encoding='utf-8') as tsvfile:
    writer = csv.writer(tsvfile, delimiter='\t',
                        dialect=csv.unix_dialect, quoting=csv.QUOTE_MINIMAL)
    for w in model.vocab:
        _ = writer.writerow(model[w].tolist())
```

现在我们可以将我们的嵌入加载到投影器中，并在 3D 可视化中进行导航。对于聚类检测，你应该使用 UMAP 或 t-SNE。图 10-6 展示了我们嵌入的 UMAP 投影的一个片段。在投影器中，你可以点击任何数据点或搜索一个单词，并获得前 100 个邻居的高亮显示。我们选择 *harley* 作为起点，来探索与哈雷戴维森相关的术语。如你所见，这种可视化在探索一个领域的重要术语及其语义关系时，可能非常有帮助。

## 蓝图：构建相似性树

具有相似性关系的单词可以被解释为一个网络图：单词代表图的节点，当两个节点“非常”相似时，就创建一条边。这个标准可以是节点在其前 n 个最相似的邻居中，也可以是相似度分数的阈值。然而，一个单词附近的大多数单词不仅与该单词相似，彼此之间也相似。因此，即使是一个小子集的完整网络图也会有太多的边，难以进行清晰的可视化。因此，我们从一个略有不同的方法开始，创建这个网络的一个子图，即相似性树。图 10-7 展示了根词 *noise* 的这样一个相似性树。

我们提供了两个蓝图函数来创建这样的可视化。第一个函数 `sim_tree` 从根词开始生成相似性树。第二个函数 `plot_tree` 创建绘图。我们在两个函数中都使用了 Python 的图库 networkx。

首先来看 `sim_tree`。从一个根词开始，我们寻找前 n 个最相似的邻居。它们被添加到图中，并带有相应的边。然后我们对这些新发现的邻居、以及它们的邻居重复此过程，直到达到与根节点的最大距离。在内部，我们使用一个队列（collections.deque）来实现广度优先搜索。边的权重由相似度决定，这将在后面用于设置线宽样式：

```python
import networkx as nx
from collections import deque

def sim_tree(model, word, top_n, max_dist):
    graph = nx.Graph()
    graph.add_node(word, dist=0)

    to_visit = deque([word])
    while len(to_visit) > 0:
        source = to_visit.popleft() # visit next node
        dist = graph.nodes[source]['dist']+1

        if dist <= max_dist: # discover new nodes
            for target, sim in model.most_similar(source, topn=top_n):
                if target not in graph:
                    to_visit.append(target)
                    graph.add_node(target, dist=dist)
                    graph.add_edge(source, target, sim=sim, dist=dist)
    return graph
```

函数 `plot_tree` 只包含几个调用，用于创建布局以及绘制带有一些样式的节点和边。我们使用了 Graphviz 的 `twopi` 布局来创建类似雪花的节点定位。为了简洁起见，这里省略了一些细节，但你可以在 GitHub 上找到完整代码：

```python
from networkx.drawing.nx_pydot import graphviz_layout

def plot_tree(graph, node_size=1000, font_size=12):
    pos = graphviz_layout(graph, prog='twopi', root=list(graph.nodes)[0])

    colors = [graph.nodes[n]['dist'] for n in graph] # colorize by distance
    nx.draw_networkx_nodes(graph, pos, node_size=node_size, node_color=colors,
                           cmap='Set1', alpha=0.4)
    nx.draw_networkx_labels(graph, pos, font_size=font_size)

    for (n1, n2, sim) in graph.edges(data='sim'):
        nx.draw_networkx_edges(graph, pos, [(n1, n2)], width=sim, alpha=0.2)

    plt.show()
```

图 10-7 是使用这些函数和以下参数生成的：

```python
model = models['autos_w2v_sg_2']
graph = sim_tree(model, 'noise', top_n=10, max_dist=3)
plot_tree(graph, node_size=500, font_size=8)
```

它展示了与 `noise` 最相似的单词，以及它们与 `noise` 想象距离为 3 以内的最相似单词。可视化表明我们创建了一种分类法，但实际上我们并没有。我们只是选择在图中只包含可能边的一个子集，以突出“父”词与其最相似的“子”词之间的关系。这种方法忽略了兄弟节点之间或与祖父节点之间可能的边。然而，这种视觉呈现仍然有助于探索根词周围应用领域的特定词汇。此外，Gensim 也实现了庞加莱嵌入，用于学习单词之间的层次关系。

用于此图的模型具有较小的上下文窗口（大小为 2），这突出了噪音的不同种类和同义词。如果我们选择一个较大的上下文窗口，则会得到更多与根词相关的概念。图 10-8 是使用以下参数创建的：

```python
model = models['autos_w2v_sg_30']
graph = sim_tree(model, 'spark-plug', top_n=8, max_dist=2)
plot_tree(graph, node_size=500, font_size=8)
```

在这里，我们选择 *spark-plug* 作为根词，并选择了窗口大小为 30 的模型。生成的图表很好地概述了与 *spark-plugs* 相关的领域特定术语。例如，像 *p0302* 这样的代码是不同气缸失火的标准化 OBD2 错误代码。

当然，这些图表也暴露了我们数据准备的一些弱点。我们看到了四个节点：*spark-plug*、*sparkplug*、*spark* 和 *plugs*，它们都代表相同的概念。如果我们想为所有这些形式获得一个单一的嵌入，就必须将不同的书写形式合并为一个标记。

## 结语

探索领域特定模型中某些关键术语的相似邻居，可以成为发现领域特定语料库中单词间潜在语义关系的宝贵技术。尽管单词相似性的整个概念本质上是模糊的，但通过仅在 20,000 条关于汽车的用户帖子上训练一个简单的神经网络，我们产生了非常有趣且可解释的结果。

与大多数机器学习任务一样，结果的质量受到数据准备的强烈影响。根据你要完成的任务，你应该有意识地决定对原始文本应用何种规范化和修剪。在许多情况下，使用词元和小写单词可以为相似性推理产生良好的嵌入。短语检测可能很有帮助，不仅可以改善结果，还可以识别应用领域中可能重要的复合术语。

我们使用 Gensim 来训练、存储和分析我们的嵌入。Gensim 非常流行，但你可能也想检查一下可能更快的替代方案，比如 (Py)Magnitude 或

当然，你也可以使用 TensorFlow 和 PyTorch 来训练不同类型的嵌入。

如今，语义嵌入是所有复杂机器学习任务的基础。然而，对于情感分析或释义检测等任务，你不需要单词的嵌入，而是需要句子或完整文档的嵌入。已经有许多不同的方法被提出来创建文档嵌入（Wolf, 2018; Palachy, 2019）。一种常见的方法是计算句子中词向量的平均值。spaCy 的一些模型在其词汇表中包含了词向量，并允许基于平均词向量开箱即用地计算文档相似度。然而，对词向量取平均值仅对单个句子或非常短的文档效果尚可。此外，整个方法局限于词袋模型思想，不考虑词序。

最先进的模型同时利用了语义嵌入的力量和词序。我们将在下一章中使用这样的模型进行情感分类。

## 延伸阅读

Bolukbasi, Tolga, Kai-Wei Chang, James Zou, Venkatesh Saligrama, and Adam Kalai. *Man Is to Computer Programmer as Woman Is to Homemaker? Debiasing Word Embeddings*. 2016. https://arxiv.org/abs/1607.06520.

Joulin, Armand, Edouard Grave, Piotr Bojanowski, and Tomáš Mikolov. *Bag of Tricks for Efficient Text Classification*. 2017. https://www.aclweb.org/anthology/E17-2068.

Levy, Omer, Yoav Goldberg, and Ido Dagan. *Improving Distributional Similarity with Lessons Learned from Word Embeddings*. https://www.aclweb.org/anthology/Q15-1016.

McCormick, Chris. *Word2Vec Tutorial*. http://mccormickml.com/2016/04/19/word2vec-tutorial-the-skip-gram-model and http://mccormickml.com/2017/01/11/word2vec-tutorial-part-2-negative-sampling.

Mikolov, Tomáš, Kai Chen, Greg Corrado, and Jeffrey Dean. *Efficient Estimation of Word Representations in Vector Space*. 2013. https://arxiv.org/abs/1301.3781.

Mikolov, Tomáš, Ilya Sutskever, Kai Chen, Greg Corrado, and Jeffrey Dean. *Distributed Representations of Words and Phrases and Their Compositionality*. 2013. https://arxiv.org/abs/1310.4546.

Palachy, Shay. *Beyond Word Embedding: Key Ideas in Document Embedding*. https://www.kdnuggets.com/2019/10/beyond-word-embedding-document-embedding.html.

Pennington, Jeffrey, Richard Socher, and Christopher Manning. *Glove: Global Vectors for Word Representation*. 2014. https://nlp.stanford.edu/pubs/glove.pdf.

Peters, Matthew E., Mark Neumann, Mohit Iyyer, et al. *Deep contextualized word representations*. 2018. https://arxiv.org/abs/1802.05365.

Wolf, Thomas. *The Current Best of Universal Word Embeddings and Sentence Embeddings*. 2018. https://medium.com/huggingface/universal-word-sentence-embeddings-ce48ddc8fc3a.

## 第 11 章
对文本数据执行情感分析

在我们现实世界的每一次互动中，我们的大脑不仅会潜意识地记录所说的话，还会通过面部表情、肢体语言和其他身体线索来记录反馈。然而，随着越来越多的交流数字化，它越来越多地以文本形式出现，而我们无法评估身体线索。因此，理解一个人通过其书写的文本所表达的情绪或情感，对于全面理解其信息至关重要。

例如，现在许多客户支持是通过使用软件工单系统甚至自动聊天机器人来自动化的。因此，了解客户感受的唯一方法是从他们的回复中理解情感。因此，如果我们遇到一个特别愤怒的客户，我们在回复时需要格外小心，以免进一步激怒他们。同样，如果我们想了解客户对特定产品或品牌的看法，我们可以分析他们在社交媒体渠道上关于该品牌的帖子、评论或评价中的情感，从而了解他们对品牌的感受。

从文本中理解情感是具有挑战性的，因为有几个方面需要推断，而这些方面并不直接明显。一个简单的例子是以下在亚马逊上购买的笔记本电脑的客户评论：

> 这台笔记本电脑问题多多。其速度完全符合规格，非常慢！启动时间很长。

如果一个人阅读它，他们可以检测到关于笔记本电脑速度的讽刺，以及它需要很长时间才能启动的事实，这使我们得出结论，这是一个负面评论。然而，如果我们只分析文本，很明显速度完全符合规格。启动时间长这一事实也可能被视为一件好事，除非我们知道这是一个需要很小的参数。情感分析的任务也特定于所使用的文本数据类型。例如，报纸文章是以结构化的方式撰写的，而推文和其他社交媒体文本则遵循松散的结构，包含俚语和不正确的标点符号。因此，没有一个蓝图可以适用于所有场景。相反，我们将提供一组蓝图，可用于产生成功的情感分析。

## 你将学到什么以及我们将构建什么

在本章中，我们将探索多种技术来从一段文本数据中估计情感。我们将从简单的基于规则的技术开始，逐步深入到更复杂的方法，最后使用最先进的语言模型，如 Google 的 BERT。学习这些技术的目的是提高我们对客户情感的理解，并为你提供一组可用于各种用例的蓝图。例如，结合第 2 章的 Twitter API 蓝图，你可以确定公众对某个名人或政治问题的情感。你也可以在你的组织内使用这些蓝图来分析客户投诉或支持邮件中的情感，并确定你的客户有多满意。

## 情感分析

大量信息以文本形式存在，根据交流的背景，信息可以分为客观文本和主观文本。*客观文本*包含对事实的简单陈述，就像我们在教科书或维基百科文章中可能看到的那样。这类文本通常陈述事实，不表达观点或情感。另一方面，*主观文本*传达某人的反应或包含关于情绪、心情或感受的信息。这通常可以在社交媒体渠道的推文中找到，或者客户表达意见的地方，例如产品评论。我们进行情感研究是为了理解通过文本媒介表达的个体的心理状态。因此，情感分析最适合包含此类信息的主观文本，而不是客观文本。在开始分析之前，我们必须确保我们拥有正确的数据集，以捕捉我们正在寻找的情感信息。

一段文本的情感可以在短语、句子或文档级别确定。例如，如果我们以一位客户给公司写邮件的情况为例，会有几个段落，每个段落包含多个句子。可以为每个句子计算情感，也可以为每个段落计算情感。虽然第 1 段可能是积极的，但第 3 段和第 4 段可能是消极的。因此，如果我们想确定这位客户表达的整体情感，我们就必须确定将每个段落的情感汇总到文档级别的最佳方式。在我们提供的蓝图中，我们在句子级别计算情感。

执行情感分析的技术可以分为简单的基于规则的技术和监督机器学习方法。基于规则的技术更容易应用，因为它们不需要带注释的训练数据。监督学习方法提供更好的结果，但需要额外的数据标注工作。正如我们将在用例中展示的那样，可能有一些简单的方法可以绕过这个要求。在本章中，我们将提供以下蓝图集：

- 使用基于词典的方法进行情感分析
- 通过从文本数据构建额外特征并应用监督机器学习算法进行情感分析
- 使用迁移学习技术和预训练语言模型（如 BERT）进行情感分析

## 介绍亚马逊客户评论数据集

假设你是一家领先消费电子公司市场部的分析师，想了解你的智能手机产品与竞争对手相比如何。你可以轻松比较技术规格，但更有趣的是了解消费者对产品的看法。你可以通过分析亚马逊产品评论中客户表达的情感来确定这一点。使用蓝图并汇总每个品牌每条评论的情感，你将能够识别客户如何看待每个品牌。同样，如果你的公司希望通过引入相邻类别的产品来扩展业务，该怎么办？你可以分析某个细分市场（如媒体平板电脑、智能手表或运动相机）中所有产品的客户评论，并根据汇总的情感确定一个客户满意度较低的细分市场，从而提高你产品的成功潜力。

对于我们的蓝图，我们将使用一个包含亚马逊不同产品类别客户评论集合的数据集。这个亚马逊客户评论数据集已经由斯坦福大学的研究人员抓取并编译。¹ 最后更新的版本包含 1996 年至 2018 年间亚马逊网站上多个类别的产品评论。它包括产品评论、产品评分以及其他信息，如有用性投票和产品元数据。

> 1 J. McAuley and J. Leskovec. “Hidden Factors and Hidden Topics: Understanding Rating Dimensions with Review Text.” RecSys, 2013. https://snap.stanford.edu/data/web-Amazon.html.

uct 元数据。对于我们的蓝图，我们将专注于产品评论，并且只使用那些只有一句话的评论。这是为了保持蓝图的简单性，并省去聚合步骤。包含多个句子的评论可能同时包含积极和消极情绪。因此，如果我们用相同的情绪标签标记评论中的所有句子，这将是不正确的。我们只使用部分类别的数据，以便它能放入内存并减少处理时间。这个数据集已经准备好了，但你可以参考仓库中的 Data_Preparation 笔记本来了解步骤并可能扩展它。这些蓝图适用于任何类型的数据集，因此如果你有强大的硬件或云基础设施，你可以选择更多的类别。

现在让我们看看数据集：

```python
df = pd.read_json('reviews.json', lines=True)
df.sample(5)
```

输出：

| | overall | verified | reviewerID | asin | text | summary |
|---|---|---|---|---|---|---|
| 163807 | 5 | False | A2A8GHFXUG1B28 | B0045Z4JAI | Good Decaf... it has a good flavour for a decaf :) | Nice! |
| 195640 | 5 | True | A1VU337W6PKAR3 | B00KOTIC56 | I could not ask for a better system for my small greenhouse, easy to set up and nozzles do very well | I could not ask for a better system for my small greenhouse |
| 167820 | 4 | True | A1Z5TT1B8SDLRM | B00120RBT6 | good product at a good price and saves a trip to the store | Four Stars |
| 104268 | 1 | False | A4PRXX2G8900X | B005SPI45U | I like the principle of a raw chip - something I can eat with my homemade salsa and guac - but these taste absolutely revolting. | No better alternatives but still tastes bad. |
| 51961 | 1 | True | AYETYLN YDIS2S | B00D1HLUP8 | Fake China knockoff, you get what you pay for. | Definitely not OEM |

查看数据集的摘要，我们可以看到它包含以下列：

*Overall*
这是评论者对产品的最终评分。范围从 1（最低）到 5（最高）。

*Verified*
这表示产品购买是否已通过亚马逊验证。

*ReviewerID*
这是亚马逊分配给每个评论者的唯一标识符。

*ASIN*
这是亚马逊用于识别产品的唯一产品代码。

*Text*
用户提供的评论中的实际文本。

*Summary*
这是用户提供的评论标题或摘要。

列 `text` 包含客户评论的主要内容并表达了用户的意见。虽然其他信息可能有用，但我们将专注于在蓝图中使用此列。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_320_0.png)

## 蓝图：使用基于词典的方法执行情感分析

作为处理亚马逊客户评论数据的分析师，可能遇到的第一个挑战是缺少目标标签。我们不会自动知道特定评论是积极的还是消极的。文本表达的是因为产品完美运行而感到高兴，还是因为产品首次使用就损坏而感到愤怒？在我们实际阅读评论之前，我们无法确定这一点。这是具有挑战性的，因为我们必须阅读近 300,000 条评论，并手动为每条评论分配目标情感。我们通过使用基于词典的方法来克服这个问题。

什么是词典？*词典*就像一本字典，包含一系列单词，并使用专家知识编纂而成。词典的关键区别在于它包含了特定知识，并且是为特定目的而收集的。我们将使用包含常用词并捕捉其相关情感的情感词典。一个简单的例子是单词 *happy*，情感得分为 1，另一个是单词 *frustrated*，其得分为 -1。英语有几种标准化的词典可用，流行的有 AFINN 词典、SentiWordNet、Bing Liu 的词典和 VADER 词典等。它们在词汇量大小和表示方式上彼此不同。例如，[AFINN 词典](https://www2.imm.dtu.dk/pubdb/views/publication_details.php?id=6010)以单个字典的形式出现，包含 3,300 个单词，每个单词被分配一个从 -3 到 +3 的带符号情感分数。负号/正号表示极性，数值大小表示强度。另一方面，如果我们看 [Bing Liu 词典](https://www.cs.uic.edu/~liub/FBS/sentiment-analysis.html)，它以两个列表的形式出现：一个用于积极词，另一个用于消极词，总词汇量为 6,800 个单词。大多数情感词典适用于英语，但也有适用于德语²和由这篇研究论文生成的 81 种其他语言的词典。³

句子或短语的情感是通过首先从选定的词典中识别每个单词的情感分数，然后将它们相加得出整体情感来确定的。通过使用这种技术，我们避免了手动查看每条评论并分配情感标签的需要。相反，我们依赖于为每个单词提供专家情感分数的词典。对于我们的第一个蓝图，我们将使用 Bing Liu 词典，但你可以自由扩展蓝图以使用其他词典。词典通常包含单词的几个变体并排除停用词，因此标准预处理步骤在这种方法中不是必需的。只有词典中存在的单词才会被评分。这也导致了这种方法的一个缺点，我们将在蓝图末尾讨论。

### Bing Liu 词典

Bing Liu 词典通过将单词分为表达积极意见和表达消极意见的单词来编纂。这个词典还包含拼写错误的单词，更适合用于从在线讨论论坛、社交媒体和其他类似来源提取的文本，因此在亚马逊客户评论数据上应该能产生更好的结果。

Bing Liu 词典可从作者的网站以 zip 文件形式获取，其中包含一组积极和消极单词。它也可以在 NLTK 库中作为语料库使用，我们可以在下载后使用。一旦我们提取了词典，我们将创建一个可以保存词典单词及其相应情感分数的字典。我们的下一步是为数据集中的每条评论生成分数。我们首先将 `text` 的内容转换为小写；然后使用 NLTK 包中的 `word_tokenize` 函数，我们将句子拆分为单词，并检查该单词是否是我们词典的一部分，如果是，我们将该单词的相应情感分数添加到评论的总情感分数中。作为最后一步，我们根据句子中的单词数量对此分数进行标准化。此功能封装在 `bing_liu_score` 函数中，并应用于数据集中的每条评论：

```python
from nltk.corpus import opinion_lexicon
from nltk.tokenize import word_tokenize
nltk.download('opinion_lexicon')
```

> 2 "Interest Group on German Sentiment Analysis, Multi-Domain Sentiment Lexicon for German," https://oreil.ly/WpMhF.
> 3 Yanqing Chen and Steven Skiena. Building Sentiment Lexicons for All Major Languages. Lexicons available on Kaggle.

```python
print('Total number of words in opinion lexicon', len(opinion_lexicon.words()))
print('Examples of positive words in opinion lexicon',
      opinion_lexicon.positive()[:5])
print('Examples of negative words in opinion lexicon',
      opinion_lexicon.negative()[:5])
```

输出：

Total number of words in opinion lexicon 6789
Examples of positive words in opinion lexicon ['a+', 'abound', 'abounds',
'abundance', 'abundant']
Examples of negative words in opinion lexicon ['2-faced', '2-faces',
'abnormal', 'abolish', 'abominable']

然后：

```python
### Let's create a dictionary which we can use for scoring our review text
df.rename(columns={"reviewText": "text"}, inplace=True)
pos_score = 1
neg_score = -1
word_dict = {}

### Adding the positive words to the dictionary
for word in opinion_lexicon.positive():
    word_dict[word] = pos_score

### Adding the negative words to the dictionary
for word in opinion_lexicon.negative():
    word_dict[word] = neg_score

def bing_liu_score(text):
    sentiment_score = 0
    bag_of_words = word_tokenize(text.lower())
    for word in bag_of_words:
        if word in word_dict:
            sentiment_score += word_dict[word]
    return sentiment_score / len(bag_of_words)

df['Bing_Liu_Score'] = df['text'].apply(bing_liu_score)
df[['asin','text','Bing_Liu_Score']].sample(2)
```

输出：

| asin | text | Bing_Liu_Score |
|---|---|---|
| 188097 | B00099QWOU | As expected | 0.00 |
| 184654 | B000RW1X08 | Works as designed... | 0.25 |

现在我们已经计算了情感分数，我们想检查计算出的分数是否与基于客户提供的评分的预期相符。我们不是为每条评论检查这一点，而是可以比较具有不同评分的评论之间的情感分数。我们预期一个五星评分的评论会比一个一星评分的评论有更高的情感分数。

## 基于词典方法的缺点

虽然基于词典的方法很简单，但我们观察到它存在一些明显的缺点：

-   首先，我们受限于词典的大小；如果一个词在所选词典中不存在，那么在确定该评论的情感得分时，我们就无法使用这一信息。在理想情况下，我们希望使用一个能捕捉语言中所有词汇的词典，但这是不可行的。
-   其次，我们假设所选词典是黄金标准，并信任作者提供的情感得分/极性。这是一个问题，因为特定的词典可能不适合给定的用例。在前面的例子中，Bing Liu词典是相关的，因为它捕捉了语言的在线用法，并在其词典中包含了常见的拼写错误和俚语。但如果我们处理的是推文数据集，那么VADER词典会更合适，因为它支持流行的缩写（例如，LOL）和表情符号。
-   最后，词典最大的缺点之一是它们忽略了否定。由于词典只匹配单词而不匹配短语，这会导致包含*not bad*的句子得到负面分数，而实际上它更偏向中性。

为了改进我们的情感检测，我们必须探索使用监督机器学习方法。

## 监督学习方法

使用监督学习方法是有益的，因为它允许我们对数据中的模式进行建模，并创建一个接近现实的预测函数。它还为我们提供了灵活性，可以从不同的技术中进行选择，并找出能提供最大准确性的技术。监督机器学习的更详细概述在第6章中提供。

要使用这种方法，我们需要可能不容易获得的标记数据。通常，这涉及两个或更多的人工标注员查看每条评论并确定情感。如果标注员意见不一致，那么可能需要第三位标注员来打破僵局。通常会有五位标注员，其中三位同意该意见以确认标签。这可能既繁琐又昂贵，但在处理实际业务问题时是首选方法。

然而，在许多情况下，我们无需经历昂贵的标记过程就能测试监督学习方法。一个更简单的选择是检查数据中是否有任何代理指标可以帮助我们自动标注。让我们以亚马逊评论为例来说明这一点。如果有人给了产品五星评级，那么我们可以假设他们喜欢他们使用的产品，这应该反映在他们的评论中。同样，如果有人给产品打了一星评级，那么他们对产品不满意，并会说一些负面的话。因此，我们可以使用产品评级作为特定评论是正面还是负面的代理衡量标准。评级越高，特定评论应该越正面。

## 为监督学习方法准备数据

因此，作为将我们的数据集转换为监督机器学习问题的第一步，我们将使用评级自动标注我们的评论。基于前面提供的推理，我们选择将评级为4和5的所有评论标注为正面，评级为1和2的标注为负面。在数据准备过程中，我们还过滤掉了评级为3的评论，以提供正面和负面评论之间更清晰的分隔。此步骤可以根据您的用例进行调整。

```python
df = pd.read_json('reviews.json', lines=True)

### Assigning a new [1,0] target class label based on the product rating
df['sentiment'] = 0
df.loc[df['overall'] > 3, 'sentiment'] = 1
df.loc[df['overall'] < 3, 'sentiment'] = 0

### Removing unnecessary columns to keep a simple DataFrame
df.drop(columns=[
    'reviewTime', 'unixReviewTime', 'overall', 'reviewerID', 'summary'],
    inplace=True)
df.sample(3)
```

Out:

| verified | asin | text | sentiment |
|---|---|---|---|
| True | B000C5BN72 | everything was as listed and is in use all appear to be in good working order | 1 |
| True | B00PK03IVI | this is not the product i received. | 0 |
| True | B004AIKVPC | Just like the dealership part. | 1 |

从展示的评论选择中可以看出，我们创建了一个名为sentiment的新列，其中包含1或0的值，具体取决于用户提供的评级。我们现在可以将其视为一个监督机器学习问题，我们将使用文本中的内容来预测情感：正面（1）或负面（0）。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_325_0.png)

## 蓝图：向量化文本数据并应用监督机器学习算法

在这个蓝图中，我们将构建一个监督机器学习算法，首先清理文本数据，然后执行向量化，最后应用支持向量机模型进行分类。

### 步骤1：数据准备

为了预处理数据，我们将应用第4章的正则表达式蓝图来移除任何特殊字符、HTML标签和URL：

```python
df['text_orig'] = df['text'].copy()
df['text'] = df['text'].apply(clean)
```

然后，我们将应用同一章中使用spaCy管道的数据准备蓝图。这确保文本被标准化为小写，不包含数字和标点符号，并且格式可供后续步骤使用。请注意，执行可能需要几分钟时间。在少数情况下，评论中的所有标记可能在清理步骤中被移除，因此不再包含此类评论：

```python
df["text"] = df["text"].apply(clean_text)

### Remove observations that are empty after the cleaning step
df = df[df['text'].str.len() != 0]
```

### 步骤2：训练-测试拆分

我们拆分数据，以便下一步的向量化仅使用训练数据集执行。我们创建80-20的数据拆分，并通过指定目标变量sentiment作为stratify参数，确认正面和负面类别在两个拆分中显示相似的分布：

```python
from sklearn.model_selection import train_test_split
X_train, X_test, Y_train, Y_test = train_test_split(df['text'],
                                                    df['sentiment'],
                                                    test_size=0.2,
                                                    random_state=42,
                                                    stratify=df['sentiment'])

print ('Size of Training Data ', X_train.shape[0])
print ('Size of Test Data ', X_test.shape[0])

print ('Distribution of classes in Training Data :')
print ('Positive Sentiment ', str(sum(Y_train == 1)/ len(Y_train) * 100.0))
print ('Negative Sentiment ', str(sum(Y_train == 0)/ len(Y_train) * 100.0))

print ('Distribution of classes in Testing Data :')
print ('Positive Sentiment ', str(sum(Y_test == 1)/ len(Y_test) * 100.0))
print ('Negative Sentiment ', str(sum(Y_test == 0)/ len(Y_test) * 100.0))
```

Out:

```
Size of Training Data  234108
Size of Test Data  58527
Distribution of classes in Training Data :
Positive Sentiment  50.90770071932612
Negative Sentiment  49.09229928067388
Distribution of classes in Testing Data :
Positive Sentiment  50.9081278726058
Negative Sentiment  49.09187212739419
```

### 步骤3：文本向量化

下一步是将清理后的文本转换为可用的特征。机器学习模型不理解文本数据，只能处理数字数据。我们重用第5章的TF-IDF向量化蓝图来创建向量化表示。我们选择min_df参数为10，并且不包含二元语法。此外，我们之前的步骤已经移除了停用词，因此在向量化过程中不需要处理这个问题。我们将使用相同的向量化器来转换测试集，这将在评估期间使用：

```python
from sklearn.feature_extraction.text import TfidfVectorizer

tfidf = TfidfVectorizer(min_df = 10, ngram_range=(1,1))
X_train_tf = tfidf.fit_transform(X_train)
X_test_tf = tfidf.transform(X_test)
```

## 第四步：训练机器学习模型

如第六章所述，支持向量机是处理文本数据时首选的机器学习算法。SVM在处理具有大量数值特征的数据集时表现良好，特别是我们使用的`LinearSVC`模块速度相当快。我们也可以选择基于树的方法，如随机森林或XGBoost，但根据我们的经验，其准确率相当，而且得益于快速的训练时间，实验可以更快进行：

```python
from sklearn.svm import LinearSVC

model1 = LinearSVC(random_state=42, tol=1e-5)
model1.fit(X_train_tf, Y_train)
```

输出：

```
LinearSVC(C=1.0, class_weight=None, dual=True, fit_intercept=True,
          intercept_scaling=1, loss='squared_hinge', max_iter=1000,
          multi_class='ovr', penalty='l2', random_state=42, tol=1e-05,
          verbose=0)
```

然后：

```python
from sklearn.metrics import accuracy_score
from sklearn.metrics import roc_auc_score

Y_pred = model1.predict(X_test_tf)
print('Accuracy Score - ', accuracy_score(Y_test, Y_pred))
print('ROC-AUC Score - ', roc_auc_score(Y_test, Y_pred))
```

输出：

```
Accuracy Score -  0.8658396979172006
ROC-AUC Score -  0.8660667427476778
```

如我们所见，该模型的准确率约为86%。让我们查看一些模型预测和评论文本，对模型进行感性检查：

```python
sample_reviews = df.sample(5)
sample_reviews_tf = tfidf.transform(sample_reviews['text'])
sentiment_predictions = model1.predict(sample_reviews_tf)
sentiment_predictions = pd.DataFrame(data=sentiment_predictions,
                                     index=sample_reviews.index,
                                     columns=['sentiment_prediction'])
sample_reviews = pd.concat([sample_reviews, sentiment_predictions], axis=1)
print('Some sample reviews with their sentiment - ')
sample_reviews[['text_orig', 'sentiment_prediction']]
```

输出：

```
Some sample reviews with their sentiment -
```

| text_orig | sentiment_prediction |
|---|---|
| 29500 Its a nice night light, but not much else apparently! | 1 |
| 98387 Way to small, do not know what to do with them or how to use them | 0 |
| 113648 Didn't make the room "blue" enough - returned with no questions asked | 0 |
| 281527 Excellent | 1 |
| 233713 fit like oem and looks good | 1 |

我们可以看到，该模型能够相当好地预测评论。例如，评论98387中用户认为产品太小且无法使用，被标记为负面。考虑评论233713，用户说产品很合身且看起来不错，被标记为正面。与使用Bing Liu词典的基线相比，该模型表现如何？

```python
def baseline_scorer(text):
    score = bing_liu_score(text)
    if score > 0:
        return 1
    else:
        return 0

Y_pred_baseline = X_test.apply(baseline_scorer)
acc_score = accuracy_score(Y_pred_baseline, Y_test)
print(acc_score)
```

输出：

```
0.7521998393903668
```

它确实比75%的词典基线有所提升，虽然准确率可以进一步提高，但这是一个能快速提供结果的简单蓝图。例如，如果你想确定客户对你的品牌与竞争对手的看法，那么使用这个蓝图并汇总每个品牌的情感，将让你有一个相当的了解。或者假设你想创建一个帮助人们决定是否观看电影的应用程序。使用这个蓝图处理从Twitter或YouTube评论收集的数据，你可以确定人们是更积极还是更消极，并据此提供建议。在下一个蓝图中，我们将描述一种更复杂的技术，可用于提高准确率。

## 使用深度学习的预训练语言模型

语言经过几个世纪的演变，并且仍在不断变化。虽然有语法规则和句子构成指南，但这些通常不被严格遵守，并且很大程度上取决于上下文。一个人在发推文时选择的词语与写电子邮件表达相同想法时会大不相同。在许多语言（包括英语）中，规则的例外情况太多了！因此，计算机程序很难理解基于文本的通信。这可以通过利用语言模型赋予算法更深层次的语言理解来克服。

语言模型是自然语言的数学表示，使我们能够理解句子的结构及其包含的单词。语言模型有多种类型，但我们将重点介绍在这个蓝图中使用预训练语言模型。这些语言模型最重要的特点是它们利用了深度神经网络架构，并在大量语料库上进行训练。语言模型的使用极大地提高了NLP任务的性能，如语言翻译、自动拼写纠正和文本摘要。

## 深度学习与迁移学习

深度学习通常用于描述一组利用人工神经网络的机器学习方法。ANN的灵感来源于人脑，试图模仿生物系统中神经元之间的连接和信息处理活动。简单来说，它试图使用一个跨越多层的互联节点网络来建模一个函数，网络边的权重在数据的帮助下学习。更详细的解释，请参阅Aurélien Géron的《*Hands-On Machine Learning*》（O'Reilly，2019）第二部分。

迁移学习是深度学习中的一种技术，它允许我们通过将模型*迁移*到我们的特定用例，从预训练的、广泛可用的语言模型中受益。它使我们能够将在一个任务中获得的知识和信息应用到另一个问题上。作为人类，我们擅长这样做。例如，我们最初学习弹吉他，但随后可以相对容易地将这些知识应用到更快地学习大提琴或竖琴（比完全初学者更快）。当同样的概念应用于机器学习算法时，就被称为*迁移学习*。

这个想法最初在计算机视觉行业流行起来，当时一个大规模的图像识别挑战导致几个研究小组竞争构建复杂的、多层深的神经网络，以减少挑战中的错误。其他研究人员发现，这些复杂的模型不仅在该挑战中表现良好，而且在稍作调整后也能用于其他图像识别任务。这些大型模型已经学习了图像的基本特征（想想边缘、形状等），并且可以针对特定应用进行微调，而无需从头开始训练。在过去的两年里，同样的技术已成功应用于文本分析。首先，在一个大型文本语料库（通常源自公开可用的数据源，如维基百科）上训练一个深度神经网络。所选的模型架构是LSTM或Transformer的变体。⁴ 在训练这些模型时，句子中的一个词被移除（遮蔽），预测任务是根据句子中的所有其他词来确定被遮蔽的词。回到我们的人类类比，教你怎么弹吉他的YouTube视频可能比教竖琴或大提琴的多得多。因此，先学习弹吉他是有益的，因为有大量可用资源，然后将这些知识应用到不同的任务上，比如弹竖琴或大提琴。

这样的大型模型需要大量时间来训练，可能非常耗时。幸运的是，许多研究小组已经将这些预训练模型公开发布，包括fastai的ULMFiT、Google的BERT、OpenAI的GPT-2和Microsoft的Turing。图11-1展示了应用迁移学习的最后一步，其中预训练模型的初始层保持固定，模型的最终层被重新训练以更好地适应手头的任务。通过这种方式，我们可以将预训练模型应用于特定任务，如文本分类和情感分析。

![图11-1. 迁移学习。网络中较早层的参数是通过在大型语料库上训练模型学习的，而最终层的参数被解冻，并允许在特定数据集的训练过程中进行微调。](img/2a74631bb6f3184c0f288fb668d3a3ca_330_0.png)

对于我们的蓝图，我们将使用Google发布的BERT预训练模型。BERT是*Bidirectional Encoder Representations from Transformers*的缩写。它使用Transformer架构，并使用大量文本数据训练模型。我们在这个蓝图中使用的模型（bert-base-uncased）是在合并的英文维基百科和书籍语料库上使用掩码语言模型训练的。BERT模型还有其他版本，可以在不同的语料库上训练。例如，有一个在德语维基百科文章上训练的BERT模型。掩码语言模型随机遮蔽（隐藏）输入中的一些标记，而

> ⁴ Ashish Vaswani et al. “Attention Is All You Need.” 2017. https://arxiv.org/abs/1706.03762.

目标是仅根据被掩码单词的上下文（周围单词）来预测其原始词汇ID。由于是双向的，模型会从两个方向查看每个句子，从而能更好地理解上下文。此外，BERT还使用子词作为词元，这在识别单词含义时提供了更细的粒度。另一个优势是BERT生成上下文感知的嵌入向量。例如，根据单词*cell*在句子中周围的单词，它可能指代生物学概念，也可能指监狱牢房。如需更详细地了解BERT的工作原理，请参阅第320页的“延伸阅读”。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_331_0.png)

## 蓝图：使用迁移学习技术和预训练语言模型

本蓝图将展示如何利用预训练语言模型进行情感分类。考虑这样一个用例：你希望根据表达的情感采取行动。例如，如果客户特别不满，你希望将他们转接给最优秀的客服代表。准确检测情感非常重要，否则你可能会失去他们。或者，假设你是一家严重依赖Yelp等公共网站评论和评分的小企业。为了提高评分，你希望通过提供优惠券或特殊服务来跟进不满意的客户。准确识别目标客户至关重要。在此类用例中，我们可能没有大量数据来训练模型，但高准确性很重要。我们知道情感受单词使用上下文的影响，使用预训练语言模型可以改进我们的情感预测。这使我们能够超越有限的数据集，融入通用用法的知识。

在我们的蓝图中，我们将使用Transformers库，因为它易于使用且广泛支持多种预训练模型。“选择Transformers库”部分提供了更多关于此主题的细节。Transformers库持续更新，有多位研究人员贡献。

> **选择Transformers库**

虽然多个研究团队已经开发出几种优秀的深度学习模型，但目前它们是分散的，并且在不同框架之间不兼容。例如，BERT模型主要由Google研究团队在TensorFlow上开发，无法自动在PyTorch上运行。因此，如果有人更习惯使用PyTorch，他们将需要移植/重写所有这些代码。深度学习模型也不使用标准的输入格式和其他命名约定，这使得标准化方法变得更加困难。这就是Hugging Face的Transformers库的用武之地。使用这个库有两个主要优势：

- Transformers库允许我们通过仅更改参数值来轻松选择不同的预训练模型。过去两年开发的大多数基准模型，如BERT和GPT-2，已经实现并可用。
- 它可以在PyTorch和TensorFlow中工作。截至2020年，这是两个最受欢迎的深度学习框架，Transformers库使我们能够选择其中任何一个作为底层处理框架。

Transformers库提供了一种标准化的方法，以最小的努力和代码更改来重用所有模型。我们的蓝图将利用这个库来选择一个BERT预训练模型，在Amazon评论数据集上进行微调训练，然后评估结果。我们通过使用Transformers仓库中提供的SST-2任务示例和主要的训练器类实现来构建这个蓝图。

## 步骤1：加载模型和分词

使用Transformers库的第一步是导入所选模型所需的三个类。这包括用于存储重要模型参数的*config*类；用于分词和准备文本以进行模型训练的*tokenizer*；以及定义模型架构和权重的*model*类。这些类特定于模型架构，如果我们想使用不同的架构，则需要导入相应的类。我们从一个预训练模型实例化这些类，并选择最小的BERT模型，bert-base-uncased，它有12层深，包含1.1亿个参数！

使用Transformers库的优势在于它已经为许多模型架构提供了多个预训练模型，你可以在这里查看。当我们从预训练模型实例化一个模型类时，模型架构和权重会从Hugging Face托管的AWS S3存储桶下载。第一次可能需要一些时间，但之后它会缓存在你的机器上，从而无需后续下载。注意，由于我们使用预训练模型来预测情感（正面与负面），我们指定`finetuning_task='binary'`。我们在随附的笔记本中提供了额外的说明，以确保在运行此蓝图之前安装了额外的Python包。

```python
from transformers import BertConfig, BertTokenizer, BertForSequenceClassification

config = BertConfig.from_pretrained('bert-base-uncased', finetuning_task='binary')
tokenizer = BertTokenizer.from_pretrained('bert-base-uncased')
model = BertForSequenceClassification.from_pretrained('bert-base-uncased')
```

我们必须将输入文本数据转换为模型架构所需的标准格式。我们定义了一个简单的get_tokens方法，将我们评论的原始文本转换为数值。预训练模型将每个观测值作为固定长度的序列接受。因此，如果一个观测值短于最大序列长度，则用空（零）词元填充；如果更长，则被截断。每个模型架构都有其支持的最大序列长度。tokenizer类提供了一个tokenize函数，该函数将句子分割为词元，填充句子以创建固定长度的序列，最后将其表示为可在模型训练期间使用的数值。此函数还添加了一个注意力掩码，以区分我们拥有实际单词的位置和包含填充字符的位置。以下是此过程如何工作的示例：

```python
def get_tokens(text, tokenizer, max_seq_length, add_special_tokens=True):
    input_ids = tokenizer.encode(text,
                                add_special_tokens=add_special_tokens,
                                max_length=max_seq_length,
                                pad_to_max_length=True)
    attention_mask = [int(id > 0) for id in input_ids]
    assert len(input_ids) == max_seq_length
    assert len(attention_mask) == max_seq_length
    return (input_ids, attention_mask)

text = "Here is the sentence I want embeddings for."
input_ids, attention_mask = get_tokens(text,
                                       tokenizer,
                                       max_seq_length=30,
                                       add_special_tokens = True)
input_tokens = tokenizer.convert_ids_to_tokens(input_ids)
print (text)
print (input_tokens)
print (input_ids)
print (attention_mask)
```

输出：

```
Here is the sentence I want embeddings for.
['[CLS]', 'here', 'is', 'the', 'sentence', 'i', 'want', 'em', '##bed',
'##ding', '##s', 'for', '.', '[SEP]', '[PAD]', '[PAD]', '[PAD]', '[PAD]',
'[PAD]', '[PAD]', '[PAD]', '[PAD]', '[PAD]', '[PAD]', '[PAD]', '[PAD]',
'[PAD]', '[PAD]', '[PAD]', '[PAD]']
[101, 2182, 2003, 1996, 6251, 1045, 2215, 7861, 8270, 4667, 2015, 2005, 1012,
102, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
[1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
0, 0, 0, 0, 0]
```

我们观察到的第一个词元是[CLS]词元，它代表分类，是BERT模型的预训练任务之一。此词元用于标识句子的开头，并存储整个句子的聚合表示。

模型中的句子。我们还看到句子末尾的[SEP]标记，它代表*分隔符*。当BERT用于非分类任务（如语言翻译）时，每个观测值会包含一对文本（例如，英文文本和法文文本），[SEP]标记用于分隔第一个文本和第二个文本。然而，由于我们正在构建一个分类模型，分隔符标记后面跟着[PAD]标记。我们指定序列长度为30，由于我们的测试观测值没有那么长，因此在末尾添加了多个填充标记。另一个有趣的观察是，像*embedding*这样的词不是一个标记，而是实际上被拆分为em、##bed、##ding和##s。##用于标识子词标记，这是BERT模型的一个特殊特性。这使得模型能够更好地区分词根、前缀和后缀，并尝试推断它可能未见过的单词的含义。

需要注意的一个重要点是，由于深度学习模型使用基于上下文的方法，建议使用原始形式的文本而不进行任何预处理，从而允许分词器从其词汇表中生成所有可能的标记。因此，我们必须使用原始的text_orig列而不是清理后的text列来再次拆分数据。之后，让我们对训练和测试数据应用相同的函数，这次使用max_seq_length为50：

```
X_train, X_test, Y_train, Y_test = train_test_split(df['text_orig'],
                                              df['sentiment'],
                                              test_size=0.2,
                                              random_state=42,
                                              stratify=df['sentiment'])

X_train_tokens = X_train.apply(get_tokens, args=(tokenizer, 50))
X_test_tokens = X_test.apply(get_tokens, args=(tokenizer, 50))
```

深度学习模型使用TensorFlow和PyTorch等框架在GPU上进行训练。张量是这些框架用于表示和处理数据的基本数据结构，可以存储N维数据。可视化张量的一种简单方法是与棋盘进行类比。假设我们用0标记一个空位，用1标记一个被白子占据的位置，用2标记一个被黑子占据的位置。我们得到一个8 × 8的矩阵，表示棋盘在给定时间点的状态。如果我们现在想要跟踪并存储多次移动，那么我们会得到多个8 × 8矩阵，这些矩阵可以存储在我们称为*张量*的东西中。张量是数据的n维表示，包含一组作为空间坐标函数的分量。跟踪历史棋步的张量将是一个3阶张量，而初始的8 × 8矩阵也可以被视为一个张量，但它是2阶的。

这是一个简化的解释，但为了更深入地理解，我们建议阅读Joseph C. Kolecki所著的《面向物理和工程学生的张量导论》。在我们的案例中，我们创建了三个张量，分别包含标记（包含多个大小为50的数组的张量）、输入掩码（包含大小为50的数组的张量）和目标标签（包含大小为1的标量的张量）：

```
import torch
from torch.utils.data import TensorDataset

input_ids_train = torch.tensor(
    [features[0] for features in X_train_tokens.values], dtype=torch.long)
input_mask_train = torch.tensor(
    [features[1] for features in X_train_tokens.values], dtype=torch.long)
label_ids_train = torch.tensor(Y_train.values, dtype=torch.long)

print (input_ids_train.shape)
print (input_mask_train.shape)
print (label_ids_train.shape)
```

输出：

```
torch.Size([234104, 50])
torch.Size([234104, 50])
torch.Size([234104])
```

我们可以查看这个张量的内容，看到它包含句子中每个标记到BERT词汇表的映射。数字101表示开始，102表示评论句子的结束。我们将这些张量组合成一个TensorDataset，这是在模型训练期间加载所有观测值的基本数据结构：

```
input_ids_train[1]
```

输出：

```
tensor([ 101, 2009, 2134, 1005, 1056, 2147, 6314, 2055, 2009, 1037, 5808, 1997,
        2026, 2769,  102,     0,     0,     0,     0,     0,     0,     0,     0,
           0,     0,     0,     0,     0,     0,     0,     0,     0,     0,     0,
           0,     0,     0,     0,     0,     0,     0,     0,     0,     0,     0,
           0,     0,     0,     0,     0])
```

然后：

```
train_dataset = TensorDataset(input_ids_train,input_mask_train,label_ids_train)
```

## 第2步：模型训练

现在我们已经预处理并标记化了数据，我们准备好训练模型了。由于深度学习模型的内存使用量和计算需求很大，我们采用与之前蓝图中使用的SVM模型不同的方法。所有训练观测值被分成批次（由train_batch_size定义，并使用RandomSampler从所有观测值中随机采样），并通过模型的层向前传递。当模型通过批次看到所有训练观测值时，它就完成了一个epoch的训练。因此，一个epoch就是对训练数据中所有观测值的一次遍历。batch_size和epoch数量的组合决定了模型训练所需的时间。选择较大的batch_size会减少一个epoch中的前向传递次数，但可能导致更高的内存消耗。选择较大的epoch数量会给模型更多时间学习参数的正确值，但也会导致更长的训练时间。对于这个蓝图，我们定义batch_size为64，num_train_epochs为2：

```
from torch.utils.data import DataLoader, RandomSampler

train_batch_size = 64
num_train_epochs = 2

train_sampler = RandomSampler(train_dataset)
train_dataloader = DataLoader(train_dataset,
                              sampler=train_sampler,
                              batch_size=train_batch_size)
t_total = len(train_dataloader) // num_train_epochs

print ("Num examples = ", len(train_dataset))
print ("Num Epochs = ", num_train_epochs)
print ("Total train batch size  = ", train_batch_size)
print ("Total optimization steps = ", t_total)
```

输出：

```
Num examples =  234104
Num Epochs =  2
Total train batch size  =  64
Total optimization steps =  1829
```

当一个批次中的所有观测值都通过模型的层向前传递后，反向传播算法会在反向方向上应用。这种技术允许我们自动计算神经网络中每个参数的梯度，从而为我们提供一种调整参数以减少误差的方法。这类似于随机梯度下降的工作原理，但我们不打算详细解释。*动手学机器学习*（O'Reilly，2019）的第4章提供了很好的介绍和数学解释。需要注意的关键点是，在训练深度学习算法时，影响反向传播的参数（如学习率和优化器的选择）决定了模型学习参数并达到更高准确性的速度。然而，没有科学理由表明某种方法或值更好，但许多研究者⁵试图确定最佳选项是什么。我们根据BERT论文中的参数和Transformers库中的建议，为蓝图做出了明智的选择，如下所示：

5 Robin M. Schmidt, Frank Schneider, and Philipp Hennig. “Descending through a Crowded Valley: Benchmarking Deep Learning Optimizers.” 2020. https://arxiv.org/pdf/2007.01547.pdf.

```
from transformers import AdamW, get_linear_schedule_with_warmup

learning_rate = 1e-4
adam_epsilon = 1e-8
warmup_steps = 0

optimizer = AdamW(model.parameters(), lr=learning_rate, eps=adam_epsilon)
scheduler = get_linear_schedule_with_warmup(optimizer,
                                            num_warmup_steps=warmup_steps,
                                            num_training_steps=t_total)
```

在设置训练循环之前，我们检查是否有GPU可用（参见“使用Google Colab免费使用GPU”）。如果有，模型和输入数据将被传输到GPU，然后我们通过运行输入通过模型来产生输出，从而设置前向传递。由于我们已经指定了标签，我们已经知道与实际值的偏差（损失），我们使用计算梯度的反向传播来调整参数。优化器和调度器步骤用于确定参数调整的量。注意将梯度裁剪到最大值的特殊条件，以防止梯度爆炸问题。

### 使用Google Colab免费使用GPU

神经网络架构的普及和BERT等模型成功的主要驱动因素之一是使用图形处理单元（GPU）。使用GPU允许并行操作，特别是深度神经网络所依赖的矩阵乘法。这使我们能够训练具有多层的复杂神经网络架构，这是CPU永远无法提供的。如果你的笔记本电脑或台式机没有配备最新的（NVIDIA）GPU，这使得使用这些预训练模型进行实验变得更加困难，人们必须选择AWS等云提供商，并按使用情况租用带有GPU的机器。

但是有了Google Colab（Colaboratory），我们有了一个免费的替代方案。Google Colab是一个运行在Google Cloud上的Jupyter notebook类型的环境。你可以通过浏览器访问它，就像Jupyter notebook一样，并在单元格界面中运行命令。最大的优势是你可以将运行时环境更改为GPU，所有代码都将免费使用GPU执行。免费选项在运行笔记本的时间长度上有限制，但它也提供付费月度订阅，可以增强这些限制。

要使用此功能，你必须拥有一个Google帐户，然后登录https://colab.research.google.com，创建一个新笔记本，然后选择“编辑”>“运行时设置”。从“硬件加速器”的下拉菜单中，选择GPU。一旦你完成代码运行后，你还可以将此笔记本保存到Google Drive或下载为Jupyter笔记本。

现在，我们将所有这些步骤封装在嵌套的for循环中——外层循环遍历每个epoch，内层循环遍历该epoch中的每个batch——并使用之前介绍的TQDM库来跟踪训练进度，同时打印损失值：

```
from tqdm import trange, notebook

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
train_iterator = trange(num_train_epochs, desc="Epoch")

### 将模型设置为'训练'模式
model.train()

for epoch in train_iterator:
    epoch_iterator = notebook.tqdm(train_dataloader, desc="Iteration")
    for step, batch in enumerate(epoch_iterator):

        # 在每次迭代开始时重置所有梯度
        model.zero_grad()

        # 将模型和输入数据移至GPU
        model.to(device)
        batch = tuple(t.to(device) for t in batch)

        # 确定模型的输入
        inputs = {'input_ids':      batch[0],
                  'attention_mask': batch[1],
                  'labels':         batch[2]}

        # 前向传播：输入 -> 模型 -> 输出
        outputs = model(**inputs)

        # 计算偏差（损失）
        loss = outputs[0]
        print("\r%f" % loss, end='')

        # 反向传播损失（自动计算梯度）
        loss.backward()

        # 通过将梯度限制在1.0来防止梯度爆炸
        torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)

        # 更新参数和学习率
        optimizer.step()
        scheduler.step()
```

到目前为止，我们执行的步骤已经微调了我们下载的BERT模型的参数，使其适应亚马逊客户评论的情感分析。如果模型正在正确学习参数值，你应该观察到损失值在多次迭代中逐渐减少。在训练步骤结束时，我们可以将模型和分词器保存到选定的输出文件夹中：

```
model.save_pretrained('outputs')
```

## 步骤3：模型评估

在测试数据上评估我们的模型与训练步骤类似，只有细微差别。首先，我们必须评估整个测试数据集，因此不需要进行随机采样；相反，我们使用`SequentialSampler`类来加载观测数据。然而，我们仍然受到一次可以加载的观测数据数量的限制，因此必须使用`test_batch_size`来确定此数量。其次，我们不需要反向传播或参数调整，只执行前向传播。模型为我们提供包含损失值和输出概率的输出张量。我们使用`np.argmax`函数来确定具有最大概率的输出标签，并通过与实际标签比较来计算准确率：

```
import numpy as np
from torch.utils.data import SequentialSampler

test_batch_size = 64
test_sampler = SequentialSampler(test_dataset)
test_dataloader = DataLoader(test_dataset,
                             sampler=test_sampler,
                             batch_size=test_batch_size)

### 加载之前保存的预训练模型
### model = model.from_pretrained('/outputs')

### 初始化预测标签和实际标签
preds = None
out_label_ids = None

### 将模型设置为"评估"模式
model.eval()

for batch in notebook.tqdm(test_dataloader, desc="Evaluating"):
    # 将模型和输入数据移至GPU
    model.to(device)
    batch = tuple(t.to(device) for t in batch)

    # 在'eval'模式下不跟踪任何梯度
    with torch.no_grad():
        inputs = {'input_ids':      batch[0],
                  'attention_mask': batch[1],
                  'labels':         batch[2]}

        # 前向传播通过模型
        outputs = model(**inputs)

        # 由于提供了标签，我们获得了损失
        tmp_eval_loss, logits = outputs[:2]

        # 测试数据集中可能有多个batch的数据
        if preds is None:
            preds = logits.detach().cpu().numpy()
            out_label_ids = inputs['labels'].detach().cpu().numpy()
        else:
            preds = np.append(preds, logits.detach().cpu().numpy(), axis=0)
            out_label_ids = np.append(out_label_ids,
                                      inputs['labels'].detach().cpu().numpy(),
                                      axis=0)

### 获取最终损失、预测和准确率
preds = np.argmax(preds, axis=1)
acc_score = accuracy_score(preds, out_label_ids)
print ('Accuracy Score on Test data ', acc_score)
```

输出：
Accuracy Score on Test data  0.9535086370393152

我们的测试数据结果显示，模型准确率提高到了95%——与我们之前使用TF-IDF和SVM的基线相比，提高了10个百分点。这就是使用最先进的语言模型的好处，很可能是BERT使用大量语料库进行训练的结果。评论相当简短，而之前的模型只能从这些数据中学习关系。另一方面，BERT具有上下文感知能力，可以*迁移*它关于评论中单词的先验信息。可以通过微调超参数（如`learning_rate`）或训练更多epoch来提高准确率。由于预训练语言模型的参数数量远远超过我们用于微调的观测数据数量，我们必须在此过程中注意避免过拟合！

![](img/2a74631bb6f3184c0f288fb668d3a3ca_340_0.png)

**使用保存的模型**

如果你单独运行评估，可以直接加载微调后的模型，无需再次训练。请注意，这与我们最初用于从`transformers`加载预训练模型的函数相同，但这次我们使用的是自己训练的微调模型。

如你所见，使用预训练语言模型提高了我们模型的准确率，但也涉及许多额外步骤，并可能产生成本，例如使用GPU（在CPU上训练一个有用的模型可能需要50-100倍的时间）。预训练模型相当大，内存效率不高。在生产环境中使用这些模型通常更复杂，因为将数百万个参数加载到内存中需要时间，并且由于推理时间较长，它们对于实时场景效率低下。一些预训练模型，如DistilBERT和ALBERT，专门开发用于在准确率和模型简洁性之间实现更有利的权衡。你可以通过重用蓝图并将相应的模型类更改为选择`distil-bert-uncased`或`albert-base-v1`模型（在Transformers库中可用）来轻松尝试，以检查准确率。

## 总结

在本章中，我们介绍了几种可用于情感分析的蓝图。它们范围从简单的基于词典的方法到复杂的最先进的语言模型。如果你的用例是一次性分析，使用Twitter数据确定特定主题的情感，那么第一个蓝图最合适。如果你希望根据客户评论中表达的情感创建产品/品牌排名，或根据情感路由客户投诉，那么如第二和第三个蓝图所述的监督机器学习方法会更合适。如果准确率至关重要，使用预训练语言模型可以获得最佳结果，但这是一种更复杂且更昂贵的技术。每个蓝图都适用于特定的用例，关键是要确定哪种方法适合你的需求。通常，你必须找到一种对你的用例有效的方法，建议总是从简单开始，然后增加复杂性以获得更好的结果。

## 延伸阅读

Kolecki, Joseph C. “An Introduction to Tensors for Students of Physics and Engineering.” https://www.grc.nasa.gov/WWW/k-12/Numbers/Math/documents/Tensors_TM2002211716.pdf.

McCormick, Chris, and Nick Ryan. “BERT Word Embedding Tutorial.” http://mccormickml.com/2019/05/14/BERT-word-embeddings-tutorial.

## 第12章

## 构建知识图谱

在本书中，我们已经通过许多蓝图来处理文本分析。我们的目标始终是借助统计学和机器学习来识别数据中的模式。在第10章中，我们解释了如何使用嵌入来回答诸如“柏林之于德国，就像巴黎之于法国吗？”这类问题。嵌入代表了某种从训练文档中基于相似性概念学习到的隐性知识。

相比之下，知识库由结构化的陈述组成，形式如“柏林是德国的首都”。在这种情况下，“是……的首都”是柏林和德国这两个特定实体之间精确定义的关系。由许多实体及其关系形成的网络在数学意义上是一个图，即知识图谱。图12-1展示了一个简单的知识图谱来说明这个例子。在本章中，我们将介绍从非结构化文本中提取结构化信息并构建基本知识图谱的蓝图。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_344_0.png)

## 你将学到什么以及我们将构建什么

信息提取是自然语言处理中最困难的任务之一，因为语言的复杂性和固有的歧义性。因此，我们需要应用一系列不同的步骤来发现实体和关系。本节中的示例用例是基于关于公司的商业新闻文章创建一个知识图谱。

在本章中，我们将深入探讨spaCy的高级语言处理功能。我们将使用预训练的神经网络模型，结合自定义规则，进行命名实体识别、共指消解和关系提取。我们还将解释执行实体链接的必要步骤，但不会深入实现细节。

阅读本章后，你将具备开始构建自己的知识库所需的基本语言和技术知识。你可以在我们的[GitHub仓库](https://github.com)中找到本章的源代码和更多信息。

## 知识图谱

知识图谱是一个大型语义网络。它由节点（实体，如人物、地点、事件或公司）和边（代表这些节点之间形式化的关系）组成，如图12-1所示。

所有大公司，如谷歌、微软、Facebook等，都使用知识图谱来驱动其搜索引擎和查询服务。¹ 如今，越来越多的公司正在构建自己的知识图谱，以获取市场洞察或驱动聊天机器人。但最大的知识图谱分布在全球各地：*关联开放数据*指的是网络上所有可以通过统一资源标识符（URI）识别的可用数据。它是语义网领域20年学术发展的成果（参见第325页的“语义网与RDF”）。

节点和边的类型由*本体*精确定义，本体本身是一个领域内术语的知识库。例如，公共本体Wikidata为图12-1中使用的所有类型提供了定义。² 这些定义中的每一个都有一个唯一的URI（例如，“城市”是http://www.wikidata.org/wiki/Q515）。事实上，Wikidata以可查询的格式同时包含了类型定义和实际对象。

¹ 参见 Natasha Noy, Yuqing Gao, Anshu Jain, Anant Narayanan, Alan Patterson, and Jamie Taylor. *Industry-scale Knowledge Graphs: Lessons and Challenges*. 2019. https://queue.acm.org/detail.cfm?id=3332266.
² 详情参见 https://oreil.ly/nzhUR。

## 语义网与RDF

蒂姆·伯纳斯-李在2001年提出了*语义网*一词，其愿景是让网络上的数据对计算机可理解。³ 如今，大量知识以公共知识图谱的形式提供。例如，Wikidata和DBpedia是两个与维基百科相关的巨大知识库。

RDF，即资源描述框架，是W3C标准，定义了实体及其属性和关系的表示法。其目的是简化知识库之间的知识互联。RDF中的基本概念是*资源*和*陈述*。资源是“事物”，如实体、类型或字面值。*陈述*是资源的主语-谓语-宾语*三元组*，例如*柏林(Q64) 是(P1376) 德国的首都(Q183)*。示例中的数字是所提及实体和关系“是……的首都”的唯一Wikidata标识符。唯一标识符和标准化定义是互联公共和私有知识库的基础。

像Wikidata这样的公共知识库提供了使用SPARQL查询其数据的可能性。SPARQL是一种基于RDF的查询语言。例如，你可以访问Wikidata SPARQL端点，并请求与你领域相关的实体列表。在GitHub上本章的笔记本中，你会找到一个额外的蓝图，它查询Wikidata SPARQL端点。它请求所有美国部门及其别名列表，并将结果作为Pandas数据框返回。

## 信息提取

从文本中提取结构化信息需要几个典型步骤，如图12-2所示。第一步，*命名实体识别*，在文本中查找命名实体的*提及*，并用正确的类型（例如，人物、组织或地点）进行标记。同一实体通常在文档中通过名称的不同变体或代词被多次引用。第二步，*共指消解*，识别并解决这些*共指*，以防止重复和信息丢失。

与共指消解密切相关，通常是下一步的任务是*实体链接*。这里的目标是将文本中的提及链接到本体中的唯一真实世界实体，例如，将*柏林*链接到URI http://www.wikidata.org/entity/Q64。这样，任何歧义都被消除了：Q64是德国的柏林，而不是新罕布什尔州的柏林（顺便说一句，后者在Wikidata中是Q821244）。这对于连接来自不同来源的信息并真正构建知识库至关重要。

> ³ Tim Berners-Lee et al., “The Semantic Web: a New Form of Web Content that is Meaningful to Computers Will Unleash a Revolution of New Possibilities.” *Scientific American* 284 No. 5: May 2001.

![](img/2a74631bb6f3184c0f288fb668d3a3ca_347_0.png)

图12-2. 信息提取的过程。

最后一步，*关系提取*，识别这些实体之间的关系。在应用场景中，你通常只会考虑少数几个感兴趣的关系，因为从任意文本中正确提取这类信息很困难。

最后，你可以将图存储在图数据库中，作为基于知识的应用程序的后端。这样的图数据库将数据存储为RDF三元组（*三元组存储*）或属性图的形式，其中节点和边可以具有任意属性。常用的图数据库例如GraphDB（三元组存储）、Neo4j和Grakn（属性图）。

对于每个步骤，你都可以在基于规则的方法和机器学习之间做出选择。我们将使用spaCy的可用模型以及额外的规则。不过，我们不会训练自己的模型。使用规则来提取领域特定知识的优势在于，你可以快速开始，无需训练数据。正如我们将看到的，结果允许进行一些非常有趣的分析。但如果你计划大规模构建企业知识库，你可能需要为命名实体和关系检测以及实体链接训练自己的模型。

## 介绍数据集

假设你在金融行业工作，想要跟踪并购新闻。如果你能自动识别公司名称及其参与的交易类型，并将结果提供在知识库中，那将非常棒。在本章中，我们将解释提取有关公司的一些信息的构建模块。例如，我们将提取“公司1收购公司2”这样的关系。

为了模拟这种场景，我们使用一个公开可用的数据集，即著名的路透社-21578新闻语料库。它包含路透社在1987年发布的90个类别的20,000多篇新闻文章。选择这个数据集是因为它免费且易于获取。事实上，它作为NLTK标准语料库之一提供，你可以简单地用NLTK下载：

```python
import nltk
nltk.download('reuters')
```

我们将仅处理来自收购类别（acq）的文章。为了使其符合我们的需求，我们将所有文章加载到一个单独的DataFrame中，并按照第94页“清洗文本数据”中的蓝图进行了一些数据清洗。干净的数据对于识别命名实体和关系至关重要，因为神经网络模型受益于结构良好的句子。对于这个数据集，我们替换了HTML转义字符，移除了股票代码符号，将*mln*等缩写替换为*million*，并纠正了一些拼写错误。我们还删除了标题，因为它们仅用大写字母书写。不过，完整的文章正文被保留了下来。所有清洗步骤都可以在GitHub上的笔记本中找到。让我们来看一下我们DataFrame中清洗后文章的一个样本：

> USAir Group Inc表示，匹兹堡的一家美国地区法院发布了一项临时限制令，以阻止Trans World Airlines Inc购买更多USAir股份。USAir表示，该命令是针对其诉讼发出的，指控TWA董事长Carl Icahn和TWA违反了联邦法律并发表了误导性声明。TWA上周表示，它拥有USAir 15%的股份。它还提出以每股52美元现金或14亿美元的价格收购该公司。

因此，这就是我们在制定信息提取蓝图时所考虑的数据。然而，以下章节中的大多数句子都是简化的例子，以便更好地解释概念。

## 命名实体识别

数据清洗之后，我们可以开始信息提取过程的第一步：命名实体识别。命名实体识别在第4章作为spaCy标准管道的一部分被简要介绍过。spaCy是我们本章所有蓝图的首选库，因为它速度快，并且具有可扩展的API，我们将加以利用。但你也可以使用Stanza或Flair（参见第329页的“NER的替代方案：Stanza和Flair”）。

spaCy为多种语言提供了训练好的NER模型。英语模型是在包含18种不同实体类型的大型OntoNotes5语料库上训练的。表12-1列出了其中的一部分。其余类型用于数字实体。

表12-1. OntoNotes 5语料库NER类型子集

| NER类型 | 描述 | NER类型 | 描述 |
| :--- | :--- | :--- | :--- |
| PERSON | 人物，包括虚构人物 | PRODUCT | 车辆、武器、食品等（不包括服务） |
| NORP | 国籍或宗教或政治团体 | EVENT | 命名的飓风、战役、战争、体育赛事等 |
| FAC | 设施：建筑物、机场、高速公路、桥梁等 | WORK_OF_ART | 书籍、歌曲等的标题 |
| ORG | 组织：公司、机构、团体等 | LAW | 被制定为法律的命名文件 |
| GPE | 国家、城市、州 | LANGUAGE | 任何命名的语言 |
| LOCATION | 非GPE地点、山脉、水体 | | |

当你加载语言模型时，NER标注器默认启用。让我们从使用标准（小型）英语模型en_core_web_sm初始化一个nlp对象开始，并打印NLP管道的组件：4

```
nlp = spacy.load('en_core_web_sm')
print(*nlp.pipeline, sep='\n')
```

输出：

```
('tagger', <spacy.pipeline.pipes.Tagger object at 0x7f98ac6443a0>)
('parser', <spacy.pipeline.pipes.DependencyParser object at 0x7f98ac7a07c0>)
('ner', <spacy.pipeline.pipes.EntityRecognizer object at 0x7f98ac7a0760>)
```

一旦文本被处理，我们就可以直接通过doc.ents访问命名实体。每个实体都有一个文本和一个描述实体类型的标签。这些属性在以下代码的最后一行中被使用，以打印在此文本中识别出的实体列表：

```
text = """Hughes Tool Co Chairman W.A. Kistler said its merger with
Baker International Corp was still under consideration.
We hope to come soon to a mutual agreement, Kistler said.
The directors of Baker filed a law suit in Texas to force Hughes
to complete the merger."""
doc = nlp(text)

print(*[(e.text, e.label_) for e in doc.ents], sep=' ')
```

输出：

```
(Hughes Tool Co, ORG) (W.A. Kistler, PERSON) (Baker International Corp, ORG)
(Kistler, ORG) (Baker, PERSON) (Texas, GPE) (Hughes, ORG)
```

使用spaCy简洁的可视化模块displacy，我们可以生成句子及其命名实体的可视化表示。这有助于检查结果：

```
from spacy import displacy
displacy.render(doc, style='ent')
```

输出：

Hughes Tool Co ORG Chairman W.A. Kistler PERSON said its merger with Baker International Corp ORG was still under consideration. We hope to come soon to a mutual agreement, Kistler ORG said. The directors of Baker PERSON filed a law suit in Texas GPE to force Hughes ORG to complete the merger.

总的来说，spaCy的命名实体识别器表现良好。在我们的例子中，它能够检测到所有命名实体。然而，第二句和第三句中*Kistler*和*Baker*的标签并不正确。事实上，区分人物和组织对NER模型来说是一个相当大的挑战，因为这些实体类型的使用方式非常相似。我们将在后面基于名称的共指消解蓝图中解决此类问题。

### NER的替代方案：Stanza和Flair

Stanza 1.0.0于2020年3月发布，之前被称为StanfordNLP。与spaCy类似，它旨在以一致的方式支持多种语言。它还包括一个Python API，用于著名的CoreNLP Java包中的额外语言功能。

Stanza的API与spaCy的非常相似。更好的是，由Explosion的spaCy开发团队官方维护的spacy_stanza库为Stanza NLP管道提供了一个包装器。因此，你可以使用本章基于spaCy的蓝图，同时如果你想的话，也可以利用Stanza的模型。在撰写本书时，Stanza的英语模型在我们的例子中比spaCy 2.3.2的模型更准确。但它们体积庞大，因此速度慢得多。据报道，spaCy 3.0中的模型与Stanza的模型一样准确，并且速度显著更快。

另一个拥有优秀NER模型的流行NLP库是Flair。Flair由柏林洪堡大学和Zalando Research的人员开发，现在是PyTorch生态系统的一部分。它绝对值得一看。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_350_0.png)

## 蓝图：使用基于规则的命名实体识别

如果你想识别模型未训练过的领域特定实体，你当然可以用spaCy训练自己的模型。但训练模型需要大量的训练数据。通常，为自定义实体类型指定简单的规则就足够了。在本节中，我们将展示如何使用规则来检测路透社数据集中的政府组织，例如“司法部”（或“司法部”的另一种说法）。

spaCy为此提供了一个EntityRuler，这是一个管道组件，可以与统计命名实体识别器结合使用或替代它。与正则表达式搜索相比，spaCy的匹配引擎更强大，因为模式是在spaCy的token序列上定义的，而不仅仅是字符串。因此，你可以使用任何token属性，如词元或词性标签来构建你的模式。

那么，让我们定义一些模式规则来匹配美国政府部门和“证券交易委员会”，后者在我们的语料库中经常被提及：

```
from spacy.pipeline import EntityRuler

departments = ['Justice', 'Transportation']
patterns = [{"label": "GOV",
            "pattern": [{"TEXT": "U.S.", "OP": "?"},
                       {"TEXT": "Department"}, {"TEXT": "of"},
                       {"TEXT": {"IN": departments}, "ENT_TYPE": "ORG"}]},
           {"label": "GOV",
            "pattern": [{"TEXT": "U.S.", "OP": "?"},
                       {"TEXT": {"IN": departments}, "ENT_TYPE": "ORG"},
                       {"TEXT": "Department"}]},
           {"label": "GOV",
            "pattern": [{"TEXT": "Securities"}, {"TEXT": "and"},
                       {"TEXT": "Exchange"}, {"TEXT": "Commission"}]}]
```

每条规则由一个字典组成，包含一个标签（在我们的例子中是自定义实体类型GOV）和一个token序列必须匹配的模式。你可以为同一个标签指定多条规则，就像我们这里所做的那样。⁵例如，第一条规则匹配文本为“U.S.”（可选，由“OP”: “?”表示）、“Department”、“of”以及“Justice”或“Transportation”的token序列。请注意，这条规则和第二条规则细化了已经识别出的ORG类型的实体。因此，这些模式必须在spaCy的命名实体模型之上应用，而不是替代它。

基于这些模式，我们创建一个EntityRuler并将其添加到我们的管道中：

```
entity_ruler = EntityRuler(nlp, patterns=patterns, overwrite_ents=True)
nlp.add_pipe(entity_ruler)
```

现在，当我们调用nlp时，这些组织将自动被标记为新的类型GOV：

```
text = """Justice Department is an alias for the U.S. Department of Justice.
Department of Transportation and the Securities and Exchange Commission
are government organisations, but the Sales Department is not."""
```

5 有关语法的解释，请参阅spaCy的基于规则的匹配使用文档，并查看https://explosion.ai/demos/matcher上的交互式模式探索器。

## 蓝图：规范化命名实体

简化不同实体指称解析为单一名称的一种方法是对指称进行规范化或标准化。这里，我们将进行一次初步的规范化，这通常很有帮助：移除非特定的后缀和前缀。请看这个例子：

```python
text = "Baker International's shares climbed on the New York Stock Exchange."

doc = nlp(text)
print(*([t.text for t in e], e.label_) for e in doc.ents], sep='\n')
```

输出：

(['Baker', 'International', "'s"], 'ORG')
(['the', 'New', 'York', 'Stock', 'Exchange'], 'ORG')

在第一个句子中，词元序列 Baker International's 被检测为一个实体，尽管所有格 's 并非公司名称的一部分。类似的情况还有 New York Stock Exchange 中的冠词。无论冠词是否确实是名称的一部分，实体有时会带冠词引用，有时则不带。因此，普遍移除冠词和所有格 's 简化了指称的链接。

> 与任何规则一样，存在出错的可能性：想想 The Wall Street Journal 或 McDonald's。如果需要在这些情况下保留冠词或所有格 's，必须为规则定义例外情况。

我们的蓝图函数展示了如何在 spaCy 中实现规范化，例如移除开头的冠词和结尾的 all格 's。由于不允许就地更新实体，我们创建实体的副本并对此副本应用修改：

```python
from spacy.tokens import Span

def norm_entities(doc):
    ents = []
    for ent in doc.ents:
        if ent[0].pos_ == "DET": # 开头的冠词
            ent = Span(doc, ent.start+1, ent.end, label=ent.label)
        if ent[-1].pos_ == "PART": # 结尾的助词，如 's
            ent = Span(doc, ent.start, ent.end-1, label=ent.label)
        ents.append(ent)
    doc.ents = tuple(ents)
    return doc
```

spaCy 中的实体是一个 Span 对象，具有定义的起始和结束位置，以及一个表示实体类型的额外标签。我们遍历实体，并在必要时调整实体第一个和最后一个词元的位置。最后，我们用修改后的副本替换 doc.ents。

该函数接受一个 spaCy Doc 对象（命名为 doc）作为参数并返回一个 Doc。因此，我们可以将其用作另一个管道组件，并简单地将其添加到现有管道中：

```python
nlp.add_pipe(norm_entities)
```

现在我们可以对示例句子重复此过程并检查结果：

```python
doc = nlp(text)
print(*[(t.text for t in e], e.label_) for e in doc.ents], sep='\n')
```

输出：

(['Baker', 'International'], 'ORG')
(['New', 'York', 'Stock', 'Exchange'], 'ORG')

## 合并实体词元

在许多情况下，将复合名称（如上例中的名称）视为单个词元是有意义的，因为它简化了句子结构。spaCy 提供了一个内置的管道函数 merge_entities 来实现此目的。我们将其添加到 NLP 管道中，每个命名实体将恰好获得一个词元：

```python
from spacy.pipeline import merge_entities
nlp.add_pipe(merge_entities)

doc = nlp(text)
print(*[(t.text, t.ent_type_) for t in doc if t.ent_type_ != ''])
```

输出：

('Baker International', 'ORG') ('New York Stock Exchange', 'ORG')

尽管合并实体简化了本章后面的蓝图，但这可能并不总是个好主意。例如，考虑像 London Stock Exchange 这样的复合实体名称。合并为单个词元后，该实体与伦敦市之间的隐含关系将会丢失。

## 共指消解

信息提取的最大障碍之一是实体指称以许多不同的拼写形式（也称为*表面形式*）出现。请看以下句子：

> Hughes Tool Co Chairman W.A. Kistler said its merger with Baker International Corp. was still under consideration. We hope to come to a mutual agreement, Kistler said. Baker will force Hughes to complete the merger. A review by the U.S. Department of Justice was completed today. The Justice Department will block the merger after consultation with the SEC.

如我们所见，实体通常以全名引入，而后续指称则使用缩写版本。这是必须解决的一种共指类型，以便理解发生了什么。图 12-3 显示了未统一名称（左）和统一名称（右）的共现图。这种共现图（我们将在下一节中构建）是出现在同一篇文章中的实体对的可视化。

*共指消解*是确定单个文本中实体的不同指称的任务，例如缩写名称、别名或代词。此步骤的结果是一组共指指称，称为*指称簇*，例如 {Hughes Tool Co, Hughes, its}。本节的目标是识别相关指称并在文档内链接它们。

为此，我们开发了几个用于共指消解和名称统一的蓝图（见图 12-4）。我们将仅限于组织和个人，因为这些是我们感兴趣的实体类型。首先，我们将通过字典查找来解析像 *SEC* 这样的别名。然后，我们将文档内的名称与首次指称进行匹配。例如，我们将创建从“Kistler”到“W.A. Kistler”的链接。之后，将解析间接引用（*回指*），如第一句中的代词 *its*。最后，我们将再次规范化已解析实体的名称。所有这些步骤都将作为额外的管道函数实现。

*图 12-4. 命名实体识别和共指消解的管道。*

*实体链接*更进一步。这里，实体的指称在语义层面进行消歧，并链接到现有知识库中的唯一条目。由于实体链接本身是一项具有挑战性的任务，我们不会为此提供蓝图，而只是在本节末尾讨论它。

## 蓝图：使用 spaCy 的词元扩展

我们需要一种技术方法来创建从实体的不同指称到主要指称（*指称对象*）的链接。共指消解后，示例文章中“Kistler”的词元应指向“(W.A. Kistler, PERSON)”。spaCy 的扩展机制允许我们定义自定义属性，这是将此类信息与词元一起存储的完美方式。因此，我们创建两个词元扩展 `ref_n`（指称对象的名称）和 `ref_t`（指称对象的类型）。spaCy 将为每个词元使用指定的默认值初始化这些属性：

```python
from spacy.tokens import Token
Token.set_extension('ref_n', default='')
Token.set_extension('ref_t', default='')
```

接下来显示的函数 `init_coref` 确保每个类型为 ORG、GOV 和 PERSON 的实体指称都获得一个指向自身的初始引用。此初始化是后续函数所必需的：

```python
def init_coref(doc):
    for e in doc.ents:
        if e.label_ in ['ORG', 'GOV', 'PERSON']:
            e[0]._.ref_n, e[0]._.ref_t = e.text, e.label_
    return doc
```

自定义属性通过词元的下划线属性访问。请注意，在 merge_entities 之后，每个实体指称 e 由单个词元 e[0] 组成，我们在其上设置属性。我们也可以在实体跨度而不是词元上定义属性，但我们希望稍后对代词解析使用相同的机制。

## 蓝图：执行别名解析

我们的首要目标是知名的领域别名，如“U.S. Department of Transportation”的 *Transportation Department*，以及像 SEC 或 TWA 这样的首字母缩写词。解析此类别名的一个简单解决方案是使用查找字典。我们为路透社语料库的所有首字母缩写词和一些常见别名准备了这样一个字典，并将其作为本章蓝图模块的一部分提供。⁶ 以下是一些示例查找：

```python
from blueprints.knowledge import alias_lookup

for token in ['Transportation Department', 'DOT', 'SEC', 'TWA']:
    print(token, ':', alias_lookup[token])
```

输出：

Transportation Department : ('U.S. Department of Transportation', 'GOV')
DOT : ('U.S. Department of Transportation', 'GOV')
SEC : ('Securities and Exchange Commission', 'GOV')
TWA : ('Trans World Airlines Inc', 'ORG')

每个词元别名都映射到一个由实体名称和类型组成的元组。接下来显示的函数 alias_resolver 检查实体的文本是否在字典中找到。如果是，则其 ref 属性将更新为查找的值：

```python
def alias_resolver(doc):
    """查找别名并将结果存储在 ref_t, ref_n 中"""
    for ent in doc.ents:
        token = ent[0].text
        if token in alias_lookup:
            a_name, a_type = alias_lookup[token]
            ent[0]._.ref_n, ent[0]._.ref_t = a_name, a_type
    return propagate_ent_type(doc)
```

一旦我们解析了别名，我们还可以在命名实体被错误识别时更正其类型。这是由函数 propagate_ent_type 完成的。它

⁶ 您可以在 GitHub 上本章的笔记本中找到用于首字母缩写词检测的额外蓝图。

更新所有已解析的别名，并将在下一个蓝图中用于基于名称的共指消解：

```python
def propagate_ent_type(doc):
    """propagate entity type stored in ref_t"""
    ents = []
    for e in doc.ents:
        if e[0]._.ref_n != '': # if e is a coreference
            e = Span(doc, e.start, e.end, label=e[0]._.ref_t)
        ents.append(e)
    doc.ents = tuple(ents)
    return doc
```

同样，我们将别名解析器添加到我们的处理流程中：

```python
nlp.add_pipe(alias_resolver)
```

现在我们可以检查结果了。为此，我们提供的蓝图包包含一个实用函数 `display_ner`，它为文档对象中的令牌创建一个包含本章相关属性的 DataFrame：

```python
from blueprints.knowledge import display_ner
text = """The deal of Trans World Airlines is under investigation by the
U.S. Department of Transportation.
The Transportation Department will block the deal of TWA."""
doc = nlp(text)
display_ner(doc).query("ref_n != ''")[['text', 'ent_type', 'ref_n', 'ref_t']]
```

输出：

| text | ent_type | ref_n | ref_t |
|---|---|---|---|
| Trans World Airlines | ORG | Trans World Airlines Inc | ORG |
| U.S. Department of Transportation | GOV | U.S. Department of Transportation | GOV |
| Transportation Department | GOV | U.S. Department of Transportation | GOV |
| TWA | ORG | Trans World Airlines Inc | ORG |

![](img/2a74631bb6f3184c0f288fb668d3a3ca_357_0.png)

## 蓝图：解析名称变体

别名解析仅在别名预先已知的情况下有效。但由于文章包含几乎所有名称的变体，为所有变体构建字典是不可行的。再次查看我们引言示例第一句中识别出的命名实体：

Hughes Tool Co ORG Chairman W.A. Kistler PERSON said its merger with Baker International Corp. ORG was still under consideration. We hope to come to a mutual agreement, Kistler ORG said. Baker PERSON will force Hughes ORG to complete the merger.

在这里，你可以找到共指关系：“Kistler”指代 W.A. Kistler (PERSON)，“Baker”指代 Baker International Corp (ORG)，“Hughes”指代 Hughes Tool Co (ORG)。如你所见，缩写的公司名称经常被误认为是人名，尤其是在它们以拟人化形式使用时，如示例所示。在这个蓝图中，我们将解析这些共指关系，并为每个提及分配正确的实体类型。

为此，我们将利用新闻文章中的一个常见模式。一个实体通常首先以其全名引入，而后续提及则使用缩写版本。因此，我们将通过将名称与实体的首次提及进行匹配来解析次要引用。当然，这是一个启发式规则，可能会产生错误匹配。例如，*Hughes* 在同一篇文章中也可能指代公司和传奇企业家霍华德·休斯（他确实创立了休斯工具公司）。但这种情况在我们的数据集中很少见，我们决定接受这种不确定性，以换取我们的启发式方法在大多数情况下正确工作的优势。

我们定义了一个简单的名称匹配规则：如果次要提及的所有单词都按相同顺序出现在主要提及中，则次要提及与主要提及匹配。为了检查这一点，接下来显示的函数 `name_match` 将次要提及 m2 转换为正则表达式，并在主要提及 m1 中搜索匹配项：

```python
def name_match(m1, m2):
    m2 = re.sub(r'[()\.]', '', m2) # ignore parentheses and dots
    m2 = r'\b' + m2 + r'\b' # \b marks word boundary
    m2 = re.sub(r'\s+', r'\b.*\b', m2)
    return re.search(m2, m1, flags=re.I) is not None
```

例如，Hughes Co. 的次要提及将被转换为 '\bHughes\b.*\bCo\b'，它与 Hughes Tool Co 匹配。`\b` 确保只匹配整个单词，而不是像 *Hugh* 这样的子词。

基于此匹配逻辑，接下来显示的函数 `name_resolver` 实现了针对组织和人员的基于名称的共指消解：

```python
def name_resolver(doc):
    """create name-based reference to e1 as primary mention of e2"""
    ents = [e for e in doc.ents if e.label_ in ['ORG', 'PERSON']]
    for i, e1 in enumerate(ents):
        for e2 in ents[i+1:]:
            if name_match(e1[0]._.ref_n, e2[0].text):
                e2[0]._.ref_n = e1[0]._.ref_n
                e2[0]._.ref_t = e1[0]._.ref_t
    return propagate_ent_type(doc)
```

首先，我们创建一个包含所有组织和人员实体的列表。然后，所有实体对 e1 和 e2 相互比较。逻辑确保实体 e1 在文档中始终出现在 e2 之前。如果 e2 与 e1 匹配，则将其指代设置为与 e1 相同。因此，第一个匹配的实体会自动传播到其后续的共指关系中。

我们将此函数添加到 nlp 处理流程中并检查结果：

```python
nlp.add_pipe(name_resolver)

doc = nlp(text)
displacy.render(doc, style='ent')
```

输出：

Hughes Tool Co ORG Chairman W.A. Kistler PERSON said its merger with Baker International Corp. ORG was still under consideration. We hope to come to a mutual agreement, Kistler PERSON said. Baker ORG will force Hughes ORG to complete the merger.

现在我们示例中的每个命名实体都有了正确的类型。我们还可以检查实体是否映射到它们的首次提及：

```python
display_ner(doc).query("ref_n != ''")[['text', 'ent_type', 'ref_n', 'ref_t']]
```

输出：

| text | ent_type | ref_n | ref_t |
|---|---|---|---|
| Hughes Tool Co | ORG | Hughes Tool Co | ORG |
| W.A. Kistler | PERSON | W.A. Kistler | PERSON |
| Baker International Corp. | ORG | Baker International Corp. | ORG |
| Kistler | PERSON | W.A. Kistler | PERSON |
| Baker | ORG | Baker International Corp. | ORG |
| Hughes | ORG | Hughes Tool Co | ORG |

## 蓝图：使用 NeuralCoref 执行回指消解

在语言学中，*回指* 是指其解释依赖于前文的词语。考虑我们示例句子的这个变体：

```python
text = """Hughes Tool Co said its merger with Baker
was still under consideration. Hughes had a board meeting today.
> W.A. Kistler mentioned that the company hopes for a mutual agreement.
He is reasonably confident."""
```

这里的 *its*、*the company* 和 *he* 都是回指。来自 Hugging Face 的 NeuralCoref 是一个用于解析此类共指关系的库。该算法使用基于词嵌入（见第10章）的特征向量，结合两个神经网络来识别共指簇及其主要提及。⁷

NeuralCoref 作为 spaCy 的管道扩展实现，因此它完美地融入了我们的流程。我们创建一个贪婪度值为 0.45 的神经共指解析器，并将其添加到我们的管道中。贪婪度控制模型的敏感度，经过一些实验，我们决定选择一个比默认值 0.5 稍微严格一些（更好的准确率，更低的召回率）的值：

```python
from neuralcoref import NeuralCoref
neural_coref = NeuralCoref(nlp.vocab, greedyness=0.45)
nlp.add_pipe(neural_coref, name='neural_coref')
```

NeuralCoref 也使用 spaCy 的扩展机制向 Doc、Span 和 Token 对象添加自定义属性。当处理文本时，我们可以通过 `doc._.coref_clusters` 属性访问检测到的共指簇。在我们的示例中，已识别出三个这样的簇：

```python
doc = nlp(text)
print(*doc._.coref_clusters, sep='\n')
```

输出：

```
Hughes Tool Co: [Hughes Tool Co, its]
Hughes: [Hughes, the company]
W.A. Kistler: [W.A. Kistler, He]
```

NeuralCoref 作用于 Span 对象（令牌序列），因为共指关系通常不限于命名实体。因此，蓝图函数 `anaphor_coref` 为每个令牌检索第一个共指簇，并搜索其 `ref_n` 属性中具有值的第一个命名实体。在我们的例子中，这将仅限于组织和人员。一旦找到，它就将回指令牌的 `ref_n` 和 `ref_t` 中的值设置为与主要引用相同的值：

```python
def anaphor_coref(doc):
    """anaphora resolution"""
    for token in doc:
        # if token is coref and not already dereferenced
        if token._.in_coref and token._.ref_n == '':
            ref_span = token._.coref_clusters[0].main # get referred span
            if len(ref_span) <= 3: # consider only short spans
                for ref in ref_span: # find first dereferenced entity
```

7 更多信息请参见 Wolf (2017), "State-Of-The-Art Neural Coreference Resolution For Chatbots"。

如果 `ref_.ref_n != ''`：
    `token._.ref_n = ref_.ref_n`
    `token._.ref_t = ref_.ref_t`
    `break`

`return doc`
```

同样，我们将这个解析器添加到我们的管道中并检查结果：

```
nlp.add_pipe(anaphor_coref)
doc = nlp(text)
display_ner(doc).query("ref_n != ''") \n    [['text', 'ent_type', 'main_coref', 'ref_n', 'ref_t']]
```

输出：

| | text | ent_type | main_coref | ref_n | ref_t |
|---|---|---|---|---|---|
| 0 | Hughes Tool Co | ORG | Hughes Tool Co | Hughes Tool Co | ORG |
| 2 | its | | Hughes Tool Co | Hughes Tool Co | ORG |
| 5 | Baker | PERSON | None | Baker | PERSON |
| 11 | Hughes | ORG | Hughes | Hughes Tool Co | ORG |
| 18 | W.A. Kistler | PERSON | W.A. Kistler | W.A. Kistler | PERSON |
| 21 | the | | Hughes | Hughes Tool Co | ORG |
| 22 | company | | Hughes | Hughes Tool Co | ORG |
| 29 | He | | W.A. Kistler | W.A. Kistler | PERSON |

现在我们的管道包含了图12-4所示的所有步骤。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_361_0.png)

注意运行时间过长！NeuralCoref 会将总处理时间增加5到10倍。因此，你应该只在必要时使用指代消解。

## 名称规范化

尽管我们的名称解析统一了文章内的公司提及，但公司名称在不同文章之间仍然不一致。我们在一篇文章中找到 *Hughes Tool Co.*，在另一篇中找到 *Hughes Tool*。实体链接器可用于将不同的实体提及链接到唯一的规范表示，但在没有实体链接器的情况下，我们将使用（已解析的）命名实体作为其唯一标识符。由于之前的共指消解步骤，解析后的名称始终是文章中第一个，因此通常也是最完整的提及。所以，错误的可能性并不大。

尽管如此，我们仍需通过从公司名称中删除 *Co.* 或 *Inc.* 等法律后缀来统一公司提及。以下函数使用正则表达式来实现这一点：

```
def strip_legal_suffix(text):
    return re.sub(r'(\s+and)?(\s+|\b(Co|Corp|Inc|Plc|Ltd)\b.?) *$', '', text)

print(strip_legal_suffix('Hughes Tool Co'))
```

输出：

Hughes Tool

最后一个管道函数 `norm_names` 将此最终规范化应用于存储在 `ref_n` 属性中的每个已共指消解的组织名称。请注意，Hughes (PERSON) 和 Hughes (ORG) 在此方法下仍将保持为独立的实体。

```
def norm_names(doc):
    for t in doc:
        if t._.ref_n != '' and t._.ref_t in ['ORG']:
            t._.ref_n = strip_legal_suffix(t._.ref_n)
            if t._.ref_n == '':
                t._.ref_t = ''
    return doc

nlp.add_pipe(norm_names)
```

有时命名实体识别器会错误地将 *Co.* 或 *Inc.* 等法律后缀本身分类为命名实体。如果这样的实体名称被剥离为空字符串，我们只需在后续处理中忽略它。

## 实体链接

在前面的章节中，我们开发了一个操作管道，目的是统一命名实体的不同提及。但所有这些都是基于字符串的，除了语法表示外，字符串 *U.S. Department of Justice* 与所代表的真实世界实体之间没有联系。相比之下，实体链接器的任务是全局解析命名实体，并将它们链接到唯一标识的真实世界实体。实体链接实现了从“字符串到事物”的跨越。⁸

从技术上讲，这意味着每个提及都被映射到一个 URI。URI 又指向现有知识库中的实体。这可以是公共本体，如 Wikidata 或 DBpedia，也可以是你公司内部的私有知识库。URI 可以是 URL（例如网页），但并非必须。例如，美国司法部拥有 Wikidata URI [http://www.wikidata.org/entity/Q1553390](http://www.wikidata.org/entity/Q1553390)，这也是一个可以找到有关此实体信息的网页。如果你构建自己的知识库，则无需为每个 URI 都设置一个网页；它们只需是唯一的。顺便说一句，DBpedia 和 Wikidata 使用不同的 URI，但你会在 DBpedia 上找到 Wikidata URI 作为交叉引用。当然，两者都包含指向维基百科网页的链接。

如果实体以全限定名提及，例如 *U.S. Department of Justice*，则实体链接很简单。但 *Department of Justice* 这个术语在没有 *U.S.* 的情况下已经相当模糊，因为许多国家都有“司法部”。其实际含义取决于上下文，而实体链接器的任务是将这种模糊的提及根据上下文映射到正确的 URI。这是一个相当大的挑战，仍然是一个持续研究的领域。在商业项目中，实体链接的一个常见解决方案是使用公共服务（参见“实体链接服务”）。

> ### 实体链接服务

有几种用于命名实体解析和链接的网络服务。例如，[DBpedia Spotlight](https://www.dbpedia-spotlight.org/) 是一个链接到 DBpedia 资源的开放服务。你可以使用公共网络服务，也可以在自己的环境中部署一份副本。此类服务的商业替代方案是 [TextRazor](https://www.textrazor.com/)，它甚至提供了一个不错的 Python 库，可以轻松集成到你自己的项目中。

或者，你可以创建自己的实体链接器。一个简单的解决方案是基于名称的查找字典。但这不考虑上下文，也无法解析不同实体的模糊名称。为此，你需要更复杂的方法。最先进的解决方案使用嵌入和神经网络模型进行实体链接。spaCy 也提供了这样的[实体链接功能](https://spacy.io/usage/linguistic-features#entity-linking)。要使用 spaCy 的实体链接器，你首先需要为真实世界实体创建嵌入（参见[第10章](https://example.com/chapter10)），这些嵌入基于你指定的描述来捕获它们的语义。然后你可以训练一个模型来学习提及到正确 URI 的上下文敏感映射。然而，实体链接器的设置和训练超出了本章的范围。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_363_0.png)

## 蓝图：创建共现图

在前面的章节中，我们花费了大量精力来规范化命名实体，并至少解决了文档内的共指。现在我们终于准备好分析实体对之间的第一个关系：它们在文章中的共同提及。为此，我们将创建一个共现图，这是知识图谱最简单的形式。共现图中的节点是实体，例如组织。如果两个实体在相同的上下文中被提及，例如在同一篇文章、段落或句子中，它们就共享一条（无向）边。

图12-5显示了路透社语料库文章中共同提及的公司的部分共现图。边的宽度可视化了共现频率。*模块度*，一种用于识别网络中紧密相关群体或社区的结构度量，被用来为节点和边着色。⁹

![](img/2a74631bb6f3184c0f288fb668d3a3ca_364_0.png)

当然，我们不知道这里关系的类型。事实上，两个实体的共同提及仅仅表明*可能存在某种*关系。除非我们真正分析句子，否则我们无法确定，我们将在下一节中这样做。但即使是简单的共现探索也已经可以揭示信息。例如，图12-5中的中心节点是“证券交易委员会”，因为它在许多文章中与各种其他实体一起被提及。显然，这个实体在并购中扮演着重要角色。不同的集群让我们对参与某些交易的公司群体（或社区）有了印象。

要绘制共现图，我们必须从文档中提取实体对。对于涵盖多个主题领域的较长文章，最好搜索共-

## 从文档中提取共现关系

函数 `extract_coocs` 从给定的 Doc 对象中返回指定类型实体对的列表：

```python
from itertools import combinations

def extract_coocs(doc, include_types):
    ents = set([(e[0].__ref_n, e[0].__ref_t)
                for e in doc.ents if e[0].__ref_t in include_types])
    yield from combinations(sorted(ents), 2)
```

我们首先创建一个包含共指消解后实体名称和类型的集合。有了这个集合，我们使用 Python 标准库 `itertools` 中的 `combinations` 函数来创建所有实体对。每个对都按字典序排序（`sorted(ents)`），以防止出现像“(Baker, Hughes)”和“(Hughes, Baker)”这样的重复条目。

为了高效处理整个数据集，我们再次使用 spaCy 的流式处理，调用 `nlp.pipe`（在第 4 章介绍过）。由于我们不需要指代消解来查找文档内的共现关系，因此在此禁用了相应的组件：

```python
batch_size = 100

coocs = []
for i in range(0, len(df), batch_size):
    docs = nlp.pipe(df['text'][i:i+batch_size],
                    disable=['neural_coref', 'anaphor_coref'])
    for j, doc in enumerate(docs):
        coocs.extend([(df.index[i+j], *c)
                      for c in extract_coocs(doc, ['ORG', 'GOV'])])
```

让我们看看第一篇文章中识别出的共现关系：

```python
print(*coocs[:3], sep='\n')
```

输出：

```
(10, ('Computer Terminal Systems', 'ORG'), ('Sedio N.V.', 'ORG'))
(10, ('Computer Terminal Systems', 'ORG'), ('Woodco', 'ORG'))
(10, ('Sedio N.V.', 'ORG'), ('Woodco', 'ORG'))
```

在信息提取中，始终建议保留某种可追溯性，以便在出现问题时能够识别信息的来源。因此，我们在每个共现元组中保留了文章的索引（在我们的例子中是路透社语料库的文件 ID）（此处为 ID 10）。基于此列表，我们生成一个 DataFrame，其中每个实体组合恰好有一条记录，包含其频率以及发现此共现的文章 ID（限制为五个）。

```python
coocs = [([id], *e1, *e2) for (id, e1, e2) in coocs]
cooc_df = pd.DataFrame.from_records(coocs,
    columns=('article_id', 'ent1', 'type1', 'ent2', 'type2'))
cooc_df = cooc_df.groupby(['ent1', 'type1', 'ent2', 'type2'])['article_id'] \
    .agg(['count', 'sum']) \
    .rename(columns={'count': 'freq', 'sum': 'articles'}) \
    .reset_index().sort_values('freq', ascending=False)
cooc_df['articles'] = cooc_df['articles'].map(
    lambda lst: ','.join([str(a) for a in lst[:5]]))
```

以下是在语料库中找到的三个最频繁的实体对：

```python
cooc_df.head(3)
```

输出：

| ent1 | type1 | ent2 | type2 | freq | articles |
|---|---|---|---|---|---|
| Trans World Airlines | ORG | USAir Group | ORG | 22 | 1735,1771,1836,1862,1996 |
| Cyclops | ORG | Dixons Group | ORG | 21 | 4303,4933,6093,6402,7110 |
| U.S. Department of Transportation | GOV | USAir Group | ORG | 20 | 1735,1996,2128,2546,2799 |

## 使用 Gephi 可视化图

实际上，这个 DataFrame 已经代表了我们图的边列表。为了可视化，我们更喜欢 Gephi，这是一个用于图分析的开源工具。由于它是交互式的，比 Python 的图库 NetworkX 好用得多。要使用 Gephi，我们需要将图的节点和边列表保存为 Graph Exchange XML 格式。幸运的是，NetworkX 提供了一个以这种格式导出图的函数。因此，我们可以简单地将 DataFrame 转换为 NetworkX 图，并将其保存为 .gexf 文件。我们丢弃了罕见的实体对以保持图的紧凑，并重命名了频率列，因为 Gephi 会自动使用 weight 属性来调整边的宽度：

```python
import networkx as nx

graph = nx.from_pandas_edgelist(
    cooc_df[['ent1', 'ent2', 'articles', 'freq']] \
    .query('freq > 3').rename(columns={'freq': 'weight'}),
    source='ent1', target='ent2', edge_attr=True)

nx.readwrite.write_gexf(graph, 'cooc.gexf', encoding='utf-8',
    prettyprint=True, version='1.2draft')
```

将文件导入 Gephi 后，我们只选择了最大的连通分量（连通子图），并为了清晰起见手动移除了一些连接较少的节点。结果如图 12-5 所示。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_367_0.png)

有时最有趣的关系是那些不频繁的关系。例如，关于即将发生的合并的首次公告，或者过去被提及几次但随后被遗忘的令人惊讶的关系。先前无关的实体突然共现，可能是开始深入分析其关系的信号。

## 关系提取

尽管共现图已经为我们提供了一些关于公司网络的有趣见解，但它并没有告诉我们关系的类型。例如，图 12-5 左下角由 Schlumberger、Fairchild Semiconductor 和 Fujitsu 公司形成的子图。到目前为止，我们对这些公司之间的关系一无所知；信息仍然隐藏在这样的句子中：

> Fujitsu wants to expand. It plans to acquire 80% of Fairchild Corp, an industrial unit of Schlumberger.

在本节中，我们将介绍两种基于模式的关系提取蓝图。第一个也是更简单的蓝图搜索“主语-谓语-宾语”形式的词组短语。第二个使用句子的句法结构，即依存树，以更复杂的规则为代价获得更精确的结果。最后，我们将基于四种关系生成一个知识图谱：*收购*、*出售*、*子公司*和*董事长*。老实说，我们将使用*收购*和*出售*的宽松定义，这些定义更容易识别。它们也会匹配像“Fujitsu *plans to acquire* 80% of Fairchild Corp”甚至“Fujitsu *withdraws the option to acquire* Fairchild Corp”这样的句子。

关系提取是一个复杂的问题，因为自然语言的模糊性以及关系的多种类型和变体。基于模型的关系提取方法是当前的研究热点。也有一些公开的训练数据集，如 FewRel。然而，训练一个模型来识别关系仍然处于研究阶段，超出了本书的范围。

## 蓝图：使用短语匹配提取关系

第一个蓝图的工作方式类似于基于规则的实体识别：它尝试基于词组序列的模式来识别关系。让我们从一个简化的入门示例开始来解释这种方法。

```python
text = """Fujitsu plans to acquire 80% of Fairchild Corp, an industrial unit of Schlumberger."""
```

我们可以通过搜索像这样的模式来找到这个句子中的关系：

```
ORG {optional words, not ORG} acquire {optional words, not ORG} ORG
ORG {optional words, not ORG} unit of {optional words, not ORG} ORG
```

spaCy 的基于规则的匹配器允许我们找到不仅涉及文本词组，还涉及其属性（如词元或词性）的模式。要使用它，我们必须首先定义一个 matcher 对象。然后我们可以向匹配器添加带有词组模式的规则：

```python
from spacy.matcher import Matcher

matcher = Matcher(nlp.vocab)

acq_synonyms = ['acquire', 'buy', 'purchase']
pattern = [{'_': {'ref_t': 'ORG'}}, # subject
           {'_': {'ref_t': {'NOT_IN': ['ORG']}}, 'OP': '*'},
           {'POS': 'VERB', 'LEMMA': {'IN': acq_synonyms}},
           {'_': {'ref_t': {'NOT_IN': ['ORG']}}, 'OP': '*'},
           {'_': {'ref_t': 'ORG'}}] # object
matcher.add('acquires', None, pattern)

subs_synonyms = ['subsidiary', 'unit']
pattern = [{'_': {'ref_t': 'ORG'}}, # subject
           {'_': {'ref_t': {'NOT_IN': ['ORG']}}},
           'POS': {'NOT_IN': ['VERB']}, 'OP': '*',
           {'LOWER': {'IN': subs_synonyms}}, {'TEXT': 'of'},
           {'_': {'ref_t': {'NOT_IN': ['ORG']}}},
           'POS': {'NOT_IN': ['VERB']}, 'OP': '*',
           {'_': {'ref_t': 'ORG'}}] # object
matcher.add('subsidiary-of', None, pattern)
```

第一个模式用于收购关系。它返回所有由以下部分组成的跨度：一个组织，后跟任意非组织的词组，一个匹配*收购*几个同义词的动词，再次是任意词组，最后是第二个组织。第二个用于子公司关系的模式工作方式类似。

诚然，这些表达式难以阅读。原因之一是我们使用了自定义属性 `ref_t` 而非标准的 `ENT_TYPE`。这样做是为了匹配未被标记为实体的共指，例如代词。另一个原因是我们包含了一些 `NOT_IN` 子句。这是因为带有星号运算符（`*`）的规则总是存在风险，因为它们会搜索长度不受限制的模式。对词元添加额外条件可以降低误匹配的风险。例如，我们希望匹配“Fairchild, an industrial unit of Schlumberger”中的 `subsidiary-of` 关系，但不希望匹配“Fujitsu mentioned a unit of Schlumberger.”。在开发规则时，你总是需要以复杂性为代价来换取精确性。我们稍后将讨论 `acquires` 关系在这方面的相关问题。

蓝图函数 `extract_rel_match` 现在接收一个处理过的 `Doc` 对象和一个匹配器，并将所有匹配项转换为主语-谓语-宾语三元组：

```python
def extract_rel_match(doc, matcher):
    for sent in doc.sents:
        for match_id, start, end in matcher(sent):
            span = sent[start:end]  # matched span
            pred = nlp.vocab.strings[match_id] # rule name
            subj, obj = span[0], span[-1]
            if pred.startswith('rev-'): # reversed relation
                subj, obj = obj, subj
                pred = pred[4:]
            yield ((subj._.ref_n, subj._.ref_t), pred,
                   (obj._.ref_n, obj._.ref_t))
```

谓语由规则的名称决定；涉及的实体就是匹配跨度的第一个和最后一个词元。我们将搜索限制在句子级别，因为在整个文档中搜索会有很高的风险找到跨越多个句子的误匹配。

通常，规则按“主语-谓语-宾语”的顺序匹配，但实体在文本中经常以相反的顺序出现，例如在“the Schlumberger unit Fairchild Corp.”中。这里，关于 `subsidiary-of` 关系的实体顺序是“宾语-谓语-主语”。`extract_rel_match` 已准备好处理这种情况，如果规则具有像这样的 `rev-` 前缀，它会交换主语和宾语：

```python
pattern = [{'_': {'ref_t': 'ORG'}}, # subject
          {'LOWER': {'IN': subs_synonyms}}, # predicate
          {'_': {'ref_t': 'ORG'}}] # object
matcher.add('rev-subsidiary-of', None, pattern)
```

现在我们能够在这样的句子中检测 `acquires` 和 `subsidiary-of` 的两种变体：

```python
text = """Fujitsu plans to acquire 80% of Fairchild Corp, an industrial unit
of Schlumberger. The Schlumberger unit Fairchild Corp received an offer."""
doc = nlp(text)
print(*extract_rel_match(doc, matcher), sep='\n')
```

输出：

    (('Fujitsu', 'ORG'), 'acquires', ('Fairchild', 'ORG'))
    (('Fairchild', 'ORG'), 'subsidiary-of', ('Schlumberger', 'ORG'))
    (('Fairchild', 'ORG'), 'subsidiary-of', ('Schlumberger', 'ORG'))

尽管这些规则在我们的示例中运行良好，但 `acquires` 的规则并不可靠。动词 `acquire` 可以出现在许多不同的实体组合中。因此，像这样的误匹配概率很高：

```python
text = "Fairchild Corp was acquired by Fujitsu."
print(*extract_rel_match(nlp(text), matcher), sep='\n')
```

输出：

    (('Fairchild', 'ORG'), 'acquires', ('Fujitsu', 'ORG'))

或者这个：

```python
text = "Fujitsu, a competitor of NEC, acquired Fairchild Corp."
print(*extract_rel_match(nlp(text), matcher), sep='\n')
```

输出：

    (('NEC', 'ORG'), 'acquires', ('Fairchild', 'ORG'))

显然，我们的规则不是为被动语态从句（“was acquired by”）设计的，其中主语和宾语的位置会互换。我们也无法处理包含命名实体或否定的插入语，因为它们会产生误匹配。要正确处理这些情况，我们需要了解句子的句法结构。而我们可以从依存句法树中获得这些信息。

但首先，让我们从匹配器中移除不可靠的 `acquires` 规则：

```python
if matcher.has_key("acquires"):
    matcher.remove("acquires")
```

## 蓝图：使用依存句法树提取关系

语言的语法规则为每个句子施加了句法结构。每个词相对于其他词都扮演着特定的角色。例如，一个名词可以是句子中的主语或宾语；这取决于它与动词的关系。在语言学理论中，句子的词是层级相互依存的，NLP 流水线中解析器的任务就是重建这些依赖关系。13 结果是一个*依存句法树*，也可以通过 displacy 进行可视化：

```python
text = "Fujitsu, a competitor of NEC, acquired Fairchild Corp."
doc = nlp(text)
displacy.render(doc, style='dep',
                options={'compact': False, 'distance': 100})
```

依存句法树中的每个节点代表一个词。边被标记为依赖信息。根节点通常是句子的谓语，在本例中是 `acquired`，它有一个主语（`nsubj`）和一个宾语（`obj`）作为直接子节点。这第一层，根节点加子节点，已经代表了句子“Fujitsu acquired Fairchild Corp.”的精髓。

让我们也看看被动语态从句的例子。在这种情况下，助动词（`auxpass`）表示 `acquired` 是以被动形式使用的，而 `Fairchild` 是被动主语（`nsubjpass`）：

依赖标签的值取决于解析器模型训练所用的语料库。它们也依赖于语言，因为不同的语言有不同的语法规则。因此，你绝对需要检查依存解析器使用的是哪个标签集。

13 与依存解析器相反，成分解析器基于嵌套短语创建层级句子结构。

函数 `extract_rel_dep` 实现了一个基于依赖关系来识别基于动词的关系（如 `acquires`）的规则：

```python
def extract_rel_dep(doc, pred_name, pred_synonyms, excl_prepos=[]):
    for token in doc:
        if token.pos_ == 'VERB' and token.lemma_ in pred_synonyms:
            pred = token
            passive = is_passive(pred)
            subj = find_subj(pred, 'ORG', passive)
            if subj is not None:
                obj = find_obj(pred, 'ORG', excl_prepos)
                if obj is not None:
                    if passive: # switch roles
                        obj, subj = subj, obj
                    yield ((subj._.ref_n, subj._.ref_t), pred_name,
                           (obj._.ref_n, obj._.ref_t))
```

主循环遍历文档中的所有词元，并搜索表示我们关系的动词。这个条件与我们之前使用的扁平模式规则相同。但当我们检测到一个可能的谓语时，我们现在会遍历依存句法树以找到正确的主语和宾语。`find_subj` 搜索谓语的左子树，`find_obj` 搜索谓语的右子树。这些函数没有在书中打印出来，但你可以在本章的 GitHub 笔记本中找到它们。它们使用广度优先搜索来找到最近的主语和宾语，因为嵌套从句可能有多个主语和宾语。最后，如果谓语表示被动语态从句，主语和宾语将被交换。

请注意，此函数也适用于 `sells` 关系：

```python
text = """Fujitsu said that Schlumberger Ltd has arranged
to sell its stake in Fairchild Inc."""
doc = nlp(text)
print(*extract_rel_dep(doc, 'sells', ['sell']), sep='\n')
```

输出：

    (('Schlumberger', 'ORG'), 'sells', ('Fairchild', 'ORG'))

在这种情况下，`Fairchild Inc.` 是依存句法树中离 `sell` 最近的宾语，并被正确识别为所研究关系的宾语。但“最近”并不总是足够的。考虑这个例子：

实际上，这里存在一个三方关系：Schlumberger 将 Fairchild 出售给 Fujitsu。我们的*sells*关系旨在表达“一家公司出售[全部或部分]另一家公司”的含义。另一部分则由*acquires*关系涵盖。但我们如何才能检测到正确的对象呢？Fujitsu 和 Fairchild 在此句中都是介词宾语（依存关系 pobj），而 Fujitsu 是最近的那个。介词是关键：Schlumberger 将某物“出售给”（to）Fujitsu，因此这不是我们寻找的关系。提取函数中参数 `excl_prepos` 的目的就是跳过带有指定介词的对象。以下是未使用（A）和使用（B）介词过滤器的输出：

```python
print("A:", *extract_rel_dep(doc, 'sells', ['sell']))
print("B:", *extract_rel_dep(doc, 'sells', ['sell'], ['to', 'from']))
```

输出：

```
A: (('Schlumberger', 'ORG'), 'sells', ('Fujitsu', 'ORG'))
B:
```

让我们看看我们的新关系提取函数在几个示例变体上的表现：

```python
texts = [
    "Fairchild Corp was bought by Fujitsu.", # 1
    "Fujitsu, a competitor of NEC Co, acquired Fairchild Inc.", # 2
    "Fujitsu is expanding." +
    "The company made an offer to acquire 80% of Fairchild Inc.", # 3
    "Fujitsu plans to acquire 80% of Fairchild Corp.", # 4
    "Fujitsu plans not to acquire Fairchild Corp.", # 5
    "The competition forced Fujitsu to acquire Fairchild Corp." # 6
]

acq_synonyms = ['acquire', 'buy', 'purchase']
for i, text in enumerate(texts):
    doc = nlp(text)
    rels = extract_rel_dep(doc, 'acquires', acq_synonyms, ['to', 'from'])
    print(f'{i+1}:', *rels)
```

输出：

```
1: (('Fujitsu', 'ORG'), 'acquires', ('Fairchild', 'ORG'))
2: (('Fujitsu', 'ORG'), 'acquires', ('Fairchild', 'ORG'))
3: (('Fujitsu', 'ORG'), 'acquires', ('Fairchild', 'ORG'))
4: (('Fujitsu', 'ORG'), 'acquires', ('Fairchild', 'ORG'))
5: (('Fujitsu', 'ORG'), 'acquires', ('Fairchild', 'ORG'))
6:
```

如我们所见，前四个句子中的关系已被正确提取。然而，第5句包含否定词，却仍然返回了 `acquires`。这是一个典型的假阳性案例。我们可以扩展规则来正确处理这种情况，但否定词在我们的语料库中很少见，为了更简单的算法，我们接受了这种不确定性。相比之下，第6句是一个可能的假阴性示例。尽管提到了该关系，但由于句子中的主语是*竞争*（competition）而非其中一家公司，因此未被检测到。

实际上，基于依存关系的规则本质上就很复杂，任何使其更精确的方法都会导致更高的复杂性。在不使代码过于复杂的情况下，找到精确度（更少的假阳性）和召回率（更少的假阴性）之间的良好平衡是一个挑战。

尽管存在这些缺陷，基于依存关系的规则仍然能产生良好的结果。然而，这个过程的最后一步依赖于命名实体识别、共指消解和依存句法分析的正确性，而这些步骤的准确率都不是100%。因此，总会存在一些假阳性和假阴性。但这种方法足以生成非常有趣的知识图谱，正如我们将在下一节中所做的那样。

## 创建知识图谱

既然我们知道了如何提取特定关系，我们就可以将所有内容整合起来，从整个路透社语料库中创建一个知识图谱。我们将提取组织、人物以及四种关系：“收购”（acquires）、“出售”（sells）、“子公司”（subsidiary-of）和“高管”（executive-of）。图12-6展示了生成的图谱及一些选定的子图。

为了在依存句法分析和命名实体识别中获得最佳结果，我们使用spaCy的大型模型和我们完整的处理流程。如果可能，我们将使用GPU来加速NLP处理：

```python
if spacy.prefer_gpu():
    print("Working on GPU.")
else:
    print("No GPU found, working on CPU.")
nlp = spacy.load('en_core_web_lg')

pipes = [entity_ruler, norm_entities, merge_entities,
         init_coref, alias_resolver, name_resolver,
         neural_coref, anaphor_coref, norm_names]
for pipe in pipes:
    nlp.add_pipe(pipe)
```

在我们开始信息提取过程之前，我们为“高管”关系创建了两条类似于“子公司”关系的额外规则，并将它们添加到我们的基于规则的匹配器中：

```python
ceo_synonyms = ['chairman', 'president', 'director', 'ceo', 'executive']
pattern = [{'ENT_TYPE': 'PERSON'},
           {'ENT_TYPE': {'NOT_IN': ['ORG', 'PERSON']}, 'OP': '*'},
           {'LOWER': {'IN': ceo_synonyms}}, {'TEXT': 'of'},
           {'ENT_TYPE': {'NOT_IN': ['ORG', 'PERSON']}, 'OP': '*'},
           {'ENT_TYPE': 'ORG'}]
matcher.add('executive-of', None, pattern)

pattern = [{'ENT_TYPE': 'ORG'},
           {'LOWER': {'IN': ceo_synonyms}},
           {'ENT_TYPE': 'PERSON'}]
matcher.add('rev-executive-of', None, pattern)
```

然后我们定义一个函数来提取所有关系。我们的四种关系中有两种由匹配器覆盖，另外两种由基于依存关系的匹配算法覆盖：

```python
def extract_rels(doc):
    yield from extract_rel_match(doc, matcher)
    yield from extract_rel_dep(doc, 'acquires', acq_synonyms, ['to', 'from'])
    yield from extract_rel_dep(doc, 'sells', ['sell'], ['to', 'from'])
```

提取关系、将其转换为NetworkX图以及将图存储为用于Gephi的gexf文件的剩余步骤，基本上遵循第342页的“蓝图：创建共现图”。我们在此跳过这些步骤，但你可以在GitHub仓库中再次找到完整代码。

以下是最终数据框中包含图谱节点和边的几条记录，它们被写入gexf文件：

| subj | subj_type | pred | obj | obj_type | freq | articles |
|---|---|---|---|---|---|---|
| 883 Trans World Airlines | ORG | acquires | USAir Group | ORG | 7 | 2950,2948,3013,3095,1862,1836,7650 |
| 152 Carl Icahn | PERSON | executive-of | Trans World Airlines | ORG | 3 | 1836,2799,3095 |
| 884 Trans World Airlines | ORG | sells | USAir Group | ORG | 1 | 9487 |

图12-6中路透社图谱的可视化再次借助Gephi创建。该图由许多相当小的组件（不连通的子图）组成；因为大多数公司只在一两篇新闻文章中被提及，并且我们只提取了四种关系，所以简单的共现关系未包含在内。我们在图中手动放大了其中三个子图。它们代表了在共现图（图12-5）中已经出现的公司网络，但现在我们知道了关系类型，从而获得了更清晰的图景。

## 不要盲目相信结果

我们经历的每个处理步骤都有出错的可能。因此，图中存储的信息并非完全可靠。事实上，这从文章本身的数据质量就开始了。如果你仔细观察图12-6左上角的示例，你会注意到图中出现了“Fujitsu”和“Futjitsu”两个实体。这确实是原始文本中的拼写错误。

在图12-6右侧放大的子网络中，你可以发现看似矛盾的信息：“Piedmont acquires USAir”和“USAir acquires Piedmont”。事实上，两者都是正确的，因为两家公司都收购了对方的部分股份。但也可能是相关规则或模型之一的错误。为了追踪这类问题，存储一些关于提取关系来源的信息是必不可少的。这就是为什么我们在每条记录中都包含了文章列表。

最后，请注意我们的分析完全没有考虑一个方面：信息的时效性。世界在不断变化，关系也是如此。因此，我们图中的每条边都应该带有时间戳。所以，要创建一个拥有可信信息的知识库，还有很多工作要做，但我们的蓝图提供了一个坚实的起点。

## 结语

在本章中，我们探讨了如何通过从非结构化文本中提取结构化信息来构建知识图谱。我们经历了信息提取的整个流程，从命名实体识别、共指消解到关系提取。

正如你所见，每一步本身都是一个挑战，我们始终需要在基于规则的方法和基于模型的方法之间做出选择。基于规则的方法的优势在于你不需要训练数据。因此，你可以立即开始；你只需要定义规则。但是，如果你试图捕获的实体类型或关系描述起来很复杂，最终要么得到过于简单、返回大量错误匹配的规则，要么得到极其复杂、难以维护的规则。使用规则时，很难在召回率（找到大部分匹配项）和精确率（只找到正确的匹配项）之间找到良好的平衡。而且，你需要相当多的技术、语言和领域专业知识才能编写出好的规则。在实践中，你还需要进行大量的测试和实验，直到你的规则足够稳健以适应你的应用。

相比之下，基于模型的方法有一个巨大的优势，即它们从训练数据中学习这些规则。当然，缺点是需要大量高质量的训练数据。如果这些训练数据特定于你的应用领域，你就必须自己创建它们。在文本领域，手动标注训练数据尤其繁琐且耗时，因为必须有人先阅读和理解文本，然后才能设置标签。事实上，获取好的训练数据是当今机器学习最大的瓶颈。

解决训练数据缺失问题的一个可能方案是弱监督。其思想是通过我们在本章中定义的规则来创建一个大型数据集，甚至通过编程方式生成它们。当然，由于规则并不完美，这个数据集会有噪声。但令人惊讶的是，可以在低质量数据上训练出高质量的模型。用于命名实体识别和关系提取的弱监督学习，就像本节涵盖的许多其他主题一样，是一个当前的研究课题。如果你想了解更多关于信息提取和知识图谱创建的最新进展，可以查阅以下参考资料。它们为进一步阅读提供了良好的起点。

## 延伸阅读

Barrière, Caroline. *Natural Language Understanding in a Semantic Web Context*. Switzerland: Springer Publishing. 2016. https://www.springer.com/de/book/9783319413358.

Gao, Yuqing, Jisheng Liang, Benjamin Han, Mohamed Yakout, and Ahmed Mohamed. *Building a Large-scale, Accurate and Fresh Knowledge Graph*. Tutorial at KDD. 2018. https://kdd2018tutorialt39.azurewebsites.net.

Han, Xu, Hao Zhu, Pengfei Yu, Ziyun Wang, Yuan Yao, Zhiyuan Liu, and Maosong Sun. *FewRel: A Large-Scale Supervised Few-Shot Relation Classification Dataset with State-of-the-Art Evaluation*. Proceedings of EMNLP, 2018. https://arxiv.org/abs/1810.10147.

Jurafsky, Dan, and James H. Martin. *Speech and Language Processing*. 3rd Edition (draft), Chapters 18 and 22. 2019. https://web.stanford.edu/~jurafsky/slp3.

Lison, Pierre, Aliaksandr Hubin, Jeremy Barnes, and Samia Touileb. *Named-Entity Recognition without Labelled Data: A Weak Supervision Approach*. Proceedings of ACL, 2020. https://arxiv.org/abs/2004.14723.

## 第13章

## 在生产环境中使用文本分析

到目前为止，我们已经介绍了几个蓝图，并理解了它们在多个用例中的应用。任何分析或机器学习模型，当它能被他人轻松使用时，才是最有价值的。在本章中，我们将提供一些蓝图，使你能够共享我们早期章节中的文本分类器，并将其部署到云环境中，让任何人都能使用我们构建的内容。

假设你使用了本书第10章中的一个蓝图，利用来自Reddit的数据分析各种汽车型号。如果你的同事有兴趣对摩托车行业进行同样的分析，那么更改数据源并重用代码应该很简单。但在实践中，这可能要困难得多，因为你的同事首先需要设置一个与你使用的环境类似的环境，安装相同版本的Python和所有必需的包。他们可能使用不同的操作系统，安装步骤会有所不同。或者，考虑一下你向其展示分析结果的客户非常满意，三个月后回来要求你覆盖更多行业。现在你必须重复相同的分析，但要确保代码和环境保持不变。这次分析的数据量可能大得多，你的系统资源可能不够，促使你转向使用云计算资源。你将不得不在云提供商上执行安装步骤，这很快就会变得耗时。

## 你将学到什么以及我们将构建什么

通常发生的情况是，你能够产生出色的结果，但这些结果仍然无法使用，因为其他想要使用它们的同事无法重新运行代码并重现结果。在本章中，我们将向你展示一些技术，这些技术可以确保你的分析或算法可以被任何其他人轻松重复，包括你自己在未来的某个阶段。如果我们能让其他人更容易地使用我们分析的输出呢？这消除了一个额外的障碍，提高了我们结果的可访问性。我们将向你展示如何将你的机器学习模型部署为一个简单的REST API，允许任何人在他们自己的工作或应用中使用你模型的预测。最后，我们将向你展示如何利用云基础设施来获得更快的运行时间或服务于多个应用和用户。由于大多数生产服务器和服务运行Linux，本章包含许多可执行命令和说明，这些命令和说明在Linux shell或终端中运行效果最佳。然而，它们在Windows PowerShell中也应该同样有效。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_381_0.png)

## 蓝图：使用Conda创建可复现的Python环境

本书中介绍的蓝图使用Python及其包生态系统来完成多项文本分析任务。与任何编程语言一样，Python有频繁的更新和许多受支持的版本。此外，常用的包如Pandas、NumPy和SciPy也有定期的发布周期，当它们升级到新版本时。虽然维护者试图确保新版本向后兼容，但存在这样的风险：你去年完成的分析可能无法在最新版本的Python上运行。你的蓝图可能使用了在最新版本库中已弃用的方法，这将使你的分析在不知道所用库版本的情况下无法复现。

假设你以Jupyter笔记本或Python模块的形式与同事分享一个蓝图；他们在尝试运行时可能遇到的常见错误之一如下所示：

```python
import spacy
```

输出：

```
---------------------------------------------------------------------------
ModuleNotFoundError                       Traceback (most recent call last)
<ipython-input-1-76a01d9c502b> in <module>
----> 1 import spacy

ModuleNotFoundError: No module named 'spacy'
```

在大多数情况下，ModuleNotFoundError可以通过使用命令 `pip install <module_name>` 手动安装所需的包来轻松解决。但想象一下，必须为每个非标准包都这样做！此命令还会安装最新版本，这可能不是你最初使用的版本。因此，确保可复现性的最佳方法是有一种标准化的方式来共享用于运行分析的Python环境。我们利用conda包管理器以及Miniconda的Python发行版来解决这个问题。

解决创建和共享Python环境的问题有多种方法，conda只是其中之一。**pip**是Python自带的标准包安装器，被广泛用于安装Python包。**venv**可用于创建虚拟环境，每个环境可以拥有自己的Python版本和已安装的包集合。Conda结合了包安装器和环境管理器的功能，因此是我们首选的方案。重要的是要区分conda与Anaconda/Miniconda发行版。这些发行版包含了Python、conda以及处理数据所需的基本包。虽然conda可以直接通过pip安装，但最简单的方法是安装Miniconda，这是一个小型引导版本，包含conda、Python以及它们依赖的一些基本包。

首先，我们必须按照**以下步骤**安装Miniconda发行版。这将创建一个基础安装，仅包含Python、conda和一些基本包（如pip、zlib等）。现在，我们可以为每个项目创建独立的环境，这些环境仅包含所需的包，并与其他环境隔离。这很有用，因为您所做的任何更改（如安装额外的包或升级到不同的Python版本）都不会影响其他项目或应用程序，因为它们使用各自的环境。我们可以通过以下命令来实现：

```
conda create -n env_name [list_of_packages]
```

执行上述命令将创建一个新的Python环境，使用的是首次安装Miniconda时可用的默认版本。让我们创建一个名为`blueprints`的环境，我们明确指定Python版本和要安装的额外包列表，如下所示：

```
$ conda create -n blueprints numpy pandas scikit-learn notebook python=3.8
Collecting package metadata (current_repodata.json): - done
Solving environment: \ done

Package Plan

  environment location: /home/user/miniconda3/envs/blueprints

  added / updated specs:
    - notebook
    - numpy
    - pandas
    - python=3.8
    - scikit-learn
```

以下包将被下载：

| 包名 | 构建版本 |
|---|---|
| blas-1.0 | mkl 6 KB |
| intel-openmp-2020.1 | 217 780 KB |
| joblib-0.16.0 | py_0 210 KB |
| libgfortran-ng-7.3.0 | hdf63c60_0 1006 KB |
| mkl-2020.1 | 217 129.0 MB |
| mkl-service-2.3.0 | py37he904b0f_0 218 KB |
| mkl_fft-1.1.0 | py37h23d657b_0 143 KB |
| mkl_random-1.1.1 | py37h0573a6f_0 322 KB |
| numpy-1.18.5 | py37ha1c710e_0 5 KB |
| numpy-base-1.18.5 | py37hde5b4d6_0 4.1 MB |
| pandas-1.0.5 | py37h0573a6f_0 7.8 MB |
| pytz-2020.1 | py_0 184 KB |
| scikit-learn-0.23.1 | py37h423224d_0 5.0 MB |
| scipy-1.5.0 | py37h0b6359f_0 14.4 MB |
| threadpoolctl-2.1.0 | pyh5ca1d4c_0 17 KB |
| **总计** | **163.1 MB** |

以下**新**包将被**安装**：

```
_libgcc_mutex      pkgs/main/linux-64::_libgcc_mutex-0.1-main
attrs              pkgs/main/noarch::attrs-19.3.0-py_0
backcall           pkgs/main/noarch::backcall-0.2.0-py_0
blas               pkgs/main/linux-64::blas-1.0-mkl
bleach             pkgs/main/noarch::bleach-3.1.5-py_0
ca-certificates    pkgs/main/linux-64::ca-certificates-2020.6.24-0
（输出已截断）
```

命令执行后，您可以通过执行 `conda activate <env_name>` 来激活它，您会注意到命令提示符前会加上环境名称。您可以进一步验证Python版本是否与您指定的一致：

```
$ conda activate blueprints
(blueprints) $ python --version
Python 3.8
```

您可以使用命令 `conda env list` 查看系统上所有环境的列表，如下所示。输出将包括基础环境，即安装Miniconda时创建的默认环境。特定环境旁边的星号表示当前活动的环境，在我们的例子中就是刚刚创建的环境。请确保在处理您的蓝图时继续使用此环境：

```
(blueprints) $ conda env list
### conda environments:
#
base                     /home/user/miniconda3
blueprints           *   /home/user/miniconda3/envs/blueprints
```

conda确保每个环境可以拥有同一包的不同版本，但这可能会以增加存储空间为代价，因为同一版本的包会在多个环境中使用。通过使用硬链接可以在一定程度上缓解这个问题，但对于使用硬编码路径的包可能无效。但是，我们建议在切换项目时创建另一个环境。不过，使用命令 `conda remove --name <env_name> --all` 删除未使用的环境是一个好习惯。

这种方法的优点是，当您想与他人共享代码时，可以指定其运行的环境。您可以使用命令 `conda env export > environment.yml` 将环境导出为YAML文件。在运行此命令之前，请确保您处于所需的环境中（通过运行 `conda activate <environment_name>`）：

```
(blueprints) $ conda env export > environment.yml
(blueprints) $ cat environment.yml
name: blueprints
channels:
  - defaults
dependencies:
  - _libgcc_mutex=0.1=main
  - attrs=19.3.0=py_0
  - backcall=0.2.0=py_0
  - blas=1.0=mkl
  - bleach=3.1.5=py_0
  - ca-certificates=2020.6.24=0
  - certifi=2020.6.20=py37_0
  - decorator=4.4.2=py_0
  - defusedxml=0.6.0=py_0
  - entrypoints=0.3=py37_0
  - importlib-metadata=1.7.0=py37_0
  - importlib_metadata=1.7.0=0
  - intel-openmp=2020.1=217
  - ipykernel=5.3.0=py37h5ca1d4c_0
（输出已截断）
```

如输出所示，`environment.yml` 文件创建了环境中使用的所有包及其依赖项的列表。任何人都可以使用此文件通过运行命令 `conda env create -f environment.yml` 来重新创建相同的环境。然而，这种方法可能存在跨平台限制，因为YAML文件中列出的依赖项是特定于平台的。因此，如果您在Windows系统上工作并导出了YAML文件，它可能无法在macOS系统上正常工作。

这是因为Python包所需的一些依赖项是平台相关的。例如，Intel MKL优化特定于某种架构，可以替换为OpenBLAS库。为了提供通用的环境文件，我们可以使用命令 `conda env export --from-history > environment.yml`，该命令仅生成您明确请求的包的列表。您可以看到运行此命令的以下输出，它仅列出了我们在创建环境时安装的包。将其与之前的环境文件进行对比，后者还列出了像 `attrs` 和 `backcall` 这样的包，它们是conda环境的一部分，但并非我们所请求。当使用这样的YAML文件在新平台上创建环境时，conda将自动识别并安装默认包及其特定于平台的依赖项。此外，我们将安装明确指定的包及其依赖项：

```
(blueprints) $ conda env export --from-history > environment.yml
(blueprints) $ cat environment.yml
name: blueprints
channels:
  - defaults
dependencies:
  - scikit-learn
  - pandas
  - notebook
  - python=3.8
  - numpy
prefix: /home/user/miniconda3/envs/blueprints
```

使用 `--from-history` 选项的缺点是，创建的环境并非原始环境的精确副本，因为基础包和依赖项是特定于平台的，因此会有所不同。如果此环境要使用的平台相同，那么我们不建议使用此选项。

## 蓝图：使用容器创建可重现的环境

虽然像conda这样的包管理器有助于安装多个包和管理依赖项，但仍有一些平台相关的二进制文件可能会阻碍可重现性。为了简化问题，我们使用了一层称为*容器*的抽象。这个名字源于航运业，标准尺寸的集装箱用于通过船舶、卡车和铁路运输各种货物。无论物品类型或运输方式如何，集装箱确保任何遵守该标准的人都可以运输这些物品。类似地，我们使用Docker容器来标准化我们工作的环境，并保证无论在哪里运行或由谁运行，每次都能重新创建相同的环境。Docker是实现这一目标的最流行工具之一功能，我们将在本蓝图中使用它。图13-1展示了Docker工作原理的高级概览。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_386_0.png)

图13-1. Docker工作流程。

我们需要从下载链接开始安装Docker。安装完成后，请从命令行运行 `sudo docker run hello-world` 来测试一切是否设置正确，你应该会看到如图所示的输出。请注意，Docker守护进程绑定到一个由root用户拥有的Unix套接字，因此需要使用 `sudo` 运行所有命令。如果你无法提供root权限，还有一个实验性版本的Docker你也可以尝试：

```
$ sudo docker run hello-world

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
1. The Docker client contacted the Docker daemon.
2. The Docker daemon pulled the "hello-world" image from the Docker Hub. (amd64)
3. The Docker daemon created a new container from that image which runs the executable that produces the output you are currently reading.
4. The Docker daemon streamed that output to the Docker client, which sent it to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
$ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
https://hub.docker.com/

For more examples and ideas, visit:
https://docs.docker.com/get-started/
```

我们可以将构建Docker容器类比为购买汽车。我们首先从预配置的选项中选择一种。这些配置已经选择了一些组件，例如发动机类型（排量、燃料类型）、安全功能、设备等级等。我们可以自定义其中许多组件，例如，升级到更省油的发动机或添加额外的组件，如导航系统或加热座椅。最后，我们决定首选的配置并订购汽车。类似地，我们在 *Dockerfile* 中指定我们想要创建的环境的配置。这些配置以一组指令的形式描述，按顺序执行，最终创建一个 *Docker镜像*。Docker镜像就像基于我们的Dockerfile可以创建的首选汽车配置。所有Docker镜像都是可扩展的，因此我们不必定义所有步骤，而是可以扩展现有的Docker镜像，并通过添加我们想要的特定步骤来对其进行自定义。运行Docker镜像的最后一步会创建一个 *Docker容器*，这就像将您首选配置的汽车交付给您。在这种情况下，它是一个完整的环境，包括操作系统以及Dockerfile中指定的额外实用程序和包。它在硬件上运行，并使用主机系统提供的接口，但与之完全隔离。实际上，它是一个按照您设计的方式运行的最小化服务器版本。从同一镜像实例化的每个Docker容器，无论运行在哪个主机系统上，都将是相同的。这很强大，因为它允许您封装您的分析和环境，并在您的笔记本电脑、云端或组织的服务器上运行，并期望获得相同的行为。

我们将创建一个与我们分析中使用的Python环境相同的Docker镜像，以便任何其他人可以通过拉取该镜像并将其实例化为容器来重现我们的分析。虽然我们可以从头开始指定我们的Docker镜像，但最好从一个现有镜像开始，并自定义其某些部分以创建我们自己的版本。这样的镜像被称为 *父镜像*。寻找父镜像的一个好地方是 [Docker Hub registry](https://hub.docker.com/)，这是一个包含预构建Docker镜像的公共仓库。您会找到官方支持的镜像，如 [Jupyter Data Science notebook](https://hub.docker.com/r/jupyter/datascience-notebook/)，以及 [用户创建的镜像](https://hub.docker.com/u/)，例如我们为 [第9章](https://github.com/datasciencedojo/datasets) 创建的镜像，可以在这里访问。Docker仓库中的每个镜像也可以直接用于运行容器。您可以使用 `sudo docker search` 命令搜索镜像，并添加参数来格式化结果，如下所示，我们搜索可用的Miniconda镜像：

```
$ sudo docker search miniconda
NAME                                    STARS
continuumio/miniconda3                  218
continuumio/miniconda                   77
conda/miniconda3                        35
conda/miniconda3-centos7                7
yamitzky/miniconda-neologd              3
conda/miniconda2                        2
atavares/miniconda-rocker-geospatial    2
```

我们看到有一个Miniconda3的镜像，这将是我们自己Dockerfile的一个良好起点。请注意，所有Dockerfile都必须以 `FROM` 关键字开头，指定它们派生自哪个镜像。如果您是从头开始指定Dockerfile，那么您将使用 `FROM scratch` 关键字。[Miniconda镜像和Dockerfile的详细信息](https://hub.docker.com/r/continuumio/miniconda3) 显示了此镜像如何从Debian父镜像派生，并仅添加了安装和设置conda包管理器的额外步骤。使用父Docker镜像时，检查其是否来自可信来源非常重要。Docker Hub提供了额外的标准，如“官方镜像”，这有助于识别官方来源。

让我们逐步了解Dockerfile中定义的步骤。我们从Miniconda3镜像开始，然后添加一个步骤来创建我们的自定义环境。我们使用 `ARG` 指令指定conda环境名称（blueprints）的参数。然后我们使用 `ADD` 将 `environment.yml` 文件从构建上下文复制到镜像中。最后，我们通过将 `conda create` 命令作为参数提供给 `RUN` 来创建conda环境：

```
FROM continuumio/miniconda3

### Add environment.yml to the build context and create the environment
ARG conda_env=blueprints
ADD environment.yml /tmp/environment.yml
RUN conda env create -f /tmp/environment.yml
```

在接下来的步骤中，我们希望确保环境在容器中被激活。因此，我们将其添加到 `.bashrc` 脚本的末尾，该脚本将在容器启动时始终运行。我们还使用 `ENV` 指令更新 `PATH` 环境变量，以确保conda环境是容器内各处使用的Python版本：

```
### Activating the environment and starting the jupyter notebook
RUN echo "source activate ${conda_env}" > ~/.bashrc
ENV PATH /opt/conda/envs/${conda_env}/bin:$PATH
```

在最后一步，我们希望自动启动一个Jupyter notebook，该notebook将允许此Docker容器的用户以交互方式运行分析。我们使用 `ENTRYPOINT` 指令，该指令用于配置一个将作为可执行文件运行的容器。Dockerfile中只能有一个这样的指令（如果有多个，则只有最后一个有效），并且它将是容器启动时运行的最后一个命令，通常用于启动我们想要运行的服务器，如Jupyter notebook。我们指定额外的参数，以便在容器自身的IP地址（0.0.0.0）上、特定端口（8888）上、以root用户身份（--allow-root）运行服务器，并且默认不打开浏览器（--no-browser）。当容器启动时，我们不希望它在其浏览器中打开Jupyter服务器。相反，我们将使用指定的端口将主机连接到此容器，并通过那里的浏览器访问它：

```
### Start jupyter server on container
EXPOSE 8888
ENTRYPOINT ["jupyter","notebook","--ip=0.0.0.0", \
    "--port=8888","--allow-root","--no-browser"]
```

我们使用 `docker build` 命令从我们的Dockerfile创建镜像。我们使用 `-t` 参数指定镜像的名称，并添加一个用户名后跟镜像名称。这在我们想要稍后引用镜像时很有用。指定用户名不是强制性的，但我们稍后会看到为什么这很有用。构建镜像时使用的Dockerfile由 `-f` 参数指定。如果未指定任何内容，则Docker将选择由 `PATH` 参数指定的目录中名为 *Dockerfile* 的文件。`PATH` 参数还指定在Docker守护进程上查找构建“上下文”文件的位置。此目录中的所有文件在构建过程中都会被打包成tar并发送到守护进程。这必须包括所有必须添加到镜像中的文件和工件，例如 `environment.yml` 文件，该文件将被复制到镜像中以创建conda环境。

```
docker build -t username/docker_project -f Dockerfile [PATH]
```

执行此命令后，Docker守护进程开始通过运行Dockerfile中指定的步骤来创建镜像。通常，您会在已经包含所有文件和Dockerfile的同一目录中执行该命令。我们使用 `.` 指定 `PATH` 参数，表示当前目录：

```
$ sudo docker build -t textblueprints/ch13:v1 .
Sending build context to Docker daemon  5.363MB
Step 1/8 : FROM continuumio/miniconda3
 ---> b4adc22212f1
Step 2/8 : ARG conda_env=blueprints
 ---> 959ed0c16483
Step 3/8 : ADD environment.yml /tmp/environment.yml
 ---> 60e039e09fa7
Step 4/8 : RUN conda env create -f /tmp/environment.yml
 ---> Running in 85d2f149820b
Collecting package metadata (repodata.json): ...working... done
Solving environment: ...working... done

Downloading and Extracting Packages

(output truncated)

Removing intermediate container 85d2f149820b
Step 5/8 : RUN echo "source activate ${conda_env}" > ~/.bashrc
 ---> e0ed2b448211
Step 6/8 : ENV PATH /opt/conda/envs/${conda_env}/bin:$PATH
 ---> 7068395ce2cf
Step 7/8 : EXPOSE 8888
 ---> Running in f78ac4aa0569
Removing intermediate container f78ac4aa0569
```

## 步骤 8/8：入口点 ["jupyter","notebook","--ip=0.0.0.0",
                  "--port=8888","--allow-root","--no-browser"]

---> 在 87852de682f4 中运行
移除中间容器 87852de682f4
---> 2b45bb18c071
成功构建 2b45bb18c071
成功标记 textblueprints/ch13:v1

构建完成后，你可以通过运行命令 **sudo docker images** 来检查镜像是否创建成功。你会注意到 continuumio/miniconda3 镜像已被下载，此外，你指定的用户名和 docker_project 对应的镜像也已创建。首次构建 Docker 镜像会耗时较长，因为需要下载父镜像，但后续的更改和重新构建会快得多：

```
$ sudo docker images
REPOSITORY                  TAG                 IMAGE ID
textblueprints/ch13         v1                  83a05579afe6
jupyter/minimal-notebook    latest              d94723ae86d1
continuumio/miniconda3      latest              b4adc22212f1
hello-world                 latest              bf756fb1ae65
```

我们可以通过运行以下命令来创建此环境的运行实例，也称为*容器*：

```
docker run -p host_port:container_port username/docker_project:tag_name
```

`-p` 参数允许端口转发，本质上是将主机端口 `host_port` 上接收到的任何请求发送到容器端口 `container_port`。默认情况下，Jupyter 服务器只能访问容器内的文件和目录。然而，我们希望从容器内运行的 Jupyter 服务器访问本地目录中的 Jupyter 笔记本和代码文件。我们可以使用 `-v host_volume:container_volume` 将本地目录作为卷挂载到容器中，这将在容器内创建一个指向本地目录的新目录。这确保了对 Jupyter 笔记本所做的任何更改在容器关闭时都不会丢失。这是推荐的方法，用于在本地处理文件，同时使用 Docker 容器来获得可重现的环境。让我们通过运行以下命令来启动我们的 Docker 容器：

```
sudo docker run -p 5000:8888 -v /home/user/text-blueprints/ch13/:/work textblueprints/ch13:v1
```

输出：

```
[NotebookApp] Writing notebook server cookie secret to
/root/.local/share/jupyter/runtime/notebook_cookie_secret
[NotebookApp] Serving notebooks from local directory: /
[NotebookApp] The Jupyter Notebook is running at:
[NotebookApp] http://aaef990b90a3:8888/?token=xxxxxx
[NotebookApp]  or http://127.0.0.1:8888/?token=xxxxxx
[NotebookApp] Use Control-C to stop this server and shut down all kernels
(twice to skip confirmation).
[NotebookApp]

To access the notebook, open this file in a browser:
    file:///root/.local/share/jupyter/runtime/nbserver-1-open.html
Or copy and paste one of these URLs:
    http://aaef990b90a3:8888/?token=xxxxxx
    or http://127.0.0.1:8888/?token=xxxxxx
```

你现在看到的日志实际上是 Jupyter 服务器在容器内端口 8888 启动的日志。由于我们映射了主机端口 5000，你可以复制 URL 并将端口号替换为 5000 来访问 Jupyter 服务器。你还会在这里找到一个名为 `work` 的目录，它应该包含从映射的本地目录中来的所有文件。你也可以通过运行命令 `sudo docker container ps` 来检查所有运行中容器的状态。我们还可以使用 `--name` 参数为每个运行中的容器指定名称，如果未使用此参数，Docker 守护进程将分配一个随机创建的名称，如你在此处所见：

```
$ sudo docker container ls
CONTAINER ID   IMAGE                      STATUS                  NAMES
862e5b0570fe   textblueprints/ch13:v1     Up About a minute       musing_chaum
```

如果你退出了运行此命令的终端窗口，那么容器也将被关闭。要以分离模式运行它，只需在 `run` 命令中添加 `-d` 选项。当容器启动时，它会打印已启动容器的容器 ID，你可以使用 `sudo docker logs <container-id>` 来监控日志。我们已经在这个 Docker 容器中重现了用于运行我们分析的完整环境，在下一个蓝图中，让我们看看共享它的最佳技术。

与任何人共享此镜像的最简单方法是将其推送到 Docker Hub 注册表。你可以[注册](https://hub.docker.com/signup)一个免费账户。Docker Hub 是一个公共的 Docker 镜像仓库，每个镜像都由用户名、镜像名称和标签唯一标识。例如，我们用作父镜像的 miniconda3 包被标识为 `continuumio/miniconda3:latest`，你共享的任何镜像都将用你的用户名标识。因此，当我们之前构建镜像时，指定的用户名必须与登录 Docker Hub 所用的用户名相同。一旦你创建了凭据，你可以点击 "Create a Repository"，选择一个名称并为你的仓库提供描述。在我们的例子中，我们创建了一个名为 "ch13" 的仓库，它将包含本章的 Docker 镜像。完成后，你可以使用命令 `sudo docker login` 登录，并输入你的用户名和密码。为了增强安全性，请按照[说明](https://docs.docker.com/engine/reference/commandline/login/#store-credentials-in-a-docker-config-file)安全地存储你的密码。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_392_0.png)

默认情况下，在 Docker 镜像的构建过程中，PATH 参数中存在的所有目录和文件都是构建上下文的一部分。在之前的命令中，我们使用 `.` 符号指定路径为当前目录。这不是必需的，因为我们只需要包含构建和后续容器所需的选定文件列表。例如，我们需要 `environment.yml`，但不需要 Jupyter 笔记本（`.ipynb`）文件。在 `.dockerignore` 文件中指定排除文件列表非常重要，以确保不需要的文件不会自动添加到容器中。我们的 `.dockerignore` 文件如下所示：

```
.git
.cache
figures
**/*.html
**/*.ipynb
**/*.css
```

另一件需要确保的事情是主机端口（在蓝图中指定为 5000）是开放的，并且没有被系统上的任何其他应用程序使用。理想情况下，你应该使用 1024–49151 之间的端口号，因为这些是用户端口，但你也可以通过运行命令 `sudo ss -tulw` 来轻松检查，它将提供已使用端口的列表。

下一步是为你想要共享的镜像添加一个标签 `tag_name` 以标识其内容。在我们的例子中，我们用 `v1` 标记镜像，表示它是本章的第一个版本。我们运行命令 `sudo docker tag 2b45bb18c071 textblueprints/ch13:v1`，其中 `2b45bb18c071` 是镜像 ID。我们现在可以使用命令 `sudo docker push textblueprints/ch13` 推送我们的文件。现在，任何想要运行你项目的人都可以简单地运行命令 `docker pull your_username/docker_project:tag_name` 来创建与你相同的环境，无论他们个人使用的系统是什么。例如，你可以通过简单地运行命令 `docker pull textblueprints/ch09:v1` 来开始处理第 9 章的蓝图。然后你可以挂载包含克隆仓库的目录的卷。Docker Hub 是一个流行的公共注册表，并且是 Docker 的默认配置，但每个云提供商也有自己的版本，许多组织为其内部应用程序和团队设置了私有注册表。

在使用包含多个科学计算包的 conda 环境时，Docker 镜像可能会变得很大，因此在推送到 Docker Hub 时会对带宽造成压力。一种更有效的方法是将 Dockerfile 包含在仓库的基础路径中。例如，包含本章代码的 GitHub 仓库包含一个 Dockerfile，可用于创建完全相同的环境

## 蓝图：为你的文本分析模型创建 REST API

假设你使用了第11章提供的蓝图来分析公司客户支持工单的情感。你的公司正在开展一项提升客户满意度的活动，计划向不满意的客户提供代金券。技术团队的一位同事联系你，希望帮助实现这个活动的自动化。虽然他们可以拉取 Docker 容器并复现你的分析，但他们更希望有一种更简单的方法：只需提供支持工单的文本，就能得到该客户是否不满意的回复。通过将我们的分析封装在 REST API 中，我们可以创建一个简单的方法，让任何人都能访问，而无需重新运行蓝图。他们甚至不一定需要了解 Python，因为 REST API 可以从任何语言调用。在第2章中，我们利用了流行网站提供的 REST API 来提取数据，而在这个蓝图中，我们将创建自己的 API。

我们将使用以下三个组件来托管我们的 REST API：

- FastAPI：一个用于构建 API 的快速 Web 框架
- Gunicorn：一个 Web 服务网关接口服务器，用于处理所有传入请求
- Docker：扩展我们在上一个蓝图中使用的 Docker 容器

让我们创建一个名为 *app* 的新文件夹，我们将把所有提供情感预测服务所需的代码放在这里。它将遵循以下目录结构并包含相应文件。*main.py* 是我们将创建 FastAPI 应用和情感预测方法的地方，*preprocessing.py* 包含我们的辅助函数。*models* 目录包含我们需要用于计算预测的训练模型，在我们的例子中是 *sentiment_vectorizer* 和 *sentiment_classification*。最后，我们有 Dockerfile、*environment.yml* 和 *start_script.sh*，它们将用于部署我们的 REST API：

```
├── app
│   ├── main.py
│   ├── Dockerfile
│   ├── environment.yml
│   ├── models
│   │   ├── sentiment_classification.pickle
│   │   ├── sentiment_vectorizer.pickle
│   ├── preprocessing.py
│   └── start_script.sh
```

FastAPI 是一个用于构建 API 的快速 Python 框架。它能够将来自 Web 服务器的请求重定向到 Python 中定义的特定函数。它还负责根据指定的模式验证传入的请求，对于创建简单的 REST API 非常有用。我们将把第11章中训练的模型的预测函数封装在这个 API 中。让我们逐步讲解 *main.py* 文件中的代码，并解释其工作原理。你可以通过运行 `pip install fastapi` 安装 FastAPI，通过运行 `pip install gunicorn` 安装 Gunicorn。

安装 FastAPI 后，我们可以使用以下代码创建一个应用：

```python
from fastapi import FastAPI
app = FastAPI()
```

FastAPI 库使用内置的 Web 服务器运行此应用，并可以将接收到的端点请求路由到 Python 文件中的方法。这通过在函数定义开头添加 `@app.post` 属性来指定。我们将端点指定为 `api/v1/sentiment`，这是我们情感 API 的第一个版本，接受 HTTP POST 请求。API 可以随着功能的变化而演进，将它们分成不同的版本很有用，以确保旧版本的用户不受影响：

```python
class Sentiment(Enum):
    POSITIVE = 1
    NEGATIVE = 0

@app.post("/api/v1/sentiment", response_model=Review)
def predict(review: Review, model = Depends(load_model())):
    text_clean = preprocessing.clean(review.text)
    text_tfidf = vectorizer.transform([text_clean])
    sentiment = prediction_model.predict(text_tfidf)
    review.sentiment = Sentiment(sentiment.item()).name
    return review
```

predict 方法从输入中检索文本字段，并执行预处理和向量化步骤。它使用我们之前训练的模型来预测产品评论的情感。返回的情感被指定为一个枚举类，以限制 API 的可能返回值。输入参数 review 被定义为 Review 类的一个实例。该类如下所示，包含评论文本（一个必填字段）以及 reviewerID、productID 和 sentiment。FastAPI 使用“类型提示”来猜测字段的类型（str）并执行必要的验证。正如我们将看到的，FastAPI 会根据 OpenAPI 规范自动生成我们 API 的 Web 文档，可以直接从文档中测试 API。我们添加 schema_extra 作为示例，为想要使用该 API 的开发人员提供指导：

```python
class Review(BaseModel):
    text: str
    reviewerID: Optional[str] = None
    asin: Optional[str] = None
    sentiment: Optional[str] = None

    class Config:
        schema_extra = {
            "example": {
                "text": "This was a great purchase, saved me much time!",
                "reviewerID": "A1VU337W6PKAR3",
                "productID": "B00K0TIC56"
            }
        }
```

你可能已经注意到函数定义中使用了 `Depends` 关键字。这允许我们在调用函数之前加载所需的依赖项或其他资源。这被视为另一个 Python 函数，定义如下：

```python
def load_model():
    try:
        print('Calling Depends Function')
        global prediction_model, vectorizer
        prediction_model = pickle.load(
            open('models/sentiment_classification.pickle', 'rb'))
        vectorizer = pickle.load(open('models/tfidf_vectorizer.pickle', 'rb'))
        print('Models have been loaded')
    except Exception as e:
        raise ValueError('No model here')
```

Pickle 是一个 Python 序列化框架，是保存/导出模型的常用方式之一。其他标准化格式包括 joblib 和 ONNX。一些深度学习框架使用自己的导出格式。例如，TensorFlow 使用 SavedModel，而 PyTorch 使用 pickle 但实现了自己的 save() 函数。重要的是，你需要根据所使用的模型保存/导出类型来调整加载和预测函数。

在开发过程中，FastAPI 可以使用任何 Web 服务器（如 uvicorn）运行，但建议使用功能齐全的 Web 服务网关接口（WSGI）服务器，它已准备好投入生产并支持多个工作线程。我们选择使用 Gunicorn 作为我们的 WSGI 服务器，因为它为我们提供了一个可以接收请求并重定向到 FastAPI 应用的 HTTP 服务器。

安装后，可以通过输入以下命令运行：

```
gunicorn -w 3 -b :5000 -t 5 -k uvicorn.workers.UvicornWorker main:app
```

`-w` 参数用于指定要运行的工作进程数，在本例中为三个工作进程。`-b` 参数指定 WSGI 服务器监听的端口，`-t` 表示超时值为五秒，如果服务器无响应，服务器将终止并重启应用。`-k` 参数指定必须调用的工作类（uvicorn）实例来运行应用，这通过引用 Python 模块（main）和名称（app）来指定。

在部署我们的 API 之前，我们需要重新审视 environment.yml 文件。在第一个蓝图中，我们描述了生成和共享 environment.yml 文件的方法，以确保你的分析是可复现的。然而，在将代码部署到生产环境时不建议遵循此方法。虽然导出的 environment.yml 文件是一个起点，但我们必须手动检查它，确保它不包含未使用的包。指定包的确切版本号也很重要，以确保包更新不会干扰你的生产部署。我们使用一个名为 Vulture 的 Python 代码分析工具，它可以识别未使用的包以及其他无效代码片段。让我们对 app 文件夹运行此分析：

```
vulture app/
```

输出：

```
app/main.py:11: unused variable 'POSITIVE' (60% confidence)
app/main.py:12: unused variable 'NEGATIVE' (60% confidence)
app/main.py:16: unused variable 'reviewerID' (60% confidence)
app/main.py:17: unused variable 'asin' (60% confidence)
app/main.py:20: unused class 'Config' (60% confidence)
app/main.py:21: unused variable 'schema_extra' (60% confidence)
app/main.py:40: unused variable 'model' (100% confidence)
app/main.py:44: unused attribute 'sentiment' (60% confidence)
app/preprocessing.py:30: unused import 'spacy' (90% confidence)
app/preprocessing.py:34: unused function 'display_nlp' (60% confidence)
```

除了潜在问题列表外，Vulture 还提供了一个置信度分数。请使用识别出的问题作为指针来检查这些导入的使用情况。在前面的例子中，我们知道我们定义的类变量用于验证 API 的输入，并且肯定被使用了。我们可以看到，尽管 spacy 和 display_nlp 是预处理模块的一部分，但它们在我们的应用中没有被使用。我们可以选择将它们以及 YAML 文件中相应的依赖项移除。

你也可以通过运行 **conda list** 命令来确定 conda 环境中使用的每个包的版本，然后利用这些信息创建最终整理好的环境 YAML 文件，如下所示：

```
name: sentiment-app
channels:
  - conda-forge
dependencies:
  - python==3.8
  - fastapi==0.59.0
  - pandas==1.0.5
  - scikit-learn==0.23.2
  - gunicorn==20.0.4
  - uvicorn==0.11.3
```

作为最后一步，我们可以将 API 容器化，这样更容易在独立容器中运行整个应用，这在我们希望将其托管在云提供商上时尤其有益，正如我们将在下一个蓝图中看到的那样。我们对上一个蓝图中的 Dockerfile 做了两处修改，如下所示：

```
### Copy files required for deploying service to app folder in container
COPY . /app
WORKDIR /app
```

上一条指令用于将当前 *app* 文件夹的所有内容复制到 Docker 镜像中，该镜像包含部署和运行 REST API 所需的所有文件。然后，通过使用 WORKDIR 指令将容器中的当前目录更改为 *app* 文件夹：

```
### Start WSGI server on container
EXPOSE 5000
RUN ["chmod", "+x", "start_script.sh"]
ENTRYPOINT [ "/bin/bash", "-c" ]
CMD ["./start_script.sh"]
```

然后，我们提供运行 WSGI 服务器的步骤：首先在容器上暴露端口 5000。接下来，我们为 start_script 启用权限，以便 Docker 守护进程可以在容器启动时执行它。我们结合使用了 ENTRYPOINT（用于启动要运行脚本的 bash shell）和 CMD（用于指定实际脚本作为 bash shell 的参数），这会激活 conda 环境并启动 Gunicorn 服务器。由于我们是在 Docker 容器内运行服务器，我们做了一个小改动，将 *access-logfile* 指定为写入 STDOUT (-)，以确保我们仍然可以查看它们：

```
#!/bin/bash
source activate my_env_name
GUNICORN_CMD_ARGS="--access-logfile -" gunicorn -w 3 -b :5000 -t 5 \
    -k uvicorn.workers.UvicornWorker main:app -
```

我们按照与上一个蓝图相同的步骤构建 Docker 镜像并运行它。这将产生一个正在运行的 Docker 容器，其中 Gunicorn WSGI 服务器正在运行 FastAPI 应用。我们必须确保从运行容器的主机系统转发一个端口：

```
$ sudo docker run -p 5000:5000 textblueprints/sentiment-app:v1
[INFO] Starting gunicorn 20.0.4
[INFO] Listening at: http://0.0.0.0:5000 (11)
[INFO] Using worker: sync
[INFO] Booting worker with pid: 14
```

我们可以从另一个程序调用运行 API 的容器。在单独的终端窗口或 IDE 中，创建一个测试方法来调用 API 并传入一个示例评论以检查响应。我们使用本地 IP 调用端口 5000，该端口被转发到容器的端口 5000，我们从中接收响应，如下所示：

```
import requests
import json

url = 'http://0.0.0.0:5000/api/v1/sentiment'
data = {
    'text':
    'I could not ask for a better system for my small greenhouse, \n    easy to set up and nozzles do very well',
    'reviewerID': 'A1VU337W6PKAR3',
    'productID': 'B00K0TIC56'
}
input_data = json.dumps(data)
headers = {'content-type': 'application/json', 'Accept-Charset': 'UTF-8'}
r = requests.post(url, data=input_data, headers=headers)
print(r.text)
```

输出：

```
{
    "prediction": "POSITIVE"
}
```

我们可以看到，我们的 API 已经生成了预期的响应。让我们也检查一下这个 API 的文档，我们可以在 http://localhost:5000/docs 找到它。它应该会生成一个如图 13-2 所示的页面，点击我们的 /api/v1/sentiment 方法的链接将提供有关如何调用该方法的更多详细信息，并且还有试用选项。这允许其他人提供不同的文本输入并查看 API 生成的结果，而无需编写任何代码。

Docker 容器始终以非特权模式启动，这意味着即使存在终端错误，它也仅限于容器内，不会对主机系统产生任何影响。因此，我们可以安全地在容器内以 root 用户身份运行服务器，而无需担心对主机系统的影响。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_399_0.png)

图 13-2. FastAPI 提供的 API 规范和测试。

你可以运行之前讨论过的 `sudo docker tag` 和 `sudo docker push` 命令的组合来共享 REST API。你的同事可以轻松地拉取此 Docker 镜像来运行 API，并通过提供他们的支持工单来使用它识别不满意的客户。在下一个蓝图中，我们将在云提供商上运行 Docker 镜像并使其在互联网上可用。

## 蓝图：使用云提供商部署和扩展你的 API

部署机器学习模型并监控其性能是一项复杂的任务，涉及多种工具选项。这是一个不断创新的领域，旨在让数据科学家和开发人员的工作更轻松。有多种云提供商以及多种使用它们部署和托管 API 的方式。本蓝图介绍了一种使用 Kubernetes 部署我们在上一个蓝图中创建的 Docker 容器的简单方法。Kubernetes 是一项开源技术，提供将 Docker 容器部署和管理到任何底层物理或虚拟基础设施的功能。在本蓝图中，我们将使用 Google Cloud Platform (GCP)，但大多数主要提供商都支持 Kubernetes。我们可以将 Docker 容器直接部署到云服务，并使 REST API 对任何人可用。但是，我们选择在 Kubernetes 集群中部署它，因为它使我们能够轻松地扩展部署。

你可以注册一个 GCP 免费账户。通过注册云提供商，你是在从第三方提供商租用计算资源，并将被要求提供你的账单详细信息。在本蓝图期间，我们将保持在免费层级限制内，但重要的是要密切跟踪你的使用情况，以确保你不会因忘记关闭某些云资源而被收费！完成注册过程后，你可以通过访问 GCP 控制台的计费部分来检查这一点。在使用本蓝图之前，请确保你已将包含 REST API 的 Docker 镜像推送到 Docker Hub 或任何其他容器注册表中并可用。

让我们首先了解我们将如何部署 REST API，如图 13-3 所示。我们将使用 GCP 创建一个可扩展的计算集群。这不过是一组称为节点的单个服务器的集合。所示的计算集群有三个这样的节点，但可以在需要时进行扩展。我们将使用 Kubernetes 将 REST API 部署到集群的每个节点。假设我们从三个节点开始，这将创建三个 Docker 容器的副本，每个副本在一个节点上运行。这些容器仍然没有暴露在互联网上，我们利用 Kubernetes 运行一个负载均衡器服务，该服务提供一个通往互联网的网关，并根据每个容器的利用率将请求重定向到每个容器。除了简化我们的部署过程外，使用 Kubernetes 还确保可以通过自动创建额外实例来处理节点故障和流量高峰。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_400_0.png)

图 13-3. Kubernetes 架构图。

让我们在 GCP 中创建一个用于部署的项目。访问 [Google Cloud](https://cloud.google.com/)，选择右上角的“创建项目”选项，并使用你选择的名称创建一个项目（我们选择 sentiment-rest-api）。项目创建后，点击左上角的导航菜单，导航到名为 Kubernetes Engine 的服务，如图 13-4 所示。你必须点击“启用计费”链接，并选择你注册时设置的支付账户。你也可以直接点击“计费”标签页并为你的项目进行设置。假设你使用的是免费试用版来运行此蓝图，你将不会被收费。启用我们的项目需要几分钟时间。完成后，我们就可以继续进行部署了。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_401_0.png)

图 13-4. 在 GCP 控制台的 Kubernetes Engine 选项中启用计费。

我们可以继续使用 [Web 控制台](https://console.cloud.google.com/) 或命令行工具与 Google Cloud Platform 交互。虽然提供的功能保持不变，但为了简洁并使你能够复制命令，我们选择在蓝图中使用命令行界面来描述步骤。请安装 Google

按照说明安装 Cloud SDK，然后通过运行以下命令使用 Kubernetes 命令行工具：

```
gcloud components install kubectl
```

在新的终端窗口中，我们首先通过运行 **gcloud auth login** 来验证用户账户。这将打开浏览器并重定向到 Google 认证页面。完成此操作后，在此终端窗口中将不再需要重复验证。我们配置希望部署集群的项目和计算区域。使用我们刚刚创建的项目，并从所有可用选项中选择一个离您较近的位置；我们选择了 us-central1-a：

```
gcloud config set project sentiment-rest-api

gcloud config set compute/zone us-central1-a
```

我们的下一步是创建一个 Google Kubernetes Engine 计算集群。这是我们用于部署 Docker 容器的计算集群。让我们创建一个包含三个节点的集群，并请求一个 n1-standard-1 类型的机器。这种类型的机器配备 3.75GB 内存和 1 个 CPU。我们可以请求更强大的机器，但对于我们的 API 来说这应该足够了：

```
gcloud container clusters create sentiment-app-cluster --num-nodes 3 --machine-type n1-standard-1
```

GCP 中的每个容器集群都附带 HorizontalPodAutoscaling，它负责监控 CPU 利用率并在需要时添加机器。请求的机器将被配置并分配给集群，执行完成后，您可以通过使用 `gcloud compute instances list` 检查正在运行的计算实例来验证：

```
$ gcloud compute instances list
NAME                                      ZONE            MACHINE_TYPE   STATUS
gke-sentiment-app-cluste-default-pool     us-central1-a   n1-standard-1  RUNNING
gke-sentiment-app-cluste-default-pool     us-central1-a   n1-standard-1  RUNNING
gke-sentiment-app-cluste-default-pool     us-central1-a   n1-standard-1  RUNNING
```

现在我们的集群已经启动并运行，我们将借助 Kubernetes 将上一个蓝图中创建的 Docker 镜像部署到此集群。我们的 Docker 镜像在 Docker Hub 上可用，并通过 username/project_name:tag 唯一标识。我们通过运行以下命令将部署命名为 sentiment-app：

```
kubectl create deployment sentiment-app --image=textblueprints/sentiment-app:v0.1
```

启动后，我们可以使用命令 `kubectl get pods` 确认它正在运行，这将显示我们有一个 pod 正在运行。这里的 pod 类似于容器；换句话说，一个 pod 等同于所提供镜像的一个运行容器。然而，我们有一个三节点集群，我们可以轻松部署更多 Docker 镜像实例。让我们使用以下命令将其扩展到三个副本：

```
kubectl scale deployment sentiment-app --replicas=3
```

您可以验证其他 pod 现在也已开始运行。有时可能会有延迟，因为容器正在部署到集群中的节点，您可以使用命令 `kubectl describe pods` 查找详细信息。通过拥有多个副本，我们使 REST API 即使在故障情况下也能持续可用。例如，假设其中一个 pod 因错误而停止运行；仍然会有两个实例在提供 API 服务。Kubernetes 还会在发生故障时自动创建另一个 pod 以维持所需状态。由于 REST API 是无状态的，在其他场景中需要额外的故障处理，因此情况也是如此。

虽然我们已经部署并扩展了 REST API，但尚未将其暴露给互联网。在这最后一步中，我们将添加一个名为 `sentiment-app-loadbalancer` 的 LoadBalancer 服务，它充当 HTTP 服务器，将 REST API 暴露给互联网，并根据流量将请求定向到三个 pod。区分 `port`（LoadBalancer 暴露的端口）和 `target-port`（每个容器暴露的端口）这两个参数很重要：

```
kubectl expose deployment sentiment-app --name=sentiment-app-loadbalancer --type=LoadBalancer --port 5000 --target-port 5000
```

如果您运行 `kubectl get service` 命令，它会列出所有正在运行的 Kubernetes 服务，包括 `sentiment-app-loadbalancer`。需要注意的参数是 `EXTERNAL-IP`，可用于访问我们的 API。`sentiment-app` 可以通过链接 `http://[EXTERNAL-IP]:5000/apidocs` 访问，该链接将提供 Swagger 文档，并且可以向 `http://[EXTERNAL-IP]:5000/api/v1/sentiment` 发送请求：

```
$ kubectl expose deployment sentiment-app --name=sentiment-app-loadbalancer --type=LoadBalancer --port 5000 --target-port 5000
service "sentiment-app-loadbalancer" exposed
$ kubectl get service
NAME                       TYPE           CLUSTER-IP     EXTERNAL-IP
kubernetes                 ClusterIP      10.3.240.1     <none>
sentiment-app-loadbalancer LoadBalancer   10.3.248.29    34.72.142.113
```

假设您重新训练了模型，并希望通过 API 提供最新版本。我们必须使用新标签（v0.2）构建一个新的 Docker 镜像，然后使用命令 `kubectl set image` 将镜像设置为该标签，Kubernetes 将以滚动方式自动更新集群中的 pod。这确保了我们的 REST API 始终可用，同时也使用滚动策略部署新版本。

当我们想要关闭部署和集群时，可以运行以下命令首先删除 LoadBalancer 服务，然后拆除集群。这也将释放您使用的所有计算实例：

```
kubectl delete service sentiment-app-loadbalancer

gcloud container clusters delete sentiment-app-cluster
```

这个蓝图提供了一种使用云资源部署和扩展机器学习模型的简单方法，但未涵盖对生产部署可能至关重要的其他几个方面。通过持续监控准确率等参数并添加重新训练触发器来跟踪模型性能非常重要。为了确保预测质量，在从 API 返回结果之前，必须有足够的测试用例和其他质量检查。此外，良好的软件设计必须提供身份验证、身份管理和安全性，这些都应该是任何公开可用 API 的一部分。

## 蓝图：自动版本控制和部署构建

在上一个蓝图中，我们创建了 REST API 的首次部署。假设您现在可以访问额外的数据，并重新训练了模型以达到更高的准确率。我们希望使用这个新版本更新 REST API，以便改进预测结果。在这个蓝图中，我们将提供一种自动化方式，借助 GitHub actions 部署 API 的更新。由于本书以及 sentiment-app 的代码都托管在 GitHub 上，使用 GitHub actions 是合理的，但根据环境，您也可以使用其他工具，例如 GitLab。

我们假设您在重新训练后已保存了模型文件。让我们签入新的模型文件并对 main.py 进行任何额外的更改。您可以在 Git 仓库中看到这些添加内容。一旦所有更改都已签入，我们决定满意并准备部署此新版本。我们必须使用 `git tag v0.2` 命令将当前状态标记为我们想要部署的状态。这将标签名称（v0.2）绑定到提交历史中的当前点。标签通常应遵循语义化版本控制，其中版本号以 MAJOR.MINOR.PATCH 的形式分配，通常用于标识给定软件模块的更新。一旦分配了标签，可以进行额外的更改，但这些更改不会被视为已标记状态的一部分。它将始终指向原始提交。我们可以通过运行 `git push origin tag-name` 将创建的标签推送到仓库。

通过使用 GitHub Actions，我们创建了一个部署流水线，该流水线利用仓库打标签事件来触发部署流程的启动。此流水线定义在位于*.github/workflow/*文件夹中的*main.yml*文件中，并指定了每次分配新标签时要运行的步骤。因此，每当我们想要发布 API 的新版本时，只需创建一个新标签并将其推送到仓库即可。

让我们逐步了解部署步骤：

```
name: sentiment-app-deploy

on:
  push:
    tags:
      - '*'

jobs:
  build:
    name: build
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
```

文件以一个用于标识 GitHub 工作流的名称开头，`on` 关键字指定了触发部署的事件。在此例中，我们指定仅包含标签的 Git push 命令才会启动此部署。这确保了我们不会在每次提交时都进行部署，并通过使用标签来控制 API 的部署。我们也可以选择仅在特定标签（例如，主版本修订）上进行构建。`jobs` 指定了必须运行的一系列步骤，并设置了 GitHub 用于执行操作的环境。`build` 参数定义了要使用的构建机器类型（ubuntu）以及整个步骤系列的超时值（设置为 10 分钟）。

接下来，我们指定第一组操作如下：

```
- name: Checkout
  uses: actions/checkout@v2

- name: build and push image
  uses: docker/build-push-action@v1
  with:
    username: ${{ secrets.DOCKER_USERNAME }}
    password: ${{ secrets.DOCKER_PASSWORD }}
    repository: sidhusmart/sentiment-app
    tag_with_ref: true
    add_git_labels: true
    push: ${{ startsWith(github.ref, 'refs/tags/') }}

- name: Get the Tag Name
  id: source_details
  run: |
    echo ::set-output name=TAG_NAME::${GITHUB_REF#refs/tags/}
```

第一步通常总是检出（checkout），它会在构建机器上检出最新代码。下一步是使用标签中的最新提交来构建 Docker 容器，并将其推送到 Docker Hub 注册表。`docker/build-push-action@v1` 是一个已在 GitHub Marketplace 中可用的 GitHub Action，我们复用了它。注意使用 `secrets` 来传递用户凭证。你可以通过访问 GitHub 仓库的 Settings > Secrets 选项卡来加密和存储部署所需的用户凭证，如图 13-5 所示。这使我们能够维护安全性，并在没有任何密码提示的情况下启用自动构建。我们使用与 Git 提交中相同的标签为 Docker 镜像打标签。我们添加另一个步骤来获取标签并将其设置为环境变量 `TAG_NAME`，该变量将在更新集群时使用。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_406_0.png)

图 13-5. 使用 secrets 为你的仓库添加凭证。

对于部署步骤，我们必须连接到正在运行的 GCP 集群并更新用于部署的镜像。首先，我们必须将 `PROJECT_ID`、`LOCATION_NAME`、`CLUSTER_NAME` 和 `GCLOUD_AUTH` 添加到 secrets 中以启用此操作。我们将这些编码为 secrets，以确保云部署的项目详情不会被公开存储。你可以按照提供的说明获取 `GCLOUD_AUTH`，并将下载密钥中的值作为此字段的 secret 添加。

部署的下一步包括在构建机器上设置 `gcloud` 工具，并使用它来获取 Kubernetes 配置文件：

```
### Setup gcloud CLI
- uses: GoogleCloudPlatform/github-actions/setup-gcloud@master
  with:
    version: '290.0.1'
    service_account_key: ${{ secrets.GCLOUD_AUTH }}
    project_id: ${{ secrets.PROJECT_ID }}

### Get the GKE credentials so we can deploy to the cluster
- run: |-
    gcloud container clusters get-credentials ${{ secrets.CLUSTER_NAME }} \
      --zone ${{ secrets.LOCATION_ZONE }}
```

最后，我们使用最新的 Docker 镜像更新 Kubernetes 部署。这就是我们使用 `TAG_NAME` 来识别我们在第二步中推送的最新版本的地方。最后，我们添加一个操作来监控集群中滚动更新的状态：

```
### Deploy the Docker image to the GKE cluster
- name: Deploy
  run: |-
    kubectl set image --record deployment.apps/sentiment-app \
      sentiment-app=textblueprints/sentiment-app:\
      ${{ steps.source_details.outputs.TAG_NAME }}

### Verify that deployment completed
- name: Verify Deployment
  run: |-
    kubectl rollout status deployment.apps/sentiment-app
    kubectl get services -o wide
```

你可以通过仓库的 Actions 选项卡跟踪构建流水线的各个阶段，如图 13-6 所示。在部署流水线结束时，更新后的 API 版本应可在同一 URL 访问，也可以通过访问 API 文档进行测试。

当代码和模型文件足够小，可以打包到 Docker 镜像中时，此技术效果很好。如果我们使用深度学习模型，情况通常并非如此，并且不建议创建大型 Docker 容器。在这种情况下，我们仍然使用 Docker 容器来打包和部署 API，但模型文件驻留在主机系统上，并可以附加到 Kubernetes 集群。对于云部署，这利用了像 Google Persistent Disk 这样的持久化存储。在这种情况下，我们可以通过执行集群更新并更改附加的卷来执行模型更新。

![](img/2a74631bb6f3184c0f288fb668d3a3ca_408_0.png)

图 13-6. 通过推送 Git 标签启动的 GitHub 部署工作流。

## 结语

我们介绍了一些蓝图，旨在让你能够分享使用本书前面章节创建的分析和项目。我们首先向你展示了如何创建可复现的 conda 环境，这将使你的队友或学习伙伴能够轻松复现你的结果。借助 Docker 环境，我们通过创建一个完整的环境，使分享你的分析变得更加容易，无论协作者使用何种平台或基础设施。如果有人希望将你的分析结果集成到他们的产品或服务中，我们可以将机器学习模型封装成一个 REST API，可以从任何语言或平台调用。最后，我们提供了一个蓝图，可以轻松创建你的 API 的云部署，该部署可以根据使用量进行扩展或缩减。此云部署可以轻松地用你的模型新版本或附加功能进行更新。在添加每一层抽象时，我们使分析对不同（且更广泛的）受众可访问，并减少了暴露的细节量。

## 延伸阅读

Scully, D, et al. *Hidden Technical Debt in Machine Learning Systems*. [https://papers.nips.cc/paper/2015/file/86df7dcfd896fcaf2674f757a2463eba-Paper.pdf](https://papers.nips.cc/paper/2015/file/86df7dcfd896fcaf2674f757a2463eba-Paper.pdf).

## 索引

A
- ABC 新闻标题, 134-135, 141, 143-149
- 绝对与相对词频, 31
- 文本摘要的抽象方法, 244
- 准确率指标, 164
- 首字母缩略词解析, 335-336
- ALBERT 预训练模型, 320
- 别名解析, 334, 335-336
- 亚马逊客户评论数据集, 297-299
- 类比推理, 270, 283
- 指代消解, 334, 338-340, 344
- Anchor 模型, 201-206
- API（应用程序编程接口）, 33-34, 56, 62
  - （另见 GitHub API；REST（表述性状态转移）API；使用 API 提取文本数据）
- apply 函数, 13, 96
- 人工神经网络（ANNs）, 308
- URL 的 Atom 订阅源, 66
- 经过身份验证的 API 请求, 44, 54
- REST API 更新的自动部署, 383-386

B
- 反向传播算法, 315
- 备份, 81, 93, 344, 373
- 词袋模型, 15, 118, 120, 122, 129-132, 228, 267
- 节省带宽, 67
- 模型训练中的批次和轮次, 314
- Beautiful Soup 库（Python）, 71-73, 83, 87
- 基准测试, 149
- Berners-Lee, Tim, 325
- BERT（来自 Transformer 的双向编码器表示）模型, xvi, 264, 272, 309-318, 319
- 训练数据中的偏差, 276
- 双词组, 26-28, 113, 141-143
- 二元分类, 157
- Bing Liu 情感词典, 300-302, 307
- 块计算方法, 147
- 箱线图, 7, 8

C
- 大小写折叠, 13
- CBOW（连续词袋）模型, 270, 280
- CDN（内容分发网络）, 67
- 字符 n-gram, 272
- 字符规范化, 90, 98
- 类别不平衡, 155, 168-170, 180
- 分类（见文本分类算法）
- classification_report 函数, 168
- 清洗文本数据, 94-101, 120, 260, 304, 327
- 云服务提供商, 378-383
- 文本数据聚类, 236-240
- 共现分析, 149
- 共现图, 333, 342-345
- 预测模型中的系数, 189-191
- 主题模型的一致性分数, 229, 231-234, 240
- CoherenceModel（Gensim）, 231
- 搭配词, 26, 28
- Common Crawl 数据集, 58
- 复合短语/名称, 25, 278-279, 332
- 下载压缩, 67

## D

数据清洗，90，94-101，120，260，304，327
数据脱敏，99-100
数据预处理
- 用于深度学习模型，313
- 流水线，10-14，89-90，104-107，304
- 用于文本分类，158
- 用于文本摘要，245，259-262
- 用于主题建模，228
- 用于词嵌入，277-279，292
DataFrame (Pandas)，5，9，14，16，58，78，91，93，130，134，278
数据集，示例
- ABC新闻标题，134-135，141，143-149
- 亚马逊客户评论数据集，297-299
- JDT（Java开发工具）缺陷数据集，152-156
- 来自Kaggle，3，91，134
- 汽车市场调研，267，277
- 概览，xiv，58
- Reddit自我发布，91-93，119，268，277
- 路透社新闻档案，57，59，63-66，70，78，82，245-254，326，343，353-355
- 用于情感分析，58

## E

ELI5（“像我五岁一样解释”）库，198-201
ELMo（来自语言模型的嵌入），272
嵌入，269
实体链接，325，334，341-346
EntityRuler (spaCy)，330
词汇枚举，123-125
environment.yml文件，363，367，375
模型训练中的轮次，314
错误处理，81
异常处理，81
excl_prepos函数，352
执行时间，105，117-119，147，149，193，221，233，237，340
可解释性（参见文本分类结果，解释）
LIME和Anchor中的解释器，193-198，202
探索性数据分析，2
扩展（spaCy），334，339
extract.words函数（textacy），112
数据提取（参见从网络提取文本数据；使用API提取文本数据）
用于文本摘要的抽取式方法，244，245，248
extract_coocs函数，344
extract_rel_dep函数，351
extract_rel_match函数，348

## F

F1分数，166
FastAPI，372-374，377
FastText，119，270，272，280，282
特征工程与向量化
- 关于，121-122，136，150，157
- 使用词袋模型，122，129-132
- 通过构建向量化器，123-128
- 数据集，123，134-135，143-149
- 句法相似性，143-150
- 使用TF-IDF模型，132-143
- 用例，132，134，138，139，142
- 通过向量化文档，124-134，139
使用spaCy进行特征提取，115-119
特征重要性，预测，189-191
特征名称作为词汇表，129
特征向量，157，170，193
FileStreamListener (Tweepy)，53
fit_transform方法，135，212
Flair，xvii，327，329
频率图，18
频率热图，30-31
频率时间线，28-30
功能词，111

## G

gcloud指令，381，385
GCP（谷歌云平台），378-381，385
Gensim
- 关于，xvi
- 用于语义嵌入，268，270，275-276，277，280，291，292
- 用于主题建模，228-236，240
Gephi，345，353
gexf文件格式，345，354
GitHub API
- 存档，70
- 数据提取，35-44
- LIME，193
- 速率限制策略，41
GloVe（全局向量）嵌入，270，271-274
Google Colab，xviii，118，316
GPU（图形处理单元），117，119，313，316，353
图数据库，326
GraphQL（图查询语言），35
Graphviz，291
用于超参数调优的网格搜索，175-177，180
GridSearchCV方法，176
GroupShuffleSplit函数，260
Gunicorn WSGI服务器，372，374-377

## H

推文中的标签，50
HDP（层次狄利克雷过程），235-236
headers对象，36，41
标题，提取，72
标题，查找相似，143-147
热图，30，167
层次关系，291
HorizontalPodAutoscaling，381
HTML页面，下载，57，66-69，84-86
用于提取数据的HTML解析器，71-77
HTML网站，抓取（参见抓取网站）
HTTPAdapter库，42
HTTPS/TLS协议，67
Hugging Face，xvi，244，311，339
超参数，175-177，271，280，285

## I

幂等性，爬虫过程作为，79
图像标题，提取，73
imbalanced-learn包（Python），170
间接引用，解析，334，338-340，344
信息提取，325-326
互联网搜索引擎，60
逆文档频率（IDF），21-23

## J

Jaro-Winkler距离，261
JavaScript，86
JSON格式，37，86，93

## K

K折交叉验证，174
k-means聚类，236
keep-alive协议，67
关键词上下文（KWIC），24-25
知识图谱，323-325，356
Kolecki, Joseph C.，313
Kubernetes
- kubectl命令，381-383
- Kubernetes集群服务，378-383，386

## L

语言检测，119
Language对象，104
潜在语义分析/索引（LSA），248-251
LDA（潜在狄利克雷分配）方法，129，207，219-222，223-223，230-233，240
使用Gensim的LdaModel，230
词形还原，90，110-113，138，260，262，277
基于词典的情感分析方法，299-302
libsvm模型，198
LIME（局部可解释模型无关解释）算法，184，193-198，201
用于主题建模的线性代数方法，211-218
LinearSVC模型训练，163，176，306
语言处理（参见spaCy，语言处理）
关联开放数据，324
Linux，360
LoadBalancer服务，382
LSA（潜在语义分析）算法，248-251
LSTM（长短期记忆神经网络），272，308
Luhn, Hans Peter，251

## M

机器学习模型
- 评估，163-170，281-284
- 用于情感分析，304-307，310-320
- 用于文本分类，156-173
- 用于文本摘要，258-265
- 训练，156，161-163，280，306-307，326，356
- 用于词嵌入，270-268，280-284
map（Pandas），13，16，25
掩码语言模型（MLM），309
掩码词，201-204，309
使用简单模式匹配词，11
Matplotlib，18，19
max_df参数，13，138，139，211，228
提及聚类，333
merge_entity函数（spaCy），332，335
Mikolov, Tomáš，270，272
Miniconda，360-364
词的最小频率，137，139，228
min_df参数，137，139，211，228，305
缺失数据，6，356
模型训练（参见训练）
ModuleNotFoundError，360
most_similar（Gensim），274，275，276，283
多类分类，158，189，199
多标签分类，158
MultiLabelBinarizer，128
多处理库（Python），119

## N

n-gram，25-28，113，141-143，240，272
命名实体识别（NER），90，114，119，325，327-333
命名实体识别器，106
SVD中的负百分比，218
OntoNotes5语料库的NER类型，327
NetworkX图库（Python），290-292，345，354
神经网络，107，244，271，272，308，315，339
NeuralCoref库，338-340
新闻档案，59，63-66，70，78，82，326，343

## C

计算集群，378-383
conda命令，361-364
conda用于复现Python环境，360-364
混淆矩阵，165
用于创建可复现环境的容器，364-372
内容分发网络（CDN），67
上下文化嵌入，272
用于可追溯性的副本，81，93，344，373
共指消解，325，333-341
语料库，2
- （另见数据集）
余弦相似度，137，144，148，275-276
cosine_similarity函数，131，144，275
Counter（Python库），15-17
CountVectorizer，23，101，129-131，141
count_keywords_by函数，29
count_words函数，17，22，96
爬取网站URL，61，66
用于准确度指标的交叉验证，173-175
cross_val_score，174
CSS选择器，72-76，86
Cursor对象（Tweepy），48

## T

旅行论坛，258-265
Twitter推文，47-55
联合国大会辩论，3，5-9，20，28-31，208-210
维基百科文章，55，254，272
日期时间值，9
DBpedia，325，341
DBpedia Spotlight，342
训练数据去偏，276
深度上下文化嵌入，272
深度学习，308-310，315，374，386
基于密度的文本提取，82-83
依存句法分析器，106，119
用于提取关系的依存树，349-353
降维，241，284-287
displacy（spaCy），114，328，350
display_ner函数，336
距离度量，261
DistilBERT预训练模型，320
分布式假设，269
Docker命令，369-371
Docker容器，364-372，376-383，385-387
Docker Hub注册表，366，370，379，381
Docker镜像，366-369，371，377-378，381-382
Docker，安装，365
Dockerfile，366-369，371
.dockerignore文件，371
文档嵌入，268，293
文档提取，标准化部分，77
文档-词项矩阵，126，130，148，210-212，215，218
文档
- 计算相似度，126-128，131-132
- 主题建模，212-214
- 向量化，122，124-134，139
点积计算，126，131，267
下载数据，法律问题，61，68，86
下载HTML页面，57，66-69，84-86
通过爬虫下载，78-81，84，85
下采样技术，169
dt（日期时间）函数，10

新闻文章，文本数据提取，71-77
新闻组数据集，59
ngrams函数，26
NLTK库，xvi，12-13，24，28，101，102
NMF（非负矩阵分解）用于主题建模，211-215，218，223-223，229，231，248
文本数据中的噪声，识别与去除，95-98
非线性算法，285，287
非线性SVM，198-199
文本规范化，90，98-100，120，331-332，334，340
归一化点互信息（NPMI），278
名词短语，提取，113
no_above参数（Gensim），228
no_below参数（Gensim），228
零向量，125
NumPy库，143，148，226

## O

独热向量化器，123，125-128，271
本体，324，325，341
OntoNotes5语料库，327
词汇表外文档，125
词汇表外词，272，277，281
训练模型的过拟合，143，173，196，198

## P

PageRank算法，252
Pandas库
- 关于，xvi，3
- 其中的数据框命令，5
- 其中的数据框，9，14，16，58，78，91，93，130，134，278
- 其中的日期时间值，9
- 其中的高阶函数，13
- 用于生成表格和图表，18
- 用于文本分析概述，4-10
聚合关系，282
段落，主题建模，210，214，217
解析函数（Scrapy），85
词性标签，90，106，110-113，138
被动语态从句，349，350
模式匹配，113，120
PCA（主成分分析），222，285，287
短语检测，278-279
用于提取关系的短语匹配，347-349
Python的pickle序列化框架，93，374
pip Python包安装程序，361
流水线，10-14，89-90，104-107，304
Plotly Express，286-287
庞加莱嵌入，291
点互信息（PMI），278
POSIX字符类，11
精确率和召回率，139，166-168，171，185，188，257，353
用于解释分类器的预测概率，184-189，193-198，202-206
预测模型，衡量特征重要性，189-191
predict_proba函数，185，195
文本分析中的前缀，108，331-332
数据预处理（参见数据预处理）
预训练模型
- 用于语言检测，119
- 加载过程，273
- 用于情感分析，307-320
- 用于相似性查询，273-277
- 用于文本摘要，244
- 训练，274-277
主轴定理，215
主成分分析（PCA），222，285，287
概率，预测，184-189，193-198，202-206
pyLDAvis包，221
python-readability库，82
PyTorch，xvi，293，310，313，329，374

## R

RAM，限制，144，149
RandomForestClassifier模型，263
数据提取中的速率限制，41-44，49
RDF（资源描述框架），325
re库（Python），11，71，94
readability库（Python），82
可读性分数，32
召回率，139，166-168，171，185，256-258，353
Reddit自帖，91-93，119，268，277
ref_n和ref_t spaCy扩展，334-341
regex库（Python），11，94，101，119，304
正则表达式，11，70-71，94-98，99，101-103，260
关系提取，326，346-353
textacy中的替换函数，98-100
requests库（Python），35，67，69
resample()函数，10
重采样时间，9
响应对象，36-39，41
REST（表述性状态转移）API
- 关于，35
- 创建，372-378
- 部署与扩展，378-383
路透社新闻档案，57，59，63-66，70，78，82，245-254，326，343，353-355
机器人排除标准（robots.txt），61，62
ROUGE（面向召回的摘要评估替代）分数，256-258，264
rouge_scorer包（Python），256，263
行向量，124-126
RSS订阅源，62，65-66
用于知识图谱的基于规则的启发式方法，326，329-331，337，347-354，356
基于规则的匹配器（spaCy），113，120，347-349，353
基于规则的命名实体识别，329-331

## S

sample函数（Pandas），4
带结果的采样，25
标量积计算，126，131
散点图，286
Scattertext库，32
scikit-learn
- 关于，xvi
- 其中的classification_report函数，168
- 使用其进行聚类，237
- 其中的cosine_similarity函数，131，144，275
- 其中的CountVectorizer，23，101，129-131，141
- 其中的数据集，59
- 其中的max_df和min_df参数，13，137，139，211，228
- 其中的MultiLabelBinarizer，128
- 其中的TfidfVectorizer，23，134，141-142，146，210，262
- 使用其进行主题建模，210，212，217，227，232
- 使用其进行向量化，126，128-132，135，142，198，240
- 用于结果可视化，221，285
语料库评分，2
网站抓取
- 关于，57-59，87
- 导致的封禁和屏蔽，67，69，87
- 下载HTML页面，58，66-69，84-86
- 下载robots.txt，61，62
- 提取数据（参见从网络提取文本数据）
- 法律问题，61，68，86
- 问题，34，86
- 使用路透社新闻档案，59，78
- RSS订阅源，65-66
- Scrapy一体化方法，84-86
- URL生成，58，61-62
- 用例，58，78
Scrapy包，84-86
Seaborn库，8，30
Twitter的搜索API，34，47-50
用于数据源的搜索引擎，60
GitHub仓库的密钥，385
Beautiful Soup中的select，73
选择器，CSS，72-76，86
语义关系（参见用于语义分析的词嵌入）
语义网，324
句子-术语矩阵，248
文本数据的情感分析
- 关于，295-297
- Bing Liu词典，300-302，307
- 数据集，58，297-299，303
- 深度学习和迁移学习，308-310
- 延伸阅读，308，313，320
- 基于词典的方法，299-302
- 预训练语言模型，307-320
- 监督学习方法，303-307
- 迁移学习技术，310-320
- Transformers库，309-311，316，320
- 用例，296，302，307，310，320
Python的序列化格式，93
集合运算符（Python），12
SGDClassifier，163
相似概念，283
相似度
- 文档相似度计算，126-128，131-132，144-147
- 句法相似度，143-150
相似度矩阵，127-128，144
用于语义分析的相似度查询，273-277
构建相似度树，289-292
sim_tree函数，290-292
用于主题建模的奇异值分解（SVD），215-218
站点地图解析器，64
用于URL生成的sitemap.xml，61，63
size()分组函数，9
skip-gram模型，270，280，282
sklearn.svm.DummyClassifier模块，164
sklearn.svm.LinearSVC模块，162
sklearn.svm.SVC模型，163，175，178
SMOTE（合成少数类过采样技术），170
SOAP（简单对象访问协议），35
spaCy，语言处理
- 关于，xvi，89
- 用于指代消解，334，339-340
- 用于自定义分词，107-109
- 用于实体链接，325，334，342
- 执行时间，105，117-119
- 扩展，334，339
- 用于大型数据集上的特征提取，115-119
- 用于提取带词性的词元，110-113，138，260
- 用于模式匹配，113，120，347-349，353
- 用于合并实体，332
- 用于命名实体识别，90，114，119，327-333
- NLP流水线，104-107，260，304，353
- 用于规范化命名实体，331-332
- 用于提取名词短语，113
- 用于停用词，13，109，210
- 文本到doc对象，105-107
- textacy库与，98
- 分词器，101，104-115，330，334
- 下划线约定，107
- 可视化，114，328，350
- 用于词向量，202，293
Span对象，104，114，332，339
SPARQL查询语言，325
稀疏矩阵，130，135
特征工程中的特异性，138-139
演讲，联合国
- 统计分析，5-10，16-31，209
- 主题建模，210，212-215，226，229-240
拼写检查，120
拼写差异，120，327，333，355
爬取过程，78-81，84，85
SQL数据库，93
SQLite用于数据框，93，118
用于文档提取的标准化部分，77
斯坦福大学，271，329
Stanza，xvi，327，329
数据集的统计分析，1，208-210
- （另见文本数据分析）
停用词，12-13，20，26，109，111，136，210，277
str.split()分词器，11
stratify参数，161
Twitter的流式API，53-55
StreamListener（Tweepy），53
次线性缩放，31
使用LIME的子模块选择，197
文本分析中的后缀，108，313，331-332，341
摘要（参见文本摘要）
列的汇总统计，5
sumy库用于文本摘要，248，253
监督学习模型，156-157，159，181，184，297，303-307
- （另见文本分类算法；解释文本分类结果）
支持向量，161
SVD（奇异值分解）用于主题建模，215-218
SVM（支持向量机）算法，161-163，185，189-191，191，198-199，263，306
句法相似度，143-150
NLP中的句法依存关系，349-353
组合关系，282
合成少数类过采样技术（SMOTE），170

## T

t-SNE算法，222，285，287
GitHub中的标签，383
用于文本摘要的目标标签，259-262
张量，313
TensorFlow嵌入投影仪，xvi，288，293，374
术语频率（参见TF-IDF（词频-逆文档频率）加权；词频分析）
术语-文档矩阵，148
测试集划分，159，173，175
生产环境中的文本分析

## 文本分析，简介

## 文本分类算法
- 概述，151，181
- 蓝图，156-173，177-181
- 使用交叉验证评估准确度指标，173-175，180
- 延伸阅读，181
- 使用网格搜索进行超参数调优，175-177，180
- 使用JDT缺陷数据集，152-156
- 系统，263
- 用例，151

## 文本分类结果，解释
- Anchor工具，201-206
- ELI5工具，198-201
- LIME工具，193-198
- 预测概率，184-189，193-198，202-206
- 预测模型，衡量特征重要性，189-191
- 用于透明度和信任，206
- 用例，206

## 文本数据分析，简介
- 概述，1-2，31
- 跨时间间隔和类别的比较，28-31
- 使用Counter进行词频统计，15-17
- 使用Pandas进行数据概览，4-10
- 数据集，3
- 频率图，18
- 上下文关键词（KWIC），24-25
- n-gram，25-28
- 预处理流程，10-14
- TF-IDF排序，21-23
- 词云，18-20
- 词频分析，15-31

## 从网络提取文本数据
- 概述，58，70-87
- 信息密度作为基础，82-83
- 使用HTML解析器，71-77
- 网站抓取（参见网站抓取）
- Scrapy一体化方法，84-86
- 爬虫过程，78-81，84，85
- 标准化部分，77
- 使用正则表达式，70-71

## 使用API提取文本数据
- API概述，33-34，56
- 凭证，45-47
- 分页，39-41，43，48
- 速率限制，41-44，49
- 使用requests模块，35-44
- Tweepy库，45，47-55
- 从Twitter用户时间线提取，51-53
- 从Twitter搜索API提取，34，47-50
- 从Twitter流式API提取，53-55
- 用例，33-35，39，44-45，51-55

## 文本数据准备
- 概述，89-90，120
- 清洗过程，90，94-101，120，260，327
- 数据脱敏，99-100
- 执行时间，105，117-119
- 使用spaCy进行特征提取，115-119
- 语言检测，119
- 处理大型数据集，117-119
- 词形还原，110-113
- 命名实体，114，119
- NLP spaCy流程，104-107
- 噪声识别与去除，94-98
- 字符和术语标准化，98-99，120
- 使用Reddit自发布数据，91-93
- 使用正则表达式，101-103
- 保存数据框，93，118
- 拼写检查，120
- 标准化属性名称，91
- 使用停用词，109，111
- textacy预处理函数，98
- 分词器，101-103，228，277

## 文本预处理（参见数据预处理）

## Text Razor，342

## 文本摘要
- 概述，243-245，265
- 抽象式方法，244
- 数据预处理，245，259-262
- 数据集，254，257-265
- 针对不同类型的文本数据，245
- 抽取式方法，244，245，248
- 延伸阅读，265
- 指示器表示（TextRank），251-255，265
- LSA算法，248-251，265
- 机器学习方法，258-265
    - 步骤1：目标标签，259-262
    - 步骤2：模型预测特征，262
    - 步骤3：构建模型，263-265
- 评估方法，255-258
- TF-IDF方法，247，249，251
- 主题表示，246-251
- 用例，244，255，258，258，263，265

## textacy函数，98

## textacy库，24，32，98-100，112-115，120

## textdistance包，261

## TextRank方法，251，252-255，257，265

## textrank_summary函数，253

## TF-IDF（词频-逆文档频率）加权
- 用于Gensim中的数据准备，228
- 局限性，268
- 与相似度矩阵计算结合，145
- 停用词的TF-IDF，13
- 用于文本数据分析，21-23，27
    - 用于文本摘要，247，249，251
- 用于向量化，132-143，162，176，210，228，237，268，305

## TfidfTransformer，133

## TfidfVectorizer，23，134，141-142，146，210，262

## tfidf_summary函数，248

## 三维图，287

## 文档的时间演变和主题分布，226-227

## 执行时间，105，117-119，147，149，193，221，233，237，340

## 时间序列重采样，9

## 新闻文章时间戳，提取，76

## 标题，提取，72，77

## titleSimilarity函数，262

## Token对象，104，106

## 分词/令牌
- 用于指代消解，334
- 在数据准备中，101-103，228，277
- 定义，11，101
- 用于初始文本分析，11，14，17，27
- 在命名实体识别中，330，332
- 使用NLTK，101，102
- 标准化，120
- 使用预训练模型，311-314
- 建议，24，103，109
- 使用正则表达式，11，101-103
- 在spaCy语言处理中，101，104-115，330，334

## 主题建模
- 概述，207，240
- 随时间变化，226-227
- 聚类作为替代方案，236-240
- 一致性分数，计算与使用，229，231-234，240
- 使用Gensim进行数据准备，228
- 使用NMF进行文档主题建模，212-214
- Gensim库，228-236，240
- 层次狄利克雷过程，235-236
- LDA模型，219-222，223-223，230-233，240
- 使用Gensim的LDA，230
- NMF模型，211-215，218，223-223，229，231
- 使用Gensim的NMF，229
- 确定最优主题数，230，232-234
- SVD模型，215-218
- 使用联合国大会辩论数据，208-210
- 用例，208
- 可视化，215，221-222，226
- 使用词云展示和比较主题，222-223，237-240

## 用于文本摘要的主题表示，246-251

## tqdm库，14，119，317

## 训练-测试集划分，159-161，173，260，305

## 训练
- 训练数据，121，156-157，268，275-277，305，346，356
- 机器学习模型训练，156，161-163，280，306-307，326，356
- 深度学习模型训练，314-318
- 预训练模型训练，274-277
- 监督学习中的训练，156-157，303-307

## 迁移学习，272，308-310，319

## transform方法，226

## Transformers库，xvi，244，309-311，316，320

## 模型透明度，183，206

## 旅行论坛帖子，258-265

## 基于树的分类器，263

## 三元组，26

## 图数据库的三元组存储，325，326

## 用于数据提取的Tweepy，45，47-55

## tweet_mode=extended参数，49

## Twisted环境（Scrapy），85，86

## Twitter
- 概述，45-46
- 数据提取，47-55
- 搜索API，34，47-50
- 流式API，53-55
- 用户时间线，51-53

## 二维投影，285-287

## U

## UMAP算法，285-289

## 联合国大会辩论数据集，3，5-9，20，28-31，208-210

## 训练模型的欠拟合，173

## 通用词性标注集，110

## UNK令牌，203

## 使用Anchor处理未知分布，201-204，203

## Docker容器的非特权模式，377

## 无监督方法，227，236，240

## 上采样技术，169

## URI（统一资源标识符），324，341

## URL生成，58，61-62

## 下载HTML页面的URL，68-69

## URL提取，74，77

## 用例
- 特征维度，132，134，138，139，142
- 知识图谱，324
- 概述，xiv
- 模型复制，359，372
- 网站抓取，58，78
- 语义分析，267
- 文本数据情感分析，296，302，307，310，320
- 文本分类，151
- 文本数据提取，33-35，39，44-45，51-55
- 文本摘要，244，255，258，258，263，265
- 主题建模，208

## 用户生成内容（UGC），91

## V

## VADER词典，302

## 值分布，绘图，7-9

## 向量代数，270

## 词嵌入的向量维度，269

## 向量化器/向量化
- 词袋模型，129-132，267-268
- 构建蓝图，123-128
- 文档向量化，122，124-134，139
- 用于寻找句法相似性，143-149
- 用于文本分类，157，161-163，175-177，184，193，202
- 用于情感分析的文本数据向量化，304-307
- 使用TF-IDF加权，132-143，145，162，176，210，228，268，305
- 用于主题建模，207，210-214，229，235，237，240

## 向量，121

## vectors_gensim_para矩阵，229

## VERBOSE选项，102

## 小提琴图，8

## 数据可视化
- 随时间发展可视化，9
- 使用频率图，18
- 使用热力图，30-31，167
- 使用高亮文本，197，205
- 使用知识图谱，328，343，345，349-353，353
- 使用spaCy displacy模块，114，328，350
- 使用主题建模，215，221-222，226
- 使用词云，18-20，22，27，32，52，222-223，237-240
- 使用词嵌入，284-292

## 词汇表
- 枚举，123-125
- 特征维度，136-143
- 特征名称作为词汇表，129
- 过滤，140-143，228

## Vulture代码分析工具，375

## W

## wait_on_rate_limit参数，49

## Wayback Machine，70

## 弱监督学习，356

## 浏览器中的Web检查器，72，75

## 用于实体链接的Web服务，342

## 用于下载的wget工具，69

## Wikidata，324，341

## 维基百科文章，55，254，257，275-276，325

## wikipediaapi（Python），55

## Windows PowerShell，360

## 词云，18-20，22，27，32，52，222-223，237-240

## 用于语义分析的词嵌入
- 概述，267，292

## 词嵌入

- 类比推理，270，283
- 基本算法，269
- 数据准备，277-279，292
- 降维，284-287
- 结果评估，281-284
- 延伸阅读，293
- 使用Gensim，268，270，275-276，277，280，291，292
  - 在预训练模型上进行相似性查询，273-277
- 构建相似性树，289-292
- 使用TensorFlow Embedding Projector，288
- 训练选项，270-274
- 训练过程，280
- 用例与Reddit数据集，268，277
- 可视化，284-292
- 与文档嵌入的对比，268

## 词频分析

- 计数器，15-17
- 数据，118
- 频率图，18
- 频率热图，30-31
- 频率时间线，28-30
- 语境中的关键词，24-25
- n-gram，25-28
- 词云，18-20，22，27，32，222-223

## 词序列

- 词序列，25

## 词类型

- 限制词类型，140

## 词向量

- 在语义分析中，270，281，293
- 在文本分类中，202

## Word2Vec嵌入

- Word2Vec嵌入，270-274，278，280

## wordcloud模块（Python）

- wordcloud模块（Python），19

## 词语

- 定义，11
- 过滤，140-143，228
- 功能词与内容词，111
- 层级关系，291
- 识别重要词语，247
- 使用简单模式匹配，11
- 相关词语，148
- 移除常见词，140-143
- 停用词，12-13，20，26，109，111，136，210，277

## word_tokenize函数

- word_tokenize函数，102，300

## WSGI（Web服务网关接口）服务器

- WSGI（Web服务网关接口）服务器，374

## X

- X-Ratelimit头元素，41

## 关于作者

**延斯·阿尔布雷希特**是纽伦堡技术学院计算机科学系的全职教授。他的工作重点是数据管理和分析，尤其是文本方面。他拥有计算机科学博士学位。在2012年重返学术界之前，他在工业界担任顾问和数据架构师超过十年。他是多篇关于大数据管理和分析文章的作者。

**西达斯·拉马钱德兰**目前领导一个数据科学家团队，为消费品行业构建数据产品。他在电信、银行和营销行业拥有超过10年的软件工程和数据科学经验。西达斯还联合创立了WACAO，这是一个在WhatsApp上的智能个人助理，曾被Techcrunch报道。他拥有印度理工学院鲁尔基分校的工程学学士学位和印度管理学院科泽科德分校的工商管理硕士学位。西达斯热衷于通过技术解决实际问题，并喜欢在业余时间通过个人项目进行探索。

**克里斯蒂安·温克勒**是一名数据科学家和机器学习架构师。他拥有理论物理学博士学位，并在大规模数据和人工智能领域工作了20年，特别关注可扩展系统和用于大规模文本处理的智能算法。他是datanizing GmbH的创始人，会议演讲者，以及机器学习/文本分析文章的作者。

## 版权页

*《使用Python进行文本分析的蓝图》*封面上的动物是巴勒斯坦锯鳞蝰（*Echis coloratus*）。

这种毒蛇也被称为彩绘锯鳞蝰、彩绘地毯蝰和阿拉伯锯鳞蝰（以及其他名称），可以在中东和东北非部分地区找到。它是内盖夫和犹太沙漠岩石沙漠栖息地最常见的毒蛇，栖息地范围从海平面到海拔2500米以上。它有一个三角形的头，锈色的身体，背部有独特的锯齿状图案。它通常最大长度为75厘米，通过热信号来识别猎物进行捕食。O'Reilly封面上的许多动物都濒临灭绝；它们对世界都很重要。

封面插图由Jose Marzan绘制，基于Lydekker的《皇家自然史》中的一幅黑白版画。封面字体是Gilroy Semibold和Guardian Sans。文本字体是Adobe Minion Pro；标题字体是Adobe Myriad Condensed；代码字体是Dalton Maag的Ubuntu Mono。