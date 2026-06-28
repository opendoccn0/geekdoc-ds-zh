# Python 与 JavaScript 数据可视化：数据抓取、清洗、探索与转换指南（第2版）








如何将原始、未经处理的数据转化为动态交互式的Web可视化？在这本实用书籍中，作者Kyran Dale向数据科学家和分析师——以及Python和JavaScript开发者——展示了如何为这项任务创建理想的工具链。通过引人入胜的示例和分享来之不易的最佳实践，本指南教你如何利用顶尖的Python和JavaScript库。

Python提供了强大、成熟的库用于抓取、清洗和处理数据。在编程Web可视化方面，JavaScript是最佳语言。这两种语言完美互补，帮助你创建现代的Web可视化工具链。本书将带你入门。

> “Kyran的书包含了丰富的信息，涵盖了从D3.js的细节到构建一个由定制交互式仪表板消费的数据库支持API。可以肯定地说，你会从这本书中学到大量的东西！”

—Peter Cook
*《D3从入门到精通》作者*

- **你将学会如何：**
  - 使用网络爬虫或Web API获取数据（Requests、Scrapy、Beautiful Soup）
  - 使用NumPy生态系统中的Python重量级数据处理库（包括使用pandas、Matplotlib和Seaborn的Jupyter笔记本）清洗和处理数据
  - 通过静态文件或轻量级Python服务器（一个Flask RESTful API）将数据传输到浏览器
  - 掌握足够的Web开发技能（HTML、CSS、JavaScript），以便在网络上可视化你的数据
  - 使用你挖掘和精炼的数据创建网页图表和可视化（Plotly、D3）

Kyran Dale是一位职业程序员、前研究科学家、业余黑客、独立研究员，偶尔也是一名企业家。在作为研究科学家的15余年里，他编写了大量代码，学习了许多库，并最终选定了一些喜爱的工具。Kyran发现Python、JavaScript以及一点C++足以解决大多数问题。

### 第二版











## **第二版修订历史**




























































# 前言

本书的首要目标是描述一个正在互联网时代崭露头角、日益占据主导地位的数据可视化工具链。该工具链的指导原则是：无论你从数据中挖掘出何种富有洞见的精华，都值得在网页浏览器中拥有其一席之地。在网络上，你可以轻松选择将数据可视化分享给少数特定人群（通过身份验证或限制在本地网络），或是全世界。这是互联网的核心理念，也是数据可视化正迅速拥抱的方向。这意味着数据可视化的未来离不开 JavaScript，它是浏览器中唯一的“一等公民”语言。但 JavaScript 尚未具备处理原始数据所需的数据处理栈，这意味着数据可视化不可避免地成为一项多语言协作的任务。我希望本书能佐证我的一个信念：Python 是 JavaScript 独占浏览器可视化领域的天然互补语言。

尽管本书篇幅宏大的事实此刻正由作者最深刻地体会着，但它不得不进行大量的取舍，排除了许多非常酷的 Python 和 JavaScript 数据可视化工具，而专注于提供最佳构建模块的工具。我未能涵盖的辅助库数量之多，反映了 Python 和 JavaScript 数据科学生态系统的巨大活力。即使在撰写本书期间，出色的 Python 和 JavaScript 新库也不断涌现，且这种势头仍在持续。

所有的数据可视化本质上都是转换性的。展示从数据集的一种呈现形式（HTML 表格和列表）到一个更现代、引人入胜、交互性强、且本质上基于浏览器的形式的旅程，为在实际工作场景中介绍关键的数据可视化工具提供了一个很好的方式。挑战在于如何将一个基本的维基百科诺贝尔奖得主列表，转换成一个现代的、交互式的、基于浏览器的可视化作品。因此，同一数据集以一种更易访问、更吸引人的形式呈现出来。

从原始数据到相当丰富、由用户驱动的可视化这一旅程，指导了我们对尖端工具的选择。首先，我们需要获取数据集。通常这由同事或客户提供，但为了增加挑战性并在此过程中学习一些至关重要的数据可视化技能，我们将学习如何使用 Python 强大的 Scrapy 库从网络（维基百科的诺贝尔奖页面）*抓取*数据集。这个未经处理的数据集随后需要被精炼和探索，而这方面的生态系统，Python 的 pandas 可谓无出其右。在 Jupyter notebook 的驱动下，并得到 Matplotlib 的支持，pandas 正日益成为这类数据深度挖掘工作的黄金标准。清理后的数据被存储起来（使用 SQLAlchemy 和 SQLite 存入 SQL 数据库）并经过探索后，精选出的数据故事便可以可视化了。我介绍了如何使用 Matplotlib 和 Plotly 将静态和动态图表从 Python 嵌入到网页中。但若要追求更宏大的目标，Web 端最卓越的数据可视化库当属基于 JavaScript 的 D3。我们涵盖了 D3 的核心内容，并运用它们来制作我们展示的诺贝尔数据可视化作品。

本书是构成一个工具链的工具集合，以诺贝尔奖可视化的创建作为贯穿始终的叙事线索。你应该能够在需要时查阅相关章节；本书的不同部分是自成体系的，以便你在需要时能够快速复习所学内容。

本书分为五个部分。第一部分介绍基础的 Python 和 JavaScript 数据可视化工具包，接下来的四部分则展示如何获取原始数据、清理数据、探索数据，最后将其转换为现代的网页可视化。现在，我们来总结每个部分的关键要点。

## 第一部分：基础工具包

我们的基础工具包包括：

-   Python 和 JavaScript 之间的语言学习桥梁。这旨在平滑两种语言之间的过渡，强调它们的诸多相似之处，并为现代数据可视化的双语处理过程铺平道路。随着最新 JavaScript¹ 的出现，Python 和 JavaScript 有了更多共同点，使得两者之间的切换压力大大减小。
-   能够轻松读取和写入关键数据格式（例如 JSON 和 CSV）以及数据库（SQL 和 NoSQL）是 Python 的一大优势。我们看到在 Python 中传递数据是多么容易，可以轻松转换格式和更改数据库。数据的这种流畅流动是任何数据可视化工具链的主要润滑剂。
-   我们涵盖了开始制作现代、交互式、基于浏览器的数据可视化所需的基本网络开发技能。通过专注于单页应用的概念，而非构建完整的网站，我们最大限度地减少了传统的网络开发工作，而将重点放在为你的视觉创作编程上。



## 第二部分：获取你的数据

在本书的这一部分，我们将探讨如何使用Python从网络获取数据，假设数据可视化工作者没有获得一份干净、整洁的数据文件：

- 如果你运气好，一份易于使用的干净文件（即JSON或CSV格式）会出现在一个公开的URL上，只需一个简单的HTTP请求即可获取。或者，你的数据集可能有一个专用的Web API，运气好的话会是一个RESTful API。例如，我们将研究如何使用Twitter API（通过Python的Tweepy库）。我们还将了解如何使用Google电子表格，这是数据可视化领域广泛使用的数据共享资源。
- 当感兴趣的数据以人类可读的形式存在于网络上时，事情会变得更复杂，通常这些数据存在于HTML表格、列表或分层内容块中。在这种情况下，你不得不诉诸于网络爬虫，获取原始HTML内容，然后使用解析器来提取其嵌入的内容。我们将看到如何使用Python的轻量级Beautiful Soup爬虫库，以及功能更强大、更重量级的Scrapy——Python爬虫领域中最大的明星。

# 第三部分：使用pandas清洗和探索数据

在本部分，我们将动用Python强大的可编程电子表格工具pandas，来解决数据集的清洗和探索问题。首先，我们将看到pandas如何作为Python NumPy生态系统的一部分，利用非常快速、强大的底层数组处理库的威力，同时使其易于访问。重点在于使用pandas来清洗和探索我们的诺贝尔奖数据集：

- 大多数数据，即使是来自官方Web API的数据，都是“脏”的。使其干净可用将占用你作为数据可视化工作者远比你预期更多的时间。以诺贝尔奖数据集为例，我们将逐步清洗它，查找可疑的日期、异常的数据类型、缺失字段，以及所有在探索数据并将其转换为可视化之前需要清理的常见“污垢”。
- 手握我们尽可能清洗干净的诺贝尔奖数据集后，我们将看到使用pandas和Matplotlib交互式地探索数据是多么容易，可以轻松创建内联图表，以各种方式切片数据，总体上把握其特性，同时寻找那些你希望通过可视化呈现的有趣“金块”。

## 第四部分：交付数据

在本部分，我们将看到使用Flask创建一个最小的数据API是多么容易，从而以静态和动态的方式将数据交付到Web浏览器：

首先，我们将了解如何使用Flask提供静态文件服务，然后如何构建你自己的基础数据API，从本地数据库提供数据服务。Flask的极简主义允许你在你的Python数据处理成果与最终在浏览器上可视化之间，创建一个非常轻薄的数据服务层。

开源软件的美妙之处在于，你经常可以找到健壮、易用的库来比你自己更好地解决问题。在本部分的第二章中，我们将看到使用一流的Python（Flask）库来构建一个健壮、灵活的RESTful API，准备在线提供你的数据，是多么容易。我们还将介绍使用Heroku（Python爱好者们的最爱）轻松在线部署这个数据服务器。

# 第五部分：使用D3和Plotly可视化你的数据

在本部分的第一章中，我们将看到如何将pandas驱动探索的成果，以图表或地图的形式，放到它们应有的地方——网络上。Matplotlib可以生成出版物标准的静态图表，而Plotly则为数据可视化带来了用户控件和动态图表。我们将看到如何直接从Jupyter notebook中取出一个Plotly图表并将其放入网页。

本书涵盖D3的部分可能是最具挑战性的，但你最终很可能会被雇用来构建它所能产生的那种多元素可视化作品。D3的乐趣之一在于可以轻松在线找到[海量的示例](huge number of examples)，但其中大多数只展示了单一技术，很少有展示如何协调多个视觉元素的。在这些D3章节中，我们将看到当用户过滤诺贝尔奖数据集或更改获奖指标（绝对值或人均值）时，如何同步更新一个时间线（展示所有诺贝尔奖）、一个地图、一个条形图和一个列表。

掌握本章节中展示的核心主题，应该能让你释放想象力，通过实践来学习。我建议选择一些你熟悉或喜爱的数据，并围绕它设计一个D3作品。

### 第二版

当O'Reilly给我机会撰写本书第二版时，我有点犹豫。第一版最终比预期的要厚，更新和扩充它可能是一项巨大的工作。然而，在回顾了所涵盖库的状况以及Python和JavaScript数据可视化生态系统的变化后，很明显，大多数使用的库（例如Scrapy、NumPy、pandas）仍然是可靠的选择，只需要相当小的更新。

D3是变化最大的库，但这些变化使得D3既更容易使用，也更容易教授。JavaScript模块也已经稳固，使得代码更简洁，也更符合Python爱好者的习惯。

有几个Python库似乎不再是可靠的选择，还有一两个已被弃用。第一版相当广泛地讨论了MongoSQL这个NoSQL数据库。我现在认为，对于数据可视化工作，传统的SQL数据库更合适，而基于文件的、无服务器的轻量级SQLite，如果确实需要数据库的话，代表了数据可视化的一个甜蜜点。

我没有选择用另一个Python库来替代已弃用的RESTful数据服务器，而是认为从零开始构建一个简单的服务器将特别有指导意义，可以展示一些出色的Python库的使用，例如marshmallow，它在许多数据可视化场景中都很有用。

考虑到可用于更新本书的时间，我决定使用第一本书的数据集来演示使用Matplotlib和pandas进行探索和分析，并专注于将所有库更新到它们当前的（截至2022年中）版本。这样就有时间投入到新材料上，最主要的是一个专门介绍Python Plotly库的章节，它允许你轻松地将探索性工作从Jupyter notebook转移到具有用户交互功能的Web演示中。这种方法的一个特别优势是提供了Mapbox地图，这是一个丰富的地图生态系统。

第二版的主要目标是：

- 将所有库更新到最新版本。
- 移动和/或替换那些没有经受住时间考验的库。
- 根据Python和JavaScript数据可视化快速发展的世界变化，增加一些新材料。

我认为，数据可视化工具链的比喻仍然有效，从原始的、未处理的网络数据，经过探索性的、数据可视化驱动的分析，到精致的Web可视化，这种变革性的管道仍然是学习这项工作关键工具的好方法。

## 本书使用的约定

本书使用以下排版约定：

*斜体*
用于新术语、URL、电子邮件地址、文件名和文件扩展名。

**等宽字体**
用于程序清单，以及在段落中引用程序元素，如变量或函数名、数据库、数据类型、环境变量、语句和关键字。

**粗体等宽字体**
显示用户应原样键入的命令或其他文本。

*斜体等宽字体*
显示应替换为用户提供的值或由上下文决定的值的文本。

![此元素表示提示或建议。](img/7a5d604429eaae7a8d5d0e870901869a_19_0.png)

![此元素表示一般说明。](img/7a5d604429eaae7a8d5d0e870901869a_19_1.png)

![此元素表示警告或注意事项。](img/7a5d604429eaae7a8d5d0e870901869a_19_2.png)

## 使用代码示例

补充材料（代码示例、练习等）可从以下地址下载：[https://github.com/Kyrand/dataviz-with-python-and-js-ed-2](https://github.com/Kyrand/dataviz-with-python-and-js-ed-2)。

本书旨在帮助你完成工作。通常，如果本书提供了示例代码，你可以在程序和文档中使用它。除非你要复制代码的很大一部分，否则你不需要联系我们获取许可。例如，编写一个使用本书多个代码块的程序不需要许可。销售或分发包含O'Reilly书籍示例的CD-ROM需要许可。通过引用本书和引述示例代码来回答问题不需要许可。将本书中大量的示例代码纳入你的产品文档中则需要许可。



我们感谢但并非强制要求署名。署名通常包括标题、作者、出版社和ISBN。例如：“*Data Visualization with Python and JavaScript*, second edition, by Kyran Dale (O’Reilly). Copyright 2023 Kyran Dale Limited, 978-1-098-11187-8.”

如果您觉得对代码示例的使用超出了合理使用范围或上述许可范围，请随时通过 *permissions@oreilly.com* 联系我们。

## O’Reilly 在线学习

四十多年来，*O’Reilly Media* 一直提供技术与商业培训、知识和见解，帮助企业取得成功。

我们独特的专家与创新者网络，通过书籍、文章以及我们的在线学习平台分享他们的知识和专长。O’Reilly的在线学习平台为您提供对直播培训课程、深入学习路径、交互式编程环境以及来自O’Reilly和200多家其他出版商的大量文本和视频的按需访问。欲了解更多信息，请访问 *https://oreilly.com*。

## 如何联系我们

请将关于本书的评论和问题寄给出版社：

O’Reilly Media, Inc.
1005 Gravenstein Highway North
Sebastopol, CA 95472
800-998-9938 (美国或加拿大)
707-829-0515 (国际或本地)
707-829-0104 (传真)

我们有一个本书的网页，上面列出了勘误、示例和任何附加信息。您可以通过 *https://oreil.ly/dvpj_2e* 访问此页面。

发送电子邮件至 *bookquestions@oreilly.com* 以评论或提出关于本书的技术问题。

有关我们图书和课程的新闻和信息，请访问 *https://oreilly.com*。

在LinkedIn上关注我们：*https://linkedin.com/company/oreilly-media*

在Twitter上关注我们：*https://twitter.com/oreillymedia*

在YouTube上关注我们：*https://www.youtube.com/oreillymedia*

## 致谢

首先感谢Meghan Blanchette，她开启了这个项目并引导它度过了最初非常粗糙的章节。然后Dawn Schanafelt接手并完成了大部分必要的编辑工作。Kristen Brown出色地完成了本书的制作工作，并得到了Gillian McGarvey令人印象深刻且坚持不懈的文字编辑的协助。与如此才华横溢、敬业奉献的专业人士合作是一种荣幸和特权——也是一种教育：如果我早知现在所知，写这本书会容易得多。事情总是这样，不是吗？

非常感谢Amy Zielinski，她让作者看起来比实际更好。

本书受益于一些非常有帮助的反馈。因此，非常感谢Christophe Viau、Tom Parslow、Peter Cook、Ian Macinnes和Ian Ozsvald。

我还要感谢勇敢的错误猎人，他们在本书早期发布期间响应了我的呼吁。在撰写本文时，这些人是Douglas Kelley、Pavel Suk、Brigham Hausman、Marco Hemken、Noble Kennamer、Manfredi Biasutti、Matthew Maldonado和Geert Bauwens。

### 第二版

首先必须感谢Shira Evans，她引导本书从构思到实现。Gregory Hyman在让我了解早期版本并提供反馈方面做得很好。再次，我很幸运有Kristen Brown负责本书的制作。

我还要感谢我的技术审稿人Jordan Goldmeier、Drew Winstel和Jess Males，感谢他们提供的宝贵建议。



> 如果您正在阅读本书，我很乐意听取您的任何反馈。请将反馈发送至pyjsdataviz@kyrandale.com。非常感谢。

您还可以在我的网站上找到本书从字面意义和象征意义上最终构建的诺贝尔奖可视化的可运行副本。

本书的大部分内容讲述了无数数据可视化故事中的一个，这个故事经过精心挑选，旨在展示一些强大的Python和JavaScript库和工具，这些工具共同构成了一个工具链。这个工具链从收集原始、未加工的数据开始，最终交付丰富、引人入胜的网络可视化。像所有数据可视化故事一样，这是一个关于转变的故事——在这个案例中，将一个基本的诺贝尔奖获奖者维基百科列表转变为交互式可视化，让数据栩栩如生，并使探索该奖项的历史变得简单而有趣。

无论您拥有什么数据，无论您想用它讲述什么故事，您将其转换成的可视化作品的天然家园就是网络。作为一个交付平台，它比以往的平台强大得多，本书旨在为从桌面或服务器端的数据分析和处理过渡到网络铺平道路。

使用这两种强大的语言不仅能带来强大的网络可视化——而且过程也充满乐趣和吸引力。

许多潜在的数据可视化程序员假设网络开发与他们想做的事情——用Python和JavaScript编程——之间存在巨大鸿沟。网络开发涉及大量关于标记语言、样式脚本和管理的深奥知识，没有名字奇特的工具（如 *Webpack* 或 *Gulp*）就无法完成。如今，这个巨大的鸿沟可以缩小为一层薄而非常易渗透的薄膜，让您可以专注于您擅长的事情：用最少的精力编程（见图 I-1），将网络服务器降级为数据交付工具。

*图 I-1. 此处有网络开发恶龙*

## 本书面向谁

首先，本书面向任何对Python或JavaScript有合理掌握的人，他们想要探索数据处理生态系统中最令人兴奋的领域之一：爆发式增长的网络数据可视化领域。它还旨在解决一些根据我的经验相当常见的具体挑战。

当您被委托撰写一本技术书籍时，您的编辑很可能会明智地提醒您从您的书可以解决的*痛点*角度来思考。本书的两个关键痛点最好通过几个故事来说明，包括我自己的一个故事和我认识的JavaScript程序员以各种形式告诉我的一个故事。

许多年前，作为一名学术研究人员，我接触了Python并爱上了它。我当时正在用C++编写一些相当复杂的模拟程序，Python的简洁和强大，相对于所有样板式的Makefile、声明、定义等，如同一股清流。编程变得有趣了。Python是完美的粘合剂，与我的C++库配合得很好（Python过去和现在都不是速度怪兽），并且极其轻松地处理了那些在底层语言中极其痛苦的事情（例如，文件I/O、数据库访问和序列化）。我开始用Python编写我所有的图形用户界面（GUI）和可视化作品，使用wxPython、PyQt以及一大堆其他令人耳目一新的易用工具集。不幸的是，尽管其中一些工具很酷，我很想与世界分享它们，但打包、分发它们并确保它们仍能与现代库兼容所需的努力，构成了我可能无法逾越的障碍。

当时，理论上存在一个完美的通用分发系统来分发我精心制作的软件——即网络浏览器。网络浏览器几乎存在于地球上的每一台计算机上（过去是这样，现在也是这样），并且拥有自己的内置解释型编程语言：一次编写，到处运行。但Python无法在浏览器的沙盒中运行，并且浏览器无法进行雄心勃勃的图形和可视化，基本上仅限于静态图像和偶尔的jQuery变换。JavaScript是一种“玩具”语言，绑在一个非常慢的解释器上，除了做一些DOM小技巧外没什么用，肯定无法与我在桌面端用Python所能做到的相比。因此，这条路被直接否决了。我的可视化作品想在网络上展示，但没有途径。

快进十年左右，由于谷歌及其V8引擎引发的军备竞赛，JavaScript现在快了好几个数量级；事实上，它现在比Python快得多。HTML也以HTML5的形式改进了不少。它变得更容易使用，样板代码少多了。像可缩放矢量图形（SVG）这样过去执行不严格且明显不稳定的协议，现在已经稳固成熟，这要归功于强大的可视化库，尤其是D3。现代浏览器必须很好地支持SVG，并且越来越多地支持以WebGL及其子项（如THREE.js）形式呈现的3D图形。我过去用Python所做的可视化现在可以在您的本地网络浏览器中实现，其回报是，只需极少的工作，就可以让它们在全球每一台台式机、笔记本电脑、智能手机和平板电脑上访问。

那么，为什么Python程序员（Pythonistas）没有蜂拥而至，以他们所决定的形式将数据展示出来呢？毕竟，除了自己动手之外，另一种选择是交给别人做，我认识的大多数数据科学家都会觉得这远非理想。嗯，首先是因为*网络开发*这个词，它意味着复杂的标记、不透明的样式表、一大堆需要学习的新工具、需要掌握的IDE。然后还有JavaScript本身，一门奇怪的语言，直到最近还被认为是玩具，并且有点不伦不类。我的目标是直接面对这些痛点，并表明您可以使用极少量的HTML和CSS样板代码来构建现代网络可视化（通常是单页应用），从而专注于编程，并且JavaScript对Python程序员来说是一个轻松的跨越。但您不必跨越；第2章是一座语言桥梁，旨在通过突出共同点和提供简单的翻译来帮助Python程序员和JavaScript程序员弥合语言之间的鸿沟。

第二个故事是我认识的JavaScript数据可视化程序员中常见的。在JavaScript中处理数据远非理想。重量级库很少，尽管该语言最近的功能增强使数据处理变得容易得多[^1]。

[^1]: 参见Benchmarks Game网站，获取相当令人震惊的比较。



尽管数据可视化领域正变得日益成熟，但目前仍缺乏真正意义上的数据处理生态系统。因此，一方面我们拥有极其强大的可视化库（D3至今仍是其中翘楚），另一方面，在浏览器中清洗和处理任何交付数据的能力却存在明显不足。所有这些都意味着你必须在其他语言或使用Tableau这类工具包中完成数据的清洗、处理与探索工作，而这往往演变成零敲碎打地调用记忆模糊的Matlab、学习曲线陡峭的R语言，或是某个Java库。

像Tableau这样的工具包虽然令人印象深刻，但对程序员来说往往最终令人沮丧。图形用户界面无法复制优秀通用编程语言的表现力。更何况，如果你想创建一个小型网络服务器来分发处理后的数据？那意味着你至少需要学习一门新的Web开发语言。

换言之，开始深入探索数据可视化的JavaScript开发者们，正在寻找一个能以最少时间投入和最平缓学习曲线提供支持的互补型数据处理技术栈。


我向来不愿对人们的探索设限，尤其在编程和网络这个充满自学者的领域（不然，在学术殿堂远远落后于时代潮流的情况下，人们还能如何学习？）。他们以迅猛之势快速学习，丝毫不受过去学习中那些形式化约束的束缚。就编程语言而言，Python和JavaScript几乎是入门最简单的语言，都是作为第一语言的绝佳选择。解读它们的代码认知负担并不重。

基于这种理念，即便是没有Python和JavaScript经验的资深程序员，也能在一星期内消化本书内容并开始编写自定义库。

对于刚接触Python或JavaScript的编程初学者而言，本书可能过于深奥。我建议你充分利用当今海量的书籍、网络资源、视频教程等，它们让学习变得如此便捷。聚焦于个人兴趣点、你想解决的问题，通过实践来学习编程——这是唯一途径。

对于在Python或JavaScript方面已有一定编程经验的人，我建议的入门门槛是：你已经组合使用过几个库，理解所用语言的基本惯用法，并且面对一段陌生代码时能大致把握其要领——换句话说，Python使用者能使用标准库中的几个模块，JavaScript使用者曾使用过某些库，并且能理解其源代码中的部分内容。


为什么选择JavaScript是一个容易回答的问题。在可预见的未来，浏览器端只有一种原生编程语言。虽然有过各种扩展、增强甚至取代的尝试，但简单朴素的经典JavaScript依然占据主导地位。如果你想打造现代、动态、交互式的可视化作品，并一键发布给世界，迟早会与JavaScript相遇。你或许无需精通，但掌握基本能力是进入现代数据科学中最激动人心领域之一的必要前提。本书将助你入门。


近期出现了在浏览器中运行受限版本Python的尝试。例如，Pyodide是CPython到WebAssembly的移植项目。这些项目令人印象深刻且颇具趣味，但目前在Python中制作网页图表的主要方式，仍是通过中间库自动转换。

目前有一些极具前景的项目，旨在让Python（通常基于Matplotlib）构建的可视化成果能在浏览器中运行。它们通过将Python代码转换为基于canvas或svg绘图上下文的JavaScript代码来实现这一点。其中最流行、最成熟的当属Plotly和Bokeh。在第14章，你将学习如何在Jupyter notebook中使用Plotly生成图表，并将其迁移到网页中。对于许多应用场景，这是你工具箱中非常棒的可视化工具。

尽管这些JavaScript转换器背后有着出色的编码和众多扎实的应用案例，但它们确实存在重大局限：

- 自动代码转换可能完成任务，但生成的代码通常对人类而言相当难以理解。
- 使用强大的浏览器端JavaScript开发环境来调整和自定义生成的图表可能颇为痛苦。我们将在第14章看到，通过使用Plotly的JS API如何缓解这种痛苦。
- 你仅限于使用当前库中可用的图表类型子集。
- 目前的交互性还非常基础。自定义用户控件最好在JavaScript中使用浏览器的开发者工具完成。

请记住，构建这些库的人必须是JavaScript专家，因此如果你想理解他们的工作成果并最终能自如表达，你就必须掌握一定的JavaScript知识。


为何应选择Python来满足数据处理需求，原因则更为复杂。首先，在数据处理方面已有许多优秀的替代方案。让我们从企业级巨头Java开始，审视几个候选方案。


在其他主要的通用编程语言中，只有Java能提供与Python类似的丰富库生态系统，并且具有相当高的原生运行速度。但是，虽然Java编程比C++等语言容易得多，在我看来，它并不是一种特别令人愉悦的编程语言，存在着相当多的冗长样板代码和过度啰嗦的表述。这种东西过一阵子就会成为沉重负担，让编码工作变得艰辛。至于速度，Python的默认解释器确实较慢，但Python是一门出色的*胶水*语言，能与其他语言良好协作。NumPy（及其依赖库pandas）、SciPy等大型Python数据处理库就展现了这种能力，它们利用C++和Fortran库进行繁重的计算，同时提供简单脚本语言般的易用性。


历史悠久的R直到最近仍是许多数据科学家的首选工具，也可能是Python在该领域的主要竞争对手。与Python类似，R受益于非常活跃的社区、出色的工具（如绘图库ggplot2）以及专为数据科学和统计学设计的语法。但这种专业性是一把双刃剑。由于R是为特定目的而开发的，这意味着，例如，如果你想编写一个网络服务器来提供你的R处理数据，你就必须切换到另一种语言，承担相应的学习成本，或者尝试以一种削足适履的方式拼凑。Python的通用性及其丰富的生态系统意味着，除了JavaScript可视化部分，人们几乎可以在不离开其舒适区的情况下完成数据处理流程所需的一切工作。就我个人而言，为了这点语法上的些许笨拙，这点牺牲是值得的。


除了Python，还有其他进行数据处理的替代方案，但没有一种能接近通用、易用且拥有丰富库生态的编程语言所提供的灵活性和能力。例如，Matlab和Mathematica等数学编程环境拥有活跃的社区和大量优秀的库，但它们很难算作通用语言，因为它们设计在封闭环境中使用。它们也是专有的，这意味着需要相当大的初始投资，并且与Python完全开源的环境氛围不同。

像[Tableau](https://www.tableau.com/)这样的图形界面驱动的数据可视化工具是伟大的创造，但会让习惯编程自由的人很快感到沮丧。只要你按照它们的既定规则行事，它们通常表现良好。一旦偏离既定路径，很快就会变得痛苦不堪。



Python是一个蓬勃发展的数据处理生态系统，拥有几乎无与伦比的通用性，并且每周都在变得更好。难怪社区中有如此多的人处于如此兴奋的状态——这确实令人振奋。

至于浏览器端的可视化，好消息是，JavaScript的优势远不止于其在Web生态系统中特殊乃至专属的地位。得益于解释器性能的惊人飞跃式提升，以及像D3这样能为任何语言锦上添花的强大可视化库，JavaScript如今已具备了强大的实力。

简而言之，Python与JavaScript是网络数据可视化领域绝佳的互补伙伴，彼此需要对方来提供至关重要的缺失组件。


在我们的数据可视化工具链中，有一些重要的Python和JavaScript库，全面涵盖它们需要多本书的篇幅。尽管如此，我认为大多数库的基础知识（当然也包括本书涵盖的库）都可以相当快速地掌握。精通需要时间和实践，但要达到高效工作所需的基础知识，可以说是唾手可得。






- 开源且**免费如饮水**——你无需为学习本书额外付费。
- 长期维护——通常具备成熟度、社区驱动和广泛流行度。
- 品类最佳（假定有良好支持和活跃社区），在流行度与实用性之间取得平衡。




  构建Python与JavaScript之间的语言桥梁
  如何通过不同文件格式和数据库用Python传递数据
  涵盖本书所需的基本Web开发知识
这些章节兼具教程与参考性质，你可以直接跳转至工具链起始部分，需要时再回查相关章节。

























  Python首选的HTTP库，完全配得上“人类友好HTTP”的座右铭。Requests远胜于Python内置电池之一的urllib2。
  最佳的Python SQL工具包和对象关系映射器（ORM）。功能丰富，使操作各类基于SQL的数据库变得相对轻松。
⁴ 科学Python库，属于NumPy生态系统。
⁵ REST是Representational State Transfer的缩写，是基于HTTP的Web API主流风格，强烈推荐使用。




















这是对 Python 绘图利器 Matplotlib 的绝佳补充，增加了一些非常有用的图表类型，包括一些对数据可视化者特别有用的统计图表。它还提供了可以说更优的美学效果，覆盖了 Matplotlib 的默认设置。
*Crossfilter*

一个出色且非常便捷的库，可以将对象等复杂数据类型与原生 Python 数据类型相互转换。



-   Cairo, Alberto. *《功能性艺术》*. New Riders, 2012.
-   Rosenberg, Daniel 与 Anthony Grafton. *《时间的地图：时间线史》*. Princeton Architectural Press, 2012.
-   Wexler, Steve. *《仪表盘大全》*. Wiley, 2017.

基础工具箱
本书的第一部分为接下来的工具链提供了一个基础工具箱，兼具教程和参考的性质。考虑到目标受众的知识范围相当广泛，书中涵盖的内容可能有些是你已经了解的。我的建议是，直接挑选你需要的材料来填补知识空白，并可能浏览一下你已知的内容作为复习。
如果你确信自己已经掌握了基础工具箱，可以随意跳过此部分，直接从第二部分开始我们的工具链探索之旅。
![](img/7a5d604429eaae7a8d5d0e870901869a_38_0.png)
你可以在[本书的 GitHub 仓库](https://github.com/book_github_repo)中找到本部分的代码。
## 第1章 开发设置
本章涵盖了使用本书所需的下载和软件安装，并概述了推荐的开发环境。正如你将看到的，这并不像过去可能那样繁重。我将分别介绍 Python 和 JavaScript 依赖项，并简要概述跨语言的 IDE。
## 配套代码
本书的大部分代码都有一个 GitHub 仓库，包括完整的诺贝尔奖可视化项目。要获取它，只需执行 `git clone` 到一个合适的本地目录：
```
```
这将创建一个包含本书涵盖的关键源代码的本地 `dataviz-with-python-and-js-v2` 目录。
## Python
本书涵盖的大部分库都基于 Python。但是，过去为各种操作系统及其特殊性提供全面安装说明可能是一项艰巨的任务，现在由于 Anaconda 的存在而变得容易得多。Anaconda 是一个 Python 平台，它将大多数流行的分析库捆绑在一个便捷的包中。本书假设你使用的是 Python 3，该版本于 2008 年发布，现已稳固确立。
### Anaconda
过去，安装一些大型的 Python 库本身就是一个挑战，特别是那些依赖于复杂的底层 C 和 Fortran 包的库，例如 NumPy。现在这变得容易多了，大多数库都可以使用 Python 的 easy_install 与 pip 命令愉快地安装：
```
```
但是一些大型的数值计算库仍然难以安装。依赖管理和版本控制（你可能需要在同一台机器上使用不同版本的 Python）会使事情变得更加棘手，而这正是 Anaconda 的优势所在。它会进行所有的依赖检查和二进制安装，因此你不必操心。对于像这样的书来说，它也是一个非常便捷的资源。
要获取免费的 Anaconda 安装，只需将浏览器导航到 Anaconda 网站，选择适合你操作系统的版本（最好是 Python 3.5 或更高版本），并按照说明操作。Windows 和 OS X 获得图形安装程序（只需下载并双击），而 Linux 需要你运行一个小的 bash 脚本：
```
```
以下是最新的安装说明：
-   Windows 版本
-   Linux 版本
我建议在安装 Anaconda 时坚持使用默认设置。
官方检查指南可以在 Anaconda 网站上找到。Windows 和 macOS 用户可以使用 Anaconda 的 Navigator 图形界面，或者与 Linux 用户一起使用 Conda 命令行界面。
### 安装额外的库
Anaconda 包含本书中涵盖的几乎所有 Python 库（有关完整的 Anaconda 库包列表，请参阅 Anaconda 文档）。当我们需要一个非 Anaconda 库时，我们可以使用 pip（Pip Installs Python 的缩写），这是安装 Python 库的事实标准。使用 pip 安装非常简单。只需在命令行中调用 `pip install` 后跟包名，它就会被安装，或者，运气好的话，会给出合理的错误提示：
```
```
### 虚拟环境
虚拟环境提供了一种创建沙盒化开发环境的方法，其中包含特定的 Python 版本和/或一组第三方库。使用这些虚拟环境可以避免用这些安装污染你的全局 Python 环境，并给你更大的灵活性（你可以尝试不同的包版本，或在需要时更改 Python 版本）。虚拟环境的使用正在成为 Python 开发中的最佳实践，我强烈建议你遵循它。
Anaconda 附带一个 conda 系统命令，使创建和使用虚拟环境变得容易。让我们基于完整的 Anaconda 包为本书创建一个专门的环境：
```
...
# 要激活此环境，请使用：
#
# $ source deactivate
```
正如最后的消息所说，要使用这个虚拟环境，你只需要 source activate 它（对于 Windows 机器，你可以省略 source）：
```
discarding /home/kyran/anaconda/bin from PATH
(pyjsviz) $




$ python -m venv python-js-viz


$ source python-js-viz/bin/activate


$ python-js-viz/Scripts/activate.bat


$ (python-js-viz) pip install NumPy


$ (python-js-viz) pip install -r requirements.txt









<script
  charset="utf-8"></script>








- *MongoDB*: 你可以在 MongoDB 文档中找到适用于各种操作系统的安装说明。
请注意，我们将直接使用 Python 的 SQLAlchemy SQL 库，或通过构建于其上的库来使用它。这意味着我们可以通过更改一两行配置，将任何 SQLite 示例转换为另一个 SQL 后端（例如 MySQL 或 PostgreSQL）。
## 启动并运行 MongoDB
MongoDB 的安装可能比某些数据库稍显棘手。如前所述，你可以很好地遵循本书内容而无需经历安装基于服务器的 MongoDB 的麻烦，但如果你想尝试一下或发现自己在工作中需要使用它，以下是一些安装说明：
对于 OS X 用户，请查阅 MongoDB 官方文档中的安装说明。
官方文档中这份特定于 Windows 的指南应该能让你的 MongoDB 服务器启动并运行。你可能需要使用管理员权限来创建必要的数据目录等。
如今，更常见的情况是将 MongoDB 安装到基于 Linux 的服务器上，最常见的是 Ubuntu 变体，它使用 *deb* 文件格式来提供其软件包。[官方 MongoDB 文档](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/) 很好地介绍了 Ubuntu 安装过程。
MongoDB 使用一个 *data* 目录来存储数据，并且根据你的安装方式，你可能需要自己创建这个目录。在 OS X 和 Linux 系统上，默认是在根目录下的一个 *data* 目录，你可以使用超级用户（sudo）通过 `mkdir` 命令创建它：
```
$ sudo mkdir /data/db


$ sudo chown 'whoami' /data/db


$ cd C:\
```
在 Linux 系统上，MongoDB 服务器通常默认启动；否则，在 Linux 和 OS X 上，以下命令将启动一个服务器实例：
```
```
在 Windows 社区版上，从命令提示符运行以下命令将启动一个服务器实例：
```
```
### 使用 Docker 轻松运行 MongoDB
MongoDB 的安装可能比较棘手。例如，当前的 Ubuntu 变体（> 版本 22.04）存在[不兼容的 SSL 库](https://github.com/docker-library/mongo/issues/494)。如果你已安装 [Docker](https://docs.docker.com/get-docker/)，那么只需一条命令即可在默认端口 27017 上获得一个可工作的开发数据库：
```
    --name local-mongo --restart=always mongo







- *PyDev*: 如果你喜欢 Eclipse 并且能忍受其相当大的体积，这可能很适合你。











- 两者都可以使用交互式解释器，这意味着你可以输入代码行并立即看到结果。
- 与 C++、Java 等语言相比，两者都没有头文件、样板代码等。
- 在两者中，函数都是一等公民，可以作为参数传递。
关键差异在于：
- 可能最大的区别在于 JavaScript 是单线程且非阻塞的，使用异步 I/O。这意味着像文件访问这样的简单操作需要使用回调函数，传递给另一个函数并在某些代码完成时调用，通常是异步调用。
- JS 是 Web 浏览器中唯一的一等语言，Python 被排除在外。
- Python 具有相当经典的面向对象类，而 JS 使用原型对象。




² node.js 的兴起已将 JavaScript 扩展到了服务器端。





$ jupyter notebook
directory:
[I 15:27:44.553 NotebookApp] http://localhost:8888/?token=5e09…








sandpit
└── script.js


<!-- index.html -->
<meta charset="utf-8">
<div id='viz'></div>
<script type="text/javascript" src="script.js" async></script>


// script.js
let sum = 0;
    sum += d;

// outputs 'Sum = 33'


$ python -m http.server 8000
```
然后在浏览器中打开 *http://localhost:8000*，按下Ctrl-Shift-J（OS X上是Cmd-Opt-J）访问控制台，你应该会看到图2-1，显示了脚本的输出日志（详情请参见第4章）。
![](img/7a5d604429eaae7a8d5d0e870901869a_51_0.png)
既然我们已经确定了如何运行示例代码，那么让我们开始在Python和JavaScript之间搭建桥梁。首先，我们将介绍两者在语法上的基本差异。你会发现，这些差异相当小，很容易掌握。
### 基础衔接工作
在本节中，我将对比两种语言编程的基本要素。
## 风格指南、PEP 8 和 use strict
JavaScript的风格指南有点自由放任（人们常常默认使用React等大型库的风格），而Python则有一个专门的Python增强提案（PEP）来规范它。我建议熟悉PEP-8，但不必完全遵从其所有规定。它在大多数情况下是正确的，但这里还有一些个人选择的空间。有一个方便的在线检查工具叫PEP8 Online，它可以检测任何违反PEP-8的情况。许多Python开发者正在转向使用Black Python代码格式化器，它会根据PEP-8自动完成格式化工作。
在Python中，你应该使用四个空格来缩进代码块。JavaScript不那么严格，但两个空格是最常见的缩进方式。
JavaScript最近新增的一项特性（ECMAScript 5）是 'use strict' 指令，它强制启用严格模式。这种模式强制执行一些良好的JavaScript实践，包括捕获意外的全局声明，我强烈建议使用它。要使用它，只需将该字符串放在函数或模块的顶部：
```
    'use strict';
}(window.foo = window.foo || {}));



FOO_CONST = 10
def foo_bar():
```
### 导入模块，包含脚本
在代码中使用其他库，无论是自己的还是第三方的，都是现代编程的基础。这使得直到最近JavaScript还没有专门的方法来做到这一点更加令人惊讶。⁵ Python有一个简单的导入系统，总体来说运行良好。
好消息是，自ECMAScript 6以来，JavaScript通过添加 `import` 和 `export` 语句来封装模块，已经解决了这个问题。我们现在有了JavaScript模块（通常以 `.mjs` 为后缀），可以导入和导出封装的函数和对象，这是一个巨大的进步。在第五部分，我们将看到使用这些模块是多么容易。
在熟悉JS的过程中，你可能想要使用 `script` 标签来导入第三方库，这通常会将它们作为对象添加到全局命名空间中。例如，为了使用D3，你需要在HTML入口文件（通常是 `index.html`）中添加以下 `script` 标签：
```
<meta charset="utf-8">
```
现在你可以这样使用D3库：
```
console.log(r)
```
Python自带“电池”，提供了一套全面的库，涵盖从扩展数据容器（collections）到处理CSV文件系列（csv）的所有内容。如果你想使用其中一个，只需使用 `import` 关键字导入即可：
```
In [2]: sys.platform
```
如果你不想导入整个库，或者想使用别名，可以使用 `as` 和 `from` 关键字：
```
from csv import DictWriter, DictReader

reader = DictReader('data.csv')
```
这会将模块中的所有变量导入到当前命名空间，这几乎总是一个坏主意。其中一个变量可能会覆盖现有的变量，并且这违背了Python“显式优于隐式”的最佳实践。这个规则的一个例外是，如果你正在交互式地使用Python解释器。在这种有限的上下文中，从库中导入所有函数以减少按键次数可能是有意义的；例如，在进行一些Python数学计算黑客工作时，导入所有数学函数（from math import *）。
如果你导入一个非标准库，Python会使用 `sys.path` 来尝试查找它。`sys.path` 包含：
- 包含导入模块的目录（当前目录）
- 安装依赖的默认路径，通常使用 `pip` 或 `easy_install` 安装的库会放在这里
大型库通常被打包，并分成子模块。这些子模块通过点表示法访问：
```
```
包是通过 `__init__.py` 文件从文件系统构建的，这些文件通常是空的，如示例2-1所示。init文件的存在使得目录对Python的导入系统可见。
**示例2-1. 构建一个Python包**
```
├── __init__.py
├── core
│   ...
└── io
    ├── api.py
    └── tests
        ├── test_data.py
        ...




from mypackage.io.tests import test_data ❶
import test_data ❷
```
-   ❶ 从包的顶层目录绝对导入 `test_data.py` 模块。
-   ❸ 从 `tests` 的兄弟包进行相对导入。
### JavaScript 模块
JavaScript 现在拥有模块，可以使用 `import` 和 `export` 来封装变量。JS 精选了其导入语法，使用了许多对 Python 开发者来说很熟悉的东西，但在我看来，它对其进行了改进。以下是一个简要概述：
假设我们有一个 JS 入口模块 `index.js`，它想要使用位于 `lib` 目录中的库模块 `libFoo.js` 中的一些函数或对象。文件结构如下所示：
```
├── index.mjs
    └── libFoo.mjs


// lib/libFoo.mjs
  return a.filter(x => x%2)


```
❶ 使用简写属性名创建对象的例子，等同于 `{findOdds: findOdds}`。
要从我们的索引模块导入导出的函数和对象，我们使用 `import` 语句，它允许我们导入默认 API 或使用花括号按名称选择导入的变量：
```javascript
import api from './lib/libFoo.mjs'

console.log('Odd numbers: ', odds)
odds = api.findOdds([12, 43, 22, 39, 52, 21])
```
JS 导入还支持别名，这可以成为很好的代码净化器：
```javascript
import api as foo from './lib/libFoo.mjs'
// ...








(function(nbviz) { ❶
    // ...
    // ...
```
-   ❶ 接收全局 `nbviz` 对象。
-   ❸ 如果全局（`window`）命名空间中存在 `nbviz` 对象，则将其传入模块函数；否则，将其添加到全局命名空间。
### 输出 "Hello World!"
迄今为止，任何编程语言最受欢迎的初始演示都是让它以某种形式打印或通信 "Hello World!"，所以让我们从获取 Python 和 JavaScript 的输出开始。

print('Hello World!')


console.log('Hello World!')




# A
    {'name': 'Bob', 'id':0, 'scores':[68, 75, 56, 81]},
    {'name': 'Carol', 'id':2, 'scores':[59, 74, 71, 68]},
]
# B
                        merit_threshold=75):

    for sdata in data:

            sdata['assessment'] = 'passed with merit'
            sdata['assessment'] = 'passed'
            sdata['assessment'] = 'failed'
        print(f"{sdata['name']}'s (id: {sdata['id']}) final assessment is:\
        # For Python versions before 3.7, the old-style string formatting is equivalent
        #       sdata['id'], sdata['assessment'].upper()))
              {sdata['assessment'].upper()}")
        sdata['average'] = av
## E
    process_student_data(student_data)


let studentData = [
    {name: 'Alice', id:1, 'scores':[75, 90, 64, 88]},
    {'name': 'Dan', id:3, 'scores':[64, 58, 53, 62]},

function processStudentData(data, passThreshold, meritThreshold){
    passThreshold: 60;
    meritThreshold: 75;
    // C
        let av = sdata.scores.reduce(function(prev, current){
        },0) / sdata.scores.length;
        if(av > meritThreshold){
        }
            sdata.assessment = 'passed';
        else{
        }
        console.log(sdata.name + "'s (id: " + sdata.id +
            sdata.assessment.toUpperCase());
    });

processStudentData(studentData);








def doubler(x):
# |<--this spacing is important


let doubler = function(x){
}
let doubler=function(x){return x*2;}




# ex.py, a single informative comment
```
相比之下，JavaScript 使用 C 语言的惯例，即双反斜杠（`//`）或 `/* ... */` 来进行多行注释：
```
/* A multiline comment block for
headers, and the like */
```
除了注释，为了符合其可读性和透明性的哲学，Python 还有文档字符串（doc-strings）的惯例。示例 2-3 中的 `process_student_data` 函数顶部有一行三引号的文本，它将自动分配给该函数的 `__doc__` 属性。你也可以使用多行文档字符串：
```
    """This function returns double its input."""

    """This function replaces any string spaces
    """
```
养成使用文档字符串的好习惯非常重要，特别是如果你是团队协作的话。它们能被大多数不错的 Python 编辑工具集理解，也被像 Sphinx 这样的自动文档库使用。字符串字面量文档字符串可以通过函数或类的 doc 属性访问。
### 使用 let 或 var 声明变量
JavaScript 使用 `let` 或 `var` 来声明变量。总的来说，`let` 几乎总是正确的选择。
严格来说，JS 语句应该用分号结尾，这与 Python 的换行符不同。你会看到省略分号的例子，现代浏览器通常会正确处理。但有一些边界情况可能需要使用分号（例如，它可能会干扰移除空格的代码压缩器和压缩工具），但总的来说，我发现去掉分号带来的整洁和可读性的提升是值得的。
![](img/7a5d604429eaae7a8d5d0e870901869a_62_0.png)
JavaScript 具有变量提升（variable hoisting），这意味着使用 `var` 声明的变量会在任何其他代码之前被处理。这意味着在函数中的任何位置声明它们与在顶部声明是等价的。这可能导致奇怪的错误和混淆。显式地将 `var` 放在顶部可以避免这种情况，但更好的做法是使用现代的 `let` 并进行有作用域的声明。
### 字符串和数字
学生数据中使用的 *name* 字符串（参见示例 [2-3](#example-2-3) 和 [2-4](#example-2-4) 的 A 部分）在 JavaScript 中将被解释为 UCS-2（unicode UTF-16 的父级），<sup>10</sup> 而在 Python 3 中被解释为 Unicode（默认是 UTF-8）。<sup>11</sup>
两种语言都允许使用单引号和双引号表示字符串。如果你想在字符串中包含单引号或双引号，请用另一种引号将字符串括起来，像这样：
```
```
示例 [2-4](#example-2-4) A 部分中的分数存储为 JavaScript 的唯一数字类型：双精度 64 位（IEEE 754）浮点数。虽然 JavaScript 有一个 `parseInt` 转换函数，但当用于浮点数时，<sup>12</sup> 它实际上只是一个舍入运算符，类似于 `floor`。解析后的数字类型仍然是 `number`：
```
typeof(x); // "number"


foo = 3.4 # type(foo) -> float
```
Python 和 JavaScript 数字的好处在于它们易于使用，并且通常能完成你想要的功能。如果你需要更高效的方式，Python 有 NumPy 库，它允许对你的数字类型进行细粒度控制（你将在[第 7 章](#chapter-7)了解更多关于 NumPy 的内容）。在 JavaScript 中，除了一些前沿项目，你基本上只能使用 64 位浮点数。
<sup>10</sup> 关于 JavaScript 使用 UTF-16 的相当合理的假设已经导致了很多由 bug 引发的痛苦。请参阅 Mathias Bynens 的这篇博客文章以进行有趣的分析。
<sup>11</sup> Python 3 改用 Unicode 字符串是一个重大变化。鉴于 Unicode 编码/解码通常带来的困惑，值得花点时间了解它。Python 2 使用字节字符串。
<sup>12</sup> `parseInt` 可以做的远不止舍入。例如，`parseInt("12.5px")` 返回 12，它首先移除 `px`，然后将字符串转换为数字。它还有一个可选的 `radix` 参数来指定转换的基数。具体细节请参阅 Mozilla 文档。
<sup>13</sup> 因为 JavaScript 中的所有数字都是浮点数，它只能支持 53 位整数。使用更大的整数（例如常用的 64 位）可能导致整数不连续。更多信息请参阅这篇 2ality 博客文章。
⁷ 这实际上是由 JavaScript 压缩器完成的，以减少下载网页的文件大小。
⁸ 我喜欢软制表符，因为它们更具可预测性，并且如果需要可以轻松更改为硬制表符。
⁹ 这在 PEP-8（Python 增强提案 8）中定义，它是 Python 代码的官方风格指南。
```
    ") final assessment is: " + sdata.assessment.toUpperCase());



print("%s's (id: %d) final assessment is: %s"
```
如今，我很少使用 Python 的 `print` 语句，而是选择功能更强大、更灵活的 `logging` 模块，如下所示的代码块所示。它使用起来需要多花一点功夫，但非常值得。日志记录可以让你灵活地将输出定向到文件和/或屏幕，调整日志级别以优先显示某些信息，以及许多其他有用的功能。详情请查阅 Python 文档。
```
logger = logging.getLogger(__name__)  # 1
logger.debug('Some useful debugging output')

logging.basicConfig(level=logging.DEBUG)  # 2






Python    bool      True  False  not  and  or
```
Python首字母大写的 `True` 和 `False` 对任何JavaScript开发者来说都是一个明显的易错点，反之亦然，但任何像样的语法高亮工具和代码检查器都应该能发现这一点。
Python和JavaScript的 and/or 表达式并非总是返回布尔值 true 或 false，而是返回其中一个操作数的结果，该结果当然可能是布尔值。表2-1展示了其工作原理，使用Python进行演示。
*表2-1. Python的布尔运算符*
| 操作 | 结果 |
| x or y | 如果 x 为假，则返回 y，否则返回 x |
| not x | 如果 x 为假，则返回 `True`，否则返回 `False` |
这一特性使得一些偶尔有用的变量赋值成为可能：
```
(rocket_launch == True and 'All OK') or 'We have a problem!'
'All OK'
rocket_launch = False
Out:
```
### 数据容器：字典、对象、列表、数组
粗略地说，JavaScript对象可以像Python字典一样使用，而Python列表则类似于JavaScript数组。Python还有一种元组容器，其功能类似于不可变列表。以下是一些示例：
```
d = {'name': 'Groucho', 'occupation': 'Ruler of Freedonia'}
t = ('an', 'immutable', 'container')
// JavaScript
l = ['Harpo', 'Groucho', 99]




let foo = {bar:3, baz:5};
foo['baz']; // 5，与Python相同





|---|---|
| a.push(item) | l.append(item) |
| a.shift() | l.pop(0) |
| a.slice(start, end) | l[start:end] |



def process_student_data(data, pass_threshold=60,
    """ Perform some basic stats on some student data. """
```
而JavaScript使用function：
```
    ...
```
两者都有一组参数。在JS中，函数代码块由花括号 { ... } 标识；在Python中，代码块由冒号和缩进定义。
JS还有一种替代的函数定义方式，称为*函数表达式*，你可能会在示例中看到：
```
```
现在还有一种简短形式，正变得越来越流行：
```
```
两者之间的差异很细微，目前不必过于担心。¹⁵
函数参数是Python的处理比JavaScript更复杂的领域。正如你在 `process_student_data`（示例2-3的B部分）中看到的，
_______________________________
¹⁵ 对于好奇者，Angus Croll在一篇博客文章中有很好的总结。
Python允许为参数设置默认值。在JavaScript中，所有在函数调用中未使用的参数都被声明为 *undefined*。
### 迭代：for 循环和函数式替代方案
示例2-3和2-4中的C部分展示了Python和JavaScript之间的第一个关键区别——它们对 *for* 循环的处理。
Python的 *for* 循环简单、直观，并且对任何迭代器（如数组和字典）都有效。字典的一个陷阱是标准迭代是按键进行的，而不是按项。例如：
```
for x in foo:
# 输出 'a' 'b'


for x in foo.items():
# 输出键值元组 ('a', 3) ('b', 2)


for key, value in foo.items():


for line in open('data.txt'):
```
从Python转来，JS的 *for* 循环是相当糟糕、不直观的东西。举个例子：
```
    console.log(i)
// 输出 1, 2, 3





data.forEach(function(currentValue, index){...})


let obj = {a:3, b:2, c:4};
    if( obj.hasOwnProperty( prop ) ) {
    }
// 输出: o.a = 3, o.b = 2, o.c = 4


let obj = {a:3, b:2, c:4};
    console.log(`${key}: ${value}`); ❶
// 输出: a: 3
```
❶ 注意用于打印变量的字符串模板形式 `${foo}`。
> ¹⁶ 这是JS完胜Python的一个领域，也是我们许多人希望在Python中看到类似功能的地方。
> ¹⁷ 随ECMAScript 5添加，在所有现代浏览器上可用。

### 条件语句：if、else、elif、switch
示例 2-3 和 2-4 的 C 部分展示了 Python 和 JavaScript 条件语句的实际应用。除了 JavaScript 使用括号外，这些语句非常相似；唯一的真正区别是 Python 额外的 `elif` 关键字，它是 `else if` 的便捷组合。
尽管被广泛要求，Python 并没有大多数高级语言中的 `switch` 语句。JavaScript 有，允许你这样做：
```javascript
    case value1:
        break; // optional end expression
        //...
        // if other matches fail
```
对于 Python 开发者来说，好消息是从 3.10 版本开始，Python 获得了一个非常强大的模式匹配条件语句，它可以充当 `switch` 语句，但功能要强大得多。因此，我们可以这样做来切换不同情况：
```python
    match value:
            # do foo
            # do baa
            # do baz



# READING A FILE

    print(line)
lines = f.readlines() # grab all lines in file into array

f = open("data.txt", 'w')
f.write("this will be written as a line to the file")
```
一个非常推荐的最佳实践是在打开文件时使用 Python 的 `with` 作为上下文管理器。这确保了文件在离开代码块时自动关闭，本质上为 `try`、`except`、`finally` 块提供了语法糖。以下是使用 `with` 和 `as` 打开文件的方法：
```python
    lines = f.readlines()
```
然而，JavaScript 有一个大致类似的方法 `fetch`，用于根据 URL 从网络获取资源。因此，要从网站服务器的 `static/data` 目录中获取数据集，你可以这样做：
```javascript
  .then(function(response) {
})
// [{name: 'Albert Einstein', category: 'Physics'...},]







class Citizen(object):
        self.name = name
    def __str__(self):
    def print_details(self):

print(groucho) # or groucho.print_details()
# Citizen Groucho M. from Freedonia






class Winner(Citizen):
    def __init__(self, name, country, category, year):
        self.category = category

        return 'Nobel winner %s from %s, category %s, year %s' \
            str(self.year))
w = Winner('Albert E.', 'Switzerland', 'Physics', 1921)
# Out:
# year 1921








let Citizen = function(name, country){ // ①
  this.country = country;

  logDetails: function(){
  }


// Out:

```
① 这个函数本质上是一个初始化器，由 `new` 操作符调用。
② `this` 是对函数调用上下文的一个隐式引用。目前，它的行为符合你的预期，尽管它看起来有点像 Python 的 `self`，但两者有很大不同，我们稍后会看到。
③ 这里指定的方法既会覆盖继承链上的任何原型方法，也会被从 `Citizen` 派生的任何对象继承。
④ `new` 用于创建一个新对象，将其原型设置为 `Citizen` 构造函数的原型，然后在新对象上调用 `Citizen` 构造函数。
JavaScript 最近获得了一些语法糖，允许声明类。这本质上将基于对象的形式（见示例 2-5）包装成一种对来自 Java 和 C# 等基于类语言的程序员更熟悉的形式。可以公平地说，类在基于前端的、基于浏览器的 JavaScript 中并没有真正流行起来，在一定程度上被强调可重用组件的新框架（如 React、Vue、Svelte）所取代。以下是我们将如何实现示例 2-5 中显示的 Citizen 对象：
```javascript
  constructor(name, country) {
    this.country = country






let groucho = new Citizen('Groucho M.', 'Freedonia');

// Out:
```
所以 JavaScript 的 `this` 比 Python 的 `self` 更加灵活，提供了更多自由，但也需要负责跟踪调用上下文，并且如果你使用它，需要确保在创建对象时总是使用 `new`。<sup>19</sup>
我包含了示例 2-5，其中展示了 JavaScript 对象实例化中的 `new`，因为你会经常遇到它的使用。但这种语法本身已经有点笨拙，当试图进行继承时会变得相当糟糕。ECMAScript 5 引入了 `Object.create` 方法，这是创建对象和实现继承的更好方式。我建议在自己的代码中使用它，但 `new` 可能仍会在某些第三方库中出现。
> 19 这是使用 ECMAScript 5 的 `'use strict;'` 指令的另一个原因，它可以提醒此类错误。
让我们使用 `Object.create` 来创建一个 `Citizen` 及其继承者 `Winner`。需要强调的是，JavaScript 有多种方式来实现这一点，但示例 2-6 展示了我发现的最简洁的方式，也是我个人偏好的模式。
#### 示例 2-6. 使用 Object.create 进行原型继承
```javascript
    setCitizen: function(name, country){
        this.country = country;
    },
        console.log('Citizen ' + this.name + ' from ' +
    }


    this.setCitizen(name, country);
    this.year = year;
};
Winner.logDetails = function(){
        this.country + ', category ' + this.category + ', year ' +
};
let albert = Object.create(Winner)

// Out:
// Physics, year 1921








let sel = d3.select('#viz')
    .attr('height', '400px')
```
❶ `attr` 方法返回调用它的 D3 选择，然后用于调用另一个 `attr` 方法。
方法链在 Python 中不常见，Python 通常提倡每行一条语句，以保持简洁和可读性。
### 枚举列表
在迭代列表的同时跟踪项目的索引通常很有用。Python 有一个非常方便的内置 `enumerate` 函数正是为此目的：
```python

    print(f'{i}: {n}')

Out:
1: Bob
```
JavaScript 的列表方法，如 `forEach` 以及函数式的 `map`、`reduce` 和 `filter`，将迭代项及其索引提供给回调函数：
```javascript

    console.log(i + ': ' + n);

0: Alice
2: Carol



(a, b) = (b, a)


def fibonacci(n):
    for i in range(n):
        x, y = y, x + y
```
如果你想忽略解包变量中的一个，可以使用下划线：
```python

print(f'{name}, {nationality}')
```
1 Python 3 有一个 `*` **运算符**，在这种情况下，我们可以用这个来解包变量：`name, *_, nationality = winner`
JavaScript 语言正在快速发展，最近获得了一些非常强大的**解构能力**。通过添加扩展运算符（`...`），这使得非常简洁的数据操作成为可能：
```javascript

// swap variables
// using the spread operator
```
❶ 与 Python 不同，你仍然需要声明要使用的所有变量。
### 集合
Python 最有用的“内置电池”之一是 `collections` 模块。它提供了一些专门的容器数据类型，以增强 Python 的标准集合。它有一个 `deque`，提供类似列表的容器，在两端进行快速附加和弹出；一个 `OrderedDict`，记住条目添加的顺序；一个 `defaultdict`，提供一个工厂函数来设置字典的默认值；以及一个 `Counter` 容器，用于计算可哈希对象等。我发现自己经常使用后三个。这里有几个例子：
```python


print(cntr)
print(cntr)
Counter({'C': 3, 'A': 2, 'F': 2, 'B': 1, 'E': 1})
```
```python

    d[item] += 1 ❷
d
defaultdict(<type 'int'>, {'A': 2, 'C': 3, 'B': 1, 'E': 1, 'F': 2})

OrderedDict(sorted(d.items(), key=lambda i: i[1])) ❸
OrderedDict([('B', 1), ('E', 1), ('A', 2), ('F', 2), ('C', 3)]) ❹










<script src="https://cdnjs.cloudflare.com/ajax/libs/underscore.js/1.13.1/underscore-min.js"></script>


let items = ['F', 'C', 'C', 'A', 'B', 'A', 'C', 'E', 'F'];
_.countBy(items) ①
Object {F: 2, C: 3, A: 2, B: 1, E: 1}




journeys = [
  {period:'evening', times:[35, 33],},
  {period:'evening', times:[24, 45, 27]},
];
let groups = _.groupBy(journeys, 'period');


let mTimes = _.pluck(groups['morning'], 'times');
let average = function(l){
    return sum/l.length;
console.log('Average morning time is ' + average(mTimes));
Average morning time is 33.81818181818182





let nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
let sum = nums.filter(x => x%2) ❶
    .reduce((total, current) => total + current, 0); ❸
console.log('Sum of the odd squares is ' + sum);





nums = range(10) ❶
odd_squares = [x * x for x in nums if x%2] ❷
Out:
```
❶ Python有一个方便的内置range函数，它也可以接受起始值、结束值和步长（例如，range(2, 8, 2) → (2, 4, 6)）。
❷ if条件测试x是否为奇数，任何通过此筛选的数字都会被平方并插入列表中。
❸ Python还有一个内置且常用的sum语句。
![](img/7a5d604429eaae7a8d5d0e870901869a_81_0.png)
Python的列表推导式可以使用递归控制结构，例如对迭代的项目应用第二个for/if表达式。虽然这可以创建简洁而强大的代码行，但它违背了Python的可读性原则，我不建议使用。即使是简单的列表推导式也并非那么直观，尽管它吸引了我们每个人心中的“精英黑客”，但您有可能创造出难以理解的代码。
Python的列表推导式非常适合基本的过滤和映射。它们确实缺乏JavaScript匿名函数的便利性（匿名函数是完全成熟的，拥有自己的作用域、控制块、异常处理等），但也有反对使用匿名函数的观点。例如，它们不可重用，而且由于没有名字，难以跟踪异常和进行调试。请参阅[Ultimate Courses](https://ultimatecourses.com/)了解一些有说服力的论点。话虽如此，对于像D3这样的库来说，将用于设置DOM属性和特性的那些小型、一次性的匿名函数替换为命名函数，将会过于繁琐，只会增加样板代码。
Python确实有函数式lambda表达式，我们将在下一节中探讨，但对于Python中必要时进行完整函数式处理，以及JavaScript中作为最佳实践，我们可以使用命名函数来增加我们的控制范围。对于我们的简单奇数平方示例，命名函数是人为的——但请注意，它们增加了列表推导式的第一眼可读性，这在函数变得更复杂时变得重要得多：
```

    return x%2
def sq(x):

```
对于JavaScript，类似的人为构造也可以增加可读性并促进DRY代码：21
```

...






from functools import reduce # 如果使用Python 3+
nums = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
odds = filter(lambda x: x % 2, nums)

odds_sq = map(lambda x: x * x, odds)
Out:
```
① 在这里，reduce方法为lambda提供了两个参数，lambda使用它们来返回冒号后的表达式。
## JavaScript闭包与模块模式
JavaScript中的关键概念之一是闭包，它本质上是一个嵌套函数声明，使用在外部（但非全局）作用域中声明的变量，这些变量在函数返回后仍然保持存活。闭包允许实现许多非常有用的编程模式，是该语言的一个常见特征。
让我们看看闭包最常见的用法之一，也是我们已经在模块模式（示例2-2）中见过的：暴露有限的API，同时能够访问本质上私有的成员变量。
闭包的一个简单例子是这个小计数器：
```
  let count = 0;
    count += inc;
  }
}
let inc2 = Counter(2); ②
Out:
inc2();
Current count: 4








function Counter(inc) {
  let api = {}
    count += inc
  }
    count -= inc
  }
    count = 0;
  }
  return api

cntr.add() // Current count: 3
cntr.sub() // Current count: 3
```
闭包在 JavaScript 中有各种用途，我建议你深入理解它们——当你开始研究别人的代码时，你会经常看到它们。以下是三篇特别优秀的网络文章，提供了许多关于闭包的良好用例：
*   [Mozilla 的介绍](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures)
*   Juriy Zaytsev 的 "Use Cases for JavaScript Closures"
Python 也有闭包，但远不如 JavaScript 那样广泛使用，这或许是因为一些虽然可克服但会导致代码略显笨拙的怪癖。为了说明这一点，示例 2-7 尝试复制前面的 JavaScript 计数器。
#### 示例 2-7. Python 计数器闭包的初次尝试
```python
    count = 0
        count += inc
    return add


cntr = get_counter(2)
Out:
UnboundLocalError: local variable 'count' referenced before assignment



...
    nonlocal count
...


def get_counter(inc):
    def add():
        print('Current count: ' + str(vars['count']))
```
这个技巧之所以有效，是因为我们没有给 `vars` 赋一个新值，而是修改了一个现有的容器，即使它不在局部作用域内，这也是完全有效的。
如你所见，JavaScript 开发者只需稍加努力，就能将他们的闭包技能迁移到 Python。用例是相似的，但 Python 作为一种更丰富的语言，包含了许多有用的内置工具，有更多选项可用于解决同一问题。闭包最常见用法可能是在 Python 的装饰器中。
装饰器本质上是函数包装器，它们在不改变函数本身的情况下扩展了函数的功能。它们是一个相对高级的概念，但你可以在 [The Code Ship](http://www.thecodeship.com/) 网站上找到用户友好的介绍。
这结束了我在数据可视化工作中经常使用的精选模式和技巧。毫无疑问，你也会形成自己的一套，但我希望这些能助你一臂之力。
## 速查表
作为便捷的参考指南，图 2-2 到图 2-7 包含了一组用于转换 Python 和 JavaScript 之间基本操作的速查表。
![](img/7a5d604429eaae7a8d5d0e870901869a_86_0.png)
![](img/7a5d604429eaae7a8d5d0e870901869a_86_1.png)
| JavaScript | Python |
| `var studentData = [` | `student_data = [` |
| `    'scores':[68, 75, 56, 81]},` | `    'scores':[68, 75, 56, 81]},` |
| `    'scores':[75, 90, 64, 88]}` | `    'scores':[75, 90, 64, 88]}` |
| `studentData.forEach(function(sdata){` | `s_data = student_data` |
| `        .reduce(function(prev, current){` | `    av = sum(data['scores'])\\` |
| `        },0) / sdata.scores.length;` | `    sdata['average'] = av` |
| `console.log(sdata.name + " scored " + sdata.average);` | `print("5 scored %d"% (sdata.name, sdata.average));` |
| `...` | `...` |
| `do{` | `    if i >= 10:` |
| `}` | |
| *camelCase vs underscored* | *换行符* |
| *一等函数式方法* | |
### 图 2-4. 循环和迭代
| JavaScript | Python |
| `if(x === 'foo'){` | `if x === 'foo':` |
| `else if(x === 'bar'){` | `elif x === 'bar':` |
| `else{` | `else:` |
| `if(x === foo && y !== bar){...` | `if x === foo and y !== bar:` |
| `    .indexOf(s) != -1){...` | `    ...` |
| `    case bar:` | |
| `    case baz: ...` | |
| `        return false;` | |
















file = open('data.txt')








nobel_winners = [
  'name': 'Albert Einstein',
  'gender': 'male',
 {'category': 'Physics',
  'nationality': 'British',
  'year': 1933},
  'name': 'Marie Curie',
  'gender': 'female',
]






f = open('data/nobel_winners.csv', 'w')


cols = nobel_winners[0].keys()

    f.write(','.join(cols) + '\n')
    for o in nobel_winners:
        f.write(','.join(row) + '\n')

- 按字母顺序对列进行排序。
- `join` 将一个字符串列表（这里的 `cols`）连接成一个字符串，由初始字符串（即 "category,name,..."）连接。


with open('data/nobel_winners.csv') as f:
        print(line)

Out:
Physics,Albert Einstein,Swiss,male,1921
Chemistry,Marie Curie,Polish,female,1911




nobel_winners = [
   'name': 'Albert Einstein',
   'gender': 'male',
  ...
```
将我们的 `nobel_winners` 数据（参见示例 3-1）写入 CSV 文件是一件相当简单的事情。`csv` 有一个专用的 `DictWriter` 类，可以将我们的字典转换为 CSV 行。我们需要做的唯一显式簿记工作是使用字典的键作为字段（即 "category, name, nationality, gender"）向 CSV 文件写入一个表头：
```

    fieldnames = nobel_winners[0].keys() ❶
    writer = csv.DictWriter(f, fieldnames=fieldnames)
    for w in nobel_winners:
```
- ❶ 你需要显式地告诉写入器使用哪些字段名（在这种情况下，是 'category', 'name' 等键）。
- ❸ 写入 CSV 文件的表头（"category, name,..."）。
你读取 CSV 文件的频率可能比写入它们的频率更高。¹ 让我们读回我们刚刚写入的 `nobel_winners.csv` 文件。
如果你只想使用 `csv` 作为功能强大且适应性极强的文件行读取器，几行代码就能产生一个方便的迭代器，它可以将 CSV 行作为字符串列表提供给你：
```
    reader = csv.reader(f)
        print(row)

Out:
['Physics', 'Albert Einstein', 'Swiss', 'male', '1921']
['Chemistry', 'Marie Curie', 'Polish', 'female', '1911']




import csv
with open('data/nobel_winners.csv') as f:
    nobel_winners = list(reader) #

nobel_winners
[OrderedDict([('category', 'Physics'),
               ('nationality', 'Swiss'),
               ('year', '1921')]),
               ('name', 'Paul Dirac'),
               ... ])]



for w in nobel_winners:
```
为了更灵活，我们可以轻松地从年份列创建一个 Python datetime 对象：
```

dt
```
`csv` 读取器不会从文件中推断数据类型，而是将所有内容解释为字符串。pandas，Python 首屈一指的数据处理库，会尝试猜测数据列的正确类型，通常会成功。我们将在后面的 pandas 专用章节中看到它的实际应用。
`csv` 有几个有用的参数可以帮助解析 CSV 家族的成员：
- **dialect**：默认为 'excel'；指定一组特定于方言的参数。`excel-tab` 是有时使用的替代方案。
- **quotechar**：默认情况下使用双引号，但你偶尔会发现 `|` 或 `` ` ``。
你可以在 [Python 在线文档](https://docs.python.org/3/library/csv.html) 中找到 `csv` 的完整参数集。
既然我们已经成功使用 `csv` 模块写入和读取了目标数据，让我们将从 CSV 派生的 `nobel_winners` 字典传递给 `json` 模块。
### JSON
在本节中，我们将使用 Python 的 `json` 模块来写入和读取我们的 `nobel_winners` 数据。让我们回顾一下我们正在使用的数据：
```
    {'category': 'Physics',
     'nationality': 'Swiss',
     'year': 1921},
]





from datetime import datetime
json.dumps(datetime.now())
...
is not JSON serializable




import datetime

    def default(self, obj):
            return obj.isoformat()
            return json.JSONEncoder.default(self, obj)
def dumps(obj):
```
- 子类化 `JSONEncoder`，以创建一个定制的日期处理编码器。
- 使用 `cls` 参数来设置自定义日期编码器。
让我们看看我们新的 `dumps` 方法如何处理一些 `datetime` 数据：
```python
now_str
'{"time": "2021-11-16T16:41:14.650802"}'




In [0]: from datetime import datetime
In [1]: time_str = '2021/01/01 12:32:11'
In [2]: dt = datetime.strptime(time_str, '%Y/%m/%d %H:%M:%S')
In [3]: dt
```
`strptime` 尝试使用各种指令（如 `%Y` 表示带世纪的年份，`%H` 表示零填充的小时数）将时间字符串与格式字符串进行匹配。如果匹配成功，它将创建一个 Python datetime 实例。有关可用指令的完整列表，请参阅 Python 文档。
如果 `strptime` 接收到的时间字符串与其格式不匹配，它会抛出一个方便的 `ValueError`：
```python
--------------------------------------------------------------------
<ipython-input-111-af657749a9fe> in <module>()
                               '%Y/%m/%d %H:%M:%S')
ValueError: time data '1/2/2021 12:32:11' does not match format '%Y/%m/%d %H:%M:%S'


data = [
    {'id': 1, 'date': '2021/11/02 02:32:00'},
]
for d in data:
        d['date'] = datetime.strptime(d['date'],
    except ValueError:
    except ValueError:
# Out:
```
Python 的 `dateutil` 模块有一个解析器，可以合理地解析大多数日期和时间，这可能是处理此类问题的良好基础。
现在我们已经处理了两种最流行的数据文件格式，让我们转向更强大的工具，看看如何从 SQL 和 NoSQL 数据库中读取数据，以及如何将数据写入这些数据库。
### SQL
对于与 SQL 数据库交互，SQLAlchemy 是最流行的，也是我认为最好的 Python 库。如果速度和效率是问题所在，它允许你使用原始 SQL 指令，但它也提供了一个强大的对象关系映射（ORM），使你能够使用高级的、Pythonic 的 API 来操作 SQL 表，本质上将它们视为 Python 类。
使用 SQL 读写数据同时允许用户将这些数据作为 Python 容器来处理，这是一个复杂的过程。尽管 SQLAlchemy 比低级 SQL 引擎用户友好得多，但它仍然是一个相当复杂的库。我将在此介绍基础知识，并以我们的数据作为目标，但我鼓励你花一些时间阅读 [SQLAlchemy](https://www.sqlalchemy.org/) 上相当出色的文档。让我们回顾一下我们准备读写 `nobel_winners` 数据集：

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

让我们首先使用 SQLAlchemy 将我们的目标数据写入一个 SQLite 文件，从创建数据库引擎开始。

### 创建数据库引擎

开始 SQLAlchemy 会话时，你需要做的第一件事是创建数据库引擎。此引擎将与相关数据库建立连接，并对 SQLAlchemy 生成的通用 SQL 指令以及返回的数据执行任何必要的转换。

几乎所有流行的数据库都有对应的引擎，还有一个*内存*选项，它将数据库保存在 RAM 中，允许快速访问以便测试。这些引擎的优点是它们是可互换的，这意味着你可以使用方便的基于文件的 SQLite 数据库进行开发，然后在生产环境中只需更改一个配置字符串，就可以切换到更工业化的数据库，如 PostgreSQL。完整的可用引擎列表请查看 [SQLAlchemy](http://sqlalchemy.org)。

指定数据库 URL 的格式是：

```
dialect+driver://username:password@host:port/database
```

因此，要连接到在 localhost 上运行的 'nobel_winners' MySQL 数据库，需要类似以下的代码。注意，`create_engine` 此时实际上并未发出任何 SQL 请求，而只是设置好了进行操作的框架：

```python
engine = create_engine(
    'mysql://kyran:mypsswd@localhost/nobel_winners')
```

我们将使用基于文件的 SQLite 数据库，将 `echo` 参数设置为 `True`，这将输出 SQLAlchemy 生成的任何 SQL 指令。注意冒号后使用了三个反斜杠：

```python
from sqlalchemy import create_engine

engine = create_engine(
    'sqlite:///data/nobel_winners.db', echo=True)
```

SQLAlchemy 提供了多种与数据库交互的方式，但我建议使用较新的声明式风格，除非有充分的理由使用更底层和更细粒度的方式。本质上，在声明式映射中，你从一个基类派生出你的 Python SQL 表类，SQLAlchemy 会内省它们的结构和关系。更多详情请参见 [SQLAlchemy](http://sqlalchemy.org)。

### 定义数据库表

我们首先使用 `declarative_base` 创建一个 `Base` 类。这个基类将用于创建表类，SQLAlchemy 将根据这些表类创建数据库的表模式。你可以以相当 Pythonic 的方式使用这些表类与数据库交互：

```python
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()
```

需要注意的是，为测试和生产使用不同的数据库配置可能是个糟糕的主意。

关于此*延迟初始化*的详细信息，请参见 [SQLAlchemy](http://sqlalchemy.org)。

```python
import json

with open('data/nobel_winners.json', 'w') as f:
    json.dump(nobel_winners, f)

open('data/nobel_winners.json').read()
Out: '[{"category": "Physics", "name": "Albert Einstein",
"gender": "male", "year": 1921,
"nationality": "Swiss"}, {"category": "Physics",
"nationality": "British", "year": 1933, "name": "Paul Dirac",
"gender": "male"}, {"category": "Chemistry", "nationality":
"Polish", "year": 1911, "name": "Marie Curie", "gender":
"female"}]'
```

读取（或加载）JSON 文件同样简单。我们只需将打开的 JSON 文件传递给 json 模块的 `load` 方法：

```python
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
 ... ]
```

请注意，与我们的 CSV 文件转换不同，year 列的整数类型得以保留。

`json` 有 `loads` 和 `dumps` 方法，它们是文件访问方法的对应物，用于将 JSON 字符串加载到 Python 容器，以及将 Python 容器转储为 JSON 字符串。



请注意，大多数SQL库要求你正式定义表模式。这与像MongoDB这样的无模式NoSQL变体形成对比。我们将在本章稍后介绍Dataset库，它支持无模式SQL。

使用这个Base，我们定义各种表——在我们的例子中，是一个单独的Winner表。示例3-3展示了如何继承Base并使用SQLAlchemy的数据类型来定义表模式。注意`__tablename__`成员，它将用于命名SQL表并作为检索的关键字，以及可选的自定义`__repr__`方法，它将在打印表行时使用。

*示例3-3. 定义一个SQL数据库表*

```python
from sqlalchemy import Column, Integer, String, Enum
# ...

class Winner(Base):
    __tablename__ = 'winners'
    id = Column(Integer, primary_key=True)
    category = Column(String)
    name = Column(String)
    nationality = Column(String)
    year = Column(Integer)
    gender = Column(Enum('male', 'female'))
    def __repr__(self):
        return "<Winner(name='%s', category='%s', year='%s')>" \
        % (self.name, self.category, self.year)
```

在示例3-3中声明了我们的Base子类后，我们向其元数据的`create_all`方法提供数据库引擎，以创建我们的数据库。⁵ 因为我们在创建引擎时将`echo`参数设置为`True`，所以我们可以在命令行中看到SQLAlchemy生成的SQL指令：

```python
Base.metadata.create_all(engine)
```

```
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
)
...
2021-11-16 17:58:34,742 INFO sqlalchemy.engine.Engine COMMIT
```

⁵ 这假设数据库尚不存在。如果已存在，Base将用于创建新的插入并解释检索。

声明了新的winners表后，我们可以开始向其中添加获奖者实例。

### 使用会话添加实例

既然我们已经创建了数据库，我们需要一个会话来与之交互：

```python
from sqlalchemy.orm import sessionmaker

Session = sessionmaker(bind=engine)
session = Session()
```

我们现在可以使用我们的`Winner`类来创建实例和表行，并将它们添加到会话中：

```python
albert = Winner(**nobel_winners[0])
session.add(albert)
session.new
```

```
Out: IdentitySet([<Winner(name='Albert Einstein', category='Physics', year='1921')>])
```

Python便捷的`**`运算符将我们的第一个`nobel_winners`成员解包为键值对：`(name='Albert Einstein', category='Physics'...)`。

`new`是已添加到此会话的所有项目的集合。
请注意，所有的数据库插入和删除都在Python中进行。只有在我们使用`commit`方法时，数据库才会被更改。

尽量减少提交次数，让SQLAlchemy在幕后施展其魔力。当你提交时，你的各种数据库操作应该被SQLAlchemy总结并以高效的方式传达。提交涉及建立数据库握手和协商事务，这通常是一个缓慢的过程，你应该尽可能限制它，充分利用SQLAlchemy的记账能力。

正如`new`方法所示，我们已将一个`Winner`添加到会话中。我们可以使用`expunge`移除该对象，留下一个空的`IdentitySet`：

```python
session.expunge(albert)
session.new
```

```
Out: IdentitySet([])
```

从会话中移除该实例（有一个`expunge_all`方法，用于移除已添加到会话的所有新对象）。

此时，尚未发生任何数据库插入或删除。让我们将`nobel_winners`列表的所有成员添加到会话中并提交到数据库：

```python
winner_rows = [Winner(**w) for w in nobel_winners]
session.add_all(winner_rows)
session.commit()
```

```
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

现在我们已经将`nobel_winners`数据提交到了数据库，让我们看看我们可以用它做什么，以及如何重新创建示例3-1中的目标列表。

### 查询数据库

要访问数据，你需要使用会话的`query`方法，其结果可以被过滤、分组和交集，从而允许完整的标准SQL数据检索范围。你可以在SQLAlchemy文档中查看可用的查询方法。现在，我将快速介绍一些针对我们诺贝尔数据集的最常见查询。

让我们首先计算winners表中的行数：

```python
session.query(Winner).count()
```

```
Out: 3
```

接下来，让我们检索所有瑞士获奖者：

```python
result = session.query(Winner).filter_by(nationality='Swiss')
list(result)
```

```
Out:
[<Winner(name='Albert Einstein', category='Physics',
year='1921')>]
```

`filter_by`使用关键字表达式；其SQL表达式对应物是`filter`——例如，`filter(Winner.nationality == 'Swiss')`。注意`filter`中使用的布尔等值`==`。

现在，让我们获取所有非瑞士的物理获奖者：

```python
result = session.query(Winner).filter(
                    Winner.category == 'Physics',
                    Winner.nationality != 'Swiss')
list(result)
```

```
Out:
[<Winner(name='Paul Dirac', category='Physics', year='1933')>]
```

以下是根据ID号获取行的方法：

```python
session.query(Winner).get(3)
```

```
Out: <Winner(name='Marie Curie', category='Chemistry', year='1911')>
```

现在，让我们按年份顺序检索获奖者：

```python
res = session.query(Winner).order_by('year')
list(res)
```

```
Out:
[<Winner(name='Marie Curie', category='Chemistry',
year='1911')>,
 <Winner(name='Albert Einstein', category='Physics',
year='1921')>,
 <Winner(name='Paul Dirac', category='Physics', year='1933')>]
```

要重建我们的目标列表，当将会话查询返回的`Winner`对象转换为Python字典时，需要一点努力。让我们编写一个小函数，从一个SQLAlchemy类创建一个字典。我们将使用一点表内省来获取列标签（参见示例3-4）。

*示例3-4. 将SQLAlchemy实例转换为字典*

```python
def inst_to_dict(inst, delete_id=True):
    dat = {}
    for column in inst.__table__.columns: ❶
        dat[column.name] = getattr(inst, column.name)
    if delete_id:
        dat.pop('id') ❷
    return dat
```

❶ 访问实例的表类以获取列对象列表。
❷ 如果`delete_id`为真，则删除SQL主ID字段。

我们可以使用示例3-4来重建我们的`nobel_winners`目标列表：

```python
winner_rows = session.query(Winner)
nobel_winners = [inst_to_dict(w) for w in winner_rows]
nobel_winners
```

```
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

```python
marie = session.query(Winner).get(3)
marie.nationality = 'French'
session.dirty
```

```
Out:
IdentitySet([<Winner(name='Marie Curie', category='Chemistry', year='1911')>])
```

1.  获取玛丽·居里，国籍为波兰。
2.  `dirty`显示任何尚未提交到数据库的已更改实例。

让我们提交玛丽的更改，并检查她的国籍是否已从波兰更改为法国：

```python
session.commit()
```

```
Out:
INFO:sqlalchemy.engine.base.Engine:UPDATE winners SET nationality=? WHERE winners.id = ?
INFO:sqlalchemy.engine.base.Engine:('French', 3)
...
```

```python
session.dirty
```

```
Out: IdentitySet([])
```

```python
session.query(Winner).get(3).nationality
```

```
Out: 'French'
```

除了更新数据库行，你还可以删除查询结果：

```python
session.query(Winner).filter_by(name='Albert Einstein').delete()
```

```
Out:
INFO:sqlalchemy.engine.base.Engine:DELETE FROM winners WHERE winners.name = ?
INFO:sqlalchemy.engine.base.Engine:('Albert Einstein',)
1
```

```python
list(session.query(Winner))
```

```
Out:
[<Winner(name='Paul Dirac', category='Physics', year='1933')>,
 <Winner(name='Marie Curie', category='Chemistry', year='1911')>]
```

你也可以在需要时使用声明式类的`__table__`属性删除整个表：

```python
Winner.__table__.drop(engine)
```

在本节中，我们处理了一个单一的获奖者表，该表没有任何外键或与其他表的关系，类似于CSV或JSON文件。SQLAlchemy在处理多对一、一对多及其他数据库表关系时，通过向查询方法提供多个表类或显式使用查询的join方法，提供了与使用隐式连接进行基本查询同等程度的便利性。更多详情请查阅[SQLAlchemy文档中的示例](https://docs.sqlalchemy.org/)。

### 使用Dataset简化SQL

最近我发现自己经常使用的一个库是Dataset，它是一个旨在使与SQL数据库交互比使用现有强大工具（如SQLAlchemy）更简单、更Python化的模块。⁶ Dataset试图通过移除许多传统库（如SQLAlchemy）所要求的、大量的形式化样板代码（例如模式定义），来提供与使用无模式NoSQL数据库（如MongoDB）时相似的便利程度。Dataset构建在SQLAlchemy之上，这意味着它几乎适用于所有主要数据库，并能够利用这个顶级库的功能、健壮性和成熟度。让我们看看它如何处理读写我们的目标数据集（来自示例3-1）。

让我们使用刚刚创建的SQLite `nobel_winners.db`数据库来测试Dataset。首先，我们使用与SQLAlchemy相同的URL/文件格式连接到SQL数据库：

```python
import dataset

db = dataset.connect('sqlite:///data/nobel_winners.db')
```

要获取我们的获奖者列表，我们使用其名称作为键从`db`数据库中抓取一个表，然后使用不带参数的`find`方法来返回所有获奖者：

```python
wtable = db['winners']
winners = wtable.find()
winners = list(winners)
winners
#Out:
#[OrderedDict([('id', 1), ('name', 'Albert Einstein'),
# ('category', 'Physics'), ('year', 1921), ('nationality',
# 'Swiss'), ('gender', 'male')]), OrderedDict([('id', 2),
# ('name', 'Paul Dirac'), ('category', 'Physics'),
# ('year', 1933), ('nationality', 'British'), ('gender',
# 'male')]), OrderedDict([('id', 3), ('name', 'Marie
# Curie'), ('category', 'Chemistry'), ('year', 1911),
# ('nationality', 'Polish'), ('gender', 'female')])]]
```

注意，Dataset的`find`方法返回的实例是`OrderedDict`（有序字典）。这些有用的容器是Python `dict`类的扩展，其行为与字典相同，但能记住项目插入的顺序，这意味着你可以保证迭代结果、弹出最后插入的项目等等。这是一个非常方便的额外功能。

对于数据操作者来说，最实用的Python“内置电池”之一是`collections`模块，这也是Dataset的`OrderedDict`的来源。其中的`defaultdict`和`Counter`类特别有用。请查阅Python文档了解可用内容。

让我们用Dataset重新创建我们的获奖者表，先删除现有的表：

```python
wtable = db['winners']
wtable.drop()

wtable = db['winners']
wtable.find()
#Out:[]
```

要重新创建我们已删除的获奖者表，我们不需要像使用SQLAlchemy那样定义模式（参见第63页“定义数据库表”）。Dataset会从我们添加的数据中推断模式，并隐式地完成所有SQL创建。这是在使用基于集合的NoSQL数据库时习惯的那种便利。让我们使用我们的nobel_winners数据集（示例3-1）来插入一些获奖者字典。我们使用数据库事务和`with`语句来高效地插入对象并提交它们：

```python
with db as tx: ①
    tx['winners'].insert_many(nobel_winners)
```

① 使用`with`语句保证事务`tx`被提交到数据库。

让我们检查一切是否顺利：

```python
list(db['winners'].find())
Out:
```

> 7 参阅此文档了解如何使用事务来组合更新的更多细节。

```python
[OrderedDict([('id', 1), ('name', 'Albert Einstein'),
('category', 'Physics'), ('year', 1921), ('nationality',
'Swiss'), ('gender', 'male')])],
...
]
```

获奖者已被正确插入，并且他们的插入顺序由`OrderedDict`保留。

Dataset非常适合基本的基于SQL的工作，特别是检索你可能希望处理或可视化的数据。对于更高级的操作，它允许你通过`query`方法回退到SQLAlchemy的核心API。

既然我们已经介绍了使用SQL数据库的基础知识，让我们看看Python如何让使用最流行的NoSQL数据库同样轻松。

### MongoDB

像MongoDB这样的以文档为中心的数据存储为数据处理者提供了极大的便利。与所有工具一样，NoSQL数据库有适用和不适用的场景。如果你的数据已经过精炼和处理，并且不预计需要SQL强大的、基于优化表连接的查询语言，MongoDB最初可能更容易使用。MongoDB特别适合网络数据可视化，因为它使用二进制JSON（BSON）作为其数据格式。BSON是JSON的扩展，可以处理二进制数据和日期时间对象，并且与JavaScript配合得非常好。

让我们回顾一下我们打算读写的目标数据集：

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

用Python创建一个MongoDB集合只需要几行代码：

```python
from pymongo import MongoClient

client = MongoClient()
db = client.nobel_prize
coll = db.winners
```

- **❶** 创建一个Mongo客户端，使用默认的主机和端口。
- **❷** 创建或访问`nobel_prize`数据库。
- **❸** 如果存在`winners`集合，将检索它；否则（如本例所示），创建它。

### 使用常量访问MongoDB

使用点符号和方括号键访问来访问和创建MongoDB数据库涉及相同的操作：

```python
db = client.nobel_prize
db = client['nobel_prize']
```

这一切都很方便，但这意味着一个拼写错误，比如`noble_prize`，可能会创建一个不需要的数据库，并导致未来的操作无法更新正确的数据库。因此，我建议使用常量字符串来访问你的MongoDB数据库和集合：

```python
DB_NOBEL_PRIZE = 'nobel_prize'
COLL_WINNERS = 'winners'

db = client[DB_NOBEL_PRIZE]
coll = db[COLL_WINNERS]
```

MongoDB数据库默认运行在本地主机的27017端口，但可以位于网络上的任何位置。它们也接受可选的用户名和密码。示例3-5展示了如何创建一个简单的工具函数来访问我们的数据库，并设置标准的默认值。

#### 示例3-5. 访问MongoDB数据库

```python
from pymongo import MongoClient

def get_mongo_database(db_name, host='localhost',\
                      port=27017, username=None, password=None):
    """ 从MongoDB获取具名数据库，带或不带认证 """
    # 建立带或不带认证的Mongo连接
    if username and password:
        mongo_uri = 'mongodb://%s:%s@%s/%s'\
        (username, password, host, db_name)
        conn = MongoClient(mongo_uri)
    else:
        conn = MongoClient(host, port)

    return conn[db_name]
```

1. 我们在MongoDB URI（统一资源标识符）中指定数据库名称，因为用户可能没有该数据库的通用权限。

我们现在可以创建一个诺贝尔奖数据库并添加我们的目标数据集（示例3-1）。让我们首先使用字符串常量作为访问键，获取一个获奖者集合：

```python
db = get_mongo_database(DB_NOBEL_PRIZE)
coll = db[COLL_WINNERS]
```

插入我们的诺贝尔奖数据集就变得非常简单：

```python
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

生成的`ObjectId`数组可用于未来的检索，但MongoDB已经在我们的`nobel_winners`列表上留下了它的印记，添加了一个隐藏的id属性。⁸

MongoDB的`ObjectId`具有相当多隐藏的功能，远不止是一个简单的随机标识符。例如，你可以获取`ObjectId`的生成时间，这使你能够访问一个方便的时间戳：

```python
import bson
oid = bson.ObjectId()
oid.generation_time
Out: datetime.datetime(2015, 11, 4, 15, 43, 23...
```

完整详情请参阅[MongoDB BSON文档](https://docs.mongodb.com/manual/reference/bson-types/)。

现在我们已经在`winners`集合中存储了一些项目，MongoDB使得查找它们变得非常容易，其`find`方法接受一个字典查询：

```python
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

> 8 MongoDB的一个很酷的特性是ObjectId是在客户端生成的，无需查询数据库获取它们。



存在一些以美元符号为前缀的特殊操作符，用于进行复杂的查询。让我们使用 `$gt`（大于）操作符来查找1930年之后的所有获奖者：

```python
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

你也可以使用布尔表达式，例如，查找1930年之后的所有获奖者或所有女性获奖者：

```python
res = coll.find({'$or':[{'year': {'$gt': 1930}},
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

你可以在 MongoDB 文档中找到可用查询表达式的完整列表。

作为最后的测试，让我们将新的获奖者集合转回 Python 字典列表。我们将为此任务创建一个实用函数：

```python
def mongo_coll_to_dicts(dbname='test', collname='test',
                       query={}, del_id=True, **kw):
    db = get_mongo_database(dbname, **kw)
    res = list(db[collname].find(query))
    if del_id:
        for r in res:
            r.pop('_id')
    return res
```

空的查询字典 `{}` 将找到集合中的所有文档。`del_id` 是一个标志，默认情况下用于从条目中移除 MongoDB 的 ObjectIds。

我们现在可以创建目标数据集了：

```python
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

MongoDB 的无模式数据库非常适合在独立工作或小型团队中进行快速原型开发。特别是在大型代码库中，可能会遇到一个节点，此时正式的模式会成为有用的参考和完整性检查；在选择数据模型时，文档形式易于适应是一个额外的优点。能够将 Python 字典作为查询传递给 PyMongo，以及能够使用客户端生成的 ObjectIds，是另外几个便利之处。

我们现在已经将示例 3-1 中的 nobel_winners 数据通过了所有需要的文件格式和数据库。在总结之前，让我们考虑处理日期和时间的特殊情况。

## 处理日期、时间和复杂数据

能够轻松处理日期和时间对数据可视化工作至关重要，但也可能相当棘手。将日期或日期时间表示为字符串有很多种方式，每种方式都需要单独的编码或解码。因此，在自己的工作中最好确定一种格式，并鼓励他人也这样做。我建议使用国际标准化组织（ISO）8601 时间格式作为日期和时间的字符串表示，并使用协调世界时（UTC）形式。⁹ 以下是几个 ISO 8601 日期和日期时间字符串的示例：

- `2021-09-23`
  一个日期（Python/C 格式代码 '%Y-%m-%d'）
- `2021-09-23T16:32:35Z`
  一个 UTC（时间后的 Z）日期和时间（'T%H:%M:%S'）
- `2021-09-23T16:32+02:00`
  一个比 UTC 早两小时（+02:00）的偏移量（例如，中欧时间）

⁹ 要从 UTC 获取实际的本地时间，你可以存储一个时区偏移量，或者更好的做法是，从地理坐标推导出来；这是因为时区并不完全遵循经线。

请注意，准备好处理不同时区的重要性。这些时区并不总是在经线上（参见 [Wikipedia 的 Time Zone 条目](https://en.wikipedia.org/wiki/Time_zone))，并且通常获得准确时间的最佳方式是使用 UTC 时间加上地理位置。

ISO 8601 是 JavaScript 使用的标准，在 Python 中也很容易处理。作为 Web 数据可视化开发者，我们的主要关注点是创建一种字符串表示，可以通过 JSON 在 Python 和 JavaScript 之间传递，并且在两端都能轻松编码和解码。

让我们以一个 Python `datetime` 对象的形式获取一个日期和时间，将其转换为字符串，然后看看该字符串如何被 JavaScript 使用。

首先，我们生成 Python `datetime`：

```python
from datetime import datetime

d = datetime.now()
d.isoformat()
Out:
'2021-11-16T22:55:48.738105'
```

然后可以将此字符串保存到 JSON 或 CSV 中，由 JavaScript 读取，并用于创建 Date 对象：

```javascript
// JavaScript
d = new Date('2021-11-16T22:55:48.738105')
> Tue Nov 16 2021 22:55:48 GMT+0000 (Greenwich Mean Time)
```

我们可以使用 `toISOString` 方法将日期时间转回 ISO 8601 字符串形式：

```javascript
// JavaScript
d.toISOString()
> '2021-11-16T22:55:48.738Z'
```

最后，我们可以将字符串读回 Python。

如果你知道处理的是 ISO 格式的时间字符串，Python 的 `dateutil` 模块应该能完成这项工作。<sup>10</sup> 但你可能想要对结果进行完整性检查：

```python
from dateutil import parser

d = parser.parse('2021-11-16T22:55:48.738Z')
d
Out:
datetime.datetime(2021, 11, 16, 22, 55, 48, 738000,
tzinfo=tzutc())
```

<sup>10</sup> 要安装，只需运行 `pip install python-dateutil`。`dateutil` 是 Python `datetime` 的一个相当强大的扩展；可以在 [Read the Docs](https://dateutil.readthedocs.io/) 上查看它。

请注意，在从 Python 到 JavaScript 再返回的过程中，我们丢失了一些精度，因为后者处理的是毫秒而不是微秒。这在数据可视化工作中不太可能成为问题，但为了以防出现奇怪的时序错误，最好记住这一点。

## 总结

本章旨在让你能够熟练使用 Python 在各种文件格式和数据库之间移动数据，这些格式和数据库是数据可视化开发者可能遇到的。有效且高效地使用数据库是一项需要一段时间学习的技能，但你现在应该已经能够舒适地完成大多数数据可视化用例的基本读写操作。

既然我们已经为数据可视化工具链提供了关键的润滑剂，让我们开始掌握接下来的章节所需的基本 Web 开发技能。

# Web 开发入门

本章介绍你将需要的核心 Web 开发知识，以便理解你抓取数据的网页，并构建你想要作为 JavaScript 可视化骨架的网页。正如你将看到的，在现代 Web 开发中，一点知识就能走得很远，特别是当你的重点是构建独立的可视化而不是整个网站时（更多详情请参见第 80 页的“单页应用”）。

通常的注意事项适用：本章既是参考，也是教程。这里可能有一些你已经知道的内容，所以可以随意跳过，直接阅读新材料。

## 全局概览

简陋的网页是万维网（WWW）——互联网中被人使用的部分——的基本构建块，它由各种类型的文件构成。除了多媒体文件（图像、视频、声音等）之外，关键元素是文本，包括超文本标记语言（HTML）、层叠样式表（CSS）和 JavaScript。这三者，连同任何必要的数据文件，使用超文本传输协议（HTTP）进行传递，并用于构建你在浏览器窗口中看到和交互的页面，该页面由文档对象模型（DOM）描述，这是一个层次树，你的内容悬挂其上。对这些元素如何交互的基本理解对于构建现代 Web 可视化至关重要，本章的目标是让你快速掌握。

Web 开发是一个庞大的领域，这里的目标不是让你成为一个完全成熟的 Web 开发者。我假设你希望尽可能减少必须进行的 Web 开发工作，只专注于构建现代可视化所必需的那部分。为了构建像 d3js.org 上展示的那种可视化，发布

在《纽约时报》上发表，或被整合到基础交互式数据仪表板中，你实际上需要的网页开发技能少得出奇。你辛勤工作的成果应该能轻松地被负责该工作的人员添加到更大的网站中。对于小型个人网站而言，你自己整合这些可视化也足够简单。

### 单页应用

*单页应用程序*（SPAs）是使用 JavaScript 动态组装的网络应用程序（或整个网站），通常基于轻量级的 HTML 骨架和可以通过 class 和 ID 属性动态应用的 CSS 样式构建。许多现代数据可视化都符合这一描述，包括本书将要构建的诺贝尔奖可视化案例。

单页应用通常是自包含的，其根文件夹可以轻松地融入现有网站或独立运行，只需 Apache 或 NGINX 等 HTTP 服务器即可。
以单页应用的视角来思考我们的数据可视化，可以大大减轻 JavaScript 可视化在网页开发方面的认知负担，让我们能够专注于编程挑战。将可视化部署到网上所需的技能仍然相当基础，并且很快就能物有所值。这通常会是别人的工作。

## 工具准备

如你所见，制作现代数据可视化所需的网页开发工具，不过是一个像样的文本编辑器、现代浏览器和一个终端（*图 4-1*）。我将介绍我认为网页开发编辑器所需的基本要求，以及一些非必需但实用的功能。

我首选的浏览器开发工具是 [Chrome 的 Web 开发者工具套件](https://example.com)，它在所有平台上免费提供。它有许多标签页划分的功能，我将在本章介绍以下几项：

你需要一个终端来查看输出、启动本地 Web 服务器，或许还可以用 IPython 解释器来勾勒想法。如今，我倾向于使用基于浏览器的 [Jupyter notebooks](https://example.com) 作为 Python 数据可视化*草稿本*——其关键优势之一是会话以笔记本（*.ipynb*）文件的形式持久化，你可以用它在日后重新启动会话。你还可以通过嵌入式图表迭代式地探索数据。我们将在[第三部分](https://example.com)中好好利用这一点。

-   *元素*标签页，允许你探索网页的结构、其 HTML 内容、CSS 样式和 DOM 呈现
-   *源代码*标签页，你大部分的 JavaScript 调试将在此进行

![img](img/7a5d604429eaae7a8d5d0e870901869a_118_0.png)

### 编辑器

-   支持多语言
-   语法高亮
-   代码检查（Linting）
-   舒适易用

![img](img/7a5d604429eaae7a8d5d0e870901869a_118_1.png)

### 浏览器

-   现代化
-   良好的 JavaScript 引擎
-   强大的调试器
-   符合 SVG 标准
-   拥有良好的 WebGL 支持是加分项

![img](img/7a5d604429eaae7a8d5d0e870901869a_118_2.png)

![img](img/7a5d604429eaae7a8d5d0e870901869a_118_3.png)

### 控制台

-   服务器日志
-   Python 模块的输出/日志

*图 4-1. 主要的网页开发工具*

在讨论你真正需要什么之前，让我们先澄清一些你刚开始时不需要的东西，顺便破除几个迷思。

### 关于 IDE、框架和工具的迷思

未来的 JavaScript 开发者中普遍存在一种假设：为 Web 编程需要一套复杂的工具集，主要是企业级开发者——以及其他地方的开发者——都在使用的智能开发环境（IDE）。这可能成本高昂，并且带来了额外的学习曲线。好消息是，你只需一个像样的文本编辑器，就能创建专业级的 Web 数据可视化。事实上，在你开始接触现代 JavaScript 框架（在你掌握 Web 开发基础之前，我会建议你暂缓尝试）之前，IDE 并没有提供太大优势，而且通常性能更差。另一个好消息是，免费（如啤酒般免费）的轻量级 Visual Studio Code IDE（VSCode）已成为事实上的 Web 开发标准。如果你已经在使用 VSCode，或者想要更多功能，它是跟随本书学习的一个得力工具。

还有一个普遍的迷思是，如果不使用某种框架，就无法高效地进行 JavaScript 开发。¹ 目前，有多个框架在争夺 JS 生态系统的控制权，其中大多数由创建它们的各大公司赞助。这些框架以令人眼花缭乱的速度更迭，我建议任何刚开始学习 JavaScript 的人，在培养核心技能时完全忽略它们。使用小型、针对性的库，例如 jQuery 生态系统中的库或 Underscore 的函数式编程扩展，看看在需要一个*要么听我的，要么就走开*的框架之前，你能走多远。只有当你有明确且迫切的需求时，才应该锁定某个框架，而不是因为当前的 JS 圈内共识正在狂热吹捧它有多棒。² 另一个重要的考虑因素是，D3，这个首要的 Web 数据可视化库，与我知道的任何大型框架（尤其是那些想要控制 DOM 的框架）都相处得不太好。让 D3 符合框架规范是一项高级技能。

如果你经常逛 Web 开发论坛、Reddit 列表和 Stack Overflow，你会发现大量工具不断在争夺你的注意力。有 JS+CSS 压缩器和监视器，可以在开发过程中自动检测文件更改并重新加载网页等等。虽然其中一些确有其用武之地，但根据我的经验，有很多不靠谱的工具，它们在让人抓狂上花费的时间可能比它们带来的生产力提升还要多。重申一下，没有这些工具，你也能非常高效地工作，应该只在迫切需要时才使用它们。其中一些是值得保留的，但极少有工具对数据可视化工作来说是绝对必需的。

¹ 目前有一些有趣的、介于完整框架之间的替代方案正在引起热议，例如 [Alpine.js](https://alpinejs.dev/) 和 [htmx](https://htmx.org/)，它们与 Django 和 Flask 等 Python Web 服务器配合得很好。
² 我已经踩过坑了，所以你们就不用再踩了。

### 文本编辑利器

你的 Web 开发工具中，首要的是一个你用着顺手的文本编辑器，它至少能够为多种语言提供语法高亮——在我们的案例中，包括 HTML、CSS、JavaScript 和 Python。你勉强可以使用一个普通的、没有高亮功能的编辑器，但长远来看，这会被证明是一件麻烦事。诸如语法高亮、代码检查、智能缩进之类的东西，能大大减轻编程过程中的认知负担，以至于我认为缺乏这些功能是一个限制因素。以下是我对文本编辑器的最低要求：

-   支持你使用的所有语言的语法高亮
-   可配置的语言缩进级别和类型（例如，Python 4 个空格软制表符，JavaScript 2 个空格软制表符）
-   多窗口/窗格/标签页，便于在代码库中轻松导航
-   一个像样的代码检查工具（参见图 4-2）

如果你使用的是相对高级的文本编辑器，除了代码检查可能需要一点配置外，上述所有功能都应该是标准配置。

![img](img/7a5d604429eaae7a8d5d0e870901869a_120_0.png)

*图 4-2. 运行中的代码检查工具持续分析 JavaScript 代码，用红色高亮显示语法错误，并在有问题的行左侧添加一个 !*

### 带开发工具的浏览器

在现代 Web 开发中，功能齐全的 IDE 不那么重要的一个原因是，最佳的调试环境就在 Web 浏览器本身，而且浏览器的更新速度如此之快，任何试图模拟该环境的 IDE 都会举步维艰。除此之外，现代 Web 浏览器已经发展出一套强大的调试和开发工具。其中最好的是 Chrome 开发者工具（Chrome DevTools），它提供了海量的功能，从复杂的（对 Python 开发者来说当然是复杂的）调试（参数化断点、变量监视等）到内存和处理器优化分析、设备模拟（想在智能手机或平板电脑上看看你的网页是什么样子吗？）等等。Chrome 开发者工具是我首选的调试器，将在本书中使用。与所有介绍的内容一样，它是免费使用的。

### 终端或命令提示符

终端或命令行是你启动各种服务器和可能输出有用日志信息的地方。你也将在这里尝试 Python 模块或运行 Python 解释器（IPython 在很多方面是最好的选择）。

## 构建网页

一个典型的 Web 可视化包含四个要素：

-   一个 HTML 骨架，包含我们程序化可视化的占位符
-   层叠样式表（CSS），定义了外观和感觉（例如，边框宽度、颜色、字体大小、内容块的布局）
-   JavaScript 用于构建可视化
-   待转换的数据

前三项只是文本文件，使用我们喜欢的编辑器创建，并通过 Web 服务器传送到浏览器（参见第 12 章）。让我们逐一检查。

### 使用 HTTP 传送页面

用于制作特定网页（以及任何相关数据文件、多媒体等）的 HTML、CSS 和 JS 文件的传送，是通过超文本传输协议（HTTP）在服务器和浏览器之间协商完成的。HTTP 提供了多种方法，最常用的是 GET，它请求一个 Web 资源，如果一切顺利则从服务器检索数据，如果出错则抛出错误。我们将在第 6 章使用 GET 方法，以及 Python 的 requests 模块，来抓取一些网页内容。

要处理浏览器生成的 HTTP 请求，你需要一个服务器。在开发过程中，你可以使用 Python 内置的 Web 服务器（电池included 的一部分），作为 http 模块的一部分，在本地运行一个小服务器。你可以在命令行启动服务器，并可选地指定端口号（默认 8000），如下所示：



### DOM

通过 HTTP 发送的 HTML 文件在浏览器端被转换成文档对象模型（DOM），进而可以被 JavaScript 适配和操作，因为这个程序化的 DOM 是 D3 等数据可视化库的基础。DOM 是一个树状结构，由层级化的节点表示，最顶层的节点是主网页或文档。

本质上，你编写或通过模板生成的 HTML，会被浏览器转换成一个节点树层级结构，每个节点代表一个 HTML 元素。最顶层的节点称为*文档对象*，所有其他节点都以父子关系衍生出来。以编程方式操作 DOM 是 jQuery 和强大的 D3 等库的核心，因此，对其运作机制有一个良好的心智模型至关重要。感受 DOM 的一个好方法是使用 *Chrome DevTools*（我推荐的工具集）等网页工具来检查树的各个分支。

无论你在网页上看到什么渲染结果，对象状态（显示或隐藏、矩阵变换等）的簿记工作都是通过 DOM 完成的。D3 强大的创新之处在于将数据直接附加到 DOM 上，并利用它来驱动视觉变化（数据驱动文档）。

### HTML 骨架

典型的网络可视化使用一个 HTML 骨架，并在此基础上使用 JavaScript 构建可视化。

HTML 是用于描述网页内容的语言。它最早由物理学家蒂姆·伯纳斯-李（Tim Berners-Lee）于 1980 年在瑞士欧洲核子研究中心（CERN）粒子加速器综合体工作时提出。它使用 `<div>`、`<img>` 和 `<h>` 等标签来构建页面的内容结构，而 CSS 则用于定义页面的外观和样式。³

³ 你可以使用 style 属性在 HTML 标签中直接编写样式，但这通常是不良实践。更好的做法是使用在 CSS 中定义的类（classes）和 ID。

HTML5 的出现大大减少了样板代码，但其本质在过去三十年中基本保持不变。

符合规范的 HTML 过去涉及许多令人困惑的头部标签，但 HTML5 的设计考虑到了更友好的用户简约性。这基本上是启动模板的最低要求：⁴

```html
<!DOCTYPE html>
<meta charset="utf-8">
<body>
    <!-- 页面内容 -->
</body>
```

因此，我们只需要声明文档类型为 HTML、字符集为 8 位 Unicode，以及一个 `<body>` 标签来添加页面内容。这相对于之前的繁琐要求是一个巨大的改进，为创建将被转换为网页的文档提供了非常低的门槛。注意注释标签的形式：`<!-- 注释 -->`。

更实际一点，我们可能需要添加一些 CSS 和 JavaScript。你可以使用 `<style>` 和 `<script>` 标签直接将它们添加到 HTML 文档中，如下所示：

```html
<!DOCTYPE html>
<meta charset="utf-8">
<style>
/* CSS */
</style>
<body>
    <!-- 页面内容 -->
    <script>
    // JavaScript...
    </script>
</body>
```

这种单页 HTML 形式常用于示例中，例如 *d3js.org* 上的可视化案例。在演示代码或管理文件时，使用单页很方便，但通常我建议将 HTML、CSS 和 JavaScript 元素分离到不同的文件中。这样做的巨大好处，除了在代码库变大时更易于导航外，就是你可以充分利用编辑器对特定语言的增强功能，如强大的语法高亮和代码检查（本质上是实时语法检查）。虽然有些编辑器和库声称可以处理嵌入式 CSS 和 JavaScript，但我尚未找到一款足够好用的。

⁴ 由迈克·博斯托克（Mike Bostock）演示，并向保罗·爱尔兰（Paul Irish）致谢。

要使用 CSS 和 JavaScript 文件，我们只需使用 `<link>` 和 `<script>` 标签在 HTML 中包含它们，如下所示：

```html
<!DOCTYPE html>
<meta charset="utf-8">
<link rel="stylesheet" href="style.css" />
<body>
    <!-- 页面内容 -->
    <script type="text/javascript" src="script.js"></script>
</body>
```

### 标记内容

可视化通常只使用一小部分可用的 HTML 标签，通常是通过将元素附加到 DOM 树来以编程方式构建页面。

最常用的标签是 `<div>`，用于标记一块内容。`<div>` 可以包含其他 `<div>`，从而形成树状层级结构，这些分支在元素选择和传播用户界面（UI）事件（如鼠标点击）时会被用到。这是一个简单的 `<div>` 层级结构示例：

```html
<div id="my-chart-wrapper" class="chart-holder dev">
    <div id="my-chart" class="bar chart">
        这是一个占位符，其父元素是 #my-chart-wrapper
    </div>
</div>
```

注意 `id` 和 `class` 属性的使用。这些在你选择 DOM 元素和应用 CSS 样式时使用。ID 是唯一标识符；每个元素应该只有一个 ID，并且在单个页面中任何特定的 ID 只能出现一次。类可以应用于多个元素，允许批量选择，并且每个元素可以拥有多个类。

对于文本内容，主要的标签是 `<p>`、`<h*>` 和 `<br>`。你会经常使用这些。以下代码生成图 4-3：

```html
<h2>一个二级标题</h2>
<p>一段正文，这里有一个换行符..</br>
这是第二段...</p>
```

*图 4-3. 一个 h2 标题和文本*

标题标签按尺寸从最大的 `<h1>` 开始逆向排列。

`<div>`、`<h*>` 和 `<p>` 被称为*块级元素*。它们通常前后都有换行符。另一类标签是*内联元素*，它们显示时没有换行符。图像 `<img>`、超链接 `<a>` 和表格单元格 `<td>` 都属于此类，还包括用于内联文本的 `<span>` 标签：

```html
<div id="inline-examples">
    <img src="path/to/image.png" id="prettypic">  ①
    <p>这是一个指向 <span class="url">链接地址</span> 的 <a href="link-url">链接</a></p>  ②
</div>
```

① 注意，图像标签不需要闭合标签。

② span 和链接在文本中是连续的。

其他有用的标签包括列表，有序列表 `<ol>` 和无序列表 `<ul>`：

```html
<div style="display: flex; gap: 50px">  ①
  <div>
    <h3>有序 (ol) 列表</h3>
    <ol>
      <li>第一项</li>
      <li>第二项</li>
    </ol>
  </div>
  <div>
    <h3>无序 (ul) 列表</h3>
    <ul>
      <li>第一项</li>
      <li>第二项</li>
    </ul>
  </div>
</div>
```

① 这里我们直接在 `div` 标签上应用了一个内联 CSS 样式。关于 flex 显示属性的介绍，请参见第 98 页的“使用 Flex 定位和调整容器大小”。

*图 4-4* 展示了渲染后的列表。

| 有序 (ol) 列表 | 无序 (ul) 列表 |
|---|---|
| 1. 第一项 | • 第一项 |
| 2. 第二项 | • 第二项 |

*图 4-4. HTML 列表*

HTML 还有一个专用的 `<table>` 标签，如果你想在可视化中展示原始数据，它会很有用。以下 HTML 代码生成了 *图 4-5* 中的表头和行：

```html
<table id="chart-data">
  <tr> ① 
    <th>姓名</th>
    <th>类别</th>
    <th>国家</th>
  </tr>
  <tr> ② 
    <td>阿尔伯特·爱因斯坦</td>
    <td>物理学</td>
    <td>瑞士</td>
  </tr>
</table>
```

① 表头行

② 第一行数据

| 姓名 | 类别 | 国家 |
| :--- | :--- | :--- |
| 阿尔伯特·爱因斯坦 | 物理学 | 瑞士 |

*图 4-5. 一个 HTML 表格*

在进行网络可视化时，前面提到的标签中，最常用的是文本标签，用于提供说明、信息框等。但我们 JavaScript 工作的核心可能会集中在构建以可缩放矢量图形（SVG）`<svg>` 和 `<canvas>` 标签为根的 DOM 分支上。在大多数现代浏览器中，`<canvas>` 标签还支持 3D *WebGL* 上下文，允许将 *OpenGL* 可视化嵌入页面中。⁵

我们将在第 105 页的“可缩放矢量图形”中讨论 SVG，这是本书的重点，也是强大的 D3 库所使用的格式。现在，让我们看看如何为内容块添加样式。

### CSS

CSS 是层叠样式表（Cascading Style Sheets）的缩写，是一种用于描述网页外观和感觉的语言。虽然你可以将样式属性硬编码到 HTML 中，但这通常被认为是不良实践。⁶ 更好的做法是用 `id` 或 `class` 给你的标签贴上标签，并在样式表中使用它来应用样式。

⁵ OpenGL（开放图形语言）及其网络对应物 WebGL 是用于渲染 2D 和 3D 矢量图形的跨平台 API（详情请参见维基百科页面）。

⁶ 这与以编程方式设置样式不同，后者是一项极其强大的技术，允许样式适应用户交互。



CSS中的关键在于*级联*。CSS遵循优先级规则，因此在样式冲突时，最新的样式会覆盖之前的样式。这意味着样式表的加载顺序非常重要。通常，你希望你的样式表最后加载，这样它就能同时覆盖浏览器默认样式和你使用的任何库定义的样式。

图4-6展示了如何使用CSS为HTML元素应用样式。首先，使用哈希号（#）表示唯一ID，使用点（.）选择类成员来选择元素。然后，你定义一个或多个属性/值对。请注意，font-family属性可以是一个按偏好顺序排列的备用字体列表。这里我们希望将浏览器默认的衬线字体（serif，带帽线）替换为更现代的无衬线字体（sans-serif），并将Helvetica Neue作为首选。

![图4-6. 使用CSS为页面设置样式](img/7a5d604429eaae7a8d5d0e870901869a_127_0.png)

*图4-6. 使用CSS为页面设置样式*

理解CSS优先级规则是成功应用样式的关键。简而言之，顺序如下：

+   1. !important声明置于CSS属性之后，优先级最高。
+   2. 具体性越强越好（即，ID选择器优先于类选择器）。
+   3. 声明顺序：最后声明的样式生效，但受前两条规则约束。

例如，假设我们有一个class为alert的<span>：

```html
<span class="alert" id="special-alert">
something to be alerted to</span>
```

在我们的*style.css*文件中添加以下内容，将使警报文本显示为红色粗体：

```css
.alert { font-weight:bold; color:red }
```

然后，如果我们在*style.css*中添加以下内容，ID的颜色黑色将覆盖类的颜色红色，而类的font-weight粗体属性保持不变：

```css
#special-alert {background: yellow; color:black}
```

要强制警报颜色为红色，我们可以使用!important指令：⁷

```css
.alert { font-weight:bold; color:red !important }
```

如果我们再在*style.css*之后添加另一个样式表*style2.css*：

```html
<link rel="stylesheet" href="style.css" type="text/css" />
<link rel="stylesheet" href="style2.css" type="text/css" />
```

且*style2.css*包含以下内容：

```css
.alert { font-weight:normal }
```

那么警报的font-weight将恢复为normal，因为新的类样式最后声明。

### JavaScript

JavaScript是唯一的浏览器端编程语言，所有现代浏览器都内置了解释器。为了进行任何稍微高级一点的操作（这包括所有现代网络可视化），你需要具备JavaScript基础。TypeScript是JavaScript的超集，提供强类型，目前正获得广泛认可。TypeScript编译为JavaScript，并且预设了对JavaScript的熟练掌握。

99%的编码网络可视化示例，即你应该学习的那些，都是用JavaScript编写的，而时尚的替代方案往往会随着时间的推移而褪色。本质上，精通（即使不是掌握）JavaScript是创建有趣网络可视化的前提条件。

对Python爱好者来说，好消息是JavaScript实际上是一门相当不错的语言，一旦你驯服了它一些更笨拙的怪癖。⁸ 正如我在第2章所示，JavaScript和Python有很多共同点，通常很容易在两者之间进行转换。

### 数据

驱动你的网络可视化所需的数据将由Web服务器提供，形式可以是静态文件（例如JSON或CSV文件），也可以是动态地通过某种Web API（例如RESTful API），通常是从服务器端的数据库中检索数据。我们将在第四部分涵盖所有这些形式。

尽管过去许多数据以XML形式交付，但现代网络可视化主要涉及JSON，以及较少涉及CSV或TSV文件。

JSON（JavaScript Object Notation的缩写）是事实上的网络可视化数据标准，我建议你学会喜欢它。它显然与JavaScript配合得很好，但其结构对Python爱好者来说也很熟悉。正如我们在第58页的“JSON”中看到的，使用Python读写JSON数据非常简单。这里有一个JSON数据的小例子：

```json
{
  "firstName": "Groucho",
  "lastName": "Marx",
  "siblings": ["Harpo", "Chico", "Gummo", "Zeppo"],
  "nationality": "American",
  "yearOfBirth": 1890
}
```

### Chrome DevTools

近年来JavaScript引擎的军备竞赛带来了性能的巨大提升，与之相匹配的是内置在各种浏览器中日益复杂的开发工具。Firefox的Firebug曾一度领先，但Chrome DevTools已经超越了它，并且一直在增加功能。现在Chrome的选项卡工具能做非常多的事情，但这里我将介绍两个最有用的选项卡：专注于HTML+CSS的Elements和专注于JavaScript的Sources。这两个选项卡与Chrome的开发者控制台（在第13页的“JavaScript”中演示）相辅相成。

#### Elements选项卡

要访问Elements选项卡，从右侧选项菜单中选择更多工具→开发者工具，或使用Ctrl-Shift-I键盘快捷键（Mac上使用Cmd-Option-I）。

图4-7展示了Elements选项卡的工作情况。你可以使用左侧的放大镜选择页面上的DOM元素，并在左侧面板中查看其HTML分支。右侧面板允许你查看应用于元素的CSS样式，并查看任何附加的事件监听器或DOM属性。

![图4-7. Chrome DevTools Elements选项卡](img/7a5d604429eaae7a8d5d0e870901869a_130_0.png)

*图4-7. Chrome DevTools Elements选项卡*

Elements选项卡的一个非常酷的功能是，你可以交互式地更改CSS样式和属性的元素样式。⁹ 这是优化数据可视化外观和感觉的好方法。

Chrome的Elements选项卡提供了一种探索页面结构的绝佳方式，了解不同元素是如何定位的。这是理解如何使用position和float属性定位内容块的好方法。观察专业人士如何应用CSS样式是提升你技能水平并学习一些有用技巧的好方法。

#### Sources选项卡

Sources选项卡允许你查看页面中包含的任何JavaScript。图4-8展示了该选项卡的工作情况。在左侧面板中，你可以选择脚本或包含嵌入式<script>标签JavaScript的HTML文件。如图所示，你可以在代码中设置断点，加载页面，然后在断点处查看调用栈以及任何作用域或全局变量。这些断点是参数化的，因此你可以设置触发条件，这在你想要捕获并单步执行特定配置时非常方便。在断点处，你可以使用标准的步入、步出和跳过函数等操作。

![图4-8. Chrome DevTools Sources选项卡](img/7a5d604429eaae7a8d5d0e870901869a_131_0.png)

*图4-8. Chrome DevTools Sources选项卡*

Sources选项卡是一个极好的资源，在尝试调试JavaScript时，大大减少了控制台日志记录的需要。¹⁰ 事实上，曾经JS调试是一个主要痛点，现在几乎变成了一种乐趣。

#### 其他工具

Chrome DevTools的这些选项卡功能非常丰富，并且几乎每天都在更新。你可以进行内存和CPU时间线分析、性能分析，监控网络下载，并针对不同的外形因素测试你的页面。但作为一个数据可视化开发者，你将把大部分时间花在Elements和Sources选项卡上。

⁹ 当尝试让可缩放矢量图形（SVG）工作时，能够操作属性特别有用。

¹⁰ 日志记录是跟踪应用中数据流的好方法。我建议你在这里采用一致的方法。

94 | 第4章：Web开发入门

## 带有占位符的基本页面

既然我们已经介绍了网页的主要元素，让我们把它们组合起来。大多数网络可视化项目都始于HTML和CSS骨架，带有占位符元素，准备用一些JavaScript加数据来充实（参见第80页的“单页应用”）。

首先，我们需要HTML骨架，使用示例4-1中的代码。这包括一个<div>内容块树，定义了三个图表元素：一个头部、一个主体和一个侧边栏部分。我们将此文件保存为index.html。

**示例4-1. 文件index.html，我们的HTML骨架**

```html
<!DOCTYPE html>
<meta charset="utf-8">

<link rel="stylesheet" href="style.css" type="text/css" />

<body>

  <div id="chart-holder" class="dev">
    <div id="header">
      <h2>A Catchy Title Coming Soon…</h2>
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

现在我们有了HTML骨架，我们想使用一些CSS来设置它的样式。这将使用我们内容块的类和ID来调整大小、位置、背景颜色等。为了应用我们的CSS，在示例4-1中我们导入了一个style.css文件，如示例4-2所示。

**示例4-2. style.css文件，提供CSS样式**

```css
body {
    background: #ccc;
}
```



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
    background: white;
    margin: auto;
    font-size: 16px;
}

div#chart-components {
    height: 400px;
    position: relative;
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

这个 `dev` 类是一种方便查看任何可视区块边框的方法，这对可视化工作很有用。

使 `chart-components` 成为相对父级。

使主区域 (`main`) 和侧边栏 (`sidebar`) 的位置相对于 `chart-components`。

将此区块放置在与 `chart-components` 右侧墙壁齐平的位置。

我们对主区域和侧边栏图表元素使用了绝对定位（示例 4-2）。使用 CSS 定位内容区块有多种方法，但绝对定位能让你明确控制它们的位置，如果你想让外观恰到好处，这是必须的。

在指定了 `chart-components` 容器的大小后，主区域和侧边栏子元素的大小和位置是使用其父级的百分比来设置的。这意味着对 `chart-components` 大小的任何更改都会反映在其子元素中。

在定义了我们的 HTML 和 CSS 之后，我们可以通过在包含示例 4-1 和 4-2 中定义的 *index.html* 和 *style.css* 文件的项目目录中启动 Python 的单行 HTTP 服务器来检查骨架，如下所示：

```
$ python -m http.server 8000
Serving HTTP on 0.0.0.0 port 8000 ...
```

图 4-9 显示了打开“Elements”标签页的生成页面，展示了页面的 DOM 树。

图表的内容区块现在已正确定位和调整大小，准备好让 JavaScript 添加一些引人入胜的内容。

![](img/7a5d604429eaae7a8d5d0e870901869a_134_0.png)

## 使用 Flex 定位和调整容器大小

历史上，使用 CSS 定位和调整内容（通常是 `<div>` 容器）的大小有点像一门黑魔法。雪上加霜的是，存在大量跨浏览器不兼容性以及关于填充 (`padding`) 或边距 (`margin`) 构成的争议。但即使考虑到这些，所使用的 CSS 属性似乎也相当临时。通常，实现看似完全合理的定位或调整大小的目标，都涉及深藏在 Stack Overflow 帖子深处的深奥 CSS 知识。其中一个例子就是在水平和垂直方向上居中一个 div。¹¹ 随着 CSS 弹性盒（flex-box）的出现，这一切都改变了，它使用一些强大的新 CSS 属性来提供几乎你需要的所有调整大小和定位功能。

弹性盒并非完全是一个“一统天下”的 CSS 属性——前一节演示的绝对定位仍然有其位置，尤其是在数据可视化中——但它们是一组非常强大的属性，在大多数情况下，它们代表了实现特定放置/调整大小任务的最简单、有时是唯一的方法。过去需要 CSS 专业知识才能实现的效果，现在一个相对的新手也能轻松掌握，而锦上添花的是，弹性盒在处理可变屏幕比例时表现得非常好——这就是 flex 的力量。考虑到这一点，让我们看看使用基本的 flex 属性集可以做什么。

首先，我们将使用一些 HTML 创建一个包含三个子 div（方框）的容器 div。子方框将是 `box` 类，并带有一个 ID 以应用特定的 CSS：

```
<div class="container" id="top-container">
  <div class="box" id="box1">box 1</div>
  <div class="box" id="box2">box 2</div>
  <div class="box" id="box3">box 3</div>
</div>
```

初始 CSS 为容器提供了红色边框、宽度和高度（600x400）。方框宽高均为 100 像素（80 像素加 10 像素填充），并带有绿色边框。一个新颖的 CSS 属性是容器的 `display: flex`，它建立了一个弹性显示上下文。这可以在图 4-10（`display: flex`）中看到，它显示方框以一行而不是默认列的形式呈现，每个方框占据自己的行：

```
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

![](img/7a5d604429eaae7a8d5d0e870901869a_136_0.png)

图 4-10. 使用弹性盒进行定位和调整大小

弹性显示会通过扩展其大小以适应可用空间来响应具有 `flex` 属性的子元素。如果我们使方框具有弹性，它们会通过扩展以填充容器行来响应。图 4-10（`flex-direction: row`）显示了结果。请注意，`flex` 属性会覆盖方框的 `width` 属性，允许它们扩展：

```
.box {
  /* ... */
  flex: 1;
}
```

`flex-direction` 属性默认为 `row`。通过将其设置为 `column`，方框将放置在列中，并且 `height` 属性将被覆盖以允许它们扩展以适应容器的高度。图 4-10（`flex-direction: column`）显示了结果：

```
.container {
  /* ... */
  flex-direction: column;
}
```

从方框中移除或注释掉 `width` 和 `height` 属性会使它们完全灵活，能够在水平和垂直方向上扩展，产生图 4-10（`flex: 1`）的效果：

```
.box {
  /* ... */
  /* width: 80px;
  height: 80px; */
  flex: 1;
}
```

如果你想反转弹性盒的顺序，有 `row-reverse` 和 `column-reverse` 的 `flex-direction`。图 4-10（`flex-direction: column-reverse`）显示了反转列的结果：

```
.container {
  /* ... */
  flex-direction: column-reverse;
}
```

方框的 `flex` 属性值代表一个大小权重。最初，所有方框的权重为 1，这使它们大小相等。如果我们给第一个方框一个权重 2，它将占据在指定的行或列方向上可用空间的一半（2 / (1 + 1 + 2)）。图 4-10（`#box1 { flex: 2; }`）显示了增加 `box1` 的 flex 值的结果：

```
#box1 {
  flex: 2;
}
```

如果我们将 100 像素的高度和宽度（包括填充）约束返回给方框并移除它们的 `flex` 属性，我们就可以演示弹性显示定位的强大功能。我们还需要从 `box1` 中移除 `flex` 指令：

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

对于固定大小的内容，弹性显示具有许多允许精确放置内容的属性。这种操作过去常常涉及各种棘手的 CSS 技巧。首先，让我们使用基于行的间距将方框均匀地分布在它们的容器中。神奇的属性是 `justify-content`，其值为 `space-between`；**图 4-10**（`justify-content: space-between`）显示了结果：

```
.container {
    /* ... */
    flex-direction: row;
    justify-content: space-between;
}
```

`space-between` 有一个补充属性 `space-around`，它通过向左右添加相等的填充来分隔内容。**图 4-10**（`justify-content: space-around`）显示了结果：

```
.container {
    /* ... */
    justify-content: space-around;
}
```

通过结合 `justify-content` 和 `align-items` 属性，我们可以实现 CSS 定位的终极目标：在垂直和水平方向上居中内容。我们将使用弹性显示的 `gap` 属性在方框之间添加 20 像素的间隙：

```
.container {
    /* ... */
    gap: 20px;
    justify-content: center;
    align-items: center;
}
```

**图 4-10**（`gap: 20px; justify-content: center; align-items: center;`）显示我们的内容稳稳地坐在其容器的中间。

弹性显示的另一个好处是它是完全递归的。div 既可以拥有 `display: flex` 属性，也可以是 flex 内容。这使得实现复杂的内容布局变得轻而易举。让我们看一个嵌套弹性盒的小演示，以明确这一点。

我们将首先使用一些 HTML 构建一个嵌套的方框树（包括主容器框）。我们将为每个方框和容器提供一个 ID 和类：

```
<div class="main-container">

    <div class="container" id="top-container">
        <div class="box" id="box1">box 1</div>
```



## 可缩放矢量图形

所有SVG创作都以`<svg>`根标签开始。所有图形元素，例如圆和线，以及它们的组，都定义在DOM树的这个分支上。[示例4-3](https://example.com)展示了一个我们将在后续演示中使用的小型SVG上下文，一个带有ID为chart的浅灰色矩形。我们还包含了D3库，从*d3js.org*加载，以及项目文件夹中的一个*script.js* JavaScript文件。

*示例4-3. 一个基本的SVG上下文*

```html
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

既然我们已经放置好了SVG小画布，让我们开始绘制一些图形。

### `<g>`元素

我们可以使用组`<g>`元素将形状分组在`<svg>`元素内。正如我们将在第113页的“[处理组](https://example.com)”中看到的，组内的形状可以一起操作，包括更改它们的位置、缩放或不透明度。

### 圆

创建SVG可视化，从最简单的静态条形图到成熟的交互式地理杰作，都需要将相当小的一组图形基本元素（如线、圆和功能非常强大的路径）组合在一起。每个元素都有自己的DOM标签，当它发生变化时标签也会更新。¹⁴ 例如，它的*x*和*y*属性会改变以反映在其`<svg>`或组`<g>`上下文内的任何平移。

让我们在我们的`<svg>`上下文中添加一个圆来演示：

```html
<svg id="chart" width="300" height="225">
  <circle r="15" cx="100" cy="50"></circle>
</svg>
```

用一点CSS来提供圆的填充颜色：

```css
#chart circle{ fill: lightblue }
```

这将生成图4-12。注意，*y*坐标是从`<svg>` `'#chart'`容器的顶部开始测量的，这是一种常见的图形约定。

![](img/7a5d604429eaae7a8d5d0e870901869a_143_0.png)

现在让我们看看如何为SVG元素应用样式。

### 应用CSS样式

图4-12中的圆使用CSS样式规则填充为浅蓝色：

```css
#chart circle{ fill: lightblue }
```

在现代浏览器中，你可以使用CSS设置大多数SVG视觉样式，包括填充、描边、描边宽度和不透明度。因此，如果我们想要一条粗的、半透明的绿色线（ID为total），我们可以使用以下CSS：

```css
#chart line#total {
    stroke: green;
    stroke-width: 3px;
    opacity: 0.5;
}
```

你也可以将样式设置为标签的属性，尽管通常更推荐使用CSS：

```html
<svg>
    <circle r="15" cx="100" cy="50" fill="lightblue"></circle>
</svg>
```

![](img/7a5d604429eaae7a8d5d0e870901869a_144_0.png)

哪些SVG特性可以通过CSS设置，哪些不能，这是一些困惑和许多陷阱的根源。SVG规范区分了元素属性和特性，前者更可能在有效的CSS样式中找到。你可以使用Chrome的Elements标签页及其自动完成功能来研究有效的CSS属性。此外，请准备好应对一些意外。例如，SVG文本由fill属性（而不是color属性）着色。

对于填充和描边，你可以使用各种颜色约定：

- 命名的HTML颜色，例如lightblue
- 使用HTML十六进制代码（#RRGGBB）；例如，白色是#FFFFFF
- RGB值；例如，红色 = rgb(255, 0, 0)
- RGBA值，其中A是alpha通道（0–1）；例如，半透明的蓝色是rgba(0, 0, 255, 0.5)

除了使用RGBA调整颜色的alpha通道外，你还可以使用SVG元素的opacity属性来淡入淡出它们。不透明度在D3动画中经常使用。

描边宽度默认以像素为单位测量，但可以使用点（points）。

Flex-boxes为你的HTML内容提供了一个非常强大的大小调整和定位上下文，它响应容器大小并易于调整。如果你希望内容垂直排列而不是水平排列，只需更改一个属性即可实现。要进行更精确的定位和大小控制，有[CSS网格布局](https://example.com)，但我建议你最初将精力集中在flex显示上——它代表了当前CSS学习投资的最佳回报。更多示例，请参阅关于flex-boxes的[CSS-Tricks文章](https://css-tricks.com)和[这个方便的备忘单](https://example.com)。

```html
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

以下CSS使主容器高度为800像素（默认情况下它将填充可用宽度），使用flex显示，并设置flex-direction为column，使其弹性内容垂直堆叠。

有三个容器需要堆叠，它们都是弹性的，并为它们的内容提供flex显示。这些框有红色边框，并且是完全弹性的（未指定宽度或高度）。默认情况下，所有框的flex权重为1。

中间容器有一个固定宽度的框（宽度66%），并使用justify-content: center使其居中。

底部容器的flex值为2，使其高度是其同级容器的两倍。它有两个等权重的框，其中一个（box 5）包含两个垂直堆叠的框（flex-direction: column）。这个相当复杂的布局（见图4-11）是用令人印象深刻的少量CSS实现的，并且通过更改一些flex显示属性可以轻松调整：

```css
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

![](img/7a5d604429eaae7a8d5d0e870901869a_140_0.png)

图4-11. 嵌套的flex-boxes

### 用内容填充占位符

在HTML中定义了内容块并用CSS定位后，现代数据可视化使用JavaScript来构建其交互式图表、菜单、表格等。在现代浏览器中创建视觉内容（除了图像或多媒体标签外）有许多方法，主要有：

- 使用特殊HTML标签的可缩放矢量图形（SVG）
- 绘制到2D canvas上下文
- 绘制到3D canvas WebGL上下文，允许使用OpenGL命令的子集
- 使用现代CSS创建动画、图形基本元素等

由于SVG是D3（在很多方面是最大的JavaScript数据可视化库）的首选语言，你所看到的许多很酷的网络数据可视化，例如*纽约时报*的那些，都是使用它构建的。广泛地说，除非你预计可视化中会有大量（>1,000）的移动元素，或者需要使用特定的基于canvas的库，否则SVG可能是你的选择。

通过使用矢量而不是像素来表达其基本元素，SVG通常会产生更清晰的图形，并能平滑地响应缩放操作。它在处理文本方面也更好，这对于许多可视化来说是一个关键考虑因素。SVG的另一个关键优势是用户交互（例如，鼠标悬停或点击）是浏览器的原生功能，是标准DOM事件处理的一部分。¹² 最后一个优点是，由于图形组件构建在DOM上，你可以使用浏览器的开发工具（参见第92页的“Chrome DevTools”）来检查和调整它们。这可以使调试和优化你的可视化比在canvas相对黑盒中查找错误容易得多。

当你需要超越简单的图形基本元素（如圆和线）时，例如要包含PNG和JPG等图像时，canvas图形上下文就会发挥作用。canvas通常比SVG性能更高，因此任何包含大量移动元素¹³的东西最好渲染到canvas上。如果你真的雄心勃勃或想超越2D图形，你甚至可以通过使用一种特殊形式的canvas上下文——基于OpenGL的WebGL上下文，来释放现代显卡的强大威力。只需记住，对于SVG来说简单的用户交互（例如，点击视觉元素）通常必须从鼠标坐标手动推导出来，这增加了一层棘手的复杂性。

¹² 使用canvas图形上下文，你通常必须自己设计事件处理。
¹³ 这个数字随时间和所讨论的浏览器而变化，但作为一个粗略的经验法则，SVG在几千个元素时往往会开始吃力。

本书工具链末尾实现的诺贝尔奖数据可视化主要使用D3构建，因此SVG图形是本书的重点。熟悉SVG是现代网络数据可视化的基础，让我们来探索一些入门知识。



### 线段、矩形和多边形

我们将在图表中添加更多元素，以生成图4-13。

![](img/7a5d604429eaae7a8d5d0e870901869a_145_0.png)

*图4-13. 在我们的示例图表中添加一些元素*

首先，我们将使用 `<line>` 标签为图表添加几条简单的坐标轴线。线段位置由起始坐标 (x1, y1) 和结束坐标 (x2, y2) 定义：

```
<svg>
    <line x1="20" y1="20" x2="20" y2="130"></line>
    <line x1="20" y1="130" x2="280" y2="130"></line>
</svg>
```

我们还将使用一个 SVG 矩形在右上角添加一个示例图例框。矩形由相对于其父容器的 *x* 和 *y* 坐标，以及宽度和高度来定义：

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

我们将用一些 CSS 为这些元素设置样式：

```
#chart circle {fill: lightblue}
#chart line {stroke: #555555; stroke-width: 2}
#chart rect {stroke: red; fill: white}
#chart polygon {fill: green}
```

现在我们已经放置了一些图形原语，接下来看看如何在示例图表中添加一些文本。

## 文本

SVG 相对于栅格化画布上下文的一个关键优势在于它如何处理文本。基于矢量的文本通常比基于像素的文本看起来清晰得多，并且也能从平滑缩放中受益。你还可以像任何 SVG 元素一样调整描边和填充属性。

让我们在示例图表中添加一些文本：一个标题和一个带标签的 y 轴（见图4-14）。

![](img/7a5d604429eaae7a8d5d0e870901869a_146_0.png)

我们使用 x 和 y 坐标放置文本。一个重要的属性是 `text-anchor`，它规定了文本相对于其 x 位置的放置方式。选项有 `start`、`middle` 和 `end`；默认值是 `start`。

我们可以使用 `text-anchor` 属性来居中图表标题。我们将 x 坐标设置为图表宽度的一半，然后将 `text-anchor` 设置为 `middle`：

```
<svg>
  <text id="title" text-anchor="middle" x="150" y="20">
    A Dummy Chart
  </text>
</svg>
```

与所有 SVG 原语一样，我们可以对文本应用缩放和旋转变换。为了标注 y 轴，我们需要将文本旋转到垂直方向（示例4-4）。按照惯例，旋转是按顺时针方向计算的，因此我们需要一个逆时针方向的 -90 度旋转。默认情况下，旋转是围绕元素容器（`<svg>` 或组 `<g>`）的 (0,0) 点进行的。我们希望文本围绕其自身位置旋转，因此首先使用 `rotate` 函数的额外参数来平移旋转点。我们还想首先将 `text-anchor` 设置为 y 轴标签字符串的末尾，以便围绕其端点旋转。

#### 示例4-4. 旋转文本

```
<svg>
  <text x="20" y="20" transform="rotate(-90,20,20)"
        text-anchor="end" dy="0.71em">y axis label</text>
</svg>
```

在示例4-4中，我们利用了文本的 `dy` 属性，它与 `dx` 一起可用于对文本位置进行微调。在本例中，我们希望将其降低，这样当逆时针旋转时，它会位于 y 轴的右侧。

SVG 文本元素也可以用 CSS 设置样式。这里我们将图表的 `font-family` 设置为 sans-serif，将 `font-size` 设置为 16px，并使用 `title` ID 使标题稍大一些：

```
#chart {
  background: #eee;
  font-family: sans-serif;
}
#chart text { font-size: 16px }
#chart text#title { font-size: 18px }
```

请注意，文本元素从图表的 CSS 中继承了 `font-family` 和 `font-size`；你不必为文本元素单独指定。

### 路径

路径是 SVG 中最复杂也最强大的元素，它能创建多段、多组件的路径，这些路径可以闭合和填充，从而创建出几乎任何你想要的形状。一个简单的例子是在我们的示例图表中添加一条小折线，生成图4-15。

![](img/7a5d604429eaae7a8d5d0e870901869a_147_0.png)

图4-15. 一条从图表坐标轴引出的红色线段路径

图4-15中的红色路径由以下 SVG 代码生成：

```
<svg>
  <path d="M20 130L60 70L110 100L160 45"></path>
</svg>
```

路径的 `d` 属性指定了创建红线所需的一系列操作。让我们分解一下：

-   "M20 130"：移动到坐标 (20, 130)
-   "L60 70"：画一条线到 (60, 70)
-   "L110 100"：画一条线到 (110, 100)
-   "L160 45"：画一条线到 (160, 45)

你可以将 `d` 想象成给画笔的一套指令，移动到一个点，其中 `M` 相当于将画笔从画布上抬起。

需要一些 CSS 样式。注意 `fill` 被设置为 `none`；否则，要创建填充区域，路径将会闭合，从终点画一条线到起点，并且任何封闭区域都会用默认颜色黑色填充：

```
#chart path {stroke: red; fill: none}
```

除了移动命令 'M' 和直线命令 'L'，路径还有许多其他命令用于绘制圆弧、贝塞尔曲线等。SVG 的圆弧和曲线在数据可视化工作中非常常用，D3 的许多库都利用了它们。¹⁵ 图4-16显示了由以下代码创建的一些 SVG 椭圆弧：

```
<svg id="chart" width="300" height="150">
  <path d="M40 40
          A30 40 0 0 1 80 80
          A50 50 0 0 1 160 80
          A30 30 0 0 1 190 80
  ">
</svg>
```

❶ 移动到位置 (40, 40) 后，绘制一个 x 半径为 30，y 半径为 40，终点为 (80, 80) 的椭圆弧。

❷ 第一个标志 (0) 设置 x 轴旋转，在本例中是常规的 0 度。请参阅 [Mozilla 开发者网站](https://developer.mozilla.org) 进行可视化演示。最后两个标志 (0, 1) 分别是 large-arc-flag，指定使用椭圆的哪个弧段，以及 sweep-flag，它指定使用由起点和终点定义的两个可能椭圆中的哪一个。

![](img/7a5d604429eaae7a8d5d0e870901869a_149_0.png)

图4-16. 一些 SVG 椭圆弧

椭圆弧中使用的关键标志（large-arc-flag 和 sweep-flag）与大多数几何概念一样，演示比描述更直观。图4-17显示了为相同的相对起点和终点改变标志的效果，代码如下：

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

![](img/7a5d604429eaae7a8d5d0e870901869a_149_1.png)

图4-17. 改变椭圆弧标志

除了直线和圆弧，path 元素还提供了许多贝塞尔曲线，包括二次、三次以及两者的复合曲线。稍加运用，它们就能创建出任何你想要的线条路径。SitePoint 上有一个很好的介绍，配有不错的图解。

要获取 path 元素及其参数的权威列表，请访问万维网网联盟 (W3C) 的资料来源。另外，Jakob Jenkov 的介绍提供了一个很好的概览。

### 缩放和旋转

与其矢量特性相称，所有 SVG 元素都可以通过几何操作进行变换。最常用的是旋转 (`rotate`)、平移 (`translate`) 和缩放 (`scale`)，但你也可以使用 `skewX` 和 `skewY` 进行倾斜变换，或者使用功能强大的多用途 *matrix* 变换。

让我们用一组相同的矩形来演示最常用的变换。图4-18中的变换矩形是这样实现的：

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

![](img/7a5d604429eaae7a8d5d0e870901869a_150_0.png)

图4-18. 一些 SVG 变换：rotate(45), scale(0.5), scale(0.5), 然后 rotate(45)

应用变换的顺序很重要。顺时针旋转 45 度，然后沿 x 轴平移，会使元素向东南方向移动；而反向操作则会先将元素向左移动，然后再旋转。

### 使用分组

在构建可视化时，将视觉元素分组通常很有帮助。一些特定用途包括：

-   当你需要局部坐标系时（例如，如果你有一个图标带有一个文本标签，并且你想指定其相对于图标而不是整个 `<svg>` 画布的位置）。



- 如果你想对视觉元素的一个子集应用缩放和/或旋转变换，SVG为此提供了一个`<g>`分组标签，你可以将其视为`<svg>`画布内的一个迷你画布。分组可以包含分组，从而实现非常灵活的几何映射。¹⁶

示例4-5将图形分组置于画布中心，生成了图4-19。请注意，`circle`、`rect`和`path`元素的位置是相对于平移后的分组而言的。

*示例4-5. 对SVG图形进行分组*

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

![](img/7a5d604429eaae7a8d5d0e870901869a_151_0.png)

*图4-19. 使用SVG `<g>`标签对图形进行分组*

如果现在我们对这个分组应用变换，其中所有的图形都会受到影响。图4-20展示了将图4-19先缩放0.75倍，再旋转90度的结果，我们通过调整`transform`属性来实现这一点，如下所示：

```
<svg id="chart" width="300" height="150">
  <g id="shapes"
      transform = "translate(150,75),scale(0.5),rotate(90)">
    ...
  </g>
</svg>
```

¹⁶ 例如，一个身体分组可以包含一个手臂分组，手臂分组可以包含一个手部分组，手部分组可以包含手指元素。

![](img/7a5d604429eaae7a8d5d0e870901869a_152_0.png)

*图4-20. 对SVG分组进行变换*

### 分层与透明度

SVG元素被添加到DOM树中的顺序非常重要，后面的元素会覆盖在前面的元素之上。例如，在图4-19中，三角形路径遮挡了红色圆形和蓝色矩形，而它又被黄色圆形所遮挡。

操控DOM顺序是JavaScript数据可视化（例如，D3的`insert`方法允许你将一个SVG元素放置在另一个现有元素之前）的重要组成部分。

元素的透明度可以使用`rgba(R,G,B,A)`颜色的alpha通道或更便捷的`opacity`属性来操控。两者都可以通过CSS设置。对于叠加的元素，透明度是累积的，如图4-21中的彩色三角形所示，它由以下SVG代码生成：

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

这里演示的SVG元素是在HTML中手工编码的，但在数据可视化工作中，它们几乎总是通过编程方式添加的。因此，基本的D3工作流程是使用数据文件指定其属性和性质，将SVG元素添加到可视化中。

![](img/7a5d604429eaae7a8d5d0e870901869a_153_0.png)

*图4-21. 使用SVG操控透明度*

## JavaScript驱动的SVG

SVG图形由DOM标签描述，这相比于`<canvas>`这样的黑盒上下文具有许多优势。例如，它允许非程序员创建或调整图形，并且对调试非常有利。

在网页数据可视化中，你几乎所有SVG元素都将通过JavaScript（通过像D3这样的库）来创建。你可以使用浏览器的“元素”标签页（参见第92页的“Chrome开发者工具”）来检查这种脚本的结果，这是优化和调试工作（例如，解决烦人的视觉小故障）的好方法。

作为后续内容的一个小小预览，让我们使用D3在SVG画布上散布几个红色圆形。画布和圆形的尺寸包含在一个发送给`chartCircles`函数的数据对象中。

我们使用一个简单的HTML占位符作为`<svg>`元素：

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

有了我们的占位符SVG图表元素，`script.js`文件中的一些D3代码被用来将一些数据转化为散布的圆形（见图4-22）：

```
// script.js

var chartCircles = function(data) {

    var chart = d3.select('#chart');
    // 根据数据设置图表的高度和宽度
    chart.attr('height', data.height).attr('width', data.width);
    // 使用数据创建一些圆形
    chart.selectAll('circle').data(data.circles)
        .enter()
        .append('circle')
        .attr('cx', function(d) { return d.x })
        .attr('cy', d => d.y) ①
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

① 这是现代简洁的箭头函数语法，等同于上一行的完整函数形式。D3大量使用这种语法来访问绑定数据对象的属性，因此这种新语法是一个巨大的进步。

![](img/7a5d604429eaae7a8d5d0e870901869a_154_0.png)

*图4-22. D3生成的圆形*

我们将在第17章详细探讨D3的工作原理。现在，让我们总结一下本章所学的内容。

## 总结

本章为初露头角的数据可视化师提供了一套基本的现代Web开发技能。它展示了网页的各种元素（HTML、CSS样式表、JavaScript和媒体文件）如何通过HTTP传输，并在浏览器接收到后组合成用户看到的网页。我们学习了如何使用HTML标签（如`div`和`p`）来描述内容块，然后使用CSS进行样式设置和定位。我们还介绍了Chrome的“元素”和“源代码”标签页，它们是关键的浏览器开发工具。最后，我们对SVG——现代Web数据可视化的表达语言——进行了初步了解。当我们到达D3可视化部分时，这些技能将得到扩展，并且新的技能将在相应上下文中介绍。

# 第二部分
获取你的数据

在本书的这一部分，我们开始沿着数据可视化工具链（见图II-1）前进，从几章关于如何在数据未提供的情况下获取数据的内容开始。

在第5章中，我们将看到如何使用Python的Requests库从网上获取数据，抓取网络文件并使用RESTful API。我们还将看到如何使用几个封装了更复杂Web API的Python库，即Twitter（使用Python的Tweepy）和Google Docs。本章以使用Beautiful Soup库进行轻量级网络爬虫的一个例子结束。

在第6章中，我们将使用Python工业级网络爬虫Scrapy来获取我们将用于Web可视化的诺贝尔奖数据集。有了这个*脏*数据集在手，我们已经为本书的下一部分——第三部分——做好了准备。

![](img/7a5d604429eaae7a8d5d0e870901869a_157_0.png)

*图II-1. 我们的数据可视化工具链：获取数据*

![](img/7a5d604429eaae7a8d5d0e870901869a_157_1.png)

你可以在[本书的GitHub仓库](https://github.com)中找到本部分的代码。

# 第5章

## 使用Python从网上获取数据

数据可视化师技能的一个基本部分是获取尽可能干净格式的正确数据集。有时你会得到一个干净的数据集来分析，但更多时候，你的任务是寻找数据和/或清理提供的数据。

而且如今，获取数据往往意味着从网上获取。有多种方法可以做到这一点，Python提供了一些很棒的库，使得数据抓取变得轻松。

从网上获取数据的主要方式有：

- 通过HTTP获取识别数据格式（例如JSON或CSV）的原始数据文件。
- 使用专用API获取数据。
- 通过HTTP获取网页并在本地解析所需数据来爬取数据。

本章将依次介绍这些方式，但首先让我们认识一下目前最好的Python HTTP库：Requests。

### 使用Requests库获取网络数据

正如我们在第4章中所看到的，网络浏览器用来构建网页的文件是通过超文本传输协议（HTTP）传输的，该协议最早由蒂姆·伯纳斯-李开发。为了获取网络内容以解析数据，需要发起HTTP请求。

协商HTTP请求是任何通用语言的关键部分，但过去使用Python获取网页曾是一件相当麻烦的事情。老牌的urllib2库并不用户友好，其API非常笨拙。Requests库，得益于...


Kenneth Reitz 等人的工作改变了这一局面，使得 HTTP 请求变得相对轻松，并迅速确立了其作为 Python 首选 HTTP 库的地位。

Requests 不是 Python 标准库¹ 的一部分，但包含在 Anaconda 包中（参见第 1 章）。如果你不使用 Anaconda，以下 pip 命令应该可以完成安装：

```
$ pip install requests
Downloading/unpacking requests
...
Cleaning up...
```

如果你使用的 Python 版本早于 2.7.9（我强烈建议尽可能使用 Python 3+），那么使用 Requests 可能会产生一些安全套接字层（SSL）警告。升级到较新的 SSL 库应该可以解决这个问题：²

```
$ pip install --upgrade ndg-httpsclient
```

既然你已经安装了 Requests，就可以开始执行本章开头提到的第一个任务，从网络上获取一些原始数据文件了。

### 使用 Requests 获取数据文件

Python 解释器会话是试用 Requests 功能的好方法，因此找一个友好的本地命令行，启动 IPython，并导入 requests：

```
$ ipython
Python 3.8.9 (default, Apr 3 2021, 01:02:10)
...

In [1]: import requests
```

为了演示，让我们使用这个库来下载一个维基百科页面。我们使用 Requests 库的 get 方法来获取页面，并按照惯例，将结果赋值给一个 response 对象：

```
response = requests.get(\
    "https://en.wikipedia.org/wiki/Nobel_Prize")
```

让我们使用 Python 的 `dir` 方法来获取 response 对象的属性列表：

```
dir(response)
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

这些属性大多是不言自明的，它们共同提供了关于生成的 HTTP 响应的大量信息。通常，你只会用到其中一小部分。首先，让我们检查一下响应的状态：

```
response.status_code
Out: 200
```

正如所有优秀的 Web 开发人员所知，200 是表示“OK”的 HTTP 状态码，表示交易成功。除了 200 之外，最常见的代码是：

- **401（未授权）**：尝试未经授权的访问
- **400（错误请求）**：试图错误地访问 Web 服务器
- **403（禁止）**：类似于 401，但没有提供登录机会
- **404（未找到）**：试图访问不存在的网页
- **500（服务器内部错误）**：一种通用的、涵盖所有情况的错误

因此，例如，如果我们请求的地址拼写错误，请求查看 SNobel_Prize 页面，我们将得到一个 404（未找到）错误：

```
not_found_response = requests.get(\
    "http://en.wikipedia.org/wiki/SNobel_Prize")
not_found_response.status_code
Out: 404
```

对于我们拼写正确的请求所得到的 200 OK 响应，让我们看看返回的一些信息。通过 headers 属性可以快速概览：

```
response.headers
Out: {
    'date': 'Sat, 23 Oct 2021 23:58:49 GMT',
    'server': 'mw1435.eqiad.wmnet',
    'content-encoding': 'gzip', ...
    'last-modified': 'Sat, 23 Oct 2021 17:14:09 GMT', ...
    'content-type': 'text/html; charset=UTF-8'...
    'content-length': '88959'
    }
}
```

这显示了，除了其他信息，返回的页面是 gzip 编码的，大小为 87 KB，内容类型为 text/html，使用 Unicode UTF-8 编码。

既然我们知道返回的是文本，我们可以使用 response 的 text 属性来查看内容：

```
response.text
#Out: u'<!DOCTYPE html>\n<html lang="en"
#dir="ltr" class="client-nojs">\n<head>\n<meta charset="UTF-8"/>
#><title>Nobel Prize - Wikipedia, the free
#encyclopedia</title>\n<script>document.documentElement... =
```

这表明我们确实得到了维基百科的 HTML 页面，其中包含一些内联 JavaScript。正如我们将在第 134 页的“数据抓取”中看到的，为了理解这些内容，我们需要一个解析器来读取 HTML 并提供内容块。

既然我们已经从网络上抓取了一个原始页面，让我们看看如何使用 Requests 来消费 Web 数据 API。

### 使用 Python 消费来自 Web API 的数据

如果你需要的数据文件不在 Web 上，那么很可能有一个提供你所需数据的应用程序编程接口（API）。使用 API 将涉及向相应的服务器发出请求，以固定格式或你在请求中指定的格式检索数据。

Web API 最流行的数据格式是 JSON 和 XML，尽管也存在一些晦涩的格式。为了便于 JavaScript 数据可视化处理，JavaScript 对象表示法（JSON）显然是首选（参见第 92 页的“数据”）。幸运的是，它也开始占据主导地位。

创建 Web API 有不同的方法，并且几年来，在存在于 Web 上的三种主要 API 类型之间，架构上曾有一场小小的战争：

- **REST**：REpresentational State Transfer（表现层状态转换）的缩写，使用 HTTP 动词（GET、POST 等）和统一资源标识符（URI；例如，/user/kyran）的组合来访问、创建和修改数据。
- **XML-RPC**：一种使用 XML 编码和 HTTP 传输的远程过程调用（RPC）协议。
- **SOAP**：Simple Object Access Protocol（简单对象访问协议）的缩写，使用 XML 和 HTTP。

这场战争似乎正以 RESTful API 的胜利而告终，这是一件非常好的事情。除了 RESTful API 更优雅、更易于使用和实现（参见第 13 章）之外，这里的标准化也使得你更有可能识别并快速适应遇到的新 API。理想情况下，你将能够重用现有代码。现在有一个新参与者，即 GraphQL，它自称是更好的 REST，但作为数据可视化者，你更有可能消费的是传统的 RESTful API。

大多数对远程数据的访问和操作可以用缩写词 CRUD（创建、检索、更新、删除）来概括，该缩写词最初是为描述关系数据库中实现的所有主要功能而创造的。HTTP 提供了与 CRUD 对应的 POST、GET、PUT 和 DELETE 动词，REST 抽象基于对这些动词的使用，作用于一个统一资源标识符（URI）。

关于什么构成、什么不构成一个合适的 RESTful 接口的讨论可能相当复杂，但本质上，URI（例如，https://example.com/api/items/2）应包含执行 CRUD 操作所需的所有信息。特定的操作（例如 GET 或 DELETE）由 HTTP 动词指定。这排除了像 SOAP 这样的架构，它们将状态信息放在请求头的元数据中。将 URI 想象成数据的虚拟地址，而 CRUD 是你可以在其上执行的所有操作。

作为热衷于获取一些有趣数据集的数据可视化者，我们在这里是热切的消费者，因此我们选择的 HTTP 动词是 GET，接下来的例子将重点关注使用各种著名的 Web API 获取数据。希望会出现一些模式。

尽管无状态 URI 和使用 CRUD 动词这两个约束很好地规范了 RESTful API 的形式，但仍然存在许多变体。

### 使用 Requests 消费 RESTful Web API

Requests 围绕主要的 HTTP 请求动词提供了相当多的功能。一个好的概述请参阅 [Requests 快速入门](https://requests.readthedocs.io/en/latest/user/quickstart/)。为了获取数据的目的，你几乎只会使用 GET 和 POST，其中 GET 是使用最频繁的动词。POST 允许你模拟 Web 表单，包括在请求中包含登录详细信息、字段值等。对于那些你需要驱动 Web 表单的情况，例如包含许多选项选择器的情况，Requests 使使用 POST 进行自动化变得容易。GET 涵盖了几乎所有其他情况，包括无处不在的 RESTful API，它们提供了网络上越来越多的格式良好的数据。

让我们看看 Requests 的一个更复杂的用法，获取带有参数的 URL。[经济合作与发展组织（OECD）](https://stats.oecd.org/) 在其网站上提供了一些 [有用的数据集](https://stats.oecd.org/)。这些数据集主要提供 OECD 成员国的经济指标和统计数据，这样的数据可以构成许多有趣可视化的基础。OECD 提供了一些自己的可视化，例如一个 [允许你将自己的国家与其他 OECD 国家进行比较](https://stats.oecd.org/) 的工具。

OECD Web API 在 [此文档](https://sdmx.oecd.org/public/rest/) 中描述，查询使用数据集名称（dsname）和一些以点分隔的维度构建，每个维度可以是多个以加号分隔的值。URL 还可以接受由 ? 发起并以 & 分隔的标准 HTTP 参数：

```
<root_url>/<dsname>/<dim 1>.<dim 2>...<dim n>
/all?param1=foo&param2=baa..
<dim 1> = 'AUS'+'AUT'+'BEL'...
```

因此，以下是一个有效的 URL：

```
http://stats.oecd.org/sdmx-json/data/QNA (1)
  /AUS+AUT.GDP+B1_GE.CUR+VOBARSA.Q (2)
  /all?startTime=2009-Q2&endTime=2011-Q4 (3)
```

- 1. 指定 QNA（季度国民账户）数据集。
- 2. 四个维度，分别是位置、主题、度量和频率。
- 3. 从 2009 年第二季度到 2011 年第四季度的数据。

让我们构建一个 Python 函数来查询 OECD 的 API（[示例 5-1](#)）。

---
¹ 这实际上是开发人员的刻意政策。
² 仍然存在一些平台依赖性，可能会产生错误。如果你仍有问题，这个 Stack Overflow 帖子是一个很好的起点。



#### 示例 5-1. 为 OECD API 创建 URL

```
OECD_ROOT_URL = 'http://stats.oecd.org/sdmx-json/data'

def make_OECD_request(dsname, dimensions, params=None, \
    root_dir=OECD_ROOT_URL):
    """ 为 OECD API 创建 URL 并返回响应 """

    if not params: ❶
        params = {}

    dim_args = ['+'.join(d) for d in dimensions] ❷
    dim_str = '.'.join(dim_args)

    url = root_dir + '/' + dsname + '/' + dim_str + '/all'
    print('正在请求 URL：' + url)
    return requests.get(url, params=params) ❸
```

+   ❶ 不应将可变值（如 `{}`）用作 Python 函数的默认参数。有关此陷阱的说明，请参阅此 Python 指南。

❷ 我们首先使用 Python 列表推导式和 `join` 方法创建一个维度列表，其成员用加号连接（例如 `[USA+AUS, ...]`）。然后再次使用 `join` 将 `dim_str` 的成员用句点连接起来。

❸ 请注意，`requests` 的 `get` 方法可以接受一个参数字典作为其第二个参数，用于构造 URL 查询字符串。

我们可以如下使用此函数，以获取 2009 年至 2010 年美国和澳大利亚的经济数据：

```
response = make_OECD_request('QNA',
    (('USA', 'AUS'),('GDP', 'B1_GE'),('CUR', 'VOBARSA'), ('Q')),
    {'startTime':'2009-Q1', 'endTime':'2010-Q1'})

正在请求 URL：http://stats.oecd.org/sdmx-json/data/QNA/
    USA+AUS.GDP+B1_GE.CUR+VOBARSA.Q/all
```

现在，要查看数据，我们只需检查响应是否正常，并查看字典键：

```
if response.status_code == 200:
    json = response.json()
    json.keys()
Out: [u'header', u'dataSets', u'structure']
```

生成的 JSON 数据采用 SDMX 格式，旨在促进统计数据的交流。它不是最直观的格式，但数据集往往具有不太理想的结构。好消息是，Python 是一种非常适合将数据塑形的语言。对于 Python 的 pandas 库（参见第 8 章），有 pandaSDMX，它目前处理基于 XML 的格式。
OECD API 本质上是 RESTful 的，所有查询都包含在 URL 中，HTTP 动词 GET 指定一个获取操作。如果没有专门的 Python 库可用于该 API（例如，用于 Twitter 的 Tweepy），那么你最终可能需要编写类似示例 5-1 的代码。Requests 是一个非常友好、设计精良的库，几乎可以处理使用 Web API 所需的所有操作。

### 获取诺贝尔数据可视化的国家数据

对于我们要用工具链构建的诺贝尔奖可视化，有一些国家统计数据会派上用场。人口规模、三个字母的国际代码（例如，GDR、USA）和地理中心在可视化一个国际奖项及其分布时可能非常有用。REST countries 是一个方便的 RESTful Web 资源，提供各种国际统计数据。让我们使用它来获取一些数据。
对 REST countries 的请求采用以下形式：
https://restcountries.com/v3.1/<field>/<name>?<params>
与 OECD API（参见示例 5-1）一样，我们可以创建一个简单的调用函数，以便轻松访问 API 数据，如下所示：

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
    print('正在请求 URL：' + url)
    response = requests.get(url, params=params, headers=headers)

    if not response.status_code == 200:
        raise Exception('请求失败，状态码为 ' \
        + str(response.status_code))

    return response.json() # JSON 编码的数据
```

+   1. 在请求头中指定有效的 User-Agent 通常是个好主意。否则，某些站点可能会拒绝该请求。
在返回响应之前，确保其 HTTP 代码为 OK（200）；否则，引发一个带有有用消息的异常。

有了 `REST_country_request` 函数，让我们获取所有使用美元作为货币的国家列表：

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
  ... }]]
```

REST countries 上的完整数据集相当小，因此为了方便起见，我们将存储一份副本作为 JSON 文件。我们将在后续章节的探索性和展示性数据可视化中使用它：

```
import json

country_data = REST_country_request() # 全球所有数据

with open('data/world_country_data.json', 'w') as json_file:
    json.dump(country_data, json_file)
```

现在我们已经创建了几个自己的 API 消费者，让我们来看一些专门的库，它们将一些较大的 Web API 封装成易于使用的形式。

### 使用库访问 Web API

Requests 能够处理几乎所有 Web API，但随着 API 开始添加身份验证，并且数据结构变得更加复杂，一个好的包装库可以节省大量麻烦，并减少繁琐的簿记工作。在本节中，我将介绍几个更流行的包装库，让你了解工作流程和一些有用的起点。

## # 使用 Google 电子表格

如今，将实时数据集放在*云端*变得越来越普遍。因此，例如，你可能会发现自己需要可视化一个作为小组共享数据池的 Google 电子表格的某些方面。我倾向于将这些数据从 Google 生态系统中提取出来，放入 pandas 中开始探索（参见第 11 章），但一个好的库可以让你*就地*访问和调整数据，根据需要处理网络流量。

*gspread* 是访问 Google 电子表格最知名的 Python 库，使得操作变得相对轻松。

你需要 OAuth 2.0 凭据才能使用该 API。³ 最新的指南可以在 Google 开发者网站上找到。按照这些说明操作，应能提供一个包含你私钥的 JSON 文件。

你需要安装 *gspread* 和最新的 *google-auth* 客户端库。可以使用 *pip* 进行安装：

```
$ pip install gspread
$ pip install --upgrade google-auth
```

根据你的系统，你可能还需要 pyOpenSSL：

```
$ pip install PyOpenSSL
```

有关更多详细信息和故障排除，请阅读文档。

> Google 的 API 假定你尝试访问的电子表格是由你的 API 账户（而不是你的个人账户）拥有或共享的。用于共享电子表格的电子邮件地址可在你的 Google 开发者控制台以及用于 API 的 JSON 凭据密钥中找到。它应该类似于 *account-1@My Project...iam.gserviceaccount.com*。

安装这些库后，你应该能够只需几行代码即可访问你的任何电子表格。我使用的是 Microbe-scope 电子表格。示例 5-2 展示了如何加载该电子表格。

#### 示例 5-2. 打开 Google 电子表格

```
import gspread

gc = gspread.service_account(
    filename='data/google_credentials.json') ①

ss = gc.open("Microbe-scope") ②
```

① JSON 凭据文件是由 Google 服务提供的，通常格式为 *My Project-b8ab5e38fd68.json*。

② 这里我们按名称打开电子表格。其他选项有 `open_by_url` 或 `open_by_id`。详情请参阅 [gspread 文档](https://docs.gspread.org/)。

现在我们已经拿到了电子表格，我们可以查看它包含的工作表：

```
ss.worksheets()
Out:
[<Worksheet 'bugs' id:0>,
 <Worksheet 'outrageous facts' id:430583748>,
 <Worksheet 'physicians per 1,000' id:1268911119>,
 <Worksheet 'amends' id:1001992659>]

ws = ss.worksheet('bugs')
```

从电子表格中选中工作表 `bugs` 后，gspread 允许你访问和更改列、行和单元格值（假设该表不是只读的）。因此我们可以使用 `col_values` 命令获取第二列的值：

```
ws.col_values(1)
Out: [None,
 'grey = not plotted',
 'Anthrax (untreated)',
 'Bird Flu (H5N1)',
 'Bubonic Plague (untreated)',
 'C.Dificile',
 'Campylobacter',
 'Chicken Pox',
 'Cholera',...]
```

如果你在使用 gspread 访问 Google 电子表格时遇到 BadStatusLine 错误，可能是因为会话已过期。重新打开电子表格应该可以让事情恢复正常。这个 [gspread 的已解决问题](https://github.com/burnash/gspread/issues) 提供了更多信息。



尽管你可以直接使用 gspread 的 API 结合 Matplotlib 这样的绘图库进行绘图，但我更倾向于将整个工作表发送到 pandas——Python 强大的可编程电子表格工具。这可以通过 gspread 的 `get_all_records` 方法轻松实现，它返回一个包含条目字典的列表。该列表可以直接用于初始化一个 pandas DataFrame（详见第 195 页的“DataFrame”）：

```python
df = pd.DataFrame(ws.get_all_records(expected_headers=[]))
df.info()
Out:
<class 'pandas.core.frame.DataFrame'>
Int64Index: 41 entries, 0 to 40
Data columns (total 23 columns):
average basic reproductive rate     41 non-null object
case fatality rate                  41 non-null object
infectious dose                    41 non-null object
...
upper R0                            41 non-null object
viral load in acute stage           41 non-null object
yearly fatalities                  41 non-null object
dtypes: object(23)
memory usage: 7.5+ KB
```

在第 11 章中，我们将了解如何交互式地探索 DataFrame 的数据。

### 使用 Tweepy 操作 Twitter API

社交媒体的兴起产生了大量数据，并激发了人们对其中蕴含的社交网络、热门标签和媒体风暴进行可视化的兴趣。Twitter 的广播网络可能是精彩数据可视化最丰富的来源，其 API 提供了按用户、标签、日期等筛选推文的功能。

Python 的 Tweepy 是一个易于使用的 Twitter 库，提供了许多有用的功能，例如用于流式接收 Twitter 实时更新的 `StreamListener` 类。要开始使用它，你需要一个 Twitter 访问令牌，你可以按照 Twitter 文档中的说明创建你的 Twitter 应用程序来获取。创建此应用程序后，你可以通过点击 Twitter 应用页面上的链接来获取应用的密钥和访问令牌。

Tweepy 通常需要这里显示的四个授权要素：

```python
# 访问 Twitter API 的用户凭证变量
access_token = "2677230157-Ze3bWuBAw4kwoj4via2dEntU86...TD7z"
access_token_secret = "DxwKAvVzMFLq7WnQGnty49jgJ39Acu...paR8ZH"
consumer_key = "pIorGFGQHShuYQtIxzYWk1jMD"
consumer_secret = "yLc4Hw82G0Zn4vTi4q8pS8cNyHkn35BfIe...oVa4P7R"
```

定义了这些之后，获取推文就再容易不过了。这里我们使用令牌和密钥创建一个 OAuth 认证对象，并用它启动一个 API 会话。然后我们就可以获取时间线上的最新推文：

```python
import tweepy

auth = tweepy.OAuthHandler(consumer_key, consumer_secret)
auth.set_access_token(access_token, access_token_secret)

api = tweepy.API(auth)

public_tweets = api.home_timeline()
for tweet in public_tweets:
    print(tweet.text)
```

RT @Glinner: Read these tweets https://t.co/QqzJPsDxUD
Volodymyr Bilyachat https://t.co/VIyOHlje6b +1 bmeyer
#javascript
RT @bbcworldservice: If scientists edit genes to make people healthier does it change what it means to be human? https://t.co/Vciuyu6BCx h...
RT @ForrestTheWoods:
Launching something pretty cool tomorrow. I'm excited. Keep
...

Tweepy 的 API 类提供了许多便捷方法，你可以在 Tweepy 文档中查看。一种常见的可视化是使用网络图来展示 Twitter 子群中朋友和关注者的模式。可以使用 Tweepy 方法 `followers_ids`（获取所有关注者）和 `friends_ids`（获取所有被关注者）来构建这样的网络：

```python
my_follower_ids = api.get_follower_ids() ❶

followers_tree = {'followers': []}
for id in my_follower_ids:
    # 获取你关注者的关注者
    try:
        follower_ids = api.get_follower_ids(user_id=id) ❷
    except tweepy.errors.Unauthorized:
        print("Unauthorized to access user %d's followers" % (id))

followers_tree['followers'].append(
    {'id': id, 'follower_ids': follower_ids})
```

❶ 获取你的关注者 ID 列表（例如，[1191701545, 1554134420, ...]）。

❷ `follower_ids` 的第一个参数可以是用户 ID 或屏幕名称。

请注意，如果你尝试为任何拥有超过一百名关注者的用户构建网络，你很可能会遇到速率限制错误（解释见 [此 Stack Overflow 讨论](http://this-stack-overflow-thread)）。要克服这个问题，你需要实现一些基本的速率限制，将请求次数减少到每 15 分钟 180 次。或者，你可以向 Twitter 付费购买高级账户。

通过映射关注者的关注者，你可以创建一个连接网络，这可能揭示出围绕特定个人或主题聚集的群体和子群的一些有趣信息。在 [Gabe Sawhney 的博客](http://gabesawhneys-blog) 上有一个关于此类 Twitter 分析的精彩示例。

Tweepy 最酷的功能之一是其 `StreamListener` 类，它使得实时收集和处理筛选后的推文变得容易。许多令人难忘的可视化作品都使用了 Twitter 流的实时更新（参见 [FlowingData](http://flowingdata) 和 [DensityDesign](http://densitydesign) 的这些示例以获取灵感）。让我们设置一个小流来记录提及 Python、JavaScript 和 dataviz 的推文。这里我们只将结果打印到屏幕（在 `on_data` 中），但通常你会将它们缓存到文件或数据库中（或者使用 SQLite 两者兼顾）：

```python
import json

class MyStream(tweepy.Stream):
    """ 自定义推文流 """

    def on_data(self, tweet):
        """处理推文数据..."""
        print(tweet)

    def on_error(self, status):
        return True # 保持流打开

stream = MyStream(consumer_key, consumer_secret, access_token, access_token_secret)
# 使用关键词跟踪列表启动流
stream.filter(track=['python', 'javascript', 'dataviz'])
```

既然我们已经体验了在寻找有趣数据时可能遇到的 API 类型，那么让我们看看主要技巧：如果（通常如此）没有人以整洁、用户友好的形式提供你想要的数据，你将使用 Python 进行数据抓取。

## 数据抓取

抓取是用来描述从网上获取那些并非为程序化消费而设计的数据这一实践的主要隐喻。这是一个相当贴切的隐喻，因为抓取常常在于把握好“去除太多”与“去除太少”之间的平衡。创建程序从网页中尽可能干净地提取恰好合适的数据，是一门手艺技能，而且往往相当混乱。但回报是获得通常无法以任何其他方式获取的可视化数据。如果方法得当，抓取甚至能带来一种内在的满足感。

### 为什么我们需要抓取

在一个理想的虚拟世界中，数据会像图书馆一样在线组织，所有内容都通过一个复杂的、适用于网页的杜威十进制分类法进行编目。对于热衷于数据狩猎的人来说，不幸的是，网络是有机生长的，通常不受考虑初出茅庐的数据可视化者易于访问数据的约束。因此，实际上，网络就像一大堆数据，其中一些是干净可用的（谢天谢地，这部分比例正在增加），但大部分结构不佳，是为人类消费设计的。而人类能够解析那种混乱、结构不佳的数据，而我们相对迟钝的计算机在这方面则有问题。

抓取就是塑造选择模式，抓取我们想要的数据，留下其余的部分。幸运的话，包含数据的网页会有有用的指针，如命名的表格、特定的标识符而非通用的类等等。如果不走运，这些指针就会缺失，我们将不得不使用其他模式，或者在最坏的情况下，使用序数说明符，例如 *主 div 中的第三个表格*。这些显然相当脆弱，如果有人在第三个表格上方添加一个表格，它们就会失效。

在本节中，我们将处理一个小型抓取任务，以获取相同的诺贝尔奖获得者数据。我们将使用 Python 领域内最好的 Beautiful Soup 进行这次轻量级的抓取尝试，将更强大的 Scrapy 留待下一章使用。

![图示](img/7a5d604429eaae7a8d5d0e870901869a_172_0.png)

数据和图像存在于网络上这一事实并不意味着它们必然可以免费使用。对于我们的抓取示例，我们将使用维基百科，它允许在 [知识共享许可协议](#) 下完全重用。确保你抓取的任何内容都是可用的是个好主意，如有疑问，请联系网站维护者。你可能至少需要注明原作者。

> 5 现代机器学习和人工智能（AI）研究的很大一部分致力于创建能够处理混乱、嘈杂、模糊、非正式数据的计算机软件，但截至本书出版时，据我所知尚无现成的解决方案。



### Beautiful Soup 与 lxml

Python 的关键轻量级抓取工具是 Beautiful Soup 和 lxml。它们的主要选择语法不同，但令人困惑的是，每种工具都可以使用另一种的解析器。目前的共识似乎是 lxml 的解析器要快得多，但 Beautiful Soup 在处理格式不良的 HTML 时可能更健壮。就个人而言，我发现 lxml 已经足够健壮，并且其基于 xpath 的语法更强大，也常常更直观。我认为对于来自 Web 开发领域、熟悉 CSS 和 jQuery 的人来说，基于 CSS 选择器的选择方式要自然得多。根据你的系统，lxml 通常是 Beautiful Soup 的默认解析器。我们将在接下来的部分中使用它。

Beautiful Soup 是 Anaconda 软件包的一部分（参见第 1 章），可以通过 pip 轻松安装：

```
$ pip install beautifulsoup4
$ pip install lxml
```

### 初试爬虫

掌握了 Requests 和 Beautiful Soup，让我们给自己布置一个小任务：获取所有诺贝尔奖获得者的姓名、年份、类别和国籍。我们将从维基百科的诺贝尔奖主页面开始。向下滚动可以看到一个表格，列出了所有按年份和类别排列的获奖者，这符合我们最低的数据需求。

某种 HTML 浏览器对于网络爬虫来说几乎是必备的，而据我所知，最好的工具是 Chrome 的 Web 开发人员的 Elements 选项卡（参见第 92 页的“Elements 选项卡”）。图 5-1 展示了查询网页结构所涉及的关键元素。我们需要知道如何选择感兴趣的数据，这里是一个维基百科表格，同时避免页面上的其他元素。精心制作好的选择器模式是实现有效抓取的关键，而使用元素检查器高亮显示 DOM 元素不仅为我们提供了 CSS 模式，还通过右键单击提供了 xpath。后者是 DOM 元素选择的一种特别强大的语法，也是我们工业级抓取解决方案 Scrapy 的基础。

![图 5-1. 维基百科的诺贝尔奖主页：A 和 B 显示了 wikitable 的 CSS 选择器。右键单击并选择 C（Copy XPath）可获取表格的 xpath (//\*[@id="mw-content-text"]//table[1])。D 显示了由 jQuery 生成的 thead 标签。](img/7a5d604429eaae7a8d5d0e870901869a_174_0.png)

### 获取 Soup

在抓取目标网页之前，你需要做的第一件事是用 Beautiful Soup 解析它，将 HTML 转换为标签树层次结构或“汤”：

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
    # Return the content of the response parsed by Beautiful Soup
    return BeautifulSoup(response.content, "lxml") ❶
```

❶ 第二个参数指定我们要使用的解析器，即 lxml 的。

有了我们的 soup，让我们看看如何找到目标标签。

### 选择标签

Beautiful Soup 提供了几种从已解析的 soup 中选择标签的方法，其中细微的差别可能会让人困惑。在演示选择方法之前，让我们先获取诺贝尔奖页面的 soup：

```python
soup = get_Nobel_soup()
```

我们的目标表格（参见图 5-1）有两个定义类：`wikitable` 和 `sortable`（页面上有一些不可排序的表格）。我们可以使用 Beautiful Soup 的 `find` 方法来查找具有这些类的第一个表格标签。`find` 的第一个参数是标签名，第二个参数是一个包含 class、ID 和其他标识符的字典：

```python
In[3]: soup.find('table', {'class':'wikitable sortable'})
Out[3]:
<table class="wikitable sortable">
<tr>
<th>Year</th>
...
```

虽然我们已通过类名成功找到了表格，但这种方法不够健壮。让我们看看当我们改变 CSS 类的顺序时会发生什么：

```python
In[4]: soup.find('table', {'class':'sortable wikitable'})
# nothing returned
```

因此，`find` 关注类的顺序，使用类字符串来查找标签。如果类被指定为不同的顺序——在 HTML 编辑过程中很可能发生这种情况，那么 `find` 就会失败。这种脆弱性使得很难推荐使用 Beautiful Soup 的选择器，如 `find` 和 `find_all`。在进行快速编写时，我发现 lxml 的 CSS 选择器更容易、更直观。

使用 soup 的 `select` 方法（如果你在创建时指定了 lxml 解析器，该方法可用），你可以使用 HTML 元素的 CSS 类、ID 等来指定它。这个 CSS 选择器被转换为 lxml 内部使用的 xpath 语法。⁶

⁶ 任何使用过 JavaScript 的 jQuery 库的人都应该熟悉这种 CSS 选择语法，它也与 D3 使用的语法相似。

要获取我们的 wikitable，我们只需在 soup 中选择一个表格，使用点表示法来指定其类：

```python
In[5]: soup.select('table.sortable.wikitable')
Out[5]:
[<table class="wikitable sortable">
 <tr>
 <th>Year</th>
 ...
 ]
```

请注意，`select` 返回一个结果数组，找到 soup 中所有匹配的标签。lxml 提供了 `select_one` 便捷方法，用于仅选择一个 HTML 元素。让我们获取我们的诺贝尔奖表格，并看看它有哪些表头：

```python
In[8]: table = soup.select_one('table.sortable.wikitable')

In[9]: table.select('th')
Out[9]:
[<th>Year</th>,
 <th width="18%"><a href="/wiki/..._in_Physics.."></a></th>,
 <th width="16%"><a href="/wiki/..._in_Chemis.."></a></th>,
 ...
 ]
```

作为 `select` 的简写，你可以直接在 soup 上调用标签；因此以下两种方式是等效的：

```python
table.select('th')
table('th')
```

使用 lxml 的解析器时，Beautiful Soup 提供了多种不同的过滤器来查找标签，包括我们刚刚使用的简单字符串名称、使用正则表达式搜索、使用标签名称列表等等。有关更多详细信息，请参阅此综合列表。

除了 lxml 的 `select` 和 `select_one`，Beautiful Soup 还有 10 个便捷方法用于搜索已解析的树。这些本质上是 `find` 和 `find_all` 的变体，指定了它们搜索树的哪一部分。例如，`find_parent` 和 `find_parents` 不是查找树下的后代，而是查找被搜索标签的父标签。所有 10 个方法都可在 Beautiful Soup 官方文档中找到。

既然我们知道了如何选择维基百科表格，并且掌握了 lxml 的选择方法，让我们看看如何制作一些选择模式来获取我们想要的数据。

### 制作选择模式

成功选择了数据表格后，我们现在希望制作一些选择模式来抓取所需的数据。使用 HTML 浏览器，你可以看到单个获奖者包含在 `<td>` 单元格中，并有一个指向维基百科个人简介页面（对于个人而言）的 `href` `<a>` 链接。这是一个典型的示例行，包含我们可以用作目标以获取 `<td>` 单元格中数据的 CSS 类：

```html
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
        <a href="/wiki/Wilhelm_R%C3%B6ntgen"
           title="Wilhelm Röntgen">
          Wilhelm Röntgen
        </a>
      </span>
    </span>
  </td>
  <td>
    ...
  </td>
</tr>
```

如果我们遍历这些数据单元格，跟踪它们的行（年份）和列（类别），那么我们应该能够创建一个包含除国籍外所有指定数据的获奖者列表。

以下 `get_column_titles` 函数从表格中抓取诺贝尔类别列标题，忽略第一列年份。维基百科表格中的标题单元格通常包含一个网页链接的 'a' 标签；所有诺贝尔类别都符合这个模式，指向各自的维基百科页面。如果标题不可点击，我们存储其文本和一个空的 `href`：

```python
def get_column_titles(table):
    """ Get the Nobel categories from the table header """
    cols = []
    for th in table.select_one('tr').select('th')[1:]:
        link = th.select_one('a')
        # Store the category name and any Wikipedia link it has
        if link:
            cols.append({'name':link.text,
                         'href':link.attrs['href']})
        else:
            cols.append({'name':th.text, 'href':None})
    return cols
```

我们遍历表头，忽略第一年的列（`[1:]`）。这会选择如图 5-2 所示的列标题。

![图 5-2. 维基百科的诺贝尔奖得主表格](img/7a5d604429eaae7a8d5d0e870901869a_178_0.png)

让我们确认 `get_column_titles` 返回了我们想要的内容：

```
get_column_titles(table)
Out:
[{'name': 'Physics', \
  'href': '/wiki/List_of_Nobel_laureates_in_Physics'},
 {'name': 'Chemistry',\
  'href': '/wiki/List_of_Nobel_laureates_in_Chemistry'},...
]
```

```
def get_Nobel_winners(table):
    cols = get_column_titles(table)
    winners = []
    for row in table.select('tr')[1:-1]: ①
        year = int(row.select_one('td').text) # 获取第一个 <td>
        for i, td in enumerate(row.select('td')[1:]): ②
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

1.  获取所有从第二行开始的年份行，对应于图 5-2 中的行。
2.  找到图 5-2 中显示的 `<td>` 数据单元格。

遍历年份行，我们获取第一个年份列，然后遍历其余列，使用 `enumerate` 来跟踪索引，该索引将映射到类别列名。我们知道所有获奖者姓名都包含在 `<a>` 标签中，但偶尔会有额外的以 `#endnote` 开头的 `<a>` 标签，我们对此进行了过滤。最后，我们将一个包含年份、类别、姓名和链接的字典添加到我们的数据数组中。请注意，获奖者选择器包含一个 `attrs` 字典，其中包含 `<a>` 标签的 `href` 等属性。

让我们确认 `get_Nobel_winners` 返回了一个诺贝尔奖得主字典列表：

```
get_Nobel_winners(table)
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

现在我们有了诺贝尔奖得主的完整列表及其维基百科页面的链接，我们可以使用这些链接从个人的传记中抓取数据。这将涉及相当数量的请求，而且这不是我们真正想重复做的事情。明智且负责任⁷的做法是缓存我们抓取的数据，使我们能够尝试各种抓取实验，而无需返回维基百科。

### 缓存网页

在 Python 中快速搭建一个缓存器很容易，但通常更容易找到别人编写的、并慷慨捐赠给开源社区的更佳解决方案。Requests 有一个名为 requests-cache 的优秀插件，只需几行配置，就能满足你所有的基本缓存需求。

首先，我们使用 pip 安装该插件：

```
$ pip install --upgrade requests-cache
```

requests-cache 使用猴子补丁在运行时动态替换 requests API 的部分。这意味着它可以透明地工作。你只需安装其缓存，然后像往常一样使用 requests，所有缓存工作都会被处理好。以下是使用 requests-cache 的最简单方式：

```
import requests
import requests_cache

requests_cache.install_cache()
# 像往常一样使用 requests...
```

`install_cache` 方法有许多有用的选项，包括允许你指定缓存后端（sqlite, memory, mongodb, or redis）或设置缓存的过期时间（`expiry_after`，单位为秒）。因此，下面的代码创建一个名为 `nobel_pages` 的缓存，使用 sqlite 后端，页面在两小时（7,200 秒）后过期：

```
requests_cache.install_cache('nobel_pages',\
                             backend='sqlite', expire_after=7200)
```

requests-cache 将满足你的大部分缓存需求，而且使用起来再简单不过了。有关更多详细信息，请参阅官方文档，你还会发现一个关于请求节流的小例子，这是在进行批量抓取时一项有用的技术。

### 抓取获奖者的国籍

有了缓存机制，让我们尝试获取前 50 位获奖者的国籍作为实验。一个小小的 `get_winner_nationality()` 函数将使用我们之前存储的获奖者链接来抓取他们的页面，然后使用图 5-3 中显示的信息框来获取“国籍”属性。

![图 5-3](img/7a5d604429eaae7a8d5d0e870901869a_181_0.png)

![图 5-4](img/7a5d604429eaae7a8d5d0e870901869a_181_1.png)

在抓取时，你在寻找可靠的模式和包含有用数据的重复元素。正如我们将看到的，个人的维基百科信息框并非如此可靠的来源，但点击几个随机链接肯定会给人这种印象。根据数据集的大小，进行一些实验性的合理性检查是很好的。你可以手动完成，但正如本章开头所提到的，这无法扩展或提高你的技能水平。

示例 5-3 取我们之前抓取的其中一个获奖者字典，并返回一个带有“国籍”键（如果找到）的姓名标注字典。让我们在前 50 位获奖者上运行它，看看“国籍”属性缺失的频率如何。

#### 示例 5-3. 从获奖者的传记页面抓取其所属国家

```
HEADERS = {'User-Agent': 'Mozilla/5.0'}

def get_winner_nationality(w):
    """ 从获奖者的维基百科页面抓取传记数据 """
    response = requests.get('http://en.wikipedia.org' \
                            + w['link'], headers=HEADERS)
    content = response.content.decode('utf-8')
    soup = BeautifulSoup(content)
    person_data = {'name': w['name']}
    attr_rows = soup.select('table.infobox tr') ❶
    for tr in attr_rows: ❷
        try:
            attribute = tr.select_one('th').text
            if attribute == 'Nationality':
                person_data[attribute] = tr.select_one('td').text
        except AttributeError:
            pass

    return person_data
```

1.  我们使用 CSS 选择器来找到 class 为 `infobox` 的表格的所有 `<tr>` 行。
2.  遍历这些行，查找“Nationality”字段。

示例 5-4 显示，前 50 位获奖者中有 14 位未能通过我们尝试抓取其国籍的测试。就国际法学会而言，国家归属可能无关紧要，但西奥多·罗斯福是最典型的美国人之一。点击几个名字可以显示问题所在（见 *图 5-4*）。缺乏标准化的传记格式意味着经常使用 *Nationality* 的同义词，如玛丽·居里的 *Citizenship*；有时根本没有提及，如尼尔斯·芬森；而兰德尔·克里默的信息框里除了照片什么都没有。我们可以放弃将信息框作为获奖者国籍的可靠来源，但由于它们似乎是唯一的汇总数据常规来源，这又让我们回到了起点。在下一章中，我们将看到使用 Scrapy 和一个不同起始页面的成功方法。

#### 示例 5-4. 测试抓取的国籍

```
wdata = []
# 测试前 50 位获奖者
for w in winners[:50]:
    wdata.append(get_winner_nationality(w))
missing_nationality = []
for w in wdata:
    # 如果缺少 'Nationality'，则添加到列表中
    if not w.get('Nationality'):
        missing_nationality.append(w)
# 输出列表
missing_nationality
```

```
[{'name': 'Theodor Mommsen'},
 {'name': 'Élie Ducommun'},
 {'name': 'Charles Albert Gobat'},
 {'name': 'Pierre Curie'},
 {'name': 'Marie Curie'},
 {'name': 'Niels Ryberg Finsen'},
 ...
 {'name': 'Theodore Roosevelt'}, ... ]
```

![图 5-4. 没有记录国籍的获奖者](img/7a5d604429eaae7a8d5d0e870901869a_183_0.png)

尽管维基百科在生产环境中相对自由开放，数据是为人类消费而设计的，但你可以预料到严谨性的缺失。许多网站都有类似的陷阱，随着数据集变大，可能需要更多的测试来发现收集模式中的缺陷。

尽管我们的第一个抓取练习有点人为，是为了介绍工具，但我希望它捕捉到了网络抓取略显混乱的精髓。对诺贝尔数据集可靠“国籍”字段的最终无果追寻，本可以通过一些网络浏览和手动 HTML 源代码搜索来避免。然而，如果数据集显著更大而失败率稍小，那么编程检测（随着你熟悉抓取模块会变得越来越容易）就真正开始发挥作用了。

这个小抓取测试旨在介绍 Beautiful Soup，并表明收集我们需要的数据需要多一点思考，这在抓取中通常如此。在下一章中，我们将请出大杀器 Scrapy，并利用我们在本节学到的知识，收获我们为诺贝尔奖可视化所需的数据。



## 总结

在本章中，我们已经了解了将网络数据提取到Python容器、数据库或pandas数据集中的最常见方式的示例。Python的Requests库是HTTP协商的真正主力工具，也是我们数据可视化工具链中的一个基础工具。对于更简单的RESTful API，使用Requests消费数据只需几行Python代码即可完成。而对于更复杂的API，例如那些可能涉及复杂授权的API，像Tweepy（用于Twitter）这样的包装库可以省去很多麻烦。优秀的包装库还能跟踪访问速率，并在必要时对你的请求进行限流。这是一个关键考虑因素，尤其是当存在将不友好消费者拉黑的可能性时。

我们也开始了数据抓取的首次尝试，在没有API且数据仅供人类消费时，这通常是一个必要的备选方案。在下一章中，我们将使用Python的Scrapy——一个工业级强度的抓取库——来获取本书可视化所需的所有诺贝尔奖数据。

# 第六章
使用Scrapy进行重型抓取

随着你的抓取目标变得更加宏大，使用Beautiful Soup和requests进行临时性解决方案很快会变得一团糟。当请求催生更多请求时，管理抓取到的数据会变得棘手，如果你的请求是同步发出的，事情会迅速开始变慢。一大堆你可能未曾预料到的问题开始显现。正是在这个时候，你需要一个强大、稳健的库来解决所有这些问题甚至更多。这就是Scrapy的用武之地。

如果说Beautiful Soup是一把用于快速粗糙抓取的便捷小瑞士军刀，那么Scrapy就是一个可以轻松进行大规模数据抓取的Python库。它具备你期望的所有功能，比如内置缓存（带有过期时间）、通过Python的Twisted Web框架实现异步请求、用户代理随机化等等。拥有所有这些强大功能的代价是相当陡峭的学习曲线，而本章旨在通过一个简单的例子来平滑这条曲线。我认为Scrapy是对任何数据可视化工具包的有力补充，真正开启了网络数据收集的可能性。

在第134页的“抓取数据”一节中，我们成功抓取了一个包含所有诺贝尔奖得主姓名、年份和类别的数据集。我们对其传记页面进行了试探性抓取，结果发现提取国籍信息将会很困难。在本章中，我们将为诺贝尔奖数据设定更高的目标，旨在抓取如示例6-1所示格式的对象。

# 示例6-1. 我们的目标诺贝尔奖JSON对象

```
{
    "category": "Physiology or Medicine",
    "country": "Argentina",
    "date_of_birth": "8 October 1927",
    "date_of_death": "24 March 2002",
    "gender": "male",
    "link": "http://en.wikipedia.org/wiki/C%C3%A9sar_Milstein",
    "name": "César Milstein",
    "place_of_birth": "Bahía Blanca, Argentina",
    "place_of_death": "Cambridge, England",
    "text": "César Milstein, Physiology or Medicine, 1984",
    "year": 1984
}
```

除了这些数据外，我们还将尝试抓取获奖者的照片（如适用）和一些简短的传记数据（见图6-1）。我们将使用这些照片和正文为我们的诺贝尔奖可视化增添一点特色。

![](img/7a5d604429eaae7a8d5d0e870901869a_187_0.png)

# 设置Scrapy

Scrapy应该是Anaconda包的一部分（见第1章），所以你应该已经拥有了。如果没有，你可以使用以下conda命令行进行安装：

```
$ conda install -c https://conda.anaconda.org/anaconda scrapy
```

如果你没有使用Anaconda，一个快速的pip install就能解决问题：

```
$ pip install scrapy
```

安装Scrapy后，你应该可以使用`scrapy`命令。与绝大多数Python库不同，Scrapy被设计为在一个抓取项目的上下文中通过命令行驱动，该上下文由配置文件、抓取爬虫、管道等定义。让我们使用`startproject`选项为诺贝尔奖抓取生成一个新项目。这将生成一个项目文件夹，因此请确保你从一个合适的工作目录运行它：

```
$ scrapy startproject nobel_winners
New Scrapy project 'nobel_winners' created in:
    /home/kyran/workspace/.../scrapy/nobel_winners

You can start your first spider with:
    cd nobel_winners
    scrapy genspider example example.com
```

正如`startproject`的输出所示，你需要切换到`nobel_winners`目录才能开始使用Scrapy。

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

如图所示，项目目录中有一个同名的子目录和一个配置文件`scrapy.cfg`。`nobel_winners`子目录是一个Python模块（包含`__init__.py`文件），其中包含几个骨架文件和一个`spiders`目录，该目录将包含你的爬虫。

# 确定目标

在第134页的“抓取数据”一节中，我们尝试从诺贝尔奖得主的传记页面抓取他们的国籍信息，但发现许多情况下这些信息缺失或标签不一致（见第5章）。与其间接获取国家数据，一些维基百科搜索揭示了一条途径。有一个页面按国家列出了获奖者。获奖者以带标题的有序列表形式呈现（见图6-2），而不是表格形式，这使得恢复我们基本的姓名、类别和年份数据变得更加困难。此外，数据组织也不理想（例如，国家标题和获奖者列表不在有用的、独立的块中）。正如我们将看到的，几个结构良好的Scrapy查询就能轻松获取我们需要的数据。

图6-2展示了我们第一个爬虫的起始页面及其将要定位的关键元素。一个国家名称标题列表（A）后面跟着一个由其诺贝尔奖获奖公民组成的有序列表（B）。

![](img/7a5d604429eaae7a8d5d0e870901869a_189_0.png)

图6-2. 按国籍抓取维基百科上的诺贝尔奖

为了抓取列表数据，我们需要启动Chrome浏览器的开发者工具（见第92页的“Elements标签页”），并使用Elements标签页及其检查器（放大镜）检查目标元素。图6-3展示了我们第一个爬虫的关键HTML目标：包含国家名称的标题标签（h2），后面跟着一个获奖者有序列表（ol）。

![](img/7a5d604429eaae7a8d5d0e870901869a_190_0.png)

图6-3. 查找维基列表的HTML目标

# 使用Xpath定位HTML

Scrapy使用[xpath](https://example.com)来定义其HTML目标。Xpath是一种用于描述X(HTML)文档部分的语法，虽然它可能变得相当复杂，但基础知识是直接的，并且通常能解决手头的工作。

你可以通过使用Chrome的Elements标签页悬停在源代码上，然后右键单击并选择“Copy XPath”来获取HTML元素的xpath。例如，对于我们诺贝尔奖维基列表中的国家名称（[图6-3](#figure)）中的h2标签，选择阿根廷（第一个国家）的xpath会得到以下内容：

`//*[@id="mw-content-text"]/div[1]/h3[1]`

我们可以使用以下xpath规则来解读它：

```
//E
文档中任何位置的元素 <E> (例如，//img 获取页面上所有的图片)

//E[@id="foo"]
选择具有ID为foo的元素 <E>

//*[@id="foo"]
选择任何具有ID为foo的元素

//E/F[1]
元素 <E> 的第一个子元素 <F>

//E/*[1]
元素 <E> 的第一个子元素
```

遵循这些规则可以看出，我们的阿根廷标题 //*[@id="mw-content-text"]/div[1]/h3[1] 是ID为mw-content-text的DOM元素的第一个div的第一个标题子元素（h2）。这等效于以下HTML：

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

注意，与Python不同，xpath不使用基于零的索引，而是将第一个成员标记为1。

# 使用Scrapy Shell测试Xpath

正确设置xpath定位对于良好的抓取至关重要，并且可能涉及一定程度的迭代。Scrapy通过提供一个命令行shell使这个过程变得容易得多，该shell接受一个URL并创建一个响应上下文，你可以在其中尝试你的xpath，如下所示：

```
$ scrapy shell https://en.wikipedia.org/wiki/List_of_Nobel_laureates_by_country

2021-12-09 14:31:06 [scrapy.utils.log] INFO: Scrapy 2.5.1 started
(bot: nobel_winners)
...

2021-12-09 14:31:07 [scrapy.core.engine] INFO: Spider opened
2021-12-09 14:31:07 [scrapy.core.engine] DEBUG: Crawled (200)
<GET https://en.wikip...List_of_Nobel_laureates_by_country>
(referer: None)
[s] Available Scrapy objects:

[s]   crawler  <scrapy.crawler.Crawler object at 0x3a8f510>
[s]   item     {}
[s]   request  <GET https://...Nobel_laureates_by_country>
[s]   response <200 https://...Nobel_laureates_by_country>
[s]   settings <scrapy.settings.Settings object at 0x34a98d0>
[s]   spider   <DefaultSpider 'default' at 0x3f59190>

[s] Useful shortcuts:
```



# 使用相对XPath进行选择

如前所述，Scrapy的xpath选择会返回选择器列表，这些列表本身又拥有自己的xpath方法。在使用xpath方法时，明确区分相对选择和绝对选择至关重要。我们以诺贝尔奖维基百科页面的目录为例来阐明这一区别。

该目录的结构如下所示：

```
<div id='toc'>... >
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

我们可以使用对response的标准xpath查询来选择诺贝尔奖维基百科页面的目录，并获取ID为`toc`的div元素：

In [21]: toc = response.xpath('//div[@id="toc"]')[0]

若要获取所有国家对应的`<li>`列表标签，可以在已选中的toc div上使用相对xpath。观察图6-3中的HTML可知，国家的无序列表`<ul>`是目录顶层列表的第二个列表项中的第一个列表成员。可以通过以下等效的xpath来选择该列表，两者都相对于当前的toc选择来选择子元素：

```
In [22]: lis = toc.xpath('.//ul/li[2]/ul/li')
In [23]: lis = toc.xpath('ul/li[2]/ul/li')
In [24]: len(lis)
Out[24]: 81 # 目录中的国家数量（2022年7月）
```

一个常见的错误是在当前选择上使用非相对的xpath选择器，这会从整个文档中进行选择，在此例中会选中所有无序的（`<ul>`）`<li>`标签：

```
In [25]: lis = toc.xpath('//ul/li')
In [26]: len(lis)
Out[26]: 271
```

在论坛中，因混淆相对查询和非相对查询而产生的错误比比皆是，因此充分了解其区别并留意那些点号至关重要。

为你的目标元素获取正确的xpath表达式可能有点棘手，那些棘手的边界情况可能需要复杂的嵌套子句。使用一份编写良好的速查表在这里会大有帮助，幸运的是有许多优秀的xpath速查表。在devhints.io上可以找到一份非常精良的选择。

# 第一个Scrapy爬虫

掌握了一点xpath知识后，让我们来编写第一个爬虫，目标是获取获奖者的国家和链接文本（图6-2 A和B）。

Scrapy称其爬虫为*spiders*，每个爬虫都是一个Python模块，放置在项目的*spiders*目录中。我们将第一个爬虫命名为*nwinner_list_spider.py*：

```
.
├── nobel_winners
│   ├── __init__.py
│   ├── items.py
│   ├── middlewares.py
│   ├── pipelines.py
│   ├── settings.py
│   └── spiders
│       ├── __init__.py
│       └── nwinners_list_spider.py <--
└── scrapy.cfg
```

爬虫是`scrapy.Spider`类的子类，任何放置在*spiders*目录中的爬虫都会被Scrapy自动检测到，并可以通过名称被scrapy命令行工具访问。

示例6-2中展示的基础Scrapy爬虫遵循了你将在大多数爬虫中使用的模式。首先，你继承一个Scrapy Item来为你的爬取数据创建字段（示例6-2的A部分）。然后，你通过继承`scrapy.Spider`来创建一个命名的爬虫（示例6-2的B部分）。当你从命令行调用scrapy时，会用到爬虫的名称。每个爬虫都有一个`parse`方法，用于处理指向`start_url`类属性中包含的起始URL列表的HTTP请求。在我们的例子中，起始URL是诺贝尔奖获得者按国家分类的维基百科页面。

# 使用Scrapy Shell

现在我们有了一个基于IPython的shell，具备代码补全和语法高亮功能，可以在此尝试我们的xpath定位。让我们抓取维基百科页面上的所有`<h3>`标题：

```
In [1]: h3s = response.xpath('//h3')
```

生成的h3s是一个SelectorList，一个特殊的Python列表对象。让我们看看我们有多少个标题：

```
In [2]: len(h3s)
Out[2]: 91
```

我们可以通过在Scrapy shell中选择第一个Selector对象并在其后附加一个点，然后按Tab键来查询其方法和属性：

```
In [3] h3 = h3s[0]
In [4] h3.
       attrib             get             re              remove           ...
       css                getall          re_first        remove_namespaces ...
       extract            namespaces      register_namespace response       ...
```

你经常会使用`extract`方法来获取xpath选择器的原始结果：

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

这表明我们的国家标题从第一个`<h3>`开始，并包含一个class为mw-headline的span元素。我们可以利用mw-headline类的存在来过滤我们的国家标题，并将内容作为国家标签。让我们尝试一个xpath，使用选择器的`text`方法从mw-headline span中提取文本。注意，我们使用的是`<h3>`选择器的xpath方法，这使得xpath查询相对于该元素：

```
In [7]: h3_arg = h3
In [8]: country = h3_arg.xpath(\
                      'span[@class="mw-headline"]/text()')\
                  .extract()
In [9]: country
Out[9]: ['Argentina']
```

`extract`方法返回一个可能匹配的列表，在我们的例子中是单个'Argentina'字符串。通过遍历h3s列表，我们现在可以获取所有国家名称。

假设我们有了一个国家的`<h3>`标题，我们现在需要获取其后跟随的诺贝尔奖获得者的`<ol>`有序列表（图6-2 B）。很方便的是，xpath的`following-sibling`选择器正好可以做到这一点。让我们抓取阿根廷标题后的第一个有序列表：

```
In [10]: ol_arg = h3_arg.xpath('following-sibling::ol[1]')
Out[10]: ol_arg
[<Selector xpath='following-sibling::ol[1]' data=u'<ol><li>
<a href="/wiki/C%C3%A9sar_Milst'>]
```

查看`ol_arg`的截断数据表明我们已选择了一个有序列表。注意，即使只有一个选择器，xpath仍然返回一个SelectorList。为方便起见，你通常会直接选择第一个成员：

```
In [11]: ol_arg = h3_arg.xpath('following-sibling::ol[1]')[0]
```

既然我们已经得到了有序列表，让我们获取其成员`<li>`元素的列表（截至2022年中）：

```
In [12]: lis_arg = ol_arg.xpath('li')
In [13]: len(lis_arg)
Out[13]: 5
```

让我们使用`extract`来检查其中一个列表元素。作为初步测试，我们试图抓取获奖者的名字并捕获列表元素的文本：

```
In [14]: li = lis_arg[0] # 选择第一个列表元素
In [15]: li.extract()
Out[15]:
'<li><a href="/wiki/C%C3%A9sar_Milstein"
       title="C\xe9sar Milstein">C\xe9sar Milstein</a>,
       Physiology or Medicine, 1984</li>'
```

提取列表元素显示了一种标准模式：一个指向获奖者维基百科页面的超链接名称，后跟逗号分隔的获奖类别和年份。获取获奖者姓名的一个可靠方法是直接选择列表元素第一个`<a>`标签的文本：

```
In [16]: name = li.xpath('a//text()')[0].extract()
In [17]: name
Out[17]: 'César Milstein'
```

获取例如列表元素中的所有文本，剥离掉各种HTML `<a>`、`<span>`和其他标签通常很有用。`descendant-or-self`为我们提供了一种便捷的方法来完成此操作，它生成一个包含所有后代文本的列表：

```
In [18]: list_text = li.xpath('descendant-or-self::text()')\
                .extract()
In [19]: list_text
Out[19]: ['César Milstein', '*', 'Physiology or Medicine, 1984']
```

我们可以通过连接列表元素来获取完整文本：

In [20]: ' '.join(list_text)
Out[20]: 'César Milstein *, Physiology or Medicine, 1984'

注意`list_text`的第一个项目就是获奖者的姓名，这为我们提供了另一种访问方式，例如，当它缺少超链接时。

现在我们已经确定了针对我们抓取目标（诺贝尔奖获得者的姓名和链接文本）的xpath，让我们将它们整合到我们的第一个Scrapy爬虫中。



## 示例 6-2. 第一个 Scrapy 爬虫

```python
# nwinners_list_spider.py

import scrapy
import re
# A. 定义要抓取的数据
class NWinnerItem(scrapy.Item):
    country = scrapy.Field()
    name = scrapy.Field()
    link_text = scrapy.Field()

# B. 创建一个命名的爬虫
class NWinnerSpider(scrapy.Spider):
    """ 抓取诺贝尔奖得主的国家和链接文本。 """

    name = 'nwinners_list'
    allowed_domains = ['en.wikipedia.org']
    start_urls = [
        "http://en.wikipedia.org ... of_Nobel_laureates_by_country"
    ]
    # C. 处理 HTTP 响应的解析方法
    def parse(self, response):

        h3s = response.xpath('//h3')

        for h3 in h3s:
            country = h3.xpath('span[@class="mw-headline"]/text()').extract()
            if country:
                winners = h3.xpath('following-sibling::ol[1]')
                for w in winners.xpath('li'):
                    text = w.xpath('descendant-or-self::text()').extract()
                    yield NWinnerItem(
                        country=country[0], name=text[0],
                        link_text = ' '.join(text)
                    )
```

- 1. 获取页面上所有的 `<h3>` 标题，其中大部分将是我们的目标国家标题。
- 2. 在可能的情况下，获取带有 mw-headline 类的 `<h3>` 元素的子元素 `<span>` 的文本。
- 3. 获取该国家的获奖者列表。

示例 6-2 中的 `parse` 方法接收来自维基百科诺贝尔奖页面的 HTTP 请求响应，并生成 Scrapy 项目，这些项目随后被转换为 JSON 对象并追加到输出文件中，该文件是一个 JSON 对象数组。

让我们运行我们的第一个爬虫，以确保我们正确地解析和抓取了诺贝尔奖数据。首先，导航到爬虫项目的 *nobel_winners* 根目录（包含 *scrapy.cfg* 文件）。让我们看看有哪些可用的爬虫：

```
$ scrapy list
nwinners_list
```

正如预期的那样，我们在 *spiders* 目录中有一个名为 *nwinners_list* 的爬虫。为了启动爬虫，我们使用 *crawl* 命令，并将输出定向到一个 *nwinners.json* 文件。默认情况下，我们会看到很多伴随爬取过程的 Python 日志信息：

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
     'item_scraped_count': 1169, ⓐ}
2021- ... [scrapy.core.engine] INFO: Spider closed (finished)
```

> ⓐ 我们从该页面抓取了 1,169 名诺贝尔奖得主。

*scrapy crawl* 的输出显示成功抓取了 1,169 个项目。让我们查看 JSON 输出文件，以确保一切按计划进行：

```
$ head nobel_winners.json
[{"country": "Argentina",
  "link_text": "\C\u00e9sar Milstein , Physiology or Medicine,\"
  " 1984",
  "name": "\C\u00e9sar Milstein"},
 {"country": "Argentina",
  "link_text": "Adolfo P\u00e9rez Esquivel , Peace, 1980",
  "name": "Adolfo P\u00e9rez Esquivel"},
 ...
```

正如你所看到的，我们得到了一个 JSON 对象数组，其中四个关键字段都存在且正确。

现在我们有了一个能够成功抓取页面上所有诺贝尔奖得主列表数据的爬虫，让我们开始优化它，以便抓取我们为诺贝尔奖可视化所针对的所有数据（参见示例 6-1 和图 6-1）。

首先，让我们将计划抓取的所有数据作为字段添加到我们的 `scrapy.Item` 中：

```python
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
```

同样，简化代码并使用一个专门的函数 `process_winner_li` 来处理获奖者的链接文本是合理的。我们将向它传递一个链接选择器和一个国家名称，并返回一个包含抓取数据的字典：

```python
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

## 拥抱正则表达式

> 有些人遇到问题时会想：“我知道了，我可以用正则表达式。” 现在他们有了两个问题。
—Jamie Zawinski

前面的引文是陈词滥调，但它确实概括了很多人对正则表达式（regexes）的感受。正则表达式使用字符序列来定义一个用于字符串匹配的搜索表达式。Python 和 JavaScript 都内置了对它们的处理。

在 Python 中，`re` 模块提供了许多正则表达式方法。一个常见的任务可能是找到文档中所有的电子邮件地址，通过 `foo@bar.com` 这样的形式识别电子邮件字符串。让我们创建一个正则表达式来查找它们，并分解这个过程：²

```python
In [12]: txt = 'Feel free to contact me at pyjdataviz@kyrandale.com with any feedback.'

In [13]: re.findall(r'[\w\.-]+@[\w\.-]+', txt)
Out[13]: ['pyjdataviz@kyrandale.com']
```

`findall` 方法将正则表达式字符串（前面带有 `r`）作为其第一个参数，将要搜索的文本作为其第二个参数。电子邮件搜索模式使用以下规则：

- \w 匹配包含数字和大小写字母的字母数字字符串（正则表达式简写为 [0-9a-zA-Z_]）
- \ 转义一个特殊字符
- \. 匹配一个点
- - 匹配一个连字符
- + 匹配方括号内的字符串一次或多次

总的来说，这些规则匹配任何由 @ 连接的两个字符串，并且这些字符串包含字母数字字符、点或连字符。这显然是一种相当宽泛的模式（例如，`.@.` 将匹配），你可能需要对其进行优化。例如，如果你只搜索 Gmail 地址，可以使用 `r'[\w.\-]@gmail.com`。

尽管正则表达式的语法起初可能具有挑战性，但事实是，网络抓取通常涉及匹配混乱且规范不足的数据的模式，而正则表达式几乎是为许多出现的任务量身定制的。你或许可以绕过它们，但稍微接纳它们会让你的生活轻松很多，好消息是，一点点努力就能带来很大帮助。参见示例 6-3 中的一些示例。

² 有一些方便的在线工具用于测试正则表达式，其中一些是特定于编程语言的。Pyregex 是一个不错的 Python 工具，并附带了一个方便的备忘单。

`process_winner_li` 方法在示例 6-3 中展示。使用一些正则表达式来查找获奖年份和类别，从获奖者的 `<li>` 标签中提取信息，填充一个 `wdata` 字典。

## 示例 6-3. 处理获奖者列表项

```python
# ...
import re
BASE_URL = 'http://en.wikipedia.org'
# ...

def process_winner_li(w, country=None):
    """
    处理获奖者的 <li> 标签，酌情添加出生国或国籍。
    """
    wdata = {}
    # 从 <a> 标签中获取 href 链接地址
    wdata['link'] = BASE_URL + w.xpath('a/@href').extract()[0] ❶
    
    text = ' '.join(w.xpath('descendant-or-self::text()')\
                    .extract())
    # 获取逗号分隔的姓名并去除尾随空格
    wdata['name'] = text.split(',')[0].strip()
    
    year = re.findall('\d{4}', text) ❷
    if year:
        wdata['year'] = int(year[0])
    else:
        wdata['year'] = 0
        print('Oops, no year in ', text)
    
    category = re.findall(
        'Physics|Chemistry|Physiology or Medicine|Literature|'\
        'Peace|Economics',
        text) ❸
    if category:
        wdata['category'] = category[0]
    else:
        wdata['category'] = ''
        print('Oops, no category in ', text)
    
    if country:
        if text.find('*') != -1: ❹
            wdata['country'] = ''
            wdata['born_in'] = country
        else:
            wdata['country'] = country
            wdata['born_in'] = ''
```



## 抓取个人传记页面

主维基百科诺贝尔奖按国家分类页面为我们提供了大量目标数据，但获奖者的出生日期、死亡日期（如适用）以及性别信息仍需抓取。希望这些信息能以显式或隐式的方式存在于他们的传记页面（针对非机构获奖者）中。现在是时候启动 Chrome 浏览器的“元素”标签页，查看这些页面，以确定如何提取所需数据了。

我们在上一章（第 5 章）中看到，个人页面上的可见信息框并非可靠的信息来源，并且常常完全缺失。直到最近，一个隐藏的 `persontdata` 表格（见图 6-4）仍能相当可靠地提供出生地、死亡日期等信息。不幸的是，这个便捷的资源已被弃用。好消息是，这是改进传记信息分类的一部分努力，通过在 Wikidata（维基百科用于存储其结构化数据的中央存储库）中为其提供专门空间来实现。

> 3 作者曾因此项移除而受影响。
> 4 参见维基百科了解解释。

```
</table>
<table id="persondata" class="persondata noprint" style="border:1px solid #a...">
<tr>
<th colspan="2"><a href="/wiki/Wikipedia:Persondata" title="Wikipedia:Person...">
</tr>
<tr>
<td class="persondata-label" style="color:#aaa;">Name</td>
<td>Röntgen, Wilhelm</td>
</tr>
<tr>
<td class="persondata-label" style="color:#aaa;">Alternative names</td>
<td>Conrad</td>
</tr>
```

*图 6-4. 诺贝尔奖得主的隐藏 persondata 表格*

使用 Chrome 的“元素”标签页检查维基百科的传记页面，可以看到指向相关 Wikidata 项目的链接（见图 6-5），该链接将带你访问保存在 [https://www.wikidata.org](https://www.wikidata.org) 上的传记数据。通过跟踪此链接，我们可以抓取在那里找到的任何内容，我们希望这将是目标数据的主要部分——重要日期和地点（见示例 6-1）。

![](img/7a5d604429eaae7a8d5d0e870901869a_202_0.png)

*图 6-5. 指向获奖者 Wikidata 的超链接*

跟踪 Wikidata 的链接会显示一个包含我们正在寻找的数据字段的页面，例如我们获奖者的出生日期。如图 6-6 所示，这些属性嵌套在计算机生成的 HTML 及其相关代码中，我们可以将其用作抓取标识符（例如，出生日期的代码是 P569）。

![](img/7a5d604429eaae7a8d5d0e870901869a_203_0.png)

如图 6-7 所示，我们实际需要的数据（本例中是一个日期字符串）包含在 HTML 的进一步嵌套分支中，位于其各自的属性标签内。通过选择 `div` 并右键单击，我们可以存储该元素的 xpath，并用它来告诉 Scrapy 如何获取其包含的数据。

![](img/7a5d604429eaae7a8d5d0e870901869a_204_0.png)

*图 6-7. 获取 Wikidata 属性的 xpath*

现在我们有了查找抓取目标所需的 xpath，让我们将它们整合起来，看看 Scrapy 如何链接请求，从而支持复杂的多页面抓取操作。

## 链接请求并生成数据

在本节中，我们将看到如何链接 Scrapy 请求，使我们能够跟踪超链接并沿途抓取数据。首先，让我们启用 Scrapy 的页面缓存功能。在测试 xpath 目标时，我们希望限制对维基百科的请求次数，并且缓存已获取的页面也是一种良好的习惯。与一些其他数据集不同，我们的诺贝尔奖得主数据每年只更新一次。<sup>5</sup>

## 缓存页面

正如您所料，Scrapy 拥有一个[复杂的缓存系统](#)，允许您对页面缓存进行精细控制（例如，允许您在数据库或文件系统存储后端之间进行选择、页面过期时间等）。它是通过在我们项目的 `settings.py` 模块中启用的[中间件](#)实现的。有多种选项可供选择，但出于我们诺贝尔奖抓取的目的，只需将 `HTTPCACHE_ENABLED` 设置为 `True` 即可：

> 5 严格来说，维基百科社区会持续进行编辑，但基本细节在下一组奖项颁布前应保持稳定。

```
# -*- coding: utf-8 -*-

# Scrapy settings for nobel_winners project
#
# This file contains only the most important settings by
# default. All the other settings are documented here:
#
# http://doc.scrapy.org/en/latest/topics/settings.html
#

BOT_NAME = 'nobel_winners'

SPIDER_MODULES = ['nobel_winners.spiders']
NEWSPIDER_MODULE = 'nobel_winners.spiders'

# Crawl responsibly by identifying yourself
# (and your website) on the user-agent
#USER_AGENT = 'nobel_winners (+http://www.yourdomain.com)'

HTTPCACHE_ENABLED = True
```

请查看 Scrapy 文档中关于 Scrapy 中间件的完整范围。

在勾选了缓存选项后，让我们看看如何链接 Scrapy 请求。

## 生成请求

我们现有爬虫的 `parse` 方法遍历诺贝尔奖得主列表，使用 `process_winner_li` 方法抓取国家、姓名、年份、类别和传记超链接字段。我们现在希望使用这些传记超链接来生成一个 Scrapy 请求，该请求将获取传记页面并将其发送到一个自定义方法进行抓取。

Scrapy 实现了一种 Python 风格的链接请求模式，使用 Python 的 `yield` 语句创建一个生成器，使 Scrapy 能够轻松处理我们发起的任何额外页面请求。示例 6-4 展示了该模式的实际应用。

*示例 6-4. 使用 Scrapy 生成请求*

```
class NWinnerSpider(scrapy.Spider):
    name = 'nwinners_full'
    allowed_domains = ['en.wikipedia.org']
    start_urls = [
        "https://en.wikipedia.org/wiki/List_of_Nobel_laureates" \
        "_by_country"
    ]
```

> 6 参见 Jeff Knupp 的博客 "Everything I Know About Python"，其中很好地概述了 Python 生成器和 yield 的使用。

```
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
```

```
def parse_bio(self, response):
    item = response.meta['item']
```

① 使用从 `process_winner_li` 中抓取的链接 (`wdata['link']`) 向获奖者的传记页面发起请求。

② 设置回调函数来处理响应。

③ 创建一个 Scrapy Item 来保存我们的诺贝尔奖数据，并使用刚刚从 `process_winner_li` 抓取的数据初始化它。此 Item 数据被附加到请求的元数据中，以便任何响应都能访问它。

④ 通过生成 (yield) 请求，我们使 `parse` 方法成为一个可消费请求的生成器。

⑤ 此方法处理来自我们传记链接请求的回调。为了将抓取的数据添加到我们的 Scrapy Item 中，我们首先从响应元数据中检索它。

我们在第 164 页“抓取个人传记页面”中对维基百科页面的调查表明，我们需要从获奖者的传记页面中定位其 Wikidata 链接，并使用它来生成一个请求。然后，我们将从响应中抓取日期、地点和性别数据。

示例 6-5 展示了用于抓取我们获奖者传记数据的两个方法：`parse_bio` 和 `parse_wikidata`。`parse_bio` 使用抓取到的 Wikidata 链接请求 Wikidata 页面，并生成该请求，就像之前在 `parse` 方法中生成请求一样。在请求链的末尾，`parse_wikidata` 检索 Item 并填写 Wikidata 上可用的任何字段，最终将 Item 生成 (yield) 给 Scrapy。



## 示例 6-5. 解析获奖者传记数据

```python
# ...

def parse_bio(self, response):

    item = response.meta['item']
    href = response.xpath("//li[@id='t-wikibase']/a/@href")\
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
        code_block = response.xpath('//*[[@id="%s"]'%(prop['code']))
        # continue if the code_block exists
        if code_block:
            # We can use the css selector, which has superior class
            # selection
            values = code_block.css('.wikibase-snakview-value')
            # the first value corresponds to the code property\
            # (e.g., '10 August 1879')
            value = values[0]
            prop_sel = value.xpath('.%s/text()'%link_html)
            if prop_sel:
                item[prop['name']] = prop_sel[0].extract()

    yield item
```

① 提取图 6-5 中确定的指向 Wikidata 的链接。
1.  从 URL 中提取 wiki_code，例如，http://wikidata.org/wiki/Q155525 → Q155525。
2.  使用 Wikidata 链接生成一个请求，该请求以我们的爬虫的 `parse_wikidata` 作为回调函数来处理响应。
3.  这些是我们之前找到的属性代码（参见图 6-6），其名称对应于我们的 Scrapy item `NWinnerItem` 中的字段。那些 `link` 属性为 `True` 的项包含在 `<a>` 标签中。
4.  最后，我们 `yield` 这个 item，此时它应该已经包含了来自维基百科的所有目标数据。

现在我们的请求链已就绪，让我们检查爬虫是否正在抓取我们所需的数据：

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
	 'name': u'César Milstein',
	 'country': u'Argentina',
	 'place_of_birth': u'Bahía Blanca',
	 'place_of_death': u'Cambridge',
	 'text': u'César Milstein , Physiology or Medicine, 1984',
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

情况看起来不错。除了 `born_in` 字段（它依赖于维基百科诺贝尔奖得主主列表中名称旁边的星号），我们正在获取所有目标数据。这个数据集现在已准备好在下一章中由 pandas 进行清洗。

既然我们已经抓取了诺贝尔奖得主的基本传记数据，让我们继续抓取剩余的目标：一些传记正文文本，以及这位伟大男性或女性的照片（如果有的话）。

## Scrapy 管道

为了给我们的诺贝尔奖可视化增添一点个性，最好能有一些传记文本和获奖者的图像。维基百科的传记页面通常提供这些内容，所以让我们来抓取它们。

到目前为止，我们抓取的数据都是文本字符串。为了抓取各种格式的图像，我们需要使用一个 Scrapy 管道。管道提供了一种后处理我们已抓取项目的方式，您可以定义任意数量的管道。您可以自己编写，也可以利用 Scrapy 已经提供的管道，例如我们将要使用的 `ImagesPipeline`。

在其最简单的形式中，一个管道只需要定义一个 `process_item` 方法。该方法接收抓取的项目和爬虫对象。让我们编写一个小管道，使用我们现有的 `nwinners_full` 爬虫来交付项目，以拒绝没有性别的诺贝尔奖得主（这样我们就可以省略授予组织而非个人的奖项）。首先，我们在项目的 `pipelines.py` 模块中添加一个 `DropNonPersons` 管道：

```python
# nobel_winners/nobel_winners/pipelines.py

# 在此处定义您的项目管道
#
# 不要忘记将您的管道添加到 ITEM_PIPELINES 设置中
# 参见：http://doc.scrapy.org/en/latest/topics/item-pipeline.html

from scrapy.exceptions import DropItem


class DropNonPersons(object):
    """移除非个人获奖者"""

    def process_item(self, item, spider):
        if not item['gender']: ❶
            raise DropItem("No gender for %s"%item['name'])
        return item ❷
```

❶ 如果我们抓取的项目在 Wikidata 中未能找到 `gender` 属性，它可能是一个组织，比如红十字会。我们的可视化专注于个人获奖者，因此这里我们使用 `DropItem` 从输出流中移除该项目。
❷ 我们需要将该项目返回给后续管道或由 Scrapy 保存。

如 `pipelines.py` 文件头所述，为了将此管道添加到我们项目的爬虫中，我们需要在 `settings.py` 模块中注册它，将其添加到管道字典中并将其设置为激活状态 (1)：

```python
# nobel_winners/nobel_winners/settings.py

BOT_NAME = 'nobel_winners'
SPIDER_MODULES = ['nobel_winners.spiders']
NEWSPIDER_MODULE = 'nobel_winners.spiders'

HTTPCACHE_ENABLED = True
ITEM_PIPELINES = {'nobel_winners.pipelines.DropNonPersons':300}
```

现在我们已经掌握了管道的基本工作流程，让我们在项目中添加一个实用的管道。

## 使用管道抓取文本和图像

我们现在想要抓取获奖者的传记和照片（参见图 6-1），如果有的话。我们可以使用与上一个爬虫相同的方法来抓取传记文本，但照片最好通过图像管道来处理。

我们可以轻松编写自己的管道来获取抓取的图像 URL，从维基百科请求它，并保存到磁盘，但要正确地做到这一点需要一点细心。例如，我们希望避免重新下载最近下载过或尚未更改的图像。能够灵活指定图像存储位置是一项有用的功能。最好还能选择将图像转换为通用格式（例如，JPG 或 PNG）或生成缩略图。幸运的是，Scrapy 提供了一个 `ImagesPipeline` 对象，它具备所有这些功能以及更多。这是其[媒体管道](media-pipelines)之一，还包括一个用于处理通用文件的 `FilesPipeline`。

我们可以将图像和传记文本的抓取添加到我们现有的 `nwinners_full` 爬虫中，但那样开始变得有点庞大，并且将这些特性数据与更正式的类别分开是有意义的。因此，我们将创建一个名为 `nwinners_minibio` 的新爬虫，它将重用先前爬虫 `parse` 方法的部分内容，以便遍历诺贝尔奖得主。

像往常一样，创建一个 Scrapy 爬虫时，我们的首要任务是获取抓取目标的 xpath——在本例中，是获奖者传记文本的第一部分和他们的照片（如果有的话）。为此，我们启动 Chrome Elements 并探索传记页面的 HTML 源代码，寻找图 6-8 所示的目标。

![](img/7a5d604429eaae7a8d5d0e870901869a_211_0.png)

图 6-8. 我们传记抓取的目标元素：传记的第一部分 (A) 由一个停止点 (B) 标记，以及获奖者的照片 (C)

### 示例 6-6. 抓取传记文本

```html
<div id="mw-content-text">
  <div class="mw-parser-output">
    ...
    <table class="infobox biography vcard">...</table>
    /* 目标段落： */
    <p>...</p>
    <p>...</p>
    <p>...</p>
    <div id="toc">...</div>
    ...
  </div>
</div>
```

使用 Chrome Elements 检查（参见示例 6-6）显示，传记文本（图 6-8 A）包含在具有类 `mw-parser-output` 的 div 的子段落中，该 div 是具有 ID `mw-content-text` 的 div 的子元素。这些段落夹在具有类 `infobox` 的表格和具有 ID `toc` 的目录 div 之间。我们可以使用 xpath 的 `following-sibling` 和 `preceding-sibling` 操作符来构建一个选择器，以捕获目标段落：

```python
ps = response.xpath(
  '//*[@id="mw-content-text"]/div/table/following-sibling::p'
  '[not(preceding-sibling::div[@id="toc"])]').extract()
```

① ID 为 `mw-content-text` 的 div 的子 div 中第一个表格之后的所有段落。



### 示例 6-7. 使用图像管道抓取图片

```python
import scrapy
from itemadapter import ItemAdapter
from scrapy.pipelines.images import ImagesPipeline
from scrapy.exceptions import DropItem

class NobelImagesPipeline(ImagesPipeline):

    def get_media_requests(self, item, info):  ❶
        for image_url in item['image_urls']:
            yield scrapy.Request(image_url)

    def item_completed(self, results, item, info):  ❷
        image_paths = [img['path'] for ok, img in results if ok]  ❸

        if not image_paths:
            raise DropItem("Item contains no images")
        adapter = ItemAdapter(item)  ❹
        adapter['bio_image'] = image_paths[0]

        return item
```

+   1. 这会获取我们的 `nwinners_minibio` 爬虫抓取到的所有图像 URL，并为它们的内容生成 HTTP 请求。
2. 在图像 URL 请求完成后，结果会传递给 `item_completed` 方法。
3. 这个 Python 列表推导式会过滤结果元组列表（形式为 `[(True, Image), (False, Image) ...]`），只保留成功的那些，并将它们的文件路径（相对于 `settings.py` 中 `IMAGES_STORE` 变量指定的目录）存储起来。
4. 我们使用了一个 Scrapy 项目适配器（item adapter），它为处理支持的项目类型提供了一个通用接口。

现在我们已经定义了爬虫和管道，我们只需要将管道添加到 `settings.py` 模块中，并将 `IMAGES_STORE` 变量设置为我们想要保存图像的目录：

```python
# nobel_winners/nobel_winners/settings.py

...

ITEM_PIPELINES = {'nobel_winners.pipelines\
                       '.NobelImagesPipeline': 300}
IMAGES_STORE = 'images'
```

让我们从项目的 `nobel_winners` 根目录运行我们的新爬虫，并检查其输出：

```
$ scrapy crawl nwinners_minibio -o mintbios.json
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
    'Society">FRS</a><sup id="cite_ref-frs_2-1" class="...>'
    'href="http://en.wikipedia.org/wiki/C%C3%A9sar_Mi'
    '(8 October 1927 - 24 March 2002) was an <a ...>'
    'href="http://en.wikipedia.org/wiki/Argentine" '

...}
```

爬虫正在正确抓取诺贝尔奖得主的简短传记，并使用其图像管道抓取他们的照片。图像存储在 `image_urls` 中并被成功处理，加载了存储在我们通过 `IMAGE_STORE` 指定的 `images` 目录中的 JPG 文件（相对路径：`full/a5f763b828006e704cb291411b8b643bfb1886c.jpg`）。文件名非常方便地使用了图像 URL 的 SHA1 哈希值，这使得图像管道可以检查现有图像，从而避免冗余请求。

快速列出我们的 `images` 目录，会看到一堆维基百科诺贝尔奖得主的图片，随时可以用于我们的 Web 可视化：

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

正如我们将在第 16 章看到的那样，我们将把这些图片放置在 Web 应用程序的 `*static*` 文件夹中，以便通过获奖者的 `bio_image` 字段进行访问。

有了我们的图像和传记文本，我们已经成功抓取了本章开头为自己设定的所有目标（参见示例 6-1 和图 6-1）。现在，在借助 pandas 清理这些不可避免会有些脏乱的数据之前，让我们先做一个快速总结。

### 为多个爬虫指定管道

在 `settings.py` 中启用的管道会应用于我们 Scrapy 项目中的所有爬虫。通常，如果你有多个爬虫，你希望能够按爬虫指定应用哪些管道。有多种方法可以实现这一点，但我见过最好的方法是使用爬虫的 `custom_settings` 类属性来设置 `ITEM_PIPELINES` 字典，而不是在 `settings.py` 中设置它。对于我们 `nwinners_minibio` 爬虫的情况，这意味着要像下面这样修改 `NWinnerSpiderBio` 类：

```python
class NWinnerSpiderBio(scrapy.Spider):
    name = 'nwinners_minibio'
    allowed_domains = ['en.wikipedia.org']
    start_urls = [
        "http://en.wikipedia.org/wiki"
        "List_of_Nobel_laureates_by_country"
    ]

    custom_settings = {
        'ITEM_PIPELINES':
        {'nobel_winners.pipelines.NobelImagesPipeline':1}
    }

    # ...
```



现在，NobelImagesPipeline 管道将仅在抓取诺贝尔奖得主传记时应用。

## 总结

在本章中，我们制作了两个 Scrapy 爬虫，它们能够抓取诺贝尔奖得主的简单统计数据集，以及一些传记文本（以及在有照片时添加照片，为统计数据增添一些色彩）。Scrapy 是一个强大的库，可以处理全功能爬虫所需的一切。尽管与使用 Beautiful Soup 进行一些黑客攻击相比，该工作流需要更多的实现精力，但 Scrapy 功能更加强大，并且随着您爬取雄心的增加而大放异彩。所有 Scrapy 爬虫都遵循此处演示的标准流程，并且在编写几个爬虫之后，该工作流应成为例行公事。

我希望本章传达了网络爬取相当 hacky（即利用技巧）和迭代的特性，以及从网上常见的、看似毫无希望的庞杂数据中生成相对干净的数据时所能获得的那种安静的满足感。事实是，现在以及可预见的未来，绝大多数有趣的数据（数据可视化艺术与科学的燃料）都以一种无法用于本书重点介绍的基于 Web 的可视化的形式被“困住”。从这个意义上说，网络爬取是一项解放性的事业。

我们爬取的数据，其中大部分经过人工编辑，肯定会有一些错误——从格式错误的日期到分类异常再到缺失字段。使这些数据变得可用是接下来的 pandas 相关章节的重点。但首先，我们需要对 pandas 及其构建块 NumPy 进行一些介绍。

# 第三部分

# 使用 pandas 清理和探索数据

在本书的这部分中，即我们工具链的第二阶段（参见图 III-1），我们将使用在第 6 章中用 Scrapy 爬取的诺贝尔奖数据集，首先对其进行清理，然后探索其中有趣的亮点。我们将使用的主要工具是大型 Python 库 Matplotlib 和 pandas。

> 本书的第二版使用了与第一版相同的诺贝尔奖数据集。我们认为，将可用时间用于编写新内容和更新所有库，而不是更改探索和分析，是更好的选择。数据可视化通常涉及使用较旧的数据集，而少数额外的诺贝尔奖得主完全不会改变材料的实质内容。

pandas 将在接下来的几章中介绍，连同其构建块 NumPy。在第 9 章中，我们将使用 pandas 清理诺贝尔奖数据集。然后在第 11 章中，结合 Python 的绘图库 Matplotlib，我们将用它来探索数据。

在第四部分中，我们将看到如何使用 Python 的 Flask Web 服务器，将新清理的诺贝尔奖数据集交付到浏览器。

![](img/7a5d604429eaae7a8d5d0e870901869a_219_0.png)

图 III-1. 我们的数据可视化工具链：清理和探索数据

![](img/7a5d604429eaae7a8d5d0e870901869a_219_1.png)

您可以在[本书的 GitHub 仓库](https://github.com/example)中找到本部分的代码。

# 第 7 章

# NumPy 简介

本章旨在向不熟悉的人介绍 NumPy（数值 Python 库）。NumPy 是 pandas 的关键构建块，而 pandas 是我们在接下来的章节中用于清理和探索最近爬取的诺贝尔奖数据集的强力数据分析库（参见第 6 章）。要充分利用 pandas，对 NumPy 的核心元素和原理的基本理解很重要。因此，本章的重点是为接下来介绍 pandas 打下基础。

NumPy 是一个 Python 模块，允许访问非常快速的、多维数组操作，这些操作由用 C 和 Fortran 编写的底层库实现。Python 在处理大量数据时的原生性能相对较慢，但 NumPy 允许您一次性对大数组执行并行操作，使其速度非常快。鉴于 NumPy 是大多数重量级 Python 数据处理库（包括 pandas）的主要构建块，很难反驳其作为 Python 数据处理世界关键支柱的地位。

除了 pandas，NumPy 巨大的生态系统还包括 SciPy（科学 Python），它为 NumPy 补充了硬核科学和工程模块；scikit-learn，它添加了许多现代机器学习算法，涵盖分类和特征提取等领域；以及许多其他使用 NumPy 多维数组作为其主要数据对象的专门库。从这个意义上说，基本掌握 NumPy 可以极大地扩展您在 Python 数据处理领域的范围。

> 1 Python 的脚本化易用性是以牺牲原始速度为代价的。通过封装快速、低级的库，NumPy 等项目旨在实现简单、无冗余的编程和惊人的性能。

理解 NumPy 的关键在于其数组。如果您了解这些数组的工作原理以及如何操作它们，那么许多其他东西就应该能轻松理解。² 接下来的几节将涵盖基本的数组操作，并给出一些 NumPy 实际应用的例子，为第 8 章介绍 pandas 数据集做铺垫。

## NumPy 数组

NumPy 中的一切都围绕其同质³、多维的 `ndarray` 对象构建。对这些数组的操作是使用非常快速的编译库执行的，这使得 NumPy 能够大幅超越原生 Python。除了其他功能外，您可以对这些数组执行标准算术运算，就像处理 Python 的 `int` 或 `float` 一样。⁴ 在下面的代码中，将整个数组加到自身，就像加两个整数一样简单快捷：

```python
import numpy as np ❶

a = np.array([1, 2, 3]) ❷
a + a
# output array([2, 4, 6]))
```

+   ❶ 使用 NumPy 库的标准方式，并且远优于 `"from numpy import *"`。⁵
❷ 自动将数字列表转换为数组。

在底层，NumPy 可以利用现代 CPU 提供的大规模并行计算能力，例如，可以在可接受的时间内处理大型矩阵（2D 数组）。

NumPy ndarray 的关键属性是其维度数 (`ndim`)、形状 (`shape`) 和数值类型 (`dtype`)。相同的数字数组可以就地重塑，这有时涉及更改数组的维度数。让我们用一个包含八个元素的小数组来演示一些重塑操作。我们将使用一个 `print_array_details` 方法来输出关键的数组属性：

```python
def print_array_details(a):
    print('Dimensions: %d, shape: %s, dtype: %s'\
          %(a.ndim, a.shape, a.dtype))
```

² NumPy 用于实现一些非常高级的数学运算，因此不要期望理解您在网上看到的所有内容——只需理解其构建块即可。
³ 这意味着 NumPy 处理相同数据类型 (dtype) 的数组，而不是例如可以包含字符串、数字、日期等的 Python 列表。
⁴ 这假设数组满足形状和类型约束。
⁵ 使用 * 将所有模块变量导入您的命名空间几乎总是一个坏主意。

首先，我们将创建一个一维数组。如打印的详细信息所示，默认情况下，它具有 64 位整数的数值类型 (int64)：

```
In [1]: a = np.array([1, 2, 3, 4, 5, 6, 7, 8])
```

```
In [2]: a
Out[2]: array([1, 2, 3, 4, 5, 6, 7, 8])
```

```
In [3]: print_array_details(a)
Dimensions: 1, shape: (8,), dtype: int64
```

使用 reshape 方法，我们可以更改 a 的形状和维度数。让我们将 a 重塑为一个由两个四元素数组组成的二维数组：

```
In [4]: a = a.reshape([2, 4])
In [5]: a
Out[5]:
array([[1, 2, 3, 4],
       [5, 6, 7, 8]])
```

```
In [6]: print_array_details(a)
Dimensions: 2, shape: (2, 4), dtype: int64
```

一个八元素数组也可以重塑为一个三维数组：

```
In [7]: a = a.reshape([2, 2, 2])
```

```
In [8]: a
Out[8]:
array([[[1, 2],
        [3, 4]],

       [[5, 6],
        [7, 8]]])
```

```
In [9]: print_array_details(a)
Dimensions: 3, shape: (2, 2, 2), dtype: int64
```

形状和数值类型可以在创建数组时指定，也可以在之后指定。更改数组数值类型最简单的方法是使用 astype 方法，根据新类型创建一个调整大小的副本：6

```
In [0]: x = np.array([[1, 2, 3], [4, 5, 6]], np.int32)
In [1]: x.shape
Out[1]: (2, 3)
In [2]: x.shape = (6,)
In [3]: x
Out[3]: array([1, 2, 3, 4, 5, 6], dtype=int32)
In [4]: x = x.astype('int64')
```

> 6 一种更节省内存和性能更高的方法涉及操作数组的视图 (view)，但这确实涉及一些额外的步骤。有关示例和优缺点的讨论，请参阅这篇 Stack Overflow 文章。



[5]：x.dtype
[5]：dtype('int64')

数组会将嵌套的数字列表转换为适当形状的多维形式。

### 创建数组

除了使用数字列表创建数组外，NumPy 还提供了一些实用函数来创建特定形状的数组。`zeros` 和 `ones` 是最常用的函数，用于创建预填充的数组。这里有一些示例。请注意，这些方法的默认数据类型是 64 位浮点数（`float64`）：

```
In [32]: a = np.zeros([2,3])
In [33]: a
Out[33]:
array([[ 0.,  0.,  0.],
       [ 0.,  0.,  0.]])
```

```
In [34]: a.dtype
Out[34]: dtype('float64')
```

```
In [35]: np.ones([2, 3])
Out[35]:
array([[ 1.,  1.,  1.],
       [ 1.,  1.,  1.]])
```

更快的 `empty` 方法只分配内存块而不进行填充开销，将初始化工作留给你。这意味着你不知道也无法保证数组具有什么值，这与 `np.zeros` 不同，因此使用时需谨慎：

```
empty_array = np.empty((2,3)) # 创建一个未初始化的数组

empty_array
Out[3]:
array([[  6.93185732e-310,   2.52008024e-316,   4.71690401e-317],
       [  2.38085057e-316,   6.93185752e-310,   6.93185751e-310]])
```

另一个有用的实用函数是 `random`，它位于 NumPy 的 `random` 模块中，并附带一些有用的同类函数。这会创建一个特定形状的随机数组：

```
>>> np.random.random((2,3))
>>> Out:
array([[ 0.97519667,  0.94934859,  0.98379541],
       [ 0.10407003,  0.35752882,  0.62971186]])
```

一个 2×3 的随机数数组，范围在 0 <= x < 1 内。

方便的 `linspace` 在设定的区间内创建指定数量的等间距样本。`arange` 类似，但使用步长参数：

```
np.linspace(2, 10, 5) # 在 2-10 范围内生成 5 个数
Out: array([2., 4., 6., 8., 10.])
```

```
np.arange(2, 10, 2) # 从 2 到 10（不包括），步长为 2。
Out: array([2, 4, 6, 8])
```

请注意，与 `arange` 不同，`linspace` 包含上界值，并且数组的数据类型是默认的 `float64`。

### 数组索引和切片

一维数组的索引和切片与 Python 列表非常相似：

```
a = np.array([1, 2, 3, 4, 5, 6])
a[2] # 输出：3
a[3:5] # 输出：array([4, 5])
# 将 0-4 之间每隔一个元素设置为 0
a[:4:2] = 0 # 输出：array([0, 2, 0, 4, 5, 6])
a[::-1] # 输出：array([6, 5, 4, 0, 2, 0])，反转
```

多维数组的索引类似于一维形式。每个维度有自己的索引/切片操作，这些操作在逗号分隔的元组中指定。图 7-1 展示了其工作原理。

![图 7-1](img/7a5d604429eaae7a8d5d0e870901869a_224_0.png)

请注意，如果选择元组中的对象数量少于维度数，则假定其余维度被完全选中（`:`）。省略号（`...`）也可用作完全选择所有索引的简写，扩展为所需数量的 `:` 对象。我们将使用一个三维数组来演示：

```
a = np.arange(8)
a.shape = (2, 2, 2)
```

> 7 有一个简写的点号表示法（例如 `[..1:3]`）用于选择所有索引。

```
a
Out:
array([[[0, 1],
        [2, 3]],
       [[4, 5],
        [6, 7]]])
```

NumPy 有一个方便的 `array_equal` 方法，用于比较数组的形状和元素。我们可以用它来展示以下数组选择的等价性，即取轴 0 的第二个子数组：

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
# 取子数组的第一个元素
# array([[0, 2], [4, 6]])
np.array_equal(a[...,0], a[:,:,0])
Out: True
```

## 一些基本操作

NumPy 数组真正酷的一点是，你可以像处理普通数值变量一样执行基本（以及不那么基本）的数学运算。图 7-2 展示了在二维数组上使用一些重载的算术运算符。简单的数学运算应用于数组的所有成员。请注意，当数组除以浮点值（2.0）时，结果会自动转换为浮点类型（`float64`）。能够像处理单个数字一样轻松地操作数组是 NumPy 的巨大优势，也是其强大表达能力的重要组成部分。

```
a=np.arange([1, 2, 3, 4, 5, 6])
a=a.reshape([2, 3])

      a + 2       a - 2      a / 2.0
|1, 2, 3| |2, 4, 6| |-1, 0, 1| |0.5, 1., 1.5|
|4, 5,6| |8, 8, 20|  |2, 3, 4|  |2., 2.5, 3.|
                                dtype= float64
```

*图 7-2。在二维 NumPy 数组上的一些基本数学运算*

布尔运算符的工作方式与算术运算符类似。正如我们将在下一章中看到的，这是在 pandas 中常用的创建布尔掩码的一种非常有用的方法。这里有一个小例子：

```
a = np.array([45, 65, 76, 32, 99, 22])
a < 50
Out[69]: array([ True, False, False,  True, False,  True]
         , dtype=bool)
```

数组还有许多有用的方法，其中一部分在 [示例 7-1](#Example-7-1) 中进行了演示。你可以在 [NumPy 官方文档](https://numpy.org/doc/) 中获得全面的概览。

#### 示例 7-1。一些数组方法

```
a = np.arange(8).reshape((2,4))
# array([[0, 1, 2, 3],
# [4, 5, 6, 7]])
a.min(axis=1)
# array([0, 4])
a.sum(axis=0)
# array([4, 6, 8, 10])
a.mean(axis=1) ❶
# array([ 1.5,  5.5 ])
a.std(axis=1) ❷
# array([ 1.11803399,  1.11803399])
```

❶ 沿第二轴（列）的平均值。

❷ [0, 1, 2, 3] 的标准差，……

还有大量的内置数组函数。[示例 7-2](#Example-7-2) 展示了其中的一些，你可以在 [NumPy 官方网站](https://numpy.org/doc/) 找到 NumPy 内置数学例程的完整列表。

#### 示例 7-2。一些 NumPy 数组数学函数

```
# 三角函数
pi = np.pi
a = np.array([pi, pi/2, pi/4, pi/6])

np.degrees(a) # 弧度转角度
# 输出：array([ 180.,  90.,  45.,  30.,])

sin_a = np.sin(a)
# 输出：array([  1.22464680e-16,   1.00000000e+00, ❶
# 7.07106781e-01,   5.00000000e-01])
# 四舍五入
np.round(sin_a, 7) # 四舍五入到 7 位小数
# 输出：array([ 0.,  1.,  0.7071068,  0.5 ])
```

```
# 求和、求积、求差
a = np.arange(8).reshape((2,4))
# array([[0, 1, 2, 3],
# [4, 5, 6, 7]])

np.cumsum(a, axis=1) # 沿第二轴的累积和
# array([[ 0,  1,  3,  6],
# [ 4,  9, 15, 22]])

np.cumsum(a) # 没有 axis 参数时，数组会被展平
# array([ 0,  1,  3,  6, 10, 15, 21, 28])
```

请注意 `sin(pi)` 的浮点舍入误差。

### 创建数组函数

无论你使用 pandas 还是众多 Python 数据处理库（如 SciPy、scikit-learn 或 PyTorch）中的某一个，所使用的核心数据结构很可能就是 NumPy 数组。因此，能够编写小型数组处理函数是你的数据处理工具包和数据可视化工具链的一个极好补充。通常，快速的网络搜索就能找到社区解决方案，但编写自己的函数不仅能带来很大的满足感，也是学习的好方法。让我们看看如何利用 NumPy 数组来计算移动平均线。移动平均线是基于过去 *n* 个值（*n* 是可变的）的移动窗口计算的一系列平均值，也称为移动平均或滚动平均。

### 计算移动平均线

示例 7-3 展示了在一维 NumPy 数组上计算移动平均线所需的几行代码。[^8] 如你所见，代码简洁明了，但在这几行代码中发生了不少事情。我们来分解一下。

示例 7-3。使用 NumPy 计算移动平均线

```
def moving_average(a, n=3) :
    ret = np.cumsum(a, dtype=float)
    ret[n:] = ret[n:] - ret[:-n]
    return ret[n - 1:] / n
```

该函数接收一个数组 *a* 和一个数字 *n*，指定移动窗口的大小。

> 8 NumPy 有一个 `convolve` 方法，这是计算简单移动平均线最简单的方法，但启发性较差。此外，pandas 也提供了许多专门用于此目的的方法。



我们首先使用NumPy的内置方法计算数组的累积和：

```python
a = np.arange(6)
# array([0, 1, 2, 3, 4, 5])
csum = np.cumsum(a)
csum
# Out: array([0, 1, 3, 6, 10, 15])
```

从累积和数组的第$n$个索引开始，我们对于所有$i$，减去第$(i-n)$个值，这意味着$i$现在包含了$a$中最近$n$个值的和（包括自身）。以下是一个窗口大小为三的示例：

```python
# a = array([0, 1, 2, 3, 4, 5])
# csum = array([0, 1, 3, 6, 10, 15])
csum[3:] = csum[3:] - csum[:-3]
# csum = array([0, 1, 3, 6, 9, 12])
```

将数组`a`与最终数组`csum`比较，索引5现在是窗口[3, 4, 5]的和。

因为移动平均值仅从索引($n-1$)开始才有意义，所以只需返回这些值，并除以窗口大小$n$即可得到平均值。

`moving_average`函数需要一点时间才能理解，但它是NumPy数组和数组切片所能达到的简洁性和表达力的一个好例子。你当然可以用纯Python编写这个函数，但它可能会复杂得多，而且关键的是，对于规模较大的数组，速度会慢得多。

让这个函数发挥作用：

```python
a = np.arange(10)
moving_average(a, 4)
# Out[98]: array([ 1.5, 2.5, 3.5, 4.5, 5.5, 6.5, 7.5])
```

## 总结

本章介绍了NumPy的基础，聚焦于其构建模块——NumPy数组或`ndarray`。熟练掌握NumPy是任何从事数据工作的Python开发人员的核心技能。它支撑了Python大部分硬核的数据处理栈，因此，仅凭这一点，你就应该熟练掌握其数组操作。

熟练掌握NumPy将使pandas的工作变得更加轻松，并将丰富的NumPy科学计算、工程、机器学习和统计算法生态系统引入你的pandas工作流程。尽管pandas将其NumPy数组隐藏在其DataFrame和Series等数据容器之后，这些容器专为处理异构数据而设计，但在大多数情况下，它们的行为与NumPy数组相似，并且在被要求时通常会做正确的事情。了解`ndarray`是其核心也有助于你为pandas构建问题——最终，所请求的数据操作必须与NumPy良好协作。现在我们已经掌握了其构建模块，让我们看看pandas如何将同质的NumPy数组扩展到异构数据的领域，这是数据可视化工作的主要场所。

# 第8章：pandas简介

pandas是我们数据可视化工具链中的关键元素，因为我们将使用它来清理和探索我们最近抓取的数据集（见第6章）。上一章介绍了NumPy，这是pandas基础的Python数组处理库。在继续应用pandas之前，本章将介绍其关键概念，并展示它如何与现有的数据文件和数据库表交互。你后续的pandas学习将在接下来的几章中通过实践进行。

## 为什么pandas是为数据可视化量身定制的

看看任何数据可视化，无论是基于网络还是印刷品，很可能可视化的数据曾以行列表形式存储在Excel等电子表格、CSV文件或HDF5中。当然，有些可视化（如网络图）并不最适合行列表数据，但它们只占少数。pandas为其核心数据类型DataFrame量身定制了操作行列表数据表的功能，最好将其视为一个非常快速的、可编程的电子表格。

## 为什么开发pandas

pandas由Wes McKinney于2008年首次发布，旨在解决一个特定的问题——即虽然Python非常适合数据处理，但在数据分析和建模方面较弱，尤其是与R这样的巨头相比。

pandas设计用于处理行列表电子表格中的异构[^1]数据，但巧妙地利用了数学家、物理学家、计算机图形学等领域使用的NumPy同质数值数组的速度。结合Jupyter notebook和Matplotlib绘图库（以及seaborn等辅助库），pandas代表了一流的交互式数据分析工具。由于它是NumPy生态系统的一部分，其数据建模很容易通过SciPy、statsmodels和scikit-learn等库得到增强。

[^1]: 典型电子表格中的列通常具有不同的数据类型（dtypes），如浮点数、日期时间、整数等。

## 数据分类与测量

我将在下一节介绍pandas的核心概念，重点关注DataFrame以及如何通过常用的数据存储（CSV文件和SQL数据库）将数据导入和导出。但首先让我们稍作岔开，思考一下pandas旨在处理的异构数据集到底是什么意思，以及它们如何成为数据可视化工作者的支柱。

很可能一个可视化，也许是用来说明文章或现代网络仪表板的柱状图或折线图，呈现的是现实世界中测量结果、商品价格随时间的变化、一年内降雨量的变化、按种族划分的投票意向等等。这些测量可以大致分为两组：数值型和分类型。数值可以分为区间尺度和比率尺度，分类型又可以分为名义测量和有序测量。这为数据可视化工作者提供了四种广泛可用的观测类别。

让我们以一组推文为例来阐述这些测量类别。每条推文都有各种数据字段：

```json
{
    "text": "#Python and #JavaScript sitting in a tree...", ❶
    "id": 2103303030333004303, ❶
    "favorited": true, ❷
    "filter_level": "medium", ❸
    "created_at": "Wed Mar 23 14:07:43 +0000 2015", ❹
    "retweet_count": 23, ❺
    "coordinates": [-97.5, 45.3] ❻
    ...
}
```

- ❶ `text`和`id`字段是唯一标识符。前者可能包含分类信息（例如，包含#Python标签的推文类别），后者可能用于创建类别（例如，转发此推文的所有用户集合），但它们本身不是可直接可视化的字段。
- ❷ `favorited`是布尔型，分类信息，将推文分为两组。这可以算作一个*名义*类别，因为它可以计数但无法排序。
- ❸ `filter_level`也是分类信息，但它是有序的。过滤级别存在顺序：低→中→高。
- ❹ `created_at`字段是一个时间戳，是区间尺度上的数值。我们可能希望按此尺度对推文排序，pandas可以自动完成，然后可能按更宽的区间分箱，比如按天或按周。同样，pandas使这变得轻而易举。
- ❺ `retweet_count`同样是数值尺度，但它是比率尺度。比率尺度与区间尺度相反，具有有意义的零值概念——在这种情况下，意味着没有转发。另一方面，我们的`created_at`时间戳可以有一个任意的基准（例如，unix时间或公元0年），这在很大程度上类似于温度尺度，其中0摄氏度等于273.15开尔文。
- ❻ `coordinates`（如果可用）包含两个数值尺度：经度和纬度。但两者都是区间尺度，因为谈论度数的比率没有太大意义。

所以，我们这条小小推文的字段子集就包含了涵盖所有普遍接受的测量划分的异构信息。虽然NumPy数组通常用于同质的数值计算，但pandas旨在处理分类数据、时间序列以及反映现实世界数据异质性的项目。这使其非常适合数据可视化。

现在我们知道pandas设计要处理的数据类型了，让我们看看它使用的数据结构。

## DataFrame

pandas会话的第一步通常是将一些数据加载到DataFrame中。我们将在后面的部分介绍各种实现方式。现在，让我们从文件中读取我们的*nobel_winners.json* JSON数据。`read_json`从指定的JSON文件解析并返回一个DataFrame。按照约定，DataFrame变量以`df`开头：

```python
import pandas as pd

df = pd.read_json('data/nobel_winners.json')
```

拿到我们的DataFrame后，让我们检查它的内容。获取DataFrame行列结构的一种快捷方法是使用其`head`方法显示（默认情况下）前五项。图8-1展示了来自Jupyter notebook的输出，其中突出了DataFrame的关键元素。



# 索引

DataFrame 的列由 `columns` 属性索引，这是一个 pandas 索引实例。让我们选择图 8-1 中的列：

```python
In [0]: df.columns
Out[0]: Index(['born_in', 'category', ... ], dtype='object')
```

最初，pandas 行具有单一的数字索引（pandas 在必要时可以处理多个索引），可通过 `index` 属性访问。默认情况下，这是一个节省内存的 `RangeIndex`：

```python
In [1]: df.index
Out[1]: RangeIndex(start=0, stop=1052, step=1)
```

除了整数，行索引也可以是字符串、`DatetimeIndices`（用于基于时间的数据）、`PeriodIndices` 等等。通常，为了方便选择，DataFrame 的某一列会通过 `set_index` 方法设置为索引。在以下代码中，我们首先使用 `set_index` 方法将诺贝尔 DataFrame 的索引设置为 `name` 列，然后使用 `loc` 方法通过索引标签（此处为 `name`）选择一行：

```python
In [2] df = df.set_index('name') ❶
In [3] df.loc['Albert Einstein'] ❷
Out[3]:
                 born_in category       country date_of_birth date_of_death  \
name                                                                           
Albert Einstein   Physics  Switzerland    1879-03-14    1955-04-18   
Albert Einstein   Physics       Germany    1879-03-14    1955-04-18   
[...]

df = df.reset_index() ❸
```

- ❶ 将索引设置为 `name` 列。
- ❷ 现在你可以通过 `name` 标签选择一行。
- ❸ 将索引恢复到原始的基于整数的状态。

### 行与列

DataFrame 的行和列存储为 `pandas Series`，这是 NumPy 数组的异构对应物。本质上，它是一个带标签的一维数组，可以包含从整数、字符串、浮点数到 Python 对象和列表的任何数据类型。

有两种方法可以从 DataFrame 中选择一行。我们已经见过按标签选择的 `loc` 方法。还有一个按位置选择的 `iloc` 方法。因此，要选择**图 8-1** 中的行，我们获取第二行：

```python
In [4] df.iloc[2]
Out[4]:
name              Vladimir Prelog *
born_in       Bosnia and Herzegovina
category                     Chemistry
country
date_of_birth         July 23, 1906
...
year                       1975
Name: 2, dtype: object
```

你可以使用点表示法²或通过关键字字符串进行常规数组访问来获取 DataFrame 的一列。这将返回一个 `pandas Series`，其中包含所有列字段，并保留其 DataFrame 索引：

```python
In [9] gender_col = df.gender # 或 df['gender']
In [10] type(gender_col)
Out[10] pandas.core.series.Series
In [11] gender_col.head() # 获取 Series 的前五项
Out[11]:
0    male #索引, 对象
1    male
2    male
3    None
4    male
Name: gender, dtype: object
```

² 仅当列名是不带空格的字符串时有效。

### 选择分组

我们可以通过多种方式选择 DataFrame 的分组（或行子集）。通常我们希望选择某一特定列值的所有行（例如，所有 `category` 为 Physics 的行）。一种方法是使用 DataFrame 的 `groupby` 方法对一列（或列列表）进行分组，然后使用 `get_group` 方法选择所需的组。让我们使用这两个方法来选择所有诺贝尔物理学奖获得者：

```python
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
                 name born_in category    country      date_of_birth  \
13    François Englert        Physics   Belgium     6 November 1932   
19          Niels Bohr        Physics   Denmark     7 October 1885   
23  Ben Roy Mottelson        Physics   Denmark       July 9, 1926   
24          Aage Bohr        Physics   Denmark     19 June 1922   
47       Alfred Kastler        Physics    France        3 May 1902   
...
```

选择行子集的另一种方法是使用布尔掩码来创建一个新的 DataFrame。你可以对 DataFrame 的所有行应用布尔运算符，其方式与对 NumPy 数组的所有成员应用布尔运算符非常相似：

```python
In [16] df.category == 'Physics'
Out[16]:
0      False
1      False
...
1047    True
...
```

生成的布尔掩码然后可以应用于原始 DataFrame 以选择其行的子集：

```python
In [17]: df[df.category == 'Physics']
Out[17]:
                  name     born_in category      country  \
13     François Englert         Physics    Belgium   
19           Niels Bohr         Physics    Denmark   
23   Ben Roy Mottelson         Physics    Denmark   
24           Aage Bohr         Physics    Denmark   
...
1047      Brian P. Schmidt         Physics  Australia   ...
```

我们将在接下来的章节中介绍更多数据选择的示例。现在，让我们看看如何从现有数据创建 DataFrame 以及如何保存 DataFrame 操作的结果。

## 创建和保存 DataFrame

创建 DataFrame 最简单的方法是使用 Python 字典。这也是你不会经常使用的方法，因为你很可能会从文件或数据库中访问数据。尽管如此，它有其用武之地。

默认情况下，我们单独指定列，在以下示例中创建了三行，包含 `name` 和 `category` 列：

```python
df = pd.DataFrame({
    'name': ['Albert Einstein', 'Marie Curie',\
             'William Faulkner'],
    'category': ['Physics', 'Chemistry', 'Literature']
})
```

我们可以使用 `from_dict` 方法来允许我们使用基于记录的首选对象数组。`from_dict` 有一个 `orient` 参数，允许我们指定类记录数据，但 pandas 足够智能，可以推断出数据形式：

```python
df = pd.DataFrame.from_dict([
    {'name': 'Albert Einstein', 'category': 'Physics'},
    {'name': 'Marie Curie', 'category': 'Chemistry'},
    {'name': 'William Faulkner', 'category': 'Literature'}
])
```

> 这里我们传入一个对象数组，每个对象对应 DataFrame 中的一行。

刚刚显示的方法产生一个相同的 DataFrame：

```python
df.head()
Out:
                  name     category
0  Albert Einstein      Physics
1       Marie Curie     Chemistry
2  William Faulkner    Literature
```

如前所述，你可能不会直接从 Python 容器创建 DataFrame。相反，你可能会使用 pandas 的数据读取方法之一。

pandas 有一系列令人印象深刻的 `read_[format]`/`to_[format]` 方法，涵盖了大多数可想象的数据加载用例，从 CSV 到二进制 HDF5 再到 SQL 数据库。我们将介绍与数据可视化工作最相关的子集。完整列表请参见 [pandas 文档](https://pandas.pydata.org/pandas-docs/stable/user_guide/io.html)。

请注意，默认情况下 pandas 会尝试合理地转换加载的数据。`read` 方法的 `convert_axes`（尝试将轴转换为适当的 dtypes）、`dtype`（猜测数据类型）和 `convert_dates` 参数默认都为 `True`。有关可用选项的示例，请参见 [pandas 文档](https://pandas.pydata.org/pandas-docs/stable/user_guide/io.html)，这里以将 JSON 文件读入 DataFrame 为例。

### JSON

从首选的 JSON 格式加载数据在 pandas 中非常简单：

```python
df = pd.read_json('file.json')
```

JSON 文件可以有多种形式，由可选的 `orient` 参数指定，该参数是 [split, records, index, columns, values] 之一。记录数组（我们的标准形式）将被自动检测：

```json
[{"name":"Albert Einstein", "category":"Physics", ...},
{"name":"Marie Curie", "category":"Chemistry", ... } ... ]
```

JSON 对象的默认形式是 columns，格式如下：

```json
{"name":{"0":"Albert Einstein","1":"Marie Curie" ... },
"category":{"1":"Physics","2":"Chemistry" ... }}
```

如前所述，对于基于 Web 的可视化工作，特别是 D3，基于记录的 JSON 数组是将行-列数据传递到浏览器的最常见方式。

> 请注意，你需要有效的 JSON 文件才能与 pandas 配合使用，因为 `read_json` 方法和 Python JSON 解析器通常相当严格，且异常信息可能不如预期那样详细。³ 一个常见的 JSON 错误是未能将键用双引号括起来，或在应使用双引号的地方使用了单引号。对于来自单引号和双引号字符串基本上可以互换的语言的人来说，后者尤为常见，这也是为什么你永远不应该自己构建 JSON 文档的原因之一——始终使用官方或信誉良好的库。

有多种方法可以将 DataFrame 存储为 JSON，但最适合任何数据可视化工作的格式是记录数组。这是 D3 最常见的数据形式，也是我推荐从 pandas 输出的格式。⁴ 将 DataFrame 以记录形式写入 JSON 只需在 `to_json` 方法中指定 `orient` 字段即可：

```python
df = pd.read_json('data.json')
# ... 执行数据清理操作
```

³ 如果你遇到问题，可以尝试在 JSONLint 的验证器中测试数据子集以获得更好的反馈。

⁴ D3 还接受许多其他数据格式，例如分层（树类型）数据或节点与链接图格式。这是一个用 JSON 指定的树层次结构示例。



### CSV文件

正如pandas的数据表格理念所体现的，其处理CSV文件的能力足够精妙，几乎能应对所有可想象的数据。绝大多数常规CSV文件无需设置参数即可直接加载：

```python
# data.csv:
# name,category
# "Albert Einstein",Physics
# "Marie Curie",Chemistry

df = pd.read_csv('data.csv')
df
```

输出：
```
              name  category
0  Albert Einstein  Physics
1      Marie Curie  Chemistry
```

虽然你可能认为所有CSV文件都以逗号分隔，但经常会遇到后缀名为CSV但使用不同分隔符的文件，例如分号或管道符（|）。这些文件对于包含空格或特殊字符的字符串，可能采用特殊的引号规则。这种情况下，我们可以在读取请求中指定任何非标准元素。我们将使用Python便捷的StringIO模块来模拟从文件读取：

```python
from io import StringIO

data = """ "Albert Einstein"| Physics
"Marie Curie"| Chemistry"""

df = pd.read_csv(StringIO(data),
                  sep='|',  # 1. 字段以管道符分隔，而非默认的逗号。
                  names=['name', 'category'],  # 2. 这里我们提供了缺失的列标题。
                  skipinitialspace=True, quotechar='"')

df
```

输出：
```
              name  category
0  Albert Einstein  Physics
1      Marie Curie  Chemistry
```

在保存CSV文件时，我们同样拥有灵活的设置空间，此处将编码设置为Unicode utf-8：

```python
df.to_csv('data.csv', encoding='utf-8')
```

关于CSV选项的完整介绍，请参阅[pandas文档](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html)。

### Excel文件

pandas使用Python的`xlrd`模块读取Excel 2003 (.xls)文件，使用`openpyxl`模块读取Excel 2007+ (.xlsx)文件。后者是一个可选依赖项，需要单独安装：

```bash
$ pip install openpyxl
```

Excel文档包含多个命名工作表，每个工作表都可以加载为DataFrame。有两种方式将工作表数据读入DataFrame。第一种是创建并解析`ExcelFile`对象：

```python
dfs = {}
xls = pd.ExcelFile('data/nobel_winners.xlsx') # 加载Excel文件
dfs['WinnersSheet1'] = xls.parse('WinnersSheet1', na_values=['NA'])  # 1. 通过名称获取工作表并保存到字典。
dfs['WinnersSheet2'] = xls.parse('WinnersSheet2',
    index_col=1,  # 2. 指定用作DataFrame行标签的列（按位置）。
    na_values=['-'],  # 3. 需要识别为NaN的额外字符串列表。
    skiprows=3  # 4. 处理前要跳过的行数（例如，元数据）。
    )
```

或者，你可以使用`read_excel`方法，这是一种加载多个工作表的便捷方法：

```python
dfs = pd.read_excel('data/nobel_winners.xlsx', ['WinnersSheet1', 'WinnersSheet2'],
                   index_col=None, na_values=['NA'])
```

让我们使用得到的DataFrame检查第二个Excel工作表的内容：

```python
In: dfs['WinnersSheet2'].head()
```

输出：
```
   category           nationality  year              name     gender
0   Peace               American  1906   Theodore Roosevelt      male
1   Literature          South African  1991    Nadine Gordimer       female
2   Chemistry    Bosnia and Herzegovina  1975  Vladimir Prelog      male
```

不使用read_excel的唯一原因是你需要为读取每个Excel工作表设置不同的参数。

你可以使用第二个参数（sheetname）通过索引或名称指定工作表。sheetname可以是单个名称字符串或索引（从0开始），也可以是混合列表。默认情况下sheetname为0，返回第一个工作表。示例8-1展示了一些变体。将sheetname设置为None会返回一个以工作表名为键的DataFrame字典。

#### 示例8-1。加载Excel工作表

```python
# 返回第一个工作表
df = pd.read_excel('nobel_winners.xls')

# 返回指定名称的工作表
df = pd.read_excel('nobel_winners.xls', 'WinnersSheet3')

# 返回第一个工作表和名为'WinnersSheet3'的工作表
df = pd.read_excel('nobel_winners.xls', [0, 'WinnersSheet3'])

# 加载所有工作表到一个以名称为键的字典中
dfs = pd.read_excel('nobel_winners.xls', sheetname=None)
```

parse_cols参数允许你选择要解析的工作表列。将parse_cols设置为整数值会选择该序数之前的所有列。将parse_cols设置为整数列表则允许你选择特定列：

```python
# 解析到第五列
pd.read_excel('nobel_winners.xls', 'WinnersSheet1', parse_cols=4)

# 解析第二和第四列
pd.read_excel('nobel_winners.xls', 'WinnersSheet1', parse_cols=[1, 3])
```

有关read_excel的更多信息，请参阅pandas文档。

你可以使用to_excel方法将DataFrame保存到Excel文件的工作表中，在此示例中，分别指定Excel文件名为'nobel_winners'，工作表名为'WinnersSheet1'：

```python
df.to_excel('nobel_winners.xlsx', sheet_name='WinnersSheet1')
```

pandas文档中涵盖了与to_csv类似的多种选项。由于pandas的Panel和Excel文件可以存储多个DataFrame，因此有一个Panel的to_excel方法可以将所有DataFrame写入Excel文件。

如果你需要选择多个DataFrame写入共享的Excel文件，可以使用ExcelWriter对象：

```python
with pd.ExcelWriter('nobel_winners.xlsx') as writer:
    df1.to_excel(writer, sheet_name='WinnersSheet1')
    df2.to_excel(writer, sheet_name='WinnersSheet2')
```

### SQL

pandas通常使用Python的SQLAlchemy模块进行数据库抽象。如果使用SQLAlchemy，你还需要对应数据库的驱动库。

加载数据库表或SQL查询结果最简单的方法是使用read_sql方法。让我们使用我们偏好的SQLite数据库，并将其winners表读入DataFrame：

```python
import sqlalchemy

engine = sqlalchemy.create_engine(
    'sqlite:///data/nobel_winners.db')
df = pd.read_sql('winners', engine)
df
```

输出：
```
   index  category  country  date_of_birth
0      4    Peace  Belgium     1829-07-26
...                                          name            place_of_birth
0  Auguste Beernaert  Ostend , Netherlands ( now Belgium )
...
```

# 1. 这里，我们使用一个现有的SQLite（基于文件）数据库。SQLAlchemy可以为所有常用数据库创建引擎，例如mysql://USER:PASSWORD@localhost/db。

# 2. 将'nobel_winners' SQL表的内容读入DataFrame。read_sql是read_sql_table和read_sql_query方法的便捷封装，会根据其第一个参数执行正确的操作。

将DataFrame写入SQL数据库相当简单。使用我们刚刚创建的引擎，我们可以将winners表的一个副本添加到我们的SQLite数据库中：

```python
# 将DataFrame df保存到nobel_winners SQL表
df.to_sql('winners_copy', engine, if_exists='replace')
```

如果遇到由于数据包大小限制导致的错误，可以使用chunksize参数设置一次写入的行数：

```python
# 一次写入500行
df.to_sql('winners_copy', engine, chunksize=500)
```

pandas会进行合理的处理，尝试将你的数据映射到合适的SQL类型，并推断对象的数据类型。如有必要，可以在加载调用中覆盖默认类型：

```python
from sqlalchemy.types import String
df.to_sql('winners_copy', engine, dtype={'year': String})  # 1. 覆盖pandas的推断，指定year为String列。
```

有关pandas-SQL交互的更多详细信息，请参阅pandas文档。

### MongoDB

对于数据可视化工作，基于文档的NoSQL数据库如MongoDB的便利性优势显著。MongoDB的情况更优，因为它使用二进制形式的JSON（即BSON，二进制JSON的简称）作为其数据存储格式。既然JSON是我们首选的数据粘合剂（连接Web数据可视化与其后端服务器），那么有充分的理由考虑将你的数据集存储在Mongo中。它与pandas的配合也非常出色。

正如我们所看到的，pandas DataFrame可以很好地与JSON格式相互转换，因此将Mongo文档集合加载到pandas DataFrame中是相当容易的事情：

```python
import pandas as pd
from pymongo import MongoClient

client = MongoClient()  # 1. 创建一个Mongo客户端，使用默认主机和端口。

db = client.nobel_prize  # 2. 获取nobel_prize数据库。
cursor = db.winners.find()  # 3. 查找winners集合中的所有文档。
df = pd.DataFrame(list(cursor))  # 4. 将游标中的所有文档加载到列表中，并用于创建DataFrame。
df  # 5. 此时winners集合为空——让我们用一些DataFrame数据来填充它。
```



将DataFrame的记录插入MongoDB数据库同样简单。这里，我们使用示例3-5中定义的`get_mongo_database`方法获取`nobel_prize`数据库，并将DataFrame保存到其winners集合中：

```
db = get_mongo_database('nobel_prize')

records = df.to_dict('records') ❶
db[collection].insert_many(records) ❷
```

❶ 将DataFrame转换为字典，使用`records`参数将每一行转换为独立的对象。

❷ 对于PyMongo 2.x版本，请使用`insert`方法。

pandas没有类似`to_csv`或`read_csv`的MongoDB便捷方法，但编写几个实用函数来实现MongoDB与DataFrame之间的相互转换并不困难：

```
def mongo_to_dataframe(db_name, collection, query={},\
                       host='localhost', port=27017,\
                       username=None, password=None,\
                       no_id=True):
    """从MongoDB集合创建DataFrame"""

    db = get_mongo_database(db_name, host, port, username,\
                            password)
    cursor = db[collection].find(query)
    df = pd.DataFrame(list(cursor))

    if no_id: ❶
        del df['_id']

    return df
```

```
def dataframe_to_mongo(df, db_name, collection,\
                       host='localhost', port=27017,\
                       username=None, password=None):
    """将DataFrame保存到MongoDB集合"""
    db = get_mongo_database(db_name, host, port, username,\
                            password)

    records = df.to_dict('records')
    db[collection].insert_many(records)
```

❶ MongoDB的`_id`字段会被包含在DataFrame中。默认情况下，我们会移除该列。

将DataFrame的记录插入MongoDB后，我们来验证它们是否已成功存储：

```
db = get_mongo_database('nobel_prize')
list(db.winners.find()) ①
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

① 集合的find方法返回一个游标，我们将其转换为Python列表以查看内容。

另一种创建DataFrame的方法是从一系列Series构建。让我们借此机会更详细地探讨Series。

## Series转换为DataFrame

Series是pandas DataFrame的构建模块。它们可以独立操作，其方法与DataFrame类似，并且可以组合起来形成DataFrame，正如我们将在本小节中看到的那样。

pandas Series的关键概念是索引。这些索引充当了数据行中异构数据的标签。当pandas处理多个数据对象时，这些索引用于对齐字段。

Series可以通过三种方式之一创建。第一种是从Python列表或NumPy数组创建：

```
s = pd.Series([1, 2, 3, 4]) # Series(np.arange(4))
Out:
0    1 # 索引，值
1    2
2    3
3    4
dtype: int64
```

注意，Series会自动创建整数索引。如果我们向DataFrame（表）添加一行数据，我们希望通过传递整数或标签的列表来指定列索引：

```
s = pd.Series([1, 2, 3, 4], index=['a', 'b', 'c', 'd'])
s
Out:
a    1
b    2
c    3
d    4
dtype: int64
```

注意，索引数组的长度应与数据数组的长度匹配。
我们可以同时使用Python字典指定数据和索引：

```
s = pd.Series({'a':1, 'b':2, 'c':3})
Out:
a    1
b    2
c    3
dtype: int64
```

如果我们传递一个索引数组和字典，pandas会进行合理的匹配，将索引与数据数组对应。任何不匹配的索引将被设置为NaN（非数字），任何不匹配的数据将被丢弃。请注意，元素数量少于索引数量的一个后果是，Series将被转换为float64类型：

```
s = pd.Series({'a':1, 'b':2}, index=['a', 'b', 'c'])
Out:
a    1.0
b    2.0
c    NaN
dtype: float64
```

```
s = pd.Series({'a':1, 'b':2, 'c':3}, index=['a', 'b'])
Out:
a    1
b    2
dtype: int64
```

最后，我们可以将单个标量值作为数据传递给Series，前提是我们也指定了索引。该标量值将应用于所有索引：

```
pd.Series(9, {'a', 'b', 'c'})
Out:
a    9
b    9
c    9
dtype: int64
```

Series类似于NumPy数组（ndarray），这意味着它们可以传递给大多数NumPy函数：

```
s = pd.Series([1, 2, 3, 4], ['a', 'b', 'c', 'd'])
np.sqrt(s)
Out:
a    1.000000
b    1.414214
c    1.732051
d    2.000000
dtype: float64
```

切片操作的工作方式与Python列表或ndarray相同，但请注意，索引标签会被保留：

```
s[1:3]
Out:
b    2
c    3
dtype: int64
```

与NumPy数组不同，pandas Series可以包含多种类型的数据。将两个Series相加展示了这一实用性：数字会相加，而字符串会连接：

```
pd.Series([1, 2.1, 'foo']) + pd.Series([2, 3, 'bar'])
Out:
0           3 # 1 + 2
1         5.1 # 2.1 + 3
2    foobar # 字符串正确连接
dtype: object
```

当你与NumPy生态系统交互、处理来自DataFrame的数据或在pandas的Matplotlib包装器之外创建可视化时，创建和操作单个Series的能力尤为重要。

由于Series是DataFrame的构建模块，使用pandas的concat方法很容易将它们连接起来创建DataFrame：

```
names = pd.Series(['Albert Einstein', 'Marie Curie'],\
    name='name')
categories = pd.Series(['Physics', 'Chemistry'],\
    name='category')

df = pd.concat([names, categories], axis=1)
```

```
df.head()
Out:
       name   category
0  Albert Einstein    Physics
1    Marie Curie  Chemistry
```

❶ 我们使用names和categories系列为DataFrame提供数据和列名（series的name属性）。

❷ 使用axis参数为1来连接两个Series，表示Series是列。

除了刚刚讨论的从文件和数据库创建DataFrame的多种方法外，你现在应该对数据进出DataFrame有了扎实的基础。

## 总结

本章为接下来的两章基于pandas的内容奠定了基础。我们讨论了pandas的核心概念——DataFrame、Index和Series，并看到了为什么pandas如此适合数据可视化工作者处理的那种真实世界数据，它通过允许存储异构数据和添加强大的索引系统，扩展了NumPy的ndarray。

掌握了pandas的核心数据结构后，接下来的几章将向你展示如何使用它们来清理和处理你的诺贝尔奖获得者数据集，扩展你对pandas工具包的了解，并向你展示如何在数据可视化应用中使用它。

现在我们知道如何将数据导入和导出DataFrame，是时候看看pandas能对数据做些什么了。我们首先将学习如何对你的数据进行健康检查，发现并修复诸如重复行、缺失字段和损坏数据等异常。

# 第9章
## 使用pandas清理数据

前两章介绍了pandas及其扩展的NumPy库。掌握了基本的pandas知识，我们已准备好开始数据处理工具链的清理阶段，目标是发现并消除我们爬取的数据集（见第6章）中的脏数据。本章还将扩展你的pandas知识，在实际工作场景中引入新方法。

在第8章中，我们介绍了pandas的核心组件：DataFrame，一个能够处理现实世界中多种不同数据类型的可编程电子表格；以及其构建模块Series，一个NumPy同质ndarray的异构扩展。我们还介绍了如何从不同的数据存储读取和写入数据，包括JSON、CSV文件、MongoDB和SQL数据库。现在，我们将开始实战pandas，展示如何用它来清理脏数据。我将使用我们脏乱的诺贝尔奖数据集为例，介绍数据清洗的关键要素。

我会循序渐进地在工作环境中介绍关键的pandas概念。首先，让我们确立为什么数据清洗是数据可视化工作者工作中如此重要的一部分。

### 直面脏数据

我认为可以公平地说，大多数进入数据可视化领域的人都低估了——而且往往是以相当大的倍数——他们将花费在尝试使其数据变得可呈现上的时间。事实是，获得干净的、可以愉快地转化为酷炫可视化的数据集很可能占据你超过一半的时间。原始数据很少是纯净的，常常带有错误手动数据输入的粘性爪印，由于疏忽或解析错误而缺失整个字段，以及/或混合的日期时间格式。



为了这本书，并为了提出一个真正艰巨的挑战，我们的诺贝尔奖数据集是从维基百科抓取的，这是一个由人工编辑的网站，其指南相当随意。从这个意义上说，数据必然是“脏”的——即使是在容错性好得多的环境下，人类也会犯错。但即使是来自大型社交媒体网站官方API的数据，也常常存在缺陷，字段缺失或不完整，因无数次数据模式变更留下的“疤痕组织”，故意错误输入，等等。

因此，清洗数据是数据可视化工作的一个基本部分，它从你更想做的所有酷炫事情中窃取时间——这是让你精通此道，并将这些苦差事时间解放出来用于更有意义追求的绝佳理由。而精通数据清洗的很大一部分是选择正确的工具集，这就轮到pandas出场了。它是一个处理（甚至相当大）数据集的好方法，¹ 熟练掌握它能为你节省大量时间。这就是本章的由来。

回顾一下，使用Python的Scrapy库（见第6章）从维基百科抓取诺贝尔数据，产生了一组如下形式的JSON对象：

```json
{
    "category": "Physics",
    "name": "Albert Einstein",
    "gender": "male",
    "place_of_birth": "Ulm , Baden-Württemberg ,\n        German Empire",
    "date_of_death": "1955-04-18",
    ...
}
```

本章的任务是，在下一章我们用pandas探索它之前，将这个数组转化为尽可能干净的数据源。

脏数据有许多形式，最常见的有：

-   重复条目/行
-   缺失字段
-   错位行
-   损坏的字段
-   列中混合的数据类型

现在，我们将探究我们的诺贝尔奖数据是否存在这类异常。

首先，我们需要将JSON数据加载到DataFrame中，如前一章所示（见第199页的“创建和保存DataFrame”）。我们可以直接打开JSON数据文件：

```python
import pandas as pd

df = pd.read_json(open('data/nobel_winners_dirty.json'))
```

现在我们已经将抓取的脏数据放入DataFrame中，让我们对数据概况有个大致的了解。

### 检查数据

pandas DataFrame有许多方法和属性可以快速概览其中包含的数据。最通用的是`info`，它提供了各列数据条目数量的简洁摘要：

```python
df.info()
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 1052 entries, 0 to 1051
Data columns (total 12 columns):
 #   Column            Non-Null Count  Dtype 
---  ------            --------------  ----- 
 0   born_in           1052 non-null   object
 1   category          1052 non-null   object
 2   country           1052 non-null   object
 3   date_of_birth     1044 non-null   object
 4   date_of_death     1044 non-null   object
 5   gender            1040 non-null   object
 6   link              1052 non-null   object
 7   name              1052 non-null   object
 8   place_of_birth    1044 non-null   object
 9   place_of_death    1044 non-null   object
 10  text              1052 non-null   object
 11  year              1052 non-null   int64 
dtypes: int64(1), object(11)
memory usage: 98.8+ KB
```

你可以看到一些字段缺少条目。例如，尽管DataFrame中有1,052行，但`gender`属性只有1,040条。还要注意方便的`memory_usage`——pandas DataFrame存储在RAM中，因此随着数据集增大，这个数字很好地表明了我们距离机器特定内存限制还有多远。

DataFrame的`describe`方法提供了相关列的便捷统计摘要：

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

如你所见，默认情况下只描述数值列。我们已经可以看到数据中存在错误，最小年份是1809年，而首个诺贝尔奖是在1901年颁发的，这不可能。

`describe`接受一个`include`参数，允许我们指定要评估的列数据类型（dtypes）。除了`year`，诺贝尔奖数据集中的列都是`object`类型，这是pandas的默认、通用dtype，能够表示任何数字、字符串、日期时间等。示例9-1展示了如何获取它们的统计信息。

#### 示例9-1. 描述DataFrame

```python
In [140]: df.describe(include=['object'])
Out[140]: 
   born_in category date_of_birth date_of_death gender  \
count       1052       1052          1044       1044   1040   
unique         40          7           853        563      2   
top      Physio..  9 May 1947              male            
freq          910        250             4        362    983   

          link           name  \
count     1052           1052   
unique      893            998   
top    http://eg/wiki/...  Daniel Kahneman   
freq         4              2   

   country place_of_birth place_of_death  \
count      1052           1044          1044   
unique        59            735           410   
top    United States                         
freq         350             29           409   
...
```

`include`参数是一个要摘要的列数据类型列表（或单个项目）。

从示例9-1的输出中可以收集到很多有用的信息，例如，有59个不同的国籍，其中美国以350条记录成为最大的群体。

一个有趣的小发现是，在1,044条记录的出生日期中，只有853个是唯一的，这可能意味着多种情况。可能有些吉祥日子出生了不止一位获奖者，或者，从我们数据清洗的角度看，更有可能是有一些重复的获奖者，或者一些日期是错误的，或者只记录了年份。通过观察发现，在1,052条姓名记录中，只有998个是唯一的，这证实了重复获奖者的假设。虽然确实有多次获奖者，但远不足以解释54个重复项。

DataFrame的`head`和`tail`方法提供了另一种快速感受数据的简单方法。默认情况下，它们显示顶部或底部五行，但我们可以通过传递一个整数作为第一个参数来设置这个数量。示例9-2展示了对我们的诺贝尔DataFrame使用`head`的结果。

#### 示例9-2. 抽样DataFrame的前五行

```python
df.head()
Out:
             born_in              category date_of_bi..
0                          Physiology or Medicine  8 October 1..
1 Bosnia and Herzegovina              Literature  9 October 1..①
2 Bosnia and Herzegovina               Chemistry   July 23, 1..
3                                   Peace  ..
4                                   Peace  26 July 1..

    date_of_death gender    
0  24 March 2002   male    http://en.wikipedia.org/wiki/C%C3%A..
1  13 March 1975   male    http://en.wikipedia.org/wiki/wi..
2    1998-01-07   male        http://en.wikipedia.org/wiki/Vl..②
3           NaN   None  http://en.wikipedia.org/wiki/Institu..
4  6 October 1912   male http://en.wikipedia.org/wiki/Auguste..

                      name country  \
0           César Milstein   Argentina   
1             Ivo Andrić *           ①   
2         Vladimir Prelog *           
3  Institut de Droit International   Belgium   
4        Auguste Beernaert   Belgium
```

① 这些行在`born_in`字段有条目，并且姓名旁有星号。

② `date_of_death`字段的时间格式与其他行不同。

示例9-2中的前五位获奖者展示了一些有用的信息。首先，我们看到第1行和第2行的姓名标有星号，并且在`born_in`字段有条目①。其次，注意第2行的`date_of_death`格式与其他行不同，并且`date_of_birth`字段中同时存在“月-日”和“日-月”的时间格式②。这种不一致性是人工编辑数据的常见问题，尤其是日期和时间。我们稍后将看到如何用pandas修复它。

示例9-1显示`born_in`字段的对象计数为1,052，表明没有空字段，但`head`显示只有第1行和第2行有内容。这表明缺失字段是空字符串或空格，两者对pandas都算作数据。让我们将它们更改为不被计入的`NaN`，这将使数字更有意义。但首先，我们需要一个关于pandas数据选择的小入门。

## 索引与pandas数据选择

在开始清洗数据之前，让我们以诺贝尔奖数据集为例，快速回顾一下基本的pandas数据选择。

pandas按行和列进行索引。通常列索引由数据文件、SQL表等指定，但正如上一章所示，我们可以在创建DataFrame时使用`names`参数传递列名列表来设置或覆盖这些索引。列索引可作为DataFrame属性访问：

```python
# 我们的诺贝尔数据集的列
df.columns
Out: Index(['born_in', 'category', 'date_of_birth',
           ...
           'place_of_death', 'text', 'year'], dtype='object')
```

默认情况下，pandas为行指定一个从零开始的整数索引，但我们可以通过在创建DataFrame时在`index`参数中传递一个列表来覆盖它，或者之后通过直接设置`index`属性来覆盖。更常见的是，我们希望使用DataFrame的一个或多个²列作为索引。我们可以使用`set_index`方法来实现这一点。如果你想恢复默认索引，可以使用`reset_index`方法，如示例9-3所示。

² pandas支持使用MultiIndex对象进行多级索引。这提供了一种非常强大的方式来细化高维数据。详情请查看pandas文档。



#### 示例 9-3. 设置 DataFrame 的索引

```
# 将 name 字段设置为索引
df = df.set_index('name') ❶
df.head(2)
Out:
                  born_in          category
name ❷
César Milstein        Physiology or Medicine
Ivo Andric *  Bosnia and Herzegovina          Literature
...

df.reset_index(inplace=True) ❸

df.head(2)
Out:
   name          born_in            category \
0  César Milstein          Physiology or Medicine  ❹
1  Ivo Andric *  Bosnia and Herzegovina          Literature
```

- 1. 将 DataFrame 的索引设置为其 name 列。将结果赋回给 df。
- 2. 现在行按 name 索引。
- 3. 将索引重置为整数。注意这次我们使用了 inplace 参数。
- 4. 现在索引是按整数位置排列的。

> 更改 pandas DataFrame 或 Series 有两种方式：就地修改数据或赋值副本。不保证就地操作一定更快，而且方法链要求操作返回一个修改后的对象。通常，我使用 `df = df.foo(...)` 形式，但大多数变异方法都有一个 `inplace` 参数：`df.foo(..., inplace=True)`。

既然我们理解了行-列索引系统，现在开始选择 DataFrame 的切片。

我们可以通过点表示法（名称中不能有空格或特殊字符）或方括号表示法来选择 DataFrame 的一列。让我们看看 `born_in` 列：

```
bi_col = df.born_in # 或 bi = df['born_in']
bi_col
Out:
0
1     Bosnia and Herzegovina
2       Bosnia and Herzegovina
3
...
1051
Name: born_in, Length: 1052, dtype: object

type(bi_col)
Out: pandas.core.series.Series
```

请注意，列选择返回的是一个 pandas Series，并保留了 DataFrame 的索引。

DataFrame 和 Series 共享相同的行/成员访问方法。`iloc` 按整数位置选择，`loc` 按标签选择。让我们使用 `iloc` 来获取 DataFrame 的第一行：

```
# 访问第一行
df.iloc[0]
Out:
name                                  César Milstein
born_in
category                   Physiology or Medicine
...

# 将索引设置为 'name' 并按 name 标签访问
df.set_index('name', inplace=True)
df.loc['Albert Einstein']
Out:

                  born_in category         country    ...
name
Albert Einstein                  Physics     Switzerland  ...
Albert Einstein                  Physics     Germany      ...
...
```

### 选择多行

标准 Python 数组切片可用于 DataFrame 以选择多行：

```
# 选择前 10 行
df[0:10]
Out:

   born_in            category               date_of_b..
0                      Physiology or Medicine 8 October ..
1   Bosnia and Herzegovina  Literature          9 October ..
...
9                                       Peace           1910-0..

# 选择最后四行
df[-4:]
Out:

      born_in                        category         date_of_birth date_..
1048                                        Peace     November 1, 1878   May..
1049                  Physiology or Medicine         1887-04-10      19..
```

基于条件表达式（例如，列的值是否大于 x）选择多行的标准方法是创建一个布尔掩码并将其用于选择器中。让我们找出 2000 年之后的所有诺贝尔奖获得者。首先，我们通过对每一行执行布尔表达式来创建一个掩码：

```
mask = df.year > 2000 ❶
mask
Out:
0       False
1       False
...
13      True
...
1047    True
1048    False
...
Name: year, Length: 1052, dtype: bool
```

❶ 对于 year 字段大于 2000 的所有行，结果为 True。

生成的布尔掩码共享我们 DataFrame 的索引，可用于选择所有为 True 的行：

```
mask = df.year > 2000
winners_since_2000 = df[mask] ❷
winners_since_2000.count()
Out:
...
year            202  # 自 2000 年以来的获奖者人数
dtype: int64

winners_since_2000.head()
Out:
...
                        text       year
13             François Englert , Physics, 2013   2013
32      Christopher A. Pissarides , Economics, 2010   2010
66                 Kofi Annan , Peace, 2001   2001
87            Riccardo Giacconi *, Physics, 2002   2002
88  Mario Capecchi *, Physiology or Medicine, 2007   2007
```

❷ 这将返回一个仅包含布尔掩码数组为 True 的那些行的 DataFrame。

布尔掩码是一种非常强大的技术，可以用于选择你需要的数据的任何子集。我建议设定几个目标来练习构建正确的布尔表达式。通常，我们省略中间掩码的创建步骤：

```
winners_since_2000 = df[df.year > 2000]
```

既然我们已经可以通过切片或使用布尔掩码来选择单行和多行，接下来的章节我们将看到如何更改 DataFrame，并在此过程中清除脏数据。

## 清理数据

既然我们知道了如何访问数据，让我们看看如何改进它，从我们在示例 9-2 中看到的看似空的 `born_in` 字段开始。如果我们查看 `born_in` 列的计数，它没有显示任何缺失行，如果有字段缺失或为 NaN（非数字），它本应显示：

```
In [0]: df.born_in.describe()
Out[0]:
count       1052
unique       40
top
freq        910
Name: born_in, dtype: object
```

### 查找混合类型

请注意，pandas 使用 dtype object 存储所有类似字符串的数据。粗略的检查表明该列是空字符串和国家名称字符串的混合。我们可以通过使用 apply 方法将 Python type 函数映射到所有成员，然后对结果列成员列表进行类型去重，来快速检查所有列成员是否为字符串：

```
In [1]: set(df.born_in.apply(type))
Out[1]: {str}
```

这表明 `born_in` 列的所有成员都是 str 类型的字符串。现在，让我们将任何空字符串替换为空字段。

### 替换字符串

我们希望将这些空字符串替换为 NaN，以防止它们被计入。<sup>3</sup> pandas 的 replace 方法专为此而设计，可以应用于整个 DataFrame 或单个 Series：

```
import numpy as np

bi_col.replace('', np.nan, inplace=True)
bi_col
Out:
0                                    NaN
1              Bosnia and Herzegovina
2              Bosnia and Herzegovina
3                                    NaN
...

bi_col.count()
Out: 142
```

- 1. 我们的空 '' 字符串已被替换为 NumPy 的 NaN。
- 2. 与空字符串不同，NaN 字段不计入统计。

将空字符串替换为 NaN 后，我们得到 `born_in` 字段的真实计数为 142。

让我们将 DataFrame 中的所有空字符串替换为不计数的 NaN：

```
df.replace('', np.nan, inplace=True)
```

pandas 允许对列中的字符串（和其他对象）进行复杂的替换（例如，允许你使用正则表达式或 regex，应用于整个 Series，通常是 DataFrame 列）。让我们看一个小例子，使用我们诺贝尔奖 DataFrame 中带星号标记的名字。

示例 9-2 显示，我们的一些诺贝尔奖名字带有星号，表示这些获奖者是按出生国记录，而不是获奖时的国家：

```
df.head()
Out:
...
                         name country  \
0                César Milstein   Argentina
1                  Ivo Andric *
2              Vladimir Prelog *
3  Institut de Droit International   Belgium
4              Auguste Beernaert   Belgium
```

让我们给自己设定一个清理这些名字的任务，移除星号并去除任何剩余的空白。

pandas Series 有一个方便的 str 成员，它提供了一些有用的字符串方法可用于数组。让我们用它来检查有多少带星号的名字：

```
df[df.name.str.contains(r'\*')]['name']
Out:
1                  Ivo Andric *
2              Vladimir Prelog *
```



### 删除行

回顾一下，带有`born_in`字段的142位获奖者是重复项，他们在维基百科传记页面上既有出生国条目，也有获奖时所在国家的条目。虽然前者可以构成有趣可视化的基础，但在我们的可视化中，我们希望每位获奖者只被表示一次，因此需要从DataFrame中删除这些条目。

我们希望创建一个新DataFrame，只包含`born_in`字段为NaN的行。你可能天真地认为，通过比较`born_in`字段与NaN的条件表达式就能实现，但根据定义，NaN的布尔比较结果总是返回False：

```
np.nan == np.nan
Out: False
```

因此，pandas提供了专用的`isnull`方法来检查已丢弃（空值）字段：

```
df = df[df.born_in.isnull()] ❶
df.count()
Out:
born_in           0 # 现在所有条目均为空
category        910
...
dtype: int64
```

+   ❶ `isnull`生成一个布尔掩码，对所有`born_in`字段为空的行返回True。

`born_in`列不再有用，所以我们现在将其移除：

```
df = df.drop('born_in', axis=1) ❶
```

+   ❶ `drop`的第一个参数接受单个标签或索引（或它们的列表），以及一个`axis`参数来指定行索引（0和默认值）或列索引（1）。

### 查找重复项

现在，一个快速的互联网搜索显示，截至2015年，共有889人和组织获得了诺贝尔奖。还剩910行数据，我们仍然需要处理一些重复项或异常值。

pandas有一个方便的`duplicated`方法用于查找匹配的行。它按列名或列名列表进行匹配。让我们按姓名获取所有重复项的列表：

```
dupes_by_name = df[df.duplicated('name')] ❶
dupes_by_name.count()
Out:
...
year           46
dtype: int64
```

+   ❶ `duplicated`返回一个布尔数组，对于任何具有相同`name`字段的行的第一次出现，其值为True。

现在，有少数人多次获得诺贝尔奖，但并非46次，这意味着有40多位获奖者是重复的。考虑到我们抓取的维基百科页面是按国家列出获奖者的，最可能的情况是获奖者被多个国家“认领”。

让我们看看在我们的诺贝尔奖DataFrame中，可以通过哪些方法按姓名查找重复项。其中一些方法效率不高，但这是一个演示几个pandas函数的好方法。

默认情况下，*duplicated*（重复）指示（布尔值True）第一次出现之后的所有重复项，但将*keep*选项设置为*last*会将重复行的第一次出现设置为True。通过使用布尔*或*（|）结合这两个调用，我们可以获取完整的重复项列表：

```
all_dupes = df[df.duplicated('name')\
             | df.duplicated('name', keep='last')]
all_dupes.count()
Out:
...
year          92
dtype: int64
```

我们也可以通过测试DataFrame的行是否在重复姓名列表中来获取所有重复项。*pandas*为此提供了一个方便的*isin*方法：

```
all_dupes = df[df.name.isin(dupes_by_name.name)]
all_dupes.count()
Out:
...
year          92
dtype: int64
```

① `dupes_by_name.name`是一个包含所有重复姓名的列Series。

我们也可以使用*pandas*强大的*groupby*方法来查找所有重复项，该方法按列或列列表对DataFrame的行进行分组。它返回一个键值对列表，其中列值作为键，行列表作为值：

```
for name, rows in df.groupby('name'):
    print('name: %s, number of rows: %d'%(name, len(rows)))

name: A. Michael Spence, number of rows: 1
name: Aage Bohr, number of rows: 1
name: Aaron Ciechanover, number of rows: 1
...
```

① *groupby*返回一个（组名，组）元组的迭代器。

为了获取所有重复行，我们只需要检查键返回的行列表的长度。任何大于一的长度都表示姓名重复。这里我们使用*pandas*的*concat*方法，它接受行列表的列表并创建一个包含所有重复行的DataFrame。使用Python列表构造函数来筛选具有多于一行的组：

```
pd.concat([g for _,g in df.groupby('name')\
         if len(g) > 1])['name']
```

```
Out:
121         Aaron Klug
131         Aaron Klug
615     Albert Einstein
844     Albert Einstein
...
489    Yoichiro Nambu
773    Yoichiro Nambu
Name: name, Length: 92, dtype: object
```

❶ 通过筛选具有多于一行（即重复姓名）的`name`行组来创建Python列表。

#### 不同的路径，相同的目标

对于像pandas这样的大型库，通常有多种方法可以实现相同的功能。对于像我们诺贝尔奖获奖者这样的小型数据集，任何一种方法都可以，但对于大型数据集，可能会有显著的性能影响。仅仅因为pandas会执行你要求的操作，并不意味着它一定是高效的。在幕后进行大量复杂数据操作时，最好保持灵活性和对低效方法的警惕。

### 数据排序

现在我们有了`all_dupes` DataFrame，其中包含所有按姓名标记的重复行，让我们用它来演示pandas的`sort`方法。
pandas为DataFrame和Series类提供了复杂的`sort`方法，能够按多个列名排序：

```
df2 = pd.DataFrame(\
    {'name':['zak', 'alice', 'bob', 'mike', 'bob', 'bob'],\
     'score':[4, 3, 5, 2, 3, 7]})
df2.sort_values(['name', 'score'],\
        ascending=[1,0])
```

```
Out:
   name  score
1  alice      3
5    bob      7
2    bob      5
4    bob      3
3  mike       2
0  zak        4
```

① 首先按姓名对DataFrame排序，然后在子组内按分数排序。较旧的pandas版本使用`sort`，现已弃用。

② 姓名按字母升序排序；分数从高到低排序。

让我们按姓名对`all_dupes` DataFrame进行排序，然后查看姓名、国家和年份列：

```
In [306]: all_dupes.sort_values('name')\
        [['name', 'country', 'year']]
Out[306]:
        name            country          year
121     Aaron Klug      South Africa     1982
131     Aaron Klug      United Kingdom   1982
844     Albert Einstein Germany          1921
615     Albert Einstein Switzerland      1921
...
910     Marie Curie     France           1903
919     Marie Curie     France           1911
706     Marie Skłodowska-Curie  Poland   1903
709     Marie Skłodowska-Curie  Poland   1911
...
650     Ragnar Granit   Sweden           1967
960     Ragnar Granit   Finland          1809
...
396     Sidney Altman   United States    1990
995     Sidney Altman   Canada           1989
...
[92 rows x 3 columns]
```

此输出显示，正如预期的那样，有些获奖者因同一年份被不同国家重复记录。它还揭示了其他一些异常情况。虽然玛丽·居里确实两次获得诺贝尔奖，但在此她被同时列为法国和波兰国籍。这里最公平的做法是在波兰和法国之间分配荣誉，同时确定一个复合姓氏。我们还发现第960行有一个异常年份1809。西德尼·奥尔特曼既是重复项，又被错误地标注为1990年。

### 删除重复项

让我们着手删除刚刚识别出的重复项，并开始编写一个小型的数据清洗函数。



# 视图与副本

使用 pandas 时，明确你是在修改 DataFrame、Series 等对象的视图还是副本非常重要。以下代码看似是修改某一行（玛丽·居里所在行）国家字段的自然方式，却给出了一个可能令人困惑的警告：

```python
df['country'][709] = 'France'  ❶
# SettingWithCopyWarning: 
# A value is trying to be set on a copy of a slice from a DataFrame
# See the caveats in the documentation: 
# http://pandas.pydata.org/pandas-docs/stable/...
```

❶ 将第709行（玛丽·居里）的国家从波兰改为法国。

当你发现它按预期生效时，会更加困惑：

```python
df['country'][709]
# Out: 'France'
```

事实证明，pandas 开发人员不鼓励这种*链式*操作，因为它很容易在无意中修改数据类型的副本，而不是原始（视图）。⁸

这些警告⁹旨在鼓励最佳实践，即使用 `loc`（按标签）和 `iloc`（按整数位置）方法：

```python
df.loc[709, 'country'] = 'France'
```

![img](img/7a5d604429eaae7a8d5d0e870901869a_264_0.png)

如果你知道数据集是稳定的，并且不打算再次运行任何清理脚本，那么按数字索引修改行是可以的。但是，如果像我们的诺贝尔奖抓取数据的情况一样，你可能需要在更新的数据集上运行相同的清理脚本，那么使用稳定的指示符（即，获取姓名为玛丽·居里且年份为1911年的行，而不是索引919）会好得多。

修改特定行国家的一种更可靠的方法是使用稳定的列值来选择行，而不是使用其索引。这意味着即使索引值发生变化，清理脚本仍然有效。因此，要将玛丽·居里1911年奖项的国家改为法国，我们可以使用带有 `loc` 方法的布尔掩码来选择行，然后将其国家列设置为法国。请注意，我们指定了波兰字母 Ł 的 Unicode：

⁸ 一些用户将此类警告视为不必要的偏执。请参阅 Stack Overflow 上的讨论。

⁹ 可以使用 `pd.options.mode.chained_assignment = None` # default=warn 关闭它们。

```python
df.loc[(df.name == 'Marie Sk\u0142odowska-Curie') &\
    (df.year == 1911), 'country'] = 'France'
```

除了修改玛丽·居里的国家外，我们还想根据列值从 DataFrame 中删除或丢弃一些行。有两种方法可以实现：首先，使用 DataFrame 的 drop 方法，该方法接受一个索引标签列表；其次，创建一个带有布尔掩码的新 DataFrame 来过滤我们想要丢弃的行。如果我们使用 drop，可以使用 inplace 参数来更改现有的 DataFrame。

在下面的代码中，我们通过创建一个只包含我们想要的那一行（记住，索引标签被保留）的新 DataFrame，将该索引传递给 drop 方法，并就地更改 DataFrame，从而删除了重复的西德尼·奥尔特曼行：

```python
df.drop(df[(df.name == 'Sidney Altman') &\
    (df.year == 1990)].index,
    inplace=True)
```

另一种删除行的方法是使用相同的布尔掩码加上逻辑*非*（~）来创建一个包含除我们选择的行之外所有行的新 DataFrame：

```python
df = df[~((df.name == 'Sidney Altman') & (df.year == 1990))]
```

让我们将此更改和所有当前修改添加到一个 `clean_data` 方法中：

```python
def clean_data(df):
    df = df.replace('', np.nan)
    df = df[df.born_in.isnull()]
    df = df.drop('born_in', axis=1)
    df.drop(df[df.year == 1809].index, inplace=True)
    df = df[~(df.name == 'Marie Curie')]
    df.loc[(df.name == 'Marie Sk\u0142odowska-Curie') &\
        (df.year == 1911), 'country'] = '法国'
    df = df[~((df.name == 'Sidney Altman') &\
        (df.year == 1990))]
    return df
```

我们现在有一些有效的重复项（那些少数多次获得诺贝尔奖的获奖者）和一些具有双重国籍的获奖者。为了我们的可视化目的，我们希望每个奖项只计算一次，因此我们必须丢弃一半的双重国籍奖项。最简单的方法是使用 `duplicated` 方法，但由于我们是按国家字母顺序收集获奖者，这将有利于那些首字母在字母表中靠前的国籍。在进行大量研究和讨论之前，最公平的方法似乎是随机选择一个并丢弃它。有多种方法可以做到这一点，但最简单的方法是在使用 `drop_duplicates`（一个 pandas 方法，该方法删除第一个出现之后的所有重复行，或者当 `take_last` 参数设置为 True 时，删除最后一个之前的所有行）之前随机化行的顺序。

NumPy 的 *random* 模块中有许多非常有用的方法，其中 *permutation* 非常适合随机化行索引。此方法接受一个值数组（或 pandas 索引）并对其进行洗牌。然后我们可以使用 DataFrame 的 *reindex* 方法来应用洗牌后的结果。请注意，我们丢弃了那些同时共享姓名和年份的行，这将保留那些奖项年份不同的合法的双料获奖者：

```python
df = df.reindex(np.random.permutation(df.index))
df = df.drop_duplicates(['name', 'year'])
df = df.sort_index()
df.count()
# Out:
# ...
# year           865
# dtype: int64
```

1. 创建 df 索引的洗牌版本，并用它重新索引 df。
2. 删除所有共享姓名和年份的重复项。
3. 将索引恢复为按整数位置排序。

如果我们的数据整理工作成功，我们应该只剩下有效的重复项，即那些备受推崇的双料获奖者。让我们列出剩余的重复项以进行检查：

```python
In : df[df.duplicated('name') |
            df.duplicated('name', keep='last')]\n         .sort_values(by='name')\n         [['name', 'country', 'year', 'category']]
# Out:
# name        country  year   category
# 548  Frederick Sanger  United Kingdom  1958   Chemistry
# 580  Frederick Sanger  United Kingdom  1980   Chemistry
# 292       John Bardeen   United States  1956     Physics
# 326       John Bardeen   United States  1972     Physics
# 285   Linus C. Pauling   United States  1954   Chemistry
# 309   Linus C. Pauling   United States  1962      Peace
# 706 Marie Skłodowska-Curie        Poland  1903     Physics
# 709 Marie Skłodowska-Curie        France  1911   Chemistry
```

1. 我们将第一个和最后一个出现的重复项组合起来以获取所有重复项。如果使用较旧版本的 pandas，你可能需要使用参数 `take_last=True`。

快速上网检查显示，我们有正确的四位双料获奖者。

假设我们已经捕获了不需要的重复项，¹⁰ 让我们继续处理数据的其他“脏”方面。

### 处理缺失字段

让我们通过计算 DataFrame 来看看空字段的情况：

```python
df.count()
# Out:
# category         864
# 865
# country          865
# date_of_birth    857
# date_of_death    566
# gender           857
# link             865
# name             865
# place_of_birth   831
# place_of_death   524
# text             865
# year             865
# dtype: int64
```

❶ 缺失一个类别字段

❷ 缺失八个性别字段

我们似乎缺少一个类别字段，这表明存在数据输入错误。如果你还记得，抓取诺贝尔奖数据时，我们根据有效列表检查了类别（参见示例 6-3）。其中一个似乎没有通过此检查。让我们找出是哪一个，通过获取类别字段为空的行并显示其姓名和文本列：

```python
df[df.category.isnull()][['name', 'text']]
# Out:
# name                                                  text
# 922  Alexis Carrel  Alexis Carrel , Medicine, 1912
```

我们为获奖者保存了原始链接文本，如你所见，Alexis Carrel 被列为获得诺贝尔生理学或医学奖，而它本应是生理学或医学。让我们立即更正这一点：

```python
...
df.loc[df.name == 'Alexis Carrel', 'category'] =\
    'Physiology or Medicine'
```

我们也缺少八位获奖者的性别。让我们列出他们：

```python
df[df.gender.isnull()]['name']
# Out:
# 3                          Institut de Droit International
# 156                               Friends Service Council
# 267    American Friends Service Committee  (The Quakers)
# 574                                Amnesty International
# 650                                        Ragnar Granit
```



### 处理时间与日期

目前，`date_of_birth` 和 `date_of_death` 字段由字符串表示。正如我们所看到的，维基百科非正式的编辑指南导致了多种不同的时间格式。我们的原始 DataFrame 在前10条记录中就展示了令人印象深刻的格式多样性：

```
df[['name', 'date_of_birth']]
Out[14]:

                  name       date_of_birth
4       Auguste Beernaert      26 July 1829
                        ...
8       Corneille Heymans      28 March 1892
                        ...
1047      Brian P. Schmidt  February 24, 1967
1048  Carlos Saavedra Lamas    November 1, 1878
1049        Bernardo Houssay      1887-04-10
1050      Luis Federico Leloir       1906-9-6
1051  Adolfo Pérez Esquivel  November 26, 1931

[858 rows x 2 columns]
```

为了比较日期字段（例如，用出生日期减去年份以计算获奖者的年龄），我们需要将它们转换为允许此类操作的格式。毫不奇怪，pandas 擅长解析杂乱的日期和时间，默认将它们转换为 NumPy datetime64 对象，该对象拥有大量有用的方法和运算符。

要将时间列转换为 datetime64，我们使用 pandas 的 `to_datetime` 方法：

```
pd.to_datetime(df.date_of_birth, errors='raise') ❶
Out:
4       1829-07-26
5       1862-08-29
                  ...
1050    1906-09-06
1051    1931-11-26
Name: date_of_birth, Length: 858, dtype: datetime64[ns]
```

❶ `errors` 参数默认为 `ignore`，但我们希望标记出错误。

默认情况下 `to_datetime` 会忽略错误，但在这里我们想知道 pandas 是否无法解析某个 `date_of_birth`，以便有机会手动修复。值得庆幸的是，转换过程没有错误地通过了。

在继续之前，让我们先修复 DataFrame 的 `date_of_birth` 列：

```
In: df.date_of_birth = pd.to_datetime(df.date_of_birth, errors='coerce')
```

在 `date_of_death` 字段上运行 `to_datetime` 会引发一个 `ValueError`，而且是一个没什么帮助的错误，没有指出触发它的具体条目：

```
In [143]: pd.to_datetime(df.date_of_death, errors='raise')
---------------------------------------------
ValueError                          Traceback (most recent call last)
...
    301    if arg is None:

ValueError: month must be in 1..12
```

一个简单的方法是遍历数据行，并捕获和显示任何错误。pandas 有一个方便的 `iterrows` 方法，提供行迭代器。结合 Python 的 `try-except` 块，可以成功找到有问题的日期字段：

```
for i,row in df.iterrows():
    try:
        pd.to_datetime(row.date_of_death, errors='raise') ❶
    except:
        print(f"{row.date_of_death.ljust(30)}({row['name']}, {i})") ❷
```

❶ 对单行运行 `to_datetime` 并捕获任何错误。

❷ 我们在一个宽度为30的文本列中左对齐日期，使输出更易读。pandas 行有一个遮罩的 `Name` 属性，所以我们使用字符串键访问 `['name']`。

这列出了有问题的行：

```
1968-23-07         (Henry Hallett Dale, 150)
May 30, 2011 (aged 89)  (Rosalyn Yalow, 349)
living              (David Trimble, 581)
Diederik Korteweg   (Johannes Diderik van der Waals, 746)
living              (Shirin Ebadi, 809)
living              (Rigoberta Menchú, 833)
1 February 1976, age 74  (Werner Karl Heisenberg, 858)
```

这很好地展示了协作编辑中可能出现的数据错误类型。

尽管最后一种方法可行，但每当你发现自己需要遍历 pandas DataFrame 的行时，应该暂停一下，尝试找到更好的方法，一种能利用 pandas 高效性的基础方面——多行数组处理的方法。

一种更好的寻找坏日期的方法利用了 pandas `to_datetime` 方法有一个 `coerce` 参数的事实，如果设为 `True`，它会将任何日期异常转换为 NaT（not a time），即时间的 NaN 等价物。然后，我们可以基于 NaT 日期行从结果 DataFrame 创建一个布尔掩码，生成 **图 9-1**：

```
with_death_dates = df[df.date_of_death.notnull()] ❶
bad_dates = pd.isnull(pd.to_datetime(\
    with_death_dates.date_of_death, errors='coerce')) ❷
with_death_dates[bad_dates][['category', 'date_of_death',\
    'name']]
```

+   1. 获取所有日期字段非空的行。
2. 通过将失败的转换强制为 NaT 后检查 null (NaT)，为 `with_death_dates` 中的所有坏日期创建布尔掩码。对于较旧的 pandas 版本，你可能需要使用 `coerce=True`。

| | category | date_of_death | name |
|---|---|---|---|
| 150 | Physiology or Medicine | 1968-23-07 | Henry Hallett Dale |
| 349 | Physiology or Medicine | May 30, 2011 (aged 89) | Rosalyn Yalow |
| 581 | Peace | living | David Trimble |
| 746 | Physics | Diederik Korteweg | Johannes Diderik van der Waals |
| 809 | Peace | living | Shirin Ebadi |
| 833 | Peace | living | Rigoberta Menchú |
| 858 | Physics | 1 February 1976, age 74 | Werner Karl Heisenberg |

*图 9-1. 无法解析的日期字段*

根据你要求的严格程度，这些可以手动纠正或强制转换为 NumPy 的时间 NaN 等价物 NaT。我们已经有超过500个有效的死亡日期，足以进行一些有趣的时间统计，因此我们将再次运行 `to_datetime` 并强制错误为空值：

```
df.date_of_death = pd.to_datetime(df.date_of_death,\
    errors='coerce')
```

现在我们的时间字段已经是可用格式了，让我们添加一个字段来表示获奖者获得诺贝尔奖时的年龄。为了从新日期中获取年份值，我们需要告诉 pandas 它正在处理一个日期列，使用 `DatetimeIndex` 方法。请注意，这给出了获奖年龄的粗略估计，可能会有一年的偏差。对于下一章数据可视化探索的目的，这已经足够好了：

```
df['award_age'] = df.year - pd.DatetimeIndex(df.date_of_birth)\
.year
```

+   1. 将列转换为 DatetimeIndex，一个 datetime64 数据的 ndarray，并使用 `year` 属性。

让我们使用新的 `award_age` 字段来查看最年轻的诺贝尔奖获得者：

```
# 对于较旧的 pandas 版本使用 +sort+
df.sort_values('award_age').iloc[:10]\
    [['name', 'award_age', 'category', 'year']]
Out:
```

| name | award_age | category | year |
| :--- | :--- | :--- | :--- |
| Malala Yousafzai | 17.0 | Peace | 2014 |
| William Lawrence Bragg | 25.0 | Physics | 1915 |
| Georges J. F. Köhler | 30.0 | Phys...Medicine | 1976 |
| Tsung-Dao Lee | 31.0 | Physics | 1957 |
| Werner Karl Heisenberg | 31.0 | Physics | 1932 |
| Carl Anderson | 31.0 | Physics | 1936 |
| Paul Dirac | 31.0 | Physics | 1933 |
| Rudolf Mössbauer | 32.0 | Physics | 1961 |
| Tawakkol Karman | 32.0 | Peace | 2011 |
| Mairead Corrigan | 32.0 | Peace | 1976 |

+   1. 关于为女性教育而进行的活动，我建议进一步阅读马拉拉鼓舞人心的故事。

既然我们的日期字段已经是可操作的形式了，让我们看看完整的 `clean_data` 函数，它总结了本章的清理工作。

### 完整的 clean_data 函数

对于像抓取的维基百科数据集这样手动编辑的数据，不太可能在第一遍就捕获所有错误。因此，可以预期在数据探索阶段会发现一些错误。尽管如此，我们的诺贝尔奖数据集看起来非常可用。我们将宣布它已经足够干净，本章的任务完成。示例 9-4 展示了我们为实现这一清理成果所采取的步骤。



#### 示例 9-4. 完整的诺贝尔奖数据集清洗函数

```python
def clean_data(df):
    df = df.replace('', np.nan)
    df_born_in = df[df.born_in.notnull()]  # ❶
    df = df[df.born_in.isnull()]
    df = df.drop('born_in', axis=1)
    df.drop(df[df.year == 1809].index, inplace=True)
    df = df[~(df.name == 'Marie Curie')]
    df.loc[(df.name == 'Marie Sk\u0142odowska-Curie') &\
           (df.year == 1911), 'country'] = 'France'
    df = df[~((df.name == 'Sidney Altman') & (df.year == 1990))]
    df = df.reindex(np.random.permutation(df.index))
    df = df.drop_duplicates(['name', 'year'])  # ❷
    df = df.sort_index()
    df.loc[df.name == 'Alexis Carrel', 'category'] =\
         'Physiology or Medicine'
    df.loc[df.name == 'Ragnar Granit', 'gender'] = 'male'
    df = df[df.gender.notnull()] # remove institutional prizes
    df.loc[df.name == 'Hiroshi Amano', 'date_of_birth'] =\
         '11 September 1960'
    df.date_of_birth = pd.to_datetime(df.date_of_birth)  # ❸
    df.date_of_death = pd.to_datetime(df.date_of_death,\
                                      errors='coerce')
    df['award_age'] = df.year - pd.DatetimeIndex(df.date_of_birth)\
         .year
    return df, df_born_in  # ❹
```

# 包含具有 `born_in` 字段的行的 DataFrame。

# 在随机化行顺序后，从 DataFrame 中移除重复项。

# 将日期列转换为实用的 datetime64 数据类型。

# 我们返回一个删除了 `born_in` 字段的 DataFrame；这些数据将在下一章中提供一个有趣的可视化。

### 添加 `born_in` 列

在清洗获奖者 DataFrame 时，我们移除了 `born_in` 列（参见第 222 页的“删除行”）。正如我们将在下一章看到的，这一列包含一些有趣的数据，这些数据可以与获奖者的国家（获奖来源国）相关联，从而讲述一两个有趣的故事。`clean_data` 函数将 `born_in` 数据作为 DataFrame 返回。让我们看看如何将这些数据添加到我们刚刚清洗过的 DataFrame 中。首先，我们将读取原始的、未清洗的数据集，并应用我们的数据清洗函数：

```python
df = pd.read_json(open('data/nobel_winners_dirty.json'))
df_clean, df_born_in = clean_data(df)
```

现在我们将通过删除星号、去除任何空白字符，然后按姓名删除任何重复行来清理 df_born_in DataFrame 的名称字段。最后，我们将 DataFrame 的索引设置为其名称列：

```python
# 清理名称列：'* Aaron Klug' -> 'Aaron Klug'
df_born_in.name = df_born_in.name.str.replace('*', '', regex=False)
df_born_in.name = df_born_in.name.str.strip()
df_born_in.drop_duplicates(subset=['name'], inplace=True)
df_born_in.set_index('name', inplace=True)
```

我们现在有了一个可以通过名称查询的 df_born_in DataFrame：

```
In: df_born_in['Eugene Wigner']
Out:
born_in                                        Hungary
category                                     Physics
...
year                                             1963
Name: Eugene Wigner, dtype: object
```

现在我们将编写一个小的 Python 函数，该函数通过 df_born_in DataFrame 的姓名返回 `born_in` 字段（如果存在），否则返回 NumPy 的 nan：

```python
def get_born_in(name):
    try:
        born_in = df_born_in.loc[name]['born_in']
        # 我们将打印出这些行作为完整性检查
        print('name: %s, born in: %s'%(name, born_in))
    except:
        born_in = np.nan
    return born_in
```

我们现在可以通过对每一行应用此 `get_born_in` 函数，使用姓名字段，来为主 DataFrame 创建一个 `born_in` 列：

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

最后，让我们确保已成功将 `born_in` 列添加到我们的 DataFrame 中：

```
In: df_wbi.info()
Out:
<class 'pandas.core.frame.DataFrame'>
Int64Index: 858 entries, 4 to 1051
Data columns (total 13 columns):
 #   Column            Non-Null Count  Dtype
---  ------            --------------  -----
 0   category          858 non-null    object
...
12  born_in           102 non-null    object
dtypes: datetime64[ns](2), int64(2), object(9)
memory usage: 93.8+ KB
```

请注意，如果我们的诺贝尔奖得主中没有重复的姓名，我们可以通过简单地将 df 和 *df_born_in* 的索引设置为 *name* 来创建 *born_in* 列，并直接创建该列：

```
# 如果我们的索引中有重复的姓名，这将无法工作
In: df_wbi['born_in'] = df_born_in.born_in
Out:
...
**ValueError**: cannot reindex from a duplicate axis
```

`apply` 的使用对于大型数据集可能效率不高，但它提供了一种非常灵活的方式，基于现有列创建新列。

## 合并 DataFrame

此时，我们还可以创建一个合并的数据库，包含我们清洗后的获奖者数据以及我们在第 173 页“使用管道抓取文本和图像”中抓取的图像和传记数据集。这将提供一个很好的机会来演示 pandas 合并 DataFrame 的能力。以下代码展示了如何合并 df_clean 和传记数据集：

```python
# 将 Scrapy 传记数据读入 DataFrame
df_winners_bios = pd.read_json(\
    open('data/scrapy_nwinners_minibio.json'))

df_clean_bios = pd.merge(df_wbi, df_winners_bios,\
    how='outer', on='link')  # ❶
```

# ❶ **pandas 的 merge** 接受两个 DataFrame 并基于共享列名（本例中为 *link*）合并它们。*how* 参数指定如何确定要包含在结果表中的键，其工作方式与 SQL 连接相同。在本例中，*outer* 指定 FULL_OUTER_JOIN。

合并两个 DataFrame 会导致合并数据集中出现冗余，行数超过 858 个获奖行：

```
df_clean_bios.count()
Out:
award_age          1023
category           1023
...
bio_image           978
mini_bio           1086
```

我们可以轻松地通过使用 `drop_duplicates` 移除任何共享链接和年份字段的行来删除这些冗余行，首先删除任何没有名称字段的行：

```python
df_clean_bios = df_clean_bios[~df_clean_bios.name.isnull()]\
.drop_duplicates(subset=['link', 'year'])
```

快速计数显示，我们现在有正确数量的获奖者，其中 770 人有图像，除一人外所有人的 `mini_bio` 都完整：

```
df_clean_bios.count()
award_age               858
category                858
...
born_in                 102
bio_image               770
mini_bio                857
dtype: int64
```

在我们清洗数据集时，让我们看看哪位获奖者缺少 `mini_bio` 字段：

```
df_clean_bios[df_clean_bios.mini_bio.isnull()]
Out:
...
                                              link            name  \
229  http://en.wikipedia.org/wiki/L%C3%AA_%C3...     Lê Đức Thọ   
...
```

结果发现是越南和平奖得主黎德寿的维基百科链接创建时存在 Unicode 错误。这可以手动纠正。

`df_clean_bios` DataFrame 包含一个从维基百科抓取的图像 URL 数组。我们不会使用这些，如果要将它们保存到 SQL，需要转换为 JSON。让我们删除 `image_urls` 列，使我们的数据集尽可能简洁：

```python
df_clean_bios.drop('image_urls', axis=1, inplace=True)
```

现在我们的数据集已经清洗和精简完毕，让我们以几种方便的格式保存它。

## 保存清洗后的数据集

现在我们有了即将使用 pandas 进行探索所需的数据集，让我们将它们保存为数据可视化中普遍存在的两种格式：SQL 和 JSON。

首先，我们将使用 pandas 方便的 `to_json` 方法，将包含 `born_in` 字段和合并传记的清洗后 DataFrame 保存为 JSON 文件：

```python
df_clean_bios.to_json('data/nobel_winners_cleaned.json',\
                        orient='records', date_format='iso')
```

# ❶ 我们将 orient 参数设置为 records 以存储行对象数组，并指定 'iso' 作为日期格式的字符串编码。

让我们将清洗后 DataFrame 的副本保存到本地 *data* 目录中的 SQLite nobel_prize 数据库中。我们将用它来演示第 13 章中基于 Flask 的 REST Web API。三行 Python 代码和 DataFrame 的 `to_sql` 方法就能简洁地完成这项工作（更多细节请参见第 204 页的“SQL”）：

```python
import sqlalchemy

engine = sqlalchemy.create_engine(\
    'sqlite:///data/nobel_winners_clean.db')
df_clean_bios.to_sql('winners', engine, if_exists='replace')
```

让我们通过将内容读回 DataFrame 来确保我们已成功创建数据库：

```
df_read_sql = pd.read_sql('winners', engine)
df_read_sql.info()
Out:
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 858 entries, 0 to 857
Data columns (total 16 columns):
 #   Column         Non-Null Count  Dtype         
---  --------------  --------------  ---------        
 0   index           858 non-null    int64          
 1   category        858 non-null    object         
 2   country         858 non-null    object         
 3   date_of_birth   858 non-null    datetime64[ns] 
[...]
14   bio_image       770 non-null    object         
15   mini_bio        857 non-null    object         
dtypes: datetime64[ns](2), float64(2), int64(1), object(11)
memory usage: 107.4+ KB
```

随着清洗后的数据存入数据库，我们已准备好在下一章开始探索它。

## 总结

在本章中，你学习了如何清洗一个相当混乱的数据集，生成的数据将更便于探索和处理。在此过程中，引入了多个新的 pandas 方法和技术，以扩展上一章对基本 pandas 的介绍。



在下一章中，我们将利用新构建的数据集，开始了解诺贝尔奖得主、他们的国家、性别、年龄，以及我们能发现的任何有趣的关联（或缺乏关联的情况）。

## 第十章

## 使用 Matplotlib 进行数据可视化

作为一名数据可视化师，要深入理解数据，最好的方法之一就是交互式地可视化它，利用各种已发展起来的图表和绘图来总结和优化数据集。传统上，这种探索性阶段的成果会以静态图形的形式呈现，但越来越多地被用于构建更引人入胜的交互式网页图表，例如你可能见过的酷炫 D3 可视化（我们将在第五部分构建其中一个）。

Python 的 Matplotlib 及其扩展库家族（例如专注于统计可视化的 seaborn）构成了一个成熟且高度可定制的绘图生态系统。Matplotlib 绘图可以被 IPython（Qt 和 notebook 版本）交互式地使用，提供了一种非常强大且直观的方式来发现数据中的有趣点。在本章中，我们将介绍 Matplotlib 及其优秀扩展之一——seaborn。

### pyplot 与面向对象的 Matplotlib

Matplotlib 可能会让人感到非常困惑，尤其是当你随意浏览网上的示例时。主要的复杂因素在于创建绘图有两种主要方式，它们足够相似以至于容易混淆，但又足够不同以至于会导致许多令人沮丧的错误。第一种方式使用全局状态机直接与 Matplotlib 的 pyplot 模块交互。第二种面向对象的方法则使用更熟悉的图形和坐标轴类的概念，提供一种编程替代方案。我将在后续章节中阐明它们的区别，但作为一条粗略的经验法则，如果你正在交互式地处理单个绘图，pyplot 的全局状态是一个方便的捷径。对于所有其他情况，使用面向对象的方法显式地声明你的图形和坐标轴是更合理的。

### 启动交互式会话

我们将使用 Jupyter notebook 进行交互式可视化。使用以下命令启动会话：

```
$ jupyter notebook
```

然后，你可以在 IPython 会话中使用一个 Matplotlib 魔法命令来启用交互式 Matplotlib。单独使用 `%matplotlib` 会使用默认的 GUI 后端来创建绘图窗口，但你可以直接指定后端。以下命令应该适用于标准和 Qt 控制台 IPython：¹

```
%matplotlib [qt | osx | wx ...]
```

要在 notebook 或 Qt 控制台中获取内联图形，你可以使用 `inline` 指令。请注意，使用内联绘图时，你无法在创建后修改它们，这与独立的 Matplotlib 窗口不同：

```
%matplotlib inline
```

无论你是交互式地使用 Matplotlib 还是在 Python 程序中使用，你都会使用类似的导入语句：

```
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
```

你会发现许多 Matplotlib 示例使用 `pylab`。`pylab` 是一个便捷模块，它在单一命名空间中批量导入 `matplotlib.pyplot`（用于绘图）和 `NumPy`。`pylab` 现在基本上已被弃用，即使没有弃用，我仍然建议避免使用这个命名空间，而是显式地分别导入 `pyplot` 和 `numpy`。

虽然 NumPy 和 pandas 不是强制性的，但 Matplotlib 设计上与它们配合得很好，可以处理 NumPy 数组，以及间接地处理 pandas Series。

创建内联绘图的能力对于愉快地与 Matplotlib 交互至关重要，我们在 IPython 中通过以下“魔法”² 指令来实现这一点：

```
In [0]: %matplotlib inline
```

¹ 如果启动 GUI 会话时出错，请尝试更改后端设置（例如，如果使用 macOS 且 `%matplotlib qt` 不起作用，请尝试 `%matplotlib osx`）。
² IPython 有大量此类函数，为原生 Python 解释器提供了一系列有用的额外功能。请在 IPython 网站上查看它们。

你的 Matplotlib 绘图现在将被插入到你的 IPython 工作流中。这适用于 Qt 和 notebook 版本。在 notebook 中，绘图被合并到活动单元格中。

### 修改绘图

在内联模式下，Jupyter notebook 单元格或（多行）输入运行后，绘图上下文会被刷新。这意味着你无法使用 `gcf`（获取当前图形）方法修改来自先前单元格或输入的绘图，而必须在一个新的输入/单元格中重复所有绘图命令并添加任何修改。

### 使用 pyplot 的全局状态进行交互式绘图

`pyplot` 模块提供了一个你可以交互式操作的全局状态。<sup>3</sup> 这旨在用于交互式数据探索，当你创建简单绘图（通常包含单个图形）时效果最佳。`pyplot` 很方便，你将看到的许多示例都使用它，但对于更复杂的绘图，Matplotlib 的面向对象 API（我们稍后将介绍）则显得更得心应手。在演示全局绘图的使用之前，让我们创建一些随机数据来显示，这得益于 pandas 实用的 `period_range` 方法：

```
from datetime import datetime

x = pd.period_range(datetime.now(), periods=200, freq='d') ❶
x = x.to_timestamp().to_pydatetime() ❷
y = np.random.randn(200, 3).cumsum(0) ❸
```

- ❶ 创建一个包含 200 个日（d）元素的 pandas 日期时间索引，从当前时间（datetime.now()）开始。
- ❷ 将日期时间索引转换为 Python 日期时间。
- ❸ 创建三个 200 元素的随机数组，沿 0 轴累加求和。

我们现在有一个包含 200 个时间槽的 y 轴，以及三个用于补充 x 值的随机数组。它们作为独立参数传递给（折线）`plot` 方法：

```
plt.plot(x, y)
```

这给出了图 10-1 中显示的并非特别鼓舞人心的图表。注意 Matplotlib 如何自然地处理多维 NumPy 行数组。

³ 这是受 MATLAB 启发。

图 10-1. 默认折线图

尽管 Matplotlib 的默认设置普遍认为并不理想，但它的优势之一在于你可以进行大量的定制。这就是为什么有一个丰富的图表库生态系统，它们用更好的默认设置、更具吸引力的配色方案等对 Matplotlib 进行了封装。让我们通过使用原生 Matplotlib 来定制我们的默认绘图，来看看其中一些定制功能的实际效果。

### 配置 Matplotlib

Matplotlib 提供了广泛的配置，可以在 `matplotlibrc` 文件中或通过类似字典的 `rcParams` 变量动态指定。这里我们更改绘图线条的宽度和默认颜色：

```
import matplotlib as mpl
mpl.rcParams['lines.linewidth'] = 2
mpl.rcParams['lines.color'] = 'r'  # red
```

你可以在主网站上找到一个示例 `matplotlibrc` 文件。

除了使用 `rcParams` 变量，你还可以使用 `gcf`（获取当前图形）方法来获取当前活动的图形并直接操作它。

让我们看一个配置的小例子，设置当前图形的大小。

#### 设置图形大小

如果你的绘图默认可读性较差或宽高比不佳，你可能需要更改其大小。默认情况下，Matplotlib 使用英寸作为其绘图尺寸单位。考虑到 Matplotlib 可以保存到多种后端（通常基于矢量图形），这是合理的。这里我们展示两种使用 pyplot 将图形大小设置为 8x4 英寸的方法，使用 `rcParams` 和 `gcf`：

```
# 两种设置图形大小为 8x4 英寸的方法
plt.rcParams['figure.figsize'] = (8,4)
plt.gcf().set_size_inches(8, 4)
```

### 点，而非像素

Matplotlib 使用点（points）而非像素（pixels）来度量其图形的大小。这是印刷品出版物公认的度量标准，Matplotlib 用于生成印刷质量的图像。

默认情况下，一个点大约是 1/72 英寸宽，但 Matplotlib 允许你通过更改任何生成图形的每英寸点数（dpi）来调整这一点。这个数值越高，图像质量越好。对于在 IPython 会话中交互式显示的内联图形，分辨率通常是用于生成绘图的后端引擎的产物（例如 Qt、WxAgg、tkinter）。有关后端的解释，请参阅 Matplotlib 文档。

### 标签和图例

图 10-1 除了其他信息外，需要告诉我们这些线条代表什么。Matplotlib 有一个方便的图例框用于线条标签，与大多数 Matplotlib 功能一样，它高度可配置。为我们的三条线添加标签涉及一点间接性，因为 `plot` 方法只接受一个标签，该标签应用于生成的所有线条。有用的是，`plot` 命令会返回创建的所有 `Line2D` 对象。这些对象可以被 `legend` 方法用来设置单独的标签。

因为这个绘图将以黑白形式出现（如果你在阅读本书的印刷版），我们需要一种除默认颜色之外的区分线条的方法。使用 Matplotlib 做到这一点的最简单方法是顺序创建线条，指定 x 和 y 值以及线型。⁴ 我们的线型将设置为实线（-）、虚线（--）和点划线（-.）。注意使用 NumPy 的列索引（见图 7-1）：

⁴ 你可以在 Matplotlib 文档中找到其线型的详细信息。



### 标题与坐标轴标签

为图表添加标题和坐标轴标签非常简单：

```python
plt.title('Random trends')
plt.xlabel('Date')
plt.ylabel('Cum. sum')
```

你可以使用 figtext 方法添加一些文本。

```python
plt.figtext(0.995, 0.01,
            '© Acme designs 2022',
            ha='right', va='bottom')
```

-   1. 文本相对于图表尺寸的位置。
-   2. 水平（ha）和垂直（va）对齐方式。

完整的代码见示例 10-1，生成的图表如图 10-2 所示。

#### 示例 10-1. 自定义折线图

```python
plots = plt.plot(x, y[:,0], '-', x, y[:,1], '--', x, y[:,2], '.')
plt.legend(plots, ('foo', 'bar', 'baz'),
           loc='best',
           framealpha=0.5,
           prop={'size':'small', 'family':'monospace'})
```

-   1. 设置我们三个绘图的标签。
-   2. 使用最佳位置应可避免遮挡线条。
-   3. 设置图例的透明度。
-   4. 此处我们调整图例的字体属性。

```python
plt.gcf().set_size_inches(8, 4)
plt.title('Random trends')
plt.xlabel('Date')
plt.ylabel('Cum. sum')
plt.grid(True) ❶
plt.figtext(0.995, 0.01, '© Acme Designs 2021',
            ha='right', va='bottom')
plt.tight_layout() ❷
```

-   ❶ 这将为图表添加虚线网格，标记坐标轴刻度。
-   ❷ `tight_layout` 方法应能保证你所有的绘图元素都在图表框内。否则，你可能会发现刻度标签或图例被截断。

![](img/7a5d604429eaae7a8d5d0e870901869a_286_0.png)

图 10-2. 自定义折线图

我们在示例 10-1 中使用了 `tight_layout` 方法，以防止绘图元素被遮挡或截断。众所周知，`tight_layout` 在某些系统（特别是 macOS）上会引起问题。如果你遇到任何问题，这个 issue 讨论串可能会有所帮助。目前，最好的建议是在当前图表上使用 `set_tight_layout` 方法：

```python
plt.gcf().set_tight_layout(True)
```

### 保存你的图表

Matplotlib 的一个突出优势在于保存你的绘图，它提供了多种输出格式。^7 可用的格式取决于可用的后端，但通常支持 PNG、PDF、PS、EPS 和 SVG。PNG 代表便携式网络图形，是分发网络图像最流行的格式。其他格式是基于矢量的，可以平滑缩放而不会出现像素化伪影。对于高质量的打印工作，这可能正是你想要的。

保存同样简单：

```python
plt.tight_layout() # force plot into figure dimensions
plt.savefig('mpl_3lines_custom.svg')
```

你可以使用 format="svg" 显式设置格式，但 Matplotlib 能识别 .svg 后缀。为避免标签被截断，请使用 tight_layout 方法。^8

## 图表与面向对象的 Matplotlib

如前所述，交互式地操作 pyplot 的全局状态对于快速数据勾勒和单图绘制非常有效。然而，如果你想对图表有更多控制，Matplotlib 的 figure 和 axes 面向对象（OO）方法是可行之道。你看到的大多数更高级的绘图演示都是这样完成的。

本质上，在面向对象的 Matplotlib 中，我们处理的是一个 figure，你可以将其视为一个绘图画布，其中嵌入了一个或多个 axes（或绘图）。figure 和 axes 都有可以独立指定的属性。从这个意义上说，前面讨论的交互式 pyplot 路径是在一个全局 figure 的单个 axes 上进行绘图。

我们可以使用 pyplot 的 figure 方法创建一个图表：

```python
fig = plt.figure(
    figsize=(8, 4), # 图表尺寸，单位为英寸
    dpi=200, # 每英寸点数
    tight_layout=True, # 将 axes、标签等适配到画布
    linewidth=1, edgecolor='r' # 1 像素宽，红色边框
    )
```

如你所见，图表与全局 pyplot 模块共享一部分属性。这些属性可以在创建图表时设置，也可以通过类似的方法设置（例如，`fig.text()` 与 `plt.fig_text()` 相对）。每个图表可以有多个 axes，每个 axes 都类似于单一的全局绘图状态，但其显著优势在于一个图表上可以存在多个 axes，每个 axes 具有独立的属性。

### Axes 与子图

`figure.add_axes` 方法允许精确控制 axes 在图表内的位置（例如，使你能够在主图中嵌入一个较小的绘图）。绘图元素的定位使用 0 → 1 的坐标系，其中 1 表示图表的宽度或高度。你可以使用四元素列表或元组来指定位置，以设置左下角和右上角的边界：

```python
# h = 高度, w = 宽度
fig.add_axes([0.2, 0.2, #[底部(h*0.2), 左侧(w*0.2),
                    0.8, 0.8])# 顶部(h*0.8), 右侧(w*0.8)]
```

示例 10-2 展示了使用我们的随机测试数据，将较小的 axes 插入较大 axes 所需的代码。结果如图 10-3 所示。

#### 示例 10-2. 使用 figure.add_axes 插入绘图

```python
fig = plt.figure(figsize=(8,4))
# --- 主 Axes
ax = fig.add_axes([0.1, 0.1, 0.8, 0.8])
ax.set_title('Main Axes with Insert Child Axes')
ax.plot(x, y[:,0]) ⚫
ax.set_xlabel('Date')
ax.set_ylabel('Cum. sum')
# --- 插入的 Axes
ax = fig.add_axes([0.15, 0.15, 0.3, 0.3])
ax.plot(x, y[:,1], color='g') # 'g' 代表绿色
ax.set_xticks([]); ⚫
```

-   ⚫ 这选择我们随机 NumPy y 数据的第一列。
-   ⚫ 从我们嵌入的绘图中移除 x 刻度和标签。

虽然 add_axes 为我们微调图表外观提供了很大的空间，但大多数时候，Matplotlib 内置的网格布局系统让事情变得简单得多。^9 最简单的选择是使用 `figure.subplots`，它允许你指定相同大小绘图的行-列布局。如果你想使用不同大小绘图的网格，`gridspec` 模块是你的首选。

![](img/7a5d604429eaae7a8d5d0e870901869a_289_0.png)

图 10-3. 使用 figure.add_axes 插入的绘图

不带参数调用 `subplots` 会返回一个带有单个 axes 的图表。这在使用上最接近第 245 页“使用 pyplot 的全局状态进行交互式绘图”中所示的 pyplot 状态机。示例 10-3 展示了与示例 10-1 中 pyplot 演示等效的图表和 axes，生成的图表如图 10-2 所示。注意 figure 和 axes “setter” 方法的使用。

#### 示例 10-3. 使用单个 figure 和 axes 进行绘图

```python
figure, ax = plt.subplots()
plots = ax.plot(x, y, label='')
figure.set_size_inches(8, 4)
ax.legend(plots, ('foo', 'bar', 'baz'), loc='best', framealpha=0.25,
          prop={'size':'small', 'family':'monospace'})
ax.set_title('Random trends')
ax.set_xlabel('Date')
ax.set_ylabel('Cum. sum')
ax.grid(True)
figure.text(0.995, 0.01, '© Acme Designs 2022',
            ha='right', va='bottom')
figure.tight_layout()
```

使用行数（nrows）和列数（ncols）参数调用 `subplots`（如示例 10-4 所示）允许多个绘图放置在网格布局上（结果见图 10-4）。调用 `subplots` 返回 figure 和一个 axes 数组，按行-列顺序排列。在示例中，我们指定了一个列，因此 axes 是三个堆叠 axes 的单个数组。

#### 示例 10-4. 使用 subplots

```python
fig, axes = plt.subplots(
                nrows=3, ncols=1, ①
                sharex=True, sharey=True, ②
                figsize=(8, 8))
labelled_data = zip(y.transpose(), ③
                ('foo', 'bar', 'baz'), ('b', 'g', 'r'))
fig.suptitle('Three Random Trends', fontsize=16)
for i, ld in enumerate(labelled_data):
    ax = axes[i]
    ax.plot(x, ld[0], label=ld[1], color=ld[2])
    ax.set_ylabel('Cum. sum')
    ax.legend(loc='upper left', framealpha=0.5,
              prop={'size':'small'})
axes[-1].set_xlabel('Date') ④
```

-   ① 指定一个三行一列的子图网格。
-   ② 我们希望共享 x 轴和 y 轴，并自动调整范围以便于比较。
-   ③ 将 y 转置为行-列形式，并将线条数据、标签和线条颜色打包在一起。
-   ④ 为共享的 x 轴中的最后一个添加标签。



我们利用Python便捷的`zip`方法，通过行数据生成三个字典。`zip`接收长度为*n*的列表或元组，并返回*n*个列表，这些列表通过按顺序匹配元素形成：

```
letters = ['a', 'b']
numbers = [1, 2]
zip(letters, numbers)
Out:
[('a', 1), ('b', 2)]
```

在for循环中，我们使用`enumerate`提供一个索引`i`，利用这个索引按行选择坐标轴，并使用我们打包好的`labelled_data`来提供绘图属性。

注意在示例10-4(2)中`subplots`调用中指定的共享x轴和y轴。这使得三个图表的比较变得容易，特别是在现在已标准化的y轴上。为了避免重复的x标签，我们只在最后一行调用`set_xlabel`，利用Python方便的负索引。

既然我们已经介绍了IPython和Matplotlib进行交互的两种方式——使用全局状态（通过`plt`访问）和面向对象的API，接下来让我们看看一些你将用于探索数据集的常见图表类型。

## 图表类型

除了刚才演示的折线图，Matplotlib还提供了多种图表类型。我现在将演示一些在探索性数据可视化中常用的图表。

## 柱状图

朴素的柱状图是许多视觉数据探索的基础。与大多数Matplotlib图表一样，它有很大程度的可定制性。我们现在将介绍几个变体，让你了解其要点。

示例10-5中的代码生成了图10-5中的柱状图。注意你必须指定自己的柱子和标签位置。这种灵活性深受Matplotlib核心用户的喜爱，并且很容易掌握。尽管如此，这可能会变得繁琐。在这里编写一些辅助方法是很简单的，而且有许多库对Matplotlib进行了封装，使其更加用户友好。正如我们将在第11章看到的，pandas内置的基于Matplotlib的绘图使用起来要简单得多。

> 示例10-5. 一个简单的柱状图

```
labels = ["Physics", "Chemistry", "Literature", "Peace"]
foo_data = [3, 6, 10, 4]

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

这里我们创建了中间的柱子位置，它们相隔两个`bar_width`。

② 为了演示，我们硬编码了x值——通常你需要动态计算范围。

③ 这将刻度标签放置在柱子的中间。

多组柱状图特别有用。在示例10-6中，我们添加了更多国家数据（一个虚构的Barland），并使用`subplots`方法生成分组柱状图（见图10-6）。我们再次手动指定柱子位置，添加了两组柱子——这次使用`ax.bar`。注意我们的坐标轴的x极限会自动按0.5的增量进行合理的重新缩放：

```
ax.get_xlim()
# Out: (-0.5, 3.5)
```

如果自动缩放没有达到预期效果，请使用相应的setter方法（本例中是`set_xlim`）。

> 示例10-6. 创建分组柱状图

```
labels = ["Physics", "Chemistry", "Literature", "Peace"]
foo_data = [3, 6, 10, 4]
bar_data = [8, 3, 6, 1]

fig, ax = plt.subplots(figsize=(8, 4))
bar_width = 0.4 ①
xlocs = np.arange(len(foo_data))
ax.bar(xlocs-bar_width, foo_data, bar_width,
       color='#fde0bc', label='Fooland') ②
ax.bar(xlocs, bar_data, bar_width, color='peru', label='Barland')

#--- 刻度、标签、网格和标题
ax.set_yticks(range(12))
ax.set_xticks(ticks=range(len(foo_data)))
ax.set_xticklabels(labels)
ax.yaxis.grid(True)
ax.legend(loc='best')
ax.set_ylabel('Number of prizes')
fig.suptitle('Prizes by country')
fig.tight_layout(pad=2) ③
fig.savefig('mpl_barchart_multi.png', dpi=200) ④
```

+   1. 我们的两组柱子总宽度为1，这个柱子宽度提供了0.1的柱子间距。
2. Matplotlib支持标准HTML颜色，接受十六进制值或名称。
3. 我们使用`pad`参数指定图形周围的填充，以字体大小的分数表示。
4. 这将以每英寸200点的高分辨率保存图形。

使用水平条形图通常很有用，特别是当有很多条形图时，和/或当你使用刻度标签时，如果放置在同一行，它们可能会互相干扰。将图10-6翻转过来很容易，只需将`bar`方法替换为其水平对应方法`barh`，并交换轴标签和极限即可（参见示例10-7和生成的图表图10-7）。

> 示例10-7. 将示例10-6转换为水平条形图

```
# ...
ylocs = np.arange(len(foo_data))
ax.barh(ylocs-bar_width, foo_data, bar_width, color='#fde0bc',
        label='Fooland') ①
ax.barh(ylocs, bar_data, bar_width, color='peru', label='Barland')
# --- 标签、网格和标题，然后保存
ax.set_xticks(range(12)) ②
ax.set_yticks(ticks=ylocs-bar_width/2)
ax.set_yticklabels(labels)
ax.xaxis.grid(True)
ax.legend(loc='best')
ax.set_xlabel('Number of prizes')
# ...
```

① 为了创建水平条形图，我们使用`barh`代替`bar`。

② 水平图表需要交换水平和垂直轴。

*图10-7. 将柱子侧放*

在Matplotlib中实现堆叠条形图很容易。¹⁰ 示例10-8将图10-6转换为堆叠形式；图10-8展示了结果。技巧是使用`bar`的`bottom`参数，将后面柱子的底部设置为前一组柱子的顶部。

¹⁰ 堆叠条形图是否是理解数据组的特别好的方式，这一点值得商榷。参见Solomon Messing的博客，其中有一篇很好的讨论和一个“良好”使用的例子。

> 示例10-8. 将示例10-6转换为堆叠条形图

```
# ...
bar_width = 0.8
xlocs = np.arange(len(foo_data))
ax.bar(xlocs, foo_data, bar_width, color='#fde0bc',
       label='Fooland')
ax.bar(xlocs, bar_data, bar_width, color='peru',
       label='Barland', bottom=foo_data)
# --- 标签、网格和标题，然后保存
ax.set_yticks(range(18))
ax.set_xticks(ticks=xlocs)
ax.set_xticklabels(labels)
# ...
```

1. `foo_data`和`bar_data`柱子组共享相同的x位置。

2. `bar_data`组的底部是`foo_data`的顶部，从而形成堆叠条形图。

## 散点图

另一个有用的图表是散点图，它接受点的二维数组，并提供点大小、颜色等选项。

示例10-9展示了快速绘制散点图的代码，使用Matplotlib自动缩放x和y极限。我们通过添加正态分布的随机数（sigma为10）创建了一条带噪声的线。图10-9展示了生成的图表。

> 示例10-9. 一个简单的散点图

```
num_points = 100
gradient = 0.5
x = np.array(range(num_points))
y = np.random.randn(num_points) * 10 + x*gradient ❶
fig, ax = plt.subplots(figsize=(8, 4))
ax.scatter(x, y) ❷

fig.suptitle('A Simple Scatterplot')
```

❶ `randn`给出正态分布的随机数，我们将其缩放到0到10之间，然后添加一个依赖于x的值。

❷ 同等大小的`x`和`y`数组提供点的坐标。

我们可以通过传递标记大小数组和颜色索引到当前默认的颜色映射来调整各个点的大小和颜色。需要注意的一点（可能令人困惑）是我们指定的是标记边界框的面积，而不是圆的直径。这意味着如果我们想让点的圆的直径加倍，我们必须将大小增加四倍。<sup>11</sup> 在示例10-10中，我们向简单的散点图添加了大小和颜色信息，生成了图10-10。

<sup>11</sup> 设置标记大小（而不是宽度或半径）实际上是一个很好的默认设置，使其与我们要反映的任何值成比例。



### 示例 10-10. 调整点大小和颜色

```python
num_points = 100
gradient = 0.5
x = np.array(range(num_points))
y = np.random.randn(num_points) * 10 + x*gradient
fig, ax = plt.subplots(figsize=(8, 4))
colors = np.random.rand(num_points) ❶
size = np.pi * (2 + np.random.rand(num_points) * 8) ** 2 ❷
ax.scatter(x, y, s=size, c=colors, alpha=0.5) ❸
fig.suptitle('Scatterplot with Color and Size Specified')
```

❶ 这为默认的颜色映射表生成了100个介于0和1之间的随机颜色值。

❷ 我们使用幂运算符 ** 对介于2到10之间的值进行平方，这是我们标记点的宽度范围。

❸ 我们使用 alpha 参数使标记点半透明。

![](img/7a5d604429eaae7a8d5d0e870901869a_298_0.png)

> **Matplotlib 颜色映射表**
> Matplotlib 拥有种类繁多的颜色映射表，选择不同的映射表可以显著提升你的可视化质量。详情请参阅[颜色映射表文档](https://matplotlib.org/stable/users/explain/colors/colormaps.html)。

### 添加回归线

回归线是两个变量之间相关性的简单预测模型，在本例中是散点图的 x 和 y 坐标。该直线本质上是穿过图中各点的最佳拟合线，将其添加到散点图中是一种有用的数据可视化技术，也是展示 Matplotlib 和 NumPy 交互性的好方法。

在示例 10-11 中，NumPy 非常有用的 `polyfit` 函数被用来为 x 和 y 数组定义的点生成最佳拟合线的梯度和常数。然后，我们在与散点图相同的坐标轴上绘制这条线（参见图 10-11）。

#### 示例 10-11. 带有回归线的散点图

```python
num_points = 100
gradient = 0.5
x = np.array(range(num_points))
y = np.random.randn(num_points) * 10 + x*gradient
fig, ax = plt.subplots(figsize=(8, 4))
ax.scatter(x, y)
m, c = np.polyfit(x, y, 1) ①
ax.plot(x, m*x + c) ②
fig.suptitle('Scatterplot With Regression-line')
```

① 我们使用 NumPy 的一维 `polyfit` 来获取穿过我们随机点的最佳拟合线的梯度 (m) 和常数 (c)。
② 使用梯度和常数在散点图的坐标轴上绘制一条线 (y = mx + c)。

![](img/7a5d604429eaae7a8d5d0e870901869a_299_0.png)

图 10-11. 带有回归线的散点图

在进行线性回归时，绘制置信区间通常是个好主意。这可以让我们了解基于点的数量和分布，直线拟合的可靠程度。置信区间可以通过 Matplotlib 和 NumPy 实现，但过程有些繁琐。幸运的是，有一个建立在 Matplotlib 之上的库，它为数据分析和可视化提供了额外的、专门的函数，并且在许多人看来，它的外观比 Matplotlib 的默认设置要好得多。这个库就是 seaborn，我们现在将简要了解一下它。

## seaborn

有许多库将 Matplotlib 强大的绘图功能封装在更用户友好的外壳中[^12]，并且对于我们这些数据可视化者来说同样重要的是，它们能与 pandas 良好协作。

Bokeh 是一个面向 Web 的交互式可视化库，它生成浏览器渲染的输出，因此能与 IPython notebook 很好地协作。这是一个伟大的成就，其设计哲学与 D3 类似。[^13]

但对于那种必要的交互式、探索性数据可视化，我推荐使用 seaborn。seaborn 扩展了 Matplotlib，提供了一些强大的统计图，并且与 PyData 技术栈集成良好，能够与 NumPy、pandas 以及 SciPy 和 statsmodels 中的统计例程良好协作。

seaborn 的一个优点是它没有隐藏 Matplotlib API，允许你使用 Matplotlib 丰富的工具来调整图表。从这个意义上说，它不是 Matplotlib 和相关技能的替代品，而是一个非常令人印象深刻的扩展。

要使用 seaborn，只需扩展你标准的 Matplotlib 导入即可：

```python
import numpy as np
import pandas as pd
import seaborn as sns  # 依赖于 matplotlib
import matplotlib as mpl
import matplotlib.pyplot as plt
```

> [^12]: 人们普遍认为 Matplotlib 的默认设置并不理想，改进它们是任何封装库都能轻松实现的胜利。
>
> [^13]: D3 和 Bokeh 都向经典的可视化著作，Leland Wilkinson 的《图形的语法》(Springer) 致敬。

Matplotlib 提供了多种绘图样式，可以通过调用 `style.use` 方法并传递一个样式键来调用。让我们将当前样式设置为 seaborn 的默认样式，这将为图表提供一个微妙的灰色网格：

```python
matplotlib.style.use('seaborn')
```

你可以在 Matplotlib 文档中查看所有可用的样式及其视觉效果。

seaborn 的许多函数都设计为接受 pandas DataFrame，允许你指定例如描述二维散点的列值。让我们使用示例 10-9 中现有的 x 和 y 数组来创建一些虚拟数据：

```python
data = pd.DataFrame({'dummy x':x, 'dummy y':y})
```

我们现在拥有一些包含 x（'dummy x'）和 y（'dummy y'）列的数据。示例 10-12 演示了 seaborn 专用的线性回归图 `lmplot` 的用法，它生成了图 10-12 中的图表。请注意，对于某些 seaborn 图，要调整图形大小，我们需要传递一个以英寸为单位的大小（高度）和一个纵横比（宽/高）。还要注意 seaborn 共享 pyplot 的全局上下文。

### 示例 10-12. 使用 seaborn 的线性回归图

```python
data = pd.DataFrame({'dummy x':x, 'dummy y':y})
sns.lmplot(data=data, x='dummy x', y='dummy y',
           height=4, aspect=2)
plt.tight_layout()
plt.savefig('mpl_scatter_seaborn.png')
```

1.  x 和 y 参数指定 DataFrame `data` 中定义绘图点坐标的列名。
2.  要设置图形大小，我们提供以英寸为单位的高度和宽度/高度的纵横比。这里我们使用比例为二，以更好地适应本书的页面格式。
3.  seaborn 共享 pyplot 的全局上下文，允许你像保存 Matplotlib 图一样保存其图表。

![](img/7a5d604429eaae7a8d5d0e870901869a_302_0.png)

图 10-12. 使用 seaborn 的线性回归图

正如你对一个强调图表美观的库所期望的那样，seaborn 允许大量的视觉定制。让我们对图 10-12 的外观进行一些更改，并将置信区间调整为 68% 的标准误差估计（结果见图 10-13）：

```python
sns.lmplot(data=data, x='dummy x', y='dummy y', height=4, aspect=2,
           scatter_kws={"color": "slategray"},
           line_kws={"linewidth": 2, "linestyle":'--',
                     "color": "seagreen"},
           markers='D',
           ci=68)
```

1.  提供散点图组件的关键字参数，将点的颜色设置为石板灰色。
2.  提供线图组件的关键字参数，设置线宽和样式。
3.  使用 Matplotlib 标记代码 $D$ 将绘图标记设置为菱形。
4.  我们设置了 68% 的置信区间，即标准误差估计。

![](img/7a5d604429eaae7a8d5d0e870901869a_303_0.png)

seaborn 提供了许多超越 Matplotlib 基础功能的实用图表。让我们看看最有趣的一个：使用 seaborn 的 `FacetGrid` 绘制多维数据的反射。

## FacetGrids

通常被称为“网格”或“格架”绘图，能够在数据集的不同子集上绘制多个相同图表实例，是获得数据鸟瞰图的好方法。大量的信息可以在一个图表中呈现，并且可以快速理解不同维度之间的关系。这种技术与 Edward Tufte 普及的[小倍数](https://en.wikipedia.org/wiki/Small_multiple)图表有关。

FacetGrids 要求数据采用 pandas DataFrame 的形式（参见第 195 页的“[DataFrame](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html)”），并且采用 Hadley Wickham（ggplot2 的创建者）所称的“整洁”形式，这意味着 DataFrame 中的每一列应该是一个变量，每一行是一个观测值。

让我们使用 seaborn 的一个测试数据集 Tips[^14] 来展示 FacetGrid 的实际应用。Tips 是一个小型数据集，显示了小费在不同维度上的分布，例如星期几或顾客是否吸烟。[^15] 首先，让我们使用 `load_dataset` 方法将 Tips 数据集加载到 pandas DataFrame 中：

[^14]: seaborn 有许多便捷的数据集，你可以在 [GitHub 上找到它们](https://github.com/mwaskom/seaborn-data)。
[^15]: Tips 数据集使用“sex”作为类别，而本书中的数据集使用了“gender”。过去这两个词常被互换使用，但情况已不再如此。相关解释请参阅这篇[耶鲁大学医学院的文章](https://medicine.yale.edu/news-article/what-do-we-mean-by-sex-and-gender/)。



tips = sns.load_dataset('tips')
Out[0]:
   total_bill    tip     sex smoker  day    time  size
0       16.99   1.01  Female     No  Sun  Dinner     2
1       10.34   1.66    Male     No  Sun  Dinner     3
2       21.01   3.50    Male     No  Sun  Dinner     3
3       23.68   3.31    Male     No  Sun  Dinner     2
...

要创建一个 `FacetGrid`，我们需要指定 `tips` 数据框和一个感兴趣的列，例如顾客的吸烟状态。这一列将被用来创建我们的绘图分组。`smoker` 列中有两个类别（'smoker=Yes' 和 'smoker=No'），这意味着我们的网格图中将包含两个图表。然后，我们使用网格的 `map` 方法创建多个散点图，以展示小费金额与总账单之间的关系：

```
g = sns.FacetGrid(tips, col="smoker", height=4, aspect=1)
g.map(plt.scatter, "total_bill", "tip")
```

`map` 接收一个绘图类（在本例中是 `scatter`）和该散点图所需的两个（小费）维度。

这会生成如图 10-14 所示的两个散点图，分别对应两种吸烟状态，并展示了小费和总账单之间的相关性。

![](img/7a5d604429eaae7a8d5d0e870901869a_304_0.png)

我们可以通过指定散点图中使用的标记来引入小费数据的另一个维度。让我们为女性使用红色菱形，为男性使用蓝色方形：

```
pal = dict(Female='red', Male='blue')
g = sns.FacetGrid(tips, col="smoker",
                 hue="sex", hue_kws={"marker": ["D", "s"]},
                 palette=pal, height=4, aspect=1, )
g.map(plt.scatter, "total_bill", "tip", alpha=.4)
g.add_legend();
```

这为性别维度添加了标记颜色（hue），使用菱形（D）和方形（s）形状，并使用我们的调色板（`pal`）将其设为红色和蓝色。
你可以在 **图 10-15** 中看到生成的 `FacetGrid`。

![](img/7a5d604429eaae7a8d5d0e870901869a_305_0.png)

*图 10-15.* 使用菱形和方形标记按性别区分的散点图

我们可以使用行和列按维度创建数据的子集。结合两者，并在 `regplot` 的帮助下，可以探索五个维度：

```
pal = dict(Female='red', Male='blue')
g = sns.FacetGrid(tips, col="smoker", row="time",
                 hue="sex", hue_kws={"marker": ["D", "s"]},
                 palette=pal, height=4, aspect=1, )
g.map(sns.regplot, "total_bill", "tip", alpha=.4)
g.add_legend();
```

添加了时间行以区分午餐和晚餐。

**图 10-16** 展示了四个 `regplots`，为女性和男性色调组生成了带有置信区间的线性回归模型拟合。图表标题显示了所使用的数据子集，每行具有相同的时间和吸烟状态。

$^{16}$ `regplot` 是回归图的缩写，等同于 **示例 10-12** 中使用的 `lmplot`。后者为了方便，结合了 `regplot` 和 `FacetGrid`。

![](img/7a5d604429eaae7a8d5d0e870901869a_306_0.png)

图 10-16. 可视化五个维度

我们可以使用在示例 10-12 中见过的 `lmplot` 实现相同的效果，它封装了 `FacetGrid` 和 `regplot` 的功能以方便使用。以下代码生成图 10-16：

```
pal = dict(Female='red', Male='blue')
sns.lmplot(x="total_bill", y="tip", hue="sex",
           markers=["D", "s"],
           col="smoker", row="time", data=tips, palette=pal,
           height=4, aspect=1
           );
```

注意这里使用了 `markers` 关键字，而不是我们在 `FacetGrid` 绘图中使用的 `kws_hue` 字典。

`lmplot` 提供了一个不错的快捷方式来生成 `FacetGrid` 回归图，但 `FacetGrid` 的 `map` 允许你使用完整的 seaborn 和 Matplotlib 图表来在维度子集上创建图表。这是一项非常强大的技术，也是深入探究数据的绝佳方式。

## PairGrids

PairGrids 是另一种相当酷的 seaborn 图表类型，它提供了一种快速评估多维数据的方法。与 FacetGrids 不同，你不需要将数据集分成子集，然后通过指定的维度进行比较。在 PairGrids 中，数据集的所有维度都在一个方形网格中进行成对比较。默认情况下，所有维度都会被比较，但你可以通过在声明 PairGrid 时为 `vars` 参数提供列表来指定哪些维度被绘制。¹⁷

让我们通过使用经典的鸢尾花数据集来演示这种成对比较的实用性，该数据集展示了一个包含三种鸢尾花物种的集合的一些关键统计数据。首先，我们加载示例数据集：

```
In [0]: iris = sns.load_dataset('iris')
In [1]: iris.head()
Out[1]:
   sepal_length  sepal_width  petal_length  petal_width    species
0           5.1          3.5           1.4          0.2     setosa
1           4.9          3.0           1.4          0.2     setosa
2           4.7          3.2           1.3          0.2     setosa
...
```

为了按物种捕捉花瓣和花萼维度之间的关系，我们首先创建一个 `PairGrid` 对象，将其 `hue` 设置为物种，然后使用其映射方法在成对网格的对角线和对角线外创建图表，生成图 10-17 中的图表：

```
sns.set_theme(font_scale=1.5) ①
g = sns.PairGrid(iris, hue="species") ②
g.map_diag(plt.hist) ③
g.map_offdiag(plt.scatter) ④
g.add_legend();
```

+   ① 使用 seaborn 的 `set_theme` 方法调整字体大小（请参阅 [文档](https://seaborn.pydata.org/generated/seaborn.set_theme.html) 了解可用调整的完整列表）。
② 将标记和子栏设置为按物种着色。
③ 在网格的对角线上放置各物种维度的直方图。
④ 使用标准散点图比较对角线外的维度。

> 17 还有 `x_vars` 和 `y_vars` 参数，允许你指定非方形网格。

![](img/7a5d604429eaae7a8d5d0e870901869a_308_0.png)

正如你在图 10-17 中所看到的，仅仅几行 seaborn 代码就能创建出一套信息丰富的图表，关联不同的鸢尾花指标。这种图表被称为散点图矩阵，是在多变量数据集中寻找变量对之间线性相关性的绝佳方法。就目前而言，网格中存在冗余：例如，`sepal_width`-`petal_length` 和 `petal_length`-`sepal_width` 的图表。PairGrid 让你有机会使用主对角线上方或下方的冗余图表来提供数据的不同视角。请查看 seaborn 文档中的一些示例以获取更多信息。<sup>18</sup>

在本节中，我介绍了几种 seaborn 图表，当你在下一章探索我们的诺贝尔奖数据集时，还会看到更多图表。但 seaborn 还有许多其他非常方便且功能强大的绘图工具，主要是统计性质的。要进行进一步研究，我建议从 seaborn 主文档开始。

<sup>18</sup> 对于好奇的人，在 bl.ocks.org 网站上有一个 D3 示例，它构建了一个散点图矩阵。

有一些不错的示例、文档齐全的 API 以及一些很好的教程，应该能补充你在本章学到的内容。

## 总结

本章介绍了 Matplotlib，这是 Python 的绘图利器。它是一个庞大、成熟的库，拥有大量文档和活跃的社区。如果你心中有特定的定制需求，很可能已经有现成的例子。我建议启动一个 [Jupyter notebook](https://jupyter.org/)，用数据集动手试试。

我们看到了 seaborn 如何通过一些有用的统计方法扩展 Matplotlib，并且它拥有许多人认为更优越的美学效果。它还允许访问 Matplotlib 的图形和坐标轴内部结构，以便在需要时进行完全定制。

在下一章中，我们将使用 Matplotlib 和 pandas 来探索我们刚刚抓取和清洗的诺贝尔数据集。我们将使用本章演示的一些图表类型，并看到一些有用的新图表。

## 第 11 章
使用 pandas 探索数据

在上一章中，我们清洗了第 6 章从维基百科抓取的诺贝尔奖数据集。现在，是时候开始探索我们崭新的数据集了，寻找有趣的模式、可以讲述的故事，以及其他可能构成有趣可视化基础的内容。

首先，让我们试着清空思绪，仔细审视手头的数据，以对建议的可视化方案有一个大致的了解。示例 11-1 展示了诺贝尔数据集的形式，其中包含分类数据、时间数据和地理数据。

*示例 11-1. 我们清洗后的诺贝尔奖数据集*

```
[{
    'category': 'Physiology or Medicine',
    'date_of_birth': '8 October 1927',
    'date_of_death': '24 March 2002',
    'gender': 'male',
    'link': 'http://en.wikipedia.org/wiki/C%C3%A9sar_Milstein',
    'name': 'César Milstein',
    'country': 'Argentina',
    'place_of_birth': 'Bahía Blanca, Argentina',
    'place_of_death': 'Cambridge , England',
    'year': 1984,
    'born_in': NaN
},
...
]
```



## 开始探索

示例 11-1 中的数据提出了我们可能想要探究的诸多问题，其中包括：

- 获奖者中的性别差异
- 各国趋势（例如，哪个国家获得的经济学奖最多）
- 获奖者个人详情，例如他们获奖时的平均年龄或预期寿命
- 使用 `born_in` 和 `country` 字段追踪从出生地到归化国的地理历程

这些探究方向构成了后续章节的基础，我们将通过向数据集提问来深入探查，例如“除了玛丽·居里，还有多少女性获得了诺贝尔物理学奖？”、“人均而非绝对数量上，哪些国家获得的奖项最多？”以及“各国获奖情况是否存在历史趋势，即从旧的（科学）世界（欧洲大国）到新的（美国及新兴亚洲国家）的势力更迭？”。在开始探索之前，让我们准备好工具并加载诺贝尔奖数据集。

要开始探索，让我们从命令行启动一个 Jupyter 笔记本：

```
$ jupyter notebook
```

我们将使用魔法 matplotlib 命令来启用内联绘图：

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

现在，我们将对绘图参数以及图表的整体外观和风格进行一些调整。请确保在调整图表大小、字体等设置*之前*更改样式：

```
matplotlib.style.use('seaborn') ①

plt.rcParams['figure.figsize'] = (8, 4) ②
plt.rcParams['font.size'] = '14'
```

① 我们将为图表使用 seaborn 主题，它可能比 Matplotlib 的默认主题更具吸引力。

② 将默认绘图大小设置为八英寸宽，四英寸高。

在第 9 章末尾，我们将清洗后的数据集保存为 JSON 文件。让我们将清洗后的数据加载到 pandas DataFrame 中，准备开始探索。

```
df = pd.read_json(open('data/nobel_winners_cleaned.json'))
```

让我们获取一些关于数据集结构的基本信息：

```
df.info()

<class 'pandas.core.frame.DataFrame'>
RangeIndex: 858 entries, 0 to 857
Data columns (total 13 columns):
 #   Column            Non-Null Count  Dtype 
---  ------            --------------  ----- 
 0   category          858 non-null    object
 1   country           858 non-null    object
 2   date_of_birth     858 non-null    object
 3   date_of_death     559 non-null    object
 4   gender            858 non-null    object
 5   link              858 non-null    object
 6   name              858 non-null    object
 7   place_of_birth    831 non-null    object
 8   place_of_death    524 non-null    object
 9   text              858 non-null    object
 10  year              858 non-null    int64 
 11  award_age         858 non-null    int64 
 12  born_in           102 non-null    object
 13  bio_image         770 non-null    object
 14  mini_bio          857 non-null    object
dtypes: int64(2), object(13)
memory usage: 100.7+ KB
```

请注意，我们的出生日期和死亡日期列使用的是 pandas 的标准 object 数据类型。为了进行日期比较，我们需要将它们转换为 datetime 类型，即 `datetime64`。我们可以使用 pandas 的 `to_datetime` 方法来实现这种转换：

```
df.date_of_birth = pd.to_datetime(df.date_of_birth)
df.date_of_death = pd.to_datetime(df.date_of_death)
```

现在运行 `df.info()` 应该会显示两个 datetime 列：

```
df.info()
...
date_of_birth     858 non-null datetime64[ns, UTC]  ❶
date_of_death     559 non-null datetime64[ns, UTC]
...
```

UTC（英文为 Coordinated Universal Time）是世界校准时钟和时间的主要时间标准。通常我们总是希望遵循这个标准。

`to_datetime` 通常无需额外参数即可工作，如果给定非时间数据则应抛出错误，但值得检查转换后的列以确保无误。对于我们的诺贝尔奖数据集，一切检查无误。

### 使用 pandas 绘图

pandas 的 Series 和 DataFrame 都具有集成功能，它们封装了最常用的 Matplotlib 图表，其中一些我们在上一章已经探讨过。这使得在与 DataFrame 交互时能轻松获得快速的可视化反馈。如果你想可视化一些更复杂的内容，pandas 容器也能与原生 Matplotlib 良好协作。你还可以使用标准的 Matplotlib 自定义方法来调整 pandas 生成的图表。

让我们看一个 pandas 集成绘图的示例，从诺贝尔奖获奖中的性别差异的基本图开始。众所周知，诺贝尔奖在不同性别之间的分配并不平等。让我们通过对 `gender` 类别使用条形图来快速感受这种差异。示例 11-2 生成了图 11-1，显示了巨大的差异，在我们数据集的 858 个奖项中，男性获得了 811 个。

#### 示例 11-2. 使用 pandas 的集成绘图查看性别差异

```
by_gender = df.groupby('gender')
by_gender.size().plot(kind='bar')
```

![图 11-1](img/7a5d604429eaae7a8d5d0e870901869a_313_0.png)

在示例 11-2 中，由性别分组的 size 方法产生的 Series 有其自己的集成绘图方法，它将原始数字转换为图表：

```
by_gender.size()
Out:
gender
female      47
male       811
dtype: int64
```

除了默认的折线图外，pandas 的 plot 方法还接受一个 `kind` 参数，用于选择其他可能的图表类型。比较常用的有：

- `bar` 或 `barh`（h 表示水平）用于条形图
- `hist` 用于直方图
- `box` 用于箱线图
- `scatter` 用于散点图

你可以在 pandas 文档中找到集成图表的完整列表，以及一些以 DataFrame 和 Series 为参数的 pandas 绘图函数。

让我们扩展对性别差异的调查，并开始提升我们的绘图技能。

## 性别差异

让我们按奖项类别分解图 11-1 中显示的性别数字。pandas 的 `groupby` 方法可以接受一个列列表进行分组，每个组可以通过多个键访问：

```
by_cat_gen = df.groupby(['category', 'gender'])
by_cat_gen.get_group(('Physics', 'female'))[['name', 'year']]
# 使用类别和性别键获取一个组：
Out:
                       name  year
269  Maria Goeppert-Mayer  1963
612  Marie Skłodowska-Curie  1903
```

使用 size 方法获取这些组的大小，会返回一个带有多级索引的 Series，该索引按类别和性别标记值：

```
by_cat_gen.size()
Out:
category           gender
Chemistry          female      4
                   male      167
Economics          female      1
                   male       74
...
Physiology or Medicine female     11
                      male     191
dtype: int64
```

我们可以直接绘制这个多索引的 Series，使用 `barh` 作为 kind 参数来生成水平条形图。此代码生成图 11-2。

```
by_cat_gen.size().plot(kind='barh')
```

![图 11-2](img/7a5d604429eaae7a8d5d0e870901869a_315_0.png)

图 11-2 有点粗糙，使得性别差异的比较比应有的更困难。让我们着手优化图表，使这些差异更清晰。

### 展开组

即使我们改进了条形的排序，图 11-2 也不是最容易阅读的图表。幸运的是，pandas Series 有一个很酷的 `unstack` 方法，它接受多个索引——在这个例子中是性别和类别——并分别将它们用作列和索引，以创建一个新的 DataFrame。绘制这个 DataFrame 会得到一个更实用的图表，因为它按性别比较获奖情况。以下代码生成图 11-3：

```
by_cat_gen.size().unstack().plot(kind='barh')
```

![图 11-3](img/7a5d604429eaae7a8d5d0e870901869a_316_0.png)

图 11-3. 展开的组大小 Series

图 11-3 显示了男性和女性获奖数量之间的巨大差异。让我们使用 pandas 生成一个显示各类别女性获奖者百分比的图表，使数据更具体一些。我们还将按获奖数量对类别条进行排序。

首先，我们将展开 `by_cat_gen` 组以生成 `cat_gen_sz` DataFrame：

```
cat_gen_sz = by_cat_gen.size().unstack()
cat_gen_sz.head()
```

```
gender          female  male
category
Chemistry          4    167
Economics          1     74
Literature        13     93
Peace             16     87
Physics            2    199
```

出于演示目的，我们将分两个阶段进行 pandas 操作，使用两个新列来存储我们的新数据。首先，我们将创建一个包含女性获奖者与总获奖者比例的列：

```
cat_gen_sz['ratio'] = cat_gen_sz.female /\
    (cat_gen_sz.female + cat_gen_sz.male)
cat_gen_sz.head()
```

> 这里别扭的反斜杠是为了防止 Python 报错，但这仍然是一个除法运算。

```
gender          female  male      ratio
category
Chemistry          4    167  0.023392
Economics          1     74  0.013333
```

```
Literature		13	93	0.122642
Peace		16	87	0.155340
Physics		2	199	0.009950
```

在添加了比例列之后，我们可以通过将该比例乘以100来创建一个包含女性获奖者百分比的列：

```python
cat_gen_sz['female_pc'] = cat_gen_sz['ratio'] * 100
```

让我们将这些女性百分比绘制在水平条形图上，将x轴上限设为100（%），并按奖项数量对类别进行排序：

```python
cat_gen_sz = cat_gen_sz.sort_values(by='female_pc', ascending=True)
ax = cat_gen_sz[['female_pc']].plot(kind='barh')
ax.set_xlim([0, 100])
ax.set_xlabel('% of female winners')
```

你可以在**图11-4**中看到新生成的图表，它清晰地显示了按性别划分的奖项总数差异。

![图11-4](img/7a5d604429eaae7a8d5d0e870901869a_317_0.png)

*图11-4. 按奖项类别划分的女性获奖者百分比*

忽略经济学（诺贝尔奖类别中一个较新且有争议的类别），**图11-4**显示，男性和女性获奖人数差距最大的是物理学，仅有两位女性获奖者。让我们提醒一下她们是谁：

```python
df[(df.category == 'Physics') & (df.gender == 'female')]\
    [['name', 'country','year']]
```

输出：
```
               name   country  year
269  Maria Goeppert-Mayer  United States  1963
612  Marie Skłodowska-Curie          Poland  1903
```

虽然大多数人都听说过玛丽·居里（她实际上是四位获得过两次诺贝尔奖的杰出获奖者之一），但很少有人听说过玛丽亚·格佩特-梅耶¹。考虑到鼓励女性进入科学界的推动，这种无知令人惊讶。我希望我的可视化能够帮助人们发现并了解一点关于玛丽亚·格佩特-梅耶的事迹。

## 历史趋势

看看近年来女性奖项分配是否有任何增加会很有趣。实现这一点的一种可视化方法是使用按时间分组的条形图。让我们快速生成一个图表，使用像图11-3那样的`unstack`方法，但使用年份和性别列：

```python
by_year_gender = df.groupby(['year', 'gender'])
year_gen_sz = by_year_gender.size().unstack()
year_gen_sz.plot(kind='bar', figsize=(16,4))
```

生成的**图11-5**（那个难以阅读的图表）仅仅是功能性的。虽然可以观察到女性奖项分布的趋势，但该图存在许多问题。让我们利用Matplotlib和pandas卓越的灵活性来修复它们。

![图11-5](img/7a5d604429eaae7a8d5d0e870901869a_318_0.png)

图11-5. 按年份和性别划分的奖项

我们需要做的第一件事是减少x轴标签的数量。默认情况下，Matplotlib会为条形图的每个条形或条形组添加标签，这在我们百年奖项数据的情况下会造成标签混乱。我们需要的是能够按需稀疏轴标签的能力。在Matplotlib中有多种方法可以做到这一点；我将演示我找到的最可靠的一种。这是那种你会想要重用的东西，所以把它放在一个专门的函数中是合理的。示例11-3展示了一个用于减少x轴刻度数的函数。

#### 示例11-3. 减少x轴标签的数量

```python
def thin_xticks(ax, tick_gap=10, rotation=45):
    """ 稀疏x刻度并调整旋转 """
    ticks = ax.xaxis.get_ticklocs()
    ticklabels = [l.get_text()
                  for l in ax.xaxis.get_ticklabels()]
    # 在间隔为 tick_gap（默认 +10+）的位置设置新的刻度位置和标签：
    ax.xaxis.set_ticks(ticks[::tick_gap])
    ax.xaxis.set_ticklabels(ticklabels[::tick_gap],
                            rotation=rotation)
    ax.figure.show()
```

❶ 获取x刻度的当前位置和标签，目前是每个条形一个。

❷ 为了可读性而旋转标签，默认为向上倾斜。

除了需要减少刻度数，图11-5中的x轴范围是不连续的，缺少了1939-1945年第二次世界大战期间（当时没有颁发诺贝尔奖）的年份。我们希望看到这样的空白，因此需要手动设置x轴范围以包含从诺贝尔奖开始到现在的所有年份。

当前未堆叠的分组大小使用自动年份索引：

```python
by_year_gender = df.groupby(['year', 'gender'])
by_year_gender.size().unstack()
```

输出：
```
gender female male
year
1901 NaN 6.0
1902 NaN 7.0
...
2014 2.0 11.0
[111 rows x 2 columns]
```

为了看到奖项分布中的任何空白，我们只需要用包含完整年份范围的新索引重新索引这个Series：

```python
new_index = pd.Index(np.arange(1901, 2015), name='year')
by_year_gender = df.groupby(['year', 'gender'])
year_gen_sz = by_year_gender.size().unstack().reindex(new_index)
```

❶ 这里我们创建一个名为`year`的完整范围索引，覆盖所有诺贝尔奖年份。

❷ 我们用新的连续索引替换了原来不连续的索引。

图11-5的另一个问题是条形数量过多。虽然我们确实将男性和女性的条形并排放置，但看起来很乱，并且也有混叠伪影。最好有专门的男性和女性图表，但堆叠起来以便于比较。我们可以使用第251页“轴和子图”中介绍的子图方法来实现这一点，使用pandas数据但用我们的Matplotlib知识自定义绘图。示例11-4展示了如何做到这一点，生成了图11-6中的图表。

#### 示例11-4. 按年份堆叠的性别奖项

```python
new_index = pd.Index(np.arange(1901, 2015), name='year')
by_year_gender = df.groupby(['year','gender'])

year_gen_sz = by_year_gender.size().unstack().reindex(new_index)

fig, axes = plt.subplots(nrows=2, ncols=1, ①
default=True, sharey=True, figsize=(16, 8)) ②

ax_f = axes[0]
ax_m = axes[1]

fig.suptitle('Nobel Prize-winners by gender', fontsize=16)

ax_f.bar(year_gen_sz.index, year_gen_sz.female) ③
ax_f.set_ylabel('Female winners')

ax_m.bar(year_gen_sz.index, year_gen_sz.male)
ax_m.set_ylabel('Male winners')

ax_m.set_xlabel('Year')
```

+ ① 创建两个轴，位于两（行）乘一（列）的网格上。
+ ② 我们将共享x轴和y轴，这将使两个图表之间的比较有意义。
+ ③ 我们向轴的条形图（bar）方法提供连续的年份索引和未堆叠的性别列。

我们对性别分布调查的要点是，存在巨大的差异，但如图11-6所示，近年来略有改善。此外，考虑到经济学是一个离群值，这种差异在科学领域最大。鉴于女性获奖者人数相当少，这里没有更多可看的了。

![图11-6](img/7a5d604429eaae7a8d5d0e870901869a_321_0.png)

图11-6. 按年份和性别划分的奖项，在两个堆叠的轴上

现在让我们来看看奖项获得的国家趋势，看看是否有任何有趣的点可供可视化。

## 国家趋势

观察国家趋势的明显起点是绘制奖项获得者的绝对数量。这在pandas中用一行代码就能轻松完成，这里为了便于阅读而分开：

```python
df.groupby('country').size().order(ascending=False)
.plot(kind='bar', figsize=(12,4))
```

这生成了图11-7，显示美国获得了大部分奖项。

![图11-7](img/7a5d604429eaae7a8d5d0e870901869a_321_1.png)

图11-7. 按国家划分的绝对奖项数量

### 人均获奖者数量

绝对的获奖者数量必然有利于人口众多的国家，这就引出了一个问题：如果考虑人口规模，数字会如何变化？为了检验人均获奖数量，我们需要用绝对奖项数量除以人口规模。在第128页的[“为诺贝尔数据可视化获取国家数据”](http://google.com/search?q=%22Getting+Country+Data+for+the+Nobel+Dataviz%22)中，我们从网上下载了一些国家数据并将其存储为JSON文件。现在让我们检索它，并用它来生成一个相对于人口规模的奖项图表。

首先，让我们获取国家组的大小，以国家名称作为索引标签：

```python
nat_group = df.groupby('country')
ngsz = nat_group.size()
ngsz.index
```

输出：
```
Index([u'Argentina', u'Australia', u'Austria', u'Azerbaijan',...])
```

现在让我们将国家数据加载到一个DataFrame中，并回顾一下它包含的数据：

```python
df_countries = pd.read_json('data/winning_country_data.json',\
                            orient='index')
```

```python
df_countries.loc['Japan'] # 按名称索引的国家
```

输出：
```
gini              38.1
name              Japan
alpha3Code        JPN
area              377930.0
latlng            [36.0, 138.0]
capital           Tokyo
population        127080000
Name: Japan, dtype: object
```

我们的国家数据集已经以其`name`列作为索引。如果我们把`ngsz`国家组大小Series（它也有一个国家名称索引）添加到其中，两者将基于共享索引合并，从而为我们的国家数据添加一个新的`nobel_wins`列。然后我们可以使用这个新列，通过除以人口规模来创建`nobel_wins_per_capita`：

```python
df_countries = df_countries.set_index('name')
df_countries['nobel_wins'] = ngsz
df_countries['nobel_wins_per_capita'] =\
    df_countries.nobel_wins / df_countries.population
```

我们现在只需要按新的`nobel_wins_per_cap`列对`df_countries`DataFrame进行排序，并绘制人均诺贝尔奖获奖数量，生成[图11-8](http://google.com/search?q=%22Figure+11-8%22)：
```



```python
df.countries.sort_values(by='nobel_wins_per_capita',\
        ascending=False).nobel_per_capita.plot(kind='bar',\
        figsize=(12, 4))
```

![](img/7a5d604429eaae7a8d5d0e870901869a_323_0.png)

这显示了加勒比海岛国圣卢西亚位居榜首。作为诺贝尔奖得主诗人**德里克·沃尔科特**的故乡，其仅17.5万的人口赋予了它极高的人均诺贝尔奖获奖数。

让我们通过筛选获奖超过两次的国家来看看大型国家的情况：

```python
df_countries[df_countries.nobel_wins > 2]\
    .sort_values(by='nobel_wins_per_capita', ascending=False)\
    .nobel_wins_per_capita.plot(kind='bar')
```

图11-9的结果显示，斯堪的纳维亚国家和瑞士的表现超出了其自身规模的预期。

![](img/7a5d604429eaae7a8d5d0e870901869a_323_1.png)

将国家获奖总数的衡量标准从绝对数量改为人均数量，会产生很大差异。现在，让我们稍微细化搜索，聚焦奖项类别，从中寻找有趣的发现。

## 按类别统计的奖项

让我们深入分析绝对获奖数据，并按类别查看获奖情况。这需要按国家和类别列进行分组，获取这些分组的大小，将得到的 Series 进行堆叠，然后绘制结果 DataFrame 的列。首先，我们获取按国家分组的类别大小：

```python
nat_cat_sz = df.groupby(['country', 'category']).size()
.unstack()
nat_cat_sz
Out:
category     Chemistry  Economics  Literature  Peace  \...
country      
Argentina           1        NaN         NaN      2     
Australia         NaN          1           1    NaN     
Austria             3          1           1      2     
Azerbaijan        NaN        NaN         NaN    NaN     
Bangladesh        NaN        NaN         NaN      1
```

然后我们使用 `nat_cat_sz` DataFrame 为六个诺贝尔奖项类别生成子图：

```python
COL_NUM = 2
ROW_NUM = 3

fig, axes = plt.subplots(ROW_NUM, COL_NUM, figsize=(12,12))

for i, (label, col) in enumerate(nat_cat_sz.items()):  ❶
    ax = axes[i//COL_NUM, i%COL_NUM]  ❷
    col = col.order(ascending=False)[:10]  ❸
    col = col.sort_values(ascending=True)  ❹
    col.plot(kind='barh', ax=ax)
    ax.set_title(label)

plt.tight_layout()  ❺
```

❶ `items` 返回一个迭代器，以 (column_label, column) 元组的形式遍历 DataFrame 的列。

❷ Python 3 引入了方便的整数除法运算符 `//`，它返回向下取整的除法结果。

❸ `order` 通过首先创建副本来对列的 Series 进行排序。它等同于 `sort(inplace=False)`。

❹ 在切片得到最大的10个国家后，我们反转顺序以绘制条形图（从下往上绘制），将最大的国家显示在顶部。

❺ `tight_layout` 应能防止子图之间的标签重叠。如果你在 `tight_layout` 方面遇到任何问题，请参阅第248页“标题和坐标轴标签”部分的结尾。

这将生成图11-10中的图表。

图11-10中有几个有趣的发现：美国在经济学奖项上的压倒性主导地位反映了二战后的经济共识，以及法国在文学奖项上的领先地位。

![](img/7a5d604429eaae7a8d5d0e870901869a_325_0.png)

## 图11-10. 按国家和类别统计的奖项

## 奖项分布的历史趋势

既然我们知道了按国家划分的综合奖项统计，那么奖项分布是否存在任何有趣的历史趋势？让我们用一些折线图来探索一下。

首先，让我们将默认字体大小增加到20磅，使图表标签更易读：

```python
plt.rcParams['font.size'] = 20
```

我们将要查看按年份和国家划分的奖项分布，因此我们需要一个基于这两列的新堆叠 DataFrame。与之前一样，我们添加一个新的索引以提供连续的年份：

```python
new_index = pd.Index(np.arange(1901, 2015), name='year')
by_year_nat_sz = df.groupby(['year', 'country'])\
    .size().unstack().reindex(new_index)
```

我们感兴趣的趋势是各国诺贝尔奖的累计总和。我们可以进一步探索各个类别的趋势，但目前我们只看总数。pandas 有一个方便的 `cumsum` 方法正是用于此目的。让我们提取美国列并绘制：

```python
by_year_nat_sz['United States'].cumsum().plot()
```

这将生成图11-11中的图表。

![](img/7a5d604429eaae7a8d5d0e870901869a_326_0.png)

折线图中的断点是值为 NaN 的地方，即美国未获奖的年份。`cumsum` 算法在此处返回 NaN。让我们用零填充这些值以消除断点：

```python
by_year_nat_sz['United States'].fillna(0)
    .cumsum().plot()
```

这将生成图11-12中所示的更清晰的图表。

![](img/7a5d604429eaae7a8d5d0e870901869a_327_0.png)

让我们比较美国与其他国家的获奖率：

```python
by_year_nat_sz = df.groupby(['year', 'country'])
    .size().unstack().fillna(0)

not_US = by_year_nat_sz.columns.tolist() ❶
not_US.remove('United States')

by_year_nat_sz['Not US'] = by_year_nat_sz[not_US].sum(axis=1) ❷
ax = by_year_nat_sz[['United States', 'Not US']]\
    .cumsum().plot(style=['-', '--']) ❸
```

❶ 获取国家列名列表并移除 "United States"。

❷ 使用我们非美国国家名称的列表创建 'Not_US' 列，即 not_US 列表中国家所有奖项的总和。

❸ 默认情况下，pandas 绘图中的线条是有颜色的。为了在印刷书籍中区分它们，我们可以使用 `style` 参数使一条线为实线 (-)，另一条为虚线 (--)，使用 Matplotlib 的线条样式（详见文档）。

此代码生成图11-13中所示的图表。

![](img/7a5d604429eaae7a8d5d0e870901869a_328_0.png)

## 图11-13. 美国与其他国家奖项总数的对比

“非美国”奖项总数在奖项年份中显示出稳步增长，而美国则在二战结束前后显示出快速增长。让我们进一步研究，看看地区差异。我们将关注北美、欧洲和亚洲的两个或三个最大赢家：

```python
by_year_nat_sz = df.groupby(['year', 'country'])\
    .size().unstack().reindex(new_index).fillna(0)

regions = [{'label':'N. America',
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
    .plot(style=['-', '--', '-.']) # 实线，虚线，点划线样式
```

❶ 我们通过选取三个大洲中最大的两三个赢家创建的洲际国家列表。

❷ 为 regions 列表中的每个字典创建一个新列，列名为地区标签，对其国家成员求和。

❸ 绘制所有新地区列的累计总和。

这给出了图11-14中的图表。亚洲的获奖率多年来略有增加，但主要值得注意的是北美在1940年代中期左右奖项的巨大增长，并在1980年代中期左右在奖项总数上超过了下滑的欧洲。

![](img/7a5d604429eaae7a8d5d0e870901869a_329_0.png)

## 图11-14. 按地区划分的历史奖项趋势

让我们通过总结16个最大赢家的获奖率来扩展之前国家图表的细节，排除特例美国：

```python
COL_NUM = 4
ROW_NUM = 4

by_nat_sz = df.groupby('country').size()
by_nat_sz.sort_values(ascending=False,\
    inplace=True)

fig, axes = plt.subplots(COL_NUM, ROW_NUM,\
    sharex=True, sharey=True,\
    figsize=(12,12))

for i, nat in enumerate(by_nat.index[1:17]):
    ax = axes[i/COL_NUM, i%ROW_NUM]
    by_year_nat_sz[nat].cumsum().plot(ax=ax)
    ax.set_title(nat)
```

- 将我们的国家分组按获奖总数从高到低排序。
- 获取一个4×4的坐标轴网格，共享x轴和y轴以便进行归一化比较。
- 从第二行（索引1）开始枚举排序后的索引，排除美国（索引0）。



## 获奖者的年龄与预期寿命

我们拥有所有获奖者的出生日期，以及其中559位的去世日期。结合他们获奖的年份，我们拥有相当数量的个体数据可供挖掘。让我们研究获奖者的年龄分布，并尝试获取关于获奖者寿命的一些信息。

### 获奖时的年龄

在第9章中，我们通过用获奖年份减去获奖者年龄，为诺贝尔奖数据集添加了一个 'award_age' 列。一个快速简便的方法是使用 pandas 的直方图来评估此分布：

```
df['award_age'].hist(bins=20)
```

这里我们将年龄数据分成20个区间。这产生了图11-17，显示60岁出头是获奖的黄金年龄段，如果你到100岁还没获奖，可能就不会发生了。注意20岁左右的离群值，那是17岁的和平奖获得者马拉拉·优素福扎伊。

![图11-17. 获奖时的年龄分布](img/7a5d604429eaae7a8d5d0e870901869a_333_0.png)

我们可以使用 seaborn 的 displot 来更好地了解分布情况，在直方图上添加核密度估计 (KDE)²。以下单行代码生成了图11-18，显示我们的黄金年龄在60岁左右：

```
sns.displot(df['award_age'], kde=True, height=4, aspect=2)
```

![图11-18. 叠加了KDE的获奖年龄分布](img/7a5d604429eaae7a8d5d0e870901869a_334_0.png)

箱线图是可视化连续数据的好方法，显示了四分位数，第一和第三四分位数标记箱子的边缘，第二四分位数（或中位数）标记箱子中的线。通常，如图11-19所示，水平端线（称为须线）表示数据的最大值和最小值。让我们使用 seaborn 箱线图，并按性别划分奖项：

```
sns.boxplot(df, x='gender', y='award_age')
```

这产生了图11-19，显示按性别划分的分布相似，女性的平均年龄略低。请注意，由于女性获奖者人数少得多，她们的统计数据存在更大的不确定性。

![图11-19. 按性别划分的获奖年龄](img/7a5d604429eaae7a8d5d0e870901869a_334_1.png)

seaborn 的小提琴图相当出色，它将传统的箱线图与核密度估计相结合，提供了按年龄和性别划分的更精细视图。以下代码生成了图11-20：

```
sns.violinplot(data=df, x='gender', y='award_age')
```

![图11-20. 按性别划分的奖项-年龄分布小提琴图](img/7a5d604429eaae7a8d5d0e870901869a_335_0.png)

### 获奖者的预期寿命

现在，让我们通过用各自的出生日期减去可用的去世日期，来看看诺贝尔奖获得者的寿命。我们将这些数据存储在一个新的 'age_at_death' 列中：

```
df['age_at_death'] = (df.date_of_death - df.date_of_birth)\
                    .dt.days/365
```

datetime64 数据可以以合理的方式相加和相减，产生一个 pandas timedelta 列。我们可以使用它的 dt 方法获取间隔天数，然后除以365得到以浮点数表示的去世年龄。

我们复制 'age_at_death' 列，³移除所有空 NaN 行。然后可以用它来制作图11-21所示的直方图和 KDE：

```
age_at_death = df[df.age_at_death.notnull()].age_at_death
```

```
sns.displot(age_at_death, bins=40, kde=True, aspect=2, height=4)
```

*图11-21. 诺贝尔奖获得者的预期寿命*

![图11-21. 诺贝尔奖获得者的预期寿命](img/7a5d604429eaae7a8d5d0e870901869a_336_0.png)

图11-21显示诺贝尔奖获得者是一个寿命相当长的群体，平均年龄在80岁出头。考虑到绝大多数获奖者是男性，他们在普通人群中的平均预期寿命⁴显著低于女性，这更加令人印象深刻。这种长寿的一个影响因素是我们之前看到的选择偏差。诺贝尔奖获得者通常要到50多岁末或60多岁才会获得荣誉，这就排除了那些在获得认可之前就去世的亚群体，从而推高了寿命数字。

图11-21显示了一些获奖者中的百岁老人。让我们找出他们：

```
df[df.age_at_death > 100][['name', 'category', 'year']]
Out:
            name          category  year
101   Ronald Coase     Economics  1991
328  Rita Levi-Montalcini  Physiology or Medicine  1986
```

4 根据国家不同，这大约是五到六年。请参阅《Our World in Data》获取一些统计数据。

现在，让我们叠加几个 KDE 来显示男性和女性获奖者的死亡率差异：

```
df_temp = df_temp[df.age_at_death.notnull()]
sns.kdeplot(df_temp[df_temp.gender == 'male']
    .age_at_death, shade=True, label='male')
sns.kdeplot(df_temp[df_temp.gender == 'female']
    .age_at_death, shade=True, label='female')

plt.legend()
```

创建一个仅包含有效 'age_at_death' 字段的数据框。

这产生了图11-22，在考虑了女性获奖者数量少且分布更平缓的情况下，显示男性和女性的平均值接近。女性诺贝尔奖获得者似乎比普通人群中同类人的寿命相对更短。

![图11-22. 按性别划分的去世年龄核密度估计](img/7a5d604429eaae7a8d5d0e870901869a_337_0.png)

小提琴图提供了另一个视角，如图11-23所示：

```
sns.violinplot(data=df, x='gender', y='age_at_death',\
               aspect=2, height=4)
```

![图11-23. 按性别划分的获奖者预期寿命](img/7a5d604429eaae7a8d5d0e870901869a_338_0.png)

### 随时间推移不断增加的预期寿命

让我们通过考察诺贝尔奖获得者的出生日期与其预期寿命之间是否存在相关性，来进行一点历史人口统计分析。我们将使用 seaborn 的 lmplot 之一来提供散点图和带有置信区间的线性拟合（参见第263页“seaborn”）：

```
df_temp = df[df.age_at_death.notnull()]
data = pd.DataFrame(
    {'age at death':df_temp.age_at_death,
     'date of birth':df_temp.date_of_birth.dt.year})
sns.lmplot(data=data, x='date of birth', y='age at death',
    height=6, aspect=1.5)
```

- 创建一个临时数据框，移除所有没有 'age_at_death' 字段的行。
- 创建一个新数据框，仅包含精炼后的 df_temp 中感兴趣的两个列。我们只从 date_of_birth 中抓取年份，使用它的 dt 访问器。

这产生了**图11-24**，显示在诺贝尔奖存在期间，预期寿命增加了十年左右。



## 诺贝尔奖得主的流动

在第9章清洗我们的诺贝尔奖数据集时，我们发现了重复条目，记录了获奖者出生时的国家和获奖时的国家。我们保留了这些条目，由此得到了104位获奖者，他们获奖时的国家与出生国不同。这里有什么故事可讲吗？

一种可视化获奖者从出生国到定居国迁移模式的好方法是使用热力图来展示所有出生国/国家对。以下代码生成了图11-25中的热力图：

```python
by_bornin_nat = df[df.born_in.notnull()].groupby(
    ['born_in', 'country']).size().unstack()
by_bornin_nat.index.name = 'Born in'
by_bornin_nat.columns.name = 'Moved to'
plt.figure(figsize=(12, 12))

ax = sns.heatmap(by_bornin_nat, vmin=0, vmax=8, cmap="crest",
                 linewidth=0.5)
ax.set_title('The Nobel Diaspora')
```

❶ 选择所有具有“出生国”字段的行，并根据此字段和国家列进行分组。

② 我们重命名行索引和列名，使其更具描述性。

③ seaborn的热力图试图为数据设置正确的边界，但在这种情况下，我们必须手动调整限制（vmin和vmax）才能看到所有单元格。

图11-25. 诺贝尔奖得主的流动

图11-25展示了一些有趣的模式，它们讲述了一个关于迫害与庇护的故事。首先，美国是诺贝尔奖得主迁入的最大接收国，其次是英国。请注意，两国迁入的最大群体（除了来自加拿大的跨境流动）都来自德国。意大利、匈牙利和奥地利是接下来最大的群体。考察这些群体中的个人，会发现大多数人是在二战前夕反犹法西斯政权崛起以及对犹太少数民族的迫害日益加剧的背景下被迫流离失所的。

举一个例子，所有四位从德国移居英国的诺贝尔奖得主都是具有犹太血统的德国研究科学家，他们因纳粹上台而移居：

```python
df[(df.born_in == 'Germany') & (df.country == 'United Kingdom')]
    [['name', 'date_of_birth', 'category']]
```

输出：

| name | date_of_birth | category |
| :--- | :--- | :--- |
| Ernst Boris Chain | 1906-06-19 | 生理学或医学 |
| Hans Adolf Krebs | 1900-08-25 | 生理学或医学 |
| Max Born | 1882-12-11 | 物理学 |
| Bernard Katz | 1911-03-26 | 生理学或医学 |

恩斯特·鲍里斯·钱恩开创了青霉素的工业化生产。汉斯·克雷布斯发现了克雷布斯循环（又称三羧酸循环），这是生物化学最重要的发现之一，它调节细胞的能量产生。马克斯·玻恩是量子力学的先驱之一，伯纳德·卡茨揭示了神经元突触连接的基本特性。

在获奖的移民中有许多这样杰出的名字。一个有趣的发现是，部分获奖者曾是著名的[儿童运输行动](https://en.wikipedia.org/wiki/Kindertransport)的一部分。这是一次有组织的救援行动，发生在二战爆发前九个月，将一万名来自德国、奥地利、捷克斯洛伐克和波兰的犹太儿童运送到英国。这些儿童中，有四位后来获得了诺贝尔奖。

## 本章小结

在本章中，我们探索了诺贝尔奖数据集，深入研究了性别、类别、国家和年份（获奖年份）等关键字段，寻找有趣的趋势和我们可以讲述或通过可视化呈现的故事。我们使用了大量的Matplotlib（通过pandas）和seaborn图表，从基础的柱状图到更复杂的统计摘要图，如小提琴图和热力图。掌握这些工具以及Python图表库中的其他工具，将使您能够快速了解数据集，这是围绕数据构建可视化的前提。我们在数据中发现了足够多的故事来支持一个网络可视化。在下一章中，我们将想象并设计这样一个诺贝尔奖得主可视化，精选本章中获得的精华。

# 第四部分

## 数据交付

在本书的这一部分，我们将看到如何将我们精选的、近期清洗和探索过的诺贝尔奖数据集交付到浏览器，在那里，JavaScript和D3将其转化为引人入胜的交互式可视化（见图IV-1）。

使用像Python这样的通用库的好处在于，您可以轻松地用几行极其简洁的代码搭建一个网络服务器，也可以使用强大的数据处理库来挖掘数据。

我们工具链中的关键服务器工具是Flask，它是Python的一个强大而轻量级的Web框架。在第12章中，我们将看到如何静态（提供系统文件）和动态地提供数据，动态提供通常是在请求中指定的数据库选择。在第13章中，我们将看到两个基于Flask的库如何使创建RESTful Web API变得只需几行Python代码。

图IV-1. 数据交付

您可以在[本书的GitHub仓库](https://example.com)找到本部分的代码。

# 第12章

## 数据交付

第6章展示了如何使用网络爬虫从网上获取您感兴趣的数据。我们使用Scrapy抓取了一个诺贝尔奖得主数据集，然后在第9章和第11章，我们使用pandas清洗和探索了这个诺贝尔奖数据集。

本章将向您展示如何使用我们的诺贝尔奖数据集作为示例，通过Python服务器将数据静态或动态地交付给客户端浏览器上的JavaScript。这些数据以JSON格式存储，包含一个诺贝尔奖得主对象列表，如示例12-1所示。

### 示例12-1. 我们抓取并清洗后的诺贝尔奖JSON数据

```json
[
  {
    "category": "Physiology or Medicine",
    "country": "Argentina",
    "date_of_birth": "1927-10-08T00:00:00.000Z",
    "date_of_death": "2002-03-24T00:00:00.000Z",
    "gender": "male",
    "link": "http:\/\/en.wikipedia.org\/wiki\/C%C3%A9sar_Milstein",
    "name": "C\u00e9sar Milstein",
    "place_of_birth": "Bah\u00eda Blanca , Argentina",
    "place_of_death": "Cambridge , England",
    "text": "C\u00e9sar Milstein , Physiology or Medicine, 1984",
    "year": 1984,
    "award_age": 57,
    "born_in": "",
    "bio_image": "full/6bf65058d573e07b72231407842018afc98fd3ea.jpg",
    "mini_bio": "<p><b>C\u00e9sar Milstein</b>, <a href='http://en.w..."
  }
]
```

与本书的其余部分一样，重点将放在尽量减少Web开发的工作量上，以便您可以专注于使用JavaScript构建网络可视化。

一个经验法则是尽可能使用Python进行数据处理——这比用JavaScript进行等效操作要轻松得多。由此，交付的数据应尽可能接近其最终消费的形式（即，对于D3，这通常是一个对象的JSON数组，就像我们在第9章中生成的那样）。

### 提供数据

您需要一个Web服务器来处理来自浏览器的HTTP请求，用于构建网页的初始静态HTML和CSS文件，以及任何后续的数据AJAX请求。在开发过程中，这个服务器通常运行在本地主机的一个端口上（在大多数系统上，其IP地址为127.0.0.1）。通常，使用一个index.html HTML文件来初始化网站，或者在我们的例子中，初始化构成我们网络可视化的单页应用程序（SPA）。

### 单行服务器

在开发或运行依赖静态内容的演示时，拥有一个能将HTML、CSS、JavaScript和JSON文件传送给本地运行的浏览器（通常在端口8000或8080上）的小型Web服务器通常非常方便。Python内置了`http.server`模块作为解决方案，可以从项目根目录启动：

```
$ python -m http.server 8000
Serving HTTP on 0.0.0.0 port 8000 (http://0.0.0.0:8000/) ...
```

Node.js提供了一个替代的开发服务器`http-server`，使用`npm install -g http-server`安装，并像这样从项目根目录运行：

```
viz $ http-server
Starting up http-server, serving ./
...
Available on:
  http://127.0.0.1:8080
...
Hit CTRL-C to stop the server
```

使用单行服务器提供SPA对于可视化原型设计和勾勒想法来说可能很好，但它甚至无法让您控制基本的服务器功能，例如URL路由或使用动态模板。值得庆幸的是，Python有一个

一款小巧而出色的 Web 服务器，它提供了 Web 可视化所需的全部功能，同时又不牺牲我们力求最小化 Python 处理数据与 JavaScript 可视化杰作之间样板代码的初衷。Flask 就是这款迷你的 Web 服务器，它是我们卓越工具链中一个值得拥有的组件。

### 组织你的 Flask 文件

如何组织项目文件，是教程和类似资料中经常被忽略但非常有用的信息之一，这或许是因为人们很快就会对此产生不同看法，而归根结底，这还是个人偏好。然而，良好的文件组织确实能带来回报，尤其是在开始协作时。

图 12-1 大致展示了当你从使用名为 basic 的单行服务器的基础数据可视化 JavaScript 原型，过渡到名为 basic+ 的更复杂项目，再到一个典型的、简单的名为 flask_project 的 Flask 设置时，文件应该放置的位置。

![](img/7a5d604429eaae7a8d5d0e870901869a_346_0.png)

文件组织的关键在于一致性。将文件的位置内化到你的程序性记忆中，会极大地提供帮助。

### 使用 Flask 提供数据

如果你使用的是 Python 的 Anaconda 包（参见第 1 章），那么 Flask 已经可以为你所用。否则，一个简单的 `pip install` 应该就能让它可用：

```
$ pip install Flask
```

有了 Flask 模块，我们只需几行代码就能设置一个服务器来提供通用的编程问候语：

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

1.  Flask 路由允许你引导 Web 流量。这是根路由（即 http://localhost:8000）。
2.  设置服务器将运行的本地主机端口（默认 5000）。在调试模式下，Flask 会将有用的日志信息输出到屏幕，并在发生错误时提供基于浏览器的报告。

现在，只需导航到包含 nobel_viz.py 的目录并运行该模块：

```
$ python server.py
 * Serving Flask app 'server' (lazy loading)
 * Environment: production
   WARNING: This is a development server. Do not use it in a production deployment.
   Use a production WSGI server instead.
 * Debug mode: off
 * Running on http://127.0.0.1:8000/ (Press CTRL+C to quit)
```

你现在可以打开你选择的网页浏览器，看到如图 12-2 所示的显著结果。

![](img/7a5d604429eaae7a8d5d0e870901869a_347_0.png)

## 使用 Jinja2 进行模板化

默认情况下，Flask 使用强大且相当直观的 Jinja2 模板库，它可以使用 Python 变量来配置 HTML 页面。以下代码展示了一个小模板，它遍历一个获奖者数组来创建一个无序列表：

```
<!-- testj2.html -->
<!DOCTYPE html>
<meta charset="utf-8">

<body>
  <h2>{{ heading }}</h2>
  <ul>
  {% for winner in winners %}
  <li><a href="{{ 'http://wikipedia.com/wiki/'
      + winner.name }}">
      {{ winner.name }}</a>
      {{ ', category: ' + winner.category }}
  </li>
  {% endfor %}
  </ul>
</body>
```

当与 Flask 一起使用 Jinja2 时，你通常会使用 render_template 方法，从项目 templates（默认）目录中的模板生成 HTML 响应。传递给 render_template 的第一个模板文件引用之后的任何参数，都会在模板中可用。因此，将 testj2.html 放在我们项目的 template 目录中，以下代码将在用户访问 /winners 地址时渲染该模板，生成如图 12-3 所示的列表：

```
# server_jinja.py
# ...
app = Flask(__name__)
# ...

winners = [
    {'name': 'Albert Einstein', 'category':'Physics'},
    {'name': 'V.S. Naipaul', 'category':'Literature'},
    {'name': 'Dorothy Hodgkin', 'category':'Chemistry'}
]

@app.route('/winners')
def winners_list():
    return render_template('testj2.html',
                           heading="A little winners'  list",
                           winners=winners
                           )
```

![](img/7a5d604429eaae7a8d5d0e870901869a_348_0.png)

*图 12-3. 从 testj2.html 模板渲染出的获奖者列表*

Jinja2 是一种强大且成熟的模板语言，拥有详尽的文档，使得使用数据在服务器端渲染 HTML 页面变得轻而易举。正如我们将在第 317 页的“使用 Flask API 处理动态数据”中看到的，Flask 路由中的模式匹配使得推出简单的 Web API 变得极其简单。使用模板生成动态网页也很容易，如图 12-4 所示。模板在可视化中可用于在服务器端组合基本的静态 HTML 页面，但通常你只会提供一个简单的 HTML 骨架，用于在其上用 JavaScript 构建可视化。由于可视化是在 JavaScript 中配置的，服务器的主要工作（除了提供启动过程所需的静态文件）是与浏览器和 JavaScript AJAX 请求动态协商数据（通常是提供数据）。

![](img/7a5d604429eaae7a8d5d0e870901869a_349_0.png)

*图 12-4. (1) 使用一个消息变量创建网页的 index.html 模板，然后 (2) 将其提供给浏览器*

Flask 完全有能力提供完整的网站，它具有强大的 HTML 模板、用于模块化大型网站并支持常见使用模式的蓝图（blueprints），以及大量有用的插件和扩展。Flask 用户指南是学习更多内容的良好起点，API 细节可以在该指南的这一小节中找到。大多数 Web 可视化所特有的单页应用，并不需要服务器端提供大量花哨的功能来交付必要的静态文件。我们对 Flask 的主要兴趣在于它能够提供简单、高效的数据服务器，只需几行 Python 代码即可提供健壮的 RESTful Web API。但在深入研究数据 API 之前，让我们先看看如何交付和使用基于文件的数据资产，例如 JSON 和 CSV 文件。

### 交付数据文件

许多不需要动态配置数据开销的网站选择以静态形式提供数据，这本质上意味着所有 HTML 文件，以及关键的数据（通常为 JSON 或 CSV 格式），都作为文件存在于服务器的文件系统上，随时可以交付，例如无需调用数据库。静态页面易于缓存，这意味着它们的交付速度可以快得多。它也更安全，因为那些数据库调用可能是恶意黑客的常见攻击向量（例如，注入攻击）。为这种提升的速度和安全性付出的代价是灵活性的丧失。局限于一组预先组装的页面意味着禁止可能需要多变量数据组合的用户交互。

对于新兴的数据可视化者来说，提供静态数据具有吸引力。你可以轻松创建一个独立的项目，无需 Web API，并且能够将你的工作（进行中）作为一个包含 HTML、CSS 和 JSON 文件的文件夹来交付。

使用静态文件进行数据驱动 Web 可视化的最简单示例，可能可见于 https://bl.ocks.org/mbostock 上许多很酷的 D3 示例中。[^1] 它们遵循与我们在第 95 页“使用占位符的基本页面”中讨论的基本页面类似的结构。

尽管这些示例使用 `<script>` 和 `<style>` 标签将 JavaScript 和 CSS 嵌入 HTML 页面，但我建议将 CSS 和 JavaScript 保存在单独的文件中，这样你可以利用像样的、感知格式的编辑器的优势并更易于调试。

示例 12-2 展示了这样一个带有 `<h2>` 和 `<div>` 数据占位符以及一个加载本地 script.js 文件的 `<script>` 标签的 *index.html* 基础页面。由于我们只设置了 font-family 样式，我们将在页面内联 CSS。将我们的 nobel_winners.json 数据集放在 data 子目录中，这就给出了以下文件结构：

```
viz
├── data
│   └── nobel_winners.json
├── index.html
└── script.js
```

*示例 12-2. 一个带有数据占位符的基础 HTML 页面*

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
```



## 使用 Flask API 实现动态数据

通过 JSON 或 CSV 文件向网页交付数据，是网络上许多最令人印象深刻的可视化示例的基础，非常适合小型演示和原型开发。但这种形式存在局限性，最明显的是可实际交付的数据集大小。随着数据集规模增大，文件大小达到兆字节级别时，页面加载速度变慢，用户每次看到加载动画都会感到沮丧。对于许多数据可视化应用，特别是仪表板或探索性图表，按需交付数据并响应用户界面生成的用户请求更为合理。对于这类数据交付任务，一个小型数据服务器通常就能胜任，而 Python 的 Flask 正提供了构建此类服务器所需的一切功能。

如果我们要动态交付数据，就需要某种 API 来让我们的 JavaScript 代码能够请求数据。

### 使用 Flask 构建简单的数据 API

通过 Dataset 库（参见第 69 页“更便捷的 SQL：Dataset”），我们可以轻松地将现有服务器适配到 SQL 数据库。这里我们为了方便使用了 Dataset，并采用专门的 JSON 编码器（参见示例 3-2）将 Python 日期时间对象转换为 JSON 友好的 ISO 字符串：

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

- 限制数据库查询仅使用此列表中的键。
- `request.args` 使我们能够访问请求的参数（例如，`'?country=Australia&category=Chemistry'`）。
- Dataset 的 `find` 方法要求我们使用 ** 来解包参数字典（即 `find(country='Australia', category='Literature')`）。我们将迭代器转换为列表，为序列化做好准备。
- 这是示例 3-2 中详述的专用 JSON 编码器。

启动服务器（`python server_sql.py`）后，我们可以使用 curl 测试这个小 API。让我们获取所有日本物理学家获奖者：

```
$ curl -d category=Physics -d country=Japan \
  --get http://localhost:8000/api/

[{"index": 761, "category": "Physics", "country": "Japan",
  "date_of_birth": "1907-01-23T00:00:00", "date_of_death": "1981-09-08T00:00:00",
  "gender": "male", "link": "http://en.wikipedia.org/wiki/Hideki_Yukawa",
  "name": "Hideki Yukawa", "place_of_birth": "Tokyo , Japan",
  "place_of_death": "Kyoto , Japan", "text": "Hideki Yukawa , Physics, 1949",
  "year": 1949, "award_age": 42}, {"index": 762, "category": "Physics",
  "country": "Japan", "date_of_birth": "1906-03-31T00:00:00",
  "date_of_death": "1979-07-08T00:00:00", "gender": "male", ... }]
```

你现在已经看到了开始创建一个简单的 API 有多么容易。有许多方法可以扩展它，但对于快速简单的原型开发来说，这是一个便捷的小型模式。

但是，如果你想要分页、身份验证以及一个成熟的 RESTful API 所能提供的众多其他功能呢？在下一章中，我们将看到如何使用一些出色的 Python 库（如 marmalade）轻松地将我们的简单数据 API 扩展为更强大、更可扩展的东西。

### 使用静态或动态交付

何时使用静态或动态交付很大程度上取决于具体情况，是一个不可避免的折衷选择。带宽因地区和设备而异。例如，如果你正在开发一个需要在农村环境中通过智能手机访问的可视化应用，其数据约束与在本地网络上运行的内部数据应用非常不同。

最终的指导原则是用户体验。如果开始时稍微等待一会儿让数据缓存，从而带来闪电般快速的 JavaScript 数据可视化，那么纯粹的静态交付可能就是答案。如果你允许用户切割和处理一个大型多变量数据集，那么如果没有令人恼火的长时间等待，这可能无法实现。作为一条粗略的经验法则，任何小于 200 KB 的数据集都应该可以使用纯粹的静态交付。当你进入兆字节级及以上的数据时，你可能就需要一个基于数据库的 API 来获取数据。

## 总结

本章阐述了 Web 服务器上文件的静态数据交付和数据的动态交付的基础知识，勾勒了一个基于 Flask 的简单 RESTful Web 服务器的框架。尽管 Flask 使创建基本数据 API 变得相当简单，但要添加诸如分页、选择性数据查询以及全套 HTTP 动词等功能，则需要多做些工作。在本书的第一版中，我借助了一些现成的 Python RESTful 库，但这些库的保质期往往很短，这可能是因为将一些单一用途的 Python 库串联起来以实现相同目的非常容易，并且更加灵活。这也是学习这些工具的好方法，因此构建这样一个 RESTful API 就是下一章的主题。



## 第13章

## 使用 Flask 构建 RESTful 数据接口

在第317页的“使用 Flask 构建简单数据接口”中，我们了解了如何利用 Flask 和 Dataset 构建一个非常简单的数据 API。对于许多简单的数据可视化应用，这种快速而简陋的 API 已经足够，但随着数据需求变得更为复杂，就需要一个遵循某些约定的 API 来处理数据的检索，有时还包括创建、更新和删除操作。¹ 在第124页的“使用 Python 消费 Web API 数据”中，我们介绍了 Web API 的类型，以及为何 RESTful² API 正获得其应有的重要地位。在本章中，我们将看到，将几个 Flask 库组合成一个灵活的 RESTful API 是多么容易。

### RESTful 的工具

正如在第317页的“使用 Flask 构建简单数据接口”中所看到的，数据 API 的基础非常简单。它需要一个服务器，能够接收 HTTP 请求，例如用于检索的 GET 请求，或更高级的动词如 POST（用于添加）或 DELETE。这些请求作用于类似 `api/winners` 的路由上，然后由提供的函数进行处理。在这些函数中，数据从后端数据库检索，可能通过数据参数（例如，附加到 URL 调用中的字符串 `?category=comic&name=Groucho`）进行过滤。然后，这些数据需要以某种请求的格式返回或序列化，几乎总是基于 JSON 的格式。对于这个数据往返过程，Flask/Python 生态系统提供了一些完美的库：

- Flask 用于服务器端工作
- Flask SQLAlchemy，一个 Flask 扩展，集成了 SQLAlchemy，我们首选的带有对象关系映射器（ORM）的 Python SQL 库
- Flask-Marshmallow，一个 Flask 扩展，增加了对 marshmallow 的支持，一个强大的 Python 对象序列化库

你可以使用 pip 安装所需的扩展：

```
$ pip install Flask-SQLAlchemy flask-marshmallow marshmallow-sqlalchemy
```

### 创建数据库

在第239页的“保存清洗后的数据集”中，我们了解了使用 `to_sql` 方法将 pandas DataFrame 保存到 SQL 是多么容易。这是一种存储 DataFrame 的非常方便的方式，但生成的表缺少一个主键字段来唯一标识表中的每一行。拥有主键是一种良好的实践，并且对于通过我们的 Web API 创建或删除行的目的来说，几乎是必不可少的。因此，我们将通过另一种途径创建我们的 SQL 表。

首先，我们使用 SQLAlchemy 构建一个 SQLite 数据库，为 winners 表添加一个主键 ID：

```python
from sqlalchemy import Column, Integer, String, Text
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker

Base = declarative_base()

class Winner(Base):
    __tablename__ = 'winners'
    id = Column(Integer, primary_key=True) # 1
    category = Column(String)
    country = Column(String)
    date_of_birth = Column(String) # 以字符串形式存储日期
    date_of_death = Column(String)
    # ...

# 创建 SQLite 数据库并启动会话
engine = sqlalchemy.create_engine('sqlite:///data/nobel_winners_cleaned_api.db')
Base.metadata.create_all(engine)
Session = sessionmaker(bind=engine)
session = Session()
```

我们指定了至关重要的主键来消除我们获奖者记录的歧义。请注意，我们将日期存储为字符串，以限制在序列化 `datetime` 对象时可能出现的任何问题。在将行提交到数据库之前，我们将转换这些 DataFrame 列：

```python
df['date_of_birth'] = df['date_of_birth'].astype(str)
df['date_of_death'] = df['date_of_death'].astype(str)
df.date_of_birth
#0     1927-10-08
#4     1829-07-26
#5     1862-08-29
..
```

现在，我们可以遍历 DataFrame 的行，将它们作为字典记录添加到数据库中，然后相对高效地将它们作为单个事务全部提交：

```python
for d in df_tosql.to_dict(orient='records'):
    session.add(Winner(**d))
session.commit()
```

手头有了我们格式良好的数据库，让我们看看如何用 Flask 轻松地服务它。

### Flask RESTful 数据服务器

这将是一个标准的 Flask 服务器，类似于第309页“使用 Flask 提供数据”中看到的。首先，我们导入标准的 Flask 模块以及 SQLAlchemy 和 marshmallow 扩展，并创建我们的 Flask 应用：

```python
from flask import Flask, request, jsonify
from flask_sqlalchemy import SQLAlchemy
from flask_marshmallow import Marshmallow

# 初始化应用
app = Flask(__name__)
```

现在是一些数据库特定的声明，使用 Flask 应用初始化 SQLAlchemy：

```python
app.config['SQLALCHEMY_DATABASE_URI'] =\
    'sqlite:///data/nobel_winners_cleaned_api_test.db'

db = SQLAlchemy(app)
```

我们现在可以使用 `db` 实例来定义我们的 `winners` 表，它继承自基声明模型。这与上一节中用于创建 `winners` 表的模式相匹配：

```python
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
        return "<Winner(name='%s', category='%s', year='%s')>" \
            % (self.name, self.category, self.year)
```

## 使用 marshmallow 进行序列化

marshmallow 是一个非常有用的小型 Python 库，它只做一件事，并且做得很好。引用[文档](https://marshmallow.readthedocs.io/)中的话：

> marshmallow 是一个与 ORM/ODM/框架无关的库，用于在复杂数据类型（如对象）与 Python 原生数据类型之间相互转换。

marshmallow 使用类似于 SQLAlchemy 的模式（Schemas），以实现将输入数据反序列化为应用级别的对象，并对这些输入数据进行验证。对于我们此处的目的，它的关键优势在于它能够从 SQLAlchemy 提供的 SQLite 数据库中获取数据，并将其转换为符合 JSON 格的数据。

要使用 Flask-Marshmallow，我们首先创建一个 marshmallow 实例（`ma`），并用 Flask 应用进行初始化。然后我们使用这个实例来创建一个 marshmallow 模式，以 SQLAlchemy 的 `Winner` 模型作为基础。该模式还有一个 `fields` 属性，允许你指定要序列化的（数据库）字段：

```python
ma = Marshmallow(app)

class WinnerSchema(ma.Schema):
    class Meta:
        model = Winner
        fields = ('category', 'country', 'date_of_birth', 'date_of_death', 'gender', 'link', 'name', 'place_of_birth', 'place_of_death', 'text', 'year', 'award_age')

winner_schema = WinnerSchema()  # 2
winners_schema = WinnerSchema(many=True)
```

1. 要序列化的数据库字段。

2. 我们声明两个模式实例，一个用于返回单条记录，另一个用于返回多条记录。

## 添加我们的 RESTful API 路由

现在主干已经就位，让我们设计几个 Flask 路由来定义一个小型的 RESTful API。作为第一个测试，我们将创建一个路由，返回数据库表中所有诺贝尔奖得主：

```python
@app.route('/winners/')
def winner_list():
    all_winners = Winner.query.all() ❶
    result = winners_schema.jsonify(all_winners) ❷
    return result
```

❶ 对 winners 表中所有行的数据库查询。

❷ 用于多行记录的 marshmallow 模式接受所有获奖者的结果，并将其序列化为 JSON。

我们将使用命令行的 `curl` 来测试这个 API：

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
    "place_of_birth": "Bah\u00eda Blanca , Argentina",
    "place_of_death": "Cambridge , England",
    "text": "C\u00e9sar Milstein , Physiology or Medicine, 1984",
    "year": 1984
  },
  {
    "award_age": 80,
    "category": "Peace", ...
  }, ...
]
```

现在我们有了一个可以返回所有获奖者的 API 端点。那么如何通过 ID（我们 winners 表的主键）检索单个记录呢？为此，我们使用 Flask 的路由模式匹配从 API 调用中获取 ID，并用它来进行特定的数据库查询。然后，我们使用单行 marshmallow 模式将结果序列化为 JSON：

```python
@app.route('/winners/<id>/')
def winner_detail(id):
    winner = Winner.query.get_or_404(id) ❶
```

¹ 这些创建、读取、更新和删除方法构成了 CRUD 这个首字母缩略词。
² 从本质上讲，RESTful 意味着资源通过无状态、可缓存的 URI/URL 进行标识，并通过 GET 或 POST 等 HTTP 动词进行操作。有关一点小争论，请参阅维基百科的见解和这个 Stack Overflow 帖子。



result = winner_schema.jsonify(winner)
return result

1 Flask-SQLAlchemy 提供了默认的 404 错误消息，如果查询无效，可以通过 marshmallow 序列化为 JSON。

使用 curl 测试，会返回预期的单个 JSON 对象：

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
    "place_of_birth": "Moscow , Russia",
    "place_of_death": "Brussels , Belgium",
    "text": "Ilya Prigogine , born in Russia , Chemistry, 1977",
    "year": 1977
}
```

能够在单次 API 调用中检索所有获奖者并非特别有用。让我们添加一些功能，通过请求中提供的参数来筛选这些结果。这些参数是 URL 查询字符串中找到的，以 `?` 开头，用 `&` 分隔，位于端点之后，例如，`http://nobel.net/api/winners?category=Physics&year=1980`。Flask 提供了一个 `request.args` 对象，它有一个 `to_dict` 方法，返回一个包含 URL 参数的字典。³ 我们可以使用它来指定我们的数据表过滤器，这些过滤器可以作为键值对使用 SQLAlchemy 的 `to_filter` 方法应用到查询上。这是一个简单的实现：

```
@app.route('/winners/')
def winner_list():
    valid_filters = ('year', 'category', 'gender', 'country', 'name') ①
    filters = request.args.to_dict()

    args = {name: value for name, value in filters.items()
            if name in valid_filters} ②
    # 此 for 循环与上面的字典推导
    # 功能相同
    # args = {}
    # for vf in valid_filters:
    # if vf in filters:
    #     args[vf] = filters.get(vf)
    app.logger.info(f'Filtering with the fields: {args}')
    all_winners = Winner.query.filter_by(**args)
    result = winners_schema.jsonify(all_winners)
    return result
```

³ 从技术上讲，URL 查询字符串构成一个多重字典，允许同一个键出现多次。出于我们 API 的目的，我们期望每个键只有一个实例，因此转换为字典是合适的。

❶ 这些是我们将允许用于筛选的字段。

❷ 我们遍历提供的筛选字段，并使用有效的字段创建我们的过滤器字典。这里我们使用 Python 的**字典推导**来构建 args 字典。

❸ 使用 Python 的字典解包来指定方法参数。

让我们使用 curl 测试我们的筛选功能，使用 `-d` (data) 参数来指定查询参数：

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
    "name": "Erwin Schrödinger",
    "place_of_birth": "Erdberg, Vienna, Austria",
    "place_of_death": "Vienna, Austria",
    "text": "Erwin Schrödinger , Physics, 1933",
    "year": 1933
  }
]
```

我们现在对获奖者数据集有了相当细粒度的筛选能力，对于许多数据可视化来说，这足以提供一个大型的、由用户驱动的数据集，根据需要从 RESTful API 获取数据。能够通过 API 或 Web 表单发布或创建数据条目是不时出现的需求之一，了解这一点很有好处。这意味着你可以使用 API 作为中央数据池，并从不同位置向其添加数据。使用 Flask 及其扩展也非常容易实现。

## 向 API 发布数据

Flask 路由接受一个可选的 `methods` 参数，用于指定接受的 HTTP 方法。GET 方法是默认值，但通过将其设置为 POST，我们可以将数据发布到此路由，数据包在 `request` 对象中可用，在本例中是 JSON 编码的数据。

我们添加另一个 `/winners` 端点，其 `methods` 数组包含 `POST`，然后使用 JSON 数据创建一个 `winner_data` 字典，用于在 `winners` 表中创建一个条目。然后将其添加到数据库会话，最后提交。使用 marshmallow 的序列化返回新条目：

```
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

使用 curl 测试返回预期结果：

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

**❶ 输入数据是 JSON 编码的字符串。**

也许对数据管理更有用的是能够更新获奖者数据的 API 端点。为此，我们可以对单个 URL 使用 HTTP PATCH 方法。与创建新获奖者的 POST 类似，我们遍历 `request.json` 字典，并使用任何有效的字段（在这种情况下，所有可供 marshmallow 序列化器使用的字段）通过 ID 更新获奖者的属性：

```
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

这里我们使用这个 API 补丁点来更新（出于演示目的）一位诺贝尔奖获得者的姓名和获奖年份：

```
$ curl http://localhost:5000/winners/3/ \
    -X PATCH \
    -H "Content-Type: application/json" \
    -d '{"name":"Morris Maeterlinck","year":"1912"}'
{
  "award_age": 49,
  "category": "Literature",
  "country": "Belgium",
  "date_of_birth": "1862-08-29",
  "date_of_death": "1949-05-06",
  "gender": "male",
  "link": "http://en.wikipedia.org/wiki/Maurice_Maeterlinck",
  "name": "Morris Maeterlinck",
  "place_of_birth": "Ghent , Belgium",
  "place_of_death": "Nice , France",
  "text": "Maurice Maeterlinck , Literature, 1911", ❶
  "year": 1912
}
```

**❶ 原始详情。**

此时，我们已经构建了一个有用的、有针对性的 API，能够根据细粒度的筛选条件获取数据，以及更新或创建获奖者。如果你想添加更多端点以涵盖更多数据库表，Flask 的路由样板代码和相关方法可能会变得有点混乱。Flask MethodViews 提供了一种将我们的端点 API 调用封装在单个类实例中的方法，使事情更整洁且更易于扩展。将我们现有的 API 转移到 MethodViews 很容易，减少的认知负荷将随着你的 API 变得更加复杂而获得回报。

## 使用 MethodViews 扩展 API

我们可以重用 API 的大部分代码，将其转移到 MethodViews 也会消除大量令人愉悦的样板代码。MethodViews 将端点及其关联的 HTTP 方法（GET、POST 等）封装在一个类实例中，可以轻松扩展和调整。要将我们的 winners 表转移到专用资源，我们只需将现有的 Flask 路由方法提取到一个 MethodView 类中，并进行一些小的调整。首先，我们需要导入 MethodView 类：

```
#...
from flask.views import MethodView
#...
```

SQLAlchemy 模型和 marshmallow 模式不需要更改。现在我们为 winners 集合创建一个 MethodView 实例，并提供相关 HTTP 方法的方法。我们可以重用现有的路由方法。然后我们使用 Flask app 的 `add_url_rule` 方法来提供一个端点，该视图将处理它：

```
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



为单独的表条目创建 HTTP 方法遵循相同的模式。我们还将添加一个删除方法作为良好实践。成功的 HTTP 删除应返回 204（无内容）HTTP 状态码和一个空的内容包：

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

> ❶ 命名的、模式匹配的参数会传递给所有 MethodView 的方法。

让我们使用 curl 来删除我们的一个获奖者，并指定详细输出：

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

通过在专用端点上使用 MethodView，我们省去了 Flask 大量的路由样板代码，使代码库更易于使用和扩展。举个例子，让我们看看如何添加一个非常方便的 API 功能：对数据进行分页或分块的能力。

### 对数据返回结果进行分页

如果你有大型数据集并预期会有大量结果集，那么能够以分页块的形式接收这些数据是一个非常有用的 API 功能；对于许多用例来说，它是至关重要的。

SQLAlchemy 有一个方便的 `paginate` 方法，可以对查询调用，返回指定页面大小的数据页面。要为我们的获奖者 API 添加分页，我们只需添加几个查询参数来指定页码和每页大小。我们将使用 `_page` 和 `_per-page`，并在它们前面加上下划线，以区别于我们可能应用的任何筛选查询。

这是修改后的 get 方法：

```python
class WinnersListView(MethodView):
    def get(self):
        valid_filters = ('year', 'category', 'gender', 'country', 'name')
        filters = request.args.to_dict()
        args = {name: value for name, value in filters.items()
                if name in valid_filters}
        app.logger.info(f'Filtering with the {args} fields')
        page = request.args.get('_page', 1, type=int)
        per_page = request.args.get('_per-page', 20, type=int)
        winners = Winner.query.filter_by(**args).paginate(page, per_page)
        winners_dumped = winners_schema.dump(winners.items)
        results = {
            "results": winners_dumped,
            "filters": args,
            "pagination": {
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

1. 分页参数带有合理的默认值。
2. 这里我们使用 SQLAlchemy 的 paginate 方法，传入我们的分页变量 `page` 和 `per_page`。
3. 我们返回分页结果以及其他任何有意义的内容。在分页字典中，我们提供有用的反馈——返回的页码和总数据集的大小。
4. 我们将使用此函数添加一些方便的 URL，以获取上一页或下一页。

按照惯例，返回上一页和下一页的 URL 端点非常有用，可以方便地获取整个数据集。我们有一个小的 `make_pagination_links` 函数来实现这一点，它将这些便捷的 URL 添加到分页字典中。我们将使用 Python 的 urllib 库来构造 URL 的查询字符串：

```python
#...
import urllib.parse
#...
def make_pagination_links(url, results):
    pag = results['pagination']
    query_string = urllib.parse.urlencode(results['filters']) ⬥

    page = pag['page']
    if page > 1:
        prev_page = url + '?_page=%d&_per-page=%d%s' % (page-1,
                                                        pag['per_page'],
                                                        query_string)
    else:
        prev_page = ''

    if page < pag['pages']: ⬥
        next_page = url + '?_page=%d&_per-page=%d%s' % (page+1,
                                                        pag['per_page'],
                                                        query_string)
    else:
        next_page = ''

    pag['prev_page'] = prev_page
    pag['next_page'] = next_page
```

1. 我们将从筛选查询中重新创建查询字符串，例如 `&category=Chemistry&year=1976`。urllib 的 parse 模块将筛选字典转换为格式正确的 URL 查询。
2. 在适当时添加上一页和下一页的 URL，并将任何筛选查询附加到结果中。

让我们使用 curl 来测试我们的分页数据。我们将添加一个筛选条件来获取所有诺贝尔物理学奖得主：

```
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
            "name": "François Englert",
            "place_of_birth": "Etterbeek , Brussels , Belgium",
            "place_of_death": null,
            "text": "François Englert , Physics, 2013",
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
        }
    ]
}}
```

❶ 这是第一页，所以没有上一页可用，但提供了下一页的 URL，以便于数据的获取。
❷ 一个结果数组，包含获奖者表中的前 20 位物理学家。

通过集成像 marshmallow 这样强大的库作为 Flask 扩展，无需依赖专用的 Flask RESTful 库（经验表明，这类库可能不会长久存在）就能轻松构建自己的 API。

## 使用 Heroku 远程部署 API

拥有一个像我们刚刚构建的本地开发数据服务器，对于原型设计、测试数据流以及处理那些大到无法舒适地作为 JSON（或等效格式）文件处理的数据集的数据可视化工作来说，是非常棒的。但这确实意味着任何想要尝试可视化的人，都需要运行一个本地数据服务器，这又增加了一件需要考虑的事情。这就是将数据服务器作为远程资源放在网上非常有用的地方。有各种方法可以实现，但可能在包括我在内的 Python 开发者中最受欢迎的方式是 Heroku，这是一个使部署 Flask 服务器变得相当简单的云服务。让我们通过将我们的诺贝尔数据服务器放到网上来演示这一点。

首先，你需要创建一个免费的 Heroku 账户。然后，你需要为你的操作系统安装 Heroku 客户端工具。

工具安装完成后，你可以通过在命令行运行 `login` 来登录 Heroku：

```
$ heroku login
heroku: Press any key to open up the browser to login or q to exit
>    Warning: If browser does not open, visit
>    https://cli-auth.heroku.com/auth/browser/...
heroku: Waiting for login…
Logging in… done
Logged in as me@example.com
```

现在你已经登录，我们将创建一个 Heroku 应用并将其部署到网上。首先，我们创建一个应用目录（`heroku_api`），并将我们的 Flask API 文件 `api_rest.py` 放入其中。我们还需要一个 `Procfile`、一个 `requirements.txt` 文件以及要提供服务的 SQLite 数据库 `nobel_winners_cleaned_api.db`：

```
heroku_api
├── api_rest.py
├── data
│   ├── nobel_winners_cleaned_api.db
├── Procfile
└── requirements.txt
```

`Procfile` 供 Heroku 使用，以了解部署什么以及如何部署。在本例中，我们将使用 Python 的 Gunicorn WSGI HTTP 服务器来处理与我们的 Flask 应用之间的 Web 流量，并将其作为 Heroku 应用运行。`Procfile` 如下所示：

```
web: gunicorn api_rest:app
```



除了Procfile，Heroku还需要知道应用要安装哪些Python库。这些库信息记录在*requirements.txt*文件中：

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

配置好Heroku的配置文件后，我们可以通过在命令行运行create命令来创建一个Heroku应用。

现在我们将使用git来初始化一个Git目录并添加现有文件：

```
$ git init
$ git add .
$ git commit -m "First commit"
```

Git初始化完成后，我们就可以创建我们的Heroku应用了：⁴

```
$ heroku create flask-rest-pyjs2
```

现在部署到Heroku只需一次git推送：

```
$ git push heroku master
```

每次你对本地代码库进行更改，只需将它们推送到Heroku，网站就会更新。

让我们用curl测试一下API，获取物理奖获得者列表的第一页：

```
$ curl -d category=Physics --get
    https://flask-rest-pyjs2.herokuapp.com/winners/
{"filters":{"category":"Physics"},"pagination":{"count":201,
    "next_page":"winners/?_page=2&_per-page=20&category=Physics","page":1,
    "pages":11,"per_page":20,"prev_page":""},"results":[{"award_age":81,
    "category":"Physics","country":"Belgium","date_of_birth":"1932-11-06",
    "date_of_death":"NaN","gender":"male","link":"http://en.wikipedia.org/wiki/
    Fran%C3%A7ois_Englert","name":"François Englert", ... }
```

## CORS

为了能从网页浏览器消费API，我们需要处理服务器数据请求的[跨源资源共享（CORS）](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)限制。我们将使用Flask CORS扩展并以默认模式运行，允许来自任何域的请求访问数据服务器。这只需要在我们的Flask应用中添加几行代码：

```
# ...
from flask_cors import CORS
# 初始化应用
app = Flask(__name__)
CORS(app)
```

**Flask-CORS库**可以用来指定哪些域被允许访问哪些资源。这里我们允许了普遍访问。

## 使用JavaScript消费API

要从Web应用/页面使用数据服务器，我们只需使用fetch来请求数据。这个示例通过持续获取页面直到next_page属性为空字符串来消费所有分页数据：

```
let data
async function init() {
  data = await getData('winners/?category=Physics&country=United States') ❶
  console.log(`${data.length} US Physics winners:`, data)
  // 将数据发送给合适的图表绘制函数
  drawChart(data)
}

init()

async function getData(ep='winners/?category=Physics'){ ❶
  let API_URL = 'https://flask-rest-pyjs2.herokuapp.com/'
  let data = []
  while(true) {
    let response = await fetch(API_URL + ep) ❷
      .then(res => res.json()) ❸
      .then(data => {
        return data
      })

      ep = response.pagination.next_page
      data = data.concat(response.results) // 添加页面结果
      if(!ep) break // 没有下一页，跳出循环
  }
  return data
}
```

+   ❶ 来自服务器的数据是异步的，所以我们使用异步函数来消费它。
❷ **await** 等待异步Promise自行解析，提供其值。
我们将响应数据转换为JSON，并在下一个then调用中传递，该调用返回服务器数据。

JS调用将预期结果输出到控制台：

```
89 US Physics winners:
[[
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
]]
```

我们现在有了一个基于Web的RESTful数据API，可以从任何地方访问（受我们的CORS限制）。正如你所看到的，低开销和易用性使得Heroku难以被超越。它已经运行了很长时间，并且已经成为一个非常成熟的设置。

## 总结

我希望本章已经证明，借助一些强大的扩展，轻松创建自己的RESTful API是可行的。要使其达到工业标准还需要大量工作和一些测试，但对于大多数数据可视化任务，这个API将提供处理大型数据集的能力，并允许用户自由探索。至少，它展示了如何轻松搭建一个开发服务器，让你能快速测试针对用户精炼数据集的可视化方法。仪表板是这类远程数据获取预期的一个领域。

使用Heroku轻松远程部署API的能力意味着可以对大型数据集进行切片和切块，而无需运行本地数据服务器——非常适合向客户或同事展示雄心勃勃的数据可视化。

# 第五部分
使用D3和Plotly可视化你的数据

在本书的这一部分，我们将在[第6章](#)中从网络上抓取并经过[第9章](#)清理的、来之不易的诺贝尔奖数据集，使用基于Python和JS的Plotly库以及强大的JS数据可视化库D3，将其转化为现代、引人入胜、交互式的Web可视化（参见[图V-1](#)）。

我们将详细介绍D3诺贝尔奖数据可视化的实现过程，并在此过程中获取D3和JavaScript知识。首先，让我们利用在[第11章](#)中获得的见解，想象一下我们的可视化应该是什么样子。

你可以在本书GitHub仓库的`nobel_viz`目录中找到此可视化的Python和JavaScript源代码（详情请参见[第3页](#)的“随附代码”）。

![](img/7a5d604429eaae7a8d5d0e870901869a_377_0.png)

图V-1。我们的数据可视化工具链：获取数据

![](img/7a5d604429eaae7a8d5d0e870901869a_377_1.png)

你可以在本书的GitHub仓库中找到本部分的代码。

## 第14章
### 使用Matplotlib和Plotly将你的图表带到Web

在本章中，我们将看到如何将你的pandas数据清洗和探索的成果带到Web上。通常，一个优秀的静态可视化是展示数据的好方法，我们将首先展示如何使用Matplotlib来做到这一点。有时用户交互可以真正丰富数据可视化——我们将看到如何使用Python的Plotly库在Jupyter notebook中创建交互式可视化，并将这些交互（UI）连同数据一起转移到网页上。

我们还将看到学习Plotly的Python库如何让你掌握一个原生的JavaScript库，这确实可以扩展你的Web数据可视化的可能性。我们将通过创建一些简单的JS UI来更新我们的原生Plotly图表来演示这一点。

### 使用Matplotlib创建静态图表

通常，最适合工作的图表是静态图表，其中创作者拥有完全的编辑控制权。Matplotlib的一个优势是它能够以广泛的格式生成印刷质量的图表，从高清Web PNG到SVG渲染，并带有能随文档大小完美缩放的矢量图元。

对于Web图形，通用且推荐的格式是可移植网络图形（PNG）格式，顾名思义，它是为此任务设计的。让我们从我们的诺贝尔探索（参见第11章）中选择几个图表，并以PNG格式将它们呈现到Web上，同时制作一个小演示。

在第284页的“国家趋势”中，我们看到，通过绝对数量衡量国家获奖情况，与考虑人口规模的人均衡量，呈现了非常不同的画面。我们为此制作了几个条形图。现在，让我们将这一探索性发现转化为一个演示。我们将使用垂直条形图，使国家名称更易阅读。

我们获取pandas绘图方法返回的Matplotlib轴对象，并用它进行一些调整，将其背景色更改为浅灰色（#eee），并添加一两个标签：

```
ax = df_countries[df_countries.nobel_wins > 2]\
    .sort_values(by='nobel_wins_per_capita', ascending=True)\
    .nobel_wins_per_capita.plot(kind='barh',\
        figsize=(5, 10), title="Relative prize numbers")
ax.set_xlabel("Nobel prizes per capita")
ax.set_facecolor("#eee")
plt.tight_layout()
plt.savefig("country_relative_prize_numbers.png")
```

+   1. 设定阈值，筛选至少获得三项奖项的国家。
2. 我们想要一个水平条形图（kind='barh）。
3. 使用tight_layout方法可以减少图表元素在保存的图像中丢失的几率。

我们对绝对数量执行相同的操作，生成两个水平条形图PNG。为了在Web上展示这些图表，我们将使用第4章中教授的一些HTML和CSS：

```
<!-- index.html -->
<div class="main">
  <h1 class="title">The Nobel Prize</h1>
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
```



## 适配屏幕尺寸

现代网络开发及相关数据可视化面临的一个挑战是，如何适配当前访问网络的众多设备。大多数时候，智能手机和平板电脑的平移和捏合/缩放功能意味着同一可视化内容可以在所有设备上使用。使可视化内容具备适应性并非易事，且很快就会遭遇组合爆炸的问题。通常，采用折中的布局是最佳的处理方式。

但有时，利用 CSS `media` 属性可以轻松实现根据设备屏幕尺寸调整样式，通常是通过屏幕宽度的变化来触发使用特定的样式。我们将使用刚刚创建的诺贝尔奖网页来演示这一点。

图 14-1 中的默认图表布局适用于大多数笔记本电脑或 PC 屏幕，但随着设备宽度的减小，图表和信息框会显得有点拥挤，信息框也会拉长以容纳文本。通过在设定宽度为 1000 像素时触发弹性盒模型（flex-box）的变化，我们可以使可视化内容在小屏幕设备上更易于阅读。

我们在此处添加一个媒体屏幕触发器，为宽度为 1000 像素或更小的设备应用不同的 `flex-direction` 值。我们不再将信息框和图表显示在同一行，而是将它们显示在单列中，并反转顺序以将信息框置于底部。结果如图 14-1（右）所示：

```
/* 当浏览器窗口宽度为 1000 像素或更窄时 */
@media screen and (max-width: 1000px) {
  #by-country-container {
    flex-direction: column-reverse;
  }
}
```

### 使用远程图片或资源

你可以通过获取共享链接并将其用作图片来源来使用远程资源，例如 Dropbox 或 Google 托管的图片。例如，以下 `img` 标签使用了 Dropbox 图片作为图 14-1 的内容，而非本地托管的图片：

```
<div class="chart">
  <img src="https://www.dropbox.com/s/422ugyhvfc0zg99/country_absolute_prize_numbers.png?raw=1" alt="">
</div>

<div class="chart">
  <img src="https://www.dropbox.com/s/n6rfr9kvuvir7gi/country_relative_prize_numbers.png?raw=1" alt="">
</div>
```

## 使用 Plotly 进行绘图

对于以 PNG 或 SVG 格式呈现的静态图表，Matplotlib 的可定制性非常强，尽管其 API 可能不够直观。但如果你希望你的图表具有任何动态/交互元素，例如通过按钮或选择器更改或筛选数据集的能力，那么你需要一个不同的绘图库，这正是 Plotly¹ 的用武之地。

**Plotly** 是一个基于 Python（及其他语言）的绘图库，与 Matplotlib 类似，可以在交互式 Jupyter notebook 会话中使用。它提供了广泛的图表形式，其中一些是 Matplotlib 库所不具备的，而且可以说比 Matplotlib 更易于配置。仅此一点，它就是一个有用的工具，但 Plotly 真正的亮点在于它能够将这些图表连同任何脚本化的交互小部件一起导出到网页上。

如前所述，用户交互和动态图表通常并非必需，但即使在这种情况下，Plotly 也有一些很好的增值功能，例如带有工具提示的信息，比如当鼠标悬停在条形图组上时，会显示特定的信息。

### 基础图表

让我们通过复制 **“奖项分配的历史趋势”** 一节（第 289 页）中的一个 Matplotlib 图表来看看 Plotly 的工作方式。首先，我们将从诺贝尔奖数据集中创建一个 DataFrame，显示三个地理区域的累计获奖数量：

```
new_index = pd.Index(np.arange(1901, 2015), name='year')

by_year_nat_sz = df.groupby(['year', 'country'])\
    .size().unstack().reindex(new_index).fillna(0)

# 我们的洲际国家列表是通过选取三大洲中
# 最多获奖的两到三个国家而创建的。
regions = [
    {'label':'N. America',
     'countries':['United States', 'Canada']},
    {'label':'Europe',
     'countries':['United Kingdom', 'Germany', 'France']},
    {'label':'Asia',
     'countries':['Japan', 'Russia', 'India']}
]
# 为 regions 列表中的每个字典创建一个新列（区域标签），
# 并对其包含的国家成员进行求和。
for region in regions:
    by_year_nat_sz[region['label']] =\
        by_year_nat_sz[region['countries']].sum(axis=1)
# 使用新区域列的累计和创建一个新的 DataFrame。
df_regions = by_year_nat_sz[[r['label'] for r in regions]].\
    cumsum()
```

¹ **Bokeh** 是一个不错的替代选择。

这将给我们一个名为 `df_regions` 的 DataFrame，其中包含各列的累计和：

```
   df_regions
country  N. America  Europe  Asia
year
1901            0.0     4.0    0.0
1902            0.0     7.0    0.0
1903            0.0    10.0    0.0
1904            0.0    13.0    1.0
1905            0.0    15.0    1.0
...
2010          327.0   230.0   36.0
2011          333.0   231.0   36.0
...
```

## Plotly Express

Plotly 提供了一个 **express 模块**，可以快速创建图表草稿，非常适合在 notebook 中进行探索性迭代。该模块提供了用于折线图、条形图等的高级对象，并且可以接受 pandas DataFrame 作为参数，自动解析列数据。我们刚刚创建的区域 DataFrame 可以直接由 Plotly Express 使用，只需几行代码就能构建一个折线图。这将生成 **图 14-2**（左）所示的图表：

```
# 导入 express 模块
import plotly.express as px
# 使用合适的 DataFrame 和 line 方法
fig = px.line(df_regions)
fig.show()
```

图 14-2. 使用 Plotly 生成的累计获奖数量图

> 你可以使用 DataFrame 的 `T` 运算符轻松地将 DataFrame 转置为所需的列形式。

请注意，默认情况下用作 x 轴的行索引标签，以及鼠标悬停时出现的工具提示，在此例中，它显示了关于该线段的信息。

另一点需要注意的是，图例标签取自分组索引，在此例中是“country”（国家）。我们可以通过将其重命名为更合理的名称（在此例中是“Regions”（区域））来轻松修复这个问题：

```
fig = px.line(df_regions, labels={'country': 'Regions'},
              line_dash='country', line_dash_sequence=['solid', 'dash', 'dot'])

fig.show()
```

Plotly 默认会为线条着色，但为了在本书的印刷版本中区分它们，我们可以调整它们的样式。为此，我们将 `line_dash` 参数设置为国家分组，并将 `line_dash_sequence` 设置为我们想要的线型。

Plotly Express 易于使用，并引入了一些新颖的图表类型。对于快速数据草图，它与直接在 DataFrame 上工作的 pandas 的 Matplotlib 封装器相竞争。但如果你想要对图表有更多控制，并真正利用 Plotly 的优势，我建议专注于使用 Plotly 图形对象（graph-objects）。这个 API 更复杂，但功能也强大得多。它还与 JavaScript API 相对应，这意味着你本质上是在学习两个库——正如我们将在本章稍后看到的，这是一件非常有用的事情。

## Plotly Graph-Objects

使用 Plotly graph-objects 需要更多的样板代码，但无论创建条形图、小提琴图、地图等，其模式本质上是相同的。其思路是使用一系列 graph-objects（如散点（线条模式下的线）、条形、蜡烛图、箱线图等）作为图形的数据。布局对象则用于提供图表的其他特性。

以下代码生成了图 14-2（右）所示的图表。请注意鼠标悬停时的自定义工具提示：

```
import plotly.graph_objs as go

traces = []
for region in regions:
    name = region['label']
    traces.append(
        go.Scatter(
```

³ 参见 Plotly 的线条样式选项：https://oreil.ly/zUyxK。
⁴ 请访问 Plotly 网站查看一些演示。



```python
x=df_regions.index,  # 年份
y=df_regions[name],  # 累计奖项数
name=name,
mode="lines",
hovertemplate=f"{name}<br>%{{x}}<br>%{{y}}<extra></extra>"
line=dict(dash=['solid', 'dash', 'dot'][len(traces)])
)
)
layout = go.Layout(height=600, width=600,\
xaxis_title="年份", yaxis_title="累计奖项数")
fig = go.Figure(traces, layout)
fig.show()
```

1.  我们将创建一个折线图对象数组，用作图表的数据。
2.  在线形模式下，散点对象中的点会被连接起来。
3.  你可以提供一个HTML字符串模板，该模板将在鼠标悬停时显示。该点处的x和y变量会被提供。
4.  Scatter对象有一个*line*属性，允许你设置各种线条属性，如颜色、线条样式、线条形状等。⁵ 为了在黑白印刷书籍中区分我们的线条，我们需要设置它们的样式。为此，我们使用traces数组的大小（len）作为样式数组的索引，按顺序设置线条样式。
5.  除了数据，我们还提供一个布局对象，定义诸如图表尺寸、坐标轴标题等。
6.  使用我们的图对象数组和布局创建一个图表。

## 使用Plotly进行地图可视化

Plotly的另一大优势是其地图库，特别是它与Mapbox生态系统集成的能力。Mapbox是网络上最强大的基于瓦片的地图资源之一。Mapbox的瓦片系统快速高效，为雄心勃勃的地图可视化提供了可能性。

让我们使用诺贝尔奖数据集来演示一些Plotly地图功能，旨在可视化奖项的全球分布。

首先，我们创建一个DataFrame，按获奖国家统计各类别的奖项数量，并通过汇总各类别数字添加一个“总计”列：

```python
df_country_category = df.groupby(['country', 'category'])\
    .size().unstack()
df_country_category['Total'] = df_country_category.sum(1)
df_country_category.head(3) # 前三行
#category   Chemistry  Economics  Literature  Peace  Physics  \
#country                                                    
#Argentina         1.0        NaN         NaN    2.0      NaN  
#Australia         NaN        1.0         1.0    NaN      1.0  
#Austria           3.0        1.0         1.0    2.0      4.0  
#  
#category   Physiology or Medicine  Total
#country                               
#Argentina                      2.0    5.0
#Australia                      6.0    9.0
#Austria                        4.0   15.0
```

我们将使用这个“总计”列对行进行筛选，将国家限制为那些至少获得过三次诺贝尔奖的国家。我们复制这个切片，以避免在尝试更改视图时出现任何pandas DataFrame错误：

```python
df_country_category = df_country_category.\
    loc[df_country_category.Total > 2].copy()
df_country_category
```

有了按国家统计的奖项数据，我们需要一些地理数据，即各国中心点（质心）的坐标。这是一个展示Geopy的好机会，这是一个很酷的小型Python库，专门用于此类工作以及其他许多地理功能。

首先，使用pip或等效工具安装：

```python
!pip install geopy
```

现在我们可以使用Nominatim模块根据我们的国家名称字符串提供位置信息。我们通过提供一个用户代理字符串来创建一个geolocator：

```python
from geopy.geocoders import Nominatim

geolocator = Nominatim(user_agent="nobel_prize_app")
```

使用geolocator，我们可以遍历DataFrame索引中的几个国家，以展示可用的地理数据：

```python
for name in df_country_category.index[:5]:
    location = geolocator.geocode(name)
    print("Name: ", name)
    print("Coords: ", (location.latitude, location.longitude))
    print("Raw details: ", location.raw)
#Name:  Argentina
#Coords:  (-34.9964963, -64.9672817)
#Raw details:  {'place_id': 284427148, 'licence': 'Data ©'
#OpenStreetMap contributors, ODbL 1.0. https://osm.org/
#copyright', 'osm_type': 'relation', 'osm_id': 286393,
#'boundingbox': ['-55.1850761', '-21.7808568', '-73.5605371',
#[...] }
```

让我们使用geolocator为DataFrame添加地理纬度（Lat）和经度（Lon）列：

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
```

```python
df_country_category.loc[:,'Lat'] = pd.Series(lats)
df_country_category.loc[:,'Lon'] = pd.Series(lons)
df_country_category
#category   Chemistry   Economics   Literature   Peace   Physics   \
#country                                                       
#Argentina        1.0         NaN          NaN      2.0       NaN   
#Australia        NaN         1.0          1.0      NaN       1.0   
#  
#category   Physiology or Medicine   Total          Lat          Lon
#country                                                       
#Argentina                      2.0     5.0 -34.996496  -64.967282
#Australia                      6.0     9.0 -24.776109  134.755000
```

我们将使用一些地图标记来反映不同国家的奖项数量。我们希望圆圈的大小反映奖项总和，因此需要一个小函数来获取适当的半径。我们将有一个scale参数来允许手动调整标记大小：

```python
def calc_marker_radius(size, scale=5):
    return np.sqrt(size/np.pi) * scale
```

与基本图表一样，Plotly Express提供了一个地图选项，允许使用pandas DataFrame快速创建地图。Express有一个专用的`scatter_mapbox`方法，返回一个图表对象。这里我们使用这个图表对象对地图布局进行一些更新，使用Plotly提供的免费地图样式之一（carto-positron）（参见图14-3）：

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

❶ 创建一个用于圆形标记半径的尺寸数组。

❷ mapbox接收用于标记放置的经纬度数组，以及我们计算出的尺寸数组。zoom表示摄像头在地球上空的位置，0.7是标准的全局默认值。

❸ hover_name给出鼠标悬停提示框的标题，data给出我们想要的任何额外信息，这里是Total列。

❹ Plotly提供了许多免费使用的地图样式瓦片集。

![](img/7a5d604429eaae7a8d5d0e870901869a_389_0.png)

与基本图表一样，Plotly也提供了一个更强大的数据+布局地图选项，遵循熟悉的模式，创建一个图表痕迹数组和一个布局来指定诸如图例框、标题、地图缩放等事项。以下是制作我们的诺贝尔地图的方法：

```python
mapbox_access_token = "pk.eyJ1Ij...JwFsbg" ❶

df_cc = df_country_category

site_lat = df_cc.Lat ❷
site_lon = df_cc.Lon
totals = df_cc.Total
locations_name = df_cc.index
layout = go.Layout(
    title='按国家统计的诺贝尔奖总数',
    hovermode='closest',
    showlegend=False,
    margin={'l':0,'t':0,'b':0,'r':0},
    mapbox=dict(
        accesstoken=mapbox_access_token,
        # 我们可以在这里设置地图详情，包括中心、俯仰和方位..
        # 试着调整这些。
        # bearing=0,
        # center=dict(
        #     lat=38,
        #     lon=-94
        # ),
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

1.  Plotly提供了许多免费的、基于开放街道地图的地图集，但要使用Mapbox特定的图层，你需要获取一个Mapbox访问令牌。这些令牌可供个人免费使用。
2.  我们将以更用户友好的形式存储DataFrame的列和索引。



生成的图如图14-4（左）所示。注意当鼠标悬停时显示的自定义提示框。图14-4（右）展示了一些用户交互的结果，通过平移和缩放突出显示了欧洲的奖项分布。

![](img/7a5d604429eaae7a8d5d0e870901869a_391_0.png)

图14-4. 使用 Plotly 的 graph-objects 进行映射

让我们扩展这个地图，添加一些自定义控件，使用按钮来选择要可视化的奖项类别。

## 使用 Plotly 添加自定义控件

Plotly 交互式地图的一个很酷的功能是，能够添加在 Python 中创建、并可以移植到 Web 端作为 HTML+JS 控件的自定义控件。在我看来，控件 API 有点笨拙，并且仅限于一小部分控件，但能够添加数据集选择器、滑块、过滤器等功能是一个巨大的优势。这里我们将在诺贝尔奖地图上添加几个按钮，允许用户按类别筛选数据集。

在继续之前，我们需要将按国家和类别统计奖项的 DataFrame 中非数字的奖项替换为零，以避免 Plotly 的标签错误。你可以在前两行中看到这些内容：

```
df_country_category.head(2)
# Out:
# category Chemistry Economics Literature Peace Physics \
# country
# Argentina         1.0        NaN         NaN    2.0      NaN
# Australia         NaN        1.0         1.0    NaN      1.0
```

一行 pandas 代码就能用零填充这些 NaN 值，并且是原地修改：

```
df_country_category.fillna(0, inplace=True)
```

这将涉及一个与之前略有不同的 Plotly 模式。我们将首先使用 `layout` 创建图形，然后通过遍历诺贝尔奖类别，使用 `add_trace` 添加数据跟踪，并在过程中向按钮数组添加按钮。

然后，我们将使用 layout 的 update 方法将这些按钮添加到布局中：

```
# ...
categories = ['Total', 'Chemistry', 'Economics', 'Literature',\
              'Peace', 'Physics', 'Physiology or Medicine',]
# ...
colors = ['#1b9e77','#d95f02','#7570b3','#e7298a','#66a61e','#e6ab02','#a6761d']
buttons = []
# ... 按照之前的方式定义 layout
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
    # 我们从一个每个类别（包括 'Total'）对应一个 False 的布尔掩码数组开始
    # 在 Python 中 [True] * 3 == [True, True, True]
    mask = [False] * len(categories)
    # 现在我们将与当前类别对应的掩码索引设置为 True
    # 即按钮 'Chemistry' 的掩码为 [False, True, False, False, False, False]
    mask[categories.index(category)] = True
    # 现在我们可以使用这个布尔掩码向我们的按钮列表添加一个按钮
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

1.  类别标记集最初是不可见的——只显示默认的 Total（总计）。
2.  我们使用掩码为此按钮设置一个可见性数组，该数组将仅使关联的类别数据标记可见。
3.  现在我们将按钮添加到布局中，调整方向（向下）并使用 x 和 y 定位，将按钮组的中心垂直放置，按钮框锚定在左侧。

点击按钮（见图14-5）会通过应用按钮的可见性掩码来显示与该类别相关的数据标记。虽然这感觉有点笨拙，但它是通过按钮按压筛选数据的可靠方法。与本章后面将要介绍的 JavaScript+HTML 控件不同，你无法对按钮进行太多的样式设计。

![](img/7a5d604429eaae7a8d5d0e870901869a_393_0.png)

*图14-5. 向 Plotly 地图添加自定义控件*

## 使用 Plotly 从 Notebook 转换到 Web

现在我们的 Plotly 图表已经在 notebook 中显示了，让我们看看如何将它们转移到一个小型的 Web 演示文稿中。我们将使用 Plotly 离线模块中的 plot 函数来生成所需的可嵌入 HTML+JS，所以让我们先导入它：

```
from plotly.offline import plot
```

使用 plot，我们可以从图形创建一个可嵌入的字符串，该字符串可以直接用于 Web。它包含引导 Plotly JavaScript 库和创建图表所需的必要 HTML 和 JavaScript 标签：

```
embed_string = plot(fig, output_type='div', include_plotlyjs="cdn")
embed_string
#'<div>                        <script type="text/javascript">window.PlotlyConfig
#= {MathJaxConfig: 'local'};</script>\n     <script src="https://cdn.plotly/
#plotly-2.9.0.min.js"></script>           <div
#id="195b2d71-f59d-4f8a-a40a-3b8c797a918b" class="plotly-graph-div"
#style="height:600px; width:600px;"></div>     <script type="text/
#javascript"> [...]   </script>
#</div>'
```

如果我们整理一下这个字符串，会发现它分解为四个部分：一个包含图表 ID 的 HTML div 标签和一些 JavaScript，其中包含将数据和布局作为参数传递的 newPlot 调用：

```
<div>
  <!-- (1) JavaScript Plotly 配置，与 JavaScript (.js) 文件一起放置 -->
  <script type="text/javascript">window.PlotlyConfig = {MathJaxConfig: 'local'};
  </script>
  <!-- (2) 放置在 HTML 文件底部，从云端（内容分发网络）导入 Plotly 库 -->
  <script src="https://cdn.plot.ly/plotly-2.9.0.min.js"></script>
  <!-- 为图表创建一个 content div，带有 ID 标签（将被填充）
    (3) !! 将此 div 放在代码笔的 HTML 部分 !! -->
  <div id="4dbeae4f-ed9b-4dc1-9c69-d4bb2a20eaa7" class="plotly-graph-div"
      style="height:100%; width:100%;"></div>

  <script type="text/javascript">
    // (4) 此标签内的所有内容都放入一个 JavaScript (.js) 文件 -->
    window.PLOTLYENV=window.PLOTLYENV || {};
    // 通过 ID 获取上面的 'div' 标签，并使用嵌入的数据和注释
    // 对其调用 Plotly 的 JS API
    if (document.getElementById("4dbeae4f-ed9b-4dc1-9c69-d4bb2a20eaa7"))
    {
                     Plotly.newPlot("4dbeae4f-ed9b-4dc1-9c69-d4bb2a20eaa7",
                     [{"mode":"lines","name":"Korea, South",
                     "x": [0,1,2,3,4,5,6,7,8,9,10,11,12,...]}])
    };
  </script>
</div>
```

虽然我们可以直接将 HTML+JS 粘贴到网页中看到图表渲染，但更好的做法是将 JS 和 HTML 关注点分离。首先，我们将图表 div 放在一个带有一些标题的小型网页中，为信息框等添加一些容器：

```
<!-- index.html -->
<div class="main">
    <h1 class="title">诺贝尔奖</h1>
    <h2>使用 Plotly 从 Notebook 到 Web</h2>

    <div class="intro">
        <p>挖掘出的一些数据精华 [...]</p>
    </div>

    <div class="container" id="by-country-container">

        <div class="info-box">
            <p>此图表显示了按地区划分的累积诺贝尔奖获奖情况，取每个地区的前两三个获奖最多的国家。[...]</p>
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

① 由 Plotly 生成的、具有与 JavaScript 图表对应的 ID 的 div 容器。

② 由 Plotly 生成的用于导入 JS 图表库的 script 标签。

我们将剩余两个 JavaScript 标签的内容放入一个 *plotly_charts.js* JS 文件中：

```
// scripts/plotly_charts.js
window.PLOTLYENV=window.PLOTLYENV || {};
if (document.getElementById("bd54c166-3733-4b20-9bb9-694cfff4a48e")){ ①
    Plotly.newPlot("bd54c166-3733-4b20-9bb9-694cfff4a48e", ②
        [{"hovertemplate":"N. America<br>%{x}<br>$%{y}<extra></extra>", ③
          "mode":"lines", "name":"N. America",
          "x":[1901,1902,1903,1904,1905,1906,1907,1908,1909,1910,1911,1912,1913,
               1914,1915,1916,1917,1918,1919,1920,1921,1922,...]}])
}
```

① 检查是否包含正确 ID 的 div 存在。



2. Plotly的newPlot方法将在指定的容器中构建图表。
3. 一个图表对象数组，此处包含将图表从notebook转移到网页所需的所有数据（x和y数组）。

页面加载时，Plotly库的newPlot方法使用嵌入式数据和布局运行，并在由ID指定的div容器中用JS构建图表。这会生成如图14-6所示的网页。

![](img/7a5d604429eaae7a8d5d0e870901869a_396_0.png)

*图14-6. 使用Plotly从notebook到网页*

所有用Python Plotly生成的图表都可以通过这种方式转移到网页。如果你计划使用不止一两个图表，我建议为每个图表使用单独的JS文件，因为嵌入的数据可能导致文件非常长。

## 使用Plotly的原生JavaScript图表

能够轻松地将喜爱的图表从notebook转移到网页很棒，但如果你需要进行精细化调整，就需要在notebook和网页开发之间来回切换。这可能会变得烦人。Plotly真正酷的一点是，你相当于在免费学习一个JavaScript图表库。Python和JS的图表模式非常相似，因此将图表代码从Python转换为JS，以及从头开始编写JS图表都很容易。让我们通过将一个seaborn图表转换为JavaScript Plotly图表来演示这一点。

在第296页的“获奖年龄”中，我们使用seaborn生成了一些小提琴图。要将它们转移到网页上，我们首先需要一些数据。转移小型数据集的一个有用方法是将细化后的数据集转换为JSON，然后复制生成的字符串，将其粘贴到JS文件中，然后将字符串解析为JS对象。首先，我们使用pandas创建一个只包含award_age和gender列的小数据集，然后生成所需的JSON对象数组：

```
df_select = df[['gender', 'award_age']]
df_select.to_json(orient='records')
#'[{"gender":"male","award_age":57},{"gender":"male","award_age":80},
#{"gender":"male","award_age":49},{"gender":"male","award_age":59},
#{"gender":"male","award_age":49},{"gender":"male","award_age":46},...]'
```

我们可以获取JSON字符串，将其粘贴到JS文件中，并使用内置的JSON库将字符串解析为JS对象数组：

```
let data = JSON.parse('[{"gender":"male","award_age":57}
', '{"gender":"male","award_age":80},
'{"gender":"male","award_age":49},{"gender":"male","award_age":59},
'{"gender":"male","award_age":48}, ... ]')
```

有了数据，我们需要一点带有图表容器（ID为award_age）的HTML框架来容纳Plotly图表：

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

- ❶ 我们将使用此容器的ID来告诉Plotly在哪里构建图表。

我们现在可以构建我们的第一个JS原生Plotly图表。其模式与我们在notebook中看到的Python Plotly图表相似。首先，我们使用一些图表对象创建一个数据数组（traces），然后创建一个布局来提供标题、标签、颜色等。然后我们使用newPlot来构建图表。与Python的主要区别在于newPlot的第一个参数是要在其中构建图表的容器的ID：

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

- 1. 按照通常的Plotly模式，我们首先创建一个图表对象数组。
2. 我们使用JS数组的map方法和简写箭头函数来生成获奖者性别和年龄的数组。
3. Plotly会将图表渲染到ID为'award_age'的div容器中。

生成的小提琴图如图14-7所示。

![](img/7a5d604429eaae7a8d5d0e870901869a_398_0.png)

如你所见，Plotly的JS API与Python的匹配，而且如果说有什么不同的话，就是更加简洁。将数据传递与图表构建分离使得代码库更易于处理，并且意味着调整和优化不需要返回Python API。对于小型数据草图，解析JSON字符串可以快速完成任务。

但如果你想手头有更大的数据集，并真正利用JS web环境的强大功能，标准的数据传递方式是通过JSON文件。⁶ 对于几兆字节的数据集，这为数据可视化者提供了最大的灵活性。

### 获取JSON文件

将数据传递到网页的另一种方法是将DataFrame导出为JSON，然后使用JavaScript获取它，进行任何必要的进一步处理，然后将其传递给原生JS图表库（或D3）。这是一个非常灵活的工作流程，为JS数据可视化提供了最大的自由。

这种分工，让Python专注于其数据处理优势，JavaScript专注于其卓越的数据可视化能力，提供了一个数据可视化的最佳结合点，也是制作有抱负的网页数据可视化最常见的方法。

首先，我们将使用专用方法将我们的诺贝尔获奖者DataFrame保存为JSON。通常我们希望数据采用对象数组的形式，这需要'orient'参数为'records'：

```
df.to_json('nobel_winners.json', orient='records')
```

有了JSON数据集，让我们用它来使用JavaScript API生成一个Plotly图表，如上一节所示。我们需要一点HTML，包括一个带ID的容器来构建图表，以及一个script链接来导入我们的JS代码：

```
<!-- index.html -->
<link rel="stylesheet" href="styles/index.css">

<div class="main">
  <h1 class='title'>The Nobel Prize</h1>
  <!-- ... -->
  <div class="chart-wrapper">
    <div class='chart' id='gender-category'> </div> ❶
  </div>
</div>
</div>

<script src="https://cdn.plot.ly/plotly-2.9.0.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/d3/7.4.2/d3.min.js"></script>
<script src="scripts/index.js"></script> ❷
```

6 对于使用大型数据集的高级、用户驱动的数据可视化，带有API的数据服务器是另一种途径。

- 1. 我们将使用此ID来告诉Plotly在哪里构建图表。
2. 从scripts文件夹导入index JS文件。

在我们的JS入口点中，我们使用D3的json实用方法导入诺贝尔获奖者数据集，并将其转换为JS对象数组。然后我们将数据交给一个makeChart函数，Plotly将在其中施展其魔力：

```
// scripts/index.js
d3.json('data/nobel_winners.json').then(data => {
  console.log("Dataset: ", data)
  makeChart(data)
})
```

控制台显示我们的获奖者数组：

```
[
  {category: 'Physiology or Medicine', country: 'Argentina',
   date_of_birth: -1332806400000, date_of_death: 1016928000000,
   gender: 'male', ...},
  {category: 'Peace', country: 'Belgium',
   date_of_birth: -4431715200000, date_of_death: -1806278400000,
   gender: 'male', ...}
  [...]
]
```

在makeChart函数中，我们使用D3非常方便的rollup方法按性别和类别对我们的诺贝尔数据集进行分组，然后通过获取返回的成员数组的长度来提供组大小：

```
function makeChart(data) {
  let cat_groups = d3.rollup(data, v => v.length, ①
                      d=>d.gender, d=>d.category)
  let male = cat_groups.get('male')
  let female = cat_groups.get('female')
  let categories = [...male.keys()].sort() ②

  let traceM = {
    y: categories,
    x: categories.map(c => male.get(c)), ③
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
  let layout = {barmode: 'group', margin: {l:160}} ❹

  Plotly.newPlot('gender-category', traces, layout)
}
```

❶ 从获奖者对象数组中，rollup按性别分组，然后按类别分组，并以JS Map的形式提供结果组的数组大小/长度：{male: {Physics: 199, Economics: 74, ...}, female: {...}}。

❷ 我们使用JS ...展开运算符从类别键生成一个数组，然后对其进行排序以生成我们水平条形图的y值。

❸ 我们将排序后的类别映射到它们的组值，以提供条形图的高度。

❹ 我们增加水平条形图的左边距以容纳长标签。

生成的条形图如图14-8所示。有了完整的诺贝尔获奖者数据集，很容易生成各种图表，而无需从Python切换到JS环境。Plotly API非常直观且易于发现，使其成为数据可视化工具集的绝佳补充。让我们看看通过几个HTML+JS自定义控件扩展它有多么容易。



# 诺贝尔奖

## 使用Plotly从笔记本到网页

从诺贝尔奖得主数据集（2016年）中挖掘出的一些数据精华。

![Plotly图表展示按性别和类别划分的诺贝尔奖得主](img/7a5d604429eaae7a8d5d0e870901869a_402_0.png)

该图表显示了按奖项类别划分的男女诺贝尔奖得主总数之间的巨大差异。

并非所有类别的不平等程度都相同，经济学几乎完全是男性的领域，而文学和和平奖则接近得多。在科学领域，女性在生理学或医学方面的表现优于物理学或化学。

图14-8. 使用Plotly JS的条形图

## 使用JavaScript和HTML实现用户驱动的Plotly

正如我们在第354页“使用Plotly添加自定义控件”中所见，Plotly允许您在Python中添加自定义控件，如按钮或下拉菜单，这些控件可以转换为由JS驱动的HTML控件。虽然这是Plotly一个非常有用的功能，但它在这些小部件的放置和样式方面有些局限。更新Plotly网页图表的另一种方法是使用原生的JS+HTML控件来更改图表、过滤数据集或调整样式。事实证明这相当容易实现，并且只需要一点JS知识，它代表了一种更灵活、更强大的控件设置。

让我们使用我们在第359页“使用Plotly创建原生JavaScript图表”中刚刚构建的其中一个图表来演示一些JS自定义控件。我们将添加一个下拉菜单，允许用户更改显示的x轴分组。两个明显的选项是现有的按性别细分，以及一个按奖项类别分组的年龄分组。

首先，我们将在页面上添加一个HTML下拉菜单（select），并使用一些flex-box CSS使其居中：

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

❶ 此select标签将包含用JS和D3添加的option标签。

一些CSS将使控件容器中的任何控件居中并调整字体样式：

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

现在我们有了一些HTML基础，我们将使用一些JS和D3来将select标签添加到我们的分组控件中。但首先，我们将调整Plotly图表函数，使其能够用新的分组进行更新。JSON数据像以前一样导入，但现在数据被存储为一个局部变量，并用于更新Plotly小提琴图。这个updateChart函数使用Plotly的`update method`来创建绘图。它的工作方式类似于`newPlot`，但旨在在数据或布局发生变化时被调用，以高效地重绘图表以反映任何更改。

我们还有一个新的`selectedGroup`变量，它将在下拉选择中用于更改被绘制的字段：

```javascript
let data
d3.json("data/nobel_winners.json").then((_data) => {
  console.log(_data);
  data = _data
  updateChart();
});
```

```javascript
let selectedGroup = 'gender'
```

```javascript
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

❶ `selectedGroup`变量允许用户更改x轴分组。

❷ 我们希望奖项分组按字母顺序显示（从*化学*开始），因此对布局进行此更改。

❸ 我们调用update来代替newPlot，它具有相同的签名，但用于反映数据（traces）或布局的更改。

有了updateChart方法，我们现在需要添加select选项和一个回调函数，当用户更改奖项分组时调用它：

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

❶ 对于每个可用分组，我们使用D3通过ID选择下拉菜单，并附加一个`<option>`标签，其文本和值设置为分组字符串。

❷ 这确保了初始选择是`selectedGroup`的值，方法是将selected属性设置为true。

❸ 我们使用D3在做出选择时添加一个回调函数。这里我们获取选项（gender或category）的值，并用它来设置`selectedGroup`变量。然后我们更新图表以反映这一更改。

现在布线已经完成，我们有了一个分组下拉菜单，它可以改变小提琴图以反映所选的分组。图14-9显示了选择奖项类别分组的结果。请注意，Plotly贴心地旋转了类别分组标签以防止重叠。

![带有下拉控件的Plotly图表](img/7a5d604429eaae7a8d5d0e870901869a_406_0.png)

图14-9. 添加下拉菜单来控制Plotly

我们将在后面的章节中看到更多HTML控件的实际应用，其中将演示按钮和单选框。在JS中创建控件比Python驱动的选项灵活得多，代价是需要少量的前端开发技巧。

## 总结

在本章中，我们已经了解了如何将笔记本探索中最好的图表转换为网页演示。有许多可用选项，从静态PNG（可能带有一些额外的Matplotlib样式）到交互式Plotly图表（使用自定义JavaScript控件）。数据可以嵌入在Plotly图表调用中，使用Plotly的离线库生成，或作为JSON字符串（适用于数据草图）或文件导入。

Plotly是一个很好的图表库，在学习Python API时，您几乎也学习了JS API——这是一个很大的优势。对于常规和一些专业（例如机器学习）图表，它是一个很好的选择。对于任何更定制或更复杂的东西，D3提供了更多的能力，正如我们将在接下来的章节中看到的那样。

# 第15章

## 设想诺贝尔奖可视化

在第13章中，我们探讨了诺贝尔奖数据集，寻找基于数据的有趣方面来讲述引人入胜且具有教育意义的故事。我们发现了一些有趣的精华，其中包括：

- Maria Goeppert，除了居里夫人之外唯一获得物理学诺贝尔奖的女性物理学家
- 二战后美国诺贝尔奖的激增，超过了欧洲三大获奖国英国、德国和法国的下降总数
- 大洲奖项分布的差异
- 当按人口规模调整奖项总数时，斯堪的纳维亚国家的主导地位

这些以及许多其他叙述需要特定类型的可视化。比较各国诺贝尔奖数量可能最好通过传统的条形图来实现，而地理奖项分布则需要地图。在本章中，我们将尝试设计一个现代的、交互式的可视化，融入我们在探索数据集时发现的一些关键故事。

### 它是为谁设计的？

设想可视化时的首要考虑是其目标受众。打算在画廊或博物馆展示的可视化可能与打算用于内部仪表板的可视化非常不同，即使它们可以使用相同的数据集。本书预期的诺贝尔奖可视化的主要约束是它必须教授D3的关键子集以及创建现代交互式网页可视化所需的JavaScript。它是一个相当非正式的数据可视化，应该具有娱乐性和信息性。它不需要专业观众。



### 选择视觉元素

我们诺贝尔奖可视化的第一个约束是，它必须足够简单，以便教学并提供一组关键的D3技能。但即使没有这个约束，限制任何可视化的范围也可能是明智的。这个范围在很大程度上取决于上下文，但正如许多学习环境一样，少即是多。过多的交互性有可能让用户不堪重负，并稀释我们可能希望讲述的任何故事的影响力。

考虑到这一点，让我们来看看我们希望包含的关键元素以及它们将如何进行视觉安排。

某种形式的菜单栏是必需的，它允许用户与可视化进行交互并操作数据。其功能将取决于我们选择讲述的故事，但它肯定会提供某种方式来探索或过滤数据集。

理想情况下，可视化应该按年份显示每个奖项，并且当用户通过菜单栏细化数据时，显示应自动更新。考虑到国家和区域趋势的重要性，应该包含一张地图，突出显示选定的获奖国家并给出其获奖数量的指示。条形图是比较各国获奖数量的最佳方式，它也应能动态适应任何数据变化。还应该有一个选择，是衡量各国的绝对获奖数量，还是考虑各自人口规模后的人均获奖数量。

为了个性化可视化，我们应该能够选择个人获奖者，在有可用图片时显示图片，以及显示我们从维基百科抓取的简短传记。这需要一个当前选定获奖者的列表和一个用于显示所选个人的窗口。

上述元素提供了足够的范围来讲述我们在上一章发现的关键故事，并且稍加润色就能适配到标准的表格尺寸中。

我们的诺贝尔奖可视化在所有设备上使用固定尺寸，这意味着要迁就具有更高分辨率的大型设备，以便适配较小的设备，如上一代智能手机或平板电脑。我发现对于许多可视化工作，固定尺寸能让你对视觉内容块、信息框、标签等的特定放置位置有急需的控制力。对于一些可视化，特别是多元素仪表板，可能需要不同的方法。响应式网页设计试图调整你的可视化的外观，以针对特定设备进行优化。一些流行的CSS库（如Bootstrap）会检测设备尺寸（例如，分辨率为1,280×800像素的平板电脑），并更改所应用的样式表，以便充分利用可用的屏幕空间。如果你需要精确定位视觉元素的位置，为你的可视化指定固定尺寸并在其中使用绝对定位是可行之道。然而，你应该意识到响应式网页设计的挑战，尤其是在需要构建多组件仪表板等类似情况时。

现在让我们着手确定我们诺贝尔奖可视化各个元素的外观、风格和要求，从主要的用户控件——菜单栏开始。

## 菜单栏

交互式可视化是由用户选择选项、点击元素、操作滑块等操作驱动的。这些操作允许用户定义可视化的范围，这就是为什么我们要首先处理它们。我们的用户控件将以工具栏的形式出现在可视化的顶部。

驱动有趣发现的一种标准方式是允许用户在关键维度上过滤数据。我们诺贝尔奖可视化明显的选项是类别、性别和国家，这是我们在上一章探索的重点。这些过滤器应该是累积的，因此，例如，选择性别为女性、类别为物理学，应该返回两位获奖的女性物理学家。除了这些过滤器，我们还应该有一个单选按钮来选择国家获奖者的绝对数量或人均数量。

图15-1显示了一个满足我们要求的菜单栏。它位于我们可视化的顶部，包含用于过滤所需维度的选择器和一个用于选择我们国家获奖者度量（绝对或人均）的单选按钮。

菜单栏将位于我们可视化核心组件的上方，该组件是一个显示所有诺贝尔奖随时间变化的图表。让我们接下来描述它。

### 按年份划分的奖项

上一章展示了按国家划分的诺贝尔奖的许多有趣历史趋势。我们还看到，尽管近年来女性获奖者有所增加，但在科学领域她们仍然远远落后。允许发现这些趋势的一种方法是将所有诺贝尔奖显示在时间轴上，并提供过滤器，以便按性别、国家和类别（使用刚才讨论的菜单栏）选择奖项。

如果我们使可视化宽度为1,000像素，那么要覆盖114年的奖项，每个奖项大约有8个像素的空间，足以区分它们。任何一年颁发的最高奖项数量是14个，发生在2000年，这使得该元素的最小高度为8×14像素，约120像素。一个按类别用颜色编码的圆圈似乎是表示单个奖项的好方法，给我们一个类似于图15-2所示的图表。

单个奖项是可视化的核心，因此我们将这个时间轴显著地放在顶部，在我们的中心元素之上，该元素应该是一张地图，反映奖项的国际性质，并允许用户看到任何全球趋势。

### 显示选定获奖国家的地图

地图绘制是D3的优势之一，提供多种全球投影方式，从经典的墨卡托投影到3D球形呈现。虽然地图显然具有吸引力，但它们也经常被滥用，在呈现非地理数据时可能不恰当。例如，除非你很小心，否则大型地理区域，如欧洲国家或美国各州，往往会显得比小区域更重要，即使后者的人口要多得多。当你展示人口统计信息时，这种偏差很难避免，并可能导致误传。

但诺贝尔奖是一个国际性的奖项，按大洲划分的奖项分布也很有意义，这使得世界地图成为描绘过滤数据的好方法。如果在每个国家中心叠加一个实心圆圈来反映奖项度量（绝对或人均），那么我们就能避免偏向于较大的陆地。在欧洲，有许多陆地面积相对较小的国家，这些圆圈会相互重叠。通过使它们略微透明，我们仍然可以看到叠加的圆圈，并且通过增加不透明度，可以感受到奖项密度。**图15-3**展示了这一点。

我们将为地图提供一个小小的工具提示，这既是演示如何构建这个便捷视觉组件的方式，也有助于识别国家名称。**图15-4**展示了我们的目标。

最后一个较大的元素将放置在地图下方：一个条形图，允许用户清楚地比较各国的诺贝尔奖数量。

### 显示各国获奖者数量的条形图

有大量证据表明，条形图非常适合进行数值比较。一个可重新配置的条形图为我们的可视化提供了很大的灵活性，使其能够呈现用户指导的数据过滤、度量选择（即绝对数量与人均数量）等的结果。

图15-5展示了我们将用于比较选定国家获奖数量的条形图。坐标轴刻度和条形都应该动态响应用户交互，由菜单栏驱动（见图15-1）。条形图状态之间的动画过渡将是很好的（正如我们将在第432页的“过渡”中看到的），这在D3中几乎是免费获得的。除了美观，有理由认为这样的过渡也是有效的沟通方式。有关动画过渡在数据可视化中的有效性的一些见解，可以参见斯坦福大学的这篇论文。

在地图和条形图旁边，我们将放置一个当前选定获奖者的列表和一个传记框，允许用户了解关于个别获奖者的信息。

### 选定获奖者列表

我们希望用户能够选择个人获奖者，并在有可用信息时显示其小传和图片。实现这一点最简单的方法是有一个列表框，显示当前选定的获奖者，这些获奖者使用菜单栏选择器从完整数据集中筛选出来。按年份降序排列这些获奖者是一个合理的默认设置。虽然我们可以允许列表按列排序，但这似乎是一个不必要的复杂化。



### 带图片的迷你传记框

诺贝尔奖授予个人，每个人都有一段故事。为了使我们的可视化既人性化又丰富，我们应该使用从维基百科抓取的个人迷你传记和图片（参见第6章），来展示从列表元素中选择个人的结果。

图15-7显示了一个传记框，其顶部彩色边框表示奖项类别，颜色与我们的时间图表（图15-2）共享，右上角有照片（如果有），以及维基百科传记条目的前几段文字。

![](img/7a5d604429eaae7a8d5d0e870901869a_415_0.png)

图15-7. 所选获奖者的迷你传记，附带图片（如果有）

传记框完成了我们的视觉组件集合。现在我们可以将它们组合在指定的1,000×800像素框架中。

### 完整的可视化

图15-8展示了我们完整的诺贝尔奖可视化，包含五个关键元素，加上最顶部的用户控制，全部排列在1,000×800像素的框架内。因为我们决定时间线应该占据首要位置，而全球地图则占据了中心位置，其他元素自行排序。柱状图需要额外宽度来容纳所有58个国家的标签柱，而选定获奖者的列表和迷你传记则完美地排列在右侧。

![](img/7a5d604429eaae7a8d5d0e870901869a_416_0.png)

在进入下一章之前，让我们总结一下我们的设想，在那里我们将看到如何实现它们。

## 总结

在本章中，我们构想了诺贝尔奖可视化，建立了一套最小的视觉元素集，用于讲述我们在上一章探索中发现的关键故事。这些元素完美地融入了我们的完整创作，如图15-8所示。在接下来的章节中，我将向你展示如何构建各个元素，以及如何将它们缝合成一个现代的、交互式的网络可视化。我们将从D3的温和介绍开始，通过一个简单的柱状图故事。

# 第16章
构建可视化

在第15章中，我们使用了对诺贝尔奖数据集进行pandas探索的结果（参见第11章）来构想一个可视化。图16-1展示了我们构想的可视化，在本章中，我们将看到如何利用JavaScript和D3的强大功能来构建它。

![](img/7a5d604429eaae7a8d5d0e870901869a_418_0.png)

图16-1. 我们的目标，一个诺贝尔奖可视化

我将展示我们构想的视觉元素如何结合，将我们刚刚清洗和处理过的诺贝尔数据集转化为一个交互式的网络可视化，只需轻轻一按就能部署到数十亿台设备上。但在深入细节之前，让我们先看看现代网络可视化的核心组件。

## 预备知识

在开始构建诺贝尔可视化之前，让我们考虑将使用的核心组件以及我们将如何组织文件。

## 核心组件

正如我们在第95页“带有占位符的基本页面”中所看到的，构建现代网络可视化需要四个关键组件：

- 一个HTML骨架，用于悬挂我们的JavaScript创作
- 一个或多个CSS文件，用于控制数据可视化的外观和感觉
- JavaScript文件本身，包括任何你可能需要的第三方库（D3是我们最大的依赖项）
- 最后但同样重要的是，要转换的数据，最好是JSON或CSV（如果是完全静态数据）格式

在我们开始查看数据可视化组件之前，让我们为诺贝尔奖可视化（Nobel-viz）项目设置文件结构，并确定我们将如何为可视化提供数据。

### 组织你的文件

示例16-1展示了我们项目目录的结构。按照惯例，我们在根目录中有一个*index.html*文件，以及一个*static*目录，包含我们可视化使用的所有库和资产（图片和数据）。

*示例16-1. 我们的Nobel-viz项目文件结构*

```
nobel_viz
├── index.html
└── static
    ├── css
    │   └── style.css
    ├── data
    │   ├── nobel_winners_biopic.json
    │   ├── winning_country_data.json
    │   ├── world-110m.json
    │   └── world-country-names-nobel.csv
    └── images
        └── winners
            └── full
                ├ 002b4f05aa3758e2d6acadde4ed80aa991ed6357.jpg
                ├ 00d7ed381db8b5d18edc84694b7f9ce14ee57c5b.jpg
                └ ...
    └── js
        ├ nbviz_bar.mjs
        ├ nbviz_core.mjs
        ├ nbviz_details.mjs
        ├ nbviz_main.mjs
        ├ nbviz_map.mjs
        ├ nbviz_menu.mjs
        └ nbviz_time.mjs
    └── libs
        ├ crossfilter.min.js
        ├ d3.min.js
        └ topojson.min.js
```

① 我们将要使用的静态数据文件，包括一个TopoJSON世界地图（参见**第19章**）和我们从网络抓取的国家数据（参见第128页“为诺贝尔数据可视化获取国家数据”）。

② 我们在第173页“使用管道抓取文本和图片”中使用Scrapy抓取的诺贝尔奖获奖者照片。

③ *js*子目录包含我们的Nobel-viz JavaScript模块文件（*.mjs*），分为核心元素，以*nbviz_*开头。

### 提供数据

我们在**第6章**抓取的包含迷你传记的完整诺贝尔数据集大约有三兆字节的数据，压缩用于网络传输时会小得多。按照现代网页的标准，这数据量并不大。事实上，平均网页大小大约在2MB到3MB之间。¹ 然而，它正接近一个点，我们可能考虑将其分解成更小的块，按需加载。我们也可以从网络服务器（参见**第13章**）动态提供数据，并使用像SQLite这样的数据库。实际上，初始等待时间的小不便，通过之后的快速性能得到了补偿，因为所有数据都被浏览器缓存了。这也使得事情简单得多，只需一次初始数据获取。

对于我们的诺贝尔可视化，我们将从一个数据目录（参见**示例16-1**，#2）提供所有数据，在应用程序初始化时获取。

### HTML骨架

尽管我们的诺贝尔可视化有许多动态组件，但所需的HTML骨架却出奇地简单。这展示了本书的一个核心主题——你需要非常少的传统网络编程来为数据可视化编程搭建舞台。

示例16-2展示了在加载时创建可视化的*index.html*文件。三个组件是：

1. 导入一个CSS样式表*style.css*，设置字体、内容块位置等。
2. 为我们的视觉元素设置HTML占位符，其ID形式为`nobel-[foo]`。
3. JavaScript；首先是第三方库，然后是我们的原始脚本。

我们将在接下来的章节中详细介绍各个HTML部分，但我想让你看看诺贝尔奖可视化中基本上是非编程部分的全部内容。有了这个骨架，你就可以转向创造性编程的工作，这是D3所鼓励和擅长的。当你习惯了在HTML中定义内容块，并用CSS固定尺寸和定位时，你会发现你越来越多地花时间做你最喜欢的事情：用代码操作数据。

![](img/7a5d604429eaae7a8d5d0e870901869a_421_0.png)

我发现将已识别的占位符，如地图容器`<div id="nobel-map"></div>`，视为由其各自元素*拥有*的面板是有帮助的。我们在主CSS或JS²文件中设置这些框架的尺寸和相对定位，而元素，如我们的动态地图，会适应其框架的大小。这使得非编程设计师可以通过CSS样式更改可视化的外观和感觉。

> *示例16-2. 我们单页可视化的index.html访问文件*

```html
<!DOCTYPE html>
<meta charset="utf-8">
<title>Visualizing the Nobel Prize</title>
<!-- 1. IMPORT THE VISUALIZATION'S CSS STYLING -->
<link rel="stylesheet" href="static/css/style.css"
 media="screen" />
<body>
  <div id='chart'>
    <!-- 2. A HEADER WITH TITLE AND SOME EXPLANATORY INFO -->
```

# 可视化诺贝尔奖

这是《Python与JavaScript数据可视化》一书的配套作品，书中详细介绍了其构建过程。所用数据是通过维基百科上按国家分类的获奖者列表作为起点抓取的。相关GitHub仓库在此处。

HTML骨架（示例16-2）定义了我们诺贝尔奖可视化组件的层级结构，但它们的视觉尺寸和位置是在`style.css`文件中设置的。在下一节中，我们将了解如何完成此操作，并查看我们可视化的通用样式。

### CSS 样式

我们将在各自的章节中处理图表（图16-1）各个图表组件的样式。本节将涵盖其余的通用CSS，最重要的是我们元素内容块（面板）的大小和位置。

可视化的尺寸选择可能很棘手。如今的设备格式要多得多，智能手机、平板电脑、移动设备等具有各种不同的分辨率，例如“视网膜屏”和全高清（1,920×1,080）。因此，像素尺寸比过去更加多样化，像素密度成为了一个更有意义的度量指标。大多数设备会进行像素缩放来补偿这一点，这就是为什么你仍然可以在智能手机上阅读文本，尽管它拥有与大型台式机显示器一样多的像素。此外，大多数手持设备都支持捏合缩放和平移，使用户能够轻松聚焦于大型数据可视化的特定区域。对于我们的诺贝尔奖数据可视化，我们将选择1,280×800像素的折中分辨率，这在大多数台式机显示器上应该看起来不错，并且在移动设备（包括我们50像素高的顶部用户控件）的横向模式下也可用。

首先，我们使用body选择器设置一些希望应用于整个文档的通用样式；指定了无衬线字体、接近白色的背景和一些链接样式。我们还设置了可视化的宽度及其边距：

```
body {
    font-family: "Helvetica Neue", Helvetica, Arial, sans-serif;
    background: #fefefe; /* ❶ */
    width: 1000px;
    margin: 0 auto; /* 上下边距为0，左右边距自动 */
}

a:link {
    color: royalblue;
    text-decoration: none; /* ❷ */
}
```

目前约为2,560×1,600像素。

❶ 这种颜色仅比纯白色(#ffffff)略暗，应有助于使页面稍微不那么明亮，看起来更舒适。

❷ 我个人认为默认带下划线的超链接看起来有点杂乱，所以我们移除了装饰。

我们的诺贝尔奖可视化有三个主要的div内容块，我们将它们在`#chart` div（它们的相对父容器）内绝对定位。这些是主标题（`#title`）、一些关于可视化的信息（`#info`）和主容器（`#nbviz`）。标题和信息是凭视觉放置的，主容器放置在距离页面顶部90像素处，以给它们留出空间，并设置宽度为100%以使其扩展到可用空间。以下CSS实现了这一点：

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

图表容器（`#chart-holder`）的高度设置为750像素，宽度为其父容器的100%，定位属性设置为relative，这意味着其子面板的绝对定位将相对于其左上角。我们图表的底部留出了20像素的内边距：

```
#chart-holder {
    width: 100%;
    height: 750px;
    position: relative;
    padding: 0 0 20px 0; /* 上 右 下 左 */
}
```

```
#chart-holder svg {
    width: 100%;
    height: 100%;
}
```

❶ 我们希望组件的SVG上下文能够扩展以适应其容器。

考虑到诺贝尔奖可视化750像素的高度限制、我们等距投影地图的宽高比为二比一，以及需要在时间轴图表中容纳超过100年的诺贝尔奖圆形指示器，通过调整尺寸，图16-2被证明是我们可视化元素尺寸的一个良好折中方案。

以下CSS按照图16-2所示定位和设置组件大小：

```
#nobel-map, #nobel-winner, #nobel-bar, #nobel-time, #nobel-list {
    position: absolute; /* ① */
}

#nobel-time {
    top: 0;
    height: 150px;
    width: 100%; /* ② */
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
    padding-left: 10px; /* ③ */
}
```

① 我们希望使用绝对定位，相对于图表容器父容器进行手动调整。

② 时间轴贯穿可视化的整个宽度。

③ 你可以使用内边距让组件“呼吸”。

其他CSS样式特定于各个组件，将在它们各自的章节中介绍。通过前面的CSS，我们有了一个HTML骨架，可以用JavaScript来充实我们的可视化。

### JavaScript 引擎

对于任何规模的可视化，尽早引入一些模块化结构是很好的。网络上的许多D3示例都是单页解决方案，在一个页面上组合了HTML、CSS、JS甚至数据。虽然这对于通过示例进行教学非常棒，但随着代码库的增长，事情会很快退化，使得修改变得费力，并增加了命名空间冲突等问题的可能性。

#### 导入脚本

我们在入口*index.html*文件的`<body>`标签底部使用`<script>`标签来包含我们可视化的JavaScript文件，如示例16-2所示：

```
<!DOCTYPE html>
<meta charset="utf-8">
<body>
  <!-- 第三方JavaScript库，主要基于D3 -->
  <script src="static/libs/d3.min.js"></script>
  <script src="static/libs/topojson.min.js"></script>
  <script src="static/libs/crossfilter.min.js"></script>
  <!-- 我们诺贝尔奖元素的JavaScript -->
  <script src="static/js/nbviz_main.mjs"></script>
</body>
```

❶ 我们使用第三方库的本地副本。

❷ 我们诺贝尔奖应用的主入口点，它在此请求其第一个数据集并启动显示。该模块导入可视化所使用的所有其他模块。



### 内容分发网络

在查看（通常是）*index.html*页面的脚本标签时，你经常会看到使用内容分发网络（CDN）来通过集中存储高效提供可缓存的库。因此，你可能会使用Cloudflare的CDN来导入D3：

```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/d3/7.3.1/d3.js"></script>
```

CDN是一种非常高效的库导入方式，如果你使用了很多库，并且它们相对重量级，这可以带来切实的好处。但为了开发目的，最好使用库的本地副本，我们正是这样做的，可视化中使用的三个库从*static*的*libs*子目录中检索。

### 使用Imports的模块化JS

在本书的第一版中，一个常见但相当笨拙的模式被用来建立一个`nbviz`命名空间，用于放置诺贝尔数据可视化各组件使用的函数、变量、常量等。以下是一个例子，你在实践中很可能遇到类似的模式：

```javascript
/* js/nbviz_core.js
/* global $, _, crossfilter, d3 */
(function(nbviz) {
    //... 模块私有变量等..
    nbviz.foo = function(){ //... ②
    };
}(window.nbviz = window.nbviz || {})); ③
```

- ① 将变量定义为全局变量可以防止它们触发JSLint错误。
- ② 将此函数作为共享nbviz命名空间的一部分暴露给其他脚本。
- ③ 如果nbviz对象可用则使用它，否则创建它。

每个JS脚本都使用这种模式封装，所有需要的脚本都通过主*index.html*入口点的`<script>`标签包含。随着浏览器对JS模块的跨浏览器支持的到来，我们有了一种更清晰、现代的方式来包含我们的JavaScript，其模块化导入方式对任何Python程序员来说都很熟悉（参见第18页的“JavaScript模块”）。

我们现在只需在*index.html*中包含我们的主JS模块，它将导入所有其他所需的模块：

```javascript
// static/js/nbviz_main.mjs
import nbviz from './nbviz_core.mjs'
import { initMenu } from './nbviz_menu.mjs'
import { initMap } from './nbviz_map.mjs'
import './nbviz_bar.mjs'
import './nbviz_details.mjs'
import './nbviz_time.mjs'
```

这些模块被导入以初始化它们的更新回调。我们将在本章后面看到它是如何工作的。

在接下来的章节中，用于生成可视化元素的JavaScript/D3将被详细解释。首先，我们将处理数据在诺贝尔可视化中从（数据）服务器到客户端浏览器以及在客户端内部（由用户交互驱动）的流动。

### 基本数据流

在任何复杂度的项目中，处理数据有很多方式。对于交互式应用程序，特别是数据可视化，我发现最健壮的模式是有一个中央数据对象来缓存当前数据。除了缓存的数据外，我们还有一些该数据集的活动反映或子集，存储在主数据对象中。例如，在我们的诺贝尔可视化中，用户可以选择数据的多个子集（例如，仅物理类别的获奖者）。

如果用户触发了不同的数据反映，例如选择人均奖金指标，就会设置一个标志⁶（在这种情况下，`valuePerCapita`被设置为0或1）。然后我们更新所有视觉组件，那些依赖于`valuePerCapita`的组件会相应地进行调整。地图指示器的大小会改变，条形图会重新组织。

关键是要确保视觉元素与任何用户驱动的数据变化同步。实现这一点的一个可靠方法是有一个单一的更新方法（这里称为`onDataChange`），每当用户对数据进行更改操作时都会调用这个方法。这个方法会提醒所有活动的视觉元素数据已更改，它们会相应地作出响应。

现在让我们看看应用程序的代码是如何结合在一起的，从共享的核心工具开始。

### 核心代码

加载的第一个JavaScript文件是`nbviz_core.js`。这个脚本包含我们可能想在其他脚本之间共享的任何代码。例如，我们有一个`categoryFill`方法，它为每个类别返回特定的颜色。这被时间线组件使用，也用作传记框的边框。这段核心代码包括我们可能想要隔离用于测试的函数，或者仅仅是为了让其他模块不那么杂乱。

⁶ 在我们的应用程序中，我尽量保持简单；随着UI选项数量的增加，将标志、范围等存储在专用对象中是明智的。

在编程中，我们经常使用字符串常量作为字典键和比较值，以及在生成的标签中。很容易养成在需要时输入这些字符串的坏习惯，但更好的方法是定义一个常量变量。例如，不是`if option === "All Categories"`，我们使用`if option === nbviz.ALL_CATS`。在前面的选项中，'All Categories'的拼写错误不会标记错误，这是一个等待发生的事故。拥有一个`const`也意味着只需要编辑一次就可以更改字符串的所有出现。JavaScript有一个较新的`const`关键字，使得强制执行常量性变得稍微容易一些，尽管它只防止变量被重新赋值。参见Mozilla文档获取一些示例和`const`限制的分解。

示例16-3显示了与其他模块共享的代码。任何打算被其他模块使用的东西都附加到共享的`nbviz`命名空间。

#### 示例16-3. nbviz_core.js中的共享代码库

```javascript
let nbviz = {}
nbviz.ALL_CATS = 'All Categories'
nbviz.TRANS_DURATION = 2000 // 我们的视觉过渡时间（毫秒）
nbviz.MAX_CENTROID_RADIUS = 30
nbviz.MIN_CENTROID_RADIUS = 2
nbviz.COLORS = { palegold: '#E6BE8A' } // 使用的任何命名颜色

nbviz.data = {} // 我们的主要数据存储
nbviz.valuePerCapita = 0 // 指标标志
nbviz.activeCountry = null
nbviz.activeCategory = nbviz.ALL_CATS

nbviz.CATEGORIES = [
    "Chemistry", "Economics", "Literature", "Peace",
    "Physics", "Physiology or Medicine"
];
// 接受像Physics这样的类别并返回颜色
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

- 我们使用D3内置的颜色方案之一来提供我们的奖项类别颜色。`schemeCategory10`是一个包含10种颜色十六进制代码的数组（['#1f77b4', '#ff7f0e', ...]），我们通过类别索引来访问它。
- 这个以及下面的空方法将在后续章节中在使用上下文中详细解释。
- 此函数在数据集更改时调用（在应用程序初始化之后，这是用户驱动的），以更新诺贝尔可视化元素。由组件模块设置并存储在`callbacks`数组中的更新回调按顺序调用，触发任何必要的视觉更改。详见第393页的“基本数据流”。
- `nbviz`对象，包含实用函数、常量和变量，是此模块的默认导出，由其他模块导入，因此`import nbviz from ./nbviz_core`。

掌握了核心代码，让我们看看我们的应用程序如何通过使用D3的实用方法获取静态资源来初始化。

### 初始化诺贝尔奖可视化

为了启动应用程序，我们需要一些数据。我们使用D3的`json`和`csv`辅助函数来加载数据并将其转换为JavaScript对象和数组。`Promise.all`<sup>7</sup>方法用于同时发起这些数据获取，等待所有四个解析完成，然后将数据传递给指定的处理函数，在本例中是`ready`：

```javascript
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

1. 同时发起对四个数据文件的请求。静态文件包括一个世界地图（110米分辨率）和一些我们将在可视化中使用的国家数据。
2. 返回给`ready`的数组使用JavaScript解构赋值将顺序数据分配给其相应的变量。

如果我们的数据请求成功，`ready`函数接收到请求的数据，我们就可以开始将数据发送到视觉元素了。

### 准备就绪

在`Promise.all`方法发出的延迟数据请求解析完成后，它调用指定的`ready`函数，按添加顺序将数据集作为参数传递。

`ready`函数如示例16-4所示。如果数据下载没有错误，我们使用获奖者数据创建活动过滤器（得益于Crossfilter库），我们将使用它允许用户根据类别、性别和国家选择诺贝尔获奖者的子集。然后我们调用一些初始化方法，最后使用`onDataChange`方法触发数据可视化视觉元素的绘制，更新条形图、地图、时间线等。图16-3的示意图显示了数据更改传播的方式。



#### 示例 16-4. 当初始数据请求完成后，`ready` 函数被调用

```javascript
//...
function ready([worldMap, countryNames, countryData, winnersData]) {
  // 存储我们的国家数据集
  nbviz.data.countryData = countryData
  nbviz.data.winnersData = winnersData
  // 创建过滤器及其维度
  nbviz.makeFilterAndDimensions(winnersData) ❶
  // 初始化菜单和地图
  initMenu()
  initMap(worldMap, countryNames)
  // 使用完整的获奖者数据集触发更新
  nbviz.onDataChange()
}
```

> ❶ 此方法使用新加载的诺贝尔奖数据集来创建我们将用于允许用户选择数据子集进行可视化的过滤器。详情请参阅第400页的“使用 Crossfilter 过滤数据”。

我们将在第400页的“使用 Crossfilter 过滤数据”一节介绍 Crossfilter 库时，了解 `makeFilterAndDimensions` 方法（示例16-4，❶）是如何工作的。目前，我们假设有一种方法可以通过一些菜单选择器（例如，选择所有女性获奖者）来获取用户当前选择的数据。

![示例图片](img/7a5d604429eaae7a8d5d0e870901869a_434_0.png)

### 数据驱动的更新

在 `ready` 函数中初始化菜单和地图后（我们将在各自的章节中了解其工作原理：地图见[第19章](#)，菜单见[第21章](#)），我们使用在 `nbviz_core.js` 中定义的 `onDataChange` 方法触发视觉元素的更新。`onDataChange`（参见[示例16-5](#)）是一个共享函数，每当显示的数据集因用户交互而改变，或者用户选择不同的国家奖项指标（例如，按人均而非绝对数量衡量）时，它就会被调用。

> 示例16-5. 当所选数据发生变化时，用于更新视觉元素的函数

```javascript
// nbviz_core.js
nbviz.callbacks = []

nbviz.onDataChange = function () {
  nbviz.callbacks.forEach((cb) => cb())
}
```

- 1. 每个需要更新的组件模块将其回调函数添加到此数组中。
- 2. 当数据变化时，组件回调函数依次被调用，触发任何必要的视觉变化以反映新数据。

当模块首次被导入时，它们会将自己的回调函数添加到核心模块的 `callbacks` 数组中。例如，柱状图：

```javascript
// nbviz_bar.mjs
import nbviz from './nbviz_core.mjs'
// ...
nbviz.callbacks.push(() => {
  let data = nbviz.getCountryData()
  updateBarChart(data)
})
```

- 1. 当主核心更新函数调用此回调函数时，本地更新函数使用国家数据来更改柱状图。

主数据集由时间线、地图和柱状图使用，由 `getCountryData` 方法生成，该方法按国家对获奖者进行分组，并添加一些国家信息，即人口规模和国际字母代码。[示例16-6](#) 分解了此方法。

#### 示例16-6. 创建主国家数据集

```javascript
nbviz.getCountryData = function() {
    var countryGroups = nbviz.countryDim.group().all();

    // 创建主要数据点
    var data = countryGroups.map( function(c) {
        var cData = nbviz.data.countryData[c.key];
        var value = c.value;
        // 如果是人均值，则除以人口规模
        if(nbviz.valuePerCapita){
            value = value / cData.population;
        }
        return {
            key: c.key, // 例如，日本
            value: value, // 例如，19（奖项数）
            code: cData.alpha3Code, // 例如，JPN
        };
    })
    .sort(function(a, b) {
        return b.value - a.value; // 降序
    });

    return data;
};
```

- **❶** `countryDim` 是我们 Crossfilter 的维度之一（参见第400页的“使用 Crossfilter 过滤数据”），此处提供分组键、值计数（例如，`{key:Argentina, value:5}`）。
- **❷** 我们使用数组的 `map` 方法创建一个新数组，并从我们的国家数据集中添加组件。
- **❸** 使用我们的分组键（例如，澳大利亚）获取国家数据。
- **❹** 如果 `valuePerCapita` 单选开关打开，我们将奖项数量除以该国的人口规模，得出一个*更公平的*相对奖项统计。
- **❺** 使用数组的 `sort` 方法使数组按值降序排列。

我们诺贝尔-可视化元素的更新方法都使用由 Crossfilter 库过滤的数据。现在让我们看看这是如何完成的。

## 使用 Crossfilter 过滤数据

由 D3 的创建者 Mike Bostock 和 Jason Davies 开发的 Crossfilter® 是一个高度优化的库，用于使用 JavaScript 探索大型多变量数据集。它速度非常快，可以轻松处理远大于我们诺贝尔奖数据集的数据集。我们将使用它来按类别、性别和国家维度过滤我们的获奖者数据集。

选择 Crossfilter 有点雄心勃勃，但我想展示它的实际应用，因为我个人发现它非常有用。它也是非常流行的 D3 图表库 *dc.js* 的基础，这证明了它的实用性。尽管 Crossfilter 可能有点难以掌握，特别是当我们开始交叉维度过滤器时，但大多数用例都遵循一个可以快速掌握的基本模式。如果你发现自己试图切割和切片大型数据集，Crossfilter 的优化将被证明是一个福音。

### 创建过滤器

在初始化诺贝尔-可视化时，`nbviz_main.js` 中的 `ready` 方法（参见第396页的“准备就绪”）会调用在 `nbviz_core.js` 中定义的 `makeFilterAndDimensions` 方法。`makeFilterAndDimensions` 使用新加载的诺贝尔奖数据集来创建一个 Crossfilter 过滤器和一些基于它的维度（例如，奖项类别）。

我们首先使用初始化时获取的诺贝尔奖获奖者数据集创建过滤器。让我们回想一下它的样子：

```javascript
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
];
```

要创建过滤器，使用获奖者对象数组调用 `crossfilter` 函数：

```javascript
nbviz.makeFilterAndDimensions = function(winnersData){
    // 添加我们的过滤器并创建类别维度
    nbviz.filter = crossfilter(winnersData);
    //...
};
```

Crossfilter 的工作原理是允许你在数据上创建维度过滤器。你通过将一个函数应用于对象来实现这一点。最简单的形式是，这会基于单个类别创建一个维度——例如，按性别。这里我们创建将用于过滤诺贝尔奖的性别维度：

```javascript
nbviz.makeFilterAndDimensions = function(winnersData){
//...
    nbviz.genderDim = nbviz.filter.dimension(function(o) {
        return o.gender;
    });
//...
}
```

此维度现在按 `gender` 字段对我们的数据集进行了有效的排序。我们可以这样使用它，返回所有 `gender` 为 female 的对象：

```javascript
nbviz.genderDim.filter('female'); ❶
var femaleWinners = nbviz.genderDim.top(Infinity); ❷
femaleWinners.length // 47
```

- ❶ `filter` 接受单个值，或在适当时接受一个范围（例如，`[5, 21]`——所有介于5和21之间的值）。它也可以接受一个值的布尔函数。
- ❷ 一旦应用了过滤器，`top` 返回指定数量的有序对象。指定 `Infinity` ⁹ 将返回所有过滤后的数据对象。

Crossfilter 真正发挥作用的地方在于我们开始应用多个维度过滤器，允许我们将数据切片和切块成我们需要的任何子集，所有这些都以惊人的速度实现。¹⁰

让我们清除性别维度并添加一个新的维度，按获奖类别过滤。要重置维度，¹¹ 无参数调用 `filter` 方法：

```javascript
nbviz.genderDim.filter();
nbviz.genderDim.top(Infinity) //  完整的 Array[858] 个对象
```

- ⁹ JavaScript 的 `Infinity` 是一个表示无穷大的数值。
- ¹⁰ Crossfilter 的设计旨在实时更新数百万条记录，以响应用户输入。
- ¹¹ 这将清除此维度上的所有过滤器。

我们现在创建一个新的奖项类别维度：

```javascript
nbviz.categoryDim = nbviz.filter.dimension(function(o) {
    return o.category;
});
```

我们现在可以按顺序过滤性别和类别维度，从而找到，例如，所有女性物理学奖获得者：

```javascript
nbviz.genderDim.filter('female');
nbviz.categoryDim.filter('Physics');
nbviz.genderDim.top(Infinity);
// 输出:
// [
// {name:"Marie Sklodowska-Curie", category:"Physics",...
// {name:"Maria Goeppert-Mayer", category:"Physics",...
// ]
```

注意我们可以有选择地打开和关闭过滤器。因此，例如，我们可以移除物理学类别过滤器，这意味着性别维度现在包含所有女性诺贝尔奖获得者：

```javascript
nbviz.categoryDim.filter();
nbviz.genderDim.top(Infinity); // Array[47] 个对象
```

在我们的诺贝尔-可视化中，这些过滤操作将由用户从顶部菜单栏进行选择来驱动。

除了返回过滤后的子集，Crossfilter 还可以对数据执行分组操作。我们使用此功能来获取用于柱状图和地图指标的国家奖项汇总：

```javascript
nbviz.genderDim.filter(); // 重置性别维度
var countryGroup = nbviz.countryDim.group(); Ⓒ
countryGroup.all(); Ⓒ

// 输出:
// [
// {key:"Argentina", value:5}, Ⓒ
// {key:"Australia", value:9},
// {key:"Austria", value:14},
// ...]
```

- 1. `group` 接受一个可选的函数作为参数，但默认值通常是你想要的。
- 2. 按键和值返回所有组。不要修改返回的数组。¹²

- ¹² 参见 Crossfilter GitHub 页面。



value 是阿根廷诺贝尔奖得主的总数。

为了创建我们的 Crossfilter 过滤器和维度，我们使用了 `nbviz_core.js` 中定义的 `makeFilterAndDimensions` 方法。示例 16-7 展示了整个方法。请注意，过滤器的创建顺序并不重要——它们的交集仍然相同。

#### 示例 16-7. 创建我们的 Crossfilter 过滤器和维度

```javascript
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

为了教学清晰，我们使用了完整的 JavaScript 函数，但现在更可能使用缩写形式：`o => o.country`。

## 运行诺贝尔奖可视化应用

要运行诺贝尔可视化应用，我们需要一个可以访问根目录 `index.html` 文件的 Web 服务器。出于开发目的，我们可以利用 Python 内置的 http 模块来启动所需的服务器。在包含我们的 index 文件的根目录中运行：

```
$ python -m http.server 8080
Serving HTTP on 0.0.0.0 port 8080 ...
```

现在打开一个浏览器窗口并访问 `http://localhost:8080`，你应该会看到图 16-4。

![](img/7a5d604429eaae7a8d5d0e870901869a_441_0.png)

图 16-4. 完成的诺贝尔-viz 应用

## 总结

在本章中，我们概述了如何实现我们在第 15 章中构想的可视化。其主干由 HTML、CSS 和 JavaScript 构建模块组装而成，并描述了向应用提供数据以及应用内部的数据流。在接下来的章节中，我们将看到我们的诺贝尔-viz 应用的各个组件如何利用发送给它们的数据来创建我们的交互式可视化。我们将从一个大章节开始，该章节将在介绍 D3 基础知识的同时，展示如何构建我们应用的柱状图组件。这将为你学习后续专注于 D3 的章节打下基础。

# 第 17 章
## 介绍 D3——柱状图的故事

在**第 16 章**中，我们通过将其分解为组件元素来构想我们的诺贝尔奖可视化。在本章中，我将通过向你展示如何构建我们需要的柱状图（**图 17-1**）来温和地介绍 D3。

![](img/7a5d604429eaae7a8d5d0e870901869a_442_0.png)

*图 17-1. 本章的目标柱状图*

D3 远不止是一个图表库。它是一个用于构建图表库等方面的库。那么，为什么我要通过那种极其传统的可视化——柱状图——来向你介绍 D3 呢？首先，因为第一次从头开始制作一个柱状图，完全掌控图表的外观和感觉，并且不受任何特定图表库的偏见所限制，应该会有一点兴奋感。其次，因为它恰好是涵盖 D3 基本要素的一个绝佳方式，特别是数据连接（data joining）和 enter-exit-remove 更新模式（现在已被 D3 较新的 `join` 方法很好地封装）。如果你掌握了这些基本原理，你就离充分利用 D3 提供的全部功能和表现力，并创造出比柱状图更新颖的东西不远了。

我们将使用**第 4 章**涵盖的一些 webdev 内容，特别是 D3 专长的 SVG 图形（参见第 105 页的“可缩放矢量图形”）。你可以使用像 CodePen 或 VizHub 这样的在线编辑器来尝试这些代码片段（后者还有大量精选的 dataviz 示例）。

在我们开始构建柱状图之前，让我们考虑一下它的组成部分。

### 定义问题

一个柱状图有三个关键组件：坐标轴、图例和标签，当然还有柱子本身。由于我们正在制作一个现代的、交互式的柱状图组件，我们需要坐标轴和柱子能够响应用户交互——即通过顶部的选择器过滤获奖者集合（见图 15-1）。

我们将一步一步地构建图表，最后以 D3 过渡（transitions）结束，它可以让你的 D3 作品更引人入胜和更有吸引力。但首先，我们将介绍 D3 的基础知识：

- 在网页中选择 DOM 元素
- 获取和设置它们的属性、特性和样式
- 追加和插入 DOM 元素

在牢固掌握这些基础知识之后，我们将进入数据绑定的愉快旅程，D3 在这里开始展现其强大的能力。

### 使用选择集（Selections）

选择集是 D3 的支柱。使用类似 jQuery 的 CSS 选择器，D3 可以选择和操作单个和成组的 DOM 元素。所有 D3 的链式操作都从使用 `select` 和 `selectAll` 方法选择一个或一组 DOM 元素开始。`select` 返回第一个匹配的元素；`selectAll` 返回匹配元素的集合。

图 17-2 展示了使用 `select` 和 `selectAll` 方法进行 D3 选择的示例。这些选择用于更改一个或多个柱子的 height 属性。`select` 方法返回第一个带有 bar 类的 rect（ID 为 barL），而 `selectAll` 可以根据提供的查询返回任何 rect 的组合。

![](img/7a5d604429eaae7a8d5d0e870901869a_444_0.png)

除了设置属性（DOM 元素上的命名字符串，例如 id 或 class），D3 还允许你设置元素的 CSS 样式、特性（例如，一个复选框是否被选中）、文本和 HTML。

图 17-3 展示了使用 D3 可以改变 DOM 元素的所有方式。掌握了这些方法，你几乎可以实现任何你想要的外观和感觉。

![](img/7a5d604429eaae7a8d5d0e870901869a_445_0.png)

图 17-4 展示了我们如何通过向元素添加类或直接设置样式来应用 CSS 样式。我们首先通过其 ID barM 选择中间的柱子。然后使用 classed 方法应用黄色高亮（参见 CSS），并将 height 属性设置为 50 px。然后使用 style 方法直接为柱子应用红色填充。

![](img/7a5d604429eaae7a8d5d0e870901869a_445_1.png)

D3 的 text 方法设置适用的 DOM 标签（如 div、p、h* 标题和 SVG text 元素）的文本内容。为了看到 text 方法的实际应用，让我们用一些 HTML 创建一个小的标题占位符：

```html
<!DOCTYPE html>
<meta charset="utf-8">

<style>font-family: sans-serif;</style>

<body>
  <h2 id="title">title holder</h2>
</body>
```

图 17-5（之前）显示了生成的浏览器页面。

现在让我们创建一个 fancy-title CSS 类，带有大号、粗体的字体：

```css
.fancy-title {
  font-size: 24px;
  font-weight: bold;
}
```

我们现在可以使用 D3 来选择标题头部，向其添加 fancy-title 类，然后将其文本设置为“My Bar Chart”：

```javascript
d3.select('#title')
  .classed('fancy-title', true)
  .text('My Bar Chart');
```

图 17-5（之后）显示了生成的放大且加粗的标题。

![](img/7a5d604429eaae7a8d5d0e870901869a_446_0.png)

除了设置 DOM 元素的属性，我们还可以使用选择集来获取这些属性。省略图 17-3 中列出方法的第二个参数，允许你获取有关网页设置的信息。

图 17-6 展示了如何从 SVG 矩形中获取关键属性。正如我们将看到的，从 SVG 元素中获取宽度和高度等属性对于程序化适应和调整非常有用。

![](img/7a5d604429eaae7a8d5d0e870901869a_446_1.png)

图 17-7 演示了 html 和 text 获取方法。创建一个小列表（ID 为 silly-list）后，我们使用 D3 选择它并获取各种属性。html 方法返回列表子 `<li>` 标签的 HTML，而 text 方法返回列表中包含的文本，并剥离了 HTML 标签。注意，对于父标签，返回的任何文本的格式可能有点乱，但对于一两次字符串搜索来说可能足够好了。

![](img/7a5d604429eaae7a8d5d0e870901869a_447_0.png)

图 17-7. 从列表标签中获取 HTML 和文本

到目前为止，我们一直在操作现有 DOM 元素的属性、样式和特性。这是一项有用的技能，但 D3 真正展现其价值是在我们开始使用其 `append` 和 `insert` 方法程序化地创建 DOM 元素时。现在让我们来看看这些方法。

### 添加 DOM 元素

我们已经看到了如何选择和操作 DOM 元素的属性、样式和特性。现在我们将看到 D3 如何允许我们追加和插入元素，以程序化的方式调整 DOM 树。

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

❶ `script.js` 文件是我们将添加柱状图 JavaScript 代码的地方。

让我们用一点 CSS（放在 `style.css` 中）来设置 `nobel-bar` 元素的大小：

```css
#nobel-bar {
  width: 600px;
  height: 400px;
```



# 获取元素的尺寸

在使用D3或其他JavaScript可视化库编程时，获取SVG或HTML元素的宽高是非常常见的需求，因为这些尺寸常被用作设置组件元素大小的依据。一种方法是使用D3的样式组件来获取CSS尺寸，然后通过`parseInt`函数将其转换为整数值：

```javascript
/* CSS: #nobel-bar { width: 600px }; */

var width = parseInt(d3.select('#nobel-bar')
                         .style('width'), 10);
```

- ① 调用style方法的结果是字符串`'600px'`，我们可以使用`parseInt`函数将其转换为数字600。

通常情况下，这种方法效果相当不错，尽管`parseInt`的使用感觉有点取巧，将字符串`'600px'`转换为数字600。此外，如果宽度是通过父容器的百分比指定的，这种方法也会失效。

可以说，一种更好、更稳健的方法是获取HTML或SVG元素的边界框尺寸。这些尺寸包含了元素的宽度、高度和相对位置，可以使用`node`方法获取DOM元素：

```javascript
let ele = d3.select("#chart-holder")
// 对于HTML元素，从D3选择集开始
let bRect = ele.node().getBoundingClientRect();
// 例如，bRect 是 {width: 600, height: 400, ... }
// 对于SVG元素，使用getBBox方法：
let bBox = eleSVG.node().getBBox();
// 例如，bBox 是 {width: 600, height: 400, x: 100, y: 100}
```

通常，你会在`margin`对象中指定图表的边距，然后利用该对象以及图表容器的CSS指定宽高来推导图表组的宽高。所需的JavaScript代码如示例17-1所示。

#### 示例 17-1. 获取我们柱状图的尺寸

```javascript
var chartHolder = d3.select("#nobel-bar");

var margin = {top:20, right:20, bottom:30, left:40};

var boundingRect = chartHolder.node()
    .getBoundingClientRect(); // ①
var width = boundingRect.width - margin.left - margin.right,
    height = boundingRect.height - margin.top - margin.bottom;
```

① 获取我们诺贝尔奖柱状图面板的边界矩形，并使用它来设置其柱状容器组的宽度和高度。

拿到柱状组的宽度和高度后，我们使用D3来构建图表的框架，添加所需的`<svg>`和`<g>`标签，并指定SVG画布的大小和柱状组的平移：

```javascript
d3.select('#nobel-bar').append("svg")
    .attr("width", width + margin.left + margin.right)
    .attr("height", height + margin.top + margin.bottom)
    .append("g").classed('chart', true)
    .attr("transform", "translate(" + margin.left + ","
                                 + margin.top + ")");
```

这会改变nobel-bar内容块的HTML结构：

```html
...
<div id="nobel-bar">
    <svg width="600" height="400">
        <g class="chart" transform="translate(40, 20)"></g>
    </svg>
</div>
...
```

生成的SVG框架如图17-8所示。`<svg>`元素的宽度和高度是其子组与周围边距的总和。子组通过`transform`进行偏移，向右平移`margin.left`像素，向下平移`margin.top`像素（按照SVG约定，y轴正方向向下）。

框架搭建完成后，让我们使用`append`添加一些柱条。我们将使用一些虚拟数据：一个包含诺贝尔奖获奖国家按奖项数量排序的顶部切片的对象数组：

```javascript
var nobelData = [
  {key: 'United States', value: 336},
  {key: 'United Kingdom', value: 98},
  {key: 'Germany', value: 79},
  {key: 'France', value: 60},
  {key: 'Sweden', value: 29},
  {key: 'Switzerland', value: 23},
  {key: 'Japan', value: 21},
  {key: 'Russia', value: 19},
  {key: 'Netherlands', value: 17},
  {key: 'Austria', value: 14}
];
```

要构建一个简易的柱状图，<sup>1</sup> 我们可以遍历`nobelData`数组，在遍历过程中向图表组添加柱条。示例17-2演示了这一点。在构建了图表的基本框架后，我们遍历`nobelData`数组，使用`value`字段设置柱条的高度和y位置。图17-9展示了如何使用对象值向图表组添加柱条。请注意，由于SVG使用向下的y轴，你必须将柱条按柱状图总高度减去单个柱条高度进行位移，才能将柱状图正确显示。正如我们稍后将看到的，通过使用D3的比例尺，我们可以限制此类几何计算。

<sup>1</sup> 我们将在本章后面讨论D3的核心概念——数据绑定时，处理坐标轴、标签等内容。

#### 示例 17-2. 使用 append 构建一个简易柱状图

```javascript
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

❶ 遍历`nobelData`中的每个对象，`forEach`方法将对象和数组索引提供给一个匿名函数。

D3向DOM树添加元素的另一种方式是使用其`insert`方法。`insert`的工作方式与`append`类似，但增加了一个选择器参数，允许你在标签序列中的特定位置（例如有序列表的开头）之前插入元素。图17-10演示了`insert`的使用：`silly-list`中的列表项像使用`append`一样被选中，然后第二个参数（例如`:first-child`）指定了要在其之前插入的元素。

对于SVG元素，它们直接使用`x`和`y`坐标在父组中定位，`insert`可能显得多余。但是，正如第115页“分层与透明度”中所讨论的，DOM顺序在SVG中很重要，因为元素是分层的，这意味着DOM树中的最后一个元素会覆盖之前的所有元素。我们将在第19章看到一个例子，其中我们的世界地图有一个网格叠加层（或经纬网）。我们希望这个网格绘制在所有其他地图元素之上，因此使用`insert`将这些元素放置在它之前。

图17-9中我们简易的柱状图亟待优化。让我们看看如何改进，首先使用D3强大的比例尺对象，然后使用D3最重要的理念——数据绑定。

# 利用 D3

在示例17-2中，我们使用D3构建了一个基本、无装饰的柱状图。这个图表存在一些问题。首先，循环遍历数据数组的方式有点笨拙。如果我们想调整图表的数据集怎么办？我们需要某种方式来响应性地添加或移除柱条，然后用新数据更新这些柱条并重绘所有内容。我们还需要不断调整柱条在x和y方向上的尺寸。

### 用D3的缩放比例进行衡量

D3缩放比例背后的基本思想是从一个输入定义域到一个输出值域的映射。这个简单的步骤可以去除构建图表、可视化等方面许多令人头疼的细节。随着你对缩放比例越来越熟悉，你会发现越来越多可以应用它们的场景。掌握它们是轻松、毫不费力地使用D3的关键组成部分。

D3提供了大量的缩放比例，将其分为三大类：定量、序数和时间²缩放比例。有各种奇特的映射可以适应大多数可以想象的情况，但你可能会发现自己大部分时间都在使用线性和序数缩放比例。

在使用中，D3缩放比例可能看起来有点奇怪，因为它们是对象与函数的结合体。这意味着在创建缩放比例后，你可以调用各种方法来设置其属性（例如，用`domain`设置其定义域），但你也可以像调用函数一样，传入一个定义域参数来返回一个值域值。以下示例应能清楚说明这种区别：

```javascript
var scale = d3.scaleLinear(); // 创建一个线性缩放比例
scale.domain([0, 1]).range([0, 100]); ❶
scale(0.5) // 返回 50 ❷
```

1. 我们使用缩放比例的`domain`和`range`方法来映射从0 → 1到0 → 100。
2. 我们像调用函数一样调用缩放比例，传入定义域参数0.5，返回值域值50。

让我们看看两种主要的D3缩放比例——定量和序数，同时展示我们如何在构建条形图的过程中使用它们。

### 定量缩放比例

D3定量缩放比例通常用于构建折线图、条形图、散点图等，`linear`将连续的定义域映射到连续的值域。例如，我们希望条形的高度是`nobelData`值的线性函数。要映射到的值域介于条形在像素上的最大和最小高度之间（400像素到0像素），而要映射的定义域则介于可想象的最小值（0）和本例中数组中的最大值（336位美国获奖者）之间。在下面的代码中，我们首先使用D3的`max`方法获取`nobelData`数组中的最大值，并用它来指定定义域的终点：

```javascript
let maxWinners = d3.max(nobelData, function(d){
    return +d.value; ❶
});

let yScale = d3.scaleLinear()
    .domain([0, maxWinners]) /* [0, 336] */
    .range([height, 0]);
```

❶ 如果值有可能是字符串（这在JSON编码数据中很常见），在前面加上`+`可以强制转换为数字。

一个需要注意的小技巧是，我们的值域从最大值开始递减。这是因为我们希望用它来指定沿SVG向下y轴的正向位移，以使条形图的y轴指向上方（即，条形高度越小，所需的y位移就越大）。相反，你可以看到最大的条形（美国获奖者计数）完全没有位移（参见图17-11）。

![](img/7a5d604429eaae7a8d5d0e870901869a_454_0.png)

我们为条形图的y轴使用了尽可能简单的线性缩放比例，将一个数值范围映射到另一个数值范围，但D3的线性缩放比例可以做更多。理解这一点的关键是D3的`interpolate`方法³。它接收两个值并返回它们之间的一个插值器。因此，对于图17-11中`yScale`的值域，`interpolate`返回数值400和0之间的一个数值插值器：

```javascript
var numInt = d3.interpolate(400, 0);

numInt(0); //   400
numInt(0.5); // 200
numInt(1); //   0
```

插值器的默认定义域是[0,1]。

`interpolate`方法可以处理的不仅仅是数字。字符串、颜色代码，甚至对象都能被合理地处理。你还可以为定义域数组指定超过两个数字——只需确保定义域和值域数组的大小相同⁴。我们可以结合这两个事实来创建一个有用的色彩映射⁵：

```javascript
var color = d3.scaleLinear()
    .domain([-1, 0, 1])
    .range(["red", "green", "blue"]);

color(0) // "#008000" 绿色的十六进制代码
color(0.5) // "#004080" 板岩蓝
```

D3的线性缩放比例有许多有用的实用方法和丰富的功能。数值映射可能是你的主力缩放比例，但我建议阅读D3文档，以充分了解线性缩放比例的灵活性。在那个网页上，你会发现D3的其他定量缩放比例，几乎适用于所有定量场合：

-   幂缩放比例，类似于线性但具有指数变换（例如，`sqrt`）。
-   对数缩放比例，类似于线性但具有对数变换。
-   分位数缩放比例，是线性缩放比例的一种变体，具有离散值域；也就是说，虽然输入是连续的，但输出被划分为若干段或桶（例如，[1, 2, 3, 4, 5]）。
-   分位数缩放比例，通常用于调色板，类似于分位数缩放比例，但具有离散的或分桶的定义域和值域。
-   恒等缩放比例，定义域和值域相同的线性缩放比例（相当深奥）。

³ 完整细节请参阅D3文档。
⁴ D3会截断较大的那个。
⁵ D3有许多内置的色彩映射和复杂的颜色处理，如RGB、HCL等。我们将在接下来的章节中看到一些实际应用。

定量缩放比例非常适合处理连续值的量，但我们常常希望基于离散的定义域（例如，名称或类别）来获取值。D3有一套专门的序数缩放比例来满足这一需求。

### 序数缩放比例

序数缩放比例接受一个值数组作为其定义域，并将其映射到离散或连续的值域，为每个值产生一个映射后的值。要显式地创建一对一映射，我们使用缩放比例的`range`方法：

```javascript
var oScale = d3.scaleOrdinal()
            .domain(['a', 'b', 'c', 'd', 'e'])
            .range([1, 2, 3, 4, 5]);

oScale('c'); // 3
```

在我们的条形图案例中，我们希望将一组索引数组映射到一个连续的值域，以提供条形的x坐标。为此，我们可以使用带状缩放比例`scaleBand`的`range`或`rangeRound`方法，后者将输出值对齐到单个像素。这里，我们使用`rangeRound`将一组数字数组映射到连续值域，并四舍五入到整数像素值：

```javascript
var oScale = d3.scaleBand()
            .domain([1, 2, 3, 4, 5])
            .rangeRound([0, 400]);

oScale(3) // 160
oScale(5) // 320
```

在构建我们最初的粗糙条形图（示例17-2）时，我们使用了`barWidth`变量来设置条形的尺寸。要在条形之间实现内边距，将需要一个`padding`变量以及对`barWidth`和条形位置的必要调整。使用我们新的序数带状缩放比例，我们无需费力就能获得这些功能。调用`xScale`的`bandwidth`方法可以提供计算出的条形宽度。我们还可以使用缩放比例的`padding`方法来指定条形之间的内边距作为每个条形所占空间的一个比例。`bandwidth`值会相应地调整。以下是一些实际使用的示例：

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
oScale.bandwidth(); // 42，带内边距的条形宽度
```

1. 使用固定定义域存储缩放比例；如果我们预期值域会改变，这很有用。
2. `rangeRound`将输出值对齐（四舍五入）为整数。
3. 我们指定一个内边距（p）系数0.1 * 分配的条形（B）空间。

图17-12显示了我们的条形图的带状x轴缩放比例，内边距系数为0.1。连续值域是600（像素），即条形图的宽度，定义域是一个代表各个条形的整数数组。如图所示，向`xScale`提供一个条形的索引号，会返回它在x轴上的位置。

![](img/7a5d604429eaae7a8d5d0e870901869a_457_0.png)

掌握了我们的D3缩放比例，现在让我们转向D3的核心概念：将数据绑定到DOM以驱动其变化。

### 通过数据绑定/连接释放D3的强大功能

D3代表*数据驱动文档*，而到目前为止，我们并没有真正用数据来驱动。为了释放D3的威力，我们需要拥抱它的核心思想，即将我们数据集中的数据绑定或连接（这两个术语在网上都在使用）到其相应的DOM元素上，并基于这种集成来更新网页（文档）。这个将数据连接到DOM的小步骤，当与最强大的D3方法——`enter`和`exit`——结合时，能够实现大量的功能。

经过多次迭代，D3（5.0及以上版本）现在提供了 `join` 方法，这大大简化了 `enter` 和 `exit` 的使用。`join` 方法将是本章的重点。

为了理解网上成千上万使用旧版 `enter`、`exit`、`remove` 和 `update` 模式的示例，了解一下 D3 在数据连接（join）时底层发生的情况会很有帮助。详见附录A。

### 使用数据更新DOM

可以说，使用D3根据新数据更新DOM（文档对象模型）在历史上一直不太容易掌握（脚注：当你尝试教授它或为此撰写书籍章节时，你会真正体会到这一点）。已经存在多种实现方式，例如通用更新模式（general update pattern），它们本身也经历了多个不兼容的版本。这意味着网络上许多使用旧版D3的流行示例可能会将你引向错误的方向。

尽管你可能预期构建的是一次性图表，只使用一次数据绑定过程，但养成问自己“如果我需要动态更改数据怎么办？”的习惯是好的。如果答案不是显而易见的，那么你可能实现了一个糟糕的D3设计。及时发现这个问题意味着你可以在情况恶化之前进行一些代码审计并做出必要的更改。改掉这个习惯是好的，而且，因为D3在某种程度上是一项工艺技能，不断重申最佳实践会在你需要时得到回报。

![柱状图示例](img/7a5d604429eaae7a8d5d0e870901869a_458_0.png)

好消息是，最新版本的D3已经固化了基本方法，并使其变得更加简单。因此，数据连接中使用的三个关键D3方法 `enter`、`exit` 和 `remove`，现在可以用一个 `join` 方法来完成，它具有合理的默认设置。在本节中，我们将看到如何使用这四个方法来更新我们的柱状图以响应新数据，在本例中是诺贝尔奖获奖国家。

D3背后最基本的概念可能是数据连接（data-join）。本质上，一个数据集（通常是数据对象的数组）被用来创建一些视觉元素，例如，柱状图的矩形条。对此数据的任何更改都会反映在可视化的更改中，例如，柱状图中条的数量或现有条的高度或位置。我们可以将此操作分为三个阶段：

1.  使用 `enter` 为任何没有视觉元素的数据创建一个视觉元素。
2.  更新这些元素（如果需要，也包括任何现有元素）的属性和样式。
3.  使用 `exit` 和 `remove` 方法移除任何不再有数据连接的旧视觉元素。

过去D3要求你自己实现更新模式，使用 `enter`、`exit` 以及（简要提到）一个 `merge` 方法，新的 `join` 方法将这些方法组合在一个用户友好的包中。通常，你可以只调用它并传入一个参数，指定要连接到数据的视觉元素（例如，一个SVG rect或circle），但它也提供了更精细的控制，允许你传入 `enter`、`exit` 和 `update` 的回调函数。

让我们看看现在将数据和视觉元素连接起来是多么容易，我们将一些由SVG矩形构成的水平条连接到我们的虚拟诺贝尔数据集。我们将把以下数据集连接到矩形组，并用它来创建一些水平条。你可以在 [CodePen](https://codepen.io/) 上找到一个可运行的代码示例。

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

我们将使用一些HTML和CSS来创建一个SVG组来放置条形，并创建一个蓝色填充的 `bar` 类：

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

有了数据和HTML脚手架，让我们看看D3的 `join` 如何运作。我们将创建一个 `updateBars` 函数，它接受一个键值对形式的国家数据数组，并将其连接到一些SVG矩形。

`updateBars` 函数接受一个数据数组，并首先使用 `data` 方法将其添加到一个 class 为 'bar' 的选择集中。然后，如示例17-3所示，它使用 `join` 方法将这个条形选择集连接到一些SVG矩形。

#### 示例 17-3. 将我们的国家数据连接到一些SVG条形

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

❶ 这会将所有现有条形的数据连接到SVG rect元素。

❷ `join` 返回所有现有的rect，然后我们使用其连接的数据进行更新。

在调用 `join` 方法后，D3做的是明智的事情，使用 `enter`、`exit` 和 `remove` 来保持数据和视觉元素同步。我们可以通过用变化的数据多次调用 `updateBars` 函数来演示这一点。首先，我们将从诺贝尔数据集中截取前四个成员，并用它们来更新条形：

```
updateBars(nobelData.slice(0, 4));
```

这将产生此处显示的条形：

![包含4个条形的柱状图](img/7a5d604429eaae7a8d5d0e870901869a_460_0.png)

现在，让我们只使用诺贝尔数据数组的前两个成员来更新数据连接：

```
updateBars(nobelData.slice(0, 2));
```

![包含2个条形的柱状图](img/7a5d604429eaae7a8d5d0e870901869a_460_1.png)

调用此方法将产生上图中显示的两个条形。在幕后，D3的簿记工作已经移除了多余的矩形，这些矩形在较小的数据集下不再连接到任何数据。

现在让我们反向操作，看看如果使用更大的数据集会发生什么，这次是诺贝尔数组的前六个成员：

```
updateBars(nobelData.slice(0, 6));
```

![包含6个条形的柱状图](img/7a5d604429eaae7a8d5d0e870901869a_461_0.png)

D3再次做了预期的事情（见上图），这次是添加新的矩形以连接到新的数据对象。

在证明了D3的 `join` 成功地保持了数据和视觉元素同步，根据需要添加和移除矩形之后，我们就有了构建诺贝尔柱状图的基础。

## 组装柱状图

现在让我们把目前在本章学到的知识结合起来，构建柱状图的主要元素。我们将在这里充分利用D3的比例尺。

首先，我们将通过ID *#nobel-bar* 选择我们的柱状图容器，并使用其尺寸（来自 boundingClientRectangle）和一些边距设置来获取图表的宽度和高度：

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

现在，我们将使用宽度、高度和边距创建我们的SVG图表组，并将其存储到一个变量中：

```
var svg = chartHolder
    .append('svg')
    .attr('width', width + margin.left + margin.right)
    .attr('height', height + margin.top + margin.bottom)
    .append('g')
    .attr('transform', 'translate(' + margin.left + ',' + margin.top + ')')
```

有了我们的HTML和SVG脚手架就位，让我们调整 `updateBars` 函数（见示例17-3）以响应我们真实诺贝尔数据的变化。更新函数将接收一个如下形式的数据数组：

```
[ {key: 'United States', value: 336, code: 'USA'},
  {key: 'United Kingdom', value: 98, code: 'GBR'},
  {key: 'Germany', value: 79, code: 'DEU'} ... ]
```

在被新数据调用时，`updateBarChart` 函数首先过滤掉任何奖项数量为零的国家，然后更新x和y比例尺的定义域以反映条形/国家的数量以及获奖数量的最大值，如示例17-4所示。

### 示例 17-4. 更新柱状图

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

有了更新后的比例尺，我们可以使用数据连接来为提供的数据创建必要的条形。这本质上与示例17-3中显示的函数相同，但使用比例尺来调整条形大小，并使用自定义的 `enter` 方法为新生成的条形添加类和左侧内边距：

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
```



我们自定义了进入方法，为矩形添加了`bar`类。注意，我们需要返回enter对象，以便在join调用后使用。

现在，我们有了一个能响应数据变化的条形图，这种变化在此例中由用户触发。筛选出所有化学奖的数据后，结果如[图17-13](#Figure%2017-13.%20Final%20bar%20chart)所示。尽管还缺少几个关键元素，但构建条形图的艰苦工作已经完成。现在让我们添加坐标轴和一些酷炫的过渡效果，以完成最后的修饰。

![](img/7a5d604429eaae7a8d5d0e870901869a_463_0.png)

图17-13. 最终条形图

### 坐标轴与标签

既然我们已经有了可用的更新模式，现在就来添加任何像样的条形图都需要的坐标轴和轴标签。

D3在高级图表元素方面提供的不多，鼓励你自己动手创建。但它确实提供了一个方便的坐标轴对象，免去了你必须自己构建SVG元素的麻烦。它易于使用，而且如你所料，能很好地与我们的数据更新模式配合，使坐标轴的刻度和标签能够根据所呈现的数据进行响应式变化。

> ### D3坐标轴

D3坐标轴起初可能令人困惑，感觉有点神奇。最好将它们想象成一个插件<sup>6</sup>，它能为你生成正确的坐标轴HTML（线条、刻度、刻度标签等），并且能合理地响应数据的变化（即，如果你更改了比例尺的范围，坐标轴可以相应地改变，使用漂亮、平滑且看起来相当酷的过渡效果）。

6 坐标轴遵循了Mike Bostock在《迈向可重用的图表》中提出的类似模式，使用JavaScript对象的call方法在选定的DOM元素上构建HTML。

通常使用D3坐标轴时，你会创建一个SVG组来容纳它，然后在设置好它将表示的比例尺后，对该组调用坐标轴。在调用过程中，坐标轴对象会将正确的HTML“印”到DOM上。因此，作为简单的演示，以下代码描述了一个简单的图表设置，包含一个SVG x轴组和一个D3坐标轴。在坐标轴组上调用坐标轴会生成坐标轴所需的HTML线条和文本（在CodePen中可以找到一个可运行的示例）。

```html
<!DOCTYPE html>
<meta charset="utf-8">
<script src="static/libs/d3.min.js">
</script>
<style>
  svg {
    width: 600px;
    height: 400px
  }
</style>

<body>
  <svg>
    <g id='chart' transform='translate(20,20)'>
      <g id='x-axis'></g>
    </g>
  </svg>
  <script>
    var scale = d3.scaleLinear()
      .domain([0, 10]).range([0, 400])
    var xaxis = d3.axisBottom().scale(scale)
    d3.select('#x-axis').call(xaxis)
  </script>
</body>
```

1.  创建一个定义域为0到10、范围为400（像素）的比例尺。
2.  创建一个D3底部坐标轴，使用刚才定义的比例尺。
3.  在我们的x轴组上调用D3坐标轴，会生成如图17-15所示的坐标轴HTML分支，其效果如图17-14所示。

![](img/7a5d604429eaae7a8d5d0e870901869a_464_0.png)

![](img/7a5d604429eaae7a8d5d0e870901869a_465_0.png)

在selection上使用call方法是D3的常用技巧，用于创建工具提示、画笔等插件。bl.ocks.org上有大量这样的例子，比如Charl Botha的这个。关键要明白，这并非魔法，理解在call方法调用过程中发生的基本原理当然很重要。

为了定义我们的x轴和y轴，我们需要知道坐标轴要表示什么范围和定义域。在我们的例子中，这与我们x和y比例尺的范围和定义域相同，因此我们将这些值提供给坐标轴的scale方法。D3坐标轴还允许你指定其方向，这将固定刻度和刻度标签的相对位置。对于我们的条形图，我们希望x轴在底部，y轴在左侧。我们的序数x轴将在每个条形上有一个标签，但对于y轴，刻度数字的选择是任意的。十个看起来是个合理的数字，因此我们使用ticks方法进行设置。以下代码展示了我们如何声明条形图的坐标轴：

```javascript
let xAxis = d3.axisBottom().scale(xScale)

let yAxis = d3
    .axisLeft()
    .scale(yScale)
    .ticks(10)
    .tickFormat(function (d) {
        if (nbviz.valuePerCapita) { // ❶
            return d.toExponential()
        }
        return d
    })
```

❶ 我们希望刻度标签的格式能随我们选择的指标（人均或绝对值）而变化。人均值会产生一个很小的数字，最好用指数形式表示（例如，0.000005 → 5e-6）。tickFormat方法允许你获取每个刻度处的数据值，并返回所需的刻度字符串。

我们还需要一些CSS来正确设置坐标轴的样式，移除默认填充，将描边颜色设置为黑色，并使形状渲染清晰。同时，我们也会指定字体大小和字体族：

```css
/* style.css */
.axis { font: 10px sans-serif; }
.axis path, .axis line {
    fill: none;
    stroke: #000;
    shape-rendering: crispEdges;
}
```

现在我们有了坐标轴生成器，需要几个SVG组来容纳它们产生的坐标轴。让我们将这些组作为具有合理类名的组添加到我们的主svg选择器中：

```javascript
svg.append("g")
    .attr("class", "x axis")
    .attr("transform", "translate(0," + height + ")");

svg.append("g")
    .attr("class", "y axis");
```

❶ 根据SVG的约定，*y*是从上往下测量的，因此我们希望*底部定向*的*x*轴从图表顶部向下平移*高度*个像素。

我们条形图的坐标轴具有固定的范围（图表的宽度和高度），但它们的定义域会随着用户筛选数据集而改变。例如，如果用户按经济学类别筛选数据，（国家）条形的数量会减少：这将改变序数*x*比例尺的定义域（条形数量）和定量*y*比例尺的定义域（最大获奖人数）。我们希望显示的坐标轴能随着这些变化的定义域而改变，并配以漂亮的过渡效果。

*示例17-5*展示了如何更新坐标轴。首先，我们使用新数据更新比例尺的定义域（A）。当这些新的比例尺定义域被链接的坐标轴生成器在各自的坐标轴组上调用时，就会反映出来。

*示例17-5. 更新我们条形图的坐标轴*

```javascript
let updateBarChart = function(data) {
    // A. 使用新数据更新比例尺定义域
    xScale.domain( data.map(d => d.code) );
    yScale.domain([0, d3.max(data, d => +d.value)])
    // B. 使用新的比例尺定义域调用坐标轴生成器
    svg.select('.x.axis')
        .call(xAxis)❶
        .selectAll("text")❷
        .style("text-anchor", "end")
        .attr("dx", "-.8em")
        .attr("dy", ".15em")
        .attr("transform", "rotate(-65)");

    svg.select('.y.axis')
        .call(yAxis);
    // …
}
```

❶ 在我们的x轴组元素上调用D3坐标轴，会在其中构建所有必要的坐标轴SVG，包括刻度和刻度标签。D3坐标轴使用内部更新模式来实现向新绑定数据的平滑过渡。

❷ 创建x轴后，我们对生成的文本标签进行一些SVG操作。首先，我们选择坐标轴的文本元素，即刻度标签。然后，我们将它们的文本锚点放置在元素的末尾，并稍微偏移它们的位置。这是因为文本是围绕其锚点旋转的，而我们希望围绕国家标签的末尾（现在位于刻度线下）进行旋转。我们操作的结果如图17-16所示。注意，如果不旋转标签，它们会互相重叠。

![](img/7a5d604429eaae7a8d5d0e870901869a_467_0.png)

现在我们有了可用的坐标轴，让我们为x轴添加一个小标签，然后看看条形图如何处理我们的真实数据：

```javascript
let xPaddingLeft = 20 ❶

let xScale = d3.scaleBand()
    .range([xPaddingLeft, width])
    .padding(0.1)
// ...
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

1.  左侧内边距常量（像素），为y轴标签腾出空间。
2.  将文本逆时针旋转到直立位置。
3.  `dy`是相对于刚刚指定的`y`坐标（6）的相对坐标。通过使用em单位（相对于字体大小），我们可以方便地调整文本的边距和基线。

图17-17显示了使用我们的类别选择器筛选诺贝尔奖获得者数据集中化学奖得主后的结果。条形宽度增加以反映减少的国家数量，两个坐标轴都适应了新的数据集。

![](img/7a5d604429eaae7a8d5d0e870901869a_468_0.png)



我们现在有了一个可工作的柱状图，使用更新模式在用户驱动的数据集变化时进行调整。但尽管它功能齐全，响应数据变化的视觉转换却显得生硬，甚至有些突兀。一种让变化更具吸引力甚至提供更多信息的方式，是让图表在短时间内持续更新，保留的国家柱条从旧位置平滑移动到新位置，同时调整其高度和宽度。这种连续的转换确实能为可视化增添活力，在许多令人印象深刻的D3作品中都能看到。好消息是，转换与D3的工作流程紧密集成，这意味着你只需几行代码就能实现这些酷炫的视觉效果。

### 转换

就目前而言，我们的柱状图功能完备。它通过添加或移除柱条元素，然后使用新数据更新它们来响应数据变化。但从数据的一种状态立即切换到另一种状态，感觉有些生硬，视觉上也略显突兀。

D3的转换功能允许我们平滑地更新元素的视觉状态，使它们在设定的时间段内持续变化。这既具有审美吸引力，有时也能提供信息。⁷ 重要的是，D3转换可以极大地吸引用户，这本身就足以让我们想要掌握它们。

图17-18展示了我们想要达到的效果。当柱状图用新选择的数据集更新时，我们希望任何在过渡前后都存在的国家柱条，能够从它们旧的位置和尺寸平滑地变形到新的位置和尺寸。⁸ 因此，在图17-18中，法国的柱条在整个转换过程中（比如说，几秒钟内）从开始到结束不断增长，中间的柱条宽度和高度也逐渐增加。随着x和y比例尺的变化，坐标轴的刻度和标签也会随之调整。

> ⁷ 例如，当我们把诺贝尔奖获奖数量的衡量标准从绝对值改为人均值时，柱条顺序变化所显示的大量移动就强调了这两种指标之间的差异。

> ⁸ 在动画和计算机图形学领域，这种效果被称为*tweening*（参见此Wikipedia页面）。

![](img/7a5d604429eaae7a8d5d0e870901869a_470_0.png)

图17-18. 更新时平滑的柱条转换

图17-18所示的效果实现起来出奇地简单，但需要理解D3中数据连接的精确方式。默认情况下，当新数据绑定到现有的DOM元素时，是通过数组索引进行的。图17-19以我们选中的柱条为例，展示了这一工作原理。第一个柱条（B0），之前绑定到美国的数据，现在绑定到法国。它保持在第一个位置，并更新其大小和刻度标签。本质上，美国的柱条变成了法国的。⁹

```
bars = svg.selectAll(".bar")
    .data(data);

**旧数据**                  **新数据**
[                          [
  {code: 'USA', ... B0 →→→   {code: 'FRA', ...
  {code: 'GRB', ... B1 →→→   {code: 'USA', ...
  {code: 'DEU', ... B0 →→→   {code: 'GRB', ...
  {code: 'FRA', ... B0 →→→   {code: 'DEU', ...
  {code: 'SWE', ... B0 →→→   {code: 'SWE', ...
  ...                        ...

                    B = bar
```

图17-19. 默认情况下，新数据通过索引连接

为了在过渡期间获得连续性（即，美国柱条在移动到新位置的同时改变为新的高度和宽度），我们需要通过唯一的键（而非索引）来绑定新数据。D3允许你将一个函数作为`data`方法的第二个参数指定，该函数从对象数据中返回一个键，用于将新数据绑定到正确的相应柱条（假设它们仍然存在）。图17-20展示了如何做到这一点。现在，第一个柱条（0）绑定到新的美国数据，其位置通过索引改变，其宽度和高度也更新为新的美国柱条。

![](img/7a5d604429eaae7a8d5d0e870901869a_471_0.png)

图17-20. 使用对象键连接新数据

通过键连接数据为我们的国家柱条提供了正确的起点和终点。现在我们只需要一种方式在它们之间创建平滑的过渡。我们可以通过使用D3一些最酷的方法来实现：`transition`和`duration`。通过在我们更改柱条尺寸和位置属性之前调用这些方法，D3会神奇地在它们之间执行平滑的过渡，如图17-18所示。将转换添加到柱状图更新只需几行代码：

```
// nbviz_core.mjs
nbviz.TRANS_DURATION = 2000 // 以毫秒为单位的时间
// nbviz_bar.mjs
import nbviz from './nbviz_core.mjs'
//...
svg.select('.x.axis')
    .transition().duration(nbiz.TRANS_DURATION) ①
    .call(xAxis) //...
//...
svg.select('.y.axis')
    .transition().duration(nbiz.TRANS_DURATION)
    .call(yAxis);
//...
var bars = svg.selectAll(".bar")
    .data(data, d => d.code) ②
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
    .duration(nbiz.TRANS_DURATION)
    .attr("x", (d) => xScale(d.code))
    .attr("width", xScale.bandwidth())
    .attr("y", (d) => yScale(d.value))
    .attr("height", (d) => height - yScale(d.value));
```

1. 一个持续两秒的过渡，对应我们的`TRANS_DURATION`常量2000（毫秒）。
2. 使用数据对象的`code`属性进行连续的数据连接。
3. x、y、width和height属性将从当前值平滑变形为这里定义的值。

转换适用于现有DOM元素的大多数常见属性和样式。

刚刚展示的转换执行了从起点到终点目标的属性平滑变化，但D3允许对这些效果进行大量调整。例如，你可以使用`delay`方法指定过渡开始前的延迟时间。这个延迟也可以是数据的函数。

可能最有用的额外转换方法是`ease`，它允许你指定元素属性在过渡持续时间内更新的方式。默认的缓动函数是`CubicInOut`，但你也可以指定像`quad`这样的函数，它在过渡进行时加速；或者`bounce`和`elastic`，它们的效果顾名思义，给变化带来弹跳的感觉。还有`sin`，它开始时加速，结束时减速。可以查看easings.net了解不同缓动函数的精彩描述，以及observablehq上通过交互图表辅助的D3缓动函数全面介绍。

如果D3可用的缓动函数不能满足你的需求，或者你特别有雄心壮志，像大多数D3功能一样，你可以自己编写以满足任何细微的要求。`tween`方法提供了你可能需要的细粒度控制。

有了一个基于连接的工作更新模式和一些酷炫的转换，我们完成了诺贝尔奖可视化柱状图。总有改进的空间，但这个柱状图将完全胜任工作。在继续我们诺贝尔奖可视化的其他组件之前，让我们总结一下在这个相当庞大的章节中学到的内容。

> ¹⁰ 转换仅适用于现有元素——你无法淡入一个DOM元素的创建。然而，你可以使用`opacity`CSS样式来淡入和淡出它。

### 更新柱状图

当柱状图模块被导入时，它会将一个回调函数附加到核心模块的`callbacks`数组中。当数据根据用户交互更新时，此回调函数被调用，柱状图用新的国家数据更新：

```
nbviz.callbacks.push(() => { // 1
    let data = nbviz.getCountryData()
    updateBarChart(data)
})
```

1. 当数据更新时，核心模块会调用此匿名函数。

## 总结

这是一个庞大且颇具挑战性的章节。D3并非最容易学习的库，但我通过将内容分解成易于消化的部分，平滑了学习曲线。花时间吸收基本理念，并且关键的是，开始为自己设定一些小目标来拓展你的D3知识。我认为D3很大程度上是一门艺术，而且比大多数库更需要边做边学。

理解和有效应用D3的关键要素是更新模式及相关的数据绑定。如果你从根本上理解了这一点，D3大多数其他炫酷的效果就能顺利掌握。专注于`data`、`enter`、`exit`和`remove`方法，确保你真正理解发生了什么。这是摆脱D3编程中那种大量“复制粘贴”风格（虽然这种风格最初效率很高，因为网上有很多酷炫的例子，但最终会让人沮丧）的唯一途径。使用浏览器的开发者控制台（目前Chrome和Chromium在这方面有最好的工具）来检查DOM元素，通过`__data__`变量查看绑定到它们的数据。如果数据与你的预期不符，找出原因会让你学到很多。

你现在应该对D3的核心技术有了相当好的基础。在下一章中，我们将用一个更具雄心的图表——诺贝尔奖时间线——来挑战这些新技能。



## 可视化个人奖项

在第17章中，你已经学习了D3的基础知识，包括如何选择和修改DOM元素、如何添加新元素，以及如何应用数据更新模式——这是交互式D3的核心机制。在本章中，我将扩展你目前所学的内容，向你展示如何构建一个相当新颖的视觉元素，按年份显示所有诺贝尔个人奖项（图18-1）。这个诺贝尔时间轴将帮助我们拓展上一章的知识，演示许多新技术，包括更高级的数据操作。

![](img/7a5d604429eaae7a8d5d0e870901869a_474_0.png)

让我们从构建时间轴图表的HTML框架开始。

### 构建框架

我们的目标图表的构建方式类似于上一章详细介绍的诺贝尔奖条形图。我们首先使用D3选择ID为`nobel-time`的`<div>`容器，然后利用容器的宽度和高度，结合我们指定的边距，创建我们的svg图表组：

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

有了svg图表组，接下来我们添加比例尺和坐标轴。

### 比例尺

为了放置圆形指示器，我们使用两个序数比例尺（示例18-1）。x轴比例尺使用`rangeRoundBands`方法，在圆圈之间指定10%的间距。由于我们使用x轴比例尺设置圆圈的直径，因此y轴比例尺的范围高度需要手动调整以容纳所有指示器，并在其间留出一些间距。我们使用`rangeRoundPoints`将坐标舍入到整数像素。

示例18-1. 图表的两个序数带状比例尺，分别用于x轴和y轴

```
let xScale = d3.scaleBand()
    .range([0, width])
    .padding(0.1) ①
    .domain(d3.range(1901, 2015))

let yScale = d3.scaleBand()
    .range([height, 0]).domain(d3.range(15)) ②
```

- ① 我们使用0.1的间距因子，这大约是指示器直径的10%。
- ② 定义域为[0, ..., 15]，其中15是历史上任何一年颁发的最多奖项数量。

与上一章的条形图不同，这个图表的范围和定义域都是固定的。x轴比例尺的定义域是诺贝尔奖运行的年份，y轴比例尺的定义域是从零到任何特定年份的最大奖项数（2000年为14）。这些都不会因用户交互而改变，因此我们在`update`方法之外定义它们。

### 坐标轴

由于任何一年最多有14个奖项，并且每个奖项都有一个圆形指示器，因此在必要时很容易通过肉眼计数奖项数量。考虑到这一点，重点在于提供奖项分布的相对指标（例如，显示二战后美国科学奖项的激增），以及图表较长的长度，y轴对于我们图表来说是多余的。

对于x轴，标记每个十年的起始年份似乎比较合适。它减少了视觉杂乱，也是绘制历史趋势的标准人类方式。示例18-2展示了我们x轴的构建过程，使用了D3便捷的坐标轴对象。我们使用`tickValues`方法覆盖刻度值，过滤定义域范围（1900-2015）以仅返回以零结尾的日期。

示例18-2. 创建x轴，每十年设置刻度标签

```
let xAxis = d3.axisBottom()
    .scale(xScale)
    .tickValues(
      xScale.domain().filter(function (d, i) {
        return !(d % 10) ❶
      })
    )
```

- ❶ 我们只想每10年设置一个刻度，因此通过过滤x轴比例尺的定义域值，并使用其索引来选择那些能被10整除的值。这些值对10取模（%）得到0，我们对其应用布尔非运算符（!）产生true，从而通过过滤器。

这将为以0结尾的年份返回true，从而在每个十年的起始位置生成一个刻度标签。

与比例尺一样，我们不预期坐标轴会发生变化，因此我们可以在`updateTimeChart`函数中接收数据集之前添加它们：

```
svg.append("g") // 用于容纳坐标轴的组
    .attr("class", "x axis")
    .attr("transform", "translate(0," + height + ")")
    .call(xAxis) ❷
    .selectAll("text") ❸
    .style("text-anchor", "end")
    .attr("dx", "-.8em")
    .attr("dy", ".15em")
    .attr("transform", "rotate(-65)");
```

- ❷ 在svg组上调用我们的D3坐标轴对象，该对象负责构建坐标轴元素。
- ❸ 与第426页的“坐标轴和标签”中一样，我们旋转坐标轴的刻度标签，将其斜向放置。

处理完坐标轴和比例尺后，我们只需添加一个带有彩色类别标签的小图例，就可以进入图表中酷炫的交互元素部分了。

¹ D3提供了一些便捷的刷子工具，可以轻松选择x轴或y轴的部分区域。结合过渡效果，这可以成为增加大型数据集分辨率的一种引人入胜且直观的方式。可以参考这个bl.ocks.org页面中的优秀示例。

### 类别标签

我们静态组件的最后一个部分是一个图例，包含图18-2所示的类别标签。

![](img/7a5d604429eaae7a8d5d0e870901869a_477_0.png)

图18-2. 类别图例

要创建图例，我们首先创建一个类为`labels`的组来容纳标签。我们将`nbviz.CATEGORIES`数据绑定到此`labels`组上的标签选择集中，进入绑定的数据，并为每个类别附加一个组，在y轴上按索引偏移：

```
let catLabels = chartHolder.select('svg').append('g')
    .attr('transform', "translate(10, 10)")
    .attr('class', 'labels')
    .selectAll('label').data(nbviz.CATEGORIES) ①
    .join('g')
    .attr('transform', function(d, i) {
        return "translate(0," + i * 10 + ")"; ②
    });
```

- ① 我们使用标准的`data`后跟`join`方法，将类别数组（["Chemistry", "Economics", ...]）连接到标签组。
- ② 为每个类别创建一个组，垂直间距为10像素。

现在我们有了`catLabels`选择集，接下来为每个组添加一个圆形指示器（与时间轴中看到的相匹配）和文本标签：

```
catLabels.append('circle')
    .attr('fill', (nbviz.categoryFill))
    .attr('r', xScale.bandwidth()/2);

catLabels.append('text')
    .text(d => d)
    .attr('dy', '0.4em')
    .attr('x', 10);
```

- ❶ 我们使用共享的`categoryFill`方法，根据绑定的类别返回一种颜色。
- ❷ x轴比例尺的`bandwidth`方法返回两个类别标签之间的距离。我们将使用这个值的一半作为圆形标签标记的半径。

`categoryFill`函数（示例18-3）定义在*nbviz_core.js*中，应用程序使用它为类别提供颜色。D3提供了一系列颜色方案，形式为颜色十六进制代码数组，可用作我们的SVG填充颜色。你可以在[Observable](https://observablehq.com)上查看颜色方案的演示。我们处理的是类别，所以我们将使用Category10颜色组。

示例18-3. 设置类别颜色

```
// nbviz_core.js
nbviz.CATEGORIES = [
    "Physiology or Medicine", "Peace", "Physics",
    "Literature", "Chemistry", "Economics"];

nbviz.categoryFill = function(category){
    var i = nbviz.CATEGORIES.indexOf(category);
    return d3.schemeCategory10[i];
};
```

- ❶ D3的`schemeCategory10`是一个包含10种颜色十六进制代码的数组（`['#1f77b4', '#ff7f0e', ...]`），我们可以使用奖项类别索引来应用它们。

现在我们已经涵盖了时间轴图表的所有静态元素，接下来让我们看看如何用D3的*嵌套*库将其塑造成可用的形式。

### 嵌套数据

为了创建这个时间轴组件，我们需要将扁平的获奖者对象数组重新组织成一种形式，以便我们可以将其绑定到时间轴中的各个诺贝尔奖。我们需要将数据与D3绑定得尽可能顺畅，



### 使用嵌套数据联结添加获奖者

在上一章第424页的“组装条形图”一节中，我们了解了D3较新的联结方法如何轻松地将数据（在该例中是各国的获奖数量）的变更与该数据的可视化（在该例中是条形图中的条形）同步。我们的“按年份获奖者”图表本质上是一个条形图，其中各个条形由奖项（圆形标记）表示。现在，我们将看到如何通过使用两次数据联结和上一节生成的嵌套数据集轻松实现这一点。

嵌套数据首先从`onDataChange`传递到我们时间图表的`updateTimeChart`方法。然后，我们使用第一次数据联结创建年份组，使用我们的顺序型x比例尺（它将年份映射到像素位置，参见示例18-1）对它们进行定位，并按年份命名：

```javascript
nbviz.updateTimeChart = function (data) {

    let years = svg.selectAll('.year').data(data, d => d.key) ❶

    years
        .join('g') ❷
        .classed('year', true)
        .attr('name', d => d.key)
        .attr('transform', function (year) {
            return 'translate(' + xScale(+year.key) + ',0)'
        })
        //…
}
```

❶ 我们希望按年份键（而非默认的数组索引）将年份数据联结到其对应的列。对于用户选择的数据集（其嵌套数组中经常会出现年份间隔），数组索引会发生变化。

❷ 我们的第一次数据联结使用键值数组，按年份生成圆形-条形组。

让我们使用Chrome的“Elements”标签页查看我们通过这次数据联结所做的更改。图18-3显示了我们按年份创建的组，它们整齐地嵌套在其父图表组中。

```html
HTML before
▼ <div id="chart-holder" class="_dev">
    ▼ <div id="nobel-time">
        ▼ <svg width="1000" height="150">
            ▼ <g class="chart" transform="translate(40,20)">
                ▶ <g class="x axis" transform="translate(0,100)">...</g>
                ▶ <g class="labels" transform="translate(10, 10)">...</g>
            </svg>
            ...
HTML after
▼ <div id="nobel-time">
    ▼ <svg width="1000" height="150">
        ▼ <g class="chart" transform="translate(40,20)">
            ▶ <g class="x axis" transform="translate(0,100)">...</g>
            <g class="year" name="1901" transform="translate(18,0)"></g>
            <g class="year" name="1902" transform="translate(26,0)"></g>
            <g class="year" name="1903" transform="translate(34,0)"></g>
            <g class="year" name="1904" transform="translate(42,0)"></g>
            <g class="year" name="1905" transform="translate(50,0)"></g>
```

图18-3. 第一次数据联结期间创建年份组的结果。

让我们检查以确保嵌套数据已正确绑定到其对应的年份组。在图18-4中，我们通过年份名称选择一个组元素并检查它。如要求所示，正确的数据已按年份绑定，显示了1901年六位诺贝尔奖获得者的数据对象数组。

在将年份组数据联结到各自的组后，我们现在可以将这些值联结到代表每个年份的圆形标记组。我们需要做的第一件事是选择所有包含我们刚刚添加的键值数据的年份组，并将值数组（该年份的奖项）绑定到一些*获奖者*占位符上，这些占位符很快将与一些圆形标记联结。这通过以下D3调用实现：

```javascript
let winners = svg
    .selectAll('.year')
    .selectAll('circle') ❶
    .data(
        d => d.values, ❷
        d => d.name ❸
    );
```

❶ 我们将为值数组中的每个奖项创建一个圆形标记。

❷ 我们将使用值数组通过D3的联结创建圆形。

❸ 我们使用一个可选的键按名称跟踪圆形/获奖者——正如我们稍后将看到的，这对过渡效果很有用。

![图18-4. 使用Chrome控制台检查第一次数据联结的结果](img/7a5d604429eaae7a8d5d0e870901869a_483_0.png)

现在我们已经用获奖条目数据创建了我们的*圆形*占位符，剩下的就是使用D3的*联结*方法将这些占位符联结到一个圆形。这将跟踪数据的任何更改，并确保圆形被同步地创建和销毁。示例18-4显示了其余所需的高度简洁的代码。

#### 示例18-4. 第二次数据联结，产生奖项的圆形指示器

```javascript
winners
  .join((enter) => {
    return enter.append('circle') ❶
        .attr('cy', height)
  })
  .attr('fill', function (d) {
    return nbviz.categoryFill(d.category) ❷
  })
  .attr('cx', xScale.bandwidth() / 2) ❸
  .attr('r', xScale.bandwidth() / 2)
  .attr("cy", (d, i) => yScale(i));
```

❶ 使用自定义的`enter`方法追加任何需要的新圆形，并为它们提供一个默认的y位置，位于图表的底部（对于SVG，y轴向下为正）。



一个辅助方法根据奖项类别返回颜色。

年份分组已具备正确的 x 位置，因此我们只需利用条形的宽度来设置半径，并将圆形居中于条形中央。y 轴比例尺则通过获奖者数组中的索引 i 来设定条形的高度。

示例 18-4 中的代码负责构建我们的奖项时间图表，根据需要创建新的指示器圆形并将其放置在正确位置，同时保留现有的圆形，这些位置由它们的数组索引决定（参见图 18-5）。

![图 18-5](img/7a5d604429eaae7a8d5d0e870901869a_484_0.png)

虽然我们已经制作了一个功能完善的时间线，它能响应用户驱动的数据变化，但这种过渡显得有些生硬且缺乏吸引力。² 现在让我们看看 D3 强大功能的一个绝佳示范：仅仅添加两行代码，就能在我们的状态时间线变化时，带来相当酷炫的视觉效果。

### 小小的过渡火花

目前的情况是，当用户选择一个新的数据集时，³ 示例 18-4 中的更新模式会立即设置相关圆形的位置。我们现在要做的是将这种重新定位动画化，使其在几秒钟内平滑过渡。

任何用户驱动的筛选操作，要么会保留一些现有指示器（例如，当我们从所有类别中只选择化学奖时），要么会添加一些新的指示器（例如，将我们的类别从物理学更改为化学），或者两者兼而有之。一个边缘情况是筛选后没有任何结果（例如，选择女性经济学获奖者）。这意味着我们需要决定现有指示器应该做什么，以及如何为新指示器的定位添加动画。

图 18-6 展示了当我们选择现有数据的一个子集时希望发生的情况，这里是筛选所有诺贝尔奖，仅包含物理学获奖者。当用户选择物理学类别时，除物理学外的所有指示器都通过 exit 和 remove 方法被移除。与此同时，现有的物理学指示器开始一个从当前位置到最终位置的两秒过渡，该最终位置由其数组索引决定。

![图 18-6](img/7a5d604429eaae7a8d5d0e870901869a_485_0.png)

图 18-6。选择现有数据子集时的过渡效果

你可能会惊讶地发现，这两种视觉效果——平滑移动现有条形到新位置，以及从图表底部生长出任何新条形——只需在现有代码上添加两行就能实现。这充分证明了 D3 数据连接概念及其成熟设计的强大。

为了实现所需的过渡效果，我们在设置圆形标记的 y 位置（cy 属性）之前，添加了对 transition 和 duration 方法的调用。这些方法使圆形的重新定位变得平滑，在两秒（2000毫秒）内缓动到位：

```
winners
  .join((enter) => {
    return enter.append('circle').attr('cy', height) ❶
  })
  .attr('fill', function (d) {
    return nbviz.categoryFill(d.category)
  })
  .attr('cx', xScale.bandwidth() / 2)
  .attr('r', xScale.bandwidth() / 2)
  .transition() ❷
  .duration(2000)
  .attr("cy", (d, i) => yScale(i));
```

1.  任何新圆形都从图表底部开始。
2.  所有圆形在 2000 毫秒的持续时间内缓动到它们的 y 位置。

如你所见，D3 使得为数据过渡添加酷炫的视觉效果变得非常容易。这证明了其扎实的理论基础。我们现在拥有完整的时间线图表，它能平滑地响应用户发起的数据变化。

### 更新条形图

当时间图表模块被导入时，它会向核心模块的 callbacks 数组追加一个回调函数。当数据因用户交互而更新时，此回调函数被调用，并使用按年份嵌套的新国家数据更新时间图表：

```
nbviz.callbacks.push(() => {
    let data = nbviz.nestDataByYear(nbviz.countryDim
                                    .top(Infinity))
    updateTimeChart(data)
})
```

1.  当数据更新时，此匿名函数在核心模块中被调用。

## 总结

继第 17 章的条形图之后，本章扩展了更新模式，展示了如何对嵌套数据使用第二个数据连接来创建一种新颖的图表类型。必须强调的是，这种创建新颖可视化的能力是 D3 的巨大优势：你不受传统图表库特定功能的束缚，而是可以实现对数据的独特转换。正如我们的诺贝尔奖条形图所示，构建常规的动态图表很容易，但 D3 还允许更多的可能性。

我们还看到了，一旦建立了稳固的更新模式，通过引人入胜的转换来使你的可视化变得生动是多么容易。

在下一章中，我们将使用 D3 强大的地形库来构建诺贝尔可视化（Nobel-viz）的地图组件。

# 第 19 章 使用 D3 绘制地图

构建和定制地图可视化是 D3 的核心优势之一。它拥有一些非常复杂的库，支持各种投影方式，从常用的墨卡托投影和正交投影，到更为深奥的等距圆锥投影。地图绘制似乎是 D3 核心开发者 Mike Bostock 和 Jason Davies 的一种执念，他们对细节的关注令人惊叹。如果你有地图绘制问题，D3 很可能能够处理所需的繁重工作。¹ 在本章中，我们将使用诺贝尔奖可视化（Nobel-viz）地图（图 19-1）来介绍 D3 的核心地图绘制概念。

![图 19-1](img/7a5d604429eaae7a8d5d0e870901869a_488_0.png)

图 19-1。本章的目标元素

¹ 例如，几何投影的数学原理可能会很快变得复杂。

## 可用地图

最受欢迎的地图格式是过时的 [shapefile](https://example.com)，它最初是为地理信息系统（GIS）软件开发的。有许多免费和专有的桌面程序² 可用于操作和生成 shapefile。

不幸的是，shapefile 并非为网络而设计，而网络更倾向于使用基于 JSON 的地图格式，并且需要小而高效的表示以限制带宽和相关延迟。

好消息是，有许多便捷的方法可以将 shapefile 转换为我们首选的 TopoJSON 格式，³ 这意味着你可以在软件中操作你的 shapefile，然后将其转换为网络友好的格式。在网络数据可视化中寻找地图的标准方法是首先查找 TopoJSON 或 GeoJSON 版本，然后在更丰富的 shapefile 池中搜索，最后作为备用方案，使用 shapefile 或等效的编辑器自行制作。根据你计划进行的地图可视化数量，可能已经存在现成的解决方案。对于世界地图或大陆投影（例如流行的 Albers USA）之类的东西，你通常可以找到许多具有不同精度级别的解决方案。

对于我们的诺贝尔地图，我们需要全球地图，至少显示所有 58 个诺贝尔奖获奖国家，并且几乎所有国家都有标注的形状。幸运的是，D3 提供了许多示例世界地图，一种是 50 米网格分辨率，另一种是更小的 110 米分辨率地图。后者适合我们相对粗略的要求。⁴

## D3 的地图数据格式

D3 使用两种基于 JSON 的几何数据格式：[GeoJSON](https://example.com) 和 [TopoJSON](https://example.com)。TopoJSON 是 GeoJSON 的一个扩展，由 Mike Bostock 设计，用于编码拓扑。GeoJSON 更易于阅读，但在大多数情况下 TopoJSON 效率更高。通常，地图会被转换为 TopoJSON 以用于网络传输，因为大小是一个重要考量因素。然后，在浏览器端通过 D3 将 TopoJSON 转换为 GeoJSON，以简化 SVG 路径创建、特征优化等。

![TopoJSON 与 GeoJSON 的区别](img/7a5d604429eaae7a8d5d0e870901869a_489_0.png)

[Stack Overflow](https://example.com) 上有一个关于 TopoJSON 和 GeoJSON 区别的很好总结。

² 我使用并强烈推荐开源的 [QGIS](https://example.com)。

³ Python 的 `topojson.py` 和 TopoJSON 命令行程序。

⁴ 正如我们将看到的，它确实缺少我们的几个诺贝尔奖国家，但这些国家太小而无法点击，并且我们拥有它们中心的坐标，允许覆盖一个视觉提示。



现在让我们来看看这两种格式。理解它们的基本结构很重要，花点功夫在这上面是值得的，尤其是在你的地图制作工作变得更加宏大的时候。

### GeoJSON

GeoJSON 文件包含一个类型对象，可以是 Point、MultiPoint、LineString、MultiLineString、Polygon、MultiPolygon、GeometryCollection、Feature 或 FeatureCollection 之一。类型成员值的大小写必须是驼峰式（CamelCase），如图所示。它们也可以包含一个 `crs` 成员，用于指定特定的坐标参考系统。

FeatureCollection 是最大的 GeoJSON 容器，包含多个区域的地图通常使用这种格式。FeatureCollection 包含一个 `features` 数组，其每个元素都是上一段所列类型的 GeoJSON 对象。

示例 19-1 展示了一个典型的 FeatureCollection，包含一个国家地图数组，其边界由 Polygon 指定。

#### 示例 19-1. GeoJSON 地图数据格式

```json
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
            [61.210817, 35.650072],
            [62.230651, 35.270664],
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
            [...]
          ]
        ]
      }
    }
  ]
}
```

1.  每个 GeoJSON 文件包含一个单一对象，具有一个 `type` 并包含…
2.  …一个要素数组——在本例中是国家对象…
3.  …以及基于坐标的、多边形几何体。
4.  注意，地理坐标以 [经度, 纬度] 的顺序给出，这与传统的地理定位顺序相反。这是因为 GeoJSON 使用 [X,Y] 坐标系。

尽管 GeoJSON 比 shapefiles 更简洁，并且采用了首选的 JSON 格式，但在地图编码中存在大量冗余。例如，共享边界被指定了两次，浮点坐标格式相当不灵活，并且对于许多任务来说过于精确。TopoJSON 格式旨在解决这些问题，并提供一种更高效的方式将地图交付给浏览器。

### TopoJSON

TopoJSON 由 Mike Bostock 开发，是 GeoJSON 的扩展，它编码拓扑结构，将几何体从称为弧（arcs）的共享线段池中缝合在一起。由于它们复用了这些弧，TopoJSON 文件通常比等效的 GeoJSON 文件小 80%！此外，采用拓扑方法表示地图使得许多利用拓扑的技术成为可能。其中之一是拓扑保持形状简化⁵，它可以消除 95% 的地图点，同时保留足够的细节。这也便于创建变形地图和自动地图着色。示例 19-2 展示了 TopoJSON 文件的结构。

⁵ 参见 [Mike Bostock 的这个网站](https://bost.ocks.org/mike/)，有一个非常酷的例子。

#### 示例 19-2. 我们的 TopoJSON 世界地图结构

```json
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
    "arcs":[[[67002,72360],[284,-219],[209...]], /*<- arc*/ number 0
             [[70827,73379],[50,-165]], ...      /*<- arc number 1*/
    ],
    "transform":{
        "scale":[
            0.003600036...,
            0.001736468...
        ],
        "translate":[
            -180,
            -90
        ]
    }
}
```

1.  TopoJSON 对象具有 `Topology` 类型，并且必须包含一个 `objects` 对象和一个 `arcs` 数组。
2.  在本例中，对象是 `countries` 和 `land`，两者都是由弧定义的 `GeometryCollection`。
3.  每个几何体（在本例中定义了一个国家形状）由多条弧路径定义，这些路径由它们在 `arcs` 数组中的索引引用组成连续的弧。
4.  用于构造对象的组件弧数组。弧通过索引被引用。
5.  用于将位置量化为整数而非浮点数所需的数字。

如果你必须将地图数据获取到 Web 浏览器中，TopoJSON 格式较小的体积显然是一个很大的优势。通常只有 GeoJSON 格式可用，因此能够将其转换为 TopoJSON 就显得很方便。D3 提供了一个小型的命令行工具来完成这项工作。它被称为 `geo2topo`，是 TopoJSON 包的一部分，可以通过 node 安装。

## 将地图转换为 TopoJSON

你可以通过 node 仓库安装 TopoJSON（参见[第 1 章](#)），使用 `-g` 标志进行全局⁶安装：

```bash
$ npm install -g topojson
```

安装 `topojson` 后，将现有的 GeoJSON 转换为 TopoJSON 非常简单。这里我们在命令行中对一个 *GeoJSON geo_input.json* 文件调用 `geo2topo`，并指定一个输出文件 *topo_output.json*：

```bash
$ geo2topo -o topo_output.json geo_input.json
```

或者，你可以将结果通过管道输出到文件：

```bash
$ geo2topo geo_input.json > topo_output.json
```

`geo2topo` 有许多有用的选项，例如量化（quantization），它允许你指定地图的精度。尝试这个选项可以生成一个体积小得多的文件，而质量几乎没有可察觉的下降。你可以在 [geo2topo 命令行参考](#) 中查看完整规范。如果你想以编程方式转换地图文件，有一个方便的 Python 库可以完成这项工作，即 *topojson.py*。你可以在 [GitHub](#) 上找到它。

现在我们已经将地图数据转换为轻量级、高效、针对 Web 优化的格式，让我们看看如何使用 JavaScript 将其变成交互式 Web 地图。

## D3 Geo、投影和路径

D3 有一个客户端 *topojson* 库，专门用于处理 TopoJSON 数据。这会将优化的、基于弧的 TopoJSON 转换为基于坐标的 GeoJSON，准备由 D3 的投影和路径（*d3.geo* 库中的对象）处理。

[示例 19-3](#) 展示了从 TopoJSON *world-100m.json* 地图中提取我们诺贝尔地图所需的 GeoJSON 要素的过程。这为我们提供了代表国家及其边界的基于坐标的多边形。

为了从刚刚传递到浏览器的 TopoJSON *world* 对象中提取所需的 GeoJSON 要素，我们使用 `topojson` 的 `feature` 和 `mesh` 方法。`feature` 返回指定对象的 GeoJSON Feature 或 FeatureCollection，`mesh` 返回表示指定对象网格的 GeoJSON MultiLineString 几何对象。

`feature` 和 `mesh` 方法将 TopoJSON 对象作为第一个参数，将要提取的要素的引用作为第二个参数（示例 19-3 中的 `land` 和 `countries`）。在我们的世界地图中，`countries` 是一个 FeatureCollection，其 `features` 数组包含各国（示例 19-3，❷）。

`mesh` 方法有第三个参数，用于指定一个过滤函数，该函数以共享弧段的两个几何对象（`a` 和 `b`）作为参数。如果弧段不被共享，则 `a` 和 `b` 相同，这使我们能够过滤掉我们世界地图中的外部边界（示例 19-3，❸）。

### 示例 19-3. 提取我们的 TopoJSON 要素

```javascript
// nbviz_main.mjs
import { initMap } from './nbviz_map.mjs'

Promise.all([
    d3.json('static/data/world-110m.json'), ❶
    d3.csv('static/data/world-country-names-nobel.csv'),
    // ...
]).then(ready)

function ready([worldMap, countryNames, countryData, winnersData]) {
    // ...
    nbviz.initMap(worldMap, countryNames)
}

// nbviz_map.mjs
export let initMap = function(world, names) {
    // 从 TOPOJSON 中提取我们需要的要素
    let land = topojson.feature(world, world.objects.land),
        countries = topojson.feature(world, world.objects.countries)
                   .features, ❷
        borders = topojson.mesh(world, world.objects.countries,
                   function(a, b) { return a !== b; }); ❸
    // ...
}
```

❶ 使用 D3 的辅助函数加载地图数据，并将其发送到一个 `ready` 函数以初始化地图图表。

❷ 使用 topojson 从 TopoJSON 数据中提取所需的要素，并以 GeoJSON 格式交付它们。

❸ 过滤出仅在国家之间共享的内部边界。如果一条弧段只被一个几何体（在本例中是一个国家）使用，则 `a` 和 `b` 是相同的。

D3 中的地图表示通常遵循一个标准模式。我们首先使用 D3 众多不同的投影选项之一创建一个 D3 投影。然后，我们使用此投影创建一个路径。然后，此路径用于转换要素和网格



## 地图投影

自人们认识到地球是一个球体以来，地图所面临的主要挑战可能就是如何将一个三维的地球仪或其重要部分，以二维形式呈现出来。1569年，佛兰德制图家杰拉杜斯·墨卡托通过一个著名的方法解决了这个问题：从地球中心向重要的边界坐标引出直线，然后将这些线投射到一个包裹的圆柱上。这种方法具有一个实用的特性，即将恒向线（又称*等角航线*）表示为直线段，这对于地图的目标用户——航海者来说，是一个非常有用的功能。不幸的是，投影过程会扭曲距离和面积，使得比例尺从赤道向两极移动时逐渐变大。结果，巨大的非洲大陆在地图上看起来并不比格陵兰岛大多少，而实际上它的面积大约是格陵兰岛的14倍。

所有的投影，如同墨卡托投影一样，都是一种折衷方案。而D3的强大之处在于，其丰富的投影选择意味着可以平衡这些折衷，从而为特定任务找到合适的投影。[^7] 图19-2展示了我们的诺贝尔地图的一些替代投影方案，包括最终可视化中所选用的等距矩形投影。当时的约束条件是：在矩形窗口内显示所有诺贝尔奖获奖国家，并尽可能最大化可用空间，尤其是在欧洲，那里有很多国家地理面积较小，但相对而言获得了较多奖项。

要创建一个D3投影，只需使用一个适用的 *d3.geo* 方法：

```
let projection = d3.geoEquirectangular()
// ...
```

D3投影有许多实用的方法。通常使用 *translate* 方法将地图平移容器宽度和高度的一半，以覆盖默认值 [480, 250]。你还可以设置精度（precision），这会影响投影中使用的*自适应重采样*程度。自适应重采样是一种聪明的技术，它能在保持高效性能的同时提高投影线条的准确性。[^8] 地图的比例尺及其中心点的经纬度可以通过 *scale* 和 *center* 方法来设置。

[^7]: *D3的扩展投影集*是D3的一个扩展包的一部分，不包含在主库中。
[^8]: 参见 *https://oreil.ly/oAppn* 以获取一个精彩的演示。

![](img/7a5d604429eaae7a8d5d0e870901869a_496_0.png)

图19-2. 诺贝尔地图的一些替代投影方案

将投影方法组合起来，以下是我们诺贝尔可视化世界等距矩形地图所使用的代码。请注意，这段代码经过手动调整，以最大化分配给诺贝尔奖获奖国家的空间。两极被截断了，因为北极和南极都没有获奖者（请注意，等距矩形投影假定宽高比为2）：

```
let projection = d3.geoEquirectangular()
    .scale(193 * (height/480)) ①
    .center([15,15]) ②
    .translate([width / 2, height / 2])
    .precision(.1);
```

① 略微放大；默认高度为480，比例尺为153。

② 以东经15度、北纬15度为中心。

定义好我们的等距矩形投影后，让我们看看如何用它来创建一个路径生成器，这个生成器进而用于创建SVG地图。

### 路径

一旦你为地图选定了合适的投影，就可以用它来创建一个D3地理路径生成器。这是SVG路径生成器（d3.svg.path）的一个专门变体。这个路径生成器接收任何GeoJSON的要素（Feature）或几何对象，例如FeatureCollection、Polygon或Point，并返回用于d元素的SVG路径数据字符串。例如，对于我们地图的边界对象，描述MultiLineString的地理边界坐标被转换为SVG的路径坐标。

通常，我们创建路径并一次性设置其投影：

```
var projection = d3.geoEquirectangular()
// ...

var path = d3.geoPath()
            .projection(projection);
```

通常，我们把路径当作一个函数，使用datum方法（用于绑定单个对象——而非数组，并且是data([object])的简写）绑定GeoJSON数据，来生成SVG路径的d属性。因此，要使用我们刚刚通过topojson.mesh提取的边界数据来绘制国界线，我们使用以下代码：

```
// BOUNDRY MARKS
svg.insert("path", ".graticule")  ❶
    .datum(borders)
    .attr("class", "boundary")
    .attr("d", path);
```

❶ 我们希望将边界SVG插入到地图经纬网（网格）覆盖层的前面（下方）。

图19-3展示了Chrome控制台中输出的TopoJSON边界对象（从我们的世界地图数据中提取），以及使用等距矩形投影的*d3.geo*路径生成的路径结果。

地理路径生成器是D3地图呈现的支柱。我建议尝试使用不同的投影配合简单的几何图形来感受其效果，查阅在*bl.ocks.org*上令人惊叹的示例数量以及D3在[GitHub页面](https://github.com/d3)上的文档，并查看这个[精彩的小演示](https://observablehq.com/@d3/gallery)。

![](img/7a5d604429eaae7a8d5d0e870901869a_498_0.png)

图19-3. 路径生成器，从几何数据到SVG路径

现在，让我们来看看你在地图中会用到的一个实用*d3.geo*组件——经纬网格（Graticule）。

## 经纬网格

*d3.geo*的一个实用组件，也是我们诺贝尔地图中用到的，是经纬网格（graticule），它是地理形状生成器之一。[^9] 它创建了一个由子午线（经线）和平行线（纬线）组成的全球网格，默认间距为10度。当我们的路径应用于这个经纬网格时，它会生成一个适当投影的网格，如前面的图19-1所示。

示例19-4展示了如何向你的地图添加经纬网格。请注意，如果你希望网格覆盖在地图路径之上，那么它的SVG路径在DOM树中应该位于地图路径之后。正如你将看到的，你可以使用D3的 *insert* 方法来强制执行此顺序。

示例19-4. 创建经纬网格

```
var graticule = d3.geo.graticule()
        .step([20, 20]); // ❶

svg.append("path")
   .datum(graticule) // ❷
   .attr("class", "graticule")
   .attr("d", path); // ❸
```

[^9]: 完整列表请参见D3的GitHub。

- ❶ 创建一个经纬网格，将网格间距设置为20度。
- ❷ 注意datum是data([graticule])的简写。
- ❸ 使用路径生成器来接收经纬网格数据并返回网格路径。

现在我们有了网格覆盖层，以及使用所需投影将地图文件转换为SVG路径的能力，让我们将这些元素组合起来。

## 组合元素

运用前面讨论的投影、路径和经纬网格组件，我们现在来创建基本地图。这张地图旨在响应用户事件，高亮显示所选获奖者代表的那些国家，并在这些国家的中心位置用一个填充的红色圆圈来反映获奖者数量。我们将单独处理这个交互式更新部分。

示例19-5展示了构建基本世界地图所需的代码。它遵循了一个现在应该熟悉的模式：从其div容器（ID为nobel-map）获取mapContainer，向其附加一个`<svg>`标签，然后继续添加SVG元素，在本例中就是D3生成的地图路径。

我们的地图有固定的组成部分（例如投影和路径的选择），这些不依赖于任何数据变化，定义在初始化方法nbviz.initMap之外。当使用服务器数据初始化可视化时，会调用nbviz.initMap。它接收TopoJSON世界对象，并使用路径对象来构建基本地图。图19-4展示了结果。

示例19-5. 构建地图基础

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
```



### 更新地图

我们的诺贝尔地图首次更新发生在可视化初始化时。此时选定的数据集未经筛选，包含所有诺贝尔奖得主。随后，根据用户应用的筛选条件（例如，所有化学奖得主或来自法国的得主），数据集将发生变化，我们的地图也会相应改变。

因此，更新地图涉及向其发送一个包含诺贝尔奖获奖国家及其当前获奖数量的数据集，该数据集取决于用户应用的筛选条件。为此，我们使用一个 `updateMap` 方法：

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
  // ... 还有56个国家
]
```

-   当前选定数据集中美国的获奖者数量。

我们希望在将其发送给D3地图之前转换这个数组。以下代码完成此任务，提供一个国家对象数组，每个对象包含属性 `geo`（国家的GeoJSON几何体）、`name`（国家名称）和 `number`（该国的诺贝尔奖得主数量）：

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

-   过滤掉没有获奖者的国家——我们只在地图上显示获奖国家。
-   使用国家的键（此处为其名称）检索其GeoJSON特征。

我们想在获奖国家的中心显示一个红色圆形指示器，表明获奖数量。圆的面积应与获奖数量（绝对值或人均值）成正比，这意味着（根据圆面积 = π × 半径²）它们的半径应是该获奖数量平方根的函数。D3提供了一个方便的 `sqrt` 缩放（scale）来满足这种需求，允许你设置一个定义域（此处为最小和最大获奖数量）和一个值域（最小和最大指示器半径）。

让我们看一个 `sqrt` 缩放实际应用的快速示例。在以下代码中，我们设置了一个定义域在0到100之间、值域从0开始、最大面积为25（5 × 5）的缩放。这意味着用50（值域的一半）调用该缩放，应返回最大面积一半（12.5）的平方根：

```
var sc = d3.scaleSqrt().domain([0, 100]).range([0, 5]);
sc(50) // 返回 3.5353...，即 12.5 的平方根
```

为了创建我们的指示器半径缩放，我们创建一个 `sqrt` 缩放，使用 `nbviz_core.js` 中指定的最大和最小半径来设置其值域：

```
var radiusScale = d3.scaleSqrt()
    .range([nbviz.MIN_CENTROID_RADIUS,
            nbviz.MAX_CENTROID_RADIUS]);
```

为了获取我们缩放的定义域，我们使用这个 `mapData` 来获取每个国家的最大获奖者数量，并将该值作为定义域的上限，下限为0：

```
var maxWinners = d3.max(mapData.map(d => d.number))
// 数值-指示器缩放的定义域
radiusScale.domain([0, maxWinners]);
```

为了将我们的国家形状添加到现有地图中，我们先将 `mapData` 绑定到 `countries` 组上具有 `country` 类的选择集上，并实现一个更新模式（参见第421页“用数据更新DOM”）来首先添加地图数据所需的所有国家形状。我们不是移除未绑定的国家路径，而是使用CSS opacity属性使绑定的国家可见，未绑定的国家不可见。使用两秒的过渡来让这些国家适当地淡入淡出。示例19-6展示了这个更新模式。

#### 示例19-6. 更新国家形状

```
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

-   1. 使用GeoJSON数据和我们的路径对象创建国家地图形状。
-   2. UI占位符，在鼠标悬停时将SVG路径的类设置为 *active*。注意，这里我们使用 `function` 关键字而不是通常的箭头函数简写（=>）。这是因为我们希望使用D3通过 `this` 关键字访问鼠标进入的DOM元素（地图区域），而箭头函数中无法使用 `this`。
-   3. 一个自定义的退出函数，在2000（TRANS_DURATION）毫秒内将国家形状淡出（设置opacity为0）。
-   4. 任何新的国家在2000（TRANS_DURATION）毫秒内淡入（opacity为1）。

注意，我们为新进入的国家添加了CSS `country` 类，将其颜色设置为浅绿色。除此之外，鼠标事件用于在光标悬停时将国家类设置为 `active`，用较深的绿色高亮显示它。以下是CSS类：

```
svg.append("path").datum(graticule)
    .attr("class", "graticule")
    .attr("d", path);
// 用于质心指示器的半径缩放
var radiusScale = d3.scaleSqrt()
    .range([nbviz.MIN_CENTROID_RADIUS, nbviz.MAX_CENTROID_RADIUS]);
// 用于将国家名称映射到GeoJSON对象的对象
var cnameToCountry = {};
// 使用下载的地图数据进行初始地图创建
export let initMap = function(world, names) { ①
    // 从TopoJSON中提取我们需要的特征
    var land = topojson.feature(world, world.objects.land),
        countries = topojson.feature(world, world.objects.countries)
            .features,
        borders = topojson.mesh(world, world.objects.countries,
            function(a, b) { return a !== b; });
    // 创建将国家名称映射到GeoJSON形状的对象
    var idToCountry = {};
    countries.forEach(function(c) {
        idToCountry[c.id] = c;
    });

    names.forEach(function(n) {
        cnameToCountry[n.name] = idToCountry[n.id]; ②
    });
    // 主世界地图
    svg.insert("path", ".graticule") ③
        .datum(land) ④
        .attr("class", "land")
        .attr("d", path)
    ;
    // 国家路径
    svg.insert("g", ".graticule")
        .attr("class", 'countries');
    // 国家值指示器
    svg.insert("g")
        .attr("class", "centroids");
    // 边界线
    svg.insert("path", ".graticule")
        .datum(borders)
        .attr("class", "boundary")
        .attr("d", path);
};
```

① 包含国家特征的 `world` TopoJSON对象，以及一个将国家名称连接到国家特征ID的 `names` 数组（例如，{id:36, name: 'Australia'}）。

② 给定国家名称键，返回其相应GeoJSON几何体的对象。

注意，我们在此路径之前插入了经纬网格，使网格保持在顶层。

使用 `datum` 将整个陆地对象分配给我们的路径。

![](img/7a5d604429eaae7a8d5d0e870901869a_501_0.png)

图19-4. 基本地图

地图形状就位后，我们可以使用一些CSS来设置[图19-4](#figure-19-4)的样式，为海洋添加浅蓝色，为陆地添加浅灰色。经纬网格是半透明的深灰色，国家边界是白色的：

```
/* 诺贝尔地图样式 */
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

SVG地图组装好后，让我们看看如何使用获奖者数据集来绘制诺贝尔奖获奖国家以及表示获奖次数的红色指示器。



## 添加数值指标

为了添加圆形数值指标，我们需要一个与创建国家SVG路径所用的更新模式相呼应的更新模式。我们需要将指标绑定到`mapData`数据集，并相应地添加、更新和移除指标圆圈。与国家形状一样，我们将调整指标的透明度，以便将其从地图上添加或移除。

指标需要放置在其对应国家的中心。D3的路径生成器提供了许多用于处理GeoJSON几何图形的实用方法。其中之一是`centroid`，它用于计算指定要素的投影质心：

```javascript
// 给定国家的GeoJSON（country.geo）
// 计算中心的x, y坐标
var center = path.centroid(country.geo);
// center = [x, y]
```

虽然`path.centroid`通常表现得相当不错，并且对于标记形状、边界等非常有用，但它可能会产生奇怪的结果，尤其是在处理高度凹陷的几何图形时。幸运的是，我们在“获取诺贝尔数据可视化国家数据”（第128页）中存储的世界国家数据包含了所有诺贝尔奖国家的中心坐标。

我们将首先编写一个小方法，以便根据`mapData`对象检索这些坐标：

```javascript
var getCentroid = function(d) {
    var latlng = nbviz.data.countryData[d.name].latlng; // 1
    return projection([latlng[1], latlng[0]]); // 2
};
```

- 1. 通过名称获取我们国家中心的经纬度，使用存储的世界国家数据。
- 2. 使用我们的等距矩形投影将这些坐标转换为SVG坐标。

如示例19-7所示，我们将`mapData`绑定到`centroids`组中所有类为`centroid`的元素选择上，该组是在示例19-5中添加的。数据通过`name`键进行绑定。

### 示例19-7。为诺贝尔奖国家质心添加获奖数量指标

```javascript
let updateMap = function(countryData) {
//...
  // 使用名称键绑定地图数据
  let centroids = svg
    .select('.centroids').selectAll('.centroid')
    .data(mapData, d => d.name) // 1
  // 将数据连接到圆形指标
  centroids
    .join(
      (enter) => {
        return enter
          .append("circle")
          .attr("class", "centroid")
          .attr("name", (d) => d.name)
          .attr("cx", (d) => getCentroid(d)[0]) // 2
          .attr("cy", (d) => getCentroid(d)[1])
      },
      (update) => update,
      (exit) => exit.style("opacity", 0)
    )
    .classed("active",
      (d) => d.name === nbviz.activeCountry)
    .transition()
    .duration(nbviz.TRANS_DURATION) // 3
    .style("opacity", 1)
    .attr("r", (d) => radiusScale(+d.number))
};
```

- 1. 使用`name`键将地图数据绑定到质心元素。
- 2. 使用`getCentroid`函数返回国家中心地理坐标的像素位置。
- 3. 这个2000毫秒的过渡通过增加透明度来淡入圆形标记，同时过渡到新的半径。

通过一点CSS，我们可以使指标呈现红色并略微透明，允许地图细节以及在欧洲密集区域显示其他指标。如果用户使用UI栏上的国家过滤器选中了某个国家，它将被标记为`active`并赋予金黄色调。以下是实现此效果的CSS：

```css
.centroid {
    fill: red;
    fill-opacity: 0.3;
    pointer-events: none; /* 1 */
}

.centroid.active {
    fill: goldenrod;
    fill-opacity: 0.6;
}
```

- 1 这允许鼠标事件传播到圆圈下方的国家形状，使用户仍然可以点击它们。

我们刚刚添加的活动质心指标是诺贝尔奖地图的最后一个元素。现在让我们看一下完整的图表。

## 我们完成的地图

随着国家和指标更新模式就位，我们的地图应该能够响应用户驱动的过滤，并以平滑的过渡进行显示。图19-5展示了选择经济学诺贝尔奖的结果。只有获奖国家保持高亮显示，并且数值指标调整了大小，反映了美国在该类别的主导地位。

![图19-5。(左)显示包含完整诺贝尔数据集的地图；(右)按类别筛选奖项，显示经济学获奖者（以及美国经济学家的主导地位）](img/7a5d604429eaae7a8d5d0e870901869a_507_0.png)

*图19-5。(左)显示包含完整诺贝尔数据集的地图；(右)按类别筛选奖项，显示经济学获奖者（以及美国经济学家的主导地位）*

目前的地图并非交互式的，但当用户将鼠标悬停在某个国家上时，它会通过调用`mouseenter`和`mouseout`回调函数并添加或移除`active`类来显示效果。这些回调函数可以轻松地用于为地图添加更多功能，例如工具提示或将国家用作可点击的数据过滤器。现在让我们用它们来构建一个简单的工具提示，以显示鼠标悬停的国家和一些简单的奖项信息。

### 构建一个简单的工具提示

工具提示和其他交互式组件是数据可视化领域常见的需求，尽管它们可能变得相当复杂，特别是当它们本身具有交互性时（例如，鼠标悬停时出现的菜单），但也有一些非常有用的简单方法。在本节中，我将展示如何构建一个简单但相当有效的工具提示。图19-6展示了我们要构建的目标效果。

![图19-6。我们诺贝尔奖地图的简单工具提示](img/7a5d604429eaae7a8d5d0e870901869a_508_0.png)

*图19-6。我们诺贝尔奖地图的简单工具提示*

让我们回顾一下我们当前的国家更新，在数据连接期间添加了`mouseenter`和`mouseout`事件处理器：

```javascript
// 进入并追加任何新国家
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

- 1. 创建一个HTML工具提示框，其中包含我们想要显示信息的占位符——在这种情况下，是国家名称和所选奖项类别的获奖次数。
- 2. 当用户将鼠标移入一个国家时，在鼠标上方显示此HTML框，并在鼠标移出时隐藏它。
- 3. 在显示时，使用绑定到鼠标下方国家的数据更新该框。

我们通过向诺贝尔可视化地图部分添加一个内容块来创建工具提示的HTML，该内容块的ID为`map-tooltip`，包含一个标题的`<h2>`头和一个工具提示文本的`<p>`标签：

```html
<!-- index.html -->
<!-- ... -->
<div id="nobel-map">
    <div id="map-tooltip">
        <h2></h2>
        <p></p>
    </div>
<!-- ... -->
```

我们还需要一些CSS来设置工具提示的外观和感觉，将其添加到我们的`style.css`文件中：

```css
/* css/style.css */
/* 地图工具提示 */
#map-tooltip {
    position: absolute;
    pointer-events: none; /* 1 */
    color: #eee;
    font-size: 12px;
    opacity: 0.7; /* 略微透明 */
    background: #222;
    border: 2px solid #555;
    border-color: goldenrod;
    padding: 10px;
    left: -999px; /* 2 */
}

#map-tooltip h2 {
    text-align: center;
    padding: 0px;
    margin: 0px;
}
```

- 1 将`pointer-events`设置为`none`实际上允许你点击工具提示下方的内容。
- 2 初始时，工具提示隐藏在浏览器窗口（虚拟）左侧很远的地方，使用了一个很大的负x索引。

有了我们的工具提示HTML就位，并且元素隐藏在浏览器窗口左侧（left为-9999像素），我们只需要扩展我们的`mouseIn`和`mouseout`回调函数来显示或隐藏工具提示。`mouseIn`函数在用户将鼠标移入一个国家时被调用，它完成了大部分工作：

```javascript
// ...
countries.join(
    (enter) => {
        .append('path')
```

.attr('class', 'country')
    .on('mouseenter', function(event) {

        var country = d3.select(this);
        // 如果国家不可见，则不执行任何操作
        if(!country.classed('visible')){ return; }

        // 获取国家数据对象
        var cData = country.datum();
        // 如果只有一个奖项，则使用单数形式 'prize'
        var prize_string = (cData.number === 1)?
            ' prize in ': ' prizes in ';
        // 设置工具提示的标题和文本
        tooltip.select('h2').text(cData.name);
        tooltip.select('p').text(cData.number
            + prize_string + nbviz.activeCategory);
        // 根据选定的奖项类别设置边框颜色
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

D3 的 pointer 方法从事件对象（此处是相对于父地图组）返回鼠标坐标（以像素为单位），我们可以用它来定位工具提示。

我们获取工具提示框的计算宽度和高度，该框已调整以容纳我们的国家标题和奖项字符串。

我们使用鼠标坐标以及工具提示框的宽度和高度来定位该框，使其水平居中并大致位于鼠标光标上方（宽度和高度不包括工具提示 `<div>` 周围的 10 像素内边距）。

❹ 当鼠标离开一个国家时，我们通过将其放置到地图最左侧来隐藏工具提示。

编写好 `mouseenter` 回调函数后，我们现在只需要一个 `mouseout`，通过将工具提示放置到浏览器窗口最左侧来隐藏它：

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

❶ 当鼠标离开国家时，我们将工具提示移到最左侧，超出浏览器视口，并从国家移除 'active' 类，使其恢复为默认的国家颜色。

通过 `mouseenter` 和 `mouseout` 函数协同工作，你应该会看到工具提示在需要的地方出现和消失，如图 19-6 所示。

### 更新地图

当导入地图模块时，它会将一个回调函数追加到核心模块的回调数组中。当数据因用户交互而更新时，此回调函数会被调用，并使用新的国家数据更新条形图：

```
nbviz.callbacks.push(() => {
  let data = nbviz.getCountryData()
  updateMap(data)
})
```

❶ 这个匿名函数在核心模块中数据更新时被调用。

现在我们已经构建了诺贝尔数据可视化的地图组件，让我们在继续展示用户输入如何驱动可视化之前，先总结一下我们所学的内容。

## 总结

D3 地图制作是一个丰富的领域，包含多种投影方式和许多用于操作几何图形的实用方法。但构建地图遵循相当标准的流程，如本章所示：你首先选择你的投影——例如，墨卡托投影，或者通常用于绘制美国地图的 [Albers 等积圆锥投影](Albers%20conic%20projection)。然后，你使用此投影创建一个 D3 路径生成器，它将 GeoJSON 特征转换为 SVG 路径，从而创建你看到的地图。GeoJSON 通常是从更高效的 TopoJSON 数据中提取的。

本章还展示了使用 D3 交互式地高亮地图以及处理鼠标移动是多么容易。综合来看，这套基本技能应该能让你开始构建自己的地图可视化。

既然我们已经构建了所有基于 SVG 的图形元素，让我们看看 D3 与传统 HTML 元素配合得有多好，方法是构建我们的获奖者列表和个人简介框。

# 第 20 章

## 可视化个人获奖者

我们希望我们的诺贝尔奖可视化（Nobel-viz）包含一个当前选定获奖者的列表和一个简介框（aka bio-box），用于显示个人获奖者的详细信息（见图 20-1）。通过点击列表中的获奖者，用户可以在简介框中看到他或她的详细信息。在本章中，我们将看到如何构建列表和简介框，当用户选择新数据（使用菜单栏过滤器）时如何重新填充列表，以及如何使列表可点击。

![](img/7a5d604429eaae7a8d5d0e870901869a_514_0.png)

图 20-1. 本章的目标元素

正如本章将演示的，D3 不仅仅是用于构建 SVG 可视化。你可以将数据绑定到任何 DOM 元素，并用它来更改其属性和属性，或其事件处理回调函数。D3 的数据连接和事件处理（通过 on 方法实现）与常见的用户界面配合得非常好，例如本章的可点击列表和选择框。¹

让我们首先处理获奖者列表以及如何使用当前选定获奖者的数据集来构建它。

### 构建列表

我们使用一个包含年份、类别和名称列的 HTML 表格来构建获奖者列表（见图 20-1）。此列表的基本框架在 Nobel-viz 的 *index.html* 文件中提供：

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
#nobel-list { overflow: scroll; overflow-x: hidden; } ❶

#nobel-list table{ font-size: 10px; }
#nobel-list table th#year { width: 30px }
#nobel-list table th#category { width: 120px }
#nobel-list table th#name { width: 120px }
```

¹ 我们将在第 21 章介绍选择框（作为数据过滤器）。

```
#nobel-list h2 { font-size: 14px; margin: 4px;
text-align: center }
```

**❶** overflow: scroll 裁剪列表内容（将其保持在我们的 nobel-list 容器内）并添加滚动条，以便我们可以访问所有获奖者。overflow-x: hidden 抑制添加水平滚动条。

为了创建列表，我们将在初始化应用程序时，以及随后当用户应用数据过滤器且获奖者列表发生变化时（参见第 393 页的“基本数据流”），由我们中心的 onData Change 调用一个 updateList 方法，为当前数据集中的每个获奖者向表格的 `<tbody>` 元素添加 `<tr>` 行元素（包含每列一个 `<td>` 数据标签），生成类似这样的内容：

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

为了创建这些行，当应用程序初始化时，以及随后当用户应用数据过滤器且获奖者列表发生变化时（参见第 393 页的“基本数据流”），中心的 onData Change 将调用一个 updateList 方法。updateList 接收到的数据将具有以下结构：

```
// data =
[{
    name: "C\u00e9sar Milstein",
    category: "Physiology or Medicine",
    gender: "male",
    country: "Argentina",
    year: 1984,
    _id: "5693be6c26a7113f2cc0b3f4"
},
    ...
]
```

示例 20-1 展示了 updateList 方法。接收到的数据首先按年份排序，然后在移除任何现有行之后，用于构建表格行。

#### 示例 20-1. 构建选定获奖者列表

```
let updateList = function (data) {
    let tableBody, rows, cells
    // 按年份对获奖者数据进行排序
    data = data.sort(function (a, b) {
        return +b.year - +a.year
    })
```



// 从 index.html 中选择 table-body
tableBody = d3.select('#nobel-list tbody')
// 创建与获奖者数据绑定的占位行
rows = tableBody.selectAll('tr').data(data)

rows.join(
    (enter) => {
        // 创建任何需要的新行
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
// 追加数据单元格，然后设置其文本
cells.join('td').text(d => d)
// 如果有数据，则显示一位随机获奖者
if (data.length) {
    displayWinner(data[Math.floor(Math.random() * data.length)])
}
```

1. 一个现在熟悉的连接模式，使用绑定的获奖者数据来创建和更新列表项。
2. 当用户点击一行时，这个点击处理函数会将绑定到该行的获奖者数据传递给一个 `displayWinner` 方法，该方法将相应地更新简介框。
3. 这个自定义的退出函数在过渡期间（两秒）淡出任何多余的行，在移除它们之前将其不透明度降低为零。
4. 首先，我们使用获奖者的数据创建一个包含年份、类别和名称的数据数组，这将用于创建该行的 `<td>` 数据单元格……然后我们将此数组连接到行的数据单元格 (`td`) 并用它设置其文本。
5. 每次数据更改时，我们都会从新数据集中随机选择一位获奖者，并在简介框中显示他或她。

当用户将光标悬停在获奖者表格中的某一行上时，我们希望高亮显示该行，并且将指针样式更改为手型光标以指示该行是可点击的。这两个细节都通过以下添加到我们的 *style.css* 文件中的 CSS 进行了修复：

```
#nobel-list tr:hover{
    cursor: pointer;
    background: lightblue;
}
```

我们的 `updateList` 方法调用一个 `displayWinner` 方法，当点击一行或数据更改时（随机选择）来构建获奖者的简介框。现在让我们看看简介框是如何构建的。

### 构建简介框

简介框使用一个获奖者对象来填写一个小小传记的细节。简介框的 HTML 骨架在 *index.html* 文件中提供，包含用于传记元素的内容块和一个提供获奖者维基百科链接的“阅读更多”页脚：

```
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
            <a href='#'>Read more at Wikipedia</a>
        </div>
    </div>
…
</body>
```

*style.css* 中的一些 CSS 设置了列表和简介框元素的位置，调整了它们内容块的大小，并提供了边框和字体细节：

```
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

有了内容块，我们需要向数据 API 发出回调以获取填充它们所需的数据。示例 20-2 展示了用于构建该框的 `displayWinner` 方法。

#### 示例 20-2. 更新选定获奖者的简介框

```
let displayWinner = function (wData) {
    // 存储获奖者的简介框元素
    let nw = d3.select('#nobel-winner')

    nw.select('#winner-title').text(wData.name)
    nw.style('border-color', nbviz.categoryFill(wData.category)) ❶

    nw.selectAll('.property span').text(function (d) { ❷
        var property = d3.select(this).attr('name')
        return wData[property]
    })

    nw.select('#biobox').html(wData.mini_bio)
    // 如果可用则添加图片，否则移除旧的
    if (wData.bio_image) { ❸
        nw.select('#picbox img')
            .attr('src', 'static/images/winners/' + wData.bio_image)
            .style('display', 'inline')
    } else {
        nw.select('#picbox img').style('display', 'none')
    }

    nw.select('#readmore a').attr( ❹
        'href',
        'http://en.wikipedia.org/wiki/' + wData.name
    )
}
```

❶ 我们的 `nobel-winner` 元素有一个上边框 (CSS: `border-top: 4px solid`)，我们将根据获奖者的类别为其着色，使用在 `nbviz_core.js` 中定义的 `categoryFill` 方法。

❷ 我们选择所有带有 `property` 类的 `div` 的 `<span>` 标签。这些标签的形式是 `<span name=category></span>`。我们使用 `span` 的 `name` 属性从诺贝尔获奖者数据中检索正确的属性，并用它设置标签的文本。

❸ 这里，如果获奖者有图片，我们将在其图像上设置 `src`（源）属性。如果没有图片可用，我们使用图像标签的 `display` 属性将其隐藏（设置为 `none`），如果有则显示它（默认值 `inline`）。

❹ 我们的获奖者姓名是从维基百科抓取的，可用于检索其维基百科页面。

## 更新获奖者列表

当导入详细信息（获奖者列表和简介）模块时，它会向核心模块中的回调数组附加一个回调函数。当数据因用户交互而更新时，将调用此回调函数，并使用 Crossfilter 的国家维度用新的国家数据更新列表：

```
nbviz.callbacks.push(() => {
    let data = nbviz.countryDim.top(Infinity)
    updateList(data)
})
```

① 当数据更新时，这个匿名函数在核心模块中被调用。

既然我们已经了解了如何通过允许用户显示获奖者的传记为我们的 Nobel-viz 增添一点个性，让我们在继续查看菜单栏如何构建之前，总结一下本章。

## 总结

在本章中，我们看到了 D3 如何用于构建传统的 HTML 结构，而不仅仅是 SVG 图形。D3 在构建列表、表格等方面，与显示圆形或改变线条旋转一样得心应手。只要有需要网页元素反映的变化数据，D3 很可能优雅高效地解决这个问题。

涵盖了我们的获奖者列表和简介框之后，我们已经了解了 Nobel-viz 中所有视觉元素是如何构建的。剩下要做的就是看看可视化菜单栏是如何构建的，以及它使数据集和奖项衡量标准产生的变化如何被这些视觉元素所反映。

## 第 21 章

## 菜单栏

前面的章节展示了如何构建我们交互式诺贝尔奖可视化的视觉组件：按年份显示所有诺贝尔奖得主的时间图表、显示地理分布的地图、显示当前选定获奖者的列表，以及比较按国家计算的绝对和人均获奖次数的条形图。在本章中，我们将看到用户如何通过使用选择器和按钮（见图 21-1）与可视化交互，以创建一个过滤后的数据集，然后该数据集由视觉组件反映。例如，在类别选择框中选择“物理学”将过滤显示诺贝尔奖可视化（Nobel-viz）元素中仅有的物理学奖得主。我们菜单栏中的过滤器是累积的，因此我们可以，例如，只选择那些来自法国的女性化学家获得诺贝尔奖。¹

![](img/7a5d604429eaae7a8d5d0e870901869a_522_0.png)

*图 21-1. 本章目标菜单栏*

在接下来的章节中，我将向您展示如何使用 D3 构建菜单栏，以及如何使用 JavaScript 回调来响应用户驱动的更改。

¹ 值得注意的是，玛丽·居里和她的女儿伊雷娜·约里奥-居里拥有这一殊荣。



### 使用 D3 创建 HTML 元素

许多人认为 D3 是一个专门用于创建由线条和圆圈等图形原语组成的 SVG 可视化的工具。尽管 D3 非常擅长此任务（目前最佳），但它同样能胜任创建常规的 HTML 元素，如表格或选择框。对于复杂的数据驱动型 HTML 组件，如分层菜单，D3 的嵌套数据连接是创建 DOM 元素以及处理用户选择的回调函数的理想方式。

我们在第 20 章中看到，从选定的数据集中创建表行或用获奖者数据填充传记框的细节是多么容易。在本章中，我们将展示如何基于变化的数据集用选项填充选择器，以及如何将回调函数附加到用户界面元素（如选择器和单选按钮）。

![](img/7a5d604429eaae7a8d5d0e870901869a_523_0.png)

如果你有稳定的 HTML 元素（例如，一个选项不依赖于变化数据的下拉选择框），最好将它们直接用 HTML 编写，然后使用 D3 来附加任何处理用户输入所需的回调函数。与 CSS 样式一样，你应该尽可能多地使用原生 HTML。这能使代码库更整洁，也更容易被其他开发者和非开发者理解。在本章中，我稍微突破了这个规则来演示 HTML 元素的创建，但这基本上始终是最佳实践。

### 构建菜单栏

正如第 384 页“HTML 骨架”中所讨论的，我们的诺贝尔奖可视化构建在 HTML `<div>` 占位符之上，并用 JavaScript 和 D3 来充实内容。如示例 21-1 所示，我们的菜单栏构建在 `nobel-menu` `<div>` 上，位于主图表容器上方，由三个选择器过滤器（按获奖者的类别、性别和国家）以及两个单选按钮组成，用于选择国家获奖指标（绝对数量或人均数量）。

#### 示例 21-1. 菜单栏的 HTML 骨架

```
<!-- . . . -->
<body>
<!-- . . . -->
  <!-- THE PLACEHOLDERS FOR OUR VISUAL COMPONENTS  -->
    <div id="nbviz">
      <!-- BEGIN MENU BAR -->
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
      <!-- END MENU BAR -->
      <div id='chart-holder'>
      <!-- ... -->
</body>
```

现在我们将依次添加用户界面元素，首先是选择器过滤器。

## 构建类别选择器

为了构建类别选择器，我们需要一个选项字符串列表。让我们使用在 `nbviz_core.js` 中定义的 `CATEGORIES` 列表来创建这个列表：

```
import nbviz from './nbviz_core.mjs'

let catList = [nbviz.ALL_CATS].concat(nbviz.CATEGORIES) ❶
```

❶ 通过连接列表 `['All Categories']` 和列表 `['Chemistry', 'Economics', ...]`，创建类别选择器的列表 `['All Categories', 'Chemistry', 'Economics', ...]`。

现在我们将使用这个类别列表来生成 `option` 标签。首先，我们将使用 D3 来选中 `#cat-select select` 标签：

```
//...
let catSelect = d3.select('#cat-select select');
```

有了 `catSelect`，让我们使用标准的 D3 数据连接，将我们的 `catList` 类别列表转换为 HTML `option` 标签：

```
catSelect.selectAll('option')
  .data(catList)
  .join('option') ①
  .attr('value', d => d) ②
  .html(d => d);
```

① 数据绑定后，为 `catList` 的每个成员追加一个 `option`。

② 我们将 `option` 的 `value` 属性和文本内容设置为一个类别（例如，`<option value="Peace">Peace</option>`）。

上述 `append` 操作的结果是以下 `cat-select` DOM 元素：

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

既然我们有了选择器，就可以使用 D3 的 `on` 方法来附加一个事件处理回调函数，该函数在选择器发生变化时触发：

```
catSelect.on('change', function(d) {
  let category = d3.select(this).property('value'); ①
  nbviz.filterByCategory(category); ②
  nbviz.onDataChange(); ③
});
```

① `this` 是 `select` 标签，其 `value` 属性是选中的类别 `option`。

② 我们调用在 `nbviz_core.js` 中定义的 `filterByCategory` 方法，来过滤数据集中所选类别的奖项。

③ `onDataChange` 触发可视化组件的更新方法，这些方法将改变以反映我们新过滤后的数据集。

图 21-2 是我们选择器回调的示意图。选择物理学会调用附加到我们选择器 `change` 事件上的匿名回调函数。此函数会启动诺贝尔奖可视化元素的更新。

![](img/7a5d604429eaae7a8d5d0e870901869a_526_0.png)

在类别选择器的回调中，我们首先调用 `filterByCategory` 方法[^2] 以仅选择物理学家获奖者，然后调用 `onDataChange` 方法来触发所有可视化组件的更新。在适用的地方，这些组件将反映变化后的数据。例如，地图上的分布圆形指示器将调整大小，对于没有诺贝尔物理学奖获得者的国家，指示器将会消失。

[^2]: 在 `nbviz_core.js` 脚本中定义。

### 添加性别选择器

我们已经在 `index.html` 中菜单栏的描述部分为性别选择器及其选项添加了 HTML：

```
<!-- ... -->
<div id="gender-select">
    Gender
    <select>
        <option value="All">All</option>
        <option value="female">Female</option>
        <option value="male">Male</option>
    </select>
</div>
<!-- ... -->
```

我们现在需要做的就是选择性别选择标签，并添加一个回调函数来处理用户选择。我们可以轻松地使用 D3 的 `on` 方法来实现这一点：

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

❶ 不带参数调用性别维度的 `filter` 方法会重置它，允许选择所有性别。

首先，我们选择选择器的选项值。然后，我们使用这个值来过滤当前数据集。最后，我们调用 `onDataChange` 来触发由新数据集引起的诺贝尔奖可视化组件的任何变化。

为了放置性别选择标签，我们使用了一点 CSS，给它一个 20 像素的左外边距：

```
#gender-select{margin-left:20px;}
```

### 添加国家选择器

添加国家选择器比添加类别和性别选择器稍微复杂一些。诺贝尔奖的国家分布有一个长尾（见图 17-1），许多国家只获得过一次或两次奖项。我们可以将所有这些国家都包含在我们的选择器中，但这会使它变得相当长且笨重。一个更好的方法是为获得一次和两次奖项的国家添加分组，使选择器选项的数量保持可控，并为图表添加一点叙事性，即小型获奖者的分布随时间的变化，这或许可以说明诺贝尔奖奖项分配趋势的变化。³

为了添加我们的一次和两次获奖国家分组，我们将需要交叉过滤的国家维度来获取按国家分组的大小。这意味着我们需要在诺贝尔奖数据集加载完成后创建国家选择器。为此，我们将其放在一个 `nbviz.initUI` 方法中，该方法在我们的主脚本 `nbviz_main.js` 中交叉过滤维度创建之后被调用（参见第 400 页的“使用 Crossfilter 过滤数据”）。

以下代码创建了一个选择列表。拥有三个或更多获奖者的国家将在“所有获奖者”选项下方获得自己的选择位置。获得一次和两次奖项的国家将被添加到各自的列表中，如果

> ³ 它确实表明，在单一获奖者中，诺贝尔和平奖占主导地位，其次是文学奖。



用户从选择器的选项中选择“单一获胜国家”或“双重获胜国家”。

```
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

一个按组大小（值）排序的组数组，形式为 ({key:"United States", value:336}, ...)，其中值表示来自该国家的获胜者数量。

一个包含列表的对象，用于存储单一和双重获胜者。

拥有超过两名获胜者的国家在 selectData 列表中拥有独立的选项。

根据组大小（值）为 1 或 2，将单一和双重获胜国家分别添加到各自的列表中。

现在我们有了包含相应 `fewWinners` 数组的 `selectData` 列表，可以使用它来创建国家选择器的选项。我们首先使用 D3 获取国家选择器的 select 标签，然后使用标准数据绑定向其添加选项：

```
let countrySelect = d3.select('#country-select select');
countrySelect
    .selectAll("option")
    .data(selectData)
    .join("option")
    .attr("value", (d) => d)
    .html((d) => d);
```

添加 selectData 选项后，选择器如图 21-3 所示。

![](img/7a5d604429eaae7a8d5d0e870901869a_529_0.png)

## 图 21-3. 按国家选择奖项的选择器

现在我们只需要一个回调函数，该函数在选择选项时触发，用于按国家筛选我们的主要数据集。以下代码展示了实现方法。首先，我们获取 select 的 value 属性（1），该属性是一个国家或 ALL_WINNERS、DOUBLE_WINNERS 或 SINGLE_WINNERS 之一。然后，我们构建一个国家列表，传递给我们的国家过滤方法 `nbviz.filterByCountries`（在 nbviz_core.js 中定义）：

```
countrySelect.on('change', function(d) {

    let countries;
    let country = d3.select(this).property('value');

    if(country === ALL_WINNERS){ ①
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

    nbviz.filterByCountries(countries); // 2
    nbviz.onDataChange(); // 3
});
```

1.  这些条件语句根据国家字符串创建一个 countries 数组。该数组为空、包含单个值，或是 fewWinners 数组之一。
2.  调用 filterByCountries，使用国家数组筛选我们的主要诺贝尔获奖者数据集。
3.  触发所有诺贝尔可视化元素的更新。

Example 21-2 中显示了 filterByCountries 函数。一个空的 countryNames 参数会重置过滤器；否则，我们会为 countryNames 列表中的所有国家过滤国家维度 countryDim ①。

### 示例 21-2. 按国家过滤函数

```
nbviz.filterByCountries = function(countryNames) {

    if(!countryNames.length){ // 1
        nbviz.countryDim.filter();
    }
    else{
        nbviz.countryDim.filter(function(name) { // 2
            return countryNames.indexOf(name) > -1;
        });
    }

    if(countryNames.length === 1){ // 3
        nbviz.activeCountry = countryNames[0];
    }
    else{
        nbviz.activeCountry = null;
    }
};
```

1.  如果 countryNames 数组为空（用户选择了“所有国家”），则重置过滤器。
2.  这里，我们在 crossfilter 的国家维度上创建一个过滤函数，如果一个国家在 countryNames 列表中（包含单个国家或所有单一/双重获胜者），则返回 true。
3.  记录任何单一选中的国家，以便——例如——在地图和条形图中突出显示它。

现在我们已经为类别、性别和国家维度构建了过滤选择器，我们需要做的就是添加回调函数来处理获奖指标单选按钮的变化。

### 连接指标单选按钮

指标单选按钮已在 HTML 中构建，包含一个带有 radio 输入的表单：

```
<div id='metric-radio'>
    Number of Winners:&nbsp; ❶
    <form>
        <label>absolute
            <input
                type="radio" name="mode" value="0" checked> ❷
        </label>
        <label>per-capita
            <input type="radio" name="mode" value="1">
        </label>
    </form>
</div>
```

❶ &nbsp; 用于在表单和其标签之间创建一个不间断空格。

❷ 共享相同 name（本例中为 mode）的 radio 类型输入会被分组在一起，激活一个会停用所有其他输入。它们通过 value（本例中为 0 和 1）来区分。这里我们使用 checked 属性来初始激活值 0。

有了单选按钮表单，我们只需选择其所有输入并添加一个回调函数来处理任何触发 change 的按钮点击：

```
d3.selectAll('#metric-radio input').on('change', function() {
    var val = d3.select(this).property('value');
    nbviz.valuePerCapita = parseInt(val); ❶
    nbviz.onDataChange();
});
```

❶ 在调用 onDataChange 并触发可视化元素重绘之前，更新 valuePerCapita 的值。

我们使用 valuePerCapita 整数来存储按钮的当前状态。当用户选择一个单选框时，该值会改变，并通过 onDataChange 触发使用新指标的重绘。

我们现在拥有了诺贝尔可视化项目的菜单栏元素，允许用户细化显示的数据集，并深入探索他们最感兴趣的子集。

## 总结

在本章中，我们了解了如何为诺贝尔奖可视化添加选择器和单选按钮元素。还有其他许多用户界面 HTML 标签，例如按钮组、复选框组、时间选择器和普通按钮。⁴ 但实现这些控制器涉及与本章所示相同的模式。一个数据列表用于追加和插入 DOM 元素，在适当位置设置属性，并将回调函数绑定到任何 change 事件。这是一个非常强大的方法，与 D3（和 JS）的惯用法（如方法链和匿名函数）配合得非常好。它很快就会成为你 D3 工作流中非常自然的一部分。

# 第 22 章

## 结论

尽管本书有一个指导性的叙述——将一些基本的 Wikipedia HTML 页面转化为现代、交互式的 JavaScript Web 可视化——但它旨在根据需要随时查阅。不同部分是自包含的，允许数据集以其不同阶段的形式存在，并且可以独立使用。在讨论一些未来可视化工作的想法之前，让我们先简要回顾一下涵盖的内容。

### 回顾

本书分为五个部分。第一部分介绍了基本的 Python 和 JavaScript 数据可视化工具包，而接下来的四部分展示了如何检索原始数据、清洗数据、探索数据，最终将其转化为现代 Web 可视化。这个提炼和转化过程以一个数据可视化挑战为核心：获取一个相当基础的 Wikipedia 诺贝尔奖列表，并将其中包含的数据集转化为更具吸引力和信息量的内容。现在让我们总结各部分的关键要点。

## 第一部分：基础工具包

我们的基础工具包包括：

- Python 和 JavaScript 之间的语言学习桥梁。这旨在平滑两种语言之间的过渡，突出它们的许多相似之处，并为现代数据可视化的双语过程奠定基础。Python 和 JavaScript 的共同点甚至更多，使得它们之间的切换压力更小。
- 能够轻松读写关键数据格式（例如 JSON 和 CSV）和数据库（SQL 和 NoSQL）是 Python 的一大优势。

**优势。** 我们看到了在 Python 中传递数据是多么容易，可以在转换格式的同时更换数据库。这种数据的流畅流动是任何数据可视化工具链的主要润滑剂。

我们涵盖了开始制作现代、交互式、基于浏览器的数据可视化所需的基本 **web 开发** 技能。通过专注于单页应用程序的概念，而不是构建整个网站，我们最大限度地减少了传统的 web 开发，并将重点放在用 JavaScript 编程你的视觉创作上。对 **可缩放矢量图形** 的介绍，为在第五部分创建我们的诺贝尔奖可视化奠定了基础。

## 第二部分：获取你的数据

在本书的这一部分，我们研究了如何在假设没有提供干净、整洁的数据文件给数据可视化师的情况下，使用 Python 从网络获取数据：

- 如果你运气好，一个干净的文件会以易于使用的数据格式存在于一个开放的 URL，只需一个简单的 HTTP 请求即可获取。或者，你的数据集可能有一个专用的 web API，运气好的话还是一个 **RESTful** API。例如，我们研究了如何使用 Twitter API。我们还看到了如何使用 Google 电子表格，这是数据可视化中广泛使用的数据共享资源。

- 当感兴趣的数据以人类可读的形式存在于网络上时，事情就变得复杂了，通常在 HTML 表格、列表或分层内容块中。在这种情况下，你不得不求助于 ***抓取***，获取原始 HTML 内容，然后使用解析器使其嵌入的内容可用。我们看到了如何使用 Python 的轻量级 Beautiful Soup 抓取库以及功能更强大、更重量级的 Scrapy，后者是 Python 抓取领域的最大明星。

## 第三部分：使用 pandas 清理和探索数据

在这一部分，我们将 Python 强大的程序化电子表格 pandas 这一强大工具应用于清理和探索数据集的问题。我们首先看到 pandas 是如何成为 Python 的 NumPy 生态系统的一部分的，它利用了非常快速、强大的低级数组处理库的力量，同时使它们易于访问。重点是使用 pandas 来清理和探索我们的诺贝尔奖数据集：

- 大多数数据，即使是来自官方 web API 的数据，都是“脏”的。使其干净和可用将占用你作为数据可视化师的远比你预期的更多的时间。以诺贝尔数据集为例，我们逐步清理它，寻找可疑的日期、异常的数据类型、缺失的字段以及在开始探索数据并将其转换为可视化之前需要清理的所有常见污垢。

- 我们手头有了我们清理过的诺贝尔奖数据集，我们看到使用 pandas 和 Matplotlib 交互式地探索数据是多么容易，可以轻松地创建内联图表，以各种方式切片数据，通常感受一下数据，同时寻找那些你想通过可视化传达的有趣的闪光点。

## 第四部分：交付数据

在这一部分，我们看到了使用 Flask 创建一个最小的数据 API 是多么容易，可以静态和动态地将数据交付到 web 浏览器。

首先，我们看到了如何使用 Flask 提供静态文件，然后如何构建自己的基本数据 API，从本地数据库提供数据。Flask 的极简主义允许你在 Python 数据处理的结果和它们最终在浏览器上的可视化之间创建一个非常薄的数据服务层。开源软件的美妙之处在于，你通常可以找到健壮、易用的库，它们能比你自己更好地解决问题。在这一部分的第二章中，我们看到了使用顶尖的 Python 库来构建一个健壮、灵活的 RESTful API 是多么容易，可以随时在线提供你的数据。我们还介绍了使用 Heroku 轻松在线部署此数据服务器，这是 Python 开发者的最爱。

## 第五部分：使用 D3 和 Plotly 可视化你的数据

在本部分的第一章中，我们看到了如何将你 pandas 驱动的探索成果（以图表或地图的形式）放到它们应该在的网络上。Matplotlib 可以制作符合出版标准的静态图表，而 Plotly 则带来了用户控制和动态图表。我们看到了如何直接从 Jupyter notebook 中获取 Plotly 图表并将其放入网页中。

我认为可以公平地说，承担 D3 是本书中最具雄心的部分，但我决心展示如何构建一个多元件可视化，就像你最终可能受雇制作的那种。D3 的一个乐趣是网上可以轻松找到大量的例子，但其中大多数只展示了单一技术，很少有展示如何协调多个视觉元素的。在这些 D3 章节中，我们看到了如何在用户筛选诺贝尔奖数据集或更改获奖指标（绝对值或人均值）时，同步更新时间线（包含所有诺贝尔奖）、地图、条形图和列表。

掌握这些章节中演示的核心主题，应该能让你发挥想象力，并通过实践来学习。我建议选择一些你关心的数据，并围绕它设计一个 D3 创作。

### 未来进展

如前所述，目前 Python 和 JavaScript 的数据处理和可视化生态系统异常活跃，并建立在非常坚实的基础之上。

虽然在第二部分和第 9 章中学习的获取和清理数据集的工作是渐进式的，随着你工艺技能的提高，这将变得容易得多，Python 正在毫无保留地推出新的、强大的数据处理工具。在 Python wiki 上有一个相当全面的列表。这里有一些你可能想要用来创建一些可视化作品的想法。

### 可视化社交媒体网络

社交媒体的出现提供了大量有趣的数据，通常可以从网络 API 获取或易于抓取。还有一些策划好的社交媒体数据集，例如斯坦福大学的大规模网络数据集集合或 UCIrvine 数据集。这些数据集可以为网络可视化领域的冒险提供一个简单的测试环境，这是一个日益流行的领域。

最流行的两个用于网络分析的 Python 库是 graph-tool 和 NetworkX。虽然 graph-tool 优化程度更高，但 NetworkX 可能更易于使用。这两个库都以常见的 GraphML 和 GML 格式生成图形。D3 不能直接读取 GML 文件，但将其转换为它可以读取的 JSON 格式相当容易。你会在这篇博客文章中找到一个很好的例子，GitHub 上有配套代码。请注意，在 D3 版本 4 中，forceSimulation API 发生了变化。你可以在 Pluralsight 上找到关于新 API 的轻松介绍，它使用一个 forceSimulation 对象来跟踪事物。

### 机器学习可视化

目前，机器学习非常流行，Python 提供了一套出色的工具，让你可以开始使用大量的算法来分析和挖掘你的数据，从监督学习到无监督学习，从基础的回归算法（如线性或逻辑回归）到更深奥、更前沿的东西，如集成算法家族，如随机森林。请参阅这个关于不同算法类型的精彩导览。

Python 机器学习领域的佼佼者是 scikit-learn，它是 NumPy 生态系统的一部分，同样构建于 SciPy 和 Matplotlib 之上。scikit-learn 为高效的数据挖掘和数据分析提供了惊人的资源。几年前还需要几天或几周才能构建的算法，现在只需一次导入即可获得，设计精良，易于使用，并且能够用几行代码获得有用的结果。

像 scikit-learn 这样的工具使你能够发现数据中深刻的关联（如果存在的话）。R2D3 上有一个很好的演示，它既介绍了一些机器学习的概念，又展示了如何创建一个可视化来解释它们。

学习技术，并使用 D3 可视化整个过程和结果。这是一个绝佳的例子，展示了精通 D3 所带来的创意自由，以及优秀的网络数据可视化如何不断突破界限，创造出以前不可能实现的、引人入胜的新颖可视化——当然，这些现在人人都能获得。

在 IPython (Jupyter) 笔记本的 [出色合集](great collection) 中，涵盖了统计学、机器学习和数据科学领域。其中许多展示了可视化技巧，这些技巧可以被调整和扩展，用于你自己的作品。

## 结语

上一节的建议仅仅是浅尝辄止，展示了你可以用新学的 Python 和 JavaScript 数据可视化技能去做什么。希望这本书为你奠定了坚实的基础，无论你是想在这个领域中众多新开放的岗位上大展拳脚，还是仅仅为了满足个人兴趣。将 Python 强大的数据处理和通用能力，与 JavaScript（尤其是 D3）日益强大且成熟的可视化库相结合，这是我所知最丰富的可视化技术栈。这个领域的技能已经非常抢手，而且其发展速度和受关注程度正在迅速提升。希望你能像我一样，对这个令人兴奋且新兴的领域感到兴奋和满足。

## 附录 A

### D3 的 enter/exit 模式

如第 421 页“使用数据更新 DOM”所示，D3 现在有了一个更用户友好的 `join` 方法，用于取代旧的基于 `enter`、`exit` 和 `remove` 模式的数据连接实现。`join` 方法是对 D3 的一大补充，但网上仍有成千上万使用旧数据连接模式的示例。为了使用/转换这些示例，了解 D3 在连接数据时底层的工作原理会有所帮助。

为了演示 D3 的数据连接，让我们深入探究 D3 连接数据时的内部机制。我们从没有柱状条的图表开始，SVG 画布和图表组已就位：

```
...
<div id="nobel-bar">
  <svg width="600" height="400">
    <g class="chart" transform="translate(40, 20)"></g>
  </svg>
</div>
...
```

为了用 D3 连接数据，我们首先需要格式正确的数据。通常这是一个对象数组，就像我们柱状图的 `nobelData`：

```
var nobelData = [
  {key: 'United States', value: 336},
  {key: 'United Kingdom', value: 98},
  {key: 'Germany', value: 79},
  ...
]
```

D3 的数据连接分两阶段进行。首先，我们使用 `data` 方法添加要连接的数据，然后使用 `join` 方法执行连接。

要将诺贝尔数据添加到一组柱状条中，我们执行以下操作。首先，我们为柱状条选择一个容器，在本例中是 `nobel-bar` SVG 画布中类为 `chart` 的 SVG 组。然后我们定义容器，在本例中是一个类为 `bar` 的 CSS 选择器：

```
var svg = d3.select('#nobel-bar .chart');

var bars =  svg.selectAll('.bar')
             .data(nobelData);
```

现在我们遇到了 D3 `data` 方法一个稍微反直觉的方面。第一个 `select` 返回了 `nobel-bar` SVG 画布中的图表组，但第二个 `selectAll` 返回了所有类为 `bar` 的元素，而目前一个都没有。如果没有柱状条，我们到底在将数据绑定到什么？答案是，在后台，D3 正在进行记录，`data` 返回的 `bars` 对象知道哪些 DOM 元素已经绑定到了 `nobelData`，同样关键的是，哪些还没有。现在我们将看到如何利用这个事实，使用基础的 `enter` 方法。

### enter 方法

D3 的 `enter` 方法（及其孪生方法 `exit`）既是 D3 卓越能力和表现力的基础，也是许多困惑的根源。尽管如前所述，较新的 `join` 方法简化了事情，但如果你想让 D3 技能真正成长，掌握 `enter` 是值得的。我们现在来介绍它，通过一个非常简单且缓慢的演示。

我们将从一个经典的简单小演示开始，为诺贝尔奖数据的每个成员添加一个柱状条矩形。我们将使用前六个诺贝尔奖获奖国家作为绑定数据：

```
var nobelData = [
    {key: 'United States', value: 200},
    {key: 'United Kingdom', value: 80},
    {key: 'France', value: 47},
    {key: 'Switzerland', value: 23},
    {key: 'Japan', value: 21},
    {key: 'Austria', value: 12}
];
```

手头有了数据集，让我们先用 D3 抓取图表组，将其保存到 `svg` 变量中。我们将用它来选择所有类为 `bar` 的元素（目前没有）：

```
var svg = d3.select('#nobel-bar .chart');

var bars = svg.selectAll('.bar')
    .data(nobelData);
```

现在，尽管 `bars` 选择集是空的，但在后台 D3 已经记录了我们刚刚绑定到它的数据。此时，我们可以利用这个事实和 `enter` 方法，用我们的数据创建几个柱状条。对 `bars` 选择集调用 `enter` 会返回一个子选择集，包含所有未绑定到柱状条的数据（本例中是 `nobelData`）。由于原始选择集中没有柱状条（我们的图表是空的），所有数据都未绑定，所以 `enter` 返回一个 `enter` 选择集（本质上是所有未绑定数据的占位符节点），大小为六：

```
bars = bars.enter(); // 返回六个占位符节点
```

我们可以使用 `bars` 中的占位符节点来创建一些 DOM 元素——在我们的例子中，是几个柱状条。我们不会费心去把它们放正（根据惯例，y 轴从屏幕顶部向下延伸），但我们会使用数据值和索引来设置柱状条的位置和高度：

```
bars.append('rect')
    .classed('bar', true)
    .attr('width', 10)
    .attr('height', function(d){return d.value;})
    .attr('x', function(d, i) { return i * 12; });
```

> 如果你向 D3 的 setter 方法（`attr`、`style` 等）提供回调函数，那么提供的第一个和第二个参数分别是单个数据对象的值（例如，`d == {key: 'United States', value: 200}`）及其索引（`i`）。

使用回调函数设置柱状条的高度和 x 位置（允许 2 像素的间距），并对我们的六个节点选择集调用 `append`，就生成了图 A-1。

![](img/7a5d604429eaae7a8d5d0e870901869a_542_0.png)

我通常鼓励你使用 Chrome（或等效浏览器）的“元素”选项卡来检查 D3 生成的 HTML。使用“元素”选项卡检查我们的迷你柱状图会显示图 A-2。

![](img/7a5d604429eaae7a8d5d0e870901869a_543_0.png)

*图 A-2. 使用“元素”选项卡查看 enter 和 append 生成的 HTML*

所以，我们已经看到了当我们在空选择集上调用 `enter` 时会发生什么。但当我们已经有一些柱状条时，会发生什么？在用户驱动的、数据集变化的交互式图表中，我们会遇到这种情况。

让我们在初始 HTML 中添加几个类为 `bar` 的矩形：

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

如果我们现在像之前一样执行相同的数据绑定和进入操作，在对我们的选择集调用 `data` 时，这两个占位符矩形会绑定到 `nobelData` 数组的前两个成员（即 [{key: 'United States', value: 200}, {key: 'United Kingdom', value:80}]）。这意味着 `enter`（它只返回未绑定的数据占位符）现在只返回四个占位符，与 `nobelData` 数组的最后四个元素相关联：

```
var svg = d3.select('#nobel-bar .chart');

var bars = svg.selectAll('.bar')
    .data(nobelData);

bars = bars.enter(); // 返回四个占位符节点
```

如果我们现在像之前一样对进入的 `bars` 调用 `append`，我们得到图 A-3 所示的结果，显示了最后四个柱状条（注意它们保留了索引 `i`，用于设置它们的 x 位置）被渲染出来。

![](img/7a5d604429eaae7a8d5d0e870901869a_544_0.png)

图 A-4 显示了为最后四个柱状条生成的 HTML。我们将看到，前两个元素的数据现在绑定到了我们添加到初始柱状条组的两个虚拟节点上。我们只是还没有使用它来调整那些矩形的属性。用新数据更新旧柱状条是更新模式（我们稍后会看到）的关键要素之一。

![](img/7a5d604429eaae7a8d5d0e870901869a_544_1.png)

要强调的是，掌握 `enter` 和 `exit`（以及 `remove`）对于 D3 的健康进步至关重要。多尝试一下，检查你生成的 HTML，输入一些数据，通常弄乱一点，学习其中的细节。在进入 D3 的核心——更新模式之前，让我们先看看如何访问绑定数据。

### 访问绑定数据

查看 DOM 发生了什么的好方法是使用浏览器的 HTML 检查器和控制台来跟踪 D3 的更改。在图 A-1 中，我们使用 Chrome 控制台查看表示图 A-3 中第一个柱状条的 `rect` 元素，分别在数据绑定之前和使用 `data` 方法将 `nobelData` 绑定到 `bars` 之后。如你所见，D3 在 `rect` 元素上添加了一个 `__data__` 对象来存储其绑定的数据——在本例中，是 `nobelData` 列表的第一个成员。

`__data__`对象被D3用于内部数据记录，从根本上说，其中的数据可供传递给更新方法（如`attr`）的函数使用。

让我们看一个使用元素`__data__`对象中的数据来设置其`name`属性的小例子。`name`属性可用于进行特定的D3选择。例如，如果用户选择了某个特定国家，我们现在就可以使用D3获取其所有命名组件，并在需要时调整它们的样式。我们将使用图A-5中绑定了数据的柱状图，并使用其绑定数据的`key`属性来设置名称：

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

所有D3的设置器方法都可以接受一个函数作为其第二个参数。这个函数接收绑定到所选元素的数据（`d`）及其在数据数组中的位置（`i`）。

我们使用正则表达式（regex）将键中的所有空格替换为下划线（例如，United States → United_States）。

这将把柱状图的`name`属性设置为`'bar__United_States'`。

图17-3中列出的所有设置器方法（`attr`、`style`、`text`等）都可以接受一个函数作为第二个参数，该函数将接收绑定到元素的数据和元素的数组索引。此函数的返回值用于设置属性的值。正如我们将看到的，交互式可视化的数据集变更将在我们绑定新数据并随后使用这些函数式设置器相应地调整属性、样式和属性时得到反映。

![img/7a5d604429eaae7a8d5d0e870901869a_546_0.png](img/7a5d604429eaae7a8d5d0e870901869a_546_0.png)

图A-5。使用Chrome控制台展示使用D3的`data`方法进行数据绑定后添加的`__data__`对象

# 索引

A
自适应重采样（在投影中），*458*
诺贝尔奖获得者的年龄和预期寿命，
使用pandas进行探索，*295-302*
获奖时的年龄，*296*
随时间增长的预期寿命，*301*
获奖者的预期寿命，*298-301*
AJAX调用，*314*
JavaScript导入中的别名，*19*
Anaconda，*3*
安装免费版，*4*
Requests库，*122*
数据可视化中的动画过渡，*376*
匿名函数（JavaScript），*44*
追加方法（D3），*413, 488, 505*
对现有柱状图调用，*507*
应用方法（JavaScript），*37*
弧（在SVG中），*111*
弧（TopoJSON），*455*
算术运算符，与NumPy数组一起使用，*188*
排列方法（NumPy），*186*
数组
JavaScript中的函数式数组方法，*43*
JavaScript
    数组对象，*443*
    原生函数式迭代器方法，*31*
NumPy，*184-190*
    其上的算术运算，*184*
    基本操作，*188-190*
    创建，*186*
    创建数组函数，*190*
    索引和切片，*187*
    方法，*189*
    维度数量、形状和数值类型，*184*
    重塑一维数组，*184*
JavaScript中的对象数组，*28*
DataFrame中的Python数组切片，*218*
记录数组，将JSON DataFrame存储为，*200*
数组相等方法（NumPy），*188*
箭头函数（JavaScript），*467*
`as`关键字（Python），*16*
`astype`方法，*185*
属性（SVG元素），*107*
平均值，为NumPy数组计算移动平均，*190*
坐标轴
在Matplotlib图形中添加，*251*
在D3图表中，*426-432*
单个诺贝尔奖的D3可视化，*439*
在Matplotlib条形图中，*256*

B
Matplotlib绘图的后端引擎，*247*
条形图
使用D3构建，*405*
    （另见D3库）
Matplotlib，*255-259*
    分组条形图，*256*
    水平条形图，*257*
    堆叠条形图，*258*
显示各国诺贝尔奖获得者数量，*376*
堆叠，*282*
Beautiful Soup（抓取工具），*136*
获取soup对象，*137*
从解析后的soup中选择标签，*138-146*
SVG path元素提供的贝塞尔曲线，*112*
二进制JSON（见BSON）
绑定方法（JavaScript），*37*
数据分箱，*294*
数据箱，*296*
个人简介框
为单个诺贝尔奖获得者的D3可视化构建，*481-484*
带图片的迷你简介框，*377*
Black Python代码格式化工具，*15*
块级元素，*88*
布尔表达式
为布尔掩码构造，*219*
在Python中用于查询MongoDB，*74*
布尔掩码，*219, 223*
使用布尔掩码过滤DataFrame中的行，*228*
布尔运算符
在Python与JavaScript中的使用，*27*
与NumPy数组一起使用，*189*
Bootstrap库（CSS），*373*
`borders`对象，*460*
箱线图，*297*
BSON（二进制JSON），*71*
构建可视化，*381-404*
- HTML骨架，*384-387*
- JavaScript
    - 基本数据流，*393*
    - 核心代码，*393-395*
    - 使用Crossfilter过滤数据，*400-403*
    - 导入脚本，*391*
    - 初始化可视化，*395*
    - 使用导入的模块化JavaScript，*392*
    - 可视化应用准备就绪，*396*
- 准备工作
    - 核心组件，*382*
    - 组织你的文件，*382*
    - 提供数据，*383*
- 运行诺贝尔奖可视化应用，*403*

C
缓存
被抓取的网页缓存，*143*
使用Scrapy进行网页缓存，*167*
调用方法（JavaScript），*37*
调用上下文，引用（见`this`关键字）
变量名中的驼峰命名法，*15, 453*
canvas元素
2D和3D图形上下文，*104*
图形上下文和更复杂的图形，*104*
SVG图形在其中，*104*
WebGL上下文，*89*
层叠样式表（见CSS）
数据分类和度量，*194*
类别选择器（D3可视化的菜单栏），*487*
CDN（内容分发网络），*6, 392*
中心方法（D3投影），*458*
质心，*468*
链式操作，在pandas中不推荐，*227*
Chrome
访问控制台，*13*
开发工具，*84*
下载，*6*
Web开发者工具包，*80*
Chrome DevTools，*92-94*
元素面板，*92*
获取HTML元素的xpath，*153*
其他工具，*94*
源代码面板，*93*
使用元素面板检查抓取目标，*152*
在SVG中创建圆形，*105*
类与原型比较，*33-39*
数据清洗，*211*
    （另见pandas）
`clean_data`函数，完整版本，*235*
闭包
在JavaScript中，*46*
在Python中，*47*
本书中的代码示例，*xvi*
文本编辑器中的代码检查工具，*83*
集合（Python），*41*
颜色映射（Matplotlib），*261*
列
在pandas中为诺贝尔奖获得者数据集添加`born_in`列，*236*
DataFrame，*197*
Excel工作表，解析为DataFrame，*203*
pandas索引，*216*
命令提示符，*84*
命令行shell（Scrapy），*154*
注释
HTML网页中的注释标签形式，*86*
提交（数据库），*65*
连接方法（pandas），*225*
conda命令
与pip安装程序和virtualenv命令结合使用，*5*
创建和使用虚拟环境，*5*
Conda命令行界面（Anaconda），*4*
条件语句，Python和JavaScript中的差异，*32*
控制台（基于浏览器的），*13*
`const`关键字（JavaScript），*394*
常量，*394*
内容分发网络（CDN），*6, 392*
`text/html`的内容类型，*124*
控件，自定义，添加到Plotly地图，*354-356*
坐标参考系统（CRS），*453*
协调世界时（UTC），*75, 276*
pandas中的副本与视图，*227*
Web可视化的核心组件，*382*
CORS（跨源资源共享），*336*
计数器类型（Python），*41*
国家选择器（D3可视化中的菜单栏），*490*
知识共享许可，*135*
跨源资源共享（CORS），*336*
Crossfilter，*400-403*
D3可视化菜单栏中经过交叉过滤的国家维度，*490*
`crs`（坐标参考系统）成员，GeoJSON类型，*453*
CRUD（创建、检索、更新、删除），*125*
CSS，*85, 89-91*
在SVG中添加圆形填充颜色，*106*
添加到HTML文档，*86*
在div标签上应用内联CSS样式，*88*
将样式应用于HTML元素，*90*
Bootstrap库，检测设备尺寸，*373*
在Plotly图表中居中控件并调整字体样式，*366*
Chrome DevTools元素面板，*92*
使用Beautiful Soup通过CSS类查找标签，*138*
媒体属性，将图表样式适配到屏幕尺寸，*345*
应用样式的优先级规则，*90*
选择器，使用Beautiful Soup访问，*136*
使用D3为DOM元素设置，*407*
在D3地图中设置工具提示的外观，*472*
使用它设置SVG视觉样式，*107*
为Web静态图表调整大小、定位和样式，*343*
样式，应用于SVG元素，*107*
诺贝尔奖Web可视化的样式表，*384*
在D3条形图中设置坐标轴样式，*429*
在D3中设置基础地图样式，*464*
基础网页的样式，*95*
诺贝尔奖Web可视化的样式，*387-391*
SVG路径样式，*111*
为D3可视化选中的获奖者表格设置样式，*478*
在D3地图中设置值指示器样式，*469*
为单个诺贝尔奖获得者D3可视化设置获奖者信息框样式，*482*
SVG中可通过CSS设置和不可设置的功能，*107*
用于CSS的文本编辑器，*83*
CSV文件，*498*
创建并保存CSV DataFrame，*201*
从Python字典创建，*55*
在Python中读取，*56-58*
用于解析CSV文件的csv参数，*58*
花括号（{}）
在JavaScript中分隔代码块，*24*
在JavaScript中包围函数代码块，*29*
在JavaScript导入中使用，*19*

D
`d`属性（SVG中的path元素），*111*
D3库，*xiv*
使用它添加DOM元素，*410-415*
在D3中绑定/连接数据到DOM元素，*507*
内置颜色方案，*395*
将JSON转换为JavaScript对象，*363*
使用D3和Plotly进行数据可视化，*xvi*
进入/退出模式，*503-507*
`enter`方法，*504-507*
框架和，*82*
GML文件和，*500*
使用script标签导入，*16*



## 介绍、构建条形图，405-436
-   坐标轴和标签，426-432
-   定义问题框架，406
-   利用 D3，415
-   使用 D3 比例尺进行衡量，416-420
-   组合条形图，424-426
-   过渡动画，432-436
-   通过数据绑定/连接释放 D3 的威力，420
-   使用数据更新 DOM，421-424
-   使用选择集，406-410
-   使用映射，451-475
    -   添加值指示器，468-470
    -   可用地图，452
    -   构建一个简单的工具提示，471-474
    -   完成的地图，470
    -   geo 库、投影和路径，456-462
    -   映射数据格式，452-456
    -   组合各元素，462-465
    -   更新地图，465-468
-   诺贝尔奖可视化菜单栏，485-495
    -   构建菜单栏，486-495
-   程序化操作 DOM，85
-   rollup 方法，363
-   使用样式组件获取元素的 CSS 尺寸，并对其使用 parseInt 函数，411
-   SVG 图形，104
-   使用实用方法加载数据并转换为 JavaScript，395
-   使用其进行数据可视化，499
-   可视化单个诺贝尔奖得主，477-484
    -   构建获奖者列表，478-481
    -   构建简介框，481-484
-   可视化单个诺贝尔奖，437-449
    -   使用嵌套数据连接添加获奖者，444-447
    -   坐标轴，439
    -   构建框架，437
    -   类别标签，440
    -   改进过渡动画，447
    -   嵌套数据，441
    -   比例尺，438
    -   更新条形图，449
-   数据
    -   使用 pandas 进行数据清洗和探索，xv, 498
    -   提供数据，499
    -   获取数据，498
    -   使用 Python 从网络获取数据，xv
    -   网页数据，92
-   D3 中的数据绑定，416, 478
    -   访问绑定的数据，507
    -   将 mapData 绑定到国家组（class 为 country 的元素）的选择集，466
    -   将 mapData 绑定到所有 class 为 centroid 的元素的选择集，469
    -   通过数据绑定释放 D3 的威力，420
    -   使用数据更新 DOM，421
-   数据容器（字典、对象、列表、数组），27
-   数据目录（MongoDB），8
-   标准数据探索模块，274
-   数据格式，xiv
    -   Web API 的数据格式，124
-   数据处理
    -   在 Python 和 JavaScript 中的未来进展，500
    -   Python 与 JavaScript 数据处理简单示例对比，21
-   数据可视化（参见 dataviz）
-   数据驱动文档（参见 D3 库）
-   数据驱动的 Web 可视化更新，398-400
-   数据连接（D3 中），421-424
    -   通过嵌套数据连接将获奖者添加到诺贝尔奖可视化中，444-447
    -   添加了 mouseenter 和 mouseout 事件处理器的国家更新，471
    -   在过渡中保持连续性，433
    -   将类别数组连接到标签组，440
-   数据库，xiv, 7-8, 498
    -   MongoDB
        -   启动并运行，7
        -   安装说明，7
        -   使用 Docker 安装，8
    -   SQLite，7
        -   为 RESTful API 创建，322
-   数据框（DataFrames），195-198
    -   更改数据框的方法，217
    -   列和行索引，216
    -   将 Series 组合成数据框，207-210
    -   创建和保存，199-207
    -   CSV 格式，201
    -   Excel 文件，202
    -   JSON 格式，200
    -   MongoDB 文档集合，205
    -   SQL 格式，204
    -   从诺贝尔奖得主数据集创建显示区域总计的数据框，346
    -   索引，196
    -   检查数据，213-216
    -   将 JSON 数据加载到数据框，213, 275
    -   合并数据框，238
    -   访问行/成员的方法 iloc 和 loc，218
    -   使用 FacetGrid 的要求，266
    -   行和列，197
    -   选择分组，197-198
    -   使用数组切片选择多行，218
    -   排序方法，225
    -   在 Plotly Express 图表中的使用，347
-   提供数据，307-319, 499
    -   数据文件，312-316
    -   向浏览器提供 JSON 数据，314
    -   提供数据服务，308-312
    -   组织 Flask 文件，309
-   Dataset 模块（Python），使用它简化 SQL，69
-   数据类型，混合类型，在列中使用 pandas 查找，220
-   dataviz，xiii
    -   基本工具包，xiv, 497
    -   pandas 的优势，193
    -   在 Python 和 JavaScript 中的未来进展，500
    -   工具链和变革性管道，xvii
-   日期和时间
    -   在 Python 和 JavaScript 中处理，75
    -   在 Python 中读取/写入 JSON 数据时处理，59
    -   在 Python 中使用 MongoDB 时处理，75
    -   使用 pandas 处理，232-235
-   datetime 对象（Python）
    -   转换为字符串并供 JavaScript 使用，76
    -   将 JSON 时间字符串转换为 datetime 对象，61
    -   将 pandas 对象转换为 datetime 对象，275
    -   从 CSV 文件的年份列创建，58
-   DatetimeIndex，235
-   dateutil 模块（Python），76
-   Python 调试，9
-   装饰器（Python），48
-   defaultdict 类型（Python），41
-   delay 方法（D3），435
-   DELETE 方法（HTTP），125
-   describe 方法（DataFrame），214
-   JavaScript 中的解构能力，40, 396, 443
-   开发环境，3-9
    -   数据库，7-8
    -   获取源代码，3
    -   集成开发环境，8
    -   JavaScript，6-7
-   为不同设备调整可视化尺寸，387
-   字典（dicts），28
    -   将 CSV 行转换为字典，57
    -   将 MongoDB 集合转换为 Python 字典列表，74
    -   在 Python 中从字典创建 CSV 文件，55
    -   按键迭代，而非按项迭代，30
    -   Python 中处理字典的专用数据类型，41
-   字典推导式，327
-   DictReader 类（Python），57
-   DictWriter 类（Python），56
-   维度（NumPy 数组），184
-   脏数据，211
-   分布图，296
-   Python 中的文档字符串，25
-   使用 Docker 安装 MongoDB，8
-   MongoDB 中美元符号（$）前缀运算符，74
-   DOM（文档对象模型），79
    -   使用 D3 添加元素，410-415
    -   在 D3 中绑定数据到元素并更改它们，478
    -   在 D3 中将数据绑定/连接到 DOM 元素，420
    -   用于 D3 可视化的 cat-select DOM 元素，488
    -   Chrome DevTools 的 Elements 标签页，92
    -   D3 在现有元素上的过渡动画，435
    -   操作 DOM 以实现 SVG 元素的层叠和透明度，115
    -   使用 D3 选择并操作元素，406-410
    -   使用 D3 通过数据更新 DOM，421-424
-   定义域
    -   通过数据过滤更改 D3 条形图坐标轴的定义域，429
    -   D3 诺贝尔奖条形图，416
    -   单个诺贝尔奖的 D3 可视化，438
    -   D3 比例尺中从输入定义域到输出值域的映射，416
    -   为 D3 条形图 x 轴比例尺设置定义域，420
-   点表示法（.）
    -   访问大型库中的子模块，17
    -   在 JavaScript 方法链中，39
    -   在命名空间中，19
-   每英寸点数（dpi），247
-   drop 方法（pandas DataFrame），223, 228
-   drop_duplicates 方法（pandas），228, 239
-   dtype 对象，220
    -   为数据集中的列指定，214
-   重复数据
    -   使用 pandas 查找重复项，223-225
    -   使用 pandas 删除重复项，226-229
-   duplicated 方法（pandas），223
-   dy 和 dx 属性（SVG），110

## E

-   ease 方法（D3），435
-   ECMAScript
    -   ECMAScript 6 中的 import 和 export 语句，16
    -   ECMAScript 5 中的严格模式，15
-   编辑器
    -   JavaScript 编辑器，13
    -   在线 D3 代码编辑器，406
-   Elements 标签页（Chrome DevTools），92
-   elif 语句（Python），32
-   SVG 中的椭圆弧，111
    -   所使用的标志，112
-   else 语句，32
-   empty 方法，创建 NumPy 数组，186
-   enter 方法（D3），421, 423, 446, 504-507
-   entries 方法（JavaScript），31
-   enumerate 函数（Python），39
-   等距矩形投影，458, 468
-   Excel 文件
    -   将数据框加载并保存到 Excel 工作表，203
    -   在数据框中加载和保存，202
-   exit 方法（D3），421, 423, 467
-   显式导入（Python），18
-   ECMAScript 6 中的 export 和 import 语句，16

## F

-   FacetGrid，266-270
-   feature 方法（topojson），456
-   FeatureCollection（GeoJSON），453, 457
-   Fetch API（JavaScript），314
-   fetch 方法（JavaScript），33
-   图（Matplotlib），250
    -   坐标轴和子图，251
    -   设置尺寸，275
-   Matplotlib 绘图的文件格式，250
-   文件输入和输出，32
-   为诺贝尔奖可视化项目组织文件，382
-   FilesPipeline（Scrapy），173
-   fill 属性（SVG），107, 111
-   filter 方法（JavaScript），43
-   filter 方法（Python），45
-   filterByCategory 方法（JavaScript），488
-   filterByCountries 函数（JavaScript），493
-   过滤数据
    -   在 D3 条形图中，429
    -   RESTful API 中数据库查询的过滤器，326
    -   用户在关键维度上过滤数据，373
    -   使用 Crossfilter，400-403
-   find 方法（MongoDB），73
-   固定尺寸的可视化，372
-   Flask，xvi, 82, 309-312
    -   创建 RESTful API，321-338, 499
        -   使用 Heroku 远程部署 API，335-338
        -   使用 MethodViews 扩展 API，330-332
        -   Flask RESTful 数据服务器，323-324
        -   相关工具，321
    -   组织 Flask 文件，309
    -   使用 Flask 提供数据，309-312, 499
    -   使用 Jinja2 进行模板渲染，310
-   Flask-CORS 库，337
-   Flask-Marshmallow，使用，324
-   Flask-SQLAlchemy，326
-   弹性盒布局（flex-boxes），343
    -   使用弹性盒布局定位和调整网页内容容器的尺寸，98-105
    -   为不同屏幕调整静态图表的尺寸，345
-   float 类型（Python），26



## F

浮点数（JavaScript），26

for .. in 循环（JavaScript），30

for 循环，Python与JavaScript中的差异，30

forceSimulation API（D3），500

forEach 方法（JavaScript），31

from 关键字（Python），16

from 方法（JavaScript Array），443

现代JavaScript中的函数式方法，30

函数

- NumPy中的数组函数，189
- 创建，190
- JavaScript与Python中的语法差异，29

Python与JavaScript数据可视化的未来进展，500

## G

g（组）元素在SVG中，105，114

gcf（获取当前图形）方法（pyplotlib），246

诺贝尔奖得主中的性别差异，探索，277-284
- 历史趋势，281

性别选择器（用于D3可视化的菜单栏），489

geo2topo 命令行工具，456

GeoJSON，452
- 关于，453
- 将TopoJSON地图转换为GeoJSON，456
- 将地图转换为TopoJSON，456

Geopy 库，350

GET 方法（HTTP），125，126

使用Python从网络获取数据，121-147
- 使用Python从网络API获取数据，124-129
- 使用Requests库获取数据，121-124
    - 数据文件，122-124
- 将抓取的数据解析到Beautiful Soup对象中，137
- 抓取数据，134-137
- 从Beautiful Soup抓取的数据中选择标签，138-146
- 使用库访问网络API，129-134

本书的GitHub仓库，3

GML 格式，500

Google 电子表格，130-132

graph-objects（Plotly），348
- 使用graph-objects进行映射，352

graph-tool（Python），500

GraphML 格式，500

GraphQL，125

经纬线（d3.geo），461，464

group 方法（D3），442

groupby 方法（pandas），224

分组
- SVG中的g元素，105
- 分组柱状图，257
- 在pandas DataFrame中选择分组，197-198
- 在pandas柱状图中展开分组，278

gspread 库，130-132

Matplotlib的GUI会话，244

## H

head 方法（DataFrame），215

headers 属性（响应对象），124

热力图，293，302

Heroku，通过Heroku远程部署RESTful API，335-338

历史趋势，探索
- 诺贝尔奖得主的性别，281-284
- 诺贝尔奖得主的国籍，289-294

水平柱状图，257
- 为网络展示进行调整，342

HTML
- 用于Plotly中原生JavaScript图表的图表容器，360
- Chrome DevTools Elements选项卡，92
- 转换为DOM，85
- 使用D3创建HTML元素，486
- 用于Plotly图表的下拉菜单（select），366
- 可嵌入的，使用Plotly为图表生成，357
- 获取元素边界框的尺寸，411
- D3的html方法，409
- 网页内容的标记，87-89
- 用于D3可视化菜单栏中的度量单选按钮，494
- HTTP请求返回的HTML，124
- 单页HTML表单，86
- 基本网页的框架，95
- D3可视化中诺贝尔奖得主个人信息框的框架，481
- D3诺贝尔奖可视化中菜单栏的框架，486
- 诺贝尔奖网络可视化的框架，384-387
- 网络可视化的框架，85
- 最小起始模板，86
- 使用xpaths定位HTML元素，153-158
- 在Flask中使用Jinja2进行HTML模板处理，310
- 用于HTML的文本编辑器，83
- D3地图中的工具提示，472

HTTP，79
- POST、GET、PUT和DELETE方法，125
- 请求，121，321
    - （另请参见 Requests库）
- 响应，123
- 使用HTTP提供网页服务，84
- 状态码，123

HTTP方法
- 在MethodViews中封装，330

http模块（Python），14
- 内置的本地Web服务器，84

http.server模块（Python），308

## I

IDE（智能开发环境），8，82

if语句，32

iloc方法，218

图像
- 远程图像，与Matplotlib静态图表一起使用，345
- 使用Scrapy管道抓取图像，173-179

ImagesPipeline（Scrapy），172，173

想象一个可视化（诺贝尔奖数据集），371-379
- 显示按国家划分获奖者的柱状图，376
- 完整的可视化，378
- 确定受众，371
- 选定的获奖者列表，376-378
- 显示选定获奖者国家的地图，374
- 菜单栏，373
- 按年份划分的奖项，374
- 选择视觉元素，372

ECMAScript 6中的import和export语句，16

导入
- Python中的import关键字，16
- 导入模块，包括脚本，16
- 导入NumPy，184

可配置的针对不同语言的缩进级别，83

诺贝尔奖单页可视化的index.html文件，384-387

NumPy数组的索引，187

索引
- 在pandas中通过数字索引更改行，227
- Matplotlib图形中用于按行选择坐标轴的索引，254
- 将索引数组映射到连续范围，以提供柱状图的x坐标，419
- 与pandas数据选择，216-220
- pandas DataFrame的索引，196
- pandas Series的索引，207
- 用于诺贝尔奖的Series全范围年份索引，282

继承
- Python中的类继承，34
- JavaScript中的原型，37

`__init__` 方法（Python），34

内联元素，88

内联绘图（Matplotlib），244

insert 方法（D3），415

int 类型（Python），26

Python 3中的整除运算符（//），287

智能开发环境（参见 IDE）

interpolate 方法（D3），417

解释器
- Python，13
- 在终端或命令提示符上运行，84

包内引用（Python导入），18

IPython，13
- Jupyter笔记本集合，501
- 在Matplotlib交互式会话中使用，244

isin 方法（pandas），224

isnull 方法，223

ISO（国际标准化组织）
- 8601时间格式，75
- 将JavaScript Date转换为ISO格式，76

Item 类（Scrapy），158，169
- 声明Item以保存抓取的数据，175

迭代，Python和JavaScript中的for循环和函数式替代方案，30

iterrows 方法（pandas），233

## J

JavaScript，xiii，6-7，11，91
- 将JavaScript添加到HTML文档，86
- 使用JavaScript消费通过Heroku远程部署的API，337
- 使用CDN向浏览器提供代码，6
- 与Python的差异，12
- 实践中与Python的差异，39-49
    - 闭包和模块模式，46
    - 列举列表，39
    - 函数式数组方法和列表推导式，43
    - 方法链，39
    - 使用Underscore复制Python集合功能，42
    - 元组解包，40
- 与Python的语法差异，15-39
    - 布尔值，27
    - 驼峰命名法与下划线命名法，15
    - 类和原型，33-39
    - 注释和文档字符串，24
    - 条件语句（if、else、elif、switch），32
    - 数据转换，简单示例，21
    - 在JavaScript中使用let或var声明变量，25
    - 字典、对象、列表、数组，27
    - 文件输入与输出，32
    - 函数，29
    - 导入模块，包括脚本，16
    - 迭代，for循环和函数式替代方案，30
    - 保持命名空间整洁，19
    - 模块，18
    - 有意义的空白与花括号，23
    - 字符串构造，22
    - 字符串和数字，26
    - 样式指南，PEP 8和'use strict'，15
- 可嵌入的，使用Plotly生成以将图表传输到网络，357-359
- Fetch API提供的Promise，314
- 框架，82
- for循环的函数式替代方案，30
- 数据处理和可视化的未来进展，500
- 本地安装库，6
- 集成开发环境，9
- 与代码交互，13-15
- 基于JavaScript的D3库，xiv
- 使用Plotly的原生JavaScript图表，359-364
- 使用原生JavaScript控件操作Plotly图表，365-369
- 用于诺贝尔奖网络可视化，384，391-403
    - 基本数据流，393
    - 核心代码，393-395
    - 数据驱动更新，398-400
    - 使用Crossfilter过滤数据，400-403
    - 导入脚本，391
    - 初始化可视化，395
    - 使用导入的模块化JavaScript，392
    - 准备就绪，396
- 原始数据和JavaScript，xiii
- 与Python的相似之处，11
- Chrome DevTools的Sources选项卡，93
- 传递给JavaScript的Python datetime的字符串表示，76
- 通过JavaScript创建SVG，116
- 用于JavaScript的文本编辑器，83
- 在Python和JavaScript之间翻译基本操作，速查表，49

JavaScript对象表示法（参见 JSON）

Jinja2模板语言，310

join 方法（D3），405，421-424，444
- （另请参见 data-joins）

join 方法（Python），55

在D3中连接数据，420

连接，FULL_OUTER_JOIN，238

jQuery，39
- 对DOM进行编程操作，85

JSON，498
- 将Scrapy项目转换为JSON，159
- 将数据集转换为JSON并粘贴到JavaScript文件中，360
- 创建和保存JSON DataFrame，200
- 网络API的数据格式，124
- 网络可视化的数据格式，92
- 将DataFrame导出为JSON并传递给JavaScript处理，362
- 基于JSON的几何数据格式，452
- 将清理后的数据集保存为JSON，239
- 使用Python json模块读写JSON，58-62
    - 处理日期和时间，59
    - json.dumps方法，60
- JSON.stringify方法，314

Jupyter notebooks，xiv，13
- IPython Jupyter notebooks集合，501



展示 pandas DataFrame 的关键元素，195
开始使用，13
用作 Python 数据可视化草图本，80
在交互式 Matplotlib 会话中使用，244

枚举，39
JavaScript 和 Python 中的列表推导式，43
更新 D3 可视化中的诺贝尔奖得主列表，484

## K

核密度估计（KDE），296，300

lmplot 方法，269，301
loc 方法，218
logging 模块（Python），23
lxml（抓取工具），136

## L

标签
D3 图表中的坐标轴标签，426-432
刻度标签格式随所选指标变化，428
x 轴上重新定位的刻度标签，430
个人诺贝尔奖可视化中的 x 轴刻度标签，439
Matplotlib 绘图中的坐标轴标签，248
个人诺贝尔奖 D3 可视化的类别图例，440
在 Matplotlib 子图中标记共享 x 轴的最后一项，255
Matplotlib 绘图中的标签和图例，247
减少 pandas 绘图中 x 轴标签的数量，281
lambdas（Python），使用 map、reduce 和 filter，45
网格或网格绘图（参见 FacetGrids）
分层 SVG 元素，115
图例，247
（另见标签）
let 关键字（JavaScript）
用它声明变量，25
优先于 var 使用它，20
诺贝尔奖得主的预期寿命，使用 pandas 进行探索，298-301
使用 Plotly Express 从 DataFrame 创建折线图，347
线性尺度，417
线条（在 SVG 中），108
linspace 方法（NumPy），186
文本编辑器中的代码检查工具，83
Linux
激活 Python 虚拟环境，5
安装 Anaconda，4
安装 MongoDB，8
列表，28
为 D3 可视化构建诺贝尔奖得主列表，478-481

## M

机器学习可视化，500
macOS
激活 Python 虚拟环境，5
安装 Anaconda，4
魔法命令，244
%matplotlib，274
map 方法（JavaScript），43
map 方法（Python），45
显示选定诺贝尔奖国家的地图，374
Mapbox，349
映射样式瓦片集（Plotly），352
使用 D3 进行映射，451-475
添加值指示器，468-470
可用地图，452
构建简单工具提示，471-474
完成的地图，470
d3.geo 库、投影和路径，456-462
经纬线，461
路径，460
投影，458-459
映射数据格式，452-456
将地图转换为 TopoJSON，456
GeoJSON，453
TopoJSON，454-455
将元素组合在一起，462-465
更新地图，465-468
使用 Plotly 进行映射，349-354
向地图添加自定义控件，354-356
margin 对象，412
标记网页内容，87-89
marshmallow 库，324
数学
NumPy 数组数学函数，189
NumPy 数组数学运算，188
Matplotlib，xiv，xvi，243，500

CSS 选择器，138
在 Beautiful Soup 中用于查找标签的过滤器，139
在绘制图表前更改样式，274
图形与面向对象的 Matplotlib，250
坐标轴和子图，251
使用 pyplot 全局状态进行交互式绘图，245-250
配置 Matplotlib，246
点，而不是像素来衡量图形大小，247
保存图表，250
设置图形大小，247
标题和坐标轴标签，248
图表类型，255-263
条形图，255-259
pyplot 和面向对象的 Matplotlib，243
seaborn 库，263-272
FacetGrids，266-270
PairGrids，270-272
启动交互式会话，244
使用 Matplotlib 创建静态图表，341-345
适应屏幕尺寸，344
使用远程图像或资源，345
矩阵变换（SVG），113
max 方法（D3），417
测量值，类别型和数值型，194
媒体属性（CSS），345
菜单栏，372，373
为 D3 诺贝尔奖可视化创建菜单栏，485-495
类别选择器，487
国家选择器，490
使用 D3 创建 HTML 元素，486
性别选择器，489
HTML 骨架，486
连接指标单选按钮，494
合并 DataFrame，238
mesh 方法（topojson），456
方法链，39
MethodViews，330-332
带有图片的诺贝尔奖得主小传方框，377
缺失字段，216
使用 pandas 处理，230-232
模块
在 JavaScript 和 Python 中导入，16
JavaScript
导入和导出，18
封装模块的模式，20
JavaScript 中的模块模式，46
MongoDB，7
创建用于在 MongoDB 和 DataFrame 之间转换的实用函数，206
入门并运行，7
使用 Docker 安装，8
将文档集合加载和保存到 DataFrame，205
在 Python 中使用，71-75
创建数据库并插入目标数据集，73
创建访问数据库的实用函数，72
处理日期和时间，75
查询数据库，74
使用常量访问 MongoDB，72
猴子补丁，143
mouseenter 回调函数，470，474
mousein 回调函数，472
mouseout 回调函数，470，472
moving_average 函数（NumPy），创建，190
多维数组（NumPy）
索引和切片，187
其他专用库的使用，183

## N

命名空间，保持干净，19
NaN
使用 pandas 将空字符串替换为 NaN，220
使用 pandas 将数据中的缺失字段或空字符串替换为 NaN，216
NaT（非时间），234
诺贝尔奖得主的国家趋势，284-294
历史趋势，289-294
奖得主从出生国到归化国的迁移，302
人均获奖人数，285-287
按类别获奖，287-289
Navigator GUI（Anaconda），4
在 D3 中嵌套数据，441-443
嵌套数据连接，444-447
NetworkX 包（Python），500
new 运算符（JavaScript），36
与 this 关键字一起使用，37
名义类别，194
Nominatim，350
nonlocal 关键字（Python），48
notebook（.ipynb）文件，80
空字段，在 pandas 中检查，223
数字，Python 和 JavaScript 之间的差异，26
数值类型（NumPy 数组），184
64 位整数类型，185
使用 astype 方法更改，185
dtype（默认类型），186
NumPy，26，183
关于，183
数组，184-190
算术运算，184
基本操作，188-190
创建，186
创建数组函数，190
索引和切片，187
维度数量、形状和数值类型，184
重塑一维数组，184
与 pyplot 合并和导入，244
pandas 和 NumPy，194
polyfit 函数，262
random 模块，228
使用数组进行同质数值计算，195

## O

对象类型，275
面向对象的 Matplotlib
图形与面向对象的 Matplotlib，250
pyplot 与面向对象的 Matplotlib，243
ObjectIds（MongoDB），73
对象，28
在 JavaScript 中遍历键值对，31
简单的 JavaScript 对象，35
objects 对象（TopoJSON），455
OECD（经济合作与发展组织）网络 API，126
on 方法（D3），478，488
onDataChange 方法（JavaScript），398，444，479，488
ones 方法（NumPy），186
opacity 属性（CSS），466
opacity 属性（SVG），107，115
OpenGL 可视化，89
openpyxl 模块（Python），202
option 标签（HTML），488
OrderedDict 类型（Python），41，70
序数尺度，419，438，444
OS X，安装 MongoDB，7

## P

包，在 Python 中构建，17
padding 方法（D3 尺度），419
分页，RESTful API 返回的数据，332-335
PairGrids，270-272
pandas，xiv，128
使用 pandas 清理和探索数据，xv，498
使用 pandas 清理数据，211-241
向诺贝尔奖得主数据集添加 born_in 列，236
clean_data 函数，235
日期和时间，232-235
查找重复项，223-225
查找混合类型，220
索引和 pandas 数据选择，216-220
检查 DataFrame 中的数据，213-216
将脏数据加载到 DataFrame，213
缺失字段，230-232
删除重复项，226-229
删除行，222
数据排序，225
使用 pandas 探索数据，273-304
诺贝尔奖得主的年龄和预期寿命，295-302
已清理的诺贝尔奖数据集，273
诺贝尔奖得主的分布，302
诺贝尔奖得主数据集中的性别差异，277-284
诺贝尔奖得主的国家趋势，284-294
使用 pandas 绘图，276
开始探索，274-276
诺贝尔奖数据集中待研究的故事，274
pandas 简介，193-210
pandas 对数据可视化的好处，193
数据分类和测量类型，194
将 Series 组合成 DataFrame，207-210
创建和保存 DataFrame，199-207
DataFrame，195-198
与 Matplotlib 一起使用，244
与 gspread 数据一起使用，132
Panel（pandas），to_excel 方法，203
文本编辑器中的窗格（多个），83

522 | 索引



参数，*29*
parseInt 函数 (D3)，*411*
解析器
    JSON，*200*
    读取 HTTP 响应返回的 HTML 文本，*124*
PATCH 方法 (HTTP)，*329*
路径 (地理，在 D3 中)，*460, 463*
    path.centroid 方法，*468*
路径，在 SVG 中创建，*110*
模式匹配，*162*
    (另见正则表达式)
模式匹配条件 (Python 3.10)，*32*
PEP (Python 增强提案)，版本 8，*15*
period_range 方法 (pandas)，*245*
排列方法 (NumPy random 模块)，*228*
pip 安装器，*4*
    将 Python 库安装到虚拟环境，*5*
    安装 Requests 库，*122*
    virtualenv 命令，*5*
Pip Installs Python (见 pip 安装器)
管道 (Scrapy)
    定义，*172*
    注册到项目的 settings.py 模块，*173*
    使用图像管道抓取图像，*177*
    使用管道抓取文本和图像，*173-180*
    指定具有多个爬虫的管道，*179*
像素，不同设备上的尺寸和密度，*387*
占位符
    基本网页的元素，*97*
    用内容填充，*104-105*
    诺贝尔奖可视化中视觉元素的 HTML，*384*
Plotly 图表库，*xvi, 345-356*
    使用它添加自定义控件，*354-356*
    基本图表，*346*
    图表中的动态/交互元素，*346*
    graph-objects，*348*
    使用它进行地图绘制，*349-354*
    Plotly Express，*347*
    使用它生成原生 JavaScript 图表，*359-364*
    将图表从 notebook 转移到网页，*357-359*
    使用 JavaScript 和 HTML 实现用户驱动的 Plotly，*365-369*
    使用它可视化数据，*499*
使用 pandas 绘图，*276*
    (另见 Matplotlib)
    图表类型，*277*
PNG (便携式网络图形) 格式，*250, 341*
pointer 方法 (D3)，*473*
polyfit 函数 (NumPy)，*262*
SVG 图形中的多边形，*108*
定位网页元素，*97*
POST 方法 (HTTP)，*125, 126, 328*
向 RESTful API 发布数据，*328*
主键，*322*
print 函数 (Python)，使用 logging 模块代替，*23*
投影 (地图)，*458-459, 468*
    为路径设置投影，*460*
项目
    网页可视化的项目目录，*382*
    使用 Scrapy 开始项目，*151*
Promise.all 方法 (JavaScript)，*396*
Promises (JavaScript)，*314*
属性
    使用 D3 获取 DOM 元素属性，*409*
    使用 D3 设置 DOM 元素属性，*407*
原型，与类的比较，*33-39*
PUT 方法 (HTTP)，*125*
PyCharm IDE，*9*
PyDev IDE，*9*
pyplot 模块，*243*
    figure 方法，*250*
    使用 pyplot 的全局状态进行交互式绘图，*245-250*
    设置图表大小，*247*
    与 NumPy 合并和导入，*244*
Python，*xiii, 11*
    使用它进行数据操作，*308*
    数据处理和数据可视化能力、技能，*501*
    与 JavaScript 的差异，*12*
    实践中与 JavaScript 的差异，*39-49*
        闭包，*47*
        集合，*41*
        枚举列表，*39*
        列表推导式，*44*
        使用 Python lambda 进行 map、reduce 和 filter，*45*
        方法链，*39*
        元组解包，*40*
    与 JavaScript 的语法差异，*15-39*
        布尔值，*27*
        驼峰命名法 vs 下划线，*15*
        类和原型，*33-39*
        注释和文档字符串，*24*
        条件语句 (if, else, elif, switch)，*32*
        数据转换，简单示例，*21*
        字典、对象、列表、数组，*27*
        文件输入和输出，*32*
        函数，*29*
        导入模块，包括脚本，*16*
        迭代、for 循环和函数式替代方案，*30*
        保持命名空间整洁，*19*
        有意义的空白 vs 花括号，*23*
        字符串构建，*22*
        字符串和数字，*26*
        风格指南，PEP 8 和 use strict，*15*
    数据处理和可视化方面的未来发展，*500*
    安装库，*3-6*
    集成开发环境，*9*
    与代码交互，*12-13*
    用于网络分析的库，*500*
    机器学习可视化库，*500*
    读写数据，*53-77*
        CSV、TSV 和行列数据格式，*56-58*
        处理日期、时间和复杂数据，*75-77*
        JSON，*58-62*
        MongoDB，*71-75*
        在关键数据存储库之间传递数据，*54*
        SQL，*62-71*
        处理系统文件，*54*
    读写关键数据格式，*498*
    与 JavaScript 的相似之处，*11*
    Python 的文本编辑器，*83*
    在 Python 和 JavaScript 之间翻译基本操作的备忘单，*49*
    版本 3，*3*
Python Enhancement Proposal (PEP)，版本 8，*15*
python-js-viz 目录，*5*
Qt console IPython，*244*
定量尺度，*417*
    线性，*417*
    类型，*418*
查询数据库
    MongoDB，在 Python 中查询，*74*
    使用 SQLAlchemy 查询基于文件的 SQLite 数据库，*66*

## R

单选按钮，在 D3 可视化中连接到菜单栏，*494*
random 方法 (NumPy)，*186*
random 模块 (NumPy)，*228*
range 函数 (Python)，*44*
range 方法 (D3)，*419*
rangeRound 方法 (D3)，*419*
rangeRoundBands 方法 (D3)，*438*
rangeRoundPoints 方法 (D3)，*438*
范围
    更改 D3 中的比例尺范围，导致坐标轴平滑过渡，*426*
    D3 诺贝尔奖条形图，*416*
    个人诺贝尔奖的 D3 可视化，*438*
    固定范围，用于 D3 条形图坐标轴，*429*
    在 D3 比例尺中从输入域到输出范围的映射，*416*
    D3 中的序数比例尺，*419*
    设置 D3 条形图 x 比例尺的范围，*420*
rcParams 变量 (pyplotib)，*246*
re 模块 (Python)，*162*
ready 函数 (JavaScript)，*396*
记录，记录数组，将 JSON DataFrame 存储为，*200*
SVG 中的矩形，*108*
Python 列表推导式中的递归控制结构，*44*
reduce 方法 (JavaScript)，*43*
reduce 方法 (Python)，*45*
regexes (见正则表达式)
regplots (回归图)，*268*
Matplotlib 散点图中的回归线，*262*
正则表达式，*162*
    在 pandas DataFrame 中为替换制作正则表达式，*221*
    网页抓取中的模式匹配，*162*
    在 Beautiful Soup 的 lxml 解析器中使用，*139*
    在 xpath 选择器中使用，*174*
reindex 方法 (DataFrame)，*229*
相对导入 (Python)，*18*
相对 xpath，使用它进行选择，*157*
远程图像或资源，与 Matplotlib 静态图表一起使用，*345*
remove 方法 (D3)，*422, 423*
render_template 方法，*311*
请求 (Scrapy)，链接，*168-172*
Requests 库，*121-124*
    使用它消费 RESTful API，*126-128*
        从 OECD API 获取国家数据，*128*
        使用参数获取 URL，OECD API，*126*
    使用它获取数据文件，*122-124*
    安装，*122*
    requests-cache 插件，*143*
响应 (HTTP)，*122*
    示例 200 OK 响应中的信息，*124*
响应式网页设计 (RWD)，*373*
REST 国家，*128*
RESTful API，*124, 321*
    使用 Requests 库消费，*126-128*
    使用 Flask 创建，*321-338, 499*
        添加路由，*325-330*
        创建数据库，*322*
        使用 Heroku 远程部署 API，*335-338*
        使用 MethodViews 扩展 API，*330-332*
        Flask RESTful 数据服务器，*323-324*
        分页返回数据，*332-335*
        所需工具，*321*
    使用 Flask 创建，*xvi*
等角航线，*458*
旋转
    对 SVG 文本应用旋转变换，*109*
    SVG 中的 rotate 操作，*113*
路由
    为 RESTful API 添加路由，*325-330*
    在 RESTful API 中使用 MethodViews，*330*
行
    DataFrame，*197*
    pandas 索引，*216*
    使用 pandas 从数据中删除行，*222*
    使用数组切片在 DataFrame 中选择多行，*218*
运行可视化应用，*403*
RWD (响应式网页设计)，*373*

## S

scale 方法 (D3 投影)，*458*
scaleBand (D3)，*419*
比例尺 (D3)，*416-420, 438*
    序数，*419*
    定量，*417*
    sqrt，*466*
缩放
    对 SVG 文本应用缩放变换，*109*
    SVG 中的 scale 操作，*113*
散点图 (Matplotlib)，*259-263*
    添加回归线，*262*
    调整点的大小和颜色，*260*
    使用 FacetGrids，*267*
散点图矩阵，*271*
模式
    数据库
        使用 SQLAlchemy 创建，*63*
        MongoDB 与模式，*75*
        无模式的 NoSQL 数据库，*69*
    在 marshmallow 中的使用，*324*
scikit-learn，*500*
SciPy 库 (Python)，*183, 500*
抓取数据，*xv, 134-137, 498*
    Beautiful Soup 和 lxml 抓取工具，*136*
    使用 Scrapy 进行大规模抓取 (见 Scrapy)
    原因，*135*
    抓取入门，获取诺贝尔奖得主数据，*136*
    抓取诺贝尔奖得主的国籍，*143*
    使用 Beautiful Soup，*137*
Scrapy，*149-180*
    关于，*149*
    链接请求和 yield 数据，*167-172*
        缓存网页，*167*
        yield 请求，*168-172*
    建立目标，*151-153*



## Scrapy 爬虫
- 首个 Scrapy 爬虫，*158-164*
- 管道，*172*
- 抓取诺贝尔奖获得者的个人简介页面，*164-167*
- 使用管道抓取文本和图像，*173-180*
- 为多个爬虫指定管道，*179*
- 设置，*150*
- 使用 xpaths 定位 HTML，*153-158*
  - 使用相对 xpaths 进行选择，*157*
  - 使用 Scrapy shell 测试 xpaths，*154*

## 屏幕尺寸
- 使 Matplotlib 静态图表适应，*344*

## 脚本标签，*6*
- 使用脚本标签导入第三方库，*16*

## SDMX 格式，*127*

## seaborn 库，*263-272*
- distplot，*296*
- FacetGrids，*266-270*
- heatmap，*293*
- PairGrids，*270-272*
- 图表主题，*274*
- 小提琴图，*298*

## select 方法 (D3)，*406*

## selectAll 方法 (D3)，*406*

## 选择标签 (Beautiful Soup)，*138-146*
- 缓存网页，*143*
- 创建选择模式，*140-142*
- 抓取诺贝尔奖获得者的国籍，*143*

## 选择集 (D3)，*406-410*

## 选择器 (xpath)，*157*
- 为简介抓取制作，*174*

## self (Python)，*36*
- 与 this (JavaScript) 的区别，*37*

## 使用 marshmallow 进行序列化，*324*

## Series (pandas)
- 更改，方法，*217*
- 转换为 DataFrames，*207-210*
- 访问行/成员的方法，iloc 和 loc，*218*
- sort 方法，*225*
- str 成员及其字符串方法，*221*

## 提供数据，*383*

## 会话 (数据库)，*65*

## shape (NumPy 数组)，*184*

## 形状文件，*452*

## shell (Scrapy)，使用 shell 测试 xpaths，*154*

## 单行服务器，*308, 314*

## 单页应用程序 (SPAs)，*80, 308*

## 倾斜 (在 SVG 中)，*113*

## 数组切片，*187*

## SOAP APIs，*125*

## 可视化社交媒体网络，*500*

## 软制表符，*23*

## sort 方法 (JavaScript Array)，*443*

## 排序数据，*225*

## Sources 标签页 (Chrome 开发者工具)，*93*

## SPAs (参见单页应用程序)

## 爬虫 (Scrapy)，*158-164*
- 为多个爬虫指定管道，*179*

## 展开运算符 (…) 在 JavaScript 中，*40, 364*

## SQL，*498*
- 在 DataFrames 中加载和保存，*204*
- 使用 Python 读写，*62-71*
- SQLAlchemy 和 SQLite，*xiv*
- 使用 Dataset 与数据库交互，*69*
- 将 DataFrames 写入 SQLite 数据库，*204*

## SQLAlchemy，*7, 62-69*
- 使用会话添加实例，*65*
- 创建数据库引擎，*62*
- 为 RESTful API 创建 SQLite 数据库，*322*
- 定义数据库表，*63*
- 分页数据返回，*332*
- 查询数据库，*66*

## SQLite，*7*
- 基于文件的数据库，*63*
- 将清理后的数据集保存到，*240*

## sqrt 缩放，*466*

## 堆叠条形图，*258*

## 堆叠条，*282*

## 提供静态数据，*313*

## static/libs 目录，*6*

## 状态码 (HTTP)，*123*

## StreamListener 类 (Tweepy)，*134*

## 流 (Twitter)，*134*

## StringIO 模块 (Python)，*201*

## 字符串
- 在 Python 中使用 join 连接，*55*
- 在 JavaScript 与 Python 中构造的比较，*22*
- 将 Python 日期时间转换为字符串，*76*
- Python 和 JavaScript 中的差异，*26*
- 空字符串，在 pandas DataFrame 中替换为 NaN，*220*
- Series 的 str 成员及其字符串方法，*221*

## 终端，*80, 84*

## stroke 属性 (SVG)，*107, 111*

## 文本
- 使用 D3 获取 DOM 元素的文本，*409*
- 在 SVG 中处理文本，*109*
- HTTP 请求返回的文本，*124*
- 使用 D3 设置 DOM 元素的文本内容，*408*
- Matplotlib 图表中的标题和轴标签，*248*

## strptime 方法 (Python)，*61*

## Web 开发的文本编辑器，*83*

## 风格指南，Python 与 JavaScript 的比较，*15*

## text-anchor 属性 (SVG)，*109*

## style 方法 (D3)，*411*

## this 关键字 (JavaScript)，*36, 467*

## 样式
- 与 self (Python) 的区别，*37*
- 作为 SVG 标签的属性进行设置，*107*
- 使用 CSS 设置 SVG 元素的样式，*107*

## 三维数组 (NumPy)，*185*

## 子图 (Matplotlib)，*251, 283*
- 在条形图中的使用，*256*

## ticks 方法 (D3)，*428*

## sum 语句 (Python)，*44*

## tight_layout 方法 (Matplotlib)，*249*

## SVG (可缩放矢量图形)，*xv, 104, 105-118*
- 为元素应用 CSS 样式，*107*
- 与 canvas 元素配合使用的优势，*104*
- 用于 D3 可视化单个诺贝尔奖的图表组，*437*
- 圆形，*105*
- 元素属性和特性，*107*
- Matplotlib 图表的文件格式，*250*
- 在 D3 中创建图表的框架，*411*
- g (组) 元素，*105*
- 获取元素边界框的尺寸，*411*
- 视觉元素组，*113*
- JavaScript 化，*116*
- 将所有现有条形数据连接到 SVG rect 元素，*422*
- 分层与透明度，*115*
- 线条、矩形和多边形，*107*
- D3 中的路径生成器，*460*
- 路径，*110*
- 缩放和旋转元素，*113*
- 文本，*109*

## 时间
- 格式，*75*
- (另见日期和时间)

## 时区，*76*

## 时间线，按年份划分的诺贝尔奖获得者，*374*

## 工具
- 数据可视化的基础工具包，*497*
- Web 开发中关于工具的迷思，*82*

## svg canvas 元素，*411*

## 工具提示
- 用于诺贝尔奖地图，*375*
- D3 地图的简单工具提示，*471-474*

## switch 语句 (JavaScript)，*32*

## TopoJSON，*452*
- 关于，*454-455*
- 将地图转换为，*456*

## 语法高亮，*83*

## topojson 客户端库 (D3)，*456*

## sys.path (Python)，*17*

## to_datetime 方法 (pandas)，*232, 275*
- coerce 参数，*234*
- 引发 ValueError，*233*

## T

## to_filter 方法 (SQLAlchemy)，*326*

## 制表符分隔值 (TSV) 文件，*56*

## 事务 (数据库)，*70*

## 过渡
- 数据可视化中的动画过渡，*376*
- D3，*432-436*
  - 改进可视化单个诺贝尔奖图表中的过渡，*447*
  - 更新地图，*466*

## table 标签 (HTML)，*88*

## 表 (数据库)，使用 SQLAlchemy 定义，*63*

## 文本编辑器中的标签页 (多个)，*83*

## tail 方法 (DataFrame)，*215*

## 使用 Jinja2 进行模板化，*310*

## translate 方法 (D3 投影)，*458*

## 透明度 (SVG 元素)，*115*

## 栅格绘图 (参见 FacetGrids)

## true 或 false (布尔值)，*27*

## try-except 块 (Python)，*233*

## TSV (制表符分隔值) 文件，*56*

## 元组，*27*
- 元组解包，*40*

## tween 方法 (D3)，*435*

## Tweepy 库，使用 Twitter API，*132-134*

## 二维数组 (NumPy)，*185*

## type 函数，*220*

## type 对象 (GeoJSON)，*453*

## U
- 激活，*5*
- 选择视觉元素，*372*

## Visual Studio Code (VSCode)，*9, 82*

## VSCode (参见 Visual Studio Code)

## 下划线 (_)
- Python 特殊方法名中的双下划线，*34*
- Python 变量名中的下划线，*15*

## Underscore 库 (JavaScript)，*42*

## updateList 方法 (D3)，*479*

## 更新
- 诺贝尔奖 web 可视化的数据驱动更新，*398-400*
- 在 D3 中更新地图，*465*
- 更新可视化单个诺贝尔奖的 D3 条形图，*449*
- 使用工具提示更新 D3 地图，*474*
- 在 D3 可视化中更新诺贝尔奖获得者列表，*484*
- 更新 D3 中的条形图，*436*
- 使用 D3 通过数据更新 DOM，*421-424*
- 通过使用 D3 将数据绑定/连接到 DOM 元素来更新网页，*420*

## URL 查询字符串，*326*

## URL，使用 Request 获取带参数的 URL，*126*

## 请求头中的 User-Agent，*128*

## UTC (协调世界时)，*75, 276*

## V

## 值指示器，添加到 D3 地图，*468-470*

## ValueError，*233*

## var 关键字 (JavaScript)，*19*
- 使用 var 声明变量，*25*

## JavaScript 中的变量提升，*25*

## 变量
- 赋值，使用布尔运算符，*27*
- 在 JavaScript 中使用 let 或 var 声明，*25*
- JavaScript 和 Python 中的变量名，*15*
- 在元组解包时切换变量，*40*

## pandas 中的视图与副本，*227*

## 小提琴图，*298*
- 使用 Plotly JavaScript，*361*

## 虚拟环境，*4*

## W

## Web APIs
- 使用库访问，*129-134*
  - Google 电子表格，*130-132*
  - 使用 Tweepy 调用 Twitter API，*132-134*
- 使用 Python 消费来自 Web APIs 的数据，*124-129*
  - 使用 Requests 消费 RESTful API，*126-128*

## Web 浏览器
- 控制台，用于尝试 JavaScript 代码，*13*
- 开发者工具，*80, 84*
- 浏览器中的 JavaScript，*12*

## Web 开发 (webdev)，*79, 498*
- 构建网页，*84-92*
  - CSS，*89-91*
  - 数据，*92*
  - HTML 骨架，*85*
  - JavaScript，*91*
  - 标记内容，*87-89*
  - 使用 HTTP 提供页面，*84*
- Chrome 开发者工具，*92-94*
- 使用 Flex 定位和调整网页容器大小，*98-105*
- 可缩放矢量图形，*105-118*
- 单页应用程序，*80*
- 工具，*80-84*
  - 带有开发者工具的浏览器，*84*
  - 关于 IDE、框架和工具的迷思，*82*
  - 终端或命令提示符，*84*
  - 文本编辑器，*83*
- 带有占位符的基本网页，*95-98*
- 本书的网页，*xix*

## 网页
- 构建 (参见 Web 开发)
- 抓取数据时缓存网页，*143*

## Web 演示文稿，*341-369*
- 使用 Plotly 进行图表制作，*345-356*
  - 添加自定义控件，*354-356*
  - 基本图表，*346*
  - 使用 Plotly 制图，*349-354*
  - Plotly Express，*347*
  - Plotly graph-objects，*348*
- 使用 Plotly 的原生 JavaScript 图表，*359-364*



使用 Matplotlib 创建静态图表，341-345
    适配屏幕尺寸，344
    使用远程图像或资源，345
使用 Plotly 将图表从笔记本转移到网页
    357-359
使用 JavaScript 和 HTML 的用户驱动型 Plotly
    365-369

WebGL 上下文，89, 104, 104
Python 与 JavaScript 中的空格对比，23
Wikidata，164
使用来自 Wikipedia 的数据，135

Windows 系统
    启动和运行 MongoDB，7
    安装 Anaconda，4
    安装 SQLite，7
文本编辑器中的多窗口/窗格/标签页，83

Wing Python IDE，9

with 语句（Python），55, 70

with 语句作为上下文管理器，打开文件，33
封装库，129

## X

为条形图设置 x 轴的定义域和范围，419

xlrd 模块（Python），202
XML，124
XML-RPC，125
xpath，136

    获取 Wikidata 属性的 xpath，166
    获取用于网络爬虫目标的 xpath，173
    使用 xpath 定位 HTML，153-158
        使用相对 xpath 进行选择，157
        使用 Scrapy shell 测试 xpath，154

## Z

zeros 方法（NumPy），186

## 关于作者

**基兰·戴尔**是一名经验丰富的程序员、前研究科学家、业余黑客、独立研究者、偶尔的企业家、越野跑者，也是一位不断进步的爵士钢琴家。在担任研究科学家的十五年左右时间里，他编写了大量代码，学习了许多库，并最终钟情于一些特定的工具。如今，他发现 Python、JavaScript 以及一点点 C++ 对于解决大多数问题大有帮助。他专注于快速原型设计和可行性研究，倾向于算法思维，但也乐于仅仅构建一些很酷的东西。

## 版权页

《Data Visualization with Python and JavaScript》封面的动物是蓝带蜂（*Amegilla cingulata*）、兰花蜂（属于 *Euglossini* 族）和蓝色木蜂（*Xylocopa caerulea*）。蜜蜂对农业至关重要，因为它们在收集花粉和花蜜的同时，也为农作物和其他开花植物授粉。

蓝带蜂原产于澳大利亚，栖息地包括林地、石楠地和城市地区。顾名思义，其显著的身体特征是腹部上的虹彩蓝色条纹：雄性有五条，雌性有四条。这些蜜蜂进行所谓的“震动授粉”，即利用振动抖落花粉。该物种可以每秒高达 350 次的频率振动花朵。包括番茄在内的许多植物通过这种方式授粉效率最高。

兰花蜂是一种色彩鲜艳的昆虫，发现于中南美洲的雨林中。它们具有闪亮的金属光泽，颜色包括鲜艳的绿色、蓝色、金色、紫色和红色。它们的长舌头几乎是身体长度的两倍。雄性兰花蜂的腿上有特化的小凹槽，用于收集和储存芳香化合物，之后（可能在求偶展示时）再释放出来。几种兰花将其花粉藏在一个特定的位置，并用一种能吸引雄性兰花蜂的气味做标记，因此完全依赖该物种进行授粉。

蓝色木蜂是一种大型昆虫（平均长度 0.91 英寸），覆盖着浅蓝色的毛发。它广泛分布于东南亚、印度和中国。它们之所以得名，是因为几乎所有种类都在枯木、竹子或人造结构的木材中筑巢。它们通过振动身体并用下颚刮擦木头来钻孔（然而，木蜂以花蜜为食；它们钻过的木头是被丢弃的）。它们是独居的，因此不形成大型群体，但也可能有几只个体在同一区域筑巢。

封面插图由凯伦·蒙哥马利（Karen Montgomery）根据《Insects Abroad》中的一幅古董线稿创作。封面字体为 Gilroy Semibold 和 Guardian Sans。正文字体为 Adobe Minion Pro；标题字体为 Adobe Myriad Condensed；代码字体为 Dalton Maag 的 Ubuntu Mono。

## O'REILLY®

向专家学习，让自己成为专家。

- 图书 | 在线直播课程
- 即时解答 | 虚拟活动
- 视频 | 交互式学习

访问 oreilly.com 开始学习。
