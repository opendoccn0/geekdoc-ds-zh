
![](img/cover_ER.png)

![封面](img/cover_ER.png)

# 使用 Python 和 JavaScript 进行数据可视化

作者：Kyran Dale

版权所有 © 2023 Kyran Dale Limited。保留所有权利。

由 O’Reilly Media, Inc.出版，地址：1005 Gravenstein Highway North, Sebastopol, CA 95472。

O’Reilly 图书可用于教育、商业或销售推广用途。大多数图书也提供在线版本（[`oreilly.com`](http://oreilly.com)）。如需更多信息，请联系我们的企业/机构销售部门：800-998-9938 或 `corporate@oreilly.com`。

*   组稿编辑：Michelle Smith
*   开发编辑：Shira Evans
*   制作编辑：Kristen Brown
*   文字编辑：
*   校对：
*   索引：
*   内页设计：David Futato
*   封面设计：Karen Montgomery
*   插图：Kate Dullea
*   2016 年 7 月：第一版
*   2022 年 12 月：第二版

# 早期发布版本修订历史

*   2021-09-29：首次发布
*   2021-12-02：第二次发布
*   2022-01-26：第三次发布
*   2022-02-25：第四次发布
*   2022-03-25：第五次发布
*   2022-05-06：第六次发布
*   2022-07-07：第七次发布
*   2022-09-02：第八次发布
*   2022-10-04：第九次发布

发布详情请参见 [`oreilly.com/catalog/errata.csp?isbn=9781098111878`](http://oreilly.com/catalog/errata.csp?isbn=9781098111878)。

O’Reilly 标志是 O’Reilly Media, Inc.的注册商标。*《使用 Python 和 JavaScript 进行数据可视化》*、封面图片及相关商业外观是 O’Reilly Media, Inc.的商标。

尽管出版商和作者已尽最大努力确保本书所含信息和说明的准确性，但出版商和作者对任何错误或遗漏概不负责，包括但不限于因使用或依赖本书而造成的损害责任。使用本书所含信息和说明的风险由您自行承担。如果本书包含或描述的任何代码示例或其他技术受开源许可或他人知识产权约束，您有责任确保您的使用符合此类许可和/或权利。

978-1-098-11180-9

[LSI]

# 前言

本书的主要目标是描述一个在互联网时代正开始占据主导地位的数据可视化工具链。该工具链的指导原则是：无论你从数据中挖掘出多么深刻的见解，它们都值得在网页浏览器中拥有一席之地。在 Web 上，你可以轻松选择将数据可视化分发给少数精选用户（通过身份验证或限制在本地网络）或全世界。这是互联网的核心理念，也是数据可视化正在迅速拥抱的理念。这意味着数据可视化的未来离不开 JavaScript，它是浏览器中唯一的一等语言。但 JavaScript 目前尚不具备处理原始数据所需的数据处理栈，这意味着数据可视化不可避免地是一项多语言协作的任务。我希望本书能为我的信念提供支持：Python 是 JavaScript 在浏览器可视化领域垄断地位的天然互补语言。

尽管本书篇幅宏大（作者此刻对此感受最为深切），但它不得不进行大量取舍，舍弃了许多非常酷的 Python 和 JavaScript 数据可视化工具，专注于我认为能提供最佳构建模块的工具。我未能涵盖的众多优秀库，反映了 Python 和 JavaScript 数据科学生态系统的巨大活力。即使在本书撰写期间，新的、出色的 Python 和 JavaScript 库仍在不断涌现，且这一势头仍在持续。

我试图通过设置一个数据转换挑战来赋予本书叙事结构。所有数据可视化本质上都是转换性的，展示从数据集的一种反映形式（HTML 表格和列表）到更现代、更具吸引力、交互式且基于浏览器的另一种形式的旅程，似乎是在实际工作场景中介绍关键数据可视化工具的好方法。我设定的挑战是将一个基础的维基百科诺贝尔奖获奖者列表转换为现代、交互式、基于浏览器的可视化。这样，相同的数据集以一种更易访问、更具吸引力的形式呈现出来。

从原始数据到相当丰富的、用户驱动的可视化之旅，指导了我们对最佳工具的选择。因此，首先我们需要获取数据集。通常数据集由同事或客户提供，但为了增加挑战性并在此过程中学习一些至关重要的数据可视化技能，我们将学习如何使用 Python 强大的 Scrapy 库从网络（维基百科的诺贝尔奖页面）*抓取*数据集。这个原始数据集随后需要被提炼和探索，而 Python 的 Pandas 生态系统（辅以 Matplotlib，并由 Jupyter 笔记本驱动，已成为此类数据探查工作的黄金标准）是完成这项工作的最佳选择。清理后的数据被存储（使用 SQLAlchemy 和 SQLLite 存储到 SQL 数据库）并经过探索后，精选的数据故事就可以被可视化了。我介绍了如何使用 Matplotlib 和 Plotly 将静态和动态图表从 Python 嵌入到网页中。但若要实现更宏大的目标，网络上最顶级的数据可视化库当属基于 JavaScript 的 D3。我们将涵盖 D3 的基础知识，并用它来制作我们的展示作品——诺贝尔奖数据可视化。

因此，本书是一系列工具的集合，它们形成了一条工具链，而诺贝尔奖可视化的创建过程则提供了一条贯穿始终的叙事主线。你应该能够在需要时随时查阅相关章节；本书的不同部分是自包含的，因此你可以在需要时快速回顾所学内容。

本书分为五个部分。第一部分介绍了基础的 Python 和 JavaScript 数据可视化工具包，接下来的四部分则展示了如何获取原始数据、清理数据、探索数据，并最终将其转换为现代的 Web 可视化。这个提炼和转换的过程以一个数据可视化挑战为核心：将一个相当基础的维基百科诺贝尔奖列表及其包含的数据集，转换为更具吸引力和信息量的内容。现在让我们总结一下每个部分的关键要点。

## 第一部分：基础工具包

我们的基础工具包包括：

*   Python 和 JavaScript 之间的语言学习桥梁。这旨在平滑两种语言之间的过渡，突出它们的许多相似之处，并为现代数据可视化的双语过程奠定基础。随着最新 JavaScript^(1)的出现，Python 和 JavaScript 有了更多共同点，使得在它们之间切换的压力大大减小。

*   能够轻松地从关键数据格式（如 JSON 和 CSV）和数据库（包括 SQL 和 NoSQL）读取和写入数据，是 Python 的一大优势。我们将看到在 Python 中传递数据是多么容易，可以随时转换格式和更改数据库。这种数据的流畅流动是任何数据可视化工具链的主要润滑剂。

*   我们涵盖了开始制作现代、交互式、基于浏览器的数据可视化所需的基本 Web 开发技能。通过专注于[单页应用](https://en.wikipedia.org/wiki/Single-page_application)的概念，而不是构建整个网站，我们最小化了传统的 Web 开发工作，并将重点放在用 JavaScript 编程你的可视化创作上。对可缩放矢量图形（SVG）的介绍——D3 可视化的主要构建模块——为在第五部分创建我们的诺贝尔奖可视化奠定了基础。

## 第二部分：获取你的数据

在本书的这一部分，我们将探讨如何使用 Python 从网络获取数据，假设数据可视化人员没有获得一个干净、整洁的数据文件：




*   如果你运气好，一份干净的、易于使用的数据格式（即 JSON 或 CSV）文件会出现在一个开放的 URL 上，只需一个简单的 HTTP 请求即可获取。或者，你的数据集可能有一个专用的 Web API，运气好的话还是一个 RESTful API。例如，我们将研究如何使用 Twitter API（通过 Python 的 Tweepy 库）。我们还将了解如何使用 Google 电子表格，这是数据可视化中广泛使用的数据共享资源。

*   当感兴趣的数据以人类可读的形式（通常是 HTML 表格、列表或分层内容块）存在于 Web 上时，事情会变得更复杂。在这种情况下，你不得不求助于*网页抓取*，获取原始 HTML 内容，然后使用解析器使其嵌入的内容可用。我们将了解如何使用 Python 的轻量级 BeautifulSoup 抓取库，以及功能更强大、更重量级的 Scrapy——Python 抓取领域中最耀眼的明星。

## 第三部分：使用 Pandas 清理和探索数据

在本部分中，我们将 Pandas——Python 强大的可编程电子表格——这把“大炮”对准了清理和探索数据集的问题。我们首先了解 Pandas 如何成为 Python NumPy 生态系统的一部分，利用非常快速、强大的底层数组处理库的力量，同时使其易于访问。重点是使用 Pandas 来清理和探索我们的诺贝尔奖数据集：

*   大多数数据，即使是来自官方 Web API 的数据，都是“脏”的。使其干净可用将占用你作为数据可视化师远超预期的时间。以诺贝尔奖数据集为例，我们逐步清理它，寻找可疑的日期、异常的数据类型、缺失的字段，以及所有在开始探索并将数据转化为可视化之前需要清理的常见“污垢”。

*   手握我们清理好（尽可能干净）的诺贝尔奖数据集，我们看到使用 Pandas 和 Matplotlib 交互式地探索数据是多么容易，可以轻松创建内联图表，以各种方式切片数据，总体上感受数据，寻找那些你想通过可视化呈现的有趣“金块”。

## 第四部分：交付数据

在本部分中，我们将了解使用 Flask 创建一个最小化的数据 API 是多么容易，可以将数据静态和动态地交付到 Web 浏览器：

*   首先，我们了解如何使用 Flask 提供静态文件，然后如何构建你自己的基本数据 API，从本地数据库提供数据。Flask 的极简主义允许你在 Python 数据处理成果和它们最终在浏览器上的可视化之间创建一个非常薄的数据服务层。开源软件的美妙之处在于，你通常可以找到健壮、易于使用的库，它们比你自己能做的更好地解决问题。在本部分的第二章中，我们将了解使用一流的 Python（Flask）库来构建一个健壮、灵活的 RESTful API 是多么容易，准备好在线提供你的数据。我们还介绍了使用 Heroku（Python 开发者最爱的平台之一）轻松在线部署这个数据服务器。

## 第五部分：使用 D3 和 Plotly 可视化你的数据

在本部分的第一章中，我们将了解如何将你通过 Pandas 驱动探索得到的成果（以图表或地图的形式）放到它们应属的 Web 上。Matplotlib 可以生成出版物标准的静态图表，而 Plotly 则带来了用户控件和动态图表。我们将了解如何直接从 Jupyter notebook 中获取一个 Plotly 图表并将其放入网页中。

我认为可以公平地说，引入 D3 是本书最具雄心的部分，但我决心展示如何构建一个多元素可视化，比如你最终可能受雇制作的那种。D3 的乐趣之一是[海量的示例](https://github.com/d3/d3/wiki/Gallery)可以轻松在线找到，但其中大多数只展示了单一技术，很少有展示如何协调多个视觉元素的。在这些 D3 章节中，我们将看到当用户筛选诺贝尔奖数据集或更改获奖指标（绝对值或人均值）时，如何同步更新一个时间线（包含所有诺贝尔奖）、一个地图、一个条形图和一个列表。

掌握这些章节中展示的核心主题，应该能让你释放想象力，并通过实践来学习。我建议选择一些你熟悉的数据，并围绕它设计一个 D3 作品。

## 第二版

当 O'Reilly 给我机会写第二版时，我有点犹豫。第一版最终比预期的要大，更新和扩充它可能是一项繁重的工作。然而，在回顾了所涵盖库的状态以及 Python 和 JavaScript 数据可视化生态系统的变化之后，很明显，大多数使用的库（例如 Scrapy、NumPy、Pandas）仍然是可靠的选择，只需要相当小的更新。

D3 是变化最大的库，但这些变化使得 D3 更易于使用和教学。JavaScript 模块也已稳固确立，使代码更简洁，对 Python 开发者来说更熟悉。

一些 Python 库似乎不再是可靠的选择，有几个已被弃用。第一版相当广泛地涉及了 MongoDB，一个 NoSQL 数据库。我现在认为，传统的 SQL 更适合数据可视化工作，而基于文件的、无服务器的 SQLite 如果需要数据库，则代表了数据可视化的最佳选择。

与其用另一个 Python 库来替换已弃用的 RESTful 数据服务器，我认为从头构建一个简单的服务器将特别有指导意义，展示了一些出色的 Python 库的使用，例如 Marshmallow，它在许多数据可视化场景中都很有用。

利用可用于更新本书的时间，我决定使用第一本书的数据集来演示使用 Matplotlib 和 Pandas 进行探索和分析，重点是将所有库更新到当前（截至 2022 年中）版本。这使得时间可以花在新材料上，其中主要是一章专门介绍 Python 的 Plotly 库，它允许你轻松地将探索性工作从 Jupyter notebook 转移到具有用户交互的 Web 演示中。这种方法的一个特别优势是 Mapbox 地图的可用性，这是一个丰富的地图生态系统。

因此，第二版的主要重点是：

*   将所有库更新到最新版本。

*   移除和/或替换那些经不起时间考验的库。

*   添加一些由 Python 和 JavaScript 数据可视化快速发展世界的变化所建议的新材料。

数据可视化工具链的比喻我认为仍然有效，从原始的、未处理的 Web 数据到探索性数据可视化驱动的分析，再到精致的 Web 可视化的变革性管道，仍然是学习这项工作关键工具的好方法。

# 本书中使用的约定

本书使用以下排版约定：

*斜体*

表示新术语、URL、电子邮件地址、文件名和文件扩展名。

`等宽字体`

用于程序清单，以及在段落中引用程序元素，如变量或函数名、数据库、数据类型、环境变量、语句和关键字。

**`等宽粗体`**

显示用户应按字面意思输入的命令或其他文本。

*`等宽斜体`*

显示应替换为用户提供的值或由上下文确定的值的文本。

### 提示

此元素表示提示或建议。

#### 注意

此元素表示一般说明。

###### 警告

此元素表示警告或注意事项。

# 使用代码示例

补充材料（代码示例、练习等）可从 [*https://github.com/Kyrand/dataviz-with-python-and-js-ed-2*](https://github.com/Kyrand/dataviz-with-python-and-js-ed-2) 下载。




本书旨在帮助你完成工作。通常，如果本书提供了示例代码，你可以在程序和文档中使用它们。除非你复制了大量代码，否则无需联系我们获取许可。例如，编写一个使用本书多个代码片段的程序不需要许可。销售或分发包含 O'Reilly 图书示例的 CD-ROM 则需要许可。通过引用本书和示例代码来回答问题不需要许可。将本书中大量示例代码整合到产品文档中则需要许可。

我们感谢但不要求署名。署名通常包括书名、作者、出版社和 ISBN。例如：“*Data Visualization with Python and JavaScript*, 2nd edition, by Kyran Dale (O’Reilly). Copyright 2023 Kyran Dale, 978-1-098-11187-8.”

如果你认为你对示例代码的使用超出了合理使用范围或上述许可范围，请随时通过 `permissions@oreilly.com` 联系我们。

# O’Reilly 在线学习

> **注意**
>
> 40 多年来，[O’Reilly Media](https://oreilly.com) 一直提供技术和商业培训、知识和见解，帮助企业取得成功。

我们独特的专家和创新者网络通过书籍、文章和我们的在线学习平台分享他们的知识和专业知识。O'Reilly 的在线学习平台为你提供按需访问的实时培训课程、深入的学习路径、交互式编码环境，以及来自 O'Reilly 和 200 多家其他出版商的大量文本和视频资源。更多信息，请访问 [`oreilly.com`](https://oreilly.com)。

# 如何联系我们

请将有关本书的意见和问题寄给出版社：

*   O’Reilly Media, Inc.
*   1005 Gravenstein Highway North
*   Sebastopol, CA 95472
*   800-998-9938 (美国或加拿大)
*   707-829-0515 (国际或本地)
*   707-829-0104 (传真)

我们为本书设有一个网页，上面列出了勘误、示例和任何其他信息。你可以通过 [`oreil.ly/dvpj_2e`](https://oreil.ly/dvpj_2e) 访问此页面。

发送电子邮件至 `bookquestions@oreilly.com` 可以对本书发表评论或提出技术问题。

有关我们图书和课程的新闻和信息，请访问 [`oreilly.com`](https://oreilly.com)。

在 LinkedIn 上找到我们：[`linkedin.com/company/oreilly-media`](https://linkedin.com/company/oreilly-media)

在 Twitter 上关注我们：[`twitter.com/oreillymedia`](https://twitter.com/oreillymedia)

在 YouTube 上观看我们：[`www.youtube.com/oreillymedia`](https://www.youtube.com/oreillymedia)

# 致谢

首先感谢 Meghan Blanchette，她启动了这个项目并引导它度过了最初非常粗糙的章节。然后 Dawn Schanafelt 接手并完成了大部分必要的编辑工作。Kristen Brown 出色地完成了本书的制作工作，Gillian McGarvey 令人印象深刻的坚韧不拔的文字编辑工作也功不可没。与如此才华横溢、敬业奉献的专业人士合作是一种荣幸和特权——也是一种学习：如果我当时就知道我现在所知道的，写这本书会容易得多。事情不总是这样吗？

非常感谢 Amy Zielinski，她让作者看起来比他应得的更好。

本书受益于一些非常有帮助的反馈。非常感谢 Christophe Viau、Tom Parslow、Peter Cook、Ian Macinnes 和 Ian Ozsvald。

我还要感谢勇敢的 bug 猎人，他们在早期发布期间响应了我的呼吁。在撰写本文时，他们是 Douglas Kelley、Pavel Suk、Brigham Hausman、Marco Hemken、Noble Kennamer、Manfredi Biasutti、Matthew Maldonado 和 Geert Bauwens。

## 第二版

首先要感谢 Shira Evans，她引导本书从构思到实现。Gregory Hyman 在让我及时了解早期版本和提供反馈方面做得很好。我再次幸运地有 Kirsten Brown 将本书带入制作阶段。

我还要感谢我的技术审稿人 Jordan Goldmeier、Drew Winstel 和 Jess Males，他们提供了很好的建议。

^(1) JavaScript 有许多版本，基于[ECMAScript](https://en.wikipedia.org/wiki/ECMAScript)，但最重要的版本，提供了大部分新功能的是[ECMAScript 6](https://en.wikipedia.org/wiki/ECMAScript#6th_Edition_%E2%80%93_ECMAScript_2015)。

# 引言

本书旨在让你快速掌握我认为目前最强大的数据可视化技术栈：Python 和 JavaScript。你将学习到足够的关于 Pandas 和 D3 等大型库的知识，从而开始制作自己的网络数据可视化并优化自己的工具链。专业技能将随着实践而来，但本书为达到基本能力提供了一条平缓的学习曲线。

> **注意**
>
> 如果你正在阅读本书，我很乐意听到你的任何反馈。请将其发布到 `pyjsdataviz@kyrandale.com`。非常感谢。

你还可以在[我的网站](https://www.kyrandale.com/viz/nobel_viz_v2/)上找到本书在文字和意义上都致力于构建的诺贝尔奖可视化的可工作副本。

本书的大部分内容讲述了无数数据可视化故事中的一个，这个故事经过精心挑选，旨在展示一些强大的 Python 和 JavaScript 库和工具，它们共同构成了一个工具链。这个工具链在开始时收集原始、未加工的数据，在结束时交付丰富、引人入胜的网络可视化。像所有数据可视化故事一样，这是一个关于转变的故事——在这个案例中，是将一个基本的维基百科诺贝尔奖获奖者列表转变为一个交互式可视化，赋予数据生命，使探索奖项历史变得轻松有趣。

写这本书的一个主要动机是相信，无论你拥有什么数据，无论你想用它讲述什么故事，你将其转化的可视化的天然归宿是网络。作为一个交付平台，它比以前的平台强大几个数量级，本书旨在为从基于桌面或服务器的数据分析和处理，到将这些劳动成果发布到网络上铺平道路。

但本书最雄心勃勃的目标是说服你，使用这两种强大的语言来实现交付强大的网络可视化的目标，实际上是有趣且引人入胜的。

我认为许多潜在的数据可视化程序员假设*网络开发*和他们想做的事情——用 Python 和 JavaScript 编程——之间存在巨大的鸿沟。网络开发涉及大量关于标记语言、样式脚本和管理的深奥知识，没有像`Webpack`或`Gulp`这样名字奇怪的工具就无法完成。我的目标是表明，如今，这个巨大的鸿沟可以缩小成一层薄而非常有渗透性的膜，让你专注于你擅长的事情：编程（参见图 I-1），只需付出最小的努力，将网络服务器降级为数据交付。

![dpj2 01](img/dpj2_01.png)

> **图 I-1.** 此处有网络开发巨龙

# 本书适合谁

首先，本书适合任何对 Python 或 JavaScript 有合理掌握，并希望探索当前数据处理生态系统中最令人兴奋的领域之一的人：爆炸式发展的网络数据可视化领域。它也旨在解决一些根据我的经验相当常见的具体痛点。

当你受委托撰写一本技术书籍时，你的编辑很可能会明智地提醒你从你的书可以解决的*痛点*角度来思考。本书的两个关键痛点最好通过几个故事来说明，包括一个我自己的故事和一个我认识的 JavaScript 程序员以各种形式告诉我的故事。



许多年前，作为一名学术研究人员，我接触到了 Python 并爱上了它。当时我一直在用 C++编写一些相当复杂的模拟程序，而 Python 的简洁与强大，相较于那些繁琐的 Makefile、声明、定义等，犹如一股清新的空气。编程变得有趣起来。Python 是完美的粘合剂，能与我的 C++库良好协作（Python 当时乃至现在都不是速度之王），并且能极其轻松地完成那些在底层语言中令人头疼的事情（例如文件 I/O、数据库访问和序列化）。我开始用 Python 编写所有的图形用户界面（GUI）和可视化程序，使用`wxPython`、`PyQt`以及一大堆其他令人耳目一新的简易工具集。不幸的是，尽管我认为其中一些工具相当酷，并很想与世界分享，但打包、分发它们，并确保它们仍能与现代库兼容所需付出的努力，构成了我可能永远无法逾越的障碍。

当时，理论上存在一个完美的通用分发系统来发布我精心打造的软件——那就是网络浏览器。网络浏览器（过去和现在）几乎存在于地球上的每一台计算机上，拥有自己的内置解释型编程语言：一次编写，到处运行。但 Python 无法在浏览器的沙盒中运行，而且浏览器在雄心勃勃的图形和可视化方面能力有限，几乎仅限于静态图像和偶尔的[jQuery](https://jQuery.com/)变换。JavaScript 是一种“玩具”语言，与一个非常慢的解释器绑定，除了做一些[`DOM`](https://en.wikipedia.org/wiki/Document_Object_Model)小把戏外别无他用，当然无法与我在桌面端用 Python 所能实现的功能相提并论。因此，这条路被直接排除了。我的可视化作品渴望登上网络，但当时无路可走。

快进十年左右，得益于 Google 及其 V8 引擎引发的军备竞赛，JavaScript 的速度提升了几个数量级；事实上，它现在比 Python 快得多。^(1) HTML 也以 HTML5 的形式进行了自我整理。它变得更容易使用，样板代码少了很多。像可缩放矢量图形（SVG）这样过去执行宽松且明显不稳定的协议，在强大的可视化库（尤其是 D3）的推动下，已经变得相当稳固。现代浏览器必须良好地支持 SVG，并且越来越多地支持以`WebGL`及其衍生品（如`THREE.js`）形式呈现的 3D 内容。我过去在 Python 中进行的可视化工作，现在可以在你的本地网络浏览器中实现了，其回报是，只需付出很少的努力，就能让全世界每台台式机、笔记本电脑、智能手机和平板电脑都能访问它们。

那么，为什么 Python 开发者们没有蜂拥而至，以他们自己决定的形式将数据发布出去呢？毕竟，除了自己动手，剩下的选择就是交给别人，而我认识的大多数数据科学家都认为这远非理想。首先，*Web 开发*这个词本身就暗示着复杂的标记、晦涩的样式表、一大堆需要学习的新工具和需要掌握的 IDE。然后是 JavaScript 本身，一门奇怪的语言，直到最近还被视为不过是个玩具，有点不伦不类。我的目标是直面这些痛点，并展示你可以用极少量的 HTML 和 CSS 样板代码来构建现代 Web 可视化（通常是单页应用），让你专注于编程，并且对于 Python 开发者来说，JavaScript 是一个轻松的跨越。但你不必非得跨越；第 2 章是一座语言桥梁，旨在通过突出共同元素并提供简单的翻译，帮助 Python 开发者和 JavaScript 开发者弥合语言间的鸿沟。

第二个故事是我认识的 JavaScript 数据可视化开发者中常见的一个。在 JavaScript 中处理数据远非理想。重量级库很少，尽管该语言最近的功能增强使得数据处理变得更加愉快，但仍然没有真正的数据处理生态系统可言。因此，在功能极其强大的可视化库（D3 一如既往是顶级库）与清理和处理任何交付到浏览器的数据的能力之间，存在着明显的不对称性。所有这些都意味着你需要用另一种语言或像 Tableau 这样的工具包来进行数据清理、处理和探索，而这常常演变为零敲碎打地使用记忆模糊的 Matlab、学习曲线陡峭的 R 语言，或者一两个 Java 库。

像[Tableau](http://www.tableau.com/)这样的工具包，尽管非常令人印象深刻，但根据我的经验，对程序员来说最终常常令人沮丧。在图形用户界面中无法复制一门优秀的通用编程语言所具有的表现力。此外，如果你想创建一个小型 Web 服务器来提供处理好的数据呢？那意味着你至少需要学习一门新的、具备 Web 开发能力的语言。

换句话说，开始拓展数据可视化能力的 JavaScript 开发者们，正在寻找一个互补的数据处理技术栈，它需要最少的时间投入，并且学习曲线最平缓。

## 使用本书的最低要求

我总是不太愿意对人们的探索设置限制，尤其是在编程和网络领域，这里充满了自学者（否则在学术殿堂远远落后于潮流的情况下，人们该如何学习？），他们学习得又快又猛，不受过去学习中那些正式约束的束缚，学得自由自在。Python 和 JavaScript 在编程语言方面几乎是最简单的，都是最佳入门语言的有力候选。解读代码的认知负担并不重。

本着这种精神，有些专家程序员，即使没有任何 Python 和 JavaScript 经验，也能消化这本书，并在一周内编写自定义库。这些人也最有可能忽略我在这里写的任何东西，所以如果你们决定付出努力，祝你们好运。

对于初学编程、刚接触 Python 或 JavaScript 的人来说，这本书可能对你来说太高级了，我建议利用如今大量存在的书籍、网络资源、视频教程等，它们让学习变得如此容易。专注于个人的痛点，一个你想解决的问题，通过实践来学习编程——这是唯一的方法。

对于那些在 Python 或 JavaScript 方面有一定编程经验的人，我建议的入门门槛是：你已经一起使用过几个库，理解你所用语言的基本惯用法，并且能够看懂一段陌生的代码，大致把握其脉络——换句话说，Python 开发者能够使用标准库的几个模块，JavaScript 开发者使用过一些库，并且能理解其源代码的几行内容。

# 为什么选择 Python 和 JavaScript？

为什么选择 JavaScript 是个容易回答的问题。在现在和可预见的未来，只有一种一流的、基于浏览器的编程语言。尽管有过各种扩展、增强和取代的尝试，但老派的、纯正的 JavaScript 仍然占据主导地位。如果你想构建现代的、动态的、交互式的可视化作品，并且只需按一下按钮就能将其发布给世界，那么在某个时刻你必然会遇到 JavaScript。你可能不需要成为禅宗大师，但基本的熟练度是进入现代数据科学最激动人心领域之一的基本入场券。本书希望带你进入这个领域。

## 为什么不在浏览器中使用 Python？



近期已有尝试在浏览器中运行精简版 Python 的项目。例如[Pyodide](https://github.com/pyodide/pyodide)是 CPython 到 WebAssembly 的移植版本。这些项目令人印象深刻且颇具趣味，但目前在 Python 中制作网页图表的主要方式仍是通过中间库进行自动转换。

目前存在一些非常出色的项目，旨在让基于[Matplotlib](http://matplotlib.org/)构建的 Python 可视化成果能在浏览器中运行。它们通过将 Python 代码转换为基于`canvas`或`svg`绘图上下文的 JavaScript 来实现这一目标。其中最流行且成熟的方案是[Plotly](https://plot.ly)和[Bokeh](http://bokeh.pydata.org/en/latest/)。在第 14 章中，你将学习如何使用 Plotly 在 Jupyter 笔记本中生成图表并将其转移到网页上。对于许多应用场景而言，这是工具箱中非常实用的数据可视化工具。

尽管这些 JavaScript 转换器背后有着出色的编码实现和众多成熟用例，但它们确实存在重大局限性：

*   自动代码转换或许能完成任务，但生成的代码通常对人类而言相当难以理解。

*   使用强大的浏览器端 JavaScript 开发环境来调整和定制生成的图表可能相当痛苦。不过我们将在第 14 章中看到如何通过 Plotly 的 JS API 来缓解这种痛苦。

*   你只能使用这些库中当前提供的图表类型子集。

*   目前的交互性非常基础。自定义用户控件最好使用 JavaScript 通过浏览器的开发者工具来完成。

请记住，构建这些库的人员必须是 JavaScript 专家，因此如果你想理解他们的工作原理并最终能够自如表达，就必须掌握一定的 JavaScript 知识。

## 为何选择 Python 进行数据处理

选择 Python 满足数据处理需求的理由更为复杂。首先，在数据处理方面确实存在优秀的替代方案。让我们从企业级巨头 Java 开始，探讨几个候选方案。

### Java

在其他主要通用编程语言中，只有`Java`能提供与 Python 相媲美的丰富库生态系统，且原生运行速度也快得多。但尽管`Java`比 C++等语言更容易编程，在我看来，它并非特别友好的编程语言，存在过多繁琐的样板代码和冗余表述。这类问题久而久之会成为沉重负担，使编码工作变得艰难。至于速度，Python 的默认解释器确实较慢，但 Python 是出色的*胶水*语言，能与其他语言良好协作。`NumPy`（及其依赖库`Pandas`）、`Scipy`等大型 Python 数据处理库就展示了这种能力——它们使用 C++和 Fortran 库处理繁重计算，同时提供简单脚本语言的易用性。

### R

历史悠久的 R 语言直到最近仍是许多数据科学家的首选工具，可能是 Python 在该领域的主要竞争对手。与 Python 类似，R 受益于活跃的社区、优秀的工具（如绘图库 ggplot）以及专为数据科学和统计设计的语法。但这种专业性是把双刃剑。由于 R 是为特定目的开发的，这意味着例如当你想编写 Web 服务器来提供 R 处理的数据时，必须切换到其他语言并承担相应的学习成本，或者以削足适履的方式勉强实现。Python 的通用性和丰富的生态系统意味着（除了 JavaScript 可视化部分）几乎可以完成数据处理流程所需的所有工作，而无需离开其舒适区。就个人而言，为语法上的些许笨拙做出这点小牺牲是值得的。

### 其他方案

除了 Python，还有其他数据处理替代方案，但它们都无法与通用、易用且拥有丰富库生态系统的编程语言所提供的灵活性和强大功能相媲美。例如，虽然 Matlab 和 Mathematica 等数学编程环境拥有活跃社区和大量优秀库，但它们很难算作通用工具，因为它们设计用于封闭环境。它们还是专有软件，意味着需要重大初始投入，且与 Python 彻底开源的环境氛围迥异。

像[Tableau](http://www.tableau.com/)这样的 GUI 驱动数据可视化工具是伟大的创造，但很快会让习惯编程自由的人感到沮丧。只要遵循它们的既定路径，这些工具通常表现良好。一旦偏离指定路径，很快就会变得痛苦不堪。

## Python 持续进步

就目前情况而言，我认为有充分理由认为 Python 是新兴数据科学家的首选语言。但事物并非停滞不前；事实上，Python 在该领域的能力正以惊人速度增长。客观地说，我使用 Python 编程已超过 20 年，如果找不到 Python 模块来解决手头问题，我通常会感到惊讶，但现在 Python 数据处理能力的增长速度仍让我吃惊——每周都有新的强大库出现。举个例子，Python 传统上在统计分析库方面较弱，R 遥遥领先。但最近`StatsModel`等强大模块已开始快速缩小这一差距。

因此 Python 是一个蓬勃发展的数据处理生态系统，拥有几乎无与伦比的通用性，而且每周都在进步。难怪社区中如此多人处于兴奋状态——这确实令人振奋。

至于浏览器可视化，好消息是 JavaScript 的价值不仅限于其在 Web 生态系统中的特权乃至专属地位。得益于解释器性能的飞跃式提升，以及 D3 等能与任何语言互补的强大可视化库，JavaScript 现在已具备真正的实力。

简而言之，Python 和 JavaScript 是 Web 数据可视化的绝佳互补组合，两者相互依存以提供关键的缺失组件。

# 你将学到什么

我们的数据可视化工具链中包含一些重要的 Python 和 JavaScript 库，全面覆盖它们需要多本书的篇幅。不过我认为大多数库（尤其是本书涵盖的库）的基础知识可以相当快速地掌握。精通需要时间和实践，但实现高效工作所需的基础知识可以说是唾手可得。

从这个意义上说，本书旨在为你提供坚实的实用知识基础，足以支撑未来的发展。我将尽可能平缓学习曲线，帮助你掌握开始精进技艺所需的实践技能，跨越初始障碍。

本书强调实用主义和最佳实践。它将涵盖相当广泛的内容，没有足够空间进行过多理论探讨。我将重点介绍工具链中最常用的库功能，并为你指引其他内容的资源。大多数库都有核心的函数、方法、类等主要功能子集。掌握这些，你就能实际开展工作。最终，你会发现这些无法满足某些需求，届时优秀的书籍、文档和在线论坛将成为你的良师益友。

## 库的选择



在选择本书使用的库时，我主要考虑了三点。

1.  开源且[免费如啤酒](http://www.howtogeek.com/howto/31717/what-do-the-phrases-free-speech-vs.-free-beer-really-mean/)——你无需为学习本书额外投资任何金钱。

2.  长期性——通常是成熟、社区驱动且广受欢迎的。

3.  最佳选择（假设支持良好且社区活跃），在普及度和实用性之间取得平衡。

你在这里学到的技能应该在很长一段时间内都适用。通常，显而易见的候选者已被选中——可以说是那些能独当一面的库。在适当的地方，我会强调替代选择，并给出我选择的理由。

## 预备知识

在开始诺贝尔数据集穿越工具链的变革之旅之前，需要一些预备章节。这些章节涵盖了使后续工具链章节更顺畅运行所需的基本技能。前几章涵盖以下内容：

第 2 章

在 Python 和 JavaScript 之间构建语言桥梁

第 3 章

如何使用 Python 通过各种文件格式和数据库传递数据

第 4 章

涵盖本书所需的基础 Web 开发

这些章节既是教程，也是参考，你可以直接跳到工具链的开头，需要时再回看。

# 数据可视化工具链

本书的主要部分展示了数据可视化工具链，它追踪了一个诺贝尔奖获得者数据集从原始、刚抓取的数据到引人入胜的交互式 JavaScript 可视化的旅程。在收集过程中，展示了多个大型库的精炼和转换，总结在图 I-2 中。这些库是我们工具链的工业车床：丰富、成熟的工具，展示了 Python+JavaScript 数据可视化技术栈的强大功能。以下部分简要介绍了我们工具链的五个阶段及其主要库。

![dpj2 02](img/dpj2_02.png)

###### 图 I-2\. 数据可视化工具链

## 1\. 使用 Scrapy 抓取数据

任何数据可视化者面临的第一个挑战是获取他们需要的数据，无论是应要求还是为了解决个人需求。如果你非常幸运，数据会以原始形式交付给你，但更多时候你必须自己去寻找。我将介绍使用 Python 从网络获取数据的各种方式（例如，网络 API 或 Google 电子表格）。工具链演示的诺贝尔奖数据集是使用 `Scrapy` 从其维基百科页面抓取的。^(2)

Python 的 `Scrapy` 是一个工业级的爬虫，它处理所有数据节流和媒体管道，如果你计划抓取大量数据，这些是必不可少的。抓取通常是获取你感兴趣数据的唯一途径，一旦你掌握了 `Scrapy` 的工作流程，所有那些以前无法访问的数据集都只需一个爬虫即可获取。^(3)

## 2\. 使用 Pandas 清洗数据

数据可视化的一个公开秘密是，几乎所有数据都是脏的，将其转化为可用数据可能比预期花费更多时间。这是一个不光彩的过程，很容易占用你一半以上的时间，这更说明了要熟练掌握并使用正确的工具。

`Pandas` 是 Python 数据处理生态系统中的重要角色。它是一个 Python 数据分析库，其主要组件是 `DataFrame`，本质上是一个可编程的电子表格。`Pandas` 扩展了 Python 强大的数值库 `NumPy`，将其应用到异构数据集领域，即数据可视化者必须处理的分类、时序和有序信息。`Pandas` 不仅非常适合交互式探索数据（使用其内置的 `Matplotlib` 绘图），也适合数据清洗的苦差事，可以轻松定位重复记录、修复有问题的日期字符串、查找缺失字段等。

## 3\. 使用 Pandas 和 Matplotlib 探索数据

在开始将数据转化为可视化之前，你需要理解它。数据中隐藏的模式、趋势和异常将为你试图讲述的故事提供信息，无论是解释小部件年销售额的近期增长，还是展示全球气候变化。

结合 `IPython`（Python 解释器的增强版），`Pandas` 和 `Matplotlib`（以及 `Seaborn` 等扩展）提供了一种极好的交互式探索数据的方式，从命令行生成丰富的内联图表，对数据进行切片和切块以揭示有趣的模式。这些探索的结果可以轻松保存到文件或数据库，然后传递给你的 JavaScript 可视化。

## 4\. 使用 Flask 提供数据

一旦你探索并精炼了数据，就需要将其提供给 Web 浏览器，然后像 `D3` 这样的 JavaScript 库可以对其进行转换。使用像 Python 这样的通用语言的一大优势在于，它既能用几行代码轻松搭建 Web 服务器，也能使用像 `NumPy` 和 `Scipy` 这样的专用库处理大型数据集。^(4) `Flask` 是 Python 最流行的轻量级服务器，非常适合创建小型、RESTful^(5) 的 API，JavaScript 可以使用这些 API 从服务器（文件或数据库）获取数据到浏览器。正如我将演示的，你可以用几行代码搭建一个 RESTful API，能够从 SQL 或 NoSQL 数据库提供数据。

## 5\. 使用 Plotly 和 D3 将数据转化为交互式可视化

数据清洗和精炼后，我们进入可视化阶段，展示数据集的选定视图，可能允许用户交互式地探索它们。根据数据的不同，这可能涉及传统图表、地图或新颖的可视化。

`Plotly` 是一个出色的图表库，允许你在 Python 中开发图表并将其转移到 Web 上。正如我们将在第 14 章中看到的，它还有一个模仿 Python API 的 JavaScript API，免费为你提供一个原生的 JS 图表库。

`D3` 是 JavaScript 的强大可视化库，可以说是无论语言如何都最强大的可视化工具之一。我们将使用 `D3` 创建一个新颖的诺贝尔奖可视化，包含多个元素和用户交互，让人们探索数据集中的感兴趣项目。`D3` 可能具有挑战性，但我希望让你快速上手，并准备好在实践中磨练你的技能。

## 较小的库

除了涵盖的大型库之外，还有大量较小的辅助库。这些是不可或缺的小工具，是工具链中的锤子和扳手。Python 尤其拥有极其丰富的生态系统，几乎为每项可想象的工作都提供了小型专用库。在强大的辅助阵容中，一些特别值得一提的有：

`requests`

Python 的首选 HTTP 库，完全配得上其座右铭“HTTP for humans”。`requests` 远优于 Python 内置的 `urllib2`。

`SQLAlchemy`

最好的 Python SQL 工具包和对象关系映射器（ORM）。它功能丰富，使得使用各种基于 SQL 的数据库变得相对轻松。

`Seaborn`

Python 绘图利器 `Matplotlib` 的绝佳补充，增加了一些非常有用的图表类型，包括一些对数据可视化者特别有用的统计图表。它还增加了可以说更优的美学效果，覆盖了 `Matplotlib` 的默认设置。

`crossfilter`



尽管 JavaScript 的数据处理库仍在发展中，但近期已涌现出一些非常实用的库，其中 `crossfilter` 尤为突出。它能对行列式数据集进行极快速的筛选，非常适合数据可视化工作——这并不奇怪，因为它的创建者之一正是 D3 之父迈克·博斯托克。

`marshmallow`

一个出色且非常便捷的库，用于在复杂数据类型（如对象）与 Python 原生数据类型之间进行相互转换。

# 使用本书

虽然本书的不同部分遵循数据转换的流程，但无需从头到尾通读。第一部分提供了基于 Python 和 JavaScript 的 Web 数据可视化基础工具包，其中必然包含许多读者熟悉的内容。你可以挑选自己不了解的部分学习，并根据需要回顾（后续章节会提供必要的回溯链接）。对于精通 Python 和 JavaScript 两种语言的读者，语言学习桥梁部分可能并非必需，但其中或许仍有一些有用的要点。

本书的其余部分，沿着我们的工具链，将一个相当平淡的网页列表逐步转换为一个功能完备的交互式 D3 可视化应用，各部分基本自成体系。如果你想直接跳到第三部分，使用 Pandas 进行数据清洗和探索，请尽管开始，但请注意该部分假设你已拥有一个包含脏数据的诺贝尔奖数据集。如果时间允许，你可以在后续章节中了解该数据集是如何通过 Scrapy 生成的。同样，如果你想直接进入第四部分和第五部分创建诺贝尔奖可视化应用，请注意它们假设你已拥有一个干净的诺贝尔奖数据集。

无论你选择哪条路径，我建议最终目标是掌握本书涵盖的所有基本技能，如果你打算将数据可视化作为职业的话。

# 一点背景

这是一本实用的书籍，假设读者对自己想要可视化的内容、可视化应有的外观和感觉有相当清晰的想法，并且渴望抛开过多理论束缚，立即动手实践。然而，借鉴数据可视化的历史既能阐明本书的核心主题，也能提供宝贵的背景信息。它还有助于解释为何现在是进入该领域的激动人心时刻：技术创新正在推动新颖的数据可视化形式，而人们正努力应对互联网产生的日益增长的多维数据呈现问题。

数据可视化背后有着令人印象深刻的理论体系，市面上有许多优秀的书籍，我推荐阅读（参见“推荐书籍”部分的小型书单）。理解人类如何视觉化获取信息的实际益处再怎么强调也不为过。例如，很容易证明饼图几乎总是呈现比较数据的糟糕方式，而简单的条形图则优越得多。通过心理测量实验，我们现在相当清楚如何“欺骗”人类视觉系统，使数据中的关系更难把握。反之，我们可以证明某些视觉形式接近于放大对比度的最优解。这些文献至少提供了一些有用的经验法则，为任何特定的数据叙事指明了好的候选方案。

本质上，良好的数据可视化试图呈现从世界测量中收集的数据（经验性的）或作为抽象数学探索的产物（例如[*曼德博集合*](https://en.wikipedia.org/wiki/Mandelbrot_set)的美丽分形图案），其方式旨在引出或强调可能存在的任何模式或趋势。这些模式可以是简单的（例如，按国家划分的平均体重），也可以是复杂统计分析的产物（例如，高维空间中的数据聚类）。

在其未转换的状态下，我们可以想象这些数据像一团模糊的数字或类别云一样漂浮着。任何模式或相关性都完全模糊不清。人们很容易忘记，但朴素的电子表格（图 I-3 a）就是一种数据可视化——将数据整理成行列形式，是试图驯服它、使其操作更容易并突出差异（例如，精算簿记）的一种尝试。当然，大多数人并不擅长在数字行中发现模式，因此开发了更易于理解的视觉形式来与我们的视觉皮层——人类感知世界信息的主要通道——进行交互。于是出现了条形图、饼图^(6)和折线图。人们运用了更具想象力的方式来提炼统计数据，使其形式更易理解，其中最著名的例子之一是查尔斯·约瑟夫·米纳德对拿破仑 1812 年灾难性俄罗斯战役的可视化（图 I-3 b）。

图 I-3 b 中的棕褐色流线显示了拿破仑军队向莫斯科的进军；黑线显示了撤退。流线的粗细代表了拿破仑军队的规模，随着伤亡增加而变细。下方的温度图表用于指示沿途各地的温度。请注意米纳德将多维数据（伤亡统计、地理位置和温度）结合以呈现大屠杀印象的优雅方式，这在其他任何方式下都难以把握（想象一下试图从伤亡图表跳转到地点列表并建立必要的联系）。我认为，现代交互式数据可视化的主要问题与米纳德面临的问题完全相同：如何超越传统的一维条形图（对许多事情来说完全够用），并开发新的方式来有效传达跨维度的模式。

![dpj2 03](img/dpj2_03.png)

###### 图 I-3\. (a) 早期电子表格和 (b) 约瑟夫·米纳德对拿破仑 1812 年俄罗斯战役的可视化

直到最近，我们对图表的大部分体验与查尔斯·米纳德的观众并无太大不同。它们是预先渲染且静态的，展示了数据的一个映像——希望是重要且有洞察力的，但完全由作者控制。从这个意义上说，用计算机屏幕像素替代真实的墨点只是分发规模的变化。

向互联网的飞跃只是将新闻纸换成了像素，可视化仍然不可点击且静态。最近，一些强大的可视化库（其中 D3 占据主导地位）与 JavaScript 性能的巨大提升相结合，为一种新型可视化打开了道路：这种可视化易于访问、动态，并且真正鼓励探索和发现。数据探索与呈现之间的清晰界限变得模糊。这种新型数据可视化是本书的重点，也是为什么 Web 数据可视化现在如此令人兴奋的原因。人们正尝试创造新的数据可视化方式，使其对终端用户更易访问/更有用。这无异于一场革命。

# 总结




网络数据可视化（Dataviz on the Web）如今正处在一个令人兴奋的阶段，交互式可视化的创新层出不穷，其中许多（即使不是大多数）都是使用 D3 开发的。JavaScript 是唯一基于浏览器的语言，因此酷炫的视觉效果必然要用它来编码（或转换为它）。然而，JavaScript 缺乏现代数据可视化中那个不那么引人注目但同样至关重要的元素——数据的聚合、整理和处理——所需的工具或环境。这正是 Python 的用武之地，它提供了一种通用、简洁且极其易读的编程语言，并能访问日益丰富的一流数据处理工具。其中许多工具利用了非常快速、底层的库的力量，使得 Python 数据处理既快速又简便。

本书将介绍其中一些重量级工具，以及一系列其他较小但同样重要的工具。它还将展示 Python 和 JavaScript 如何协同工作，为任何希望将其可视化作品发布到互联网上的人，提供目前最佳的数据可视化技术栈。

接下来是本书的第一部分，涵盖工具链所需的预备技能。你可以现在就学习，也可以直接跳到第二部分开始工具链的学习，需要时再回头参考。

# 推荐书籍

以下是几本关键的数据可视化书籍，旨在激发你的兴趣，内容涵盖了从交互式仪表盘到精美且富有洞察力的信息图表的方方面面。

*   Tufte, Edward. *The Visual Display of Quantitative Information*. Graphics Press, 1983.

*   Rosenberg, Daniel. *Cartographies of Time: A History of the Timeline*. Princeton Architectural Press, 2012.

*   Few, Stephen. *Information Dashboard Design: Displaying Data for at-a-glance Monitoring*. Analytics Press, 2013.

*   Cairo, Alberto. *The Functional Art*. New Riders, 2012.

*   Bertin, Jacques. *Semiology of Graphics: Diagrams, Networks, Maps*. Esri Press, 2010.

*   Wilke, Claus. *Fundamentals of Data Visualization*, O’Reilly, 2019 ([免费在线版本](https://clauswilke.com/dataviz/))

*   Wexler, Steve *The Big Book of Dashboards*, Wiley, 2019

^(1) 一个相当令人震惊的比较，请参见[此处](http://bit.ly/291UVme)。

^(2) [网络抓取](https://en.wikipedia.org/wiki/Web_scraping)是一种从网站提取信息的计算机软件技术，通常涉及获取和解析网页。

^(3) Scrapy 的控制器被称为爬虫（spiders）。

^(4) 科学 Python 库，是 NumPy 生态系统的一部分。

^(5) REST 是 Representational State Transfer（表述性状态转移）的缩写，是基于 HTTP 的 Web API 的主流风格，非常推荐使用。

^(6) 威廉·普莱费尔（William Playfair）1801 年的《统计纲要》（*Statistical Breviary*）有着开创饼图这一可疑殊荣的起源。

# 第一部分. 基础工具包

本书的第一部分为即将到来的工具链提供了一个基础工具包，兼具教程和参考的性质。考虑到目标受众的知识范围相当广泛，可能会涵盖一些你已经了解的内容。我的建议是，只需挑选材料来填补你知识中的空白，或许可以略读你已知的内容作为复习。

如果你确信自己已经掌握了基础工具包，可以随时跳到第二部分开始我们的工具链之旅。

### 提示

你可以在[本书的 Github 仓库](https://github.com/Kyrand/dataviz-with-python-and-js-ed-2)中找到本书这部分的代码。

# 第 1 章. 开发环境设置

本章涵盖使用本书所需的下载和软件安装，并概述了一个推荐的开发环境。正如你将看到的，这并不像过去可能那么繁琐。我将分别介绍 Python 和 JavaScript 的依赖项，并简要概述跨语言 IDE。

# 配套代码

本书涵盖的大部分代码都有一个 GitHub 仓库，包括完整的诺贝尔奖可视化项目。要获取它，只需执行 [`git clone`](https://git-scm.com/docs/git-clone) 到一个合适的本地目录：

```
$ git clone https://github.com/Kyrand/dataviz-with-python-and-js-ed-2.git
```

这将创建一个本地的 `dataviz-with-python-and-js-v2` 目录，其中包含本书涵盖的关键源代码。

# Python

本书涵盖的大部分库都是基于 Python 的，但过去为各种操作系统及其特性提供全面安装说明可能是一项艰巨的任务，而现在由于 [Anaconda](https://www.anaconda.com/) 的存在，这变得容易多了。Anaconda 是一个 Python 平台，它将大多数流行的分析库捆绑在一个便捷的包中。本书假设你使用的是 Python 3，它于 2008 年发布，现已稳固确立。

## Anaconda

安装一些大型 Python 库过去本身就是一个挑战，特别是像 NumPy 这样依赖于复杂的底层 C 和 Fortran 包的库。现在这变得容易多了，大多数库都可以使用 Python 的 `easy_install` 配合 `pip` 命令轻松安装：

```
$ pip install NumPy
```

但是一些大型数值计算库仍然难以安装，依赖管理和版本控制（你可能需要在同一台机器上使用不同版本的 Python）会使事情变得更加棘手，而这正是 Anaconda 发挥作用的地方。它完成了所有的依赖检查和二进制安装，因此你无需操心。对于像本书这样的书籍来说，它也是一个非常方便的资源。

要获取免费的 Anaconda 安装，只需将浏览器导航到 [Anaconda 网站](https://www.anaconda.com/products/individual)，选择适合你操作系统的版本（最好是 Python 3.5 或更高版本），然后按照说明操作。Windows 和 OS X 有一个图形安装程序（只需下载并双击），而 Linux 需要你运行一个小的 bash 脚本：

```
$ bash Anaconda3-2021.11-Linux-x86_64.sh
```

以下是最新的安装说明：

*   [Windows 版](https://docs.anaconda.com/anaconda/install/windows/)

*   [macOS 版](https://docs.anaconda.com/anaconda/install/mac-os/)

*   [Linux 版](https://docs.anaconda.com/anaconda/install/linux/)

我建议在安装 Anaconda 时坚持使用默认设置。

官方验证指南可在 [Anaconda 网站](https://docs.anaconda.com/anaconda/install/verify-install/)找到。Windows 和 macOS 用户可以使用 Anaconda 的 *Navigator* 图形用户界面，或者与 Linux 用户一起使用 *Conda* 命令行界面。

## 安装额外库

Anaconda 包含了本书涵盖的几乎所有 Python 库（完整的 Anaconda 库包列表请参见[此处](https://docs.continuum.io/anaconda/packages/pkg-docs/)）。当我们需要一个非 Anaconda 库时，我们可以使用 [`pip`](https://pypi.python.org/pypi/pip)（Pip Installs Python 的缩写），这是安装 Python 库的事实标准。使用 `pip` 安装非常简单。只需在命令行中调用 `pip install` 后跟包名，它就应该会被安装，或者运气好的话，会给出一个合理的错误信息：

```
$ pip install dataset
```

## 虚拟环境





[虚拟环境](http://docs.python-guide.org/en/latest/dev/virtualenvs/)提供了一种创建沙盒化开发环境的方式，该环境具有特定的 Python 版本和/或一组第三方库。使用这些虚拟环境可以避免用这些安装污染你的全局 Python 环境，并为你提供更大的灵活性（你可以尝试不同的包版本，或者在需要时更改你的 Python 版本）。虚拟环境的使用正在成为 Python 开发中的最佳实践，我强烈建议你遵循这一做法。

Anaconda 附带了一个`conda`系统命令，使得创建和使用虚拟环境变得简单。让我们基于完整的 Anaconda 包，为本书创建一个专用的虚拟环境：

```
$ conda create --name pyjsviz anaconda
...
#
# 要激活此环境，请使用：
# $ source activate pyjsviz
#
# 要停用此环境，请使用：
# $ source deactivate
#
```

正如最后一条消息所说，要使用此虚拟环境，你只需`source activate`它（对于 Windows 机器，你可以省略`source`）：

```
$ source activate pyjsviz
discarding /home/kyran/anaconda/bin from PATH
prepending /home/kyran/.conda/envs/pyjsviz/bin to PATH
(pyjsviz) $
```

请注意，命令行会提供一个有用的提示，让你知道正在使用哪个虚拟环境。

`conda`命令的功能远不止于方便地使用虚拟环境，它结合了 Python 的`pip`安装器和`virtualenv`命令等功能。你可以在[这里](http://conda.pydata.org/docs/using/using.xhtml)获取完整的概述。

如果你对标准的 Python 虚拟环境很熟悉，那么它们被纳入 Python 标准库后，使用起来就容易多了。要从命令行创建一个虚拟环境：

```
$ python -m venv python-js-viz
```

这将创建一个名为`python-js-viz`的目录，其中包含虚拟环境的各种元素。这包括一些激活脚本。要在 macOS 或 Linux 上激活虚拟环境，请运行激活脚本：

```
$ source python-js-viz/bin/activate
```

在 Windows 机器上，运行`bat`文件：

```
$ python-js-viz/Scripts/activate.bat
```

然后你可以使用`pip`将 Python 库安装到虚拟环境中，避免污染你的全局 Python 发行版：

```
$ (python-js-viz) pip install NumPy
```

要安装本书所需的所有库，你可以使用本书[Github 仓库](https://github.com/Kyrand/dataviz-with-python-and-js-ed-2)中的`requirements.txt`文件：

```
$ (python-js-viz) pip install -r requirements.txt
```

你可以在[这里](https://docs.python.org/3/tutorial/venv.xhtml)找到主要的虚拟环境文档。

## JavaScript

好消息是你根本不需要太多 JavaScript 软件。唯一必须拥有的是 Chrome/Chromium 网络浏览器，本书将使用它。它提供了当前浏览器中最强大的开发者工具集，并且是跨平台的。

要下载 Chrome，只需前往[这里](https://www.google.com/chrome/browser/desktop/)并下载适合你操作系统的版本。系统应该会自动检测。

本书中使用的所有 JavaScript 库都可以在随附的[Github 仓库](https://github.com/Kyrand/dataviz-with-python-and-js-ed-2)中找到，但通常有两种方式将它们传递给浏览器。你可以使用内容分发网络（CDN），它能高效地缓存从分发网络检索到的库副本。或者，你可以使用本地库副本提供给浏览器。这两种方法都在 HTML 文档中使用`script`标签。

## 内容分发网络

使用 CDN 时，JavaScript 不是安装在你的本地机器上，而是由浏览器通过网络从最近的可用服务器检索。这应该会使事情变得非常快——比你自己提供内容更快。

要通过 CDN 包含一个库，你使用通常的`<script>`标签，通常放在 HTML 页面的底部。例如，以下调用添加了当前版本的 D3：

```
<script
 src="https://cdnjs.cloudflare.com/ajax/libs/d3/7.1.1/d3.min.js"
 charset="utf-8">
</script>
```

## 本地安装库

如果你需要在本地安装 JavaScript 库，例如，因为你预计会进行一些离线开发工作或无法保证互联网连接，有几种相当简单的方法可以做到。

你可以直接下载单独的库并将它们放在本地服务器的静态文件夹中。这是一个典型的文件夹结构。第三方库放在根目录下的`static/libs`目录中，如下所示：

```
nobel_viz/
└── static
    ├── css
    ├── data
    ├── libs
    │     └── d3.min.js
    └── js
```

如果你这样组织文件，现在要在脚本中使用 D3，就需要使用`<script>`标签进行本地文件引用：

```
<script src="/static/libs/d3.min.js"></script>
```

# 数据库

对于中小型数据可视化项目，推荐的数据库是出色的无服务器、基于文件的、基于 SQL 的[SQLite](https://www.sqlite.org/)。本书演示的数据可视化工具链中全程使用了这个数据库，它也是你真正需要的唯一数据库。

本书还涵盖了与[MongoDB](https://www.mongodb.org/)的基本 Python 交互，MongoDB 是最流行的非关系型或[NoSql](https://en.wikipedia.org/wiki/nosql)数据库。

## SQLite

SQLite 应该作为 macOS 和 Linux 机器的标准配置。对于 Windows，请遵循[此指南](http://www.tutorialspoint.com/sqlite/sqlite_installation.htm)。

## MongoDB

你可以在[这里](http://docs.mongodb.org/manual/installation/)找到各种操作系统的安装说明。

请注意，我们将直接使用或通过构建在它之上的库使用 Python 的[SQLAlchemy](http://www.sqlalchemy.org/) SQL 库。这意味着我们可以通过更改一两行配置，将任何 SQLite 示例转换为另一个 SQL 后端（例如，[MySQL](https://www.mysql.com/)或[PostgreSQL](http://www.postgresql.org/)）。

### 启动并运行 MongoDB

MongoDB 的安装可能比某些数据库稍微棘手一些。如前所述，你完全可以不经历安装基于服务器的 MongoDB 的麻烦而很好地学习本书，但如果你想尝试一下或发现自己在工作中使用它，这里有一些安装说明：

对于 OS X 用户，请查看[官方文档](https://docs.mongodb.com/v3.0/tutorial/install-mongodb-on-os-x/)以获取 MongoDB 安装说明。

官方文档中的这个[Windows 特定指南](https://docs.mongodb.org/manual/tutorial/install-mongodb-on-windows/)应该能让你的 MongoDB 服务器启动并运行。你可能需要使用管理员权限来创建必要的数据目录等。

如今，你更常将 MongoDB 安装到基于 Linux 的服务器上，最常见的是 Ubuntu 变体，它使用[Deb](https://en.wikipedia.org/wiki/Deb_(file_format))文件格式来分发其软件包。[官方 MongoDB 文档](https://docs.mongodb.org/manual/tutorial/install-mongodb-on-ubuntu/)很好地涵盖了 Ubuntu 的安装。

MongoDB 使用一个`data`目录来存储数据，根据你的安装方式，你可能需要自己创建这个目录。在 OS X 和 Linux 系统上，默认是根目录下的`data`目录，你可以使用`mkdir`以超级用户（`sudo`）身份创建它：

```
$ sudo mkdir /data
$ sudo mkdir /data/db
```

然后你需要将所有权设置为你自己：

```
$ sudo chown 'whoami' /data/db
```

在 Windows 上，安装[MongoDB 社区版](http://bit.ly/1S9am86)后，你可以使用以下命令创建必要的`data`目录：

```
$ cd C:\
$ md "\data\db"
```

MongoDB 服务器通常在 Linux 系统上默认启动；否则，在 Linux 和 OS X 上，以下命令将启动一个服务器实例：

```
$ mongod
```





在 Windows 社区版上，从命令提示符运行以下命令将启动一个服务器实例：

```
C:\mongodb\bin\mongod.exe
```

## 使用 Docker 轻松运行 MongoDB

MongoDB 的安装可能比较棘手。例如，当前的 Ubuntu 变体（> 版本 22.04）存在[不兼容的 SSL 库](https://www.mongodb.com/community/forums/t/installing-mongodb-over-ubuntu-22-04/159931)。如果你已经[安装了 Docker](https://www.docker.com/get-started/)，那么只需一条命令，就能在默认端口 27017 上获得一个可用的开发数据库：

```
$ sudo docker run -dp 27017:27017 -v local-mongo:/data/db
              --name local-mongo --restart=always mongo
```

这巧妙地规避了本地库不兼容等问题。

## 集成开发环境

正如我在“IDE、框架和工具的迷思”中解释的那样，你并不需要 IDE 来编写 Python 或 JavaScript 程序。现代浏览器（尤其是 Chrome）提供的开发工具意味着，你真正需要的只是一个好的代码编辑器，就能拥有近乎最优的开发环境。

这里需要注意的是，如今中高级 JavaScript 开发往往涉及 React、Vue 和 Svelte 等框架，这些框架确实能从优秀的 IDE 提供的丰富功能中受益，尤其是在处理多格式文件（HTML、CSS 和 JS 嵌入在一起）时。好消息是，免费可用的 [Visual Studio Code](https://code.visualstudio.com/)（VSCode）已成为现代 Web 开发的事实标准。它拥有几乎所有功能的插件，以及一个庞大而活跃的社区，因此问题通常能得到快速解答，错误也能被迅速定位。

对于 Python，我尝试过一些专用 IDE，但它们从未让我坚持使用下去。我主要想解决的是一个像样的调试系统。在文本编辑器中为 Python 设置断点并不特别优雅，而使用命令行调试器 `pdb` 有时感觉有点过于老派。尽管如此，Python 确实内置了一个相当不错的日志系统，这在一定程度上缓解了其相当笨拙的默认调试方式。VSCode 对于 Python 编程来说相当不错，但也有一些 Python 专用的 IDE，可以说在体验上更为流畅。

以下是我尝试过且不讨厌的几个，排名不分先后：

[PyCharm](https://www.jetbrains.com/pycharm/)

这个选项提供了扎实的代码辅助和良好的调试功能，在资深 Python 开发者最喜欢的 IDE 投票中可能会名列前茅。

[PyDev](http://pydev.org/)

如果你喜欢 Eclipse 并且能容忍它相当大的体积，这可能很适合你。

[WingIDE](http://www.wingware.com/)

这是一个可靠的选择，拥有出色的调试器，并在十五年多的开发过程中不断进行增量改进。

# 总结

借助 Anaconda 等免费、打包的 Python 发行版，以及免费可用的 Web 浏览器中内置的复杂 JavaScript 开发工具，你的开发环境所需的 Python 和 JavaScript 核心要素只需点击几下即可获得。再加上一个喜欢的编辑器和一个选择的数据库，^(1) 你就基本准备就绪了。还有一些额外的库，比如 `node.js`，可能很有用，但不算必不可少。既然我们已经建立了编程环境，接下来的章节将教授沿着工具链开始数据转换之旅所需的预备知识，首先从 Python 和 JavaScript 之间的语言桥梁开始。

^(1) SQLite 非常适合开发用途，无需在你的机器上运行服务器。

## 第 2 章 Python 与 JavaScript 之间的语言学习桥梁

本书可能最具雄心的方面在于它涉及两种编程语言。此外，它只要求你精通其中一种语言。这之所以可能，是因为 Python 和 JavaScript（JS）是相当简单的语言，且有很多共同之处。本章的目标是找出这些共同点，并利用它们在两种语言之间搭建一座学习桥梁，使得在一种语言中掌握的核心技能可以轻松地应用于另一种语言。

在展示了两种语言的关键相似之处和差异之后，我将展示如何为 Python 和 JS 设置学习环境。本章的大部分内容将处理核心语法和概念上的差异，然后介绍我在进行数据可视化工作时经常使用的一些模式和惯用法。

## 相似之处与差异

除了语法差异，Python 和 JavaScript 实际上有很多共同点。经过短暂的适应，两者之间的切换几乎可以无缝进行。^(1) 让我们从数据可视化开发者的角度来比较一下两者：

主要相似之处：

*   两者都不需要编译步骤即可工作（即它们是解释型语言）。

*   两者都可以使用交互式解释器，这意味着你可以输入代码行并立即看到结果。

*   两者都有[垃圾回收](https://en.wikipedia.org/wiki/Garbage_collection_(computer_science))机制，这意味着它们自动管理程序内存。

*   与 C(++)、Java 等语言相比，两者都没有头文件、包样板代码等。

*   两者都可以愉快地使用文本编辑器或轻量级 IDE 进行开发。

*   在两者中，函数都是一等公民，可以作为参数传递。

主要差异：

*   可能最大的差异在于 JavaScript 是[单线程和非阻塞的](http://bit.ly/1tADn8E)，使用异步 I/O。这意味着像文件访问这样简单的事情也需要使用[回调函数](https://developer.mozilla.org/en-US/docs/Glossary/Callback_function)，该函数传递给另一个函数，并在某些代码（通常是异步地）完成时被调用。

*   JS 主要用于 Web 开发，直到最近还局限于浏览器，^(2) 而 Python 则几乎无处不在。

*   JS 是 Web 浏览器中唯一的一等语言，Python 被排除在外。

*   Python 拥有全面的标准库，而 JS 只有一组有限的实用对象（例如 `JSON`、`Math`）。

*   Python 拥有相当经典的面向对象类，而 JS 使用原型对象。

*   JS 缺乏重量级的通用数据处理库。^(3)

这里的差异强调了本书需要双语的原因。JavaScript 在浏览器数据可视化领域的垄断地位需要一个传统的数据处理栈来补充。而 Python 拥有最好的数据处理栈。

## 与代码交互

Python 和 JavaScript 的一大优势在于，由于它们是即时解释的，你可以与它们进行交互。Python 的解释器可以从命令行运行，而 JavaScript 的解释器通常通过浏览器中的控制台访问，该控制台通常由内置开发工具提供。在本节中，我们将了解如何启动一个解释器会话并开始尝试你的代码。

# Python

目前最好的命令行 Python 解释器是 [IPython](http://ipython.org/)，它有三种形式：基本的终端版本、增强的图形版本和基于浏览器的笔记本。自 IPython 4.0 版本以来，后两者已被分离到 [Jupyter](https://jupyter.org/) 项目中。Jupyter notebook 是一项相当出色且相当新的创新，提供了一个基于浏览器的交互式计算环境。Notebook 的巨大优势在于会话持久性和网络访问的可能性。^(4) 能够轻松共享包含嵌入式数据可视化的编程会话，使得 notebook 成为一个极好的教学工具，也是恢复编程上下文的好方法。这就是为什么本书的 Python 章节都附带了 Jupyter notebook。




要启动 Jupyter notebook，只需在命令行运行 `jupyter` 即可。

```
$ jupyter notebook
[I 15:27:44.553 NotebookApp] Serving notebooks from local
directory:
...
[I 15:27:44.553 NotebookApp] http://localhost:8888/?token=5e09...
```

然后，在浏览器中打开指定的 URL（本例中为 `http://localhost:8888`），即可开始阅读或编写 Python notebooks。

## JavaScript

尝试 JavaScript 代码有很多选择，无需启动服务器，尽管后者也并不困难。因为 JavaScript 解释器内置于所有现代网络浏览器中，所以有许多网站允许你尝试 JavaScript 代码片段，同时结合 HTML 和 CSS 查看结果。[Codepen](https://codepen.io/accounts/signup/user/free) 是一个不错的选择。这些网站非常适合分享代码和尝试代码片段，通常只需点击几下鼠标就能添加 `D3.js` 等库。

如果你想尝试单行代码或查询实时代码的状态，基于浏览器的控制台是你的最佳选择。在 Chrome 中，你可以通过组合键 `Ctrl-Shift-J`（Mac 上为 `Command + Option + J`）访问控制台。除了尝试小型 JS 代码片段外，控制台还允许你深入查看作用域内的任何对象，揭示其方法和属性。这是查询实时对象状态和搜索错误的好方法。

使用在线 JavaScript 编辑器的一个缺点是失去了你喜爱的编辑环境的功能，例如代码检查、熟悉的键盘快捷键等（参见第 4 章）。在线编辑器往往比较基础，至少可以说是这样。如果你预计会进行大量的 JavaScript 工作，并且想使用你喜爱的编辑器，最好的选择是运行本地服务器。

首先，创建一个项目目录——例如命名为 `sandpit`——并添加一个包含 JS 脚本的最小 HTML 文件：

```
sandpit
├── index.xhtml
└── script.js
```

`index.xhtml` 文件只需几行代码，包含一个可选的 `div` 占位符，你可以在此基础上开始构建可视化效果或尝试一些 DOM 操作。

```
<!-- index.xhtml -->
<!DOCTYPE html>
<meta charset="utf-8">

<div id='viz'></div>

<script type="text/javascript" src="script.js" async></script>
```

然后，你可以在 `script.js` 文件中添加一些 JavaScript 代码：

```
// script.js
let data = [3, 7, 2, 9, 1, 11];
let sum = 0;
data.forEach(function(d){
    sum += d;
});

console.log('Sum = ' + sum);
// outputs 'Sum = 33'
```

在项目目录中使用 Python 的 `http` 模块启动开发服务器：

```
$ python -m http.server 8000
Serving HTTP on 0.0.0.0 port 8000 ...
```

然后在浏览器中打开 `http://localhost:8000`，按 `Ctrl-Shift-J`（OS X 上为 `Cmd-Opt-J`）访问控制台，你应该会看到图 2-1，显示了脚本的日志输出（更多细节请参见第 4 章）。

![dpj2 0201](img/dpj2_0201.png)

###### 图 2-1. 输出到 Chrome 控制台

既然我们已经了解了如何运行示例代码，让我们开始构建 Python 和 JavaScript 之间的桥梁。首先，我们将介绍两种语言在语法上的基本差异。正如你将看到的，这些差异相当小，很容易掌握。

# 基础桥接工作

在本节中，我将对比两种语言编程的基本要素。

## 风格指南、PEP 8 和 use strict

JavaScript 的风格指南有点自由散漫（人们通常默认使用像 React 这样的大型库所使用的风格），而 Python 则有一个专门的 Python 增强提案（PEP）。我建议熟悉 PEP-8，但不要完全受其约束。它在大多数事情上是正确的，但这里有一些个人选择的空间。这里有一个方便的在线检查器 [here](http://pep8online.com/)，它会发现任何违反 PEP-8 的行为。许多 Python 开发者正在转向 [Black Python 代码格式化工具](https://github.com/psf/black)，它根据 PEP-8 接管格式化工作。

在 Python 中，你应该使用四个空格来缩进代码块。JavaScript 没那么严格，但两个空格是最常见的缩进方式。

JavaScript 最近新增的一项功能（Ecmascript 5）是 `'use strict'` 指令，它强制执行严格模式。这种模式强制执行一些良好的 JavaScript 实践，包括捕获意外的全局声明，我强烈建议使用它。要使用它，只需将字符串放在函数或模块的顶部：

```
(function(foo){
  'use strict';
  // ...
}(window.foo = window.foo || {}));
```

## 驼峰命名法与下划线

JS 传统上使用驼峰命名法（例如 `processStudentData`）来命名变量，而 Python 根据 PEP-8，在其变量名中使用下划线（例如 `process_student_data`）（参见示例 2-3 和 2-4 的 B 部分）。按照惯例（在 Python 生态系统中，惯例比 JS 更重要），Python 使用大写的驼峰命名法来声明类（参见以下示例），常量使用大写字母，其他所有内容使用下划线：

```
FOO_CONST = 10
class FooBar(object): # ...
def foo_bar():
    baz_bar = 'some string'
```

## 导入模块，包含脚本

在代码中使用其他库，无论是自己的还是第三方的，都是现代编程的基础，这使得直到最近 JavaScript 才有专门的方法来做到这一点这一点更加令人惊讶。^(5) Python 有一个简单的导入系统，总体上运行良好。

JavaScript 方面的好消息是，自 Ecmascript 6 以来，JavaScript 已经解决了这个问题，增加了 `import` 和 `export` 语句用于封装模块。我们现在有了 JavaScript 模块（通常以 `.mjs` 为后缀），可以导入和导出封装的函数和对象，这是一个巨大的进步。在第 V 部分中，我们将看到使用这些模块是多么容易。

在熟悉 JS 的过程中，你可能希望使用 `script` 标签导入第三方库，这通常会将它们作为对象添加到全局命名空间中。例如，为了使用 D3，你需要在 HTML 入口文件（通常是 `index.xhtml`）中添加以下 script 标签：

```
<!DOCTYPE html>
<meta charset="utf-8">
  <script src="http://d3js.org/d3.v7.min.js"></script>
```

现在你可以这样使用 D3 库：

```
let r = d3.range(0, 10, 2)
console.log(r)
// out: [0, 2, 4, 6, 8]
```

Python 自带“开箱即用”的电池，提供了一套全面的库，涵盖从扩展数据容器（`collections`）到处理 CSV 文件族（`csv`）的所有内容。如果你想使用其中一个，只需使用 `import` 关键字导入即可：

```
In [1]: import sys

In [2]: sys.platform
Out[2]: 'linux'
```

如果你不想导入整个库或想使用别名，可以使用 `as` 和 `from` 关键字：

```
import pandas as pd
from csv import DictWriter, DictReader
from numpy import * 

df = pd.read_json('data.json')
reader = DictReader('data.csv')
md = median([12, 56, 44, 33])
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO1-1)

这会将模块中的所有变量导入当前命名空间，这几乎总是一个坏主意。其中一个变量可能会掩盖现有的变量，这违背了 Python 的最佳实践，即“显式优于隐式”。这条规则的一个例外是，如果你正在交互式地使用 Python 解释器。在这种有限的情况下，导入库中的所有函数以减少按键次数可能是有意义的；例如，如果你正在进行一些 Python 数学黑客工作，可以导入所有数学函数（`from math import *`）。

如果你导入一个非标准库，Python 会使用 `sys.path` 来尝试找到它。`sys.path` 包括：



*   包含导入模块的目录（当前目录）

*   `PYTHONPATH` 变量，包含一个目录列表

*   依赖于安装的默认路径，使用 `pip` 或 `easy_install` 安装的库通常会放置在此处

大型库通常会被打包，并划分为子模块。这些子模块通过点号表示法进行访问：

```python
import matplotlib.pyplot as plt
```

包是通过 `__init__.py` 文件从文件系统构建的，这些文件通常为空，如 示例 2-1 所示。`__init__.py` 文件的存在使得该目录对 Python 的导入系统可见。

##### 示例 2-1. 构建一个 Python 包

```
mypackage
├── __init__.py
...
├── core
│   └── __init__.py
│   ...
...
└── io
    ├── __init__.py
    └── api.py
    ...
    └── tests
        └── __init__.py
        └── test_data.py
        └── test_excel.py 
        ...
...
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO2-1)

你可以使用 `from mypackage.io.tests import test_excel` 来导入此模块。

你可以从根目录（即 示例 2-1 中的 `mypackage`）使用点号表示法访问 `sys.path` 上的包。`import` 的一个特殊情况是包内引用。示例 2-1 中的 `test_excel.py` 子模块可以绝对导入和相对导入 `mypackage` 包中的子模块：

```python
from mypackage.io.tests import test_data 
from . import test_data 
import test_data 
from ..io import api 
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO3-1)

从包的顶级目录绝对导入 `test_data.py` 模块。

![2](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO3-2)

显式（`. import`）和隐式相对导入。

![3](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO3-4)

从 `tests` 的兄弟包进行相对导入。

## JavaScript 模块

JavaScript 现在也有了模块，支持导入和导出封装的变量。JS 精选了其导入语法，使用了许多对 Python 开发者来说很熟悉的东西，但在我看来，它对此进行了改进。以下是简要概述：

假设我们有一个 JS 入口模块 `index.js`，它想使用 `lib` 目录中库模块 `libFoo.js` 的一些函数或对象。文件结构如下：

```
.
├── index.mjs
└── lib
    └── libFoo.mjs
```

在 `libFoo.mjs` 中，我们导出一个虚拟函数，并可以使用 `export default` 为模块导出单个对象，通常是一个包含例如实用方法的 API。

```javascript
// lib/libFoo.mjs
export let findOdds = (a) => {
  return a.filter(x => x%2)
}

let api = {findOdds} 

export default api
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO4-1)

一个使用简写属性名创建对象的例子，等同于 `{findOdds: findOdds}`

要从我们的索引模块导入导出的函数和对象，我们使用 `import` 语句，它允许我们导入默认的 api，或者使用花括号按名称选择导出的变量：

```javascript
// index.mjs
import api from './lib/libFoo.mjs'
import { findOdds } from './lib/libFoo.mjs'

let odds = findOdds([2, 4, 24, 33, 5, 66, 24])
console.log('Odd numbers: ', odds)

odds = api.findOdds([12, 43, 22, 39, 52, 21])
console.log('Odd numbers: ', odds)
```

JS 导入还支持别名，这可以极大地净化代码：

```javascript
// index.mjs
import api as foo from './lib/libFoo.mjs'
import { findOdds as odds } from './lib/libFoo.mjs'
// ...
```

如你所见，JavaScript 的导入和导出与 Python 的非常相似，尽管根据我的经验，它稍微更用户友好一些。你可以点击[这里](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export)查看导出的更多细节，点击[这里](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export)查看导入的更多细节。

## 保持命名空间整洁

在 Python 模块中定义的变量是封装的，这意味着除非你显式导入它们（例如，`from foo import baa`），否则你将通过点号表示法（例如，`foo.baa`）从导入模块的命名空间中访问它们。这种全局命名空间的模块化被公认为是一件非常好的事情，并且体现了 Python 的一个关键原则：显式语句优于隐式语句的重要性。在分析某人的 Python 代码时，你应该能够准确地看到一个类、函数或变量来自哪里。同样重要的是，保留命名空间限制了变量冲突或被遮蔽的可能性——随着代码库变大，这是一个潜在的重大问题。

过去，对 JavaScript 的主要批评之一（也是公正的批评）是它对命名空间约定过于随意。最突出的例子是，在函数外部声明的变量或缺少 `var` 关键字^(6)的变量是全局的，而不是局限于声明它们的脚本。在现代模块化的 JavaScript 中，通过导入和导出变量，你可以获得类似 Python 的封装。

JS 模块是相对较新的变革者——过去常用的一种模式（你很可能也会遇到）是创建一个自调用函数，以便将局部变量与全局命名空间隔离。这使得通过 `var` 声明的所有变量都局部于脚本/函数，防止它们污染全局命名空间。JavaScript 的 [`let`](https://stackoverflow.com/questions/762011/whats-the-difference-between-using-let-and-var) 关键字是块级作用域的，几乎总是比 `var` 更可取。任何你希望对其他脚本可用的对象、函数和变量都可以附加到全局命名空间中的一个对象上。

示例 2-2 展示了一种模块模式。样板式的头部和尾部（标记为 ![1](img/1.png) 和 ![3](img/3.png)）有效地创建了一个封装的模块。这种模式远非模块化 JavaScript 的完美解决方案，但在 Ecmascript 6 的专用导入系统被所有主要浏览器采用之前，据我所知，这是最好的折中方案。

##### 示例 2-2. JavaScript 的模块模式

```javascript
(function(nbviz) { 
    'use strict';
    // ...
    nbviz.updateTimeChart = function(data) {..} 
    // ...
}(window.nbviz = window.nbviz || {})); 
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO5-1)

接收全局 `nbviz` 对象。

![2](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO5-2)

将 `updateTimeChart` 方法附加到全局 `nbviz` 对象上，有效地*导出*它。

![3](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO5-3)

如果全局（window）命名空间中存在 `nbviz` 对象，则将其传递给模块函数；否则，将其添加到全局命名空间。

## 输出 “Hello World!”

迄今为止，任何编程语言最受欢迎的初始演示都是让它以某种形式打印或输出 “Hello World!”，所以让我们从 Python 和 JavaScript 的输出开始。

Python 的输出再简单不过了：

```python
print('Hello World!')
```

JavaScript 没有打印函数，但你可以将输出记录到浏览器控制台：

```javascript
console.log('Hello World!')
```

## 简单数据处理

了解语言差异的一个好方法是查看用两种语言编写的相同函数。示例 2-3 和 2-4 分别展示了 Python 和 JavaScript 中一个小型、人为设计的数据处理示例。我们将使用它们来比较 Python 和 JS 的语法，并用大写字母（A、B…）标记它们，以便比较代码块。



##### 示例 2-3. 使用 Python 进行简单的数据转换

```python
# A
student_data = [
    {'name': 'Bob', 'id':0, 'scores':[68, 75, 56, 81]},
    {'name': 'Alice', 'id':1,  'scores':[75, 90, 64, 88]},
    {'name': 'Carol', 'id':2, 'scores':[59, 74, 71, 68]},
    {'name': 'Dan', 'id':3, 'scores':[64, 58, 53, 62]},
]

# B
def process_student_data(data, pass_threshold=60,
                         merit_threshold=75):
    """ 对一些学生数据执行一些基本统计。 """

    # C
    for sdata in data:
        av = sum(sdata['scores'])/float(len(sdata['scores']))

        if av > merit_threshold:
            sdata['assessment'] = 'passed with merit'
        elif av >= pass_threshold:
            sdata['assessment'] = 'passed'
        else:
            sdata['assessment'] = 'failed'
        # D
        print(f"{sdata['name']}'s (id: {sdata['id']}) final assessment is:\
        {sdata['assessment'].upper()}")
        # 对于 3.7 之前的 Python 版本，旧式字符串格式化是等效的
        # print("%s's (id: %d) final assessment is: %s"%(sdata['name'],\
        # sdata['id'], sdata['assessment'].upper()))     sdata['name'], sdata['id'], sdata['assessment'].upper()))
        print(f"{sdata['name']}'s (id: {sdata['id']}) final assessment is:\
         {sdata['assessment'].upper()}")

        sdata['average'] = av

# E
if __name__ == '__main__':
    process_student_data(student_data)
```

##### 示例 2-4. 使用 JavaScript 进行简单的数据处理

```javascript
let studentData = [ 
    {name: 'Bob', id:0, 'scores':[68, 75, 76, 81]},
    {name: 'Alice', id:1, 'scores':[75, 90, 64, 88]},
    {'name': 'Carol', id:2, 'scores':[59, 74, 71, 68]},
    {'name': 'Dan', id:3, 'scores':[64, 58, 53, 62]},
];

// B
function processStudentData(data, passThreshold, meritThreshold){
    passThreshold = typeof passThreshold !== 'undefined'?\
    passThreshold: 60;
    meritThreshold = typeof meritThreshold !== 'undefined'?\
    meritThreshold: 75;

    // C
    data.forEach(function(sdata){
        let av = sdata.scores.reduce(function(prev, current){
            return prev+current;
        },0) / sdata.scores.length;

        if(av > meritThreshold){
            sdata.assessment = 'passed with merit';
        }
        else if(av >= passThreshold){
            sdata.assessment = 'passed';
        }
        else{
            sdata.assessment = 'failed';
        }
        // D
        console.log(sdata.name + "'s (id: " + sdata.id +
          ") final assessment is: " +
            sdata.assessment.toUpperCase());
        sdata.average = av;
    });

}

// E
processStudentData(studentData);
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO6-1)

请注意对象键中刻意且有效的不一致性：有些加了引号，有些没有。

## 字符串构造

示例 2-3 和 2-4 中的 D 部分展示了向控制台或终端打印输出的标准方式。JavaScript 没有 `print` 语句，但会通过 `console` 对象将日志输出到浏览器的控制台。

```javascript
console.log(sdata.name + "'s (id: " + sdata.id +
  ") final assessment is: " + sdata.assessment.toUpperCase());
```

请注意，整型变量 `id` 被强制转换为字符串，从而允许连接。Python 不执行这种隐式强制转换，因此尝试以这种方式将字符串与整数相加会导致错误。相反，需要通过 `str` 或 `repr` 函数之一显式转换为字符串形式。

在 示例 2-3 的 A 部分中，输出字符串是使用 C 类型格式化构造的。字符串（`%s`）和整数（`%d`）占位符由一个最终的元组（`%(…)`）提供：

```python
print("%s's (id: %d) final assessment is: %s"
  %(sdata['name'], sdata['id'], sdata['assessment'].upper()))
```

如今，我很少使用 Python 的 `print` 语句，而是选择功能更强大、更灵活的 `logging` 模块，这将在下面的代码块中演示。它使用起来需要多花一点功夫，但这是值得的。日志记录使你能够灵活地将输出定向到文件和/或屏幕，调整日志级别以优先处理某些信息，以及许多其他有用的功能。请在此处查看详细信息[此处](https://docs.python.org/3/howto/logging.xhtml)。

```python
import logging
logger = logging.getLogger(__name__) 
//...
logger.debug('Some useful debugging output')
logger.info('Some general information')

// IN INITIAL MODULE
logging.basicConfig(level=logging.DEBUG) 
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO7-1)

创建一个以本模块命名的日志记录器。

![2](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO7-2)

你可以设置日志级别，以及一个输出文件（而不是默认的屏幕输出）。

## 显著空白与花括号

与 Python 最相关的语法特性是显著空白。像 C 和 JavaScript 这样的语言使用空白是为了可读性，并且可以很容易地压缩成一行，^(7) 而在 Python 中，前导空格用于表示代码块，移除它们会改变代码的含义。维护正确代码对齐所需的额外努力，通过提高可读性得到了充分的补偿——你阅读代码的时间远比编写代码的时间长，而 Python 易于阅读可能是其库生态系统如此健康的主要原因。四个空格几乎是强制性的（参见 PEP 8），我个人偏好所谓的 *软制表符*，即你的编辑器插入（和删除）多个空格而不是一个制表符。^(8)

在下面的代码中，`return` 语句的缩进按惯例必须是四个空格：^(9)

```python
def doubler(x):
    return x * 2
# |<-this spacing is important
```

JavaScript 不关心语句和变量之间的空格数量，它使用花括号来标记代码块，此代码中的两个 doubler 函数是等效的：

```javascript
let doubler = function(x){
  return x * 2;
}

let doubler=function(x){return x*2;}
```

人们大谈 Python 的空白，但我认识的大多数优秀程序员都会设置他们的编辑器来强制执行缩进的代码块和一致的外观。Python 只是强制执行了这种良好的实践。而且，重申一下，我相信 Python 代码极高的可读性对其极其健康的生态系统的贡献，与其简单的语法一样大。

## 注释和文档字符串

要向代码添加注释，Python 使用井号，*#*：

```python
# ex.py, a single informative comment

data = {} # Our main data-ball
```

相比之下，JavaScript 使用 C 语言的惯例，即双反斜杠（*//*）或 */* … */* 用于多行注释：

```javascript
// script.js, a single informative comment
/* A multiline comment block for
function descriptions, library script
headers, and the like */
let data = {}; // Our main data-ball
```

除了注释之外，为了保持其可读性和透明性的哲学，Python 按惯例拥有文档字符串（docstrings）。示例 2-3 中的 `process_student_data` 函数顶部有一行三引号文本，它将自动分配给函数的 `__doc__` 属性。你也可以使用多行文档字符串。

```python
def doubler(x):
    """This function returns double its input."""
    return 2 * x

def sanitize_string(s):
    """This function replaces any string spaces
    with '-' after stripping any whitespace
    """
    return s.strip().replace(' ', '-')
```



文档字符串是一个值得养成的好习惯，尤其是在团队协作时。大多数优秀的 Python 编辑工具集都能理解它们，诸如[*Sphinx*](http://sphinx-doc.org/)之类的自动文档生成库也会使用它们。字符串字面量形式的文档字符串可以通过函数或类的`doc`属性访问。

## 声明变量：let、var

JavaScript 使用`let`或`var`来声明变量。一般来说，`let`几乎总是正确的选择。

严格来说，JS 语句应该以分号结尾，这与 Python 使用换行符不同。你会看到一些省略分号的例子，现代浏览器通常也能正确处理。只有少数边缘情况可能需要使用分号（例如，它可能会干扰移除空白的代码压缩器和混淆器），但总的来说，我认为省略分号带来的代码整洁和可读性提升是值得的权衡。

### 提示

JavaScript 有*变量提升*机制，这意味着用`var`声明的变量会在任何其他代码之前被处理。这意味着在函数的任何位置声明它们都等同于在顶部声明。这可能导致奇怪的错误和混淆。将`var`显式地放在顶部可以避免这个问题，但更好的做法是使用现代的`let`进行块级作用域声明。

## 字符串与数字

学生数据中使用的*名称*字符串（参见示例 2-3 和 2-4 的 A 部分）在 JavaScript 中将被解释为 UCS-2（Unicode UTF-16 的父集），^(10)而在 Python 3 中则被解释为 Unicode（默认为 UTF-8）。^(11)

两种语言都允许使用单引号和双引号来表示字符串。如果你想在字符串中包含单引号或双引号，可以用另一种引号将其括起来，如下所示：

```
pub_name = "The Brewer's Tap"
```

示例 2-4 A 部分中的`scores`存储为 JavaScript 唯一的数值类型：双精度 64 位（IEEE 754）浮点数。虽然 JavaScript 有一个`parseInt`转换函数，但当用于浮点数时，^(12)它实际上只是一个舍入运算符，类似于`floor`。解析后的`number`类型仍然是`number`：

```
let x = parseInt(3.45); // 'cast' x to 3
typeof(x); // "number"
```

Python 有两种数值类型：32 位的`int`（学生分数被转换为此类型）和`float`（等同于 JS 的`number`，采用 IEEE 754 标准）。这意味着 Python 可以表示任何整数，而 JavaScript 则更受限制。^(13) Python 的类型转换会改变类型：

```
foo = 3.4 # type(foo) -> float
bar = int(3.4) # type(bar) -> int
```

Python 和 JavaScript 数字的优点在于它们易于使用，并且通常能按预期工作。如果你需要更高效的数值处理，Python 有*NumPy*库，它允许对数值类型进行精细控制（你将在第 7 章了解更多关于 NumPy 的内容）。在 JavaScript 中，除了一些前沿项目，你基本上只能使用 64 位浮点数。

## 布尔值

Python 与 JavaScript 和 C 类语言在使用命名布尔运算符方面有所不同。除此之外，它们的工作方式基本符合预期。下表给出了比较：

| **Python** | `bool` | `True` | `False` | `not` | `and` | `or` |

| **JavaScript** | `boolean` | `true` | `false` | `!` | `&&` | &#124;&#124; |

Python 大写的`True`和`False`对任何 JavaScript 开发者来说都是一个明显的陷阱，反之亦然，但任何优秀的语法高亮工具和代码检查工具都应该能捕捉到这一点。

Python 和 JavaScript 的`and`/`or`表达式并不总是返回布尔值 true 或 false，而是返回其中一个参数的结果，该结果当然可能是布尔值。表 2-1 展示了这是如何工作的，以 Python 为例进行说明。

表 2-1\. Python 的布尔运算符

| 运算 | 结果 |

| --- | --- |

| x or y | 如果 x 为假，则 y，否则 x |

| x and y | 如果 x 为假，则 x，否则 y |

| not x | 如果 x 为假，则`True`，否则`False` |

这一特性允许进行一些偶尔有用的变量赋值：

```
rocket_launch = True
(rocket_launch == True and 'All OK') or 'We have a problem!'
Out:
'All OK'

rocket_launch = False
(rocket_launch == True and 'All OK') or 'We have a problem!'
Out:
'We have a problem!'
```

## 数据容器：字典、对象、列表、数组

粗略地说，JavaScript 的`对象`可以像 Python 的`字典`一样使用，而 Python 的`列表`可以像 JavaScript 的数组一样使用。Python 还有一个元组容器，其功能类似于不可变列表。以下是一些示例：

```
# Python
d = {'name': 'Groucho', 'occupation': 'Ruler of Freedonia'}
l = ['Harpo', 'Groucho', 99]
t = ('an', 'immutable', 'container')
```

```
// JavaScript
d = {'name': 'Groucho', 'occupation': 'Ruler of Freedonia'}
l = ['Harpo', 'Groucho', 99]
```

如示例 2-3 和 2-4 的 A 部分所示，虽然 Python 的`字典`键必须是带引号的字符串（或可哈希类型），但 JavaScript 允许在属性是有效标识符（即不包含空格和连字符等特殊字符）时省略引号。因此，在我们的`studentData`对象中，JS 会隐式地将属性`'name'`转换为字符串形式。

学生数据的声明看起来几乎相同，在实践中，使用方式也几乎相同。需要注意的关键区别是，虽然 JS `studentData`中花括号括起来的容器看起来像 Python 的`字典`，但它们实际上是 JS [对象](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_Objects)的简写声明，这是一种略有不同的数据容器。

在 JS 数据可视化中，我们倾向于使用对象数组作为主要数据容器，这里的 JS 对象的功能与 Python 开发者的预期非常相似。事实上，如下面的代码所示，我们获得了点表示法和键字符串访问的双重优势，在适用的情况下优先使用点表示法（键包含空格或连字符时需要带引号的字符串）：

```
let foo = {bar:3, baz:5};
foo.bar; // 3
foo['baz']; // 5, 与 Python 相同
```

值得注意的是，尽管它们可以像 Python 字典一样使用，但 JavaScript 对象远不止是容器（除了字符串和数字等原始类型，JavaScript 中几乎所有东西都是对象）。^(14) 但在你看到的大多数数据可视化示例中，它们的使用方式与 Python 的`字典`非常相似。

表 2-2 转换了基本的列表操作。

表 2-2\. 列表与数组

| JavaScript 数组 (a) | Python 列表 (l) |

| --- | --- |

| `a.length` | `len(l)` |

| `a.push(item)` | `l.append(item)` |

| `a.pop()` | `l.pop()` |

| `a.shift()` | `l.pop(0)` |

| `a.unshift(item)` | `l.insert(0, item)` |

| `a.slice(start, end)` | `l[start:end]` |

| `a.splice(start, howMany, i1, …)` | `l[start:end] = [i1, …]` |

## 函数

示例 2-3 和 2-4 的 B 部分展示了一个函数声明。Python 使用`def`来表示函数：

```
def process_student_data(data, pass_threshold=60,
                         merit_threshold=75):
    """ Perform some basic stats on some student data. """
    ...
```

而 JavaScript 使用`function`：

```
function processStudentData(data, passThreshold=60, meritThreshold=75){
    ...
}
```

两者都有一个参数列表。在 JS 中，函数代码块由花括号*{ … }*表示；在 Python 中，代码块由冒号和缩进定义。

JS 还有一种定义函数的替代方式，称为*函数表达式*，你可能会在示例中看到：

```
let processStudentData = function( ...){...}
```

现在还有一种更简短的形式，正变得越来越流行：



```
let processStudentData = ( ...) => {...}
```

这些差异非常细微，目前无需过分担忧。^(15)

函数参数是 Python 处理得比 JavaScript 更为精妙的一个领域。正如你在 `process_student_data`（示例 2-3 中的 B 部分）中所见，Python 允许为参数设置默认值。而在 JavaScript 中，函数调用中未使用的所有参数都被声明为 *undefined*。

## 迭代：for 循环与函数式替代方案

示例 2-3 和 示例 2-4 中的 C 部分展示了 Python 和 JavaScript 之间的第一个关键区别：它们对 for 循环的处理方式。

Python 的 `for` 循环简单、直观，并且对任何迭代器（如数组和 `dict`）都有效。使用 `dict` 时有一个需要注意的地方：标准迭代是按键（key）进行的，而不是按项（items）。例如：

```
foo = {'a':3, 'b':2}
for x in foo:
    print(x)
# outputs 'a' 'b'
```

要迭代键值对，请使用 `dict` 的 `items` 方法，如下所示：

```
for x in foo.items():
    print(x)
# outputs key-value tuples ('a', 3) ('b' 2)
```

为了方便，你可以在 `for` 语句中直接赋值键和值。例如：

```
for key, value in foo.items():
```

因为 Python 的 `for` 循环适用于任何具有正确迭代器机制的对象，所以你可以做一些很酷的事情，比如逐行遍历文件：

```
for line in open('data.txt'):
    print(line)
```

对于从 Python 转过来的人来说，JS 的 for 循环相当糟糕且不直观。这里有一个例子：

```
for(let i in ['a', 'b', 'c']){
  console.log(i)
}
// outputs 1, 2, 3
```

JS 的 `for .. in` 返回的是数组项的索引，而不是项本身。更糟糕的是，对于 Python 开发者来说，迭代顺序是不保证的，因此索引可能以非连续的顺序返回。

在 Python 和 JS 的 `for` 循环之间切换远非无缝，需要你时刻保持专注。好消息是，如今你几乎不需要使用 JS 的 `for` 循环。事实上，我几乎从未发现有此必要。这是因为 JS 最近获得了一些非常强大的、一等公民的函数式能力，它们比 Python 具有更强的表达力，且更不易引起混淆，一旦你习惯了它们，很快就会变得不可或缺。^(16)

示例 2-4 中的 C 部分演示了 `forEach()`，这是现代 JavaScript 数组可用的 *函数式* 方法之一。^(17) `forEach()` 遍历数组的项，并将它们依次传递给在第一个参数中定义的匿名回调函数进行处理。这些函数式方法真正的表达力来自于将它们链接起来（如 map、filter 等），但即便如此，我们已经拥有了更清晰、更优雅的迭代方式，摒弃了旧式笨拙的簿记工作。

回调函数接收当前值和原始数组作为可选的第二个参数。

```
data.forEach(function(currentValue, index){...})
```

直到最近，即使是迭代对象的键值对也相当棘手。与 Python 的 `dict` 不同，对象可能从原型链继承属性，因此你必须使用 `hasOwnProperty` 守卫来过滤掉这些属性。你很可能会遇到这样的代码：

```
let obj = {a:3, b:2, c:4};
for (let prop in obj) {
  if( obj.hasOwnProperty( prop ) ) {
    console.log("o." + prop + " = " + obj[prop]);
  }
}
// out: o.a = 3, o.b = 2, o.c = 4
```

虽然 JS 数组有一套原生的函数式迭代器方法（`map`、`reduce`、`filter`、`every`、`sum`、`reduceRight`），但 `Object`——在其作为伪字典的角色下——却没有。好消息是，`Object` 类最近获得了一些有用的附加方法来填补这一空白。因此，你可以使用 `entries` 方法来迭代键值对：

```
let obj = {a:3, b:2, c:4};
for (const [key, value] of Object.entries(object1)) {
  console.log(`${key}: ${value}`); 
}
// out: a: 3
//      b: 2 ...
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO8-1)

请注意用于打印变量的字符串模板形式 `${foo}`。

## 条件语句：if, else, elif, switch

示例 2-3 和 示例 2-4 中的 C 部分展示了 Python 和 JavaScript 条件语句的实际应用。除了 JavaScript 使用花括号外，这些语句非常相似；唯一的真正区别是 Python 额外的 `elif` 关键字，它是 `else if` 的便捷组合。

尽管被广泛要求，Python 并没有大多数高级语言中的 `switch` 语句。JS 有，允许你这样做：

```
switch(expression){
  case value1:
    // execute if expression === value1
    break; // optional end expression
  case value2:
    //...
  default:
    // if other matches fail
}
```

对 Python 开发者来说的好消息是，从 3.10 版本开始，Python 获得了一个非常强大的模式匹配条件语句，它可以作为 `switch` 语句使用，但能做[更多事情](https://towardsdatascience.com/pattern-matching-in-python-3-10-6124ff2079f0)。因此，我们可以这样做来在不同情况间切换：

```
for value in [value1, value2, value3]:
    match value:
        case value1:
            # do foo
        case value2:
            # do baa
        case value3:
            # do baz
```

## 文件输入与输出

基于浏览器的 JavaScript 没有真正的文件输入与输出（I/O）等价物，但 Python 的文件 I/O 简单至极：

```
# READING A FILE
f = open("data.txt") # open file for reading

for line in f: # iterate over file lines
    print(line)

lines = f.readlines() # grab all lines in file into array
data = f.read() # read all of file as single string

# WRITING TO A FILE
f = open("data.txt", 'w')
# use 'w' to write, 'a' to append to file
f.write("this will be written as a line to the file")
f.close() # explicitly close the file
```

一个非常推荐的最佳实践是在打开文件时使用 Python 的 `with`、`as` 上下文管理器。这确保了在离开代码块时文件会自动关闭，本质上为 `try`、`except`、`finally` 代码块提供了[语法糖](https://en.wikipedia.org/wiki/Syntactic_sugar)。以下是使用 `with`、`as` 打开文件的方法：

```
with open("data.txt") as f:
    lines = f.readlines()
    ...
```

然而，JavaScript 确实有一个大致类似的 `fetch` 方法，用于根据 URL 从网络获取资源。因此，要从网站服务器的 *static/data* 目录获取数据集，你可以这样做：

```
fetch('/static/data/nobel_winners.json')
  .then(function(response) {
  console.log(response.json())
})
Out:
[{name: 'Albert Einstein', category: 'Physics'...},]
```

[Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) 在 Mozilla 上有详尽的文档。

## 类与原型

可能比其他任何主题都更令人困惑的是 JavaScript 选择原型而非经典类作为其主要面向对象编程（OOP）元素。这确实需要 Python 开发者进行一些适应，因为在 Python 中类无处不在，但根据我的经验，这个学习曲线很短且相当平缓。

我记得，当我第一次开始涉足像 C++ 这样更高级的语言时，曾迷恋于 OOP 的承诺，特别是基于类的继承。多态性风靡一时，Shape 类被子类化为矩形和椭圆，而这些又被进一步子类化为更具体的正方形和圆形。



没过多久我就意识到，教科书中那种清晰的类划分在实际编程中很少见，试图平衡通用和特定的 API 很快就会变得困难重重。从这个意义上说，我认为组合和混入作为编程概念，比试图扩展子类化要有用得多，并且我经常通过使用函数式编程技术来避免所有这些问题，尤其是在 JavaScript 中。尽管如此，类/原型的区别是这两种语言之间一个明显的差异，你越理解其细微差别，你的代码就会写得越好。^(18)

Python 的类是相当简单的东西，和这门语言的大部分特性一样，易于使用。如今我倾向于将它们视为一种方便的方式来封装数据并提供便捷的 API，很少将子类化扩展到超过一代。这里有一个简单的例子：

```python
class Citizen(object):

    def __init__(self, name, country): 
        self.name = name
        self.country = country

     def __str__(self): 
        return f'Citizen {self.name} from {self.country}'

     def print_details(self):
         print(f'Citizen {self.name} from {self.country}')

groucho = Citizen('Groucho M.', 'Freedonia') 
print(groucho) # or groucho.print_details()
# Out:
# Citizen Groucho M. from Freedonia
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO9-1)

Python 类有许多双下划线的特殊方法，`__init__`是最常见的，在类实例创建时被调用。所有实例方法都有一个显式的第一个参数`self`（你可以用其他名字，但这是个非常糟糕的主意），它指向实例本身。在这个例子中，我们用它来设置`name`和`country`属性。

![2](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO9-2)

你可以重写类的字符串方法，该方法在对实例调用`print`函数时使用。

![3](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO9-3)

创建一个新的`Citizen`实例，并用`name`和`country`进行初始化。

Python 遵循一种相当经典的类继承模式。这很容易做到，这可能就是为什么 Python 程序员大量使用它的原因。让我们自定义`Citizen`类，创建一个（诺贝尔奖）`Winner`类，增加几个额外的属性：

```python
class Winner(Citizen):

    def __init__(self, name, country, category, year):
        super().__init__(name, country) 
        self.category = category
        self.year = year

    def __str__(self):
        return 'Nobel winner %s from %s, category %s, year %s'\
        %(self.name, self.country, self.category,\
        str(self.year))

w = Winner('Albert E.', 'Switzerland', 'Physics', 1921)
w.print_details()
# Out:
# Nobel prize-winner Albert E. from Switzerland, category Physics,
# year 1921
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO10-1)

我们想要重用超类`Citizen`的`__init__`方法，将这个`Winner`实例作为`self`传递。`super`方法从其第一个参数开始，沿着继承树向上一级，将第二个参数作为实例传递给类实例方法。

我认为我读过的关于 JavaScript 原型与经典类之间关键区别的最好的文章是 Reginald Braithwaite 的[“OOP, JavaScript, and so-called Classes”](http://raganwald.com/2015/05/11/javascript-classes.xhtml)。这段引文很好地总结了类和原型之间的区别：

> 原型和类之间的区别类似于样板房和房屋蓝图之间的区别。

当你实例化一个 C++或 Python 类时，会遵循一个蓝图，创建一个对象并调用其继承树中的各种构造函数。换句话说，你从零开始，构建一个漂亮、全新的类实例。

使用 JavaScript 原型时，你从一个样板房（对象）开始，它有房间（方法）。如果你想要一个新的客厅，你可以用颜色更好的东西替换旧的。如果你想要一个新的温室，那就建一个扩展部分。但你不是从蓝图开始从头构建，而是调整和扩展现有的对象。

在了解了这些必要的理论，并记住对象继承虽然有用但在数据可视化中并非无处不在之后，让我们来看一个简单的 JavaScript 原型对象，见示例 2-5。

##### 示例 2-5. 一个简单的 JavaScript 对象

```javascript
let Citizen = function(name, country){ 
  this.name = name; 
  this.country = country;
};

Citizen.prototype = { 
  logDetails: function(){
    console.log(`Citizen ${this.name} from ${this.country}`);
  }
};

let c = new Citizen('Groucho M.', 'Freedonia'); 

c.logDetails();
Out:
Citizen Groucho M. from Freedonia

typeof(c) # object
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO11-1)

这个函数本质上是一个初始化器，由`new`操作符调用。

![2](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO11-2)

`this`是对函数*调用上下文*的隐式引用。目前，它的行为符合预期，尽管它看起来有点像 Python 的`self`，但两者有很大不同，我们稍后会看到。

![3](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO11-3)

这里指定的方法将覆盖继承链上的任何原型方法，并被从`Citizen`派生的任何对象继承。

![4](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO11-4)

`new`用于创建一个新对象，将其原型设置为`Citizen`构造函数的原型，然后在新对象上调用`Citizen`构造函数。

JavaScript 最近获得了一些[语法糖](https://en.wikipedia.org/wiki/Syntactic_sugar)，允许声明类。这本质上是将基于对象的形式（见示例 2-5）包装成对来自`class`语言（如`Java`和`C#`）的程序员来说更熟悉的形式。我认为可以公平地说，类在前端、基于浏览器的 JavaScript 中并没有真正流行起来，因为它们在一定程度上被强调可重用组件的新框架（例如 React、Vue、Svelte）所取代。以下是我们如何实现示例 2-5 中所示的`Citizen` `Object`：

```javascript
class Citizen {
  constructor(name, country) {
    this.name = name
    this.country = country
  }

  logDetails() {
    console.log(`Citizen ${this.name} from ${this.country}`)
  }
}

const c = new Citizen('Groucho M.', 'Freedonia')
```

我包含了示例 2-5，它展示了 JavaScript 对象实例化中的`new`，因为你会经常遇到它的使用。但这种语法已经有点笨拙，当你尝试做继承时会变得更糟。Ecmascript 5 引入了`Object.create`方法，这是一种更好的创建对象和实现继承的方式。我建议在你自己的代码中使用它，但`new`可能会在一些第三方库中出现。

让我们使用`Object.create`来创建一个`Citizen`及其继承者`Winner`。需要强调的是，JavaScript 有很多种方法可以做到这一点，但示例 2-6 展示了我找到的最简洁的方法，也是我个人的模式。

##### 示例 2-6. 使用 Object.create 进行原型继承



```
let Citizen = { 
    setCitizen: function(name, country){
        this.name = name;
        this.country = country;
        return this;
    },
    printDetails: function(){
        console.log('Citizen ' + this.name + ' from ',\
        + this.country);
    }
};

let Winner = Object.create(Citizen);

Winner.setWinner = function(name, country, category, year){
    this.setCitizen(name, country);
    this.category = category;
    this.year = year;
    return this;
};

Winner.logDetails = function(){
    console.log('Nobel winner ' + this.name + ' from ' +
    this.country + ', category ' + this.category + ', year ' +
    this.year);
};

let albert = Object.create(Winner)
    .setWinner('Albert Einstein', 'Switzerland', 'Physics', 1921);

albert.logDetails();
// Out:
// Nobel winner Albert Einstein from Switzerland, category
// Physics, year 1921
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO12-1)

`Citizen` 现在是一个对象，而不是一个构造函数。可以将其视为任何新建筑（如 `Winner`）的基础房屋。

需要重申的是，原型继承在 JavaScript 数据可视化中并不常见，尤其是对于强调声明式和函数式模式的 D3 这个庞然大物，它使用*原始的*、未封装的数据在网页上留下印记。

关于类与原型的复杂比较到此结束，本节关于基本语法差异的内容也告一段落。现在，让我们来看一些在 Python 和 JS 数据可视化工作中常见的模式。

# 实践中的差异

了解 JS 和 Python 之间的语法差异很重要，但值得庆幸的是，它们的语法相似性更为突出。命令式编程的核心要素——循环、条件语句、数据声明和操作——大同小异。在数据处理和数据可视化这个专门领域尤其如此，因为这些语言的一等函数特性允许使用常见的惯用法。

以下是从数据可视化从业者的角度，列出的一些在 Python 和 JavaScript 中常见的重要模式和惯用法，虽然不够全面。在可能的情况下，会给出两种语言之间的翻译。

## 方法链

一个常见的 JavaScript 惯用法是*方法链*，由其最受欢迎的库 jQuery 普及，并在 D3 中广泛使用。方法链涉及从对象自身的方法返回该对象，以便使用点表示法在结果上调用另一个方法：

```
let sel = d3.select('#viz')
    .attr('width', '600px') 
    .attr('height', '400px')
    .style('background', 'lightgray');
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO13-1)

`attr` 方法返回调用它的 D3 选择，然后用于调用另一个 `attr` 方法。

方法链在 Python 中并不常见，Python 通常提倡每行一条语句，以保持简洁性和可读性。

## 列举列表

在遍历列表的同时跟踪项目的索引通常很有用。Python 有一个非常方便的内置 `enumerate` 函数，正是为此而生：

```
names = ['Alice', 'Bob', 'Carol']

for i, n in enumerate(names):
    print(f'{i}: {n}')

#Out:
#0: Alice
#1: Bob
#2: Carol
```

JavaScript 的列表方法，如 `forEach` 以及函数式的 `map`、`reduce` 和 `filter`，会将迭代的项目及其索引提供给回调函数：

```
let names = ['Alice', 'Bob', 'Carol'];

names.forEach(function(n, i){
    console.log(i + ': ' + n);
});

Out:
0: Alice
1: Bob
2: Carol
```

## 元组解包

Python 初学者遇到的第一个很酷的技巧之一就是使用元组解包来交换变量：

```
(a, b) = (b, a)
```

注意括号是可选的。这可以用于更实际的目的，例如减少临时变量的使用，比如在 [Fibonacci 函数](https://en.wikipedia.org/wiki/Fibonacci_number)中：

```
def fibonacci(n):
    x, y = 0, 1
    for i in range(n):
        print(x)
        x, y = y, x + y
# fibonacci(6) -> 0, 1, 1, 2, 3, 5
```

如果你想忽略解包后的某个变量，可以使用下划线：

```
winner = 'Albert Einstein', 'Physics', 1921, 'Swiss'

name, _, _, nationality = winner 
print(f'{name}, {nationality}')
# Albert Einstein, Swiss
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO14-1)

Python 3 有一个 [*运算符](https://treyhunner.com/2018/03/tuple-unpacking-improves-python-code-readability/)，在这种情况下，我们可以用 `name, *_, nationality = winner` 来解包变量。

JavaScript 语言正在快速发展，最近获得了一些非常强大的[解构赋值能力](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)。通过添加*展开运算符*（`...`），这使得一些非常简洁的数据操作成为可能：

```
let a, b, rem 

[a, b] = [1, 2]
// swap variables
[a, b] = [b, a]
// using the spread-operator
[a, b, ...rem] = [1, 2, 3, 4, 5, 6,] // rem = [3, 4, 5, 6]
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO15-1)

与 Python 不同，你仍然需要声明要使用的任何变量。

## 集合

Python 最有用的“内置电池”之一是 `collections` 模块。它提供了一些专门的容器数据类型来扩展 Python 的标准集合。它有一个 `deque`，提供了一个类似列表的容器，支持在两端快速追加和弹出；一个 `OrderedDict`，它记住条目添加的顺序；一个 `defaultdict`，它提供了一个工厂函数来设置字典的默认值；以及一个用于计算可哈希对象的 `Counter` 容器等等。我发现自己经常使用后三个。这里有几个例子：

```
from collections import Counter, defaultdict, OrderedDict

items = ['F', 'C', 'C', 'A', 'B', 'A', 'C', 'E', 'F']

cntr = Counter(items)
print(cntr)
cntr['C'] -=1
print(cntr)
Out:
Counter({'C': 3, 'A': 2, 'F': 2, 'B': 1, 'E': 1})
Counter({'A': 2, 'C': 2, 'F': 2, 'B': 1, 'E': 1})

d = defaultdict(int) 

for item in items:
    d[item] += 1 

d
Out:
defaultdict(<type 'int'>, {'A': 2, 'C': 3, 'B': 1, 'E': 1, 'F': 2})

OrderedDict(sorted(d.items(), key=lambda i: i[1])) 
Out:
OrderedDict([('B', 1), ('E', 1), ('A', 2), ('F', 2), ('C', 3)]) 
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO16-1)

将字典的默认值设置为整数，默认值为 0。

![2](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO16-2)

如果项目键不存在，其值将被设置为默认值 0，然后在此基础上加 1。

![3](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO16-3)

获取字典 `d` 中的项目列表作为键值元组对，使用整数值进行排序，然后使用排序后的列表创建一个 `OrderedDict`。

![4](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO16-4)

`OrderedDict` 记住了项目添加时的（排序后）顺序。

你可以从[这里](https://docs.python.org/3/library/collections.xhtml)获取更多关于 `collections` 模块的详细信息。

如果你想使用更传统的 JavaScript 库来复制 Python 的一些 `collections` 功能，Underscore（或其功能上完全相同的替代品 lodash^(20））是一个不错的起点。这些库提供了一些增强的函数式编程实用程序。让我们快速看看这个非常方便的工具。

## Underscore



Underscore 可能是继无处不在的 jQuery 之后最受欢迎的 JavaScript 库，它为 JavaScript 数据可视化程序员提供了一整套函数式编程工具。使用 Underscore 最简单的方法是通过内容分发网络（CDN）远程加载它（这些加载会被浏览器缓存，使得常用库的加载非常高效），如下所示：

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/
             underscore.js/1.13.1/underscore-min.js"></script>
```

Underscore 拥有大量有用的函数。例如，有一个 `countBy` 方法，其用途与我们刚才讨论的 Python `collections` 计数器相同：

```javascript
let items = ['F', 'C', 'C', 'A', 'B', 'A', 'C', 'E', 'F'];

_.countBy(items) 
Out:
Object {F: 2, C: 3, A: 2, B: 1, E: 1}
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO17-1)

现在你明白为什么这个库叫 Underscore 了。

正如我们将看到的，现代 JavaScript 中原生函数方法（`map`、`reduce`、`filter`）和用于数组的 `forEach` 迭代器的引入，使得 Underscore 稍微不那么不可或缺了，但它仍然有一些很棒的工具来增强原生 JS。通过一点链式调用，你可以生成极其简洁但功能强大的代码。Underscore 是我接触 JavaScript 函数式编程的入门，其中的惯用法在今天依然很有吸引力。在这里查看 Underscore 的工具库[列表](http://underscorejs.org/)。

让我们看看 Underscore 的实际应用，处理一个更复杂的任务：

```javascript
journeys = [
  {period:'morning', times:[44, 34, 56, 31]},
  {period:'evening', times:[35, 33],},
  {period:'morning', times:[33, 29, 35, 41]},
  {period:'evening', times:[24, 45, 27]},
  {period:'morning', times:[18, 23, 28]}
];

let groups = _.groupBy(journeys, 'period');
let mTimes = _.pluck(groups['morning'], 'times');
mTimes = _.flatten(mTimes); 
let average = function(l){
  let sum = _.reduce(l, function(a,b){return a+b},0);
  return sum/l.length;
};
console.log('Average morning time is ' + average(mTimes));
Out:
Average morning time is 33.81818181818182
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO18-1)

我们的早晨时间数组的数组（`[[44, 34, 56, 31], [33…]]`）需要被*扁平化*成一个单一的数字数组。

## 函数式数组方法与列表推导式

自从 Ecmascript 5 为 JavaScript 数组添加了函数式方法以来，我发现自己使用 Underscore 的次数大大减少了。我想从那以后我就没用过传统的 `for` 循环了，考虑到 JS `for` 循环的丑陋，这是一件非常好的事情。

一旦你习惯了函数式地处理数组，就很难考虑回到过去了。结合 JS 的匿名函数，它使得编程非常流畅和富有表现力。这也是一个方法链显得非常自然的领域。让我们看一个高度人为的例子：

```javascript
let nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

let sum = nums.filter(function(o){ return o%2 }) 
  .map(function(o){ return o * o}) 
  .reduce(function(total, current){return total + next}); 

console.log('Sum of the odd squares is ' + sum);
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO19-1)

过滤列表以获取奇数（即，对模（`%`）2 运算返回 `1`）。

![2](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO19-2)

`map` 通过对每个成员应用一个函数来生成一个新列表（即，`[1, 3, 5…]` → `[1, 9, 25…]`）。

![3](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO19-3)

`reduce` 按顺序处理映射后的结果列表，提供当前（在这种情况下是求和后的）值（`total`）和项目值（`next`）。默认情况下，第一个参数（`total`）的初始值为 `0`。

Python 强大的列表推导式可以轻松地模拟前面的例子：

```python
nums = range(10) 

odd_squares = [x * x for x in nums if x%2] 
sum(odd_squares) 
Out:
165
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO20-1)

Python 有一个方便的内置 `range` 函数，它也可以接受起始值、结束值和步长（例如，`range(2, 8, 2)` → `(2, 4, 6)`）。

![2](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO20-2)

`if` 条件测试 `x` 是否为奇数，任何通过此过滤器的数字都会被平方并插入列表。

![3](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO20-3)

Python 还有一个内置且常用的 `sum` 语句。

### 提示

Python 的列表推导式可以使用递归控制结构，例如对迭代的项目应用第二个 `for`/`if` 表达式。虽然这可以创建简洁而强大的代码行，但它违背了 Python 的可读性原则，我不鼓励使用它。即使是简单的列表推导式也不太直观，尽管它吸引了我们所有人内心的极客黑客，但你冒着创建难以理解的代码的风险。

Python 的列表推导式非常适合基本的过滤和映射。它们确实缺乏 JavaScript 匿名函数的便利性（匿名函数是功能齐全的，有自己的作用域、控制块、异常处理等），但也有反对使用匿名函数的论点。例如，它们不可重用，而且由于没有命名，使得跟踪异常和调试变得困难。参见[这里](http://bit.ly/1Yxkej3)了解一些有说服力的论点。话虽如此，对于像 D3 这样的库，将用于设置 [DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model/Introduction) 属性和特性的小型、一次性匿名函数替换为命名函数将过于繁琐，并且只会增加样板代码。

Python 确实有函数式 lambda 表达式，我们将在下一节中讨论，但为了在 Python 中进行完整的函数式处理（出于必要）和在 JavaScript 中进行最佳实践，我们可以使用命名函数来增加我们的控制范围。对于我们的简单奇数平方例子，命名函数是一种人为的安排——但请注意，它们增加了列表推导式的一眼可读性，随着函数变得越来越复杂，这一点变得更加重要。

```python
items = [1, 2, 3, 4, 5]

def is_odd(x):
    return x%2

def sq(x):
    return x * x

sum([sq(x) for x in items if is_odd(x)])
```

在 JavaScript 中，类似的安排也可以提高可读性并促进 DRY 代码：^(21)

```javascript
let isOdd = function(x){ return x%2; };

sum = l.filter(isOdd)
...
```

## 使用 Python 的 Lambda 进行 Map、Reduce 和 Filter

尽管 Python 缺乏匿名函数，但它确实有 *lambda*，它们是接受参数的无名表达式。虽然缺乏 JavaScript 匿名函数的花哨功能，但它们是 Python 函数式编程库的强大补充，特别是当与它的函数式方法结合使用时。

#### 注意

Python 的函数式内置函数（`map`、`reduce`、`filter` 方法和 lambda 表达式）有着坎坷的过去。Python 的创建者想要将它们从语言中移除，这已不是什么秘密。反对的呼声导致它们被勉强保留下来。随着最近函数式编程的趋势，这看起来是一件非常好的事情。它们并不完美，但总比没有好。而且考虑到 JavaScript 强烈的函数式强调，它们是利用在该语言中获得的技能的好方法。

Python 的 lambda 接受多个参数并返回对它们的操作，使用冒号分隔符来定义函数块，这与标准 Python 函数非常相似，只是精简到最基本的部分，并且具有隐式返回。以下示例展示了在函数式编程中使用的几个 lambda：



# JavaScript 闭包与模块模式

JavaScript 的关键概念之一是*闭包*，它本质上是一个嵌套函数声明，使用了在外部（非全局）作用域中声明的变量，这些变量在函数返回后*保持存活*。闭包允许实现许多非常有用的编程模式，是该语言的常见特性。

让我们看看闭包最常见的一种用法，也是我们已经在模块模式中见过的用法（示例 2-2）：暴露有限的 API，同时能够访问本质上是私有的成员变量。

闭包的一个简单例子是这个小计数器：

```javascript
function Counter(inc) {
  let count = 0;
  let add = function() { 
    count += inc;
    console.log('Current count: ' + count);
  }
  return add;
}

let inc2 = Counter(2); 
inc2(); 
// Out:
// Current count: 2
inc2();
// Out:
// Current count: 4
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO22-1)

`add` 函数可以访问本质上是私有的、外部作用域的 `count` 和 `inc` 变量。

![2](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO22-2)

这返回了一个带有闭包变量 `count` (0) 和 `inc` (2) 的 `add` 函数。

![3](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO22-3)

调用 `inc2` 就是调用 `add`，更新了*被闭包捕获的* `count` 变量。

我们可以扩展 `Counter` 来添加一个小的 API。这种技术是 JavaScript 模块和许多简单库的基础，尤其是在使用基于脚本的 JavaScript 时 ^(22)。本质上，它有选择地暴露公共方法，同时隐藏私有方法和变量，这在编程界通常被视为良好的实践：

```javascript
function Counter(inc) {
  let count = 0
  let api = {}
  api.add = function() {
    count += inc
    console.log('Current count: ' + count);
  }
  api.sub = function() {
    count -= inc
    console.log('Current count: ' + count)
  }
  api.reset = function() {
    count = 0;
    console.log('Count reset to 0')
  }

  return api
}

cntr = Counter(3);
cntr.add() // Current count: 3
cntr.add() // Current count: 6
cntr.sub() // Current count: 3
cntr.reset() // Count reset to 0
```

闭包在 JavaScript 中有各种各样的用途，我建议你深入理解它们——当你开始研究别人的代码时，你会经常看到它们。以下是三篇特别好的网络文章，提供了许多闭包的良好用例：

*   [Mozilla 的介绍](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures)

*   Ben Cherry 的 [“JavaScript Module Pattern: In-Depth”](http://www.adequatelygood.com/JavaScript-Module-Pattern-In-Depth.xhtml)

*   Juriy Zaytsev 的 [“Use Cases for JavaScript Closures”](https://msdn.microsoft.com/en-us/magazine/ff696765.aspx)

Python 也有闭包，但它们的使用远不如 JavaScript 的广泛，这可能是因为一些虽然可以克服但会导致代码略显笨拙的怪癖。为了演示，示例 2-7 尝试复制前面的 JavaScript 计数器。

##### 示例 2-7. Python 计数器闭包的首次尝试

```python
def get_counter(inc):
    count = 0
    def add():
        count += inc
        print('Current count: ' + str(count))
    return add
```

如果你用 `get_counter` 创建一个计数器（示例 2-7）并尝试运行它，你会得到一个 `UnboundLocalError`：

```python
cntr = get_counter(2)
cntr()
# Out:
# ...
# UnboundLocalError: local variable 'count' referenced before
# assignment
```

有趣的是，尽管我们可以在 `add` 函数内读取 `count` 的值（注释掉 `count += inc` 行试试），但尝试修改它会抛出错误。这是因为 Python 中尝试给某物赋值会假定它在局部作用域内。`add` 函数内没有局部的 `count`，因此会抛出错误。

在 Python 3 中，我们可以通过使用 `nonlocal` 关键字告诉 Python `count` 在非局部作用域中，从而绕过 示例 2-7 中的错误：

```python
...
def add():
    nonlocal count
    count += inc
...
```

如果你被迫使用 Python 2+（请尝试升级），我们可以使用一个小字典技巧来允许修改闭包变量：

```python
def get_counter(inc):
    vars = {'count': 0}
    def add():
        vars['count'] += inc
        print('Current count: ' + str(vars['count']))
    return add
```

这个*技巧*之所以有效，是因为我们不是给 `vars` 赋一个新值，而是修改一个现有的容器，即使它不在局部作用域内，这也是完全有效的。

如你所见，只要稍加努力，JavaScript 开发者就可以将他们的闭包技能迁移到 Python。用例是相似的，但 Python 作为一种更丰富的语言，包含了许多有用的内置功能，因此在解决相同问题时有更多的选择。闭包最常见的用途可能是在 Python 的装饰器中。

*装饰器*本质上是函数包装器，它们扩展了函数的实用性，而无需改变函数本身。它们是一个相对高级的概念，但你可以在 [The Code Ship 网站](http://thecodeship.com/patterns/guide-to-python-function-decorators/) 上找到用户友好的介绍。

## That 就是 This

你经常会看到的一个 JavaScript 技巧是闭包和难以捉摸的 `this` 关键字的结果。如果你希望在子函数中引用外部作用域的 `this`，你必须使用一个代理，因为子函数的 `this` 将根据上下文绑定。惯例是使用 `that` 来指代 `this`。代码比解释更清晰：

```javascript
function outer(bar){
   this.bar = bar;
   let that = this;
   function inner(baz){
       this.baz = baz * that.bar; 
       // ...
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO23-1)

`that` 指的是外部函数的 `this`。

至此，我精选的这些模式和技巧就介绍完了，这些是我发现自己在数据可视化工作中经常使用的。毫无疑问，你会形成自己的风格，但我希望这些能助你一臂之力。

# 速查表

作为方便的参考指南，图 2-2 到 2-7 包含了一组速查表，用于在 Python 和 JavaScript 之间转换基本操作。

![dpj2 0202](img/dpj2_0202.png)

###### 图 2-2. 一些基本语法

![dpj2 0203](img/dpj2_0203.png)

###### 图 2-3. 布尔值

![dpj2 0204](img/dpj2_0204.png)

###### 图 2-4. 循环与迭代

![dpj2 0205](img/dpj2_0205.png)

###### 图 2-5. 条件语句

![dpj2 0206](img/dpj2_0206.png)

###### 图 2-6. 容器

![dpj2 0207](img/dpj2_0207.png)

###### 图 2-7. 类与原型

# 总结

我希望本章已经表明，JavaScript 和 Python 有很多共同的语法，并且其中一种语言的大多数常见惯用法和模式都可以在另一种语言中轻松表达。编程的核心内容——迭代、条件语句和基本数据操作——在这两种语言中都很简单，函数的转换也很直接。如果你能胜任其中一种语言的编程，那么入门另一种语言的门槛就很低。这就是这些简单脚本语言的巨大魅力，它们有着许多共同的渊源。



我列出了一些在数据可视化工作中经常使用的模式、技巧和惯用法。我确信这份清单有其独特之处，但已尽力涵盖显而易见的内容。

请将此视为后续章节的教程与参考结合。任何未在此处涵盖的内容，将在引入时进行说明。

^(1) 一个特别烦人的小陷阱是：Python 使用 `pop` 移除列表项，却使用 `append`（而非 `push`）添加项。JavaScript 使用 `push` 添加项，而 `append` 则用于连接数组。

^(2) [node.js](https://nodejs.org/en/) 的兴起已将 JavaScript 扩展至服务器端。

^(3) 随着 [TensorFlowJS](https://github.com/tensorflow/tfjs) 和 [DanfoJS](https://github.com/opensource9ja/danfojs)（基于 TensorFlow 的 JavaScript Pandas 类似库）等库的出现，这种情况正在改变，但 JS 仍远落后于 Python、R 等语言。

^(4) 这需要在服务器上运行 Python 解释器作为代价。

^(5) 必须通过 HTTP 在 Web 上交付 JS 脚本的限制是造成这种情况的主要原因。

^(6) 你可以通过使用 Ecmascript 5 的 `'use strict'` 指令来消除遗漏 `var` 的可能性。

^(7) 这实际上是由 JavaScript 压缩器完成的，以减少下载网页的文件大小。

^(8) 软制表符与硬制表符的争论引发了争议，争论激烈但收效甚微。*PEP 8* 规定使用空格，这对我来说已经足够好了。

^(9) 可以是两个甚至三个空格，但这个数量在整个模块中必须保持一致。

^(10) JavaScript 使用 UTF-16 这个相当合理的假设，一直是许多由 bug 引发的痛苦的根源。请参阅[此处](https://mathiasbynens.be/notes/javascript-encoding)了解有趣的分析。

^(11) Python 3 中对 Unicode 字符串的更改是一个重大变化。鉴于 Unicode 编解码时常带来的困惑，值得[阅读一些相关内容](https://docs.python.org/3/howto/unicode.xhtml)。Python 2 使用的是字节字符串。

^(12) `parseInt` 的功能远不止四舍五入。例如，`parseInt("12.5px")` 返回 12，它首先移除 `px`，然后将字符串转换为数字。它还有一个第二个 `radix` 参数来指定转换的基数。具体细节请参阅[此处](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/parseInt)。

^(13) 因为 JavaScript 中的所有数字都是浮点数，它只能支持 53 位整数。使用更大的整数（例如常用的 64 位）可能导致整数不连续。更多信息请参阅 [*http://www.2ality.com/2012/07/large-integers.xhtml*](http://www.2ality.com/2012/07/large-integers.xhtml)。

^(14) 这使得遍历其属性比可能的情况更棘手一些。更多详情请参阅[此处](http://stackoverflow.com/questions/8312459/iterate-through-object-properties)。

^(15) 对于好奇者，[此处](https://javascriptweblog.wordpress.com/2010/07/06/function-declarations-vs-function-expressions/)有一个很好的总结。

^(16) 这是 JS 完胜 Python 的一个领域，让我们许多人希望 Python 也能有类似的功能。

^(17) 随 Ecmascript 5 添加，所有现代浏览器均可用。

^(18) 我曾向一位才华横溢的程序员朋友提到，我面临着向 Python 程序员解释原型的挑战，他指出大多数 JavaScript 开发者可能也需要一些指导。这很有道理，许多 JS 开发者确实通过以*类*的方式使用原型来提高生产力，绕过边缘情况。

^(19) 这是使用 Ecmascript 5 的 `'use strict;'` 指令的另一个原因，它能引起对这类错误的注意。

^(20) 出于性能考虑，这是我个人的选择。

^(21) 不要重复自己（DRY）是一个可靠的编码规范。

^(22) 现代 JavaScript 拥有正规的模块，可以导入和导出封装的变量。使用这些模块会有一些开销，因为它们目前需要构建阶段才能在浏览器中使用。

# 第 3 章 使用 Python 读写数据

任何数据可视化者的基本技能之一就是移动数据的能力。无论你的数据存储在 SQL 数据库、逗号分隔值（CSV）文件，还是某种更晦涩的形式中，你都应该能够轻松地读取数据、转换数据，并在需要时将其写入更方便的形式。Python 的一大优势就在于它使这种数据操作变得如此简单。本章的重点是让你快速掌握我们数据可视化工具链中的这一关键方面。

本章既是教程也是参考，其中的部分内容将在后续章节中被引用。如果你了解读写 Python 数据的基础知识，可以挑选本章的部分内容作为复习。

## 轻松上手

我记得当年刚开始编程时（使用像 C 这样的低级语言），数据操作是多么笨拙。从文件读取和写入文件是样板代码、手工即兴创作等的恼人混合。从数据库读取同样困难，至于序列化数据，记忆仍然痛苦。发现 Python 如同呼吸到新鲜空气。它不是速度怪兽，但打开文件几乎可以像它可能做到的那样简单：

```python
file = open('data.txt')
```

那时，Python 使文件读写变得异常轻松，其复杂的字符串处理使解析这些文件中的数据同样容易。它甚至有一个名为 `Pickle` 的惊人模块，可以序列化几乎任何 Python 对象。

在随后的几年里，Python 在其标准库中添加了健壮、成熟的模块，使得处理 CSV 和 JSON 文件（网络数据可视化工作的标准）变得同样轻松。还有一些优秀的库用于与 SQL 数据库交互，例如我强烈推荐的 `SQLAlchemy`。较新的 NoSQL 数据库也得到了很好的支持。MongoDB 是这些较新的基于文档的数据库中最受欢迎的，而 Python 的 `pymongo` 库（本章稍后将演示）使其交互变得相对轻松。

## 传递数据

演示如何使用关键数据存储库的一个好方法是在它们之间传递单个数据包，边传递边读写。这将让我们有机会看到数据可视化者使用的关键数据格式和数据库的实际运作。

我们将传递的数据可能是网络可视化中最常用的：一个类似字典的对象列表（参见示例 3-1）。该数据集以 [JSON](https://en.wikipedia.org/JSON) 形式传输到浏览器，正如我们将看到的，它很容易从 Python 字典转换而来。

### 示例 3-1. 我们的目标数据对象列表



# 处理系统文件

我们将从创建一个 CSV 文件开始，该文件基于示例 3-1 中展示的 Python 列表，以此演示如何读取（打开）和写入系统文件。

以下部分假设你当前处于一个工作（根）目录中，并且手边有一个名为 *data* 的子目录。你可以从 Python 解释器或文件中运行代码。

在本节中，我们将从一个 Python 字典列表（示例 3-1）创建一个 CSV 文件。通常，你会使用 `csv` 模块来完成此操作，我们将在本节之后进行演示，因此这里只是一种演示基本 Python 文件操作的方法。

首先，让我们打开一个新文件，使用 `w` 作为第二个参数，表示我们将向其中写入数据。

```python
f = open('data/nobel_winners.csv', 'w')
```

现在，我们将从 `nobel_winners` 字典（示例 3-1）创建我们的 CSV 文件：

```python
cols = nobel_winners[0].keys() 
cols = sorted(cols) 

with open('data/nobel_winners.csv', 'w') as f: 
    f.write(','.join(cols) + '\n') 

    for o in nobel_winners:
        row = [str(o[col]) for col in cols] 
        f.write(','.join(row) + '\n')
```

![1](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO1-1)

从第一个对象的键中获取数据列（即 `['category', 'name', ... ]`）。

![2](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO1-2)

按字母顺序对列进行排序。

![3](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO1-3)

使用 Python 的 `with` 语句，以确保在离开代码块或发生任何异常时文件会被关闭。

![4](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO1-4)

`join` 从一个字符串列表（这里是 `cols`）创建一个连接字符串，由初始字符串（即 "category,name,.."）连接而成。

![5](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO1-5)

使用列键为 `nobel_winners` 中的对象创建一个列表。

现在我们已经创建了 CSV 文件，让我们使用 Python 来读取它，并确保一切正确：

```python
with open('data/nobel_winners.csv') as f:
    for line in f.readlines():
        print(line)

Out:
category,name,nationality,gender,year
Physics,Albert Einstein,Swiss,male,1921
Physics,Paul Dirac,British,male,1933
Chemistry,Marie Curie,Polish,female,1911
```

如上所示，我们的 CSV 文件格式良好。让我们使用 Python 内置的 `csv` 模块来先读取它，然后以正确的方式创建一个 CSV 文件。

# CSV、TSV 和行列数据格式

逗号分隔值（CSV）或其制表符分隔的近亲（TSV）可能是最普遍的基于文件的数据格式，作为数据可视化者，这些通常是你将收到的用于施展魔法的形式。能够读取和写入 CSV 文件及其各种奇特的变体，例如管道符或分号分隔的，或使用 *`* 代替标准双引号的文件，是一项基本技能；Python 的 `csv` 模块能够处理几乎所有繁重的工作。让我们通过读写我们的 `nobel_winners` 数据来检验它的能力：

```python
nobel_winners = [
 {'category': 'Physics',
  'name': 'Albert Einstein',
  'nationality': 'Swiss',
  'gender': 'male',
  'year': 1921},
  ...
]
```

将我们的 `nobel_winners` 数据（参见示例 3-1）写入 CSV 文件是一件相当简单的事情。`csv` 有一个专门的 `DictWriter` 类，可以将我们的字典转换为 CSV 行。我们需要做的唯一明确的簿记工作是使用字典的键作为字段（即 "category, name, nationality, gender"）向 CSV 文件写入标题：

```python
import csv

with open('data/nobel_winners.csv', 'w') as f:
    fieldnames = nobel_winners[0].keys() 
    fieldnames = sorted(fieldnames) 
    writer = csv.DictWriter(f, fieldnames=fieldnames)
    writer.writeheader() 
    for w in nobel_winners:
        writer.writerow(w)
```

![1](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO2-1)

你需要明确告诉写入器使用哪些 `fieldnames`（在本例中是 `'category'`、`'name'` 等键）。

![2](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO2-2)

为了可读性，我们将按字母顺序对 CSV 标题字段进行排序。

![3](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO2-3)

写入 CSV 文件标题（"category,name,…"）。

你可能读取 CSV 文件的频率会高于写入它们。^(1) 让我们读回刚刚写入的 *nobel_winners.csv* 文件。

如果你只想将 `csv` 用作一个卓越且极其灵活的文件行读取器，几行代码就能生成一个方便的迭代器，它可以将 CSV 行作为字符串列表提供给你：

```python
with open('data/nobel_winners.csv') as f:
    reader = csv.reader(f)
    for row in reader: 
        print(row)

Out:
['category', 'name', 'nationality', 'gender', 'year']
['Physics', 'Albert Einstein', 'Swiss', 'male', '1921']
['Physics', 'Paul Dirac', 'British', 'male', '1933']
['Chemistry', 'Marie Curie', 'Polish', 'female', '1911']
```

![1](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO3-1)

遍历 `reader` 对象，消费文件中的行。

请注意，数字是以字符串形式读取的。如果你想对它们进行数值操作，你需要将任何数字列转换为相应的类型，在本例中是整数年份。

一种更方便的消费 CSV 数据的方法是将行转换为 Python 字典。这种 *记录* 形式也是我们用作转换目标的形式（一个 `dict` 的 `list`）。`csv` 有一个方便的 `DictReader` 正是为此目的：

```python
import csv

with open('data/nobel_winners.csv') as f:
    reader = csv.DictReader(f)
    nobel_winners = list(reader) 

nobel_winners

Out:
[OrderedDict([('category', 'Physics'),
              ('name', 'Albert Einstein'),
              ('nationality', 'Swiss'),
              ('gender', 'male'),
              ('year', '1921')]),
 OrderedDict([('category', 'Physics'),
              ('name', 'Paul Dirac'),
              ('nationality', 'British'),
              ... ])]
```

![1](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO4-1)

将所有 `reader` 项目插入到一个列表中。

如输出所示，我们只需要将 `dict` 的年份属性转换为整数，就能使 `nobel_winners` 符合本章的目标数据（示例 3-1），如下所示：

```python
for w in nobel_winners:
    w['year'] = int(w['year'])
```

为了更灵活，我们可以轻松地从年份列创建一个 Python DateTime：

```python
from datetime import datetime

dt = datetime.strptime('1947', '%Y')
dt
# datetime.datetime(1947, 1, 1, 0, 0)
```

`csv` 读取器不会从你的文件中推断数据类型，而是将所有内容解释为字符串。Pandas，Python 卓越的数据处理库，会尝试猜测数据列的正确类型，通常会成功。我们将在后面专门的 Pandas 章节中看到这一点的实际应用。

`csv` 有几个有用的参数来帮助解析 CSV 家族的成员：

`dialect`



默认情况下，使用 `'excel'`；这指定了特定于方言的一组参数。`excel-tab` 是有时使用的替代选项。

`delimiter`

文件通常是逗号分隔的，但也可以使用 `|`、`:` 或 `' '` 代替。

`quotechar`

默认使用双引号，但偶尔也会发现使用 `|` 或 `` ` `` 代替。

你可以在 [Python 在线文档](https://docs.python.org/3/library/csv.xhtml#csv-fmt-params) 中找到 `csv` 参数的完整列表。

既然我们已经成功使用 `csv` 模块写入和读取了目标数据，现在让我们将 CSV 派生的 `nobel_winners` `dict` 传递给 `json` 模块。

## JSON

在本节中，我们将使用 Python 的 `json` 模块来写入和读取我们的 `nobel_winners` 数据。让我们回顾一下我们正在使用的数据：

```
nobel_winners = [
 {'category': 'Physics',
  'name': 'Albert Einstein',
  'nationality': 'Swiss',
  'gender': 'male',
  'year': 1921},
  ...
]
```

对于字符串、整数和浮点数等数据基本类型，Python 字典可以轻松地保存（或 *转储*，用 JSON 术语来说）到 JSON 文件中，使用 `json` 模块。`dump` 方法接受一个 Python 容器和一个文件指针，将前者保存到后者：

```
import json

with open('data/nobel_winners.json', 'w') as f:
     json.dump(nobel_winners, f)

open('data/nobel_winners.json').read()

#Out: '[{"category": "Physics", "name": "Albert Einstein",
#"gender": "male", "year": 1921,
#"nationality": "Swiss"}, {"category": "Physics",
#"nationality": "British", "year": 1933, "name": "Paul Dirac",
#"gender": "male"}, {"category": "Chemistry", "nationality":
#"Polish", "year": 1911, "name": "Marie Curie", "gender":
#"female"}]'
```

读取（或加载）JSON 文件同样简单。我们只需将打开的 JSON 文件传递给 `json` 模块的 `load` 方法：

```
import json

with open('data/nobel_winners.json') as f:
    nobel_winners = json.load(f)

nobel_winners
Out:
[{'category': 'Physics',
  'name': 'Albert Einstein',
  'nationality': 'Swiss',
  'gender': 'male',
  'year': 1921}, 
... }]
```

![1](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO5-1)

请注意，与我们的 CSV 文件转换不同，年份列的整数类型得以保留。

`json` 有 `loads` 和 `dumps` 方法，它们是文件访问方法的对应部分，用于将 JSON 字符串加载到 Python 容器中，以及将 Python 容器转储为 JSON 字符串。

## 处理日期和时间

尝试将 `datetime` 对象转储到 `json` 会产生 `TypeError`：

```
from datetime import datetime

json.dumps(datetime.now())
Out:
...
TypeError: datetime.datetime(2021, 9, 13, 10, 25, 52, 586792)
is not JSON serializable
```

在序列化字符串或数字等简单数据类型时，默认的 `json` 编码器和解码器工作良好。但对于日期等更专业的数据，你需要自己进行编码和解码。这并不像听起来那么难，并且很快就会成为常规操作。让我们首先看看如何将你的 Python [`datetime`s](https://docs.python.org/3/library/datetime.xhtml#datetime-objects) 编码为合理的 JSON 字符串。

编码包含 `datetime` 的 Python 数据的最简单方法是创建一个自定义编码器，如 示例 3-2 所示，该编码器作为 `cls` 参数提供给 `json.dumps` 方法。此编码器依次应用于数据中的每个对象，并将日期或日期时间转换为其 ISO 格式字符串（参见 “处理日期、时间和复杂数据”）。

##### 示例 3-2\. 将 Python datetime 编码为 JSON

```
import datetime
import json

class JSONDateTimeEncoder(json.JSONEncoder): 
    def default(self, obj):
        if isinstance(obj, (datetime.date, datetime.datetime)): 
            return obj.isoformat()
        else:
            return json.JSONEncoder.default(self, obj)

def dumps(obj):
    return json.dumps(obj, cls=JSONDateTimeEncoder) 
```

![1](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO6-1)

继承 `JSONEncoder` 以创建自定义的日期处理编码器。

![2](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO6-2)

测试是否为 `datetime` 对象，如果是，则返回任何日期或日期时间的 `isoformat`（例如，*2021-11-16T16:41:14.650802*）。

![3](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO6-3)

使用 `cls` 参数设置自定义日期编码器。

让我们看看我们新的 `dumps` 方法如何处理一些 `datetime` 数据：

```
now_str = dumps({'time': datetime.datetime.now()})
now_str
Out:
'{"time": "2021-11-16T16:41:14.650802"}'
```

`time` 字段被正确转换为 ISO 格式字符串，准备解码为 JavaScript `Date` 对象（参见 “处理日期、时间和复杂数据” 了解演示）。

虽然你可以编写一个通用解码器来处理任意 JSON 文件中的日期字符串，^(2) 但这可能并不可取。日期字符串种类繁多，千奇百怪，这项工作最好在已知数据集上手动完成。

古老的 `strptime` 方法，是 `datetime.datetime` 包的一部分，非常适合将已知格式的时间字符串转换为 Python `datetime` 实例：

```
In [0]: from datetime import datetime

In [1]: time_str = '2021/01/01 12:32:11'

In [2]: dt = datetime.strptime(time_str, '%Y/%m/%d %H:%M:%S') 

In [3]: dt
Out[2]: datetime.datetime(2021, 1, 1, 12, 32, 11)
```

![1](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO7-1)

`strptime` 尝试使用各种指令（如 `%Y`（带世纪的年份）和 `%H`（零填充的小时数））将时间字符串与格式字符串匹配。如果成功，它会创建一个 Python `datetime` 实例。有关可用指令的完整列表，请参阅 [Python 文档](https://docs.python.org/3/library/datetime.xhtml#strftime-and-strptime-behavior)。

如果 `strptime` 接收到的时间字符串与其格式不匹配，它会抛出一个方便的 `ValueError`：

```
dt = datetime.strptime('1/2/2021 12:32:11', '%Y/%m/%d %H:%M:%S')
-----------------------------------------------------------
ValueError                Traceback (most recent call last)
<ipython-input-111-af657749a9fe> in <module>()
----> 1 dt = datetime.strptime('1/2/2021 12:32:11',\
    '%Y/%m/%d %H:%M:%S')
...
ValueError: time data '1/2/2021 12:32:11' does not match
            format '%Y/%m/%d %H:%M:%S'
```

因此，要将已知格式的日期字段转换为 `datetime` 以用于字典的 `data` 列表，你可以这样做：

```
data = [
    {'id': 0, 'date': '2020/02/23 12:59:05'},
    {'id': 1, 'date': '2021/11/02 02:32:00'},
    {'id': 2, 'date': '2021/23/12 09:22:30'},
]

for d in data:
     try:
         d['date'] = datetime.strptime(d['date'],\
           '%Y/%m/%d %H:%M:%S')
     except ValueError:
         print('Oops! - invalid date for ' + repr(d))
# Out:
# Oops! - invalid date for {'id': 2, 'date': '2021/23/12 09:22:30'}
```

既然我们已经处理了两种最流行的数据文件格式，让我们转向更强大的工具，看看如何从 SQL 和 NoSQL 数据库读取数据以及将数据写入其中。

## SQL

对于与 SQL 数据库交互，SQLAlchemy 是最流行的，也是我认为最好的 Python 库。如果速度和效率是问题，它允许你使用原始 SQL 指令，但也提供了一个强大的对象关系映射（ORM），允许你使用高级的、Python 风格的 API 操作 SQL 表，本质上将它们视为 Python 类。




使用 SQL 读写数据，同时允许用户将数据视为 Python 容器，这是一个复杂的过程。尽管 SQLAlchemy 比底层 SQL 引擎更用户友好，但它仍然是一个相当复杂的库。我将在此介绍基础知识，以我们的数据为目标，但鼓励您花些时间阅读[SQLAlchemy](http://www.sqlalchemy.org/library.xhtml#reference)上相当出色的文档。让我们回顾一下我们打算写入和读取的`nobel_winners`数据集：

```
nobel_winners = [
 {'category': 'Physics',
  'name': 'Albert Einstein',
  'nationality': 'Swiss',
  'gender': 'male',
  'year': 1921},
  ...
]
```

让我们首先使用 SQLAlchemy 将目标数据写入 SQLite 文件，从创建数据库引擎开始。

## 创建数据库引擎

启动 SQLAlchemy 会话时，您需要做的第一件事是创建一个数据库引擎。此引擎将与相关数据库建立连接，并执行 SQLAlchemy 生成的通用 SQL 指令与返回数据之间所需的任何转换。

几乎所有流行的数据库都有对应的引擎，还有一个*内存*选项，它将数据库保存在 RAM 中，允许快速访问以进行测试。^(3) 这些引擎的伟大之处在于它们是可互换的，这意味着您可以使用方便的基于文件的 SQLite 数据库开发代码，然后在生产环境中通过更改单个配置字符串切换到更工业化的数据库，例如 Postgresql。查看[SQLAlchemy](https://docs.sqlalchemy.org/en/14/core/engines.xhtml)获取可用引擎的完整列表。

指定数据库 URL 的格式为：

```
dialect+driver://username:password@host:port/database
```

因此，要连接到在本地主机上运行的`'nobel_winners'` MySQL 数据库，需要类似以下的内容。请注意，`create_engine`此时实际上并未发出任何 SQL 请求，而只是设置了执行此操作的框架。^(4)

```
engine = create_engine(
           'mysql://kyran:mypsswd@localhost/nobel_winners')
```

我们将使用基于文件的 SQLite 数据库，将`echo`参数设置为`True`，这将输出 SQLAlchemy 生成的任何 SQL 指令。注意冒号后使用了三个反斜杠：

```
from sqlalchemy import create_engine

engine = create_engine(
            'sqlite:///data/nobel_winners.db', echo=True)
```

SQLAlchemy 提供了多种与数据库交互的方式，但我建议使用更新的声明式风格，除非有充分的理由选择更底层和更细粒度的方式。本质上，通过声明式映射，您从基类派生 Python SQL 表类，SQLAlchemy 会内省它们的结构和关系。更多详情请参阅[SQLAlchemy](http://bit.ly/1tu8qlU)。

## 定义数据库表

我们首先使用`declarative_base`创建一个`Base`类。此基类将用于创建表类，SQLAlchemy 将使用这些表类创建数据库的表模式。您可以使用这些表类以相当 Pythonic 的方式与数据库交互：

```
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()
```

请注意，大多数 SQL 库要求您正式定义表模式。这与 MongoDB 等无模式 NoSQL 变体形成对比。我们将在本章后面介绍 Dataset 库，它支持无模式 SQL。

使用此`Base`，我们定义各种表——在我们的例子中，是一个单独的`Winner`表。示例 3-3 展示了如何派生`Base`并使用 SQLAlchemy 的数据类型定义表模式。注意`__tablename__`成员，它将用于命名 SQL 表并作为检索它的关键字，以及可选的自定义`__repr__`方法，它将在打印表行时使用。

### 示例 3-3\. 定义 SQL 数据库表

```
from sqlalchemy import Column, Integer, String, Enum
// ...

class Winner(Base):
    __tablename__ = 'winners'
    id = Column(Integer, primary_key=True)
    category = Column(String)
    name = Column(String)
    nationality = Column(String)
    year = Column(Integer)
    gender = Column(Enum('male', 'female'))
    def __repr__(self):
        return "<Winner(name='%s', category='%s', year='%s')>"\
%(self.name, self.category, self.year)
```

在示例 3-3 中声明了`Base`子类后，我们向其`metadata`的`create_all`方法提供数据库引擎以创建数据库。^(5) 因为我们在创建引擎时将`echo`参数设置为`True`，所以我们可以从命令行看到 SQLAlchemy 生成的 SQL 指令：

```
Base.metadata.create_all(engine)

2021-11-16 17:58:34,700 INFO sqlalchemy.engine.Engine BEGIN (implicit)
...
CREATE TABLE winners (
	id INTEGER NOT NULL,
	category VARCHAR,
	name VARCHAR,
	nationality VARCHAR,
	year INTEGER,
	gender VARCHAR(6),
	PRIMARY KEY (id)
)...
2021-11-16 17:58:34,742 INFO sqlalchemy.engine.Engine COMMIT
```

声明了新的`winners`表后，我们可以开始向其中添加获奖者实例。

## 使用会话添加实例

现在我们已经创建了数据库，我们需要一个会话来进行交互：

```
from sqlalchemy.orm import sessionmaker

Session = sessionmaker(bind=engine)
session = Session()
```

我们现在可以使用`Winner`类创建实例和表行，并将它们添加到会话中：

```
albert = Winner(**nobel_winners[0]) 
session.add(albert)
session.new 
Out:
IdentitySet([<Winner(name='Albert Einstein', category='Physics',
             year='1921')>])
```

![1](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO8-1)

Python 方便的`**`运算符将我们的第一个`nobel_winners`成员解包为键值对：`(name='Albert Einstein', category='Physics'...)`。

![2](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO8-2)

`new`是已添加到此会话中的任何项目的集合。

请注意，所有数据库插入和删除都在 Python 中进行。只有当我们使用`commit`方法时，数据库才会被更改。

### 提示

尽可能少地使用提交，让 SQLAlchemy 在幕后施展其魔力。当您提交时，您的各种数据库操作应由 SQLAlchemy 总结并以高效的方式传达。提交涉及建立数据库握手和协商事务，这通常是一个缓慢的过程，您希望尽可能限制它，充分利用 SQLAlchemy 的簿记能力。

如`new`方法所示，我们已将一个`Winner`添加到会话中。我们可以使用`expunge`移除该对象，留下一个空的`IdentitySet`：

```
session.expunge(albert) 
session.new
Out:
IdentitySet([])
```

![1](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO9-1)

从会话中移除实例（有一个`expunge_all`方法可以移除添加到会话中的所有新对象）。

此时，尚未发生任何数据库插入或删除。让我们将`nobel_winners`列表的所有成员添加到会话中，并将它们提交到数据库：

```
winner_rows = [Winner(**w) for w in nobel_winners]
session.add_all(winner_rows)
session.commit()
Out:
INFO:sqlalchemy.engine.base.Engine:BEGIN (implicit)
...
INFO:sqlalchemy.engine.base.Engine:INSERT INTO winners (name,
category, year, nationality, gender) VALUES (?, ?, ?, ?, ?)
INFO:sqlalchemy.engine.base.Engine:('Albert Einstein',
'Physics', 1921, 'Swiss', 'male')
...
INFO:sqlalchemy.engine.base.Engine:COMMIT
```




既然我们已经将`nobel_winners`数据提交到数据库，让我们看看能用它做些什么，以及如何重建示例 3-1 中的目标列表。

## 查询数据库

要访问数据，你需要使用`session`的`query`方法，其结果可以被过滤、分组和交集，从而支持标准 SQL 数据检索的全部功能。你可以在[SQLAlchemy 文档](http://docs.sqlalchemy.org/en/rel_1_0/orm/query.xhtml)中查看可用的查询方法。现在，我将快速介绍一些针对我们诺贝尔数据集的最常见查询。

首先，让我们统计获奖者表中的行数：

```
session.query(Winner).count()
Out:
3
```

接下来，让我们检索所有瑞士获奖者：

```
result = session.query(Winner).filter_by(nationality='Swiss') 
list(result)
Out:
[<Winner(name='Albert Einstein', category='Physics',\
  year='1921')>]
```

![1](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO10-1)

`filter_by`使用关键字表达式；其 SQL 表达式对应物是`filter`——例如，`filter(Winner.nationality == 'Swiss')`。注意`filter`中使用的布尔等价运算符`==`。

现在，让我们获取所有非瑞士的物理学获奖者：

```
result = session.query(Winner).filter(\
             Winner.category == 'Physics', \
             Winner.nationality != 'Swiss')
list(result)
Out:
[<Winner(name='Paul Dirac', category='Physics', year='1933')>]
```

以下是根据 ID 号获取一行的方法：

```
session.query(Winner).get(3)
Out:
<Winner(name='Marie Curie', category='Chemistry', year='1911')>
```

现在，让我们按年份排序检索获奖者：

```
res = session.query(Winner).order_by('year')
list(res)
Out:
[<Winner(name='Marie Curie', category='Chemistry',\
year='1911')>,
 <Winner(name='Albert Einstein', category='Physics',\
year='1921')>,
 <Winner(name='Paul Dirac', category='Physics', year='1933')>]
```

要重建我们的目标列表，需要稍作努力，将我们 session 查询返回的`Winner`对象转换为 Python 字典。让我们编写一个小函数，从 SQLAlchemy 类创建一个字典。我们将使用一点表自省来获取列标签（参见示例 3-4）。

##### 示例 3-4. 将 SQLAlchemy 实例转换为字典

```
def inst_to_dict(inst, delete_id=True):
    dat = {}
    for column in inst.__table__.columns: 
        dat[column.name] = getattr(inst, column.name)
    if delete_id:
        dat.pop('id') 
    return dat
```

![1](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO11-1)

访问实例的表类以获取列对象列表。

![2](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO11-2)

如果`delete_id`为真，则移除 SQL 主键 ID 字段。

我们可以使用示例 3-4 来重建我们的`nobel_winners`目标列表：

```
winner_rows = session.query(Winner)
nobel_winners = [inst_to_dict(w) for w in winner_rows]
nobel_winners
Out:
[{'category': 'Physics',
  'name': 'Albert Einstein',
  'nationality': 'Swiss',
  'gender': 'male',
  'year': 1921},
  ...
]
```

你可以通过更改其映射对象的属性来轻松更新数据库行：

```
marie = session.query(Winner).get(3) 
marie.nationality = 'French'
session.dirty 
Out:
IdentitySet([<Winner(name='Marie Curie', category='Chemistry',
year='1911')>])
```

![1](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO12-1)

获取玛丽·居里，国籍为波兰。

![2](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO12-2)

`dirty`显示任何尚未提交到数据库的已更改实例。

让我们提交`Marie`的更改，并检查她的国籍是否已从波兰更改为法国：

```
session.commit()
Out:
INFO:sqlalchemy.engine.base.Engine:UPDATE winners SET
nationality=? WHERE winners.id = ?
INFO:sqlalchemy.engine.base.Engine:('French', 3)
...

session.dirty
Out:
IdentitySet([])

session.query(Winner).get(3).nationality
Out:
'French'
```

除了更新数据库行，你还可以删除查询结果：

```
session.query(Winner).filter_by(name='Albert Einstein').delete()
Out:
INFO:sqlalchemy.engine.base.Engine:DELETE FROM winners WHERE
winners.name = ?
INFO:sqlalchemy.engine.base.Engine:('Albert Einstein',)
1

list(session.query(Winner))
Out:
[<Winner(name='Paul Dirac', category='Physics', year='1933')>,
 <Winner(name='Marie Curie', category='Chemistry',\
 year='1911')>]
```

如果需要，你也可以使用声明式类的`__table__`属性删除整个表：

```
Winner.__table__.drop(engine)
```

在本节中，我们处理的是单个获奖者表，没有任何外键或与其他表的关系，类似于 CSV 或 JSON 文件。SQLAlchemy 在处理多对一、一对多和其他数据库表关系时，提供了与使用隐式连接进行基本查询相同级别的便利性，通过向`query`方法提供多个表类或显式使用查询的`join`方法。更多详情请查看[SQLAlchemy 文档中的示例](http://docs.sqlalchemy.org/en/rel_1_0/orm/tutorial.xhtml#querying-with-joins)。

## 使用 Dataset 简化 SQL

我最近发现自己经常使用的一个库是[Dataset](https://dataset.readthedocs.org/en/latest/)，这是一个旨在使处理 SQL 数据库比现有的强大工具（如 SQLAlchemy）更简单、更 Python 化的模块。^(6) Dataset 试图提供与处理无模式 NoSQL 数据库（如 MongoDB）时相同的便利程度，通过移除许多传统库所要求的正式样板，例如模式定义。Dataset 构建在 SQLAlchemy 之上，这意味着它几乎适用于所有主要数据库，并可以利用这个一流库的强大功能、健壮性和成熟度。让我们看看它如何处理读写我们的目标数据集（来自示例 3-1）。

让我们使用刚刚创建的 SQLite *nobel_winners.db* 数据库来测试 Dataset。首先，我们使用与 SQLAlchemy 相同的 URL/文件格式连接到我们的 SQL 数据库：

```
import dataset

db = dataset.connect('sqlite:///data/nobel_winners.db')
```

要获取我们的获奖者列表，我们从`db`数据库中获取一个表，使用其名称作为键，然后使用不带参数的`find`方法返回所有获奖者：

```
wtable = db['winners']
winners = wtable.find()
winners = list(winners)
winners
#Out:
#[OrderedDict([(u'id', 1), ('name', 'Albert Einstein'),
# ('category', 'Physics'), ('year', 1921), ('nationality',
# 'Swiss'), ('gender', 'male')]), OrderedDict([('id', 2),
# ('name', 'Paul Dirac'), ('category', 'Physics'),
# ('year', 1933), ('nationality', 'British'), ('gender',
# 'male')]), OrderedDict([('id', 3), ('name', 'Marie
# Curie'), ('category', 'Chemistry'), ('year', 1911),
# ('nationality', 'Polish'), ('gender', 'female')])]
```

请注意，Dataset 的`find`方法返回的实例是`OrderedDict`。这些有用的容器是 Python `dict`类的扩展，行为与字典完全一样，只是它们记住项目插入的顺序，这意味着你可以保证迭代结果、弹出最后插入的项目等等。这是一个非常方便的额外功能。

### 提示

对于数据操作者来说，最有用的 Python“内置电池”之一是`collections`，`Dataset`的`OrderedDict`就来自这里。`defaultdict`和`Counter`类特别有用。请查看[Python 文档](https://docs.python.org/3/library/collections.xhtml)中可用的内容。



让我们使用 `Dataset` 重新创建获奖者表，首先删除现有的表：

```
wtable = db['winners']
wtable.drop()

wtable = db['winners']
wtable.find()
#Out:
#[]
```

要重新创建我们删除的获奖者表，我们不需要像 SQLAlchemy 那样定义模式（参见“定义数据库表”）。`Dataset` 将从我们添加的数据中推断出模式，隐式地完成所有 SQL 创建工作。这是使用基于集合的 NoSQL 数据库时人们习惯的那种便利。让我们使用我们的 `nobel_winners` 数据集（示例 3-1）来插入一些获奖者字典。我们使用数据库事务和 `with` 语句来高效地插入对象，然后提交它们。^(7)

```
with db as tx: 
     tx['winners'].insert_many(nobel_winners)
```

![1](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO13-1)

使用 `with` 语句来保证事务 `tx` 被提交到数据库。

让我们检查一下一切是否顺利：

```
list(db['winners'].find())
Out:
[OrderedDict([('id', 1), ('name', 'Albert Einstein'),
('category', 'Physics'), ('year', 1921), ('nationality',
'Swiss'), ('gender', 'male')]),
...
]
```

获奖者已被正确插入，并且它们的插入顺序由 `OrderedDict` 保留。

`Dataset` 非常适合基本的 SQL 工作，特别是检索你可能希望处理或可视化的数据。对于更高级的操作，它允许你使用 `query` 方法深入到 SQLAlchemy 的核心 API。

现在我们已经介绍了使用 SQL 数据库的基础知识，让我们看看 Python 如何使使用最流行的 NoSQL 数据库变得同样轻松。

## MongoDB

像 MongoDB 这样的以文档为中心的数据存储为数据处理者提供了很多便利。与所有工具一样，NoSQL 数据库有其适用和不适用的场景。如果你的数据已经过精炼和处理，并且不预计需要基于优化表连接的 SQL 强大查询语言，那么 MongoDB 最初可能更容易使用。MongoDB 特别适合网络数据可视化，因为它使用二进制 JSON（BSON）作为其数据格式。BSON 是 JSON 的扩展，可以处理二进制数据和 `datetime` 对象，并且与 JavaScript 配合得非常好。

让我们回顾一下我们打算写入和读取的目标数据集：

```
nobel_winners = [
 {'category': 'Physics',
  'name': 'Albert Einstein',
  'nationality': 'Swiss',
  'gender': 'male',
  'year': 1921},
  ...
]
```

用 Python 创建一个 MongoDB 集合只需要几行代码：

```
from pymongo import MongoClient

client = MongoClient() 
db = client.nobel_prize 
coll = db.winners 
```

![1](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO14-1)

创建一个 Mongo 客户端，使用默认的主机和端口。

![2](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO14-2)

创建或访问 `nobel_prize` 数据库。

![3](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO14-3)

如果 *winners* 集合存在，这将检索它；否则（如我们的案例），它将创建它。

MongoDB 数据库默认在本地主机端口 27017 上运行，但也可以位于网络上的任何位置。它们还接受可选的用户名和密码。示例 3-5 展示了如何创建一个简单的实用函数来访问我们的数据库，带有标准默认值。

##### 示例 3-5. 访问 MongoDB 数据库

```
from pymongo import MongoClient

def get_mongo_database(db_name, host='localhost',\
                       port=27017, username=None, password=None):
    """ Get named database from MongoDB with/out authentication """
    # make Mongo connection with/out authentication
    if username and password:
        mongo_uri = 'mongodb://%s:%s@%s/%s'%\ 
        (username, password, host, db_name)
        conn = MongoClient(mongo_uri)
    else:
        conn = MongoClient(host, port)

    return conn[db_name]
```

![1](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO15-1)

我们在 MongoDB URI（统一资源标识符）中指定数据库名称，因为用户可能没有该数据库的通用权限。

我们现在可以创建一个诺贝尔奖数据库并添加我们的目标数据集（示例 3-1）。让我们首先使用字符串常量获取一个 winners 集合：

```
db = get_mongo_database(DB_NOBEL_PRIZE)
coll = db[COLL_WINNERS]
```

插入我们的诺贝尔奖数据集非常简单：

```
coll.insert_many(nobel_winners)
coll.find()
Out:
[{'_id': ObjectId('61940b7dc454e79ffb14cd25'),
  'category': 'Physics',
  'name': 'Albert Einstein',
  'nationality': 'Swiss',
  'year': 1921,
  'gender': 'male'},
 {'_id': ObjectId('61940b7dc454e79ffb14cd26'), ... }
 ...]
```

生成的 `ObjectId` 数组可用于未来的检索，但 MongoDB 已经在我们的 `nobel_winners` 列表上留下了它的印记，添加了一个隐藏的 `id` 属性。^(8)

### 提示

MongoDB 的 `ObjectId` 具有很多隐藏功能，远不止是一个简单的随机标识符。例如，你可以获取 `ObjectId` 的生成时间，这为你提供了一个方便的时间戳：

```
import bson
oid = bson.ObjectId()
oid.generation_time
Out: datetime.datetime(2015, 11, 4, 15, 43, 23...
```

在 [MongoDB BSON 文档](https://www.mongodb.com/basics/bson)中查找完整详情。

现在我们已经在 winners 集合中有一些项目了，MongoDB 使得查找它们变得非常容易，其 `find` 方法接受一个字典查询：

```
res = coll.find({'category':'Chemistry'})
list(res)
Out:
[{'_id': ObjectId('55f8326f26a7112e547879d6'),
  'category': 'Chemistry',
  'name': 'Marie Curie',
  'nationality': 'Polish',
  'gender': 'female',
  'year': 1911}]
```

有许多特殊的美元符号前缀运算符，允许进行复杂的查询。让我们使用 `$gt`（大于）运算符查找 1930 年之后的所有获奖者：

```
res = coll.find({'year': {'$gt': 1930}})
list(res)
Out:
[{'_id': ObjectId('55f8326f26a7112e547879d5'),
  'category': 'Physics',
  'name': 'Paul Dirac',
  'nationality': 'British',
  'gender': 'male',
  'year': 1933}]
```

你也可以使用布尔表达式，例如，查找 1930 年之后的所有获奖者或所有女性获奖者：

```
res = coll.find({'$or':[{'year': {'$gt': 1930}},\
{'gender':'female'}]})
list(res)
Out:
[{'_id': ObjectId('55f8326f26a7112e547879d5'),
  'category': 'Physics',
  'name': 'Paul Dirac',
  'nationality': 'British',
  'gender': 'male',
  'year': 1933},
 {'_id': ObjectId('55f8326f26a7112e547879d6'),
  'category': 'Chemistry',
  'name': 'Marie Curie',
  'nationality': 'Polish',
  'gender': 'female',
  'year': 1911}]
```

你可以在 [MongoDB 文档](http://bit.ly/1Yxn5c1)中找到可用查询表达式的完整列表。

作为最后的测试，让我们将我们新的 *winners* 集合转回一个 Python 字典列表。我们将为此任务创建一个实用函数：

```
def mongo_coll_to_dicts(dbname='test', collname='test',\
                        query={}, del_id=True, **kw): 

    db = get_mongo_database(dbname, **kw)
    res = list(db[collname].find(query))

    if del_id:
        for r in res:
            r.pop('_id')

    return res
```

![1](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO16-1)

一个空的 `query dict {}` 将查找集合中的所有文档。`del_id` 是一个标志，默认情况下从项目中移除 MongoDB 的 `ObjectId`。

我们现在可以创建我们的目标数据集了：



```
mongo_coll_to_dicts(DB_NOBEL_PRIZE, COLL_WINNERS)
Out:
[{'category': 'Physics',
  'name': 'Albert Einstein',
  'nationality': 'Swiss',
  'gender': 'male',
  'year': 1921},
  ...
]
```

MongoDB 的无模式数据库非常适合在个人或小团队工作中进行快速原型开发。尤其是在处理大型代码库时，可能会出现一个节点，此时一个正式的模式会成为一个有用的参考和健全性检查；并且当你选择数据模型时，文档形式易于适应的特点是一个额外的优势。能够将 Python 字典作为查询传递给 PyMongo，以及能够访问客户端生成的 `ObjectId`，是另外两个便利之处。

我们现在已将 示例 3-1 中的 `nobel_winners` 数据通过了所有必需的文件格式和数据库。在总结之前，让我们考虑一下处理日期和时间的特殊情况。

# 处理日期、时间和复杂数据

能够轻松处理日期和时间是数据可视化工作的基础，但也可能相当棘手。有许多方法可以将日期或日期时间表示为字符串，每种方法都需要单独的编码或解码。因此，在自己的工作中确定一种格式并鼓励他人也这样做是很好的。我建议使用 [国际标准化组织 (ISO) 8601 时间格式](http://bit.ly/1OcC731) 作为日期和时间的字符串表示，并使用 [协调世界时 (UTC) 形式](http://bit.ly/1rtmDOT)。^(9) 以下是 ISO 8601 日期和日期时间字符串的几个示例：

| 2021-09-23 | 一个日期（Python/C 格式代码 `'%Y-%m-%d'`） |

| 2021-09-23T16:32:35Z | 一个 UTC（时间后的 *Z*）日期和时间（`'T%H:%M:%S'`） |

| 2021-09-23T16:32+02:00 | 一个正两小时（+02:00）的 UTC 偏移量（例如，中欧时间） |

请注意准备好处理不同时区的重要性。这些时区并不总是沿着经线（参见 [维基百科的时区条目](https://en.wikipedia.org/wiki/Time_zone)），并且通常获得准确时间的最佳方法是使用 UTC 时间加上地理位置。

ISO 8601 是 JavaScript 使用的标准，并且在 Python 中易于使用。作为 Web 数据可视化者，我们主要关注的是创建一个字符串表示，该表示可以通过 JSON 在 Python 和 JavaScript 之间传递，并且在两端都能轻松编码和解码。

让我们取一个 Python `datetime` 形式的日期和时间，将其转换为字符串，然后看看该字符串如何被 JavaScript 使用。

首先我们生成我们的 Python `datetime`：

```
from datetime import datetime

d = datetime.now()
d.isoformat()
Out:
'2021-11-16T22:55:48.738105'
```

然后可以将此字符串保存到 JSON 或 CSV，由 JavaScript 读取，并用于创建 `Date` 对象：

```
// JavaScript
d = new Date('2021-11-16T22:55:48.738105')
> Tue Nov 16 2021 22:55:48 GMT+0000 (Greenwich Mean Time)
```

我们可以使用 `toISOString` 方法将日期时间返回到 ISO 8601 字符串形式：

```
// JavaScript
d.toISOString()
> '2021-11-16T22:55:48.738Z'
```

最后，我们可以将字符串读回 Python。

如果你知道你正在处理 ISO 格式的时间字符串，Python 的 `dateutil` 模块应该可以完成任务。^(10) 但你可能想要对结果进行健全性检查：

```
from dateutil import parser

d = parser.parse('2021-11-16T22:55:48.738Z')
d
Out:
datetime.datetime(2021, 11, 16, 22, 55, 48, 738000,\
tzinfo=tzutc())
```

请注意，在从 Python 到 JavaScript 再返回的过程中，我们丢失了一些分辨率，后者处理的是毫秒，而不是微秒。这在任何数据可视化工作中都不太可能成为问题，但最好记住这一点，以防出现一些奇怪的时间错误。

# 总结

本章旨在让你能够熟练使用 Python 在数据可视化者可能遇到的各种文件格式和数据库之间移动数据。有效且高效地使用数据库是一项需要一段时间学习的技能，但你现在应该能够熟练处理大多数数据可视化用例的基本读写操作。

既然我们已经有了数据可视化工具链的关键润滑剂，让我们开始掌握后续章节所需的基本 Web 开发技能。

^(1) 我建议使用 JSON 而不是 CSV 作为首选数据格式。

^(2) Python 模块 `dateutil` 有一个解析器，可以合理地解析大多数日期和时间，这可能是一个很好的基础。

^(3) 需要注意的是，为测试和生产使用不同的数据库配置可能不是一个好主意。

^(4) 有关此 *延迟初始化* 的详细信息，请参阅 [SQLAlchemy](http://docs.sqlalchemy.org/en/latest/core/engines.xhtml)。

^(5) 这假设数据库尚不存在。如果存在，`Base` 将用于创建新的插入和解释检索。

^(6) Dataset 的官方座右铭是“懒人的数据库”。它不是标准 Anaconda 包的一部分，因此你需要使用 pip 从命令行安装它：`$ pip install dataset`。

^(7) 有关如何使用事务来分组更新的更多详细信息，请参阅 [此文档](https://dataset.readthedocs.org/en/latest/quickstart.xhtml#using-transactions)。

^(8) MongoDB 的一个很酷的特性是 `ObjectId` 是在客户端生成的，无需向数据库查询它们。

^(9) 要从 UTC 获取实际的本地时间，你可以存储时区偏移量，或者更好的是，从地理坐标推导出来；这是因为时区并不完全遵循经线。

^(10) 要安装，只需运行 `pip install python-dateutil`。`dateutil` 是 Python `datetime` 的一个相当强大的扩展；请在 [Read the Docs](https://dateutil.readthedocs.org/en/latest/) 上查看它。

# 第 4 章 Web 开发入门

本章介绍你需要了解的核心 Web 开发知识，以便理解你抓取数据的网页，并构建你想要作为 JavaScript 可视化骨架的网页。正如你将看到的，在现代 Web 开发中，一点知识就能走得很远，特别是当你的重点是构建独立的可视化而不是整个网站时（有关更多详细信息，请参阅 “单页应用”）。

通常的注意事项适用：本章既是参考，也是教程。这里可能有一些你已经知道的内容，所以可以随意跳过，直接阅读新材料。

# 全局概览

普通的网页，万维网 (WWW) 的基本构建块——即互联网中被人类使用的那一部分——由各种类型的文件构建而成。除了多媒体文件（图像、视频、声音等）外，关键元素是文本性的，由超文本标记语言 (HTML)、层叠样式表 (CSS) 和 JavaScript 组成。这三者，连同任何必要的数据文件，使用超文本传输协议 (HTTP) 传递，并用于构建你在浏览器窗口中看到和交互的页面，该页面由文档对象模型 (DOM) 描述，这是一个层次化的树，你的内容挂载其上。对这些元素如何交互的基本理解对于构建现代 Web 可视化至关重要，本章的目标是让你快速掌握这些知识。



Web 开发是一个庞大的领域，这里的目标并非将你培养成一名成熟的 Web 开发者。我假设你希望尽可能减少需要完成的 Web 开发工作，只专注于构建现代可视化所必需的那部分。为了构建像[d3js.org](http://d3js.org/)上展示的、发表在*《纽约时报》*上的、或整合进基础交互式数据仪表板的那种可视化，你实际上需要的 Web 开发技能出奇地少。你的劳动成果应该能轻松地被专门负责此项工作的人员添加到更大的网站中。对于小型个人网站，你自己整合可视化也相当容易。

# 单页应用

*单页应用*（SPA）是使用 JavaScript 动态组装的 Web 应用（或整个网站），通常基于轻量级的 HTML 骨架和可以通过 class 与 id 属性动态应用的 CSS 样式构建。许多现代数据可视化都符合这一描述，包括本书最终构建的诺贝尔奖可视化。

SPA 通常是自包含的，其根文件夹可以轻松地整合到现有网站中或独立运行，只需 Apache 或 Nginx 等 HTTP 服务器即可。

从 SPA 的角度思考我们的数据可视化，可以大大减轻 JavaScript 可视化 Web 开发方面的认知负担，让我们能够专注于编程挑战。将可视化部署到 Web 上所需的技能仍然相当基础，并且很快就能掌握。通常这将是别人的工作。

# 工具准备

正如你将看到的，制作现代数据可视化所需的 Web 开发工具，不过是一个像样的文本编辑器、现代浏览器和一个终端（图 4-1）。我将介绍我认为对 Web 开发编辑器来说的最低要求，以及一些非必需但不错的特性。

![dpj2 0401](img/dpj2_0401.png)

###### 图 4-1\. 主要的 Web 开发工具

我选择的浏览器开发工具是[Chrome 的 Web 开发者工具包](https://developers.google.com/web/tools/chrome-devtools/)，它在所有平台上免费提供。它有许多标签页划分的功能，本章我将介绍以下内容：

*   *Elements*标签页，允许你探索网页的结构、其 HTML 内容、CSS 样式和 DOM 呈现

*   *Sources*标签页，你大部分的 JavaScript 调试将在这里进行

你需要一个终端来输出信息、启动本地 Web 服务器，也许还可以用 IPython 解释器来草拟想法。如今，我倾向于使用基于浏览器的[Jupyter notebooks](https://jupyter.org/)作为我的 Python 数据可视化*草稿本*——其关键优势之一是会话以 notebook（`.ipynb`）文件的形式持久化，你可以用它在以后重新启动会话。你还可以通过嵌入式图表迭代地探索数据。我们将在第三部分中充分利用这一点。

在讨论你需要什么之前，让我们先处理一些你开始时不需要的东西，并在此过程中澄清几个常见的误解。

## 关于 IDE、框架和工具的误解

准 JavaScript 程序员中普遍存在一种假设，即为 Web 编程需要一套复杂的工具集，主要是智能开发环境（IDE），就像企业及其他地方的程序员使用的那样。这可能很昂贵，并且带来了另一条学习曲线。好消息是，你只需一个像样的文本编辑器就能创建专业级别的 Web 数据可视化。事实上，在你开始处理现代 JavaScript 框架之前（我建议你在掌握 Web 开发基础之前暂缓接触），IDE 并没有太大优势，而且通常性能更差。另一个好消息是，免费的轻量级[Visual Studio Code IDE (VSCode)](https://code.visualstudio.com/)已成为 Web 开发的实际标准。如果你已经在使用 VSCode 或想要更多功能，它是跟随本书学习的一个很好的主力工具。

还有一个常见的误解是，不使用某种框架就无法高效地进行 JavaScript 开发^(1)。目前，许多这样的框架正在争夺 JS 生态系统的控制权，其中大多数由创建它们的各种大公司赞助。这些框架以令人眼花缭乱的速度更迭，我对于任何 JavaScript 初学者的建议是，在培养核心技能时完全忽略它们。使用小型、有针对性的库，例如 jQuery 生态系统中的库或 Underscore 的函数式编程扩展，看看在需要一个*非此即彼*的框架之前你能走多远。只有在遇到明确且迫切的需求时才锁定某个框架，而不是因为当前的 JS 群体思维对其大加赞赏。^(2) 另一个重要的考虑是，D3 这个主要的 Web 数据可视化库，与我所知的任何大型框架都配合得不太好，尤其是那些想要控制 DOM 的框架。让 D3 符合框架规范是一项高级技能。

如果你经常浏览 Web 开发论坛、Reddit 列表和 Stack Overflow，你还会发现大量工具不断争夺关注。有 JS+CSS 压缩器、在开发过程中自动检测文件更改并重新加载网页的监视器等等。虽然其中一些有其用武之地，但根据我的经验，有很多不靠谱的工具，它们可能在抓狂上花费的时间比在提高生产力上获得的时间还要多。重申一下，没有这些东西你也可以非常高效，只应在迫切需要时才使用它们。有些工具值得保留，但几乎没有哪个对数据可视化工作是绝对必要的。

## 文本编辑主力

在你的 Web 开发工具中，首要的是一个你用着顺手的文本编辑器，它至少能对多种语言进行语法高亮——在我们的案例中，是 HTML、CSS、JavaScript 和 Python。你可以使用普通的、无高亮的编辑器，但长远来看，这将被证明是一件麻烦事。语法高亮、代码检查、智能缩进之类的东西可以大大减轻编程过程中的认知负担，以至于我认为它们的缺失是一个限制因素。以下是我对文本编辑器的最低要求：

*   对你使用的所有语言进行语法高亮

*   可配置的语言缩进级别和类型（例如，Python 4 个空格软制表符，JavaScript 2 个空格软制表符）

*   多个窗口/窗格/标签页，以便轻松导航你的代码库

*   一个像样的[代码检查器](https://en.wikipedia.org/wiki/Lint_%28software%29)（参见图 4-2）

如果你使用的是相对高级的文本编辑器，除了代码检查可能需要一些配置外，以上所有功能都应该是标准配置。

![dpj2 0402](img/dpj2_0402.png)

###### 图 4-2\. 运行中的代码检查器持续分析 JavaScript，用红色高亮显示语法错误，并在有问题的行左侧添加一个！

## 带开发工具的浏览器



在现代 Web 开发中，全功能 IDE 的重要性有所降低，原因之一在于最佳的调试环境就是 Web 浏览器本身，而且浏览器技术的迭代速度如此之快，任何试图模拟该环境的 IDE 都将面临巨大挑战。除此之外，现代 Web 浏览器已经发展出一套强大的调试和开发工具。其中最优秀的是[Chrome 开发者工具](https://developer.chrome.com/docs/devtools/)，它提供了海量功能，从对（对 Python 开发者而言）相当复杂的调试功能（参数断点、变量监视等），到内存和处理器优化分析、设备模拟（想了解你的网页在智能手机或平板电脑上的显示效果？），以及更多其他功能。Chrome 开发者工具是我首选的调试器，本书也将使用它。与本书涵盖的所有工具一样，它是免费使用的。

## 终端或命令提示符

终端或命令行是你启动各种服务器并可能输出有用日志信息的地方。你也可以在这里尝试 Python 模块或运行 Python 解释器（`IPython`在许多方面是最佳选择）。

# 构建网页

典型的 Web 可视化包含四个要素：

*   HTML 骨架，为我们的程序化可视化提供占位符

*   层叠样式表（CSS），定义外观和感觉（例如边框宽度、颜色、字体大小、内容块的位置）。

*   用于构建可视化的 JavaScript

*   待转换的数据

前三个要素只是文本文件，使用我们喜欢的编辑器创建，并通过 Web 服务器传递给浏览器（参见第 12 章）。让我们依次审视每一个。

## 使用 HTTP 提供页面

用于构建特定网页的 HTML、CSS 和 JS 文件（以及任何相关的数据文件、多媒体等）的传递，是通过超文本传输协议在服务器和浏览器之间协商的。HTTP 提供了多种方法，最常用的是 GET，它请求一个 Web 资源，如果一切顺利则从服务器检索数据，否则抛出错误。我们将在第 6 章中使用 GET 以及 Python 的`requests`模块来抓取一些网页内容。

为了处理浏览器生成的 HTTP 请求，你需要一个服务器。在开发阶段，你可以使用 Python 内置的 Web 服务器（“自带电池”的一部分，属于`http`模块的一部分）在本地运行一个小型服务器。你可以在命令行启动服务器，并指定一个可选的端口号（默认 8000），如下所示：

```
$ python -m http.server 8080
Serving HTTP on 0.0.0.0 port 8080 (http://0.0.0.0:8080/) ...
```

此服务器现在正在本地 8080 端口提供内容。你可以通过在浏览器中访问 URL `http://localhost:8080` 来访问它提供的站点。

`http.server`模块是个不错的工具，用于演示等场景尚可，但它缺少许多基本功能。因此，正如我们将在第四部分中看到的，最好掌握使用一个合适的开发（和生产）服务器，比如 Flask（本书选择的服务器）。

## DOM

你通过 HTTP 发送的 HTML 文件在浏览器端被转换为文档对象模型（DOM），而 DOM 又可以被 JavaScript 修改，因为这个程序化的 DOM 是 D3 等数据可视化库的基础。DOM 是一个树形结构，由层级节点表示，顶层节点是主网页或文档。

本质上，你编写或通过模板生成的 HTML 被浏览器转换为节点的树形层级结构，每个节点代表一个 HTML 元素。顶层节点称为*文档对象*，所有其他节点以父子关系派生。以编程方式操作 DOM 是 jQuery 和强大的 D3 等库的核心，因此对正在发生的事情有一个良好的心智模型至关重要。感受 DOM 的一个好方法是使用 Web 工具，如*Chrome 开发者工具*（我推荐的工具集）来检查树的分支。

无论你在网页上看到什么渲染效果，对象状态（显示或隐藏、矩阵变换等）的簿记都是通过 DOM 完成的。D3 强大的创新之处在于将数据直接附加到 DOM，并利用它来驱动视觉变化（数据驱动文档）。

# HTML 骨架

典型的 Web 可视化使用 HTML 骨架，并使用 JavaScript 在其上构建可视化。

HTML 是用于描述网页内容的语言。它最初由物理学家蒂姆·伯纳斯-李于 1980 年在瑞士欧洲核子研究中心粒子加速器综合体工作时提出。它使用`<div>`、`<img>`和`<h>`等标签来构建页面内容的结构，而 CSS 则用于定义外观和感觉。^(3) HTML5 的出现大大减少了样板代码，但其本质在这三十年间基本保持不变。

完全规范的 HTML 过去涉及许多相当令人困惑的头部标签，但 HTML5 考虑到了更用户友好的极简主义。这基本上是起始模板的最低要求：^(4)

```
<!DOCTYPE html>
<meta charset="utf-8">
<body>
    <!-- page content -->
</body>
```

因此，我们只需要声明文档类型为 HTML，字符集为 8 位 Unicode，以及一个`<body>`标签，然后在其下添加页面内容。这比以前所需的簿记工作有了很大改进，并且为创建将被转换为网页的文档提供了非常低的入门门槛。注意注释标签的形式：`<!-- comment -->`。

更实际地，我们可能希望添加一些 CSS 和 JavaScript。你可以通过使用`<style>`和`<script>`标签直接将两者添加到 HTML 文档中，如下所示：

```
<!DOCTYPE html>
<meta charset="utf-8">
<style>
/* CSS */
</style>
<body>
    <!-- page content -->
    <script>
    // JavaScript...
    </script>
</body>
```

这种单页 HTML 形式常用于示例中，例如 d3js.org 上的可视化。在演示代码或跟踪文件时，处理单个页面很方便，但通常我建议将 HTML、CSS 和 JavaScript 元素分离到单独的文件中。这样做的主要好处，除了在代码库变大时更容易导航外，是你还可以充分利用编辑器特定的语言增强功能，例如可靠的语法高亮和代码检查（本质上是实时语法检查）。虽然一些编辑器和库声称可以处理嵌入式 CSS 和 JavaScript，但我还没有找到一个足够好的。

要使用 CSS 和 JavaScript 文件，我们只需使用`<link>`和`<script>`标签将它们包含在 HTML 中，如下所示：

```
<!DOCTYPE html>
<meta charset="utf-8">
<link rel="stylesheet" href="style.css" />
<body>
    <!-- page content -->
    <script type="text/javascript" src="script.js"></script>
</body>
```

## 标记内容

可视化通常只使用可用 HTML 标签的一小部分，通常通过将元素附加到 DOM 树来以编程方式构建页面。

最常见的标签是`<div>`，标记一个内容块。`<div>`可以包含其他`<div>`，从而形成树形层级结构，其分支在元素选择和传播用户界面（UI）事件（如鼠标点击）时使用。这是一个简单的`<div>`层级结构示例：

```
<div id="my-chart-wrapper" class="chart-holder dev">
    <div id="my-chart" class="bar chart">
         this is a placeholder, with parent #my-chart-wrapper
    </div>
</div>
```




请注意 `id` 和 `class` 属性的用法。它们用于选择 DOM 元素和应用 CSS 样式。ID 是唯一标识符；每个元素应只有一个 ID，并且每个特定 ID 在页面中应只出现一次。class 可以应用于多个元素，允许批量选择，并且每个元素可以有多个 class。

对于文本内容，主要标签是 `<p>`、`<h*>` 和 `<br>`。你会经常使用这些标签。以下代码生成了 图 4-3：

```
<h2>A Level-2 Header</h2>
<p>A paragraph of body text with a line break here..</br>
and a second paragraph...</p>
```

![dpj2 0403](img/dpj2_0403.png)

###### 图 4-3\. 一个 h2 标题和文本

标题标签按大小从最大的 `<h1>` 开始反向排列。

`<div>`、`<h*>` 和 `<p>` 被称为*块级元素*。它们通常以新行开始和结束。另一类标签是*内联元素*，它们显示时不换行。图像 `<img>`、超链接 `<a>` 和表格单元格 `<td>` 属于此类，还包括用于内联文本的 `<span>` 标签：

```
<div id="inline-examples">
    <img src="path/to/image.png" id="prettypic"> 
    <p>This is a <a href="link-url">link</a> to
        <span class="url">link-url</span></p> 
</div>
```

![1](img/#ch04.xhtml_co_webdev_101_CO1-1)

请注意，图像不需要闭合标签。

![2](img/#ch04.xhtml_co_webdev_101_CO1-2)

span 和链接在文本中是连续的。

其他有用的标签包括列表，有序列表 `<ol>` 和无序列表 `<ul>`：

```
<div style="display: flex; gap: 50px"> 
  <div>
    <h3>Ordered (ol) list</h3>
    <ol>
      <li>First Item</li>
      <li>Second Item</li>
    </ol>
  </div>
  <div>
    <h3>Unordered (ul) list</h3>
    <ul>
      <li>First Item</li>
      <li>Second Item</li>
    </ul>
  </div>
</div>
```

![1](img/#ch04.xhtml_co_webdev_101_CO2-1)

这里我们直接在 `div` 标签上应用了 CSS 样式（内联）。关于 `flex` 显示属性的介绍，请参阅“使用 Flex 定位和调整容器大小”。

图 4-4 展示了渲染后的列表。

![dpj2 0404](img/dpj2_0404.png)

###### 图 4-4\. HTML 列表

HTML 还有一个专用的 `<table>` 标签，如果你想在可视化中呈现原始数据，它非常有用。以下 HTML 代码生成了 图 4-5 中的表头和行：

```
 <table id="chart-data">
  <tr> 
    <th>Name</th>
    <th>Category</th>
    <th>Country</th>
  </tr>
  <tr> 
    <td>Albert Einstein</td>
    <td>Physics</td>
    <td>Switzerland</td>
  </tr>
</table>
```

![1](img/#ch04.xhtml_co_webdev_101_CO3-1)

表头行

![2](img/#ch04.xhtml_co_webdev_101_CO3-2)

第一行数据

![dpj2 0405](img/dpj2_0405.png)

###### 图 4-5\. 一个 HTML 表格

当你进行 Web 可视化时，上述标签中最常用的是文本标签，它们用于提供说明、信息框等。但我们 JavaScript 工作的核心，很可能会致力于构建基于可缩放矢量图形（SVG）`<svg>` 和 `<canvas>` 标签的 DOM 分支。在大多数现代浏览器中，`<canvas>` 标签还支持 3D *WebGL* 上下文，允许将 *OpenGL* 可视化嵌入页面。

我们将在“可缩放矢量图形”中讨论 SVG，这是本书的重点，也是强大的 D3 库所使用的格式。现在，让我们看看如何为内容块添加样式。

## CSS

*CSS*，即层叠样式表，是一种用于描述网页外观和感觉的语言。虽然你可以将样式属性硬编码到 HTML 中，但这通常被认为是不好的做法。^(5) 更好的做法是为你的标签指定一个 `id` 或 `class`，并使用它在样式表中应用样式。

CSS 中的关键字是*层叠*。CSS 遵循优先级规则，因此在发生冲突时，最新的样式会覆盖较早的样式。这意味着样式表的包含顺序很重要。通常，你希望你的样式表最后加载，这样你就可以覆盖浏览器默认值和你使用的任何库定义的样式。

图 4-6 展示了如何使用 CSS 为 HTML 元素应用样式。首先，你使用井号（#）选择唯一 ID，使用点（.）选择类成员来选择元素。然后，你定义一个或多个属性/值对。请注意，`font-family` 属性可以是一个按偏好顺序排列的备选列表。这里我们希望浏览器默认的 `serif`（带衬线）`font-family` 被更现代的 `sans-serif`（无衬线）取代，其中 `Helvetica Neue` 是我们的首选。

![dpj2 0406](img/dpj2_0406.png)

###### 图 4-6\. 使用 CSS 为页面设置样式

理解 CSS 优先级规则是成功应用样式的关键。简而言之，顺序是：

1.  CSS 属性后的 `!important` 声明优先级最高。

2.  越具体越好（即，ID 覆盖 class）。

3.  声明顺序：最后声明的生效，但受 *1* 和 *2* 约束。

例如，假设我们有一个 class 为 `alert` 的 `<span>`：

```
<span class="alert" id="special-alert">
something to be alerted to</span>
```

在我们的 *style.css* 文件中添加以下内容将使警报文本变为红色和粗体：

```
.alert { font-weight:bold; color:red }
```

如果我们然后在 *style.css* 中添加以下内容，ID 的颜色黑色将覆盖 class 的颜色红色，而 class 的 `font-weight` 保持粗体：

```
#special-alert {background: yellow; color:black}
```

要强制警报颜色为红色，我们可以使用 `!important` 指令：^(6)

```
.alert { font-weight:bold; color:red !important }
```

如果我们然后在 *style.css* 之后添加另一个样式表 *style2.css*：

```
<link rel="stylesheet" href="style.css" type="text/css" />
<link rel="stylesheet" href="style2.css" type="text/css" />
```

其中 *style2.css* 包含以下内容：

```
.alert { font-weight:normal }
```

那么警报的 `font-weight` 将恢复为 `normal`，因为新的 class 样式是最后声明的。

## JavaScript

JavaScript 是唯一的基于浏览器的编程语言，所有现代浏览器都包含其解释器。为了进行任何稍微高级一点的操作（这包括所有现代 Web 可视化），你应该具备 JavaScript 基础。其他声称使客户端/浏览器编程更容易的语言，如 Typescript、Coffeescript 等，都会编译成 JavaScript，这意味着调试要么使用（通常不可靠的）映射文件，要么需要理解自动生成的 JavaScript。99% 的 Web 可视化示例，也就是你应该学习的那些，都是用 JavaScript 编写的，而时髦的替代品往往会随着时间的推移而淡出。本质上，精通（如果不是掌握）JavaScript 是进行有趣 Web 可视化的先决条件。

对于 Python 开发者来说，好消息是，一旦你驯服了它一些更笨拙的怪癖，JavaScript 实际上是一门相当不错的语言。^(7) 正如我在第 2 章中所示，JavaScript 和 Python 有很多共同点，通常很容易将一种语言翻译成另一种。

## 数据

为你的 Web 可视化提供动力所需的数据将由 Web 服务器以静态文件（例如 JSON 或 CSV 文件）的形式提供，或者通过某种 Web API（例如 [RESTful API](https://en.wikipedia.org/wiki/Representational_state_transfer)）动态提供，通常是从服务器端的数据库中检索数据。我们将在第四部分中涵盖所有这些形式。

尽管过去很多数据以 [XML](https://en.wikipedia.org/wiki/XML) 形式提供，但现代 Web 可视化主要使用 JSON，其次是 CSV 或 TSV 文件。




[JSON](https://en.wikipedia.org/wiki/JSON)（JavaScript Object Notation 的缩写）是事实上的网络可视化数据标准，我建议你学会并喜欢上它。它显然与 JavaScript 配合得非常好，但其结构对 Python 开发者来说也会很熟悉。正如我们在"JSON"中看到的，用 Python 读写 JSON 数据非常简单。这里有一个 JSON 数据的小例子：

```json
{
  "firstName": "Groucho",
  "lastName": "Marx",
  "siblings": ["Harpo", "Chico", "Gummo", "Zeppo"],
  "nationality": "American",
  "yearOfBirth": 1890
}
```

# Chrome 的开发者工具

近年来 JavaScript 引擎的军备竞赛带来了性能的巨大提升，与之相匹配的是各种浏览器内置的日益复杂的开发工具。Firefox 的 Firebug 曾一度领先，但[Chrome 的开发者工具](https://developer.chrome.com/docs/devtools/)已经超越了它，并且功能还在不断增加。现在 Chrome 的标签页工具可以做很多事情，但在这里我将介绍两个最有用的标签页：专注于 HTML+CSS 的`Elements`和专注于 JavaScript 的`Sources`。这两个标签页与 Chrome 的开发者控制台（在"JavaScript"中演示）相辅相成。

## Elements 标签页

要访问 Elements 标签页，可以从右侧选项菜单中选择更多工具→开发者工具，或使用`Ctrl-Shift-I`键盘快捷键。

图 4-7 展示了 Elements 标签页的工作状态。你可以使用左侧的放大镜选择页面上的 DOM 元素，并在左侧面板中查看其 HTML 分支。右侧面板允许你查看应用于该元素的 CSS 样式，并查看任何附加的事件监听器或 DOM 属性。

![dpj2 0407](img/dpj2_0407.png)

###### 图 4-7. Chrome 开发者工具 Elements 标签页

Elements 标签页一个非常酷的功能是，你可以交互式地更改元素的 CSS 样式和属性。^(8) 这是微调数据可视化外观和感觉的好方法。

Chrome 的 Elements 标签页提供了一种探索页面结构的好方法，可以找出不同元素是如何定位的。这是理解如何使用`position`和`float`属性定位内容块的好方法。观察专业人士如何应用 CSS 样式是提升你技能并学习一些有用技巧的好方法。

## Sources 标签页

Sources 标签页允许你查看页面中包含的任何 JavaScript。图 4-8 展示了该标签页的工作状态。在左侧面板中，你可以选择一个脚本或一个包含嵌入式`<script>`标签 JavaScript 的 HTML 文件。如图所示，你可以在代码中设置断点，加载页面，然后在断点处查看调用栈以及任何作用域或全局变量。这些断点是参数化的，因此你可以设置触发条件，这在你想要捕获并单步调试特定配置时非常方便。在断点处，你可以使用标准的步入、步出和步过函数等操作。

![dpj2 0408](img/dpj2_0408.png)

###### 图 4-8. Chrome 开发者工具 Sources 标签页

Sources 标签页是一个极好的资源，大大减少了在尝试调试 JavaScript 时对控制台日志的需求。^(9) 事实上，曾经 JS 调试是一个主要痛点，现在几乎变成了一种乐趣。

## 其他工具

Chrome 开发者工具的这些标签页中包含大量功能，并且几乎每天都在更新。你可以进行内存和 CPU 时间线分析、性能分析，监控网络下载，并针对不同的设备形态测试你的页面。但作为数据可视化开发者，你大部分时间将花在 Elements 和 Sources 标签页上。

# 带有占位符的基本页面

现在我们已经介绍了网页的主要元素，让我们将它们组合起来。大多数网络可视化开始时都是 HTML 和 CSS 骨架，带有占位符元素，准备用一些 JavaScript 和数据来充实（参见"单页应用"）。

我们首先需要 HTML 骨架，使用示例 4-1 中的代码。这包括一个`<div>`内容块树，定义了三个图表元素：一个头部、一个主体和一个侧边栏部分。我们将此文件保存为`index.xhtml`。

##### 示例 4-1. 文件 index.xhtml，我们的 HTML 骨架

```html
<!DOCTYPE html>
<meta charset="utf-8">

<link rel="stylesheet" href="style.css" type="text/css" />

<body>

  <div id="chart-holder" class="dev">
    <div id="header">
      <h2>A Catchy Title Coming Soon...</h2>
      <p>Some body text describing what this visualization is all
      about and why you should care.</p>
    </div>
    <div id="chart-components">
      <div id="main">
        A placeholder for the main chart.
      </div><div id="sidebar">
        <p>Some useful information about the chart,
          probably changing with user interaction.</p>
      </div>
    </div>
  </div>

  <script src="script.js"></script>
</body>
```

现在我们有了 HTML 骨架，我们想用一些 CSS 来设置它的样式。这将使用我们内容块的类和 ID 来调整大小、位置、背景颜色等。为了应用我们的 CSS，在示例 4-1 中我们导入了一个`style.css`文件，如示例 4-2 所示。

##### 示例 4-2. style.css 文件，提供我们的 CSS 样式

```css
body {
    background: #ccc;
    font-family: Sans-serif;
}

div.dev { 
    border: solid 1px red;
}

div.dev div {
    border: dashed 1px green;
}

div#chart-holder {
    width: 600px;
    background :white;
    margin: auto;
    font-size :16px;
}

div#chart-components {
    height :400px;
    position :relative; 
}

div#main, div#sidebar {
    position: absolute; 
}

div#main {
    width: 75%;
    height: 100%;
    background: #eee;
}

div#sidebar {
    right: 0; 
    width: 25%;
    height: 100%;
}
```

![1](img/#ch04.xhtml_co_webdev_101_CO4-1)

这个`dev`类是查看任何可视化块边框的便捷方法，这对可视化工作很有用。

![2](img/#ch04.xhtml_co_webdev_101_CO4-2)

使`chart-components`成为相对父元素。

![3](img/#ch04.xhtml_co_webdev_101_CO4-3)

使`main`和`sidebar`的位置相对于`chart-components`。

![4](img/#ch04.xhtml_co_webdev_101_CO4-4)

将此块定位在与`chart-components`右壁齐平的位置。

我们使用了主图表和侧边栏图表元素的绝对定位（示例 4-2）。使用 CSS 定位内容块有多种方法，但绝对定位可以让你显式控制它们的位置，如果你想让外观恰到好处，这是必须的。

在指定了`chart-components`容器的大小后，`main`和`sidebar`子元素使用其父元素的百分比进行大小调整和定位。这意味着对`chart-components`大小的任何更改都会反映在其子元素中。

定义好 HTML 和 CSS 后，我们可以通过在包含示例 4-1 和示例 4-2 中定义的`index.xhtml`和`style.css`文件的项目目录中启动 Python 的单行 HTTP 服务器来检查骨架，如下所示：

```bash
$ python -m http.server 8000
Serving HTTP on 0.0.0.0 port 8000 ...
```

图 4-9 显示了打开 Elements 标签页的结果页面，展示了页面的 DOM 树。

图表的内容块现在已正确定位和调整大小，准备好让 JavaScript 添加一些引人入胜的内容。

![dpj2 0409](img/dpj2_0409.png)

###### 图 4-9. 构建一个基本网页

# 使用 Flex 定位和调整容器大小



历史上，使用 CSS 对内容（通常是`<div>`容器）进行定位和调整大小曾是一门玄学。大量的跨浏览器不兼容性以及关于填充和边距定义的分歧更是雪上加霜。但即便考虑到这些，所使用的 CSS 属性也显得相当随意。通常，要实现看似完全合理的定位或调整大小的目标，都需要深藏在 Stack Overflow 帖子深处的晦涩 CSS 知识。例如，将一个`div`水平和垂直居中^(10)。随着 CSS Flexbox 的出现...

Flexbox 并非一个能统治所有布局的 CSS 属性——上一节演示的绝对定位仍有其用武之地，尤其是在数据可视化中——但它是一组非常强大的属性，通常代表实现特定放置/调整大小任务的最简单、有时甚至是唯一的方式。过去需要 CSS 专业知识才能实现的效果，现在相对新手也能轻松掌握，而锦上添花的是，Flexbox 与可变屏幕比例配合得天衣无缝——这就是 Flex 的力量。考虑到这一点，让我们看看使用基本的 Flex 属性集能实现什么。

首先，我们将使用一些 HTML 创建一个包含三个子 div（盒子）的容器 div。子盒子将具有`box`类，并带有 id 以便应用特定的 CSS：

```html
<div class="container" id="top-container">
  <div class="box" id="box1">box 1</div>
  <div class="box" id="box2">box 2</div>
  <div class="box" id="box3">box 3</div>
</div>
```

初始 CSS 为容器设置了红色边框、宽度和高度（600x400）。盒子宽高均为 100px（80px 加上 10px 填充），并带有绿色边框。一个新颖的 CSS 属性是容器的`display: flex`，它建立了一个 Flex 显示上下文。其效果可以在图 4-10（display: flex）中看到，该图显示盒子以行而非默认的列方式呈现，每个盒子占据自己的行。

```css
.container {
  display: flex;
  width: 600px;
  height: 400px;
  border: 2px solid red;
}

.box {
  border: 2px solid green;
  font-size: 28px;
  padding: 10px;
  width: 80px;
  height: 80px;
}
```

![dpj2 0410](img/dpj2_0410.png)

###### 图 4-10\. 使用 Flexbox 进行定位和调整大小

Flex 显示会响应具有`flex`属性的子元素，通过扩展其大小以适应可用空间。如果我们让盒子变得灵活，它们会通过扩展来填充容器行。图 4-10（flex-direction: row）显示了结果。请注意，`flex`属性覆盖了盒子的宽度属性，允许它们扩展。

```css
.box {
  /* ... */
  flex: 1;
}
```

`flex-direction`属性默认为`row`。通过将其设置为`column`，盒子被放置在一列中，并且高度属性被覆盖，允许它们扩展以适应容器的高度。图 4-10（direction column）显示了结果。

```css
.container {
  /* ... */
  flex-direction: column;
}
```

从盒子中移除或注释掉宽度和高度属性会使它们完全灵活，能够在水平和垂直方向上扩展，产生图 4-10（full flex）：

```css
.box {
  /* ... */
  /* width: 80px;
  height: 80px; */
  flex: 1;
}
```

如果你想反转 Flexbox 的顺序，有`row-reverse`和`column-reverse`的`flex-direction`。图 4-10（column reverse）显示了反转列的结果。

```css
.container {
  /* ... */
  flex-direction: column-reverse;
}
```

盒子的`flex`属性值代表一个大小权重。最初，所有盒子的权重都是 1，这使它们大小相等。如果我们给第一个盒子一个权重为 2，它将占据指定行或列方向上可用空间的一半（2 / (1 + 1 + 2)）。图 4-10（#box1 flex 2）显示了增加 box 1 的 flex 值的结果：

```css
#box1 {
  flex: 2;
}
```

如果我们恢复盒子的 100px 高度和宽度（包括填充）约束，并移除它们的 flex 属性，我们就可以展示 Flex 显示定位的强大功能。我们还需要从 box-1 中移除 flex 指令：

```css
.box {
  width: 80px;
  height: 80px;
  /* flex: 1; */
}

#box1 {
  /* flex: 2; */
}
```

对于固定大小的内容，Flex 显示具有许多允许精确放置内容的属性。这种操作过去常常涉及各种棘手的 CSS 技巧。首先，让我们使用基于行的间距将盒子均匀分布在它们的容器中。神奇的属性是`justify-content`，值为`space-between`，图 4-10（space between）显示了结果。

```css
.container {
  /* ... */
  flex-direction: row;
  justify-content: space-between;
}
```

`space-between`有一个补充属性`space-around`，它通过在左右添加相等的填充来间隔内容。图 4-10（space around）显示了结果。

```css
.container {
  /* ... */
  justify-content: space-around;
}
```

通过结合`justify-content`和`align-items`属性，我们可以实现 CSS 定位的圣杯——将内容在垂直和水平方向上居中。我们将使用 Flex 显示的`gap`属性在盒子之间添加 20 像素的间隙：

```css
.container {
  /* ... */
    gap: 20px;
    justify-content: center;
    align-items: center;
}
```

图 4-10（centered with gap）显示我们的内容稳稳地坐在其容器的中央。

Flex 显示的另一个妙处在于它是完全递归的。Div 既可以具有 display flex 属性，也可以是 flex 内容。这使得实现复杂的内容布局变得轻而易举。让我们看一个嵌套 Flexbox 的小演示，以明确这一点。

我们将首先使用一些 HTML 构建一个嵌套的盒子树（包括主容器盒子）。我们将为每个容器盒子分配一个 id 和类。

```html
 <div class="main-container">

    <div class="container" id="top-container">
      <div class="box" id="box1">box 1</div>
      <div class="box" id="box2">box 2</div>
    </div>

    <div class="container" id="middle-container">
      <div class="box" id="box3">box 3</div>
    </div>

    <div class="container" id="bottom-container">
      <div class="box" id="box4">box 4</div>
      <div class="box" id="box5">
        <div class="box" id="box6">box 6</div>
        <div class="box" id="box7">box 7</div>
      </div>
    </div>

  </div>
```

以下 CSS 为主容器设置了 800px 的高度（默认情况下它将填充可用宽度）、Flex 显示和`flex-direction`为`column`，使其堆叠其 Flex 内容。

有三个容器需要堆叠，它们既是灵活的，又为其内容提供 Flex 显示。盒子具有红色边框，并且完全灵活（未指定宽度或高度）。默认情况下，所有盒子的 flex 权重为 1。

中间容器有一个固定宽度的盒子（宽度 66%），并使用`justify-content: center`将其居中。

底部容器的 flex 值为 2，使其高度是其兄弟容器的两倍。它有两个权重相等的盒子，其中一个（box 5）包含两个堆叠的盒子（`flex-direction: column`）。这个相当复杂的布局（见图 4-11）是用令人印象深刻的少量 CSS 实现的，并且通过更改几个 Flex 显示属性可以轻松调整。



```
.main-container {
  height: 800px;
  padding: 10px;
  border: 2px solid green;
  display: flex;
  flex-direction: column;
}

.container {
  flex: 1;
  display: flex;
}

.box {
  flex: 1;
  border: 2px solid red;
  padding: 10px;
  font-size: 30px;
}

#middle-container {
  justify-content: center;
}

#box3 {
  width: 66%;
  flex: initial;
}

#bottom-container {
  flex: 2;
}

#box5 {
  display: flex;
  flex-direction: column;
}
```

![dpj2 0411](img/dpj2_0411.png)

###### 图 4-11\. 嵌套的弹性盒子

弹性盒子为你的 HTML 内容提供了一个非常强大的尺寸和定位上下文，它能响应容器大小并易于调整。如果你希望内容以列而非行的方式排列，只需更改一个属性即可实现。若需更精确的定位和尺寸控制，可以使用 [CSS 网格布局](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout)，但我建议你最初将精力集中在弹性显示上——它代表了目前你在 CSS 学习上投资回报率最高的方向。更多示例可参考这篇关于弹性盒子的[优秀文章](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)和这份便捷的[速查表](https://flexboxsheet.com/)。

## 用内容填充占位符

在 HTML 中定义好内容块并用 CSS 定位后，现代数据可视化会使用 JavaScript 来构建其交互式图表、菜单、表格等。在现代浏览器中创建可视化内容（除了图像或多媒体标签）有多种方式，主要包括：

*   使用特殊 HTML 标签的可缩放矢量图形（SVG）

*   绘制到 2D `canvas` 上下文

*   绘制到 3D `canvas` WebGL 上下文，允许使用 OpenGL 命令的子集

*   使用现代 CSS 创建动画、图形基元等。

由于 SVG 是 D3（在许多方面是最大的 JavaScript 数据可视化库）的首选语言，你看到的许多酷炫的网页数据可视化，例如《*纽约时报*》的作品，都是使用它构建的。广义上说，除非你预计可视化中会有大量（>1,000）移动元素，或者需要使用特定的基于 `canvas` 的库，否则 SVG 可能是最佳选择。

通过使用矢量而非像素来表达其基元，SVG 通常能生成更清晰的图形，并能平滑地响应缩放操作。它在处理文本方面也表现得更好，这对于许多可视化来说至关重要。SVG 的另一个关键优势是用户交互（例如鼠标悬停或点击）是浏览器原生支持的，是标准 DOM 事件处理的一部分。^(11) 最后一点，由于图形组件构建在 DOM 上，你可以使用浏览器的开发工具（参见 “Chrome 的开发者工具”）来检查和调整它们。这使得调试和优化你的可视化比在 `canvas` 相对黑盒中寻找错误要容易得多。

当你需要超越简单的图形基元（如圆和线）时，例如整合 PNG 和 JPG 等图像，`canvas` 图形上下文就派上用场了。`canvas` 通常比 SVG 性能更好，因此任何包含大量移动元素^(12) 的内容最好渲染到 canvas 上。如果你有雄心壮志或想超越 2D 图形，你甚至可以通过使用特殊形式的 canvas 上下文——基于 OpenGL 的 WebGL 上下文——来释放现代显卡的强大威力。只需记住，用 SVG 可以轻松实现的用户交互（例如点击可视化元素），在 canvas 中通常需要手动从鼠标坐标推导，这增加了一层棘手的复杂性。

本书工具链末尾实现的诺贝尔奖数据可视化主要使用 D3 构建，因此 SVG 图形是本书的重点。熟练掌握 SVG 是现代基于网页的数据可视化的基础，让我们先来个入门介绍。

# 可缩放矢量图形

所有 SVG 创作都从 `<svg>` 根标签开始。所有图形元素，如圆和线，以及它们的组，都定义在 DOM 树的这个分支上。示例 4-3 展示了一个我们将在后续演示中使用的小型 SVG 上下文，一个带有 id `chart` 的浅灰色矩形。我们还包含了从 d3js.org 加载的 D3 库和项目文件夹中的 *script.js* JavaScript 文件。

##### 示例 4-3\. 一个基本的 SVG 上下文

```
<!DOCTYPE html>
<meta charset="utf-8">
<!-- A few CSS style rules -->
<style>
  svg#chart {
  background: lightgray;
  }
</style>

<svg id="chart" width="300" height="225">
</svg>

<!-- Third-party libraries and our JS script. -->
<script src="http://d3js.org/d3.v7.min.js"></script>
<script src="script.js"></script>
```

现在我们已经放置好了我们的小型 SVG 画布，让我们开始绘制一些东西。

## `<g>` 元素

我们可以使用组 `<g>` 元素将形状分组在 `<svg>` 元素内。正如我们将在“使用组”中看到的，组中包含的形状可以一起操作，包括更改它们的位置、缩放或不透明度。

## 圆

创建 SVG 可视化，从最简单的静态条形图到功能齐全的交互式地理杰作，都涉及将相当小的一组图形基元（如线、圆和非常强大的路径）组合在一起。每个元素都有自己的 DOM 标签，该标签会随其变化而更新。^(13) 例如，它的 *x* 和 *y* 属性会更改以反映其在 `<svg>` 或组（`<g>`）上下文中的任何平移。

让我们向我们的 `<svg>` 上下文添加一个圆来演示：

```
<svg id="chart" width="300" height="225">
  <circle r="15" cx="100" cy="50"></circle>
</svg>
```

添加一点 CSS 来提供圆的填充颜色：

```
#chart circle{ fill: lightblue }
```

这将生成图 4-12。请注意，*y* 坐标是从 `<svg>` `'#chart'` 容器的顶部开始测量的，这是常见的图形惯例。

![dpj2 0412](img/dpj2_0412.png)

###### 图 4-12\. 一个 SVG 圆

现在让我们看看如何为 SVG 元素应用样式。

## 应用 CSS 样式

图 4-12 中的圆使用 CSS 样式规则填充为浅蓝色：

```
#chart circle{ fill: lightblue }
```

在现代浏览器中，你可以使用 CSS 设置大多数 SVG 视觉样式，包括 `fill`、`stroke`、`stroke-width` 和 `opacity`。因此，如果我们想要一条粗的、半透明的绿色线（id 为 `total`），我们可以使用以下 CSS：

```
#chart line#total {
    stroke: green;
    stroke-width: 3px;
    opacity: 0.5;
}
```

你也可以将样式设置为标签的属性，尽管通常更推荐使用 CSS。

```
<svg>
  <circle r="15" cx="100" cy="50" fill="lightblue"></circle>
</svg>
```

### 提示

哪些 SVG 特性可以通过 CSS 设置，哪些不能，这常常令人困惑且容易出错。SVG 规范区分了元素[属性](http://bit.ly/28RR1Ne)和特性，前者更可能出现在有效的 CSS 样式中。你可以使用 Chrome 的 Elements 标签页及其自动完成功能来研究有效的 CSS 属性。同时，也要准备好应对一些意外情况。例如，SVG 文本的颜色由 `fill` 属性设置，而不是 `color` 属性。

对于 `fill` 和 `stroke`，你可以使用多种颜色约定：

*   命名的 HTML 颜色，例如 lightblue

*   使用 HTML 十六进制代码（#RRGGBB）；例如，白色是 #FFFFFF

*   RGB 值；例如，红色 = rgb(255, 0, 0)

*   RGBA 值，其中 A 是 alpha 通道（0–1）；例如，半透明蓝色是 rgba(0, 0, 255, 0.5)

除了使用 RGBA 调整颜色的 alpha 通道外，你还可以使用 SVG 元素的 `opacity` 属性来使其淡入淡出。不透明度在 D3 动画中经常使用。
```



描边宽度默认以像素为单位，但也可以使用点。

## 线条、矩形和多边形

我们将向图表中添加更多元素，以生成图 4-13。

![dpj2 0413](img/dpj2_0413.png)

###### 图 4-13\. 向我们的示例图表中添加一些元素

首先，我们将使用 `<line>` 标签向图表中添加几条简单的轴线。线条的位置由起始坐标（`x1`、`y1`）和结束坐标（`x2`、`y2`）定义：

```
<svg>
  <line x1="20" y1="20" x2="20" y2="130"></line>
  <line x1="20" y1="130" x2="280" y2="130"></line>
</svg>
```

我们还将使用 SVG 矩形在右上角添加一个示例图例框。矩形由相对于其父容器的 `x` 和 `y` 坐标以及宽度和高度定义：

```
<svg>
  <rect x="240" y="5" width="55" height="30"></rect>
</svg>
```

你可以使用 `<polygon>` 标签创建不规则多边形，该标签接受一个坐标对列表。让我们在图表的右下角创建一个三角形标记：

```
<svg>
  <polygon points="210,100, 230,100, 220,80"></polygon>
</svg>
```

我们将使用一点 CSS 来设置这些元素的样式：

```
#chart circle {fill: lightblue}
#chart line {stroke: #555555; stroke-width: 2}
#chart rect {stroke: red; fill: white}
#chart polygon {fill: green}
```

现在我们已经放置了一些图形基元，让我们看看如何向示例图表中添加一些文本。

## 文本

SVG 相对于光栅化的 `canvas` 上下文的一个关键优势在于其处理文本的方式。基于矢量的文本通常比基于像素的文本看起来清晰得多，并且也能受益于平滑的缩放。你也可以像调整任何 SVG 元素一样调整描边和填充属性。

让我们向示例图表中添加一些文本：一个标题和一个带标签的 y 轴（参见图 4-14）。

我们使用 `x` 和 `y` 坐标放置文本。一个重要的属性是 `text-anchor`，它规定了文本相对于其 x 位置的放置方式。选项有 `start`、`middle` 和 `end`；`start` 是默认值。

我们可以使用 `text-anchor` 属性来居中我们的图表标题。我们将 `x` 坐标设置为图表宽度的一半，然后将 `text-anchor` 设置为 `middle`：

```
<svg>
  <text id="title" text-anchor="middle" x="150" y="20">
    A Dummy Chart
  </text>
</svg>
```

与所有 SVG 基元一样，我们可以对文本应用缩放和旋转变换。为了标记我们的 y 轴，我们需要将文本旋转到垂直方向（示例 4-4）。按照惯例，旋转是按度数顺时针进行的，因此我们希望逆时针旋转 -90 度。默认情况下，旋转是围绕元素容器（`<svg>` 或组 `<g>`）的 (0,0) 点进行的。我们希望围绕文本自身的位置进行旋转，因此首先使用 `rotate` 函数的额外参数来平移旋转点。我们还希望首先将 `text-anchor` 设置为 `y axis label` 字符串的末尾，以便围绕其端点旋转。

##### 示例 4-4\. 旋转文本

```
<svg>
  <text x="20" y="20" transform="rotate(-90,20,20)"
      text-anchor="end" dy="0.71em">y axis label</text>
</svg>
```

在示例 4-4 中，我们利用了文本的 `dy` 属性，该属性与 `dx` 一起可用于对文本位置进行微调。在这种情况下，我们希望将其降低，以便在逆时针旋转时，它会位于 y 轴的右侧。

SVG 文本元素也可以用 CSS 设置样式。这里我们使用 `title` id 将图表的 `font-family` 设置为 `sans-serif`，将 `font-size` 设置为 `16px`，并使其稍大一些：

```
#chart {
background: #eee;
font-family: sans-serif;
}
#chart text{ font-size: 16px }
#chart text#title{ font-size: 18px }
```

![dpj2 0414](img/dpj2_0414.png)

###### 图 4-14\. 一些 SVG 文本

请注意，`text` 元素从图表的 CSS 中继承 `font-family` 和 `font-size`；你不必为每个 `text` 元素都指定。

## 路径

路径是最复杂和最强大的 SVG 元素，能够创建多线、多曲线的组件路径，这些路径可以闭合和填充，从而创建几乎任何你想要的形状。一个简单的例子是向我们的示例图表中添加一条小图表线，以生成图 4-15。

![dpj2 0415](img/dpj2_0415.png)

###### 图 4-15\. 从图表轴开始的红色线条路径

图 4-15 中的红色路径由以下 SVG 生成：

```
<svg>
  <path d="M20 130L60 70L110 100L160 45"></path>
</svg>
```

`path` 的 `d` 属性指定了绘制红线所需的一系列操作。让我们分解一下：

*   “M20 130”：移动到坐标 (20, 130)

*   “L60 70”：画一条线到 (60, 70)

*   “L110 100”：画一条线到 (110, 100)

*   “L160 45”：画一条线到 (160, 45)

你可以将 `d` 想象成给笔的一组指令，`M` 表示将笔从画布上抬起并移动到某点。

需要一点 CSS 样式。请注意，`fill` 被设置为 `none`；否则，为了创建填充区域，路径将被闭合，从终点到起点画一条线，并且任何封闭区域都将用默认颜色黑色填充：

```
#chart path {stroke: red; fill: none}
```

除了 `moveto 'M'` 和 `lineto 'L'` 之外，路径还有许多其他命令来绘制弧线、贝塞尔曲线等。SVG 弧线和曲线在数据可视化工作中很常用，D3 的许多库都使用了它们。^(14) 图 4-16 显示了一些由以下代码创建的 SVG 椭圆弧：

```
<svg id="chart" width="300" height="150">
  <path d="M40 40
           A30 40  
           0 0 1  
           80 80
           A50 50  0 0 1  160  80
           A30 30  0 0 1  190  80
">
</svg>
```

![1](img/#ch04.xhtml_co_webdev_101_CO5-1)

移动到位置 (40, 40) 后，绘制一个 x 半径为 30、y 半径为 40、终点为 (80, 80) 的椭圆弧。

![2](img/#ch04.xhtml_co_webdev_101_CO5-2)

第一个标志 (0) 设置 x 轴旋转，在这种情况下是常规的零。请参阅[此处](https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Paths#arcs)以获取可视化演示。最后两个标志 (0, 1) 分别是 `large-arc-flag`（指定使用椭圆的哪段弧）和 `sweep-flag`（指定使用由起点和终点定义的两个可能椭圆中的哪一个）。

![dpj2 0416](img/dpj2_0416.png)

###### 图 4-16\. 一些 SVG 椭圆弧

椭圆弧中使用的关键标志（`large-arc-flag` 和 `sweep-flag`）与大多数几何概念一样，演示比描述更好。图 4-17 显示了对于相同的相对起点和终点，更改标志的效果，如下所示：

```
<svg id="chart" width="300" height="150">
  <path d="M40 80
           A30 40  0 0 1  80 80
           A30 40  0 0 0  120  80
           A30 40  0 1 0  160  80
           A30 40  0 1 1  200  80
">
</svg>
```

![dpj2 0417](img/dpj2_0417.png)

###### 图 4-17\. 更改椭圆弧标志

除了线条和弧线之外，`path` 元素还提供了许多贝塞尔曲线，包括二次、三次以及两者的复合曲线。稍加努力，这些曲线可以创建你想要的任何线条路径。[SitePoint](http://www.sitepoint.com/closer-look-svg-path-data/) 上有一个很好的讲解，并配有精美的插图。

有关 `path` 元素及其参数的权威列表，请访问 [w3 源](http://www.w3.org/TR/SVG/paths.xhtml)。如需一个很好的总结，请参阅 [Jakob Jenkov 的介绍](http://tutorials.jenkov.com/svg/path-element.xhtml)。

## 缩放和旋转

正如其矢量特性所体现的那样，所有 SVG 元素都可以通过几何操作进行变换。最常用的是 `rotate`、`translate` 和 `scale`，但你也可以使用 `skewX` 和 `skewY` 进行倾斜，或者使用功能强大的多用途 `matrix` 变换。



让我们用一组相同的矩形来演示最流行的变换。图 4-18 中的变换矩形是这样实现的：

```
<svg id="chart" width="300" height="150">
  <rect width="20" height="40" transform="translate(60, 55)"
        fill="blue"/>
  <rect width="20" height="40" transform="translate(120, 55),
        rotate(45)" fill="blue"/>
  <rect width="20" height="40" transform="translate(180, 55),
        scale(0.5)" fill="blue"/>
  <rect width="20" height="40" transform="translate(240, 55),
        rotate(45),scale(0.5)" fill="blue"/>
</svg>
```

![dpj2 0418](img/dpj2_0418.png)

###### 图 4-18\. 一些 SVG 变换：`rotate(45)`、`scale(0.5)`、`scale(0.5)`，然后 `rotate(45)`

#### 注意

应用变换的顺序很重要。顺时针旋转 45 度，然后沿 x 轴平移，会使元素向东南方向移动；而反向操作则会先将其向左移动，然后再旋转。

## 使用分组

在构建可视化时，将视觉元素分组通常很有帮助。几个特定的用途是：

*   当你需要局部坐标系时（例如，如果你有一个图标的文本标签，并且你想指定其相对于图标的位置，而不是整个 `<svg>` 画布）。

*   如果你想对视觉元素的子集应用缩放和/或旋转变换。

SVG 为此提供了一个分组 `<g>` 标签，你可以将其视为 `<svg>` 画布内的一个迷你画布。分组可以包含分组，从而实现非常灵活的几何映射。^(15)

示例 4-5 将形状分组在画布中心，生成 图 4-19。请注意，`circle`、`rect` 和 `path` 元素的位置是相对于平移后的分组的。

##### 示例 4-5\. 对 SVG 形状进行分组

```
<svg id="chart" width="300" height="150">
  <g id="shapes" transform="translate(150,75)">
    <circle cx="50" cy="0" r="25" fill="red" />
    <rect x="30" y="10" width="40" height="20" fill="blue" />
    <path d="M-20 -10L50 -10L10 60Z" fill="green" />
    <circle r="10" fill="yellow">
  </g>
</svg>
```

![dpj2 0419](img/dpj2_0419.png)

###### 图 4-19\. 使用 SVG `<g>` 标签对形状进行分组

如果我们现在对分组应用变换，其中的所有形状都将受到影响。图 4-20 显示了将 图 4-19 缩放 0.75 倍然后旋转 90 度的结果，我们通过调整 `transform` 属性来实现，如下所示：

```
<svg id="chart" width="300" height="150">
  <g id="shapes",
     transform = "translate(150,75),scale(0.5),rotate(90)">
     ...
</svg>
```

![dpj2 0420](img/dpj2_0420.png)

###### 图 4-20\. 变换 SVG 分组

## 分层与透明度

SVG 元素添加到 DOM 树的顺序很重要，后添加的元素优先级更高，会覆盖其他元素。例如，在 图 4-19 中，三角形路径遮挡了红色圆形和蓝色矩形，而它又被黄色圆形所遮挡。

操作 DOM 顺序是 JavaScript 数据可视化的重要组成部分（例如，D3 的 `insert` 方法允许你在现有 SVG 元素之前放置一个新元素）。

元素的透明度可以使用 `rgba(R,G,B,A)` 颜色的 alpha 通道或更方便的 `opacity` 属性来操作。两者都可以通过 CSS 设置。对于叠加的元素，不透明度是累积的，如 图 4-21 中的彩色三角形所示，该图由以下 SVG 生成：

```
<style>
  #chart circle { opacity: 0.33 }
</style>

<svg id="chart" width="300" height="150">
  <g transform="translate(150, 75)">
    <circle cx="0" cy="-20" r="30" fill="red"/>
    <circle cx="17.3" cy="10" r="30" fill="green"/>
    <circle cx="-17.3" cy="10" r="30" fill="blue"/>
  </g>
</svg>
```

![dpj2 0421](img/dpj2_0421.png)

###### 图 4-21\. 使用 SVG 操作不透明度

这里演示的 SVG 元素是在 HTML 中手工编码的，但在数据可视化工作中，它们几乎总是通过编程方式添加的。因此，基本的 D3 工作流程是使用数据文件来指定属性和特性，从而将 SVG 元素添加到可视化中。

## JavaScript 驱动的 SVG

SVG 图形由 DOM 标签描述这一事实，相较于 `<canvas>` 这样的黑盒具有许多优势。例如，它允许非程序员创建或调整图形，并且对调试非常有利。

在 Web 数据可视化中，几乎所有的 SVG 元素都将通过 JavaScript 创建，通常使用像 D3 这样的库。你可以使用浏览器的 Elements 标签页（参见 “Chrome 的开发者工具”）来检查此脚本的结果，这是完善和调试工作的绝佳方式（例如，解决恼人的视觉故障）。

作为即将到来的内容的一个小预览，让我们使用 D3 在 SVG 画布上散布几个红色圆形。画布和圆形的尺寸包含在一个发送给 `chartCircles` 函数的 `data` 对象中。

我们使用一个小的 HTML 占位符作为 `<svg>` 元素：

```
<!DOCTYPE html>
<meta charset="utf-8">

<style>
  #chart { background: lightgray; }
  #chart circle {fill: red}
</style>

<body>
  <svg id="chart"></svg>

  <script src="http://d3js.org/d3.v7.min.js"></script>
  <script src="script.js"></script>
</body>
```

有了我们的占位符 SVG `chart` 元素，*script.js* 文件中的一点 D3 代码被用来将一些数据转换为散布的圆形（参见 图 4-22）：

```
// script.js

var chartCircles = function(data) {

    var chart = d3.select('#chart');
    // Set the chart height and width from data
    chart.attr('height', data.height).attr('width', data.width);
    // Create some circles using the data
    chart.selectAll('circle').data(data.circles)
        .enter()
        .append('circle')
        .attr('cx', function(d) { return d.x })
        .attr('cy', d => d.y) 
        .attr('r', d => d.r);
};

var data = {
    width: 300, height: 150,
    circles: [
        {'x': 50, 'y': 30, 'r': 20},
        {'x': 70, 'y': 80, 'r': 10},
        {'x': 160, 'y': 60, 'r': 10},
        {'x': 200, 'y': 100, 'r': 5},
    ]
};

chartCircles(data);
```

![1](img/#ch04.xhtml_co_webdev_101_CO6-1)

这是现代的基于箭头的简写匿名函数，等同于上面一行的长形式。D3 大量使用这些函数来访问绑定数据对象的属性，因此这种新语法是一个巨大的进步。

![dpj2 0422](img/dpj2_0422.png)

###### 图 4-22\. D3 生成的圆形

我们将在 第 17 章 中确切地看到 D3 是如何施展其魔力的。现在，让我们总结一下本章所学的内容。

# 总结

本章为初露头角的数据可视化者提供了一套基本的现代 Web 开发技能。它展示了网页的各种元素（HTML、CSS 样式表、JavaScript 和媒体文件）如何通过 HTTP 传输，并在被浏览器接收后组合成用户看到的网页。我们看到了如何使用 HTML 标签（如 `div` 和 `p`）来描述内容块，然后使用 CSS 进行样式设置和定位。我们还介绍了 Chrome 的 Elements 和 Sources 标签页，它们是关键的浏览器开发工具。最后，我们对 SVG 进行了简要介绍，这是大多数现代 Web 数据可视化的表达语言。当我们的工具链扩展到 D3 可视化时，这些技能将得到扩展，并且新的技能将在上下文中引入。



^(1) 目前有一些有趣的替代方案，它们并非完整的框架，却正引起热议，例如 [Alpine 和 htmx](https://www.saaspegasus.com/guides/modern-javascript-for-django-developers/htmx-alpine/)，它们与 Django 和 [Flask](https://testdriven.io/blog/flask-htmx-tailwind/) 等 Python Web 服务器配合得很好。

^(2) 我已替你踩过坑了。

^(3) 你可以在 HTML 标签中使用 `style` 属性来设置样式，但这通常是一种不好的实践。最好使用在 CSS 中定义的类和 ID。

^(4) 正如 [Mike Bostock](http://bost.ocks.org/mike/d3/workshop/#8) 所演示的那样（在此向 Paul Irish 致谢）。

^(5) 这与以编程方式设置样式不同，后者是一种极其强大的技术，允许样式根据用户交互进行调整。

^(6) 这通常被认为是不好的实践，通常表明 CSS 结构不佳。请极其谨慎地使用，因为它可能会让协作开发变得非常困难。

^(7) Douglas Crockford 在他著名的简短著作 *JavaScript: The Good Parts* (O’Reilly) 中对此进行了精辟的讨论。

^(8) 能够操作属性在尝试让可缩放矢量图形 (SVG) 工作时特别有用。

^(9) 日志记录是跟踪数据在应用中流动的好方法。我建议你在此采用一致的方法。

^(10) [这里有一个讨论串，展示了针对该问题的多种多样的*解决方案*，但没有一个能称得上优雅。](https://stackoverflow.com/questions/19461521/how-to-center-an-element-horizontally-and-vertically)

^(11) 使用 `canvas` 图形上下文时，你通常必须自己设计事件处理。

^(12) 这个数字会随时间和所讨论的浏览器而变化，但作为一个粗略的经验法则，SVG 通常在几千个元素时开始变得吃力。

^(13) 你应该能够使用浏览器的开发工具来实时查看标签属性的更新。

^(14) [Mike Bostock 的弦图](http://bl.ocks.org/mbostock/4062006)是一个很好的例子，它使用了 D3 的 `chord` 函数。

^(15) 例如，一个身体组可以包含一个手臂组，手臂组可以包含一个手组，手组可以包含手指元素。

# 第二部分. 获取你的数据

在本书的这一部分，我们将开始沿着数据可视化工具链（参见 图 II-1）进行探索，首先用几章的篇幅介绍如何在数据未提供给你的情况下获取数据。

在 第 5 章 中，我们将了解如何从网络上获取数据，使用 Python 的 `requests` 库来抓取基于网络的文件并消费 RESTful API。我们还将了解如何使用几个封装了更复杂 Web API 的 Python 库，即 Twitter（使用 Python 的 Tweepy）和 Google Docs。本章最后以一个使用 `BeautifulSoup` 库进行轻量级 [网络抓取](https://en.wikipedia.org/wiki/Web_scraping) 的示例结束。

在 第 6 章 中，我们将使用 Scrapy，Python 的工业级网络抓取器，来获取我们将用于 Web 可视化的诺贝尔奖数据集。有了这个*脏*数据集在手，我们就可以为本书的下一部分 第三部分 做好准备了。

![dpj2 p223](img/dpj2_p223.png)

###### 图 II-1. 我们的数据可视化工具链：获取数据

### 提示

你可以在 [本书的 Github 仓库](https://github.com/Kyrand/dataviz-with-python-and-js-ed-2) 找到本书这一部分的代码。

# 第 5 章. 使用 Python 从网络获取数据

数据可视化人员技能组合的一个基本部分是以尽可能干净的形式获取正确的数据集。有时你会得到一个干净、整洁的数据集进行分析，但更多时候，你的任务是寻找数据和/或清理提供的数据。

而且如今，获取数据通常意味着从网络上获取。有多种方法可以实现这一点，Python 提供了一些优秀的库，使数据抓取变得容易。

从网络获取数据的主要方式有：

*   通过 HTTP 获取原始数据文件，格式为公认的数据格式（例如 JSON 或 CSV）

*   使用专用 API 获取数据

*   通过 HTTP 获取网页并在本地解析所需数据来抓取数据

本章将依次处理这些方法，但首先让我们熟悉一下最好的 Python HTTP 库：`requests`。

# 使用 requests 库获取网络数据

正如我们在 第 4 章 中所看到的，Web 浏览器用于构建网页的文件是通过超文本传输协议 (HTTP) 通信的，该协议最初由 [Tim Berners-Lee](https://en.wikipedia.org/wiki/Tim_Berners-Lee) 开发。获取网络内容以解析数据涉及发出 HTTP 请求。

处理 HTTP 请求是任何通用语言的重要组成部分，但过去用 Python 获取网页是一件相当麻烦的事情。老牌的 `urllib2` 库并不友好，API 非常笨重。[`requests`](http://docs.python-requests.org/en/latest/)，由 Kennith Reitz 提供，改变了这一点，使 HTTP 请求变得相对轻松，并迅速确立了自己作为首选 Python HTTP 库的地位。

`requests` 不是 Python 标准库^(1) 的一部分，但它是 [Anaconda 包](http://docs.continuum.io/anaconda/pkg-docs) 的一部分（参见 第 1 章）。如果你不使用 Anaconda，以下 `pip` 命令应该可以完成任务：

```
$ pip install requests
Downloading/unpacking requests
...
Cleaning up...
```

如果你使用的是 2.7.9 之前的 Python 版本（我强烈建议尽可能使用 Python 3+），那么使用 `requests` 可能会产生一些 [安全套接字层 (SSL)](https://en.wikipedia.org/wiki/SSL) 警告。升级到较新的 SSL 库应该可以解决这个问题：^(2)

```
$ pip install --upgrade ndg-httpsclient
```

现在你已经安装了 `requests`，就可以执行本章开头提到的第一个任务，从网络上抓取一些原始数据文件了。

# 使用 requests 获取数据文件

Python 解释器会话是测试 `requests` 功能的好方法，所以找一个友好的本地命令行，启动 IPython，并导入 `requests`：

```
$ ipython
Python 3.8.9 (default, Apr  3 2021, 01:02:10)
...

In [1]: import requests
```

为了演示，让我们使用该库下载一个维基百科页面。我们使用 `requests` 库的 `get` 方法来获取页面，并按照惯例将结果赋值给一个 `response` 对象。

```
response = requests.get(\
"https://en.wikipedia.org/wiki/Nobel_Prize")
```

让我们使用 Python 的 [`dir`](https://docs.python.org/3/library/functions.xhtml#dir) 方法来获取 `response` 对象的属性列表：

```
dir(response)
```

```
Out:
...
 ['content',
 'cookies',
 'elapsed',
 'encoding',
 'headers',
 ...
 'iter_content',
 'iter_lines',
 'json',
 'links',
 ...
 'status_code',
 'text',
 'url']
```

这些属性大多不言自明，共同提供了关于生成的 HTTP 响应的大量信息。通常你只会使用其中一小部分属性。首先，让我们检查响应的状态：

```
response.status_code
Out: 200
```



正如所有优秀的极简 Web 开发者所知，200 是[HTTP 状态码](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)中表示“OK”的代码，意味着请求成功。除了 200，最常见的状态码有：

401（未授权）
尝试进行未授权的访问

400（错误请求）
试图以错误的方式访问 Web 服务器

403（禁止访问）
与 401 类似，但没有提供登录机会

404（未找到）
试图访问一个不存在的网页

500（服务器内部错误）
一个通用的、涵盖所有情况的错误

例如，如果我们请求时拼写错误，要求查看`SNoble_Prize`页面，就会得到一个 404（未找到）错误：

```
not_found_response = requests.get(\
"http://en.wikipedia.org/wiki/SNobel_Prize")
not_found_response.status_code
Out: 404
```

对于拼写正确的请求所返回的 200 OK 响应，让我们看看返回的一些信息。可以通过`headers`属性快速概览：

```
response.headers
```

```
Out: {
  'date': 'Sat, 23 Oct 2021 23:58:49 GMT',
  'server': 'mw1435.eqiad.wmnet',
  'content-encoding': 'gzip', ...
  'last-modified': 'Sat, 23 Oct 2021 17:14:09 GMT', ...
  'content-type': 'text/html; charset=UTF-8'...
  'content-length': '88959'
  }
```

这显示了，除其他信息外，返回的页面是 gzip 编码的，大小为 87 KB，`content-type`为`text/html`，使用 Unicode UTF-8 编码。

既然我们知道返回的是文本，我们可以使用响应的`text`属性来查看内容：

```
response.text
#Out: u'<!DOCTYPE html>\n<html lang="en"
#dir="ltr" class="client-nojs">\n<head>\n<meta charset="UTF-8"
#/>\n<title>Nobel Prize - Wikipedia, the free
#encyclopedia</title>\n<script>document.documentElement... =
```

这表明我们确实得到了维基百科的 HTML 页面，其中包含一些内联 JavaScript。正如我们将在“抓取数据”中看到的，为了理解这些内容，我们需要一个解析器来读取 HTML 并提供内容块。

现在我们已经从网上获取了一个原始页面，让我们看看如何使用`requests`来消费 Web 数据 API。

# 使用 Python 消费来自 Web API 的数据

如果你需要的数据文件不在网上，很可能有一个应用程序编程接口（API）在提供你需要的数据。使用它将涉及向相应的服务器发出请求，以固定格式或你可以在请求中指定的格式检索数据。

Web API 最流行的数据格式是 JSON 和 XML，尽管也存在一些晦涩的格式。对于 JavaScript 数据可视化工具来说，JavaScript 对象表示法（JSON）显然是首选（参见“数据”）。幸运的是，它也开始占据主导地位。

创建 Web API 有不同的方法，几年来，存在于 Web 上的三种主要 API 类型之间曾有过一场小小的架构之争：

[REST](https://en.wikipedia.org/wiki/Representational_state_transfer)
REpresentational State Transfer（表述性状态转移）的缩写，使用 HTTP 动词（GET、POST 等）和统一资源标识符（URI；例如，*/user/kyran*）的组合来访问、创建和修改数据。

[XML-RPC](https://en.wikipedia.org/wiki/XML-RPC)
一种使用 XML 编码和 HTTP 传输的远程过程调用（RPC）协议。

[SOAP](https://en.wikipedia.org/wiki/SOAP)
Simple Object Access Protocol（简单对象访问协议）的缩写，使用 XML 和 HTTP。

这场战斗似乎正在以[RESTful API](http://en.wikipedia.org/wiki/Representational_state_transfer)的胜利而告终，这是一件非常好的事情。除了 RESTful API 更优雅、更易于使用和实现（参见[待添加链接]）之外，这里的一些标准化使得你更有可能识别并快速适应遇到的新 API。理想情况下，你将能够重用现有代码。现在有一个新参与者登场，即[GraphQL](https://www.howtographql.com/basics/1-graphql-is-the-better-rest/)，它自称是更好的 REST，但作为数据可视化者，你更有可能消费的是传统的 RESTful API。

大多数对远程数据的访问和操作可以用 CRUD（创建、检索、更新、删除）这个首字母缩写来概括，最初是用来描述关系数据库中实现的所有主要功能。HTTP 提供了与 CRUD 对应的 POST、GET、PUT 和 DELETE 动词，REST 抽象建立在对这些动词的使用之上，作用于[统一资源标识符（URI）](https://en.wikipedia.org/wiki/Uniform_Identifier)。

关于什么是和什么不是正确的 RESTful 接口的讨论可能相当复杂，但本质上，URI（例如，*[`example.com/api/items/2`](http://example.com/api/items/2)*）应包含执行 CRUD 操作所需的所有信息。特定的操作（例如，GET 或 DELETE）由 HTTP 动词指定。这排除了像 SOAP 这样的架构，它们将有状态信息放在请求头的元数据中。可以将 URI 想象为数据的虚拟地址，而 CRUD 是你可以在其上执行的所有操作。

作为热衷于获取一些有趣数据集的数据可视化者，我们在这里是热切的消费者，因此我们选择的 HTTP 动词是 GET，接下来的示例将重点介绍如何使用各种知名的 Web API 获取数据。希望会显现出一些模式。

尽管无状态 URI 和使用 CRUD 动词这两个约束对 RESTful API 的形式是一个很好的限制，但主题上仍然存在许多变体。

## 使用 requests 消费 RESTful Web API

`requests`围绕主要的 HTTP 请求动词提供了相当多的功能。要获得良好的概述，请参阅[requests 快速入门](http://docs.python-requests.org/en/latest/user/quickstart/)。为了获取数据，你几乎只会使用 GET 和 POST，其中 GET 是使用最广泛的动词。POST 允许你模拟 Web 表单，包括登录详情、字段值等。在那些你需要驱动一个带有许多选项选择器的 Web 表单的情况下，`requests`使得使用 POST 进行自动化变得容易。GET 涵盖了几乎所有其他情况，包括无处不在的[RESTful API](http://bit.ly/1a1kVX5)，它们提供了网络上越来越多的格式良好的数据。

让我们看看一个更复杂的`requests`用法，获取带有参数的 URL。[经济合作与发展组织（OECD）](http://bit.ly/1WRjrKI)在其网站上提供了一些[有用的数据集](https://data.oecd.org/)。这些数据集主要提供 OECD 成员国的经济指标和统计数据，这些数据可以构成许多有趣可视化的基础。OECD 提供了一些自己的可视化，例如一个[允许你将你的国家与其他 OECD 国家进行比较](http://www.oecd.org/statistics/compare-your-country.htm)的工具。

OECD 的 Web API 在[这里](https://data.oecd.org/api/sdmx-json-documentation/)有描述，查询是用数据集名称（`dsname`）和一些用点分隔的维度构建的，每个维度可以是多个用`+`分隔的值。URL 也可以接受由`?`发起并用`&`分隔的标准 HTTP 参数：

```
<root_url>/<dsname>/<dim 1>.<dim 2>...<dim n>
/all?param1=foo&param2=baa..
<dim 1> = 'AUS'+'AUT'+'BEL'...
```

因此，以下是一个有效的 URL：

```
http://stats.oecd.org/sdmx-json/data/QNA   
    /AUS+AUT.GDP+B1_GE.CUR+VOBARSA.Q       
    /all?startTime=2009-Q2&endTime=2011-Q4 
```

![1](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO1-1)

指定 QNA（季度国民账户）数据集。

![2](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO1-2)

四个维度：按地点、主题、度量和频率。



![3](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO1-3)

数据覆盖 2009 年第二季度至 2011 年第四季度。

让我们构建一个小型 Python 函数来查询 OECD 的 API（示例 5-1）。

##### 示例 5-1. 为 OECD API 构建 URL

```
OECD_ROOT_URL = 'http://stats.oecd.org/sdmx-json/data'

def make_OECD_request(dsname, dimensions, params=None, \
root_dir=OECD_ROOT_URL):
    """ Make a URL for the OECD API and return a response """

    if not params: 
        params = {}

    dim_args = ['+'.join(d) for d in dimensions] 
    dim_str = '.'.join(dim_args)

    url = root_dir + '/' + dsname + '/' + dim_str + '/all'
    print('Requesting URL: ' + url)
    return requests.get(url, params=params) 
```

![1](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO2-1)

你不应该在 Python 函数默认参数中使用可变值，例如`{}`。关于这个常见陷阱的解释，请参见[此处](http://docs.python-guide.org/en/latest/writing/gotchas/)。

![2](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO2-2)

我们首先使用 Python 列表推导式和`join`方法创建一个维度列表，其中成员用加号连接（例如，[*USA+AUS*, … ]）。然后再次使用`join`将`dim_str`的成员用句点连接起来。

![3](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO2-3)

请注意，`requests`的`get`方法可以接受一个参数字典作为其第二个参数，用于构建 URL 查询字符串。

我们可以这样使用此函数，来获取 2009 年至 2010 年美国和澳大利亚的经济数据：

```
response = make_OECD_request('QNA',
    (('USA', 'AUS'),('GDP', 'B1_GE'),('CUR', 'VOBARSA'), ('Q')),
    {'startTime':'2009-Q1', 'endTime':'2010-Q1'})
```

```
Requesting URL: http://stats.oecd.org/sdmx-json/data/QNA/
    USA+AUS.GDP+B1_GE.CUR+VOBARSA.Q/all
```

现在，要查看数据，我们只需检查响应是否正常，然后查看字典键：

```
if response.status_code == 200:
   json = response.json()
   json.keys()
Out: [u'header', u'dataSets', u'structure']
```

生成的 JSON 数据采用[SDMX](https://en.wikipedia.org/wiki/SDMX)格式，旨在促进统计数据的交流。这不是最直观的格式，但数据集的结构往往不尽如人意。好消息是，Python 是整理数据的绝佳语言。对于 Python 的[Pandas 库](http://pandas.pydata.org/)（参见第 8 章），有[pandaSDMX](https://pypi.python.org/pypi/pandaSDMX)，它目前处理基于 XML 的格式。

OECD API 本质上是 RESTful 的，所有查询都包含在 URL 中，HTTP 动词 GET 指定获取操作。如果没有专门的 Python 库可用于使用该 API（例如，用于 Twitter 的 Tweepy），那么你最终可能需要编写类似示例 5-1 的代码。`requests`是一个非常友好、设计精良的库，几乎可以处理使用 Web API 所需的所有操作。

## 获取诺贝尔数据可视化的国家数据

有一些国家统计数据对于我们将使用工具链构建的诺贝尔奖可视化非常有用。人口规模、三位字母的国际代码（例如，GDR、USA）和地理中心在可视化国际奖项及其分布时可能很有用。[REST countries](https://restcountries.eu/)是一个方便的 RESTful 网络资源，提供各种国际统计数据。让我们用它来获取一些数据。

对 REST countries 的请求采用以下形式：

```
https://restcountries.eu/rest/v1/<field>/<name>?<params>
```

与 OECD API（参见示例 5-1）一样，我们可以创建一个简单的调用函数，以便轻松访问 API 的数据，如下所示：

```
REST_EU_ROOT_URL = "http://restcountries.eu/rest/v1"

def REST_country_request(field='all', name=None, params=None):

    headers={'User-Agent': 'Mozilla/5.0'} 

    if not params:
        params = {}

    if field == 'all':
         response = requests.get(REST_EU_ROOT_URL + '/all')
         return response.json()

    url = '%s/%s/%s'%(REST_EU_ROOT_URL, field, name)
    print('Requesting URL: ' + url)
    response = requests.get(url, params=params, headers=headers)

    if not response.status_code == 200: 
        raise Exception('Request failed with status code ' \
        + str(response.status_code))

     return response.json() # JSON encoded data
```

![1](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO3-1)

在请求头中指定有效的`User-Agent`通常是个好主意。否则，某些网站可能会拒绝请求。

![2](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO3-2)

在返回响应之前，确保它具有正常（200）的 HTTP 代码；否则，抛出一个带有有用消息的异常。

有了`REST_country_request`函数，让我们获取所有使用美元作为货币的国家列表：

```
response = REST_country_request('currency', 'usd')
response
Out:
[{u'alpha2Code': u'AS',
  u'alpha3Code': u'ASM',
  u'altSpellings': [u'AS',
  ...
  u'capital': u'Pago Pago',
  u'currencies': [u'USD'],
  u'demonym': u'American Samoan',
  ...
  u'latlng': [12.15, -68.266667],
  u'name': u'Bonaire',
  ...
  u'name': u'British Indian Ocean Territory',
  ...
  u'name': u'United States Minor Outlying Islands',
  ... ]}]
```

REST countries 的完整数据集相当小，因此为了方便，我们将存储一份副本作为 JSON 文件。我们将在后面的章节中，在探索性和展示性数据可视化中使用它：

```
import json

country_data = REST_country_request() # all world data

with open('data/world_country_data.json', 'w') as json_file:
    json.dump(country_data, json_file)
```

现在我们已经编写了几个自己的 API 消费者，让我们看看一些专门的库，它们将一些较大的 Web API 包装成易于使用的形式。

# 使用库访问 Web API

`requests`能够与几乎所有 Web API 进行协商，通常像[链接待定]中演示的小函数就是你所需要的。但是，随着 API 开始添加身份验证并且数据结构变得更加复杂，一个好的包装库可以省去很多麻烦并减少繁琐的簿记工作。在本节中，我将介绍一些更流行的[包装库](https://en.wikipedia.org/wiki/Wrapper_library)，让你了解工作流程和一些有用的起点。

## 使用 Google 电子表格

如今，拥有*在云端*的实时数据集变得越来越普遍。因此，例如，你可能会发现自己需要可视化一个 Google 电子表格的各个方面，该电子表格是一个小组的共享数据池。我倾向于将这些数据从 Google-plex 中取出并放入 Pandas 中开始探索（参见第 11 章），但一个好的库可以让你*就地*访问和调整数据，根据需要处理网络流量。

[Gspread](https://github.com/burnash/gspread)是访问 Google 电子表格最著名的 Python 库，使这项工作变得相对轻松。

你需要[OAuth 2.0](https://en.wikipedia.org/wiki/OAuth)凭据才能使用该 API。^(3) 最新的指南可以在[此处](http://bit.ly/292nobI)找到。按照这些说明操作应该会提供一个包含你私钥的 JSON 文件。

你需要安装`gspread`和最新的`google-auth`客户端库。以下是使用`pip`进行安装的方法。



```
$ pip install gspread
$ pip install --upgrade google-auth
```

根据你的系统，可能还需要安装 `PyOpenSSL`：

```
$ pip install PyOpenSSL
```

更多详情和故障排除，请参阅 [Read the Docs](http://bit.ly/28W0XqK)。

#### 注意

Google 的 API 假定你尝试访问的电子表格由你的 API 账户拥有或共享，而非你的个人账户。用于共享电子表格的电子邮件地址可在你的 [Google 开发者控制台](http://bit.ly/28SSIbd) 以及使用 API 所需的 JSON 凭据密钥中找到。它应该类似于 `account-1@My Project…iam.gserviceaccount.com`。

安装这些库后，你应该只需几行代码就能访问任何电子表格。我使用的是 Microbe-scope 电子表格，你可以在 [这里](http://bit.ly/1UgxdpH) 查看。示例 5-2 展示了如何加载该电子表格。

##### 示例 5-2. 打开 Google 电子表格

```
import gspread

gc = gspread.service_account(\
                   filename='data/google_credentials.json') 

ss = gc.open("Microbe-scope") 
```

![1](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO4-1)

JSON 凭据文件是 Google 服务提供的文件，通常格式为 `My Project-b8ab5e38fd68.json`。

![2](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO4-2)

这里我们通过名称打开电子表格。其他方式有 `open_by_url` 或 `open_by_id`。详情请参阅 [此处](http://gspread.readthedocs.org/en/latest/index.xhtml#gspread.Client)。

现在我们已经获取了电子表格，可以查看它包含的工作表：

```
ss.worksheets()
Out:
[<Worksheet 'bugs' id:0>,
 <Worksheet 'outrageous facts' id:430583748>,
 <Worksheet 'physicians per 1,000' id:1268911119>,
 <Worksheet 'amends' id:1001992659>]

ws = ss.worksheet('bugs')
```

从电子表格中选择了工作表 `bugs` 后，`gspread` 允许你访问和更改列、行和单元格的值（假设工作表不是只读的）。因此，我们可以使用 `col_values` 命令获取第二列的值：

```
ws.col_values(1)
Out: [None,
 'grey = not plotted',
 'Anthrax (untreated)',
 'Bird Flu (H5N1)',
 'Bubonic Plague (untreated)',
 'C.Difficile',
 'Campylobacter',
 'Chicken Pox',
 'Cholera',...]
```

### 提示

如果在使用 `gspread` 访问 Google 电子表格时遇到 `BadStatusLine` 错误，可能是因为会话已过期。重新打开电子表格应该可以恢复正常。这个 [已知的 `gspread` 问题](http://bit.ly/291Vlch) 提供了更多信息。

虽然你可以直接使用 `gspread` 的 API 和 Matplotlib 等绘图库进行绘图，但我更喜欢将整个工作表发送给 Pandas，这是 Python 强大的程序化电子表格工具。这可以通过 `gspread` 的 `get_all_records` 轻松实现，它返回一个字典列表。这个列表可以直接用于初始化 Pandas 的 `DataFrame`（参见 “DataFrame”）：

```
df = pd.DataFrame(ws.get_all_records(expected_headers=[]))
df.info()
Out:
<class 'pandas.core.frame.DataFrame'>
Int64Index: 41 entries, 0 to 40
Data columns (total 23 columns):
                                          41 non-null object
average basic reproductive rate           41 non-null object
case fatality rate                        41 non-null object
infectious dose                           41 non-null object
...
upper R0                                  41 non-null object
viral load in acute stage                 41 non-null object
yearly fatalities                         41 non-null object
dtypes: object(23)
memory usage: 7.5+ KB
```

在 第 11 章 中，我们将看到如何交互式地探索 `DataFrame` 的数据。

## 使用 Tweepy 调用 Twitter API

社交媒体的兴起产生了大量数据，并激发了人们对其包含的社交网络、热门标签和媒体风暴进行可视化的兴趣。Twitter 的广播网络可能是酷炫数据可视化最丰富的来源，其 API 提供了按用户、标签、日期等过滤的推文^(4)。

Python 的 Tweepy 是一个易于使用的 Twitter 库，提供了许多有用的功能，例如用于流式传输实时 Twitter 更新的 `StreamListener` 类。要开始使用它，你需要一个 Twitter 访问令牌，你可以按照 [Twitter 文档](https://dev.twitter.com/oauth/overview/application-owner-access-tokens) 中的说明创建你的 Twitter 应用程序来获取。创建此应用程序后，你可以通过点击 [你的 Twitter 应用页面](https://apps.twitter.com/) 上的链接来获取应用的密钥和访问令牌。

Tweepy 通常需要此处所示的四个授权元素：

```
# 用于访问 Twitter API 的用户凭据变量
access_token = "2677230157-Ze3bWuBAw4kwoj4via2dEntU86...TD7z"
access_token_secret = "DxwKAvVzMFLq7WnQGnty49jgJ39Acu...paR8ZH"
consumer_key = "pIorGFGQHShuYQtIxzYWk1jMD"
consumer_secret = "yLc4Hw82G0Zn4vTi4q8pSBcNyHkn35BfIe...oVa4P7R"
```

定义了这些之后，访问推文就再简单不过了。这里我们使用令牌和密钥创建一个 OAuth `auth` 对象，并用它来启动一个 API 会话。然后我们可以获取我们时间线上的最新推文：

```
In [0]: import tweepy

        auth = tweepy.OAuthHandler(consumer_key,\
                                   consumer_secret)
        auth.set_access_token(access_token, access_token_secret)

        api = tweepy.API(auth)

        public_tweets = api.home_timeline()
        for tweet in public_tweets:
            print(tweet.text)
```

```
RT @Glinner: Read these tweets https://t.co/QqzJPsDxUD
Volodymyr Bilyachat https://t.co/VIyOHlje6b +1 bmeyer
#javascript
RT @bbcworldservice: If scientists edit genes to
make people healthier does it change what it means to be
human? https://t.co/Vciuyu6BCx h…
RT @ForrestTheWoods:
Launching something pretty cool tomorrow. I'm excited. Keep
...
```

Tweepy 的 `API` 类提供了许多便捷方法，你可以在 [Tweepy 文档](http://docs.tweepy.org/en/v3.2.0/api.xhtml#api-reference) 中查看。一个常见的可视化是使用网络图来展示 Twitter 子群体中朋友和关注者的模式。Tweepy 的 `followers_ids`（获取所有关注者）和 `friends_ids`（获取所有被关注者）方法可用于构建这样的网络：

```
my_follower_ids = api.get_follower_ids() 

followers_tree = {'followers': []}
for id in my_follower_ids:
    # 获取你关注者的关注者
    try:
         follower_ids = api.get_follower_ids(user_id=id) 
    except tweepy.errors.Unauthorized:
         print("Unauthorized to access user %d's followers"\
               %(id))

    followers_tree['followers'].append(\
        {'id': id, 'follower_ids': follower_ids})
```

![1](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO5-1)

获取你的关注者 ID 列表（例如 `[1191701545, 1554134420, …]`）。

![2](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO5-2)

`follower_ids` 的第一个参数可以是用户 ID 或屏幕名称。

请注意，如果你尝试为任何拥有超过一百个关注者的人构建网络，你可能会遇到速率限制错误（解释请参见 [此处](https://stackoverflow.com/questions/61278571/understanding-twitter-api-rate-limits-using-sandbox-environment-and-searchtweets)）。为了克服这个问题，你需要实现一些基本的速率限制，将你的请求次数减少到每 15 分钟 180 次。或者，你可以向 Twitter 付费购买高级账户。



通过映射关注者的关注者，你可以创建一个连接网络，这可能会揭示围绕特定个人或主题的群体和子群体的一些有趣信息。在[Gabe Sawhney 的博客](http://gabesawhney.com/visualizing-twitter-clusters-with-gephi-update/)上有一个很好的 Twitter 分析示例。

Tweepy 最酷的功能之一是它的`StreamListener`类，它使得实时收集和处理过滤后的推文变得容易。许多令人难忘的可视化作品都使用了 Twitter 流的实时更新，例如[tweetping](http://tweetping.net/)。让我们设置一个小流来记录提及 Python、JavaScript 和 Dataviz 的推文。这里我们只是将结果打印到屏幕上（在`on_data`中），但通常你会将它们缓存到文件或数据库中（或者使用 SQLite 两者都做）。

```python
import json

class MyStream(tweepy.Stream):
    """ Customized tweet stream """

    def on_data(self, tweet):
        """Do something with the tweet data..."""
        print(tweet)

    def on_error(self, status):
        return True # keep stream open

stream = MyStream(consumer_key, consumer_secret,\
                     access_token, access_token_secret)
# Start the stream with track list of keywords
stream.filter(track=['python', 'javascript', 'dataviz'])
```

既然我们已经体验了在寻找有趣数据时可能遇到的 API 类型，那么让我们来看看主要的技术，如果你像通常情况一样，没有人以整洁、用户友好的形式提供你想要的数据：使用 Python 进行数据抓取。

# 数据抓取

抓取是用于从网络上获取那些并非设计为可程序化消费的数据的实践的主要隐喻。这是一个相当好的隐喻，因为抓取通常在于在移除过多和过少之间取得平衡。创建从网页中提取恰到好处的数据、尽可能干净的程序是一项工艺技能，而且通常相当混乱。但回报是获得通常无法以任何其他方式获取的可可视化数据。以正确的方式进行，抓取甚至可以带来内在的满足感。

## 为什么我们需要抓取

在一个理想的虚拟世界中，在线数据将被组织在图书馆中，所有内容都通过一个复杂的杜威十进制系统为网页编目。不幸的是，对于热衷于数据的猎人来说，网络是有机增长的，通常不受为新兴数据可视化者提供易于数据访问的考虑所约束。因此，实际上，网络就像一个巨大的数据堆，其中一些是干净且可用的（值得庆幸的是，这个比例正在增加），但大部分是格式不良且为人类消费而设计的。而人类能够解析那种混乱、格式不良的数据，而我们相对笨拙的计算机则难以处理。^(5)

抓取是关于设计选择模式，以获取我们想要的数据并留下其余部分。如果我们幸运的话，包含数据的网页会有有用的指针，比如命名的表格、特定的标识符而不是通用的类等等。如果我们不走运，那么这些指针就会缺失，我们将不得不使用其他模式，或者在最坏的情况下，使用序数说明符，比如*主 div 中的第三个表格*。这些显然相当脆弱，如果有人在第三个表格上方添加一个表格，它们就会失效。

在本节中，我们将处理一个小的抓取任务，获取一些诺贝尔奖获得者的数据。我们将使用 Python 的顶级 BeautifulSoup 进行这次轻量级的抓取尝试，将 Scrapy 这个重型工具留到下一章。

> **注意**
>
> 数据和图像在网上的事实并不意味着它们一定可以免费使用。对于我们的抓取示例，我们将使用维基百科，它允许在[知识共享许可协议](https://en.wikipedia.org/wiki/Creative_Commons_license)下完全重用。确保你抓取的任何内容都是可用的是个好主意，如果有疑问，请联系网站维护者。你可能至少需要引用原始作者。

## BeautifulSoup 和 lxml

Python 的关键轻量级抓取工具是`BeautifulSoup`和`lxml`。它们的主要选择语法不同，但令人困惑的是，每个都可以使用另一个的解析器。共识似乎是 lxml 的解析器要快得多，但 BeautifulSoup 的解析器在处理格式不良的 HTML 时可能更健壮。就个人而言，我发现 lxml 足够健壮，其基于[xpaths](https://en.wikipedia.org/wiki/XPath)的语法更强大，通常更直观。我认为对于来自 Web 开发、熟悉 CSS 和 jQuery 的人来说，基于 CSS 选择器的选择要自然得多。根据你的系统，lxml 通常是 BeautifulSoup 的默认解析器。我们将在以下部分中使用它。

BeautifulSoup 是 Anaconda 包的一部分（参见第 1 章），并且可以使用`pip`轻松安装：

```bash
$ pip install beautifulsoup4
$ pip install lxml
```

## 第一次抓取尝试

有了 requests 和 BeautifulSoup，让我们给自己一个小任务，获取所有诺贝尔奖获得者的姓名、年份、类别和国籍。我们将从[维基百科诺贝尔奖主页](http://en.wikipedia.org/wiki/List_of_Nobel_laureates)开始。向下滚动会显示一个按年份和类别列出所有获奖者的表格，这是我们最低数据需求的一个良好开端。

某种 HTML 浏览器对于网络抓取几乎是必须的，而我所知道的最好的是 Chrome 的 Web 开发者 Elements 标签页（参见"Elements 标签页"）。图 5-1 显示了查询网页结构所涉及的关键元素。我们需要知道如何选择感兴趣的数据，在本例中是维基百科表格，同时避免页面上的其他元素。制作良好的选择器模式是有效抓取的关键，使用元素检查器高亮显示 DOM 元素为我们提供了 CSS 模式，通过右键单击，还提供了 xpath。后者是 DOM 元素选择的一种特别强大的语法，也是我们工业级抓取解决方案`Scrapy`的基础。

![dpj2 0501](img/dpj2_0501.png)

> **图 5-1。** 维基百科诺贝尔奖主页：A 和 B 显示了 wikitable 的 CSS 选择器。右键单击并选择 C（复制 XPath）给出了表格的 xpath（`//*[@id="mw-content-text"]/table[1]`）。D 显示了由 jQuery 生成的`thead`标签。

# 获取汤

在抓取感兴趣的网页之前，你需要做的第一件事是用 BeautifulSoup 解析它，将 HTML 转换为标签树层次结构或汤：

```python
from bs4 import BeautifulSoup
import requests

BASE_URL = 'http://en.wikipedia.org'
# Wikipedia will reject our request unless we add
# a 'User-Agent' attribute to our http header.
HEADERS = {'User-Agent': 'Mozilla/5.0'}

def get_Nobel_soup():
    """ Return a parsed tag tree of our Nobel prize page """
    # Make a request to the Nobel page, setting valid headers
    response = requests.get(
        BASE_URL + '/wiki/List_of_Nobel_laureates',
        headers=HEADERS)
    # Return the content of the response parsed by BeautifulSoup
    return BeautifulSoup(response.content, "lxml") 
```

![1](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO6-1)

第二个参数指定了我们要使用的解析器，即 lxml 的。

有了我们的汤，让我们看看如何找到目标标签。

# 选择标签

BeautifulSoup 提供了几种从解析后的汤中选择标签的方法，其细微差别可能会令人困惑。在演示选择方法之前，让我们获取诺贝尔奖页面的汤：

```python
soup = get_Nobel_soup()
```



我们的目标表格（参见图 5-1）有两个定义类：`wikitable` 和 `sortable`（页面上也有一些不可排序的表格）。我们可以使用 BeautifulSoup 的 `find` 方法来查找具有这些类的第一个表格标签。`find` 的第一个参数是标签名称，第二个参数是一个包含 class、id 和其他标识符的字典：

```
In[3]: soup.find('table', {'class':'wikitable sortable'})
Out[3]:
<table class="wikitable sortable">
<tr>
<th>Year</th>
...
```

虽然我们已经通过类成功找到了表格，但这种方法并不十分健壮。让我们看看当改变 CSS 类的顺序时会发生什么：

```
In[4]: soup.find('table', {'class':'sortable wikitable'})
# 无返回结果
```

因此，`find` 关注类的顺序，它使用类字符串来查找标签。如果类的指定顺序不同——这在 HTML 编辑过程中很可能发生，那么 `find` 就会失败。这种脆弱性使得很难推荐 BeautifulSoup 的选择器，如 `find` 和 `find_all`。在进行快速开发时，我发现 lxml 的 [CSS 选择器](http://lxml.de/cssselect.xhtml) 更容易且更直观。

使用 soup 的 `select` 方法（如果在创建时指定了 lxml 解析器，则此方法可用），你可以使用 CSS 类、id 等来指定 HTML 元素。这个 CSS 选择器会被转换成 lxml 内部使用的 xpath 语法。^(6)

要获取我们的 wikitable，我们只需在 soup 中选择一个表格，使用点表示法来指定其类：

```
In[5]: soup.select('table.sortable.wikitable')
Out[5]:
[<table class="wikitable sortable">
 <tr>
 <th>Year</th>
 ...
]
```

请注意，`select` 返回一个结果数组，找到 soup 中所有匹配的标签。如果你只选择一个 HTML 元素，lxml 提供了便捷方法 `select_one`。让我们获取诺贝尔奖表格并查看它有哪些表头：

```
In[8]: table = soup.select_one('table.sortable.wikitable')

In[9]: table.select('th')
Out[9]:
[<th>Year</th>,
 <th width="18%"><a href="/wiki/..._in_Physics..</a></th>,
 <th width="16%"><a href="/wiki/..._in_Chemis..</a></th>,
 ...
]
```

作为 `select` 的简写，你可以直接在 soup 上调用标签；因此以下两种方式是等效的：

```
table.select('th')
table('th')
```

使用 lxml 的解析器，BeautifulSoup 提供了多种不同的过滤器来查找标签，包括我们刚刚使用的简单字符串名称、通过[正则表达式](https://en.wikipedia.org/wiki/Regular_expression)搜索、使用标签名称列表等等。更多详情请参阅此[综合列表](http://www.crummy.com/software/BeautifulSoup/bs4/doc/#kinds-of-filters)。

除了 lxml 的 `select` 和 `select_one` 之外，BeautifulSoup 还提供了 10 个便捷方法用于搜索解析树。这些本质上是 `find` 和 `find_all` 的变体，指定了它们搜索树的哪个部分。例如，`find_parent` 和 `find_parents` 不是向下查找后代，而是查找被搜索标签的父标签。所有 10 个方法都可在 BeautifulSoup [官方文档](http://www.crummy.com/software/BeautifulSoup/bs4/doc/#find-parents-and-find-parent)中找到。

现在我们知道了如何选择 Wikipedia 表格，并且掌握了 lxml 的选择方法，让我们看看如何构建一些选择模式来获取我们想要的数据。

## 构建选择模式

成功选择数据表格后，我们现在想要构建一些选择模式来抓取所需的数据。使用 HTML 资源管理器，你可以看到单个获奖者包含在 `<td>` 单元格中，其中有一个指向 Wikipedia 个人简介页面的 href `<a>` 链接（对于个人而言）。这是一个典型的目标行，包含我们可以用作目标来获取 `<td>` 单元格中数据的 CSS 类。

```
 <tr>
  <td align="center">
   1901
  </td>
  <td>
   <span class="sortkey">
    Röntgen, Wilhelm
   </span>
   <span class="vcard">
    <span class="fn">
     <a href="/wiki/Wilhelm_R%C3%B6ntgen" \
        title="Wilhelm Röntgen">
      Wilhelm Röntgen
     </a>
    </span>
   </span>
  </td>
  <td>
  ...
</tr>
```

如果我们遍历这些数据单元格，跟踪它们的行（年份）和列（类别），那么我们应该能够创建一个包含我们指定的所有数据（国籍除外）的获奖者列表。

以下 `get_column_titles` 函数从表格中抓取诺贝尔奖类别列标题，忽略第一列“年份”。通常，Wikipedia 表格中的标题单元格包含一个网络链接的 `'a'` 标签；所有诺贝尔奖类别都符合这个模式，指向各自的 Wikipedia 页面。如果标题不可点击，我们存储其文本和一个空的 href：

```
def get_column_titles(table):
    """ Get the Nobel categories from the table header """
    cols = []
    for th in table.select_one('tr').select('th')[1:]: 
        link = th.select_one('a')
        # Store the category name and any Wikipedia link it has
        if link:
            cols.append({'name':link.text,\
                         'href':link.attrs['href']})
        else:
            cols.append({'name':th.text, 'href':None})
    return cols
```

![1](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO7-1)

我们遍历表头，忽略第一列“年份”（[1:]）。这选择了图 5-2 中显示的列标题。

让我们确保 `get_column_titles` 给出了我们想要的结果：

```
get_column_titles(table)
Out:
[{'name': 'Physics', \
  'href': '/wiki/List_of_Nobel_laureates_in_Physics'},
 {'name': 'Chemistry',\
  'href': '/wiki/List_of_Nobel_laureates_in_Chemistry'},...
]
```

![dpj2 0502](img/dpj2_0502.png)

###### 图 5-2\. Wikipedia 的诺贝尔奖获奖者表格

```
def get_Nobel_winners(table):
    cols = get_column_titles(table)
    winners = []
    for row in table.select('tr')[1:-1]: 
        year = int(row.select_one('td').text) # Gets 1st <td>
        for i, td in enumerate(row.select('td')[1:]): 
            for winner in td.select('a'):
                href = winner.attrs['href']
                if not href.startswith('#endnote'):
                    winners.append({
                        'year':year,
                        'category':cols[i]['name'],
                        'name':winner.text,
                        'link':winner.attrs['href']
                    })
    return winners
```

![1](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO8-1)

获取所有年份行，从第二行开始，对应于图 5-2 中的行。

![2](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO8-2)

找到图 5-2 中显示的 `<td>` 数据单元格。

遍历年份行，我们取第一列“年份”，然后遍历剩余的列，使用 `enumerate` 来跟踪索引，该索引将映射到类别列名。我们知道所有获奖者姓名都包含在 `<a>` 标签中，但偶尔会有以 `#endnote` 开头的额外 `<a>` 标签，我们对此进行过滤。最后，我们将一个包含年份、类别、姓名和链接的字典添加到我们的数据数组中。请注意，获奖者选择器有一个 `attrs` 字典，其中包含 `<a>` 标签的 href 等信息。

让我们确认 `get_Nobel_winners` 返回一个诺贝尔奖获奖者字典列表：

```
get_Nobel_winners(table)
```



```
[{'year': 1901,
  'category': 'Physics',
  'name': 'Wilhelm Röntgen',
  'link': '/wiki/Wilhelm_R%C3%B6ntgen'},
 {'year': 1901,
  'category': 'Chemistry',
  'name': "Jacobus Henricus van 't Hoff",
  'link': '/wiki/Jacobus_Henricus_van_%27t_Hoff'},
 {'year': 1901,
  'category': 'Physiologyor Medicine',
  'name': 'Emil Adolf von Behring',
  'link': '/wiki/Emil_Adolf_von_Behring'},
 {'year': 1901,
 ...}]
```

既然我们已经获得了完整的诺贝尔奖得主列表及其维基百科页面链接，我们就可以利用这些链接来抓取个人传记中的数据。这将涉及大量的请求，而且我们确实不想重复执行多次。明智且负责任^(7)的做法是缓存我们抓取的数据，这样我们就可以尝试各种抓取实验，而无需反复访问维基百科。

## 缓存网页

在 Python 中快速编写一个缓存器相当容易，但通常情况下，找到别人编写并慷慨贡献给开源社区的更好解决方案会更容易。`requests`有一个很好的插件叫做`requests-cache`，只需几行配置，它就能满足你所有的基本缓存需求。

首先，我们使用`pip`安装这个插件：

```
$ pip install --upgrade requests-cache
```

`requests-cache`使用[猴子补丁](http://stackoverflow.com/questions/5626193/what-is-a-monkey-patch)在运行时动态替换`requests` API 的部分内容。这意味着它可以透明地工作。你只需安装它的缓存，然后像往常一样使用`requests`，所有的缓存工作都会被自动处理。以下是使用`requests-cache`最简单的方式：

```
import requests
import requests_cache

requests_cache.install_cache()
# 像往常一样使用 requests...
```

`install_cache`方法有许多有用的选项，包括允许你指定缓存`backend`（`sqlite`、`memory`、`mongdb`或`redis`）或设置缓存的过期时间（`expiry_after`，以秒为单位）。因此，以下代码创建了一个名为`nobel_pages`的缓存，使用`sqlite`后端，页面在两小时（7,200 秒）后过期。

```
requests_cache.install_cache('nobel_pages',\
                         backend='sqlite', expire_after=7200)
```

`requests-cache`将满足你的大部分缓存需求，并且使用起来再简单不过了。更多详情，请参阅[官方文档](https://requests-cache.readthedocs.org/en/latest/user_guide.xhtml)，你还可以在那里找到一个关于请求节流的小例子，这在进行批量抓取时是一项有用的技术。

## 抓取获奖者的国籍

有了缓存机制，让我们尝试获取获奖者的国籍，使用前 50 位获奖者进行实验。一个小小的`get_winner_nationality()`函数将使用我们之前存储的获奖者链接来抓取他们的页面，然后使用图 5-3 中所示的信息框来获取`Nationality`属性。

![dpj2 0503](img/dpj2_0503.png)

###### 图 5-3\. 抓取获奖者的国籍

#### 注意

在抓取时，你是在寻找可靠的模式和包含有用数据的重复元素。正如我们将看到的，维基百科上个人的信息框并不是一个可靠的来源，但点击几个随机链接确实会给人这种印象。根据数据集的大小，进行一些实验性的合理性检查是好的。你可以手动完成，但正如本章开头所提到的，这无法扩展或提升你的技能。

示例 5-3 接受我们之前抓取的获奖者字典之一，并返回一个带有`Nationality`键（如果找到）的带名称标签的字典。让我们在前 50 位获奖者上运行它，看看`Nationality`属性缺失的频率如何：

##### 示例 5-3\. 从获奖者的传记页面抓取其国籍

```
HEADERS = {'User-Agent': 'Mozilla/5.0'}

def get_winner_nationality(w):
    """ scrape biographic data from the winner's wikipedia page """
    response = requests.get('http://en.wikipedia.org' \
                                + w['link'], headers=HEADERS)
    content = response.content.decode('utf-8')
    soup = BeautifulSoup(content)
    person_data = {'name': w['name']}
    attr_rows = soup.select('table.infobox tr') 
    for tr in attr_rows:                        
        try:
            attribute = tr.select_one('th').text
            if attribute == 'Nationality':
                person_data[attribute] = tr.select_one('td').text
        except AttributeError:
            pass

    return person_data
```

![1](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO9-1)

我们使用 CSS 选择器来查找类为`infobox`的表格中的所有`<tr>`行。

![2](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO9-2)

遍历这些行，寻找 Nationality 字段。

示例 5-4 显示，在前 50 位获奖者中，有 14 位未能成功抓取到他们的国籍。对于国际法研究所来说，国籍归属可能确实无关紧要，但西奥多·罗斯福可以说是典型的美国人。点击几个名字就能看出问题所在（见图 5-4）。传记格式缺乏标准化意味着*Nationality*的同义词经常被使用，例如玛丽·居里的*Citizenship*；有时则完全没有提及，如尼尔斯·芬森；而兰德尔·克雷默的信息框里除了照片什么都没有。我们可以放弃将信息框作为获奖者国籍的可靠来源，但由于它们似乎是唯一的结构化数据来源，这让我们又回到了起点。在下一章中，我们将看到使用 Scrapy 和不同起始页面的成功方法。

##### 示例 5-4\. 测试抓取到的国籍

```
wdata = []
# 测试前 50 位获奖者
for w in winners[:50]:
    wdata.append(get_winner_nationality(w))
missing_nationality = []
for w in wdata:
    # 如果缺少 'Nationality' 则添加到列表
    if not w.get('Nationality'):
        missing_nationality.append(w)
# 输出列表
missing_nationality

[{'name': 'Theodor Mommsen'},
 {'name': 'Élie Ducommun'},
 {'name': 'Charles Albert Gobat'},
 {'name': 'Pierre Curie'},
 {'name': 'Marie Curie'},
 {'name': 'Niels Ryberg Finsen'},
 ...
 {'name': 'Theodore Roosevelt'}, ... ]
```

![dpj2 0504](img/dpj2_0504.png)

###### 图 5-4\. 没有记录*国籍*的获奖者

尽管维基百科在生产环境中是一个相对自由开放的地方，其数据是为人类阅读而设计的，但你可以预料到其严谨性的缺乏。许多网站都有类似的陷阱，随着数据集变大，可能需要更多的测试来发现收集模式中的缺陷。

尽管我们的第一次抓取练习为了介绍工具而有点人为设计，但我希望它捕捉到了网络抓取那种略显混乱的精神。最终未能为我们的诺贝尔数据集找到可靠的 Nationality 字段，本可以通过一些网页浏览和手动 HTML 源码搜索来避免。然而，如果数据集显著更大而失败率稍小，那么随着你熟悉抓取模块，编程检测变得越来越容易，其价值就真正开始显现。

这个小抓取测试旨在介绍 BeautifulSoup，并表明收集我们设定的数据需要多一点思考，这在抓取中很常见。在下一章中，我们将请出大杀器*Scrapy*，并利用我们在本节学到的知识，为我们的诺贝尔奖可视化项目收集所需的数据。

# 总结



在本章中，我们已经看到了将数据从网络提取到 Python 容器、数据库或 Pandas 数据集中的最常见方式的示例。Python 的`requests`库是 HTTP 协商的真正主力，也是我们数据可视化工具链中的基础工具。对于更简单的 RESTful API，使用`requests`消费数据只需几行 Python 代码。对于更复杂的 API，例如那些可能具有复杂授权机制的 API，像 Tweepy（用于 Twitter）这样的封装库可以省去很多麻烦。优秀的封装库还能跟踪访问速率，并在必要时对你的请求进行限流。这是一个关键考虑因素，尤其是在存在将不友好消费者列入黑名单的可能性时。

我们也开始了数据抓取的初步探索，这通常是在没有 API 且数据仅供人类消费时的必要后备方案。在下一章中，我们将使用 Python 的 Scrapy——一个工业级的抓取库——来获取本书可视化所需的所有诺贝尔奖数据。

^(1) 这实际上是开发者的[刻意策略](http://docs.python-requests.org/en/latest/dev/philosophy/#standard-library)。

^(2) 仍然存在一些平台依赖性，可能会产生错误。如果你仍然遇到问题，这个[Stack Overflow 讨论帖](http://stackoverflow.com/questions/29099404/ssl-insecureplatform-error-when-using-requests-package)是一个很好的起点。

^(3) OAuth1 访问最近已被弃用。

^(4) 免费 API 目前限制为每小时约[350 次请求](https://dev.twitter.com/rest/public/rate-limiting)。

^(5) 现代机器学习和人工智能（AI）研究的很大一部分致力于创建能够处理混乱、嘈杂、模糊、非正式数据的计算机软件，但截至本书出版时，据我所知还没有现成的解决方案。

^(6) 这种 CSS 选择语法对于任何使用过 JavaScript 的[jQuery](https://jquery.com/)库的人来说应该很熟悉，也与[D3](https://d3js.org/)使用的语法相似。

^(7) 抓取时，你使用的是别人的网络带宽，这最终会花费他们的金钱。尽量限制你的请求次数只是基本的礼貌。

# 第 6 章 使用 Scrapy 进行大规模抓取

随着你的抓取目标变得更加宏大，使用 BeautifulSoup 和 requests 拼凑的解决方案会很快变得非常混乱。管理随着请求不断衍生新请求的抓取数据会变得棘手，如果你的请求是同步发出的，事情会迅速开始变慢。许多你可能未曾预料到的问题开始显现。正是在这一点上，你希望转向一个强大、健壮的库来解决所有这些问题以及更多问题。这就是 Scrapy 的用武之地。

如果说 BeautifulSoup 是一把用于快速粗糙抓取的便捷小瑞士军刀，那么 Scrapy 就是一个可以轻松进行大规模数据抓取的 Python 库。它具备你期望的所有功能，比如内置缓存（带过期时间）、通过 Python 的 Twisted 网络框架实现的异步请求、User-Agent 随机化等等。所有这些强大功能的代价是相当陡峭的学习曲线，本章旨在通过一个简单的例子来平滑它。我认为 Scrapy 是任何数据可视化工具包的强大补充，真正开启了网络数据收集的可能性。

在“抓取数据”中，我们成功抓取了一个包含所有诺贝尔奖得主姓名、年份和类别的数据集。我们对获奖者的传记链接页面进行了试探性抓取，结果表明提取国籍将会很困难。在本章中，我们将对诺贝尔奖数据设定更高的目标，旨在抓取示例 6-1 所示形式的对象。

## 示例 6-1. 我们的目标诺贝尔奖 JSON 对象

```json
{
  "category": "Physiology or Medicine",
  "country": "Argentina",
  "date_of_birth': "8 October 1927",
  "date_of_death': "24 March 2002",
  "gender": "male",
  "link": "http:\/\/en.wikipedia.org\/wiki\/C%C3%A9sar_Milstein",
  "name": "C\u00e9sar Milstein",
  "place_of_birth": "Bah\u00eda Blanca ,  Argentina",
  "place_of_death": "Cambridge , England",
  "text": "C\u00e9sar Milstein , Physiology or Medicine, 1984",
  "year": 1984
}
```

除了这些数据，我们还将旨在抓取获奖者的照片（如适用）和一些简要的传记数据（参见图 6-1）。我们将使用照片和正文为我们的诺贝尔奖可视化增添一点特色。

![dpj2 0601](img/dpj2_0601.png)

###### 图 6-1. 获奖者页面的抓取目标

# 设置 Scrapy

Scrapy 应该是 Anaconda 包之一（参见第 1 章），所以你应该已经拥有它了。如果情况并非如此，你可以使用以下`conda`命令行进行安装：

```bash
$ conda install -c https://conda.anaconda.org/anaconda scrapy
```

如果你不使用 Anaconda，快速的`pip`安装就能完成任务：^(1)

```bash
$ pip install scrapy
```

安装 Scrapy 后，你应该可以访问`scrapy`命令。与绝大多数 Python 库不同，Scrapy 被设计为在抓取项目的上下文中通过命令行驱动，该项目由配置文件、抓取爬虫、管道等定义。让我们使用`startproject`选项为我们的诺贝尔奖抓取生成一个新项目。这将生成一个项目文件夹，因此请确保从合适的工作目录运行它：

```bash
$ scrapy startproject nobel_winners
New Scrapy project 'nobel_winners' created in:
    /home/kyran/workspace/.../scrapy/nobel_winners

You can start your first spider with:
    cd nobel_winners
    scrapy genspider example example.com
```

正如`startproject`的输出所示，你需要切换到*nobel_winners*目录以开始驱动 Scrapy。

让我们看看项目的目录树：

```
nobel_winners
├── nobel_winners
│   ├── __init__.py
│   ├── items.py
│   ├── middlewares.py
│   ├── pipelines.py
│   ├── settings.py
│   └── spiders
│       └── __init__.py
└── scrapy.cfg
```

如图所示，项目目录有一个同名的子目录和一个配置文件*scrapy.cfg*。*nobel_winners*子目录是一个 Python 模块（包含一个*__init__.py*文件），其中包含一些骨架文件和一个*spiders*目录，该目录将包含你的抓取器。

# 确定目标

在“抓取数据”中，我们尝试从诺贝尔奖得主的传记页面抓取他们的国籍，但发现许多情况下数据缺失或标签不一致（参见第 5 章）。与其间接获取国家数据，一些维基百科搜索显示了一条途径。有一个[页面](http://en.wikipedia.org/wiki/List_of_Nobel_laureates_by_country)按国家列出了获奖者。获奖者以带标题的有序列表形式呈现（参见图 6-2），而不是表格形式，这使得恢复我们基本的姓名、类别和年份数据变得有点困难。此外，数据组织也不理想（例如，国家标题和获奖者列表不在有用的、独立的块中）。正如我们将看到的，几个结构良好的 Scrapy 查询将轻松获取我们需要的数据。

图 6-2 显示了我们第一个爬虫的起始页面及其将要定位的关键元素。一个国家名称标题列表（A）后面跟着他们的诺贝尔奖获奖公民的有序列表（B）。



为了抓取列表数据，我们需要启动 Chrome 浏览器的开发工具（参见 "元素标签页"），并使用元素标签页及其检查器（放大镜）来检查目标元素。图 6-3 展示了我们第一个爬虫的关键 HTML 目标：包含国家名称的标题（`h2`），其后是获奖者（`li`）的有序列表（`ol`）。

![dpj2 0602](img/dpj2_0602.png)

###### 图 6-2. 按国籍抓取维基百科诺贝尔奖数据

![dpj2 0603](img/dpj2_0603.png)

###### 图 6-3. 查找 wikilist 的 HTML 目标

# 使用 Xpath 定位 HTML

Scrapy 使用 [xpaths](https://en.wikipedia.org/wiki/XPath) 来定义其 HTML 目标。Xpath 是一种用于描述 X(HT)ML 文档部分内容的语法，虽然它可能变得相当复杂，但基础知识是直接明了的，并且通常足以解决手头的任务。

你可以通过使用 Chrome 的元素标签页将鼠标悬停在源代码上，然后右键单击并选择复制 Xpath 来获取 HTML 元素的 xpath。例如，对于我们诺贝尔奖 wikilist 的国家名称（图 6-3 中的 `h2`），选择阿根廷（第一个国家）的 xpath 会得到以下结果：

```
//*[@id="mw-content-text"]/div[1]/h3[1]
```

我们可以使用以下 xpath 规则来解码它：

`//E`

文档中任意位置的元素 `<E>`（例如，`//img` 获取页面上的所有图像）

`//E[@id="foo"]`

选择 id 为 `foo` 的元素 `<E>`

`//*[@id="foo"]`

选择任何 id 为 `foo` 的元素

`//E/F[1]`

元素 `<E>` 的第一个子元素 `<F>`

`//E/*[1]`

元素 `<E>` 的第一个子元素

遵循这些规则可以看出，我们的阿根廷标题 `//*[@id="mw-content-text"]/div[1]/h3[1]` 是 id 为 `mw-content-text` 的 DOM 元素的第一个 `div` 的第一个标题（`h2`）子元素。这等同于以下 HTML：

```
<div id="mw-content-text">
  <div>
    <h2>
        ...
    </h2>
  </div>
    ...
</div>
```

请注意，与 Python 不同，xpath 不使用从零开始的索引，而是将第一个成员视为 *1*。

## 使用 Scrapy Shell 测试 Xpath

正确设置你的 xpath 目标对于良好的抓取至关重要，并且可能需要一定程度的迭代。Scrapy 通过提供一个命令行 shell 使这个过程变得容易得多，该 shell 接受一个 URL 并创建一个响应上下文，你可以在其中尝试你的 xpath，如下所示：

```
$ scrapy shell
  https://en.wikipedia.org/wiki/List_of_Nobel_laureates_by_country

2021-12-09 14:31:06 [scrapy.utils.log] INFO: Scrapy 2.5.1 started
(bot: nobel_winners)
...

2021-12-09 14:31:07 [scrapy.core.engine] INFO: Spider opened
2021-12-09 14:31:07 [scrapy.core.engine] DEBUG: Crawled (200)
<GET https://en.wikip...List_of_Nobel_laureates_by_country>
(referer: None)
[s] Available Scrapy objects:

[s]   crawler  <scrapy.crawler.Crawler object at 0x3a8f510>
[s]   item {}
[s]   request    <GET https://...Nobel_laureates_by_country>
[s]   response   <200 https://...Nobel_laureates_by_country>
[s]   settings   <scrapy.settings.Settings object at 0x34a98d0>
[s]   spider     <DefaultSpider 'default' at 0x3f59190>

[s] Useful shortcuts:
[s]   shelp()   Shell help (print this help)
[s]   fetch(url[, redirect=True]) Fetch URL and update local objects
(by default, redirects are followed)
[s]   fetch(req)                  Fetch a scrapy.Request and update
[s]   view(response)    View response in a browser

In [1]:
```

现在我们有了一个基于 IPython 的 shell，具有代码补全和语法高亮功能，可以在其中尝试我们的 xpath 目标。让我们抓取 wiki 页面上的所有 `<h3>` 标题：

```
In [1]: h3s = response.xpath('//h3')
```

生成的 `h3s` 是一个 [`SelectorList`](http://doc.scrapy.org/en/latest/topics/selectors.xhtml#scrapy.selector.SelectorList)，一个专门的 Python `list` 对象。让我们看看我们有多少个标题：

```
In [2]: len(h3s)
Out[2]: 91
```

我们可以通过在 Scrapy shell 中附加一个点后按 Tab 键来获取第一个 [`Selector`](http://doc.scrapy.org/en/latest/topics/selectors.xhtml#topics-selectors-ref) 对象并查询其方法和属性：

```
In [3] h3 = h3s[0]
In [4] h3.
attrib             get                re                 remove             ...
css                getall             re_first           remove_namespaces  ...
extract            namespaces         register_namespace response           ...
```

你经常会使用 `extract` 方法来获取 xpath 选择器的原始结果：

```
In [5]: h3.extract()
Out[6]:
u'<h3>
  <span class="mw-headline" id="Argentina">Argentina</span>
  <span class="mw-editsection">
  <span class="mw-editsection-bracket">
  ...
  </h3>'
```

这表明我们的国家标题从第一个 `<h3>` 开始，并包含一个类为 `mw-headline` 的 `span`。我们可以使用 `mw-headline` 类的存在作为国家标题的过滤器，并将内容作为我们的国家标签。让我们尝试一个 xpath，使用选择器的 `text` 方法从 `mw-headline` span 中提取文本。请注意，我们使用的是 `<h3>` 选择器的 `xpath` 方法，这使得 xpath 查询相对于该元素。

```
In [7]: h3_arg = h3
In [8]: country = h3_arg.xpath(\
                         'span[@class="mw-headline"]/text()')\
.extract()
In [9]: country
Out[9]: ['Argentina']
```

`extract` 方法返回一个可能匹配项的列表，在我们的例子中是单个 `'Argentina'` 字符串。通过遍历 `h3s` 列表，我们现在可以获取我们的国家名称。

假设我们有一个国家的 `<h3>` 标题，我们现在需要获取其后的诺贝尔奖获得者的 `<ol>` 有序列表（图 6-2 B）。方便的是，xpath `following-sibling` 选择器可以做到这一点。让我们抓取阿根廷标题后的第一个有序列表：

```
In [10]: ol_arg = h3_arg.xpath('following-sibling::ol[1]')
Out[10]: ol_arg
[<Selector xpath='following-sibling::ol[1]' data=u'<ol><li>
<a href="/wiki/C%C3%A9sar_Milst'>]
```

查看 `ol_arg` 的截断数据表明我们已经选择了一个有序列表。请注意，即使只有一个 `Selector`，`xpath` 仍然返回一个 `SelectorList`。为方便起见，你通常只需直接选择第一个成员：

```
In [11]: ol_arg = h2_arg.xpath('following-sibling::ol[1]')[0]
```

现在我们已经得到了有序列表，让我们获取其成员 `<li>` 元素的列表（截至 2022 年中）：

```
In [12]: lis_arg = ol_arg.xpath('li')
In [13]: len(lis_arg)
Out[13]: 5
```

让我们使用 `extract` 检查其中一个列表元素。作为第一个测试，我们希望抓取获奖者的姓名并捕获列表元素的文本。

```
In [14]: li = lis_arg[0] # select the first list element
In [15]: li.extract()
Out[15]:
'<li><a href="/wiki/C%C3%A9sar_Milstein"
         title="C\xe9sar Milstein">C\xe9sar Milstein</a>,
         Physiology or Medicine, 1984</li>'
```

提取列表元素显示了一个标准模式：一个指向获奖者维基百科页面的超链接名称，后跟一个以逗号分隔的获奖类别和年份。获取获奖者姓名的一种可靠方法是选择列表元素的第一个 `<a>` 标签的文本：

```
In [16]: name = li.xpath('a//text()')[0].extract()
In [17]: name
Out[17]: 'César Milstein'
```

获取例如列表元素中的所有文本，剥离各种 HTML `<a>`、`<span>` 和其他标签通常很有用。`descendant-or-self` 为我们提供了一种便捷的方法，生成后代文本的列表：

```
In [18]: list_text = li.xpath('descendant-or-self::text()')\
.extract()
In [19]: list_text
Out[19]: ['César Milstein', '*, Physiology or Medicine, 1984']
```

我们可以通过将列表元素连接在一起来获取完整文本：

```
In [20]: ' '.join(list_text)
Out[20]: 'César Milstein *, Physiology or Medicine, 1984'
```

请注意，`list_text` 的第一项是获奖者的姓名，这为我们提供了另一种访问方式，例如，如果它缺少超链接。



既然我们已经确定了爬取目标（诺贝尔奖获得者的姓名和链接文本）的 xpath，现在让我们将它们整合到我们的第一个 Scrapy 爬虫中。

## 使用相对 XPath 进行选择

如前所述，Scrapy 的`xpath`选择器返回的是选择器列表，这些列表本身又拥有自己的`xpath`方法。在使用`xpath`方法时，明确区分相对选择和绝对选择非常重要。让我们以诺贝尔奖页面的目录为例来阐明这一区别。

目录具有以下结构：

```
<div id='toc'... >
  ...
   <ul ... >
     <li ... >
       <a href='Argentina'> ... </a>
     </li>
     ...
   </ul>
  ...
</div>
```

我们可以通过在响应上使用标准的`xpath`查询来选择诺贝尔维基页面的目录，即获取 id 为`toc`的`div`。

```
In [21]: toc = response.xpath('//div[@id="toc"]')[0]
```

如果我们想获取所有国家的`<li>`列表标签，可以在选定的`toc` div 上使用相对`xpath`。查看图 6-3 中的 HTML，可以看到国家的无序列表`ul`是目录顶级列表中第二个列表项的第一个列表成员。可以通过以下等效的 xpath 来选择此列表，两者都相对选择当前`toc`选择的子元素：

```
In [22]: lis = toc.xpath('.//ul/li[2]/ul/li')
In [23]: lis = toc.xpath('ul/li[2]/ul/li')
In [24]: len(lis)
Out[24]: 81 # 目录中的国家数量（2022 年 7 月）
```

一个常见的错误是在当前选择上使用非相对的`xpath`选择器，这会从整个文档中进行选择，在这种情况下会获取所有无序（`<ul>`）的`<li>`标签：

```
In [25]: lis = toc.xpath('//ul/li')
In [26]: len(lis)
OUt[26]: 271
```

混淆相对和非相对查询导致的错误在论坛中经常出现，因此最好非常清楚地了解这一区别，并注意那些点号。

### 提示

为你的目标元素找到正确的 xpath 表达式可能有点棘手，那些困难的边缘情况可能需要复杂的嵌套子句。使用一份编写良好的速查表在这里会很有帮助，幸运的是有很多很好的 xpath 速查表。你可以在[这里](https://devhints.io/xpath)找到一个非常好的选择。

# 第一个 Scrapy 爬虫

掌握了一点 xpath 知识后，让我们来制作我们的第一个爬虫，目标是获取获奖者的国家和链接文本（图 6-2 A 和 B）。

Scrapy 称其爬虫为*爬虫*，每个爬虫都是一个 Python 模块，放置在项目的*spiders*目录中。我们将我们的第一个爬虫命名为*nwinner_list_spider.py*：

```
.
├── nobel_winners
│   ├── __init__.py
│   ├── items.py
│   ├── middlewares.py
│   ├── pipelines.py
│   ├── settings.py
│   └── spiders
│       |── __init__.py
│       └── nwinners_list_spider.py <---
└── scrapy.cfg
```

爬虫是`scrapy.Spider`类的子类，任何放置在*spiders*目录中的爬虫都会被 Scrapy 自动检测到，并可以通过名称被`scrapy`命令访问。

示例 6-2 中展示的基本 Scrapy 爬虫遵循了你将在大多数爬虫中使用的模式。首先，你创建一个 Scrapy `item`的子类，为你的爬取数据定义字段（示例 6-2 中的 A 部分）。然后，通过继承`scrapy.Spider`来创建一个命名的爬虫（示例 6-2 中的 B 部分）。你将在从命令行调用`scrapy`时使用爬虫的名称。每个爬虫都有一个`parse`方法，该方法处理对包含在`start_url`类属性中的起始 URL 列表的 HTTP 请求。在我们的例子中，起始 URL 是按国家划分的诺贝尔奖得主的维基百科页面。

##### 示例 6-2\. 第一个 Scrapy 爬虫

```
# nwinners_list_spider.py

import scrapy
import re
# A. 定义要爬取的数据
class NWinnerItem(scrapy.Item):
    country = scrapy.Field()
    name = scrapy.Field()
    link_text = scrapy.Field()

# B 创建一个命名的爬虫
class NWinnerSpider(scrapy.Spider):
    """ 爬取诺贝尔奖得主的国家和链接文本。 """

    name = 'nwinners_list'
    allowed_domains = ['en.wikipedia.org']
    start_urls = [
        "http://en.wikipedia.org ... of_Nobel_laureates_by_country"
    ]
    # C 一个处理 HTTP 响应的解析方法
    def parse(self, response):

         h3s = response.xpath('//h3') 

         for h3 in h3s:
            country = h3.xpath('span[@class="mw-headline"]'\
            'text()').extract() 
            if country:
                winners = h2.xpath('following-sibling::ol[1]') 
                for w in winners.xpath('li'):
                    text = w.xpath('descendant-or-self::text()')\
                    .extract()
                    yield NWinnerItem(
                        country=country[0], name=text[0],
                        link_text = ' '.join(text)
                        )
```

![1](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO1-1)

获取页面上所有的`<h3>`标题，其中大部分将是我们目标国家的标题。

![2](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO1-2)

在可能的情况下，获取`<h3>`元素的子元素`<span>`（类为`mw-headline`）的文本。

![3](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO1-3)

获取国家获奖者列表。

示例 6-2 中的`parse`方法接收来自对维基百科诺贝尔奖页面 HTTP 请求的响应，并生成 Scrapy 项目，这些项目随后被转换为 JSON 对象并追加到输出文件（一个 JSON 对象数组）中。

让我们运行我们的第一个爬虫，以确保我们正确地解析和爬取了诺贝尔奖数据。首先导航到爬取项目的*nobel_winners*根目录（包含*scrapy.cfg*文件）。让我们看看有哪些可用的爬虫：

```
$ scrapy list
nwinners_list
```

正如预期的那样，我们在*spiders*目录中有一个名为`nwinners_list`的爬虫。要开始爬取，我们使用`crawl`命令，并将输出定向到*nwinners.json*文件。默认情况下，爬取过程中会伴随大量的 Python 日志信息：

```
$ scrapy crawl nwinners_list -o nobel_winners.json
2021- ... [scrapy] INFO: Scrapy started (bot: nobel_winners)
...
2021- ... [nwinners_list] INFO: Closing spider (finished)
2021- ... [nwinners_list] INFO: Dumping Scrapy stats:
        {'downloader/request_bytes': 1147,
         'downloader/request_count': 4,
         'downloader/request_method_count/GET': 4,
         'downloader/response_bytes': 66459,
         ...
         'item_scraped_count': 1169, 
2021- ...  [scrapy.core.engine] INFO: Spider closed (finished)
```

![1](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO2-1)

我们从页面上爬取了 1,169 位诺贝尔奖得主。

scrapy `crawl`的输出显示成功爬取了 1,169 个项目。让我们查看一下 JSON 输出文件，确保一切按计划进行：

```
$ head nobel_winners.json
{"country": "Argentina",
  "link_text": "C\u00e9sar Milstein , Physiology or Medicine,"\
  " 1984",
  "name": "C\u00e9sar Milstein"},
 {"country": "Argentina",
  "link_text": "Adolfo P\u00e9rez Esquivel , Peace, 1980",
  "name": "Adolfo P\u00e9rez Esquivel"},
  ...
```

如你所见，我们得到了一个包含四个关键字段的 JSON 对象数组，这些字段都正确无误。

现在我们有了一个成功爬取页面上所有诺贝尔奖得主列表数据的爬虫，让我们开始对其进行优化，以抓取我们为诺贝尔奖可视化所瞄准的所有数据（参见[示例 6-1 和图 6-1）。

首先，让我们将计划爬取的所有数据作为字段添加到我们的`scrapy.Item`中：



```
...
class NWinnerItem(scrapy.Item):
    name = scrapy.Field()
    link = scrapy.Field()
    year = scrapy.Field()
    category = scrapy.Field()
    country = scrapy.Field()
    gender = scrapy.Field()
    born_in = scrapy.Field()
    date_of_birth = scrapy.Field()
    date_of_death = scrapy.Field()
    place_of_birth = scrapy.Field()
    place_of_death = scrapy.Field()
    text = scrapy.Field()
...
```

将代码稍作简化并使用一个专用函数 `process_winner_li` 来处理获奖者的链接文本也是合理的。我们将向它传递一个链接选择器和国家名称，并返回一个包含抓取数据的字典：

```
...

def parse(self, response):

    h3s = response.xpath('//h3')

    for h3 in h3s:
        country = h3.xpath('span[@class="mw-headline"]/text()')\
        .extract()
        if country:
            winners = h3.xpath('following-sibling::ol[1]')
            for w in winners.xpath('li'):
                wdata = process_winner_li(w, country[0])
                ...
```

`process_winner_li` 方法如 示例 6-3 所示。`wdata` 字典通过使用几个正则表达式来查找获奖年份和类别，填充了从获奖者的 `li` 标签中提取的信息。

##### 示例 6-3\. 处理获奖者的列表项

```
# ...
import re
BASE_URL = 'http://en.wikipedia.org'
# ...

def process_winner_li(w, country=None):
    """
    Process a winner's <li> tag, adding country of birth or
    nationality, as applicable.
    """
    wdata = {}
    # get the href link-adress from the <a> tag
    wdata['link'] = BASE_URL + w.xpath('a/@href').extract()[0] 

    text = ' '.join(w.xpath('descendant-or-self::text()')\
         .extract())
    # get comma-delineated name and strip trailing whitespace
    wdata['name'] = text.split(',')[0].strip()

    year = re.findall('\d{4}', text) 
    if year:
        wdata['year'] = int(year[0])
    else:
        wdata['year'] = 0
        print('Oops, no year in ', text)

    category = re.findall(
            'Physics|Chemistry|Physiology or Medicine|Literature|'\
            'Peace|Economics',
                text) 
    if category:
        wdata['category'] = category[0]
    else:
        wdata['category'] = ''
        print('Oops, no category in ', text)

    if country:
         if text.find('*') != -1: 
             wdata['country'] = ''
             wdata['born_in'] = country
         else:
             wdata['country'] = country
             wdata['born_in'] = ''

    # store a copy of the link's text-string for any manual corrections
    wdata['text'] = text
    return wdata
```

![1](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO3-1)

要从列表项的 `<a>` 标签（`<li><a href=`*`/wiki…`*`>[获奖者姓名]</a>…`）中获取 `href` 属性，我们使用 xpath 属性引用符 `@`。

![2](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO3-2)

这里，我们使用 `re`（Python 的内置正则表达式库）来查找列表项文本中的四位数年份字符串。

![3](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO3-3)

再次使用正则表达式库来查找文本中的诺贝尔奖类别。

![4](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO3-4)

获奖者姓名后的星号用于表示该国家是获奖者获奖时的出生国——而非国籍（例如，澳大利亚列表中的 `"William Lawrence Bragg*, Physics, 1915"`）。

示例 6-3 返回了维基百科诺贝尔奖按国家分类主页上所有可用的获奖者数据——即姓名、年份、类别、国家（出生国或获奖时的国籍国）以及指向获奖者个人页面的链接。我们将需要使用这最后一条信息来获取那些传记页面，并利用它们来抓取我们剩余的目标数据（参见 示例 6-1 和 图 6-1）。

# 抓取个人传记页面

维基百科诺贝尔奖按国家分类主页为我们提供了大量目标数据，但获奖者的出生日期、死亡日期（如适用）以及性别仍有待抓取。希望这些信息（无论是隐含的还是明确的）能在他们的传记页面（针对非组织获奖者）上找到。现在是启动 Chrome 的元素选项卡并查看这些页面的好时机，以确定我们将如何提取所需数据。

我们在上一章（第 5 章）中看到，个人页面上的可见信息框并非可靠的信息来源，并且常常完全缺失。直到最近，^(3) 一个隐藏的 `persondata` 表格（参见 图 6-4）可以相当可靠地访问诸如出生地、死亡日期之类的信息。不幸的是，这个方便的资源已被弃用。^(4) 好消息是，这是改进传记信息分类努力的一部分，通过在 [Wikidata](https://www.wikidata.org/wiki/Wikidata:Main_Page)（维基百科结构化数据的中央存储库）中为其提供专用空间来实现。

![dpj2 0604](img/dpj2_0604.png)

###### 图 6-4\. 诺贝尔奖获得者的隐藏 persondata 表格

使用 Chrome 的元素选项卡检查维基百科的传记页面，会显示一个指向相关 Wikidata 项目的链接（参见 图 6-5），该链接将您带到 [*https://www.wikidata.org*](https://www.wikidata.org) 上保存的传记数据。通过跟踪此链接，我们可以抓取在那里找到的任何内容，我们希望这将是我们的大部分目标数据——重要日期和地点（参见 示例 6-1）。

![dpj2 0605](img/dpj2_0605.png)

###### 图 6-5\. 指向获奖者 Wikidata 的超链接

跟踪到 Wikidata 的链接会显示一个包含我们正在寻找的数据字段的页面，例如我们获奖者的出生日期。如 图 6-6 所示，属性嵌入在计算机生成的 HTML 嵌套结构中，带有相关代码，我们可以将其用作抓取标识符（例如，出生日期的代码为 `P569`）。

![dpj2 0606](img/dpj2_0606.png)

###### 图 6-6\. Wikidata 上的传记属性

如 图 6-7 所示，我们实际想要的数据（在这种情况下是一个日期字符串）包含在其各自属性标签内的 HTML 的进一步嵌套分支中。通过选择 `div` 并右键单击，我们可以存储该元素的 xpath，并使用它来告诉 Scrapy 如何获取其包含的数据。

![dpj2 0607](img/dpj2_0607.png)

###### 图 6-7\. 获取 Wikidata 属性的 xpath

现在我们已经拥有了查找抓取目标所需的 xpath，让我们将所有内容整合起来，看看 Scrapy 如何链接请求，从而实现复杂的多页面抓取操作。

# 链接请求和生成数据

在本节中，我们将看到如何链接 Scrapy 请求，使我们能够跟踪超链接，并在过程中抓取数据。首先，让我们启用 Scrapy 的页面缓存。在试验 xpath 目标时，我们希望限制对维基百科的调用次数，并且存储我们获取的页面是良好的做法。与一些数据集不同，我们的诺贝尔奖获得者每年只变化一次。^(5)

## 缓存页面



正如你所料，Scrapy 拥有一个[复杂的缓存系统](http://bit.ly/1UAqGVp)，它能让你对页面缓存进行精细控制（例如，允许你在数据库或文件系统存储后端之间进行选择，设置页面过期时间等）。它作为[中间件](http://bit.ly/261CIhH)实现，并在我们项目的 `settings.py` 模块中启用。虽然有多种选项可供选择，但为了我们的诺贝尔奖数据抓取任务，只需将 `HTTPCACHE_ENABLED` 设置为 `True` 即可：

```
# -*- coding: utf-8 -*-

# Scrapy settings for nobel_winners project
#
# This file contains only the most important settings by
# default. All the other settings are documented here:
#
# http://doc.scrapy.org/en/latest/topics/settings.xhtml
#

BOT_NAME = 'nobel_winners'

SPIDER_MODULES = ['nobel_winners.spiders']
NEWSPIDER_MODULE = 'nobel_winners.spiders'

# Crawl responsibly by identifying yourself
# (and your website) on the user-agent
#USER_AGENT = 'nobel_winners (+http://www.yourdomain.com)'

HTTPCACHE_ENABLED = True
```

请在 [Scrapy 的文档](http://bit.ly/1PypUlU)中查看 Scrapy 中间件的完整功能范围。

勾选了缓存选项后，让我们看看如何链接 Scrapy 请求。

## 生成请求

我们现有爬虫的 `parse` 方法遍历诺贝尔奖获得者，使用 `process_winner_li` 方法抓取国家、姓名、年份、类别和传记超链接字段。我们现在希望利用这些传记超链接来生成一个 Scrapy 请求，该请求将获取传记页面并将其发送到一个自定义方法进行抓取。

Scrapy 实现了一种符合 Python 风格的链接请求模式，使用 Python 的 `yield` 语句创建一个生成器，^(6) 使 Scrapy 能够轻松处理我们发出的任何额外页面请求。示例 6-4 展示了该模式的实际应用。

### 示例 6-4. 使用 Scrapy 生成请求

```
class NWinnerSpider(scrapy.Spider):
    name = 'nwinners_full'
    allowed_domains = ['en.wikipedia.org']
    start_urls = [
        "https://en.wikipedia.org/wiki/List_of_Nobel_laureates" \
        "_by_country"
    ]

    def parse(self, response):

        h3s = response.xpath('//h3')
        for h3 in h3s:
            country = h3.xpath('span[@class="mw-headline"]/text()')
                      .extract()
            if country:
                winners = h2.xpath('following-sibling::ol[1]')
                for w in winners.xpath('li'):
                    wdata = process_winner_li(w, country[0])
                    request = scrapy.Request( 
                        wdata['link'],
                        callback=self.parse_bio, 
                        dont_filter=True)
                    request.meta['item'] = NWinnerItem(**wdata) 
                    yield request 

    def parse_bio(self, response):
        item = response.meta['item'] 
        ...
```

![1](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO4-1)

向获奖者的传记页面发起请求，使用从 `process_winner_li` 抓取的链接（`wdata['link']`）。

![2](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO4-2)

设置回调函数来处理响应。

![3](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO4-3)

创建一个 Scrapy `Item` 来保存我们的诺贝尔奖数据，并使用刚刚从 `process_winner_li` 抓取的数据初始化它。这个 `Item` 数据被附加到请求的元数据中，以便任何响应都能访问它。

![4](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO4-4)

通过生成请求，我们使 `parse` 方法成为一个可消费请求的生成器。

![5](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO4-5)

此方法处理我们传记链接请求的回调。为了将抓取的数据添加到我们的 Scrapy `Item` 中，我们首先从 `response` 元数据中检索它。

我们在“抓取个人传记页面”中对维基百科页面的调查表明，我们需要从获奖者的传记页面中定位其 Wikidata 链接，并使用它来生成一个请求。然后，我们将从响应中抓取日期、地点和性别数据。

示例 6-5 展示了 `parse_bio` 和 `parse_wikidata`，这两个用于抓取获奖者传记数据的方法。`parse_bio` 使用抓取到的 Wikidata 链接来请求 Wikidata 页面，并像 `parse` 方法中那样生成 `request`。在请求链的末端，`parse_wikidata` 检索 item 并填充从 Wikidata 获取的所有可用字段，最终将 item 生成给 Scrapy。

### 示例 6-5. 解析获奖者的传记数据

```
# ...

    def parse_bio(self, response):

        item = response.meta['item']
        href = response.xpath("//li[@id='t-wikibase']/a/@href") 
               .extract()
        if href:
            url = href[0] 
            wiki_code = url.split('/')[-1]
            request = scrapy.Request(href[0],\
                          callback=self.parse_wikidata,\ 
                          dont_filter=True)
            request.meta['item'] = item
            yield request

    def parse_wikidata(self, response):

        item = response.meta['item']
        property_codes = [ 
            {'name':'date_of_birth', 'code':'P569'},
            {'name':'date_of_death', 'code':'P570'},
            {'name':'place_of_birth', 'code':'P19', 'link':True},
            {'name':'place_of_death', 'code':'P20', 'link':True},
            {'name':'gender', 'code':'P21', 'link':True}
          ]

        for prop in property_codes:

            link_html = ''
            if prop.get('link'):
                link_html = '/a'
            # select the div with a property-code id
            code_block = response.xpath('//*[@id="%s"]'%(prop['code']))
            # continue if the code_block exists
            if code_block:
            # We can use the css selector, which has superior class
            # selection
                values = code_block.css('.wikibase-snakview-value')
            # the first value corresponds to the code property\
            # (e.g. '10 August 1879')
                value = values[0]
                prop_sel = value.xpath('.%s/text()'%link_html)
                if prop_sel:
                    item[prop['name']] = prop_sel[0].extract()

        yield item 
```

![1](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO5-1)

提取在图 6-5 中识别的 Wikidata 链接。

![2](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO5-2)

从 URL 中提取 `wiki_code`，例如 `http://wikidata.org/wiki/Q155525` → `Q155525`。

![3](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO5-3)

使用 Wikidata 链接生成一个请求，以我们爬虫的 `parse_wikidata` 作为回调来处理响应。

![4](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO5-4)

这些是我们之前找到的属性代码（参见图 6-6），其名称对应于我们 Scrapy item `NWinnerItem` 中的字段。那些 `link` 属性为 `True` 的字段包含在 `<a>` 标签中。

![5](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO5-5)

最后我们生成 item，此时它应该已经包含了从维基百科获取的所有目标数据。

我们的请求链已就位，现在让我们检查爬虫是否正在抓取我们所需的数据：



```
$ scrapy crawl nwinners_full
2021-... [scrapy] ... started (bot: nobel_winners)
...
2021-... [nwinners_full] DEBUG: Scraped from
         <200 https://www.wikidata.org/wiki/Q155525>
  {'born_in': '',
   'category': u'Physiology or Medicine',
   'date_of_birth': u'8 October 1927',
   'date_of_death': u'24 March 2002',
   'gender': u'male',
   'link': u'http://en.wikipedia.org/wiki/C%C3%A9sar_Milstein',
   'name': u'C\xe9sar Milstein',
   'country': u'Argentina',
   'place_of_birth': u'Bah\xeda Blanca',
   'place_of_death': u'Cambridge',
   'text': u'C\xe9sar Milstein , Physiology or Medicine, 1984',
   'year': 1984}
2021-... [nwinners_full] DEBUG: Scraped from
         <200 https://www.wikidata.org/wiki/Q193672>
 {'born_in': '',
  'category': u'Peace',
  'date_of_birth': u'1 November 1878',
  'date_of_death': u'5 May 1959',
  'gender': u'male',
  'link': u'http://en.wikipedia.org/wiki/Carlos_Saavedra_Lamas',
  ...
```

情况看起来不错。除了 `born_in` 字段（它依赖于维基百科诺贝尔奖得主主列表中某个名字是否带有星号），我们正在获取所有目标数据。这个数据集现在已准备好在接下来的章节中由 Pandas 进行清洗。

既然我们已经抓取了诺贝尔奖得主的基本传记数据，现在让我们去抓取剩余的目标：一些传记正文文本，以及这位伟大男性或女性的照片（如果有的话）。

# Scrapy 管道

为了给我们的诺贝尔奖可视化增添一点个性，最好能有一些传记文本和获奖者的照片。维基百科的传记页面通常提供这些东西，所以让我们来抓取它们。

到目前为止，我们抓取的数据都是文本字符串。为了抓取各种格式的图片，我们需要使用 Scrapy *管道*。[管道](http://doc.scrapy.org/en/latest/topics/item-pipeline.xhtml)提供了一种后处理我们已抓取项目的方式，你可以定义任意数量的管道。你可以编写自己的管道，也可以利用 Scrapy 已经提供的管道，比如我们将要使用的 `ImagesPipeline`。

最简单的形式下，管道只需定义一个 `process_item` 方法。该方法接收抓取的项目和爬虫对象。让我们编写一个小管道，使用我们现有的 `nwinners_full` 爬虫来传递项目，以拒绝没有性别的诺贝尔奖得主（这样我们就可以省略授予组织而非个人的奖项）。首先，我们在项目的 `pipelines.py` 模块中添加一个 `DropNonPersons` 管道：

```python
# nobel_winners/nobel_winners/pipelines.py

# Define your item pipelines here
#
# Don't forget to add your pipeline to the ITEM_PIPELINES setting
# See: http://doc.scrapy.org/en/latest/topics/item-pipeline.xhtml

from scrapy.exceptions import DropItem

class DropNonPersons(object):
    """ Remove non-person winners """

    def process_item(self, item, spider):
        if not item['gender']:               
            raise DropItem("No gender for %s"%item['name'])
        return item 
```

![1](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO6-1)

如果我们抓取的项目在 Wikidata 中未能找到性别属性，它很可能是一个组织，比如红十字会。我们的可视化专注于个人获奖者，因此这里我们使用 `DropItem` 将该项目从我们的输出流中移除。

![2](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO6-2)

我们需要将项目返回给后续管道或由 Scrapy 保存。

如 `pipelines.py` 文件头所述，为了将此管道添加到我们项目的爬虫中，我们需要在 `settings.py` 模块中注册它，将其添加到一个管道字典中并设置为激活状态（`1`）：

```python
# nobel_winners/nobel_winners/settings.py

BOT_NAME = 'nobel_winners'
SPIDER_MODULES = ['nobel_winners.spiders']
NEWSPIDER_MODULE = 'nobel_winners.spiders'

HTTPCACHE_ENABLED = True
ITEM_PIPELINES = {'nobel_winners.pipelines.DropNonPersons':300}
```

现在我们已经掌握了管道的基本工作流程，让我们为项目添加一个有用的管道。

# 使用管道抓取文本和图片

我们现在想要抓取获奖者的传记和照片（参见图 6-1），如果有的话。我们可以使用与上一个爬虫相同的方法来抓取传记文本，但照片最好通过图像管道来处理。

我们可以轻松编写自己的管道来获取抓取的图像 URL，从维基百科请求它并保存到磁盘，但要正确地做到这一点需要一些技巧。例如，我们希望避免重新下载最近下载过或在此期间未更改的图像。能够灵活指定图像存储位置是一个有用的功能。最好还能选择将图像转换为通用格式（例如 JPG 或 PNG）或生成缩略图。幸运的是，Scrapy 提供了一个 `ImagesPipeline` 对象，具备所有这些功能甚至更多。这是其[媒体管道](http://doc.scrapy.org/en/latest/topics/media-pipeline.xhtml)之一，还包括一个用于处理通用文件的 `FilesPipeline`。

我们可以将图像和传记文本的抓取添加到现有的 `nwinners_full` 爬虫中，但这开始变得有点庞大，并且将这些特征数据与更正式的类别分开是有意义的。因此，我们将创建一个名为 `nwinners_minibio` 的新爬虫，它将重用上一个爬虫 `parse` 方法的部分内容，以便遍历诺贝尔奖得主。

像往常一样，创建 Scrapy 爬虫时，我们的首要任务是获取抓取目标的 xpath——在这种情况下，如果有的话，就是获奖者传记文本的第一部分和他们的照片。为此，我们启动 Chrome Elements 并探索传记页面的 HTML 源代码，寻找图 6-8 中所示的目标。

![dpj2 0608](img/dpj2_0608.png)

###### 图 6-8. 我们传记抓取的目标元素：传记的第一部分（A），由一个停止点（B）标记，以及获奖者的照片（C）

```html
<div id="mw-content-text">
  <div class="mw-parser-output">
    ...
    <table class="infobox biography vcard">...</table>
    /* target paragraphs: */
    <p>...</p>
    <p>...</p>
    <p>...</p>
    <div id="toc">...</div>
  ...
  </div>
</div>
```

使用 Chrome Elements 进行调查（参见 ???）显示，传记文本（图 6-8 A）包含在 class 为 `mw-parser-output` 的 `div` 的子段落中，该 `div` 是 id 为 `mw-content-text` 的 `div` 的子元素。这些段落夹在一个 class 为 `infobox` 的 `table` 和一个 id 为 `toc` 的目录 `div` 之间。我们可以使用 xpath 的 `following-sibling` 和 `preceding-sibling` 操作符来构建一个选择器，以捕获目标段落：

```python
 ps = response.xpath(\
    '//*[@id="mw-content-text"]/div/table/following-sibling::p' 
    '[not(preceding-sibling::div[@id="toc"])]').extract() 
```

![1](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO7-1)

所有在 id 为 `mw-content-text` 的 div 的子 div 中第一个表格之后的段落……

![2](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO7-2)

排除（not）所有前面有 id 为 `toc` 的兄弟 `div` 的段落。

使用 scrapy shell 测试表明，它能一致地捕获诺贝尔奖得主的简短传记。

进一步探索获奖者页面显示，他们的照片（图 6-8 C）包含在一个 class 为 `infobox` 的表格中，并且是该表格中唯一的图像标签（`<img>`）：

```html
<table class="infobox biography vcard">
  ...
        <img alt="Francis Crick crop.jpg" src="//upload..." />
  ...
</table>
```

xpath `'//table[contains(@class,"infobox")]//img/@src` 将获取图像的源地址。



与我们的第一个爬虫一样，我们首先需要声明一个 Scrapy `Item` 来保存我们抓取的数据。我们将抓取获奖者的个人简介链接和姓名，这些可以作为图片和文本的标识符。我们还需要一个地方来存储我们的 `image-urls`（尽管我们只会抓取一张个人简介图片，但我也会介绍多张图片的用例）、生成的图片引用（一个文件路径），以及一个 `bio_image` 字段来存储我们感兴趣的特定图片：

```python
import scrapy
import re

BASE_URL = 'http://en.wikipedia.org'

class NWinnerItemBio(scrapy.Item):
    link = scrapy.Field()
    name = scrapy.Field()
    mini_bio = scrapy.Field()
    image_urls = scrapy.Field()
    bio_image = scrapy.Field()
    images = scrapy.Field()
...
```

现在我们重用对诺贝尔奖得主的抓取循环（详见 示例 6-4），这次向我们的新 `get_mini_bio` 方法发起一个请求，该方法将抓取图片 URL 和简介文本：

```python
class NWinnerSpiderBio(scrapy.Spider):

    name = 'nwinners_minibio'
    allowed_domains = ['en.wikipedia.org']
    start_urls = [
        "https://en.wikipedia.org/wiki/List_of_Nobel_" \
        "laureates_by_country"
    ]

    def parse(self, response):

        filename = response.url.split('/')[-1]
        h3s = response.xpath('//h3')

        for h3 in h3s:
            country = h3.xpath('span[@class="mw-headline"]'\
            'text()').extract()
            if country:
                winners = h3.xpath('following-sibling::ol[1]')
                for w in winners.xpath('li'):
                    wdata = {}
                    wdata['link'] = BASE_URL + \
                    w.xpath('a/@href').extract()[0]
                    # 使用 get_mini_bio 方法处理获奖者的简介页面
                    request = scrapy.Request(wdata['link'],
                                  callback=self.get_mini_bio)
                    request.meta['item'] = NWinnerItemBio(**wdata)
                    yield request
```

我们的 `get_mini_bio` 方法会将任何可用的照片 URL 添加到 `image_urls` 列表中，并将简介中直到 `<p></p>` 停止点的所有段落添加到该项的 `mini_bio` 字段中：

```python
...
    def get_mini_bio(self, response):
        """ 获取获奖者的简介文本和照片 """

        BASE_URL_ESCAPED = 'http:\/\/en.wikipedia.org'
        item = response.meta['item']
        item['image_urls'] = []
        img_src = response.xpath(\
            '//table[contains(@class,"infobox")]//img/@src') 
        if img_src:
            item['image_urls'] = ['http:' +\
             img_src[0].extract()]

        ps = response.xpath(
            '//*[@id="mw-content-text"]/div/table/'
            'following-sibling::p[not(preceding-sibling::div[@id="toc"])]').extract() 
        # 将简介段落连接成一个 mini_bio 字符串
        mini_bio = ''
        for p in ps:
            mini_bio += p
        # 修正维基链接
        mini_bio = mini_bio.replace('href="/wiki', 'href="'
                       + BASE_URL + '/wiki"') 
        mini_bio = mini_bio.replace('href="#',\
         'href="' + item['link'] + '#"')
        item['mini_bio'] = mini_bio
        yield item
```

![1](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO8-1)

定位 `infobox` 类表格中的第一张（也是唯一一张）图片，并获取其源（`src`）属性（例如，`<img src=`*`//upload.wikimedia.org/…/Max_Perutz.jpg`*`…`）。

![2](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO8-2)

在兄弟元素夹层中抓取我们的迷你简介段落。

![3](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO8-3)

将维基百科的内部 href（例如，*/wiki/…*）替换为我们的可视化所需的完整地址。

定义好我们的简介抓取爬虫后，我们需要创建其配套的管道，该管道将把抓取到的图片 URL 转换为保存的图片。我们将使用 Scrapy 的 [图片管道](http://bit.ly/1sK2cys) 来完成这项工作。

示例 6-6 中展示的 `ImagesPipeline` 有两个主要方法：`get_media_requests`，它为图片 URL 生成请求；以及 `item_completed`，在请求被消费后调用。

##### 示例 6-6\. 使用图片管道抓取图片

```python
import scrapy
from itemadapter import ItemAdapter
from scrapy.pipelines.images import ImagesPipeline
from scrapy.exceptions import DropItem

class NobelImagesPipeline(ImagesPipeline):

    def get_media_requests(self, item, info): 

        for image_url in item['image_urls']:
            yield scrapy.Request(image_url)

    def item_completed(self, results, item, info): 

        image_paths = [img['path'] for ok, img in results if ok] 

        if not image_paths:
            raise DropItem("Item contains no images")
        adapter = ItemAdapter(item) 
        adapter['bio_image'] = image_paths[0]

        return item
```

![1](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO9-1)

这会获取我们的 *nwinners_minibio* 爬虫抓取到的任何图片 URL，并为其内容生成一个 HTTP 请求。

![2](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO9-2)

在图片 URL 请求发出后，结果会传递给 `item_completed` 方法。

![3](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO9-3)

这个 Python 列表推导式会过滤结果元组列表（形式为 `[(True, Image), (False, Image) …]`），筛选出成功的那些，并将其相对于 `settings.py` 中 `IMAGES_STORE` 变量指定目录的文件路径存储起来。

![4](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO9-4)

我们使用 Scrapy 的 [item adapter](https://doc.scrapy.org/en/latest/topics/items.xhtml?highlight=adapter#supporting-all-item-types)，它为处理支持的 item 类型提供了一个通用接口。

现在我们已经定义了爬虫和管道，我们只需要将管道添加到我们的 `settings.py` 模块中，并将 `IMAGES_STORE` 变量设置为我们想要保存图片的目录：

```python
# nobel_winners/nobel_winners/settings.py

...
ITEM_PIPELINES = {'nobel_winners.pipelines'\
                  '.NobelImagesPipeline':300}
IMAGES_STORE = 'images'
```

让我们从项目的 *nobel_winners* 根目录运行我们的新爬虫，并检查其输出：

```
$ scrapy crawl nwinners_minibio -o minibios.json
...
2021-12-13 17:18:05 [scrapy.core.scraper] DEBUG: Scraped from <200 https://en.wikipedia.org/wiki/C%C3%A9sar_Milstein>

{'bio_image': 'full/65ac9541c305ab4728ed889385d422a2321a117d.jpg',
 'image_urls': ['http://upload.wikimedia...
          150px-Milstein_lnp_restauraci%C3%B3n.jpg'],
 'link': 'http://en.wikipedia.org/wiki/C%C3%A9sar_Milstein',
 'mini_bio': '<p><b>César Milstein</b>, <a ...'
             'href="http://en.wikipedia.org/wiki/Order_of_the_...'
             'title="Order of the Companions of Honour">CH</a>'
             'href="http://en.wikipedia.org/wiki/Royal_Society'
             'Society">FRS</a><sup id="cite_ref-frs_2-1" class'...>
             'href="http://en.wikipedia.org/wiki/C%C3%A9sar_Mi'
             '(8 October 1927 – 24 March 2002) was an <a ...>'
             'href="http://en.wikipedia.org/wiki/Argentine" '

...
```

爬虫正在正确地抓取迷你简介，并使用其图片管道抓取诺贝尔奖得主的照片。图片已存储在 `image_urls` 中并被成功处理，加载了存储在我们通过 `IMAGE_STORE` 指定的 *images* 目录中的 JPG 文件，其相对路径为（`full/a5f763b828006e704cb291411b8b643bfb1886c.jpg`）。文件名恰好是图片 URL 的 [SHA1 哈希值](https://en.wikipedia.org/wiki/Secure_Hash_Algorithm)，这使得图片管道可以检查现有图片，从而防止冗余请求。



快速浏览我们的图片目录，可以看到一系列维基百科诺贝尔奖得主图片，已准备好用于我们的网络可视化：

```
$ (nobel_winners) tree images
images
└── full
    ├── 0512ae11141584da1262661992a1b05dfb20dd52.jpg
    ├── 092a92689118c16b15b1613751af422439df2850.jpg
    ├── 0b6a8ca56e6ff115b7d30087df9c21da09684db1.jpg
    ├── 1197aa95299a1fec983b3dbdeaeb97a1f7e545c9.jpg
    ├── 1f6fb8e9e2241733da47328291b25bd1a78fa588.jpg
    ├── 272cf1b089c7a28ea0109ad8655bc3ef1c03fb52.jpg
    ├── 28dcc7978d9d5710f0c29d6dfcf09caa7e13a1d0.jpg
    ...
```

正如我们将在第 16 章中看到的，我们将把这些图片放入我们网络应用的`static`文件夹中，以便通过获奖者的`bio_image`字段进行访问。

手头有了图片和传记文本，我们已经成功抓取了本章开头为自己设定的所有目标（参见示例 6-1 和图 6-1）。现在，在借助 Pandas 清理这些不可避免的脏数据之前，让我们先做一个快速总结。

## 为多个爬虫指定管道

在`settings.py`中启用的管道会应用于我们 Scrapy 项目中的所有爬虫。通常，如果你有多个爬虫，你会希望能够按爬虫指定应用哪些管道。有[多种方法](http://bit.ly/28KVdWr)可以实现这一点，但我见过的最好方法是使用爬虫的`custom_settings`类属性来设置`ITEM_PIPELINES`字典，而不是在`settings.py`中设置。对于我们的`nwinners_minibio`爬虫，这意味着需要像这样修改`NWinnerSpiderBio`类：

```python
class NWinnerSpiderBio(scrapy.Spider):
    name = 'nwinners_minibio'
    allowed_domains = ['en.wikipedia.org']
    start_urls = [
      "http://en.wikipedia.org/wiki"\
      "List_of_Nobel_laureates_by_country"
    ]

    custom_settings = {
        'ITEM_PIPELINES':\
        {'nobel_winners.pipelines.NobelImagesPipeline':1}
    }

    # ...
```

现在，`NobelImagesPipeline`管道将仅在抓取诺贝尔奖得主传记时应用。

# 总结

在本章中，我们创建了两个 Scrapy 爬虫，它们成功抓取了诺贝尔奖得主的简单统计数据集以及一些传记文本（以及在可用时获取照片，为统计数据增添一些色彩）。Scrapy 是一个强大的库，它能处理一个成熟爬虫所需的一切。虽然与使用 BeautifulSoup 进行一些黑客式编程相比，其工作流程需要更多的实现精力，但 Scrapy 功能强大得多，并且随着你抓取雄心的增加，它会大显身手。所有 Scrapy 爬虫都遵循此处演示的标准方法，在你编写几个爬虫后，工作流程应该会变得常规化。

我希望本章传达了网络抓取那种相当“黑客式”、迭代的本质，以及从网络上常见的、看似无望的数据堆中产出相对干净数据时所能获得的那种静谧的满足感。事实是，现在以及可预见的未来，绝大多数有趣的数据（数据可视化艺术与科学的燃料）都以无法用于本书所关注的基于网络的可视化的形式被禁锢着。从这个意义上说，抓取是一种解放性的努力。

我们抓取的数据，其中大部分经过人工编辑，肯定会有一些错误——从格式错误的日期到分类异常再到缺失字段。使这些数据变得可呈现是接下来基于 Pandas 的章节的重点。但首先，我们需要对 Pandas 及其构建块 NumPy 做一个简要介绍。

^(1) 有关平台特定的详细信息，请参阅[Scrapy 安装文档](http://doc.scrapy.org/en/latest/intro/install.xhtml)。

^(2) 有一些方便的在线工具用于测试正则表达式，其中一些是特定于编程语言的。[Pyregex](http://www.pyregex.com/)是一个很好的 Python 工具，并附带了一个方便的备忘单。

^(3) 作者曾因这种移除而吃过苦头。

^(4) 请参阅[此处](http://bit.ly/1Pynkws)的解释。

^(5) 严格来说，维基百科社区会持续进行编辑，但基本细节在下一组奖项颁发之前应该是稳定的。

^(6) 有关 Python 生成器和`yield`使用的精彩概述，请参阅[Jeff Knupp 的博客“我所知道的关于 Python 的一切”](https://www.jeffknupp.com/blog/2013/04/07/improve-your-python-yield-and-generators-explained/)。

## 第三部分：使用 Pandas 清理和探索数据

在本书的这一部分，即我们工具链的第二阶段（参见图 III-1），我们将使用在第 6 章中用 Scrapy 抓取的诺贝尔奖数据集，首先对其进行清理，然后探索其中有趣的细节。我们将使用的主要工具是大型 Python 库 Matplotlib 和 Pandas。

> **注意**
>
> 本书第二版使用的是与第一版相同的诺贝尔数据集。人们认为，将可用时间用于编写新材料和更新所有库，而不是改变探索和分析，是更好的选择。数据可视化通常涉及使用较旧的数据集，而少数额外的诺贝尔奖得主并不会改变材料的实质内容。

Pandas 将在接下来的几章中介绍，同时介绍其构建块 NumPy。在第 9 章中，我们将使用 Pandas 清理诺贝尔数据集。然后在第 11 章中，结合 Python 的绘图库 Matplotlib，我们将使用它来探索数据。

在第四部分中，我们将看到如何使用 Python 的 Flask Web 服务器将新清理的诺贝尔奖数据集交付到浏览器。

![dpj2 p309](img/dpj2_p309.png)

> **图 III-1.** 我们的数据可视化工具链：清理和探索数据

> **提示**
>
> 你可以在[本书的 Github 仓库](https://github.com/Kyrand/dataviz-with-python-and-js-ed-2)中找到本书这一部分的代码。

# 第 7 章：NumPy 简介

本章旨在向不熟悉的人介绍数值 Python 库（NumPy）。NumPy 是 Pandas 的关键构建块，Pandas 是强大的数据分析库，我们将在接下来的几章中使用它来清理和探索我们最近抓取的诺贝尔奖数据集（参见第 6 章）。对 NumPy 核心元素和原理的基本理解对于充分利用 Pandas 至关重要。因此，本章的重点是为接下来的 Pandas 介绍奠定基础。

NumPy 是一个 Python 模块，允许访问非常快速的多维数组操作，这些操作由用 C 和 Fortran 编写的底层库实现。^(1) Python 在处理大量数据时的原生性能相对较慢，但 NumPy 允许你一次性对大型数组执行并行操作，使其速度非常快。鉴于 NumPy 是大多数重量级 Python 数据处理库（包括 Pandas）的主要构建块，很难反驳其作为 Python 数据处理世界关键支柱的地位。

除了 Pandas，NumPy 庞大的生态系统还包括科学 Python（SciPy），它为 NumPy 补充了硬核科学和工程模块；Scikit-learn，它在分类和特征提取等领域添加了许多现代机器学习算法；以及许多其他使用 NumPy 多维数组作为主要数据对象的专业库。从这个意义上说，掌握基本的 NumPy 可以极大地扩展你在数据处理领域的 Python 能力。



理解 NumPy 的关键在于其数组。如果你理解这些数组的工作原理以及如何操作它们，那么许多其他内容应该就能轻松掌握了。[²] 接下来的几节将介绍基本的数组操作，并提供一些 NumPy 实际应用的示例，为第 8 章介绍 Pandas 数据集做好铺垫。

# NumPy 数组

NumPy 中的一切都围绕其同质[³]、多维的 `ndarray` 对象构建。对这些数组的操作使用非常快速的编译库执行，使得 NumPy 的性能远超原生 Python。除此之外，你可以对这些数组执行标准算术运算，就像处理 Python 的 `int` 或 `float` 一样。[⁴] 在下面的代码中，整个数组可以像两个整数相加一样轻松快速地与自身相加：

```python
import numpy as np 

a = np.array([1, 2, 3]) 
a + a
# output array([2, 4, 6])
```

![1](img/#ch07.xhtml_co_introduction_to_numpy_CO1-1)

这是使用 NumPy 库的标准方式，远优于 `"from numpy import *"`。[⁵]

![2](img/#ch07.xhtml_co_introduction_to_numpy_CO1-2)

自动将数字的 Python 列表转换为数组。

在底层，NumPy 可以利用现代 CPU 提供的大规模并行计算能力，例如，可以在可接受的时间内处理大型矩阵（二维数组）。

NumPy `ndarray` 的关键属性是其维度数（`ndim`）、形状（`shape`）和数值类型（`dtype`）。同一组数字数组可以就地重塑，这有时会涉及改变数组的维度数。让我们用一个包含八个元素的小数组来演示一些重塑操作。我们将使用一个 `print_array_details` 方法来输出关键的数组属性：

```python
def print_array_details(a):
    print('Dimensions: %d, shape: %s, dtype: %s'\
        %(a.ndim, a.shape, a.dtype))
```

首先，我们将创建一个一维数组。如打印的详细信息所示，默认情况下，它具有 64 位整数数值类型（`int64`）：

```python
In [1]: a = np.array([1, 2, 3, 4, 5, 6, 7, 8])

In [2]: a
Out[2]: array([1, 2, 3, 4, 5, 6, 7, 8])

In [3]: print_array_details(a)
Dimensions: 1, shape: (8,), dtype: int64
```

使用 `reshape` 方法，我们可以改变 `a` 的形状和维度数。让我们将 `a` 重塑为一个由两个四元素数组组成的二维数组：

```python
In [4]: a = a.reshape([2, 4])
In [5]: a
Out[5]:
array([[1, 2, 3, 4],
       [5, 6, 7, 8]])

In [6]: print_array_details(a)
Dimensions: 2, shape: (2, 4), dtype: int64
```

一个八元素数组也可以重塑为三维数组：

```python
In [7]: a = a.reshape([2, 2, 2])

In [8]: a
Out[8]:
array([[[1, 2],
        [3, 4]],

       [[5, 6],
        [7, 8]]])

In [9]: print_array_details(a)
Dimensions: 3, shape: (2, 2, 2), dtype: int64
```

形状和数值类型可以在创建数组时指定，也可以在之后指定。更改数组数值类型的最简单方法是使用 `astype` 方法，创建一个具有新类型的调整大小的副本。[⁶]

```python
In [0]: x = np.array([[1, 2, 3], [4, 5, 6]], np.int32) 
In [1]: x.shape
Out[1]: (2, 3)
In [2]: x.shape = (6,)
In [3]: x
Out[3]: array([1, 2, 3, 4, 5, 6], dtype=int32)
In [4]  x = x.astype('int64')
In [5]: x.dtype
Out[5]: dtype('int64')
```

![1](img/#ch07.xhtml_co_introduction_to_numpy_CO2-1)

该数组会将嵌套的数字列表转换为适当形状的多维形式。

## 创建数组

除了使用数字列表创建数组外，NumPy 还提供了一些实用函数来创建具有特定形状的数组。`zeros` 和 `ones` 是最常用的函数，用于创建预填充的数组。这里有几个例子。请注意，这些方法的默认 `dtype` 是 64 位浮点数（`float64`）：

```python
In [32]: a = np.zeros([2,3])
In [33]: a
Out[33]:
array([[ 0.,  0.,  0.],
       [ 0.,  0.,  0.]])

In [34]: a.dtype
Out[34]: dtype('float64')

In [35]: np.ones([2, 3])
Out[35]:
array([[ 1.,  1.,  1.],
       [ 1.,  1.,  1.]])
```

更快的 `empty` 方法只是获取一个内存块，没有填充开销，初始化由你完成。这意味着你不知道也无法保证数组的值是什么，不像 `np.zeros`，所以使用时要小心。

```python
empty_array = np.empty((2,3)) # create an uninitialized array

empty_array
Out[3]:
array([[  6.93185732e-310,   2.52008024e-316,   4.71690401e-317],
       [  2.38085057e-316,   6.93185752e-310,   6.93185751e-310]])
```

另一个有用的实用函数是 `random`，它与一些有用的兄弟函数一起位于 NumPy 的 `random` 模块中。这会创建一个具有指定形状的随机数组：

```python
>>> np.random.random((2,3))
>>> Out:
array([[ 0.97519667,  0.94934859,  0.98379541], 
       [ 0.10407003,  0.35752882,  0.62971186]])
```

![1](img/#ch07.xhtml_co_introduction_to_numpy_CO3-1)

一个 2×3 的随机数数组，范围在 0 `<=` x < 1 之间。

方便的 `linspace` 在指定区间内创建指定数量的均匀间隔样本。`arange` 类似，但使用步长参数。

```python
np.linspace(2, 10, 5) # 5 numbers in range 2-10
Out: array([2., 4.,6., 8., 10.]) 

np.arange(2, 10, 2) # from 2 to 10 (exlusive) with step-size 2.
Out: array([2, 4, 6, 8])
```

请注意，与 `arange` 不同，`linspace` 包含上限值，并且数组的数据类型是默认的 `float64`。

## 数组索引和切片

一维数组的索引和切片与 Python 列表非常相似：

```python
a = np.array([1, 2, 3, 4, 5, 6])
a[2] # Out: 3
a[3:5] # Out: array([4, 5])
# every second item from 0-4 set to 0
a[:4:2] = 0 # Out: array([0, 2, 0, 4, 5, 6])
a[::-1] # Out: array([6, 5, 4, 0, 2, 0]), reversed
```

多维数组的索引类似于 *一维* 形式。每个维度都有自己的索引/切片操作，这些操作在逗号分隔的元组中指定。[⁷] 图 7-1 展示了其工作原理。

![dpj2 0701](img/dpj2_0701.png)

###### 图 7-1. NumPy 中的多维索引

请注意，如果选择元组中的对象数量少于维度数，则假定剩余维度被完全选中（`:`）。省略号也可以用作全选所有索引的简写，扩展为所需数量的 `:` 对象。我们将使用一个三维数组来演示：

```python
a = np.arange(8)
a.shape = (2, 2, 2)
a
Out:
array([[[0, 1],
        [2, 3]],

       [[4, 5],
        [6, 7]]])
```

NumPy 有一个方便的 `array_equal` 方法，它通过形状和元素来比较数组。我们可以用它来展示以下数组选择的等价性，取轴 0 的第二个子数组：

```python
a1 = a[1]
a1
Out:
array([[4, 5],
       [6, 7]])
```

测试等价性：

```python
np.array_equal(a1, a[1,:])
Out: True

np.array_equal(a1, a[1,:,:])
Out: True
# Taking the first element of the sub-arrays
# array([[0, 2], [4, 6]])
np.array_equal(a[...,0], a[:,:,0])
Out: True
```

## 一些基本操作

NumPy 数组真正酷的一点是，你可以像处理普通数值变量一样执行基本（以及不那么基本）的数学运算。图 7-2 展示了在二维数组上使用一些重载的算术运算符。简单的数学运算应用于数组的所有成员。请注意，当数组除以浮点值（2.0）时，结果会自动转换为浮点类型（`float64`）。能够像操作单个数字一样轻松地操作数组是 NumPy 的巨大优势，也是其强大表达力的重要组成部分。

![dpj2 0702](img/dpj2_0702.png)

###### 图 7-2. 对二维 NumPy 数组的一些基本数学运算




布尔运算符的工作方式与算术运算符类似。正如我们将在下一章看到的，这是创建 Pandas 中常用的布尔掩码的一种非常有用的方法。这里有一个小例子：

```
a = np.array([45, 65, 76, 32, 99, 22])
a < 50
Out[69]: array([ True, False, False,  True, False,  True]
               , dtype=bool)
```

数组还有许多有用的方法，其中一部分在示例 7-1 中进行了演示。你可以在[NumPy 官方文档](http://docs.scipy.org/doc/numpy/reference/arrays.ndarray.xhtml)中找到全面的介绍。

##### 示例 7-1\. 一些数组方法

```
a = np.arange(8).reshape((2,4))
# array([[0, 1, 2, 3],
# [4, 5, 6, 7]])
a.min(axis=1)
# array([0, 4])
a.sum(axis=0)
# array([4, 6, 8, 10])
a.mean(axis=1) 
# array([ 1.5, 5.5 ])
a.std(axis=1) 
# array([ 1.11803399,  1.11803399])
```

![1](img/#ch07.xhtml_co_introduction_to_numpy_CO4-1)

沿第二轴计算平均值。

![2](img/#ch07.xhtml_co_introduction_to_numpy_CO4-3)

[0, 1, 2, 3] 的标准差，…

还有大量的内置数组函数。示例 7-2 演示了其中一部分，你可以在[NumPy 官方网站](http://docs.scipy.org/doc/numpy/reference/routines.math.xhtml)找到 NumPy 内置数学函数的完整列表。

##### 示例 7-2\. 一些 NumPy 数组数学函数

```
# 三角函数
pi = np.pi
a = np.array([pi, pi/2, pi/4, pi/6])

np.degrees(a) # 弧度转角度
# Out: array([ 180., 90., 45., 30.,])

sin_a = np.sin(a)
# Out: array([  1.22464680e-16,   1.00000000e+00, 
# 7.07106781e-01,   5.00000000e-01])
# 四舍五入
np.round(sin_a, 7) # 四舍五入到 7 位小数
# Out: array([ 0.,  1.,  0.7071068,  0.5 ])

# 求和、求积、求差
a = np.arange(8).reshape((2,4))
# array([[0, 1, 2, 3],
# [4, 5, 6, 7]])

np.cumsum(a, axis=1) # 沿第二轴计算累积和
# array([[ 0,  1,  3,  6],
# [ 4,  9, 15, 22]])

np.cumsum(a) # 不指定轴参数，数组会被展平
# array([ 0,  1,  3,  6, 10, 15, 21, 28])
```

![1](img/#ch07.xhtml_co_introduction_to_numpy_CO5-1)

注意 `sin(pi)` 的浮点数舍入误差。

## 创建数组函数

无论你使用的是 Pandas 还是众多 Python 数据处理库（如 Scipy、scikit-learn 或 PyTorch）中的一个，所使用的核心数据结构很可能都是 NumPy `array`。因此，能够编写小型的 `array` 处理函数，是数据处理工具箱和数据可视化工具链的一个极佳补充。通常，一次简短的网络搜索就能找到社区解决方案，但自己动手编写不仅能带来很大的满足感，也是学习的好方法。让我们看看如何利用 NumPy `array` 来计算[移动平均](https://en.wikipedia.org/wiki/Moving_average)。移动平均是基于最后 *n* 个值的移动窗口计算的一系列平均值，其中 *n* 是可变的，也称为*移动平均*或*滚动平均*。

### 计算移动平均

示例 7-3 展示了在 NumPy 一维 `array` 上计算移动平均所需的几行代码。^(8) 如你所见，代码简洁明了，但在这短短几行中包含了不少内容。让我们分解一下。

##### 示例 7-3\. 使用 NumPy 计算移动平均

```
def moving_average(a, n=3):
    ret = np.cumsum(a, dtype=float)
    ret[n:] = ret[n:] - ret[:-n]
    return ret[n - 1:] / n
```

该函数接收一个 `array` *a* 和一个数字 *n*，*n* 指定了移动窗口的大小。

我们首先使用 NumPy 的内置方法计算数组的累积和。

```
a = np.arange(6)
# array([0, 1, 2, 3, 4, 5])
csum = np.cumsum(a)
csum
# Out: array([0, 1, 3, 6, 10, 15])
```

从累积和 `array` 的第 *n* 个索引开始，我们对所有 *i* 减去第 *i*–*n* 个值，这意味着 *i* 现在包含了 *a* 最后 *n* 个值的总和（包含 *i* 本身）。这里有一个窗口大小为三的例子：

```
# a = array([0, 1, 2, 3, 4, 5])
# csum = array([0, 1, 3, 6, 10, 15])
csum[3:] = csum[3:] - csum[:-3]
# csum = array([0, 1, 3, 6, 9, 12])
```

比较数组 `a` 和最终数组 `csum`，索引 5 现在是窗口 [3, 4, 5] 的总和。

因为移动平均只对索引 (*n*–1) 及之后的值有意义，所以只需返回这些值，并除以窗口大小 *n* 即可得到平均值。

`moving_average` 函数需要一点时间来理解，但它很好地展示了 NumPy 数组和 `array` 切片所能达到的简洁性和表达力。你可以用纯 Python 轻松编写这个函数，但它可能会复杂得多，而且关键的是，对于规模较大的数组，速度会慢得多。

使用该函数：

```
a = np.arange(10)
moving_average(a, 4)
# Out[98]: array([ 1.5,  2.5,  3.5,  4.5,  5.5,  6.5,  7.5])
```

# 总结

本章奠定了 NumPy 的基础，重点介绍了其构建块——NumPy 数组或 `ndarray`。熟练掌握 NumPy 是任何处理数据的 Python 开发者的核心技能。它支撑着 Python 大部分的核心数据处理栈，因此仅凭这一点，你就应该熟练掌握其数组操作。

熟练掌握 NumPy 将使 Pandas 的使用变得更加容易，并将丰富的 NumPy 科学计算、工程、机器学习和统计算法生态系统引入你的 Pandas 工作流。尽管 Pandas 将其 NumPy 数组隐藏在诸如 `DataFrame` 和 `Series` 等数据容器之后，这些容器经过调整以处理异构数据，但它们在大多数情况下表现得像 NumPy 数组，并且通常会在被要求时做正确的事情。知道 `ndarray` 是其核心，也有助于你为 Pandas 构建问题——最终请求的数据操作必须与 NumPy 良好配合。既然我们已经掌握了其构建块，让我们看看 Pandas 如何将同构的 NumPy 数组扩展到异构数据的领域，这也是大部分数据可视化工作发生的地方。

^(1) Python 脚本化的易用性是以牺牲原始速度为代价的。通过封装快速的底层库，像 NumPy 这样的项目旨在实现简单、无冗余的编程和惊人的性能。

^(2) NumPy 用于实现一些非常高级的数学运算，所以不要期望能理解在网上看到的所有内容——只需理解其构建块即可。

^(3) 这意味着 NumPy 处理的是相同数据类型 (`dtype`) 的数组，而不是像 Python 列表那样可以同时包含字符串、数字、日期等。

^(4) 这假设数组满足形状和类型约束。

^(5) 使用 `*` 将所有模块变量导入你的命名空间几乎总是一个坏主意。

^(6) 一种更节省内存且性能更高的方法涉及操作数组的视图，但这确实需要一些额外的步骤。参见[这篇 Stack Overflow 文章](http://stackoverflow.com/questions/4389517/in-place-type-conversion-of-a-numpy-array)了解一些示例以及优缺点的讨论。

^(7) 有一个简写点表示法（例如 `[..1:3]`）可以选择所有索引。

^(8) NumPy 有一个 `convolve` 方法，这是计算简单移动平均最简单的方法，但指导性不强。此外，Pandas 也有许多专门用于此目的的方法。

# 第 8 章\. Pandas 简介




Pandas 是我们数据可视化工具链中的关键组件，我们将用它来清洗和探索最近抓取的数据集（参见第 6 章）。上一章介绍了 NumPy，这个 Python 数组处理库是 Pandas 的基础。在继续学习如何应用 Pandas 之前，本章将介绍其核心概念，并展示它如何与现有的数据文件和数据库表交互。你对 Pandas 的后续学习将在接下来的几章中通过实践进行。

# 为什么 Pandas 是数据可视化的量身定制之选

看看任何数据可视化作品，无论是基于网络的还是印刷的，其中可视化的数据很可能曾以行-列形式存储在 Excel 电子表格、CSV 文件或 HDF5 中。当然，有些可视化形式（如网络图）并不最适合行-列数据，但它们只占少数。Pandas 专为处理行-列数据表而设计，其核心数据类型 `DataFrame` 最好被理解为一个非常快速的、可编程的电子表格。

# Pandas 的开发背景

Pandas 由 Wes Kinney 于 2008 年首次发布，旨在解决一个特定问题——即虽然 Python 在数据处理方面表现出色，但在数据分析和建模领域却相对薄弱，尤其是与 R 等强大工具相比。

Pandas 旨在处理行-列电子表格中常见的异构^(1)数据，但它巧妙地利用了 NumPy 同质数值数组（被数学家、物理学家、计算机图形学等领域使用）的部分速度优势。结合 Jupyter Notebook 和 Matplotlib 绘图库（以及 Seaborn 等辅助库），Pandas 代表了一流的交互式数据分析工具。由于它是 NumPy 生态系统的一部分，其数据建模功能可以轻松地通过 SciPy、Statsmodel 和 Scikit-learn 等库得到增强，这里仅列举几例。

# 数据与测量的分类

我将在下一节介绍 Pandas 的核心概念，重点关注 `DataFrame` 以及如何通过常见的数据存储（CSV 文件和 SQL 数据库）将数据导入和导出。但首先，让我们稍作偏离，思考一下 Pandas 所设计的、也是数据可视化工作者主要处理的异构数据集究竟意味着什么。

一个可视化作品——可能是用于说明文章的条形图或折线图，或是现代的网络仪表板——很可能呈现的是现实世界测量结果，例如商品价格随时间的变化、一年内降雨量的变化、按种族划分的投票意向等等。这些测量值大致可分为两组：数值型和分类型。数值型值可以分为区间尺度和比率尺度，分类型值则可以进一步分为名义尺度和序数尺度。这为数据可视化工作者提供了四大类可用的观测数据。

让我们以一组推文为例来阐明这些测量类别。每条推文都有各种数据字段：

```json
{
  "text": "#Python and #JavaScript sitting in a tree...", 
  "id": 2103303030333004303, 
  "favorited": true, 
  "filter_level":"medium", 
  "created_at": "Wed Mar 23 14:07:43 +0000 2015", 
  "retweet_count":23, 
  "coordinates":[-97.5, 45.3] 
  ...
}
```

![1](img/#ch08.xhtml_co_introduction_to_pandas_CO1-1)

`text` 和 `id` 字段是唯一标识符。前者可能包含分类信息（例如，包含 #Python 标签的推文类别），后者可能用于创建类别（例如，转发此推文的所有用户集合），但它们本身并非可直接可视化的字段。

![2](img/#ch08.xhtml_co_introduction_to_pandas_CO1-3)

`favorited` 是布尔型分类信息，将推文分为两组。这属于*名义*类别，因为它可以被计数但无法排序。

![3](img/#ch08.xhtml_co_introduction_to_pandas_CO1-4)

`filter_level` 也是分类信息，但它是序数型的。过滤级别存在一个顺序：低→中→高。

![4](img/#ch08.xhtml_co_introduction_to_pandas_CO1-5)

`created_at` 字段是一个时间戳，是区间尺度上的数值。我们可能希望按此尺度对推文进行排序（Pandas 会自动完成），然后可能将其归入更宽的区间，例如按天或按周。同样，Pandas 让这变得轻而易举。

![5](img/#ch08.xhtml_co_introduction_to_pandas_CO1-6)

`retweet_count` 同样是数值尺度，但它是比率尺度。比率尺度与区间尺度不同，它有一个有意义的零概念——在此例中，表示没有转发。而我们的 `created_at` 时间戳则可以有一个任意的基准（例如，unix 时间或公元 0 年），这与温度尺度类似，0 摄氏度等于 273.15 开尔文。

![6](img/#ch08.xhtml_co_introduction_to_pandas_CO1-7)

`coordinates`（如果可用）包含经度和纬度两个数值尺度。两者都是区间尺度，因为谈论度数的比率没有太大意义。

因此，我们这条普通推文的字段中就包含了一个小子集，它涵盖了所有普遍接受的测量分类。NumPy 数组通常用于同质的数值计算，而 Pandas 则旨在处理分类数据、时间序列以及反映现实世界数据异构性的项目。这使其非常适合数据可视化。

既然我们已经了解了 Pandas 所设计处理的数据类型，接下来让我们看看它使用的数据结构。

# DataFrame

Pandas 会话的第一步通常是将一些数据加载到 `DataFrame` 中。我们将在后续章节介绍各种加载方式。现在，让我们从文件中读取我们的 *nobel_winners.json* JSON 数据。`read_json` 会返回一个从指定 JSON 文件解析出的 `DataFrame`。按照惯例，`DataFrame` 变量以 `df` 开头：

```python
import pandas as pd

df = pd.read_json('data/nobel_winners.json')
```

拿到 `DataFrame` 后，让我们检查其内容。快速查看 `DataFrame` 行列结构的方法是使用其 `head` 方法，默认显示前五项。图 8-1 展示了来自 [Jupyter Notebook](http://jupyter.org/) 的输出，并高亮了 `DataFrame` 的关键元素。

![dpj2 0801](img/dpj2_0801.png)

###### 图 8-1\. Pandas DataFrame 的关键元素

## 索引

`DataFrame` 的列由 `columns` 属性索引，这是一个 Pandas `index` 实例。让我们选择图 8-1 中的列：

```python
In [0]: df.columns
Out[0]: Index(['born_in', 'category', ... ], dtype='object')
```

最初，Pandas 行有一个数字索引（Pandas 可以在需要时处理多级索引），可以通过 `index` 属性访问。默认情况下，这是一个节省内存的 [RangeIndex](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.RangeIndex.xhtml)：

```python
In [1]: df.index
Out[1]: RangeIndex(start=0, stop=1052, step=1)
```

除了整数，行索引也可以是字符串、`DatetimeIndex`（用于基于时间的数据）或 `PeriodIndex` 等。通常，为了便于选择，`DataFrame` 的某一列会通过 `set_index` 方法设置为索引。在下面的代码中，我们首先使用 `set_index` 方法将诺贝尔奖 `DataFrame` 的索引设置为 name 列，然后使用 `loc` 方法通过索引标签（本例中为 `name`）选择一行：



```
In [2] df = df.set_index('name') 
In [3] df.loc['Albert Einstein'] 
Out[3]:
                born_in category      country date_of_birth date_of_death  \
name
Albert Einstein          Physics  Switzerland    1879-03-14    1955-04-18
Albert Einstein          Physics      Germany    1879-03-14    1955-04-18
[...]

df = df.reset_index() 
```

![1](img/#ch08.xhtml_co_introduction_to_pandas_CO2-1)

将索引设置为 `name` 列。

![2](img/#ch08.xhtml_co_introduction_to_pandas_CO2-2)

现在你可以通过 `name` 标签来选择一行。

![3](img/#ch08.xhtml_co_introduction_to_pandas_CO2-3)

将索引恢复为原始的基于整数的状态。

## 行与列

`DataFrame` 的行和列以 [Pandas `Series`](http://bit.ly/1UT76Cl) 的形式存储，这是 NumPy 数组的异构对应物。它们本质上是带标签的一维数组，可以包含从整数、字符串、浮点数到 Python 对象和列表的任何数据类型。

有两种方法可以从 `DataFrame` 中选择一行。我们已经见过按标签选择的 `loc` 方法。还有一种 `iloc` 方法，它按位置选择。因此，要选择 图 8-1 中的行，我们获取第二行：

```
In [4] df.iloc[2]
Out[4]:
name                                              Vladimir Prelog *
born_in                                      Bosnia and Herzegovina
category                                                  Chemistry
country
date_of_birth                                         July 23, 1906
...
year                                                           1975
Name: 2, dtype: object
```

你可以使用点表示法^(2)或通过关键字字符串进行常规数组访问来获取 `DataFrame` 的一列。这将返回一个 Pandas `Series`，其中包含所有列字段，并保留其 `DataFrame` 索引：

```
In [9] gender_col = df.gender # 或 df['gender']
In [10] type(gender_col)
Out[10] pandas.core.series.Series
In [11] gender_col.head() # 获取 Series 的前五项
Out[11]:
0    male #索引，对象
1    male
2    male
3    None
4    male
Name: gender, dtype: object
```

## 选择分组

有多种方法可以选择 `DataFrame` 的分组（或行子集）。通常我们希望选择具有特定列值的所有行（例如，所有 category 为 Physics 的行）。一种方法是使用 `DataFrame` 的 `groupby` 方法对一列（或列列表）进行分组，然后使用 `get_group` 方法选择所需的分组。让我们使用这两个方法来选择所有诺贝尔物理学奖获得者：

```
cat_groups = df.groupby('category')
cat_groups
#Out[-] <pandas.core.groupby.generic.DataFrameGroupBy object ...>

cat_groups.groups.keys()
#Out[-]: dict_keys(['', 'Chemistry', 'Economics', 'Literature',\
# 'Peace', 'Physics', 'Physiology or Medicine'])
 ...

In [14] phy_group = cat_groups.get_group('Physics')
In [15] phy_group.head()
Out[15]:
                 name born_in category  country    date_of_birth  \
13   François Englert          Physics  Belgium  6 November 1932
19         Niels Bohr          Physics  Denmark   7 October 1885
23  Ben Roy Mottelson          Physics  Denmark     July 9, 1926
24          Aage Bohr          Physics  Denmark     19 June 1922
47     Alfred Kastler          Physics   France       3 May 1902
...
```

选择行子集的另一种方法是使用布尔掩码创建一个新的 `DataFrame`。你可以对 `DataFrame` 中的所有行应用布尔运算符，其方式与对 NumPy 数组的所有成员应用布尔运算符非常相似：

```
In [16] df.category == 'Physics'
Out[16]:
0     False
1     False
...
1047   True
...
```

然后可以将生成的布尔掩码应用于原始 `DataFrame`，以选择其行的子集：

```
In [17]: df[df.category == 'Physics']
Out[17]:
                          name    born_in category    country  \
13            François Englert             Physics    Belgium
19                  Niels Bohr             Physics    Denmark
23           Ben Roy Mottelson             Physics    Denmark
24                   Aage Bohr             Physics    Denmark
...
1047          Brian P. Schmidt             Physics  Australia   ...
```

我们将在接下来的章节中介绍更多数据选择的例子。现在，让我们看看如何从现有数据创建 `DataFrame`，以及如何保存数据框操作的结果。

# 创建和保存 DataFrame

创建 `DataFrame` 最简单的方法是使用 Python 字典。这也是你不会经常使用的方法，因为你很可能会从文件或数据库中访问数据。尽管如此，它仍有其用例。

默认情况下，我们分别指定列，在以下示例中创建三行，包含 `name` 和 `category` 列。

```
df = pd.DataFrame({
     'name': ['Albert Einstein', 'Marie Curie',\
     'William Faulkner'],
     'category': ['Physics', 'Chemistry', 'Literature']
     })
```

我们可以使用 `from_dict` 方法来允许我们使用首选的基于记录的对象数组。`from_dict` 有一个 `orient` 参数，允许我们指定类似记录的数据，但 Pandas 足够智能，可以推断出数据形式：

```
df = pd.DataFrame.from_dict([ 
     {'name': 'Albert Einstein', 'category':'Physics'},
     {'name': 'Marie Curie', 'category':'Chemistry'},
     {'name': 'William Faulkner', 'category':'Literature'}
    ])
```

![1](img/#ch08.xhtml_co_introduction_to_pandas_CO3-1)

这里我们传入一个对象数组，每个对象对应 `DataFrame` 中的一行。

刚才展示的方法产生相同的 `DataFrame`：

```
df.head()
Out:
               name    category
0   Albert Einstein     Physics
1       Marie Curie   Chemistry
2  William Faulkner  Literature
```

如前所述，你可能不会直接从 Python 容器创建 `DataFrame`。相反，你可能会使用 Pandas 的数据读取方法之一。

Pandas 拥有一系列令人印象深刻的 `read_[format]`/`to_[format]` 方法，涵盖了大多数可想象的数据加载用例，从 CSV 到二进制 HDF5 再到 SQL 数据库。我们将介绍与数据可视化工作最相关的子集。完整列表请参见 [Pandas 文档](https://pandas.pydata.org/pandas-docs/dev/user_guide/io.xhtml)。

请注意，默认情况下，Pandas 会尝试合理地转换加载的数据。读取方法的 `convert_axes`（尝试将轴转换为适当的 `dtype`）、`dtype`（猜测数据类型）和 `convert_dates` 参数默认均为 `True`。有关可用选项的示例，请参见[此处](https://pandas.pydata.org/pandas-docs/stable/user_guide/io.xhtml#reading-json)，本例是关于将 `JSON` 文件读取到 `DataFrame` 中。

让我们先介绍基于文件的 `DataFrame`，然后看看如何与（No）SQL 数据库交互。

## JSON

在 Pandas 中从首选的 JSON 格式加载数据非常简单：

```
df = pd.read_json('file.json')
```

JSON 文件可以有多种形式，由可选的 `orient` 参数指定，该参数是 [`split`、`records`、`index`、`columns`、`values`] 之一。记录数组，即我们的标准形式，将被自动检测：

```
[{"name":"Albert Einstein", "category":"Physics", ...},
{"name":"Marie Curie", "category":"Chemistry", ... } ... ]
```

JSON 对象的默认形式是 `columns`，格式如下：

```
{"name":{"0":"Albert Einstein","1":"Marie Curie" ... },
"category":{"1","Physics","2":"Chemistry" ... }}
```

如前所述，对于基于 Web 的可视化工作，特别是 D3，基于记录的 JSON 是将行列数据传递给浏览器的最常见方式。

#### 注意



请注意，您需要有效的 JSON 文件才能与 Pandas 配合使用，因为 `read_json` 方法以及 Python 的 JSON 解析器通常相当严格，且异常信息可能不够详尽。^(3) 一个常见的 JSON 错误是未能用双引号括起键名，或在需要双引号的地方使用了单引号。后者对于那些来自单引号和双引号字符串本质上可互换的语言的人来说尤其常见，这也是为什么您永远不应自己构建 JSON 文档——始终使用官方或广受好评的库。

将 `DataFrame` 存储为 JSON 有多种方式，但与任何数据可视化工作配合最顺畅的格式是记录数组。这是 D3 最常见的数据形式，也是我推荐从 Pandas 输出的格式。^(4) 将 `DataFrame` 以记录形式写入 JSON 只需在 `to_json` 方法中指定 `orient` 字段即可。

```
df = pd.read_json('data.json')
# ... 执行数据清洗操作
json = df.to_json('data_cleaned.json', orient='records') 
Out:
[{"name":"Albert Einstein", "category":"Physics", ...},
{"name":"Marie Curie", "category":"Chemistry", ... } ... ]
```

![1](img/#ch08.xhtml_co_introduction_to_pandas_CO4-1)

覆盖默认保存方式，将 JSON 存储为数据可视化友好的记录格式。

我们还有 `date_format`（*epoch* 时间戳、*iso* 表示 ISO8601 等）、`double_precision` 以及 `default_handler` 等参数，用于在对象无法使用 Pandas 解析器转换为 JSON 时进行调用。更多详情请查阅 [Pandas 文档](https://pandas.pydata.org/pandas-docs/dev/user_guide/io.xhtml#json)。

## CSV

正如 Pandas 的数据表格理念所体现的，其对 CSV 文件的处理非常成熟，足以应对几乎所有可想象的数据。绝大多数传统 CSV 文件无需参数即可加载。

```
# data.csv:
# name,category
# "Albert Einstein",Physics
# "Marie Curie",Chemistry

df = pd.read_csv('data.csv')
df
Out:
              name   category
0  Albert Einstein    Physics
1      Marie Curie  Chemistry
```

尽管您可能认为所有 CSV 文件都是逗号分隔的，但经常会发现带有 CSV 后缀的文件使用了不同的分隔符，如分号或管道符（`|`）。它们还可能对包含空格或特殊字符的字符串使用独特的引号方式。在这种情况下，我们可以在读取请求中指定任何非标准元素。我们将使用 Python 方便的 `StringIO` 模块来模拟从文件读取：^(5)

```
from io import StringIO

data = "  `Albert Einstein`| Physics \n`Marie Curie`|  Chemistry"

df = pd.read_csv(StringIO(data),
   sep='|', 
   names=['name', 'category'], 
   skipinitialspace=True, quotechar="`")

df
Out:
              name   category
0  Albert Einstein   Physics
1      Marie Curie  Chemistry
```

![1](img/#ch08.xhtml_co_introduction_to_pandas_CO5-1)

字段是管道符分隔的，而非默认的逗号分隔。

![2](img/#ch08.xhtml_co_introduction_to_pandas_CO5-2)

这里我们提供了缺失的列标题。

保存 CSV 文件时我们同样具有灵活性，这里将编码设置为 Unicode utf-8。

```
df.to_csv('data.csv', encoding='utf-8')
```

有关 CSV 选项的完整介绍，请参见[此处](https://pandas.pydata.org/pandas-docs/dev/user_guide/io.xhtml#csv-text-files)。

## Excel 文件

Pandas 使用 Python 的 `xlrd` 模块读取 Excel 2003 (*.xls*) 文件，使用 `openpyxl` 模块读取 Excel 2007+ (*.xlsx*) 文件。后者是一个可选依赖项，需要安装：

```
$ pip install openpyxl
```

Excel 文档包含多个命名工作表，每个工作表都可以传递给一个 `DataFrame`。将数据表读入 `DataFrame` 有两种方式。第一种是创建然后解析 `ExcelFile` 对象。

```
dfs = {}
xls = pd.ExcelFile('data/nobel_winners.xlsx') # 加载 Excel 文件
dfs['WinnersSheet1'] = xls.parse('WinnersSheet1', na_values=['NA']) 
dfs['WinnersSheet2'] = xls.parse('WinnersSheet2',
    index_col=1, 
    na_values=['-'], 
    skiprows=3 
    )
```

![1](img/#ch08.xhtml_co_introduction_to_pandas_CO6-1)

按名称获取工作表并保存到字典中。

![2](img/#ch08.xhtml_co_introduction_to_pandas_CO6-2)

指定用作 `DataFrame` 行标签的列（按位置）。

![3](img/#ch08.xhtml_co_introduction_to_pandas_CO6-3)

要识别为 NaN 的附加字符串列表。

![4](img/#ch08.xhtml_co_introduction_to_pandas_CO6-4)

处理前要跳过的行数（例如，元数据）。

或者，您可以使用 `read_excel` 方法，这是一个加载多个工作表的便捷方法。

```
dfs = pd.read_excel('data/nobel_winners.xlsx', ['WinnersSheet1','WinnersSheet2'],
                      index_col=None, na_values=['NA'])
```

让我们使用生成的 `DataFrame` 检查第二个 Excel 工作表的内容：

```
In: dfs['WinnersSheet2'].head()
Out:
     category             nationality  year                name     sex
0       Peace                American  1906  Theodore Roosevelt    male
1  Literature           South African  1991     Nadine Gordimer  female
2   Chemistry  Bosnia and Herzegovina  1975     Vladamir Prelog    male
```

不使用 `read_excel` 的唯一原因是您需要为读取每个 Excel 工作表提供不同的参数。

您可以使用第二个参数（`sheetname`）按索引或名称指定工作表。`sheetname` 可以是单个名称字符串或索引（从 0 开始），也可以是混合列表。默认情况下 `sheetname` 为 `0`，返回第一个工作表。示例 8-1 展示了一些变化。将 `sheetname` 设置为 `None` 会返回一个以工作表名称为键的 `DataFrame` 字典。

##### 示例 8-1\. 加载 Excel 工作表

```
# 返回第一个数据表
df = pd.read_excel('nobel_winners.xls')

# 返回指定名称的工作表
df = pd.read_excel('nobel_winners.xls', 'WinnersSheet3')

# 第一个工作表和名为 'WinnersSheet3' 的工作表
df = pd.read_excel('nobel_winners.xls', [0, 'WinnersSheet3'])

# 所有工作表加载到一个以名称为键的字典中
dfs = pd.read_excel('nobel_winners.xls', sheetname=None)
```

`parse_cols` 参数允许您选择要解析的工作表列。将 `parse_cols` 设置为整数值会选择直到该序数的所有列。将 `parse_cols` 设置为整数列表允许您选择特定列。

```
# 解析到第五列
pd.read_excel('nobel_winners.xls', 'WinnersSheet1', parse_cols=4)

# 解析第二和第四列
pd.read_excel('nobel_winners.xls', 'WinnersSheet1', parse_cols=[1, 3])
```

有关 `read_excel` 的更多信息，请参见[此处](https://pandas.pydata.org/pandas-docs/dev/user_guide/io.xhtml#reading-excel-files)。

您可以使用 `to_excel` 方法将 `DataFrame` 保存到 Excel 文件的工作表中，分别给出 Excel 文件名和工作表名称，在此示例中为 `'nobel_winners'` 和 `'WinnersSheet1'`：

```
df.to_excel('nobel_winners.xlsx', sheet_name='WinnersSheet1')
```

有各种类似于 `to_csv` 的选项，详见[此处](https://pandas.pydata.org/pandas-docs/dev/reference/api/pandas.DataFrame.to_excel.xhtml)。由于 Pandas `Panel` 和 Excel 文件可以存储多个 `DataFrame`，因此有一个 `Panel` `to_excel` 方法可以将其所有 `DataFrame` 写入一个 Excel 文件。

如果您需要选择多个 `DataFrame` 写入共享的 Excel 文件，可以使用 `ExcelWriter` 对象。

```
with pd.ExcelWriter('nobel_winners.xlsx') as writer:
    df1.to_excel(writer, sheet_name='WinnersSheet1')
    df2.to_excel(writer, sheet_name='WinnersSheet2')
```

## SQL

Pandas 优先使用 Python 的 `SQLAlchemy` 模块进行数据库抽象。如果使用 `SQLAlchemy`，您还需要数据库的驱动程序库。



加载数据库表或 SQL 查询结果最简单的方法是使用`read_sql`方法。让我们使用首选的 SQLite 数据库，并将其获奖者表读取到`DataFrame`中：

```python
import sqlalchemy

engine = sqlalchemy.create_engine(
                'sqlite:///data/nobel_winners.db') 
df = pd.read_sql('winners', engine) 
df
Out:
     index                category    country date_of_birth
0     4                   Peace    Belgium    1829-07-26
...
                      name                          place_of_birth
0    Auguste Beernaert  Ostend ,  Netherlands  (now  Belgium )
...
```

![1](img/#ch08.xhtml_co_introduction_to_pandas_CO7-1)

这里，我们使用了一个现有的 SQLite（基于文件的）数据库。SQLAlchemy 可以为所有常用数据库创建引擎，例如`mysql://USER:PASSWORD@localhost/db`。

![2](img/#ch08.xhtml_co_introduction_to_pandas_CO7-2)

将`'nobel_winners'` SQL 表的内容读取到`DataFrame`中。`read_sql`是`read_sql_table`和`read_sql_query`方法的便捷封装，它会根据第一个参数执行正确的操作。

将`DataFrame`写入 SQL 数据库非常简单。使用我们刚刚创建的引擎，我们可以将获奖者表的副本添加到我们的 Sqlite 数据库中：

```python
# 将 DataFrame df 保存到 nobel_winners SQL 表
df.to_sql('winners_copy', engine, if_exists='replace')
```

如果遇到由于数据包大小限制导致的错误，`chunksize`参数可以设置每次写入的行数。

```python
# 每次写入 500 行
df.to_sql('winners_copy', engine, chunksize=500)
```

Pandas 会做出明智的处理，尝试将你的数据映射到合适的 SQL 类型，并推断对象的数据类型。如果需要，可以在加载调用中覆盖默认类型：

```python
from sqlalchemy.types import String
df.to_sql('winners_copy', engine, dtype={'year': String}) 
```

![1](img/#ch08.xhtml_co_introduction_to_pandas_CO8-1)

覆盖 Pandas 的推断，并将 year 指定为`String`列。

关于 Pandas-SQL 交互的更多细节可以在[Pandas 文档](https://pandas.pydata.org/pandas-docs/dev/user_guide/io.xhtml#sql-queries)中找到。

## MongoDB

对于数据可视化工作，像 MongoDB 这样的基于文档的 NoSQL 数据库的便利性有很多优势。就 MongoDB 而言，情况甚至更好，因为它使用 JSON 的二进制形式作为其数据存储——即 BSON，二进制 JSON 的缩写。由于 JSON 是我们选择的数据粘合剂，它将我们的网络数据可视化与其后端服务器连接起来，因此有充分的理由考虑将你的数据集存储在 Mongo 中。它也能很好地与 Pandas 配合使用。

正如我们所看到的，Pandas `DataFrame`可以很好地与 JSON 格式相互转换，因此将 Mongo 文档集合加载到 Pandas `DataFrame`中是一件相当容易的事情：

```python
import pandas as pd
from pymongo import MongoClient

client = MongoClient() 

db = client.nobel_prize 
cursor = db.winners.find() 
df = pd.DataFrame(list(cursor)) 
df 
# _
```

![1](img/#ch08.xhtml_co_introduction_to_pandas_CO9-1)

创建一个 Mongo 客户端，使用默认的主机和端口。

![2](img/#ch08.xhtml_co_introduction_to_pandas_CO9-2)

获取`nobel_prize`数据库。

![3](img/#ch08.xhtml_co_introduction_to_pandas_CO9-3)

查找`winner`集合中的所有文档。

![4](img/#ch08.xhtml_co_introduction_to_pandas_CO9-4)

将游标中的所有文档加载到一个列表中，并用于创建`DataFrame`。

![5](img/#ch08.xhtml_co_introduction_to_pandas_CO9-5)

此时*winners*集合是空的——让我们用一些 dataframe 数据填充它。

将`DataFrame`的记录插入 MongoDB 数据库同样容易。这里，我们使用在示例 3-5 中定义的`get_mongo_database`方法来获取我们的`nobel_prize`数据库，并将`DataFrame`保存到其`winners`集合中：

```python
db = get_mongo_database('nobel_prize')

records = df.to_dict('records') 
db[collection].insert_many(records) 
```

![1](img/#ch08.xhtml_co_introduction_to_pandas_CO10-1)

将`DataFrame`转换为`dict`，使用`records`参数将行转换为单个对象。

![2](img/#ch08.xhtml_co_introduction_to_pandas_CO10-2)

对于 PyMongo 版本 2，使用`insert`方法。

Pandas 没有与`to_csv`或`read_csv`相当的 MongoDB 便捷方法，但编写几个实用函数来在 MongoDB 和 dataframe 之间来回转换是相当容易的：

```python
def mongo_to_dataframe(db_name, collection, query={},\
                       host='localhost', port=27017,\
                       username=None, password=None,\
                        no_id=True):
    """ 从 mongodb 集合创建一个 dataframe """

    db = get_mongo_database(db_name, host, port, username,\
     password)
    cursor = db[collection].find(query)
    df =  pd.DataFrame(list(cursor))

    if no_id: 
        del df['_id']

    return df

def dataframe_to_mongo(df, db_name, collection,\
                       host='localhost', port=27017,\
                       username=None, password=None):
    """ 将 dataframe 保存到 mongodb 集合 """
    db = get_mongo_database(db_name, host, port, username,\
     password)

    records = df.to_dict('records')
    db[collection].insert_many(records)
```

![1](img/#ch08.xhtml_co_introduction_to_pandas_CO11-1)

Mongo 的`_id`字段将包含在`DataFrame`中。默认情况下，删除该列。

将 dataframe 的记录插入 Mongo 后，让我们确保它们已成功存储：

```python
db = get_mongo_database('nobel_prize')
list(db.winners.find()) 
[{'_id': ObjectId('62fcf2fb0e7fe50ac4393912'),
  'id': 1,
  'category': 'Physics',
  'name': 'Albert Einstein',
  'nationality': 'Swiss',
  'year': 1921,
  'gender': 'male'},
 {'_id': ObjectId('62fcf2fb0e7fe50ac4393913'),
  'id': 2,
  'category': 'Physics',
  'name': 'Paul Dirac',
  'nationality': 'British',
  'year': 1933,
  'gender': 'male'},
 {'_id': ObjectId('62fcf2fb0e7fe50ac4393914'),
  'id': 3,
  'category': 'Chemistry',
  'name': 'Marie Curie',
  'nationality': 'Polish',
  'year': 1911,
  'gender': 'female'}]
```

![1](img/#ch08.xhtml_co_introduction_to_pandas_CO12-1)

集合的`find`方法返回一个游标，我们将其转换为 Python 列表以查看内容。

创建`DataFrame`的另一种方法是从`Series`集合构建它们。让我们看看这个，借此机会更详细地探索`Series`。

## Series 转换为 DataFrames

Series 是 Pandas dataframes 的构建块。它们可以使用与 dataframe 镜像的方法独立操作，并且可以组合形成 dataframes，正如我们将在小节中看到的那样。

Pandas `Series`的关键思想是索引。这些索引充当包含在数据行中的异构数据的标签。当 Pandas 操作多个数据对象时，这些索引用于对齐字段。

`Series`可以通过三种方式之一创建。第一种是从 Python 列表或 NumPy 数组创建：

```python
s = pd.Series([1, 2, 3, 4]) # Series(np.arange(4))
Out:
0    1 # 索引，值
1    2
2    3
3    4
dtype: int64
```

请注意，我们的`Series`会自动创建整数索引。如果我们要向`DataFrame`（表）添加一行数据，我们希望通过传递整数列表或标签来指定列索引。

```python
s = pd.Series([1, 2, 3, 4], index=['a', 'b', 'c', 'd'])
s
Out:
a    1
b    2
c    3
d    4
dtype: int64
```

请注意，索引数组的长度应与数据数组的长度匹配。

我们可以使用 Python `dict`同时指定数据和索引：

```python
s = pd.Series({'a':1, 'b':2, 'c':3})
Out:
a    1
b    2
c    3
dtype: int64
```



如果我们传递一个索引数组与`dict`一起，Pandas 会做出明智的处理，将索引与数据数组匹配。任何不匹配的索引将被设置为`NaN`（非数字），任何不匹配的数据将被丢弃。请注意，当元素数量少于索引数量时，一个结果是该序列会被转换为`float64`类型。

```python
s = pd.Series({'a':1, 'b':2}, index=['a', 'b', 'c'])
Out:
a    1.0
b    2.0
c    NaN
dtype: float64

s = pd.Series({'a':1, 'b':2, 'c':3}, index=['a', 'b'])
Out:
a 1
b 2
dtype: int64
```

最后，我们可以传递一个单独的标量值作为`Series`的数据，前提是我们也指定了索引。然后，该标量值将应用于所有索引。

```python
pd.Series(9, {'a', 'b', 'c'})
Out:
a    9
b    9
c    9
dtype: int64
```

`Series`类似于 NumPy 数组（`ndarray`），这意味着它们可以传递给大多数 NumPy 函数：

```python
s = pd.Series([1, 2, 3, 4], ['a', 'b', 'c', 'd'])
np.sqrt(s)
Out:
a    1.000000
b    1.414214
c    1.732051
d    2.000000
dtype: float64
```

切片操作的工作方式与 Python 列表或`ndarray`相同，但请注意索引标签会被保留：

```python
s[1:3]
Out:
b  2
c  3
dtype: int64
```

与 NumPy 的数组不同，Pandas 的序列可以接受多种类型的数据。将两个序列相加展示了这一实用性：数字被相加，而字符串被连接：

```python
pd.Series([1, 2.1, 'foo']) + pd.Series([2, 3, 'bar'])
Out:
0         3 # 1 + 2
1       5.1 # 2.1 + 3
2    foobar # 字符串被正确连接
dtype: object
```

当你与 NumPy 生态系统交互、处理来自`DataFrame`的数据，或在 Pandas 的 Matplotlib 封装器之外创建可视化时，创建和操作单个`Series`的能力尤为重要。

由于`Series`是`DataFrame`的构建块，使用 Pandas 的`concat`方法可以轻松地将它们连接在一起创建`DataFrame`：

```python
names = pd.Series(['Albert Einstein', 'Marie Curie'],\
 name='name') 
categories = pd.Series(['Physics', 'Chemistry'],\
 name='category')

df = pd.concat([names, categories], axis=1) 

df.head()
Out:
               name    category
0   Albert Einstein     Physics
1       Marie Curie   Chemistry
```

![1](img/#ch08.xhtml_co_introduction_to_pandas_CO13-1)

我们使用`names`和`categories`序列为数据框提供数据和列名（序列的`name`属性）。

![2](img/#ch08.xhtml_co_introduction_to_pandas_CO13-2)

使用`axis`参数为`1`来连接两个`Series`，表示这些`Series`是列。

除了刚刚讨论的从文件和数据库创建`DataFrame`的多种方式外，你现在应该对将数据导入和导出`DataFrame`有了扎实的基础。

# 总结

本章为接下来的两章基于 Pandas 的内容奠定了基础。讨论了 Pandas 的核心概念——`DataFrame`、`Index`和`Series`——我们看到了为什么 Pandas 非常适合数据可视化者处理的现实世界数据类型，它通过允许存储异构数据并添加强大的索引系统，扩展了 NumPy 的`ndarray`。

掌握了 Pandas 的核心数据结构后，接下来的几章将向你展示如何使用它们来清理和处理你的诺贝尔奖获得者数据集，扩展你的 Pandas 工具包知识，并向你展示如何在数据可视化环境中应用它。

既然我们知道了如何将数据导入和导出`DataFrame`，是时候看看 Pandas 能用它做什么了。我们将首先了解如何给你的数据一个健康的证明，发现并修复诸如重复行、缺失字段和损坏数据等异常情况。

^(1) 典型电子表格中的列通常具有不同的数据类型（dtypes），如浮点数、日期时间、整数等。

^(2) 仅当列名是不含空格的字符串时。

^(3) 如果你遇到问题，可以尝试在[这里](http://jsonlint.com)使用数据子集以获得更好的反馈。

^(4) D3 还接受其他多种数据格式，例如层次结构（树类型）数据或节点与链接图格式。[这里](https://github.com/d3/d3-hierarchy#hierarchy)有一个用 JSON 指定的树层次结构示例。

^(5) 如果你想体验 CSV 或 JSON 解析器，我推荐使用这种方法。它比管理本地文件方便得多。

## 第 9 章 使用 Pandas 清理数据

前两章介绍了 Pandas 及其扩展的数值 Python 库 NumPy。掌握了基本的 Pandas 知识后，我们准备开始工具链的清理阶段，旨在发现并消除我们抓取数据集中的脏数据（参见第 6 章）。本章还将扩展你的 Pandas 知识，在实际工作环境中介绍新方法。

在第 8 章中，我们介绍了 Pandas 的核心组件：`DataFrame`，一个能够处理现实世界中多种不同数据类型的程序化电子表格，以及它的构建块`Series`，NumPy 同构`ndarray`的异构扩展。我们还介绍了如何从不同的数据存储（包括 JSON、CSV 文件、MongoDB 和 SQL 数据库）读取和写入数据。现在我们将开始展示 Pandas 如何用于清理脏数据。我将以我们脏乱的诺贝尔奖数据集为例，介绍数据清理的关键要素。

我会慢慢来，在实际工作环境中介绍关键的 Pandas 概念。让我们首先确立为什么清理数据是数据可视化者工作中如此重要的一部分。

### 关于脏数据的坦诚

我认为可以公平地说，大多数进入数据可视化领域的人低估了，而且往往是相当大程度地低估了，他们将要花费在试图让数据变得可呈现上的时间。事实是，获得干净的、可以愉快地转化为酷炫可视化的数据集，很可能要占用你一半以上的时间。野外的数据很少是纯净的，常常带有错误手动数据输入的粘性爪印，由于疏忽或解析错误和/或混合的日期时间格式而缺失整个字段。

为了本书，并提出一个真正有分量的挑战，我们的诺贝尔奖数据集是从维基百科抓取的，这是一个手动编辑的网站，指南相当非正式。从这个意义上说，数据必然是脏的——即使环境宽容得多，人类也会犯错。但即使是来自（例如）大型社交媒体网站官方 API 的数据，也常常是有缺陷的，存在缺失或不完整的字段、数据模式无数次变更留下的疤痕组织、故意错误输入等等。

因此，清理数据是数据可视化者工作的基本部分，它偷走了你本可以用来做更酷事情的时间——这是真正擅长它并释放出那些苦差事时间用于更有意义追求的绝佳理由。而擅长清理数据的很大一部分是选择正确的工具集，这就是 Pandas 的用武之地。它是处理甚至相当大数据集的好方法，^(1) 熟练掌握它可以为你节省大量时间。这就是本章的切入点。

回顾一下，使用 Python 的 Scrapy 库（参见第 6 章）从维基百科抓取诺贝尔数据，产生了一个 JSON 对象数组，形式如下：

```json
{
  "category": "Physics",
  "name": "Albert Einstein",
  "gender": "male",
  "place_of_birth": "Ulm ,  Baden-W\u00fcrttemberg ,
    German Empire",
  "date_of_death": "1955-04-18",
  ...
}
```

本章的任务是在下一章我们用 Pandas 探索它之前，将这个数组转化为尽可能干净的数据源。



脏数据有多种形式，最常见的有：

*   重复条目/行

*   缺失字段

*   行错位

*   字段损坏

*   列中混合数据类型

现在，我们将检查我们的诺贝尔奖数据是否存在这类异常。

首先，我们需要将 JSON 数据加载到 `DataFrame` 中，如前一章所示（参见 "创建和保存 DataFrame"）。我们可以直接打开 JSON 数据文件：

```python
import pandas as pd

df = pd.read_json(open('data/nobel_winners_dirty.json'))
```

现在我们已经将抓取的脏数据放入了 `DataFrame`，让我们对数据有一个大致的了解。

# 检查数据

Pandas `DataFrame` 提供了许多方法和属性，可以快速概览其中包含的数据。最通用的是 `info`，它按列给出了数据条目数量的清晰摘要：

```python
df.info()
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 1052 entries, 0 to 1051
Data columns (total 12 columns):
 #   Column          Non-Null Count  Dtype
---  ------          --------------  -----
 0   born_in         1052 non-null   object
 1   category        1052 non-null   object
 2   country         1052 non-null   object
 3   date_of_birth   1044 non-null   object
 4   date_of_death   1044 non-null   object
 5   gender          1040 non-null   object
 6   link            1052 non-null   object
 7   name            1052 non-null   object
 8   place_of_birth  1044 non-null   object
 9   place_of_death  1044 non-null   object
 10  text            1052 non-null   object
 11  year            1052 non-null   int64
dtypes: int64(1), object(11)
memory usage: 98.8+ KB
```

你可以看到一些字段缺少条目。例如，尽管我们的 `DataFrame` 有 1,052 行，但只有 1,040 个性别属性。还要注意方便的 `memory_usage`——Pandas `DataFrame` 存储在 RAM 中，因此随着数据集大小的增加，这个数字很好地指示了我们距离机器特定内存限制还有多远。

`DataFrame` 的 `describe` 方法提供了相关列的便捷统计摘要。

```python
df.describe()
Out:
              year
count  1052.000000
mean   1968.729087
std      33.155829
min    1809.000000
25%    1947.000000
50%    1975.000000
75%    1996.000000
max    2014.000000
```

如你所见，默认情况下只描述数值列。我们已经可以看到数据中的一个错误，最小年份是 1809，而第一个诺贝尔奖是在 1901 年颁发的，这是不可能的。

`describe` 接受一个 `include` 参数，允许我们指定要评估的列数据类型（`dtype`）。除了年份，我们诺贝尔奖数据集中的列都是对象，这是 Pandas 默认的通用 `dtype`，能够表示任何数字、字符串、日期时间等。示例 9-1 展示了如何获取它们的统计信息。

##### 示例 9-1\. 描述 DataFrame

```python
In [140]: df.describe(include=['object']) 
Out[140]:
       born_in  category date_of_birth date_of_death gender  \
count     1052      1052          1044          1044   1040
unique      40         7           853           563      2
top             Physio..    9 May 1947                 male
freq       910       250             4           362    983

                              link             name  \
count                         1052             1052
unique                         893              998
top     http://eg/wiki/...                     Daniel Kahneman
freq                             4                2

          country place_of_birth place_of_death  \
count            1052           1044           1044
unique             59            735            410
top     United States
freq              350             29            409
...
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO1-1)

`include` 参数是一个列 `dtype` 的列表（或单个项目），用于汇总。

从 示例 9-1 的输出中可以收集到相当多的有用信息，例如有 59 个不同的国籍，其中美国以 350 人成为最大的群体。

一个有趣的细节是，在 1,044 个记录的出生日期中，只有 853 个是唯一的，这可能意味着很多事情。可能有些吉祥的日子有不止一位获奖者出生，或者，戴上我们的数据清洗帽子，更有可能是存在一些重复的获奖者，或者一些日期是错误的，或者只记录了年份。重复获奖者的假设通过观察得到证实：在 1,052 个姓名计数中，只有 998 个是唯一的。虽然有少数多次获奖者，但不足以解释 54 个重复项。

`DataFrame` 的 `head` 和 `tail` 方法提供了另一种快速了解数据的简便方法。默认情况下，它们显示前五行或后五行，但我们可以通过传递一个整数作为第一个参数来设置该数字。示例 9-2 展示了在我们的诺贝尔 `DataFrame` 上使用 `head` 的结果。

##### 示例 9-2\. 采样 DataFrame 的前五行

```python
df.head()
Out:
                  born_in                category   date_of_bi..
0                          Physiology or Medicine  8 October 1..
1  Bosnia and Herzegovina              Literature  9 October 1..
2  Bosnia and Herzegovina               Chemistry   July 23, 1..
3                                           Peace             ..
4                                           Peace    26 July 1..

    date_of_death gender                                      ..
0   24 March 2002   male   http://en.wikipedia.org/wiki/C%C3%A..
1   13 March 1975   male            http://en.wikipedia.org/wi..
2      1998-01-07   male       http://en.wikipedia.org/wiki/Vl..
3             NaN   None  http://en.wikipedia.org/wiki/Institu..
4  6 October 1912   male  http://en.wikipedia.org/wiki/Auguste..

                              name country  \
0                   César Milstein   Argentina
1                     Ivo Andric *               
2                Vladimir Prelog *
3  Institut de Droit International     Belgium
4                Auguste Beernaert     Belgium
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO2-1)

这些行在 `born_in` 字段中有条目，并且它们的名称旁边有一个星号。

![2](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO2-2)

`date_of_death` 字段的时间格式与其他行不同。

示例 9-2 中的前五位获奖者展示了一些有用的信息。首先，我们看到第 1 行和第 2 行的名称标有星号，并且在 `born_in` 字段中有条目 ![1](img/1.png)。其次，请注意第 2 行的 `date_of_death` 时间格式与其他行不同，并且 `date_of_birth` 字段中同时存在月-日和日-月的时间格式 ![2](img/2.png)。这种不一致性是人工编辑数据的长期问题，尤其是日期和时间。我们稍后将看到如何用 Pandas 修复它。

示例 9-1 显示 `born_in` 字段的对象计数为 1,052，表示没有空字段，但 `head` 显示只有第 1 行和第 2 行有内容。这表明缺失的字段是空字符串或空格，这两者在 Pandas 中都算作数据。让我们将它们更改为不计入统计的 `NaN`，这将使数字更有意义。但首先，我们需要一点 Pandas 数据选择的入门知识。

# 索引和 Pandas 数据选择

在开始清理数据之前，让我们以诺贝尔奖数据集为例，快速回顾一下基本的 Pandas 数据选择。



Pandas 通过行和列进行索引。通常列索引由数据文件、SQL 表等指定，但正如上一章所示，我们可以在创建 `DataFrame` 时通过 `names` 参数传递列名列表来设置或覆盖这些索引。列索引可作为 `DataFrame` 的属性访问：

```
# 我们诺贝尔数据集的列
df.columns
Out: Index(['born_in', 'category', 'date_of_birth',
...
        'place_of_death', 'text', 'year'], dtype='object')
```

默认情况下，Pandas 为行指定从零开始的整数索引，但我们可以通过在创建 `DataFrame` 时传递 `index` 参数中的列表，或之后直接设置 `index` 属性来覆盖此设置。更常见的是，我们希望使用 `DataFrame` 的一个或多个^(2)列作为索引。我们可以使用 `set_index` 方法来实现这一点。如果想返回默认索引，可以使用 `reset_index` 方法，如示例 9-3 所示。

### 示例 9-3. 设置 DataFrame 的索引

```
# 将 name 字段设置为索引
df = df.set_index('name') 
df.head(2)
Out:
                               born_in                category  \
name 
César Milstein                          Physiology or Medicine
Ivo Andric *    Bosnia and Herzegovina              Literature
...

df.reset_index(inplace=True) 

df.head(2)
Out:
             name                 born_in                category  \
0  César Milstein                          Physiology or Medicine  
1    Ivo Andric *  Bosnia and Herzegovina              Literature
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO3-1)

将框架的索引设置为其 name 列。将结果赋回给 `df`。

![2](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO3-2)

现在行按 name 索引。

![3](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO3-3)

将索引重置为整数。注意这次我们是原地修改。

![4](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO3-4)

索引现在按整数位置排列。

#### 注意

有两种方法可以更改 Pandas `DataFrame` 或 `Series`：原地修改数据或分配副本。不能保证原地修改更快，而且方法链要求操作返回一个更改后的对象。通常，我使用 `df = df.foo(…)` 形式，但大多数修改方法都有一个 `inplace` 参数 `df.foo(…, inplace=True)`。

既然我们理解了行-列索引系统，让我们开始选择 `DataFrame` 的切片。

我们可以通过点表示法（名称中无空格或特殊字符）或方括号表示法选择 `DataFrame` 的一列。让我们看看那个 `born_in` 列：

```
bi_col = df.born_in # 或 bi = df['born_in']
bi_col
Out:
0
1     Bosnia and Herzegovina
2     Bosnia and Herzegovina
3
...
1051
Name: born_in, Length: 1052, dtype: object

type(bi_col)
Out: pandas.core.series.Series
```

注意列选择返回一个 Pandas `Series`，并保留了 `DataFrame` 的索引。

`DataFrame` 和 `Series` 共享相同的行/成员访问方法。`iloc` 按整数位置选择，`loc` 按标签选择。让我们使用 `iloc` 获取 `DataFrame` 的第一行：

```
# 访问第一行
df.iloc[0]
Out:
name                                 César Milstein
born_in
category                             Physiology or Medicine
...

# 将索引设置为 'name' 并按 name 标签访问
df.set_index('name', inplace=True)
df.loc['Albert Einstein']
Out:
                 born_in category      country  ...
name
Albert Einstein           Physics  Switzerland  ...
Albert Einstein           Physics      Germany  ...
...
```

## 选择多行

标准的 Python 数组切片可用于 `DataFrame` 以选择多行：

```
# 选择前 10 行
df[0:10]
Out:
                  born_in                category   date_of_b..
0                          Physiology or Medicine  8 October ..
1  Bosnia and Herzegovina              Literature  9 October ..
...
9                                           Peace      1910-0..
# 选择最后四行
df[-4:]
Out:
     born_in                category      date_of_birth date_..
1048                           Peace   November 1, 1878   May..
1049          Physiology or Medicine         1887-04-10    19..
1050                       Chemistry           1906-9-6     1..
1051                           Peace  November 26, 1931      ..
```

基于条件表达式（例如，列 `value` 的值是否大于 `x`）选择多行的标准方法是创建一个布尔掩码并在选择器中使用它。让我们找出 2000 年之后的所有诺贝尔奖获得者。首先，我们通过对每一行执行布尔表达式来创建掩码：

```
mask = df.year > 2000 
mask
Out:
0     False
1     False
...
13     True
...
1047     True
1048    False
...
Name: year, Length: 1052, dtype: bool
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO4-1)

对于所有 `year` 字段大于 2000 的行，结果为 `True`。

生成的布尔掩码与我们的 `DataFrame` 共享索引，可用于选择所有 `True` 行：

```
mask = df.year > 2000
winners_since_2000 = df[mask] 
winners_since_2000.count()
Out:
...
year              202 # 2000 年以来的获奖者数量
dtype: int64

winners_since_2000.head()
Out:
...
                                               text  year
13                 François Englert , Physics, 2013  2013
32      Christopher A. Pissarides , Economics, 2010  2010
66                         Kofi Annan , Peace, 2001  2001
87               Riccardo Giacconi *, Physics, 2002  2002
88   Mario Capecchi *, Physiology or Medicine, 2007  2007
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO5-1)

这将返回一个 `DataFrame`，其中仅包含布尔 `mask` 数组为 `True` 的行。

布尔掩码是一种非常强大的技术，能够选择你需要的任何数据子集。我建议设定几个目标来练习构建正确的布尔表达式。通常，我们省略中间掩码的创建：

```
winners_since_2000 = df[df.year > 2000]
```

既然我们可以通过切片或使用布尔掩码选择单行和多行，在接下来的几节中，我们将看到如何更改我们的 `DataFrame`，并在过程中清除脏数据。

# 清理数据

既然我们知道如何访问数据，让我们看看如何改进它，从我们在示例 9-2 中看到的看似空的 `born_in` 字段开始。如果我们查看 `born_in` 列的计数，它没有显示任何缺失行，如果有任何字段缺失或为 `NaN`（非数字），它就会显示：

```
In [0]: df.born_in.describe()
Out[0]:
count     1052
unique      40
top
freq       910
Name: born_in, dtype: object
```

## 查找混合类型

注意，Pandas 使用 `dtype` 对象存储所有类似字符串的数据。粗略检查表明该列是空字符串和国家名称字符串的混合。我们可以通过使用 `apply` 方法将 Python [`type`](https://docs.python.org/2/library/functions.xhtml#type) 函数映射到所有成员，然后按类型对生成的列成员列表进行集合操作，来快速检查所有列成员是否为字符串：

```
In [1]: set(df.born_in.apply(type))
Out[1]: {str}
```

这表明 `born_in` 列的所有成员都是 `str` 类型的字符串。现在让我们将任何空字符串替换为空字段。

## 替换字符串

我们希望将这些空字符串替换为 `NaN`，以防止它们被计数。^(3) Pandas 的 `replace` 方法专为此目的而设计，可以应用于整个 `DataFrame` 或单个 `Series`：



## 清洗数据

### 替换空字符串

```python
import numpy as np

bi_col.replace('', np.nan, inplace=True)
bi_col
Out:
0                        NaN 
1     Bosnia and Herzegovina
2     Bosnia and Herzegovina
3                        NaN
...

bi_col.count()
Out: 142 
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO6-1)

我们的空字符串`''`已被替换为 NumPy 的`NaN`。

![2](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO6-2)

与空字符串不同，`NaN`字段不被计入统计。

在将空字符串替换为`NaN`后，我们得到了`born_in`字段的真实计数 142。

让我们将`DataFrame`中的所有空字符串替换为不计入统计的`NaN`：

```python
df.replace('', np.nan, inplace=True)
```

Pandas 允许对列中的字符串（和其他对象）进行复杂的替换（例如，允许你使用[正则表达式或 regexes](https://en.wikipedia.org/wiki/Regular_expression)，它们应用于整个`Series`，通常是`DataFrame`的列）。让我们看一个小例子，使用我们诺贝尔奖`DataFrame`中带星号标记的名字。

示例 9-2 显示，我们的一些诺贝尔奖得主名字用星号标记，表示这些获奖者是按出生国而非获奖时所在国记录的：

```python
df.head()
Out:
...
                              name country  \
0                   César Milstein   Argentina
1                     Ivo Andric *
2                Vladimir Prelog *
3  Institut de Droit International     Belgium
4                Auguste Beernaert     Belgium
```

让我们设定一个任务：通过移除星号并去除任何剩余的空白来清理这些名字。

Pandas `Series`有一个方便的`str`成员，它提供了许多有用的字符串方法来操作数组。让我们用它来检查有多少带星号的名字：

```python
df[df.name.str.contains(r'\*')]['name'] 
Out:
1              Ivo Andric *
2         Vladimir Prelog *
...
1041       John Warcup Cornforth *
1046      Elizabeth H. Blackburn *
Name: name, Length: 142, dtype: object 
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO7-1)

我们在`name`列上使用`str`的`contains`方法。注意，我们必须转义星号（`'\*'`），因为这是一个正则表达式字符串。然后，布尔掩码被应用于我们的诺贝尔奖`DataFrame`，并列出了结果名称。

![2](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO7-2)

我们 1,052 行中有 142 行包含`*`。

为了清理名字，让我们将星号替换为空字符串，并从结果名称中去除任何空白：

```python
df.name = df.name.str.replace('*', '', regex=True) 
# 从名字中去除空白
df.name = df.name.str.strip()
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO8-1)

移除名字字段中的所有星号并将结果返回给`DataFrame`。注意，我们必须显式地将`regex`标志设置为`True`。

快速检查显示名字现在是干净的：

```python
df[df.name.str.contains('\*')]
Out:
Empty DataFrame
```

Pandas `Series`拥有数量惊人的字符串处理函数，使你能够搜索和调整字符串列。你可以在[API 文档](https://pandas.pydata.org/pandas-docs/stable/user_guide/text.xhtml#string-methods)中找到这些函数的完整列表。

## 移除行

回顾一下，142 个具有`born_in`字段的获奖者是重复的，他们在维基百科中既有出生国条目，也有获奖时所在国条目。虽然前者可以构成一个有趣可视化的基础，^(4) 但为了我们的可视化，我们希望每个奖项只代表一次，因此需要从`DataFrame`中移除这些行。

我们想创建一个新的`DataFrame`，只使用那些`born_in`字段为`NaN`的行。你可能天真地认为，将`born_in`字段与`NaN`进行比较的条件表达式在这里会起作用，但根据定义，^(5) `NaN`的布尔比较总是返回`False`：

```python
np.nan == np.nan
Out: False
```

因此，Pandas 提供了专门的`isnull`方法来检查不计入统计（空值）的字段：

```python
df = df[df.born_in.isnull()] 
df.count()
Out:
born_in             0 # 所有条目现在都为空
category          910
...
dtype: int64
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO9-1)

`isnull`生成一个布尔掩码，对于所有`born_in`字段为空的行，其值为`True`。

`born_in`列不再有用，所以让我们现在移除它：^(6)

```python
df = df.drop('born_in', axis=1) 
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO10-1)

`drop`接受一个标签或索引（或其列表）作为第一个参数，以及一个`axis`参数来指示行（`0`，默认值）或列（`1`）索引。

## 查找重复项

现在，快速的互联网搜索显示，截至 2015 年，有 889 人和组织获得了诺贝尔奖。在剩余的 910 行中，我们仍然有一些重复项或异常需要处理。

Pandas 有一个方便的`duplicated`方法用于查找匹配的行。它按列名或列名列表进行匹配。让我们按名字获取所有重复项的列表：

```python
dupes_by_name = df[df.duplicated('name')] 
dupes_by_name.count()
Out:
...
year              46
dtype: int64
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO11-1)

`duplicated`返回一个布尔数组，对于任何具有相同`name`字段的行的第一次出现，其值为`True`。

现在，有少数人多次获得诺贝尔奖，但不是 46 次，这意味着有 40 多位获奖者是重复的。鉴于我们抓取的维基百科页面按国家列出了获奖者，最可能的情况是获奖者被多个国家“认领”。

让我们看看一些在诺贝尔奖`DataFrame`中按名字查找重复项的方法。其中一些方法效率相当低，但这是演示几个 Pandas 函数的好方法。

默认情况下，`duplicated`指示（布尔`True`）第一次出现之后的所有重复项，但将`keep`选项设置为*`last`*会将重复行的第一次出现设置为`True`。通过使用布尔*或*（|）组合这两个调用，我们可以获得完整的重复项列表。

```python
all_dupes = df[df.duplicated('name')\
               | df.duplicated('name', keep='last')]
all_dupes.count()
Out:
...
year              92
dtype: int64
```

我们也可以通过测试`DataFrame`的行是否在重复名字列表中来获取所有重复项。Pandas 有一个方便的`isin`方法用于此目的。

```python
all_dupes = df[df.name.isin(dupes_by_name.name)] 
all_dupes.count()
Out:
...
year              92
dtype: int64
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO12-1)

`dupes_by_name.name`是一个包含所有重复名字的列`Series`。

我们也可以使用 Pandas 强大的`groupby`方法来查找所有重复项，该方法按列或列列表对`DataFrame`的行进行分组。它返回一个键值对列表，其中列值作为键，行列表作为值：

```python
for name, rows in df.groupby('name'): 
    print('name: %s, number of rows: %d'%(name, len(rows)))

name: A. Michael Spence, number of rows: 1
name: Aage Bohr, number of rows: 1
name: Aaron Ciechanover, number of rows: 1
...
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO13-1)

`groupby`返回一个（组名，组）元组的迭代器。

为了获取所有重复行，我们只需要检查键返回的行列表的长度。任何大于一的长度都表示名字重复。这里我们使用 Pandas 的`concat`方法，它接受一个行列表的列表，并创建一个包含所有重复行的`DataFrame`。使用 Python 列表构造函数来过滤具有多于一行的组：



```
pd.concat([g for _,g in df.groupby('name')\ 
                     if len(g) > 1])['name']

Out:
121           Aaron Klug
131           Aaron Klug
615      Albert Einstein
844      Albert Einstein
...
489      Yoichiro Nambu
773      Yoichiro Nambu
Name: name, Length: 92, dtype: object
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO14-1)

通过筛选`name`行组中包含多行（即重复姓名）的组，创建一个 Python 列表。

# 达成同一目标的不同路径

对于像 Pandas 这样的大型库，通常有多种方法可以实现相同的功能。对于像我们诺贝尔奖得主这样的小型数据集，任何一种方法都可以，但对于大型数据集，可能会有显著的性能影响。仅仅因为 Pandas 会执行你要求的操作，并不意味着它一定是高效的。由于幕后进行了大量复杂的数据操作，最好保持灵活性，并对低效的方法保持警惕。

## 数据排序

现在我们有了包含所有按姓名重复行的`all_dupes` `DataFrame`，让我们用它来演示 Pandas 的`sort`方法。

Pandas 为`DataFrame`和`Series`类提供了一个功能强大的`sort`方法，能够按多个列名进行排序。

```
df2 = pd.DataFrame(\
     {'name':['zak', 'alice', 'bob', 'mike', 'bob', 'bob'],\
      'score':[4, 3, 5, 2, 3, 7]})
df2.sort_values(['name', 'score'],\ 
        ascending=[1,0]) 

Out:
    name  score
1  alice      3
5    bob      7
2    bob      5
4    bob      3
3   mike      2
0    zak      4
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO15-1)

首先按`name`对`DataFrame`排序，然后在这些子组内按`score`排序。较旧的 Pandas 版本使用`sort`，现已弃用。

![2](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO15-2)

按字母升序对姓名排序；分数从高到低排序。

让我们按姓名对`all_dupes`的`DataFrame`进行排序，然后查看姓名、国家和年份列：

```
In [306]: all_dupes.sort_values('name')\
  [['name', 'country', 'year']]
Out[306]:
                          name         country  year
121                 Aaron Klug    South Africa  1982
131                 Aaron Klug  United Kingdom  1982
844            Albert Einstein         Germany  1921
615            Albert Einstein     Switzerland  1921
...
910                Marie Curie          France  1903
919                Marie Curie          France  1911
706     Marie Skłodowska-Curie          Poland  1903
709     Marie Skłodowska-Curie          Poland  1911
...
650              Ragnar Granit          Sweden  1967
960              Ragnar Granit         Finland  1809
...
396              Sidney Altman   United States  1990
995              Sidney Altman          Canada  1989
...
[92 rows x 3 columns]
```

此输出显示，正如预期的那样，一些获奖者因同一年份但不同国家而被重复记录。它还揭示了一些其他异常情况。尽管玛丽·居里确实两次获得诺贝尔奖，但这里她同时被列为法国和波兰国籍。^(7) 最公平的做法是在波兰和法国之间分配荣誉，同时确定使用单一的复合姓氏。我们还发现了第 960 行的异常年份 1809。西德尼·奥尔特曼不仅被重复记录，而且被错误地标注为 1990 年。

## 移除重复项

让我们着手移除刚刚识别出的重复项，并开始编写一个小型的清洗函数。

### 提示

如果你知道数据集是稳定的，并且不打算再次运行任何清洗脚本，那么通过数字索引修改行是可以的。但是，如果像我们抓取的诺贝尔奖数据这种情况，你可能希望在更新的数据集上运行相同的清洗脚本，那么使用稳定的标识符（即，抓取姓名为 Marie Curie 且年份为 1911 的行，而不是索引 919）要好得多。

修改特定行的国家的一种更稳健的方法是使用稳定的列值来选择行，而不是其索引。这意味着如果索引值发生变化，清洗脚本仍然应该有效。因此，要将玛丽·居里 1911 年奖项的国家更改为法国，我们可以使用带有`loc`方法的布尔掩码来选择一行，然后将其国家列设置为法国。请注意，我们指定了波兰语ł的 Unicode。

```
df.loc[(df.name == 'Marie Sk\u0142odowska-Curie') &\
      (df.year == 1911), 'country'] = 'France'
```

除了更改玛丽·居里的国家，我们还想根据列值从`DataFrame`中移除或删除一些行。我们可以通过两种方式来完成：首先使用`DataFrame`的`drop`方法，该方法接受一个索引标签列表；或者创建一个新的`DataFrame`，使用布尔掩码过滤掉我们想要删除的行。如果我们使用`drop`，可以使用`inplace`参数来修改现有的`DataFrame`。

在下面的代码中，我们通过创建一个包含我们想要的单行（记住，索引标签被保留）的`DataFrame`，并将该索引传递给`drop`方法以及就地修改`DataFrame`，来删除重复的西德尼·奥尔特曼行：

```
df.drop(df[(df.name == 'Sidney Altman') &\
 (df.year == 1990)].index,
    inplace=True)
```

另一种移除行的方法是使用相同的布尔掩码加上逻辑非（~）来创建一个新的`DataFrame`，其中包含除我们选择的行之外的所有行：

```
df = df[~((df.name == 'Sidney Altman') & (df.year == 1990))]
```

让我们将此更改和所有当前修改添加到一个`clean_data`方法中：

```
def clean_data(df):
    df = df.replace('', np.nan)
    df = df[df.born_in.isnull()]
    df = df.drop('born_in', axis=1)
    df.drop(df[df.year == 1809].index, inplace=True)
    df = df[~(df.name == 'Marie Curie')]
    df.loc[(df.name == 'Marie Sk\u0142odowska-Curie') &\
           (df.year == 1911), 'country'] = 'France'
    df = df[~((df.name == 'Sidney Altman') &\
     (df.year == 1990))]
    return df
```

我们现在混合了有效的重复项（那些少数多次获得诺贝尔奖的获奖者）和具有双重国籍的获奖者。出于我们的可视化目的，我们希望每个奖项只计一次，因此必须丢弃一半的双重国籍奖项。最简单的方法是使用`duplicated`方法，但由于我们是按国家字母顺序收集获奖者，这将有利于那些首字母在字母表中靠前的国籍。在没有进行大量研究和讨论的情况下，最公平的方法似乎是随机选择一个并丢弃它。有多种方法可以做到这一点，但最简单的是在使用`drop_duplicates`（一个 Pandas 方法，用于删除在第一次出现之后的所有重复行，或者在`take_last`参数设置为`True`时，删除在最后一次出现之前的所有行）之前随机化行的顺序。

NumPy 在其`random`模块中有许多非常有用的方法，其中`permutation`非常适合随机化行索引。此方法接受一个值数组（或 Pandas 索引）并对其进行洗牌。然后我们可以使用`DataFrame`的`reindex`方法来应用洗牌结果。请注意，我们删除了那些共享姓名和年份的行，这将保留那些奖项年份不同的合法双重获奖者。

```
df = df.reindex(np.random.permutation(df.index)) 
df = df.drop_duplicates(['name', 'year'])        
df = df.sort_index()                             
df.count()
Out:
...
year              865
dtype: int64
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO17-1)

创建`df`索引的洗牌版本，并用它重新索引`df`。

![2](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO17-2)

删除所有共享姓名和年份的重复项。

![3](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO17-3)

将索引恢复为按整数位置排序。

如果我们的数据整理成功，我们应该只剩下有效的重复项，即那些备受推崇的双重奖项获奖者。让我们列出剩余的重复项进行检查：



```
In : df[df.duplicated('name') |
             df.duplicated('name', keep='last')]\ 
             .sort_values(by='name')\
             [['name', 'country', 'year', 'category']]
Out:
                       name     country  year   category
548        Frederick Sanger  United Kingdom  1958  Chemistry
580        Frederick Sanger  United Kingdom  1980  Chemistry
292            John Bardeen   United States  1956    Physics
326            John Bardeen   United States  1972    Physics
285        Linus C. Pauling   United States  1954  Chemistry
309        Linus C. Pauling   United States  1962      Peace
706  Marie Skłodowska-Curie          Poland  1903    Physics
709  Marie Skłodowska-Curie          France  1911  Chemistry
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO18-1)

我们将第一条和最后一条重复记录合并，以获取所有重复项。如果使用的是旧版 Pandas，你可能需要使用参数 `take_last=True`。

快速的网络搜索表明，我们找到了正确的四位双重奖项获得者。

假设我们已经捕获了不需要的重复项，^(10) 让我们继续处理数据的其他“脏”方面。

## 处理缺失字段

让我们通过统计 `DataFrame` 来看看在 *null* 字段方面的情况：

```
df.count()
Out:
category          864 
country           865
date_of_birth     857
date_of_death     566
gender            857 
link              865
name              865
place_of_birth    831
place_of_death    524
text              865
year              865
dtype: int64
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO19-1)

一个缺失的类别字段。

![2](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO19-2)

八个缺失的性别字段。

我们似乎缺少一个 `category` 字段，这表明存在数据录入错误。如果你还记得，我们在抓取诺贝尔奖数据时，曾将类别与一个有效列表进行核对（参见 示例 6-3）。其中一个似乎未能通过此检查。让我们找出是哪一个，通过抓取类别字段为空的行并显示其 `name` 和 `text` 列：

```
df[df.category.isnull()][['name', 'text']]
Out:
              name                            text
922  Alexis Carrel  Alexis Carrel , Medicine, 1912
```

我们为获奖者保存了原始的链接文本，如你所见，`Alexis Carrel` 被列为获得 `Medicine` 诺贝尔奖，而它应该是 `Physiology or Medicine`。让我们现在纠正这一点：

```
...
df.loc[df.name == 'Alexis Carrel', 'category'] =\
 'Physiology or Medicine'
```

我们还缺少八位获奖者的 `gender` 信息。让我们列出他们：

```
df[df.gender.isnull()]['name']
Out:
3                         Institut de Droit International
156                               Friends Service Council
267     American Friends Service Committee  (The Quakers)
574                                 Amnesty International
650                                         Ragnar Granit
947                              Médecins Sans Frontières
1000     Pugwash Conferences on Science and World Affairs
1033                   International Atomic Energy Agency
Name: name, dtype: object
```

除了 `Ragnar Granit`，所有这些都是无性别的（缺少人员数据）机构。我们可视化的重点是个人获奖者，因此我们将移除这些机构，同时确定 `Ragnar Granit` 的性别^(11)：

```
...
def clean_data(df):
...
    df.loc[df.name == 'Ragnar Granit', 'gender'] = 'male'
    df = df[df.gender.notnull()] # 移除无性别条目
```

让我们通过对 `DataFrame` 再次计数来看看这些更改的结果：

```
df.count()
Out:
category          858
date_of_birth     857 # 缺失字段
...
year              858
dtype: int64
```

移除所有机构后，所有条目应至少有一个出生日期。让我们找到缺失的条目并修复它：

```
df[df.date_of_birth.isnull()]['name']
Out:
782    Hiroshi Amano
Name: name, dtype: object
```

可能是因为 `Hiroshi Amano` 是一位非常近期（2014 年）的获奖者，他的出生日期无法被抓取。快速的网络搜索确定了 `Amano` 的出生日期，我们手动将其添加到 `DataFrame`：

```
...
    df.loc[df.name == 'Hiroshi Amano', 'date_of_birth'] =\
    '11 September 1960'
```

我们现在有 858 位个人获奖者。让我们进行最终计数，看看当前情况：

```
df.count()
Out:
category          858
country           858
date_of_birth     858
date_of_death     566
gender            858
link              858
name              858
place_of_birth    831
place_of_death    524
text              858
year              858
dtype: int64
```

关键字段 `category`、`date_of_birth`、`gender`、`country` 和 `year` 都已填充，其余统计数据也有大量数据。总而言之，有足够的干净数据来构成丰富可视化的基础。

现在，让我们通过使时间字段更易用来进行最后的润色。

## 处理时间和日期

目前，`date_of_birth` 和 `date_of_death` 字段由字符串表示。正如我们所看到的，维基百科非正式的编辑指南导致了多种不同的时间格式。我们原始的 `DataFrame` 在前 10 个条目中显示了令人印象深刻的格式多样性：

```
df[['name', 'date_of_birth']]
Out[14]:
                       name      date_of_birth
4         Auguste Beernaert       26 July 1829
                                        ...
8         Corneille Heymans      28 March 1892
...                     ...                ...
1047       Brian P. Schmidt  February 24, 1967
1048  Carlos Saavedra Lamas   November 1, 1878
1049       Bernardo Houssay         1887-04-10
1050   Luis Federico Leloir           1906-9-6
1051  Adolfo Pérez Esquivel  November 26, 1931

[858 rows x 2 columns]
```

为了比较日期字段（例如，从 *出生日期* 中减去获奖 *年份* 以得出获奖者的年龄），我们需要将它们转换为允许此类操作的格式。毫不奇怪，Pandas 擅长解析混乱的日期和时间，默认将其转换为 NumPy `datetime64` 对象，该对象具有大量有用的方法和运算符。

要将时间列转换为 `datetime64`，我们使用 Pandas 的 `to_datetime` 方法：

```
pd.to_datetime(df.date_of_birth, errors='raise') 
Out:
4      1829-07-26
5      1862-08-29
         ...
1050   1906-09-06
1051   1931-11-26
Name: date_of_birth, Length: 858, dtype: datetime64[ns]
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO20-1)

`errors` 的默认值是 `ignore`，但我们希望标记错误。

默认情况下，`to_datetime` 会忽略错误，但在这里我们想知道 Pandas 是否无法解析 `date_of_birth`，以便我们有机会手动修复它。值得庆幸的是，转换没有错误地通过了。

在继续之前，让我们修复我们 dataframe 的 `date_of_birth` 列：

```
In: df.date_of_birth = pd.to_datetime(df.date_of_birth, errors='coerce')
```

对 `date_of_death` 字段运行 `to_datetime` 会引发一个 `ValueError`，而且这个错误信息没有帮助，没有指出触发它的条目。

```
In [143]: pd.to_datetime(df.date_of_death, errors='raise')
--------------------------------------------------------------
ValueError                   Traceback (most recent call last)
...
    301     if arg is None:

ValueError: month must be in 1..12
```

一个简单的方法来查找错误日期是遍历我们的数据行，并捕获和显示任何错误。Pandas 有一个方便的 `iterrows` 方法，它提供了一个行迭代器。结合 Python 的 `try-except` 块，这成功地找到了我们有问题的日期字段。

```
for i,row in df.iterrows():
    try:
        pd.to_datetime(row.date_of_death, errors='raise') 
    except:
        print(f"{row.date_of_death.ljust(30)}({row['name']}, {i})") 
```




![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO21-1)

对每一行运行 `to_datetime` 并捕获任何错误。

![2](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO21-2)

我们将死亡日期在宽度为 30 的文本列中左对齐，以使输出更易于阅读。Pandas 行有一个遮罩 `Name` 属性，因此我们使用字符串键访问 `[`*`name`*`]`。

这列出了有问题的行：

```
1968-23-07              (Henry Hallett Dale, 150)
May 30, 2011 (aged 89)  (Rosalyn Yalow, 349)
living                  (David Trimble, 581)
Diederik Korteweg       (Johannes Diderik van der Waals, 746)
living                  (Shirin Ebadi, 809)
living                  (Rigoberta Menchú, 833)
1 February 1976, age 74 (Werner Karl Heisenberg, 858)
```

这很好地展示了协作编辑中会出现的那种数据错误。

尽管最后一种方法有效，但每当你发现自己正在遍历 Pandas `DataFrame` 的行时，你应该停下来思考一下，尝试找到一种更好的方法，一种利用多行数组处理的方法，这是 Pandas 效率的一个基本方面。

一种更好的查找错误日期的方法利用了 Pandas 的 `to_datetime` 方法有一个 `coerce` 参数这一事实，如果该参数为 `True`，则会将任何日期异常转换为 `NaT`（非时间），这是 `NaN` 的时间等价物。然后，我们可以基于 `NaT` 日期行从结果 `DataFrame` 创建一个布尔掩码，生成 图 9-1。

```
with_death_dates = df[df.date_of_death.notnull()] 
bad_dates = pd.isnull(pd.to_datetime(\
            with_death_dates.date_of_death, errors='coerce')) 
with_death_dates[bad_dates][['category', 'date_of_death',\
'name']]
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO22-1)

获取所有日期字段非空的行。

![2](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO22-2)

通过在强制转换失败的日期为 `NaT` 后检查空值（`NaT`），为 `with_death_dates` 中的所有错误日期创建一个布尔掩码。对于较旧的 Pandas 版本，你可能需要使用 `coerce=True`。

![dpj2 0901](img/dpj2_0901.png)

###### 图 9-1. 无法解析的日期字段

根据你想要的严格程度，这些可以手动更正或强制转换为 NumPy 的 `NaN` 等价时间 `NaT`。我们有超过 500 个有效的死亡日期，这足以获得一些有趣的时间统计数据，因此我们将再次运行 `to_datetime` 并强制将错误设为空值：

```
df.date_of_death = pd.to_datetime(df.date_of_death,\
errors='coerce')
```

现在我们的时间字段已经是可用格式了，让我们为获奖者获得诺贝尔奖时的年龄添加一个字段。为了获取新日期的年份值，我们需要使用 `DatetimeIndex` 方法告诉 Pandas 它正在处理一个日期列。请注意，这给出了获奖年龄的粗略估计，可能会有一年的误差。对于下一章的数据可视化探索来说，这已经足够了。

```
df['award_age'] = df.year - pd.DatetimeIndex(df.date_of_birth)\
.year 
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO23-1)

将列转换为 `DatetimeIndex`，一个 `datetime64` 数据的 `ndarray`，并使用 `year` 属性。

让我们使用新的 `award_age` 字段来看看诺贝尔奖最年轻的获得者：

```
# 对于较旧的 Pandas 版本使用 +sort+
df.sort_values('award_age').iloc[:10]\
        [['name', 'award_age', 'category', 'year']]
Out:
                      name  award_age         category  year
725        Malala Yousafzai       17.0            Peace  2014 
525  William Lawrence Bragg       25.0          Physics  1915
626    Georges J. F. Köhler       30.0  Phys...Medicine  1976
294           Tsung-Dao Lee       31.0          Physics  1957
858  Werner Karl Heisenberg       31.0          Physics  1932
247           Carl Anderson       31.0          Physics  1936
146              Paul Dirac       31.0          Physics  1933
877        Rudolf Mössbauer       32.0          Physics  1961
226         Tawakkol Karman       32.0            Peace  2011
804        Mairéad Corrigan       32.0            Peace  1976
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO24-1)

关于为女性教育所做的行动主义，我建议阅读更多关于[马拉拉鼓舞人心的故事](http://en.wikipedia.org/wiki/Malala_Yousafzai)。

现在我们的日期字段已经是可操作的形式了，让我们看看完整的 `clean_data` 函数，它总结了本章的清理工作。

# 完整的 `clean_data` 函数

对于像抓取的维基百科数据集这样的手动编辑数据，你不太可能在第一次就捕获所有错误。因此，预计在数据探索阶段会发现一些错误。尽管如此，我们的诺贝尔奖数据集看起来非常可用。我们将宣布它足够干净，本章的工作完成。示例 9-4 展示了我们为实现这一清理壮举所采取的步骤。

##### 示例 9-4. 完整的诺贝尔奖数据集清理函数

```
def clean_data(df):
    df = df.replace('', np.nan)
    df_born_in = df[df.born_in.notnull()] 
    df = df[df.born_in.isnull()]
    df = df.drop('born_in', axis=1)
    df.drop(df[df.year == 1809].index, inplace=True)
    df = df[~(df.name == 'Marie Curie')]
    df.loc[(df.name == 'Marie Sk\u0142odowska-Curie') &\
           (df.year == 1911), 'country'] = 'France'
    df = df[~((df.name == 'Sidney Altman') & (df.year == 1990))]
    df = df.reindex(np.random.permutation(df.index))
    df = df.drop_duplicates(['name', 'year']) 
    df = df.sort_index()
    df.loc[df.name == 'Alexis Carrel', 'category'] =\
        'Physiology or Medicine'
    df.loc[df.name == 'Ragnar Granit', 'gender'] = 'male'
    df = df[df.gender.notnull()] # 移除机构奖项
    df.loc[df.name == 'Hiroshi Amano', 'date_of_birth'] =\
    '11 September 1960'
    df.date_of_birth = pd.to_datetime(df.date_of_birth) 
    df.date_of_death = pd.to_datetime(df.date_of_death,\
    errors='coerce')
    df['award_age'] = df.year - pd.DatetimeIndex(df.date_of_birth)\
    .year
    return df, df_born_in 
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO25-1)

创建一个包含具有 `born_in` 字段的行的 `DataFrame`。

![2](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO25-2)

在随机化行顺序后，从 `DataFrame` 中移除重复项。

![3](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO25-3)

将日期列转换为实用的 `datetime64` 数据类型。

![4](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO25-4)

我们返回一个包含已删除的 *born_in* 字段的数据框，其数据将在下一章提供有趣的可视化。

# 添加 `born_in` 列

在清理获奖者数据框时，我们移除了 `born_in` 列（参见“移除行”）。正如我们将在下一章看到的，这一列有一些有趣的数据，可以与获奖者的国家（获奖来源国）相关联，讲述一两个有趣的故事。`clean_data` 函数将 `born_in` 数据作为 `DataFrame` 返回。让我们看看如何将这些数据添加到我们刚刚清理好的 `DataFrame` 中。首先，我们将读取原始的、未清理的数据集并应用我们的数据清理函数：

```
df = pd.read_json(open('data/nobel_winners_dirty.json'))
df_clean, df_born_in = clean_data(df)
```

现在，我们将通过移除星号、去除任何空白，然后按名称移除任何重复行来清理 `df_born_in` 数据框的名称字段。最后，我们将数据框的索引设置为其名称列：

```
# 清理名称列：'* Aaron Klug' -> 'Aaron Klug'
df_born_in.name = dfbi.name.str.replace('*', '', regex=False) 
df_born_in.name = dfbi.name.str.strip()
df_born_in.drop_duplicates(subset=['name'], inplace=True)
df_born_in.set_index('name', inplace=True)
```




我们现在有了一个名为 `df_born_in` 的数据框，可以通过姓名进行查询：

```
In: df_born_in['Eugene Wigner']
Out:
born_in                                                     Hungary
category                                                    Physics
...
year                                                           1963
Name: Eugene Wigner, dtype: object
```

现在，我们将编写一个简单的 Python 函数，用于根据姓名从 `df_born_in` 数据框中返回 `born_in` 字段（如果存在），否则返回 NumPy 的 `nan`：

```
def get_born_in(name):
    try:
        born_in = df_born_in.loc[name]['born_in']
        # 我们将打印这些行作为检查
        print('name: %s, born in: %s'%(name, born_in))
    except:
        born_in = np.nan
    return born_in
```

现在，我们可以通过将此 `get_born_in` 函数应用于每一行，使用姓名字段，为主数据框创建一个 `born_in` 列：

```
In: df_wbi = df_clean.copy()
In: df_wbi['born_in'] = df_wbi['name'].apply(get_born_in)
Out:
...
name: Christian de Duve, born in: United Kingdom
name: Ilya Prigogine, born in: Russia
...
name: Niels Kaj Jerne, born in: United Kingdom
name: Albert Schweitzer, born in: Germany
...
```

最后，让我们确保已成功将 `born_in` 列添加到我们的数据框中：

```
In: df_wbi.info()
Out:
<class 'pandas.core.frame.DataFrame'>
Int64Index: 858 entries, 4 to 1051
Data columns (total 13 columns):
 #   Column          Non-Null Count  Dtype
---  ------          --------------  -----
 0   category        858 non-null    object
 ...
 12  born_in         102 non-null    object
dtypes: datetime64ns, int64(2), object(9)
memory usage: 93.8+ KB
```

请注意，如果我们的诺贝尔奖得主中没有重复的姓名，我们可以通过简单地将 `df` 和 `df_born_in` 的索引设置为 `name` 并直接创建列来创建 `born_in` 列：

```
# 如果索引中有重复的姓名，这将无法工作
In: df_wbi['born_in'] = df_born_in.born_in
Out:
...
ValueError: cannot reindex from a duplicate axis
```

对于大型数据集，使用 `apply` 可能效率不高，但它提供了一种非常灵活的方式来基于现有列创建新列。

## 合并数据框

此时，我们还可以创建一个合并的数据库，包含我们清理后的 `winners` 数据以及我们在"使用管道抓取文本和图像"中抓取的图像和传记数据集。这将提供一个很好的机会来演示 Pandas 合并 `DataFrame` 的能力。以下代码展示了如何合并 `df_clean` 和传记数据集：

```
# 将 Scrapy 传记数据读入 DataFrame
df_winners_bios = pd.read_json(\
open('data/scrapy_nwinners_minibio.json'))

df_clean_bios = pd.merge(df_wbi, df_winners_bios,\
how='outer', on='link') 
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO26-1)

`Pandas 的 merge` 接受两个 `DataFrame` 并基于共享的列名（本例中为 `link`）进行合并。[`how`](http://bit.ly/1UdUSC2) 参数指定如何确定哪些键应包含在结果表中，其工作方式与 SQL 连接相同。在本例中，`outer` 指定了 `FULL_OUTER_JOIN`。

合并两个 `DataFrame` 会导致合并数据集中出现冗余，行数超过 858 行：

```
df_clean_bios.count()
Out:
award_age         1023
category          1023
...
bio_image          978
mini_bio          1086
```

我们可以通过使用 `drop_duplicates` 轻松移除这些冗余，首先移除任何没有 `name` 字段的行，然后移除任何共享 `link` 和 `year` 字段的行：

```
df_clean_bios = df_clean_bios[~df_clean_bios.name.isnull()]\
.drop_duplicates(subset=['link', 'year'])
```

快速计数显示，我们现在拥有正确数量的获奖者，其中 770 人有图像，除一人外所有人都有 `mini_bio`：

```
df_clean_bios.count()
award_age         858
category          858
...
born_in           102
bio_image         770
mini_bio          857
dtype: int64
```

在清理数据集时，让我们看看哪位获奖者缺少 `mini_bio` 字段：

```
df_clean_bios[df_clean_bios.mini_bio.isnull()]
Out:
...
                                            link        name  \
229  http://en.wikipedia.org/wiki/L%C3%AA_%C3...  Lê Ðức Thọ
...
```

结果发现是越南和平奖得主 Lê Ðức Thọ 的维基百科链接创建时存在 Unicode 错误。这可以手动修正。

`df_clean_bios` 数据框包含我们从维基百科抓取的一系列图像 URL。我们不会使用这些 URL，并且需要将它们转换为 JSON 才能保存到 SQL 中。让我们删除 `image_urls` 列，以使我们的数据集尽可能简洁：

```
df_clean_bios.drop('image_urls', axis=1, inplace=True)
```

现在我们的数据集已经清理并精简完毕，让我们将其保存为几种方便的格式。

# 保存清理后的数据集

现在我们有了使用 Pandas 进行后续探索所需的数据集，让我们将它们保存为数据可视化中普遍使用的两种格式：SQL 和 JSON。

首先，我们将使用 Pandas 方便的 `to_json` 方法，将包含 `born_in` 字段和合并传记的清理后数据框保存为 `JSON` 文件：

```
df_clean_bios.to_json('data/nobel_winners_cleaned.json',\
             orient='records', date_format='iso') 
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO27-1)

我们将 `orient` 参数设置为 `records` 以存储行对象数组，并指定 `iso` 作为日期格式的字符串编码。

让我们将清理后的数据框副本保存到本地 `data` 目录中的 SQLite `nobel_prize` 数据库。我们将使用它来演示基于 Flask 的 REST Web API（[链接待定]）。三行 Python 代码和数据框的 `to_sql` 方法就能简洁地完成任务（更多详情请参阅"SQL"）：

```
import sqlalchemy

engine = sqlalchemy.create_engine(\
     'sqlite:///data/nobel_winners_clean.db')
df_clean_bios.to_sql('winners', engine, if_exists='replace')
```

让我们通过将内容读回数据框来确保已成功创建数据库：

```
df_read_sql = pd.read_sql('winners', engine)
df_read_sql.info()
Out:
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 858 entries, 0 to 857
Data columns (total 16 columns):
 #   Column          Non-Null Count  Dtype
---  ------          --------------  -----
 0   index           858 non-null    int64
 1   category        858 non-null    object
 2   country         858 non-null    object
 3   date_of_birth   858 non-null    datetime64[ns]
 [...]
 14  bio_image       770 non-null    object
 15  mini_bio        857 non-null    object
dtypes: datetime64ns, float64(2), int64(1), object(11)
memory usage: 107.4+ KB
```

清理后的数据已存入数据库，我们已准备好在下一章开始探索它。

# 总结

在本章中，你学习了如何清理一个相当混乱的数据集，生成的数据将更易于探索和处理。在此过程中，介绍了多种新的 Pandas 方法和技术，以扩展上一章对基本 Pandas 的介绍。

在下一章中，我们将使用新整理好的数据集，开始了解诺贝尔奖获得者、他们的国家、性别、年龄，以及我们能找到的任何有趣的相关性（或缺乏相关性）。

^(1) `Large` 是一个非常相对的术语，但 Pandas 几乎可以处理任何适合计算机 RAM 内存的数据，而 `DataFrame` 就存储在其中。

^(2) Pandas 使用 `MultiIndex` 对象支持多索引。这提供了一种非常强大的方式来细化高维数据。详情请参阅 [Pandas 文档](http://pandas.pydata.org/pandas-docs/stable/advanced.xhtml#advanced)。



^(3) 默认情况下，Pandas 使用 NumPy 的 `NaN`（非数字）浮点数来表示缺失值。

^(4) 一个有趣的可视化方向可能是绘制诺贝尔奖得主从其祖国迁移的图表。

^(5) 参见 IEEE 754 和 [*http://en.wikipedia.org/wiki/NaN*](http://en.wikipedia.org/wiki/NaN)。

^(6) 正如你将在下一章看到的，`born_in` 字段包含了一些关于诺贝尔奖得主迁移的有趣信息。我们将在本章末尾介绍如何将这些数据添加到清洗后的数据集中。

^(7) 虽然法国是居里夫人的第二故乡，但她保留了波兰国籍，并将她发现的第一个放射性同位素以她的祖国命名为 *钋*。

^(8) 一些用户认为此类警告是多余的杞人忧天。参见 [Stack Overflow 上的讨论](http://stackoverflow.com/questions/20625582/how-to-deal-with-this-pandas-warning)。

^(9) 可以通过 `pd.options.mode.chained_assignment = None # default=`*`warn`* 来关闭它们。

^(10) 根据数据集的不同，清洗阶段不太可能捕获所有违规数据。

^(11) 尽管格拉尼特的性别在 persondata 中未明确说明，但他的 [Wikipedia 传记](https://en.wikipedia.org/wiki/Ragnar_Granit) 使用了男性代词。

# 第 10 章 使用 Matplotlib 可视化数据

作为数据可视化者，掌握数据的最佳方式之一是使用交互式可视化，利用各种图表和绘图来总结和提炼数据集。传统上，这一探索阶段的成果会以静态图表呈现，但越来越多地被用来构建更具吸引力的交互式网页图表，例如你可能见过的酷炫 D3 可视化（我们将在第五部分中构建其中一个）。

Python 的 Matplotlib 及其扩展库（如专注于统计的 Seaborn）构成了一个成熟且高度可定制的绘图生态系统。Matplotlib 绘图可以被 IPython（Qt 和 Notebook 版本）交互式使用，提供了一种非常强大且直观的方式来发现数据中的有趣信息。在本章中，我们将介绍 Matplotlib 及其优秀扩展之一 Seaborn。

# Pyplot 与面向对象的 Matplotlib

Matplotlib 可能会让人感到困惑，尤其是当你随意浏览网上的示例时。主要的复杂因素在于有两种主要的绘图方式，它们足够相似以至于容易混淆，但又足够不同以至于会导致许多令人沮丧的错误。第一种方式使用全局状态机直接与 Matplotlib 的 `pyplot` 模块交互。第二种面向对象的方法使用更熟悉的图形和坐标轴类概念来提供一种编程替代方案。我将在接下来的部分中阐明它们的区别，但作为一个粗略的经验法则，如果你正在交互式地处理单个图表，`pyplot` 的全局状态是一个方便的快捷方式。对于所有其他情况，使用面向对象的方法显式声明你的图形和坐标轴是合理的。

# 启动交互式会话

我们将使用 [Jupyter notebook](http://jupyter.org) 进行交互式可视化。使用以下命令启动会话：

```
$ jupyter notebook
```

然后你可以在 IPython 会话中使用 [Matplotlib 魔术命令](http://bit.ly/1UAH8on) 来启用交互式 Matplotlib。单独使用 `%matplotlib` 会使用默认的 GUI 后端创建绘图窗口，但你可以直接指定后端。以下命令应适用于标准和 Qt 控制台 IPython：^(1)

```
%matplotlib [qt | osx | wx ...]
```

要在 Notebook 或 Qt 控制台中获取内联图形，可以使用 `inline` 指令。请注意，使用内联绘图时，创建后无法修改它们，这与独立的 Matplotlib 窗口不同：

```
%matplotlib inline
```

无论你是交互式地使用 Matplotlib 还是在 Python 程序中使用，你都会使用类似的导入：

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

#### 注意

你会发现许多 Matplotlib 示例使用 `pylab`。Pylab 是一个便捷模块，它在一个命名空间中批量导入 `matplotlib.pyplot`（用于绘图）和 NumPy。Pylab 现在基本已弃用，但即使没有弃用，我仍然建议避免使用这个命名空间，并显式地合并导入 `pyplot` 和 `numpy`。

虽然 NumPy 和 Pandas 不是强制性的，但 Matplotlib 被设计为与它们良好协作，能够处理 NumPy `array`，并因此也能处理 Pandas `Series`。

创建内联绘图的能力是享受与 Matplotlib 交互的关键，我们在 IPython 中通过以下“魔术”^(2) 指令实现这一点：

```
In [0]: %matplotlib inline
```

你的 Matplotlib 绘图现在将被插入到你的 IPython 工作流中。这适用于 Qt 和 Notebook 版本。在 Notebooks 中，绘图被整合到活动单元格中。

# 修改绘图

在内联模式下，Jupyter notebook 单元格或（多行）输入运行后，绘图上下文会被刷新。这意味着你不能使用 `gcf`（获取当前图形）方法从先前的单元格或输入中修改绘图，而必须在新的输入/单元格中重复所有绘图命令并进行任何添加或修改。

# 使用 Pyplot 全局状态进行交互式绘图

`pyplot` 模块提供了一个你可以交互式操作的全局状态。^(3) 这旨在用于交互式数据探索，当你创建简单图表（通常包含单个图形）时效果最佳。`pyplot` 很方便，你将看到的许多示例都使用它，但对于更复杂的绘图，Matplotlib 的面向对象 API（我们稍后会看到）就显得尤为重要。在演示全局绘图的使用之前，让我们借助 Panda 有用的 `period_range` 方法创建一些要显示的随机数据：

```
from datetime import datetime

x = pd.period_range(datetime.now(), periods=200, freq='d')
x = x.to_timestamp().to_pydatetime() 
y = np.random.randn(200, 3).cumsum(0) 
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO1-1)

创建一个包含 200 个日（`d`）元素的 Pandas `datetime` 索引，从当前时间（`datetime.now()`）开始。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO1-2)

将 `datetime` 索引转换为 Python `datetimes`。

![3](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO1-3)

创建三个 200 元素的随机数组，沿 0 轴求和。

我们现在有一个包含 200 个时间槽的 y 轴和三个用于互补 x 值的随机数组。这些作为单独的参数传递给 `(line)plot` 方法：

```
plt.plot(x, y)
```

这给出了如图 10-1 所示的并不特别鼓舞人心的图表。注意 Matplotlib 如何自然地处理多维 NumPy 行数组。

![dpj2 1001](img/dpj2_1001.png)

###### 图 10-1\. 默认折线图

尽管 Matplotlib 的默认设置普遍认为不够理想，但其优势之一在于你可以进行大量的自定义。这就是为什么存在一个丰富的图表库生态系统，它们用更好的默认设置、更具吸引力的配色方案等来包装 Matplotlib。让我们通过使用原生 Matplotlib 来定制我们的默认图表，看看其中一些自定义操作。

## 配置 Matplotlib



Matplotlib 提供了广泛的[配置](http://bit.ly/1ZWSMKA)选项，这些选项可以在 [`matplotlibrc` 文件](http://bit.ly/1UTaxJ1)中指定，也可以通过类似字典的 `rcParams` 变量动态设置。这里我们修改绘图线条的宽度和默认颜色：

```python
import matplotlib as mpl
mpl.rcParams['lines.linewidth'] = 2
mpl.rcParams['lines.color'] = 'r' # red
```

你可以在[主站](http://bit.ly/21r1YHF)找到一个 `matplotlibrc` 文件的示例。

除了使用 `rcParams` 变量，你还可以使用 `gcf`（获取当前图形）方法来获取当前活动的图形并直接操作它。

让我们看一个配置的小例子，设置当前图形的尺寸。

## 设置图形尺寸

如果你的图表默认可读性不佳或宽高比不理想，你可能需要更改其尺寸。默认情况下，Matplotlib 使用英寸作为绘图尺寸单位。考虑到 Matplotlib 可以保存到多种后端（通常是基于矢量图形的），这是合理的。这里我们展示两种使用 `pyplot` 将图形尺寸设置为八乘四英寸的方法，分别使用 `rcParams` 和 `gcf`：

```python
# 两种将图形尺寸设置为 8x4 英寸的方法
plt.rcParams['figure.figsize'] = (8,4)
plt.gcf().set_size_inches(8, 4)
```

## 使用点而非像素

Matplotlib 使用点（points）而非像素（pixels）来度量其图形的尺寸。这是印刷质量出版物公认的度量标准，而 Matplotlib 正是用来生成出版级图像的。

默认情况下，一个点大约是 1/72 英寸宽，但 Matplotlib 允许你通过更改任何生成图形的每英寸点数（dpi）来调整此值。这个数值越高，图像质量越好。对于在 IPython 会话中交互式显示的内联图形，分辨率通常是用于生成绘图的后端引擎（例如 Qt、WXAgg、tkinter）的产物。有关后端的解释，请参见[此处](https://matplotlib.org/stable/users/explain/backends.xhtml)。

## 标签和图例

图 10-1 除了其他内容外，还需要告诉我们这些线条的含义。Matplotlib 有一个方便的图例框用于线条标记，与 Matplotlib 的大多数功能一样，它具有高度可配置性。为我们的三条线添加标签涉及一点间接方法，因为 `plot` 方法只接受一个标签，并将其应用于生成的所有线条。有用的是，plot 命令会返回所有创建的 `Line2D` 对象。这些对象可以被 `legend` 方法用来设置单独的标签。

```python
plots = plt.plot(x,y)
plots
Out:
[<matplotlib.lines.Line2D at 0x9b31a90>,
 <matplotlib.lines.Line2D at 0x9b4da90>,
 <matplotlib.lines.Line2D at 0x9b4dcd0>]
```

[`legend`](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.legend.xhtml) 方法可以设置标签、建议图例框的位置，并配置许多其他内容：

```python
plt.legend(plots, ('foo', 'bar', 'baz'), 
           loc='best', 
           framealpha=0.5, 
           prop={'size':'small', 'family':'monospace'}) 
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO2-1)

为我们的三个绘图设置标签。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO2-2)

使用 `best` 位置应能避免遮挡线条。

![3](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO2-3)

设置图例的透明度。

![4](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO2-4)

这里我们调整图例的字体属性。^(4)

## 标题和坐标轴标签

为你的坐标轴添加标题和标签非常简单：

```python
plt.title('Random trends')
plt.xlabel('Date')
plt.ylabel('Cum. sum')
```

你可以使用 `figtext` 方法添加一些文本：^(5)

```python
plt.figtext(0.995, 0.01, 
            '© Acme designs 2022',
            ha='right', va='bottom') 
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO3-1)

文本位置与图形尺寸成比例。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO3-2)

水平（`ha`）和垂直（`va`）对齐方式。

完整代码见示例 10-1，生成的图表见图 10-2。

##### 示例 10-1\. 自定义折线图

```python
plots = plt.plot(x, y)
plt.legend(plots, ('foo', 'bar', 'baz'), loc='best,
                    framealpha=0.25,
                    prop={'size':'small', 'family':'monospace'})
plt.gcf().set_size_inches(8, 4)
plt.title('Random trends')
plt.xlabel('Date')
plt.ylabel('Cum. sum')
plt.grid(True) 
plt.figtext(0.995, 0.01, '© Acme Designs 2021',
ha='right', va='bottom')
plt.tight_layout() 
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO4-1)

这将为图形添加一个点状网格，标记坐标轴刻度。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO4-2)

[`tight_layout` 方法](http://bit.ly/1Qc75KX)应能确保你所有的绘图元素都在图形框内。否则，你可能会发现刻度标签或图例被截断。

![dpj2 1002](img/dpj2_1002.png)

###### 图 10-2\. 自定义折线图

我们在示例 10-1 中使用了 `tight_layout` 方法来防止绘图元素被遮挡或截断。已知 `tight_layout` 在某些系统上（特别是 macOS）会引起问题。如果你遇到任何问题，这个[问题讨论串](https://github.com/matplotlib/matplotlib/issues/1852)可能会有所帮助。目前，最好的建议是在当前图形上使用 `set_tight_layout` 方法：

```python
plt.gcf().set_tight_layout(True)
```

## 保存你的图表

Matplotlib 的一个亮点在于保存你的绘图，它提供了多种输出格式。^(6) 可用的格式取决于可用的后端，但通常支持 PNG、PDF、PS、EPS 和 SVG。PNG 代表可移植网络图形，是分发网络图像最流行的格式。其他格式是基于矢量的，可以平滑缩放而不会出现像素化伪影。对于高质量的印刷工作，这可能是你想要的。

保存非常简单：

```python
plt.tight_layout() # 强制绘图适应图形尺寸
plt.savefig('mpl_3lines_custom.svg')
```

你可以使用 `format="svg"` 显式设置格式，但 Matplotlib 能识别 *.svg* 后缀。为避免标签被截断，请使用 `tight_layout` 方法。^(7)

# 图形与面向对象的 Matplotlib

如上所示，交互式地操作 Pyplot 的全局状态对于快速数据草图和单图工作来说效果很好。但是，如果你想对图表有更多控制，Matplotlib 的 `figure` 和 `axes` 面向对象（OO）方法是可行之道。你看到的大多数更高级的绘图演示都是这样完成的。

本质上，使用面向对象的 Matplotlib，我们处理的是一个 `figure`，你可以将其视为一个绘图画布，其中嵌入了一个或多个坐标轴（或绘图）。`figure` 和 `axes` 都有可以独立指定的属性。从这个意义上说，前面讨论的交互式 `pyplot` 路径是在全局图形的单个坐标轴上绘图。

我们可以使用 Pyplot 的 `figure` 方法创建一个图形：

```python
fig = plt.figure(
          figsize=(8, 4), # 图形尺寸，单位为英寸
          dpi=200, # 每英寸点数
          tight_layout=True, # 使坐标轴、标签等适应画布
          linewidth=1, edgecolor='r' # 1 像素宽，红色边框
          )
```



如你所见，图形（figure）与全局 `pyplot` 模块共享一部分属性。这些属性可以在创建图形时设置，也可以通过类似的方法设置（即，使用 `fig.text()` 而非 `plt.fig_text()`）。每个 `figure` 可以包含多个坐标轴（axes），每个坐标轴都类似于单一的全局绘图状态，但其显著优势在于一个图形上可以存在多个坐标轴，每个坐标轴都具有独立的属性。

## 坐标轴与子图

`figure.add_axes` 方法允许精确控制坐标轴在图形中的位置（例如，使你能够将一个较小的绘图嵌入主图中）。绘图元素的定位使用 0 → 1 的坐标系，其中 1 代表图形的宽度或高度。你可以使用一个包含四个元素的列表或元组来指定左下角和右上角的边界：

```
# h = height, w = width
fig.add_axes([0.2, 0.2, #[bottom(h*0.2), left(w*0.2),
              0.8, 0.8])# top(h*0.8), right(w*0.8)]
```

示例 10-2 展示了使用我们的随机测试数据，将较小的坐标轴插入较大坐标轴所需的代码。结果如 图 10-3 所示。

##### 示例 10-2. 使用 `figure.axes` 插入绘图

```
fig = plt.figure(figsize=(8,4))
# --- 主坐标轴
ax = fig.add_axes([0.1, 0.1, 0.8, 0.8])
ax.set_title('Main Axes with Insert Child Axes')
ax.plot(x, y[:,0]) 
ax.set_xlabel('Date')
ax.set_ylabel('Cum. sum')
# --- 插入的坐标轴
ax = fig.add_axes([0.15, 0.15, 0.3, 0.3])
ax.plot(x, y[:,1], color='g') # 'g' 代表绿色
ax.set_xticks([]); 
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO5-1)

这选择了我们随机 NumPy y 数据的第一列。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO5-2)

移除了我们嵌入式绘图的 x 轴刻度和标签。

![dpj2 1003](img/dpj2_1003.png)

###### 图 10-3. 使用 `figure.add_axes` 插入的绘图

尽管 `add_axes` 为我们微调图表外观提供了很大的空间，但大多数时候，Matplotlib 的内置网格布局系统让事情变得简单得多。^(8) 最简单的选项是使用 `figure.subplots`，它允许你指定等大小绘图的行-列布局。如果你想要一个包含不同大小绘图的网格，`gridspec` 模块是你的首选。

不带参数调用 `subplots` 会返回一个带有单个坐标轴的图形。这在用法上最接近于使用 “使用 Pyplot 全局状态进行交互式绘图” 中所示的 Pyplot 状态机。示例 10-3 展示了与 示例 10-1 中 `pyplot` 演示等效的图形和坐标轴，生成了 图 10-2 中的图表。注意对 `figure` 和 `axes` 使用的“设置器”方法。

##### 示例 10-3. 使用单个图形和坐标轴绘图

```
figure, ax = plt.subplots()
plots = ax.plot(x, y, label='')
figure.set_size_inches(8, 4)
ax.legend(plots, ('foo', 'bar', 'baz'), loc='best', framealpha=0.25,
          prop={'size':'small', 'family':'monospace'})
ax.set_title('Random trends')
ax.set_xlabel('Date')
ax.set_ylabel('Cum. sum')
ax.grid(True)
figure.text(0.995, 0.01, '©  Acme Designs 2022',
            ha='right', va='bottom')
figure.tight_layout()
```

调用 `subplots` 并指定行数 (`nrows`) 和列数 (`ncols`) 的参数（如 示例 10-4 所示）允许多个绘图放置在网格布局上（结果见 图 10-4）。`subplots` 的调用返回图形和一个按行-列顺序排列的坐标轴数组。在示例中，我们指定了一列，因此 `axes` 是一个包含三个堆叠坐标轴的单一数组。我们利用 Python 方便的 `zip` 方法生成三个包含线条数据的字典。[`zip`](https://docs.python.org/3.9/library/functions.xhtml#zip) 接受长度为 *n* 的列表或元组，并返回 *n* 个列表，通过按顺序匹配元素形成：

```
letters = ['a', 'b']
numbers = [1, 2]
zip(letters, numbers)
Out:
[('a', 1), ('b', 2)]
```

在 `for` 循环中，我们使用 `enumerate` 提供一个索引 `i`，我们用它按行选择一个坐标轴，并使用我们打包好的 `labelled_data` 提供绘图属性。

注意 `subplots` 调用中指定的共享 x 轴和 y 轴。这使得三个图表的比较变得容易，尤其是在现在已归一化的 y 轴上。为了避免冗余的 x 标签，我们只在最后一行调用 `set_xlabel`，使用了 Python 方便的负索引。

##### 示例 10-4. 使用 `subplots`

```
fig, axes = plt.subplots(
                    nrows=3, ncols=1, 
                    sharex=True, sharey=True, 
                    figsize=(8, 8))
labelled_data = zip(y.transpose(), 
                    ('foo', 'bar', 'baz'), ('b', 'g', 'r'))
fig.suptitle('Three Random Trends', fontsize=16)
for i, ld in enumerate(labelled_data):
    ax = axes[i]
    ax.plot(x, ld[0], label=ld[1], color=ld[2])
    ax.set_ylabel('Cum. sum')
    ax.legend(loc='upper left', framealpha=0.5,
              prop={'size':'small'})
axes[-1].set_xlabel('Date') 
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO6-1)

指定一个三行一列的子图网格。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO6-2)

我们希望共享 x 轴和 y 轴，自动调整范围以便于比较。

![3](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO6-3)

将 y 转换为行-列格式，并将线条数据、标签和线条颜色打包在一起。

![4](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO6-4)

为共享的 x 轴中的最后一个添加标签。

现在我们已经介绍了 IPython 和 Matplotlib 交互的两种方式：使用全局状态（通过 `plt` 访问）和面向对象的 API，让我们来看一些你将用于探索数据集的常见绘图类型。

![dpj2 1004](img/dpj2_1004.png)

###### 图 10-4. 三个子图

# 绘图类型

除了刚刚演示的折线图，Matplotlib 还提供了多种绘图类型。我现在将演示一些在探索性数据可视化中常用的类型。

## 柱状图

简单的柱状图是许多可视化数据探索的支柱。与大多数 Matplotlib 图表一样，它有相当多的自定义选项。我们现在将介绍几个变体，让你了解其要点。

示例 10-5 中的代码生成了 图 10-5 中的柱状图。注意你必须指定自己的柱子和标签位置。这种灵活性深受 Matplotlib 核心用户的喜爱，而且相当容易掌握。尽管如此，这可能会变得乏味。在这里编写一些辅助方法是微不足道的，而且有许多库封装了 Matplotlib，使事情变得更加用户友好。正如我们将在 第 11 章 中看到的，Pandas 内置的基于 Matplotlib 的绘图使用起来要简单得多。

##### 示例 10-5. 一个简单的柱状图

```
labels = ["Physics", "Chemistry", "Literature", "Peace"]
foo_data =   [3, 6, 10, 4]

bar_width = 0.5
xlocations = np.array(range(len(foo_data))) + bar_width 
plt.bar(xlocations, foo_data, width=bar_width)
plt.yticks(range(0, 12)) 
plt.xticks(xlocations, labels) 
plt.title("Prizes won by Fooland")
plt.gca().get_xaxis().tick_bottom()
plt.gca().get_yaxis().tick_left()
plt.gcf().set_size_inches((8, 4))
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO7-1)

这里我们创建了中间的柱子位置，相隔两个 `bar_width`。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO7-2)

为了演示目的，我们硬编码了 x 值——通常你会希望动态计算范围。

![3](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO7-3)

这将刻度标签放置在柱子的中间。



![dpj2 1005](img/dpj2_1005.png)

###### 图 10-5. 一个简单的条形图

多组条形图尤其有用。在示例 10-6 中，我们添加了更多国家数据（一个虚构的巴兰国），并使用`subplots`方法生成分组条形图（参见图 10-6）。我们再次手动指定条形位置，添加了两组条形——这次使用`ax.bar`。请注意，我们坐标轴的 x 轴范围会自动以 0.5 为增量进行合理调整：

```
ax.get_xlim()
# Out: (-0.5, 3.5)
```

如果自动缩放无法达到预期效果，请使用相应的设置方法（本例中为`set_xlim`）。

##### 示例 10-6. 创建分组条形图

```
labels = ["Physics", "Chemistry", "Literature", "Peace"]
foo_data = [3, 6, 10, 4]
bar_data = [8, 3, 6, 1]

fig, ax = plt.subplots(figsize=(8, 4))
bar_width = 0.4 
xlocs = np.arange(len(foo_data))
ax.bar(xlocs-bar_width, foo_data, bar_width,
       color='#fde0bc', label='Fooland') 
ax.bar(xlocs, bar_data, bar_width, color='peru', label='Barland')
#--- ticks, labels, grids, and title
ax.set_yticks(range(12))
ax.set_xticks(ticks=range(len(foo_data)))
ax.set_xticklabels(labels)
ax.yaxis.grid(True)
ax.legend(loc='best')
ax.set_ylabel('Number of prizes')
fig.suptitle('Prizes by country')
fig.tight_layout(pad=2) 
fig.savefig('mpl_barchart_multi.png', dpi=200) 
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO8-1)

对于宽度为`1`的两组条形，此条形宽度提供了 0.1 的条形间距。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO8-2)

Matplotlib 支持标准 HTML 颜色，接受十六进制值或颜色名称。

![3](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO8-3)

我们使用`pad`参数来指定图形周围的边距，其值为字体大小的分数。

![4](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO8-4)

这将以每英寸 200 点的高分辨率保存图形。

![dpj2 1006](img/dpj2_1006.png)

###### 图 10-6. 分组条形图

使用水平条形图通常很有用，特别是当条形数量很多和/或使用刻度标签时，这些标签如果放在同一行可能会相互重叠。将图 10-6 旋转到侧面非常简单，只需将`bar`方法替换为其水平对应方法`barh`，并交换坐标轴标签和范围即可（参见图 10-7）。

##### 示例 10-7. 将示例 10-6 转换为水平条形图

```
# ...
ylocs = np.arange(len(foo_data))
ax.barh(ylocs-bar_width, foo_data, bar_width, color='#fde0bc',
        label='Fooland') 
ax.barh(ylocs, bar_data, bar_width, color='peru', label='Barland')
# --- labels, grids and title, then save
ax.set_xticks(range(12)) 
ax.set_yticks(ticks=ylocs-bar_width/2)
ax.set_yticklabels(labels)
ax.xaxis.grid(True)
ax.legend(loc='best')
ax.set_xlabel('Number of prizes')
# ...
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO9-1)

要创建水平条形图，我们使用`barh`代替`bar`。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO9-2)

水平图表需要交换水平轴和垂直轴。

![dpj2 1007](img/dpj2_1007.png)

###### 图 10-7. 将条形旋转到侧面

在 Matplotlib 中很容易实现堆叠条形图。^(9)示例 10-8 将图 10-6 转换为堆叠形式；图 10-8 显示了结果。诀窍是使用`bar`的`bottom`参数，将后续条形的底部设置为前一组条形的顶部。

##### 示例 10-8. 将示例 10-6 转换为堆叠条形图

```
# ...
bar_width = 0.8
xlocs = np.arange(len(foo_data))
ax.bar(xlocs, foo_data, bar_width, color='#fde0bc', 
       label='Fooland')
ax.bar(xlocs, bar_data, bar_width, color='peru',    
       label='Barland', bottom=foo_data)
# --- labels, grids and title, then save
ax.set_yticks(range(18))
ax.set_xticks(ticks=xlocs)
ax.set_xticklabels(labels)
# ...
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO10-1)

`foo_data`和`bar_data`条形组共享相同的 x 位置。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO10-2)

`bar_data`组的底部是`foo_data`的顶部，从而形成堆叠条形图。

![dpj2 1008](img/dpj2_1008.png)

###### 图 10-8. 堆叠条形图

## 散点图

另一种有用的图表是散点图，它接受二维点数组，并提供点大小、颜色等选项。

示例 10-9 展示了快速绘制散点图的代码，使用 Matplotlib 自动缩放 x 和 y 轴范围。我们通过添加正态分布的随机数（标准差为 10）来创建一条带噪声的线。图 10-9 显示了生成的图表。

##### 示例 10-9. 一个简单的散点图

```
num_points = 100
gradient = 0.5
x = np.array(range(num_points))
y = np.random.randn(num_points) * 10 + x*gradient 
fig, ax = plt.subplots(figsize=(8, 4))
ax.scatter(x, y) 

fig.suptitle('A Simple Scatterplot')
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO11-1)

`randn`生成正态分布的随机数，我们将其缩放到 0 到 10 之间，然后加上一个依赖于 x 的值。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO11-2)

大小相等的 x 和 y 数组提供了点的坐标。

![dpj2 1009](img/dpj2_1009.png)

###### 图 10-9. 一个简单的散点图

我们可以通过传递一个标记大小数组和一个颜色索引数组到当前默认的颜色映射表来调整单个点的大小和颜色。需要注意的一点（可能会引起混淆）是，我们指定的是标记边界框的面积，而不是圆的直径。这意味着如果我们想让点的直径加倍，必须将大小增加四倍。^(10)在示例 10-10 中，我们为简单的散点图添加了大小和颜色信息，生成了图 10-10。

##### 示例 10-10. 调整点的大小和颜色

```
num_points = 100
gradient = 0.5
x = np.array(range(num_points))
y = np.random.randn(num_points) * 10 + x*gradient
fig, ax = plt.subplots(figsize=(8, 4))
colors = np.random.rand(num_points) 
size = np.pi * (2 + np.random.rand(num_points) * 8) ** 2 
ax.scatter(x, y, s=size, c=colors, alpha=0.5) 
fig.suptitle('Scatterplot with Color and Size Specified')
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO12-1)

这为默认的颜色映射表生成了 100 个介于 0 和 1 之间的随机颜色值。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO12-2)

我们使用幂运算符`**`对 2 到 10 之间的值（我们标记的宽度范围）进行平方。

![3](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO12-3)

我们使用`alpha`参数使我们的标记半透明。

![dpj2 1010](img/dpj2_1010.png)

###### 图 10-10. 调整点的大小和颜色

# Matplotlib 颜色映射表

Matplotlib 拥有种类繁多的颜色映射表，选择合适的颜色映射表可以显著提高可视化质量。详情请参阅[颜色映射表文档](https://matplotlib.org/stable/tutorials/colors/colormaps.xhtml)。

### 添加回归线



回归线是两个变量之间相关性的简单预测模型，在本例中即为散点图的 x 和 y 坐标。该线本质上是穿过图中各点的最佳拟合线，将其添加到散点图中是一种有用的数据可视化技术，也是演示 Matplotlib 与 NumPy 交互的好方法。

在示例 10-11 中，NumPy 非常有用的`polyfit`函数被用来生成由 x 和 y 数组定义的点的最佳拟合线的斜率和常数。然后，我们在与散点图相同的坐标轴上绘制这条线（参见图 10-11）。

##### 示例 10-11\. 带回归线的散点图

```
num_points = 100
gradient = 0.5
x = np.array(range(num_points))
y = np.random.randn(num_points) * 10 + x*gradient
fig, ax = plt.subplots(figsize=(8, 4))
ax.scatter(x, y)
m, c = np.polyfit(x, y ,1) 
ax.plot(x, m*x + c) 
fig.suptitle('Scatterplot With Regression-line')
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO13-1)

我们使用 NumPy 的一维`polyfit`来获取穿过我们随机点的最佳拟合线的斜率（`m`）和常数（`c`）。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO13-2)

使用斜率和常数在散点图的坐标轴上绘制一条线（`y` = `mx` + `c`）。

![dpj2 1011](img/dpj2_1011.png)

###### 图 10-11\. 带回归线的散点图

在进行线性回归时，绘制置信区间通常是个好主意。这可以让人了解拟合线的可靠性，其依据是点的数量和分布。置信区间可以通过 Matplotlib 和 NumPy 实现，但操作起来有点麻烦。幸运的是，有一个基于 Matplotlib 构建的库，它拥有用于统计分析和数据可视化的额外专用函数，并且在许多人看来，其外观比 Matplotlib 的默认设置要好得多。这个库就是 Seaborn，我们现在就来快速了解一下。

# Seaborn

有许多库将 Matplotlib 强大的绘图能力包装在更用户友好的界面中^(11)，并且对我们数据可视化者来说同样重要的是，它们能与 Pandas 良好协作：

*   [*Bokeh*](http://bokeh.pydata.org/en/latest/) 是一个以 Web 为导向的交互式可视化库，它生成浏览器渲染的输出，因此与 IPython Notebook 配合得非常好。这是一项伟大的成就，其设计哲学与 D3 类似。^(12)

但对于那种需要感受数据并建议可视化的交互式、探索性数据可视化，我推荐 [Seaborn](http://stanford.edu/~mwaskom/software/seaborn/index.xhtml)。Seaborn 通过一些强大的统计图扩展了 Matplotlib，并且与 PyData 技术栈集成良好，能与 NumPy、Pandas 以及 Scipy 和 [Statsmodels](http://statsmodels.sourceforge.net/stable/) 中的统计例程很好地协作。

Seaborn 的一个优点是它没有隐藏 Matplotlib API，允许你使用 Matplotlib 广泛的工具来调整图表。从这个意义上说，它不是 Matplotlib 及其相关技能的替代品，而是一个非常令人印象深刻的扩展。

要使用 Seaborn，只需扩展你的标准 Matplotlib 导入即可：

```
import numpy as np
import pandas as pd
import seaborn as sns # relies on matplotlib
import matplotlib as mpl
import matplotlib.pyplot as plt
```

Matplotlib 提供了多种绘图样式，可以通过调用带有样式键的`use`方法来调用。让我们将当前样式设置为 Seaborn 的默认样式，它将为图表提供一个微妙的灰色网格：

```
matplotlib.style.use('seaborn')
```

你可以[在这里](https://matplotlib.org/stable/gallery/style_sheets/style_sheets_reference.xhtml)查看所有可用的样式及其视觉效果。

Seaborn 的许多函数设计为接受 Pandas `DataFrame`，允许你指定，例如，描述二维散点的列值。让我们使用来自示例 10-9 的现有 x 和 y 数组来创建一些虚拟数据。

```
data = pd.DataFrame({'dummy x':x, 'dummy y':y})
```

我们现在有了一些`data`，其中包含 x（`'dummy x'`）和 y（`'dummy y'`）值的列。示例 10-12 演示了 Seaborn 专用的线性回归图`lmplot`的使用，它生成了图 10-12 中的图表。请注意，对于某些 Seaborn 图，要调整图形大小，我们需要传递以英寸为单位的尺寸（高度）和宽高比（宽度/高度）。另请注意，Seaborn 共享`pyplot`的全局上下文。

##### 示例 10-12\. 使用 Seaborn 的线性回归图

```
data = pd.DataFrame({'dummy x':x, 'dummy y':y})
sns.lmplot(data=data, x='dummy x', y='dummy y', 
           height=4, aspect=2) 
plt.tight_layout() 
plt.savefig('mpl_scatter_seaborn.png') 
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO14-1)

`x`和`y`参数指定了`DataFrame`数据的列名，这些列名定义了绘图点的坐标。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO14-2)

要设置图形大小，我们提供以英寸为单位的高度和宽度/高度的宽高比。这里我们将使用二比一的比例，以更好地适应本书的页面格式。

![3](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO14-3)

Seaborn 共享`pyplot`全局上下文，允许你像保存 Matplotlib 图一样保存其图表。

![dpj2 1012](img/dpj2_1012.png)

###### 图 10-12\. 使用 Seaborn 的线性回归图

正如你对一个强调图表美观性的库所期望的那样，Seaborn 允许大量的视觉自定义。让我们对图 10-12 的外观进行一些更改，并将置信区间调整为 68% 的[标准误差](https://en.wikipedia.org/wiki/Standard_error)估计（结果参见图 10-13）：

```
sns.lmplot(data=data, x='dummy x', y='dummy y', height=4, aspect=2,
           scatter_kws={"color": "slategray"}, 
           line_kws={"linewidth": 2, "linestyle":'--', 
                     "color": "seagreen"},
           markers='D', 
           ci=68) 
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO15-1)

提供散点图组件的关键字参数，将我们的点颜色设置为石板灰。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO15-2)

提供折线图组件的关键字参数，设置线宽和样式。

![3](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO15-3)

使用 Matplotlib 标记代码`D`将绘图标记设置为菱形。

![4](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO15-4)

我们将置信区间设置为 68%，即标准误差估计值。

![dpj2 1013](img/dpj2_1013.png)

###### 图 10-13\. 自定义 Seaborn 散点图

Seaborn 提供了许多超越 Matplotlib 基本功能集的有用图表。让我们看看其中一个最有趣的，使用 Seaborn 的`FacetGrid`来绘制多维数据的反射。

## FacetGrids

通常被称为“网格”或“格子”绘图，在数据集的不同子集上绘制同一图表的多个实例，是获得数据鸟瞰图的好方法。大量信息可以在一个图表中呈现，并且可以快速理解不同维度之间的关系。这种技术与 Edward Tufte 普及的[小多图](https://en.wikipedia.org/wiki/Small_multiple)有关。



`FacetGrid`要求数据采用 Pandas `DataFrame`的形式（参见"DataFrame"），并采用 ggplot 创建者 Hadley Whickam 所称的“整洁”形式，即`DataFrame`中的每一列应为一个变量，每一行应为一个观测值。

让我们使用 Seaborn 的测试数据集之一——Tips^(13)——来展示`FacetGrid`的实际应用。Tips 是一个小型数据集，展示了小费在不同维度（如星期几或顾客是否吸烟）上的分布。首先，我们使用`load_dataset`方法将 Tips 数据集加载到 Pandas `DataFrame`中：

```
In [0]: tips = sns.load_dataset('tips')
Out[0]:
     total_bill   tip     sex smoker   day    time  size
0         16.99  1.01  Female     No   Sun  Dinner     2
1         10.34  1.66    Male     No   Sun  Dinner     3
2         21.01  3.50    Male     No   Sun  Dinner     3
3         23.68  3.31    Male     No   Sun  Dinner     2
...
```

要创建`FacetGrid`，我们指定`tips` `DataFrame`和一个感兴趣的列，例如顾客的吸烟状态。此列将用于创建我们的绘图分组。smoker 列中有两个类别（`'smoker=Yes'`和`'smoker=No'`），这意味着我们的 facet-grid 中将有两个图表。然后，我们使用网格的`map`方法创建多个散点图，展示小费金额与总账单的关系。

```
g = sns.FacetGrid(tips, col="smoker", height=4, aspect=1)
g.map(plt.scatter, "total_bill", "tip") 
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO16-1)

`map`接受一个绘图类（本例中为`scatter`）和两个（`tips`）此散点图所需的维度。

这将生成图 10-14 所示的两个散点图，每个吸烟状态一个，展示了小费与总账单的相关性。

![dpj2 1014](img/dpj2_1014.png)

###### 图 10-14. 使用散点图的 Seaborn FacetGrid

我们可以通过指定散点图中使用的标记来包含`tips`数据的另一个维度。让我们为女性使用红色菱形，为男性使用蓝色方形：

```
pal = dict(Female='red', Male='blue')
g = sns.FacetGrid(tips, col="smoker",
                  hue="sex", hue_kws={"marker": ["D", "s"]}, 
                  palette=pal, height=4, aspect=1, )
g.map(plt.scatter, "total_bill", "tip", alpha=.4)
g.add_legend();
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO17-1)

为`sex`维度添加了标记颜色（`hue`），使用菱形（`D`）和方形（`s`）形状，并使用我们的调色板（`pal`）将它们设为红色和蓝色。

![dpj2 1015](img/dpj2_1015.png)

###### 图 10-15. 使用菱形和方形标记按性别绘制的散点图

我们不仅可以使用列，还可以使用行来按维度创建数据子集。结合两者，并借助`regplot`^(14)，可以探索五个维度：

```
pal = dict(Female='red', Male='blue')
g = sns.FacetGrid(tips, col="smoker", row="time", 
                  hue="sex", hue_kws={"marker": ["D", "s"]},
                  palette=pal, height=4, aspect=1, )
g.map(sns.regplot, "total_bill", "tip", alpha=.4)
g.add_legend();
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO18-1)

添加了时间行，以按午餐和晚餐区分小费。

图 10-16 显示了四个`regplot`，为女性和男性色调组生成了带有置信区间的线性回归模型拟合。图表标题显示了所使用的数据子集，每行具有相同的时间和吸烟状态。

![dpj2 1016](img/dpj2_1016.png)

###### 图 10-16. 可视化五个维度

我们可以使用在示例 10-12 中看到的`lmplot`来实现相同的效果，它封装了`FacetGrid`和`regplot`的功能以方便使用。以下代码生成图 10-16。

```
pal = dict(Female='red', Male='blue')
sns.lmplot(x="total_bill", y="tip", hue="sex",
           markers=["D", "s"], 
           col="smoker", row="time", data=tips, palette=pal,
           height=4, aspect=1
           );
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO19-1)

注意这里使用了`markers`关键字，而不是我们在`FacetGrid`绘图中使用的`kws_hue`字典。

`lmplot`提供了一种生成`FacetGrid` `regplot`的便捷方式，但`FacetGrid`的`map`允许你使用 Seaborn 和 Matplotlib 图表的全部功能在维度子集上创建绘图。这是一种非常强大的技术，也是深入挖掘数据的好方法。

## Pairgrids

Pairgrids 是另一种相当酷的 Seaborn 图表类型，提供了一种快速评估多维数据的方法。与`FacetGrid`不同，你不会将数据集分成子集，然后按指定维度进行比较。使用 Pairgrids 时，数据集的维度会在一个方形网格中进行两两比较。默认情况下，所有维度都会进行比较，但你可以通过在声明 Pairgrid 时向`vars`参数提供列表来指定哪些维度需要绘图。^(15)

![dpj2 1017](img/dpj2_1017.png)

###### 图 10-17. Iris 测量值的 Pairgrid 汇总

让我们使用经典的 Iris 数据集来演示这种两两比较的实用性，该数据集展示了一组包含三个 Iris 物种成员的一些关键统计数据。首先，我们加载示例数据集：

```
In [0]: iris = sns.load_dataset('iris')
In [1]: iris.head()
Out[1]:
   sepal_length sepal_width  petal_length  petal_width  species
0           5.1         3.5           1.4          0.2   setosa
1           4.9         3.0           1.4          0.2   setosa
2           4.7         3.2           1.3          0.2   setosa
...
```

为了捕捉花瓣和花萼维度按物种划分的关系，我们首先创建一个`PairGrid`对象，将其色调设置为`species`，然后使用其映射方法在两两网格的对角线和非对角线上创建绘图，生成图 10-17 中的图表。

```
sns.set_theme(font_scale=1.5) 
g = sns.PairGrid(iris, hue="species") 
g.map_diag(plt.hist) 
g.map_offdiag(plt.scatter) 
g.add_legend();
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO20-1)

使用 Seaborn 的`set_theme`方法调整字体大小（参见[此处](https://seaborn.pydata.org/generated/seaborn.set_theme.xhtml#seaborn.set_theme)查看完整的可用调整列表。）

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO20-2)

设置标记和子条按物种着色。

![3](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO20-3)

在网格对角线上放置物种维度的直方图。

![4](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO20-4)

使用标准散点图比较对角线上的维度。

正如你在图 10-17 中所看到的，几行 Seaborn 代码就能创建出一组信息丰富的图表，关联不同的 Iris 指标。这种图表被称为[散点图矩阵](http://bit.ly/1XuexDu)，是发现多变量数据集中变量对之间线性相关性的绝佳方式。目前，网格中存在冗余：例如，`sepal_width-petal_length`和`petal_length-septal_width`的图表。`PairGrid`为你提供了利用主对角线上方或下方的冗余图表来提供数据不同视角的机会。查看[Seaborn 文档](http://stanford.io/1YydS2V)中的一些示例以获取更多信息。^(16)



在本节中，我介绍了几种 Seaborn 图表，在下一章探索诺贝尔奖数据集时，你还会看到更多。但 Seaborn 还有许多其他非常方便且功能强大的绘图工具，主要具有统计性质。若想进一步研究，我建议从 [Seaborn 主文档](http://stanford.io/28L8ezk) 开始。那里有一些不错的示例、文档完善的 API 以及一些优秀的教程，这些应该能补充你在本章学到的内容。

# 总结

本章介绍了 Python 的绘图利器 Matplotlib。这是一个庞大、成熟的库，拥有丰富的文档和活跃的社区。如果你有特定的定制需求，很可能在某处就能找到示例。我建议启动一个 [Jupyter Notebook](http://jupyter.org)，用数据集动手实践一下。

我们看到了 Seaborn 如何通过一些有用的统计方法扩展 Matplotlib，并且它拥有许多人认为更优的美学设计。它还允许访问 Matplotlib 的图形和坐标轴内部结构，从而在需要时进行完全定制。

在下一章中，我们将使用 Matplotlib 和 Pandas 来探索我们刚刚抓取和清洗的诺贝尔奖数据集。我们将使用本章演示的一些图表类型，并了解一些有用的新图表。

^(1) 如果你在启动 GUI 会话时遇到错误，请尝试更改后端设置（例如，如果使用 macOS 且 `%matplotlib qt` 不起作用，请尝试 `%matplotlib osx`）。

^(2) IPython 有大量此类函数，可以为标准 Python 解释器提供一系列有用的额外功能。请在 [IPython 网站](https://ipython.org/ipython-doc/dev/interactive/tutorial.xhtml) 上查看它们。

^(3) 这是受 [Matlab](http://uk.mathworks.com/products/matlab/) 启发的。

^(4) 更多详情请参阅 [文档](https://matplotlib.org/stable/api/font_manager_api.xhtml)。

^(5) 详情请参阅 [Matplotlib 网站](http://bit.ly/1YyaMMr)。

^(6) 除了提供多种格式外，它还理解 [LaTex](https://www.latex-project.org/) 数学模式，这是一种允许你在标题、图例等中使用数学符号的语言。这是 Matplotlib 深受学术界喜爱的原因之一，因为它完全能够生成期刊质量的图像。

^(7) 更多详情请参阅 [Matplotlib 网站](https://matplotlib.org/stable/tutorials/intermediate/tight_layout_guide.xhtml)。

^(8) 方便的 `tight_layout` 选项假定子图采用网格布局。

^(9) 堆叠条形图是否是理解数据分组的特别好的方式，这一点值得商榷。请参阅 [Solomon Messing 的博客](https://solomonmg.github.io/post/whento-use-stacked-barcharts)，其中有一篇很好的讨论和一个“良好”使用的例子。

^(10) 设置标记大小，而不是宽度或半径，实际上是一个很好的默认设置，使其与我们试图反映的任何值成比例。

^(11) 人们普遍认为 Matplotlib 的默认设置并不理想，改进它们对于任何封装库来说都是一个容易实现的优化。

^(12) D3 和 Bokeh 都向经典可视化著作 Leland Wilkinson 的 *The Grammar of Graphics* (Springer) 致敬。

^(13) Seaborn 有许多方便的数据集，你可以在 [GitHub](https://github.com/mwaskom/seaborn-data) 上找到它们。

^(14) `regplot`，即回归图，等同于 示例 10-12 中使用的 `lmplot`。后者为了方便结合了 `regplot` 和 `FacetGrid`。

^(15) 还有 `x_vars` 和 `y_vars` 参数，使你能够指定非方形网格。

^(16) 对于好奇的人，[bl.ocks.org 网站](https://bl.ocks.org/mbostock/3213173) 上有一个构建散点图矩阵的 D3 示例。

# 第 11 章。使用 Pandas 探索数据

在上一章中，我们清洗了在 第 6 章 从维基百科抓取的诺贝尔奖数据集。现在是时候开始探索我们崭新的数据集了，寻找有趣的模式、可以讲述的故事，以及任何其他可能构成有趣可视化基础的内容。

首先，让我们试着清空思绪，仔细审视手头的数据，以大致了解建议的可视化形式。示例 11-1 展示了诺贝尔奖数据集的形式，包含分类、时间和地理数据。

##### 示例 11-1。我们清洗后的诺贝尔奖数据集

```
[{
 'category': 'Physiology or Medicine',
 'date_of_birth': '8 October 1927',
 'date_of_death': '24 March 2002',
 'gender': 'male',
 'link': 'http://en.wikipedia.org/wiki/C%C3%A9sar_Milstein',
 'name': 'César Milstein'
 'country': 'Argentina',
 'place_of_birth': 'Bahía Blanca,  Argentina',
 'place_of_death': 'Cambridge , England',
 'year': 1984,
 'born_in': NaN
 },
 ...
 }]
```

示例 11-1 中的数据暗示了许多我们可能想要研究的*故事*，其中包括：

*   获奖者中的性别差异

*   国家趋势（例如，哪个国家在经济学领域获得的奖项最多）

*   个人获奖者的详细信息，例如他们获奖时的平均年龄或预期寿命

*   使用 `born_in` 和 `country` 字段，从出生地到归化国家的地理旅程

这些研究方向构成了后续章节的基础，我们将通过向数据集提问来深入探究，例如“除了居里夫人，还有多少女性获得了诺贝尔物理学奖？”，“哪些国家的人均获奖数量最多，而不是绝对数量？”，以及“奖项的授予是否存在历史趋势，即从旧的（科学）世界（欧洲大国）到新的（美国和新兴亚洲国家）的权力更迭？”在开始我们的探索之前，让我们准备好工具并加载诺贝尔奖数据集。

# 开始探索

为了开始我们的探索，让我们从命令行启动一个 Jupyter notebook：

```
$ jupyter notebook
```

我们将使用*魔法* `matplotlib` 命令来启用内联绘图：

```
%matplotlib inline
```

然后导入标准的数据探索模块集：

```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import json
import matplotlib
import seaborn as sns
```

现在我们将对绘图参数和图表的整体外观进行一些调整。请确保在调整图形大小、字体等*之前*更改样式：

```
matplotlib.style.use('seaborn') 

plt.rcParams['figure.figsize'] = (8, 4) 
plt.rcParams['font.size'] = '14'
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO1-1)

我们将使用 seaborn 主题来绘制图表，可以说比 Matplotlib 的默认主题更具吸引力。

![2](img/#ch11.xhtml_co_exploring_data_with_pandas_CO1-2)

将默认绘图大小设置为八英寸乘四英寸。

在 第 9 章 结束时，我们将清洗后的数据集保存为 `json` 文件。让我们将清洗后的数据加载到 Pandas `DataFrame` 中，准备开始探索。

```
df = pd.read_json(open('data/nobel_winners_cleaned.json'))
```

让我们获取一些关于数据集结构的基本信息：



```
df.info()

<class 'pandas.core.frame.DataFrame'>
RangeIndex: 858 entries, 0 to 857
Data columns (total 13 columns):
 #   Column          Non-Null Count  Dtype
---  ------          --------------  -----
 0   category        858 non-null    object
 1   country         858 non-null    object
 2   date_of_birth   858 non-null    object
 3   date_of_death   559 non-null    object
 4   gender          858 non-null    object
 5   link            858 non-null    object
 6   name            858 non-null    object
 7   place_of_birth  831 non-null    object
 8   place_of_death  524 non-null    object
 9   text            858 non-null    object
 10  year            858 non-null    int64
 11  award_age       858 non-null    int64
 12  born_in         102 non-null    object
 13  bio_image       770 non-null    object
 14  mini_bio        857 non-null    object
dtypes: int64(2), object(13)
memory usage: 100.7+ KB
```

请注意，我们的出生日期和死亡日期列具有标准的 Pandas 数据类型 `object`。为了进行日期比较，我们需要将它们转换为日期时间类型 `datetime64`。我们可以使用 Pandas 的 [`to_datetime`](http://pandas.pydata.org/pandas-docs/stable/generated/pandas.to_datetime.xhtml) 方法来实现此转换：

```python
df.date_of_birth = pd.to_datetime(df.date_of_birth)
df.date_of_death = pd.to_datetime(df.date_of_death)
```

运行 `df.info()` 现在应该显示两个日期时间列：

```
df.info()

...
date_of_birth     858 non-null datetime64[ns, UTC] 
date_of_death     559 non-null datetime64[ns, UTC]
...
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO2-1)

[UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time)（英文为 Coordinated Universal Time）是世界校准时钟和时间的主要时间标准。几乎总是希望遵循此标准进行工作。

`to_datetime` 通常无需额外参数即可工作，如果给定非基于时间的数据，它应该会抛出错误，但值得检查转换后的列以确保无误。在我们的诺贝尔奖数据集中，一切检查无误。

# 使用 Pandas 绘图

Pandas 的 `Series` 和 `DataFrame` 都具有集成的绘图功能，它封装了最常见的 Matplotlib 图表，我们在上一章中探讨了其中一些。这使得在与 `DataFrame` 交互时，可以轻松获得快速的视觉反馈。如果你想可视化一些更复杂的内容，Pandas 容器可以与原生 Matplotlib 配合得很好。你也可以使用标准的 Matplotlib 自定义来调整 Pandas 生成的图表。

让我们看一个 Pandas 集成绘图的示例，从诺贝尔奖获奖性别差异的基本图表开始。众所周知，诺贝尔奖在性别之间的分配是不平等的。让我们通过对 *gender* 类别使用条形图来快速感受这种差异。示例 11-2 生成了 图 11-1，显示了巨大的差异，在我们的数据集中，男性获得了 858 个奖项中的 811 个。

##### 示例 11-2. 使用 Pandas 的集成绘图查看性别差异

```python
by_gender = df.groupby('gender')
by_gender.size().plot(kind='bar')
```

![dpj2 1101](img/dpj2_1101.png)

###### 图 11-1. 按性别划分的奖项数量

在 示例 11-2 中，由性别组的 `size` 方法生成的 `Series` 具有自己的集成 `plot` 方法，该方法将原始数字转换为图表：

```python
by_gender.size()
Out:
gender
female     47
male      811
dtype: int64
```

除了默认的折线图外，Pandas 的 `plot` 方法还接受一个 `kind` 参数，以选择其他可能的图表类型。其中更常用的有：

*   `bar` 或 `barh`（*h* 代表水平）用于条形图

*   `hist` 用于直方图

*   `box` 用于箱线图

*   `scatter` 用于散点图

你可以在[文档](http://pandas.pydata.org/pandas-docs/stable/visualization.xhtml#other-plots)中找到 Pandas 集成图表的完整列表，以及一些接受 `DataFrame` 和 `Series` 作为参数的 Pandas 绘图函数。

让我们扩展对性别差异的研究，并开始扩展我们的绘图知识。

# 性别差异

让我们按奖项类别分解 图 11-1 中显示的性别数字。Pandas 的 `groupby` 方法可以接受一个列列表进行分组，每个组可以通过多个键访问。

```python
by_cat_gen = df.groupby(['category','gender'])

by_cat_gen.get_group(('Physics', 'female'))[['name', 'year']] 
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO3-1)

使用 `category` 和 `gender` 键获取一个组。

```
Out:
                       name  year
269    Maria Goeppert-Mayer  1963
612  Marie Skłodowska-Curie  1903
```

使用 `size` 方法获取这些组的大小，返回一个带有 `MultiIndex` 的 `Series`，该索引按类别和性别标记值：

```python
by_cat_gen.size()
```

```
Out:
category                gender
Chemistry               female      4
                        male      167
Economics               female      1
                        male       74
...
Physiology or Medicine  female     11
                        male      191
dtype: int64
```

我们可以直接绘制这个多索引 `Series`，使用 `hbar` 作为 `kind` 参数来生成水平条形图。此代码生成 图 11-2：

```python
by_cat_gen.size().plot(kind='barh')
```

![dpj2 1102](img/dpj2_1102.png)

###### 图 11-2. 绘制多键组

图 11-2 有点粗糙，使得比较性别差异比应有的更困难。让我们着手改进图表，使这些差异更清晰。

## 展开组

图 11-2 不是最容易阅读的图表，即使我们改进了条形的排序。方便的是，Pandas `Series` 有一个很酷的 `unstack` 方法，它接受多个索引——在这种情况下是性别和类别——并分别将它们用作列和索引，以创建一个新的 `DataFrame`。绘制这个 `DataFrame` 会得到一个更实用的图表，因为它按性别比较奖项获得情况。以下代码生成 图 11-3：

```python
by_cat_gen.size().unstack().plot(kind='barh')
```

![dpj2 1103](img/dpj2_1103.png)

###### 图 11-3. 展开的组大小 Series

图 11-3 显示了男性和女性奖项数量之间的巨大差异。让我们使用 Pandas 生成一个图表，显示每个类别中女性获奖者的百分比，使数据更具体一些。我们还将按奖项数量对类别条进行排序。

首先，我们将展开 `by_cat_gen` 组以生成一个 `cat_gen_sz` 数据框：

```python
cat_gen_sz = by_cat_gen.size().unstack()
cat_gen_sz.head()
```

```
gender      female  male
category
Chemistry        4   167
Economics        1    74
Literature      13    93
Peace           16    87
Physics          2   199
```

为了演示目的，我们将分两个阶段进行 Pandas 操作，使用两个新列来存储我们的新数据。首先，我们将创建一个包含女性获奖者与总获奖者比例的列：

```python
cat_gen_sz['ratio'] = cat_gen_sz.female /\ 
                     (cat_gen_sz.female + cat_gen_sz.male)
cat_gen_sz.head()
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO4-1)

这个尴尬的斜杠是为了防止 Python 语法错误，但它是一个除法运算。

```
gender      female  male     ratio
category
Chemistry        4   167  0.023392
Economics        1    74  0.013333
Literature      13    93  0.122642
Peace           16    87  0.155340
Physics          2   199  0.009950
```

有了比例列，我们可以通过将该比例乘以 100 来创建一个包含女性获奖者百分比的列：



```
cat_gen_sz['female_pc'] = cat_gen_sz['ratio'] * 100
```

让我们将这些女性获奖者百分比绘制在水平条形图上，设置 x 轴上限为 100（%），并按奖项数量对类别进行排序：

```
cat_gen_sz = cat_gen_sz.sort_values(by='female_pc', ascending=True)
ax = cat_gen_sz[['female_pc']].plot(kind='barh')
ax.set_xlim([0, 100])
ax.set_xlabel('% of female winners')
```

你可以在图 11-4 中看到新图表，它清晰地展示了不同性别在奖项总数上的差异。

![dpj2 1104](img/dpj2_1104.png)

###### 图 11-4. 按奖项类别划分的女性获奖者百分比

忽略经济学——这个诺贝尔奖类别中近期且备受争议的新增项——图 11-4 显示，男性和女性获奖者数量差异最大的是物理学，仅有两位女性获奖者。让我们回顾一下她们是谁：

```
df[(df.category == 'Physics') & (df.gender == 'female')]\
    [['name', 'country','year']]
```

```
Out:
                       name    country  year
269    Maria Goeppert-Mayer  United States  1963
612  Marie Skłodowska-Curie         Poland  1903
```

虽然大多数人都听说过玛丽·居里——她实际上是四位荣获两次诺贝尔奖的杰出获奖者之一——但很少有人听说过玛丽亚·格佩特-梅耶。^(1) 鉴于鼓励女性投身科学的推动，这种无知令人惊讶。我希望我的可视化能让人们发现并了解一点关于玛丽亚·格佩特-梅耶的事迹。

## 历史趋势

看看近年来女性获奖者比例是否有任何增长会很有趣。一种可视化方式是使用随时间变化的分组条形图。让我们快速绘制一个图表，使用`unstack`方法，如图 11-3 所示，但使用年份和性别列。

```
by_year_gender = df.groupby(['year','gender'])
year_gen_sz = by_year_gender.size().unstack()
year_gen_sz.plot(kind='bar', figsize=(16,4))
```

图 11-5 中生成的图表难以阅读，仅具功能性。可以观察到女性获奖分布的趋势，但该图表存在许多问题。让我们利用 Matplotlib 和 Pandas 卓越的灵活性来修复它们。

![dpj2 1105](img/dpj2_1105.png)

###### 图 11-5. 按年份和性别划分的奖项

我们需要做的第一件事是减少 x 轴标签的数量。默认情况下，Matplotlib 会为条形图的每个条形或条形组添加标签，对于我们百年奖项数据来说，这会造成标签混乱。我们需要的是能够根据需要稀疏化轴标签数量的能力。在 Matplotlib 中有多种方法可以实现；我将演示我所发现最可靠的一种。这是你会想要重用的那种功能，因此将其放入一个专用函数中是合理的。示例 11-3 展示了一个用于减少 x 轴刻度数量的函数。

##### 示例 11-3. 减少 x 轴标签数量

```
def thin_xticks(ax, tick_gap=10, rotation=45):
    """ 稀疏化 x 轴刻度并调整旋转角度 """
    ticks = ax.xaxis.get_ticklocs() 
    ticklabels = [l.get_text()
                  for l in ax.xaxis.get_ticklabels()] 
    # 以 tick_gap（默认+10+）为间隔设置新的刻度位置和标签：
    ax.xaxis.set_ticks(ticks[::tick_gap])
    ax.xaxis.set_ticklabels(ticklabels[::tick_gap],
                            rotation=rotation) 
    ax.figure.show()
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO5-1)

获取 x 轴刻度的现有位置和标签，目前每个条形一个。

![2](img/#ch11.xhtml_co_exploring_data_with_pandas_CO5-3)

旋转标签以提高可读性，默认为向上对角线方向。

除了需要减少刻度数量外，图 11-5 中的 x 轴范围不连续，缺少了二战期间的 1939-1945 年，当时没有颁发诺贝尔奖。我们希望看到这样的间隔，因此需要手动设置 x 轴范围，以包含从诺贝尔奖开始至今的所有年份。

当前未堆叠的分组大小使用自动年份索引：

```
by_year_gender = df.groupby(['year', 'gender'])
by_year_gender.size().unstack()
Out:
gender  female  male
year
1901       NaN     6.0
1902       NaN     7.0
...
2014         2.0    11.0
[111 rows x 2 columns]
```

为了看到奖项分布中的任何间隔，我们只需用一个包含完整年份范围的索引重新索引这个`Series`：

```
new_index = pd.Index(np.arange(1901, 2015), name='year') 
by_year_gender = df.groupby(['year','gender'])
year_gen_sz = by_year_gender.size().unstack()
  .reindex(new_index) 
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO6-1)

这里我们创建了一个名为`year`的完整范围索引，覆盖所有诺贝尔奖年份。

![2](img/#ch11.xhtml_co_exploring_data_with_pandas_CO6-2)

我们用新的连续索引替换了原来的不连续索引。

图 11-5 的另一个问题是条形数量过多。虽然我们确实得到了并排的男性和女性条形，但看起来很杂乱，并且有混叠伪影。最好有专门的男性和女性图表，但采用堆叠方式以便于比较。我们可以使用在“坐标轴与子图”中看到的子图方法来实现这一点，使用 Pandas 数据但用我们的 Matplotlib 知识自定义图表。示例 11-4 展示了如何做到这一点，并生成了图 11-6 中的图表。

##### 示例 11-4. 按年份堆叠的性别奖项

```
new_index = pd.Index(np.arange(1901, 2015), name='year')
by_year_gender = df.groupby(['year','gender'])

year_gen_sz = by_year_gender.size().unstack().reindex(new_index)

fig, axes = plt.subplots(nrows=2, ncols=1, 
            sharex=True, sharey=True, figsize=(16, 8)) 

ax_f = axes[0]
ax_m = axes[1]

fig.suptitle('Nobel Prize-winners by gender', fontsize=16)

ax_f.bar(year_gen_sz.index, year_gen_sz.female) 
ax_f.set_ylabel('Female winners')

ax_m.bar(year_gen_sz.index, year_gen_sz.male)
ax_m.set_ylabel('Male winners')

ax_m.set_xlabel('Year')
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO7-1)

创建两个坐标轴，位于一个两（行）乘一（列）的网格上。

![2](img/#ch11.xhtml_co_exploring_data_with_pandas_CO7-2)

我们将共享 x 轴和 y 轴，这将使两个图表之间的比较更有意义。

![3](img/#ch11.xhtml_co_exploring_data_with_pandas_CO7-3)

我们为坐标轴的条形图（`bar`）方法提供连续的年份索引和未堆叠的性别列。

![dpj2 1106](img/dpj2_1106.png)

###### 图 11-6. 按年份和性别划分的奖项，位于两个堆叠的坐标轴上

因此，我们对性别分布调查的结论是存在巨大差异，但如图 11-6 所示，近年来略有改善。此外，由于经济学是一个异常值，差异在科学领域最为显著。考虑到女性获奖者数量相当少，这里没有更多可看的内容了。

现在让我们看看获奖的国家趋势，看看是否有任何有趣的发现可用于可视化。

## 国家趋势

观察国家趋势的明显起点是绘制获奖者的绝对数量。这在 Pandas 中用一行代码就能轻松完成，这里为了便于阅读而分行：

```
df.groupby('country').size().order(ascending=False)
        .plot(kind='bar', figsize=(12,4))
```

这生成了图 11-7，显示美国占据了奖项的最大份额。

绝对数量的奖项必然有利于人口众多的国家。让我们看看更公平的比较，可视化人均获奖情况。



![dpj2 1107](img/dpj2_1107.png)

###### 图 11-7\. 各国绝对获奖人数

## 人均获奖人数

绝对获奖人数必然有利于人口较多的国家，这就引出了一个问题：如果我们考虑人口规模，这些数字会如何变化？为了检验人均获奖情况，我们需要将绝对获奖人数除以人口规模。在"获取诺贝尔数据可视化的国家数据"一节中，我们从网上下载了一些国家数据并将其存储为 JSON 文件。现在让我们检索它，并用它来生成一个相对于人口规模的获奖情况图表。

首先，让我们获取国家分组的大小，以国家名称作为索引标签：

```
nat_group = df.groupby('country')
ngsz = nat_group.size()
ngsz.index
Out:
Index([u'Argentina', u'Australia', u'Austria', u'Azerbaijan',...])
```

现在，让我们将国家数据加载到一个`DataFrame`中，并回顾一下它包含的数据：

```
df_countries = pd.read_json('data/winning_country_data.json',\
                            orient='index')

df_countries.loc['Japan'] # 按名称索引的国家

Out:
gini                   38.1
name                  Japan
alpha3Code              JPN
area               377930.0
latlng        [36.0, 138.0]
capital               Tokyo
population        127080000
Name: Japan, dtype: object
```

我们的国家数据集已经按其`name`列建立了索引。如果我们向其添加`ngsz`国家分组大小`Series`（该`Series`也具有国家名称索引），两者将基于共享索引进行合并，从而为我们的国家数据添加一个新的`nobel_wins`列。然后，我们可以通过将其除以人口规模来使用这个新列创建`nobel_wins_per_capita`：

```
df_countries = df_countries.set_index('name')
df_countries['nobel_wins'] = ngsz
df_countries['nobel_wins_per_capita'] =\
    df_countries.nobel_wins / df_countries.population
```

我们现在只需要按新的`nobel_wins_per_cap`列对`df_countries` `DataFrame`进行排序，并绘制人均诺贝尔奖获奖情况，生成图 11-8。

```
df.countries.sort_values(by='nobel_wins_per_capita',\
    ascending=False).nobel_per_capita.plot(kind='bar',\
    figsize=(12, 4))
```

![dpj2 1108](img/dpj2_1108.png)

###### 图 11-8\. 各国人均获奖人数

这显示了加勒比海岛国圣卢西亚位居榜首。作为诺贝尔奖得主诗人[德里克·沃尔科特](https://en.wikipedia.org/wiki/Derek_Walcott)的故乡，其 17.5 万的小人口使其拥有很高的人均诺贝尔奖获奖数。

让我们通过筛选获奖超过两次的国家来看看较大国家的情况：

```
df_countries[df_countries.nobel_wins > 2]\
        .sort_values(by='nobel_wins_per_capita', ascending=False)\
        .nobel_wins_per_capita.plot(kind='bar')
```

图 11-9 中的结果显示，斯堪的纳维亚国家和瑞士的表现超出了其人口规模所预期的水平。

![dpj2 1109](img/dpj2_1109.png)

###### 图 11-9\. 各国人均获奖人数，筛选出获奖三次或以上的国家

将国家获奖统计指标从绝对数改为人均数会产生很大差异。现在让我们稍微细化一下搜索，重点关注奖项类别，从中寻找有趣的发现。

## 按类别划分的奖项

让我们深入研究一下绝对获奖数据，看看按类别的获奖情况。这需要按国家和类别列进行分组，获取这些分组的大小，展开结果`Series`，然后绘制结果`DataFrame`的列。首先，我们获取带有国家分组大小的类别：

```
nat_cat_sz = df.groupby(['country', 'category']).size()
.unstack()
nat_cat_sz
Out:
category     Chemistry  Economics  Literature  Peace  \...
country
Argentina            1        NaN         NaN      2
Australia          NaN          1           1    NaN
Austria              3          1           1      2
Azerbaijan         NaN        NaN         NaN    NaN
Bangladesh         NaN        NaN         NaN      1
```

然后，我们使用`nat_cat_sz` `DataFrame`为六个诺贝尔奖类别生成子图：

```
COL_NUM = 2
ROW_NUM = 3

fig, axes = plt.subplots(ROW_NUM, COL_NUM, figsize=(12,12))

for i, (label, col) in enumerate(nat_cat_sz.items()): 
    ax = axes[i//COL_NUM, i%COL_NUM] 
    col = col.order(ascending=False)[:10] 
    col = col.sort_values(ascending=True) 
    col.plot(kind='barh', ax=ax)
    ax.set_title(label)

plt.tight_layout() 
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO8-1)

`items`返回一个迭代器，用于以（列标签，列）元组形式返回`DataFrame`的列。

![2](img/#ch11.xhtml_co_exploring_data_with_pandas_CO8-2)

Python 3 引入了方便的[整数除法](https://stackoverflow.com/questions/183853/what-is-the-difference-between-and-when-used-for-division)运算符`//`，它返回除法结果向下取整的整数值。

![3](img/#ch11.xhtml_co_exploring_data_with_pandas_CO8-3)

`order`通过首先创建副本来对列的`Series`进行排序。它等同于`sort(inplace=False)`。

![4](img/#ch11.xhtml_co_exploring_data_with_pandas_CO8-4)

在切片出最大的十个国家后，我们现在反转顺序以制作条形图，该图从底部到顶部绘制，将最大的国家显示在顶部。

![5](img/#ch11.xhtml_co_exploring_data_with_pandas_CO8-5)

`tight_layout`应可防止子图之间的标签重叠。如果你在使用`tight_layout`时遇到任何问题，请参阅"标题和坐标轴标签"的结尾部分。

这将生成图 11-10 中的图表。

图 11-10 中几个有趣的发现是美国在经济学奖上的压倒性主导地位，反映了二战后的经济共识，以及法国在文学奖上的领先地位。

![dpj2 1110](img/dpj2_1110.png)

###### 图 11-10\. 按国家和类别划分的奖项

## 奖项分布的历史趋势

既然我们知道了按国家划分的总体奖项统计情况，那么奖项分布是否存在任何有趣的历史趋势？让我们用一些折线图来探索一下。

首先，让我们将默认字体大小增加到 20 磅，以使图表标签更易读：

```
plt.rcParams['font.size'] = 20
```

我们将要查看按年份和国家划分的奖项分布，因此我们需要一个基于这两列的新展开的`DataFrame`。与之前一样，我们添加一个`new_index`以提供连续的年份：

```
new_index = pd.Index(np.arange(1901, 2015), name='year')

by_year_nat_sz = df.groupby(['year', 'country'])\
    .size().unstack().reindex(new_index)
```

我们感兴趣的趋势是各国诺贝尔奖获奖人数的累计总和。我们可以进一步探索各个类别的趋势，但现在我们将查看所有类别的总和。Pandas 有一个方便的`cumsum`方法正是用于此目的。让我们获取美国列并绘制它：

```
by_year_nat_sz['United States'].cumsum().plot()
```

这将生成图 11-11 中的图表。

![dpj2 1111](img/dpj2_1111.png)

###### 图 11-11\. 美国获奖人数随时间变化的累计总和

折线图中的空白处是字段为`NaN`的地方，即美国没有获奖的年份。`cumsum`算法在此处返回`NaN`。让我们用零填充这些空白以消除间隙：

```
by_year_nat_sz['United States'].fillna(0)
    .cumsum().plot()
```

这将生成图 11-12 中显示的更清晰的图表。

![dpj2 1112](img/dpj2_1112.png)

###### 图 11-12\. 美国获奖人数随时间变化的累计总和

让我们将美国的获奖率与世界其他地区进行比较：



```
by_year_nat_sz = df.groupby(['year', 'country'])
    .size().unstack().fillna(0)

not_US = by_year_nat_sz.columns.tolist() 
not_US.remove('United States')

by_year_nat_sz['Not US'] = by_year_nat_sz[not_US].sum(axis=1) 
ax = by_year_nat_sz[['United States', 'Not US']]\
    .cumsum().plot()
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO9-1)

获取国家列名列表并移除美国。

![2](img/#ch11.xhtml_co_exploring_data_with_pandas_CO9-2)

使用我们的非美国国家名称列表创建一个`'Not_US'`列，该列是`not_US`列表中所有国家奖项的总和。

此代码生成如图 11-13 所示的图表。

![dpj2 1113](img/dpj2_1113.png)

###### 图 11-13\. 美国与世界其他地区的奖项对比

其中`'Not_US'`的奖项数量在奖项年份中显示出稳步增长，而美国则在第二次世界大战结束前后显示出快速增长。让我们进一步调查这一点，看看地区差异。我们将重点关注北美、欧洲和亚洲的两三个最大获奖者：

```
by_year_nat_sz = df.groupby(['year', 'country'])\
    .size().unstack().reindex(new_index).fillna(0)

regions = [ 
    {'label':'N. America',
      'countries':['United States', 'Canada']},
    {'label':'Europe',
     'countries':['United Kingdom', 'Germany', 'France']},
    {'label':'Asia',
     'countries':['Japan', 'Russia', 'India']}
]

for region in regions: 
    by_year_nat_sz[region['label']] =\
        by_year_nat_sz[region['countries']].sum(axis=1)

by_year_nat_sz[[r['label'] for r in regions]].cumsum()\
  .plot() 
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO10-1)

我们通过选择三个大洲中最大的两三个获奖者创建的洲际国家列表。

![2](img/#ch11.xhtml_co_exploring_data_with_pandas_CO10-2)

为`regions`列表中的每个`dict`创建一个带有地区标签的新列，对其`countries`成员求和。

![3](img/#ch11.xhtml_co_exploring_data_with_pandas_CO10-3)

绘制所有新地区列的累积和。

这给出了图 11-14 中的图表。亚洲的奖项数量多年来略有增加，但值得注意的主要一点是北美在 1940 年代中期左右奖项的巨大增加，在 1980 年代中期左右在总奖项上超过了衰落的欧洲。

![dpj2 1114](img/dpj2_1114.png)

###### 图 11-14\. 按地区划分的历史奖项趋势

让我们通过总结 16 个最大获奖者（不包括异常值美国）的奖项率来扩展先前国家图表的细节：

```
COL_NUM = 4
ROW_NUM = 4

by_nat_sz = df.groupby('country').size()
by_nat_sz.sort_values(ascending=False,\
    inplace=True)  

fig, axes = plt.subplots(COL_NUM, ROW_NUM,\ 
    sharex=True, sharey=True, 
    figsize=(12,12))

for i, nat in enumerate(by_nat.index[1:17]): 
    ax = axes[i/COL_NUM, i%ROW_NUM]
    by_year_nat_sz[nat].cumsum().plot(ax=ax) 
    ax.set_title(nat)
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO11-1)

将我们的国家组从最高到最低的获奖数量进行排序。

![2](img/#ch11.xhtml_co_exploring_data_with_pandas_CO11-2)

获取一个 4×4 的坐标轴网格，共享 x 轴和 y 轴以进行标准化比较。

![3](img/#ch11.xhtml_co_exploring_data_with_pandas_CO11-4)

从第二行（1）开始枚举排序后的索引，排除美国（0）。

![4](img/#ch11.xhtml_co_exploring_data_with_pandas_CO11-5)

选择`nat`国家名称列，并在网格坐标轴`ax`上绘制其奖项的累积和。

这产生了图 11-15，显示了一些国家如日本、澳大利亚和以色列在历史上呈上升趋势，而其他国家则趋于平缓。

![dpj2 1115](img/dpj2_1115.png)

###### 图 11-15\. 美国之后 16 个最大国家获奖者的奖项率

总结国家奖项率随时间变化的另一种好方法是使用热力图，并将总数按十年划分。Seaborn 库提供了一个很好的热力图。让我们导入它并使用其`set`方法通过缩放来增加其标签的字体大小：

```
import seaborn as sns

sns.set(font_scale = 1.3)
```

将数据分成块也称为[*分箱*](https://en.wikipedia.org/wiki/Data_binning)，因为它创建了数据的*箱*。Pandas 有一个方便的`cut`方法专门用于这项工作，它接受一列连续值——在我们的例子中是诺贝尔奖年份——并返回指定大小的范围。你可以将`DataFrame`的`groupby`方法与`cut`的结果一起提供，它将按索引值的范围进行分组。以下代码生成图 11-16。

```
bins = np.arange(df.year.min(), df.year.max(), 10) 

by_year_nat_binned = df.groupby('country',\
    [pd.cut(df.year, bins, precision=0)])\ 
    .size().unstack().fillna(0)

plt.figure(figsize=(8, 8))

sns.heatmap(\
  by_year_nat_binned[by_year_nat_binned.sum(axis=1) > 2],\ 
  cmap='rocket_r') 
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO12-1)

获取我们从 1901 年开始的十年分箱范围（1901, 1911, 1921…）。

![2](img/#ch11.xhtml_co_exploring_data_with_pandas_CO12-2)

使用`bins`范围并将`precision`设置为`0`以获得整数年份，将我们的诺贝尔奖年份切割成十年。

![3](img/#ch11.xhtml_co_exploring_data_with_pandas_CO12-3)

在绘制热力图之前，我们筛选出拥有超过两个诺贝尔奖的国家。

![4](img/#ch11.xhtml_co_exploring_data_with_pandas_CO12-4)

我们使用连续的*rocket_r*热力图来突出差异。查看所有 Pandas 调色板[这里](https://seaborn.pydata.org/tutorial/color_palettes.xhtml)。

图 11-16 捕捉到了一些有趣的趋势，例如俄罗斯在 1950 年代的短暂繁荣，在 1980 年代左右逐渐消失。

既然我们已经调查了诺贝尔奖国家，让我们把注意力转向个人获奖者。我们能利用手头的数据发现关于他们的任何有趣的事情吗？

![dpj2 1116](img/dpj2_1116.png)

###### 图 11-16\. 按十年划分的国家诺贝尔奖数量

# 获奖者的年龄和预期寿命

我们拥有所有获奖者的出生日期和其中 559 人的死亡日期。结合他们获奖的年份，我们拥有相当多的个人数据可供挖掘。让我们研究获奖者的年龄分布，并尝试了解获奖者的寿命。

## 获奖时的年龄

在第 9 章中，我们通过从获奖年份中减去获奖者的年龄，为诺贝尔奖数据集添加了一个`'award_age'`列。一个快速简便的方法是使用 Pandas 的直方图来评估这种分布：

```
df['award_age'].hist(bins=20)
```

这里我们要求年龄数据被分成 20 个箱。这产生了图 11-17，显示 60 岁出头是获奖的黄金时期，如果你在 100 岁之前还没有获奖，那可能就不会发生了。注意 20 岁左右的异常值，那是 17 岁的和平奖获得者[马拉拉·优素福扎伊](https://en.wikipedia.org/wiki/Malala_Yousafzai)。

![dpj2 1117](img/dpj2_1117.png)

###### 图 11-17\. 获奖时的年龄分布

我们可以使用 Seaborn 的`displot`来更好地了解分布，在直方图上添加核密度估计（KDE）^(2)。以下单行代码产生图 11-18，显示我们的黄金时期在 60 岁左右：

```
sns.displot(df['award_age'], kde=True, height=4, aspect=2)
```

![dpj2 1118](img/dpj2_1118.png)

###### 图 11-18\. 叠加了 KDE 的获奖时年龄分布
```



[箱线图](https://en.wikipedia.org/wiki/Box_plot)是可视化连续数据的好方法，它展示了四分位数：第一和第三四分位数标记了箱体的边缘，第二四分位数（或中位数）标记了箱内的线。通常，如图 11-19 所示，水平端线（称为须端）表示数据的最大值和最小值。让我们使用 Seaborn 的箱线图，并按性别划分奖项：

```python
sns.boxplot(df, x='gender', y='award_age')
```

这将生成图 11-19，该图显示按性别划分的分布相似，女性的平均年龄略低。请注意，由于女性获奖者人数少得多，她们的统计数据存在更大的不确定性。

![dpj2 1119](img/dpj2_1119.png)

###### 图 11-19\. 按性别划分的获奖者年龄

Seaborn 相当不错的 `violinplot` 将传统的箱线图与核密度估计相结合，提供了按年龄和性别划分的更精细视图。以下代码生成图 11-20。

```python
sns.violinplot(data=df, x='gender', y='award_age')
```

![dpj2 1120](img/dpj2_1120.png)

###### 图 11-20\. 按性别划分的奖项年龄分布小提琴图

## 获奖者的预期寿命

现在，让我们通过从诺贝尔奖获得者的出生日期中减去可用的死亡日期来研究他们的寿命。我们将把这些数据存储在一个新的 `'age_at_death'` 列中：

```python
df['age_at_death'] = (df.date_of_death - df.date_of_birth)\
                     .dt.days/365 
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO13-1)

`datetime64` 数据可以以合理的方式进行加减，生成一个 Pandas `timedelta` 列。我们可以使用其 `dt` 方法获取以天为单位的间隔，然后除以 365 得到以浮点数表示的死亡年龄。

我们复制 `'age_at_death'` 列，^(3) 移除所有空的 `NaN` 行。然后可以使用它来制作图 11-21 所示的直方图和 KDE。

```python
age_at_death = df[df.age_at_death.notnull()].age_at_death 

sns.displot(age_at_death, bins=40, kde=True, aspect=2, height=4)
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO14-1)

移除所有 `NaN` 以清理数据并减少绘图错误（例如，`distplot` 在遇到 `NaN` 时会失败）。

![dpj2 1121](img/dpj2_1121.png)

###### 图 11-21\. 诺贝尔奖获得者的预期寿命

图 11-21 显示诺贝尔奖获得者是一群寿命非常长的人，平均年龄在 80 岁出头。考虑到绝大多数获奖者是男性，而普通人群中男性的平均预期寿命明显低于女性^(4)，这一点就更加令人印象深刻。造成这种长寿的一个因素是我们之前看到的选择偏差。诺贝尔奖获得者通常要到 50 多岁和 60 多岁才会获得表彰，这排除了那些在有机会获得认可之前就去世的亚群体，从而推高了寿命数据。

图 11-21 显示了一些获奖者中的百岁老人。让我们找出他们：

```python
df[df.age_at_death > 100][['name', 'category', 'year']]
Out:
                     name                category  year
101          Ronald Coase               Economics  1991
328   Rita Levi-Montalcini  Physiology or Medicine 1986
```

现在，让我们叠加几个 KDE 来显示男性和女性获奖者死亡率的差异：

```python
df_temp = df_temp[df.age_at_death.notnull()] 
sns.kdeplot(df_temp[df_temp.gender == 'male']
    .age_at_death, shade=True, label='male')
sns.kdeplot(df_temp[df_temp.gender == 'female']
    .age_at_death, shade=True, label='female')

plt.legend()
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO15-1)

创建一个仅包含有效 `'age_at_death'` 字段的 `DataFrame`。

这将生成图 11-22，该图在考虑到女性获奖者数量较少且分布更平坦的情况下，显示男性和女性的平均值接近。女性诺贝尔奖获得者的寿命似乎比普通人群中的女性相对更短。

![dpj2 1122](img/dpj2_1122.png)

###### 图 11-22\. 按性别划分的诺贝尔奖获得者预期寿命

小提琴图提供了另一个视角，如图 11-23 所示。

```python
sns.violinplot(data=df, x='gender', y='age_at_death',\
               aspect=2, height=4)
```

![dpj2 1123](img/dpj2_1123.png)

###### 图 11-23\. 按性别划分的获奖者预期寿命

## 预期寿命随时间增长

让我们进行一点历史人口统计分析，看看诺贝尔奖获得者的出生日期与他们的预期寿命之间是否存在相关性。我们将使用 Seaborn 的 `lmplot` 之一来提供散点图和带有置信区间的线性拟合（参见“Seaborn”）。

```python
df_temp = df[df.age_at_death.notnull()] 
data = pd.DataFrame( 
    {'age at death':df_temp.age_at_death,
     'date of birth':df_temp.date_of_birth.dt.year})
sns.lmplot(data=data, x='date of birth', y='age at death',
  height=6, aspect=1.5)
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO16-1)

创建一个临时 `DataFrame`，移除所有没有 `'age_at_death'` 字段的行。

![2](img/#ch11.xhtml_co_exploring_data_with_pandas_CO16-2)

创建一个新的 `DataFrame`，仅包含来自精炼后的 `df_temp` 的两个相关列。我们仅从 `date_of_birth` 中获取年份，使用其 [`dt` 访问器](http://pandas.pydata.org/pandas-docs/stable/basics.xhtml#basics-dt-accessors)。

这将生成图 11-24，显示在奖项存续期间，预期寿命增加了大约十年。

![dpj2 1124](img/dpj2_1124.png)

###### 图 11-24\. 出生日期与死亡年龄的相关性

# 诺贝尔奖获得者的迁移

在第 9 章清理我们的诺贝尔奖数据集时，我们发现了记录获奖者出生地和获奖时所在国家的重复条目。我们保留了这些条目，这给了我们 104 位获奖时所在国家与出生国不同的获奖者。这里有什么故事可讲吗？

一种可视化获奖者从出生国到其移居国的迁移模式的好方法是使用热力图来显示所有 `born_in`/`country` 对。以下代码生成图 11-25 中的热力图：

```python
by_bornin_nat = df[df.born_in.notnull()].groupby(\ 
    ['born_in', 'country']).size().unstack()
by_bornin_nat.index.name = 'Born in' 
by_bornin_nat.columns.name = 'Moved to'
plt.figure(figsize=(12, 12))

ax = sns.heatmap(by_bornin_nat, vmin=0, vmax=8, cmap="crest",\ 
                 linewidth=0.5)
ax.set_title('The Nobel Diaspora')
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO17-1)

选择所有具有 `'born_in'` 字段的行，并根据此字段和国家列进行分组。

![2](img/#ch11.xhtml_co_exploring_data_with_pandas_CO17-2)

我们重命名行索引和列名，使其更具描述性。

![3](img/#ch11.xhtml_co_exploring_data_with_pandas_CO17-3)

Seaborn 的 `heatmap` 尝试为数据设置正确的边界，但在这种情况下，我们必须手动调整限制（`vmin` 和 `vmax`）才能看到所有单元格。



图 11-25 展示了一些有趣的模式，它们讲述了一个关于迫害与庇护的故事。首先，美国是诺贝尔奖得主迁移的主要接收国，其次是英国。请注意，两国最大的群体（除了来自加拿大的跨境流动）都来自德国。意大利、匈牙利和奥地利是接下来最大的群体。审视这些群体中的个人，可以发现大多数人是在二战前夕，随着反犹法西斯政权的兴起和对犹太少数群体的迫害加剧而被迫流离失所的。

![dpj2 1125](img/dpj2_1125.png)

###### 图 11-25\. 诺贝尔奖得主流散图

举个例子，所有四位从德国移居英国的诺贝尔奖得主都是具有犹太血统的德国研究科学家，他们因纳粹上台而迁移：

```
df[(df.born_in == 'Germany') & (df.country == 'United Kingdom')]
    [['name', 'date_of_birth', 'category']]

Out:
                    name date_of_birth                category
119  Ernst Boris Chain    1906-06-19  Physiology or Medicine
484   Hans Adolf Krebs    1900-08-25  Physiology or Medicine
486           Max Born    1882-12-11                 Physics
503       Bernard Katz    1911-03-26  Physiology or Medicine
```

恩斯特·鲍里斯·钱恩开创了青霉素的工业化生产。汉斯·克雷布斯发现了克雷布斯循环，这是生物化学领域最重要的发现之一，它调节着细胞的能量产生。马克斯·玻恩是量子力学的先驱之一，而伯纳德·卡茨揭示了神经元中突触连接的基本特性。

在获奖的移民中，有许多这样杰出的名字。一个有趣的发现是，部分获奖者曾是著名的 [儿童运输行动](https://en.wikipedia.org/wiki/Kindertransport) 的一部分，这是一项有组织的救援行动，发生在二战爆发前九个月，将来自德国、奥地利、捷克斯洛伐克和波兰的 10,000 名犹太儿童运送到英国。这些孩子中，有四位后来获得了诺贝尔奖。

# 总结

在本章中，我们探索了诺贝尔奖数据集，深入研究了性别、类别、国家和年份（获奖年份）等关键领域，寻找有趣的故事和趋势，以便我们能够讲述或通过可视化呈现。我们使用了大量的 Matplotlib（通过 Pandas）和 Seaborn 图表，从基础的条形图到更复杂的统计摘要图，如小提琴图和热力图。掌握这些工具以及 Python 图表库中的其他工具，将使你能够快速把握数据集的特征，这是围绕数据构建可视化的前提。我们在数据中发现了足够多的故事，足以支撑一个网络可视化项目。在下一章中，我们将构思并设计这样一个诺贝尔奖得主可视化项目，精选本章中获得的精华。

^(1) 据我所知，无论是在私下还是在演讲听众中，我问过的人都不知道*另一位*女性诺贝尔物理学奖得主的名字。

^(2) 详情请参阅 [维基百科](https://en.wikipedia.org/wiki/Kernel_density_estimation)。本质上，数据被平滑处理并推导出概率密度函数。

^(3) 我们忽略了闰年以及其他从天数推导年份时微妙而复杂的因素。

^(4) 根据国家不同，这大约是 5-6 年。一些统计数据请参阅 [Our World in Data](https://ourworldindata.org/why-do-women-live-longer-than-men)。

# 第四部分. 数据交付

在本书的这一部分，我们将看到如何将我们精心挑选、清洗和探索过的诺贝尔奖数据集交付到浏览器中，在那里 JavaScript 和 D3 将把它转化为引人入胜的交互式可视化（参见 图 IV-1）。

使用像 Python 这样的通用库的好处在于，你可以用几行极其简洁的代码轻松搭建一个网络服务器，也可以使用强大的数据处理库来挖掘数据。

我们工具链中的关键服务器工具是 Flask，Python 强大而轻量级的网络框架。在 第 12 章 中，我们将看到如何静态（提供系统文件）和动态地提供数据，动态提供通常是指根据请求指定的数据库选择。在 第 13 章 中，我们将看到两个基于 Flask 的库如何使创建 RESTful Web API 变成几行 Python 代码的工作。

![dpj2 p426](img/dpj2_p426.png)

###### 图 IV-1\. 数据交付

### 提示

你可以在 [本书的 Github 仓库](https://github.com/Kyrand/dataviz-with-python-and-js-ed-2) 中找到本书这一部分的代码。

# 第 12 章. 数据交付

第 6 章 展示了如何使用网络爬虫从网上抓取你感兴趣的数据。我们使用 Scrapy 获取了一个诺贝尔奖得主数据集，然后在 第 9 章 和 第 11 章 中，我们使用 Pandas 清洗和探索了诺贝尔奖数据集。

本章将向你展示如何使用我们的诺贝尔奖数据集作为示例，从 Python 服务器静态或动态地将数据交付到客户端/浏览器上的 JavaScript。这些数据以 JSON 格式存储，由一个诺贝尔奖得主对象列表组成，如 示例 12-1 所示。

##### 示例 12-1\. 我们的诺贝尔奖 JSON 数据，经过抓取和清洗

```
[
  {
    "category": "Physiology or Medicine",
    "country": "Argentina",
    "date_of_birth": "1927-10-08T00:00:00.000Z",
    "date_of_death": "2002-03-24T00:00:00.000Z",
    "gender": "male",
    "link": "http:\/\/en.wikipedia.org\/wiki\/C%C3%A9sar_Milstein",
    "name": "C\u00e9sar Milstein",
    "place_of_birth": "Bah\u00eda Blanca ,  Argentina",
    "place_of_death": "Cambridge , England",
    "text": "C\u00e9sar Milstein , Physiology or Medicine, 1984",
    "year": 1984,
    "award_age": 57,
    "born_in": "",
    "bio_image": "full/6bf65058d573e07b72231407842018afc98fd3ea.jpg",
    "mini_bio": "<p><b>César Milstein</b>, <a href='http://en.w..."
  }
  ['...']
]
```

与本书其余部分一样，重点将放在尽量减少网络开发的工作量上，以便你可以专注于用 JavaScript 构建网络可视化。

### 提示

一个很好的经验法则是，尽可能多地使用 Python 进行数据操作——这比在 JavaScript 中进行等效操作要轻松得多。因此，交付的数据应尽可能接近其最终被使用的格式（即，对于 D3，这通常是一个对象的 JSON 数组，例如我们在 第 9 章 中生成的那个）。

## 提供数据

你需要一个网络服务器来处理来自浏览器的 HTTP 请求，用于构建网页的初始静态 HTML 和 CSS 文件，以及任何后续用于数据的 AJAX 请求。在开发过程中，这个服务器通常运行在 localhost 的某个端口上（在大多数系统上，其 IP 地址为 127.0.0.1）。按照惯例，一个 *index.xhtml* HTML 文件用于初始化网站，或者在我们的情况下，用于构成我们网络可视化的 [单页应用程序 (SPA)](http://bit.ly/1Yyc364)。



使用单行服务器来托管你的 SPA（单页应用）对于可视化原型设计和勾勒想法来说或许足够，但它无法让你控制即使是基本的服务器功能，例如 URL 路由或使用动态模板。幸运的是，Python 有一个很棒的小型 Web 服务器，它提供了 Web 可视化所需的所有功能，同时又不牺牲我们最小化 Python 处理数据与 JavaScript 可视化杰作之间样板代码的目标。Flask 就是这个值得一提的迷你 Web 服务器，它是我们精选工具链中一个值得添加的组件。

## 组织你的 Flask 文件

如何组织项目文件是教程等资料中经常被忽略但非常有用的信息之一，可能是因为这很容易变得主观，而且归根结底是个人偏好。尽管如此，良好的文件组织确实能带来回报，尤其是在你开始协作的时候。

图 12-1 粗略展示了当你从使用标记为`basic`的单行服务器的基础数据可视化 JavaScript 原型，过渡到标记为`basic+`的更复杂项目，再到标记为`flask_project`的典型简单 Flask 设置时，你的文件应该放置的位置。

![dpj2 1201](img/dpj2_1201.png)

###### 图 12-1\. 组织你的服务器项目文件

文件组织的关键在于一致性。将文件位置内化到你的程序性记忆中会大有帮助。

## 使用 Flask 提供数据

如果你使用的是 Python 的 Anaconda 包（参见第 1 章），那么 Flask 已经可用了。否则，一个简单的`pip`安装应该就能让它可用：

```
$ pip install Flask
```

有了 Flask 模块，我们可以用几行代码设置一个服务器来提供通用的编程问候语：

```
# server.py
from flask import Flask
app = Flask(__name__)

@app.route("/") 
def hello():
    return "Hello World!"

if __name__ == "__main__":
    app.run(port=8000, debug=True) 
```

![1](img/#ch12.xhtml_co_delivering_the_data_CO1-1)

Flask 路由允许你引导网络流量。这是根路由（即，[`http://localhost:8000`](http://localhost:8000)）。

![2](img/#ch12.xhtml_co_delivering_the_data_CO1-2)

设置服务器运行的本地主机端口（默认 5000）。在调试模式下，Flask 会向屏幕提供有用的日志，并在发生错误时提供基于浏览器的报告。

现在，只需进入包含`nobel_viz.py`的目录并运行该模块：

```
$ python server.py
 * Serving Flask app 'server' (lazy loading)
 * Environment: production
   WARNING: This is a development server. Do not use it in a production deployment.
   Use a production WSGI server instead.
 * Debug mode: off
 * Running on http://127.0.0.1:8000/ (Press CTRL+C to quit)
```

你现在可以打开你选择的网页浏览器，查看图 12-2 中显示的明确结果。

![dpj2 1202](img/dpj2_1202.png)

###### 图 12-2\. 一个发送到浏览器的简单消息

![dpj2 1203](img/dpj2_1203.png)

###### 图 12-3\. 从`testj2.xhtml`模板渲染的获奖者列表

正如我们将在“使用 Flask API 处理动态数据”中看到的，使用 Flask 路由进行模式匹配使得部署简单的 Web API 变得轻而易举。使用模板生成动态网页也很容易，如图 12-4 所示。模板在可视化中可用于在服务器端组合本质上静态的 HTML 页面，但通常你会提供一个简单的 HTML 骨架，以便用 JavaScript 构建可视化。由于可视化是在 JavaScript 中配置的，服务器的主要工作（除了提供启动过程所需的静态文件）是与浏览器和 JavaScript AJAX 请求动态协商数据（通常是提供数据）。

![dpj2 1204](img/dpj2_1204.png)

###### 图 12-4\. (1) 使用`message`变量创建网页的`index.xhtml`模板，然后 (2) 将其发送到浏览器

Flask 完全能够提供完整的网站，具有强大的 HTML 模板、用于模块化大型网站并支持常见使用模式的[蓝图](http://bit.ly/1WRJnpp)，以及大量有用的插件和扩展。[这里](https://flask.palletsprojects.com/en/2.2.x/)是学习更多内容的良好起点，API 的具体细节可以[在这里](https://flask.palletsprojects.com/en/2.2.x/#api-reference)找到。以单页应用为特征的大多数 Web 可视化不需要服务器端提供太多花哨的功能来交付必要的静态文件。我们对 Flask 的主要兴趣在于它能够提供简单、高效的数据服务器，只需几行 Python 代码即可提供强大的 RESTful Web API。但在深入探讨数据 API 之前，让我们先看看如何交付和使用基于文件的数据资产，例如`JSON`和`CSV`文件。

# 交付数据文件

许多不需要动态配置数据开销的网站选择以*静态*形式提供其数据，这本质上意味着所有 HTML 文件，以及关键的数据（通常是 JSON 或 CSV 格式），都作为文件存在于服务器的文件系统上，无需例如调用数据库即可交付。

静态页面易于缓存，这意味着它们的交付速度可以快得多。它也可能更安全，因为那些数据库调用可能是恶意黑客的常见攻击向量（例如，[注入攻击](https://en.wikipedia.org/wiki/SQL_injection)）。这种速度和安全性提升所付出的代价是灵活性的丧失。局限于一组预组装的页面意味着禁止可能需要多变量数据组合的用户交互。

对于新兴的数据可视化者来说，提供静态数据具有吸引力。你可以轻松创建一个独立项目，无需 Web API，并且能够将你的作品（进行中）作为包含 HTML、CSS 和 JSON 文件的单个文件夹交付。

使用静态文件的数据驱动 Web 可视化的最简单示例可能是在[`http://bl.ocks.org/mbostock`](http://bl.ocks.org/mbostock)上看到的许多酷炫的 D3 示例。^(1) 它们遵循与我们在“带占位符的基础页面”中讨论的基础页面类似的结构。虽然示例使用`<script>`和`<style>`标签将 JavaScript 和 CSS 嵌入 HTML 页面，但我建议将 CSS 和 JavaScript 放在单独的文件中，这样你可以获得格式感知编辑器和更轻松调试的优势。

示例 12-2 展示了这样一个带有`<h2>`和`<div>`数据占位符以及加载本地`script.js`文件的`<script>`标签的`index.xhtml`基础页面。由于我们只设置`font-family`样式，我们将在页面内联 CSS。将我们的`nobel_winners.json`数据集放在`data`子目录中，这给出了我们以下文件结构：

```
viz
├── data
│   └── nobel_winners.json
├── index.xhtml
└── script.js
```

##### 示例 12-2\. 带有数据占位符的基础 HTML 页面

```
<!DOCTYPE html>
<meta charset="utf-8">

<style>
  body{ font-family: sans-serif; }
</style>

<h2 id='data-title'></h2>
<div id='data'>
    <pre></pre>
</div>

<script src="lib/d3.v7.min.js"></script>
<script src="script.js"></script>
```



这些示例的静态数据文件由一个位于 `data` 子目录中的单一 JSON 文件（`nobel_winners.json`）组成。要使用这些数据，需要通过 JavaScript [AJAX](https://en.wikipedia.org/wiki/Ajax_%28programming%29) 调用我们的服务器。D3 提供了便捷的库来执行 AJAX 调用，其中 D3 针对特定格式的 `json`、`csv` 和 `tsv` 方法对网络可视化工具来说更为方便。示例 12-3 展示了如何使用 D3 的 `json` 方法通过回调函数加载数据。在底层，D3 使用 JavaScript 的 [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) 来获取数据。这会返回一个 JavaScript [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)，可以通过其 `then` 方法来解析，除非发生错误，否则会返回数据。

##### 示例 12-3. 使用 D3 的 json 方法加载数据

```
d3.json("data/nobel_winners_cleaned.json")
  .then((data) => {
  d3.select("h2#data-title").text("All the Nobel-winners");
  d3.select("div#data pre").html(JSON.stringify(data, null, 4)); 
});
```

![1](img/#ch12.xhtml_co_delivering_the_data_CO2-1)

JavaScript 的 [`JSON.stringify`](https://mzl.la/1WRMJZu) 方法是美化 JavaScript 对象以供输出的便捷方式。这里我们插入一些空格，将输出缩进四个空格。

如果你在 `viz` 目录中运行一个单行服务器（例如 `python -m http.server`），并在网页浏览器中打开本地主机页面，你应该会看到类似 图 12-5 的内容，表明数据已成功传递给 JavaScript，准备进行可视化。

![dpj2 1205](img/dpj2_1205.png)

###### 图 12-5. 将 JSON 传递到浏览器

我们使用的 `nobel_winners.json` 数据集并不特别大，但如果我们开始添加传记正文或其他文本数据，它很容易增长到会占用可用浏览器带宽并开始让用户不耐烦等待的大小。限制加载时间的一个策略是根据某个维度将数据分解为子集。用我们的数据实现这一点的一个明显方法是按国家存储获奖者。几行 Pandas 代码就能完成创建合适 `data` 目录的工作：

```
import pandas as pd

df_winners = pd.read_json('data/nobel_winners.json')

for name, group in df_winners.groupby('country'): 
    group.to_json('data/winners_by_country' + name + '.json',\
                  orient='records')
```

![1](img/#ch12.xhtml_co_delivering_the_data_CO3-1)

按 `country` 对获奖者 `DataFrame` 进行分组，并遍历组名和成员。

这应该会给我们一个 `winners_by_country` `data` 子目录：

```
$ ls data/winners_by_country
Argentina.json  Azerbaijan.json      Canada.json
Colombia.json   Czech Republic.json  Egypt.json  ...
```

我们现在可以使用一个专门定制的小函数按国家使用数据：

```
let loadCountryWinnersJSON = function (country) {
    d3.json("data/winners_by_country/" + country + ".json")
      .then(function (data) {
        d3.select("h2#data-title").text(
          "All the Nobel-winners from " + country
        );
        d3.select("div#data pre").html(JSON.stringify(data, null, 4));
      })
      .catch((error) => console.log(error));
  };
```

以下函数调用将选择所有澳大利亚诺贝尔奖获得者，生成 图 12-6：

```
loadCountryWinnersJSON('Australia');
```

![dpj2 1206](img/dpj2_1206.png)

###### 图 12-6. 按国家选择获奖者

对于合适的可视化，按国家选择获奖者的能力可以减少数据带宽和随后的延迟，但如果我们想要按年份或性别选择获奖者呢？每个维度的划分（分类的、时间的等）都需要自己的子目录，这会造成文件混乱以及随之而来的所有管理工作。如果我们想要对数据进行细粒度的请求（例如，2000 年以来的所有美国获奖者）呢？此时我们需要一个能够动态响应此类请求的数据服务器，通常由用户交互驱动。下一节将向你展示如何开始使用 Flask 构建这样一个服务器。

# 使用 Flask API 的动态数据

通过 JSON 或 CSV 文件向网页传递数据是网络上许多最令人印象深刻的数据可视化示例的基础，非常适合小型演示和原型。但这种形式存在限制，最明显的是可以实际传递的数据集大小。随着数据集大小的增加，文件开始达到兆字节级别，页面加载速度变慢，用户每次看到加载动画都会增加挫败感。对于许多数据可视化，特别是仪表板或探索性图表，根据需要并响应用户界面生成的用户请求来传递数据是有意义的。对于这种数据传递，一个小型数据服务器通常非常适合这项工作，而 Python 的 Flask 拥有你构建这样一个服务器所需的一切。

如果我们动态传递数据，我们将需要某种 API 来使我们的 JavaScript 能够请求数据。

## 使用 Flask 构建一个简单的数据 API

使用 `dataset`（参见 “使用 Dataset 进行更简单的 SQL”），我们可以轻松地将 [链接待定] 适配到 SQL 数据库。这里我们为了方便使用 Dataset 和专门的 JSON 编码器（参见 示例 3-2）将 Python 日期时间转换为 JSON 友好的 ISO 字符串。

```
# server_sql.py
from flask import Flask, request, abort
import dataset
import json
import datetime

app = Flask(__name__)
db = dataset.connect('sqlite:///data/nobel_winners.db')

@app.route('/api/winners')
def get_country_data():
    print 'Request args: ' + str(dict(request.args))
    query_dict = {}
    for key in ['country', 'category', 'year']: 
        arg = request.args.get(key) 
        if arg:
            query_dict[key] = arg

    winners = list(db['winners'].find(**query_dict)) 
    if winners:
        return dumps(winners)
    abort(404) # resource not found

class JSONDateTimeEncoder(json.JSONEncoder): 
    def default(self, obj):
        if isinstance(obj, (datetime.date, datetime.datetime)):
            return obj.isoformat()
        else:
            return json.JSONEncoder.default(self, obj)

def dumps(obj):
    return json.dumps(obj, cls=JSONDateTimeEncoder)

if __name__=='__main__':
    app.run(port=8000, debug=True)
```

![1](img/#ch12.xhtml_co_delivering_the_data_CO4-1)

将我们的数据库查询限制在此列表中的键。

![2](img/#ch12.xhtml_co_delivering_the_data_CO4-2)

`request.args` 使我们能够访问请求的参数（例如 `'?country=Australia&category=Chemistry'`）。

![3](img/#ch12.xhtml_co_delivering_the_data_CO4-3)

`dataset` 的 `find` 方法要求我们的参数字典使用 `**` 解包（即 `find(country='Australia', category='Literature')`）。我们将迭代器转换为列表，准备进行序列化。

![4](img/#ch12.xhtml_co_delivering_the_data_CO4-4)

这是 示例 3-2 中详述的专门 JSON 编码器。

我们可以在启动服务器（`python server_sql.py`）后使用 CURL 测试这个小 API。让我们获取所有日本物理学奖获得者：

```
$ curl -d category=Physics -d country=Japan
  --get http://localhost:8000/api/

[{"index": 761, "category": "Physics", "country": "Japan",
"date_of_birth": "1907-01-23T00:00:00", "date_of_death": "1981-09-08T00:00:00",
"gender": "male", "link": "http://en.wikipedia.org/wiki/Hideki_Yukawa",
"name": "Hideki Yukawa", "place_of_birth": "Tokyo ,  Japan",
"place_of_death": "Kyoto ,  Japan", "text": "Hideki Yukawa , Physics, 1949",
"year": 1949, "award_age": 42}, {"index": 762, "category": "Physics",
"country": "Japan", "date_of_birth": "1906-03-31T00:00:00",
"date_of_death": "1979-07-08T00:00:00", "gender": "male", ... }]
```



你现在已经看到，创建一个简单的 API 是多么容易。虽然有很多方法可以扩展它，但对于快速而粗略的原型设计来说，这是一个非常方便的小工具。

但如果你需要分页、认证以及一个成熟的 RESTful API 所提供的众多其他功能呢？在下一章中，我们将看到，使用一些出色的 Python 库（如 `marmalade`），将我们简单的数据 API 扩展为更强大、更可扩展的东西是多么容易。

# 使用静态或动态交付

何时使用静态或动态交付高度依赖于具体情境，是一种不可避免的权衡。带宽因地区和设备而异。例如，如果你正在开发一个需要在农村环境下通过智能手机访问的可视化应用，其数据约束与在本地网络上运行的内部数据应用截然不同。

最终的指导原则是用户体验。如果在开始时稍作等待以缓存数据，能换来闪电般快速的 JavaScript 数据可视化，那么纯粹的静态交付可能就是答案。如果你允许用户对一个大型多变量数据集进行切割和切片，那么没有令人恼火的长时间等待，这可能无法实现。一个粗略的经验法则是，任何小于 200 KB 的数据集都应该可以使用纯粹的静态交付。当数据量达到兆字节及以上时，你可能需要一个数据库驱动的 API 来获取数据。

# 总结

本章解释了 Web 服务器上文件的静态数据交付和数据的动态交付的基础知识，并勾勒了一个基于 Flask 的简单 RESTful Web 服务器的基础。虽然 Flask 使得构建一个基本的数据 API 变得相当简单，但要添加诸如分页、选择性数据查询以及全套 HTTP 动词等花哨功能，则需要多做一些工作。在本书的第一版中，我使用了一些现成的 Python RESTful 库，但这些库往往保质期很短，可能是因为将一些单一用途的 Python 库串联起来以达到相同目的非常容易，而且更灵活。这也是学习这些工具的好方法，因此构建这样一个 RESTful API 就是下一章的主题。

^(1) Mike Bostock，D3 的创建者，是示例的大力倡导者。[这里](http://bit.ly/1tuhZBp)有一场精彩的演讲，他强调了示例在 D3 成功中所扮演的角色。

# 第 13 章. 使用 Flask 实现 RESTful 数据

在“使用 Flask 构建简单数据 API”中，我们看到了如何使用 Flask 和数据集构建一个非常简单的数据 API。对于许多简单的数据可视化来说，这种快速而粗略的 API 就足够了，但随着数据需求变得更加高级，拥有一个遵循某些检索（有时还包括创建、更新和删除）约定的 API 会很有帮助^(1)。在“使用 Python 从 Web API 获取数据”中，我们介绍了 Web API 的类型，以及为什么 RESTful^(2) API 正在获得其应有的突出地位。在本章中，我们将看到将几个 Flask 库组合成一个灵活的 RESTful API 是多么容易。

# RESTful 工作的工具

如“使用 Flask 构建简单数据 API”所示，数据 API 的基础知识相当简单。它需要一个服务器来接受 HTTP 请求，例如 `GET` 用于检索，或更高级的动词如 `POST`（用于添加）或 `DELETE`。这些请求位于像 `api/winners` 这样的路由上，然后由提供的函数处理。在这些函数中，数据从后端数据库检索，可能使用数据参数（例如，附加到 URL 调用的字符串如 `?category=comic&name=Groucho`）进行过滤。然后，这些数据需要以某种请求的格式返回或序列化，几乎总是基于 JSON。对于这个数据往返过程，Flask/Python 生态系统提供了一些完美的库：

*   Flask 用于处理服务器工作

*   [Flask SQLAlchemy](https://flask-sqlalchemy.palletsprojects.com/)，一个 Flask 扩展，集成了 [SQLAlchemy](https://sqlalchemy.org/)，我们首选的带有对象关系映射器（ORM）的 Python SQL 库。

*   [Flask Marshmallow](https://flask-marshmallow.readthedocs.io/en/latest/)，一个 Flask 扩展，增加了对 [Marshmallow](https://marshmallow.readthedocs.io/en/stable/) 的支持，这是一个强大的 Python 对象序列化库。

你可以使用 `pip` 安装所需的扩展：

```
$ pip install Flask-SQLALchemy flask-marshmallow marshmallow-sqlalchemy
```

# 创建数据库

在“保存清洗后的数据集”中，我们看到了使用 `to_sql` 方法将 Pandas dataframe 保存到 SQL 是多么容易。这是一种存储 dataframe 的非常方便的方式，但生成的表缺少一个[主键](https://en.wikipedia.org/wiki/Primary_key)字段，该字段唯一地指定表的一行。拥有主键是一个好习惯，对于通过我们的 Web API 创建或删除行来说几乎是必不可少的。因此，我们将通过另一种途径创建我们的 SQL 表。

首先，我们使用 SQLAlchemy 构建一个 SQLite 数据库，为 winners 表添加一个主键 id。

```python
from sqlalchemy import Column, Integer, String, Text
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker

Base = declarative_base()

class Winner(Base):
    __tablename__ = 'winners'
    id = Column(Integer, primary_key=True) 
    category = Column(String)
    country = Column(String)
    date_of_birth = Column(String) # string form dates
    date_of_death = Column(String)
    # ...

# create SQLite database and start a session
engine = sqlalchemy.create_engine('sqlite:///data/nobel_winners_cleaned_api.db')
Base.metadata.create_all(engine)
Session = sessionmaker(bind=engine)
session = Session()
```

![1](img/#ch13.xhtml_co_restful_data_with_flask_CO1-1)

我们指定了至关重要的主键以消除我们获奖者的歧义

请注意，我们将日期存储为字符串，以限制序列化 DateTime 对象时可能出现的任何问题。在将行提交到数据库之前，我们将转换这些 dataframe 列：

```python
df['date_of_birth'] = df['date_of_birth'].astype(str)
df['date_of_death'] = dl['date_of_death'].astype(str)
df.date_of_birth
#0      1927-10-08
#4      1829-07-26
#5      1862-08-29
..
```

现在我们可以遍历 dataframe 的行，将它们作为字典记录添加到数据库中，然后相对高效地将它们全部作为一个事务提交：

```python
for d in df_tosql.to_dict(orient='records'):
    session.add(Winner(**d))
session.commit()
```

有了我们格式良好的数据库，让我们看看如何轻松地用 Flask 提供它。

# Flask RESTful 数据服务器

这将是一个标准的 Flask 服务器，类似于在“使用 Flask 提供数据”中看到的那个。首先，我们导入标准的 Flask 模块以及 SQLALchemy 和 Marshmallow 扩展，并创建我们的 Flask 应用：

```python
from flask import Flask, request, jsonify
from flask_sqlalchemy import SQLAlchemy
from flask_marshmallow import Marshmallow

# Init app
app = Flask(__name__)
```

现在是一些数据库特定的声明，用 Flask 应用初始化 SQLAlchemy：

```python
app.config['SQLALCHEMY_DATABASE_URI'] =\
    'sqlite:///data/nobel_winners_cleaned_api_test.db'

db = SQLAlchemy(app)
```

我们现在可以使用 `db` 实例来定义我们的 winners 表，它是从基础声明模型派生的子类。这与上一节中用于创建 winners 表的模式相匹配。



```
class Winner(db.Model):
    __tablename__ = 'winners'
    id = db.Column(db.Integer, primary_key=True)
    category = db.Column(db.String)
    country = db.Column(db.String)
    date_of_birth = db.Column(db.String)
    date_of_death = db.Column(db.String)
    gender = db.Column(db.String)
    link = db.Column(db.String)
    name = db.Column(db.String)
    place_of_birth = db.Column(db.String)
    place_of_death = db.Column(db.String)
    text = db.Column(db.Text)
    year = db.Column(db.Integer)
    award_age = db.Column(db.Integer)

    def __repr__(self):
        return "<Winner(name='%s', category='%s', year='%s')>"\
            % (self.name, self.category, self.year)
```

## 使用 Marshmallow 进行序列化

Marshmallow 是一个非常有用的 Python 小型库，它专注于做好一件事。引用其描述：

> marshmallow 是一个与 ORM/ODM/框架无关的库，用于在复杂数据类型（如对象）与原生 Python 数据类型之间进行转换。

Marshmallow 使用类似于 SQLAlchemy 的模式（Schema），以实现将输入数据反序列化为应用层对象，并对该输入数据进行验证。对于我们当前的目的，其关键优势在于能够获取由 SQLAlchemy 提供的 SQLite 数据库中的数据，并将其转换为符合 JSON 格式的数据。

要使用 Flask-Marshmallow，我们首先创建一个 Marshmallow 实例（`ma`），并用 Flask 应用进行初始化。然后，我们使用这个实例来创建一个 Marshmallow 模式，该模式以 SQLAlchemy 的 `Winner` 模型为基础。该模式还有一个 `fields` 属性，允许你指定要序列化哪些（数据库）字段。

```
ma = Marshmallow(app)

class WinnerSchema(ma.Schema):
    class Meta:
        model = Winner
        fields = ('category', 'country', 'date_of_birth', 'date_of_death', 
                  'gender', 'link', 'name', 'place_of_birth', 'place_of_death',
                  'text', 'year', 'award_age')

winner_schema = WinnerSchema() 
winners_schema = WinnerSchema(many=True)
```

![1](img/#ch13.xhtml_co_restful_data_with_flask_CO2-1)

要序列化的数据库字段。

![2](img/#ch13.xhtml_co_restful_data_with_flask_CO2-2)

我们声明了两个模式实例，一个用于返回单条记录，另一个用于返回多条记录。

## 添加我们的 RESTful API 路由

现在基础结构已经就位，让我们来设计几个 Flask 路由，以定义一个小型 RESTful API。作为首次测试，我们将创建一个路由，返回数据库表中的所有诺贝尔奖获得者。

```
@app.route('/winners/')
def winner_list():
    all_winners = Winner.query.all() 
    result = winners_schema.jsonify(all_winners) 
    return result
```

![1](img/#ch13.xhtml_co_restful_data_with_flask_CO3-1)

查询获奖者表中所有行的数据库查询。

![2](img/#ch13.xhtml_co_restful_data_with_flask_CO3-2)

用于多行的 Marshmallow 模式接收所有获奖者的结果，并将其序列化为 JSON。

我们将使用命令行 CURL 来测试这个 API：

```
$ curl http://localhost:5000/winners/
[
  {
    "award_age": 57,
    "category": "Physiology or Medicine",
    "country": "Argentina",
    "date_of_birth": "1927-10-08",
    "date_of_death": "2002-03-24",
    "gender": "male",
    "link": "http://en.wikipedia.org/wiki/C%C3%A9sar_Milstein",
    "name": "C\u00e9sar Milstein",
    "place_of_birth": "Bah\u00eda Blanca ,  Argentina",
    "place_of_death": "Cambridge , England",
    "text": "C\u00e9sar Milstein , Physiology or Medicine, 1984",
    "year": 1984
  },
  {
    "award_age": 80,
    "category": "Peace",  ...
  }...
]
```

因此，我们现在有了一个可以返回所有获奖者的 API 端点。那么，如何能够通过 ID（我们获奖者表的主键）来检索单个记录呢？为此，我们使用 Flask 的路由模式匹配从 API 调用中获取 ID，并用它来执行特定的数据库查询。然后，我们使用单行 Marshmallow 模式将其序列化为 JSON：

```
@app.route('/winners/<id>/')
def winner_detail(id):
    winner = Winner.query.get_or_404(id) 
    result = winner_schema.jsonify(winner)
    return result
```

![1](img/#ch13.xhtml_co_restful_data_with_flask_CO4-1)

Flask-SQLAlchemy 提供了一个默认的 404 错误消息，如果查询无效，Marshmallow 可以将其序列化为 JSON。

使用 CURL 测试显示返回了预期的单个 JSON 对象：

```
$ curl http://localhost:5000/winners/10/
{
  "award_age": 60,
  "category": "Chemistry",
  "country": "Belgium",
  "date_of_birth": "1917-01-25",
  "date_of_death": "2003-05-28",
  "gender": "male",
  "link": "http://en.wikipedia.org/wiki/Ilya_Prigogine",
  "name": "Ilya Prigogine",
  "place_of_birth": "Moscow ,  Russia",
  "place_of_death": "Brussels ,  Belgium",
  "text": "Ilya Prigogine ,  born in Russia , Chemistry, 1977",
  "year": 1977
}
```

能够通过单个 API 调用检索所有获奖者并不是特别有用。让我们添加通过请求中提供的参数来过滤这些结果的能力。这些参数是 URL 查询字符串中的参数，以 `?` 开头，用 `&` 分隔，位于端点之后，例如 `http://nobel.net/api/winners?category=Physics&year=1980`。Flask 提供了一个 `request.args` 对象，它有一个 `to_dict` 方法，返回一个包含 URL 参数的字典^(3)。我们可以用它来指定数据表的过滤器，这些过滤器可以作为键值对使用 SQLAlchemy 的 `filter_by` 方法应用到查询上。这是一个简单的实现：

```
@app.route('/winners/')
def winner_list():
    valid_filters = ('year', 'category', 'gender', 'country', 'name') 
    filters = request.args.to_dict()

    args = {name: value for name, value in filters.items() if name in valid_filters} 
    # 这个 for 循环与上面的字典推导式作用相同
    # args = {}
    # for vf in valid_filters:
    #     if vf in filters:
    #         args[vf] = filters.get(vf)
    app.logger.info(f'Filtering with the fields: {args}')
    all_winners = Winner.query.filter_by(**args) 
    result = winners_schema.jsonify(all_winners)
    return result
```

![1](img/#ch13.xhtml_co_restful_data_with_flask_CO5-1)

这些是我们将允许进行过滤的字段。

![2](img/#ch13.xhtml_co_restful_data_with_flask_CO5-2)

我们遍历提供的过滤字段，并使用有效的字段来创建我们的过滤字典。这里我们使用 Python 的[字典推导式](https://peps.python.org/pep-0274/)来构建 `args` 字典。

![3](img/#ch13.xhtml_co_restful_data_with_flask_CO5-3)

使用 Python 的字典解包来指定方法参数。

让我们使用 CURL 测试我们的过滤功能，使用 `-d`（数据）参数来指定查询参数：

```
$ curl -d category=Physics -d year=1933 --get http://localhost:5000/winners/

[
  {
    "award_age": 31,
    "category": "Physics",
    "country": "United Kingdom",
    "date_of_birth": "1902-08-08",
    "date_of_death": "1984-10-20",
    "gender": "male",
    "link": "http://en.wikipedia.org/wiki/Paul_Dirac",
    "name": "Paul Dirac",
    "place_of_birth": "Bristol , England",
    "place_of_death": "Tallahassee, Florida , US",
    "text": "Paul Dirac , Physics, 1933",
    "year": 1933
  },
  {
    "award_age": 46,
    "category": "Physics",
    "country": "Austria",
    "date_of_birth": "1887-08-12",
    "date_of_death": "1961-01-04",
    "gender": "male",
    "link": "http://en.wikipedia.org/wiki/Erwin_Schr%C3%B6dinger",
    "name": "Erwin Schr\u00f6dinger",
    "place_of_birth": "Erdberg, Vienna, Austria",
    "place_of_death": "Vienna, Austria",
    "text": "Erwin Schr\u00f6dinger , Physics, 1933",
    "year": 1933
  }
]
```



我们现在已经对获奖者数据集进行了相当精细的筛选，对于许多数据可视化来说，这足以提供一个由用户驱动的大型数据集，并根据需要从 RESTful API 获取数据。通过 API 或网页表单发布或创建数据条目是那种时不时会出现的需求，也是一个值得*了解*的功能。这意味着你可以将 API 用作一个中央数据池，并从不同位置向其添加数据。使用 Flask 及其扩展，这非常容易实现。

## 向 API 发布数据

Flask 路由接受一个可选的`methods`参数，用于指定接受的 HTTP 动词。`GET`动词是默认值，但通过将其设置为`POST`，我们就可以向此路由发布数据，数据包在`request`对象上可用，在本例中是 JSON 编码的数据。

我们添加另一个`/winners`端点，其`methods`数组包含`POST`，然后使用 JSON 数据创建一个`winner_data`字典，用于在获奖者表中创建一个条目。然后将其添加到数据库会话中，最后提交。新条目使用 marshmallow 的序列化返回。

```python
@app.route('/winners/', methods=['POST'])
def add_winner():
    valid_fields = winner_schema.fields

    winner_data = {name: value for name,
                   value in request.json.items() if name in valid_fields}
    app.logger.info(f"Creating a winner with these fields: {winner_data}")
    new_winner = Winner(**winner_data)
    db.session.add(new_winner)
    db.session.commit()
    return winner_schema.jsonify(new_winner)
```

使用 Curl 测试返回预期结果：

```bash
$ curl http://localhost:5000/winners/ \
    -X POST \
    -H "Content-Type: application/json" \
    -d '{"category":"Physics","year":2021,
         "name":"Syukuro Manabe","country":"Japan"}' 
{
  "award_age": null,
  "category": "Physics",
  "country": "Japan",
  "date_of_birth": null,
  "date_of_death": null,
  "gender": null,
  "link": null,
  "name": "Syukuro Manabe",
  "place_of_birth": null,
  "place_of_death": null,
  "text": null,
  "year": 2021
}
```

![1](img/#ch13.xhtml_co_restful_data_with_flask_CO6-1)

输入数据是一个 JSON 编码的字符串。

对于数据管理可能更有用的是一个能够更新获奖者数据的 API 端点。为此，我们可以使用 HTTP `PATCH`动词，作用于单个 URL。与发布创建新获奖者类似，我们遍历`request.json`字典，并使用任何有效字段（在这种情况下，所有字段都可供 marshmallow 的序列化器使用）通过 ID 更新获奖者的属性：

```python
@app.route('/winners/<id>/', methods=['PATCH'])
def update_winner(id):
    winner = Winner.query.get_or_404(id)
    valid_fields = winner_schema.fields
    winner_data = {name: value for name,
                   value\
                    in request.json.items() if name in valid_fields}
    app.logger.info(f"Updating a winner with these fields: {winner_data}")
    for k, v in winner_data.items():
        setattr(winner, k, v)
    db.session.commit()
    return winner_schema.jsonify(winner)
```

这里我们使用这个 API *patch*端点来更新，例如，一位诺贝尔奖得主的姓名和获奖年份：

```bash
$ curl http://localhost:5000/winners/3/ \
    -X PATCH \
    -H "Content-Type: application/json" \
    -d '{"name":"Morris Maeterlink","year":"1912"}'
{
  "award_age": 49,
  "category": "Literature",
  "country": "Belgium",
  "date_of_birth": "1862-08-29",
  "date_of_death": "1949-05-06",
  "gender": "male",
  "link": "http://en.wikipedia.org/wiki/Maurice_Maeterlinck",
  "name": "Morris Maeterlink",
  "place_of_birth": "Ghent ,  Belgium",
  "place_of_death": "Nice ,  France",
  "text": "Maurice Maeterlinck , Literature, 1911", 
  "year": 1912
}
```

![1](img/#ch13.xhtml_co_restful_data_with_flask_CO7-1)

原始详情。

至此，我们已经构建了一个有用的、有针对性的 API，能够根据精细的筛选条件获取数据，并更新或创建获奖者。如果你想添加更多端点，覆盖更多的数据库表，Flask 路由样板代码和相关方法可能会变得有点混乱。Flask Method-views 提供了一种将我们的端点 API 调用封装在单个类实例中的方法，使事情更整洁、更易于扩展。将我们现有的 API 转移到 method-views 很容易，并且随着你的 API 变得更加复杂，减少的认知负担将会带来回报。

## 使用 Method-views 扩展 API

我们可以重用 API 的大部分代码，并将其转移到 method-views，这也能减少相当多的样板代码。Method-views 将端点及其相关的 HTTP 动词（get、post 等）封装在单个类实例中，可以轻松扩展和调整。要将我们的获奖者表转移到专用资源，我们只需将现有的 Flask 路由方法提取到一个`MethodView`类中，并进行一些小的调整。首先，我们需要导入`MethodView`类。

```python
#...
from flask.views import MethodView
#...
```

SQLAlchemy 模型和 Marshmallow 模式不需要更改。现在我们为`winners`集合创建一个`MethodView`实例，其中包含相关 HTTP 动词的方法。我们可以重用现有的路由方法。然后我们使用 Flask 应用的`add_url_rule`方法提供一个端点，该视图将处理它。

```python
class WinnersListView(MethodView):

    def get(self):
        valid_filters = ('year', 'category', 'gender', 'country', 'name')
        filters = request.args.to_dict()
        args = {name: value for name, value in filters.items() if name in valid_filters}
        app.logger.info('Filtering with the %s fields' % (str(args)))
        all_winners = Winner.query.filter_by(**args)
        result = winners_schema.jsonify(all_winners)
        return result

    def post(self):
        valid_fields = winner_schema.fields
        winner_data = {name: value for name,
                       value in request.json.items() if name in valid_fields}
        app.logger.info("Creating a winner with these fields: %s" %
                        str(winner_data))
        new_winner = Winner(**winner_data)
        db.session.add(new_winner)
        db.session.commit()
        return winner_schema.jsonify(new_winner)

app.add_url_rule("/winners/",
                 view_func=WinnersListView.as_view("winners_list_view"))
```

为单个表条目创建 HTTP 方法遵循相同的模式。为了完整起见，我们将添加一个 delete 方法。成功的 HTTP 删除应返回 204（无内容）HTTP 代码和一个空的内容包。

```python
class WinnerView(MethodView):

    def get(self, winner_id):
        winner = Winner.query.get_or_404(winner_id)
        result = winner_schema.jsonify(winner)
        return result

    def patch(self, winner_id):
        winner = Winner.query.get_or_404(winner_id)
        valid_fields = winner_schema.fields
        winner_data = {name: value for name,
                       value in request.json.items() if name in valid_fields}
        app.logger.info("Updating a winner with these fields: %s" %
                        str(winner_data))
        for k, v in winner_data.items():
            setattr(winner, k, v)
        db.session.commit()
        return winner_schema.jsonify(winner)

    def delete(self, winner_id):
        winner = Winner.query.get_or_404(winner_id)
        db.session.delete(winner)
        db.session.commit()
        return '', 204

app.add_url_rule("/winners/<winner_id>",
                 view_func=WinnerView.as_view("winner_view")) 
```

![1](img/#ch13.xhtml_co_restful_data_with_flask_CO8-1)

命名的、模式匹配的参数被传递给所有 method-views 方法。

让我们使用 curl 删除我们的一位获奖者，并指定详细输出：



```
$ curl http://localhost:5000/winners/858 -X DELETE -v
*   Trying 127.0.0.1...
* Connected to localhost (127.0.0.1) port 5000 (#0)
> DELETE /winners/858 HTTP/1.1
> Host: localhost:5000
> User-Agent: curl/7.47.0
> Accept: */*
>
* HTTP 1.0, assume close after body
< HTTP/1.0 204 NO CONTENT
< Content-Type: application/json
< Server: Werkzeug/2.0.2 Python/3.8.9
< Date: Sun, 27 Mar 2022 15:35:51 GMT
<
* Closing connection 0
```

通过在专用端点上使用方法视图，我们省去了 Flask 大量的路由样板代码，使代码库更易于使用和扩展。举个例子，让我们看看如何添加一个非常方便的 API 功能：分块或分页获取数据。

# 对数据返回进行分页

如果你有大型数据集并预计会返回大量结果集，那么能够以分页块的形式接收数据是一个非常有用的 API 功能，对于许多用例来说至关重要。

SQLAlchemy 有一个方便的 `paginate` 方法，可以在查询上调用，以返回指定页面大小的数据页。要为我们的获奖者 API 添加分页功能，我们只需要添加几个查询参数来指定页码和页面大小。我们将使用 `_page` 和 `_per-page`，并在它们前面加上下划线，以区别于我们可能应用的任何过滤查询。

这是修改后的 `get` 方法：

```python
class WinnersListView(MethodView):

    def get(self):
        valid_filters = ('year', 'category', 'gender', 'country', 'name')
        filters = request.args.to_dict()
        args = {name: value for name, value in filters.\
        items() if name in valid_filters}

        app.logger.info(f'Filtering with the {args} fields')

        page = request.args.get("_page", 1, type=int) 
        per_page = request.args.get("_per-page", 20, type=int)

        winners = Winner.query.filter_by(**args).paginate(page, per_page) 
        winners_dumped = winners_schema.dump(winners.items)

        results = {
            "results": winners_dumped,
            "filters": args,
            "pagination": 
            {
                "count": winners.total,
                "page": page,
                "per_page": per_page,
                "pages": winners.pages,
            },
        }

        make_pagination_links('winners', results) 

        return jsonify(results)
    # ...
```

![1](img/#ch13.xhtml_co_restful_data_with_flask_CO9-1)

分页参数及其合理的默认值。

![2](img/#ch13.xhtml_co_restful_data_with_flask_CO9-2)

这里我们使用 SQLAlchemy 的 `paginate` 方法，并传入我们的 `page` 和 `per_page` 分页变量。

![3](img/#ch13.xhtml_co_restful_data_with_flask_CO9-3)

我们返回分页结果以及其他任何有意义的信息。在 `pagination` 字典中，我们提供了有用的反馈信息——当前返回的页码以及整个数据集的大小。

![4](img/#ch13.xhtml_co_restful_data_with_flask_CO9-4)

我们将使用这个函数来添加一些方便的 URL，用于获取上一页或下一页。

按照惯例，返回上一页和下一页的 URL 端点非常有用，可以方便地获取整个数据集。我们有一个小的 `make_pagination_links` 函数来实现这一点，它将这些便捷的 URL 添加到分页字典中。我们将使用 Python 的 `urllib` 库来构建 URL 的查询字符串：

```python
#...
import urllib.parse
#...
def make_pagination_links(url, results):
    pag = results['pagination']
    query_string = urllib.parse.urlencode(results['filters']) 

    page = pag['page']
    if page > 1:
        prev_page = url + '?_page=%d&_per-page=%d%s' % (page-1,
                                                        pag['per_page'],
                                                        query_string)
    else:
        prev_page = ''

    if page < pag['pages']: 
        next_page = url + '?_page=%d&_per-page=%d%s' % (page+1,
                                                        pag['per_page'],
                                                        query_string)
    else:
        next_page = ''

    pag['prev_page'] = prev_page
    pag['next_page'] = next_page
```

![1](img/#ch13.xhtml_co_restful_data_with_flask_CO10-1)

我们将从过滤查询中重新构建查询字符串，例如 `&category=Chemistry&year=1976`。Urllib 的 parse 模块会将过滤器字典转换为格式正确的 URL 查询。

![2](img/#ch13.xhtml_co_restful_data_with_flask_CO10-2)

在适用的情况下添加上一页和下一页的 URL，并将任何过滤查询附加到结果中。

让我们使用 curl 来测试我们的分页数据。我们将添加一个过滤器来获取所有诺贝尔物理学奖得主：

```bash
$ curl -d category=Physics  --get http://localhost:5000/winners/

{
  "filters": {
    "category": "Physics"
  },
  "pagination": {
    "count": 201,
    "next_page": "?_page=2&_per-page=20&category=Physics", 
    "page": 1,
    "pages": 11,
    "per_page": 20,
    "prev_page": ""
  },
  "results": [ 
    {
      "award_age": 81,
      "category": "Physics",
      "country": "Belgium",
      "date_of_birth": "1932-11-06",
      "date_of_death": "NaT",
      "gender": "male",
      "link": "http://en.wikipedia.org/wiki/Fran%C3%A7ois_Englert",
      "name": "Fran\u00e7ois Englert",
      "place_of_birth": "Etterbeek ,  Brussels ,  Belgium",
      "place_of_death": null,
      "text": "Fran\u00e7ois Englert , Physics, 2013",
      "year": 2013
    },
    {
      "award_age": 37,
      "category": "Physics",
      "country": "Denmark",
      "date_of_birth": "1885-10-07",
      "date_of_death": "1962-11-18",
      "gender": "male",
      "link": "http://en.wikipedia.org/wiki/Niels_Bohr",
      "name": "Niels Bohr",
    ...
    }]}
```

![1](img/#ch13.xhtml_co_restful_data_with_flask_CO11-1)

这是第一页，所以没有上一页可用，但提供了下一页的 URL，以便于获取数据。

![2](img/#ch13.xhtml_co_restful_data_with_flask_CO11-2)

一个结果数组，包含获奖者表中的前二十位物理学家。

通过集成像 Marshmallow 这样强大的库作为 Flask 扩展，你可以轻松构建自己的 API，而无需依赖专门的 RESTful Flask 库——根据经验，这类库可能不会长久存在。

# 使用 Heroku 远程部署 API

拥有像我们刚刚构建的本地开发数据服务器对于原型设计、测试数据流以及处理那些大到无法舒适地作为 JSON（或等效格式）文件消费的数据集的各种数据可视化任务来说非常棒。但这确实意味着任何尝试可视化的人都需要运行一个本地数据服务器，这又多了一件需要考虑的事情。这就是将数据服务器作为远程资源部署到网络上非常有用的地方。有多种方法可以实现这一点，但 Python 开发者（包括我自己）可能最喜欢的是 [Heroku](https://en.wikipedia.org/wiki/Heroku)，这是一个云服务，使得部署 Flask 服务器变得相当简单。让我们通过将我们的诺贝尔数据服务器放到网络上来演示这一点。

首先，你需要创建一个 [免费的 Heroku 账户](https://signup.heroku.com/)。然后，你需要为你的操作系统安装 [Heroku 客户端工具](https://devcenter.heroku.com/articles/getting-started-with-python#set-up)。

安装工具后，你可以通过在命令行运行 `login` 来登录 Heroku：

```bash
$ heroku login
heroku: Press any key to open up the browser to login or q to exit
 ›   Warning: If browser does not open, visit
 ›   https://cli-auth.heroku.com/auth/browser/***
heroku: Waiting for login...
Logging in... done
Logged in as me@example.com
```

现在你已经登录，我们将创建一个 Heroku 应用并将其部署到网络上。首先，我们创建一个应用目录（`heroku_api`），并将我们的 Flask API 文件 `api_rest.py` 放入其中。我们还需要一个 `Procfile`、一个 `requirements.txt` 文件以及要服务的 `nobel_winners_cleaned_api.db` SQLite 数据库：



```
heroku_api
├── api_rest.py
├── data
│   ├── nobel_winners_cleaned_api.db
├── Procfile
└── requirements.txt
```

`Procfile` 由 Heroku 用于了解部署什么以及如何部署。在本例中，我们将使用 Python 的 [Gunicorn WSGI HTTP 服务器](https://docs.gunicorn.org/en/stable/) 来处理与 Flask 应用的 Web 流量，并作为 Heroku 应用运行。`Procfile` 如下所示：

```
web: gunicorn api_rest:app
```

除了 `Procfile`，Heroku 还需要知道要为应用安装的 Python 库。这些库在 `requirements.txt` 文件中：

```
Flask==2.0.2
gunicorn==20.1.0
Flask-Cors==3.0.10
flask-marshmallow==0.14.0
Flask-SQLAlchemy==2.5.1
Jinja2==3.0.1
marshmallow==3.15.0
marshmallow-sqlalchemy==0.28.0
SQLAlchemy==1.4.26
Werkzeug==2.0.2
```

配置好 Heroku 配置文件后，我们可以通过从命令行运行 `create` 来创建一个 Heroku 应用：

我们将使用 git 初始化一个 git 目录并添加现有文件：

```
$ git init
$ git add .
$ git commit -m "First commit"
```

初始化 git 后，我们只需创建 Heroku 应用^(4)：

```
$ heroku create flask-rest-pyjs2
```

现在部署到 Heroku 只需一次 git push：

```
$ git push heroku master
```

每次对本地代码库进行更改时，只需将它们推送到 Heroku，站点就会更新。

让我们使用 `curl` 测试 API，获取物理奖获得者的第一页：

```
$ curl -d category=Physics --get https://flask-rest-pyjs2.herokuapp.com/winners/
{"filters":{"category":"Physics"},"pagination":{"count":201,
"next_page":"winners/?_page=2&_per-page=20&category=Physics","page":1,
"pages":11,"per_page":20,"prev_page":""},"results":[{"award_age":81,
"category":"Physics","country":"Belgium","date_of_birth":"1932-11-06",
"date_of_death":"NaT","gender":"male","link":"http://en.wikipedia.org/wiki/
Fran%C3%A7ois_Englert","name":"Fran\u00e7ois Englert", ... }
```

## CORS

为了从 Web 浏览器消费 API，我们需要处理服务器数据请求上的 [跨源资源共享 (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) 约束。我们将使用 Flask CORS 扩展并以默认模式运行，允许来自任何域的请求访问数据服务器。这只需要在 Flask 应用中添加几行代码：

```
# ...
from flask_cors import CORS
# Init app
app = Flask(__name__)
CORS(app)
```

[Flask-Cors](https://flask-cors.readthedocs.io/en/latest/) 库可用于指定哪些域被允许访问哪些资源。我们这里允许通用访问。

## 使用 JavaScript 消费 API

要从 Web 应用/页面使用数据服务器，我们只需使用 `fetch` 来请求数据。此示例通过持续获取页面直到 `next_page` 属性为空字符串来消费所有分页数据：

```
let data
async function init() {
  data = await getData('winners/?category=Physics&country=United States') 
  console.log(`${data.length} US Physics winners:`, data)
  // Send the data to a suitable charting function
  drawChart(data)
}

init()

async function getData(ep='winners/?category=Physics'){ 
  let API_URL = 'https://flask-rest-pyjs2.herokuapp.com/'
  let data = []
  while(true) {
    let response = await fetch(API_URL + ep) 
    .then(res => res.json()) 
    .then(data => {
      return data
    })

    ep = response.pagination.next_page
    data = data.concat(response.results) // add the page results
    if(!ep) break // no next-page so break out of the loop
  }
  return data
}
```

![1](img/#ch13.xhtml_co_restful_data_with_flask_CO12-1)

来自服务器的数据是异步的，因此我们使用异步函数来消费它。

![2](img/#ch13.xhtml_co_restful_data_with_flask_CO12-3)

[`await`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/await) 等待异步 Promise 自我解析，提供其值。

![3](img/#ch13.xhtml_co_restful_data_with_flask_CO12-4)

我们将响应数据转换为 JSON，并将其传递给下一个 `then` 调用，该调用返回服务器数据。

JS 调用将预期结果输出到控制台：

```
89 US Physics winners:
[{
    award_age: 42
    category: "Physics"
    country: "United States"
    date_of_birth: "1969-12-16"
    date_of_death: "NaT"
    gender: "male"
    link: "http://en.wikipedia.org/wiki/Adam_G._Riess"
    name: "Adam G. Riess"
    place_of_birth: "Washington, D.C., United States"
    place_of_death: null
    text: "Adam G. Riess , Physics, 2011"
    year: 2011
  }, ...
}]
```

我们现在有了一个基于 Web 的 RESTful 数据 API，可以从任何地方访问（受我们的 CORS 限制）。正如你所看到的，低开销和易用性使 Heroku 难以被超越。它已经存在了一段时间，并已成为一个非常完善的设置。

# 结论

我希望本章已经证明，只需少量强大的扩展，就可以轻松构建自己的 RESTful API。要使其达到工业标准，还需要更多的工作和一些测试，但对于大多数数据可视化任务，此 API 将提供处理大型数据集并允许用户自由探索的能力。至少，它展示了将开发服务器组合在一起是多么容易，使您能够快速测试针对用户细化数据集的可视化方法。仪表板是期望这种远程数据获取的领域之一。

使用 Heroku 轻松远程部署 API 的能力意味着可以对大型数据集进行切片和切块，而无需运行本地数据服务器。非常适合向客户或同事展示雄心勃勃的数据可视化。

^(1) 这些创建、读取、更新和删除方法构成了 [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) 首字母缩略词。

^(2) 从本质上讲，RESTful 意味着资源通过无状态、可缓存的 URI/URL 进行标识，并通过 HTTP 动词（如 GET 或 POST）进行操作。有关维基百科的观点，请参见[此处](http://bit.ly/1a1kVX5)，有关一些讨论，请参见[此处](http://bit.ly/1OuMAso)。

^(3) 从技术上讲，URL 查询字符串形成一个多字典，这允许同一键的多次出现。出于我们的 API 目的，我们期望每个键只有一个实例，因此转换为字典是可行的。

^(4) 您可以从 Heroku 仪表板执行此操作，然后使用 `git remote - <app_name>` 将当前 git 目录附加到该应用。

## 第五部分。使用 D3 和 Plotly 可视化您的数据

在本书的这一部分中，我们将我们辛苦获得的诺贝尔奖数据集（在第 6 章中从网上抓取并在第 9 章中清理）转化为现代、引人入胜、交互式的 Web 可视化，使用基于 Python 和 JS 的 Plotly 库和 D3（重量级 JS 数据可视化库）（参见图 V-1）。

我们将详细介绍 D3 诺贝尔奖数据可视化的实现，并在此过程中获取 D3 和 JavaScript 知识。首先，让我们想象一下我们的可视化应该是什么样子，利用在第 11 章中获得的见解。

您可以在本书的 GitHub 仓库的 *nobel_viz* 目录中找到此可视化的 Python 和 JavaScript 源代码（有关详细信息，请参见“随附代码”）。

![dpj2 p501](img/dpj2_p501.png)

###### 图 V-1。我们的数据可视化工具链：获取数据

### 提示

您可以在[本书的 Github 仓库](https://github.com/Kyrand/dataviz-with-python-and-js-ed-2)中找到本书这一部分的代码。

## 第 14 章。使用 Matplotlib 和 Plotly 将图表带到 Web



在本章中，我们将探讨如何将 Pandas 数据清洗与探索的成果呈现到网页上。通常，一个优秀的静态可视化是展示数据的绝佳方式，我们将首先介绍如何使用 Matplotlib 来实现这一点。有时，用户交互确实能极大地丰富数据可视化体验——我们将了解如何利用 Python 的 Plotly 库在 Jupyter notebook 中创建交互式可视化图表，并将这些图表连同用户交互（UI）功能一起转移到网页上。

我们还将看到，学习 Plotly 的 Python 库能让你掌握一个原生的 JavaScript 库，这确实能拓展网页数据可视化的可能性。我们将通过创建一些简单的 JS UI 来更新原生的 Plotly 图表来演示这一点。

# 使用 Matplotlib 创建静态图表

通常，最适合任务的图表是静态图表，创作者对其拥有完全的编辑控制权。Matplotlib 的优势之一在于其能够以全面的格式范围生成印刷质量的图表，从高清网页 PNG 到 SVG 渲染，其矢量图元能随文档尺寸完美缩放。

对于网页图形，通用且推荐的格式是便携式网络图形（PNG）格式，顾名思义，它就是为此任务而设计的。让我们从诺贝尔奖探索（参见第 11 章）中选取几个图表，并将它们以 PNG 格式发布到网页上，同时制作一个小型演示文稿。

在“国家趋势”部分，我们看到，按绝对数量衡量国家获奖情况，与考虑人口规模后的人均衡量方式，呈现出截然不同的图景。我们制作了几个柱状图来展示这一点。现在，让我们将这个探索性发现转化为一个演示文稿。我们将使用垂直柱状图，使国家名称更易于阅读。

我们获取由 Pandas 的 plot 方法返回的 Matplotlib 轴对象，并对其进行一些调整，将其背景色更改为浅灰色（`#eee`），并添加一两个标签。

```python
ax = df_countries[df_countries.nobel_wins > 2]\ 
    .sort_values(by='nobel_wins_per_capita', ascending=True)\
    .nobel_wins_per_capita.plot(kind='barh',\ 
        figsize=(5, 10), title="Relative prize numbers")
ax.set_xlabel("Nobel prizes per capita")
ax.set_facecolor("#eee")
plt.tight_layout() 
plt.savefig("country_relative_prize_numbers.png")
```

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO1-1)

筛选至少获得三个奖项的国家。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO1-2)

我们需要一个类型为 `barh` 的水平柱状图。

![3](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO1-3)

使用 `tight_layout` 方法可以减少图表元素在保存的图像中丢失的可能性。

我们对绝对数量执行相同的操作，生成两个水平柱状图 PNG 文件。为了在网页上展示这些图表，我们将使用第 4 章中教授的一些 HTML 和 CSS 知识：

```html
<!-- index.xhtml -->
<div class="main">
  <h1 class='title'>The Nobel Prize</h1>
  <h2>A few exploratory nuggets</h2>

  <div class="intro">
    <p>Some nuggets of data mined from a dataset of Nobel prize
     winners (2016).</p>
  </div>

  <div class="container" id="by-country-container">

    <div class="info-box">
      <p>These two charts compare Nobel prize winners by
         country. [...] that Sweden, winner by a relative
          metric, hosts the prize.</p>
    </div>

    <div class="chart-wrapper" id="by-country">

      <div class="chart">
        <img src="images/country_absolute_prize_numbers.png" 
         alt="">
      </div>

      <div class="chart">
        <img src="images/country_relative_prize_numbers.png"
         alt="">
      </div>

    </div>
  </div>
</div>
```

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO2-1)

图片位于相对于 `index.xhtml` 的子目录中。

在标题、副标题和介绍之后，我们有一个主容器，其中包含一个 `chart-wrapper` `div`，里面有两个图表和一个信息框。

我们将使用一些 CSS 来调整内容的大小、位置和样式。关键的 CSS 是使用 flexbox 将图表和信息框排列在一行中，并通过给 `chart-wrapper` 设置 flex 权重为 2，给 `info-box` 设置 flex 权重为 1，使它们宽度相等。

```css
html,
body {
  height: 100%;
  font-family: Georgia, serif;
  background: #fff1e5;
  font-size: 1.2em;
}

h1.title {
  font-size: 2.1em;
}

.main {
  padding: 10px;
  padding-bottom: 100px;
  min-width: 800px;
  max-width: 1200px;
}

.container {
  display: flex;
}

.chart-wrapper {
  display: flex; 
  flex: 2; 
}

.chart {
  flex: 1;
  padding: 0 1.5em;
}

.chart img {
  max-height: 600px;
}

.info-box {
  font-family: sans-serif;
  flex: 1; 
  font-size: 0.7em;
  padding: 0 1.5em;
  background: #ffebd9;
}
```

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO3-1)

此容器的图表和信息框子元素处于 flex 控制之下。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO3-2)

`chart-wrapper` 的宽度是 `info-box` 的两倍。

![dpj2 1401](img/dpj2_1401.png)

###### 图 14-1\. 几个静态图表

图 14-1（左）展示了生成的网页。

## 适应屏幕尺寸

现代网页开发及相关数据可视化面临的一个挑战是适应当前用于访问网页的众多设备。很多时候，智能手机和平板电脑的平移和捏合/缩放功能意味着相同的可视化图表可以在所有设备上使用。使可视化图表具有适应性并不容易，并且很快就会因组合爆炸而变得复杂。通常，折中方案是最好的处理方式。

但有时，使用 CSS 的 `media` 属性来根据设备屏幕尺寸调整样式可以轻松实现，通常使用屏幕宽度的变化来触发使用专门的样式。我们将使用刚刚创建的诺贝尔奖网页来演示这一点。

图 14-1 中的默认图表布局对于大多数笔记本电脑或 PC 屏幕来说是合适的，但随着设备宽度的减小，图表和信息框会变得有点拥挤，信息框也会拉长以容纳文本。通过在设定宽度为 1000 像素时触发 flexbox 变化，我们可以使可视化图表在小屏幕设备上更易于阅读。

这里我们添加一个媒体屏幕触发器，为宽度为 1000 像素或更小的设备应用不同的 `flex-direction` 值。我们不再将信息框和图表显示在一行中，而是将它们显示在一列中，并反转顺序将信息框放在底部。结果如图 14-1（右）所示。

```css
/* 当浏览器宽度为 1000px 或更小时 */
@media screen and (max-width: 1000px) {
  #by-country-container {
    flex-direction: column-reverse;
  }
}
```

## 使用远程图像或资源

你可以使用远程资源，例如 Dropbox 或 Google 托管的图像，方法是获取其共享链接并将其用作图像源。例如，以下 `img` 标签使用 Dropbox 图像作为图 14-1 的来源，而不是本地托管的图像：

```html
 <div class="chart">
        <img src="https://www.dropbox.com/s/422ugyhvfc0zg99/
        country_absolute_prize_numbers.png?raw=1" alt="">
      </div>

      <div class="chart">
        <img src="https://www.dropbox.com/s/n6rfr9kvuvir7gi/
        country_relative_prize_numbers.png?raw=1" alt="">
      </div>
```

# 使用 Plotly 进行图表绘制



对于以 PNG 或 SVG 形式呈现的静态图表，Matplotlib 具有极高的可定制性，尽管其 API 可能不够直观。但如果你希望图表具备任何动态/交互元素，例如通过按钮或选择器更改或筛选数据集的功能，那么你就需要一个不同的图表库，这正是 Plotly^(1)的用武之地。

[Plotly](https://plotly.com/python/) 是一个基于 Python（及其他语言）的图表库，与 Matplotlib 一样，它可以在交互式 Jupyter notebook 会话中使用。它提供了广泛的图表形式，其中一些是 Matplotlib 所不具备的，并且可以说比 Matplotlib 更容易配置。仅凭这一点，它就是一个有用的工具，但 Plotly 的真正优势在于其能够将这些图表以及任何脚本化的交互小部件导出到网页。

如前所述，用户交互和动态图表通常并非必需，但即使在这种情况下，Plotly 也有一些不错的增值功能，例如工具提示信息，例如在鼠标悬停时提供关于柱状图组的具体信息。

## 基础图表

让我们通过复制“奖项分布的历史趋势”中的一个 Matplotlib 图表来看看 Plotly 是如何工作的。首先，我们将从诺贝尔奖数据集中创建一个数据框，显示三个地理区域的累计奖项：

```python
new_index = pd.Index(np.arange(1901, 2015), name='year')

by_year_nat_sz = df.groupby(['year', 'country'])\
    .size().unstack().reindex(new_index).fillna(0)

# Our continental country list created by selecting the biggest
# two or three winners in the three continents compared.
regions = [
{'label':'N. America',
'countries':['United States', 'Canada']},
{'label':'Europe',
'countries':['United Kingdom', 'Germany', 'France']},
{'label':'Asia',
'countries':['Japan', 'Russia', 'India']}
]
# Creates a new column with a region label for each dict in the
# regions list, summing its countries members.
for region in regions:
    by_year_nat_sz[region['label']] =\
    by_year_nat_sz[region['countries']].sum(axis=1)
# Create a new dataframe using the cumulative sum of the
# new region columns.
df_regions = by_year_nat_sz[[r['label'] for r in regions]].\
    cumsum()
```

这将为我们提供一个包含列累计和的`df_regions`数据框：

```
df_regions
country  N. America  Europe  Asia
year
1901            0.0     4.0   0.0
1902            0.0     7.0   0.0
1903            0.0    10.0   0.0
1904            0.0    13.0   1.0
1905            0.0    15.0   1.0
...             ...     ...   ...
2010          327.0   230.0  36.0
2011          333.0   231.0  36.0
...
```

## Plotly Express

Plotly 提供了一个[`express`模块](https://plotly.com/python/plotly-express/)，可以快速绘制图表草图，非常适合在 notebook 中进行探索性迭代。该模块提供了折线图、柱状图等的高级对象，并且可以接受 Pandas 数据框作为参数，解释列数据^(2)。我们刚刚创建的区域数据框可以直接被 Plotly express 使用，只需几行代码即可构建折线图：

```python
# load the express module
import plotly.express as px
# use the line method with a suitable dataframe
fig = px.line(df_regions)
fig.show()
```

![dpj2 1402](img/dpj2_1402.png)

###### 图 14-2\. 使用 Plotly 绘制的累计奖项

这将生成图 14-2（左）中的图表。请注意，默认情况下行索引标签用作 x 轴，鼠标悬停时出现的工具提示显示了关于折线段的信息。

另一件需要注意的事情是，图例标签取自分组索引，在本例中是*country*。我们可以通过重新标记为更合理的内容来轻松修复这个问题，在本例中是*Regions*：

```python
fig = px.line(df_regions, labels={'country': 'Regions'})
fig.show()
```

Plotly Express 易于使用，并引入了一些新颖的图表^(3)。对于快速数据草图，它与直接在数据框上工作的 Pandas Matplotlib 包装器相竞争。但如果你想对图表有更多控制并真正利用 Plotly 的优势，我建议专注于使用 Plotly figures 和 graph-objects。这个 API 更复杂，但功能显著更强大。它也与 JavaScript API 相对应，这意味着你本质上是在学习两个库——正如我们将在本章后面看到的，这是一件非常有用的事情。

## Plotly Graph-objects

使用 Plotly graph-objects 需要更多的样板代码，但无论是创建柱状图、小提琴图、地图等，其模式本质上是相同的。其思想是使用 graph-object 数组，如散点（线模式下的线）、柱状图、蜡烛图、箱线图等，作为图表的数据。布局对象用于提供其他图表功能。

以下代码生成图 14-2（右）中的图表。请注意鼠标悬停时的自定义工具提示。

```python
import plotly.graph_objs as go

traces = [] 
for region in regions:
    name = region['label']
    traces.append(
        go.Scatter(
            x=df_regions.index, # years
            y=df_regions[name], # cum. prizes
            name=name,
            mode="lines", 
            hovertemplate=f"{name}<br>%{{x}}<br>$%{{y}}<extra></extra>" 
        )
    )
layout = go.Layout(height=600, width=600,\ 
    xaxis_title="year", yaxis_title="cumulative prizes")
fig = go.Figure(traces, layout) 
fig.show()
```

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO4-1)

我们将创建一个折线 graph-object 数组，用作图表的数据。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO4-2)

在线模式下，散点对象会连接点。

![3](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO4-3)

你可以提供一个 HTML 字符串模板，该模板将在鼠标悬停时显示。此时会提供`x`和`y`变量。

![4](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO4-4)

除了数据，我们还提供一个布局对象，定义图表的尺寸、x 轴标题等。

![5](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO4-5)

使用我们的 graph-object 数组和布局创建一个图表。

## 使用 Plotly 进行地图绘制

Plotly 的另一个主要优势是其地图库，特别是其集成强大的[Mapbox 生态系统](https://plotly.com/python/mapbox-layers/)的能力，这是网络上最强大的基于瓦片的地图资源之一。Mapbox 瓦片系统快速高效，为雄心勃勃的地图可视化提供了可能性。

让我们使用诺贝尔奖数据集来演示一些 Plotly 地图绘制，旨在可视化奖项的全球分布。

首先，我们将创建一个数据框，包含获奖国家按类别的奖项统计，并通过聚合类别数字添加一个*Total*列。

```python
df_country_category = df.groupby(['country', 'category'])\
    .size().unstack()
df_country_category['Total'] = df_country_category.sum(1)
df_country_category.head(3) # top three rows
#category   Chemistry  Economics  Literature  Peace  Physics  \
#country
#Argentina        1.0        NaN         NaN    2.0      NaN
#Australia        NaN        1.0         1.0    NaN      1.0
#Austria          3.0        1.0         1.0    2.0      4.0
#
#category   Physiology or Medicine  Total
#country
#Argentina                     2.0    5.0
#Australia                     6.0    9.0
#Austria                       4.0   15.0
```



我们将使用那个`Total`列来对行进行阈值筛选，将国家限制为至少获得过三次诺贝尔奖的国家。我们会复制这个切片，以避免在尝试修改视图时出现任何 Pandas 数据框错误。

```
df_country_category = df_country_category.\
    loc[df_country_category.Total > 2].copy()
df_country_category
```

有了按国家统计的奖项数据，我们需要一些地理数据，即各国质心（中心）的坐标。这是一个展示[Geopy](https://github.com/geopy/geopy)的好机会，这是一个很酷的小型 Python 库，专门用于完成这项工作，以及其他许多地理相关任务。

首先使用 pip 或类似工具安装：

```
!pip install geopy
```

现在我们可以使用`Nominatim`模块，根据我们的国家名称字符串提供位置信息。我们通过提供一个`user-agent`字符串来创建一个`geolocator`。

```
from geopy.geocoders import Nominatim

geolocator = Nominatim(user_agent="nobel_prize_app")
```

使用`geolocator`，我们可以遍历数据框索引中的几个国家，以展示可用的地理数据：

```
for name in df_country_category.index[:5]:
    location = geolocator.geocode(name)
    print("Name: ", name)
    print("Coords: ", (location.latitude, location.longitude))
    print("Raw details: ", location.raw)
#Name:  Argentina
#Coords:  (-34.9964963, -64.9672817)
#Raw details:  {'place_id': 284427148, 'licence': 'Data ©
#OpenStreetMap contributors, ODbL 1.0\. https://osm.org/
#copyright', 'osm_type': 'relation', 'osm_id': 286393,
#'boundingbox': ['-55.1850761', '-21.7808568', '-73.5605371',
#[...] }
```

让我们使用`geolocator`为我们的数据框添加地理纬度（`Lat`）和经度（`Lon`）列：

```
lats = {}
lons = {}
for name in df_country_category.index:
    location = geolocator.geocode(name)
    if location:
        lats[name] = location.latitude
        lons[name] = location.longitude
    else:
        print("No coords for %s"%name)

df_country_category.loc[:,'Lat'] = pd.Series(lats)
df_country_category.loc[:,'Lon'] = pd.Series(lons)
df_country_category
#category   Chemistry  Economics  Literature  Peace  Physics  \
#country
#Argentina        1.0        NaN         NaN    2.0      NaN
#Australia        NaN        1.0         1.0    NaN      1.0
#
#category   Physiology or Medicine  Total        Lat         Lon
#country
#Argentina                     2.0    5.0 -34.996496  -64.967282
#Australia                     6.0    9.0 -24.776109  134.755000
```

我们将使用一些地图标记来反映不同国家的奖项数量。我们希望圆圈的大小能反映奖项总和，因此需要一个小函数来获取合适的半径。我们将设置一个`scale`参数，以便手动调整标记大小。

```
def calc_marker_radius(size, scale=5):
    return np.sqrt(size/np.pi) * scale
```

![dpj2 1403](img/dpj2_1403.png)

###### 图 14-3\. 使用 Plotly Express 进行快速制图

与基础图表一样，Plotly Express 也提供了一个映射选项，允许使用 Pandas 数据框快速创建地图。Express 有一个专门的`scatter_mapbox`方法，返回一个图形对象。这里我们使用这个图形对象对地图布局进行一些更新，使用 Plotly 提供的免费地图样式之一（`carto-positron`）。

```
import plotly.express as px
init_notebook_mode(connected=True)

size = df_country_category['Total'].apply(calc_marker_radius, args=(16,)) 
fig = px.scatter_mapbox(df_country_category, lat="Lat", lon="Lon", 
                        hover_name=df_country_category.index, 
                        hover_data=['Total'],
                        color_discrete_sequence=["olive"],
                        zoom=0.7, size=size)
fig.update_layout(mapbox_style="carto-positron", width=800, height=450) 
fig.update_layout(margin={"r":0,"t":0,"l":0,"b":0})
fig.show()
```

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO5-1)

创建一个用于圆形标记半径的尺寸数组。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO5-2)

`mapbox`接受一个用于标记放置的纬度和经度数组，以及我们计算出的`size`数组。`Zoom`表示*摄像机*在地球上方的位置，0.7 是标准的全局默认值。

![3](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO5-3)

`Hover name`给出鼠标悬停工具提示的标题，`data`是我们想要的任何额外信息，在本例中是`Total`列。

![4](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO5-4)

Plotly 提供了许多免费使用的[地图样式瓦片集](https://plotly.com/python/reference/layout/mapbox/#layout-mapbox-style)。

![dpj2 1404](img/dpj2_1404.png)

###### 图 14-4\. 使用 Plotly 的 graph-objects 进行制图

与基础图表一样，Plotly 也提供了一个更强大的数据+布局映射选项，遵循熟悉的模式，创建一个图表*轨迹*数组和一个布局来指定图例框、标题、地图缩放等内容。以下是制作我们的诺贝尔地图的方法：

```
mapbox_access_token = "pk.eyJ1Ij...JwFsbg" 

df_cc = df_country_category

site_lat = df_cc.Lat 
site_lon = df_cc.Lon
totals = df_cc.Total
locations_name = df_cc.index

layout = go.Layout(
    title='Nobel prize totals by country',
    hovermode='closest',
    showlegend=False,
    margin ={'l':0,'t':0,'b':0,'r':0},
    mapbox=dict(
        accesstoken=mapbox_access_token,
        # we can set map details here including center, pitch and bearing..
        # try playing  with these.
# bearing=0,
# #         center=dict(
# #             lat=38,
# #             lon=-94
# #         ),
# pitch=0,
        zoom=0.7,
        style='light'
    ),
    width=875, height=450
)

traces = [
            go.Scattermapbox(
            lat=site_lat,
            lon=site_lon,
            mode='markers',
            marker=dict(
                size=totals.apply(calc_marker_radius, args=(7,)),
                color='olive',
                opacity=0.8
            ),
            text=[f'{locations_name[i]} won {int(x)} total prizes'\
                for i, x in enumerate(totals)],
            hoverinfo='text'
             )
]

fig = go.Figure(traces, layout=layout)
fig.show()
```

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO6-1)

Plotly 提供了许多免费的、基于开放街道地图的地图集，但要使用 Mapbox 特定的图层，你需要获取一个[mapbox 访问令牌](https://plotly.com/python/mapbox-layers/#mapbox-access-tokens-and-when-you-need-them)。这些令牌可免费用于个人用途。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO6-2)

我们将以更用户友好的形式存储数据框的列和索引。

生成的地图如图 14-4（左）所示。注意鼠标悬停时产生的自定义工具提示。图 14-4（右）显示了用户交互的结果，平移和缩放以突出显示欧洲的奖项分布。

让我们扩展地图，添加一些自定义控件，使用按钮来选择要可视化的奖项类别。

## 使用 Plotly 添加自定义控件

Plotly 交互式地图的一个很酷的功能是能够在 Python 中添加[自定义控件](https://plotly.com/python/#controls)，这些控件可以移植到网页上作为 HTML+JS 控件。在我看来，控件 API 有点笨拙，并且仅限于一小部分控件，但能够添加数据集选择器、滑块、过滤器等是一个巨大的优势。这里我们将在诺贝尔地图上添加几个按钮，允许用户按类别筛选数据集。



在继续之前，我们需要将按国家和类别统计的奖项数据框中的非数字值替换为零，以避免 Plotly 标签错误。你可以在前两行中看到这些值：

```
df_country_category.head(2)
# Out:
#  category   Chemistry  Economics  Literature  Peace  Physics  \
# country
# Argentina        1.0        NaN         NaN    2.0      NaN
# Australia        NaN        1.0         1.0    NaN      1.0
```

一行 Pandas 代码就能用零填充这些 `NaN`，并就地进行更改。

```
df_country_category.fillna(0, inplace=True)
```

这将涉及一个与之前使用的略有不同的 Plotly 模式。我们将首先创建带有布局的图形，然后通过遍历诺贝尔奖类别，使用 `add_trace` 添加数据轨迹，并在此过程中将按钮添加到 `button` 数组。然后，我们将使用布局的 `update` 方法将这些按钮添加到布局中。

```
# ...
categories = ['Total', 'Chemistry',   'Economics', 'Literature',\
    'Peace', 'Physics','Physiology or Medicine',]
# ...
colors = ['#1b9e77','#d95f02','#7570b3','#e7298a','#66a61e','#e6ab02','#a6761d']
buttons = []
# ... 按照之前的方式定义布局
fig = go.Figure(layout=layout)
default_category = 'Total'

for i, category in enumerate(categories):
    visible = False
    if category == default_category: 
        visible = True
    fig.add_trace(
        go.Scattermapbox(
            lat=site_lat,
            lon=site_lon,
            mode='markers',
            marker=dict(
                size=df_cc[category].apply(calc_marker_radius, args=(7,)),
                color=colors[i],
                opacity=0.8
            ),
            text=[f'{locations_name[i]} prizes for {category}: {int(x)}'\
                  for i, x in enumerate(df_cc[category])],
            hoverinfo='text',
            visible=visible
             ),
    )
    # 我们从一个布尔值为 False 的掩码数组开始，每个类别（包括“总计”）一个
    # 在 Python 中 [True] * 3 == [True, True, True]
    mask = [False] * len(categories)
    # 现在我们将对应于当前类别的掩码索引设置为 True
    # 即按钮“Chemistry”的掩码为 [False, True, False, False, False, False]
    mask[categories.index(category)] = True
    # 现在我们可以使用该布尔掩码向按钮列表添加一个按钮
    buttons.append(
            dict(
                label=category,
                method="update",
                args=[{"visible": mask}], 
            ),
    )

fig.layout.update( 
    updatemenus=[
        dict(
            type="buttons",
            direction="down",
            active=0,
            x=0.0,
            xanchor='left',
            y=0.65,
            showactive=True, # 显示最后点击的按钮
            buttons=buttons
        )
    ]
)

fig.show()
```

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO7-1)

类别标记集最初是不可见的——只显示默认的 *总计*。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO7-2)

我们使用掩码为该按钮设置可见性数组，该数组只会使关联的类别数据标记可见。

![3](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO7-3)

现在我们将按钮添加到布局中，调整方向（向下）并使用 `x` 和 `y` 定位，将按钮组的中心垂直放置，按钮框锚定在左侧。

![dpj2 1405](img/dpj2_1405.png)

###### 图 14-5\. 向 Plotly 地图添加自定义控件

点击按钮（参见图 14-5）会通过应用按钮的可见性掩码来显示与该类别相关的数据标记。虽然这感觉有点笨拙，但它是通过按钮按压过滤数据的可靠方法。与本章后面我们将看到的 JavaScript+HTML 控件不同，你无法对按钮进行太多样式设置。

# 使用 Plotly 从笔记本到 Web

现在我们已经让 Plotly 图表在笔记本中显示，让我们看看如何将它们转移到一个小型 Web 演示文稿中。我们将使用 Plotly `offline` 模块中的 `plot` 函数来生成所需的可嵌入 HTML+JS，因此让我们首先导入它。

```
from plotly.offline import plot
```

使用 `plot`，我们可以从图形创建一个可嵌入的字符串，该字符串可以直接用于 Web。它包含引导 Plotly JavaScript 库和创建图表所需的必要 HTML 和 JavaScript 标签。

```
embed_string = plot(fig, output_type='div', include_plotlyjs="cdn")
embed_string
#'<div>                        <script type="text/javascript">window.PlotlyConfig
#= {MathJaxConfig: \'local\'};</script>\n        <script src="https://cdn.plot.ly/
#plotly-2.9.0.min.js"></script>                <div
#id="195b2d71-f59d-4f8a-a40a-3b8c797a918b" class="plotly-graph-div"
#style="height:600px; width:600px;"></div>            <script type="text/
#javascript"> [...]    </script>
#</div>'
```

如果我们整理一下这个字符串，会发现它分解为四个部分：一个带有图表 ID 和一些 JavaScript 的 HTML `div` 标签，其中包含 `newPlot` 调用，数据和布局作为参数传入。

```
<div>
  <!-- (1) JavaScript Plotly 配置，与 JavaScript (.js) 文件一起放置 -->
  <script type="text/javascript">window.PlotlyConfig = {MathJaxConfig: 'local'};
  </script>
  <!-- (2) 放置在 HTML 文件底部，从云（内容分发网络）导入 Plotly 库 -->
  <script src="https://cdn.plot.ly/plotly-2.9.0.min.js"></script>
  <!-- 为图表创建一个内容 div，带有 id 标签（将被填充）
     (3) !! 将此 div 放在代码笔的 HTML 部分中 !! -->
  <div id="4dbeae4f-ed9b-4dc1-9c69-d4bb2a20eaa7" class="plotly-graph-div"
       style="height:100%; width:100%;"></div>

  <script type="text/javascript">
    // (4) 此标签内的所有内容都放入 JavaScript (.js) 文件中 -->
    window.PLOTLYENV=window.PLOTLYENV || {};
    // 通过 id 获取上面的 'div' 标签，并使用嵌入的数据和注释调用 Plotly 的 JS API
    if (document.getElementById("4dbeae4f-ed9b-4dc1-9c69-d4bb2a20eaa7"))
    {                    Plotly.newPlot("4dbeae4f-ed9b-4dc1-9c69-d4bb2a20eaa7",
                      [{"mode":"lines","name":"Korea, South",
                      "x": [0,1,2,3,4,5,6,7,8,9,10,11,12,...]}])
                };
  </script>

</div>
```

虽然我们可以直接将 HTML+JS 粘贴到网页中并看到图表渲染，但更好的做法是将 JS 和 HTML 关注点分离。首先，我们将图表 div 放在一个带有几个标题、一些信息框容器等的小型网页中。

```
<!-- index.xhtml -->
<div class="main">
  <h1 class='title'>诺贝尔奖</h1>
  <h2>使用 Plotly 从笔记本到 Web</h2>

  <div class="intro">
    <p>挖掘出的一些数据精华 [...]</p>
  </div>

  <div class="container" id="by-country-container">

    <div class="info-box">
      <p>此图表显示了按地区统计的累计诺贝尔奖获奖情况，取每个地区获奖最多的两三个国家。[...]</p>
    </div>

    <div class="chart-wrapper" id="by-country">
      <div id="bd54c166-3733-4b20-9bb9-694cfff4a48e" 
      class="plotly-graph-div" style="height:100%; width:100%;"></div>
    </div>
  </div>
</div>

<script scr="scripts/plotly_charts.js"></script>
<script src="https://cdn.plot.ly/plotly-2.9.0.min.js"></script> 
```

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO8-1)

Plotly 生成的 `div` 容器，其 id 对应于 JavaScript 图表。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO8-2)

Plotly 生成的用于导入 JS 图表库的 script 标签。

我们将剩余两个 JavaScript 标签的内容放入一个 `plotly_charts.js` JS 文件中：



# 使用 Plotly 创建原生 JavaScript 图表

能够轻松地将喜爱的图表从笔记本环境转移到网页上固然很好，但如果需要进行微调，就不得不在笔记本和网页开发环境之间来回切换。时间一长，这可能会变得很烦人。Plotly 一个非常酷的地方在于，你仿佛是在免费学习一个 JavaScript 图表库。Python 和 JS 的图表模式非常相似，因此无论是将 Python 图表代码转换为 JS，还是从头开始编写 JS 图表，都很容易。让我们通过将一个 Seaborn 图表转换为 JavaScript Plotly 图表来演示这一点。

在“获奖时年龄”一节中，我们使用 Seaborn 生成了一些小提琴图。要将它们转移到网页上，我们首先需要一些数据。转移小型数据集的一个有用方法是将精炼后的数据集转换为 JSON，然后只需复制生成的字符串，将其粘贴到 JS 文件中，再将字符串解析为 JS 对象。首先，我们使用 Pandas 创建一个仅包含 `award_age` 和 `gender` 列的小数据集，然后生成所需的 JSON 对象数组：

```
df_select = df[['gender', 'award_age']]
df_select.to_json(orient='records')
#'[{"gender":"male","award_age":57},{"gender":"male","award_age":80},
#{"gender":"male","award_age":49},{"gender":"male","award_age":59},
#{"gender":"male","award_age":49},{"gender":"male","award_age":46},...}]'
```

我们可以获取这个 JSON 字符串，将其粘贴到 JS 文件中，并使用内置的 JSON 库将字符串解析为 JS 对象数组。

```
let data = JSON.parse('[{"gender":"male","award_age":57}
',{"gender":"male","award_age":80},'
'{"gender":"male","award_age":49},{"gender":"male","award_age":59},'
'{"gender":"male","award_age":48}, ... ]')
```

数据到手后，我们需要一个简单的 HTML 脚手架，其中包含一个图表容器（Id 为 `award_age`），用于容纳 Plotly 图表：

```
<div class="main">
  <h1 class='title'>The Nobel Prize</h1>
  <!-- ... -->
    <div class="chart-wrapper">
      <div class='chart' id='award_age'></div> 
  </div>

</div>

<script src="https://cdn.plot.ly/plotly-2.9.0.min.js"></script>
```

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO10-1)

我们将使用此容器的 Id 来告诉 Plotly 在哪里构建图表。

现在我们可以构建第一个原生 JS Plotly 图表了。其模式与我们在笔记本中看到的 Python Plotly 图表相似。首先，我们创建一个包含一些图表对象的数据数组（`traces`），然后创建一个布局来提供标题、标签、颜色等。接着，我们使用 `newPlot` 来构建图表。与 Python 的主要区别在于，`newPlot` 的第一个参数是要在其中构建图表的容器的 Id。

```
var traces = [{ 
  type: 'violin',
  x: data.map(d => d.gender), 
  y: data.map(d => d.award_age),
  points: 'none',
  box: {
    visible: true
  },
  line: {
    color: 'green',
  },
  meanline: {
    visible: true
  },
}]

var layout = {
  title: "Nobel Prize Violin Plot",
  yaxis: {
    zeroline: false
  }
}

Plotly.newPlot('award_age', traces, layout); 
```

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO11-1)

按照通常的 Plotly 模式，我们首先创建一个图表对象数组。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO11-2)

我们使用 JS 数组的 `map` 方法和简写的箭头函数来生成获奖者性别和年龄的数组。

![3](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO11-3)

Plotly 将把图表渲染到我们 id 为 `award_age` 的 `div` 容器中。

![dpj2 1407](img/dpj2_1407.png)

###### 图 14-7\. 使用 Plotly JS 生成的小提琴图

生成的小提琴图如图 14-7 所示。如你所见，Plotly 的 JS API 与 Python 的相匹配，而且可以说更加简洁。将数据提供与图表构建分离，使得代码库更易于操作，也意味着调整和微调无需返回 Python API。对于小型数据草图，解析 JSON 字符串可以快速完成任务。但如果你想手头有更大的数据集，并真正利用 JS 网络环境的强大功能，标准的数据提供方式是通过 JSON 文件^(4)。对于几兆字节的数据集，这为数据可视化者提供了最大的灵活性。

## 获取 JSON 文件

将数据传递到网页的另一种方法是将数据框导出为 JSON，然后使用 JavaScript 获取它，进行任何必要的进一步处理，然后将其传递给原生 JS 图表库（或 D3）。这是一个非常灵活的工作流程，为 JS 数据可视化提供了最大的自由度。这种权力分离，让 Python 专注于其数据处理优势，而 JavaScript 发挥其卓越的数据可视化能力，提供了一个数据可视化的最佳平衡点，也是制作雄心勃勃的网页数据可视化最常见的方法。

首先，我们将使用专用方法将诺贝尔获奖者数据框保存为 JSON。通常我们希望数据以对象数组的形式呈现，这需要 `orient` 参数设置为 `records`。

```
df.to_json('nobel_winners.json', orient='records')
```

有了 JSON 数据集，让我们像上一节那样，使用 JavaScript API 来生成一个 Plotly 图表。我们需要一个简单的 HTML，包括一个用于构建图表的带 id 的容器，以及一个用于导入我们 JS 代码的 script 链接。

```
<!-- index.xhtml -->
<link rel="stylesheet" href="styles/index.css">

<div class="main">
  <h1 class='title'>The Nobel Prize</h1>
  <!-- ... -->
    <div class="chart-wrapper">
      <div class='chart' id='gender-category'> </div> 
    </div>
  </div>
</div>

<script src="https://cdn.plot.ly/plotly-2.9.0.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/d3/7.4.2/d3.min.js"></script>
<script src="scripts/index.js"></script> 
```

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO12-1)

我们将使用 id 来告诉 Plotly 在哪里构建图表。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO12-2)

从 scripts 文件夹导入 index JS 文件。



在我们的 JS 入口文件中，我们使用 D3 的`json`工具方法导入诺贝尔奖得主数据集，并将其转换为一个 JS 对象数组。然后，我们将数据传递给一个`makeChart`函数，Plotly 将在其中施展其魔力。

```javascript
// scripts/index.js
d3.json('data/nobel_winners.json').then(data => {
  console.log("Dataset: ", data)
  makeChart(data)
})
```

控制台显示了我们的获奖者数组：

```javascript
[
  {category: 'Physiology or Medicine', country: 'Argentina',
   date_of_birth: -1332806400000, date_of_death: 1016928000000,
   gender: 'male', …},
  {category: 'Peace', country: 'Belgium',
   date_of_birth: -4431715200000, date_of_death: -1806278400000,
   gender: 'male', …}
   [...]
]
```

在`makeChart`函数中，我们使用 D3 非常便捷的[rollup 方法](https://observablehq.com/@d3/d3-group)按性别和类别对诺贝尔数据集进行分组，然后通过获取返回的成员数组的长度来提供各组的大小。

```javascript
function makeChart(data) {
  let cat_groups = d3.rollup(data, v => v.length, 
                      d=>d.gender, d=>d.category)
  let male = cat_groups.get('male')
  let female = cat_groups.get('female')
  let categories = [...male.keys()].sort() 

  let traceM = {
    y: categories,
    x: categories.map(c => male.get(c)), 
    name: "male prize total",
    type: 'bar',
    orientation: 'h'
  }
    let traceF= {
    y: categories,
    x: categories.map(c => female.get(c)),
    name: "female prize total",
    type: 'bar',
    orientation: 'h'
  }

  let traces = [traceM, traceF]
  let layout = {barmode: 'group', margin: {l:160}} 

  Plotly.newPlot('gender-category', traces, layout)
}
```

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO13-1)

从获奖者对象数组中，`rollup`先按性别分组，再按类别分组，然后将结果组的数组大小/长度作为 JS `Map`给出：`{male: {Physics: 199, Economics: 74, …}, female: {…}}`。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO13-2)

我们使用 JS 的`…` [展开运算符](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax)从类别键生成一个数组，然后对其进行排序，以生成我们水平条形图的 y 值。

![3](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO13-3)

我们将排序后的类别映射到其对应的组值，以提供条形图的高度。

![4](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO13-4)

我们增加了水平条形图的左边距，以容纳较长的标签。

![dpj2 1408](img/dpj2_1408.png)

###### 图 14-8\. 使用 Plotly JS 生成的条形图

生成的条形图如图 14-8 所示。有了完整的诺贝尔奖得主数据集，无需在 Python 和 JS 之间切换上下文，就能轻松生成各种图表。Plotly API 非常直观且易于探索，使其成为数据可视化工具集的绝佳补充。让我们看看用几个 HTML+JS 自定义控件扩展它有多么容易。

# 使用 JavaScript 和 HTML 实现用户驱动的 Plotly

正如我们在“使用 Plotly 添加自定义控件”中所看到的，Plotly 允许你在 Python 中添加自定义控件，如按钮或下拉菜单，这些控件可以作为 JS 驱动的 HTML 控件转移到 Web 上。虽然这是 Plotly 一个非常有用的功能，但它在控件的放置和样式方面有些局限。更新 Plotly Web 图表的另一种方法是使用原生的 JS+HTML 控件来更改图表、过滤数据集或调整样式。事实证明，这非常容易实现，并且，掌握一点 JS 知识，它代表了一种更灵活、更强大的控制设置。

让我们使用我们在“使用 Plotly 的原生 JavaScript 图表”中刚刚构建的图表之一来演示一些 JS 自定义控件。我们将添加一个下拉菜单，允许用户更改显示的 x 轴分组。两个显而易见的选项是现有的按性别细分，以及一个按奖项类别对年龄进行分组。

首先，我们将在页面上添加一个 HTML 下拉菜单（`select`），并使用一些 flex-box CSS 将其居中：

```html
<div class="main">
  <h1 class='title'>The Nobel Prize</h1>
  <h2>From notebook to the web with Plotly</h2>

  <!-- ... -->
  <div class="container">
  <!-- ... -->
    <div class="chart-wrapper">
      <div class='chart' id='violin-group'> </div>
    </div>
  </div>

  <div id="chart-controls">

    <div id="nobel-group-select-holder">
      <label for="nobel-group">Group:</label>
      <select name="nobel-group" id="nobel-group"></select> 
    </div>

  </div>

</div>
```

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO14-1)

这个`select`标签将包含`option`标签，这些标签将通过 JS 和 D3 添加。

一些 CSS 将使控件容器中的任何控件居中，并调整字体样式。

```css
#chart-controls {
  display: flex;
  justify-content: center;
  font-family: sans-serif;
  font-size: 0.7em;
  margin: 20px 0;
}

select {
  padding: 2px;
}
```

现在我们有了一些 HTML 基础，我们将使用一些 JS 和 D3 将`select`标签添加到我们的分组控件中。但首先，我们将调整 Plotly 绘图函数，使其能够用新的分组进行更新。JSON 数据像以前一样导入，但现在数据存储为一个局部变量，并用于更新 Plotly 小提琴图。这个`updateChart`函数使用 Plotly 的[`update`方法](https://plotly.com/javascript/plotlyjs-function-reference/#plotlyupdate)来创建图表。它的工作方式类似于`newPlot`，但旨在在数据或布局发生变化时调用，以高效地重绘图表以反映任何更改。

我们还有一个新的`selectedGroup`变量，它将在下拉选择中用于更改正在绘制的字段。

```javascript
let data
d3.json("data/nobel_winners.json").then((_data) => {
  console.log(_data);
  data = _data
  updateChart();
});

let selectedGroup = 'gender' 

function updateChart() {
  var traces = [
    {
      type: "violin",
      x: data.map((d) => d[selectedGroup]), 
      y: data.map((d) => d.award_age),
      points: "none",
      box: {
        visible: true
      },
      line: {
        color: "green"
      },
      meanline: {
        visible: true
      }
    }
  ];

  var layout = {
    title: "Age distributions of the Nobel prize-winners",
    yaxis: {
      zeroline: false
    },
    xaxis: {
      categoryorder: 'category ascending' 
    }
  };

  Plotly.update("violin-group", traces, layout); 
}
```

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO15-1)

`selectedGroup`变量允许用户更改 x 轴分组。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO15-3)

我们希望奖项分组按字母顺序呈现（从*Chemistry*开始），因此对布局进行此更改。

![3](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO15-4)

我们调用`update`来代替`newPlot`，它具有相同的签名，但用于反映数据（`traces`）或布局的更改。

有了`updateChart`方法，我们现在需要添加选择选项和一个回调函数，当用户更改奖项分组时调用该函数。

```javascript
let availableGroups = ['gender', 'category']
availableGroups.forEach((g) => {
  d3.select("#nobel-group") 
    .append("option")
    .property("selected", g === selectedGroup) 
    .attr("value", g)
    .text(g);
});

d3.select("#nobel-group").on("change", function (e) {
  selectedGroup = d3.select(this).property("value"); 
  updateChart();
});
```

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO16-1)



对于每个可用的分组，我们使用 D3 通过 id 选择下拉菜单，并追加一个 `<option>` 标签，其文本和值都设置为分组字符串。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO16-2)

这通过将 `selected` 属性设置为 true，确保初始选中的值是 `selectedGroup`。

![3](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO16-3)

我们使用 D3 在用户做出选择时添加一个回调函数。这里我们获取选项的值（`gender` 或 `category`），并用它来设置 `selectedGroup` 变量。然后我们更新图表以反映这一变化。

现在连接工作已完成，我们有了一个分组下拉菜单，它会改变小提琴图以反映所选的分组。图 14-9 展示了选择奖项类别分组的结果。请注意，Plotly 很贴心地旋转了类别分组标签以防止重叠。

![dpj2 1409](img/dpj2_1409.png)

###### 图 14-9\. 添加一个下拉菜单来控制 Plotly

我们将在后面的章节中看到更多 HTML 控件的实际应用，届时将演示按钮和单选框。在 JS 中创建控件比 Python 驱动的选项灵活得多，代价是需要少量的前端开发技巧。

# 结论

在本章中，我们已经了解了如何将笔记本探索中生成的最佳图表转换为网页演示。有许多可用的选项，从静态的 PNG 图片（可能带有一些额外的 Matplotlib 样式），到交互式的 Plotly 图表（使用自定义 JavaScript 控件）。数据可以嵌入在 Plotly 图表调用中，使用 Plotly 的离线库生成，或者作为 JSON 字符串（非常适合数据草图）或文件导入。

Plotly 是一个很好的图表库，在学习 Python API 的过程中，你几乎也同时学习了 JS API，这是一个很大的优势。对于常规和一些专业（例如机器学习）图表来说，它是一个很好的选择。对于任何稍微定制化或复杂一些的需求，D3 提供了更强大的功能，我们将在接下来的章节中看到。

^(1) [Bokeh](https://bokeh.org/) 是一个值得考虑的替代方案。

^(2) 你可以使用数据框的 `T` 操作符轻松地将数据框转置为所需的列式形式。

^(3) 请参阅 [Plotly 网站](https://plotly.com/python/) 获取一些演示。

^(4) 对于更高级的、用户驱动的、涉及大型数据集的数据可视化，带有 API 的数据服务器是另一种途径。

# 第 15 章\. 构想一个诺贝尔奖可视化

在第 13 章中，我们探索了诺贝尔奖数据集，试图根据数据中能够吸引和教育观众的方面，寻找有趣的故事。我们发现了一些有趣的点，其中包括：

*   玛丽亚·格佩特，除了居里夫人外唯一获得物理学诺贝尔奖的女性

*   二战后美国诺贝尔奖的激增，超过了欧洲三大获奖国——英国、德国和法国——不断下降的总数

*   大洲奖项分布的差异

*   当奖项总数按人口规模调整后，斯堪的纳维亚国家的主导地位

这些以及许多其他叙述需要特定类型的可视化。比较各国诺贝尔奖数量可能最好通过传统的柱状图来实现，而地理奖项分布则需要地图。在本章中，我们将尝试设计一个现代的、交互式的可视化，融入我们在探索数据集时发现的一些关键故事。

# 它是为谁设计的？

构想可视化时，首要考虑的是其目标受众。打算在画廊或博物馆展示的可视化，与打算用于内部仪表板的可视化可能大不相同，即使它们可能使用相同的数据集。本书预期的诺贝尔奖可视化，其主要约束是它需要教授 D3 的关键子集以及创建现代交互式网页可视化所需的 JavaScript。它是一个相当非正式的数据可视化，应该兼具娱乐性和信息性。它不需要专业的受众。

# 选择视觉元素

我们诺贝尔奖可视化的第一个约束是它必须足够简单，以便教学并提供一套关键的 D3 技能。但即使没有这个约束，限制任何可视化的范围也可能是明智的。这个范围在很大程度上取决于上下文，^(1) 但是，就像在许多学习情境中一样，少即是多。过多的交互性可能会让用户不知所措，并稀释我们可能希望讲述的任何故事的影响力。

考虑到这一点，让我们看看我们想要包含的关键元素以及它们将如何进行视觉排列。

某种形式的菜单栏是必须的，它允许用户与可视化交互并操作数据。其功能将取决于我们选择讲述的故事，但它肯定会提供某种方式来探索或过滤数据集。

理想情况下，可视化应该按年份显示每个奖项，并且当用户通过菜单栏细化数据时，此显示应自动更新。鉴于国家和地区趋势是关注点，应包含一张地图，突出显示所选的获奖国家，并给出其奖项数量的某种指示。柱状图是比较各国奖项数量的最佳方式，这也应该动态适应任何数据变化。还应该提供选择，是按国家计算奖项的绝对数量，还是考虑各自的人口规模后按人均计算。

为了个性化可视化，我们应该能够选择单个获奖者，显示任何可用的照片以及我们从维基百科抓取的简短传记。这需要一个当前选定获奖者的列表和一个用于显示所选个人的窗口。

上述元素提供了足够的范围来讲述我们在上一章中发现的关键故事，并且稍加调整应该能适应标准的表单尺寸。^(2)

我们的诺贝尔奖可视化对所有设备使用固定尺寸，这意味着为了适应较小的设备（如上一代智能手机或平板电脑），需要在较大、更高分辨率的设备上做出妥协。我发现对于许多可视化工作，固定尺寸能让你对视觉内容块、信息框、标签等的特定放置位置有急需的控制力。对于某些可视化，特别是多元素仪表板，可能需要不同的方法。[响应式网页设计 (RWD)](http://bit.ly/1rtE9CE) 试图调整可视化的外观和感觉，以针对特定设备进行优化。一些流行的 CSS 库，如 [Bootstrap](http://getbootstrap.com/)，会检测设备尺寸（例如，分辨率为 1,280×800 像素的平板电脑）并更改应用的样式表，以充分利用可用的屏幕空间。如果你需要精确控制视觉元素的放置位置，为你的可视化指定固定尺寸并在其中使用绝对定位是可行的方法。然而，你应该意识到 RWD 的挑战，特别是在需要构建多组件仪表板等类似场景时。

现在，让我们着手确定我们诺贝尔奖可视化各个元素的外观、感觉和要求，从主要的用户控件——菜单栏开始。

# 菜单栏

交互式可视化由用户选择选项、点击事物、操作滑块等驱动。这些允许用户定义可视化的范围，这就是为什么我们将首先处理它们。我们的用户控件将作为工具栏出现在可视化的顶部。



推动有趣发现的一个标准方法是允许用户在关键维度上筛选数据。对于我们诺贝尔奖可视化项目而言，显而易见的选项是类别、性别和国家，这也是我们上一章探索的重点。这些筛选器应当是累加的，因此，例如，选择性别为女性且类别为物理学，应该返回两位获奖的女性物理学家。除了这些筛选器，我们还应有一个单选按钮，用于在绝对数量和人均数量之间选择国家获奖者指标。

图 15-1 展示了一个符合我们要求的菜单栏。它位于我们可视化界面的顶部，包含用于筛选所需维度的选择器和一个用于选择国家获奖者指标（绝对数量或人均数量）的单选按钮。

![dpj2 1501](img/dpj2_1501.png)

###### 图 15-1\. 用户控制界面

菜单栏将位于我们可视化界面核心组件的上方，该核心组件是一个展示所有诺贝尔奖随时间变化的图表。接下来我们来描述它。

# 按年份划分的奖项

上一章展示了诺贝尔奖按国家划分的许多有趣历史趋势。我们还看到，尽管女性获奖者近年来有所增加，但在科学领域她们仍然远远落后。发现这些趋势的一种方法是在时间轴上展示所有诺贝尔奖，并提供一个筛选器，允许按性别、国家和类别（使用刚才讨论的菜单栏）选择奖项。

如果我们把可视化界面的宽度设为 1000 像素，那么考虑到需要覆盖 114 年的奖项，每个奖项大约可以分配到 8 像素，这足以区分它们。任何一年颁发的最高奖项数量是 14 个，发生在 2000 年，这为该元素提供了最小高度，即 8×14 像素，大约 120 像素。用颜色编码表示类别的圆形似乎是一个代表单个奖项的好方法，这将给我们一个类似于图 15-2 所示的图表。

![dpj2 1801](img/dpj2_1801.png)

###### 图 15-2\. 按年份划分的诺贝尔奖时间轴，按类别颜色编码

单个奖项是可视化的核心，因此我们将这个时间轴显著地放置在顶部，位于我们的中心元素之上，该中心元素应该是一张地图，反映奖项的国际性，并允许用户看到任何全球趋势。

# 展示所选诺贝尔奖国家的地图

地图绘制是 D3 的优势之一，提供了多种全球投影方式，从经典的墨卡托投影到 3D 球面呈现。^(3) 尽管地图显然引人入胜，但它们也经常被过度使用，并且在呈现非地理数据时可能不恰当。例如，除非你非常小心，否则较大的地理区域，如欧洲国家或美国各州，往往会压倒较小的区域，即使后者的人口要多得多。当你呈现人口统计信息时，这种偏差很难避免，并可能导致错误的呈现。^(4)

但诺贝尔奖是一个国际性奖项，按大洲划分的奖项分布是令人感兴趣的，这使得全球地图成为描绘筛选后数据的好方法。如果我们在每个国家的中心叠加一个填充圆圈来反映奖项指标（绝对数量或人均数量），那么我们就可以避免偏向较大的陆地。在欧洲，有许多陆地面积相对较小的国家，这些圆圈将会相交。通过使它们略微透明，^(5) 我们仍然可以看到叠加的圆圈，并且通过叠加不透明度，可以感受到奖项的密度。图 15-3 展示了这一点。

![dpj2 1901](img/dpj2_1901.png)

###### 图 15-3\. 奖项的全球分布

我们将为地图提供一个小工具提示，既作为展示如何构建这个便捷可视组件的方式，也有助于稍微帮助识别国家名称。图 15-4 展示了我们的目标效果。

![dpj2 1906](img/dpj2_1906.png)

###### 图 15-4\. 我们诺贝尔奖地图的简单工具提示

最后一个较大的元素将放置在地图下方：一个条形图，允许用户清晰地比较各国的诺贝尔奖数量。

# 展示各国获奖者数量的条形图

有大量证据表明，条形图非常适合进行数值比较。^(6) 一个可重新配置的条形图为我们的可视化提供了很大的灵活性，使其能够呈现用户引导的数据筛选、指标选择（即绝对数量与人均数量）等结果。

图 15-5 展示了我们将用于比较所选国家奖项收获的条形图。坐标轴刻度和条形都应动态响应用户交互，由菜单栏驱动（参见图 15-1）。条形图状态之间的动画过渡将是很好的，并且（正如我们将在“过渡”中看到的）在 D3 中几乎是免费获得的。除了具有吸引力之外，有理由认为这样的过渡也是有效的沟通者。参见这篇[斯坦福大学](http://stanford.io/1Ue3cBR)关于动画过渡在数据可视化中有效性的论文，以获得一些见解。

![dpj2 1505](img/dpj2_1505.png)

###### 图 15-5\. 条形图组件

在地图和条形图的旁边，我们将放置一个当前选定获奖者的列表和一个传记框，允许用户了解单个获奖者的一些信息。

# 所选获奖者列表

我们希望用户能够选择单个获奖者，并在可用时显示其迷你传记和照片。实现这一点最简单的方法是使用一个列表框，显示当前选定的获奖者，这些获奖者是使用菜单栏选择器从完整数据集中筛选出来的。按年份降序排列这些获奖者是一个合理的默认设置。尽管我们可以允许列表按列排序，但这似乎是一个不必要的复杂化。

一个带有列标题的简单 HTML 表格应该可以完成这项工作。它看起来会像图 15-6。

![dpj2 1506](img/dpj2_1506.png)

###### 图 15-6\. 所选获奖者列表

该列表将有可点击的行，允许用户选择一个单个获奖者，以显示在我们的最后一个元素中，即一个小型传记框。

## 带图片的迷你传记框

诺贝尔奖是颁发给个人的，每个人都有自己的故事。为了使我们的可视化更具人性化并丰富其内容，我们应该使用我们从维基百科抓取的个人迷你传记和图片（参见第 6 章），以显示从列表元素中选择个人的结果。

图 15-7 展示了一个传记框，其顶部有彩色边框表示奖项类别，颜色与我们的时间图表（图 15-2）共享，右上角有照片（如果可用），以及维基百科传记条目的前几段。

![dpj2 1507](img/dpj2_1507.png)

###### 图 15-7\. 所选获奖者的迷你传记，如果可用则包含图片

传记框完成了我们的可视化组件集合。我们现在可以将它们组合在我们指定的 1000×800 像素框架中。

# 完整的可视化

图 15-8 展示了我们完整的诺贝尔奖可视化，包含五个关键元素加上最顶部的用户控制界面，排列在 1000×800 像素的框架内。因为我们决定我们的时间轴应该占据首要位置，而全球地图相当需要占据中心位置，所以其他元素自然排列。条形图需要额外的宽度来容纳所有 58 个有标签的国家条形，而所选获奖者列表和迷你传记则很好地放置在右侧。

![dpj2 1601](img/dpj2_1601.png)

###### 图 15-8\. 完整的诺贝尔奖可视化



在进入下一章之前，让我们先总结一下我们的设想，届时我们将看到如何实现它们。

# 总结

在本章中，我们设想了我们的诺贝尔奖可视化，建立了一套最小的视觉元素集，用以讲述我们在上一章探索中发现的关键故事。这些元素完美地融入了我们的完整创作中，如图 15-8 所示。在接下来的章节中，我将向你展示如何构建各个元素，以及如何将它们拼接起来，形成一个现代的、交互式的网络可视化。我们将从 D3 的温和介绍开始，通过一个简单的柱状图故事。

^(1) 一个为专家设计的专用仪表板，可以比通用的教育可视化容纳更多的功能。

^(2) 使用像素度量时，值得跟踪不断变化的设备分辨率。截至 2015 年 5 月，几乎所有设备都能容纳 1000×800 像素的可视化。

^(3) 这些 3D 正交投影是“假的”，因为它们不使用 3D 图形上下文，例如 WebGL。[Jason Davies](https://www.jasondavies.com/maps/rotate/)、[bl.ocks.org](http://bl.ocks.org/dwtkns/4686432) 和 [nullschool](http://earth.nullschool.net/) 有一些很好的例子。

^(4) 参见 [xkcd](http://xkcd.com/1138/) 的一个例子。

^(5) 通过 CSS 属性 `opacity` 调整 RGBA 代码中的 alpha 通道，从 `0`（无）到 `1`（完全）。

^(6) 参见 Stephen Few 富有洞察力的[博客文章](http://www.perceptualedge.com/blog/?p=1492)。

# 第 16 章. 构建可视化

在第 15 章中，我们使用了我们对诺贝尔奖数据集的 Pandas 探索结果（参见第 11 章）来设想一个可视化。图 16-1 展示了我们设想的可视化，在本章中，我们将看到如何利用 JavaScript 和 D3 的强大功能来构建它。

![dpj2 1508](img/dpj2_1508.png)

###### 图 16-1. 我们的目标，一个诺贝尔奖可视化

我将展示我们构想的视觉元素如何结合，将我们刚刚清洗和处理的诺贝尔数据集转化为一个交互式的网络可视化，只需轻轻一按开关，就能部署到数十亿台设备上。但在深入细节之前，让我们先看看现代网络可视化的核心组件。

# 准备工作

在开始构建诺贝尔奖可视化之前，让我们考虑一下将要使用的核心组件以及我们将如何组织我们的文件。

## 核心组件

正如我们在“一个带有占位符的基本页面”中所看到的，构建一个现代网络可视化需要四个关键组件：

*   一个 HTML 骨架，用于挂载我们用 JavaScript 编写的创作

*   一个或多个 CSS 文件，用于控制数据可视化的外观和感觉

*   JavaScript 文件本身，包括你可能需要的任何第三方库（D3 是我们最大的依赖项）

*   最后但同样重要的是，要转换的数据，最好是 JSON 或 CSV（如果是完全静态数据）格式

在我们开始查看数据可视化组件之前，让我们先为我们的诺贝尔奖可视化（`Nobel-viz`）项目建立文件结构，并确定我们将如何向可视化提供数据。

## 组织你的文件

示例 16-1 展示了我们项目目录的结构。按照惯例，我们在根目录中有一个 `index.xhtml` 文件，以及一个 `static` 目录，其中包含我们可视化使用的所有库和资源（图像和数据）。

##### 示例 16-1. 我们的 `Nobel-viz` 项目文件结构

```
nobel_viz
├── index.xhtml
└── static
    ├── css
    │   └── style.css
    ├── data          
    │   ├── nobel_winners_biopic.json
    │   ├── winning_country_data.json
    │   ├── world-110m.json
    │   └── world-country-names-nobel.csv
    ├── images
    │   └── winners  
    │       └── full
    │           ├── 002b4f05aa3758e2d6acadde4ed80aa991ed6357.jpg
    │           ├── 00d7ed381db8b5d18edc84694b7f9ce14ee57c5b.jpg
    │           ├── ...
    └── js                  
        ├── nbviz_bar.mjs
        ├── nbviz_core.mjs
        ├── nbviz_details.mjs
        ├── nbviz_main.mjs
        ├── nbviz_map.mjs
        ├── nbviz_menu.mjs
        └── nbviz_time.mjs
    └── libs
        ├── crossfilter.min.js
        ├── d3.min.js
        └── topojson.min.js
```

![1](img/#ch16.xhtml_co_building_a_visualization_CO1-1)

我们将使用的静态数据文件，包括一个 TopoJSON 世界地图（参见第 19 章）和我们从网上获取的国家数据（参见“为诺贝尔数据可视化获取国家数据”）。

![2](img/#ch16.xhtml_co_building_a_visualization_CO1-2)

我们使用 Scrapy 在“使用管道抓取文本和图像”中抓取的诺贝尔奖获得者照片。

![3](img/#ch16.xhtml_co_building_a_visualization_CO1-3)

`js` 子目录包含我们的 `Nobel-viz` JavaScript 模块文件（`.mjs`），分为核心元素，并以 `nbviz_` 开头。

## 提供数据

我们在第 6 章中抓取的包含迷你传记的完整诺贝尔数据集大约有三兆字节的数据，压缩用于网络传输时会少得多。按照现代网页的标准，这并不是大量的数据。事实上，平均网页大小大约在 2MB 到 3MB 之间^(1)。然而，它正接近一个点，我们可能考虑将其分解成更小的块，这些块可以根据需要加载。我们也可以从网络服务器（参见第 13 章）动态提供数据，并使用像 SQLite 这样的数据库。就目前而言，初始等待时间的小不便被之后快速的性能所补偿，因为所有数据都被浏览器缓存了。这也使事情变得简单得多，只需一次初始数据获取。

对于我们的诺贝尔奖可视化，我们将从一个数据目录（参见（示例 16-1，#2））提供所有数据，在应用程序初始化时获取。

# HTML 骨架

尽管我们的诺贝尔奖可视化有许多动态组件，但所需的 HTML 骨架却出奇地简单。这展示了本书的一个核心主题：你只需要很少的传统*网络开发*就能为编程数据可视化搭建舞台。

创建可视化时加载的 `index.xhtml` 文件如示例 16-2 所示。三个组件是：

1.  导入一个 CSS 样式表 `style.css`，设置字体、内容块位置等。

2.  为我们的视觉元素提供 HTML 占位符，其 id 格式为 `nobel-[foo]`。

3.  JavaScript；首先是第三方库，然后是我们自己的脚本。

我们将在接下来的章节中详细介绍各个 HTML 部分，但我想让你看到诺贝尔奖可视化中本质上是整个非编程元素的部分。有了这个骨架，你就可以转向创造性编程的工作，这是 D3 鼓励并擅长的。当你习惯于在 HTML 中定义内容块，用 CSS 固定尺寸和定位时，你会发现你花越来越多的时间做你最喜欢的事情：用代码操作数据。

### 提示



我发现将已识别的占位符（例如地图容器 `<div id="nobel-map"></div>`）视为由各自元素*拥有*的面板会很有帮助。我们在主 CSS 或 JS^(2) 文件中设置这些框架的尺寸和相对定位，而元素（例如我们的动态地图）会自适应其框架的大小。这使得非编程设计师可以通过 CSS 样式来更改外观或可视化效果。

##### 示例 16-2\. 我们单页可视化应用的 index.xhtml 访问文件

```
<!DOCTYPE html>
<meta charset="utf-8">
<title>Visualizing the Nobel Prize</title>
<!-- 1\. 导入可视化应用的 CSS 样式 -->
<link rel="stylesheet" href="static/css/style.css"
media="screen" />
<body>
  <div id='chart'>
    <!-- 2\. 包含标题和一些说明信息的头部 -->
    <div id='title'>Visualizing the Nobel Prize</div>
    <div id="info">
      This is a companion piece to the book <a href='http://'>
      Data visualization with Python and JavaScript</a>, in which
      its construction is detailed. The data used was scraped
      Wikipedia using the <a href=
      'https://en.wikipedia.org/wiki
      /List_of_Nobel_laureates_by_country'>
      list of winners by country</a> as a starting point. The
      accompanying Github repo is <a href=
      'http://github.com/Kyrand/dataviz-with-python-and-js-ed-2'>
      here</a>.
    </div>
    <!-- 3\. 我们可视化组件的占位符 -->
    <div id="nbviz">
      <!-- 菜单栏开始 -->
      <div id="nobel-menu">
        <div id="cat-select">
          Category
          <select></select>
        </div>
        <div id="gender-select">
          Gender
          <select>
            <option value="All">All</option>
            <option value="female">Female</option>
            <option value="male">Male</option>
          </select>
        </div>
        <div id="country-select">
          Country
          <select></select>
        </div>
        <div id='metric-radio'>
          Number of Winners:&nbsp;
          <form>
            <label>absolute
              <input type="radio" name="mode" value="0" checked>
            </label>
            <label>per-capita
              <input type="radio" name="mode" value="1">
            </label>
          </form>
        </div>
      </div>
      <!-- 菜单栏结束 -->
      <!-- 诺贝尔可视化组件开始 -->
      <div id='chart-holder' class='_dev'>
        <!-- 奖项时间线 -->
        <div id="nobel-time"></div>
        <!-- 地图和工具提示 -->
        <div id="nobel-map">
          <div id="map-tooltip">
            <h2></h2>
            <p></p>
          </div>
        </div>
        <!-- 获奖者列表 -->
        <div id="nobel-list">
          <h2>Selected winners</h2>
          <table>
            <thead>
              <tr>
                <th id='year'>Year</th>
                <th id='category'>Category</th>
                <th id='name'>Name</th>
              </tr>
            </thead>
            <tbody>
            </tbody>
          </table>
        </div>
        <!-- 传记框 -->
        <div id="nobel-winner">
          <div id="picbox"></div>
          <div id='winner-title'></div>
          <div id='infobox'>
            <div class='property'>
              <div class='label'>Category</div>
              <span name='category'></span>
            </div>
            <div class='property'>
              <div class='label'>Year</div>
              <span name='year'></span>
            </div>
            <div class='property'>
              <div class='label'>Country</div>
              <span name='country'></span>
            </div>
          </div>
          <div id='biobox'></div>
          <div id='readmore'>
            <a href='#'>Read more at Wikipedia</a>
          </div>
        </div>
        <!-- 诺贝尔柱状图 -->
        <div id="nobel-bar"></div>
      </div>
      <!-- 诺贝尔可视化组件结束 -->
    </div>
  </div>
  <!-- 4\. JavaScript 文件 -->
  <!-- 第三方 JavaScript 库，主要是 D3 -->
  <script src="libs/d3.min.js"></script>
  <!-- ... -->
  <!-- 我们诺贝尔元素的主 JavaScript 模块 -->
  <script src="static/js/nbviz_main.mjs" ></script>
</body>
```

HTML 骨架（示例 16-2，#3）定义了我们诺贝尔可视化组件的层次结构，但它们的视觉尺寸和定位是在 *style.css* 文件中设置的。在下一节中，我们将了解这是如何完成的，并查看我们可视化应用的通用样式。

# CSS 样式

我们将在各自的章节中处理图表各个组件（图 16-1）的样式。本节将涵盖其余的非特定 CSS，最重要的是我们元素内容块（*面板*）的尺寸和定位。

可视化应用的尺寸选择可能很棘手。如今有更多设备格式，智能手机、平板电脑、移动设备等具有各种不同的分辨率，例如“视网膜屏”^(3) 和全高清（1,920×1,080）。因此，像素尺寸比以前更加多样化，像素密度成为一个更有意义的指标。大多数设备执行像素缩放来补偿这一点，这就是为什么即使智能手机拥有与大型台式机显示器一样多的像素，你仍然可以阅读文本。而且大多数手持设备都支持捏合缩放和平移，允许用户轻松聚焦于大型数据可视化的特定区域。对于我们的诺贝尔数据可视化，我们将选择 1,280×800 像素的折中分辨率，这在大多数台式机显示器上看起来应该不错，并且可以在移动设备（包括我们 50 像素高的顶部用户控件）的横屏模式下使用。

首先，我们使用 `body` 选择器设置一些希望应用于整个文档的通用样式；指定了无衬线字体、灰白色背景和一些链接细节。我们还设置了可视化应用的宽度及其边距：

```
body {
    font-family: "Helvetica Neue", Helvetica, Arial, sans-serif;
    background: #fefefe; 
    width: 1000px;
    margin: 0 auto; /* 上下为 0，左右自动 */
}

a:link {
    color: royalblue;
    text-decoration: none; 
}

a:hover {
    text-decoration: underline;
}
```

![1](img/#ch16.xhtml_co_building_a_visualization_CO2-1)

这种颜色只是略低于纯白色（`#ffffff`），应该有助于使页面稍微不那么刺眼，更易于阅读。

![2](img/#ch16.xhtml_co_building_a_visualization_CO2-2)

在我看来，默认的带下划线的超链接看起来有点杂乱，所以我们移除了装饰。

我们的诺贝尔可视化应用有三个主要的 div 内容块，我们将它们绝对定位在 `#chart` div（它们的相对父元素）内。这些是主标题（`#title`）、关于可视化应用的一些信息（`#info`）和主容器（`#nbviz`）。标题和信息是凭经验放置的，主容器放置在距离页面顶部 90 像素处，以为它们留出空间，并设置宽度为 100% 以使其扩展到可用空间。以下 CSS 实现了这一点：

```
#nbviz {
    position: absolute;
    top: 90px;
    width: 100%;
}

#title {
    position: absolute;
    font-size: 30px;
    font-weight: 100;
    top: 20px;
}

#info {
    position: absolute;
    font-size: 11px;
    top: 18px;
    width: 300px;
    right: 0px;
    line-height: 1.2;
}
```

`chart-holder` 的高度设置为 750 像素，宽度为其父元素的 100%，并且 `position` 属性设置为 `relative`，这意味着其子元素*面板*的绝对定位将相对于其左上角。我们图表的底部有 20 像素的内边距：

```
#chart-holder {
    width: 100%;
    height: 750px;
    position: relative;
    padding: 0 0 20px 0; /* 上 右 下 左 */
}

#chart-holder svg { 
    width: 100%;
    height: 100%;
}
```




![1](img/#ch16.xhtml_co_building_a_visualization_CO3-1)

我们希望组件的 SVG 上下文能够扩展以适应其容器。

考虑到 Nobel-viz 的高度限制为 750 像素，我们的等距圆柱投影地图的宽高比为 2，^(4) 以及需要在时间图表中容纳超过 100 年的诺贝尔奖圆形指示器，调整尺寸后，图 16-2 是可视化元素大小的一个良好折中方案。

![dpj2 1602](img/dpj2_1602.png)

###### 图 16-2\. Nobel-viz 的尺寸

以下 CSS 将组件定位和调整大小，如图 16-2 所示：

```
#nobel-map, #nobel-winner, #nobel-bar, #nobel-time, #nobel-list{
    position:absolute; 
}

#nobel-time {
    top: 0;
    height: 150px;
    width: 100%; 
}

#nobel-map {
    background: azure;
    top: 160px;
    width: 700px;
    height: 350px;
}

#nobel-winner {
    top: 510px;
    left: 700px;
    height: 240px;
    width: 300px;
}

#nobel-bar {
    top: 510px;
    height: 240px;
    width: 700px;
}

#nobel-list {
    top: 160px;
    height: 340px;
    width: 290px;
    left: 700px;
    padding-left: 10px; 
}
```

![1](img/#ch16.xhtml_co_building_a_visualization_CO4-1)

我们希望相对于 `chart-holder` 父容器进行绝对定位和手动调整。

![2](img/#ch16.xhtml_co_building_a_visualization_CO4-2)

时间线贯穿整个可视化区域的宽度。

![3](img/#ch16.xhtml_co_building_a_visualization_CO4-3)

你可以使用内边距让组件“呼吸”。

其他 CSS 样式是针对各个组件的，将在各自的章节中介绍。有了前面的 CSS，我们就有了一个 HTML 骨架，可以用 JavaScript 来充实我们的可视化。

# JavaScript 引擎

对于任何规模的可视化，尽早引入模块化是一个好习惯。网络上的许多 D3 示例^(5) 都是单页解决方案，将 HTML、CSS、JS 甚至数据都放在一页上。虽然这对于通过示例教学非常有用，但随着代码库的增加，情况会迅速恶化，使得修改变得困难，并增加了命名空间冲突等问题的可能性。

## 导入脚本

我们通过在入口 *index.xhtml* 文件的 `<body>` 标签底部放置 `<script>` 标签来包含可视化所需的 JavaScript 文件，如示例 16-2 所示：

```
<!DOCTYPE html>
<meta charset="utf-8">
...
<body>
...
  <!-- THIRD-PARTY JAVASCRIPT LIBRARIES, MAINLY D3 BASED  --> 
  <script src="static/libs/d3.min.js"></script>
  <script src="static/libs/topojson.min.js"></script>
  <script src="static/libs/crossfilter.min.js"></script>
  <!-- THE JAVASCRIPT FOR OUR NOBEL ELEMENTS -->
  <script src="static/js/nbviz_main.mjs"></script> 
</body>
```

![1](img/#ch16.xhtml_co_building_a_visualization_CO5-1)

我们使用第三方库的本地副本。

![2](img/#ch16.xhtml_co_building_a_visualization_CO5-2)

这是 Nobel 应用的主入口点，它请求第一个数据集并启动显示流程。该模块导入可视化使用的所有其他模块。

## 使用导入的模块化 JS

在本书的第一版中，使用了一种常见但相当笨拙的模式来建立一个 *nbviz* 命名空间，用于放置诺贝尔数据可视化各组件使用的函数、变量、常量等。以下是一个示例，你可能会在其他地方遇到类似的模式：

```
/* js/nbviz_core.js
/* global $, _, crossfilter, d3  */ 
(function(nbviz) {
     //... MODULES PRIVATE VARS ETC..
     nbviz.foo = function(){ //... 
     };
}(window.nbviz = window.nbviz || {})); 
```

![1](img/#ch16.xhtml_co_building_a_visualization_CO6-1)

将变量定义为全局变量可以防止它们触发 [JSLint](http://www.jslint.com/) 错误。

![2](img/#ch16.xhtml_co_building_a_visualization_CO6-2)

将此函数作为共享 `nbviz` 命名空间的一部分暴露给其他脚本。

![3](img/#ch16.xhtml_co_building_a_visualization_CO6-3)

如果 `nbviz` 对象可用则使用它，否则创建它。

每个 JS 脚本都使用这种模式封装，所有需要的脚本都通过主 index.xhtml 入口点中的 `<script>` 标签包含。随着跨浏览器对 JS 模块的支持，我们现在有了更清晰、更现代的方式来包含我们的 JavaScript，使用任何 Python 开发者都熟悉的模块化导入（参见 “JavaScript 模块”）。

我们现在只需要在 index.xhtml 中包含我们的主 JS 模块，它将导入所有其他需要的模块：

```
// static/js/nbviz_main.mjs
import nbviz from './nbviz_core.mjs'
import { initMenu } from './nbviz_menu.mjs'
import { initMap } from './nbviz_map.mjs'
import './nbviz_bar.mjs' 
import './nbviz_details.mjs'
import './nbviz_time.mjs'
```

![1](img/#ch16.xhtml_co_building_a_visualization_CO7-1)

这些模块被导入以初始化它们的更新回调。我们将在本章后面看到这是如何工作的。

在接下来的章节中，将详细解释用于生成可视化元素的 JavaScript/D3。首先，我们将处理数据在 Nobel-viz 中的流动，从（数据）服务器到客户端浏览器，以及在客户端内部由用户交互驱动的流动。

## 基本数据流

在任何复杂度的项目中，处理数据的方式有很多种。对于交互式应用程序，特别是数据可视化，我发现最稳健的模式是拥有一个中央数据对象来缓存当前数据。除了缓存的数据，我们还有一些活跃的反映或该数据集的子集，存储在主数据对象中。例如，在我们的 Nobel-viz 中，用户可以选择数据的多个子集（例如，仅物理类别的获奖者）。

如果用户触发了不同的数据反映，例如选择人均奖金指标，则会设置一个标志^(6)（在这种情况下，`valuePerCapita` 被设置为 `0` 或 `1`）。然后我们更新所有视觉组件，那些依赖于 `valuePerCapita` 的组件会相应地调整。地图指示器的大小会改变，条形图会重新组织。

关键思想是确保视觉元素与任何用户驱动的数据变化同步。实现这一点的可靠方法是拥有一个单一的更新方法（这里称为 `onDataChange`），每当用户执行某些操作来更改数据时都会调用该方法。此方法会提醒所有活跃的视觉元素数据已更改，它们会相应地响应。

现在让我们看看应用程序的代码是如何组合在一起的，从共享的核心工具开始。

## 核心代码

加载的第一个 JavaScript 文件是 *nbviz_core.js*。此脚本包含我们可能希望在其他脚本之间共享的任何代码。例如，我们有一个 `categoryFill` 方法，它为每个类别返回特定的颜色。这既用于时间线组件，也用作传记框的边框。此核心代码包括我们可能希望隔离以进行测试的函数，或者仅仅是为了使其他模块不那么混乱。

### 提示




在编程中，我们经常使用字符串常量作为字典键、比较值以及生成标签。很容易养成在需要时直接输入这些字符串的坏习惯，但更好的做法是定义一个常量变量。例如，与其写 `'if option === "All Categories"'`，不如使用 `'if option === nbviz.ALL_CATS'`。在前一种写法中，误输入 `'All Categories'` 不会引发错误，这就像一个等待发生的事故。使用常量还意味着只需编辑一处即可更改字符串的所有出现位置。JavaScript 有一个相对较新的 `const` 关键字，它使得强制执行常量性变得稍微容易一些，尽管它只防止变量被重新赋值。请参阅[此处](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/const)了解一些示例以及 `const` 局限性的详细说明。

示例 16-3 展示了其他模块之间共享的代码。任何打算供其他*模块*使用的内容都附加到共享的 `nbviz` 命名空间上。

##### 示例 16-3\. nbviz_core.js 中的共享代码库

```
let nbviz = {}
nbviz.ALL_CATS = 'All Categories'
nbviz.TRANS_DURATION = 2000 // time in ms for our visual transitions
nbviz.MAX_CENTROID_RADIUS = 30
nbviz.MIN_CENTROID_RADIUS = 2
nbviz.COLORS = { palegold: '#E6BE8A' } // any named colors used

nbviz.data = {} // our main data store
nbviz.valuePerCapita = 0 // metric flag
nbviz.activeCountry = null
nbviz.activeCategory = nbviz.ALL_CATS

nbviz.CATEGORIES = [
    "Chemistry", "Economics", "Literature", "Peace",
    "Physics", "Physiology or Medicine"
];
// takes a category like Physics and returns a color
nbviz.categoryFill = function(category){
    var i = nbviz.CATEGORIES.indexOf(category);
    return d3.schemeCategory10[i]; 
};

var nestDataByYear = function(entries) {          
//...
};

nbviz.makeFilterAndDimensions = function(winnersData){
//...
};

nbviz.filterByCountries = function(countryNames) {
//...
};

nbviz.filterByCategory = function(cat) {
//...
};

nbviz.getCountryData = function() {
// ...
};

nbviz.callbacks = []
nbviz.onDataChange = function () { 
  nbviz.callbacks.forEach((cb) => cb())
}

export default nbviz 
```

![1](img/#ch16.xhtml_co_building_a_visualization_CO8-1)

我们使用 D3 内置的颜色方案之一来提供奖项类别的颜色。`schemeCategory10` 是一个包含十个颜色十六进制代码的数组（`[`*`#1f77b4`*`,` *`#ff7f0e`*`,…]`），我们通过类别索引来访问它们。

![2](img/#ch16.xhtml_co_building_a_visualization_CO8-2)

这个以及接下来的空方法将在后续章节中结合使用场景进行详细解释。

![3](img/#ch16.xhtml_co_building_a_visualization_CO8-3)

当数据集发生变化时（在应用初始化之后，这通常由用户驱动），会调用此函数来更新诺贝尔奖可视化元素。由组件模块设置并存储在 `callbacks` 数组中的更新回调函数会依次被调用，触发任何必要的视觉变化。详情请参阅“基本数据流”。

![4](img/#ch16.xhtml_co_building_a_visualization_CO8-4)

`nbviz` 对象包含实用函数、常量和变量，是此模块的默认导出，其他模块通过 *import nbviz from ./nbviz_core* 导入它。

掌握了核心代码后，让我们看看如何通过使用 D3 的实用方法获取静态资源来初始化我们的应用。

## 初始化诺贝尔奖可视化

为了启动应用，我们需要一些数据。我们使用 D3 的 `json` 和 `csv` 辅助函数来加载数据并将其转换为 JavaScript 对象和数组。`Promise.all`^(7) 方法用于同时发起这些数据请求，等待所有四个请求完成，然后将数据传递给指定的处理函数，在本例中是 `ready`。

```
// static/js/nbviz_main.mjs
//...
  Promise.all([ 
    d3.json('static/data/world-110m.json'),
    d3.csv('static/data/world-country-names-nobel.csv'),
    d3.json('static/data/winning_country_data.json'),
    d3.json('static/data/nobel_winners_biopic.json'),
  ]).then(ready)

  function ready([worldMap, countryNames, countryData, winnersData]) { 
    // STORE OUR COUNTRY-DATA DATASET
    nbviz.data.countryData = countryData
    nbviz.data.winnersData = winnersData
    //...
}
```

![1](img/#ch16.xhtml_co_building_a_visualization_CO9-1)

同时发起对四个数据文件的请求。这些静态文件包括一个世界地图（110 米分辨率）和一些我们将在可视化中使用的国家数据。你可以在 [topojson GitHub 仓库](http://bit.ly/268d0EI) 找到常用的 *world-110m.json* 数据。

![2](img/#ch16.xhtml_co_building_a_visualization_CO9-2)

返回给 `ready` 的数组使用 [JavaScript 解构赋值](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment) 将顺序数据分配给各自的变量。

如果我们的数据请求成功，`ready` 函数将接收到请求的数据，我们就可以开始将数据发送给视觉元素了。

## 准备就绪

在 `Promise.all` 方法发起的延迟数据请求完成后，它会调用指定的 `ready` 函数，并按添加顺序将数据集作为参数传递。

`ready` 函数如示例 16-4 所示。如果数据下载没有错误，我们使用获奖者数据创建活动过滤器（借助 Crossfilter 库），该过滤器将允许用户根据类别、性别和国家选择诺贝尔奖获得者的子集。然后我们调用一些初始化方法，最后使用 `onDataChange` 方法触发数据可视化视觉元素的绘制，更新条形图、地图、时间线等。图 16-3 中的示意图展示了数据变化的传播方式。

##### 示例 16-4\. 当初始数据请求完成后调用 ready 函数

```
//...
  function ready([worldMap, countryNames, countryData, winnersData]) {
    // STORE OUR COUNTRY-DATA DATASET
    nbviz.data.countryData = countryData
    nbviz.data.winnersData = winnersData
    // MAKE OUR FILTER AND ITS DIMENSIONS
    nbviz.makeFilterAndDimensions(winnersData) 
    // INITIALIZE MENU AND MAP
    initMenu()
    initMap(worldMap, countryNames)
    // TRIGGER UPDATE WITH FULL WINNERS' DATASET
    nbviz.onDataChange()
  }
```

![1](img/#ch16.xhtml_co_building_a_visualization_CO10-1)

此方法使用新加载的诺贝尔奖数据集来创建过滤器，我们将使用该过滤器允许用户选择要可视化的数据子集。详情请参阅“使用 Crossfilter 过滤数据”。

我们将在“使用 Crossfilter 过滤数据”中介绍 Crossfilter 库时，了解 `makeFilterAndDimensions` 方法（示例 16-4，![1](img/1.png)）是如何工作的。目前，我们将假设我们有一种方法可以通过某些菜单选择器（例如，选择所有女性获奖者）获取用户当前选择的数据。

![dpj2 1603](img/dpj2_1603.png)

###### 图 16-3\. 应用程序的主要数据流

## 数据驱动的更新

在 `ready` 函数中初始化菜单和地图之后（我们将在各自的章节中了解其工作原理：地图见第 19 章，菜单见第 21 章），我们使用在 *nbviz_core.js* 中定义的 `onDataChange` 方法触发视觉元素的更新。`onDataChange`（参见示例 16-5）是一个共享函数，每当显示的数据集因用户交互而改变，或者当用户选择不同的国家奖项指标（例如，衡量人均而非绝对数量）时，都会调用它。



##### 示例 16-5\. 当选中数据更改时，调用函数更新视觉元素

```
// nbviz_core.js
nbviz.callbacks = [] 

nbviz.onDataChange = function () {
  nbviz.callbacks.forEach((cb) => cb()) 
}
```

![1](img/#ch16.xhtml_co_building_a_visualization_CO11-1)

每个需要更新的组件模块都会将其回调函数添加到此数组中。

![2](img/#ch16.xhtml_co_building_a_visualization_CO11-2)

当数据更改时，组件回调函数会依次被调用，触发任何必要的视觉更改以反映新数据。

当模块首次被导入时，它们会将其回调函数添加到核心模块的 `callbacks` 数组中。以柱状图为例：

```
// nbviz_bar.mjs
import nbviz from './nbviz_core.mjs'
// ...
nbviz.callbacks.push(() => {
  let data = nbviz.getCountryData()
  updateBarChart(data) 
})
```

![1](img/#ch16.xhtml_co_building_a_visualization_CO12-1)

当主核心更新函数调用此回调函数时，本地更新函数会使用国家数据来更改柱状图。

主数据集由时间轴、地图和柱状图使用，它由 `getCountryData` 方法生成，该方法按国家对获奖者进行分组，并添加一些国家信息，即人口规模和国际字母代码。示例 16-6 对此方法进行了分解。

##### 示例 16-6\. 创建主国家数据集

```
nbviz.getCountryData = function() {
    var countryGroups = nbviz.countryDim.group().all(); 

    // make main data-ball
    var data = countryGroups.map( function(c) { 
        var cData = nbviz.data.countryData[c.key]; 
        var value = c.value;
        // if per capita value then divide by pop. size
        if(nbviz.valuePerCapita){
            value = value / cData.population; 
        }
        return {
            key: c.key, // e.g., Japan
            value: value, // e.g., 19 (prizes)
            code: cData.alpha3Code, // e.g., JPN
        };
    })
        .sort(function(a, b) { 
            return b.value - a.value; descending
        });

    return data;
};
```

![1](img/#ch16.xhtml_co_building_a_visualization_CO13-1)

`countryDim` 是我们的 Crossfilter 维度之一（参见“使用 Crossfilter 过滤数据”），此处提供分组键、值计数（例如，`{key:Argentina, value:5}`）。

![2](img/#ch16.xhtml_co_building_a_visualization_CO13-2)

我们使用数组的 `map` 方法创建一个新数组，其中包含来自我们国家数据集的附加组件。

![3](img/#ch16.xhtml_co_building_a_visualization_CO13-3)

使用我们的分组键（例如，Australia）获取国家数据。

![4](img/#ch16.xhtml_co_building_a_visualization_CO13-4)

如果 `valuePerCapita` 单选开关打开，那么我们将获奖数量除以该国的人口规模，得出一个*更公平的*相对获奖统计。

![5](img/#ch16.xhtml_co_building_a_visualization_CO13-5)

使用 `Array` 的 `sort` 方法使数组按值降序排列。

我们诺贝尔可视化元素的更新方法都使用了由 Crossfilter 库过滤的数据。现在让我们看看这是如何完成的。

## 使用 Crossfilter 过滤数据

由 D3 的创建者 Mike Bostock 和 Jason Davies 开发的 Crossfilter^(8) 是一个高度优化的库，用于使用 JavaScript 探索大型多变量数据集。它速度非常快，可以轻松处理远大于我们诺贝尔奖数据集的数据集。我们将使用它来按类别、性别和国家维度过滤我们的获奖者数据集。

选择 Crossfilter 略显雄心勃勃，但我想展示它的实际应用，因为我个人发现它非常有用。它也是流行的 D3 图表库 [dc.js](https://dc-js.github.io/dc.js/) 的基础，这证明了它的实用性。尽管 Crossfilter 可能有点难以掌握，特别是当我们开始交叉维度过滤器时，但大多数用例都遵循一个可以快速吸收的基本模式。如果你发现自己试图切割和切片大型数据集，Crossfilter 的优化将被证明是一个福音。

### 创建过滤器

在初始化诺贝尔可视化时，*nbviz_core.js* 中定义的 `makeFilterAndDimensions` 方法会从 *nbviz_main.js* 中的 `ready` 方法调用（参见“准备就绪”）。`makeFilterAndDimensions` 使用新加载的诺贝尔奖数据集来创建一个 Crossfilter 过滤器和一些基于它的维度（例如，奖项类别）。

我们首先使用初始化时获取的诺贝尔奖获奖者数据集创建过滤器。让我们回顾一下它的样子：

```
[{
  name:"C\u00e9sar Milstein",
  category:"Physiology or Medicine",
  gender:"male",
  country:"Argentina",
  year: 1984
 },
 {
  name:"Auguste Beernaert",
  category:"Peace",
  gender:"male",
  country:"Belgium",
  year: 1909
 },
 ...
}];
```

要创建我们的过滤器，请使用获奖者对象数组调用 `crossfilter` 函数：

```
nbviz.makeFilterAndDimensions = function(winnersData){
    // ADD OUR FILTER AND CREATE CATEGORY DIMENSIONS
    nbviz.filter = crossfilter(winnersData);
    //...
};
```

Crossfilter 的工作原理是允许你对数据创建维度过滤器。你通过将一个函数应用于对象来实现这一点。最简单的情况是，这会基于单个类别创建一个维度——例如，按性别。这里我们创建性别维度，用于过滤诺贝尔奖：

```
nbviz.makeFilterAndDimensions = function(winnersData){
//...
    nbviz.genderDim = nbviz.filter.dimension(function(o) {
        return o.gender;
    });
//...
}
```

这个维度现在按性别字段对我们的数据集进行了高效排序。我们可以这样使用它，返回所有性别为女性的对象：

```
nbviz.genderDim.filter('female'); 
var femaleWinners = nbviz.genderDim.top(Infinity); 
femaleWinners.length // 47
```

![1](img/#ch16.xhtml_co_building_a_visualization_CO14-1)

`filter` 接受一个值，或者在适当的情况下接受一个范围（例如，`[5, 21]`——所有介于 5 和 21 之间的值）。它也可以接受一个值的布尔函数。

![2](img/#ch16.xhtml_co_building_a_visualization_CO14-2)

一旦应用了过滤器，`top` 会返回指定数量的有序对象。指定 `Infinity`^(9) 会返回所有过滤后的数据对象。

Crossfilter 真正发挥作用是在我们开始应用多个维度过滤器时，允许我们将数据切片和切块成我们所需的任何子集，所有这些都以惊人的速度实现。^(10)

让我们清除性别维度并添加一个新的维度，按获奖类别过滤。要重置维度，^(11) 请在不带参数的情况下应用 `filter` 方法：

```
nbviz.genderDim.filter();
nbviz.genderDim.top(Infinity) //  the full Array[858] of objects
```

我们现在将创建一个新的奖项类别维度：

```
nbviz.categoryDim = nbviz.filter.dimension(function(o) {
    return o.category;
});
```

我们现在可以按顺序过滤性别和类别维度，从而找到，例如，所有女性物理学奖获得者：

```
nbviz.genderDim.filter('female');
nbviz.categoryDim.filter('Physics');
nbviz.genderDim.top(Infinity);
// Out:
// [
//  {name:"Marie Sklodowska-Curie", category:"Physics",...
//  {name:"Maria Goeppert-Mayer", category:"Physics",...
// ]
```

请注意，我们可以选择性地打开和关闭过滤器。因此，例如，我们可以移除物理学类别过滤器，这意味着性别维度现在包含所有女性诺贝尔奖获得者。

```
nbviz.categoryDim.filter();
nbviz.genderDim.top(Infinity); // Array[47] of objects
```

在我们的诺贝尔可视化中，这些过滤操作将由用户从最顶部的菜单栏进行选择来驱动。



除了返回过滤后的子集，Crossfilter 还能对数据执行分组操作。我们利用这一点来获取柱状图和地图指标所需的国家级奖项聚合数据。

```
nbviz.genderDim.filter(); // 重置性别维度
var countryGroup = nbviz.countryDim.group(); 
countryGroup.all(); 

// 输出：
// [
//  {key:"Argentina", value:5}, 
//  {key:"Australia", value:9},
//  {key:"Austria", value:14},
// ...]
```

![1](img/#ch16.xhtml_co_building_a_visualization_CO15-1)

`Group` 方法接受一个可选的函数作为参数，但默认值通常就是你想要的。

![2](img/#ch16.xhtml_co_building_a_visualization_CO15-2)

返回所有分组的键和值。不要修改返回的数组。^(12)

![3](img/#ch16.xhtml_co_building_a_visualization_CO15-3)

`value` 是阿根廷诺贝尔奖得主的总数。

为了创建我们的 Crossfilter 过滤器和维度，我们使用了 `nbviz_core.js` 中定义的 `makeFilterAndDimensions` 方法。示例 16-7 展示了完整的方法。参见 [待补充链接]，其中使用了 `makeFilterAndDimensions` 来演示一些 JavaScript 测试。请注意，过滤器的创建顺序并不重要——它们的交集结果仍然相同。

##### 示例 16-7\. 创建我们的 Crossfilter 过滤器和维度

```
nbviz.makeFilterAndDimensions = function(winnersData){
        // 添加我们的过滤器并创建类别维度
        nbviz.filter = crossfilter(winnersData);
        nbviz.countryDim = nbviz.filter.dimension(function(o){ 
            return o.country;
        });

        nbviz.categoryDim = nbviz.filter.dimension(function(o) {
            return o.category;
        });

        nbviz.genderDim = nbviz.filter.dimension(function(o) {
            return o.gender;
        });
    };
```

![1](img/#ch16.xhtml_co_building_a_visualization_CO16-1)

为了教学清晰，我们使用了完整的 JavaScript 函数，但现在更可能使用简写形式：`o => o.country`。

# 运行诺贝尔奖可视化应用

要运行诺贝尔奖可视化应用，我们需要一个能够访问根目录 `index.xhtml` 文件的 Web 服务器。出于开发目的，我们可以利用 Python 内置的 `http` 模块来启动所需的服务器。在包含 index 文件的根目录中，运行以下命令：

```
$ python -m http.server 8080
Serving HTTP on 0.0.0.0 port 8080 ...
```

现在打开浏览器窗口，访问 `http:localhost:8080`，你应该会看到 图 16-4。

![dpj2 1604](img/dpj2_1604.png)

###### 图 16-4\. 完成的 Nobel-viz 应用

# 总结

在本章中，我们概述了如何实现我们在第 15 章中构想的可视化。其骨架由 HTML、CSS 和 JavaScript 构建模块组装而成，并描述了应用的数据输入和内部数据流。在接下来的章节中，我们将看到 Nobel-viz 的各个组件如何利用发送给它们的数据来创建我们的交互式可视化。我们将从一个重要的章节开始，该章将介绍 D3 的基础知识，同时展示如何构建应用的柱状图组件。这将为你后续专注于 D3 的章节打下基础。

^(1) 参见[此处](https://www.speedcurve.com/blog/web-performance-page-bloat/)和[此处](https://almanac.httparchive.org/en/2021/page-weight)了解一些关于平均网页大小的分析。

^(2) 我建议将 JavaScript 样式化留作特殊场合使用，尽可能使用原生 CSS。

^(3) 目前大约为 2,560×1,600 像素。

^(4) 参见“投影”了解不同几何投影的比较。考虑到需要显示所有诺贝尔奖获奖国家的限制，等距矩形投影被证明是最有效的。

^(5) 参见 [D3 的 GitHub](https://github.com/mbostock/d3/wiki/Gallery) 上的集合以及 [blockbuilder.org](http://bit.ly/1ZWYnAC) 上包含 11,000 个示例的庞大集合。

^(6) 在我们的应用中，我尽可能保持简单；随着 UI 选项数量的增加，将标志、范围等存储在专用对象中是明智的。

^(7) 你可以[在此处](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/all)阅读更多关于 `Promise.all` 的内容。

^(8) 参见 [*http://square.github.io/crossfilter/*](http://square.github.io/crossfilter/) 上的一个令人印象深刻的示例。

^(9) JavaScript 的 [`Infinity`](https://mzl.la/1OuMLUG) 是一个表示无穷大的数值。

^(10) Crossfilter 旨在实时更新数百万条记录，以响应用户输入。

^(11) 这将清除此维度上的所有过滤器。

^(12) 参见 [Crossfilter GitHub 页面](https://github.com/square/crossfilter/wiki/API-Reference#group_all)。

# 第 17 章\. D3 简介——柱状图的故事

在第 16 章中，我们通过将其分解为组成元素来构想我们的诺贝尔奖可视化。在本章中，我将通过向你展示如何构建我们需要的柱状图（图 17-1）来温和地介绍 D3。

![dpj2 1701](img/dpj2_1701.png)

###### 图 17-1\. 本章的目标柱状图

D3 远不止是一个图表库。它是一个你用来构建图表库的库，以及其他用途。那么，为什么我要通过这种极其传统的可视化——柱状图来向你介绍 D3 呢？首先，因为第一次从头开始制作一个柱状图，完全控制图表的外观和感觉，不受任何特定图表库的偏见所限制，应该会有一点兴奋感。其次，因为它恰好是涵盖 D3 基本要素的好方法，特别是数据连接和 enter-exit-remove 更新模式，现在已被 D3 较新的 `join` 方法很好地封装。如果你掌握了这些基础，你就已经走上了充分利用 D3 提供的全部功能和表达力，并创造出比柱状图更新颖的东西的道路。

我们将使用第 4 章中涵盖的一些 Web 开发知识，特别是 D3 的专长——SVG 图形（参见“可缩放矢量图形”）。你可以使用在线编辑器，如 [Codepen](http://codepen.io) 或 [Vizhub](http://vizhub.com)（它还拥有大量精选的数据可视化示例）来尝试这些代码片段。

在我们开始构建柱状图之前，让我们先考虑一下它的组成部分。

# 定义问题

柱状图有三个关键组成部分：坐标轴、图例和标签，当然还有柱子本身。由于我们正在制作一个现代的、交互式的柱状图组件，我们需要坐标轴和柱子能够响应用户交互进行变换——即通过顶部选择器过滤获奖者集合（参见图 15-1）。

我们将一步一步地构建图表，最后介绍 D3 过渡效果，它可以让你的 D3 创作更具吸引力和吸引力。但首先，我们将介绍 D3 的基础知识：

*   在网页中选择 DOM 元素

*   获取和设置它们的属性、属性和样式

*   追加和插入 DOM 元素

在牢固掌握这些基础知识之后，我们将进入数据绑定的乐趣，D3 在这里开始展现其威力。

# 使用选择集



选择（Selections）是 D3 的核心。通过类似 jQuery 的 CSS 选择器，D3 可以选中并操作单个或成组的 DOM 元素。所有 D3 的链式操作都始于使用`select`和`selectAll`方法选中一个或一组 DOM 元素。`select`返回第一个匹配的元素；`selectAll`返回所有匹配的元素集合。

图 17-2 展示了一些 D3 选择的示例，使用了`select`和`selectAll`方法。这些选择用于更改一个或多个条形图的`height`属性。`select`方法返回第一个具有`bar`类的`rect`（id 为`barL`），而`selectAll`则可以根据提供的查询返回任意组合的`rect`。

![dpj2 1702](img/dpj2_1702.png)

###### 图 17-2. 选中元素并更改属性：三个矩形通过初始 HTML 构建。然后进行选择，并调整一个或多个条形图的高度属性。

除了设置属性（DOM 元素上的命名字符串；例如`id`或`class`），D3 还允许你设置元素的 CSS 样式、属性（例如复选框是否被选中）、文本和 HTML。

图 17-3 展示了使用 D3 更改 DOM 元素的所有方式。通过这些方法，你几乎可以实现任何你想要的外观和感觉。

![dpj2 1703](img/dpj2_1703.png)

###### 图 17-3. 使用 D3 更改 DOM 元素

图 17-4 展示了我们如何通过向元素添加类或直接设置样式来应用 CSS 样式。我们首先使用其 id `barM`选中中间的条形图。然后使用`classed`方法应用黄色高亮（参见 CSS），并将`height`属性设置为 50 像素。接着使用`style`方法直接为条形图应用红色填充。

![dpj2 1704](img/dpj2_1704.png)

###### 图 17-4. 设置属性和样式

D3 的`text`方法设置适用 DOM 标签的文本内容，例如`div`、`p`、`h*`标题和 SVG 文本元素。为了演示`text`方法的实际应用，让我们用一些 HTML 创建一个小的标题占位符：

```
<!DOCTYPE html>
<meta charset="utf-8">

<style>font-family: sans-serif;</style>

<body>
  <h2 id="title">title holder</h2>
</body>
```

图 17-5（之前）显示了生成的浏览器页面。

现在让我们创建一个`fancy-title` CSS 类，使用大号、粗体字体：

```
.fancy-title {
    font-size: 24px;
    font-weight: bold;
}
```

我们现在可以使用 D3 选中标题头，为其添加`fancy-title`类，然后将其文本设置为“My Bar Chart”：

```
d3.select('#title')
  .classed('fancy-title', true)
  .text('My Bar Chart');
```

图 17-5（之后）显示了生成的放大且加粗的标题。

![dpj2 1705](img/dpj2_1705.png)

###### 图 17-5. 使用 D3 设置文本和样式

除了设置 DOM 元素的属性外，我们还可以使用选择来获取这些属性。省略图 17-3 中列出的方法的第二个参数，可以让你获取有关网页设置的信息。

图 17-6 展示了如何从 SVG 矩形获取关键属性。正如我们将看到的，从 SVG 元素获取`width`和`height`等属性对于程序化适配和调整非常有用。

![dpj2 1706](img/dpj2_1706.png)

###### 图 17-6. 获取矩形条的详细信息

图 17-7 演示了`html`和`text`获取方法。创建一个小列表（id 为`silly-list`）后，我们使用 D3 选中它并获取各种属性。`html`方法返回列表子`<li>`标签的 HTML，而`text`方法返回列表中包含的文本，HTML 标签被剥离。请注意，对于父标签，返回的任何文本的格式可能有点混乱，但对于一两次字符串搜索来说可能已经足够好了。

![dpj2 1707](img/dpj2_1707.png)

###### 图 17-7. 从列表标签获取 HTML 和文本

到目前为止，我们一直在操作现有 DOM 元素的属性、样式和属性。这是一项有用的技能，但当我们开始使用 D3 的`append`和`insert`方法以编程方式创建 DOM 元素时，D3 才真正发挥其威力。现在让我们来看看这些方法。

# 添加 DOM 元素

我们已经了解了如何选中并操作 DOM 元素的属性、样式和属性。现在我们将看到 D3 如何允许我们追加和插入元素，以编程方式适配 DOM 树。

我们将从一个包含`nobel-bar`占位符的小型 HTML 骨架开始：

```
<!DOCTYPE html>
<meta charset="utf-8">
<link rel="stylesheet" href="style.css" />

<body>
  <div id='nobel-bar'></div>

  <script
    src="https://cdnjs.cloudflare.com/ajax/libs/d3/7.3.1/d3.min.js">
  </script>
  <script type="text/javascript" src="script.js"></script> 
</body>
```

![1](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO1-1)

*script.js*文件是我们将添加条形图 JavaScript 代码的地方。

让我们在*style.css*中用一点 CSS 来设置`nobel-bar`元素的大小：

```
#nobel-bar {
  width: 600px;
  height: 400px;
}

.bar {
    fill: blue; /* blue bars for the chapter */
}
```

通常，使用 D3 创建图表时，首先要做的就是为其提供一个 SVG 框架。这涉及将一个`<svg>`画布元素追加到一个`div`图表容器中，然后将一个`<g>`组追加到`<svg>`中以容纳特定的图表元素（在我们的例子中是图表条形图）。这个组有边距，以容纳坐标轴、坐标轴标签和标题。

按照惯例，你会在`margin`对象中指定图表的边距，然后使用该对象以及 CSS 指定的图表容器的宽度和高度来推导图表组的宽度和高度。所需的 JavaScript 代码如示例 17-1 所示。

##### 示例 17-1. 获取条形图的尺寸

```
 var chartHolder = d3.select("#nobel-bar");

    var margin = {top:20, right:20, bottom:30, left:40};

    var boundingRect = chartHolder.node()
      .getBoundingClientRect(); 
    var width = boundingRect.width - margin.left - margin.right,
    height = boundingRect.height - margin.top - margin.bottom;
```

![1](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO3-1)

获取诺贝尔条形图面板的边界矩形，用它来设置其条形容器组的宽度和高度。

掌握了条形图组的宽度和高度后，我们使用 D3 构建图表的框架，追加所需的`<svg>`和`<g>`标签，并指定 SVG 画布的大小和条形图组的平移：

```
d3.select('#nobel-bar').append("svg")
    .attr("width", width + margin.left + margin.right)
    .attr("height", height + margin.top + margin.bottom)
    .append("g").classed('chart', true)
    .attr("transform", "translate(" + margin.left + ","
                                  + margin.top + ")");
```

这会更改`nobel-bar`内容块的 HTML：

```
...
    <div id="nobel-bar">
      <svg width="600" height="400">
        <g class="chart" transform="translate(40, 20)"></g>
      </svg>
    </div>
...
```

生成的 SVG 框架如图 17-8 所示。`<svg>`元素的宽度和高度是其子组和周围边距的总和。子组使用`transform`进行偏移，向右平移`margin.left`像素，向下平移`margin.top`像素（根据 SVG 惯例，y 轴正方向向下）。

![dpj2 1708](img/dpj2_1708.png)

###### 图 17-8. 构建条形图的框架

框架就位后，让我们使用`append`添加几个条形图。我们将使用一些虚拟数据：一个包含诺贝尔奖获奖国家按奖项数量排名的前几名对象的数组。



```
var nobelData = [
    {key:'United States', value:336},
    {key:'United Kingdom', value:98},
    {key:'Germany', value:79},
    {key:'France', value:60},
    {key:'Sweden', value:29},
    {key:'Switzerland', value:23},
    {key:'Japan', value:21},
    {key:'Russia', value:19},
    {key:'Netherlands', value:17},
    {key:'Austria', value:14}
];
```

要构建一个简陋的条形图，^(1) 我们可以遍历 `nobelData` 数组，在遍历过程中向图表组追加一个条形。示例 17-2 演示了这一点。在为图表构建基本框架后，我们遍历 `nobelData` 数组，使用 `value` 字段来设置条形的高度和 y 位置。图 17-9 展示了如何使用对象值向图表组追加条形。请注意，由于 SVG 使用向下的 y 轴，你必须将条形向下偏移条形图总高度减去该条形高度的距离，才能使条形图正确显示。正如我们稍后将看到的，通过使用 D3 的比例尺，我们可以限制此类几何计算。

##### 示例 17-2. 使用 `append` 构建一个简陋的条形图

```
var buildCrudeBarchart = function() {

    var chartHolder = d3.select("#nobel-bar");

    var margin = {top:20, right:20, bottom:30, left:40};
    var boundingRect = chartHolder.node().getBoundingClientRect();
    var width = boundingRect.width - margin.left - margin.right,
    height = boundingRect.height - margin.top - margin.bottom;
    var barWidth = width/nobelData.length;

    var svg = d3.select('#nobel-bar').append("svg")
        .attr("width", width + margin.left + margin.right)
        .attr("height", height + margin.top + margin.bottom)
        .append("g").classed('chart', true)
        .attr("transform", "translate(" + margin.left + ","
        + margin.top + ")");

    nobelData.forEach(function(d, i) { 
        svg.append('rect').classed('bar', true)
            .attr('height', d.value)
            .attr('width', barWidth)
            .attr('y', height - d.value)
            .attr('x', i * (barWidth));
    });
};
```

![1](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO4-1)

遍历 `nobelData` 中的每个对象，`forEach` 方法将对象和数组索引提供给一个匿名函数。

![dpj2 1709](img/dpj2_1709.png)

###### 图 17-9. 使用 D3 编程构建一个基本条形图

D3 向 DOM 树添加元素的另一种方式是使用其 `insert` 方法。`insert` 的工作方式类似于 `append`，但增加了一个第二个选择器参数，允许你在标签序列中的特定位置之前插入元素，例如在有序列表的开头。图 17-10 演示了 `insert` 的用法：`silly-list` 中的列表项像 `append` 一样被选中，然后第二个参数（例如 `':first-child'`）指定了要在其之前插入的元素。

![dpj2 1710](img/dpj2_1710.png)

###### 图 17-10. 使用 D3 的 insert 方法添加列表项

对于直接使用 x 和 y 坐标在其父组中定位的 SVG 元素，`insert` 可能显得多余。但是，正如在“分层与透明度”中所讨论的，DOM 顺序在 SVG 中很重要，因为元素是分层的，这意味着 DOM 树中的最后一个元素会覆盖所有之前的元素。我们将在第 19 章中看到一个例子，其中我们为世界地图添加了一个网格叠加层（或 `graticule`）。我们希望这个网格绘制在所有其他地图元素之上，因此使用 `insert` 将那些元素放置在它之前。

图 17-9 中我们简陋的条形图亟待改进。让我们看看如何改进，首先使用 D3 强大的 `scale` 对象，然后使用 D3 最重要的概念——数据绑定。

# 利用 D3

在示例 17-2 中，我们使用 D3 构建了一个基本的、无修饰的条形图。这个图表存在一些问题。首先，循环遍历数据数组有点笨拙。如果我们想调整图表的数据集怎么办？我们需要某种方式来响应添加或移除条形，然后用新数据更新生成的条形并重新绘制所有内容。我们还需要不断调整条形在 x 和 y 方向的尺寸，以反映不同数量的条形和不同的最大条形值。这已经需要大量的簿记工作，而且情况可能很快变得混乱。此外，变化的数据集保存在哪里？图表的每一次数据驱动的更改都需要传递数据集，然后构建一个循环来遍历元素。感觉数据存在于链式 D3 工作流之外，而它实际上需要成为其中不可或缺的一部分。

将数据集与 D3 优雅集成的解决方案在于数据绑定的概念，这是 D3 最重要的思想。缩放问题由 D3 最有用的实用库之一解决：比例尺。我们现在将看看这些，然后通过一些数据绑定释放 D3 的力量。

# 使用 D3 的比例尺进行度量

D3 比例尺背后的基本思想是从输入定义域到输出值域的映射。这个简单的程序可以消除构建图表、可视化等过程中许多繁琐的方面。随着你对比例尺越来越熟悉，你会发现越来越多可以应用它们的情况。掌握它们是轻松、毫不费力地使用 D3 的关键组成部分。

D3 提供了许多比例尺，将它们分为三大类：定量、序数和时间^(2) 比例尺。有各种奇特的映射可以适应大多数可想象的情况，但你可能会发现自己大部分时间都在使用线性和序数比例尺。

在使用中，D3 比例尺可能看起来有点奇怪，因为它们既是对象又是函数。这意味着在创建比例尺后，你可以调用各种方法来设置其属性（例如，`domain` 来设置其定义域），但你也可以像调用函数一样调用它，传入一个定义域参数来返回一个值域值。以下示例应该能清楚地说明这种区别：

```
var scale = d3.scaleLinear(); // create a linear scale
scale.domain([0, 1]).range([0, 100]); 
scale(0.5) // returns 50 
```

![1](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO5-1)

我们使用比例尺的 `domain` 和 `range` 方法将 0 → 1 映射到 0 → 100。

![2](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO5-2)

我们像调用函数一样调用比例尺，传入定义域参数 `0.5`，返回值域值 `50`。

让我们看看两种主要的 D3 比例尺，定量和序数，并展示我们如何在构建条形图的过程中使用它们。

## 定量比例尺

你在构建折线图、条形图、散点图等时通常会使用的 D3 定量比例尺是 `linear`，它将连续的定义域映射到连续的值域。例如，我们希望条形的高度是 `nobelData` 值的线性函数。要映射到的值域在条形的最大和最小高度（像素）之间（400 px 到 0 px），要映射的定义域在最小的可能值（0）和我们情况下的数组中的最大值（336 位美国获奖者）之间。在下面的代码中，我们首先使用 D3 的 `max` 方法获取 `nobelData` 数组中的最大值，并用它来指定定义域的终点：

```
let maxWinners = d3.max(nobelData, function(d){
                   return +d.value; 
                 });

let yScale = d3.scaleLinear()
                 .domain([0, maxWinners]) /* [0, 336] */
                 .range([height, 0]);
```

![1](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO6-1)

如果值有可能是字符串（这在 JSON 编码的数据中很常见），在前面加上 `+` 可以将其强制转换为数字。



需要注意的一个小技巧是，我们的范围是从其最大值开始递减的。这是因为我们希望用它来指定沿 SVG 向下 y 轴的正向位移，从而使柱状图的 y 轴指向上方（即，柱子高度越小，所需的 y 位移越大）。相反，你可以看到最大的柱子（美国获奖者总数）完全没有位移（参见图 17-11）。

![dpj2 1711](img/dpj2_1711.png)

###### 图 17-11. 使用 D3 的线性比例尺来固定我们柱状图 y 轴的定义域和值域

我们为柱状图的 y 轴使用了最简单的线性比例尺，将一个数值范围映射到另一个数值范围，但 D3 的线性比例尺可以做更多事情。理解这一点的关键在于 D3 的`interpolate`方法。^(3) 它接受两个值并返回它们之间的`插值器`。因此，对于图 17-11 中`yScale`的值域，`interpolate`返回一个用于值`400`和`0`的数值`插值器`：

```
var numInt = d3.interpolate(400, 0);

numInt(0); //   400 
numInt(0.5); // 200
numInt(1); //   0
```

![1](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO7-1)

插值器的默认定义域是[0,1]。

`interpolate`方法不仅能处理数字。字符串、颜色代码甚至对象都能被合理地处理。你也可以为你的定义域数组指定超过两个数字——只需确保定义域和值域数组的大小相同即可。^(4) 我们可以结合这两个事实来创建一个有用的颜色映射：^(5)

```
var color = d3.scaleLinear()
    .domain([-1, 0, 1])
    .range(["red", "green", "blue"]);

color(0) // "#008000" green's hex code
color(0.5) // "004080" slate blue
```

D3 的线性比例尺有许多有用的实用方法和丰富的功能。数值映射可能是你的主力比例尺，但我建议阅读[D3 文档](https://github.com/d3/d3/blob/main/API.md#scales-d3-scale)以充分了解线性比例尺的灵活性。在该网页上，你会发现 D3 的其他定量比例尺，几乎适用于所有定量场合：

*   幂比例尺，类似于线性但带有指数变换（例如，`sqrt`）

*   对数比例尺，类似于线性但带有对数变换

*   分位比例尺，线性比例尺的一个变体，具有离散的值域；也就是说，尽管输入是连续的，但输出被分成段或桶（例如，[1, 2, 3, 4, 5]）

*   分位数比例尺，通常用于调色板，类似于分位比例尺，但定义域和值域都是离散的或分桶的

*   恒等比例尺，定义域和值域相同的线性比例尺（相当深奥）

定量比例尺非常适合处理连续值的量，但通常我们希望基于离散的定义域（例如，名称或类别）来获取值。D3 有一套专门的序数比例尺来满足这一需求。

## 序数比例尺

序数比例尺接受一个值数组作为其定义域，并将这些值映射到离散或连续的值域，为每个值产生一个映射后的值。要显式地创建一对一映射，我们使用比例尺的`range`方法：

```
var oScale = d3.scaleOrdinal()
               .domain(['a', 'b', 'c', 'd', 'e'])
               .range([1, 2, 3, 4, 5]);

oScale('c'); // 3
```

在我们的柱状图案例中，我们希望将一个索引数组映射到一个连续的值域，以提供柱子的 x 坐标。为此，我们可以使用带状比例尺`scaleBand`的`range`或`rangeRound`方法，后者会将输出值四舍五入到单个像素。这里，我们使用`rangeRound`将一个数字数组映射到连续的值域，并四舍五入到整数像素值：

```
var oScale = d3.scaleBand()
               .domain([1, 2, 3, 4, 5])
               .rangeRound([0, 400]);

oScale(3) // 160
oScale(5) // 320
```

在构建我们最初的粗糙柱状图（示例 17-2）时，我们使用了一个`barWidth`变量来设置柱子的大小。实现柱子之间的填充需要一个填充变量以及对`barWidth`和柱子位置的必要调整。使用我们新的序数带状比例尺，我们可以免费获得这些功能，省去了繁琐的簿记工作。调用`xScale`的`bandwidth`方法可以提供计算出的柱子宽度。我们还可以使用比例尺的`padding`方法来指定柱子之间的填充，作为每个柱子所占空间的一个比例。`bandwidth`值会相应地进行调整。以下是一些实际应用的例子：

```
var oScale = d3.scaleBand()
               .domain([1, 2]); 

oScale.rangeRound([0, 100]); 
oScale(2); // 50
oScale.bandwidth(); // 50

oScale.rangeRound([0, 100]);
oScale.padding(0.1) // pBpBp 
oScale(1); // 5
oScale(2); // 52
oScale.bandwidth(); // 42, the padded bar width
```

![1](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO8-1)

存储具有固定定义域的比例尺；如果我们预期值域会变化，这很有用。

![2](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO8-2)

`rangeRound`将输出值四舍五入（取整）到整数。

![3](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO8-3)

我们指定了一个填充（`p`）因子`0.1` * 分配的柱子（`B`）空间。

图 17-12 展示了我们柱状图的带状 x 比例尺，填充因子为`0.1`。连续值域是 600（像素），即柱状图的宽度，定义域是一个表示各个柱子的整数数组。如图所示，向`xScale`提供一个柱子的索引号会返回其在 x 轴上的位置。

![dpj2 1712](img/dpj2_1712.png)

###### 图 17-12. 使用填充因子 0.1 设置我们柱状图 x 比例尺的定义域和值域

掌握了我们的 D3 比例尺，让我们转向 D3 的核心概念：将数据绑定到 DOM 以驱动其变化。

# 通过数据绑定/连接释放 D3 的威力

D3 代表*数据驱动文档*，到目前为止，我们还没有真正用数据来驱动。为了释放 D3，我们需要拥抱它的核心思想，即将我们数据集中的数据绑定或连接（online 上两个术语都使用）到其相应的 DOM 元素，并基于这种集成来更新网页（文档）。这个将数据连接到 DOM 的小步骤，当与最强大的 D3 方法`enter`和`exit`结合时，能够实现大量的功能。

经过多次迭代，D3（版本 5 及以上）现在提供了`join`方法，这大大简化了`enter`和`exit`的使用。`join`方法将是本章的重点。

为了理解网上成千上万使用旧版 enter、exit、remove、update 模式的示例，了解 D3 连接数据时底层发生的事情会很有帮助。详见附录 A。

# 使用数据更新 DOM

我认为可以公平地说，使用 D3 用新数据更新 DOM 在历史上一直不太容易掌握（脚注：当你尝试教授它或为此写一章时，你才会真正体会到这一点）。已经有许多实现，例如[通用更新模式](https://observablehq.com/@d3/general-update-pattern)，它们本身也经历了多次不兼容的形式。这意味着网上许多使用旧版 D3 的流行示例会将你引向错误的道路。

### 提示



尽管你可能预期只会构建一次性图表，只需进行一次数据绑定，但养成自问“如果我需要动态更改数据怎么办？”的习惯是很好的。如果答案不是显而易见的，那么你可能实现了一个糟糕的 D3 设计。及时发现这个问题意味着你可以进行一些代码审查，并在情况开始恶化之前做出必要的更改。改掉这个习惯是好的，而且，因为 D3 在某种程度上是一项手艺技能，不断重申最佳实践会在你需要时带来回报。

好消息是，最近版本的 D3 已经巩固了基本方法，并使它们变得更加简单。因此，现在可以使用单个 `join` 方法来完成 `enter`、`exit` 和 `remove` 这三个用于数据连接的关键 D3 方法，该方法具有合理的默认值。在本节中，我们将看到如何使用这四个方法来更新我们的条形图以响应新数据，在本例中是诺贝尔奖获奖国家。

D3 背后的基本概念可能是数据连接。本质上，一个数据集（通常是数据对象的数组）用于创建一些视觉元素，例如条形图的矩形条。对此数据的任何更改都会反映在可视化的更改中，例如条形图中的条形数量发生变化，或现有条形的高度或位置发生变化。我们可以将此操作分为三个阶段：

1.  使用 `enter` 为任何没有视觉元素的数据创建一个视觉元素。

2.  更新这些元素以及任何现有元素的属性和样式（可选地）。

3.  使用 `exit` 和 `remove` 方法删除任何不再有数据连接的旧视觉元素。

过去 D3 要求你自己实现更新模式，使用 `enter`、`exit` 以及（简要地）`merge` 方法，而新的 [join](https://observablehq.com/@d3/selection-join) 方法将这些方法组合在一个用户友好的包中。通常，你可以只用一个参数调用它，指定要连接到数据的视觉元素（例如 SVG `rect` 或 `circle`），但它也提供了更精细的控制，允许你传入 `enter`、`exit` 和更新回调函数。

让我们看看现在将数据和视觉元素连接起来是多么容易，通过将一些由 SVG 矩形构成的水平条连接到我们的虚拟诺贝尔数据集。我们将把以下数据集连接到矩形组，并用它来创建一些水平条。你可以找到一个可运行的代码示例（[这里](https://codepen.io/kyrand/pen/2e71ef724a3eadfd69b6155064436795)）。

```
let nobelData = [
  { key: "United States", value: 336 },
  { key: "United Kingdom", value: 98 },
  { key: "Germany", value: 79 },
  { key: "France", value: 60 },
  { key: "Sweden", value: 29 },
  { key: "Switzerland", value: 23 },
  { key: "Japan", value: 21 }
];
```

我们将使用一些 HTML 和 CSS 来创建一个 SVG 组来放置条形，并创建一个带有蓝色填充的 `bar` 类：

```
<div id="nobel-bars">
  <svg width="600" height="400">
    <g class="bars" transform="translate(40, 20)"></g>
  </svg>
</div>

<style>
.bar {
  fill: blue;
}
</style>
```

有了数据和 HTML 脚手架，让我们看看 D3 的 `join` 如何运作。我们将创建一个 `updateBars` 函数，该函数将接受一个包含国家键值对的数据数组，并将其连接到一些 SVG 矩形。

`updateBars` 函数接受一个数据数组，并首先使用 `data` 方法将其添加到一个类为 `bar` 的选择中。然后，它使用 `join` 方法将这个 `bars` 选择连接到一些 SVG 矩形：

```
function updateBars(data) {
  // select and store the SVG bars group
  let svg = d3.select("#nobel-bars g");
  let bars = svg.selectAll(".bar").data(data);

  bars
    .join("rect") 
    .classed("bar", true) 
    .attr("height", 10)
    .attr("width", d => d.value)
    .attr("y", function (d, i) {
      return i * 12;
    });
}
```

![1](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO9-1)

这会将所有现有的条形数据连接到 SVG `rect` 元素。

![2](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO9-2)

`join` 返回所有现有的 `rect`，然后我们使用它们连接的数据进行更新。

调用 `join` 方法后，D3 会做合理的事情，使用 `enter`、`exit` 和 `remove` 来保持数据和视觉元素同步。让我们通过使用变化的数据多次调用 `updateBars` 函数来演示这一点。首先，我们将切片诺贝尔数据集的前四个成员，并使用它们来更新条形：

```
updateBars(nobelData.slice(0, 4));
```

这会产生此处显示的条形：

![dvpj_17in01](img/dvpj_17in01.png)

现在让我们更新数据连接，仅使用诺贝尔数据数组的前两个成员：

```
updateBars(nobelData.slice(0, 2));
```

![dvpj_17in02](img/dvpj_17in02.png)

调用此方法会产生上图所示的两个条形。在幕后，D3 的簿记功能已删除了多余的矩形，因为对于较小的数据集，这些矩形不再与任何数据连接。

现在让我们反向操作，看看如果我们使用更大的数据集会发生什么，这次是诺贝尔数组的前六个成员：

```
updateBars(nobelData.slice(0, 6));
```

![dvpj_17in03](img/dvpj_17in03.png)

D3 再次做了预期的事情（见上图），这次是追加新的矩形以连接到新的数据对象。

在证明了 D3 的 `join` 成功地保持了数据和视觉元素的同步，根据需要添加和删除矩形之后，我们就有了诺贝尔条形图的基础。

# 组装条形图

现在让我们把本章目前学到的内容组合起来，构建条形图的主要元素。我们将在这里充分利用 D3 的比例尺。

首先，我们将通过 id `#nobel-bar` 选择条形图的容器，并使用其尺寸（来自 `boundingClientRectangle`）和一些边距设置来获取图表的宽度和高度：

```
let chartHolder = d3.select('#nobel-bar')
let margin = { top: 20, right: 20, bottom: 35, left: 40 }
let boundingRect = chartHolder.node().getBoundingClientRect()
let width = boundingRect.width - margin.left - margin.right,
height = boundingRect.height - margin.top - margin.bottom
// some left-padding for the y-axis label
var xPaddingLeft = 20
```

现在我们将使用宽度和高度设置比例尺：

```
let xScale = d3.scaleBand()
  .range([xPaddingLeft, width]) // left-padding for y-label
  .padding(0.1)

let yScale = d3.scaleLinear().range([height, 0])
```

现在我们将使用宽度、高度和边距创建我们的 SVG 图表组，并将其存储到一个变量中：

```
var svg = chartHolder
    .append('svg')
    .attr('width', width + margin.left + margin.right)
    .attr('height', height + margin.top + margin.bottom)
    .append('g')
    .attr('transform', 'translate(' + margin.left + ',' + margin.top + ')')
```

有了我们的 HTML 和 SVG 脚手架，让我们调整 `updateBars` 函数（参见 ???）以响应我们真实诺贝尔数据的变化。更新函数将接收以下形式的数据数组：

```
[ {key: 'United States', value: 336, code: 'USA'}
  {key: 'United Kingdom', value: 98, code: 'GBR'}
  {key: 'Germany', value: 79, code: 'DEU'} ... ]
```

在收到新数据调用时，`updateBarchart` 函数首先过滤掉任何获奖数为零的国家，然后更新 x 和 y 比例尺的定义域以反映条形/国家的数量和最大获奖数：

```
let updateBarChart = function (data) {
  // filter out any countries with zero prizes by value
  data = data.filter(function (d) {
    return d.value > 0
  })
  // change the scale domains to reflect the newly filtered data
  // this produces an array of country codes: ['USA', 'DEU', 'FRA' ...]
  xScale.domain(
    data.map(d => d.code)
  )
  // we want to scale the highest number of prizes won, e.g. USA: 336
  yScale.domain([
    0,
    d3.max(data, d => d.value)
  ])
// ...
}
```



通过更新后的比例尺，我们可以使用数据连接来为提供的数据创建必要的条形。这本质上与???中显示的函数相同，但使用比例尺来调整条形大小，并采用自定义的`entry`方法，为新生成的条形添加类和左侧内边距：

```
let bars = svg
     .selectAll('.bar')
     .data(data)
     .join(
       (enter) => { 
         return enter
           .append('rect')
           .attr('class', 'bar')
           .attr('x', xPaddingLeft)
       }
     )
     .attr('x', d => xScale(d.code))
     .attr('width', xScale.bandwidth())
     .attr('y', d => yScale(d.value))
     .attr('height', d => height - yScale(d.value))
```

![1](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO10-1)

我们自定义了`enter`方法，为矩形添加了*bar*类。请注意，我们需要返回*enter*对象，以便在`join`调用后使用。

我们现在得到了一个能响应数据变化的条形图，在本例中，这种变化由用户触发。筛选所有化学奖的数据，结果如图 17-13 所示。尽管缺少几个关键元素，但构建条形图的艰苦工作已经完成。现在，让我们添加坐标轴和一些酷炫的过渡效果，以完成最后的修饰。

![dpj2 1713](img/dpj2_1713.png)

###### 图 17-13\. 最终的条形图

# 坐标轴与标签

既然我们已经有了一个可用的更新模式，我们将添加任何像样的条形图都需要的坐标轴和坐标轴标签。

D3 在高级图表元素方面提供的支持不多，鼓励你自行构建。但它确实提供了一个方便的`axis`对象，免去了你必须自己制作 SVG 元素的麻烦。它易于使用，并且正如你所期望的那样，与我们的数据更新模式配合得很好，允许坐标轴刻度和标签根据呈现的数据进行变化。

为了定义我们的 x 轴和 y 轴，我们需要知道我们希望坐标轴表示的范围和定义域。在我们的例子中，这与我们 x 和 y 比例尺的范围和定义域相同，因此我们将这些提供给坐标轴的`scale`方法。D3 坐标轴还允许你指定它们的方向，这将固定刻度和刻度标签的相对位置。对于我们的条形图，我们希望 x 轴在底部，y 轴在左侧。我们的序数 x 轴将为每个条形提供一个标签，但对于 y 轴，刻度数字的选择是任意的。十个似乎是一个合理的数字，所以我们使用`ticks`方法来设置它。以下代码展示了我们如何声明条形图的坐标轴：

```
let xAxis = d3.axisBottom().scale(xScale)

let yAxis = d3
  .axisLeft()
  .scale(yScale)
  .ticks(10)
  .tickFormat(function (d) {
    if (nbviz.valuePerCapita) { 
      return d.toExponential()
    }
    return d
  })
```

![1](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO12-1)

我们希望刻度标签的格式能随着我们选择的指标（人均或绝对值）而变化。人均值会产生一个非常小的数字，最好用指数形式表示（例如，0.000005 → 5e-6）。`tickFormat`方法允许你获取每个刻度的数据值，并返回所需的刻度字符串。

我们还需要一点 CSS 来正确设置坐标轴的样式，移除默认的`fill`，将描边颜色设置为黑色，并使形状渲染清晰。同时，我们还将指定字体大小和字体族：

```
/* style.css */
.axis { font: 10px sans-serif; }
.axis path, .axis line {
    fill: none;
    stroke: #000;
    shape-rendering: crispEdges;
}
```

到目前为止，我们一直使用数值定义域作为序数 x 轴的占位符（参见[待添加链接] ![1](img/1.png)）。现在我们需要它包含条形标签，这些标签将用于制作图表的 x 刻度。提供给`update`方法的国家数据格式如下：

```
[
  {
   code: "USA", // 三位国家代码
   key: "United States",
   population: 319259000,
   value: 336
  },
  // ... 还有 56 个国家
]
```

我们希望使用这些三位国家代码作为方便的 x 标签，这意味着需要更新序数 x 比例尺的定义域。以下代码使用数据数组的`map`方法返回一个国家代码数组，用于将 x 比例尺的定义域设置为["USA", "GBR", "DEU", …]：

```
xScale.domain( data.map(d => d.code) );
```

现在我们有了`axis`生成器，我们需要几个 SVG 组来容纳它们生成的坐标轴。让我们将这些组添加到我们的主`svg`选择器中，并赋予它们有意义的类名：

```
svg.append("g")
    .attr("class", "x axis")
    .attr("transform", "translate(0," + height + ")"); 

svg.append("g")
        .attr("class", "y axis");
```

![1](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO13-1)

根据 SVG 的惯例，y 是从上往下测量的，因此我们希望*底部*方向的 x 轴从图表顶部向下平移*高度*像素。

我们条形图的坐标轴具有固定的范围（图表的宽度和高度），但它们的定义域会随着用户筛选数据集而改变。例如，如果用户按经济学类别筛选数据，（国家）条形的数量将会减少：这将改变序数 x 比例尺（条形数量）和定量 y 比例尺（最大获奖者数量）的定义域。我们希望显示的坐标轴能随着这些变化的定义域而改变，并附带一个漂亮的过渡效果。

示例 17-3 展示了坐标轴是如何更新的。首先，我们使用新数据更新比例尺定义域（A）。当坐标轴生成器（它们与比例尺相关联）在各自的坐标轴组上调用时，这些新的比例尺定义域就会反映出来。

##### 示例 17-3\. 更新条形图的坐标轴

```
let updateBarChart = function(data) {
    // A. 使用新数据更新比例尺定义域
    xScale.domain( data.map(d => d.code) );
    yScale.domain([0, d3.max(data, d => +d.value)])
    // B. 使用新的比例尺定义域调用坐标轴生成器
    svg.select('.x.axis')
        .call(xAxis) 
        .selectAll("text") 
        .style("text-anchor", "end")
        .attr("dx", "-.8em")
        .attr("dy", ".15em")
        .attr("transform", "rotate(-65)");

    svg.select('.y.axis')
        .call(yAxis);
    // ...
}
```

![1](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO14-1)

在我们的 x 轴组元素上调用 D3 `axis`，会在其中构建所有必要的坐标轴 SVG，包括刻度和刻度标签。D3 `axis`使用内部更新模式，以实现向新绑定数据的过渡。

![2](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO14-2)

创建 x 轴后，我们对生成的文本标签进行一些 SVG 操作。首先，我们选择坐标轴的`text`元素，即刻度标签。然后，我们将它们的文本锚点放在元素的末尾，并稍微移动它们的位置。这是因为文本是围绕其锚点旋转的，而我们希望围绕国家标签的末尾进行旋转，这些标签现在位于刻度线下方。我们操作的结果如图 17-16 所示。请注意，如果不旋转标签，它们会相互重叠。

![dpj2 1716](img/dpj2_1716.png)

###### 图 17-16\. x 轴上重新定向的刻度标签

现在我们有了可用的坐标轴，让我们在 x 轴上添加一个小标签，然后看看条形图如何处理我们的真实数据：

```
let xPaddingLeft = 20 

let xScale = d3.scaleBand()
  .range([xPaddingLeft, width])
  .padding(0.1)
//...
svg.append("g")
    .attr("class", "y axis")
    .append("text")
    .attr('id', 'y-axis-label')
    .attr("transform", "rotate(-90)") 
    .attr("y", 6)
    .attr("dy", ".71em") 
    .style("text-anchor", "end")
    .text('Number of winners');
```

![1](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO15-1)



一个以像素为单位的左侧内边距常量，用于为 Y 轴标签留出空间。

![2](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO15-2)

将文本逆时针旋转至直立位置。

![3](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO15-3)

`dy` 是相对于刚刚指定的 *y* 坐标（6）的相对坐标。通过使用 `em` 单位（相对于字体大小），我们可以方便地调整文本边距和基线。

图 17-17 展示了使用我们的类别选择器过滤器，对诺贝尔奖得主数据集进行化学奖得主筛选后的结果。条形宽度增加以反映国家数量的减少，两个坐标轴也适应了新的数据集。

![dpj2 1717](img/dpj2_1717.png)

###### 图 17-17. 应用化学奖得主类别过滤器前后的诺贝尔奖条形图

我们现在有了一个可工作的条形图，它使用更新模式在用户驱动的数据集变化时进行调整。但是，尽管它功能正常，但对数据变化的响应在视觉上显得生硬，甚至刺眼。一种让变化更具吸引力甚至更具信息量的方法是让图表在短时间内持续更新，保留的国家条形从其旧位置移动到新位置，同时调整其高度和宽度。这种连续的过渡确实为可视化增添了活力，在许多最令人印象深刻的 D3 作品中都能看到。好消息是，过渡被紧密地集成到 D3 的工作流程中，这意味着你只需付出几行代码的代价就能实现这些酷炫的视觉效果。

# 过渡

就目前而言，我们的条形图功能完全正常。它通过添加或删除条形元素，然后使用新数据更新它们来响应数据变化。但是，从一个数据反映到另一个数据的即时变化感觉有点生硬和视觉刺眼。

D3 的过渡提供了平滑元素视觉更新的能力，使它们在设定的时间段内持续变化。这既可以在审美上吸引人，有时也具有信息量。^(7) 重要的是，D3 过渡可以对用户产生很强的吸引力，这本身就足以让我们想要掌握它们。

图 17-18 展示了我们想要达到的效果。当条形图用新选择的数据集更新时，我们希望在过渡前后都存在的任何国家的条形，都能从其旧位置和尺寸平滑地变形到新位置和尺寸。因此，在图 17-18 中，法国的条形在过渡过程中——比如说，几秒钟内——从开始到结束逐渐增长，中间出现宽度和高度不断增加的条形。随着 x 和 y 比例尺的变化，坐标轴的刻度和标签也会相应调整。

![dpj2 1718](img/dpj2_1718.png)

###### 图 17-18. 更新时的补间条形过渡

图 17-18 中展示的效果实现起来出奇地容易，但需要理解 D3 中数据连接的精确方式。默认情况下，当新数据绑定到现有 DOM 元素时，是通过数组索引完成的。图 17-19 以我们选定的条形为例，展示了这是如何工作的。第一个条形（B0），之前绑定到美国的数据，现在绑定到法国的数据。它保持在第一个位置，并更新其大小和刻度标签。本质上，美国的条形变成了法国的。^(8)

![dpj2 1719](img/dpj2_1719.png)

###### 图 17-19. 默认情况下，新数据通过索引连接

为了在过渡期间获得连续性（即，美国条形在移动到新位置的同时改变其新的高度和宽度），我们需要通过唯一的键（key）而不是索引来绑定新数据。D3 允许你将一个函数作为 `data` 方法的第二个参数指定，该函数从对象数据中返回一个键，用于将新数据绑定到正确的相应条形（假设它们仍然存在）。图 17-20 展示了这是如何完成的。现在，第一个条形（0）绑定到新的美国数据，通过索引改变其位置，以及其宽度和高度以匹配新的美国条形。

![dpj2 1720](img/dpj2_1720.png)

###### 图 17-20. 使用对象键连接新数据

通过键连接数据为我们提供了国家条形的正确起点和终点。现在我们需要的是一种在它们之间创建平滑过渡的方法。我们可以通过使用 D3 最酷的两个方法 `transition` 和 `duration` 来实现这一点。在更改条形尺寸和位置属性之前调用这些方法，D3 就能神奇地在它们之间执行平滑过渡，如图 17-18 所示。向我们的条形图更新添加过渡只需要几行代码：

```javascript
// nbviz_core.mjs
nbviz.TRANS_DURATION = 2000 // time in milliseconds
// nbviz_bar.mjs
import nbviz from ./nbviz_core.mjs
//...
svg.select('.x.axis')
    .transition().duration(nbviz.TRANS_DURATION) 
    .call(xAxis) //...
//...
svg.select('.y.axis')
    .transition().duration(nbviz.TRANS_DURATION)
    .call(yAxis);
//...
var bars = svg.selectAll(".bar")
    .data(data, d => d.code) 
//...
let bars = svg.selectAll('.bar')
  .data(data, (d) => d.code)
  .join(
   // ...
  )
  .classed('active', function (d) {
    return d.key === nbviz.activeCountry
  })
  .transition()
  .duration(nbviz.TRANS_DURATION)
  .attr("x", (d) => xScale(d.code)) 
  .attr("width", xScale.bandwidth())
  .attr("y", (d) => yScale(d.value))
  .attr("height", (d) => height - yScale(d.value));
```

![1](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO16-1)

一个持续时间为两秒的过渡，对应我们的 `TRANS_DURATION` 常量 2000（毫秒）。

![2](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO16-2)

使用数据对象的 `code` 属性进行连续的数据连接。

![3](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO16-3)

`x`、`y`、`width` 和 `height` 属性将从当前值平滑地变形为这里定义的值。

过渡适用于现有 DOM 元素的大多数明显属性和样式。^(9)

刚刚展示的过渡执行了从起点到终点目标的属性平滑变化，但 D3 允许对这些效果进行大量调整。例如，你可以使用 `delay` 方法指定过渡开始前的延迟时间。这个延迟也可以是数据的函数。

可能最有用的额外过渡方法是 `ease`，它允许你指定元素属性在过渡持续时间内更新的方式。默认的缓动函数是 [cubic-in-out](https://github.com/d3/d3-ease#easeCubic)，但你也可以指定像 *quad* 这样的函数，它在过渡进行时加速，或者 *bounce* 和 *elastic*，它们基本上就像名字所说的那样，给变化带来弹跳感。还有 *sin*，它在开始时加速，在接近结束时减速。关于不同缓动函数的精彩描述，请参见 [*http://easings.net/*](http://easings.net/)，关于 D3 可用的大多数缓动函数的酷炫小演示，请参见[这个 block](http://bl.ocks.org/hunzy/9929724)。

如果 D3 提供的缓动函数不适合你的需求，或者你特别有雄心壮志，像大多数 D3 事物一样，你可以自己编写以适应任何微妙的要求。`tween` 方法提供了你可能需要的细粒度控制。



基于一个可工作的`join`更新模式和一些酷炫的过渡效果，我们完成了诺贝尔奖可视化柱状图。虽然总有改进空间，但这个柱状图已完全胜任。在继续探索诺贝尔奖可视化的其他组件之前，让我们先总结一下这个相当长的章节所学内容。

## 更新柱状图

当柱状图模块被导入时，它会向核心模块的回调函数数组添加一个回调函数。当数据因用户交互而更新时，此回调函数会被调用，柱状图随之用新的国家数据进行更新：

```
nbviz.callbacks.push(() => { 
  let data = nbviz.getCountryData()
  updateBarChart(data)
})
```

![1](img/#ch17.xhtml_co_introducing_d3__8212_the_story_of_a_bar_chart_CO17-1)

这个匿名函数在核心模块中数据更新时被调用。

# 总结

这是一个篇幅很长且颇具挑战性的章节。D3 并非最容易上手的库，但我通过将其分解为易于消化的部分，平滑了学习曲线。请花时间吸收这些基本思想，更重要的是，开始为自己设定一些小目标，以拓展你的 D3 知识。我认为 D3 在很大程度上是一种艺术形式，与大多数库相比，它更需要在实践中学习。

理解 D3 并有效应用它的关键要素是更新模式和涉及的数据绑定。如果你从基础层面理解了这一点，D3 的其他大部分炫酷功能就能顺利掌握。重点关注`data`、`enter`、`exit`和`remove`方法，确保你真正理解其中的原理。这是摆脱 D3 编程中大量复制粘贴风格的唯一途径——这种风格初期效率很高，因为有很多现成的酷炫示例，但最终会让人感到挫败。使用浏览器的开发者控制台（目前 Chrome 和 Chromium 的工具最好）来检查 DOM 元素，查看通过`__data__`变量绑定到它们的数据。如果数据与你的预期不符，找出原因会让你学到很多。

你现在应该已经对 D3 的核心技术有了相当好的基础。在下一章中，我们将用一个更具雄心的图表——诺贝尔奖时间线——来挑战这些新技能。

^(1) 我们将在本章后面处理坐标轴、标签等内容，届时我们将让 D3 全速运转并开始绑定数据。

^(2) 请参阅[D3 的 GitHub 页面](https://github.com/mbostock/d3/wiki/Scales)获取完整列表。

^(3) 请参阅[D3 文档](https://github.com/mbostock/d3/wiki/Transitions#d3_interpolate)获取详细信息。

^(4) D3 会截断较大的那个值。

^(5) D3 有许多内置的颜色映射和复杂的颜色处理功能，支持 RGB、HCL 等。我们将在接下来的章节中看到其中一些的实际应用。

^(6) 坐标轴遵循类似于 Mike Bostock 在[*Towards Reusable Charts*](https://bost.ocks.org/mike/chart/)中提出的模式，使用 JavaScript 对象的[`call`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/call)方法在选定的 DOM 元素上构建 HTML。

^(7) 例如，当我们把衡量诺贝尔奖获奖情况的方式从绝对数量改为人均数量时，国家条形图顺序变化所显示的大量移动，强调了两种指标之间的差异。

^(8) 请参阅 Mike Bostock 在[他的网站](https://bost.ocks.org/mike/constancy/)上关于对象恒常性的精彩演示。

^(9) 过渡效果仅适用于现有元素——例如，你无法让一个 DOM 元素的创建过程淡入。不过，你可以使用`opacity` CSS 样式使其淡入淡出。

# 第 18 章. 可视化个人奖项

在第 17 章中，你学习了 D3 的基础知识，包括如何选择和更改 DOM 元素、如何添加新元素，以及如何应用数据更新模式——这是交互式 D3 的核心。在本章中，我将扩展你目前所学的内容，向你展示如何构建一个相当新颖的可视化元素，按年份展示所有个人诺贝尔奖（图 18-1）。这个诺贝尔奖时间线将让我们扩展上一章的知识，演示一些新技术，包括更高级的数据处理。

![dpj2 1502](img/dpj2_1502.png)

###### 图 18-1. 本章的目标图表，一个诺贝尔奖时间线

让我们从展示如何构建时间线图表的 HTML 框架开始。

# 构建框架

我们目标图表的构建方式与上一章详细介绍的诺贝尔奖柱状图类似。我们首先使用 D3 选择 id 为`nobel-time`的`<div>`容器，然后使用容器的宽度和高度，以及我们指定的边距，来创建我们的`svg`图表组：

```
import nbviz from './nbviz_core.mjs'

let chartHolder = d3.select('#nobel-time');

let margin = {top:20, right:20, bottom:30, left:40};
let boundingRect = chartHolder.node()
  .getBoundingClientRect();
let width = boundingRect.width - margin.left
- margin.right,
height = boundingRect.height - margin.top - margin.bottom;

let svg = chartHolder.append("svg")
        .attr("width", width + margin.left + margin.right)
        .attr("height", height + margin.top
        + margin.bottom)
        .append('g')
          .attr("transform",
                  "translate(" + margin.left + ","
                  + margin.top + ")");
    // ...
})
```

有了我们的`svg`图表组，接下来添加比例尺和坐标轴。

# 比例尺

为了放置圆形指示器，我们使用两个序数比例尺（示例 18-1）。x 比例尺使用`rangeRoundBands`方法，在圆形之间指定 10%的间距。因为我们使用 x 比例尺来设置圆形的直径，所以 y 比例尺的范围高度被手动调整以容纳所有指示器，并在它们之间留出一点间距。我们使用`rangeRoundPoints`来四舍五入到整数像素坐标。

##### 示例 18-1. 图表的两个序数带状比例尺，用于 x 轴和 y 轴

```
let xScale = d3.scaleBand()
  .range([0, width])
  .padding(0.1) 
  .domain(d3.range(1901, 2015))

let yScale = d3.scaleBand()
  .range([height, 0]).domain(d3.range(15)) 
```

![1](img/#ch18.xhtml_co_visualizing_individual_prizes_CO1-1)

我们使用 0.1 的间距因子，这大约是指示器直径的 10%。

![2](img/#ch18.xhtml_co_visualizing_individual_prizes_CO1-2)

定义域是[0, …, 15]，其中 15 是历史上任何一年颁发的最大奖项数量。

与上一章的柱状图不同，这个图表的范围和定义域都是固定的。`xScale`的定义域是诺贝尔奖运行的年份，`yScale`的定义域是从零到任何给定年份的最大奖项数量（2000 年为 14）。这两者都不会因用户交互而改变，因此我们在`update`方法之外定义它们。

# 坐标轴

由于任何一年最多有 14 个奖项，并且每个奖项都有一个圆形指示器，因此在必要时可以轻松地通过目测来统计奖项数量。考虑到这一点，以及提供奖项分布相对指标（例如，显示二战后美国科学奖项的激增）的重点，以及图表的长度，y 轴对于我们的图表来说是多余的。



对于 x 轴，标注每个十年的起始点似乎恰到好处。这减少了视觉杂乱，也是绘制历史趋势的标准人类方式。示例 18-2 展示了我们 x 轴的构建过程，使用了 D3 便捷的`axis`对象。我们通过`tickValues`方法覆盖刻度值，过滤定义域范围（1900–2015），只返回那些以零结尾的日期。

##### 示例 18-2. 创建 x 轴，每十年一个刻度标签

```javascript
let xAxis = d3.axisBottom()
    .scale(xScale)
    .tickValues(
      xScale.domain().filter(function (d, i) {
        return !(d % 10) 
      })
    )
```

![1](img/#ch18.xhtml_co_visualizing_individual_prizes_CO2-1)

我们只想每十年标记一次，因此通过过滤 x 比例尺的定义域值并使用其索引来创建刻度值，只选择那些能被十整除的值。这些值对十取模（`%`）得到 0，我们对其应用非布尔运算符（`!`）得到`true`，从而通过过滤器。

对于以 0 结尾的年份返回 true，从而在每个十年的起始处生成一个刻度标签。

与比例尺一样，我们不预期轴会发生变化，^(1)因此可以在`updateTimeChart`函数中接收数据集之前添加它们：

```javascript
svg.append("g") // 用于容纳轴的组
    .attr("class", "x axis")
    .attr("transform", "translate(0," + height + ")")
    .call(xAxis) 
    .selectAll("text") 
    .style("text-anchor", "end")
    .attr("dx", "-.8em")
    .attr("dy", ".15em")
    .attr("transform", "rotate(-65)");
```

![1](img/#ch18.xhtml_co_visualizing_individual_prizes_CO3-1)

在`svg`组上调用我们的 D3 轴，`axis`对象负责构建轴元素。

![2](img/#ch18.xhtml_co_visualizing_individual_prizes_CO3-2)

如“轴与标签”中所述，我们旋转轴刻度标签，使其呈对角线放置。

轴和比例尺处理完毕后，我们只需添加一个带有彩色类别标签的小图例，然后就可以进入图表的酷炫交互元素部分了。

# 类别标签

我们*静态*组件的最后一部分是一个图例，包含图 18-2 中所示的类别标签。

![dpj2 1802](img/dpj2_1802.png)

###### 图 18-2. 类别图例

要创建图例，我们首先创建一个类为`labels`的组来容纳标签。我们将`nbviz.CATEGORIES`数据绑定到该`labels`组上的`label`选择，进入绑定的数据，并为每个类别附加一个组，在 y 轴上按索引偏移：

```javascript
let catLabels = chartHolder.select('svg').append('g')
        .attr('transform', "translate(10, 10)")
        .attr('class', 'labels')
        .selectAll('label').data(nbviz.CATEGORIES) 
        .join('g')
        .attr('transform', function(d, i) {
            return "translate(0," + i * 10 + ")"; 
        });
```

![1](img/#ch18.xhtml_co_visualizing_individual_prizes_CO4-1)

我们使用标准的`data`后跟`join`方法，将我们的类别数组（`["Chemistry", "Economics", …]`）连接到`label`组。

![2](img/#ch18.xhtml_co_visualizing_individual_prizes_CO4-2)

为每个类别创建一个组，垂直间距为 10 像素。

现在我们有了`catLabels`选择，让我们为每个组添加一个圆形指示器（与时间线中看到的匹配）和文本标签：

```javascript
catLabels.append('circle')
    .attr('fill', (nbviz.categoryFill)) 
    .attr('r', xScale.bandwidth()/2); 

catLabels.append('text')
    .text(d => d)
    .attr('dy', '0.4em')
    .attr('x', 10);
```

![1](img/#ch18.xhtml_co_visualizing_individual_prizes_CO5-1)

我们使用共享的`categoryFill`方法，根据绑定的类别返回颜色。

![2](img/#ch18.xhtml_co_visualizing_individual_prizes_CO5-2)

x 比例尺的`bandwidth`方法返回两个类别标签之间的距离。我们将使用其一半作为圆形标签标记的半径。

`categoryFill`函数（示例 18-3）定义在*nbviz_core.js*中，应用程序使用它为类别提供颜色。D3 提供了许多颜色方案，以颜色十六进制代码数组的形式，可以用作我们的 SVG 填充颜色。你可以在这里看到颜色方案的演示[here](https://observablehq.com/@d3/color-schemes)。我们处理的是类别，因此将使用*Category10*集合。

##### 示例 18-3. 设置类别颜色

```javascript
// nbviz_core.js
nbviz.CATEGORIES = [
    "Physiology or Medicine", "Peace", "Physics",
    "Literature", "Chemistry", "Economics"];

nbviz.categoryFill = function(category){
    var i = nbviz.CATEGORIES.indexOf(category);
    return d3.schemeCategory10[i]; 
};
```

![1](img/#ch18.xhtml_co_visualizing_individual_prizes_CO6-1)

D3 的`schemeCategory10`是一个包含十个颜色十六进制代码的数组（`[`*`#1f77b4`*`,` *`#ff7f0e`*`,…]`），我们可以使用奖项类别索引来应用它们。

现在我们已经涵盖了时间图表的所有静态元素，让我们看看如何使用 D3 的`nest`库将其塑造成可用的形式。

# 嵌套数据

为了创建这个时间线组件，我们需要将扁平的获奖者对象数组重新组织成一种形式，以便我们可以将其绑定到时间线中的各个诺贝尔奖。为了让 D3 的数据绑定尽可能顺畅，我们需要一个按年份组织的奖项对象数组，其中年份组作为数组可用。让我们用诺贝尔奖数据集来演示转换过程。

以下是我们开始时的扁平诺贝尔奖数据集，按年份排序：

```json
[
 {"year":1901,"name":"Wilhelm Conrad R\\u00f6ntgen",...},
 {"year":1901,"name":"Jacobus Henricus van \'t Hoff",...},
 {"year":1901,"name":"Sully Prudhomme",...},
 {"year":1901,"name":"Fr\\u00e9d\\u00e9ric Passy",...},
 {"year":1901,"name":"Henry Dunant",...},
 {"year":1901,"name":"Emil Adolf von Behring",...},
 {"year":1902,"name":"Theodor Mommsen",...},
 {"year":1902,"name":"Hermann Emil Fischer",...},
 ...
];
```

我们希望获取此数据并将其转换为以下嵌套格式，一个具有年份键和按年份组织的获奖者值的对象数组：

```json
[
 {"key":"1901",
  "values":[
   {"year":1901,"name":"Wilhelm Conrad R\\u00f6ntgen",...},
   {"year":1901,"name":"Jacobus Henricus van \'t Hoff",...},
   {"year":1901,"name":"Sully Prudhomme",...},
   {"year":1901,"name":"Fr\\u00e9d\\u00e9ric Passy",...},
   {"year":1901,"name":"Henry Dunant",...},
   {"year":1901,"name":"Emil Adolf von Behring",...}
  ]
 },
 {"key":"1902",
  "values":[
   {"year":1902,"name":"Theodor Mommsen",...},
   {"year":1902,"name":"Hermann Emil Fischer",...},
   ...
  ]
 },
 ...
];
```

我们可以遍历这个嵌套数组，并依次连接年份组，每个组在我们的时空中由一列指示器表示。

我们可以利用 D3 的`group`实用方法之一来按年份对诺贝尔奖进行分组。`group`接受一个数据数组，并返回一个按回调函数中指定的属性分组的对象，在我们的例子中是奖项的年份。因此我们像这样按年份对条目进行分组：

```javascript
 let nestDataByYear = function (entries) {
    let yearGroups = d3.group(entries, d => d.year) 
	// ...
  }
```

![1](img/#ch18.xhtml_co_visualizing_individual_prizes_CO7-1)

这里我们使用了现代 JavaScript 的 lambda 简写函数，等同于`function(d) { return d.year }`。

此分组返回以下形式的条目数组：

```json
[ // yearGroups
  {1913: [{year: 1913, ...}, {year: 1913, ...}, ...]},
  {1921: [{year: 1921, ...}, {year: 1921, ...}, ...]},
  ...
]
```



现在，为了将这个映射转换为所需的键值对象数组，我们将利用 JavaScript 的 `Array` 对象及其 `from` 方法。我们传入 `yearGroups` 映射和一个转换函数，该函数以 `[key, values]` 数组的形式接收各个分组，并将其转换为 `{key: key, values: values}` 对象。我们再次使用[解构赋值语法](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)来映射我们的键和值。

```
let keyValues = Array.from(yearGroups, [key, values] => {key, values})
```

我们现在拥有了所需的函数，可以将筛选后的获奖条目按年份分组，并转换为所需的键值形式：

```
nbviz.nestDataByYear = function (entries) {
  let yearGroups = d3.group(entries, (d) => d.year);
  let keyValues = Array.from(yearGroups, ([key, values]) => {
    let year = key;
    let prizes = values;
    prizes = prizes.sort(
      (p1, p2) => (p1.category > p2.category ? 1 : -1)); 
    return { key: year, values: prizes };
  });
  return keyValues;
};
```

![1](img/#ch18.xhtml_co_visualizing_individual_prizes_CO8-1)

我们使用 JavaScript 数组的 [sort 方法](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)按类别字母顺序对奖项进行排序。这将使逐年比较变得更容易。`sort` 方法期望一个正数或负数数值，我们通过布尔值的字母数字字符串比较来生成这个值。

# 使用嵌套数据连接添加获奖者

在上一章的“组合柱状图”部分，我们看到了 D3 较新的 `join` 方法如何轻松地将数据变化（在该例中是按国家划分的奖项数量）与该数据的可视化（在该例中是柱状图中的条形）同步起来。我们的按年份获奖者图表本质上是一个柱状图，其中各个条形由奖项（圆形标记）表示。现在，我们将看到如何通过使用两次数据连接和上一节生成的嵌套数据集轻松实现这一点。

嵌套数据首先从 `onDataChange` 传递到我们时间图表的 `updateTimeChart` 方法。然后，我们使用第一次数据连接来创建年份分组，使用我们的序数 x 比例尺（将年份映射到像素位置，参见[待添加链接]）对其进行定位，并按年份命名。

```
nbviz.updateTimeChart = function (data) {

  let years = svg.selectAll('.year').data(data, d => d.key) 

  years
    .join('g') 
    .classed('year', true)
    .attr('name', d => d.key)
    .attr('transform', function (year) {
      return 'translate(' + xScale(+year.key) + ',0)'
    })
    //...
}
```

![1](img/#ch18.xhtml_co_visualizing_individual_prizes_CO9-1)

我们希望通过年份键（而不是默认的数组索引）将年份数据连接到其对应的列，因为如果我们的嵌套数组中存在年份间隔（对于用户选择的数据集通常如此），数组索引会发生变化。

![2](img/#ch18.xhtml_co_visualizing_individual_prizes_CO9-2)

我们的第一次数据连接使用键值数组按年份生成圆形条形分组。

让我们使用 Chrome 的 Elements 选项卡查看我们从第一次数据连接所做的更改。图 18-3 显示我们的年份分组整齐地嵌套在其父图表分组中。

![dpj2 1803](img/dpj2_1803.png)

###### 图 18-3\. 在第一次数据连接中创建年份分组的结果

让我们检查一下嵌套数据是否已正确绑定到其对应的年份分组。在图 18-4 中，我们通过年份名称选择一个分组元素并检查它。如要求所示，正确的数据已按年份绑定，显示了 1901 年六位诺贝尔奖得主的数据对象数组。

![dpj2 1804](img/dpj2_1804.png)

###### 图 18-4\. 使用 Chrome 控制台检查第一次数据连接的结果

将年份分组数据连接到其对应的分组后，我们现在可以将这些值连接到代表每年的圆形标记分组。我们需要做的第一件事是选择所有带有我们刚刚添加的键值数据的年份分组，并将值数组（该年份的奖项）绑定到一些 *winner* 占位符上，这些占位符很快将与一些圆形标记连接。这通过以下 D3 调用实现：

```
let winners = svg
      .selectAll('.year')
      .selectAll('circle') 
      .data(
        d => d.values, 
        d => d.name    
      );
```

![1](img/#ch18.xhtml_co_visualizing_individual_prizes_CO10-1)

我们将为值数组中的每个奖项创建一个圆形标记。

![2](img/#ch18.xhtml_co_visualizing_individual_prizes_CO10-2)

我们将使用值数组通过 D3 的 join 创建圆形。

![3](img/#ch18.xhtml_co_visualizing_individual_prizes_CO10-3)

我们使用一个可选的键通过名称跟踪圆形/获奖者——这将对过渡效果很有用，正如我们稍后将看到的。

现在我们已经用获奖条目数据创建了 *circle* 占位符，剩下的就是使用 D3 的 `join` 方法将它们连接到圆形。这将跟踪数据的任何变化，并确保圆形的创建和销毁同步进行。其余所需的简洁代码如下：

##### 示例 18-4\. 第二次数据连接以生成奖项的圆形指示器

```
winners
    .join((enter) => {
      return enter.append('circle') 
               .attr('cy', height)
    })
    .attr('fill', function (d) {
      return nbviz.categoryFill(d.category) 
    })
    .attr('cx', xScale.bandwidth() / 2) 
    .attr('r', xScale.bandwidth() / 2)
    .attr("cy", (d, i) => yScale(i));
```

![1](img/#ch18.xhtml_co_visualizing_individual_prizes_CO11-1)

使用自定义的 *enter* 方法来追加任何需要的新圆形，并给它们一个默认的 y 位置（对于 SVG，y 向下）在图表底部。

![2](img/#ch18.xhtml_co_visualizing_individual_prizes_CO11-2)

一个小的辅助方法根据奖项类别返回颜色。

![3](img/#ch18.xhtml_co_visualizing_individual_prizes_CO11-3)

年份分组已经具有正确的 x 位置，因此我们只需要使用条形的带宽来设置半径并将圆形居中在条形中间。y 比例尺用于通过获奖者数组中的索引 `i` 设置条形的高度。

示例 18-4 中的代码完成了构建我们奖项时间图表的工作，如果需要，会创建新的指示器圆形，并将它们与任何现有的圆形一起放置在正确的位置，由它们的数组索引指定（参见图 18-5）。

![dpj2 1805](img/dpj2_1805.png)

###### 图 18-5\. 我们成功的第二次数据连接的结果

尽管我们已经制作了一个完全可用的时间线，它将响应用户驱动的数据变化，但过渡有点生硬且缺乏吸引力。^(2) 现在让我们看看 D3 强大功能的一个绝佳演示：添加两行代码如何能在我们的时间线状态变化时带来相当酷的视觉效果。

=== 一点过渡的闪光

目前的情况是，当用户选择一个新数据集时，^(3) [待添加链接]中的更新模式会立即设置相关圆形的位置。我们现在想要做的是为这个重新定位添加动画，在几秒钟内使其平滑过渡。

任何用户驱动的筛选要么会留下一些现有的指示器（例如，当我们从所有类别中只选择化学奖项时），要么会添加一些新的指示器（例如，将我们的类别从物理更改为化学），或者两者兼而有之。一个边缘情况是筛选后什么都没有留下（例如，选择女性经济学获奖者）。这意味着我们需要决定现有指示器应该做什么，以及如何为新指示器的定位添加动画。



图 18-6 展示了我们希望在选择现有数据子集时发生的情况，在本例中，即过滤所有诺贝尔奖，仅保留物理学获奖者。当用户选择物理学类别时，除物理学指标外的所有其他指标都将通过 `exit` 和 `remove` 方法被移除。同时，现有的物理学指标将开始一个为期两秒的过渡动画，从当前位置移动到由其数组索引决定的最终位置。

![dpj2 1806](img/dpj2_1806.png)

###### 图 18-6. 选择现有数据子集时的过渡效果

你可能会惊讶地发现，这两种视觉效果——将现有条形平滑地移动到新位置，以及让任何新条形从图表底部生长出来——只需在现有代码中添加两行即可实现。这充分证明了 D3 数据连接概念及其成熟设计的强大之处。

为了实现所需的过渡效果，我们在设置圆形标记的 y 位置（`cy` 属性）之前，添加了对 `transition` 和 `duration` 方法的调用。这些方法平滑了圆形的重新定位，使其在两秒（2000 毫秒）内缓动到位：

```
winners
   .join((enter) => {
     return enter.append('circle').attr('cy', height) 
   })
   .attr('fill', function (d) {
     return nbviz.categoryFill(d.category)
   })
   .attr('cx', xScale.bandwidth() / 2)
   .attr('r', xScale.bandwidth() / 2)
   .transition() 
   .duration(2000)
   .attr("cy", (d, i) => yScale(i));
```

![1](img/#ch18.xhtml_co_visualizing_individual_prizes_CO12-1)

任何新的圆形都从图表底部开始。

![2](img/#ch18.xhtml_co_visualizing_individual_prizes_CO12-2)

所有圆形在 2000 毫秒的持续时间内缓动到其 y 位置。

如你所见，D3 使得为数据过渡添加酷炫的视觉效果变得非常容易。这证明了其坚实的理论基础。我们现在拥有了完整的响应时间线图表，它能平滑地响应用户发起的数据变化。

## 更新条形图

当时间图表模块被导入时，它会向核心模块的回调函数数组中追加一个回调函数。当数据因用户交互而更新时，此回调函数被调用，并使用按年份嵌套的新国家数据更新时间图表。

```
nbviz.callbacks.push(() => { 
  let data = nbviz.nestDataByYear(nbviz.countryDim\
              .top(Infinity))
  updateTimeChart(data)
})
```

![1](img/#ch18.xhtml_co_visualizing_individual_prizes_CO13-1)

当数据更新时，此匿名函数在核心模块中被调用。

# 总结

继第 17 章的条形图之后，本章扩展了更新模式，展示了如何对嵌套数据使用第二次数据连接来创建新颖的图表。必须强调的是，这种创建新颖可视化的能力是 D3 的巨大优势：你不受限于传统图表库的特定功能，而是可以实现对数据的独特转换。正如我们的诺贝尔奖条形图所示，构建常规的动态图表很容易，但 D3 允许你做得更多。

我们还看到了，一旦建立了稳固的更新模式，通过引人入胜的转换来使你的可视化变得生动是多么容易。

在下一章中，我们将使用 D3 令人印象深刻的拓扑库来构建诺贝尔奖可视化（Nobel-viz）的地图组件。

^(1) D3 有一些方便的刷子工具，可以轻松选择 x 轴或 y 轴的部分区域。结合过渡效果，这可以成为增加大数据集分辨率的一种引人入胜且直观的方式。参见[这个 bl.ocks.org 示例](http://bl.ocks.org/mbostock/1667367)。

^(2) 正如在“过渡”中所讨论的，从一个数据集到另一个数据集的视觉过渡既可以提供信息，又能为可视化增添连续感，使其更具吸引力。

^(3) 例如，按类别过滤奖项以仅显示物理学获奖者。

# 第 19 章. 使用 D3 进行地图绘制

构建和定制地图可视化是 D3 的核心优势之一。它拥有一些非常复杂的库，支持各种投影方式，从常用的墨卡托投影和正射投影，到更专业的投影，如 `conicEquidistant`。地图绘制似乎是 D3 核心开发者 Mike Bostock 和 Jason Davies 的某种执念，他们对细节的关注令人惊叹。如果你有地图绘制问题，D3 很可能能够完成所需的繁重工作。^(1) 在本章中，我们将使用我们的诺贝尔奖可视化（Nobel-viz）地图（图 19-1）来介绍 D3 的核心地图绘制概念。

![dpj2 1503](img/dpj2_1503.png)

###### 图 19-1. 本章的目标元素

## 可用地图

最流行的地理信息格式是老旧的 [Shapefile](https://en.wikipedia.org/wiki/Shapefile)，它是为地理信息系统（GIS）软件开发的。有许多免费和专有的桌面程序^(2) 可以操作和生成 Shapefile。

不幸的是，Shapefile 并非为 Web 设计，Web 更倾向于使用基于 JSON 的地图格式，并且要求小巧、高效的表示以限制带宽和相关延迟。

好消息是，有许多便捷的方法可以将 Shapefile 转换为我们首选的 TopoJSON 格式，^(3) 这意味着你可以在软件中操作你的 Shapefile，然后将其转换为适合 Web 的格式。寻找 Web 数据可视化地图的标准方法是首先寻找 TopoJSON 或 GeoJSON 版本，然后在更丰富的 Shapefile 池中搜索，最后作为备选方案，使用 Shapefile 或等效的编辑器自己制作。根据你打算进行的地图可视化程度，可能会有一个现成的解决方案。对于世界地图或大陆投影（例如流行的 Albers-USA）之类的东西，你通常可以找到多个具有不同精度级别的解决方案。

对于我们的诺贝尔地图，我们想要一个全球地图，至少显示所有 58 个诺贝尔奖获奖国家，并且几乎所有国家都有带标签的形状。幸运的是，D3 提供了许多示例世界地图，一个是 50 米网格分辨率，另一个是较小的 110 米分辨率地图。后者对于我们的相当粗略的要求来说已经足够了。^(4)

## D3 的地图数据格式

D3 使用两种基于 JSON 的几何数据格式：[GeoJSON](http://geojson.org/) 和 [TopoJSON](https://github.com/topojson/topojson/blob/master/README.md)，后者是 Mike Bostock 设计的 GeoJSON 扩展，用于编码拓扑。GeoJSON 更易于阅读，但在大多数情况下 TopoJSON 效率更高。通常，地图会转换为 TopoJSON 用于 Web 传输，因为文件大小是一个重要考虑因素。然后，TopoJSON 在浏览器中通过 D3 转换为 GeoJSON，以简化 SVG 路径创建、要素优化等。

#### 注意

[Stack Overflow](http://bit.ly/2621NJg) 上有一个关于 TopoJSON 和 GeoJSON 区别的很好总结。

现在让我们看看这两种格式。理解它们的基本结构很重要，付出一点努力会有回报，特别是当你的地图绘制工作变得更加雄心勃勃时。

### GeoJSON

GeoJSON 文件包含一个 `type` 对象，可以是 `Point`、`MultiPoint`、`LineString`、`MultiLineString`、`Polygon`、`MultiPolygon`、`GeometryCollection`、`Feature` 或 `FeatureCollection` 之一。类型成员值的大小写必须是[驼峰命名法](http://bit.ly/1V2p2Yr)，如这里所示。它们还可能包含一个 `crs` 成员，用于指定特定的坐标参考系统。



FeatureCollection 是最大的 GeoJSON 容器，包含多个区域的地图通常使用它来指定。FeatureCollection 包含一个 `features` 数组，其中的每个元素都是上一段所列类型的 GeoJSON 对象。

示例 19-1 展示了一个典型的 FeatureCollection，其中包含一个国家地图数组，这些地图的边界由多边形指定。

##### 示例 19-1. GeoJSON 地图数据格式

```
{
  "type": "FeatureCollection", 
  "features": [ 
    {
      "type": "Feature",
      "id": "AFG",
      "properties": {
        "name": "Afghanistan"
      },
      "geometry": { 
        "type": "Polygon",
        "coordinates": [
          [
            [
              61.210817, 
              35.650072
            ],
            [
              62.230651,
              35.270664
            ],
            ...
          ]
        ]
      }
    },
    ...
    {
      "type": "Feature",
      "id": "ZWE",
      "properties": {
        "name": "Zimbabwe"
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [
          [
            [...] ] ]
      }
    }
  ]
}
```

![1](img/#ch19.xhtml_co_mapping_with_d3_CO1-1)

每个 GeoJSON 文件包含一个具有类型并包含……的对象

![2](img/#ch19.xhtml_co_mapping_with_d3_CO1-2)

……一个 Feature 数组——在本例中是国家对象……

![3](img/#ch19.xhtml_co_mapping_with_d3_CO1-3)

……具有基于坐标的多边形几何形状。

![4](img/#ch19.xhtml_co_mapping_with_d3_CO1-4)

请注意，地理坐标以 [经度, 纬度] 对的形式给出，这与传统的地理定位顺序相反。这是因为 GeoJSON 使用 [X,Y] 坐标系。

尽管 GeoJSON 比 Shapefiles 更简洁，并且采用了首选的 JSON 格式，但地图编码中存在大量冗余。例如，共享边界被指定了两次，浮点坐标格式相当不灵活，并且对于许多任务来说过于精确。TopoJSON 格式旨在解决这些问题，并提供一种更高效的方式将地图传输到浏览器。

## TopoJSON

TopoJSON 由 Mike Bostock 开发，是 GeoJSON 的扩展，它编码拓扑结构，将几何图形从称为弧的共享线段池中拼接在一起。由于它们重用这些弧，TopoJSON 文件通常比其 GeoJSON 等效文件小 80%！此外，采用拓扑方法表示地图使得许多利用拓扑的技术成为可能。其中之一是保持拓扑形状的简化，^(5) 它可以在保留足够细节的同时消除 95% 的地图点。地图变形图和自动地图着色也得以实现。示例 19-2 展示了 TopoJSON 文件的结构。

##### 示例 19-2. 我们的 TopoJSON 世界地图结构

```
{
   "type": "Topology",   
   "objects":{           
      "countries":{
        "type": "GeometryCollection",
        "geometries": [{
        "_id":24, "arcs":[[6,7,8],[10,11,12]], ... 
      ...}]},
      "land":{...},
   },
   "arcs":[[[67002,72360],[284,-219],[209..]], /*<-- arc*/ number 0 
           [[70827,73379],[50,-165]], ...      /*<-- arc number 1*/
        ]
   "transform":{        
      "scale":[
         0.003600036...,
         0.001736468...,
       ],
       "translate":[
          -180,
          -90
       ]
   }
}
```

![1](img/#ch19.xhtml_co_mapping_with_d3_CO2-1)

TopoJSON 对象具有 Topology 类型，并且必须包含一个 `objects` 对象和一个 `arcs` 数组。

![2](img/#ch19.xhtml_co_mapping_with_d3_CO2-2)

在本例中，对象是 `countries` 和 `land`，两者都是由弧定义的 GeometryCollection。

![3](img/#ch19.xhtml_co_mapping_with_d3_CO2-3)

每个几何图形（在本例中定义一个国家形状）由多个弧路径定义，这些路径由 `arcs` 数组中按索引引用的连续弧组成 ![4](img/4.png)。

![4](img/#ch19.xhtml_co_mapping_with_d3_CO2-4)

用于构建对象的组件弧数组。弧通过索引引用。

![5](img/#ch19.xhtml_co_mapping_with_d3_CO2-5)

将位置量化为整数而非浮点数所需的数字。

如果你必须将 TopoJSON 格式获取到你的 Web 浏览器中，其较小的尺寸显然是一个巨大的优势。通常只有 GeoJSON 格式可用，因此能够将其转换为 TopoJSON 是一项便捷的技能。D3 提供了一个小型命令行工具来完成这项工作。名为 `geo2topo`，它是 TopoJSON 包的一部分，可以通过 node 安装。

## 将地图转换为 TopoJSON

你可以通过 node 仓库安装 TopoJSON（参见第 1 章），使用 `-g` 标志进行全局^(6)安装。

```
$ npm install -g topojson
```

安装 `topojson` 后，将现有的 GeoJSON 转换为 TopoJSON 非常简单。这里我们从命令行对 GeoJSON 文件 *geo_input.json* 调用 `geo2topo`，并指定输出文件 *topo_output.json*：

```
$ geo2topo -o topo_output.json geo_input.json
```

或者，你可以将结果通过管道输出到文件：

```
$ geo2topo geo_input.json > topo_output.json
```

`geo2topo` 有许多有用的选项，例如量化，它允许你指定地图的精度。尝试这个选项可以生成一个更小的文件，而质量几乎没有可察觉的降低。量化是一个类似的选项，允许你权衡细节和文件大小。你可以在 [geo2topo 命令行参考](https://github.com/topojson/topojson-server/blob/master/README.md#command-line-reference)中查看完整规范。如果你想以编程方式转换地图文件，有一个方便的 Python 库可以完成这项工作，*topojson.py*。你可以在 [GitHub](https://github.com/mattijn/topojson) 上找到它。

现在我们已经将地图数据转换为轻量、高效、针对 Web 优化的格式，让我们看看如何使用 JavaScript 将其转换为交互式 Web 地图。

# D3 Geo、投影和路径

D3 有一个客户端 `topojson` 库，专门用于处理 TopoJSON 数据。它将优化的、基于弧的 TopoJSON 转换为基于坐标的 GeoJSON，准备好由 D3 的 `projection` 和 `path` 对象（位于 `d3.geo` 库中）进行操作。

示例 19-3 展示了从 TopoJSON *world-100m.json* 地图中提取我们诺贝尔地图所需的 GeoJSON 特征的过程。这为我们提供了代表国家及其边界的基于坐标的多边形。

为了从刚刚传输到浏览器的 TopoJSON `world` 对象中提取所需的 GeoJSON 特征，我们使用 `topojson` 的 `feature` 和 `mesh` 方法。`feature` 返回指定对象的 GeoJSON Feature 或 FeatureCollection，而 `mesh` 返回代表指定对象网格的 GeoJSON MultiLineString 几何对象。

`feature` 和 `mesh` 方法的第一个参数是 TopoJSON 对象，第二个参数是对我们要提取的特征的引用（在示例 19-3 中是 `land` 和 `countries`）。在我们的世界地图中，`countries` 是一个 FeatureCollection，包含一个国家 `features` 数组（示例 19-3，![2](img/2.png)）。

`mesh` 方法有第三个参数，它指定一个过滤函数，该函数以共享网格弧的两个几何对象（`a` 和 `b`）作为参数。如果弧是未共享的，那么 `a` 和 `b` 是相同的，这允许我们过滤掉世界地图中的外部边界（示例 19-3，![3](img/3.png)）。

##### 示例 19-3. 提取我们的 TopoJSON 特征



```
// nbviz_main.mjs
import { initMap } from './nbviz_map.mjs'

Promise.all([
   d3.json('static/data/world-110m.json'), 
   d3.csv('static/data/world-country-names-nobel.csv'),
   // ...
 ]).then(ready)

function ready([worldMap, countryNames, countryData, winnersData]) {
    // ...
    nbviz.initMap(worldMap, countryNames)
}
// nbviz_map.mjs
export let initMap = function (world, names) {
    // 从 topojson 特征中提取的 geojson 对象
    let land = topojson.feature(world, world.objects.land)
    let countries = topojson
	                .feature(world, world.objects.countries)
	                .features 
    let borders = topojson.mesh(world,
				                        world.objects.countries,
                                function (a, b) {
										              return a !== b 
                                })
    // ...
}
```

![1](img/#ch19.xhtml_co_mapping_with_d3_CO3-1)

使用 D3 的辅助函数加载地图数据，并将其传递给`ready`函数以启动地图图表。

![2](img/#ch19.xhtml_co_mapping_with_d3_CO3-2)

使用`topojson`从 TopoJSON 数据中提取我们所需的特征，并以 GeoJSON 格式交付。

![3](img/#ch19.xhtml_co_mapping_with_d3_CO3-3)

过滤出仅国家间共享的内部边界。如果一条弧线仅被一个几何体（在此例中为一个国家）使用，则`a`和`b`是相同的。

D3 中的地图呈现通常遵循一个标准模式。我们首先使用 D3 众多且多样的替代方案之一创建一个 D3 `projection`（投影）。然后，我们使用这个`projection`创建一个`path`（路径）。这个`path`随后被用于将我们从 TopoJSON 对象中提取的特征和网格转换为在浏览器窗口中显示的 SVG 路径。现在，让我们来探讨 D3 `projection`这个丰富的主题。

## 投影

自人们认识到地球是一个球体以来，地图的主要挑战可能一直是如何将三维的地球或其重要部分以二维形式呈现。1569 年，佛兰芒地图学家杰拉杜斯·墨卡托通过从地球中心向重要边界坐标延伸线条，然后将它们投影到周围的圆柱体上，巧妙地解决了这个问题。这种方法有一个有用的特性，即表示恒定航线的线（称为*恒向线*）被表示为直线段，这对于使用该地图的航海导航员来说是一个非常有用的特性。不幸的是，投影过程会扭曲距离和大小，随着从赤道向两极移动，比例尺会放大。因此，巨大的非洲大陆在地图上看起来并不比格陵兰岛大多少，而实际上它的面积大约是格陵兰岛的 14 倍。

所有的投影，就像墨卡托投影一样，都是一种折衷方案。D3 的伟大之处在于，丰富的选择意味着人们可以平衡这些折衷，为工作找到合适的投影。^(7) 图 19-2 展示了我们诺贝尔地图的一些替代`projection`，包括最终可视化中选择的等距矩形投影。约束条件是在矩形窗口内显示所有诺贝尔奖获奖国家，并尝试最大化可用空间，特别是在欧洲，那里有许多地理面积较小但相对获得较多奖项的国家。

![dpj2 1902](img/dpj2_1902.png)

###### 图 19-2\. 诺贝尔地图的一些替代地图投影

要创建 D3 `projection`，只需使用适用的`d3.geo`方法之一：

```
let projection = d3.geoEquirectangular()
// ...
```

D3 `projection`有许多有用的方法。通常使用`translate`方法将地图平移容器宽度和高度的一半，覆盖默认值[480, 250]。你还可以设置精度，这会影响`projection`中使用的*自适应重采样*程度。自适应重采样是一种巧妙的技术，可以在提高投影线精度的同时保持高效。^(8) 地图的比例尺及其中心的经度和纬度可以通过`scale`和`center`方法设置。

将`projection`方法组合在一起，以下代码是我们诺贝尔可视化世界等距矩形地图所使用的代码。请注意，它是经过手动调整以最大化诺贝尔奖获奖国家的空间。两极被截断，因为北极和南极都没有获奖者（注意等距矩形地图假设宽度/高度比为 2）：

```
let projection = d3.geoEquirectangular()
    .scale(193 * (height/480)) 
    .center([15,15]) 
    .translate([width / 2, height / 2])
    .precision(.1);
```

![1](img/#ch19.xhtml_co_mapping_with_d3_CO4-1)

略微放大；默认高度为 480，比例尺为 153。

![2](img/#ch19.xhtml_co_mapping_with_d3_CO4-2)

中心位于东经 15 度，北纬 15 度。

定义了我们的等距矩形`projection`后，让我们看看如何使用它来创建`path`，而`path`又将用于创建 SVG 地图。

## 路径

一旦你为地图确定了合适的`projection`，你就用它来创建一个 D3 地理`path`生成器，这是 SVG `path`生成器（`d3.svg.path`）的一个专门变体。这个`path`接受任何 GeoJSON 特征或几何对象，例如 FeatureCollection、Polygon 或 Point，并返回用于`d`元素的 SVG 路径数据字符串。例如，使用我们的地图`borders`对象，描述`MultiLineString`的地理边界坐标被转换为 SVG 的路径坐标。

通常，我们一次性创建`path`并设置其`projection`：

```
var projection = d3.geoEquirectangular()
// ...

var path = d3.geoPath()
             .projection(projection);
```

通常，我们使用`path`作为函数来生成 SVG 路径的`d`属性，使用通过`datum`方法绑定的 GeoJSON 数据（用于绑定单个对象——而非数组——是`data([object])`的简写）。因此，要使用我们刚刚使用`topojson.mesh`提取的边界数据来绘制国家边界，我们使用以下代码：

```
// 边界标记
svg.insert("path", ".graticule") 
    .datum(borders)
    .attr("class", "boundary")
    .attr("d", path);
```

![1](img/#ch19.xhtml_co_mapping_with_d3_CO5-1)

我们希望将边界 SVG 插入到地图经纬网（网格）覆盖层之前（下方）。

图 19-3 展示了从 Chrome 控制台输出的 TopoJSON `borders`对象（从我们的世界地图数据中提取）以及由我们的 D3.geo `path`使用等距矩形`projection`生成的路径。

![dpj2 1903](img/dpj2_1903.png)

###### 图 19-3\. 路径生成器，从几何体到 SVG 路径

地理路径生成器是 D3 地图呈现的支柱。我建议尝试不同的`projection`和简单的几何体来感受一下，探索在[bl.ocks.org](http://bl.ocks.org/mbostock)上找到的惊人数量的示例以及[D3 的 GitHub 页面](https://github.com/d3/d3-geo-projection/)上的文档，并查看这个[很棒的小演示](http://bl.ocks.org/mbostock/3711652)。

现在，让我们看看你将在地图中使用的有用的`d3.geo`组件之一：`graticule`（或地图网格）。

## 经纬网

`d3-geo`的一个有用组件，也是我们诺贝尔地图中使用的一个组件，是`graticule`，它是地理形状生成器之一。^(9) 这创建了一个由经线（经度线）和纬线（纬度线）组成的全球网格，默认间距为 10 度。当我们的`path`应用于这个`graticule`时，它会生成一个适当投影的网格，如图 19-1 所示。



示例 19-4 展示了如何为你的地图添加 `经纬网`。请注意，如果你希望网格覆盖在地图路径之上，那么其 SVG 路径在 DOM 树中应位于地图路径之后。正如你将看到的，你可以使用 D3 的 `insert` 方法来强制执行此顺序。

##### 示例 19-4. 创建经纬网

```
var graticule = d3.geo.graticule()
                  .step([20, 20]); 

svg.append("path")
    .datum(graticule) 
    .attr("class", "graticule")
    .attr("d", path); 
```

![1](img/#ch19.xhtml_co_mapping_with_d3_CO6-1)

创建一个 `经纬网`，将网格间距设置为 20 度。

![2](img/#ch19.xhtml_co_mapping_with_d3_CO6-2)

注意 `datum` 是数据（`[graticule]`）的简写形式。

![3](img/#ch19.xhtml_co_mapping_with_d3_CO6-3)

使用 `path` 生成器接收 `经纬网` 数据并返回一个网格路径。

现在我们有了网格覆盖层，以及使用所需 `投影` 将地图文件转换为 SVG 路径的能力，让我们将这些元素组合起来。

# 组合元素

使用前面讨论的 `投影`、`path` 和 `经纬网` 组件，我们现在将创建基本地图。此地图旨在响应用户事件，高亮显示所选获奖者代表的国家，并在国家中心用一个填充的红色圆圈反映获奖者数量。我们将单独处理这个交互式更新。

示例 19-5 展示了构建基本全球地图所需的代码。它遵循现在应该熟悉的模式：从其 div 容器（id 为 `nobel-map`）获取 `mapContainer`，向其追加一个 `<svg>` 标签，然后继续添加 SVG 元素，在本例中是 D3 生成的地图路径。

我们的地图有固定的组件（例如，`投影` 和 `path` 的选择），这些组件不依赖于任何数据变化，并在初始化 `nbviz.initMap` 方法之外定义。`nbviz.initMap` 在使用来自服务器的数据初始化可视化时被调用。它接收 TopoJSON `world` 对象，并使用它与 `path` 对象一起构建基本地图。图 19-4 展示了结果。

##### 示例 19-5. 构建地图基础

```
// DIMENSIONS AND SVG
let mapContainer = d3.select('#nobel-map');
let boundingRect = mapContainer.node().getBoundingClientRect();
let width = boundingRect.width
    height = boundingRect.height;
let svg = mapContainer.append('svg');
// OUR CHOSEN PROJECTION
let projection = d3.geo.equirectangular()
    .scale(193 * (height/480))
    .center([15,15])
    .translate([width / 2, height / 2])
    .precision(.1);
// CREATE PATH WITH PROJECTION
let path = d3.geoPath().projection(projection);
// ADD GRATICULE
var graticule = d3.geoGraticule().step([20, 20]);
svg.append("path").datum(graticule)
    .attr("class", "graticule")
    .attr("d", path);
// A RADIUS SCALE FOR OUR CENTROID INDICATORS
var radiusScale = d3.scaleSqrt()
    .range([nbviz.MIN_CENTROID_RADIUS, nbviz.MAX_CENTROID_RADIUS]);
// OBJECT TO MAP COUNTRY NAME TO GEOJSON OBJECT
var cnameToCountry = {};
// INITIAL MAP CREATION, USING DOWNLOADED MAP DATA
export let initMap = function(world, names) { 
    // EXTRACT OUR REQUIRED FEATURES FROM THE TOPOJSON
    var land = topojson.feature(world, world.objects.land),
        countries = topojson.feature(world, world.objects.countries)
                      .features,
        borders = topojson.mesh(world, world.objects.countries,
                    function(a, b) { return a !== b; });
    // CREATE OBJECT MAPPING COUNTRY NAMES TO GEOJSON SHAPES
    var idToCountry = {};
    countries.forEach(function(c) {
        idToCountry[c.id] = c;
    });

    names.forEach(function(n) {
        cnameToCountry[n.name] = idToCountry[n.id]; 
    });
    // MAIN WORLD MAP
    svg.insert("path", ".graticule") 
        .datum(land)                 
        .attr("class", "land")
        .attr("d", path)
    ;
    // COUNTRY PATHS
    svg.insert("g", ".graticule")
        .attr("class", 'countries');
    // COUNTRIES VALUE-INDICATORS
    svg.insert("g")
        .attr("class", "centroids");
    // BOUNDARY LINES
    svg.insert("path", ".graticule")
        .datum(borders)
        .attr("class", "boundary")
        .attr("d", path);

};
```

![1](img/#ch19.xhtml_co_mapping_with_d3_CO7-1)

`world` TopoJSON 对象，包含国家特征，以及一个将国家名称与国家特征 id 关联起来的 `names` 数组（例如，`{id:36, name: "Australia"}`）。

![2](img/#ch19.xhtml_co_mapping_with_d3_CO7-2)

一个对象，如果给定国家名称键，将返回其对应的 GeoJSON 几何图形。

![3](img/#ch19.xhtml_co_mapping_with_d3_CO7-3)

注意，我们将此 `path` 插入在 `经纬网` 网格之前，以保持网格覆盖在最上层。

![4](img/#ch19.xhtml_co_mapping_with_d3_CO7-4)

使用 `datum` 将整个 `land` 对象分配给我们的 `path`。

![dpj2 1904](img/dpj2_1904.png)

###### 图 19-4. 基本地图

地图形状就位后，我们可以使用一点 CSS 来设置 图 19-4 的样式，为海洋添加浅蓝色，为陆地添加浅灰色。`经纬网` 是半透明的深灰色，国家边界是白色：

```
/* NOBEL-MAP STYLES */
#nobel-map {
    background: azure;
}

.graticule {
    fill: none;
    stroke: #777;
    stroke-width: .5px;
    stroke-opacity: .5;
}

.land {
    fill: #ddd;
}

.boundary {
    fill: none;
    stroke: #fff;
    stroke-width: .5px;
}
```

SVG 地图组装完成后，让我们看看如何使用获奖者数据集来绘制诺贝尔奖获奖国家以及表示获奖次数的红色指示器。

## 更新地图

我们的诺贝尔地图第一次更新发生在可视化初始化时。此时，所选数据集是未经过滤的，包含所有诺贝尔奖获奖者。随后，为了响应用户应用的筛选器（例如，所有化学奖获得者或来自法国的获奖者），数据集将发生变化，我们的地图也会随之改变以反映这一点。

因此，更新地图涉及向其发送一个诺贝尔奖获奖国家及其当前获奖数量的数据集，该数量取决于用户应用的筛选器。为此，我们使用一个 `updateMap` 方法：

```
let updateMap = function(countryData) { //...
                }
```

`countryData` 数组具有以下形式：

```
[
  {
   code: "USA",
   key: "United States",
   population: 319259000,
   value: 336 
  },
  // ... 56 more countries
]
```

![1](img/#ch19.xhtml_co_mapping_with_d3_CO8-1)

美国在当前所选数据集中的获奖者数量。

我们希望在将此数组发送给 D3 地图之前对其进行转换。以下代码完成了这项工作，提供了一个国家对象数组，这些对象具有 `geo`（国家的 GeoJSON 几何图形）、`name`（国家名称）和 `number`（该国的诺贝尔奖获奖者数量）属性。

```
let mapData = countryData
    .filter(d => d.value > 0) 
    .map(function(d) {
      return {
        geo: cnameToCountry[d.key], 
        name: d.key,
        number: d.value
      }
    });
```

![1](img/#ch19.xhtml_co_mapping_with_d3_CO9-1)

过滤掉没有获奖者的国家——我们只在地图上显示获奖国家。

![2](img/#ch19.xhtml_co_mapping_with_d3_CO9-2)

使用国家的键（在本例中是其名称）来检索其 GeoJSON 特征。

我们希望在获奖国家的中心显示一个红色圆形指示器，表示获奖次数。圆圈的面积应与获奖次数（绝对值或人均值）成正比，这意味着（根据圆面积 = π × 半径²）它们的半径应该是该获奖次数平方根的函数。D3 提供了一个方便的 `sqrt` 比例尺来满足这种需求，允许你设置一个定义域（本例中为最小和最大获奖次数）和一个范围（最小和最大指示器半径）。



让我们快速看一下 `sqrt` 比例尺的实际应用示例。在下面的代码中，我们设置了一个定义域在 0 到 100 之间、值域从 0 开始且最大面积为 25（5 × 5）的比例尺。这意味着用 50（值域的一半）调用该比例尺，应该返回最大面积一半的平方根（12.5）：

```javascript
var sc = d3.scaleSqrt().domain([0, 100]).range([0, 5]);
sc(50) // 返回 3.5353...，即 12.5 的平方根
```

为了创建我们的指标半径比例尺，我们使用 `nbviz_core.js` 中指定的最大和最小半径来设置其值域，从而创建一个 `sqrt` 比例尺：

```javascript
var radiusScale = d3.scaleSqrt()
    .range([nbviz.MIN_CENTROID_RADIUS,
    nbviz.MAX_CENTROID_RADIUS]);
```

为了获取我们比例尺的定义域，我们使用这个 `mapData` 来获取每个国家的最大获奖者数量，并将该值作为定义域的上限，下限设为 `0`：

```javascript
var maxWinners = d3.max(mapData.map(d => d.number))
// 值-指标比例尺的定义域
radiusScale.domain([0, maxWinners]);
```

为了将我们的国家形状添加到现有地图上，我们将 `mapData` 绑定到 `countries` 组中类为 `country` 的选择集上，并实现一个更新模式（参见“使用数据更新 DOM”）来首先添加 `mapData` 所需的任何国家形状。我们没有移除未绑定的国家路径，而是使用 CSS 的 `opacity` 属性使绑定的国家可见，未绑定的不可见。使用两秒的过渡效果使这些国家适当地淡入淡出。示例 19-6 展示了这个更新模式。

##### 示例 19-6\. 更新国家形状

```javascript
let countries = svg
   .select('.countries').selectAll('.country')
   .data(mapData, d => d.name)
// 使用数据连接使选定的国家可见
// 并在 TRANS_DURATION 毫秒内淡入
 countries
   .join(
     (enter) => {
       return enter
         .append('path') 
		 .attr('d', function (d) {
		     return path(d.geo)
         })
         .attr('class', 'country')
         .attr('name', d => d.name)
         .on('mouseenter', function (event, d) { 
           d3.select(this).classed('active', true)
         })
         .on('mouseout', function (d) {
           d3.select(this).classed('active', false)
         })
     },
     (update) => update,
     (exit) => { 
       return exit
         .classed('visible', false)
         .transition()
         .duration(nbviz.TRANS_DURATION)
         .style('opacity', 0)
     }
   )
   .classed('visible', true)
   .transition() 
   .duration(nbviz.TRANS_DURATION)
   .style('opacity', 1)
```

![1](img/#ch19.xhtml_co_mapping_with_d3_CO10-1)

使用 geo-json 数据和我们的 `path` 对象创建国家地图形状。

![2](img/#ch19.xhtml_co_mapping_with_d3_CO10-2)

UI 占位符，在鼠标悬停时将 SVG 路径设置为 `active` 类。注意，我们这里使用了 `function` 关键字，而不是通常的箭头函数简写（`⇒`）。这是因为我们希望使用 D3 通过 `this` 关键字访问鼠标进入的 DOM 元素（地图区域），而箭头函数中无法使用 `this`。

![3](img/#ch19.xhtml_co_mapping_with_d3_CO10-3)

一个自定义的 `exit` 函数，在 2000（`TRANS_DURATION`）毫秒内将国家形状淡出（将透明度设置为 0）。

![4](img/#ch19.xhtml_co_mapping_with_d3_CO10-4)

任何新国家在 2000（`TRANS_DURATION`）毫秒内淡入（透明度为 1）。

请注意，我们为新进入的国家添加了一个 CSS `country` 类，将其颜色设置为浅卡其绿色。除此之外，鼠标事件用于在光标悬停时将国家类设置为 `active`，并用更深的绿色突出显示它。以下是 CSS 类：

```css
.country{
    fill: rgb(175, 195, 186); /* 浅绿色 */
}

.country.active{
    fill: rgb(155, 175, 166); /* 深绿色 */
}
```

示例 19-6 中展示的更新模式将平滑地从旧数据集过渡到新数据集，这些新数据集是响应用户应用的过滤器而生成的，并传递给 `updateMap`。我们现在需要做的就是添加类似的响应式填充圆形指标，以活动国家为中心，并反映其当前值，即其诺贝尔奖获得数量的绝对或相对（人均）度量。

# 添加值指标

为了添加我们的圆形值指标，我们希望有一个与用于创建国家 SVG 路径的更新模式相对应的模式。我们希望绑定到 `mapData` 数据集，并相应地追加、更新和移除我们的指标圆圈。与国家形状一样，我们将调整指标的透明度以将其添加到地图或从地图中移除。

指标需要放置在各自国家的中心。D3 的 `path` 生成器提供了许多用于处理 GeoJSON 几何图形的实用方法。其中之一是质心，它计算指定要素的投影质心：

```javascript
// 给定国家的 GeoJSON (country.geo)
// 计算中心的 x, y 坐标
var center = path.centroid(country.geo);
// center = [x, y]
```

虽然 `path.centroid` 通常做得相当好，并且对于标记形状、边界等非常有用，但它可能会产生奇怪的结果，特别是对于高度凹陷的几何图形。幸运的是，我们在“获取诺贝尔数据可视化的国家数据”中存储的世界国家数据包含了所有诺贝尔奖国家的中心坐标。

我们将首先编写一个小方法，根据 `mapData` 对象检索这些坐标：

```javascript
var getCentroid = function(d) {
    var latlng = nbviz.data.countryData[d.name].latlng; 
    return projection([latlng[1], latlng[0]]); 
};
```

![1](img/#ch19.xhtml_co_mapping_with_d3_CO11-1)

通过名称获取我们国家中心的纬度和经度，使用存储的世界国家数据。

![2](img/#ch19.xhtml_co_mapping_with_d3_CO11-2)

使用我们的等距圆柱投影将这些坐标转换为 SVG 坐标。

如示例 19-7 所示，我们将 `mapData` 绑定到我们在示例 19-5 中添加的 `centroids` 组中所有类为 `centroid` 的元素的选择集。数据通过 `name` 键进行绑定。

##### 示例 19-7\. 向诺贝尔国家的质心添加获奖数量指标

```javascript
let updateMap = function(countryData) {
//...
  // 使用 NAME 键绑定地图数据
  let centroids = svg
     .select('.centroids').selectAll('.centroid')
     .data(mapData, d => d.name) 
  // 将数据连接到圆形指标
  centroids
    .join(
      (enter) => {
        return enter
          .append("circle")
          .attr("class", "centroid")
          .attr("name", (d) => d.name)
          .attr("cx", (d) => getCentroid(d)[0]) 
          .attr("cy", (d) => getCentroid(d)[1])
      },
      (update) => update,
      (exit) => exit.style("opacity", 0)
    )
    .classed("active",
      (d) => d.name === nbviz.activeCountry)
    .transition()
    .duration(nbviz.TRANS_DURATION) 
    .style("opacity", 1)
    .attr("r", (d) => radiusScale(+d.number))
};
```

![1](img/#ch19.xhtml_co_mapping_with_d3_CO12-1)

使用 `name` 键将地图数据绑定到质心元素。

![2](img/#ch19.xhtml_co_mapping_with_d3_CO12-2)

使用 `getCentroid` 函数返回国家中心地理坐标的像素位置。

![3](img/#ch19.xhtml_co_mapping_with_d3_CO12-3)

这个 2000 毫秒的过渡通过增加透明度使圆形标记淡入，同时过渡到其新的半径。

使用一些 CSS，我们可以使指标呈红色并略微透明，从而允许地图细节以及在欧洲密集区域的其他指标显示出来。如果用户通过 UI 栏上的国家过滤器选择了某个国家，它将被类设置为 `active` 并赋予金色色调。以下是实现此效果的 CSS：



```
.centroid{
    fill: red;
    fill-opacity: 0.3;
    pointer-events: none; 
}

.centroid.active {
    fill: goldenrod;
    fill-opacity: 0.6;
}
```

![1](img/#ch19.xhtml_co_mapping_with_d3_CO13-1)

这使得鼠标事件能够传递到圆圈下方的国家形状，用户仍然可以点击它们。

我们刚刚添加的活动质心指示器是我们诺贝尔奖地图的最后一个元素。现在让我们看看完整的文章。

# 我们完成的地图

有了国家和指示器更新模式，我们的地图应该能对用户驱动的筛选做出平滑的过渡响应。图 19-5 显示了选择经济学诺贝尔奖的结果。只有获奖国家保持高亮显示，并且数值指示器被调整大小，反映了美国在该类别的主导地位。

![dpj2 1905](img/dpj2_1905.png)

###### 图 19-5\. （左）显示包含完整诺贝尔数据集的地图；（右）按类别筛选奖项，显示经济学获奖者（以及美国经济学家的主导地位）

目前的地图本身不是交互式的，但当用户将鼠标悬停在特定国家上时，它会通过调用 `mouseenter` 和 `mouseout` 回调函数并添加或移除 `active` 类来显示。这些回调可以很容易地用于为地图添加更多功能，例如工具提示或将国家用作可点击的数据筛选器。现在让我们用这些来构建一个简单的工具提示，以显示鼠标悬停的国家和一些简单的奖项信息。

# 构建一个简单的工具提示

工具提示和其他交互式小部件是数据可视化工具通常被要求的东西，尽管它们可能变得相当复杂，特别是如果它们本身是交互式的（例如，鼠标悬停时出现的菜单），但有一些简单的技巧非常方便。在本节中，我将展示如何构建一个简单但非常有效的工具提示。图 19-6 显示了我们想要构建的内容。

![dpj2 1504](img/dpj2_1504.png)

###### 图 19-6\. 我们诺贝尔奖地图的一个简单工具提示

让我们回顾一下我们当前的 `countries` 更新，其中在数据连接期间添加了 `mouseenter` 和 `mouseout` 事件处理程序：

```
 // ENTER AND APPEND ANY NEW COUNTRIES
    countries.join((enter) => {
      return enter.append('path')
      // ...
        .on('mouseenter', function(d) {
            d3.select(this).classed('active', true);
        })
        .on('mouseout', function(d) {
            d3.select(this).classed('active', false);
        })
      })
    ;
```

为了给我们的地图添加工具提示，我们需要做三件事：

1.  在 HTML 中创建一个工具提示框，其中包含我们想要显示的信息的占位符——在这种情况下，是国家名称和所选奖项类别的获奖次数。

2.  当用户将鼠标移入一个国家时，在鼠标上方显示此 HTML 框，并在他们将鼠标移出时隐藏它。

3.  在显示时，使用绑定到鼠标下方国家的数据更新该框。

我们通过向诺贝尔奖可视化地图部分添加一个内容块来创建工具提示的 HTML，其 id 为 `map-tooltip`，一个 `<h2>` 标题用于其标题，一个 `<p>` 标签用于工具提示的文本：

```
<!-- index.xhtml  -->
      <!-- ...  -->
        <div id="nobel-map">
          <div id="map-tooltip">
            <h2></h2>
            <p></p>
          </div>
      <!-- ...  -->
```

我们还需要一些用于工具提示外观和感觉的 CSS，添加到我们的 `style.css` 文件中：

```
/* css/style.css */
/* MAP TOOLTIP */
#map-tooltip {
    position: absolute;
    pointer-events: none; 
    color: #eee;
    font-size: 12px;
    opacity: 0.7; /* a little transparent */
    background: #222;
    border: 2px solid #555;
    border-color: goldenrod;
    padding: 10px;
    left: -999px; 
}

#map-tooltip h2 {
    text-align: center;
    padding: 0px;
    margin: 0px;
}
```

![1](img/#ch19.xhtml_co_mapping_with_d3_CO14-1)

将 `pointer-events` 设置为 `none` 可以有效地让你点击工具提示下方的内容。

![2](img/#ch19.xhtml_co_mapping_with_d3_CO14-2)

最初，工具提示被隐藏在浏览器窗口的（虚拟）左侧很远的地方，使用一个大的负 x 索引。

有了我们的工具提示 HTML 和元素隐藏在浏览器窗口左侧（`left` 为 –9999 像素），我们只需要扩展我们的 `mousein` 和 `mouseout` 回调函数来显示或隐藏工具提示。当用户将鼠标移入一个国家时调用的 `mousein` 函数完成了大部分工作：

```
// ...
countries.join(
    (enter) => {
    .append('path')
    .attr('class', 'country')
    .on('mouseenter', function(event) {

        var country = d3.select(this);
        // don't do anything if the country is not visible
        if(!country.classed('visible')){ return; }

        // get the country data object
        var cData = country.datum();
        // if only one prize, use singular 'prize'
        var prize_string = (cData.number === 1)?
            ' prize in ': ' prizes in ';
        // set the header and text of the tooltip
        tooltip.select('h2').text(cData.name);
        tooltip.select('p').text(cData.number
            + prize_string + nbviz.activeCategory);
        // set the border color according to selected
        // prize category
        var borderColor =
          (nbviz.activeCategory === nbviz.ALL_CATS)?
            'goldenrod':
            nbviz.categoryFill(nbviz.activeCategory);
        tooltip.style('border-color', borderColor);

        var mouseCoords = d3.pointer(event); 
        var w = parseInt(tooltip.style('width')), 
            h = parseInt(tooltip.style('height'));
        tooltip.style('top', (mouseCoords[1] - h) + 'px'); 
        tooltip.style('left', (mouseCoords[0] - w/2) + 'px');

        d3.select(this).classed('active', true);
    })
    .on('mouseout', function (d) {
      tooltip.style('left', '-9999px') 
      d3.select(this).classed('active', false)
    })
  }, // ...
)
```

![1](img/#ch19.xhtml_co_mapping_with_d3_CO15-1)

D3 的 `pointer` 方法从 `event` 对象（这里，相对于父地图组）返回以像素为单位的鼠标坐标，我们可以用它来定位工具提示。

![2](img/#ch19.xhtml_co_mapping_with_d3_CO15-2)

我们获取工具提示框的计算宽度和高度，该框已调整以适应我们的国家标题和奖项字符串。

![3](img/#ch19.xhtml_co_mapping_with_d3_CO15-3)

我们使用鼠标坐标和工具提示框的宽度和高度来定位该框，使其水平居中并大致位于鼠标光标上方（宽度和高度不包括工具提示 `<div>` 周围的 10px 内边距）。

![4](img/#ch19.xhtml_co_mapping_with_d3_CO15-4)

当鼠标离开一个国家时，我们通过将其放置在地图的最左侧来隐藏工具提示。

编写了 `mouseenter` 回调函数后，我们现在只需要一个 `mouseout` 来通过将工具提示放置在浏览器窗口的最左侧来隐藏它：

```
countries.join(
    (enter) => {
    .append('path')
    .attr('class', 'country')
    .on('mouseenter', function(event) {
    // ...
    })
    .on('mouseout', function (d) {
      tooltip.style('left', '-9999px') 
      d3.select(this).classed('active', false)
    })
  }, // ...
)
```

![1](img/#ch19.xhtml_co_mapping_with_d3_CO16-1)

当鼠标离开该国家时，我们将工具提示移到最左侧，超出浏览器视口，并从该国家移除 `active` 类，使其恢复为默认的国家颜色。

随着 `mouseenter` 和 `mouseout` 函数协同工作，你应该会看到工具提示在需要时出现和消失，就像图 19-6 所示的那样。

## 更新地图



当地图模块被导入时，它会向核心模块的回调函数数组中追加一个回调函数。当数据因用户交互而更新时，会调用此回调函数，并使用新的国家数据更新柱状图：

```
nbviz.callbacks.push(() => { 
  let data = nbviz.getCountryData()
  updateMap(data)
})
```

![1](img/#ch19.xhtml_co_mapping_with_d3_CO17-1)

这个匿名函数在核心模块中数据更新时被调用。

现在我们已经构建了诺贝尔数据可视化的地图组件，让我们在继续展示用户输入如何驱动可视化之前，总结一下所学内容。

# 总结

D3 地图绘制是一个内容丰富的领域，包含多种多样的投影方式和大量用于处理几何图形的实用方法。但构建地图遵循一个相当标准的流程，正如本章所演示的：你首先选择投影方式——例如，墨卡托投影，或者常用于绘制美国地图的[阿尔伯斯圆锥投影](https://en.wikipedia.org/wiki/Albers_projection)。然后，你使用此投影创建一个 D3 `path` 生成器，它将 GeoJSON 要素转换为 SVG 路径，从而创建你所看到的地图。GeoJSON 通常是从更高效的 TopoJSON 数据中提取的。

本章还演示了使用 D3 交互式地高亮地图以及处理光标移动是多么容易。综合来看，所学的基本技能集应该能让你开始构建自己的地图可视化。

现在我们已经构建了所有基于 SVG 的图形元素，让我们看看 D3 与传统 HTML 元素配合得有多好，通过构建我们的获奖者列表和个人简介框来展示。

^(1) 例如，几何投影的数学原理可能很快变得复杂。

^(2) 我使用并强烈推荐开源的 [QGIS](http://www.qgis.org/en/site/)。

^(3) Python 的 `topojson.py` 和 TopoJSON 命令行程序。

^(4) 正如我们将看到的，它确实缺少我们的一些诺贝尔奖国家，但这些国家太小而无法点击，并且我们拥有它们中心的坐标，允许叠加视觉提示。

^(5) 请参阅 [*http://bost.ocks.org/mike/simplify/*](http://bost.ocks.org/mike/simplify/) 以获取一个非常酷的示例。

^(6) 通过全局安装，你可以在任何目录中使用 `geo2topo` 命令。

^(7) [D3 `projection` 的扩展集](https://github.com/d3/d3-geo-projection)是 D3 扩展的一部分，不在主 nbviz 中。

^(8) 请参阅 [*http://bl.ocks.org/mbostock/3795544*](http://bl.ocks.org/mbostock/3795544) 以获取一个很好的演示。

^(9) 请参阅 [D3 GitHub](https://github.com/d3/d3-geo#spherical-shapes) 以获取完整列表。

# 第 20 章. 可视化个人获奖者

我们希望我们的诺贝尔奖可视化（Nobel-viz）包含一个当前选定获奖者的列表和一个个人简介框（也称为 bio-box），以显示个人获奖者的详细信息（参见 图 20-1）。通过点击列表中的获奖者，用户可以在简介框中看到其详细信息。在本章中，我们将看到如何构建列表和简介框，当用户选择新数据（通过菜单栏过滤器）时如何重新填充列表，以及如何使列表可点击。

![dpj2 2001](img/dpj2_2001.png)

###### 图 20-1. 本章的目标元素

正如本章将演示的，D3 不仅用于构建 SVG 可视化。你可以将数据绑定到任何 DOM 元素，并使用它来更改其属性和属性或其事件处理回调函数。D3 的数据连接和事件处理（通过 `on` 方法实现）与常见的用户界面（如本章的可点击列表和选择框）配合得非常好。^(1)

让我们首先处理获奖者列表以及如何使用当前选定获奖者的数据集来构建它。

# 构建列表

我们使用一个包含年份、类别和名称列的 HTML `table` 来构建获奖者列表（参见 图 20-1）。此列表的基本框架在 Nobel-viz 的 *index.xhtml* 文件中提供：

```
<!DOCTYPE html>
<meta charset="utf-8">
<body>
...
    <div id="nobel-list">
      <h2>Selected winners</h2>
      <table>
        <thead>
          <tr>
            <th id='year'>Year</th>
            <th id='category'>Category</th>
            <th id='name'>Name</th>
          </tr>
        </thead>
        <tbody>
        </tbody>
      </table>
    </div>
...
</body>
```

我们将在 *style.css* 中使用一些 CSS 来设置此表格的样式，调整列的宽度和字体大小：

```
/* WINNERS LIST */
#nobel-list { overflow: scroll; overflow-x: hidden; } 

#nobel-list table{ font-size: 10px; }
#nobel-list table th#year { width: 30px }
#nobel-list table th#category { width: 120px }
#nobel-list table th#name { width: 120px }

#nobel-list h2 { font-size: 14px; margin: 4px;
text-align: center }
```

![1](img/#ch20.xhtml_co_visualizing_individual_winners_CO1-1)

`overflow: scroll` 会裁剪列表的内容（将其保持在我们的 `nobel-list` 容器内）并添加滚动条，以便我们可以访问所有获奖者。`overflow-x: hidden` 抑制添加水平滚动条。

为了创建列表，我们将为当前数据集中的每个获奖者向表格的 `<tbody>` 元素添加 `<tr>` 行元素（每列包含一个 `<td>` 数据标签），生成如下内容：

```
 ...
        <tbody>
          <tr>
            <td>2014</td>
            <td>Chemistry</td>
            <td>Eric Betzig</td>
          </tr>
          ...
        </tbody>
        ...
```

为了创建这些行，当应用程序初始化以及随后用户应用数据过滤器且获奖者列表发生变化时（参见 “基本数据流”），我们的中央 `onDataChange` 将调用 `updateList` 方法。`updateList` 接收的数据将具有以下结构：

```
// data =
[{
  name:"C\u00e9sar Milstein",
  category:"Physiology or Medicine",
  gender:"male",
  country:"Argentina",
  year: 1984
  _id: "5693be6c26a7113f2cc0b3f4"
 },
 ...
]
```

示例 20-1 展示了 `updateList` 方法。接收到的数据首先按年份排序，然后在移除任何现有行之后，用于构建表格行。

##### 示例 20-1. 构建选定获奖者列表

```
let updateList = function (data) {
  let tableBody, rows, cells
  // Sort the winners' data by year
  data = data.sort(function (a, b) {
    return +b.year - +a.year
  })
  // select table-body from index.xhtml
  tableBody = d3.select('#nobel-list tbody')
  // create place-holder rows bound to winners' data
  rows = tableBody.selectAll('tr').data(data)

  rows.join( 
    (enter) => {
      // create any new rows required
      return enter.append('tr').on('click', function (event, d) { 
        console.log('You clicked a row ' + JSON.stringify(d))
        displayWinner(d)
      })
    },
    (update) => update,
    (exit) => {
      return exit 
        .transition()
        .duration(nbviz.TRANS_DURATION)
        .style('opacity', 0)
        .remove()
    }
  )

  cells = tableBody 
    .selectAll('tr')
    .selectAll('td')
    .data(function (d) {
      return [d.year, d.category, d.name]
    })
  // Append data cells, then set their text
  cells.join('td').text(d => d) 
  // Display a random winner if data is available
  if (data.length) { 
    displayWinner(data[Math.floor(Math.random() * data.length)])
  }
}
```

![1](img/#ch20.xhtml_co_visualizing_individual_winners_CO2-1)



一个现在已熟悉的连接模式，使用绑定的获奖者数据来创建和更新列表项。

![2](img/#ch20.xhtml_co_visualizing_individual_winners_CO2-2)

当用户点击某一行时，这个点击处理函数会将绑定到该行的获奖者数据传递给一个 `displayWinner` 方法，该方法将相应地更新简介框。

![3](img/#ch20.xhtml_co_visualizing_individual_winners_CO2-3)

这个自定义的 `exit` 函数会在 2 秒的过渡期内淡出任何多余的行，将其不透明度降至零，然后移除它们。

![4](img/#ch20.xhtml_co_visualizing_individual_winners_CO2-4)

首先，我们使用获奖者的数据创建一个包含年份、类别和姓名的数据数组，该数组将用于创建行的 `<td>` 数据单元格…

![5](img/#ch20.xhtml_co_visualizing_individual_winners_CO2-5)

…然后我们将这个数组连接到行的数据单元格（`td`）并用它来设置它们的文本。

![6](img/#ch20.xhtml_co_visualizing_individual_winners_CO2-6)

每次数据更改时，我们都会从新数据集中随机选择一位获奖者，并在简介框中显示他或她。

当用户将光标移到我们获奖者表格的某一行上时，我们希望高亮显示该行，并将指针样式更改为 `cursor` 以指示该行可点击。这两个细节都通过以下添加到 `style.css` 文件中的 CSS 来解决：

```css
#nobel-list tr:hover{
    cursor: pointer;
    background: lightblue;
}
```

我们的 `updateList` 方法调用一个 `displayWinner` 方法，以便在点击行或数据更改时（随机选择）构建获奖者的简介框。现在让我们看看简介框是如何构建的。

# 构建简介框

简介框使用获奖者对象来填充一个小型传记的详细信息。简介框的 HTML 骨架在 `index.xhtml` 文件中提供，包含传记元素的内容块和一个 `readmore` 页脚，该页脚提供指向获奖者更多信息的维基百科链接：

```html
<!DOCTYPE html>
<meta charset="utf-8">
<body>
...
    <div id="nobel-winner">
      <div id="picbox"></div>
      <div id='winner-title'></div>
      <div id='infobox'>
        <div class='property'>
          <div class='label'>Category</div>
          <span name='category'></span>
        </div>
        <div class='property'>
          <div class='label'>Year</div>
          <span name='year'></span>
        </div>
        <div class='property'>
          <div class='label'>Country</div>
          <span name='country'></span>
        </div>
      </div>
      <div id='biobox'></div>
      <div id='readmore'>
        <a href='#'>Read more at Wikipedia</a></div>
    </div>
...
</body>
```

`style.css` 中的一点 CSS 设置了列表和简介框元素的位置，调整了它们内容块的大小，并提供了边框和字体细节：

```css
/* WINNER INFOBOX */

#nobel-winner {
    font-size: 11px;
    overflow: auto;
    overflow-x: hidden;
    border-top: 4px solid;
}

#nobel-winner #winner-title {
    font-size: 12px;
    text-align: center;
    padding: 2px;
    font-weight: bold;
}

#nobel-winner #infobox .label {
    display: inline-block;
    width: 60px;
    font-weight: bold;
}

#nobel-winner #biobox { font-size: 11px; }
#nobel-winner #biobox p { text-align: justify; }

#nobel-winner #picbox {
    float: right;
    margin-left: 5px;
}
#nobel-winner #picbox img { width:100px; }

#nobel-winner #readmore {
    font-weight: bold;
    text-align: center;
}
```

##### 示例 20-2. 更新选定获奖者的简介框

```javascript
let displayWinner = function (wData) {
  // store the winner's bio-box element
  let nw = d3.select('#nobel-winner')

  nw.select('#winner-title').text(wData.name)
  nw.style('border-color', nbviz.categoryFill(wData.category)) 

  nw.selectAll('.property span').text(function (d) { 
    var property = d3.select(this).attr('name')
    return wData[property]
  })

  nw.select('#biobox').html(wData.mini_bio)
  // Add an image if available, otherwise remove the old one
  if (wData.bio_image) { 
    nw.select('#picbox img')
      .attr('src', 'static/images/winners/' + wData.bio_image)
      .style('display', 'inline')
  } else {
    nw.select('#picbox img').style('display', 'none')
  }

  nw.select('#readmore a').attr( 
    'href',
    'http://en.wikipedia.org/wiki/' + wData.name
  )
}
```

![1](img/#ch20.xhtml_co_visualizing_individual_winners_CO3-1)

我们的 `nobel-winner` 元素有一个顶部边框（CSS：`border-top: 4px solid`），我们将根据获奖者的类别为其着色，使用在 `nbviz_core.js` 中定义的 `categoryFill` 方法。

![2](img/#ch20.xhtml_co_visualizing_individual_winners_CO3-2)

我们选择所有具有 `property` 类的 div 的 `<span>` 标签。它们的形式是 `<span name=`*`category`*`></span>`。我们使用 span 的 `name` 属性从诺贝尔获奖者数据中检索正确的属性，并用它来设置标签的文本。

![3](img/#ch20.xhtml_co_visualizing_individual_winners_CO3-3)

这里，如果可用，我们设置获奖者图像的 `src`（源）属性。如果图像不可用，我们使用图像标签的 `display` 属性将其隐藏（设置为 `none`），如果可用则显示它（默认的 `inline`）。

![4](img/#ch20.xhtml_co_visualizing_individual_winners_CO3-4)

我们获奖者的名字是从维基百科抓取的，可用于检索他们的维基百科页面。

## 更新获奖者列表

当导入详细信息（获奖者列表和简介）模块时，它会向核心模块的回调函数数组附加一个回调函数。当数据因用户交互而更新时，会调用此回调函数，并使用 Crossfilter 的国家维度用新的国家数据更新列表。

```javascript
nbviz.callbacks.push(() => { 
  let data = nbviz.countryDim.top(Infinity)
  updateList(data)
})
```

![1](img/#ch20.xhtml_co_visualizing_individual_winners_CO4-1)

这个匿名函数在核心模块中数据更新时被调用。

既然我们已经了解了如何通过允许用户显示获奖者的传记来为我们的诺贝尔可视化增添一点个性，让我们在继续查看菜单栏如何构建之前总结本章。

# 总结

在本章中，我们看到了如何使用 D3 来构建传统的 HTML 结构，而不仅仅是 SVG 图形。D3 在构建列表、表格等方面与显示圆圈或改变线条旋转一样得心应手。只要有变化的数据需要通过网页元素来反映，D3 很可能能够优雅而高效地解决问题。

涵盖了我们的获奖者列表和简介框后，我们已经看到了诺贝尔可视化中所有视觉元素是如何构建的。剩下的就是看看可视化菜单栏是如何构建的，以及它对数据集和奖项度量的更改如何被这些视觉元素所反映。

^(1) 我们将在第 21 章中介绍选择框（作为数据过滤器）。

# 第 21 章. 菜单栏



前面的章节展示了如何构建我们交互式诺贝尔奖可视化项目的视觉组件：一个按年份显示所有诺贝尔奖得主的时间图表、一个展示地理分布的地图、一个显示当前选中得主的列表，以及一个比较各国绝对获奖数和人均获奖数的条形图。在本章中，我们将了解用户如何通过使用选择器和按钮（参见图 21-1）与可视化进行交互，从而创建一个过滤后的数据集，该数据集随后会反映在视觉组件中。例如，在类别选择框中选择“物理学”，将仅在诺贝尔奖可视化（Nobel-viz）元素中显示物理学奖得主。我们菜单栏中的过滤器是累积的，因此我们可以，例如，只选择来自法国的女性化学家诺贝尔奖得主。^(1)

![dpj2 2101](img/dpj2_2101.png)

###### 图 21-1\. 本章的目标菜单栏

在接下来的章节中，我将向你展示如何使用 D3 构建菜单栏，以及如何使用 JavaScript 回调函数来响应用户驱动的变化。

# 使用 D3 创建 HTML 元素

许多人认为 D3 是创建由线条和圆形等图形基元组成的 SVG 可视化图表的专业工具。虽然 D3 在这方面非常出色（是最佳选择），但它同样擅长创建传统的 HTML 元素，如表格或选择框。对于像分层菜单这样复杂、数据驱动的 HTML 组合，D3 的嵌套数据连接是创建 DOM 元素和处理用户选择的回调函数的理想方式。

我们在第 20 章中看到，从选定的数据集中创建`table`行或用得主数据填充传记框的细节是多么容易。在本章中，我们将展示如何根据变化的数据集用选项填充选择器，以及如何将回调函数附加到用户界面元素（如选择器和单选框）上。

### 提示

如果你有稳定的 HTML 元素（例如，一个选项不依赖于变化数据的选择框），最好用 HTML 编写它们，然后使用 D3 附加任何需要处理用户输入的回调函数。与 CSS 样式一样，你应该尽可能使用原生 HTML。这使代码库更整洁，也更容易被其他开发者和非开发者理解。在本章中，我稍微放宽了这个规则来演示 HTML 元素的创建，但这基本上始终是正确的方法。

# 构建菜单栏

正如在“HTML 骨架”中讨论的，我们的 Nobel-viz 建立在 HTML `<div>`占位符之上，并用 JavaScript 和 D3 进行充实。如示例 21-1 所示，我们的菜单栏建立在`nobel-menu` `<div>`上，位于主图表容器上方，由三个选择器过滤器（按获奖者类别、性别和国家）和几个用于选择国家获奖指标（绝对数或人均数）的单选按钮组成。

##### 示例 21-1\. 菜单栏的 HTML 骨架

```
<!-- ... -->
<body>
<!-- ... -->
  <!-- 我们视觉组件的占位符 -->
    <div id="nbviz">
      <!-- 菜单栏开始 -->
      <div id="nobel-menu">
        <div id="cat-select">
          Category
          <select></select>
        </div>
        <div id="gender-select">
          Gender
          <select>
            <option value="All">All</option>
            <option value="female">Female</option>
            <option value="male">Male</option>
          </select>
        </div>
        <div id="country-select">
          Country
          <select></select>
        </div>
        <div id='metric-radio'>
          Number of Winners:&nbsp;
          <form>
            <label>absolute
              <input type="radio" name="mode" value="0" checked>
            </label>
            <label>per-capita
              <input type="radio" name="mode" value="1">
            </label>
          </form>
        </div>
      </div>
      <!-- 菜单栏结束 -->
  <div id='chart-holder'>
<!-- ... -->
</body>
```

现在，我们将依次添加 UI 元素，从选择器过滤器开始。

## 构建类别选择器

为了构建类别选择器，我们需要一个选项字符串列表。让我们使用*nbviz_core.js*中定义的`CATEGORIES`列表来创建这个列表：

```
import nbviz from './nbviz_core.mjs'

let catList = [nbviz.ALL_CATS].concat(nbviz.CATEGORIES) 
```

![1](img/#ch21.xhtml_co_the_menu_bar_CO1-1)

通过连接列表`['All Categories']`和列表`['Chemistry', 'Economics', … ]`，创建类别选择器的列表`['All Categories', 'Chemistry', 'Economics', … ]`。

我们现在将使用这个类别列表来制作选项标签。我们将首先使用 D3 获取`#cat-select`选择标签：

```
//...
    let catSelect = d3.select('#cat-select select');
```

有了`catSelect`，让我们使用标准的 D3 数据连接将我们的`catList`类别列表转换为 HTML `option`标签：

```
catSelect.selectAll('option')
   .data(catList)
   .join('option') 
   .attr('value', d => d) 
   .html(d => d);
```

![1](img/#ch21.xhtml_co_the_menu_bar_CO2-1)

数据绑定后，为每个`catList`成员追加一个`option`。

![2](img/#ch21.xhtml_co_the_menu_bar_CO2-2)

我们正在设置`option`的`value`属性和文本为一个类别（例如，`<option value="Peace">Peace</option>`）。

前面`append`操作的结果是以下`cat-select` DOM 元素：

```
<div id="cat-select">
  "Category "
  <select>
    <option value="All Categories">All Categories</option>
    <option value="Chemistry">Chemistry</option>
    <option value="Economics">Economics</option>
    <option value="Literature">Literature</option>
    <option value="Peace">Peace</option>
    <option value="Physics">Physics</option>
    <option value="Physiology or Medicine">
    Physiology or Medicine</option>
  </select>
</div>
```

现在我们有了选择器，可以使用 D3 的`on`方法附加一个事件处理回调函数，该函数在选择器更改时触发：

```
catSelect.on('change', function(d) {
        let category = d3.select(this).property('value'); 
        nbviz.filterByCategory(category); 
        nbviz.onDataChange(); 
    });
```

![1](img/#ch21.xhtml_co_the_menu_bar_CO3-1)

`this`是选择标签，其`value`属性是所选的类别选项。

![2](img/#ch21.xhtml_co_the_menu_bar_CO3-2)

我们调用*nbviz_core.js*中定义的`filterByCategory`方法，根据所选类别过滤我们的数据集。

![3](img/#ch21.xhtml_co_the_menu_bar_CO3-3)

`onDataChange`触发视觉组件的更新方法，这些方法将改变以反映我们新过滤的数据集。

图 21-2 是我们选择回调的示意图。选择“物理学”会调用附加到我们选择器 change 事件的匿名回调函数。此函数启动 Nobel-viz 视觉元素的更新。

![dpj2 2102](img/dpj2_2102.png)

###### 图 21-2\. 类别选择回调

在类别选择器的回调函数中，我们首先调用`filterByCategory`方法^(2)来仅选择物理学获奖者，然后调用`onDataChange`方法来触发所有视觉组件的更新。在适用的情况下，这些组件将反映变化后的数据。例如，地图上的分布圆形指示器将调整大小，对于没有诺贝尔物理学奖得主的国家，这些指示器将消失。

## 添加性别选择器

我们已经在*index.xhtml*中菜单栏的描述中添加了性别选择器及其选项的 HTML：



```
<!-- ... -->
<div id="gender-select">
  性别
  <select>
    <option value="All">全部</option>
    <option value="female">女性</option>
    <option value="male">男性</option>
  </select>
</div>
<!-- ... -->
```

我们现在需要做的就是选择性别`select`标签，并添加一个回调函数来处理用户的选择。我们可以使用 D3 的`on`方法轻松实现这一点：

```javascript
d3.select('#gender-select select')
    .on('change', function(d) {
        let gender = d3.select(this).property('value');
        if(gender === 'All'){
            nbviz.genderDim.filter(); 
        }
        else{
            nbviz.genderDim.filter(gender);
        }
        nbviz.onDataChange();
    });
```

![1](img/#ch21.xhtml_co_the_menu_bar_CO4-1)

不带参数调用性别维度的过滤器会重置它，以允许所有性别。

首先，我们选择选择器的选项值。然后，我们使用这个值来过滤当前数据集。最后，我们调用`onDataChange`来触发由新数据集引起的诺贝尔奖可视化组件的任何更改。

为了放置性别`select`标签，我们使用了一点 CSS，给它一个 20 像素的左边距：

```css
#gender-select{margin-left:20px;}
```

## 添加国家选择器

添加国家选择器比添加类别和性别选择器稍微复杂一些。诺贝尔奖按国家的分布有一个长尾（参见图 17-1），许多国家只有一两个奖项。我们可以在选择器中包含所有这些国家，但这会使选择器变得相当长且笨重。更好的方法是为单次和双次获奖国家添加分组，使选择选项的数量保持可控，并为图表添加一点叙事性，即小型获奖者随时间的分布，这可能说明诺贝尔奖分配趋势的变化。^(3)

为了添加我们的单次和双次获奖国家分组，我们需要交叉过滤的国家维度来获取按国家分组的大小。这意味着我们需要在诺贝尔奖数据集加载后创建国家选择器。为此，我们将其放在一个`nbviz.initUI`方法中，该方法在我们的主*nbviz_main.js*脚本中，在交叉过滤维度创建之后被调用（参见“使用交叉过滤器过滤数据”）。

以下代码创建了一个选择列表。拥有三个或更多获奖者的国家在“所有获奖者”选择项下方有自己的选择槽位。单次和双次获奖国家被添加到各自的列表中，如果用户从选择器的选项中选择“单次获奖国家”或“双次获奖国家”，这些列表将用于过滤数据集。

```javascript
export let initMenu = function() {
    let ALL_WINNERS = '所有获奖者';
    let SINGLE_WINNERS = '单次获奖国家';
    let DOUBLE_WINNERS = '双次获奖国家';

    let nats = nbviz.countrySelectGroups = nbviz.countryDim
        .group().all() 
        .sort(function(a, b) {
            return b.value - a.value; // 降序
        });

    let fewWinners = {1:[], 2:[]}; 
    let selectData = [ALL_WINNERS];

    nats.forEach(function(o) {
        if(o.value > 2){ 
            selectData.push(o.key);
        }
        else{
            fewWinners[o.value].push(o.key); 
        }
    });

    selectData.push(
        DOUBLE_WINNERS,
        SINGLE_WINNERS
    );
    //...
})
```

![1](img/#ch21.xhtml_co_the_menu_bar_CO5-1)

排序后的分组数组，形式为（`{key:"United States", value:336}, …`），其中`value`是来自该国家的获奖者数量。

![2](img/#ch21.xhtml_co_the_menu_bar_CO5-2)

一个包含列表的对象，用于存储单次和双次获奖者。

![3](img/#ch21.xhtml_co_the_menu_bar_CO5-3)

拥有超过两个获奖者的国家在`selectData`列表中拥有自己的槽位。

![4](img/#ch21.xhtml_co_the_menu_bar_CO5-4)

单次和双次获奖国家根据分组大小（值）为 1 或 2 被添加到各自的列表中。

现在我们有了`selectData`列表和相应的`fewWinners`数组，我们可以用它来创建国家选择器的选项。我们首先使用 D3 获取国家选择器的`select`标签，然后使用标准数据绑定向其添加选项：

```javascript
let countrySelect = d3.select('#country-select select');

countrySelect
    .selectAll("option")
    .data(selectData)
    .join("option")
    .attr("value", (d) => d)
    .html((d) => d);
```

随着`selectData`选项的添加，选择器看起来像图 21-3。

![dpj2 2103](img/dpj2_2103.png)

###### 图 21-3. 按国家选择奖项的选择器

现在我们需要的是一个回调函数，当选择一个选项时触发，按国家过滤我们的主数据集。以下代码展示了如何实现。首先，我们获取选择器的`value`属性（1），一个国家或`ALL_WINNERS`、`DOUBLE_WINNERS`或`SINGLE_WINNERS`之一。然后，我们构建一个国家列表，发送给我们的国家过滤方法`nbviz.filterByCountries`（在*nbviz_core.js*中定义）。

```javascript
countrySelect.on('change', function(d) {

        let countries;
        let country = d3.select(this).property('value');

        if(country === ALL_WINNERS){ 
            countries = [];
        }
        else if(country === DOUBLE_WINNERS){
            countries = fewWinners[2];
        }
        else if(country === SINGLE_WINNERS){
            countries = fewWinners[1];
        }
        else{
            countries = [country];
        }

        nbviz.filterByCountries(countries); 
        nbviz.onDataChange(); 
    });
```

![1](img/#ch21.xhtml_co_the_menu_bar_CO6-1)

这些条件语句根据`country`字符串创建一个`countries`数组。这个数组可以是空的、单值的，或者是`fewWinners`数组之一。

![2](img/#ch21.xhtml_co_the_menu_bar_CO6-2)

调用`filterByCountries`使用国家数组过滤我们的主诺贝尔奖获奖者数据集。

![3](img/#ch21.xhtml_co_the_menu_bar_CO6-3)

触发对所有诺贝尔奖可视化元素的更新。

`filterByCountries`函数如示例 21-2 所示。空的`countryNames`参数会重置过滤器；否则，我们过滤国家维度`countryDim`，保留所有在`countryNames`中的国家 ![1](img/1.png)。

##### 示例 21-2. 按国家过滤函数

```javascript
nbviz.filterByCountries = function(countryNames) {

    if(!countryNames.length){ 
        nbviz.countryDim.filter();
    }
    else{
        nbviz.countryDim.filter(function(name) { 
            return countryNames.indexOf(name) > -1;
        });
    }

    if(countryNames.length === 1){ 
        nbviz.activeCountry = countryNames[0];
    }
    else{
        nbviz.activeCountry = null;
    }
};
```

![1](img/#ch21.xhtml_co_the_menu_bar_CO7-1)

如果`countryNames`数组为空（用户选择了所有国家），则重置过滤器。

![2](img/#ch21.xhtml_co_the_menu_bar_CO7-2)

这里，我们在`crossfilter`国家维度上创建一个过滤函数，如果一个国家在`countryNames`列表中（包含单个国家或所有单次或双次获奖者），则返回`true`。

![3](img/#ch21.xhtml_co_the_menu_bar_CO7-3)

记录任何单个选定的国家，以便——例如，在地图和条形图中突出显示它。

现在我们已经为类别、性别和国家维度构建了过滤选择器，我们需要做的就是添加回调函数来处理获奖指标单选按钮的更改。

## 连接指标单选按钮

指标单选按钮已经在 HTML 中构建完成，由一个包含`radio`输入的表单组成：



```
<div id='metric-radio'>
          获奖人数：&nbsp; 
          <form>
            <label>绝对数量
              <input
               type="radio" name="mode" value="0" checked> 
            </label>
            <label>人均数量
              <input type="radio" name="mode" value="1">
            </label>
          </form>
        </div>
```

![1](img/#ch21.xhtml_co_the_menu_bar_CO8-1)

`&nbsp;` 用于在表单与其标签之间创建一个不间断空格。

![2](img/#ch21.xhtml_co_the_menu_bar_CO8-2)

共享相同 `name`（本例中为 `mode`）的 `radio` 类型输入会被分组在一起，激活其中一个会停用所有其他选项。它们通过 `value`（本例中为 `0` 和 `1`）来区分。这里我们使用 `checked` 属性来初始激活值 `0`。

有了单选按钮表单，我们只需选择其所有输入并添加一个回调函数来处理任何触发更改的按钮点击：

```
d3.selectAll('#metric-radio input').on('change', function() {
        var val = d3.select(this).property('value');
        nbviz.valuePerCapita = parseInt(val); 
        nbviz.onDataChange();
    });
```

![1](img/#ch21.xhtml_co_the_menu_bar_CO9-1)

在调用 `onDataChange` 并触发可视化元素重绘之前，更新 `valuePerCapita` 的值。

我们使用 `valuePerCapita` 整数来存储按钮的当前状态。当用户选择一个单选框时，该值会改变，并通过 `onDataChange` 触发使用新指标的重绘。

我们现在为诺贝尔奖可视化添加了菜单栏元素，允许用户细化显示的数据集，并深入查看他们最感兴趣的子集。

# 总结

在本章中，我们学习了如何为诺贝尔奖可视化添加选择器和单选按钮元素。还有许多其他用户界面 HTML 标签，例如按钮组、复选框组、时间选择器和普通按钮。^(4) 但实现这些控制器涉及与本章所示相同的模式。使用数据列表来追加和插入 DOM 元素，在适当的地方设置属性，并将回调函数绑定到任何更改事件。这是一种非常强大的方法，与 D3（和 JS）的惯用模式（如方法链和匿名函数）配合得非常好。它将很快成为你 D3 工作流程中非常自然的一部分。

^(1) 值得注意的是，玛丽·居里和她的女儿伊雷娜·约里奥-居里拥有这一殊荣。

^(2) 在 `nbviz_core.js` 脚本中定义。

^(3) 它确实表明，在单人获奖者中，诺贝尔和平奖占主导地位，其次是文学奖。

^(4) HTML5 中也有原生滑块，以前则依赖 jQuery 插件。

# 第 22 章 结论

尽管本书有一个指导性叙事——将一些基本的维基百科 HTML 页面转变为现代、交互式的 JavaScript 网页可视化——但它旨在根据需要随时查阅。各个部分是自包含的，允许数据集以其不同阶段的形式存在，并且可以独立使用。在继续讨论未来可视化工作的几个想法之前，让我们简要回顾一下涵盖的内容。

# 回顾

本书分为五个部分。第一部分介绍了基本的 Python 和 JavaScript 数据可视化工具包，而后四部分展示了如何检索原始数据、清理数据、探索数据，并最终将其转化为现代网页可视化。这个提炼和转化的过程以一个数据可视化挑战为骨干：获取一个相当基础的维基百科诺贝尔奖列表，并将其中包含的数据集转化为更具吸引力和信息量的内容。现在让我们总结每一部分的关键要点。

## 第一部分：基础工具包

我们的基础工具包包括：

*   Python 和 JavaScript 之间的语言学习桥梁。这旨在平滑两种语言之间的过渡，突出它们的许多相似之处，并为现代数据可视化的双语过程奠定基础。随着基于 [ECMAScript 2015（第六版）](http://www.ecma-international.org/ecma-262/6.0/) 的最新 JavaScript 的出现（即将在所有浏览器上可用），Python 和 JavaScript 共享更多共同点，使得在它们之间切换的压力大大减小。

*   能够轻松地从关键数据格式（例如 JSON 和 CSV）以及数据库（SQL 和 NoSQL）读取和写入数据是 Python 的一大优势。我们看到了在 Python 中传递数据是多么容易，可以随时转换格式和更改数据库。这种数据的流畅流动是任何数据可视化工具链的主要润滑剂。

*   我们涵盖了开始制作现代、交互式、基于浏览器的数据可视化所需的基本网络开发（webdev）技能。通过专注于[单页应用](https://en.wikipedia.org/wiki/Single-page_application)的概念，而不是构建整个网站，我们最小化了传统的网络开发，并将重点放在用 JavaScript 编程你的视觉创作上。对可缩放矢量图形（SVG）的介绍——D3 可视化的主要构建块——为在第五部分创建我们的诺贝尔奖可视化奠定了基础。

## 第二部分：获取你的数据

在本书的这一部分，我们研究了如何使用 Python 从网络获取数据，假设没有为数据可视化者提供一个干净、整洁的数据文件：

*   如果你很幸运，一个干净的文件以易于使用的数据格式（即 JSON 或 CSV）存在于一个开放的 URL 上，只需一个简单的 HTTP 请求即可获取。或者，你的数据集可能有一个专用的网络 API，幸运的话是一个 RESTful API。作为一个例子，我们研究了使用 Twitter API（通过 Python 的 Tweepy 库）。我们还看到了如何使用 Google 电子表格，这是数据可视化中广泛使用的数据共享资源。

*   当感兴趣的数据以人类可读的形式存在于网络上时，情况会变得更复杂，通常是在 HTML 表格、列表或分层内容块中。在这种情况下，你不得不求助于*网络抓取*，获取原始 HTML 内容，然后使用解析器使其嵌入的内容可用。我们看到了如何使用 Python 的轻量级 BeautifulSoup 抓取库以及功能更强大、更重量级的 Scrapy——Python 抓取领域最大的明星。

## 第三部分：使用 Pandas 清理和探索数据

在这一部分，我们将 Pandas——Python 强大的可编程电子表格——的强大功能应用于清理和探索数据集的问题。我们首先看到 Pandas 如何成为 Python NumPy 生态系统的一部分，利用非常快速、强大的底层数组处理库的力量，同时使其易于访问。重点是使用 Pandas 来清理和探索我们的诺贝尔奖数据集：

*   大多数数据，即使是来自官方网络 API 的数据，都是脏的。使其干净可用将占用你作为数据可视化者比预期更多的时间。以诺贝尔奖数据集为例，我们逐步清理它，寻找可疑的日期、异常的数据类型、缺失的字段以及所有需要清理的常见污垢，然后才能开始探索并将数据转化为可视化。

*   手头有了我们（尽可能）干净的诺贝尔奖数据集，我们看到了使用 Pandas 和 Matplotlib 交互式地探索数据是多么容易，可以轻松创建内联图表，以各种方式切片数据，总体上感受数据，寻找那些你想通过可视化传达的有趣信息点。

## 第四部分：交付数据

在这一部分，我们看到了使用 Flask 创建一个最小的数据 API 是多么容易，可以将数据静态和动态地交付到网络浏览器：




首先，我们看到了如何使用 Flask 提供静态文件，然后如何构建自己的基本数据 API，从本地数据库提供数据。Flask 的极简主义允许你在 Python 数据处理成果和最终在浏览器中的可视化之间创建一个非常薄的数据服务层。开源软件的荣耀在于，你通常可以找到健壮、易于使用的库，它们比你自己能做的更好地解决问题。在本部分的第二章中，我们看到了使用一流的 Python（Flask）库来构建一个健壮、灵活的 RESTful API 是多么容易，它已准备好在线服务你的数据。我们还介绍了使用 Heroku（Python 爱好者们的最爱）轻松在线部署这个数据服务器。

## 第五部分：使用 D3 和 Plotly 可视化你的数据

在本部分的第一章中，我们看到了如何将 Pandas 驱动探索的成果（以图表或地图的形式）放到它们应属的网络上。Matplotlib 可以生成出版标准的静态图表，而 Plotly 则带来了用户控件和动态图表。我们看到了如何直接从 Jupyter 笔记本中获取 Plotly 图表并将其放入网页。

我认为可以公平地说，接手 D3 是本书中最具雄心的部分，但我决心展示如何构建一个多元素可视化，就像你最终可能受雇制作的那种。D3 的乐趣之一是网上可以轻松找到[大量示例](http://bit.ly/1ZWYnAC)，但其中大多数只演示单一技术，很少有展示如何协调多个视觉元素的。在这些 D3 章节中，我们看到了当用户筛选诺贝尔奖数据集或更改获奖指标（绝对值或人均值）时，如何同步更新时间线（包含所有诺贝尔奖）、地图、柱状图和列表。

掌握这些章节中演示的核心主题，应该能让你释放想象力，通过实践来学习。我建议选择一些你关心的数据，并围绕它设计一个 D3 作品。

# 未来进展

如前所述，Python 和 JavaScript 的数据处理和可视化生态系统目前异常活跃，并且建立在非常坚实的基础之上。

虽然在第二部分和第 9 章中学习的获取和清理数据集的工作会随着你的技能（例如，你的 Pandas 功夫）的提高而逐步改善，变得容易得多，但 Python 正在肆意地推出新的、强大的数据处理工具。Python 维基上有一个[相当全面的列表](https://wiki.python.org/moin/NumericAndScientific)。以下是一些你可能想用来创建一些可视化效果的想法。

## 可视化社交媒体网络

社交媒体的出现提供了大量有趣的数据，通常可以通过网络 API 获得或非常容易抓取。还有一些策划好的社交媒体数据集，例如[斯坦福大型网络数据集集合](https://snap.stanford.edu/data/)或[UCIrvine 集合](https://networkdata.ics.uci.edu/resources.php)。这些数据集可以为网络可视化（一个日益流行的领域）的探索提供一个简单的测试平台。

用于网络分析的两个最受欢迎的 Python 库是[Graph-tool](https://graph-tool.skewed.de/)和[NetworkX](https://networkx.github.io/)。虽然 Graph-tool 优化得更厉害，但 NetworkX 可以说更用户友好。两个库都生成通用的[GraphML](http://graphml.graphdrawing.org/)和[GML](http://bit.ly/1S9TRIW)格式的图。NetworkX 还可以生成各种 JSON 格式，这些格式与[D3 的力导向布局](http://bit.ly/1UEG5je)配合得很好。NetworkX 网站上有一个很好的完整示例，展示了如何将[NetworkX 图转换为 D3 可视化](http://bit.ly/1PyKnam)。Anders Eriksen 有一个方便的 Gist，展示了如何[将 GraphML 格式转换为 D3 就绪的 JSON](http://bit.ly/1rtGiy3)以用于力导向布局。还有一个来自 Keiichiro Ono 的[便捷工具](http://bit.ly/1ZX2ooH)，允许你将 GraphML 和 GML 转换为 D3 就绪的 JSON。

除了其网站上的示例，[Udacity](http://bit.ly/1tANSsE)上有一个很好的 NetworkX 入门介绍。要查看 NetworkX 和 D3 实际应用的精彩案例研究，Lynn Cherny 的[快速入门](http://bit.ly/1UThGJx)是一个很好的起点。

## 机器学习可视化

机器学习目前非常流行，Python 提供了一套出色的工具，让你可以开始使用从监督到无监督、从基本回归算法（如线性或逻辑回归）到更深奥、前沿的东西（如随机森林等集成算法家族）的大量算法来分析和挖掘你的数据。请参阅这个关于不同算法类型的[精彩导览](http://bit.ly/1YynBq6)。

Python 机器学习工具中的佼佼者是[Scikit-learn](http://scikit-learn.org/stable/tutorial/basic/tutorial.xhtml)，它是 NumPy 生态系统的一部分，也建立在 SciPy 和 Matplotlib 之上。Scikit-learn 为高效的数据挖掘和数据分析提供了惊人的资源。几年前还需要花费数天或数周才能编写的算法，现在只需一次导入即可获得，设计精良、易于使用，并且能够在几行代码内获得有用的结果。

像 Scikit-learn 这样的工具使你能够发现数据中深层次的关联（如果存在的话）。r2d3 上有一个[很好的演示](http://www.r2d3.us/visual-intro-to-machine-learning-part-1/)，它既介绍了一些机器学习技术，又使用 D3 来可视化过程和结果。这是掌握 D3 所提供的创作自由的一个绝佳例子，也是优秀的网络数据可视化如何突破界限、创造出新颖的可视化效果的例子，这些效果以以前不可能的方式吸引人——当然，现在每个人都可以使用。

在 IPython GitHub 仓库中有一个关于统计学、机器学习和数据科学的 IPython（Jupyter）笔记本的[精彩集合](https://github.com/jupyter/jupyter/wiki)。其中许多都展示了可视化技术，这些技术可以在你自己的作品中加以调整和扩展。

# 最终思考

上一节中的建议只是你可能运用新的 Python 和 JavaScript 数据可视化技能的方向的皮毛。希望这本书为你在该领域正在开放的众多工作中，或仅仅是为了满足个人兴趣，构建网络数据可视化努力提供了坚实的基础。利用 Python 强大的数据整理和通用能力，结合 JavaScript（这里 D3 尤为突出）日益强大和成熟的可视化库，代表了我所知的最丰富的数据可视化技术栈。这方面的技能已经非常值钱，但变化的速度和兴趣的规模正在快速增长。我希望你能像我一样，发现这个令人兴奋且新兴的领域如此充实。

# 附录 A. D3 的 enter/exit 模式

如“使用数据更新 DOM”所示，D3 现在有一个更用户友好的`join`方法来替代旧的基于`enter`、`exit`和`remove`方法的数据连接模式实现。`join`方法是 D3 的一个伟大补充，但网上有成千上万的例子使用旧的数据连接模式。为了使用/转换这些，了解一点 D3 在底层进行数据连接时发生了什么会很有帮助。

为了演示 D3 在底层进行数据连接的过程，让我们从一个没有柱状图的图表开始，其中 SVG 画布和图表组已就位：

```
...
    <div id="nobel-bar">
      <svg width="600" height="400">
        <g class="chart" transform="translate(40, 20)"></g>
      </svg>
    </div>
...
```




为了使用 D3 进行数据连接，我们首先需要一些格式正确的数据。通常，这将是一个对象数组，就像我们柱状图中的 `nobelData`：

```
var nobelData = [
    {key:'United States', value:336},
    {key:'United Kingdom', value:98},
    {key:'Germany', value:79},
    ...
]
```

D3 的数据连接分两个阶段进行。首先，我们使用 `data` 方法添加要连接的数据，然后使用 `join` 方法执行连接。

要将我们的诺贝尔数据添加到一组柱子中，我们执行以下操作。首先，我们选择一个柱子的容器，在本例中是 class 为 `chart` 的 SVG 组。

首先我们定义一个容器，在本例中是一个 class 为 `bar` 的 CSS 选择器。

```
var svg = d3.select('#nobel-bar .chart');

var bars =  svg.selectAll('.bar')
              .data(nobelData);
```

现在我们来谈谈 D3 的 `data` 方法中一个略显反直觉的方面。我们的第一个 `select` 返回了 `nobel-bar` SVG 画布中的 `chart` 组，但第二个 `selectAll` 返回了所有 class 为 `bars` 的元素，而实际上一个都没有。如果没有柱子，我们到底在将数据绑定到什么？答案是，在幕后，D3 正在进行记录，`data` 返回的 `bars` 对象知道哪些 DOM 元素已经绑定到了 `nobelData`，同样关键的是，哪些还没有绑定。现在我们将看到如何利用基本的 `enter` 方法来利用这一事实。

# enter 方法

D3 的 [`enter`](https://github.com/mbostock/d3/wiki/Selections#enter) 方法（及其兄弟方法 `exit`）既是 D3 卓越能力和表现力的基础，也是许多困惑的根源。尽管如前所述，较新的 `join` 方法简化了事情，但如果你想真正提升你的 D3 技能，掌握 `enter` 是值得的。现在让我们用一个非常简单且缓慢的演示来介绍它。

我们将从一个经典简单的演示开始，为我们的诺贝尔奖数据中的每个成员添加一个柱状矩形。我们将使用前六个诺贝尔奖获奖国家作为我们的绑定数据：

```
var nobelData = [
    {key:'United States', value:200},
    {key:'United Kingdom', value:80},
    {key:'France', value:47},
    {key:'Switzerland', value:23},
    {key:'Japan', value:21},
    {key:'Austria', value:12}
];
```

有了我们的数据集，让我们首先使用 D3 抓取图表组，将其保存到 `svg` 变量中。我们将用它来选择所有 class 为 `bar` 的元素（目前没有）：

```
var svg = d3.select('#nobel-bar .chart');

var bars = svg.selectAll('.bar')
    .data(nobelData);
```

现在，尽管 `bars` 选择是空的，但在幕后 D3 已经记录了我们刚刚绑定到它的数据。此时，我们可以利用这一事实和 `enter` 方法，用我们的数据创建一些柱子。在我们的 `bars` 选择上调用 `enter` 会返回一个子选择，包含所有未绑定到柱子的数据（在本例中是 `nobelData`）。由于原始选择中没有柱子（我们的图表是空的），所有数据都是未绑定的，因此 `enter` 返回一个大小为六的 enter 选择（本质上是所有未绑定数据的占位符节点）：

```
bars = bars.enter(); // 返回六个占位符节点
```

我们可以使用 `bars` 中的占位符节点来创建一些 DOM 元素——在我们的例子中，是一些柱子。我们不会费心尝试将它们正确放置（按照惯例，y 轴从屏幕顶部向下），但我们将使用数据值和索引来设置柱子的位置和高度：

```
bars.append('rect')
    .classed('bar', true)
    .attr('width', 10)
    .attr('height', function(d){return d.value;}) 
    .attr('x', function(d, i) { return i * 12; });
```

![1](img/#app01.xhtml_co_d3_s_enter_exit_pattern_CO1-1)

如果你向 D3 的设置器方法（`attr`、`style` 等）提供一个回调函数，那么提供的第一个和第二个参数分别是单个数据对象的值（例如，`d == {key: 'United States', value: 200}`）及其索引（`i`）。

使用回调函数设置柱子的高度和 x 位置（允许 2 px 的间距），在我们的六个节点选择上调用 `append` 会产生图 A-1。

![dpj2 aa01](img/dpj2_aa01.png)

###### 图 A-1. 使用 D3 的 enter 方法生成一些柱子

我通常鼓励你使用 Chrome（或等效工具）的 Elements 选项卡来检查 D3 生成的 HTML。使用 Elements 检查我们的迷你柱状图会显示图 A-2。

![dpj2 aa02](img/dpj2_aa02.png)

###### 图 A-2. 使用 Elements 选项卡查看 enter 和 append 生成的 HTML

所以，我们已经看到了在空选择上调用 `enter` 时会发生什么。但是，如果我们已经有一些柱子，就像在交互式图表中由用户驱动的、变化的数据集那样，会发生什么？

让我们在初始 HTML 中添加几个 class 为 `bar` 的矩形：

```
<div id="nobel-bar">
  <svg width="600" height="400">
    <g class="chart" transform="translate(40, 20)">
      <rect class='bar'></rect>
      <rect class='bar'></rect>
    </g>
  </svg>
</div>
```

如果我们现在执行与之前相同的数据绑定和 enter 操作，在我们的选择上调用 `data` 时，两个占位符矩形会绑定到 `nobelData` 数组的前两个成员（即 `[{key: 'United States', value: 200}, {key: 'United Kingdom', value:80}]`）。这意味着 `enter`（只返回未绑定的数据占位符）现在只返回四个占位符，与 `nobelData` 数组的最后四个元素相关联：

```
var svg = d3.select('#nobel-bar .chart');

var bars = svg.selectAll('.bar')
    .data(nobelData);

bars = bars.enter(); // 返回四个占位符节点
```

如果我们现在像之前一样在 enter 的 `bars` 上调用 `append`，我们会得到图 A-3 所示的结果，显示最后四个柱子（注意它们保留了用于设置其 x 位置的索引 `i`）被渲染出来。

![dpj2 aa03](img/dpj2_aa03.png)

###### 图 A-3. 在现有柱子上调用 enter 和 append

图 A-4 显示了为最后四个柱子生成的 HTML。正如我们将看到的，前两个元素的数据现在绑定到了我们添加到初始柱子组中的两个虚拟节点上。我们只是还没有使用它来调整这些矩形的属性。用新数据更新旧柱子是我们即将看到的更新模式的关键要素之一。

![dpj2 aa04](img/dpj2_aa04.png)

###### 图 A-4. 使用 Elements 选项卡查看在部分选择上调用 enter 和 append 生成的 HTML

需要强调的是，掌握 `enter` 和 `exit`（以及 `remove`）对于 D3 的健康进展至关重要。尝试一下，检查你生成的 HTML，输入一些数据，通常弄得有点乱，学习其来龙去脉。在进入 D3 的核心——更新模式之前，让我们先看看如何访问绑定的数据。

# 访问绑定的数据

查看 DOM 发生了什么的一个好方法是使用浏览器的 HTML 检查器和控制台来跟踪 D3 的更改。在图 A-1 中，我们使用 Chrome 控制台查看代表图 A-3 中第一个柱子的 `rect` 元素，在数据绑定之前和使用 `data` 方法将 `nobelData` 绑定到柱子之后。如你所见，D3 向 `rect` 元素添加了一个 `__data__` 对象来存储其绑定的数据——在本例中，是 `nobelData` 列表的第一个成员。`__data__` 对象被 D3 的内部记录使用，从根本上说，其中的数据可用于提供给更新方法（如 `attr`）的函数。

![dpj2 aa05](img/dpj2_aa05.png)

###### 图 A-5. 使用 Chrome 控制台显示使用 D3 的 data 方法进行数据绑定后添加的 `__data__` 对象



让我们来看一个使用元素 `__data__` 对象中的数据来设置其 `name` 属性的小例子。`name` 属性对于进行特定的 D3 选择非常有用。例如，如果用户选择了一个特定的国家，我们现在可以使用 D3 获取其所有命名组件，并在需要时调整它们的样式。我们将使用 图 A-5 中绑定了数据的条形图，并使用其绑定数据的 `key` 属性来设置名称：

```javascript
let bar = d3.select('#nobel-bar .bar');

bar.attr('name', function(d, i){ 

    let sane_key = d.key.replace(/ /g, '_'); 

    console.log('__data__ is: ' + JSON.stringify(d)
    + ', index is ' + i)

    return 'bar__' + sane_key; 
    });
// console out:
// __data__ is: {"key":"United States","value":336}, index is 0
```

![1](img/#app01.xhtml_co_d3_s_enter_exit_pattern_CO2-1)

所有 D3 的设置器方法都可以接受一个函数作为其第二个参数。这个函数接收绑定到所选元素的数据 (`d`) 以及该元素在数据数组中的位置 (`i`)。

![2](img/#app01.xhtml_co_d3_s_enter_exit_pattern_CO2-2)

我们使用正则表达式（regex）将键中的所有空格替换为下划线（例如，United States → United_States）。

![3](img/#app01.xhtml_co_d3_s_enter_exit_pattern_CO2-3)

这将把条形图的 `name` 属性设置为 `'bar__United_States'`。

图 17-3 中列出的所有设置器方法（`attr`、`style`、`text` 等）都可以接受一个函数作为第二个参数，该函数将接收绑定到元素的数据和元素的数组索引。这个函数的返回值用于设置属性的值。正如我们将看到的，在交互式可视化中，对可视化数据集的更改将在我们绑定新数据后，通过使用这些函数式设置器相应地调整属性、样式和属性来反映出来。

# 关于作者

**基兰·戴尔**（Kyran Dale）是一位经验丰富的程序员、前研究科学家、业余黑客、独立研究员、偶尔的创业者、越野跑者和不断进步的爵士钢琴家。在担任研究科学家的 15 年多时间里，他编写了大量代码，学习了许多库，并最终确定了一些最喜欢的工具。如今，他发现 Python、JavaScript 和一点 C++ 足以解决大多数问题。他专注于快速原型设计和可行性研究，具有算法思维，但也乐于构建很酷的东西。

# 版权页

*《使用 Python 和 JavaScript 进行数据可视化》* 封面上的动物是蓝带蜂（*Amegilla cingulata*）、兰花蜂（属于 *Euglossini* 族）和蓝色木匠蜂（*Xylocopa caerulea*）。蜜蜂对农业至关重要，因为它们在采集花粉和花蜜的同时，也为农作物和其他开花植物授粉。

蓝带蜂原产于澳大利亚，栖息地多样，包括林地、灌木丛甚至城市地区。正如其拉丁名所示，其显著的身体特征是腹部上的虹彩蓝色条纹：雄性有五条，雌性有四条。这些蜜蜂进行所谓的“嗡嗡授粉”，即利用振动来抖落花粉。这个物种能以惊人的每秒 350 次的频率振动花朵。许多植物，包括番茄，通过这种方式授粉效率最高。

兰花蜂是一种色彩鲜艳的昆虫，发现于中南美洲的雨林中。它们具有闪亮的金属色泽，呈现出鲜艳的绿色、蓝色、金色、紫色和红色。它们不像大多数蜜蜂种类那样多毛，并且拥有几乎两倍于身体长度的长舌头。雄性兰花蜂有特化的腿，上面有小凹槽，用于收集和储存芳香化合物，这些化合物稍后会被释放出来（可能是在求偶展示中）。几种兰花将其花粉藏在一个特定的位置，并用一种吸引雄性兰花蜂的气味做标记，从而完全依赖这种蜜蜂进行授粉。

蓝色木匠蜂是一种大型昆虫（平均长度为 0.91 英寸），覆盖着浅蓝色的毛发。它广泛分布于东南亚、印度和中国。它们之所以得名，是因为几乎所有种类都在枯木、竹子或人造结构的木材中筑巢。它们通过振动身体并用下颚刮擦木头来钻孔（然而，木匠蜂以花蜜为食；它们钻过的木头会被丢弃）。它们是独居的，因此不形成大群体，但有可能在同一个区域有多个个体筑巢。

封面图片来自 *Insects Abroad*。封面字体是 URW Typewriter 和 Guardian Sans。正文字体是 Adobe Minion Pro；标题字体是 Adobe Myriad Condensed；代码字体是 Dalton Maag 的 Ubuntu Mono。
