

# AI 与数据科学实用指南：Python FastAPI 开发

> "《AI与数据科学实战API》是对数据科学社区的一项卓越贡献。请帮自己一个忙——将这本书加入你的数据科学书库，用于持续的专业发展，成为一名更优秀、更高效的数据科学家！"

亚历克斯·古特曼
《成为数据专家：如何思考、谈论和理解数据科学、统计学与机器学习》作者

> "随着API在数据科学和AI领域日益重要，这本书是获取实用见解的必备资源。对于任何希望创建有影响力的API的人来说，它都是一本无价的读物。"

詹姆斯·高夫，摩根士丹利杰出工程师，《精通API架构》作者

> "对于任何希望完善个人数据科学能力或更好地服务客户的公司来说，这都是必读之作。"

埃里克·伊格，卡罗莱纳黑豹队橄榄球分析副总裁，《使用Python和R进行橄榄球分析》作者

API技能对于AI和数据科学的成功至关重要，学习它们对新手和经验丰富的专业人士都具有价值。通过这本实用书籍，数据科学家和软件开发人员将获得使用Python编程语言以及FastAPI和Streamlit等流行框架开发和使用API的实践经验。

本书分为三个部分，帮助你从零开始构建API，将其集成到数据科学工作流中，并利用ChatGPT和LangChain等AI工具，使用大型语言模型（LLM）与API交互。最终，你将拥有一个由API驱动的项目组合，展示你在AI、机器学习和数据科学方面的技能。

- 学习设计专为数据科学应用定制的API
- 探索如何使用Python和FastAPI构建和部署API
- 了解如何将API集成到数据科学工作流中，以实现数据访问和可视化
- 训练机器学习模型并将其部署为API
- 使用生成式AI和LLM有效地与API交互

**瑞安·戴**是CSBS的高级数据科学家，也是一名参与FastAPI的开源开发者，拥有联邦政府云计算和API开发背景。


## 对《AI与数据科学实战API》的赞誉

《AI与数据科学实战API》是对数据科学社区的一项卓越贡献。戴提供了一个结构化的指南，涵盖了数据科学家常常学得太晚的核心主题：向用户交付解决方案。你将掌握API，但在此过程中，你还将为你的数据科学工具箱添加十几种新工具。

请帮自己一个忙——将这本书加入你的数据科学书库，用于持续的专业发展，成为一名更优秀、更高效的数据科学家！

——*亚历克斯·古特曼，《成为数据专家：如何思考、谈论和理解数据科学、统计学与机器学习》作者*

戴带领读者经历了一个全面而清晰的API构建路线图，并以一个极具时效性的行业（梦幻橄榄球）为例。对于任何希望完善个人数据科学能力或更好地服务客户的公司来说，这都是必读之作。

——*埃里克·伊格，卡罗莱纳黑豹队橄榄球分析副总裁*

随着API在数据科学和AI领域日益重要，这本书是获取实用见解的必备资源。它优先考虑理解你的消费者，这对于设计和构建出色的API至关重要。这本书充满了可操作的示例和专家指导。对于任何希望创建有影响力的API的人来说，它都是一本无价的读物。

——*詹姆斯·高夫，《精通API架构》作者*

> 这本书是数据科学家的绝佳资源，无论你是构建API还是通过API访问数据。它非常实用，读起来很有趣，并且对于任何想要提高软件工程技能的数据科学家都极其有用。

——凯瑟琳·纳尔逊，《数据科学家的软件工程》作者

> 瑞安为各级数据科学家提供了一份全面的指南，将深厚的技术专长与掌握API使用的实用策略相结合。

——克里斯·罗利，CSBS首席数据官和*数据基金会*董事会成员

> 《AI与数据科学实战API》避免了我在技术书籍中看到的最大错误：它提供了基于技术实际使用方式的实用课程。作者瑞安·戴通过来自体育数据的有趣示例，从多个角度剖析了一个API项目。数据科学领域的任何人都明智地将职业生涯建立在瑞安在本书中奠定的基础之上。

——亚当·杜万德，EveryDeveloper

> 瑞安通过来自梦幻体育的引人入胜的示例，出色地教你如何成为更好的API用户和创建者。

——理查德·埃里克森，数据科学家和O'Reilly作者，《使用Python和R进行橄榄球分析》

> 瑞安·戴的书是橄榄球分析专业人士的必备资源，无论是新手还是经验丰富的专家。本书为读者提供了构建和部署API的工具，这些API驱动着从球员表现建模到实时梦幻橄榄球应用的高级数据工作流。在瑞安的指导下，你将学会将API集成到你的分析工具箱中，并将你的见解提升到新的水平。

——阿米莉亚·普罗布斯特，Pro Football Focus数据科学家

> 如果你想提升API技能并理解它们对于构建有效AI应用的重要性，这本书提供了理论与实践练习的结合，助你达成目标。

——杰夫·弗雷德里克森，软件工程师

> 这本书是Python开发者的必备品，旨在利用最新的FastAPI技术构建强大而高效的API。通过清晰的解释和实际示例，它指导读者完成API创建和部署的每一步，使复杂主题变得易于理解和操作。

——梅根·西尔维，Silvey Solutions创始人兼数据科学顾问

> 《AI与数据科学实战API》是当今数据和IT专业人士的必读之作，旨在跟上我们这个不断发展的数据驱动世界的步伐。瑞安通过实际应用呈现复杂概念的能力，使读者能够轻松地将所学知识应用于实践、现实场景甚至工作中。强烈推荐给初学者和经验丰富的专业人士，你甚至可能在这个过程中学到一点梦幻橄榄球知识！

——理查德·布莱特，企业数据架构师


# 前言

要在人工智能领域取得成功，首先要精通 API。由于人工智能、机器学习和数据科学的飞速发展，精通 API 比以往任何时候都更有价值。

但学习如此广泛的技能令人望而生畏。该如何着手呢？你可以感到欣慰的是，你不必学习所有技能，当然也不必同时学习。通过动手实践，一次掌握一项技能。你学到的每一项技能都会让下一项变得更容易，就像搭积木一样。

## 为什么你应该阅读这本书？

如果你正在阅读这本书，你希望提升自己的技能。我发现最好的方法是通过动手编码。如果你公开你的代码，将其发布在公共仓库中，并通过博客分享你的创作，你就能将知识传递给他人。同时，你还将建立一个扎实的作品集，向雇主具体展示你的专业能力。

## 这本书适合谁

由于这本书涉及 API、人工智能和数据科学的交叉领域，它将对几类读者很有价值。

### 数据科学家

数据科学家经常使用 API，因此可能会认为在使用 API 方面没什么新东西可学。调用 API 不就是几行代码吗？确实，调用一次 REST API 是一项简单的任务，这无疑是它们如此普及的一个原因。但以一种健壮且有弹性的方式使用 API——并且不会给提供者带来问题——则需要更多的注意。

本书将教授一些你可能尚未学到的技术，例如：

- 开发和部署 API
- 创建软件开发工具包 (SDK) 和 API 客户端
- 创建和发布 Python 包到 PyPI
- 将机器学习模型发布为 API
- 创建 Streamlit 数据应用
- 创建 Airflow 数据管道
- 使用 LangChain 和 ChatGPT 创建生成式人工智能应用

### API 开发者和设计者

API 开发者和设计者可以学习如何为重要的新受众增强他们的 API。他们将了解数据科学家：他们的工作、执行的任务以及他们喜欢的 API 功能。他们还将了解生成式人工智能应用：它们如何调用 API 以及它们在 API 中需要什么功能。

动手实践的例子将教授各种新技能：

- 使用 FastAPI、SQLAlchemy 和 Pydantic 创建 Python API
- 使用 Docker 容器化 API
- 将 API 部署到云主机
- 创建 Python SDK 并发布到 PyPI
- 使用 LangChain 和 ChatGPT 创建生成式人工智能应用

### 求职者和转行者

上述技能在市场上很有价值，因此学习它们可以帮助你在数据科学或软件开发领域找到第一份工作或新的职位。本书围绕构建作品集项目来组织，这将为你提供具体的目标和工作的有形证据。

### 创建作品集项目

在完成本书的过程中，你将创建三个作品集项目，你可以将它们发布在 GitHub 仓库中，以展示你所做的工作。表 P-1 解释了你将用作项目基础的项目目的和源仓库。

表 P-1. 本章使用的新工具或服务

| 项目 | 目的 |
|---|---|
| 第一部分作品集项目 | 创建 Python API 和 SDK |
| 第二部分作品集项目 | 使用 Streamlit、Airflow 和 Jupyter Notebooks 创建数据科学应用 |
| 第三部分作品集项目 | 使用 scikit-learn、ONNX、LangChain 和 ChatGPT 创建机器学习 API 和生成式人工智能应用 |

当你完成你的项目时，请通过 ryan@handsonapibook.com 或 LinkedIn 联系我，让我知道，这样我就可以与你一起庆祝你的成就。我期待着看到你构建的东西。

## 使用本书

我建议你不要从头到尾阅读这本书，而是选择你想学习的技能，然后开始学习教授该技能的章节。你可以通过以下方式快速完成：

1. 决定你是想从创建 API（第一部分）、将 API 与数据科学结合使用（第二部分），还是将 API 与人工智能结合使用（第三部分）开始。
2. 按照该部分介绍章节中的说明克隆 GitHub 仓库并启动 Codespace。
3. 按照相关章节的说明运行代码。

如果我做得好，每一章都可以独立存在。在你学会一项技能后，环顾四周，找到另一项你想学习的技能，并做同样的事情。本书中的技能就像积木：你学到的每一块都为你更深入地理解其他部分做好了准备。所有这些加在一起，让你对数据科学和人工智能中的 API 有了相当扎实的理解。

## 本书不是什么

本书不向初学者教授 Python 语法。如果你具备 Python 基础知识，你将从编码示例中获益最多。尽管你可能可以通过遵循每章中的步骤让代码运行起来，但我建议你从 O'Reilly 出版的优秀 Python 入门书籍之一开始，例如 Bill Lubanovic 所著的 *《Python 入门，第 3 版》*。

本书还假设你对在 Linux 或 Unix 中使用命令行终端有基本的了解。你不需要成为 Linux 管理员，但你应该熟悉作为开发者在终端中运行命令。（所有步骤都有解释，但当你遇到问题时，如果没有一些该环境的背景知识，你可能会感到沮丧。）

本书介绍了几个有用的 Python 框架，如 FastAPI、Pydantic、Streamlit、Airflow 和 LangChain。然而，它没有涉及在*生产*环境中运行它们所必需的详细主题，如安全性、性能和基础设施。我希望你会喜欢本书中的项目，并继续使用我在每章末尾提到的参考资料进行学习。

请记住，本书中的服务和工具变化很快，因此根据你阅读的时间，某些步骤和图表可能看起来有些不同。

## 为什么选择梦幻橄榄球？

> 如果你坐下来对人们痴迷于细节的爱好进行排名，梦幻体育和软件开发都会名列前茅。当你将这些爱好结合起来时，可能性是无穷无尽的！
> ——Joey Greco，Leeger stats 应用的创建者

本书中的作品集项目围绕一个虚构的梦幻体育联盟托管网站：SportsWorldCentral.com 的故事展开。通过你的项目，你将为数据驱动的用户设计和构建 API，然后转换角色，使用你创建的 API 构建数据科学和生成式人工智能应用。

正如 Joey Greco 雄辩地所说，梦幻体育是这个场景的自然选择。（你将在本书后面听到更多他的声音。）梦幻体育是数据科学家的天然游乐场，梦幻网站使用了大量的 API。多年来，作为一个专注（或沉迷）的梦幻经理，我花了很多时间深入研究这两者。梦幻经理也是梦幻网站提供的任何预测或规范分析功能的快速采用者。（如果你怀疑这一点，你还没见过一个经理签下两个自由球员并进行三次阵容调整，将他们的获胜概率从 45% 提高到 53%。）

梦幻体育是一种有趣的方式，可以深入探索人工智能、数据科学和 API 之间的交叉领域。当你在本书中编码时，我希望你和我写作时一样开心。

## 获取更多关于API、AI和数据科学的技巧

本书内容将为这些主题奠定坚实的基础，我希望它能激发你进一步学习的兴趣。要获取更多相关技巧，你可以访问 https://handsonapibook.com 订阅我的通讯。

## 本书使用的约定

本书使用以下排版约定：

*斜体*
表示新术语、URL、电子邮件地址、文件名和文件扩展名。

等宽字体
用于程序清单，以及在段落中引用程序元素，如变量或函数名、数据库、数据类型、环境变量、语句和关键字。

**等宽粗体**
显示用户应原样输入的命令或其他文本。

*等宽斜体*
显示应替换为用户提供的值或由上下文确定的值的文本。

![](img/d6005007b5f5096c0499d13687af8e91_22_0.png)

此元素表示提示或建议。

![](img/d6005007b5f5096c0499d13687af8e91_22_1.png)

此元素表示一般说明。

![](img/d6005007b5f5096c0499d13687af8e91_22_2.png)

此元素表示警告或注意事项。

## 使用代码示例

补充材料（代码示例、练习等）可在三个仓库中下载，每个部分一个：

- 第一部分：https://github.com/handsonapibook/api-book-part-one
- 第二部分：https://github.com/handsonapibook/api-book-part-two
- 第三部分：https://github.com/handsonapibook/api-book-part-three

如果你在使用代码示例时遇到技术问题或问题，请发送电子邮件至 support@oreilly.com。

本书旨在帮助你完成工作。如果本书提供了示例代码，你可以在你的程序和文档中使用它。除非你复制了大部分代码，否则你不需要联系我们获取许可。例如，编写一个使用本书中多个代码块的程序不需要许可。销售或分发O'Reilly书籍中的示例则需要许可。通过引用本书和引用示例代码来回答问题不需要许可。将本书中大量的示例代码纳入你的产品文档则需要许可。

我们感谢，但通常不要求署名。署名通常包括书名、作者、出版商和ISBN。例如：“*Hands-On APIs for AI and Data Science* by Ryan Day (O'Reilly). Copyright 2025 Ryan Day, 978-1-098-16441-6.”

如果你觉得你对代码示例的使用超出了合理使用或上述许可的范围，请随时通过 permissions@oreilly.com 联系我们。

## O'Reilly在线学习

![](img/d6005007b5f5096c0499d13687af8e91_23_0.png)

40多年来，*O'Reilly Media* 一直提供技术和商业培训、知识和见解，以帮助公司取得成功。

我们独特的专家和创新者网络通过书籍、文章和我们的在线学习平台分享他们的知识和专业知识。O'Reilly的在线学习平台为你提供按需访问的实时培训课程、深入的学习路径、交互式编码环境，以及来自O'Reilly和200多家其他出版商的大量文本和视频。更多信息，请访问 https://oreilly.com。

## 如何联系我们

请将有关本书的评论和问题寄给出版商：

O’Reilly Media, Inc.
1005 Gravenstein Highway North
Sebastopol, CA 95472
800-889-8969 (in the United States or Canada)
707-827-7019 (international or local)
707-829-0104 (fax)
support@oreilly.com
https://oreilly.com/about/contact.html

我们为本书设有一个网页，其中列出了勘误、示例和任何其他信息。你可以通过 https://oreil.ly/hands-on-api 访问此页面。

有关我们书籍和课程的新闻和信息，请访问 https://oreilly.com。

在LinkedIn上找到我们：https://linkedin.com/company/oreilly-media

在YouTube上观看我们：https://youtube.com/oreillymedia

## 致谢

我肯定会遗漏一些人，但非常感谢过去一年在文章、通讯和演讲中与这些内容互动的所有人。你们的反馈使内容变得更好，你们的鼓励和兴趣让我坚持下去。特别感谢 Data Science KC 和 Data Community DC 的所有反馈。

我非常感谢 O’Reilly 团队指导我完成本书的写作过程。非常感谢整个编辑团队。特别感谢收购编辑 Michelle Smith 和开发编辑 Corbin Collins，感谢你们相信这本书并让我走到终点。感谢 Chris Faucher、Aleeya Rahman 和 Tove Innis 对写作过程的专业处理。

我为本书采访专家时非常开心，他们的许多故事都包含在各章节中。感谢 Joey Greco、Kyle Borgognoni、Zan Markhan、Alexandre Airvault、Francisco Goitia、Simon Yu、Robin Linacre、Bill Doerrfield、Samuel Colvin、Frank Kilcommins、Kade Halabuza 和 Jim Higginbotham 分享你们的专业知识和对技术与数据的热情。感谢 Keith McCormick，他向我展示了数据科学中的机遇。

非常感谢我的技术审阅者：Richard Bright、Richard Erickson、Jeff Fredrickson、Amelia Probst 和 Megan Silvey。你们让我避免了许多尴尬的错误，你们的专业知识帮助使本书更加准确和有价值。特别感谢 Richard Erickson，除了担任积极的技术审阅者外，他还指导我完成了图书提案和出版过程。

感谢 Kris Rowley、Ngoc Vu 和 CSBS 的所有员工，他们为我感到兴奋并鼓励我写这本书。

最重要的是，我感谢上帝赐予我的祝福和机会，从教我清晰思考的父母开始。感谢我的妻子 Allison，她从始至终都是我坚定的鼓励者。感谢我所有的家人给予我的爱和支持。Ethan、Myles、Sam、Cara、Gabby 和 Gabe，我爱你们所有人。

# 第一部分

## 为数据科学构建API

本书的第一部分将通过示例项目，逐步指导你使用 Python 和 FastAPI 构建 API 并将其部署到云端：

- 在第1章，你将通过了解用户需求并选择用例来开始你的作品集项目。
- 在第2章，你将选择一个API架构，并开始创建一个API以满足数据科学家的需求。
- 在第3章，你将使用 SQLite 创建数据库，使用 SQLAlchemy 创建 Python 代码来读取数据库，并使用 Pytest 进行单元测试。
- 在第4章，你将创建 FastAPI 代码来使用这些数据，并将其发布为 REST API。
- 在第5章，你将使用 FastAPI 的内置功能为你的 API 编写文档。
- 在第6章，你将使用 Render 和 Amazon Web Services (AWS) 将你的 API 部署到云端。
- 在第7章，你将创建一个软件开发工具包 (SDK)，使你的 API 更易于 Python 开发者使用。

# 第1章

## 创建数据科学家喜爱的API

应用程序编程接口 (API) 对数据科学家很重要。但 API 设计者和开发者多久会考虑一次数据科学家的需求？数据科学家经常使用 API 作为其工作的数据源。他们有一些与软件开发者或其他消费者不同的需求。如果 API 提供者想让数据科学家满意，最好满足这些需求。

### 数据科学家如何使用API？

*Anaconda 数据科学状况报告* 发现，数据科学家大部分时间花在三项主要活动上：准备或清理数据 (38%)；创建报告、演示文稿或数据可视化 (29%)；以及选择、训练和部署模型 (27%)。本书展示了数据科学家如何使用 API 来完成这些任务。

*准备或清理数据* 通常发生在数据科学家对新数据集进行 *探索性数据分析 (EDA)* 时，通过分析其内容、格式和模式。其他时候，这项工作是计划好的 *数据管道* 的一部分，数据管道是一系列软件任务，从多个数据源提取数据，并重新格式化或删除数据中的错误，以便在下游的可视化、报告或模型中使用。*数据工程师* 是专门从事这些任务的人员的另一个职位名称。*第9章* 将演示在探索性数据分析中使用 API。*第10章* 将演示在数据管道中使用 API。

*创建报告和可视化* 是重要的活动，用于展示从数据中获得的见解，并以使组织能够监控其运营或做出更好决策的方式呈现数据。这些也被称为 *分析*。数据科学家调用 API 为各种分析产品提供数据。*数据分析师* 是专门从事这些任务的人员的另一个职位名称。*第9章*将展示数据科学家如何在Jupyter Notebooks中使用Python创建可视化图表，而第11章将展示如何使用Python和Streamlit将交互式可视化部署到应用程序中。

训练和部署数据科学模型是使用机器学习或其他数学技术进行预测、将数据聚类成组、执行自然语言处理以及完成各种其他任务的活动。这里对API的使用可以分为两类：API消费者和API生产者。作为消费者，数据科学家将API用作其模型的输入源，并调用机器学习API来执行任务。作为生产者，他们将自己的模型部署为API供他人使用。机器学习工程师是专门从事模型部署的另一个职位名称，第13章将演示如何使用FastAPI和Python部署机器学习模型。

![](img/d6005007b5f5096c0499d13687af8e91_29_0.png)

应用程序编程接口（API）在计算机编程中是一个具有多种含义的术语。本书将重点关注Web API，这些是你可以使用HTTP调用以检索数据或执行命令的软件程序。API生产者为其网络内的内部消费者或互联网上的外部消费者开发和托管API。API消费者向API发送请求。API接收此请求并返回响应。这就是API通信。

### 数据科学家使用什么工具？

数据科学家使用一系列商业和开源软件工具来执行他们的工作，以及商业云平台。根据《数据科学状况》报告，数据科学家最常用的编程语言是Python（58%的人总是或经常使用它）和SQL（42%的人总是或经常使用它）。R语言在这项调查中排名不高，但根据我的经验，许多数据科学家都在使用它。R在足球分析领域很受欢迎，这要归功于nflverse数据集合和R包。本书中的程序代码将同时使用Python和SQL。

对于开发环境，数据科学家通常习惯于使用命令行工具（例如Linux的Bash shell或Windows的PowerShell）。他们使用集成开发环境（IDE），如Visual Studio Code（VS Code）、PyCharm或RStudio。数据科学家还使用笔记本环境，这是一种独特的交互式编程环境，允许将Markdown描述与程序代码和命令输出交织在一起。

数据科学家使用各种工具来维护独立的开发环境，例如venv和conda库。Docker是打包环境和部署应用程序的重要工具。开发容器（Dev containers）建立在Docker之上，提供具有嵌入式IDE的全功能虚拟环境——GitHub Codespaces就是你将在本书中使用的一个例子。

### 为数据科学家设计API

既然你对数据科学家执行的任务和他们喜欢使用的工具有了一些了解，这里有一些设计他们会喜欢的API的技巧。本节将重点关注Python，但许多技巧也适用于R语言：

*你的API应始终以JSON格式返回数据。*
你的API端点应以JSON格式返回数据，而不是XML。Python生态系统对JSON有强大的支持，JSON是一种轻量级的数据格式，支持层次结构且人类可读。JSON可以转换为列表和字典，这是Python的基本数据结构。大多数Web API已经将JSON作为标准返回，所以这并不太难。

*你应该提供一个SDK来使用该API。*
虽然Python可以直接在代码中调用API，但数据科学家习惯于使用pip和conda等命令安装Python库。发布一个Python库将使数据科学家的生活更轻松，并允许你以API被调用的方式强制执行良好的编码实践。

*你应该在数据中提供标准的外部标识符。*
数据科学家经常在他们的可视化和数据管道中组合来自多个来源的数据。如果你提供行业标准的标识符，将使数据科学家更容易连接数据源。

*你的数据应符合数据类型定义。*
数据科学家使用API数据进行计算和创建模型，因此数据类型的有效性很重要。API中的无效字符可能在网页上显示正常，但数字字段中的无效数字可能会使记录无法用于数据科学任务。因此，从API返回的数据必须符合其定义，例如OpenAPI规范（OAS）文件。

*你应该提供批量下载的方法。*
当数据科学家分析新数据集或训练机器学习模型时，他们通常会检查完整内容。因为完整数据集可能相当大，进行API调用可能会给API和数据科学家的本地环境带来资源压力。超时和内存溢出会导致挫折和延迟。如果API提供者提供批量下载功能，这将简化此分析。当数据科学家执行新数据管道的初始全量加载时，批量下载也很有用。对数据科学家有用的数据格式包括*逗号分隔值*（CSV）和[Apache Parquet](https://parquet.apache.org/)。

你的API应支持按最后更改日期进行查询。
在数据科学家执行数据管道的初始全量加载后，他们希望处理定期更新。典型的数据管道计划是每天运行一个重复作业来处理*增量*，即已更改的记录。如果API提供最后更改日期查询参数，这允许数据管道检索任何新记录或更新记录。

### 介绍你的第一部分项目作品集

在构建你的第一部分项目作品集时，你将解决所有这些设计技巧，该作品集展示了你开发API和SDK的能力。其中许多问题会由你选择的工具自动解决，少数问题你将自己编写自定义代码。

以下是你即将开展的工作概述：

- **第1章：** 了解你的用户并选择合适的API
- **第2章：** 选择你的API架构并设置开发环境
- **第3章：** 创建你的数据库
- **第4章：** 开发FastAPI代码
- **第5章：** 记录你的API
- **第6章：** 将你的API部署到云端
- **第7章：** 为你的API创建SDK

你将在每一章中遵循一个现实的场景，每一步都建立在前一步的基础上。现在是时候深入这个场景了，它来自一个我非常熟悉的行业：梦幻体育。

### 每个API都有一个故事

每个API都有一个故事和构建它的原因。有些API的故事直接来自电影*梦幻之地*：“如果你建造它，他们就会来。”一家公司在没有对潜在用户进行任何研究的情况下构建了一个API——有时客户会来，而其他时候API则被闲置和遗忘。相比之下，成功的API满足了真实消费者的需求。你将在本书中构建的API就是这种情况。

### 认识你的公司：SportsWorldCentral

你是一名软件开发人员，为一家名为SportsWorldCentral（简称SWC）的网站工作。SWC提供体育新闻，还托管梦幻游戏，如梦幻足球和梦幻足球。SWC的客户是体育迷，他们与朋友组成联盟，并将现实世界的球员选入他们的球队。他们观看现实世界的游戏或比赛，当他们球队中的球员表现出色时，他们的梦幻球队就会得分。SWC帮助所有这些老板跟踪他们的球队，并在每周梦幻经理获胜或失利时提供实时得分更新。

SWC的梦幻足球网站包含整个梦幻足球联盟的信息，如图1-1所示。

![](img/d6005007b5f5096c0499d13687af8e91_32_0.png)

该网站还包含大量关于单个梦幻球队的详细信息，如图1-2所示。

### API 视角：Kyle Borgognoni 谈梦幻橄榄球 API

Kyle Borgognoni 是 *The Fantasy Footballers 梦幻建议网站* 及播客的主编，该网站曾多次获得梦幻行业在受欢迎程度和准确性方面的奖项。Kyle 也是 *Fantasy Footballers Dynasty 播客* 的主持人和网站撰稿人。

*你们网站提供什么类型的建议内容？*

我们提供通用的梦幻统计数据，如梦幻得分、目标接球、码数和红区数据；高级梦幻统计，如路线、每次路线跑动的目标接球数和效率指标；以及基于表现的统计，如一致性评分、职业生涯表现和赛程强度。我们还提供终极选秀工具包，其中包含 NFL 每位球员的预测和数据线；王朝通行证，包含大学表现档案和 NFL 选秀联合试训的指标；以及每日梦幻通行证。

*你们如何收集提供产品所需的所有数据？*

我们从数据经纪人和合作伙伴（如 SportsData）获取大量信息。我们还使用来自 Sleeper 和 Yahoo! 等网站的 API。对于播客，这是数据抓取和我构建的无数工作表的结合。

*为建议网站提供 API 使用对联盟托管网站有何好处？*

以 Sleeper 为例，他们提供 API 是因为这有助于他们的平台。通过他们的数据，人们可以构建有用的工具，并围绕他们的服务创建一个生态系统，为用户提供免费的额外价值。如果用户来到我们的平台，并且可以轻松导入他们的 Sleeper 球队、查看 Sleeper ADP 或其他内容，他们更有可能使用 Sleeper 来托管他们的梦幻联盟。这就是为什么他们通过易于使用的 API 免费提供其专有数据。这对我们很有价值，因为我们的业务是向用户销售这些工具。

### SWC 需要一个 API

管理 SWC 网站的网络团队发现，梦幻橄榄球网页的流量中有很大一部分来自 *网络爬虫*，这些是读取网站并从中提取数据的计算机程序。精明的 SWC 产品负责人没有将此视为问题，而是将其视为潜在市场的指标：人们希望使用 SWC 梦幻橄榄球数据。

产品负责人联系公司内部，以确定是否收到其他数据访问或数据共享请求。帮助台发现数十个客户支持工单询问为什么许多建议网站无法从 SWC 导入他们的联盟数据——这表明需要与这些网站共享数据。其他客户工单来自数据科学家和其他精通数据的用户，他们请求直接访问网站上的橄榄球数据，以便创建自定义仪表板和指标。

独立移动应用开发者也提出，如果提供 API，他们将开发移动应用，在移动应用商店中为 SWC 用户服务。产品负责人决定 API 有潜力扩大公司的覆盖范围并发展业务。问题是：SWC 应该创建什么类型的 API？

#### 需要 API 的迹象

以下是组织可能决定创建 API 的一些原因：

- 它希望将核心产品或服务的覆盖范围扩展到更广泛的受众，例如增值产品或附加平台。
- 它拥有现有应用程序或系统，可供合作伙伴访问。例如，拥有医疗计费平台的公司可能会创建 API，允许医疗办公室和医院提交发票。
- 人们通过网络爬虫或逆向工程网站 API 访问其网站，这表明对 API 的需求。
- 它拥有有价值的数据、分析或指标，可提供给公众或合作伙伴。
- 它已创建统计或机器学习模型以供共享。
- 它已开发生成式 AI 模型，以与应用程序构建者共享。

### 选择第一个 API 产品

SportsWorldCentral 产品团队通过联系提交帮助台工单和请求功能的个人，进行额外的用户研究。他们还向梦幻客户发送调查，并联系前五名梦幻建议网站。他们查看在线留言板并仔细搜索社交媒体，寻找与他们网站相关的投诉或评论。然后，他们对其他梦幻联盟托管商进行一些竞争分析，以查看他们提供哪些 API。

### 识别潜在用户

根据你的研究，你将重点缩小到几个用户。你的梦幻经理客户没有要求 API，但他们想要 API 将带来的东西。他们希望将他们的球队导入梦幻建议网站，以便获得管理球队的建议。建议网站提供商希望将 SWC 联盟导入他们的网站，以便 SWC 经理订阅他们的服务。数据科学用户希望使用网站数据结合其他公共来源创建分析仪表板、图表和模型。移动应用开发者希望在移动应用商店中创建应用，以帮助 SWC 经理管理他们的球队。生成式 AI 开发者也希望创建聊天机器人和其他应用程序，这些应用程序可以读取当前的 SWC 数据并为经理提供建议。

表 1-1 总结了这些用户及其试图执行的任务和他们的 *痛点*，即他们在尝试执行该任务时遇到的问题。

*表 1-1. 你的 API 的潜在消费者*

| 用户类型 | 主要任务 | 痛点 |
| :--- | :--- | :--- |
| 当前 SWC 球队经理 | 在梦幻建议网站中查看球队和联盟 | 建议网站不支持 SWC 联盟托管，且没有可用的移动应用。 |
| 建议网站提供商 | 提供支持尽可能多联盟托管的建议和创建分析产品。API 是首选方法。 | 无法通过 API 或任何其他方法访问 SWC 数据。 |
| 数据科学用户 | 创建分析产品 | 他们无法可靠地访问 SWC 数据。 |
| 移动应用开发者 | 使用 SWC 数据创建第三方应用 | SWC 不可供移动应用使用。 |
| 生成式 AI 开发者 | 使用 SWC 数据创建聊天代理和 LLM 应用 | 无法轻松访问当前的 SWC 数据。 |

尽管看到这么多潜在的 API 用户令人兴奋，但 SWC 产品经理需要选择要创建的第一个 API。你与产品经理合作，确定哪些 API 可以满足这些用户的需求，支持它们需要哪些数据，以及对现有网站需要进行哪些更改。有了这些信息，产品经理应用设计思维中的一种方法，即使用以下三个标准评估潜在产品：

- *用户期望性*：你的用户想要这个产品。
- *技术可行性*：你的技术环境和团队可以创建它。
- *经济可行性*：你预计它值得投资。

### 创建用户故事

应用这些标准后，他们确定了可以使用现有数据满足的用户需求，而无需对网站进行重大更改。为了确保他们理解将要构建的内容，他们创建了 *用户故事*，这是从最终用户角度编写的关于功能或产品的非正式描述。用户故事的常见模板如下：

- 作为一名（*用户类型*）
- 我想要（*目标或意图*）
- 以便（*动机或好处*）

SWC 产品经理创建了以下用户故事，以记录他们了解到的用户需求：

### 扩展你的项目组合

除了 SportsWorldCentral 项目组合，你可能还想在学习本书的过程中，运用类似技术在另一个业务领域构建一个自定义的项目组合。这是一个绝佳的方式，可以将你所学应用到你熟悉或感兴趣的数据源上。在每一章中，我都会建议一些方法，让你能将所学技术应用于另一个独特的、属于你自己的项目组合。

以下是你如何基于本章内容扩展你的项目：

-   识别另一个能从 API 中受益的业务或市场。进行在线调研，以了解潜在的 API 消费者。使用用户故事模板记录用户类型、主要任务和用户痛点。
-   替代方案：研究并使用来自其他正式技术（如设计思维、精益创业或 APIOps 周期）的工具来记录你的用户。

当你继续学习第一部分的其余内容时，你可以运用所学的 API 开发技术，基于这些用户故事创建自定义 API。

### 附加资源

要了解更多关于 API 产品管理的知识，我推荐 Daniel Jacobson、Greg Brail 和 Dan Woods 所著的《*APIs: A Strategy Guide*》（O'Reilly, 2011），以及 Mehdi Medjaoui、Erik Wilde、Ronnie Mitra 和 Mike Amundsen 所著的《*Continuous API Management, 2nd Edition*》（O'Reilly, 2021）。

要了解更多关于设计思维和以人为本的设计，请阅读 [IDEO 以人为本设计领域指南](https://www.designkit.org/resources/field-guide-to-human-centered-design)。

### 总结

你在第一章中完成了许多工作，而乐趣才刚刚开始。让我们回顾一下你目前所学的内容：

-   你了解了数据科学家执行的任务以及他们使用的工具。
-   你学习了如何设计一个数据科学家会喜爱的 API。
-   你识别了几个潜在的消费者，并找到了两个你现在就能帮助的对象：数据科学用户和建议网站。
-   你聚焦于用户期望度、技术可行性和经济可行性，选择了三个用户故事来开始你的 API 开发。

在[第 2 章](https://www.oreilly.com/library/view/designing-apis-for/9781492091318/ch02.html)中，你将开始创建一个 API，以满足你在本章中识别出的需求。当然，这将是一个数据科学家和 AI 都会喜爱的 API。

# 第 2 章
选择你的 API 架构

> 幸福的城镇是那些拥有建筑的城镇。
—勒·柯布西耶，《*走向新建筑*》（Dover Publications, 1965）

在第 1 章中，你通过理解用户需求并选择用例来满足这些需求，开始了你的项目组合。这项初步工作对于确保你构建出满足真实客户需求的正确产品至关重要。在本章中，你将开始开发用于构建你的第一个 API 的架构。

## API 架构风格

最重要的决策之一是选择你将使用的 API 架构风格。由于你采用的是以消费者为中心的设计流程，那么你的首要目标之一自然是使用一种被潜在消费者广泛支持和理解的风格。Postman 2023 年 API 现状报告发现，以下六种 API 架构风格位居前列：

-   REST：86%
-   Webhooks：36%
-   GraphQL：29%
-   简单对象访问协议（SOAP）：26%
-   WebSockets：25%
-   gRPC：11%

调查中发现的 REST 的压倒性流行度，与你探索大多数公共 API 时的体验是一致的。REST 是目前 API 使用的典型风格。举一个与你项目相关的例子，我找到的所有用于现实世界梦幻橄榄球联盟的主机 API 都使用 REST。

还有其他几种 API 架构风格值得回顾，因为它们在数据科学和 AI 相关场景中同样有意义。让我们更仔细地看看 REST、GraphQL 和 gRPC。

### 表述性状态转移（REST）

REST 由 Roy Fielding 的博士论文《*架构风格与基于网络的软件架构设计*》正式定义。在实践中，你会发现并非所有 REST 风格的 API 都完全符合此格式定义。

这种架构风格的一个有用实现有时被称为 *Pragmatic REST* 或 *RESTful*。以下是正式定义和一些务实实践的混合：

-   API 提供者在单独的地址（例如，/customers、/products 等）上提供资源。消费者使用标准 HTTP 动词向这些资源发出请求。生产者提供响应。这是客户端/服务器模型。
-   响应由生产者定义。响应的标准结构对每个消费者都是相同的。
-   REST 响应通常是 JSON 格式，有时是 XML 格式，两者都是标准的基于文本的数据传输格式。
-   交互是无状态的，这意味着每条往返消息都是独立的。因此，在包含多个请求和响应的对话中，每个请求都必须提供来自先前响应的信息或*上下文*。例如，消费者可能先检索玩家列表，然后提供一个玩家的 ID 以请求更多详细信息。
-   越来越多的 REST API 由 OpenAPI 规范文件定义，尽管多年来也使用过各种其他选项。
-   使用 API 版本是最佳实践，可以保护现有消费者免受变更影响。

### 图查询语言（GraphQL）

GraphQL 既是一种用于 API 的查询语言，也是一种查询运行时引擎。GraphQL 由 Facebook 开发，并于 2015 年开源。以下是 GraphQL API 的一些属性，并与 REST 进行了比较：

-   通信使用客户端/服务器模型（类似 RESTful API）。
-   通信是无状态的（类似 RESTful API）。
-   响应通常是 JSON 格式（类似 RESTful API）。
-   消费者不是仅使用 HTTP 动词，而是使用 GraphQL 查询语言。
-   消费者可以指定响应的内容以及查询选项。（在 REST 中，生产者定义响应内容。）
-   生产者在单个地址（例如，/graphql）上提供 API，消费者通过 HTTP POST 动词向其传递查询。
-   不推荐版本控制，因为消费者定义了他们请求的内容。

GraphQL 相对于 RESTful API 的一个巨大优势是，消费者获取所需信息所需的 API 调用更少。这减少了网络流量。

### gRPC

与 GraphQL 类似，gRPC 由一家商业公司（Google）开发，并于 2015 年开源。gRPC 是为微服务之间非常快速、高效的通信而开发的。gRPC 通常用于与 REST 不同的问题集，并且有许多不同之处：

-   gRPC 不是共享资源，而是提供远程过程调用，这更像传统的代码函数。
-   gRPC 不局限于无状态的请求-响应模式，它可以用于连续流式传输。
-   gRPC 不返回基于文本的格式（如 JSON）的数据，而是使用协议缓冲区，这是一种比 JSON 或 XML 更小、更快的数据序列化格式。
-   gRPC 不使用 OpenAPI 规范文件，而是在 .proto 文件中使用协议缓冲区作为规范。

gRPC 不太可能是你将在项目组合中创建的 API 的候选者。然而，在讨论与数据科学相关的 API 架构风格时，值得一提，原因有一个：大语言模型（LLM）。这些机器学习模型是Gemini和ChatGPT等生成式AI服务背后的引擎。这些是非常庞大的模型，需要尽可能高的性能，在某些情况下它们会使用gRPC来实现这一点。

### 你的选择：REST

对于你公司的需求，REST是合适的选择。它是行业标准，适合为你确定的用户故事提供基于资源的API。它还受到广泛技术的支持，因此你的客户在使用RESTful API时应该不会遇到任何问题。

GraphQL对于查询你足球数据的用户来说也是一个不错的选择，你应该在未来关注它。但你可以等到用户提出要求时再考虑。

在深入探讨API的Python编码之前，让我们先讨论一下本书将如何使用几个关键术语。在本书中，我们将*RESTful API*视为一组与同一数据源相关的端点。从这个角度来看，你的SWC网站将从一个单一的API开始：SWC梦幻足球API。

*API版本*是一组在一段时间内保持一致的端点，以便消费者可以依赖它们。

*API端点*（也称为*操作*）是两个基本构建块的组合：一个HTTP动词和一个URL路径。

这些术语的整体结构是：

```
api
  └─ version
       └─ endpoint
```

让我们看几个使用通用Acme小部件公司的例子（表2-1）。我们将假设该公司的API位于`https://api.acme.com`子域下。

*表2-1. Acme API版本1中的示例端点*

| 端点描述 | HTTP动词 | URL | 消息体 |
|---|---|---|---|
| 读取产品列表 | GET | api.acme.com/v1/products/ | 空 |
| 读取单个产品 | GET | api.acme.com/v1/products/{product_id}/ | 空 |
| 创建新产品 | POST | api.acme.com/v1/products/ | 包含新产品 |
| 更新现有产品 | PUT | api.acme.com/v1/products/{product_id}/ | 包含更新后的产品 |
| 删除现有产品 | DELETE | api.acme.com/v1/products/{product_id}/ | 变化 |

你可以看到URL在多个端点中被重用。例如，读取产品列表端点使用URL `api.acme.com/v1/products` 和GET动词。GET动词读取产品记录。创建新产品端点使用相同的URL，但使用POST动词。POST创建一条新记录。

但是，通过将HTTP动词与URL组合，当调用此资源时会执行特定的操作。这种HTTP动词加URL的组合只能使用一次。对于你的作品集项目，你将开发一组端点来满足你选择的用户案例。

> 有关所有HTTP动词的更多信息，请参见第167页的“HTTP基础”。

## 技术架构

SWC联盟主机网站是一个使用关系数据库的Web应用程序。梦幻经理通过他们的Web浏览器访问该网站。尽管托管这个大型网站需要大量的技术，但图2-1是当前状态应用程序架构的高级视图。

![](img/d6005007b5f5096c0499d13687af8e91_44_0.png)

此架构中包含以下组件：

- **梦幻经理**
  Sportsworldcentral.com的当前Web用户
- **Web应用程序**
  现有的联盟主机网站（假设你的项目中已存在）
- **网站数据库**
  用于Web应用程序的关系数据库（假设你的项目中已存在并包含数据）

在决定API的架构时，有许多选择。当Web应用程序已经存在时，一个选项是将API创建为Web应用程序的一部分。许多Web应用程序在其设计中使用API，因此在这些情况下这可能是最简单的途径。另一个选项是将API创建为单独的应用程序，但允许API直接从网站数据库读取。这样做的优点是API的数据将始终与Web应用程序保持同步，但如果对API发出大量请求，可能会减慢Web应用程序的速度。

你将把API创建为单独的应用程序，并从*只读副本数据库*中提取API的数据。这是网站数据库的只读副本，它从网站数据库接收快速更新，但在物理上是分开的，因此API流量不会影响网站的性能。由于你的API将是只读的，只读副本是一个不错的选择。

图2-2显示了你将实现的未来状态应用程序架构。

![](img/d6005007b5f5096c0499d13687af8e91_45_0.png)

图2-2. 未来状态应用程序架构

这些是你项目的新组件：

- *梦幻建议网站*
  将把你的联盟数据导入他们的建议网站。
- *数据科学用户*
  将调用你的API来创建他们的分析产品。
- *只读副本数据库*
  你将创建的网站数据库的单独只读副本。
- *API*
  你将创建的新API应用程序。请注意，它将使用基本网址*api.sportsworldcentral.com*以将其与主网站分开。

API的技术架构是一个深入且非常有趣的话题，组件的潜在变化几乎是无穷无尽的。需要记住的一点是，软件架构会随着时间而变化，因此你做出的决定并非永久性的。我强烈推荐James Gough、Daniel Bryant和Matthew Auburn所著的《*Mastering API Architecture: Design, Operate, and Evolve API-Based Systems*》（O’Reilly，2022）一书，以建立该主题的基础知识。

### 本章使用的软件

由于你将创建一个新的API应用程序和独立数据库，让我们看看你将使用的工具和服务，如表2-2所示。

表2-2. 本章使用的新工具或服务

| 软件名称 | 版本 | 用途 |
|---|---|---|
| Python | 3.10 | 编程语言 |
| GitHub | NA | 源代码控制，开发环境 |

#### Python

Python是你将在第一部分所有API代码中使用的编程语言。你将在第二部分使用它来创建分析产品、数据管道和交互式数据应用程序。你将在第三部分使用它来构建生成式AI应用程序。Python几乎可以用于数据科学中的任何工作，并且根据Anaconda 2022年数据科学状况报告，它是数据科学家最常用的语言。

Python开源生态系统非常强大且深入，几乎可以为你想要执行的任何任务提供高质量的框架和库。你将在本书中使用各种流行的Python库，例如以下这些。

近年来，Python在各种软件开发任务中的采用率有所加速。2023年Stack Overflow开发者调查发现，Python与最受开发者欢迎的语言并列第一，并且在当时排名第三最常用。Python非常灵活，可用于各种情况。它是任何开发者工具箱中的绝佳工具。

在本书中，你将使用Python 3.10或更高版本。

#### GitHub

GitHub是一个在软件开发中扮演重要角色的网站。其核心是源代码控制软件的云主机，但多年来它增加了额外的功能。这些功能通常是免费或低成本的。许多著名的开源项目使用GitHub来托管其源代码，并允许开发者为项目做出贡献。

你将在本书中以多种方式使用GitHub。你将在开发过程中将所有程序代码存储在仓库中。你将使用GitHub Codespaces作为你的Python开发环境。你将使用GitHub Pages来发布你的开发者门户。

本书使用了许多GitHub的工具，因为它们简化了环境管理并且可以很好地协同工作。结果将是一个看起来专业的API和数据科学作品集，展示你所完成的工作。大多数工作也可以在你的本地机器或其他虚拟环境中执行，而不是使用GitHub。但是，说明将假设你正在使用GitHub。

#### 开始使用你的GitHub Codespace

GitHub Codespace将是你在本书第一部分开发的所有API代码的开发环境。你可以将Codespace视为在浏览器中运行VS Code的开发环境。使用Codespace将使你能够运行我与你共享的GitHub仓库中的代码，并且干扰最小。

#### 创建你的GitHub账户

在开始使用Codespaces之前，你需要一个GitHub账户。[按照说明创建GitHub免费个人账户](https://github.com)。免费账户将为你提供足够的Codespaces存储空间和核心时间来完成本书。在撰写本书期间，我经常通过运行多个Codespaces超出免费配额，但费用通常只有几美元。请务必启用双因素认证以保护你的账户。

#### 克隆第一部分仓库

当你使用另一个仓库并进行想要保留的编辑时，有两种方法可以实现：分叉或克隆。当你*分叉*仓库时，你会在你的账户中创建一个副本，该副本仍与原始仓库保持链接。当你想要将更改提交回原始仓库以进行更新时，这很有用。*克隆*仓库会在你的GitHub账户中创建一个独立的副本。对于本书，我建议你克隆仓库，以便你的作品集项目独立存在并展示你已完成的工作。

要克隆仓库，请登录GitHub并转到[GitHub导入仓库页面](https://github.com/new/import)。在此页面的字段中输入以下信息：

- 你的源仓库的URL：`https://github.com/handsonapibook/api-book-part-one`
- 你的源代码仓库的用户名：留空。

### 启动你的 GitHub Codespace

启动一个 Codespace 来处理这个仓库很简单。在这个仓库页面上，点击 Code 按钮并选择 Codespaces 标签页。点击“在 main 分支上创建 Codespace”。你应该会看到一个页面，状态显示为“正在设置你的 Codespace”。在设置过程中，你的 Codespace 窗口将会打开。设置完成后，你的界面将类似于图 2-3。

![](img/d6005007b5f5096c0499d13687af8e91_48_0.png)

图 2-3. 新的 GitHub Codespace

你的 Codespace 现在已经创建好了，并且克隆了仓库。这将是本书第一部分剩余内容所使用的环境。在开始探索之前，请花一分钟时间打开 [GitHub Codespaces 页面](https://github.com/codespaces) 并进行几项更新。向下滚动页面找到这个新的 Codespace，点击名称右侧的省略号，然后选择“重命名”。输入名称 **Portfolio project codespace** 并点击保存。你应该会看到消息“你的 codespace *Portfolio project codespace* 已更新”。再次点击省略号，然后点击“自动删除 Codespace”旁边的开关以关闭自动删除功能。

#### 浏览你的新 Codespace

返回到打开你的 Codespace 的标签页，它看起来像图 2-3。此页面的 URL 是一个自动生成的地址，例如 *happy-circus-1234.github.dev*。这将是你返回此 Codespace 时使用的 URL。如果你愿意，可以将其添加为书签。我通常会访问 [GitHub Codespaces 页面](https://github.com/codespaces) 并从那里启动我的 Codespace。

你看到的 Codespaces 界面是 VS Code，这是一个流行的开源 IDE。在 Codespaces 中工作就像通过浏览器使用 VS Code。请记住，你所做的所有工作都是在运行于云端的远程容器中执行的。如果你想了解更多关于其工作原理的信息，请查看 [GitHub Codespaces 概述](https://docs.github.com/en/codespaces/overview)。

屏幕左侧是资源管理器，它显示了你的 Codespace 的目录结构。这个结构始于克隆仓库的结构。书中每一章有代码的部分都有一个单独的子文件夹。例如，*chapter2* 文件夹是你在本章进行编码的地方。每个章节文件夹内部都有一个 \complete 子文件夹，其中包含本章已完成代码的工作副本。

> 我建议你跟随章节内容，自己输入文件。在操作过程中，你将了解这些文件的用途。如果遇到任何问题，可以查看 \complete 文件夹中的文件来检查你的工作。如果你想按非顺序完成章节，也可以使用前面章节的已完成文件作为起点。

在窗口底部，你会看到终端窗口被选中。这是访问运行你的 Codespaces 的 Linux 容器命令行的接口。在第一部分中，你将在终端窗口中输入命令。

你的 Codespace 已经预装了你需要的 Python 版本。通过在终端命令行中输入 **python3 --version** 来验证这一点。你应该会看到 Python 版本 3.10 或更高版本，如下所示：

```
$ python3 --version
Python 3.10.13
```

通过点击窗口左下角并在对话框窗口中选择 **Stop current codespace** 来停止 Codespace。这将减少你在 Codespaces 中使用的免费小时数。

恭喜！这就是你将用于第一部分作品集项目的仓库和 Codespace。

#### 进行你的第一次提交

从 [GitHub Codespaces 页面](https://github.com/codespaces) 重启你的 Codespace。在这个环境中工作时，有一件事需要注意。你的新 Codespace 开始时具有与你在 GitHub.com 上的仓库相同的目录结构。但是，你在 Codespace 中添加或创建的文件最初仅存储在 Codespace 中——它们不会自动更新到你的仓库中。当你完成本书中的代码并开发你的项目时，你应该定期将更改*提交*到 GitHub，这会保存你的更改并添加一条关于更改目的的消息。频繁提交可确保在 Codespace 出现问题时不会丢失更改，并允许你在破坏某些内容时返回到工作副本。持续的提交会显示在你的 GitHub 个人资料中，这是查看你 GitHub 历史记录的人建立可信度的标志。

你不想将 Codespace 中的所有内容都提交到仓库中。会有一些生成的文件你不需要保存在 GitHub 中。这就是 *.gitignore* 文件的作用。现在打开这个文件看看。

*.gitignore* 文件包含本地 Codespace 中所有应从仓库中排除的文件的模式或特定名称。其中许多是由你使用的库生成的本地配置文件。有些是不应在仓库中发布的敏感文件。

![](img/d6005007b5f5096c0499d13687af8e91_50_0.png)

至少，你应该在完成一个工作会话时始终提交你的工作。我每小时会提交几次代码，当我完成了一项相关的工作块时。例如，如果我正在修改多个文件以向 API 添加一个新的评分字段，我会修改每个文件，然后进行一次提交，注释为“Added scoring field.”（无需在注释中说明你更改了哪些文件，因为 GitHub 会跟踪这些信息。）

接下来，你将更新根目录中的 *README.md* 文件。每个 GitHub 仓库都有一个 README 文件，提供有关仓库目的和内容的信息。它使用 *Markdown* 编写，这是一种轻量级的格式化语言。在你的 Codespace 中，点击资源管理器中的 *README.md* 文件。按照如下所示修改此文件的文本，然后保存：

## API Portfolio Project

This project demonstrates API coding best practices using Python and FastAPI.

This project was built from examples from the book [Hands-On APIs For API and Data Science](https://hands-on-api-book.com).

要预览此文件在 GitHub 上的显示效果，请右键点击 *README.md* 文件并选择“打开预览”。你将看到你所做的更新。从窗口左上角的汉堡菜单中，选择“文件”，然后“保存”。既然你已经保存了此文件，内置的版本控制已将其标记出来。首先，你会看到资源管理器中的 *README.md* 文件颜色发生了变化。在该文件旁边，你会看到一个 M，代表已修改。在左侧边栏中，源代码管理图标上有一个带数字 1 的彩色圆圈。这意味着有一个更改可以提交到源代码管理。点击该源代码管理图标，你将看到源代码管理标签页，如图 2-4 所示。

![](img/d6005007b5f5096c0499d13687af8e91_51_0.png)

*图 2-4. 标记了更改的源代码管理*

更新你的仓库需要几个步骤：

1. 添加提交消息：你添加的消息将成为 GitHub 中提交的主题。
2. 暂存你的更改：确定要包含在提交中的已更改文件。
3. 将更改提交到本地仓库：你的 Codespace 预装了一个 Git 仓库，你的更改首先提交到那里。
4. 将更改从本地仓库同步到 GitHub：将你的更改推送到 GitHub.com 网站上的仓库，并拉取在网站上直接发生的任何更改。

为了节省后续时间，我将向你介绍一个快捷方法，它能在你未来的提交过程中省去几个步骤。第一步，在方框中输入此消息：**个性化项目标题。** 接着，点击提交按钮。此时会弹出一个对话框，显示“没有暂存的更改可以提交。你是否要暂存所有更改并直接提交？”请点击“始终”。

通过选择始终暂存所有更改并提交，你将步骤2和步骤3合并了。第四步，点击“同步更改”将更新发送到GitHub上的仓库，这是文件的*原始*或源位置。当对话框显示“此操作将从origin/main拉取并推送提交”时，点击“确定，不再显示”。最后一个对话框会显示“你是否希望Visual Studio Code定期运行git fetch？”请点击“是”。

在另一个标签页中，访问GitHub.com并打开*portfolio-project*仓库，它应该如图2-5所示。

![](img/d6005007b5f5096c0499d13687af8e91_52_0.png)

图2-5. 显示首次提交的仓库

在目录上方，点击链接文本“个性化你的项目标题。”这是你刚刚发送的提交记录。你可以看到你更改的文件。当你未来想要提交更改时，只需添加标题并点击“提交”，然后点击“同步更改”将你的代码提交到GitHub。

这是一个极好的进展。你已经完成了你的第一次提交，并且正在你的Codespace环境中工作。现在是时候开始处理你的源数据了。

### 附加资源

要了解API的技术架构，我推荐《*精通API架构：设计、运营和演进基于API的系统*》，作者是James Gough、Daniel Bryant和Matthew Auburn（O'Reilly，2022年）。

关于RESTful API设计的一些技巧，请阅读Steve McDougall的《*The Ten REST Commandments*》。

### 总结

在本章中，你开始创建一个API来满足你在第1章中确定的用户需求。以下是你目前取得的成果：

- 你定义了完成用户故事所需的API端点。
- 你使用GitHub Codespaces设置了你的开发环境。

在第3章中，你将使用SQLite创建网站数据库，创建Python代码通过SQLAlchemy读取数据库，并使用pytest进行单元测试。

# 第3章
创建你的数据库

> “你似乎对手头的问题没怎么思考，”我终于打断了福尔摩斯的音乐式论述。
> “还没有数据，”他回答。“在掌握所有证据之前就进行理论化是一个严重的错误。它会偏见判断。”
> “你很快就会有数据了，”我评论道。
> ——阿瑟·柯南·道尔爵士，《血字的研究》（Ward Lock & Co.，1887年）

在第2章中，你设计了API架构并设置了你的GitHub Codespace环境。在本章中，你将创建数据库和用于读取它的Python代码。

由于你正在创建一个数据API，本章非常重要。它将引导你完成设计数据库结构、在SQLite数据库中创建它们、创建Python代码读取数据库以及创建单元测试以验证所有这些部分协同工作的过程。

如果你急于查看此代码如何工作，可以使用chapter3/complete文件夹中的文件，稍后再回来逐步遵循说明。

## 你的API组件

在上一章中，图2-2展示了你正在实现的应用程序架构。该图中的API由几个组件组成。图3-1展示了这些组件以及你将用于实现它们的软件。

![](img/d6005007b5f5096c0499d13687af8e91_55_0.png)

图3-1. API组件

API有四个主要子组件。数据传输和验证组件用于确保API请求和响应具有有效数据并符合其定义。你将使用Pydantic创建这些组件。你将使用FastAPI创建API控制器。它处理所有API的处理以及其他你将学习的功能。你将使用SQLAlchemy创建数据库类。这些类处理查询数据库并将数据存储在Python类中。由于SQLite是基于文件的数据库，并且你将与API代码一起部署它，因此图中将其显示为API的第四个组件。

### 本章使用的软件

本章介绍的软件将侧重于数据库：创建它们、从中读取数据以及测试它们（见表3-1）。

表3-1. 本章使用的新工具或服务

| 软件名称 | 版本 | 用途 |
|---|---|---|
| pytest | 8 | 单元测试库 |
| SQLAlchemy | 2 | 对象关系映射（ORM）库，用于将Python连接到SQLite |
| SQLite | 3 | 存储API使用的数据 |

#### SQLite

如图3-1所示，API使用只读副本数据库，这是网站数据库的只读副本，可从网站数据库快速接收更新。SWC网站包含大量关于梦幻球队、NFL球员、经理、得分以及梦幻橄榄球联盟主办方使用的众多其他数据点的数据。

对于你的项目，你将使用SQLite模拟一个精简数据库。SQLite非常适合学习项目，因为它是基于文件的，并且整个数据库可以轻松存储在像你将要使用的Git仓库中。

尽管被认为是轻量级数据库，SQLite支持你将使用的所有SQL命令，并且完全由SQLAlchemy支持，你将使用它进行Python数据库工作。它是开始项目原型设计的绝佳选择。随着应用程序或API的发展，你可能会用传统数据库（如PostgreSQL或MySQL）替换它。但它也用于许多生产应用程序中。

你将在你的项目中使用SQLite 3。

#### SQLAlchemy

SQLAlchemy是一个流行的Python数据库工具包和ORM。它与FastAPI配合得很好，FastAPI将在第3章中介绍。以下是SQLAlchemy为Python开发者完成的一些工作：

- 它提供使用Python（而非SQL）对数据库的查询访问。
- 它用源数据库的数据填充Python对象，无需任何数据类型转换。
- 它支持多种数据库。
- 它允许相同的Python代码用于不同的底层数据库。
- 它将查询创建为预处理语句，以防范SQL注入攻击。

> SQL注入是任何接受用户输入并用其查询数据库的软件中的一个严重漏洞，包括Web应用程序和API。当恶意行为者将恶意代码插入旨在用于数据值的输入中时，就会发生这种情况。

使用预处理语句（也称为参数化语句）而不是原始SQL查询是降低SQL注入风险的一种技术。更多信息，请参考OWASP关于SQL注入的文章。

你将在你的项目中使用SQLAlchemy 2。

#### pytest

你将在第一部分中使用pytest（一个Python测试库）为你编写的Python代码创建测试。你将创建单元测试以验证代码的各个部分按预期工作。你还将使用它在更改或更新库时对代码进行回归测试。

你将在你的项目中使用pytest 8。

> ## 你可以从这里开始
> 本章中的说明假设你已经完成了第2章。如果你从本章开始编码，你需要从本书的GitHub仓库创建一个GitHub Codespace。完整说明可在第22页的“开始使用你的GitHub Codespace”中找到。

### 创建你的SQLite数据库

切换到*chapter3*并使用新数据库打开SQLite：

```
.../portfolio-project (main) $ cd chapter3
.../chapter3 (main) $ sqlite3 fantasy_data.db
SQLite version 3.45.3 2024-04-15 13:34:05
Enter ".help" for usage hints.
sqlite>
```

SQLite的版本可能与显示的不同，因为它已自动包含在你的Codespace中。

![](img/d6005007b5f5096c0499d13687af8e91_57_0.png)

为了节省屏幕空间，我已修剪了Codespace终端提示中的目录列表。你可以通过在VS Code中编辑*/home/codespace/.bashrc*文件来配置此项。找到`export PROMPT_DIRTRIM`语句并将其设置为导出`PROMPT_DIRTRIM=1`。然后，执行此终端命令：`source ~/.bashrc`。

#### 创建数据库表

对于这个项目，你将创建几个表并加载数据。图3-2展示了你将创建的表的结构。

你将通过执行结构化查询语言（SQL）语句来创建这些表。如前所述，SQL是数据科学家经常使用的语言。本书不教授SQL语法，但使用的脚本相当基础。要了解更多关于SQL的知识，我推荐《*学习SQL：生成、操作和检索数据，第3版*》，作者是Alan Beaulieu（O'Reilly，2020年）。

#### 图 3-2. 数据库表结构

请确保你仍处于 sqlite 提示符下，并逐一执行以下 SQL 语句：

```sql
CREATE TABLE player (
    player_id INTEGER NOT NULL,
    gsis_id VARCHAR,
    first_name VARCHAR NOT NULL,
    last_name VARCHAR NOT NULL,
    position VARCHAR NOT NULL,
    last_changed_date DATE NOT NULL,
    PRIMARY KEY (player_id)
);
```

```sql
CREATE TABLE performance (
    performance_id INTEGER NOT NULL,
    week_number VARCHAR NOT NULL,
    fantasy_points FLOAT NOT NULL,
    player_id INTEGER NOT NULL,
    last_changed_date DATE NOT NULL,
    PRIMARY KEY (performance_id),
    FOREIGN KEY(player_id) REFERENCES player (player_id)
);
```

```sql
CREATE TABLE league (
    league_id INTEGER NOT NULL,
    league_name VARCHAR NOT NULL,
    scoring_type VARCHAR NOT NULL,
    last_changed_date DATE NOT NULL,
    PRIMARY KEY (league_id)
);
```

```sql
CREATE TABLE team (
    team_id INTEGER NOT NULL,
    team_name VARCHAR NOT NULL,
    league_id INTEGER NOT NULL,
    last_changed_date DATE NOT NULL,
    PRIMARY KEY (team_id),
    FOREIGN KEY(league_id) REFERENCES league (league_id)
);
```

```sql
CREATE TABLE team_player (
    team_id INTEGER NOT NULL,
    player_id INTEGER NOT NULL,
    last_changed_date DATE NOT NULL,
    PRIMARY KEY (team_id, player_id),
    FOREIGN KEY(team_id) REFERENCES team (team_id),
    FOREIGN KEY(player_id) REFERENCES player (player_id)
);
```

以下是对其中一条语句的分解说明：

```sql
CREATE TABLE player ( ❶
    player_id INTEGER NOT NULL, ❷
    gsis_id VARCHAR,
    first_name VARCHAR NOT NULL,
    last_name VARCHAR NOT NULL,
    position VARCHAR NOT NULL,
    last_changed_date DATE NOT NULL,
    PRIMARY KEY (player_id) ❸
);
```

❶ `CREATE TABLE` 是标准的 SQL 语法，`player` 是此表的名称。

❷ `player_id` 是一个单独列的名称，其数据类型为 `INTEGER`，并且是一个必填字段。如果你在插入此表的一行数据时未提供此值，将会发生错误。

❸ 在定义完所有列之后，`player_id` 的值被定义为 *主键*，这是此表中始终唯一且可用于连接其他表的值。

要验证所有五个表都已创建，请输入 **.tables**，结果如下：

```
sqlite> .tables
league      performance player      team        team_player
sqlite>
```

#### 在你的 API 中包含外部标识符

当数据科学家使用你的 API 时，他们希望将你的数据与其他数据源结合，以创建更丰富的分析产品和模型。为此，你需要为他们提供一个标准的外部标识符，该标识符也存在于其他数据源中。对于 NFL 球员数据，每个数据提供商和梦幻网站都使用不同的标识符。最全面的标识符是由 NFL 的比赛统计和信息系统（GSIS）生成的。你将在你的 API 中包含 GSIS ID，以满足数据科学家的需求。并非每个球员都被分配了 GSIS ID，因此它将允许空值。

#### 理解表结构

首先需要注意的是，每个列都定义了数据类型。使用的数据类型包括：用于标识符值的 `INTEGER`，用于名称和文本字段的 `VARCHAR`，用于日期字段的 `DATE`，以及用于带小数的得分值字段的 `FLOAT`。所有字段都有 `NOT NULL` 语句，因为它们是必填的。每个表都在其标识符字段上有一个 `PRIMARY KEY()` 约束。这确保了这些值在每个表中都是唯一的。

在第 5 页的“为数据科学家设计 API”中，我建议 API 支持按最后更改日期进行查询。这允许他们在数据管道中使用 API，并且只检索自某个时间点以来已更改的记录。（这可以节省大量时间。）你将通过填充每个表中的 `last_changed_date` 列来实现这一点。

如图 3-2 所示，每个表都与至少一个其他表相关联。这是通过在子表中使用 `FOREIGN KEY` 语句来实现的，该语句引用父表中的主键。例如，查看 `team` 表的定义：

```sql
CREATE TABLE team (
    team_id INTEGER NOT NULL,
    team_name VARCHAR NOT NULL,
    league_id INTEGER NOT NULL,
    last_changed_date DATE NOT NULL,
    PRIMARY KEY (team_id),
    FOREIGN KEY(league_id) REFERENCES league (league_id)
);
```

`FOREIGN KEY` 语句在子表（`team`）中插入一个名为 `league_id` 的列，该列将其链接到父表（`league`）中的匹配记录。

`team_player` 是唯一一个有两个外键的表，如下所示：

```sql
CREATE TABLE team_player (
    team_id INTEGER NOT NULL,
    player_id INTEGER NOT NULL,
    last_changed_date DATE NOT NULL,
    PRIMARY KEY (team_id, player_id),
    FOREIGN KEY(team_id) REFERENCES team (team_id),
    FOREIGN KEY(player_id) REFERENCES player (player_id)
);
```

它有两个外键，因为它是一个 *关联表*，它作为一个子表，关联两个独立的父表。在你的数据库中，一个球员可以属于多个梦幻球队，一个球队也可以拥有多个梦幻球员。*team_player* 表实现了这种 *多对多关系*。稍后，这种关系将反映在映射到这些表的 Python 类中。

其余的表遵循类似的设计，数据字段服务于它们所存储数据的目的。你已准备好将数据加载到表中。

#### 加载你的数据

现在表已经创建好了，你将用橄榄球数据填充它们。你将使用 SQLite 的 `.import` 工具来加载 CSV 格式的数据文件。你可以在本章的 `/data` 目录中找到数据文件。

在执行导入之前，你需要配置 SQLite 以强制执行外键。这意味着，如果你尝试向子表（包含 `FOREIGN KEY` 语句的表）插入一条与父表（外键 `REFERENCES` 中指定的表）中的记录不匹配的记录，将会发生错误，并且该记录不会被导入。例如，当强制执行外键时，你不能在 `performance` 表中插入一条使用 `player` 表中不存在的 `player_id` 值的记录。

使用以下语句开启外键强制执行：

```
sqlite> PRAGMA foreign_keys = ON;
```

准备导入语句以识别 CSV 格式，使用以下命令：

```
sqlite> .mode csv
```

从 sqlite 提示符运行以下命令来加载数据。请按此处显示的顺序运行它们：

```
sqlite> PRAGMA foreign_keys = ON;
sqlite> .mode csv
sqlite> .import --skip 1 data/player_data.csv player
sqlite> .import --skip 1 data/performance_data.csv performance
sqlite> .import --skip 1 data/league_data.csv league
sqlite> .import --skip 1 data/team_data.csv team
sqlite> .import --skip 1 data/team_player_data.csv team_player
sqlite>
```

使用以下命令验证每个表中加载的记录数是否正确。`performance` 表已使用两个不同的 `last_changed_date` 值加载了记录，以便你可以验证日期搜索功能是否正常工作：

```
sqlite> select count(*) from player;
1018
sqlite> select count(*) from performance;
17306
sqlite> select count(*) from performance where last_changed_date > '2024-04-01';
2711
sqlite> select count(*) from league;
5
sqlite> select count(*) from team;
20
sqlite> select count(*) from team_player;
140
```

要退出 SQLite 应用程序，请输入 **.exit**：

```
sqlite> .exit
$
```

你已经在数据库中加载了示例数据，这些数据代表了来自 SWC 网站的数据。现在你将开始在 Python 中使用它。

### 使用 Python 访问你的数据

在 Python 中有几种访问此数据的方法。例如，你可以创建一个到数据库的连接并直接执行 SQL 查询。这听起来很简单，但你会很快遇到几个问题，例如将 SQLite 数据类型映射到 Python 对象。当你接受 API 用户的输入时，你还需要采取措施避免 SQL 注入攻击。

为了避免这些手动工作，你将使用一个 ORM（对象关系映射器），它处理读取数据库表并从中创建 Python 对象的过程。你将使用一个非常常见的 Python ORM：SQLAlchemy。

#### 在你的环境中安装 SQLAlchemy

SQLAlchemy 是你需要直接在 Codespace 中安装的第一个 Python 库。你希望确定安装的 SQLAlchemy 版本，因此首先在包含你的 Python 代码的目录中创建一个 pip requirements 文件。

在你的编辑器中，创建一个名为 *requirements.txt* 的文件，内容如下，并保存该文件：

```
SQLAlchemy>=2.0.0
```

此文件将用于从 pip Python 包管理器安装库。这些库存储在互联网上，pip 会自动将它们下载到你的 Codespace 中。

在整本书中，你将向你的 Codespace 添加额外的 Python 库。使用 requirements 文件是安装多个库并确保所有库版本彼此兼容的便捷方式。

要安装库，请执行以下命令：

```
pip3 install -r requirements.txt
```

你应该会看到一条消息，说明 SQLAlchemy 2.0 或更高版本已成功安装或“已满足”。要验证安装，请输入 **pip3 show SQLAlchemy**，你将收到类似以下的确认信息：

```
Name: SQLAlchemy
Version: 2.0.29
Summary: Database Abstraction Library
Home-page: https://www.sqlalchemy.org
Author: Mike Bayer
Author-email: mike_mp@zzzcomputing.com
License: MIT
```

#### 选择和更新开源库版本

当你使用开源库时，你需要规划和测试每个库使用哪个版本。因为许多库彼此之间存在依赖关系，有时找到所有库都能协同工作的版本可能很棘手。此外，当需要补丁或版本停止维护时，你必须经常检查每个库的版本。如果你更新了库，如何验证你的代码仍然有效？两个关键项目会有所帮助：虚拟环境和回归测试。

Codespaces 是测试的理想虚拟环境。你可以从代码仓库创建一个新的 Codespace，卸载现有的库，然后使用 *requirements.txt* 文件重新安装新的库。

你将在本章和[第 4 章](https://example.com)中创建基本的单元测试来验证你的数据库和 API 代码。在新的虚拟环境中使用新的库运行这些测试，看看是否发生任何需要编码更改的错误或警告。这就是*回归测试*：在更新代码或库时找出你破坏了什么。测试覆盖的代码越多，你在更新库时就越有信心。

通常，使用主版本号为 1 或更高的库表明该库在较新版本发布后将被维护和修补一段时间。请记住，开源库通常由志愿维护者提供，不附带任何保证。

#### 创建用于数据库访问的 Python 文件

你现在将创建使用 Python 查询数据库所需的文件。表 3-2 解释了本章完成时你将拥有的所有文件的用途。

表 3-2. 第 3 章文件的用途

| 文件名 | 用途 |
| :--- | :--- |
| crud.py | 查询数据库的辅助函数 |
| database.py | 配置 SQLAlchemy 以使用 SQLite 数据库 |
| models.py | 定义与数据库表相关的 SQLAlchemy 类 |
| requirements.txt | 用于使用 pip 包管理器安装特定版本的库 |
| test_crud.py | 用于单元测试 SQLAlchemy 文件的 pytest 文件 |

名为 models.py 的文件将包含数据的 Python 表示。此文件中的类将在你使用 Python 查询数据库时使用。

以下是你需要在此文件中执行的两个任务：

- 定义 SQLAlchemy 类以存储来自数据库表的信息。
- 描述这些表之间的关系，以便 Python 代码可以访问相关的表。

![](img/d6005007b5f5096c0499d13687af8e91_64_0.png)

术语“模型”在本书中以多种不同的方式使用，这是不可避免的，但令人困惑。在此上下文中，SQLAlchemy 模型是来自 SQLite 数据库的数据的 Python 表示。

创建一个包含以下内容的文件，并将其命名为 models.py：

```python
"""SQLAlchemy models"""
from sqlalchemy import Column, ForeignKey, Integer, String, Float, Date
from sqlalchemy.orm import relationship

from database import Base

class Player(Base):
    __tablename__ = "player"

    player_id = Column(Integer, primary_key=True, index=True)
    gsis_id = Column(String, nullable=True)
    first_name = Column(String, nullable=False)
    last_name = Column(String, nullable=False)
    position = Column(String, nullable=False)
    last_changed_date = Column(Date, nullable=False)

    performances = relationship("Performance", back_populates="player")

    # Many-to-many relationship between Player and Team tables
    teams = relationship("Team", secondary="team_player",
                        back_populates="players")

class Performance(Base):
    __tablename__ = "performance"

    performance_id = Column(Integer, primary_key=True, index=True)
    week_number = Column(String, nullable=False)
    fantasy_points = Column(Float, nullable=False)
    last_changed_date = Column(Date, nullable=False)

    player_id = Column(Integer, ForeignKey("player.player_id"))

    player = relationship("Player", back_populates="performances")

class League(Base):
    __tablename__ = "league"

    league_id = Column(Integer, primary_key=True, index=True)
    league_name = Column(String, nullable=False)
    scoring_type = Column(String, nullable=False)
    last_changed_date = Column(Date, nullable=False)

    teams = relationship("Team", back_populates="league")

class Team(Base):
    __tablename__ = "team"

    team_id = Column(Integer, primary_key=True, index=True)
    team_name = Column(String, nullable=False)
    last_changed_date = Column(Date, nullable=False)

    league_id = Column(Integer, ForeignKey("league.league_id"))

    league = relationship("League", back_populates="teams")

    players = relationship("Player", secondary="team_player",
                          back_populates="teams")

class TeamPlayer(Base):
    __tablename__ = "team_player"
    team_id = Column(Integer, ForeignKey("team.team_id"),
                      primary_key=True, index=True)
    player_id = Column(Integer, ForeignKey("player.player_id"),
                       primary_key=True, index=True)
    last_changed_date = Column(Date, nullable=False)
```

让我们逐段查看 *models.py*。在大多数 Python 文件的顶部，你会找到导入语句。Python 生态系统的强大之处在于你可以使用各种外部库。你将在本书中使用的过程是使用 pip 包管理器安装库，然后在代码中使用 import 语句引用它们：

```python
from sqlalchemy import Column, ForeignKey, Integer, String, Float, Date ❶
from sqlalchemy.orm import relationship ❷

from database import Base ❸
```

❶ 因为这个文件将创建数据库表的 Python 表示，所以你首先导入 SQLAlchemy 将用于数据库字段的数据类型。有关 SQLAlchemy 数据类型的更多信息，请参考 [SQLAlchemy 类型层次结构](https://docs.sqlalchemy.org/en/14/core/types.html)。

❷ 接下来，你导入 SQLAlchemy 的 relationship 功能，它支持表之间的外键关系。

❸ database 导入指的是包含 SQLAlchemy 配置的 *database.py* 文件。你正在使用 Base 类，这是你将在 *models.py* 文件中的类使用的标准模板。

现在是时候开始定义 Player 类了，这是你将用于存储来自 SQLite player 表数据的 Python 类。你使用 class 语句来完成此操作，声明类的名称并指定它将是导入自 *database.py* 文件的 Base 模板的子类。使用魔术命令 *table_name* 告诉 SQLAlchemy 引用 player 表。由于此语句，当你要求 SQLAlchemy 查询 Player 时，它将在后台知道访问数据库中的 player 表。这是 ORM 的关键优势之一——自动将 Python 代码映射到基础数据库：

```python
class Player(Base):
    __tablename__ = "player"
```

Player 类定义的其余部分映射了数据库表的附加详细信息。每个语句使用 SQLAlchemy 提供的 Column 方法定义类中的一个属性：

```python
player_id = Column(Integer, primary_key=True, index=True)
gsis_id = Column(String, nullable=True)
first_name = Column(String, nullable=False)
```

#### 创建数据库配置文件

接下来，一个名为 *database.py* 的文件将设置 SQLAlchemy 配置以连接到 SQLite 数据库，以及一些你将用于数据库工作的其他 Python 对象。你需要在此文件中完成的任务如下：

- 创建一个指向 SQLite 数据库并具有正确设置的数据库连接。
- 创建一个父类，你将用它来定义 Python 表类：

创建一个包含以下内容的文件，并将其命名为 *database.py*：

```python
"""Database configuration"""
from sqlalchemy import create_engine
from sqlalchemy.orm import declarative_base
from sqlalchemy.orm import sessionmaker

SQLALCHEMY_DATABASE_URL = "sqlite:///./fantasy_data.db"

engine = create_engine(
    SQLALCHEMY_DATABASE_URL, connect_args={"check_same_thread": False}
)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

Base = declarative_base()
```

让我们逐部分查看这个文件。从 SQLAlchemy 库中导入了三个特定的函数。虽然一次性导入整个 SQLAlchemy 库是可能的，但最好导入特定函数以限制多个库中重复函数之间可能发生的冲突：

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import declarative_base
from sqlalchemy.orm import sessionmaker
```

接下来的三个步骤协同工作以获取 *session*，这是一个管理与数据库对话的 SQLAlchemy 对象。创建一个数据库 URL，告诉 SQLAlchemy 你将使用哪种类型的数据库（SQLite）以及在哪里可以找到该文件（与此文件在同一文件夹中，名为 *fantasy_data.db*）：

```python
SQLALCHEMY_DATABASE_URL = "sqlite:///./fantasy_data.db"
```

使用此数据库 URL，创建一个引擎对象，并配置一个设置，允许多个连接到此数据库而不会抛出错误：

```python
engine = create_engine(
    SQLALCHEMY_DATABASE_URL, connect_args={"check_same_thread": False}
)
```

然后，使用引擎对象创建一个名为 SessionLocal 的会话，该会话指向该引擎并添加更多配置设置：

```python
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
```

此文件中的最后一个命令创建一个 Base 类。这是 SQLAlchemy 为将在 *models.py* 文件中创建的模型提供的标准模板：

```python
Base = declarative_base()
```

#### 创建 SQLAlchemy 辅助函数

到目前为止创建的文件为你提供了数据库连接和表示数据库表的类。接下来，你将创建包含查询函数的文件 *crud.py*。这个听起来奇怪的名字代表创建、读取、更新、删除（CRUD）。

创建一个包含以下内容的文件，并将其命名为 *crud.py*：

```python
"""SQLAlchemy Query Functions"""
from sqlalchemy.orm import Session
from sqlalchemy.orm import joinedload
from datetime import date

import models

def get_player(db: Session, player_id: int):
    return db.query(models.Player).filter(
        models.Player.player_id == player_id).first()

def get_players(db: Session, skip: int = 0, limit: int = 100,
                min_last_changed_date: date = None,
                last_name : str = None, first_name : str = None, ):
    query = db.query(models.Player)
    if min_last_changed_date:
        query = query.filter(
            models.Player.last_changed_date >= min_last_changed_date)
    if first_name:
        query = query.filter(models.Player.first_name == first_name)
    if last_name:
        query = query.filter(models.Player.last_name == last_name)
    return query.offset(skip).limit(limit).all()

def get_performances(db: Session, skip: int = 0, limit: int = 100,
                     min_last_changed_date: date = None):
    query = db.query(models.Performance)
    if min_last_changed_date:
        query = query.filter(
            models.Performance.last_changed_date >= min_last_changed_date)
```

关于这些定义，有几点需要注意：

- 属性名称会自动与数据库中的列名匹配。
- 使用的数据类型（例如，String、Integer）是你在文件开头的导入语句中指定的 SQLAlchemy 数据类型。
- primary_key 定义提供了 SQLAlchemy 的多项好处，例如查询优化、强制唯一性以及启用类之间的关系。

除了表的定义之外，你还使用 relationship() 函数定义了表之间的外键关系。这将产生一个 Player.performances 属性，该属性将为 player 表中的每一行返回 performance 表中的所有相关行：

```python
performances = relationship("Performance", back_populates="player")
```

还有另一种关系，它使用 team_player 关联表将 player 连接到 team。通过定义 secondary="team_player"，此关系允许 Player 记录拥有一个名为 Player.teams 的属性。这是在创建数据库表时讨论的多对多关系：

```python
players = relationship("Player", secondary="team_player",
                       back_populates="teams")
```

接下来是 Performance 类的定义：

```python
class Performance(Base):
    __tablename__ = "performance"

    performance_id = Column(Integer, primary_key=True, index=True)
    week_number = Column(String, nullable=False)
    fantasy_points = Column(Float, nullable=False)
    last_changed_date = Column(Date, nullable=False)

    player_id = Column(Integer, ForeignKey("player.player_id"))

    player = relationship("Player", back_populates="performances")
```

这个类有一个 player 关系，它是 player 表中 performances 关系的镜像。当你一起查看这两个关系时，你会看到一个中的 back_populates 语句引用了另一个中分配的变量。它们共同允许父级（player）和子级（performance）之间的双向关系。

接下来是 League 类：

```python
class League(Base):
    __tablename__ = "league"

    league_id = Column(Integer, primary_key=True, index=True)
    league_name = Column(String, nullable=False)
    scoring_type = Column(String, nullable=False)
    last_changed_date = Column(Date, nullable=False)

    teams = relationship("Team", back_populates="league")
```

League 将是你代码中的最顶层父类，如图 3-2 所示。teams 关系将用于在此类中启用 League.teams，并且在 Team 类中有一个匹配的关系。

查看下一块代码，它定义了 Team 类：

```python
class Team(Base):
    __tablename__ = "team"

    team_id = Column(Integer, primary_key=True, index=True)
    team_name = Column(String, nullable=False)

    league_id = Column(Integer, ForeignKey("league.league_id"))

    league = relationship("League", back_populates="teams")

    players = relationship("Player", secondary="team_player",
                           back_populates="teams")
```

请注意，此文件具有匹配的关系以连接到 league 表，并间接连接到 player 表。

最后一个类定义是针对 team-player 表的：

```python
class TeamPlayer(Base):
    __tablename__ = "team_player"

    team_id = Column(Integer, ForeignKey("team.team_id"),
                     primary_key=True, index=True)
    player_id = Column(Integer, ForeignKey("player.player_id"),
                       primary_key=True, index=True)
```

TeamPlayer 类的创建没有任何关系，因为这些关系是在 Team 和 Player 类上定义的。你现在已经定义了新数据库表所需的所有 SQLAlchemy 模型以及必要的数据库配置文件。进展非常出色！

### 在您的环境中安装 pytest

现在所有数据库代码都已编写完成，您已准备好进行测试。您将使用 pytest 库来完成此任务。首先，在 *requirements.txt* 文件中为 pytest 添加一个条目。更新后的文件应如下所示：

```
SQLAlchemy>=2.0.0
Pytest>=8.1.0
```

要安装 pytest，请再次执行以下命令：

```
pip3 install -r requirements.txt
```

您应该会看到一条消息，表明 pytest 8.1.0 或更高版本已成功安装或“已满足”。要验证安装，请输入 **pip3 show Pytest**，您将收到类似以下的确认信息：

```
$ pip3 show Pytest
Name: pytest
Version: 8.1.1
Summary: pytest: simple powerful testing with Python
Home-page:
Author: Holger Krekel, Bruno Oliveira, Ronny Pfannschmidt, Floris Bruynooghe, Brianna Laugher, Florian Bruhin, Others (See AUTHORS)
Author-email:
License: MIT
```

### 测试您的 SQLAlchemy 代码

正如该库的摘要所述，pytest 使用起来很简单。pytest 期望遵循一些命名约定。任何包含测试的文件，其文件名都应以 *test* 开头后跟下划线，或以下划线结尾后跟 *test*。在测试文件内部，pytest 将执行任何以 *test* 开头的函数名。

在测试函数内部，您将包含一个 assert 语句。如果它返回 true，则流程继续。如果测试中的所有断言都评估为 true，则测试将以成功返回。

让我们看看 *crud.py* 中的导入语句：

```python
from sqlalchemy.orm import Session ①
from sqlalchemy.orm import joinedload
from datetime import date ②

import models ③
```

① Session 和 joinedload 被查询函数使用。

② date 将是一个重要的数据类型，允许您按日期进行过滤。

③ 此导入允许您引用您创建的模型文件。这些函数引用您在 *models.py* 中创建的类，并使用 SQLAlchemy 内置函数通过预准备的 SQL 语句检索数据。

看看第一个查询：

```python
def get_player(db: Session, player_id: int):
    return db.query(models.Player).filter(
        models.Player.player_id == player_id).first()
```

此函数的参数包括一个数据库会话（函数将使用它来连接数据库）和一个特定的 `player_id` 值。通过使用 `filter(models.Player.player_id == player_id).first()`，此函数查找特定的 `Player.player_id` 值并返回第一个匹配的实例。由于您在 *models.py* 文件和 SQLite 数据库中将 `player_id` 定义为主键，此查询将返回单个结果。

下一个函数的签名在 `.query()` 语句中添加了几个新参数：

```python
def get_players(db: Session, skip: int = 0, limit: int = 100,
                min_last_changed_date: date = None,
                last_name: str = None, first_name: str = None):
```

`skip` 和 `limit` 参数将用于*分页*，允许用户以块的形式指定一组记录，而不是完整列表。`min_last_changed_date` 参数将用于排除早于指定日期的记录。

skip 参数上的 `int = 0` 设置了默认值为零。如果在调用此函数时未发送此参数，`skip` 将默认为零。`limit` 的默认值为 100。`min_last_changed_date`、`first_name` 和 `last_name` 没有给出默认值，因此它们默认为 null。

函数体使用查询来过滤结果：

```python
query = db.query(models.Player)
if min_last_changed_date:
    query = query.filter(
        models.Player.last_changed_date >= min_last_changed_date)
if first_name:
    query = query.filter(models.Player.first_name == first_name)
if last_name:
    query = query.filter(models.Player.last_name == last_name)
```

最后一条语句应用了 skip 和 limit 参数：

```python
return query.offset(skip).limit(limit).all()
```

此语句应用 skip 和 limit 参数以从查询结果中获取特定块的记录。skip 指示查询跳过结果开头的一定数量的记录，limit 指示查询仅返回一定数量的记录。例如，用户可能从跳过零并限制 20 开始。这将返回前 20 条记录。他们可以再次调用它，这次跳过 20 并限制 20。这将获取接下来的 20 条。

get_leagues 函数使用了一个新语句，因此值得仔细看看：

```python
def get_leagues(db: Session, skip: int = 0, limit: int = 100,
                min_last_changed_date: date = None, league_name: str = None):
    query = db.query(models.League
                     ).options(joinedload(models.League.teams))
    if min_last_changed_date:
        query = query.filter(
            models.League.last_changed_date >= min_last_changed_date)
    if league_name:
        query = query.filter(models.League.league_name == league_name)
    return query.offset(skip).limit(limit).all()
```

此函数使用了 `.options(joinedload(models.League.teams))` 语句。这是一种急切加载，它导致 SQLAlchemy 在检索联赛数据时检索关联的球队数据。

最后一组查询旨在支持 AI 和大型语言模型，基于为分析问题提供单独端点的建议。您将创建提供用户、联赛和球队计数的端点。这将帮助 AI 使用分页功能，并回答有关记录数量的问题，而无需进行大型 API 调用：

```python
#analytics queries
def get_player_count(db: Session):
    query = db.query(models.Player)
    return query.count()

def get_team_count(db: Session):
    query = db.query(models.Team)
    return query.count()

def get_league_count(db: Session):
    query = db.query(models.League)
    return query.count()
```

您已经创建了所有 SQLAlchemy 类和辅助函数。由于 *crud.py* 中的所有函数都在读取（查询）数据，您只实现了 CRUD 中的“R”。这是合适的，因为您的所有用户故事都需要只读功能。如果您正在开发一个允许创建、更新或删除记录的 API，则可以扩展此文件并添加其他函数。现在是时候使用 pytest 对这些查询进行单元测试了。

### 测试 SQLAlchemy 辅助函数

你的单元测试将非常基础：它们将检查从 SQLAlchemy 类返回的行数是否与你在上一个 SQL 查询中检查的值匹配。

创建一个名为 *test_crud.py* 的文件，内容如下：

```python
"""Testing SQLAlchemy Helper Functions"""
import pytest
from datetime import date

import crud
from database import SessionLocal

# use a test date of 4/1/2024 to test the min_last_changed_date.
test_date = date(2024, 4, 1)

@pytest.fixture(scope="function")
def db_session():
    """This starts a database session and closes it when done"""
    session = SessionLocal()
    yield session
    session.close()

def test_get_player(db_session):
    """Tests you can get the first player"""
    player = crud.get_player(db_session, player_id=1001)
    assert player.player_id == 1001

def test_get_players(db_session):
    """Tests that the count of players in the database is what is expected"""
    players = crud.get_players(db_session, skip=0, limit=10000,
                               min_last_changed_date=test_date)
    assert len(players) == 1018

def test_get_players_by_name(db_session):
    """Tests that the count of players in the database is what is expected"""
    players = crud.get_players(db_session, first_name="Bryce", last_name="Young")
    assert len(players) == 1
    assert players[0].player_id == 2009

def test_get_all_performances(db_session):
    """Tests that the count of performances in the database is
    what is expected - all the performances"""
    performances = crud.get_performances(db_session, skip=0, limit=18000)
    assert len(performances) == 17306

def test_get_new_performances(db_session):
    """Tests that the count of performances in the database is
    what is expected"""
    performances = crud.get_performances(db_session, skip=0, limit=18000,
                                       min_last_changed_date=test_date)
    assert len(performances) == 2711

# test the count functions
def test_get_player_count(db_session):
    player_count = crud.get_player_count(db_session)
    assert player_count == 1018
```

首先，看看这个文件如何遵循 pytest 预期的约定。文件名为 *test_crud.py*，因此它将被自动识别为测试文件。文件包含六个以 *test_* 开头的函数名。这些函数将在文件运行时被执行。每个测试函数都以 *assert* 语句结束。

第一个函数需要一点解释。函数上方是装饰器 `@pytest.fixture(scope="function")`。Fixture 用于 *准备* 阶段，该阶段设置测试环境。此 fixture 使用函数作用域，这意味着它将为每个函数运行一次：

```python
@pytest.fixture(scope="function")
```

`db_session()` 函数的主体创建一个数据库会话，在测试函数使用该会话时暂停（通过 yield 语句），然后在测试完成后关闭会话：

```python
def db_session():
    """This starts a database session and closes it when done"""
    session = SessionLocal()
    yield session
    session.close()
```

为了验证基于日期的查询是否正常工作，性能查询会检查完整结果，然后检查使用 *last_changed_date* 限制的结果。首先请记住，在之前的 SQL 查询中，你得到了性能表的以下结果：

```sql
sqlite> select count(*) from performance;
17306
sqlite> select count(*) from performance where last_changed_date > '2024-04-01';
2711
```

为了使用 pytest 验证第一个结果，此函数不包含数据参数：

```python
def test_get_all_performances(db_session):
    """Tests that the count of performances in the database is
    what is expected - all the performances"""
    performances = crud.get_performances(db_session, skip=0, limit=18000)
    assert len(performances) == 17306
```

为了验证第二个结果，下一个函数使用 `last_changed_date` 值 2024-04-01，该值在测试代码顶部的 `test_date` 变量中设置。该日期早于除 2,711 条记录外的所有记录：

```python
def test_get_new_performances(db_session):
    """Tests that the count of performances in the database is
    what is expected"""
    performances = crud.get_performances(db_session, skip=0, limit=10000,
                                        min_last_changed_date=test_date)
    assert len(performances) == 2711
```

最后一个测试验证其中一个分析查询：

```python
def test_get_player_count(db_session):
    player_count = crud.get_player_count(db_session)
    assert player_count == 1018
```

要执行测试，请输入 `pytest test_crud.py` 命令，你应该会看到类似以下的输出：

```
$ pytest test_crud.py
============================= test session starts ==============================
platform linux -- Python 3.10.13, pytest-8.1.2, pluggy-1.5.0
rootdir: /workspaces/adding-more-data/chapter3
plugins: anyio-4.4.0
collected 5 items

test_crud.py                                              [100%]

============================== 5 passed in 0.22s ================================
```

你已经验证了你的 SQLAlchemy 类和一些辅助函数工作正常——干得好！数据库工作已完成。

### 附加资源

SQL 是数据专业人员必备的技能之一。可用的资源数量是无限的，但这里有几个入门资源：

- *Learning SQL, 3rd Edition*，作者 Alan Beaulieu (O’Reilly, 2020)
- *SQL Pocket Guide, 4th Edition*，作者 Alice Zhao (O’Reilly, 2021)

要了解更多关于 SQLAlchemy 的信息，请查看 [the official SQLAlchemy 2 documentation](https://docs.sqlalchemy.org/)。

### 扩展你的作品集项目

此脚本测试了几个数据库辅助函数。创建更多脚本以获得 *完整的测试覆盖率*，这意味着程序的每个部分代码都已被测试。（你永远不知道拼写错误会发生在哪里。）你可以在 *chapter3/complete/test_crud.py* 文件中看到额外的测试。

如果你在 **第 2 章** 中确定了不同的作品集项目，请使用以下技术继续：

- 选择一个主要用户，并扩展你的数据库以添加必要的表来支持他们想要执行的任务或解决他们的痛点。
- 建模两个或多个表的父子关系，这些表将存储与你的想法相关的数据。
- 为此项目创建一个新的 GitHub 仓库并启动一个新的 Codespace。
- 使用 DDL 脚本和数据加载脚本创建一个 SQLite 数据库，并用示例数据填充它。
- 以本章的代码为模板，创建 Python 代码以使用 SQLAlchemy 表示你的数据库，并从数据库表中检索数据。

### 总结

在本章中，你创建了数据库和用于读取它的 SQLAlchemy 代码。以下是你在本章中完成的工作：

- 你设计了数据库表及其关系。
- 你使用 SQLite 创建了数据库，并使用 SQL 命令创建了所有表。
- 你从 CSV 文件导入数据以加载表。
- 你创建了 Python 模型文件和数据库配置文件。
- 你创建了查询数据库的辅助函数。
- 你使用 pytest 对端到端的数据库功能进行了单元测试。

在 **第 4 章** 中，你将创建 FastAPI 代码来使用此数据并将其发布为 REST API。

# 第 4 章
## 开发 FastAPI 代码

在第 3 章中，你创建了数据库和访问数据库的 Python 代码。在本章中，你将在此基础代码上构建一个可工作的 API。表 4-1 列出了你将创建以满足这些用户故事的端点。

**表 4-1. SWC 幻想橄榄球 API 的端点**

| 端点描述 | HTTP 动词 | URL |
|---|---|---|
| API 健康检查 | GET | / |
| 读取球员列表 | GET | /v0/players/ |
| 读取单个球员 | GET | /v0/players/{player_id}/ |
| 读取表现列表 | GET | /v0/performances/ |
| 读取联赛列表 | GET | /v0/leagues/ |
| 读取单个联赛 | GET | /v0/leagues/{league_id}/ |
| 读取球队列表 | GET | /v0/teams/ |
| 读取计数 | GET | /v0/counts/ |

你正在为你的 API 使用版本 0。这将通知 API 消费者产品正在快速变化，他们应该注意潜在的破坏性更改——这些更改会导致功能停止工作，并可能要求消费者在其程序代码中进行更改。

### 继续你的作品集项目

图 4-1 显示了你之前看到的相同 API 组件，增加了一个：Uvicorn Web 服务器。Uvicorn 将执行你的 API 代码并与 API 请求交互。

### 本章使用的软件

本章介绍的软件将侧重于处理来自消费者的API请求。表4-2列出了你将使用的新工具。

表4-2. 本章使用的新工具

| 软件名称 | 版本 | 用途 |
| :--- | :--- | :--- |
| FastAPI | 0 | 用于构建API的Web框架 |
| FastAPI CLI | 0 | FastAPI的命令行接口 |
| HTTPX | 0 | Python的HTTP客户端 |
| Pydantic | 2 | 数据验证库 |
| Uvicorn | 0 | 用于运行API的Web服务器 |

#### FastAPI

FastAPI是一个专为构建API而设计的Python Web框架。Web框架是一组简化Web应用程序常见任务的库。其他常见的Web框架包括Express、Flask、Django和Ruby on Rails。

FastAPI旨在实现应用程序性能和开发者生产力的双重快速。由于FastAPI专注于API开发，它简化了与API构建和发布相关的多项任务：

- 它只需几行代码就能处理HTTP流量、请求/响应以及其他“管道”工作。
- 它会为你的API自动生成OpenAPI规范文件，这对于与其他产品集成非常有用。
- 它包含API的交互式文档。
- 它支持API版本控制、安全性以及许多其他功能。

正如你在完成项目组合时将看到的，所有这些功能都为你的API用户带来了益处。

与我提到的其他框架相比，FastAPI是一个相对较新的成员。它是由Sebastián Ramírez Montaño在2018年创建的一个开源项目。

FastAPI还包括FastAPI CLI。这是一个独立的Python库，用于从命令行运行FastAPI。

在撰写本文时，FastAPI的最新版本是0.x版本（例如0.115）。这个版本号很重要，因为根据语义化版本控制，0.x表示该软件可能会发生破坏性变更。

#### HTTPX

HTTPX是一个Python HTTP客户端。它类似于非常流行的requests库，但它支持*异步调用*，这允许一些任务在其他任务处理时完成。requests库仅支持*同步调用*，它们会等待收到响应后才继续。HTTPX被pytest用于测试FastAPI程序。你将在第7章中使用这个库来创建你的Python SDK。

#### Pydantic

Pydantic是一个数据验证库，它将在你构建的API中扮演关键角色。由于API用于系统间通信，其功能的一个关键部分是输入和输出的验证。API开发者和数据科学家通常需要花费大量时间编写代码来检查数据类型并验证进出API端点的值。

Pydantic是专门为解决这一重要任务而构建的。Pydantic在两个方面表现出色：它节省了开发者编写自定义Python验证代码的时间，并且Pydantic验证代码运行得更快，因为它是用Rust编程语言实现的。

除了这些好处之外，在Pydantic中定义的对象在VS Code等IDE中自动支持工具提示和提示。FastAPI使用Pydantic从Python代码生成JSON Schema表示。*JSON Schema*是一种确保JSON数据结构一致性的标准。Pydantic的这一特性使FastAPI能够自动生成*OpenAPI规范*，这是一种描述API的行业标准文件。

对于你的项目，你将使用Pydantic版本2。

#### Uvicorn

所有Web应用程序，包括API，都依赖于Web服务器来处理与处理请求和响应相关的各种管理任务。你将使用开源的Uvicorn Web服务器。Uvicorn基于*ASGI规范*，该规范提供了对*同步进程*（在等待任务执行时阻塞进程）和*异步进程*（在等待时允许另一个进程继续）的支持。

对于你的项目，你将使用Uvicorn 0.x。

### 你可以从这里开始

本章的说明假设你已经完成了第2章和第3章。如果你从本章开始编码，你需要执行几个步骤来赶上进度。首先，你需要从本书的GitHub仓库创建一个GitHub Codespace。完整说明请参见第22页的“开始使用你的GitHub Codespace”。

要赶上第3章的编码进度，你可以使用Codespace中*chapter3/complete*目录下的完整文件集。如果你使用这些文件，请在后续的设置命令中使用目录*chapter3/complete*而不是*chapter3*。

如果你在本章的任何步骤中遇到问题，末尾有一些故障排除提示。

#### 从第3章复制文件

要从上一章结束的地方继续你的项目组合，请将目录更改为*chapter4*，然后将上一章的文件复制到其中。以下显示了命令和预期输出：

```
.../portfolio-project (main) $ cd chapter4
.../chapter4 (main) $ cp ../chapter3/*.py .
.../chapter4 (main) $ cp ../chapter3/fantasy_data.db .
.../chapter4 (main) $ cp ../chapter3/requirements.txt .
.../chapter4 (main) $ ls *.*
crud.py  database.py  fantasy_data.db  models.py  readme.md  requirements.txt  test_crud.py
```

### 在你的Codespace中安装新库

在上一章中，你创建了*requirements.txt*文件并指定了使用Python的pip3包管理器安装的库。你现在将使用此过程来安装Pydantic、FastAPI和Uvicorn。

更新*requirements.txt*以匹配以下内容：

```
#Chapter 4 pip requirements
SQLAlchemy>=2.0.0
pydantic>=2.4.0
fastapi[standard]>=0.115.0
uvicorn>=0.23.0
Pytest>=8.1.0
httpx>=0.27.0
```

执行以下命令以在你的Codespace中安装新库，并验证上一章安装的库是否仍然存在：

```
pip3 install -r requirements.txt
```

你应该会看到一条消息，说明这些库已成功安装，例如：

```
Installing collected packages: uvicorn, pydantic, httpx, fastapi
Successfully installed fastapi-0.115.4 httpx-0.26.0 pydantic-2.4.2 uvicorn-0.23.2
```

### 为你的API创建Python文件

你将创建两个新的Python文件，详见表4-3。

表4-3. 第4章文件的用途

| 文件名 | 用途 |
|---|---|
| main.py | 定义路由和控制API的FastAPI文件 |
| schemas.py | 定义验证发送到API的数据的Pydantic类 |
| test_main.py | FastAPI程序的pytest文件 |

#### 创建Pydantic模式

Pydantic类定义了消费者将在其API响应中接收的数据结构。这使用了一种称为*数据传输对象*（DTO）的软件设计模式，其中你定义了在生产者和消费者之间传输数据的格式，而消费者无需了解后端格式。在你的项目组合中，后端和前端类看起来不会有显著差异，但使用DTO可以在这方面提供完全的灵活性。

虽然你使用Python代码定义这些类，并且你的代码将它们作为完整的Python对象进行交互，但消费者将在HTTP请求中以JSON对象的形式接收它们。FastAPI使用Pydantic执行*序列化*过程，即将Python对象转换为JSON以用于API响应。这意味着你不需要在Python代码中管理序列化，从而简化了你的程序。Pydantic 2是用Rust编写的，执行此任务的速度比Python快得多。除了执行此反序列化任务外，Python还在*openapi.json*文件中定义了响应格式。这是一个使用OpenAPI和JSON Schema的标准契约。这将为消费者提供多种好处，正如你将在后续章节中看到的。Pydantic将从SQLAlchemy类中获取数据并提供给API用户。

SQLAlchemy和Pydantic文档都将它们的类称为模型，这有时可能会令人困惑。对于数据科学工作来说，这尤其令人困惑，因为模型有额外的含义。为了清晰起见，本书将称Pydantic模式和SQLAlchemy模型。

创建一个包含以下内容的文件，并将其命名为*schemas.py*：

```python
"""Pydantic schemas"""
from pydantic import BaseModel, ConfigDict
from typing import List
from datetime import date

class Performance(BaseModel):
    model_config = ConfigDict(from_attributes = True)
    performance_id : int
    player_id : int
    week_number : str
    fantasy_points : float
    last_changed_date : date

class PlayerBase(BaseModel):
    model_config = ConfigDict(from_attributes = True)
    player_id : int
    gsis_id: str
    first_name : str
    last_name : str
    position : str
    last_changed_date : date

class Player(PlayerBase):
    model_config = ConfigDict(from_attributes = True)
    performances: List[Performance] = []

class TeamBase(BaseModel):
```

model_config = ConfigDict(from_attributes = True)
league_id : int
team_id : int
team_name : str
last_changed_date : date

class Team(TeamBase):
    model_config = ConfigDict(from_attributes = True)
    players: List[PlayerBase] = []

class League(BaseModel):
    model_config = ConfigDict(from_attributes = True)
    league_id : int
    league_name : str
    scoring_type : str
    last_changed_date : date
    teams: List[TeamBase] = []

class Counts(BaseModel):
    league_count : int
    team_count : int
    player_count : int

本文件中的模式（schemas）将用于构建你接下来将定义的API端点的响应。主要模式（primary schemas）直接返回给端点，而次要模式（secondary schemas）则作为主要模式的一个属性返回。例如，`/v0/players/`端点URL返回一个`Player`对象列表（主要模式），该对象具有`Player.performances`属性（次要模式）。表4-4展示了API端点与模式之间的映射关系。

表4-4. 模式到端点的映射

| 端点URL | 主要模式 | 次要模式 |
|---|---|---|
| / | 无 | 无 |
| /v0/players/ | Player | Performance |
| /v0/players/{player_id}/ | Player | Performance |
| /v0/performances/ | Performance | 无 |
| /v0/leagues/ | League | TeamBase |
| /v0/leagues/{league_id} | League | TeamBase |
| /v0/teams/ | Team | PlayerBase |
| /v0/counts/ | Counts | 无 |

`Performance`类是第一个也是最简单的模式：

class Performance(BaseModel):
    model_config = ConfigDict(from_attributes = True)
    performance_id : int
    player_id : int
    week_number : str
    fantasy_points : float
    last_changed_date : date

这个类代表了消费者将接收到的得分数据。从他们的角度来看，*表现*就是一名球员在单周比赛中发生的事情。如果你将这个类的元素与SQLAlchemy模型进行比较，你会发现它包含了`Performance`模型所包含的所有元素。

`Performance`是Pydantic `BaseModel`类的子类，它提供了许多内置功能，包括验证数据类型、将Python对象转换为JSON（序列化）、引发智能错误以及自动连接到SQLAlchemy模型。

> 请注意，各个类元素的Pydantic数据类型是用冒号赋值的，而不是SQLAlchemy使用的等号。（如果你不注意，这会让你出错。）

球员数据由两个模式表示：`PlayerBase`和`Player`。将数据拆分为两个类，允许你在某些情况下共享有限版本的数据，在其他情况下共享完整版本的数据。以下是这两个模式：

class PlayerBase(BaseModel):
    model_config = ConfigDict(from_attributes = True)
    player_id : int
    gsis_id: str
    first_name : str
    last_name : str
    position : str
    last_changed_date : date

class Player(PlayerBase):
    model_config = ConfigDict(from_attributes = True)
    performances: List[Performance] = []

表现数据只有一个`Performance`模式，但球员数据有两个模式。`PlayerBase`是`BaseModel`的子类，它包含了除一个字段外的所有球员字段：`Performance`列表。表4-4显示`PlayerBase`将作为`/v0/teams/`端点的次要模式使用。原因很简单：为了减少API调用中传输的数据量。当API用户检索`Team`模式列表时，他们希望看到该队的所有球员，而不想同时获取所有球员的所有得分表现列表。

完整的`Player`模式是`PlayerBase`的子类，并添加了`Performance`对象列表。这个模式直接用于`/v0/players/`和`/v0/players/{player_id}/`端点。在这些情况下，API用户希望获得包含球员的得分表现列表。

要查看`PlayerBase`的次要用法，请查看接下来的两个模式：

class TeamBase(BaseModel):
    model_config = ConfigDict(from_attributes = True)
    league_id : int
    team_id : int
    team_name : str
    last_changed_date : date

class Team(TeamBase):
    model_config = ConfigDict(from_attributes = True)
    players: List[PlayerBase] = []

`Team`对象包含语句`players: List[PlayerBase] = []`。如前所述，这意味着`Team.players`中的项目是更有限的`PlayerBase`模式。这就是表4-4中`/v0/teams/`端点所示的`PlayerBase`的次要用法。

下一个类是`League`模式：

class League(BaseModel):
    model_config = ConfigDict(from_attributes = True)
    league_id : int
    league_name : str
    scoring_type : str
    last_changed_date : date
    teams: List[TeamBase] = []

到现在你可能已经注意到`League.teams`包含`TeamBase`对象。这是`TeamBase`在`/v0/leagues/`端点中使用的次要用法。

最后，你将创建一个特殊用途的模式来支持`v0/counts/`端点提供的分析功能。这个模式不直接映射到数据库表，因此它不包含`model_config`元素。该模式的名称是`Counts`，它包括API中的联赛、球队和球员记录的数量：

class Counts(BaseModel):
    league_count : int
    team_count : int
    player_count : int

至此，你已经设计了将用于向API消费者发送数据的DTO（数据传输对象）。你已准备好进行最后一步：FastAPI控制器类。

#### 创建你的FastAPI控制器

既然所有部分都已在其他Python文件中就位，你可以在*main.py*中使用FastAPI功能将它们连接起来。你只需几行FastAPI代码就能完成很多工作。

创建文件，内容如下，并将其命名为*main.py*：

```python
"""FastAPI program - Chapter 4"""
from fastapi import Depends, FastAPI, HTTPException
from sqlalchemy.orm import Session
from datetime import date

import crud, schemas
from database import SessionLocal

app = FastAPI()

# Dependency
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

@app.get("/")
async def root():
    return {"message": "API health check successful"}

@app.get("/v0/players/", response_model=list[schemas.Player])
def read_players(skip: int = 0,
                 limit: int = 100,
                 minimum_last_changed_date: date = None,
                 first_name: str = None,
                 last_name: str = None,
                 db: Session = Depends(get_db)
                 ):
    players = crud.get_players(db,
                               skip=skip,
                               limit=limit,
                               min_last_changed_date=minimum_last_changed_date,
                               first_name=first_name,
                               last_name=last_name)
    return players

@app.get("/v0/players/{player_id}", response_model=schemas.Player)
def read_player(player_id: int,
                db: Session = Depends(get_db)):
    player = crud.get_player(db,
                             player_id=player_id)
    if player is None:
        raise HTTPException(status_code=404,
                            detail="Player not found")
    return player

@app.get("/v0/performances/",
          response_model=list[schemas.Performance])
def read_performances(skip: int = 0,
                      limit: int = 100,
                      minimum_last_changed_date: date = None,
                      db: Session = Depends(get_db)):
    performances = crud.get_performances(db,
                                        skip=skip,
                                        limit=limit,
                                        min_last_changed_date=minimum_last_changed_date)
    return performances

@app.get("/v0/leagues/{league_id}", response_model=schemas.League)
def read_league(league_id: int, db: Session = Depends(get_db)):
    league = crud.get_league(db, league_id = league_id)
    if league is None:
        raise HTTPException(status_code=404, detail="League not found")
    return league

@app.get("/v0/leagues/", response_model=list[schemas.League])
def read_leagues(skip: int = 0,
                 limit: int = 100,
                 minimum_last_changed_date: date = None,
                 league_name: str = None,
                 db: Session = Depends(get_db)):
    leagues = crud.get_leagues(db,
                              skip=skip,
                              limit=limit,
                              min_last_changed_date=minimum_last_changed_date,
                              league_name=league_name)
    return leagues

@app.get("/v0/teams/", response_model=list[schemas.Team])
def read_teams(skip: int = 0,
               limit: int = 100,
               minimum_last_changed_date: date = None,
               team_name: str = None,
               league_id: int = None,
               db: Session = Depends(get_db)):
    teams = crud.get_teams(db,
                           skip=skip,
                           limit=limit,
                           min_last_changed_date=minimum_last_changed_date,
                           team_name=team_name,
                           league_id=league_id)
    return teams
```

### 代码审查

让我们逐步查看 FastAPI 文件中的代码。首先从导入部分开始：

```python
from fastapi import Depends, FastAPI, HTTPException
from sqlalchemy.orm import Session
from datetime import date

import crud, schemas
from database import SessionLocal
```

- 这些是来自 FastAPI 库的方法。你将使用它们来标识此程序为 FastAPI 应用程序。
- SQLAlchemy Session 将在程序调用 *crud.py* 时使用。
- 你将使用 date 类型按最后修改日期进行查询。
- 这些导入允许 FastAPI 应用程序引用 SQLAlchemy 和 Pydantic 类。
- 这检索了用于连接 SQLite 数据库的共享 SessionLocal 类。

继续查看代码：

```python
app = FastAPI()

# Dependency
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

在 FastAPI 中，你将使用的主要类是 *FastAPI* 类。此类默认包含处理 API 所需大部分工作的功能，而无需你指定每个细节。你创建一个 FastAPI 实例并将其命名为 app。这将在 *main.py* 的其余部分中使用。当你从命令行使用 Uvicorn 执行 API 时，你将引用 `main:app`，指的是 `main.py` 中的 app 对象。

你定义了 `get_db()` 函数来创建数据库会话并在完成后关闭会话。此函数用作 `main.py` 中 API 路由的依赖项：

```python
@app.get("/")
async def root():
    return {"message": "API health check successful"}
```

下一个命令是 `@app.get("/")`，这是一个 *装饰器*。装饰器是添加在函数定义上方的语句，用于赋予其特殊属性。在这种情况下，装饰器定义了 `async def root()` 函数定义将是一个 FastAPI 请求处理器。

当消费者访问 API 的根 URL（相当于 `/`）时，将调用此函数。它将通过向消费者返回一条简单消息来充当整个 API 的健康检查。下一个语句定义了我们为你的用户故事创建的第一个端点：

```python
@app.get("/v0/players/", response_model=list[schemas.Player])
def read_players(skip: int = 0,
                limit: int = 100,
                minimum_last_changed_date: date = None,
                first_name: str = None,
                last_name: str = None,
                db: Session = Depends(get_db)
                ):
    players = crud.get_players(db,
                              skip=skip,
                              limit=limit,
                              min_last_changed_date=minimum_last_changed_date,
                              first_name=first_name,
                              last_name=last_name)
    return players
```

请记住，表 4-1 定义了我们计划作为 HTTP 动词和 URL 组合创建的端点。使用 FastAPI，这些端点（也称为 *路由*）通过每个函数上方的装饰器定义。

以下解释了如何在装饰器中指定 HTTP 动词和 URL：

- *HTTP 动词*：所有这些端点都使用 GET 动词，由 `@app.get()` 装饰器函数定义。
- *URL*：`get()` 函数的第一个参数是相对 URL。对于第一个端点，URL 是 `/v0/players/`。

装饰器的第二个参数是 `response_model=list[schemas.Player]`。这告知 FastAPI，从该端点返回的数据将是 Pydantic Player 对象的列表，如 `schemas.py` 文件中所定义。此信息将包含在 FastAPI 自动为该 API 创建的 OpenAPI 规范中。消费者可以依赖于返回的数据根据此定义是有效的。

让我们查看你装饰的函数签名：

```python
def read_players(skip: int = 0,
                  limit: int = 100,
                  minimum_last_changed_date: date = None,
                  first_name: str = None,
                  last_name: str = None,
                  db: Session = Depends(get_db)
                  ):
```

此函数中发生了几件事。从末尾开始，db 对象是由文件顶部定义的 `get_db()` 函数创建的会话。通过将函数包装在 `Depends()` 中，FastAPI 处理调用并将 Session 提供给你的函数。

接下来的两个参数是具有默认值的可选整数：`skip: int = 0`，`limit: int = 100`，`last_name`。其后是两个默认为 None 的可选字符串参数。这些都是具有定义数据类型和默认值的命名参数。FastAPI 将自动将这些参数作为查询参数包含在 API 定义中。查询参数包含在 URL 路径中，前面有一个问号，之间有一个与号。

例如，要调用此查询方法，API 消费者可以使用此请求：

- HTTP 动词：GET
- URL：`{base URL}/v0/players/?first_name=Bryce&last_name=Young`

在 `read_players()` 函数体内，FastAPI 调用你在 `crud.py` 中定义的 `get_players()` 函数。它正在执行数据库查询。players 对象接收该函数调用的结果。FastAPI 验证此对象是否与定义 `list[schemas.Player]` 匹配。如果匹配，FastAPI 使用 Pydantic 将 Python 对象序列化为文本 JSON 字符串，并将响应发送给消费者。

下一个端点添加了两个额外的 FastAPI 功能：

```python
@app.get("/v0/players/{player_id}", response_model=schemas.Player)
def read_player(player_id: int,
                db: Session = Depends(get_db)):
    player = crud.get_player(db,
                             player_id=player_id)
    if player is None:
        raise HTTPException(status_code=404,
                            detail="Player not found")
    return player
```

首先，URL 路径包含 {player_id}。这是一个 *路径参数*，它是包含在 URL 路径中的 API 请求参数，而不是像查询参数那样用问号和与号分隔。以下是 API 消费者可能调用此端点的示例：

- *HTTP 动词*：GET
- *URL*：{base URL}/v0/players/12345?skip=10&limit=50

该函数检查辅助函数是否返回了任何记录，如果没有，则引发 *HTTPException*。这是 Web 应用程序用于传达状态的标准方法。使用标准 HTTP 状态码与消费者通信是良好的 RESTful API 设计。这使得操作更可预测和可靠。此端点返回 HTTP 状态码 404，即 *未找到* 代码。它添加了未找到的项目是正在搜索的玩家的附加消息。

接下来的四个端点没有使用任何新功能。但它们共同完成了我们为你的第一个 API 包含的所有用户故事：

```python
@app.get("/v0/performances/",
          response_model=list[schemas.Performance])
def read_performances(skip: int = 0,
                     limit: int = 100,
                     minimum_last_changed_date: date = None,
                     db: Session = Depends(get_db)):
    performances = crud.get_performances(db,
                                        skip=skip,
                                        limit=limit,
                                        min_last_changed_date=minimum_last_changed_date)
    return performances
```

```python
@app.get("/v0/leagues/{league_id}", response_model=schemas.League)
def read_league(league_id: int, db: Session = Depends(get_db)):
    league = crud.get_league(db, league_id=league_id)
    if league is None:
        raise HTTPException(status_code=404, detail="League not found")
    return league
```

```python
@app.get("/v0/leagues/", response_model=list[schemas.League])
def read_leagues(skip: int = 0,
                 limit: int = 100,
                 minimum_last_changed_date: date = None,
                 league_name: str = None,
                 db: Session = Depends(get_db)):
```

### 测试你的 API

你将使用 pytest 来测试你的 *main.py* 文件。与上一章的 *crud.py* 文件类似，你将测试每个 API 端点是否返回了正确数量的记录。记录的数量可以通过第 36 页“加载你的数据”中的 SQL 查询来验证。

要为你的 API 实现测试，请创建一个包含以下内容的文件，并将其命名为 *test_main.py*：

```python
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)

# test the health check endpoint
def test_read_main():
    response = client.get("/")
    assert response.status_code == 200
    assert response.json() == {"message": "API health check successful"}

# test /v0/players/
def test_read_players():
    response = client.get("/v0/players/?skip=0&limit=10000")
    assert response.status_code == 200
    assert len(response.json()) == 1018

def test_read_players_by_name():
    response = client.get("/v0/players/?first_name=Bryce&last_name=Young")
    assert response.status_code == 200
    assert len(response.json()) == 1
    assert response.json()[0].get("player_id") == 2009

# test /v0/players/{player_id}/
def test_read_players_with_id():
    response = client.get("/v0/players/1001/")
    assert response.status_code == 200
    assert response.json().get("player_id") == 1001

# test /v0/performances/
def test_read_performances():
    response = client.get("/v0/performances/?skip=0&limit=20000")
    assert response.status_code == 200
    assert len(response.json()) == 17306

# test /v0/performances/ with changed date
def test_read_performances_by_date():
    response = client.get(
        "/v0/performances/?skip=0&limit=20000&minimum_last_changed_date=2024-04-01"
    )
    assert response.status_code == 200
    assert len(response.json()) == 2711

# test /v0/leagues/{league_id}/
def test_read_leagues_with_id():
    response = client.get("/v0/leagues/5002/")
    assert response.status_code == 200
    assert len(response.json()["teams"]) == 8

# test /v0/leagues/
def test_read_leagues():
    response = client.get("/v0/leagues/?skip=0&limit=500")
    assert response.status_code == 200
    assert len(response.json()) == 5

# test /v0/teams/
def test_read_teams():
    response = client.get("/v0/teams/?skip=0&limit=500")
    assert response.status_code == 200
    assert len(response.json()) == 20

# test /v0/teams/
def test_read_teams_for_one_league():
    response = client.get("/v0/teams/?skip=0&limit=500&league_id=5001")
    assert response.status_code == 200
    assert len(response.json()) == 12

# test the count functions
def test_counts():
    response = client.get("/v0/counts/")
    response_data = response.json()
    assert response.status_code == 200
    assert response_data["league_count"] == 5
    assert response_data["team_count"] == 20
    assert response_data["player_count"] == 1018
```

该文件以导入语句和创建 TestClient 类开始：

```python
from fastapi.testclient import TestClient ❶
from main import app ❷

client = TestClient(app) ❸
```

❶ TestClient 是一个特殊的类，它允许在不运行 Web 服务器的情况下测试 FastAPI 程序。

❷ 这引用了你在 *main.py* 中创建的 FastAPI 对象。

❸ 此语句创建了一个 TestClient，它将测试你的应用程序。

来看几个测试函数：

```python
#test the health check endpoint
def test_read_main():
    response = client.get("/")
    assert response.status_code == 200
    assert response.json() == {"message": "API health check successful"}
```

此函数使用 TestClient 模拟对根路径的 API 调用。然后，它检查 HTTP 状态码是否为 200，这表示请求成功。接下来，它查看 API 返回的 JSON 值，并检查其是否与提供的 JSON 值匹配。

下一个测试函数增加了更多功能：

```python
#test /v0/players/
def test_read_players():
    response = client.get("/v0/players/?skip=0&limit=10000")
    assert response.status_code == 200
    assert len(response.json()) == 1018
```

请注意，传递给 get() 语句的 URL 使用了 skip 和 limit 参数。第二个 assert 语句检查 API 返回的玩家列表的长度，以确保其恰好为 1018。

另一个测试函数测试按名称搜索玩家。虽然数据库并未强制玩家名称的唯一性，但重复的玩家名称很少见，并且通常使用名称来识别玩家。

这种不带键的搜索支持第 1 章为 AI 推荐的设计：

```python
def test_read_players_by_name():
    response = client.get("/v0/players/?first_name=Bryce&last_name=Young")
    assert response.status_code == 200
    assert len(response.json()) == 1
    assert response.json()[0].get("player_id") == 2009
```

这增加了两个 assert 语句：一个确保此查询只返回了一条记录（毕竟只有一个 Bryce Young），另一个确保 player_id 是正确的。

完整的文件总共包含 11 个测试。要执行测试，请输入以下命令：

```
.../chapter4 (main) $ pytest test_main.py
============================= test session starts ==============================
platform linux -- Python 3.10.14, pytest-8.1.2, pluggy-1.4.0
rootdir: /workspaces/portfolio-project/chapter4
plugins: anyio-3.4.4.0

collected 11 items

test_main.py                                      [100%]

============================== 11 passed in 1.01s ===============================
```

你已经验证了你的 FastAPI 程序可以与 pytest 一起工作。现在是时候尝试使用 Web 服务器了。

### 启动你的 API

这是你一直等待的时刻：是时候运行你的 API 了。从命令行输入以下命令：

```
.../chapter4 (main) $ fastapi run main.py
```

你将看到应用程序启动，如图 4-2 所示。

![](img/d6005007b5f5096c0499d13687af8e91_99_0.png)

图 4-2. 从命令行运行的 FastAPI

在 Codespaces 中，你还会看到一个对话框，显示“你运行在端口 8000 上的应用程序可用”，如图 4-3 所示。

![](img/d6005007b5f5096c0499d13687af8e91_99_1.png)

图 4-3. Codespaces 浏览器窗口弹出

点击“在浏览器中打开”以在你的 Codespaces 之外打开一个浏览器标签页。此浏览器将显示一个以 *app.github.dev* 结尾的基础 URL，其中包含你在 Codespaces 上运行的 API 的响应。你应该在 Web 浏览器中看到以下健康检查消息：

```json
{"message":"API health check successful"}
```

这确认了你的 API 正在运行，这是一个很好的开始。

下一个测试是调用一个检索数据的端点。尝试通过将以下内容复制并粘贴到浏览器中基础 URL 的末尾来实现：*/v0/performances/?skip=0&limit=1*。例如，完整的 URL 可能是 *https://happy-pine-tree-1234-8000.app.github.dev/v0/performances/?skip=0&limit=1*。

如果一切正常，你应该在浏览器中看到以下数据：

```json
[{"performance_id":2501,"player_id":1001,"week_number":"202301",
"fantasy_points":20.0,"last_changed_date":"2024-03-01"}]
```

本章涵盖的内容很多，因此可能会出现错误，或者你可能没有得到成功的结果。别担心，这种情况我们所有人都会遇到。以下是一些关于如何排查你遇到的任何问题的建议：

-   再次运行 `pip3 install -r requirements.txt` 命令，确保你拥有所有更新的软件。
-   花点时间验证浏览器地址栏中的路径。细节很重要，比如斜杠和问号。
-   查看命令行，查看 FastAPI 抛出的任何错误。
-   要验证你的 FastAPI 和 Uvicorn 环境，尝试创建一个简单的 API，例如来自 [FastAPI 官方教程](https://fastapi.tiangolo.com/tutorial/) 的 API。
-   如果由于文本换行导致格式错误，请对照 GitHub 仓库中的文件进行检查。

如果这个第一个 API 端点对你有效，请在浏览器中尝试 [表 4-1](https://example.com) 中的更多 URL，以验证你是否已完成所有用户故事。恭喜，你是一名 API 开发者了！

### 附加资源

要探索本书之外的 FastAPI，官方的 [FastAPI 教程](https://fastapi.tiangolo.com/tutorial/) 和 [FastAPI 参考文档](https://fastapi.tiangolo.com/) 都非常有用。

要了解使用 FastAPI 构建项目的方方面面，我推荐 Bill Lubanovic 的 *FastAPI：现代 Python Web 开发*（O'Reilly，2023）。

要获取来自官方 FastAPI 专家的实用技巧列表，请查看 [Marcelo Trylesinski 的 FastAPI 技巧](https://example.com)。

官方的 [Pydantic 2.4 文档](https://docs.pydantic.dev/) 提供了本章中使用的特定版本 Pydantic 的信息。

官方的 [Uvicorn 文档](https://www.uvicorn.org/) 包含更多关于此软件功能的信息。

### 扩展你的项目组合

有几种方法可以基于你在本章中学到的内容进行扩展：

-   通过创建新测试来了解更多关于 pytest 的知识。添加测试以验证次要类是否正确检索数据将是一个很好的起点。
-   识别用户可能想要使用的其他参数。在 FastAPI 程序、模式和辅助函数中实现它们。
-   如果你在前面的章节中一直在开发自己的 API 项目，请为其实现 Pydantic 和 FastAPI 代码。

### 总结

在本章中，你完成了 SWC 梦幻足球 API 的 API 功能。你完成了以下工作：

-   你安装了 FastAPI、SQLAlchemy、Pydantic 和 Uvicorn，以及几个支持库。
-   你定义了 Pydantic 模式来表示你的 API 消费者希望接收的数据。
-   你创建了一个 FastAPI 程序来处理消费者请求并返回数据响应，将所有内容联系在一起。
-   你使用 pytest 测试了 API，然后在 Web 服务器上成功运行了它。

在第 5 章中，你将使用 FastAPI 的内置功能记录你的 API。

# 第 5 章
## 记录你的 API

> 文档是开发者了解你的 API 的地方。无论你是提供一个简单的 README 文件，还是为你的开发者开发一个完整的网站，清晰地记录他们如何最有效地使用你的 API 都至关重要。
—Brenda Jin、Saurabh Sahni 和 Amir Shevat，《设计 Web API》（O'Reilly，2018）

在第 4 章中，你创建了第一个 API 来满足第 1 章中确定的用户故事。你为这些用户开发的主要用户是数据科学用户和建议网站提供商。该 API 将使他们能够使用 SportsWorldCentral（SWC）梦幻数据创建分析产品，例如仪表板、图表和模型。现在你将创建文档来帮助他们使用你的 API。文档和软件开发工具包（SDK）等功能可以改善你的技术用户的 *开发者体验*（DX）。

### 发送信任信号

你的 API 文档的一项重要工作是向潜在的 API 消费者发送信任信号。如果他们不信任你，他们就不会使用你的 API。如果 API 消费者打算多次调用你的 API，他们将构建一个 *集成*，这基本上是重复调用你的代码的代码。对于 SWC API，这可能是一个梦幻建议网站，该网站将把 SWC 添加到其支持的网站列表中。另一个例子是一个数据科学用户，他将安排一个提取、转换、加载（ETL）过程，每周获取最新的统计数据。

这些重复用户在考虑使用你的 API 时会问以下问题：我能指望你吗？你的 API 在一个月后还能为我服务吗？一年后呢？

许多公共 API 网站给人一种陈旧、被忽视的感觉。它们有几年前的博客文章，有帖子得不到回复的留言板，或者有过时的功能路线图。如果你的文档是一个鬼城，潜在用户就会去别处。

你可以通过确保你的反馈机制是最新的，并且任何问题都得到快速回复，来向这些用户发送信任信号。当前的发布历史和清晰的版本控制策略也是良好活跃度的标志。

数据科学用户可能正在寻找一次性数据加载，对长期支持兴趣不大。他们可能会问不同的问题：我能信任你的数据吗？定义与内容匹配吗？你的数据质量如何？通过说明有关数据质量的信息，并对更新频率做出具体承诺，向这些用户发送信任信号。

### 制作优秀的 API 文档

当你开始为新的 API 编写文档时，可以从本节讨论的核心功能开始。这些功能为用户提供了完成工作所需的内容。随着你的 API 的成熟，继续改进文档并添加使你的 API 与竞争对手区分开来的功能。

#### 核心功能

所有 API 文档都应包含一些核心功能。没有这些基础知识，API 不太可能被许多消费者使用。它们允许用户了解 API 的价值，获取地址和任何必要的授权信息，并轻松测试 API。服务条款和反馈机制确保用户正确使用 API，并知道在哪里寻求帮助。以下是期望某人使用 API 的核心功能：

*入门指南*
这是一个概述或介绍，解释 API 的目的以及消费者如何与之交互。它还提供 API 的地址、安全要求以及请求用户 ID 或 API 密钥的说明。

*端点定义*
这些解释了每个端点的目的，以及请求、响应和任何错误的格式。端点是 API 用户将要调用的完整地址和资源名称。例如，https://api.sportsworldcentral.com/v0/players 是一个返回玩家列表的端点。

*OAS 文件*
OpenAPI 规范（OAS）文件是一个机器可读的文件，定义了连接说明和端点定义。

*服务条款*
这些解释了 API 的允许使用方式以及适用的任何速率限制或限制。

*反馈机制*
为了让人们使用你的 API，他们需要有一种方法来联系并提出问题。一些常见的方法包括支持电子邮件地址、联系表单和 GitHub 问题跟踪器。

*SDK*
通过使用流行的编程语言创建 SDK，API 提供者可以使消费者使用 API 的过程变得更加容易。这些可以帮助强制执行 API 的负责任使用，减少一些常见问题，例如过度使用。如果 API 的主要用户是数据科学家，这将大大简化使用你的 API 的过程。你将在 [第 7 章](#) 中为你的 API 创建一个 SDK。

#### 附加功能

除了基础知识之外，还有其他一些项目通过简化使用 API 的过程或使其更容易尝试来改善 API 的 DX：

*示例程序代码*
这些是使用流行软件语言的代码片段示例，演示了如何正确使用 API。

*交互式文档*
交互式文档允许用户向开发环境提交示例 API 调用，以获得使用 API 的实践经验。Swagger UI 用于为 FastAPI 项目生成交互式文档。

*沙盒环境*
超越交互式文档，一个功能齐全的沙盒环境将使开发人员能够在保存示例数据的环境中提交多个 API 调用。例如，他们可能使用一个 API 调用创建一个订单，然后使用另一个 API 调用检索订单的结果。

*附加功能*
API 提供者提供了各种其他额外功能。一个越来越受欢迎的功能是创建 *Postman 集合*，其中包括可以使用 Postman API 测试工具运行的示例请求和测试。

其中一些需要投入时间和资源来创建，并且随着API的变更也需要持续更新。这通常是专门的开发者关系（devrel）人员的职责。API提供者在投入资源之前，必须考虑API的商业价值。

高级功能可以显著减少消费者使用API时面临的障碍，并帮助他们快速上手。有时这被称为缩短*首次调用成功时间*（TTHW）。潜在消费者能用你的API快速构建一个基础原型，他们就越有可能使用它。

### 审阅API文档示例

浏览一些真实的API文档将展示前面提到的特性。这些示例说明了一些核心功能和额外功能。

#### Sleeper应用

Sleeper应用是一个真实的梦幻橄榄球联盟托管平台，就像你想象中的SportsWorldCentral。它的[API文档](https://example.com)展示了文档的几个基本特性（图5-1）。

*图5-1. 核心功能：入门页面*

着陆页提供了一些关于使用API的基本信息，包括认证要求（无需认证）和一般使用限制（每分钟少于1,000次API调用）。文档提供了搜索功能和显示主要端点和错误的导航栏。图5-2展示了Drafts端点更详细的信息。

图5-2. 核心功能：端点定义

此页面包含生产环境API URL以及HTTP动词和必需参数。右侧列展示了一个示例API调用及其JSON格式的输出。

#### MyFantasyLeague

MyFantasyLeague是一个提供全功能开发者门户的梦幻联盟托管平台，以其为开发者提供高质量支持而闻名。

欢迎页面首先关注API版本的发布说明（图5-3）。它提供了指向请求参考页面和示例代码的链接，然后显著展示了使用API的服务条款。

欢迎来到MYFANTASYLEAGUE.COM开发者计划！

我们感谢您对MyFantasyLeague.com开发者计划的兴趣。本计划的目标是为我们社区提供工具，以增强整个MFL用户群的整体体验和乐趣。如果您是开发者，这些页面应为您提供使用MFL平台创建应用程序和其他增强功能所需的所有信息。

新功能！有关于2022赛季变更的列表，请查看发布说明（最后更新于2022年7月25日）。2020年发布说明在此，2019年发布说明在此。

以下是总体信息。您可以在请求参考页面上获取所有可用调用的详细信息，查看示例代码或测试请求。

图5-3. MyFantasyLeague欢迎页面

从欢迎页面点击“测试请求”链接，将带您进入交互式API文档（图5-4）。交互式API文档和沙盒环境有什么区别？交互式文档支持测试API调用，但它不会在测试调用之间存储结果。沙盒环境会跟踪之前的API调用，允许您一起测试多个任务。

#### Yahoo!梦幻橄榄球

Yahoo!是另一个提供详细[API文档](https://developer.yahoo.com/fantasy/)的梦幻橄榄球联盟托管平台。Yahoo!提供了用于访问其API的PHP示例代码。此示例代码提供了关于认证的详细说明，这可能特别棘手（图5-5）。

*图5-5. 额外功能：示例程序代码*

### 查看API的内置文档

在[第4章](https://www.oreilly.com/library/view/building-web-apis/9781492057888/)中，您构建了一个具有端点以满足最高优先级用例的API。在本章中，您将查看API的内置文档。您还将对API代码进行一些更新以改进文档。

### 您可以从这里开始

本章中的说明假设您已完成第2、3和4章。如果您从本章开始编码，您需要执行几个步骤来跟上进度。首先，您需要从本书的GitHub仓库创建一个GitHub Codespace。完整说明可在第22页的“开始使用您的GitHub Codespace”中找到。

要跟上之前章节的编码，您可以使用Codespace中*chapter4/complete*目录中的完整文件集。如果您使用这些文件，请在后续的设置命令中使用*chapter4/complete*目录。

#### 从第4章复制文件

要继续您的作品集项目，从上一章停止的地方继续，请将目录更改为*chapter5*，然后将上一章的文件复制到其中。以下显示了命令和预期输出：

```
.../portfolio-project (main) $ cd chapter5
.../chapter5 (main) $ cp ../chapter4/*.py .
.../chapter5 (main) $ ../chapter4/fantasy_data.db
.../chapter5 (main) $ cp ../chapter4/requirements.txt .
.../chapter5 (main) $ ls *.*
crud.py  database.py  fantasy_data.db  main.py  models.py  readme.md
requirements.txt  schemas.py  test_crud.py  test_main.py
```

现在使用`fastapi dev`而不是上一章使用的`fastapi run`来启动您的API。这告诉FastAPI在您对程序代码进行任何更改时自动重新加载应用程序：

```
.../chapter5 (main) $ fastapi dev main.py
INFO:     Will watch for changes in these directories:
          ['/workspaces/portfolio-project/chapter5']
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process [9999] using WatchFiles
INFO:     Started server process [9999]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
```

您将看到一个对话框，显示“您在端口8000上运行的应用程序可用”，如图5-6所示。

*图5-6. Codespaces浏览器窗口弹出*

点击“在浏览器中打开”以在Codespaces外部打开一个浏览器标签页。此浏览器将显示一个以*app.github.dev*结尾的基础URL，其中包含您在Codespaces上运行的API的响应。您应该在Web浏览器中看到以下健康检查消息：

```json
{"message":"API health check successful"}
```

### 文档选项1：Swagger UI

我将比Redoc文档更详细地介绍Swagger UI文档，因为前者允许您测试您的API。要查看您API的Swagger UI交互式API文档，请将以下内容复制并粘贴到浏览器中基础URL的末尾：*/docs*。例如，浏览器中的完整URL可能是[https://happy-pine-tree-1234-8000.app.github.dev/docs](https://happy-pine-tree-1234-8000.app.github.dev/docs)。您应该看到如图5-7所示的文档。

您可能从上一章的表4-1中认出了这个端点列表。您可以看到您在API中实现的所有端点都列在这里。您可以点击其中任何一个端点来展开该端点的特定部分并与之交互。

图5-7. 初始Swagger UI交互式文档

点击显示“Get /v0/players/{player_id}”的栏，然后点击“Try it out”按钮。此按钮更改为Cancel，如图5-8所示。

图5-8. 展开的端点部分，上半部分

参数部分包括为此端点定义的player_id参数。此参数是必需的，其数据类型为整数，并且是一个路径参数，这意味着当调用此API时，URL路径包含player_id值，如端点定义所示。图5-9显示了此端点部分的下半部分。

图5-9. 展开的端点部分，下半部分

此部分描述了消费者应计划的两个预期响应。如果对此端点的请求成功，将返回HTTP状态码200（成功响应），并且响应体将采用以下格式：

```json
{
    "player_id": 0,
    "gsis_id": "string",
    "first_name": "string",
    "last_name": "string",
    "position": "string",
    "last_changed_date": "2024-04-27"
}
```

然而，如果请求无效，消费者将收到一个HTTP状态码为422（无法处理的内容）的响应，以及以下格式的错误信息：

```json
{
    "detail": [
        {
            "loc": [
                "string",
                0
            ],
            "msg": "string",
            "type": "string"
        }
    ]
}
```

要与交互式文档进行交互，请点击“执行”按钮。你应该会看到如图5-10所示或类似的错误结果。

![](img/d6005007b5f5096c0499d13687af8e91_113_0.png)

图5-10. Player端点错误信息

文档强制要求了必需的`player_id`参数，并显示了消息“未提供必填字段。”在`player_id`字段中输入值1385，然后再次点击“执行”。此请求应该会成功，网页的“响应”部分应与图5-11类似。

![](img/d6005007b5f5096c0499d13687af8e91_114_0.png)

页面的这一部分显示了关于文档构建的HTTP请求以及你的API返回的HTTP响应的有用信息。

首先，查看响应。在curl部分，文档显示了可用于调用此API的命令行语句。这有助于理解由你之前输入的参数构建的确切HTTP请求。（cURL是一个常用的命令行工具，用于向Web应用程序和API发出HTTP请求。）你可以将该URL复制到浏览器地址栏中，直接进行相同的API调用。

请记住，端点是HTTP动词和URL的组合。在图5-11中，HTTP动词是GET，如文档所示。URL指向Codespaces生成的地址。

在“请求URL”部分，你会看到不带HTTP动词的URL。请注意，URL的末尾是`v0/players/1385`。这与我们程序代码和之前文档中预期的`/v0/players/{player_id}`相匹配。由于`player_id`是路径参数，它被添加到URL的末尾。

现在让我们看看响应。在“服务器响应”下，你会看到收到的响应是HTTP 200，这是一个成功的响应。“响应正文”显示了API返回的JSON数据。它与Player对象的格式匹配，并包含player_id为1385的数据，这正是你在路径参数中输入的值。它还包括与此Player关联的Performance记录。

“响应头”部分显示了HTTP头信息，这是API随响应正文一起发送的附加元数据。如果你直接在浏览器中调用API，这些信息是看不到的。

正如你所见，这个交互式API文档功能非常强大。它与本章中在真实世界梦幻联赛主机上演示的任何API文档的功能相比毫不逊色。由于你并非自己创建此代码，那么它来自哪里呢？此文档由Swagger UI生成，这是一个由SmartBear软件公司主导的开源项目。多年来，Swagger UI在API文档中被广泛使用。很多时候，当人们使用“API文档”这个术语时，他们指的就是Swagger UI。毫不夸张地说，这个开源项目在推动REST API作为IT行业核心技术的普及方面功不可没。

Swagger UI包含在FastAPI代码中。它从名为`openapi.json`的OpenAPI规范（OAS）文件自动生成此文档，该文件链接在本页标题下方。FastAPI从`main.py`代码自动生成此OAS文件。

如果你查看你在第4章开发的`main.py`中的端点定义，你会看到以下内容：

```python
@app.get("/v0/players/{player_id}", response_model=schemas.Player)
```

再次查看图5-8，你可以看到HTTP动词、URL和路径参数是从`@app.get("/v0/players/{player_id}")`生成的。

查看图5-9，你可以看到“成功响应”定义是从你在`schemas.py`中定义的Pydantic模式`Player`生成的。你花费时间定义Python代码的每个部分，在这个精心构建的API中持续获得回报。

### 文档选项2：Redoc

除了Swagger UI，FastAPI还包含第二个API文档选项：Redoc。Redoc是一个由Redocly主导的开源API文档产品。

要查看你的API的Redoc API文档，请在浏览器中将以下内容复制并粘贴到基础URL的末尾：`/redoc`。例如，完整的URL可能是浏览器中的`https://happy-pine-tree-1234-8000.app.github.dev/redoc`。点击左侧导航窗格中的“Read Player”。你应该会看到如图5-12所示的文档。

![](img/d6005007b5f5096c0499d13687af8e91_116_0.png)

如你所见，Redoc文档具有吸引人的三栏布局，左侧导航栏中包含API端点以及搜索功能。中间栏包含关于端点的大部分信息，包括参数、响应和错误。右栏显示成功（200）和错误（422）响应的示例响应正文。

总的来说，文档内容与Swagger UI非常相似，因为两者都是从同一个OAS文件生成的。两个内置文档选项在功能上的最大区别在于，FastAPI中包含的Redoc库不提供提交API请求的方法。因此，它不是一个交互式选项。

Redoc相对于Swagger UI有什么优势？在我看来，Redoc的移动浏览器布局比Swagger UI更具吸引力。虽然我通常不认为移动功能对于像API文档这样的技术参考页面很重要，但这对某些组织可能很重要。此外，Redoc的布局和外观可能更受青睐。

### 使用你的OpenAPI规范文件

尽管这些文档页面相当令人印象深刻，但没有OAS文件它们就毫无意义。这是字面意思，因为FastAPI和Pydantic在`/openapi.json`路径生成OAS文件，而Redoc和Swagger UI从该文件生成它们的文档。

但OAS文件不仅仅是生成文档的一种方式：它是一个强大的API定义标准，允许许多其他工具与你的API交互。一个简单的例子是，在第三部分，你将创建一个自定义操作，使ChatGPT能够使用来自你的API的数据回答问题。它为此需要什么信息？你的OAS文件。这只是OAS文件用途的冰山一角。OpenApi.Tools网站列出了代码生成器、数据验证器、SDK生成器、模拟服务器以及十几个其他使用OAS文件的工具类别。

多年来，软件开发行业一直分裂在相互竞争的供应商特定API规范和响应格式之间。Swagger规范于2015年由Swagger开源，2017年，几家公司和团体在API战略与实践会议上联合推动OAS成为REST API规范的事实标准。（巧合的是，我是那次会议的演讲者，并目睹了事件的展开。）当时，Bill Doerrfield总结说数据格式战争已经结束。你将在第13章读到更多来自Doerrfield的内容。

OAS格式相当广泛，因此本章将重点介绍在FastAPI中实现的项目。要查看你的API的原始OAS文件，请在浏览器中将以下内容复制并粘贴到基础URL的末尾：`/openapi.json`。例如，完整的URL可能是浏览器中的`https://happy-pine-tree-1234-8000.app.github.dev/openapi.json`。你应该会看到原始的JSON文件，它以`{"openapi":"3.1.0","info":{"title":"FastAPI","version":"0.1.0"},"paths":...`开头。

OAS 文件定义了一个单一的 API，但 OpenAPI 倡议组织正在开发一个名为 Arazzo 的新规范，该规范将定义涉及一系列 API 调用的工作流。该规范的一个潜在用例是为基于大语言模型（LLMs）的生成式 AI 应用提供辅助。有关这些应用的更多信息，请阅读本书的第三部分。

要理解此文件的结构，您需要在某个能以更易读格式格式化 JSON 的地方查看该文件。两种便捷的方法是安装一个 JSON 格式化浏览器扩展程序，或者在您的 IDE 中打开该文件。如果您保存文件并在 VS Code 中打开它，可以从上下文菜单中选择“格式化文档”来查看格式化后的 JSON。使用浏览器扩展程序格式化 JSON 有一个优势：当您对修改 JSON 文件的 API 进行更改时，可以刷新并查看这些更改，而无需反复下载文件。我通常会安装一个浏览器扩展程序，以便于查看 API 响应。让我们看一下 `openapi.json` 文件层次结构的前两层：

```json
{
    "openapi": "3.1.0", ❶
    "info": { ❷
        "title": "FastAPI",
        "version": "0.1.0"
    },
    "paths": { ❸
        "/": {},
        "/v0/players/": {},
        "/v0/players/{player_id}": {},
        "/v0/performances/": {},
        "/v0/leagues/{league_id}": {},
        "/v0/leagues/": {},
        "/v0/teams/": {},
        "/v0/counts/": {}
    },
    "components": { ❹
        "schemas": {
            "Counts": {},
            "HTTPValidationError": {},
            "League": {},
            "Performance": {},
            "Player": {},
            "PlayerBase": {},
            "Team": {},
            "TeamBase": {},
            "ValidationError": {}
        }
    }
}
```

❶ 这是一个包含 OpenAPI 规范版本的字符串。对于您的 API，版本是 3.1.0，该版本于 2021 年发布。

❷ 此字段是一个 Info 对象，提供关于 API 的元数据。API 的标题和版本是必填字段，在此示例中已填充。可选字段包括摘要、描述、服务条款、联系信息和许可证。

❸ 此字段包含路径列表，这些路径是 API 端点的相对 URL。您可能会注意到此列表不包含 HTTP 动词，而动词构成了 API 端点的另一半。动词和附加细节包含在路径对象的下一级中。

❹ 此字段可以包含各种可在 OAS 其他部分引用的可重用项目。在此示例中，它包含模式（schemas），即 API 使用的数据结构。

要查看某个路径的详细信息，请展开 `/v0/players/{player_id}` 项。此路径对象只有一个字段：`get`，它是一个操作对象。展开 `get`，您应该会看到以下内容：

```json
"/v0/players/{player_id}": {
    "get": {
        "summary": "Read Player",
        "operationId": "read_player_v0_players__player_id__get",
        "parameters": [
            {
                "name": "player_id",
                "in": "path",
                "required": true,
                "schema": {
                    "type": "integer",
                    "title": "Player Id"
                }
            }
        ],
        "responses": {
            "200": {
                "description": "Successful Response",
                "content": {
                    "application/json": {
                        "schema": {
                            "$ref": "#/components/schemas/Player"
                        }
                    }
                }
            },
            "422": {
                "description": "Validation Error",
                "content": {
                    "application/json": {
                        "schema": {
                            "$ref": "#/components/schemas/HTTPValidationError"
                        }
                    }
                }
            }
        }
    }
}
```

❶ 您会认出此部分包含图 5-9 中 Swagger UI 显示的信息。Swagger UI 是从 OAS 文件的这一部分生成这些信息的。

❷ 这是一个操作标识符。它在 Swagger UI 中没有显示，但一些工具在处理 OAS 时会使用它。这对于将处理该文件的生成式 AI 应用也很有用。

❸ 这是对在 Components 部分定义的 Player 模式的引用。这些引用允许在 OAS 中定义一次数据结构，并在文件的其他部分引用它们。

### 继续您的项目组合

尽管 OAS 文件中生成的默认信息非常强大，但您可以通过更新生成它的 FastAPI 代码使其更加完整。

表 5-1 总结了您将通过修改项目中的 `main.py` 文件对 OAS 文件进行的增强。

**表 5-1. OAS 文件的更新**

| 进行的更新 | main.py 中的更改 | 受影响的 OAS 字段 |
| :--- | :--- | :--- |
| 添加 API 标题、版本、描述 | 向 FastAPI() 构造函数添加元素 | info |
| 添加路径摘要 | 向路径函数装饰器添加参数 | paths |
| 添加详细的路径描述 | 向路径函数装饰器添加参数 | paths |
| 添加路径标签以在 Swagger UI 中对端点进行分组 | 向路径函数装饰器添加参数 | paths |
| 添加唯一的路径操作 ID | 更新内置的操作 ID | paths |
| 为查询参数添加描述 | 更新 FastAPI 函数中的参数 | parameters |

#### 向 OAS info 对象添加详细信息

OAS info 字段包含有关整个 API 的信息。当前 OAS 文件中的默认信息非常通用。您将添加有助于 API 消费者理解其目的的内容。这涉及对 FastAPI() 构造函数的更改。

打开 `main.py` 文件，并对初始应用程序构造函数进行以下更新：

```python
api_description = """ ①
This API provides read-only access to info from the SportsWorldCentral
(SWC) Fantasy Football API.
The endpoints are grouped into the following categories:

##### Analytics
Get information about the health of the API and counts of leagues, teams,
and players.

#### Player
You can get a list of NFL players, or search for an individual player by
player_id.

#### Scoring
You can get a list of NFL player performances, including the fantasy points
they scored using SWC league scoring.

#### Membership
Get information about all the SWC fantasy football leagues and the teams in them.
"""

# FastAPI constructor with additional details added for OpenAPI Specification
app = FastAPI(
    description=api_description, ②
    title="Sports World Central (SWC) Fantasy Football API", ③
    version="0.1" ④
)
```

请注意您更改的以下项目：

- ① 第一个新语句是创建 `api_description` 变量，其中包含 API 的描述。三个引号用于包含多行字符串。
- ② 您将该 `api_description` 传递给应用程序构造函数。
- ③ 您还为应用提供了一个标题。
- ④ 您为应用提供了一个版本。请注意，您使用的是版本 0.1。主版本号 0 表示仍可能发生破坏性更改，并且与 API URL 中的 V0 一致。我通常将所有新的 API 项目从零版本开始。次版本号 1 表示这是此 API 的第一个发布版本。

### 添加标签以对路径进行分类

现在您转向对每个单独端点的更改，这些端点由 OAS 文件中的路径对象描述。对路径的第一个更改是添加标签，标签是可用于多种目的的通用属性。在这种情况下，添加它们的原因是 Swagger UI 使用它们将 API 路径分组在一起。当 API 有几十个端点时，这对消费者非常有帮助。要进行此更改，您将向路径函数装饰器添加另一个元素。

以下是 *main.py* 中 `@app.get("/v0/players/{player_id}")` 装饰器的更改示例。对此装饰器进行以下更改：

```python
@app.get("/v0/players/{player_id}",
         response_model=schemas.Player,
         tags=["player"]) ❶
```

❶ 此标签将用于将端点分组到类别中。

您已经更新了一个端点。现在使用表 5-2 中的标签值来更新 *main.py* 中的端点。

**表 5-2. main.py 中端点的标签**

| 端点 | 标签 |
|---|---|
| / | analytics |
| /v0/players/ | player |
| /v0/players/{player_id} | player |
| /v0/performances/ | scoring |
| /v0/leagues/ | membership |
| /v0/leagues/{league_id} | membership |
| /v0/teams/ | membership |
| /v0/counts/ | analytics |

### 向各个端点添加更多详细信息

接下来，您将添加有关各个端点的信息。在 OAS 文件中，这些信息包含在 `paths` 字段中。要进行更新，您将修改每个路径函数装饰器。以下是将为每个路径进行的更改：

添加摘要
此摘要将概括路径信息，并由 Swagger UI 显示在操作标题中。

添加描述
此描述提供关于路径的任何附加细节，并由 Swagger UI 显示在标题下方。

为 200 响应添加描述
此描述将替换默认的“成功响应”，提供更清晰的说明。当 HTTP 200 成功消息发生时，将使用此描述。

修改 operationID
此操作将标准化 operationID 值，该值将被使用 OAS 文件的各种工具所使用。

以下是 `main.py` 中 `@app.get("/v0/players/{player_id}")` 装饰器的更改效果：

```python
@app.get("/v0/players/{player_id}",
    response_model=schemas.Player,
    summary="Get one player using the Player ID, which is internal to SWC",
    description="If you have an SWC Player ID of a player from another API call such as v0_get_players, you can call this API using the player ID",
    response_description="One NFL player",
    operation_id="v0_get_players_by_player_id",
    tags=["player"])
```

1.  改进了端点的摘要。
2.  提供了非常详细的描述，以帮助开发者和 AI 正确使用它。
3.  改进了响应的描述。将其保持在 300 个字符以内，以使 ChatGPT 满意。
4.  使用自定义操作 ID 替换自动生成的 ID。

将这些更改应用到 `main.py` 中的其余端点。

### 添加参数描述

另一个让 AI 使用 API 的建议是为调用 API 所使用的参数添加描述。你将使用 `Query()` 语句和描述来替换参数的默认值。

`read_players` 函数位于你更新的装饰器下方。要为参数添加描述，请立即更新该函数：

```python
def read_players(skip: int = Query(0, description="The number of items to skip at the beginning of API call."),
    limit: int = Query(100, description="The number of records to return after the skipped records."),
    minimum_last_changed_date: date = Query(None, description="The minimum date of change that you want to return records. Exclude any records changed before this."),
    first_name: str = Query(None, description="The first name of the players to return"),
    last_name: str = Query(None, description="The last name of the players to return"),
    db: Session = Depends(get_db)):
```

你已经修改了 `read_players` 函数。更新其余的 API 端点，为所有查询参数添加描述。

### 在 Swagger UI 中查看更改

在对 OAS 文件进行所有这些更改后，Swagger UI 拥有的信息比以前多得多。打开 `/docs` 端点，你首先会注意到添加到 info 字段的详细信息在文档顶部突出显示，如图 5-13 所示。

![图 5-13. 更新后的 Swagger UI 信息部分](img/d6005007b5f5096c0499d13687af8e91_124_0.png)

向下滚动，你将看到 tags 属性和端点摘要值对 Swagger UI 的影响，如图 5-14 所示。端点现在按类别排列，它们的摘要被显示出来以解释其用途。

![图 5-14. 用于分组端点的标签](img/d6005007b5f5096c0499d13687af8e91_125_0.png)

![图 5-15. Swagger UI 中的端点摘要](img/d6005007b5f5096c0499d13687af8e91_125_1.png)

由于你在本章中所做的所有更改，*main.py* 文件太长，无法在此处显示。你可以在 *chapter5/complete* 文件夹中查看更新后的 *main.py* 文件。

### 对你的 API 进行回归测试

在对 API 代码进行所有更改后，你应该对代码进行*回归测试*，即运行你现有的测试以确保没有破坏任何功能。回归测试对于你进行的编码更改以及代码中使用的软件库更新非常有帮助。

在终端窗口中，按 Ctrl-C 停止 API 并显示命令提示符。输入 `pytest test_main.py` 命令，你应该会看到类似以下的输出：

```
$ pytest test_main.py
============================= test session starts ==============================
platform linux -- Python 3.10.13, pytest-8.1.2, pluggy-1.5.0
rootdir: /workspaces/portfolio-project/chapter5
plugins: anyio-4.4.0
collected 11 items
collected 11 items
test_main.py                                      [100%]
============================== 11 passed in 1.01s ===============================
```

### 更新你的 README.md

通过更新内置的 Swagger 文档，你正在为提供良好的开发者体验迈出重要一步。但还有一些 API 文档功能你尚未提供，包括入门指南、服务条款和示例代码。你将更新你的 *README.md* 文件以填补文档的空白。

使用以下内容更新 *README.md*：

```markdown
# SportsWorldCentral (SWC) 幻想橄榄球 API 文档

感谢使用 SportsWorldCentral API。这是你访问我们幻想橄榄球网站 www.sportsworldcentral.com 数据的一站式平台。

#### 目录

- [公共 API](#公共-api)
- [入门指南](#入门指南)
  - [分析](#分析)
  - [球员](#球员)
  - [得分](#得分)
  - [会员资格](#会员资格)
- [服务条款](#服务条款)
- [示例代码](#示例代码)
- [软件开发工具包 (SDK)](#软件开发工具包-sdk)

#### 公共 API
*即将推出*

我们将很快部署我们的应用程序。请回访以获取公共 API 地址。

#### 入门指南

由于所有数据都是公开的，SWC API 不需要任何身份验证。所有以下数据均可通过返回 JSON 数据的 GET 端点获取。

##### 分析

获取有关 API 健康状况以及联盟、球队和球员数量的信息。

##### 球员

你可以获取所有 NFL 球员的列表，或通过 player_id 搜索单个球员。

##### 得分

你可以获取 NFL 球员表现的列表，包括他们使用 SWC 联盟评分规则获得的幻想积分。

##### 会员资格

获取有关所有 SWC 幻想橄榄球联盟及其球队的信息。

#### 服务条款

使用 API 即表示你同意以下服务条款：

- **使用限制**：你每天最多允许 2000 次请求。超过此限制可能会导致你的 API 密钥被暂停。
- **无担保**：我们不对 API 或其运行提供任何担保。

#### 示例代码

以下是一些用于访问健康检查端点的 Python 示例代码：

```python
import httpx

HEALTH_CHECK_ENDPOINT = "/"

with httpx.Client(base_url=self.swc_base_url) as client:
    response = client.get(self.HEALTH_CHECK_ENDPOINT)
    print(response.json())
```

#### 软件开发工具包 (SDK)

*即将推出*

请回访以获取我们 API 的 Python SDK。
```

### 附加资源

要全面了解 API 文档和开发者门户在 API 项目中的作用，请阅读 James Higginbotham 的《Web API 设计原则：通过 API 和微服务提供价值》（Addison-Wesley，2021）第 7 章。

关于 API 设计概念的精彩简短概述，我推荐 Brenda Jin、Saurabh Sahni 和 Amir Shevat 的《设计 Web API》（O'Reilly，2018）。

NordicAPIs.com 博客发布了关于开发者体验和 API 文档的文章，其中包含许多有用的信息。

要了解更多关于 DX 指标的信息，请阅读“开发者体验：最重要的指标”。

要查看个人发布消费无文档 API 的技巧或工具的示例，请查看 Steven Morsé 的博客和 Joey Greco 的 Leeger 应用。

要了解更多关于使用 Swagger UI 网站的信息，请查看 Swagger UI 安装说明。

有关处理 OAS 的建议，请阅读 Speakeasy 的 OpenAPI 指南。

> ## 扩展你的作品集项目

你在本章中提供了 API 文档的几个核心和额外功能。要提供功能齐全的开发者体验，你可以创建一个独立的开发者门户网站。使用像 LaunchAny 的 LaunchAny 最小可行门户 (MVP) 模板这样的模板为你的 API 创建一个开发者门户：

- 添加一个入门页面，包含快速帮助消费者进行首次 API 调用的步骤。（记住 TTHW 指标！）
- 添加一个工作流程页面，解释消费者如何执行多个相关调用到你的 API，以收集有关联盟、球队和球员的信息。
- 在代码示例页面上添加代码示例。

如果你在前面的章节中创建了备用 API，请按照本章中的步骤为该 API 的 *openapi.json* 文件添加附加信息。

### 总结

在本章中，你通过提供 API 文档，专注于你的用户：

- 你了解了 FastAPI 使用 Swagger UI 和 Redoc 提供的内置 API 文档。
- 你了解了 FastAPI 生成的 OpenAPI 规范，以及该规范对用户的价值。
- 你了解了优秀 API 文档的组成部分。

在第 6 章，你将专注于将你的应用部署到云端，让真实的用户可以使用它。

## 第 6 章

### 将你的 API 部署到云端

> 这听起来可能有点极端，但在当今时代，如果你的作品没有上线，那它就等于不存在。
> ——奥斯汀·克莱恩，《展示你的作品！10种分享创意并被发现的方法》（Workman, 2014）

你已经为你的第一个 API 取得了巨大进展。你为用户选择了最重要的特性，开发了多个 API 端点，并创建了用户友好的文档。在本章中，你将把你的 API 发布到云端，让用户可以访问它。这是分享你所做工作的另一个机会。

#### 云端部署的益处与责任

*云*是一个非正式术语，指构成公共互联网的计算机服务器和连接基础设施的集合。对于开发者或数据科学家来说，部署原型和个人项目的一个好方法是通过公共云主机。在这些服务出现之前，运行副项目的流程非常繁琐，功能也相当有限。举个简单的例子，在云主机对开发者可用之前，在服务器上托管你的软件需要购买物理服务器。当你完成项目后，那台服务器仍然闲置在那里。有了云，你可以用几条命令启动一个虚拟服务器，完成后就可以删除它。现在，你有了一个绝佳的机会，可以将你的作品部署到公共云主机上，拥有你所能想象（或至少负担得起）的所有网络和应用托管能力。

##### 益处

云平台为本书中的项目提供了几个绝佳的机会：

- 你可以通过你开发的项目，学习云开发、部署和运维的端到端流程。
- 你可以将其作为你作品集项目的一部分与他人分享。这种快速的反馈循环让你能更快地学习和改进。
- 通过发布的 API，你可以使用面向互联网的工具和产品，从用户的角度进行探索。这是本书第二部分的重点。
- 你可以使用生成式 AI 服务来调用该 API。这是本书第三部分的重点。

我发现，将应用部署到网络上，能让项目变得真实，这是仅在开发环境中运行所无法实现的。

##### 责任

你应该意识到，部署到互联网也伴随着一些责任，首先是成本。云提供商提供付费服务，他们通常根据托管应用的使用量收取可变费用。尽管本章中使用的一些云提供商提供免费套餐或初始信用额度，但它们通常需要将借记卡或信用卡添加到账户中。当你在云主机上开发项目时，月底收到几美元的意外账单并不罕见。也有一些可怕的故事，人们最终收到了数百或数千美元的意外账单。我将分享一些关于成本管理的建议，但你应该注意不要注册任何你负担不起的服务。（在部署本章的示例应用时，我在所有服务上托管它们几周总共花费了不到 1 美元。但你的成本可能会更高。）

![](img/d6005007b5f5096c0499d13687af8e91_131_0.png)

另一个责任是安全。使用*公开你的 API 端点*这个短语就暗示了这种责任——当你将你的作品向世界开放时，恶意行为者也可以访问它。如果你的作品集项目包含梦幻体育数据，你不会将任何个人数据置于风险之中。然而，如果你粗心地使用连接到云服务的凭据，你可能会公开暴露用户名、密码和 API 密钥。这可能让欺诈者利用你的账户进行加密货币挖矿或创建机器人军队攻击网站，从而产生巨额账单。

使用云主机时，有几种方法可以控制成本：

- 在使用服务之前，了解其成本。一个编码项目通常涉及多个服务。如果可用，请使用成本计算器。
- 使用提供免费套餐和免费试用期的服务。
- 创建月度预算，并设置电子邮件通知，在接近预算金额时提醒你。
- 使用后关闭或删除资源。
- 完成云主机工作后，清理资源并移除你的支付方式。
- 严格控制你的登录凭据。
- 使用短期访问密钥。
- 仅为你正在使用的特定服务激活权限，并在完成后禁用它们。
- 不要将任何凭据提交到源代码控制仓库。
- 如果任何凭据确实被泄露，请停用或删除它们。必要时联系云主机的支持人员。

#### 为你的项目选择云主机

我使用过各种云主机来部署原型和作品集项目，它们的功能和定价模型会随时间变化。当我决定使用哪个主机时，我首先确定当时的主要目标。如果我只是专注于将我的应用推向世界，我会选择最简单的部署主机。如果我想了解某个特定的云主机或其一些底层技术服务，我更愿意投入时间（并且通常支付一些托管费用来学习该主机的部署过程。当我尝试实践某种部署或运维技术，如持续集成（CI）或容器化时，我会选择支持该特定方法的主机，并用它来部署我的应用。

本章包含部署到两个云主机的说明，我鼓励你尝试两者，看看各自的优缺点。你将从使用 Render 开始，它部署起来相当简单。然后，你将安装和配置 Docker 容器化工具，用它来部署到 Amazon Web Services (AWS)。

表 6-1 展示了你将在本章中使用的新工具或服务。

表 6-1. 本章使用的新工具或服务

| 软件或服务名称 | 版本 | 用途 |
|---|---|---|
| Amazon Lightsail | 不适用 | AWS 虚拟云服务器 |
| AWS CLI | 2.15 | AWS 服务的命令行界面 |
| Docker | 24.0 | 在容器中打包和运行你的应用 |
| Render | 不适用 | 云托管提供商 |

#### 设置你的项目目录

> **你可以从这里开始**

本章的说明假设你已经完成了第 2、3、4 和 5 章。如果你从本章开始编码，你需要执行几个步骤来跟上进度。首先，你需要从本书的 GitHub 仓库创建一个 GitHub Codespace。完整说明请参见第 22 页的“开始使用你的 GitHub Codespace”。

要跟上前面章节的编码，你可以使用你的 Codespace 中 *chapter5/complete* 目录下的完整文件集。如果你使用这些文件，请在后续的设置命令中使用 *chapter5/complete* 目录。

要继续你在上一章留下的作品集项目，请将目录更改为 *chapter6*，然后将上一章的文件复制到其中。以下显示了命令和预期输出：

```
…/portfolio-project (main) $ cd chapter6
…/chapter6 (main) $ cp ../chapter5/*.py .
…/chapter6 (main) $ cp ../chapter5/fantasy_data.db .
…/chapter6 (main) $ cp ../chapter5/requirements.txt .
…/chapter6 (main) $ cp ../chapter5/readme.md .
…/chapter6 (main) $ ls *.*
crud.py  database.py  fantasy_data.db  main.py  models.py  readme.md
requirements.txt  schemas.py  test_crud.py  test_main.py
```

#### 使用 GitHub Codespaces 作为云主机

对于间歇性的云托管，GitHub Codespaces 可能就足够了。它只在你的 Codespace 运行时可用，但这对于使用外部工具进行测试或与他人分享以供审查很有用。

当你首次在 Codespace 中运行 API 时，你会看到一个对话框，提示“您在端口 8000 上运行的应用程序已可用”，如图 6-1 所示。点击“Make Public”。

![](img/d6005007b5f5096c0499d13687af8e91_134_0.png)

图 6-1. 将 API 设为公开

现在，API 正在 Codespaces 中通过公共端口运行。要在浏览器中查看 API，请在终端中点击“Ports”，并将鼠标悬停在端口 8000 上，如图 6-2 所示。

![](img/d6005007b5f5096c0499d13687af8e91_134_1.png)

图 6-2. 在公共地址上打开 API

点击地球图标，Web 浏览器应会打开到你 API 的健康检查端点。如果你查看浏览器中的地址，应该会看到一个以 *app.github.dev* 结尾的基础 URL。浏览器页面应显示你在 Codespaces 上运行的 API 的响应。你应该会在 Web 浏览器中看到以下健康检查消息：

```json
{"message":"API health check successful"}
```

你的 API 正在云端公开运行。

#### 部署到 Render

Render 自称是“一个用于构建和运行所有应用和网站的统一云平台”。在撰写本文时，Render 的定价计划包括免费的 Python 托管，仅需支付少量的月度存储费用。你将大致遵循 [Deploy a FastAPI App](https://render.com/docs/deploy-fastapi-app) 中的说明进行操作。

部署到 Render 的过程仅涉及几个步骤，如图 6-3 所示。

![](img/d6005007b5f5096c0499d13687af8e91_135_0.png)

图 6-3. 将你的 API 部署到 Render

##### 注册 Render

第一步是注册一个 Render 账户。你可以创建一个新账户，或使用现有的服务，例如 GitHub 或 Google。无论哪种方式，操作应该相同。当你创建了账户并提供了所要求的信息后，你应该会看到一个没有服务的 Render 仪表板。

##### 创建新的 Web 服务

从“New”菜单中，选择“Web Service”。

在“New Web Service”页面上，选择“Public Git Repository”，输入你的 GitHub 仓库的 URL，如图 6-4 所示，然后点击“Connect”。

![](img/d6005007b5f5096c0499d13687af8e91_135_1.png)

图 6-4. 选择如何部署 Web 服务

下一页应显示“You are deploying a Web Service”，如图 6-5 所示。

![](img/d6005007b5f5096c0499d13687af8e91_136_0.png)

图 6-5. Render Web 服务设置

按如下方式输入此页面上的设置：

- *Name*：输入一个可用的唯一名称。
- *Project*：不要创建项目。
- *Language*：**Python 3**
- *Branch*：**main**
- *Region*：选择离你最近的区域。
- *Root directory*：**chapter6**
- *Build command*：**pip install -r requirements.txt**
- *Start command*：**uvicorn main:app --host 0.0.0.0 --port $PORT**
- *Instance type*：**Free**

请注意，启动命令没有使用你在命令行上使用的 `fastapi run`。对于 Web 部署，你直接使用 Uvicorn Web 服务器来运行 API，而不使用 fastapi-cli 库。

滚动到页面底部，选择“Deploy Web Service”。应会显示一个带有部署日志的页面。在你观察时，你应该会看到云主机正在从你的 `requirements.txt` 文件安装软件并启动你的应用程序实例。当过程成功完成时，你应该会看到语句“Your service is live”，如图 6-6 所示。

![](img/d6005007b5f5096c0499d13687af8e91_137_0.png)

图 6-6. 在 Render 上成功部署

复制窗口顶部附近显示的你的 Web 服务的 URL。（在此示例中，地址是 [https://football-api-service.onrender.com](https://football-api-service.onrender.com)）。将此 URL 粘贴到另一个浏览器窗口中。你应该会看到你的 API 的健康检查消息。如果你访问 /docs 端点，你可以使用 Swagger UI 来检查其余端点是否正在返回数据。恭喜！你已将你的 API 部署到第一个云主机！

> 如果你在部署过程中收到错误，请在部署前验证你是否已将第 6 章的代码提交到你的仓库。

##### 自动部署对 API 的更改

默认情况下，Render 设置为自动部署你对仓库 chapter6 文件夹中文件所做的任何更改。通过使用以下消息修改 main.py 中的健康检查端点来测试这一点：

```python
async def root():
    return {"message": "This is an API health check: status successful"}
```

将这些更改提交到你的 GitHub 仓库。

从 Render 仪表板打开你的 Web 服务并选择“Events”。最近的事件应该是一次新的部署。几分钟后，当你在浏览器中访问 Web 服务时，你应该会看到更新后的健康检查文本。

在下一节中，你将配置你的应用程序以在 Docker 上运行，Docker 将被 AWS Lightsail 使用。

#### 在 Docker 容器中打包你的应用程序

Render 从源代码仓库（GitHub）部署你的应用程序，而 AWS 将使用一个名为 Docker 的应用程序。Docker 是一个非常有用的工具，用于在容器中打包应用程序。正如货物装在集装箱中运输一样，应用程序也装在软件容器中运输。

Docker 术语表解释了你将使用的一些关键术语。Dockerfile 是“一个文本文档，包含你通常手动执行以构建 Docker 镜像的所有命令”。容器镜像，或 Docker 镜像，是“根文件系统更改的有序集合以及在容器运行时内使用的相应执行参数”。仓库是一组 Docker 镜像。容器运行时是使用镜像创建容器的软件，容器是容器镜像的运行时实例。你将使用 Docker 作为你的容器运行时。

你将首先学习使用 Docker 在本地运行你的应用程序的过程，然后在此基础上学习部署到 AWS Lightsail。

如果所有这些信息现在还不太明白，请不要担心。当你经历在三种不同环境中部署应用程序的过程时，你将开始理解这些任务的目的。

表 6-2 总结了你将在本章中使用的 Docker 命令。完整的命令列表可在 Docker 速查表中找到。

表 6-2. Docker 命令

| 命令 | 用途 |
| --- | --- |
| docker --version | 验证安装的库版本。 |
| docker build -t | 从 Dockerfile 构建镜像。 |
| docker images | 列出环境中的本地镜像。 |
| docker run | 从本地镜像运行容器。 |

##### 验证 Docker 安装

如果你使用的是 GitHub Codespaces，Docker 应该已为你预装。否则，请按照 [Get Docker 页面](https://docs.docker.com/get-docker/) 上的说明安装适合你开发环境的版本。

通过执行命令 `docker --version` 来验证 Docker 已安装，该命令应返回版本和构建号，如下所示：

```
$ docker --version
$ Docker version 24.0.9-1, build 1234
```

你将执行几个相当简单的步骤：

- 创建一个 Dockerfile。
- 从此 Dockerfile 构建一个容器镜像。
- 基于此镜像运行一个容器。

让我们开始吧。

##### 创建 Dockerfile

*Dockerfile* 包含 Docker 将用于创建容器镜像的指令。请记住，这些语句将在你将启动的 `docker build` 步骤中执行。创建一个名为 *chapter6/Dockerfile* 的文件：

```
.../chapter6 (main) $ touch Dockerfile
```

使用以下内容更新 *chapter6/Dockerfile*：

```
# Dockerfile for Chapter 6
# Start with the slim parent image
FROM python:3.10-slim ①

# set the Docker working directory
WORKDIR /code ②

# copy from the build context directory to the Docker working directory
COPY requirements.txt /code/ ③

# Install the Python libraries listed in the requirements file
RUN pip3 install --no-cache-dir --upgrade -r requirements.txt ④

# Copy the code files and database from the build context directory
COPY *.py /code/ ⑤
COPY *.db /code/

# Launch the Uvicorn web server and run the application
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "80"] ⑥
```

##### 创建 .dockerignore 文件

就像 *.gitignore* 将文件排除在版本控制之外一样，你也需要将目录中的某些文件排除在 Docker 镜像之外。创建一个名为 *.dockerignore* 的文件，内容如下：

```
# This is the .dockerignore file for Chapter 6
.gitignore

README.md

*.DS_Store/

**/__pycache__
```

##### 构建容器镜像

要使用此 Dockerfile，请在命令行中输入以下命令：

```
.../chapter6 (main) $ docker build -t apicontainerimage .
```

这会告诉 Docker 使用当前目录中的 Dockerfile 构建一个镜像（apicontainerimage）。该容器镜像将存储在你的本地 Docker 仓库中。

你应该会看到多个步骤正在执行。首次运行此命令时，可能需要几分钟时间。未来的构建将花费更少时间，因为 Docker 可以缓存未更改的项目。完成后，你应该会看到类似以下的内容：

```
[+] Building 12.2s (11/11) FINISHED
 => [internal] load build definition from Dockerfile
 => => transferring dockerfile: 670B
 => [internal] load .dockerignore
 => => transferring context: 92B
 => [internal] load metadata for docker.io/library/python:3.10-slim
 => [1/6] FROM docker.io/library/python:3.10-slim@sha256:xxxx
 => [internal] load build context
 => => transferring context: 217B
 => CACHED [2/6] WORKDIR /code
 => [3/6] COPY requirements.txt .
 => [4/6] RUN pip install --no-cache-dir --upgrade -r requirements.txt
 => [5/6] COPY *.py .
 => [6/6] COPY *.db .
 => exporting to image
 => => exporting layers
 => => writing image sha256:xxxx
 => => naming to docker.io/library/apicontainerimage
```

要验证镜像是否成功创建，请输入命令 **docker images** 查看仓库中的镜像。你应该会看到类似以下的内容：

```
.../chapter6 (main) $ docker images
REPOSITORY           TAG       IMAGE ID       CREATED          SIZE
apicontainerimage    latest    x9999         1 minute ago     159MB
```

##### 在本地运行容器镜像

你使用 `docker run` 命令来运行基于此镜像的容器。这里有几个选项需要注意。`--publish 80:80` 语句将 Docker 容器内的端口 80（第二个 80）映射到本地环境的端口 80（第一个 80）。`--name apicontainer1` 语句设置了你将使用的容器名称。这是引用正在运行的容器的一种便捷方式（Docker 也会分配一个镜像 ID）。最后，`apicontainerimage` 传递了你在上一步中构建的镜像名称。请记住，镜像用于运行容器。

执行以下命令：

```
.../chapter6 (main) $ docker run --publish 80:80 --name apicontainer1 apicontainerimage
```

你应该会看到以下内容：

```
INFO:    Started server process [1]
INFO:    Waiting for application startup.
INFO:    Application startup complete.
INFO:    Uvicorn running on http://0.0.0.0:80 (Press CTRL+C to quit)
```

你会看到消息“Your application running on port 80 is available.”。选择“Open in Browser”在网页浏览器中运行 API。你应该会在窗口中看到健康检查消息，与你从命令行运行 API 时完全一样。

现在，如果你返回终端窗口，你会看到第一个 API 请求的日志消息：

```
INFO:    1.1.0.1:12345 - "GET / HTTP/1.1" 200 OK
```

恭喜！你的应用程序正在你定义的 Docker 容器中运行。要停止应用程序，请按 Ctrl-C。

#### 部署到 AWS

AWS 部署将利用你创建的 Docker 容器。你将使用 Amazon Lightsail 服务来运行你的应用程序，这是 AWS 中较容易上手的服务之一。

首先，[创建一个新的 AWS 账户](https://aws.amazon.com/) 并安全地存储你的登录凭据。对于本项目，使用 *root user* 账户是可以接受的，该账户是电子邮件地址标识的账户的完全所有者。但是，你应该按照 [AWS 身份和访问管理用户指南](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html) 中的说明启用多重身份验证（MFA）。

如果你继续使用 AWS，最佳实践是创建一个单独的管理账户，并将其用于日常工作，而不是使用 root 用户。

##### 创建 Lightsail 容器服务

登录 AWS 控制台后，从搜索栏中选择 Lightsail，然后从左侧菜单中选择 Containers。你应该会看到一个类似 [图 6-7](#figure-6-7) 的页面。点击“Create container service”。

![](img/d6005007b5f5096c0499d13687af8e91_143_0.png)

图 6-7. Lightsail 入门页面

系统会要求你填写第一个 Lightsail 服务的信息：

- *区域：* 选择离你最近的区域以获得最佳性能。
- *性能：* 选择 Nano 或 Micro。
- *规模：* 选择 1。
- *标识你的服务：* 为你的容器选择一个名称。本示例使用 aws-api-container。

点击“Create container service”。容器创建需要几分钟时间。完成后，你应该会看到一个类似图 6-8 的状态页面。

![](img/d6005007b5f5096c0499d13687af8e91_143_1.png)

图 6-8. Lightsail 容器服务创建完成

##### 安装 AWS CLI

要与 AWS 交互，你将使用 AWS CLI。请按照 AWS 的说明 [安装或更新最新版本的 AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)。

运行以下命令以验证安装：

```
.../chapter6 (main) $ aws --version
aws-cli/2.15.8 Python/3.11.6 Linux/6.2.0-1018-azure exe/x86_64.ubuntu.20
prompt/off
```

##### 安装 Amazon Lightsail 容器服务插件

对于 Lightsail，需要额外的安装。请按照 [安装 Amazon Lightsail 容器服务插件](https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-container-services-getting-started.html) 的说明操作。

##### 配置登录凭据

要将 AWS CLI 连接到你的 AWS 账户，你需要配置你的身份验证和访问凭据。有多种方法可以做到这一点，并且正确设置可能需要一些时间。正如本章多次提到的，你应该极其小心地处理云服务的凭据。这包括确保它们永远不会被提交到源代码仓库。请按照 [“AWS CLI 的身份验证和访问凭据”](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html) 中的说明配置你的 AWS CLI。

按照说明配置凭据后，通过输入以下命令进行验证：

```
.../chapter6 (main) $ aws sts get-caller-identity
```

你应该会收到以下格式的响应：

```
{
    "UserId": "99999",
    "Account": "999",
    "Arn": "arn:aws:iam::1234:user/username"
}
```

##### 将容器镜像推送到 Lightsail

接下来，你将使用 AWS CLI 将容器镜像推送到 Lightsail。如果在这些说明过程中遇到任何问题，可以在 [“推送、查看和删除 Lightsail 容器服务的容器镜像”](https://docs.aws.amazon.com/lightsail/latest/userguide/amazon-lightsail-container-services-getting-started.html) 页面上找到更多信息。

要验证你的 Docker 镜像是否仍在本地仓库中（即你在本章前面部分构建它们的地方），请输入以下命令：

```
.../chapter6 (main) $ docker images
REPOSITORY           TAG       IMAGE ID       CREATED        SIZE
apicontainerimage    latest    aa0366008bec   2 hours ago    159MB
```

你将把一个镜像从这个本地 Docker 仓库推送到 Lightsail。花点时间理解一下你将要填写的一些值：

Region
这是你设置 Lightsail 服务的 AWS 区域。

ContainerServiceName
如果你在前面的步骤中正确设置了 Lightsail 服务，这里应该是 `aws-api-container`。

LocalContainerImageName:ImageTag
这是你本地仓库中的名称和标签。在前面的示例中，值将是 `apicontainerimage:latest`。

在终端中输入以下命令，将方括号中的值替换为你的信息：

```
lightsail push-container-image --region <Region>
--service-name <ContainerServiceName> --label aws-api --image
<LocalContainerImageName>:<ImageTag>
```

![](img/d6005007b5f5096c0499d13687af8e91_145_0.png)

这些命令在本书中可能会换行显示，但你需要在终端中将它们输入在一行。

以下是填写完整的命令示例：

```
.../chapter6 (main) $ aws lightsail push-container-image --region us-west-2
--service-name aws-api-container --label aws-api --image apicontainerimage:latest
```

几分钟后，你应该会看到以下输出：

```
1234: Pushed
12345: Pushed
Digest: sha256:xxxxx
Image "apicontainerimage:latest" registered.
Refer to this image as ":aws-api-container.aws-api.1" in deployments.
```

返回 Lightsail 控制台登录，并查看你的 `aws-api-container` 的 Images 选项卡。你应该会看到类似 [图 6-9](#) 的内容。

![](img/d6005007b5f5096c0499d13687af8e91_146_0.png)

*图 6-9. Lightsail 存储镜像页面*

##### 创建 Lightsail 部署

在 `aws-api-container` 服务的 Deployments 选项卡上，选择“Create your first deployment”。输入以下值，如 [图 6-10](#) 所示：

- *Container name*：选择一个唯一的容器名称。本例使用 `aws-api-container-1`。
- *Image*：选择在前面步骤中推送的存储镜像。

![](img/d6005007b5f5096c0499d13687af8e91_147_0.png)

图 6-10. 部署选项（页面顶部）

点击“+ Add open ports”，并在端口中输入值 `80`。在 Public Endpoint 部分，点击下拉框并选择你创建的容器。

完成这些步骤后，完整的选项应如图 6-11 所示。

![](img/d6005007b5f5096c0499d13687af8e91_148_0.png)

图 6-11. 部署选项（页面底部）

点击“Save and deploy”。Lightsail 将开始部署。几分钟后，你应该会看到状态为 Active，如图 6-12 所示。

![](img/d6005007b5f5096c0499d13687af8e91_149_0.png)

图 6-12. Lightsail 部署成功

你的容器将具有 Running 状态，并且会生成一个“Public domain”（在图 6-12 中未显示）。这是 API 的基础 URL。要验证你的 API 是否正在运行，请从“Public domain”复制值并将其粘贴到浏览器栏中。你应该会看到你的 API 的健康检查页面。恭喜，你已经使用 AWS Lightsail 部署了你的 API！

#### 更新你的 API 文档

在第 5 章中，你创建了 *README.md* 文件作为 API 的文档，但当时你还没有 API 地址。按照以下方式更新 *README.md* 文件的 Public API Address 部分，将 `[API URL]` 替换为你的已部署应用程序的地址（无论在哪里找到它）：

```
##### Public API

Our API is hosted at [API URL]/([API URL]/).

You can access the interactive documentation at [[API URL]/docs]([API URL]/docs).

You can view the OpenAPI Specification (OAS) file at [[API URL]/openapi.json]([API URL]/openapi.json).
```

> ## 扩展你的作品集项目

以下是几种利用你在本章所学知识来扩展你的作品集项目的方法：

- 如果你在前面的章节中创建了额外的 API，请从本章中选择一个云主机并部署这些 API。
- 从“Deploy FastAPI on Cloud Providers”页面中识别另一个云主机，并将你的 API 部署到其中一个。
- 将你的项目部署到其中一个云主机后，研究并配置一个部署流水线。每个流水线使用不同的技术，但它们通常涉及创建任务，以便在每次对源代码仓库进行更改时重新部署你的应用程序。

### 附加资源

[Docker 网站](https://www.docker.com/) 深入探讨了 Docker 容器相关的概念。

关于容器化 Python 的最佳实践，请查看 Snyk.io 的“[Best practices for containerizing Python applications with Docker](https://snyk.io/blog/best-practices-containerizing-python-applications-with-docker/)”。

### 总结

在本章中，你学习了使用云托管平台部署 API 的好处和责任。你现在有了以几种不同方式部署应用程序的经验：

- 在本地开发环境或 GitHub Codespaces 环境中
- 在本地开发环境或 GitHub Codespaces 环境中的 Docker 容器中
- 在 Render 云主机上
- 在 AWS 上使用 Amazon Lightsail 和 Docker

在第 7 章中，你将创建一个 SDK，使你的 API 更易于 Python 开发人员使用。

# 第 7 章
开箱即用：创建 Python SDK

> 让正确的事情变得容易，让错误的事情变得困难。
—Kathy Sierra

要创建一个数据科学家会喜欢的 API，你应该给他们一个*软件开发工具包*（SDK）来调用 API。这是大多数 API 生产者不会采取的额外步骤，但它让你的用户的生活变得轻松得多。在本章中，你将了解 SDK 的价值，并从几位专家那里获得实用技巧，然后你将为 SWC Fantasy Football API 创建一个 Python SDK。构建 SDK 是你第一部分作品集项目的顶点。

SDK 可以包括代码示例、调试器和文档，但这个术语通常指的是一个自定义的软件库，它充当你的 API 的包装器。它允许开发人员和数据科学家直接用他们的编程语言与你的 API 交互，而不需要额外的代码来处理 API 通信。

图 7-1 展示了你的用户将如何使用 SDK 来调用你的 API，而不是直接调用它。

![](img/d6005007b5f5096c0499d13687af8e91_152_0.png)

## SDK 视角：Zan Markan 谈 SDK 基础

Zan Markan 是一位来自英国的经验丰富的软件工程师和开发者倡导者。Zan 在他的开发者关系角色中开发了 SDK 和其他工具。我与 Zan 谈论了 SDK，并跟进了一些额外的问题。

*SDK 到底是什么？*

SDK 是一种编程语言原生的方式来暴露一个 API，否则该 API 只能作为 REST 端点访问。它们通常将常见的 REST API 调用捆绑在函数或类中，你可以通过导入库直接在代码中使用它们。

*你能分享一个例子吗？*

假设你有一个英超联赛 SDK。你只需要导入你的英超联赛 SDK。会有一种方法来添加 API 密钥，这样每个后续调用都可以轻松地进行身份验证。然后，开发人员可以只使用 SDK 来获取某一天的赛程列表。或者用一个函数调用获取记分牌。它消除了很多复杂性，使构建东西更快。

*公司提供 SDK 的情况有多普遍？*

如果你产品的核心受众是编码人员，比如开发人员或数据科学家，那么提供 SDK 更为常见。

## SDK 弥合差距

为了了解 SDK 的好处和实现它们的技巧，我与几位经验丰富的 SDK 开发人员进行了交谈，并跟进了一些书面问题。

Joey Greco 是一位软件工程师，曾为多个梦幻橄榄球联盟主机（包括 Sleeper 和 MyFantasyLeague）创建了开源 SDK。他解释了 SDK 如何帮助用户：“一个构建良好的 SDK 会为你处理所有细节，”他说。“一个构建良好的 SDK 给我几行代码，我可以复制/粘贴到我的机器上，以及一些如何访问和操作各种数据的示例。它告诉我需要做什么来进行身份验证（将你的 API 令牌传递给这个函数等）。这是弥合外部服务与你正在编写的代码之间差距的好方法。”

记住，开发人员和数据科学家使用你的 API 并不是出于对 API 的兴趣——他们有工作要做，而 API 有助于完成这项工作。将 API 包装在预构建的程序代码中使这变得更加简单。我曾经与一个 API 开发者门户的数据导向用户进行了一次可用性测试。当她告诉我她不在乎我的 API——她只想要数据时，我感到惊讶（也许还有点被冒犯）。对于像她这样只想要数据的用户来说，SDK 将节省时间。

此外，请考虑您的用户可能使用来自不同提供商的多个 API 和数据源。他们花费在学习每个 API 的工作原理以及为其配置代码上的时间，会偏离他们的最终目标。并非每位开发者或数据科学家都有以弹性且安全的方式使用 API 的经验。一个成熟的 SDK 可以以最小的麻烦为这些用户提供良好的软件开发实践。

SDK 生成平台 Speakeasy 的联合创始人 Simon Yu 分享了额外的好处：“API 消费者之前需要编写的所有样板代码，现在都已由 SDK 库本身处理。消费者无需各自重新发明轮子（这令人沮丧、耗时且容易出错），他们只需导入 SDK，调用正确的方法，然后继续工作即可。”

还有另一个好处。当开发者在 IDE 中使用 SDK 时，他们在编码过程中会获得自动补全和类型提示。这使他们的开发速度更快，同时也使 GitHub CoPilot 或 AWS CodeWhisperer 等生成式 AI 工具能够为他们生成准确的代码。

生产者从任何使其 API 更易于使用的事物中受益。就像良好的 API 文档一样，SDK 减少了新消费者的使用障碍，从而缩短了第 5 章讨论的“hello-world 时间”指标。Simon Yu 表示，SDK 对 API 生产者来说可以是一项有利可图的投资：“API 消费者（可能也是另一家大型企业！）通常在投入生产并运行之前不会愿意为服务付费。因此，对于许多 API 提供者来说，解除 API 消费者的阻碍也意味着解除收入的阻碍。”

Yu 表示，SDK 还可以减少 API 支持费用：“由于 SDK 提供了与 API 集成的现成方式，并消除了从头编写自定义集成代码的需要，它们极大地减轻了 API 生产者所需的支持负担。”他补充道，“如果没有 SDK，如果集成出现问题，API 生产者通常会被卷入一对一的支持，这成本极高。”

SDK 是鼓励用户负责任地使用您的 API 的一种好方法，即遵守调用限制并发送格式正确的请求。SDK 使正确的事情变得容易。

SDK 可以成为整体 API 产品策略的一部分。我见过的最佳示例之一来自 StatsBomb（现为 Hudl StatsBomb），这是一家体育数据和分析提供商。StatsBomb 提供足球数据，非常强调支持体育领域的研究和教育。StatsBomb 托管一个体育分析平台，提供关于全球球员和球队的深入分析和可视化。StatsBomb 还通过基于订阅的 API 提供数据，允许其客户将数据拉入自己的分析软件。为了支持研究人员和学生，它还在其开放数据 GitHub 仓库中提供部分数据供免费下载。

对于 StatsBomb，SDK 将付费和免费服务联系在一起。该公司为其 API 维护两个 SDK：statsbombr 和 statsbombpy。如图 7-2 所示，付费订阅者可以使用 SDK 获取实时数据，而非订阅者可以使用 SDK 免费访问静态数据。在内部，SDK 从 API 获取付费数据，从文件下载获取免费数据。但这种复杂性对 SDK 用户是屏蔽的：他们只知道他们得到了想要的数据。

![图 7-2. statsbombpy SDK 文档](img/d6005007b5f5096c0499d13687af8e91_155_0.png)

> SDK 视角：Francisco Goitia 谈实施 SDK

我与 StatsBomb 的首席机器学习工程师、statsbombpy SDK 的开发者 Francisco Goitia 进行了交谈。

*是什么促使 StatsBomb 为您的 API 创建 SDK？*

我们的理念是理解我们产品的最终用户。我们的用户可能是一位不知道如何查询 API 的足球分析师。他们只想绘制数据图表来完成工作。因此，如果他们可以通过 `pip install` 安装一个 Python 库并开始使用数据，这会让他们的生活更轻松。

*对于您 API 的用户，您为什么认为 SDK 让他们的生活更轻松？*

如果我要编写客户端代码来使用我们的 API，我需要编写类似 SDK 的东西来将 API 与我的软件解耦。这是良好的软件实践。因此，通过使用 SDK，他们不必做那些额外的工作。

*为什么决定使用 R 和 Python 来开发您的 SDK？*

这些是足球分析师社区使用的语言，Python 最近变得越来越普遍。当我 2020 年开始时，我们已经有了 statsbombr。在我入职的第一周，我就开始创建 statsbombpy，我们的客户开始使用它。

## 为您的 SDK 选择语言

> 您的 SDK 之旅始于了解您的开发者受众以及他们将如何使用您的 API。
> —SDKs.io

开发 SDK 时，您将做出的第一个决定是支持哪些编程语言。SDK 不需要用与 API 相同的语言编写。相反，它需要用 API 消费者使用的语言编写。他们将在代码中导入 SDK，并使用它与您的 API 交互，而不是直接调用 API。

API 生产者有时为不同的消费者提供多种语言的 SDK。Zan Markan 将这种方法总结为“去用户所在的地方”。对于数据科学家，他说，“那将是 Python，可能还有一些 R。Python 在该社区中使用非常广泛，因此您希望专注于此。”他的观点与第 1 章讨论的“数据科学现状”调查一致，该调查将 Python 列为数据科学家最常用的语言。要开始使用 Python SDK，可以使用像 OpenAPI Python client 这样的开源工具来生成存根，然后您可以为其添加更多功能。

您创建 SDK 的语言越多，所需的维护就越多。像 Speakeasy、APIMatic（SDKs.io 的发布者）和 Fern 这样的公司提供商业工具，可以直接从 OpenAPI 规范（OAS）生成多种语言的 SDK，并随着时间的推移保持更新。

Simon Yu 解释了自动生成服务的好处：“正确设计和实现 SDK 很困难。维护和支持它们甚至更难。如果负责更新 SDK 的团队成员离开了怎么办？现在将这个问题乘以您想要提供 SDK 的所有语言，”他说。“这就是 Speakeasy 和其他 SDK 生成器的用武之地。”

## 您可以从此处开始

您项目的 SDK 代码与您在前面章节中创建的 API 是分开的。即使您尚未完成本书前面的章节，您也可以从这里开始。在本章后面，您将执行 API 代码，以便验证 SDK 是否能与您的 API 配合工作。即使您没有完成前面的章节，可运行的 API 代码也可在 *chapter6/complete* 文件夹中找到。

## 从最小可行 SDK 开始

您第一部分组合项目的最后一部分是创建一个 Python SDK。在本章中，您将从 API 专家那里学习技巧和诀窍，并实现受他们启发的 Python 功能：Francisco Goitia 的 statsbombpy、来自 Simon Yu 公司 Speakeasy 的 SDK，以及 Joey Greco 的 pymfl，以及额外的参考文档。

您将从一个非常简单的可运行 SDK 开始，以确保项目打包正常工作。我将称其为您的*最小可行* SDK。在验证包可以工作并可以安装后，您将添加额外的功能。

## 专家提示：让您的 SDK 易于安装

> ...如果他们可以通过 `pip install` 安装一个 Python 库并开始使用数据，这会让他们的生活更轻松。
> —Francisco Goitia, StatsBomb

许多编程语言都有从外部仓库下载和安装库的标准方法，例如 Node.js 的 npm 和 Java 的 Maven。Python SDK 通常发布在 Python 包索引（PyPI）上。在 PyPI 上托管 SDK 使 Python 开发者可以使用 `pip3` 工具将 SDK 安装到他们的环境中，就像您在前面章节中使用 FastAPI 和 SQLAlchemy 等库一样。如果项目结构正确，`pip3` 工具也可以直接从 GitHub 仓库安装包。这就是您将如何构建您的 SDK 项目并向用户提供说明的方式。作为额外的好处，如果您选择发布到 PyPI，这种结构正是所需的。

将目录更改为 *chapter7* 并创建 *sdk* 文件夹。然后，更改为 *sdk* 目录并创建一个名为 *pyproject.toml* 的文件：

```
.../portfolio-project (main) $ cd chapter7
.../chapter7 (main) $ mkdir sdk
.../chapter7 (main) $ cd sdk
.../sdk (main) $ touch pyproject.toml
```

*pyproject.toml* 文件提供了所有设置，例如 pip3 等工具需要这些设置来打包你的代码并在 Python 环境中正确安装它。请将以下所有文本添加到你的 *pyproject.toml* 文件中：

```
[build-system]
requires = ["setuptools>=61.0"]
build-backend = "setuptools.build_meta"

[project]
name = "swcpy"
version = "0.0.1"
authors = [
    { name="[enter your name]" },
]
description = "Example SDK from Hands-On API Book for AI and Data Science"
requires-python = ">=3.10"
classifiers = [
    "Development Status :: 3 - Alpha",
    "Programming Language :: Python :: 3",
    "License :: OSI Approved :: MIT License",
    "Operating System :: OS Independent",
]
dependencies = [
    'pytest>=8.1',
    'httpx>=0.27.0',
]
```

❶ 此部分选择 **setuptools** 作为项目的构建后端。Python 打包指南列出了其他几种构建后端的选择，包括 Hatchling、Flit 和 PDM。我选择 setuptools 是因为本章引用的所有示例 SDK 都使用它，并且它易于使用。

❷ 此部分提供了关于包的基本信息，包括名称、版本、描述和作者。（你应该在那里填上你的名字——毕竟这是你的作品集项目。）

❸ 每次应用重大更改时都应更新版本。

❹ 这表明了你的包支持的最低 Python 版本。

❺ 开发状态 Alpha 表明此 SDK 处于开发的早期阶段。

❻ 此部分列出了你的包运行所需的 Python 库。这是本章中唯一列出依赖项的部分——SDK 不使用 *requirements.txt* 文件。

## 专家提示：使 SDK 保持一致和地道

Simon Yu 说：“SDK 应该保持一致和可预测。命名约定、错误处理和响应格式在整个 SDK 中应保持一致，以避免给用户带来不必要的混淆。”例如，你的返回单个项目的 SDK 函数将以 `get_` 开头，返回列表的函数将以 `list_` 开头。

Sdks.io 表示你应该使你的 SDK *地道*，遵循该语言其他程序员使用的规范。对于 Python SDK，这意味着你的代码应该是 *Pythonic* 的。这是一个广义的术语，但它意味着 Python 代码应遵循其他 Python 程序员和工具使用的约定。Python 是一门不断发展的语言，新功能不断添加，因此编码约定也努力跟上。约定通过 Python 增强提案或 PEP 在 Python 社区中确立。如果你想了解这个过程，请查看 [PEP 1 – PEP 目的和指南](https://peps.python.org/pep-0001/)。

对于 SDK 的整体风格，你将使用 [PEP 8 – Python 代码风格指南](https://peps.python.org/pep-0008/)。[官方 Python 文档](https://docs.python.org/3/) 对 PEP 8 风格进行了很好的总结：使用 4 空格缩进，每行不超过 79 个字符，类使用 UpperCamelCase，函数和方法使用 lowercase_with_underscores。

你将在 SDK 中使用的一些额外的 Pythonic 约定包括 [PEP 202 – 列表推导式](https://peps.python.org/pep-0202/)、[PEP 343 – 上下文管理器](https://peps.python.org/pep-0343/)、[PEP 257 – 文档字符串](https://peps.python.org/pep-0257/)、[PEP 518 – 构建系统要求](https://peps.python.org/pep-0518/) 和 [PEP 484 – 类型提示](https://peps.python.org/pep-0484/)。这些项目将在它们被添加到 SDK 代码中时进行解释。

`swc_client.py` 文件是与你的 API 交互的主要客户端。你将从一个非常基础的客户端开始。创建目录结构、包初始化文件和入门 Python 客户端：

```
.../sdk (main) $ mkdir src
.../sdk (main) $ mkdir src/swcpy
.../sdk (main) $ touch src/swcpy/__init__.py ①
.../sdk (main) $ touch src/swcpy/swc_client.py
```

① 因为你的 SDK 将是一个 Python 包，所以每个包含代码的目录都将包含一个名为 `__init__.py` 的文件。一个空文件现在就可以完成这项工作。

要开始创建最小的 SDK，请为 `swc_client.py` 文件提供足够的功能来调用 SWC API 的健康检查：

```
import httpx ①

class SWCClient:

    def __init__(self, swc_base_url: str): ②
        self.swc_base_url = swc_base_url ③
```

```
def get_health_check(self):
    # make the API call
    with httpx.Client(base_url=self.swc_base_url) as client:
        return client.get("/")
```

目前，你的 `import` 语句只包含 `httpx`，这是你将用于与 API 交互的核心 Python 库。此文件的其余部分定义了 `SWCClient` 类。SDK 的用户在调用 SDK 时，将通过执行 `SWCClient()` 方法来创建该类的实例。

这是类构造函数，在创建客户端实例时执行一次。该方法可用于初始化类的单个实例特有的方法和变量，这与前面定义的常量变量不同。`self` 参数作为第一个参数传递给 Python 中的每个类方法，包括构造函数。

构造函数还接收字符串参数 `swc_base_url`，这是要调用的 API 的基本地址。你设置类变量 `self.swc_base_url`，以便在 `get_health_check()` 方法中使用此值。

此函数调用 API 的健康检查端点。

`httpx.Client` 具有许多可用功能，但目前你正在设置基本 URL 并使用它来调用 "/" 端点，这是你的 API 的健康检查。

为确保你已正确配置 SDK 包，现在是时候使用 `pip3` 将其安装在你的 Codespace 中了。这将使用你创建的新源代码和配置文件，并将其安装为一个库，你可以在 Python 文件中访问它。它还将安装 `pyproject.toml` 文件的依赖项部分中的依赖项。

现在使用 `-e` 选项在本地安装你的包，这确保了当你的代码更改时，包会在本地更新：

```
.../sdk (main) $ pip3 install -e .
Processing /workspaces/portfolio-project/chapter7/sdk
Installing build dependencies ... done
Getting requirements to build wheel ... done
Preparing metadata (pyproject.toml) ... done
...
Successfully built swcpy
Installing collected packages: pluggy, iniconfig, pytest, swcpy
Successfully installed iniconfig-2.0.0 pluggy-1.5.0 pytest-8.2.2 swcpy-0.0.1
```

`pip` 包会从 `pyproject.toml` 文件中为你的 Python 包添加版本号。

恭喜，你已经创建并安装了一个 Python 包！看看你为这个最小 SDK 创建的文件。使用 tree 命令，并使用一些选项来过滤构建过程创建的临时文件：

```
.../sdk (main) $ tree --prune -I 'build|*.egg-info|__pycache__'
.
├── pyproject.toml
└── src
    └── swcpy
        ├── __init__.py
        └── swc_client.py

2 directories, 3 files
```

> ## 最小可行 SDK 作为构建模块技能

你在本章中创建的代码看似简单，只需要两个目录和三个文件。但尽管这看起来很基础，但请考虑你现在已学习了以下所需的基础知识：

- 为任何可在互联网上访问的 API 创建一个简单的 SDK 包装器。
- 从任何 Python 库创建一个包，并使用 pip3 安装它。这适用于你认为值得共享的任何 Python 代码。

正如你将在本章后面看到的，这种包结构将允许你与 GitHub 上的其他用户共享这些文件，并使用 pip3 在他们的环境中安装它。稍加努力，你还可以将此包发布到 PyPI。

你已经掌握了一个关键的构建模块技能，可以将其作为基础，与全球的数据科学家和开发者社区分享你的工作。

## 构建功能丰富的 SDK

现在是时候将最小可行 SDK 转变为一个健壮且功能丰富的 SDK 了。当你学习专家提示时，你可以在代码中实现它们。目标是使你的 SDK *开箱即用*，这意味着它包含了用户与你的 API 交互所需的所有功能。这就是 SDK 成为用户主要卖点的地方，它使他们能够充分利用你的 API。

## 专家提示：使用合理的默认值

隐藏复杂细节的关键在于实现合理的默认值。这意味着用户无需指定任何参数即可使用你的SDK，并且它能开箱即用。一个重要的默认设置是，SDK应无需被告知就能知道API的基础URL。这允许用户通过`pip3 install`安装后直接使用，而无需阅读文档来了解此地址。如果SDK是公共API的只读包装器，你可能会将生产环境API地址设为默认值。如果API需要身份验证或是读写API，你可能希望默认使用沙箱环境以防止意外发生。相同的默认值将处理*理想路径*，即80%用户需要的标准用法。剩余的20%可以通过允许用户更改配置以覆盖默认值来处理他们遇到的特殊情况。

你将通过创建一个配置类来添加用户可以覆盖的合理默认值。创建一个名为`swc_config.py`的文件，如下所示：

```
.../sdk (main) $ touch src/swcpy/swc_config.py
```

此文件定义了`SWCConfig`类。用户将使用他们的配置设置实例化此类的一个实例，然后将其传递给`SWCClient`构造函数。然后，他们将使用`SWCClient`来调用API。

使用以下内容更新`swc_config.py`：

```
import os
from dotenv import load_dotenv ❶

load_dotenv() ❷

class SWCConfig:
    """包含SDK客户端参数的配置类。

    包含基础URL和渐进式退避的配置。
    """

    swc_base_url: str ❸
    swc_backoff: bool ❹
    swc_backoff_max_time: int ❺
    swc_bulk_file_format: str ❻

    def __init__(❼
        self,
        swc_base_url: str = None,
        backoff: bool = True,
        backoff_max_time: int = 30,
        bulk_file_format: str = "csv",
    ):
        """配置类的构造函数。
        包含用于覆盖默认值的初始化值。

        参数:
            swc_base_url (可选):
                用于所有API调用的基础URL。传入此参数或在环境变量中设置。
            swc_backoff:
                一个布尔值，决定当错误发生时SDK是否应使用退避重试调用。
            swc_backoff_max_time:
                SDK在停止之前应持续尝试API调用的最大秒数。
            swc_bulk_file_format:
                批量文件应使用csv还是parquet格式。
        """

        self.swc_base_url = swc_base_url or os.getenv("SWC_API_BASE_URL")
        print(f"SWC_API_BASE_URL in SWCConfig init: {self.swc_base_url}")

        if not self.swc_base_url:
            raise ValueError("需要基础URL。请设置SWC_API_BASE_URL环境变量。")

        self.swc_backoff = backoff
        self.swc_backoff_max_time = backoff_max_time
        self.swc_bulk_file_format = bulk_file_format

    def __str__(self):
        """字符串化函数，用于返回配置对象的内容以进行日志记录"""
        return f"{self.swc_base_url} {self.swc_backoff} {self.swc_backoff_max_time} {self.swc_bulk_file_format}"
```

1. 此导入将用于从Python环境中获取环境变量。
2. 此语句从.env文件或操作系统环境中加载外部变量。
3. swc_base_url将用于访问API。
4. swc_backoff决定当错误发生时SDK是否应使用退避重试调用。
5. swc_backoff_max_time是SDK在停止之前应持续尝试API调用的最大秒数。
6. swc_bulk_file_format设置批量文件的格式。
7. `__init__`方法在创建此类时执行一次。它用于根据用户传入的参数设置类变量。默认值在此方法中设置。
8. 此行从构造函数传入的参数设置内部URL，或者如果构造函数中没有参数，则从环境变量设置。
9. 此语句检查是否通过前述方法之一提供了URL。如果未提供，则引发异常并停止加载。没有用于访问API的URL，此类无法使用。
10. `__str__`方法被外部程序用于记录此类的内容。如果你不提供像这样的自定义方法，将创建一个默认方法，但它可能包含的信息较少。

接下来，修改`chapter7/sdk/src/swcpy`目录中的`__init__.py`文件，使其如下所示：

```
from .swc_client import SWCClient
from .swc_config import SWCConfig
```

这些导入简化了在用户代码中导入类的过程。

## 专家提示：提供丰富的功能

Simon Yu建议SDK应具备丰富的功能，为开发者节省大量编码工作。我对本章中审查的SDK进行的调查发现了诸如处理版本、处理分页、客户端缓存和身份验证等功能。你将包含两个高级功能：数据类型验证和重试/退避逻辑。

最终用户在代码中添加数据验证是耗时的。他们必须阅读API文档以确定有效的数据类型和值，然后添加大量检查值并抛出错误的代码。当SDK开发者添加数据验证时，这对用户来说是一个巨大的好处。原始API开发者对API的工作原理有详细的了解，这使他们更容易在SDK中添加验证。对于这个Python SDK，你还有一个额外的优势：可以访问API构建时使用的原始Pydantic类。你可以在SDK中重用第7章的`schemas.py`文件，以最小的努力为你的SDK提供强大的数据验证。

创建一个`schemas`文件夹和`__init__.py`文件，如下所示：

```
.../sdk (main) $ mkdir src/swcpy/schemas
.../sdk (main) $ echo "from .schemas import *" > src/swcpy/schemas/__init__.py
```

将*schemas*文件从*chapter6*目录（或者如果你没有完成第6章，则从*chapter6/complete*）复制到本章的目录中，如下所示：

```
.../sdk (main) $ cp ../../chapter6/complete/schemas.py src/swcpy/schemas
```

现在你将从头开始逐步重建客户端。首先，你将添加导入和类构造函数。用以下内容替换整个`swc_client.py`文件：

```
import httpx
import swcpy.swc_config as config ❶
from .schemas import League, Team, Player, Performance ❷
from typing import List ❸
import backoff ❹
import logging ❺
logger = logging.getLogger(__name__)

class SWCClient:
    """与SportsWorldCentral API交互。

        此SDK类简化了使用SWC梦幻橄榄球API的过程。它支持SWC API的所有功能，并返回经过验证的数据类型。

        典型用法示例：

            client = SWCClient()
            response = client.get_health_check()

        """

    HEALTH_CHECK_ENDPOINT = "/" ❻
    LIST_LEAGUES_ENDPOINT = "/v0/leagues/"
    LIST_PLAYERS_ENDPOINT = "/v0/players/"
    LIST_PERFORMANCES_ENDPOINT = "/v0/performances/"
    LIST_TEAMS_ENDPOINT = "/v0/teams/"
    GET_COUNTS_ENDPOINT = "/v0/counts/"

    BULK_FILE_BASE_URL = (
        "https://raw.githubusercontent.com/[github ID]" ❼
        + "/portfolio-project/main/bulk/"
    )

    def __init__(self, input_config: config.SWCConfig): ❽
        """从配置对象设置变量的类构造函数。"""

        logger.debug(f"批量文件基础URL: {self.BULK_FILE_BASE_URL}")

        logger.debug(f"输入配置: {input_config}")

        self.swc_base_url = input_config.swc_base_url
        self.backoff = input_config.swc_backoff
        self.backoff_max_time = input_config.swc_backoff_max_time
        self.bulk_file_format = input_config.swc_bulk_file_format

        self.BULK_FILE_NAMES = {
            "players": "player_data",
            "leagues": "league_data",
            "performances": "performance_data",
            "teams": "team_data",
            "team_players": "team_player_data",
        }

        if self.backoff:
            self.call_api = backoff.on_exception(
                wait_gen=backoff.expo,
                exception=(httpx.RequestError, httpx.HTTPStatusError),
                max_time=self.backoff_max_time,
                jitter=backoff.random_jitter,
            )(self.call_api)

        if self.bulk_file_format.lower() == "parquet":
            self.BULK_FILE_NAMES = {
                key: value + ".parquet" for key, value in
                self.BULK_FILE_NAMES.items()
            }
        else:
            self.BULK_FILE_NAMES = {
                key: value + ".csv" for key, value in
                self.BULK_FILE_NAMES.items()
            }

        logger.debug(f"批量文件字典: {self.BULK_FILE_NAMES}")
```

1. 这导入了你创建的`swc_config.py`文件。
2. 这用于导入Pydantic模式。
3. 这用于Pydantic类的额外类型提示。
4. 这用于实现指数退避。
5. 此导入语句和随后的代码行用于记录调试和错误消息。
6. 这为所有API端点添加了类常量。
7. 你需要将`[github ID]`替换为你的GitHub ID，以便批量文件的路径能正确工作。

## 现在 `SWCClient` 类的构造函数接受一个 `SWCConfig` 实例。用户将所有配置放入此对象并传递给客户端。

这会创建一个不含文件扩展名的批量文件名字典。

这是一个条件装饰器，如果用户配置了退避功能，它将更新 `call_api()` 方法以具备该功能。退避机制将在后文进一步解释。

此代码为文件名字典中的文件名添加 `.csv` 或 `.parquet` 扩展名。它使用了字典推导式，这是一种高效且符合 Python 风格的方式来更新字典中的所有元素。

你在客户端中添加的重试和退避功能有一些意想不到的曲折。当你从 SDK 发起 API 调用时，有时可能会因为临时的网络中断或 API 响应变慢而失败。这可能是由于负载均衡问题，或者服务正在启动更多服务器以处理增加的负载。如果你正在运行一个使用该 API 的进程，你可以通过在放弃前重试几次来使其更具韧性。

然而，你的重试方式可能会给 API 提供商带来一些意想不到的后果。例如，你可能决定如果 API 调用失败，就每微秒持续重试直到成功。这相当于一个网页用户不断点击刷新，直到网页恢复。一个用户这样做可能不会造成太大麻烦。但是，当数百或数千个用户在网络中断期间或 API 提供商正在尝试启动更多资源时持续重试 API，情况会怎样？这些用户将在服务最无力响应的时候，给它带来巨大的负载。这就像来自你自己用户的意外分布式拒绝服务（DDOS）攻击。

API 消费者和 SDK 开发者可以实现*指数退避*，而不是简单的重试。使用这种方法，每次失败尝试后的重试间隔时间会呈指数级增长。这种方法认识到，一个正在失败的服务需要休息，而且失败次数越多，它需要的休息时间就越长。例如，一个客户端可能在每次失败后将重试间隔时间加倍。使用这种方法，它会在 1 秒、2 秒、4 秒、8 秒等时间点重试，直到达到预设的停止点。

这是一个改进，但你能看出每个人都使用这种方法可能带来的问题吗？AWS 的 *Architecture* 博客在“指数退避与抖动”一文中非常清楚地解释了这个问题，图 7-3 提供了一个简化的可视化。底部的数字是故障发生后的秒数，垂直条形表示在该秒内发生的重试尝试次数。

![](img/d6005007b5f5096c0499d13687af8e91_168_0.png)

图 7-3. 指数退避的问题

从图中可以看出，如果多个人使用相同的指数退避设置（如果他们都使用你的 SDK 默认设置，就会出现这种情况），他们仍然可能在相同的时间间隔内集中重试。这是因为，当故障发生时，它可能会同时影响许多用户，启动他们的重试计时器。这不是你想要的结果。解决方案是引入*抖动*，这是一个与退避相结合的随机元素。使用这种方法，你可以获得退避重试的好处，而不会导致重试在相同时间间隔内聚集。两全其美的方法是带有抖动的指数退避。

你添加到 *swc_client.py* 中的代码使用 [backoff Python 库](https://pypi.org/project/backoff/) 实现了带有随机抖动的指数退避。要使用此库，你在 `call_api()` 函数上添加了装饰器 `backoff.on_exception`。这会在不修改函数本身的情况下，用退避功能包装函数调用。如果 SDK 用户使用退避，`call_api()` 函数将被包装上这个额外的功能。

再看一下你添加到代码中的装饰器：

```python
if self.backoff:
    self.get_url = backoff.on_exception(
        wait_gen=backoff.expo, ①
        exception=(httpx.RequestError, httpx.HTTPStatusError), ②
        max_time=self.backoff_max_time, ③
        jitter=backoff.random_jitter, ④
    )(self.call_api)
```

1. 如果发生异常，从 1 秒开始重试，每次重试时间加倍。
2. 查找来自 `call_api` 函数的 `RequestError` 和 `HTTPStatusError` 异常。
3. 在 `backoff_max_time` 参数（默认为 30 秒）后停止重试。
4. 应用随机抖动，使其与精确的秒数略有不同。

## 专家提示：执行日志记录

你不希望你的 SDK 成为一个黑盒子——你希望用户了解底层发生了什么。一种方法是在公共仓库上发布源代码。另一种是提供有意义的日志记录，这在用户遇到错误或未返回预期结果时很有帮助。

为了符合 Python 风格，你的 SDK 将使用 Python 内置的 `logging` 库，并允许用户配置他们想要打印的日志级别。例如，他们可能只希望在生产日志中记录严重错误，而在开发期间记录调试消息。表 7-1 根据官方 Python 文档显示了可用的日志级别。

表 7-1. Python 日志级别

| 级别 | 含义/何时使用 |
| :--- | :--- |
| `logging.DEBUG` | 详细信息，通常仅对试图诊断问题的开发人员感兴趣。 |
| `logging.INFO` | 确认事情按预期工作。 |
| `logging.WARNING` | 指示发生了意外情况，或者问题可能在不久的将来发生（例如，磁盘空间不足）。软件仍按预期工作。 |
| `logging.ERROR` | 指示由于更严重的问题，软件无法执行某些功能。 |
| `logging.CRITICAL` | 严重错误，指示程序本身可能无法继续运行。 |

![](img/d6005007b5f5096c0499d13687af8e91_169_0.png)

在本章中，当你运行 `pytest` 时，如果发生错误，你将在终端中看到日志消息。默认情况下，任何日志级别为 `WARNING` 或更严重的消息都会被显示。如果你想查看 `INFO` 或 `DEBUG` 消息，可以使用 `--log-level` 命令行选项。

你在本章前面添加了导入语句并创建了一个 `logger` 对象。你将在一个名为 `call_api()` 的新方法中看到此功能的实际应用。在 `swc_client.py` 底部添加以下代码：

```python
def call_api(self, ①
            api_endpoint: str, ②
            api_params: dict = None ③
        ) -> httpx.Response: ④
    """Makes API call and logs errors."""
    if api_params: ⑤
        api_params = {key: val for key, val in api_params.items() if val is not None}

    try:
        with httpx.Client(base_url=self.swc_base_url) as client: ⑥
            logger.debug(f"base_url: {self.swc_base_url}, api_endpoint: {api_endpoint}, api_params: {api_params}") ⑦
            response = client.get(api_endpoint, params=api_params)
            logger.debug(f"Response JSON: {response.json()}")
            return response
    except httpx.HTTPStatusError as e:
        logger.error(
            f"HTTP status error occurred: {e.response.status_code} {e.response.text}"
        )
        raise
    except httpx.RequestError as e:
        logger.error(f"Request error occurred: {str(e)}")
        raise
```

1. 因为这是一个类方法，第一个参数始终是 `self`，它代表此类的实例。
2. 此方法的第二个参数是你正在调用的单个端点。
3. API 调用的查询字符串参数作为可选字典传入。
4. 这是一个类型提示，表明该方法应返回一个 `httpx.Response` 对象。
5. 此字典推导式在调用 API 之前移除任何空参数。
6. 这是一个上下文管理器，用于后续步骤的 `httpx.Client`。
7. 这是在 `logging.DEBUG` 级别进行日志记录。参数使用 F-string 格式化，这是一种符合 Python 风格的格式化变量值的方式。

`call_api` 函数用于为每个 SDK 函数进行 API 调用。通过集中这项工作，你可以应用额外的错误处理和日志记录，而不会使代码过长。它在 API 调用周围添加了 `try...except` 逻辑。如果 API 调用成功，此函数会记录一条 `logging.DEBUG` 级别的消息，其中包含响应数据。

让我们仔细看看此方法中的一行关键代码：

```python
with httpx.Client(base_url=self.swc_base_url) as client:
```

当一个语句使用 `with...as` 这样的格式时，它是在将一个 Python 对象用作*上下文管理器*，这样该对象会被初始化，然后执行其内部的语句，最后连同它使用的任何资源一起被清理。在这里，`httpx.Client` 就是上下文管理器。

根据 [HTTPX 文档](https://www.python-httpx.org/)，`httpx.Client` 是使用 `httpx` 进行 API 调用的一种高效方式，因为它在 API 调用之间共享资源。`Client` 构造函数接受 `base_url` 参数，并将其用于所有使用它的 API 调用。

这段代码包含在一个 `try...except` 块中，因此如果 API 调用失败，`except` 首先处理 `httpx.HTTPStatusError`，这是一种会带有 HTTP 状态码的错误类型。对于这种异常，它会记录一条 `logging.ERROR` 级别的消息，然后重新抛出异常。如果不是那种类型的异常，它接下来处理 `httpx.RequestError`。这种异常没有 HTTP 状态码，所以它只是将异常的主体放入日志消息中。然后它重新抛出异常。重新抛出异常很重要，因为你将在本章后面添加重试和退避逻辑，而它将会寻找这些异常。

## 专家提示：隐藏 API 的复杂细节

Joey Greco 喜欢 SDK 处理底层 API 的一些复杂性。"作为数据消费者，我不想担心 API 版本控制、请求头、身份验证、速率限制，或者费力去寻找正确的端点，"他说。"我只想调用某个函数，就能做对我有意义的事情。"

现在将 `get_health_check` 和 `list_leagues` 方法添加到文件底部。像 `get_health_check` 和 `list_leagues` 这样的端点方法封装了 API 调用，并将用户与端点名称和返回类型等复杂细节隔离开来。毫不夸张地说，像这样的方法就是 SDK 存在的原因。

这两个方法都使用了你创建的 `call_api` 函数。`list_leagues` 方法还使用 Pydantic 来验证从 API 返回的数据。如果 API 返回的数据与 Pydantic 类定义不匹配，客户端将抛出一个可以被记录的错误。将以下代码添加到 `swc_client.py` 文件的底部：

```python
def get_health_check(self) -> httpx.Response:
    """Checks if API is running and healthy.

    Calls the API health check endpoint and returns a standard
    message if the API is running normally. Can be used to check
    status of API before making more complicated API calls.

    Returns:
        An httpx.Response object that contains the HTTP status,
        JSON response and other information received from the API.
    """
    logger.debug("Entered health check")
    endpoint_url = self.HEALTH_CHECK_ENDPOINT ①
    return self.call_api(endpoint_url)

def list_leagues(
    self,
    skip: int = 0,
    limit: int = 100,
    minimum_last_changed_date: str = None,
    league_name: str = None,
) -> List[League]: ②
    """Returns a List of Leagues filtered by parameters.

    Calls the API v0/leagues endpoint and returns a list of
    League objects.

    Returns:
        A List of schemas.League objects. Each represents one
        SportsWorldCentral fantasy league.
    """
    logger.debug("Entered list leagues")

    params = { ③
        "skip": skip,
        "limit": limit,
        "minimum_last_changed_date": minimum_last_changed_date,
        "league_name": league_name,
    }

    response = self.call_api(self.LIST_LEAGUES_ENDPOINT, params) ④
    return [League(**league) for league in response.json()] ⑤
```

① 新的 `get_health_check()` 方法使用了 `call_api()` 方法，而不是像在最小 SDK 中那样直接调用 API。

② 类型提示表明该方法应返回一个 `League` 对象的 `List`。`League` 是在 `schemas.py` 文件中定义的一个 Pydantic 类。

③ 参数将在用户调用此 SDK 方法时传入。这行代码构建了一个包含这些参数的字典。

④ 此方法也调用了 `call_api` 方法，并将查询字符串参数作为字典传入。

⑤ 这会遍历 API 响应中返回的字典列表，并填充一个 `League` 对象的 `List`。

看看 `list_leagues()` 中的最后一行代码，它在简短的语法中包含了很多内容：

```python
return [League(**league) for league in response.json()]
```

你在这个语句中的目标是遍历从 API 返回的字典列表，并创建一个 Pydantic `League` 对象的列表。你使用了列表推导式，这是一种不使用递归循环来构建列表的 Pythonic 方式。使用通用语法 `list = [expression for item in iterable]`，你可以非常轻松地从其他列表创建列表。

在遍历时，你想从原始列表中的每个字典创建一个 Pydantic `League` 对象。你可以使用 Python 的*解包运算符*来做到这一点。语句 `League(**league)` 使用两个星号将原始字典解包为键值对，这些键值对被传递给 `League()` 构造函数。Pydantic 在创建这些对象的过程中执行数据验证，因此如果 API 响应中有任何无效数据，它将在此步骤中报错。通过列表推导式和解包运算符的这种组合，你返回了一个经过验证的 `League` 对象列表，该列表源自原始的字典列表。

## 专家提示：支持批量下载

> 作为一名数据科学家，我发现许多开放数据服务的复杂性令人沮丧。我不想学习如何查询端点、思考数据类型或阅读 API 文档。直接给我数据就好！
> ——Robin Linacre

批量下载对许多 API 用户都很有价值，但数据科学家尤其喜欢这个功能。数据科学家经常使用完整数据集进行分析和数据加载，他们发现调用多个端点来获取数据子集很令人沮丧。你可以使用 FastAPI 的静态文件从 API 中的一个端点提供批量下载。

相反，你将从 SDK 方法提供批量下载。你的 SDK 将从它们在 GitHub 仓库中的网络托管位置访问文件。每个文件的 URL 将使用 `BULK_FILE_BASE_URL` 和 `BULK_FILE_NAMES` 字典构建。你的仓库包含你在 SQLite 数据库中加载的每个表的两个批量文件：一个 `.csv` 格式，一个 `.parquet` 格式。通过提供这两种选项，你的 SDK 可以满足广泛的批量数据需求。

批量文件位于你仓库的 *bulk* 文件夹中。使用以下命令查看这些文件的列表：

```
.../sdk (main) $ ls /workspaces/portfolio-project/bulk
csv_to_parquet.py    performance_data.parquet    team_data.csv
league_data.csv      player_data.csv             team_data.parquet
league_data.parquet  player_data.parquet         team_player_data.csv
performance_data.csv readme.md                   team_player_data.parquet
```

带有 *.csv* 扩展名的文件是*逗号分隔值*文件。以下显示了 *player_data.csv* 文件的前两行：

```
player_id,gsis_id,first_name,last_name,position,last_changed_date
1001,00-0023459,Aaron,Rodgers,QB,2024-04-18
```

这些是没有任何压缩的纯文本文件。第一行包含以逗号分隔的列名。其余行包含每条数据记录一行，数据值以逗号分隔。CSV 文件可以很容易地在 pandas 等 Python 库或 Microsoft Excel 等软件中处理。

*Parquet 文件*使用一种开源数据格式，这种格式在各种数据分析任务中很受欢迎。以下是来自 [Apache Parquet 项目页面](https://parquet.apache.org/) 的官方定义："Apache Parquet 是一种开源的、面向列的数据文件格式，旨在实现高效的数据存储和检索。它提供了高性能的压缩和编码方案，以处理批量复杂数据，并在许多编程语言和分析工具中得到支持。"

你将创建一个单独的方法来检索每个文件，但该方法将根据用户在 *SWCConfig* 类中选择的 *bulk_file_format* 参数提供的选项来检索 *.csv* 或 *.parquet* 格式的文件。如果用户未提供此参数，默认值为 *.csv*。

在 *swc_client.py* 底部添加以下方法：

```python
def get_bulk_player_file(self) -> bytes: ❶
    """Returns a bulk file with player data"""

    logger.debug("Entered get bulk player file")

    player_file_path = self.BULK_FILE_BASE_URL + self.BULK_FILE_NAMES
                        ["players"] ❷

    response = httpx.get(player_file_path, follow_redirects=True) ❸

    if response.status_code == 200:
        logger.debug("File downloaded successfully")
        return response.content ❹
```

1. 此方法的类型提示为 `bytes`，因为 Parquet 文件是二进制文件，而非文本。
2. 此语句使用 `BULK_FILE_BASE_URL` 和 `BULK_FILE_NAMES` 字典，从 GitHub 仓库的网络托管位置构建单个文件的 URL。
3. 与其他方法不同，此方法没有使用 `call_api` 方法，而是使用了 `httpx.get()` 方法。`follow_redirects` 参数用于处理获取文件时发生的任何网络重定向。
4. 该方法返回 `response.content`，其中包含二进制文件内容。

你已经创建了实现 SDK 所有主要功能的方法，尽管尚未为所有端点或批量文件创建方法。请更新你的 `pyproject.toml` 文件，包含所有新增的库，并递增版本号：

```
[build-system]
requires = ["setuptools>=61.0"]
build-backend = "setuptools.build_meta"

[project]
name = "swcpy"
version = "0.0.2" ❶
authors = [
    { name="[enter your name]" },
]
description = "Example Software Development Kit (SDK) from Hands-On API Book for AI and Data Science"
requires-python = ">=3.10"
classifiers = [
    "Development Status :: 3 - Alpha",
    "Programming Language :: Python :: 3",
    "License :: OSI Approved :: MIT License",
    "Operating System :: OS Independent",
]
dependencies = [
    'pytest>=8.1',
    'httpx>=0.27.0',
    'pydantic>=2.4.0', ❷
    'backoff>=2.2.1', ❸
    'pyarrow>=16.0', ❹
]
```

❶ 递增库的版本号以反映所有新增功能。
❷ 导入 Pydantic 库用于数据验证。
❸ 导入 backoff 库用于退避和重试功能。
❹ 导入 PyArrow 库用于处理 Parquet 文件。

## 专家提示：为你的 SDK 编写文档

正如 API 需要文档一样，你的 SDK 也需要。由于你的 SDK 将直接在程序代码中使用，编写文档的第一步是为程序员将使用的方法添加全面的文档字符串。这是编写 Pythonic 代码的重要组成部分，它能帮助在 VS Code 等 IDE 中使用你 SDK 的数据科学家获得提示和代码补全，使他们的工作更快、更准确。随着越来越多的数据科学家在开发过程中使用生成式 AI，这使得 AI 助手和副驾驶能够推断出准确的编码建议。你已经在 `swc_client.py` 和 `swc_config.py` 文件中提供了详尽的文档字符串。

你还需要包含一个编写良好的 `README.md` 文件，解释如何安装 SDK 并提供使用示例。此文件将默认显示在你的 SDK 的 GitHub 仓库中，如果你将其发布到 PyPI，它将成为你 SDK 的主页。

按如下方式创建 `README.md` 文件：

```
.../sdk (main) $ touch README.md
```

向此文件添加以下内容：

```
# swcpy software development kit (SDK)
This is the Python SDK to interact with the SportsWorldCentral Football API,
which was created for the book [Hands-On APIs for AI and Data Science]
(https://handsonapibook.com).

## Installing swcpy

To install this SDK in your environment, execute the following command:

`pip install swcpy@git+https://github.com/{owner of repo}/
portfolio-project#subdirectory=sdk`

## Example usage

This SDK implements all the endpoints in the SWC API, in addition to providing
bulk downloads of the SWC fantasy data in CSV format.

### Setting base URL for the API
The SDK looks for a value of `SWC_API_BASE_URL` in the environment. The preferred
method for setting the base URL for the SWC API is by creating a Python
`.env` file in your project directory with the following value:

SWC_API_BASE_URL={URL of your API}
```

你也可以在使用 SDK 的环境中将此值设置为环境变量，或将其作为参数传递给 `SWCConfig()` 方法。

### 普通 API 函数示例

要调用普通 API 端点的 SDK 函数，以下是一个示例：

```python
from swcpy import SWCClient
from swcpy import SWCConfig

config = SWCConfig(swc_base_url="http://0.0.0.0:8000",backoff=False)
client = SWCClient(config)
leagues_response = client.list_leagues()
print(leagues_response)
```

### 批量数据函数示例

批量数据端点返回一个 bytes 对象。以下是从批量文件端点将文件保存到本地的示例：

```python
import csv
import os
from io import StringIO

config = SWCConfig()
client = SWCClient(config)

"""Tests bulk player download through SDK"""
player_file = client.get_bulk_player_file()

# Write the file to disk to verify file download
output_file_path = data_dir + 'players_file.csv'
with open(output_file_path, 'wb') as f:
    f.write(player_file)
```

此文件中一个关键部分是它向用户解释了如何从你的 GitHub 仓库安装你的 SDK。以下是该部分：

## Installing swcpy

To install this SDK in your environment, execute the following command:

```
pip install swcpy@git+https://github.com/{owner of repo}/portfolio-project#subdirectory=sdk
```

你现在已经创建了所有需要的文件，并完成了前几个端点的所有编码。要查看项目的新结构，请运行 `tree` 命令：

```
.../sdk (main) $ tree --prune -I 'build|*.egg-info|__pycache__'
.
├── README.md
├── pyproject.toml
└── src
    └── swcpy
        ├── __init__.py
        ├── schemas
        │   ├── __init__.py
        │   └── schemas.py
        ├── swc_client.py
        └── swc_config.py

3 directories, 7 files
```

要使用 pip 将新版本的 SDK 更新到你的本地系统，你将使用 `--upgrade` 选项：

```
.../sdk (main) $ pip3 install --upgrade .
Processing /workspaces/portfolio-project/chapter7/sdk
  Installing build dependencies ... done
  Getting requirements to build wheel ... done
  Preparing metadata (pyproject.toml) ... done
...
Successfully built swcpy
Installing collected packages: pydantic-core, backoff, annotated-types, pydantic, swcpy
  Attempting uninstall: swcpy
    Found existing installation: swcpy 0.0.1
    Uninstalling swcpy-0.0.1:
      Successfully uninstalled swcpy-0.0.1
Successfully installed annotated-types-0.7.0 backoff-2.2.1 pyarrow-16.1.0 pydantic-2.4.2 pydantic-core-2.10.1 swcpy-0.0.2
```

## 测试你的 SDK

现在你将使用 pytest 测试 SDK。使用以下命令创建一个新目录和文件：

```
.../sdk (main) $ mkdir tests
.../sdk (main) $ touch tests/test_swcpy.py
```

你可以使用不同的 pytest 布局将测试包含在你的包中。在这种情况下，你使用的是 pytest 良好集成实践中描述的名为“tests outside application”的 pytest 布局样式。这意味着当你运行测试时，你是在针对已安装的模块进行测试，而不是本地路径中的代码。

使用以下内容更新 `test_swcpy.py`：

```python
import pytest
from swcpy import SWCClient ①
from swcpy import SWCConfig
from swcpy.schemas import League, Team, Player, Performance
from io import BytesIO ②
import pyarrow.parquet as pq ③
import pandas as pd ④

def test_health_check(): ⑤
    """Tests health check from SDK"""
    config = SWCConfig(swc_base_url="http://0.0.0.0:8000",backoff=False)
    client = SWCClient(config)
    response = client.get_health_check()
    assert response.status_code == 200
    assert response.json() == {"message": "API health check successful"}

def test_list_leagues(): ⑥
    """Tests get leagues from SDK"""
    config = SWCConfig(swc_base_url="http://0.0.0.0:8000",backoff=False)
    client = SWCClient(config)
    leagues_response = client.list_leagues()
    # Assert the endpoint returned a list object
    assert isinstance(leagues_response, list)
    # Assert each item in the list is an instance of a Pydantic League object
    for league in leagues_response:
        assert isinstance(league, League)
    # Assert that 5 League objects are returned
    assert len(leagues_response) == 5

def test_bulk_player_file_parquet(): ⑦
    """Tests bulk player download through SDK - Parquet"""

    config = SWCConfig(bulk_file_format = "parquet") ⑧
    client = SWCClient(config)

    player_file_parquet = client.get_bulk_player_file()

    # Assert the file has the correct number of records (including header)
    player_table = pq.read_table(BytesIO(player_file_parquet)) ⑨
    player_df = player_table.to_pandas()
    assert len(player_df) == 1018
```

① 导入语句引用的是你在本地环境中安装的包。
② 此库用于处理像 Parquet 文件这样的二进制文件。
③ 此库专门用于处理 Parquet 文件。

## 专家提示：支持 API 支持的每一项任务

理想情况下，用户应该能够通过 SDK 完成任何他们可以直接通过 API 完成的任务。这意味着 SDK 应支持每个 API 端点和参数。你可能已经注意到，到目前为止，你只为少数几个 API 端点和一个批量文件下载实现了 SDK 函数。遗憾的是，本章没有足够的篇幅带你完成剩余的代码。不过，你已经准备好使用我目前演示的辅助函数和命名标准来编写其余端点的代码了。

我不想让你完全摸不着头脑，所以这里提供一些额外信息，你可以用它来继续构建你的 SDK。首先，你需要创建以下函数来覆盖所有 API 端点：

- get_health_check（已完成）
- list_leagues（已完成）
- get_league_by_id
- get_counts
- list_teams
- list_players
- get_player_by_id
- list_performances

你需要创建的批量下载函数如下：

- get_bulk_player_file（已完成）
- get_bulk_league_file
- get_bulk_performance_file
- get_bulk_team_file
- get_bulk_team_player_file

我鼓励你尝试按照我给出的示例来创建这些端点。保持一致性和地道性。与前面的章节一样，完整的代码可在 *chapter7/complete* 目录中找到，如果你想检查自己的工作。

## 完成你的第一部分作品集项目

随着 SDK 的创建，你已经完成了作品集项目所需的所有编码。恭喜！希望你一直以频繁的小提交来提交代码，但请务必提交所有剩余的更改。

为了让你的项目仓库准备好分享，你需要将第 6 章和第 7 章的内容移动到仓库的根文件夹，然后删除所有之前的章节。

在进行这些更改之前，你需要将文件副本保存到一个单独的 GitHub *分支*，这是你仓库中的一个隔离区域。这将保留你在编写代码时使用的原始目录结构。（到目前为止，你所有的编码都是在 *main* 分支中进行的。）从命令行创建新分支，如下所示：

```
.../sdk (main) $ cd ../...
.../portfolio-project/ (main) $ git checkout -b learning-branch
Switched to a new branch 'learning-branch'
.../portfolio-project/ (main) $ git push -u origin learning-branch
* [new branch]      learning-branch -> learning-branch
branch 'learning-branch' set up to track 'origin/learning-branch'.
```

1. 切换到根目录。
2. 基于 *main* 分支在本地创建一个名为 *learning-branch* 的新分支。
3. 将此新分支推送到你在 GitHub.com 上的远程仓库。

要验证分支是否已在 GitHub 上创建，请转到你的 GitHub 仓库并点击 main。你应该会看到一个新分支，如图 7-6 所示。

回到 Codespaces，你将把第 6 章和第 7 章的文件移动到仓库的根目录。第 6 章包含最终的 API 文件，第 7 章包含 SDK 文件。输入以下命令：

```
.../portfolio-project/ (learning-branch) $ git checkout main ①
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
.../portfolio-project/ (main) $ rm -rf chapter6/complete
.../portfolio-project/ (main) $ rm -rf chapter7/complete
.../portfolio-project/ (main) $ rm
.../portfolio-project/ (main) $ mv chapter6/* . ②
.../portfolio-project/ (main) $ mv chapter7/sdk . ③
.../portfolio-project/ (main) $ rm -rf chapter3 ④
.../portfolio-project/ (main) $ rm -rf chapter4
.../portfolio-project/ (main) $ rm -rf chapter5
.../portfolio-project/ (main) $ rm -rf chapter6
.../portfolio-project/ (main) $ rm -rf chapter7
```

1. 将你的 Codespace 切换回仓库的 *main* 分支。
2. 将 API 文件移动到根目录。
3. 将 SDK 文件移动到 *sdk* 目录。
4. 删除所有子目录及其文件。

要查看完成项目的目录结构，请运行以下命令：

```
.../portfolio-project (main) $ tree -d  --prune -I 'build|*.egg-info|__pycache__'
.
├── bulk
└── sdk
    ├── src
    │   └── swcpy
    │       └── schemas
    └── tests
6 directories
```

要更新你的 API 文档以提及你的 SDK，请将 *README.md* 底部的“软件开发工具包（SDK）”部分替换为以下内容：

```
## Software Development Kit (SDK)

If you are a Python user, you can use the swcpy SDK to interact with our API.
Full information is available [here](sdk/README.md).
```

你已经对你的 *main* 分支进行了一些重大的修改。向 GitHub 进行最后一次提交，你就全部完成了。恭喜你完成了第一部分的顶点项目！

### 附加资源

有关创建 SDK 的建议，请参阅 APIMatic 的 [SDKs.io 网站](https://sdks.io)。

有关 Speakeasy 提供的更多关于创建 Python SDK 的建议，请阅读 Tristan Cartledge 的“[如何构建一流的 Python SDK](https://speakeasyapi.dev/blog/how-to-build-a-best-in-class-python-sdk)”。

有关编写 Pythonic 代码的更多建议，请查看 *The Hitchhiker’s Guide to Python*。

要回顾 Parquet 文件用于批量数据的好处，请阅读 Robin Linacre 的“[为什么 Parquet 文件是我处理批量开放数据的首选 API](https://www.robinlinacre.com/why-parquet-files-are-my-preferred-api-for-bulk-open-data)”。

### 扩展你的作品集项目

以下是一些扩展你的 SDK 项目的想法：

- 完成所有剩余的端点函数。（你不会以为我忘了吧？）
- 将你的 SDK 发布到 [PyPI 测试仓库](https://test.pypi.org/)，以了解部署包的过程。你已经完成了一半以上——从 Python 打包教程的“[生成分发归档](https://packaging.python.org/en/latest/tutorials/packaging-projects/#generating-distribution-archives)”部分继续。
- 如果你正在创建自己的作品集项目，请以本章为指南，为其创建一个最小可行的 SDK。

### 总结

在本章中，你从SDK开发专家那里学会了识别构成优秀Python SDK的特性。接着，你亲自动手编写了它！像你开发的这样的SDK，能让数据科学家和其他以Python为中心的API用户的生活轻松许多。在编写SDK的过程中，你应用了PEP 8代码风格，并使用了多种Python化技巧，例如列表推导式和上下文管理器。

在第8章，你将从消费者的角度，而非生产者的角度来审视API。你将首先学习数据科学家应该了解的API相关技能。

## 第二部分

### 在你的数据科学项目中使用API

在第二部分，你将使用行业标准库和规范，在你的数据科学项目中使用你构建的API：

- 第8章涵盖数据科学家需要了解的一些API主题，并介绍你的第二个作品集项目。
- 在第9章，你将学习如何使用Jupyter Notebooks进行API数据分析。
- 在第10章，你将通过在Apache Airflow构建的数据管道中调用API，来提升你的API和数据科学技能。
- 在第11章，你将使用来自API的数据构建一个Streamlit数据应用。

## 第8章
数据科学家应该了解的API知识

> 为数据科学而使用API是所有数据科学家必备的技能组合。
—Nate Rosidi, KDnuggets

API专业知识对于成为一名高效的数据科学家至关重要。但数据科学家不可能成为每个API领域的专家——API领域的广度几乎与数据科学领域相当。幸运的是，如果你使用*积木式方法*：一次掌握一到两个API相关技能，并随着技能的增长在此基础上叠加更多技能，你就不需要精通每个API领域。根据我的经验，掌握这些积木的最佳方式是通过动手编码项目，并将其分享给世界以获得快速反馈。（这就是本书标题中*动手实践*部分的由来。）

以下是一些对数据科学家最有用的积木式技能。

### 使用多种API风格

在实际应用中，你可能会遇到几种主要的API架构风格。第2章讨论了API提供者为何可能创建REST、GraphQL或gRPC API。作为API消费者，你需要灵活应变。本节解释了如何使用任何可用的API风格。

最常见的API风格是REST或RESTful。（为简便起见，本章中我将互换使用这两个术语。）REST API有多个*端点*，它们是HTTP动词和URL的组合。例如，要从足球API读取联赛信息，你可能会使用HTTP GET动词和URL https://api.sportsworldcentral.com/v0/leagues。要创建一个新联赛，你可能会对同一URL使用POST动词，并在HTTP主体中传递相关信息。

Web浏览器是向API发送GET请求的一种简便方式。例如，要查询一个梦幻足球API中player_id为1491的特定球员记录，你可以将Web浏览器打开到梦幻体育API https://api.sportsworldcentral.com/v0/players/1491，并获得如图8-1所示的结果。这是一个HTTP GET。

![](img/d6005007b5f5096c0499d13687af8e91_191_0.png)

图8-1. REST API的GET请求

要使用Python发出相同的请求，你可以使用httpx库，如下所示：

```
import httpx

rest_url = "https://api.sportsworldcentral.com/v0/players/1491"

api_response = httpx.get(rest_url)
print(api_response.json())
```

此API以JSON格式返回数据，它包含该API端点可用的标准字段。

无论你是从Web浏览器还是从Python调用此API，你都执行了HTTP GET动词，该动词用于从API读取信息。如果你想调用REST API执行其他操作，你可能会使用HTTP动词，如POST、PUT或DELETE。你会注意到REST API为每个操作有单独的端点。例如，此API会有单独的端点来获取球员或球队列表。API定义了响应中的字段，并且每次请求的字段都相同。

另一种对数据科学有用的架构风格是GraphQL，它与REST有几个不同之处。REST API有多个端点，而GraphQL API只有一个。REST API每次调用端点时返回相同的字段，而GraphQL允许消费者定义他们想要的字段。REST在读取数据时使用HTTP GET，而GraphQL使用HTTP POST。由于Web浏览器默认发送HTTP GET，你不能在浏览器中直接调用GraphQL API。但是，一些GraphQL API提供了一个Web界面，允许你查询API。

要在Python中向GraphQL API发出请求，你可以使用httpx库在POST命令中发送查询，如下所示：

```
import httpx

graphql_url = "https://countries.trevorblades.com"

json_query = {'query': '''
{
  country(code: "US") {
    name
    native
    currency
    languages {
      code
      name
    }
  }
}
'''}

api_response = httpx.post(graphql_url, json=json_query)
print(api_response.json())
```

数据以JSON格式返回，仅包含你请求的字段，如下所示：

```
{'data': {'country': {'name': 'United States', 'native': 'United States', 'currency': 'USD,USN,USS', 'languages': [{'code': 'en', 'name': 'English'}]}}}
```

（感谢Trevor Blades提供的[示例GraphQL API和示例代码](https://sample-graphql-api-and-the-example-code)。）

我将提到的最后一种API架构风格是gRPC，它与REST或GraphQL有很大不同。gRPC支持跨语言的*远程过程调用*，这意味着你的程序代码可以像调用本地服务一样调用外部gRPC服务。数据科学家在调用机器学习模型（如大型语言模型）时最有可能使用gRPC。

gRPC使用一种称为*协议缓冲区*的数据格式，而不是JSON，并且它使用HTTP/2，这是一种与GraphQL和REST通常使用的HTTP/1协议不同的通信协议。这两个差异使得gRPC能够实现非常快速的通信，并支持双向数据流，而不是其他两种API使用的请求/响应通信。

调用gRPC API的Python代码示例对于这个入门部分来说有点过于复杂，无法在此展示，但如果你想了解更多，可以参考[Python快速入门](https://python-quickstart)。

#### HTTP基础

大多数API使用HTTP，因此多了解一些HTTP知识会很有帮助。第一个提示很简单：只使用URL中包含*HTTPS*的API——这意味着所有API流量在传输过程中都会被加密。

另外两个需要理解的HTTP项目是HTTP动词和HTTP状态码。HTTP动词在官方HTTP标准文档中被称为*方法*，该文档指出方法“表明客户端发出此请求的目的以及客户端期望的成功结果是什么。”

当你在Web浏览器中调用API时，你使用的是GET方法，它请求资源或资源列表的只读副本。表8-1列出了REST API常用的HTTP动词。

*表8-1. HTTP动词和REST API用法*

| HTTP动词（方法） | 在API中的用途 | 示例 |
|---|---|---|
| GET | 读取资源或资源列表。 | GET api.sportsworldcentral.com/players/ |
| POST | 创建新资源。 | POST api.sportsworldcentral.com/team/ |
| PUT | 更新现有资源。 | PUT api.sportsworldcentral.com/players/1234 |
| DELETE | 删除现有资源。 | DELETE api.sportsworldcentral.com/players/1234 |

对于表8-1中的GET和DELETE请求，URL中的信息足以执行命令，但POST和PUT需要用于创建或更新球员的信息。这就是HTTP消息主体的目的。对于API，主体包含API用于执行操作的JSON或XML数据。如前所述，对于GraphQL API，你总是发送POST请求，消息的主体包含你发送给API的查询。

当请求被API服务器处理后，它会返回一个HTTP响应，其中包含一个*状态码*，这是一个数字代码，告诉你它是否能够处理你的请求。如果一切顺利，响应的状态码将是200——表示成功——如果你期望有数据，还会包含你请求的数据。成功并不总是发生，表8-2列出了你在调用API时可能遇到的其他一些状态码。

*表8-2. HTTP状态码*

| 状态码 | API调用的典型含义 |
|---|---|
| 2XX | 以2开头的状态码表示成功。 |
| 200 OK | 请求成功。 |
| 201 Created | POST方法成功创建了一个资源。 |
| 3XX | 以3开头的状态码表示重定向。 |
| 301 或 308 Moved Permanently | API地址已永久移动，因此你应该更改你的API调用。 |
| 302 Moved Found | API地址临时重定向。继续使用你使用的地址。 |
| 4XX | 以4开头的状态码表示客户端错误。 |
| 400 Bad Request | 你的请求有错误或无效。 |
| 401 Unauthorized | 用于调用API的凭据无效。 |
| 404 Not Found | 资源不存在或地址错误。 |

| 状态码 | API 调用的典型含义 |
| :--- | :--- |
| 5XX | 以 5 开头的状态码表示服务器错误。 |
| 500 内部服务器错误 | 服务器上发生了意外故障。 |
| 503 服务不可用 | 服务暂时出现问题。可以尝试重试。 |

[官方 HTTP 标准文档](https://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html) 提供了关于状态码的更详细信息。

#### 如何负责任地使用 API

本章前面的代码示例表明，只需几行代码就可以轻松调用 API。这种易用性可能是 API 在软件开发和数据科学领域如此普及的原因之一。

但在将 API 用于实际分析和应用时，还有一些额外事项需要考虑，包括以下几点：

*遵守服务条款。*

使用新的 API 时，首先要阅读服务条款。这将提前告知你 API 提供商对你使用其 API 的期望和要求。例如，[MyFantasyLeague API 服务条款](https://www.myfantasyleague.com/ffl/api) 指出，API 可以免费使用，但不能用于在你的梦幻联赛中作弊或获取用户数据。服务条款通常会列出默认的速率限制，例如，规定任何用户每小时不应发出超过 1,000 个 API 请求。这可以防止一个用户使服务过载，或者如果 API 提供商的网站托管在同一基础设施上，甚至可能使其网站瘫痪。MyFantasyLeague 没有列出具体的速率限制，但禁止用户使服务过载（即使是意外），并请求用户在本地缓存变化缓慢的数据以减少网络流量。

*谨慎处理重试。*

在服务器端可能发生临时错误的情况下，你可能希望启用自动重试过程。为避免使服务过载（并可能导致你的访问权限被禁用），请考虑实现退避和重试过程，如 [第 7 章](https://www.oreilly.com/library/view/using-apis-with/9781492092735/ch07.html) 中所讨论的。

*安全处理凭证。*

大多数 API 发布者都有某种方式为用户注册其 API，即使访问是免费的。这使他们能够监控你如何使用其 API，并就其 API 的即将发生的更改与你联系。API 提供商使用各种 API 认证方法，例如用户名、密码、API 密钥、密钥、令牌等。所有 API 凭证都应安全存储，并使用密钥管理器或环境变量在代码中实现。凭证绝不应存储在程序代码中，或存储在将与他人共享或包含在代码存储库中的文件中。如果凭证以某种方式泄露，请立即停用它们并获取新的凭证。Google 在“安全使用 API 密钥的最佳实践”中包含了额外的提示。

*验证输入和输出。*

作为 API 消费者，你应该仔细处理从 API 接收的数据，并考虑诸如 *SQL 注入* 之类的风险，即恶意行为者试图在期望数据的字段中发送破坏性 SQL 命令。你还应确保发送给 API 的数据符合它们期望的数据类型。

*记录和诊断错误。*

如果你在循环数据管道中使用 API，你需要处理和记录错误。你的代码应以有组织的方式处理日志记录，以跟踪错误消息和信息性消息。这将有助于调试你遇到的任何问题，并能够验证代码的先前执行。

#### 关注点分离：使用 SDK 或创建 API 客户端

软件开发中的一个重要原则是 *关注点分离* (SoC)，这意味着计算机程序应被分解成执行特定任务的块。负责任地使用 API 可能涉及一些相当复杂的逻辑，调用 API 的代码应与你的其余代码分开。对于喜欢在单个 Jupyter Notebook 中构建大型项目的数据科学家来说，这可能是一个难以调整的习惯。但实现它所花费的时间将为你在操作中节省麻烦。

如果 API 提供商发布了 SDK，你应该使用它。SDK 可以提供为与特定 API 配合工作而创建的高级功能。很多时候，它们发布在 PyPI 包存储库上，可以使用 pip 安装。

例如，第 7 章为 SportsWorldCentral API 创建的 Python SDK 可以发布在 PyPI 上。图 8-2 显示了此 SDK 在 PyPI 存储库上的样子。

![](img/d6005007b5f5096c0499d13687af8e91_196_0.png)

图 8-2. PyPI 上的示例 SDK

要使用此 SDK 调用 API，将使用以下 Python 代码：

```python
from pyswc import SWCClient
from pyswc import SWCConfig

config = SWCConfig()
client = SWCClient(config)
player_response = client.get_player_by_id(352)
```

SDK 调用简单，但它包含高级功能，如退避和重试、数据验证、错误处理和日志记录。这是使用可用 SDK 时带来好处的一个例子。

如果没有可用的 SDK，你可以将自己的 API 调用代码分离成一个独立的客户端。你可以实现与 API 提供商的 SDK 相同类型的功能，但这是你需要维护的代码。在第 9 章中，你将为 SWC API 创建一个 Python 客户端，并在 Jupyter Notebook 中使用它。你将在第 11 章中重用此客户端，在 Streamlit 数据应用中调用 SWC API。这演示了将 API 调用代码分离到客户端文件中如何节省时间和精力。

#### 如何构建 API

数据科学家越来越需要构建 API 来分享他们正在做的工作。例如，你可能有自己创建的自定义指标，并希望让其他数据科学家在他们的工作中使用它们。API 是共享此数据的有效且有用的方式。除了共享数据，你可能还有一个统计模型或机器学习模型希望提供。你可以创建一个 API 作为 *推理端点*，允许用户使用该模型根据他们提交的数据预测结果。你将在第 12 章学习这一点。即使你主要是 API 的用户而不是构建者，你也可以通过自己构建几个 API 来从另一面获益。本书的第一部分完全专注于构建 API——如果你还没有看过，请查看一下！

#### 如何测试 API

测试 API 对于 API 生产者和消费者都至关重要。API 生产者将在托管 API 的开发、部署和维护阶段进行测试。他们负责确保 API 可靠，并符合客户期望和任何 *服务级别协议* (SLA)，这是生产者与消费者之间关于正常运行时间、性能或 API 服务其他方面的正式协议。API 消费者在将 API 用于其系统之前需要测试 API，以确保它们按预期工作。

Postman 建议四种主要的 API 测试类型：

- *契约测试*：验证每个端点的格式和行为
- *单元测试*：确认单个端点的行为
- *端到端测试*：测试使用多个端点的工作流
- *负载测试*：验证性能项目，例如在高峰时段可以处理的并发请求数量以及单个请求的响应时间

pytest 库是一个易于使用的 Python 测试库。第 3 章和第 4 章展示了如何使用它来测试 SQLAlchemy 数据库代码和 FastAPI API。一个 Python 负载测试库是 Locust。图 8-3 显示了一个示例 Locust 负载测试，测量 API 在多个并发用户下每秒可以处理的请求数量。

![](img/d6005007b5f5096c0499d13687af8e91_198_0.png)

图 8-3. 示例 Locust 负载测试报告

除了这四种类型之外，还有其他类型的测试。Janet Gregory 和 Lisa Crispin 的敏捷测试象限提供了测试的宏观视图。全面测试包括面向技术的测试（如单元测试和性能测试）以及面向业务的测试（如原型设计和可用性测试）。不要忘记在测试中包含你的 API 文档和 SDK。要了解更多关于四个象限的信息，请阅读“敏捷测试的快速工具”。

#### API 部署和容器化

要共享 API，你必须部署它。API 的典型部署模型是使用云主机，尽管如果你的用户严格是内部用户，你可能会部署到本地服务器。许多云主机支持 *容器化*，即将你的程序代码打包成一个可重用的包，可以在本地或另一个服务器或云提供商上运行。Docker 是最流行的容器化软件。第 6 章演示了将你的 API 部署到两个不同的云，并使用 Docker 容器化你的 API。

#### 使用版本控制

> 版本控制是一种跟踪代码库所做更改的方式，它允许多人轻松地在同一代码上工作。
> —Catherine Nelson, *Software Engineering for Data Scientists* (O'Reilly, 2024)

这一点不仅限于使用 API——它是所有数据科学家都将受益的基础技能。使用版本控制管理你的代码将在你独自工作时节省数小时的挫败感，并在团队协作时真正使事情变得更容易。本书的这一部分继续使用 GitHub 作为代码的版本控制存储库和展示你作品的地方。你还将所有开发工作在 GitHub Codespaces 中进行。

### 介绍你的第二部分作品集项目

在本书的这一部分，你将创建一个作品集项目，以展示你创建分析产品和其他数据科学产品的能力，这些产品使用API作为数据来源。以下是你即将开展的工作概览：

- 第9章：在Jupyter Notebooks中使用API进行数据分析产品开发
- 第10章：在Apache Airflow中使用API构建数据管道
- 第11章：在Streamlit数据应用中使用API

这些任务中的每一项都将使你能够以不同的方式展示你的API和数据科学技能。

![](img/d6005007b5f5096c0499d13687af8e91_199_0.png)

在学习本部分的每一章时，请遵循说明并亲自创建代码。通过实践，你将比仅仅阅读学到更多东西。如果遇到任何问题，可以查看`\complete`文件夹中的文件来检查你的工作。如果你想按非顺序完成各章，也可以使用前面章节的已完成文件作为起点。

#### 开始使用你的GitHub Codespace

就像你在第一部分所做的那样，你将使用GitHub Codespaces来开发所有代码。如果你还没有创建GitHub账户，请现在创建。

##### 克隆第二部分代码仓库

所有第二部分的代码示例都包含在本书的GitHub仓库中。

要克隆仓库，请登录GitHub并转到导入仓库页面。输入以下信息：

- 源仓库的URL：https://github.com/handsonapibook/api-book-part-two
- 源代码仓库的用户名：留空。
- 源代码仓库的访问令牌或密码：留空。
- 仓库名称：analytics-project
- 公开：选择此项以便你可以分享你正在做的工作成果。

点击开始导入。导入过程将开始，并显示“正在准备你的新仓库”消息。几分钟后，你将收到一封电子邮件通知你导入已完成。点击链接进入你新克隆的仓库。

##### 启动你的GitHub Codespace

在你的新仓库中，点击Code按钮并选择Codespaces选项卡。点击“在main上创建codespace”。你应该会看到一个状态为“正在设置你的codespace”的页面。随着设置的继续，你的Codespace窗口将会打开。设置完成后，你的显示将类似于图8-4。

![](img/d6005007b5f5096c0499d13687af8e91_200_0.png)

图8-4. 第二部分的GitHub Codespace

你的Codespace现在已创建并包含克隆的仓库。这是你将用于本书这一部分的环境。打开[GitHub Codespaces页面](https://github.com/codespaces)进行一些更新。向下滚动页面找到这个新的Codespace，点击名称右侧的省略号，然后选择重命名。输入名称**第二部分作品集项目codespace**并点击保存。你应该会看到消息“你的codespace *第二部分作品集项目codespace* 已更新。”再次点击省略号，然后点击“自动删除codespace”旁边的丝带以关闭自动删除。

> ![Bird Icon](bird_icon.png) 为了节省屏幕空间，我在示例中使用的Codespace的终端提示符中修剪了目录列表。你可以通过在VS Code中编辑`/home/codespace/.bashrc`文件来在你的Codespace中执行此操作。找到export `PROMPT_DIRTRIM`语句并将其设置为export `PROMPT_DIRTRIM=1`。要首次加载值，请执行此终端命令：`source ~/.bashrc`。

##### 在本地运行SportsWorldCentral (SWC) API

在你完成第二部分的项目时，你将调用SportsWorldCentral (SWC) API的0.2版本，该版本位于/api文件夹中。0.2版本有一些你在本书第一部分中没有创建的端点。这些端点是为了演示数据科学和AI项目中的额外功能而创建的。它还添加了额外的示例数据。你将在你的Codespace中运行API，然后从你在Jupyter、Airflow和Streamlit中创建的项目中调用它。

表8-3. SWC Fantasy Football API v0.2的更新端点

| 端点描述 | HTTP动词 | URL | 所做的更新 |
|---|---|---|---|
| 读取周列表 | GET | /v0/weeks/ | 新端点，包含最大潜在得分 |
| 读取计数 | GET | /v0/counts/ | 添加了周计数 |
| 读取球队列表 | GET | /v0/teams/ | 为每支球队添加了weekly_scores |
| 读取联赛列表 | GET | /v0/leagues/ | 添加了联赛规模以计算最大得分 |
| 读取单个联赛 | GET | /v0/leagues/{league_id} | 添加了联赛规模 |

在终端中，使用提供的requirements.txt文件，在你的Codespace中安装所需的库，如下所示：

```
.../analytics-project (main) $ cd api
.../api (main) $ pip3 install -r requirements.txt
```

验证FastAPI CLI已加载，以便你可以从命令行运行API，如下所示：

```
.../api (main) $ pip3 show fastapi-cli
Name: fastapi-cli
Version: 0.0.4
Summary: Run and manage FastAPI apps from the command line with FastAPI CLI.
[results truncated for space]
```

现在从命令行启动API，如下所示：

```
.../api (main) $ fastapi run main.py
```

你将看到来自FastAPI CLI的几条消息，最后是以下内容：

```
INFO:     Started server process [19192]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

你将看到一个对话框，说明“你运行在端口8000上的应用程序可用”，如图8-5所示。点击公开。

![](img/d6005007b5f5096c0499d13687af8e91_202_0.png)

图8-5. 公开API

API现在正在Codespaces中运行，并具有公共端口。要在浏览器中查看API，请点击终端中的端口，然后将鼠标悬停在端口8000上，如图8-6所示。

![](img/d6005007b5f5096c0499d13687af8e91_202_1.png)

图8-6. 在公共地址上打开API

点击地球图标。浏览器将显示一个以*app.github.dev*结尾的基础URL，其中包含你运行在Codespaces上的API的响应。你应该在Web浏览器中看到以下健康检查消息：

```json
{"message":"API health check successful"}
```

你的API正在云端公开运行。复制此基础URL。你将在后面的章节中使用它来连接到你的API。

![](img/d6005007b5f5096c0499d13687af8e91_202_2.png)

第二部分的后续章节将指导你在Codespaces中启动你的API。请遵循这些说明来运行API。每次重新连接到Codespaces时，都需要重新启动API。

### 附加资源

要了解更多关于REST、GraphQL和gRPC特性的信息，请阅读[第2章](#)。

要了解如何创建数据API，请阅读[第一部分](#)（并创建一个作品集项目）。

要了解如何打包API客户端代码并创建SDK，请阅读[第7章](#)。

### 总结

本章涵盖了数据科学家需要了解的关于API的一些基本主题。你了解了主要的API架构风格，包括REST、GraphQL和gRPC。你学习了HTTP动词和状态码的基础知识。你了解了负责任地使用API以及SDK的好处。最后，你看到了学习构建、测试和部署自己的API的价值。

在第9章中，你将开始深入探讨这些主题的细节，学习在数据分析中使用API。

# 第9章

## 使用API进行数据分析

> 你的眼睛看到的比赛比数字好得多。但数字看到了所有的比赛。
—迪恩·奥利弗，体育统计学家

体育界热爱所有形式的*数据分析*——描述事件结果或预测接下来会发生什么的图表、图形和统计数据。当体育迷查看这些数据分析时，他们可能从未考虑过使用了什么数据源来创建它们。在许多情况下，数据源是一个API。在本章中，你将学习使用API和使用Jupyter Notebooks（数据科学家常用的工具）创建数据分析产品的最佳实践。

### 体育分析的自定义指标

最著名的分析形式之一是*自定义指标*，这是一种将复杂的行为、能力和结果总结为一个数字的计算。每项运动都有球员、教练、经理和球迷关注的指标。棒球在指标方面拥有最长的历史，从历史性的*自责分率*（ERA）到现代的*加权得分创造加*（wRC+）和*胜场贡献值*（WAR）。足球迷和专业人士都关注*预期进球*（xG），这是一种定义高质量射门的方法，它激发了各种*秘方模型*。NBA使用*球员效率值*（PER）来衡量篮球运动员的全面价值。

一些最有趣的自定义指标工作正在橄榄球领域进行，NFL赞助了一项名为“大数据碗”的年度分析竞赛，数据学生和专业人士为奖金、工作前景以及看到他们的作品被纳入电视转播的兴奋感而研究和提出新指标。它有一个专门致力于创建新自定义指标的赛道，例如*转换擒抱机会*和*通过群体擒抱准确性进行路径分析*（PASTA）。其中一些已经进入了转播室，更多的即将到来。

每个自定义指标都需要几个组成部分才能成功：

*问题*
    它试图解决什么问题？这个问题应该足够宽泛以具有广泛的应用性，但又足够具体，能为这项运动增添新知识。例如，[KenPom排名](https://kenpom.com/)回答了这个问题：哪些大学篮球队值得进入NCAA锦标赛？

*理论*
    通过选择特定的数字进行衡量并相互权衡，你做出了一个价值判断。你提出了对回答问题至关重要的子组成部分。

*有效的方法*
    底层计算是否支持该指标的目的？

*数据源*
    你能否以合理的频率获取数据来计算该指标？如果数据不可用，出于实际考虑，你的方法和支持理论可能需要进行调整。

*名称*
    这是有趣的部分。名称越有趣，其影响力可能越大。

### 使用API作为梦幻体育自定义指标的数据源

梦幻体育爱好者也喜欢分析和指标。梦幻联赛网站提供了大量的统计数据和图表，但联盟管理者和经理们有时希望创建自己的指标。由于梦幻联赛数据更新频繁，自动化流程是使计算可重复和一致的关键。要在软件代码中收集这些数据，主要有两种选择：API或*网页抓取*。网页抓取涉及使用程序代码读取网站页面的HTML并提取数据。这项技术功能强大但很脆弱：每当网站结构发生变化时，网页抓取代码就会停止工作，必须再次修改和测试。但如果联盟网站维护了API，即使网页的布局或结构发生变化，数据仍然可用。

网络搜索可以找到各种梦幻体育经理分享他们自定义指标供他人使用的例子。我发现功能最丰富的指标是[Leeger Python库](https://github.com/joeygreco/leeger)，它由软件工程师Joey Greco维护。这是一个开源项目，可以从六个梦幻足球网站生成自定义指标。与本章内容相称，Leeger大量使用了API。

你在[第7章](https://www.oreilly.com/library/view/collecting-and-analyzing/9781098108953/)中读到了Joey关于SDK的一些建议。我与他聊了聊他如何使用API通过Leeger创建指标。

### API视角：Joey Greco谈API与自定义指标

你是什么时候开始使用梦幻网站的API的？

2022年初，我意识到每周将我联赛的梦幻分数复制到自己的数据库中既繁琐又容易出错。在一个特别令人沮丧的晚上（在我梦幻联赛0-4战绩后的那个周二），我达到了极限，于是我开始研究当时我使用的梦幻网站（ESPN和MyFantasyLeague）有哪些可用的API。

是什么促使你创建Leeger应用和针对联赛托管网站的梦幻SDK的？

我真的很喜欢为我所有的梦幻联赛保存统计数据。多年来，我慢慢地从在纸质笔记本上计算统计数据，发展到使用Excel，再到手动将它们输入数据库，最后到编写代码从我的梦幻网站检索数据并为我计算。这促使我创建了一个任何人都可以使用的Python SDK，用于做同样的事情（自动从他们的梦幻网站拉取数据，并每周为他们计算统计数据）。在开发Leeger的过程中，我意识到一些梦幻网站要么没有Python SDK，要么有一个过时的/未维护的SDK。我想既然我正在做这件事，不如自己创建它们，于是我就这么做了！

你为你的联赛开发的最喜欢的自定义指标有哪些？

我想我迄今为止最喜欢的是AWAL，它代表“调整后的联赛对战胜场数”。这是一个简单的指标，显示了如果赛程不是因素，一支球队本应获得多少胜场。它查看任何给定的一周，并根据球队在该周得分中的排名为每支球队分配一个分数。你可以在整个赛季中查看这个AWAL，从而清楚地看到表现超出和低于预期的趋势。我创建的其他指标，如球队得分、球队成功和球队运气，都非常有趣。我总是在思考新的方式来审视梦幻统计数据，并从中提取更多意义。这正是它对我来说如此有趣的一部分原因！

Joey创建的Leeger应用包含数十个自定义指标，这些指标是根据从联赛网站API提取的数据计算得出的。它们有着有趣的名字，例如调整后的球队运气和聪明胜场。以下是Greco提到的AWAL统计数据背后的计算公式：

```
AWAL = (teams_outscored_in_week * (1/possible_opponents_in_week)) +
(teams_tied_in_week * (0.5/L))
```

### 创建自定义指标：鲨鱼联赛分数

现在轮到你来创建一个自定义指标了：鲨鱼联赛分数。图9-1展示了你将在本章中创建的项目的高级架构。

![](img/d6005007b5f5096c0499d13687af8e91_207_0.png)

图9-1. 高级架构

它试图回答的问题是：“我们的梦幻联赛有多强？”一个真正的梦幻鲨鱼是那种精通业务的经理：他们为选秀做好准备，他们仔细研究球员市场寻找最佳球员，而且他们似乎总是能派出正确的阵容。一个由这样的老板组成的联赛就是鲨鱼联赛，在这种类型的联赛中进入季后赛是一种荣誉的象征。在鲨鱼联赛中赢得冠军——那是一场值得终生回味的胜利。

鲨鱼联赛分数的理论基于高效经理的几个属性。首先，鲨鱼联赛应该从上到下保持平衡——赛程中不应该有轻松的一周。其次，整个联赛应该都在挑选最佳球员并将他们纳入阵容以得分。一个支持性的理论是，梦幻常规赛统计数据（通常是第1到第14周）比梦幻季后赛（第15周及以后）更合适，因为所有球队都在比赛。

还有一些额外的项目可以说应该包括在内，但SportsWorldCentral API不支持。例如，鲨鱼联赛在每周首发阵容中应该很少或从不出现空缺位置。高效老板的另一个迹象是在“热门自由球员”打出大爆发周之前就签下他们——这将特别难以衡量。

当你学习本章的示例时，你将开发鲨鱼联赛分数，以及两个支持性指标：联赛平衡分数和联赛活力分数。是时候开始了！

### 本章使用的软件

表9-1列出了你将在本章开始使用的一些软件组件。

表9-1. 本章使用的关键工具或服务

| 软件名称 | 用途 |
|---|---|
| backoff | 用于为网络调用添加退避和重试的Python库 |
| httpx | 用于进行网络调用的Python库 |
| Jupyter Notebooks | 交互式数据科学环境 |
| pandas | 数据分析和格式化库 |

#### httpx

你将用于调用API的Python库是httpx。这个库与流行的requests库非常相似，但也支持异步API调用。有关httpx的更多信息，请阅读第4章。

你将使用httpx的27.x版本，以与第一部分中使用的版本保持一致。

#### Jupyter Notebooks

Jupyter Notebooks支持一种独特的数据科学执行方式。这种模式称为*交互式计算*，它允许你混合代码单元格、Markdown注释单元格和结果。单元格从笔记本的顶部流向底部，之前运行过的变量和库对后续运行的单元格可用。（如果你只按顺序运行单元格，那意味着下方的单元格，但你可以不按顺序运行单元格。）除了这种交互模式，Jupyter Notebooks还提供在代码单元格之间运行的Markdown单元格，这使你可以创建格式丰富的文档，将代码、结果和文档交织在一起。笔记本风格的编程被数据科学家广泛使用，他们重视其存储先前工作结果以及创建这些结果的代码的能力。

Jupyter Notebooks在你的GitHub Codespace中默认的VS Code安装中开箱即用。你将通过创建扩展名为.ipynb的文件直接在VS Code中运行笔记本。Jupyter项目还有更多超出本章学习范围的选项和功能；你可以在Jupyter项目主页了解更多。

你将使用Codespaces中默认安装的Jupyter版本。

### pandas

对于使用Python的数据科学家来说，最值得信赖的库之一就是pandas。对于数据科学家而言，它几乎是任何Python程序中首批导入的库之一。pandas库为Python提供了一种名为DataFrame的数据类型，这是一种包含行和列的二维结构。这种类似电子表格的格式是查看行列数据的自然方式。

该库还提供了许多用于数据操作、筛选和格式化的方法。正如本书第1章所述，数据科学家花费超过三分之一的时间来准备和清洗数据。pandas库是处理这类工作的强大工具。官方的pandas用户指南是了解该库的绝佳参考。

你将使用GitHub Codespaces中预装的默认版本pandas。

### 在你的Codespace中安装新库

要安装本章所需的库，请创建一个名为`chapter9/requirements.txt`的文件：

```
.../analytics-project (main) $ cd chapter9
.../chapter9 (main) $ touch requirements.txt
```

使用以下内容更新`chapter9/requirements.txt`：

```
logging ❶
httpx>=0.27.0
backoff>=2.2.1 ❷
```

- ❶ 这是标准的Python日志模块。
- ❷ 该库为API调用提供退避和重试功能。更多详情请参见第7章。

执行以下命令在你的Codespace中安装新库：

```
.../chapter9 (main) $ pip3 install -r requirements.txt
```

你应该会看到一条消息，表明这些库已成功安装。

### 在Codespaces中启动你的API

要访问你的API数据，你需要在终端中启动v0.2版本的API。具体说明请阅读第176页的“在本地运行SportsWorldCentral (SWC) API”。从浏览器地址栏复制你的API URL，作为本章的基础URL使用。

### 创建API客户端文件

你将创建一个独立的Python文件来对你的API进行所有调用。通过将此文件与Jupyter Notebook分开维护，你可以将特定的API相关逻辑集中在一个地方，并使其可供多个notebook使用。

你将使用`backoff`库来实现指数退避和带抖动的重试，这使得你的API调用更加可靠，而不会压垮源API。你将使用HTTPX客户端的上下文管理器风格。第7章使用了这些技术以及更多技术来创建一个功能齐全的Python SDK。在可用时使用SDK对Jupyter Notebooks也很有帮助，但在本章中，你将自己添加大部分功能。

![](img/d6005007b5f5096c0499d13687af8e91_210_0.png)

API的0.2版本有几个你在第一部分中没有创建的新端点。要探索新端点的格式，请使用Swagger UI访问你的API的`/docs`端点上的交互式API文档。

在终端中按如下所示创建一个新的Python文件：

```
.../analytics-project (main) $ cd chapter9
.../chapter9 (main) $ mkdir notebooks
.../chapter9 (main) $ touch notebooks/swc_simple_client.py
```

使用以下代码更新`swc_simple_client.py`：

```
import backoff
import logging
import httpx

HEALTH_CHECK_ENDPOINT = "/" ①
LIST_LEAGUES_ENDPOINT = "/v0/leagues/"
LIST_PLAYERS_ENDPOINT = "/v0/players/"
LIST_PERFORMANCES_ENDPOINT = "/v0/performances/"
LIST_TEAMS_ENDPOINT = "/v0/teams/"
LIST_WEEKS_ENDPOINT = "/v0/weeks/"
GET_COUNTS_ENDPOINT = "/v0/counts/"

logger = logging.getLogger(__name__) ②

@backoff.on_exception( ③
    wait_gen=backoff.expo,
    exception=(httpx.RequestError, httpx.HTTPStatusError),
    max_time=5,
    jitter=backoff.random_jitter
)
def call_api_endpoint(
    base_url: str,
    api_endpoint: str,
    api_params: dict = None ④
) -> httpx.Response:

    try:
        with httpx.Client(base_url=base_url) as client: ⑤
            logger.debug(f"base_url: {base_url}, api_endpoint: {api_endpoint}")
            response = client.get(api_endpoint, params=api_params)
            response.raise_for_status()
            logger.debug(f"Response JSON: {response.json()}") ⑥
            return response
    except httpx.HTTPStatusError as e:
        logger.error(f"HTTP status error occurred: {e.response.text}") ⑦
        return httpx.Response(status_code=e.response.status_code,
                              content=b"API error") ⑧
    except httpx.RequestError as e:
        logger.error(f"Request error occurred: {str(e)}")
        return httpx.Response(status_code=500, content=b"Network error")
    except Exception as e:
        logger.error(f"Unexpected error occurred: {str(e)}")
        return httpx.Response(status_code=500, content=b"Unexpected error")
```

- ① URL端点被设置为变量，可在调用客户端时使用。
- ② 此语句获取日志文件的引用。
- ③ 此装饰器为`call_api_endpoint`函数添加了退避和重试功能。有关设置的更多信息，请参阅`backoff`文档。
- ④ 这允许你向API传递参数。
- ⑤ 此语句以资源管理器风格使用HTTPX客户端，它会进行API调用，然后在完成后清理资源。
- ⑥ 此语句记录API响应中的数据以供调试。
- ⑦ 如果发生错误，它们将以ERROR类型记录。
- ⑧ 在发生错误的情况下，客户端返回一个带有错误代码和消息的`httpx.response`对象。

### 创建你的Jupyter Notebook

首先，在屏幕底部的终端窗口中运行以下命令，以创建本章将使用的新目录和Jupyter Notebook：

```
.../analytics-project (main) $ cd chapter9
.../chapter9 (main) $ mkdir notebooks
.../notebooks (main) $ touch notebooks/shark_league_notebook.ipynb
```

如果你在左侧的资源管理器中打开*chapter9/notebooks*文件夹，你应该会看到*shark_league_notebook.ipynb*。点击打开它。如**图9-2**所示，你将看到一个空白单元格。Jupyter Notebook由这样的单元格组成，你可以用软件代码填充它们来运行命令，或者用Markdown格式的文本来为代码提供上下文和解释。

在文件的右上角，你会看到“Select Kernel”，如**图9-2**所示。

![](img/d6005007b5f5096c0499d13687af8e91_212_0.png)

点击“Select Kernel”。Codespaces应该会提示你“Install/Enable suggested extensions Python + Jupyter”，如**图9-3**所示。选择“Install/Enable suggested extensions Python + Jupyter”。如果出现提示，请在额外的弹出窗口中点击“Install”。

![](img/d6005007b5f5096c0499d13687af8e91_212_1.png)

安装完成后，窗口的标题将变为“Select Another Kernel”，你会看到“Python Environments”的选项。选择“Python Environments”。

窗口的标题将变为“Select a Python Environment”。应该会列出一个Python版本，旁边有一个星号和标签“Recommended”——选择这个Python版本。

### 向你的Notebook添加通用配置

你的notebook开头将包含通用配置和设置。将光标悬停在空的Python单元格上方，点击“+Markdown”以创建一个新的Markdown单元格。在Markdown单元格中输入以下标题：

```
# Shark League Score
## Import Python libraries
```

通过点击单元格左侧的播放图标或按Shift-Enter来运行此单元格。你应该会看到你的消息被格式化为标题。

将光标悬停在此单元格下方，点击“+Code”以创建一个新的Python单元格。在Python单元格中输入以下代码：

```
import pandas as pd
import logging
import swc_simple_client as swc
```

这引用了你创建的名为*swc_simple_client.py*的Python文件。

将所有导入放在notebook的顶部有助于跟踪你正在使用的库。这些导入将适用于此Jupyter Notebook中的所有单元格。

![](img/d6005007b5f5096c0499d13687af8e91_213_0.png)

正如第8章所述，日志记录是使用API的重要组成部分。你将配置一个名为*shark_notebook.log*的日志文件来存储在notebook中生成的日志消息。这些日志文件被你的仓库的*.gitignore*文件排除在外，因此它们不会被提交到你的仓库，这是一个好的做法。

添加另一个包含以下文本的Markdown单元格：

```
## Configure logging
```

添加并运行一个包含以下内容的Python代码单元格：

```
for handler in logging.root.handlers[:]:
    logging.root.removeHandler(handler)

logging.basicConfig(
    filename='shark_notebook.log',
    level=logging.INFO,
)
```

### 设置笔记本变量

添加并运行一个包含以下内容的 Python 代码单元格：

```
base_url = "[insert your API base URL]" ❶
```

❶ 在引号内，你应该放入在 Codespaces 上本地运行的 API 的基础 URL，不带反斜杠，例如，https://fluffy-lemur-12345-8000.app.github.dev。

# 处理你的 API 数据

接下来的几个单元格使用导入的 `call_api_endpoint()` 函数来调用 API 并获取一个 `httpx.Response` 对象。然后，它们使用 `Response.json()` 提取 API 数据并将其存储在 pandas DataFrame 中。

添加一个包含以下文本的 Markdown 单元格：

```
## 获取最高分数
### 使用端点：LIST_WEEKS_ENDPOINT
```

此代码根据自定义评分类型检索 SportsWorldCentral 联赛的最高分数，这些分数将用于计算联赛果汁分数。像这样的高度自定义值是从网站 API 检索数据的最佳示例。虽然你可能可以使用公开的 NFL 评分数据来估算总可能得分，但这需要大量努力，并且可能与网站计算的最终总数略有不同。由于网站提供了这些数据，你可以轻松获得与联赛总数完全匹配的结果。

![](img/d6005007b5f5096c0499d13687af8e91_214_0.png)

从这里开始，代码单元格的内容和输出将一起显示。代码将在顶部，输出将跟在 OUTPUT 语句之后。

添加并运行一个包含以下内容的 Python 代码单元格：

```
week_api_response = swc.call_api_endpoint(base_url,swc.LIST_WEEKS_ENDPOINT)
weeks_df = pd.DataFrame(week_api_response.json()) ❶
weeks_df['year'] = weeks_df['week_number'].str.slice(0, 4).astype(int) ❷

max_totals_grouped_df = weeks_df.groupby('year').agg( ❸
    ppr_12_max_points=('ppr_12_max_points', 'sum'),
    half_ppr_8_max_points=('half_ppr_8_max_points', 'sum'))

display(max_totals_grouped_df)
```

OUTPUT:
year ppr_12_max_points  half_ppr_8_max_points
2023           21048.0                14800.0

❶ 这将以字典格式提取数据并创建一个 DataFrame。

❷ 这使用了 pandas 的 `str.slice` 方法从 `week_number` 中获取年份子字符串。

❸ 这使用了 pandas 的 `groupby().agg()` 方法按年份对数据进行分组，并计算两种联赛类型的最高分数。

接下来，你将检索联赛信息。添加一个包含以下文本的 Markdown 单元格：

```
## 获取联赛评分类型
### 使用端点：LIST_LEAGUES_ENDPOINT
```

添加并运行一个包含以下内容的 Python 代码单元格：

```
league_api_response = swc.call_api_endpoint(base_url,swc.LIST_LEAGUES_ENDPOINT)
leagues_df = pd.DataFrame(league_api_response.json())
leagues_df = leagues_df.drop(columns=['teams','last_changed_date']) ❶
display(leagues_df)
```

OUTPUT:
   league_id                          league_name scoring_type  league_size
0       5001  Pigskin Prodigal Fantasy League          PPR           12
1       5002       Recurring Champions League     Half-PPR            8
2       5003                   AHAHFZZFFFL     Half-PPR            8
3       5004  Gridiron Gurus Fantasy League          PPR           12
4       5005               Best League Ever          PPR           12
...

❶ 此语句使用 pandas 的 `drop` 方法从 DataFrame 中排除列。

接下来，你将检索每个联赛的总得分，以与最大潜力进行比较。添加一个包含以下文本的 Markdown 单元格：

```
## 获取常规赛总得分 - 按球队
### 使用端点：LIST_TEAMS_ENDPOINT
```

此代码部分包含两种在使用 pandas 处理 API 数据时很有用的技术。SportsWorldCentral API 返回的 JSON 数据在 `weekly_scores` 元素中包含多个嵌套字典，但你希望每周只有一行。你还想从嵌套列中提取多个列。你将使用 pandas 的 `json_normalize()` 函数来完成这些任务。

此部分还介绍了 pandas 的 `groupby().sum()` 方法，它类似于 SQL 的 `GROUP BY` 语句。你将使用它来汇总所有每周得分值，并给出整个梦幻常规赛的总分。（NFL 进行 18 周比赛，但 SportsWorldCentral 将第 1 至 14 周视为梦幻常规赛，其余为季后赛。）

添加并运行一个包含以下内容的 Python 代码单元格：

```
team_api_response = swc.call_api_endpoint(base_url,swc.LIST_TEAMS_ENDPOINT)

teams_parsed_df = pd.json_normalize(team_api_response.json(), 'weekly_scores',
                                    ['league_id', 'team_id', 'team_name']) ❶

teams_parsed_df['year'] = (teams_parsed_df['week_number']
                           .str.slice(0, 4).astype(int)) ❷
teams_parsed_df['week'] = (teams_parsed_df['week_number']
                           .str.slice(4, 6).astype(int))

#get only regular season teams
teams_regular_season_df = teams_parsed_df.query('week <= 14')

#get team season totals
team_totals_df = teams_regular_season_df.groupby(
    ['league_id', 'team_id', 'year'], as_index = False
)['fantasy_points'].sum() ❸

team_totals_df.head()
```

❶ pandas 的 `json_normalize()` 函数将嵌套的 JSON 数据分解为多行并提取新列。

❷ pandas 的 `str.slice()` 方法用于从 `week_number` 字段中提取年份和周数值。

❸ 此 `groupby` 语句按联赛、球队和年份对梦幻得分求和。

# 计算联赛平衡分数

数据加载和格式化完成后，你可以计算你的第一个指标：联赛平衡分数。这个指标背后的直觉是，一个高质量的联赛是一个平衡的联赛。联赛不是由一两支顶级球队主导，而是拥有一支支都具有竞争力的平衡球队。

平衡的联赛在其球队常规赛总得分中的变异性较小。衡量变异性的方法之一是计算数值的*标准差*。然而，高得分系统的联赛往往具有更高的变异性，使得比较不同得分系统的联赛变得困难。为了调整这一点，你将使用每个联赛常规赛总得分的*变异系数*。它取联赛总得分的*标准差*并除以总得分的*平均值*。

这为你提供了一个衡量数值间相对变异性的指标，该指标调整了整体得分系统的影响。CV 在这种情况下有效的原因是它是*无量纲的*，这意味着它可以跨不同大小的数值进行比较——在这种情况下是得分系统。以下是你将使用的精确公式：

> LeagueBalanceScore = 100 - stdev(LeagueRegularSeasonTotal)/mean(LeagueRegularSeasonTotal) * 100

CV 越低表示变异越小，但你希望一个指标的值越高越好。你还希望它与联赛果汁分数（最大值为 100）具有可比性。为了实现这一点，你将其乘以 100 并从 100 中减去，以得到一个与联赛果汁分数规模相似的数字，并且较大的数字更好，这也与联赛果汁分数相匹配。

添加另一个 Markdown 单元格，包含以下文本：

```
## 联赛平衡分数
### 使用联赛常规赛总得分的变异系数 (CV)
```

此部分还使用 lambda 命令在聚合期间执行 Python 代码。你将在其他几个地方使用它。

添加并运行一个包含以下内容的 Python 代码单元格：

```
league_stats_df = team_totals_df.groupby(['league_id', 'year']).agg(
    league_points_sum=('fantasy_points', 'sum'),
    league_points_mean=('fantasy_points', 'mean'),
    league_points_stdev=('fantasy_points', 'std'),
    league_balance_score=('fantasy_points',
                          lambda x: (100 - (x.std() / x.mean()) * 100))
).reset_index()

display(league_stats_df.sort_values(by='league_balance_score',
                                    ascending=False))
```

## 计算联盟活力分数

你将计算的第二个指标是联盟活力分数，它代表联盟在整个赛季中获得的潜在分数的百分比。这反映了联盟所有者从橙子中榨取了多少汁液，即首发阵容中包含了多少潜在分数。在梦幻橄榄球中，如果每周的最高得分者坐在某人的替补席上，那并没有太大好处。在一个高质量的联盟中，经理们会设置能从球队中获得最大收益的首发阵容。

计算中的一个复杂之处在于，最大分数因联盟规模和得分类型的不同而异。在计算分数之前，你需要将已经准备好的三个数据框合并为一个数据框：

- `league_stats_df`：包含每支球队和每年的总得分。
- `max_totals_grouped_df`：包含常规赛的自定义最大分数总和。
- `leagues_df`：包含每个联盟的得分类型和联盟规模，以便与自定义最大分数进行匹配。

你将使用的精确公式如下：

$LeagueJuiceScore = 100 * (LeagueTotalPoints)/MaxPotentialPoints)$

添加另一个 Markdown 单元格，包含以下文本：

```
## 联盟活力分数
### 比较联盟得分与最大潜在得分
```

添加并运行一个 Python 代码单元格，包含以下内容：

```python
league_stats_with_league_max_df = (league_stats_df[
    ['league_id','year', 'league_points_sum','league_balance_score']]
                .merge(max_totals_grouped_df,left_on = 'year', right_on='year'))❶

combined_metrics_df = (leagues_df[
    ['league_id','league_name','scoring_type', 'league_size']]❷
    .merge(league_stats_with_league_max_df,
           left_on = 'league_id', right_on = 'league_id'))

combined_metrics_df['league_juice_score'] = combined_metrics_df.apply(❸
    lambda row: (
        100 * (row['league_points_sum'] / row['ppr_12_max_points'])❹
        if (row['scoring_type'] == 'PPR' and row['league_size'] == 12)
        else (
            100 * (row['league_points_sum'] / row['half_ppr_8_max_points'])
            if (row['scoring_type'] == 'Half-PPR' and row['league_size'] == 8)
            else None
        )
    ),
    axis=1
)

combined_metrics_df = (combined_metrics_df.drop(
    columns=['scoring_type','league_size','league_points_sum'
            ,'ppr_12_max_points','half_ppr_8_max_points',] )
)
display(combined_metrics_df)
```

- ❶ 第一步是将 `league_stats_df` 与 `max_totals_grouped_df` 合并。
- ❷ 接下来，你将 `leagues_df` 与上一步的输出合并。
- ❸ 此部分使用 `apply()` 方法对每一行执行 lambda 函数，以计算自定义的 `league_juice_score` 值。
- ❹ 你将比率乘以 100 使其成为百分比，并进行缩放以匹配联盟平衡分数。

此单元格的输出如图 9-5 所示。

| league_id | league_name | year | league_balance_score | league_juice_score |
|---|---|---|---|---|
| 0 | 5001 | Pigskin Prodigal Fantasy League | 2023 | 88.994643 | 84.063173 |
| 1 | 5002 | Recurring Champions League | 2023 | 94.845345 | 74.171001 |
| 2 | 5003 | AHAHFZZFFL | 2023 | 85.315897 | 69.887841 |
| 3 | 5004 | Gridiron Gurus Fantasy League | 2023 | 87.067786 | 82.268485 |
| 4 | 5005 | Best League Ever | 2023 | 86.859170 | 79.642259 |

图 9-5. 联盟活力分数

# 创建鲨鱼联盟分数

在你的 API 数据被处理、清洗和合并之后，你已经准备好获得回报：构建你的鲨鱼联盟分数。根据你决定将联盟活力分数权重加倍，你将使用的最终公式是：

$SharkLeagueScore = 2 * (LeagueJuiceScore) + LeagueBalanceScore$

添加另一个 Markdown 单元格，包含以下文本：

```
# 创建鲨鱼联盟分数
## 鲨鱼联盟分数 = (2 * 联盟活力分数) + 联盟平衡分数
```

添加并运行一个 Python 代码单元格，包含以下内容：

```python
combined_metrics_df['shark_league_score'] = combined_metrics_df.apply(
    lambda league: (2 * league['league_juice_score']) +
    league['league_balance_score'],
    axis=1
)
display(combined_metrics_df.sort_values(by='shark_league_score',
    ascending=False))
```

此单元格的输出如图 9-6 所示。

| league_id | league_name | year | league_balance_score | league_juice_score | shark_league_score |
|---|---|---|---|---|---|
| 0 | 5001 | Pigskin Prodigal Fantasy League | 2023 | 88.994643 | 84.063173 | 257.120989 |
| 3 | 5004 | Gridiron Gurus Fantasy League | 2023 | 87.067786 | 82.268485 | 251.604756 |
| 4 | 5005 | Best League Ever | 2023 | 86.859170 | 79.642259 | 246.143688 |
| 1 | 5002 | Recurring Champions League | 2023 | 94.845345 | 74.171001 | 243.187348 |
| 2 | 5003 | AHAHFZZFFL | 2023 | 85.315897 | 69.887841 | 225.091580 |

图 9-6. 鲨鱼联盟分数

恭喜，你已经根据来自 SportsWorldCentral API 的自定义数据计算出了鲨鱼联盟分数。

### 附加资源

要讨论篮球中统计数据的价值，请阅读“NBA Insider: Is It Numbers or Talent? Sorting Fact, Fiction in NBA Stats Wave”。

要继续构建你的 pandas 知识，我推荐 *Python for Data Analysis: Data Wrangling with pandas, NumPy, and Jupyter*（O’Reilly，2022）。它由 pandas 的创建者 Wes McKinney 撰写。

要了解更多可以使用来自 nfl_data_py 的橄榄球数据创建的详细图表，我推荐书籍 *Football Analytics with Python & R: Learning Data Science Through the Lens of Sports* Eager 和 Erickson（O’Reilly，2023）。

要获取更多关于为你的笔记本格式化 Markdown 的技巧，请阅读 Markdown 指南。

要了解变异系数在其他领域的更多应用，请阅读“Coefficient of Variation: Meaning and How to Use It”。

如果你想探索更多使用 Python 在梦幻橄榄球中进行数据分析的用途，Nathan Braun 在 https://fantasycoding.com 提供课程和书籍。

### 总结

在本章中，你学习了如何使用 API 数据创建自定义指标。你计算了鲨鱼联盟分数，并在此过程中学习了如何使用 pandas 和 Jupyter Notebooks。

在第 10 章中，你将通过在使用 Apache Airflow 构建的数据管道中调用 API 来构建你的 API 和数据科学技能。

# 第 10 章
在数据管道中使用 API

> 在最简单的形式中，管道可能仅从一个来源（如 REST API）提取数据，并加载到目标（如数据仓库中的 SQL 表）。然而，在实践中，管道通常由多个步骤组成……然后才将数据交付到其最终目的地。
—James Densmore *Data Pipelines Pocket Reference*（O’Reilly，2021）

在第 9 章中，你使用 Jupyter Notebook 查询 API 并创建数据分析。直接在笔记本中查询对于探索性数据分析很有用，但它要求你一遍又一遍地查询 API。当数据团队为生产创建分析产品时，他们会实现计划流程，以他们需要的格式保持源数据的最新副本。这些结构化流程被称为*数据管道*，因为源数据流入管道并被准备和存储以创建数据产品。这些流程的其他常见术语是*提取、转换、加载（ETL）*或*提取、加载、转换（ELT）*，具体取决于其实现的技术细节。*数据工程师*是专注于数据管道开发和运营的专业角色，但在许多组织中，数据科学家、数据分析师和基础设施工程师也执行这项工作。

在本章中，你将创建一个数据管道，使用 Apache Airflow（一个流行的开源工具，用于使用 Python 管理数据管道）来读取 SportsWorldCentral 梦幻橄榄球球员数据。

## 数据管道的数据源类型

数据管道的潜在数据源几乎是无穷无尽的。以下是一些示例：

- **API**
  REST API 是本书的重点，它们是数据管道的重要数据源。与全量加载相比，它们更适合增量更新，因为发送数据源的全部内容可能需要多次网络调用。其他 API 风格，如 GraphQL 和 SOAP，也很常见。

- **批量文件**
  大型数据集通常以某种类型的批量文件形式共享，可以下载并进行处理。这是处理非常大的数据源的一种高效方式。这些文件的格式可能各不相同，但 CSV 和 Parquet 是数据科学应用中流行的格式。

- **流数据和消息队列**
  对于数据的近实时更新，Apache Kafka 或 AWS Kinesis 等流数据源提供持续的更新流。

- **消息队列**
  RabbitMQ 或 AWS SQS 等消息队列软件提供异步消息传递，允许将事务发布到一个暂存位置，供订阅者稍后获取。

- **直接数据库连接**
  连接到源数据库允许消费者以其原始格式获取数据。这些在组织内部共享数据比向外部消费者共享更为常见。

在本章中，你将创建一个使用 REST API 和批量文件的管道。

## 规划你的数据管道

你的目标是读取 SportsWorldCentral 数据并将其存储在你可以保持更新的本地数据库中。这使你能够创建分析产品，如报告和仪表板。对于此场景，你将假设 API 不允许完整下载数据，因此你需要使用批量文件进行初始加载。

在初始加载之后，你希望每天获取任何新记录或已更新记录的更新。这些更改的记录通常被称为 *delta* 或 *deltas*，使用数学术语表示“变化”。通过仅处理更改的记录，更新过程将运行得更快，并使用更少的资源（花费更少的资金）。

图 10-1 展示了你正在规划的数据管道。

![图 10-1. 你的数据管道计划](img/d6005007b5f5096c0499d13687af8e91_224_0.png)

该管道包括两个源：批量数据文件和 API。圆角框代表两个 ETL 过程，它们都将更新分析数据库，这是一个用于创建仪表板和报告等分析产品的本地数据库。

## 使用 Apache Airflow 编排数据管道

> Airflow 最好被看作是网络中的一只蜘蛛：它位于你的数据处理过程的中心，并协调在不同（分布式）系统中发生的工作。
> ——Julian de Ruiter 和 Bas Harenslak，《Data Pipelines with Apache Airflow》（Manning, 2021）

在生产环境中运行多个数据处理工作流很快就会变得复杂。调度、错误处理和重启失败的流程需要大量的规划和设计。这些任务被称为 *编排*，这正是 Apache Airflow 的用途。随着数据管道数量的增长，你将受益于使用编排软件，而不是自己编写所有这些任务。Airflow 是一个功能齐全的开源引擎，使用 Python 进行配置，它处理数据管道中涉及的许多重复性任务。

Airflow 有一些在其他数据科学编程中不使用的专业术语。Astronomer 的 [Airflow 术语表](https://www.astronomer.io/guides/airflow-glossary/) 是这些术语的完整来源，但我将与你分享其中最重要的一些。

Airflow 使用来自数学图论的术语。在图论中，*节点* 是一个过程，*边* 是节点之间的流。使用这个术语，*有向无环图*（DAG）是一个顶层过程，包含单向进行的步骤，没有任何循环或递归逻辑。

图 10-2 展示了节点和边在 DAG 中如何相互关联。

![图 10-2. 有向无环图](img/d6005007b5f5096c0499d13687af8e91_225_0.png)

你将为每个 DAG 创建一个 Python 文件。DAG 中的每个步骤称为一个 *任务*，这是 Airflow 中的基本执行单元。每个任务将在 DAG 的图形图中显示为一个单独的框。

*操作符* 是任务的预定义模板。在本章中，你将使用 Http Operator 来调用你的 API，使用 PythonOperator 来更新你的分析数据库。Airflow 内置了与数据库、S3 存储桶和多个其他功能交互的操作符。社区提供了数十个其他操作符，列在 [Airflow 操作符和钩子参考](https://airflow.apache.org/docs/apache-airflow/stable/operators-and-hooks-ref.html) 中。

你将学习使用的最后一件事是 *XCom*，它代表 *跨通信*。XComs 用于在任务之间传递信息和数据。

### 在 GitHub Codespaces 中安装 Apache Airflow

图 10-3 展示了你将在本章中创建的项目的高级架构。

![图 10-3. Airflow 项目的架构](img/d6005007b5f5096c0499d13687af8e91_225_1.png)

你将使用在“开始使用你的 GitHub Codespace”（第 174 页）中创建的第二部分 GitHub Codespace。如果你还没有创建第二部分 Codespace，你现在可以完成该部分。

在启动 Codespace 之前，通过单击 Codespace 旁边的省略号，然后单击“更改机器类型”，将机器类型更改为四核机器。这是必要的，因为 Airflow 同时运行多个服务。

你将在 Codespace 中安装 Airflow 并执行基本配置，使你能够从图表中创建数据管道。（这将是一个用于演示目的的非生产设置。在生产中使用 Airflow 之前，需要进行额外的设置。）

Airflow 可以使用 Docker 或 pip 安装。你将使用 Docker 版本。你将按照“在 Docker 中运行 Airflow”中的说明进行操作，并进行一些自定义。

首先，在你的 Codespace 的 *chapter10* 文件夹中创建一个 *airflow* 目录，并切换到该目录：

```
.../chapter10 (main) $ mkdir airflow
.../chapter10 (main) $ cd airflow
.../airflow (main) $
```

接下来，使用 curl 命令检索用于运行 Docker 版本 Airflow 的 *docker-compose.yaml* 文件副本。从 Airflow 官方网站获取此文件，并指定版本。本章演示使用版本 2.9.3，但你可以按照 Airflow 文档中列出的最新稳定版本进行操作：

```
.../airflow (main) $ curl -Lf0 \
'https://airflow.apache.org/docs/apache-airflow/2.10.0/docker-compose.yaml'
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 11342  100 11342    0     0   410k      0 --:--:-- --:--:-- --:--:--   410k
```

文件 *docker-compose.yaml* 包含从 Docker Hub 下载镜像的说明，以及用于在你的环境中配置软件的环境选项。

打开 *docker_compose.yaml* 并查看 volumes: 部分：

```
volumes:
  - ${AIRFLOW_PROJ_DIR:-.}/dags:/opt/airflow/dags
  - ${AIRFLOW_PROJ_DIR:-.}/logs:/opt/airflow/logs
  - ${AIRFLOW_PROJ_DIR:-.}/config:/opt/airflow/config
  - ${AIRFLOW_PROJ_DIR:-.}/plugins:/opt/airflow/plugins
```

此部分创建 Docker *卷*，这些是 Docker 容器内可用的虚拟驱动器，映射到你的 Codespace 存储中的文件。它们相对于 Airflow 项目目录，在你的 Codespace 中将是 *airflow*。例如，你 Codespace 中的 *airflow/dags* 将被 Docker 中运行的 Airflow 应用程序引用为 */opt/airflow/dags*。（这在本章后面创建连接时很重要。）

创建映射到这些卷的目录，然后为 Airflow 用户 ID 配置环境变量：

```
.../airflow (main) $ mkdir -p ./dags ./logs ./plugins ./config
.../airflow (main) $ echo -e "AIRFLOW_UID=$(id -u)" > .env
```

创建 *docker-compose.override.yaml*：

```
.../airflow (main) $ touch docker-compose.override.yaml
```

你将使用此文件覆盖你下载的 *docker-compose.yaml* 文件中的一些标准配置设置。使用覆盖文件允许你保持 *docker-compose.yaml* 文件与你下载时完全相同，并将所有自定义内容放在一起，这使故障排除更容易。它还允许你在 Airflow 升级时使用新版本更新 *docker-compose.yaml*。使用以下内容更新 *docker-compose.override.yaml*：

```
#these are overrides to the default docker compose
x-airflow-common:
  &airflow-common
  environment:
    &airflow-common-env
    AIRFLOW__CORE__LOAD_EXAMPLES: 'false' ❶

services:
  airflow-webserver:
    <<: *airflow-common
    command: webserver
    environment:
      <<: *airflow-common-env
      AIRFLOW__WEBSERVER__ENABLE_PROXY_FIX: 'True' ❷
  airflow-scheduler:
    <<: *airflow-common
    command: scheduler
    environment:
      <<: *airflow-common-env
      AIRFLOW__SCHEDULER__MIN_FILE_PROCESS_INTERVAL: '30' ❸
```

❶ 此设置将隐藏内置的 Airflow 示例，以免它们在本章中分散注意力。

❷ 此设置将允许你在 Codespaces 中使用 Airflow Web 界面。

❸ 此设置告诉 Airflow 在开发过程中更频繁地检查代码更改。

现在，你可以使用 `docker compose up airflow-init` 命令，通过 *docker-compose.yaml* 和 *docker-compose.override.yaml* 文件来初始化 Docker 环境。此命令将下载 Airflow 软件，并配置用户 ID 及其他详细信息。请执行以下命令：

```
.../airflow (main) $ docker compose up airflow-init
[+] Running 44/3
 redis Pulled
 postgres Pulled
 airflow-init Pulled
 ...
airflow-init-1 | 2.10.0
airflow-init-1 exited with code 0
```

此命令将运行几分钟，期间会执行许多命令。如果输出以 “exited with code 0” 结尾，则表示成功。你的环境已初始化完成，无需再次执行此命令。

现在可以运行 Airflow 了。要启动 Airflow Web 界面，请执行以下命令：

```
.../airflow (main) $ docker compose up -d
[+] Running 7/7
 ✔ Container airflow-postgres-1 Healthy
 ✔ Container airflow-redis-1 Healthy
 ✔ Container airflow-airflow-init-1 Exited
 ✔ Container airflow-airflow-webserver-1 Started
 ✔ Container airflow-airflow-triggerer-1 Started
 ✔ Container airflow-airflow-scheduler-1 Started
 ✔ Container airflow-airflow-worker-1 Started
```

尽管你会看到一个弹出窗口来启动 Web UI，但我发现有时 Web UI 需要几分钟来准备就绪，因此不要点击“确定”。相反，请等待几分钟，然后在你的 Codespace 中选择“端口”选项卡。你将看到 Web 界面的转发地址。点击地球图标在浏览器中打开 UI，如图 10-4 所示。

| 端口 | 转发地址 | 运行进程 | 可见性 |
| :--- | :--- | :--- | :--- |
| 8080 | https://vigil... | /usr/bin/docker-proto -proto t... | 私有 |
| 8501 | https://vigilant-umbra... | 在浏览器中打开 | 私有 |

图 10-4. 打开 Airflow Web 界面

你将看到登录页面。输入用户名 **airflow** 和密码 **airflow**，然后点击“登录”。（这些初始凭据仅用于演示。）你将看到运行在你的 Codespace 中的 Airflow 应用程序的 Web 界面，如图 10-5 所示。刚开始时，没有列出任何 DAG。随着你创建 DAG 来满足数据管道需求，你将了解更多关于 Airflow 的功能。

![](img/d6005007b5f5096c0499d13687af8e91_229_0.png)

### 创建你的本地分析数据库

你的数据管道将用于向本地数据库插入和更新玩家记录。这是一种常见的数据科学模式：从源数据更新数据库，然后从数据库创建模型、指标和报告。切换到 *dags* 目录，并按如下方式创建数据库和玩家表：

```
.../airflow (main) $ cd dags
.../dags (main) $ sqlite3 analytics_database.db
SQLite version 3.45.3 2024-04-15 13:34:05
Enter ".help" for usage hints.
sqlite> CREATE TABLE player (
    player_id INTEGER PRIMARY KEY,
    gsis_id TEXT,
    first_name TEXT,
    last_name TEXT,
    position TEXT,
    last_changed_date DATE
);
sqlite> .exit
```

### 在 Codespaces 中启动你的 API

你的 Airflow 管道需要一个正在运行的 SportsWorldCentral API 副本来获取更新。请按照第 176 页“在本地运行 SportsWorldCentral (SWC) API”中的说明，在 Codespaces 的另一个终端窗口中启动你的 API，并从浏览器地址栏复制基础 URL。你将在下一节中配置 Airflow 以引用该 API 的基础 URL。

### 配置 Airflow 连接

Airflow *连接* 允许你将数据源和目标的信息存储在服务器中，而不是代码中。这对于维护用于开发、测试和生产的独立 Airflow 环境非常有用。你将为你的 API 和分析数据库创建连接。

在 Airflow UI 中，选择“管理” > “连接”。点击加号添加新的连接记录。现在，你将使用之前在 *docker-compose.yaml* 文件中查看的 *卷* 映射。使用以下值：

- *连接 ID*：**analytics_database**
- *连接类型*：Sqlite
- *描述*：**用于存储本地分析数据的数据库。**
- *Schema*：**/opt/airflow/dags/analytics_database.db**

其余值留空，然后点击“保存”。

接下来，添加 API 连接的连接：

- *连接 ID*：**sportsworldcentral_url**
- *连接类型*：HTTP
- *描述*：**用于调用 SportsWorldCentral API 的 URL。**
- *主机*：输入在 Codespaces 中运行的 API 的基础 URL。

其余值留空，然后点击“保存”。你应该看到列出了两个连接，如图 10-6 所示。

| 连接 ID | 连接类型 | 描述 | 主机 |
| :--- | :--- | :--- | :--- |
| analytics_database | sqlite | 用于存储本地分析数据的数据库。 | |
| sportsworldcentral_url | http | 用于调用 SportsWorldCentral API 的 URL。 | https://example-url.app.github.dev/ |

图 10-6. 已配置的 Airflow 连接

### 创建你的第一个 DAG

图 10-7 展示了使用两个 DAG 实现的 Airflow 管道。*bulk_player_file_load.py* DAG 将从批量文件执行分析数据库的初始加载，该文件在本书第一部分中提供。该文件位于你的代码库的 *chapter10/complete* 文件夹中，但由于篇幅限制，本章不对其进行详细讲解。

![](img/d6005007b5f5096c0499d13687af8e91_231_0.png)

创建使用 API 数据的 DAG，即 `recurring_player_api_insert_update_dag.py`。此 DAG 使用 SportsWorldCentral API 对数据库执行增量更新。切换到 `dags` 目录并创建 `recurring_player_api_insert_update_dag.py` 文件：

```
.../airflow (main) $ cd dags
.../dags (main) $ touch recurring_player_api_insert_update_dag.py
```

将以下内容添加到 `recurring_player_api_insert_update_dag.py` 文件中：

```python
import datetime
import logging
from airflow.decorators import dag
from airflow.providers.http.operators.http import HttpOperator
from airflow.operators.python import PythonOperator
from shared_functions import upsert_player_data

def health_check_response(response):
    logging.info(f"Response status code: {response.status_code}")
    logging.info(f"Response body: {response.text}")
    return response.status_code == 200 and response.json() == {
        "message": "API health check successful"
    }

def insert_update_player_data(**context):
    player_json = context["ti"].xcom_pull(task_ids="api_player_query")
    if player_json:
        upsert_player_data(player_json)
    else:
        logging.warning("No player data found.")

@dag(schedule_interval=None)
def recurring_player_api_insert_update_dag():
    api_health_check_task = HttpOperator(
        task_id="check_api_health_check_endpoint",
        http_conn_id="sportsworldcentral_url",
        endpoint="/",
        method="GET",
        headers={"Content-Type": "application/json"},
        response_check=health_check_response,
    )
    temp_min_last_change_date = "2024-04-01"
    api_player_query_task = HttpOperator(
        task_id="api_player_query",
        http_conn_id="sportsworldcentral_url",
        endpoint=(
            f"/v0/players/?skip=0&limit=100000&minimum_last_changed_date="
            f"{temp_min_last_change_date}"
        ),
        method="GET",
        headers={"Content-Type": "application/json"},
    )

    player_sqlite_upsert_task = PythonOperator(
        task_id="player_sqlite_upsert",
        python_callable=insert_update_player_data,
        provide_context=True,
    )

    # Run order of tasks
    api_health_check_task >> api_player_query_task >> player_sqlite_upsert_task

# Instantiate the DAG
dag_instance = recurring_player_api_insert_update_dag()
```

1.  此导入允许你使用 @dag 装饰器定义 DAG。
2.  这两个导入允许你在任务中使用预定义的操作符。
3.  这是一个单独 Python 文件的导入，其中包含一个在两个 DAG 之间共享的函数。
4.  这是验证下面定义的 api_health_check_task 响应的代码。这是第一个任务，它允许 DAG 在继续执行其他任务之前验证 API 的状态。
5.  这定义了一个将被任务调用的函数。
6.  这行代码使用 XCom 从第二个任务中检索数据。
7.  这里，它将 XCom 中的数据传递给共享的 upsert_player_data 函数，该函数定义在单独的文件中。
8.  这是主要的 DAG 定义。它使用 @dag 装饰器将 Python 函数定义为 DAG。任务在此方法内定义。
9.  第一个任务使用 HttpOperator 模板调用 API 的健康检查端点。它添加了一个 response_check 方法，以便在继续之前检查 API 的状态。
10. 在此示例中，最小最后更改日期是硬编码的。在生产环境中，可以使用 Airflow 模板变量来获取前一天的更新。

### 编写共享函数

尽管两个 DAG 的数据源不同，但它们都对分析数据库执行 *upsert* 操作，这意味着如果数据库中已存在源记录，代码会更新它；否则插入新记录。由于此任务在两个 DAG 之间共享，你将创建一个单独的 Python 文件，其中包含一个共享函数。创建 `shared_functions.py` 文件：

```
.../dags (main) $ touch shared_functions.py
```

将以下内容添加到 `shared_functions.py` 文件中：

```
import logging
import json
from airflow.hooks.base import BaseHook

def upsert_player_data(player_json):
    import sqlite3
    import pandas as pd

    # Fetch the connection object
    database_conn_id = 'analytics_database'
    connection = BaseHook.get_connection(database_conn_id)
    sqlite_db_path = connection.schema

    if player_json:
        player_data = json.loads(player_json)

        # Use a context manager for the SQLite connection
        with sqlite3.connect(sqlite_db_path) as conn:
            cursor = conn.cursor()

            # Insert each player record into the 'player' table
            for player in player_data:
                try:
                    cursor.execute("""
                        INSERT INTO player (
                            player_id, gsis_id, first_name, last_name,
                            position, last_changed_date
                        )
                        VALUES (?, ?, ?, ?, ?, ?)
                        ON CONFLICT(player_id) DO UPDATE
                        SET
                            gsis_id = excluded.gsis_id,
                            first_name = excluded.first_name,
                            last_name = excluded.last_name,
                            position = excluded.position,
                            last_changed_date = excluded.last_changed_date
                    """, (
                        player['player_id'], player['gsis_id'],
                        player['first_name'],
                        player['last_name'],
                        player['position'],
                        player['last_changed_date']
                    ))
                except Exception as e:
                    logging.error(
                        f"Failed to insert player {player['player_id']}: {e}")
                    raise

    else:
        logging.warning("No player data found.")
        raise ValueError(
            "No player data found. Task failed due to missing data.")
```

❶ 这两个导入语句放在 Python 方法内部。这是因为 Airflow 会频繁解析 DAG 代码，并会重新加载位于 Python 文件顶部的已导入库。

❷ 此语句使用 Airflow 钩子来检索你在 Airflow 用户界面中定义的连接。

❸ 这使用数据库游标在你的分析数据库上执行 SQL 查询。

❹ 此语句使用数据库游标执行参数化 SQL 查询。

❺ 此 SQL 语句提供了 upsert 功能，如果记录已存在则更新，否则插入。

此函数接收来自 API 的数据作为参数，然后使用你在用户界面中定义的 Airflow 连接将数据加载到 SQLite 数据库中。这是一个参数化 SQL 查询，其中输入数据通过 VALUES (?, ?, ?, ?, ?, ?, ?) 引用。这是防止 SQL 注入攻击的重要措施，如果恶意行为者在源数据字段中插入代码（而你的进程期望的是数据），就可能发生此类攻击。

### 运行你的 DAG

在运行 DAG 之前，请检查你的 API 是否已启动并正在运行。返回到 Airflow UI，你将看到你的 DAG 已列出，如图 10-8 所示。用户界面功能太多，无法在本章中全部涵盖，但你可以在 “UI / Screenshots” 中阅读有关用户界面的信息。

![](img/d6005007b5f5096c0499d13687af8e91_236_0.png)

图 10-8. 列在 Airflow 主页上的 DAG

点击 `recurring_player_api_insert_update_dag`，然后点击 Graph。你将看到使用你在代码中分配的 `task_id` 名称的 Airflow 任务序列，如图 10-9 所示。

![](img/d6005007b5f5096c0499d13687af8e91_237_0.png)

图 10-9. 第一个 DAG 的图视图

点击触发 DAG 按钮（其图标为三角形）来触发你的 DAG。如果代码和连接配置正确，你的 DAG 中的每个任务都应在一分钟左右完成，并显示绿色方框。点击标记为 `check_api_health_check_endpoint` 的第一个方框。你的视图应类似于图 10-10。如果遇到错误，请点击有错误的任务，然后点击 Logs 来诊断问题。

![](img/d6005007b5f5096c0499d13687af8e91_237_1.png)

图 10-10. 成功的 DAG 运行

要确认你的分析数据库已成功 upsert，请返回终端并使用 SQLite 打开数据库。查询 Player 表，确认表中存在 1,018 条球员记录。这些是从你的 API 检索到的记录：

```
.../dags (main) $ sqlite3 analytics_database.db
SQLite version 3.45.3 2024-04-15 13:34:05
Enter ".help" for usage hints.
sqlite> select count(*) from player;
1018
```

恭喜！你创建了一个数据管道，使用 API 中的记录更新了你的数据库！

### 扩展你的作品集项目

以下是扩展你在本章中创建的项目的一些方法：

- 更新 `recurring_player_api_insert_update_dag.py`，使用 Airflow 内置的调度变量传递最小最后更改日期。
- `bulk_player_file_load_dag.py` DAG 位于 `chapter10/complete` 目录中。创建代码中提到的 Airflow HTTP 连接，并使此 DAG 正常工作。
- 添加 DAG 以处理所有其他 API 端点。

### 总结

在本章中，你学习了如何创建一个调用 API 的数据管道，以维护分析产品的最新数据。你安装并配置了 Apache Airflow，并创建了一个包含多个任务的 DAG，以从 API 更新你的数据库。

在第 11 章中，你将使用来自 API 的数据创建一个 Streamlit 数据应用。

# 第 11 章
在 Streamlit 数据应用中使用 API

> 今天一个简单的应用，胜过三个月后一个过度设计的应用。
—Thiago Teixeira，Streamlit 联合创始人

如果你想向他人展示你的数据科学技能，没有什么比 *数据应用* 更好的了——一个展示你的数据科学模型、图形、图表和电子表格的 Web 应用程序。向招聘人员或潜在客户发送你创建的数据应用链接，是吸引他们注意力的可靠方法。

在本章中，你将使用 Streamlit 构建一个数据应用，这是一个开源库，可帮助你使用 Python 创建丰富多彩且交互式的 Web 应用。Streamlit 处理 Web 界面的所有复杂性，因此你可以专注于数据后端代码，例如数据文件、pandas DataFrame 和 API。

Streamlit 应用可以在 Streamlit Community Cloud 上以有限的方式免费部署，也可以在付费的 Web 托管平台上部署。

## 通过交互式可视化吸引用户

两种主要的分析产品类型是 *表格报告* 和 *可视化*。表格报告以电子表格格式呈现数据的行和列，提供数据的详细视图。可视化用图表、图形、地图和其他图像替代表格数据，为数据提供上下文和色彩。可视化可以传达在电子表格中难以看到的想法。

Streamlit 以非常交互的方式支持表格数据和可视化。它提供内置的 *小部件*，这些是应用程序控件，如滑块和选择框，允许用户实时过滤和与数据交互。一个有趣的例子，请看图 11-1，它显示了我构建的一个数据应用，用于跟踪我长期运行的梦幻联赛中的冠军头衔。

![](img/d6005007b5f5096c0499d13687af8e91_241_0.png)

图 11-1. 梦幻联赛数据应用

内置组件让数据科学家可以专注于提供准确、有用的数据，而 Streamlit 组件则能打造出外观精美的应用。Streamlit 的产品设计遵循简单的默认设置原则，让用户能够快速上手并开始工作；这正是 Streamlit 推动前进的设计理念。

### 本章使用的软件

本章建立在你之前章节所学工具的基础上，尤其是 pandas。表 11-1 展示了你将使用的新工具。

表 11-1. 本章使用的关键工具或服务

| 软件名称 | 用途 |
|---|---|
| nfl_data_py | NFL 数据库 |
| Streamlit | 基于 Web 的分析软件 |

#### nfl_data_py

进行数据分析时，你通常希望从多个来源添加数据，以使你的分析产品更具信息量或提供更广泛的背景。对于橄榄球数据，nflverse 是一套丰富的开源库和数据文件，包含 NFL 数据。用于与这些数据交互的 Python 库是 nfl_data_py。

你将使用当前可用的最新版本的 nfl_data_py。

#### Streamlit

Streamlit 是一个开源的 Python 库，你可以使用 pip3 下载。通过引入该库，单个 Python 文件就可以使用命令 `streamlit run your_script.py` 生成一个应用。该库易于学习，可参考 Streamlit 入门指南。

### 安装 Streamlit 和 nfl_data_py

要安装本章所需的库，请创建一个名为 `chapter11/requirements.txt` 的文件：

```
.../analytics-project (main) $ cd chapter11
.../chapter11 (main) $ touch requirements.txt
```

更新 `chapter11/requirements.txt`，内容如下：

```
streamlit>=1.38.0
httpx>=0.27.0
nfl_data_py
matplotlib
backoff>=2.2.1
```

执行以下命令，在你的 Codespace 中安装新的库：

```
.../chapter11 (main) $ pip3 install -r requirements.txt
```

你应该会看到一条消息，表明这些库已成功安装。

### 在 Codespaces 中启动你的 API

图 11-2 展示了你将在本章创建的项目的高级架构。

![](img/d6005007b5f5096c0499d13687af8e91_243_0.png)

图 11-2. Streamlit 项目的架构

要访问你的 API 数据，你需要在终端中启动你的 API 的 v0.2 版本。操作说明请参阅第 176 页的“本地运行 SportsWorldCentral (SWC) API”。当 API 运行时，从浏览器地址栏复制你的 API 的 URL，作为本章的基础 URL。

> 当你的 API 或 Streamlit 应用在终端中运行并希望停止时，请按 Ctrl-C。

### 重用第 9 章的 API 客户端文件

在第 9 章中，你创建了一个独立的 Python 客户端文件来调用你的 API，同时添加了日志记录、错误处理和退避重试功能。你将在你的 Streamlit 应用中重用此文件。将你的 API 客户端维护在 Streamlit 应用之外，可以实现代码的可重用性。

将客户端文件从 `chapter9/notebooks` 目录（或者如果你尚未完成第 9 章，则从 `chapter9/complete/notebooks` 目录）复制到 `chapter11/streamlit` 目录：

```
.../chapter11 (main) $ mkdir streamlit
.../chapter11 (main) $ cp ../chapter9/notebooks/swc_simple_client.py streamlit
```

### 创建你的 Streamlit 应用

你的 Streamlit 应用将包含一个入口文件，这是 Streamlit 首先加载的文件。在此应用中，你将使用入口文件来设置初始配置并创建页面导航。你的应用还将包含执行具体工作的独立页面文件。

由于你的 API 在终端窗口中运行，你需要打开第二个终端窗口并执行以下命令：

```
.../chapter11 (main) $ mkdir streamlit
.../chapter11 (main) $ cd streamlit
.../streamlit (main) $ touch streamlit_football_app.py
.../streamlit (main) $ touch page1.py
.../streamlit (main) $ touch page2.py
```

#### 更新入口文件

入口文件包含对 Streamlit 应用至关重要的几个项目。第一个是 `st.session_state`，这是在应用程序页面之间共享信息的机制。下一个是 `st.navigation`，这是你创建具有共享导航栏的多页面应用的方式。

将以下代码添加到 `streamlit_football_app.py`，并将语句 `[insert your API base URL]` 替换为本地运行的 API 的基础 URL：

```python
import streamlit as st
import logging
import pandas as pd

if 'base_url' not in st.session_state:
    st.session_state['base_url'] = "[insert your API base URL]" ❶

logging.basicConfig(❷
    filename='football_app.log',
    level=logging.INFO,
)

st.set_page_config(page_title="Football App",
                   page_icon=":material/sports_football:") ❸

page_1 = st.Page("page1.py", title="Team Rosters", icon=":material/trophy:") ❹

page_2 = st.Page("page2.py", title="Team Stats", icon=":material/star_border:")

pg = st.navigation([page_1, page_2]) ❺
pg.run() ❻
```

- ❶ 将语句 `[insert your API base URL]` 替换为本地运行的 API 的基础 URL。
- ❷ 这设置了应用程序的日志记录配置。所有 INFO 级别或更严重级别的日志消息都将保存在此文件中。
- ❸ 这设置了整个应用程序的配置，包括浏览器标签页中显示的标题和图标。
- ❹ 此命令定义了第一个子页面的设置，以及导航栏中显示的标题和图标。
- ❺ 这创建了导航栏并对子页面进行排序。
- ❻ 此语句执行当前页面。

#### 运行你的 Streamlit 应用

要运行你的应用，请在终端中执行以下命令：

```
.../streamlit (main) $ streamlit run streamlit_football_app.py
```

你将看到如图 11-3 所示的显示。

![](img/d6005007b5f5096c0499d13687af8e91_245_0.png)

图 11-3. 启动你的 Streamlit 应用

点击“在浏览器中打开”。你将看到一个空白的浏览器窗口，右上角有一个垂直省略号。选择省略号并选择“设置”。在设置屏幕上选择“保存时运行”，然后关闭设置窗口以保存。

> 如果提示“源代码已更改”，请选择“始终重新运行”。这确保代码更改会立即应用到正在运行的应用。

你将看到带有导航栏的空白应用，如图 11-4 所示。

![](img/d6005007b5f5096c0499d13687af8e91_245_1.png)

图 11-4. 初始空白数据应用

![](img/d6005007b5f5096c0499d13687af8e91_246_0.png)

你可以打开 VS Code 简单浏览器，并将其与你的代码窗口并排运行。通过点击 Ctrl-Shift-P 打开 VS Code 命令面板。输入 **Simple Browser: Show**，然后输入应用程序的地址（以 *app.github.dev* 结尾的那个）。

#### 创建球队名册页面

当你的应用程序执行时，将显示“球队名册”子页面。它将调用 SportsWorldCentral API，使用 pandas 处理数据，然后显示 pandas DataFrame。

此文件的前半部分执行一些库导入并设置日志记录。然后，它调用 API 检索页面上用于筛选和显示的所有数据。这些数据用于创建 pandas DataFrame，这是在 Python 中处理数据的一种便捷方式。pandas 库支持许多强大的数据操作功能，你将在下一节中看到。

将以下代码添加到 *page1.py*：

```python
import streamlit as st
import swc_simple_client as swc
import pandas as pd
import logging

logger = logging.getLogger(__name__) ①

st.header("SportsWorldCentral Data App") ②
st.subheader("Team Rosters Page")

base_url = st.session_state['base_url'] ③

try: ④
    team_api_response = swc.call_api_endpoint(base_url, swc.LIST_TEAMS_ENDPOINT) ⑤

    if team_api_response.status_code == 200: ⑥

        team_data = team_api_response.json() ⑦

        teams_df = pd.DataFrame.from_dict(team_data) ⑧

        unique_leagues = teams_df['league_id'].unique() ⑨
        unique_leagues = sorted(unique_leagues.astype(str))

        if 'unique_leagues' not in st.session_state: ⑩
            st.session_state['unique_leagues'] = unique_leagues
```

#### 创建球队数据统计页面

当用户在导航栏中选择“球队数据统计”时，将显示球队数据统计页面。该页面不调用 SportsWorldCentral API，而是重用存储在 SessionState 中的 pandas DataFrame 数据。

本文件的第一部分导入库并设置日志记录。接下来，它为侧边栏创建项目，并根据选择框中选定的条目筛选数据集。

将以下代码添加到 `page2.py`：

```python
import streamlit as st
import pandas as pd
import logging
import nfl_data_py as nfl
import matplotlib.pyplot as plt

logger = logging.getLogger(__name__)

st.header("SportsWorldCentral Data App")
st.subheader("Team Touchdown Totals")

try:
    flat_team_df_ordered = st.session_state['flat_team_df_ordered'] ②

    unique_leagues = st.session_state['unique_leagues'] ③
    selected_league = st.sidebar.selectbox('Pick league ID', unique_leagues)

    st.sidebar.divider()
    st.sidebar.subheader(":blue[Data sources]")
    st.sidebar.text("SportsWorldCentral")
    st.sidebar.text("NFLDataPy")

    flat_team_df_ordered['league_id'] = flat_team_df_ordered[
        'league_id'].astype(str) ④
    flat_team_df_ordered = flat_team_df_ordered[
        flat_team_df_ordered['league_id'] == selected_league]
```

① 此库将用于在本页面上格式化柱状图。

② 这会检索在“球队阵容”页面中创建的 API 数据。

③ 这会检索在“球队阵容”页面中创建的 `unique_leagues`，并向侧边栏添加一个选择框。

④ 这些代码会筛选 DataFrame，以匹配导航栏选择框中的 `league_id`。

你不仅限于 SportsWorldCentral API 中可用的数据——你可以将其与外部数据源结合使用。对于球队数据统计页面，你将通过 `GSIS_ID` 值进行连接，从 `nfl_data_py` 库中丰富你的数据。这使你的应用能够构建一个包含达阵数据的柱状图，而这些数据在 API 中是不可用的。

> 在本书的第一部分中，你选择在 API 中包含 `gsis_id`，它来自 NFL 的比赛统计和信息系统。你的内部操作并不需要它，但你认为它将使那些希望将你的数据与外部数据源连接的数据科学用户受益。这个额外的考虑现在将为你的用户带来回报，因为它允许你将 API 数据与来自 `nfl_data_py` 的数据连接起来。

本页面的剩余代码首先将 `nfl_data_py` 中的数据加载到 pandas DataFrame 中，选择四列，然后创建一个新的 `total_tds` 列。接下来，代码使用 merge 命令将 API 数据与 `nfl_data_py` 数据连接，进行聚合，并显示图表。

将以下代码添加到 `page2.py`：

```python
nfl_data_2023_df = nfl.import_seasonal_data([2023], 'REG') ❶

columns_to_select = [
    'player_id', 'passing_tds', 'rushing_tds', 'receiving_tds'] ❷
nfl_data_2023_subset_df = nfl_data_2023_df[columns_to_select].copy()

nfl_data_2023_subset_df['total_tds'] = ( ❸
    nfl_data_2023_subset_df['passing_tds'] +
    nfl_data_2023_subset_df['rushing_tds'] +
    nfl_data_2023_subset_df['receiving_tds']
)

merged_df = pd.merge( ❹
    flat_team_df_ordered,
    nfl_data_2023_subset_df,
    how='left',
    left_on='gsis_id',
    right_on='player_id'
)

grouped_df = merged_df.groupby('team_name')['total_tds'].sum() ❺

fig, ax = plt.subplots() ❻
grouped_df.plot(kind="barh", xlabel='Total TDs',
                ylabel="Team Name", title="Total TDs - 2023", ax=ax)

st.pyplot(fig) ❼

except Exception as e:
    st.write(f"An unexpected error occurred: {str(e)}")
```

❶ 此命令调用 `nfl_data_py` 中的 `import_seasonal_data` 方法，并请求 2023 年常规赛数据。

❷ 接下来的两行代码构建一个包含所需列名的列表，并创建一个包含上一步中确定的列的 DataFrame。

❸ 这些代码向 DataFrame 添加一个新的计算字段，其中包含球队的总达阵数。

❹ 此语句使用 `pandas.merge()` 函数，该函数允许你连接两个 DataFrame。你正在连接 API DataFrame 和 `nfl_data_py` DataFrame。

❺ pandas 的 `groupby` 语句将每个球队的所有球员组合在一起，并对 `total_tds` 列的值求和。

❻ 接下来的两条语句使用 pandas 和 matplotlib 库构建柱状图。

❼ 这使用 Streamlit 的 `pyplot()` 函数来显示在前面步骤中创建的图表。

你将看到球队阵容页面的显示，如图 11-6 所示。

![](img/d6005007b5f5096c0499d13687af8e91_252_0.png)

要查看 Streamlit 应用的最终结构，请执行 `tree` 命令，如下所示：

```
.../streamlit (main) $ tree --prune -I 'build|*.egg-info|__pycache__'
.
├── football_app.log
├── page1.py
├── page2.py
├── streamlit_football_app.py
└── swc_simple_client.py

1 directory, 5 files
```

恭喜，你已经使用 Streamlit 创建了一个数据应用，该应用调用 SportsWorldCentral API 并将其与来自 `nfl_data_py` 库的 NFL 数据相结合。

### 部署你的 Streamlit 应用

如果你想展示你的数据科学应用，就需要将它们部署到网络上。Streamlit Community Cloud 是一个免费的托管选项，允许你从 GitHub 仓库部署应用。一个缺点是应用不会持续运行——它会周期性地进入休眠状态，用户需要将其唤醒。要部署到 Streamlit Community Cloud，请遵循 [Streamlit 文档中的说明](https://docs.streamlit.io/streamlit-community-cloud/deploy-your-app)。

除了这两个托管平台，Streamlit 还链接了其他你可以遵循的[部署教程](https://docs.streamlit.io/streamlit-community-cloud/deploy-your-app)。这些教程大多需要付费托管。

### 完成你的第二部分作品集项目

你已经到达第二部分的终点，恭喜！就像你处理[第一部分](https://github.com/)一样，你将进行一些整理工作，使作品集项目整洁并准备好分享。你会将代码从章节文件夹移至功能文件夹。

在进行这些更改之前，你会将文件副本保存到一个单独的 GitHub 分支，命名为 *learning-branch*，这样如果你想继续处理代码，文件仍然可用。

从命令行创建新分支，如下所示：

```
.../analytics-project/ (main) $ git checkout -b learning-branch ①
Switched to a new branch 'learning-branch'
.../analytics-project/ (main) $ git push -u origin learning-branch ②
* [new branch]      learning-branch -> learning-branch
branch 'learning-branch' set up to track 'origin/learning-branch'.
```

1.  基于 *main* 分支在本地创建一个名为 *learning-branch* 的新分支。
2.  将这个新分支推送到你在 GitHub.com 上的远程仓库。

接下来，你将对目录结构进行一些更改。输入以下命令：

```
.../analytics-project/ (learning-branch) $ git checkout main ①
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
.../analytics-project/ (main) $ rm -rf chapter9/complete
.../analytics-project/ (main) $ rm -rf chapter10/complete
.../analytics-project/ (main) $ rm -rf chapter11/complete
.../analytics-project/ (main) $ mv chapter9/notebooks .
.../analytics-project/ (main) $ mkdir airflow ②
.../analytics-project/ (main) $ mv chapter10/* airflow ③
.../analytics-project/ (main) $ mv chapter11/streamlit . ④
.../analytics-project/ (main) $ rm -rf chapter9 ⑤
.../analytics-project/ (main) $ rm -rf chapter10
.../analytics-project/ (main) $ rm -rf chapter11
```

1.  将你的 Codespace 切换回仓库的 *main* 分支。
2.  为第 10 章的文件创建一个新目录。
3.  将第 10 章的 *airflow* 文件移动到新文件夹。
4.  将第 11 章的 *streamlit* 文件夹移动到根目录。
5.  删除所有子目录及其文件。

要查看已完成项目的目录结构，请运行以下命令：

```
.../portfolio-project (main) $ tree -d  --prune -I 'build|*.egg-info|__pycache__'
.
├── airflow
├── api
├── notebooks
└── streamlit

4 directories
```

至少用以下内容更新 *README.md* 文件，然后添加你关于在项目中学到了什么以及如何定制它的想法：

```
# Analytics Portfolio Project
This repository contains programs using industry-standard Python frameworks,
based on projects from the book _Hands-on APIs for AI and Data Science_
written by Ryan Day.
```

现在将这些更改提交到 GitHub，你的第二部分作品集项目就准备好与世界分享了。恭喜你完成了第二部分的顶点项目！

### 扩展你的作品集项目

这里有一些扩展你的 Streamlit 项目的想法：

- 在你的 API 调用中实现 [Streamlit 缓存](https://docs.streamlit.io/develop/concepts/architecture/caching)以提高应用程序的性能。
- 使用内置的 [Streamlit 图表元素](https://docs.streamlit.io/develop/api-reference/charts)创建额外的可视化。

### 附加资源

如果你想了解更多关于 Streamlit 组件的知识，[Streamlit 文档](https://docs.streamlit.io/)写得很好且易于使用。

Tyler Richards 的 *Streamlit for Data Science, 2nd Edition* (Packt Publishing, 2023) 是一本关于在数据科学应用中使用 Streamlit 的详尽参考书。

要快速参考 Streamlit 命令，请查看官方的 [Streamlit 速查表](https://streamlit.io/cheat-sheet)。

### 总结

在本章中，你使用 Streamlit 构建了一个交互式数据应用。你从 SportsWorldCentral API 获取数据并在应用中显示该数据。然后，你将其与来自 Python 库的 NFL 数据结合，并用这些数据创建了一个图表。

在[第 12 章](https://example.com/chapter12)中，你将开始学习如何将 API 与人工智能结合使用。

# 第三部分

## 将 API 与人工智能结合使用

在第三部分中，你将学习 API 如何在人工智能中使用，包括机器学习、LangChain 框架和 ChatGPT：

- 第 12 章探讨 AI 和 API 的关系，并介绍你的第三个作品集项目。
- 在第 13 章中，你将创建一个机器学习模型并将其部署为 API。
- 第 14 章演示如何使用 LangChain 和 LangGraph 框架调用 API。
- 在第 15 章中，你将使用 OpenAI 的 ChatGPT 创建一个自定义 GPT 和自定义操作，以与你的 API 数据进行交互。

# 第 12 章

## 将 API 与人工智能结合使用

> 更多的 AI 意味着更多的 API。
> ——Frank Kilcommins, SmartBear

在技术圈，AI 和 API 有时被视为独立的专业领域。但它们密切相关，并且联系日益紧密。在本章中，你将了解 AI 和 API 重叠的方式、你应该培养的一些技能，以及如何构建与 AI 兼容的 API。然后，你将设置你的第三部分作品集项目，你将在剩余的章节中使用它。

### AI 和 API 的重叠

首先，API 是训练 AI 模型的重要数据源——与数据库和文件一样。一旦模型训练完成，REST API 是使其可供用户使用的常用方法。你将在第 13 章中训练一个机器学习模型，并使用 REST API 部署它。

同样，基于云的 AI 工具是使用 API 部署的高级机器学习模型。生成式 AI、自然语言处理等 AI 工具通常是云托管的，并作为 API 提供。你将在第 14 章中通过 REST API 调用 Anthropic 大语言模型 (LLM)。

AI 和 API 之间一个新兴的重叠领域是直接从生成式 AI 应用程序调用 API，这些应用程序使用 LLM 构建，并通过自然语言与用户交互。这类应用程序的一种类型称为检索增强生成 (RAG)。在 RAG 应用程序中，程序调用 API 和其他数据源，然后将检索到的信息与用户提示一起提供给 LLM。这有助于克服知识差距，即 LLM 仅拥有其训练时的信息。

另一种类型的生成式 AI 应用程序使用 LLM 来确定使用哪些 API 端点，我们在本书中称之为 *agentic* 应用程序。LLM 通过解释 OAS 文件、Python 代码或 API 文档中的定义来做出此决定。你将在第 14 章中使用 LangChain 和在第 15 章中使用 ChatGPT 创建调用 API 的 agentic AI 应用程序。

#### API 视角：Bill Doerrfield 谈 AI 和 API 的重叠

Bill Doerrfield 是 Nordic APIs 的主编，这是一个由 API 从业者和爱好者组成的国际社区。Bill 报道 API 经济已有十多年，因此对 AI 如何影响 API 有很好的见解。

*近年来 AI 对 API 领域有何影响？*

我认为 AI 和 API 的兴起是内在联系的。这不仅仅是 ChatGPT 和 LLM 时代的新事物。多年来，我们已经看到 API 为图像识别、对象分类、自然语言处理、语音转文本、文本转语音、聊天机器人框架等相关的软件即服务产品提供支持。但最近，随着 API 成为新 AI 服务的通用语言，我们对 API 的兴趣也在增加。

*你对 API 和 AI 交叉点的未来趋势有何看法？*

AI 代理正逐渐变得更加了解 API，我认为 API 最终将在许多复杂的面向用户的工作流程背后连接各个点。接下来的障碍将是赋予 AI 代理不仅能够集成数据和进行 POST 调用，还能访问通常需要付费的专有数据和功能，并代表用户执行交易的能力。

*基于 AI 日益增长的重要性，API 开发者和设计师应该培养哪些技能？*

API 开发者和设计师应该假设任何公开可访问的内容都会被 AI 利用。基于 RAG 的 AI 代理也可能完全绕过对 API 的需求，本质上类似于使用屏幕抓取的机器人流程自动化。因此，我们需要使 API 更易于访问和定义，以便 LLM 研究和学习，以及代理实际集成。否则，开发者将利用这些其他手段。

开发者应随时了解 API 领域的最新趋势，例如 OpenAPI 规范及其 Arazzo 规范。他们应考虑在可能的情况下使用 AI 来增强 API 消费者的体验。API 设计师也应考虑确保他们的服务在开发者已经工作的地方可访问，例如在其 IDE 或 AI 助手中。

### 设计用于生成式AI和LLM的API

那么，按照Doerrfield的建议，你应该如何设计API，以便生成式AI应用程序能够使用它呢？这个领域变化迅速，但以下是一些适用于LangChain（第14章）和ChatGPT（第15章）的初步建议。

首先，你需要考虑在没有额外保障措施的情况下，API或端点是否适合与代理式生成式AI应用程序一起使用。LLM的提供者会发出警告，例如LLM不应“在高风险情况下单独使用”（Anthropic Claude 3），并且它们“有时可能提供不准确的信息”（Google NotebookLM）。ChatGPT的文档则简单地告诫用户“检查重要信息”。

研究人员和机器学习工程师正在探索额外的方法，以解决使用LLM进行API调用和执行其他业务任务的风险。一些潜在的保障措施包括：在执行前要求人工批准LLM推荐的任务、组合多个AI代理在执行前审查任务、审查和过滤模型的输入输出，以及审查系统运行日志。此外，当LLM使用API时，需要遵循API管理和安全的基础实践——就像传统软件使用API时一样。一个关键的安全实践是限制提供给包含LLM的系统的权限。

对于适合使用的API，以下是一些基于我自身经验和Blobr的“你的API准备好迎接AI了吗？我们的指南和最佳实践”的设计建议：

- **限制数据结果的大小。**
  这对于成本和准确性都很重要。从成本角度来看，模型提供者按处理的*令牌*（文本块）收费。这些令牌的大小各不相同，但底线是一样的：模型处理的数据越多，成本就越高。除了成本，使用ChatGPT的开发者发现，它在处理API返回的非常大的数据集时难以进行计算。如果你使用模型进行计算，限制数据结果的大小可以提高其准确性。

  有几种方法可以实现这一点。与其返回与实体相关的所有字段，不如只返回关键字段。如果API在集合中返回子记录（例如，*product.orders*），则将这些记录排除在结果之外，并使其在单独的端点中可用。添加参数、过滤器和分页来缩小API调用中的特定记录范围。

- **在整个API中保持数据结构的一致性。**
  API的可预测性越高，AI就能越准确地使用它。通过在API内部重用模式并在OAS文件中定义它们，你将帮助LLM了解结果中应该包含什么。你在第一部分创建的API中使用了Pydantic，它强制执行标准模式并将其发布在你的OAS文件中。

- **提供软件开发工具包（SDK）。**
  提供SDK是一种提供适合AI应用程序的端点子集和定制API调用的方式。SDK还可以包括API调用和参数的详细说明，以帮助LLM理解其用法。在第14章中，你将使用swcpy SDK与LangChain和LangGraph一起工作。

- **自定义你的OpenAPI规范（OAS）。**
  一些使用生成式AI的方法支持读取OAS文件以推断要调用的API端点。你可以创建一个自定义的OAS文件，其中包含适合AI的端点以及每个端点和参数的详细描述，以帮助LLM推断其含义。OAS文件中的端点应具有唯一且清晰的操作ID。

- **为汇总统计提供单独的端点。**
  如果用户向AI询问有关汇总信息和计数的问题，LLM的行为可能会不稳定。它可能会尝试扫描API中的每条记录，或者可能只查看记录标识符并推断这是计数，或者可能尝试完全不同的方法。提供专用端点可以减少一些猜测。

- **提供不依赖记录标识符的搜索端点。**
  LLM更擅长使用语言而不是数字。它们喜欢根据用户可能询问的信息进行搜索。

> **Arazzo定义多步骤流程**
> 由于AI代理是非确定性的，确保它们正确使用API可能很困难，尤其是在完成业务流程需要多个API调用的情况下。目前鼓励AI应用程序一起使用多个API调用的一种方法是在OAS文件或工具函数中每个API端点的描述中添加信息。这些描述可以向AI模型解释一个端点如何与另一个端点相关。但模型如何正确使用它们仍然取决于模型本身。
>
> Doerrfield提到的一个可能有助于解决这一挑战的新兴趋势是Arazzo规范。Arazzo定义了“调用序列及其依赖关系”，以便多个API端点可以一起使用以完成业务结果。如果在Arazzo中定义了一组相关的调用，它可能是一个确定性的构建块，可供AI应用程序使用，从而增加API使用的可靠性。Arazzo与OpenAPI兼容，因此它非常适合当前使用OAS的应用程序和工具。
>
> 请关注Arazzo，看看AI框架未来如何为其添加正式支持。并且现在就尝试使用LLM看看它们如何使用它可能是值得的。

### 定义人工智能

> 人工智能是使计算机和机器能够模拟人类学习、理解、解决问题、决策、创造力和自主性的技术。
>
> ——“什么是人工智能（AI）？”，Cole Stryker和Eda Kavlakoglu，IBM公司，2024

除了这个正式的AI定义外，当今的一个非正式定义是，AI是一个可以进行类似人类的对话并完成类似人类任务的计算机程序。AI包括*专家系统*，它们已经存在了几十年。这些是复杂的基于规则的系统，可以执行类似人类的任务。现代AI侧重于*机器学习*，研究人员指导模型的训练，但不显式地编程它们。使用LLM的生成式AI是机器学习的一个主要应用。

图12-1展示了这些术语之间的关系。

### 生成式AI和大型语言模型（LLM）

尽管机器学习在许多不同的应用中被使用，但近年来公众的大部分注意力都集中在生成式AI上。这些应用程序根据文本提示生成文本、音乐和视频的能力，导致了在OpenAI的ChatGPT、Microsoft的Copilot、Google的Gemini以及许多其他软件应用程序的附加功能等应用程序中的快速采用。

尽管这些应用程序具有令人印象深刻的能力，但生成式AI也存在许多相关的风险和局限性。一些流行模型的提供者会发出关于偏见、幻觉、错误和有害内容的警告。使用它们的开发者应该认真对待这些主要风险。第14章和第15章详细介绍了这些章节中演示的模型的风险和局限性。

### 创建代理式AI应用程序

正如Doerrfield所提到的，AI代理处于AI研究和开发的前沿。*代理*是使用LLM控制应用程序流程的软件。LLM控制系统的自主性越高，系统就越*具有代理性*。

使用LLM创建AI代理是一个新领域，已经发布了各种不同的工具来创建代理或编排多个代理执行任务。表12-1列出了几个用于开发代理和基于LLM的应用程序的开源框架。

*表12-1. AI代理框架*

| 软件 | 支持的编程语言 |
| :--- | :--- |
| Autogen | Python, dotnet |
| CrewAI | Python |
| LangChain/LangGraph | Python |
| LlamaIndex | Python, Typescript |
| PydanticAI | Python |
| Vercel AI SDK | Typescript |

你将在第14章中使用LangChain和LangGraph来调用API。

### AI 视角：Samuel Colvin 谈智能体 AI

Samuel Colvin 是 Pydantic 的创始人，这是一款开源 Python 库，你在本书中一直使用它进行数据验证和序列化。Pydantic 被许多模型提供商的 SDK 和基于 Python 的 AI 智能体框架所采用。我与 Colvin 聊了聊智能体以及 Pydantic 自己的智能体框架 PydanticAI。

*在未来几年的 AI 发展中，AI 智能体和智能体框架的重要性是什么？*

我确信，假以时日，人们将不会直接使用 AI 提供商的 SDK。将会出现一些库，它们在更高层面上对人们想要做的事情做出明确的决策。如果你以 Web 框架作为类比，从技术上讲，它们是对你可以做什么（来创建 Web 应用程序）的约束，但这些约束是每个人都乐于接受的，因为你可以编写更高级的代码。我希望 PydanticAI 能成为其中的重要组成部分。

*你认为 PydanticAI 在创建 AI 应用程序方面将扮演什么角色？*

我希望 PydanticAI 能够成为将生成式 AI 投入生产环境的默认方式，因为我们拥有更丰富的 Python 经验，同时也更致力于提升高级开发者体验，以及在尝试将这些东西投入生产时所需的各类检查。例如，对于 PydanticAI，我们投入了巨大精力确保其类型安全，包括依赖系统。

*随着我们进入 AI 时代，你认为开发者现在应该学习哪些技能、工具或框架？*

我认为，关于大语言模型如何工作、其行为特性的细微差别，有一些直觉是值得掌握的。还有扎实的 Python 基础编程技巧：有一种诱惑是认为我可以跳过学习良好编程技巧的基础，因为我在做生成式 AI。但事实恰恰相反，其中一些东西甚至更加重要。你正在与一个非确定性系统交互这一事实，意味着你需要更加确保你对那些应该是确定性的部分所编写的单元测试是坚如磐石的。

Colvin 推荐开发者熟悉的另外两个标准是：用于 AI 应用程序可观测性和日志记录的 [OpenTelemetry](https://opentelemetry.io/)，以及用于为大语言模型提供上下文的 [模型上下文协议 (MCP)](https://modelcontextprotocol.io/)。

### 介绍你的第三部分项目作品集

你将创建一个项目作品集，以展示你处理 API 和 AI 的能力。以下是接下来工作的概述：

- 第 13 章：部署机器学习 API
- 第 14 章：使用 LangChain 调用 API
- 第 15 章：使用 ChatGPT 调用你的 API

这些任务中的每一项都将使你能够以独特的方式展示你的 API 和 AI 技能。

#### 开始使用你的 GitHub Codespace

你将继续使用 GitHub Codespaces 来开发第三部分的所有代码。如果你还没有创建 GitHub 账户，请现在创建一个。

##### 克隆第三部分代码仓库

所有第三部分的代码示例都包含在[本书的 GitHub 仓库](https://github.com/handsonapibook/api-book-part-three)中。

要克隆仓库，请登录 GitHub 并转到 [GitHub 导入仓库页面](https://github.com/new/import)。在此页面的字段中输入以下信息：

- 源仓库的 URL：`https://github.com/handsonapibook/api-book-part-three`
- 源代码仓库的用户名：留空。
- 源代码仓库的访问令牌或密码：留空。
- 仓库名称：`ai-project`
- 公开：选择此项以便你可以分享你正在做的工作成果。

点击“开始导入”。导入过程将开始，并显示消息“正在准备你的新仓库”。几分钟后，你将收到一封电子邮件，通知你导入已完成。点击链接进入你新克隆的仓库。

### 启动你的 GitHub Codespace

在你的新仓库中，点击“Code”按钮并选择“Codespaces”选项卡。点击“在 main 上创建 codespace”。你应该会看到一个状态为“正在设置你的 codespace”的页面。随着设置的继续，你的 Codespace 窗口将会打开。设置完成后，你的显示界面将类似于图 12-2。

![](img/d6005007b5f5096c0499d13687af8e91_266_0.png)

图 12-2. 用于第三部分的 GitHub Codespace

你的 Codespace 现在已创建并包含克隆的仓库。这是你将用于本书第三部分的环境。打开 [GitHub Codespaces 页面](https://github.com/codespaces) 并向下滚动页面找到这个新的 Codespace，点击名称右侧的省略号，然后选择“重命名”。输入名称 **Part 3 Portfolio project codespace** 并点击“保存”。你应该会看到消息“你的 codespace *Part 3 Portfolio project codespace* 已更新。”再次点击省略号，然后点击“自动删除 codespace”旁边的开关以关闭自动删除。

> 为了节省页面空间，我已裁剪了 Codespace 终端提示符中的目录列表。你可以在 VS Code 中编辑 `/home/codespace/.bashrc` 文件来在你的 Codespace 中执行此操作。找到 `export PROMPT_DIRTRIM` 语句并将其设置为 `export PROMPT_DIRTRIM=1`。要首次加载这些值，请执行此终端命令：`source ~/.bashrc`。

### 附加资源

要查看 API 的 AI 兼容性 100 分评分卡，请阅读 Blobr 的“你的 API 准备好迎接 AI 了吗？我们的指南和最佳实践”。

要查看一个绕过 GPT 限制的示例，请阅读 Kade Halabuza 的“语法星期日：为 GPT 定制 API 包装器”。

要了解更多关于 AI 和 API 可能的未来，请阅读 Peter Schroeder 的“AI + API — 12 位专家认为未来会怎样”。

### 总结

本章介绍了 AI 的基础知识，并解释了它与 API 的关系。

在第 13 章中，你将创建一个机器学习模型并使用 FastAPI 部署它。

# 第 13 章

## 部署机器学习 API

> 未来总是在变动中。
—尤达，《帝国反击战》

梦幻橄榄球经理们大部分时间都在试图预测未来，并根据这些预测制定策略。在赛季开始前，经理们想知道 NFL 球员在即将到来的赛季中的表现，以便组建最佳球队。在梦幻选秀期间，经理们想知道一个球员会被其他经理在什么位置选中，以便他们能智胜竞争对手。每周，经理们都想知道他们的哪些球员将获得最高分，以便相应地设置阵容。

许多梦幻网站和平台为这些经理提供预测。平台可用的工具之一是*机器学习* (ML) 模型，你在第 12 章中已经了解过。平台训练各种模型，并使用它们向经理提供预测或*推断*。如果一个模型一次处理一整组预测，则称为*批量推断*。一些梦幻问题适合批量推断，例如一次性进行一周的球员预测。批量推断可以由预定的脚本或作业完成。但如果预测每分钟都在变化——比如比赛的实时比分预测——那么就需要实时推断。*实时推断*是调用模型立即获取单个预测。这就是将模型部署为 API 最有价值的地方。

在本章中，你将创建一个 ML 模型并使用 API 部署它以进行实时推断。在学习本章的过程中，你会遇到以下几个术语：

*分类*
一种预测值将落入哪个类别的模型类型。例如，分类模型可能会预测一个球员是否会被选中。执行分类的模型称为*分类器*。

*决策树*
一种 ML 算法，它创建递归树结构以执行分类或回归。

*评估模型*
将模型的预测与测试数据进行比较，以查看它对过去事件的预测效果如何。

*梯度提升*
一种 ML 技术，它组合多个模型以创建比单个模型更有效的模型。

*回归*
一种预测连续数值的模型类型。例如，回归模型可能会预测一个球员将得到多少分。执行回归的模型称为*回归器*。

*训练模型*
使用历史数据的训练部分来创建一个能够基于新数据进行推断的模型。

### 训练机器学习模型

*监督学习*是一种通过处理已知预期值的现有数据来创建模型的方法。例如，一个金融欺诈检测模型可以通过处理大量已被*标记*或分类为欺诈或非欺诈的银行交易来训练。通过这个过程，模型能够识别出潜在的欺诈记录。通过这种类型的监督学习，可以创建 ML 模型，对包括表格数据、图像、音频文件等在内的各种数据格式进行预测。

图 13-1 展示了这种类型的训练。

#### 13.1 机器学习训练模型

该图展示了一组历史数据行。在这种情况下，机器学习模型的目标是预测输出列的未来值。训练过程将涉及使用软件从历史数据中读取输入列，并寻找它们与输出列之间关系的模式。

当模型训练完成后，它就可以用于读取新数据行的输入列，并预测输出列的值。这就是*推理*过程，如图13-2所示。

你将在本章创建的模型是一个监督式机器学习模型。

### 本章使用的新软件

表13-1列出了你将在本章开始使用的一些新软件组件。

**表13-1. 本章使用的软件**

| 软件名称 | 用途 |
|---|---|
| ONNX Runtime | 一个跨平台工具，用于使用来自各种不同框架的模型。 |
| scikit-learn | 一个用于训练模型的机器学习框架。你将使用此库中的GradientBoostingRegressor。 |
| sklearn-onnx | 一个将scikit-learn模型转换为ONNX格式的库。 |

#### ONNX Runtime

开放神经网络交换格式（ONNX）是机器学习模型的一个开放标准。由于用于构建机器学习模型的编程语言和库种类繁多，部署和运行多个不同的模型可能会很复杂。ONNX是一种标准格式，来自不同编程语言和不同框架的模型都可以转换为此格式并以标准方式运行。

这提供了更大的互操作性，因为当来自不同编程语言和框架的模型转换为ONNX格式后，它们可以更容易地使用标准的ONNX Runtime进行部署。ONNX Runtime还包括可以提高模型推理性能的加速功能。

在scikit-learn中开发好模型后，你将把它转换为ONNX格式，然后在你的API中使用ONNX Runtime进行预测（推理）。

#### scikit-learn

scikit-learn库是一个Python框架，允许你创建用于分类、回归、聚类和各种其他任务的模型。这是Python中最受欢迎的机器学习库之一，与PyTorch、TensorFlow和XGBoost齐名。

#### sklearn-onnx

由于你使用scikit-learn来创建模型，你将使用sklearn-onnx库将你的模型转换为ONNX格式。这将是模型训练过程的最后一步。

### 在你的代码空间中安装新库

打开你在第12章创建的第三部分GitHub代码空间。要安装本章所需的库，请创建一个名为chapter13/requirements.txt的文件：

```
.../ai-project (main) $ cd chapter13
.../chapter13 (main) $ touch requirements.txt
```

使用以下内容更新chapter13/requirements.txt：

```
#模型训练
scikit-learn ①
numpy ②
pandas ③
skl2onnx ④
pydantic>=2.4.0
fastapi[standard]>=0.115.0
uvicorn>=0.23.0 ⑤
onnxruntime ⑥
```

- ① scikit-learn库将用于创建机器学习模型。
- ② numpy库将用于格式化数字。
- ③ pandas库将用于处理输入数据文件。
- ④ skl2onnx库将用于将scikit-learn模型保存为ONNX格式。
- ⑤ Uvicorn是用于托管FastAPI的Web服务器。
- ⑥ onnxruntime库用于使用保存的ONNX模型文件执行推理。

执行以下命令在你的代码空间中安装新库：

```
.../chapter13 (main) $ pip3 install -r requirements.txt
```

你应该会看到一条消息，表明这些库已成功安装。

### 使用CRISP-DM流程

机器学习项目有许多步骤，需要具备大量专业技能的人员。组织机器学习建模项目的一个有用方法是跨行业标准数据挖掘流程（CRISP-DM）（Shearer, 2000）。该模型在数据科学界被广泛使用。

以下是CRISP-DM各阶段的定义：

*业务理解*
在此阶段，团队确定业务目标并评估可用的工具和技术。

*数据理解*
收集可用于解决问题的数据，探索数据并验证数据质量。

*数据准备*
在此阶段，数据科学家选择要使用的特定数据元素，对其进行格式化，并与任何所需的其他来源合并。

*建模*
选择建模技术并构建一个能回答你业务问题的模型。

*评估*
审查模型解决问题的能力及其生产就绪性。

*部署*
将模型部署到可供客户使用的环境中。监控和维护模型。

你将在本章中遵循此流程。主要关注点是部署阶段，因此我将只简要介绍其他一些阶段。

#### 业务理解

该流程的第一阶段是建立对你试图解决的问题的业务理解。你正在创建一个模型，为在联赛中与其他所有者一起管理自己球队的梦幻橄榄球经理服务。他们在赛季每周需要回答的问题是：“在弃权市场上获得这个球员需要花费多少？”

梦幻经理可以通过*弃权请求*将新球员添加到他们的阵容中。在许多联赛中，会进行盲标拍卖来决定谁获得最佳可用球员。经理们决定他们想要竞标的球员，并输入他们愿意花费的金额，该金额对其他经理是隐藏的。当每周二或周三处理竞标时，出价最高者以全价获得该球员。出价较低者则错过（但也不会损失他们的钱）。

每位经理在赛季中有一定金额可以使用，例如100美元。（这些不是现实世界的美元，而是梦幻美元。）这有时被称为*自由球员收购预算*（FAAB）。经理希望出价足够高以赢得竞标，但又不超支。最理想的情况是以较低的金额赢得竞标——捡个便宜。

为了帮助经理出价足够高以赢得他们想要的球员而不超支，你将给经理提供一系列预测：低端成本（第10百分位数）、中位数成本（第50百分位数）和高端成本（第90百分位数）。

#### 数据理解

在此阶段，你将收集和探索项目可用的数据。在项目仓库中，你会找到文件*player_training_data_full.csv*。它包含历史梦幻橄榄球交易数据，包含以下列：

- *梦幻常规赛剩余周数*：常规赛还剩多少周。例如，在一个14周赛季的第2周，这将是12。
- *联赛预算剩余百分比*：联赛中可用总金额的百分比。例如，如果联赛原始1200美元中剩余900美元，这将是75。
- *球员赛季数*：该球员在联赛中的赛季数。新秀的值为1。
- *位置*：被获取球员的梦幻橄榄球位置。
- *弃权价值层级*：衡量单个球员价值的定性指标。每周，一些球员是“顶级”拾取目标，他们会得到1。表现平平的球员会得到5。这是一个分类特征，因为将球员分层是定性判断。（你可以从梦幻网站获取这些信息或自己分配。）

要开始审查数据并选择你想在模型中使用的字段，请在终端窗口中运行以下命令创建一个Jupyter Notebook：

```
.../ai-project (main) $ cd chapter13
.../chapter13 (main) $ touch player_acquisition_model.ipynb
```

打开*player_acquisition_model.ipynb*文件。就像你在第9章所做的那样，选择Python内核并启用Python和Jupyter扩展，然后选择推荐的Python环境。

#### 玩家获取模型
*本笔记本用于使用 scikit-learn 训练机器学习模型，并将其保存为 ONNX 格式。*

现在，你将导入所需的 Python 库。创建并运行以下 Markdown 单元格：

##### 库导入

添加并运行一个新的 Python 单元格，包含以下代码：

```python
import logging
import numpy as np
import pandas as pd
from sklearn.model_selection import train_test_split ❶
from sklearn.ensemble import GradientBoostingRegressor ❷

from skl2onnx import to_onnx
import onnxruntime as rt
```

+   ❶ 此函数用于将数据文件分割为训练集和测试集。
    ❷ 你的模型将使用 GradientBoostingRegressor 算法。

添加另一个 Markdown 单元格，包含以下文本：

##### 配置日志记录

添加并运行一个 Python 代码单元格，包含以下内容：

```python
for handler in logging.root.handlers[:]: ❶
    logging.root.removeHandler(handler)

logging.basicConfig(
    filename='player_acquisition_notebook.log',
    level=logging.INFO, ❷
)
```

+   ❶ 此语句移除 CodeSpaces 配置的任何现有日志处理程序。
    ❷ 这将日志级别设置为记录在日志中。

要开始加载你的训练数据，请添加另一个 Markdown 单元格，包含以下文本：

##### 加载数据

添加并运行一个 Python 代码单元格，包含以下内容：

```python
dataset=pd.read_csv("player_training_data_full.csv")
```

#### 数据准备

接下来，你将选择要包含在模型中的数据。与其简单地尝试所有可能的变量，你应该考虑每个变量对模型做出贡献的原因或理论。以下是你要包含的三列，以及每列背后的理论：

*联盟预算剩余百分比*
你的直觉是，剩余预算越高，出价就越高。这将使其成为一个*线性*特征，其中输出变量随着该值的变化以一致的速率上升或下降。

*梦幻常规赛剩余周数*
这里的理论是，球员在赛季的不同时间点成本不同。这可能不是一个严格的线性值。历史表明，一些最高的出价出现在赛季开始时，当首发阵容公布时，但其他高峰出价来自赛季中受伤的球员，以及经理们在赛季末“不用就作废”的时候。

*豁免权价值层级*
从高层次来看，这很直接：价值更高的球员成本会更高。但高多少？每个层级又如何受影响？这些是更细微的问题，你希望模型能够在训练数据中检测到。

#### 建模

现在你将开始建模阶段，首先选择用于模型的算法和机器学习框架。这个决定是技术限制和建模因素的结合。

你的技术限制是你想使用 Python 框架，并且想将模型转换为 ONNX 格式进行推理。你还想对第 10、50 和 90 百分位数进行预测，因此你需要使用满足这些技术标准的算法。

需要考虑的两个建模因素是输出类型和你选择的特征。你的输出将是数值美元值，因此你将使用回归模型（回归器）。如果你的输入特征都是线性的（随着输入上升或下降，你的预测也上升或下降），你可以使用线性回归器。但你选择的特征是剩余预算（线性特征）、价值层级（分类特征）和剩余周数（一个稍微复杂的特征）。由于这些特征的复杂性，某种类型的决策树回归器更为合适。

基于这些技术和建模因素，你将使用 scikit-learn 中的 GradientBoostingRegressor 算法。梯度提升算法是一种将多个决策树组合成集成模型的方法，该模型比单独使用各个决策树具有更强的预测能力。它还支持你想要使用的按百分位数进行的多重预测。该算法也受到你将用于保存模型的 ONNX 格式的支持。

要开始建模过程，你将首先将数据分割为多个变量，用于训练（80% 的行）和测试（20% 的行）。变量命名有惯例，你将遵循这些惯例，以便其他数据科学家能够理解你的代码。表 13-2 解释了这些变量名称的用途。

表 13-2. 训练模型的约定变量名

| 变量名 | 用途 | 包含的列 | 包含的数据 |
|---|---|---|---|
| X（大写） | 完整数据的输入列 | 输入 | 全部 |
| y（小写） | 完整数据的输出列 | 输出 | 全部 |
| X_train | 训练数据的输入列 | 输入 | 训练数据（80%） |
| y_train | 训练数据的输出列 | 输出 | 训练数据（80%） |
| X_test | 测试数据的输入列 | 输入 | 测试数据（20%） |
| y_test | 测试数据的输出列 | 输出 | 测试数据（20%） |

添加另一个 Markdown 单元格，包含以下文本：

##### 准备并分割数据

添加并运行一个 Python 代码单元格，包含以下内容：

```python
X = dataset[['waiver_value_tier', 'fantasy_regular_season_weeks_remaining',
             'league_budget_pct_remaining']] ❶
y = dataset['winning_bid_dollars'] ❷
X_train, X_test, y_train, y_test = train_test_split(X, ❸
                                                     y,
                                                     test_size = 0.20, ❹
                                                     random_state = 0) ❺
```

+   ❶ 你正在为 X 选择三个输入列。
    ❷ 创建 y 时，你只包含输出列。
    ❸ train_test_split 函数读取 X 和 y 变量，然后输出表 13-2 中解释的变量。
    ❹ 此参数确定 20% 的数据将在测试集中，80% 将在训练集中。
    ❺ 如果你每次调用此方法时使用相同的 `random_state` 值，你将在训练和测试变量中获得相同的行。

现在你已经分割了数据，准备好构建模型。因为你想提供一系列预测，所以你将创建三个独立的模型。当你创建 API 时，你将把这些模型的结果合并到单个 API 调用中。

训练模型的过程称为*拟合*，其中库接受一个通用算法并将其*拟合*或应用于你的训练数据，以创建一个专门的模型。

##### 创建和拟合模型

添加并运行一个 Python 代码单元格，包含以下内容：

```python
model_10th_percentile = GradientBoostingRegressor(loss="quantile", alpha=0.1) ①
model_50th_percentile = GradientBoostingRegressor(loss="quantile", alpha=0.5)
model_90th_percentile = GradientBoostingRegressor(loss="quantile", alpha=0.9)

model_10th_percentile.fit(X_train, y_train) ②
model_50th_percentile.fit(X_train, y_train)
model_90th_percentile.fit(X_train, y_train)
```

① 此命令创建一个 GradientBoostingRegressor 模型，该模型将尝试预测第 10 百分位数的值。在这种情况下，这意味着一个将低于 90% 出价的美元金额。接下来的两个语句类似，只是百分位数不同。

② 此语句使用 `fit()` 方法来准备此模型，以便根据你提供的训练数据进行预测。接下来的两行对其他两个模型执行相同的操作。

此时，你的模型处于 scikit_learn 格式，并且仅在此 Jupyter Notebook 中可用。为了准备这些模型进行部署并使其更具跨平台兼容性，你将把模型保存为 ONNX 格式。在此之前，你需要将 X 变量中的特征组合成转换器所需的二维数组格式。添加另一个 Markdown 单元格，包含以下文本：

##### 将这些模型转换并保存为 ONNX 格式

添加并运行一个 Python 代码单元格，包含以下内容：

```python
X_array = np.column_stack((X['waiver_value_tier'], ①
                        X['fantasy_regular_season_weeks_remaining'],
                        X['league_budget_pct_remaining']))

onx = to_onnx(model_10th_percentile, X_array[:1]) ②
with open("acquisition_model_10.onnx", "wb") as f: ③
```

f.write(onx.SerializeToString())

onx = to_onnx(model_50th_percentile, X_array[:1])
with open("acquisition_model_50.onnx", "wb") as f:
    f.write(onx.SerializeToString())

onx = to_onnx(model_90th_percentile, X_array[:1])
with open("acquisition_model_90.onnx", "wb") as f:
    f.write(onx.SerializeToString())

1.  此语句将X变量中的特征组合成转换器所需的二维数组格式。
2.  此语句将第一个模型转换为ONNX格式。它通过读取X_array的第一行（包含元素名称）来设置模型中输入和输出属性的名称。
3.  此语句在本地文件系统中创建一个文件，并将模型以ONNX格式保存。

#### 评估

规划和训练模型是一个迭代过程，因此此时的模型很可能需要改进。在一个完整的项目中，你会使用正式的准确性、公平性以及其他使模型适合生产的质量指标来迭代评估模型。届时，你可能会决定尝试不同的特征组合，并以不同的方式调整模型。

由于本章的重点是部署模型，你将不会执行这些步骤。有关模型评估的更多信息，请阅读Chip Huyen所著的*Designing Machine Learning Systems*（O'Reilly，2022）。

#### 部署

你已准备好部署模型以进行实时推理，通过一次API调用即可返回结合了所有三个模型的预测结果。

图13-3展示了用于创建此API的组件。如果你将其与本书第一部分创建的API组件进行比较，你会看到许多相似之处。FastAPI仍然用作控制器，Pydantic仍然用于数据传输和数据验证。但是，此API不会像第一部分的API那样从数据库检索数据，而是使用ONNX Runtime从你训练并保存的模型中执行推理。

![图13-3. 模型服务API组件](img/d6005007b5f5096c0499d13687af8e91_280_0.png)

首先，创建一个名为*schemas.py*的Pydantic文件来定义API的输入和输出。FastAPI将使用这些模式来生成OAS文件：

```
.../chapter13 (main) $ touch schemas.py
```

将以下内容添加到此文件中：

```
"""Pydantic schemas"""
from pydantic import BaseModel ❶

class FantasyAcquisitionFeatures(BaseModel): ❷
    waiver_value_tier: int
    fantasy_regular_season_weeks_remaining: int
    league_budget_pct_remaining: int

class PredictionOutput(BaseModel): ❸
    winning_bid_10th_percentile: float
    winning_bid_50th_percentile: float
    winning_bid_90th_percentile: float
```

❶ Pydantic库包含一个`BaseModel`对象，其中包含验证逻辑。

❷ 此类定义了用户将发送以从模型获取预测的输入值。

❸ 此类定义了将从模型返回的输出。它包含三个值——分别来自你在上一节中训练的三个模型。

接下来，创建*main.py*文件，其中将包含API的其余代码：

```
.../chapter13 (main) $ touch main.py
```

在此文件顶部，添加导入和API描述。这些将用于OAS文件，然后显示在FastAPI生成的Swagger UI文档中。添加以下Python代码：

```
"""Fantasy acquisition API"""

from fastapi import FastAPI
import onnxruntime as rt ❶
import numpy as np
from schemas import FantasyAcquisitionFeatures, PredictionOutput
```

```
api_description = """
This API predicts the range of costs to acquire a player in fantasy football

The endpoints are grouped into the following categories:

##### Analytics
Get information about health of the API.

##### Prediction
Get predictions of player acquisition cost.
"""
```

此库用于从文件加载模型并在API中提供推理服务。

这导入了Pydantic模式，它们将用于定义API的输入和输出。

接下来，你将添加使用ONNX Runtime为三个模型中的每一个加载推理会话对象的代码。然后，这些会话用于获取此模型预期的输入和输出的标签。你在scikit-learn中创建模型并将其转换为ONNX格式时，定义了预期的三个输入和一个输出。

将以下代码添加到*main.py*的底部：

```
# Load the ONNX model
sess_10 = rt.InferenceSession("acquisition_model_10.onnx",
                            providers=["CPUExecutionProvider"])
sess_50 = rt.InferenceSession("acquisition_model_50.onnx",
                            providers=["CPUExecutionProvider"])
sess_90 = rt.InferenceSession("acquisition_model_90.onnx",
                            providers=["CPUExecutionProvider"])

# Get the input and output names of the model
input_name_10 = sess_10.get_inputs()[0].name
label_name_10 = sess_10.get_outputs()[0].name
input_name_50 = sess_50.get_inputs()[0].name
label_name_50 = sess_50.get_outputs()[0].name
input_name_90 = sess_90.get_inputs()[0].name
label_name_90 = sess_90.get_outputs()[0].name
```

这从文件加载第一个ONNX模型并创建一个可用于进行推理的会话对象。接下来的两行对其他模型文件执行相同的操作。

2.  此语句从会话对象获取输入特征的名称。这些将在进行推理时使用。
3.  此语句从会话对象获取输出特征的名称。这些将在进行推理时使用。

由于你将此代码放在任何函数定义之外，它将在API启动时运行一次。

如果你在第一部分创建了API，那么FastAPI的下一部分代码对你来说将是熟悉的。第一条语句使用你之前添加的API描述创建FastAPI应用对象。然后，@app.get()方法创建健康检查。这是一个有用的最佳实践，允许用户在进行其他API调用之前检查API的状态。

将以下代码添加到*main.py*的底部：

```
app = FastAPI( ❶
    description=api_description,
    title="Fantasy acquisition API",
    version="0.1",
)

@app.get( ❷
    "/",
    summary="Check to see if the Fantasy acquisition API is running",
    description="""Use this endpoint to check if the API is running. You can also check it first before making other calls to be sure it's running.""",
    response_description="A JSON record with a message in it. If the API is running the message will say successful.",
    operation_id="v0_health_check",
    tags=["analytics"],
)
def root(): ❸
    return {"message": "API health check successful"}
```

❶ 这使用之前定义的api_description创建主FastAPI应用对象。

❷ 这是FastAPI装饰器，它在根地址定义了一个GET端点。

❸ 这是当调用此端点时将执行的函数。它返回一个简单的Python语句以显示API正在运行。

剩余的代码定义了为用户提供预测功能的API端点。它以一个Python装饰器开始，该装饰器提供最终将出现在OAS文件（和文档）中的信息。然后，它有一个predict()方法，该方法使用ONNX Runtime调用每个模型并将它们的输出放入API响应中。

将以下代码添加到*main.py*的底部：

```
# Define the prediction route
@app.post("/predict/",
    response_model=PredictionOutput,
    summary="Predict the cost of acquiring a player",
    description="""Use this endpoint to predict the range of cost to
    acquire a player in fantasy football.""",
    response_description="""A JSON record three predicted amounts.
    Together they give a possible range of acquisition costs for a
    player.""",
    operation_id="v0_predict",
    tags=["prediction"],
)
def predict(features: FantasyAcquisitionFeatures):
    # Convert Pydantic model to NumPy array
    input_data = np.array([[features.waiver_value_tier,
                            features.fantasy_regular_season_weeks_remaining,
                            features.league_budget_pct_remaining]],
                          dtype=np.int64)

    pred_onx_10 = sess_10.run([label_name_10], {input_name_10: input_data})[0]
    pred_onx_50 = sess_50.run([label_name_50], {input_name_50: input_data})[0]
    pred_onx_90 = sess_90.run([label_name_90], {input_name_90: input_data})[0]

    # Return prediction as a Pydantic response model
    return PredictionOutput(winning_bid_10th_percentile=round(
                                float(pred_onx_10[0]),2),
                            winning_bid_50th_percentile=round(
                                float(pred_onx_50[0]),2),
                            winning_bid_90th_percentile=round(
                                float(pred_onx_90[0]), 2))
```

❶ 此装饰器在/predict地址创建一个POST端点。它将用于执行推理。

❷ ResponseModel语句由FastAPI用于定义此端点的返回类型。这将用于生成OAS文件。

❸ 这是将在此端点调用的函数。

❹ 此语句将输入变量重新格式化为NumPy数组，这是ONNX Runtime调用模型所期望的格式。

此语句调用 ONNX Runtime，并使用来自 API 调用的输入，获取第 10 百分位模型的推理结果。接下来的两条语句使用相同的输入来调用另外两个模型。

此语句创建一个包含推理值的 `PredictionOutput` 对象，并在 API 调用中返回它。为了便于展示，它将值四舍五入到两位小数。

所有 API 代码完成后，你就可以运行 API 并测试机器学习模型了。从命令行输入以下命令：

```
.../chapter13 (main) $ fastapi run main.py
```

你将看到应用程序启动，如图 13-4 所示。

![](img/d6005007b5f5096c0499d13687af8e91_284_0.png)

在 Codespaces 中，你还会看到一个如图 13-5 所示的弹出窗口。

![](img/d6005007b5f5096c0499d13687af8e91_284_1.png)

点击“在浏览器中打开”以在 Codespaces 外打开一个浏览器标签页。此浏览器将显示一个以 `app.github.dev` 结尾的基础 URL，其中包含你在 Codespaces 上运行的 API 的响应。你应该在网页浏览器中看到以下健康检查消息：

```
{"message":"API health check successful"}
```

这确认了你的 API 正在运行。要查看你的 API 的交互式 API 文档，请将以下内容复制并粘贴到浏览器中基础 URL 的末尾：`/docs`。例如，完整的 URL 可能是浏览器中的 `https://happy-pine-tree-1234-8000.app.github.dev/docs`。你应该看到如图 13-6 所示的文档。

![](img/d6005007b5f5096c0499d13687af8e91_285_0.png)

图 13-6. 机器学习 API 的文档

要调用机器学习 API，请选择 POST `/predict/` 端点以打开该部分，然后选择“Try it out”，之后你应该看到如图 13-7 所示的界面。

![](img/d6005007b5f5096c0499d13687af8e91_286_0.png)

图 13-7. 尝试 /predict

这与你在第一部分创建的 API 有一个很大的不同：你使用的是 POST 端点而不是 GET。要调用 POST 端点，你需要提供一个 JSON 格式的 HTTP 请求体。用户将在此处提供要发送给 API 的输入值。这些值是根据你在上一节定义的 FantasyAcquisitionFeatures Pydantic 类自动生成的。使用以下值更新请求体：

```
{
    "waiver_value_tier": 1,
    "fantasy_regular_season_weeks_remaining": 12,
    "league_budget_pct_remaining": 88
}
```

点击执行以将这些值发送到 API。向下滚动，你应该会看到一个服务器响应，其 Code 值为 200，表示成功。预测值将在 HTTP 响应体中返回，这与 PredictionOutput Pydantic 类的定义相符。你应该会看到类似图 13-8 的输出，尽管预测值可能有所不同。

![](img/d6005007b5f5096c0499d13687af8e91_287_0.png)

图 13-8. 包含预测结果的 API 响应

要查看项目的最终结构，请执行以下 tree 命令：

```
.../chapter13 (main) $ tree --prune -I 'build|*.egg-info|__pycache__'
.
├── acquisition_model_10.onnx
├── acquisition_model_50.onnx
├── acquisition_model_90.onnx
├── main.py
├── player_acquisition_model.ipynb
├── player_acquisition_notebook.log
├── player_training_data_full.csv
├── requirements.txt
└── schemas.py

0 directories, 9 files
```

恭喜！你已经创建了机器学习模型的初稿，并通过 REST API 提供了服务。

### 记录机器学习模型

由于机器学习模型不是显式编程的，因此其运作的全部细节并不总是被理解，即使是训练它们的人也是如此。由于模型的运作方式，通常无法确定模型为何做出某个特定预测或生成特定内容。

模型提供者通常会提供关于模型的文档，以解释其预期用途，以及已知的问题和局限性。记录机器学习模型和技术的方法正在迅速发展。我遇到过的两种方法是模型卡和系统卡。

> 模型卡由 Google 提出，旨在透明地展示机器学习模型的运作、风险和偏差。Google 关于模型卡的提案提供了更多关于此方法的信息和一些示例。

Meta 提出了系统卡，用于记录可能包含多个模型的更广泛的 AI 系统。Meta 的描述说，系统卡“从整体上审视一个 AI 系统，而不是单个模型”。

### 附加资源

要了解更多关于数据科学项目的内容，请阅读 Nathan George 所著的《Python 实用数据科学》（Packt Publishing，2021）。

要获得更多使用 scikit-learn 和其他机器学习库的经验，请阅读 Aurélien Géron 所著的《使用 Scikit-Learn、Keras 和 Tensorflow 进行机器学习实战》（O'Reilly，2022）。

要了解更多关于部署模型进行预测的内容，请阅读 Chip Huyen 所著的《设计机器学习系统》（O'Reilly，2022）。

### 扩展你的项目组合

既然你有了一个用于提供机器学习模型服务的 API 模板，你可以通过多种方式扩展此项目：

- 对此模型进行评估，以确定其预测的有效性。探索调整参数并更改特征，看看是否能提高其有效性。
- 使用 scikit-learn 创建其他类型的模型，并将其转换为 ONNX 格式。使用 API 部署这些新模型。
- ONNX 格式还支持 scikit-learn 以外的库。探索使用 PyTorch 或 XGBoost 等库创建模型，将其转换为 ONNX 格式，并使用 API 部署这些模型。

### 总结

在本章中，你了解了机器学习的生命周期，并使用 scikit-learn 创建了一个机器学习模型。然后，你将模型转换为 ONNX 格式，使其与更多框架兼容。最后，你使用 FastAPI 部署了模型，并将其用于实时推理。

在第 14 章中，你将使用生成式 AI 通过 LangChain 调用 API。

# 第 14 章
使用 LangChain 调用 API

> 一个系统越“智能体化”，LLM 决定系统行为的程度就越高。
—Harrison Chase，LangChain 创始人

AI 应用程序使用 LLM 作为与用户的自然语言接口，研究人员正在探索使用 LLM 执行多步骤任务的方法。本章探讨了 API 和 LLM 结合使用以创建 AI 应用程序的两种重要方式。首先，你将了解如何使用 API 调用 LLM，然后你将反转角色，使用 LLM 调用 API。你将使用 LangChain 来完成这两项任务。

LangChain 及其相关项目 LangGraph 是用于创建*智能体*应用程序的开源框架——这些应用程序使用 LLM 来控制系统行为。尽管许多开发者通过直接调用 LLM API 并执行自定义编码来与它们交互来构建这些应用程序，但 LangChain 和 LangGraph 标准化了许多所需的任务。你可以将它们视为位于 API 或模型之上的框架。

以下是一些新术语：

*智能体*
Harrison Chase 将智能体定义为“一个使用 LLM 来决定应用程序控制流的系统。”智能体不像传统软件那样是预先编程的——它们使用模型来推理并决定对话的流程。它们可以执行由函数调用模型建议的工具调用。

*函数调用模型*
这是一种特殊类型的模型，它考虑可用的*函数*或*工具*，并建议何时应该使用它们。尽管名称如此，这些模型并不直接调用工具；它们将建议提供给*智能体*，由智能体执行调用。

*模型*
这些是 LangChain 用户调用的 AI 模型。LangChain 可以使用本地下载的模型，也可以通过模型提供者提供的 Web API 调用的模型。

*模型族*
这些是共享名称和架构的多个模型。

*工具包*
这是智能体将用于执行任务的多个工具的集合。

*工具或函数*
这是为智能体提供额外技能的代码。一个简单的 Python 函数可能执行数学运算。你将创建一个调用 SWC API 的工具。

本章介绍的软件将侧重于将 LangChain 生态系统与 API 结合使用。表 14-1 展示了你将使用的新工具。

*表 14-1. 本章使用的工具*

| 软件名称 | 版本 | 用途 |
| :--- | :--- | :--- |
| LangChain | 0.3 | 用于创建工具和工具包的 Python 库，允许智能体使用你的 API |
| LangGraph | 0.2 | 用于创建智能体的 Python 库 |
| Anthropic Claude | 3.5 Sonnet | 用于为 LangGraph 智能体提供推理的模型 |
| Pydantic | 2 | 用于在你的工具包中执行验证的 Python 库 |
| swcpy | NA | 在第 7 章为你的 API 创建的 SDK |

## 使用 API 调用 AI（通过 LangChain）

图 14-1 展示了你将在本章创建的项目的高级架构。

为了理解 LangChain 正在利用的能力，查看 LangChain 交互的 API 是很有帮助的。LangChain 的“聊天模型”页面列出了 60 多个聊天模型提供者。该列表还显示了哪些模型支持函数调用，这在本章中很重要，因为它们能够使用工具来调用 API。

### 创建 LangGraph 智能体

> 让大语言模型决定应用程序的控制流（即我们所说的智能体）极具吸引力，因为它们能解锁许多此前无法自动化的任务。然而在实践中，构建能可靠执行这些任务的系统却异常困难。
> ——LangChain 博客文章《发布 LangGraph v0.1 与 LangGraph Cloud：大规模可靠运行智能体》，2024年6月

LangGraph 是一个与 LangChain 相关的项目，专注于创建包含一个或多个协同工作的智能体的应用程序。LangChain 提供了使用智能体的方法，但在撰写本文时，这些方法最近已被标记为*遗留方法*。LangGraph 旨在通过提供更精细的开发者控制并支持多智能体应用，来改进这些方法。

LangGraph 借用了数学图论中的一些术语（参见第199页“使用 Apache Airflow 编排数据管道”）。LangGraph 智能体的逻辑流程由*节点*表示，这些节点是更新应用程序*状态*的处理单元。节点通过*边*连接，边是节点之间的单向流。Airflow 使用的是*无环*图，从起始节点开始，单向流向结束节点；而 LangGraph 允许*有环*图，其中节点和边可以多次循环。例如，一个循环可能允许用户在获得最终答案之前向模型提出多个问题。

图14-2展示了在一个包含循环的*有向循环图*中，节点和边是如何相互关联的。

你将在本章中创建一个可以用有向循环图表示的智能体。

### 注册 Anthropic 账户

你将使用 Anthropic 的模型，因此需要在“Build with Claude”网页上注册一个 Anthropic 账户。

要使用 Anthropic API，你需要将初始账户升级为 Build Plan 并为账户充值。为了限制潜在的超支，我建议最初充值5美元并禁用自动充值。这意味着即使你的 API 密钥被滥用，你最多也只能花费5美元。

接下来，导航至 [Anthropic API 密钥页面](https://console.anthropic.com/settings/keys) 并选择“Create Key”。为密钥命名，例如 **secret-api-key**，并选择默认工作区。你的界面应如图14-3所示。

*图14-3. 创建 Anthropic API 密钥*

点击“Add”。系统会提示你“保存你的 API 密钥”。这是密钥唯一一次显示的机会。请将此密钥存储在安全的位置。

> 如果你丢失了 Anthropic API 密钥或认为它可能已泄露，请从密钥页面删除它并创建一个新的。这被称为*轮换*凭证，是降低 API 密钥被滥用风险的一种便捷方式。

### 启动你的 GitHub Codespace

在启动本章的 GitHub Codespace 之前，你需要将 Anthropic API 密钥作为密钥添加到你的 Codespace 中。这将允许你使用 LangGraph 调用 Anthropic 模型。

按照[“添加密钥”](https://docs.github.com/en/codespaces/managing-your-codespaces-for-organization/managing-secrets-for-your-repository-or-organization-for-github-codespaces)的说明，创建一个包含以下信息的新密钥：

- *名称*：ANTHROPIC_API_KEY
- *值*：使用你在上一节创建的 Anthropic API 密钥的值。
- *仓库访问权限*：选择 ai-project 仓库。

完成后，你应该会看到密钥已保存，如图14-4所示。

### 在你的 Codespace 中安装新库

现在启动你的 Codespace。你将使用在第240页“克隆第三部分仓库”中创建的第三部分 GitHub Codespace。如果你尚未创建第三部分 Codespace，可以现在完成该部分。要安装本章所需的库，请创建一个名为 *chapter14/requirements.txt* 的文件：

```
…/analytics-project (main) $ cd chapter14
…/chapter14 (main) $ touch requirements.txt
```

使用以下内容更新 *chapter14/requirements.txt*：

```
langchain_core>=0.3.0,<0.4.0 ❶
langchain_anthropic>=0.2.0,<0.3.0 ❷
langgraph>=0.2.0,<0.3.0 ❸
```

❶ 这将安装基础 LangChain 库及其依赖项。
❷ 此库用于本章中使用的特定模型。
❸ 这是用于定义你的智能体的 LangGraph 库。

执行以下命令在你的 Codespace 中安装新库，并确保升级到可用的最新版本：

```
…/chapter14 (main) $ pip3 install --upgrade -r requirements.txt
```

你应该会看到一条消息，表明这些库已成功安装。

### 创建你的 Jupyter Notebook

你将使用 Jupyter Notebook 来实现一个基于 [LangChain GitHub 仓库](https://github.com/langchain-ai/langchain)示例的对话式聊天智能体。

首先，在终端窗口中运行以下命令，创建本章将使用的新目录和 Jupyter Notebook：

```
.../chapter14 (main) $ touch langgraph_notebook.ipynb
```

点击 *langgraph_notebook.ipynb* 文件以打开它。在文件的右上角，点击“Select Kernel”。Codespaces 应会提示你“安装/启用建议的扩展 Python + Jupyter”——选择此项。如果出现提示，在额外的弹出窗口中点击“Install”。这将为 VS Code 安装一些扩展。

安装完成后，窗口标题将更改为“Select Another Kernel”。选择“Python Environments”。窗口标题将更改为“Select a Python Environment”。应该会列出一个带有星号的 Python 版本——选择此 Python 版本。

点击“+ Markdown”以创建一个新的 Markdown 单元格。在 Markdown 单元格中输入以下标题：

```
# LangGraph Agent
## Without tools
```

通过点击单元格左侧的播放图标或按 Shift-Enter 来运行此单元格。你应该会看到你的消息被格式化为标题。

创建另一个 Markdown 单元格并运行以下内容：

```
### Library Imports
```

将光标悬停在此单元格下方，点击“+ Code”以创建一个新的 Python 单元格。在 Python 单元格中输入以下代码：

```
from langchain_core.messages import HumanMessage ①
from langchain_anthropic import ChatAnthropic ②
from langgraph.checkpoint.memory import MemorySaver ③
from langgraph.graph import END, START, StateGraph, MessagesState
import logging
from IPython.display import Image, Markdown, display ④
from langchain_core.runnables.graph import CurveStyle,
MermaidDrawMethod, NodeStyles ⑤
```

① 此导入定义了你将用于与智能体通信的消息。
② 这是用于使用 Anthropic 模型的库。
③ 以下库启用了 LangGraph 框架的不同部分。
④ 这将用于格式化智能体返回的消息。
⑤ 这将用于显示图的可视化视图。

### 配置日志

添加并运行一个包含以下内容的 Python 代码单元格：

```python
for handler in logging.root.handlers[:]:
    logging.root.removeHandler(handler)

logging.basicConfig(
    filename='langgraph_notebook.log',
    level=logging.INFO,
)
```

❶ 此语句移除了 Codespaces 配置的任何现有日志处理器。

❷ 此语句设置日志记录级别。有关 Python 日志记录的更多详细信息，请查看表 7-1。

### 配置代理和模型

添加并运行一个包含以下内容的 Python 代码单元格：

```python
model = ChatAnthropic(model="claude-3-5-sonnet-20240620", temperature=0) ❶

def call_model(state: MessagesState): ❷
    messages = state['messages']
    response = model.invoke(messages)
    return {"messages": [response]}

workflow = StateGraph(MessagesState) ❸

workflow.add_node("agent", call_model) ❹

workflow.add_edge(START, "agent") ❺

checkpointer = MemorySaver()

app = workflow.compile(checkpointer=checkpointer) ❻
```

❶ 这初始化了 Anthropic 模型。`temperature` 参数设置响应的创造性程度。值越低，创造性越低，可预测性越高。

❷ 此函数用于使用状态对象向模型发送消息。

❸ 工作流用于定义代理可用的任务。

❹ 代理节点将使用上面定义的 `call_model` 函数。

❺ 这定义了图的起点，它将直接调用代理节点。

❻ 此语句将图编译成一个名为 `app` 的 LangChain Runnable 对象。（更多信息，请参阅 [Runnable 接口文档](https://python.langchain.com/docs/expression_language/interface)。）`app` 对象将充当代理。

查看图的可视化表示将帮助你了解此代码中创建的节点和边，以及你创建的代理的流程。

### 可视化图

添加并运行一个包含以下内容的 Python 代码单元格：

```python
display(
    Image(
        app.get_graph().draw_mermaid_png(
            draw_method=MermaidDrawMethod.API,
        )
    )
)
```

显示图的图像可以演示你的代理的流程。你应该看到一个与图 14-5 匹配的图像。这表明图将开始，并且一条消息将被发送到代理，而不引用任何其他节点。

![](img/d6005007b5f5096c0499d13687af8e91_298_0.png)

图 14-5. 基本代理的图

# 与 LangGraph 代理聊天

你已准备好与你创建的代理进行对话。你将通过使用 `app.invoke()` 方法和一个 `messages` 对象来实现这一点。对 `invoke()` 方法的调用还包括一个带有 `thread_id` 值的 `config` 对象。`thread_id` 允许代理记住对话中的先前消息。

## 与代理聊天

添加并运行一个包含以下内容的 Python 代码单元格：

```python
final_state = app.invoke(
    {"messages": [HumanMessage(content="What teams did Joe Montana play for?")]},
    config={"configurable": {"thread_id": 99}}
)
display(Markdown(final_state["messages"][-1].content))
```

这就是你与代理聊天的方式。`app.invoke` 命令发送 `messages` 对象并添加一个问题作为 `HumanMessage`。`config` 对象传递一个 `thread_id`，以便代理知道你处于同一对话中。当你使用此 `thread_id` 时，代理将记住同一对话中的先前消息。每次 `invoke()` 语句之后，`final_state` 对象包含模型和人类之间的消息列表。

要获取对话中的最新消息，你将显示 `final_state["messages"][-1].content`。消息将具有 Markdown 格式，因此你可以使用 `display(Markdown())` 语句来正确格式化它们。

请记住，即使 `temperature` 设置为零，模型也是*非确定性的*。这意味着每次交互可能略有不同。但如果你对图的调用成功，你应该看到类似以下的消息：

Joe Montana 在他的职业生涯中效力于两支 NFL 球队：

1. 旧金山 49 人队（1979-1992）
2. 堪萨斯城酋长队（1993-1994）

他在 49 人队度过了职业生涯的大部分时间，并在那里取得了最大的成功，之后在堪萨斯城效力了两个赛季结束了他的职业生涯。

![](img/d6005007b5f5096c0499d13687af8e91_299_0.png)

如果在此步骤中收到与 API 密钥相关的错误，请检查确保你已向 Anthropic 账户添加资金、创建了 API 密钥，并在 Codespaces secrets 中设置了它。如果跳过了这些步骤中的任何一步，你将无法在此示例中使用 Anthropic 模型。

看来 Anthropic 模型已经用关于 NFL 的历史信息进行了训练。让我们看看当我们询问关于 SportsWorldCentral 应用的问题时它的表现如何。添加并运行一个包含以下内容的 Python 代码单元格：

```python
final_state = app.invoke(
    {"messages": [HumanMessage(content="What are the leagues in the SportsWorldCentral fantasy football platform?")]},
    config={"configurable": {"thread_id": 99}}
)
display(Markdown(final_state["messages"][-1].content))
```

你将收到类似以下的消息：

> 我很抱歉，但我没有关于名为“SportsWorldCentral”的梦幻橄榄球平台中联盟的任何具体信息。梦幻橄榄球平台的联盟结构和产品可能差异很大，我不熟悉这个特定的平台。如果这是一个真实的平台，你可能需要查看他们的网站或联系他们的客户支持，以获取有关其联盟类型和结构的准确信息。
> 如果你有关于梦幻橄榄球联盟的更一般性问题，我很乐意提供帮助。

该模型显然怀疑 SportsWorldCentral 可能不是“一个真实的平台”，但即使是像 Sleeper 或 MyFantasyLeague.com 这样的真实平台，该模型也不包含关于特定联盟和球队的信息。

为了解决这个知识差距，你将创建一个提供对 SportsWorldCentral API 访问的工具包。

# 在本地运行 SportsWorldCentral (SWC) API

SWC API 的代码和数据库文件位于你的 Codespace 的 `/api` 文件夹中。在终端中启动第二个会话，并使用提供的 `requirements.txt` 文件在你的 Codespace 中安装 API 所需的库，如下所示：

```
.../ai-project (main) $ cd api
.../api (main) $ pip3 install -r requirements.txt
```

现在从命令行启动 API，如下所示：

```
.../api (main) $ fastapi run main.py
```

你将看到来自 FastAPI CLI 的几条消息，最后以以下内容结束：

```
INFO:     Started server process [19192]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

API 现在正在 Codespaces 中运行。复制终端中显示的 URL（在此示例中为 http://0.0.0.0:8000，你的可能也是）。

在主终端会话中，在项目基础目录中创建一个名为 `.env` 的文件，如下所示：

```
chapter14 (main) $ touch ../.env
```

使用以下内容更新此文件：

```
SWC_API_BASE_URL=[上一步中的 URL]
```

这将在你稍后创建的 Jupyter Notebook 中使用。

# 安装 swcpy 软件开发工具包 (SDK)

要构建用于使用你的 API 的工具包，你将首先安装你在第 7 章创建的 `swcpy` SDK。如果你已经完成了该项目，你可以将该代码复制到此仓库，并在 `/sdk` 目录中使用 `pip3 install -e` 本地安装它。如果你尚未完成，请执行以下命令从 Part I GitHub 仓库安装 SDK：

```
.../api (main) $ pip install swcpy@git+https://github.com/handsonapibook/api-book-part-one#subdirectory=chapter7/complete/sdk
```

如果安装成功，你应该看到以下内容：

```
Successfully built swcpy
Installing collected packages: pyarrow, backoff, swcpy
Successfully installed backoff-2.2.1 pyarrow-16.1.0 swcpy-0.0.2
```

![](img/d6005007b5f5096c0499d13687af8e91_301_0.png)

你将创建一个使用 `swcpy` SDK 的工具，这是与你的 API 交互的最稳健的方式。还有其他方法可以与你的 API 交互。例如，你也可以构建一个基于你在第 9 章创建的简单 API 客户端的工具。或者你可以创建一个直接使用 `httpx` 或 `requests` 调用单个 API 端点的工具。你可能想要尝试不同的方法，看看你更喜欢哪一种。

# 创建 LangChain 工具包

LangChain 工具包包含多个工具。LangChain 提供了多种创建工具的方法，如“如何创建工具”中所示。你将通过继承 `BaseTool` 类来创建工具。根据文档，此方法“提供了对工具定义的最大控制”。

创建一个名为 `swc_toolkit.py` 的 Python 文件，如下所示：

```
chapter14 (main) $ touch swc_toolkit.py
```

在工具包文件的顶部，你将添加导入并加载 Codespace secret。将以下内容添加到 `swc_toolkit.py`：

```python
import os
from typing import Optional, Type, List

from pydantic import BaseModel, Field

from langchain_core.callbacks import CallbackManagerForToolRun ❶
from langchain_core.tools import BaseTool, BaseToolkit

try: ❷
    from swcpy import SWCClient
```

from swcpy import SWCConfig
from swcpy.swc_client import League, Team
except ImportError:
    raise ImportError(
        "swcpy is not installed. Please install it."
    )

config = SWCConfig(backoff=False) ③
local_swc_client = SWCClient(config)

① 这些导入使用了LangChain库来定义工具和工具包。

② 此语句检查swcpy SDK是否已安装在环境中。如果未安装，则会生成错误。

③ 这会实例化SDK。有关其工作原理的更多信息，请参见第7章。

swcpy SDK具有多种功能，这些功能以不同的方式调用API端点。对于你提供给代理的每个SDK函数，你需要为输入值创建一个Pydantic BaseModel类的实例，并创建一个LangChain BaseTool类的实例来调用SDK。你将创建以下工具：

- HealthCheckTool：允许代理检查API是否正在运行
- ListLeaguesTool：允许代理获取联赛列表
- ListTeamsTool：允许代理获取球队列表

将以下内容添加到`swc_toolkit.py`的底部，以添加HealthCheckTool和ListLeaguesTool：

```
class HealthCheckInput(BaseModel): ①
    pass

class HealthCheckTool(BaseTool): ②
    name: str = "HealthCheck"
    description: str = (
        "useful to check if the API is running before you make other calls"
    )
    args_schema: Type[HealthCheckInput] = HealthCheckInput ③
    return_direct: bool = False

    def _run(
        self, run_manager: Optional[CallbackManagerForToolRun] = None
    ) -> str:
        """Use the tool to check if the API is running."""
        health_check_response = local_swc_client.get_health_check() ④
        return health_check_response.text
```

```
class LeaguesInput(BaseModel): ⑤
    league_name: Optional[str] = Field(
        default=None,
        description="league name. Leave blank or None to get all leagues.")

class ListLeaguesTool(BaseTool): ⑥
    name: str = "ListLeagues"
    description: str = (
        "get a list of leagues from SportsWorldCentral. "
        "Leagues contain teams if they are present."
    )
    args_schema: Type[LeaguesInput] = LeaguesInput
    return_direct: bool = False

    def _run(
        self, league_name: Optional[str] = None,
        run_manager: Optional[CallbackManagerForToolRun] = None
    ) -> List[League]:
        """Use the tool to get a list of leagues from SportsWorldCentral."""
        # Call the API with league_name, which could be None
        list_leagues_response = local_swc_client.list_leagues(
            league_name=league_name)
        return list_leagues_response
```

① 对于每个工具，你将定义一个输入对象，它是Pydantic BaseModel的子类。此工具不接受参数，因此你正在创建一个空对象。

② 这是健康检查工具的定义，它是LangChain BaseTool的子类。你在此部分提供的信息将被模型用来决定如何以及何时使用此工具。

③ `args_schema`定义了预期的输入，模型将使用此信息向工具发送输入。

④ 这是执行操作的地方。它调用SDK的`get_health_check()`方法。

⑤ 这是为ListLeaguesTool定义的输入。它包含该工具使用的参数。

⑥ 这是将调用SDK的`list_leagues()`函数的工具。

现在你将添加ListTeamsTool并创建一个BaseToolkit对象，该对象代表你将提供给代理的所有工具。将以下内容添加到`swc_toolkit.py`的底部：

```
class TeamsInput(BaseModel): ①
    team_name: Optional[str] = Field(
        default=None,
        description="Name of the team to search for."
        "Leave blank or None to get all teams.")
    league_id: Optional[int] = Field(
        default=None,
        description=(
            "League ID from a league. You must provide a numerical League ID. "
            "Leave blank or None to get teams from all leagues."
        ))
```

```
class ListTeamsTool(BaseTool): ②
    name: str = "ListTeams"
    description: str = (
        "Get a list of teams from SportsWorldCentral. Teams contain players "
        "if they are present. Optionally provide a numerical League ID to "
        "filter teams from a specific league.")
    args_schema: Type[TeamsInput] = TeamsInput
    return_direct: bool = False

    def _run(
        self, team_name: Optional[str] = None,
        league_id: Optional[int] = None,
        run_manager: Optional[CallbackManagerForToolRun] = None
    ) -> List[Team]:
        """Use the tool to get a list of teams from SportsWorldCentral."""
        list_teams_response = local_swc_client.list_teams(
            team_name=team_name, league_id=league_id)
        return list_teams_response
```

```
class SportsWorldCentralToolkit(BaseToolkit): ③
    def get_tools(self) -> List[BaseTool]: ④
        """Return the list of tools in the toolkit."""
        return [HealthCheckTool(), ListLeaguesTool(), ListTeamsTool()] ⑤
```

① 这是为ListTeamsTool定义的输入。它包含该工具使用的参数。

② 这是将调用SDK的`list_teams()`函数的工具。

③ 该工具包是LangChain BaseToolkit类的子类。

④ `get_tools()`方法返回工具包中的工具列表。

⑤ 此语句实例化工具并将其作为列表返回。

## 使用AI调用API（使用LangGraph）

在*langgraph_notebook.ipynb*笔记本中，你创建了一个可以聊天的代理，但该代理无法回答来自SWC API的问题。现在你将制作一个改进版本，该版本可以使用工具来调用SWC API。首先，使用以下命令复制Jupyter Notebook：

```
.../chapter14 (main) $ cp langgraph_notebook.ipynb \
langgraph_notebook_with_toolkit.ipynb
```

打开*langgraph_notebook_with_toolkit.ipynb*，并像之前一样选择Python内核。为了清晰起见，使用以下文本更新第一个Markdown单元格：

```
# LangGraph Agent
## _With_ tools
```

将以下内容添加到包含`import`语句的第一个Python单元格中，并重新运行它：

```
from swc_toolkit import SportsWorldCentralToolkit ❶
from langchain_core.tools import tool ❷
from langgraph.prebuilt import ToolNode ❸
from typing import Literal
```

❶ 这是你创建的工具包的导入语句。
❷ 此导入提供了LangChain工具功能。
❸ 此导入为工具包添加了LangGraph支持。

找到用于配置日志记录的Python单元格。在该单元格下方，添加以下Markdown单元格：

```
### Create toolkit
```

现在你将引用你之前创建并导入的工具包。要实例化你的工具包，请添加以下Python单元格并运行它：

```
swc_toolkit = SportsWorldCentralToolkit()
tools = swc_toolkit.get_tools()
```

这些语句创建了你的工具包类的实例，然后从中检索所有工具并将其放入`tools`对象中。

对于代理的主体，将有许多更改。你将*绑定*工具到你的模型，这意味着让模型知道它可以访问哪些工具。然后，你将为工具创建一个节点，并更新代理的流程，以便在需要回答问题时使用工具。

找到标题为“Configure Agent and Model”之后的Python单元格。用以下内容替换整个内容并运行它：

```
tool_node = ToolNode(tools)

model = ChatAnthropic(model="claude-3-5-sonnet-20240620",
                     temperature=0).bind_tools(tools) ❶

def should_continue(state: MessagesState) -> Literal["tools", END]: ❷
    messages = state['messages']
    last_message = messages[-1]
    if last_message.tool_calls:
        return "tools"
    return END

def call_model(state: MessagesState):
    messages = state['messages']
    response = model.invoke(messages)
    return {"messages": [response]}

workflow = StateGraph(MessagesState)

workflow.add_node("agent", call_model)
workflow.add_node("tools", tool_node) ❸

workflow.add_edge(START, "agent")

workflow.add_conditional_edges( ❹
    "agent",
    should_continue,
)

workflow.add_edge("tools", 'agent')

checkpointer = MemorySaver()

app = workflow.compile(checkpointer=checkpointer)
```

❶ 这在模型初始化中添加了`bind_tools()`函数，以便模型可以使用你创建的工具包。

❷ 这将用作条件边，这是一个根据结果决定如何进行的工作流。如果模型建议工具调用，这将返回字面量“tools”。

❸ 这在图中添加了一个新节点，用于使用新工具包执行工具调用。

❹ 这添加了使用之前定义的`should_continue`函数的条件边。

要查看流程如何更新以添加工具节点，请重新运行“可视化图”标题下的 Python 单元格。

你应该会看到一张与图 14-6 匹配的图像。这显示了智能体与可用工具之间的循环。

![](img/d6005007b5f5096c0499d13687af8e91_307_0.png)

图 14-6. 带工具的智能体图

智能体将决定需要使用多少次工具来回答问题。根据所提问题和智能体的推理，这可能涉及一次 API 调用、多次 API 调用，或者没有 API 调用。

### 与你的智能体聊天（带工具）

现在是时候看看你为智能体提供工具的努力是否提高了它回答关于 SportsWorldCentral 问题的能力了。让我们从之前难住它的问题开始。在新的 Python 单元格中输入以下内容并运行：

```
final_state = app.invoke(
    {"messages": [HumanMessage(content="What are the leagues in the SportsWorldCentral fantasy football platform? Keep the response simple.")]},
    config={"configurable": {"thread_id": 99}}
)
display(Markdown(final_state["messages"][-1].content))
```

你将收到一条类似以下的消息：

以下是 SportsWorldCentral 梦幻足球平台中联赛的简单列表：

1.  Pigskin Prodigal Fantasy League
2.  Recurring Champions League
3.  AHAHFZZFFL
4.  Gridiron Gurus Fantasy League
5.  Best League Ever

这些是平台当前可用的五个联赛。

如果你查看终端窗口，你应该会看到以下内容，这表明智能体使用了工具包中的 `ListLeaguesTool`：

```
INFO: 0.0.0.0:8000 - "GET /v0/leagues/?skip=0&limit=100 HTTP/1.1" 200 OK
```

恭喜！你已经创建了一个 LangGraph 智能体，并为它提供了一个工具包来调用你的自定义 API。

花点时间，尝试一些能鼓励智能体使用 `HealthCheckTool` 和 `ListTeamsTool` 的问题。查看终端输出或日志文件，看看生成了哪些 API 调用。你如何影响它的工具使用？你如何引导它使用工具回答更难的问题？你如何难住它？

### 扩展你的组合项目

你已经学会了使用 LangGraph 和 LangChain 创建 AI 智能体。以下是一些继续学习的想法：

- 如果你在第 6 章部署了你的 API，请修改本章的代码以使用云托管的 API，而不是在你的 Codespace 中运行 API。
- 继续从你的 API 向工具包添加更多工具。探索工具的定义和你提供的提示如何影响智能体的行为。
- 你在本章中使用了 Anthropic 的模型。尝试使用 LangChain 支持的其他函数调用模型，如 LangChain “聊天模型”页面所示。
- 为你的智能体提供额外的工具，并要求它组合使用这些工具。第一个建议：为你在第 217 页“安装 Streamlit 和 nfl_data_py”中使用的 nfl_data_py 库创建一个工具包。

### 附加资源

LangChain 是一个较新的框架，因此已发布的资源很难跟上。当你查看在线资源和演示时，请检查所讨论的库的版本，因为在撰写本文时，一些资源包含已弃用的代码。

话虽如此，最新的资源是 [LangChain 官方文档页面](https://python.langchain.com/docs/get_started/introduction)。

LangGraph 比 LangChain 更新；[LangGraph 文档](https://langchain-ai.github.io/langgraph/) 包含最详细的信息。

要查看 Anthropic 关于智能体的建议，包括几个推荐的工作流程，请阅读“构建有效的智能体”。

Google 发布了一份 [智能体白皮书](https://example.com)，解释了功能齐全的智能体的关键组成部分。它非常强调智能体如何使用工具，包括 API。

### 总结

在本章中，你使用了 LangChain 和 LangGraph 框架来创建一个智能体，该智能体与 AI 模型和你的 SWC API 进行交互。这使你能够在 Jupyter Notebook 中使用自然语言询问有关 SWC 数据的问题。这些是将 API 与 AI 应用程序结合使用的初步步骤。

在 [第 15 章](https://example.com) 中，你将使用 ChatGPT，这是一个功能齐全的应用程序，它使用 LLM 并且可以像你在本章中所做的那样调用 API。你将创建一个自定义操作和自定义 GPT，使其能够与 SWC API 交互。

# 第 15 章

## 使用 ChatGPT 调用你的 API

在上一章中，你构建了一个基本的生成式 AI 应用程序，该程序可以使用自然语言与模型聊天，并从 SportsWorldCentral API 检索数据。你编写了相当多的 Python 代码来完成这项任务。

在本章中，你将使用 OpenAI 的自定义 GPT 来完成此任务，而无需创建任何 Python 代码（SportsWorldCentral API 除外）。你可以将自定义 GPT 视为一种低代码方法，用于创建连接到你的 API 的生成式 AI 应用程序。

### 你的应用程序架构

图 15-1 显示了你将在本章中创建的项目的高级架构。

如果你将此图与图 14-1 进行比较，你会看到一些相似之处。在这两种情况下，用户都在使用自然语言聊天从 SportsWorldCentral API 检索数据。在这两种情况下，都使用函数调用 LLM 与用户聊天，并决定何时调用 API 以获取额外信息。尽管你在第 14 章中使用了 Anthropic 模型，但你本可以使用与本章相同的 OpenAI GPT-4o 模型。

然而，与第 14 章的架构也存在很大差异。第 14 章需要在 GitHub Codespaces 上开发和运行许多不同的 Python 组件，而在本章中，只有 SportsWorldCentral API 将在那里运行。随着你继续阅读本章，我将分享更多与第 14 章的对比。

![](img/d6005007b5f5096c0499d13687af8e91_311_0.png)

图 15-1. 高级架构

与第 14 章中使用的模型一样，你应该了解所使用模型的局限性和风险。GPT-4o 系统卡列出了风险，包括错误信息、暴力言论等。

### ChatGPT 入门

第一步是从 OpenAI 主页注册一个 ChatGPT 用户帐户。你需要选择一个包含创建 GPT 功能的计划。在撰写本文时，ChatGPT 定价页面显示 Plus、Team 和 Enterprise 帐户具有该选项。按照注册说明激活你的帐户。注册后，登录并导航回 ChatGPT 主页。

如果你想阻止 OpenAI 使用你的聊天来训练其模型，你可以通过 OpenAI 隐私门户请求。这样做可以减少你在 ChatGPT 或自定义 GPT 中输入的信息意外显示给其他用户的可能性。

### 创建自定义 GPT

要创建你的第一个 GPT，请单击你的个人资料照片并选择“我的 GPT”。你将看到“我的 GPT”页面，如图 15-2 所示。

![](img/d6005007b5f5096c0499d13687af8e91_312_0.png)

图 15-2. 我的 GPT 页面

单击“创建 GPT”。将显示“新建 GPT”页面，并选中“配置”选项，如图 15-3 所示。

![](img/d6005007b5f5096c0499d13687af8e91_312_1.png)

图 15-3. 创建新的 GPT

带有加号的大按钮用于为你的自定义 GPT 选择图像。将一张公共领域的图像下载到你的计算机，然后单击该按钮。选择“上传照片”并上传本地文件。你可以在 https://oreil.ly/dltdO 查看公共领域橄榄球和头盔图像的示例。

要配置 GPT，请按照图 15-4 所示填写“新建 GPT”页面上的选项。

![](img/d6005007b5f5096c0499d13687af8e91_313_0.png)

向下滚动页面以查看其他选项。此时请将对话启动器留空。在“功能”部分下，不要选择任何功能。显示应如图 15-5 所示。

### 启动你的 GitHub Codespace

你将使用在“克隆第三部分仓库”（第240页）中创建的第三部分 GitHub Codespace。如果你尚未创建第三部分 Codespace，现在可以完成该部分。

### 在 GitHub Codespaces 中运行 SportsWorldCentral (SWC) API

在你的 Codespace 终端中，使用提供的 *requirements.txt* 文件安装所需的库，如下所示：

```
.../ai-project (main) $ cd api
.../api (main) $ pip3 install -r requirements.txt
```

从命令行启动 API，如下所示：

```
.../api (main) $ fastapi run main.py
```

你将看到几条消息，最后以以下内容结束：

```
INFO:     Started server process [19192]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
```

你将看到一个对话框，显示“Your application running on port 8000 is available”，如图15-7所示。点击“Make Public”。

API 现在正在 Codespaces 中运行，并拥有一个公共端口。要在浏览器中查看 API，请点击终端中的“Ports”，并将鼠标悬停在端口 8000 上（见图15-8）。

点击地球图标在浏览器中打开。如果你收到消息“You are about to access a development port served by someone’s codespace”，请点击“Continue”。
浏览器将打开一个以 *app.github.dev* 结尾的 URL，你应该会在网页浏览器中看到以下健康检查消息：

```
{"message":"API health check successful"}
```

你的 API 正在云端公开运行。
接下来，你需要捕获 API 的公共 URL，以便在下一节中使用。复制地址栏中的 URL 并保存该值。
在终端按 Ctrl-C 停止 API。

### 将 Servers 部分添加到你的 OAS 文件

要更新你的 OAS 文件，你需要更新你的 FastAPI 代码。打开 *main.py* 文件并更新构造函数，使其与以下内容匹配：

```
app = FastAPI(
    description=api_description,
    title="Sports World Central (SWC) Fantasy Football API",
    version="0.2",
    servers=[
        {"url": "[your base URL from previous step]",
         "description": "Main server"} ❶
    ]
)
```

❶ 引号内的值应为你在上一步复制的完整公共 URL。
在代码中添加此部分会带来两个你可以验证的更改：

- Servers 部分将被添加到 OAS 文件中。
- Servers 部分将被添加到 API 文档中（该文档由 OAS 文件自动生成）。

要验证这些，请从终端再次启动你的 API：

```
.../api (main) $ fastapi run main.py
```

通过在 URL 后添加 /docs 导航到 API 文档。在“General”部分下方，你应该会看到一个“Servers”选择框，如图15-9所示。

要查看 OAS 文件，请点击文档页面顶部的 *openapi.json* 链接。（你可能需要添加浏览器扩展来格式化 JSON 以提高可读性。）在 OAS 文件的 info 部分下方，你应该会看到一个新的 servers 部分，如下所示：

```
"servers": [
  {
    "url": "[your base URL]",
    "description": "Main server"
  }
]
```

从浏览器复制 OAS 文件的完整路径，包括 *openapi.json*。你将在下一步中使用它。

### 创建 GPT Action

如图15-1所示，你的自定义 GPT 将包含一个自定义 action。这是调用你的 API 的组件。

在“Configure”选项卡底部，点击“Create new action”按钮。将显示“Add Actions”页面。将“Authentication”条目保留为“None”，因为你的 API 不需要身份验证。

点击“Import URL”，然后粘贴上一步中 OAS 文件的完整地址。此时你的显示应如图15-10所示。

点击“Import”。“Schema”部分将填充你的 OAS 文件的内容，如图15-11所示。

向下滚动到 OAS 文件文本下方，你将看到一个可用 action 的列表。图15-12显示了此列表的顶部。

### 在你的 GPT 中测试 API

你会注意到“Available actions”部分列出了 OAS 文件中的所有端点。如果你想将 GPT 限制为 API 端点的子集，你可以手动编辑此 schema 以删除任何你不想让它使用的端点。所有这些端点都是公共只读的，因此你将它们保留在 schema 中。

> ### 对比 ChatGPT 与 LangGraph
>
> 这是对比本章中向自定义 GPT 提供 API 的过程与第267页“创建 LangGraph Agent”的好时机。使用 LangGraph，你通过创建一个包含 Python 代码的工具包来为 AI 应用程序提供工具。然后，你将该工具包交给一个函数调用模型，以决定调用哪些函数。模型根据 Python 工具包中的描述来决定使用哪个函数。
>
> 对于本章中的自定义 GPT，你提供了 OAS 文件，用户界面将所有路径条目添加为可能的工具。你可以选择删除任何你不想让自定义 GPT 使用的项目。然后，自定义 GPT 根据 OAS 路径对象中的描述来决定使用哪个项目。

要验证与 API 的连接是否正确设置，请点击 v0_health_check 旁边的“Test”按钮。你的 GPT 将调用 API 的健康检查端点并给出 API 的状态，如图15-13所示。

你已准备好将此 action 添加到你的 GPT。点击“Save”按钮。将显示“Share GPT”对话框，如图15-14所示。

选择“Only me”以将此 GPT 设为私有。点击“Save”。
将显示“Settings Saved”对话框，其中包含指向该 GPT 的直接链接。你现在不需要使用该链接。点击“View GPT”。

### 与你的自定义 GPT 聊天

既然你已经创建了一个自定义 GPT，你会看到它显示在 ChatGPT 下方的导航侧边栏中。如图15-1所示，你的 GPT 是一个独立于 ChatGPT 的应用程序。现在你的 GPT 有能力访问 SWC Fantasy Football API 来获取信息。
在导航中选择“SWC Fantasy Football Advisor”。显示应如图15-15所示。

### 完成你的第三部分作品集项目

你已经完成了第三部分，恭喜！与第一部分和第二部分一样，要准备好分享作品集项目，还需要进行一些收尾工作。你需要将代码从章节文件夹移至功能文件夹，然后更新 *README.md*。

在进行这些更改之前，请将文件副本保存到一个单独的 GitHub 分支，命名为 *learning-branch*，这样如果你想继续研究代码，它仍然可用。

从命令行创建新分支，如下所示：

```
.../ai-project/ (main) $ git checkout -b learning-branch ①
Switched to a new branch 'learning-branch'
.../ai-project/ (main) $ git push -u origin learning-branch ②
 * [new branch]      learning-branch -> learning-branch
branch 'learning-branch' set up to track 'origin/learning-branch'.
```

+   ① 基于 *main* 分支，在本地创建一个名为 *learning-branch* 的新分支。
② 将此新分支推送到你在 GitHub.com 上的远程仓库。

接下来，你将对目录结构进行一些更改。输入以下命令：

```
.../ai-project/ (learning-branch) $ git checkout main ①
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
.../ai-project/ (main) $ rm -rf chapter13/complete
.../ai-project/ (main) $ rm -rf chapter14/complete
.../ai-project/ (main) $ mkdir model-training ②
.../ai-project/ (main) $ mv chapter13/* model-training ③
.../ai-project/ (main) $ mkdir langchain ④
.../ai-project/ (main) $ mv chapter14/* langchain ⑤
.../ai-project/ (main) $ rm -rf chapter13 ⑥
.../ai-project/ (main) $ rm -rf chapter14
```

+   ① 将你的 Codespace 切换回仓库的 *main* 分支。
② 为第 13 章的文件创建一个新目录。
③ 将第 13 章的文件移动到新文件夹。
④ 为第 14 章的文件创建一个新目录。
⑤ 将第 14 章的文件移动到新文件夹。
⑥ 删除所有子目录及其文件。

要查看完成项目的目录结构，请运行以下命令：

```
.../ai-project (main) $ tree -d --prune -I 'build|*.egg-info|__pycache__'
.
├── api
├── langchain
└── model-training

3 directories
```

现在更新 *README.md* 文件以展示你的工作。这里是一个开头，然后你可以添加你自己的想法：

```
# AI Portfolio Project
This repository contains program using industry-standard Python frameworks,
based on projects from the book _Hands-on APIs for AI and Data Science_
written by Ryan Day.
```

现在将这些更改提交到 GitHub，你的第三部分作品集项目就准备好与世界分享了。恭喜你完成了第三部分的顶点项目！

### 扩展你的作品集项目

以下是几种继续扩展你对 ChatGPT actions 知识的方法：

- 使用 GPT 调用具有更大更复杂数据集的 API。找出它失败或出错的实例，以探索其局限性。
- 使用 GPT Builder 通过预先询问并告诉它直接应用推荐的更改来更新你的自定义 GPT。
- 如果你在本书的第一部分开发了替代 API，你可以按照本章中的步骤来探索数据，就像你为 SWC Fantasy Football API 所做的那样。
- 为你的自定义 GPT 创建模型卡或系统卡，并发布在你的项目仓库中。
- 找到更多方法来展示你在本章中的学习成果，并将它们发布在你的作品集网站上，例如录制视频或撰写博客文章。

### 总结

在本章中，你使用了 OpenAI 的 ChatGPT 与你的 API 进行交互：

- 你创建了一个自定义 GPT。
- 你创建了一个自定义 action，让你的 GPT 能够访问 SWC API。
- 你更新了第三部分作品集项目的内容。

## 索引

### 符号

>> (Apache Airflow 任务之间的依赖关系), 209

### A

- 给梦幻经理的建议网站, 8
- AI 中的代理
  - 关于, 238, 265
  - 代理式 AI 应用, 238
    - AI 代理框架, 238, 265
    - 确定要使用的 API 端点, 234
    - 使用的软件, 266
    - 术语, 265
  - 与 LangGraph 代理聊天, 273-275
    - API 密钥错误, 274
    - 集成了 SWC API, 282
  - 创建 LangGraph 代理, 268-273
    - 代理调用 SWC API, 280-282
    - Anthropic 账户, 268
    - 创建 Anthropic API 密钥, 269
    - 配置代理和模型, 272
    - 安装新库, 270
    - Jupyter Notebook 代码, 271-273
    - 创建 Jupyter Notebook, 270
    - LangChain 可运行对象, 273
    - 术语, 268
    - 可视化图形, 273, 282
  - 函数调用模型, 265
    - 在线 LangChain 聊天模型列表, 266
  - 在线信息, 283
  - Samuel Colvin 谈代理和代理框架, 239
  - SWC API 工具包, 275-279
    - 代理调用 SWC API, 280-282
    - 创建 LangChain 工具包, 276-279
    - .env 文件, 275
    - 安装 swcpy SDK, 276
    - 本地运行 SWC API, 275
- 代理白皮书 (Google), 284
- AI (人工智能)
  - 代理, 238, 265
    - (另见 AI 中的代理)
  - API 与
    - AI 通过 LangGraph 调用 API, 280-282
    - 在线 API 兼容性记分卡, 242
    - Arazzo 规范, 236
    - 确保 AI 正确使用 API, 236
    - AI 和 API 的未来, 242
    - AI 和 API 的重叠, 233-237
    - Bill Doerrfield 谈 AI 和 API 的重叠, 234
  - 定义, 237
  - 人类批准 LLM 建议, 235
  - 知识差距, 290
  - 用于自然语言接口的 LLM, 265
    - (另见 LLM (大型语言模型))
  - 机器学习, 243
    - (另见机器学习 (ML))
  - 模型非确定性, 274, 289
  - OpenAPI 规范 (见 OpenAPI 规范 (OAS) 文件)
  - 作品集项目介绍, 240
  - crud.py 中的查询, 48
  - 无密钥搜索, 73, 236
  - “AI + APIs — 12 位专家对未来的看法” (Schroeder), 242
- Airflow (见 Apache Airflow)

### Amazon Lightsail（参见 AWS 部署）

Amundsen, Mike, 13

### 分析数据库

- 编写共享函数, 209-211
- 创建, 204
- 创建第一个 DAG, 206-209
    - 运行你的 DAG, 211
- DAG 初始批量文件加载, 206
- gsis_id, 204
- 规划数据管道, 198
- 更新插入, 209

### Anthropic

- 创建账户, 268
    - 需要构建计划的 API, 268
- API 密钥页面, 269
    - 将密钥添加到 Codespace, 269
    - 创建密钥, 269
    - 聊天时 API 密钥出错, 274
- 在线构建有效代理, 283
- 与 LangGraph 代理聊天, 273-275
    - API 密钥出错, 274
    - 集成 SWC API, 282
- Claude, 266
    - 关于模型风险的警告, 267
- 创建 LangGraph 代理, 268-273
    - Anthropic 账户, 268
    - 创建 Anthropic API 密钥, 269
    - 配置代理和模型, 272
    - 安装新库, 270
    - Jupyter Notebook 代码, 271-273
    - 创建 Jupyter Notebook, 270
    - LangChain 可运行对象, 273
    - 术语, 268
    - 可视化图, 273, 282
- 在 Jupyter Notebook 中导入库, 271

### Apache Airflow

- 关于, 199
    - 数据管道编排, 199
- 配置连接, 205
    - 关于连接, 205
- 创建第一个 DAG, 206-209
    - 编写共享函数, 209-211
    - 运行你的 DAG, 211
- 安装, 200-204
- 在线操作符和钩子参考, 200
- 调度变量, 213
- 任务作为执行的基本单元, 200
    - 设置任务间依赖, 209
    - 操作符, 200
- 在线任务依赖文档, 209
- 术语, 199
    - 在线术语表, 199

### Apache Parquet 数据格式, 5

- 在线批量下载优势, 160
- 定义, 149
- 在线项目页面, 149
- 用于批量下载的 SDK 数据, 148

### API 开发（参见构建 API）

### API 端点, 18

- 通过 FastAPI StaticFiles 进行批量下载, 148
- 通过 Swagger UI 检查云部署, 112
- 通过 Pydantic 进行数据验证, 57
- 文档, 78
    - Redoc, 91
    - Swagger UI, 85
- 确保 AI 正确使用 API, 236
- 生成式 AI 调用 API
    - 代理应用, 234
    - 设计技巧, 236
    - 用于分析问题的独立端点, 48
    - 用于汇总统计的独立端点, 236
- GPT 限制于子集, 295
- GraphQL API, 166
- 将模式映射到端点, 61, 67-70
- OAS 文件修改
    - 添加端点详细信息, 97
    - 用于分类的标签, 97
- 第二部分版本的 API, 185
- crud.py 中的查询, 48
- REST API, 18, 165
- 支持每个端点的 SDK, 157, 160
- SWC 幻想橄榄球 API, 55

### API 版本, 18

### APIMatic, 131

### API

- 关于, 4
    - 作为应用程序编程接口, 4
- AI 与
    - AI 通过 LangGraph 调用 API, 280-282
    - 在线 AI 兼容性评分卡, 242
    - Arazzo 规范, 236
    - 确保 AI 正确使用 API, 236
    - AI 与 API 的未来, 242
    - AI 与 API 的重叠, 233-237
    - Bill Doerrfield 关于 AI 与 API 的重叠, 234
- 架构
    - 架构风格, 15-19, 165-167
    - 学习书籍, 27
    - API 组件, 20, 29, 55
    - API 组件和实现软件, 29
    - REST, 16
    - 项目选择 REST, 18
    - 在线 REST 设计技巧文章, 27
    - REST 术语, 18
    - 技术架构, 19, 29
- 构建（参见构建 API）
- 数据管道数据源, 198
- 数据科学家使用, 3
    - （另请参见使用 API）
- 幻想联盟网站, 8
- 提供 API 的托管网站, 9
- Kyle Borgognoni 关于, 9
- SWC 需要 API, 9
    - （另请参见 SportsWorldCentral (SWC)）
- 大多数使用的 HTTP 协议, 167
    - （另请参见 HTTP）
- SDK 交互, 127
    - （另请参见 SDK（软件开发工具包））
- 需要 API 的迹象, 10
- 带有 HTTPS 的 URL, 167
    - （另请参见 API 的 URL）

### 《API：策略指南》（Jacobson, Brail, 和 Woods）, 13

### 应用程序编程接口, 4

- （另请参见 API）

### Arazzo 规范, 93, 236

### API 架构

- 架构风格, 15-19, 165-167
    - 关于, 15
    - GraphQL, 17, 166
    - gRPC, 17, 167
    - REST, 16, 165
    - 项目选择 REST, 18, 20, 27
    - REST 流行度, 16
    - REST 与 GraphQL 对比, 166
- 学习书籍, 27
- 项目选择 REST, 18
- 在线设计技巧文章, 27
- 独立应用程序, 20
- 术语, 18
- 网站架构与, 19
- API 组件, 19, 29
- 实现 API 组件的软件, 29

### SWC 网站架构, 19

- API 技术架构, 19, 29
- 实现 API 组件的软件, 29

### 人工智能（参见 AI（人工智能））

### ASGI 规范, 58

### 关联表, 36

- 多对多关系, 36, 42

### 通过 HTTPX 进行异步调用, 57

### 通过 Uvicorn 进行异步处理, 58

### Auburn, Matthew, 21, 27

### Autogen, 238

### AWS CLI

- 关于, 107, 119
- 连接到 AWS 账户, 119
- 容器镜像推送到 Lightsail, 119
- 安装, 119

### AWS 部署, 117-124

- 关于, 117
- 关于 Amazon Lightsail, 107
- 创建账户, 117
- 安装 AWS CLI, 119
- 将 AWS CLI 连接到 AWS 账户, 119
- 凭证验证, 119
- 容器镜像推送到 Lightsail, 119
- 使用 Docker 容器, 113, 117
- 创建 Lightsail 容器服务, 117
- 在线插件安装说明, 119
- Lightsail 部署, 121-124

# B

### 退避和重试过程

- 避免压垮服务, 169
- 指数退避而非简单重试, 142
    - 在线文章, 142
- 带抖动, 143, 185-186

### backoff Python 库, 143

- 关于, 183
- 自定义指标创建, 185-186

### ML 模型的批量推理, 243

### Beaulieu, Alan, 32, 52

### Beck, Howard, 196

### 《使用 Docker 容器化 Python 应用程序的最佳实践》（Snyk.io）, 125

### 《安全使用 API 密钥的最佳实践》（Google）, 170

### 大数据碗（NFL）, 179

### Blades, Trevor, 167

### Blobnr, 235, 242

### 在线书籍补充材料, xxii

### 书籍网页, xxiii

### Borgognoni, Kyle, 9

- 关于幻想橄榄球 API, 9

### Brail, Greg, 13

### Braun, Nathan, 196

### Bryant, Daniel, 21, 27

### 构建 API

- API 架构, 15-19
    - （另请参见 API 架构）
- 设计技巧, 5
- 生成式 AI 和 LLM 使用, 235-236
- 建立信任的文档, 77
    - （另请参见文档）
- 提供外部标识符, 5, 35
    - 标准化, 5, 35
- FastAPI, 56
    - CLI, 57
    - 创建 FastAPI 控制器, 64-70
    - FastAPI 类, 66
    - 用于异步调用的 HTTPX, 57
    - 安装 FastAPI, 59
    - main.py, 59, 64-70
    - ML API 的 main.py, 255-259
    - 用于数据验证的 Pydantic, 57
    - Pydantic 模式, 56, 59-63
    - 将 Pydantic 模式映射到端点, 61, 67-70
    - Python 文件, 59-70
    - 代码中包含 Redoc, 91
    - 用于库安装的 requirements.txt 文件, 59
    - schemas.py, 59-63
    - ML API 的 schemas.py, 255
    - schemas.py 成功响应定义, 90
    - 通过 Pydantic 进行序列化, 60, 68
    - 代码中包含 Swagger UI, 90
    - TestClient 类, 72
    - test_main.py, 59, 70-73
    - 创建简单 API 的教程, 75
    - Uvicorn Web 服务器, 58
    - FastAPI 版本 0, 57
- 健康检查
    - SWC 端点, 55
    - 启动 API, 74, 85
    - main.py, 67
    - ML API 的 main.py, 259
    - test_main.py, 72
- Kyle Borgognoni 关于幻想橄榄球 API, 9
- 启动你的 API, 73
    - 记录错误, 170
- ML API 开发, 259-262
- 应用程序端口 8000, 74, 85, 176
- 端口 8000 公开, 109, 176
- 在 Codespace 中运行, 176
- Swagger UI 呈现命令行语句, 89

### ML API 开发

- 关于, 243
- 业务需求和资源, 248
- 业务理解, 248
- 通过 POST 调用 API, 260
- CRISP-DM 流程, 247-262
- 数据准备, 248, 251
- 数据理解, 248, 249
- 部署, 248, 254-262
- 模型评估, 248, 254
- 安装新库, 247
- 启动 API, 259-262
- 模型保存为 ONNX, 253
- 模型训练, 253
- 建模, 248, 251-254
- player_acquisition_model.ipynb, 249
- player_training_data_full.csv, 249, 250
- 实时推理模型, 244
- 使用的软件, 246

### 扩展的作品集项目, 12, 76

### 作品集项目介绍, 6

### 选择 API 产品, 10-12

- 创建用户故事, 11
- 确定潜在用户, 10
- 评估的三个标准, 11
- 用户任务和痛点, 11

### SWC

- 关于, 6-9
- 需要 API, 9
- API 产品选择, 10-12
- 用于编码的 Python, 21
- REST 架构, 16
- 项目选择 REST, 18

### C

Chase, Harrison, 265

ChatGPT 调用 SWC API
- 账户设置, 286
    - ChatGPT 定价页面在线, 286
    - OpenAI 隐私门户, 286
- 应用程序架构, 285
- 与自定义 GPT 聊天, 296-298
- 创建自定义 GPT, 287-290
    - 检查 SWC 知识, 289
    - 配置, 288
- 创建 GPT 操作, 293
- GPT-4o 系统卡在线, 286
- LangGraph 对比, 295
- ChatGPT 的错误, 297
- 第三部分项目作品集扩展, 300
- 第三部分项目完成, 298
- 在 Codespace 中运行 SWC API, 291
- OAS 文件中添加服务器部分, 292
- 在 GPT 中测试 API, 295-296

与自定义 GPT 聊天, 296-298

与 LangGraph 代理聊天, 273-275
- API 密钥错误, 274
- 集成 SWC API, 282

分类机器学习模型, 244

客户端-服务器模型, 16

克隆 GitHub 仓库, 22

云, 105
- 云部署（参见部署到云）
- 主机选择, 107
    - 云提供商列表在线, 125

Codespaces (GitHub)
- 关于 Python 开发, 22
- 入门, 22-27

逗号分隔值 (CSV), 5
- 将数据加载到表中, 36
- SDK 批量下载数据, 148

将 Codespace 更改提交到 GitHub, 25-27
- 始终暂存所有更改并提交, 27
- .gitignore 文件, 25

容器镜像或 Docker 镜像, 113

容器运行时作为 Docker, 113

容器化, 173
- Docker, 113
    - （另请参阅 Docker 容器部署）
- Python 应用容器化文章在线, 125

LLM 的上下文, 239

上下文管理器, 145

《持续 API 管理，第 2 版》（Medjaoui, Wilde, Mitra, and Amundsen）, 13

Anthropic Build Plan 的成本, 268

ChatGPT 的成本, 286

AI 服务的每令牌成本, 235

CREATE TABLE (SQL)
- 创建数据库表, 32-34
- 主键, 34

安全处理凭证, 169
- Anthropic API 密钥, 269
- 最佳实践文章在线, 170

CrewAI, 238

CRISP-DM 流程, 247-262
- 关于, 247
- 业务理解, 248
- 通过 POST 调用 API, 260
- 数据准备, 248, 251
- 数据理解, 248, 249
    - player_training_data_full.csv, 249, 250
- 部署, 248, 254-262
    - 启动 API, 259-262
- 模型评估, 248, 254
- 建模, 248, 251-254
    - 将模型保存为 ONNX 格式, 253
    - 训练模型, 253

Crispin, Lisa, 173

crud.py 用于数据库访问, 45-49
- 关于, 39

.csv 格式（参见逗号分隔值 (CSV)）

Ctrl-C
- 在终端中停止 API, 101, 218, 292
- 停止 Docker 应用程序, 117

cURL, 89
- 在 Docker 中安装 Apache Airflow, 201
- Swagger UI 输出, 89

自定义指标, 179
- API 作为数据源, 180
    - Joey Greco 关于, 181
- 创建 Shark League Score, 182-195
    - 关于, 182
    - 创建 API 客户端文件, 185-186
    - 构建 Shark League Score, 195
    - 计算 League Balance Score, 192
    - 计算 League Juice Score, 193
    - 安装新库, 184
    - Jupyter Notebook 代码, 188-189
    - 创建 Jupyter Notebook, 186
    - 日志记录, 188
    - 在 Codespace 中运行 API, 176, 184
    - 使用的软件, 183
    - swc_simple_client.py 文件, 185, 188
    - 处理你的 API 数据, 189-191
- Leeger Python 库, 180

LangGraph 的循环图, 268

### D

DAG（有向无环图）, 199
- API 健康检查, 208, 212
- bulk_player_file_load.py, 206
- 编写共享函数, 209-211
- 创建第一个 DAG, 206-209
- recurring_player_api_insert_update_dag.py, 207
- 运行你的 DAG, 211
- shared_functions.py 文件, 209
- 任务, 200

数据获取
- API 作为数据源
    - AI, 233
    - 自定义指标, 180
- 数据管道数据源, 198
    - （另请参阅数据管道）
- 数据库（参见数据库创建和访问）
- Kyle Borgognoni 关于数据收集, 9
- 只读副本数据库, 20
- 网页爬虫, 9, 180

数据分析师, 3

数据分析
- 关于, 3
- 分析数据库
    - 创建, 204
    - 规划数据管道, 198
        - （另请参阅数据管道）
- 创建 Shark League Score, 182-195
    - 关于, 182
    - 创建 API 客户端文件, 185-186
    - 构建 Shark League Score, 195
    - 计算 League Balance Score, 192
    - 计算 League Juice Score, 193
    - 安装新库, 184
    - Jupyter Notebook 代码, 188-189
    - 创建 Jupyter Notebook, 186
    - 日志记录, 188
    - 在 Codespace 中运行 API, 176, 184
    - 使用的软件, 183
    - swc_simple_client.py 文件, 185, 188
    - 处理你的 API 数据, 189-191
- 自定义指标, 179
    - API 作为数据源, 180
    - 创建 Shark League Score, 182-195
    - Joey Greco 关于 API 和, 181
    - Leeger Python 库, 180
- 表格报告产品与可视化, 215

数据应用
- 关于, 215
- 关于 Streamlit, 215-216, 217
- 使用的软件, 216
    - 安装, 217
    - Streamlit, 216, 217
- 表格报告与可视化, 215
    - （另请参阅 Streamlit）

数据工程师, 3, 197

“数据格式战争结束了”（Doerrfield）, 92

数据管道, 3, 197
- 分析数据库
    - 创建, 204
- DAG 初始批量文件加载, 206
- Apache Airflow 编排, 199
    - 编写共享函数, 209-211
    - 配置 Airflow 连接, 205
    - 创建第一个 DAG, 206-209
    - 在 Codespaces 中安装, 200-204
    - 运行你的 DAG, 211
    - 调度变量, 213
- 在 Codespaces 中启动的 API, 176, 205
- 批量下载
    - API 功能, 5
    - 数据管道计划, 198
    - parquet 文件优势在线, 160
    - SDK 功能, 148-151
- 数据管道的数据源, 198
- 增量, 6
- 扩展项目作品集, 213
- last_changed_date 查询参数, 6
    - 用于它的日期对象, 66
    - 在表数据中启用, 35
- 规划, 198

《数据管道袖珍参考》（Densmore）, 197

《使用 Apache Airflow 的数据管道》（de Ruiter 和 Harensiak）, 199

数据科学家
- API 使用, 3
    - （另请参阅使用 API）
- 为他们构建 API（参见构建 API）
- CRISP-DM 流程, 247-262
- Python 最常用的语言, 131
- SDK 的重要性, 79
    - （另请参阅 SDK（软件开发工具包））
- 使用的工具, 4
- 信任你的 API 和数据, 77
    - （另请参阅文档）

数据传输对象 (DTO), 59

Pydantic 与 SQL-Alchemy 中的数据类型分配, 62

返回数据的数据类型一致性, 5

数据验证
- 输入和输出, 170
- 用于验证的 Pydantic, 57
    - SDK, 139, 146, 148

数据库创建和访问
- 通过 Python 访问数据, 37-52
    - 关于, 37
    - 为它创建 Python 文件, 39-49
    - crud.py, 39, 45-49
    - 数据库配置文件, 44
    - database.py, 39, 41, 44
    - models.py, 39-43
    - pytest 安装, 49
    - 查询函数, 45-49
    - models.py 中的 SQLAlchemy 类, 39-43
    - SQLAlchemy 安装, 37
    - 测试 SQLAlchemy 代码, 49-52
    - test_crud.py, 39, 49-52

### 分析数据库
- 创建，204
- DAG 初始批量文件加载，206
- gsis_id，204
- 规划数据管道，198
- 表已创建，204

### API 组件，19，29
- 实现软件，29-31
- 在线代码，29，58
- 创建 SQLite 数据库，32-37
  - 关于，32
  - 启用外键约束，36
  - gsis_id，33，34
  - 列出表，34
  - 加载数据，36
  - 表结构说明，35
  - 创建的表，32-34
- 数据管道计划，198
- 扩展投资组合项目，53
- pytest，31
  - 关于，30
  - fixtures，51
  - 安装，49
  - 测试 SQLAlchemy 代码，49-52
- SQLAlchemy，31
  - 关于，30
  - 在 models.py 中定义的类，39-43
  - 数据库配置文件，44
  - 数据类型，41，42
  - 在线文档，52
  - 外键关系，42
  - 安装，37
  - session 对象，44，66，68
- SQLite，30
  - 关于，30
  - 创建数据库，32-37
  - 退出应用程序，37
- 用于数据库访问的 database.py
  - 关于，39
  - 创建，44
  - 引用 models.py，41

### 数据集
- 批量下载功能，5
- 从 API 返回的数据符合要求，5，236
- 提供的外部标识符，5，35
  - 标准化，5，35
- 为 LLM 提供数据的 API 大小受限，235

### 数据类型
- SQLAlchemy，41，42
- 表结构说明，35

de Ruiter, Julian, 199

决策树，244

装饰器，67

DELETE HTTP 动词，168

增量，6，198

Densmore, James, 197

Apache Airflow 任务之间的依赖关系 (>>)，209

### 部署到云端
- 关于云，105
- AI 模型，254-262
  - 用于部署的 API，233
- AWS 部署，117-124
  - 关于，117
  - 创建账户，117
  - 安装 AWS CLI，119
  - 将 AWS CLI 连接到 AWS 账户，119
  - 将容器镜像推送到 Lightsail，119
  - 凭证验证，119
  - 使用的 Docker 容器，113，117
  - 创建 Lightsail 容器服务，117
  - 在线 Lightsail 容器服务插件说明，119
  - Lightsail 部署，121-124
- 优势，106
- ChatGPT 调用 SWC API，292
- 云主机选择，107
  - 在线云提供商列表，125
- 成本，106
- 部署管道，125
- Docker 容器，113-117
  - 关于，107，113
  - 在线命令速查表，113
  - 常用命令，113
  - 构建的容器镜像，116
  - 定义的容器镜像，113
  - 在本地运行的容器镜像，116
  - 容器运行时，113
  - Ctrl-C 停止应用程序，117
  - 创建的 Dockerfile，114
  - 定义的 Dockerfile，113，114
  - .dockerignore 文件，115
  - 在线术语表，113
  - 安装，114
  - 仓库，113
- GitHub Codespaces 部署，108
- 扩展第一部分投资组合项目，125
- 更新 README.md 中的 API URL，125
- Render 部署，109-113
  - 关于 Render，107，109
  - 自动部署对 API 的更改，112
  - 创建账户，110
  - 在线部署说明，109
  - 健康检查消息，112
  - 新建 Web 服务，110-112
  - 故障排除，112
  - Uvicorn 运行 API，111
- 安全性，106
- Streamlit Community Cloud，228

为数据科学家设计 API，5
- 生成式 AI 和 LLM 使用，235-236

Designing Machine Learning Systems (Huyen)，263

Designing Web APIs (Jin, Sahni, and Shevat)，77，103

“Developer Experience: The Metrics That Matter Most” (Moesif)，103

有向无环图（参见 DAGs (directed acyclic graphs)）

LangGraph 的有向循环图，268

### docker 命令
- docker --version，113
- docker build -t，113，116
- docker compose up airflow-init，203
- docker images，113，116
- docker run，113，116

### Docker 容器部署，113-117
- 关于，107，113
- Docker 中的 Apache Airflow，201
  - 在线说明，201
- 常用命令，113
  - 在线速查表，113
- 构建的容器镜像，116
- 在本地运行的容器镜像，116
  - Ctrl-C 停止，117
- .dockerignore 文件，115
- 安装，114
- 术语
  - 容器镜像，113
  - 容器运行时，113
  - Dockerfile，113，114
  - 在线术语表，113
  - 仓库，113
- 获取更多信息的网站，125

Docker Hub，201

docker-compose.override.yaml 文件，202

docker-compose.yaml 文件，201

### 文档
- API 内置文档，83-92
  - Redoc，91
  - Swagger UI，85-90
- API 文档
  - 关于，77
  - 核心功能，78
  - 数据质量信息，78
  - 额外功能，79
  - 机器学习模型，262
  - 更新的 README.md，101，125
  - 未记录 API 的提示，103
  - 通过文档建立信任，77
- API 文档示例
  - MyFantasyLeague，81
  - Sleeper 应用，80
  - Yahoo! Fantasy Football，83
- 交互式文档，79
  - FastAPI 交互式文档，57
  - ML API，260
  - MyFantasyLeague API 文档，81
  - 沙盒环境与之对比，82
  - Swagger UI，85-90
- 机器学习模型，262
  - 模型提供商提供的模型和系统卡片，267
  - 模型卡片，263
  - 系统卡片，263
- readme.md（参见 readme.md 文件）
- SDK，151-153
- API 设计的用户故事，11

Doerrfield, Bill，92
- 关于 AI 和 API 的重叠，234

### 下载数据
- 批量下载，5
- 数据管道，198
  - （另请参阅数据管道）
- 增量，6

DTO（参见数据传输对象 (DTOs)）

E

Eager, Eric A.，196

EDA（探索性数据分析），3

边（Airflow），199

边（LangGraph），268
- 有向循环图，268
- 显示其图像，273

ELT（提取、加载、转换），197

### API 端点，18
- 通过 FastAPI StaticFiles 进行批量下载，148
- 通过 Swagger UI 检查云部署，112
- 通过 Pydantic 进行数据验证，57
- 端点文档，78
  - Redoc，91
  - Swagger UI，85
- 确保 AI 正确使用 API，236
- 生成式 AI 调用 API
  - 智能体应用程序，234
  - 设计提示，236
  - 用于分析问题的单独端点，48
  - 用于汇总统计的单独端点，236
- GPT 限制在子集内，295
- GraphQL API，166
- 将模式映射到端点，61，67-70
- OAS 文件修改
  - 添加有关端点的详细信息，97
  - 用于分类的标签，97
- 第二部分版本的 API，185
- crud.py 中的查询，48
- REST API，18，165
- 支持每个端点的 SDK，157，160
- SWC Fantasy Football API，55

用于 SWC API 工具包的 .env 文件，275

Erickson, Richard A.，196

API 中记录的错误，170

ETL（提取、转换、加载），197

评估机器学习模型，254
- 关于，244
- 在线信息，254

作为 AI 的专家系统，237

探索性数据分析 (EDA)，3

指数退避代替重试
- 在线文章，142
- 带抖动，143

指数退避代替简单重试，142

提供的外部标识符，5，35
- 标准化，5，35

通过 pip 和 import 引入的外部库，38，41

提取、加载、转换 (ELT)，197

提取、转换、加载 (ETL)，197

# F

FAAB（自由球员收购预算），248

### 梦幻橄榄球
- 关于，xx，8
- 网站 API，8
  - Kyle Borgognoni 的观点，9
- 梦幻经理，xx，8
  - 建议网站，8
- 梦幻联盟网站主机，8
  - 提供的 API，9
- nflverse 数据和 R 包，4
- SWC 介绍，6-9
  - （另请参阅 SportsWorldCentral (SWC)）

Fantasy Footballers Dynasty Podcast (Borgognoni)，9

The Fantasy Footballers 网站，8
- 主编 Kyle Borgognoni 访谈，9

Fantasy Premier League 网站，8

fantasycoding.com 用于数据分析，196

FantasyPros 网站，8

### FastAPI，56
- CLI，57
  - fastapi dev，84
  - fastapi run，73，156，176，259，275，291
  - 第二部分 SWC API 本地运行，176
  - 改用 Uvicorn，111
- 在线文档，75
- FastAPI 类，66
- 创建的 FastAPI 控制器，64-70
- 健康检查
  - SWC 端点，55
  - 启动 API，74，85
  - main.py，67
  - ML API 的 main.py，259
  - test_main.py，72
- 用于异步调用的 HTTPX，57
- 安装，59
- 启动你的 API，73
  - 本地运行，176
  - Swagger UI 显示命令行语句，89
- ML API 开发，254，257
- 通过 Pydantic 生成的 OAS 文件，57，92
- 扩展投资组合项目的 OAS 文件，95-101
  - 添加有关端点的详细信息，97
  - 向 info 对象添加详细信息，96
  - 添加参数描述，98
  - API 回归测试，100

tags added to categorize paths, 97
在 Swagger UI 中查看更改, 99-100
Pydantic 用于数据验证, 57
Pydantic 模式, 56
创建, 59
映射到端点, 61, 67-70
Python 文件, 59-70
main.py, 59, 64-70
用于 ML API 的 main.py, 255-259
schemas.py, 59-63
用于 ML API 的 schemas.py, 255
schemas.py 成功响应定义, 90
test_main.py, 59, 70-73
代码中包含 Redoc, 91
用于库安装的 requirements.txt 文件, 59
通过 Pydantic 进行序列化, 60, 68
StaticFiles 用于批量下载, 148
代码中包含 Swagger UI, 90
测试你的 API, 70-73
TestClient 类, 72
故障排除, 75
教程创建简单 API, 75
Uvicorn Web 服务器, 58
FastAPI 版本 0, 57
FastAPI 技巧 (Tylesinski) 在线, 75
FastAPI：现代 Python Web 开发 (Lubanovic), 75
文档中的反馈机制, 79
响应反馈的重要性, 78
Fern, 131
Fielding, Roy, 16
拟合模型, 253
fit() 方法, 253
橄榄球（参见梦幻橄榄球）
《使用 Python 和 R 进行橄榄球分析》（作者：Erik A. Eager 和 Richard A. Erickson）, 196
FOREIGN KEY (SQL), 35
具有两个外键的关联表, 36
多对多关系, 36
启用外键约束, 36
SQLAlchemy 中的外键关系, 42
Fork GitHub 仓库, 22
克隆仓库与之对比, 22
自由球员收购预算 (FAAB), 248
函数调用模型, 265
LangChain 聊天模型列表在线, 266
SWC 网站的未来状态架构, 20
实现 API 组件的软件, 29

# G

生成式 AI
关于, 238
AI 代理, 238
（另见 AI 中的代理）
API 设计技巧, 236
调用 API 的应用, 233
Arazzo 规范, 93
LLM 建议的人工审批, 235
用于分析问题的独立端点, 48
用于汇总统计的独立端点, 236
George, Nathan, 263
Géron, Aurélien, 263
GET HTTP 动词, 165, 168
调用 SWC API, 55, 64
GitHub
关于, 21
创建账户, 22
书籍补充材料, xxii
克隆仓库
克隆第一部分, 22
克隆第二部分, 174
克隆第三部分, 240
启动你的第一部分 Codespace, 23, 24
启动你的第二部分 Codespace, 175
启动你的第三部分 Codespace, 241
Codespaces
关于 Python 开发, 22
Apache Airflow 安装, 200-204
关闭自动删除, 24, 175
云主机, 108
提交频率, 25
将更改提交到 GitHub, 25-27
入门, 22-27
Jupyter Notebooks, 183
启动你的 API, 74
将你的 API 启动到端口 8000, 74, 85, 176, 291
将你的 API 启动到端口 8000 并公开, 109, 176, 291
将你的 API 启动到在 Codespace 中运行, 176, 184, 275, 291
启动你的 Codespace, 23, 24, 175, 241
机器类型设置, 201
开源库版本测试, 38
概览 URL, 24
Python 版本检查, 24
重命名你的 Codespace, 23, 175
添加的密钥, 269
本地运行 SWC API, 176, 184, 291
终端窗口, 24
终端窗口 Ctrl-C 停止 API, 101, 218, 292
用于创建 Jupyter Notebook 的终端窗口, 186, 270
终端窗口提示符被截断, 32, 175, 241
终端窗口本地运行 SWC API, 176, 184, 275, 291
浏览, 24
URL, 24, 174, 240
Fork 与克隆仓库对比, 22
nflverse 数据和 R 包, 4
准备分享的第一部分项目, 158-160
创建新分支, 158
移动文件, 159
更新 README.md, 160
准备分享的第二部分项目, 228
创建新分支, 228
移动文件, 228
更新 README.md, 229
准备分享的第三部分项目
创建新分支, 299
移动文件, 299
更新 readme.md, 300
pip3, 132
作品集项目, xviii, 22
README.md 文件, 25
修改, 25
Render 新 Web 服务, 110-112
SDK 批量下载, 148-151
StatsBomb 仓库, 129
版本控制, 173
.gitignore 文件, 25
shark_notebook.log 文件, 188
Goitia, Francisco, 130, 132
Google
代理白皮书, 284
关于 API 密钥安全的文章, 170
Gough, James, 21, 27
GPT 限制的解决方法在线, 242
GPT-4o (OpenAI)
系统卡在线, 286
模型风险, 286
用于第三部分作品集项目, 285
梯度提升, 244
GradientBoostingRegressor 算法, 246, 250, 252
GraphQL（图查询语言）API, 17, 166
REST 与之对比, 166
Greco, Joey, xx, 103, 128, 132, 146
API 和自定义指标, 181
Leeger Python 库, 180
Gregory, Janet, 173
gRPC API, 17, 167
大语言模型与之, 17
协议缓冲区数据格式, 167
Python 快速入门指南在线, 167
gsis_id
分析数据库, 204
创建 SQLite 数据库, 33, 34
models.py, 39, 41
schemas.py, 60, 62
Streamlit 球队名单页面, 223
Streamlit 球队统计页面连接 nfl_data_py 库, 225

# H

Halabuza, Kade, 242
《使用 Scikit-Learn、Keras 和 Tensorflow 进行机器学习实战》（Géron）, 263
Harensak, Bas, 199
Hayes, Adam, 196
健康检查
AWS 部署, 124
ChatGPT 调用 SWC API, 291, 296, 298
检查对 API 更改的自动部署, 112
验证 API 状态的 DAG, 208, 212
SWC 的端点, 55
SWC 工具包的 HealthCheckTool, 277
启动 API, 74, 85, 177, 291
公共端口, 109, 176, 291
main.py, 67
用于 ML API 的 main.py, 259
更新的 README.md, 101
Render 云部署, 112
具有最小功能的 SDK, 134
具有强大功能的 SDK, 146
test_main.py, 72
Higginbotham, James, 103
《Python 漫游指南》在线, 160
梦幻联盟网站的主机, 8
提供的 API, 9
“如何构建一流的 Python SDK”（Speakeasy）, 160
HTTP
基础, 167
标准文档在线, 169
状态码, 168
200 作为成功响应, 72, 87, 91, 168, 222
404 作为未找到, 69, 168
422 作为无法处理的内容, 88, 91
更多状态码在线, 169
使用标准码的 RESTful API, 69
状态码表, 168
动词, 168
指定装饰器, 67
GraphQL 与 REST API 对比, 166
Python, 166
REST API, 16, 165, 166, 168
REST API 和端点, 18, 165
Web 浏览器发送, 166
HttpOperator (Apache Airflow), 200, 208
httpx Python 库
关于, 56, 57, 183
异步调用, 57, 183
来自 call_api 函数的异常, 143, 146
httpx.Client
通过其进行 API 调用, 144, 146
上下文管理器, 145, 185-186
文档在线, 146
设置基础 URL 以调用健康检查, 135
httpx.get() 方法, 150, 166
用于 GraphQL 的 httpx.post() 方法, 166
httpx.Response
错误代码和消息, 186
httpx.Response.json() 提取数据, 189, 222
从 call_api_endpoint() 返回的对象, 189
安装, 59
SDK 核心库, 135
LLM 建议的人工审批, 235
Huyen, Chip, 263

标识符（参见提供的外部标识符）
IDEO 以人为中心的设计指南, 13
import 语句 (Python), 41
函数与整个库对比, 44
放置在文件顶部, 41, 188, 272
从 PyPI 仓库调用 API 的 SDK, 171
推理端点, 172
来自 ML 模型的推理, 243
批量推理, 243
示例, 245
实时推理, 243
交互式计算, 183
交互式文档, 79
FastAPI 交互式文档, 57
ML API, 260
MyFantasyLeague API 文档, 81
沙盒环境与之对比, 82
Swagger UI, 85-90
《Python 入门，第 3 版》（Lubanovic）, xix
.ipynb 文件扩展名, 183
langgraph_notebook.ipynb, 271, 280
langgraph_notebook_with_toolkit.ipynb 文件, 280
player_acquisition_model.ipynb, 249
shark_league_notebook.ipynb, 186
“是数据还是天赋？剖析 NBA 数据浪潮中的事实与虚构”（Beck）, 196
“你的 API 准备好迎接 AI 了吗？我们的指南和最佳实践”（Blob）, 235, 242

# J

Jacobson, Daniel, 13
Jin, Brenda, 77, 103
JSON
返回的 API 数据, 5
通过 Pydantic 进行 FastAPI 序列化, 60, 68
httpx.get() 方法返回的数据, 166
用于 GraphQL 数据的 httpx.post() 方法返回, 167
JSON Schema, 57
openapi.json 文件, 60
查看, 93
Jupyter Notebooks, 183
关于, 183
更多信息网站, 183
添加代码
LangGraph 代理, 271-273
调用 SWC API 的 LangGraph 代理, 280-282
Shark League Score 自定义指标, 188-189
创建 Jupyter Notebook
LangGraph 代理, 270
Shark League Score 自定义指标, 186
从上到下执行, 188
import 语句放置在顶部, 188, 272
日志记录, 188
CRISP-DM 过程, 250
LangGraph 代理, 272
shark_notebook.log, 188
ML API 开发, 249
player_acquisition_model.ipynb, 249
API 密钥错误, 274
包含 SWC API, 282
创建代理, 268-273
调用 SWC API 的代理, 280-282
Anthropic 账户, 268
创建的 Anthropic API 密钥, 269
用于 Anthropic API 密钥的 Codespace 密钥, 269
配置代理和模型, 272
安装新库, 270
Jupyter Notebook 代码, 271-273
创建的 Jupyter Notebook, 270
LangChain 可运行对象, 273
术语, 268
可视化图, 273, 282
文档在线, 283
langgraph_notebook.ipynb, 271, 280
langgraph_notebook_with_toolkit.ipynb 文件, 280
大语言模型（参见 LLMs（大语言模型））
last_changed_date 查询参数, 6
用于它的日期对象, 66
在表数据中启用, 35
LaunchAny API 最小可行门户 (MVP) 模板, 103
启动你的 API, 73
记录的错误, 170
ML API 开发, 259-262
应用程序端口 8000, 74, 85, 176, 291
公开, 109, 176, 291
在 Codespace 中运行, 176, 184, 275, 291
Swagger UI 呈现命令行语句, 89
League Balance Score 计算, 192
《学习 SQL，第 3 版》（Beaulieu）, 32, 52
Leeger 应用 (Greco), 103, 181
用于自定义指标的 Leeger Python 库, 180
通过 pip 和 import 使用库, 38, 41
库版本测试, 38
Lightsail 容器服务（参见 AWS 部署）
Linacre, Robin, 148, 160
列表推导式 (Python), 148
LlamaIndex, 238
LLMs（大语言模型）
关于, 238

# K

KenPom 排名, 180
Kilcommins, Frank, 233
AI 模型的知识差距, 290
检索增强生成帮助克服, 233

# L

lambda 命令 (Python), 192
LangChain
关于, 238, 265, 266
代理遗留方法, 268
（另见 LangGraph）
代理应用术语, 265
通过其调用 AI 的 API, 266
聊天模型列表在线, 266, 283
文档在线, 283
来自 LangGraph 的可运行对象, 273
生态系统中的软件, 266
用于 SWC API 的工具包, 275-279
调用 SWC API 的代理, 280-282
创建 LangChain 工具包, 276-279
.env 文件, 275
安装 swcpy SDK, 276
本地运行 SWC API, 275
工具包, 276
创建工具文档在线, 276
LangGraph
关于, 238, 265, 266, 268
通过其调用 API 的 AI, 280-282
ChatGPT 与之对比, 295
与 LangGraph 代理聊天, 273-275

# M

机器学习 (ML)

概述，243

术语，244

关于人工智能，237

关于模型训练与部署，4

API 开发

概述，243

业务需求与资源，248

业务理解，248

通过 POST 调用 API，260

CRISP-DM 流程，247-262

数据准备，248，251

数据理解，248，249

部署，248，254-262

文档，262

模型评估，248，254

扩展组合项目，263

安装新库，247

模型保存为 ONNX 格式，253

模型训练，253

建模，248，251-254

player_acquisition_model.ipynb，249

player_training_data_full.csv，249，250

实时推理模型，244

使用的软件，246

评估模型

概述，244

在线信息，254

机器学习模型的推理，243

批量推理，243

示例，245

实时推理，243

大语言模型与 gRPC API，17

组合项目介绍，240

训练模型，244

监督学习，244

机器学习工程师，4

main.py，64-70

概述，59

FastAPI 类，66

健康检查，67

ML API，259

启动你的 API，73

ML API，259-262

ML API 的 main.py，255-259

启动，259-262

OAS 文件项目扩展，95-101

添加了端点的详细信息，97

向 info 对象添加了详细信息，96

添加了参数描述，98

对你的 API 进行回归测试，100

添加了标签以对路径进行分类，97

在线更新的 main.py，100

在 Swagger UI 中查看更改，99-100

向 OAS 文件添加了 servers 部分，292

“在 Airflow 中管理任务和任务组依赖关系”（Astronomer），209

多对多关系，36，42

Markan, Zan，128，131

markdown，25

在线 Markdown 格式指南，196

《精通 API 架构》（Gough, Bryant, and Auburn），21，27

McDougall, Steve，27

McKinney, Wes，196

MCP（模型上下文协议），239

Medjaoui, Mehdi，13

Mitra, Ronnie，13

ML（参见机器学习 (ML)）

模型作为术语，39

- SQLAlchemy 和 Pydantic 中的类作为模型，60
- LangChain 中的模型，266
  - 模型族，266

用于文档的模型卡片，263

- 在线信息，263
- 模型提供商提供，267

模型上下文协议 (MCP)，239

按 CRISP-DM 流程建模，248，251-254

- 将模型保存为 ONNX 格式，253
- 训练模型，253

用于数据库访问的 models.py，39-43

概述，39

Moesif 博客，103

Morse, Steven，103

MyFantasyLeague API 文档，81

- 服务条款，169

使用 predict() 方法，257

将模型保存为 ONNX 格式，253

开源库版本，38

OpenAI（参见调用 SWC API 的 ChatGPT）

OpenAPI 规范 (OAS) 文件

- Arazzo 规范
  - API 调用序列，93，236
  - 与 OpenAI 配合使用，237
- 为生成式 AI 和大语言模型定制，236
- 解释，92-95
- FastAPI 通过 Pydantic 生成，57，92
- 在线 OpenAPI 指南，103
- 文档中的 OAS 文件，78
- openapi.json 文件，60，90，92
  - 操作标识符，95
  - 查看，92-95
- openapi.tools 列出使用它的工具，92
- 第一部分组合项目扩展，95-101
  - 添加了端点的详细信息，97
  - 向 info 对象添加了详细信息，96
  - 添加了参数描述，98
  - 对你的 API 进行回归测试，100
  - 添加了标签以对路径进行分类，97
  - 在 Swagger UI 中查看更改，99-100
- Redoc 内容，91
- 添加了 servers 部分，292
- 在线规范，16，92
- Swagger UI 内容，90，95

openapi.json 文件，60，90，92

- 操作标识符，95
- 查看，92-95

openapi.tools 网站，92

OpenTelemetry，239

Apache Airflow 的操作员，200

使用 Apache Airflow 编排数据管道，199

- （另请参阅 Apache Airflow）

ORM（参见对象关系映射 (ORM)）

OWASP 关于 SQL 注入的在线文章，31

# N

Nelson, Catherine，173

作者的通讯订阅链接，xxi

nflverse 开源库，4，217

- nfl_data_py 数据库，216
  - 用于连接 Streamlit 统计页面的 gsis_id，225

nfl_data_py NFL 数据库，216

节点 (Airflow)，199

节点 (LangGraph)，268

- 代理节点，273
- 有向循环图，268
- 显示其图像，273

Nordic APIs 社区，234

- NordicAPIs.com 博客，103

# O

文档中的 OAS 文件，78

- （另请参阅 OpenAPI 规范 (OAS)）

对象关系映射 (ORM)，37

- SQLAlchemy，31

通过 OpenTelemetry 实现 AI 的可观测性，239

开放神经网络交换 (ONNX)，246

- ONNX 运行时，246
  - main.py，256，258
  - ML API 开发，254

# P

pandas 库，183

- 创始人关于数据整理的书籍，196
- DataFrame 存储数据，189-191
  - DataFrame.from_dict() 方法，222
  - 过滤数据，223
  - 将 DataFrame 合并为单个，193，226
  - Streamlit DataFrame() 用于显示，223
- groupby 语句，226
- json_normalize() 函数，223
- pandas.merge() 函数用于连接 DataFrame，193，226

SQL 中的参数化语句，31

Parquet（参见 Apache Parquet）

.parquet 格式（参见 Apache Parquet）

语义化版本控制的补丁版本

- 开源库版本，38

路径参数，69

使用大语言模型的系统权限，235

pip3 包管理器

- 创建的 Dockerfile，115
- 安装外部库，38，41
- 用于打包和安装的 pyproject.toml，133-136
- requirements.txt 文件，37
  - （另请参阅 pip 的 requirements.txt 文件）
- SDK 安装，132，135

管道（参见数据管道）

player_acquisition_model.ipynb 文件，249

player_training_data_full.csv 文件，249，250

关于梦幻橄榄球的播客（Borgognoni），9

应用程序端口 8000，74，85，176，291

- 设为公开，109，176，291

作为组合项目的开发者门户，103

组合项目

概述，xviii

作者联系信息，xix

梦幻橄榄球，xx

使用本书，xix

AI 项目介绍，240

扩展组合项目，263

分析项目介绍，174

构建 API

- API 的组成部分，55
- 扩展组合项目，12，76
- 介绍，6

ChatGPT 项目扩展，300

从前面的章节复制文件

- 从第 3 章，58
- 从第 4 章，84
- 从第 5 章，108

数据管道项目扩展，213

数据库组合项目扩展，53

部署项目扩展，125

GitHub 用途，22

使用 Codespace 入门，22-27

机器学习项目介绍，240

OAS 文件项目扩展，95-101，103

- 添加了端点的详细信息，97
- 向 info 对象添加了详细信息，96
- 添加了参数描述，98
- 对你的 API 进行回归测试，100
- 添加了标签以对路径进行分类，97
- 在 Swagger UI 中查看更改，99-100

第一部分项目介绍，6

第一部分项目准备分享，158-160

第二部分项目介绍，174

第二部分项目准备分享，228

第三部分项目介绍，240

用于编码的 Python，21

SDK

- 扩展组合项目，160
- 展示技能的最小版本，136

Streamlit 项目扩展，229

POST HTTP 动词，165，168

- 调用 ML API，260

文档中的 Postman 集合，79

《使用 Python 的实用数据科学》（George），263

务实的 REST，16

SQL 中的预处理语句，31

主键，34

- SQLAlchemy，42

《Web API 设计原则》（Higginbotham），103

项目（参见组合项目）

协议缓冲区数据格式，167

发布

- 第一部分项目准备分享，158-160
- 第二部分项目准备分享，228
- 在 PyPI 测试仓库上发布 SDK，170
  - 扩展组合项目，160
  - 在 PyPI 测试仓库上发布 SDK，170

PUT HTTP 动词，168

Pydantic，57

- 概述，56，266
- 数据传输对象，59
- 使用冒号分配类元素的数据类型，62
- 数据验证，57
- SDK，139，146，148
- 在线文档，75
- 创始人 Samuel Colvin，239
- 安装，59
- ML API 开发，254

# O

在 FastAPI 中生成的 OAS 文件，57，92
模式，56
创建，59-63
ML API 开发，255

PydanticAI
Python 支持，238
Samuel Colvin 谈智能体与智能体框架，239

Pymfl，132

PyPI 测试仓库
发布 SDK，170
扩展作品集项目，160
SDK 的来源，170
使用 SDK 调用 API 的代码，170

pyproject.toml 文件，132，150

pytest，31
关于，30，172
夹具，51
在线良好集成实践，153
安装，49
终端中的日志消息，144
API 回归测试，100
测试 main.py 代码，70-73
测试 SDK，153-157
测试 SQLAlchemy 代码，49-52

Python
关于，21
编写 Pythonic 代码的建议，160
API 文件，59-70
启动你的 API，73
在 Codespace 中启动你的 API 运行，176，184，275，291
main.py，59，64-70
（另见 main.py）
ML API 的 main.py，255-259
schemas.py，59-63
（另见 schemas.py）
ML API 的 schemas.py，255
schemas.py 成功响应定义，90
swc_simple_client.py，185，188
通过 Streamlit 的 swc_simple_client.py，222
test_main.py，59，70-73

学习 Python 的书籍，xix

容器化最佳实践在线，125

通过 Python 对象实现上下文管理器，145

DAG
bulk_player_file_load.py，206
recurring_player_api_insert_update_dag.py，207
shared_functions.py，209

数据库访问文件，39-49
关于，39
crud.py，39，45-49
数据库配置文件，44
database.py，39，41，44
models.py，39-43
pytest 安装，49
查询函数，45-49
测试 SQLAlchemy 代码，49-52
test_crud.py，39，49-52

装饰器，67

GitHub Codespaces
关于 Python 开发，22
入门，22-27

HTTP 动词，166

import 语句，41
函数与整个库，44
放置在文件顶部，41，188，272
从 PyPI 仓库调用 API 的 SDK，171

JSON 数据格式，5

lambda 命令，192

项目使用的语言，21
Python 版本，21

Python 增强提案，134

SDK，5
API 产品策略，129
提供 SDK 的好处，128-130
OpenAPI Python Client，131
Python Package Index，132
数据科学家使用的 Python，131
swcpy SDK（另见 SDK（软件开发工具包）；swcpy SDK）

Streamlit 文件
page1.py，223
page2.py，224
streamlit_football_app.py，219

工具包文件 swc_toolkit.py，276，277，278

项目使用的版本，21
检查 Codespace 版本，24

Python 增强提案（PEPs），134

《Python for Data Analysis》（McKinney），196

PythonOperator（Apache Airflow），200，209

# Q

查询参数
FastAPI 通过 main.py 在 URL 中包含，68
路径参数，69
最后更改日期，6
用于日期的对象，66
在表数据中启用，35
通过 Python 查询数据库，37-52
关于，37
为此创建 Python 文件，39-49
crud.py，39，45-49
数据库配置文件，44
database.py，39，41，44
models.py，39-43
pytest 安装，49
查询函数，45-49
models.py 中的 SQLAlchemy 类，39-43
SQLAlchemy 安装，37
测试 SQLAlchemy 代码，49-52
test_crud.py，39，49-52
在线“敏捷测试快速工具”，173

Render
自动部署 API 变更，112
创建账户，110
在线部署说明，109
健康检查消息，112
新建 Web 服务，110-112
故障排除，112
Docker 镜像仓库，113
仅支持同步调用的 requests 库，57，183
用于 pip 的 requirements.txt 文件，37
关于，39
创建的 Dockerfile，115
安装 LangChain，LangGraph，270
安装 ML API 开发库，247
安装 Pydantic，FastAPI，Uvicorn，HTTPX，59
安装 Streamlit 和 nfl_data_py，217
开源库版本测试，38
第二部分在本地运行 SWC API，176
pytest 安装，49
Render 部署，111
Shark League Score 新库，184
SWC API 工具包库，275
在线资源
梦幻经理建议网站，8
Anthropic
API 密钥页面，269
Building Effective Agents，283
Apache Airflow
术语表，199
Operators and Hooks Reference，200
在 Docker 中运行，201
任务依赖文档，209
Apache Parquet
批量下载的 parquet 文件优势，160
项目页面，149
AWS Lightsail 容器服务插件说明，119
书籍补充材料，xxii
书籍技术问题或故障，xxii
书籍网页，xxiii
章节代码
第 3 章完整代码，29，58
第 4 章完整代码，84
第 5 章完整代码，100，108
第 6 章完整代码，132
第 7 章完整代码，158
第 9 章完整代码，218
第 10 章完整代码，206
第一部分代码，22
第二部分代码，174
第三部分代码，240
云提供商列表，125
Docker
命令速查表，113
Docker Hub，201
术语表，113
安装文件，114
运行 Apache Airflow，201
更多信息网站，125
指数退避文章，142
Fantasy Premier League 网站，8
fantasycoding.com 数据分析，196
FastAPI
文档，75
FastAPI Tips（Trylesinski），75
创建简单 API 的教程，75
GitHub Codespaces
概述，24
添加的密钥，269
Google 关于 API 密钥安全的文章，170
GradientBoostingRegressor 算法，252
gRPC Python 快速入门指南，167
HTTP 标准文档，169
httpx.Client 文档，146
IDEO 以人为中心的设计领域指南，13
Jupyter Notebooks 网站，183
LangChain
聊天模型列表，266，283
创建工具文档，276
文档，283
LangGraph 文档，283
Leeger 自定义指标 Python 库，180
Markdown 格式指南，196
模型卡片信息，263
模型评估信息，254
作者通讯，xxi
nflverse 开源库，4，217
NordicAPIs.com 博客，103
OpenAI
ChatGPT 定价页面，286
GPT-4o 系统卡，286
主页，286
隐私门户，286
OpenAPI 规范，92
OpenAPI 指南，103
openapi.tools，92
梦幻橄榄球播客（Borgognoni），9
Pydantic 文档，75
pytest 良好集成实践，153
Python
容器化最佳实践，125
The Hitchhiker's Guide to Python，160
日志级别文档，144
Render 部署说明，109
REST 文章，27
SDKs.io，160
SportsWorldCentral 网站，7
OWASP SQL 注入文章，31
SQLAlchemy
数据类型，41
文档，52
Streamlit
命令速查表，230
部署到 Community Cloud，228
部署教程，228
文档，229
Swagger UI 安装说明，103
卡片描述，263
测试四象限文章，173
Uvicorn 文档，75

# R

R（编程语言），131
RAG（检索增强生成），233
Ramírez Montaño, Sebastián，57
只读副本数据库，20
readme.md 文件
GitHub 仓库，25
修改，25
为 AI 项目更新，300
README.md 文件
SDK，151-153
为内置文档更新，101
用 API URL 更新，125
ML 模型的实时推理，243
recurring_player_api_insert_update_dag.py，207
通过 Airflow 调度变量更新，213
Redoc（Redocly），91
回归 ML 模型，244
GradientBoostingRegressor 算法，246，250，252
回归测试，38
开源库版本测试，38
你的 API，100
Render 部署，109-113
关于 Render，107，109

# S

Sahni, Saurabh，77，103

文档中的示例程序代码，79

API 的沙箱环境，79
交互式文档与之对比，82

schemas.py，59-63
关于，59
将模式映射到端点，61
main.py 定义端点，67-70
ML API 的 schemas.py，255
成功响应定义，90

Schroeder, Peter，242

scikit-learn，246
实践学习书籍，263
GradientBoostingRegressor 算法，252

SDK（软件开发工具包）
关于，127，128
API 设计提示，5
用于生成式 AI 和 LLMs，236
自动生成服务，131
提供 SDK 的好处，128-130
API 产品策略，129
构建最小 SDK，132-136
构建块技能，136
一致且可预测，134-136
易于安装，132，135
pyproject.toml 文件，132
Python Package Index，132
swc_client.py 文件，134
构建健壮且功能丰富的 SDK，136-158
批量下载支持，148-151
配置类，137
数据验证，139，146，148
默认值，137-139
文档编写，151-153
指数退避而非重试，142
带抖动的指数退避，143
隐藏复杂细节，146
日志记录，144-146
pyproject.toml 文件，150
丰富功能，139-144
支持每个 API 任务，157
swc_client.py 文件，140，144，149
swc_config.py 文件，137
测试，153-157
test_swcpy.py，153-157
文档组件，79
Francisco Goitia 谈实现，130
语言选择
OpenAPI Python Client，131
选择语言，131
Python 最常用，131
Python Package Index，132
StatsBomb 使用 R 和 Python，131
生成多种语言 SDK 的工具，131
Leeger 应用 Python SDK，181
扩展的作品集项目，160
在 PyPI 测试仓库发布，160，170
发布的源代码，144
SWC API 工具包
创建 LangChain 工具包，276-279
安装 swcpy SDK，276
swcpy SDK 中的多个函数和端点，277
有 SDK 时使用，170
PyPI 包仓库作为来源，170
Zan Markan 谈基础，128

SDKs.io
遵循规范的惯用 SDK，134
信息来源，160
发布者 APIMatic，131，160

添加到 Codespace 的密钥，269

安全
Anthropic API 密钥，269
部署到云端，106
具有 LLMs 的系统权限，235
轮换凭证，269

语义化版本控制
FastAPI 的版本 0，57
你的 API 的版本 0，55，97

关注点分离（SoC），170

Pydantic 对 Python 对象的序列化，60，68

服务级别协议（SLAs），172

SQLAlchemy 的会话对象，44，66，68

shared_functions.py 文件，209

Shark League Score 自定义指标，182-195
关于，182
创建的 API 客户端文件，185-186
构建 Shark League Score，195
计算 League Balance Score，192
计算 League Juice Score，193
安装新库，184
创建的 Jupyter Notebook，186

# U

# V

- 解包运算符（Python），148
- 更新插入，209
- API 的 URL
    - ChatGPT 调用 SWC API，292
    - httpx.Client 设置基础 URL，135
- 数据验证（参见数据验证）
- Vercel AI SDK，238
- 版本控制，173
- 项目使用的 Python 版本，21
    - 检查 Codespace 版本，24
- 开源库的版本，38
- 可视化分析产品，215
    - （另见 LangGraph；Streamlit）
- VS Code 简易浏览器，221

- 添加代码，188-189
    - 日志记录，188
    - 在 Codespace 中运行 API，176，184
    - 使用的软件，183
    - swc_simple_client.py 文件，185，188
    - 处理你的 API 数据，189-191
- shark_notebook.log 文件，188
- Shevat, Amir，77，103
- sklearn-onnx 库，246
- SLA（服务级别协议），172
- Sleeper
    - API 文档，80
    - 开源 SDK，128
- Snyk.io 关于 Python 容器化最佳实践的文章，125
- 软件开发工具包（参见 SDK（软件开发工具包））
- 《数据科学家的软件工程》（Nelson），173
- Speakeasy，129，131，132
    - 在线文章“如何构建一流的 Python SDK”，160
    - OpenAPI 指南，103
- SportsWorldCentral (SWC)
    - 关于梦幻橄榄球，xx，8
    - 为梦幻经理提供建议的网站，8
    - 网站的 API，8，9
    - 梦幻经理，xx，8
    - 梦幻联盟网站的托管方，8
    - 提供 API 的托管方，9
    - Kyle Borgognoni 谈网站的 API，9
    - nflverse 数据和 R 包，4
    - 健康检查作为端点，55
        - （另见健康检查）
    - 介绍，6-9
    - 第二部分介绍，176
    - 第三部分介绍，275
- README.md 更新
    - API URL，125
    - 文档，101
    - SDK，151-153
- 网站 API
    - AI 调用 SWC API，280-282
    - 所需的 API，9
        - （另见构建 API；使用 API）
    - API 产品选择，10-12
    - 在 Codespace 中运行的 API，176，184，275，291
    - 数据管道目标，198
    - API 的端点，55
        - （另见 API 的端点）
    - 已识别的潜在用户，10
    - 用于编码的 Python，21
    - 技术架构，19，29
    - 用户故事，11
    - 用户任务和痛点，11
    - 网站，7
- SQL
    - 学习书籍，32，52
    - 创建的数据库表，32-34
- SQL 注入，31
    - 处理输入数据，170
    - 在线 OWASP 文章，31
    - 预处理语句降低风险，31
- 《SQL 口袋指南，第 4 版》（Zhao），52
- SQLAlchemy，31
    - 关于，30
    - 在 models.py 中定义的类，39-43
    - 使用等号分配的类元素的数据类型，62
    - 数据库配置文件，44
    - 数据类型，41，42
    - 在线文档，52
    - 外键关系，42
    - 安装，37
    - 会话对象，44，66，68
- SQLite，30
    - 关于，30
    - 创建数据库，32-37
        - 关于，32
        - 分析数据库，204
        - 启用外键约束，36
        - 列出表，34
        - 加载数据，36
        - 表结构说明，35
        - 创建的表，32-34
    - 退出应用程序，37
- 应用程序状态（LangGraph），268
- StaticFiles（FastAPI），148
- StatsBomb，129
    - Francisco Goitia 谈 SDK 实现，130
- statsbompy，132
- Streamlit
    - 关于数据应用，215
    - 关于 Streamlit，215-216，217
    - Streamlit 社区云，215
    - 在 Codespaces 中启动的 API，176，217
    - Ctrl-C 停止 API，218
    - 联合创始人 Thiago Teixeira，215
    - 在线命令速查表，230
    - 创建 Streamlit 应用，218
        - 入口文件，218-220
        - st.navigation，219
        - st.session_state，219
    - DataFrame() 函数显示 pandas DataFrame，223
    - 部署 Streamlit 应用，228
        - Streamlit 社区云，228
        - 在线 Streamlit 社区云说明，228
        - 在线部署教程，228
    - 在线文档，229
    - page1.py，223
        - gsis_id，223
    - page2.py，224
    - 扩展的项目作品集，229
    - pyplot() 函数，227
    - 运行 Streamlit 应用，220
    - 使用的软件，216
        - 安装，217
        - nfl_data_py，216
        - Streamlit，216，217
    - streamlit_football_app.py，219
    - 创建的球队名册页面，221-224
        - gsis_id，223
    - 创建的球队统计页面，224-227
        - 通过 gsis_id 连接 nfl_data_py 库，225
- 《数据科学的 Streamlit，第 2 版》（Richards），229
- StatsBomb 的订阅制 API，129
- 生成式 AI 和 LLM 的摘要信息，236
- 监督学习，244
    - 标注数据，244
- Swagger UI，85-90
    - 云部署端点检查，112
    - 调用 API 的命令行语句，89
    - 包含 Swagger UI 的 FastAPI 代码，90
    - 在线安装说明，103
    - 交互式文档，85
    - OAS 文件决定内容，90，95
        - 用于分类路径的标签，97
        - 在 Swagger UI 中查看更改，99-100
    - 第二部分 API 端点，185
- SWC（参见 SportsWorldCentral (SWC)）
- swcpy SDK
    - 关于，266
        - （另见 SDK（软件开发工具包））
    - SWC API 的工具包
        - 创建 LangChain 工具包，276-279
        - 安装 swcpy SDK，276
        - swcpy SDK 中的多个函数和端点，277
- swc_simple_client.py 文件，185，188
    - 在 Streamlit 应用中调用 API，222
- swc_toolkit.py 文件，276，277，278
- “语法星期日：为 GPT 构建自定义 API 包装器”（Halabuza），242
- 用于文档的系统卡片，263
    - 在线 GPT-4o 系统卡片，286
    - 在线 Meta 描述，263
    - 模型提供商提供，267
- SQLite 数据库中的表
    - 关联表，36
        - FOREIGN KEY 语句，35
        - 多对多关系，36，42
    - 创建表，32-34
    - 启用外键约束，36
    - 加载数据，36
    - SQLAlchemy 外键关系，42
    - 表结构说明，35
        - 数据类型，35
        - FOREIGN KEY 语句，35
        - 启用最后更改日期查询，35
        - 多对多关系，36
- 表格报告分析产品，215
    - （另见 Streamlit）
- 添加到 OAS 文件的标签，97
    - 关于标签，97
- Apache Airflow 的任务，200
    - >> 设置任务间依赖，209
    - 操作符，200
- SWC 的技术架构，19
- Teixeira, Thiago，215
- 温度
    - Anthropic 模型，272
    - 模型的非确定性，274
- “REST 十诫”（McDougall），27
- GitHub Codespace 的终端窗口，24
    - Ctrl-C 停止 API，101，218，292
    - 创建的 Jupyter Notebook，186
    - 拆分终端以进行第二个会话，155
    - 本地运行的 SWC API，176，184，275，291
    - 精简提示目录列表，32，175，241
- Jupyter Notebook base_url，189
    - ML API，260
    - 第二部分本地运行的 API，177
    - 第三部分本地运行的 API，275
    - 包含查询参数，68
    - 路径参数，69
- 服务条款
    - 记录你的 API，79
    - 遵循他人的，169
    - 更新 README.md，125
    - API 设计中的用户故事，11
    - 用户（参见数据科学家）
- 测试 API，172
    - 在线四象限文章，173
    - pytest，172
        - （另见 pytest）
- 使用 API
    - 数据分析（参见数据分析）
    - 记录错误，170
    - 在 Codespace 中运行的 SWC API，176，184，275，291
- test_crud.py，49-52
    - 关于，39
- 数据科学家应该知道什么，165-177
    - API 部署和容器化，173
- test_main.py，70-73
    - 关于，59
    - 健康检查，72
    - 回归测试，100
- 构建模块方法，165
    - 如何构建 API，172
        - （另见构建 API）
- test_swcpy.py，153-157
- 你好世界时间（TTHW），80
- 作为服务计费单位的令牌，235
- 如何测试 API，172
    - （另见测试 API）
    - HTTP 基础，167
    - 使用 API 的责任，169
    - SDK，170
        - （另见 SDK（软件开发工具包））
- 智能体使用的工具包
    - 关于，266，276
    - LangChain 工具包，276
        - 在线创建工具文档，276
    - SWC API 工具包，275-279
        - 智能体调用 SWC API，280-282
        - 创建 LangChain 工具包，276-279
        - .env 文件，275
        - 安装 swcpy SDK，276
        - 本地运行 SWC API，275
- SDK 不可用时，构建客户端，171
    - 关注点分离，170
    - 使用的各种 API 风格，165-167
    - 版本控制，173
- AI 智能体使用的工具，266
- 数据科学家使用的工具，4
- 通过 Pydantic 提供工具提示和提示，57
- 训练 ML 模型，244
    - ML API 开发，253
    - 监督学习，244
- API 构建故障排除，75
- Trylesinski, Marcelo，75
- try...except（Python），145
- TTHW（你好世界时间），80
- 使用 FastAPI 创建简单 API 的教程，75
- Uvicorn Web 服务器，58
    - 关于，55
    - 不使用 FastAPI CLI 运行 API，111
    - 在线文档，75
    - 安装，59

# W

豁免请求，248

网络爬虫，9，180

书籍网站，xxiii

SWC 网站，7

- 所需 API，9
- （另见构建 API；使用 API）
- API 技术架构，19

开发者门户网站作为作品集项目，103

梦幻联赛网站

- 经理建议网站，8
- 梦幻英超联赛，8
- fantasycoding.com 用于数据分析，196
- FantasyPros，8

> “为什么 Parquet 文件是我处理批量开放数据的首选 API”（Linacre），160

Wilde, Erik，13

with...as（Python），145

Woods, Dan，13

# X

XCom（Apache Airflow），200，208

# Y

Yahoo! 梦幻橄榄球 API 文档，83

- 用于访问 API 的 PHP 代码，83

Yu, Simon，129，132，134，139

# Z

Zhao, Alice，52

# 关于作者

Ryan Day 是州银行监管者会议（CSBS）的高级数据科学家。他此前曾领导一家联邦机构的数字服务部门，在那里推动了云计算、数据科学和 API 开发计划。他是一位经验丰富的开源开发者，通过进行代码审查和回答问题参与 FastAPI 项目。

他持有 AWS 解决方案架构师认证，是全国商业经济学家协会的成员。他喜欢将梦幻橄榄球用于他的数据科学和编码项目，因为它能产生大量有趣的数据，而且这个话题他已经痴迷了超过他能记住的赛季数。

# 版权页

*Hands-On APIs for AI and Data Science* 封面上的动物是大倭狐猴（*Cheirogaleus major*）。这种夜行动物分布在马达加斯加的东部和北部地区，在其生态系统中扮演着至关重要的角色。

大倭狐猴比大多数其他狐猴要小，体重在 5 到 21 盎司之间。它们矮胖身体的平均长度为 9.5 英寸；它们毛茸茸的尾巴要长得多，长度在 19 到 21.7 英寸之间。它们短而浓密的皮毛从灰色到温暖的红棕色不等，深色的环纹环绕着它们大而圆的眼睛，眼睛里有一层反射组织，帮助它们在黑暗中视物。它们的手和脚上有小而锋利的爪子，使它们能够在树枝上穿行。

大倭狐猴主要栖息在森林中；它们白天在由树叶、树枝和草筑成的巢穴中睡觉，或者在树的空心部分睡觉。它们的饮食包括水果、花朵、藤叶、花蜜，有时也吃昆虫。由于它们的饮食，这些狐猴被认为是传粉者，它们食用水果有助于种子传播。

不幸的是，大倭狐猴是一个易危物种；森林砍伐和刀耕火种的农业威胁着它们的栖息地，它们经常被当地猎杀或捕捉作为宠物饲养。已经采取了栖息地恢复和反偷猎措施来保护这些生物免受伤害。

O'Reilly 封面上的许多动物都是濒危物种；它们对世界都很重要。

封面插图由 José Marzan Jr. 绘制，基于 *English Cyclopedia* 中的一幅古老线刻版画。系列设计由 Edie Freedman、Ellie Volckhausen 和 Karen Montgomery 完成。封面字体是 Gilroy Semibold 和 Guardian Sans。正文字体是 Adobe Minion Pro；标题字体是 Adobe Myriad Condensed；代码字体是 Dalton Maag 的 Ubuntu Mono。
