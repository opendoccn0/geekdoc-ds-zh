# Python 和 JavaScript 数据可视化

![](img/cover.png)


# 前言

本书的主要目标是描述一个在互联网时代正开始占据主导地位的数据可视化工具链。该工具链的指导原则是：无论您从数据中挖掘出多么深刻的见解，它们都值得在网页浏览器中拥有一席之地。在网页上，您可以轻松选择将数据可视化分发给少数特定人群（通过身份验证或限制在本地网络），或全世界。这是互联网的核心理念，也是数据可视化正在迅速拥抱的理念。这意味着数据可视化的未来离不开 JavaScript，它是网页浏览器中唯一的一等语言。但 JavaScript 目前尚不具备处理原始数据所需的数据处理栈，这意味着数据可视化不可避免地是一项多语言协作的工作。我希望本书能支持我的信念：Python 是 JavaScript 在浏览器可视化领域垄断地位的天然互补语言。

尽管本书篇幅宏大（作者此刻对此感受最为深切），但它不得不进行大量取舍，舍弃了许多非常出色的 Python 和 JavaScript 数据可视化工具，而专注于那些能提供最佳构建模块的工具。我未能涵盖的众多有用库，反映了 Python 和 JavaScript 数据科学生态系统的巨大活力。即使在本书撰写期间，新的、出色的 Python 和 JavaScript 库仍在不断涌现，且这一势头仍在持续。

所有数据可视化本质上都是转换性的。展示从数据集的一种反映形式（HTML 表格和列表）到一种更现代、更具吸引力、交互式且基于浏览器的反映形式的过程，为在实际工作场景中介绍关键数据可视化工具提供了一个很好的方式。挑战在于将一个基础的维基百科诺贝尔奖得主列表转换为一个现代的、交互式的、基于浏览器的可视化作品。因此，同一数据集以一种更易访问、更具吸引力的形式呈现出来。

从原始数据到相当丰富的、用户驱动的可视化之旅，决定了最佳工具的选择。首先，我们需要获取数据集。通常这由同事或客户提供，但为了增加挑战并在此过程中学习一些非常重要的数据可视化技能，我们将学习如何使用 Python 强大的 Scrapy 库从网络（维基百科的诺贝尔奖页面）*抓取*数据集。然后，这个原始数据集需要被提炼和探索，而 Python 的 pandas 生态系统在这方面是无与伦比的。在 Matplotlib 的支持下，并由 Jupyter notebook 驱动，pandas 正成为这类数据取证工作的黄金标准。清理后的数据被存储（使用 SQLAlchemy 和 SQLLite 存储到 SQL 数据库）并经过探索后，精选的数据故事就可以被可视化了。我介绍了如何使用 Matplotlib 和 Plotly 将静态和动态图表从 Python 嵌入到网页中。但对于更具雄心的目标，网页上顶级的数据可视化库是基于 JavaScript 的 D3。我们涵盖了 D3 的精髓，并用它来制作我们的诺贝尔奖数据可视化展示作品。

本书是一系列工具的集合，它们形成了一条完整的工具链，而创建诺贝尔奖可视化作品则提供了一条贯穿始终的叙事主线。您应该能够在需要时随时查阅相关章节；本书的不同部分是自包含的，因此您可以在需要时快速回顾所学内容。

本书分为五个部分。第一部分介绍了 Python 和 JavaScript 数据可视化的基本工具包，而后四个部分则展示了如何获取原始数据、清理数据、探索数据，并最终将其转换为现代的网页可视化作品。现在让我们总结一下每个部分的关键内容。

## 第一部分：基本工具包

我们的基本工具包包括：

*   Python 和 JavaScript 之间的语言学习桥梁。这旨在平滑两种语言之间的过渡，突出它们的许多相似之处，并为现代数据可视化的双语过程奠定基础。随着最新 JavaScript 的出现，^(1) Python 和 JavaScript 有了更多共同点，使得在它们之间切换的压力大大减小。

*   能够轻松地从关键数据格式（例如 JSON 和 CSV）和数据库（包括 SQL 和 NoSQL）读取和写入数据，是 Python 的一大优势。我们展示了在 Python 中传递数据是多么容易，可以随时转换格式和更改数据库。这种数据的流畅流动是任何数据可视化工具链的主要润滑剂。

*   我们涵盖了开始制作现代、交互式、基于浏览器的数据可视化所需的基本网页开发技能。通过专注于[单页应用](https://oreil.ly/yqv6C)的概念，而不是构建整个网站，我们最小化了传统的网页开发工作，并将重点放在用 JavaScript 编程您的可视化创作上。对可缩放矢量图形（SVG）的介绍——D3 可视化的主要构建模块——为在第五部分创建我们的诺贝尔奖可视化作品奠定了基础。

## 第二部分：获取您的数据

在本书的这一部分，我们探讨如何使用 Python 从网络获取数据，假设数据可视化人员没有获得一个干净、整洁的数据文件：

*   如果您运气好，一个干净的、易于使用的数据格式（即 JSON 或 CSV）文件位于一个开放的 URL 上，只需一个简单的 HTTP 请求即可获取。或者，您的数据集可能有一个专用的 Web API，幸运的话是一个 RESTful API。作为一个例子，我们探讨了如何使用 Twitter API（通过 Python 的 Tweepy 库）。我们还介绍了如何使用 Google 电子表格，这是数据可视化中广泛使用的数据共享资源。



*   当感兴趣的数据以人类可读的形式存在于网络上时，情况会变得更加复杂，通常以 HTML 表格、列表或分层内容块的形式出现。在这种情况下，你必须求助于*网络抓取*，获取原始 HTML 内容，然后使用解析器使其嵌入的内容可用。我们将了解如何使用 Python 的轻量级 Beautiful Soup 抓取库，以及功能更强大、更重量级的 Scrapy——Python 抓取领域中最耀眼的明星。

## 第三部分：使用 pandas 清理和探索数据

在本部分中，我们将使用 pandas（Python 强大的可编程电子表格）这把“重武器”来解决清理和探索数据集的问题。我们首先了解 pandas 如何成为 Python NumPy 生态系统的一部分，该系统利用了非常快速、强大的底层数组处理库的力量，同时使它们易于访问。重点是使用 pandas 来清理和探索我们的诺贝尔奖数据集：

*   大多数数据，即使是来自官方网络 API 的数据，都是“脏”的。使其干净可用将占用你作为数据可视化者远超预期的时间。以诺贝尔数据集为例，我们逐步清理它，寻找可疑的日期、异常的数据类型、缺失的字段，以及在开始探索并将数据转换为可视化之前需要清理的所有常见“污垢”。

*   手握我们清理（尽可能清理）好的诺贝尔奖数据集，我们将看到使用 pandas 和 Matplotlib 交互式地探索数据是多么容易，可以轻松创建内联图表，以各种方式切片数据，总体上感受数据，同时寻找那些你想通过可视化呈现的有趣“ nuggets”。

## 第四部分：交付数据

在本部分中，我们将了解使用 Flask 创建一个最小的数据 API 是多么容易，它可以将数据静态和动态地交付到网络浏览器：

首先，我们将了解如何使用 Flask 提供静态文件，然后如何构建你自己的基本数据 API，从本地数据库提供数据。Flask 的极简主义允许你在 Python 数据处理成果和它们最终在浏览器上的可视化之间创建一个非常薄的数据服务层。

开源软件的荣耀在于，你通常可以找到健壮、易于使用的库，它们比你自己能做的更好地解决你的问题。在本部分的第二章中，我们将了解使用一流的 Python（Flask）库来构建一个健壮、灵活的 RESTful API 是多么容易，准备好在线提供你的数据。我们还将介绍使用 Heroku（Python 开发者最爱）轻松在线部署这个数据服务器。

## 第五部分：使用 D3 和 Plotly 可视化你的数据

在本部分的第一章中，我们将了解如何将你通过 pandas 驱动探索得到的成果（以图表或地图的形式）放到它们应该在的地方——网络上。Matplotlib 可以生成出版标准的静态图表，而 Plotly 则为表格带来了用户控件和动态图表。我们将了解如何直接从 Jupyter notebook 中获取一个 Plotly 图表并将其放入网页中。

本书涵盖 D3 的部分是最具挑战性的内容之一，但你最终很可能被雇用来构建它所产生的那种多元素可视化。D3 的乐趣之一是[大量的示例](https://oreil.ly/AIWkI)可以轻松在线找到，但其中大多数只演示了单一技术，很少有展示如何协调多个视觉元素的。在这些 D3 章节中，我们将看到当用户过滤诺贝尔奖数据集或更改获奖指标（绝对值或人均值）时，如何同步更新时间线（包含所有诺贝尔奖）、地图、条形图和列表。

掌握这些章节中演示的核心主题，应该能让你释放想象力，通过实践来学习。我建议选择一些你关心的数据，并围绕它设计一个 D3 作品。

## 第二版

当 O'Reilly 给我写第二版的机会时，我有点犹豫。第一版最终比预期的要大，更新和扩充它可能是一项繁重的工作。然而，在回顾了所涵盖库的状态以及 Python 和 JavaScript 数据可视化生态系统的变化之后，很明显，大多数使用的库（例如 Scrapy、NumPy、pandas）仍然是可靠的选择，只需要相当小的更新。

D3 是变化最大的库，但这些变化使得 D3 更易于使用和教授。JavaScript 模块也已稳固确立，使代码更简洁，对 Python 开发者来说更熟悉。

一些 Python 库似乎不再是可靠的选择，有几个已被弃用。第一版相当广泛地涉及了 MongoDB，一个 NoSQL 数据库。我现在认为，对于数据可视化工作，老式的 SQL 更合适，而如果需要数据库，基于文件的、无服务器的 SQLite 代表了一个数据可视化的最佳选择。

与其用另一个 Python 库来替换已弃用的 RESTful 数据服务器，我认为从头构建一个简单的服务器将特别有指导意义，展示了一些出色的 Python 库的使用，例如 marshmallow，它在许多数据可视化场景中都很有用。

在可用于更新本书的时间内，我决定使用第一本书的数据集来演示使用 Matplotlib 和 pandas 进行探索和分析，重点是将所有库更新到当前（截至 2022 年中）版本。这使得时间可以花在新材料上，其中最主要的是专门介绍 Python Plotly 库的一章，它允许你轻松地将探索性工作从 Jupyter notebook 转移到具有用户交互的 Web 演示文稿中。这种方法的一个特别优势是 Mapbox 地图的可用性，这是一个丰富的地图生态系统。

第二版的主要目标是：

*   将所有库更新到最新版本。

*   移除和/或替换那些经不起时间考验的库。

*   添加一些由 Python 和 JavaScript 数据可视化快速发展世界的变化所建议的新材料。

我认为，数据可视化工具链的比喻仍然有效，从原始的、未处理的网络数据，经过探索性的数据可视化驱动分析，到精致的 Web 可视化的变革管道，仍然是学习这项工作关键工具的好方法。

# 本书中使用的约定

本书中使用了以下排版约定：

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

### 注意

此元素表示一般说明。

###### 警告

此元素表示警告或注意事项。

# 使用代码示例

补充材料（代码示例、练习等）可从 [*https://github.com/Kyrand/dataviz-with-python-and-js-ed-2*](https://github.com/Kyrand/dataviz-with-python-and-js-ed-2) 下载。



本书旨在帮助你完成工作。通常，如果本书提供了示例代码，你可以在自己的程序和文档中使用它们。除非你复制了代码的大部分内容，否则无需联系我们获取许可。例如，编写一个使用本书中多个代码片段的程序不需要许可。销售或分发包含 O'Reilly 图书示例的 CD-ROM 则需要许可。通过引用本书和示例代码来回答问题不需要许可。将本书中大量的示例代码整合到你的产品文档中则需要许可。

我们感谢但不要求署名。署名通常包括书名、作者、出版社和 ISBN。例如：“*Data Visualization with Python and JavaScript*, second edition, by Kyran Dale (O’Reilly). Copyright 2023 Kyran Dale Limited, 978-1-098-11187-8.”

如果你觉得你对示例代码的使用超出了合理使用或上述许可的范围，请随时通过 `permissions@oreilly.com` 联系我们。

# O’Reilly 在线学习

> **注意**
>
> 40 多年来，[O’Reilly Media](https://oreilly.com) 一直提供技术和商业培训、知识和见解，帮助企业取得成功。

我们独特的专家和创新者网络通过书籍、文章和我们的在线学习平台分享他们的知识和专长。O’Reilly 的在线学习平台为你提供按需访问的直播培训课程、深入的学习路径、交互式编码环境，以及来自 O’Reilly 和 200 多家其他出版商的大量文本和视频资源。更多信息，请访问 `https://oreilly.com`。

# 如何联系我们

请将有关本书的评论和问题寄给出版社：

*   O’Reilly Media, Inc.

*   1005 Gravenstein Highway North

*   Sebastopol, CA 95472

*   800-998-9938 (美国或加拿大)

*   707-829-0515 (国际或本地)

*   707-829-0104 (传真)

我们为本书设有一个网页，上面列出了勘误、示例和任何其他信息。你可以通过 `https://oreil.ly/dvpj_2e` 访问此页面。

发送电子邮件至 `bookquestions@oreilly.com` 可以对本书发表评论或提出技术问题。

有关我们图书和课程的新闻和信息，请访问 `https://oreilly.com`。

在 LinkedIn 上找到我们：`https://linkedin.com/company/oreilly-media`

在 Twitter 上关注我们：`https://twitter.com/oreillymedia`

在 YouTube 上观看我们：`https://www.youtube.com/oreillymedia`

# 致谢

首先感谢 Meghan Blanchette，她启动了这个项目并引导它度过了最初非常粗糙的章节。然后 Dawn Schanafelt 接手并完成了大部分必要的编辑工作。Kristen Brown 在 Gillian McGarvey 出色而坚韧的文字编辑协助下，出色地完成了本书的制作工作。与如此才华横溢、敬业奉献的专业人士合作是一种荣幸和特权——也是一种教育：如果我当时就知道我现在所知道的，写这本书会容易得多。事情不总是这样吗？

非常感谢 Amy Zielinski，她让作者看起来比他应得的更好。

本书受益于一些非常有帮助的反馈。非常感谢 Christophe Viau、Tom Parslow、Peter Cook、Ian Macinnes 和 Ian Ozsvald。

我还要感谢勇敢的 bug 猎人，他们在本书早期发布时响应了我的呼吁。在撰写本文时，他们是 Douglas Kelley、Pavel Suk、Brigham Hausman、Marco Hemken、Noble Kennamer、Manfredi Biasutti、Matthew Maldonado 和 Geert Bauwens。

## 第二版

首先要感谢 Shira Evans，她引导本书从构思到实现。Gregory Hyman 在让我及时了解早期版本和提供反馈方面做得很好。再一次，我很幸运有 Kristen Brown 负责本书的制作。

我还要感谢我的技术审稿人 Jordan Goldmeier、Drew Winstel 和 Jess Males，他们提供了很好的建议。

^(1) 基于[ECMAScript](https://oreil.ly/0uwuN)有许多版本的 JavaScript，但最重要的版本，提供了大部分新功能的是[ECMAScript 6](https://oreil.ly/owrsZ)。

# 引言

本书旨在让你快速掌握我认为目前最强大的数据可视化技术栈：Python 和 JavaScript。你将学习足够多的关于`pandas`和`D3`等大型库的知识，以便开始制作自己的网络数据可视化并优化自己的工具链。专业技能将随着实践而来，但本书为达到基本能力提供了一条平缓的学习曲线。

> **注意**
>
> 如果你正在阅读本书，我很乐意听到你的任何反馈。请将其发布到 `pyjsdataviz@kyrandale.com`。非常感谢。

你还可以在[我的网站](https://www.kyrandale.com/viz/nobel_viz_v2)上找到本书在字面和比喻意义上所构建的诺贝尔奖可视化的可工作副本。

本书的大部分内容讲述了无数数据可视化故事中的一个，这个故事经过精心挑选，旨在展示一些强大的 Python 和 JavaScript 库和工具，它们共同构成了一个工具链。这个工具链在开始时收集原始、未加工的数据，在结束时交付一个丰富、引人入胜的网络可视化。像所有数据可视化故事一样，这是一个关于转变的故事——在这个案例中，是将一个基本的维基百科诺贝尔奖获奖者列表转变为一个交互式可视化，赋予数据生命，使探索奖项历史变得轻松有趣。

无论你拥有什么数据，无论你想用它讲述什么故事，你将其转化成的可视化的天然归宿就是网络。作为一个交付平台，它比以前的平台强大几个数量级，而本书旨在为从基于桌面或服务器的数据分析和处理过渡到网络铺平道路。

使用这两种强大的语言不仅能带来强大的网络可视化——它也很有趣且引人入胜。

许多潜在的数据可视化程序员假设*网络开发*和他们想做的事情——用 Python 和 JavaScript 编程——之间存在巨大的鸿沟。网络开发涉及大量关于标记语言、样式脚本和管理的深奥知识，没有像`Webpack`或`Gulp`这样名字奇怪的工具就无法完成。如今，这个巨大的鸿沟可以缩小成一层薄而非常有渗透性的膜，让你能够专注于你擅长的事情：编程（参见图 I-1），只需付出最小的努力，将网络服务器降级为数据交付。

![dpj2 01](img/dpj2_01.png)

> **图 I-1.** 此处有网络开发巨龙

# 本书适合谁

首先，本书适合任何对 Python 或 JavaScript 有合理掌握，并希望探索当前数据处理生态系统中最令人兴奋的领域之一的人：网络数据可视化的爆炸式发展领域。它也旨在解决一些根据我的经验相当常见的具体挑战。

当你受委托撰写一本技术书籍时，你的编辑很可能会明智地提醒你从你的书可以解决的*痛点*角度来思考。本书的两个关键痛点最好通过几个故事来说明，包括一个我自己的故事和一个我认识的 JavaScript 程序员以各种形式告诉我的故事。



许多年前，作为一名学术研究人员，我接触到了 Python 并爱上了它。当时我一直在用 C++编写一些相当复杂的模拟程序，而 Python 的简洁与强大，相较于那些繁琐的 Makefile、声明、定义等，犹如一股清新的空气。编程变得有趣起来。Python 是完美的粘合剂，能与我的 C++库良好协作（Python 当时和现在都不是速度之王），并且能极其轻松地完成那些在底层语言中令人头疼的事情（例如文件 I/O、数据库访问和序列化）。我开始用 Python 编写所有的图形用户界面（GUI）和可视化程序，使用 wxPython、PyQt 以及一大堆其他令人耳目一新的简易工具集。不幸的是，尽管其中一些工具非常酷，我很想与世界分享，但打包、分发它们，并确保它们仍能与现代库兼容所需的努力，是我难以逾越的障碍。

当时，理论上存在一个完美的通用分发系统来发布我精心打造的软件——那就是网络浏览器。网络浏览器几乎存在于地球上的每一台计算机上（过去如此，现在依然如此），并且内置了各自的解释型编程语言：一次编写，到处运行。但 Python 无法在浏览器的沙盒中运行，而且浏览器当时无法处理复杂的图形和可视化，基本上仅限于静态图像和偶尔的[jQuery 变换](https://jquery.com)。JavaScript 是一种“玩具”语言，与一个非常慢的解释器绑定，除了做一些[DOM](https://oreil.ly/QnE0a)小把戏外，几乎无法与我能在桌面端用 Python 实现的功能相提并论。因此，这条路被直接排除了。我的可视化作品渴望出现在网络上，但当时无路可走。

快进十年左右，得益于 Google 及其 V8 引擎引发的军备竞赛，JavaScript 的速度提升了几个数量级；事实上，它现在比 Python 快得多。^(1) HTML 也以 HTML5 的形式进行了整顿。它变得更容易使用，样板代码少了很多。像可缩放矢量图形（SVG）这样过去执行宽松且明显不稳定的协议，在强大的可视化库（尤其是 D3）的推动下，已经变得相当稳固。现代浏览器必须良好地支持 SVG，并且越来越多地支持以 WebGL 及其衍生品（如 THREE.js）形式呈现的 3D 技术。我过去在 Python 中做的可视化，现在可以在你的本地网络浏览器中实现了，而且好处是，只需付出很少的努力，它们就可以被世界上所有的台式机、笔记本电脑、智能手机和平板电脑访问。

那么，为什么 Python 开发者们没有蜂拥而至，以他们自己决定的形式将数据发布出去呢？毕竟，除了自己动手，剩下的选择就是交给别人，而我认识的大多数数据科学家都认为这远非理想。嗯，首先有*网络开发*这个术语，它意味着复杂的标记、晦涩的样式表、一大堆需要学习的新工具、需要掌握的 IDE。然后是 JavaScript 本身，一门奇怪的语言，直到最近还被视为不过是个玩具，有点不伦不类。我的目标是直面这些痛点，并向你展示，只需极少量的 HTML 和 CSS 样板代码，你就能构建现代网络可视化（通常是单页应用），让你专注于编程，并且对于 Python 开发者来说，JavaScript 是一个轻松的跨越。但你不必非得跨越；第 2 章是一座语言桥梁，旨在通过突出共同元素并提供简单的翻译，帮助 Python 开发者和 JavaScript 开发者弥合语言之间的鸿沟。

第二个故事是我认识的 JavaScript 数据可视化开发者中常见的一个。在 JavaScript 中处理数据远非理想。重量级库很少，尽管该语言最近的功能增强使得数据处理更加愉快，但仍然没有真正的数据处理生态系统可言。因此，一方面有功能极其强大的可视化库（D3 始终是最重要的库），另一方面是清理和处理任何交付到浏览器的数据的能力，两者之间存在明显的不对称。所有这些都要求你在另一种语言或像 Tableau 这样的工具包中进行数据清理、处理和探索，而这常常演变为零敲碎打地使用记忆模糊的 Matlab、学习曲线陡峭的 R，或者一两个 Java 库。

像[Tableau](https://www.tableau.com)这样的工具包，虽然令人印象深刻，但对程序员来说最终常常令人沮丧。在图形用户界面中无法复制一门优秀的通用编程语言的表现力。此外，如果你想创建一个小型网络服务器来提供处理后的数据呢？那意味着你至少需要学习一门新的、具备网络开发能力的语言。

换句话说，开始拓展数据可视化的 JavaScript 开发者正在寻找一个互补的数据处理技术栈，它需要最少的时间投入，并且学习曲线最平缓。

## 使用本书的最低要求

我总是不太愿意对人们的探索设置限制，特别是在编程和网络领域，这里充满了自学者（否则在学术殿堂远远落后于潮流的情况下，人们该如何学习？），他们学习得又快又猛，不受过去学习中那些正式约束的束缚，学得自由自在。Python 和 JavaScript 在编程语言方面几乎是最简单的，都是最佳入门语言的有力候选。理解代码的认知负担并不大。

本着这种精神，有些专家程序员，即使没有任何 Python 和 JavaScript 的经验，也能消化这本书，并在一周内编写出自定义库。

对于刚接触 Python 或 JavaScript 的初学者程序员来说，这本书可能对你来说太高级了，我建议利用如今大量存在的书籍、网络资源、视频教程等，这些让学习变得如此容易。专注于个人的痛点，一个你想解决的问题，通过实践来学习编程——这是唯一的方法。

对于那些在 Python 或 JavaScript 方面有一定编程经验的人，我建议的入门门槛是：你已经一起使用过几个库，理解你所用语言的基本惯用法，并且能够看懂一段陌生的代码，大致把握其脉络——换句话说，Python 开发者能够使用标准库的几个模块，JavaScript 开发者使用过一些库，并且能理解其源代码的几行内容。

# 为什么选择 Python 和 JavaScript？

为什么选择 JavaScript 是个容易回答的问题。在现在和可预见的未来，只有一门一流的、基于浏览器的编程语言。尽管有过各种扩展、增强和取代的尝试，但经典的、纯正的 JavaScript 仍然占据主导地位。如果你想构建现代的、动态的、交互式的可视化作品，并且只需按一下按钮就能将它们发布到世界，那么在某个时刻你必然会遇到 JavaScript。你可能不需要精通它，但基本的熟练度是进入现代数据科学最激动人心的领域之一的基本入场券。这本书将带你入门。

## 为什么不在浏览器中使用 Python？

最近有一些尝试在浏览器中运行有限版本的 Python。例如，[Pyodide](https://github.com/pyodide/pyodide)是 CPython 到 WebAssembly 的移植。这些尝试令人印象深刻且有趣，但目前在 Python 中制作网络图表的主要方式是通过一个中间库自动转换。



目前有一些非常令人印象深刻的项目，旨在让用 Python 生成的可视化图表（通常基于[Matplotlib](https://matplotlib.org)）能够在浏览器中运行。它们通过将 Python 代码转换为基于`canvas`或`svg`绘图上下文的 JavaScript 来实现这一点。其中最流行和成熟的是[Plotly](https://plot.ly)和[Bokeh](https://bokeh.pydata.org/en/latest)。在第 14 章中，你将看到如何使用 Plotly 在 Jupyter notebook 中生成图表并将其转移到网页上。对于许多用例来说，这是一个非常棒的数据可视化工具，值得加入你的工具箱。

尽管这些 JavaScript 转换器背后有着出色的编码和许多可靠的应用场景，但它们确实存在很大的局限性：

*   自动代码转换可能确实能完成任务，但生成的代码通常对人类来说相当难以理解。

*   使用功能强大的基于浏览器的 JavaScript 开发环境来调整和定制生成的图表可能会很痛苦。我们将在第 14 章中看到如何通过使用 Plotly 的 JS API 来缓解这种痛苦。

*   你只能使用这些库中当前可用的图表类型子集。

*   目前的交互性非常基础。自定义用户控件最好在 JavaScript 中使用浏览器的开发者工具来完成。

请记住，构建这些库的人必须是 JavaScript 专家，所以如果你想理解他们所做的任何事情并最终能够表达自己，那么你就必须掌握一些 JavaScript。

## 为什么选择 Python 进行数据处理

为什么你应该选择 Python 来满足数据处理需求，这个问题稍微复杂一些。首先，在数据处理方面，确实有很好的替代方案。让我们来讨论几个候选方案，从企业巨头 Java 开始。

### Java

在其他主要的通用编程语言中，只有 Java 提供了与 Python 类似的丰富生态系统，并且原生速度也相当快。但是，虽然 Java 比 C++等语言容易编程得多，但在我看来，它并不是一种特别令人愉快的编程语言，因为它有太多繁琐的样板代码和冗长的表述。这种东西过一段时间就会变得沉重，让编码工作变得艰难。至于速度，Python 的默认解释器很慢，但 Python 是一种很好的*胶水*语言，可以与其他语言很好地协作。NumPy（及其依赖 pandas）、SciPy 等大型 Python 数据处理库就展示了这种能力，它们使用 C++和 Fortran 库来完成繁重的工作，同时提供简单脚本语言的易用性。

### R

直到最近，老牌的 R 一直是许多数据科学家的首选工具，也可能是 Python 在该领域的主要竞争对手。和 Python 一样，R 受益于一个非常活跃的社区、一些很棒的工具（如绘图库 ggplot2）以及专门为数据科学和统计学设计的语法。但这种专业性是一把双刃剑。因为 R 是为特定目的而开发的，这意味着，例如，如果你想编写一个 Web 服务器来提供你用 R 处理的数据，你就必须跳转到另一种语言，承担相应的学习成本，或者尝试以一种削足适履的方式拼凑出一些东西。Python 的通用性和丰富的生态系统意味着，除了 JavaScript 可视化之外，你几乎可以完成数据处理管道所需的一切，而无需离开它的舒适区。就个人而言，为了这一点语法上的笨拙，这是一个小小的牺牲。

### 其他选择

除了用 Python 进行数据处理，还有其他替代方案，但没有一个能接近一种通用、易用且拥有丰富库生态系统的编程语言所提供的灵活性和强大功能。例如，Matlab 和 Mathematica 等数学编程环境拥有活跃的社区和大量优秀的库，但它们几乎不能算作通用语言，因为它们被设计在封闭的环境中使用。它们也是专有的，这意味着需要大量的初始投资，并且与 Python 彻底开源的环境氛围不同。

像[Tableau](https://www.tableau.com)这样的 GUI 驱动的数据可视化工具是伟大的创造，但很快就会让习惯于编程自由的人感到沮丧。只要按照它们的规则来，它们往往工作得很好。一旦偏离指定的路径，很快就会变得痛苦。

## Python 一直在变得更好

就目前情况而言，我认为可以充分论证 Python 是新兴数据科学家的首选语言。但事情并非一成不变；事实上，Python 在这个领域的能力正以惊人的速度增长。客观地说，我已经用 Python 编程超过 20 年了，如果找不到一个 Python 模块来帮助解决手头的问题，我通常会感到惊讶，但我发现自己对 Python 数据处理能力的增长感到惊讶，每周都会出现一个新的、强大的库。举个例子，Python 在统计分析库方面传统上比较薄弱，R 遥遥领先。最近，一些强大的模块，如 statsmodels，已经开始迅速缩小这一差距。

Python 是一个蓬勃发展的数据处理生态系统，拥有几乎无与伦比的通用性，并且每周都在变得更好。难怪社区中有这么多人处于如此兴奋的状态——这确实令人振奋。

至于浏览器中的可视化，好消息是 JavaScript 的作用远不止于其在 Web 生态系统中的特权地位，甚至是独占地位。得益于一场解释器军备竞赛，其性能实现了惊人的飞跃，再加上一些强大的可视化库（如 D3，它可以补充任何语言），JavaScript 现在具备了真正的实力。

简而言之，Python 和 JavaScript 是 Web 数据可视化的绝佳互补，彼此都需要对方来提供至关重要的缺失部分。

# 你将学到什么

我们的数据可视化工具链中有一些大型的 Python 和 JavaScript 库，全面覆盖它们需要多本书。然而，我认为大多数库的基础知识，尤其是本书涵盖的那些，可以相当快地掌握。专业知识需要时间和实践，但要达到高效工作所需的基础知识，可以说是唾手可得。

从这个意义上说，本书旨在为你提供一个坚实的实用知识基础，足以支撑未来的发展。我的目标是让学习曲线尽可能平缓，并让你掌握开始精进技艺所需的实践技能，从而度过最初的攀登阶段。

本书强调实用主义和最佳实践。它将涵盖相当多的内容，没有足够的空间进行许多理论上的旁枝末节。我涵盖了工具链中最常用的库的那些方面，并为你指明其他问题的资源。大多数库都有一组核心的函数、方法、类等，这是主要的功能子集。掌握了这些，你实际上就能开始做事了。最终，你会发现有些痒处是这些无法挠到的，那时好的书籍、文档和在线论坛将成为你的朋友。

## 库的选择

在选择本书中使用的库时，我考虑了三点：

*   开源且[免费（如免费啤酒）](https://oreil.ly/WwriM)——你不需要额外投资任何金钱来使用本书学习。

*   长久性——通常是成熟的、社区驱动的和流行的。



*   精选最佳工具（假设其拥有良好的支持和活跃的社区），在流行度与实用性之间取得了理想的平衡。

你在这里学到的技能应该在很长一段时间内都具有相关性。通常，我们选择了那些显而易见的候选者——可以说是那些能够独当一面的库。在适当的地方，我会强调其他选择，并给出我选择的理由。

## 预备知识

在开始我们诺贝尔数据集穿越工具链的变革之旅之前，需要一些预备章节。这些章节涵盖了使后续工具链章节运行更顺畅所需的基本技能。前几章涵盖以下内容：

第 2 章，“Python 与 JavaScript 之间的语言学习桥梁”

在 Python 和 JavaScript 之间搭建语言桥梁

第 3 章，“使用 Python 读写数据”

如何使用 Python 通过各种文件格式和数据库传递数据

第 4 章，“Web 开发入门”

涵盖本书所需的基础 Web 开发知识

这些章节既是教程，也是参考，你可以直接跳到工具链部分开始学习，需要时再回过头来查阅。

# 数据可视化工具链

本书的主要部分展示了数据可视化工具链，跟随一个诺贝尔奖获得者数据集从原始、刚抓取的数据到引人入胜的交互式 JavaScript 可视化的旅程。在收集过程中，展示了多个大型库的提炼和转换过程，总结在图 I-2 中。这些库是我们工具链的工业车床：丰富、成熟的工具，展示了 Python+JavaScript 数据可视化技术栈的强大功能。以下部分简要介绍了我们工具链的五个阶段及其主要库。

![dpj2 02](img/dpj2_02.png)

###### 图 I-2\. 数据可视化工具链

## 1\. 使用 Scrapy 抓取数据

任何数据可视化者面临的第一个挑战都是获取他们需要的数据，无论是受请求启发还是为了满足个人需求。如果你非常幸运，数据会以原始形式交付给你，但更多时候你必须自己去寻找。我将介绍你可以使用 Python 从网络获取数据的各种方式（例如，网络 API 或 Google 电子表格）。工具链演示中使用的诺贝尔奖数据集是使用`Scrapy`从其维基百科页面抓取的。^(2)

Python 的`Scrapy`是一个工业级的抓取工具，它处理所有的数据节流和媒体管道，如果你计划抓取大量数据，这些功能是不可或缺的。抓取通常是获取你感兴趣数据的唯一途径，一旦你掌握了`Scrapy`的工作流程，所有那些以前无法访问的数据集都只需一个爬虫即可获取。^(3)

## 2\. 使用 pandas 清洗数据

数据可视化的一个公开秘密是，几乎所有数据都是脏的，将其转化为可用数据可能比预期花费更多时间。这是一个不那么光鲜的过程，很容易占用你一半以上的时间，因此更有理由要熟练掌握并使用正确的工具。

`pandas`是 Python 数据处理生态系统中的重要角色。它是一个 Python 数据分析库，其主要组件是`DataFrame`，本质上是一个可编程的电子表格。`pandas`扩展了`NumPy`（Python 强大的数值库）到异构数据集的领域，即数据可视化者必须处理的那种分类、时序和有序信息。

除了非常适合交互式探索数据（使用其内置的`Matplotlib`绘图）之外，`pandas`也非常适合数据清洗的繁重工作，可以轻松定位重复记录、修复有问题的日期字符串、查找缺失字段等。

## 3\. 使用 pandas 和 Matplotlib 探索数据

在开始将数据转化为可视化之前，你需要理解它。数据中隐藏的模式、趋势和异常将为你试图讲述的故事提供信息，无论是解释小部件年销售额的近期增长，还是展示全球气候变化。

结合`IPython`（增强版的 Python 解释器），`pandas`和`Matplotlib`（以及`seaborn`等扩展）提供了一种极好的交互式探索数据的方式，可以从命令行生成丰富的内联图表，对数据进行切片和切块以揭示有趣的模式。这些探索的结果可以轻松保存到文件或数据库，然后传递给你的 JavaScript 可视化。

## 4\. 使用 Flask 提供数据

一旦你探索并完善了数据，就需要将其提供给 Web 浏览器，在那里像`D3`这样的 JavaScript 库可以对其进行转换。使用像 Python 这样的通用语言的一大优势在于，它既能用几行代码轻松搭建 Web 服务器，也能使用像`NumPy`和`SciPy`这样的专用库处理大型数据集。^(4) `Flask`是 Python 最受欢迎的轻量级服务器，非常适合创建小型的、RESTful^(5) API，JavaScript 可以使用这些 API 从服务器（文件或数据库）获取数据到浏览器。正如我将演示的，你可以用几行代码创建一个 RESTful API，能够从 SQL 或 NoSQL 数据库提供数据。

## 5\. 使用 Plotly 和 D3 将数据转化为交互式可视化

一旦数据被清洗和完善，我们就进入了可视化阶段，在此阶段呈现数据集的选定视图，可能允许用户交互式地探索它们。根据数据的不同，这可能涉及传统图表、地图或新颖的可视化。

`Plotly`是一个出色的图表库，允许你在 Python 中开发图表并将其转移到 Web 上。正如我们将在第 14 章中看到的，它还有一个模仿 Python API 的 JavaScript API，免费为你提供一个原生的 JS 图表库。

`D3`是 JavaScript 的强大可视化库，可以说是无论语言如何都最强大的可视化工具之一。我们将使用`D3`创建一个新颖的诺贝尔奖可视化，包含多个元素和用户交互，允许人们探索数据集以寻找感兴趣的项目。`D3`可能具有挑战性，但我会让你快速上手，并准备好在实践中磨练你的技能。

## 较小的库

除了涵盖的大型库之外，还有大量的小型库作为辅助。这些是不可或缺的小工具，是工具链中的锤子和扳手。Python 尤其拥有极其丰富的生态系统，几乎为每一种可想象的工作都提供了小型、专业的库。在强大的辅助阵容中，一些特别值得一提的是：

`Requests`

Python 的首选 HTTP 库，完全配得上其座右铭“为人类设计的 HTTP”。`Requests`远优于 Python 内置的`urllib2`。

`SQLAlchemy`

最好的 Python SQL 工具包和对象关系映射器（ORM）。它功能丰富，使得使用各种基于 SQL 的数据库变得相对轻松。

`seaborn`

Python 绘图利器`Matplotlib`的绝佳补充，它添加了一些非常有用的图表类型，包括一些对数据可视化者特别有用的统计图表。它还添加了可以说更优的美学效果，覆盖了`Matplotlib`的默认设置。

`Crossfilter`



尽管 JavaScript 的数据处理库仍在发展中，但近期已涌现出一些非常实用的库，其中 `Crossfilter` 尤为突出。它能够对行列式数据集进行极快速的过滤，非常适合数据可视化工作——这并不奇怪，因为它的创建者之一正是 D3 之父迈克·博斯托克。

`marshmallow`

一个出色且非常便捷的库，用于在复杂数据类型（如对象）与 Python 原生数据类型之间进行相互转换。

# 使用本书

虽然本书的不同部分遵循数据转换的流程，但无需从头到尾通读。第一部分提供了基于 Python 和 JavaScript 的 Web 数据可视化基础工具包，其中必然包含许多读者熟悉的内容。你可以挑选自己不了解的部分学习，并根据需要回顾（后续章节会有相应的回溯链接）。对于精通 Python 和 JavaScript 的读者来说，语言学习桥梁部分可能并非必需，但其中或许仍有一些有用的要点。

本书的其余部分，沿着我们的工具链，将一个相当平淡的网页列表逐步转化为一个功能完备的交互式 D3 可视化应用，各部分基本上是自成一体的。如果你想直接跳到第三部分，使用 `pandas` 进行数据清洗和探索，请便，但请注意，该部分假设你已有一个脏的诺贝尔奖数据集。如果时间允许，你稍后可以了解该数据集是如何通过 `Scrapy` 生成的。同样，如果你想直接进入第四部分（第四部分）和第五部分（第五部分）创建诺贝尔奖可视化应用，请注意，它们假设你已有一个干净的诺贝尔奖数据集。

无论你选择哪条路径，我建议最终目标是掌握本书涵盖的所有基本技能，如果你打算将数据可视化作为职业的话。

# 一点背景

这是一本实用的书籍，假设读者对自己想要可视化什么、可视化应呈现何种外观和感觉有相当清晰的想法，并且渴望立即着手实践，不受过多理论的束缚。然而，借鉴数据可视化的历史既能阐明本书的核心主题，也能提供宝贵的背景信息。它还有助于解释为何现在是进入该领域的激动人心时刻：技术创新正在推动新颖的数据可视化形式，而人们正努力解决如何呈现互联网产生的日益增多的多维数据问题。

数据可视化背后有着令人印象深刻的理论体系，并且市面上有一些很棒的书籍，我推荐阅读（参见“推荐书籍”获取精选列表）。理解人类如何视觉化获取信息的实际益处再怎么强调也不为过。例如，可以很容易地证明，饼图几乎总是呈现比较数据的糟糕方式，而简单的条形图则优越得多。通过进行心理测量实验，我们现在相当清楚如何“欺骗”人类视觉系统，使数据中的关系更难把握。相反，我们可以证明某些视觉形式接近于放大对比度的最优形式。这些文献至少提供了一些有用的经验法则，为任何特定的数据叙事指明了好的候选形式。

本质上，良好的数据可视化试图呈现从世界测量中收集的数据（经验性的）或作为抽象数学探索的产物（例如，[曼德博集合](https://oreil.ly/w5BIV)的美丽分形图案），其方式旨在引出或强调可能存在的任何模式或趋势。这些模式可以是简单的（例如，按国家划分的平均体重），也可以是复杂统计分析的产物（例如，高维空间中的数据聚类）。

在其未转换的状态下，我们可以想象这些数据像一团模糊的数字或类别云一样漂浮着。任何模式或相关性都完全模糊不清。人们很容易忘记，但朴素的电子表格（图 I-3 a）就是一种数据可视化——将数据整理成行列形式是为了驯服它，使其操作更容易，并突出差异（例如，精算簿记）。当然，大多数人并不擅长在数字行中发现模式，因此开发了更易于理解的视觉形式来与我们的视觉皮层（人类感知世界信息的主要通道）互动。于是出现了条形图、饼图^(6)和折线图。人们运用更具想象力的方式来提炼统计数据，使其更易于理解，其中最著名的例子之一是查尔斯·约瑟夫·米纳德对拿破仑 1812 年灾难性俄罗斯战役的可视化（图 I-3 b）。

图 I-3 b 中较浅的棕褐色流线显示了拿破仑军队向莫斯科的进军；黑线显示了撤退。流线的粗细代表了拿破仑军队的规模，随着伤亡增加而变细。下方的温度图表用于指示沿途各地的温度。请注意米纳德优雅地结合了多维数据（伤亡统计、地理位置和温度）来呈现大屠杀的景象，这种方式在其他任何情况下都难以把握（想象一下从伤亡图表跳转到地点列表并建立必要的联系）。我认为，现代交互式数据可视化面临的主要问题与米纳德所面临的完全相同：如何超越传统的一维条形图（对许多事情来说非常有效），并开发新的方法来有效传达跨维度的模式。

![dpj2 03](img/dpj2_03.png)

###### 图 I-3\. (a) 早期的电子表格和 (b) 查尔斯·约瑟夫·米纳德对拿破仑 1812 年俄罗斯战役的可视化

直到最近，我们对图表的大部分体验与查尔斯·约瑟夫·米纳德的观众并无太大不同。它们是预先渲染且静态的，展示了数据的一个侧面——希望是重要且有洞察力的，但完全由作者控制。从这个意义上说，用计算机屏幕像素替代真实的墨点只是分发规模的变化。

向互联网的飞跃只是将新闻纸换成了像素，可视化仍然不可点击且是静态的。最近，一些强大的可视化库（其中 `D3` 尤为突出）与 JavaScript 性能的巨大提升相结合，为一种新型可视化打开了道路：这种可视化易于访问、动态，并且真正鼓励探索和发现。数据探索与呈现之间的清晰界限变得模糊。这种新型数据可视化是本书的重点，也是数据可视化在 Web 领域如此令人兴奋的原因。人们正在尝试创造新的数据可视化方式，使其对终端用户更易于访问/更有用。这无异于一场革命。

# 总结



网络数据可视化领域正处在一个激动人心的时期，交互式可视化创新层出不穷，其中许多（即使不是大多数）都是基于 D3 开发的。JavaScript 是唯一基于浏览器的语言，因此酷炫的视觉效果必然要用它来编码（或转换为它）。但 JavaScript 缺乏现代数据可视化中那个不那么引人注目却同样至关重要的元素所需的工具或环境：数据的聚合、整理和处理。这正是 Python 大显身手的地方，它提供了一种通用、简洁且极其易读的编程语言，并能访问日益丰富的一流数据处理工具。其中许多工具利用了非常快速、底层的库的力量，使得 Python 数据处理既快速又简便。

本书将介绍其中一些重量级工具，以及一系列其他较小但同样重要的工具。它还将展示 Python 和 JavaScript 如何协同工作，为任何希望将可视化作品发布到互联网上的人提供最佳的数据可视化技术栈。

接下来是本书的第一部分，涵盖工具链所需的预备技能。你可以现在就学习，也可以直接跳到第二部分开始工具链的学习，需要时再回头参考。

# 推荐书目

以下是几本关键的数据可视化书籍，旨在激发你的兴趣，内容涵盖从交互式仪表盘到精美且富有洞察力的信息图表。

*   Bertin, Jacques. *Semiology of Graphics: Diagrams, Networks, Maps*. Esri Press, 2010.

*   Cairo, Alberto. *The Functional Art*. New Riders, 2012.

*   Few, Stephen. *Information Dashboard Design: Displaying Data for At-a-Glance Monitoring*, 2nd Ed. Analytics Press, 2013.

*   Rosenberg, Daniel and Anthony Grafton. *Cartographies of Time: A History of the Timeline*. Princeton Architectural Press, 2012.

*   Tufte, Edward. *The Visual Display of Quantitative Information*, 2nd Ed. Graphics Press, 2001.

*   Wexler, Steve. *The Big Book of Dashboards*. Wiley, 2017.

*   Wilke, Claus. *Fundamentals of Data Visualization*. O’Reilly, 2019. ([免费在线版本](https://clauswilke.com/dataviz).)

^(1) 参见[Benchmarks Game 网站](https://oreil.ly/z6T6R)上一个相当令人震惊的比较。

^(2) [网络爬虫](https://oreil.ly/g3LPa)是一种从网站提取信息的计算机软件技术，通常涉及获取和解析网页。

^(3) Scrapy 的控制器被称为蜘蛛。

^(4) 科学 Python 库，是 NumPy 生态系统的一部分。

^(5) REST 是 Representational State Transfer 的缩写，是基于 HTTP 的 Web API 的主流风格，非常推荐使用。

^(6) 威廉·普莱费尔 1801 年的《统计纲要》有着开创饼图这一可疑殊荣。

# 第一部分. 基础工具包

本书的第一部分为即将到来的工具链提供了一个基础工具包，兼具教程和参考功能。考虑到目标受众的知识范围相当广泛，可能会涵盖一些你已经了解的内容。我的建议是，挑选你需要的材料来填补知识空白，或者快速浏览你已知的内容作为复习。

如果你确信自己已经掌握了基础工具包，可以随时跳到第二部分开始我们的工具链之旅。

### 提示

你可以在[本书的 GitHub 仓库](https://github.com/Kyrand/dataviz-with-python-and-js-ed-2)中找到本部分的代码。

# 第 1 章. 开发环境设置

本章涵盖使用本书所需的下载和软件安装，并概述了一个推荐的开发环境。如你所见，这并不像过去可能那么繁琐。我将分别介绍 Python 和 JavaScript 的依赖项，并简要概述跨语言 IDE。

# 配套代码

本书涵盖的大部分代码都有一个 GitHub 仓库，包括完整的诺贝尔奖可视化项目。要获取它，只需执行[`git clone`](https://git-scm.com/docs/git-clone)到一个合适的本地目录：

```
$ git clone https://github.com/Kyrand/dataviz-with-python-and-js-ed-2.git
```

这将创建一个本地的`dataviz-with-python-and-js-v2`目录，其中包含本书涵盖的关键源代码。

# Python

本书涵盖的大部分库都是基于 Python 的，但过去为各种操作系统及其特性提供全面安装说明可能是一项艰巨的任务，而现在由于[Anaconda](https://www.anaconda.com)的存在，这变得容易多了。Anaconda 是一个 Python 平台，它将大多数流行的分析库捆绑在一个便捷的包中。本书假设你使用的是 Python 3，它于 2008 年发布，现已稳固确立。

## Anaconda

安装一些大型 Python 库过去本身就是一项挑战，特别是那些依赖于复杂的底层 C 和 Fortran 包的库，如 NumPy。现在这变得容易多了，大多数库都可以使用 Python 的`easy_install`配合`pip`命令轻松安装：

```
$ pip install NumPy
```

但一些大型数值计算库仍然难以安装。依赖管理和版本控制（你可能需要在同一台机器上使用不同版本的 Python）会使事情变得更加棘手，而这正是 Anaconda 大显身手的地方。它会处理所有的依赖检查和二进制安装，这样你就不必操心了。对于像本书这样的书来说，它也是一个非常方便的资源。

要获取免费的 Anaconda 安装，只需将浏览器导航到[Anaconda 网站](https://oreil.ly/4FkCT)，选择适合你操作系统的版本（最好是 Python 3.5 或更高版本），然后按照说明操作。Windows 和 OS X 有一个图形安装程序（只需下载并双击），而 Linux 需要你运行一个小的 bash 脚本：

```
$ bash Anaconda3-2021.11-Linux-x86_64.sh
```

以下是最新安装说明：

*   [适用于 Windows](https://oreil.ly/KErTO)

*   [适用于 macOS](https://oreil.ly/5cVfC)

*   [适用于 Linux](https://oreil.ly/tIQT5)

我建议在安装 Anaconda 时坚持使用默认设置。

官方检查指南可以在[Anaconda 网站](https://oreil.ly/tL7c9)找到。Windows 和 macOS 用户可以使用 Anaconda 的 Navigator 图形界面，或者与 Linux 用户一起使用 Conda 命令行界面。

## 安装额外库

Anaconda 包含了本书涵盖的几乎所有 Python 库（完整列表请参见[Anaconda 文档](https://oreil.ly/c2vRS)）。当我们需要一个非 Anaconda 库时，我们可以使用[`pip`](https://oreil.ly/b0Eni)（Pip Installs Python 的缩写），这是安装 Python 库的事实标准。使用`pip`安装非常简单。只需在命令行中调用`pip install`，后跟包的名称，它就应该会被安装，或者运气好的话，会给出一个合理的错误信息：

```
$ pip install dataset
```

### 虚拟环境

[虚拟环境](https://oreil.ly/x7Uq5)提供了一种创建沙盒化开发环境的方法，其中包含特定的 Python 版本和/或一组第三方库。使用这些虚拟环境可以避免用这些安装污染你的全局 Python 环境，并为你提供更大的灵活性（你可以尝试不同的包版本，或者在需要时更改 Python 版本）。虚拟环境的使用正在成为 Python 开发的最佳实践，我强烈建议你遵循这一做法。



Anaconda 附带了一个 `conda` 系统命令，使得创建和使用虚拟环境变得简单。让我们基于完整的 Anaconda 包，为本书创建一个专用的虚拟环境：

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

正如最后一条消息所说，要使用此虚拟环境，你只需 `source activate` 它（对于 Windows 机器，可以省略 `source`）：

```
$ source activate pyjsviz
discarding /home/kyran/anaconda/bin from PATH
prepending /home/kyran/.conda/envs/pyjsviz/bin to PATH
(pyjsviz) $
```

请注意，命令行会提供一个有用的提示，让你知道当前正在使用哪个虚拟环境。

`conda` 命令的功能远不止于方便地管理虚拟环境，它结合了 Python 的 `pip` 安装器和 `virtualenv` 命令等功能。你可以在 [Anaconda 文档](https://oreil.ly/KN0ZL) 中获得完整的介绍。

如果你熟悉标准的 Python 虚拟环境，那么它们现在通过被纳入 Python 标准库而变得更加易于使用。要从命令行创建一个虚拟环境：

```
$ python -m venv python-js-viz
```

这将创建一个名为 `python-js-viz` 的目录，其中包含虚拟环境的各种元素。这包括一些激活脚本。要在 macOS 或 Linux 上激活虚拟环境，请运行激活脚本：

```
$ source python-js-viz/bin/activate
```

在 Windows 机器上，运行 *.bat* 文件：

```
$ python-js-viz/Scripts/activate.bat
```

然后你可以使用 `pip` 将 Python 库安装到虚拟环境中，避免污染你的全局 Python 发行版：

```
$ (python-js-viz) pip install NumPy
```

要安装本书所需的所有库，你可以使用本书 [GitHub 仓库](https://github.com/Kyrand/dataviz-with-python-and-js-ed-2) 中的 *requirements.txt* 文件：

```
$ (python-js-viz) pip install -r requirements.txt
```

你可以在 [Python 文档](https://oreil.ly/dhCvZ) 中找到关于虚拟环境的信息。

## JavaScript

好消息是你根本不需要太多 JavaScript 软件。唯一必须拥有的是 Chrome/Chromium 网页浏览器，本书将使用它。它提供了当前浏览器中最强大的开发者工具集，并且是跨平台的。

要下载 Chrome，只需访问 [主页](https://oreil.ly/jNTUl) 并下载适合你操作系统的版本。系统应该会自动检测。

本书中使用的所有 JavaScript 库都可以在随附的 [GitHub 仓库](https://github.com/Kyrand/dataviz-with-python-and-js-ed-2) 中找到，但通常有两种方式将它们交付给浏览器。你可以使用内容分发网络（CDN），它能高效地缓存从分发网络检索到的库副本。或者，你可以使用本地库副本提供给浏览器。这两种方法都在 HTML 文档中使用 `script` 标签。

## 内容分发网络

使用 CDN，JavaScript 不是安装在你的本地机器上，而是由浏览器通过网络从最近的可用服务器检索。这应该会使事情变得非常快——比你自己提供内容更快。

要通过 CDN 包含一个库，你使用通常的 `<script>` 标签，通常放在 HTML 页面的底部。例如，以下调用添加了当前版本的 D3：

```
<script
 src="https://cdnjs.cloudflare.com/ajax/libs/d3/7.1.1/d3.min.js"
 charset="utf-8">
</script>
```

## 本地安装库

如果你需要在本地安装 JavaScript 库，例如，因为你预计会做一些离线开发工作或无法保证互联网连接，有几种相当简单的方法可以做到。

你可以直接下载单独的库并将它们放在本地服务器的静态文件夹中。这是一个典型的文件夹结构。第三方库放在根目录下的 *static/libs* 目录中，如下所示：

```
nobel_viz/
└── static
    ├── css
    ├── data
    ├── libs
    │     └── d3.min.js
    └── js
```

如果你这样组织文件，现在要在脚本中使用 D3，就需要使用 `<script>` 标签进行本地文件引用：

```
<script src="/static/libs/d3.min.js"></script>
```

# 数据库

对于中小型数据可视化项目，推荐的数据库是出色的、无服务器的、基于文件的、基于 SQL 的 [SQLite](https://www.sqlite.org)。本书演示的整个数据可视化工具链都使用了这个数据库，它也是你真正需要的唯一数据库。

本书还涵盖了与 [MongoDB](https://www.mongodb.org) 的基本 Python 交互，这是最流行的非关系型或 [NoSQL 数据库](https://oreil.ly/uvX4e)：

SQLite

SQLite 应该是 macOS 和 Linux 机器的标准配置。对于 Windows，请遵循 [此指南](https://oreil.ly/Ck6qR)。

MongoDB

你可以在 [MongoDB 文档](https://oreil.ly/JIt8R) 中找到各种操作系统的安装说明。

请注意，我们将直接使用或通过构建在它之上的库来使用 Python 的 [SQLAlchemy](https://www.sqlalchemy.org) SQL 库。这意味着我们可以通过更改一两行配置，将任何 SQLite 示例转换为另一个 SQL 后端（例如，[MySQL](https://www.mysql.com) 或 [PostgreSQL](https://www.postgresql.org)）。

## 启动并运行 MongoDB

MongoDB 的安装可能比某些数据库稍微棘手一些。如前所述，你完全可以遵循本书的内容而无需经历安装基于服务器的 MongoDB 的麻烦，但如果你想尝试一下或发现自己在工作中需要使用它，以下是一些安装说明：

对于 OS X 用户，请查看 [官方文档](https://oreil.ly/zTEH5) 了解 MongoDB 安装说明。

官方文档中的这份 [Windows 专用指南](https://oreil.ly/OI5gB) 应该能让你的 MongoDB 服务器启动并运行。你可能需要使用管理员权限来创建必要的数据目录等。

如今，你更常将 MongoDB 安装到基于 Linux 的服务器上，最常见的是 Ubuntu 变体，它使用 [deb](https://oreil.ly/rRQrG) 文件格式来分发其软件包。[官方 MongoDB 文档](https://oreil.ly/SrRzJ) 很好地涵盖了 Ubuntu 的安装。

MongoDB 使用一个 *data* 目录来存储数据，根据你的安装方式，你可能需要自己创建这个目录。在 OS X 和 Linux 系统上，默认是根目录下的 *data* 目录，你可以使用 `mkdir` 以超级用户（`sudo`）身份创建它：

```
$ sudo mkdir /data
$ sudo mkdir /data/db
```

然后你需要将所有权设置为你自己：

```
$ sudo chown 'whoami' /data/db
```

在 Windows 上，安装 [MongoDB 社区版](https://oreil.ly/3Vtft) 时，你可以使用以下命令创建必要的 *data* 目录：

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

MongoDB 的安装可能比较棘手。例如，当前的 Ubuntu 变体（> 版本 22.04）存在 [不兼容的 SSL 库](https://oreil.ly/ShOjF)。如果你安装了 [Docker](https://oreil.ly/ZF5Uf)，那么在默认端口 27017 上运行一个可用的开发数据库只需一条命令：

```
$ sudo docker run -dp 27017:27017 -v local-mongo:/data/db
              --name local-mongo --restart=always mongo
```

这很好地规避了本地库不兼容等问题。

# 集成开发环境



正如我在"IDE、框架与工具的迷思"中解释的那样，你并不需要 IDE 来编写 Python 或 JavaScript 程序。现代浏览器（尤其是 Chrome）提供的开发工具意味着，你实际上只需要一个优秀的代码编辑器就能获得近乎最优的开发环境。

不过需要注意的是，如今中高级 JavaScript 开发往往涉及 React、Vue 和 Svelte 等框架，这些框架确实能从优秀 IDE 提供的丰富功能中受益，特别是处理多格式文件（HTML、CSS 和 JS 嵌套在一起）时。好消息是，免费可用的[Visual Studio Code](https://code.visualstudio.com)（VSCode）已成为现代 Web 开发的事实标准。它拥有几乎所有功能的插件，以及庞大活跃的社区，因此问题通常能快速得到解答，漏洞也能迅速被发现。

对于 Python，我尝试过几个专用 IDE，但都没能坚持使用。我主要想解决的是寻找一个不错的调试系统。用文本编辑器在 Python 中设置断点并不特别优雅，而使用命令行调试器`pdb`有时又显得过于老派。不过，Python 确实内置了相当完善的日志系统，这在一定程度上弥补了其默认调试方式的笨拙。VSCode 对 Python 编程来说相当不错，但也有一些 Python 专用 IDE 可以说更加流畅。

以下是我尝试过且不反感的几个 IDE，排名不分先后：

[PyCharm](https://www.jetbrains.com/pycharm)

这个选项提供扎实的代码辅助和良好的调试功能，很可能在资深 Python 开发者的最爱 IDE 投票中名列前茅。

[PyDev](https://pydev.org)

如果你喜欢 Eclipse 并且能忍受其相当大的占用空间，这可能很适合你。

[Wing Python IDE](https://www.wingware.com)

这是一个可靠的选择，拥有出色的调试器，并在十五年多的开发过程中不断进行增量改进。

# 总结

借助 Anaconda 等免费打包的 Python 发行版，以及免费网页浏览器中内置的复杂 JavaScript 开发工具，你的开发环境所需的 Python 和 JavaScript 核心组件只需点击几下即可获得。再加上一个喜欢的编辑器和一个选择的数据库，^(1)你就基本准备就绪了。还有一些额外的库，比如`node.js`，可能有用但不算必需品。既然我们已经建立了编程环境，接下来的章节将教授沿着工具链开始数据转换之旅所需的预备知识，首先从 Python 和 JavaScript 之间的语言桥梁开始。

^(1) SQLite 非常适合开发用途，无需在你的机器上运行服务器。

# 第 2 章 Python 与 JavaScript 之间的语言学习桥梁

本书可能最具雄心的方面在于它涉及两种编程语言。而且，它只要求你精通其中一种语言。这之所以可能，是因为 Python 和 JavaScript（JS）都是相当简单且有很多共同点的语言。本章的目标是找出这些共同点，并利用它们在两种语言之间搭建一座学习桥梁，使得在一种语言中掌握的核心技能可以轻松应用到另一种语言中。

在展示两种语言的关键相似点和差异之后，我将展示如何为 Python 和 JS 设置学习环境。本章的大部分内容将处理核心语法和概念差异，然后介绍我在数据可视化工作中经常使用的一些模式和惯用法。

# 相似点与差异

除了语法差异，Python 和 JavaScript 实际上有很多共同点。短暂适应后，切换使用它们几乎可以无缝衔接。^(1) 让我们从数据可视化开发者的角度来比较一下两者：

主要相似点如下：

*   两者都不需要编译步骤即可工作（即它们是解释型语言）。

*   两者都可以使用交互式解释器，这意味着你可以输入代码行并立即看到结果。

*   两者都有[垃圾回收](https://oreil.ly/3QDQA)，这意味着它们自动管理程序内存。

*   与 C++、Java 等语言相比，两者都没有头文件、包样板代码等。

*   两者都可以愉快地使用文本编辑器或轻量级 IDE 进行开发。

*   在两者中，函数都是一等公民，可以作为参数传递。

关键差异如下：

*   可能最大的差异是 JavaScript 是[单线程和非阻塞](https://oreil.ly/Ja0FW)的，使用异步 I/O。这意味着像文件访问这样简单的事情也需要使用[回调函数](https://oreil.ly/L9DA5)，该函数传递给另一个函数，并在某些代码（通常是异步地）完成时被调用。

*   JS 主要用于 Web 开发，直到最近还局限于浏览器，^(2) 而 Python 几乎无处不在。

*   JS 是 Web 浏览器中唯一的一等语言，Python 被排除在外。

*   Python 拥有全面的标准库，而 JS 只有一组有限的实用对象（例如`JSON`、`Math`）。

*   Python 拥有相当经典的面向对象类，而 JS 使用原型对象。

*   JS 缺乏重量级的通用数据处理库。^(3)

这里的差异强调了本书需要双语的原因。JavaScript 在浏览器数据可视化领域的垄断需要传统数据处理栈的补充。而 Python 拥有最好的数据处理栈。

# 与代码交互

Python 和 JavaScript 的一大优势在于，由于它们是即时解释的，你可以与它们进行交互。Python 的解释器可以从命令行运行，而 JavaScript 的解释器通常通过浏览器中的控制台访问，该控制台通常由内置开发工具提供。在本节中，我们将了解如何启动解释器会话并开始尝试你的代码。

# Python

目前最好的命令行 Python 解释器是[IPython](https://ipython.org)，它有三种形式：基本终端版本、增强图形版本和基于浏览器的笔记本。自 IPython 4.0 版本以来，后两者已被分离到[Jupyter](https://jupyter.org)项目中。Jupyter 笔记本是一个相当出色且相当新的创新，提供了一个基于浏览器的交互式计算环境。笔记本的巨大优势在于会话持久性和网络访问的可能性。^(4) 轻松共享编程会话（包括嵌入式数据可视化）的能力，使得笔记本成为极好的教学工具，也是恢复编程上下文的好方法。这就是为什么本书的 Python 章节都附带了 Jupyter 笔记本。

要启动 Jupyter 笔记本，只需在命令行运行`jupyter`：

```
$ jupyter notebook
[I 15:27:44.553 NotebookApp] Serving notebooks from local
directory:
...
[I 15:27:44.553 NotebookApp] http://localhost:8888/?token=5e09...
```

然后在指定的 URL（本例中为`http://localhost:8888`）打开浏览器标签页，开始阅读或编写 Python 笔记本。

## JavaScript



虽然启动服务器并不困难，但尝试运行 JavaScript 代码有很多无需启动服务器的选择。由于 JavaScript 解释器内置于所有现代网络浏览器中，因此有许多网站允许你尝试运行 JavaScript 代码片段，同时结合 HTML 和 CSS 查看结果。[CodePen](https://oreil.ly/ZtROX) 是一个不错的选择。这些网站非常适合分享代码和尝试代码片段，通常只需点击几下鼠标就能添加 `D3.js` 等库。

如果你想尝试运行单行代码或查询实时代码的状态，基于浏览器的控制台是你的最佳选择。在 Chrome 中，你可以通过组合键 `Ctrl-Shift-J`（在 Mac 上是 `Command + Option + J`）访问控制台。除了尝试运行小型 JS 代码片段外，控制台还允许你深入查看作用域内的任何对象，揭示其方法和属性。这是查询实时对象状态和搜索错误的好方法。

使用在线 JavaScript 编辑器的一个缺点是失去了你喜爱的编辑环境的功能，例如代码检查、熟悉的键盘快捷键等（参见 第 4 章）。在线编辑器往往比较基础，至少可以说是这样。如果你预计会进行长时间的 JavaScript 编程，并想使用你喜爱的编辑器，最好的选择是运行一个本地服务器。

首先，创建一个项目目录——例如命名为 `sandpit`——并添加一个包含 JS 脚本的最小 HTML 文件：

```
sandpit
├── index.xhtml
└── script.js
```

`index.xhtml` 文件只需要几行代码，包含一个可选的 `div` 占位符，你可以在此基础上开始构建可视化效果或尝试进行一些 DOM 操作：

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

在项目目录中使用 Python 的 `http` 模块启动你的开发服务器：

```
$ python -m http.server 8000
Serving HTTP on 0.0.0.0 port 8000 ...
```

然后在浏览器中打开 `http://localhost:8000`，按下 `Ctrl-Shift-J`（在 OS X 上是 `Cmd-Opt-J`）访问控制台，你应该会看到 图 2-1，显示了脚本的日志输出（更多细节请参见 第 4 章）。

![dpj2 0201](img/dpj2_0201.png)

###### 图 2-1. 输出到 Chrome 控制台

既然我们已经确定了如何运行示例代码，让我们开始在 Python 和 JavaScript 之间搭建一座桥梁。首先，我们将介绍两种语言在语法上的基本差异。正如你将看到的，这些差异相当小，很容易掌握。

# 基础桥接工作

在本节中，我将对比这两种语言编程的基本要素。

## 风格指南、PEP 8 和 use strict

JavaScript 的风格指南有点自由散漫（人们通常默认使用像 React 这样的大型库所采用的风格），而 Python 则有一个专门的 Python 增强提案（PEP）。我建议熟悉 PEP-8，但不要完全遵从它的指导。它在大多数事情上是正确的，但这里也有一些个人选择的空间。有一个方便的在线检查工具叫做 [PEP8 Online](http://pep8online.com)，它可以检测任何违反 PEP-8 的行为。许多 Python 开发者正在转向使用 [Black Python 代码格式化工具](https://oreil.ly/C9xWO)，它根据 PEP-8 接管格式化工作。

在 Python 中，你应该使用四个空格来缩进代码块。JavaScript 不那么严格，但两个空格是最常见的缩进方式。

JavaScript 最近新增的一个特性（ECMAScript 5）是 `'use strict'` 指令，它强制执行严格模式。这种模式强制执行一些良好的 JavaScript 实践，包括捕获意外的全局声明，我强烈建议使用它。要使用它，只需将该字符串放在函数或模块的顶部：

```
(function(foo){
  'use strict';
  // ...
}(window.foo = window.foo || {}));
```

## 驼峰命名法与下划线

JS 传统上使用驼峰命名法（例如 `processStudentData`）来命名变量，而 Python 根据 PEP-8，在其变量名中使用下划线（例如 `process_student_data`）（参见示例 2-3 和 2-4 的 B 部分）。按照惯例（在 Python 生态系统中，惯例比在 JS 中更重要），Python 对类声明使用大写的驼峰命名法（参见以下示例），对常量使用大写字母，对其他所有内容使用下划线：

```
FOO_CONST = 10
class FooBar(object): # ...
def foo_bar():
    baz_bar = 'some string'
```

## 导入模块，包含脚本

在代码中使用其他库，无论是自己的还是第三方的，都是现代编程的基础，这使得直到最近 JavaScript 还没有专门的方法来做到这一点就更加令人惊讶了。^(5) Python 有一个简单的导入系统，总体上运行得相当好。

JavaScript 方面的好消息是，自 ECMAScript 6 以来，JavaScript 已经解决了这个问题，增加了用于封装模块的 `import` 和 `export` 语句。我们现在有了 JavaScript 模块（通常以 `.mjs` 为后缀），可以导入和导出封装的函数和对象，这是一个巨大的进步。在 第 V 部分 中，我们将看到使用这些模块是多么容易。

在熟悉 JS 的过程中，你可能希望使用 `script` 标签导入第三方库，这通常会将它们作为对象添加到全局命名空间中。例如，为了使用 D3，你需要在 HTML 入口文件（通常是 `index.xhtml`）中添加以下 `script` 标签：

```
<!DOCTYPE html>
<meta charset="utf-8">
  <script src="http://d3js.org/d3.v7.min.js"></script>
```

现在你可以像这样使用 D3 库：

```
let r = d3.range(0, 10, 2)
console.log(r)
// out: [0, 2, 4, 6, 8]
```

Python 自带“开箱即用”的电池，提供了一套全面的库，涵盖了从扩展数据容器（`collections`）到处理 CSV 文件族（`csv`）的所有内容。如果你想使用其中一个，只需使用 `import` 关键字导入它：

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

这会将模块中的所有变量导入到当前命名空间，这几乎总是一个坏主意。其中一个变量可能会掩盖现有的变量，这违背了 Python“显式优于隐式”的最佳实践。这条规则的一个例外是，如果你正在交互式地使用 Python 解释器。在这种有限的上下文中，导入库中的所有函数以减少按键次数可能是有意义的；例如，如果你正在进行一些 Python 数学黑客工作，可以导入所有数学函数（`from math import *`）。

如果你导入一个非标准库，Python 会使用 `sys.path` 来尝试找到它。`sys.path` 包含：

*   包含导入模块的目录（当前目录）

*   `PYTHONPATH` 变量，包含一个目录列表

*   依赖于安装的默认路径，使用 `pip` 或 `easy_install` 安装的库通常会放在这里

大型库通常会被打包，分成子模块。这些子模块通过点表示法访问：

```
import matplotlib.pyplot as plt
```



包是通过文件系统中的 `__init__.py` 文件（通常为空）构建的，如示例 2-1 所示。`init` 文件的存在使得该目录对 Python 的导入系统可见。

### 示例 2-1\. 构建一个 Python 包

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

你可以从根目录（即示例 2-1 中的 `mypackage`）使用点号表示法访问 `sys.path` 上的包。`import` 的一个特殊情况是包内引用。示例 2-1 中的 `test_excel.py` 子模块可以绝对和相对地导入 `mypackage` 包中的子模块：

```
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

JavaScript 现在有了支持封装变量导入和导出的模块。JS 精选了其导入语法，使用了许多对 Python 开发者来说很熟悉的东西，但在我看来，它对此进行了改进。以下是简要概述：

假设我们有一个 JS 入口模块 `index.js`，它想使用 `lib` 目录中库模块 `libFoo.js` 的一些函数或对象。文件结构如下：

```
.
├── index.mjs
└── lib
    └── libFoo.mjs
```

在 `libFoo.mjs` 中，我们导出一个虚拟函数，并可以使用 `export default` 导出模块的单个对象，通常是一个包含例如实用方法的 API：

```
// lib/libFoo.mjs
export let findOdds = (a) => {
  return a.filter(x => x%2)
}

let api = {findOdds} 

export default api
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO4-1)

一个使用简写属性名创建对象的例子，等同于 `{findOdds: findOdds}`

要从我们的索引模块导入导出的函数和对象，我们使用 `import` 语句，它允许我们导入默认 API 或使用花括号按名称选择导出的变量：

```
// index.mjs
import api from './lib/libFoo.mjs'
import { findOdds } from './lib/libFoo.mjs'

let odds = findOdds([2, 4, 24, 33, 5, 66, 24])
console.log('Odd numbers: ', odds)

odds = api.findOdds([12, 43, 22, 39, 52, 21])
console.log('Odd numbers: ', odds)
```

JS 导入还支持别名，这可以成为很好的代码清理工具：

```
// index.mjs
import api as foo from './lib/libFoo.mjs'
import { findOdds as odds } from './lib/libFoo.mjs'
// ...
```

如你所见，JavaScript 的导入和导出与 Python 的非常相似，尽管根据我的经验，它更用户友好一些。你可以在 Mozilla 的 [exports](https://oreil.ly/J0aDV) 和 [imports](https://oreil.ly/slsT5) 文档中看到更多细节。

## 保持命名空间整洁

Python 模块中定义的变量是封装的，这意味着除非你显式导入它们（例如，`from foo import baa`），否则你将使用点号表示法（例如，`foo.baa`）从导入模块的命名空间访问它们。这种全局命名空间的模块化被公认为是一件非常好的事情，并且符合 Python 的一个关键原则：显式语句优于隐式语句的重要性。在分析某人的 Python 代码时，你应该能够准确地看到一个类、函数或变量来自哪里。同样重要的是，保留命名空间限制了变量冲突或被遮蔽的可能性——随着代码库变大，这是一个潜在的大问题。

过去，对 JavaScript 的主要批评之一（也是公正的）是它对命名空间约定过于随意。最突出的例子是，在函数外部声明的变量或缺少 `var` 关键字^(6)的变量是全局的，而不是局限于它们被声明的脚本。在现代、模块化的 JavaScript 中，你可以通过导入和导出变量获得类似 Python 的封装。

JS 模块是相对较新的变革者——过去常用的一种模式（你很可能遇到过）是创建一个自调用函数，以便将局部变量与全局命名空间隔离。这使得通过 `var` 声明的所有变量都局部于脚本/函数，防止它们污染全局命名空间。JavaScript 的 [`let`](https://oreil.ly/cTxOy) 关键字是块作用域的，几乎总是比 `var` 更可取。任何你希望对其他脚本可用的对象、函数和变量都可以附加到属于全局命名空间的对象上。

示例 2-2 演示了一个模块模式。样板头尾（标记为 ![1](img/1.png) 和 ![3](img/3.png)）有效地创建了一个封装模块。这种模式远非模块化 JavaScript 的完美解决方案，但在 ECMAScript 6 的专用导入系统被所有主要浏览器采用之前，这是我所知的最佳折衷方案。

### 示例 2-2\. JavaScript 的模块模式

```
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

将 `updateTimeChart` 方法附加到全局 `nbviz` 对象，有效地*导出*它。

![3](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO5-3)

如果全局（window）命名空间中存在 `nbviz` 对象，则将其传递给模块函数；否则，将其添加到全局命名空间。

## 输出 "Hello World!"

迄今为止，任何编程语言最受欢迎的初始演示都是让它以某种形式打印或输出 "Hello World!"，所以让我们从 Python 和 JavaScript 的输出开始。

Python 的输出再简单不过了：

```
print('Hello World!')
```

JavaScript 没有打印函数，但你可以将输出记录到浏览器控制台：

```
console.log('Hello World!')
```

## 简单数据处理

了解语言差异的一个好方法是查看用两种语言编写的相同函数。示例 2-3 和 2-4 分别展示了 Python 和 JavaScript 中一个小型、人为设计的数据处理示例。我们将使用它们来比较 Python 和 JS 语法，并用大写字母（A、B…​）标记它们，以便比较代码块。

### 示例 2-3\. 使用 Python 进行简单的数据转换



### A
```python
student_data = [
    {'name': 'Bob', 'id':0, 'scores':[68, 75, 56, 81]},
    {'name': 'Alice', 'id':1,  'scores':[75, 90, 64, 88]},
    {'name': 'Carol', 'id':2, 'scores':[59, 74, 71, 68]},
    {'name': 'Dan', 'id':3, 'scores':[64, 58, 53, 62]},
]
```

### B
```python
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
        # sdata['id'], sdata['assessment'].upper()))     sdata['name'], sdata['id'],\
        # sdata['assessment'].upper()))
        print(f"{sdata['name']}'s (id: {sdata['id']}) final assessment is:\
         {sdata['assessment'].upper()}")

        sdata['average'] = av
```

## E
```python
if __name__ == '__main__':
    process_student_data(student_data)
```

##### 示例 2-4\. 使用 JavaScript 进行简单的数据处理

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

请注意对象键中刻意且有效的不一致性，有些加了引号，有些没有。

## 字符串构造

示例 2-3 和 2-4 中的 D 部分展示了向控制台或终端打印输出的标准方式。JavaScript 没有 `print` 语句，但会通过 `console` 对象将日志输出到浏览器的控制台：

```javascript
console.log(sdata.name + "'s (id: " + sdata.id +
  ") final assessment is: " + sdata.assessment.toUpperCase());
```

请注意，整型变量 `id` 被强制转换为字符串，从而允许拼接。Python 不执行这种隐式强制转换，因此以这种方式尝试将字符串与整数相加会导致错误。相反，需要通过 `str` 或 `repr` 函数之一显式转换为字符串形式。

在 示例 2-3 的 A 部分中，输出字符串是使用 C 类型格式化构造的。字符串（`%s`）和整数（`%d`）占位符由一个最终的元组（`%(…​)`）提供：

```python
print("%s's (id: %d) final assessment is: %s"
  %(sdata['name'], sdata['id'], sdata['assessment'].upper()))
```

如今，我很少使用 Python 的 `print` 语句，而是选择功能更强大、更灵活的 `logging` 模块，这将在下面的代码块中演示。它使用起来需要多花一点功夫，但这是值得的。日志记录使你能够灵活地将输出定向到文件和/或屏幕，调整日志级别以优先处理某些信息，以及许多其他有用的功能。详情请查看 [Python 文档](https://oreil.ly/aJzyx)。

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

将日志级别设置为 "debug" 可提供最详细的信息（有关更多详细信息，请参阅 [Python 文档](https://oreil.ly/xAiP1)）。

## 有意义的空白与花括号

与 Python 最相关的语法特性是有意义的空白。像 C 和 JavaScript 这样的语言使用空白是为了可读性，并且可以很容易地压缩成一行，^(7) 而在 Python 中，前导空格用于表示代码块，删除它们会改变代码的含义。维护正确代码对齐所需的额外努力，通过提高可读性得到了充分的补偿——你阅读代码的时间远比编写代码的时间长，而 Python 易于阅读可能是其库生态系统如此健康的主要原因。四个空格几乎是强制性的（参见 PEP-8），我个人偏好使用所谓的 *软制表符*，即你的编辑器插入（和删除）多个空格而不是一个制表符。^(8)

在下面的代码中，`return` 语句的缩进按惯例必须是四个空格：^(9)

```python
def doubler(x):
    return x * 2
#  |<-this spacing is important
```

JavaScript 不关心语句和变量之间的空格数量，它使用花括号来标记代码块；这段代码中的两个 doubler 函数是等效的：

```javascript
let doubler = function(x){
  return x * 2;
}

let doubler=function(x){return x*2;}
```

人们大谈 Python 的空白，但我认识的大多数优秀程序员都会设置他们的编辑器来强制执行缩进的代码块和一致的外观。Python 只是强制执行了这种良好的实践。而且，重申一下，我认为 Python 代码极高的可读性对其极其健康的生态系统的贡献，与其简单的语法一样大。

## 注释和文档字符串

要向代码添加注释，Python 使用井号，*#*：

```python
# ex.py, a single informative comment

data = {} # Our main data-ball
```

相比之下，JavaScript 使用 C 语言的惯例，即双反斜杠（*//*）或 */* …​ */* 用于多行注释：

```javascript
// script.js, a single informative comment
/* A multiline comment block for
function descriptions, library script
headers, and the like */
let data = {}; // Our main data-ball
```

除了注释之外，为了保持其可读性和透明性的哲学，Python 按惯例拥有文档字符串（doc-strings）。示例 2-3 中的 `process_student_data` 函数顶部有一行三引号文本，它将自动分配给函数的 `__doc__` 属性。你也可以使用多行文档字符串：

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



文档字符串是一个值得养成的好习惯，尤其是在团队协作时。大多数优秀的 Python 编辑工具集都能理解它们，[Sphinx](http://sphinx-doc.org)等自动化文档库也会使用它们。字符串字面量形式的文档字符串可以通过函数或类的`doc`属性访问。

## 使用 `let` 或 `var` 声明变量

JavaScript 使用`let`或`var`来声明变量。一般来说，`let`几乎总是正确的选择。

严格来说，JS 语句应该用分号结尾，这与 Python 使用换行符不同。你会看到一些省略分号的例子，现代浏览器通常也能正确处理。在某些边缘情况下可能需要使用分号（例如，它可能会干扰移除空白的代码压缩器和混淆器），但总的来说，我认为省略分号带来的代码整洁和可读性提升是值得的权衡。

### 提示

JavaScript 有*变量提升*特性，这意味着用`var`声明的变量会在任何其他代码之前被处理。这意味着在函数的任何位置声明它们都等同于在顶部声明。这可能导致奇怪的错误和混淆。将`var`显式放在顶部可以避免这个问题，但更好的做法是使用现代的`let`并进行块级作用域声明。

## 字符串和数字

学生数据中使用的*名称*字符串（参见示例 2-3 和 2-4 的 A 部分）在 JavaScript 中将被解释为 UCS-2（Unicode UTF-16 的父集），^(10)而在 Python 3 中则是 Unicode（默认为 UTF-8）。^(11)

两种语言都允许使用单引号和双引号表示字符串。如果想在字符串中包含单引号或双引号，可以用另一种引号将其括起来，如下所示：

```
pub_name = "The Brewer's Tap"
```

示例 2-4 的 A 部分中的`scores`存储为 JavaScript 唯一的数值类型——双精度 64 位（IEEE 754）浮点数。虽然 JavaScript 有`parseInt`转换函数，但当用于浮点数时，^(12)它实际上只是一个取整运算符，类似于`floor`。解析后的`number`类型仍然是`number`：

```
let x = parseInt(3.45); // 将 x 转换为 3
typeof(x); // "number"
```

Python 有两种数值类型：32 位的`int`（学生分数被转换为此类型）和与 JS 的`number`等价的`float`（IEEE 754）。这意味着 Python 可以表示任何整数，而 JavaScript 则更受限制。^(13) Python 的类型转换会改变类型：

```
foo = 3.4 # type(foo) -> float
bar = int(3.4) # type(bar) -> int
```

Python 和 JavaScript 数字的优点在于它们易于使用，并且通常能按预期工作。如果需要更高效的处理，Python 有 NumPy 库，它允许对数值类型进行精细控制（你将在第 7 章了解更多关于 NumPy 的内容）。在 JavaScript 中，除了一些前沿项目，你基本上只能使用 64 位浮点数。

## 布尔值

Python 与 JavaScript 和 C 类语言在使用命名布尔运算符方面有所不同。除此之外，它们的工作方式基本符合预期。下表给出了比较：

| **Python** | `bool` | `True` | `False` | `not` | `and` | `or` |
| --- | --- | --- | --- | --- | --- | --- |
| **JavaScript** | `boolean` | `true` | `false` | `!` | `&&` | &#124;&#124; |

Python 大写的`True`和`False`对任何 JavaScript 开发者来说都是一个明显的陷阱，反之亦然，但任何优秀的语法高亮工具和代码检查工具都应该能捕捉到这一点。

Python 和 JavaScript 的`and`/`or`表达式并不总是返回布尔值 true 或 false，而是返回其中一个参数的结果，当然这个结果可能是布尔值。表 2-1 展示了这是如何工作的，使用 Python 进行演示。

表 2-1. Python 的布尔运算符

| 运算 | 结果 |
| --- | --- |
| `x or y` | 如果`x`为假，则返回`y`，否则返回`x` |
| `x and y` | 如果`x`为假，则返回`x`，否则返回`y` |
| `not x` | 如果`x`为假，则返回`True`，否则返回`False` |

这一特性允许进行一些偶尔有用的变量赋值：

```
rocket_launch = True
(rocket_launch == True and 'All OK') or 'We have a problem!'
输出：
'All OK'

rocket_launch = False
(rocket_launch == True and 'All OK') or 'We have a problem!'
输出：
'We have a problem!'
```

## 数据容器：`dict`、对象、`list`、数组

大致来说，JavaScript 的`对象`可以像 Python 的`dict`一样使用，Python 的`list`可以像 JavaScript 的数组一样使用。Python 还有一个元组容器，其功能类似于不可变列表。以下是一些示例：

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

如示例 2-3 和 2-4 的 A 部分所示，虽然 Python 的`dict`键必须是带引号的字符串（或可哈希类型），但 JavaScript 允许在属性是有效标识符（即不包含空格和连字符等特殊字符）时省略引号。因此，在我们的`studentData`对象中，JS 会隐式地将属性`'name'`转换为字符串形式。

学生数据的声明看起来几乎相同，在实践中使用方式也几乎相同。需要注意的关键区别是，虽然 JS `studentData`中花括号括起来的容器看起来像 Python 的`dict`，但它们实际上是 JS [对象](https://oreil.ly/QTlNc)的简写声明，这是一种略有不同的数据容器。

在 JS 数据可视化中，我们倾向于使用对象数组作为主要数据容器，这里 JS 对象的功能与 Python 开发者的预期非常相似。事实上，如下面的代码所示，我们获得了点表示法和键字符串访问的双重优势，前者在适用时更受青睐（键包含空格或连字符时需要带引号的字符串）：

```
let foo = {bar:3, baz:5};
foo.bar; // 3
foo['baz']; // 5，与 Python 相同
```

值得注意的是，虽然 JavaScript 对象可以像 Python 字典一样使用，但它们远不止是容器（除了字符串和数字等基本类型，JavaScript 中几乎所有东西都是对象）。^(14) 但在大多数数据可视化示例中，它们的使用方式与 Python 的`dict`非常相似。

表 2-2 转换了基本的列表操作。

表 2-2. 列表和数组

| JavaScript 数组 (`a`) | Python 列表 (`l`) |
| --- | --- |
| `a.length` | `len(l)` |
| `a.push(item)` | `l.append(item)` |
| `a.pop()` | `l.pop()` |
| `a.shift()` | `l.pop(0)` |
| `a.unshift(item)` | `l.insert(0, item)` |
| `a.slice(start, end)` | `l[start:end]` |
| `a.splice(start, howMany, i1, …​)` | `l[start:end] = [i1, …​]` |

## 函数

示例 2-3 和 2-4 的 B 部分展示了函数声明。Python 使用`def`来表示函数：

```
def process_student_data(data, pass_threshold=60,
                         merit_threshold=75):
    """ 对一些学生数据执行一些基本统计。 """
    ...
```

而 JavaScript 使用`function`：

```
function processStudentData(data, passThreshold=60, meritThreshold=75){
    ...
}
```

两者都有一个参数列表。在 JS 中，函数代码块由花括号`{ …​ }`表示；在 Python 中，代码块由冒号和缩进定义。

JS 还有一种定义函数的替代方式，称为*函数表达式*，你可能会在示例中看到：

```
let processStudentData = function( ...){...}
```

现在有一种更简短的形式，正变得越来越流行：

```
let processStudentData = ( ...) => {...}
```



这些差异非常细微，目前无需担心。^(15)

函数参数是 Python 处理得比 JavaScript 更为精妙的一个领域。正如你在 `process_student_data`（示例 2-3 中的 B 部分）中所见，Python 允许为参数设置默认值。而在 JavaScript 中，函数调用中未使用的所有参数都被声明为 `undefined`。

## 迭代：for 循环与函数式替代方案

示例 2-3 和 示例 2-4 中的 C 部分展示了 Python 和 JavaScript 之间的第一个关键区别——它们对 `for` 循环的处理方式。

Python 的 `for` 循环简单、直观，并且对任何迭代器（如数组和 `dict`）都有效。使用 `dict` 时有一个需要注意的地方：标准迭代是按键（key）进行的，而不是按项（item）。例如：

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

为了方便，你可以在 `for` 语句中直接解包键值。例如：

```
for key, value in foo.items():
```

由于 Python 的 `for` 循环适用于任何具有正确迭代器接口的对象，你可以做一些很酷的事情，比如逐行遍历文件：

```
for line in open('data.txt'):
    print(line)
```

从 Python 转过来的人会觉得 JS 的 `for` 循环相当糟糕、不直观。这里有一个例子：

```
for(let i in ['a', 'b', 'c']){
  console.log(i)
}
// outputs 1, 2, 3
```

JS 的 `for .. in` 返回的是数组项的索引，而不是项本身。更糟糕的是，对于 Python 开发者来说，迭代顺序是不保证的，因此索引可能以非连续的顺序返回。

在 Python 和 JS 的 `for` 循环之间切换远非无缝，需要你时刻保持专注。好消息是，如今你几乎不需要使用 JS 的 `for` 循环。事实上，我几乎从未发现有此必要。这是因为 JS 最近获得了一些非常强大的、一等公民的函数式能力，它们比 Python 的表达力更强，混淆的可能性更小，而且一旦你习惯了它们，很快就会变得不可或缺。^(16)

示例 2-4 中的 C 部分演示了 `forEach()`，这是现代 JavaScript 数组可用的*函数式*方法之一。^(17) `forEach()` 遍历数组的项，并将它们依次传递给在第一个参数中定义的匿名回调函数进行处理。这些函数式方法真正的表达力来自于将它们链式调用（如 map、filter 等），但即便如此，我们已经拥有了更清晰、更优雅的迭代方式，摒弃了旧式笨拙的簿记工作。

回调函数接收当前项的索引和原始数组作为可选的第二个参数：

```
data.forEach(function(currentValue, index){...})
```

直到最近，迭代 `object` 的键值对仍然相当棘手。与 Python 的 `dict` 不同，`object` 可能从原型链继承属性，因此你必须使用 `hasOwnProperty` 守卫来过滤掉这些属性。你很可能会遇到这样的代码：

```
let obj = {a:3, b:2, c:4};
for (let prop in obj) {
  if( obj.hasOwnProperty( prop ) ) {
    console.log("o." + prop + " = " + obj[prop]);
  }
}
// out: o.a = 3, o.b = 2, o.c = 4
```

虽然 JS 数组有一套原生的函数式迭代器方法（`map`、`reduce`、`filter`、`every`、`sum`、`reduceRight`），但 `object`——作为伪字典——却没有。好消息是，`object` 类最近获得了一些有用的附加方法来填补这一空白。因此，你可以使用 `entries` 方法来遍历键值对：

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

对 Python 开发者来说的好消息是，从 3.10 版本开始，Python 获得了一个非常强大的模式匹配条件语句，它可以作为 `switch` 语句使用，但能做[多得多的事情](https://oreil.ly/5x76a)。因此，我们可以这样在不同情况间切换：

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

一个非常推荐的最佳实践是在打开文件时使用 Python 的 `with`、`as` 上下文管理器。这确保了在离开代码块时文件会自动关闭，本质上为 `try`、`except`、`finally` 代码块提供了[语法糖](https://oreil.ly/DPxaM)。以下是使用 `with`、`as` 打开文件的方法：

```
with open("data.txt") as f:
    lines = f.readlines()
    ...
```

然而，JavaScript 确实有一个大致类似的 `fetch` 方法，用于根据 URL 从网络获取资源。因此，要从网站的服务器获取数据集（位于 *static/data* 目录），你可以这样做：

```
fetch('/static/data/nobel_winners.json')
  .then(function(response) {
  console.log(response.json())
})
Out:
[{name: 'Albert Einstein', category: 'Physics'...},]
```

[Fetch API](https://oreil.ly/OFjns) 在 Mozilla 上有详尽的文档。

## 类与原型

可能比其他任何主题都更令人困惑的是 JavaScript 选择原型而非传统类作为其主要面向对象编程（OOP）元素。对于类无处不在的 Python 开发者来说，这确实需要一些适应，但根据我的经验，这个学习曲线很短且相当平缓。

我记得当我刚开始涉足像 C++ 这样更高级的语言时，曾迷恋于 OOP 的承诺，尤其是基于类的继承。多态性风靡一时，形状类被子类化为矩形和椭圆，而这些又被子类化为更具体的正方形和圆形。

没过多久我就意识到，教科书中那种清晰的类划分在实际编程中很少见，试图平衡通用和特定的 API 很快就变得困难重重。从这个意义上说，我认为组合和混入作为编程概念比试图进行扩展子类化要有用得多，并且我经常通过使用函数式编程技术来避免所有这些问题，尤其是在 JavaScript 中。尽管如此，类/原型的区别是这两种语言之间一个明显的差异，你对其细微差别理解得越深，你的代码就会写得越好。^(18)




Python 的类相当简单，与大多数语言一样，易于使用。如今我倾向于将它们视为一种方便的方式来封装数据并提供便捷的 API，很少将子类化扩展到超过一代。这里有一个简单的例子：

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

Python 类有许多双下划线特殊方法，`__init__` 是最常见的，在类实例创建时被调用。所有实例方法都有一个显式的第一个参数 `self`（你可以将其命名为其他名称，但这是一个非常糟糕的主意），它指向实例本身。在本例中，我们用它来设置 `name` 和 `country` 属性。

![2](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO9-2)

你可以重写类的字符串方法，该方法在对实例调用 `print` 函数时使用。

![3](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO9-3)

创建一个新的 `Citizen` 实例，用 `name` 和 `country` 初始化。

Python 遵循相当经典的类继承模式。这很容易实现，这可能就是为什么 Python 开发者大量使用它的原因。让我们自定义 `Citizen` 类来创建一个（诺贝尔奖）`Winner` 类，增加几个额外的属性：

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
# Nobel prizewinner Albert E. from Switzerland, category Physics,
# year 1921
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO10-1)

我们希望重用超类 `Citizen` 的 `__init__` 方法，将这个 `Winner` 实例作为 `self` 传入。`super` 方法从其第一个参数向上扩展继承树一个分支，并将第二个参数作为实例传递给类实例方法。

我认为我读过的关于 JavaScript 原型与经典类之间关键区别的最好的文章是 Reginald Braithwaite 的 ["OOP, JavaScript, and so-called Classes"](https://oreil.ly/92Kxk)。这段引文很好地总结了类和原型之间的区别：

> 原型和类之间的区别类似于样板房和房屋蓝图之间的区别。

当你实例化一个 C++ 或 Python 类时，会遵循蓝图，创建一个对象并调用其继承树中的各种构造函数。换句话说，你从头开始构建一个漂亮、全新的类实例。

使用 JavaScript 原型时，你从一个带有房间（方法）的样板房（对象）开始。如果你想要一个新的客厅，你可以用更好的颜色替换旧的。如果你想要一个新的温室，那就做一个扩展。但你不是从蓝图开始从头构建，而是调整和扩展现有的对象。

在了解了必要的理论，并记住对象继承在数据可视化中虽然有用但并非无处不在之后，让我们在 Example 2-5 中看一个简单的 JavaScript 原型对象。

##### Example 2-5\. 一个简单的 JavaScript 对象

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

这个函数本质上是一个初始化器，由 `new` 操作符调用。

![2](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO11-2)

`this` 是对函数*调用上下文*的隐式引用。目前，它的行为符合预期，尽管它看起来有点像 Python 的 `self`，但两者有很大不同，我们稍后会看到。

![3](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO11-3)

这里指定的方法将覆盖继承链上的任何原型方法，并被从 `Citizen` 派生的任何对象继承。

![4](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO11-4)

`new` 用于创建一个新对象，将其原型设置为 `Citizen` 构造函数的原型，然后在新对象上调用 `Citizen` 构造函数。

JavaScript 最近获得了一些 [语法糖](https://oreil.ly/43NXG)，允许声明类。这本质上是将基于对象的形式（参见 Example 2-5）包装在对来自 `class` 语言（如 Java 和 C#）的程序员来说更熟悉的东西中。我认为可以公平地说，类在前端、基于浏览器的 JavaScript 中并没有真正流行起来，因为它们在一定程度上被强调可重用组件的新框架（例如 React、Vue、Svelte）所取代。以下是我们如何实现 Example 2-5 中所示的 `Citizen` `Object`：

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

我包含了 Example 2-5，它展示了 JavaScript 对象实例化中的 `new`，因为你会经常遇到它的使用。但语法已经有点笨拙，当你尝试做继承时会变得更糟。ECMAScript 5 引入了 `Object.create` 方法，这是创建对象和实现继承的更好方式。我建议在你自己的代码中使用它，但 `new` 可能会出现在一些第三方库中。

让我们使用 `Object.create` 来创建一个 `Citizen` 及其继承者 `Winner`。需要强调的是，JavaScript 有很多方法可以做到这一点，但 Example 2-6 展示了我找到的最简洁的方法，也是我个人的模式。

##### Example 2-6\. 使用 `Object.create` 进行原型继承

```javascript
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




`Citizen` 现在是一个对象，而不是构造函数。可以将其视为任何新建筑（如 `Winner`）的基础房屋。

重申一下，原型继承在 JavaScript 数据可视化中并不常见，尤其是重量级的 D3 库，它强调声明式和函数式模式，使用*原始*的未封装数据在网页上留下印记。

关于类/原型比较的复杂讨论到此结束，本节关于基本语法差异的内容也告一段落。现在让我们看看 Python 和 JS 数据可视化工作中一些常见的模式。

# 实践中的差异

了解 JS 和 Python 之间的语法差异很重要，但值得庆幸的是，它们的语法相似性更为突出。命令式编程的核心要素——循环、条件判断、数据声明和操作——大体相同。在数据处理和数据可视化这一专门领域尤其如此，因为这两种语言的一等函数特性允许使用常见的惯用法。

以下是从数据可视化开发者的视角，列出的 Python 和 JavaScript 中一些重要模式和惯用法的非全面清单。在可能的情况下，给出了两种语言之间的翻译。

## 方法链

JavaScript 中一个常见的惯用法是*方法链*，它因其最常用的库 jQuery 而流行，并在 D3 中广泛使用。方法链涉及从对象自身的方法返回该对象，以便使用点表示法在结果上调用另一个方法：

```javascript
let sel = d3.select('#viz')
    .attr('width', '600px') 
    .attr('height', '400px')
    .style('background', 'lightgray');
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO13-1)

`attr` 方法返回调用它的 D3 选择集，然后用于调用另一个 `attr` 方法。

方法链在 Python 中并不常见，Python 通常提倡每行一条语句，以保持简洁性和可读性。

## 列举列表

在遍历列表的同时跟踪项目的索引通常很有用。Python 有一个非常方便的内置 `enumerate` 函数，正是为此目的而设计：

```python
names = ['Alice', 'Bob', 'Carol']

for i, n in enumerate(names):
    print(f'{i}: {n}')
```

```
Out:
0: Alice
1: Bob
2: Carol
```

JavaScript 的列表方法，如 `forEach` 以及函数式的 `map`、`reduce` 和 `filter`，会将迭代的项目及其索引提供给回调函数：

```javascript
let names = ['Alice', 'Bob', 'Carol'];

names.forEach(function(n, i){
    console.log(i + ': ' + n);
});
```

```
Out:
0: Alice
1: Bob
2: Carol
```

## 元组解包

Python 初学者最先学到的酷炫技巧之一就是使用元组解包来交换变量：

```python
(a, b) = (b, a)
```

注意括号是可选的。这可以用于更实际的目的，例如减少临时变量的使用，比如在 [Fibonacci 函数](https://oreil.ly/OAT8Q) 中：

```python
def fibonacci(n):
    x, y = 0, 1
    for i in range(n):
        print(x)
        x, y = y, x + y
# fibonacci(6) -> 0, 1, 1, 2, 3, 5
```

如果你想忽略解包后的某个变量，可以使用下划线：

```python
winner = 'Albert Einstein', 'Physics', 1921, 'Swiss'

name, _, _, nationality = winner 
print(f'{name}, {nationality}')
# Albert Einstein, Swiss
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO14-1)

Python 3 有一个 [*运算符](https://oreil.ly/MFjiR)，在这种情况下，我们可以用 `name, *_, nationality = winner` 来解包变量。

JavaScript 语言正在快速发展，最近获得了一些非常强大的[解构能力](https://oreil.ly/97rbT)。通过添加*展开运算符*（`...`），这使得一些非常简洁的数据操作成为可能：

```javascript
let a, b, rem 

[a, b] = [1, 2]
// 交换变量
[a, b] = [b, a]
// 使用展开运算符
[a, b, ...rem] = [1, 2, 3, 4, 5, 6,] // rem = [3, 4, 5, 6]
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO15-1)

与 Python 不同，你仍然需要声明要使用的任何变量。

## 集合

Python 最有用的“电池”之一是 `collections` 模块。它提供了一些专门的容器数据类型来扩展 Python 的标准集合。它有一个 `deque`，提供了一个类似列表的容器，支持在两端快速追加和弹出；一个 `OrderedDict`，它记住条目添加的顺序；一个 `defaultdict`，它提供了一个工厂函数来设置字典的默认值；以及一个用于计算可哈希对象的 `Counter` 容器等等。我发现自己经常使用后三个。这里有几个例子：

```python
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

你可以在 [Python 文档](https://oreil.ly/IOK7c) 中找到关于 `collections` 模块的更多细节。

如果你想使用更传统的 JavaScript 库来复制 Python 的一些 `collections` 功能，Underscore（或其功能上完全相同的替代品 Lodash^(20））是一个不错的起点。这些库提供了一些增强的函数式编程实用工具。让我们快速看看这个非常方便的工具。

## Underscore

Underscore 可能是仅次于无处不在的 jQuery 之后最受欢迎的 JavaScript 库，它为 JavaScript 数据可视化程序员提供了一整套函数式编程实用工具。使用 Underscore 最简单的方法是使用内容分发网络（CDN）远程加载它（这些加载将被你的浏览器缓存，使得常用库的加载非常高效），如下所示：

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/
             underscore.js/1.13.1/underscore-min.js"></script>
```

Underscore 有大量有用的函数。例如，有一个 `countBy` 方法，其用途与刚才讨论的 Python `collections` 计数器相同：

```javascript
let items = ['F', 'C', 'C', 'A', 'B', 'A', 'C', 'E', 'F'];

_.countBy(items) 
Out:
Object {F: 2, C: 3, A: 2, B: 1, E: 1}
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO17-1)

现在你明白为什么这个库叫 Underscore 了。



正如我们现在所见，现代 JavaScript 中引入了原生的函数式方法（`map`、`reduce`、`filter`）以及用于数组的 `forEach` 迭代器，这使得 Underscore 库变得不那么不可或缺，但它仍然提供了一些出色的工具来增强原生 JavaScript 的功能。通过简单的链式调用，你可以编写出极其简洁但功能强大的代码。Underscore 是我接触 JavaScript 函数式编程的入门，其中的惯用法在今天依然很有吸引力。你可以在[他们的网站](https://underscorejs.org)上查看 Underscore 的工具集。

让我们看看 Underscore 在实际中的应用，处理一个更复杂的任务：

```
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

我们的早晨时间数组的数组（`[[44, 34, 56, 31], [33...]]`）需要被*扁平化*成一个单一的数字数组。

## 函数式数组方法与列表推导式

自从 ECMAScript 5 为 JavaScript 数组添加了函数式方法以来，我发现自己使用 Underscore 的次数大大减少了。我想从那以后我就没用过传统的 `for` 循环了，考虑到 JavaScript `for` 循环的冗长难看，这是一件非常好的事情。

一旦你习惯了函数式地处理数组，就很难再考虑回到过去。结合 JavaScript 的匿名函数，它使得编程非常流畅且富有表现力。这也是一个方法链显得非常自然的领域。让我们看一个高度人为设计的例子：

```
let nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

let sum = nums.filter(x => x%2) 
  .map(x => x * x) 
  .reduce((total, current) => total + current, 0); 

console.log('Sum of the odd squares is ' + sum);
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO19-1)

过滤列表以获取奇数（即，对 `取模 (%) 2` 操作返回 `1`）。

![2](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO19-2)

`map` 通过对每个成员应用一个函数来生成一个新列表（即，`[1, 3, 5...]` → `[1, 9, 25...]`）。

![3](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO19-3)

`reduce` 按顺序处理映射后的结果列表，提供当前值（在本例中是求和后的值）（`total`）和项目值（`current`）。默认情况下，第一个参数（`total`）的初始值是 `0`，但我们在这里作为第二个参数显式地提供了它。

Python 强大的列表推导式可以轻松地模拟前面的例子：

```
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

Python 的列表推导式可以使用递归控制结构，例如对迭代的项目应用第二个 `for`/`if` 表达式。虽然这可以创建简洁而强大的代码行，但它违背了 Python 的可读性原则，我不鼓励使用它。即使是简单的列表推导式也不够直观，尽管它迎合了我们内心深处的极客精神，但你冒着创建难以理解的代码的风险。

Python 的列表推导式非常适合基本的过滤和映射。它们确实缺乏 JavaScript 匿名函数的便利性（匿名函数是功能齐全的，有自己的作用域、控制块、异常处理等），但也有人反对使用匿名函数。例如，它们不可重用，而且由于没有名称，使得跟踪异常和调试变得困难。参见 [Ultimate Courses](https://oreil.ly/7u1j6) 了解一些有说服力的论点。话虽如此，对于像 D3 这样的库，将用于设置 [DOM 属性](https://oreil.ly/hYN27)和属性的小型、一次性匿名函数替换为命名函数将过于繁琐，并且只会增加样板代码。

Python 确实有函数式的 lambda 表达式，我们将在下一节中介绍，但为了在 Python 中进行完整的函数式处理（出于必要）和在 JavaScript 中进行最佳实践，我们可以使用命名函数来增加我们的控制范围。对于我们的简单奇数平方示例，命名函数是一种人为设计——但请注意，它们增加了列表推导式的一目了然的可读性，随着函数变得越来越复杂，这一点变得更加重要：

```
items = [1, 2, 3, 4, 5]

def is_odd(x):
    return x%2

def sq(x):
    return x * x

sum([sq(x) for x in items if is_odd(x)])
```

在 JavaScript 中，类似的人为设计也可以提高可读性并促进 DRY 代码：^(21)

```
let isOdd = function(x){ return x%2; };

sum = l.filter(isOdd)
...
```

## 使用 Python 的 Lambda 进行 Map、Reduce 和 Filter

尽管 Python 缺乏匿名函数，但它确实有 *lambda*，它们是接受参数的无名表达式。虽然缺乏 JavaScript 匿名函数的所有花哨功能，但它们是 Python 函数式编程库的强大补充，特别是当与它的函数式方法结合使用时。

### 注意

Python 的函数式内置函数（`map`、`reduce`、`filter` 方法和 lambda 表达式）有着坎坷的过去。Python 的创建者想要将它们从语言中移除，这已不是什么秘密。反对的呼声导致它们被勉强保留下来。随着最近函数式编程的趋势，这看起来是一件非常好的事情。它们并不完美，但总比没有好。而且考虑到 JavaScript 强烈的函数式强调，它们是利用在该语言中获得的技能的好方法。

Python 的 lambda 接受多个参数并返回对它们的操作，使用冒号分隔符来定义函数块，这与标准 Python 函数非常相似，只是精简到最基本的要素，并且有一个隐式的返回值。以下示例展示了在函数式编程中使用的几个 lambda：

```
from functools import reduce # if using Python 3+

nums = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

odds = filter(lambda x: x % 2, nums)
odds_sq = map(lambda x: x * x, odds)
reduce(lambda x, y: x + y, odds_sq) 
Out:
165
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO21-1)

这里，`reduce` 方法向 lambda 提供了两个参数，lambda 使用它们来返回冒号后的表达式。

## JavaScript 闭包与模块模式

JavaScript 中的一个关键概念是*闭包*，它本质上是一个嵌套的函数声明，使用在外部（但非全局）作用域中声明的变量，这些变量在函数返回后*保持存活*。闭包允许多种非常有用的编程模式，并且是该语言的一个常见特性。



让我们来看看闭包最常见的一种用法，也是我们已经在模块模式中见过的一种用法（示例 2-2）：暴露有限的 API，同时能够访问本质上是私有的成员变量。

闭包的一个简单例子是这个小计数器：

```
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
Out:
Current count: 2
inc2();
Out:
Current count: 4
```

![1](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO22-1)

`add` 函数可以访问本质上是私有的、外层作用域的 `count` 和 `inc` 变量。

![2](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO22-2)

这返回了一个带有闭包变量 `count`（`0`）和 `inc`（`2`）的 `add` 函数。

![3](img/#ch02.xhtml_co_a_language_learning_bridge_between_python_and_javascript_CO22-3)

调用 `inc2` 就是调用 `add`，更新了*被闭包捕获的* `count` 变量。

我们可以扩展 `Counter` 来添加一些 API。这种技术是 JavaScript 模块和许多简单库的基础，尤其是在使用基于脚本的 JavaScript 时。^(22) 本质上，它有选择地暴露公共方法，同时隐藏私有方法和变量，这在编程界通常被视为良好的实践：

```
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

闭包在 JavaScript 中有各种各样的用途，我建议你好好理解它们——当你开始研究别人的代码时，你会经常看到它们。以下是三篇特别好的网络文章，提供了许多闭包的优秀用例：

*   [Mozilla 的介绍](https://oreil.ly/T6itS)

*   Ben Cherry 的 [“JavaScript Module Pattern: In-Depth”](https://oreil.ly/0P2EI)

*   Juriy Zaytsev 的 [“Use Cases for JavaScript Closures”](https://oreil.ly/xz4G5)

Python 也有闭包，但它们的使用远不如 JavaScript 的广泛，这可能是因为一些虽然可以克服但会导致代码略显笨拙的怪癖。为了演示，示例 2-7 尝试复制前面的 JavaScript 计数器。

##### 示例 2-7. Python 计数器闭包的首次尝试

```
def get_counter(inc):
    count = 0
    def add():
        count += inc
        print('Current count: ' + str(count))
    return add
```

如果你用 `get_counter`（示例 2-7）创建一个计数器并尝试运行它，你会得到一个 `UnboundLocalError`：

```
cntr = get_counter(2)
cntr()
Out:
...
UnboundLocalError: local variable 'count' referenced before
assignment
```

有趣的是，虽然我们可以在 `add` 函数内读取 `count` 的值（注释掉 `count += inc` 这行试试），但尝试修改它会抛出错误。这是因为在 Python 中，尝试给某个变量赋值会假定它是局部作用域的。`add` 函数内没有局部的 `count`，所以会抛出错误。

在 Python 3 中，我们可以通过使用 `nonlocal` 关键字来告诉 Python `count` 在非局部作用域中，从而绕过 示例 2-7 中的错误：

```
...
def add():
    nonlocal count
    count += inc
...
```

如果你被迫使用 Python 2+（请尝试升级），我们可以使用一个小字典技巧来允许修改我们闭包捕获的变量：

```
def get_counter(inc):
    vars = {'count': 0}
    def add():
        vars['count'] += inc
        print('Current count: ' + str(vars['count']))
    return add
```

这个技巧之所以有效，是因为我们不是给 `vars` 赋一个新值，而是修改一个现有的容器，即使它不在局部作用域内，这也是完全有效的。

如你所见，只要稍加努力，JavaScript 开发者就能将他们的闭包技能迁移到 Python。用例是相似的，但 Python 作为一种更丰富的语言，内置了许多有用的工具，对于相同的问题有更多的选择。闭包最常见的用途可能是在 Python 的装饰器中。

*装饰器*本质上是函数包装器，它们在不改变函数本身的情况下扩展函数的效用。它们是一个相对高级的概念，但你可以在 [The Code Ship 网站](https://oreil.ly/Skz8b) 上找到一个用户友好的介绍。

至此，我精选的、在数据可视化工作中经常使用的模式和技巧就介绍完了。你无疑会形成自己的风格，但我希望这些能助你一臂之力。

# 速查表

作为方便的参考指南，图 2-2 到 2-7 包含了一组速查表，用于在 Python 和 JavaScript 之间转换基本操作。

![dpj2 0202](img/dpj2_0202.png)

###### 图 2-2. 一些基本语法

![dpj2 0203](img/dpj2_0203.png)

###### 图 2-3. 布尔值

![dpj2 0204](img/dpj2_0204.png)

###### 图 2-4. 循环和迭代

![dpj2 0205](img/dpj2_0205.png)

###### 图 2-5. 条件语句

![dpj2 0206](img/dpj2_0206.png)

###### 图 2-6. 容器

![dpj2 0207](img/dpj2_0207.png)

###### 图 2-7. 类和原型

# 总结

我希望本章已经表明，JavaScript 和 Python 有很多共同的语法，并且其中一种语言的大多数常见惯用法和模式都可以在另一种语言中轻松表达。编程的核心——迭代、条件语句和基本数据操作——在这两种语言中都很简单，函数的转换也很直接。如果你能胜任其中一种语言的编程，那么另一种语言的入门门槛就很低。这就是这些简单脚本语言的巨大魅力，它们有很多共同的渊源。

我提供了一份我在数据可视化工作中经常使用的模式、技巧和惯用法的清单。我确信这份清单有其独特性，但我已经尽力涵盖了明显的要点。

将此视为后续章节的部分教程和部分参考。此处未涵盖的任何内容将在引入时进行处理。

^(1) 一个特别烦人的小陷阱是，虽然 Python 使用 `pop` 来移除列表项，但它使用 `append`——而不是 `push`——来添加项。JavaScript 使用 `push` 来添加项，而 `append` 用于连接数组。

^(2) [node.js](https://nodejs.org/en) 的兴起已将 JavaScript 扩展到了服务器端。

^(3) 随着 [TensorFlow.js](https://oreil.ly/kDw6M) 和 [Danfo.js](https://oreil.ly/dJnOl)（一个基于 TensorFlow 的 JavaScript pandas 类似库）等库的出现，这种情况正在改变，但 JS 仍然远远落后于 Python、R 等。

^(4) 代价是在服务器上运行一个 Python 解释器。

^(5) 必须通过 HTTP 在网络上交付 JS 脚本的限制是造成这种情况的主要原因。

^(6) 你可以通过使用 ECMAScript 5 的 `'use strict'` 指令来消除缺少 `var` 的可能性。

^(7) 这实际上是由 JavaScript 压缩器完成的，以减少下载网页的文件大小。




^(8) 关于使用空格还是制表符的争论引发了诸多争议，往往情绪激烈却收效甚微。PEP-8 规定使用空格，这对我来说已经足够好了。

^(9) 可以是两个甚至三个空格，但这个数量在整个模块中必须保持一致。

^(10) JavaScript 使用 UTF-16 这个相当合理的假设，却导致了许多由 bug 引发的痛苦。请参阅 [Mathias Bynens 的这篇博客文章](https://oreil.ly/9otVB) 以获得有趣的分析。

^(11) Python 3 中对 Unicode 字符串的改动很大。考虑到 Unicode 编解码常常带来的困惑，值得阅读 [一些相关资料](https://oreil.ly/5FNwi)。Python 2 使用的是字节字符串。

^(12) `parseInt` 的功能远不止取整。例如，`parseInt(12.5px)` 会得到 12，它首先移除 `px`，然后将字符串转换为数字。它还有一个第二个参数 `radix` 用于指定转换的基数。具体细节请参阅 [Mozilla 文档](https://oreil.ly/ZtA4n)。

^(13) 因为 JavaScript 中的所有数字都是浮点数，所以它只能支持 53 位整数。使用更大的整数（例如常用的 64 位）可能导致整数不连续。更多信息请参阅这篇 [2ality 博客文章](https://oreil.ly/hBxvS)。

^(14) 这使得遍历其属性比预期的要棘手一些。更多细节请参阅 [这个 Stack Overflow 讨论帖](https://oreil.ly/3kJW3)。

^(15) 对于好奇的读者，[Angus Croll 的一篇博客文章](https://oreil.ly/YyUyx) 中有一个很好的总结。

^(16) 这是 JS 完胜 Python 的一个领域，我们许多人都希望 Python 也能有类似的功能。

^(17) 随 ECMAScript 5 添加，并在所有现代浏览器中可用。

^(18) 我曾向一位才华横溢的程序员朋友提到，我面临着向 Python 程序员解释原型的挑战，他指出大多数 JavaScript 开发者可能也需要一些指导。这话很有道理，许多 JS 开发者确实通过以一种 *类* 的方式使用原型来提高生产力，绕过边缘情况。

^(19) 这是使用 ECMAScript 5 的 `'use strict;'` 指令的另一个原因，它能引起对这类错误的注意。

^(20) 出于性能考虑，这是我的个人选择。

^(21) 不要重复自己（DRY）是一条坚实的编码规范。

^(22) 现代 JavaScript 拥有正规的模块，可以导入和导出封装的变量。使用这些模块会有一些开销，因为它们目前需要一个构建阶段才能在浏览器中使用。

# 第 3 章 使用 Python 读写数据

任何数据可视化者的基本技能之一就是移动数据的能力。无论你的数据是在 SQL 数据库、逗号分隔值（CSV）文件中，还是某种更晦涩的形式中，你都应该能够轻松地读取数据、转换数据，并在需要时将其写入更方便的形式。Python 的一大优势就在于它使这种数据操作变得如此简单。本章的重点是让你快速掌握我们数据可视化工具链中的这个关键方面。

本章既是教程也是参考，其中的部分内容将在后续章节中被引用。如果你了解读写 Python 数据的基础知识，可以挑选本章的部分内容作为复习。

## 轻松上手

我记得当我刚开始编程时（使用像 C 这样的低级语言），数据操作是多么笨拙。从文件读取和写入文件是样板代码、手工即兴发挥等的恼人混合。从数据库读取同样困难，至于序列化数据，那些记忆仍然令人痛苦。发现 Python 就像呼吸到新鲜空气。它不是速度怪兽，但打开文件几乎可以像它可能做到的那样简单：

```python
file = open('data.txt')
```

那时，Python 使得从文件读取和写入文件变得异常轻松，其强大的字符串处理使得解析这些文件中的数据也同样容易。它甚至有一个名为 Pickle 的惊人模块，可以序列化几乎任何 Python 对象。

在随后的几年里，Python 在其标准库中添加了健壮、成熟的模块，使得处理 CSV 和 JSON 文件（网络数据可视化工作的标准）变得同样容易。还有一些优秀的库用于与 SQL 数据库交互，例如我强烈推荐的 SQLAlchemy。较新的 NoSQL 数据库也得到了很好的支持。MongoDB 是这些较新的基于文档的数据库中最流行的一个，而 Python 的 PyMongo 库（本章稍后将演示）使得与之交互变得相对轻松。

## 传递数据

演示如何使用关键数据存储库的一个好方法是在它们之间传递一个单一的数据包，边传递边读写。这将让我们有机会看到数据可视化者使用的关键数据格式和数据库的实际运作。

我们将要传递的数据可能是网络可视化中最常用的，即一个类似字典的对象列表（参见 示例 3-1）。这个数据集以 [JSON 形式](https://oreil.ly/JgjAp) 传输到浏览器，正如我们将看到的，它很容易从 Python 字典转换而来。

### 示例 3-1. 我们的目标数据对象列表

```python
nobel_winners = [
 {'category': 'Physics',
  'name': 'Albert Einstein',
  'nationality': 'Swiss',
  'gender': 'male',
  'year': 1921},
 {'category': 'Physics',
  'name': 'Paul Dirac',
  'nationality': 'British',
  'gender': 'male',
  'year': 1933},
 {'category': 'Chemistry',
  'name': 'Marie Curie',
  'nationality': 'Polish',
  'gender': 'female',
  'year': 1911}
]
```

我们将从 示例 3-1 中显示的 Python 列表创建一个 CSV 文件开始，作为读取（打开）和写入系统文件的演示。

以下部分假设你在一个工作（根）目录中，并且手边有一个 *data* 子目录。你可以从 Python 解释器或文件中运行代码。

## 处理系统文件

在本节中，我们将从一个 Python 字典列表（示例 3-1）创建一个 CSV 文件。通常，你会使用 `csv` 模块来完成此操作，我们将在本节之后进行演示，所以这只是一个演示基本 Python 文件操作的方法。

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

从第一个对象的键中获取我们的数据列（即 `['category', 'name', ... ]`）。

![2](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO1-2)

按字母顺序对列进行排序。

![3](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO1-3)




使用 Python 的 `with` 语句来保证在离开代码块或发生任何异常时文件会被关闭。

![4](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO1-4)

`join` 方法从一个字符串列表（此处为 `cols`）创建一个连接字符串，由初始字符串（即 "category,name,.."）连接而成。

![5](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO1-5)

使用 `nobel_winners` 对象的列键创建一个列表。

现在我们已经创建了 CSV 文件，让我们用 Python 来读取它，并确保一切正确：

```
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

逗号分隔值（CSV）或其制表符分隔的近亲（TSV）可能是最普遍的基于文件的数据格式，作为数据可视化者，这些通常是你将收到的用于施展魔法的形式。能够读写 CSV 文件及其各种奇特的变体，例如管道符或分号分隔的，或使用 *`* 代替标准双引号的文件，是一项基本技能；Python 的 `csv` 模块能够完成你大部分繁重的工作。让我们通过读写我们的 `nobel_winners` 数据来测试它的能力：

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

将我们的 `nobel_winners` 数据（参见 示例 3-1）写入 CSV 文件是一件相当简单的事情。`csv` 模块有一个专用的 `DictWriter` 类，它会将我们的字典转换为 CSV 行。我们需要做的唯一显式簿记工作是使用字典的键作为字段（即 "category, name, nationality, gender"）向 CSV 文件写入一个表头：

```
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

我们将按字母顺序排序 CSV 表头字段以提高可读性。

![3](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO2-3)

写入 CSV 文件的表头（"category, name,…​"）。

你可能读取 CSV 文件的次数会比写入它们更多。^(1) 让我们读回刚刚写入的 *nobel_winners.csv* 文件。

如果你只想将 `csv` 用作一个卓越且极其灵活的文件行读取器，几行代码就能生成一个方便的迭代器，它可以将你的 CSV 行作为字符串列表提供：

```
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

一种更方便的消费 CSV 数据的方法是将行转换为 Python 字典。这种 *记录* 形式也是我们用作转换目标的形式（一个 `dict` 的 `list`）。`csv` 模块有一个方便的 `DictReader` 正是为此目的：

```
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

将所有 `reader` 项插入一个列表。

如输出所示，我们只需要将 `dict` 的年份属性转换为整数，以使 `nobel_winners` 符合本章的目标数据（示例 3-1），如下所示：

```
for w in nobel_winners:
    w['year'] = int(w['year'])
```

为了更灵活，我们可以轻松地从年份列创建一个 Python `datetime`：

```
from datetime import datetime

dt = datetime.strptime('1947', '%Y')
dt
# datetime.datetime(1947, 1, 1, 0, 0)
```

`csv` 读取器不会从你的文件中推断数据类型，而是将所有内容解释为字符串。pandas，Python 卓越的数据处理库，会尝试猜测数据列的正确类型，通常会成功。我们将在后面专门的 pandas 章节中看到这一点。

`csv` 模块有几个有用的参数来帮助解析 CSV 家族的成员：

`dialect`

默认为 `'excel'`；指定一组特定于方言的参数。`excel-tab` 是一个有时使用的替代方案。

`delimiter`

文件通常是逗号分隔的，但它们也可以使用 `|`、`:` 或 `' '` 代替。

`quotechar`

默认使用双引号，但你偶尔会发现使用 `|` 或 `` ` `` 代替。

你可以在 [Python 在线文档](https://oreil.ly/9zZvt) 中找到 `csv` 参数的完整集合。

现在我们已经成功使用 `csv` 模块写入和读取了目标数据，让我们将 CSV 派生的 `nobel_winners` `dict` 传递给 `json` 模块。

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

对于字符串、整数和浮点数等数据原语，Python 字典可以很容易地保存（或 *转储*，用 JSON 术语来说）到 JSON 文件中，使用 `json` 模块。`dump` 方法接受一个 Python 容器和一个文件指针，将前者保存到后者：

```
import json

with open('data/nobel_winners.json', 'w') as f:
     json.dump(nobel_winners, f)

open('data/nobel_winners.json').read()
```

```
Out: '[{"category": "Physics", "name": "Albert Einstein",
"gender": "male", "year": 1921,
"nationality": "Swiss"}, {"category": "Physics",
"nationality": "British", "year": 1933, "name": "Paul Dirac",
"gender": "male"}, {"category": "Chemistry", "nationality":
"Polish", "year": 1911, "name": "Marie Curie", "gender":
"female"}]'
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

请注意，与我们的 CSV 文件转换不同，年份列的整数类型被保留了下来。

`json` 模块有 `loads` 和 `dumps` 方法，它们是文件访问方法的对应物，用于将 JSON 字符串加载到 Python 容器中，以及将 Python 容器转储为 JSON 字符串。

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

在序列化字符串或数字等简单数据类型时，默认的 `json` 编码器和解码器就足够了。但对于日期等更专业的数据，你需要自己进行编码和解码。这并不像听起来那么难，并且很快就会成为常规操作。让我们首先看看如何将你的 Python [`datetime`](https://oreil.ly/aHI4h) 对象编码为合理的 JSON 字符串。

编码包含 `datetime` 的 Python 数据的最简单方法是创建一个自定义编码器，如 示例 3-2 所示，该编码器作为 `cls` 参数提供给 `json.dumps` 方法。此编码器会依次应用于数据中的每个对象，并将日期或日期时间转换为其 ISO 格式字符串（参见 “处理日期、时间和复杂数据”）。

##### 示例 3-2\. 将 Python `datetime` 编码为 JSON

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

继承 `JSONEncoder` 以创建一个自定义的日期处理编码器。

![2](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO6-2)

测试对象是否为 `datetime`，如果是，则返回任何日期或日期时间的 `isoformat`（例如，2021-11-16T16:41:14.650802）。

![3](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO6-3)

使用 `cls` 参数设置自定义日期编码器。

让我们看看我们新的 `dumps` 方法如何处理一些 `datetime` 数据：

```
now_str = dumps({'time': datetime.datetime.now()})
now_str
Out:
'{"time": "2021-11-16T16:41:14.650802"}'
```

`time` 字段被正确转换为 ISO 格式字符串，可以解码为 JavaScript `Date` 对象（参见 “处理日期、时间和复杂数据” 了解演示）。

虽然你可以编写一个通用的解码器来处理任意 JSON 文件中的日期字符串，^(2) 但这可能并不明智。日期字符串的种类如此之多，最好在已知的数据集上手动完成这项工作。

古老的 `strptime` 方法是 `datetime.datetime` 包的一部分，非常适合将已知格式的时间字符串转换为 Python `datetime` 实例：

```
In [0]: from datetime import datetime

In [1]: time_str = '2021/01/01 12:32:11'

In [2]: dt = datetime.strptime(time_str, '%Y/%m/%d %H:%M:%S') 

In [3]: dt
Out[2]: datetime.datetime(2021, 1, 1, 12, 32, 11)
```

![1](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO7-1)

`strptime` 尝试使用各种指令（如 `%Y`（带世纪的年份）和 `%H`（零填充的小时数））将时间字符串与格式字符串匹配。如果成功，它会创建一个 Python `datetime` 实例。有关可用指令的完整列表，请参阅 [Python 文档](https://oreil.ly/Fi40k)。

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

因此，要将已知格式的日期字段转换为 `datetime` 以用于字典列表 `data`，你可以这样做：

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

现在我们已经处理了两种最流行的数据文件格式，让我们转向更强大的工具，看看如何从 SQL 和 NoSQL 数据库读取数据以及将数据写入其中。

## SQL

对于与 SQL 数据库交互，SQLAlchemy 是最流行的，也是我认为最好的 Python 库。如果速度和效率是问题，它允许你使用原始 SQL 指令，但也提供了一个强大的对象关系映射（ORM），允许你使用高级的、Pythonic 的 API 操作 SQL 表，本质上将它们视为 Python 类。

使用 SQL 读写数据同时允许用户将该数据视为 Python 容器是一个复杂的过程，尽管 SQLAlchemy 比低级 SQL 引擎更用户友好，但它仍然是一个相当复杂的库。我将在这里介绍基础知识，以我们的数据为目标，但鼓励你花一点时间阅读 [SQLAlchemy](https://oreil.ly/mCHr8) 上相当优秀的文档。让我们回顾一下我们打算写入和读取的 `nobel_winners` 数据集：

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

开始 SQLAlchemy 会话时，你需要做的第一件事是创建一个数据库引擎。此引擎将与相关数据库建立连接，并执行 SQLAlchemy 生成的通用 SQL 指令和返回的数据所需的任何转换。

几乎每种流行的数据库都有引擎，还有一个 *内存* 选项，它将数据库保存在 RAM 中，允许快速访问进行测试。^(3) 这些引擎的伟大之处在于它们是可互换的，这意味着你可以使用方便的基于文件的 SQLite 数据库进行开发，然后在生产期间通过更改单个配置字符串切换到更工业化的数据库，如 PostgreSQL。查看 [SQLAlchemy](https://oreil.ly/QmIj6) 了解可用的完整引擎列表。

指定数据库 URL 的格式为：

```
dialect+driver://username:password@host:port/database
```

因此，要连接到在 localhost 上运行的 `'nobel_winners'` MySQL 数据库，需要类似以下内容。请注意，`create_engine` 在这一点上实际上并不发出任何 SQL 请求，而只是设置执行此操作的框架：^(4)

```
engine = create_engine(
           'mysql://kyran:mypsswd@localhost/nobel_winners')
```

我们将使用基于文件的 SQLite 数据库，将 `echo` 参数设置为 `True`，这将输出 SQLAlchemy 生成的任何 SQL 指令。请注意冒号后的三个反斜杠：




```
from sqlalchemy import create_engine

engine = create_engine(
            'sqlite:///data/nobel_winners.db', echo=True)
```

SQLAlchemy 提供了多种与数据库交互的方式，但我建议使用更新的声明式风格，除非有充分的理由需要采用更底层、更精细的方法。本质上，通过声明式映射，你从一个基类派生出你的 Python SQL 表类，SQLAlchemy 会内省它们的结构和关系。更多详情请参阅 [SQLAlchemy](https://oreil.ly/q3IZf)。

## 定义数据库表

我们首先使用 `declarative_base` 创建一个 `Base` 类。这个基类将用于创建表类，SQLAlchemy 将从这些表类创建数据库的表模式。你可以使用这些表类以相当 Pythonic 的方式与数据库交互：

```
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()
```

请注意，大多数 SQL 库要求你正式定义表模式。这与 MongoDB 等无模式的 NoSQL 变体形成对比。我们将在本章后面看看 Dataset 库，它支持无模式 SQL。

使用这个 `Base`，我们定义我们的各种表——在我们的例子中，是一个单独的 `Winner` 表。示例 3-3 展示了如何派生 `Base` 并使用 SQLAlchemy 的数据类型来定义表模式。注意 `__tablename__` 成员，它将用于命名 SQL 表并作为检索它的关键字，以及可选的自定义 `__repr__` 方法，它将在打印表行时使用。

### 示例 3-3. 定义一个 SQL 数据库表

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

在 示例 3-3 中声明了我们的 `Base` 子类后，我们将其 `metadata` 的 `create_all` 方法与我们的数据库引擎一起提供，以创建我们的数据库。^(5) 因为我们在创建引擎时将 `echo` 参数设置为 `True`，我们可以从命令行看到 SQLAlchemy 生成的 SQL 指令：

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

有了我们新的 `winners` 表声明，我们可以开始向其中添加获奖者实例了。

## 使用会话添加实例

既然我们已经创建了数据库，我们需要一个会话来进行交互：

```
from sqlalchemy.orm import sessionmaker

Session = sessionmaker(bind=engine)
session = Session()
```

我们现在可以使用我们的 `Winner` 类来创建实例和表行，并将它们添加到会话中：

```
albert = Winner(**nobel_winners[0]) 
session.add(albert)
session.new 
Out:
IdentitySet([<Winner(name='Albert Einstein', category='Physics',
             year='1921')>])
```

![1](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO8-1)

Python 方便的 `**` 运算符将我们的第一个 `nobel_winners` 成员解包为键值对：`(name='Albert Einstein', category='Physics'...)`。

![2](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO8-2)

`new` 是已添加到此会话中的任何项目的集合。

请注意，所有的数据库插入和删除都发生在 Python 中。只有当我们使用 `commit` 方法时，数据库才会被更改。

> **提示**
> 尽可能少地使用提交，让 SQLAlchemy 在幕后施展其魔力。当你提交时，你的各种数据库操作应该由 SQLAlchemy 汇总并以高效的方式传达。提交涉及建立数据库握手和协商事务，这通常是一个缓慢的过程，你应该尽可能限制它，充分利用 SQLAlchemy 的簿记能力。

正如 `new` 方法所示，我们已经向会话添加了一个 `Winner`。我们可以使用 `expunge` 移除该对象，留下一个空的 `IdentitySet`：

```
session.expunge(albert) 
session.new
Out:
IdentitySet([])
```

![1](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO9-1)

从会话中移除该实例（有一个 `expunge_all` 方法可以移除所有添加到会话中的新对象）。

此时，尚未发生任何数据库插入或删除。让我们将 `nobel_winners` 列表的所有成员添加到会话中，并将它们提交到数据库：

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

既然我们已经将 `nobel_winners` 数据提交到数据库，让我们看看我们可以用它做什么，以及如何重新创建 示例 3-1 中的目标列表。

## 查询数据库

要访问数据，你可以使用 `session` 的 `query` 方法，其结果可以被过滤、分组和交集，从而允许完整的标准 SQL 数据检索范围。你可以在 [SQLAlchemy 文档](https://oreil.ly/2rEB4) 中查看可用的查询方法。现在，我将快速介绍一些针对我们诺贝尔数据集的最常见查询。

首先，让我们统计 winners 表中的行数：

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

`filter_by` 使用关键字表达式；它的 SQL 表达式对应物是 `filter`——例如，`filter(Winner.nationality == 'Swiss')`。注意 `filter` 中使用的布尔等价 `==`。

现在让我们获取所有非瑞士的物理学获奖者：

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

现在让我们按年份排序检索获奖者：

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

要重建我们的目标列表，在将会话查询返回的 `Winner` 对象转换为 Python `dict` 时需要一点努力。让我们编写一个小函数，从 SQLAlchemy 类创建一个 `dict`。我们将使用一点表内省来获取列标签（参见 示例 3-4）。

### 示例 3-4. 将 SQLAlchemy 实例转换为 `dict`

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

你可以通过更改其反射对象的属性来轻松更新数据库行：

```
marie = session.query(Winner).get(3) 
marie.nationality = 'French'
session.dirty 
Out:
IdentitySet([<Winner(name='Marie Curie', category='Chemistry',
year='1911')>])
```

![1](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO12-1)

获取 Marie Curie，国籍为波兰。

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

在本节中，我们处理了一个没有外键或与其他表关系的单一`winners`表，类似于 CSV 或 JSON 文件。SQLAlchemy 在处理多对一、一对多和其他数据库表关系时，提供了与使用隐式连接进行基本查询相同级别的便利性，通过向`query`方法提供多个表类或显式使用查询的`join`方法。更多详细信息，请查看[SQLAlchemy 文档中的示例](https://oreil.ly/6KFCf)。

## 使用 Dataset 简化 SQL

我最近经常使用的一个库是[Dataset](https://oreil.ly/aGqTL)，这是一个旨在使 SQL 数据库操作比现有的强大工具（如 SQLAlchemy）更简单、更 Python 化的模块。^6 Dataset 试图提供与使用无模式 NoSQL 数据库（如 MongoDB）时相同的便利程度，通过移除许多传统库所要求的正式样板，例如模式定义。Dataset 构建在 SQLAlchemy 之上，这意味着它几乎适用于所有主要数据库，并可以利用该一流库的强大功能、健壮性和成熟度。让我们看看它如何处理读写我们的目标数据集（来自示例 3-1）。

让我们使用刚刚创建的 SQLite *nobel_winners.db*数据库来测试 Dataset。首先，我们使用与 SQLAlchemy 相同的 URL/文件格式连接到 SQL 数据库：

```
import dataset

db = dataset.connect('sqlite:///data/nobel_winners.db')
```

要获取获奖者列表，我们使用其名称作为键从`db`数据库中获取一个表，然后使用不带参数的`find`方法返回所有获奖者：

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

请注意，Dataset 的`find`方法返回的实例是`OrderedDict`。这些有用的容器是 Python `dict`类的扩展，行为与字典类似，但记住项目插入的顺序，这意味着你可以保证迭代结果、弹出最后插入的项目等。这是一个非常方便的附加功能。

### 提示

对于数据操作者来说，最有用的 Python“电池”之一是`collections`，Dataset 的`OrderedDict`就来自这里。`defaultdict`和`Counter`类特别有用。请查看[Python 文档](https://oreil.ly/Vh4EF)中可用的内容。

让我们使用 Dataset 重新创建获奖者表，首先删除现有的表：

```
wtable = db['winners']
wtable.drop()

wtable = db['winners']
wtable.find()
#Out:
#[]
```

要重新创建我们删除的获奖者表，我们不需要像 SQLAlchemy 那样定义模式（参见“定义数据库表”）。Dataset 将从我们添加的数据中推断出模式，隐式地完成所有 SQL 创建。这是使用基于集合的 NoSQL 数据库时习惯的那种便利。让我们使用我们的`nobel_winners`数据集（示例 3-1）来插入一些获奖者字典。我们使用数据库事务和`with`语句来高效地插入对象，然后提交它们：^7

```
with db as tx: 
     tx['winners'].insert_many(nobel_winners)
```

![1](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO13-1)

使用`with`语句保证事务`tx`被提交到数据库。

让我们检查一切是否顺利：

```
list(db['winners'].find())
Out:
[OrderedDict([('id', 1), ('name', 'Albert Einstein'),
('category', 'Physics'), ('year', 1921), ('nationality',
'Swiss'), ('gender', 'male')]),
...
]
```

获奖者已被正确插入，并且它们的插入顺序由`OrderedDict`保留。

Dataset 非常适合基本的 SQL 工作，特别是检索你可能希望处理或可视化的数据。对于更高级的操作，它允许你使用`query`方法深入到 SQLAlchemy 的核心 API。

现在我们已经介绍了使用 SQL 数据库的基础知识，让我们看看 Python 如何使使用最流行的 NoSQL 数据库变得同样轻松。

## MongoDB

像 MongoDB 这样的以文档为中心的数据存储为数据处理者提供了很多便利。与所有工具一样，NoSQL 数据库有好的和坏的用例。如果你的数据已经过精炼和处理，并且不预计需要基于优化表连接的强大 SQL 查询语言，MongoDB 最初可能更容易使用。MongoDB 特别适合网络数据可视化，因为它使用二进制 JSON（BSON）作为其数据格式。作为 JSON 的扩展，BSON 可以处理二进制数据和`datetime`对象，并且与 JavaScript 配合得非常好。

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

使用 Python 创建 MongoDB 集合只需要几行代码：




```
from pymongo import MongoClient

client = MongoClient() 
db = client.nobel_prize 
coll = db.winners 
```

![1](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO14-1)

创建一个 Mongo 客户端，使用默认的主机和端口。

![2](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO14-2)

创建或访问`nobel_prize`数据库。

![3](img/#ch03.xhtml_co_reading_and_writing_data__span_class__keep_together__with_python__span__CO14-3)

如果`winners`集合存在，则会检索它；否则（如我们的情况），会创建它。

MongoDB 数据库默认在本地主机端口 27017 上运行，但也可以位于网络上的任何位置。它们还接受可选的用户名和密码。示例 3-5 展示了如何创建一个简单的实用函数来访问我们的数据库，并设置了标准默认值。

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

我们现在可以创建一个诺贝尔奖数据库并添加我们的目标数据集（示例 3-1）。让我们首先使用字符串常量来获取一个`winners`集合：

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

生成的`ObjectId`数组可用于未来的检索，但 MongoDB 已经在我们的`nobel_winners`列表上留下了它的印记，添加了一个隐藏的`id`属性。^(8)

### 提示

MongoDB 的`ObjectId`具有相当多的隐藏功能，远不止是一个简单的随机标识符。例如，你可以获取`ObjectId`的生成时间，这为你提供了一个方便的时间戳：

```
import bson
oid = bson.ObjectId()
oid.generation_time
Out: datetime.datetime(2015, 11, 4, 15, 43, 23...
```

完整详情请参阅[MongoDB BSON 文档](https://oreil.ly/NBwsk)。

现在我们已经在`winners`集合中有一些项目了，MongoDB 使得查找它们变得非常容易，其`find`方法接受一个字典查询：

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

有许多特殊的美元符号前缀运算符，允许进行复杂的查询。让我们使用`$gt`（大于）运算符查找 1930 年之后的所有获奖者：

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

你可以在[MongoDB 文档](https://oreil.ly/1D2Sr)中找到可用查询表达式的完整列表。

作为最后的测试，让我们将我们新的`winners`集合转换回 Python 字典列表。我们将为此任务创建一个实用函数：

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

空的`query dict {}`将查找集合中的所有文档。`del_id`是一个标志，默认情况下从项目中移除 MongoDB 的`ObjectId`。

我们现在可以创建我们的目标数据集：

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

MongoDB 的无模式数据库非常适合在个人工作或小团队中进行快速原型设计。特别是在大型代码库中，可能会出现一个节点，此时正式的模式成为有用的参考和健全性检查；当你选择数据模型时，文档形式易于适应是一个额外的好处。能够将 Python 字典作为查询传递给 PyMongo，以及能够访问客户端生成的`ObjectId`，是另外两个便利之处。

我们现在已将示例 3-1 中的`nobel_winners`数据通过了我们所需的所有文件格式和数据库。在总结之前，让我们考虑处理日期和时间的特殊情况。

# 处理日期、时间和复杂数据

能够舒适地处理日期和时间是数据可视化工作的基础，但也可能相当棘手。有许多方法可以将日期或日期时间表示为字符串，每种方法都需要单独的编码或解码。因此，在自己的工作中确定一种格式并鼓励他人也这样做是很好的。我建议使用[国际标准化组织（ISO）8601 时间格式](https://oreil.ly/HePpN)作为日期和时间的字符串表示，并使用[协调世界时（UTC）形式](https://oreil.ly/neP2I)。^(9)以下是 ISO 8601 日期和日期时间字符串的几个示例：

| 2021-09-23 | 一个日期（Python/C 格式代码`'%Y-%m-%d'`） |

| 2021-09-23T16:32:35Z | 一个 UTC（时间后的*Z*）日期和时间（`'T%H:%M:%S'`） |

| 2021-09-23T16:32+02:00 | 一个正两小时（+02:00）的 UTC 偏移量（例如，中欧时间） |

注意准备好处理不同时区的重要性。这些时区并不总是在经线上（参见[维基百科的时区条目](https://oreil.ly/NZyE4)），通常获得准确时间的最佳方法是使用 UTC 时间加上地理位置。

ISO 8601 是 JavaScript 使用的标准，在 Python 中也很容易使用。作为网络数据可视化者，我们主要关注的是创建一个字符串表示，该表示可以通过 JSON 在 Python 和 JavaScript 之间传递，并且在两端都能轻松编码和解码。

让我们以一个 Python `datetime`形式的日期和时间为例，将其转换为字符串，然后看看该字符串如何被 JavaScript 使用。

首先，我们生成我们的 Python `datetime`：

```
from datetime import datetime

d = datetime.now()
d.isoformat()
Out:
'2021-11-16T22:55:48.738105'
```

然后，这个字符串可以保存到 JSON 或 CSV 中，由 JavaScript 读取，并用于创建一个`Date`对象：



```
// JavaScript
d = new Date('2021-11-16T22:55:48.738105')
> Tue Nov 16 2021 22:55:48 GMT+0000 (Greenwich Mean Time)
```

我们可以使用 `toISOString` 方法将日期时间转换回 ISO 8601 字符串格式：

```
// JavaScript
d.toISOString()
> '2021-11-16T22:55:48.738Z'
```

最后，我们可以将字符串读回 Python 中。

如果你知道处理的是 ISO 格式的时间字符串，Python 的 `dateutil` 模块应该能胜任。^(10) 但你可能还是想对结果进行合理性检查：

```
from dateutil import parser

d = parser.parse('2021-11-16T22:55:48.738Z')
d
Out:
datetime.datetime(2021, 11, 16, 22, 55, 48, 738000,\
tzinfo=tzutc())
```

请注意，在从 Python 到 JavaScript 再返回的过程中，我们丢失了一些精度，因为后者处理的是毫秒，而不是微秒。这在任何数据可视化工作中都不太可能成为问题，但最好记住这一点，以防出现奇怪的时间错误。

# 总结

本章旨在让你能够熟练使用 Python 在数据可视化者可能遇到的各种文件格式和数据库之间移动数据。有效且高效地使用数据库是一项需要时间学习的技能，但你现在应该已经能够熟练处理绝大多数数据可视化用例的基本读写操作。

既然我们已经为数据可视化工具链提供了至关重要的润滑剂，那么让我们开始学习后续章节所需的基本 Web 开发技能。

^(1) 我建议使用 JSON 而不是 CSV 作为首选数据格式。

^(2) Python 模块 `dateutil` 有一个解析器，可以合理地解析大多数日期和时间，这可能是一个很好的基础。

^(3) 需要注意的是，为测试和生产使用不同的数据库配置可能不是一个好主意。

^(4) 关于此 *延迟初始化* 的详细信息，请参阅 [SQLAlchemy](https://oreil.ly/winYu)。

^(5) 这假设数据库尚不存在。如果存在，`Base` 将用于创建新的插入和解释检索。

^(6) Dataset 的官方座右铭是“懒人的数据库”。它不是标准 Anaconda 包的一部分，因此你需要使用 `pip` 从命令行安装它：`$ pip install dataset`。

^(7) 有关如何使用事务来分组更新的更多详细信息，请参阅[此文档](https://oreil.ly/vqvbv)。

^(8) MongoDB 的一个很酷的特性是 `ObjectId` 是在客户端生成的，无需向数据库查询它们。

^(9) 要从 UTC 获取实际的本地时间，你可以存储时区偏移量，或者更好的方法是，从地理坐标推导出来；这是因为时区并不完全遵循经线。

^(10) 要安装，只需运行 `pip install python-dateutil`。`dateutil` 是 Python `datetime` 的一个非常强大的扩展；请在 [Read the Docs](https://oreil.ly/y6YWS) 上查看它。

# 第 4 章 Web 开发入门

本章介绍你需要了解的核心 Web 开发知识，以便理解你为获取数据而抓取的网页，并构建你希望作为 JavaScript 可视化骨架的网页结构。正如你将看到的，在现代 Web 开发中，一点知识就能走得很远，特别是当你的重点是构建独立的可视化而不是整个网站时（更多详情请参阅“单页应用”）。

通常的注意事项适用：本章既是参考，也是教程。这里可能有一些你已经知道的内容，所以可以随意跳过，直接阅读新材料。

# 全局概览

朴素的网页是万维网（WWW）——互联网中被人使用的那部分——的基本构建块，它由各种类型的文件构成。除了多媒体文件（图像、视频、声音等），关键元素是文本性的，包括超文本标记语言（HTML）、层叠样式表（CSS）和 JavaScript。这三者，连同任何必要的数据文件，使用超文本传输协议（HTTP）传输，并用于构建你在浏览器窗口中看到和交互的页面，该页面由文档对象模型（DOM）描述，这是一个层次化的树，你的内容挂载其上。对这些元素如何交互的基本理解对于构建现代 Web 可视化至关重要，本章的目标是让你快速掌握。

Web 开发是一个庞大的领域，这里的目标不是让你成为一个成熟的 Web 开发者。我假设你希望尽可能限制需要做的 Web 开发工作量，只专注于构建现代可视化所必需的那部分。为了构建在 [*d3js.org*](https://d3js.org) 上展示、在《纽约时报》上发布或集成到基本交互式数据仪表板中的那种可视化，你实际上需要的 Web 开发技能出奇地少。你的劳动成果应该很容易被专门负责这项工作的人添加到更大的网站中。对于小型个人网站，你自己集成可视化也相当容易。

# 单页应用

*单页应用*（SPA）是使用 JavaScript 动态组装的 Web 应用程序（或整个网站），通常建立在轻量级的 HTML 骨架和可以使用 class 和 ID 属性动态应用的 CSS 样式之上。许多现代数据可视化都符合这一描述，包括本书最终构建的诺贝尔奖可视化。

SPA 通常是自包含的，其根文件夹可以轻松地集成到现有网站中或独立存在，只需要一个 HTTP 服务器，如 Apache 或 NGINX。

从 SPA 的角度思考我们的数据可视化，可以消除 JavaScript 可视化 Web 开发方面的许多认知负担，让我们能够专注于编程挑战。将可视化放到网上所需的技能仍然相当基础，并且很快就能掌握。通常这将是别人的工作。

# 工具准备

正如你将看到的，制作现代数据可视化所需的 Web 开发工具不过是一个不错的文本编辑器、现代浏览器和一个终端（图 4-1）。我将介绍我认为 Web 开发就绪编辑器的最低要求，以及非必需但不错的功能。

我选择的浏览器开发工具是 [Chrome 的 Web 开发者工具包](https://oreil.ly/52Z3e)，在所有平台上免费提供。它有很多标签页划分的功能，我将在本章介绍以下内容：

*   *Elements* 标签页，允许你探索网页的结构、其 HTML 内容、CSS 样式和 DOM 表示

*   *Sources* 标签页，你大部分的 JavaScript 调试将在这里进行

你需要一个终端来输出、启动本地 Web 服务器，也许还可以用 IPython 解释器来勾勒想法。如今，我倾向于使用基于浏览器的 [Jupyter notebooks](https://jupyter.org) 作为我的 Python 数据可视化*草稿本*——一个关键优势是会话以笔记本（*.ipynb*）文件的形式持久化，你可以用它在以后重新启动会话。你还可以通过嵌入式图表迭代地探索数据。我们将在第三部分中充分利用这一点。

![dpj2 0401](img/dpj2_0401.png)

###### 图 4-1\. 主要的 Web 开发工具

在讨论你需要的东西之前，让我们先处理一些你开始时不需要的东西，顺便澄清几个误区。

## 关于 IDE、框架和工具的误区



许多准 JavaScript 程序员普遍认为，为网页编程需要一套复杂的工具集，主要是智能开发环境（IDE），就像企业及其他领域的程序员普遍使用的那样。这可能成本不菲，并且带来了额外的学习曲线。好消息是，你只需一个像样的文本编辑器就能创建专业级的网页数据可视化。事实上，在你开始接触现代 JavaScript 框架之前（我建议你在掌握网页开发基础之前先别碰），IDE 并不能提供太多优势，而且通常性能更差。另一个好消息是，免费且轻量级的[Visual Studio Code IDE (VSCode)](https://code.visualstudio.com)已成为事实上的网页开发标准。如果你已经在使用 VSCode，或者想要更多功能，它将是跟随本书学习的一个得力工具。

还有一个常见的误解是，不使用某种框架就无法高效地进行 JavaScript 开发。^(1) 目前，许多框架正在争夺 JS 生态系统的控制权，其中大多数由创建它们的各大公司赞助。这些框架以令人眼花缭乱的速度更迭，我对于任何 JavaScript 初学者的建议是，在培养核心技能期间，完全忽略它们。使用小型、有针对性的库，例如 jQuery 生态系统中的库或 Underscore 的函数式编程扩展，看看在需要一个*非此即彼*的框架之前你能走多远。只有在遇到明确且迫切的需求时，才将自己锁定在一个框架中，而不是因为当前 JS 群体思维对其大加吹捧。^(2) 另一个重要的考虑是，D3 这个主要的网页数据可视化库，与我所知的任何大型框架都配合得不太好，尤其是那些想要控制 DOM 的框架。让 D3 符合框架规范是一项高级技能。

如果你经常逛网页开发论坛、Reddit 列表和 Stack Overflow，你还会发现大量工具不断争夺关注。例如有 JS+CSS 压缩器和监视器，可以在开发过程中自动检测文件更改并重新加载网页。虽然其中一些有其用武之地，但根据我的经验，有很多不靠谱的工具，它们在抓狂上浪费的时间可能比在提高生产力上获得的时间还多。重申一下，没有这些东西你也能非常高效，只应在迫切需要时才使用它们。有些工具值得保留，但几乎没有哪个对数据可视化工作是绝对必要的。

## 一个得力的文本编辑工具

在你的网页开发工具中，首要的是一个你用着顺手的文本编辑器，它至少应该能对多种语言进行语法高亮——在我们的例子中，是 HTML、CSS、JavaScript 和 Python。你可以使用普通的、无高亮功能的编辑器，但长远来看，这会很痛苦。语法高亮、代码检查、智能缩进之类的功能能大大减轻编程过程中的认知负担，以至于我认为缺少它们是一个限制因素。以下是我对文本编辑器的最低要求：

*   对你使用的所有语言进行语法高亮

*   可配置的语言缩进级别和类型（例如，Python 4 个空格软制表符，JavaScript 2 个空格软制表符）

*   多窗口/窗格/标签页，便于在代码库中轻松导航

*   一个像样的[代码检查器](https://oreil.ly/6BOEU)（参见图 4-2）

如果你使用的是相对高级的文本编辑器，除了代码检查器可能需要一些配置外，以上所有功能都应是标配。

![dpj2 0402](img/dpj2_0402.png)

###### 图 4-2\. 运行中的代码检查器持续分析 JavaScript，用红色高亮显示语法错误，并在出错行左侧添加一个感叹号

## 带有开发工具的浏览器

在现代网页开发中，功能齐全的 IDE 不那么重要的一个原因是，调试的最佳场所是网页浏览器本身，而且浏览器的变化如此之快，任何试图模拟该环境的 IDE 都将面临巨大挑战。除此之外，现代网页浏览器已经发展出一套强大的调试和开发工具。其中最好的是[Chrome DevTools](https://oreil.ly/jBLc9)，它提供了海量功能，从复杂的（对 Python 程序员来说肯定是）调试（参数断点、变量监视等）到内存和处理器优化分析、设备模拟（想知道你的网页在智能手机或平板电脑上是什么样子吗？）等等。Chrome DevTools 是我的首选调试器，本书将使用它。像本书涵盖的所有工具一样，它是免费使用的。

## 终端或命令提示符

终端或命令行是你启动各种服务器的地方，也可能输出有用的日志信息。你也可以在这里尝试 Python 模块或运行 Python 解释器（IPython 在许多方面是最好的）。

# 构建一个网页

一个典型的网页可视化包含四个要素：

*   一个 HTML 骨架，为我们的程序化可视化提供占位符

*   层叠样式表（CSS），定义外观和感觉（例如，边框宽度、颜色、字体大小、内容块的位置）

*   用于构建可视化的 JavaScript

*   待转换的数据

前三个只是文本文件，使用我们喜欢的编辑器创建，并通过 Web 服务器传递给浏览器（参见第 12 章）。让我们依次审视每一个。

## 使用 HTTP 提供页面

用于构建特定网页的 HTML、CSS 和 JS 文件（以及任何相关的数据文件、多媒体等）的传递，是通过超文本传输协议在服务器和浏览器之间协商的。HTTP 提供了多种方法，最常用的是 GET，它请求一个网页资源，如果一切顺利则从服务器检索数据，否则抛出错误。我们将在第 6 章中使用 GET 以及 Python 的`requests`模块来抓取一些网页内容。

为了处理浏览器生成的 HTTP 请求，你需要一个服务器。在开发过程中，你可以使用 Python 内置的 Web 服务器（“自带电池”的一部分），它是`http`模块的一部分，在本地运行一个小型服务器。你在命令行启动服务器，可以指定端口号（默认 8000），如下所示：

```
$ python -m http.server 8080
Serving HTTP on 0.0.0.0 port 8080 (http://0.0.0.0:8080/) ...
```

这个服务器现在正在本地 8080 端口提供内容。你可以在浏览器中访问`http://localhost:8080`来访问它提供的站点。

`http.server`模块是个不错的东西，用于演示等场景还可以，但它缺少许多基本功能。因此，正如我们将在第四部分中看到的，最好掌握使用一个合适的开发（和生产）服务器，比如 Flask（本书选择的服务器）。

## DOM

你通过 HTTP 发送的 HTML 文件在浏览器端被转换为文档对象模型，或 DOM，而 DOM 又可以被 JavaScript 修改，因为这个程序化的 DOM 是 D3 等数据可视化库的基础。DOM 是一个树状结构，由层次化的节点表示，顶层节点是主网页或文档。



本质上，你编写或通过模板生成的 HTML 会被浏览器转换为一个节点树层次结构，每个节点代表一个 HTML 元素。顶层节点被称为*文档对象*，所有其他节点以父子关系的方式派生。以编程方式操作 DOM 是 jQuery 和强大的 D3 等库的核心，因此对正在发生的事情有一个良好的心智模型至关重要。感受 DOM 的一个好方法是使用*Chrome DevTools*（我推荐的工具集）等 Web 工具来检查树的各个分支。

你在网页上看到的任何渲染内容，其对象状态（显示或隐藏、矩阵变换等）的记录都是通过 DOM 完成的。D3 的强大创新在于将数据直接附加到 DOM，并利用它来驱动视觉变化（数据驱动文档）。

# HTML 骨架

典型的 Web 可视化使用一个 HTML 骨架，并使用 JavaScript 在其上构建可视化。

HTML 是用于描述网页内容的语言。它最初由物理学家蒂姆·伯纳斯-李于 1980 年在瑞士欧洲核子研究中心粒子加速器综合体工作时提出。它使用`<div>`、`<img>`和`<h>`等标签来构建页面内容的结构，而 CSS 则用于定义外观和感觉。^(3) HTML5 的出现大大减少了样板代码，但其本质在这三十年里基本保持不变。

完全规范的 HTML 过去涉及许多相当令人困惑的标题标签，但 HTML5 在更用户友好的极简主义方面进行了一些思考。这基本上是起始模板的最低要求：^(4)

```html
<!DOCTYPE html>
<meta charset="utf-8">
<body>
    <!-- page content -->
</body>
```

因此，我们只需要声明文档 HTML、我们的 8 位 Unicode 字符集，以及一个`<body>`标签，然后在其下添加页面内容。这比以前所需的记录工作有了很大改进，并且为创建将被转换为网页的文档提供了非常低的入门门槛。注意注释标签的形式：`<!-- comment -->`。

更现实地说，我们可能希望添加一些 CSS 和 JavaScript。你可以通过使用`<style>`和`<script>`标签直接将两者添加到 HTML 文档中，如下所示：

```html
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

这种单页 HTML 形式经常用于示例中，例如[*d3js.org*](https://d3js.org)上的可视化。在演示代码或跟踪文件时，处理单个页面很方便，但通常我建议将 HTML、CSS 和 JavaScript 元素分离到单独的文件中。除了在代码库变大时更容易导航之外，这样做的主要好处是你可以充分利用编辑器的特定语言增强功能，例如可靠的语法高亮和代码检查（本质上是实时语法检查）。虽然一些编辑器和库声称可以处理嵌入式 CSS 和 JavaScript，但我还没有找到一个足够好的。

要使用 CSS 和 JavaScript 文件，我们只需使用`<link>`和`<script>`标签将它们包含在 HTML 中，如下所示：

```html
<!DOCTYPE html>
<meta charset="utf-8">
<link rel="stylesheet" href="style.css" />
<body>
    <!-- page content -->
    <script type="text/javascript" src="script.js"></script>
</body>
```

## 标记内容

可视化通常使用可用 HTML 标签的一小部分，通常通过将元素附加到 DOM 树来以编程方式构建页面。

最常见的标签是`<div>`，用于标记一块内容。`<div>`可以包含其他`<div>`，从而形成树层次结构，其分支在元素选择和传播用户界面（UI）事件（如鼠标单击）时使用。这是一个简单的`<div>`层次结构：

```html
<div id="my-chart-wrapper" class="chart-holder dev">
    <div id="my-chart" class="bar chart">
         this is a placeholder, with parent #my-chart-wrapper
    </div>
</div>
```

注意`id`和`class`属性的使用。这些在选择 DOM 元素和应用 CSS 样式时使用。ID 是唯一标识符；每个元素应该只有一个，并且每个页面中任何特定 ID 应该只出现一次。class 可以应用于多个元素，允许批量选择，并且每个元素可以有多个 class。

对于文本内容，主要标签是`<p>`、`<h*>`和`<br>`。你会经常使用这些。这段代码生成图 4-3：

```html
<h2>A Level-2 Header</h2>
<p>A paragraph of body text with a line break here..</br>
and a second paragraph...</p>
```

![dpj2 0403](img/dpj2_0403.png)

###### 图 4-3\. 一个 h2 标题和文本

标题标签按大小从最大的`<h1>`开始反向排序。

`<div>`、`<h*>`和`<p>`被称为*块级元素*。它们通常以新行开始和结束。另一类标签是*内联元素*，它们显示时没有换行。图像`<img>`、超链接`<a>`和表格单元格`<td>`属于此类，其中包括用于内联文本的`<span>`标签：

```html
<div id="inline-examples">
    <img src="path/to/image.png" id="prettypic"> 
    <p>This is a <a href="link-url">link</a> to
        <span class="url">link-url</span></p> 
</div>
```

![1](img/#ch04.xhtml_co_webdev_101_CO1-1)

注意，图像不需要结束标签。

![2](img/#ch04.xhtml_co_webdev_101_CO1-2)

span 和 link 在文本中是连续的。

其他有用的标签包括列表，有序列表`<ol>`和无序列表`<ul>`：

```html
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

这里我们直接在`div`标签上应用了 CSS 样式（内联）。有关`flex`显示属性的介绍，请参阅“使用 Flex 定位和调整容器大小”。

图 4-4 显示了渲染后的列表。

![dpj2 0404](img/dpj2_0404.png)

###### 图 4-4\. HTML 列表

HTML 还有一个专用的`<table>`标签，如果你想在可视化中呈现原始数据，这很有用。这段 HTML 生成了图 4-5 中的标题和行：

```html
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

标题行

![2](img/#ch04.xhtml_co_webdev_101_CO3-2)

第一行数据

![dpj2 0405](img/dpj2_0405.png)

###### 图 4-5\. 一个 HTML 表格

当你进行 Web 可视化时，前面标签中最常用的是文本标签，它们提供说明、信息框等。但我们 JavaScript 工作的重点可能会放在构建以可缩放矢量图形（SVG）`<svg>`和`<canvas>`标签为根的 DOM 分支上。在大多数现代浏览器上，`<canvas>`标签还支持 3D *WebGL*上下文，允许将*OpenGL*可视化嵌入页面中。^(5)

我们将在“可缩放矢量图形”中讨论 SVG，这是本书的重点，也是强大的 D3 库使用的格式。现在让我们看看如何为内容块添加样式。

### CSS



*CSS*，即层叠样式表，是一种用于描述网页外观和感觉的语言。虽然你可以将样式属性硬编码到 HTML 中，但这通常被认为是不良实践。^(6) 更好的做法是为你的标签添加`id`或`class`，并在样式表中使用它们来应用样式。

CSS 中的关键词是*层叠*。CSS 遵循优先级规则，因此在发生冲突时，最新的样式会覆盖较早的样式。这意味着样式表的包含顺序很重要。通常，你希望你的样式表最后加载，这样你就可以覆盖浏览器默认样式和你使用的任何库定义的样式。

图 4-6 展示了如何使用 CSS 为 HTML 元素应用样式。首先，你使用井号(`#`)来选择唯一的 ID，使用点(`.`)来选择类的成员，从而选择元素。然后，你定义一个或多个属性/值对。请注意，`font-family`属性可以是一个按偏好顺序排列的备选列表。这里我们希望浏览器默认的`serif`（有衬线）`font-family`被更现代的`sans-serif`（无衬线）取代，其中`Helvetica Neue`是我们的首选。

![dpj2 0406](img/dpj2_0406.png)

###### 图 4-6. 使用 CSS 为页面设置样式

理解 CSS 优先级规则是成功应用样式的关键。简而言之，顺序是：

1.  CSS 属性后的`!important`声明优先级最高。
2.  越具体越好（即，ID 优先于类）。
3.  声明的顺序：最后的声明获胜，但需服从*1*和*2*。

例如，假设我们有一个类为`alert`的`<span>`：

```html
<span class="alert" id="special-alert">
something to be alerted to</span>
```

在我们的*style.css*文件中添加以下内容将使警报文本变为红色和粗体：

```css
.alert { font-weight:bold; color:red }
```

如果我们随后在*style.css*中添加以下内容，ID 颜色黑色将覆盖类颜色红色，而类`font-weight`保持粗体：

```css
#special-alert {background: yellow; color:black}
```

为了强制警报使用红色，我们可以使用`!important`指令：^(7)

```css
.alert { font-weight:bold; color:red !important }
```

如果我们随后在*style.css*之后添加另一个样式表*style2.css*：

```html
<link rel="stylesheet" href="style.css" type="text/css" />
<link rel="stylesheet" href="style2.css" type="text/css" />
```

其中*style2.css*包含以下内容：

```css
.alert { font-weight:normal }
```

那么警报的`font-weight`将恢复为`normal`，因为新的类样式是最后声明的。

## JavaScript

JavaScript 是唯一基于浏览器的编程语言，所有现代浏览器都内置了解释器。为了进行任何稍微高级一点的操作（这包括所有现代网络可视化），你应该具备 JavaScript 基础。[TypeScript](https://www.typescriptlang.org)是 JavaScript 的超集，提供强类型，目前正获得大量关注。TypeScript 编译为 JavaScript，并且预设了对 JavaScript 的掌握。

99%的编码网络可视化示例，也就是你应该学习的那些，都是用 JavaScript 编写的，而时髦的替代方案往往会随着时间的推移而淡出。本质上，精通（如果不是掌握）JavaScript 是进行有趣网络可视化的先决条件。

对于 Python 开发者来说，好消息是，一旦你驯服了它一些更笨拙的怪癖，JavaScript 实际上是一门相当不错的语言。^(8) 正如我在第 2 章中所示，JavaScript 和 Python 有很多共同点，通常很容易将一种语言翻译成另一种。

## 数据

为你的网络可视化提供动力所需的数据将由 Web 服务器以静态文件（例如，JSON 或 CSV 文件）的形式提供，或者通过某种 Web API（例如，[RESTful APIs](https://oreil.ly/RwvhM)）动态提供，通常是从服务器端的数据库中检索数据。我们将在第四部分中涵盖所有这些形式。

尽管过去很多数据是以[XML 形式](https://oreil.ly/2IvEi)交付的，但现代网络可视化主要使用 JSON，其次是 CSV 或 TSV 文件。

[JSON](https://oreil.ly/kCBDk)（JavaScript Object Notation 的缩写）是事实上的网络可视化数据标准，我建议你学会喜欢它。它显然与 JavaScript 配合得非常好，但它的结构对 Python 开发者来说也很熟悉。正如我们在"JSON"中看到的，用 Python 读写 JSON 数据非常简单。这里有一个 JSON 数据的小例子：

```json
{
  "firstName": "Groucho",
  "lastName": "Marx",
  "siblings": ["Harpo", "Chico", "Gummo", "Zeppo"],
  "nationality": "American",
  "yearOfBirth": 1890
}
```

# Chrome DevTools

近年来 JavaScript 引擎的军备竞赛带来了性能的巨大提升，与之相匹配的是各种浏览器内置的日益复杂的开发工具。Firefox 的 Firebug 曾一度领先，但[Chrome DevTools](https://oreil.ly/djHBp)已经超越了它，并且一直在增加功能。现在你可以用 Chrome 的标签式工具做很多事情，但在这里我将介绍两个最有用的标签页：专注于 HTML+CSS 的*Elements*和专注于 JavaScript 的*Sources*。这两个标签页都与 Chrome 的开发者控制台相辅相成，如"JavaScript"中所示。

## Elements 标签页

要访问 Elements 标签页，请从右侧选项菜单中选择更多工具→开发者工具，或使用 Ctrl-Shift-I 键盘快捷键（Mac 上为 Cmd-Option-I）。

图 4-7 展示了 Elements 标签页的工作情况。你可以使用左侧的放大镜选择页面上的 DOM 元素，并在左侧面板中查看其 HTML 分支。右侧面板允许你查看应用于该元素的 CSS 样式，并查看附加的任何事件监听器或 DOM 属性。

![dpj2 0407](img/dpj2_0407.png)

###### 图 4-7. Chrome DevTools Elements 标签页

Elements 标签页一个非常酷的功能是，你可以交互式地更改元素的 CSS 样式和属性。^(9) 这是优化数据可视化外观和感觉的好方法。

Chrome 的 Elements 标签页提供了一种探索页面结构的好方法，可以了解不同元素是如何定位的。这是理解如何使用`position`和`float`属性定位内容块的好方法。观察专业人士如何应用 CSS 样式是提升你的技能并学习一些有用技巧的好方法。

## Sources 标签页

Sources 标签页允许你查看页面中包含的任何 JavaScript。图 4-8 展示了该标签页的工作情况。在左侧面板中，你可以选择一个脚本或一个带有嵌入式`<script>`标签 JavaScript 的 HTML 文件。如图所示，你可以在代码中设置断点，加载页面，然后在中断时查看调用栈和任何作用域或全局变量。这些断点是参数化的，因此你可以设置触发条件，这在你想要捕获并单步执行特定配置时非常方便。在中断时，你可以使用标准的步入、步出和步过函数等操作。

![dpj2 0408](img/dpj2_0408.png)

###### 图 4-8. Chrome DevTools Sources 标签页

Sources 标签页是一个极好的资源，大大减少了在尝试调试 JavaScript 时对控制台日志记录的需求。^(10) 事实上，曾经 JS 调试是一个主要的痛点，现在几乎变成了一种乐趣。

## 其他工具



Chrome 开发者工具的那些标签页里蕴含着海量功能，而且它们几乎每天都在更新。你可以进行内存和 CPU 时间线分析与性能剖析，监控网络下载，并针对不同的设备形态测试你的页面。但作为一名数据可视化开发者，你大部分时间都会花在“元素”和“源代码”这两个标签页上。

# 一个带占位符的基础页面

既然我们已经介绍了网页的主要元素，现在让我们把它们组合起来。大多数网络可视化项目都始于 HTML 和 CSS 骨架，其中包含一些占位符元素，等待用少量 JavaScript 和数据来填充（参见“单页应用”）。

我们首先需要 HTML 骨架，使用示例 4-1 中的代码。它由一个 `<div>` 内容块树组成，定义了三个图表元素：一个页眉、一个主体和一个侧边栏部分。我们将此文件保存为 `index.xhtml`。

##### 示例 4-1\. 文件 `index.xhtml`，我们的 HTML 骨架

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

现在我们有了 HTML 骨架，我们想用一些 CSS 来设置它的样式。这将使用我们内容块的类和 ID 来调整大小、位置、背景颜色等。为了应用我们的 CSS，在示例 4-1 中我们导入了一个 `style.css` 文件，如示例 4-2 所示。

##### 示例 4-2\. `style.css` 文件，提供我们的 CSS 样式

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

这个 `dev` 类是一种方便查看任何可视化块边框的方法，这在可视化工作中很有用。

![2](img/#ch04.xhtml_co_webdev_101_CO4-2)

使 `chart-components` 成为相对定位的父元素。

![3](img/#ch04.xhtml_co_webdev_101_CO4-3)

使 `main` 和 `sidebar` 的位置相对于 `chart-components`。

![4](img/#ch04.xhtml_co_webdev_101_CO4-4)

将此块定位在与 `chart-components` 右壁齐平的位置。

我们使用了主体和侧边栏图表元素的绝对定位（示例 4-2）。使用 CSS 定位内容块有多种方式，但绝对定位可以让你精确控制它们的位置，如果你想让外观恰到好处，这是必须的。

在指定了 `chart-components` 容器的大小后，`main` 和 `sidebar` 子元素的大小和位置是使用其父元素的百分比来设置的。这意味着对 `chart-components` 大小的任何更改都会反映在其子元素中。

定义好 HTML 和 CSS 后，我们可以通过在包含示例 4-1 和示例 4-2 中定义的 `index.xhtml` 和 `style.css` 文件的项目目录中启动 Python 的单行 HTTP 服务器来检查骨架，如下所示：

```bash
$ python -m http.server 8000
Serving HTTP on 0.0.0.0 port 8000 ...
```

图 4-9 显示了打开“元素”标签页后的结果页面，展示了页面的 DOM 树。

图表的内容块现在已正确定位和调整大小，准备好让 JavaScript 添加一些引人入胜的内容。

![dpj2 0409](img/dpj2_0409.png)

###### 图 4-9\. 构建一个基础网页

# 使用 Flex 定位和调整容器大小

历史上，使用 CSS 定位和调整内容（通常是 `<div>` 容器）的大小有点像一门玄学。大量的浏览器不兼容性以及关于填充或边距定义的分歧更是雪上加霜。但即使考虑到这些，所使用的 CSS 属性也显得相当临时。通常，实现看似完全合理的定位或调整大小的目标，都需要深藏在 Stack Overflow 帖子深处的晦涩 CSS 知识。一个例子就是在水平和垂直方向上居中一个 `div`。^(11) 随着 CSS 弹性盒（flex-box）的出现，这一切都改变了，它使用了一些强大的新 CSS 属性，提供了你几乎需要的所有大小和位置调整功能。

弹性盒并非一个能统治所有 CSS 属性的属性——上一节演示的绝对定位仍然有其用武之地，尤其是在数据可视化中——但它们是一组非常强大的属性，通常代表实现特定放置/调整大小任务的最简单、有时甚至是唯一的方式。过去需要 CSS 专业知识才能实现的效果，现在相对新手也能轻松掌握，而锦上添花的是，弹性盒与可变屏幕比例配合得非常好——这就是弹性（flex）的力量。考虑到这一点，让我们看看使用基本的弹性属性可以做些什么。

首先，我们将使用一点 HTML 创建一个包含三个子 `div`（盒子）的容器 `div`。子盒子将具有 `box` 类和一个 ID，以便应用特定的 CSS：

```html
<div class="container" id="top-container">
  <div class="box" id="box1">box 1</div>
  <div class="box" id="box2">box 2</div>
  <div class="box" id="box3">box 3</div>
</div>
```

初始 CSS 给容器一个红色边框、宽度和高度（600x400）。盒子是 100 像素宽和高（80 像素加上 10 像素填充），并带有绿色边框。一个新颖的 CSS 属性是容器的 `display: flex`，它建立了一个弹性显示上下文。其结果可以在图 4-10（`display: flex`）中看到，它显示盒子以行而不是默认的列呈现，每个盒子占据自己的行：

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

###### 图 4-10\. 使用弹性盒进行定位和调整大小

弹性显示会响应具有 `flex` 属性的子元素，通过扩展它们的大小以适应可用空间。如果我们让盒子具有弹性，它们会通过扩展来填充容器行。图 4-10（`flex-direction: row`）显示了结果。注意 `flex` 属性覆盖了盒子的 `width` 属性，允许它们扩展：

```css
.box {
  /* ... */
  flex: 1;
}
```

`flex-direction` 属性默认为 `row`。通过将其设置为 `column`，盒子被放置在一列中，并且 `height` 属性被覆盖，允许它们扩展以适应容器的高度。图 4-10（`direction column`）显示了结果：

```css
.container {
  /* ... */
  flex-direction: column;
}
```

从盒子中移除或注释掉 `width` 和 `height` 属性会使它们完全灵活，能够在水平和垂直方向上扩展，产生图 4-10（`full flex`）：

```css
.box {
  /* ... */
  /* width: 80px;
  height: 80px; */
  flex: 1;
}
```



如果你想反转弹性盒子的排列顺序，可以使用 `row-reverse` 和 `column-reverse` 这两个 `flex-direction` 值。图 4-10（列反转）展示了反转列后的效果：

```
.container {
  /* ... */
  flex-direction: column-reverse;
}
```

盒子的 `flex` 属性值代表尺寸权重。最初所有盒子的权重均为 1，这使它们大小相等。如果我们给第一个盒子设置权重为 2，它将占据指定行或列方向上可用空间的一半（2 / (1 + 1 + 2)）。图 4-10（#box1 flex 2）展示了增加 `box1` 的 flex 值后的结果：

```
#box1 {
  flex: 2;
}
```

如果我们恢复盒子的 100 像素高度和宽度（包括内边距）约束，并移除它们的 `flex` 属性，就能展示弹性布局定位的强大功能。同时还需要移除 `box1` 上的 flex 指令：

```
.box {
  width: 80px;
  height: 80px;
  /* flex: 1; */
}

#box1 {
  /* flex: 2; */
}
```

对于固定尺寸的内容，弹性布局提供了多种属性来实现内容的精确放置。这类操作过去常常需要各种复杂的 CSS 技巧。首先，让我们使用基于行的间距将盒子均匀分布在容器中。神奇的属性是 `justify-content`，其值为 `space-between`；图 4-10（space between）展示了结果：

```
.container {
  /* ... */
  flex-direction: row;
  justify-content: space-between;
}
```

`space-between` 有一个互补值 `space-around`，它通过在左右添加相等的内边距来分布内容。图 4-10（space around）展示了结果：

```
.container {
  /* ... */
  justify-content: space-around;
}
```

通过组合 `justify-content` 和 `align-items` 属性，我们可以实现 CSS 定位的终极目标——将内容在垂直和水平方向上居中。我们将使用弹性布局的 `gap` 属性在盒子之间添加 20 像素的间距：

```
.container {
  /* ... */
    gap: 20px;
    justify-content: center;
    align-items: center;
}
```

图 4-10（使用 `gap` 居中）展示了我们的内容稳稳地放置在容器中央。

弹性布局的另一个妙处在于它完全支持递归。`div` 既可以*拥有* display flex 属性，也可以*作为*弹性内容。这使得实现复杂的内容布局变得轻而易举。让我们通过一个嵌套弹性盒子的小示例来清晰说明这一点。

我们将首先使用一些 HTML 构建一个嵌套的盒子树（包括主容器盒子）。我们将为每个盒子和容器分配一个 ID 和类：

```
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

以下 CSS 将主容器的高度设置为 800 像素（默认情况下它会填满可用宽度），设置弹性布局，并将 flex-direction 设为 column，使其弹性内容垂直堆叠。

有三个容器需要堆叠，它们既是弹性的，又为其内容提供弹性布局。盒子有红色边框，并且完全灵活（未指定宽度或高度）。默认情况下，所有盒子的 flex 权重均为 1。

中间容器有一个固定宽度的盒子（宽度 66%），并使用 `justify-content: center` 将其居中。

底部容器的 flex 值为 2，使其高度是其兄弟容器的两倍。它有两个权重相等的盒子，其中一个（`box5`）包含两个垂直堆叠的盒子（`flex-direction: column`）。这个相当复杂的布局（参见图 4-11）仅用少量 CSS 就实现了，并且通过更改几个弹性布局属性就能轻松调整：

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

###### 图 4-11. 嵌套弹性盒子

弹性盒子为你的 HTML 内容提供了一个非常强大的尺寸和定位上下文，它能响应容器大小并易于调整。如果你想让内容垂直排列而非水平排列，只需更改一个属性即可。对于更精确的定位和尺寸控制，可以使用 [CSS 网格布局](https://oreil.ly/lVilF)，但我建议你最初将精力集中在弹性布局上——它代表了当前 CSS 学习投资的最佳回报。更多示例请参阅关于弹性盒子的 [CSS-Tricks 文章](https://oreil.ly/JJgbG) 和[这份便捷速查表](https://flexboxsheet.com)。

## 用内容填充占位符

在 HTML 中定义好内容块并用 CSS 定位后，现代数据可视化使用 JavaScript 来构建其交互式图表、菜单、表格等。在现代浏览器中创建可视化内容（除了图像或多媒体标签）有多种方式，主要有：

*   使用特殊 HTML 标签的可缩放矢量图形（SVG）

*   绘制到 2D `canvas` 上下文

*   绘制到 3D `canvas` WebGL 上下文，允许使用 OpenGL 命令的子集

*   使用现代 CSS 创建动画、图形基元等

由于 SVG 是 D3（在许多方面是最大的 JavaScript 数据可视化库）的首选语言，你看到的许多酷炫的网络数据可视化，例如《*纽约时报*》的作品，都是使用它构建的。广义上说，除非你预计可视化中会有大量（>1,000）移动元素，或者需要使用特定的基于 `canvas` 的库，否则 SVG 可能是最佳选择。

通过使用矢量而非像素来表达其基元，SVG 通常能生成更清晰的图形，并能平滑地响应缩放操作。它在处理文本方面也表现得更好，这对于许多可视化来说至关重要。SVG 的另一个关键优势是用户交互（例如鼠标悬停或点击）是浏览器原生支持的，属于标准 DOM 事件处理的一部分。^(12) 最后一点优势是，由于图形组件构建在 DOM 上，你可以使用浏览器的开发工具（参见 “Chrome DevTools”）来检查和调整它们。这使得调试和优化可视化比在 `canvas` 相对黑盒的环境中寻找错误要容易得多。

当你需要超越简单的图形基元（如圆形和线条）时，例如整合 PNG 和 JPG 等图像时，`canvas` 图形上下文就派上用场了。`canvas` 通常比 SVG 性能更好，因此任何包含大量移动元素^(13) 的内容最好渲染到 canvas 上。如果你有雄心壮志或想超越 2D 图形，你甚至可以通过使用特殊形式的 `canvas` 上下文——基于 OpenGL 的 WebGL 上下文——来释放现代显卡的强大威力。只需记住，使用 SVG 时简单的用户交互（例如点击可视化元素）在 `canvas` 中通常需要手动从鼠标坐标推导，这增加了一层棘手的复杂性。



本书工具链最终实现的诺贝尔奖数据可视化主要基于 D3 构建，因此 SVG 图形是本书的重点。熟练掌握 SVG 是现代基于 Web 的数据可视化的基础，让我们先来学习一些入门知识。

# 可缩放矢量图形

所有 SVG 创作都从一个`<svg>`根标签开始。所有图形元素（如圆形、线条及其组合）都定义在 DOM 树的这个分支上。示例 4-3 展示了一个我们将在后续演示中使用的小型 SVG 上下文——一个浅灰色、ID 为`chart`的矩形。我们还包含了从[*d3js.org*](https://d3js.org)加载的 D3 库，以及项目文件夹中的*script.js* JavaScript 文件。

##### 示例 4-3\. 基本 SVG 上下文

```
<!DOCTYPE html>
<meta charset="utf-8">
<!-- 一些 CSS 样式规则 -->
<style>
  svg#chart {
  background: lightgray;
  }
</style>

<svg id="chart" width="300" height="225">
</svg>

<!-- 第三方库和我们的 JS 脚本。 -->
<script src="http://d3js.org/d3.v7.min.js"></script>
<script src="script.js"></script>
```

现在我们已经准备好了 SVG 画布，让我们开始绘制一些图形。

## `<g>` 元素

我们可以使用分组`<g>`元素将形状组合在`<svg>`元素内。正如我们将在“使用分组”中看到的，分组中的形状可以一起操作，包括更改它们的位置、缩放或不透明度。

## 圆形

创建 SVG 可视化——从最简单的静态条形图到功能齐全的交互式地理杰作——都涉及将相当小的一组图形基元（如线条、圆形和功能强大的路径）组合在一起。每个元素都有自己的 DOM 标签，并会随着变化而更新。^(14) 例如，它的*x*和*y*属性会更改以反映其在`<svg>`或分组（`<g>`）上下文中的任何平移。

让我们在`<svg>`上下文中添加一个圆形来演示：

```
<svg id="chart" width="300" height="225">
  <circle r="15" cx="100" cy="50"></circle>
</svg>
```

添加一点 CSS 来设置圆形的填充颜色：

```
#chart circle{ fill: lightblue }
```

这将生成图 4-12。请注意，*y*坐标是从`<svg>` `'#chart'`容器的顶部开始测量的，这是常见的图形约定。

![dpj2 0412](img/dpj2_0412.png)

###### 图 4-12\. 一个 SVG 圆形

现在让我们看看如何为 SVG 元素应用样式。

## 应用 CSS 样式

图 4-12 中的圆形使用 CSS 样式规则填充为浅蓝色：

```
#chart circle{ fill: lightblue }
```

在现代浏览器中，你可以使用 CSS 设置大多数 SVG 视觉样式，包括`fill`、`stroke`、`stroke-width`和`opacity`。因此，如果我们想要一条粗的、半透明的绿色线条（ID 为`total`），可以使用以下 CSS：

```
#chart line#total {
    stroke: green;
    stroke-width: 3px;
    opacity: 0.5;
}
```

你也可以将样式设置为标签的属性，尽管通常更推荐使用 CSS：

```
<svg>
  <circle r="15" cx="100" cy="50" fill="lightblue"></circle>
</svg>
```

### 提示

哪些 SVG 特性可以通过 CSS 设置，哪些不能，这常常令人困惑且容易出错。SVG 规范区分了元素[属性](https://oreil.ly/K0enr)和特性，前者更可能出现在有效的 CSS 样式中。你可以使用 Chrome 的 Elements 标签页及其自动完成功能来研究有效的 CSS 属性。同时，也要准备好应对一些意外情况。例如，SVG 文本的颜色由`fill`属性设置，而不是`color`属性。

对于`fill`和`stroke`，你可以使用多种颜色约定：

*   命名的 HTML 颜色，例如 lightblue

*   使用 HTML 十六进制代码（#RRGGBB）；例如，白色是#FFFFFF

*   RGB 值；例如，红色 = rgb(255, 0, 0)

*   RGBA 值，其中 A 是 alpha 通道（0–1）；例如，半透明蓝色是 rgba(0, 0, 255, 0.5)

除了使用 RGBA 调整颜色的 alpha 通道外，你还可以使用 SVG 元素的`opacity`属性来使其淡入淡出。不透明度在 D3 动画中经常使用。

默认情况下，描边宽度以像素为单位测量，但也可以使用点。

## 线条、矩形和多边形

我们将在图表中添加更多元素以生成图 4-13。

![dpj2 0413](img/dpj2_0413.png)

###### 图 4-13\. 向我们的示例图表添加一些元素

首先，我们将使用`<line>`标签向图表添加几条简单的轴线。线条位置由起始坐标（x1, y1）和结束坐标（x2, y2）定义：

```
<svg>
  <line x1="20" y1="20" x2="20" y2="130"></line>
  <line x1="20" y1="130" x2="280" y2="130"></line>
</svg>
```

我们还将使用 SVG 矩形在右上角添加一个虚拟图例框。矩形由相对于其父容器的*x*和*y*坐标以及宽度和高度定义：

```
<svg>
  <rect x="240" y="5" width="55" height="30"></rect>
</svg>
```

你可以使用`<polygon>`标签创建不规则多边形，它接受一个坐标对列表。让我们在图表的右下角创建一个三角形标记：

```
<svg>
  <polygon points="210,100, 230,100, 220,80"></polygon>
</svg>
```

我们将用一点 CSS 来设置这些元素的样式：

```
#chart circle {fill: lightblue}
#chart line {stroke: #555555; stroke-width: 2}
#chart rect {stroke: red; fill: white}
#chart polygon {fill: green}
```

现在我们已经放置了一些图形基元，让我们看看如何向示例图表添加一些文本。

## 文本

SVG 相对于光栅化`canvas`上下文的一个关键优势在于它处理文本的方式。基于矢量的文本往往比像素化的文本看起来清晰得多，并且也能受益于平滑缩放。你也可以像任何其他 SVG 元素一样调整描边和填充属性。

让我们向示例图表添加一些文本：一个标题和一个带标签的 y 轴（参见图 4-14）。

![dpj2 0414](img/dpj2_0414.png)

###### 图 4-14\. 一些 SVG 文本

我们使用*x*和*y*坐标放置文本。一个重要的属性是`text-anchor`，它规定了文本相对于其 x 位置的放置位置。选项有`start`、`middle`和`end`；`start`是默认值。

我们可以使用`text-anchor`属性来居中我们的图表标题。我们将*x*坐标设置为图表宽度的一半，然后将`text-anchor`设置为`middle`：

```
<svg>
  <text id="title" text-anchor="middle" x="150" y="20">
    A Dummy Chart
  </text>
</svg>
```

与所有 SVG 基元一样，我们可以对文本应用缩放和旋转变换。为了标记我们的 y 轴，我们需要将文本旋转到垂直方向（示例 4-4）。按照惯例，旋转是按度数顺时针进行的，因此我们需要逆时针旋转-90 度。默认情况下，旋转是围绕元素容器（`<svg>`或分组`<g>`）的(0,0)点进行的。我们希望围绕文本自身的位置旋转它，因此首先使用`rotate`函数的额外参数来平移旋转点。我们还需要首先将`text-anchor`设置为`y axis label`字符串的末尾，以便围绕其端点旋转。

##### 示例 4-4\. 旋转文本

```
<svg>
  <text x="20" y="20" transform="rotate(-90,20,20)"
      text-anchor="end" dy="0.71em">y axis label</text>
</svg>
```

在示例 4-4 中，我们利用了文本的`dy`属性，它与`dx`一起可用于对文本位置进行微调。在本例中，我们希望将其降低，以便在逆时针旋转时，它将位于 y 轴的右侧。

SVG 文本元素也可以用 CSS 设置样式。这里我们使用`title` ID 将图表的`font-family`设置为`sans-serif`，将`font-size`设置为`16px`，并使其稍大一些：



# 路径

路径是 SVG 中最复杂也最强大的元素，它能够创建多线段、多曲线的组件路径，这些路径可以闭合和填充，从而创造出几乎任何你想要的形状。一个简单的例子是为我们的示例图表添加一条小折线，生成图 4-15。

![dpj2 0415](img/dpj2_0415.png)

###### 图 4-15. 从图表轴延伸出的红色线条路径

图 4-15 中的红色路径由以下 SVG 代码生成：

```xml
<svg>
  <path d="M20 130L60 70L110 100L160 45"></path>
</svg>
```

`path`的`d`属性指定了绘制红色线条所需的一系列操作。让我们分解一下：

*   "M20 130"：移动到坐标(20, 130)

*   "L60 70"：绘制一条直线到(60, 70)

*   "L110 100"：绘制一条直线到(110, 100)

*   "L160 45"：绘制一条直线到(160, 45)

你可以将`d`想象成给画笔的一系列指令，让笔移动到某个点，其中`M`表示将笔从画布上抬起。

需要一些 CSS 样式。注意`fill`被设置为`none`；否则，为了创建填充区域，路径会被闭合，从终点到起点画一条线，并且任何封闭区域都会用默认的黑色填充：

```css
#chart path {stroke: red; fill: none}
```

除了`移动到 'M'`和`直线到 'L'`命令，路径还有许多其他命令用于绘制弧线、贝塞尔曲线等。SVG 弧线和曲线在数据可视化工作中很常用，D3 的许多库都用到了它们。^(15) 图 4-16 展示了一些由以下代码创建的 SVG 椭圆弧：

```xml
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

移动到位置(40, 40)后，绘制一个 x 半径为 30、y 半径为 40、终点为(80, 80)的椭圆弧。

![2](img/#ch04.xhtml_co_webdev_101_CO5-2)

第一个标志(0)设置 x 轴旋转，在此情况下是常规的零值。请参阅[Mozilla 开发者网站](https://oreil.ly/KGCDZ)获取可视化演示。最后两个标志(0, 1)分别是`大弧标志`，指定使用椭圆的哪一段弧，以及`扫描标志`，指定使用由起点和终点定义的两个可能椭圆中的哪一个。

![dpj2 0416](img/dpj2_0416.png)

###### 图 4-16. 一些 SVG 椭圆弧

椭圆弧中使用的关键标志（`大弧标志`和`扫描标志`），像大多数几何概念一样，演示比描述更直观。图 4-17 展示了对于相同的相对起点和终点，改变标志的效果，如下所示：

```xml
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

###### 图 4-17. 改变椭圆弧标志

除了直线和弧线，`path`元素还提供了多种贝塞尔曲线，包括二次、三次以及两者的组合。稍加练习，这些曲线可以创建任何你想要的线条路径。[SitePoint](https://oreil.ly/PRdVF)上有一个很好的讲解，并配有精美的插图。

关于`path`元素及其参数的权威列表，请访问[万维网联盟（W3C）源文档](https://oreil.ly/s7YSY)。如需一个很好的总结，请参阅[Jakob Jenkov 的介绍](https://oreil.ly/fdERF)。

## 缩放与旋转

正如其矢量特性所体现的，所有 SVG 元素都可以通过几何操作进行变换。最常用的是`rotate`（旋转）、`translate`（平移）和`scale`（缩放），但你也可以使用`skewX`和`skewY`进行倾斜，或者使用功能强大的通用`matrix`（矩阵）变换。

让我们用一组相同的矩形来演示最常用的变换。图 4-18 中的变换矩形是通过以下方式实现的：

```xml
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

###### 图 4-18. 一些 SVG 变换：`rotate(45)`、`scale(0.5)`、`scale(0.5)`，然后`rotate(45)`

### 注意

应用变换的顺序很重要。顺时针旋转 45 度后沿 x 轴平移，元素会向东南方向移动；而反向操作则会先向左移动，然后旋转。

## 使用分组

在构建可视化时，将视觉元素分组通常很有帮助。几个特别的用途是：

*   当你需要局部坐标系时（例如，如果你有一个文本标签对应一个图标，并且你想指定它相对于图标的位置，而不是整个`<svg>`画布）。

*   如果你想对视觉元素的子集应用缩放和/或旋转变换。

SVG 为此提供了一个分组`<g>`标签，你可以将其视为`<svg>`画布内的一个迷你画布。分组可以包含分组，从而实现非常灵活的几何映射。^(16)

示例 4-5 将形状分组在画布中心，生成图 4-19。注意`circle`、`rect`和`path`元素的位置是相对于平移后的分组的。

##### 示例 4-5. 对 SVG 形状进行分组

```xml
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

###### 图 4-19. 使用 SVG `<g>`标签对形状进行分组

如果我们现在对分组应用变换，其中的所有形状都会受到影响。图 4-20 展示了将图 4-19 缩放 0.75 倍然后旋转 90 度的结果，我们通过调整`transform`属性来实现，如下所示：

```xml
<svg id="chart" width="300" height="150">
  <g id="shapes",
     transform = "translate(150,75),scale(0.5),rotate(90)">
     ...
</svg>
```

![dpj2 0420](img/dpj2_0420.png)

###### 图 4-20. 变换 SVG 分组

## 分层与透明度

SVG 元素添加到 DOM 树的顺序很重要，后添加的元素会优先显示，覆盖在其他元素之上。例如，在图 4-19 中，三角形路径遮挡了红色圆形和蓝色矩形，而它又被黄色圆形所遮挡。

操作 DOM 顺序是 JavaScript 数据可视化（例如 D3 的`insert`方法允许你将一个 SVG 元素放置在现有元素之前）的重要组成部分。

元素的透明度可以使用`rgba(R,G,B,A)`颜色的 alpha 通道或更方便的`opacity`属性来控制。两者都可以通过 CSS 设置。对于叠加的元素，透明度是累积的，如图 4-21 中的彩色三角形所示，该图由以下 SVG 生成：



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

此处演示的 SVG 元素是在 HTML 中手工编码的，但在数据可视化工作中，它们几乎总是通过编程方式添加的。因此，基本的 D3 工作流程是向可视化中添加 SVG 元素，并使用数据文件来指定它们的属性和特性。

![dpj2 0421](img/dpj2_0421.png)

###### 图 4-21\. 使用 SVG 操作不透明度

## JavaScript 驱动的 SVG

SVG 图形由 DOM 标签描述这一事实，相较于 `<canvas>` 这样的黑盒，具有诸多优势。例如，它允许非程序员创建或调整图形，并且对调试非常有利。

在 Web 数据可视化中，几乎所有的 SVG 元素都将通过 JavaScript 创建，通常是借助 D3 这样的库。你可以使用浏览器的“元素”选项卡（参见 “Chrome 开发者工具”）来检查此脚本的结果，这是优化和调试工作（例如，解决恼人的视觉故障）的绝佳方式。

作为后续内容的一个小预览，让我们使用 D3 在 SVG 画布上散布几个红色圆圈。画布和圆圈的尺寸包含在一个传递给 `chartCircles` 函数的 `data` 对象中。

我们为 `<svg>` 元素使用一个简单的 HTML 占位符：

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

有了我们的占位符 SVG `chart` 元素，*script.js* 文件中的一小段 D3 代码被用来将一些数据转换为散布的圆圈（参见 图 4-22）：

```
// script.js

var chartCircles = function(data) {

    var chart = d3.select('#chart');
    // 根据数据设置图表的高度和宽度
    chart.attr('height', data.height).attr('width', data.width);
    // 使用数据创建一些圆圈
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

这是现代的、基于箭头的匿名函数简写形式，等同于上一行的长形式。D3 大量使用这种语法来访问绑定数据对象的属性，因此这种新语法是一个巨大的进步。

![dpj2 0422](img/dpj2_0422.png)

###### 图 4-22\. D3 生成的圆圈

我们将在 第 17 章 中详细了解 D3 如何施展其魔力。现在，让我们总结一下本章所学的内容。

# 总结

本章为初露头角的数据可视化者提供了一套基本的现代 Web 开发技能。它展示了网页的各种元素（HTML、CSS 样式表、JavaScript 和媒体文件）如何通过 HTTP 传输，并在被浏览器接收后组合成用户看到的网页。我们了解了如何使用 `div` 和 `p` 等 HTML 标签来描述内容块，然后使用 CSS 进行样式设置和定位。我们还介绍了 Chrome 的“元素”和“源代码”选项卡，它们是关键的浏览器开发工具。最后，我们对 SVG 进行了简要介绍，这是大多数现代 Web 数据可视化的表达语言。当我们的工具链扩展到 D3 可视化时，这些技能将得到延伸，并且新的技能将在上下文中被引入。

^(1) 目前有一些有趣的、正在引起热议的完整框架替代方案，例如 [Alpine.js 和 htmx](https://oreil.ly/daXEB)，它们与 Django 和 [Flask](https://oreil.ly/3zlEU) 等 Python Web 服务器配合得很好。

^(2) 我承受了这些伤疤，这样你就不用了。

^(3) 你可以使用 `style` 属性在 HTML 标签中编写样式，但这通常是不好的做法。最好使用在 CSS 中定义的类和 ID。

^(4) 如 [Mike Bostock 所演示](https://oreil.ly/MgWtS)，并感谢 Paul Irish。

^(5) OpenGL（开放图形语言）及其 Web 对应物 WebGL 是用于渲染 2D 和 3D 矢量图形的跨平台 API（详情请参阅 [维基百科页面](https://oreil.ly/eytfV)）。

^(6) 这与以编程方式设置样式不同，后者是一种极其强大的技术，允许样式适应用户交互。

^(7) 这通常被认为是不好的做法，通常表明 CSS 结构不佳。请极其谨慎地使用，因为它可能会给代码开发人员带来极大的困难。

^(8) Douglas Crockford 在他著名的简短著作 *JavaScript: The Good Parts*（O’Reilly）中对此进行了简洁的讨论。

^(9) 在尝试让可缩放矢量图形（SVG）工作时，能够操作属性特别有用。

^(10) 日志记录是跟踪数据在应用中流动的好方法。我建议你在这里采用一致的方法。

^(11) 这是 [一个展示该问题多种多样解决方案的帖子](https://oreil.ly/casbD)，其中没有一个可以被称为优雅。

^(12) 使用 `canvas` 图形上下文时，你通常必须自己设计事件处理。

^(13) 这个数字会随时间和相关浏览器而变化，但作为一个粗略的经验法则，SVG 通常在几千个元素时开始吃力。

^(14) 你应该能够使用浏览器的开发工具来实时查看标签属性的更新。

^(15) [Mike Bostock 的弦图](https://oreil.ly/ujCxf) 是一个很好的例子，并使用了 D3 的 `chord` 函数。

^(16) 例如，一个身体组可以包含一个手臂组，手臂组可以包含一个手组，手组可以包含手指元素。

# 第二部分. 获取你的数据

在本书的这一部分，我们开始沿着数据可视化工具链（参见 图 II-1）进行探索，首先用几章的篇幅介绍如何在数据未提供给你的情况下获取数据。

在 第 5 章 中，我们了解如何从网络上获取数据，使用 Python 的 Requests 库抓取基于 Web 的文件并消费 RESTful API。我们还了解了如何使用几个封装了更复杂 Web API 的 Python 库，即 Twitter（使用 Python 的 Tweepy）和 Google Docs。本章以使用 Beautiful Soup 库进行轻量级 [网络抓取](https://oreil.ly/fjBEA) 的示例结束。

在 第 6 章 中，我们使用 Scrapy，Python 的工业级网络抓取器，来获取我们将用于 Web 可视化的诺贝尔奖数据集。有了这个*脏*数据集在手，我们已准备好进入本书的下一部分，第三部分。

![dpj2 p223](img/dpj2_p223.png)

###### 图 II-1\. 我们的数据可视化工具链：获取数据

### 提示

你可以在 [本书的 GitHub 仓库](https://github.com/Kyrand/dataviz-with-python-and-js-ed-2) 中找到本书这一部分的代码。



# 第 5 章 使用 Python 从网络获取数据

数据可视化工程师技能组合的一个基本部分是获取尽可能干净的正确数据集。有时你会得到一个整洁、干净的数据集进行分析，但更多时候，你的任务是寻找数据和/或清理提供的数据。

而如今，获取数据往往涉及从网络上获取。有多种方法可以实现这一点，Python 提供了一些优秀的库，使数据抓取变得轻松。

从网络获取数据的主要方式有：

*   通过 HTTP 获取识别数据格式（如 JSON 或 CSV）的原始数据文件。

*   使用专用 API 获取数据。

*   通过 HTTP 获取网页并在本地解析所需数据来抓取数据。

本章将依次介绍这些方法，但首先让我们熟悉一下目前最好的 Python HTTP 库：Requests。

## 使用 Requests 库获取网络数据

正如我们在第 4 章中看到的，网络浏览器用来构建网页的文件是通过超文本传输协议（HTTP）进行通信的，该协议最初由[蒂姆·伯纳斯-李](https://oreil.ly/uKF5f)开发。获取网络内容以解析数据涉及发出 HTTP 请求。

处理 HTTP 请求是任何通用语言的重要组成部分，但过去用 Python 获取网页是一件相当麻烦的事情。老牌的`urllib2`库并不友好，API 非常笨重。Kenneth Reitz 的[*Requests*](https://oreil.ly/6VkKZ)改变了这一切，使 HTTP 请求变得相对轻松，并迅速成为首选的 Python HTTP 库。

`Requests`不是 Python 标准库的一部分^(1)，但它是[Anaconda 包](https://oreil.ly/LD0ee)的一部分（参见第 1 章）。如果你不使用 Anaconda，以下`pip`命令应该可以完成安装：

```
$ pip install requests
Downloading/unpacking requests
...
Cleaning up...
```

如果你使用的是 2.7.9 之前的 Python 版本（我强烈建议尽可能使用 Python 3+），那么使用`Requests`可能会产生一些[安全套接层（SSL）警告](https://oreil.ly/8D08s)。升级到更新的 SSL 库应该可以解决这个问题：^(2)

```
$ pip install --upgrade ndg-httpsclient
```

现在你已经安装了`Requests`，就可以执行本章开头提到的第一个任务，从网络上抓取一些原始数据文件了。

## 使用 Requests 获取数据文件

Python 解释器会话是测试`Requests`功能的好方法，所以找一个友好的本地命令行，启动 IPython，并导入`requests`：

```
$ ipython
Python 3.8.9 (default, Apr  3 2021, 01:02:10)
...

In [1]: import requests
```

为了演示，让我们使用该库下载一个维基百科页面。我们使用`Requests`库的`get`方法获取页面，并按照惯例将结果赋值给一个`response`对象：

```
response = requests.get(\
"https://en.wikipedia.org/wiki/Nobel_Prize")
```

让我们使用 Python 的[`dir`](https://oreil.ly/CrJ8h)方法获取`response`对象的属性列表：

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

正如所有优秀的 Web 开发者所知，200 是表示成功的[HTTP 状态码](https://oreil.ly/ucEoo)。除了 200，最常见的状态码有：

401（未授权）

尝试未经授权的访问

400（错误请求）

尝试错误地访问 Web 服务器

403（禁止）

类似于 401，但没有提供登录机会

404（未找到）

尝试访问不存在的网页

500（内部服务器错误）

通用的、兜底的错误

因此，例如，如果我们在请求中拼写错误，要求查看`SNoble_Prize`页面，我们会得到一个 404（未找到）错误：

```
not_found_response = requests.get(\
"http://en.wikipedia.org/wiki/SNobel_Prize")
not_found_response.status_code
Out: 404
```

对于拼写正确的请求返回的 200 OK 响应，让我们看看返回的一些信息。使用`headers`属性可以快速概览：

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

既然我们知道返回的是文本，我们可以使用响应的`text`属性查看内容：

```
response.text
#Out: u'<!DOCTYPE html>\n<html lang="en"
#dir="ltr" class="client-nojs">\n<head>\n<meta charset="UTF-8"
#/>\n<title>Nobel Prize - Wikipedia, the free
#encyclopedia</title>\n<script>document.documentElement... =
```

这表明我们确实得到了维基百科的 HTML 页面，其中包含一些内联 JavaScript。正如我们将在“抓取数据”中看到的，为了理解这些内容，我们需要一个解析器来读取 HTML 并提供内容块。

现在我们已经从网络上抓取了一个原始页面，让我们看看如何使用`Requests`来消费网络数据 API。

## 使用 Python 消费来自 Web API 的数据

如果你需要的数据文件不在网络上，很可能有一个应用程序编程接口（API）提供你需要的数据。使用它将涉及向相应的服务器发出请求，以固定格式或你可以在请求中指定的格式检索数据。

Web API 最流行的数据格式是 JSON 和 XML，尽管也存在一些晦涩的格式。对于 JavaScript 数据可视化工程师来说，JavaScript 对象表示法（JSON）显然是首选（参见“数据”）。幸运的是，它也开始占据主导地位。

创建 Web API 有不同的方法，几年来，存在于网络上的三种主要 API 类型之间曾有过一场小小的架构之争：

[REST](https://oreil.ly/ujgdJ)

REpresentational State Transfer 的缩写，使用 HTTP 动词（GET、POST 等）和统一资源标识符（URI；例如，*/user/kyran*）的组合来访问、创建和修改数据。

[XML-RPC](https://oreil.ly/ZMQvW)

一种使用 XML 编码和 HTTP 传输的远程过程调用（RPC）协议。

[SOAP](https://oreil.ly/l5LVL)

Simple Object Access Protocol 的缩写，使用 XML 和 HTTP。

这场战斗似乎以[RESTful API](https://oreil.ly/apc1l)的胜利而告终，这是一件非常好的事情。除了 RESTful API 更优雅、更易于使用和实现（参见第 13 章）之外，这里的标准化使得你更有可能识别并快速适应遇到的新 API。理想情况下，你将能够重用现有代码。现在有一个新玩家登场，即[GraphQL](https://oreil.ly/JUGVS)，它自称是更好的 REST，但作为数据可视化工程师，你更有可能消费的是传统的 RESTful API。



大多数对远程数据的访问和操作可以概括为 CRUD（创建、检索、更新、删除）这一缩写，该术语最初用于描述关系型数据库中实现的所有主要功能。HTTP 提供了与 CRUD 对应的`POST`、`GET`、`PUT`和`DELETE`动词，而 REST 抽象正是建立在对这些动词的使用之上，作用于[统一资源标识符（URI）](https://oreil.ly/xmX1k)。

关于什么是、什么不是恰当的 RESTful 接口的讨论可能相当复杂，但本质上，URI（例如`https://example.com/api/items/2`）应包含执行 CRUD 操作所需的所有信息。具体的操作（例如`GET`或`DELETE`）则由 HTTP 动词指定。这排除了像 SOAP 这样的架构，后者将有状态信息放在请求头的元数据中。可以将 URI 想象为数据的虚拟地址，而 CRUD 则是你可以对其执行的所有操作。

作为热衷于获取有趣数据集的数据可视化者，我们在这里是热切的消费者，因此我们选择的 HTTP 动词是`GET`，接下来的示例将重点介绍如何使用各种知名的 Web API 来获取数据。希望其中能显现出一些模式。

尽管无状态 URI 和使用 CRUD 动词这两个约束很好地规范了 RESTful API 的形式，但主题上仍然存在许多变体。

## 使用 Requests 消费 RESTful Web API

`Requests`围绕主要的 HTTP 请求动词提供了相当多的功能。要获得良好的概述，请参阅[Requests 快速入门](https://oreil.ly/Bp8VG)。为了获取数据，你几乎只会使用`GET`和`POST`，其中`GET`是使用最广泛的动词。`POST`允许你在请求中模拟网页表单，包括登录详情、字段值等。在那些你需要驱动一个包含大量选项选择器的网页表单的场合，`Requests`使得使用`POST`进行自动化变得容易。`GET`涵盖了几乎所有其他情况，包括无处不在的 RESTful API，这些 API 提供了网络上越来越多的格式良好的数据。

让我们看看一个更复杂的`Requests`用法，获取带有参数的 URL。[经济合作与发展组织（OECD）](https://oreil.ly/QAj3A)在其网站上提供了一些[有用的数据集](https://data.oecd.org)。这些数据集主要提供 OECD 成员国的经济指标和统计数据，此类数据可以构成许多有趣可视化的基础。OECD 提供了一些自己的可视化，例如一个[允许你将你的国家与其他 OECD 国家进行比较](https://oreil.ly/aFmUv)的工具。

OECD 的 Web API 在[此文档](https://oreil.ly/f5VDc)中有描述，查询使用数据集名称（`dsname`）和一些点分隔的维度构建，每个维度可以是多个`+`分隔的值。URL 也可以接受以`?`开头、以`&`分隔的标准 HTTP 参数：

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

四个维度：按地点、主题、度量和频率划分。

![3](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO1-3)

从 2009 年第二季度到 2011 年第四季度的数据。

让我们构建一个小型 Python 函数来查询 OECD 的 API（示例 5-1）。

### 示例 5-1. 为 OECD API 创建 URL

```python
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

你不应该在 Python 函数默认值中使用可变值，例如`{}`。有关此陷阱的解释，请参阅[此 Python 指南](https://oreil.ly/Yv6bX)。

![2](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO2-2)

我们首先使用 Python 列表推导式和`join`方法创建一个维度列表，其中成员用加号连接（例如`USA+AUS`，……）。然后再次使用`join`将`dim_str`的成员用点连接起来。

![3](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO2-3)

请注意，`requests`的`get`可以接受一个参数字典作为其第二个参数，用它来构建 URL 查询字符串。

我们可以这样使用此函数，从 2009 年到 2010 年获取美国和澳大利亚的经济数据：

```python
response = make_OECD_request('QNA',
    (('USA', 'AUS'),('GDP', 'B1_GE'),('CUR', 'VOBARSA'), ('Q')),
    {'startTime':'2009-Q1', 'endTime':'2010-Q1'})
```

```
Requesting URL: http://stats.oecd.org/sdmx-json/data/QNA/
    USA+AUS.GDP+B1_GE.CUR+VOBARSA.Q/all
```

现在，要查看数据，我们只需检查响应是否正常，然后查看字典键：

```python
if response.status_code == 200:
   json = response.json()
   json.keys()
Out: [u'header', u'dataSets', u'structure']
```

生成的 JSON 数据采用[SDMX 格式](https://oreil.ly/HeE7G)，旨在促进统计数据的交流。这不是最直观的格式，但数据集的结构往往不尽如人意。好消息是，Python 是整理数据的绝佳语言。对于 Python 的[pandas 库](https://pandas.pydata.org)（参见第 8 章），有[pandaSDMX](https://oreil.ly/2PKxZ)，它目前处理基于 XML 的格式。

OECD API 本质上是 RESTful 的，所有查询都包含在 URL 中，HTTP 动词`GET`指定一个获取操作。如果没有专门的 Python 库可用于使用该 API（例如，用于 Twitter 的 Tweepy），那么你最终可能需要编写类似示例 5-1 的代码。`Requests`是一个非常友好、设计精良的库，几乎可以处理使用 Web API 所需的所有操作。

## 获取诺贝尔数据可视化的国家数据

有一些国家统计数据对于我们将使用工具链构建的诺贝尔奖可视化非常有用。人口规模、三位字母的国际代码（例如 GDR、USA）和地理中心在可视化一个国际奖项及其分布时可能很有用。[REST countries](https://restcountries.com)是一个方便的 RESTful 网络资源，提供各种国际统计数据。让我们用它来获取一些数据。

对 REST countries 的请求采用以下形式：

```
https://restcountries.com/v3.1/<field>/<name>?<params>
```

与 OECD API（参见示例 5-1）一样，我们可以创建一个简单的调用函数，以便轻松访问 API 的数据，如下所示：



```
REST_EU_ROOT_URL = "https://restcountries.com/v3.1"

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

在请求头中指定一个有效的`User-Agent`通常是个好主意。否则，一些网站可能会拒绝该请求。

![2](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO3-2)

在返回响应之前，请确保其 HTTP 状态码为 OK（200）；否则，抛出一个带有有用信息的异常。

有了`REST_country_request`函数，让我们获取一个使用美元作为货币的所有国家列表：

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

REST countries 的完整数据集相当小，因此为了方便，我们将存储一份副本作为 JSON 文件。我们将在后续章节中，在探索性和展示性数据可视化中使用它：

```
import json

country_data = REST_country_request() # all world data

with open('data/world_country_data.json', 'w') as json_file:
    json.dump(country_data, json_file)
```

既然我们已经编写了几个自己的 API 消费者，让我们来看看一些专门的库，它们将一些较大的 Web API 封装成易于使用的形式。

# 使用库访问 Web API

Requests 能够与几乎所有 Web API 进行协商，但随着 API 开始添加身份验证，数据结构变得更加复杂，一个好的包装库可以省去很多麻烦，并减少繁琐的簿记工作。在本节中，我将介绍几个更流行的[包装库](https://oreil.ly/DBrZ8)，让你了解工作流程和一些有用的起点。

## 使用 Google 电子表格

如今，拥有*云端*的实时数据集变得越来越普遍。因此，例如，你可能会发现自己需要可视化一个 Google 电子表格的各个方面，该电子表格是一个小组的共享数据池。我倾向于将这些数据从 Google-plex 中取出，放入 pandas 中开始探索（参见第 11 章），但一个好的库可以让你*就地*访问和调整数据，根据需要处理网络流量。

[*gspread*](https://oreil.ly/DNKYT)是访问 Google 电子表格最著名的 Python 库，使这项工作变得相对轻松。

你需要[OAuth 2.0](https://oreil.ly/z3u6y)凭据才能使用该 API。^(3) 最新的指南可以在[Google 开发者网站](https://oreil.ly/tnO3b)上找到。按照这些说明操作，应该会提供一个包含你私钥的 JSON 文件。

你需要安装*gspread*和最新的*google-auth*客户端库。以下是使用`pip`安装的方法：

```
$ pip install gspread
$ pip install --upgrade google-auth
```

根据你的系统，你可能还需要 pyOpenSSL：

```
$ pip install PyOpenSSL
```

阅读[文档](https://oreil.ly/1xAPm)以获取更多详细信息和故障排除。

### 注意

Google 的 API 假设你试图访问的电子表格由你的 API 账户拥有或共享，而不是你的个人账户。用于共享电子表格的电子邮件地址可在你的[Google 开发者控制台](https://oreil.ly/z5KyM)以及使用 API 所需的 JSON 凭据密钥中找到。它应该类似于*account-1@My Project…​iam.gserviceaccount.com*。

安装了这些库后，你应该只需几行代码就能访问你的任何电子表格。我正在使用[Microbe-scope 电子表格](https://oreil.ly/AAj9X)。示例 5-2 展示了如何加载该电子表格。

##### 示例 5-2\. 打开一个 Google 电子表格

```
import gspread

gc = gspread.service_account(\
                   filename='data/google_credentials.json') 

ss = gc.open("Microbe-scope") 
```

![1](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO4-1)

JSON 凭据文件是 Google 服务提供的文件，通常形式为*My Project-b8ab5e38fd68.json*。

![2](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO4-2)

这里我们通过名称打开电子表格。其他选择是`open_by_url`或`open_by_id`。详情请参阅[`gspread`文档](https://oreil.ly/sa4sa)。

现在我们已经拿到了电子表格，我们可以看到它包含的工作表：

```
ss.worksheets()
Out:
[<Worksheet 'bugs' id:0>,
 <Worksheet 'outrageous facts' id:430583748>,
 <Worksheet 'physicians per 1,000' id:1268911119>,
 <Worksheet 'amends' id:1001992659>]

ws = ss.worksheet('bugs')
```

从电子表格中选择了工作表`bugs`后，`gspread`允许你访问和更改列、行和单元格的值（假设该表不是只读的）。因此，我们可以使用`col_values`命令获取第二列的值：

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

如果你在使用`gspread`访问 Google 电子表格时遇到`BadStatusLine`错误，这可能是因为会话已过期。重新打开电子表格应该可以恢复正常。这个[未解决的`gspread`问题](https://oreil.ly/xTGg9)提供了更多信息。

虽然你可以使用*gspread*的 API 直接绘图，使用像 Matplotlib 这样的绘图库，但我更喜欢将整个工作表发送到 pandas，Python 强大的程序化电子表格。这可以通过`gspread`的`get_all_records`轻松实现，它返回一个项目字典列表。这个列表可以直接用于初始化 pandas DataFrame（参见“DataFrame”）：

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

在第 11 章中，我们将看到如何交互式地探索 DataFrame 的数据。

## 使用 Tweepy 访问 Twitter API

社交媒体的兴起产生了大量数据，以及对可视化其中包含的社交网络、热门标签和媒体风暴的兴趣。Twitter 的广播网络可能是酷炫数据可视化最丰富的来源，其 API 提供了按用户、标签、日期等过滤的推文。^(4)



Python 的 Tweepy 是一个易于使用的 Twitter 库，它提供了许多有用的功能，例如用于流式传输实时 Twitter 更新的 `StreamListener` 类。要开始使用它，你需要一个 Twitter 访问令牌，你可以按照 [Twitter 文档](https://oreil.ly/ZkWNf) 中的说明创建你的 Twitter 应用程序来获取。创建此应用程序后，你可以通过点击 [你的 Twitter 应用页面](https://apps.twitter.com) 上的链接来获取应用的密钥和访问令牌。

Tweepy 通常需要此处显示的四个授权元素：

```
# The user credential variables to access Twitter API
access_token = "2677230157-Ze3bWuBAw4kwoj4via2dEntU86...TD7z"
access_token_secret = "DxwKAvVzMFLq7WnQGnty49jgJ39Acu...paR8ZH"
consumer_key = "pIorGFGQHShuYQtIxzYWk1jMD"
consumer_secret = "yLc4Hw82G0Zn4vTi4q8pSBcNyHkn35BfIe...oVa4P7R"
```

定义了这些之后，访问推文就再简单不过了。这里我们使用令牌和密钥创建一个 OAuth `auth` 对象，并用它来启动一个 API 会话。然后我们可以从我们的时间线获取最新的推文：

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

Tweepy 的 `API` 类提供了许多便捷方法，你可以在 [Tweepy 文档](https://oreil.ly/2FTRw) 中查看。一种常见的可视化是使用网络图来展示 Twitter 子群体中朋友和关注者的模式。Tweepy 方法 `followers_ids`（获取所有关注者）和 `friends_ids`（获取所有被关注者）可用于构建这样的网络：

```
my_follower_ids = api.get_follower_ids() 

followers_tree = {'followers': []}
for id in my_follower_ids:
    # get the followers of your followers
    try:
         follower_ids = api.get_follower_ids(user_id=id) 
    except tweepy.errors.Unauthorized:
         print("Unauthorized to access user %d's followers"\
               %(id))

    followers_tree['followers'].append(\
        {'id': id, 'follower_ids': follower_ids})
```

![1](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO5-1)

获取你的关注者 ID 列表（例如 `[1191701545, 1554134420, …​]`）。

![2](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO5-2)

`follower_ids` 的第一个参数可以是用户 ID 或屏幕名称。

请注意，如果你尝试为任何拥有超过一百个关注者的人构建网络，你可能会遇到速率限制错误（有关解释，请参阅 [这个 Stack Overflow 帖子](https://oreil.ly/1KDH2)）。为了克服这个问题，你需要实现一些基本的速率限制，将你的请求次数减少到每 15 分钟 180 次。或者，你可以向 Twitter 付费购买高级账户。

通过映射关注者的关注者，你可以创建一个连接网络，这可能会揭示围绕特定个人或主题聚集的群体和子群体的一些有趣信息。在 [Gabe Sawhney 的博客](https://oreil.ly/sWH99) 上有一个很好的此类 Twitter 分析示例。

Tweepy 最酷的功能之一是它的 `StreamListener` 类，它使得收集和处理经过过滤的实时推文变得容易。Twitter 流的实时更新已被许多令人难忘的可视化所使用（参见 [FlowingData](https://oreil.ly/mNOYX) 和 [DensityDesign](https://oreil.ly/ZpmLq) 的这些示例以获取一些灵感）。让我们设置一个小的流来记录提及 Python、JavaScript 和 dataviz 的推文。我们这里只是将结果打印到屏幕上（在 `on_data` 中），但通常你会将它们缓存到文件或数据库中（或者使用 SQLite 同时做这两件事）：

```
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

现在我们已经体验了在寻找有趣数据时可能遇到的 API 类型，让我们来看看主要的技术，如果你像通常情况一样，没有人以整洁、用户友好的形式提供你想要的数据：使用 Python 抓取数据。

# 抓取数据

抓取是用于从网络上获取那些并非设计为可程序化消费的数据的实践的主要隐喻。这是一个相当好的隐喻，因为抓取通常在于在移除太多和太少之间取得平衡。创建从网页中尽可能干净地提取正确数据的程序是一项工艺技能，而且通常相当混乱。但回报是获得通常无法以任何其他方式获取的可可视化数据。以正确的方式处理，抓取甚至可以带来内在的满足感。

## 为什么我们需要抓取

在一个理想的虚拟世界中，在线数据将被组织在图书馆中，所有内容都通过一个复杂的杜威十进制系统为网页编目。对于热衷的数据猎手来说，不幸的是，网络是有机增长的，通常不受为新兴数据可视化者提供轻松数据访问的考虑所约束。因此，实际上，网络就像一个巨大的数据堆，其中一些是干净且可用的（值得庆幸的是，这个比例正在增加），但大部分是格式不良且为人类消费而设计的。而人类能够解析那种混乱、格式不良的数据，而我们相对笨拙的计算机对此有问题。^(5)

抓取是关于设计选择模式，以获取我们想要的数据并留下其余部分。如果我们幸运的话，包含数据的网页会有有用的指针，比如命名的表格、特定的标识符而不是通用的类等等。如果我们不走运，那么这些指针就会缺失，我们将不得不求助于使用其他模式，或者在最坏的情况下，使用序数说明符，比如 *主 div 中的第三个表格*。这些显然相当脆弱，如果有人在第三个表格上方添加一个表格，它们就会失效。

在本节中，我们将处理一个小的抓取任务，以获取相同的诺贝尔奖获得者数据。我们将使用 Python 最优秀的 Beautiful Soup 进行这次轻量级的抓取尝试，将 Scrapy 这个重型武器留到下一章。

### 注意

数据和图像在网页上并不意味着它们可以自由使用。对于我们的抓取示例，我们将使用维基百科，它允许在 [知识共享许可](https://oreil.ly/jBTaC) 下完全重用。确保你抓取的任何内容都是可用的是个好主意，如果有疑问，请联系网站维护者。你可能至少需要引用原始作者。

## Beautiful Soup 和 lxml



Python 的关键轻量级抓取工具是 Beautiful Soup 和 lxml。它们的主要选择语法不同，但令人困惑的是，每个都可以使用另一个的解析器。共识似乎是 lxml 的解析器要快得多，但在处理格式错误的 HTML 时，Beautiful Soup 的可能更健壮。就个人而言，我发现 lxml 已经足够健壮，并且它的语法基于 [xpaths](https://oreil.ly/A43cY)，更强大且通常更直观。我认为对于来自 Web 开发、熟悉 CSS 和 jQuery 的人来说，基于 CSS 选择器的选择要自然得多。根据你的系统，lxml 通常是 Beautiful Soup 的默认解析器。我们将在以下部分中使用它。

Beautiful Soup 是 Anaconda 包的一部分（参见第 1 章），并且可以使用 `pip` 轻松安装：

```
$ pip install beautifulsoup4
$ pip install lxml
```

## 第一次抓取尝试

有了 Requests 和 Beautiful Soup，让我们给自己一个小任务，获取所有诺贝尔奖获得者的姓名、年份、类别和国籍。我们将从[维基百科诺贝尔奖主页](https://oreil.ly/cSFFW)开始。向下滚动会显示一个按年份和类别列出所有获奖者的表格，这很好地满足了我们的最低数据要求。

某种 HTML 浏览器对于网页抓取几乎是必须的，而我所知道的最好的浏览器是 Chrome 的 Web 开发者 Elements 标签页（参见 "Elements 标签页"）。图 5-1 展示了查询网页结构所涉及的关键元素。我们需要知道如何选择感兴趣的数据，在本例中是维基百科表格，同时避免页面上的其他元素。制作良好的选择器模式是有效抓取的关键，使用元素检查器高亮显示 DOM 元素可以为我们提供 CSS 模式，并且通过右键单击，还可以提供 xpath。后者是 DOM 元素选择的一种特别强大的语法，也是我们工业级抓取解决方案 Scrapy 的基础。

![dpj2 0501](img/dpj2_0501.png)

###### 图 5-1。维基百科的诺贝尔奖主页：A 和 B 显示了 wikitable 的 CSS 选择器。右键单击并选择 C（Copy XPath）给出了表格的 xpath（`//*[@id="mw-content-text"]/table[1]`）。D 显示了由 jQuery 生成的 `thead` 标签。

# 获取 Soup

在抓取感兴趣的网页之前，你需要做的第一件事是用 Beautiful Soup 解析它，将 HTML 转换为标签树层次结构或 soup：

```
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
    # Return the content of the response parsed by Beautiful Soup
    return BeautifulSoup(response.content, "lxml") 
```

![1](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO6-1)

第二个参数指定了我们要使用的解析器，即 lxml 的。

有了我们的 soup，让我们看看如何找到目标标签。

# 选择标签

Beautiful Soup 提供了几种从解析后的 soup 中选择标签的方法，其细微差别可能会令人困惑。在演示选择方法之前，让我们先获取诺贝尔奖页面的 soup：

```
soup = get_Nobel_soup()
```

我们的目标表格（参见图 5-1）有两个定义类：`wikitable` 和 `sortable`（页面上有一些不可排序的表格）。我们可以使用 Beautiful Soup 的 `find` 方法来查找具有这些类的第一个 table 标签。`find` 接受标签名称作为第一个参数，一个包含 class、ID 和其他标识符的字典作为第二个参数：

```
In[3]: soup.find('table', {'class':'wikitable sortable'})
Out[3]:
<table class="wikitable sortable">
<tr>
<th>Year</th>
...
```

虽然我们已经通过类成功找到了表格，但这种方法不是很健壮。让我们看看当我们更改 CSS 类的顺序时会发生什么：

```
In[4]: soup.find('table', {'class':'sortable wikitable'})
# nothing returned
```

所以 `find` 关心类的顺序，使用类字符串来查找标签。如果类以不同的顺序指定——这在 HTML 编辑过程中很可能发生，那么 `find` 就会失败。这种脆弱性使得很难推荐 Beautiful Soup 选择器，例如 `find` 和 `find_all`。在进行快速黑客攻击时，我发现 lxml 的 [CSS 选择器](https://lxml.de/cssselect.xhtml)更容易且更直观。

使用 soup 的 `select` 方法（如果你在创建时指定了 lxml 解析器，则可用），你可以使用其 CSS 类、ID 等来指定 HTML 元素。此 CSS 选择器被转换为 lxml 内部使用的 xpath 语法。^(6)

要获取我们的 wikitable，我们只需在 soup 中选择一个 table，使用点表示法来指示其类：

```
In[5]: soup.select('table.sortable.wikitable')
Out[5]:
[<table class="wikitable sortable">
 <tr>
 <th>Year</th>
 ...
]
```

请注意，`select` 返回一个结果数组，找到 soup 中所有匹配的标签。如果你只选择一个 HTML 元素，lxml 提供了 `select_one` 便捷方法。让我们获取我们的诺贝尔表格并查看它有哪些表头：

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

作为 `select` 的简写，你可以直接在 soup 上调用标签；所以这两者是等效的：

```
table.select('th')
table('th')
```

使用 lxml 的解析器，Beautiful Soup 提供了许多不同的过滤器来查找标签，包括我们刚刚使用的简单字符串名称、按[正则表达式](https://oreil.ly/GeU8Q)搜索、使用标签名称列表等等。有关更多详细信息，请参阅此[综合列表](https://oreil.ly/iBQwc)。

除了 lxml 的 `select` 和 `select_one` 之外，BeautifulSoup 还有 10 个便捷方法用于搜索解析树。这些本质上是 `find` 和 `find_all` 的变体，指定了它们搜索树的哪些部分。例如，`find_parent` 和 `find_parents` 不是向下查找后代，而是查找被搜索标签的父标签。所有 10 个方法都可在 Beautiful Soup [官方文档](https://oreil.ly/oPrQl)中找到。

现在我们知道如何选择维基百科表格，并且掌握了 lxml 的选择方法，让我们看看如何制作一些选择模式来获取我们想要的数据。

## 制作选择模式

成功选择数据表后，我们现在希望制作一些选择模式来抓取所需的数据。使用 HTML 浏览器，你可以看到单个获奖者包含在 `<td>` 单元格中，其中有一个指向维基百科个人简介页面的 href `<a>` 链接（在个人情况下）。这是一个典型的目标行，具有我们可以用作目标以获取 `<td>` 单元格中数据的 CSS 类：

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

如果我们遍历这些数据单元格，跟踪它们的行（年份）和列（类别），那么我们应该能够创建一个包含我们指定的所有数据（除了国籍）的获奖者列表。



以下`get_column_titles`函数用于从表格中抓取诺贝尔奖类别列标题，忽略第一列“年份”。维基百科表格的标题单元格通常包含一个带链接的`'a'`标签；所有诺贝尔奖类别都符合这一模式，链接指向各自的维基百科页面。如果标题不可点击，我们则存储其文本和空的 href 值：

```python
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

我们遍历表头，忽略第一列“年份”（`[1:]`）。这将选择图 5-2 中所示的列标题。

![dpj2 0502](img/dpj2_0502.png)

###### 图 5-2. 维基百科的诺贝尔奖获奖者表格

让我们确认`get_column_titles`是否返回了我们想要的内容：

```python
get_column_titles(table)
Out:
[{'name': 'Physics', \
  'href': '/wiki/List_of_Nobel_laureates_in_Physics'},
 {'name': 'Chemistry',\
  'href': '/wiki/List_of_Nobel_laureates_in_Chemistry'},...
]
```

```python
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

查找图 5-2 中所示的`<td>`数据单元格。

遍历年份行时，我们取第一列“年份”，然后遍历剩余列，使用`enumerate`来跟踪索引，该索引将映射到类别列名。我们知道所有获奖者姓名都包含在`<a>`标签中，但偶尔会有以`#endnote`开头的额外`<a>`标签，我们对此进行过滤。最后，我们将年份、类别、姓名和链接字典追加到数据数组中。请注意，获奖者选择器有一个`attrs`字典，其中包含`<a>`标签的 href 等信息。

让我们确认`get_Nobel_winners`返回的是诺贝尔奖获奖者字典列表：

```python
get_Nobel_winners(table)
```

```python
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

现在我们有了完整的诺贝尔奖获奖者列表及其维基百科页面链接，我们可以利用这些链接从个人传记中抓取数据。这将涉及大量的请求，而且我们确实不想重复执行多次。明智且尊重的做法^(7)是缓存我们抓取的数据，这样我们就可以尝试各种抓取实验，而无需返回维基百科。

## 缓存网页

在 Python 中快速编写一个缓存器很容易，但通常更简单的做法是找到别人编写的、并慷慨捐赠给开源社区的更好解决方案。Requests 有一个很好的插件叫做`requests-cache`，只需几行配置，就能满足你所有的基本缓存需求。

首先，我们使用`pip`安装该插件：

```bash
$ pip install --upgrade requests-cache
```

`requests-cache`使用[猴子补丁](https://oreil.ly/8IklZ)在运行时动态替换`requests` API 的部分内容。这意味着它可以透明地工作。你只需安装其缓存，然后像往常一样使用`requests`，所有缓存工作都会被处理。以下是使用`requests-cache`最简单的方式：

```python
import requests
import requests_cache

requests_cache.install_cache()
# use requests as usual...
```

`install_cache`方法有许多有用的选项，包括允许你指定缓存`backend`（`sqlite`、`memory`、`mongdb`或`redis`）或设置缓存的过期时间（`expiry_after`，以秒为单位）。因此，以下代码创建了一个名为`nobel_pages`的缓存，使用`sqlite`后端，页面在两小时（7,200 秒）后过期：

```python
requests_cache.install_cache('nobel_pages',\
                         backend='sqlite', expire_after=7200)
```

`requests-cache`将满足你的大部分缓存需求，并且使用起来再简单不过了。更多详情，请参阅[官方文档](https://oreil.ly/d67bK)，其中还包含一个关于请求节流的小例子，这在进行批量抓取时是一项有用的技术。

## 抓取获奖者的国籍

有了缓存，让我们尝试获取获奖者的国籍，使用前 50 位进行实验。一个小函数`get_winner_nationality()`将使用我们之前存储的获奖者链接来抓取他们的页面，然后使用图 5-3 中所示的信息框来获取`国籍`属性。

![dpj2 0503](img/dpj2_0503.png)

###### 图 5-3. 抓取获奖者的国籍

### 注意

在抓取时，你是在寻找可靠的模式和包含有用数据的重复元素。正如我们将看到的，维基百科上个人的信息框并不是一个可靠的来源，但点击几个随机链接确实会给人这种印象。根据数据集的大小，进行一些实验性的合理性检查是很好的。你可以手动完成，但正如本章开头提到的，这无法扩展或提高你的技能。

示例 5-3 接受我们之前抓取的一个获奖者字典，并返回一个带有`国籍`键（如果找到）的姓名标记字典。让我们在前 50 位获奖者上运行它，看看`国籍`属性缺失的频率。

##### 示例 5-3. 从获奖者的传记页面抓取其国家

```python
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

我们使用 CSS 选择器查找类为`infobox`的表格的所有`<tr>`行。




![2](img/#ch05.xhtml_co_getting_data_off_the_web__span_class__keep_together__with_python__span__CO9-2)

遍历各行以查找 `Nationality` 字段。

示例 5-4 显示，在最初的 50 位获奖者中，有 14 位未能通过我们抓取其国籍的尝试。对于国际法研究所而言，国籍归属可能无关紧要，但西奥多·罗斯福可是地道的美国人。点击几个名字就能发现问题（参见图 5-4）。缺乏标准化的传记格式意味着 `Nationality` 的同义词经常被使用，例如玛丽·居里的 `Citizenship`；有时则完全没有提及，如尼尔斯·芬森；而兰德尔·克雷默的信息框里只有一张照片。我们可以放弃将信息框作为获奖者国籍的可靠来源，但由于它们似乎是唯一的简要数据来源，这让我们又回到了起点。在下一章中，我们将看到一种使用 Scrapy 和不同起始页面的成功方法。

##### 示例 5-4\. 测试抓取的国籍

```
wdata = []
# test first 50 winners
for w in winners[:50]:
    wdata.append(get_winner_nationality(w))
missing_nationality = []
for w in wdata:
    # if missing 'Nationality' add to list
    if not w.get('Nationality'):
        missing_nationality.append(w)
# output list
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

###### 图 5-4\. 没有记录 `nationality` 的获奖者

尽管维基百科在生产环境中相对自由开放，其数据是为人类阅读而设计的，但你可以预料到其严谨性的缺失。许多网站都有类似的陷阱，随着数据集变大，可能需要更多的测试来发现收集模式中的缺陷。

虽然我们的第一个抓取练习为了介绍工具而略显刻意，但我希望它捕捉到了网络抓取那种略显混乱的精神。我们为诺贝尔数据集寻找可靠 `Nationality` 字段的最终失败尝试，本可以通过一些网页浏览和手动检查 HTML 源码来避免。然而，如果数据集显著更大而失败率稍低，那么随着你熟悉抓取模块，编程检测会变得越来越容易，真正开始发挥作用。

这个小抓取测试旨在介绍 Beautiful Soup，并表明收集我们所需的数据需要多一点思考，这在抓取中很常见。在下一章中，我们将请出大杀器 Scrapy，并利用本节所学，收集诺贝尔奖可视化所需的数据。

# 总结

在本章中，我们看到了将数据从网络提取到 Python 容器、数据库或 pandas 数据集中的最常见方式的示例。Python 的 `Requests` 库是 HTTP 协商的真正主力，也是我们数据可视化工具链中的基础工具。对于更简单的 RESTful API，使用 `Requests` 消费数据只需几行 Python 代码。对于更棘手的 API，例如那些可能具有复杂授权的 API，像 Tweepy（用于 Twitter）这样的包装库可以省去很多麻烦。不错的包装库还可以跟踪访问速率，并在必要时限制你的请求。这是一个关键考虑因素，尤其是在有可能将不友好的消费者列入黑名单的情况下。

我们还开始了对数据抓取的初步探索，这通常是在没有 API 且数据是为人类消费时的必要后备方案。在下一章中，我们将使用 Python 的 Scrapy（一个工业级的抓取库）来获取本书可视化所需的所有诺贝尔奖数据。

^(1) 这实际上是开发者的[刻意策略](https://oreil.ly/WOjdB)。

^(2) 存在一些平台依赖性，可能仍会产生错误。如果你仍有问题，这个 [Stack Overflow 帖子](https://oreil.ly/Zm082)是一个很好的起点。

^(3) OAuth1 访问最近已被弃用。

^(4) 免费 API 目前限制为每小时约 [350 次请求](https://oreil.ly/LKzJX)。

^(5) 现代机器学习和人工智能（AI）研究的很大一部分致力于创建能够处理混乱、嘈杂、模糊、非正式数据的计算机软件，但截至本书出版时，据我所知还没有现成的解决方案。

^(6) 这种 CSS 选择语法对于任何使用过 JavaScript 的 [jQuery 库](https://jquery.com)的人来说应该很熟悉，也与 [D3](https://d3js.org) 使用的语法相似。

^(7) 抓取时，你使用的是别人的网络带宽，这最终会花费他们的金钱。尽量限制你的请求数量是良好的礼仪。

# 第 6 章. 使用 Scrapy 进行大规模抓取

随着你的抓取目标变得更加宏大，使用 Beautiful Soup 和 requests 拼凑解决方案可能会变得非常混乱。管理随着请求产生更多请求而抓取的数据变得棘手，如果你的请求是同步发出的，事情会迅速开始变慢。许多你可能没有预料到的问题开始显现。正是在这个时候，你需要转向一个强大、健壮的库来解决所有这些问题以及更多问题。这就是 Scrapy 的用武之地。

Beautiful Soup 是一个非常方便的小工具，用于快速而粗糙的抓取，而 Scrapy 是一个 Python 库，可以轻松地进行大规模数据抓取。它具备你期望的所有功能，如内置缓存（带过期时间）、通过 Python 的 Twisted web 框架进行异步请求、用户代理随机化等等。所有这些强大功能的代价是相当陡峭的学习曲线，本章旨在通过一个简单的例子来平滑它。我认为 Scrapy 是任何数据可视化工具包的强大补充，真正开启了网络数据收集的可能性。

在“抓取数据”中，我们成功抓取了一个包含所有诺贝尔奖获得者姓名、年份和类别的数据集。我们对获奖者的链接传记页面进行了试探性抓取，这表明提取国籍将会很困难。在本章中，我们将对诺贝尔奖数据设定更高的目标，旨在抓取示例 6-1 所示形式的对象。

##### 示例 6-1\. 我们的目标诺贝尔 JSON 对象

```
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

除了这些数据，我们还将抓取获奖者的照片（如果适用）和一些简要的传记数据（参见图 6-1）。我们将使用照片和正文为我们的诺贝尔奖可视化增添一点特色。

![dpj2 0601](img/dpj2_0601.png)

###### 图 6-1\. 获奖者页面的抓取目标

# 设置 Scrapy




Scrapy 应该是 Anaconda 的一个包（参见第 1 章），所以你应该已经安装好了。如果还没有，你可以使用以下 `conda` 命令行进行安装：

```
$ conda install -c https://conda.anaconda.org/anaconda scrapy
```

如果你没有使用 Anaconda，快速执行 `pip` 安装即可完成任务：^(1)

```
$ pip install scrapy
```

安装 Scrapy 后，你应该可以使用 `scrapy` 命令了。与绝大多数 Python 库不同，Scrapy 被设计为在抓取项目的上下文中通过命令行驱动，项目由配置文件、抓取蜘蛛、管道等定义。让我们使用 `startproject` 选项为我们的诺贝尔奖抓取生成一个新项目。这将生成一个项目文件夹，因此请确保从合适的工作目录运行它：

```
$ scrapy startproject nobel_winners
New Scrapy project 'nobel_winners' created in:
    /home/kyran/workspace/.../scrapy/nobel_winners

You can start your first spider with:
    cd nobel_winners
    scrapy genspider example example.com
```

正如 `startproject` 的输出所示，你需要切换到 `nobel_winners` 目录以开始使用 Scrapy。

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

如图所示，项目目录有一个同名的子目录和一个配置文件 `scrapy.cfg`。`nobel_winners` 子目录是一个 Python 模块（包含一个 `__init__.py` 文件），其中包含一些骨架文件和一个 `spiders` 目录，该目录将包含你的抓取器。

# 确定目标

在 "抓取数据" 中，我们尝试从诺贝尔奖得主的传记页面抓取他们的国籍，但发现许多情况下数据缺失或标签不一致（参见第 5 章）。与其间接获取国家数据，不如在维基百科上稍作搜索，就能找到解决方法。有一个[页面](https://oreil.ly/p6pXm)按国家列出了获奖者。获奖者以带标题的有序列表形式呈现（参见图 6-2），而不是表格形式，这使得恢复我们基本的姓名、类别和年份数据变得有些困难。此外，数据组织也不理想（例如，国家标题和获奖者列表没有分成有用的独立块）。正如我们将看到的，几个结构良好的 Scrapy 查询将轻松获取我们需要的数据。

图 6-2 展示了我们第一个蜘蛛的起始页面及其将要定位的关键元素。一个国家名称标题列表（A）后面跟着一个有序列表（B），其中是该国的诺贝尔奖得主公民。

![dpj2 0602](img/dpj2_0602.png)

###### 图 6-2. 抓取维基百科按国籍分类的诺贝尔奖

为了抓取列表数据，我们需要启动 Chrome 浏览器的开发者工具（参见 "Elements 标签页"），并使用 Elements 标签页及其检查器（放大镜）检查目标元素。图 6-3 展示了我们第一个蜘蛛的关键 HTML 目标：包含国家名称的标题（`h2`），后面跟着获奖者（`li`）的有序列表（`ol`）。

![dpj2 0603](img/dpj2_0603.png)

###### 图 6-3. 查找维基列表的 HTML 目标

# 使用 Xpath 定位 HTML

Scrapy 使用 [xpaths](https://oreil.ly/Y67BF) 来定义其 HTML 目标。Xpath 是一种用于描述 X(HT)ML 文档部分的语法，虽然它可能变得相当复杂，但基础知识是直接的，并且通常能解决手头的任务。

你可以通过使用 Chrome 的 Elements 标签页将鼠标悬停在源代码上，然后右键单击并选择 Copy XPath 来获取 HTML 元素的 xpath。例如，对于我们诺贝尔奖维基列表中的国家名称（图 6-3 中的 `h3`），选择阿根廷（第一个国家）的 xpath 会得到以下结果：

```
//*[@id="mw-content-text"]/div[1]/h3[1]
```

我们可以使用以下 xpath 规则来解码它：

`//E`

文档中任何位置的元素 `<E>`（例如，`//img` 获取页面上的所有图像）

`//E[@id="foo"]`

选择 ID 为 `foo` 的元素 `<E>`

`//*[@id="foo"]`

选择任何 ID 为 `foo` 的元素

`//E/F[1]`

元素 `<E>` 的第一个子元素 `<F>`

`//E/*[1]`

元素 `<E>` 的第一个子元素

遵循这些规则表明，我们的阿根廷标题 `//*[@id="mw-content-text"]/div[1]/h3[1]` 是 ID 为 `mw-content-text` 的 DOM 元素的第一个 `div` 的第一个标题（`h2`）子元素。这等同于以下 HTML：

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

正确设置你的 xpath 目标对于良好的抓取至关重要，并且可能涉及一定程度的迭代。Scrapy 通过提供一个命令行 shell 使这个过程变得容易得多，该 shell 接受一个 URL 并创建一个响应上下文，你可以在其中尝试你的 xpath，如下所示：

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

现在我们有了一个基于 IPython 的 shell，具有代码补全和语法高亮功能，可以在其中尝试我们的 xpath 目标。让我们获取维基页面上的所有 `<h3>` 标题：

```
In [1]: h3s = response.xpath('//h3')
```

生成的 `h3s` 是一个 [`SelectorList`](https://oreil.ly/zpbqa)，一个专门的 Python `list` 对象。让我们看看我们有多少个标题：

```
In [2]: len(h3s)
Out[2]: 91
```

我们可以通过在 Scrapy shell 中附加一个点后按 Tab 键来获取第一个 [`Selector` 对象](https://oreil.ly/uBhdU)并查询其方法和属性：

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

这表明我们的国家标题从第一个 `<h3>` 开始，并包含一个类为 `mw-headline` 的 `span`。我们可以使用 `mw-headline` 类的存在作为国家标题的过滤器，并将其内容作为国家标签。让我们尝试一个 xpath，使用选择器的 `text` 方法从 `mw-headline` span 中提取文本。请注意，我们使用 `<h3>` 选择器的 `xpath` 方法，这使得 xpath 查询相对于该元素：



```
In [7]: h3_arg = h3
In [8]: country = h3_arg.xpath(\
                         'span[@class="mw-headline"]/text()')\
.extract()
In [9]: country
Out[9]: ['Argentina']
```

`extract` 方法返回一个可能匹配的列表，在我们的例子中是单个 `'Argentina'` 字符串。通过遍历 `h3s` 列表，我们现在可以获取国家名称。

假设我们有一个国家的 `<h3>` 标题，我们现在需要获取其后的 `<ol>` 有序列表（图 6-2 B）。方便的是，xpath `following-sibling` 选择器可以做到这一点。让我们获取阿根廷标题后的第一个有序列表：

```
In [10]: ol_arg = h3_arg.xpath('following-sibling::ol[1]')
Out[10]: ol_arg
[<Selector xpath='following-sibling::ol[1]' data=u'<ol><li>
<a href="/wiki/C%C3%A9sar_Milst'>]
```

查看 `ol_arg` 的截断数据表明我们已经选择了一个有序列表。请注意，即使只有一个 `Selector`，`xpath` 仍然返回一个 `SelectorList`。为了方便，你通常可以直接选择第一个成员：

```
In [11]: ol_arg = h2_arg.xpath('following-sibling::ol[1]')[0]
```

现在我们已经得到了有序列表，让我们获取其成员 `<li>` 元素的列表（截至 2022 年中）：

```
In [12]: lis_arg = ol_arg.xpath('li')
In [13]: len(lis_arg)
Out[13]: 5
```

让我们使用 `extract` 检查其中一个列表元素。作为第一个测试，我们希望抓取获奖者的姓名并捕获列表元素的文本：

```
In [14]: li = lis_arg[0] # select the first list element
In [15]: li.extract()
Out[15]:
'<li><a href="/wiki/C%C3%A9sar_Milstein"
         title="C\xe9sar Milstein">C\xe9sar Milstein</a>,
         Physiology or Medicine, 1984</li>'
```

提取列表元素显示了一个标准模式：一个指向获奖者维基百科页面的超链接名称，后跟一个逗号分隔的获奖类别和年份。获取获奖者姓名的一种可靠方法是选择列表元素的第一个 `<a>` 标签的文本：

```
In [16]: name = li.xpath('a//text()')[0].extract()
In [17]: name
Out[17]: 'César Milstein'
```

获取列表元素中的所有文本通常很有用，例如，剥离各种 HTML `<a>`、`<span>` 和其他标签。`descendant-or-self` 为我们提供了一种方便的方法，生成后代文本的列表：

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

请注意，`list_text` 的第一个项目是获奖者的姓名，这为我们提供了另一种访问方式，例如，如果它缺少超链接。

现在我们已经确定了抓取目标（诺贝尔奖获得者的姓名和链接文本）的 xpath，让我们将它们整合到我们的第一个 Scrapy 爬虫中。

## 使用相对 Xpath 进行选择

如上所示，Scrapy `xpath` 选择返回选择器列表，这些选择器又有自己的 `xpath` 方法。使用 `xpath` 方法时，明确相对选择和绝对选择很重要。让我们以诺贝尔页面的目录为例来明确区分。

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

我们可以使用对响应的标准 `xpath` 查询来选择诺贝尔维基页面的目录，并获取 ID 为 `toc` 的 `div`：

```
In [21]: toc = response.xpath('//div[@id="toc"]')[0]
```

如果我们想获取所有国家的 `<li>` 列表标签，我们可以对选定的 `toc` div 使用相对 `xpath`。查看 图 6-3 中的 HTML 显示，国家的无序列表 `ul` 是目录顶级列表的第二个列表项的第一个列表成员。可以通过以下等效的 xpath 选择此列表，两者都相对选择当前 `toc` 选择的子项：

```
In [22]: lis = toc.xpath('.//ul/li[2]/ul/li')
In [23]: lis = toc.xpath('ul/li[2]/ul/li')
In [24]: len(lis)
Out[24]: 81 # the number of countries in the table of contents (July 2022)
```

一个常见的错误是在当前选择上使用非相对 `xpath` 选择器，这会从整个文档中选择，在本例中获取所有无序（`<ul>`）`<li>` 标签：

```
In [25]: lis = toc.xpath('//ul/li')
In [26]: len(lis)
OUt[26]: 271
```

在论坛中经常出现因混淆相对和非相对查询而产生的错误，因此最好非常清楚这种区别并注意那些点。

### 提示

为你的目标元素获取正确的 xpath 表达式可能有点棘手，那些困难的边缘情况可能需要复杂的嵌套子句。使用一个编写良好的备忘单在这里会很有帮助，幸运的是有很多好的 xpath 备忘单。一个非常好的选择可以在 [at devhints.io](https://devhints.io/xpath) 找到。

# 第一个 Scrapy 爬虫

掌握了一点 xpath 知识，让我们制作我们的第一个爬虫，旨在获取获奖者的国家和链接文本（图 6-2 A 和 B）。

Scrapy 将其爬虫称为 *spiders*，每个爬虫都是一个 Python 模块，放置在项目的 *spiders* 目录中。我们将我们的第一个爬虫命名为 *nwinner_list_spider.py*：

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

爬虫是 `scrapy.Spider` 类的子类，任何放置在 *spiders* 目录中的爬虫都会被 Scrapy 自动检测，并通过名称对 `scrapy` 命令可访问。

示例 6-2 中显示的基本 Scrapy 爬虫遵循你将在大多数爬虫中使用的模式。首先，你子类化一个 Scrapy `item` 来为你的抓取数据创建字段（示例 6-2 中的 A 部分）。然后你通过子类化 `scrapy.Spider` 创建一个命名的爬虫（示例 6-2 中的 B 部分）。你将在从命令行调用 `scrapy` 时使用爬虫的名称。每个爬虫都有一个 `parse` 方法，该方法处理对包含在 `start_url` 类属性中的起始 URL 列表的 HTTP 请求。在我们的例子中，起始 URL 是按国家划分的诺贝尔奖获得者的维基百科页面。

##### 示例 6-2\. 第一个 Scrapy 爬虫

```
# nwinners_list_spider.py

import scrapy
import re
# A. Define the data to be scraped
class NWinnerItem(scrapy.Item):
    country = scrapy.Field()
    name = scrapy.Field()
    link_text = scrapy.Field()

# B Create a named spider
class NWinnerSpider(scrapy.Spider):
    """ Scrapes the country and link text of the Nobel-winners. """

    name = 'nwinners_list'
    allowed_domains = ['en.wikipedia.org']
    start_urls = [
        "http://en.wikipedia.org ... of_Nobel_laureates_by_country"
    ]
    # C A parse method to deal with the HTTP response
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

获取页面上所有的 `<h3>` 标题，其中大部分将是我们目标国家的标题。



![2](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO1-2)

在可能的情况下，获取 `<h3>` 元素的子元素 `<span>`（其类名为 `mw-headline`）的文本。

![3](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO1-3)

获取国家获奖者列表。

示例 6-2 中的 `parse` 方法接收来自对维基百科诺贝尔奖页面的 HTTP 请求的响应，并生成 Scrapy 项目，这些项目随后被转换为 JSON 对象并追加到输出文件（一个 JSON 对象数组）中。

让我们运行第一个爬虫，以确保我们正确地解析和抓取了诺贝尔奖数据。首先，导航到爬虫项目的 *nobel_winners* 根目录（包含 *scrapy.cfg* 文件）。让我们看看有哪些可用的爬虫：

```
$ scrapy list
nwinners_list
```

正如预期的那样，*spiders* 目录中有一个名为 `nwinners_list` 的爬虫。要启动它进行抓取，我们使用 `crawl` 命令，并将输出定向到 *nwinners.json* 文件。默认情况下，抓取过程会伴随大量的 Python 日志信息：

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

我们从该页面抓取了 1,169 位诺贝尔奖得主。

scrapy `crawl` 的输出显示成功抓取了 1,169 个项目。让我们查看 JSON 输出文件，确保一切按计划进行：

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

如你所见，我们得到了一个 JSON 对象数组，其中包含四个关键字段，且内容正确。

现在我们有了一个能成功抓取页面上所有诺贝尔奖得主列表数据的爬虫，让我们开始对其进行优化，以抓取我们为诺贝尔奖可视化所瞄准的所有数据（参见 [示例 6-1 和 图 6-1）。

首先，让我们将计划抓取的所有数据作为字段添加到我们的 `scrapy.Item` 中：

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

同时，简化代码并使用一个专用函数 `process_winner_li` 来处理获奖者的链接文本也是合理的。我们将向它传递一个链接选择器和国家名称，并返回一个包含抓取数据的字典：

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

`process_winner_li` 方法如 示例 6-3 所示。一个 `wdata` 字典通过使用几个正则表达式来查找获奖年份和类别，填充了从获奖者的 `li` 标签中提取的信息。

##### 示例 6-3. 处理获奖者的列表项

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
    # get the href link-address from the <a> tag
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

要从列表项的 `<a>` 标签（`<li><a href=`*`/wiki…​`*`>[获奖者姓名]</a>…​`）中获取 `href` 属性，我们使用 xpath 属性引用符 `@`。

![2](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO3-2)

这里，我们使用 `re`（Python 的内置正则表达式库）来查找列表项文本中的四位数年份字符串。

![3](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO3-3)

再次使用正则表达式库来查找文本中的诺贝尔奖类别。

![4](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO3-4)

获奖者姓名后的星号用于表示该国家是获奖者获奖时的出生国——而非国籍国（例如，澳大利亚列表中的 `"William Lawrence Bragg*, Physics, 1915"`）。

示例 6-3 返回了维基百科诺贝尔奖按国家分类主页上所有可用的获奖者数据——即姓名、年份、类别、国家（出生国或获奖时的国籍国）以及指向个人获奖者页面的链接。我们将需要使用这最后一条信息来获取这些传记页面，并利用它们来抓取我们剩余的目标数据（参见 示例 6-1 和 图 6-1）。

# 抓取个人传记页面

维基百科诺贝尔奖按国家分类主页为我们提供了大量目标数据，但获奖者的出生日期、死亡日期（如适用）和性别仍有待抓取。希望这些信息（无论是隐含的还是明确的）能在他们的传记页面上找到（对于非组织获奖者）。现在是启动 Chrome 的“元素”选项卡并查看这些页面的好时机，以研究如何提取所需数据。

我们在上一章（第 5 章）中看到，个人页面上的可见信息框并非可靠的信息来源，并且经常完全缺失。直到最近，^(3) 一个隐藏的 `persondata` 表格（参见 图 6-4）可以相当可靠地访问诸如出生地、死亡日期之类的信息。不幸的是，这个便捷的资源已被弃用。^(4) 好消息是，这是改进传记信息分类努力的一部分，通过在 [Wikidata](https://oreil.ly/ICbBi)（维基百科结构化数据的中央存储库）中为其提供专用空间来实现。



![dpj2 0604](img/dpj2_0604.png)

###### 图 6-4. 诺贝尔奖得主隐藏的 `persondata` 表格

使用 Chrome 的 Elements 标签页检查维基百科的传记页面，可以看到一个指向相关 Wikidata 条目的链接（参见图 6-5），该链接会带你到 [*https://www.wikidata.org*](https://www.wikidata.org) 上保存的传记数据。通过跟踪这个链接，我们可以抓取在那里找到的任何内容，我们希望这将是目标数据的大部分——重要的日期和地点（参见示例 6-1）。

![dpj2 0605](img/dpj2_0605.png)

###### 图 6-5. 指向得主 Wikidata 的超链接

跟踪到 Wikidata 的链接会显示一个包含我们正在寻找的数据字段的页面，例如我们获奖者的出生日期。如图 6-6 所示，属性嵌套在计算机生成的 HTML 代码中，带有相关的代码，我们可以用作抓取标识符（例如，出生日期的代码是 `P569`）。

![dpj2 0606](img/dpj2_0606.png)

###### 图 6-6. Wikidata 上的传记属性

如图 6-7 所示，我们实际想要的数据，在本例中是一个日期字符串，包含在 HTML 的进一步嵌套分支中，位于其各自的属性标签内。通过选择 `div` 并右键单击，我们可以存储该元素的 xpath，并用它来告诉 Scrapy 如何获取其包含的数据。

![dpj2 0607](img/dpj2_0607.png)

###### 图 6-7. 获取 Wikidata 属性的 xpath

现在我们已经拥有了查找抓取目标所需的 xpath，让我们把所有内容整合起来，看看 Scrapy 如何链接请求，从而实现复杂的多页面抓取操作。

# 链接请求与生成数据

在本节中，我们将看到如何链接 Scrapy 请求，使我们能够跟踪超链接，并在过程中抓取数据。首先，让我们启用 Scrapy 的页面缓存。在试验 xpath 目标时，我们希望限制对维基百科的调用次数，并且存储我们获取的页面是良好的做法。与一些数据集不同，我们的诺贝尔奖得主每年只变化一次。^(5)

## 缓存页面

正如你可能预料的那样，Scrapy 有一个[复杂的缓存系统](https://oreil.ly/ytYWP)，可以让你对页面缓存进行细粒度控制（例如，允许你在数据库或文件系统存储后端之间进行选择，页面过期前的保留时间等）。它作为[中间件](https://oreil.ly/w8v7c)实现，在我们项目的 `settings.py` 模块中启用。有各种可用选项，但为了我们的诺贝尔奖抓取目的，只需将 `HTTPCACHE_ENABLED` 设置为 `True` 就足够了：

```
# -*- coding: utf-8 -*-

# Scrapy settings for nobel_winners project
#
# This file contains only the most important settings by
# default. All the other settings are documented here:
#
#     http://doc.scrapy.org/en/latest/topics/settings.xhtml
#

BOT_NAME = 'nobel_winners'

SPIDER_MODULES = ['nobel_winners.spiders']
NEWSPIDER_MODULE = 'nobel_winners.spiders'

# Crawl responsibly by identifying yourself
# (and your website) on the user-agent
#USER_AGENT = 'nobel_winners (+http://www.yourdomain.com)'

HTTPCACHE_ENABLED = True
```

查看 Scrapy 中间件的完整范围，请参阅 [Scrapy 文档](https://oreil.ly/9CMc4)。

勾选了缓存选项后，让我们看看如何链接 Scrapy 请求。

## 生成请求

我们现有爬虫的 `parse` 方法遍历诺贝尔奖得主，使用 `process_winner_li` 方法抓取国家、姓名、年份、类别和传记超链接字段。我们现在想使用传记超链接来生成一个 Scrapy 请求，该请求将获取传记页面并将其发送到自定义方法进行抓取。

Scrapy 实现了一种 Python 风格的链接请求模式，使用 Python 的 `yield` 语句创建一个生成器，^(6) 让 Scrapy 能够轻松地处理我们发出的任何额外页面请求。示例 6-4 展示了该模式的实际应用。

##### 示例 6-4. 使用 Scrapy 生成请求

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

向得主的传记页面发出请求，使用从 `process_winner_li` 抓取的链接（`wdata[`*`link`*`]`）。

![2](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO4-2)

设置回调函数来处理响应。

![3](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO4-3)

创建一个 Scrapy `Item` 来保存我们的诺贝尔奖数据，并使用刚刚从 `process_winner_li` 抓取的数据初始化它。这个 `Item` 数据被附加到请求的元数据中，以便任何响应都可以访问它。

![4](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO4-4)

通过生成请求，我们使 `parse` 方法成为一个可消费请求的生成器。

![5](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO4-5)

此方法处理来自我们传记链接请求的回调。为了将抓取的数据添加到我们的 Scrapy `Item` 中，我们首先从 `response` 元数据中检索它。

我们在“抓取个人传记页面”中对维基百科页面的调查表明，我们需要从传记页面中定位得主的 Wikidata 链接，并使用它来生成请求。然后，我们将从响应中抓取日期、地点和性别数据。

示例 6-5 展示了 `parse_bio` 和 `parse_wikidata`，这两个用于抓取我们获奖者传记数据的方法。`parse_bio` 使用抓取的 Wikidata 链接来请求 Wikidata 页面，生成 `request`，就像它在 `parse` 方法中被生成一样。在请求链的末尾，`parse_wikidata` 检索项目并填写从 Wikidata 可用的任何字段，最终将项目生成给 Scrapy。

##### 示例 6-5. 解析获奖者的传记数据



# ...

```python
def parse_bio(self, response):
    item = response.meta['item']
    href = response.xpath("//li[@id='t-wikibase']/a/@href").extract()
    if href:
        url = href[0]
        wiki_code = url.split('/')[-1]
        request = scrapy.Request(href[0], callback=self.parse_wikidata, dont_filter=True)
        request.meta['item'] = item
        yield request

def parse_wikidata(self, response):
    item = response.meta['item']
    property_codes = [
        {'name': 'date_of_birth', 'code': 'P569'},
        {'name': 'date_of_death', 'code': 'P570'},
        {'name': 'place_of_birth', 'code': 'P19', 'link': True},
        {'name': 'place_of_death', 'code': 'P20', 'link': True},
        {'name': 'gender', 'code': 'P21', 'link': True}
    ]

    for prop in property_codes:
        link_html = ''
        if prop.get('link'):
            link_html = '/a'
        # select the div with a property-code id
        code_block = response.xpath('//*[@id="%s"]' % (prop['code']))
        # continue if the code_block exists
        if code_block:
            # We can use the css selector, which has superior class selection
            values = code_block.css('.wikibase-snakview-value')
            # the first value corresponds to the code property (e.g., '10 August 1879')
            value = values[0]
            prop_sel = value.xpath('.%s/text()' % link_html)
            if prop_sel:
                item[prop['name']] = prop_sel[0].extract()

    yield item
```

![1](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO5-1)

提取在图 6-5 中识别出的指向 Wikidata 的链接。

![2](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO5-2)

从 URL 中提取 `wiki_code`，例如，`http://wikidata.org/wiki/Q155525` → `Q155525`。

![3](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO5-3)

使用 Wikidata 链接生成一个请求，该请求以我们爬虫的 `parse_wikidata` 方法作为回调来处理响应。

![4](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO5-4)

这些是我们之前找到的属性代码（参见图 6-6），其名称对应于我们 Scrapy item `NWinnerItem` 中的字段。那些 `link` 属性为 `True` 的字段包含在 `<a>` 标签中。

![5](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO5-5)

最后我们 yield 这个 item，此时它应该已经包含了从 Wikipedia 获取的所有目标数据。

我们的请求链已经就位，现在来检查爬虫是否抓取到了所需的数据：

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

情况看起来不错。除了 `born_in` 字段（它依赖于维基百科诺贝尔奖得主主列表中名称是否带有星号）之外，我们获取到了所有目标数据。这个数据集现在已准备好在下一章中由 pandas 进行清洗。

既然我们已经抓取了诺贝尔奖得主的基本传记数据，现在让我们去抓取剩余的目标：一些传记正文文本，以及在可用的情况下，这位伟大男性或女性的照片。

# Scrapy 管道

为了给我们的诺贝尔奖可视化增添一点个性，最好能有一些传记文本和获奖者的图片。维基百科的传记页面通常提供这些东西，所以让我们来抓取它们。

到目前为止，我们抓取的数据都是文本字符串。为了抓取各种格式的图片，我们需要使用 Scrapy *管道*。[管道](https://oreil.ly/maUyE)提供了一种后处理我们已抓取项目的方式，你可以定义任意数量的管道。你可以编写自己的管道，也可以利用 Scrapy 已经提供的管道，比如我们将要使用的 `ImagesPipeline`。

最简单的形式下，一个管道只需要定义一个 `process_item` 方法。该方法接收抓取的项目和爬虫对象。让我们编写一个小管道，使用我们现有的 `nwinners_full` 爬虫来传递项目，并拒绝没有性别的诺贝尔奖得主（这样我们就可以省略授予组织而非个人的奖项）。首先，我们在项目的 `pipelines.py` 模块中添加一个 `DropNonPersons` 管道：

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
            raise DropItem("No gender for %s" % item['name'])
        return item
```

![1](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO6-1)

如果我们抓取的项目在 Wikidata 中未能找到性别属性，它很可能是一个组织，比如红十字会。我们的可视化专注于个人获奖者，因此这里我们使用 `DropItem` 将该项目从输出流中移除。

![2](img/#ch06.xhtml_co_heweight_scraping_with_scrapy_CO6-2)

我们需要将项目返回给后续管道或由 Scrapy 保存。

如 `pipelines.py` 文件头所述，为了将此管道添加到我们项目的爬虫中，我们需要在 `settings.py` 模块中注册它，将其添加到一个管道字典中并设置为激活状态（`1`）：

```python
# nobel_winners/nobel_winners/settings.py

BOT_NAME = 'nobel_winners'
SPIDER_MODULES = ['nobel_winners.spiders']
NEWSPIDER_MODULE = 'nobel_winners.spiders'

HTTPCACHE_ENABLED = True
ITEM_PIPELINES = {'nobel_winners.pipelines.DropNonPersons': 300}
```

现在我们已经掌握了管道的基本工作流程，让我们为项目添加一个有用的管道。

# 使用管道抓取文本和图片

我们现在想要抓取获奖者的传记和照片（参见图 6-1），在可用的情况下。我们可以使用与上一个爬虫相同的方法来抓取传记文本，但照片最好通过图片管道来处理。

我们可以轻松地编写自己的管道来获取抓取的图片 URL，从 Wikipedia 请求它并保存到磁盘，但要正确地做到这一点需要一些技巧。例如，我们希望避免重新下载最近下载过或在此期间未更改的图片。能够灵活指定图片存储位置是一个有用的功能。最好还能选择将图片转换为通用格式（例如 JPG 或 PNG）或生成缩略图。幸运的是，Scrapy 提供了一个 `ImagesPipeline` 对象，具备所有这些功能甚至更多。这是它的[媒体管道](https://oreil.ly/y9vAT)之一，其中包括一个用于处理通用文件的 `FilesPipeline`。



我们可以将图片和传记文本的抓取功能添加到现有的`nwinners_full`爬虫中，但该爬虫已经开始变得有些庞大，并且将这类人物数据与更正式的类别分开是合理的。因此，我们将创建一个名为`nwinners_minibio`的新爬虫，它将重用之前爬虫`parse`方法的部分内容，以便遍历诺贝尔奖获得者。

与往常一样，创建 Scrapy 爬虫时，我们的首要任务是获取抓取目标的 xpath——在本例中，目标是获奖者传记文本的开头部分（如果可用）以及他们的照片。为此，我们启动 Chrome 开发者工具，浏览传记页面的 HTML 源代码，寻找图 6-8 中所示的目标。

![dpj2 0608](img/dpj2_0608.png)

###### 图 6-8. 我们传记抓取的目标元素：传记的第一部分（A），由一个停止点（B）标记，以及获奖者的照片（C）

##### 示例 6-6. 抓取传记文本

```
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

使用 Chrome 开发者工具进行调查（参见示例 6-6）表明，传记文本（图 6-8 A）包含在 class 为`mw-parser-output`的`div`的子段落中，该`div`是 ID 为`mw-content-text`的`div`的子元素。这些段落夹在一个 class 为`infobox`的`table`和一个 ID 为`toc`的目录`div`之间。我们可以使用 xpath 的`following-sibling`和`preceding-sibling`操作符来构建一个选择器，以捕获目标段落：

```
 ps = response.xpath(\
    '//*[@id="mw-content-text"]/div/table/following-sibling::p' 
    '[not(preceding-sibling::div[@id="toc"])]').extract() 
```

![1](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO7-1)

ID 为`mw-content-text`的`div`的子`div`中第一个`table`之后的所有段落。

![2](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO7-2)

排除（not）所有具有 ID 为`toc`的前置兄弟`div`的段落。

使用 Scrapy shell 测试表明，它能一致地捕获诺贝尔奖获得者的简短传记。

进一步探索获奖者页面显示，他们的照片（图 6-8 C）包含在一个 class 为`infobox`的表格中，并且是该表格中唯一的图像标签（`<img>`）：

```
<table class="infobox biography vcard">
  ...
        <img alt="Francis Crick crop.jpg" src="//upload..." />
  ...
</table>
```

xpath `'//table[contains(@class,"infobox")]//img/@src` 将获取图像的源地址。

与我们的第一个爬虫一样，我们首先需要声明一个 Scrapy `Item`来保存我们抓取的数据。我们将抓取获奖者的传记链接和姓名，我们可以将其用作图像和文本的标识符。我们还需要一个地方来存储我们的`image-urls`（尽管我们只会抓取一张传记图片，我也会介绍多张图片的用例）、生成的图像引用（文件路径）以及一个`bio_image`字段来存储我们感兴趣的特定图像：

```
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

现在我们重用对诺贝尔奖获得者的抓取循环（详见示例 6-4），这次生成一个对我们新的`get_mini_bio`方法的请求，该方法将抓取图像 URL 和传记文本：

```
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
                    # Process the winner's bio page with
                    # the get_mini_bio method
                    request = scrapy.Request(wdata['link'],
                                  callback=self.get_mini_bio)
                    request.meta['item'] = NWinnerItemBio(**wdata)
                    yield request
```

我们的`get_mini_bio`方法将把任何可用的照片 URL 添加到`image_urls`列表中，并将传记中直到`<p></p>`停止点的所有段落添加到项目的`mini_bio`字段中：

```
...
    def get_mini_bio(self, response):
        """ Get the winner's bio text and photo """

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
            'following-sibling::p[not(preceding-sibling::div[@id="toc"])]')\
            .extract() 
        # Concatenate the biography paragraphs for a mini_bio string
        mini_bio = ''
        for p in ps:
            mini_bio += p
        # correct for wiki-links
        mini_bio = mini_bio.replace('href="/wiki', 'href="'
                       + BASE_URL + '/wiki"') 
        mini_bio = mini_bio.replace('href="#',\
         'href="' + item['link'] + '#"')
        item['mini_bio'] = mini_bio
        yield item
```

![1](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO8-1)

定位 class 为`infobox`的表格中的第一张（也是唯一一张）图像，并获取其源（`src`）属性（例如，`<img src='//upload.wikime⁠dia.org/​.../Max_Perutz.jpg'...`）。

![2](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO8-2)

通过兄弟元素三明治结构抓取我们的简短传记段落。

![3](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO8-3)

将维基百科的内部 href（例如，*/wiki/…​*）替换为我们的可视化所需的完整地址。

定义好我们的传记抓取爬虫后，我们需要创建其配套的管道，该管道将把抓取到的图像 URL 转换为保存的图像。我们将使用 Scrapy 的[图像管道](https://oreil.ly/MqUuX)来完成这项工作。

示例 6-7 中所示的`ImagesPipeline`有两个主要方法：`get_media_requests`，用于生成图像 URL 的请求；以及`item_completed`，在请求被消费后调用。

##### 示例 6-7. 使用图像管道抓取图像

```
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



这会将我们 `nwinners_minibio` 爬虫抓取到的任何图片 URL 进行处理，并为其内容生成一个 HTTP 请求。

![2](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO9-2)

在图片 URL 请求发出后，结果会被传递给 `item_completed` 方法。

![3](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO9-3)

这个 Python 列表推导式会过滤结果元组列表（形式为 `[(True, Image), (False, Image) ……]`），筛选出那些成功的项，并将其相对于 `settings.py` 中 `IMAGES_STORE` 变量指定目录的文件路径存储起来。

![4](img/#ch06.xhtml_co_heavyweight_scraping_with_scrapy_CO9-4)

我们使用 Scrapy 的 [item adapter](https://oreil.ly/8P6uq)，它为处理支持的 item 类型提供了一个通用接口。

既然我们已经定义了爬虫和管道，我们只需要将管道添加到我们的 `settings.py` 模块中，并将 `IMAGES_STORE` 变量设置为我们想要保存图片的目录：

```python
# nobel_winners/nobel_winners/settings.py

...
ITEM_PIPELINES = {'nobel_winners.pipelines'\
                  '.NobelImagesPipeline':300}
IMAGES_STORE = 'images'
```

让我们从项目的 `nobel_winners` 根目录运行我们新的爬虫，并检查其输出：

```
$ scrapy crawl nwinners_minibio -o minibios.json
...
2021-12-13 17:18:05 [scrapy.core.scraper] DEBUG: Scraped from
    <200 https://en.wikipedia.org/wiki/C%C3%A9sar_Milstein>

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

该爬虫正在正确地抓取诺贝尔奖得主的简短传记，并利用其图片管道处理他们的照片。图片被存储在 `image_urls` 中并被成功处理，加载了存储在我们通过 `IMAGE_STORE` 指定的 `images` 目录中的 JPG 文件，使用相对路径（`full/a5f763b828006e704cb291411b8b643bfb1886c.jpg`）。文件名恰好是图片 URL 的 [SHA1 哈希值](https://oreil.ly/SlSl2)，这使得图片管道可以检查现有图片，从而防止冗余请求。

快速列出我们的 images 目录，可以看到一系列维基百科诺贝尔奖得主图片，准备好用于我们的 Web 可视化：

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

正如我们将在第 16 章中看到的，我们将把这些图片放入我们 Web 应用的 `static` 文件夹中，以便通过获奖者的 `bio_image` 字段进行访问。

手头有了图片和传记文本，我们已经成功抓取了本章开头为自己设定的所有目标（参见示例 6-1 和图 6-1）。现在，在继续使用 pandas 清理这些不可避免的脏数据之前，让我们做一个快速总结。

## 为多个爬虫指定管道

在 `settings.py` 中启用的管道会应用于我们 Scrapy 项目中的所有爬虫。通常，如果你有多个爬虫，你会希望能够逐个爬虫地指定应用哪些管道。有[多种方法](https://oreil.ly/62Uzn)可以实现这一点，但我见过的最好的方法是使用爬虫的 `custom_settings` 类属性来设置 `ITEM_PIPELINES` 字典，而不是在 `settings.py` 中设置它。对于我们 `nwinners_minibio` 爬虫的情况，这意味着像这样修改 `NWinnerSpiderBio` 类：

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

现在，`NobelImagesPipeline` 管道将仅在抓取诺贝尔奖得主传记时应用。

# 总结

在本章中，我们制作了两个 Scrapy 爬虫，它们成功地抓取了诺贝尔奖得主的简单统计数据集以及一些传记文本（以及在可用时，一张照片，为统计数据增添一些色彩）。Scrapy 是一个强大的库，它处理了你在构建一个功能齐全的爬虫时可能需要的一切。虽然与使用 Beautiful Soup 进行一些黑客式编程相比，其工作流程需要更多的实现工作，但 Scrapy 的功能要强大得多，并且随着你爬虫雄心的增加，它会大显身手。所有 Scrapy 爬虫都遵循这里演示的标准方法，在你编写了几个爬虫之后，这个工作流程应该会变得常规化。

我希望本章传达了爬虫那种相当“黑客式”的、迭代的本质，以及从网络上通常发现的那堆看似无望的东西中产出相对干净数据时所能获得的那种淡淡的满足感。事实是，现在以及可预见的未来，绝大多数有趣的数据（数据可视化艺术与科学的燃料）都以一种无法用于本书所关注的基于 Web 的可视化的形式被禁锢着。从这个意义上说，爬虫是一种解放性的努力。

我们抓取的数据，其中大部分是人工编辑的，肯定会有一些错误——从格式错误的日期到类别异常再到缺失字段。使这些数据变得可呈现是接下来基于 pandas 的章节的重点。但首先，我们需要对 pandas 及其构建块 NumPy 进行一点介绍。

^(1) 有关平台特定的详细信息，请参阅 [Scrapy 安装文档](https://oreil.ly/LamAt)。

^(2) 有一些方便的在线工具可以测试正则表达式，其中一些是特定于编程语言的。[Pyregex](http://www.pyregex.com) 是一个很好的 Python 工具，并附带了一个方便的备忘单。

^(3) 作者曾因这种移除而吃过苦头。

^(4) 请参阅 [Wikipedia](https://oreil.ly/pLVcE) 了解解释。

^(5) 严格来说，维基百科社区会持续进行编辑，但基本细节在下一组奖项颁发之前应该是稳定的。

^(6) 请参阅 [Jeff Knupp 的博客，“我所知道的关于 Python 的一切”](https://oreil.ly/qgku4)，其中对 Python 生成器和 `yield` 的使用进行了很好的概述。

## 第三部分：使用 pandas 清理和探索数据

在本书的这一部分，在我们工具链的第二阶段（参见图 III-1），我们将使用在第 6 章中用 Scrapy 刚刚抓取的诺贝尔奖数据集，首先对其进行清理，然后探索其中有趣的片段。我们将要使用的主要工具是大型 Python 库 Matplotlib 和 pandas。

### 注意



本书第二版沿用了第一版中抓取的诺贝尔奖数据集。我们认为，与其更改探索和分析方法，不如将有限的时间用于撰写新内容和更新所有库。数据可视化通常涉及处理较旧的数据集，而新增的几位诺贝尔奖得主并不会改变材料的核心内容。

`pandas` 将在接下来的几章中介绍，同时介绍其基础构件 `NumPy`。在第 9 章中，我们将使用 `pandas` 清洗诺贝尔奖数据集。然后在第 11 章中，结合 Python 的绘图库 `Matplotlib`，我们将用它来探索数据。

在第四部分中，我们将学习如何使用 Python 的 `Flask` Web 服务器，将清洗一新的诺贝尔奖数据集交付到浏览器。

![dpj2 p309](img/dpj2_p309.png)

###### 图 III-1. 我们的数据可视化工具链：清洗与探索数据

### 提示

你可以在[本书的 GitHub 仓库](https://github.com/Kyrand/dataviz-with-python-and-js-ed-2)中找到本部分的代码。

# 第 7 章. NumPy 简介

本章旨在向不熟悉的人介绍 Python 数值计算库（`NumPy`）。`NumPy` 是 `pandas` 的关键基础构件，而 `pandas` 是一个强大的数据分析库，我们将在接下来的几章中使用它来清洗和探索我们最近抓取的诺贝尔奖数据集（参见第 6 章）。要充分利用 `pandas`，对 `NumPy` 的核心元素和原理有基本的理解很重要。因此，本章的重点是为接下来介绍 `pandas` 奠定基础。

`NumPy` 是一个 Python 模块，它允许访问非常快速的多维数组操作，这些操作由用 C 和 Fortran 编写的底层库实现。^(1) Python 在处理大量数据时的原生性能相对较慢，但 `NumPy` 允许你一次性对大型数组执行并行操作，使其速度非常快。鉴于 `NumPy` 是大多数重量级 Python 数据处理库（包括 `pandas`）的主要基础构件，很难反驳它作为 Python 数据处理世界基石的地位。

除了 `pandas`，`NumPy` 巨大的生态系统还包括科学 Python（`SciPy`），它为 `NumPy` 补充了硬核的科学和工程模块；`scikit-learn`，它在分类和特征提取等领域添加了大量现代机器学习算法；以及许多其他使用 `NumPy` 多维数组作为其主要数据对象的专业库。从这个意义上说，掌握基本的 `NumPy` 可以极大地扩展你在数据处理领域的 Python 能力。

理解 `NumPy` 的关键在于其数组。如果你理解这些数组的工作原理以及如何操作它们，那么其他很多内容应该就能轻松掌握了。^(2) 接下来的几节将涵盖基本的数组操作，并提供一些 `NumPy` 实际应用的示例，为第 8 章介绍 `pandas` 的数据集做好铺垫。

# NumPy 数组

`NumPy` 中的一切都围绕其同质^(3)、多维的 `ndarray` 对象构建。对这些数组的操作使用非常快速的编译库执行，使得 `NumPy` 的性能远超原生 Python。除了其他功能，你可以对这些数组执行标准算术运算，就像处理 Python 的 `int` 或 `float` 一样。^(4) 在下面的代码中，整个数组与自身相加，就像两个整数相加一样简单快捷：

```python
import numpy as np 

a = np.array([1, 2, 3]) 
a + a
# output array([2, 4, 6])
```

![1](img/#ch07.xhtml_co_introduction_to_numpy_CO1-1)

使用 `NumPy` 库的标准方式，远优于 `"from numpy import *"`。^(5)

![2](img/#ch07.xhtml_co_introduction_to_numpy_CO1-2)

自动将 Python 数字列表转换为数组。

在底层，`NumPy` 可以利用现代 CPU 提供的大规模并行计算能力，例如，可以在可接受的时间内处理大型矩阵（二维数组）。

`NumPy` `ndarray` 的关键属性是其维度数（`ndim`）、形状（`shape`）和数值类型（`dtype`）。同一组数字数组可以就地重塑，这有时涉及改变数组的维度数。让我们用一个包含八个元素的小数组来演示一些重塑操作。我们将使用一个 `print_array_details` 方法来输出关键的数组属性：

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

形状和数值类型可以在创建数组时指定，也可以在之后指定。更改数组数值类型的最简单方法是使用 `astype` 方法，创建一个具有新类型的调整大小的副本：^(6)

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

除了用数字列表创建数组外，`NumPy` 还提供了一些实用函数来创建具有特定形状的数组。`zeros` 和 `ones` 是最常用的函数，用于创建预填充的数组。这里有几个例子。注意，这些方法的默认 `dtype` 是 64 位浮点数（`float64`）：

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

更快的 `empty` 方法只分配内存块，没有填充开销，初始化由你完成。这意味着你不知道也无法保证数组的值是什么，不像 `np.zeros`，所以使用时要小心：

```python
empty_array = np.empty((2,3)) # create an uninitialized array

empty_array
Out[3]:
array([[  6.93185732e-310,   2.52008024e-316,   4.71690401e-317],
       [  2.38085057e-316,   6.93185752e-310,   6.93185751e-310]])
```

另一个有用的实用函数是 `random`，它与一些有用的兄弟函数一起位于 `NumPy` 的 `random` 模块中。这会创建一个具有指定形状的随机数组：

```python
>>> np.random.random((2,3))
>>> Out:
array([[ 0.97519667,  0.94934859,  0.98379541], 
       [ 0.10407003,  0.35752882,  0.62971186]])
```

![1](img/#ch07.xhtml_co_introduction_to_numpy_CO3-1)

一个 2×3 的随机数数组，范围在 0 `<=` x < 1 之间。



便捷的 `linspace` 函数可在指定区间内创建指定数量的均匀间隔样本。`arange` 类似，但使用步长参数：

```
np.linspace(2, 10, 5) # 5 numbers in range 2-10
Out: array([2., 4.,6., 8., 10.]) 

np.arange(2, 10, 2) # from 2 to 10 (exlusive) with step-size 2.
Out: array([2, 4, 6, 8])
```

请注意，与 `arange` 不同，`linspace` 包含上限值，并且数组的数据类型是默认的 `float64`。

## 数组索引与切片

一维数组的索引和切片方式与 Python 列表非常相似：

```
a = np.array([1, 2, 3, 4, 5, 6])
a[2] # Out: 3
a[3:5] # Out: array([4, 5])
# every second item from 0-4 set to 0
a[:4:2] = 0 # Out: array([0, 2, 0, 4, 5, 6])
a[::-1] # Out: array([6, 5, 4, 0, 2, 0]), reversed
```

多维数组的索引类似于 *一维* 形式。每个维度都有自己的索引/切片操作，这些操作在逗号分隔的元组中指定。^(7) 图 7-1 展示了其工作原理。

![dpj2 0701](img/dpj2_0701.png)

###### 图 7-1\. NumPy 中的多维索引

请注意，如果选择元组中的对象数量少于维度数量，则假定剩余维度被完全选中（:）。省略号（...）也可用作全选所有索引的简写，扩展为所需数量的 : 对象。我们将使用一个三维数组来演示：

```
a = np.arange(8)
a.shape = (2, 2, 2)
a
Out:
array([[[0, 1],
        [2, 3]],

       [[4, 5],
        [6, 7]]])
```

NumPy 有一个便捷的 `array_equal` 方法，它通过形状和元素来比较数组。我们可以用它来展示以下数组选择的等价性，即取轴 0 的第二个子数组：

```
a1 = a[1]
a1
Out:
array([[4, 5],
       [6, 7]])
```

测试等价性：

```
np.array_equal(a1, a[1,:])
Out: True

np.array_equal(a1, a[1,:,:])
Out: True
# Taking the first element of the subarrays
# array([[0, 2], [4, 6]])
np.array_equal(a[...,0], a[:,:,0])
Out: True
```

## 一些基本操作

NumPy 数组真正酷的一点是，你可以像处理普通数值变量一样，执行基本（以及不那么基本）的数学运算。图 7-2 展示了在二维数组上使用一些重载的算术运算符。简单的数学运算会应用于数组的所有成员。请注意，当数组除以浮点值（2.0）时，结果会自动转换为浮点类型（`float64`）。能够像处理单个数字一样轻松地操作数组，是 NumPy 的巨大优势，也是其强大表达力的重要组成部分。

![dpj2 0702](img/dpj2_0702.png)

###### 图 7-2\. 二维 NumPy 数组上的一些基本数学运算

布尔运算符的工作方式与算术运算符类似。正如我们将在下一章看到的，这是创建 pandas 中常用的布尔掩码的一种非常有用的方式。这里有一个小例子：

```
a = np.array([45, 65, 76, 32, 99, 22])
a < 50
Out[69]: array([ True, False, False,  True, False,  True]
               , dtype=bool)
```

数组还有许多有用的方法，其中一部分在 示例 7-1 中进行了演示。你可以在 [NumPy 官方文档](https://oreil.ly/qmnDX) 中找到全面的介绍。

##### 示例 7-1\. 一些数组方法

```
a = np.arange(8).reshape((2,4))
# array([[0, 1, 2, 3],
#        [4, 5, 6, 7]])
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

沿第二轴求平均值。

![2](img/#ch07.xhtml_co_introduction_to_numpy_CO4-3)

[0, 1, 2, 3] 的标准差，…​

还有大量的内置数组函数。示例 7-2 演示了其中一部分，你可以在 [NumPy 官方网站](https://oreil.ly/vvfzm) 找到 NumPy 内置数学例程的完整列表。

##### 示例 7-2\. 一些 NumPy 数组数学函数

```
# Trigonometric functions
pi = np.pi
a = np.array([pi, pi/2, pi/4, pi/6])

np.degrees(a) # radians to degrees
# Out: array([ 180., 90., 45., 30.,])

sin_a = np.sin(a)
# Out: array([  1.22464680e-16,   1.00000000e+00, 
#               7.07106781e-01,   5.00000000e-01])
# Rounding
np.round(sin_a, 7) # round to 7 decimal places
# Out: array([ 0.,  1.,  0.7071068,  0.5 ])

# Sums, products, differences
a = np.arange(8).reshape((2,4))
# array([[0, 1, 2, 3],
#        [4, 5, 6, 7]])

np.cumsum(a, axis=1) # cumulative sum along second axis
# array([[ 0,  1,  3,  6],
#        [ 4,  9, 15, 22]])

np.cumsum(a) # without axis argument, array is flattened
# array([ 0,  1,  3,  6, 10, 15, 21, 28])
```

![1](img/#ch07.xhtml_co_introduction_to_numpy_CO5-1)

注意 sin(pi) 的浮点舍入误差。

# 创建数组函数

无论你使用的是 pandas 还是众多 Python 数据处理库（如 SciPy、scikit-learn 或 PyTorch）中的一个，所使用的核心数据结构很可能都是 NumPy 数组。因此，能够编写小型数组处理函数，是数据处理工具包和数据可视化工具链的一个极好的补充。通常，简短的网络搜索就能找到社区解决方案，但自己动手编写不仅能带来很大的满足感，也是学习的好方法。让我们看看如何利用 NumPy 数组来计算[移动平均线](https://oreil.ly/ajLZJ)。移动平均线是基于最后 *n* 个值的移动窗口计算的一系列平均值，其中 *n* 是可变的，也称为*移动平均*或*滚动平均*。

## 计算移动平均线

示例 7-3 展示了在一维 NumPy 数组上计算移动平均线所需的几行代码。^(8) 如你所见，代码简洁明了，但这几行代码中包含了不少内容。让我们分解一下。

##### 示例 7-3\. 使用 NumPy 计算移动平均线

```
def moving_average(a, n=3):
    ret = np.cumsum(a, dtype=float)
    ret[n:] = ret[n:] - ret[:-n]
    return ret[n - 1:] / n
```

该函数接收一个数组 *a* 和一个数字 *n*，用于指定移动窗口的大小。

我们首先使用 NumPy 的内置方法计算数组的累积和：

```
a = np.arange(6)
# array([0, 1, 2, 3, 4, 5])
csum = np.cumsum(a)
csum
# Out: array([0, 1, 3, 6, 10, 15])
```

从累积和数组的第 *n* 个索引开始，我们对所有 *i* 减去第 *i*–*n* 个值，这意味着 *i* 现在包含了 *a* 最后 *n* 个值的总和（包含 *i* 本身）。这里有一个窗口大小为三的例子：

```
# a = array([0, 1, 2, 3, 4, 5])
# csum = array([0, 1, 3, 6, 10, 15])
csum[3:] = csum[3:] - csum[:-3]
# csum = array([0, 1, 3, 6, 9, 12])
```

比较数组 `a` 和最终数组 `csum`，索引 5 现在是窗口 [3, 4, 5] 的总和。

因为移动平均线仅对索引 (*n*–1) 及之后的值有意义，所以只需返回这些值，并除以窗口大小 *n* 即可得到平均值。

`moving_average` 函数需要一点时间来理解，但它是 NumPy 数组和数组切片所能实现的简洁性和表达力的一个好例子。你可以用纯 Python 轻松编写这个函数，但它可能会复杂得多，而且关键的是，对于规模较大的数组，速度会慢得多。

使用该函数：

```
a = np.arange(10)
moving_average(a, 4)
# Out[98]: array([ 1.5,  2.5,  3.5,  4.5,  5.5,  6.5,  7.5])
```

# 总结



本章奠定了 NumPy 的基础，重点介绍了其构建模块——NumPy 数组或`ndarray`。熟练掌握 NumPy 是任何处理数据的 Python 开发者的核心技能。它支撑着 Python 大部分核心数据处理栈，因此，仅凭这一点，你就应该熟练掌握其数组操作。

熟练掌握 NumPy 将使 pandas 的工作变得更加轻松，并将丰富的 NumPy 科学计算、工程、机器学习和统计算法生态系统引入你的 pandas 工作流。尽管 pandas 将其 NumPy 数组隐藏在诸如`DataFrame`和`Series`等适应处理异构数据的数据容器之后，但这些容器在大多数情况下表现得像 NumPy 数组，并且在被要求时通常会做正确的事情。知道`ndarray`是其核心也有助于你为 pandas 构建问题——最终请求的数据操作必须与 NumPy 良好配合。既然我们已经掌握了其构建模块，让我们看看 pandas 如何将同构的 NumPy 数组扩展到异构数据的领域，而大部分数据可视化工作都在此进行。

^(1) Python 脚本化的易用性是以牺牲原始速度为代价的。通过封装快速、底层的库，像 NumPy 这样的项目旨在实现简单、无冗余的编程和惊人的性能。

^(2) NumPy 用于实现一些非常高级的数学运算，因此不要期望理解你在网上看到的所有内容——只需理解其构建模块即可。

^(3) 这意味着 NumPy 处理的是相同数据类型（`dtype`）的数组，而不是 Python 列表（例如，列表可以包含字符串、数字、日期等）。

^(4) 这假设数组满足形状和类型约束。

^(5) 使用`*`将所有模块变量导入你的命名空间几乎总是一个坏主意。

^(6) 一种更节省内存且性能更高的方法涉及操作数组的视图，但这确实涉及一些额外的步骤。有关示例以及优缺点的讨论，请参阅[这篇 Stack Overflow 文章](https://oreil.ly/FOQWt)。

^(7) 有一个简写的点表示法（例如，`[..1:3]`）可以选择所有索引。

^(8) NumPy 有一个`convolve`方法，这是计算简单移动平均线最简单的方法，但指导性较弱。此外，pandas 为此提供了许多专门的方法。

# 第 8 章. pandas 简介

pandas 是我们数据可视化工具链中的关键元素，因为我们将使用它来清理和探索我们最近抓取的数据集（参见第 6 章）。上一章介绍了 NumPy，这是 pandas 基础的 Python 数组处理库。在我们继续应用 pandas 之前，本章将介绍其关键概念，并展示它如何与现有数据文件和数据库表交互。你接下来的 pandas 学习将在接下来的几章中通过实践进行。

## 为什么 pandas 是为数据可视化量身定制的

拿任何数据可视化作品来看，无论是基于网络的还是印刷的，其中可视化的数据很可能曾经以行-列形式存储在像 Excel 这样的电子表格、CSV 文件或 HDF5 中。当然，有些可视化（如网络图）并不最适合行-列数据，但它们是少数。pandas 是为操作行-列数据表而量身定制的，其核心数据类型`DataFrame`最好被理解为一个非常快速的、可编程的电子表格。

## 为什么开发 pandas

pandas 由 Wes Kinney 于 2008 年首次公开，旨在解决一个特定问题——即虽然 Python 在数据处理方面很棒，但在数据分析和建模方面却很薄弱，当然与 R 这样的巨头相比更是如此。

pandas 旨在处理行-列电子表格中常见的异构^(1)数据，但巧妙地利用了数学家、物理学家、计算机图形学等领域使用的 NumPy 同构数值数组的一些速度优势。结合 Jupyter notebook 和 Matplotlib 绘图库（以及像 seaborn 这样的辅助库），pandas 代表了一流的交互式数据分析工具。由于它是 NumPy 生态系统的一部分，其数据建模可以轻松地通过 SciPy、statsmodels 和 scikit-learn 等库进行增强，仅举几例。

## 数据分类与测量

我将在下一节介绍 pandas 的核心概念，重点关注`DataFrame`以及如何通过常见的数据存储（CSV 文件和 SQL 数据库）将数据导入和导出。但首先，让我们稍微偏离一下主题，思考一下 pandas 旨在处理的异构数据集以及数据可视化工作者主要处理的数据究竟意味着什么。

很可能，一个可视化作品（可能是用于说明文章或现代网络仪表板的条形图或折线图）呈现的是现实世界测量的结果，例如商品价格随时间的变化、一年内降雨量的变化、按种族划分的投票意向等等。这些测量可以大致分为两组：数值型和分类型。数值型值可以分为区间尺度和比率尺度，分类型值又可以分为名义尺度和顺序尺度。这为数据可视化工作者提供了四种广泛的观测类别。

让我们以一组推文为例来阐述这些测量类别。每条推文都有各种数据字段：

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

`text`和`id`字段是唯一标识符。前者可能包含分类信息（例如，包含#Python 标签的推文类别），后者可能用于创建类别（例如，转发此推文的所有用户集合），但它们本身并不是可直接可视化的字段。

![2](img/#ch08.xhtml_co_introduction_to_pandas_CO1-3)

`favorited`是布尔型，属于分类信息，将推文分为两组。这可以算作一个*名义*类别，因为它可以被计数但不能排序。

![3](img/#ch08.xhtml_co_introduction_to_pandas_CO1-4)

`filter_level`也是分类信息，但它是顺序的。过滤级别有一个顺序：低→中→高。

![4](img/#ch08.xhtml_co_introduction_to_pandas_CO1-5)

`created_at`字段是一个时间戳，是区间尺度上的数值。我们可能希望按此尺度对推文进行排序（pandas 会自动完成），然后可能将其分组到更宽的区间，比如按天或按周。同样，pandas 使这变得轻而易举。

![5](img/#ch08.xhtml_co_introduction_to_pandas_CO1-6)

`retweet_count`同样在数值尺度上，但它是比率尺度。比率尺度与区间尺度不同，它有一个有意义的零概念——在这种情况下，就是没有转发。另一方面，我们的`created_at`时间戳可以有一个任意的基准（例如，unix 时间或公元 0 年），这与温度尺度类似，0 摄氏度等于 273.15 开尔文。

![6](img/#ch08.xhtml_co_introduction_to_pandas_CO1-7)

`coordinates`（如果可用）有两个数值尺度：经度和纬度。两者都是区间尺度，因为谈论度数的比率没有太大意义。



因此，我们这条简单推文的字段中包含了一个小子集，其中涵盖了所有普遍接受的测量分类的异构信息。而 NumPy 数组通常用于同质的数值计算，pandas 则旨在处理分类数据、时间序列以及反映现实世界数据异构性的项目。这使其非常适合数据可视化。

既然我们已经了解了 pandas 旨在处理的数据类型，接下来让我们看看它使用的数据结构。

## DataFrame

pandas 会话的第一步通常是将一些数据加载到 DataFrame 中。我们将在后续章节介绍各种实现方法。现在，让我们从文件中读取我们的`nobel_winners.json` JSON 数据。`read_json`函数会解析指定的 JSON 文件并返回一个 DataFrame。按照惯例，DataFrame 变量以`df`开头：

```python
import pandas as pd

df = pd.read_json('data/nobel_winners.json')
```

有了 DataFrame，让我们检查其内容。快速查看 DataFrame 行列结构的方法是使用其`head`方法，默认显示前五项。图 8-1 展示了来自[Jupyter notebook](https://jupyter.org)的输出，其中 DataFrame 的关键元素已高亮显示。

![dpj2 0801](img/dpj2_0801.png)

###### 图 8-1. pandas DataFrame 的关键元素

# 索引

DataFrame 的列由`columns`属性索引，这是一个 pandas `index`实例。让我们选择图 8-1 中的列：

```python
In [0]: df.columns
Out[0]: Index(['born_in', 'category', ... ], dtype='object')
```

最初，pandas 行有一个数字索引（pandas 可以在需要时处理多个索引），可以通过`index`属性访问。默认情况下，这是一个节省内存的[`RangeIndex`](https://oreil.ly/7Qzia)：

```python
In [1]: df.index
Out[1]: RangeIndex(start=0, stop=1052, step=1)
```

除了整数，行索引也可以是字符串、`DatetimeIndex`或用于基于时间数据的`PeriodIndex`等。通常，为了便于选择，DataFrame 的一列会通过`set_index`方法设置为索引。在以下代码中，我们首先使用`set_index`方法将诺贝尔 DataFrame 的索引设置为 name 列，然后使用`loc`方法通过索引标签（此处为`name`）选择一行：

```python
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

将索引设置为 name 列。

![2](img/#ch08.xhtml_co_introduction_to_pandas_CO2-2)

现在你可以通过`name`标签选择一行。

![3](img/#ch08.xhtml_co_introduction_to_pandas_CO3-3)

将索引恢复到原始的基于整数的状态。

## 行和列

DataFrame 的行和列以[pandas Series](https://oreil.ly/z7PF4)的形式存储，这是 NumPy 数组的异构对应物。它们本质上是一个带标签的一维数组，可以包含从整数、字符串、浮点数到 Python 对象和列表的任何数据类型。

有两种方法可以从 DataFrame 中选择一行。我们已经见过按标签选择的`loc`方法。还有一个`iloc`方法，它按位置选择。因此，要选择图 8-1 中的行，我们获取第二行：

```python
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

你可以使用点符号^(2)或通过关键字字符串进行常规数组访问来获取 DataFrame 的一列。这将返回一个 pandas Series，其中包含所有列字段，并保留其 DataFrame 索引：

```python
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

有多种方法可以选择 DataFrame 的分组（或行子集）。通常我们希望选择具有特定列值的所有行（例如，所有 category 为 Physics 的行）。一种方法是使用 DataFrame 的`groupby`方法对一列（或列列表）进行分组，然后使用`get_group`方法选择所需的分组。让我们使用这两个方法来选择所有诺贝尔物理学奖获得者：

```python
cat_groups = df.groupby('category')
cat_groups
#Out[-] <pandas.core.groupby.generic.DataFrameGroupBy object ...>

cat_groups.groups.keys()
#Out[-]: dict_keys(['', 'Chemistry', 'Economics', 'Literature',\
#                  'Peace', 'Physics', 'Physiology or Medicine'])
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

另一种选择行子集的方法是使用布尔掩码创建一个新的 DataFrame。你可以对 DataFrame 中的所有行应用布尔运算符，其方式与对 NumPy 数组的所有成员应用布尔运算符非常相似：

```python
In [16] df.category == 'Physics'
Out[16]:
0     False
1     False
...
1047   True
...
```

然后可以将生成的布尔掩码应用于原始 DataFrame，以选择其行的子集：

```python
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

我们将在接下来的章节中介绍更多数据选择的示例。现在，让我们看看如何从现有数据创建 DataFrame 以及如何保存 DataFrame 操作的结果。

## 创建和保存 DataFrame

创建 DataFrame 最简单的方法是使用 Python 字典。这也是你不会经常使用的方法，因为你很可能会从文件或数据库中访问数据。尽管如此，它仍有其用例。

默认情况下，我们单独指定列，在以下示例中创建了三行，包含 name 和 category 列：

```python
df = pd.DataFrame({
     'name': ['Albert Einstein', 'Marie Curie',\
     'William Faulkner'],
     'category': ['Physics', 'Chemistry', 'Literature']
     })
```

我们可以使用`from_dict`方法，允许我们使用首选的基于记录的对象数组。`from_dict`有一个`orient`参数，允许我们指定类似记录的数据，但 pandas 足够智能，可以推断出数据形式：

```python
df = pd.DataFrame.from_dict([ 
     {'name': 'Albert Einstein', 'category':'Physics'},
     {'name': 'Marie Curie', 'category':'Chemistry'},
     {'name': 'William Faulkner', 'category':'Literature'}
    ])
```

![1](img/#ch08.xhtml_co_introduction_to_pandas_CO3-1)

这里我们传入一个对象数组，每个对象对应 DataFrame 中的一行。




刚刚展示的方法生成了相同的 DataFrame：

```
df.head()
Out:
               name    category
0   Albert Einstein     Physics
1       Marie Curie   Chemistry
2  William Faulkner  Literature
```

如前所述，你可能不会直接从 Python 容器创建 DataFrame。相反，你可能会使用 pandas 的数据读取方法之一。

pandas 拥有一系列令人印象深刻的 `read_[format]`/`to_[format]` 方法，涵盖了大多数可想象的数据加载用例，从 CSV 到二进制 HDF5 再到 SQL 数据库。我们将介绍与数据可视化工作最相关的子集。完整列表请参阅 [pandas 文档](https://oreil.ly/b3VFR)。

请注意，默认情况下，pandas 会尝试智能地转换加载的数据。读取方法的 `convert_axes`（尝试将轴转换为适当的 `dtype`）、`dtype`（猜测数据类型）和 `convert_dates` 参数默认均为 `True`。有关可用选项的示例（此处以将 JSON 文件读入 DataFrame 为例），请参阅 [pandas 文档](https://oreil.ly/MkmIx)。

让我们先介绍基于文件的 DataFrame，然后看看如何与（No）SQL 数据库交互。

## JSON

在 pandas 中，从我们首选的 JSON 格式加载数据非常简单：

```
df = pd.read_json('file.json')
```

JSON 文件可以有多种形式，由可选的 `orient` 参数指定，该参数是 [`split`、`records`、`index`、`columns`、`values`] 之一。记录数组（我们的标准形式）将被自动检测：

```
[{"name":"Albert Einstein", "category":"Physics", ...},
{"name":"Marie Curie", "category":"Chemistry", ... } ... ]
```

JSON 对象的默认形式是 `columns`，格式如下：

```
{"name":{"0":"Albert Einstein","1":"Marie Curie" ... },
"category":{"1","Physics","2":"Chemistry" ... }}
```

如前所述，对于基于 Web 的可视化工作，特别是 D3，基于记录的 JSON 数组是将行列数据传递给浏览器的最常见方式。

### 注意

请注意，你需要有效的 JSON 文件才能与 pandas 配合使用，因为 `read_json` 方法以及 Python 的 JSON 解析器通常相当严格，且异常信息可能不如预期的那样详细。^(3) 一个常见的 JSON 错误是未能将键用双引号括起来，或者在需要双引号的地方使用了单引号。后者对于那些来自单引号和双引号字符串本质上可以互换的语言的人来说尤其常见，这也是为什么你永远不应该自己构建 JSON 文档——始终使用官方或信誉良好的库。

有多种方法可以将 DataFrame 存储为 JSON，但与任何数据可视化工作配合最好的格式是记录数组。这是 D3 数据最常见的形式，也是我推荐从 pandas 输出的格式。^(4) 将 DataFrame 作为记录写入 JSON 只需在 `to_json` 方法中指定 `orient` 字段即可：

```
df = pd.read_json('data.json')
# ... 执行数据清洗操作
json = df.to_json('data_cleaned.json', orient='records') 
Out:
[{"name":"Albert Einstein", "category":"Physics", ...},
{"name":"Marie Curie", "category":"Chemistry", ... } ... ]
```

![1](img/#ch08.xhtml_co_introduction_to_pandas_CO4-1)

覆盖默认保存方式，将 JSON 存储为对数据可视化友好的记录格式。

我们还有 `date_format`（*epoch* 时间戳、*iso* 表示 ISO8601 等）、`double_precision` 和 `default_handler`（当对象无法使用 pandas 的解析器转换为 JSON 时调用）等参数。更多详情请查阅 [pandas 文档](https://oreil.ly/wqnI0)。

### CSV

正如 pandas 的数据表理念所体现的，它对 CSV 文件的处理非常成熟，足以应对几乎所有可想象的数据。传统的 CSV 文件（占绝大多数）无需参数即可加载：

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

尽管你可能期望所有 CSV 文件都是逗号分隔的，但你经常会发现带有 CSV 后缀的文件使用不同的分隔符，如分号或管道符（`|`）。它们也可能对包含空格或特殊字符的字符串使用特殊的引号。在这种情况下，我们可以在读取请求中指定任何非标准元素。我们将使用 Python 方便的 `StringIO` 模块来模拟从文件读取：^(5)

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

字段是管道符分隔的，而不是默认的逗号分隔。

![2](img/#ch08.xhtml_co_introduction_to_pandas_CO5-2)

这里我们提供了缺失的列标题。

保存 CSV 文件时，我们同样具有灵活性，这里将编码设置为 Unicode `utf-8`：

```
df.to_csv('data.csv', encoding='utf-8')
```

有关 CSV 选项的完整介绍，请参阅 [pandas 文档](https://oreil.ly/QPCs1)。

## Excel 文件

pandas 使用 Python 的 `xlrd` 模块读取 Excel 2003 (*.xls*) 文件，使用 `openpyxl` 模块读取 Excel 2007+ (*.xlsx*) 文件。后者是一个可选依赖项，需要安装：

```
$ pip install openpyxl
```

Excel 文档有多个命名的工作表，每个工作表都可以传递给一个 DataFrame。有两种方法可以将数据表读入 DataFrame。第一种是创建然后解析一个 `ExcelFile` 对象：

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

指定用作 DataFrame 行标签的列（按位置）。

![3](img/#ch08.xhtml_co_introduction_to_pandas_CO6-3)

要识别为 NaN 的附加字符串列表。

![4](img/#ch08.xhtml_co_introduction_to_pandas_CO6-4)

处理前要跳过的行数（例如，元数据）。

或者，你可以使用 `read_excel` 方法，这是一个加载多个工作表的便捷方法：

```
dfs = pd.read_excel('data/nobel_winners.xlsx', ['WinnersSheet1','WinnersSheet2'],
                      index_col=None, na_values=['NA'])
```

让我们使用生成的 DataFrame 检查第二个 Excel 工作表的内容：

```
In: dfs['WinnersSheet2'].head()
Out:
     category             nationality  year                name    gender
0       Peace                American  1906  Theodore Roosevelt      male
1  Literature           South African  1991     Nadine Gordimer    female
2   Chemistry  Bosnia and Herzegovina  1975     Vladamir Prelog      male
```

不使用 `read_excel` 的唯一原因是，如果你需要为读取每个 Excel 工作表指定不同的参数。

你可以使用第二个参数（`sheetname`）按索引或名称指定工作表。`sheetname` 可以是单个名称字符串或索引（从 0 开始），也可以是混合列表。默认情况下 `sheetname` 是 `0`，返回第一个工作表。示例 8-1 展示了一些变化。将 `sheetname` 设置为 `None` 会返回一个以工作表名称为键的 DataFrame 字典。

##### 示例 8-1\. 加载 Excel 工作表




# 数据读写

## Excel 文件

`parse_cols` 参数允许你选择要解析的工作表列。将 `parse_cols` 设置为整数值会选择直到该序数的所有列。将 `parse_cols` 设置为整数列表允许你选择特定列：

```python
# parse up to the fifth column
pd.read_excel('nobel_winners.xls', 'WinnersSheet1', parse_cols=4)

# parse the second and fourth columns
pd.read_excel('nobel_winners.xls', 'WinnersSheet1', parse_cols=[1, 3])
```

有关 `read_excel` 的更多信息，请参阅 [pandas 文档](https://oreil.ly/Js7Le)。

你可以使用 `to_excel` 方法将 DataFrame 保存到 Excel 文件的工作表中，在此示例中分别给出 Excel 文件名和工作表名 `'nobel_winners'` 和 `'WinnersSheet1'`：

```python
df.to_excel('nobel_winners.xlsx', sheet_name='WinnersSheet1')
```

有各种类似于 `to_csv` 的选项，详见 [pandas 文档](https://oreil.ly/g15Al)。因为 pandas `Panel` 和 Excel 文件可以存储多个 DataFrame，所以有一个 `Panel` `to_excel` 方法可以将其所有 DataFrame 写入 Excel 文件。

如果你需要选择多个 DataFrame 写入共享的 Excel 文件，可以使用 `ExcelWriter` 对象：

```python
with pd.ExcelWriter('nobel_winners.xlsx') as writer:
    df1.to_excel(writer, sheet_name='WinnersSheet1')
    df2.to_excel(writer, sheet_name='WinnersSheet2')
```

## SQL

pandas 优先使用 Python 的 `SQLAlchemy` 模块进行数据库抽象。如果使用 `SQLAlchemy`，你还需要数据库的驱动程序库。

加载数据库表或 SQL 查询结果最简单的方法是使用 `read_sql` 方法。让我们使用我们首选的 SQLite 数据库，并将其 `winners` 表读入 DataFrame：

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

这里，我们使用一个现有的 SQLite（基于文件的）数据库。`SQLAlchemy` 可以为所有常用数据库创建引擎，例如 `mysql://USER:PASSWORD@localhost/db`。

![2](img/#ch08.xhtml_co_introduction_to_pandas_CO7-2)

将 `'nobel_winners'` SQL 表的内容读入 DataFrame。`read_sql` 是 `read_sql_table` 和 `read_sql_query` 方法的便捷包装器，它会根据第一个参数执行正确的操作。

将 DataFrame 写入 SQL 数据库非常简单。使用我们刚刚创建的引擎，我们可以将 `winners` 表的副本添加到我们的 SQLite 数据库中：

```python
# save DataFrame df to nobel_winners SQL table
df.to_sql('winners_copy', engine, if_exists='replace')
```

如果遇到由于数据包大小限制导致的错误，`chunksize` 参数可以设置一次写入的行数：

```python
# write 500 rows at a time
df.to_sql('winners_copy', engine, chunksize=500)
```

pandas 会做明智的事情，尝试将你的数据映射到合适的 SQL 类型，并推断对象的数据类型。如果有必要，可以在加载调用中覆盖默认类型：

```python
from sqlalchemy.types import String
df.to_sql('winners_copy', engine, dtype={'year': String}) 
```

![1](img/#ch08.xhtml_co_introduction_to_pandas_CO8-1)

覆盖 pandas 的推断，并将 `year` 指定为 `String` 列。

pandas-SQL 交互的更多细节可以在 [pandas 文档](https://oreil.ly/kiLyQ) 中找到。

## MongoDB

对于数据可视化工作，像 MongoDB 这样的基于文档的 NoSQL 数据库有很多便利之处。就 MongoDB 而言，情况甚至更好，因为它使用 JSON 的二进制形式作为其数据存储——即 BSON，二进制 JSON 的缩写。由于 JSON 是我们选择的数据粘合剂，它将我们的 Web 数据可视化与其后端服务器连接起来，因此有充分的理由考虑将你的数据集存储在 Mongo 中。它也与 pandas 配合得很好。

正如我们所看到的，pandas DataFrame 可以很好地与 JSON 格式相互转换，因此将 Mongo 文档集合放入 pandas DataFrame 是一件相当容易的事情：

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

获取 `nobel_prize` 数据库。

![3](img/#ch08.xhtml_co_introduction_to_pandas_CO9-3)

在 `winner` 集合中查找所有文档。

![4](img/#ch08.xhtml_co_introduction_to_pandas_CO9-4)

将游标中的所有文档加载到列表中，并用于创建 DataFrame。

![5](img/#ch08.xhtml_co_introduction_to_pandas_CO9-5)

此时 `winners` 集合是空的——让我们用一些 DataFrame 数据填充它。

将 DataFrame 的记录插入 MongoDB 数据库同样容易。这里，我们使用在 示例 3-5 中定义的 `get_mongo_database` 方法来获取我们的 `nobel_prize` 数据库，并将 DataFrame 保存到其 `winners` 集合中：

```python
db = get_mongo_database('nobel_prize')

records = df.to_dict('records') 
db[collection].insert_many(records) 
```

![1](img/#ch08.xhtml_co_introduction_to_pandas_CO10-1)

将 DataFrame 转换为 `dict`，使用 `records` 参数将行转换为单个对象。

![2](img/#ch08.xhtml_co_introduction_to_pandas_CO10-2)

对于 PyMongo 版本 2，使用 `insert` 方法。

pandas 没有与 `to_csv` 或 `read_csv` 相当的 MongoDB 便捷方法，但编写几个实用函数来在 MongoDB 和 DataFrame 之间来回转换是很容易的：

```python
def mongo_to_dataframe(db_name, collection, query={},\
                       host='localhost', port=27017,\
                       username=None, password=None,\
                        no_id=True):
    """ create a DataFrame from mongodb collection """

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
    """ save a DataFrame to mongodb collection """
    db = get_mongo_database(db_name, host, port, username,\
     password)

    records = df.to_dict('records')
    db[collection].insert_many(records)
```

![1](img/#ch08.xhtml_co_introduction_to_pandas_CO11-1)

Mongo 的 `_id` 字段将包含在 DataFrame 中。默认情况下，删除该列。

将 DataFrame 的记录插入 Mongo 后，让我们确保它们已成功存储：



# Series 转换为 DataFrame

Series 是 pandas DataFrame 的构建模块。它们可以独立操作，其方法与 DataFrame 的方法相对应，并且可以组合形成 DataFrame，我们将在下一小节中看到这一点。

pandas Series 的关键概念是索引。这些索引充当数据行中包含的异构数据的标签。当 pandas 对多个数据对象进行操作时，这些索引用于对齐字段。

Series 可以通过三种方式之一创建。第一种是从 Python 列表或 NumPy 数组创建：

```python
s = pd.Series([1, 2, 3, 4]) # Series(np.arange(4))
Out:
0    1 # 索引，值
1    2
2    3
3    4
dtype: int64
```

请注意，我们的 Series 会自动创建整数索引。如果我们要向 DataFrame（表）添加一行数据，我们希望通过传递整数列表或标签列表来指定列索引：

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

我们可以使用 Python `dict` 同时指定数据和索引：

```python
s = pd.Series({'a':1, 'b':2, 'c':3})
Out:
a    1
b    2
c    3
dtype: int64
```

如果我们同时传递一个索引数组和 `dict`，pandas 会做出合理的处理，将索引与数据数组匹配。任何不匹配的索引将被设置为 `NaN`（非数字），任何不匹配的数据将被丢弃。请注意，元素少于索引的一个后果是 Series 会被转换为 `float64` 类型：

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

最后，我们可以将单个标量值作为数据传递给 Series，前提是我们也指定了索引。然后该标量值将应用于所有索引：

```python
pd.Series(9, {'a', 'b', 'c'})
Out:
a    9
b    9
c    9
dtype: int64
```

Series 类似于 NumPy 数组（`ndarray`），这意味着它们可以传递给大多数 NumPy 函数：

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

切片操作的工作方式与 Python 列表或 `ndarray` 相同，但请注意索引标签会被保留：

```python
s[1:3]
Out:
b  2
c  3
dtype: int64
```

与 NumPy 数组不同，pandas Series 可以接受多种类型的数据。将两个 Series 相加展示了这种实用性：数字相加，而字符串被连接：

```python
pd.Series([1, 2.1, 'foo']) + pd.Series([2, 3, 'bar'])
Out:
0         3 # 1 + 2
1       5.1 # 2.1 + 3
2    foobar # 字符串正确连接
dtype: object
```

当你与 NumPy 生态系统交互、操作 DataFrame 中的数据，或在 pandas 的 Matplotlib 包装器之外创建可视化时，创建和操作单个 Series 的能力尤为重要。

由于 Series 是 DataFrame 的构建模块，使用 pandas 的 `concat` 方法可以轻松地将它们连接在一起创建 DataFrame：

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

我们使用 `names` 和 `categories` Series 为 DataFrame 提供数据和列名（Series 的 `name` 属性）。

使用 `axis` 参数为 `1` 连接两个 Series，表示 Series 是列。

除了刚刚讨论的从文件和数据库创建 DataFrame 的多种方式外，你现在应该对如何将数据导入和导出 DataFrame 有了扎实的基础。

# 总结

本章为接下来的两章基于 pandas 的内容奠定了基础。讨论了 pandas 的核心概念——DataFrame、Index 和 Series，我们看到了为什么 pandas 如此适合数据可视化者处理的现实世界数据类型，它通过允许存储异构数据并添加强大的索引系统，扩展了 NumPy 的 `ndarray`。

掌握了 pandas 的核心数据结构后，接下来的几章将向你展示如何使用它们来清理和处理你的诺贝尔奖获得者数据集，扩展你的 pandas 工具包知识，并向你展示如何在数据可视化环境中应用它。

既然我们知道了如何将数据导入和导出 DataFrame，是时候看看 pandas 能用它做什么了。我们将首先了解如何确保你的数据是健康的，发现并修复诸如重复行、缺失字段和损坏数据等异常。

^(1) 典型电子表格中的列通常具有不同的数据类型（dtypes），如浮点数、日期时间、整数等。

^(2) 仅当列名是不含空格的字符串时。

^(3) 如果你遇到问题，可以尝试在 [JSONLint 的验证器](https://jsonlint.com) 中使用数据子集以获得更好的反馈。

^(4) D3 还接受其他几种数据格式，例如分层（树类型）数据或节点和链接图格式。这里有一个 [JSON 指定的树层次结构](https://oreil.ly/WsBCI) 的例子。

^(5) 如果你想体验 CSV 或 JSON 解析器，我建议使用这种方法。它比管理本地文件方便得多。

# 第 9 章\. 使用 pandas 清理数据

前两章介绍了 pandas 及其扩展的 NumPy（Numeric Python 库）。掌握了基本的 pandas 知识后，我们准备开始工具链的清理阶段，旨在发现和消除我们抓取数据集中的脏数据（参见第 6 章）。本章还将扩展你的 pandas 知识，在实际工作环境中介绍新方法。

在第 8 章中，我们介绍了 pandas 的核心组件：DataFrame，一个能够处理现实世界中许多不同数据类型的程序化电子表格，以及它的构建模块 Series，NumPy 同构 `ndarray` 的异构扩展。我们还介绍了如何从不同的数据存储（包括 JSON、CSV 文件、MongoDB 和 SQL 数据库）读取和写入数据。现在我们将开始全面测试 pandas，展示如何使用它来清理脏数据。我将以我们脏的诺贝尔奖数据集为例，介绍数据清理的关键要素。

我会慢慢来，在实际工作环境中介绍关键的 pandas 概念。让我们首先确立为什么清理数据是数据可视化者工作中如此重要的一部分。

# 关于脏数据的清理



我认为可以公平地说，大多数进入数据可视化领域的人往往会低估，而且通常是相当大幅度地低估，他们将要花费在让数据变得可呈现上的时间。事实上，获得干净、易于转化为酷炫可视化的数据集很可能要占用你超过一半的时间。现实世界的数据很少是纯净的，常常带有错误手动输入的粘性爪印，由于疏忽或解析错误导致整个字段缺失，和/或日期时间格式混乱。

为了本书，并为了提出一个真正有分量的挑战，我们的诺贝尔奖数据集是从维基百科上抓取的，这是一个由人工编辑、指南相当不正式的网站。从这个意义上说，数据必然是脏的——即使环境宽容得多，人类也会犯错。但即使是来自大型社交媒体网站官方 API 的数据，也常常是有缺陷的，存在缺失或不完整的字段、因无数次数据模式变更而留下的疤痕组织、故意错误输入等等。

因此，清洗数据是数据可视化工作者工作的一个基本部分，它会占用你本想用来做更酷事情的时间——这是一个极好的理由，让你真正擅长于此，并将那些苦差事的时间解放出来用于更有意义的追求。而擅长清洗数据的很大一部分在于选择正确的工具集，这就是`pandas`的用武之地。它是处理甚至相当大数据集的好方法，^(1) 熟练掌握它可以为你节省大量时间。这正是本章的切入点。

回顾一下，使用 Python 的`Scrapy`库（参见第 6 章）从维基百科抓取诺贝尔数据，产生了一系列如下形式的 JSON 对象：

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

本章的任务是在下一章我们用`pandas`探索它之前，将这个数组转化为尽可能干净的数据源。

脏数据有很多种形式，最常见的有：

*   重复条目/行

*   缺失字段

*   行错位

*   字段损坏

*   列中混合数据类型

我们现在将探测我们的诺贝尔奖数据是否存在这类异常。

首先，我们需要将 JSON 数据加载到`DataFrame`中，如前一章所示（参见“创建和保存 DataFrame”）。我们可以直接打开 JSON 数据文件：

```python
import pandas as pd

df = pd.read_json(open('data/nobel_winners_dirty.json'))
```

现在我们已经将抓取的脏数据放入了`DataFrame`，让我们对数据有一个大致的了解。

# 检查数据

`pandas`的`DataFrame`有许多方法和属性，可以快速概览其中包含的数据。最通用的是`info`，它给出了按列统计的数据条目数量的简洁摘要：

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

你可以看到一些字段缺少条目。例如，尽管我们的`DataFrame`有 1,052 行，但只有 1,040 个`gender`属性。还要注意方便的`memory_usage`——`pandas`的`DataFrame`存储在 RAM 中，因此随着数据集大小的增加，这个数字很好地指示了我们距离机器特定内存限制还有多近。

`DataFrame`的`describe`方法提供了相关列的便捷统计摘要：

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

如你所见，默认情况下只描述数值列。我们已经可以看到数据中的一个错误，最小年份是 1809 年，而第一个诺贝尔奖是在 1901 年颁发的，这是不可能的。

`describe`接受一个`include`参数，允许我们指定要评估的列数据类型（`dtype`）。除了`year`，我们诺贝尔奖数据集中的列都是对象，这是`pandas`默认的、通用的`dtype`，能够表示任何数字、字符串、日期时间等。示例 9-1 展示了如何获取它们的统计信息。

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

`include`参数是一个列`dtype`的列表（或单个项目），用于汇总。

从示例 9-1 的输出中可以收集到相当多的有用信息，例如有 59 个不同的国籍，其中美国以 350 人成为最大的群体。

一个有趣的细节是，在 1,044 个记录的出生日期中，只有 853 个是唯一的，这可能意味着很多事情。可能有些吉祥的日子有多位获奖者出生，或者，戴上我们的数据清洗帽子，更可能的情况是存在一些重复的获奖者，或者一些日期是错误的，或者只记录了年份。重复获奖者的假设通过观察得到证实：在 1,052 个姓名计数中，只有 998 个是唯一的。现在确实有少数多次获奖者，但不足以解释 54 个重复项。

`DataFrame`的`head`和`tail`方法提供了另一种快速感受数据的简便方法。默认情况下，它们显示前五行或后五行，但我们可以通过传递一个整数作为第一个参数来设置这个数字。示例 9-2 展示了在我们的诺贝尔`DataFrame`上使用`head`的结果。

##### 示例 9-2\. 采样 DataFrame 的前五行



```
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

这些行在 `born_in` 字段有条目，并且其姓名旁标有星号。

![2](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO2-2)

`date_of_death` 字段的时间格式与其他行不同。

示例 9-2 中的前五位获奖者展示了一些有用的信息。首先，我们看到第 1 行和第 2 行的姓名标有星号，并且在 `born_in` 字段有条目 ![1](img/1.png)。其次，请注意第 2 行的 `date_of_death` 时间格式与其他行不同，并且 `date_of_birth` 字段中同时存在月-日和日-月的时间格式 ![2](img/2.png)。这种不一致性是人工编辑数据的常见问题，尤其是日期和时间。我们稍后将看到如何用 pandas 修复它。

示例 9-1 显示 `born_in` 字段的对象计数为 1,052，表明没有空字段，但 `head` 显示只有第 1 行和第 2 行有内容。这表明缺失的字段是空字符串或空格，这两者在 pandas 中都算作数据。让我们将它们更改为不计入统计的 `NaN`，这将使数字更有意义。但首先，我们需要一点关于 pandas 数据选择的基础知识。

# 索引与 pandas 数据选择

在开始清理数据之前，让我们以诺贝尔奖数据集为例，快速回顾一下基本的 pandas 数据选择。

pandas 通过行和列进行索引。通常列索引由数据文件、SQL 表等指定，但正如上一章所示，我们可以在创建 DataFrame 时通过 `names` 参数传递列名列表来设置或覆盖这些索引。列索引可作为 DataFrame 属性访问：

```
# 我们的诺贝尔数据集的列
df.columns
Out: Index(['born_in', 'category', 'date_of_birth',
...
        'place_of_death', 'text', 'year'], dtype='object')
```

默认情况下，pandas 为行指定从零开始的整数索引，但我们可以通过在创建 DataFrame 时在 `index` 参数中传递列表，或之后直接设置 `index` 属性来覆盖它。更常见的是，我们希望使用 DataFrame 的一列或多列^(2)作为索引。我们可以使用 `set_index` 方法来实现。如果想返回默认索引，可以使用 `reset_index` 方法，如 示例 9-3 所示。

##### 示例 9-3\. 设置 DataFrame 的索引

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

将 DataFrame 的索引设置为其 name 列。将结果赋回给 `df`。

![2](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO3-2)

行现在按姓名索引。

![3](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO3-3)

将索引重置为整数。注意这次我们是原地修改。

![4](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO3-4)

索引现在是按整数位置。

### 注意

有两种方法可以更改 pandas DataFrame 或 Series：原地修改数据或分配一个副本。不能保证原地修改更快，而且方法链要求操作返回一个更改后的对象。通常，我使用 `df = df.foo(...)` 形式，但大多数修改方法都有一个 `inplace` 参数 `df.foo(..., inplace=True)`。

现在我们理解了行-列索引系统，让我们开始选择 DataFrame 的切片。

我们可以通过点表示法（名称中没有空格或特殊字符）或方括号表示法选择 DataFrame 的一列。让我们看看那个 `born_in` 列：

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

请注意，列选择返回一个 pandas Series，并保留了 DataFrame 的索引。

DataFrame 和 Series 共享相同的行/成员访问方法。`iloc` 按整数位置选择，`loc` 按标签选择。让我们使用 `iloc` 来获取 DataFrame 的第一行：

```
# 访问第一行
df.iloc[0]
Out:
name                                 César Milstein
born_in
category                             Physiology or Medicine
...

# 将索引设置为 'name' 并按姓名标签访问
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

标准的 Python 数组切片可用于 DataFrame 以选择多行：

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

基于条件表达式（例如，列 `value` 的值是否大于 `x`）选择多行的标准方法是创建一个布尔掩码并在选择器中使用它。让我们找出 2000 年之后的所有诺贝尔奖得主。首先，我们通过对每一行执行布尔表达式来创建掩码：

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

生成的布尔掩码与我们的 DataFrame 共享索引，可用于选择所有 `True` 行：



# 清洗数据

既然我们已经知道如何访问数据，现在让我们看看如何改进它，首先从我们在示例 9-2 中看到的看似空的`born_in`字段开始。如果我们查看`born_in`列的计数，它没有显示任何缺失的行，而如果有任何字段缺失或为`NaN`（非数字），它本应显示：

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

请注意，pandas 使用`dtype`对象存储所有类似字符串的数据。初步检查表明，该列是空字符串和国家名称字符串的混合体。我们可以通过使用`apply`方法将 Python [`type`函数](https://oreil.ly/jj9hY)映射到所有成员，然后按类型对结果列成员列表进行去重，来快速检查所有列成员是否都是字符串：

```
In [1]: set(df.born_in.apply(type))
Out[1]: {str}
```

这表明`born_in`列的所有成员都是`str`类型的字符串。现在，让我们将任何空字符串替换为空字段。

## 替换字符串

我们希望将这些空字符串替换为`NaN`，以防止它们被计数。^(3) pandas 的`replace`方法正是为此量身定制的，可以应用于整个 DataFrame 或单个 Series：

```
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

我们空的`''`字符串已被 NumPy 的`NaN`替换。

![2](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO6-2)

与空字符串不同，`NaN`字段不被计入统计。

在将空字符串替换为`NaN`后，我们得到`born_in`字段的真实计数为 142。

让我们将 DataFrame 中的所有空字符串替换为不被计入统计的`NaN`：

```
df.replace('', np.nan, inplace=True)
```

pandas 允许在列中进行复杂的字符串（和其他对象）替换（例如，允许你使用[正则表达式或 regexes](https://oreil.ly/KK3b2)，它们应用于整个 Series，通常是 DataFrame 列）。让我们看一个小例子，使用我们诺贝尔奖 DataFrame 中带星号标记的名称。

示例 9-2 显示我们的一些诺贝尔奖获得者名称带有星号，表示这些获奖者是按出生国而非获奖时所在国记录的：

```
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

让我们设定一个任务：通过移除星号并去除任何剩余的空白来清理这些名称。

pandas Series 有一个方便的`str`成员，它提供了许多有用的字符串方法来操作数组。让我们用它来检查有多少带星号的名称：

```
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

我们对`name`列使用了`str`的`contains`方法。注意我们必须转义星号（`'\*'`），因为这是一个正则表达式字符串。然后将布尔掩码应用于我们的诺贝尔奖 DataFrame，并列出结果名称。

![2](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO7-2)

我们 1,052 行中有 142 行的名称包含`*`。

为了清理名称，让我们将星号替换为空字符串，并去除结果名称中的任何空白：

```
df.name = df.name.str.replace('*', '', regex=True) 
# 去除名称中的空白
df.name = df.name.str.strip()
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO8-1)

移除名称字段中的所有星号并将结果返回给 DataFrame。注意我们必须显式地将`regex`标志设置为`True`。

快速检查显示名称现在是干净的：

```
df[df.name.str.contains('\*')]
Out:
Empty DataFrame
```

pandas Series 拥有数量惊人的字符串处理函数，使你能够搜索和调整字符串列。你可以在[API 文档](https://oreil.ly/2mCSZ)中找到完整的列表。

## 移除行

回顾一下，142 个拥有`born_in`字段的获奖者是重复的，他们在维基百科传记页面中既有出生国条目，也有获奖时所在国条目。虽然前者可以构成一个有趣可视化的基础，^(4) 但为了我们的可视化，我们希望每个奖项只被代表一次，因此需要从 DataFrame 中移除这些行。

我们希望创建一个新的 DataFrame，只包含那些`born_in`字段为`NaN`的行。你可能天真地认为比较`born_in`字段与`NaN`的条件表达式在这里会起作用，但根据定义，^(5) `NaN`的布尔比较总是返回`False`：

```
np.nan == np.nan
Out: False
```

因此，pandas 提供了专门的`isnull`方法来检查不被计入统计的（空）字段：

```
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

```
df = df.drop('born_in', axis=1) 
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO10-1)

`drop`接受一个标签或索引（或其列表）作为第一个参数，以及一个`axis`参数来指示行（`0`，默认值）或列（`1`）索引。

## 查找重复项

现在，快速的互联网搜索显示，截至 2015 年，有 889 个人和组织获得了诺贝尔奖。在剩余的 910 行中，我们仍然有一些重复项或异常需要处理。

pandas 有一个方便的`duplicated`方法用于查找匹配的行。它按列名或列名列表进行匹配。让我们按名称获取所有重复项的列表：

```
dupes_by_name = df[df.duplicated('name')] 
dupes_by_name.count()
Out:
...
year              46
dtype: int64
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO11-1)



`duplicated` 返回一个布尔数组，对于具有相同 `name` 字段的行，其首次出现的位置标记为 `True`。

现在，虽然有少数人多次获得诺贝尔奖，但并非 46 次，这意味着有 40 多位获奖者是重复的。鉴于我们抓取的维基百科页面按国家列出了获奖者，最可能的情况是获奖者被多个国家“认领”。

让我们看看一些在诺贝尔奖 DataFrame 中按姓名查找重复项的方法。其中一些方法效率不高，但这是演示几个 pandas 函数的好方法。

默认情况下，`duplicated` 将首次出现之后的所有重复项标记为（布尔值 `True`），但将 `keep` 选项设置为 `last` 会将重复行的首次出现标记为 `True`。通过使用布尔 *或*（`|`）组合这两个调用，我们可以获得完整的重复项列表：

```
all_dupes = df[df.duplicated('name')\
               | df.duplicated('name', keep='last')]
all_dupes.count()
Out:
...
year              92
dtype: int64
```

我们也可以通过测试 DataFrame 的行是否在重复姓名列表中来获取所有重复项。pandas 为此提供了一个方便的 `isin` 方法：

```
all_dupes = df[df.name.isin(dupes_by_name.name)] 
all_dupes.count()
Out:
...
year              92
dtype: int64
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO12-1)

`dupes_by_name.name` 是一个包含所有重复姓名的列 Series。

我们也可以使用 pandas 强大的 `groupby` 方法来查找所有重复项，该方法按列或列列表对 DataFrame 的行进行分组。它返回一个键值对列表，其中列值作为键，行列表作为值：

```
for name, rows in df.groupby('name'): 
    print('name: %s, number of rows: %d'%(name, len(rows)))

name: A. Michael Spence, number of rows: 1
name: Aage Bohr, number of rows: 1
name: Aaron Ciechanover, number of rows: 1
...
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO13-1)

`groupby` 返回一个（组名，组）元组的迭代器。

为了获取所有重复行，我们只需检查键返回的行列表的长度。任何大于一的长度都表示姓名重复。这里我们使用 pandas 的 `concat` 方法，它接受一个行列表的列表，并创建一个包含所有重复行的 DataFrame。使用 Python 列表构造函数来过滤具有多行的组：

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

通过过滤 `name` 行组，筛选出具有多行（即重复姓名）的组，创建一个 Python 列表。

# 达到相同目标的不同路径

对于像 pandas 这样的大型库，通常有多种方法可以实现相同的功能。对于像我们诺贝尔奖获奖者这样的小型数据集，任何一种方法都可以，但对于大型数据集，可能会有显著的性能影响。仅仅因为 pandas 会执行你的要求，并不意味着它一定是高效的。在幕后进行大量复杂的数据操作时，最好准备好灵活应对并警惕低效的方法。

## 数据排序

现在我们有了包含所有按姓名重复行的 `all_dupes` DataFrame，让我们用它来演示 pandas 的 `sort` 方法。

pandas 为 DataFrame 和 Series 类提供了复杂的 `sort` 方法，能够按多个列名进行排序：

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

首先按姓名排序 DataFrame，然后在这些子组内按分数排序。较旧的 pandas 版本使用 `sort`，现已弃用。

![2](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO15-2)

按字母升序排序姓名；按分数从高到低排序。

让我们按姓名对 `all_dupes` DataFrame 进行排序，然后查看姓名、国家和年份列：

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

此输出显示，正如预期的那样，一些获奖者在同一年被归因于两个不同的国家。它还揭示了一些其他异常情况。尽管玛丽·居里确实两次获得诺贝尔奖，但她在这里同时被列为法国和波兰国籍。^(7) 最公平的做法是在波兰和法国之间分配荣誉，同时确定使用单一的复合姓氏。我们还发现了第 960 行的异常年份 1809。西德尼·奥尔特曼既是重复项，又被错误地标记为 1990 年。

## 移除重复项

让我们开始移除刚刚识别出的重复项，并开始编写一个小型清洗函数。

### 提示

如果你知道数据集是稳定的，并且不打算再次运行任何清洗脚本，那么通过数字索引更改行是可以的。但是，如果像我们抓取的诺贝尔奖数据这种情况，你可能希望在更新的数据集上运行相同的清洗脚本，那么最好使用稳定的标识符（即，抓取姓名为 Marie Curie 且年份为 1911 的行，而不是索引 919）。

更改特定行的国家的一种更稳健的方法是使用稳定的列值来选择行，而不是其索引。这意味着如果索引值发生变化，清洗脚本仍然应该有效。因此，要将玛丽·居里 1911 年的奖项国家更改为法国，我们可以使用带有 `loc` 方法的布尔掩码来选择一行，然后将其国家列设置为法国。请注意，我们指定了波兰语 ł 的 Unicode：

```
df.loc[(df.name == 'Marie Sk\u0142odowska-Curie') &\
      (df.year == 1911), 'country'] = 'France'
```

除了更改玛丽·居里的国家，我们还想根据列值从 DataFrame 中移除或删除一些行。我们可以通过两种方式来完成：首先使用 DataFrame 的 `drop` 方法，它接受一个索引标签列表；或者创建一个新的 DataFrame，使用布尔掩码过滤我们想要删除的行。如果我们使用 `drop`，可以使用 `inplace` 参数来更改现有的 DataFrame。

在以下代码中，我们通过创建一个包含我们想要的单行（记住，索引标签是保留的）的 DataFrame，将该索引传递给 `drop` 方法，并就地更改 DataFrame，从而删除重复的西德尼·奥尔特曼行：

```
df.drop(df[(df.name == 'Sidney Altman') &\
 (df.year == 1990)].index,
    inplace=True)
```

另一种移除行的方法是使用相同的布尔掩码加上逻辑 *非*（`~`）来创建一个新的 DataFrame，其中包含除我们选择的行之外的所有行：

```
df = df[~((df.name == 'Sidney Altman') & (df.year == 1990))]
```

让我们将此更改和所有当前修改添加到一个 `clean_data` 方法中：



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

我们现在得到了一个混合体，其中包含有效的重复项（那些少数的多次诺贝尔奖得主）和具有双重国籍的条目。为了我们的可视化目的，我们希望每个奖项只计数一次，因此我们必须舍弃一半的双重国籍奖项。最简单的方法是使用 `duplicated` 方法，但由于我们是按国家字母顺序收集获奖者的，这将有利于那些首字母在字母表中靠前的国家。在没有进行大量研究和讨论的情况下，最公平的方法似乎是随机选择一个并舍弃它。有多种方法可以做到这一点，但最简单的是在使用 `drop_duplicates`（一个 pandas 方法，用于删除所有在首次出现后的重复行，或者在 `take_last` 参数设置为 `True` 时，删除所有在最后一次出现之前的重复行）之前，先随机化行的顺序。

NumPy 的 `random` 模块中有许多非常有用的方法，其中 `permutation` 非常适合随机化行索引。此方法接受一个值数组（或 pandas 索引）并对其进行洗牌。然后我们可以使用 DataFrame 的 `reindex` 方法来应用洗牌后的结果。请注意，我们删除了那些共享相同姓名和年份的行，这将保留那些在不同年份获奖的合法双重获奖者：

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

创建 `df` 索引的洗牌版本，并用它重新索引 `df`。

![2](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO17-2)

删除所有共享姓名和年份的重复项。

![3](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO17-3)

将索引恢复为按整数位置排序。

如果我们的数据整理成功，我们应该只剩下有效的重复项，即那些备受推崇的双重奖项得主。让我们列出剩余的重复项进行检查：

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

我们将第一个和最后一个重复项合并以获取全部。如果使用旧版本的 pandas，你可能需要使用参数 `take_last=True`。

快速的网络搜索显示，我们拥有正确的四位双重奖项得主。

假设我们已经捕获了不需要的重复项，^(10) 让我们继续处理数据的其他“脏”方面。

## 处理缺失字段

让我们通过计算 DataFrame 来看看在 *null* 字段方面的情况：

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

一个缺失的 category 字段

![2](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO19-2)

八个缺失的 gender 字段

我们似乎缺少一个 `category` 字段，这表明存在数据录入错误。如果你还记得，当我们抓取诺贝尔奖数据时，我们根据一个有效列表检查了类别（参见 示例 6-3）。其中一个似乎未能通过此检查。让我们通过获取 category 字段为 null 的行并显示其 name 和 text 列来找出是哪一个：

```
df[df.category.isnull()][['name', 'text']]
Out:
              name                            text
922  Alexis Carrel  Alexis Carrel , Medicine, 1912
```

我们保存了获奖者的原始链接文本，如你所见，Alexis Carrel 被列为获得诺贝尔 `Medicine` 奖，而它应该是 `Physiology or Medicine`。让我们现在纠正这一点：

```
...
df.loc[df.name == 'Alexis Carrel', 'category'] =\
 'Physiology or Medicine'
```

我们还缺少八位获奖者的 `gender`。让我们列出他们：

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

除了 Ragnar Granit，所有这些都是无性别的（缺少人员数据）机构。我们可视化的重点是个人获奖者，因此我们将移除这些机构，同时确定 Ragnar Granit 的性别^(11)：

```
...
def clean_data(df):
...
    df.loc[df.name == 'Ragnar Granit', 'gender'] = 'male'
    df = df[df.gender.notnull()] # 移除无性别条目
```

让我们通过对 DataFrame 进行另一次计数来看看这些更改的结果：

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

可能是因为 Hiroshi Amano 是一位非常近期（2014 年）的获奖者，他的出生日期无法被抓取。快速的网络搜索确定了 Amano 的出生日期，我们手动将其添加到 DataFrame：

```
...
    df.loc[df.name == 'Hiroshi Amano', 'date_of_birth'] =\
    '11 September 1960'
```

我们现在有 858 位个人获奖者。让我们进行最终计数，看看我们的状况：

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

关键字段 `category`、`date_of_birth`、`gender`、`country` 和 `year` 都已填充，其余统计数据也有大量数据。总而言之，有足够的干净数据来形成丰富可视化的基础。

现在，让我们通过使时间字段更易用来进行最后的润色。

## 处理时间和日期

目前，`date_of_birth` 和 `date_of_death` 字段由字符串表示。正如我们所看到的，维基百科非正式的编辑指南导致了多种不同的时间格式。我们原始的 DataFrame 在前 10 个条目中显示了令人印象深刻的格式多样性：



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

为了比较日期字段（例如，用获奖*年份*减去*出生日期*来计算获奖者的年龄），我们需要将它们转换为允许此类操作的格式。毫不奇怪，pandas 擅长解析混乱的日期和时间，默认将其转换为 NumPy 的 `datetime64` 对象，该对象拥有大量有用的方法和运算符。

要将时间列转换为 `datetime64`，我们使用 pandas 的 `to_datetime` 方法：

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

`errors` 参数默认值为 `ignore`，但我们希望标记错误。

默认情况下，`to_datetime` 会忽略错误，但在这里我们希望知道 pandas 是否无法解析某个 `date_of_birth`，以便我们有机会手动修复它。值得庆幸的是，转换过程没有报错。

在继续之前，让我们先修复 DataFrame 的 `date_of_birth` 列：

```
In: df.date_of_birth = pd.to_datetime(df.date_of_birth, errors='coerce')
```

对 `date_of_death` 字段运行 `to_datetime` 会引发一个 `ValueError`，而且这个错误信息没什么帮助，没有指明是哪个条目触发了它：

```
In [143]: pd.to_datetime(df.date_of_death, errors='raise')
--------------------------------------------------------------
ValueError                   Traceback (most recent call last)
...
    301     if arg is None:

ValueError: month must be in 1..12
```

一个简单的方法来查找错误日期是遍历我们的数据行，并捕获和显示任何错误。pandas 有一个方便的 `iterrows` 方法，它提供了一个行迭代器。结合 Python 的 `try-except` 块，这可以成功找到我们有问题的日期字段：

```
for i,row in df.iterrows():
    try:
        pd.to_datetime(row.date_of_death, errors='raise') 
    except:
        print(f"{row.date_of_death.ljust(30)}({row['name']}, {i})") 
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO21-1)

对单行运行 `to_datetime` 并捕获任何错误。

![2](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO21-2)

我们将死亡日期在宽度为 30 的文本列中左对齐，以使输出更易于阅读。pandas 行有一个遮罩 `Name` 属性，因此我们使用字符串键访问 `['name']`。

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

这很好地展示了协作编辑中可能出现的数据错误类型。

尽管最后一种方法有效，但每当你发现自己在遍历 pandas DataFrame 的行时，你应该停下来思考一下，尝试找到一种更好的方法，一种利用多行数组处理的方法，这是 pandas 效率的一个基本方面。

一种更好的查找错误日期的方法利用了 pandas 的 `to_datetime` 方法有一个 `coerce` 参数这一事实，如果设置为 `True`，它会将任何日期异常转换为 `NaT`（非时间），这是 `NaN` 的时间等价物。然后，我们可以基于 `NaT` 日期行从结果 DataFrame 创建一个布尔掩码，生成图 9-1：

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

通过检查强制转换失败的日期为 `NaT` 后是否为空值（`NaT`），为 `with_death_dates` 中的所有错误日期创建布尔掩码。对于较旧的 pandas 版本，你可能需要使用 `coerce=True`。

![dpj2 0901](img/dpj2_0901.png)

###### 图 9-1. 无法解析的日期字段

根据你想要的严格程度，这些可以手动更正或强制转换为 NumPy 的 `NaN` 时间等价物 `NaT`。我们有超过 500 个有效的死亡日期，这足以进行一些有趣的时间统计，因此我们将再次运行 `to_datetime` 并强制将错误设为空值：

```
df.date_of_death = pd.to_datetime(df.date_of_death,\
errors='coerce')
```

现在我们的时间字段已经是可用格式了，让我们添加一个字段来表示获奖者获得诺贝尔奖时的年龄。为了从新日期中获取年份值，我们需要使用 `DatetimeIndex` 方法告诉 pandas 它正在处理一个日期列。请注意，这给出了获奖年龄的粗略估计，可能会有一年的误差。对于下一章的数据可视化探索来说，这已经足够了：

```
df['award_age'] = df.year - pd.DatetimeIndex(df.date_of_birth)\
.year 
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO23-1)

将列转换为 `DatetimeIndex`，一个 `datetime64` 数据的 `ndarray`，并使用 `year` 属性。

让我们使用新的 `award_age` 字段来看看诺贝尔奖最年轻的获得者：

```
# 对于较旧的 pandas 版本，使用 +sort+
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

关于为女性教育而进行的行动主义，我建议阅读更多关于[马拉拉鼓舞人心的故事](https://oreil.ly/26szS)。

现在我们的日期字段已经是可操作的形式了，让我们来看一下完整的 `clean_data` 函数，它总结了本章的清理工作。

# 完整的 `clean_data` 函数

对于像抓取的维基百科数据集这样手动编辑的数据，你不太可能在第一次就捕获所有错误。因此，预计在数据探索阶段会发现一些问题。尽管如此，我们的诺贝尔奖数据集看起来已经非常可用。我们将宣布它足够干净，本章的工作到此完成。示例 9-4 展示了我们为实现这一清理壮举所采取的步骤。

##### 示例 9-4. 完整的诺贝尔奖数据集清理函数



## 添加出生地列

在清理获奖者数据框时，我们移除了`born_in`列（参见"移除行"）。正如我们将在下一章看到的，该列包含一些有趣的数据，可以与获奖者的国家（获奖来源国）相关联，讲述一两个有趣的故事。`clean_data`函数将`born_in`数据作为数据框返回。让我们看看如何将这些数据添加到我们刚刚清理好的数据框中。首先，我们将读取原始的、未处理的数据集，并应用我们的数据清洗函数：

```python
df = pd.read_json(open('data/nobel_winners_dirty.json'))
df_clean, df_born_in = clean_data(df)
```

现在，我们将通过移除星号、去除任何空白字符，然后按姓名移除任何重复行，来清理`df_born_in`数据框的姓名字段。最后，我们将数据框的索引设置为其姓名列：

```python
# 清理姓名列：'* Aaron Klug' -> 'Aaron Klug'
df_born_in.name = dfbi.name.str.replace('*', '', regex=False) 
df_born_in.name = dfbi.name.str.strip()
df_born_in.drop_duplicates(subset=['name'], inplace=True)
df_born_in.set_index('name', inplace=True)
```

我们现在有一个`df_born_in`数据框，可以按姓名进行查询：

```python
In: df_born_in['Eugene Wigner']
Out:
born_in                                                     Hungary
category                                                    Physics
...
year                                                           1963
Name: Eugene Wigner, dtype: object
```

现在，我们将编写一个小型 Python 函数，用于按姓名从我们的`df_born_in`数据框中返回`born_in`字段（如果存在），否则返回 NumPy 的`nan`：

```python
def get_born_in(name):
    try:
        born_in = df_born_in.loc[name]['born_in']
        # 我们将打印这些行作为健全性检查
        print('name: %s, born in: %s'%(name, born_in))
    except:
        born_in = np.nan
    return born_in
```

我们现在可以通过将此`get_born_in`函数应用于每一行（使用姓名字段），为主数据框创建一个`born_in`列：

```python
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

最后，让我们确保我们已成功地将`born_in`列添加到我们的数据框中：

```python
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

请注意，如果我们的诺贝尔奖得主中没有重复的姓名，我们可以通过简单地将`df`和`df_born_in`的索引设置为*姓名*并直接创建列来创建`born_in`列：

```python
# 如果索引中有重复的姓名，这将无法工作
In: df_wbi['born_in'] = df_born_in.born_in
Out:
...
ValueError: cannot reindex from a duplicate axis
```

对于大型数据集，使用`apply`可能效率不高，但它提供了一种非常灵活的方式来基于现有列创建新列。

## 合并数据框

此时，我们还可以创建一个合并的数据库，包含我们清理后的`winners`数据以及我们在"使用管道抓取文本和图像"中抓取的图像和传记数据集。这将提供一个很好的机会来演示 pandas 合并数据框的能力。以下代码展示了如何合并`df_clean`和传记数据集：

```python
# 将 Scrapy 传记数据读入数据框
df_winners_bios = pd.read_json(\
open('data/scrapy_nwinners_minibio.json'))

df_clean_bios = pd.merge(df_wbi, df_winners_bios,\
how='outer', on='link') 
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO26-1)

[pandas 的`merge`](https://oreil.ly/T3ujJ)接受两个数据框，并基于共享的列名（本例中为`link`）进行合并。`how`参数指定如何确定哪些键要包含在结果表中，其工作方式与 SQL 连接相同。在本例中，`outer`指定一个`FULL_OUTER_JOIN`。

合并两个数据框会导致合并数据集中出现冗余，行数超过 858 个获奖行：

```python
df_clean_bios.count()
Out:
award_age         1023
category          1023
...
bio_image          978
mini_bio          1086
```

我们可以通过使用`drop_duplicates`来移除任何共享`link`和`year`字段的行，从而轻松地移除这些冗余，前提是先移除任何没有`name`字段的行：

```python
df_clean_bios = df_clean_bios[~df_clean_bios.name.isnull()]\
.drop_duplicates(subset=['link', 'year'])
```

快速计数显示，我们现在拥有正确数量的获奖者，其中 770 人有图像，除一人外所有人都有`mini_bio`：

```python
df_clean_bios.count()
award_age         858
category          858
...
born_in           102
bio_image         770
mini_bio          857
dtype: int64
```

在我们清理数据集的同时，让我们看看哪位获奖者缺少`mini_bio`字段：

```python
df_clean_bios[df_clean_bios.mini_bio.isnull()]
Out:
...
                                            link        name  \
229  http://en.wikipedia.org/wiki/L%C3%AA_%C3...  Lê Ðức Thọ
...
```

结果发现是越南和平奖得主黎德寿的维基百科链接创建中存在 Unicode 错误。这可以手动修正。

`df_clean_bios`数据框包含我们从维基百科抓取的一系列图像 URL。我们不会使用这些 URL，并且它们必须转换为 JSON 才能保存到 SQL 中。让我们删除`images_url`列，以使我们的数据集尽可能整洁：

```python
df_clean_bios.drop('image_urls', axis=1, inplace=True)
```

现在我们的数据集已经清理并精简，让我们将其保存为几种方便的格式。

# 保存清理后的数据集

现在我们有了使用 pandas 进行后续探索所需的数据集，让我们将它们保存为数据可视化中普遍使用的两种格式：SQL 和 JSON。

```python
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

创建一个包含具有`born_in`字段的行的数据框。

![2](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO25-2)

在随机化行顺序后，从数据框中移除重复项。

![3](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO25-3)

将日期列转换为实用的`datetime64`数据类型。

![4](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO25-4)

我们返回一个删除了`born_in`字段的数据框；这些数据将在下一章提供有趣的可视化。



首先，我们将使用 pandas 便捷的 `to_json` 方法，将清洗后的 DataFrame（包含 `born_in` 字段和合并后的传记）保存为 JSON 文件：

```python
df_clean_bios.to_json('data/nobel_winners_cleaned.json',\
             orient='records', date_format='iso')
```

![1](img/#ch09.xhtml_co_cleaning_data_with_pandas_CO27-1)

我们将 `orient` 参数设置为 `records`，以存储行对象数组，并指定 `'iso'` 作为日期格式的字符串编码。

让我们将清洗后的 DataFrame 的副本保存到本地 *data* 目录中的 SQLite `nobel_prize` 数据库。我们将用它来演示第 13 章中的基于 Flask 的 RESTful Web API。三行 Python 代码和 DataFrame 的 `to_sql` 方法就能简洁地完成这项工作（更多详情请参阅 “SQL”）：

```python
import sqlalchemy

engine = sqlalchemy.create_engine(\
     'sqlite:///data/nobel_winners_clean.db')
df_clean_bios.to_sql('winners', engine, if_exists='replace')
```

让我们通过将内容读回 DataFrame 来确认数据库是否成功创建：

```python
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

清洗后的数据已存入数据库，我们准备好在下一章开始探索它了。

# 总结

在本章中，你学习了如何清洗一个相当混乱的数据集，生成的数据将更易于探索和处理。在此过程中，我们介绍了许多新的 pandas 方法和技术，以扩展上一章对 pandas 基础的介绍。

在下一章中，我们将使用新生成的数据集，开始了解诺贝尔奖获得者、他们的国家、性别、年龄，以及我们能找到的任何有趣的相关性（或缺乏相关性）。

^(1) *大*是一个非常相对的术语，但 pandas 几乎可以处理任何适合你计算机 RAM 内存的数据，而 DataFrame 就存储在其中。

^(2) pandas 使用 `MultiIndex` 对象支持多级索引。这提供了一种非常强大的方式来细化高维数据。详情请查阅 [pandas 文档](https://oreil.ly/itwDR)。

^(3) 默认情况下，pandas 使用 NumPy 的 `NaN`（非数字）浮点数来表示缺失值。

^(4) 一个有趣的可视化可能是绘制诺贝尔奖得主从其祖国迁移的图表。

^(5) 参见 IEEE 754 和 [Wikipedia](https://oreil.ly/5H3q2)。

^(6) 正如你将在下一章看到的，`born_in` 字段包含了一些关于诺贝尔奖得主迁移的有趣信息。我们将在本章末尾看到如何将这些数据添加到清洗后的数据集中。

^(7) 虽然法国是居里的入籍国，但她保留了波兰公民身份，并以她的祖国命名了她发现的第一个放射性同位素 *钋*。

^(8) 一些用户认为此类警告是保姆式的偏执。参见 [Stack Overflow](https://oreil.ly/b7G9r) 上的讨论。

^(9) 可以使用 `pd.options.mode.chained_assignment = None # default=`*`warn`* 来关闭它们。

^(10) 根据数据集的不同，清洗阶段不太可能捕获所有违规项。

^(11) 尽管 Granit 的性别在人员数据中未指定，但他的 [Wikipedia 传记](https://oreil.ly/PxUns) 使用了男性代词。

# 第 10 章 使用 Matplotlib 可视化数据

作为数据可视化者，掌握数据的最佳方法之一是使用各种图表和绘图进行交互式可视化，这些图表和绘图经过演变，用于总结和提炼数据集。传统上，这个探索阶段的成果会以静态图表呈现，但越来越多地被用来构建更具吸引力的交互式网页图表，例如你可能见过的酷炫 D3 可视化（我们将在第五部分构建其中一个）。

Python 的 Matplotlib 及其扩展库（如专注于统计的 seaborn）构成了一个成熟且高度可定制的绘图生态系统。Matplotlib 绘图可以被 IPython（Qt 和 notebook 版本）交互式使用，提供了一种非常强大且直观的方式来发现数据中的有趣点。在本章中，我们将介绍 Matplotlib 及其优秀的扩展库之一 seaborn。

# pyplot 和面向对象的 Matplotlib

Matplotlib 可能会让人感到困惑，尤其是当你开始随意浏览网上的示例时。主要的复杂因素在于有两种主要的绘图方式，它们足够相似以至于容易混淆，但又足够不同以至于会导致许多令人沮丧的错误。第一种方式使用全局状态机直接与 Matplotlib 的 `pyplot` 模块交互。第二种面向对象的方法使用更熟悉的图形和坐标轴类的概念来提供一种编程替代方案。我将在接下来的部分澄清它们的区别，但作为一个粗略的经验法则，如果你正在交互式地处理单个图表，`pyplot` 的全局状态是一个方便的捷径。对于所有其他情况，使用面向对象的方法显式声明你的图形和坐标轴是有意义的。

# 启动交互式会话

我们将使用 [Jupyter notebook](https://jupyter.org) 进行交互式可视化。使用以下命令启动会话：

```bash
$ jupyter notebook
```

然后你可以在 IPython 会话中使用 [Matplotlib 魔术命令](https://oreil.ly/KhWbX)之一来启用交互式 Matplotlib。单独使用 `%matplotlib` 将使用默认的 GUI 后端创建绘图窗口，但你可以直接指定后端。以下命令应适用于标准和 Qt 控制台 IPython：^(1)

```python
%matplotlib [qt | osx | wx ...]
```

要在 notebook 或 Qt 控制台中获取内联图形，你可以使用 `inline` 指令。请注意，使用内联绘图时，创建后无法修改它们，这与独立的 Matplotlib 窗口不同：

```python
%matplotlib inline
```

无论你是交互式使用 Matplotlib 还是在 Python 程序中使用，你都会使用类似的导入：

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

### 注意

你会发现许多 Matplotlib 示例使用 `pylab`。`pylab` 是一个便捷模块，它在一个命名空间中批量导入 `matplotlib.pyplot`（用于绘图）和 NumPy。`pylab` 现在基本已弃用，即使没有弃用，我仍然建议避免使用这个命名空间，而是显式地导入 `pyplot` 和 `numpy`。

虽然 NumPy 和 pandas 不是强制性的，但 Matplotlib 被设计为与它们良好协作，能够处理 NumPy 数组，并因此也能处理 pandas Series。

创建内联绘图的能力是愉快地与 Matplotlib 交互的关键，我们在 IPython 中通过以下“魔术”^(2) 指令实现这一点：

```python
In [0]: %matplotlib inline
```



你的 Matplotlib 图表现在将被插入到你的 IPython 工作流中。这适用于 Qt 和 notebook 版本。在 notebook 中，图表会被整合到活动单元格中。

# 修改图表

在内联模式下，当 Jupyter notebook 单元格或（多行）输入运行后，绘图上下文会被刷新。这意味着你无法使用 `gcf`（获取当前图形）方法来更改先前单元格或输入中的图表，而必须在一个新的输入/单元格中重复所有绘图命令，并包含任何添加或修改。

# 使用 pyplot 的全局状态进行交互式绘图

`pyplot` 模块提供了一个你可以交互式操作的全局状态。^(3) 这旨在用于交互式数据探索，在创建简单图表（通常包含单个图形）时效果最佳。`pyplot` 很方便，你将看到的许多示例都使用它，但对于更复杂的绘图，Matplotlib 的面向对象 API（我们稍后会看到）就显得尤为重要。在演示全局绘图的使用之前，让我们借助 pandas 有用的 `period_range` 方法创建一些要显示的随机数据：

```python
from datetime import datetime

x = pd.period_range(datetime.now(), periods=200, freq='d')
x = x.to_timestamp().to_pydatetime() 
y = np.random.randn(200, 3).cumsum(0) 
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO1-1)

创建一个包含 200 个日（`d`）元素的 pandas `datetime` 索引，从当前时间（`datetime.now()`）开始。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO1-2)

将 `datetime` 索引转换为 Python `datetimes`。

![3](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO1-3)

创建三个 200 元素的随机数组，沿 0 轴求和。

我们现在有一个包含 200 个时间槽的 y 轴，以及三个用于互补 x 值的随机数组。这些作为单独的参数传递给 `(line)plot` 方法：

```python
plt.plot(x, y)
```

这给出了如图 10-1 所示的、并非特别引人注目的图表。注意 Matplotlib 如何自然地处理多维 NumPy 线数组。

![dpj2 1001](img/dpj2_1001.png)

###### 图 10-1\. 默认线图

尽管 Matplotlib 的默认设置普遍认为不够理想，但其优势之一在于你可以进行大量的自定义。这就是为什么存在一个丰富的图表库生态系统，它们用更好的默认设置、更具吸引力的配色方案等来封装 Matplotlib。让我们通过使用原生 Matplotlib 来定制我们的默认图表，看看其中一些自定义操作。

## 配置 Matplotlib

Matplotlib 提供了广泛的[配置](https://oreil.ly/IbgVA)，可以在 [`matplotlibrc` 文件](https://oreil.ly/knyiZ)中指定，也可以通过类似字典的 `rcParams` 变量动态指定。这里我们更改绘图线条的宽度和默认颜色：

```python
import matplotlib as mpl
mpl.rcParams['lines.linewidth'] = 2
mpl.rcParams['lines.color'] = 'r' # red
```

你可以在[主站点](https://oreil.ly/LBqxb)找到一个示例 `matplotlibrc` 文件。

除了使用 `rcParams` 变量，你还可以使用 `gcf`（获取当前图形）方法来获取当前活动的图形并直接操作它。

让我们看一个配置的小例子，设置当前图形的大小。

## 设置图形大小

如果你的图表默认可读性差或宽高比不理想，你会想要更改其大小。默认情况下，Matplotlib 使用英寸作为其绘图大小。考虑到 Matplotlib 可以保存到的众多后端（通常基于矢量图形），这是合理的。这里我们展示两种使用 `pyplot` 将图形大小设置为八乘四英寸的方法，分别使用 `rcParams` 和 `gcf`：

```python
# 两种将图形大小设置为 8x4 英寸的方法
plt.rcParams['figure.figsize'] = (8,4)
plt.gcf().set_size_inches(8, 4)
```

## 使用点，而非像素

Matplotlib 使用点（points），而非像素（pixels）来测量其图形的大小。这是印刷质量出版物公认的度量标准，而 Matplotlib 被用于提供出版物质量的图像。

默认情况下，一个点大约是 1/72 英寸宽，但 Matplotlib 允许你通过更改任何生成图形的每英寸点数（dpi）来调整此值。这个数字越高，图像质量越好。对于在 IPython 会话期间交互式显示的内联图形，分辨率通常是用于生成图表的后端引擎（例如 Qt、WxAgg、tkinter）的产物。有关后端的解释，请参阅 [Matplotlib 文档](https://oreil.ly/4ENnG)。

## 标签和图例

图 10-1 除了其他内容外，还需要告诉我们这些线条的含义。Matplotlib 有一个方便的图例框用于线条标记，与 Matplotlib 的大多数功能一样，它具有高度的可配置性。标记我们的三条线涉及一点间接性，因为 `plot` 方法只接受一个标签，该标签应用于生成的所有线条。有用的是，`plot` 命令返回所有创建的 `Line2D` 对象。这些对象可以被 `legend` 方法用来设置单独的标签。

因为这个图表将以黑白形式出现（如果你阅读的是本书的印刷版），我们需要一种方法来区分线条，而不仅仅是默认颜色。使用 Matplotlib 做到这一点的最简单方法是按顺序创建线条，指定 *x* 和 *y* 值以及线条样式。^(4) 我们将使我们的线条样式为实线 (-)、虚线 (--) 和点划线 (-.)。注意 NumPy 列索引的使用（参见图 7-1）：

```python
#plots = plt.plot(x,y)
plots = plt.plot(x, y[:,0], '-', x, y[:,1], '--', x, y[:,2], '-.')
plots
Out:
[<matplotlib.lines.Line2D at 0x9b31a90>,
 <matplotlib.lines.Line2D at 0x9b4da90>,
 <matplotlib.lines.Line2D at 0x9b4dcd0>]
```

[`legend` 方法](https://oreil.ly/2hEMc)可以设置标签、建议图例框的位置，并配置许多其他内容：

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

这里我们调整图例的字体属性。^(5)

## 标题和坐标轴标签

添加标题和坐标轴标签非常简单：

```python
plt.title('Random trends')
plt.xlabel('Date')
plt.ylabel('Cum. sum')
```

你可以使用 `figtext` 方法添加一些文本：^(6)

```python
plt.figtext(0.995, 0.01, 
            '© Acme designs 2022',
            ha='right', va='bottom') 
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO3-1)

文本相对于图形大小的位置。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO3-2)

水平（`ha`）和垂直（`va`）对齐。

完整代码见示例 10-1，生成的图表见图 10-2。

##### 示例 10-1\. 自定义线图



```
plots = plt.plot(x, y[:,0], '-', x, y[:,1], '--', x, y[:,2], '-.')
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

这将为图表添加一个点状网格，标记坐标轴刻度。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO4-2)

[`tight_layout` 方法](https://oreil.ly/roH2Z) 应能确保你所有的绘图元素都位于图表框内。否则，你可能会发现刻度标签或图例被截断。

![dpj2 1002](img/dpj2_1002.png)

###### 图 10-2\. 自定义折线图

我们在 示例 10-1 中使用了 `tight_layout` 方法，以防止绘图元素被遮挡或截断。已知 `tight_layout` 在某些系统上（特别是 macOS）会引起问题。如果你遇到任何问题，这个 [问题讨论帖](https://oreil.ly/qGONZ) 可能会有所帮助。目前，最好的建议是在当前图形上使用 `set_tight_layout` 方法：

```
plt.gcf().set_tight_layout(True)
```

## 保存你的图表

Matplotlib 的一个亮点在于保存你的绘图，它提供了多种输出格式。^(7) 可用的格式取决于可用的后端，但通常支持 PNG、PDF、PS、EPS 和 SVG。PNG 代表可移植网络图形，是分发网络图像最流行的格式。其他格式是基于矢量的，可以平滑缩放而不会出现像素化伪影。对于高质量的打印工作，这可能是你想要的。

保存就像这样简单：

```
plt.tight_layout() # force plot into figure dimensions
plt.savefig('mpl_3lines_custom.svg')
```

你可以使用 `format="svg"` 显式设置格式，但 Matplotlib 能识别 *.svg* 后缀。为避免标签被截断，请使用 `tight_layout` 方法。^(8)

# 图形与面向对象的 Matplotlib

如上所示，交互式地操作 `pyplot` 的全局状态对于快速数据草图和单图工作效果很好。然而，如果你想对图表有更多控制，Matplotlib 的图形和坐标轴面向对象（OO）方法是可行之道。你看到的大多数更高级的绘图演示都是这样完成的。

本质上，使用面向对象的 Matplotlib，我们处理的是一个图形，你可以将其视为一个绘图画布，其中嵌入了一个或多个坐标轴（或绘图）。图形和坐标轴都有可以独立指定的属性。从这个意义上说，前面讨论的交互式 `pyplot` 路径是在全局图形的单个坐标轴上绘图。

我们可以通过使用 `pyplot` 的 `figure` 方法来创建一个图形：

```
fig = plt.figure(
          figsize=(8, 4), # figure size in inches
          dpi=200, # dots per inch
          tight_layout=True, # fit axes, labels, etc. to canvas
          linewidth=1, edgecolor='r' # 1 pixel wide, red border
          )
```

如你所见，图形与全局 `pyplot` 模块共享一部分属性。这些属性可以在创建图形时设置，也可以通过类似的方法设置（即 `fig.text()` 与 `plt.fig_text()` 相对）。每个图形可以有多个坐标轴，每个坐标轴类似于单个全局绘图状态，但具有显著优势：一个图形上可以存在多个坐标轴，每个坐标轴都有独立的属性。

## 坐标轴与子图

`figure.add_axes` 方法允许精确控制坐标轴在图形中的位置（例如，使你能够将一个较小的绘图嵌入主图中）。绘图元素的定位使用 0 → 1 坐标系，其中 1 是图形的宽度或高度。你可以使用四元素列表或元组来指定左下角和右上角的边界：

```
# h = height, w = width
fig.add_axes([0.2, 0.2, #[bottom(h*0.2), left(w*0.2),
              0.8, 0.8])# top(h*0.8), right(w*0.8)]
```

示例 10-2 展示了使用我们的随机测试数据将较小的坐标轴插入较大坐标轴所需的代码。结果如 图 10-3 所示。

##### 示例 10-2\. 使用 `figure.add_axes` 插入绘图

```
fig = plt.figure(figsize=(8,4))
# --- Main Axes
ax = fig.add_axes([0.1, 0.1, 0.8, 0.8])
ax.set_title('Main Axes with Insert Child Axes')
ax.plot(x, y[:,0]) 
ax.set_xlabel('Date')
ax.set_ylabel('Cum. sum')
# --- Inserted Axes
ax = fig.add_axes([0.15, 0.15, 0.3, 0.3])
ax.plot(x, y[:,1], color='g') # 'g' for green
ax.set_xticks([]); 
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO5-1)

这选择了我们随机 NumPy y 数据的第一列。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO5-2)

移除了我们嵌入式绘图的 x 刻度和标签。

尽管 `add_axes` 为我们微调图表外观提供了很大空间，但大多数时候 Matplotlib 的内置网格布局系统让事情变得简单得多。^(9) 最简单的选项是使用 `figure.subplots`，它允许你指定等大小绘图的行-列布局。如果你想要一个包含不同大小绘图的网格，`gridspec` 模块是你的首选。

![dpj2 1003](img/dpj2_1003.png)

###### 图 10-3\. 使用 `figure.add_axes` 插入的绘图

不带参数调用 `subplots` 会返回一个带有单个坐标轴的图形。这在用法上最接近于使用 “使用 pyplot 的全局状态进行交互式绘图” 中所示的 `pyplot` 状态机。示例 10-3 展示了与 示例 10-1 中的 `pyplot` 演示等效的图形和坐标轴，生成了 图 10-2 中的图表。注意图形和坐标轴的“设置器”方法的使用。

##### 示例 10-3\. 使用单个图形和坐标轴绘图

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

调用 `subplots` 并指定行数 (`nrows`) 和列数 (`ncols`) 的参数（如 示例 10-4 所示）允许多个绘图放置在网格布局上（结果见 图 10-4）。`subplots` 调用返回图形和一个坐标轴数组，按行-列顺序排列。在示例中，我们指定了一列，因此 `axes` 是一个包含三个堆叠坐标轴的单维数组。

##### 示例 10-4\. 使用子图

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

我们希望共享 x 轴和 y 轴，自动调整限制以便于比较。

![3](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO6-3)



将 y 切换为行-列模式，并将线条数据、标签和线条颜色打包在一起。

![4](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO6-4)

为共享的 x 轴的最后一行添加标签。

![dpj2 1004](img/dpj2_1004.png)

###### 图 10-4\. 三个子图

我们利用 Python 方便的 `zip` 方法来生成三个包含线条数据的字典。[`zip`](https://oreil.ly/G8YGh) 接受长度为 *n* 的列表或元组，并返回 *n* 个列表，这些列表通过按顺序匹配元素形成：

```
letters = ['a', 'b']
numbers = [1, 2]
zip(letters, numbers)
Out:
[('a', 1), ('b', 2)]
```

在 `for` 循环中，我们使用 `enumerate` 来提供一个索引 `i`，我们用它来按行选择一个坐标轴，并使用我们打包好的 `labelled_data` 来提供绘图属性。

注意在 示例 10-4 (2) 中 `subplots` 调用中指定的共享 x 轴和 y 轴。这使得三个图表的比较变得容易，尤其是在现在已归一化的 y 轴上。为了避免冗余的 x 轴标签，我们只在最后一行调用 `set_xlabel`，使用 Python 方便的负索引。

既然我们已经介绍了 IPython 和 Matplotlib 交互的两种方式——使用全局状态（通过 `plt` 访问）和面向对象的 API，让我们来看一些你将用于探索数据集的常见图表类型。

### 图表类型

除了刚刚演示的折线图，Matplotlib 还提供了多种图表类型。我现在将演示一些在探索性数据可视化中常用的图表。

## 柱状图

朴素的柱状图是许多可视化数据探索的主力。与大多数 Matplotlib 图表一样，它有相当多的自定义选项。我们现在将介绍几个变体，让你了解其要点。

示例 10-5 中的代码生成了 图 10-5 中的柱状图。注意你必须指定自己的柱子和标签位置。这种灵活性深受 Matplotlib 核心用户的喜爱，而且相当容易掌握。尽管如此，这可能会变得乏味。在这里编写一些辅助方法是微不足道的，而且有许多库封装了 Matplotlib，使事情变得稍微更用户友好一些。正如我们将在 第 11 章 中看到的，pandas 内置的基于 Matplotlib 的绘图使用起来要简单得多。

##### 示例 10-5\. 一个简单的柱状图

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

我们为了演示目的硬编码了 x 值——通常你会希望动态计算范围。

![3](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO7-3)

这将刻度标签放置在柱子的中间。

![dpj2 1005](img/dpj2_1005.png)

###### 图 10-5\. 一个简单的柱状图

多组柱状图特别有用。在 示例 10-6 中，我们添加了一些更多的国家数据（一个虚构的 Barland），并使用 `subplots` 方法生成分组柱状图（参见 图 10-6）。我们再次手动指定柱子位置，添加了两个柱子组——这次使用 `ax.bar`。注意我们的坐标轴 x 限制会自动以合理的增量（0.5）重新缩放：

```
ax.get_xlim()
# Out: (-0.5, 3.5)
```

如果自动缩放没有达到预期效果，请使用相应的设置方法（在这种情况下是 `set_xlim`）。

##### 示例 10-6\. 创建分组柱状图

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

对于我们的两组柱子，宽度为 `1`，这个柱子宽度给出了 0.1 的柱子间距。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO8-2)

Matplotlib 支持标准的 HTML 颜色，接受十六进制值或颜色名称。

![3](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO8-3)

我们使用 `pad` 参数来指定图形周围的填充，作为字体大小的分数。

![4](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO8-4)

这将以 200 点每英寸的高分辨率保存图形。

![dpj2 1006](img/dpj2_1006.png)

###### 图 10-6\. 分组柱状图

使用水平柱状图通常很有用，特别是当有很多柱子和/或你使用刻度标签时，如果放在同一行，刻度标签可能会相互重叠。将 图 10-6 侧放很容易，只需要将 `bar` 方法替换为其水平对应方法 `barh`，并交换坐标轴标签和限制（参见 示例 10-7 和生成的图表 图 10-7）。

##### 示例 10-7\. 将 示例 10-6 转换为水平柱状图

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

要创建水平柱状图，我们使用 `barh` 代替 `bar`。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO9-2)

水平图表需要交换水平轴和垂直轴。

![dpj2 1007](img/dpj2_1007.png)

###### 图 10-7\. 将柱子侧放

在 Matplotlib 中实现堆叠柱状图很容易。^(10) 示例 10-8 将 图 10-6 转换为堆叠形式；图 10-8 显示了结果。诀窍是使用 `bar` 的 `bottom` 参数，将升高的柱子的底部设置为前一组的顶部。

##### 示例 10-8\. 将 示例 10-6 转换为堆叠柱状图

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

`foo_data` 和 `bar_data` 柱子组共享相同的 x 位置。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO10-2)



`bar_data` 组的底部是 `foo_data` 的顶部，从而形成堆叠条形图。

![dpj2 1008](img/dpj2_1008.png)

###### 图 10-8\. 堆叠条形图

## 散点图

另一种有用的图表是散点图，它接受二维点数组，并可设置点的大小、颜色等选项。

示例 10-9 展示了快速绘制散点图的代码，使用 Matplotlib 自动缩放 x 和 y 轴的范围。我们通过添加正态分布的随机数（标准差为 10）来创建一条带噪声的线。图 10-9 展示了生成的图表。

##### 示例 10-9\. 一个简单的散点图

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

`randn` 生成正态分布的随机数，我们将其缩放到 0 到 10 之间，然后加上一个依赖于 x 的值。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO11-2)

大小相等的 x 和 y 数组提供了点的坐标。

![dpj2 1009](img/dpj2_1009.png)

###### 图 10-9\. 一个简单的散点图

我们可以通过传递一个标记大小数组和一个颜色索引数组到当前默认的颜色映射表，来调整单个点的大小和颜色。有一点需要注意，可能会引起混淆：我们指定的是标记边界框的面积，而不是圆的直径。这意味着，如果我们想让点的直径加倍，必须将大小增加四倍。^(11) 在 示例 10-10 中，我们为简单的散点图添加了大小和颜色信息，生成了 图 10-10。

##### 示例 10-10\. 调整点的大小和颜色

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

这会为默认的颜色映射表生成 100 个介于 0 和 1 之间的随机颜色值。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO12-2)

我们使用幂运算符 `**` 对 2 到 10 之间的值（我们标记的宽度范围）进行平方。

![3](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO12-3)

我们使用 `alpha` 参数使我们的标记半透明。

![dpj2 1010](img/dpj2_1010.png)

###### 图 10-10\. 调整点的大小和颜色

# Matplotlib 颜色映射表

Matplotlib 提供了种类繁多的颜色映射表，选择合适的颜色映射表可以显著提升可视化质量。详情请参阅[颜色映射表文档](https://oreil.ly/g8Q9b)。

### 添加回归线

回归线是两个变量之间相关性的简单预测模型，在本例中即散点图的 x 和 y 坐标。这条线本质上是穿过图中各点的最佳拟合线，将其添加到散点图中是一种有用的数据可视化技术，也是演示 Matplotlib 和 NumPy 交互的好方法。

在 示例 10-11 中，NumPy 非常有用的 `polyfit` 函数被用来为 x 和 y 数组定义的点生成最佳拟合线的斜率和常数。然后，我们在与散点图相同的坐标轴上绘制这条线（参见 图 10-11）。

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

我们使用 NumPy 的一维 `polyfit` 来获取穿过我们随机点的最佳拟合线的斜率 (`m`) 和常数 (`c`)。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO13-2)

使用斜率和常数在散点图的坐标轴上绘制一条线（`y` = `mx` + `c`）。

![dpj2 1011](img/dpj2_1011.png)

###### 图 10-11\. 带回归线的散点图

在进行线性回归时，通常最好绘制置信区间。这可以基于点的数量和分布情况，给出拟合线可靠性的概念。置信区间可以通过 Matplotlib 和 NumPy 实现，但有点麻烦。幸运的是，有一个基于 Matplotlib 构建的库，它提供了用于统计分析和数据可视化的额外专用函数，并且在许多人看来，其外观比 Matplotlib 的默认设置要好得多。这个库就是 seaborn，我们现在就来快速了解一下。

# seaborn

有许多库将 Matplotlib 强大的绘图能力包装在更用户友好的界面中^(12)，并且对我们数据可视化者来说同样重要的是，它们能与 pandas 良好协作。

[Bokeh](https://bokeh.pydata.org/en/latest) 是一个以 Web 为导向的交互式可视化库，它生成浏览器渲染的输出，因此与 IPython notebook 配合得非常好。这是一项伟大的成就，其设计哲学与 D3 类似。^(13)

但是，对于那种需要感受数据并建议可视化的交互式、探索性数据可视化，我推荐 [seaborn](https://oreil.ly/b2RpH)。seaborn 通过一些强大的统计图扩展了 Matplotlib，并且与 PyData 技术栈集成良好，能与 NumPy、pandas 以及 SciPy 和 [statsmodels](https://oreil.ly/peqqT) 中的统计例程很好地协作。

seaborn 的一个优点是它没有隐藏 Matplotlib API，允许你使用 Matplotlib 广泛的工具来调整你的图表。从这个意义上说，它不是 Matplotlib 及其相关技能的替代品，而是一个非常令人印象深刻的扩展。

要使用 seaborn，只需扩展你标准的 Matplotlib 导入即可：

```
import numpy as np
import pandas as pd
import seaborn as sns # relies on matplotlib
import matplotlib as mpl
import matplotlib.pyplot as plt
```

Matplotlib 提供了多种绘图样式，可以通过调用 `use` 方法并传入样式键来调用。让我们将当前样式设置为 seaborn 的默认样式，它将为图表提供一个微妙的灰色网格：

```
matplotlib.style.use('seaborn')
```

你可以在 [Matplotlib 文档](https://oreil.ly/9RTub)中查看所有可用的样式及其视觉效果。

seaborn 的许多函数设计为接受 pandas DataFrame，允许你指定，例如，描述二维散点的列值。让我们使用 示例 10-9 中现有的 x 和 y 数组来创建一些虚拟数据：

```
data = pd.DataFrame({'dummy x':x, 'dummy y':y})
```

我们现在有了一些 `data`，其中包含 x (`'dummy x'`) 和 y (`'dummy y'`) 值的列。示例 10-12 演示了 seaborn 专用的线性回归图 `lmplot` 的使用，它生成了 图 10-12 中的图表。请注意，对于某些 seaborn 图，要调整图形大小，我们需要传递一个以英寸为单位的大小（高度）和一个宽高比（宽度/高度）。另请注意，seaborn 共享 `pyplot` 的全局上下文。

##### 示例 10-12\. 使用 seaborn 的线性回归图



```
data = pd.DataFrame({'dummy x':x, 'dummy y':y})
sns.lmplot(data=data, x='dummy x', y='dummy y', 
           height=4, aspect=2) 
plt.tight_layout() 
plt.savefig('mpl_scatter_seaborn.png') 
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO14-1)

`x` 和 `y` 参数指定了 DataFrame `data` 中定义绘图点坐标的列名。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO14-2)

要设置图形尺寸，我们提供以英寸为单位的高度和宽高比。这里我们将使用 2:1 的比例，以更好地适应本书的页面格式。

![3](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO14-3)

seaborn 共享 `pyplot` 的全局上下文，允许你像保存 Matplotlib 图形一样保存其图形。

![dpj2 1012](img/dpj2_1012.png)

###### 图 10-12\. 使用 seaborn 绘制的线性回归图

正如你对一个强调美观绘图的库所期望的那样，seaborn 允许大量的视觉自定义。让我们对图 10-12 的外观进行一些更改，并将置信区间调整为 68% 的[标准误差](https://oreil.ly/gOLOo)估计值（结果见图 10-13）：

```
sns.lmplot(data=data, x='dummy x', y='dummy y', height=4, aspect=2,
           scatter_kws={"color": "slategray"}, 
           line_kws={"linewidth": 2, "linestyle":'--', 
                     "color": "seagreen"},
           markers='D', 
           ci=68) 
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO15-1)

提供散点图组件的关键字参数，将点的颜色设置为石板灰。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO15-2)

提供线图组件的关键字参数，设置线宽和样式。

![3](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO15-3)

使用 Matplotlib 标记代码 `D` 将绘图标记设置为菱形。

![4](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO15-4)

我们设置了 68% 的置信区间，即标准误差估计值。

![dpj2 1013](img/dpj2_1013.png)

###### 图 10-13\. 自定义 seaborn 散点图

seaborn 提供了许多超越 Matplotlib 基本功能的有用绘图。让我们看看最有趣的一个，使用 seaborn 的 `FacetGrid` 来绘制多维数据的反射。

## FacetGrids

通常被称为“网格”或“格子”绘图，在数据集的不同子集上绘制同一图形的多个实例的能力，是获得数据鸟瞰图的好方法。大量信息可以在一个图中呈现，并且可以快速理解不同维度之间的关系。这种技术与 Edward Tufte 普及的[小多图](https://oreil.ly/Ck1fT)有关。

`FacetGrid` 要求数据采用 pandas DataFrame 的形式（参见“DataFrame”），并采用 ggplot2 的创建者 Hadley Wickham 所称的“整洁”形式，这意味着 DataFrame 中的每一列应该是一个变量，每一行是一个观测值。

让我们使用 seaborn 的测试数据集之一 Tips^(14) 来展示 `FacetGrid` 的实际应用。Tips 是一个小型数据集，显示了小费在不同维度（如星期几或顾客是否吸烟）上的分布。^(15) 首先，让我们使用 `load_dataset` 方法将 Tips 数据集加载到 pandas DataFrame 中：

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

要创建一个 `FacetGrid`，我们指定 `tips` DataFrame 和一个感兴趣的列，例如顾客的吸烟状态。此列将用于创建我们的绘图组。smoker 列中有两个类别（`'smoker=Yes'` 和 `'smoker=No'`），这意味着我们的 facet-grid 中将有两个图表。然后我们使用网格的 `map` 方法创建多个散点图，显示小费金额与总账单的关系：

```
g = sns.FacetGrid(tips, col="smoker", height=4, aspect=1)
g.map(plt.scatter, "total_bill", "tip") 
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO16-1)

`map` 接受一个绘图类（本例中为 `scatter`）和此散点图所需的两个（`tips`）维度。

这将生成图 10-14 中显示的两个散点图，每个吸烟状态一个，显示小费和总账单的相关性。

![dpj2 1014](img/dpj2_1014.png)

###### 图 10-14\. 使用散点图的 seaborn FacetGrid

我们可以通过指定散点图中使用的标记来包含 `tips` 数据的另一个维度。让我们为女性设置红色菱形，为男性设置蓝色方形：

```
pal = dict(Female='red', Male='blue')
g = sns.FacetGrid(tips, col="smoker",
                  hue="sex", hue_kws={"marker": ["D", "s"]}, 
                  palette=pal, height=4, aspect=1, )
g.map(plt.scatter, "total_bill", "tip", alpha=.4)
g.add_legend();
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO17-1)

为 `sex` 维度添加标记颜色（`hue`），使用菱形（`D`）和方形（`s`）形状，并使用我们的调色板（`pal`）将它们设置为红色和蓝色。

你可以在图 10-15 中看到生成的 `FacetGrid`。

![dpj2 1015](img/dpj2_1015.png)

###### 图 10-15\. 使用菱形和方形标记表示性别的散点图

我们可以使用行和列来按维度创建数据子集。结合两者，在 `regplot`^(16) 的帮助下，可以探索五个维度：

```
pal = dict(Female='red', Male='blue')
g = sns.FacetGrid(tips, col="smoker", row="time", 
                  hue="sex", hue_kws={"marker": ["D", "s"]},
                  palette=pal, height=4, aspect=1, )
g.map(sns.regplot, "total_bill", "tip", alpha=.4)
g.add_legend();
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO18-1)

添加一个时间行，按午餐和晚餐区分小费。

图 10-16 显示了四个 `regplot`，为女性和男性色调组生成了带有置信区间的线性回归模型拟合。绘图标题显示了所使用的数据子集，每行具有相同的时间和吸烟状态。

![dpj2 1016](img/dpj2_1016.png)

###### 图 10-16\. 可视化五个维度

我们可以使用在示例 10-12 中看到的 `lmplot` 来实现相同的效果，它封装了 `FacetGrid` 和 `regplot` 的功能以方便使用。以下代码生成图 10-16：

```
pal = dict(Female='red', Male='blue')
sns.lmplot(x="total_bill", y="tip", hue="sex",
           markers=["D", "s"], 
           col="smoker", row="time", data=tips, palette=pal,
           height=4, aspect=1
           );
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO19-1)

注意使用 `markers` 关键字，而不是我们在 `FacetGrid` 绘图中使用的 `kws_hue` 字典。

`lmplot` 提供了一种生成 `FacetGrid` `regplot` 的便捷方式，但 `FacetGrid` 的 `map` 允许你使用 seaborn 和 Matplotlib 图表的全部功能在维度子集上创建绘图。这是一种非常强大的技术，也是深入研究数据的好方法。

## PairGrids



PairGrid 是另一种相当酷的 seaborn 图表类型，它提供了一种快速评估多维数据的方法。与 FacetGrid 不同，你不需要将数据集划分为子集，然后通过指定维度进行比较。使用 PairGrid 时，数据集的所有维度都会在方形网格中进行两两比较。默认情况下，所有维度都会被比较，但你可以通过在声明 PairGrid 时向`vars`参数提供列表来指定哪些维度需要绘制。^(17)

让我们使用经典的鸢尾花数据集来演示这种两两比较的实用性，该数据集展示了一组包含三种鸢尾花物种成员的一些关键统计数据。首先，我们加载示例数据集：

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

为了按物种捕捉花瓣和花萼维度之间的关系，我们首先创建一个`PairGrid`对象，将其色调设置为`species`，然后使用其映射方法在成对网格的对角线内外创建图表，生成图 10-17 中的图表：

```
sns.set_theme(font_scale=1.5) 
g = sns.PairGrid(iris, hue="species") 
g.map_diag(plt.hist) 
g.map_offdiag(plt.scatter) 
g.add_legend();
```

![1](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO20-1)

使用 seaborn 的`set_theme`方法调整字体大小（完整可用调整列表请参阅[文档](https://oreil.ly/rSmrH)）。

![2](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO20-2)

设置标记和子条按物种着色。

![3](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO20-3)

在网格对角线上放置物种维度的直方图。

![4](img/#ch10.xhtml_co_visualizing_data_with_matplotlib_CO20-4)

使用标准散点图比较对角线外的维度。

![dpj2 1017](img/dpj2_1017.png)

###### 图 10-17\. 鸢尾花度量的 PairGrid 汇总

如图 10-17 所示，几行 seaborn 代码就能创建出一组信息丰富的图表，关联不同的鸢尾花指标。这种图表被称为[散点图矩阵](https://oreil.ly/UAJ8T)，是在多变量数据集中寻找变量对之间线性相关性的绝佳方式。目前，网格中存在冗余：例如，`sepal_width-petal_length`和`petal_length-septal_width`的图表。`PairGrid`让你有机会利用主对角线上方或下方的冗余图表来提供数据的不同视角。更多信息请查看[seaborn 文档中的一些示例](https://stanford.io/1YydS2V)。^(18)

本节我介绍了一些 seaborn 图表，在下一章探索我们的诺贝尔奖数据集时，你还会看到更多。但 seaborn 还有许多其他非常方便且功能强大的绘图工具，主要是统计性质的。如需进一步研究，我建议从[seaborn 主要文档](https://stanford.io/28L8ezk)开始。那里有一些很好的示例、文档完善的 API 和一些不错的教程，应该能补充你在本章学到的内容。

# 总结

本章介绍了 Matplotlib，Python 的绘图利器。这是一个庞大、成熟的库，拥有大量文档和活跃的社区。如果你有特定的定制需求，很可能已经有人提供了示例。我建议启动一个[Jupyter notebook](https://jupyter.org)，用数据集动手实践一下。

我们看到了 seaborn 如何通过一些有用的统计方法扩展 Matplotlib，并且它拥有许多人认为更优的美学效果。它还允许访问 Matplotlib 的图形和坐标轴内部结构，以便在需要时进行完全定制。

在下一章中，我们将使用 Matplotlib 和 pandas 来探索我们刚刚抓取和清理的诺贝尔数据集。我们将使用本章演示的一些图表类型，并看到一些有用的新图表。

^(1) 如果你在启动 GUI 会话时遇到错误，请尝试更改后端设置（例如，如果使用 macOS 且`%matplotlib qt`不起作用，请尝试`%matplotlib osx`）。

^(2) IPython 拥有大量此类函数，为标准 Python 解释器提供了许多有用的额外功能。请在[IPython 网站](https://oreil.ly/0gUSc)上查看它们。

^(3) 这是受[MATLAB](https://oreil.ly/sw9KZ)启发。

^(4) 你可以在[其文档](https://oreil.ly/iqlBE)中找到 Matplotlib 线条样式的详细信息。

^(5) 更多详情请参阅[文档](https://oreil.ly/upz5A)。

^(6) 详情请参阅[Matplotlib 网站](https://oreil.ly/oD0lN)。

^(7) 除了提供多种格式外，它还理解[LaTeX 数学模式](https://www.latex-project.org)，这是一种允许你在标题、图例等中使用数学符号的语言。这是 Matplotlib 深受学术界喜爱的原因之一，因为它能够生成期刊质量的图像。

^(8) 更多详情请访问[Matplotlib 网站](https://oreil.ly/GacYP)。

^(9) 方便的`tight_layout`选项假定网格布局的子图。

^(10) 堆叠条形图是否是理解数据分组的好方法值得商榷。请参阅[Solomon Messing 的博客](https://oreil.ly/nClO0)了解一个很好的讨论和一个“良好”使用的例子。

^(11) 设置标记大小，而不是宽度或半径，实际上是一个很好的默认设置，使其与我们试图反映的任何值成比例。

^(12) 人们普遍认为 Matplotlib 的默认设置并不理想，改进它们是任何封装库的简单胜利。

^(13) D3 和 Bokeh 都向经典可视化著作 Leland Wilkinson 的*图形语法*（Springer）致敬。

^(14) seaborn 有许多方便的数据集，你可以在[GitHub](https://oreil.ly/clELR)上找到它们。

^(15) Tips 数据集使用性别作为类别，而本书中的数据集使用了 gender。过去这两个词经常互换使用，但现在情况已非如此。请参阅这篇[耶鲁医学院文章](https://oreil.ly/P0zWt)了解解释。

^(16) `regplot`是回归图的缩写，等同于示例 10-12 中使用的`lmplot`。后者为了方便结合了`regplot`和 FacetGrid。

^(17) 还有`x_vars`和`y_vars`参数，使你能够指定非方形网格。

^(18) 对于好奇的人，[*bl.ocks.org*网站](https://oreil.ly/ox8VW)上有一个构建散点图矩阵的 D3 示例。

# 第 11 章\. 使用 pandas 探索数据



在上一章中，我们清理了从第 6 章维基百科抓取的诺贝尔奖数据集。现在，是时候开始探索我们这个崭新的数据集了，寻找有趣的模式、值得讲述的故事，以及其他任何可以构成有趣可视化基础的内容。

首先，让我们试着清空思绪，仔细审视手头的数据，以大致了解可能建议的可视化形式。示例 11-1 展示了诺贝尔奖数据集的形式，包含分类、时间和地理数据。

##### 示例 11-1\. 我们清理后的诺贝尔奖数据集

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
 ]
```

示例 11-1 中的数据暗示了许多我们可能想要探究的*故事*，其中包括：

*   获奖者中的性别差异

*   国家趋势（例如，哪个国家在经济学领域获得的奖项最多）

*   关于个别获奖者的细节，例如他们获奖时的平均年龄或预期寿命

*   使用`born_in`和`country`字段，从出生地到归化国的地理旅程

这些探究方向构成了后续章节的基础，我们将通过向数据集提问来深入探究，例如“除了居里夫人，还有多少女性获得了诺贝尔物理学奖？”，“哪些国家的人均获奖数量最多，而非绝对数量？”，以及“奖项的国家分布是否存在历史趋势，即从旧的（科学）世界（欧洲大国）到新的（美国和新兴亚洲国家）的权力更迭？”。在开始我们的探索之前，让我们准备好工具并加载诺贝尔奖数据集。

# 开始探索

要开始我们的探索，让我们从命令行启动一个 Jupyter 笔记本：

```
$ jupyter notebook
```

我们将使用*魔法*命令`matplotlib`来启用内联绘图：

```
%matplotlib inline
```

然后导入标准的数据探索模块集合：

```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import json
import matplotlib
import seaborn as sns
```

现在，我们将对绘图参数和图表的整体外观进行一些调整。请确保在调整图形大小、字体等*之前*更改样式：

```
matplotlib.style.use('seaborn') 

plt.rcParams['figure.figsize'] = (8, 4) 
plt.rcParams['font.size'] = '14'
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO1-1)

我们将使用 seaborn 主题来绘制图表，可以说它比 Matplotlib 的默认主题更具吸引力。

![2](img/#ch11.xhtml_co_exploring_data_with_pandas_CO1-2)

将默认绘图大小设置为八英寸乘四英寸。

在第 9 章的结尾，我们将清理后的数据集保存为 JSON 文件。让我们将清理后的数据加载到 pandas DataFrame 中，准备开始探索。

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

请注意，我们的出生日期和死亡日期列具有 pandas 的标准数据类型`object`。为了进行日期比较，我们需要将它们转换为日期时间类型`datetime64`。我们可以使用 pandas 的[`to_datetime`方法](https://oreil.ly/jjcoR)来实现此转换：

```
df.date_of_birth = pd.to_datetime(df.date_of_birth)
df.date_of_death = pd.to_datetime(df.date_of_death)
```

运行`df.info()`现在应该显示两个日期时间列：

```
df.info()

...
date_of_birth     858 non-null datetime64[ns, UTC] 
date_of_death     559 non-null datetime64[ns, UTC]
...
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO2-1)

[UTC](https://oreil.ly/ZzSOR)（协调世界时）是世界调节时钟和时间的主要时间标准。几乎总是希望遵循此标准进行工作。

`to_datetime`通常无需额外参数即可工作，如果给定非基于时间的数据，它应该会抛出错误，但值得检查转换后的列以确保无误。在我们的诺贝尔奖数据集的情况下，一切检查无误。

## 使用 pandas 绘图

pandas Series 和 DataFrame 都具有集成的绘图功能，它封装了最常见的 Matplotlib 图表，我们在上一章中探索了其中一些。这使得在与 DataFrame 交互时，可以轻松获得快速的可视化反馈。如果你想可视化一些更复杂的内容，pandas 容器可以与原生 Matplotlib 很好地配合。你也可以使用标准的 Matplotlib 自定义来调整 pandas 生成的图表。

让我们看一个 pandas 集成绘图的例子，从诺贝尔奖获奖性别差异的基本图表开始。众所周知，诺贝尔奖在性别之间的分配是不平等的。让我们通过对*gender*类别使用条形图来快速感受这种差异。示例 11-2 生成了图 11-1，显示了巨大的差异，在我们的数据集中，男性获得了 858 个奖项中的 811 个。

##### 示例 11-2\. 使用 pandas 的集成绘图查看性别差异

```
by_gender = df.groupby('gender')
by_gender.size().plot(kind='bar')
```

![dpj2 1101](img/dpj2_1101.png)

###### 图 11-1\. 按性别划分的奖项数量

在示例 11-2 中，由性别组的`size`方法生成的 Series 具有自己的集成`plot`方法，该方法将原始数字转换为图表：

```
by_gender.size()
Out:
gender
female     47
male      811
dtype: int64
```

除了默认的折线图外，pandas 的`plot`方法接受一个`kind`参数，用于选择其他可能的图表类型。其中更常用的有：

*   `bar`或`barh`（*h*代表水平）用于条形图

*   `hist`用于直方图

*   `box`用于箱线图

*   `scatter`用于散点图

你可以在[文档](https://oreil.ly/Zeo9f)中找到 pandas 集成图表的完整列表，以及一些以 DataFrame 和 Series 作为参数的 pandas 绘图函数。

让我们扩展对性别差异的调查，并开始扩展我们的绘图知识。

# 性别差异

让我们按奖项类别分解图 11-1 中显示的性别数字。pandas 的`groupby`方法可以接受一个列列表进行分组，每个组可以通过多个键访问：

```
by_cat_gen = df.groupby(['category','gender'])

by_cat_gen.get_group(('Physics', 'female'))[['name', 'year']] 
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO3-1)

使用`category`和`gender`键获取一个组：



```
Out:
                       name  year
269    Maria Goeppert-Mayer  1963
612  Marie Skłodowska-Curie  1903
```

使用`size`方法获取这些分组的大小，会返回一个带有`MultiIndex`的 Series，该索引按类别和性别对值进行标记：

```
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

我们可以直接绘制这个多索引 Series，使用`hbar`作为`kind`参数来生成水平条形图。以下代码生成图 11-2。

```
by_cat_gen.size().plot(kind='barh')
```

![dpj2 1102](img/dpj2_1102.png)

###### 图 11-2. 绘制多键分组

图 11-2 有点粗糙，使得比较性别差异比应有的更困难。让我们着手改进图表，使这些差异更清晰。

## 展开分组

图 11-2 即使改进了条形的排序，也不是最容易阅读的图表。幸运的是，pandas Series 有一个很酷的`unstack`方法，它接受多个索引——在这种情况下是性别和类别——并分别用它们作为列和索引来创建一个新的 DataFrame。绘制这个 DataFrame 会得到一个更可用的图表，因为它按性别比较了获奖次数。以下代码生成图 11-3：

```
by_cat_gen.size().unstack().plot(kind='barh')
```

![dpj2 1103](img/dpj2_1103.png)

###### 图 11-3. 展开的分组大小 Series

图 11-3 显示了男性和女性获奖数量之间的巨大差异。让我们通过使用 pandas 生成一个显示每个类别中女性获奖者百分比的图表，使数据更具体一些。我们还将按获奖数量对类别条进行排序。

首先，我们将`by_cat_gen`分组展开，以生成一个`cat_gen_sz` DataFrame：

```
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

为了演示目的，我们将分两个阶段进行 pandas 操作，使用两个新列来存储我们的新数据。首先，我们将创建一个包含女性获奖者与总获奖者比例的列：

```
cat_gen_sz['ratio'] = cat_gen_sz.female /\ 
                     (cat_gen_sz.female + cat_gen_sz.male)
cat_gen_sz.head()
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO4-1)

这个尴尬的正斜杠是为了防止 Python 换行，但它是一个除法运算。

```
ender      female  male     ratio
category
Chemistry        4   167  0.023392
Economics        1    74  0.013333
Literature      13    93  0.122642
Peace           16    87  0.155340
Physics          2   199  0.009950
```

有了`ratio`列，我们可以通过将该比例乘以 100 来创建一个包含女性获奖者百分比的列：

```
cat_gen_sz['female_pc'] = cat_gen_sz['ratio'] * 100
```

让我们在水平条形图上绘制这些女性百分比，设置 x 轴限制为 100（%），并按获奖数量对类别进行排序：

```
cat_gen_sz = cat_gen_sz.sort_values(by='female_pc', ascending=True)
ax = cat_gen_sz[['female_pc']].plot(kind='barh')
ax.set_xlim([0, 100])
ax.set_xlabel('% of female winners')
```

你可以在图 11-4 中看到新图表，它清楚地显示了按性别划分的获奖总数差异。

![dpj2 1104](img/dpj2_1104.png)

###### 图 11-4. 按奖项类别划分的女性获奖者百分比

忽略经济学（诺贝尔奖类别中一个近期且有争议的新增项），图 11-4 显示，男性和女性获奖者数量差异最大的是物理学，只有两位女性获奖者。让我们提醒自己她们是谁：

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

虽然大多数人都听说过玛丽·居里（她实际上是四位获得两次诺贝尔奖的杰出获奖者之一），但很少有人听说过玛丽亚·格佩特-梅耶。^(1) 鉴于鼓励女性进入科学界的推动，这种无知令人惊讶。我希望我的可视化能让人们发现并了解一点关于玛丽亚·格佩特-梅耶的信息。

## 历史趋势

看看近年来女性获奖分配是否有任何增加会很有趣。一种可视化方法是按时间分组条形图。让我们快速绘制一个图表，使用`unstack`，如图 11-3 所示，但使用年份和性别列：

```
by_year_gender = df.groupby(['year','gender'])
year_gen_sz = by_year_gender.size().unstack()
year_gen_sz.plot(kind='bar', figsize=(16,4))
```

图 11-5 中产生的难以阅读的图表只是功能性的。可以观察到女性奖项分配的趋势，但该图表存在许多问题。让我们利用 Matplotlib 和 pandas 的卓越灵活性来修复它们。

![dpj2 1105](img/dpj2_1105.png)

###### 图 11-5. 按年份和性别划分的奖项

我们需要做的第一件事是减少 x 轴标签的数量。默认情况下，Matplotlib 会为条形图的每个条形或条形组添加标签，在我们百年奖项的情况下，这会造成标签混乱。我们需要的是能够根据需要减少轴标签的数量。在 Matplotlib 中有多种方法可以做到这一点；我将演示我发现最可靠的一种。这是你会想要重用的东西，所以将其放入一个专用函数中是合理的。示例 11-3 展示了一个减少 x 轴刻度数量的函数。

##### 示例 11-3. 减少 x 轴标签数量

```
def thin_xticks(ax, tick_gap=10, rotation=45):
    """ Thin x-ticks and adjust rotation """
    ticks = ax.xaxis.get_ticklocs() 
    ticklabels = [l.get_text()
                  for l in ax.xaxis.get_ticklabels()] 
    # Sets the new tick locations and labels at an interval
    # of tick_gap (default +10+):
    ax.xaxis.set_ticks(ticks[::tick_gap])
    ax.xaxis.set_ticklabels(ticklabels[::tick_gap],
                            rotation=rotation) 
    ax.figure.show()
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO5-1)

获取 x 刻度的现有位置和标签，目前每个条形一个。

![2](img/#ch11.xhtml_co_exploring_data_with_pandas_CO5-3)

为了可读性而旋转标签，默认为向上对角线。

除了需要减少刻度数量外，图 11-5 中的 x 轴还有一个不连续的范围，缺少了二战期间的 1939-1945 年，当时没有颁发诺贝尔奖。我们希望看到这样的空白，因此我们需要手动设置 x 轴范围，以包括从诺贝尔奖开始到当前的所有年份。

当前展开的分组大小使用自动年份索引：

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

为了看到奖项分配中的任何空白，我们所要做的就是用一个包含完整年份范围的 Series 重新索引这个 Series：



```
new_index = pd.Index(np.arange(1901, 2015), name='year')
by_year_gender = df.groupby(['year','gender'])
year_gen_sz = by_year_gender.size().unstack().reindex(new_index)
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO6-1)

这里我们创建了一个名为 `year` 的完整范围索引，覆盖了所有诺贝尔奖年份。

![2](img/#ch11.xhtml_co_exploring_data_with_pandas_CO6-2)

我们用新的连续索引替换了原来的不连续索引。

图 11-5 的另一个问题是条形图数量过多。虽然我们确实得到了并排的男性和女性条形图，但看起来很杂乱，并且有混叠伪影。最好有专门的男性和女性图表，但采用堆叠方式以便于比较。我们可以使用在“坐标轴与子图”中看到的子图方法来实现这一点，使用 pandas 数据，但用我们的 Matplotlib 知识来自定义绘图。示例 11-4 展示了如何做到这一点，生成了图 11-6 中的图表。

##### 示例 11-4\. 按年份堆叠的性别奖项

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

我们为坐标轴的条形图（`bar`）方法提供了连续的年份索引和未堆叠的性别列。

我们对性别分布调查的结论是存在巨大差异，但如图 11-6 所示，近年来略有改善。此外，除了经济学是一个特例外，科学领域的差异最大。考虑到女性获奖者数量相当少，这里没有更多可看的了。

![dpj2 1106](img/dpj2_1106.png)

###### 图 11-6\. 按年份和性别划分的奖项，使用两个堆叠的坐标轴

现在让我们看看获奖的国家趋势，看看是否有任何有趣的发现值得可视化。

# 国家趋势

观察国家趋势的明显起点是绘制获奖者的绝对数量。这很容易用一行 pandas 代码完成，这里为了便于阅读而拆分：

```
df.groupby('country').size().order(ascending=False)
        .plot(kind='bar', figsize=(12,4))
```

这生成了图 11-7，显示美国占据了奖项的绝大部分。

绝对奖项数量必然会偏向人口众多的国家。让我们看看一个更公平的比较，可视化人均奖项。

![dpj2 1107](img/dpj2_1107.png)

###### 图 11-7\. 各国的绝对获奖数量

## 人均获奖者

绝对获奖者数量必然会偏向较大的国家，这就引出了一个问题：如果我们考虑人口规模，数字会如何变化？为了测试人均获奖情况，我们需要将绝对奖项数量除以人口规模。在“获取诺贝尔数据可视化的国家数据”中，我们从网上下载了一些国家数据并将其存储为 JSON 文件。现在让我们检索它，并用它来生成相对于人口规模的奖项图表。

首先，让我们获取国家分组大小，以国家名称作为索引标签：

```
nat_group = df.groupby('country')
ngsz = nat_group.size()
ngsz.index
Out:
Index([u'Argentina', u'Australia', u'Austria', u'Azerbaijan',...])
```

现在让我们将国家数据加载到 DataFrame 中，并回顾一下它包含的数据：

```
df_countries = pd.read_json('data/winning_country_data.json',\
                            orient='index')

df_countries.loc['Japan'] # countries indexed by name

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

我们的国家数据集已经以其 `name` 列为索引。如果我们向其添加 `ngsz` 国家分组大小 Series（该 Series 也有一个国家名称索引），两者将基于共享索引进行组合，为我们的国家数据添加一个新的 `nobel_wins` 列。然后我们可以使用这个新列，通过除以人口规模来创建 `nobel_wins_per_capita`：

```
df_countries = df_countries.set_index('name')
df_countries['nobel_wins'] = ngsz
df_countries['nobel_wins_per_capita'] =\
    df_countries.nobel_wins / df_countries.population
```

我们现在只需要按新的 `nobel_wins_per_cap` 列对 `df_countries` DataFrame 进行排序，并绘制人均诺贝尔奖获奖情况，生成图 11-8：

```
df.countries.sort_values(by='nobel_wins_per_capita',\
    ascending=False).nobel_per_capita.plot(kind='bar',\
    figsize=(12, 4))
```

![dpj2 1108](img/dpj2_1108.png)

###### 图 11-8\. 人均国家奖项数量

这显示加勒比海岛屿圣卢西亚位居榜首。作为诺贝尔奖得主诗人[德里克·沃尔科特](https://oreil.ly/OOYBc)的故乡，其 17.5 万的小人口使其拥有很高的人均诺贝尔奖。

让我们看看通过筛选获奖超过两个诺贝尔奖的国家，较大的国家情况如何：

```
df_countries[df_countries.nobel_wins > 2]\
        .sort_values(by='nobel_wins_per_capita', ascending=False)\
        .nobel_wins_per_capita.plot(kind='bar')
```

图 11-9 中的结果显示，斯堪的纳维亚国家和瑞士的表现超出了其规模。

![dpj2 1109](img/dpj2_1109.png)

###### 图 11-9\. 人均国家奖项数量，筛选出三个或更多奖项

将国家奖项计数的指标从绝对值改为人均值会产生很大差异。现在让我们稍微细化一下搜索，专注于奖项类别，寻找有趣的发现。

## 按类别划分的奖项

让我们深入研究一下绝对奖项数据，看看按类别的获奖情况。这需要按国家和类别列进行分组，获取这些分组的大小，将结果 Series 进行堆叠，然后绘制结果 DataFrame 的列。首先，我们获取带有国家分组大小的类别：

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

然后我们使用 `nat_cat_sz` DataFrame 为六个诺贝尔奖类别生成子图：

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



`items` 返回一个迭代器，用于遍历 DataFrame 的列，其形式为 `(column_label, column)` 元组。

![2](img/#ch11.xhtml_co_exploring_data_with_pandas_CO8-2)

Python 3 引入了便捷的[整数除法](https://oreil.ly/X6QGK)运算符 `//`，它返回向下取整的整数结果。

![3](img/#ch11.xhtml_co_exploring_data_with_pandas_CO8-3)

`order` 通过对列的 Series 进行排序（首先创建副本）。它等同于 `sort(inplace=False)`。

![4](img/#ch11.xhtml_co_exploring_data_with_pandas_CO8-4)

在切片得到最大的 10 个国家后，我们现在反转顺序以绘制条形图，该图从底部到顶部绘制，将最大的国家显示在顶部。

![5](img/#ch11.xhtml_co_exploring_data_with_pandas_CO8-5)

`tight_layout` 应能防止子图之间的标签重叠。如果你在使用 `tight_layout` 时遇到任何问题，请参阅“标题和坐标轴标签”一节的末尾。

这将生成 图 11-10 中的图表。

图 11-10 中有几个有趣的发现：美国在经济学奖上的压倒性主导地位，反映了二战后的经济共识；以及法国在文学奖上的领先地位。

![dpj2 1110](img/dpj2_1110.png)

###### 图 11-10\. 按国家和类别划分的奖项

## 奖项分布的历史趋势

既然我们已经了解了按国家划分的奖项总体统计数据，那么奖项分布是否存在任何有趣的历史趋势？让我们通过一些折线图来探索这一点。

首先，让我们将默认字体大小增加到 20 点，以使图表标签更清晰易读：

```
plt.rcParams['font.size'] = 20
```

我们将要查看按年份和国家划分的奖项分布，因此我们需要一个基于这两列的新未堆叠 DataFrame。与之前一样，我们添加一个 `new_index` 以提供连续的年份：

```
new_index = pd.Index(np.arange(1901, 2015), name='year')

by_year_nat_sz = df.groupby(['year', 'country'])\
    .size().unstack().reindex(new_index)
```

我们感兴趣的趋势是各国诺贝尔奖的历史累计总和。我们可以进一步探索各个类别的趋势，但现在我们先看所有类别的总和。pandas 有一个方便的 `cumsum` 方法正是用于此目的。让我们选取美国列并绘制它：

```
by_year_nat_sz['United States'].cumsum().plot()
```

这将生成 图 11-11 中的图表。

![dpj2 1111](img/dpj2_1111.png)

###### 图 11-11\. 美国获奖者的累计总和随时间变化

折线图中的空白处是字段为 `NaN` 的地方，即美国没有获奖的年份。`cumsum` 算法在此处返回 `NaN`。让我们用零填充这些空白以消除间隙：

```
by_year_nat_sz['United States'].fillna(0)
    .cumsum().plot()
```

这将生成 图 11-12 中显示的更清晰的图表。

![dpj2 1112](img/dpj2_1112.png)

###### 图 11-12\. 美国获奖者的累计总和随时间变化

让我们将美国的获奖率与世界其他地区进行比较：

```
by_year_nat_sz = df.groupby(['year', 'country'])
    .size().unstack().fillna(0)

not_US = by_year_nat_sz.columns.tolist() 
not_US.remove('United States')

by_year_nat_sz['Not US'] = by_year_nat_sz[not_US].sum(axis=1) 
ax = by_year_nat_sz[['United States', 'Not US']]\
    .cumsum().plot(style=['-', '--']) 
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO9-1)

获取国家列名的列表并移除 United States。

![2](img/#ch11.xhtml_co_exploring_data_with_pandas_CO9-2)

使用我们的非美国国家名称列表创建一个 `'Not_US'` 列，即 `not_US` 列表中所有国家奖项的总和。

![3](img/#ch11.xhtml_co_exploring_data_with_pandas_CO9-3)

默认情况下，pandas 图表中的线条是有颜色的。为了在印刷书籍中区分它们，我们可以使用 `style` 参数使一条线为实线（*-*），另一条为虚线（*--*），使用 Matplotlib 的线条样式（详情请参阅[文档](https://oreil.ly/dUw3x)）。

此代码生成 图 11-13 中显示的图表。

![dpj2 1113](img/dpj2_1113.png)

###### 图 11-13\. 美国与世界其他地区的奖项对比

`'Not_US'` 的奖项在奖项年份中显示出稳步增长，而美国则在二战结束前后显示出快速增长。让我们进一步调查这一点，看看区域差异。我们将重点关注北美、欧洲和亚洲的两三个最大获奖者：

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
  .plot(style=['-', '--', '-.']) # solid, dashed, dash-dotted line style 
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO10-1)

我们通过选择三个大洲中最大的两三个获奖者创建的洲际国家列表。

![2](img/#ch11.xhtml_co_exploring_data_with_pandas_CO10-2)

为 `regions` 列表中的每个 `dict` 创建一个带有区域标签的新列，对其 `countries` 成员求和。

![3](img/#ch11.xhtml_co_exploring_data_with_pandas_CO10-3)

绘制所有新区域列的累计总和。

这给出了 图 11-14 中的图表。亚洲的获奖率多年来略有增加，但值得注意的主要一点是北美在 1940 年代中期左右奖项的巨大增长，在 1980 年代中期左右在总奖项上超过了衰落的欧洲。

![dpj2 1114](img/dpj2_1114.png)

###### 图 11-14\. 按区域划分的历史奖项趋势

让我们通过总结 16 个最大获奖者（不包括异常的美国）的获奖率来扩展之前国家图表的细节：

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

将我们的国家组从最高到最低获奖数进行排序。

![2](img/#ch11.xhtml_co_exploring_data_with_pandas_CO11-2)

获取一个 4×4 的坐标轴网格，共享 x 轴和 y 轴以进行标准化比较。

![3](img/#ch11.xhtml_co_exploring_data_with_pandas_CO11-4)

从第二行（索引 1）开始枚举排序后的索引，排除美国（索引 0）。

![4](img/#ch11.xhtml_co_exploring_data_with_pandas_CO11-5)

选择 `nat` 国家名称列，并在网格坐标轴 `ax` 上绘制其奖项的累计总和。

这将生成 图 11-15，显示了一些国家（如日本、澳大利亚和以色列）在历史上呈上升趋势，而其他国家则趋于平缓。

![dpj2 1115](img/dpj2_1115.png)

###### 图 11-15\. 美国之后 16 个最大国家获奖者的获奖率

总结国家获奖率随时间变化的另一种好方法是使用热力图，并将总数按十年划分。seaborn 库提供了一个很好的热力图。让我们导入它并使用其 `set` 方法通过缩放来增加其标签的字体大小：

```
import seaborn as sns

sns.set(font_scale = 1.3)
```



将数据划分为若干区间的过程也被称为[*分箱*](https://oreil.ly/SkFSj)，因为它创建了数据的*箱体*。pandas 提供了一个便捷的 `cut` 方法来完成这项工作，它接收一列连续值——在我们的例子中是诺贝尔奖年份——并返回指定大小的区间范围。你可以将 `cut` 的结果提供给 DataFrame 的 `groupby` 方法，它将按索引值的范围进行分组。以下代码生成了图 11-16：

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

获取从 1901 年开始的十年区间范围（1901, 1911, 1921…​）。

![2](img/#ch11.xhtml_co_exploring_data_with_pandas_CO12-2)

使用 `bins` 范围，并将 `precision` 设置为 `0`（以得到整数年份），将诺贝尔奖年份切割成十年区间。

![3](img/#ch11.xhtml_co_exploring_data_with_pandas_CO12-3)

在绘制热力图之前，我们筛选出拥有超过两个诺贝尔奖的国家。

![4](img/#ch11.xhtml_co_exploring_data_with_pandas_CO12-4)

我们使用连续的 `rocket_r` 热力图来突出差异。查看 [seaborn 文档](https://oreil.ly/3FmHj) 中所有 pandas 调色板。

图 11-16 捕捉到了一些有趣的趋势，例如俄罗斯在 1950 年代的短暂繁荣，以及在 1980 年代左右逐渐消退。

既然我们已经研究了诺贝尔奖获得国，现在让我们将注意力转向个人获奖者。利用手头的数据，我们能发现关于他们的哪些有趣之处？

![dpj2 1116](img/dpj2_1116.png)

###### 图 11-16\. 各国按十年划分的诺贝尔奖获奖情况

# 获奖者的年龄与预期寿命

我们拥有所有获奖者的出生日期，以及其中 559 人的去世日期。结合他们获奖的年份，我们拥有相当多的个人数据可供挖掘。让我们研究获奖者的年龄分布，并尝试了解获奖者的寿命情况。

## 获奖时的年龄

在第 9 章中，我们通过从获奖年份中减去获奖者的年龄，为诺贝尔奖数据集添加了一个 `'award_age'` 列。一个快速简便的方法是使用 pandas 的直方图来评估这种分布：

```
df['award_age'].hist(bins=20)
```

这里我们要求将年龄数据分成 20 个箱体。这生成了图 11-17，显示 60 岁出头是获奖的黄金年龄，如果你到 100 岁还没获奖，那可能就没戏了。注意 20 岁左右的异常值，那是 17 岁的和平奖获得者[马拉拉·优素福扎伊](https://oreil.ly/8ft8y)。

![dpj2 1117](img/dpj2_1117.png)

###### 图 11-17\. 获奖时的年龄分布

我们可以使用 seaborn 的 `displot` 来更好地了解分布情况，在直方图上添加核密度估计（KDE）^(2)。以下单行代码生成了图 11-18，显示我们的黄金年龄在 60 岁左右：

```
sns.displot(df['award_age'], kde=True, height=4, aspect=2)
```

![dpj2 1118](img/dpj2_1118.png)

###### 图 11-18\. 叠加了 KDE 的获奖年龄分布

[箱线图](https://oreil.ly/EWFhx)是可视化连续数据的好方法，它显示了四分位数，第一和第三四分位数标记了箱体的边缘，第二四分位数（或中位数）标记了箱体中的线。通常，如图 11-19 所示，水平端线（称为须线端点）表示数据的最大值和最小值。让我们使用 seaborn 箱线图，并按性别划分奖项：

```
sns.boxplot(df, x='gender', y='award_age')
```

这生成了图 11-19，显示按性别划分的分布相似，女性的平均年龄略低。注意，由于女性获奖者人数少得多，她们的统计数据存在更大的不确定性。

![dpj2 1119](img/dpj2_1119.png)

###### 图 11-19\. 按性别划分的获奖者年龄

seaborn 相当漂亮的提琴图将传统的箱线图与核密度估计相结合，提供了按年龄和性别划分的更精细视图。以下代码生成了图 11-20：

```
sns.violinplot(data=df, x='gender', y='award_age')
```

![dpj2 1120](img/dpj2_1120.png)

###### 图 11-20\. 按性别划分的获奖年龄分布提琴图

## 获奖者的预期寿命

现在让我们看看诺贝尔奖获奖者的寿命，通过从各自的出生日期中减去可用的去世日期。我们将这些数据存储在一个新的 `'age_at_death'` 列中：

```
df['age_at_death'] = (df.date_of_death - df.date_of_birth)\
                     .dt.days/365 
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO13-1)

`datetime64` 数据可以以合理的方式进行加减，生成一个 pandas `timedelta` 列。我们可以使用其 `dt` 方法获取以天为单位的间隔，然后除以 365 得到以浮点数表示的去世年龄。

我们复制 `'age_at_death'` 列，^(3) 移除所有空的 `NaN` 行。然后可以用它来制作图 11-21 所示的直方图和 KDE：

```
age_at_death = df[df.age_at_death.notnull()].age_at_death 

sns.displot(age_at_death, bins=40, kde=True, aspect=2, height=4)
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO14-1)

移除所有 `NaN` 以清理数据并减少绘图错误（例如，`distplot` 在遇到 `NaN` 时会失败）。

![dpj2 1121](img/dpj2_1121.png)

###### 图 11-21\. 诺贝尔奖获奖者的预期寿命

图 11-21 显示诺贝尔奖获奖者是一群非常长寿的人，平均年龄在 80 岁出头。考虑到绝大多数获奖者是男性，而普通人群中男性的平均预期寿命显著低于女性^(4)，这一点尤为令人印象深刻。造成这种长寿的一个因素是我们之前看到的选择偏差。诺贝尔奖获奖者通常要到 50 多岁或 60 多岁才会获得表彰，这排除了那些在获得认可之前就去世的亚群体，从而推高了寿命数据。

图 11-21 显示获奖者中有一些百岁老人。让我们找出他们：

```
df[df.age_at_death > 100][['name', 'category', 'year']]
Out:
                     name                category  year
101          Ronald Coase               Economics  1991
328   Rita Levi-Montalcini  Physiology or Medicine 1986
```

现在让我们叠加几个 KDE 来显示男性和女性获奖者死亡率的差异：

```
df_temp = df_temp[df.age_at_death.notnull()] 
sns.kdeplot(df_temp[df_temp.gender == 'male']
    .age_at_death, shade=True, label='male')
sns.kdeplot(df_temp[df_temp.gender == 'female']
    .age_at_death, shade=True, label='female')

plt.legend()
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO15-1)

创建一个仅包含有效 `'age_at_death'` 字段的 DataFrame。

这生成了图 11-22，考虑到女性获奖者人数较少且分布更平坦，该图显示男性和女性的平均寿命接近。女性诺贝尔奖获奖者似乎比普通人群中的女性寿命相对更短。

![dpj2 1122](img/dpj2_1122.png)



## 随时间推移的预期寿命增长

让我们进行一点历史人口统计分析，看看诺贝尔奖得主的出生日期与其预期寿命之间是否存在关联。我们将使用 seaborn 的 `lmplot` 来提供散点图和带有置信区间的线性拟合（参见 ["seaborn"](https://example.com/seaborn)）：

```python
df_temp = df[df.age_at_death.notnull()] 
data = pd.DataFrame( 
    {'age at death':df_temp.age_at_death,
     'date of birth':df_temp.date_of_birth.dt.year})
sns.lmplot(data=data, x='date of birth', y='age at death',
  height=6, aspect=1.5)
```

![1](img/#ch11.xhtml_co_exploring_data_with_pandas_CO16-1)

创建一个临时 DataFrame，移除所有没有 `'age_at_death'` 字段的行。

![2](img/#ch11.xhtml_co_exploring_data_with_pandas_CO16-2)

创建一个新的 DataFrame，仅包含从精炼后的 `df_temp` 中提取的两个感兴趣的列。我们仅从 `date_of_birth` 中提取年份，使用其 [`dt` 访问器](https://oreil.ly/hGULX)。

这生成了 图 11-24，显示了在奖项存续期间，预期寿命增长了大约十年。

![dpj2 1124](img/dpj2_1124.png)

###### 图 11-24. 出生日期与死亡年龄的关联

# 诺贝尔奖得主的流散

在第 9 章清理我们的诺贝尔奖数据集时，我们发现了记录获奖者出生地和获奖时国籍的重复条目。我们保留了这些条目，这给了我们 104 位获奖者，他们的获奖时国籍与出生国不同。这里有什么故事可讲吗？

一种可视化获奖者从出生国到定居国迁移模式的好方法是使用热力图来显示所有 `born_in`/`country` 对。以下代码生成了 图 11-25 中的热力图：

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

选择所有具有 `'born_in'` 字段的行，并在此和国家列上形成分组。

![2](img/#ch11.xhtml_co_exploring_data_with_pandas_CO17-2)

我们重命名行索引和列名，使其更具描述性。

![3](img/#ch11.xhtml_co_exploring_data_with_pandas_CO17-3)

seaborn 的 `heatmap` 尝试为数据设置正确的边界，但在这种情况下，我们必须手动调整限制（`vmin` 和 `vmax`）才能看到所有单元格。

![dpj2 1125](img/dpj2_1125.png)

###### 图 11-25. 诺贝尔奖得主流散

图 11-25 显示了一些有趣的模式，它们讲述了一个关于迫害与庇护的故事。首先，美国是诺贝尔奖得主迁移的主要接收国，其次是英国。请注意，两国最大的群体（除了来自加拿大的跨境流动）都来自德国。意大利、匈牙利和奥地利是接下来最大的群体。审视这些群体中的个人，表明大多数人是由于二战前夕反犹法西斯政权的兴起以及对犹太少数群体日益加剧的迫害而流离失所的。

举个例子，所有四位从德国移居英国的诺贝尔奖得主都是具有犹太血统的德国研究科学家，他们因纳粹上台而迁移：

```python
df[(df.born_in == 'Germany') & (df.country == 'United Kingdom')]
    [['name', 'date_of_birth', 'category']]
```

```
Out:
                    name date_of_birth                category
119  Ernst Boris Chain    1906-06-19  Physiology or Medicine
484   Hans Adolf Krebs    1900-08-25  Physiology or Medicine
486           Max Born    1882-12-11                 Physics
503       Bernard Katz    1911-03-26  Physiology or Medicine
```

恩斯特·钱恩开创了青霉素的工业化生产。汉斯·克雷布斯发现了克雷布斯循环，这是生物化学中最重要的发现之一，它调节着细胞的能量产生。马克斯·玻恩是量子力学的先驱之一，伯纳德·卡茨揭示了神经元中突触连接的基本特性。

在获奖的移民中有许多这样杰出的名字。一个有趣的发现是，一些获奖者是著名的[儿童运输](https://oreil.ly/tIzjj)的一部分，这是一项有组织的救援行动，发生在二战爆发前九个月，将一万名来自德国、奥地利、捷克斯洛伐克和波兰的犹太儿童运送到英国。这些孩子中，有四位后来获得了诺贝尔奖。

# 总结

在本章中，我们探索了诺贝尔奖数据集，深入研究了性别、类别、国家和年份（获奖年份）等关键字段，寻找有趣的故事和趋势，以便我们能够讲述或通过可视化呈现。我们使用了大量的 Matplotlib（通过 pandas）和 seaborn 图表，从基本的条形图到更复杂的统计摘要，如小提琴图和热力图。掌握这些工具以及 Python 图表库中的其他工具，将使您能够快速把握数据集的特征，这是围绕它们构建可视化的前提。我们在数据中发现了足够多的故事，足以支撑一个网络可视化。在下一章中，我们将想象并设计这样一个诺贝尔奖得主可视化，精选本章中获得的精华。

^(1) 据轶事，无论是在个人交谈还是演讲听众中，我询问过的人都不知道*另一位*女性诺贝尔物理学奖得主的名字。

^(2) 详情请参见 [Wikipedia](https://oreil.ly/DUd3e)。本质上，数据经过平滑处理并推导出概率密度函数。

^(3) 我们在从天数推导年份时忽略了闰年和其他微妙、复杂的因素。

^(4) 根据国家不同，这大约是五到六年。参见 [Our World in Data](https://oreil.ly/6xY9W) 了解一些统计数据。

# 第四部分. 数据交付

在本书的这一部分，我们将看到如何将我们精选的、最近清理和探索过的诺贝尔奖数据集交付到浏览器中，在那里 JavaScript 和 D3 将其转化为引人入胜的交互式可视化（参见 图 IV-1）。

使用像 Python 这样的通用库的好处在于，你可以用几行极其简洁的代码轻松搭建一个网络服务器，就像使用强大的数据处理库挖掘数据一样轻松。

我们工具链中的关键服务器工具是 Flask，Python 强大而轻量级的 Web 框架。在第 12 章中，我们将看到如何静态（提供系统文件）和动态地提供数据服务，通常作为请求中指定的数据库选择。在第 13 章中，我们将看到两个基于 Flask 的库如何使创建 RESTful Web API 成为几行 Python 代码的工作。

![dpj2 p426](img/dpj2_p426.png)

###### 图 IV-1. 数据交付

### 提示

您可以在[本书的 GitHub 仓库](https://github.com/Kyrand/dataviz-with-python-and-js-ed-2)中找到本书这一部分的代码。

# 第 12 章. 数据交付



第 6 章展示了如何使用网络爬虫从网上抓取你感兴趣的数据。我们使用 Scrapy 获取了一个诺贝尔奖得主的数据集，然后在第 9 章和第 11 章中，我们使用 pandas 清洗并探索了这个诺贝尔奖数据集。

本章将向你展示如何使用我们的诺贝尔奖数据集作为示例，将数据从 Python 服务器静态或动态地传递到客户端浏览器上的 JavaScript。这些数据以 JSON 格式存储，由一系列诺贝尔奖得主对象组成，如示例 12-1 所示。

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

与本书其余部分一样，重点将放在尽量减少 Web 开发的工作量上，以便你能专注于用 JavaScript 构建 Web 可视化。

### 提示

一个很好的经验法则是，尽可能多地用 Python 进行数据处理——这比在 JavaScript 中进行等效操作要轻松得多。因此，传递的数据应尽可能接近其最终被使用的格式（即，对于 D3 来说，这通常是一个对象的 JSON 数组，例如我们在第 9 章中生成的那个）。

## 提供数据

你需要一个 Web 服务器来处理来自浏览器的 HTTP 请求，用于构建网页的初始静态 HTML 和 CSS 文件，以及任何后续用于获取数据的 AJAX 请求。在开发过程中，这个服务器通常运行在 localhost 的某个端口上（在大多数系统上，其 IP 地址为 127.0.0.1）。通常，使用一个`index.xhtml` HTML 文件来初始化网站，或者在我们的情况下，是构成我们 Web 可视化的[单页应用程序（SPA）](https://oreil.ly/23h3Y)。

使用单行服务器提供你的 SPA 对于可视化原型设计和勾勒想法来说可能没问题，但它让你无法控制即使是基本的服务器功能，例如 URL 路由或使用动态模板。幸运的是，Python 有一个很棒的小型 Web 服务器，它提供了 Web 可视化所需的所有功能，而不会牺牲我们最小化 Python 处理的数据与 JavaScript 可视化杰作之间样板代码的目标。Flask 就是这个值得一提的迷你 Web 服务器，它是我们一流工具链的绝佳补充。

## 组织你的 Flask 文件

如何组织你的项目文件是教程等资料中经常被忽略的非常有用的信息之一，可能是因为事情很快就会变得主观，而且归根结底，这是个人偏好。然而，良好的文件组织确实能带来回报，尤其是在你开始协作的时候。

图 12-1 粗略地展示了当你从使用标记为`basic`的单行服务器的基本数据可视化 JavaScript 原型，过渡到标记为`basic+`的更复杂项目，再到标记为`flask_project`的典型、简单的 Flask 设置时，你的文件应该放置的位置。

![dpj2 1201](img/dpj2_1201.png)

###### 图 12-1\. 组织你的服务器项目文件

文件组织的关键在于一致性。将文件位置记在你的程序性记忆中会大有帮助。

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

Flask 路由允许你引导你的网络流量。这是根路由（即`http://localhost:8000`）。

![2](img/#ch12.xhtml_co_delivering_the_data_CO1-2)

设置服务器运行的本地主机端口（默认 5000）。在调试模式下，Flask 会在屏幕上提供有用的日志，并在发生错误时提供基于浏览器的报告。

现在，只需转到包含`nobel_viz.py`的目录并运行该模块：

```
$ python server.py
 * Serving Flask app 'server' (lazy loading)
 * Environment: production
   WARNING: This is a development server. Do not use it in a production deployment.
   Use a production WSGI server instead.
 * Debug mode: off
 * Running on http://127.0.0.1:8000/ (Press CTRL+C to quit)
```

你现在可以打开你选择的 Web 浏览器，看到图 12-2 中显示的明确结果。

![dpj2 1202](img/dpj2_1202.png)

###### 图 12-2\. 向浏览器提供的简单消息

正如我们将在“使用 Flask API 提供动态数据”中看到的，使用 Flask 路由进行模式匹配使得部署简单的 Web API 变得轻而易举。使用模板生成动态网页也很容易，如图 12-4 所示。模板在可视化中可用于在服务器端组合本质上静态的 HTML 页面，但通常你会提供一个简单的 HTML 骨架，以便用 JavaScript 构建可视化。由于可视化是在 JavaScript 中配置的，服务器的主要工作（除了提供启动过程所需的静态文件）是与浏览器和 JavaScript AJAX 请求动态协商数据（通常是提供数据）。

![dpj2 1204](img/dpj2_1204.png)

###### 图 12-4\. (1) 使用`index.xhtml`模板和`message`变量创建一个网页，然后 (2) 将其提供给浏览器

Flask 完全有能力提供完整的网站，具有强大的 HTML 模板、用于模块化大型网站并支持常见使用模式的[蓝图](https://oreil.ly/Y1PxL)，以及大量有用的插件和扩展。[Flask 用户指南](https://oreil.ly/aoqYy)是学习更多知识的良好起点，API 的具体细节可以在[指南的这一部分](https://oreil.ly/kpFpw)找到。大多数 Web 可视化所特有的单页应用不需要服务器端提供太多花哨的功能来交付必要的静态文件。我们对 Flask 的主要兴趣在于它能够提供简单、高效的数据服务器，只需几行 Python 代码即可提供强大的 RESTful Web API。但在深入探讨数据 API 之前，让我们先看看如何提供和使用基于文件的数据资产，如 JSON 和 CSV 文件。

# 提供数据文件

许多不需要动态配置数据开销的网站选择以*静态*形式提供其数据，这本质上意味着所有 HTML 文件，以及关键的数据（通常是 JSON 或 CSV 格式），都作为文件存在于服务器的文件系统上，随时可以提供，而无需例如调用数据库。



静态页面易于缓存，这意味着它们的传输速度可以快得多。它也可能更安全，因为那些数据库调用可能成为恶意黑客的常见攻击向量（例如，[注入攻击](https://oreil.ly/SY92s)）。为这种速度和安全性提升所付出的代价是灵活性的丧失。局限于一组预组装的页面意味着禁止了可能需要多变量数据组合的用户交互。

对于初露头角的数据可视化者来说，提供静态数据具有吸引力。你可以轻松创建一个独立项目，无需网络 API，并且能够将你的作品（进行中）作为一个包含 HTML、CSS 和 JSON 文件的文件夹交付。

使用静态文件进行数据驱动的 Web 可视化的最简单示例，可能是在[*https://bl.ocks.org/mbostock*](https://bl.ocks.org/mbostock)上看到的众多酷炫的 D3 示例。^(1) 它们遵循与我们在“带占位符的基本页面”中讨论的基本页面类似的结构。

虽然示例使用`<script>`和`<style>`标签将 JavaScript 和 CSS 嵌入 HTML 页面，但我建议将你的 CSS 和 JavaScript 放在单独的文件中，这样你可以获得格式感知编辑器的优势和更轻松的调试。

示例 12-2 展示了一个这样的*index.xhtml*基本页面，其中包含`<h2>`和`<div>`数据占位符，以及一个加载本地*script.js*文件的`<script>`标签。由于我们只设置`font-family`样式，我们将在页面内联 CSS。将我们的*nobel_winners.json*数据集放在*data*子目录中，这给出了我们以下文件结构：

```
viz
├── data
│   └── nobel_winners.json
├── index.xhtml
└── script.js
```

##### 示例 12-2. 带数据占位符的基本 HTML 页面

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

这些示例的静态数据文件由一个位于*data*子目录中的单个 JSON 文件（*nobel_winners.json*）组成。使用此数据需要 JavaScript [AJAX](https://oreil.ly/5w6MQ)调用我们的服务器。D3 提供了方便的库来进行 AJAX 调用，D3 特定于格式的`json`、`csv`和`tsv`方法对 Web 可视化者来说更为便捷。

示例 12-3 展示了如何使用 D3 的`json`方法和回调函数加载数据。在底层，D3 使用 JavaScript 的[Fetch API](https://oreil.ly/D5wut)来获取数据。这返回一个 JavaScript [Promise](https://oreil.ly/K570a)，可以使用其`then`方法来解析，除非发生错误，否则返回数据。

##### 示例 12-3. 使用 D3 的`json`方法加载数据

```
d3.json("data/nobel_winners_cleaned.json")
  .then((data) => {
  d3.select("h2#data-title").text("All the Nobel-winners");
  d3.select("div#data pre").html(JSON.stringify(data, null, 4)); 
});
```

![1](img/#ch12.xhtml_co_delivering_the_data_CO2-1)

JavaScript 的[`JSON.stringify`方法](https://oreil.ly/65ZTd)是美化 JavaScript 对象以供输出的便捷方式。这里我们插入一些空格，将输出缩进四个空格。

如果你在*viz*目录中运行一个单行服务器（例如，`python -m http.server`）并在 Web 浏览器中打开本地主机页面，你应该会看到类似图 12-5 的内容，表明数据已成功传递给 JavaScript，准备进行可视化。

![dpj2 1205](img/dpj2_1205.png)

###### 图 12-5. 将 JSON 传递到浏览器

我们使用的*nobel_winners.json*数据集并不是特别大，但如果我们开始添加传记正文或其他文本数据，它很容易增长到一个会消耗可用浏览器带宽并开始让用户不耐烦等待的大小。限制加载时间的一个策略是根据其中一个维度将数据分解为子集。用我们的数据做到这一点的一个明显方法是按国家存储获奖者。几行 pandas 代码就能完成创建合适*data*目录的工作：

```
import pandas as pd

df_winners = pd.read_json('data/nobel_winners.json')

for name, group in df_winners.groupby('country'): 
    group.to_json('data/winners_by_country' + name + '.json',\
                  orient='records')
```

![1](img/#ch12.xhtml_co_delivering_the_data_CO3-1)

按`country`对获奖者 DataFrame 进行分组，并遍历组名和成员。

这应该会给我们一个`winners_by_country` *data*子目录：

```
$ ls data/winners_by_country
Argentina.json  Azerbaijan.json      Canada.json
Colombia.json   Czech Republic.json  Egypt.json  ...
```

我们现在可以使用一个定制的小函数按国家使用我们的数据：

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

以下函数调用将选择所有澳大利亚诺贝尔奖获得者，生成图 12-6：

```
loadCountryWinnersJSON('Australia');
```

![dpj2 1206](img/dpj2_1206.png)

###### 图 12-6. 按国家选择获奖者

对于合适的可视化，按国家选择获奖者的能力可以减少数据带宽和随后的延迟，但如果我们想要按年份或性别选择获奖者呢？每个维度（分类的、时间的等）的划分都需要自己的子目录，造成文件混乱以及随之而来的所有簿记工作。如果我们想要对数据进行细粒度请求（例如，2000 年以来的所有美国获奖者）呢？此时，我们需要一个能够动态响应此类请求的数据服务器，通常由用户交互驱动。下一节将向你展示如何开始使用 Flask 构建这样一个服务器。

# 使用 Flask API 的动态数据

使用 JSON 或 CSV 文件向网页传递数据是网络上许多最令人印象深刻的可视化示例的基础，非常适合小型演示和原型。但这种形式存在限制，最明显的是可以实际传输的数据集大小。随着数据集大小的增加，文件开始达到兆字节级别，页面加载变慢，用户每次看到加载动画都会增加挫败感。对于许多数据可视化，特别是仪表板或探索性图表，按需并响应用户界面生成的用户请求来传递数据是有意义的。对于这种数据传递，一个小型数据服务器通常非常适合这项工作，而 Python 的 Flask 拥有你构建这样一个服务器所需的一切。

如果我们动态传递数据，我们将需要某种 API 来使我们的 JavaScript 能够请求数据。

## 使用 Flask 的简单数据 API

使用 Dataset（参见“使用 Dataset 更轻松地进行 SQL 操作”），我们可以轻松地将我们现有的服务器适配到 SQL 数据库。这里我们使用 Dataset 以求方便，并使用专门的 JSON 编码器（参见示例 3-2）将 Python 日期时间转换为 JSON 友好的 ISO 字符串：



# server_sql.py
```python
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

`request.args` 使我们能够访问请求的参数（例如，`'?country=Australia&category=Chemistry'`）。

![3](img/#ch12.xhtml_co_delivering_the_data_CO4-3)

`dataset` 的 `find` 方法要求我们的参数字典使用 `**` 解包（即，`find(country='Australia', category='Literature')`）。我们将迭代器转换为列表，准备进行序列化。

![4](img/#ch12.xhtml_co_delivering_the_data_CO4-4)

这是在 示例 3-2 中详述的专用 JSON 编码器。

我们可以在启动服务器（`python server_sql.py`）后使用 [curl](https://curl.se) 测试这个小型 API。让我们获取所有日本物理学奖得主：

```bash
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

你现在已经看到了创建一个简单的 API 是多么容易。有很多方法可以扩展它，但对于快速而粗糙的原型设计来说，这是一个方便的小形式。

但是，如果你想要分页、身份验证以及一个成熟的 RESTful API 应该提供的许多其他功能呢？在下一章中，我们将看到使用一些出色的 Python 库（如 `marmalade`）将我们的简单数据 API 扩展为更强大、更可扩展的东西是多么容易。

## 使用静态或动态交付

何时使用静态或动态交付高度依赖于上下文，并且是一种不可避免的权衡。带宽因地区和设备而异。例如，如果你正在开发一个应该可以从农村环境中的智能手机访问的可视化，那么数据约束与在本地网络上运行的内部数据应用程序的约束非常不同。

最终的指导原则是用户体验。如果开始时的一点等待（数据缓存期间）能带来闪电般快速的 JavaScript 数据可视化，那么纯粹的静态交付可能就是答案。如果你允许用户切割和切片一个大型多变量数据集，那么如果没有令人烦恼的长时间等待，这可能是不可能的。作为一个粗略的经验法则，任何小于 200 KB 的数据集都应该可以使用纯粹的静态交付。当你进入兆字节及以上的数据时，你可能需要一个数据库驱动的 API 来获取数据。

# 总结

本章解释了 Web 服务器上文件的静态数据交付和数据的动态交付的基础，勾勒了一个简单的基于 Flask 的 RESTful Web 服务器的基础。虽然 Flask 使得创建基本的数据 API 相当简单，但添加诸如分页、选择性数据查询和全套 HTTP 动词之类的花哨功能需要更多的工作。在本书的第一版中，我转向了一些现成的 Python RESTful 库，但这些库往往保质期很短，可能是因为将一些单一用途的 Python 库串联起来以实现相同目标非常容易，而且更灵活。这也是学习这些工具的好方法，因此构建这样一个 RESTful API 是下一章的主题。

^(1) D3 的创建者 Mike Bostock 是示例的大力倡导者。这里有一个[精彩的演讲](https://oreil.ly/QsMfK)，他在其中强调了示例在 D3 成功中所扮演的角色。

# 第 13 章. 使用 Flask 实现 RESTful 数据

在 “使用 Flask 构建简单的数据 API” 中，我们看到了如何使用 Flask 和 Dataset 构建一个非常简单的数据 API。对于许多简单的数据可视化，这种快速而粗糙的 API 就足够了，但随着数据需求变得更加高级，拥有一个尊重检索（有时还包括创建、更新和删除）某些约定的 API 会很有帮助。^(1) 在 “使用 Python 从 Web API 获取数据” 中，我们介绍了 Web API 的类型以及为什么 RESTful^(2) API 正在获得应有的突出地位。在本章中，我们将看到将几个 Flask 库组合成一个灵活的 RESTful API 是多么容易。

## RESTful 工作的工具

如 “使用 Flask 构建简单的数据 API” 所示，数据 API 的基础非常简单。它需要一个服务器，该服务器接受 HTTP 请求，例如 GET 用于检索，或更高级的动词如 POST（用于添加）或 DELETE。这些请求位于诸如 `api/winners` 的路由上，然后由提供的函数处理。在这些函数中，数据从后端数据库检索，可能使用数据参数（例如，附加到 URL 调用的字符串如 `?category=comic&name=Groucho`）进行过滤。然后，这些数据需要以某种请求的格式返回或序列化，几乎总是基于 JSON。对于这个数据往返，Flask/Python 生态系统提供了一些完美的库：

*   Flask 用于服务器工作

*   [Flask SQLAlchemy](https://oreil.ly/NVldl)，一个 Flask 扩展，集成了 [SQLAlchemy](https://sqlalchemy.org)，我们首选的带有对象关系映射器（ORM）的 Python SQL 库

*   [Flask-Marshmallow](https://oreil.ly/Vbgq3)，一个 Flask 扩展，增加了对 [marshmallow](https://oreil.ly/AIySU) 的支持，一个强大的 Python 对象序列化库

你可以使用 `pip` 安装所需的扩展：

```bash
$ pip install Flask-SQLALchemy flask-marshmallow marshmallow-sqlalchemy
```

## 创建数据库

在 “保存清理后的数据集” 中，我们看到了使用 `to_sql` 方法将 pandas DataFrame 保存到 SQL 是多么容易。这是一种存储 DataFrame 的非常方便的方法，但生成的表缺少[主键字段](https://oreil.ly/x4OM6)，该字段唯一地指定表行。拥有主键是良好的做法，并且对于通过我们的 Web API 创建或删除行的目的来说，几乎是必不可少的。因此，我们将通过另一种途径创建我们的 SQL 表。

首先，我们使用 SQLAlchemy 构建一个 SQLite 数据库，向 winners 表添加一个主键 ID：



```
from sqlalchemy import Column, Integer, String, Text
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker

Base = declarative_base()

class Winner(Base):
    __tablename__ = 'winners'
    id = Column(Integer, primary_key=True) 
    category = Column(String)
    country = Column(String)
    date_of_birth = Column(String) # 字符串形式的日期
    date_of_death = Column(String)
    # ...

# 创建 SQLite 数据库并启动会话
engine = sqlalchemy.create_engine('sqlite:///data/nobel_winners_cleaned_api.db')
Base.metadata.create_all(engine)
Session = sessionmaker(bind=engine)
session = Session()
```

![1](img/#ch13.xhtml_co_restful_data_with_flask_CO1-1)

我们指定了至关重要的主键，以消除获奖者记录的歧义。

请注意，我们将日期存储为字符串，以限制序列化 datetime 对象时可能出现的任何问题。我们将在将行提交到数据库之前转换这些 DataFrame 列：

```
df['date_of_birth'] = df['date_of_birth'].astype(str)
df['date_of_death'] = dl['date_of_death'].astype(str)
df.date_of_birth
#0      1927-10-08
#4      1829-07-26
#5      1862-08-29
..
```

现在，我们可以遍历 DataFrame 的行，将它们作为字典记录添加到数据库中，然后相对高效地将它们作为一个事务全部提交：

```
for d in df_tosql.to_dict(orient='records'):
    session.add(Winner(**d))
session.commit()
```

有了结构良好的数据库，让我们看看如何用 Flask 轻松地提供数据服务。

# 一个 Flask RESTful 数据服务器

这将是一个标准的 Flask 服务器，类似于“使用 Flask 提供数据”中看到的那个。首先，我们导入标准的 Flask 模块以及 SQLAlchemy 和 marshmallow 扩展，并创建我们的 Flask 应用：

```
from flask import Flask, request, jsonify
from flask_sqlalchemy import SQLAlchemy
from flask_marshmallow import Marshmallow

# 初始化应用
app = Flask(__name__)
```

现在是一些数据库特定的声明，用 Flask 应用初始化 SQLAlchemy：

```
app.config['SQLALCHEMY_DATABASE_URI'] =\
    'sqlite:///data/nobel_winners_cleaned_api_test.db'

db = SQLAlchemy(app)
```

我们现在可以使用 `db` 实例来定义我们的获奖者表，它继承自基础声明模型。这与上一节中用于创建获奖者表的模式相匹配：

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

## 使用 marshmallow 进行序列化

marshmallow 是一个非常有用的 Python 小库，它只做一件事，并且做得很好。引用[文档](https://oreil.ly/kLTVF)：

> marshmallow 是一个与 ORM/ODM/框架无关的库，用于在复杂数据类型（如对象）和原生 Python 数据类型之间进行转换。

marshmallow 使用模式（Schemas），类似于 SQLAlchemy 的，以实现将输入数据反序列化为应用层对象以及对该输入数据的验证。对于我们这里的目的，其关键优势在于它能够获取由 SQLAlchemy 提供的 SQLite 数据库中的数据，并将其转换为符合 JSON 格式的数据。

要使用 Flask-Marshmallow，我们首先创建一个 marshmallow 实例（`ma`），并用 Flask 应用初始化它。然后我们用它来创建一个 marshmallow 模式，使用 SQLAlchemy 的 `Winner` 模型作为其基础。该模式还有一个 `fields` 属性，允许你指定要序列化哪些（数据库）字段：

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

# 添加我们的 RESTful API 路由

现在骨干已经就位，让我们设计几个 Flask 路由来定义一个小型 RESTful API。作为第一个测试，我们将创建一个路由，返回数据库表中的所有诺贝尔奖获得者：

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

用于多行的 marshmallow 模式获取所有获奖者结果并将其序列化为 JSON。

我们将使用一些命令行 curl 来测试 API：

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

所以现在我们有了一个 API 端点来返回所有获奖者。那么如何能够通过 ID（我们获奖者表的主键）检索个人记录呢？为此，我们使用 Flask 的路由模式匹配从 API 调用中检索 ID，并使用它进行特定的数据库查询。然后我们使用单行 marshmallow 模式将其序列化为 JSON：

```
@app.route('/winners/<id>/')
def winner_detail(id):
    winner = Winner.query.get_or_404(id) 
    result = winner_schema.jsonify(winner)
    return result
```

![1](img/#ch13.xhtml_co_restful_data_with_flask_CO4-1)

Flask-SQLAlchemy 提供了一个默认的 404 错误消息，如果查询无效，marshmallow 可以将其序列化为 JSON。

使用 curl 测试显示返回了预期的单个 JSON 对象：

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

能够在单个 API 调用中检索所有获奖者并不是特别有用。让我们添加使用请求中提供的一些参数来过滤这些结果的能力。这些参数是 URL 查询字符串中找到的那些，以 `?` 开头，用 `&` 分隔，跟在端点之后，例如 `http://nobel.net/api/winners?category=Physics&year=1980`。Flask 提供了一个 `request.args` 对象，它有一个 `to_dict` 方法，返回一个 URL 参数的字典。^(3) 我们可以使用它来指定我们的数据表过滤器，这些过滤器可以使用 SQLAlchemy 的 `filter_by` 方法作为键值对应用到查询上。这是一个简单的实现：



# 使用 MethodViews 扩展 API

## 过滤获奖者

```python
@app.route('/winners/')
def winner_list():
    valid_filters = ('year', 'category', 'gender', 'country', 'name') 
    filters = request.args.to_dict()

    args = {name: value for name, value in filters.items()
            if name in valid_filters} 
    # This for loop does the same job as the dict
    # comprehension above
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

这些是我们允许用于过滤的字段。

![2](img/#ch13.xhtml_co_restful_data_with_flask_CO5-2)

我们遍历提供的过滤字段，并使用有效的字段来创建我们的过滤字典。这里我们使用 Python 的[字典推导式](https://oreil.ly/wmy3c)来构建 `args` 字典。

![3](img/#ch13.xhtml_co_restful_data_with_flask_CO5-3)

使用 Python 的字典解包来指定方法参数。

让我们用 `curl` 测试我们的过滤功能，使用 `-d`（数据）参数来指定查询参数：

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

现在我们对获奖者数据集有了相当精细的过滤能力，对于许多数据可视化来说，这足以提供一个大型的、由用户驱动的数据集，并根据需要从 RESTful API 获取数据。能够通过 API 或网页表单发布或创建数据条目是那种时不时会出现的需求，也是一个值得*了解*的功能。这意味着你可以将 API 作为中央数据池，并从不同位置向其添加数据。使用 Flask 和我们的扩展，这非常容易实现。

## 向 API 发布数据

Flask 路由接受一个可选的 `methods` 参数，用于指定接受的 HTTP 动词。GET 动词是默认值，但通过将其设置为 POST，我们就可以向此路由发布数据，数据包在 `request` 对象上可用，在本例中是 JSON 编码的数据。

我们添加另一个 `/winners` 端点，其 `methods` 数组包含 `POST`，然后使用 JSON 数据创建一个 `winner_data` 字典，用于在获奖者表中创建一个条目。然后将其添加到数据库会话中，最后提交。新条目使用 marshmallow 的序列化返回：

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

使用 `curl` 测试返回预期结果：

```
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

## 使用 PATCH 更新数据

对于数据管理可能更有用的是一个能够更新获奖者数据的 API 端点。为此，我们可以使用 HTTP PATCH 动词调用单个 URL。与使用 POST 创建新获奖者类似，我们遍历 `request.json` 字典，并使用任何有效字段（在这种情况下，所有字段都可用于 marshmallow 的序列化器）通过 ID 更新获奖者的属性：

```python
@app.route('/winners/<id>/', methods=['PATCH'])
def update_winner(id):
    winner = Winner.query.get_or_404(id)
    valid_fields = winner_schema.fields
    winner_data = {name: value for name, value
                    in request.json.items() if name in valid_fields}
    app.logger.info(f"Updating a winner with these fields: {winner_data}")
    for k, v in winner_data.items():
        setattr(winner, k, v)
    db.session.commit()
    return winner_schema.jsonify(winner)
```

这里我们使用这个 API 补丁点来更新，例如，一位诺贝尔奖得主的姓名和获奖年份：

```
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

至此，我们已经构建了一个有用的、有针对性的 API，能够根据精细的过滤器获取数据，并更新或创建获奖者。如果你想添加更多端点来覆盖更多的数据库表，Flask 路由样板代码和相关方法可能会变得有点混乱。Flask `MethodViews` 提供了一种将我们的端点 API 调用封装在单个类实例中的方法，使事情更清晰、更易于扩展。将我们现有的 API 转移到 `MethodViews` 很容易，并且随着你的 API 变得更加复杂，减少的认知负担将会得到回报。

## 使用 MethodViews

我们可以重用我们 API 的大部分代码，并且将其转移到 `MethodViews` 也能省去相当多的样板代码。`MethodViews` 将端点及其关联的 HTTP 动词（GET、POST 等）封装在单个类实例中，可以轻松扩展和调整。要将我们的获奖者表转移到一个专用资源，我们只需将现有的 Flask 路由方法提取到一个 `MethodView` 类中，并进行一些小的调整。首先，我们需要导入 `MethodView` 类：

```python
#...
from flask.views import MethodView
#...
```

SQLAlchemy 模型和 marshmallow 模式不需要更改。现在我们为我们的获奖者集合创建一个 `MethodView` 实例，并为相关的 HTTP 动词提供方法。我们可以重用现有的路由方法。然后我们使用 Flask 应用的 `add_url_rule` 方法来提供一个端点，该视图将处理它：



# 对数据返回进行分页处理

如果你拥有大型数据集并预期会返回大量结果集，那么能够以分页块的形式接收数据是一项非常有用的 API 功能；对于许多用例来说，这甚至是至关重要的。

SQLAlchemy 有一个便捷的 `paginate` 方法，可以在查询上调用，以返回指定页面大小的数据页。要为我们的获奖者 API 添加分页功能，我们只需添加几个查询参数来指定页码和页面大小。我们将使用 `_page` 和 `_page-size`，并在它们前面加上下划线，以区别于我们可能应用的任何过滤查询。

以下是修改后的 `get` 方法：

```python
class WinnersListView(MethodView):

    def get(self):
        valid_filters = ('year', 'category', 'gender', 'country', 'name')
        filters = request.args.to_dict()
        args = {name: value for name, value in filters.items()
                if name in valid_filters}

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

我们返回分页结果以及其他任何有意义的信息。在 `pagination` 字典中，我们提供了有用的反馈——当前返回的页码以及整个数据集的大小。

![4](img/#ch13.xhtml_co_restful_data_with_flask_CO9-4)

我们将使用这个函数来添加一些便捷的 URL，用于获取上一页或下一页。

按照惯例，返回上一页和下一页的 URL 端点非常有用，可以方便地获取整个数据集。我们为此编写了一个小函数 `make_pagination_links`，它将这些便捷的 URL 添加到分页字典中。我们将使用 Python 的 *urllib* 库来构建 URL 的查询字符串：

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

我们将根据过滤查询重新构建查询字符串，例如 `&category=Chemistry&year=1976`。*urllib* 的 parse 模块会将过滤器字典转换为格式正确的 URL 查询。

![2](img/#ch13.xhtml_co_restful_data_with_flask_CO10-2)

在适用的情况下添加上一页和下一页的 URL，并将任何过滤查询附加到结果中。

让我们使用 `curl` 来测试我们的分页数据。我们将添加一个过滤器来获取所有诺贝尔物理学奖得主：

```bash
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

通过在专用端点上使用 `MethodViews`，我们省去了 Flask 大量的路由样板代码，使代码库更易于使用和扩展。举个例子，让我们看看如何添加一个非常方便的 API 功能：对数据进行分页或分块处理。

## 为单个条目创建 HTTP 方法

为单个表条目创建 HTTP 方法遵循相同的模式。为了完整起见，我们将添加一个删除方法。成功的 HTTP 删除应返回 204（无内容）HTTP 状态码和一个空的内容包：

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

命名的、模式匹配的参数会传递给所有 `MethodViews` 方法。

让我们使用 `curl` 来删除我们的一个获奖者，并指定详细输出：

```bash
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

## 初始实现

```python
class WinnersListView(MethodView):

    def get(self):
        valid_filters = ('year', 'category', 'gender', 'country', 'name')
        filters = request.args.to_dict()
        args = {name: value for name, value in filters.items()
                if name in valid_filters}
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



# 使用 Heroku 远程部署 API

拥有一个像我们刚刚构建的本地开发数据服务器，对于原型设计、测试数据流以及处理那些大到无法舒适地作为 JSON（或等效格式）文件来使用的数据集的各种数据可视化任务来说，都非常棒。但这确实意味着，任何尝试可视化的人都需要运行一个本地数据服务器，这又多了一件需要考虑的事情。这就是将数据服务器作为远程资源部署到网络上可能非常有用的地方。有多种方法可以实现这一点，但 Python 开发者（包括我自己）可能最喜欢的方式是 [Heroku](https://oreil.ly/V4Q6h)，这是一个云服务，使得部署 Flask 服务器变得相当简单。让我们通过将我们的诺贝尔数据服务器部署到网络上来演示一下。

首先，你需要创建一个 [免费的 Heroku 账户](https://signup.heroku.com)。然后，你需要为你的操作系统安装 [Heroku 客户端工具](https://oreil.ly/wutXG)。

工具安装好后，你可以通过在命令行运行 `login` 来登录 Heroku：

```
$ heroku login
heroku: Press any key to open up the browser to login or q to exit
 ›   Warning: If browser does not open, visit
 ›   https://cli-auth.heroku.com/auth/browser/...
heroku: Waiting for login...
Logging in... done
Logged in as me@example.com
```

现在你已经登录，我们将创建一个 Heroku 应用并将其部署到网络上。首先，我们创建一个应用目录 (`heroku_api`) 并将我们的 Flask API 文件 `api_rest.py` 放入其中。我们还需要一个 `Procfile`、一个 `requirements.txt` 文件以及要提供服务的 SQLite 数据库 `nobel_winners_cleaned_api.db`：

```
heroku_api
├── api_rest.py
├── data
│   ├── nobel_winners_cleaned_api.db
├── Procfile
└── requirements.txt
```

`Procfile` 被 Heroku 用来了解要部署什么以及如何部署。在这种情况下，我们将使用 Python 的 [Gunicorn WSGI HTTP 服务器](https://oreil.ly/yBTdb) 来处理与我们的 Flask 应用的网络流量，并将其作为 Heroku 应用运行。`Procfile` 看起来像这样：

```
web: gunicorn api_rest:app
```

除了 `Procfile`，Heroku 还需要知道要为应用安装哪些 Python 库。这些库在 `requirements.txt` 文件中列出：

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

Heroku 配置文件就位后，我们可以通过在命令行运行 `create` 来创建一个 Heroku 应用。

现在我们将使用 `git` 初始化一个 Git 目录并添加现有文件：

```
$ git init
$ git add .
$ git commit -m "First commit"
```

`git` 初始化后，我们只需创建我们的 Heroku 应用：

```
$ heroku create flask-rest-pyjs2
```

现在部署到 Heroku 只需一个 `git push`：

```
$ git push heroku master
```

每次你对本地代码库进行更改时，只需将它们推送到 Heroku，网站就会更新。

让我们用 `curl` 测试一下 API，获取物理学奖获得者第一页的数据：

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

为了能够从网络浏览器中使用该 API，我们需要处理服务器数据请求上的 [跨源资源共享 (CORS)](https://oreil.ly/ECpu0) 限制。我们将使用一个 Flask CORS 扩展，并以默认模式运行它，允许来自任何域的请求访问数据服务器。这只需要在我们的 Flask 应用中添加几行代码：

```
# ...
from flask_cors import CORS
# Init app
app = Flask(__name__)
CORS(app)
```

[Flask-CORS 库](https://oreil.ly/bCKME) 可用于指定哪些域被允许访问哪些资源。我们这里允许通用访问。

## 使用 JavaScript 消费 API

要从网络应用/页面使用数据服务器，我们只需使用 `fetch` 来请求数据。这个示例通过持续获取页面直到 `next_page` 属性为空字符串来消费所有分页数据：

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

来自服务器的数据是异步的，所以我们使用异步函数来消费它。

`await` 等待异步 Promise 自我解析，提供其值。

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

我们现在有了一个基于网络的 RESTful 数据 API，可以从任何地方访问（受我们的 CORS 限制）。正如你所看到的，低开销和易用性使得 Heroku 难以被超越。它已经存在了一段时间，并且已经成为一个非常成熟的解决方案。

# 总结



我希望本章已经证明，只需少量强大的扩展，就能轻松构建自己的 RESTful API。要达到工业标准还需要更多工作和一些测试，但对于大多数数据可视化任务，这个 API 将提供处理大型数据集的能力，并允许用户自由探索。至少，它展示了快速搭建开发服务器是多么容易，让你能迅速测试针对用户优化数据集的可视化方法。仪表盘就是这类远程数据获取的典型应用场景。

能够轻松地通过 Heroku 远程部署 API，意味着无需运行本地数据服务器就能对大型数据集进行切片和切块——非常适合向客户或同事展示雄心勃勃的数据可视化项目。

^(1) 这些创建、读取、更新和删除方法构成了[CRUD 首字母缩写](https://oreil.ly/0AkAw)。

^(2) 本质上，RESTful 意味着资源通过无状态、可缓存的 URI/URL 进行标识，并通过 GET 或 POST 等 HTTP 动词进行操作。参见[Wikipedia 的解释](https://oreil.ly/l0QhB)和这个[Stack Overflow 讨论帖](https://oreil.ly/6zxhv)了解一些辩论。

^(3) 从技术上讲，URL 查询字符串构成一个多字典，允许同一键出现多次。就我们的 API 而言，我们期望每个键只有一个实例，因此转换为字典是可行的。

^(4) 你可以从 Heroku 仪表盘执行此操作，然后使用`git remote - <app_name>`将当前 Git 目录附加到该应用。

# 第五部分. 使用 D3 和 Plotly 可视化你的数据

在本书的这一部分，我们将使用从第 6 章网络抓取并在第 9 章清洗过的、来之不易的诺贝尔奖数据集，利用基于 Python 和 JS 的 Plotly 库以及重量级 JS 数据可视化库 D3（参见图 V-1），将其转化为现代、引人入胜的交互式 Web 可视化。

我们将详细探讨 D3 诺贝尔奖数据可视化的实现过程，并在此过程中获取 D3 和 JavaScript 知识。首先，让我们利用在第 11 章中获得的见解，想象一下我们的可视化应该是什么样子。

你可以在本书 GitHub 仓库的`nobel_viz`目录中找到此可视化的 Python 和 JavaScript 源代码（详情参见“配套代码”）。

![dpj2 p501](img/dpj2_p501.png)

###### 图 V-1. 我们的数据可视化工具链：获取数据

### 提示

你可以在[本书的 GitHub 仓库](https://github.com/Kyrand/dataviz-with-python-and-js-ed-2)中找到本书这部分的代码。

# 第 14 章. 使用 Matplotlib 和 Plotly 将图表带到 Web

在本章中，我们将看到如何将 pandas 数据清洗和探索的成果带到 Web 上。通常，一个优秀的静态可视化是呈现数据的好方法，我们将首先展示如何使用 Matplotlib 来实现这一点。有时，用户交互确实能丰富数据可视化——我们将看到如何使用 Python 的 Plotly 库在 Jupyter notebook 中创建交互式可视化，并将这些可视化（包括用户交互 UI）转移到网页上。

我们还将看到，学习 Plotly 的 Python 库如何让你掌握原生 JavaScript 库的能力，这确实能扩展 Web 数据可视化的可能性。我们将通过创建一些简单的 JS UI 来更新我们的原生 Plotly 图表来演示这一点。

## 使用 Matplotlib 创建静态图表

通常，最适合工作的图表是静态图表，创作者拥有完全的编辑控制权。Matplotlib 的优势之一是能够以全面的格式范围生成印刷质量的图表，从高清 Web PNG 到 SVG 渲染，其矢量图元可随文档大小完美缩放。

对于 Web 图形，普遍推荐的格式是便携式网络图形（PNG）格式，顾名思义，它就是为此任务设计的。让我们从我们的诺贝尔奖探索（参见第 11 章）中选择几个图表，并将它们作为 PNG 交付到 Web，同时制作一个小演示。

在“国家趋势”中，我们看到，通过绝对数量衡量国家获奖情况，与考虑人口规模的人均测量相比，呈现出截然不同的图景。我们制作了几个条形图来展示这一点。现在，让我们将这个探索性发现转化为演示。我们将使用垂直条形图，使国家名称更易于阅读。

我们获取 pandas plot 方法返回的 Matplotlib 轴，并对其进行一些调整，将其背景色更改为浅灰色（`#eee`）并添加一两个标签：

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

我们需要一个`barh`类型的水平条形图。

![3](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO1-3)

使用`tight_layout`方法可以减少图表元素在保存的图像中丢失的可能性。

我们对绝对数量执行相同的操作，生成两个水平条形图 PNG。要在 Web 上展示这些图表，我们将使用第 4 章中教授的一些 HTML 和 CSS：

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

图像位于相对于`index.xhtml`的子目录中。

在标题、副标题和介绍之后，我们有一个主容器，其中包含一个图表包装器`div`，里面有两个图表和一个信息框。

我们将使用一些 CSS 来调整内容的大小、位置和样式。关键的 CSS 是使用 flex-box 将图表和信息框分布在一行中，并通过给图表包装器设置 flex 权重为 2，信息框设置 flex 权重为 1，使它们宽度相等：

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

此容器的图表和信息框子元素处于弹性控制之下。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO3-2)

图表包装器的宽度是信息框的两倍。

图 14-1（左）展示了生成的网页。

![dpj2 1401](img/dpj2_1401.png)

###### 图 14-1\. 几个静态图表

## 适应屏幕尺寸

现代网络开发及相关数据可视化面临的一个挑战是适应当前用于访问网络的众多设备。大多数情况下，智能手机和平板电脑的平移和捏合/缩放功能意味着相同的可视化效果可以在所有设备上使用。使可视化效果具有适应性并不容易，并且很快会因组合爆炸而变得复杂。通常，折中方案是最好的处理方式。

但有时，使用 CSS `media` 属性来根据设备屏幕尺寸调整样式可以轻松实现，通常使用屏幕宽度的变化来触发使用专门的样式。我们将使用刚刚创建的诺贝尔网页来演示这一点。

图 14-1 中的默认图表布局适用于大多数笔记本电脑或 PC 屏幕，但随着设备宽度的减小，图表和信息框会变得有点杂乱，信息框会拉长以容纳文本。通过在设定宽度为 1,000 像素时触发弹性框更改，我们可以使可视化效果在小屏幕设备上更易于查看。

这里我们添加一个媒体屏幕触发器，为宽度为 1,000 像素或更小的设备应用不同的 `flex-direction` 值。我们不再将信息框和图表显示在一行中，而是将它们显示在列中，并反转顺序将信息框放在底部。结果如图 14-1（右）所示：

```
/* When the browser is 1000 pixels wide or less */
@media screen and (max-width: 1000px) {
  #by-country-container {
    flex-direction: column-reverse;
  }
}
```

## 使用远程图像或资源

你可以使用远程资源，例如 Dropbox 或 Google 托管的图像，方法是获取它们的共享链接并将其用作图像源。例如，以下 `img` 标签使用 Dropbox 图像作为图 14-1 的图像，而不是本地托管的图像：

```
 <div class="chart">
        <img src="https://www.dropbox.com/s/422ugyhvfc0zg99/
        country_absolute_prize_numbers.png?raw=1" alt="">
      </div>

      <div class="chart">
        <img src="https://www.dropbox.com/s/n6rfr9kvuvir7gi/
        country_relative_prize_numbers.png?raw=1" alt="">
      </div>
```

# 使用 Plotly 绘图

对于以 PNG 或 SVG 形式呈现的静态图表，Matplotlib 具有极高的可定制性，尽管其 API 可能不够直观。但如果你希望图表具有任何动态/交互元素，例如通过按钮或选择器更改或筛选数据集的能力，那么你需要一个不同的绘图库，这就是 Plotly^(1) 的用武之地。

[Plotly](https://plotly.com/python) 是一个基于 Python（以及其他语言）的绘图库，与 Matplotlib 一样，可以在交互式 Jupyter notebook 会话中使用。它提供了广泛的图表形式，其中一些在 Matplotlib 中找不到，并且可以说比 Matplotlib 更易于配置。仅凭这一点，它就是一个有用的工具，但 Plotly 的亮点在于它能够将这些图表以及任何脚本化的交互小部件导出到网络。

如前所述，用户交互和动态图表通常是多余的，但即使在这种情况下，Plotly 也有一些不错的增值功能，例如工具提示信息，例如在鼠标悬停时提供关于柱状图组的特定信息。

## 基本图表

让我们看看 Plotly 是如何工作的，通过复制“奖项分布的历史趋势”中的一个 Matplotlib 图表。首先，我们将从诺贝尔奖数据集中创建一个 DataFrame，显示三个地理区域的累计奖项：

```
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
# Creates a new DataFrame using the cumulative sum of the
# new region columns.
df_regions = by_year_nat_sz[[r['label'] for r in regions]].\
    cumsum()
```

这为我们提供了一个包含列累计和的 `df_regions` DataFrame：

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

Plotly 提供了一个 [`express` 模块](https://oreil.ly/bJRlf)，可以快速绘制图表草图，非常适合在 notebook 中进行探索性迭代。该模块具有用于折线图、柱状图等的高级对象，并且可以接受 pandas DataFrame 作为参数来解释列数据。^(2) 我们刚刚创建的区域 DataFrame 可以直接被 Plotly Express 使用，在几行代码内构建一个折线图。这产生了图 14-2（左）中的图表：

```
# load the express module
import plotly.express as px
# use the line method with a suitable DataFrame
fig = px.line(df_regions)
fig.show()
```

![dpj2 1402](img/dpj2_1402.png)

###### 图 14-2\. 使用 Plotly 的累计奖项

请注意，默认用作 x 轴的行索引标签，以及鼠标悬停时出现的工具提示，在本例中显示有关线段的信息。

另一件需要注意的事情是，图例标签取自分组索引，在本例中是 `country`。我们可以通过将其重新标记为更合理的内容来轻松修复，本例中是 `Regions`：

```
fig = px.line(df_regions, labels={'country': 'Regions'})
      line_dash='country', line_dash_sequence=['solid', 'dash', 'dot']) 
)
fig.show()
```

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO4-1)

Plotly 默认为线条着色，但为了在本书的印刷版中区分它们，我们可以调整它们的样式。为此，我们将 `line_dash` 参数设置为国家组，将 `line_dash_sequence` 设置为我们想要的线条样式。^(3)

Plotly Express 易于使用，并引入了一些新颖的图表。^(4) 对于快速数据草图，它与 pandas 的 Matplotlib 包装器竞争，后者直接在 DataFrame 上工作。但如果你想对绘图有更多控制并真正利用 Plotly 的优势，我建议专注于使用 Plotly figures 和 graph-objects。这个 API 更复杂，但功能强大得多。它也与 JavaScript API 相对应，这意味着你本质上是在学习两个库——正如我们将在本章后面看到的，这是一件非常有用的事情。

## Plotly Graph-Objects




使用 Plotly 的 graph-objects 模块需要编写稍多一些的样板代码，但无论是创建柱状图、小提琴图还是地图等，其基本模式是相同的。核心思想是使用一系列 graph-objects（如散点（线模式下的线条）、柱状、蜡烛图、箱线图等）作为图表的数据。`layout` 对象则用于提供图表的其他特性。

以下代码生成了 图 14-2（右）所示的图表。请注意鼠标悬停时的自定义提示框：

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
            line=dict(dash=['solid', 'dash', 'dot'][len(traces)]) 
        )
    )
layout = go.Layout(height=600, width=600,\ 
    xaxis_title="year", yaxis_title="cumulative prizes")
fig = go.Figure(traces, layout) 
fig.show()
```

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO5-1)

我们将创建一个线形 graph-objects 数组，用作图表的数据。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO5-2)

在线模式下，散点对象中的点会被连接起来。

![3](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO5-3)

你可以提供一个 HTML 字符串模板，该模板将在鼠标悬停时显示。此时会提供该点的 `x` 和 `y` 变量值。

![4](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO5-4)

`Scatter` 对象有一个 `line` 属性，允许你设置各种线条属性，如颜色、线型、线条形状等。^(5) 为了在黑白印刷的书籍中区分我们的线条，我们需要设置它们的样式。为此，我们使用 `traces` 数组的大小（`len`）作为样式数组的索引，依次设置线条样式。

![5](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO5-5)

除了数据，我们还提供了一个 `layout` 对象，用于定义图表的尺寸、x 轴标题等许多内容。

![6](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO5-6)

使用我们的 graph-objects 数组和 layout 创建一个图表。

## 使用 Plotly 进行地图绘制

Plotly 的另一个主要优势是其地图库，特别是它能够集成 [Mapbox 生态系统](https://oreil.ly/965Zv)，这是网络上最强大的基于瓦片的地图资源之一。Mapbox 的瓦片系统快速高效，为雄心勃勃的地图可视化提供了可能性。

让我们使用诺贝尔奖数据集来演示一些 Plotly 的地图绘制功能，旨在可视化奖项的全球分布。

首先，我们将创建一个按获奖国家和类别统计奖项数量的 DataFrame，并通过聚合类别数字添加一个 `Total` 列：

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

我们将使用这个 `Total` 列来筛选行，将国家限制为至少获得过三次诺贝尔奖的国家。我们将复制这个切片，以避免在尝试修改视图时出现 pandas DataFrame 错误：

```python
df_country_category = df_country_category.\
    loc[df_country_category.Total > 2].copy()
df_country_category
```

有了按国家统计的奖项数据后，我们需要一些地理数据，即国家质心（中心）的坐标。这是一个展示 [Geopy](https://github.com/geopy/geopy) 的好机会，这是一个很酷的小型 Python 库，专门用于完成这项工作以及许多其他地理任务。

首先，使用 `pip` 或类似工具安装：

```bash
!pip install geopy
```

现在我们可以使用 `Nominatim` 模块，根据我们的国家名称字符串提供位置信息。我们通过提供一个用户代理字符串来创建一个地理定位器：

```python
from geopy.geocoders import Nominatim

geolocator = Nominatim(user_agent="nobel_prize_app")
```

使用地理定位器，我们可以遍历 DataFrame 索引中的几个国家，以展示可用的地理数据：

```python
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

让我们使用地理定位器为 DataFrame 添加地理纬度（`Lat`）和经度（`Lon`）列：

```python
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

我们将使用一些地图标记来反映不同国家的奖项数量。我们希望圆圈的大小反映奖项总和，因此我们需要一个小函数来获取合适的半径。我们将设置一个 `scale` 参数，以便手动调整标记大小：

```python
def calc_marker_radius(size, scale=5):
    return np.sqrt(size/np.pi) * scale
```

与基础图表类似，Plotly Express 提供了一个地图绘制选项，允许使用 pandas DataFrame 快速创建地图。Express 有一个专用的 `scatter_mapbox` 方法，返回一个图表对象。这里我们使用这个图表对象对地图布局进行一些更新，使用 Plotly 提供的免费地图样式之一（carto-positron）（参见 图 14-3）：

```python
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

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO6-1)

创建一个用于圆形标记半径的大小数组。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO6-2)



`mapbox` 接收一个包含经纬度的数组用于标记点放置，以及我们计算好的 `size` 数组。`Zoom` 表示相机在地球上方的位置，0.7 是标准的全局默认值。

![3](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO6-3)

`hover_name` 提供鼠标悬停提示框的标题，`data` 则是我们想要的任何额外信息，在本例中是 `Total` 列。

![4](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO6-4)

Plotly 提供了许多免费使用的[地图样式瓦片集](https://oreil.ly/NbTg1)。

![dpj2 1403](img/dpj2_1403.png)

###### 图 14-3\. 使用 Plotly Express 进行快速制图

与基础图表一样，Plotly 也提供了一个更强大的数据+布局映射选项，遵循熟悉的模式，创建一个图表 *traces* 数组和一个布局来指定图例框、标题、地图缩放等。以下是如何制作我们的诺贝尔地图：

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
#         bearing=0,
# #         center=dict(
# #             lat=38,
# #             lon=-94
# #         ),
#         pitch=0,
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

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO7-1)

Plotly 提供了许多免费的、基于开放街道地图的地图集，但要使用 Mapbox 特定的图层，你需要获取一个 [Mapbox 访问令牌](https://oreil.ly/7zzug)。这些令牌可免费用于个人用途。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO7-2)

我们将以更用户友好的形式存储 `DataFrame` 的列和索引。

生成的地图如 图 14-4（左）所示。注意鼠标悬停时产生的自定义提示框。图 14-4（右）显示了用户交互的结果，通过平移和缩放来突出显示欧洲的奖项分布。

![dpj2 1404](img/dpj2_1404.png)

###### 图 14-4\. 使用 Plotly 的 graph-objects 进行制图

让我们扩展地图，添加一些自定义控件，使用按钮来选择要可视化的奖项类别。

## 使用 Plotly 添加自定义控件

Plotly 交互式地图的一个很酷的功能是能够在 Python 中添加[自定义控件](https://oreil.ly/xo62V)，这些控件可以作为 HTML+JS 控件移植到 Web 上。在我看来，控件 API 有点笨拙，并且仅限于一小部分控件，但能够添加数据集选择器、滑块、过滤器等是一个巨大的优势。这里我们将在诺贝尔地图上添加几个按钮，允许用户按类别筛选数据集。

在继续之前，我们需要将按国家和类别统计奖项的 `DataFrame` 中的非数字替换为零，以避免 Plotly 标签错误。你可以在前两行中看到这些：

```
df_country_category.head(2)
# Out:
#  category   Chemistry  Economics  Literature  Peace  Physics  \
# country
# Argentina        1.0        NaN         NaN    2.0      NaN
# Australia        NaN        1.0         1.0    NaN      1.0
```

一行 pandas 代码就可以用零填充这些 `NaN`，并就地进行更改：

```
df_country_category.fillna(0, inplace=True)
```

这将涉及一个与之前使用的略有不同的 Plotly 模式。我们将首先使用 `layout` 创建图形，然后通过遍历诺贝尔类别，使用 `add_trace` 添加数据轨迹，并在过程中将按钮添加到 `button` 数组。

然后，我们将使用布局的 `update` 方法将这些按钮添加到布局中：

```
# ...
categories = ['Total', 'Chemistry',   'Economics', 'Literature',\
    'Peace', 'Physics','Physiology or Medicine',]
# ...
colors = ['#1b9e77','#d95f02','#7570b3','#e7298a','#66a61e','#e6ab02','#a6761d']
buttons = []
# ... DEFINE LAYOUT AS BEFORE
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
    # We start with a mask array of Boolean False, one for each category (inc. Total)
    # In Python [True] * 3 == [True, True, True]
    mask = [False] * len(categories)
    # We now set the mask index corresponding to the current category to True
    # i.e. button 'Chemistry' has mask [False, True, False, False, False, False]
    mask[categories.index(category)] = True
    # Now we can use that Boolean mask to add a button to our button list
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
            showactive=True, # show the last button clicked
            buttons=buttons
        )
    ]
)

fig.show()
```

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO8-1)

类别标记集最初是不可见的——只显示默认的 `Total`。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO8-2)

我们使用掩码为该按钮设置一个可见性数组，该数组只会使关联的类别数据标记可见。

![3](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO8-3)

我们现在将按钮添加到布局中，调整方向（向下）并使用 `x` 和 `y` 定位，将按钮组的中心垂直放置，按钮框锚定在左侧。

点击按钮（参见 图 14-5）会通过应用按钮的可见性掩码来显示与该类别关联的数据标记。虽然这感觉有点笨拙，但它是通过按钮按压筛选数据的可靠方法。与本章后面我们将看到的 JavaScript+HTML 控件不同，你无法对按钮进行太多样式设置。

![dpj2 1405](img/dpj2_1405.png)

###### 图 14-5\. 向 Plotly 地图添加自定义控件

# 使用 Plotly 从 Notebook 到 Web

现在我们已经在 notebook 中显示了 Plotly 图表，让我们看看如何将它们转移到一个小型 Web 演示中。我们将使用 Plotly `offline` 模块中的 `plot` 函数来生成所需的可嵌入 HTML+JS，所以让我们先导入它：



# 使用 Plotly 将图表从笔记本转移到网页

```python
from plotly.offline import plot
```

使用 `plot`，我们可以从图形创建一个可嵌入的字符串，该字符串可以直接用于网页。它包含了引导 Plotly JavaScript 库并创建图表所需的必要 HTML 和 JavaScript 标签：

```python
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

如果我们整理一下这个字符串，会发现它分解为四个部分：一个包含图表 ID 和一些 JavaScript 的 HTML `div` 标签，其中包含作为参数传入数据和布局的 `newPlot` 调用：

```html
<div>
  <!-- (1) JavaScript Plotly config, placed with JavaScript (.js) file -->
  <script type="text/javascript">window.PlotlyConfig = {MathJaxConfig: 'local'};
  </script>
  <!-- (2) Place bottom of HTML file to import the Plotly library
           from the cloud (content delivery network) -->
  <script src="https://cdn.plot.ly/plotly-2.9.0.min.js"></script>
  <!-- create a content div for the chart, with ID tag (to be inflated)
     (3) !! Put this div in the HTML section of the code-pen !! -->
  <div id="4dbeae4f-ed9b-4dc1-9c69-d4bb2a20eaa7" class="plotly-graph-div"
       style="height:100%; width:100%;"></div>

  <script type="text/javascript">
    // (4) Everything within this tag goes to a JavaScript (.js) file -->
    window.PLOTLYENV=window.PLOTLYENV || {};
    // Grab the 'div' tag above by ID and call Plotly's JS API on it, using the
    // embedded data and annotations
    if (document.getElementById("4dbeae4f-ed9b-4dc1-9c69-d4bb2a20eaa7"))
    {                    Plotly.newPlot("4dbeae4f-ed9b-4dc1-9c69-d4bb2a20eaa7",
                      [{"mode":"lines","name":"Korea, South",
                      "x": [0,1,2,3,4,5,6,7,8,9,10,11,12,...]}])
                };
  </script>
</div>
```

虽然我们可以直接将 HTML+JS 粘贴到网页中并看到图表渲染，但更好的做法是分离 JS 和 HTML 的关注点。首先，我们将图表 div 放在一个带有几个标题的小网页中，添加一些用于信息框的容器等：

```html
<!-- index.xhtml -->
<div class="main">
  <h1 class='title'>The Nobel Prize</h1>
  <h2>From notebook to the web with Plotly</h2>

  <div class="intro">
    <p>Some nuggets of data mined [...]</p>
  </div>

  <div class="container" id="by-country-container">

    <div class="info-box">
      <p>This chart shows the cumulative Nobel prize wins by region, taking the
       two or three highest winning countries from each.[...]</p>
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

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO9-1)

Plotly 生成的 `div` 容器，其 ID 对应于 JavaScript 图表。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO9-2)

Plotly 生成的 `script` 标签，用于导入 JS 图表库。

我们将剩余两个 JavaScript 标签的内容放入一个名为 *plotly_charts.js* 的 JS 文件中：

```javascript
// scripts/plotly_charts.js
  window.PLOTLYENV=window.PLOTLYENV || {};
  if (document.getElementById("bd54c166-3733-4b20-9bb9-694cfff4a48e")){ 
    Plotly.newPlot("bd54c166-3733-4b20-9bb9-694cfff4a48e", 
      [{"hovertemplate":"N. America<br>%{x}<br>$%{y}<extra></extra>", 
        "mode":"lines","name":"N. America",
        "x":[1901,1902,1903,1904,1905,1906,1907,1908,1909,1910,1911,1912,1913,
             1914,1915,1916,1917,1918,1919,1920,1921,1922,...]
      }])
  }
```

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO10-1)

检查具有正确 ID 的 `div` 是否存在。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO10-2)

Plotly 的 `newPlot` 方法将在指定的容器中构建图表。

![3](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO10-3)

一个图表对象数组，在本例中包含将图表从笔记本转移到网页所需的所有数据（`x` 和 `y` 数组）。

页面加载时，Plotly 库的 `newPlot` 方法使用嵌入的数据和布局运行，并在指定 ID 的 `div` 容器中用 JS 构建图表。这产生了如 图 14-6 所示的网页。

![dpj2 1406](img/dpj2_1406.png)

###### 图 14-6. 使用 Plotly 从笔记本到网页

所有在 Python 中使用 Plotly 生成的图表都可以通过这种方式转移到网页。如果你计划使用超过几个图表，我建议为每个图表使用单独的 JS 文件，因为嵌入的数据可能导致文件非常长。

# 使用 Plotly 的原生 JavaScript 图表

能够轻松地将喜欢的图表从笔记本转移到网页很棒，但如果你需要进行微调，就需要在笔记本和网页开发之间来回切换。这可能会在一段时间后变得烦人。Plotly 的一个非常酷的地方在于，你实际上是在免费学习一个 JavaScript 图表库。Python 和 JS 的图形模式非常相似，因此很容易将图表代码从 Python 转换为 JS，也可以从头开始编写 JS 图表。让我们通过将一个 seaborn 图表转换为 JavaScript Plotly 来演示这一点。

在 "获奖时的年龄" 中，我们使用 seaborn 生成了一些小提琴图。要将它们转移到网页，我们首先需要一些数据。转移小型数据集的一个有用方法是将精炼后的数据集转换为 JSON，然后只需复制生成的字符串，将其粘贴到 JS 文件中，然后将字符串解析为 JS 对象。首先，我们使用 pandas 创建一个只包含 `award_age` 和 `gender` 列的小数据集，然后生成所需的 JSON 对象数组：

```python
df_select = df[['gender', 'award_age']]
df_select.to_json(orient='records')
#'[{"gender":"male","award_age":57},{"gender":"male","award_age":80},
#{"gender":"male","award_age":49},{"gender":"male","award_age":59},
#{"gender":"male","award_age":49},{"gender":"male","award_age":46},...}]'
```

我们可以获取 JSON 字符串，将其粘贴到 JS 文件中，并使用内置的 JSON 库将字符串解析为 JS 对象数组：

```javascript
let data = JSON.parse('[{"gender":"male","award_age":57}
',{"gender":"male","award_age":80},'
'{"gender":"male","award_age":49},{"gender":"male","award_age":59},'
'{"gender":"male","award_age":48}, ... ]')
```

有了数据，我们需要一个带有图表容器（ID 为 `award_age`）的小型 HTML 脚手架来容纳 Plotly 图表：

```html
<div class="main">
  <h1 class='title'>The Nobel Prize</h1>
  <!-- ... -->
    <div class="chart-wrapper">
      <div class='chart' id='award_age'></div> 
  </div>

</div>

<script src="https://cdn.plot.ly/plotly-2.9.0.min.js"></script>
```

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO11-1)

我们将使用此容器的 ID 来告诉 Plotly 在哪里构建图表。



我们现在可以构建第一个 JS 原生 Plotly 图表。其模式与我们在笔记本中看到的 Python Plotly 绘图一致。首先，我们创建一个包含一些图表对象的数据数组（`traces`），然后创建一个布局来提供标题、标签、颜色等。接着，我们使用`newPlot`来构建图表。与 Python 的主要区别在于，`newPlot`的第一个参数是构建图表的容器的 ID：

```javascript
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

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO12-1)

按照 Plotly 的常规模式，我们首先创建一个图表对象数组。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO12-2)

我们使用 JS 数组的`map`方法配合简写的箭头函数，来生成获奖者性别和年龄的数组。

![3](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO12-3)

Plotly 会将图表渲染到我们 ID 为`'award_age'`的`div`容器中。

生成的提琴图如图 14-7 所示。

![dpj2 1407](img/dpj2_1407.png)

###### 图 14-7. 使用 Plotly JS 绘制的提琴图

如你所见，Plotly 的 JS API 与 Python API 一致，甚至可以说更为简洁。将数据传递与图表构建分离，使得代码库更易于维护，也意味着调整和优化无需返回 Python API。对于小型数据草图，解析 JSON 字符串可以快速完成任务。

但如果你想手头有更大的数据集，并真正利用 JS Web 环境的强大功能，标准的数据传递方式是通过 JSON 文件。^(6) 对于几兆字节的数据集，这为数据可视化者提供了最大的灵活性。

## 获取 JSON 文件

将数据传递到网页的另一种方式是将 DataFrame 导出为 JSON，然后使用 JavaScript 来获取它，进行任何必要的进一步处理，然后将其传递给原生的 JS 图表库（或 D3）。这是一个非常灵活的工作流程，为 JS 数据可视化提供了最大的自由度。

这种权力分离，让 Python 专注于其数据处理优势，而 JavaScript 专注于其卓越的数据可视化能力，提供了一个数据可视化的最佳平衡点，也是制作雄心勃勃的 Web 数据可视化最常见的方法。

首先，我们将使用专用方法将诺贝尔获奖者 DataFrame 保存为 JSON。通常我们希望数据以对象数组的形式呈现，这需要`orient`参数设置为`'records'`：

```python
df.to_json('nobel_winners.json', orient='records')
```

有了 JSON 数据集，让我们像上一节那样，使用 JavaScript API 来生成一个 Plotly 图表。我们需要一点 HTML，包括一个用于构建图表的带 ID 的容器，以及一个用于导入我们 JS 代码的脚本链接：

```html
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

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO13-1)

我们将使用 ID 来告诉 Plotly 在哪里构建图表。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO13-2)

从 scripts 文件夹导入 index JS 文件。

在我们的 JS 入口点，我们使用 D3 非常方便的[rollup 方法](https://oreil.ly/wLVAZ)来按性别和类别对诺贝尔数据集进行分组，然后通过获取返回的成员数组的长度来提供组大小：

```javascript
// scripts/index.js
d3.json('data/nobel_winners.json').then(data => {
  console.log("Dataset: ", data)
  makeChart(data)
})
```

控制台显示了我们的获奖者数组：

```json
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

在`makeChart`函数中，我们使用 D3 非常方便的[rollup 方法](https://oreil.ly/wLVAZ)来按性别和类别对诺贝尔数据集进行分组，然后通过获取返回的成员数组的长度来提供组大小：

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

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO14-1)

从获奖者对象数组中，`rollup`先按性别分组，再按类别分组，然后将结果组的数组大小/长度作为 JS Map 给出：`{male: {Physics: 199, Economics: 74, ...}, female: {...}}`。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO14-2)

我们使用 JS 的`...`[展开运算符](https://oreil.ly/ZsIzM)从类别键生成一个数组，然后对其进行排序，以生成我们水平条形图的 y 值。

![3](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO14-3)

我们将排序后的类别映射到它们的组值，以提供条形图的高度。

![4](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO14-4)

我们增加了水平条形图的左边距，以适应较长的标签。

生成的条形图如图 14-8 所示。有了完整的诺贝尔获奖者数据集，无需在 Python 和 JS 之间切换上下文，就可以轻松生成各种图表。Plotly API 非常直观且易于探索，使其成为数据可视化工具集的绝佳补充。让我们看看用几个 HTML+JS 自定义控件扩展它有多容易。

![dpj2 1408](img/dpj2_1408.png)

###### 图 14-8. 使用 Plotly JS 绘制的条形图

## 使用 JavaScript 和 HTML 实现用户驱动的 Plotly

正如我们在“使用 Plotly 添加自定义控件”中看到的，Plotly 允许你在 Python 中添加自定义控件，如按钮或下拉菜单，这些可以作为 JS 驱动的 HTML 控件转移到 Web 上。虽然这是 Plotly 一个非常有用的功能，但它有点局限，特别是在这些小部件的放置和样式方面。更新 Plotly Web 图表的另一种方法是使用原生的 JS+HTML 控件来更改图表、过滤数据集或调整样式。事实证明这相当容易做到，并且，掌握一点 JS 知识，它代表了一种更灵活、更强大的控制设置。



让我们使用刚刚在"使用原生 JavaScript 和 Plotly 创建图表"中构建的图表之一，来演示一些 JavaScript 自定义控件。我们将添加一个下拉菜单，允许用户更改显示的 x 轴分组。两个显而易见的选项是现有的按性别分类，以及按奖项类别对年龄进行分组。

首先，我们将在页面中添加一个 HTML 下拉菜单（`select`），并使用一些 flex-box CSS 将其居中：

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

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO15-1)

这个 `select` 标签将包含 `option` 标签，这些标签将通过 JS 和 D3 添加。

一些 CSS 将使 `controls` 容器中的任何控件居中，并调整字体样式：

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

现在我们有了一些可以构建的 HTML，我们将使用一些 JS 和 D3 将 `select` 标签添加到我们的分组控件中。但首先，我们将调整 Plotly 的绘图函数，使其能够使用新的分组进行更新。JSON 数据像以前一样导入，但现在数据存储为一个局部变量，并用于更新 Plotly 小提琴图。这个 `updateChart` 函数使用 Plotly 的 [`update` 方法](https://oreil.ly/tayov) 来创建图表。它的工作方式类似于 `newPlot`，但旨在在数据或布局发生变化时调用，以高效地重绘图表以反映任何更改。

我们还有一个新的 `selectedGroup` 变量，它将在下拉菜单 `select` 中用于更改正在绘制的字段：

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
    title: "Age distributions of the Nobel prizewinners",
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

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO16-1)

`selectedGroup` 变量允许用户更改 x 轴分组。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO16-3)

我们希望奖项分组按字母顺序呈现（从 *Chemistry* 开始），因此对布局进行此更改。

![3](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO16-4)

我们调用 `update` 而不是 `newPlot`，它具有相同的签名，但用于反映数据（`traces`）或布局的更改。

有了 `updateChart` 方法，我们现在需要添加选择选项和一个回调函数，以便在用户更改奖项分组时调用：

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

![1](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO17-1)

对于每个可用的分组，我们使用 D3 通过 ID 选择下拉菜单，并附加一个 `<option>` 标签，其文本和值设置为分组字符串。

![2](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO17-2)

这通过将 `selected` 属性设置为 true 来确保初始选择是 `selectedGroup` 的值。

![3](img/#ch14.xhtml_co_bringing_your_charts_to_the_web_with_matplotlib_and_plotly_CO17-3)

我们使用 D3 在进行选择时添加一个回调函数。在这里，我们获取选项的值（*gender* 或 *category*），并用它来设置 `selectedGroup` 变量。然后我们更新图表以反映这一变化。

现在连接完成，我们有了一个分组下拉菜单，可以更改小提琴图以反映所选的分组。图 14-9 显示了选择奖项类别分组的结果。请注意，Plotly 会自动旋转类别分组标签以防止重叠。

![dpj2 1409](img/dpj2_1409.png)

###### 图 14-9. 添加一个下拉菜单来控制 Plotly

我们将在后面的章节中看到更多 HTML 控件的实际应用，其中将演示按钮和单选框。在 JS 中创建控件比 Python 驱动的选项灵活得多，代价是需要少量的网页开发技巧。

# 总结

在本章中，我们已经了解了如何将笔记本探索中的最佳图表转换为网页演示。有许多可用的选项，从静态 PNG（可能带有一些额外的 Matplotlib 样式）到交互式 Plotly 图表，使用自定义 JavaScript 控件。数据可以嵌入在 Plotly 图表调用中，使用 Plotly 的离线库生成，或作为 JSON 字符串（适合数据草图）或文件导入。

Plotly 是一个很好的图表库，在学习 Python API 的过程中，你几乎也学会了 JS API——这是一个很大的优势。对于常规和一些专门的（例如，机器学习）图表，它是一个很好的选择。对于任何稍微定制或复杂的东西，D3 提供了更多的功能，我们将在接下来的章节中看到。

^(1) [Bokeh](https://bokeh.org) 是一个值得考虑的替代方案。

^(2) 你可以使用 DataFrame 的 `T` 运算符轻松地将你的 DataFrame 转置为所需的列式形式。

^(3) 有关 Plotly 的线条样式选项，请参阅 [*https://oreil.ly/zUyxK*](https://oreil.ly/zUyxK)。

^(4) 有关一些演示，请参阅 [Plotly 网站](https://plotly.com/python)。

^(5) 有关更多详细信息，请参阅 [*https://oreil.ly/8UDgA*](https://oreil.ly/8UDgA)。

^(6) 对于使用大型数据集的更高级、用户驱动的数据可视化，带有 API 的数据服务器是另一种途径。

# 第 15 章. 构想诺贝尔奖可视化

在第 13 章中，我们探索了诺贝尔奖数据集，寻找基于数据中能够吸引和教育观众的方面来讲述有趣的故事。我们发现了一些有趣的片段，其中包括：

*   玛丽亚·格佩特，除了居里夫人之外唯一获得物理学诺贝尔奖的女性

*   二战后美国诺贝尔奖的激增，超过了三个最大的欧洲获奖国（英国、德国和法国）不断下降的总数

*   大陆奖项分布的差异

*   当奖项总数按人口规模调整时，斯堪的纳维亚国家的主导地位

这些以及许多其他叙述需要特定类型的可视化。比较各国的诺贝尔奖数量可能最好通过传统的条形图来实现，而地理奖项分布则需要地图。在本章中，我们将尝试设计一个现代的、交互式的可视化，其中包含我们在探索数据集时发现的一些关键故事。



# 目标受众是谁？

构思可视化作品时，首要考虑的是其目标受众。为画廊或博物馆展示而设计的可视化作品，与用于内部仪表盘的作品可能大相径庭，即使它们使用的是同一数据集。本书所设想的诺贝尔奖可视化作品，其主要约束在于它需要教授 D3 及创建现代交互式网页可视化所需 JavaScript 的关键子集。这是一个相当非正式的数据可视化，旨在兼具娱乐性和信息性，无需面向专业受众。

# 选择视觉元素

我们诺贝尔奖可视化作品的首要约束是它必须足够简单，以便教学并提供一套关键的 D3 技能。但即使没有这个约束，限制任何可视化的范围也可能是明智的。这个范围在很大程度上取决于具体情境，^(1) 但正如在许多学习情境中一样，少即是多。过多的交互性可能会让用户不堪重负，并稀释我们可能希望讲述的任何故事的影响力。

考虑到这一点，让我们来看看我们希望包含的关键元素以及它们将如何进行视觉排列。

某种形式的菜单栏是必不可少的，它允许用户与可视化交互并操作数据。其功能将取决于我们选择讲述的故事，但它肯定会提供某种方式来探索或筛选数据集。

理想情况下，可视化应按年份展示每个奖项，并且当用户通过菜单栏细化数据时，该展示应能自动更新。考虑到国家和地区趋势值得关注，应包含一张地图，突出显示所选的获奖国家，并给出其获奖数量的某种指示。条形图是比较各国获奖数量的最佳方式，它也应能动态适应任何数据变化。还应提供选择，以衡量各国获奖的绝对数量或考虑各自人口规模后的人均数量。

为了个性化可视化，我们应该能够选择单个获奖者，展示任何可用的图片以及我们从维基百科抓取的简短传记。这需要一个当前选定获奖者的列表和一个用于展示所选个人的窗口。

上述元素提供了足够的范围来讲述我们在上一章发现的关键故事，并且稍加调整就应该能适应标准的表单尺寸。^(2)

我们的诺贝尔奖可视化作品对所有设备使用固定尺寸，这意味着为了适应较小的设备（如上一代智能手机或平板电脑），需要在更大、更高分辨率的设备上做出妥协。我发现对于许多可视化工作，固定尺寸能让你对视觉内容块、信息框、标签等的特定放置位置进行所需的控制。对于某些可视化，特别是多元素仪表盘，可能需要采用不同的方法。[响应式网页设计 (RWD)](https://oreil.ly/AURTe) 试图调整你可视化的外观和感觉，以针对特定设备进行优化。一些流行的 CSS 库，如 [Bootstrap](https://getbootstrap.com)，会检测设备尺寸（例如，分辨率为 1,280×800 像素的平板电脑）并更改应用的样式表，以充分利用可用的屏幕空间。如果你需要精确控制视觉元素的放置，指定固定尺寸并在其中使用绝对定位是可行的方法。然而，你应该意识到 RWD 的挑战，特别是在需要构建多组件仪表盘等场景时。

现在，让我们来确定诺贝尔奖可视化作品各个元素的外观、感觉和要求，从主要的用户控件——菜单栏开始。

# 菜单栏

交互式可视化由用户选择选项、点击元素、操作滑块等驱动。这些操作允许用户定义可视化的范围，这就是为什么我们要首先处理它们。我们的用户控件将作为工具栏出现在可视化界面的顶部。

驱动有趣发现的一种标准方式是允许用户在关键维度上筛选数据。我们诺贝尔奖可视化作品的明显选项是类别、性别和国家，这也是我们上一章探索的重点。这些筛选器应该是累积的，因此，例如，选择性别为女性、类别为物理学，应该返回两位获奖的女性物理学家。除了这些筛选器，我们还应该有一个单选按钮，用于在国家获奖者的绝对数量和人均数量之间进行选择。

图 15-1 展示了一个符合我们要求的菜单栏。它位于我们可视化界面的顶部，包含用于筛选所需维度的选择器和一个用于选择国家获奖者指标（绝对数量或人均数量）的单选按钮。

![dpj2 1501](img/dpj2_1501.png)

###### 图 15-1. 用户控件

菜单栏将位于我们可视化界面的关键组件之上，该组件是一个展示所有诺贝尔奖随时间变化的图表。接下来让我们描述它。

# 按年份展示的奖项

上一章展示了许多关于诺贝尔奖按国家分布的有趣历史趋势。我们还看到，尽管女性获奖者近年来有所增加，但在科学领域她们仍然远远落后。发现这些趋势的一种方法是在时间轴上展示所有诺贝尔奖，并提供一个筛选器，允许用户按性别、国家和类别（使用刚才讨论的菜单栏）选择奖项。

如果我们把可视化宽度设为 1,000 像素，那么要覆盖 114 年的奖项，每个奖项大约允许 8 个像素，足以区分它们。任何单一年份颁发的最高奖项数量是 14 个，发生在 2000 年，这为该元素提供了最小高度，即 8×14 像素，约 120 像素。用颜色编码表示类别的圆形，似乎是表示单个奖项的好方法，给我们一个类似于图 15-2 所示的图表。

![dpj2 1801](img/dpj2_1801.png)

###### 图 15-2. 按年份展示的诺贝尔奖时间轴，按类别颜色编码

单个奖项是可视化的核心，因此我们将这个时间轴突出地放置在顶部，位于我们的中心元素之上，该中心元素应该是一张地图，反映奖项的国际性质，并允许用户看到任何全球趋势。

# 展示所选诺贝尔奖国家的地图

地图绘制是 D3 的优势之一，提供了许多全球投影方式，从经典的墨卡托投影到 3D 球面呈现。^(3) 尽管地图显然引人入胜，但它们也经常被过度使用，并且在呈现非地理数据时可能不恰当。例如，除非你非常小心，否则较大的地理区域，如欧洲国家或美国各州，往往会压倒较小的区域，即使后者的人口要多得多。当你呈现人口统计信息时，这种偏差很难避免，并可能导致误报。^(4)

但诺贝尔奖是一个国际性奖项，按大洲分布的奖项情况值得关注，这使得全球地图成为描绘筛选后数据的好方法。如果我们在每个国家的中心叠加一个实心圆来反映奖项指标（绝对数量或人均数量），那么我们就可以避免偏向于较大的陆地。在欧洲，有许多陆地面积相对较小的国家，这些圆圈会相交。通过使它们略微透明，^(5) 我们仍然可以看到叠加的圆圈，并且通过叠加不透明度，可以给出奖项密度的感觉。图 15-3 展示了这一点。

![dpj2 1901](img/dpj2_1901.png)



# 图 15-3. 奖项的全球分布

我们将为地图提供一个小提示框，这既是演示如何构建这个便捷可视化组件的方式，也有助于识别国家名称。图 15-4 展示了我们的目标效果。

![dpj2 1906](img/dpj2_1906.png)

# 图 15-4. 为我们的诺贝尔奖地图设计的简单提示框

较大的元素中，最后一个将放置在地图下方：一个条形图，允许用户清晰地比较各国的诺贝尔奖数量。

# 显示各国获奖者数量的条形图

有大量证据表明，条形图非常适合进行数值比较。^(6) 一个可重新配置的条形图为我们的可视化提供了极大的灵活性，使其能够呈现用户导向的数据筛选、指标选择（即绝对数量与人均数量）等结果。

图 15-5 展示了我们将用于比较选定国家获奖情况的条形图。坐标轴刻度和条形都应动态响应用户交互，由菜单栏驱动（参见图 15-1）。条形图状态之间的动画过渡效果会很好，并且（正如我们将在“过渡”中看到的）使用 D3 基本上可以免费获得。除了美观之外，有理由认为这种过渡也是有效的沟通方式。请参阅这篇[斯坦福大学论文](https://stanford.io/1Ue3cBR)，了解动画过渡在数据可视化中的有效性见解。

![dpj2 1505](img/dpj2_1505.png)

# 图 15-5. 条形图组件

在地图和条形图的旁边，我们将放置当前选定获奖者的列表和一个传记框，允许用户了解单个获奖者的信息。

# 选定获奖者列表

我们希望用户能够选择单个获奖者，并在可用时显示其迷你传记和照片。实现这一点最简单的方法是使用一个列表框，显示当前选定的获奖者，这些获奖者是使用菜单栏选择器从完整数据集中筛选出来的。按年份降序排列是一个合理的默认设置。虽然我们可以允许列表按列排序，但这似乎是一个不必要的复杂化。

一个带有列标题的简单 HTML 表格应该就能完成这项工作。它看起来会像图 15-6。

![dpj2 1506](img/dpj2_1506.png)

# 图 15-6. 选定获奖者列表

该列表将有可点击的行，允许用户选择单个获奖者，以显示在我们的最后一个元素——一个小型传记框中。

## 带图片的迷你传记框

诺贝尔奖是颁发给个人的，每个人都有自己的故事。为了使我们的可视化更具人性化并丰富其内容，我们应该使用我们从维基百科抓取的个人迷你传记和图片（参见第 6 章），以显示从列表元素中选择个人的结果。

图 15-7 展示了一个传记框，其顶部有彩色边框，表示奖项类别，颜色与我们的时间图表（图 15-2）共享，右上角有照片（如果可用），以及维基百科传记条目的前几段。

![dpj2 1507](img/dpj2_1507.png)

# 图 15-7. 选定获奖者的迷你传记（如果可用则包含图片）

传记框完成了我们的可视化组件集合。现在我们可以将它们组合在我们指定的 1000×800 像素框架中。

# 完整的可视化

图 15-8 展示了我们完整的诺贝尔奖可视化，包含五个关键元素以及最顶部的用户控件，排列在 1000×800 像素的框架内。因为我们决定时间线应占据首要位置，而全球地图又占据了中心位置，其他元素便自行排列。条形图需要额外的宽度来容纳所有 58 个国家的带标签条形，而选定获奖者列表和迷你传记则很好地放置在右侧。

![dpj2 1601](img/dpj2_1601.png)

# 图 15-8. 完整的诺贝尔奖可视化

在进入下一章之前，让我们总结一下我们的构想，在下一章中，我们将看到如何实现它们。

# 总结

在本章中，我们构想了我们的诺贝尔奖可视化，确立了讲述上一章探索中发现的关键故事所需的最小视觉元素集。这些元素整齐地融入了我们的完整作品中，如图 15-8 所示。在接下来的章节中，我将向你展示如何构建各个元素，以及如何将它们拼接在一起，形成一个现代的、交互式的网络可视化。我们将从 D3 的温和介绍开始，通过一个简单的条形图故事。

^(1) 一个为专家设计的专用仪表板，可以比通用教育可视化容忍更多的功能。

^(2) 使用像素度量时，值得跟踪不断变化的设备分辨率。截至 2022 年 5 月，几乎所有设备都能容纳 1000×800 像素的可视化。

^(3) 这些 3D 正交投影是“假的”，因为它们不使用 3D 图形上下文，例如 WebGL。这里有一些来自 [Jason Davies](https://oreil.ly/E7Rf3)、[observablehq](https://oreil.ly/mi2TC) 和 [nullschool](https://oreil.ly/dLUlD) 的优秀示例。

^(4) 参见 [xkcd](https://xkcd.com/1138) 的一个例子。

^(5) 通过 CSS 属性 `opacity` 调整 RGBA 代码中的 alpha 通道，从 `0`（无）到 `1`（完全）。

^(6) 参见 Stephen Few 富有洞察力的[博客文章](https://oreil.ly/TAK5T)。

# 第 16 章. 构建可视化

在第 15 章中，我们使用了 pandas 对诺贝尔奖数据集探索的结果（参见第 11 章）来构想一个可视化。图 16-1 展示了我们构想的可视化，在本章中，我们将看到如何利用 JavaScript 和 D3 的强大功能来构建它。

![dpj2 1601](img/dpj2_1601.png)

# 图 16-1. 我们的目标，一个诺贝尔奖可视化

我将展示我们构想的视觉元素如何结合，将我们刚刚清洗和处理的诺贝尔数据集转化为一个交互式的网络可视化，只需轻轻一按开关，即可部署到数十亿台设备上。但在深入细节之前，让我们先看看现代网络可视化的核心组件。

# 准备工作

在开始构建诺贝尔奖可视化之前，让我们考虑将要使用的核心组件以及我们将如何组织文件。

## 核心组件

正如我们在“带有占位符的基本页面”中看到的，构建现代网络可视化需要四个关键组件：

*   一个 HTML 骨架，用于挂载我们的 JavaScript 创作

*   一个或多个 CSS 文件，用于控制数据可视化的外观和感觉

*   JavaScript 文件本身，包括你可能需要的任何第三方库（D3 是我们最大的依赖项）

*   最后但同样重要的是，要转换的数据，最好是 JSON 或 CSV（如果是完全静态数据）格式

在我们开始查看数据可视化组件之前，让我们先为我们的诺贝尔奖可视化（Nobel-viz）项目建立文件结构，并确定我们将如何向可视化提供数据。

## 组织你的文件




示例 16-1 展示了我们项目目录的结构。按照惯例，我们在根目录下有一个`index.xhtml`文件，以及一个`static`目录，其中包含我们可视化项目所使用的所有库和资源（图像和数据）。

##### 示例 16-1\. 我们 Nobel-viz 项目的文件结构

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

我们将要使用的静态数据文件，包括一个 TopoJSON 世界地图（参见第 19 章）以及我们从网上获取的国家数据（参见“获取诺贝尔数据可视化的国家数据”）。

![2](img/#ch16.xhtml_co_building_a_visualization_CO1-2)

我们使用 Scrapy 在“使用管道抓取文本和图像”中抓取的诺贝尔奖得主照片。

![3](img/#ch16.xhtml_co_building_a_visualization_CO1-3)

`js`子目录包含我们的 Nobel-viz JavaScript 模块文件（`.mjs`），按核心元素划分，并以`nbviz_`开头。

## 提供数据

我们在第 6 章中抓取的包含迷你传记的完整诺贝尔数据集，数据量约为三兆字节，压缩用于网络传输时会小得多。按照现代网页的标准，这并不算大量数据。事实上，平均网页大小大约在 2MB 到 3MB 之间。^(1) 尽管如此，它已接近一个临界点，我们或许可以考虑将其拆分成更小的块，按需加载。我们也可以通过 Web 服务器（参见第 13 章）配合 SQLite 等数据库动态提供数据。目前，初始等待时间的小小不便，被之后快速的性能所补偿，因为所有数据都被浏览器缓存了。而且，只进行一次初始数据获取也使事情变得简单得多。

对于我们的诺贝尔可视化项目，我们将从一个数据目录（参见示例 16-1，#2）提供所有数据，在应用初始化时获取。

# HTML 骨架

尽管我们的诺贝尔可视化包含多个动态组件，但所需的 HTML 骨架却出奇地简单。这体现了本书的一个核心主题——为编程数据可视化搭建舞台，你只需要非常少的传统 Web 开发知识。

示例 16-2 展示了在加载时创建可视化的`index.xhtml`文件。三个组成部分是：

1.  导入一个 CSS 样式表`style.css`，用于设置字体、内容块位置等。

2.  用于我们可视化元素的 HTML 占位符，其 ID 格式为`nobel-[foo]`。

3.  JavaScript；首先是第三方库，然后是我们自己的脚本。

我们将在接下来的章节中详细介绍各个 HTML 部分，但我想让你先看看诺贝尔奖可视化中基本上全部的非编程元素。有了这个骨架，你就可以转向创造性编程的工作了，这是 D3 所鼓励和擅长的。当你习惯了在 HTML 中定义内容块，并用 CSS 固定尺寸和定位时，你会发现你越来越多地在做你最喜欢的事情：用代码操作数据。

### 提示

我发现将已识别的占位符（例如地图容器`<div id="nobel-map"></div>`）视为由其各自元素*拥有*的面板是很有帮助的。我们在主 CSS 或 JS^(2)文件中设置这些框架的尺寸和相对位置，而元素（例如我们的动态地图）会自适应其框架的大小。这使得非编程设计师可以通过 CSS 样式来改变可视化的外观和感觉。

##### 示例 16-2\. 我们单页可视化的 index.xhtml 访问文件




# CSS 样式

我们将在各自的章节中处理图表各个组件的样式（图 16-1）。本节将涵盖剩余的非特定 CSS，最重要的是我们元素内容块（*面板*）的尺寸和定位。

可视化的尺寸选择可能很棘手。如今有更多设备格式，智能手机、平板电脑、移动设备等具有各种不同的分辨率，例如“视网膜屏”^(3) 和全高清（1,920×1,080）。因此，像素尺寸比以前更加多样化，像素密度成为一个更有意义的指标。大多数设备会进行像素缩放来补偿这一点，这就是为什么即使智能手机拥有与大型台式显示器一样多的像素，你仍然可以阅读文本。此外，大多数手持设备都支持捏合缩放和平移，允许用户轻松聚焦于大型数据可视化的特定区域。对于我们的诺贝尔数据可视化，我们将选择 1,280×800 像素的折中分辨率，这在大多数台式显示器上看起来应该不错，并且在移动设备的横屏模式下也可用，包括我们 50 像素高的顶部用户控件。

首先，我们使用 `body` 选择器设置一些希望应用于整个文档的通用样式；指定了无衬线字体、灰白色背景和一些链接细节。我们还设置了可视化的宽度及其边距：

```css
body {
    font-family: "Helvetica Neue", Helvetica, Arial, sans-serif;
    background: #fefefe; 
    width: 1000px;
    margin: 0 auto; /* top and bottom 0, left and right auto */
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

这种颜色略低于纯白色（`#ffffff`），应该有助于使页面稍微不那么刺眼，更易于阅读。

![2](img/#ch16.xhtml_co_building_a_visualization_CO2-2)

默认的带下划线的超链接在我看来有点杂乱，所以我们移除了装饰。

我们的诺贝尔可视化有三个主要的 div 内容块，我们将它们绝对定位在 `#chart` div（它们的相对父元素）内。这些是主标题（`#title`）、一些关于可视化的信息（`#info`）和主容器（`#nbviz`）。标题和信息是目测放置的，主容器放置在距离页面顶部 90 像素处，以便为它们留出空间，并设置宽度为 100% 以使其扩展到可用空间。以下 CSS 实现了这一点：

```css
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

`chart-holder` 的高度设置为 750 像素，宽度为其父元素的 100%，并且 `position` 属性设置为 `relative`，这意味着其子面板的绝对定位将相对于其左上角。我们图表的底部有 20 像素的内边距：

```css
#chart-holder {
    width: 100%;
    height: 750px;
    position: relative;
    padding: 0 0 20px 0; /* top right bottom left */
}

#chart-holder svg { 
    width: 100%;
    height: 100%;
}
```

![1](img/#ch16.xhtml_co_building_a_visualization_CO3-1)

我们希望组件的 SVG 上下文能够扩展以适应其容器。

考虑到诺贝尔可视化的高度限制为 750 像素，我们的等距矩形地图^(4) 的宽高比为二，以及需要将超过 100 年的诺贝尔奖圆形指示器放入我们的时间图表中，尝试尺寸后，图 16-2 似乎是视觉元素尺寸的一个良好折中方案。

![dpj2 1602](img/dpj2_1602.png)



### 图 16-2. Nobel-viz 的尺寸

以下 CSS 代码用于定位和调整组件大小，如 图 16-2 所示：

```css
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

我们希望使用绝对定位，并相对于 `chart-holder` 父容器进行手动调整。

![2](img/#ch16.xhtml_co_building_a_visualization_CO4-2)

时间轴贯穿整个可视化区域的宽度。

![3](img/#ch16.xhtml_co_building_a_visualization_CO4-3)

你可以使用内边距让组件“呼吸”。

其他 CSS 样式是针对各个组件的，将在各自的章节中介绍。有了前面的 CSS，我们就有了一个 HTML 骨架，可以用 JavaScript 来充实我们的可视化。

# JavaScript 引擎

对于任何规模的可视化，尽早引入一些模块化设计是很好的。网络上的许多 D3 示例^(5)都是单页解决方案，将 HTML、CSS、JS 甚至数据都放在一个页面上。虽然这对于通过示例教学非常棒，但随着代码库的增长，情况会迅速恶化，修改变得困难，并增加了命名空间冲突等问题的可能性。

## 导入脚本

我们使用 `<script>` 标签将可视化所需的 JavaScript 文件包含在入口 *index.xhtml* 文件的 `<body>` 标签底部，如 示例 16-2 所示：

```html
<!DOCTYPE html>
<meta charset="utf-8">
...
<body>
...
  <!-- 第三方 JavaScript 库，主要基于 D3  --> 
  <script src="static/libs/d3.min.js"></script>
  <script src="static/libs/topojson.min.js"></script>
  <script src="static/libs/crossfilter.min.js"></script>
  <!-- 我们诺贝尔元素的 JavaScript 代码 -->
  <script src="static/js/nbviz_main.mjs"></script> 
</body>
```

![1](img/#ch16.xhtml_co_building_a_visualization_CO5-1)

我们使用第三方库的本地副本。

![2](img/#ch16.xhtml_co_building_a_visualization_CO5-2)

这是我们诺贝尔应用的主入口点，它在这里请求第一个数据集并启动显示流程。该模块导入了可视化所需的所有其他模块。

## 使用导入的模块化 JS

在本书的第一版中，使用了一种常见但相当笨拙的模式来建立一个 `nbviz` 命名空间，用于放置诺贝尔数据可视化各组件使用的函数、变量、常量等。这是一个例子，你很可能在其他地方遇到类似的模式：

```javascript
/* js/nbviz_core.js
/* global $, _, crossfilter, d3  */ 
(function(nbviz) {
     //... 模块的私有变量等..
     nbviz.foo = function(){ //... 
     };
}(window.nbviz = window.nbviz || {})); 
```

![1](img/#ch16.xhtml_co_building_a_visualization_CO6-1)

将变量定义为全局变量可以防止它们触发 [JSLint 错误](https://www.jslint.com)。

![2](img/#ch16.xhtml_co_building_a_visualization_CO6-2)

将此函数作为共享 `nbviz` 命名空间的一部分暴露给其他脚本。

![3](img/#ch16.xhtml_co_building_a_visualization_CO6-3)

如果 `nbviz` 对象存在则使用它，否则创建它。

每个 JS 脚本都使用这种模式封装，所有需要的脚本都通过主 *index.xhtml* 入口点中的 `<script>` 标签包含。随着跨浏览器对 JS 模块的支持，我们有了更清晰、更现代的方式来包含我们的 JavaScript，使用任何 Python 开发者都熟悉的模块化导入（参见 “JavaScript 模块”）。

我们现在只需在 *index.xhtml* 中包含我们的主 JS 模块，它将导入所有其他需要的模块：

```javascript
// static/js/nbviz_main.mjs
import nbviz from './nbviz_core.mjs'
import { initMenu } from './nbviz_menu.mjs'
import { initMap } from './nbviz_map.mjs'
import './nbviz_bar.mjs' 
import './nbviz_details.mjs'
import './nbviz_time.mjs'
```

![1](img/#ch16.xhtml_co_building_a_visualization_CO7-1)

导入这些模块是为了初始化它们的更新回调。我们将在本章后面看到这是如何工作的。

在接下来的章节中，将详细解释用于生成可视化元素的 JavaScript/D3。首先，我们将处理数据在 Nobel-viz 中的流动，从（数据）服务器到客户端浏览器，以及在客户端内部由用户交互驱动的流动。

## 基本数据流

在任何复杂度的项目中，处理数据的方式有很多种。对于交互式应用，特别是数据可视化，我发现最健壮的模式是拥有一个中央数据对象来缓存当前数据。除了缓存的数据，我们还有一些活跃的反映或该数据集的子集，存储在主数据对象中。例如，在我们的 Nobel-viz 中，用户可以选择数据的多个子集（例如，仅物理类别的获奖者）。

如果用户触发了不同的数据反映，例如选择人均奖项指标，则会设置一个标志^(6)（在这种情况下，`valuePerCapita` 被设置为 `0` 或 `1`）。然后我们更新所有视觉组件，那些依赖于 `valuePerCapita` 的组件会相应地调整。地图指示器的大小会改变，条形图会重新组织。

关键思想是确保视觉元素与任何用户驱动的数据更改同步。实现这一点的可靠方法是拥有一个单一的更新方法（这里称为 `onDataChange`），每当用户执行某些操作以更改数据时调用此方法。此方法会提醒所有活跃的视觉元素数据已更改，它们会相应地做出响应。

现在让我们看看应用的代码是如何组合在一起的，从共享的核心工具开始。

## 核心代码

加载的第一个 JavaScript 文件是 *nbviz_core.js*。此脚本包含我们可能希望在其他脚本之间共享的任何代码。例如，我们有一个 `categoryFill` 方法，它为每个类别返回特定的颜色。这被时间轴组件和传记框中的边框所使用。此核心代码包括我们可能希望隔离以进行测试的函数，或者仅仅是为了让其他模块不那么杂乱。

### 提示

在编程中，我们经常使用字符串常量作为字典键和比较值，以及在生成的标签中。很容易养成在需要时输入这些字符串的坏习惯，但更好的方法是定义一个常量变量。例如，与其使用 `'if option === "All Categories"'`，我们使用 `'if option === nbviz.ALL_CATS'`。在前一种情况下，误输入 `'All Categories'` 不会标记错误，这是一个潜在的事故。拥有一个 `const` 也意味着只需要一次编辑就可以更改字符串的所有出现。JavaScript 有一个较新的 `const` 关键字，使得强制常量性变得更容易一些，尽管它只防止变量被重新赋值。有关一些示例和 `const` 限制的分解，请参阅 [Mozilla 文档](https://oreil.ly/AlEbm)。

示例 16-3 展示了在其他模块之间共享的代码。任何打算供其他模块使用的内容都附加到共享的 `nbviz` 命名空间。

### 示例 16-3. nbviz_core.js 中的共享代码库



```
let nbviz = {}
nbviz.ALL_CATS = '所有类别'
nbviz.TRANS_DURATION = 2000 // 视觉过渡的时间（毫秒）
nbviz.MAX_CENTROID_RADIUS = 30
nbviz.MIN_CENTROID_RADIUS = 2
nbviz.COLORS = { palegold: '#E6BE8A' } // 使用的任何命名颜色

nbviz.data = {} // 我们的主要数据存储
nbviz.valuePerCapita = 0 // 指标标志
nbviz.activeCountry = null
nbviz.activeCategory = nbviz.ALL_CATS

nbviz.CATEGORIES = [
    "化学", "经济学", "文学", "和平",
    "物理学", "生理学或医学"
];
// 接受一个类别（如物理学）并返回一种颜色
nbviz.categoryFill = function(category){
    var i = nbviz.CATEGORIES.indexOf(category);
    return d3.schemeCategory10[i]; 
};

let nestDataByYear = function(entries) {          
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

我们使用 D3 内置的一种颜色方案来提供奖项类别的颜色。`schemeCategory10` 是一个包含 10 个十六进制颜色代码的数组（`['#1f77b4', '#ff7f0e',...]`），我们通过类别索引来访问它们。

![2](img/#ch16.xhtml_co_building_a_visualization_CO8-2)

这个以及后续的空方法将在后续章节中结合使用场景进行详细解释。

![3](img/#ch16.xhtml_co_building_a_visualization_CO8-3)

当数据集发生变化时（在应用初始化之后，这是由用户驱动的），会调用此函数来更新诺贝尔奖可视化元素。由组件模块设置并存储在 `callbacks` 数组中的更新回调函数会被依次调用，触发任何必要的视觉变化。详情请参阅“基本数据流”。

![4](img/#ch16.xhtml_co_building_a_visualization_CO8-4)

`nbviz` 对象包含实用函数、常量和变量，是此模块的默认导出，被其他模块导入，因此 `import nbviz from ​./⁠nbviz_core`。

掌握了核心代码后，让我们看看如何通过使用 D3 的实用方法获取静态资源来初始化我们的应用。

## 初始化诺贝尔奖可视化

为了启动应用，我们需要一些数据。我们使用 D3 的 `json` 和 `csv` 辅助函数来加载数据并将其转换为 JavaScript 对象和数组。`Promise.all`^(7) 方法用于同时发起这些数据请求，等待所有四个请求完成，然后将数据传递给指定的处理函数，在本例中是 `ready`：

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
    // 存储我们的国家数据集
    nbviz.data.countryData = countryData
    nbviz.data.winnersData = winnersData
    //...
}
```

![1](img/#ch16.xhtml_co_building_a_visualization_CO9-1)

同时发起对四个数据文件的请求。静态文件包括一个世界地图（110 米分辨率）和一些我们将在可视化中使用的国家数据。

![2](img/#ch16.xhtml_co_building_a_visualization_CO9-2)

返回给 `ready` 的数组使用 [JavaScript 解构](https://oreil.ly/RZzXm) 将顺序数据分配给各自的变量。

如果我们的数据请求成功，`ready` 函数将接收到请求的数据，我们就可以开始将数据发送给视觉元素了。

## 准备就绪

在 `Promise.all` 方法发起的延迟数据请求完成后，它会调用指定的 `ready` 函数，并按添加顺序将数据集作为参数传递。

`ready` 函数如示例 16-4 所示。如果数据下载没有错误，我们使用获奖者数据创建活动过滤器（借助 Crossfilter 库），该过滤器将允许用户根据类别、性别和国家选择诺贝尔奖获得者的子集。然后我们调用一些初始化方法，最后使用 `onDataChange` 方法触发数据可视化视觉元素的绘制，更新条形图、地图、时间线等。图 16-3 中的示意图展示了数据变化的传播方式。

##### 示例 16-4\. 当初始数据请求完成时调用 `ready` 函数

```
//...
  function ready([worldMap, countryNames, countryData, winnersData]) {
    // 存储我们的国家数据集
    nbviz.data.countryData = countryData
    nbviz.data.winnersData = winnersData
    // 创建我们的过滤器及其维度
    nbviz.makeFilterAndDimensions(winnersData) 
    // 初始化菜单和地图
    initMenu()
    initMap(worldMap, countryNames)
    // 使用完整的获奖者数据集触发更新
    nbviz.onDataChange()
  }
```

![1](img/#ch16.xhtml_co_building_a_visualization_CO10-1)

此方法使用新加载的诺贝尔奖数据集创建过滤器，该过滤器将允许用户选择要可视化的数据子集。详情请参阅“使用 Crossfilter 过滤数据”。

我们将在“使用 Crossfilter 过滤数据”中介绍 Crossfilter 库时，了解 `makeFilterAndDimensions` 方法（示例 16-4，![1](img/1.png)）是如何工作的。目前，我们将假设我们有一种方法可以通过某些菜单选择器（例如，选择所有女性获奖者）获取用户当前选择的数据。

![dpj2 1603](img/dpj2_1603.png)

###### 图 16-3\. 应用程序的主要数据流

## 数据驱动的更新

在 `ready` 函数中初始化菜单和地图后（我们将在各自的章节中了解其工作原理：地图见第 19 章，菜单见第 21 章），我们使用在 *nbviz_core.js* 中定义的 `onDataChange` 方法触发视觉元素的更新。`onDataChange`（参见示例 16-5）是一个共享函数，每当显示的数据集因用户交互而改变，或者用户选择不同的国家奖项指标（例如，衡量人均而非绝对数量）时，都会调用它。

##### 示例 16-5\. 当所选数据改变时调用以更新视觉元素的函数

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

当数据变化时，组件回调函数会被依次调用，触发反映新数据所需的任何视觉变化。

当模块首次被导入时，它们会将其回调函数添加到核心模块的 `callbacks` 数组中。例如，条形图模块：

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

当主核心更新函数调用此回调函数时，本地更新函数会使用国家数据来更改条形图。



时间轴、地图和条形图所使用的主要数据集，由 `getCountryData` 方法生成。该方法按国家对获奖者进行分组，并添加一些国家信息，即人口规模和国际字母代码。示例 16-6 对此方法进行了分解说明。

##### 示例 16-6\. 创建主要国家数据集

```
nbviz.getCountryData = function() {
    var countryGroups = nbviz.countryDim.group().all(); 

    // 制作主要数据球
    var data = countryGroups.map( function(c) { 
        var cData = nbviz.data.countryData[c.key]; 
        var value = c.value;
        // 如果是人均值，则除以人口规模
        if(nbviz.valuePerCapita){
            value = value / cData.population; 
        }
        return {
            key: c.key, // 例如，日本
            value: value, // 例如，19（奖项）
            code: cData.alpha3Code, // 例如，JPN
        };
    })
        .sort(function(a, b) { 
            return b.value - a.value; // 降序
        });

    return data;
};
```

![1](img/#ch16.xhtml_co_building_a_visualization_CO13-1)

`countryDim` 是我们的 Crossfilter 维度之一（参见“使用 Crossfilter 过滤数据”），此处提供分组键和值计数（例如，`{key:Argentina, value:5}`）。

![2](img/#ch16.xhtml_co_building_a_visualization_CO13-2)

我们使用数组的 `map` 方法，从我们的国家数据集中添加组件，创建一个新数组。

![3](img/#ch16.xhtml_co_building_a_visualization_CO13-3)

使用我们的分组键（例如，澳大利亚）获取国家数据。

![4](img/#ch16.xhtml_co_building_a_visualization_CO13-4)

如果 `valuePerCapita` 单选开关打开，那么我们将奖项数量除以该国的人口规模，得出一个*更公平的*相对奖项统计。

![5](img/#ch16.xhtml_co_building_a_visualization_CO13-5)

使用 `Array` 的 `sort` 方法使数组按值降序排列。

我们诺贝尔可视化元素的更新方法都利用了由 Crossfilter 库过滤的数据。现在让我们看看这是如何实现的。

## 使用 Crossfilter 过滤数据

由 D3 的创建者 Mike Bostock 和 Jason Davies 开发的 Crossfilter^(8) 是一个高度优化的库，用于使用 JavaScript 探索大型多变量数据集。它速度非常快，可以轻松处理远大于我们诺贝尔奖数据集的数据集。我们将使用它来按类别、性别和国家维度过滤我们的获奖者数据集。

选择 Crossfilter 略显雄心勃勃，但我想展示它的实际应用，因为我个人发现它非常有用。它也是流行的 D3 图表库 [*dc.js*](https://dc-js.github.io/dc.js) 的基础，这证明了它的实用性。尽管 Crossfilter 可能有点难以掌握，特别是当我们开始交叉维度过滤器时，但大多数用例都遵循一个可以快速吸收的基本模式。如果你发现自己需要切割和切片大型数据集，Crossfilter 的优化将被证明是一个福音。

### 创建过滤器

在初始化诺贝尔可视化时，*nbviz_core.js* 中定义的 `makeFilterAndDimensions` 方法会从 *nbviz_main.js* 的 `ready` 方法中调用（参见“准备就绪”）。`makeFilterAndDimensions` 使用新加载的诺贝尔奖数据集来创建一个 Crossfilter 过滤器和一些基于它的维度（例如，奖项类别）。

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
    // 添加我们的过滤器并创建类别维度
    nbviz.filter = crossfilter(winnersData);
    //...
};
```

Crossfilter 的工作原理是允许你对数据创建维度过滤器。你通过将一个函数应用于对象来实现这一点。最简单的情况是，这会基于单个类别创建一个维度——例如，按性别。这里我们创建用于过滤诺贝尔奖的性别维度：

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

当我们开始应用多个维度过滤器时，Crossfilter 真正发挥了它的作用，允许我们将数据切片和切块成我们所需的任何子集，所有这些都以惊人的速度实现。^(10)

让我们清除性别维度并添加一个新的维度，按获奖类别过滤。要重置一个维度，^(11) 请在不带参数的情况下应用 `filter` 方法：

```
nbviz.genderDim.filter();
nbviz.genderDim.top(Infinity) // 完整的 Array[858] 个对象
```

我们现在将创建一个新的奖项类别维度：

```
nbviz.categoryDim = nbviz.filter.dimension(function(o) {
    return o.category;
});
```

我们现在可以按顺序过滤性别和类别维度，从而找到，例如，所有女性物理学奖得主：

```
nbviz.genderDim.filter('female');
nbviz.categoryDim.filter('Physics');
nbviz.genderDim.top(Infinity);
// 输出：
// [
//  {name:"Marie Sklodowska-Curie", category:"Physics",...
//  {name:"Maria Goeppert-Mayer", category:"Physics",...
// ]
```

注意，我们可以选择性地打开和关闭过滤器。因此，例如，我们可以移除物理学类别过滤器，这意味着性别维度现在包含所有女性诺贝尔奖得主：

```
nbviz.categoryDim.filter();
nbviz.genderDim.top(Infinity); // Array[47] 个对象
```

在我们的诺贝尔可视化中，这些过滤操作将由用户从最顶部的菜单栏进行选择来驱动。

除了返回过滤后的子集，Crossfilter 还可以对数据执行分组操作。我们使用它来获取条形图和地图指示器的国家奖项汇总：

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

`group` 接受一个可选的函数作为参数，但默认值通常就是你想要的。

![2](img/#ch16.xhtml_co_building_a_visualization_CO15-2)

按键和值返回所有组。不要修改返回的数组。^(12)

![3](img/#ch16.xhtml_co_building_a_visualization_CO15-3)

`value` 是阿根廷诺贝尔奖得主的总数。



要创建我们的 Crossfilter 过滤器和维度，我们使用 `makeFilterAndDimensions` 方法，该方法定义在 `nbviz_core.js` 中。示例 16-7 展示了整个方法。请注意，过滤器的创建顺序并不重要——它们的交集结果仍然相同。

##### 示例 16-7. 创建我们的 Crossfilter 过滤器和维度

```javascript
nbviz.makeFilterAndDimensions = function(winnersData){
    // ADD OUR FILTER AND CREATE CATEGORY DIMENSIONS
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

为了教学清晰，我们使用了完整的 JavaScript 函数，但如今更可能使用简写形式：`o => o.country`。

# 运行诺贝尔奖可视化应用

要运行诺贝尔奖可视化，我们需要一个能够访问根目录 `index.xhtml` 文件的 Web 服务器。出于开发目的，我们可以利用 Python 内置的 `http` 模块来启动所需的服务器。在包含我们 index 文件的根目录中，运行：

```bash
$ python -m http.server 8080
Serving HTTP on 0.0.0.0 port 8080 ...
```

现在打开一个浏览器窗口，访问 `http:localhost:8080`，你应该会看到图 16-4。

![dpj2 1604](img/dpj2_1604.png)

###### 图 16-4. 完成的 Nobel-viz 应用

# 总结

在本章中，我们概述了如何实现我们在第 15 章中构想的可视化。其骨架由 HTML、CSS 和 JavaScript 构建模块组装而成，并描述了数据如何馈送到应用以及应用内部的数据流。在接下来的章节中，我们将看到 Nobel-viz 的各个组件如何利用发送给它们的数据来创建我们的交互式可视化。我们将从一个重要的章节开始，该章将介绍 D3 的基础知识，同时展示如何构建应用的条形图组件。这将为你后续专注于 D3 的章节打下基础。

^(1) 参见这些 [SpeedCurve](https://oreil.ly/ngdOJ) 和 [Web Almanac](https://oreil.ly/qIvox) 的文章，了解一些关于平均网页大小的分析。

^(2) 我建议将 JavaScript 样式化留作特殊场合使用，尽可能使用原生 CSS。

^(3) 目前大约为 2,560×1,600 像素。

^(4) 参见“投影”了解不同几何投影的比较。鉴于需要显示所有诺贝尔奖获奖国家的限制，等矩形投影被证明是最有效的。

^(5) 参见 [D3 的 GitHub](https://oreil.ly/khvac) 上的集合。

^(6) 在我们的应用中，我尽可能保持简单；随着 UI 选项数量的增加，将标志、范围等存储在专用对象中是明智的。

^(7) 你可以在 [Mozilla 文档](https://oreil.ly/67Odo)中阅读更多关于 `Promise.all` 的内容。

^(8) 参见这个 [Square 页面](https://square.github.io/crossfilter)了解一个令人印象深刻的例子。

^(9) JavaScript 的 [`Infinity`](https://oreil.ly/Ll5xV) 是一个表示无穷大的数值。

^(10) Crossfilter 旨在实时更新数百万条记录，以响应用户输入。

^(11) 这将清除此维度上的所有过滤器。

^(12) 参见 [Crossfilter GitHub 页面](https://oreil.ly/saEpG)。

# 第 17 章. D3 简介——条形图的故事

在第 16 章中，我们通过将其分解为组成元素来构想我们的诺贝尔奖可视化。在本章中，我将通过向你展示如何构建我们需要的条形图（图 17-1）来温和地介绍 D3。

![dpj2 1701](img/dpj2_1701.png)

###### 图 17-1. 本章的目标条形图

D3 远不止是一个图表库。它是一个你用来构建图表库的库，以及其他用途。那么，为什么我要通过这种极其传统的可视化——条形图——来向你介绍 D3 呢？首先，因为第一次从头开始制作一个条形图，完全控制图表的外观和感觉，不受任何特定图表库的偏见约束，应该会有一点兴奋感。其次，因为它恰好是涵盖 D3 基本要素的好方法，特别是数据连接和 enter-exit-remove 更新模式，现在已被 D3 较新的 `join` 方法很好地封装。如果你掌握了这些基础，你就已经走上了充分利用 D3 提供的全部功能和表达力，并创造出比条形图更新颖的东西的道路。

我们将使用第 4 章中涵盖的一些 Web 开发知识，特别是 D3 的专长 SVG 图形（参见“可缩放矢量图形”）。你可以使用在线编辑器，如 [CodePen](https://codepen.io) 或 [VizHub](https://vizhub.com)（它还有大量精选的数据可视化示例）来尝试这些代码片段。

在我们开始构建条形图之前，让我们考虑一下它的组成部分。

# 定义问题

条形图有三个关键组成部分：坐标轴、图例和标签，当然还有条形本身。由于我们正在制作一个现代的、交互式的条形图组件，我们需要坐标轴和条形能够响应用户交互进行转换——即通过顶部选择器过滤获奖者集合（参见图 15-1）。

我们将一步一步地构建图表，最后以 D3 过渡结束，它可以让你的 D3 创作更具吸引力和吸引力。但首先我们将介绍 D3 的基础知识：

*   在网页中选择 DOM 元素

*   获取和设置它们的属性、属性和样式

*   追加和插入 DOM 元素

在牢固掌握这些基础知识之后，我们将进入数据绑定的乐趣，D3 在这里开始展现其威力。

# 使用选择

选择是 D3 的支柱。使用类似 jQuery 的 CSS 选择器，D3 可以选择和操作单个和分组的 DOM 元素。所有 D3 链式操作都从使用 `select` 和 `selectAll` 方法选择一个或一组 DOM 元素开始。`select` 返回第一个匹配的元素；`selectAll` 返回匹配元素的集合。

图 17-2 展示了使用 `select` 和 `selectAll` 方法的 D3 选择示例。这些选择用于更改一个或多个条形的 `height` 属性。`select` 方法返回第一个具有类 `bar` 的 `rect`（ID 为 `barL`），而 `selectAll` 可以根据提供的查询返回任何 `rect` 的组合。

![dpj2 1702](img/dpj2_1702.png)

###### 图 17-2. 选择元素并更改属性：三个矩形是用初始 HTML 构建的。然后进行选择，并调整一个或多个条形的高度属性。

除了设置属性（DOM 元素上的命名字符串；例如，`id` 或 `class`）之外，D3 还允许你设置元素的 CSS 样式、属性（例如，复选框是否被选中）、文本和 HTML。

图 17-3 展示了使用 D3 可以更改 DOM 元素的所有方式。通过这几个方法，你几乎可以实现任何你想要的外观和感觉。



![dpj2 1703](img/dpj2_1703.png)

###### 图 17-3. 使用 D3 更改 DOM 元素

图 17-4 展示了我们如何通过为元素添加类或直接设置样式来应用 CSS 样式。我们首先使用其 ID `barM` 选中中间的条形。然后使用 `classed` 方法应用黄色高亮（参见 CSS），并将 `height` 属性设置为 50 px。接着使用 `style` 方法直接为条形应用红色填充。

![dpj2 1704](img/dpj2_1704.png)

###### 图 17-4. 设置属性和样式

D3 的 `text` 方法设置适用 DOM 标签的文本内容，例如 `div`、`p`、`h*` 标题和 SVG 文本元素。为了演示 `text` 方法的实际应用，让我们用一些 HTML 创建一个小标题占位符：

```html
<!DOCTYPE html>
<meta charset="utf-8">

<style>font-family: sans-serif;</style>

<body>
  <h2 id="title">title holder</h2>
</body>
```

图 17-5（之前）展示了生成的浏览器页面。

现在让我们创建一个 `fancy-title` CSS 类，使用大号、粗体字体：

```css
.fancy-title {
    font-size: 24px;
    font-weight: bold;
}
```

我们现在可以使用 D3 选中标题头，为其添加 `fancy-title` 类，然后将其文本设置为 My Bar Chart：

```javascript
d3.select('#title')
  .classed('fancy-title', true)
  .text('My Bar Chart');
```

图 17-5（之后）展示了生成的放大且加粗的标题。

![dpj2 1705](img/dpj2_1705.png)

###### 图 17-5. 使用 D3 设置文本和样式

除了设置 DOM 元素的属性外，我们还可以使用选择来获取这些属性。省略图 17-3 中列出的方法的第二个参数，允许你获取有关网页设置的信息。

图 17-6 展示了如何从 SVG 矩形获取关键属性。正如我们将看到的，从 SVG 元素获取 `width` 和 `height` 等属性对于程序化适应和调整非常有用。

![dpj2 1706](img/dpj2_1706.png)

###### 图 17-6. 获取 `rect` 条形的详细信息

图 17-7 演示了 `html` 和 `text` getter 方法。创建一个小列表（ID `silly-list`）后，我们使用 D3 选中它并获取各种属性。`html` 方法返回列表子 `<li>` 标签的 HTML，而 `text` 方法返回列表中包含的文本，HTML 标签被剥离。请注意，对于父标签，返回的任何文本的格式可能有点混乱，但对于一两次字符串搜索来说可能已经足够好了。

![dpj2 1707](img/dpj2_1707.png)

###### 图 17-7. 从 `list` 标签获取 HTML 和文本

到目前为止，我们一直在操作现有 DOM 元素的属性、样式和属性。这是一项有用的技能，但当我们开始使用 D3 的 `append` 和 `insert` 方法以编程方式创建 DOM 元素时，D3 才真正发挥其作用。现在让我们来看看这些方法。

# 添加 DOM 元素

我们已经了解了如何选择和操作 DOM 元素的属性、样式和属性。现在我们将看到 D3 如何允许我们追加和插入元素，以编程方式调整 DOM 树。

我们将从一个包含 `nobel-bar` 占位符的小型 HTML 骨架开始：

```html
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

![1](img/#ch17.xhtml_co_introducing_d3__8212___8203_the_story_of_a_bar_chart_CO1-1)

`script.js` 文件是我们将添加条形图 JavaScript 代码的地方。

让我们用一点 CSS 设置 `nobel-bar` 元素的大小，放在 `style.css` 中：

```css
#nobel-bar {
  width: 600px;
  height: 400px;
}

.bar {
    fill: blue; /* blue bars for the chapter */
}
```

通常，使用 D3 创建图表时，首先要为其提供一个 SVG 框架。这涉及将一个 `<svg>` 画布元素追加到一个 `div` 图表容器中，然后将一个 `<g>` 组追加到 `<svg>` 中以容纳特定的图表元素（在我们的例子中是图表条形）。这个组有边距以容纳坐标轴、坐标轴标签和标题。

按照惯例，你会在 `margin` 对象中指定图表的边距，然后使用该对象以及 CSS 指定的图表容器的宽度和高度来推导图表组的宽度和高度。所需的 JavaScript 代码如示例 17-1 所示。

##### 示例 17-1. 获取条形图的尺寸

```javascript
 var chartHolder = d3.select("#nobel-bar");

    var margin = {top:20, right:20, bottom:30, left:40};

    var boundingRect = chartHolder.node()
      .getBoundingClientRect(); 
    var width = boundingRect.width - margin.left - margin.right,
    height = boundingRect.height - margin.top - margin.bottom;
```

![1](img/#ch17.xhtml_co_introducing_d3__8212___8203_the_story_of_a_bar_chart_CO3-1)

获取诺贝尔条形图面板的边界矩形，用它来设置其条形容器组的宽度和高度。

掌握了条形组的宽度和高度后，我们使用 D3 构建图表的框架，追加所需的 `<svg>` 和 `<g>` 标签，并指定 SVG 画布的大小和条形组的平移：

```javascript
d3.select('#nobel-bar').append("svg")
    .attr("width", width + margin.left + margin.right)
    .attr("height", height + margin.top + margin.bottom)
    .append("g").classed('chart', true)
    .attr("transform", "translate(" + margin.left + ","
                                  + margin.top + ")");
```

这会更改 `nobel-bar` 内容块的 HTML：

```html
...
    <div id="nobel-bar">
      <svg width="600" height="400">
        <g class="chart" transform="translate(40, 20)"></g>
      </svg>
    </div>
...
```

生成的 SVG 框架如图 17-8 所示。`<svg>` 元素的宽度和高度是其子组和周围边距的总和。子组使用 `transform` 进行偏移，向右平移 `margin.left` 像素，向下平移 `margin.top` 像素（按照 SVG 惯例，y 轴正方向向下）。

![dpj2 1708](img/dpj2_1708.png)

###### 图 17-8. 构建条形图的框架

框架就位后，让我们使用 `append` 添加几个条形。我们将使用一些虚拟数据：一个对象数组，包含诺贝尔奖获奖国家按奖项数量排列的前几名：

```javascript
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

为了构建一个粗糙的条形图，^(1) 我们可以遍历 `nobelData` 数组，在遍历过程中向图表组追加一个条形。示例 17-2 演示了这一点。在为图表构建基本框架后，我们遍历 `nobelData` 数组，使用 `value` 字段设置条形的高度和 y 位置。图 17-9 展示了如何使用对象值向图表组追加条形。请注意，由于 SVG 使用向下的 y 轴，你必须将条形向下移动条形图的高度减去条形本身的高度，才能使条形图正确显示。正如我们稍后将看到的，通过使用 D3 的比例尺，我们可以限制这种几何计算。

##### 示例 17-2. 使用 `append` 构建一个粗糙的条形图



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

![1](img/#ch17.xhtml_co_introducing_d3__8212___8203_the_story_of_a_bar_chart_CO4-1)

遍历 `nobelData` 中的每个对象，`forEach` 方法将对象和数组索引传递给一个匿名函数。

![dpj2 1709](img/dpj2_1709.png)

###### 图 17-9\. 使用 D3 编程实现基础柱状图

D3 向 DOM 树添加元素的另一种方式是使用其 `insert` 方法。`insert` 的工作方式类似于 `append`，但增加了一个选择器参数，允许你在标签序列中的特定位置之前插入元素，例如在有序列表的开头。图 17-10 演示了 `insert` 的用法：像 `append` 一样选中 `silly-list` 中的列表项，然后第二个参数（例如 `':first-child'`）指定了要在其之前插入的元素。

![dpj2 1710](img/dpj2_1710.png)

###### 图 17-10\. 使用 D3 的 `insert` 方法添加列表项

对于 SVG 元素，它们直接使用 x 和 y 坐标在其父组中定位，`insert` 可能显得多余。但是，正如在“分层与透明度”中讨论的那样，DOM 顺序在 SVG 中很重要，因为元素是分层的，这意味着 DOM 树中的最后一个元素会覆盖之前的任何元素。我们将在第 19 章中看到一个例子，其中我们为世界地图添加了一个网格覆盖层（或 `graticule`）。我们希望这个网格绘制在所有其他地图元素之上，因此使用 `insert` 将那些元素放置在它之前。

我们在图 17-9 中创建的粗糙柱状图亟需一些优化。让我们看看如何改进，首先使用 D3 强大的 `scale` 对象，然后使用 D3 最核心的理念——数据绑定。

# 利用 D3

在示例 17-2 中，我们使用 D3 构建了一个基础、无修饰的柱状图。这个图表存在一些问题。首先，遍历数据数组的方式有点笨拙。如果我们想为图表调整数据集怎么办？我们需要某种方式来响应添加或移除柱子，然后用新数据更新生成的柱子并重新绘制所有内容。我们还需要不断调整柱子在 x 和 y 方向的尺寸，以反映不同数量的柱子和不同的最大柱值。这已经需要大量的簿记工作，而且情况可能很快变得混乱。此外，变化的数据集保存在哪里？图表的每一次数据驱动的更改都需要传递数据集，然后构建一个循环来遍历元素。感觉数据存在于链式 D3 工作流之外，而它实际上需要成为其中不可或缺的一部分。

将数据集优雅地集成到 D3 中的解决方案在于数据绑定的概念，这是 D3 最核心的理念。缩放问题由 D3 最有用的实用库之一来解决：scale。我们现在就来看看这些，然后通过数据绑定释放 D3 的强大功能。

# 使用 D3 的 Scale 进行度量

D3 scale 背后的基本思想是从输入域到输出范围的映射。这个简单的程序可以消除构建图表、可视化等过程中许多繁琐的方面。随着你对 scale 越来越熟悉，你会发现越来越多可以应用它们的场景。掌握它们是轻松、毫不费力地使用 D3 的关键组成部分。

D3 提供了很多 scale，将它们分为三大类：定量（quantitative）、序数（ordinal）和时间（time）^(2) scale。有各种奇特的映射可以适应大多数可想象的情况，但你可能会发现自己大部分时间都在使用线性（linear）和序数（ordinal）scale。

在使用中，D3 scale 可能看起来有点奇怪，因为它们既是对象又是函数。这意味着在创建你的 scale 之后，你可以调用各种方法来设置其属性（例如，`domain` 来设置其域），但你也可以像调用函数一样调用它，传入一个域参数来返回一个范围值。下面的例子应该能清楚地说明这种区别：

```
var scale = d3.scaleLinear(); // 创建一个线性 scale
scale.domain([0, 1]).range([0, 100]); 
scale(0.5) // 返回 50 
```

![1](img/#ch17.xhtml_co_introducing_d3__8212___8203_the_story_of_a_bar_chart_CO5-1)

我们使用 scale 的 `domain` 和 `range` 方法将 0 → 1 映射到 0 → 100。

![2](img/#ch17.xhtml_co_introducing_d3__8212___8203_the_story_of_a_bar_chart_CO5-2)

我们像调用函数一样调用 scale，传入域参数 `0.5`，返回范围值 `50`。

让我们看看两种主要的 D3 scale，定量和序数，并在过程中展示我们如何使用它们来构建柱状图。

## 定量 Scale

你在构建折线图、柱状图、散点图等时通常会使用的 D3 定量 scale 是 `linear`，它将连续的域映射到连续的范围。例如，我们希望柱子的高度是 `nobelData` 值的线性函数。要映射到的范围值在柱子的最大和最小高度（以像素为单位，400 像素到 0 像素）之间，而要映射的域在最小的可能值（0）和我们情况下的数组中的最大值（336 位美国获奖者）之间。在下面的代码中，我们首先使用 D3 的 `max` 方法获取 `nobelData` 数组中的最大值，并用它来指定我们域的终点：

```
let maxWinners = d3.max(nobelData, function(d){
                   return +d.value; 
                 });

let yScale = d3.scaleLinear()
                 .domain([0, maxWinners]) /* [0, 336] */
                 .range([height, 0]);
```

![1](img/#ch17.xhtml_co_introducing_d3__8212___8203_the_story_of_a_bar_chart_CO6-1)

如果值有可能是字符串（这在 JSON 编码的数据中很常见），在前面加上 *+* 可以强制将其转换为数字。

需要注意的一个小技巧是，我们的范围从其最大值开始递减。这是因为我们希望用它来指定沿 SVG 向下 y 轴的正向位移，以使柱状图的 y 轴指向上方（即，柱子高度越小，所需的 y 位移越大）。相反，你可以看到最大的柱子（美国获奖者计数）完全没有位移（参见图 17-11）。

![dpj2 1711](img/dpj2_1711.png)

###### 图 17-11\. 使用 D3 的线性 scale 固定我们柱状图 y 轴的域和范围

我们为柱状图的 y 轴使用了最简单的线性 scale，将一个数值范围映射到另一个数值范围，但 D3 的线性 scale 可以做更多事情。理解这一点的关键是 D3 的 `interpolate` 方法。^(3) 它接受两个值并返回它们之间的 `interpolator`。因此，对于图 17-11 中 `yScale` 的范围，`interpolate` 返回一个数值 `interpolator`，用于值 `400` 和 `0`：

```
var numInt = d3.interpolate(400, 0);

numInt(0); //   400 
numInt(0.5); // 200
numInt(1); //   0
```



![1](img/#ch17.xhtml_co_introducing_d3__8212___8203_the_story_of_a_bar_chart_CO7-1)

插值器的默认定义域为 `[0,1]`。

`interpolate` 方法不仅能处理数字，还能智能地处理字符串、颜色代码甚至对象。你也可以为定义域数组指定两个以上的数字——只需确保定义域和值域数组大小相同即可。^(4) 我们可以结合这两个事实来创建一个实用的颜色映射表：^(5)

```javascript
var color = d3.scaleLinear()
    .domain([-1, 0, 1])
    .range(["red", "green", "blue"]);

color(0) // "#008000" green's hex code
color(0.5) // "004080" slate blue
```

D3 的线性比例尺拥有许多实用的工具方法和丰富的功能。数值映射可能是你最常用的比例尺，但我建议阅读 [D3 文档](https://oreil.ly/lZy94) 以充分了解线性比例尺的灵活性。在该网页上，你会发现 D3 的其他定量比例尺，几乎适用于所有定量场景：

*   幂比例尺，类似于线性比例尺但带有指数变换（例如 `sqrt`）。

*   对数比例尺，类似于线性比例尺但带有对数变换。

*   分位比例尺，是线性比例尺的变体，具有离散的值域；也就是说，尽管输入是连续的，但输出被划分为段或桶（例如 `[1, 2, 3, 4, 5]`）。

*   分位数比例尺，通常用于调色板，类似于分位比例尺，但其定义域和值域都是离散或分桶的。

*   恒等比例尺，定义域和值域相同的线性比例尺（相当深奥）。

定量比例尺非常适合处理连续变化的量，但通常我们希望基于离散的定义域（例如名称或类别）来获取值。D3 有一套专门的序数比例尺来满足这一需求。

## 序数比例尺

序数比例尺接受一个值数组作为其定义域，并将其映射到离散或连续的值域，为每个值生成一个映射后的值。要显式创建一对一映射，我们使用比例尺的 `range` 方法：

```javascript
var oScale = d3.scaleOrdinal()
               .domain(['a', 'b', 'c', 'd', 'e'])
               .range([1, 2, 3, 4, 5]);

oScale('c'); // 3
```

在我们的条形图案例中，我们希望将一个索引数组映射到连续的值域，以提供条形的 x 坐标。为此，我们可以使用带状比例尺 `scaleBand` 的 `range` 或 `rangeRound` 方法，后者会将输出值对齐到单个像素。这里，我们使用 `rangeRound` 将一个数字数组映射到连续的值域，并四舍五入到整数像素值：

```javascript
var oScale = d3.scaleBand()
               .domain([1, 2, 3, 4, 5])
               .rangeRound([0, 400]);

oScale(3) // 160
oScale(5) // 320
```

在构建我们最初的粗糙条形图（示例 17-2）时，我们使用了一个 `barWidth` 变量来设置条形的大小。要在条形之间实现填充，就需要一个填充变量以及对 `barWidth` 和条形位置的必要调整。使用我们新的序数带状比例尺，我们可以免费获得这些功能，省去了繁琐的簿记工作。调用 `xScale` 的 `bandwidth` 方法可以获取计算出的条形宽度。我们还可以使用比例尺的 `padding` 方法，将条形之间的填充指定为每个条形所占空间的比例。`bandwidth` 值会相应调整。以下是一些实际应用示例：

```javascript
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

![1](img/#ch17.xhtml_co_introducing_d3__8212___8203_the_story_of_a_bar_chart_CO8-1)

存储具有固定定义域的比例尺；如果我们预期值域会变化，这很有用。

![2](img/#ch17.xhtml_co_introducing_d3__8212___8203_the_story_of_a_bar_chart_CO8-2)

`rangeRound` 将输出值对齐（四舍五入）到整数。

![3](img/#ch17.xhtml_co_introducing_d3__8212___8203_the_story_of_a_bar_chart_CO8-3)

我们指定了一个填充（`p`）因子 `0.1` * 分配的条形（`B`）空间。

图 17-12 展示了我们条形图的带状 x 比例尺，填充因子为 `0.1`。连续值域为 600（像素），即条形图的宽度，定义域是一个表示各个条形的整数数组。如图所示，向 `xScale` 提供条形的索引号，即可返回其在 x 轴上的位置。

![dpj2 1712](img/dpj2_1712.png)

###### 图 17-12. 设置条形图 x 比例尺的定义域和值域，使用 0.1 的填充因子

掌握了 D3 比例尺后，让我们转向 D3 的核心概念：将数据绑定到 DOM 以驱动其变化。

# 通过数据绑定/连接释放 D3 的威力

D3 代表 *数据驱动文档*，而到目前为止，我们还没有真正用数据来驱动。为了释放 D3 的威力，我们需要拥抱其核心思想，即将数据集中的数据绑定或连接（online 上两个术语都使用）到其对应的 DOM 元素，并基于此集成来更新网页（文档）。将数据连接到 DOM 这一小步，结合最强大的 D3 方法 `enter` 和 `exit`，能够实现海量的功能。

经过多次迭代，D3（5 及以上版本）现在提供了 `join` 方法，这大大简化了 `enter` 和 `exit` 的使用。`join` 方法将是本章的重点。

为了理解网上成千上万使用旧版 `enter`、`exit`、`remove` 更新模式的示例，了解 D3 连接数据时底层发生的事情会很有帮助。详见 附录 A。

# 使用数据更新 DOM

我认为可以公平地说，使用 D3 用新数据更新 DOM 在历史上一直不太容易掌握（脚注：当你尝试教授它或为此写一章书时，你才会真正体会到这一点）。已经有许多实现方式，例如 [通用更新模式](https://oreil.ly/sYrAG)，它们本身也经历了多次不兼容的形式。这意味着网上许多使用旧版 D3 的流行示例会将你引向错误的道路。

### 提示

虽然你可能预期构建一次性图表，只需一次数据绑定过程，但养成习惯问自己“如果我需要动态更改数据怎么办？”是很好的。如果答案不是立即显而易见，那么你可能实现了一个糟糕的 D3 设计。在事情开始恶化之前，及时发现自己并进行一些代码审查并做出必要的更改是很好的。改掉这个习惯很好，而且，因为 D3 在某种程度上是一项手艺技能，不断重申最佳实践会在你需要时得到回报。

好消息是，最近版本的 D3 已经巩固了基本方法，并使它们变得更加简单。因此，现在可以使用单个 `join` 方法来应用 `enter`、`exit` 和 `remove` 这三个用于数据连接的关键 D3 方法，该方法具有合理的默认值。在本节中，我们将看到如何使用这四个方法来根据新数据（本例中是诺贝尔奖获奖国家）更新我们的条形图。

D3 背后最基本的概念可能是数据连接。本质上，一个数据集（通常是数据对象数组）用于创建一些视觉元素，例如条形图的矩形条。对此数据的任何更改都会反映在可视化的更改中，例如条形图中条形的数量或现有条形的高度或位置。我们可以将此操作分为三个阶段：

1.  使用 `enter` 为任何没有对应视觉元素的数据创建视觉元素。

2.  更新这些元素以及（如果需要）任何现有元素的属性和样式。



3.  使用 `exit` 和 `remove` 方法移除任何不再有数据关联的旧视觉元素。

过去，D3 要求你自行实现更新模式，使用 `enter`、`exit`，以及（短暂出现的）`merge` 方法，而新的 [`join`](https://oreil.ly/4mg8b) 方法将这些方法整合在一个用户友好的包中。通常，你可以只用一个参数调用它，指定要与数据关联的视觉元素（例如，一个 SVG 矩形或圆形），但它也提供了更精细的控制，允许你传入 `enter`、`exit` 和 `update` 回调函数。

让我们看看现在将数据与视觉元素关联是多么容易，通过将一些由 SVG 矩形构成的水平条形图与我们的虚拟诺贝尔数据集关联起来。我们将把以下数据集与矩形组关联，并用它来创建一些水平条形图。你可以在 [CodePen](https://oreil.ly/YOnzx) 中找到一个可运行的代码示例。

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

我们将使用一些 HTML 和 CSS 来创建一个 SVG 组来放置条形图，以及一个带有蓝色填充的 `bar` 类：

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

有了数据和 HTML 脚手架，让我们看看 D3 的 `join` 如何运作。我们将创建一个 `updateBars` 函数，它将接受一个包含国家键值对的数据数组，并将其与一些 SVG 矩形关联。

`updateBars` 函数接受一个数据数组，并首先使用 `data` 方法将其添加到类为 `'bar'` 的选择中。如 示例 17-3 所示，然后它使用 `join` 方法将这个 `bars` 选择与一些 SVG 矩形关联。

##### 示例 17-3\. 将我们的国家数据与一些 SVG 条形图关联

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

![1](img/#ch17.xhtml_co_introducing_d3__8212___8203_the_story_of_a_bar_chart_CO9-1)

这将所有现有的条形图数据与 SVG `rect` 元素关联。

![2](img/#ch17.xhtml_co_introducing_d3__8212___8203_the_story_of_a_bar_chart_CO9-2)

`join` 返回所有现有的 `rect`，然后我们使用它们关联的数据进行更新。

调用 `join` 方法后，D3 做了明智的事情，使用 `enter`、`exit` 和 `remove` 来保持数据和视觉元素同步。让我们通过使用变化的数据多次调用 `updateBars` 函数来演示这一点。首先，我们将切片诺贝尔数据集的前四个成员，并用它们来更新条形图：

```
updateBars(nobelData.slice(0, 4));
```

这会产生此处显示的条形图：

![dpj2 17in01](img/dpj2_17in01.png)

现在让我们更新数据关联，仅使用诺贝尔数据数组的前两个成员：

```
updateBars(nobelData.slice(0, 2));
```

![dpj2 17in02](img/dpj2_17in02.png)

调用此方法会产生前面图像中显示的两个条形图。在幕后，D3 的簿记已经移除了那些在数据集较小时不再与任何数据关联的冗余矩形。

现在让我们反向操作，看看如果我们使用更大的数据集会发生什么，这次是诺贝尔数组的前六个成员：

```
updateBars(nobelData.slice(0, 6));
```

![dpj2 17in03](img/dpj2_17in03.png)

D3 再次做了预期的事情（参见前面的图像），这次是附加新的矩形以与新的数据对象关联。

在证明了 D3 的 `join` 成功地保持了数据和视觉元素的同步，根据需要添加和移除矩形之后，我们就有了构建诺贝尔条形图的基础。

# 将条形图组合在一起

现在让我们将本章目前学到的内容组合起来，构建条形图的主要元素。我们将在这里充分利用 D3 的比例尺。

首先，我们将通过 ID `#nobel-bar` 选择条形图的容器，并使用其尺寸（来自 `boundingClientRectangle`）和一些边距设置来获取图表的宽度和高度：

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

有了我们的 HTML 和 SVG 脚手架，让我们调整 `updateBars` 函数（参见 示例 17-3）以响应我们真实诺贝尔数据的变化。更新函数将接收以下形式的数据数组：

```
[ {key: 'United States', value: 336, code: 'USA'}
  {key: 'United Kingdom', value: 98, code: 'GBR'}
  {key: 'Germany', value: 79, code: 'DEU'} ... ]
```

在被新数据调用时，`updateBarchart` 函数首先过滤掉任何零获奖国家，然后更新 x 和 y 比例尺的定义域以反映条形图/国家的数量和最大获奖数，如 示例 17-4 所示。

##### 示例 17-4\. 更新条形图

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
  // we want to scale the highest number of prizes won, e.g., USA: 336
  yScale.domain([
    0,
    d3.max(data, d => d.value)
  ])
// ...
}
```

有了更新后的比例尺，我们可以使用数据关联来为提供的数据创建必要的条形图。这本质上与 示例 17-3 中显示的函数相同，但使用比例尺来调整条形图的大小，并使用自定义的 `enter` 方法为新创建的条形图添加类和左侧填充：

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

![1](img/#ch17.xhtml_co_introducing_d3__8212___8203_the_story_of_a_bar_chart_CO10-1)

我们自定义了 `enter` 方法，为矩形添加了 `bar` 类。注意，我们需要返回 `enter` 对象以便在 `join` 调用后使用。

我们现在有了一个响应数据变化的条形图，在这种情况下是由用户发起的。过滤所有化学奖的数据会显示 图 17-13 中的结果。尽管缺少一些关键元素，但构建条形图的艰苦工作已经完成。现在让我们添加坐标轴和一些酷炫的过渡效果来完成最后的修饰。

![dpj2 1713](img/dpj2_1713.png)



# 坐标轴与标签

既然我们已经有了可用的更新模式，接下来就要为任何像样的柱状图添加坐标轴和坐标轴标签。

D3 在高级图表元素方面提供的支持不多，鼓励你自行构建。但它确实提供了一个便捷的 `axis` 对象，免去了你手动制作 SVG 元素的麻烦。它易于使用，并且正如你所料，与我们的数据更新模式配合得很好，能够根据呈现的数据动态调整坐标轴的刻度和标签。

为了定义 x 轴和 y 轴，我们需要明确坐标轴要表示的范围和定义域。在我们的例子中，这与 x 和 y 比例尺的范围和定义域相同，因此我们将这些值提供给坐标轴的 `scale` 方法。D3 坐标轴还允许你指定其方向，这将固定刻度和刻度标签的相对位置。对于我们的柱状图，我们希望 x 轴在底部，y 轴在左侧。我们的序数 x 轴将为每个柱子设置一个标签，而对于 y 轴，刻度数字的选择是任意的。十个看起来是个合理的数字，所以我们使用 `ticks` 方法来设置它。以下代码展示了如何声明柱状图的坐标轴：

```javascript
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

我们希望刻度标签的格式能根据我们选择的指标（人均或绝对值）而变化。人均值会产生一个非常小的数字，最好用指数形式表示（例如，0.000005 → 5e-6）。`tickFormat` 方法允许你获取每个刻度的数据值，并返回所需的刻度字符串。

我们还需要一点 CSS 来正确设置坐标轴的样式，移除默认的 `fill`，将描边颜色设置为黑色，并使形状渲染清晰。同时，我们也会指定字体大小和字体族：

```css
/* style.css */
.axis { font: 10px sans-serif; }
.axis path, .axis line {
    fill: none;
    stroke: #000;
    shape-rendering: crispEdges;
}
```

现在我们有了坐标轴生成器，需要几个 SVG 组来容纳它们生成的坐标轴。让我们将这些组添加到主 `svg` 选择器中，并赋予合理的类名：

```javascript
svg.append("g")
    .attr("class", "x axis")
    .attr("transform", "translate(0," + height + ")"); 

svg.append("g")
        .attr("class", "y axis");
```

按照 SVG 的惯例，y 坐标是从上往下测量的，因此我们希望*底部*方向的 x 轴从图表顶部向下平移*高度*像素。

我们柱状图的坐标轴具有固定的范围（图表的宽度和高度），但它们的定义域会随着用户筛选数据集而改变。例如，如果用户按经济学类别筛选数据，（国家）柱子的数量将会减少：这将改变序数 x 比例尺（柱子数量）和定量 y 比例尺（最大获奖者数量）的定义域。我们希望显示的坐标轴能随着这些变化的定义域而改变，并附带一个漂亮的过渡效果。

示例 17-5 展示了如何更新坐标轴。首先，我们使用新数据更新比例尺的定义域 (A)。当在各自坐标轴组上调用与之关联的坐标轴生成器时，这些新的比例尺定义域就会反映出来。

##### 示例 17-5. 更新柱状图的坐标轴

```javascript
let updateBarChart = function(data) {
    // A. 使用新数据更新比例尺定义域
    xScale.domain( data.map(d => d.code) );
    yScale.domain([0, d3.max(data, d => +d.value)])
    // B. 使用具有新比例尺定义域的坐标轴生成器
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

在 x 轴组元素上调用 D3 `axis` 会在其中构建所有必要的坐标轴 SVG，包括刻度和刻度标签。D3 `axis` 使用内部更新模式来实现向新绑定数据的过渡。

创建 x 轴后，我们对生成的文本标签进行一些 SVG 操作。首先，我们选择坐标轴的 `text` 元素，即刻度标签。然后，我们将它们的文本锚点放在元素的末尾，并稍微移动它们的位置。这是因为文本是围绕其锚点旋转的，而我们希望围绕国家标签的末端（现在位于刻度线下方）进行旋转。我们操作的结果如图 17-16 所示。请注意，如果不旋转标签，它们会相互重叠。

![dpj2 1716](img/dpj2_1716.png)

###### 图 17-16. x 轴上重新定向的刻度标签

现在我们有了可用的坐标轴，让我们为 x 轴添加一个小标签，然后看看柱状图如何处理我们的实际数据：

```javascript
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

一个以像素为单位的左侧内边距常量，为 y 轴标签腾出空间。

将文本逆时针旋转到直立位置。

`dy` 是一个相对坐标[相对于刚刚指定的 *y* 坐标 (6)]。通过使用 `em` 单位（相对于字体大小），我们可以方便地调整文本边距和基线。

图 17-17 展示了使用我们的类别选择器筛选器，筛选诺贝尔奖获得者数据集以获取化学奖获得者的结果。柱子宽度增加以反映国家数量的减少，两个坐标轴都适应了新数据集。

![dpj2 1717](img/dpj2_1717.png)

###### 图 17-17. 应用化学奖获得者类别筛选器前后的诺贝尔奖柱状图

我们现在有了一个可用的柱状图，使用更新模式在用户驱动的数据集变化时进行调整。但是，尽管它功能齐全，但对数据变化的响应过渡在视觉上显得生硬，甚至刺眼。一种让变化更具吸引力甚至提供更多信息的方法是让图表在短时间内持续更新，保留的国家柱子从旧位置移动到新位置，同时调整它们的高度和宽度。这种连续的过渡确实为可视化增添了活力，在许多最令人印象深刻的 D3 作品中都能看到。好消息是，过渡与 D3 的工作流程紧密集成，这意味着你只需几行代码就能实现这些酷炫的视觉效果。

### 过渡

就目前而言，我们的柱状图功能完全正常。它通过添加或移除柱子元素，然后使用新数据更新它们来响应数据变化。但是，从一个数据反映到另一个数据的即时变化感觉有点生硬，视觉上也有些刺眼。



D3 的过渡（transitions）功能能够平滑地更新元素的视觉效果，使其在设定的时间段内连续变化。这既具有美学吸引力，有时也具有信息价值。[⁷] 重要的是，D3 过渡可以极大地吸引用户，这本身就足以让我们想要掌握它们。

图 17-18 展示了我们想要达到的效果。当柱状图用新选择的数据集更新时，我们希望过渡前后都存在的国家的柱子能够从旧的位置和尺寸平滑地变形到新的位置和尺寸。[⁸] 因此，在图 17-18 中，法国的柱子在过渡过程中——比如几秒钟内——从开始到结束逐渐增长，中间出现宽度和高度不断增加的柱子。随着 x 和 y 比例尺的变化，坐标轴的刻度和标签也会相应调整。

![dpj2 1718](img/dpj2_1718.png)

###### 图 17-18\. 更新时的平滑柱状过渡

图 17-18 所示的效果实现起来出奇地简单，但需要理解 D3 中数据连接的精确方式。默认情况下，当新数据绑定到现有的 DOM 元素时，是通过数组索引进行的。图 17-19 以我们选中的柱子为例，展示了这是如何工作的。第一个柱子（B0）之前绑定到美国的数据，现在绑定到法国的数据。它保持在第一个位置，并更新其大小和刻度标签。本质上，美国的柱子变成了法国的。[⁹]

![dpj2 1719](img/dpj2_1719.png)

###### 图 17-19\. 默认情况下，新数据通过索引连接

为了在过渡期间获得连续性（即，美国柱子在移动到新位置的同时改变其新的高度和宽度），我们需要通过唯一的键（key）而不是索引来绑定新数据。D3 允许你将一个函数作为`data`方法的第二个参数，该函数从对象数据中返回一个键，用于将新数据绑定到正确的相应柱子（假设它们仍然存在）。图 17-20 展示了这是如何完成的。现在，第一个柱子（0）绑定到新的美国数据，通过索引改变其位置，以及其宽度和高度以匹配新的美国柱子。

![dpj2 1720](img/dpj2_1720.png)

###### 图 17-20\. 使用对象键连接新数据

通过键连接数据为我们提供了国家柱子的正确起点和终点。现在我们需要的是一种在它们之间创建平滑过渡的方法。我们可以通过使用 D3 的一些最酷的方法来实现：`transition`和`duration`。通过在更改柱子尺寸和位置属性之前调用这些方法，D3 会神奇地在它们之间执行平滑过渡，如图 17-18 所示。为柱状图更新添加过渡只需要几行代码：

```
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

![1](img/#ch17.xhtml_co_introducing_d3__8212___8203_the_story_of_a_bar_chart_CO16-1)

一个持续时间为两秒的过渡，对应我们的`TRANS_DURATION`常量 2000（毫秒）。

![2](img/#ch17.xhtml_co_introducing_d3__8212___8203_the_story_of_a_bar_chart_CO16-2)

使用数据对象的`code`属性进行连续的数据连接。

![3](img/#ch17.xhtml_co_introducing_d3__8212___8203_the_story_of_a_bar_chart_CO16-3)

`x`、`y`、`width`和`height`属性将从当前值平滑地变形为这里定义的值。

过渡可以应用于现有 DOM 元素的大多数明显属性和样式。[¹⁰]

刚才展示的过渡执行了从起点到终点目标的属性平滑变化，但 D3 允许对这些效果进行大量调整。例如，你可以使用`delay`方法来指定过渡开始前的时间。这个延迟也可以是数据的函数。

可能最有用的额外过渡方法是`ease`，它允许你指定元素属性在过渡持续时间内更新的方式。默认的缓动函数是[`CubicInOut`](https://oreil.ly/zP5FO)，但你也可以指定像`quad`这样的函数，它在过渡进行时加速，或者`bounce`和`elastic`，它们的效果正如其名，给变化带来弹跳感。还有`sin`，它在开始时加速，在结束时减速。关于不同缓动函数的精彩描述，请参见[*easings.net*](https://easings.net)，关于 D3 缓动函数的全面讲解（辅以交互式图表），请参见[observablehq](https://oreil.ly/crI0I)。

如果 D3 提供的缓动函数不适合你的需求，或者你特别有雄心壮志，像大多数 D3 功能一样，你可以自己编写以适应任何细微的要求。`tween`方法提供了你可能需要的细粒度控制。

通过一个基于`join`的更新模式和一些酷炫的过渡，我们完成了诺贝尔奖可视化柱状图。总有改进的空间，但这个柱状图将完全胜任工作。在继续我们诺贝尔奖可视化的其他组件之前，让我们总结一下在这个相当大的章节中学到的内容。

## 更新柱状图

当柱状图模块被导入时，它会向核心模块的回调数组中添加一个回调函数。当数据因用户交互而更新时，会调用此回调函数，并用新的国家数据更新柱状图：

```
nbviz.callbacks.push(() => { 
  let data = nbviz.getCountryData()
  updateBarChart(data)
})
```

![1](img/#ch17.xhtml_co_introducing_d3__8212___8203_the_story_of_a_bar_chart_CO17-1)

这个匿名函数在核心模块中数据更新时被调用。

# 总结

这是一个相当大且颇具挑战性的章节。D3 不是最容易学习的库，但我通过将其分解为易于理解的部分来平滑学习曲线。花时间吸收基本概念，并且关键的是，开始为自己设定小目标来拓展你的 D3 知识。我认为 D3 在很大程度上是一种艺术形式，与大多数库相比，人们是在实践中学习的。

理解 D3 并有效应用它的关键要素是更新模式和涉及的数据绑定。如果你从根本上理解了这一点，D3 的大多数其他炫酷功能就能很好地融入其中。专注于`data`、`enter`、`exit`和`remove`方法，确保你真正理解发生了什么。这是从许多复制粘贴式的 D3 编程风格中进步的唯一方法，这种风格最初很有效（因为有那么多很酷的例子），但最终会让人沮丧。使用浏览器的开发者控制台（目前 Chrome 和 Chromium 在这里有最好的工具）来检查 DOM 元素，查看通过`__data__`变量绑定到它们的数据。如果它不符合你的预期，找出原因会让你学到很多。



现在你应该已经对 D3 的核心技术有了相当扎实的基础。在下一章中，我们将用一个更具雄心的图表——我们的诺贝尔奖时间线——来挑战这些新技能。

^(1) 当我们让 D3 全速运转并开始绑定数据时，我们将在本章后面处理坐标轴、标签等类似内容。

^(2) 请参阅[D3 的 GitHub 页面](https://oreil.ly/xiKUs)获取完整列表。

^(3) 请参阅[D3 文档](https://oreil.ly/2IXaF)获取详细信息。

^(4) D3 会截断较大的那个值。

^(5) D3 拥有许多内置的颜色映射和复杂的颜色处理功能，支持 RGB、HCL 等。我们将在接下来的章节中看到其中一些的实际应用。

^(6) 坐标轴遵循与 Mike Bostock 在[*Towards Reusable Charts*](https://oreil.ly/FOEoe)中提出的类似模式，使用 JavaScript 对象的[`call`](https://oreil.ly/4vVp3)方法在选定的 DOM 元素上构建 HTML。

^(7) 例如，当我们把各国诺贝尔奖获奖数量的衡量标准从绝对数量改为人均数量时，国家条形图顺序变化所显示的大量移动，强调了两种指标之间的差异。

^(8) 在动画和计算机图形学领域，这种效果被称为*tweening*（参见[此维基百科页面](https://oreil.ly/vr9QY)）。

^(9) 参见 Mike Bostock 在其[网站](https://oreil.ly/QZuYK)上关于对象恒常性的精彩演示。

^(10) 过渡效果仅适用于现有元素——例如，你无法淡入创建一个 DOM 元素。然而，你可以使用`opacity` CSS 样式使其淡入淡出。

# 第 18 章. 可视化个人奖项

在第 17 章中，你学习了 D3 的基础知识，包括如何选择和更改 DOM 元素、如何添加新元素，以及如何应用数据更新模式——这是交互式 D3 的核心。在本章中，我将扩展你目前所学的内容，向你展示如何构建一个相当新颖的可视化元素，按年份展示所有个人诺贝尔奖（图 18-1）。这个诺贝尔奖时间线将让我们扩展上一章的知识，演示许多新技术，包括更高级的数据操作。

![dpj2 1502](img/dpj2_1502.png)

###### 图 18-1. 本章的目标图表，一个诺贝尔奖时间线

让我们从展示如何为时间线图表构建 HTML 框架开始。

# 构建框架

我们目标图表的构建与上一章详细介绍的诺贝尔奖条形图类似。我们首先使用 D3 选择 ID 为`nobel-time`的`<div>`容器，然后使用容器的宽度和高度，以及我们指定的边距，来创建我们的`svg`图表组：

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

有了我们的`svg`图表组，让我们添加比例尺和坐标轴。

# 比例尺

为了放置圆形指示器，我们使用两个序数比例尺（示例 18-1）。x 比例尺使用`rangeRoundBands`方法来指定圆形之间 10%的间距。因为我们使用 x 比例尺来设置圆形的直径，所以 y 比例尺的范围高度被手动调整以容纳所有指示器，并在它们之间留出一点间距。我们使用`rangeRoundPoints`来四舍五入到整数像素坐标。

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

定义域是[0, …​, 15]，其中 15 是历史上任何一年颁发的最大奖项数量。

与上一章的条形图不同，此图表的范围和定义域都是固定的。`xScale`的定义域是诺贝尔奖运行的年份，`yScale`的定义域是从零到任何给定年份的最大奖项数量（2000 年为 14）。这两者都不会因用户交互而改变，因此我们在`update`方法之外定义它们。

# 坐标轴

由于任何一年最多有 14 个奖项，并且每个奖项都有一个圆形指示器，因此在必要时可以很容易地通过肉眼计数奖项数量。考虑到这一点，强调提供奖项分布的相对指标（例如，显示二战后美国科学奖项的激增），以及图表的长度，y 轴对于我们的图表来说是多余的。

对于 x 轴，标注每个十年的开始似乎比较合适。它减少了视觉混乱，也是绘制历史趋势的标准人类方式。示例 18-2 展示了我们 x 轴的构建，使用了 D3 方便的`axis`对象。我们使用`tickValues`方法覆盖刻度值，过滤定义域范围（1900–2015）以仅返回以零结尾的日期。

##### 示例 18-2. 制作 x 轴，每十年一个刻度标签

```
let xAxis = d3.axisBottom()
    .scale(xScale)
    .tickValues(
      xScale.domain().filter(function (d, i) {
        return !(d % 10) 
      })
    )
```

![1](img/#ch18.xhtml_co_visualizing_individual_prizes_CO2-1)

我们只想每 10 年设置一个刻度，因此我们通过过滤 x 比例尺的定义域值并使用其索引来选择那些能被 10 整除的值来创建刻度值。这些值对 10 取模（`%`）得到 0，我们对其应用非布尔运算符（`!`）产生`true`，从而通过过滤器。

这为以 0 结尾的年份返回`true`，在每个十年的开始处给出一个刻度标签。

与比例尺一样，我们不预期坐标轴会改变，^(1) 因此我们可以在`updateTimeChart`函数中接收数据集之前添加它们：

```
svg.append("g") // group to hold the axis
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

在`svg`组上调用我们的 D3 坐标轴，`axis`对象负责构建坐标轴元素。

![2](img/#ch18.xhtml_co_visualizing_individual_prizes_CO3-2)

如“坐标轴和标签”中所述，我们将坐标轴刻度标签旋转为对角线放置。

坐标轴和比例尺处理完毕后，我们只需要添加一个带有彩色类别标签的小图例，然后就可以进入图表的酷炫交互元素部分了。

# 类别标签

我们*静态*组件的最后一部分是一个图例，包含图 18-2 中显示的类别标签。

![dpj2 1802](img/dpj2_1802.png)



###### 图 18-2\. 类别图例

要创建图例，我们首先创建一个类为 `labels` 的分组来容纳标签。我们将 `nbviz.CATEGORIES` 数据绑定到该 `labels` 分组上的 `label` 选择集，进入绑定的数据，并为每个类别附加一个分组，该分组在 y 轴上按索引偏移：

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

我们使用标准的 `data` 后跟 `join` 方法，将我们的类别数组（`["Chemistry", "Economics", …​]`）连接到 `label` 分组。

![2](img/#ch18.xhtml_co_visualizing_individual_prizes_CO4-2)

为每个类别创建一个分组，垂直间距为 10 像素。

现在我们有了 `catLabels` 选择集，让我们为每个分组添加一个圆形指示器（与时间线中看到的相匹配）和文本标签：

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

我们使用共享的 `categoryFill` 方法，根据绑定的类别返回一种颜色。

![2](img/#ch18.xhtml_co_visualizing_individual_prizes_CO5-2)

x 比例尺的 `bandwidth` 方法返回两个类别标签之间的距离。我们将使用这个距离的一半作为圆形标签标记的半径。

`categoryFill` 函数（示例 18-3）定义在 `nbviz_core.js` 中，应用程序使用它来为类别提供颜色。D3 以颜色十六进制代码数组的形式提供了多种颜色方案，这些方案可以用作我们的 SVG 填充颜色。你可以在 [Observable](https://oreil.ly/sblXu) 上看到颜色方案的演示。我们处理的是类别，因此我们将使用 Category10 集合。

##### 示例 18-3\. 设置类别颜色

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

D3 的 `schemeCategory10` 是一个包含 10 个颜色十六进制代码的数组（`['#1f77b4', '#ff7f0e',...]`），我们可以使用奖项类别索引来应用它们。

现在我们已经介绍了时间图表的所有静态元素，让我们看看如何使用 D3 的 *nest* 库将其调整为可用形式。

# 嵌套数据

为了创建这个时间线组件，我们需要将扁平的获奖者对象数组重新组织成一种形式，以便我们可以将其绑定到时间线中的各个诺贝尔奖。为了使 D3 的数据绑定尽可能顺畅，我们需要一个按年份组织的奖项对象数组，其中年份组作为数组可用。让我们用诺贝尔奖数据集来演示转换过程。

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

我们希望将此数据转换为以下嵌套格式，即一个包含年份键和按年份组织的获奖者值的对象数组：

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

我们可以遍历这个嵌套数组，并依次连接年份组，每个年份组在我们的时间线中由一列指示器表示。

我们可以利用 D3 的 `group` 实用方法来按年份对诺贝尔奖进行分组。`group` 接受一个数据数组，并返回一个按回调函数中指定的属性（在我们的例子中是奖项的年份）分组的对象。因此，我们像这样按年份对条目进行分组：

```javascript
 let nestDataByYear = function (entries) {
    let yearGroups = d3.group(entries, d => d.year) 
	// ...
  }
```

![1](img/#ch18.xhtml_co_visualizing_individual_prizes_CO7-1)

这里我们使用了现代 JavaScript 的 lambda 简写函数，等同于 `function(d) { return d.year }`。

这种分组返回以下形式的条目数组：

```json
[ // yearGroups
  {1913: [{year: 1913, ...}, {year: 1913, ...}, ...]},
  {1921: [{year: 1921, ...}, {year: 1921, ...}, ...]},
  ...
]
```

现在，为了将此映射转换为所需的键值对象数组，我们将利用 JavaScript 的 `Array` 对象及其 `from` 方法。我们传入 `yearGroups` 映射和一个转换函数，该函数接受以 [key, values] 数组形式表示的各个组，并将它们转换为 {key: key, values: values} 对象。我们再次使用[解构赋值语法](https://oreil.ly/rREpC)来映射我们的键和值：

```javascript
let keyValues = Array.from(yearGroups, [key, values] => {key, values})
```

我们现在有了所需的函数，可以按年份对过滤后的获奖条目进行分组，并形成所需的键值形式：

```javascript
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

我们使用 JavaScript 数组的 [`sort` 方法](https://oreil.ly/VA1ot)按类别字母顺序对奖项进行排序。这将使年份之间的比较更容易。`sort` 期望一个正数或负数数值，我们使用布尔字母数字字符串比较来生成该值。

# 使用嵌套数据连接添加获奖者

在上一章的“组合条形图”中，我们看到了 D3 较新的 `join` 方法如何轻松地将数据变化（在该例中是按国家划分的奖项数量）与该数据的可视化（在该例中是条形图中的条形）同步。我们的按年份获奖者图表本质上是一个条形图，其中各个条形由奖项（圆形标记）表示。现在我们将看到如何通过使用两个数据连接和上一节生成的嵌套数据集轻松完成此操作。

嵌套数据首先从 `onDataChange` 传递到我们时间图表的 `updateTimeChart` 方法。然后我们使用第一个数据连接来创建年份组，使用我们的序数 x 比例尺（将年份映射到像素位置，参见示例 18-1）定位它们，并按年份命名：

```javascript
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

我们希望根据年份键（year key）将年份数据连接到其对应的列，而不是使用默认的数组索引。因为如果我们的嵌套数组中存在年份间隔（用户选择的数据集中经常如此），数组索引就会发生变化。

![2](img/#ch18.xhtml_co_visualizing_individual_prizes_CO9-2)

我们的第一次数据连接使用键值数组来按年份生成圆形-条形组。

让我们使用 Chrome 的 Elements 标签页来查看我们从这第一次数据连接中所做的更改。图 18-3 显示我们的年份组已很好地嵌套在其父图表组中。

![dpj2 1803](img/dpj2_1803.png)

###### 图 18-3. 在第一次数据连接中创建年份组的结果

让我们检查一下，确保我们的嵌套数据已正确绑定到其对应的年份组。在图 18-4 中，我们按年份名称选择一个组元素并检查它。如要求所示，正确的数据已按年份绑定，显示了 1901 年六位诺贝尔奖得主的数据对象数组。

将年份组数据连接到其对应的组后，我们现在可以将这些值连接到代表每年的圆形标记组。我们需要做的第一件事是选择所有带有我们刚刚添加的键值数据的年份组，并将值数组（该年份的奖项）绑定到一些 *winner* 占位符上，这些占位符很快将连接到一些圆形标记。这通过以下 D3 调用实现：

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

我们将使用值数组通过 D3 的 join 来创建圆形。

![3](img/#ch18.xhtml_co_visualizing_individual_prizes_CO10-3)

我们使用一个可选的键来按名称跟踪圆形/获奖者——这在后续的过渡效果中会很有用。

![dpj2 1804](img/dpj2_1804.png)

###### 图 18-4. 使用 Chrome 控制台检查第一次数据连接的结果

现在我们已经用获奖条目数据创建了 *circle* 占位符，剩下的就是使用 D3 的 `join` 方法将它们连接到圆形。这将跟踪数据的任何更改，并确保圆形同步创建和销毁。其余所需的简洁代码如下所示，见示例 18-4。

##### 示例 18-4. 第二次数据连接以生成奖项的圆形指示器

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

使用自定义的 `enter` 方法来追加任何需要的新圆形，并给它们一个默认的 y 位置（在 SVG 中 y 轴向下）在图表底部。

![2](img/#ch18.xhtml_co_visualizing_individual_prizes_CO11-2)

一个小的辅助方法根据奖项类别返回颜色。

![3](img/#ch18.xhtml_co_visualizing_individual_prizes_CO11-3)

年份组已经具有正确的 x 位置，因此我们只需要使用条形的带宽来设置半径并将圆形居中在条形中间。y 比例尺用于根据获奖者数组中的索引 `i` 设置条形的高度。

示例 18-4 中的代码完成了构建我们奖项时间图表的工作，根据需要创建新的指示器圆形，并将它们（以及任何现有的圆形）放置在由其数组索引指定的正确位置（参见图 18-5）。

![dpj2 1805](img/dpj2_1805.png)

###### 图 18-5. 我们成功的第二次数据连接的结果

尽管我们已经制作了一个完全可用的时间线，它将响应用户驱动的数据变化，但过渡效果有点生硬且缺乏吸引力。^(2) 现在让我们看看 D3 强大功能的一个绝佳演示：仅仅添加两行代码，就能在时间线状态变化时带来相当酷的视觉效果。

# 一点过渡的火花

目前的情况是，当用户选择一个新数据集时，^(3) 示例 18-4 中的更新模式会立即设置相关圆形的位置。我们现在想要做的是为这个重新定位添加动画，在几秒钟内平滑过渡。

任何用户驱动的过滤操作要么会保留一些现有指示器（例如，当我们从所有类别中只选择化学奖时），要么会添加一些新的指示器（例如，将我们的类别从物理改为化学），或者两者兼有。一个极端情况是过滤后什么都没有留下（例如，选择女性经济学奖得主）。这意味着我们需要决定现有指示器应该做什么，以及如何为新指示器的定位添加动画。

图 18-6 显示了我们希望在选择现有数据子集时发生的情况，在此例中是将所有诺贝尔奖过滤为仅包含物理奖得主。当用户选择物理类别时，除物理奖外的所有指示器都通过 `exit` 和 `remove` 方法被移除。同时，现有的物理指示器开始一个两秒钟的过渡，从它们当前位置移动到由其数组索引决定的最终位置。

![dpj2 1806](img/dpj2_1806.png)

###### 图 18-6. 选择现有数据子集时的过渡

你可能会惊讶地发现，这两种视觉效果——平滑地将现有条形移动到新位置，以及让任何新条形从图表底部生长出来——都可以通过在现有代码中仅添加两行来实现。这是对 D3 数据连接概念及其成熟设计的强大证明。

为了实现所需的过渡，我们在设置圆形标记的 y 位置（*cy* 属性）之前，添加了对 `transition` 和 `duration` 方法的调用。这些方法平滑了圆形的重新定位，在两秒钟（2000 毫秒）内缓动到位：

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

任何新圆形都从图表底部开始。

![2](img/#ch18.xhtml_co_visualizing_individual_prizes_CO12-2)

所有圆形在 2000 毫秒的持续时间内缓动到它们的 y 位置。

如你所见，D3 使得为数据过渡添加酷炫的视觉效果变得非常容易。这证明了其坚实的理论基础。我们现在拥有了完整的时间线图表，它能平滑地响应用户发起的数据变化。

## 更新条形图

当时间线图表模块被导入时，它会向核心模块的回调函数数组追加一个回调函数。当数据因用户交互而更新时，会调用此回调函数，并使用按年份嵌套的新国家数据更新时间线图表：

```
nbviz.callbacks.push(() => { 
  let data = nbviz.nestDataByYear(nbviz.countryDim\
              .top(Infinity))
  updateTimeChart(data)
})
```

![1](img/#ch18.xhtml_co_visualizing_individual_prizes_CO13-1)




这个匿名函数在核心模块中数据更新时被调用。

# 总结

继第 17 章的条形图之后，本章扩展了更新模式，展示了如何对嵌套数据使用第二次数据连接来创建新颖的图表。需要强调的是，这种创建新颖可视化的能力是 D3 的一大优势：你不受限于传统图表库的特定功能，而是可以实现对数据的独特转换。正如我们的诺贝尔奖条形图所示，构建传统的动态图表很容易，但 D3 能做的远不止于此。

我们还看到了，一旦建立了稳固的更新模式，通过引人入胜的转换来使你的可视化变得生动是多么容易。

在下一章中，我们将使用 D3 令人印象深刻的拓扑库来构建诺贝尔奖可视化（Nobel-viz）的地图组件。

^(1) D3 有一些方便的刷子工具，可以轻松选择 x 轴或 y 轴的部分区域。结合过渡效果，这可以成为一种引人入胜且直观的方式来增加大数据集的分辨率。参见[这个*bl.ocks.org*页面](https://oreil.ly/2Q0j7)获取一个好例子。

^(2) 正如在“过渡”中讨论的那样，从一个数据集到另一个数据集的视觉过渡既可以提供信息，又能为可视化增添连续感，使其更具吸引力。

^(3) 例如，按类别过滤奖项，只显示物理学获奖者。

# 第 19 章. 使用 D3 进行地图绘制

构建和定制地图可视化是 D3 的核心优势之一。它拥有一些非常复杂的库，支持各种投影方式，从常用的墨卡托投影和正射投影，到更专业的如等距圆锥投影。地图绘制似乎是 D3 核心开发者 Mike Bostock 和 Jason Davies 的某种执念，他们对细节的关注令人惊叹。如果你有地图绘制问题，D3 很可能能够处理所需的繁重工作。^(1) 在本章中，我们将使用我们的诺贝尔奖可视化（Nobel-viz）地图（图 19-1）来介绍 D3 地图绘制的核心概念。

![dpj2 1503](img/dpj2_1503.png)

###### 图 19-1. 本章的目标元素

# 可用的地图

最流行的地图格式是老旧的[shapefile](https://oreil.ly/XV4Cb)，它是为地理信息系统（GIS）软件开发的。有许多免费和专有的桌面程序^(2)可以操作和生成 shapefile。

不幸的是，shapefile 并非为网络设计，网络更倾向于使用基于 JSON 的地图格式，并且要求小巧高效的表示以限制带宽和相关延迟。

好消息是，有许多便捷的方法可以将 shapefile 转换为我们首选的 TopoJSON 格式，^(3)这意味着你可以在软件中操作你的 shapefile，然后将其转换为网络友好的格式。为网络数据可视化寻找地图的标准方法是首先寻找 TopoJSON 或 GeoJSON 版本，然后在更丰富的 shapefile 库中搜索，最后，作为最后手段，使用 shapefile 或等效编辑器自己制作。根据你打算进行的地图可视化程度，可能已经有现成的解决方案。对于世界地图或大陆投影（例如流行的 Albers USA）之类的东西，你通常可以找到多个具有不同精度级别的解决方案。

对于我们的诺贝尔地图，我们想要一个全球地图，至少显示所有 58 个诺贝尔奖获奖国家，并且几乎所有国家都有带标签的形状。幸运的是，D3 提供了许多示例世界地图，一个是 50 米网格分辨率，另一个是较小的 110 米分辨率地图。后者对于我们的相当粗略的要求来说已经足够了。^(4)

# D3 的地图数据格式

D3 使用两种基于 JSON 的几何数据格式：[GeoJSON](https://geojson.org)和[TopoJSON](https://oreil.ly/709GD)，后者是 Mike Bostock 设计的 GeoJSON 扩展，用于编码拓扑。GeoJSON 读起来更直观，但在大多数情况下 TopoJSON 效率高得多。通常，地图会转换为 TopoJSON 用于网络传输，因为大小是一个重要考虑因素。然后，TopoJSON 在浏览器中通过 D3 转换为 GeoJSON，以简化 SVG 路径创建、要素优化等。

### 注意

[Stack Overflow](https://oreil.ly/DvcaG)上有一个关于 TopoJSON 和 GeoJSON 之间区别的很好总结。

现在让我们看看这两种格式。理解它们的基本结构很重要，付出一点努力会有回报，特别是当你的地图绘制工作变得更加雄心勃勃时。

## GeoJSON

GeoJSON 文件包含一个`type`对象，可以是 Point、MultiPoint、LineString、MultiLineString、Polygon、MultiPolygon、GeometryCollection、Feature 或 FeatureCollection 之一。类型成员值的大小写必须是[驼峰命名法](https://oreil.ly/wS4q9)，如这里所示。它们也可能包含一个`crs`成员，指定特定的坐标参考系统。

FeatureCollection 是最大的 GeoJSON 容器，包含多个区域的地图通常使用这些来指定。FeatureCollection 包含一个`features`数组，其中每个元素都是上一段所列类型的 GeoJSON 对象。

示例 19-1 展示了一个典型的 FeatureCollection，包含一个国家地图数组，其边界由多边形指定。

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

每个 GeoJSON 文件包含一个带有`type`并包含……的对象

![2](img/#ch19.xhtml_co_mapping_with_d3_CO1-2)

……一个要素数组——在本例中是国家对象……

![3](img/#ch19.xhtml_co_mapping_with_d3_CO1-3)

……具有基于坐标的多边形几何形状。

![4](img/#ch19.xhtml_co_mapping_with_d3_CO1-4)

请注意，地理坐标以[经度, 纬度]对给出，这与传统的地理定位相反。这是因为 GeoJSON 使用[X,Y]坐标方案。

尽管 GeoJSON 比 shapefile 更简洁，并且是首选的 JSON 格式，但在地图编码中存在大量冗余。例如，共享边界被指定了两次，浮点坐标格式相当不灵活，并且对于许多任务来说过于精确。TopoJSON 格式旨在解决这些问题，并产生一种更高效的方式将地图交付到浏览器。

### TopoJSON



TopoJSON 由 Mike Bostock 开发，是 GeoJSON 的扩展，它编码了拓扑结构，将几何图形从称为弧的共享线段池中拼接在一起。由于它们重用了这些弧，TopoJSON 文件通常比等效的 GeoJSON 文件小 80%！此外，采用拓扑方法进行地图表示，可以实现许多利用拓扑的技术。其中之一是保持拓扑形状的简化，^(5) 它可以在保留足够细节的同时，消除 95%的地图点。等值区域图和自动地图着色也得以实现。示例 19-2 展示了 TopoJSON 文件的结构。

##### 示例 19-2. 我们的 TopoJSON 世界地图的结构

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

TopoJSON 对象具有`Topology`类型，必须包含一个`objects`对象和一个`arcs`数组。

![2](img/#ch19.xhtml_co_mapping_with_d3_CO2-2)

在这个例子中，对象是`countries`和`land`，两者都是由弧定义的`GeometryCollections`。

![3](img/#ch19.xhtml_co_mapping_with_d3_CO2-3)

每个几何体（在此例中定义一个国家形状）由多个弧路径定义，这些路径由`arcs`数组中按索引引用的连续弧组成 ![4](img/4.png)。

![4](img/#ch19.xhtml_co_mapping_with_d3_CO2-4)

用于构建对象的组件弧数组。弧通过索引引用。

![5](img/#ch19.xhtml_co_mapping_with_d3_CO2-5)

将位置量化为整数而非浮点数所需的数字。

TopoJSON 格式更小的体积，如果你必须将其获取到 Web 浏览器中，显然是一个巨大的优势。通常只有 GeoJSON 格式可用，因此能够将其转换为 TopoJSON 是一项便捷的功能。D3 提供了一个小型命令行工具来完成这项工作。它被称为`geo2topo`，是 TopoJSON 包的一部分，可以通过`node`安装。

## 将地图转换为 TopoJSON

你可以通过`node`仓库安装 TopoJSON（参见第 1 章），使用`-g`标志进行全局^(6)安装：

```
$ npm install -g topojson
```

安装了`topojson`后，将现有的 GeoJSON 转换为 TopoJSON 非常简单。这里我们从命令行对 GeoJSON *geo_input.json*文件调用`geo2topo`，指定输出文件*topo_output.json*：

```
$ geo2topo -o topo_output.json geo_input.json
```

或者，你可以将结果通过管道输出到文件：

```
$ geo2topo geo_input.json > topo_output.json
```

`geo2topo`有许多有用的选项，例如量化，它允许你指定地图的精度。尝试使用此选项可以生成小得多的文件，而质量几乎没有可察觉的降低。你可以在[geo2topo 命令行参考](https://oreil.ly/mp0RN)中查看完整规范。如果你想以编程方式转换地图文件，有一个方便的 Python 库可以完成这项工作，*topojson.py*。你可以在[GitHub](https://oreil.ly/8t7Ko)上找到它。

现在我们已经将地图数据转换为轻量、高效、针对 Web 优化的格式，让我们看看如何使用 JavaScript 将其转换为交互式 Web 地图。

# D3 Geo、投影和路径

D3 有一个客户端*topojson*库，专门用于处理 TopoJSON 数据。它将优化的、基于弧的 TopoJSON 转换为基于坐标的 GeoJSON，准备好由 D3 的`projection`和`path`对象（位于*d3.geo*库中）进行操作。

示例 19-3 展示了从 TopoJSON *world-100m.json*地图中提取我们诺贝尔地图所需的 GeoJSON 要素的过程。这为我们提供了代表国家及其边界的基于坐标的多边形。

为了从刚刚传递到浏览器的 TopoJSON `world`对象中提取所需的 GeoJSON 要素，我们使用*topojson*的`feature`和`mesh`方法。`feature`返回指定对象的 GeoJSON Feature 或 FeatureCollection，而`mesh`返回代表指定对象网格的 GeoJSON MultiLineString 几何对象。

`feature`和`mesh`方法的第一个参数是 TopoJSON 对象，第二个参数是我们想要提取的要素的引用（在示例 19-3 中是`land`和`countries`）。在我们的世界地图中，`countries`是一个 FeatureCollection，包含一个国家`features`数组（示例 19-3，![2](img/2.png)）。

`mesh`方法有第三个参数，它指定一个过滤函数，该函数以共享网格弧的两个几何对象（`a`和`b`）作为参数。如果弧是未共享的，那么`a`和`b`是相同的，这允许我们过滤掉世界地图中的外部边界（示例 19-3，![3](img/3.png)）。

##### 示例 19-3. 提取我们的 TopoJSON 要素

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
export let initMap = function(world, names) {
    // EXTRACT OUR REQUIRED FEATURES FROM THE TOPOJSON
    let land = topojson.feature(world, world.objects.land),
        countries = topojson.feature(world, world.objects.countries)
                      .features, 
        borders = topojson.mesh(world, world.objects.countries,
                    function(a, b) { return a !== b; }); 
    // ...
}
```

![1](img/#ch19.xhtml_co_mapping_with_d3_CO3-1)

使用 D3 的辅助函数加载地图数据，并将其发送到`ready`函数以启动地图图表。

![2](img/#ch19.xhtml_co_mapping_with_d3_CO3-2)

使用`topojson`从 TopoJSON 数据中提取我们想要的要素，并以 GeoJSON 格式交付。

![3](img/#ch19.xhtml_co_mapping_with_d3_CO3-3)

仅过滤国家之间共享的内部边界。如果一个弧仅被一个几何体（在此例中是一个国家）使用，那么`a`和`b`是相同的。

D3 中的地图表示通常遵循一个标准模式。我们首先创建一个 D3 `projection`，使用 D3 众多不同的投影之一。然后我们使用这个`projection`创建一个`path`。这个`path`随后用于将从 TopoJSON 对象中提取的要素和网格转换为在浏览器窗口中显示的 SVG 路径。现在让我们来探讨 D3 `projection`这个丰富的主题。

## 投影



# D3 地图投影与路径生成

## 地图投影的挑战

自人们认识到地球是球体以来，地图面临的主要挑战之一就是如何将三维的地球或其重要部分以二维形式呈现。1569 年，佛兰德制图家杰拉杜斯·墨卡托通过将地球中心延伸到重要边界坐标并将其投影到周围的圆柱体上，巧妙地解决了这个问题。这种方法具有一个有用的特性：将恒定航线（称为 ***rhumb lines***）表示为直线段，这对于使用地图的航海导航员来说非常有用。不幸的是，投影过程会扭曲距离和大小，随着从赤道向两极移动，比例尺会放大。因此，巨大的非洲大陆在地图上看起来并不比格陵兰岛大多少，而实际上它的面积是格陵兰岛的约 14 倍。

所有投影都像墨卡托投影一样是一种折衷方案，而 D3 的优势在于其丰富的选择意味着可以平衡这些折衷，找到适合特定任务的投影。[⁷] 图 19-2 展示了我们诺贝尔地图的一些替代 `projection`，包括最终可视化中选择的等矩形投影。约束条件是在矩形窗口内显示所有诺贝尔奖获奖国家，并尝试最大化可用空间，特别是在欧洲，那里有许多地理面积较小但获奖数量相对较多的国家。

## 创建 D3 投影

要创建 D3 `projection`，只需使用适用的 *d3.geo* 方法之一：

```javascript
let projection = d3.geoEquirectangular()
// ...
```

D3 `projection` 具有许多有用的方法。通常使用 `translate` 方法将地图平移容器宽度和高度的一半，覆盖默认值 `[480, 250]`。还可以设置精度，这会影响 `projection` 中使用的 *自适应重采样* 程度。自适应重采样是一种巧妙的技术，可以在保持高效性能的同时提高投影线的准确性。[⁸] 地图的比例尺及其中心的经度和纬度可以通过 `scale` 和 `center` 方法设置。

![dpj2 1902](img/dpj2_1902.png)

###### 图 19-2\. 诺贝尔地图的一些替代投影

## 组合投影方法

将 `projection` 方法组合在一起，以下代码是我们诺贝尔可视化世界等矩形地图所使用的代码。请注意，它是手动调整的，以最大化诺贝尔奖获奖国家的空间。两极被截断，因为北极和南极都没有获奖者（注意等矩形地图假设宽度/高度比为 2）：

```javascript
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

## 路径生成

一旦为地图选择了合适的 `projection`，就可以用它来创建 D3 地理 `path` 生成器，这是 SVG `path` 生成器（`d3.svg.path`）的一个专门变体。这个 `path` 接受任何 GeoJSON 特征或几何对象（如 FeatureCollection、Polygon 或 Point），并返回 SVG `d` 元素的路径数据字符串。例如，使用我们的地图 `borders` 对象，描述 `MultiLineString` 的地理边界坐标被转换为 SVG 的路径坐标。

通常，我们创建 `path` 并一次性设置其 `projection`：

```javascript
var projection = d3.geoEquirectangular()
// ...

var path = d3.geoPath()
             .projection(projection);
```

通常，我们使用 `path` 作为函数来生成 SVG 路径的 `d` 属性，使用通过 `datum` 方法绑定的 GeoJSON 数据（用于绑定单个对象——不是数组——是 `data([object])` 的简写）。因此，要使用我们刚刚使用 `topojson.mesh` 提取的边界数据来绘制国家边界，我们使用以下代码：

```javascript
// BOUNDRY MARKS
svg.insert("path", ".graticule") 
    .datum(borders)
    .attr("class", "boundary")
    .attr("d", path);
```

![1](img/#ch19.xhtml_co_mapping_with_d3_CO5-1)

我们希望将边界 SVG 插入到地图的 `graticule`（网格）覆盖层之前（下方）。

图 19-3 显示了 Chrome 控制台中 TopoJSON `borders` 对象的输出，该对象从我们的世界地图数据中提取，以及由我们的 *d3.geo* `path` 使用等矩形 `projection` 生成的路径。

地理路径生成器是 D3 地图呈现的主要工具。我建议尝试不同的 `projection` 和简单几何图形，以获得直观感受，探索在 [*bl.ocks.org*](https://bl.ocks.org/mbostock) 和 [D3 的 GitHub 页面文档](https://oreil.ly/2qgyf) 中找到的惊人数量的示例，并查看这个[很棒的小演示](https://oreil.ly/NansT)。

![dpj2 1903](img/dpj2_1903.png)

###### 图 19-3\. 路径生成器，从几何图形到 SVG 路径

## 网格线

*D3.geo* 的一个有用组件，也是我们诺贝尔地图中使用的一个组件是 `graticule`（或地图网格），这是地理形状生成器之一。[⁹] 这会创建一个由经线（经度线）和纬线（纬度线）组成的全局网格，默认间距为 10 度。当我们的 `path` 应用于这个 `graticule` 时，它会生成一个适当投影的网格，如 图 19-1 所示。

示例 19-4 展示了如何将 `graticule` 添加到地图中。请注意，如果您希望网格覆盖地图路径，则其 SVG 路径应在 DOM 树中位于地图路径之后。正如您将看到的，您可以使用 D3 的 `insert` 方法来强制执行此顺序。

##### 示例 19-4\. 创建 `graticule`

```javascript
var graticule = d3.geo.graticule()
                  .step([20, 20]); 

svg.append("path")
    .datum(graticule) 
    .attr("class", "graticule")
    .attr("d", path); 
```

![1](img/#ch19.xhtml_co_mapping_with_d3_CO6-1)

创建一个 `graticule`，将网格间距设置为 20 度。

![2](img/#ch19.xhtml_co_mapping_with_d3_CO6-2)

注意 `datum` 是 `data([graticule])` 的简写。

![3](img/#ch19.xhtml_co_mapping_with_d3_CO6-3)

使用 `path` 生成器接收 `graticule` 数据并返回网格路径。

## 组合元素

现在我们有了网格覆盖层以及使用所需 `projection` 将地图文件转换为 SVG 路径的能力，让我们将这些元素组合在一起。

# 组合所有元素

使用前面讨论的 `projection`、`path` 和 `graticule` 组件，我们现在将创建基本地图。此地图旨在响应用户事件，突出显示所选获奖者代表的国家，并在国家中心用填充的红色圆圈反映获奖者数量。我们将单独处理此交互式更新。

示例 19-5 展示了构建基本全球地图所需的代码。它遵循现在应该熟悉的模式：从其 `div` 容器（ID `nobel-map`）获取 `mapContainer`，向其附加一个 `<svg>` 标签，然后继续添加 SVG 元素，在本例中是 D3 生成的地图路径。



我们的地图包含固定组件（例如，`projection` 和 `path` 的选择），这些组件不依赖于任何数据变化，并在初始化 `nbviz.initMap` 方法之外定义。`nbviz.initMap` 在使用服务器数据初始化可视化时被调用。它接收 TopoJSON `world` 对象，并使用它与 `path` 对象一起构建基本地图。图 19-4 展示了结果。

##### 示例 19-5\. 构建地图基础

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

`world` TopoJSON 对象，包含国家特征，以及一个 `names` 数组，将国家名称与国家特征 ID 关联起来（例如，`{id:36, name: 'Australia'}`）。

![2](img/#ch19.xhtml_co_mapping_with_d3_CO7-2)

一个对象，如果给定国家名称键，将返回其对应的 GeoJSON 几何图形。

![3](img/#ch19.xhtml_co_mapping_with_d3_CO7-3)

请注意，我们在 `graticule` 网格之前插入了这个 `path`，以保持网格覆盖在顶层。

![4](img/#ch19.xhtml_co_mapping_with_d3_CO7-4)

使用 `datum` 将整个 `land` 对象分配给我们的 `path`。

![dpj2 1904](img/dpj2_1904.png)

###### 图 19-4\. 基本地图

地图形状就位后，我们可以使用一些 CSS 来设置图 19-4 的样式，为海洋添加浅蓝色，为陆地添加浅灰色。`graticule` 是半透明的深灰色，国家边界是白色：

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

SVG 地图组装完成后，让我们看看如何使用获奖者数据集来绘制诺贝尔奖获奖国家以及表示获奖数量的红色指示器。

## 更新地图

我们的诺贝尔地图第一次更新是在可视化初始化时。此时，所选数据集是未经过滤的，包含所有诺贝尔奖得主。随后，根据用户应用的筛选条件（例如，所有化学奖得主或来自法国的得主），数据集将发生变化，我们的地图也会相应地改变。

因此，更新地图涉及向其发送一个诺贝尔奖获奖国家的数据集，其中包含当前的获奖数量，这取决于用户应用的筛选条件。为此，我们使用 `updateMap` 方法：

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

我们希望在将此数组发送到 D3 地图之前对其进行转换。以下代码完成了这项工作，提供了一个国家对象数组，其中包含属性 `geo`（该国家的 GeoJSON 几何图形）、`name`（国家名称）和 `number`（该国家的诺贝尔奖得主数量）：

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

使用国家的键（在这种情况下是其名称）来检索其 GeoJSON 特征。

我们希望在获奖国家的中心显示一个红色圆形指示器，表示获奖数量。圆圈的面积应与获奖数量（绝对值或人均值）成正比，这意味着（根据圆面积 = π × 半径平方）它们的半径应该是该获奖数量平方根的函数。D3 提供了一个方便的 `sqrt` 比例尺来满足这种需求，允许你设置一个定义域（在这种情况下是最小和最大获奖数量）和一个值域（最小和最大指示器半径）。

让我们快速看一下 `sqrt` 比例尺的实际应用。在下面的代码中，我们设置了一个定义域在 0 到 100 之间、值域从零开始且最大面积为 25（5 × 5）的比例尺。这意味着用 50（值域的一半）调用比例尺应该返回最大面积一半的平方根（12.5）：

```
var sc = d3.scaleSqrt().domain([0, 100]).range([0, 5]);
sc(50) // returns 3.5353..., the square root of 12.5
```

为了创建我们的指示器半径比例尺，我们使用 `nbviz_core.js` 中指定的最大和最小半径来设置其值域，创建一个 `sqrt` 比例尺：

```
var radiusScale = d3.scaleSqrt()
    .range([nbviz.MIN_CENTROID_RADIUS,
    nbviz.MAX_CENTROID_RADIUS]);
```

为了获得比例尺的定义域，我们使用这个 `mapData` 来获取每个国家的最大获奖者数量，并将该值用作定义域的上限，下限为 `0`：

```
var maxWinners = d3.max(mapData.map(d => d.number))
// DOMAIN OF VALUE-INDICATOR SCALE
radiusScale.domain([0, maxWinners]);
```

为了将我们的国家形状添加到现有地图中，我们将 `mapData` 绑定到 `countries` 组上类为 `country` 的选择，并实现一个更新模式（参见“使用数据更新 DOM”）来首先添加 `mapData` 所需的任何国家形状。我们不是移除未绑定的国家路径，而是使用 CSS `opacity` 属性使绑定的国家可见，未绑定的不可见。使用两秒的过渡效果使这些国家适当地淡入淡出。示例 19-6 展示了更新模式。

##### 示例 19-6\. 更新国家形状



```
let countries = svg
   .select('.countries').selectAll('.country')
   .data(mapData, d => d.name)
// 使用数据连接使选中的国家可见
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

使用 GeoJSON 数据通过我们的 `path` 对象创建国家地图形状。

![2](img/#ch19.xhtml_co_mapping_with_d3_CO10-2)

UI 占位符，在鼠标悬停时将 SVG 路径设置为 `active` 类。注意，这里我们使用了 `function` 关键字，而不是通常的箭头函数简写（`⇒`）。这是因为我们希望使用 D3 通过 `this` 关键字访问鼠标进入的 DOM 元素（地图区域），而箭头函数中无法使用 `this`。

![3](img/#ch19.xhtml_co_mapping_with_d3_CO10-3)

一个自定义的 `exit` 函数，在 2000（`TRANS_DURATION`）毫秒内淡出（将不透明度设置为 0）国家形状。

![4](img/#ch19.xhtml_co_mapping_with_d3_CO10-4)

任何新国家都会在 2000（`TRANS_DURATION`）毫秒内淡入（不透明度为 1）。

请注意，我们为新进入的国家添加了一个 CSS `country` 类，将其颜色设置为浅绿色。除此之外，鼠标事件用于在光标悬停时将国家标记为 `active`，并用较深的绿色突出显示。以下是 CSS 类：

```
.country{
    fill: rgb(175, 195, 186); /* 浅绿色 */
}

.country.active{
    fill: rgb(155, 175, 166); /* 深绿色 */
}
```

示例 19-6 中显示的更新模式将平滑地从旧数据集过渡到新数据集，这些数据集是响应用户应用的过滤器而生成的，并传递给 `updateMap`。我们现在需要做的是添加类似的响应式填充圆形指示器，以活动国家为中心，并反映其当前值，即其诺贝尔奖获得数量的绝对或相对（人均）度量。

## 添加数值指示器

为了添加我们的圆形数值指示器，我们希望使用一个与创建国家 SVG 路径类似的更新模式。我们希望将 `mapData` 数据集绑定到选择集，并相应地添加、更新和移除我们的指示器圆圈。与国家形状一样，我们将调整指示器的不透明度以将其添加到地图中或从地图中移除。

指示器需要放置在各自国家的中心。D3 的 `path` 生成器提供了许多用于处理 GeoJSON 几何图形的实用方法。其中之一是 `centroid`，它计算指定要素的投影质心：

```
// 给定国家的 GeoJSON (country.geo)
// 计算中心的 x, y 坐标
var center = path.centroid(country.geo);
// center = [x, y]
```

虽然 `path.centroid` 通常效果相当好，并且对于标记形状、边界等非常有用，但它可能会产生奇怪的结果，尤其是在处理高度凹陷的几何图形时。幸运的是，我们存储在“获取诺贝尔数据可视化的国家数据”中的世界国家数据包含了所有诺贝尔奖国家的中心坐标。

我们将首先编写一个小方法，根据 `mapData` 对象检索这些坐标：

```
var getCentroid = function(d) {
    var latlng = nbviz.data.countryData[d.name].latlng; 
    return projection([latlng[1], latlng[0]]); 
};
```

![1](img/#ch19.xhtml_co_mapping_with_d3_CO11-1)

通过名称获取我们国家中心的纬度和经度，使用存储的世界国家数据。

![2](img/#ch19.xhtml_co_mapping_with_d3_CO11-2)

使用我们的等距圆柱投影将这些坐标转换为 SVG 坐标。

如示例 19-7 所示，我们将 `mapData` 绑定到我们在示例 19-5 中添加的 `centroids` 组中所有 `centroid` 类元素的选择集。数据通过 `name` 键绑定。

### 示例 19-7\. 将奖项数量指示器添加到诺贝尔国家的质心

```
let updateMap = function(countryData) {
//...
  // 使用 NAME 键绑定地图数据
  let centroids = svg
     .select('.centroids').selectAll('.centroid')
     .data(mapData, d => d.name) 
  // 将数据连接到圆形指示器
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

这个 2000 毫秒的过渡通过增加不透明度来淡入圆形标记，同时过渡到其新的半径。

使用一些 CSS，我们可以使指示器呈红色并略微透明，从而允许地图细节以及在欧洲密集分布的其他指示器显示出来。如果用户通过 UI 栏上的国家过滤器选择了某个国家，它将被标记为 `active` 并赋予金色色调。以下是实现此目的的 CSS：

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

这允许鼠标事件传播到圆圈下方的国家形状，使用户仍然可以单击它们。

我们刚刚添加的活动质心指示器是我们诺贝尔奖地图的最后一个元素。现在让我们看看完整的文章。

## 我们完成的地图

随着国家和指示器更新模式的就位，我们的地图应该能够响应用户驱动的过滤器并进行平滑过渡。图 19-5 显示了选择诺贝尔经济学奖的结果。只有获奖国家保持高亮显示，并且数值指示器被调整大小，反映了美国在该类别的主导地位。

![dpj2 1905](img/dpj2_1905.png)

**图 19-5\. （左）显示包含完整诺贝尔数据集的地图；（右）按类别过滤奖项，显示经济学奖获奖者（以及美国经济学家的主导地位）**

目前的地图不是交互式的，但当用户将鼠标悬停在特定国家上时，它会通过调用 `mouseenter` 和 `mouseout` 回调函数并添加或移除 `active` 类来显示。这些回调可以很容易地用于为地图添加更多功能，例如工具提示或将国家用作可点击的数据过滤器。现在让我们使用这些来构建一个简单的工具提示，以显示鼠标悬停的国家和一些简单的奖项信息。

## 构建简单的工具提示
```



工具提示和其他交互式小部件是数据可视化工具中常见的需求，虽然它们可能变得相当复杂，特别是当它们本身具有交互性时（例如，鼠标悬停时出现的菜单），但有一些简单的技巧非常实用。在本节中，我将展示如何构建一个简单但非常有效的工具提示。图 19-6 展示了我们想要构建的效果。

![dpj2 1504](img/dpj2_1504.png)

###### 图 19-6. 为我们的诺贝尔奖地图添加一个简单的工具提示

让我们回顾一下当前的 `countries` 更新，其中在数据连接过程中添加了 `mouseenter` 和 `mouseout` 事件处理程序：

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

1.  在 HTML 中创建一个工具提示框，并为我们要显示的信息设置占位符——在本例中，是国家名称和所选奖项类别的获奖次数。

2.  当用户将鼠标移入一个国家时，在鼠标上方显示这个 HTML 框，并在他们将鼠标移出时隐藏它。

3.  在显示时，使用绑定到鼠标下方国家的数据来更新该框。

我们通过向诺贝尔奖可视化地图部分添加一个内容块来创建工具提示的 HTML，该块的 ID 为 `map-tooltip`，包含一个用于标题的 `<h2>` 标题和一个用于工具提示文本的 `<p>` 标签：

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

我们还需要一些 CSS 来设置工具提示的外观和感觉，将其添加到我们的 *style.css* 文件中：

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

最初，工具提示被隐藏在浏览器窗口（虚拟的）左侧很远的地方，使用了一个很大的负 x 索引。

有了工具提示的 HTML 并且元素被隐藏在浏览器窗口左侧（`left` 为 –9999 像素）之后，我们只需要扩展我们的 `mousein` 和 `mouseout` 回调函数来显示或隐藏工具提示。当用户将鼠标移入一个国家时调用的 `mousein` 函数完成了大部分工作：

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

我们使用鼠标坐标以及工具提示框的宽度和高度来定位该框，使其水平居中并大致位于鼠标光标上方（宽度和高度不包括工具提示 `<div>` 周围的 10 像素内边距）。

![4](img/#ch19.xhtml_co_mapping_with_d3_CO15-4)

当鼠标离开一个国家时，我们通过将其放置在地图的最左侧来隐藏工具提示。

编写了 `mouseenter` 回调函数后，我们现在只需要一个 `mouseout` 来通过将工具提示放置在浏览器窗口左侧很远的地方来隐藏它：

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

当鼠标离开该国家时，我们将工具提示移到左侧很远的地方，超出浏览器视口，并从该国家移除 `'active'` 类，使其恢复为默认的国家颜色。

随着 `mouseenter` 和 `mouseout` 函数协同工作，你应该会看到工具提示在需要的地方出现和消失，正如图 19-6 所示。

## 更新地图

当地图模块被导入时，它会向核心模块的回调函数数组附加一个回调函数。当数据因用户交互而更新时，会调用此回调函数，并使用新的国家数据更新条形图：

```
nbviz.callbacks.push(() => { 
  let data = nbviz.getCountryData()
  updateMap(data)
})
```

![1](img/#ch19.xhtml_co_mapping_with_d3_CO17-1)

当数据更新时，核心模块中会调用这个匿名函数。

现在我们已经构建了诺贝尔奖数据可视化的地图组件，让我们在继续展示用户输入如何驱动可视化之前，总结一下我们所学到的内容。

# 总结

D3 制图是一个丰富的领域，有许多不同的投影和大量的实用方法来帮助操作几何图形。但构建地图遵循一个相当标准的程序，正如本章所演示的：你首先选择你的投影——比如，墨卡托投影，或者可能是用于绘制美国地图的[阿尔伯斯圆锥投影](https://oreil.ly/Nz6Ar)。然后，你使用这个投影创建一个 D3 `path` 生成器，它将 GeoJSON 要素转换为 SVG 路径，从而创建你看到的地图。GeoJSON 通常是从更高效的 TopoJSON 数据中提取的。

本章还演示了使用 D3 交互式地突出显示地图和处理光标移动是多么容易。总的来说，这些基本技能应该能让你开始构建自己的地图可视化。

现在我们已经构建了所有基于 SVG 的图形元素，让我们看看 D3 与传统 HTML 元素配合得有多好，通过构建我们的获奖者列表和个人简介框。



^(1) 例如，几何投影的数学原理可能很快就会变得复杂。

^(2) 我使用并强烈推荐开源的 [QGIS](https://www.qgis.org/en/site)。

^(3) Python 的 `topojson.py` 和 TopoJSON 命令行程序。

^(4) 正如我们将看到的，它确实缺少了我们诺贝尔奖国家中的几个，但这些国家太小而无法点击，并且我们拥有它们中心的坐标，允许叠加一个视觉提示。

^(5) 请参阅 [Mike Bostock 的这个网站](https://bost.ocks.org/mike/simplify) 以获取一个非常酷的示例。

^(6) 通过全局安装，你可以在任何目录中使用 `geo2topo` 命令。

^(7) [D3 `projection` 的扩展集](https://oreil.ly/14vLd) 是 D3 扩展的一部分，不在主库中。

^(8) 请参阅 [`https://oreil.ly/oAppn`](https://oreil.ly/oAppn) 以获取一个很好的演示。

^(9) 请参阅 [D3 GitHub](https://oreil.ly/KqnF6) 以获取完整列表。

# 第 20 章. 可视化个人获奖者

我们希望我们的诺贝尔奖可视化（Nobel-viz）包含一个当前选定获奖者的列表和一个传记框（也称为 bio-box），以显示个人获奖者的详细信息（参见 图 20-1）。通过点击列表中的获奖者，用户可以在传记框中看到他或她的详细信息。在本章中，我们将看到如何构建列表和传记框，当用户选择新数据（使用菜单栏过滤器）时如何重新填充列表，以及如何使列表可点击。

![dpj2 2001](img/dpj2_2001.png)

###### 图 20-1. 本章的目标元素

正如本章将演示的，D3 不仅仅用于构建 SVG 可视化。你可以将数据绑定到任何 DOM 元素，并使用它来更改其属性和属性或其事件处理回调函数。D3 的数据连接和事件处理（通过 `on` 方法实现）与常见的用户界面（如本章的可点击列表和选择框）配合得非常好。^(1)

让我们首先处理获奖者列表以及如何使用当前选定获奖者的数据集来构建它。

# 构建列表

我们使用一个包含年份、类别和名称列的 HTML 表格来构建获奖者列表（参见 图 20-1）。此列表的基本框架在 Nobel-viz 的 `index.xhtml` 文件中提供：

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

我们将在 `style.css` 中使用一些 CSS 来设置此表格的样式，调整列的宽度和字体大小：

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

`overflow: scroll` 裁剪列表的内容（将其保持在我们的 `nobel-list` 容器内）并添加滚动条，以便我们可以访问所有获奖者。`overflow-x: hidden` 抑制添加水平滚动条。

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

为了创建这些行，当应用程序初始化以及随后当用户应用数据过滤器并且获奖者列表发生变化时（参见 “基本数据流”），我们的中央 `onDataChange` 将调用一个 `updateList` 方法。`updateList` 接收的数据将具有以下结构：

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

示例 20-1 显示了 `updateList` 方法。接收到的数据首先按年份排序，然后在删除任何现有行之后，用于构建表格行。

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

一个现在熟悉的连接模式，使用绑定的获奖者数据来创建和更新列表项。

![2](img/#ch20.xhtml_co_visualizing_individual_winners_CO2-2)

当用户点击一行时，此点击处理函数将把绑定到该行的获奖者数据传递给 `displayWinner` 方法，该方法将相应地更新传记框。

![3](img/#ch20.xhtml_co_visualizing_individual_winners_CO2-3)

这个自定义的 `exit` 函数在两秒的过渡期内淡出任何多余的行，在移除它们之前将其不透明度降低为零。

![4](img/#ch20.xhtml_co_visualizing_individual_winners_CO2-4)

首先，我们使用获奖者的数据创建一个包含年份、类别和名称的数据数组，该数组将用于创建行的 `<td>` 数据单元格……​

![5](img/#ch20.xhtml_co_visualizing_individual_winners_CO2-5)

……​然后我们将此数组连接到行的数据单元格（`td`）并使用它来设置它们的文本。

![6](img/#ch20.xhtml_co_visualizing_individual_winners_CO2-6)

每次数据更改时，我们都会从新数据集中随机选择一个获奖者，并在传记框中显示他或她。

当用户将光标移到我们获奖者表格中的一行上时，我们希望突出显示该行，并将指针样式更改为 `cursor` 以指示该行可点击。这两个细节都通过以下 CSS 修复，添加到我们的 `style.css` 文件中：

```
#nobel-list tr:hover{
    cursor: pointer;
    background: lightblue;
}
```

我们的 `updateList` 方法调用 `displayWinner` 方法，以便在点击行或数据更改时（随机选择）构建获奖者的传记框。现在让我们看看传记框是如何构建的。

# 构建传记框



个人简介框使用获奖者对象来填充一份简短的个人传记细节。个人简介框的 HTML 骨架在`index.xhtml`文件中提供，包含传记元素的内容块和一个`readmore`页脚，该页脚提供了一个指向获奖者更多信息的维基百科链接：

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

`style.css`中的一些 CSS 设置了列表和简介框元素的位置，调整了它们内容块的大小，并提供了边框和字体细节：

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

有了我们的内容块，我们需要调用数据 API 来获取填充它们所需的数据。示例 20-2 展示了用于构建该框的`displayWinner`方法。

##### 示例 20-2. 更新选定获奖者的传记框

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

我们的`nobel-winner`元素有一个顶部边框（CSS：`border-top: 4px solid`），我们将根据获奖者的类别为其着色，使用在`nbviz_core.js`中定义的`categoryFill`方法。

![2](img/#ch20.xhtml_co_visualizing_individual_winners_CO3-2)

我们选择所有 class 为`property`的 div 中的`<span>`标签。它们的形式是`<span name=`*`category`*`></span>`。我们使用 span 的`name`属性从诺贝尔获奖者数据中检索正确的属性，并用它来设置标签的文本。

![3](img/#ch20.xhtml_co_visualizing_individual_winners_CO3-3)

这里，如果获奖者有图片，我们设置其`src`（源）属性。如果图片不可用，我们使用图片标签的`display`属性将其隐藏（设置为`none`），如果可用则显示它（默认的`inline`）。

![4](img/#ch20.xhtml_co_visualizing_individual_winners_CO4-1)

我们的获奖者姓名是从维基百科抓取的，可用于检索其维基百科页面。

## 更新获奖者列表

当导入详情（获奖者列表和传记）模块时，它会向核心模块的回调函数数组附加一个回调函数。当数据因用户交互而更新时，此回调函数被调用，并使用 Crossfilter 的国家维度用新的国家数据更新列表：

```javascript
nbviz.callbacks.push(() => { 
  let data = nbviz.countryDim.top(Infinity)
  updateList(data)
})
```

![1](img/#ch20.xhtml_co_visualizing_individual_winners_CO4-1)

这个匿名函数在核心模块中当数据更新时被调用。

现在我们已经了解了如何通过允许用户显示获奖者的传记来为我们的诺贝尔可视化增添一点个性，让我们在继续查看菜单栏如何构建之前总结本章内容。

# 总结

在本章中，我们看到了 D3 如何用于构建传统的 HTML 结构，而不仅仅是 SVG 图形。D3 在构建列表、表格等元素方面与显示圆形或改变线条旋转一样得心应手。只要存在需要通过网页元素反映的动态数据，D3 很可能能够优雅高效地解决问题。

涵盖了我们的获奖者列表和传记框之后，我们已经了解了诺贝尔可视化中所有视觉元素是如何构建的。剩下的就是查看可视化的菜单栏是如何构建的，以及它对数据集和奖项度量所做的更改如何被这些视觉元素所反映。

^(1) 我们将在第 21 章中介绍选择框（作为数据过滤器）。

# 第 21 章. 菜单栏

前面的章节展示了如何构建交互式诺贝尔奖可视化的视觉组件：显示所有诺贝尔奖获得者年份的时间图表、显示地理分布的地图、显示当前选定获奖者的列表，以及比较各国绝对和人均获奖次数的条形图。在本章中，我们将看到用户如何通过使用选择器和按钮（参见图 21-1）与可视化交互，创建一个过滤后的数据集，然后该数据集被视觉组件所反映。例如，在类别选择框中选择物理学，将仅在诺贝尔奖可视化（Nobel-viz）元素中显示物理学奖获得者。我们菜单栏中的过滤器是累积的，因此我们可以，例如，只选择来自法国的女性化学家获得诺贝尔奖。^(1)

![dpj2 2101](img/dpj2_2101.png)

###### 图 21-1. 本章的目标菜单栏

在接下来的部分，我将向您展示如何使用 D3 构建菜单栏，以及如何使用 JavaScript 回调来响应用户驱动的变化。

# 使用 D3 创建 HTML 元素

许多人认为 D3 是创建由线条和圆形等图形原语组成的 SVG 可视化的专用工具。虽然 D3 在这方面非常出色（是最好的），但它同样擅长创建传统的 HTML 元素，如表格或选择框。对于像分层菜单这样复杂、数据驱动的 HTML 复合体，D3 的嵌套数据连接是创建 DOM 元素和处理用户选择的回调的理想方式。

我们在第 20 章中看到，从选定的数据集创建`table`行或用获奖者数据填充传记框的细节是多么容易。在本章中，我们将展示如何根据变化的数据集用选项填充选择器，以及如何将回调函数附加到用户界面元素（如选择器和单选框）。

### 提示



如果你有稳定的 HTML 元素（例如，一个选项不依赖于变化数据的下拉选择框），最好将它们直接写在 HTML 中，然后使用 D3 来附加任何你需要处理用户输入的回调函数。与 CSS 样式一样，你应该尽可能使用原生 HTML 来完成。这能使代码库更整洁，也更容易被其他开发者和非开发者理解。在本章中，我稍微放宽了这个规则来演示如何创建 HTML 元素，但这基本上仍然是最佳实践。

# 构建菜单栏

正如在“HTML 骨架”中讨论的，我们的诺贝尔奖可视化是建立在 HTML `<div>`占位符之上的，并用 JavaScript 和 D3 来充实内容。如示例 21-1 所示，我们的菜单栏建立在`nobel-menu` `<div>`上，位于主图表容器上方，由三个选择过滤器（按获奖者类别、性别和国家）以及几个用于选择国家获奖指标（绝对数量或人均数量）的单选按钮组成。

##### 示例 21-1\. 菜单栏的 HTML 骨架

```
<!-- ... -->
<body>
<!-- ... -->
  <!-- 我们的可视化组件的占位符 -->
    <div id="nbviz">
      <!-- 菜单栏开始 -->
      <div id="nobel-menu">
        <div id="cat-select">
          类别
          <select></select>
        </div>
        <div id="gender-select">
          性别
          <select>
            <option value="All">全部</option>
            <option value="female">女性</option>
            <option value="male">男性</option>
          </select>
        </div>
        <div id="country-select">
          国家
          <select></select>
        </div>
        <div id='metric-radio'>
          获奖者数量：&nbsp;
          <form>
            <label>绝对数量
              <input type="radio" name="mode" value="0" checked>
            </label>
            <label>人均数量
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

现在，我们将依次添加 UI 元素，从选择过滤器开始。

## 构建类别选择器

为了构建类别选择器，我们需要一个选项字符串列表。让我们使用在*nbviz_core.js*中定义的`CATEGORIES`列表来创建这个列表：

```
import nbviz from './nbviz_core.mjs'

let catList = [nbviz.ALL_CATS].concat(nbviz.CATEGORIES) 
```

![1](img/#ch21.xhtml_co_the_menu_bar_CO1-1)

通过连接列表`['All Categories']`和列表`['Chemistry', 'Economics', …​ ]`，创建类别选择器的列表`['All Categories', 'Chemistry', 'Economics', …​ ]`。

现在，我们将使用这个类别列表来生成`option`标签。首先，我们使用 D3 来获取`#cat-select`选择标签：

```
//...
    let catSelect = d3.select('#cat-select select');
```

有了`catSelect`，让我们使用标准的 D3 数据绑定，将我们的`catList`类别列表转换为 HTML `option`标签：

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

现在我们有了选择器，可以使用 D3 的`on`方法来附加一个事件处理回调函数，该函数在选择器更改时触发：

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

我们调用在*nbviz_core.js*中定义的`filterByCategory`方法，来筛选我们数据集中所选类别的奖项。

![3](img/#ch21.xhtml_co_the_menu_bar_CO3-3)

`onDataChange`触发可视化组件的更新方法，这些方法将根据我们新筛选的数据集进行更改。

图 21-2 是我们选择回调的示意图。选择物理学将调用附加到我们选择器 change 事件的匿名回调函数。此函数启动诺贝尔奖可视化视觉元素的更新。

![dpj2 2102](img/dpj2_2102.png)

###### 图 21-2\. 类别选择回调

在类别选择器的回调中，我们首先调用`filterByCategory`方法^(2)来仅选择物理学获奖者，然后调用`onDataChange`方法来触发所有可视化组件的更新。在适用的情况下，这些组件将反映更改后的数据。例如，地图上的分布圆形指示器将调整大小，对于没有诺贝尔物理学获奖者的国家，这些指示器将消失。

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

我们现在需要做的是选择性别`select`标签，并添加一个回调函数来处理用户选择。我们可以使用 D3 的`on`方法轻松实现这一点：

```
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

不带参数调用性别维度的 filter 方法会将其重置为允许所有性别。

首先，我们选择选择器的选项值。然后，我们使用这个值来筛选当前数据集。最后，我们调用`onDataChange`来触发由新数据集引起的诺贝尔奖可视化视觉组件的任何更改。

为了放置性别`select`标签，我们使用了一点 CSS，给它一个 20 像素的左边距：

```
#gender-select{margin-left:20px;}
```

## 添加国家选择器

添加国家选择器比添加类别和性别选择器稍微复杂一些。诺贝尔奖按国家的分布有一个长尾（见图 17-1），许多国家只有一两个奖项。我们可以将所有这些都包含在我们的选择器中，但这会使它变得相当长且笨重。一个更好的方法是为单次和两次获奖的国家添加分组，保持选择选项的数量可控，并为图表增添一点叙事性，即小型获奖者随时间的分布，这可能说明诺贝尔奖分配趋势的变化。^(3)



为了添加我们的单国和双国获奖者分组，我们需要使用交叉过滤的国家维度来获取各国的分组大小。这意味着需要在诺贝尔奖数据集加载完成后创建国家选择器。为此，我们将其放入一个`nbviz.initUI`方法中，该方法在我们的主脚本`nbviz_main.js`中交叉过滤维度创建后被调用（参见"使用交叉过滤器筛选数据"）。

以下代码创建了一个选择列表。拥有三个或更多获奖者的国家会在“所有获奖者”选项下方获得自己的选择项。单国和双国获奖者被添加到各自的列表中，如果用户从选择器的选项中选择“单国获奖国家”或“双国获奖国家”，这些列表将用于筛选数据集。

```javascript
export let initMenu = function() {
    let ALL_WINNERS = 'All Winners';
    let SINGLE_WINNERS = 'Single Winning Countries';
    let DOUBLE_WINNERS = 'Double Winning Countries';

    let nats = nbviz.countrySelectGroups = nbviz.countryDim
        .group().all() 
        .sort(function(a, b) {
            return b.value - a.value; // descending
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

排序后的分组数组，形式为（`{key:"United States", value:336}, …​`），其中`value`是该国家的获奖者数量。

![2](img/#ch21.xhtml_co_the_menu_bar_CO5-2)

一个包含列表的对象，用于存储单国和双国获奖者。

![3](img/#ch21.xhtml_co_the_menu_bar_CO5-3)

拥有超过两个获奖者的国家在`selectData`列表中获得自己的位置。

![4](img/#ch21.xhtml_co_the_menu_bar_CO5-4)

单国和双国获奖国家根据其分组大小（`value`）为 1 或 2，被添加到各自的列表中。

现在我们有了包含相应`fewWinners`数组的`selectData`列表，可以使用它来创建国家选择器的选项。我们首先使用 D3 获取国家选择器的`select`标签，然后使用标准数据绑定为其添加选项：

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

###### 图 21-3. 按国家筛选奖项的选择器

现在我们需要一个回调函数，当选择一个选项时触发，按国家筛选我们的主数据集。以下代码展示了如何实现。首先，我们获取选择器的`value`属性（1），这是一个国家或`ALL_WINNERS`、`DOUBLE_WINNERS`或`SINGLE_WINNERS`之一。然后我们构建一个国家列表，发送给我们的国家筛选方法`nbviz.filterByCountries`（在`nbviz_core.js`中定义）：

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

这些条件语句根据`country`字符串创建一个`countries`数组。这个数组可以是空的、单值的，或者包含`fewWinners`数组之一。

![2](img/#ch21.xhtml_co_the_menu_bar_CO6-2)

调用`filterByCountries`使用国家数组筛选我们的诺贝尔奖获得者主数据集。

![3](img/#ch21.xhtml_co_the_menu_bar_CO6-3)

触发对所有诺贝尔奖可视化元素的更新。

`filterByCountries`函数如示例 21-2 所示。空的`countryNames`参数会重置筛选器；否则，我们筛选国家维度`countryDim`，保留所有在`countryNames`列表中的国家 ![1](img/1.png)。

##### 示例 21-2. 按国家筛选函数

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

如果`countryNames`数组为空（用户选择了“所有国家”），则重置筛选器。

![2](img/#ch21.xhtml_co_the_menu_bar_CO7-2)

这里，我们在`crossfilter`国家维度上创建一个筛选函数，如果一个国家在`countryNames`列表中（包含单个国家或所有单国/双国获奖者），则返回`true`。

![3](img/#ch21.xhtml_co_the_menu_bar_CO7-3)

记录任何单独选中的国家，以便——例如——在地图和条形图中突出显示它。

现在我们已经为类别、性别和国家维度构建了筛选选择器，我们只需要添加回调函数来处理获奖指标单选按钮的变化。

## 连接指标单选按钮

指标单选按钮已经在 HTML 中构建完成，包含一个带有`radio`输入的表单：

```html
 <div id='metric-radio'>
          Number of Winners:&nbsp; 
          <form>
            <label>absolute
              <input
               type="radio" name="mode" value="0" checked> 
            </label>
            <label>per-capita
              <input type="radio" name="mode" value="1">
            </label>
          </form>
        </div>
```

![1](img/#ch21.xhtml_co_the_menu_bar_CO8-1)

`&nbsp;`用于在表单和其标签之间创建一个不间断空格。

![2](img/#ch21.xhtml_co_the_menu_bar_CO8-2)

类型为`radio`且共享相同名称（本例中为`mode`）的输入被分组在一起，激活一个会停用所有其他输入。它们通过值（本例中为`0`和`1`）来区分。这里我们使用`checked`属性初始激活值`0`。

有了单选按钮表单，我们只需要选择所有输入并添加一个回调函数来处理任何触发变化的按钮点击：

```javascript
d3.selectAll('#metric-radio input').on('change', function() {
        var val = d3.select(this).property('value');
        nbviz.valuePerCapita = parseInt(val); 
        nbviz.onDataChange();
    });
```

![1](img/#ch21.xhtml_co_the_menu_bar_CO9-1)

在调用`onDataChange`并触发可视化元素重绘之前，更新`valuePerCapita`的值。

我们使用`valuePerCapita`整数来存储按钮的当前状态。当用户选择一个单选框时，这个值会改变，并通过`onDataChange`触发使用新指标的重绘。

我们现在拥有了诺贝尔奖可视化的菜单栏元素，允许用户细化显示的数据集，并深入到他们最感兴趣的子集。

# 总结



在本章中，我们学习了如何为诺贝尔奖可视化添加选择器和单选按钮元素。还有许多其他用户界面 HTML 标签，例如按钮组、复选框组、时间选择器和普通按钮。^(4) 但实现这些控制器所涉及的模式与本章所示相同。我们使用数据列表来追加和插入 DOM 元素，在适当的地方设置属性，并将回调函数绑定到任何更改事件。这是一种非常强大的方法，与 D3（和 JS）的惯用法（如方法链和匿名函数）配合得非常好。它将很快成为你 D3 工作流程中非常自然的一部分。

^(1) 值得注意的是，玛丽·居里和她的女儿伊雷娜·约里奥-居里共同拥有这一殊荣。

^(2) 在 `nbviz_core.js` 脚本中定义。

^(3) 它确实表明，在个人获奖者中，诺贝尔和平奖占主导地位，其次是文学奖。

^(4) HTML5 中也有原生滑块，以前则依赖 jQuery 插件。

# 第 22 章 结论

尽管本书有一个指导性的叙事线索——将一些基本的维基百科 HTML 页面转变为现代的、交互式的 JavaScript 网络可视化——但它旨在根据需要随时查阅。各个部分是自包含的，允许数据集以其不同阶段的形式存在，并且可以独立使用。在继续讨论未来可视化工作的几个想法之前，让我们简要回顾一下所涵盖的内容。

# 回顾

本书分为五个部分。第一部分介绍了基本的 Python 和 JavaScript 数据可视化工具包，而接下来的四个部分展示了如何检索原始数据、清理数据、探索数据，并最终将其转化为现代的网络可视化。这个提炼和转化的过程以一个数据可视化挑战为骨干：获取一个相当基础的维基百科诺贝尔奖列表，并将其中包含的数据集转化为更具吸引力和信息量的内容。现在让我们总结一下每个部分的关键要点。

## 第一部分：基础工具包

我们的基础工具包包括：

*   Python 和 JavaScript 之间的语言学习桥梁。这旨在平滑两种语言之间的过渡，突出它们的许多相似之处，并为现代数据可视化的双语过程奠定基础。Python 和 JavaScript 甚至有更多的共同点，使得在它们之间切换的压力大大减小。

*   能够轻松地从关键数据格式（例如 JSON 和 CSV）和数据库（SQL 和 NoSQL）读取和写入数据，是 Python 的一大优势。我们看到了在 Python 中传递数据是多么容易，可以随时转换格式和更改数据库。这种数据的流畅流动是任何数据可视化工具链的主要润滑剂。

*   我们涵盖了开始制作现代、交互式、基于浏览器的数据可视化所需的基本网络开发（webdev）技能。通过专注于[单页应用](https://oreil.ly/v0vDP)的概念，而不是构建整个网站，我们最小化了传统的网络开发，并将重点放在用 JavaScript 编程你的可视化创作上。对可缩放矢量图形（SVG）的介绍——D3 可视化的主要构建块——为在第五部分创建我们的诺贝尔奖可视化奠定了基础。

## 第二部分：获取你的数据

在本书的这一部分，我们探讨了如何使用 Python 从网络获取数据，假设数据可视化者没有获得一个干净、整洁的数据文件：

*   如果你很幸运，一个干净的文件以易于使用的数据格式（即 JSON 或 CSV）存在于一个开放的 URL 上，只需一个简单的 HTTP 请求即可获取。或者，你的数据集可能有一个专用的 Web API，幸运的话是一个 RESTful API。作为一个例子，我们研究了使用 Twitter API（通过 Python 的 Tweepy 库）。我们还看到了如何使用 Google 电子表格，这是数据可视化中广泛使用的数据共享资源。

*   当感兴趣的数据以人类可读的形式存在于网络上时，情况会变得更复杂，通常存在于 HTML 表格、列表或分层内容块中。在这种情况下，你不得不求助于*网络抓取*，获取原始 HTML 内容，然后使用解析器使其嵌入的内容可用。我们看到了如何使用 Python 轻量级的 Beautiful Soup 抓取库，以及功能更强大、更重量级的 Scrapy——Python 抓取领域中最耀眼的明星。

## 第三部分：使用 pandas 清理和探索数据

在这一部分，我们将 pandas——Python 强大的程序化电子表格——这把“大炮”对准了清理和探索数据集的问题。我们首先看到 pandas 是 Python NumPy 生态系统的一部分，它利用了非常快速、强大的底层数组处理库的力量，但使其易于访问。重点是使用 pandas 来清理和探索我们的诺贝尔奖数据集：

*   大多数数据，即使是来自官方 Web API 的数据，都是“脏”的。使其干净可用将占用你作为数据可视化者比预期多得多的时间。以诺贝尔奖数据集为例，我们逐步清理它，寻找可疑的日期、异常的数据类型、缺失的字段，以及所有在开始探索并将数据转化为可视化之前需要清理的常见污垢。

*   手头有了我们（尽可能）清理干净的诺贝尔奖数据集，我们看到了使用 pandas 和 Matplotlib 交互式地探索数据是多么容易，可以轻松创建内联图表，以各种方式切片数据，总体上感受数据，同时寻找那些你想通过可视化传达的有趣“ nuggets”。

## 第四部分：交付数据

在这一部分，我们看到了使用 Flask 创建一个最小的数据 API 是多么容易，可以将数据静态和动态地交付到网络浏览器。

首先，我们看到了如何使用 Flask 提供静态文件，然后如何构建你自己的基本数据 API，从本地数据库提供数据。Flask 的极简主义允许你在 Python 数据处理的成果和它们最终在浏览器上的可视化之间创建一个非常薄的数据服务层。开源软件的美妙之处在于，你通常可以找到健壮、易于使用的库，它们比你自己能做的更好地解决问题。在本部分的第二章中，我们看到了使用一流的 Python（Flask）库来构建一个健壮、灵活的 RESTful API 是多么容易，准备好在线提供你的数据。我们还介绍了使用 Heroku（Python 爱好者们的最爱）轻松在线部署这个数据服务器。

## 第五部分：使用 D3 和 Plotly 可视化你的数据

在本部分的第一章中，我们看到了如何将你通过 pandas 驱动的探索成果（以图表或地图的形式）放到它们应该在的网络上。Matplotlib 可以生成出版物标准的静态图表，而 Plotly 则带来了用户控件和动态图表。我们看到了如何直接从 Jupyter 笔记本中获取一个 Plotly 图表并将其放入网页中。

我认为可以公平地说，挑战 D3 是本书中最具雄心的部分，但我决心展示如何构建一个多元素可视化，比如你最终可能受雇制作的那种。D3 的乐趣之一是[大量的示例](https://oreil.ly/nYKx8)可以轻松在线找到，但其中大多数只演示单一技术，很少展示如何协调多个可视化元素。在这些 D3 章节中，我们看到了当用户筛选诺贝尔奖数据集或更改获奖指标（绝对值或人均值）时，如何同步更新时间线（包含所有诺贝尔奖）、地图、条形图和列表。



掌握这些章节中展示的核心主题，应该能让你放开想象力，通过实践来学习。我建议选择一些你关心的数据，并围绕它设计一个 D3 作品。

# 未来进展

如前所述，Python 和 JavaScript 的数据处理与可视化生态系统目前异常活跃，并且建立在非常坚实的基础之上。

虽然在第二部分和第 9 章中学习的获取和清理数据集的工作会逐步改进，随着你的技能（例如，你的 pandas 功力）提升而变得容易得多，但 Python 正毫不吝啬地推出新的、强大的数据处理工具。Python 维基上有一个[相当全面的列表](https://oreil.ly/ODNE1)。以下是一些你可能想用来创建一些可视化作品的想法。

## 可视化社交媒体网络

社交媒体的出现提供了大量有趣的数据，通常可以通过网络 API 获取，或者非常容易抓取。还有一些策划好的社交媒体数据集，例如[斯坦福大型网络数据集集合](https://oreil.ly/2E02E)或[UCIrvine 集合](https://oreil.ly/x09oi)。这些数据集可以为网络可视化这一日益流行的领域的探索提供一个简单的测试平台。

用于网络分析的两个最受欢迎的 Python 库是[graph-tool](https://graph-tool.skewed.de)和[NetworkX](https://networkx.org)。虽然`graph-tool`经过了更重度的优化，但`NetworkX`可以说更用户友好。这两个库都生成通用的[GraphML](http://graphml.graphdrawing.org)和[GML](https://oreil.ly/18AUU)格式的图。D3 无法直接读取 GML 文件，但将其转换为它能读取的 JSON 格式相当容易。你会在这个[博客文章](https://oreil.ly/thuBE)中找到一个很好的例子，[GitHub](https://oreil.ly/3IHVR)上有配套代码。请注意，在 D3 版本 4 中，`forceSimulation` API 发生了变化。你可以在[Pluralsight](https://oreil.ly/DZxAz)上找到对这个新 API 的温和介绍，它使用一个`forceSimulation`对象来跟踪事物。

## 机器学习可视化

机器学习目前非常流行，Python 提供了一套出色的工具，让你可以开始使用从监督到无监督、从基础回归算法（如线性或逻辑回归）到更深奥、前沿的东西（如随机森林等集成算法家族）的大量算法来分析和挖掘你的数据。请参阅这篇[精彩导览](https://oreil.ly/IR8LZ)，了解不同类型的算法。

Python 机器学习工具中的佼佼者是[scikit-learn](https://oreil.ly/gjAKs)，它是 NumPy 生态系统的一部分，也建立在 SciPy 和 Matplotlib 之上。`scikit-learn`为高效的数据挖掘和数据分析提供了惊人的资源。几年前需要数天或数周才能构建的算法，现在只需一次导入即可获得，设计精良、易于使用，并且能在几行代码内获得有用的结果。

像`scikit-learn`这样的工具使你能够发现数据中深层次的关联（如果存在的话）。R2D3 上有一个[很好的演示](https://oreil.ly/Q0GVd)，它既介绍了一些机器学习技术，又使用 D3 来可视化过程和结果。这是掌握 D3 所提供的创作自由的一个绝佳例子，也是优秀的网络数据可视化如何突破界限、创造出新颖的可视化作品的例子——这些作品以一种以前不可能的方式吸引着人们，当然，也对所有人开放。

在 IPython GitHub 仓库中有一个[很棒的集合](https://oreil.ly/wZ1bJ)，包含用于统计、机器学习和数据科学的 IPython（Jupyter）笔记本。其中许多展示了可视化技术，可以在你自己的作品中加以调整和扩展。

# 最终思考

上一节的建议只是你可能运用新掌握的 Python 和 JavaScript 数据可视化技能的冰山一角。希望这本书为你奠定了坚实的基础，让你能够在此之上构建网络数据可视化工作，无论是为了现在该领域正在开放的众多职位，还是仅仅为了满足个人兴趣。能够利用 Python 强大的数据处理和通用能力，结合 JavaScript（尤其是 D3）日益强大和成熟的可视化库，这代表了我所知的最丰富的数据可视化技术栈。这个领域的技能已经非常值钱，但变化的速度和受关注的规模正在快速增长。我希望你能像我一样，对这个令人兴奋且新兴的领域感到满足。

# 附录 A. D3 的 enter/exit 模式

如“用数据更新 DOM”所示，D3 现在有一个更用户友好的`join`方法，取代了旧的基于`enter`、`exit`和`remove`方法的数据连接实现。`join`方法是 D3 的一个伟大补充，但网上有成千上万的例子使用旧的数据连接模式。为了使用/转换这些例子，了解一点 D3 连接数据时底层发生的事情会很有帮助。

为了演示 D3 的数据连接，让我们深入探究 D3 连接数据时的底层机制。让我们从一个没有条形的图表开始，SVG 画布和图表组已经就位：

```
...
    <div id="nobel-bar">
      <svg width="600" height="400">
        <g class="chart" transform="translate(40, 20)"></g>
      </svg>
    </div>
...
```

为了用 D3 连接数据，我们首先需要一些格式正确的数据。通常这将是一个对象数组，就像我们条形图的`nobelData`：

```
var nobelData = [
    {key:'United States', value:336},
    {key:'United Kingdom', value:98},
    {key:'Germany', value:79},
    ...
]
```

D3 的数据连接分两个阶段进行。首先，我们使用`data`方法添加要连接的数据，然后使用`join`方法执行连接。

要将我们的诺贝尔数据添加到一组条形中，我们执行以下操作。首先，我们选择一个条形的容器，在本例中是我们的 SVG 中类为`chart`的组。

然后我们定义容器，在本例中是一个类为`bar`的 CSS 选择器：

```
var svg = d3.select('#nobel-bar .chart');

var bars =  svg.selectAll('.bar')
              .data(nobelData);
```

现在我们遇到了 D3 的`data`方法中一个稍微反直觉的方面。我们的第一个`select`返回了`nobel-bar` SVG 画布中的`chart`组，但第二个`selectAll`返回了所有类为`bars`的元素，而目前一个都没有。如果没有条形，我们到底在将数据绑定到什么？答案是，在幕后，D3 正在记账，`data`返回的`bars`对象知道哪些 DOM 元素已经绑定到了`nobelData`，同样关键的是，哪些还没有绑定。我们现在将看到如何利用这个事实，使用基本的`enter`方法。

# enter 方法

D3 的[`enter`方法](https://oreil.ly/veBF9)（及其兄弟方法`exit`）既是 D3 卓越能力和表现力的基础，也是许多困惑的根源。尽管如前所述，较新的`join`方法简化了事情，但如果你想让你的 D3 技能真正成长，掌握`enter`是值得的。让我们现在介绍它，用一个非常简单且缓慢的演示。

我们将从一个经典简单的演示开始，为诺贝尔奖数据的每个成员添加一个条形矩形。我们将使用前六个诺贝尔奖获奖国家作为我们的绑定数据：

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

有了我们的数据集，让我们首先使用 D3 获取图表组，将其保存到一个`svg`变量中。我们将用它来选择所有类为`bar`的元素（目前一个都没有）：



```
var svg = d3.select('#nobel-bar .chart');

var bars = svg.selectAll('.bar')
    .data(nobelData);
```

尽管此时 `bars` 选择集是空的，但 D3 在后台已经记录了我们刚刚绑定到它的数据。此时，我们可以利用这一点以及 `enter` 方法，用我们的数据创建一些条形。对 `bars` 选择集调用 `enter` 会返回一个子选择集，包含所有未绑定到条形的数据（本例中是 `nobelData`）。由于原始选择集中没有条形（我们的图表是空的），所有数据都未绑定，因此 `enter` 返回一个大小为六的 enter 选择集（本质上是所有未绑定数据的占位符节点）：

```
bars = bars.enter(); # 返回六个占位符节点
```

我们可以使用 `bars` 中的占位符节点来创建一些 DOM 元素——在我们的例子中，就是一些条形。我们不会费心去尝试将它们正确地放置（按照惯例，y 轴从屏幕顶部向下延伸），但我们将使用数据值和索引来设置条形的位置和高度：

```
bars.append('rect')
    .classed('bar', true)
    .attr('width', 10)
    .attr('height', function(d){return d.value;}) 
    .attr('x', function(d, i) { return i * 12; });
```

![1](img/#app01.xhtml_co_d3__8217_s_enter_exit_pattern_CO1-1)

如果你向 D3 的设置器方法（`attr`、`style` 等）提供一个回调函数，那么提供的第一个和第二个参数分别是单个数据对象的值（例如，`d == {key: 'United States', value: 200}`）及其索引（`i`）。

使用回调函数设置条形的高度和 x 位置（允许 2 px 的内边距），并对我们的六个节点选择集调用 `append`，会产生 图 A-1。

![dpj2 aa01](img/dpj2_aa01.png)

###### 图 A-1. 使用 D3 的 `enter` 方法生成一些条形

我通常建议你使用 Chrome（或等效浏览器）的 Elements 选项卡来检查 D3 生成的 HTML。使用 Elements 检查我们的迷你条形图会显示 图 A-2。

![dpj2 aa02](img/dpj2_aa02.png)

###### 图 A-2. 使用 Elements 选项卡查看 `enter` 和 `append` 生成的 HTML

那么，我们已经看到了对空选择集调用 `enter` 时会发生什么。但是，如果我们已经有一些条形，比如在一个交互式图表中，用户驱动的数据集会发生变化，那么会发生什么呢？

让我们在初始 HTML 中添加几个 `bar` 类的矩形：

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

如果我们现在执行与之前相同的数据绑定和 enter 操作，当对我们的选择集调用 `data` 时，两个占位符矩形会绑定到 `nobelData` 数组的前两个成员（即 `[{key: 'United States', value: 200}, {key: 'United Kingdom', value:80}]`）。这意味着 `enter`（它只返回未绑定的数据占位符）现在只返回四个占位符，与 `nobelData` 数组的最后四个元素相关联：

```
var svg = d3.select('#nobel-bar .chart');

var bars = svg.selectAll('.bar')
    .data(nobelData);

bars = bars.enter(); # 返回四个占位符节点
```

如果我们现在像之前一样对 enter 的 `bars` 调用 `append`，我们会得到 图 A-3 所示的结果，显示最后四个条形被渲染出来（注意它们保留了用于设置其 x 位置的索引 `i`）。

![dpj2 aa03](img/dpj2_aa03.png)

###### 图 A-3. 对现有条形调用 `enter` 和 `append`

图 A-4 显示了为最后四个条形生成的 HTML。正如我们将看到的，前两个元素的数据现在绑定到了我们添加到初始条形组中的两个虚拟节点上。我们只是还没有使用它来调整这些矩形的属性。用新数据更新旧条形是我们即将看到的更新模式的关键要素之一。

![dpj2 aa04](img/dpj2_aa04.png)

###### 图 A-4. 使用 Elements 选项卡查看对部分选择集调用 `enter` 和 `append` 生成的 HTML

需要强调的是，掌握 `enter` 和 `exit`（以及 `remove`）对于在 D3 中取得健康进展至关重要。尝试一下，检查你生成的 HTML，输入一些数据，通常弄得有点乱，学习其来龙去脉。在进入 D3 的核心——更新模式之前，让我们先看看如何访问绑定的数据。

# 访问绑定的数据

查看 DOM 中发生情况的一个好方法是使用浏览器的 HTML 检查器和控制台来跟踪 D3 的更改。在 图 A-1 中，我们使用 Chrome 控制台查看代表 图 A-3 中第一个条形的 `rect` 元素，分别在数据绑定之前和使用 `data` 方法将 `nobelData` 绑定到条形之后。如你所见，D3 向 `rect` 元素添加了一个 `__data__` 对象来存储其绑定的数据——在本例中，是 `nobelData` 列表的第一个成员。`__data__` 对象被 D3 的内部簿记使用，从根本上说，其中的数据可用于提供给更新方法（如 `attr`）的函数。

让我们看一个使用元素 `__data__` 对象中的数据来设置其 `name` 属性的小例子。`name` 属性对于进行特定的 D3 选择很有用。例如，如果用户选择了一个特定的国家，我们现在可以使用 D3 获取其所有命名组件，并在需要时调整它们的样式。我们将使用 图 A-5 中带有绑定数据的条形，并使用其绑定数据的 `key` 属性来设置名称：

```
let bar = d3.select('#nobel-bar .bar');

bar.attr('name', function(d, i){ 

    let sane_key = d.key.replace(/ /g, '_'); 

    console.log('__data__ is: ' + JSON.stringify(d)
    + ', index is ' + i)

    return 'bar__' + sane_key; 
    });
// 控制台输出：
// __data__ is: {"key":"United States","value":336}, index is 0
```

![1](img/#app01.xhtml_co_d3__8217_s_enter_exit_pattern_CO2-1)

所有 D3 设置器方法都可以接受一个函数作为其第二个参数。此函数接收绑定到所选元素的数据（`d`）及其在数据数组中的位置（`i`）。

![2](img/#app01.xhtml_co_d3__8217_s_enter_exit_pattern_CO2-2)

我们使用正则表达式（regex）将键中的所有空格替换为下划线（例如，United States → United_States）。

![3](img/#app01.xhtml_co_d3__8217_s_enter_exit_pattern_CO2-3)

这将把条形的 `name` 属性设置为 `'bar__United_States'`。

图 17-3 中列出的所有设置器方法（`attr`、`style`、`text` 等）都可以接受一个函数作为第二个参数，该函数将接收绑定到元素的数据和元素的数组索引。此函数的返回值用于设置属性的值。正如我们将看到的，交互式可视化对可视化数据集的更改将在我们绑定新数据并使用这些函数式设置器相应地调整属性、样式和属性时反映出来。

![dpj2 aa05](img/dpj2_aa05.png)

###### 图 A-5. 使用 Chrome 控制台显示使用 D3 的 `data` 方法进行数据绑定后添加的 `__data__` 对象

# 索引

### A

*   自适应重采样（在投影中），投影

*   诺贝尔奖获得者的年龄和预期寿命，使用 pandas 探索，获奖者的年龄和预期寿命-诺贝尔奖得主的分布

    *   获奖时的年龄，获奖时的年龄

    *   随时间增长的预期寿命，随时间增长的预期寿命
```




### A

*   获奖者的预期寿命，获奖者的预期寿命-预期寿命随时间增长

*   AJAX 调用，传递数据文件

*   JavaScript 导入中的别名，JavaScript 模块

*   Anaconda，Python

    *   安装免费版本，Anaconda

    *   Requests 库，使用 Requests 库获取网络数据

*   数据可视化中的动画过渡，显示各国获奖者数量的条形图

*   匿名函数（JavaScript），函数式数组方法与列表推导式

*   `append` 方法（D3），添加 DOM 元素，构建类别选择器，enter 方法

    *   在现有条形上调用，enter 方法

*   `apply` 方法（JavaScript），类与原型

*   弧线（SVG 中），路径

*   弧线（TopoJSON），TopoJSON

*   算术运算符，与 NumPy 数组一起使用，一些基本操作

*   `arrange` 方法（NumPy），创建数组

*   数组

    *   JavaScript 中的函数式数组方法，函数式数组方法与列表推导式

    *   JavaScript

        *   `Array` 对象，嵌套数据

        *   原生函数式迭代器方法，迭代：for 循环与函数式替代方案

    *   NumPy，NumPy 简介-一些基本操作

        *   算术运算，NumPy 数组

        *   基本操作，一些基本操作-一些基本操作

        *   创建，创建数组

        *   创建数组函数，创建数组函数

        *   索引与切片，数组索引与切片

        *   方法，一些基本操作

        *   维度、形状和数值类型，NumPy 数组

        *   重塑一维数组，NumPy 数组

    *   JavaScript 中的对象数组，数据容器：字典、对象、列表、数组

    *   DataFrame 中的 Python 数组切片，选择多行

    *   记录数组，将 JSON DataFrame 存储为，JSON

*   `array_equal` 方法（NumPy），数组索引与切片

*   箭头函数（JavaScript），更新地图

*   `as` 关键字（Python），导入模块，包括脚本

*   `astype` 方法，NumPy 数组

*   属性（SVG 元素），应用 CSS 样式

*   平均值，计算 NumPy 数组的移动平均值，计算移动平均值

*   坐标轴

    *   在 Matplotlib 图形中添加，坐标轴与子图

    *   在 D3 图表中，坐标轴与标签-坐标轴与标签

    *   单个诺贝尔奖的 D3 可视化，坐标轴

    *   在 Matplotlib 条形图中，条形图

### B

*   Matplotlib 绘图的后端引擎，点，而非像素

*   条形图

    *   使用 D3 构建，介绍 D3——条形图的故事

        *   （另见 D3 库）

    *   Matplotlib，条形图-散点图

        *   分组条形图，条形图

        *   水平条形图，条形图

        *   堆叠条形图，条形图

    *   显示各国诺贝尔奖获得者数量，显示各国获奖者数量的条形图

    *   堆叠，历史趋势

*   Beautiful Soup（网络抓取工具），Beautiful Soup 与 lxml

    *   获取汤对象，获取汤对象

    *   从解析后的汤中选择标签，选择标签-抓取获奖者国籍

*   SVG path 元素提供的贝塞尔曲线，路径

*   二进制 JSON（参见 BSON）

*   `bind` 方法（JavaScript），类与原型

*   数据分箱，奖项分布的历史趋势

*   数据箱，获奖时的年龄

*   个人简介框

    *   为单个诺贝尔奖获得者的 D3 可视化构建，构建个人简介框-更新获奖者列表

    *   带图片的迷你个人简介框，带图片的迷你个人简介框

*   Black Python 代码格式化工具，风格指南、PEP 8 与 use strict

*   块级元素，标记内容

*   布尔表达式

    *   为布尔掩码构建，选择多行

    *   在 Python 中用于查询 MongoDB，MongoDB

*   布尔掩码，选择多行，删除行

    *   使用布尔掩码过滤 DataFrame 中的行，删除重复项

*   布尔运算符

    *   在 Python 与 JavaScript 中的使用，布尔值

    *   与 NumPy 数组一起使用，一些基本操作

*   Bootstrap 库（CSS），选择视觉元素

*   `borders` 对象，路径

*   箱线图，获奖时的年龄

*   BSON（二进制 JSON），MongoDB

*   构建可视化，构建可视化-总结

    *   HTML 骨架，HTML 骨架-HTML 骨架

    *   JavaScript

        *   基本数据流，基本数据流

        *   核心代码，核心代码-初始化诺贝尔奖可视化

        *   使用 Crossfilter 过滤数据，使用 Crossfilter 过滤数据-创建过滤器

        *   导入脚本，导入脚本

        *   初始化可视化，初始化诺贝尔奖可视化

        *   使用导入的模块化 JavaScript，使用导入的模块化 JS

        *   可视化应用准备就绪，准备就绪

    *   准备工作




### C

*   缓存

    *   缓存正在抓取的网页，缓存网页

    *   使用 Scrapy 进行网页缓存，缓存页面

*   `call` 方法 (JavaScript)，类与原型

*   调用上下文，引用（参见 `this` 关键字）

*   变量名中的驼峰命名法，驼峰命名法与下划线，GeoJSON

*   `canvas` 元素

    *   2D 和 3D 图形上下文，用内容填充占位符

    *   图形上下文与更复杂的图形，用内容填充占位符

    *   其中的 SVG 图形，用内容填充占位符

    *   WebGL 上下文，标记内容

*   层叠样式表（参见 CSS）

*   数据分类与测量，数据分类与测量

*   类别选择器（D3 可视化的菜单栏），构建类别选择器

*   CDN（内容分发网络），JavaScript，导入脚本

*   `center` 方法 (D3 投影)，投影

*   质心，添加值指示器

*   链式操作，在 pandas 中不推荐使用，移除重复项

*   Chrome

    *   访问控制台，JavaScript

    *   开发工具，带开发工具的浏览器

    *   下载，JavaScript

    *   Web 开发者工具包，工具准备

*   Chrome DevTools，Chrome DevTools-其他工具

    *   元素标签页，元素标签页

    *   获取 HTML 元素的 xpath，使用 Xpath 定位 HTML

    *   其他工具，其他工具

    *   源代码标签页，源代码标签页

    *   使用元素标签页检查抓取目标，确定目标

*   圆形，在 SVG 中创建，圆形

*   类，与原型的比较，类与原型-实践中的差异

*   数据清洗，关于脏数据的清理

    *   （另请参见 pandas）

*   `clean_data` 函数，完整版本，完整的 clean_data 函数

*   闭包

    *   在 JavaScript 中，JavaScript 闭包与模块模式

    *   在 Python 中，JavaScript 闭包与模块模式

*   本书中的代码示例，使用代码示例

*   文本编辑器中的代码检查工具，文本编辑利器

*   集合 (Python)，集合

*   颜色映射 (Matplotlib)，散点图

*   列

    *   在 pandas 中为诺贝尔奖得主数据集添加 `born_in` 列，添加 born_in 列

    *   DataFrame，行与列

    *   Excel 工作表，解析为 DataFrame，Excel 文件

    *   pandas 索引，索引与 pandas 数据选择

*   命令提示符，终端或命令提示符

*   命令行 shell (Scrapy)，使用 Scrapy Shell 测试 Xpath

*   注释

    *   HTML 网页中的注释标签形式，HTML 骨架

    *   Python 与 JavaScript 之间的语法差异，注释与文档字符串

*   提交 (数据库)，使用会话添加实例

*   `concat` 方法 (pandas)，查找重复项

*   `conda` 命令

    *   与 `pip` 安装程序和 `virtualenv` 命令结合使用，虚拟环境

    *   创建和使用虚拟环境，虚拟环境

*   Conda 命令行界面 (Anaconda)，Anaconda

*   条件语句，Python 与 JavaScript 中的差异，条件语句：if, else, elif, switch

*   控制台（基于浏览器），JavaScript

*   `const` 关键字 (JavaScript)，核心代码

*   常量，核心代码

*   内容分发网络 (CDN)，JavaScript，导入脚本

*   `text/html` 的内容类型，使用 Requests 获取数据文件

*   控件，自定义，添加到 Plotly 地图，使用 Plotly 添加自定义控件-使用 Plotly 添加自定义控件

*   坐标参考系 (CRS)，GeoJSON

*   协调世界时 (UTC)，处理日期、时间和复杂数据，开始探索

*   pandas 中的副本与视图，移除重复项

*   Web 可视化的核心组件，准备工作

*   CORS（跨源资源共享），CORS

*   `Counter` 类型 (Python)，集合

*   国家选择器（D3 可视化中的菜单栏），添加国家选择器

*   知识共享许可协议，为何需要抓取

*   跨源资源共享 (CORS)，CORS

*   Crossfilter，使用 Crossfilter 过滤数据-创建过滤器

*   D3 可视化菜单栏中的交叉过滤国家维度，添加国家选择器

*   `crs`（坐标参考系）成员，GeoJSON 类型，GeoJSON

*   CRUD（创建、检索、更新、删除），使用 Python 消费 Web API 数据

*   CSS，HTML 骨架，CSS-CSS

    *   在 SVG 中添加圆形填充颜色，圆形

    *   添加到 HTML 文档，HTML 骨架

    *   在 `div` 标签上内联应用 CSS 样式，标记内容

    *   将样式应用于 HTML 元素，CSS

    *   Bootstrap 库，检测设备尺寸，选择视觉元素

    *   在 Plotly 图表中居中控件并调整字体样式，使用 JavaScript 和 HTML 的用户驱动型 Plotly

    *   Chrome DevTools 元素标签页，元素标签页




### CSS

*   使用 Beautiful Soup 通过 CSS 类查找标签，选择标签
*   媒体属性，使图表样式适应屏幕尺寸，适应屏幕尺寸
*   应用样式的优先级规则，CSS
*   选择器，使用 Beautiful Soup 访问，Beautiful Soup 与 lxml
*   使用 D3 为 DOM 元素设置样式，使用选择集
*   在 D3 地图中设置工具提示的外观，构建简单工具提示
*   使用其设置 SVG 视觉样式，应用 CSS 样式
*   为网页静态图表设置尺寸、位置和样式，使用 Matplotlib 的静态图表
*   样式，应用于 SVG 元素，应用 CSS 样式
*   诺贝尔奖网页可视化的样式表，HTML 骨架
*   在 D3 条形图中设置坐标轴样式，坐标轴与标签
*   在 D3 中设置基础地图样式，组合元素
*   基础网页的样式，带占位符的基础页面
*   诺贝尔奖网页可视化的样式，CSS 样式-CSS 样式
*   在 SVG 中设置路径样式，路径
*   为 D3 可视化设置获奖者表格样式，构建列表
*   在 D3 地图中设置数值指示器样式，添加数值指示器
*   为 D3 可视化单个诺贝尔奖得主设置获奖者信息框样式，构建简介框
*   可以和不能通过其设置的 SVG 特性，应用 CSS 样式
*   用于编辑的文本编辑器，文本编辑利器

### CSV

*   CSV 文件，第一部分：基础工具包
    *   创建并保存 CSV DataFrame，CSV
    *   从 Python 字典创建，使用系统文件
    *   在 Python 中读取，CSV、TSV 和行列数据格式-CSV、TSV 和行列数据格式
*   用于解析 CSV 文件的 csv 参数，CSV、TSV 和行列数据格式

### 花括号 ({})

*   在 JavaScript 中界定代码块，显著空格与花括号
*   在 JavaScript 中包围函数代码块，函数
*   在 JavaScript 导入中使用，JavaScript 模块

### D

*   d 属性（SVG 中的路径元素），路径
*   D3 库，前言
    *   使用其添加 DOM 元素，添加 DOM 元素-添加 DOM 元素
    *   在 D3 中将数据绑定/连接到 DOM 元素，访问绑定的数据
    *   内置颜色方案，核心代码
    *   将 JSON 转换为 JavaScript 对象，获取 JSON 文件
    *   使用 D3 和 Plotly 进行数据可视化，第五部分：使用 D3 和 Plotly 可视化你的数据
    *   enter/exit 模式，D3 的 enter/exit 模式-enter 方法
        *   enter 方法，enter 方法-enter 方法
    *   框架与，IDE、框架和工具的迷思
    *   GML 文件与，可视化社交媒体网络
    *   使用 script 标签导入，导入模块，包含脚本
    *   简介，构建条形图，介绍 D3——一个条形图的故事-总结
        *   坐标轴与标签，坐标轴与标签-坐标轴与标签
        *   定义问题，定义问题
        *   利用 D3，利用 D3
        *   使用 D3 比例尺进行度量，使用 D3 比例尺进行度量-序数比例尺
        *   组合条形图，组合条形图-组合条形图
        *   过渡，过渡-总结
        *   通过数据绑定/连接释放 D3 的威力，通过数据绑定/连接释放 D3 的威力
        *   使用数据更新 DOM，使用数据更新 DOM-使用数据更新 DOM
        *   使用选择集，使用选择集-使用选择集
    *   使用 D3 进行地图绘制，使用 D3 进行地图绘制-总结
        *   添加数值指示器，添加数值指示器-添加数值指示器
        *   可用地图，可用地图
        *   构建简单工具提示，构建简单工具提示-更新地图
        *   完成的地图，我们完成的地图
        *   geo 库、投影和路径，D3 Geo、投影和路径-经纬网
        *   地图数据格式，D3 的地图数据格式-将地图转换为 TopoJSON
        *   组合元素，组合元素-组合元素
        *   更新地图，更新地图-更新地图
    *   诺贝尔奖可视化的菜单栏，菜单栏-总结
        *   构建菜单栏，构建菜单栏-总结
    *   对 DOM 进行编程操作，DOM
    *   rollup 方法，获取 JSON 文件
    *   样式组件，用于获取元素的 CSS 尺寸并对其使用`parseInt`函数，添加 DOM 元素
    *   SVG 图形，用内容填充占位符
    *   实用方法，用于加载数据并转换为 JavaScript，初始化诺贝尔奖可视化
    *   使用其可视化数据，第五部分：使用 D3 和 Plotly 可视化你的数据
    *   可视化单个诺贝尔奖得主，可视化单个获奖者-总结
        *   构建获奖者列表，构建列表-构建列表





*   构建生物盒子，构建生物盒子-更新获奖者列表
*   可视化单个诺贝尔奖，可视化单个奖项-总结
    *   使用嵌套数据连接添加获奖者，使用嵌套数据连接添加获奖者-使用嵌套数据连接添加获奖者
    *   坐标轴，坐标轴
    *   构建框架，构建框架
    *   类别标签，类别标签
    *   改进过渡效果，一点过渡的闪光
    *   嵌套数据，嵌套数据
    *   比例尺，比例尺
    *   更新条形图，更新条形图
*   数据
    *   使用 pandas 进行清理和探索，第三部分：使用 pandas 清理和探索数据，第三部分：使用 pandas 清理和探索数据
    *   交付，第四部分：交付数据
    *   获取，第二部分：获取你的数据
    *   使用 Python 从网络获取，第二部分：获取你的数据
    *   用于网页，数据
*   D3 中的数据绑定，利用 D3，可视化单个获奖者
    *   访问绑定的数据，访问绑定的数据
    *   将 `mapData` 绑定到 class 为 `country` 的国家组选择集，更新地图
    *   将 `mapData` 绑定到所有 class 为 `centroid` 的元素选择集，添加值指示器
    *   通过数据绑定/连接释放 D3 的力量，通过数据绑定/连接释放 D3 的力量
    *   使用数据更新 DOM，使用数据更新 DOM
*   数据容器（`dicts`、对象、列表、数组），数据容器：dicts、对象、列表、数组
*   数据目录（MongoDB），启动并运行 MongoDB
*   数据探索模块，标准，开始探索
*   数据格式，第一部分：基础工具包
    *   用于 Web API，使用 Python 消费 Web API 数据
*   数据处理
    *   Python 和 JavaScript 中的未来进展，未来进展
    *   Python 与 JavaScript 中的简单数据处理示例，简单数据处理
*   数据可视化（参见 dataviz）
*   数据驱动文档（参见 D3 库）
*   对 Web 可视化的数据驱动更新，数据驱动更新-使用 Crossfilter 过滤数据
*   数据连接（在 D3 中），使用数据更新 DOM-使用数据更新 DOM
    *   使用嵌套数据连接将获奖者添加到诺贝尔奖可视化中，使用嵌套数据连接添加获奖者-使用嵌套数据连接添加获奖者
    *   添加了 `mouseenter` 和 `mouseout` 事件处理程序的国家更新，构建简单工具提示
    *   在过渡期间获得连续性，过渡
    *   将类别数组连接到标签组，类别标签
*   数据库，第一部分：基础工具包，数据库-使用 Docker 轻松使用 MongoDB，第一部分：基础工具包
    *   MongoDB
        *   启动并运行，启动并运行 MongoDB
        *   安装说明，数据库
        *   使用 Docker 安装，使用 Docker 轻松使用 MongoDB
    *   SQLite，数据库
        *   为 RESTful API 创建，创建数据库
*   DataFrame，DataFrame-选择组
    *   更改，方法，索引和 pandas 数据选择
    *   列和行索引，索引和 pandas 数据选择
    *   将 Series 组合成，Series 组合成 DataFrame-总结
    *   创建和保存，创建和保存 DataFrame-MongoDB
        *   CSV，CSV
        *   Excel 文件，Excel 文件
        *   JSON，JSON
        *   MongoDB 文档集合，MongoDB
        *   SQL，SQL
    *   从诺贝尔奖获奖者数据集创建以显示区域总数，基础图表
    *   索引，索引
    *   检查其中的数据，检查数据-检查数据
    *   将 JSON 数据加载到，关于脏数据的真相，开始探索
    *   合并，合并 DataFrame
    *   访问行/成员的方法，`iloc` 和 `loc`，索引和 pandas 数据选择
    *   `FacetGrids` 的要求，FacetGrids
    *   行和列，行和列
    *   选择组，选择组-选择组
    *   使用数组切片选择多行，选择多行
    *   `sort` 方法，排序数据
    *   在 Plotly Express 图表中的使用，Plotly Express
*   `Dataset` 模块（Python），更简单的 SQL，使用 Dataset 更简单地操作 SQL
*   数据类型，混合，在列中使用 pandas 查找，查找混合类型
*   dataviz，前言
    *   基础工具包，第一部分：基础工具包，第一部分：基础工具包
    *   pandas 对 dataviz 的好处，为什么 pandas 是为 dataviz 量身定制的
    *   Python 和 JavaScript 中的未来进展，未来进展
    *   工具链和变革性管道，第二版
*   日期和时间
    *   在 Python 和 JavaScript 中处理，处理日期、时间和复杂数据
    *   在 Python 中读写 JSON 数据时处理，处理日期和时间
    *   在 Python 中使用 MongoDB 时处理，MongoDB
    *   使用 pandas 处理，处理时间和日期-处理时间和日期





### datetime 对象 (Python)

*   转换为字符串并供 JavaScript 使用，处理日期、时间和复杂数据
*   将 JSON 时间字符串转换为 datetime 对象，处理日期和时间
*   将 pandas 对象转换为 datetime 对象，开始探索
*   从 CSV 文件的年份列创建 datetime 对象，CSV、TSV 和行列数据格式

### DatetimeIndex

处理时间和日期

### dateutil 模块 (Python)

处理日期、时间和复杂数据

### Python 中的调试

集成开发环境

### 装饰器 (Python)

JavaScript 闭包和模块模式

### defaultdict 类型 (Python)

集合

### delay 方法 (D3)

过渡

### DELETE 方法 (HTTP)

使用 Python 消费 Web API 数据

### 数据交付

交付数据-总结，第四部分：交付数据

*   数据文件，交付数据文件-交付数据文件
    *   将 JSON 交付到浏览器，交付数据文件
*   提供数据服务，提供数据服务-使用 Flask 提供数据服务
    *   组织 Flask 文件，组织你的 Flask 文件

### describe 方法 (DataFrame)

检查数据

### JavaScript 中的解构能力

元组解包，初始化诺贝尔奖可视化，嵌套数据

### 开发环境

开发设置-总结

*   数据库，数据库-使用 Docker 轻松部署 MongoDB
*   获取源代码，配套代码
*   集成开发环境，集成开发环境
*   JavaScript，JavaScript-数据库

### 设备，为可视化调整尺寸

CSS 样式

### 字典 (dicts)

数据容器：字典、对象、列表、数组

*   将 CSV 行转换为字典，CSV、TSV 和行列数据格式
*   将 MongoDB 集合转换为 Python 字典列表，MongoDB
*   在 Python 中从字典创建 CSV 文件，处理系统文件
*   按键迭代，而非按项迭代，迭代：for 循环和函数式替代方案
*   在 Python 中处理的专用数据类型，集合

### 字典推导式

添加我们的 RESTful API 路由

### DictReader 类 (Python)

CSV、TSV 和行列数据格式

### DictWriter 类 (Python)

CSV、TSV 和行列数据格式

### 维度 (NumPy 数组)

NumPy 数组

### 脏数据

关于脏数据的坦诚

### 分布图

获奖时的年龄

### Python 中的文档字符串

注释和文档字符串

### 使用 Docker 安装 MongoDB

使用 Docker 轻松部署 MongoDB

### MongoDB 中以美元符号 ($) 为前缀的操作符

MongoDB

### DOM (文档对象模型)

全局视图

*   使用 D3 添加元素，添加 DOM 元素-添加 DOM 元素
*   在 D3 中将数据绑定到元素并更改它们，可视化个人获奖者
*   在 D3 中将数据绑定/连接到 DOM 元素，释放 D3 数据绑定/连接的威力
*   为 D3 可视化选择类别选择器 DOM 元素，构建类别选择器
*   Chrome DevTools 元素标签页，元素标签页
*   D3 对现有元素的过渡，过渡
*   操作 DOM 以实现 SVG 元素的分层和透明度，分层和透明度
*   使用 D3 选择和操作元素，使用选择集-使用选择集
*   使用 D3 用数据更新 DOM，使用数据更新 DOM-使用数据更新 DOM

### 定义域

*   通过数据过滤更改 D3 柱状图坐标轴的定义域，坐标轴和标签
*   D3 诺贝尔奖柱状图，使用 D3 的比例尺进行衡量
*   个人诺贝尔奖的 D3 可视化，比例尺
*   在 D3 比例尺中从输入定义域映射到输出值域，使用 D3 的比例尺进行衡量
*   为 D3 柱状图 x 轴比例尺设置定义域，序数比例尺

### 点表示法 (.)

*   在大型库中访问子模块，导入模块，包括脚本
*   在 JavaScript 方法链中，方法链
*   在命名空间中，保持命名空间整洁

### 每英寸点数 (dpi)

使用点，而非像素

### drop 方法 (pandas DataFrame)

删除行，删除重复项

### drop_duplicates 方法 (pandas)

删除重复项，合并 DataFrame

### dtype 对象

查找混合类型

*   为数据集中的列指定 dtype，检查数据

### 重复数据

*   使用 pandas 查找重复项，查找重复项-查找重复项
*   使用 pandas 删除重复项，删除重复项-删除重复项

### duplicated 方法 (pandas)

查找重复项

### dy 和 dx 属性 (SVG)

文本

## E

### ease 方法 (D3)

过渡

### ECMAScript

*   ECMAScript 6 中的 import 和 export 语句，导入模块，包括脚本
*   ECMAScript 5 中的严格模式，风格指南、PEP 8 和 use strict

### 编辑器

*   JavaScript，JavaScript
*   在线编辑器，用于 D3 代码，介绍 D3——一个柱状图的故事

### Elements 标签页 (Chrome DevTools)

元素标签页

### elif 语句 (Python)

条件语句：if、else、elif、switch





## E

*   SVG 中的椭圆弧，路径
    *   其中使用的标志，路径
*   else 语句，条件语句：if、else、elif、switch
*   empty 方法，创建 NumPy 数组，创建数组
*   enter 方法（D3），通过数据绑定/连接释放 D3 的力量，使用数据更新 DOM，使用嵌套数据连接添加获胜者，enter 方法-enter 方法
*   entries 方法（JavaScript），迭代：for 循环和函数式替代方案
*   enumerate 函数（Python），枚举列表
*   等距矩形投影，投影，添加值指示器
*   Excel 文件
    *   将 DataFrame 加载和保存到 Excel 工作表，Excel 文件
    *   在 DataFrame 中加载和保存，Excel 文件
*   exit 方法（D3），通过数据绑定/连接释放 D3 的力量，使用数据更新 DOM，更新地图
*   显式导入（Python），导入模块，包括脚本
*   ECMAScript 6 中的 export 和 import 语句，导入模块，包括脚本

### F

*   FacetGrids，FacetGrids-FacetGrids
*   feature 方法（topojson），D3 地理、投影和路径
*   FeatureCollections（GeoJSON），GeoJSON，D3 地理、投影和路径
*   Fetch API（JavaScript），提供数据文件
*   fetch 方法（JavaScript），文件输入和输出
*   图形（Matplotlib），图形和面向对象的 Matplotlib
    *   坐标轴和子图，坐标轴和子图
    *   设置大小，开始探索
*   文件格式，Matplotlib 绘图，保存你的图表
*   文件输入和输出，文件输入和输出
*   文件，为诺贝尔奖可视化项目组织，组织你的文件
*   FilesPipeline（Scrapy），使用管道抓取文本和图像
*   fill 属性（SVG），应用 CSS 样式，路径
*   filter 方法（JavaScript），函数式数组方法和列表推导式
*   filter 方法（Python），使用 Python 的 Lambda 进行 Map、Reduce 和 Filter
*   filterByCategory 方法（JavaScript），构建类别选择器
*   filterByCountries 函数（JavaScript），添加国家选择器
*   过滤数据
    *   在 D3 条形图中，坐标轴和标签
    *   RESTful API 中数据库查询的过滤器，添加我们的 RESTful API 路由
    *   用户在关键维度上过滤数据，菜单栏
    *   使用 Crossfilter，使用 Crossfilter 过滤数据-创建过滤器
*   find 方法（MongoDB），MongoDB
*   可视化的固定大小，选择视觉元素
*   Flask，第四部分：提供数据，IDE、框架和工具的迷思，提供数据-使用 Flask 提供数据
    *   创建 RESTful API，使用 Flask 的 RESTful 数据-总结，第四部分：提供数据
        *   使用 Heroku 远程部署 API，使用 Heroku 远程部署 API-使用 JavaScript 消费 API
        *   使用 MethodViews 扩展 API，使用 MethodViews 扩展 API-使用 MethodViews 扩展 API
        *   Flask RESTful 数据服务器，一个 Flask RESTful 数据服务器-使用 marshmallow 序列化
        *   相关工具，RESTful 工作的工具
    *   组织 Flask 文件，组织你的 Flask 文件
    *   使用 Flask 提供数据，使用 Flask 提供数据-使用 Flask 提供数据，第四部分：提供数据
    *   使用 Jinja2 进行模板化，使用 Flask 提供数据
*   Flask-CORS 库，CORS
*   Flask-Marshmallow，使用，使用 marshmallow 序列化
*   Flask-SQLAlchemy，添加我们的 RESTful API 路由
*   弹性盒子，使用 Matplotlib 的静态图表
    *   使用弹性盒子定位和调整网页内容容器的大小，使用 Flex 定位和调整容器大小-用内容填充占位符
    *   为不同屏幕调整静态图表的大小，适应屏幕尺寸
*   float 类型（Python），字符串和数字
*   浮点数（JavaScript），字符串和数字
*   for .. in 循环（JavaScript），迭代：for 循环和函数式替代方案
*   for 循环，Python 和 JavaScript 中的差异，迭代：for 循环和函数式替代方案
*   forceSimulation API（D3），可视化社交媒体网络
*   forEach 方法（JavaScript），迭代：for 循环和函数式替代方案
*   from 关键字（Python），导入模块，包括脚本
*   from 方法（JavaScript 数组），嵌套数据
*   现代 JavaScript 中的函数式方法，迭代：for 循环和函数式替代方案
*   函数
    *   NumPy 中的数组函数，一些基本操作
        *   创建，创建数组函数
    *   JavaScript 和 Python 中的语法差异，函数
*   Python 和 JavaScript 数据可视化的未来进展，未来进展

### G

*   SVG 中的 g（组）元素，`<g>`元素，使用组
*   gcf（获取当前图形）方法（pyplotlib），配置 Matplotlib
*   诺贝尔奖获得者中的性别差异，探索，性别差异-历史趋势
    *   历史趋势，历史趋势
*   性别选择器（用于 D3 可视化的菜单栏），添加性别选择器





### G

*   `geo2topo` 命令行工具，将地图转换为 TopoJSON

*   GeoJSON，D3 的地图数据格式

    *   关于，GeoJSON

    *   将 TopoJSON 地图转换为 GeoJSON，D3 Geo、投影与路径

    *   将地图转换为 TopoJSON，将地图转换为 TopoJSON

*   `Geopy` 库，使用 Plotly 进行地图绘制

*   `GET` 方法（HTTP），使用 Python 从 Web API 获取数据，使用 Requests 消费 RESTful Web API

*   使用 Python 从网络获取数据，使用 Python 从网络获取数据-总结

    *   使用 Python 从 Web API 获取数据，使用 Python 从 Web API 获取数据-获取诺贝尔数据可视化所需的国家数据

    *   使用 `Requests` 库获取数据，使用 Requests 库获取网络数据-使用 Requests 获取数据文件

        *   数据文件，使用 Requests 获取数据文件-使用 Requests 获取数据文件

    *   将抓取的数据解析为 soup，获取 Soup

    *   抓取数据，抓取数据-获取 Soup

    *   从 `Beautiful Soup` 抓取的数据中选择标签，选择标签-抓取获奖者国籍

    *   使用库访问 Web API，使用库访问 Web API-抓取数据

*   本书的 GitHub 仓库，配套代码

*   GML 格式，可视化社交媒体网络

*   Google 电子表格，使用 Google 电子表格-使用 Tweepy 调用 Twitter API

*   `graph-objects`（Plotly），Plotly Graph-Objects

    *   使用其进行地图绘制，使用 Plotly 进行地图绘制

*   `graph-tool`（Python），可视化社交媒体网络

*   GraphML 格式，可视化社交媒体网络

*   GraphQL，使用 Python 从 Web API 获取数据

*   `graticules`（d3.geo），路径，将元素组合在一起

*   `group` 方法（D3），嵌套数据

*   `groupby` 方法（pandas），查找重复项

*   分组

    *   SVG 中的 `g` 元素，`<g>` 元素

    *   分组条形图，条形图

    *   在 pandas DataFrame 中选择分组，选择分组-选择分组

    *   在 pandas 条形图中取消分组堆叠，取消分组堆叠

*   `gspread` 库，使用 Google 电子表格-使用 Tweepy 调用 Twitter API

*   Matplotlib 的 GUI 会话，启动交互式会话

### H

*   `head` 方法（DataFrame），检查数据

*   `headers` 属性（响应对象），使用 Requests 获取数据文件

*   热力图，奖项分布的历史趋势，诺贝尔奖得主的全球分布

*   Heroku，通过 Heroku 远程部署 RESTful API，使用 Heroku 远程部署 API-使用 JavaScript 消费 API

*   历史趋势，探索

    *   诺贝尔奖得主的性别，历史趋势-历史趋势

    *   诺贝尔奖得主的国籍，奖项分布的历史趋势-奖项分布的历史趋势

*   水平条形图，条形图

    *   为 Web 展示进行调整，使用 Matplotlib 创建静态图表

*   HTML

    *   Plotly 中原生 JavaScript 图表的图表容器，使用 Plotly 创建原生 JavaScript 图表

    *   Chrome DevTools 的 Elements 标签页，Elements 标签页

    *   转换为 DOM，DOM

    *   使用 D3 创建 HTML 元素，使用 D3 创建 HTML 元素

    *   Plotly 图表的下拉菜单（select），使用 JavaScript 和 HTML 实现用户驱动的 Plotly

    *   可嵌入的，使用 Plotly 为图表生成，从 Notebook 到 Web：使用 Plotly

    *   获取元素边界框的尺寸，添加 DOM 元素

    *   D3 的 `html` 方法，处理选择集

    *   网页内容的标记，标记内容-CSS

    *   D3 可视化菜单栏中的指标单选按钮，连接指标单选按钮

    *   HTTP 请求返回的，使用 Requests 获取数据文件

    *   单页 HTML 表单，HTML 骨架

    *   基本网页的骨架，带占位符的基本页面

    *   D3 可视化中诺贝尔奖得主简介框的骨架，构建简介框

    *   D3 诺贝尔奖可视化中菜单栏的骨架，构建菜单栏

    *   诺贝尔奖 Web 可视化的骨架，HTML 骨架-HTML 骨架

    *   Web 可视化的骨架，HTML 骨架

    *   最小化起始模板，HTML 骨架

    *   使用 xpath 定位，使用 Xpath 定位 HTML-使用相对 Xpath 进行选择

    *   在 Flask 中使用 `Jinja2` 进行模板化，使用 Flask 提供数据

    *   用于编辑的文本编辑器，文本编辑利器

    *   D3 地图中的工具提示，构建简单工具提示

*   HTTP，全局概览

    *   `POST`、`GET`、`PUT` 和 `DELETE` 方法，使用 Python 从 Web API 获取数据

    *   请求，使用 Requests 库获取网络数据，RESTful 任务的工具

        *   （另见 `Requests` 库）

    *   响应，使用 Requests 获取数据文件

    *   使用 HTTP 提供网页，使用 HTTP 提供页面

    *   状态码，使用 Requests 获取数据文件

*   HTTP 方法

    *   在 `MethodViews` 中封装，使用 MethodViews 扩展 API

*   `http` 模块（Python），JavaScript

    *   内置 Web 服务器，本地运行，使用 HTTP 提供页面





### I

*   `http.server` 模块 (Python)，提供数据服务

*   IDE（智能开发环境），集成开发环境，IDE、框架与工具的迷思

*   `if` 语句，条件语句：if, else, elif, switch

*   `iloc` 方法，索引与 pandas 数据选择

*   图像

    *   远程图像，在 Matplotlib 静态图表中的使用，使用远程图像或资源

    *   使用 Scrapy 管道抓取，使用管道抓取文本和图像-使用管道抓取文本和图像

*   `ImagesPipeline` (Scrapy)，Scrapy 管道，使用管道抓取文本和图像

*   构想可视化（诺贝尔奖数据集），构想一个诺贝尔奖可视化-总结

    *   按国家显示获奖者的条形图，显示各国获奖者数量的条形图

    *   完整的可视化，完整的可视化

    *   确定目标受众，它是为谁准备的？

    *   精选获奖者列表，精选获奖者列表-带图片的迷你传记框

    *   显示精选获奖者国家的地图，显示精选诺贝尔奖国家的地图

    *   菜单栏，菜单栏

    *   按年份的奖项，按年份的奖项

    *   视觉元素的选择，选择视觉元素

*   ECMAScript 6 中的 `import` 和 `export` 语句，导入模块，包括脚本

*   导入

    *   Python 中的 `import` 关键字，导入模块，包括脚本

    *   导入模块，包括脚本，导入模块，包括脚本

    *   导入 NumPy，NumPy 数组

*   不同语言的缩进级别（可配置），文本编辑的主力工具

*   诺贝尔奖单页可视化的 `index.xhtml` 文件，HTML 骨架-HTML 骨架

*   NumPy 数组的索引，数组索引与切片

*   索引

    *   在 pandas 中通过数字索引更改行，删除重复项

    *   Matplotlib 图形中用于按行选择坐标轴的索引，坐标轴与子图

    *   将索引数组映射到连续范围，以提供条形图的 x 坐标，序数尺度

    *   与 pandas 数据选择，索引与 pandas 数据选择-选择多行

    *   pandas DataFrame，索引

    *   pandas Series，Series 转换为 DataFrame

    *   诺贝尔奖年份的 Series 全范围索引，历史趋势

*   继承

    *   Python 中的类继承，类与原型

    *   JavaScript 中的原型，类与原型

*   `__init__` 方法 (Python)，类与原型

*   内联元素，标记内容

*   内联绘图 (Matplotlib)，启动交互式会话

*   `insert` 方法 (D3)，添加 DOM 元素

*   `int` 类型 (Python)，字符串与数字

*   Python 3 中的整数除法运算符 (`//`)，按类别的奖项

*   智能开发环境（参见 IDE）

*   `interpolate` 方法 (D3)，定量尺度

*   解释器

    *   Python，Python

    *   在终端或命令提示符上运行，终端或命令提示符

*   包内引用（Python 导入），导入模块，包括脚本

*   IPython，Python

    *   Jupyter 笔记本集合，机器学习可视化

    *   在 Matplotlib 交互式会话中的使用，启动交互式会话

*   `isin` 方法 (pandas)，查找重复项

*   `isnull` 方法，删除行

*   ISO（国际标准化组织）8601 时间格式，处理日期、时间和复杂数据

    *   将 JavaScript Date 转换为该格式，处理日期、时间和复杂数据

*   `Item` 类 (Scrapy)，第一个 Scrapy 爬虫，生成请求

    *   声明 `Item` 以保存抓取的数据，使用管道抓取文本和图像

*   迭代，Python 和 JavaScript 中的 for 循环和函数式替代方案，迭代：for 循环和函数式替代方案

*   `iterrows` 方法 (pandas)，处理时间和日期

### J

*   JavaScript，前言，JavaScript-数据库，Python 与 JavaScript 之间的语言学习桥梁，JavaScript

    *   添加到 HTML 文档，HTML 骨架

    *   使用 JavaScript 消费通过 Heroku 部署的远程 API，使用 JavaScript 消费 API

    *   使用 CDN 将代码交付到浏览器，JavaScript

    *   与 Python 的差异，相似之处与差异

    *   实践中与 Python 的差异，实践中的差异-JavaScript 闭包与模块模式

        *   闭包与模块模式，JavaScript 闭包与模块模式

        *   枚举列表，枚举列表

        *   函数式数组方法与列表推导式，函数式数组方法与列表推导式

        *   方法链，方法链

        *   使用 Underscore 复制 Python 集合功能，Underscore

        *   元组解包，元组解包

    *   语法上与 Python 的差异，基础桥接工作-实践中的差异

        *   布尔值，布尔值

        *   驼峰命名法与下划线，驼峰命名法与下划线

        *   类与原型，类与原型-实践中的差异

        *   注释与文档字符串，注释与文档字符串

        *   条件语句 (if, else, elif, switch)，条件语句：if, else, elif, switch





*   数据转换，简单示例，简单数据处理
*   在 JavaScript 中使用`let`或`var`声明变量，使用 let 或 var 声明变量
*   字典、对象、列表、数组，数据容器：字典、对象、列表、数组
*   文件输入与输出，文件输入与输出
*   函数，函数
*   导入模块，包含脚本，导入模块，包含脚本
*   迭代，for 循环与函数式替代方案，迭代：for 循环与函数式替代方案
*   保持命名空间整洁，保持命名空间整洁
*   模块，JavaScript 模块
*   有意义的空白与花括号，有意义的空白与花括号
*   字符串构造，字符串构造
*   字符串与数字，字符串与数字
*   风格指南，PEP 8 与`use strict`，风格指南，PEP 8 与 use strict
*   可嵌入，使用 Plotly 生成图表以传输到网页，从 Notebook 到 Web：使用 Plotly-从 Notebook 到 Web：使用 Plotly
*   Fetch API 提供 Promise，提供数据文件
*   框架，IDE、框架与工具的迷思
*   for 循环的函数式替代方案，迭代：for 循环与函数式替代方案
*   数据处理与可视化的未来进展，未来进展
*   本地安装库，本地安装库
*   集成开发环境，集成开发环境
*   与代码交互，JavaScript-JavaScript
*   基于 JavaScript 的 D3 库，前言
*   使用 Plotly 的原生 JavaScript 图表，使用 Plotly 的原生 JavaScript 图表-获取 JSON 文件
*   使用原生 JavaScript 控件操作 Plotly 图表，使用 JavaScript 和 HTML 的用户驱动 Plotly-总结
*   用于诺贝尔奖网页可视化，HTML 骨架，JavaScript 引擎-运行诺贝尔奖可视化应用
    *   基本数据流，基本数据流
    *   核心代码，核心代码-初始化诺贝尔奖可视化
    *   数据驱动更新，数据驱动更新-使用 Crossfilter 过滤数据
    *   使用 Crossfilter 过滤数据，使用 Crossfilter 过滤数据-创建过滤器
    *   导入脚本，导入脚本
    *   初始化可视化，初始化诺贝尔奖可视化
    *   使用导入的模块化 JavaScript，使用导入的模块化 JS
    *   准备就绪，准备就绪
*   原始数据与，前言
*   与 Python 的相似性，异同点
*   Chrome DevTools 的 Sources 标签页，Sources 标签页
*   传递给的 Python datetime 字符串表示，处理日期、时间和复杂数据
*   通过创建 SVG，JavaScript 化的 SVG
*   用于的文本编辑器，文本编辑利器
*   Python 与 JavaScript 基本操作之间的转换速查表，速查表
*   JavaScript 对象表示法（参见 JSON）
*   Jinja2 模板语言，使用 Flask 提供数据
*   `join`方法（D3），介绍 D3——条形图的故事，使用数据更新 DOM-使用数据更新 DOM，使用嵌套数据连接添加获奖者
    *   （另请参阅数据连接）
*   `join`方法（Python），处理系统文件
*   在 D3 中连接数据，释放 D3 与数据绑定/连接的力量
*   连接，`FULL_OUTER_JOIN`，合并 DataFrame
*   jQuery，方法链
    *   以编程方式操作 DOM，DOM
*   JSON，第一部分：基础工具包
    *   将 Scrapy 项目转换为，第一个 Scrapy 爬虫
    *   将数据集转换为并粘贴到 JavaScript 文件中，使用 Plotly 的原生 JavaScript 图表
    *   创建并保存 JSON DataFrame，JSON
    *   Web API 的数据格式，使用 Python 消费 Web API 数据
    *   网页可视化的数据格式，数据
    *   将 DataFrame 导出为 JSON 并传递给 JavaScript 处理，获取 JSON 文件
    *   基于 JSON 的几何数据格式，D3 的映射数据格式
    *   将清理后的数据集保存为，保存清理后的数据集
    *   使用 Python `json`模块读写，JSON-处理日期和时间
        *   处理日期和时间，处理日期和时间
*   `json.dumps`方法，处理日期和时间
*   `JSON.stringify`方法，提供数据文件
*   Jupyter notebooks，前言，Python
    *   IPython Jupyter notebooks 集合，机器学习可视化
    *   展示 pandas DataFrame 的关键元素，DataFrame
    *   启动，Python
    *   用作 Python 数据可视化草稿本，工具准备
    *   在交互式 Matplotlib 会话中使用，启动交互式会话

### K

*   核密度估计（KDE），获奖时的年龄，获奖者的预期寿命

### L

*   标签
    *   D3 图表中的坐标轴标签，坐标轴与标签-坐标轴与标签
        *   刻度标签格式随所选指标变化，坐标轴与标签
        *   x 轴上重新定向的刻度标签，坐标轴与标签





*   单个诺贝尔奖可视化中的 x 轴刻度标签，坐标轴
*   Matplotlib 绘图中的坐标轴标签，标题和坐标轴标签
*   单个诺贝尔奖 D3 可视化的类别图例，类别标签
*   在 Matplotlib 子图中标记共享 x 轴的最后一项，坐标轴和子图
*   Matplotlib 绘图中的标签和图例，标签和图例
*   减少 pandas 绘图中的 x 轴标签数量，历史趋势
*   lambdas (Python)，与 map、reduce 和 filter 一起使用，使用 Python 的 Lambdas 进行 Map、Reduce 和 Filter
*   格子或网格绘图（参见 FacetGrids）
*   分层 SVG 元素，分层和透明度
*   图例，标签和图例
    *   （另见标签）
*   `let`关键字 (JavaScript)
    *   使用其声明变量，使用 let 或 var 声明变量
    *   优先于`var`使用，保持命名空间整洁
*   诺贝尔奖获得者的预期寿命，使用 pandas 探索，获奖者的预期寿命-预期寿命随时间增长
*   折线图，使用 Plotly Express 从 DataFrame 创建，Plotly Express
*   线性尺度，定量尺度
*   线条（在 SVG 中），线条、矩形和多边形
*   `linespace`方法 (NumPy)，创建数组
*   文本编辑器中的代码检查工具，文本编辑利器
*   Linux
    *   激活 Python 虚拟环境，虚拟环境
    *   安装 Anaconda，Anaconda
    *   安装 MongoDB，启动并运行 MongoDB
*   列表，数据容器：字典、对象、列表、数组
    *   为 D3 可视化构建诺贝尔奖获得者列表，构建列表-构建列表
    *   枚举，枚举列表
    *   JavaScript 和 Python 中的列表推导式，函数式数组方法和列表推导式
    *   更新 D3 可视化中的诺贝尔奖获得者列表，更新获奖者列表
*   `lmplot`方法，FacetGrids，预期寿命随时间增长
*   `loc`方法，索引和 pandas 数据选择
*   `logging`模块 (Python)，字符串构造
*   `lxml`（抓取工具），Beautiful Soup 和 lxml
    *   CSS 选择器，选择标签
    *   在 Beautiful Soup 中查找标签的过滤器，选择标签

### M

*   机器学习可视化，机器学习可视化
*   macOS
    *   激活 Python 虚拟环境，虚拟环境
    *   安装 Anaconda，Anaconda
*   魔术命令，启动交互式会话
    *   `%matplotlib`，开始探索
*   `map`方法 (JavaScript)，函数式数组方法和列表推导式
*   `map`方法 (Python)，使用 Python 的 Lambdas 进行 Map、Reduce 和 Filter
*   显示选定诺贝尔奖国家的地图，显示选定诺贝尔奖国家的地图
*   Mapbox，使用 Plotly 进行地图绘制
*   映射样式瓦片集 (Plotly)，使用 Plotly 进行地图绘制
*   使用 D3 进行地图绘制，使用 D3 进行地图绘制-总结
    *   添加值指示器，添加值指示器-添加值指示器
    *   可用地图，可用地图
    *   构建一个简单的工具提示，构建一个简单的工具提示-更新地图
    *   完成的地图，我们完成的地图
    *   `d3.geo`库、投影和路径，D3 Geo、投影和路径-经纬网
        *   经纬网，经纬网
        *   路径，路径
        *   投影，投影-投影
    *   地图数据格式，D3 的地图数据格式-将地图转换为 TopoJSON
        *   将地图转换为 TopoJSON，将地图转换为 TopoJSON
        *   GeoJSON，GeoJSON
        *   TopoJSON，TopoJSON-TopoJSON
    *   将各元素组合在一起，将各元素组合在一起-将各元素组合在一起
    *   更新地图，更新地图-更新地图
*   使用 Plotly 进行地图绘制，使用 Plotly 进行地图绘制-使用 Plotly 进行地图绘制
    *   向地图添加自定义控件，使用 Plotly 添加自定义控件-使用 Plotly 添加自定义控件
*   `margin`对象，添加 DOM 元素
*   标记网页内容，标记内容-CSS
*   `marshmallow`库，使用 marshmallow 进行序列化
*   数学
    *   NumPy 数组数学函数，一些基本操作
    *   NumPy 数组数学运算，一些基本操作
*   Matplotlib，前言，第五部分：使用 D3 和 Plotly 可视化数据，使用 Matplotlib 可视化数据，机器学习可视化
    *   在绘制图表前更改样式，开始探索
    *   图形和面向对象的 Matplotlib，图形和面向对象的 Matplotlib
        *   坐标轴和子图，坐标轴和子图
    *   使用 pyplot 的全局状态进行交互式绘图，使用 pyplot 的全局状态进行交互式绘图-图形和面向对象的 Matplotlib
        *   配置 Matplotlib，配置 Matplotlib
        *   点，而非像素，用于衡量图形大小，点，而非像素
        *   保存图表，保存你的图表
        *   设置图形大小，设置图形大小
        *   标题和坐标轴标签，标题和坐标轴标签





### 图表类型
- 图表类型-添加回归线
    - 条形图，条形图-散点图
- pyplot 和面向对象的 Matplotlib，pyplot 和面向对象的 Matplotlib
- seaborn 库，seaborn-PairGrids
    - FacetGrids，FacetGrids-FacetGrids
    - PairGrids，PairGrids-PairGrids
- 启动交互式会话，启动交互式会话
- 使用 Matplotlib 创建静态图表，使用 Matplotlib 创建静态图表-使用 Plotly 绘图
    - 适应屏幕尺寸，适应屏幕尺寸
    - 使用远程图像或资源，使用远程图像或资源
- 矩阵变换 (SVG)，缩放和旋转
- max 方法 (D3)，定量比例尺
- 度量，分类和数值，数据分类与度量
- media 属性 (CSS)，适应屏幕尺寸
- 菜单栏，选择视觉元素，菜单栏
    - 为 D3 诺贝尔奖可视化创建菜单栏，菜单栏-总结
        - 类别选择器，构建类别选择器
        - 国家选择器，添加国家选择器
        - 使用 D3 创建 HTML 元素，使用 D3 创建 HTML 元素
        - 性别选择器，添加性别选择器
        - HTML 骨架，构建菜单栏
        - 连接度量单选按钮，连接度量单选按钮
- 合并 DataFrame，合并 DataFrame
- mesh 方法 (topojson)，D3 Geo、投影和路径
- 方法链，方法链
- MethodViews，使用 MethodViews 扩展 API-使用 MethodViews 扩展 API
- 带图片的迷你传记框（诺贝尔奖得主），带图片的迷你传记框
- 缺失字段，检查数据
    - 使用 pandas 处理缺失字段，处理缺失字段-处理缺失字段
- 模块
    - 在 JavaScript 和 Python 中导入模块，导入模块，包括脚本
    - JavaScript
        - 导入和导出，JavaScript 模块
        - 封装模块的模式，保持命名空间整洁
    - JavaScript 中的模块模式，JavaScript 闭包和模块模式
- MongoDB，数据库
    - 创建在 MongoDB 和 DataFrame 之间转换的实用函数，MongoDB
    - 启动和运行，启动和运行 MongoDB
    - 使用 Docker 安装，使用 Docker 轻松安装 MongoDB
    - 将文档集合加载和保存到 DataFrame，MongoDB
    - 在 Python 中使用，MongoDB-处理日期、时间和复杂数据
        - 创建数据库并插入目标数据集，MongoDB
        - 创建访问数据库的实用函数，MongoDB
        - 处理日期和时间，MongoDB
        - 查询数据库，MongoDB
        - 使用常量访问 MongoDB，MongoDB
- 猴子补丁，缓存网页
- mouseenter 回调函数，我们完成的地图，构建简单工具提示
- mousein 回调函数，构建简单工具提示
- mouseout 回调函数，我们完成的地图，构建简单工具提示
- 移动平均函数 (NumPy)，创建，计算移动平均
- 多维数组 (NumPy)
    - 索引和切片，数组索引和切片
    - 被其他专用库使用，NumPy 简介

### N
- 命名空间，保持整洁，保持命名空间整洁
- NaN
    - 使用 pandas 将空字符串替换为 NaN，替换字符串
    - 将数据中的缺失字段或空字符串替换为 NaN，检查数据
- NaT（非时间），处理时间和日期
- 诺贝尔奖得主的国家趋势，国家趋势-奖项分布的历史趋势
    - 历史趋势，奖项分布的历史趋势-奖项分布的历史趋势
    - 奖项得主从出生国到归化国的流动，诺贝尔奖得主的流动
    - 人均奖项得主，人均奖项得主-人均奖项得主
    - 按类别划分的奖项，按类别划分的奖项-奖项分布的历史趋势
- Navigator GUI (Anaconda)，Anaconda
- 在 D3 中嵌套数据，嵌套数据-嵌套数据
    - 嵌套数据连接，使用嵌套数据连接添加获奖者-使用嵌套数据连接添加获奖者
- NetworkX 包 (Python)，可视化社交媒体网络
- new 操作符 (JavaScript)，类和原型
    - 与 this 关键字一起使用，类和原型
- 名义类别，数据分类与度量
- Nominatim，使用 Plotly 绘图
- nonlocal 关键字 (Python)，JavaScript 闭包和模块模式
- notebook (.ipynb) 文件，工具准备
- 空字段，在 pandas 中检查，删除行
- 数字，Python 和 JavaScript 中的差异，字符串和数字
- 数值类型 (NumPy 数组)，NumPy 数组
    - 64 位整数类型，NumPy 数组
    - 使用 astype 方法更改类型，NumPy 数组





### N

*   `dtype`（默认类型），创建数组

*   NumPy，字符串与数字，NumPy 简介

    *   关于，NumPy 简介

    *   数组，NumPy 简介-一些基本操作

        *   数组算术运算，NumPy 数组

        *   数组基本操作，一些基本操作-一些基本操作

        *   创建数组，创建数组

        *   创建数组函数，创建数组函数

        *   索引与切片，数组索引与切片

        *   数组维度、形状与数值类型，NumPy 数组

        *   重塑一维数组，NumPy 数组

    *   与 pyplot 合并和导入，启动交互式会话

    *   pandas 与 NumPy，为何开发 pandas

    *   `polyfit` 函数，添加回归线

    *   随机模块，移除重复项

    *   使用数组进行同质数值计算，数据分类与测量

### O

*   对象类型，开始探索

*   面向对象的 Matplotlib

    *   图形与面向对象的 Matplotlib，图形与面向对象的 Matplotlib

    *   pyplot 与面向对象的 Matplotlib，pyplot 与面向对象的 Matplotlib

*   `ObjectIds`（MongoDB），MongoDB

*   对象，数据容器：字典、对象、列表、数组

    *   在 JavaScript 中迭代键值对，迭代：for 循环与函数式替代方案

    *   简单的 JavaScript 对象，类与原型

*   `objects` 对象（TopoJSON），TopoJSON

*   OECD（经济合作与发展组织）Web API，使用 Requests 消费 RESTful Web API

*   `on` 方法（D3），可视化个人获奖者，构建类别选择器

*   `onDataChange` 方法（JavaScript），数据驱动更新，使用嵌套数据连接添加获奖者，构建列表，构建类别选择器

*   `ones` 方法（NumPy），创建数组

*   `opacity` 属性（CSS），更新地图

*   `opacity` 属性（SVG），应用 CSS 样式，图层与透明度

*   OpenGL 可视化，标记内容

*   `openpyxl` 模块（Python），Excel 文件

*   `option` 标签（HTML），构建类别选择器

*   `OrderedDict` 类型（Python），集合，使用 Dataset 更轻松地操作 SQL

*   顺序尺度，顺序尺度，尺度，使用嵌套数据连接添加获奖者

*   OS X，安装 MongoDB，启动并运行 MongoDB

### P

*   包，在 Python 中构建，导入模块，包括脚本

*   `padding` 方法（D3 尺度），顺序尺度

*   分页，RESTful API 的数据返回，对数据返回进行分页-对数据返回进行分页

*   PairGrids，PairGrids-PairGrids

*   pandas，前言，使用 Requests 消费 RESTful Web API

    *   使用 pandas 清理和探索数据，第三部分：使用 pandas 清理和探索数据，第三部分：使用 pandas 清理和探索数据

    *   使用 pandas 清理数据，使用 pandas 清理数据-总结

        *   向诺贝尔获奖者数据集添加 born_in 列，添加 born_in 列

        *   `clean_data` 函数，完整的 clean_data 函数

        *   日期与时间，处理时间和日期-处理时间和日期

        *   查找重复项，查找重复项-查找重复项

        *   查找混合类型，查找混合类型

        *   索引与 pandas 数据选择，索引与 pandas 数据选择-选择多行

        *   检查 DataFrame 中的数据，检查数据-检查数据

        *   将脏数据加载到 DataFrame，关于脏数据的清理

        *   缺失字段，处理缺失字段-处理缺失字段

        *   移除重复项，移除重复项-移除重复项

        *   移除行，移除行

        *   数据排序，数据排序

    *   使用 pandas 探索数据，使用 pandas 探索数据-总结

        *   诺贝尔奖获奖者的年龄与预期寿命，获奖者的年龄与预期寿命-诺贝尔奖获得者的分布

        *   清理后的诺贝尔奖数据集，使用 pandas 探索数据

        *   诺贝尔奖获奖者的分布，诺贝尔奖获得者的分布

        *   诺贝尔奖获奖者数据集中的性别差异，性别差异-历史趋势

        *   诺贝尔奖获奖者的国家趋势，国家趋势-奖项分布的历史趋势

        *   使用 pandas 绘图，使用 pandas 绘图

        *   开始探索，开始探索-开始探索

        *   诺贝尔奖数据集中待探究的故事，使用 pandas 探索数据

    *   pandas 简介，pandas 简介-总结

        *   pandas 对数据可视化的好处，为何 pandas 专为数据可视化量身打造

        *   数据分类与测量，数据分类与测量

        *   将 Series 组合成 DataFrame，Series 组合成 DataFrame-总结





## 创建和保存 DataFrame
- 创建和保存 DataFrame-MongoDB

## DataFrame
- DataFrame-选择分组

## 与 Matplotlib 配合使用
- 启动交互式会话

## 与 gspread 数据配合使用
- 使用 Google 电子表格

## Panel (pandas), to_excel 方法
- Excel 文件

## 文本编辑器中的窗格（多个）
- 文本编辑利器

## 参数
- 函数

## parseInt 函数 (D3)
- 添加 DOM 元素

## 解析器
- JSON, JSON
- 读取 HTTP 响应返回的 HTML 文本, 使用 Requests 获取数据文件

## PATCH 方法 (HTTP)
- 向 API 发布数据

## 路径（地理路径，在 D3 中）
- 路径, 组合元素
- `path.centroid`方法, 添加值指示器

## 路径，在 SVG 中创建
- 路径

## 模式匹配
- 第一个 Scrapy 爬虫
- （另请参阅正则表达式）

## 模式匹配条件语句 (Python 3.10)
- 条件语句：if, else, elif, switch

## PEP (Python 增强提案), 版本 8
- 风格指南、PEP 8 和 use strict

## period_range 方法 (pandas)
- 使用 pyplot 的全局状态进行交互式绘图

## permutation 方法 (NumPy 随机模块)
- 移除重复项

## pip 安装程序
- Anaconda
- 将 Python 库安装到虚拟环境, 虚拟环境
- 安装 Requests 库, 使用 Requests 库获取 Web 数据
- `virtualenv`命令, 虚拟环境

## Pip Installs Python
- （参见`pip`安装程序）

## 管道 (Scrapy)
- 定义, Scrapy 管道
- 注册到项目的`settings.py`模块, Scrapy 管道
- 使用图像管道抓取图像, 使用管道抓取文本和图像
- 使用管道抓取文本和图像, 使用管道抓取文本和图像-总结
- 为多个爬虫指定管道, 为多个爬虫指定管道

## 像素，不同设备上的尺寸和密度
- CSS 样式

## 占位符
- 基本网页的元素, 带占位符的基本页面
- 用内容填充, 用内容填充占位符-用内容填充占位符
- 诺贝尔奖可视化中视觉元素的 HTML, HTML 骨架

## Plotly 图表库
- 第五部分：使用 D3 和 Plotly 可视化数据, 使用 Plotly 绘图-使用 Plotly 添加自定义控件
- 使用 Plotly 添加自定义控件, 使用 Plotly 添加自定义控件-使用 Plotly 添加自定义控件
- 基本图表, 基本图表
- 图表中的动态/交互元素, 使用 Plotly 绘图
- `graph-objects`, Plotly Graph-Objects
- 使用 Plotly 进行地图绘制, 使用 Plotly 进行地图绘制-使用 Plotly 进行地图绘制
- `Plotly Express`, Plotly Express
- 使用 Plotly 生成原生 JavaScript 图表, 使用 Plotly 生成原生 JavaScript 图表-获取 JSON 文件
- 将图表从 notebook 转移到 Web, 使用 Plotly 从 Notebook 到 Web-使用 Plotly 从 Notebook 到 Web
- 使用 JavaScript 和 HTML 的用户驱动 Plotly, 使用 JavaScript 和 HTML 的用户驱动 Plotly-总结
- 使用 Plotly 可视化数据, 第五部分：使用 D3 和 Plotly 可视化数据

## 使用 pandas 绘图
- 使用 pandas 绘图
- （另请参阅 Matplotlib）
- 图表类型, 使用 pandas 绘图

## PNG（便携式网络图形）格式
- 保存图表, 使用 Matplotlib 的静态图表

## pointer 方法 (D3)
- 构建简单工具提示

## polyfit 函数 (NumPy)
- 添加回归线

## SVG 图形中的多边形
- 线条、矩形和多边形

## 网页元素定位
- 带占位符的基本页面

## POST 方法 (HTTP)
- 使用 Python 消费 Web API 数据, 使用 Requests 消费 RESTful Web API, 向 API 发布数据

## 向 RESTful API 发布数据
- 向 API 发布数据

## 主键
- 创建数据库

## print 函数 (Python)，使用 logging 模块代替
- 字符串构造

## 投影（地图）
- 投影-投影, 添加值指示器
- 为路径设置投影, 路径

## 项目
- Web 可视化的项目目录, 组织文件
- 开始使用 Scrapy, 设置 Scrapy

## Promise.all 方法 (JavaScript)
- 准备就绪

## Promise (JavaScript)
- 传递数据文件

## 属性
- 使用 D3 获取 DOM 元素的属性, 使用选择集
- 使用 D3 设置 DOM 元素的属性, 使用选择集

## 原型，与类的比较
- 类和原型-实践中的差异

## PUT 方法 (HTTP)
- 使用 Python 消费 Web API 数据

## PyCharm IDE
- 集成开发环境

## PyDev IDE
- 集成开发环境

## pyplot 模块
- pyplot 和面向对象的 Matplotlib
- `figure`方法, 图形和面向对象的 Matplotlib
- 使用 pyplot 的全局状态进行交互式绘图, 使用 pyplot 的全局状态进行交互式绘图-图形和面向对象的 Matplotlib
- 设置图形尺寸, 设置图形尺寸





### M

*   与 NumPy 合并和导入，启动交互式会话

### P

*   Python，前言，Python 与 JavaScript 之间的语言学习桥梁

    *   数据处理，数据交付

    *   数据整理和数据可视化能力，技能，最终思考

    *   与 JavaScript 的差异，相似性与差异

    *   实践中与 JavaScript 的差异，实践中的差异-JavaScript 闭包与模块模式

        *   闭包，JavaScript 闭包与模块模式

        *   集合，集合

        *   枚举列表，枚举列表

        *   列表推导式，函数式数组方法与列表推导式

        *   使用 Python lambda 进行 map、reduce 和 filter，使用 Python 的 Lambda 进行 Map、Reduce 和 Filter

        *   方法链，方法链

        *   元组解包，元组解包

    *   语法上与 JavaScript 的差异，基础桥接工作-实践中的差异

        *   布尔值，布尔值

        *   驼峰命名法与下划线，驼峰命名法与下划线

        *   类与原型，类与原型-实践中的差异

        *   注释与文档字符串，注释与文档字符串

        *   条件语句（if, else, elif, switch），条件语句：if, else, elif, switch

        *   数据转换，简单示例，简单数据处理

        *   字典、对象、列表、数组，数据容器：字典、对象、列表、数组

        *   文件输入与输出，文件输入与输出

        *   函数，函数

        *   导入模块，包括脚本，导入模块，包括脚本

        *   迭代，for 循环与函数式替代方案，迭代：for 循环与函数式替代方案

        *   保持命名空间整洁，保持命名空间整洁

        *   有意义的空白符与花括号，有意义的空白符与花括号

        *   字符串构造，字符串构造

        *   字符串与数字，字符串与数字

        *   风格指南，PEP 8 和 use strict，风格指南，PEP 8 和 use strict

    *   数据处理和可视化的未来进展，未来进展

    *   安装库，Python-JavaScript

    *   集成开发环境，集成开发环境

    *   与代码交互，与代码交互-JavaScript

    *   网络分析库，可视化社交媒体网络

    *   机器学习可视化库，机器学习可视化

    *   读写数据，使用 Python 读写数据-总结

        *   CSV、TSV 和行列数据格式，CSV、TSV 和行列数据格式-CSV、TSV 和行列数据格式

        *   处理日期、时间和复杂数据，处理日期、时间和复杂数据-处理日期、时间和复杂数据

        *   JSON，JSON-处理日期和时间

        *   MongoDB，MongoDB-处理日期、时间和复杂数据

        *   在关键数据存储库之间传递数据，传递数据

        *   SQL，SQL-使用 Dataset 简化 SQL

        *   处理系统文件，处理系统文件

    *   读写关键数据格式，第一部分：基础工具包

    *   与 JavaScript 的相似性，相似性与差异

    *   文本编辑器，文本编辑利器

    *   Python 与 JavaScript 基本操作转换速查表，速查表

    *   版本 3，Python

*   Python 增强提案（PEP），版本 8，风格指南，PEP 8 和 use strict

*   `python-js-viz`目录，虚拟环境

### Q

*   Qt 控制台 IPython，启动交互式会话

*   定量尺度，定量尺度

    *   线性，定量尺度

    *   类型，定量尺度

*   查询数据库

    *   MongoDB，在 Python 中查询，MongoDB

    *   使用 SQLAlchemy 查询基于文件的 SQLite 数据库，查询数据库

### R

*   单选按钮，在 D3 可视化中连接到菜单栏，连接指标单选按钮

*   `random`方法（NumPy），创建数组

*   `random`模块（NumPy），移除重复项

*   `range`函数（Python），函数式数组方法与列表推导式

*   `range`方法（D3），序数尺度

*   `rangeRound`方法（D3），序数尺度

*   `rangeRoundBands`方法（D3），尺度

*   `rangeRoundPoints`方法（D3），尺度

*   范围

    *   在 D3 中为尺度更改范围，导致坐标轴平滑过渡，坐标轴与标签

    *   D3 诺贝尔奖条形图，使用 D3 的尺度进行衡量

    *   单个诺贝尔奖的 D3 可视化，尺度

    *   固定范围，用于 D3 条形图坐标轴，坐标轴与标签

    *   在 D3 尺度中从输入域到输出范围的映射，使用 D3 的尺度进行衡量

    *   D3 中的序数尺度，序数尺度

    *   为 D3 条形图 x 轴设置范围，序数尺度

*   `rcParams`变量（pyplotlib），配置 Matplotlib

*   `re`模块（Python），第一个 Scrapy 爬虫

*   `ready`函数（JavaScript），准备就绪





### 记录，数组，将 JSON DataFrame 存储为，JSON

### SVG 中的矩形，线条、矩形和多边形

### Python 列表推导式中的递归控制结构，函数式数组方法与列表推导式

### reduce 方法（JavaScript），函数式数组方法与列表推导式

### reduce 方法（Python），使用 Python Lambda 的 Map、Reduce 和 Filter

### 正则表达式（参见正则表达式）

### 回归图（regplots），FacetGrids

### Matplotlib 散点图中的回归线，添加回归线

### 正则表达式，第一个 Scrapy 爬虫

*   为 pandas DataFrame 中的替换操作构造正则表达式，替换字符串
*   网络爬虫中的模式匹配，第一个 Scrapy 爬虫
*   在 Beautiful Soup 的 lxml 解析器中使用，选择标签
*   在 xpath 选择器中使用，使用管道抓取文本和图像

### reindex 方法（DataFrame），删除重复项

### 相对导入（Python），导入模块，包括脚本

### 相对 xpath，使用其进行选择，使用相对 Xpath 进行选择

### 远程图像或资源，在 Matplotlib 静态图表中使用，使用远程图像或资源

### remove 方法（D3），使用数据更新 DOM，使用数据更新 DOM

### render_template 方法，使用 Flask 提供数据

### 请求（Scrapy），链式调用，生成请求-Scrapy 管道

### Requests 库，使用 Requests 库获取网络数据-使用 Requests 获取数据文件

*   使用其消费 RESTful API，使用 Requests 消费 RESTful Web API-使用 Requests 消费 RESTful Web API
    *   从 OECD API 获取国家数据，获取诺贝尔数据可视化所需的国家数据
    *   获取带参数的 URL，OECD API，使用 Requests 消费 RESTful Web API
*   使用其获取数据文件，使用 Requests 获取数据文件-使用 Requests 获取数据文件
*   安装，使用 Requests 库获取网络数据
*   requests-cache 插件，缓存网页

### 响应（HTTP），使用 Requests 获取数据文件

*   示例 200 OK 响应中的信息，使用 Requests 获取数据文件

### 响应式网页设计（RWD），选择视觉元素

### REST 国家，获取诺贝尔数据可视化所需的国家数据

### RESTful API，使用 Python 消费来自 Web API 的数据，使用 Flask 实现 RESTful 数据

*   使用 Requests 库消费，使用 Requests 消费 RESTful Web API-使用 Requests 消费 RESTful Web API
*   使用 Flask 创建，使用 Flask 实现 RESTful 数据-总结，第四部分：交付数据
    *   添加路由，添加我们的 RESTful API 路由-向 API 发布数据
    *   创建数据库，创建数据库
    *   使用 Heroku 远程部署 API，使用 Heroku 远程部署 API-使用 JavaScript 消费 API
    *   使用 MethodViews 扩展 API，使用 MethodViews 扩展 API-使用 MethodViews 扩展 API
    *   Flask RESTful 数据服务器，一个 Flask RESTful 数据服务器-使用 marshmallow 进行序列化
    *   数据分页返回，对数据返回进行分页-对数据返回进行分页
    *   相关工具，RESTful 工作的工具
*   使用 Flask 创建，第四部分：交付数据

### 恒向线，投影

### 旋转

*   对 SVG 文本应用旋转变换，文本
*   SVG 中的 rotate 操作，缩放和旋转

### 路由

*   为 RESTful API 添加路由，添加我们的 RESTful API 路由-向 API 发布数据
*   在 RESTful API 中使用 MethodViews，使用 MethodViews 扩展 API

### 行

*   DataFrame，行和列
*   pandas 索引，索引与 pandas 数据选择
*   使用 pandas 从数据中删除，删除行
*   使用数组切片在 DataFrame 中选择多行，选择多行

### 运行可视化应用，运行诺贝尔奖可视化应用

### RWD（响应式网页设计），选择视觉元素

## S

### scale 方法（D3 投影），投影

### scaleBand（D3），序数比例尺

### 比例尺（D3），使用 D3 比例尺进行度量-序数比例尺，比例尺

*   序数，序数比例尺
*   定量，定量比例尺
*   sqrt，更新地图

### 缩放

*   对 SVG 文本应用缩放变换，文本
*   SVG 中的 scale 操作，缩放和旋转

### 散点图（Matplotlib），散点图-添加回归线

*   添加回归线，添加回归线
*   调整点的大小和颜色，散点图
*   使用 FacetGrids，FacetGrids

### 散点图矩阵，PairGrids

### 模式

*   数据库
    *   使用 SQLAlchemy 创建，定义数据库表
    *   MongoDB 与，MongoDB
    *   无模式 NoSQL 数据库，使用 Dataset 简化 SQL
*   在 marshmallow 中的使用，使用 marshmallow 进行序列化

### scikit-learn，机器学习可视化

### SciPy 库（Python），NumPy 简介，机器学习可视化





*   数据抓取，第二部分：获取数据，抓取数据-获取 Beautiful Soup 对象，第二部分：获取数据

    *   Beautiful Soup 和 lxml 抓取工具，Beautiful Soup 和 lxml

    *   使用 Scrapy 进行重量级抓取（参见 Scrapy）

    *   抓取的原因，为什么我们需要抓取

    *   抓取初探，获取诺贝尔奖得主数据，第一次抓取尝试

    *   抓取诺贝尔奖得主的国籍，抓取得主的国籍

    *   使用 Beautiful Soup，获取 Beautiful Soup 对象

*   Scrapy，使用 Scrapy 进行重量级抓取-总结

    *   关于，使用 Scrapy 进行重量级抓取

    *   链接请求与生成数据，链接请求与生成数据-Scrapy 管道

        *   缓存网页，缓存页面

        *   生成请求，生成请求-Scrapy 管道

    *   确定目标，确定目标-使用 Xpath 定位 HTML

    *   第一个 Scrapy 爬虫，第一个 Scrapy 爬虫-第一个 Scrapy 爬虫

    *   管道，Scrapy 管道

    *   抓取诺贝尔奖得主的个人传记页面，抓取个人传记页面-抓取个人传记页面

    *   使用管道抓取文本和图像，使用管道抓取文本和图像-总结

        *   为多个爬虫指定管道，为多个爬虫指定管道

    *   设置，设置 Scrapy

    *   使用 xpaths 定位 HTML，使用 Xpath 定位 HTML-使用相对 Xpath 进行选择

        *   使用相对 xpaths 进行选择，使用相对 Xpath 进行选择

        *   使用 Scrapy shell 测试 xpaths，使用 Scrapy Shell 测试 Xpath

*   屏幕尺寸，使 Matplotlib 静态图表适应，适应屏幕尺寸

*   script 标签，内容分发网络

    *   使用其导入第三方库，导入模块，包括脚本

*   SDMX 格式，使用 Requests 消费 RESTful Web API

*   seaborn 库，seaborn-PairGrids

    *   distplot，获奖时的年龄

    *   FacetGrids，FacetGrids-FacetGrids

    *   heatmap，奖项分布的历史趋势

    *   PairGrids，PairGrids-PairGrids

    *   图表主题，开始探索

    *   violin plot，获奖时的年龄

*   select 方法 (D3)，使用选择集

*   selectAll 方法 (D3)，使用选择集

*   选择标签 (Beautiful Soup)，选择标签-抓取得主的国籍

    *   缓存网页，缓存网页

    *   创建选择模式，构建选择模式-构建选择模式

    *   抓取诺贝尔奖得主的国籍，抓取得主的国籍

*   选择集 (D3)，使用选择集-使用选择集

*   选择器 (xpath)，使用相对 Xpath 进行选择

    *   为传记抓取构建，使用管道抓取文本和图像

*   self (Python)，类与原型

    *   与 this (JavaScript) 对比，类与原型

*   使用 marshmallow 进行序列化，使用 marshmallow 进行序列化

*   Series (pandas)

    *   更改，方法，索引与 pandas 数据选择

    *   转换为 DataFrames，Series 转换为 DataFrames-总结

    *   访问行/成员的方法，iloc 和 loc，索引与 pandas 数据选择

    *   sort 方法，数据排序

    *   str 成员和字符串方法，替换字符串

*   提供数据，提供数据

*   会话 (数据库)，使用会话添加实例

*   shape (NumPy 数组)，NumPy 数组

*   shapefiles，可用地图

*   shell (Scrapy)，使用其测试 xpaths，使用 Scrapy Shell 测试 Xpath

*   单行服务器，提供数据，提供数据文件

*   单页应用程序 (SPAs)，单页应用，提供数据

*   倾斜 (在 SVG 中)，缩放与旋转

*   切片数组，数组索引与切片

*   SOAP API，使用 Python 消费 Web API 数据

*   社交媒体网络，可视化，可视化社交媒体网络

*   软制表符，显著空白与花括号

*   sort 方法 (JavaScript Array)，数据嵌套

*   数据排序，数据排序

*   Sources 标签页 (Chrome DevTools)，Sources 标签页

*   SPAs（参见单页应用程序）

*   爬虫 (Scrapy)，第一个 Scrapy 爬虫-第一个 Scrapy 爬虫

    *   为多个爬虫指定管道，为多个爬虫指定管道

*   展开运算符 (…​) 在 Java Script 中，元组解包，获取 JSON 文件

*   SQL，第一部分：基础工具包

    *   在 DataFrames 中加载和保存，SQL

    *   使用 Python 读写，SQL-使用 Dataset 更轻松地操作 SQL

    *   SQLAlchemy 和 SQLite，前言

    *   使用 Dataset 操作数据库，使用 Dataset 更轻松地操作 SQL

    *   将 DataFrames 写入 SQLite 数据库，SQL

*   SQLAlchemy，数据库，SQL-查询数据库





*   通过会话添加实例，通过会话添加实例
*   创建数据库引擎，创建数据库引擎
*   为 RESTful API 创建 SQLite 数据库，创建数据库
*   定义数据库表，定义数据库表
*   数据分页返回，数据分页返回
*   查询数据库，查询数据库
*   SQLite，数据库
    *   基于文件的数据库，创建数据库引擎
    *   将清洗后的数据集保存到，保存清洗后的数据集
*   平方根刻度，更新地图
*   堆叠条形图，条形图
*   堆叠条形，历史趋势
*   静态数据，提供，提供数据文件
*   static/libs 目录，本地安装库
*   状态码（HTTP），使用 Requests 获取数据文件
*   StreamListener 类（Tweepy），使用 Tweepy 调用 Twitter API
*   流（Twitter），使用 Tweepy 调用 Twitter API
*   StringIO 模块（Python），CSV
*   字符串
    *   在 Python 中使用 join 连接，处理系统文件
    *   在 JavaScript 与 Python 中的构造方式，字符串构造
    *   将 Python 日期时间转换为，处理日期、时间和复杂数据
    *   Python 与 JavaScript 中的差异，字符串与数字
    *   空字符串，在 pandas DataFrame 中替换为 NaN，替换字符串
    *   Series 的 str 成员及其字符串方法，替换字符串
*   stroke 属性（SVG），应用 CSS 样式，路径
*   stroke-width 属性（SVG），应用 CSS 样式
*   strptime 方法（Python），处理日期和时间
*   样式指南，Python 与 JavaScript，样式指南、PEP 8 和 use strict
*   style 方法（D3），添加 DOM 元素
*   样式
    *   作为 SVG 标签的属性进行设置，应用 CSS 样式
    *   使用 CSS 在 SVG 元素上设置，应用 CSS 样式
*   子图（Matplotlib），坐标轴和子图，历史趋势
    *   在条形图中的使用，条形图
*   sum 语句（Python），函数式数组方法和列表推导式
*   SVG（可缩放矢量图形），第一部分：基础工具包，用内容填充占位符，可缩放矢量图形-总结
    *   为元素应用 CSS 样式，应用 CSS 样式
    *   与 canvas 元素结合使用的优势，用内容填充占位符
    *   用于 D3 可视化单个诺贝尔奖的图表组，构建框架
    *   其中的圆形，圆形
    *   元素属性和特性，应用 CSS 样式
    *   Matplotlib 图表的文件格式，保存图表
    *   在 D3 中创建图表的框架，添加 DOM 元素
    *   g（组）元素，`<g>` 元素
    *   获取元素边界框的尺寸，添加 DOM 元素
    *   可视化元素组，使用组
    *   JavaScript 化的，JavaScript 化的 SVG
    *   将所有现有条形数据连接到 SVG rect 元素，使用数据更新 DOM
    *   分层和透明度，分层和透明度
    *   线条、矩形和多边形，应用 CSS 样式
    *   D3 中的路径生成器，路径
    *   其中的路径，路径
    *   缩放和旋转元素，缩放和旋转
    *   文本，文本
*   svg canvas 元素，添加 DOM 元素
*   switch 语句（JavaScript），条件语句：if、else、elif、switch
*   语法高亮，文本编辑利器
*   sys.path（Python），导入模块，包括脚本

## T

*   制表符分隔值（TSV）文件，CSV、TSV 和行列数据格式
*   table 标签（HTML），标记内容
*   表（数据库），使用 SQLAlchemy 定义，定义数据库表
*   文本编辑器中的标签页（多个），文本编辑利器
*   tail 方法（DataFrame），检查数据
*   使用 Jinja2 进行模板化，使用 Flask 提供数据
*   终端，工具准备，终端或命令提示符
*   文本
    *   使用 D3 获取 DOM 元素的文本，使用选择集
    *   在 SVG 中处理文本，文本
    *   HTTP 请求返回的文本，使用 Requests 获取数据文件
    *   使用 D3 设置 DOM 元素的文本内容，使用选择集
    *   Matplotlib 图中的标题和坐标轴标签，标题和坐标轴标签
*   用于 Web 开发的文本编辑器，文本编辑利器
*   text-anchor 属性（SVG），文本
*   this 关键字（JavaScript），类和原型，更新地图
    *   与 self（Python）的对比，类和原型
*   三维数组（NumPy），NumPy 数组
*   ticks 方法（D3），坐标轴和标签
*   tight_layout 方法（Matplotlib），标题和坐标轴标签
*   时间
    *   格式，处理日期、时间和复杂数据
        *   （另见日期和时间）
*   时区，处理日期、时间和复杂数据
*   时间线，按年份划分的诺贝尔奖获得者，按年份划分的奖项
*   工具
    *   数据可视化基础工具包，第一部分：基础工具包
    *   Web 开发中的工具迷思，IDE、框架和工具的迷思
*   工具提示
    *   用于诺贝尔奖地图，显示选定诺贝尔奖国家的地图





### D3 地图的简单工具提示
*   构建简单工具提示-更新地图

### TopoJSON
*   D3 的地图数据格式
    *   关于，TopoJSON-TopoJSON
    *   将地图转换为，将地图转换为 TopoJSON

### topojson 客户端库 (D3)
*   D3 Geo、投影和路径

### to_datetime 方法 (pandas)
*   处理时间和日期，开始探索
    *   coerce 参数，处理时间和日期
    *   引发 ValueError，处理时间和日期

### to_filter 方法 (SQLAlchemy)
*   添加我们的 RESTful API 路由

### 事务 (数据库)
*   使用 Dataset 更轻松地处理 SQL

### 过渡
*   数据可视化中的动画，显示各国获奖者数量的条形图
*   D3，过渡-总结
    *   改进可视化个人诺贝尔奖图表中的过渡，使用嵌套数据连接添加获奖者
    *   更新地图，更新地图

### translate 方法 (D3 投影)
*   投影

### 透明度 (SVG 元素)
*   分层和透明度

### 格子图绘制
*   （参见 FacetGrids）

### 真或假 (布尔值)
*   布尔值

### try-except 块 (Python)
*   处理时间和日期

### TSV (制表符分隔值) 文件
*   CSV、TSV 和行列数据格式

### 元组
*   数据容器：字典、对象、列表、数组
    *   元组解包，元组解包

### tween 方法 (D3)
*   过渡

### Tweepy 库，使用 Twitter API
*   使用 Tweepy 调用 Twitter API-抓取数据

### 二维数组 (NumPy)
*   NumPy 数组

### type 函数
*   查找混合类型

### type 对象 (GeoJSON)
*   GeoJSON

## U

### 下划线 (_)
*   Python 特殊方法名中的双下划线，类和原型
*   Python 变量名中的下划线，驼峰命名法与下划线命名法

### Underscore 库 (JavaScript)
*   Underscore

### updateList 方法 (D3)
*   构建列表

### 更新
*   对诺贝尔奖网页可视化的数据驱动更新，数据驱动更新-使用 Crossfilter 过滤数据
*   在 D3 中更新地图，更新地图
*   更新可视化个人诺贝尔奖的 D3 条形图，更新条形图
*   使用工具提示更新 D3 地图，更新地图
*   在 D3 可视化中更新诺贝尔奖获奖者列表，更新获奖者列表
*   更新 D3 中的条形图，更新条形图
*   使用 D3 通过数据更新 DOM，使用数据更新 DOM-使用数据更新 DOM
*   通过使用 D3 将数据绑定/连接到 DOM 元素来更新网页，利用 D3 的数据绑定/连接功能

### URL 查询字符串
*   添加我们的 RESTful API 路由

### URL，使用 Request 获取带参数的
*   使用 Requests 消费 RESTful Web API

### 请求头中的 User-Agent
*   获取诺贝尔数据可视化的国家数据

### UTC (协调世界时)
*   处理日期、时间和复杂数据，开始探索

## V

### 值指示器，添加到 D3 地图
*   添加值指示器-添加值指示器

### ValueError
*   处理时间和日期

### var 关键字 (JavaScript)
*   保持命名空间整洁
    *   使用 var 声明变量，使用 let 或 var 声明变量

### JavaScript 中的变量提升
*   使用 let 或 var 声明变量

### 变量
*   赋值，使用布尔运算符，布尔值
*   在 JavaScript 中使用 let 或 var 声明，使用 let 或 var 声明变量
*   JavaScript 和 Python 中的变量名，驼峰命名法与下划线命名法
*   在元组解包中交换变量，元组解包

### pandas 中的视图与副本
*   删除重复项

### 小提琴图
*   获奖时的年龄
    *   使用 Plotly JavaScript，使用 Plotly 的原生 JavaScript 图表

### 虚拟环境
*   虚拟环境
    *   激活，虚拟环境

### 视觉元素，选择
*   选择视觉元素

### Visual Studio Code (VSCode)
*   集成开发环境，IDE、框架和工具的迷思

### VSCode
*   （参见 Visual Studio Code）

## W

### Web API
*   使用库访问，使用库访问 Web API-抓取数据
    *   Google 电子表格，使用 Google 电子表格-使用 Tweepy 调用 Twitter API
    *   使用 Tweepy 调用 Twitter API，使用 Tweepy 调用 Twitter API-抓取数据
*   使用 Python 消费来自 Web API 的数据，使用 Python 消费 Web API 数据-获取诺贝尔数据可视化的国家数据
    *   使用 Requests 消费 RESTful API，使用 Requests 消费 RESTful Web API-使用 Requests 消费 RESTful Web API

### 网页浏览器
*   控制台，用于尝试 JavaScript 代码，JavaScript
*   开发工具，工具准备，带开发工具的浏览器
*   浏览器中的 JavaScript，相似之处与不同之处

### Web 开发 (webdev)
*   Web 开发入门，第一部分：基础工具包
    *   构建网页，构建网页-Chrome DevTools
        *   CSS，CSS-CSS
        *   数据，数据
        *   HTML 骨架，HTML 骨架
        *   JavaScript，JavaScript




### X

*   `x-scale`，为条形图设置定义域和范围，序数比例尺

*   `xlrd` 模块 (Python)，Excel 文件

*   XML，使用 Python 消费 Web API 数据

*   XML-RPC，使用 Python 消费 Web API 数据

*   `xpath`，Beautiful Soup 和 lxml

    *   获取 Wikidata 属性的 `xpath`，抓取个人传记页面

    *   获取用于抓取目标的 `xpath`，使用管道抓取文本和图像

    *   使用 `xpath` 定位 HTML，使用 Xpath 定位 HTML-使用相对 Xpath 进行选择

        *   使用相对 `xpath` 进行选择，使用相对 Xpath 进行选择

        *   使用 Scrapy shell 测试 `xpath`，使用 Scrapy Shell 测试 Xpath

### Z

*   `zeros` 方法 (NumPy)，创建数组

# 关于作者

**Kyran Dale** 是一位经验丰富的程序员、前研究科学家、业余黑客、独立研究员、偶尔的企业家、越野跑者和不断进步的爵士钢琴家。在担任研究科学家的 15 年里，他编写了大量代码，学习了许多库，并最终确定了一些最喜欢的工具。如今，他发现 Python、JavaScript 和一点 C++ 足以解决大多数问题。他专注于具有算法倾向的快速原型设计和可行性研究，但也乐于构建很酷的东西。

# 版权页

*Data Visualization with Python and JavaScript* 封面上的动物是蓝带蜂（*Amegilla cingulata*）、兰花蜂（*Euglossini* 族）和蓝木蜂（*Xylocopa caerulea*）。蜜蜂对农业至关重要，因为它们在采集花粉和花蜜的同时，也为农作物和其他开花植物授粉。

蓝带蜂原产于澳大利亚，栖息地包括林地、石楠地和城市地区。顾名思义，其独特的身体特征是腹部上的虹彩蓝色条纹：雄性有五条，雌性有四条。这些蜜蜂进行所谓的“嗡嗡授粉”，即利用振动来抖落花粉。这个物种可以以惊人的每秒 350 次的频率振动花朵。包括番茄在内的许多植物都以这种方式授粉最为有效。

兰花蜂是一种色彩鲜艳的昆虫，发现于中美洲和南美洲的雨林中。它们拥有闪亮的金属色泽，呈现出鲜艳的绿色、蓝色、金色、紫色和红色。它们的长舌头几乎有身体的两倍长。雄性兰花蜂有特化的腿，上面有小凹槽，可以收集和储存芳香化合物，然后在稍后释放（可能是在求偶展示中）。几种兰花将花粉藏在一个特定的位置，并用一种吸引雄性兰花蜂的气味做标记，因此完全依赖这个物种进行授粉。



蓝色木蜂是一种大型昆虫（平均体长 0.91 英寸），全身覆盖着浅蓝色绒毛。它们广泛分布于东南亚、印度和中国。之所以得名，是因为几乎所有种类都在枯木、竹子或人造建筑的木材中筑巢。它们通过振动身体并用下颚刮擦木材来钻孔（然而，木蜂以花蜜为食；它们钻过的木材会被丢弃）。它们是独居昆虫，因此不会形成大型群体，但多个个体在同一区域筑巢的情况是可能的。

封面插图由 Karen Montgomery 绘制，基于《*Insects Abroad*》中的一幅古董线刻版画。封面字体为 Gilroy Semibold 和 Guardian Sans。正文字体为 Adobe Minion Pro；标题字体为 Adobe Myriad Condensed；代码字体为 Dalton Maag 的 Ubuntu Mono。
