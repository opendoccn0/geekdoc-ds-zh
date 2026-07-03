#  数据可视化工具包：JavaScript、Rails 和 Postgres 数据与地理空间信息呈现指南




## 关于本书

EPUB 是一种开放的、行业标准的电子书格式。然而，不同阅读设备和应用程序对 EPUB 及其诸多功能的支持程度各异。请使用您的设备或应用程序设置，按照您的喜好自定义呈现方式。您可以自定义的设置通常包括字体、字体大小、单列或双列显示、横向或纵向模式，以及可以通过点击或轻触放大的插图。有关阅读设备或应用程序设置和功能的更多信息，请访问设备制造商的网站。

许多章节包含编程代码或配置示例。为了优化这些元素的呈现，请在单列、横向模式下查看电子书，并将字体大小调整至最小设置。除了以可重排文本格式呈现代码和配置外，我们还包含了模拟纸质书呈现效果的代码图像；因此，在可重排格式可能会影响代码列表呈现效果的地方，您将看到一个“点击此处查看代码图像”的链接。点击该链接即可查看与印刷版一致的代码图像。要返回之前查看的页面，请点击设备或应用程序上的“返回”按钮。

献给我的孩子们。永远不要停止探索和提问（即使这让我精疲力竭）。

## 前言

早在 2005 年，我就向 Addison-Wesley 提出了创建 *Professional Ruby Series*（专业 Ruby 系列）的想法。为了写这篇前言，我翻出了最初的提案，查看了我当时设想的未来系列丛书清单。哇，真是次深刻的回顾。在十几个想法中，只有一个成为了现实，那就是我的老朋友 Russ Olsen 写的极出色的 *Design Patterns in Ruby*。其他的完全没有见到天日，包括 *Extending Rails into the Enterprise*、*Behavior Driven Development in Ruby*、*Software Testing with Ruby* 以及 *AJAX on Rails*。

好吧，我承认其中一些想法确实有点糟糕。然而，其中一个绝对不糟糕，而且我从一开始就一直期待着它：*Processing and Displaying Data in Ruby*。原因是作为系列编辑，我的重要工作之一就是确保我们出版能够经受时间考验的书籍。考虑到技术变革的加速，这并非易事。但我绝对知道，收集、转换和智能展示数据的需求是计算领域一个永恒的问题。我确信，如果我们出版一本涵盖该主题的优秀书籍，它将填补市场上的一个重要空白，并且年复一年地畅销。

几年后，当我带领一个团队在巴克莱银行 (Barclays Bank) 使用 Ruby 领域特定语言处理数 TB 的信用卡交易记录时，这种需求依然明显。我在 Hashrocket 的许多客户中也发现了这种需求，在我之后创办的每家创业公司中同样如此。

事实是，我们的世界正被数据系统性地淹没。且不论大多数应用中正常的领域数据集，真正爆炸式增长的是事件数据和时间序列日志。不仅如此，即将到来的物联网 (IoT) 革命将极大地增加我们需要处理的信息量，可能增加好几个数量级。这意味着越来越多的人将被要求通过转换和可视化数据，以一种利益相关者能够理解的方式，参与到对这些数据的解析中。

换句话说，我为了这本书已经等了十多年，简直无法再等了！幸运的是，Barrett Clark 让这次等待变得值得。他拥有超过十年的 Ruby on Rails 经验，他知识的深度在文字中得到了充分体现，我很高兴地告诉大家，他的写作清晰、简洁且自信。书中还提供了三个（没错，三个）示例应用程序来提取案例——我相信对于编程新手来说，如此丰富的可运行代码将成为他们自己项目的绝佳起点。

虽然这不是系列丛书中最厚的一本，但它覆盖的范围非常广。刚看到大纲时，我其实有点担心它涵盖的内容*过多*。但它奏效了，当我阅读原稿时，我明白了原因。Barrett 在他的日常工作中已经实践这些技术很多年了——Postgres、D3、GIS，全部涵盖！书中的知识并非仅仅从参考资料和博客文章中拼凑而成，而是来自真实世界的实战经验。

最棒的是，这本书*流畅*。就像我对系列丛书的贡献 *The Rails Way* 一样，Barrett 努力使这本书从头到尾具有可读性。每一章都建立在前一章的基础上，因此当你读完它时，你可以直接去应聘一份高薪的数据专家工作！好吧，效果因人而异，但你以为我在开玩笑吗？别告诉任何人，我在 1996 年读完 *Java in 21 Days* 之后，就得到了我的第一份专业 Java 程序员工作！

如果你尝试了，请告诉我。另外，如果你认识谁能写我清单上的其他系列书籍，尤其是 *Domain Specific Languages in Ruby*，请告诉我。那将是非常史诗级的！

Obie Fernandez

我热爱数据。

我花了好几年时间处理许多不同类型的数据。有时你控制数据收集，有时你必须搜寻需要的数据。有时数据整洁有序，有时则需要大量工作来清理。

数据对我而言有趣的地方在于，每个项目都不同。为了让它们的故事栩栩如生，每个项目对你的要求各异。在制作这些可视化图表时，我意识到需要运用多少不同的技能和技术。不过，所有这些都指向一个单一的目标——拨开杂讯，让数据自己说话。

这就是本书的主旨——赋予数据声音。

## 目标读者

本书专注于从 Web 开发者的角度来看待数据。更具体地说，我将从开发 Ruby on Rails 应用的开发者的角度来阐述。

本书将使用以下语言和工具：
- Ruby on Rails (Rails 4.2.6)
- jQuery
- D3.js
- Leaflet.js
- PostgreSQL
- PostGIS

如果你对列表中的某一项甚至全部都不太熟悉，请不要担心。我会引导你完成整个过程，直到本书结束时，你会对它们都感到得心应手。

## 组织结构

我的写作意图是让每一章都建立在前一章的基础上。你可以在“结构与内容”部分看到章节和段落是如何划分的。对于希望从头到尾线性阅读本书的读者，我的目标是让你在读完后感觉在处理数据（包括地理空间数据）方面拥有了坚实的基础。

你也可以从“想要实现某个功能”的角度来阅读本书。在这种情况下，你可以通过索引来查找你需要的内容。你也可以参考“本书之书”。欢迎浏览并尝试运行源代码 (https://github.com/DataVizToolkit)。

## 结构与内容

本书分为三个部分。在第一部分“ActiveRecord 和 D3”中，我们使用 ActiveRecord 检索数据，以实现几种不同类型的图表。该部分包括以下章节：

- 第 1 章：D3 和 Rails——第一章将为你介绍技术栈，引导你完成导入数据的思考过程和步骤，并向你展示如何使用 D3 构建饼图。
- 第 2 章：使用 ActiveRecord 和 D3 转换数据——本章将重新探讨饼图以...
- 第 3 章：处理时间序列数据——本章将研究历史天气读数，并向你展示如何构建一个交互式多线图，显示某个气象站一年的最高和最低温度。
- 第 4 章：处理大型数据集——本章讨论如何处理大型数据文件，如何对 Ruby 和 SQL 进行基准测试，以及我们可以进行哪些优化来提升性能。

第二部分“在 Rails 中使用 SQL”将更加侧重于 SQL。我们将使用窗口函数、子查询和通用表表达式 (CTE) 来检索数据：

- 第 5 章：窗口函数、子查询和通用表表达式——本章开始讨论在 Rails 应用中如何以及何时使用原生 SQL。
- 第 6 章：弦图 (Chord Diagram)——在本章中，我们为航班起飞创建一个新应用，并构建一个弦图来观察 1999 年美国航空 (AA) 航班的起讫城市对。
- 第 7 章：Postgres 中的时间序列聚合——在本章中，我们将航班起飞数据从事务性数据转换为时间序列数据，以构建时间轴图。
- 第 8 章：使用独立的报表数据库——本章讨论如何为报表数据库使用独立的数据库或数据库模式 (Schema)。

在第三部分“地理空间 Rails”中，我们将使用 PostGIS 探讨数据的地理空间方面。我们将绘制带有标记的地图，导入 shapefile 文件，并查询地理数据。

- 第 9 章：在 Rails 中处理地理空间数据——在本章中，你将学习地理空间概念，并开始通过地理空间 SQL 查询的视角观察地理数据。
- 第 10 章：使用 Leaflet 和 Rails 制作地图——在本章中，我们使用 Leaflet 为所有三个应用程序添加地图。
- 第 11 章：查询地理空间数据——在本章中，我们将进一步讨论地理空间 SQL 查询，我将探讨“Rails 方式”和原生 SQL 方式，为你提供两种选择，以便你选择最适合的一种。

附录包括以下内容：

- 附录 A：Ruby 和 Rails 安装
- 附录 B：Postgres 简述
- 附录 C：SQL 连接

## 补充材料

在本书的学习过程中，我们将构建三个 Rails 应用程序。源代码已提供，以便你验证学习进度是否正确。应用程序划分如下：

### 马里兰州住宅销售 (Maryland Residential Sales)

第一个应用是 `residential_sales`。它分析马里兰州最近的房地产数据。该仓库可在 GitHub 上获取：https://github.com/DataVizToolkit/residential_sales。

- 第 1 章：D3 和 Rails
  - 初始设置
  - 导入住宅销售数据
  - 绘制饼图
- 第 2 章：使用 ActiveRecord 和 D3 转换数据



## 清晰的标签和悬停效果
- 您可以发挥作用
- 条形图
- 散点图
- 散点图回顾
- 箱线图

## 第5章：窗口函数、子查询和公用表表达式
- 带抵押贷款支付的散点图
- `row_number()` 窗口函数在控制台中使用（不在应用中）
- 导入邮政编码 shapefile 并绘制邮政编码图
- 等值线图

## 第10章：使用 Leaflet 和 Rails 制作地图

## 第11章：查询地理空间数据
- 边界框在控制台中使用（不在应用中）
- 某点附近的物品在控制台中查询（不在应用中）
- 距离计算在控制台中进行（不在应用中）

# NOAA 气象读数
第二个应用是天气。它查看来自 NOAA 的历史气象站读数。该仓库可在 GitHub 上获取，地址为 https://github.com/DataVizToolkit/weather。

## 第3章：处理时间序列数据
- 初始设置
- 气象读数 + 气象站导入
- 折线图
- [第3章] 调整 1
- [第3章] 调整 2
- [第3章] 调整 3
- [第3章] 调整 4
- [第3章] 调整 5

## 第4章：处理大型数据集
- 通过 HTTP 导入大文件
- 基准测试
- WeatherReading 模型中的作用域
- 添加 WeatherReading 索引
- `lead()` 窗口函数在控制台中使用（不在应用中）
- 子查询、公用表表达式在控制台中使用（不在应用中）
- 公用表表达式 + 热力图

## 第5章：窗口函数、子查询和公用表表达式

## 第10章：使用 Leaflet 和 Rails 制作地图
- 气象站地图

# 航班离港
第三个应用是离港。它查看历史航班离港数据。该仓库可在 GitHub 上获取，地址为 https://github.com/DataVizToolkit/departures。

## 第6章：弦图
- 初始设置
- 导入机场和航空公司
- 导入航班离港数据
- 为离港数据添加外键
- 弦图 · 不相交互质图表多面体图

## 第7章：Postgres 中的时间序列聚合
- 时间轴
- 精美时间轴

## 第8章：使用单独的报告数据库
- 创建报告模式
- Scenic gem 和物化视图
- 批量插入到报告模式中的表

## 第9章：在 Rails 中处理地理空间数据
- 为离港应用添加 PostGIS
- Shapefile 导入和 upsert 机场数据

## 第10章：使用 Leaflet 和 Rails 制作地图
- 加利福尼亚机场地图
- 机场标记聚类
- 从 CEC 到 BLH 的航班路径

## 约定
本书中的代码以`等宽字体`显示。对于页面宽度过长的代码行，使用代码续行符（$\hookrightarrow$）标记该行的延续部分。

> 在 [informit.com](https://informit.com) 注册您的 *Data Visualization Toolkit* 副本，以便在有下载、更新和勘误时方便获取。要开始注册流程，请访问 [informit.com/register](https://informit.com/register)，登录或创建账户。输入产品 ISBN（9780134464435）并点击提交。流程完成后，您可以在"已注册产品"下找到任何可用的 bonus 内容。

## 致谢
这本书的封面署着我的名字，但有那么多人直接或间接地帮助了我。这是我多年来用 Ruby 和数据所做的大部分事情的集合。有少数几个人对我成为今天的程序员尤为关键。

首先，我感谢我的妻子 Allison 给予我的爱和支持。我常常被我试图解决的任何问题分散注意力。谢谢你包容我，在我写这本书以及忍受出差和参加会议时如此耐心。

许多年前我是一名 QA 分析师。两位女同事建议我成为程序员。我认为那太难了，我不可能做到。感谢 Paula Reidy 和 Cynthia Belknap 最初的鼓励。

我 eventually 开始写更多的脚本，然后我开始制作网站。一件事引出另一件事，我接触到了 Ruby。感谢 Pete Sharum 向我展示了改变我人生的 Dave Thomas 的书（*Agile Web Development with Rails*）。我们曾两次成为同事，也已经是多年的朋友。谢谢你在我写这本书时充当我的"共鸣板"，并帮助审阅。

我很幸运有一些很棒的经理，他们给我学习的空间，并把他们的业务托付给我的代码。我特别感谢 Curtis Summers 在我还不懂 GIS 时大胆启用我，并带我进入这个精彩的世界。感谢 Mark McSpadden 在我写这本书时如此理解。

这本书源于我在 2015 年亚特兰大 RailsConf 上的一次演讲。Debra Williams Cauley 当时在观众席中，之后向我走来。谢谢你在场并邀请我承担这个项目。在那次 RailsConf 上，我结识了几位新朋友，他们丰富了我的生活。始于 Nadia Odunayo 回复了一条 tweet，问是否有人想跑步。谢谢你成为我的朋友，并对我演讲和这本书给予如此精彩的反馈。

说到反馈，有几个人帮助确保我的想法言之有理，文字通顺连贯。感谢 Mary Katherine McKenzie 为这个项目带来你的活力和视角。感谢 Chris Zahn 的统计学知识和编辑流程。感谢 Joe Merante 反复检查我的代码。还要感谢 Tiffany Peon 的反馈，以及提出精彩的澄清问题。

当我写到 GIS 部分时，我联系了 Emma Grasmeder 和 Julian Simioni，以确保基础的 GIS 概念是可靠的。感谢你们不仅检查了概念，还帮助让章节更加流畅。

## 关于作者
**Barrett Clark** 拥有近 20 年的软件开发经验。他在 AOL 工作时开始编写 Perl、PHP 和 TCL。有一天，一位朋友兼同事向他展示了 Ruby，一切都变了。十年后，他仍在编写（并热爱）Ruby。

Barrett 在 Geoforce 公司工作时学会了 PostGIS，这是一家做资产追踪的公司。他目前在 Sabre Labs 工作，试图在旅游行业做出有意义的改变。

Barrett 热爱 Ruby 社区，并努力回馈社区。他是会议演讲者、导师和读书俱乐部参与者。

当 Barrett 不写代码或不阅读关于写代码的内容时，他喜欢跑步和做饭。他生活在北德克萨斯，与妻子、两个十几岁的男孩和一只黄色拉布拉多犬同住。

# 第一部分：ActiveRecord 和 D3
数据无处不在。你能看到它吗？

你的应用和服务器中蕴藏着大量数据。了解某事发生的频率可能是无价的。查看某事发生次数的差异可以帮助你优化流程或节省库存成本。

数据无处不在，如果你不关注它，你就在错过机会。

# 第1章. D3 生成与 Rails
你的 Rails 应用产生大量数据，可能也包含大量数据。我希望能够识别和分析这些数据，并能够快速看到它在说什么——我也想教你如何做到这一点。

在深入这些之前，让我们先退一步，看看 Rails 应用中的各个组成部分。这些是你工具箱中的工具，用于将数据转化为有意义的信息。有三个关键方面需要关注，所以也许这更像是一个三环马戏团，至少有时如此。

## 你的工具箱——三环马戏团
三个关键方面涉及以下技术：
- 存储和查询数据的数据库（PostgreSQL）
- 代理请求的应用服务器（Rails）
- JavaScript 图表库（D3）

## 数据库
Rails 在本地机器上开发的默认数据库是 SQLite，但这不是你会在生产环境中使用的数据库。我倾向于在生产环境中以及在我机器上进行开发时都使用 PostgreSQL。幸运的是，你可以在创建 Rails 应用时指定要使用的数据库。

###脓为什么使用 PostgreSQL？

**注意**：原文此处有"###脓"字样，似乎是乱码，保留原样。

PostgreSQL，或称 Postgres，是一个健壮的开源关系型数据库。它拥有灵活的数据类型，包括 JSON、DATERANGE 和 ARRAY（仅举几例），以及更标准的 CHARACTER VARYING (VARCHAR)、INTEGER 等，使你能够轻松灵活地存储数据。

Postgres 具有高级功能，如窗口函数、事务、PL/pgSQL（SQL 过程语言）和继承（是的，就像你在面向对象编程中有的一样，但用于表定义）。这些帮助你向数据提出有趣而复杂的问题。

作为开源软件，Postgres 有一个用户社区为其添加功能、调试和普遍改进数据库。因此，Postgres 可以方便地通过社区创建的扩展进行扩展，例如用于地理空间数据的 PostGIS、用于键值对的 HSTORE，以及用于连接其他数据库的 DBLINK 或 postgres_fdw。我们在[第三部分，"地理空间 Rails。"](http://example.com)中更具体地讨论扩展和 PostGIS。

Postgres 易于安装。它是 Heroku 使用的默认数据库，Amazon 也在 RDS 中提供 Postgres。

我可以继续更多地讲述 Postgres 的伟大之处。它是一个出色的数据库，我真的很喜欢使用它。事实上，如果你在你选择的搜索引擎中输入"postgres is amazing"，你会发现很多来自其他同样对 Postgres 感到兴奋的人的推文和博客文章，谈论他们刚刚发现或继续发现在工作中有价值的一些小知识点。

### 数据库替代品
本书将重点介绍 Postgres，但当然还有其他数据库。很多人使用 MySQL。较大的公司可能使用 Oracle 或 SQL Server。我曾将 Rails 与 MySQL、SQL Server、Sybase 以及当然的 Postgres 一起使用过。



此外还有非关系型数据库，被昵称为 *noSQL*，例如 MongoDB、Cassandra 和 Redis 等。

## 应用服务器

编写 Web 应用有很多种方法。我个人很喜欢 Rails 这项技术及其社区。

## 为什么选择 Rails？

好吧，我承认这里面包含相当多的主观因素。我从 2007 年就开始使用 Ruby 和 Ruby on Rails，因此我对它感到非常舒适。

Rails 是一个能为程序员提供大量助手和便利的框架。一旦你理解了其约定，就可以快速地搭建并运行一个应用。此外，使用 ActiveRecord 迁移（migrations）维护数据库也非常方便。

Ruby 是一门令人愉悦的语言。它的创建初衷就是为了开发者的快乐。我认为整体而言，Ruby 社区非常出色。

通过 Ruby 和 Rails，你可以编写能够揭示开发者意图的表达力强的代码。它没有太多的样板代码，而且不是一种编译语言。这种语言不会阻碍开发者的思路，使他们能够更轻松地解决问题。

## 应用服务器的替代方案

还有很多其他语言。它们各有优劣。Ruby 不是最快的语言，编译语言会更快。Ruby 也没有强大的并发模型。

Java 是工业界的主力军。Clojure 和 Scala 运行在 JVM 上。Go、Rust 和 Elixir 是目前出现的一些相对较新的语言。它们都很有趣，我建议你在某个时间点去了解一下。

## 图表库

我非常热爱 Mike Bostock 为 D3 所做以及持续在做的工作。

## 为什么选择 D3？

D3 是一个极其强大的 JavaScript 库，用于创建可缩放矢量图形（SVG）。这是一个专业术语，意味着你可以绘制形状，且它们在缩放时不会失真。D3 使你能够绘制任何你能想象到的数据可视化图表。你不会被局限在少数几种内置的图表类型中。

它的文档非常出色。D3 网站上有数百个示例，在博客和 Stack Overflow 上还有更多。这使得寻找灵感以及学习如何创建自己的可视化图表变得非常容易。

## 图表库的替代方案

如果你在寻找更简单或不同的方案，还有其他库可用。NVD3 构建在 D3 之上。Google Charts、Chart.js、Highcharts 以及许多其他应用程序和库也能制作精美的图表。这些选项倾向于提供一套特定的可创建图表。这与 D3 不同，在 D3 中除了制作图表，你还可以绘制形状。

## 马里兰州住宅销售应用

我们的第一个应用处理的是马里兰州的住宅房屋销售数据。我们将搭建一个标准的 Rails 应用，并使用 Postgres 作为数据库。我们使用以下命令来完成：

`rails new residential_sales --skip-bundle -d postgresql`

关于我如何搭建 Rails 应用的详细步骤可以在 [附录 A，“Ruby 和 Rails 安装”](https://example.com) 中找到。关于如何在你的电脑（或主机服务器）上安装 Postgres 的详细步骤可以在 [附录 B，“Postgres 简述”](https://example.com) 中找到。

本书中的所有数据均可从 Data.gov 免费获取。该数据集可以在 [http://catalog.data.gov/dataset/maryland-total-residential-sales-pfa-2012-zipcode-00dc0](http://catalog.data.gov/dataset/maryland-total-residential-sales-pfa-2012-zipcode-00dc0) 或马里兰州开放数据门户 [https://data.maryland.gov/d/ag7x-nwtv](https://data.maryland.gov/d/ag7x-nwtv) 找到。下载 CSV 文件。你也可以使用 cURL 直接从命令行下载：

`curl -o data.csv https://data.maryland.gov/api/views/ag7x-nwtv/rows.csv?accessType=DOWNLOAD`

> **代码检查点**
> 要查看此阶段的代码，请访问 [https://github.com/DataVizToolkit/residential_sales/tree/ch01.1.](https://github.com/DataVizToolkit/residential_sales/tree/ch01.1.)

## 评估数据

获得干净的数据是很罕见的。查看文件以确认以下内容：

- 数据的格式是什么？
- 如果你下载的是 CSV 文件，数据真的是以逗号分隔的吗？
- 如果文件是 JSON，我通常会尝试对文件进行美化（prettify）。这使得查看数据更容易，同时还能告诉你 JSON 是否有效。命令行工具 `jq` 非常适合此操作。
- 字段和数据类型是什么？
- 是否有任何字段包含多项数据？
- 如果你有开始和结束日期，考虑利用 `DATE-RANGE` 数据类型。你可以使用为该数据优化的索引来索引 `DATERANGE` 和 `TSRANGE` 字段，并且还有特殊的搜索运算符，可以根据你的日期或时间需求轻松找到正确的记录。
- 如果你有地理数据（经度和纬度），思考你是否需要进行地理查询。如果是，计划使用 PostGIS。这可能会影响你的托管选择。
- 是否有任何字段包含需要清洗的数据？

作为一项原则，我通常避免对数据进行大幅修改。我希望我的数据尽可能地镜像原始来源。然而，一个字段可能包含多项信息，或者有时格式不正确，因此需要微调以清理数据。例如，以零开头的邮政编码如果被存储或导出为数字，会丢失前导零。金额可能带有美元符号，而我们不想将其存储在数据中。在这些情况下，你并没有改变数据的含义，也没有创建新东西。

让数据保持原样。如果你需要对其进行补充，有时你可能需要将多个来源绑定在一起，请尝试让每个来源拥有自己的声音（数据库表）。

## 数据字段

有时你会得到一份定义数据集字段的数据字典。在马里兰州住宅销售数据中我们没有数据字典，所以我们需要创建一份。表 1.1 列出了 CSV 文件中的标题，并为数据分配了数据类型。Ruby 的 `Float` 数据类型在 Postgres 中表示为 `Double Precision`。Ruby 的 `String` 数据类型在 Postgres 中表示为 `Character Varying`。

**表 1.1 马里兰州住宅销售数据字典**

| 字段 | 数据类型 |
| :--- | :--- |
| Year | Integer |
| Geo Code | Character Varying |
| Jurisdictions | Character Varying |
| Zipcode | Character Varying |
| Tot_Sales | Integer |
| MedianValue | Double Precision |
| MeanValue | Double Precision |
| Sales_insidePFA | Double Precision |
| MedVal_inPFA | Double Precision |
| MeanValue_inPFA | Double Precision |
| Sales_OutPFA | Integer |
| MedVal_OutPFA | Double Precision |
| Zip Code (Geocoded) | Character Varying |

观察数据字典和数据，我发现有几处需要整理。字段名称不一致。此外，我更倾向于数据库字段名称全部使用小写。

使用小写、蛇形命名法（snake-cased）的字段名称是符合惯例的。蛇形命名法意味着由多个单词组成的字段名用下划线分隔，例如 `geo_code`。这使我们能够将全大写的关键字与字段名区分开来。你可以在以下原始 SQL 查询中看到一个惯例示例：

```sql
SELECT field, another_field FROM some_table;
```

我们还有一些需要稍微清理的数据。我们不需要美元符号，所以需要将其剔除。`Zipcode` 字段中的数据看起来不错。务必记得检查这些字段。邮政编码有时会被当作数值数据处理，一旦发生这种情况，东部地区的邮政编码前导零就会丢失。

最后一个字段看起来是一个复合字段。该字段包含四个不同的数据片段。我们已经有了邮政编码字段，所以不需要再次添加。我们还知道这些都是马里兰州的邮政编码。因此，我们只需要抓取纬度和经度，并将它们存储在各自的（独立）字段中。

## 修改后的数据字典

现在我们准备好思考如何将数据导入 Rails 应用了。表 1.2 显示了我们要创建的字段的数据字典。我同时列出了 Postgres 数据类型和 Ruby 数据类型，因为我们即将创建数据库迁移。

**表 1.2 马里兰州住宅销售数据字典（修订版）**

| 字段 | Postgres 数据类型 | Ruby 数据类型 |
| :--- | :--- | :--- |
| year | Integer | Integer |
| geo_code | Character Varying | String |
| jurisdiction | Character Varying | String |
| zipcode | Character Varying | String |
| total_sales | Integer | Integer |
| median_value | Double Precision | Float |
| mean_value | Double Precision | Float |
| sales_inside_pfa | Double Precision | Float |
| median_value_in_pfa | Double Precision | Float |
| mean_value_in_pfa | Double Precision | Float |
| sales_outside_pfa | Integer | Integer |
| median_value_out_pfa | Double Precision | Float |
| mean_value_out_pfa | Character Varying | String |
| latitude | Double Precision | Float |
| longitude | Double Precision | Float |

ActiveRecord 迁移会将 `String` 转换为 `Character Varying`，将 `Float` 转换为 `Double Precision`。

## 迁移

既然我们知道了如何处理数据，就可以生成迁移并编写导入流程了。你可以在附录 A，“Ruby 和 Rails 安装”中找到创建 Rails 应用的步骤。

```bash
rails generate model sales_figure \
  year:integer geo_code:string jurisdiction:string \
  zipcode:string total_sales:integer median_value:float \
  mean_value:float sales_inside_pfa:integer \
  median_value_in_pfa:float mean_value_in_pfa:float \
  sales_outside_pfa:integer median_value_out_pfa:float \
  mean_value_out_pfa:float latitude:float longitude:float
```

该命令中每行末尾的反斜杠是我们告诉 Unix 命令行该命令在下一行继续的方式。

每当我初次运行生成器时，通常会在末尾加上 `--pretend` 开关，这样我就可以看到它认为需要创建什么，以及是否会产生任何错误。如果你是 Rails 新手，请

查看创建的文件。准备好创建表后，你可以使用 `bundle exec rake db:migrate` 来运行数据库迁移。

## 自定义 Rake 任务

Rake 是一个 Ruby 构建工具。它可以帮助我们简化繁琐或重复的任务。你可以在任何 Ruby 项目中使用 rake，Rails 也附带了一些可用的任务。你也可以编写自己的 rake 任务。

我喜欢在 `db:seed` 命名空间中创建用于导入数据的 rake 任务，例如 `db:seed:import_foo`。这是一个将从该文件加载（播种）数据到数据库的操作，因此对我来说，将其放在 `db:seed` 命名空间中是合理的。

以下行展示了创建新 rake 任务骨架的生成器命令。

点击此处查看代码图片

```
rails generate task seed import_maryland_residential_sales
```

这将在 `lib/tasks/seeds.rake` 添加一个文件，并在 seed 命名空间中给你一个任务，但我们希望它嵌套在 db 命名空间内。我们需要手动更新新的 rake 任务。你可以在以下代码片段中看到更新后的代码。

点击此处查看代码图片

```
namespace :db do
  namespace :seed do
    desc "TODO"
    task import_maryland_residential_sales: :environment do
    end
  end
end
```

## 编写 ETL

ETL 代表提取、转换、加载。在这种情况下，我们有一个文件，所以数据已经被提取了。我们需要转换数据，以清理它，正如我们在本节前面所确定的那样，然后我们需要将其加载到数据库中。[清单 1.1](#) 展示了导入马里兰州住宅销售数据的完整 rake 任务。

我喜欢 Avdi Grimm 在 *Confident Ruby* 中倡导的进行类型检查和错误处理的方式。我们不想意外地将无效值强制转换为 0，就像我们调用 `to_i` 时会发生的那样，因此我们使用 `Kernel#Integer`。这样，当数据无效时我们会得到一个异常，然后我们可以从中找出处理方法，而不是意外地加载错误数据而不知情。这是一个痛苦的教训。

你还会注意到，这期望在 `db/data_files` 目录中有一个文件，你现在可以创建这个目录并将 CSV 文件移动进去。如果数据文件太大，或者你不想将其存储在仓库中，你也可以将其存储在 S3 中或从原始源流式传输。我将在 [第 4 章，“处理大型数据集”](#) 中更详细地讨论这种策略。

还要注意的是，转换逻辑都不在 `SalesFigure` 模型中。这不是应用程序将依赖的业务逻辑。没有必要用它来使对象模型变得混乱。

## 清单 1.1 完成的马里兰州住宅销售导入 Rake 任务

```
require 'csv'
namespace :db do
  namespace :seed do
    desc "Import Maryland Residential Sales CSV"
    task :import_maryland_residential_sales => :environment do
      def float(string)
        return nil if string.nil?
        Float(string.sub(/\$/, ''))
      end

      filename = File.join(Rails.root, 'db', 'data_files', 'data.csv')
      CSV.foreach(filename, :headers => true) do |row|
        puts $. if $. % 10000 == 0
        regex = /.*(\d{2}\.\d*), (-\d{2}\.\d*).*/
        latlng = row['Zip Code (Geocoded)'].match(regex)
        values = {
          :year => row['Year'],
          :geo_code => row['Geo Code'],
          :jurisdiction => row['Jurisdictions'],
          :zipcode => row['Zipcode'],
          :total_sales => Integer(row['Tot_Sales']),
          :median_value => float(row['MedianValue']),
          :mean_value => float(row['MeanValue']),
          :sales_inside_pfa => row['Sales_insidePFA'],
          :median_value_in_pfa => float(row['MedVal_inPFA']),
          :mean_value_in_pfa => float(row['MeanVal_inPFA']),
          :sales_outside_pfa => float(row['Sales_OutPFA']),
          :median_value_out_pfa => float(row['MedVal_OutPFA']),
          :mean_value_out_pfa => float(row['MeanVal_OutPFA']),
          :latitude => float(latlng[1]),
          :longitude => float(latlng[2])
        }
        SalesFigure.create(values)
      end
    end
  end
end
```

不要害怕正则表达式或匹配。以下是它的工作原理。

```
>> zipcoded = "Maryland 21502 (39.64, -78.77)"
=> "Maryland 21502 (39.64, -78.77)"
>> latlng = zipcoded.match(/.*(\d{2}\.\d*), (-\d{2}\.\d*).*/)
=> #<MatchData "Maryland 21502 (39.64, -78.77)" 1:"39.64" 2:"-78.77">
>> latlng[1]
=> "39.64"
```

在正则表达式中，我们创建了两个缓冲区，一个用于纬度，一个用于经度。匹配只是在字符串中查找该模式。如果找到该模式，它会返回匹配结果并暴露缓冲区（1、2、3... n）。你通过缓冲区编号访问这些缓冲区。纬度在第一个缓冲区中，所以是 `latlng[1]`。正则表达式解析的完整字符串在 `latlng[0]` 中可用。

现在从命令行运行该任务：

```
bundle exec rake db:seed:import_maryland_residential_sales
```

可见性是件好事。查看任何自动生成的日志。我首先喜欢确保没有错误。我也喜欢查看执行了什么。例如，我喜欢查看 ActiveRecord 生成了什么 SQL 以及执行花了多长时间。对于任何 Web 请求，你可以看到总响应时间，以及请求每个组件所花的时间。数据库和视图生成时间都已分开显示，总请求时间也会被记录。

你也可以记录自己的输出。在 Rails 应用中，你可以使用 `Rails.logger` 命令记录到 Rails 日志文件。使用 puts 会打印到 STDOUT 而不是日志文件。这在本地开发中很有好处，但当你部署到 Heroku 并运行任务时，你将无法看到它。在 http://guides.rubyonrails.org/debugging_rails_applications.html 了解更多信息。

## 导入数据的其他方式

使用 ActiveRecord 逐条记录导入文件很方便，但资源消耗也很大。

你也可以使用 Postgres 的 `COPY` 或 `\copy` 命令。这可以批量导入数据，因此数据需要是干净的，并且与目标表具有相同的字段。你可能需要创建一个适合导入的数据文件版本。

请注意，`COPY` 和 `\copy` 是不同的。根据 Postgres 文档：

`COPY` 命令中命名的文件由服务器直接读写，而不是由应用程序客户端读写。因此，它们必须驻留在数据库服务器机器上或可被数据库服务器访问，而不是客户端。它们必须可被 PostgreSQL 用户（服务器运行的用户 ID，而不是客户端）访问并可读或可写。只有数据库超级用户才允许使用 `COPY` 命名文件，因为它允许读取或写入服务器有权访问的任何文件。

不要将 `COPY` 与 psql 指令 `\copy` 混淆。`\copy` 调用 `COPY FROM STDIN` 或 `COPY TO STDOUT`，然后将数据获取/存储到可由 psql 客户端访问的文件中。因此，当使用 `\copy` 时，文件可访问性和访问权限取决于客户端而不是服务器。

换句话说，你可以在本地主机上或当你拥有对数据库服务器的 shell 访问权限时使用 `COPY`。否则，你必须使用 `\copy` 从主机的命令行执行。要在生产环境中执行此操作，你通常会编写一个脚本或调用该命令，并且必须安装 Postgresql 客户端库。

我在附录 B 中更详细地讨论了批量导入。

## 确认数据

登录数据库或使用 Rails 控制台查看导入的数据，确保没有错误消息或数据转换不正确的问题。如果有，你可以删除表（或重新运行迁移）并重新运行导入任务。清单 1.2 展示了获取第一条记录并使用 Ruby 的漂亮打印（pp）命令打印出来的示例。你可以从第一行看到，我们可以从命令行输入 `rails c` 进入 Rails 控制台。Rails 控制台是 Ruby `irb` REPL 的增强版本，其中加载了 Rails 应用程序的环境。

如果你以前没有在语句末尾看到过 `;` nil，这是一种让语句返回 nil 而不是对象的方法，这样你就不会在漂亮打印版本之外得到对象的未格式化版本。

## 清单 1.2 从 Rails 控制台确认导入的数据

点击此处查看代码图片



```
$ rails console
>> pp SalesFigure.first; nil
SalesFigure Load (0.6ms) SELECT "maryland_residential_sales_figures".* FROM
"maryland_residential_sales_figures" ORDER BY "maryland_residential_sales_figures"."id"
ASC LIMIT 1
#<SalesFigure:0x007fd2c47b0a68
id: 1,
year: 2012,
geo_code: nil,
jurisdiction: "Allegany",
zipcode: "21502",
total_sales: 175,
median_value: 98242.0,
mean_value: 111950.0,
sales_inside_pfa: 172,
median_value_in_pfa: 97250.0,
mean_value_in_pfa: nil,
sales_outside_pfa: 3,
median_value_out_pfa: 999.0,
mean_value_out_pfa: 999.0,
latitude: 39.64760790900005,
longitude: -78.77302608499996,
created_at: Fri, 11 Sep 2015 17:25:02 UTC +00:00,
updated_at: Fri, 11 Sep 2015 17:25:02 UTC +00:00>
=> nil
```

我还喜欢运行一个表统计，确保它与预期的导入数据一致。你可以在命令行上使用 `wc -l` 来获取文件的行数。如果文件有标题行，请减去一行。

### 代码检查点

要查看此阶段的代码，请访问 https://github.com/DataVizToolkit/residential_sales/tree/ch01.2。

## 简单的饼图

既然我们有了一些数据，让我们来看看它*实际上*是什么样子——以可视化的方式。为此，我们需要创建一个视图并编写一些 JavaScript。

## 引入 D3 JavaScript 库

在 Rails 应用中引入 JavaScript 文件或库有多种方法。

- 你可以下载源码并将其放入 `app/assets/javascripts` 或 `app/vendor/javascripts`，然后在你的布局或模板中引用它，或者在你的 `application.js` 文件中引入它。
- 你可以使用 Bower 或 Gulp 来管理前端依赖。
- 有时候会有 gem 可用，它将库打包起来。例如，Rails 包含了 `jquery-rails` gem 来提供 jQuery 源码。D3 源码也有一个可用的 gem：`d3-rails`。
- 你可以在你的应用布局或指定模板中链接到 CDN。这是我最喜欢的方法。

在 `app/views/layouts/application.html.erb` 文件中，在 application 的 `javascript_include_tag` 上方添加以下行：

[点击此处查看代码图片](https://example.com)

```
<%= javascript_include_tag 'https://cdnjs.cloudflare.com/ajax/libs/d3/3.5.17/d3.min.js' %>
```

## 住宅视图

借助 Rails 生成器的帮助，我们可以快速轻松地创建制作第一个饼图所需的各个部分。在下面的示例中，我们使用 Rails 生成器创建一个控制器，其中包含一个动作，该动作对应于我们的"视图"。

[点击此处查看代码图片](https://example.com)

```
rails g controller residential index
```

这将为你提供服务于索引页面所需的控制器、路由、索引和视图文件。删除 `app/views/residential/index.html.erb` 中的占位文本。这个文件可以完全为空。我们将用 JavaScript 生成内容！

说到 JavaScript，我们还需要为饼图所需数据的请求添加另一条路由。只需再添加一条路由，使 `config/routes.rb` 看起来像这样：

[点击此处查看代码图片](https://example.com)

```
Rails.application.routes.draw do
  get 'residential/index'
  get 'residential/data', :defaults => { :format => 'json' }
  root :to => 'residential#index'
end
```

我从我的版本中删除了所有示例路由，但保留它们也不会有任何坏处。我还喜欢将 `root` 路由定义为最有意义的那个；在本例中，它是住宅的 `index` 动作。

我们最后做的与视图相关的事情是添加一些 CSS 来为饼图设置样式。将此代码放入 `app/assets/stylesheets/residential.scss`：

```
.arc text {
  font: 10px sans-serif;
  text-anchor: middle;
}

.arc path {
  stroke: #fff;
}
```

## 住宅控制器

我们刚从视图中删除了所有内容，因此对于 `index` 动作，我们不需要在控制器中做任何事。我们将发起一个单独的 AJAX 请求来获取数据，这就是我们添加了 `residential/data` 路由的原因。

我们将使用 ActiveRecord 来提取数据，并按司法管辖区（县）进行分组，以便能够按县获取 total_sales 字段的总和。

这是控制器：

[点击此处查看代码图片](https://example.com)

```
class ResidentialController < ApplicationController
  def index
  end

  def data
    totals = SalesFigure.group(:jurisdiction).sum(:total_sales)
    render :json => { :totals => totals }
  end
end
```

data 动作向数据库请求 `total_sales` 列的总和，并且希望按 `jurisdiction` 分组。换句话说，我们向数据库请求按县划分的总销售额。由该 ActiveRecord 分组和计算生成的 SQL 看起来大致如下：

```
SELECT SUM("maryland_residential_sales_figures"."total_sales") AS sum_total_sales,
       jurisdiction AS jurisdiction
FROM "maryland_residential_sales_figures"
GROUP BY "maryland_residential_sales_figures"."jurisdiction"
```

## 饼图 JavaScript

现在我们只需要编写一点 D3 风格的 JavaScript。D3 的创建者 Mike Bostock 已经创建了数百个示例供我们借鉴。我从 [Listing 1.3](#) 中抓取了这个示例，源自 [http://bl.ocks.org/mbostock/3887235](http://bl.ocks.org/mbostock/3887235)。

你会注意到这是用 JavaScript 编写的，而不是 CoffeeScript。你可以将 Rails 创建的任何带有 `.coffee` 扩展名的文件重命名为 `.js` 扩展名。我将此代码放在 `app/assets/javascripts/residential.js` 中。

### Listing 1.3 饼图

```
$(function() {
  // From: http://bl.ocks.org/mbostock/3887235
  // Set the dimensions
  var width = 960,
      height = 500,
      radius = Math.min(width, height) / 2;

  var totals = {};
  var color = d3.scale.category20b();

  // This is the circle that the pie will fill in
  var arc = d3.svg.arc()
    .outerRadius(radius - 10)
    .innerRadius(0);

  // D3 provides a helper function for creating the pie and slices
  var pie = d3.layout.pie()
    .sort(null)
    .value(function(d) { return totals[d]; });

  // Add an SVG element to the page and append a G element for the pie
  var svg = d3.select("body").append("svg")
    .attr("width", width)
    .attr("height", height)
  .append("g")
    .attr("transform", "translate(" + width / 2 + "," + height / 2 + ")");

  // Get the data and draw the slices
  $.getJSON('/residential/data', function(data) {
    totals = data.totals;
    // enter is how we tell D3 to generate the SVG elements for the data 
    var g = svg.selectAll(".arc")
      .data(pie(d3.keys(totals)))
      .enter().append("g")
      .attr("class", "arc");

    // color the pie slices using the color pallet
    g.append("path")
      .attr("d", arc)
      .style("fill", function(d) { return color(d.data); });

    // add the jurisdiction name
    g.append("text")
      .attr("transform", function(d) {
        return "translate(" + arc.centroid(d) + ")";
      })
      .attr("dy", ".35em")
      .style("text-anchor", "middle")
      .text(function(d) { return d.data; });
  });
});
```

## 发布上线

如果一切按计划进行，当你运行服务器并访问 http://localhost:3000 时，你就能惊叹于你惊人的饼图了，你也可也在 [Figure 1.1](#figure-1.1) 中看到它。

![](img/1e4cbfbd882e2fabc1446128283888f8_32_0.png)

好吧，也许它算不上"惊人"，但这只是一个起点。

## 查看检查点

要查看此阶段的代码，请访问 https://github.com/DataVizToolkit/residential_sales/tree/ch01.3。

### 小结

我们在第一章中涵盖了大量内容。良好、干净的数据是* fundamentally 重要的。花时间理解你的数据并解决它带来的局限性，将在以后为你节省大量的挫败感。

本章的重点是让你体验 Rails 数据可视化应用的三个关键组成部分：数据库、Rails 应用和 D3。有关设置 Rails 环境的更多信息，请参阅附录 A；有关设置 Postgres 的更多信息，请参阅附录 B。

我们创建了第一个 Rails 应用并加载了数据文件。我们还创建了第一个可视化——一个饼图，展示了马里兰州按县划分的房屋销售总额。

下一章将更深入地探讨更多的可视化。
```



## 第 2 章 使用 ActiveRecord 和 D3 转换数据

D3 图表有非常多优秀的示例，从简单的到极其复杂的应有尽有。我典型的 workflow 是寻找一个在功能上大致符合我需求的现有示例，并将其作为我的基础或灵感来源。这就是我们在前一章中所做的工作。

一旦我准备好了数据并搭建好了图表，就可以开始对其进行微调。这正是我们要对前一章创建的简单饼图所要做的事情。

### 重温饼图

我们饼图中的标签有点混乱。我们的饼图中切片比示例多得多，且有太多切片较小且颜色相近。乍一看并不清楚图表具体在表达什么。我们需要采取一些措施，使我们的图表尽可能有用。

### 可读的标签

我更希望所有的标签都能在饼图切片内部或附近可见。我不希望这个饼图有一个包含 24 个项目的图例。那将是一个巨大的图例，会分散对图表本身的注意力。

我们可以相当容易地将标签移到饼图之外，甚至可以在鼠标悬停在切片上时突出显示该切片（及其标签）。这非常有帮助。如果你想进一步尝试，还可以添加一个出现并提供更多信息的工具提示（tooltip），但我们暂时先不讨论这个。

在 JavaScript 中添加标签的部分（位于底部的 `$.getJSON` 块内部），我们需要在已为饼图绘制的现有弧线之外创建另一个弧线。将标签附加到新弧线上，而不是饼图的弧线上。我们通过将现有的标签创建代码替换为以下内容来实现：

```javascript
// put the labels outside the pie (in a new arc/circle)
var pos = d3.svg.arc().innerRadius(radius + 20).outerRadius(radius + 20);
g.append("text")
    .attr("transform", function(d) {
        return "translate(" + pos.centroid(d) + ")";
    })
    .attr("dy", ".35em")
    .style("text-anchor", "middle")
    .text(function(d) { return d.data; });
```

诚然，这是一个非常天真的实现。此外，请注意它会导致部分标签在画布底部被截断。我们稍后会处理这个问题。标签仍然有些混乱。我们可以添加一些碰撞检测，并且让线条将标签与切片连接起来，这可能是我接下来想尝试的方向。这里绝对还有改进空间。

目前，我们将坚持使用较简单的实现。我们还不能确定这个饼图是否真的是我们希望为这些数据采用的可视化方式。

### 警惕误导性图表

你的图表在传递什么信息应该在乍看之下就非常清晰。你可以用非常具有欺骗性的方式来使用图表。这种情况在政治领域尤为常见。添加 3D 效果和切口可能会使人们难以分辨细节。饼图在传递细微细节方面同样表现不佳。你能直观地看出 20% 和 30% 切片之间的区别吗？清晰的标签可以将饼图从“可爱的图片”转变为“有用的可视化”。你应当始终拥有清晰标记的坐标轴。截断坐标轴或设置过多的坐标轴通常会增加图表的混淆度。

### 鼠标悬停效果

我们可以对切片和标签做的最后一件事就是添加一些鼠标悬停效果，以帮助它们脱颖而出。为饼图切片添加效果就像在 `app/assets/stylesheets/residential.scss` 中添加一点 CSS 一样简单。

```css
g.arc {
  &:hover {
    opacity: .55;
  }
}
```

配置好 CSS 后，你可以看到当你将鼠标在饼图周围移动时，饼图各块的透明度会发生变化。

为了让标签脱颖而出，我想让文本稍微大一点。为此，我们在生成饼图切片的部分函数中添加一些 `mouseover` 和 `mouseout` 事件处理器。**粗体部分**是新代码。

```javascript
// make each pie piece
var g = svg.selectAll(".arc")
.data(pie(d3.keys(totals)))
.enter().append("g")
.attr("class", "arc")
.on("mouseover", function(d) {
  d3.select(this).select("text").style("font-weight", "bold")
  d3.select(this).select("text").style("font-size", "1.25em")
})
.on("mouseout", function(d) {
  d3.select(this).select("text").style("font-weight", "normal")
  d3.select(this).select("text").style("font-size", "1em")
});
```

通过这两个微调，你现在会看到当你悬停时，每个切片的颜色会稍微淡出，标签也会更加突出。

当你悬停时，可能会发现标签没有恢复到原始大小。我们可以通过为 `body` 设置字体大小来告诉页面 `1em` 代表什么。只需在 `app/stylesheets/residential.scss` 开头的 `.arc text` 之前添加 "body," 即可将样式应用于 body。

### 代码检查点

要查看此阶段的代码，请访问 https://github.com/DataVizToolkit/residential_sales/tree/ch02.1。

### 你可以使用函数

在结束这个饼图示例之前，我们还需要做最后一项更改。生成图表的代码目前暴露在全局作用域中。当主文档准备就绪时，全局作用域中的所有 JavaScript 都将被调用。这不是我们想要的。我们希望由视图（view）来决定何时准备好请求图表，以及它想要请求哪个图表。

我们需要将 JavaScript 封装在它自己的函数中，并更新视图以调用该函数。该函数不需要接收任何参数，所以我们就把它命名为 `makePie`，然后在页面加载时让视图调用 `makePie()`。你可以在下面的代码清单中看到最终的 `index.html.erb`。

饼图的最终版本可以在图 2.1 中看到。

```html
<!-- A pie chart will magically appear here -->
<script>
$(document
```



### 新视图、新路由

现在我们已经开始了，只需复制 index 文件，并更新注释和要调用的函数即可。这不一定符合 DRY 原则，但我们目前处于推测性调查模式，正在探索各种图表类型。`bar_chart.html.erb` 的更新代码如下（更新的部分以**粗体**标出）：

[点击查看代码图像](example)

```html
<!-- A bar chart will magically appear here -->
<div id="chart"></div>

<script>
$(document).on('ready page:load', function(event) {
  // apply non-idempotent transformations to the body
  makeBar();
});
</script>
```

接下来，你需要为这些视图和数据添加路由。

[点击查看代码图像](example)

```ruby
get 'residential/bar_chart'
get 'residential/bar_data', :defaults => { :format => 'json' }
```

我们需要添加的最后一个与视图相关的部分是一些样式，让条形图看起来美观。将其添加到 `app/assets/stylesheets/residential.scss` 中：

[点击查看代码图像](example)

```scss
// Bar Chart
.axis path,
.axis line {
  fill: none;
  stroke: #000;
  shape-rendering: crispEdges;
}

.bar {
  fill: steelblue;
  &:hover {
    opacity: .85;
  }
}

.x.axis path {
  fill: none;
  stroke: #000;
  shape-rendering: crispEdges;
}
```

### 条形图控制器动作

我们需要编写 ActiveRecord 查询调用来获取条形图的数据，如下所示。起初我只是按邮政编码排序数据，这会得到一个参差不齐的条形图。我认为按中位数值（Y轴）排序可能更容易看清条形。你可以随意尝试查询，看看哪种适合你。

[点击查看代码图像](example)

```ruby
def bar_chart; end
def bar_data
  bar_data = SalesFigure.
  select(:id, :zipcode, :median_value).
  where(:jurisdiction => 'Baltimore').
  order('median_value DESC, zipcode')
  render :json => { :bar_data => bar_data }
end
```

### 条形图 JavaScript

现在我们已经搭建好了结构，需要创建 `makeBar()` 函数，你可以在[列表 2.2](...)中看到它。

我找到一个很好的起点示例（http://bl.ocks.org/mbostock/5977197）。通常情况下，需要进行一些必要的调整才能让图表适用于我的数据：

- 我们的 X 轴标签不止一个字符，因此底部边距需要更大。
- 我们的 X 轴标签需要旋转，以免相互重叠。我们需要在 X 轴中添加旋转变换。
- 我们不需要显示百分比，因此不需要数字格式化器。
- 我们数据对象中的名称不同，因此需要更新那些选择器。
- 我没有读取静态 CSV 文件，而是使用 jQuery 发起 AJAX 调用。
- 我们使用相同的悬停 CSS 来高亮鼠标悬停时的条形。

条形图的最终版本可在[图 2.2](...) 中查看。运行 `rails server` 并访问 http://localhost:3000/residential/bar_chart 来查看你的条形图。

#### 列表 2.2 `makeBar()` 函数

[点击查看代码图像]

```javascript
function makeBar() {
// From: http://bl.ocks.org/mbostock/5977197
 devastating margin = {top: 20, right: 20, bottom: 50, left: 50},
width = 960 - margin.left - margin.right,
height = 500 - margin.top - margin.bottom;

// data -> value
var xValue = function(d) { return d.zipcode; },
// value -> display
xScale = d3.scale.ordinal().rangeRoundBands([0, width],
.1),
// data -> display
xMap = function(d) { return xScale(xValue(d)); },
xAxis = d3.svg.axis().scale(xScale).orient("bottom");

// data -> value
var yValue = function(d) { return d.median_value; },
// value -> display
yScale = d3.scale.linear().range([height, 0]),
// data -> display
yMap = function(d) { return yScale(yValue(d)); },
yAxis = d3.svg.axis().scale(yScale).orient("left");

var svg = d3.select("#chart").append("svg")
.attr("width", width + margin.left + margin.right)
.attr("height", height + margin.top + margin.bottom)
.append("g")
.attr("transform", "translate(" + margin.left + "," + margin.top + ")");

$.getJSON('/bar_data', function(data) {
	data = data.bar_data;
	xScale.domain(data.map(xValue));
	y Agency Scale.domain([0, d3.max(data, yValue)]);

	svg.append("g")
		.attr("class", "x axis")
		.attr("transform", "translate(0," + height + ")")
		.call(xAxis)
		.selectAll("text")
			.attr("x", 8)
			.attr("y", -5)
			.style("text-anchor", "start")
			.attr("transform", "rotate(90)");

	svg.append("g")
		.attr("class", "y axis")
		.call(yAxis)
		.append("text")
			.attr("transform", "rotate(-90)")
			.attr("y", 6)
			.attr("dy", ".71em")
			.style("text-anchor", "end")
			.text("Median Value");

	svg.selectAll(".bar")
		.data(data)
		.enter().append("rect")
			.attr("class", "bar")
			.style("fill", "blue")
			.attr("x", xMap)
			.attr("width", xScale.rangeBand())
			.attr("y", yMap)
			.attr("height", function(d) { return height - yMap(d) });
});
}
```

![](img/1e4cbfbd882e2fabc1446128283888f8_41_0.png)
**图 2.2 条形图**

饼图、条形图和折线图是你最常见的图表。我不认为饼图是这种数据的良好表示方式。条形图是否合适则取决于你想展示什么以及你的受众对数据的理解程度。

由于我不太确定我们是否已经拥有了数据的可靠可视化表示，我们应该比饼图、条形图或折线图更深入地挖掘一下。幸运的是，我们还有更多图表可以用来帮助可视化这些数据。

### 代码检查点

要查看此阶段的代码，请访问 https://github.com/DataVizToolkit/residential_sales/tree/ch02.3。

### 散点图

饼图和条形图是相当标准的图表。它们就像甜甜圈店里的釉面甜甜圈和巧克力甜甜圈。你必须要有它们，而且它们很受欢迎。不过，它们并不总是你想要的。有时候你想要一个带糖屑的甜甜圈。这时就轮到散点图登场了。

散点图使用笛卡尔坐标来显示两个变量的值。如果你不知道"笛卡尔坐标"这个名称，它指的是 *x*、*y* 坐标对。

#### 散点图？

散点图帮助你查看两个连续变量之间的关系（如果有的话）。与其他图表中 X 轴被视为自变量（对其他变量有影响的变量）、Y 轴显示因变量不同，散点图只是显示相关性。如果还存在因果关系，你应该遵循因变量/自变量的坐标惯例，并可能添加最佳拟合线，如回归线。在简单的散点图中，X 轴和 Y 轴没有特定的含义——任何一个都可以用于任何一个变量。

#### 散点图控制器动作

我们通过条形图放大查看了单个司法管辖区的所有邮政编码。让我们从更高的层面查看所有邮政编码。我们可以对散点图中的点进行颜色编码，因此将司法管辖.区作为颜色键。

我们测量的是中位数值，所以它放在 Y 轴上。这也与条形图保持很好的一致性。每个值的出现次数放在 X 轴上。你可以让点的大小表示某些含义，但我们在这个散点图中不这样做。

控制器方法如下所示：

```ruby
def scatter_chart; end
def scatter_data
  data = SalesFigure.
  select(:id, :zipcode, :jurisdiction, :median_value, :total_sales).
  order(:jurisdiction)
  render :json => { :scatter_data => data }
end
```

### 散点图视图和路由

我没有展示路由或视图 ERB，因为它们与前面的示例一致，但别忘了添加它们。

散点图不需要很多新的 CSS。你可以在下面看到我们有一个工具提示的样式。你已经看到了在饼图中鼠标悬停高亮有多容易。现在我们将鼠标悬停的迭代向前推进一步，使用工具提示在悬停在某个点上时显示一些附加数据。

```scss
// Scatter Plot
.dot {
  stroke: #000;
}

.tooltip {
  position: absolute;
  width: 200px;
  height: 28px;
  pointer-events: none;
}
```

### 散点图 JavaScript

生成散点图的代码可在[列表 2.3](#) 中查看。我们不需要偏离示例太远。我们的版本更简单一些，因为不需要转换数据。一个关键区别是我们的图例有 24 个条目，因此太长而无法放在右上角。我们借助嵌套在图例 transform 属性中的一个函数，将图例分成多列。我知道我说过有 24 个条目的图例对于图表来说太大了，但散点图比饼图大得多。在这种情况下，图例不会抢夺焦点。

#### 列表 2.3 `makeScatter()` JavaScript

[点击查看代码图像](#)

```javascript
function makeScatter() {
// From http://bl.ocks.org/weiglemc/6185069
var margin = {top: 20, right: 20, bottom: 100, left: 150},
width = 960,
height = 500 - margin.top - margin.bottom;

/*
* value accessor - returns the value to encode for a given data object.
* scale - maps value to a visual display encoding, such as a pixel position.
* map function - maps from data value to display value
* axis - sets up axis
*/

// setup x
// data -> value
var xValue = function(d) { return d.total_sales;},
// value -> display
xScale = d3.scale.linear().range([0, width]),
// data -> display
xMap = function(d) { return xScale(xValue(d));},
xAxis = d3.svg.axis().scale(xScale).orient("bottom");

// setup y
// data -> value
```

```javascript
var yValue = function(d) { return d.median_value;},
// value -> display
yScale = d3.scale.linear().range([height, 0]),
// data -> display
yMap = function(d) { return yScale(yValue(d));},
yAxis = d3.svg.axis().scale(yScale).orient("left");

// setup fill color
var cValue = function(d) { return d.jurisdiction;},
color = d3.scale.category20b();

// add the graph canvas to the body of the webpage
var svg = d3.select("#chart").append("svg")
.attr("width", width + margin.left + margin.right)
.attr("height", height + margin.top + margin.bottom)
.append("g")
.attr("transform", "translate(" + margin.left + "," + margin.top + ")");

// add the tooltip area to the webpage
var tooltip = d3.select("body").append("div")
.attr("class", "tooltip")
.style("opacity", 0);

$.getJSON('/residential/scatter_data', function(data) {
data = data.scatter_data;

// don't want dots overlapping axis, so add in buffer to data domain
xScale.domain([d3.min(data, xValue)-1, d3.max(data, xValue)+1]);
yScale.domain([d3.min(data, yValue)-1, d3.max(data, yValue)+1]);

// x-axis
svg.append("g")
.attr("class", "x axis")
.attr("transform", "translate(0," + height + ")")
.call(xAxis)
.append("text")
.attr("class", "label")
.attr("x", width)
.attr("y", -6)
.style("text-anchor", "end")
.text("Total Sales");

// y-axis
svg.append("g")
.attr("class", "y axis")
.call(yAxis)
.append("text")
.attr("class", "label")
.attr("transform", "rotate(-90)")
.attr("y", 6)
.attr("dy", ".71em")
.style("text-anchor", "end")
.text("Median Value");

// draw dots
svg.selectAll(".dot")
.data(data)
.enter().append("circle")
.attr("class", "dot")
.attr("r", 3.5)
.attr("cx", xMap)
.attr("cy", yMap)
.style("fill", function(d) { return color(cValue(d));})
.on("mouseover", function(d) {
    d3.select(this).transition()
    .duration(200)
    .style("opacity", .9);
    tooltip.html(d.zipcode + "<br/> (" + xValue(d) + ", " + yValue(d) + ")")
    .style("left", (d3.event.pageX + 5) + "px")
    .style("top", (d3.event.pageY - 28) + "px");
})
.on("mouseout", function(d) {
    tooltip.transition()
    .duration(500)
    .style("opacity", 0);
});

// draw legend
var legend = svg.selectAll(".legend")
.data(color.domain())
.enter().append("g")
.attr("class", "legend")
.attr("transform", function(d, i) {
    numCols = 8 ;
    xOff = (i % numCols) * 120 + 50;
    yOff = Math.floor(i / numCols) * 20
    return "translate(" + xOff + "," + yOff + ")")
});

// draw legend colored rectangles
legend.append("rect")
.attr("x", margin.left - 100)
.attr("y", height + margin.top)
.attr("width", 18)
.attr("height", 18)
.style("fill", color);

// draw legend text
legend.append("text")
.attr("x", margin.left - 100)
.attr("y", height + 29)
.attr("dy", ".35em")
.style("text-anchor", "end")
.text(function(d) { return d; })
});
}
```

你可以在图 2.3 中看到带有工具提示的散点图。

![](img/1e4cbfbd882e2fabc1446128283888f8_46_0.png)

> **代码检查点**
> 要查看此阶段的代码，请访问 [https://github.com/DataVizToolkit/residential_sales/tree/ch02.4](https://github.com/DataVizToolkit/residential_sales/tree/ch02.4)。

### 重访散点图

我们确实可以看到一组点，其中中位数价值在 100,000 美元到 500,000 美元之间。不过，这有点像一团乱麻。如果我们能隔离每个司法管辖区，那就太好了。

幸运的是，只需稍作修改，我们就能做到！我们可以将鼠标悬停和鼠标移出事件附加到图例中的元素上，根据它们所属的司法管辖区来显示或隐藏点。因此，我们需要为每个点添加一个 CSS 选择器，然后添加事件。

dos：我们更改分配给点的 CSS 类，使其包含 `dot` 以及司法管辖区的名称。这是我们在图表生成这一部分以及图例中都能访问到的数据。注意 `replace()` 中那个棘手的正则表达式。这是因为我们需要修剪名称中的空格、撇号和句号，使它们成为有效的 CSS 选择器，以便用 jQuery 获取。

```javascript
`.attr("class", function(d) {
    return "dot " + cValue(d).replace(/\W+/g, "");
})`
```

接下来，我们将鼠标事件添加到图例中的彩色方块（矩形）上。当你悬停在其中一个方块上时，所有的点都会隐藏，然后只显示与该司法管辖区对应的点。当你鼠标移出时，所有的点都会重新显示。

```javascript
`.style("fill", color)
  .on("mouseover", function(d, i) {
    name = d.replace(/\W+/g, "");
    $('.dot').hide();
    $('.' + name).show();
})
.on("mouseout", function(d, i) {
    $('.dot').show(1);
});`
```

太好了！现在我们有了一个散点图，可以用来开始理解各个司法管辖区的数据。你可以在图 2.4 中看到仅显示 Prince George's 司法管辖区的散点图。

![](img/1e4cbfbd882e2fabc1446128283888f8_47_0.png)

> **代码检查点**
> 要查看此阶段的代码，请访问 <https://github.com/DataVizToolkit/residential_sales/tree/ch02.5>。

### 箱线图

继续用甜甜圈店的比喻来说，甜甜圈很棒，但有时你想要一个肉桂卷。我们看到中位数价格有相当大的差异。箱线图是一种查看数据紧密程度或变异程度的方法。你也可以更清楚地看到异常值。正如我们在散点图中看到的，数据中有很多差异。看起来我们可能还有一些垃圾数据。

> 根据维基百科的说法，“箱线图（又称箱须图）是一种标准化的数据分布展示方式，基于五数概括：最小值、第一四分位数、中位数、第三四分位数和最大值。”

这是很多花哨的统计学术语，但其实并不可怕。

#### 四分位数

四分位数只是将一组数字分成四等份。将这组分数想象成按顺序排列（例如，1, 1, 1, 2, 2, 3, 3, 3, 3, 4, 5, 5）。四分之一的分数将落入这个有序集合的第一季度，四分之一将落入第二季度，依此类推（参见图 2.1 中的示例）。中位数设定第二个四分位数（Q2），因为它是中间分数。第一四分位数（Q1）是最低数字和中点之间的中点，第三四分位数（Q3）是中点和最高数字之间的中点。这三个点将有序数字集分成 4 部分。如果你将数据分成 5 部分，它们就是五分位数，依此类推。与中位数一样，如果四分位数中的分数数量是偶数，可能在中点处会有两个不同值的分数。在这种情况下，你将它们相加并取平均值来找到四分位数。要获得四分位数的清晰解释，请访问 [https://www.mathsisfun.com/data/quartiles.html](https://www.mathsisfun.com/data/quartiles.html)。

#### 箱子、须线、圆圈，什么？！

当你看箱线图，又称箱须图时，你会看到一个中间有线的矩形。那条中间的线是中位数，矩形显示从 Q1 到 Q2 和从 Q2 到 Q3 的空间。须线（线条）显示下四分位数和上四分位数之外的变异性。超出这个范围的任何值都是异常值，显示为一个点。

#### 箱线图数据与视图

我将使用与散点图相同的数据来绘制箱线图，因此数据路由将保持为 `residential/scatter_data`。我们需要添加一个新的 ERB 文件（`app/views/residential/boxplot.html.erb`）及其对应的控制器方法：

```ruby
def boxplot; end
```

视图将调用 `makeBoxplot()`。我们还需要为箱线图视图添加一个新路由：

```ruby
get 'residential/boxplot'
```

CSS 可以在这里看到：

```css
// Boxplot
.box {
    font: 10px sans-serif;
}

.box line,
.box rect,
.box circle {
    fill: steelblue;
    stroke: #000;
    stroke-width: 1px;
}

.box .center {
    stroke-dasharray: 3,3;
}

.box .outlier {
    fill: none;
    stroke: #000;
}
```

#### JavaScript 第一件事

我在制作图表时首先总是寻找 prior art 来看一些示例。看起来我们需要为 D3 添加一些额外的功能来绘制箱线图。所有示例中都有一个 `box.js` 文件，而且非常相似。你可以从 `https://raw.githubusercontent.com/DataVizToolkit/residential_sales/master/vendor/assets/javascripts/box.js` 获取该文件，并将其保存到 `vendor/assets/javascripts`。然后，在 `application.js` 中，require 该文件（`//= require box`）。或者，你可以在 application 布局中列出其他脚本的地方包含该脚本。

我们还需要计算四分位距，这是一种表示“中间空间”或 Q3 - Q1 的华丽说法（同样，在 `https://www.mathsisfun.com/data/quartiles.html` 可以找到 excellent 的解释）。这里是 `iqr` 函数。

```javascript
// Returns a function to compute the interquartile range.
function iqr(k) {
    return function(d, i) {
        var q1 = d.quartiles[0],
        q3 = d.quartiles[2],
        iqr = (q3 - q1) * k,
        i = -1,
        j = d.length;
        while (d[++i] < q1 - iqr);
        while (d[--j] > q3 + iqr);
        return [i, j];
    };
}
```

有了这些，我们现在准备好绘制一些箱子、须线和圆圈了。清单 2.4 为我们处理了这些。

我们还不需要转换从数据库中提取的数据。不过，要计算四分位数，我们需要特定格式的数据。我的数据与示例不同，但我喜欢他们绘制图表的方式。所以我只是将我的数据重新排列成他们想要的格式。我喜欢使用 map-reduce 来迭代和转换数据。

#### 清单 2.4 makeBoxplot 函数

```javascript
function makeBoxplot() {
    // From: http://bl.ocks.org/mbostock/4061502
    // From: http://bl.ocks.org/jensgrubertt/7789216
    var margin = {top: 30, right: 50, bottom: 95, left: 50},
        width = 900 - margin.left - margin.right,
        height = 450 - margin.top - margin.bottom,
        min = Infinity,
        max = -Infinity,
        labels = false; // show the best labels beside individual boxplots?

    $.getJSON('/residential/sector_data', function(d) {
        // Create arrays of median values for each jurisdiction
        data = d.scatter_data.reduce(function(accum, obj) {
            indices = accum.map(function(arr) {return arr[0]}); 
            idx = indices.indexOf(obj.jurisdiction);
            value = +obj.median_value;
            if (idx > -1) {
```



 ```markdown
```
accum[idx][1].push(value);
} else {
accum.push([obj.jurisdiction, [value]]);
}
if (value > max) { max = value; }
if (value < min) { min = value; }
return accum;
}, []);
```

```
var chart = d3.box()
.whiskers(iqr(1.5))
.height(height)
.domain([min, max])
.showLabels(labels);
```

```
var svg = d3.select("#chart").append("svg")
.attr("width", width + margin.left + margin.right)
.attr("height", height + margin.top + margin.bottom)
.attr("class", "box")
.append("g")
.attr("transform", "translate(" + margin.left + "," + margin.top + ")");
```

```
// the x-axis
var x = d3.scale.ordinal()
.domain( data.map(function(d) { return d[0] } ) )
.rangeRoundBands([0 , width], 0.7, 0.3);
```

```
var xAxis = d3.svg.axis()
.scale(x)
.orient("bottom");
```

```
// the y-axis
var y = d3.scale.linear()
.domain([min, max])
.range([height + margin.top, 0 + margin.top]);
```

```

```
var yAxis = d3.svg.axis()
.scale(y)
.orient("left");
```

```
// draw the boxplots
svg.selectAll(".box")
.data(data)
.enter().append("g")
.attr("transform", function(d) { return "translate(" + x(d[0]) + "," + margin.top + ")"; })
.call(chart.width(x.rangeBand()));
```

```
// add a title
svg.append("text")
.attr("x", (width / 2))
.attr("y", 0 + (margin.top / 2))
.attr("text-anchor", "middle")
.style("font-size", "18px")
//.style("text-decoration", "underline")
.text("Median Home Sale Value By Jurisdiction");
```

```
// draw y axis
svg.append("g")
.attr("class", "y axis")
.call(yAxis);
```

```
// draw x axis
svg.append("g")
.attr("class", "x axis")
.attr("transform", "translate(0," + (height + margin.top) + ")")
.call(xAxis)
.selectAll("text")
.attr("x", -5)
.attr("y", 5)
.style("text-anchor", "end")
.attr("transform", "rotate(-45)");
});
}
```

转换后的最终数据是一个类似于以下示例的数组之数组：

[点击此处查看代码图像](https://example.com)

```
[
    ["Jurisdiction1", [100, 200, 300]],
    ["Jurisdiction2", [100, 200, 300]],
    ["Jurisdiction3", [100, 200, 300]],
]
```

除了转换数据之外，我们不需要过多地偏离示例。`box.js` 代码会自动对值数组进行排序，因此我们无需担心这一点。

现在我们可以清晰地在 [图 2.5](https://example.com) 中看到，有一个值紧贴着 X 轴。这可能是一些我们并不真正想要或需要的默认值或占位符数据。我们可以轻松地为数据添加过滤器，就像下面列表中的粗体行那样。

![](img/1e4cbfbd882e2fabc1446128283888f8_51_0.png)

**图 2.5** 箱线图

[点击此处查看代码图像](https://example.com)

```
def scatter_data
data = SalesFigure.
select(:id, :zipcode, :jurisdiction, :median_value, :total_sales).
where('median_value > 1000').
order(:jurisdiction)
render :json => { :scatter_data => data }
end
```

**图 2.6** 显示了更新后的箱线图，其下四分位数有相当大的差异。回头看看这个变化是如何影响散点图的。

![](img/1e4cbfbd882e2fabc1446128283888f8_52_0.png)

**图 2.6** 更新后且不含默认值的箱线图

> ### 代码检查点
> 
> 要查看此阶段的代码，请访问 [https://github.com/DataVizToolkit/residential_sales/tree/ch02.6](https://github.com/DataVizToolkit/residential_sales/tree/ch02.6)。

## 总结

在本章中，我们重新审视了 [第 1 章 “D3 和 Rails”](Chapter 1, "D3 and Rails,") 中的饼图，使其更易读并增加了交互性。我们还研究了三种新类型的图表：柱状图、散点图和箱线图。我们学习了一些有趣的统计学术语，并且能够观察我们的数据，看看各个邮编区域和管辖区是如何相互比较的。我们为了对齐数据并计算四分位距而进行的数据转换也可以在数据库中完成。我们将在本书稍后部分讨论这一点。

# 第 3 章 处理时间序列数据

在上一章中，我们看了四种不同类型的图表：饼图、柱状图、散点图和箱线图。在本章中，我们将放慢脚步，专注于使用历史天气数据构建一个多线图。这些数据可通过 NOAA 的全球历史气候网络 (GHCN) 获取 (https://www.ncdc.noaa.gov/data-access/land-based-station-data/land-based-datasets/global-historical-climatology-network-ghcn)。

GHCN 提供了丰富的数据集。全球各地都有气象站，记录可追溯到 1763 年。为了本章，我选择了一个相对较小的 1836 年的数据文件。在那一年，有五个气象站报告了温度。

让我们来看看这些数据是什么样的！

## 历史每日天气数据

你需要下载两个文件。来自 NOAA 网站的大部分链接似乎都指向他们的 FTP 站点，但文件实际上可以通过 FTP 或 HTTP 访问。HTTP 更容易编写脚本。

下载这些文件：

- http://www1.ncdc.noaa.gov/pub/data/ghcn/daily/by_year/1836.csv.gz
- http://www1.ncdc.noaa.gov/pub/data/ghcn/daily/ghcnd-stations.txt

第一个文件包含 1836 年所有的每日读数。每天有几种不同的测量值，包括观测到的最低温度和最高温度。在这种图表中，我们将重点关注温度。

第二个文件是所有气象站的列表。它包含了我们需要用来与读数关联的气象站标识符，以及气象站的坐标。通过将气象站坐标与读数结合，我们就能知道每条读数记录的具体位置。我们将在本书稍后第 10 章 “使用 Leaflet 和 Rails 制作地图” 中进一步探讨地理方面的内容。

NOAA 还提供了一个 README 文件，对他们提供的数据文件进行了说明。你可以在 http://www1.ncdc.noaa.gov/pub/data/ghcn/daily/by_year/readme.txt 找到该文件。

## 天气 Rails 应用

现在我们已经掌握了数据文件，是时候创建 Rails 应用并导入一些数据了。我将我的应用命名为 `weather`：

[点击此处查看代码图像]

```
rails new weather --database=postgresql
```

### 代码检查点

要查看此阶段的代码，请访问 https://github.com/DataVizToolkit/weather/tree/ch03.1。

## 天气读数模型 (Weather Readings Model)

我参考的文档基本上是通往更多文档的起点。每日文件的布局是在一个富文本格式文件中定义的，该文件同样在服务器上提供。由于相关数据和数据解释分散在许多不同的地方，这个数据集在初期有点难以掌握。

不过不用担心。我已经全部梳理并映射好了。天气读数模型的迁移文件如下所示：

[点击此处查看代码图像](link)

```
rails g model weather_reading station reading_date:date \
  reading_type reading_value:integer measurement_flag quality_flag \
  source_flag observation_time:integer
```

不要忘记创建数据库 (`bundle exec rake db:create`) 并运行迁移 (`bundle exec rake db:migrate`)。

## 天气读数导入

将下载的文件放入 `db/data_files` 中。导入数据的 rake 任务在清单 3.1 中显示。我们可以使用 Rails 生成器 (`rails g task seed`) 或直接创建文件 (`lib/tasks/seed.rake`) 来创建任务文件。名称对于功能并不关键，只要在看到它时能清晰地知道其作用即可。

**清单 3.1** 天气读数导入

[点击此处查看代码图像](link)

```
require 'csv'
namespace :db do
  namespace :seed do
    desc "Import NOAA weather CSV"
    task :import_noaa_weather => :environment do

      filename = File.join(Rails.root, 'db', 'data_files', '1836.csv')
      CSV.foreach(filename, :headers => false) do |row|
        puts $. if $. % 10000 == 0
        date_parts = row[1].match(/(\d{4})(\d{2})(\d{2})/)
        date = Date.civil(date_parts[1].to_i, date_parts[2].to_i, date_parts[3].to_i)
        data = {
          :station => row[0],
          :reading_date => date,
          :reading_type => row[2],
          :reading_value => Integer(row[3]),
          :measurement_flag => row[4],
          :quality_flag => row[5],
          :source_flag => row[6],
          :observation_time => row[7]
        }
        WeatherReading.create(data)
      end
    end
  end
end
```

那个带有美元符号的奇怪行利用了 Ruby 从 Perl 继承而来的一个奇特特性。



 美元点变量 (`$.`) 告知你从文件中读取的最后一行行号。

我们希望在 Rails 应用 Gemfile 的上下文中运行 rake 任务。Bundler 可以帮我们实现这一点。通过运行以下命令来执行 rake 任务：

[点击此处查看代码图片](Click here to view code image)

```
bundle exec rake db:seed:import_noaa_weather
```

运行 rake 任务后，记得查看一下数据以确保其合理性。

## 气象站模型 (Weather Stations Model)

在每条读数中，我们都有一个气象站的标识符。让我们继续导入数据，以了解气象站是什么以及在哪里。以下是气象站模型的迁移代码。

[点击此处查看代码图片](Click here to view code image)

```
rails g model weather_station station_id:index \
latitude:float longitude:float elevation:float state name \
gsn_flag hcn_flag wmo_id
```

你可能会注意到，我们利用了在迁移中定义索引的能力。站点 ID 是一个外键，我们将从天气读数中引用它。通常，在任何经常用于 JOIN 子句的字段（如外键）上建立索引是一个好主意。我们将在第 6 章“弦图 (The Chord Diagram)”中进一步讨论外键。

## 气象站导入 (Weather Stations Import)

我们的文件中列出了 96,000 多个气象站！毋庸置疑，这个文件的导入时间会稍长一些。相应的 rake 任务显示在清单 3.2 中，我将其放在了与其他导入任务相同的文件中。

要执行此 rake 任务，我们运行：

[点击此处查看代码图片](Click here to view code image)

```
bundle exec rake db:seed:import_noaa_stations
```

**清单 3.2** 气象站导入

[点击此处查看代码图片](Click here to view code image)

```
desc "Import NOAA weather station data"
task :import_noaa_stations => :environment do
  def safe_string(str)
    str.strip!
    str.empty? ? nil : str
  end

  filename = File.join(Rails.root, 'db', 'data_files', 'ghcnd-stations.txt')
  File.open(filename, "r") do |f|
    f.each_with_index do |line, index|
      puts index if index > 0 && index % 10000 == 0
      data = {
        :station_id => line[0..10],
        :latitude => safe_string(line[11..19]),
        :longitude => safe_string(line[20..29]),
        :elevation => safe_string(line[30..36]),
        :state => safe_string(line[38..39]),
        :name => safe_string(line[41..70]),
        :gsn_flag => safe_string(line[72..74]),
        :hcn_flag => safe_string(line[76..78]),
        :wmo_id => safe_string(line[80..84])
      }
      WeatherStation.create(data)
    end
  end
end
```

这里我们没有使用美元点变量。相反，我们使用 `Enumerable#each_with_index` 在从文件读取行时获取行号。

> **代码检查点**

要查看此阶段的代码，请访问 [https://github.com/DataVizToolkit/weather/tree/ch03.2](https://github.com/DataVizToolkit/weather/tree/ch03.2)。

## 简单折线图 (Simple Line Graph)

我之前提到过，我喜欢从简单开始，然后在该基础上逐步构建。我想象中有一个显示每日最低温和最高温的图表，但作为开始，我想先建立一个最基础的图表。

起初，我想绘制所有气象站的所有最高气温。但这种方法并不具备可扩展性。即使只有五个气象站，图表也会变得混乱。而且它们通常遵循相同的模式。我们可以针对单个气象站的数据进行更有趣的可视化，这样会更具沟通力且视觉上更美观。加载所有 96,000 个站点似乎有点大材小用，但我们将在 [第 5 章“窗口函数、子查询和通用表表达式 (Window Functions, Subqueries, and Common Table Expression)”] 中回来做更多工作。

### 天气控制器 (Weather Controller)

如果你能做出某种控制天气的东西，那该多棒啊？对此我帮不上忙，但我可以告诉你，现在是时候创建 `weather_controller.rb` 文件了，如下所示：

[点击此处查看代码图片](http://example.com)

```
rails g controller weather index --no-helper
```

我传递了一个开关，告诉生成器不要创建任何 helper 文件。我们将要做的大部分工作是 JavaScript。

### 获取数据 (Fetch the Data)

我们运行的生成器创建了所需的路由和 `index.html.erb` 文件。我们需要手动为数据调用添加一个路由。如下所示：

[点击此处查看代码图片](http://example.com)

```
get 'weather/data', :defaults => { :format => 'json' }
```

准备就绪后，我们可以在控制器中获取数据，详见 [清单 3.3](http://example.com)。你会注意到这次的查询稍微复杂一些。我们正在执行 join 以拉取气象站数据。执行 join 的好处是我们可以在初始查询中拉取相关数据，而不需要稍后逐条记录地请求。关于 SQL join 的更多内容，请参阅 [附录 C，“SQL Join 概述 (SQL Join Overview)”](http://example.com)。

**清单 3.3** 带有数据获取功能的 Weather Data 控制器

[点击此处查看代码图片](http://example.com)

```
class WeatherController < ApplicationController
  def index; end
  def data
    readings = WeatherReading.
      joins(:weather_station).
      where(:reading_type => "TMAX").
      where("weather_stations.name = 'MILAN'").
      order("reading_type, reading_date").
      select("weather_readings.id, reading_date, reading_type, reading_value, source_flag, latitude, longitude, elevation, name")
    render :json => { :readings => readings }
  end
end
```

为了让 Rails 知道如何执行 join，我们需要告诉模型它们是如何关联的。一个 WeatherReading 对应一个 WeatherStation。这种关联可以通过在 WeatherReading 模型中添加这一行来表示：

[点击此处查看代码图片](http://example.com)

```
has_one :weather_station, :foreign_key => 'station_id', :primary_key => 'station'
```

`has_one` 关联比你习惯看到的要冗长。因为这些表没有遵循 Rails 的外键命名约定，所以我们需要指定字段。

我们在 WeatherStation 模型中添加这一行，以表示反向关系，并允许 WeatherReading 对象知道它属于哪个 WeatherStation：

```
belongs_to :weather_reading
```

运行代码时生成的 SQL 如下所示：

[点击此处查看代码图片](http://example.com)

```
SELECT wr.id, wr.station, wr.reading_type, wr.reading_value, wr.source_flag, ws.latitude, ws.longitude, ws.elevation, ws.name
FROM weather_readings wr
JOIN weather_stations ws on station = ws.station_id
WHERE reading_type = 'TMAX'
ORDER BY reading_type, reading_date
```

### 视图文件 (The View Files)

我们需要更新视图的 index.html.erb 文件，它将与我们之前做的其他视图非常相似。

[点击此处查看代码图片](http://example.com)

```
<script>
$(document).on('ready page:load', function(event) {
  makeLineChart();
});
</script>
```

```
}

.path,
.axis line {
fill: none;
stroke: #000;
shape-rendering: crispEdges;
}

.line {
fill: none;
stroke: steelblue;
stroke-width: 1.5px;
}
```

我们还需要在应用程序的布局文件 (`app/views/layouts/application.html.erb`) 中包含 D3 库。在包含应用程序的 JavaScript 之前添加这一行：

[点击此处查看代码图片](url)

```
<%= javascript_include_tag "https://cdnjs.cloudflare.com/ajax/libs/d3.js/3.5.17/d3.min.js" %>
```

### 绘制折线图 (Draw the Line Graph)

用于绘制简单折线图的 JavaScript 将近 100 行（见清单 3.4）。这为我们后续进行一系列微调以获得最终图表打下了良好的基础。我加入了大量注释来解释每部分代码的功能。

数据转换与我们在第 2 章“使用 ActiveRecord 和 D3 转换数据 (Transforming Data with ActiveRecord and D3)”中为散点图执行的 reduce 类似。我们为每种读数类型创建了一个对象数组。在这个第一个图表中，只有一种读数类型 (TMAX)。每个读数类型对象包含一个读数数组，得益于查询，这些读数已按日期排序。

启动 Rails 服务器 (`rails server`) 并将浏览器导航至 `http://localhost:3000/weather/index`，你应该能看到类似于图 3.1 的内容。

### 清单 3.4 makeLineChart() JavaScript

[点击此处查看代码图片](url)

```
function makeLineChart() {
  // Based on http://bl.ocks.org/mbostock/3884955
  var margin = { top: 20, right: 80, bottom: 30, left: 50 },
      width = 960 - margin.left - margin.right,
      height = 500 - margin.top - margin.bottom;

  // define accessors for the x and y values
  var x = d3.time.scale().range([0, width]),
      y = d3.scale.linear().range([height, 0]);

  // setup the x and y axes
  var xAxis = d3.svg.axis().scale(x).orient("bottom"),
      yAxis = d3.svg.axis().scale(y).orient("left");

  // helper functions for date formatting and color(s) for the line(s)
  var parseDate = d3.time.format("%Y-%m-%d").parse,
      color = d3.scale.category10();
}
```



```javascript
// take a sample of points from the data
var line = d3.svg.line()
.x(function(d) { return x(d.reading_date); }),
.y(function(d) { return y(d.reading_value); }));
```

```javascript
// add the chart SVG to the body
var svg = d3.select("body").append("svg")
.attr("width", width + margin.left + margin.right)
.attr("height", height + margin.top + margin.bottom)
.append("g")
.attr("transform", "translate(" + margin.left + "," + margin.top + ")");
```

```javascript
// fetch and process the data
d3.getJSON('/weather/data', function(data) {
 data = data.readings;
```

```javascript
// NOTE: temperature in tenths of degrees C
var readingTypes = function(reading) { return reading.reading_type };
var readings = data.reduce(function(readings, reading) {
 reading.reading_date = parseDate(reading.reading_date);
 reading.reading_value = reading.reading_value*0.1 * 9/5 + 32;
 indices = readings.map(readingTypes);
 idx = indices.indexOf(reading.reading_type);
 if (idx > -1) {
 readings[idx].values.push(reading)
 } else {
 readings.push({
 reading_type: reading.reading_type,
 values: [reading]
 });
 }, []);
 return readings;
 }, []);
color.domain(readings.map(readingTypes));
```

```javascript
// set the upper and lower range for the axes
x.domain(d3.extent(data, function(d) { return d.reading_date; }));
y.domain(d3.extent(data, function(d) { return d.reading_value; }));
```

```javascript
// put the x axis into the graph
svg.append("g")
.attr("class", " x axis")
.attr("transform", "translate(0," + height + ")")
.call(xAxis);
```

```javascript
// put the y axis into the graph
svg.append("g")
.attr("class", " y axis")
.call(yAxis)
.append("text")
.attr("transform", "rotate(-90)")
.attr("y", 6)
.attr("dy", ".71em")
.style("text-anchor", "end")
.text("Temperature (°F)");
```

```javascript
// create the SVG element for the line(s) and feed the data to it
var station = svg.selectAll(".station")
.data(readings)
.enter().append("g")
.attr("class", "station");
```

```javascript
// generate the points and line(s) based on the data
station.append("path")
.attr("class", "line")
.attr("d", function(d) { return line(d.values); })
.style("stroke", function(d) { return color(d.reading_type); });

// append a label at the end of the line for the reading type
station.append("text")
.datum(function(d) { return {reading_type: d.reading_type, value:
d.values[d.values.length - 1]}; })
.attr("transform", function(d) { return "translate(" + x(d.value.reading_date) + "," +
y(d.value.reading_value) + ")"; })
.attr("x", 3)
.attr("dy", ".35em")
.text(function(d) { return d.reading_type; });
});
}
```

![](img/1e4cbfbd882e2fabc1446128283888f8_60_0.png)

### 代码检查点

要查看此阶段的代码，请访问 https://github.com/DataVizToolkit/weather/tree/ch03.3。

### 调整 1：简单的多线图

只需进行两处微小的更新（一处在 JavaScript 中，一处在控制器中），我们就可以显示每天的最高气温和最低气温。

首先，我们将控制器中的 `find` 方法更改为查找 "TMAX" 或 "TMIN"。ActiveRecord 在这方面非常智能。你可以向 `where` 方法传递一个数组，它会将 SQL 转换为 "IN" 查询，而不是查找值仅等于某一项的情况。将控制器中的第一行 `where` 更新为：

[点击此处查看代码图片](link)

```ruby
where(:reading_type => ["TMAX", "TMIN"]).
```

如果你此时刷新页面，将看到两条线，每条线的末端都会标注其代表的含义。这虽然可行，但我们并不真正想要 `category10` 颜色调色板。我们可以使用更有意义的颜色来表示最高和最低气温线。红色通常代表“较热”，蓝色通常代表“较冷”，因此让我们利用这个视觉线索。

将 `makeLineChart()` 中定义 `color` 变量的那一行修改为以下内容：

[点击此处查看代码图片](http://www.learningd3.com/static/figures/ch03/color-line-code.png)

```javascript
color = d3.scale.ordinal()
  .domain(["TMAX", "TMIN"])
  .range(["red", "blue"]);
```

在对 `color` 变量的这次调整中发生了许多事情。`category10` 颜色方案是一个**序数（ordinal）**方案。序数意味着它与项目在序列中的位置相关。TMAX 是序列中的第一个项目。当我们关心排名等顺序时，就会使用序数比例尺。

我们在 D3 中使用的另一种比例尺称为**定量（quantitative）**比例尺。我们将定量比例尺用于落在连续体上的事物，例如重量或长度。

现在刷新页面，你应该能看到[图 3.2](http://www.learningd3.com/static/figures/ch03/line-chart-color.html)。

![](img/1e4cbfbd882e2fabc1446128283888f8_61_0.png)
**图 3.2** 最高温与最低温图表

**代码检查点**
要查看此阶段的代码，请访问 [https://github.com/DataVizToolkit/weather/tree/ch03.4](https://github.com/DataVizToolkit/weather/tree/ch03.4)。

### 调整 2：添加圆点以突出显示最高气温

线条看起来很不错，但交互性不足。让我们给图表添加一些鼠标悬停交互。为此，我们首先在最高温线上，根据鼠标在 x 轴上的位置放置一个圆点。我为接下来的更改序列寻找灵感的文章可以在 http://www.d3noob.org/2014/07/my-favourite-tooltip-method-for-line.html 找到。

为了实现这一点，我们需要在 JavaScript 函数中进行两次更新。我们需要添加一些变量，你可以将它们放在 `$.getJSON` 代码块之前：

[点击此处查看代码图片]

```javascript
// add focus circles
var bisectDate = d3.bisector(function(d) { return d.reading_date; }).left,
focusMax = svg.append("g").style("display", "none");
```

`focusMax` 变量创建了我们将用于圆点的 SVG 元素。`bisectDate` 函数是我们根据鼠标位置获取 `reading_date` 的一种方式。你可以在 https://github.com/mbostock/d3/wiki/Arrays 的文档中阅读更多关于使用 D3 对数组进行二分法（bisecting）的内容。

变量就绪后，我们就可以捕获鼠标事件并绘制圆点了。将以下代码放在 `$.getJSON` 函数的末尾：

#### 列表 3.5 为最高温线添加焦点圆点

[点击此处查看代码图片]

```javascript
// append the circle at the intersection
focusMax.append("circle")
.attr("class", "y")
.style("fill", "none")
.style("stroke", "black")
.attr("r", 4);

// append a rectangle to capture mouse
svg.append("rect")
.attr("width", width)
.attr("height", height)
.style("fill", "none")
.style("pointer-events", "all")
.on("mouseover", function() {
  focusMax.style("display", null);
})
.on("mouseout", function() {
  focusMax.style("display", "none");
})
.on("mousemove", mousemove);

function mousemove() {
  var x0 = x.invert(d3.mouse(this)[0]),
      iMax = bisectDate(readings[0].values, x0, 1),
      d0Max = readings[0].values[iMax - 1],
      d1Max = readings[0].values[iMax],
      dMax = x0 - d0Max.reading_date > d1Max.reading_date - x0 ? d1Max: d0Max;

  focusMax.select("circle.y")
  .attr("transform",
        "translate(" + x(dMax.reading_date) + "," +
        y(dMax.reading_value) + ")");
}
```

刷新页面，你应该能够在图表上移动鼠标，并看到一个圆点沿着红线追踪（见[图 3.3](#)）。

![](img/1e4cbfbd882e2fabc1446128283888f8_63_0.png)

> **代码检查点**
>
> 要查看此阶段的代码，请访问 [https://github.com/DataVizToolkit/weather/tree/ch03.5](https://github.com/DataVizToolkit/weather/tree/ch03.5)。

### 调整 3：添加圆点以突出显示最低气温

既然我们已经突出了最高气温，我们也应该突出显示最低气温。我们可以借鉴上一步的操作来添加第二个圆点。首先，我们定义另一个名为 `focusMin` 的 SVG 元素。将其放在 `focusMax` 变量定义之前：

[点击此处查看代码图片](#)

```javascript
focusMin = svg.append("g").style("display", "none"),
```

然后，像之前为最高温线所做的那样，我们将该圆点添加到最低温线上。将其与对应的 `focusMax` 代码放在一起：

```javascript
focusMin.append("circle")
  .attr("class", "y")
  .style("fill", "none")
  .style("stroke", "black")
  .attr("r", 4);
```

为 `focusMin` 添加与 `focusMax` 事件镜像的 `mouseover` 和 `mouseout` 事件。例如，如下所示：

[点击此处查看代码图片](#)



### 微调 4：添加显示温度变化的文本

我们已经有了两个用于突出显示当天最高温和最低温的焦点。然而，我们需要通过观察图表才能大致感觉到任何给定日期温度之间的差异。让我们计算并显示实际值。

首先，我们需要在最高温圆圈上附加一个文本标签。我们需要定义 `y1` 和 `y2` 来指定文本标签的宽度。我们可以将这些行放在已有的 `focusMax.append` 之后：

```javascript
// append a text label to the max temp line for the daily temp change
focusMax.append("text")
.attr("class", "y1")
.style("stroke", "white")
.style("stroke-width", "3.5px")
.style("opacity", 0.8)
.attr("dx", 8)
.attr("dy", "-.3em");
focusMax.append("text")
.attr("class", "y2")
.attr("dx", 8)
.attr("dy", "-.3em");
```

接下来，我们在 `mousemove()` 函数内部计算温度变化。这段代码使用了 `dMax` 和 `dMin` 变量，因此它需要放在这些变量的定义之后。将 `dMax` 定义末尾的分号改为逗号，并添加这一行：

```javascript
delta = (dMax.reading_value - dMin.reading_value).toFixed(1);
```

最后，我们填充标签的文本。将此部分放在 `mousemove()` 函数的末尾：

```javascript
focusMax.select("text.y1")
.text(delta + '°')
.attr("transform",
"translate(" + x(dMax.reading_date) + "," +
y(dMax.reading_value) + ")");
focusMax.select("text.y2")
.text(delta + '°')
.attr("transform",
"translate(" + x(dMax.reading_date) + "," +
y(dMax.reading_value) + ")");
```

刷新页面，你应该能看到图 3.5。

![图 3.5 添加温度变化值](img/1e4cbfbd882e2fabc1446128283888f8_66_0.png)

> 代码检查点

要查看此阶段的代码，请访问 [https://github.com/DataVizToolkit/weather/tree/ch03.7](https://github.com/DataVizToolkit/weather/tree/ch03.7)。

### 微调 5：在焦点圆圈之间添加一条线

带有温度变化值的标签很不错，但我认为我们还可以做一项改进，以帮助展示每日温度变化的幅度大小。我们可以在两个焦点之间绘制一条垂直线。

首先，我们在 `focusMax` 行中再附加一个元素：

```javascript
// append the line between the max and min temperature circles
focusMax.append("line")
    .attr("class", "x")
    .style("stroke", "black")
    .style("stroke-dasharray", "3,3")
    .style("opacity", 0.5)
    .attr("y1", 0)
    .attr("y2", height);
```

然后我们在 `mousemove()` 函数内部进行最后一项更新：

```javascript
focusMax.select(".x")
    .attr("transform",
        "translate(" + x(dMax.reading_date) + "," +
        y(dMax.reading_value) + ")")
    .attr("y2", y(dMin.reading_value) - y(dMax.reading_value));
```

刷新页面，如图 3.6 所示，你应该能看到包含焦点、温度变化标签以及点之间虚线的最终版本。

![图 3.6 包含焦点、标签和线的最终版本](img/1e4cbfbd882e2fabc1446128283888f8_67_0.png)

### 代码检查点

要查看此阶段的代码，请访问 [https://github.com/DataVizToolkit/weather/tree/ch03.8](https://github.com/DataVizToolkit/weather/tree/ch03.8)。

### 本章小结

在本章中，我们研究了一个新的数据集——来自全球历史气候网络（Global Historical Climatology Network）的历史天气读数。我们为天气可视化创建了一个新的 Rails 应用。我们从一个简单的折线图开始并进行迭代。初始版本是尽可能简单的折线图。我们在该基础上进行了几次小的更新。我希望通过这一系列更新，您能够理解 D3 是如何处理数据和视觉元素的。

# 第 4 章 处理大数据集

本章将更多地关注数据本身而非其呈现方式。在现实世界中，数据会增长，而且增长速度可能很快。能够处理大数据集以及包含原始数据的大文件可能是一个挑战。在本章中，我们将围绕大数据集讨论版本控制、存储、性能和基准测试。

## Git 与大文件

Git 可以处理你要求它处理的任何内容，包括二进制文件和超大文件。然而，远程托管的 Git 服务可能会施加大小限制。例如，GitHub 和 Stash 将文件限制在 100 MB 以内。

在提交所有内容之前，这里有几点需要考虑。数据文件可能是某个时间点的快照，或者仅用于引导或初始化数据库。出于这个原因，你可能不需要或不希望所有文件都受到版本控制。该数据文件在一年后是否仍然有用？如果是，那么尽管提交它；否则，请考虑将其排除在版本控制仓库之外。

将大文件推送到远程端还意味着其他所有人必须拉取该大文件，因此提前给予友好的提醒会很有帮助。

解决空间限制的一个方案是 Git LFS，也称为 `git-lfs`。“LFS”代表大文件存储（large file storage）。这是一个必须单独安装的 Git 扩展。以下是 Git LFS 帮助文档对该扩展的描述：

Git LFS 是一个与 Git 仓库关联地管理和版本化大文件的系统。Git LFS 不将大文件作为 blob 存储在 Git 仓库中，而是在仓库中存储特殊的“指针文件”，同时将实际的文件内容存储在 Git LFS 服务器上。当需要时（例如检出包含大文件的 Git 分支时），大文件的内容会自动下载。

Git LFS 通过使用“smudge”过滤器根据指针文件查找大文件内容，以及使用“clean”过滤器在大文件内容更改时创建新版本的指针文件来工作。它还使用 pre-push 钩子，在包含新大文件版本的提交即将推送到相应的 Git 服务器时，将大文件内容上传到 Git LFS 服务器。

与 Git 类似，Git LFS 命令分为高级（“porcelain”）命令和低级（“plumbing”）命令。

你可以本地使用 Git LFS，也可以结合远程托管的 Git LFS 服务使用。GitHub 现在支持 Git LFS，但 Heroku 不支持。

## 其他 Git 扩展

还有一些其他用于处理大文件的 Git 扩展：Git Media、Git Bigstore 和 Git Fat 是其中几个。使用这些工具的效果可能会有所不同。

如果你提交了一个过大的文件，你需要将其从 Git 及其仓库的历史记录中删除。请参考 BFG ([https://rtyley.github.io/bfg-repo-cleaner/#usage](https://rtyley.github.io/bfg-repo-cleaner/#usage)) 和 GitHub 帮助文档 ([https://help.github.com/articles/removing-files-from-a-repository-s-history/](https://help.github.com/articles/removing-files-from-a-repository-s-history/)) 以了解如何从仓库历史中删除文件。

## 云存储

另一种文件存储选择是云端。你可以将文件放在 Amazon S3、Google gcloud 或 CDN（内容分发网络）中。将文件托管在云端的几个关键好处是：它们不会使你的 git 仓库变得臃肿，且文件不会传播到所有应用服务器主机上。你可以通过 HTTP 或供应商的 SDK 获取文件以加载数据库。

## 热链接（Hotlinking）

你可能根本不需要从远程服务器拉取文件。本书中使用的所有数据文件都可以在 data.gov 获取，我们可以直接从各个供应商那里读取文件。这种方法的缺点是你需要维护从应用服务器到远程文件和数据库主机的开放连接，并且会将整个文件吸入内存。

你可以将过程拆分，使用 `wget` 或 `curl` 将文件下载下来，然后在数据加载完成后将其删除。对于较大的文件，我建议这样做。热链接更多地适用于较小的文件，或者当你受限于文件系统时。代码清单 4.1 展示了一个 rake 任务示例，它拉取 1940 年的天气数据（约 1400 万条记录，未压缩前约 500 MB），并在内存中处理该文件。

**代码清单 4.1** 获取并加载远程压缩文件的 Rake 任务

```ruby
desc "Fetch and load a remote compressed file"
task :import_noaa_weather_via_http => :environment do
  require 'csv'
  require 'net/http'

  CONN = ActiveRecord::Base.connection
  bulk_insert = lambda { |rows|
    sql = <<-SQL.strip_heredoc
    INSERT INTO weather_readings (station, reading_date, reading_type,
    reading_value, measurement_flag, quality_flag, source_flag,
    observation_time, created_at, updated_at)
    VALUES #{rows.join(',')}
    SQL
    CONN.execute(sql)
  }
  uri = URI("http://www1.ncdc.noaa.gov/pub/data/ghcn/daily/by_year/1940.csv.gz")
  gzip = Net::HTTP.get(uri)
  data = ActiveSupport::Gzip.decompress(gzip)
  rows = []
  n = 0
  CSV.parse(data) do |row|
    station = CONN.quote(row[0])
    date_parts = row[1].match(/(\d{4})(\d{2})(\d{2})/)
    reading_date = CONN.quote("#{date_parts[1]}-#{date_parts[2]}-#{date_parts[3]}")
    reading_type = CONN.quote(row[2])
    reading_value = Integer(row[3])
    measurement_flag = CONN.quote(row[4])
    quality_flag = CONN.quote(row[5])
    source_flag = CONN.quote(row[6])
    observation_time = row[7].nil? ? 'NULL' : row[7]
    fields = "(#{station}, #{reading_date}, #{reading_type}, "
    fields += "#{reading_value}, #{measurement_flag}, "
    fields += "#{quality_flag}, #{source_flag}, "
    fields += "#{observation_time}, NOW(), NOW())"
    rows << fields
    n += 1
    if n % 5000 == 0
      bulk_insert.call(rows)
      rows.clear
    end
  end
  bulk_insert.call(rows)
end
```



```
require 'benchmark'
def benchmark(n, &block)
Benchmark.bm do |x|
x.report do
n.times { block.call }
end
end
end
```

运行此 rake 任务 (`bundle exec rake db:seed:import_noaa_weather_via_http`) 以导入 1940 年的天气数据。运行需要一些时间。或者，您可以通过 `pg_restore` 在极短时间内加载数据。

```
pg_restore -v -c -d weather_development -j3 db/data_files/weather_readings.dump
```

> **代码检查点**
若要查看此阶段的代码，请访问 https://github.com/DataVizToolkit/weather/tree/ch04.1。

## 基准测试 (Benchmarking)

ActiveRecord 提供了一个辅助函数 `ActiveRecord::Base.connection#quote`，它可以为您对字符串进行转义。它还足够智能，可以在适用时填充 `NULL` 值（而不是空字符串）。这很棒，我很开心能发现它。

不过，我们需要读取大量数据，而且由于我们将多次调用该方法，我们应该关注它的性能如何。幸运的是，Ruby 在标准库中提供了运行基准测试的能力，因此我们可以回答这类问题。事实上，我在主目录的 `.irbrc` 文件中加入了这段代码，以便可以轻松地执行此操作：

您可以通过如下的一行代码调用它：

```
benchmark(10) { puts 1 }
```

当然，您也可以将其拆分为多行，并在块中评估您的实际代码。

## 基准测试与对比

那个基准测试辅助函数很方便，我也经常使用。不过，您得自己进行比较。感谢 Evan Phoenix，我们有另一个可以进行更详细比较的基准测试 gem：`benchmark-ips`。您可以像这样在 Gemfile 的 development 和/或 test 组中包含 `benchmark-ips` gem：

```
gem 'benchmark-ips', :group => :development
```

运行 bundle install 然后进入 Rails 控制台。有了这个新工具，我们可以像这样进行 A/B 测试：

### 示例 4.2 基准测试并对比字符串转义方法

[点击此处查看代码图片](link)

```
CONN = ActiveRecord::Base.connection; nil
str = 'foo'
def safe_string(str)
str.nil? ? 'NULL' : "'#{str}'"
end
Benchmark.ips do |bm|
bm.report 'ActiveRecord::Base.connection#quote' do
CONN.quote(str)
end

bm.report 'safe_string method' do
safe_string(str)
end

bm.compare!
end
```

以下是对比结果：

[点击此处查看代码图片](link)

```
Calculating -------------------------------------------
ActiveRecord::Base.connection#quote
8.425k i/100ms
safe_string method 14.442k i/100ms
-------------------------------------------------
ActiveRecord::Base.connection#quote
330.841k (± 9.3%) i/s - 1.643M
safe_string method 1.394M (±15.3%) i/s - 6.744M

Comparison:
safe_string method: 1394023.4 i/s
ActiveRecord::Base.connection#quote: 330841.5 i/s - 4.21x slower
```

结果出来了，对于 ActiveRecord 的辅助方法来说情况不容乐观。`quote` 方法很强大，但它做了很多我们不需要的操作。这降低了它的速度，而当我们有大型文件需要解析时，我们希望尽可能快地完成。

## 对一切进行基准测试

了解您的瓶颈。

并非每个项目都需要高性能吞吐量，而且这并不是 Ruby 的强项。然而，您仍然应该知道何时以及如何压榨出更高的性能。任何您将重复执行的计算或转换都应该经过评估和基准测试。

## 使用 Ruby Prof 进行分析 (Profiling)

您可以通过分析代码的执行情况来感知主要瓶颈在哪里。目前有几种可用的分析工具。一个很好的起点是 `ruby-prof` gem。将其添加到 Gemfile 并运行 `bundle install`：

```
gem 'ruby-prof', :group => :development
```

安装 `ruby-prof` gem 后，分析代码就像在您想要分析的代码段前后添加几个语句一样简单。您可以在 Rails 环境中进行分析，也可以创建一个单独的小脚本来仅分析一段代码，如下所示：

```
require 'ruby-prof'
require 'date'

RubyProf.start

str = "17630104"
date = Date.parse(str)

result = RubyProf.stop
printer = RubyProf::GraphPrinter.new(result)
printer.print(STDOUT)
```

当我们运行它时，我们看到 `Date#parse` 做了很多工作，包括使用了大量的正则表达式。它需要弄清楚日期是什么格式才能知道如何解析它。我们可以做得更好，使用单个正则表达式将字符串切分。我很久以前就学到了这个技巧（通过吃亏学到的），这就是为什么您在数据加载 rake 任务中会看到那个古怪的正则。

## 对日期解析进行基准测试

为了让我们准确知道情况如何，让我们将日期解析方法并排进行基准测试。您可以在 `rails console` 中运行此代码：

```
str = "17630104"
Benchmark.ips do |bm|
bm.report 'Date Parse Regex' do
date_parts = str.match(/(\d{4})(\d{2})(\d{2})/)
date = "#{date_parts[1]}-#{date_parts[2]}-#{date_parts[3]}"
end

bm.report 'Date#parse' do
date = Date.parse(str).to_s(:db)
end

bm.compare!
end
```

运行后您将得到以下结果：

```
Calculating --------------------------------
Date Parse Regex 6.788k i/100ms
Date#parse 2.311k i/100ms
-------------------------------------------
Date Parse Regex 171.007k (±10.1%) i/s - 848.500k
Date#parse 29.572k (±10.9%) i/s - 145.593k

Comparison:
  Date Parse Regex: 171006.9 i/s
  Date#parse: 29571.6 i/s - 5.78x slower
```

正则表达式有时看起来像魔法，但正如您所见，有时增加的复杂性是值得的。此外，还有像 http://rubular.com 这样的在线工具，可以通过实时测试来帮助您构建正则表达式。

### 代码检查点

若要查看此阶段的代码，请访问 https://github.com/DataVizToolkit/weather/tree/ch04.2。

## 查询“大数据”

我对“大数据”加引号是因为这个词现在被过度使用了。不过，1940 年的 NOAA 天气数据确实有超过 1400 万条记录，这绝非少量数据。为了确保在处理这些记录时尽可能高效，我们现在需要考虑几件事。

## 在模型中使用 Scope

我们有一个很长的 finder 方法，它将几个组件链在一起以获取温度读数，而且我们把它放在了控制器中。我们应该将其重构到模型中——通常我们要避免在控制器中放入业务逻辑。其理念是，控制器的存在是为了在模型和视图之间调度数据。目前控制器成了主力，而模型没有任何领域知识。

我们可以通过使用 ActiveRecord scopes 来改变这一点，并使控制器变得更简单且更灵活。我倾向于将这些 scope 放在模型类的顶部，位于关联定义之下。将以下内容添加到 `WeatherReading` 模型中：

点击此处查看代码图片

```
scope :temps, -> { where(reading_type => ["TMAX", "TMIN"]) }
scope :with_weather_station, -> { joins(:weather_station) }
scope :with_fields, -> { select("weather_readings.id, reading_date, reading_type, reading_value, source_flag, latitude, longitude, elevation, name") }
scope :for_station, ->(station) { station }
with_weather_station.with_fields.where("weather_stations.name = ?", station) }
scope :sorted, -> { order("reading_type, reading_date") }
scope :for_year, ->(year) { where(reading_date >= Date.new(year, 1, 1)..Date.new(year+1, 1, 1)) }
```

这六个 scope 涵盖了大量操作。请参考示例 3.3 查看原来在控制器中的 finder 方法。下面是新的、更精简的控制器。

点击此处查看代码图片

```
class WeatherController < ApplicationController
  def index; end
  def data
    year = params[:year] || 1836
    readings = WeatherReading.temps.for_station('MILAN').for_year(year).sorted
    render :json => { :readings => readings }
  end
end
```



可以看到，这些作用域极大地简化了控制器。如果你查看模型中的`for_station`作用域，你也会发现我们在定义时能够将一些作用域进行嵌套。

作用域的另一个好处是，模型现在拥有了一些领域知识。它知道自己需要能够回答一些问题。我们也可以更轻松地提出这些问题。我们可以编写测试以确保获得预期的结果，并且可以轻松地在 Rails 控制台中运行查询。

当我们运行该查询时，会发现它需要运行一段时间。

### 代码检查点

要查看此阶段的代码，请访问 [https://github.com/DataVizToolkit/weather/tree/ch04.3](https://github.com/DataVizToolkit/weather/tree/ch04.3)。

## 添加索引

并非所有用于过滤查询的字段都已建索引。具体来说，在`weather_readings`表中，`reading_date`和`reading_type`字段用于过滤查询，但两者都没有索引。`weather_stations`表中的`name`字段也是如此。

你可以对查询执行`EXPLAIN ANALYZE`，以查看查询优化器如何执行查询。执行后，你会看到我们在两个表上都进行了表扫描。这可不好。有关`EXPLAIN ANALYZE`和查询规划的更多信息，请参阅[附录 B](link)，“[Postgres 简述](link)”。

## 单个索引

Postgres 拥有非常好的查询引擎。它在执行查询时可以使用多个索引。添加索引也是一件非常容易的事情，我们可以使用 ActiveRecord 迁移来完成。使用 Rails 生成器创建迁移（`rails g migration add_index_to_weather_readings`）：

[点击此处查看代码图片](link)

```ruby
class AddIndexToWeatherReadings < ActiveRecord::Migration
  def change
    add_index :weather_readings, :reading_date
    add_index :weather_readings, :reading_type
  end
end
```

运行迁移（`bundle exec rake db:migrate`）。对包含超过 1400 万条记录的表中的这些字段建立索引将需要一些时间，但应该能够顺利完成。ActiveRecord 迁移很可能是 Rails 的杀手级特性。

## 复合索引

因为我们构建的查询会同时按`reading_date`和`reading_type`过滤结果，所以我们或许可以受益于许多数据库（包括 Postgres）提供的另一个特性：复合索引。这些索引包含多个列。我们可以编辑迁移并重新运行。在编辑之前，我们需要先回滚它（`bundle exec rake db:rollback`）。这将撤销迁移。完成后，你可以将迁移更新为如下所示：

[点击此处查看代码图片](link)

```ruby
class AddIndexToWeatherReadings < ActiveRecord::Migration
  def change
    add_index :weather_readings, [:reading_date, :reading_type]
  end
end
```

使用此版本的迁移，只会创建一个索引。为所有数据建立索引仍需要一些时间。

> **代码检查点**
> 
> 要查看此阶段的代码，请访问 https://github.com/DataVizToolkit/weather/tree/ch04.4。

## 当基准测试和统计数据说谎时

所有这些基准测试和性能分析技术都非常有用，但它们也可能有点误导性。你的本地开发环境可能与预发布和生产环境大不相同。

你的数据库配置可能不同。希望你的生产数据库运行在专用主机上。这意味着系统 IO 也可能非常不同。我在对各种天气数据加载 rake 任务实现进行基准测试时就看到了这一点。在最小的 Amazon EC2 实例上运行，配合小型 Amazon RDS Postgres 服务器，比在我笔记本电脑上运行所有内容快了一倍。

我的笔记本电脑有一个优势，那就是 Amazon 主机并非在物理磁盘上托管。云托管通常使用网络存储设备。你无法为你的云切片拥有物理磁盘。因此，你会有更多的磁盘读取延迟。

这些只是你的开发环境和生产环境之间可能存在差异的几个方面。我想让你记住的主要一点是，你确实应该对所有东西进行基准测试——而不仅仅是在本地以开发模式运行。使用预发布环境，并使用真实数据。

在将代码投入实际运行之前，对其行为有一个真实的预期是无价的。在对性能敏感的 Web 应用程序中，负载测试和代码性能分析也有助于识别瓶颈。Apache Bench 简单易用，适合进行负载测试。Ruby-prof 和 mini-profiler 是可以在代码运行时对其进行性能分析以帮助识别瓶颈的工具。

当然，问题仍然可能发生，但在真实环境中使用真实数据进行测试也有助于避免危机。

## 总结

在本章中，我涵盖了与处理大型数据集相关的大量不同类型的信息。它绝非严谨或完整。相反，它旨在揭示你触手可及的能力。

探索你的代码库。对你认为可能低效的东西进行基准测试和性能分析。查看服务器日志以了解查询执行时间，并对这些查询进行性能分析。

你不必解决所有问题或重构所有代码，但你可以从最糟糕的根源——效率最低的代码——入手。这也可以避免你启动一个会锁定数据库、占用 CPU 或填满磁盘的任务。

或者我听说是这样。

# 第二部分：在 Rails 中使用 SQL

第一部分专门讲解如何使用 ActiveRecord 进行所有数据访问。这对于你需要做的大部分工作都效果很好。随着你的应用程序不断增长，你需要向数据提出的问题变得越来越复杂，你可能会开始发现 ActiveRecord 开始碍事，或者无法轻松完成你需要它做的事情。

在[第 5 章，“窗口函数、子查询和公用表表达式”](#)中，我们为编写原始 SQL 奠定基础，并讨论用户定义函数、窗口函数、子查询和公用表表达式。如果你不知道这些是什么，不用担心。你会知道的。我们在本章结尾通过构建一个热力图来可视化温度来结束本章。

在[第 6 章，“弦图”](#)中，我们为一个航班离场数据创建新的 Rails 应用程序，并构建我最喜欢的可视化之一——弦图。在[第 7 章，“Postgres 中的时间序列聚合”](#)中，我们继续使用这个航班离场应用程序，看看单架飞机的利用率——它何时在使用中，何时处于闲置状态？我们构建一个时间线来查看。

最后，在[第 8 章，“使用单独的报表数据库”](#)中，我们将学习如何使用单独的数据库模式将报表活动与常规应用程序活动隔离，以最大程度地减少繁重的报表查询对用户的影响。

让我们开始编写一些 SQL 吧！

# 第 5 章。窗口函数、子查询和公用表表达式

这是我开始真正兴奋起来的地方！我喜欢 Rails，也喜欢 Postgres。在本章中，我们通过创建自己的函数来教 Postgres 新的技巧。我们还将讨论窗口函数，我认为它们非常酷。在深入探讨之前，让我们谈谈如何将原始 SQL 的使用与 ORM（在我们的例子中是 ActiveRecord）混合使用。为此，我们将在两个应用程序之间来回切换一下，然后在本章最后确定下来，创建一个称为热力图的可视化。

## 为什么使用 SQL？

这对某些开发者来说绝对是一个令人困扰的话题。不过，情况是这样的。你来决定代码在哪里运行。有时 ActiveRecord 会碍事，或者无法做你想让它做的事情。你有一个强大的数据库，那就使用它吧！

使用 ORM 的一个理由是，查询细节被抽象掉了，因此你可以在对象中拥有一个更通用的接口。这很好，但数据库可移植性的承诺有点难以实现。

## 数据库可移植性是一个谎言

你上一次将应用程序从一种数据库类型迁移到另一种数据库类型是什么时候？在我大约 15 年的编程生涯中，我做过几次。这并不像仅仅更改 gem 和 database.yml 配置文件那么简单。完全不是。

不同的数据库有不同的特性。它们有不同的数据类型。它们处理排序的方式不同（例如，空值在结果的开头或结尾）。它们处理时间戳的方式不同。Postgres 时间戳有微秒精度，而 MySQL 的精度只能到秒。

如果你正在迁移到不同的数据库，甚至只是升级主版本，那么很有可能你需要编写一些东西来帮助完成过渡。我进行的每一次数据库更换，即使使用了专门为此迁移编写的工具，我也不得不进行大量的人工干预。

所以，如果我们把数据库可移植性的承诺放在一边，ORM 最终成为了一种工具，用于抽象掉繁琐的连接细节，并以面向对象的方式轻松地与数据交互。ActiveRecord（gem）实现了 Active Record（模式）。这只是意味着它将关系数据库中的数据存储在内存中，并理解如何将 CRUD（创建、读取、更新、删除）操作从内存对象转换（持久化）到数据库。

我应该在这里指出，在 Rails 中，并非所有对象都需要存储在数据库中。拥有一个不存放在数据库中的模型是完全可以的。

## 在 ActiveRecord 上绊倒

让我们看看 Active Record 查询接口指南（http://guides.rubyonrails.org/active_record_querying.html）的“连接表”部分中的两个例子。你能看看这个并说出发生了什么吗？

```ruby
Category.joins(:articles)
```

这看起来很简单，对吧？我们要将 articles 和 categories 连接在一起。如果在模型中指定了关联，ActiveRecord 就知道要根据哪个外键进行连接。这是生成的 SQL

上述语句。

[点击此处查看代码图片](link)

```
    SELECT categories.* FROM categories
    INNER JOIN articles ON articles.category_id = categories.id
```

这个呢？

[点击此处查看代码图片](link)

```
    Article.joins(comments: :guest)
```

这个需要你稍微多想一下，对吧？Article 关联到 comments，comments 再关联到 guests。同样，这些关联关系在模型中定义好了，所以 ActiveRecord 知道正确的外键。我必须承认，我更喜欢用旧式的 hashrocket 写法来编写哈希的键/值对。那些成对的冒号在我看起来很奇怪。扯远了。以下是对应的 SQL。

[点击此处查看代码图片](link)

```
    SELECT articles.* FROM articles
    INNER JOIN comments ON comments.article_id = articles.id
    INNER JOIN guests ON guests.comment_id = comments.id
```

到目前为止我们做得还不错。第二个例子需要我们多想一点，但也不是太难。那这个例子呢？

[点击此处查看代码图片](link)

```
    Category.joins(articles: [{ comments: :guest }, :tags])
```

嗯。如果不查文档的话，我还真不太确定这段代码的预期行为是什么。文档上说这是一个嵌套连接（nested join），所以我们在构建一条连接链。这个查询已经开始变得相当庞大和复杂了。以下是实际生成的 SQL。

[点击此处查看代码图片](link)

```
    SELECT categories.* FROM categories
    INNER JOIN articles ON articles.category_id = categories.id
    INNER JOIN comments ON comments.article_id = articles.id
    INNER JOIN guests ON guests.comment_id = comments.id
    INNER JOIN tags ON tags.article_id = articles.id
```

我强烈建议你在编写数据库查询时要深思熟虑。当你开始用 ActiveRecord 生成复杂的 SQL 语句时，不妨考虑一下，直接编写 SQL 查询可能更值得。我不知道你怎么想，但我在看到第二个例子时不得不停下来想一想。第三个例子我还得去查文档。真是令人头疼。

未来的你和其他开发者会感谢你写的代码清晰明了，让他们不必费额外的力气去理解代码的意图。

你可以在[附录 C](link)的 "[SQL 连接概述](link)" 中了解更多关于连接的信息。

## 用户自定义函数

好的，既然我们已经介绍了一些脱离 ActiveRecord 舒适区来编写原始 SQL 的理由，那我们再来挑战一个神圣不可侵犯的领域吧。

你可以教 Postgres 新的技巧。方法就是创建你自己的函数。你可能会问，什么是函数？在其他数据库中它可能被称为存储过程（Stored Procedure）。根据 Postgres 文档，这些用户自定义函数简单来说就是"执行任意一组 SQL 语句"。

## 为什么需要自定义函数？

当你需要用复杂的公式计算一个值时，通常会用到自定义函数。你也可以在函数中执行基本查询，但这实际上并不是最高效的方式。关于视图（Views）和物化视图（Materialized Views）的更多信息，请参阅附录 B "Postgres 简要概述"。

## 异端邪说！

是的，我知道，建议你把业务逻辑从应用程序中抽出来塞进数据库是离经叛道的。我并不是建议你把**所有**的业务逻辑都放在数据库里。我是在说这是一个你可以使用的工具，有时候你可能会发现它很有用。

## 怎么做？

以下是一个来自 Postgres 文档的非常简单的例子，虽然有点刻意为之。`$$` 是 Postgres 中另一种字符串引用方式。

[点击此处查看代码图片]

```
CREATE FUNCTION one() RETURNS integer AS $$
SELECT 1 AS result;
$$ LANGUAGE SQL;

SELECT one();

 one
-----
   1
```

这个函数所做的就是返回一个 1。它是最孤独的函数，不是吗？我们永远不需要这个，但我们可能*确实*想要计算一个数值。那些奇怪的美元符号就是引号。

在住宅销售数据中，我们有平均房屋销售金额。我想知道这些社区的按揭贷款月供会是多少。计算公式如下：

![](img/1e4cbfbd882e2fabc1446128283888f8_79_0.png)

- $r$ 是**月**利率
- $N$ 是月供期数（贷款期限）
- $P$ 是借款金额（本金）

把这个公式内联到 SQL 里有点麻烦。我们可以在 Rails 应用中计算，这对你的用例来说也许完全可行。但如果我们想根据这个计算结果来过滤查询呢？实际上我就遇到过一个项目需要这样做。

我们可以轻松地在数据库中完成这个计算。我们只需要创建一个新函数来实现它。别担心，这并不像一开始听起来那么吓人。我们很快就会创建迁移文件，但首先让我们来看看这个函数。

[点击此处查看代码图片]

```
CREATE OR REPLACE FUNCTION pmt(
  interest double precision,
  principal integer)
RETURNS numeric AS $$
SELECT ROUND(CAST((interest/100/12 * principal) / (1 - ((1 + (interest/100/12)) ^ -360)) AS numeric), 0)
```

这次我用了 CREATE OR REPLACE。如果你尝试运行迁移而函数已经存在的话，Postgres 会报错。这也是更新函数的方式。注意函数名是*连同*参数类型一起定义的。所以这个函数被称为 `pmt(double precision, integer)`。

将按揭月供与其他数据一起获取，只需在查询中包含它即可。实际上，让我们看看最贵的 5 个邮编区域。我们可以通过运行 `rails dbconsole` 进入 Postgres 的 psql 控制台。关于 SQL 编辑器的更多信息，请参阅[附录 B "Postgres 简要概述"](Appendix B, "Brief Postgres Overview,")。

```
SELECT id, year, jurisdiction, zipcode, median_value, pmt(4.25, median_value::int)
FROM sales_figures
WHERE median_value > 999
ORDER BY 3, 6
LIMIT 5;
```

我们将 `median_value` 存储为浮点数（double precision），所以需要将其转换为整数，因为 `pmt(double precision, integer)` 要求本金为整数类型。你可能会想，为什么要多此一举地转换类型呢？按揭贷款计算中的本金通常是一个整数。房地产的成交价格通常不会有"零头27美分"。然而，数据中的中位值是计算出来的。其中的小数部分被视为舍入误差且不重要，因此可以安全地将中位值转换为整数。如果我们不转换为整数，Postgres 会报错，告诉我们不存在 `pmt(double precision, double precision)` 函数。

我们可以按字段名排序，也可以按字段（或值）在查询中的位置排序。当我们有一个计算字段且不想在排序中重复写一遍时，这种方式非常方便。只是要确保在更改查询中字段的顺序或数量时，同步更新排序规则。

如果你好奇的话，以下是查询结果。

| id | year | jurisdiction | zipcode | total_sales | median_value | pmt |
|:---|:---|:---|:---|:---|:---|:---|
| 277 | 2012 | Montgomery | 20818 | 24 | 933500 | 4592 |
| 398 | 2012 | Talbot | 21662 | 10 | 890000 | 4378 |
| 274 | 2012 | Montgomery | 20815 | 301 | 825000 | 4059 |
| 243 | 2012 | Howard | 20777 | 36 | 797500 | 3923 |
| 288 | 2012 | Montgomery | 20854 | 511 | 797000 | 3921 |
| (5 rows) |

## 如何在 Rails 中使用 SQL

在 Rails 中使用原始 SQL 实际上非常简单。我们还可以创建一个迁移来创建 `pmt(double precision, integer)` 函数。数据库迁移可能是我最喜欢 Rails 的地方。

```
rails g migration CreatePMTFunction
```

默认的迁移会创建一个新表。这不是我们这次需要的。这不是一个可逆迁移，所以我们需要指定如何处理函数的创建（up）和销毁（down）。以下是更新后的迁移文件：

```ruby
class CreatePmtFunction < ActiveRecord::Migration
  def up
    # 创建 pmt 函数
    sql = <<-SQL.strip_heredoc
      CREATE OR REPLACE FUNCTION pmt(
      interest double precision,
      principal integer)
      RETURNS numeric AS $$
      SELECT ROUND(
      CAST(
      (interest/100/12 * principal)
      / (1 - ((1 + (interest/100/12)) ^ -360))
      AS numeric), 0)
      $$ LANGUAGE SQL;
    SQL
    execute(sql)
  end

  def down
    # 删除 pmt 函数
    execute("DROP FUNCTION pmt(double precision, integer);")
  end
end
```

`execute` 是 `ActiveRecord::Base.connection.execute` 的快捷方式。你可以完整地写出来，那也没问题。我还用 `strip_heredoc` 加了一点语法糖。这是一个很棒的小技巧，它会去掉 SQL 前面的空格，这样在打印到日志（或标准输出）时会更易读。

既然我们已经创建了自己的函数，还有一件事需要更改。当你运行迁移时，你会看到 `schema.rb` 文件中唯一改变的是文件顶部的 schema 版本。没有关于新函数的记录。我们需要让 schema 转储反映我们所有的数据库对象。你的测试在运行时会加载 `db/schema.rb` 或 `db/structure.sql` 文件。

你可能会问，那个 `structure.sql` 文件是什么？Ruby schema 文件旨在处理所有数据库中最基本的数据库对象。我们已经偏离了这条路径，因此需要切换到能正确表达我们所有数据库对象的 SQL 版本。在你的 `config/application.rb` 文件中添加这行：

```ruby
config.active_record.schema_format = :sql
```

现在当你运行迁移，或者运行 `db:structure:dump` rake 任务时，你将生成 `db/structure.sql` 文件。你可以安全地删除 `db/schema.rb` 文件。你不再需要它了。

## 带有抵押贷款还款额的散点图

既然我们可以计算抵押贷款还款额了，让我们修改散点图来显示这些值。我想做的第一件事是将本章前面的查询放入 `SalesFigure` 模型中。

```ruby
def self.mortgage_payment_data
  sql = <<-SQL.strip_heredoc
    SELECT id, year, jurisdiction, zipcode, total_sales,
    median_value, pmt(4.25, median_value::int)
    FROM sales_figures
    WHERE median_value > 999
    ORDER BY 3, 6;
  SQL
  connection.execute(sql)
end
```

现在我们可以在控制台和控制器中运行这个查询。如果你在控制台中运行它，你会看到你得到一个 `PG::Result` 对象。你可以对它做你想做的任何事情。它只是一个哈希数组。

```ruby
>> data = SalesFigure.mortgage_payment_data
(12.6ms) SELECT id, year, jurisdiction, zipcode, total_sales, median_value, pmt(4.25,
median_value::int)
FROM sales_figures
WHERE median_value > 999
ORDER BY 3, 6

=> #<PG::Result:0x007ff7c1b00458 status=PGRES_TUPLES_OK ntuples=383 nfields=6
cmd_tuples=383>
>> data.first
=> {"id"=>"5", "year"=>"2012", "jurisdiction"=>"Allegany", "zipcode"=>"21539",
"total_sales"=>"8", "median_value"=>"66500", "pmt"=>"327"}
>> data.count
=> 383
```

因为我们绕过了 ActiveRecord 来运行查询，所以我们无法获得它带来的任何好处。结果集中的所有值都是字符串，因为我们没有得到 ActiveRecord 通常对模型字段进行的任何类型强制转换。我们现在可以简化 `scatter_data` 控制器方法。

```ruby
def scatter_data
  data = SalesFigure.mortgage_payment_data
  render :json => { :scatter_data => data }
end
```

现在我们只需要在 `makeScatter()` 函数中做两个小更改：将值强制转换为数值类型，并将 `median_value` 替换为计算出的 `pmt` 字段。

```javascript
var xValue = function(d) { return +d.total_sales;}
```

以及

```javascript
var yValue = function(d) { return +d.pmt;}
```

这两个函数中返回值前面的 `+` 是 D3 的一个便捷功能，用于将字符串强制转换为数字。你也可以使用 JavaScript 的 `parseInt` 函数。

修改后的散点图具有相同的值分布，只是数值低了很多。请参阅图 5.1 了解更新后的散点图。

## **代码检查点**

要查看此阶段的代码，请前往
[https://github.com/DataVizToolkit/residential_sales/tree/ch05.1](https://github.com/DataVizToolkit/residential_sales/tree/ch05.1)。

## **窗口函数**

窗口函数并非 Postgres 独有，但它们是 Postgres 中最令我兴奋的功能之一。事实上，这正是我在催生这本书的 RailsConf 演讲中首先介绍的内容
（[http://confreaks.tv/videos/railsconf2015-making-data-dance](http://confreaks.tv/videos/railsconf2015-making-data-dance)）。Postgres 文档对窗口函数的定义如下：

> *窗口函数*在一组以某种方式与当前行相关的表行上执行计算。
> 这类似于可以使用聚合函数进行的计算。但与常规聚合函数不同的是，使用窗口函数不会导致行被合并为单个输出行——这些行保留各自的独立性。在底层，窗口函数能够访问的不仅仅是查询结果的当前行。

Postgres 文档通常写得很好。这个定义精确地描述了窗口函数是什么——在一组记录上执行的某个计算，并将其放入当前记录中。换句话说，你是将其他行的数据折叠到当前行中。

## **窗口函数精选**

Postgres 中有 11 个可用的窗口函数。其中五个是我称之为 Postgres 窗口函数"精选"的函数。它们是：

- `lead()`
- `lag()`
- `first_value()`
- `last_value()`
- `row_number()`

## Lead 和 Lag

你是否曾希望你能够向前（或向后）查看下一条（或上一条）记录中某个字段的值？你可以在应用程序中编写逻辑，在遍历结果时保留前一个值，但当你可以让数据库直接给你这些值时，这就成了大量不必要的处理。

让我们回到天气应用，看看使用 `lead` 窗口函数的查询是什么样的。在你选择的 SQL 编辑器中（例如 pgAdmin 或 `rails dbconsole`）输入以下查询。这个查询将让你轻松判断每个气象站的温度在一天之间是上升还是下降。

你可以在运行查询前为 `station` 添加一个索引。它仍然会进行全表扫描，但执行速度会稍快一些。

```sql
SELECT id, station, reading_date, reading_value,
lead(reading_value) OVER (PARTITION BY station ORDER BY reading_date) AS
next_reading_value
FROM weather_readings
WHERE reading_type = 'TMAX'
LIMIT 5;
```

| id | station | reading_date | reading_value | next_reading_value |
|---|---|---|---|---|
| 17959 | AG000060390 | 1940-01-01 | 224 | 202 |
| 56896 | AG000060390 | 1940-01-02 | 202 | 210 |
| 95806 | AG000060390 | 1940-01-03 | 210 | 191 |
| 134782 | AG000060390 | 1940-01-04 | 191 | 175 |
| 173950 | AG000060390 | 1940-01-05 | 175 | 173 |

(5 行)

## 分区

那个查询中还有一些我没提到的内容。让我们再看一下 Postgres 文档来了解发生了什么。

窗口函数调用总是包含一个 `OVER` 子句，紧跟在窗口函数的名称和参数之后。这在语法上将它与常规函数或聚合函数区分开来。`OVER` 子句确切地决定了查询的行如何被分割以供窗口函数处理。`OVER` 中的 `PARTITION BY` 列表指定将行分成组或分区，这些组或分区共享 `PARTITION BY` 表达式的相同值。对于每一行，窗口函数在与当前行落入同一分区的行上进行计算。

所以实际上，函数的形式是 `LEAD(field) OVER()`。你可以省略分区，Postgres 将使用整张表作为分区。



## First Value 和 Last Value

我 Top 5 列表中的下一组窗口函数可以帮助你查看分区中的第一个或最后一个值。当你需要观察变更事件时，这尤其有用。例如，假设你在建筑物内移动时有一系列位置读数。你可能会在一个房间内有多次读数，然后在另一个房间内又有多次读数。你想知道自己是什么时候从一个房间移动到下一个房间的。

```sql
SELECT id, room,
first_value (id) OVER (PARTITION BY room ORDER BY id) AS entrance_id
FROM readings
```

`first_value()` 将会是你进入每个房间的入口 ID。

## Row Number

我 Top 5 列表中的最后一个窗口函数会告诉你当前行在其分区中的行号。在这个示例中，我们回到了住宅销售应用。将此查询输入到你选择的 SQL 编辑器中。

```sql
SELECT id, jurisdiction, zipcode, median_value,
row_number() OVER(PARTITION BY jurisdiction ORDER BY median_value)
FROM sales_figures
WHERE median_value > 999
LIMIT 10;
```

| id | jurisdiction | zipcode | median_value | row_number |
|----|--------------|---------|--------------|------------|
| 5 | Allegany | 21539 | 66500 | 1 |
| 7 | Allegany | 21555 | 74000 | 2 |
| 9 | Allegany | 21562 | 76000 | 3 |
| 1 | Allegany | 21502 | 98242 | 4 |
| 8 | Allegany | 21557 | 107750 | 5 |
| 4 | Allegany | 21532 | 110000 | 6 |
| 3 | Allegany | 21530 | 113500 | 7 |
| 43 | Anne Arundel | 21225 | 182274 | 1 |
| 32 | Anne Arundel | 21061 | 217695 | 2 |
| 44 | Anne Arundel | 21226 | 217950 | 3 |

`row_number()` 看起来也可以作为一个排名值，事实上它确实如此。不过，两者之间存在细微差别，我们需要一个稍复杂一点的查询来突出这一点。

## 使用子查询

你可以将一个查询嵌套在另一个查询内部。你可能会问，为什么要这样做？你可以通过从一个查询中进行选择来对其进行过滤。例如，我想查看所有 `row_number()` 和 `rank()` 窗口函数结果不同的记录。`rank()` 通常与 `row_number()` 相同，但不同之处在于，当数值相等时，排名也相同——就像两个人共同获得第一名一样。

查询如下所示：

```sql
SELECT * FROM (
SELECT id, jurisdiction, zipcode, median_value,
rank() OVER(PARTITION BY jurisdiction ORDER BY median_value),
row_number() OVER(PARTITION BY jurisdiction ORDER BY median_value)
FROM sales_figures
WHERE median_value > 999
) AS subQ
WHERE rank <> row_number;
```

| id | jurisdiction | zipcode | median_value | rank | row_number |
|----|---------------|---------|---------------|------|------------|
| 95 | Baltimore | 21244 | 170250 | 9 | 10 |
| 256 | Howard | 21723 | 600000 | 19 | 20 |
| 289 | Montgomery | 20855 | 405000 | 19 | 20 |
| 347 | Prince George's | 20785 | 145000 | 8 | 9 |
| 419 | Washington | 21795 | 192500 | 7 | 8 |

我们将主查询包装在另一个查询中，从而将结果限制在`仅`包含 `rank` 和 `row_number` 不同的记录。如果你想查看具体细节，可以运行查询专门查看其中一个管辖区。

子查询是有名称的，如果需要指定字段，你可以使用该命名空间来引用子查询中的字段。我将子查询命名为 `subQ`，但你可以根据实际情况将其命名为任何有意义的名称。

## 公用表表达式 (Common Table Expression)

另一种编写子查询的方法使其更易读且可组合，称为公用表表达式（CTE）。你可能还会看到 CTE 被称为 WITH 查询。以下是 Postgres 文档中关于 WITH 查询的描述：

> WITH 提供了一种编写辅助语句以便在更大查询中使用的途径。这些语句通常被称为公用表表达式或 CTE，可以将其视为定义仅在单个查询中存在的临时表。

嵌套查询可以重写如下：

```sql
WITH subq AS (
  SELECT id, jurisdiction, zipcode, median_value,
  rank() OVER(PARTITION BY jurisdiction ORDER BY median_value),
  row_number() OVER(PARTITION BY jurisdiction ORDER BY median_value)
  FROM sales_figures
  WHERE median_value > 999
)
SELECT * FROM subq WHERE rank <> row_number;
```

结果完全相同。

**注意**
如果你不熟悉 <> 运算符，它是 ANSI SQL 标准中的“不等于”。Postgres 同时支持 <> 和 != 表示不等于。实际上两者我都用，但大于号和小于号键在键盘上更近，对我来说更容易输入。

CTE 的真正好处是在组合更复杂的查询时具有更好的可读性。让我们看看每个管辖区中哪些邮政编码（zip codes）的价格最高。

```sql
WITH subq AS (
  SELECT id, jurisdiction, zipcode, median_value,
  row_number() OVER(PARTITION BY jurisdiction ORDER BY median_value DESC)
  FROM sales_figures
  WHERE median_value > 999
), most_expensive_zipcodes AS (
  SELECT * FROM subq WHERE row_number = 1
)
SELECT id, jurisdiction, zipcode, median_value
FROM most_expensive_zipcodes
ORDER BY median_value;
```

| id | jurisdiction | zipcode | median_value |
|----|-------------|---------|-------------|
| 3 | Allegany | 21530 | 113500 |
| 425 | Wicomico | 21830 | 172450 |
| 110 | Caroline | 21629 | 180450 |
| 385 | Somerset | 21821 | 192500 |
| 413 | Washington | 21756 | 236822 |
| 27 | Anne Arundel | 21035 | 612500 |
| 80 | Baltimore | 21210 | 655100 |
| 243 | Howard | 20777 | 797500 |
| 398 | Talbot | 21662 | 890000 |
| 277 | Montgomery | 20818 | 933500 |

## CTE 与热力图

热力图是一种非常有趣的信息网格可视化方式。数据可以是来自多个不同传感器的每小时数据，其中每个传感器代表网格中的一行，小时代表列。你也可以将日历显示为热力图，就像那个[名]震天下的 GitHub 贡献图一样。

我们拥有天气数据，所以让我们看看温度的热力图是什么样子——如果你愿意的话，可以称之为“热力的热力图”。

### 查询部分

由于我们要制作每日数据的热力图，本质上是在制作一个彩色日历。制作日历首先需要每日数据。让我们回到天气应用。这是一个创建每日最高温度读数的 CTE 查询。我已将其添加在 `WeatherReading` 模型的类方法中。

```ruby
def self.heatmap(station)
  sql = <<-SQL.strip_heredoc
  WITH days AS (
    SELECT dt
    FROM generate_series(
      '18360101'::timestamp, '18361231'::timestamp, '1 day'
    ) AS dt
  ), temperature_readings AS (
    SELECT id, reading_date, reading_value
    FROM weather_readings
    WHERE reading_type = 'TMAX'
    AND station = '#{station}'
    ORDER BY 2
  )
  SELECT tr.*
  FROM temperature_readings tr
  RIGHT JOIN days ON reading_date >= days.dt AND reading_date <= days.dt;
  SQL
  connection.execute(sql)
end
```

该查询构建了两个独立的查询，然后使用 `RIGHT JOIN` 将它们合并在一起。第一个查询 (`days`) 使用 Postgres 的 `generate_series` 函数生成 365 天，对应 1836 年的每一天。我这样做是因为你永远不能假设你的数据是完美的。可能会有缺失的日期，而我希望数据中能代表每一天。

第二个查询 (`temperature_readings`) 提取给定站点的所有最高温度值，并按 `reading_date` 排序。然后 `RIGHT JOIN` 获取我们生成的所有日期，并包含任何符合连接条件的温度读数记录。在这种情况下，结果恰好包含了所有读数，这很理想。

### 控制器与视图

接下来的工作是创建控制器操作。

```ruby
def heatmap; end
def heatmap_data
  data = WeatherReading.heatmap('ITE00100554')
  render :json => data
end
```

接下来，我们需要创建视图和路由。我们可以将第 3 章“处理时间序列数据”中的索引视图文件复制到 `app/views/weather/heatmap.html.erb`，并像之前那样进行修改。我们将要调用的 JavaScript 函数是 `makeHeatMap()`，因此请更新 `heatmap.html.erb` 以调用该函数。

我们需要定义的路由为：

```ruby
get 'weather/heatmap'
get 'weather/heatmap_data', :defaults => { :format => 'json' }
```

最后，我们需要添加一些 CSS 来美化热力图。

```css
// Heatmap
.day {
  fill: #fff;
  stroke: #ccc;
}
.month {
  fill: none;
  stroke: #000;
  stroke-width: 2px;
}
```

### JavaScript 部分

最后我们需要做的是编写生成图表的 JavaScript。我找到了一个分析多年财务数据的示例 (http://bl.ocks.org/mbostock/4063318)。虽然它与我们的需求不完全一致，但这是一个很好的起点。

我们要分析的是温度，因此从数据库中获取的 `reading_value` 需要进行转换。这是第二个需要执行此操作的图表，所以我将该计算从 `makeLineChart()` 中提取出来，为其创建了一个单独的函数。



```markdown
参数前的加号是 D3 提供的一个便捷函数，用于将字符串强制转换为数字。

有了 `fahrenheit` 函数，我们准备好绘制日历热力图了。[Listing 5.1](#listing-51) 展示了代码。你可以在 [Figure 5.2](#figure-52) 中看到最终成品。

## Listing 5.1 热力图 JavaScript

[点击此处查看代码图片](#)

```javascript
function makeHeatMap() {
  var width = 960,
      height = 136,
      cellSize = 17, // cell size
      // blue, green, yellow, orange, red
      colors = ['#0000FF', '#00FF00', '#FFFF00', '#FFA500', '#FF0000'],
      format = d3.time.format("%Y-%m-%d"),
      decimal = d3.format(".1f");

  // draw the year(s)
  var svg = d3.select("body").selectAll("svg")
    .data(d3.range(1836, 1837))
    .enter().append("svg")
    .attr("width", width)
    .attr("height", height)
    .attr("class", "RdYlGn")
    .append("g")
    .attr("transform", "translate(" + ((width - cellSize * 53) / 2) + "," + (height - cellSize * 7 - 1) + ")");

  // year label to the left of the calendar
  svg.append("text")
    .attr("transform", "translate(-6," + cellSize * 3.5 + ")rotate(-90)")
    .style("text-anchor", "middle")
    .text(function(d) { return d; });

  // fill in the calendar(s)
  var rect = svg.selectAll(".day")
    .data(function(d) { return d3.time.days(new Date(d, 0, 1), new Date(d + 1, 0, 1)); })
    .enter().append("rect")
    .attr("class", "day")
    .attr("width", cellSize)
    .attr("height", cellSize)
    .attr("x", function(d) { return d3.time.weekOfYear(d) * cellSize; })
    .attr("y", function(d) { return d.getDay() * cellSize; })
    .datum(format);

  // mouseover title
  rect.append("title")
    .text(function(d) { return d; });

  var monthPath = function(t0) {
    var t1 = new Date(t0.getFullYear(), t0.getMonth() + 1, 0),
        d0 = t0.getDay(), w0 = d3.time.weekOfYear(t0),
        d1 = t1.getDay(), w1 = d3.time.weekOfYear(t1);
    return "M" + (w0 + 1) * cellSize + "," + d0 * cellSize
      + "H" + w0 * cellSize + "V" + 7 * cellSize
      + "H" + w1 * cellSize + "V" + (d1 + 1) * cellSize
      + "H" + (w1 + 1) * cellSize + "V" + 0
      + "H" + (w0 + 1) * cellSize + "Z";
  };

  // darker line to separate the months of the year
  svg.selectAll(".month")
    .data(function(d) { return d3.time.months(new Date(d, 0, 1), new Date(d + 1, 0, 1)); })
    .enter().append("path")
    .attr("class", "month")
    .attr("d", monthPath);

  d3.json('/weather/heatmap_data.json', function(error, readings) {
    var data = [],
        min = Infinity,
        max = -Infinity;
    readings.forEach(function(reading) {
      // type coersions and temperature conversion
      var temperature = fahrenheit(reading.reading_value);
      data[reading.reading_date] = {
        id : +reading.id,
        temperature : temperature,
        date : new Date(reading.reading_date),
      };
      if (temperature < min) { min = temperature }
      if (temperature > max) { max = temperature }
    });

    var color = d3.scale.quantize().domain([min, max]).range(colors);

    rect.filter(function(key) { return key in data; })
      .style("fill", function(key) { return color(data[key].temperature); })
      .select("title")
      .text(function(key) { return key + ": " + decimal(data[key].temperature); });
  });
}
```

实际上，我不需要对原始示例做太多修改。主要区别在于颜色量表以及我处理数据的方式。

当你访问 http://localhost:3000/weather/heatmap 时，颜色填充需要一点时间。完成后的图表看起来正如你所预期的那样：最冷的几天在 1 月，最热的几天在 6 月下旬到 8 月。

![](img/1e4cbfbd882e2fabc1446128283888f8_90_0.png)

## Figure 5.2 TMAX 热力图

### 代码检查点

要查看此阶段的代码，请访问 https://github.com/DataVizToolkit/weather/tree/ch05.1。

## 总结

在本章中，我开始阐述在什么情况下可以尝试脱离 ActiveRecord 提供的便捷功能。请不要误解，我热爱 ActiveRecord，但它有时会成为阻碍。例如，复杂的连接（joins）用原生 SQL 编写（以及阅读）可能会更容易。

此外，还有一些更复杂的查询和更深层的数据库功能需要使用原生 SQL 才能充分利用，例如用户定义函数和窗口函数。我们创建了一个计算抵押贷款还款值的函数，并更新了散点图以使用我们的自定义函数。

我们很快会花更多时间研究窗口函数，但我希望先向大家介绍它们，并利用它们向你们展示子查询和通用表表达式（CTE）是如何工作的。

最后，我们使用 CTE 作为热力图的基础。

# 第 6 章 和弦图

和弦图（Chord Diagram），也称为径向网络图，是一种圆形图表，通过连接圆周上相关点的弧线（和弦）来展示一组实体之间的关系。和弦图在视觉上非常有吸引力，是我最喜欢的数据可视化形式之一。我很兴奋能带领大家一起完成它的创建。你可以在 [Figure 6.1](https://example.com/figure6.1) 中看到和弦图的示例。

![](img/1e4cbfbd882e2fabc1446128283888f8_92_0.png)

**Figure 6.1** 和弦图示例。

## 矩阵即真相

为了定义所有点之间的关系，和弦图要求输入数据必须是一种特殊格式，称为方阵（square matrix）。D3 文档中提供了一个方阵示例（[https://github.com/d3/d3/wiki/Chord-Layout](https://github.com/d3/d3/wiki/Chord-Layout)）：

```
[[11975, 5871, 8916, 2868],
[ 1951, 10048, 2060, 6171],
[ 8010, 16145, 8090, 8045],
[ 1013, 990, 940, 6907]]
```

每个类别（组）在矩阵中占据一行。每个列索引对应于该行索引中的一个类别。每一行展示了一个实体与列表中每个实体的关系。单元格 [0][3] 告诉我们第一个实体与第四个实体的关系。如果这些数据代表航班起飞，那么就有 2868 架航班从 0 号机场起飞并抵达 3 号机场。

我将在本章稍后讨论如何生成该矩阵。首先，让我们看看数据并搭建一个新的 Rails 应用。

## 航班起飞数据

我们将分析航班起飞情况，并绘制起点和终点城市的配对图。美国运输统计局（BTS）拥有大量有趣的运输数据。美国统计协会（ASA）几年前举办过一次比赛，使用了来自 BTS 的航班数据。ASA 对文件进行了简单的清理并提供了数据字典。我们将使用 ASA 版本的资料，你可以在 http://stat-computing.org/dataexpo/2009/the-data.html 找到。

你可以直接从 BTS 获取更近期的资料，但我打算使用能找到的最旧的、包含飞机尾号的数据。你很快就会明白为什么这很重要。请下载 1999 年的数据集。

我们还需要另外两个文件，可以在 http://stat-computing.org/dataexpo/2009/supplemental-data.html 找到。请下载机场（airport）和承运商（carrier）的 CSV 文件。

## Departures 应用

现在你已经有了数据文件，可以开始开发应用了。创建一个使用 Postgres 作为数据库的新 Rails 应用：

[点击此处查看代码图片](#)

```bash
rails new departures --skip-bundle -d postgresql
```

你可以参阅附录 A “Ruby 和 Rails 设置”，了解我通常如何创建和配置新的 Rails 应用。创建一个新文件夹 `db/data_files`，将这两个 CSV 文件移入其中，并且不要忘记运行 `rake db:create`。

> **代码检查点**

要查看此阶段的代码，请访问 https://github.com/DataVizToolkit/departures/tree/ch06.1。

## 机场

在深入研究航班起飞情况之前，我们需要加载一些相关数据。正如你所知，航班始于一个机场并终于另一个机场。我们将使用数据挑战赛提供的文件来加载我们的机场数据。

### 生成模型

按照以下步骤创建 `Airport` 模型和迁移文件：

[点击此处查看代码图片](#)

```bash
rails generate model airport iata:string{4}:uniq airport \
city state country lat:float long:float
```

这将为你生成一个 `Airport` 模型以及创建 `airports` 表的迁移文件。我们指定 `iata` 字段的长度不超过 4 个字符，并且我们希望为该字段创建索引。
```



 字段。

## 加载数据

机场数量很多，但数据文件并不大。我们可以使用 Ruby 内置的 CSV 库来读取并转换数据，并使用 ActiveRecord 来创建新记录。我使用了与前几章类似的 rake 任务，将其命名空间定义在 `db:seed` 中。

我通常不喜欢使用 "`long`" 作为经度（longitude）的缩写，但数据文件里就是这么写的。对于这个文件和下一个文件，我想让字段名和表头名称保持同步，以便演示表头转换器的作用。它会获取表头字段，将其转换为小写，然后将其符号化（symbolizes）。这样做的好处是，你可以在读取行时将其转换为 ActiveRecord 在 `create` 语句中可以理解的哈希（hash）。虽然 ActiveRecord 并不要求键必须转换为符号才能理解，但我个人更喜欢使用符号作为键。

[点击此处查看代码图片](Click here to view code image)

```
require 'csv'
CSV::Converters[:blank_to_nil] = lambda do |field|
  field && field.empty? ? nil : field
end

namespace :db do
  namespace :seed do
    desc "Import airport data"
    task :import_airports => :environment do
      if Airport.count == 0
        filename = Rails.root.join('db', 'data_files', 'airports.csv')
        fixed_quotes = File.read(filename).gsub(/\"/, '""')
        CSV.parse(fixed_quotes, :headers => true, :header_converters => :symbol, :converters =>
        [:blank_to_nil]) do |row|
          Airport.create(row.to_hash)
        end
      end
    end
  end
end
```

这里非常酷的一点是，CSV 库在读取数据时能够理解如何进行简单的转换。它可以自动将字段转换为整数（任何 `Integer()` 能接受的字段）、浮点数（任何 `Float()` 能接受的字段）、日期（`Date::parse()`）、日期时间（`DateTime::parse()`）以及这些类型的任何组合。除了标准库提供的功能外，你还可以创建自己的转换器，这就是我们定义 `:blank_to_nil` 的目的。

在将数据输入 CSV 之前，我们还需要对其进行简单的清理。CSV 库要求字符串内部的引号必须以不同于数据文件中的方式进行转义。CSV 会将双引号序列视为一个转义引号。

## 航空公司 (Carriers)

`carriers.csv` 文件是所有航空公司的列表。虽然航空公司很多，但 CSV 文件并不大。这个航空公司文件也能与起飞数据很好地配合。

## 生成模型

这个模型非常简单，只有两个字段。我们采取与机场（Airports）相同的操作：

[点击此处查看代码图片](Click here to view code image)

```
rails g model carrier code:string{7}:uniq description
```

## 加载数据

航空公司文件同样不大，因此我们可以再次使用 CSV 和 ActiveRecord 来加载数据。

点击此处查看代码图片

```
desc "Import airline/carrier data"
task :import_carriers => :environment do
  if Carrier.count == 0
    filename = Rails.root.join('db', 'data_files', 'carriers.csv')
    CSV.foreach(filename, :headers => true, :header_converters => :symbol) do |row|
      Carrier.create(row.to_hash)
    end
  end
end
```

我们可以将迁移和 rake 任务一起运行：

点击此处查看代码图片

```
bundle exec rake db:migrate db:seed:import_carriers
```

> **代码检查点**
> 若要查看此阶段的代码，请访问 https://github.com/DataVizToolkit/departures/tree/ch06.2。

## 起飞数据 (Departures)

如果你还没有获取，你需要抓取的最后一个文件是 1999 年的起飞数据 (http://stat-computing.org/dataexpo/2009/the-data.html)。DataExpo 网站提供了一个很棒的 SQLite 数据库模式。尽管我们使用的是 Postgres，但仍然可以将其作为参考。不幸的是，数据不够干净。航空公司 IATA 代码（UniqueCarrier）有时对于该字段来说太长了。与其修改数据，我们不如将字段长度设得足够长以支持这些数据。

## 生成模型

这里字段很多，数据量也很大。我们需要采取略有不同的方法。我们将使用以下生成器来创建模型和迁移：

点击此处查看代码图片

```
rails g model departure year:integer:index month:integer \
day_of_month:integer day_of_week:integer dep_time:integer \
crs_dep_time:integer arr_time:integer crs_arr_time:integer \
unique_carrier:string{6}:index flight_num:integer \
tail_num:string{8} actual_elapsed_time:integer \
crs_elapsed_time:integer air_time:integer arr_delay:integer \
dep_delay:integer origin:string{3}:index dest:string{3}:index \
distance:integer taxi_in:integer taxi_out:integer \
cancelled:boolean:index cancellation_code:string{1} \
diverted:boolean carrier_delay:integer weather_delay:integer \
nas_delay:integer security_delay:integer \
late_aircraft_delay:integer
```

## 加载数据

这是一个大型数据文件，因此我们将优化加载过程，使用原始 SQL 而不是 ActiveRecord 来创建这些记录。

参考 Sandi Metz 在 *Practical Object-Oriented Design in Ruby* (POODR) 中的做法，我将数据清洗抽象到了一个模块中。我将其放在 `lib` 目录下一个名为 `db_sanitize.rb` 的文件中：

```
module DBSanitize
  def string(value)
    value.gsub!(/'/, '') unless value.nil?
    value.nil? ? 'NULL' : "'#{value}'"
  end
  def integer(value)
    value.nil? ? 'NULL' : Integer(value)
  end
  def boolean(value)
    value == '1'
  end
end
```

我非常喜欢这种方式。请注意，这段代码不会被自动加载，因此在包含（include）它之前必须先 require 该文件。我将此代码放在 rake 文件的顶部，就在 CSV 的 `require` 语句之下：

```
require 'db_sanitize'
include DBSanitize
```

现在我们可以在读取数据时对其进行清洗。我针对这份数据测试了批量插入（bulk insert）与逐条插入的性能。令人惊讶的是，批量插入并没有节省时间。以下是导入起飞数据的 rake 任务：

```
CSV::Converters[:na_to_nil] = lambda do |field|
  field && field == "NA" ? nil : field
end
desc "Import flight departures data"
task :import_departures => :environment do
  if Departure.count == 0
    filename = Rails.root.join('db', 'data_files', '1999.csv')
    timestamp = Time.now.to_s(:db)
    CSV.foreach(
      filename,
      :headers => true,
      :header_converters => :symbol,
      :converters => [:na_to_nil]
    ) do |row|
      puts "#{$.} #{Time.now}" if $. % 10000 == 0
      data = {
        :year => integer(row[:year]),
        :month => integer(row[:month]),
        :day_of_month => integer(row[:dayofmonth]),
        :day_of_week => integer(row[:dayofweek]),
        :dep_time => integer(row[:deptime]),
        :crs_dep_time => integer(row[:crsdeptime]),
        :arr_time => integer(row[:arrtime]),
        :crs_arr_time => integer(row[:crsarrtime]),
        :unique_carrier => string(row[:uniquecarrier]),
        :flight_num => integer(row[:flightnum]),
        :tail_num => string(row[:tailnum]),
        :actual_elapsed_time => integer(row[:actualelapsedtime]),
        :crs_elapsed_time => integer(row[:crselapsedtime]),
        :air_time => integer(row[:airtime]),
        :arr_delay => integer(row[:arrdelay]),
        :dep_delay => integer(row[:depdelay]),
        :origin => string(row[:origin]),
        :dest => string(row[:dest]),
        :distance => integer(row[:distance]),
        :taxi_in => integer(row[:taxiin]),
        :taxi_out => integer(row[:taxiout]),
        :cancelled => boolean(row[:cancelled]),
        :cancellation_code => string(row[:cancellationcode]),
        :diverted => boolean(row[:diverted]),
        :carrier_delay => integer(row[:carrierdelay]),
        :weather_delay => integer(row[:weatherdelay]),
        :nas_delay => integer(row[:nasdelay]),
        :security_delay => integer(row[:securitydelay]),
        :late_aircraft_delay => integer(row[:lateaircraftdelay]),
        :created_at => string(timestamp),
        :updated_at => string(timestamp)
      }
      sql = "INSERT INTO departures (#{data.keys.join(',')})"
      sql += " VALUES (#{data.values.join(',')})"
      ActiveRecord::Base.connection.execute(sql)
    end
  end
end
```

运行迁移和 rake 任务 (`bundle exec rake db:migrate db:seed:import_departures`)。在我的电脑上，起飞数据的加载大约花了半小时。也许（希望）你的电脑比我的快。或者，我使用 `pg_dump` 创建了一个转储文件，你可以更快地加载它：

[点击此处查看代码图片](Click here to view code image)

```
pg_restore -v -d departures_development -j3 db/data_files/departures.dump
```

我想从视角上指出，这种海量文件的加载在生产环境中并不常见。在“现实世界”中，你会随着时间的推移逐渐积累这些数据。本质上，我们是在追赶那些生产应用的进度。

### 代码检查点

若要查看此阶段的代码，请访问 https://github.com/DataVizToolkit/departures/tree/ch06.3。

## 外键 (Foreign Keys)

既然数据已经加载完毕，我还想对 `departures` 表做一件事。我们可以使用 Rails 生成器来创建迁移 (`rails g migration AddForeignKeysToDepartures`)。以下是 `change` 方法的内容：

[点击此处查看代码图片](Click here to view code image)

```
add_foreign_key :departures, :carriers, :column => :unique_carrier, :primary_key => :code
add_foreign_key :departures, :airports, :column => :origin, :primary_key => :iata
add_foreign_key :departures, :airports, :column => :dest, :primary_key => :iata
```

你可能会问，既然我们已经在模型中使用 `belongs_to` 和 `has_many` 添加了关系，为什么还要这样做？这样做确实是个好主意。然而，这两者都不是绝对的保障。为了真正强制执行引用完整性，你必须在数据库层面强制执行引用完整性。我们本可以在加载数据之前这样做，但每次插入记录都进行检查会使数据加载时间大大增加。在加载大量数据时移除外键和索引是一个常见的策略。只需记得在加载完成后重新添加它们。



欢迎回来！

> **注意**
> 参照完整性（Referential integrity）是关系数据库中的一个概念，即必须强制执行数据（表）之间的关系。它能防止你在删除定义外键值的记录后，留下孤立的记录。

另一件需要注意的是，这些外键的记录必须已经存在。这就是为什么我们先加载航空公司（airlines）和承运商（carriers）的原因。

> **代码检查点**
> 要查看此阶段的代码，请访问 [https://github.com/DataVizToolkit/departures/tree/ch06.4](https://github.com/DataVizToolkit/departures/tree/ch06.4)。

## 转换数据

既然数据已经就绪，我们可以开始对其进行提问，并处理矩阵转换。

## 获取数据

查看 1999 年全年的所有起飞数据可能没什么意思。承运商有不同的航线和不同的枢纽，且航班数量极其庞大。和弦图（chord diagram）将会变得非常混乱。查看特定航空公司的起飞数据会更有意义。

让我们来看看美国航空（American Airlines）的起讫城市对。美国航空的 IATA 代码（缩写）是 'AA'，达美航空（Delta）是 'DL'，西南航空（Southwest Airlines）是 'WN'，依此类推。作为一个有趣的练习，稍后你可以回头为数据中的其他承运商生成和弦图。

以下类方法放入 `Departure` 类中，并开始创建用于向和弦图提供数据的矩阵过程：

[点击此处查看代码图片](Click here to view code image)

```
def self.departure_matrix
  sql = <<-SQL.strip_heredoc
    SELECT origin, dest, count(*)
    FROM departures
    WHERE unique_carrier = 'AA'
    GROUP BY 1, 2
    ORDER BY 1, 2
  SQL
  counts = connection.execute(sql)
end
```

此查询仅向我们提供计数。它并没有为我们生成矩阵。我们需要将这些计数转换为矩阵。

## 生成矩阵

幸运的是，Ruby 的标准库中有一个 `Matrix` 类。不过，我不会直接在 `Departure` 类中编写这段代码。请创建一个名为 `DepartureMatrix` 的模块（app/models/departure_matrix.rb）。

[点击此处查看代码图片](Click here to view code image)

```
require 'matrix'

module DepartureMatrix
  def airports_matrix!(counts:)
    h_matrix = counts.each_with_object({}) do |record, hash|
      hash[record["origin"]] ||= Hash.new(0)
      hash[record["origin"]][record["dest"]] = Integer(record["count"])
    end
    airports = h_matrix.keys.sort
    total = Float(h_matrix.values.flat_map(&:values).sum)
    matrix = Matrix.build(airports.count) do |row, column|
      origin = airports[row]
      dest = airports[column]
      h_matrix.fetch(origin, {}).fetch(dest, 0) / total
    end
    [airports, matrix]
  end
end
```

`airports_matrix!` 方法接收一个参数 `counts`（即我们刚刚生成的内容），并返回一个元组（包含 2 个元素的数组），其中包含机场列表和矩阵。我们需要这两者来告诉 D3 如何绘制和弦和标签。

这个方法中发生了很多事情，让我们详细分析一下。

```
h_matrix = counts.each_with_object({}) do |record, hash|
  hash[record["origin"]] ||= Hash.new(0)
  hash[record["origin"]][record["dest"]] = Integer(record["count"])
end
```

Enumerable 模块非常强大。让我们仔细看看 `Enumerable#each_with_object`。这里有一个来自文档的简化示例：

```
evens = (1..10).each_with_object([]) { |item, array| array << item * 2 }
#=> [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]
```

`each_with_object` 迭代器接收一个具有两个参数的块。第一个参数是我们迭代集合时的当前项。第二个参数是我们定义在括号中的对象。在这个例子中是一个数组。在我的代码中它是一个哈希。

这里另一个巧妙的地方是，我为每个新的起点哈希设置了默认值。如果存在缺失值，它们将由默认值（在本例中为零）表示。接下来的操作是获取一个排序后的机场列表。我们可以请求哈希的键（keys），返回的结果是一个键数组。非常酷！

```
airports = h_matrix.keys.sort
```

接下来我们需要计算所有数据的总计。这样我们就知道每个单独计数代表的百分比。刚才我们请求了哈希的键，现在我们请求它的值（values）。

```
total = Float(h_matrix.values.flat_map(&:values).sum)
```

由于我们使用的是多维哈希，所以会得到一个数组的数组。我们可以对其进行 `map` 处理并展平结果数组，但 `flat_map` 为这种组合操作提供了一个便捷的快捷方式。

还记得学校里学过的有效数字吗？我们需要将总计转换为浮点数（float），以免在后续计算中丢失小数点。

```
matrix = Matrix.build(airports.count) do |row, column|
  origin = airports[row]
  dest = airports[column]
  h_matrix.fetch(origin, {}).fetch(dest, 0) / total
end
```

最后我们需要做的是实际生成矩阵。这里是一个来自文档的 `Matrix#build` 简单示例：

```
m = Matrix.build(2, 4) {|row, col| col - row }
#=> Matrix[[0, 1, 2, 3], [-1, 0, 1, 2]]
```

该示例构建了一个具有两行四列的矩阵。`Matrix#build` 最多接收两个参数，分别代表行数和列数。如果你省略第二个参数，列数将设置为与行数相同。我的代码依赖于这一行为来生成一个方阵。

## 完成矩阵

现在我们有了矩阵生成器，需要让它运行起来。回到 `Departure` 类并让它扩展（extend）`DepartureMatrix`。现在 `DepartureMatrix#airports_matrix!` 变成了 `Departure` 中的一个类方法。我们只需要像这样调用它：

```
def self.departure_matrix
  sql = <<-SQL.strip_heredoc
    SELECT origin, dest, count(*)
    FROM departures
    WHERE unique_carrier = 'AA'
    GROUP BY 1, 2
    ORDER BY 1, 2
  SQL
  counts = connection.execute(sql)
  airports_matrix!(:counts => counts)
end
```

你可以在控制台中运行此代码来查看矩阵的样子。它应该是一个巨大的嵌套数组。

## 创建视图

既然数据已经就绪，我们可以将注意力转向创建和弦图。我们需要一个控制器、视图和路由来支持视图以及异步数据调用。

## Departures 控制器和路由

我们需要为视图和 AJAX 数据回调定义两个路由和动作。就像之前的应用程序和图表一样，`index` 动作不需要执行任何操作。真正的核心工作发生在 JavaScript 函数回调服务器并请求数据时。让我们首先创建控制器（`rails g controller departures --skip-helper`）。将这些动作放入 `DeparturesController` 中。

```
def index; end
```

```
def departure_matrix
  airports, matrix = Departure.departure_matrix
  render :json => {
    :airports => airports,
    :matrix => matrix
  }
end
```

为了让控制器动作起作用，我们需要定义一些路由。以下是清理后的路由文件：

[点击此处查看代码图片](Click here to view code image)

```
Rails.application.routes.draw do
  root 'departures#index'
  get 'departures/index'
  get 'departures/departure_matrix'
end
```

## Departures 视图

这个视图与本书中所有其他视图非常相似。我将数据路由传递给 `makeChordChart()` 函数，以便我们可以将其用于多个和弦图。这段代码放入 `app/views/departures/index.html.erb` 中：

[点击此处查看代码图片](Click here to view code image)

```
<div id="chart"></div>

<script>
  $(document).on('ready page:load', function(event) {
    // apply non-idempotent transformations to the body
    makeChordChart('/departures/departure_matrix.json');
  });
</script>
```

我们还需要在应用程序布局（`app/views/layouts/application.html.erb`）中包含 D3 库。将其放在应用程序 JavaScript 加载之前：

[点击此处查看代码图片](Click here to view code image)

```
<%= javascript_include_tag 'https://cdnjs.cloudflare.com/ajax/libs/d3/3.5.17/d3.min.js' %>
```

## Departures 样式

样式表与其他样式表非常相似。将此代码放入 `app/assets/stylesheets/departures.scss` 中：

[点击此处查看代码图片](Click here to view code image)

```
@import url(http://fonts.googleapis.com/css?family=PT+Serif|PT+Serif:b|PT+Serif:i|PT+Sans|PT+Sans:b);

body {
  background: #fcfcfa;
  color: #333;
  font-family: "PT Serif", serif;
  margin: 1em auto 4em auto;
  position: relative;
  width: 960px;
}
```



```css
svg {
  font: 10px sans-serif;
}

#circle circle {
  fill: none;
  pointer-events: all;
}

.group path {
  fill-opacity: .5;
}

path.chord {
  stroke: #000;
  stroke-width: .25px;
}

#circle:hover path.fade {
  display: none;
}
```

## 绘制弦图

我最喜欢的可视化作品之一是迈克·博斯托克（Mike Bostock）的“按社区划分的优步出行”弦图（[https://bost.ocks.org/mike/uberdata/](https://bost.ocks.org/mike/uberdata/)）。这为我们当前的任务提供了一个非常好的基础。事实上，我的版本与他的版本之间的主要区别只在于外观。JavaScript 代码位于 `app/assets/javascripts/departures.js` 中。

### 代码清单 6.1 弦图 JavaScript 代码

点击此处查看代码图片

```javascript
function makeChordChart(route) {
  var width = 720,
      height = 720,
      outerRadius = Math.min(width, height) / 2 - 30,
      innerRadius = outerRadius - 24,
      formatPercent = d3.format(".1%"),
      color = d3.scale.category20();

  var arc = d3.svg.arc()
      .innerRadius(innerRadius)
      .outerRadius(outerRadius);

  var layout = d3.layout.chord()
      .padding(.04)
      .sortSubgroups(d3.descending)
      .sortChords(d3.ascending);

  var path = d3.svg.chord()
      .radius(innerRadius);

  var svg = d3.select("#chart").append("svg")
      .attr("width", width)
      .attr("height", height)
    .append("g")
      .attr("id", "circle")
      .attr("transform", "translate(" + width / 2 + "," + height / 2 + ")");

  svg.append("circle")
    .attr("r", outerRadius);

  svg.append("text")
    .attr('class', 'chart_title')
    .attr("x", 0)
    .attr("y", -340)
    .attr("text-anchor", "middle")
    .style("font-size", "16px")
    .text("American Airlines City Pairs (1999)");

  d3.json(route, function(error, data) {
    var airports = data.airports;

    // 计算弦图布局。
    layout.matrix(data.matrix);

    // 为每个出发地添加一个分组。
    var group = svg.selectAll(".group")
      .data(layout.groups)
      .enter().append("g")
      .attr("class", "group")
      .on("mouseover", mouseover);

    // 添加鼠标悬停标题。
    group.append("title").text(function(d, i) {
      return airports[i] + ": " + formatPercent(d.value) + " of origins"; 
    });

    // 添加分组弧线。
    var groupPath = group.append("path")
      .attr("id", function(d, i) { return "group" + i; })
      .attr("d", arc)
      .style("fill", function(d, i) { return color(i); });

    // 添加文本标签。
    var groupText = group.append("text")
      .attr("x", 6)
      .attr("dy", 15);

    groupText.append("textPath")
      .attr("xlink:href", function(d, i) { return "#group" + i; })
      .text(function(d, i) { return airports[i]; });

    // 移除不合适的标签。:(
    groupText.filter(function(d, i) { 
      return groupPath[0][i].getTotalLength() / 2 - 16 < this.getComputedTextLength(); 
    }).remove();

    // 添加弦。
    var chord = svg.selectAll(".chord")
      .data(layout.chords)
      .enter().append("path")
      .attr("class", "chord")
      .style("fill", function(d) { return color(d.source.index); })
      .attr("d", path);

    // 为每条弦添加详细的鼠标悬停标题。
    chord.append("title").text(function(d) {
      return airports[d.source.index]
        + " -> " + airports[d.target.index]
        + ": " + formatPercent(d.source.value)
        + "\n" + airports[d.target.index]
        + " -> " + airports[d.source.index]
        + ": " + formatPercent(d.target.value);
    });

    function mouseover(d, i) {
      chord.classed("fade", function(p) {
        return p.source.index != i && p.target.index != i;
      });
    }
  });
}
```

标题是针对美国航空硬编码的。如果你确实想探索其他航空公司的城市对情况，可以考虑进行小的重构，使 JavaScript 代码更加通用。

1999 年美国航空航班的弦图如[图 6.2](#)所示。加载数据和在浏览器中渲染可能需要几秒钟。

![](img/1e4cbfbd882e2fabc1446128283888f8_104_0.png)

**图 6.2 美国航空航班 – 1999 年**

## 检查点

要查看此阶段的代码，请访问 https://github.com/DataVizToolkit/departures/tree/ch06.5。

## 不相连的城市对

航空公司非常擅长资源优化。一架飞机从一个机场飞往另一个机场，在每个站点接送乘客。然而，我想知道，一架飞机飞“空腿”航段的频率有多高？我的意思是，对于一架给定的飞机，其目的地机场与下一个出发地机场不同的频率是多少？我们拥有回答这个问题所需的数据！

## 使用 LEAD 窗口函数查找空腿航班

思路很简单。我们有飞机的机尾编号，因此可以跟踪每架飞机的动态。我们可以使用 `LEAD` 窗口函数让 Postgres 告诉我们下一个出发地机场，并将其与该记录的目的地机场进行比较。执行所有这些操作的查询需要几个步骤，当我遇到包含多个相互依赖部分的查询时，我通常会使用通用表表达式（CTE）。

如果你想直接编写查询并查看数据，它看起来会像这样：

点击此处查看代码图片

```sql
WITH base_query AS (
  SELECT id,
  unique_carrier,
  flight_num,
  tail_num,
  origin,
  dest,
  to_date((('year' || '-'::text) || month) || '-'::text || day_of_month, 'YYYY-MM-DD'::text) AS dep_date,
  dep_time,
  arr_time,
  actual_elapsed_time,
  dep_delay,
  arr_delay,
  diverted
  FROM departures
  WHERE unique_carrier = 'AA'
),
departures_with_lead AS (
  SELECT *,
  LEAD(origin) OVER (PARTITION BY tail_num ORDER BY tail_num, dep_date, dep_time) AS next_origin
  FROM base_query
)

SELECT * FROM departures_with_lead
WHERE unique_carrier = 'AA'
AND dest <> next_origin;
```

请打开你最喜欢的 SQL 编辑器，或者进入 `rails dbconsole`，并运行该查询。

它不算特别慢，但也不快。因此，我将进行优化，并将基础查询放入物化视图中。

## 使用物化视图优化慢查询

视图只是存储在数据库中的查询。物化视图则是将查询及其结果都存储在数据库中。你可以对物化视图中的数据建立索引和更新。我们不需要更新此数据，但索引会很有用。

我们可以使用 Rails 的迁移来完成这个操作。创建一个迁移（`rails g migration create_aa_departures`）。将以下代码放入新的迁移文件中并运行迁移：

[点击此处查看代码图片](image_placeholder_1)

```ruby
class CreateAaDepartures < ActiveRecord::Migration
  def up
    sql = <<-SQL.strip_heredoc
      CREATE MATERIALIZED VIEW aa_departures AS (
        WITH base_query AS (
          SELECT id,
                 unique_carrier,
                 flight_num,
                 tail_num,
                 origin,
                 dest,
                 to_date((((year || '-'::text) || month) || '-'::text) || day_of_month, 'YYYY-MM-DD'::text) AS dep_date,
                 dep_time,
                 arr_time,
                 actual_elapsed_time,
                 dep_delay,
                 arr_delay,
                 diverted
          FROM departures
          WHERE unique_carrier = 'AA'
        )
        SELECT *,
               LEAD(origin) OVER (PARTITION BY tail_num ORDER BY tail_num, dep_date, dep_time) AS next_origin
        FROM base_query
      );
      CREATE INDEX ON aa_departures USING btree (origin);
      CREATE INDEX ON aa_departures USING btree (dest);
      CREATE INDEX ON aa_departures USING btree (next_origin);
    SQL
    execute sql
  end

  def down
    execute("DROP MATERIALIZED VIEW aa_departures;")
  end
end
```

## 绘制不相连城市对弦图

查询是困难的部分。现在我们只需要在 `DeparturesController` 中添加必要的代码来查询数据并将其提供给 JavaScript。

新的控制器方法应该看起来非常熟悉：

[点击此处查看代码图片](image_placeholder_2)

```ruby
def disjointed; end

def disjointed_matrix
  airports, matrix = Departure.disjointed_matrix
  render :json => {
    :airports => airports,
    :matrix => matrix
  }
end
```

不要忘记为 `disjointed` 和 `disjointed_matrix` 动作添加路由。视图 `app/views/departures/disjointed.html.erb` 只是 `index.html.erb` 的一个副本，其中数据调用的路由已更改：

点击此处查看代码图片

```javascript
makeChordChart('/departures/disjointed_matrix.json');
```

现在来看 Departure 模型。你已经看到了完整的查询，也看到了我们如何将其拆分以创建物化视图。我们在 `Departure#disjointed_matrix` 中将各部分重新组合起来。

点击此处查看代码图片

```ruby
def self.disjointed_matrix
  sql = <<-SQL.strip_heredoc
    SELECT dest, next_origin, count(*)
    FROM aa_departures
    WHERE dest <> next_origin
    AND next_origin IS NOT NULL
    GROUP BY 1, 2
    ORDER BY 1, 2
  SQL
  counts = connection.execute(sql)
  airports_matrix!(counts: counts, field1: "dest", field2: "next_origin")
end
```

你可能已经注意到，我们在 `DepartureMatrix#airports_matrix!` 调用中现在有三个参数。我们需要更新该方法。修改后的代码如下，更新的行以粗体显示。

点击此处查看代码图片

```ruby
def airports_matrix!(counts:, field1: "origin", field2: "dest")
  h_matrix = counts.each_with_object({}) do |record, hash|
    hash[record[field1]] ||= Hash.new(0)
    hash[record[field1]][record[field2]] = Integer(record["count"])
  end
  airports = h_matrix.keys.sort
  total = Float(h_matrix.values.flat_map(&:values).sum)
  matrix = Matrix.build(airports.count) do |row, column|
    origin = airports[row]
    dest = airports[column]
    h_matrix.fetch(origin, {}).fetch(dest, 0) / total
  end
  [airports, matrix]
end
```

查询中的字段名称不同，但矩阵创建的例程是相同的。我们只需传入数据的哈希键属性，一切仍然有效。

如果你之前运行着 Rails 应用，现在需要重启它，因为你添加了新文件。访问 `http://localhost:3000/departures/disjointed`，你应该会看到一个看起来像图 6.3 的弦图。



图 6.3 不连续城市对弦图

**代码检查点**

要查看此阶段的代码，请前往 [https://github.com/DataVizToolkit/departures/tree/ch06.6](https://github.com/DataVizToolkit/departures/tree/ch06.6)。

## 总结

在本章中，我们创建了一个用于航班离港信息的 Rails 应用。我们使用 Ruby 的 CSV 库和自定义导入 rake 任务加载了三个新数据文件。我们了解了 Ruby CSV 库的格式化选项以及 Ruby 标准库中的 Matrix 类。最后，我们绘制了两个弦图来查看机场之间的关系。

# 第 7 章 Postgres 中的时间序列聚合

在大多数情况下，你的每一条数据都有时间戳。Rails 应用中的每条记录可能都有创建时间和最后更新时间的时间戳。你可能希望以统一的时间块来查看或分析你的数据。例如，你可能想查看每小时的销售额或每日降雨量。

本章将引导你如何将数据分割成统一的时间块，包括没有数据的时间段。掌握了这些信息后，我们还将使用上一章的航班离港数据绘制一条时间线。

我们将使用此技术来回答以下问题：

飞机的利用率是什么样的？

## 查找航班区段

要回答飞机使用频率的问题，我们首先需要在数据中找到一架飞机。让我们看看谁的飞机飞行次数最多：

[点击查看代码图片]

```
SELECT tail_num, unique_carrier, count(*)
FROM departures
WHERE tail_num <> 'UNKNOWN'
GROUP BY 1, 2
ORDER BY 3 DESC
LIMIT 10;
```

查看结果你会发现，西南航空（WN）占据了前 10 名（在这组 1999 年的数据中）：

[点击查看代码图片]

```
 tail_num | unique_carrier | count
----------+----------------+-------
 N509     | WN             |  3313
 N513     | WN             |  3309
 N502     | WN             |  3287
 N514     | WN             |  3272
 N103     | WN             |  3271
 N501     | WN             |  3264
 N105     | WN             |  3259
 N82      | WN             |  3256
 N63      | WN             |  3256
 N510     | WN             |  3248
(10 rows)
```

让我们看看 N509 的情况：

[点击查看代码图片]

```
SELECT id, month, day_of_month, dep_time, arr_time,
flight_num, origin, dest, distance
FROM departures
WHERE tail_num = 'N509'
ORDER BY year, month, day_of_month, dep_time
LIMIT 10;
```

| id | month | day_of_month | dep_time | arr_time | flight_num | origin | dest |
|----|-------|--------------|----------|----------|------------|--------|------|
| 1 | 1 | 1 | 820 | 928 | 818 | SJC | SNA |
| 1 | 1 | 1 | 955 | 1110 | 754 | SNA | OAK |
| 1 | 1 | 1 | 1145 | 1259 | 841 | OAK | SNA |
| 2027659 | 1 | 1 | 1315 | 1425 | 724 | SNA | SJC |
| 2042206 | 1 | 1 | 1450 | 1600 | 868 | SJC | SNA |
| 2134637 | 1 | 1 | 1620 | 1731 | 780 | SNA | OAK |
| 2041020 | 1 | 1 | 1800 | 1915 | 836 | OAK | SNA |
| 2027721 | 1 | 1 | 1935 | 2045 | 795 | SNA | SJC |
| 2069352 | 1 | 1 | 2130 | 2233 | 1091 | SJC | LAX |
| 1963698 | 1 | 2 | 700 | 905 | 603 | LAX | PHX |

(10 rows)

N509 在 1999 年 1 月 1 日飞行了九次。西南航空专营短途航线，从数据中可以看出来。这些航班都比较短，且都在南加州地区。

## 创建时间序列

Postgres 为我们提供了使用 `generate_series` 函数创建值序列的功能。文档中给出了一些示例。以下是最简单的：

点击查看代码图片

```
SELECT * FROM generate_series(2,4);
 generate_series
-----------------
 2
 3
 4
```

你可以看到，每行得到一个值，组成了一个值序列。我们可以使用 `generate_series` 函数来生成每小时的时间戳，如下所示：

点击查看代码图片

```
SELECT *
FROM generate_series(
  '1999-01-01 00:00'::timestamp,
  '1999-12-31 23:00'::timestamp,
  '1 hour') AS hourly;
      hourly
---------------------
 1999-01-01 00:00:00
 1999-01-01 01:00:00
 1999-01-01 02:00:00
[...以此类推...]
```

## 将数据转换为时间序列数据

现在你已经了解了时间序列数据的两个基本构建块，我们需要将它们组合起来。我们将使用公共表表达式（CTE）来定义 `generate_series` 和离港数据的辅助查询（子查询），并使用 RIGHT JOIN 将它们合并。这样做是为了确保每个时间点至少有一条记录。RIGHT JOIN 使我们能够在连接找不到任何记录时获得 NULL 值。更多关于公共表表达式的内容请参阅[第 5 章"窗口函数、子查询和公共表表达式"](#)，更多关于 SQL 连接的内容请参阅[附录 C "SQL 连接概览"](#)。

但有一个问题。我们没有一个共同的时间戳字段来进行连接。我们需要计算一个。Postgres 在处理日期和将字符串转换为日期方面非常智能。我通常在查询中这样输入时间戳 '19991225'，Postgres 就能理解如何将其转换为时间戳——甚至无需显式地转换为时间戳类型。

为了清晰起见，我们将按照 YYYYMMDD HH24MI 的格式将字符串转换为时间戳，如下所示：

```
SELECT '19991225 1430'::timestamp AS THEDATE;
      thedate
---------------------
 1999-12-25 14:30:00
(1 row)
```

更多关于 Postgres 日期/时间格式化的信息，请访问 [http://www.postgresql.org/docs/9.5/static/functions-formatting.html](http://www.postgresql.org/docs/9.5/static/functions-formatting.html)。

现在我们需要做的是从数据中的字段——year、month、day_of_month 和 dep_time——构造日期字符串。我们还需要对大多数字段进行补零操作，使它们都具有正确的长度。为此，我们使用 LPAD 函数。Postgres 使用双竖线 || 来连接字符串。生成日期字符串的方式如下：

[点击查看代码图片](#)

```
((year::text || LPAD(month::text, 2, '0') || LPAD(day_of_month::text, 2, '0') || ' ' || LPAD(dep_time::text, 4, '0'))::timestamp AS departure_time
```

我们需要将所有整数字段重新转换为文本类型，因为 LPAD 是一个字符串函数。将所有内容组合在一起，如下所示：

[点击查看代码图片](#)

```
WITH hours AS (
  SELECT *
  FROM generate_series(
    '1999-01-01 00:00'::timestamp,
    '1999-12-31 23:00'::timestamp,
    '1 hour') AS hourly
),
flights AS (
  SELECT id, year, month, day_of_month, dep_time, arr_time,
    ((year::text || LPAD(month::text, 2, '0') || LPAD(day_of_month::text, 2, '0') || ' ' || LPAD(dep_time::text, 4, '0'))::timestamp AS departure_time,
    ((year::text || LPAD(month::text, 2, '0') || LPAD(day_of_month::text, 2, '0') || ' ' || LPAD(arr_time::text, 4, '0'))::timestamp AS arrival_time,
    flight_num, actual_elapsed_time, origin, dest, distance, tail_num
  FROM departures
  WHERE tail_num = 'N509'
  ORDER BY year, month, day_of_month, dep_time
)
SELECT ROW_NUMBER() OVER (ORDER BY hourly) AS row_id, hourly, id,
  departure_time, arrival_time, dep_time, arr_time, flight_num,
  actual_elapsed_time, origin, dest, distance, COALESCE(tail_num, 'NA')
FROM flights
RIGHT JOIN hours ON tsrange(hours.hourly, hours.hourly + '1 hour') @> departure_time
WHERE tsrange('1999-01-01 00:00'::timestamp, '1999-01-01 23:59'::timestamp) @> hourly;
```

如果你还没有接触过 Postgres 的 tsrange 或 daterange 数据类型，你可能完全摸不着头脑。你也可以轻松地将最后一行改写为：

[点击查看代码图片](#)

```
WHERE hourly BETWEEN '1999-01-01 00:00'::timestamp AND '1999-01-01 23:59'::timestamp.
```

我非常喜欢 tsrange 及其运算符，已经开始使用时间戳范围来表示开始和结束时间戳。

如果你需要在没有记录的地方设置默认值，可以像我处理尾号那样使用 COALESCE 函数。



| row_id | hourly | id | departure_time | arrival_time | dep_time | arr_time | flight_num | actual_elapsed_time | origin | dest | distance | coalesce |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 1999-01-01 00:00:00 | □ | □ | □ | □ | □ | □ | NA | | | | |
| 2 | 1999-01-01 01:00:00 | □ | □ | □ | □ | □ | □ | NA | | | | |
| 3 | 1999-01-01 02:00:00 | □ | □ | □ | □ | □ | □ | NA | | | | |
| 4 | 1999-01-01 03:00:00 | □ | □ | □ | □ | □ | □ | NA | | | | |
| 5 | 1999-01-01 04:00:00 | □ | □ | □ | □ | □ | □ | NA | | | | |
| 6 | 1999-01-01 05:00:00 | □ | □ | □ | □ | □ | □ | NA | | | | |
| 7 | 1999-01-01 06:00:00 | □ | □ | □ | □ | □ | □ | NA | | | | |
| 8 | 1999-01-01 07:00:00 | □ | □ | □ | □ | □ | □ | NA | | | | |
| 9 | 1999-01-01 08:00:00 | 2042055 | 1999-01-01 08:20:00 | 1999-01-01 09:28:00 | 820 | 928 | 818 | 68 | SJC | SNA | 342 | N509 |
| 10 | 1999-01-01 09:00:00 | 2130866 | 1999-01-01 09:55:00 | 1999-01-01 11:10:00 | 955 | 1110 | 75:14 | SJC | OAK | 371 | N509 | |
| 11 | 1999-01-01 10:00:00 | □ | □ | □ | □ | □ | □ | NA | | | | |
| 12 | 1999-01-01 11:00:00 | 2041051 | 1999-01-11 11:45:00 | 1999-01-11 12:59:00 | 1145 | 1259 | 84 | OAK | SNA | 371 | N509 | |
| 13 | 1999-01-01 12:00:00 | □ | □ | □ | □ | □ | □ | NA | | | | |
| 14 | 1999-01-01 13:00:00 | 2027659 | 1999-01-01 13:15:00 | 1999-01-01 14:25:00 | 1315 | 1425 | 72:40 | SJC | SJC | 1342 | N509 | |
| 15 | 1999-01-01 14:00:00 | 2042206 | 1999-01-01 14:50:00 | 1999-01-01 16:00:00 | 1450 | 1600 | 86:00 | SJC | SNA | 342 | N509 | |
| 16 | 1999-01-01 15:00:00 | □ | □ | □ | □ | □ | □ | NA | | | | |
| 17 | 1999-01-01 16:00:00 | 2134637 | 1999-01-01 16:20:00 | 1999-01-01 17:31:00 | 1620 | 1731 | 760 | 71 | SNA | OAK | 371 | N509 |
| 18 | 1999-01-01 17:00:00 | □ | □ | □ | □ | □ | □ | NA | | | | |
| 19 | 1999-01-01 18:00:00 | 2041020 | 1999-01-01 18:00:00 | 1999-01-01 19:15:00 | 1800 | 1915 | 836 | 75 | OAK | SNA | 1371 | N509 |
| 20 | 1999-01-01 19:00:00 | 2027721 | 1999-01-01 19:35:00 | 1999-01-01 20:45:00 | 1935 | 2045 | 131 | 70 | SNA | SJC | 1342 | N509 |
| 21 | 1999-01-01 20:00:00 | □ | □ | □ | □ | □ | □ | NA | | | | |
| 22 | 1999-01-01 21:00:00 | 2069352 | 1999-01-01 21:30:00 | 1999-01-01 22:33:00 | 2130 | 2233 | 1991 | 63 | SJC | LAX | 308 | N509 |
| 23 | 1999-01-01 22:00:00 | □ | □ | □ | □ | □ | □ | NA | | | | |
| 24 | 1999-01-01 23:00:00 | □ | □ | □ | □ | □ | □ | NA | | | | |

## 绘制时间轴

运行时间序列查询可以让你很好地了解飞机的利用率。结果就像是一种基于文本的时间轴。我们可以对其进行改进，制作一个图形化时间轴。

## 基础时间轴

你现在应该已经熟悉流程了。我们需要添加路由、视图和控制器操作。将这些方法放入 `DepartureController` 中：

```ruby
def timeline; end
def timeline_data
  data = Departure.timeline
  render :json => { :data => data }
end
```

我们还需要执行查询。将上面“将数据转换为时间序列数据”部分中的查询放入 Departure 模型中：

```ruby
def self.timeline
  sql = <<-SQL.strip_heredoc
    WITH hours AS (
      SELECT *
      FROM generate_series(
        '1999-01-01 00:00'::timestamp,
        '1999-12-31 23:00'::timestamp,
        '1 hour') AS hourly
    ), flights AS (
      SELECT id, year, month, day_of_month, dep_time, arr_time,
      (year::text || LPAD(month::text, 2, '0') || LPAD(day_of_month::text, 2, '0') || ' ' ||
      LPAD(dep_time::text, 4, '0'))::timestamp AS departure_time,
      (year::text || LPAD(month::text, 2, '0') || LPAD(day_of_month::text, 2, '0') || ' ' ||
      LPAD(arr_time::text, 4, '0'))::timestamp AS arrival_time,
      flight_num, actual_elapsed_time, origin, dest, distance, tail_num
      FROM departures
      WHERE tail_num = 'N509'
      ORDER BY year, month, day_of_month, dep_time
    )
    SELECT ROW_NUMBER() OVER (ORDER BY hourly) AS row_id, hourly, id,
    departure_time, arrival_time, dep_time, arr_time, flight_num,
    actual_elapsed_time, origin, dest, distance, tail_num
    FROM flights
    RIGHT JOIN hours ON tsrange(hours.hourly, hours.hourly + '1 hour') @> departure_time
    WHERE tsrange('1999-01-01 00:00'::timestamp, '1999-01-01 23:59'::timestamp) @> hourly
  SQL
  counts = connection.execute(sql)
end
```

你可以将 `app/views/departures/index.html.erb` 复制到 `app/views/departures/timeline.html.erb`，并将 JavaScript 函数调用改为 `makeTimeline()`。还需要在 `app/assets/stylesheets/departures.scss` 中添加一些 SCSS 样式：

```scss
// Timeline
.axis path, .axis line {
  fill: none;
  stroke: #000;
  shape-rendering: crispEdges;
}
path {
  fill: transparent;
  stroke: #000;
}
```

使用 D3 生成时间轴的诀窍在于，它本质上就是一个以时间戳作为刻度的 X 轴（见代码清单 7.1）。

### 代码清单 7.1 基础时间轴

```javascript
function makeTimeline() {
  var margin = {top: 10, right: 0, bottom: 20, left: 0},
      width = 960 - margin.left - margin.right,
      height = 300 - margin.top - margin.bottom;

  // Create a default datetime range for the axis
  var x = d3.time.scale.utc()
      .domain([new Date(1999, 0, 1), new Date(1999, 0, 2)])
      .range([0, width]);

  var xAxis = d3.svg.axis()
      .scale(x)
      .orient("bottom")
      .ticks(d3.time.hours)
      .tickSize(16, 0)
      .tickFormat(d3.time.format("%I %p"));

  var svg = d3.select("body").append("svg")
      .attr("width", width + margin.left + margin.right)
      .attr("height", height + margin.top + margin.bottom)
      .append("g")
      .attr("transform", "translate(" + margin.left + "," + margin.top + ")");

  svg.append("g")
      .attr("class", "x axis")
      .attr("transform", "translate(0," + height + ")")
      .call(xAxis)
      .selectAll(".tick text")
      .style("text-anchor", "start")
      .attr("x", 6)
      .attr("y", 6);

  d3.json('/departures/timeline_data?date=1999-01-01', function(error, data) {
    var data = data.data;
    // reset the X axis to the correct day's hours
    var startDate = new Date(data[0].hourly);
    var endDate = new Date(data[0].hourly);
    endDate.setDate(endDate.getDate() + 1);
    x.domain([startDate, endDate]);
    svg.select(".x.axis")
        .call(xAxis)
        .selectAll(".tick text")
        .style("text-anchor", "start")
        .attr("x", 6)
        .attr("y", 6);

    // Draw dots for the departures on the x-axis (timeline)
    svg.selectAll("dot")
        .data(data.filter(function(d) { return d.origin !== null }))
        .enter().append("circle")
        .attr("r", 3.5)
        .attr("cx", function(d) { return x(new Date(d.departure_time)); })
        .attr("cy", function(d) { return height; });
  });
}
```

我们观察单日的利用率。在这个示例中，我将日期硬编码为 1999 年 1 月 1 日。生成时间轴的代码相当简单，因为我们能够利用 D3 的 X 轴，它已经能够处理日期。

这个时间轴很简洁，这可能是一件好事。不过，它也许*过于*简单了。我们可以通过显示每趟航班的持续时间，以及每趟航班的起飞地和降落地点，为图表提供更具意义的上下文。

[图 7.1](http://example.com) 展示了该时间轴。

![](img/1e4cbfbd882e2fabc1446128283888f8_115_0.png)

### 代码检查点

要查看此阶段的代码，请访问 [https://github.com/DataVizToolkit/departures/tree/ch07.1](https://github.com/DataVizToolkit/departures/tree/ch07.1)。

## 华丽的时间轴

在刚才创建的简单 X 轴时间轴基础上，我们可以定义更多元素来增加上下文。我们定义了一个函数，用于绘制从起飞时间到到达时间的曲线。我们还在时间轴中添加了一些文本，包括图表标题和鼠标悬停的工具提示（tooltip）。

代码清单 7.2 是修改后的完整代码，新部分在注释中用**粗体**和双星号标出。

### 代码清单 7.2 华丽的时间轴

```javascript
function makeTimeline() {
  var margin = {top: 10, right: 0, bottom: 20, left: 0},
      width = 960 - margin.left - margin.right,
      height = 300 - margin.top - margin.bottom;

  // Create a default datetime range for the axis
  var x = d3.time.scale.utc()
      .domain([new Date(1999, 0, 1), new Date(1999, 0, 2)])
      .range([0, width]);

  var xAxis = d3.svg.axis()
      .scale(x)
      .orient("bottom")
      .ticks(d3.time.hours)
      .tickSize(16, 0)
      .tickFormat(d3.time.format("%I %p"));

  // ** function to draw a curved line given 3 points
  var curved = d3.svg.line()
      .x(function(d) { return d.x; })
      .y(function(d) { return d.y; })
      .interpolate("cardinal")
      .tension(0);

  var svg = d3.select("body").append("svg")
      .attr("width", width + margin.left + margin.right)
      .attr("height", height + margin.top + margin.bottom)
      .append("g")
      .attr("transform", "translate(" + margin.left + "," + margin.top + ")");

  svg.append("g")
      .attr("class", "x axis")
      .attr("transform", "translate(0," + height + ")")
      .call(xAxis)
      .selectAll(".tick text")
      .style("text-anchor", "start")
      .attr("x", 6)
      .attr("y", 6);
}
```



### 代码检查点

要查看此阶段的代码，请访问 [https://github.com/DataVizToolkit/departures/tree/ch07.2](https://github.com/DataVizToolkit/departures/tree/ch07.2)。

## 总结

在本章中，我们对出发数据进行了更深入的探讨，通过机尾编号查看特定飞机及其使用方式。我们使用 `to generate_series` 创建了一系列时间戳，将这些时间戳与出发数据进行关联，从而将单架飞机的各次出发记录转换为时间序列数据。随后，我们创建了一个简单的时间线，描绘了1999年1月1日西南航空公司机尾编号为N509的飞机的每次出发。接着，我们在该时间线上添加了弧线，用以表示每次航班的出发和到达时间。

## 第8章 使用独立的报表数据库

此时你可能已经注意到，为了查询报表所需的数据，我们有时需要费很大的周折。从主应用程序直接对生产（事务型）数据库运行报表查询，可能会占用宝贵的资源。试想一个报表运行需要好几秒钟，而屏幕另一端是一个缺乏耐心的用户。*点一下，再点一下，又点一下。* 在你意识到之前，数据库的所有可用连接都已被占满，业务只能等到连接释放后才能继续。

### 事务型数据库与报表数据库

我所说的"事务型"是什么意思，为什么要加以区分？

简单来说，你的应用程序是为了处理事务而存在的。这些事务不必是信用卡交易或小部件销售。用户在你数据库中存储的任何操作都是一个事务。

一般来说，你的用户并不关心你试图跟踪的指标，他们甚至没有权限访问这些指标。那么，驱动这些指标的查询为什么要从他们在你网站上的体验中抢夺资源呢？如果报表是他们工作流程的一部分，正如开篇示例所示，你需要考虑如何隔离报表的足迹，使其不会影响应用程序的整体性能。

### 注意

事务型数据库的表通常是规范化的。这意味着表及其列的组织方式旨在最大限度地减少数据冗余。表之间通过外键相互关联。关于外键的更多信息，请参阅[第6章"弦图"](#)。

事务型数据库还需要能够快速读写数据。读写优化超出了本书的范围。我提及它只是为了与通常针对读取操作进行优化的报表数据库形成对比。报表数据库中的数据也是反规范化的。每个表都是为满足特定报表需求而专门构建的。因此，数据重复在报表数据库中不是问题。

幸运的是，有几种方法可以帮助你隔离报表活动。

### 工作进程

退一步来说，抛开数据库和报表不谈，一种策略是将报表从请求-响应周期中抽离出来。将任务放入队列，由主应用程序之外的独立进程来处理。Rails 通过 ActiveJob
(http://edgeguides.rubyonrails.org/active_job_basics.html) 使这一实现变得相当容易。

### Postgres Schema

后台进程非常出色，但它们并不能解决所有问题（而且它们自身也可能带来一些问题）。

与其运行一个大型查询来实时转换复杂数据以生成指标，不如在后台转换数据并将其放入一个新的报表数据库。更进一步，Postgres schema 在同一数据库中提供了独立的连接。以下是 Postgres 文档对 schema 的说明：

一个数据库包含一个或多个命名的 schema，而 schema 又包含表。Schema 还包含其他类型的命名对象，包括数据类型、函数和运算符。相同的对象名称可以在不同的 schema 中使用而不会冲突；例如，schema1 和 myschema 都可以包含名为 mytable 的表。与数据库不同，schema 之间并非严格隔离：用户可以访问其连接的数据库中任何 schema 的对象，前提是具有相应的权限。

换句话说，数据库主机包含数据库。数据库包含 schema。Schema 包含表（及其他对象）。可以对数据库和 schema 分别进行访问控制。

### 在 Rails 中使用多个 Schema

让你的 Rails 应用连接到多个数据库或 schema 并不困难，但你需要完成一些设置。

### 定义 Schema 连接

默认 schema 名为 `public`。你无需做任何额外配置来告诉 ActiveRecord 在该 schema 中查找表。但是，你可以在 `database.yml` 配置文件中添加一行代码，让 ActiveRecord 在多个 schema 中查找表和视图。在 departures 应用的 `database.yml` 文件中定义数据库连接的用户名和密码处添加以下内容：

[点击此处查看代码图片](link)

```
schema_search_path: "public,reporting"
```

只要该用户对两个 schema 都有访问权限，就可以正常工作了。

### 创建新 Schema

我们才刚刚开始。我们已经告诉 ActiveRecord 要查找什么，但还没有创建 schema 或在其中放入任何内容。我们可以通过一个迁移来完成（`rails g migration add_reporting_schema`）：

[点击此处查看代码图片](link)

```
class AddReportingSchema < ActiveRecord::Migration
  def up
    sql = <<-SQL
      CREATE SCHEMA IF NOT EXISTS reporting;
      GRANT ALL ON SCHEMA reporting TO postgres;
    SQL
    execute(sql)
  end

  def down
    sql = "DROP SCHEMA IF EXISTS reporting;"
    execute(sql)
  end
end
```

这将在 schema 不存在时创建它。你的数据库用户将在新 schema 中拥有超级用户权限。该迁移授予 postgres 用户访问权限，以确保 `pg_dump` 和 `pg_restore` 能正常工作。这些是 Postgres 用于从数据库导出和导入数据的工具，也是创建备份的方式，同时在运行迁移以将新 schema 加载到其他数据库时也会用到。



schema 文件。

说到 schema 文件，你需要将其格式从 Ruby 更改为 SQL。这使我们能够进行比 Ruby schema 文件所能表达的更复杂的数据库设置。同样，这只是一个简单的单行添加。这次的更改是在 `config/application.rb` 中进行的。

点击查看代码图片

```
config.active_record.schema_format = :sql
```

设置好之后，你应该能够运行迁移来获取新的 schema。如果一切顺利，你还会得到一个名为 `db/structure.sql` 的新文件，其中包含创建所有数据库对象所需的全部 SQL。你可以删除 `db/schema.rb`，因为它将不再被使用。

如果你还没有运行，请继续执行 `bundle exec rake db:migrate` 来创建新的 schema。如果运行迁移时收到角色 `postgres` 不存在的错误，请执行以下步骤。

- 1. 运行 `rails dbconsole`。
- 2. 通过运行 `SELECT * FROM pg_roles` 查看数据库中指定了哪些角色。
- 3. 将迁移更改为你的用户可用的角色之一，然后重新运行。

### 代码检查点

要查看此阶段的代码，请访问 [https://github.com/DataVizToolkit/departures/tree/ch08.1](https://github.com/DataVizToolkit/departures/tree/ch08.1)。

### 在报表 Schema 中创建对象

现在我们有了一个专门用于报表数据和查询的 schema，我们需要在其中放置一些数据以供查询。

### 报表 Schema 中的物化视图

我们最早在[第 6 章"弦图"](#)中使用了物化视图。我们在迁移中嵌入了原始 SQL 来创建物化视图，但借助 ThoughtBot 和 Scenic gem（[https://github.com/thoughtbot/scenic](https://github.com/thoughtbot/scenic)），有一种替代方案可以帮助你清理代码。视图（或物化视图）的定义放在一个单独的文件中。将 Scenic gem 添加到你的 Gemfile（`gem 'scenic'`）中，然后运行 `bundle install`。

### Scenic 生成器

Scenic 为我们提供了一些新的生成器。`scenic:model` 生成器将创建一个迁移、模型、带有 fixture 的测试，以及一个用于 SQL 语句的文件。

点击查看代码图片

```
rails generate scenic:model june_departure --materialized
```

我们可以通过传入 `--materialized` 标志来告诉 Scenic 将视图创建为物化视图。物化视图将被命名为 `june_departures`。

### SQL 语句文件

你需要做的第一件事是重命名 SQL 语句文件，使其名称中包含 schema。

点击查看代码图片

```
mv db/views/june_departures_v01.sql → db/views/reporting.june_departures_v01.sql
```

`reporting.june_departures_v01.sql` 只是一个查询：

[点击查看代码图片](#)

```
SELECT
  id,
  unique_carrier,
  flight_num,
  tail_num,
  origin,
  dest,
  LEAD(origin) OVER(PARTITION BY tail_num ORDER BY day_of_month, dep_time) AS next_origin,
  to_date(year || '-' || month || '-' || day_of_month, 'YYYY-MM-DD') AS dep_date,
  dep_time,
  arr_time,
  actual_elapsed_time,
  dep_delay,
  arr_delay,
  diverted
FROM departures
WHERE year = 1999
  AND month = 6
  AND cancelled = false;
```

#### 报表 Schema 中物化视图的迁移

对应的迁移应该看起来相当熟悉。我们获得了一个名为 `create_view` 的新宏，它看起来与 `create_table` 非常相似。我们需要稍微帮助一下 ActiveRecord，将表的完全限定名称（包括 schema）放在引号中。除此之外，这个迁移没有什么特别之处。

[点击查看代码图片](#)

```
class CreateJuneDepartures < ActiveRecord::Migration
  def change
    create_view "reporting.june_departures", materialized: true
    add_index "reporting.june_departures", :tail_num
    add_index "reporting.june_departures", :origin
    add_index "reporting.june_departures", :dest
    add_index "reporting.june_departures", :unique_carrier
    add_index "reporting.june_departures", [:dep_date, :dep_time]
  end
end
```

当你运行迁移时，物化视图将被创建（物化）。

#### 报表 Schema 中物化视图的模型

最后一步是可选的，但这是一个好主意。我们可以通过在模型中提供完全限定名称来提醒 ActiveRecord 该表位于不同的 schema 中。请参见以下代码中的粗体行：

[点击查看代码图片](#)

```
class JuneDeparture < ActiveRecord::Base
  # NOTE: if you do not specify this, the schema is still in the
  # search path, so ActiveRecord will still find the table.
  # Name collisions between schema would be a problem.
  self.table_name = "reporting.june_departures"
  def self.refresh
    Scenic.database.refresh_materialized_view(table_name)
  end
end
```

### 访问报表 Schema 中的数据

现在我们已经完成了所有工作，可以使用 ActiveRecord 来查询数据了！

[点击查看代码图片](#)

```
>> JuneDeparture.first
JuneDeparture Load (8.5ms) SELECT "reporting"."june_departures".* FROM "reporting"."june_departures" LIMIT 1
=> #<JuneDeparture id: nil, unique_carrier: "NW", flight_num: 570, tail_num: "A367NW", origin: "MSP", dest: "MIA", next_origin: "MIA", dep_date: "1999-06-01", dep_time: 738, arr_time: 1202, actual_elapsed_time: 204, dep_delay: -2, arr_delay: -6, diverted: false>
```

> **代码检查点**
> 要查看此阶段的代码，请访问 [https://github.com/DataVizToolkit/departures/tree/ch08.2](https://github.com/DataVizToolkit/departures/tree/ch08.2)。

### 报表 Schema 中的表

物化视图很好用，因为它易于刷新数据，而且在迁移中你也可以稍微偷个懒，不必像创建新表时那样列出所有字段及其类型。我们能够通过 `SELECT * FROM june_departures` 来获取所需的数据。

你可能会觉得你真正想要的是一个实际的表。

### 报表 Schema 中表的迁移

这次迁移将用于一个标准表。唯一的不同之处在于它将放在报表 schema 中而不是 public schema 中。我们所要做的就是将 `:ua_departures` 符号替换为包含完全限定表名（包括 schema）的字符串，并列出所有字段。使用 Rails 模型生成器（`rails g model ua_departure`）创建模型和迁移。

[点击查看代码图片](#)

```
class CreateUaDepartures < ActiveRecord::Migration
  def change
    create_table 'reporting.ua_departures' do |t|
      t.string :unique_carrier, limit: 8
      t.integer :flight_num
      t.string :tail_num, limit: 8
      t.string :origin, limit: 3
      t.string :dest, limit: 3
      t.date :dep_date
      t.integer :dep_time
      t.integer :arr_time
      t.integer :actual_elapsed_time
      t.integer :dep_delay
      t.integer :arr_delay
      t.boolean :diverted
      t.string :next_origin, limit: 3
      t.timestamps null: false
    end
  end
end
```

当你运行这个迁移时，你将在报表 schema 中获得一个新表。查看 `structure.sql` 文件，看看 Postgres 是如何记录该表及其所有相关对象的。

### 报表 Schema 中表的模型

我们将 `table_name` 设置为包含 schema 的完全限定名称。虽然不是必须的，但这是留给未来的你的一条有用的线索。

```
class UaDeparture < ActiveRecord::Base
  self.table_name = "reporting.ua_departures"
end
```

### 分批批量插入记录

1999 年有几十万次美国联合航空的航班。我们可以尝试一次性插入所有数据，但这是一个**坏主意**。即使成功了，也会花费很长时间。更有可能的是它会失败，因为你会填满数据库的日志。我为此付出了惨痛的教训。

在本节的大部分时间里，我都在试图说服你，有时候数据库是进行大量数据处理的最佳场所。毕竟，它非常擅长自己的工作。但在某些情况下，Ruby 更好。Ruby 拥有更优雅的控制结构（例如循环）。我们还可以利用 Ruby 的 `lambda` 来定义查询，并使用递归反复调用它。使用 Rails 生成器（`rails g task reporting`）创建一个新的 rake 任务。新的 rake 任务内容请参见[清单 8.1](#)。

> **Ruby 的 Lambda**
>
> 块（Blocks）、过程（procs）和 lambda 可能会让人困惑。总的来说，它们都是所谓的闭包，即嵌入在周围代码中的一段代码。闭包的内容不被周围代码直接知晓。闭包执行其代码并返回结果。闭包也不是 Ruby 独有的。许多语言都有闭包的概念。
>
> Lambda 通常被认为是匿名函数。你不会像声明典型的 Ruby 方法那样声明 lambda，而是将代码赋值给一个变量。该变量可以被调用，并且会执行其代码。Lambda 可以接受参数。lambda 与 proc 的一个区别在于 lambda 会检查是否获得了正确数量的参数，而 proc 不会。
>
> 你可能会想，为什么不直接为 lambda 中的代码定义一个方法呢？原因在于 lambda 可以作为参数传递给方法。你将在[清单 8.1](#)中看到它的实际应用。

### 清单 8.1 安全的批量插入 Rake 任务

```
namespace :db do
  namespace :reporting do
    desc "Insert UA Departures into the reporting schema"
    task :insert_ua_departures => :environment do
      UPDATE_LIMIT = 250_000
      CONN = ActiveRecord::Base.connection

      def timestamp
        Time.now.utc.iso8601
      end

      def batch(sql_lambda:, limit: UPDATE_LIMIT, offset: 0, count: 0)
```



```markdown
sql = sql_lambda.call(limit,offset)
if (cmd_tuples = CONN.execute(sql).cmd_tuples) > 0
  count += cmd_tuples
  if count % (UPDATE_LIMIT*10) == 0
    print "\n#{timestamp} records so far: #{count} "
  else
    print "."
  end
  batch(
    :sql_lambda => sql_lambda,
    :limit => limit,
    :offset => offset+=limit,
    :count => count
  )
else
  puts "\n#{timestamp} Total records: #{count}"
end
end

sql = lambda do |limit, offset|
<<-SQL
WITH base_query AS (
  SELECT id,
         unique_carrier,
         flight_num,
         tail_num,
         origin,
         dest,
         to_date((((year || '-'::text) || month) || '-'::text) || day_of_month, 'YYYY-MM-DD'::text) AS dep_date,
         dep_time,
         arr_time,
         actual_elapsed_time,
         dep_delay,
         arr_delay,
         diverted,
         created_at,
         updated_at
  FROM departures
  WHERE unique_carrier = 'UA'
), ua_departures AS (
  SELECT *,
         lead(origin) OVER (PARTITION BY tail_num ORDER BY tail_num, dep_date, dep_time) AS next_origin
  FROM base_query
)
INSERT INTO reporting.ua_departures
SELECT id, unique_carrier, flight_num, tail_num,
       origin, dest, dep_date, dep_time, arr_time,
       actual_elapsed_time, dep_delay, arr_delay,
       diverted, next_origin, created_at, updated_at
FROM ua_departures
LIMIT #{limit} OFFSET #{offset};
SQL
end

batch(:sql_lambda => sql)
end
end
end
```

执行 rake 任务时使用 `bundle exec rake db:reporting:insert_ua_departures`。

当执行 `Departure.first` 时，我得到一条 ID 为 375 的记录，是从 SFO 到 PHL 的航班。

`batch` 方法是这个 rake 任务的主力。我们运行查询并获取受影响的行数（`cmd_tuples`）。我们利用 LIMIT 和 OFFSET 选项来逐步遍历数据。当没有行受影响时，我们就知道已经完成了。

> **代码检查点**

要查看此阶段的代码，请访问 https://github.com/DataVizToolkit/departures/tree/ch08.3。

### 小结

在本章中，我们稍微偏离了生成可视化的主题，转而讨论如何在不对应用程序和用户造成拖累的情况下满足报表需求。我们通过将常规事务数据与报表数据分离到不同的数据库模式来实现这一目标。接着，我讨论了如何使用 scenic gem 来维护报表模式中的视图和物化视图。最后，我讨论了如何在报表模式中创建表，并安全地批量插入数据。

# 第三部分：地理空间 Rails

到目前为止，我们已经讨论了使用 ActiveRecord 以及原始 SQL 来查询数据。我们使用这些数据完成了几种不同的数据可视化。这些可视化利用了多种不同类型的图表。我们构建的所有应用程序都有一个我们尚未解决的额外组成部分。它们都包含位置信息。

接下来的部分将讨论如何在 Rails 中处理地理空间数据。在[第 9 章"在 Rails 中处理地理空间数据"](link)中，我们讨论 PostGIS，即 Postgres 的 GIS 扩展。我们将讨论地理数据类型以及如何在你的 Rails 应用中使用它们。你还将学习如何导入数据，特别是称为 shapefile 的地理空间数据格式。

在[第 10 章"使用 Leaflet 和 Rails 制作地图"](link)中，我们在已构建的三个应用中都创建了地图，以便可视化地理空间数据。最后，在[第 11 章"查询地理空间数据"](link)中，我们将更深入地探讨地理空间查询，并将空间查询与其 ActiveRecord 对应物进行比较。

## 第 9 章 在 Rails 中处理地理空间数据

关于地理空间数据以及如何在 Rails 中自如运用它的讨论，完全可以单独写成一本书。我在本节中的目的不是涵盖所有 GIS 相关内容，而是为你提供足够的知识，让你能够高效工作并进一步探索这个主题。我正在打开一扇门，邀请你走进一个装满了令人惊叹事物的奇妙房间。

### GIS 入门

我们以对一些 GIS 概念的简要概述开始地理空间数据的介绍。这将为我们本章末尾以及最后两章创建地图和执行地理空间 SQL 查询的工作奠定基础。

### 是（经度, 纬度）不是（纬度, 经度）

你可能学过坐标是（纬度, 经度），但在地理空间数据的世界里，这不是正确的顺序。在 GIS 中，我们通常以 X 轴、Y 轴的形式来指代坐标。经度是 X 轴，纬度是 Y 轴。大多数情况下，所有 GIS 软件都会遵循这种模式。不过，确认这一点很重要。当你使用提供地理空间端点的第三方 API 时，特别需要确认顺序。

你可能想知道为什么我们通常会反过来说，以及为什么我们要"反向"学习。这可能要追溯到我们能测量什么。纬度很容易从船甲板上用六分仪测量。测量经度则需要一些特殊的东西。NASA JPL 的 Jeff Norris 博士在 2015 年 RubyConf 上发表了一次精彩的主题演讲，其中包括航海位置测量的历史（https://www.youtube.com/watch?v=BZg75PlmzXI）。

### 十进制度数

十进制度数（DD）是一种度量单位。实际上，它是你平时看到坐标时习惯的那种度量单位。帝国大厦的位置用 DD 表示是 (-73.985664, 40.748441)。小数位数越多，精度越高。一位小数可以识别到城市级别。三位小数可以达到街道级别，而六位小数才能指定到个人。

### 度分秒（DMS）

度分秒（DMS）是使用十进制度数之外的另一种选择。

一个圆有 360 度。地球是一个球体，赤道是环绕它的圆。因此有 360 个经度。它们在子午线处分为东经和西经。经度范围从 0° 到 180° 东经和 0° 到 180° 西经。本初子午线是零点。

纬度有 180°。赤道是纬度的零点。随着圆环向北和向南延伸，纬度度数变得更大。北极是 +90° N，南极是 −90° S。

帝国大厦的位置用 DMS 表示如下：

-   纬度：40° 44' 54.3876"N
-   经度：73° 59' 8.3904"W

想想你如何描述某物的位置。你会使用参考点吗？书在架子上。我的办公室在这条路的这个路口。传球从起球线传出了 27 码。这些都是某物相对于另一物的位置的例子。

基准面（datum）就是用于空间测量的参考。设定一个参考点，某物的位置就相对于该点而言。在北美洲，有三个主要基准面：

-   NAD27——1927 年北美基准面
-   NAD83——1983 年北美基准面
-   WGS84——1984 年世界大地测量系统

NAD27 和 NAD83 严格用于北美洲位置。NAD27 使用堪萨斯州一个牧场上的点作为参考点。NAD83 使用 250,000 个点作为参考，精确度要高得多。WGS84 覆盖全球，由美国国防部使用。GPS 由国防部开发，WGS84 是休闲和商业 GPS 使用的默认基准面。

### 地图投影

想象一个地球仪，上面有彩色玻璃制成的地图，内部有光照亮。你可以看到地图的图像投射在附近的墙上。地图投影描述了我们如何将球面地图显示在平面上。

你见过经纬线构成完美方格网的地图。你也见过有切口和弯曲经纬线的地图。后者的失真比前者小得多。这些是不同的地图投影。不同的地图投影会以不同方式扭曲地球仪。

### 空间参考系统标识符（SRID）

空间参考系统标识符（SRID）有助于定义我们如何精确计算将给定坐标放置在平面上的哪个位置，以及如何计算坐标之间的距离。如果你想对一小部分地理区域非常精确，那么应该使用该地理区域的 SRID。例如，EPSG:2248（http://spatialreference.org/ref/epsg/2248）是马里兰州的投影。SRID 将是 2248，你可以在马里兰州内计算非常准确的距离。德克萨斯州足够大，以至于被分成五个 SRID（2275–2279）。

另一方面，如果你想不那么精确，默认投影是 EPSG:4326（http://spatialreference.org/ref/epsg/4326）。这个的 SRID 是 4326，如果你不指定一个，通常就假定是这个。这也称为前文中描述的 WGS84。

不甘示弱的是，谷歌有自己的 Google Maps 投影。幸运的是，所有主要的 GIS 软件包都知道如何处理 SRID 900913。

大多数情况下，你可能会在熟悉的 4326 中度过绝大部分时间。当你处理石油和天然气地理数据或来自地方政府的数据时，才会开始涉足其他更具体的投影。

### 三种要素类型

我们想要把东西放在地图上。这些东西称为要素，有三种类型：点、线和多边形。我们可以用这三种要素类型画出任何我们需要画的东西。
```



#### 点 (Point)

最简单的要素是点 (X, Y)。请记住“是 (经度, 纬度) 而非 (纬度, 经度)”这一点，X 轴是经度，因此一个点是 (经度, 纬度)。你手机的最后已知位置就是一个点。如果你有一个存储位置数据的应用程序，请准备好处理大量的写入和记录，因为数据积累速度会很快。

#### 线 (Line)

线（也称为 linestring 或 polyline）是一系列点的序列。线可以是弯曲的。当你向 Google Maps（或你偏好的任何地图应用）请求路线时，它会向你展示一条代表路径的 linestring。

你还可以拥有多线 (multiline)。正如你可能猜到的，该要素中包含多条线。中国长城就是一个多线的例子，因为它被视为一个单一要素，但实际上由几个不连续的片段组成。

#### 多边形 (Polygon)

多边形至少有三条边且必须是封闭的，否则它就只是一条线。你所在城市的边界可以用多边形来表示。

与多线类似，你也可以拥有多多边形 (multipolygon)。肯塔基州可以存储为一个多多边形。肯塔基州有一块不连续的区域被称为“肯塔基弯曲 (Kentucky Bend)”，它被田纳西州和密苏里州包围。这种地理特征被称为飞地 (exclave)。

### PostGIS

PostGIS 是 Postgres 的一个空间数据库扩展。它增加了对地理对象的支持，并允许在 SQL 中运行位置（空间）查询。

我在本节的引言中提到我们所有的应用都有位置数据。实际上，目前还不是这样。其中两个应用拥有经纬度信息。马里兰州住宅销售应用有一份邮政编码列表，但没有这些邮编的地理信息。不过不用担心，我们会解决这个问题。

仅仅拥有纬度和经度不足以让我们的数据库将它们理解为位置坐标。我们需要教 Postgres 如何专门处理 GIS 数据。为此，我们需要使用 PostGIS 扩展。

### Postgres Contrib 模块

Postgres 是可扩展的。你可以通过额外的模块增加核心功能。Postgres 附带了数十个不属于核心系统但可以轻松使用而无需安装更多软件的模块。如果你使用过 `hstore` 数据类型，那么你就使用过这些 contrib 模块。大多数 GUI 工具（例如 pgAdmin）都使用了 `adminpack` contrib 模块。

PostGIS 不随 Postgres 一起分发，需要进行安装。依赖项和安装过程因系统而异，但核心依赖项包括：

- GEOS - GIS 的几何引擎
- GDAL - 地理空间数据抽象库
- ProJ4 - 制图投影库

### 安装 PostGIS

与大多数软件一样，安装 PostGIS 有多种方法。你可以手动安装并编译所有内容。不过，我实际上不会详细介绍那个选项。有一种更简单的通过命令行安装 PostGIS 的方法。此外，你可能不需要安装 PostGIS，我稍后也会讨论这一点。

#### 手动安装法

安装 PostGIS 最简单的方法是使用系统的包管理系统（homebrew、yum 或 apt）。这些工具通常也会处理所有依赖项。安装说明可以在此处找到：[http://trac.osgeo.org/postgis/wiki/UsersWikiInstall](http://trac.osgeo.org/postgis/wiki/UsersWikiInstall)。

#### 无需安装法

先不要急于下载和安装软件包，因为你的环境中可能已经安装了 PostGIS。如果你在 OSX 上使用 Postgres.app，你已经拥有了 PostGIS。Heroku 和 Amazon RDS 都支持 PostGIS，无需进一步安装。可能还有其他平台也支持。

要查看你的数据库是否支持 PostGIS，可以运行此命令：

```sql
SELECT name, default_version, installed_version
FROM pg_available_extensions
WHERE name LIKE 'postgis%';
```

你应该能看到至少一条记录：

| name | default_version | installed_version |
| :--- | :--- | :--- |
| postgis | 2.2.1 | 2.2.1 |

### PostGIS 函数

PostGIS 拥有大量函数。你可以在 PostGIS 参考文档中看到“PostGIS 用户可能需要”的函数子集 ([http://postgis.net/docs/reference.html](http://postgis.net/docs/reference.html))。

我最常用的函数通常围绕距离以及某个物体是否在某个几何形状之内。我们在 [第 11 章](http://example.com) “ [查询地理空间数据](http://example.com)” 中会更详细地讨论 PostGIS 函数，但这里先做一个快速概述，让你感受一下我们在 PostGIS 中可以做些什么。

#### ST_GeomFromText

数据库和语言都有数据类型。GIS 也有数据类型。`geometry` 数据类型是你将要进行的绝大多数（如果不是全部的话）GIS 计算的基础。有很多构造函数可以将某种形式的输入转换为 geometry。`ST_GeomFromText` 就是将点、多边形或线转换为 geometry 的方法。

#### ST_Centroid

多边形的中心点被称为质心 (centroid)。同样，几何体的几何中心也被称为质心。在缺乏更精确信息的情况下，我将使用地点的质心来计算从一个点到该地点的距离。

### ST_Distance 与 ST_DistanceSphere

计算距离需要你做出选择。更准确的计算是 `ST_DistanceSphere`，因为它考虑了地球是一个球体。而 `ST_Distance` 计算基本上假设地球是平的。虽然我们知道地球不是平的，但在某些场景下，平面地球视角是可行或首选的。例如，飞行模拟器可能会使用平面地球投影和计算。

这是一个计算从地点的质心到某个点的距离的示例：

```sql
SELECT round(CAST(ST_DistanceSphere(ST_Centroid(the_geom),
    ST_GeomFromText('POINT(-73.985664 40.748441)',4326)) AS numeric),2) AS dist_meters
```

你可以看到如此简单的任务中包含了这么多步骤。一旦你习惯了将其转换为 geometry 数据类型并使用正确的单位，流程会自然得多。

### ActiveRecord 与 PostGIS

我已经为你提供了最常看到的 GIS 概念的高层概述。现在是时候将注意力转移到 Rails 以及如何将 PostGIS 集成到 Rails 应用中。

### ActiveRecord PostGIS 适配器

配置 Rails 应用以利用 PostGIS 非常简单。我将在下一节中详细介绍具体细节。通过在 Gemfile 中添加 `activerecord-postgis-adapter` gem，ActiveRecord 就可以开始利用 PostGIS 函数。查看该 gem 的文档以获取更多信息 ([https://github.com/rgeo/activerecord-postgis-adapter](https://github.com/rgeo/activerecord-postgis-adapter))。

请将该 gem 添加到 departures 应用的 Gemfile 中并运行 `bundle install`。

### Rails PostGIS 配置

安装 `activerecord-postgis-adapter` gem 后，你还需要修改一个文件。打开 `database.yml` 文件。我们需要将数据库适配器从 `postgresql` 更改为 `postgis`。

现在使用此 rake 任务将 PostGIS 扩展添加到 `departures_development` 数据库中：

```bash
bundle exec rake db:gis:setup
```

仅仅在数据库服务器上可用该扩展是不够的。你必须专门为每个应用的数据库添加该扩展。这将把地理空间函数安装到数据库中。

至此，你已经准备好开始尝试 PostGIS 了！

> **代码检查点**
要查看此阶段的代码，请访问 [https://github.com/DataVizToolkit/departures/tree/ch09.1](https://github.com/DataVizToolkit/departures/tree/ch09.1)。

### PostGIS 托管注意事项

我倾向于不从零开始设置生产数据库服务器。配置和调优数据库不是我的强项。Heroku 的 Postgres 和 Amazon 的 RDS Postgres 服务都非常好且易于使用。如果你使用不同的托管 PostgreSQL 服务，你应该检查它是否提供 PostGIS。如果你是自己搭建服务器，请参考本章前面的安装指南。



### 在 Rails 中使用地理空间数据

航班起飞应用的数据库已配置为 PostGIS，但我们尚未配置任何模型或表来使用 GIS 特性类型。让我们更新 flights 模型以包含一个 POINT（点）。

#### 创建地理空间表字段

得益于 ActiveRecord PostGIS 适配器，我们可以在迁移中创建 GIS 特性字段。使用 Rails 生成器创建迁移（`rails g migration add_lon_lat_to_airports`）。在 airports 表中添加 POINT 的迁移如下所示：

```ruby
class AddLonLatToAirports < ActiveRecord::Migration
  def change
    add_column :airports, :lonlat, :st_point, :geographic => true
    add_index :airports, :lonlat, :using => :gist
  end
end
```

这为我们提供了一个名为 `lonlat` 的点数据类型，并且我们还告知 Postgres 对其建立索引。您可以查阅 ActiveRecord PostGIS 适配器文档以查看所有支持的字段类型。不要忘记运行迁移（`bundle exec rake db:migrate`）。

#### 纬度和经度

我尽量谨慎地使用 ActiveRecord 回调，因为它们很容易失控。然而，在创建记录时填充数据以及存储像几何图形（geometry）这样的计算数据时，它们非常有用。请记住，我们也可以在迁移中为字段定义默认值。

假设有一个包含经度和纬度字段的模型。为了在加载数据时为每条记录生成 POINT，我们只需在 Airport 模型中添加以下内容：

```ruby
module Factories
  GEO = RGeo::Geographic.spherical_factory(:srid => 4326)
end

before_create :set_lonlat

private
def set_lonlat
  self.lonlat = Factories::GEO.point(longitude, latitude)
end
```

这就是我们告知 RGeo（ActiveRecord PostGIS 适配器基于它构建）数据如何投影的方式。

不过，我们不需要真的去想象一个带有经纬度的模型，因为我们的 airports 表正好符合要求。使用上述代码作为模板，我们可以将 Airport 模型更新为如下所示：

```ruby
class Airport < ActiveRecord::Base
  module Factories
    GEO = RGeo::Geographic.spherical_factory(:srid => 4326)
  end

  before_create :set_lonlat

  def longitude
    long
  end

  def latitude
    lat
  end

  def lonlat
    Factories::GEO.point(longitude, latitude)
  end

  private

  def set_lonlat
    self.lonlat = Factories::GEO.point(longitude, latitude)
  end
end
```

我添加了两个便捷方法来提供名为 `latitude` 和 `longitude` 的属性，因为这是我预期字段应该叫的名字。此外，为每条新记录创建 `lonlat` POINT 的底层机制也已就绪。请注意，我们已经加载了这个表，因此目前没有任何记录设置了 `lonlat`。我提供了一个辅助方法来为**新**记录计算该值。我们可以创建一个迁移来修复现有记录。先记住这一点，我们稍后会回到这里。

#### 简单的 GIS 计算

现在 Rails 知道如何计算两个机场之间的距离了。我们可以看看旧金山的 SFO 和纽约市的 LGA 之间相距多远：

```ruby
sfo = Airport.find_by(:iata => "SFO")
lga = Airport.find_by(:iata => "LGA")
distance_meters = sfo.lonlat.distance(lga.lonlat)
distance_miles = distance_meters * 0.000621371
# => 2575.9719632552024
```

在查询中使用 PostGIS 函数将像这样：

```sql
SELECT ST_DistanceSphere(
  ST_GeomFromText('POINT(-122.3748433 37.61900194)',4326), -- SFO
  ST_GeomFromText('POINT(-73.87260917 40.77724306)',4326) -- LGA
)::NUMERIC * 0.000621371 AS dist_miles
```

### 处理 Shapefile

Shapefile 是一种用于传递地理空间信息的特殊文件格式。它实际上是一组协同工作的文件。该标准源自 Esri，不仅可以用在 PostGIS 中，也可以用在 ArcGIS 等其他 GIS 查看器中。

让我们从 `https://catalog.data.gov/dataset/usgs-small-scale-dataset-airports-of-the-united-states-201207-shapefile` 获取一个机场的 shapefile。我将其放在起飞应用的 `tmp` 目录中。您也可以在命令行下载该文件：

```bash
curl -o tmp/airportx010g.shp.tgz http://dds.cr.usgs.gov/pub/data/nationalatlas/airprtx010g.shp_nt00822.tar.gz
cd tmp
tar xzvf airportx010g.shp.tgz
rm airportx010g.shp.tgz
```

#### Shapefile 导入 Schema

既然如此，让我们在 `departures_development` 数据库中创建一个新的 schema。我们将使用 SQL 手动执行此操作。您可以打开 GUI 应用程序（如 pgAdmin），或者使用 `rails dbconsole` 命令从命令行登录数据库。

一旦进入 SQL 提示符，您可以使用以下 SQL 创建一个新的数据库 schema：

```sql
CREATE SCHEMA shapefiles
AUTHORIZATION barrettclark; -- 将此处替换为您的数据库用户名
```

#### 从 Shapefile 导入

现在我们拥有导入 shapefile 并查看数据所需的一切。解压您下载的 shapefile 压缩包。您应该能看到以下文件：

- airprtx010g.shp.dbf
- airprtx010g.shp.prj
- airprtx010g.shp.sbn
- airprtx010g.shp.sbx
- airprtx010g.shp.shp
- airprtx010g.shp.shx
- airprtx010g.shp.txt
- airprtx010g.shp.xml

导入 shapefile 的命令是 `shp2pgsql` (shapefile to pgsql)。它会将上述文件中的所有数据转换为 SQL 语句。您可以将中间的 SQL 语句保存到文件中，或者直接通过管道传给 `psql`。我将采用后者，但我建议您尝试一下，看看生成的 SQL 是什么样的。

完整的 shapefile 导入命令如下：

```bash
shp2pgsql -s 4326 tmp/airprtx010g.shp.shp shapefiles.airports | psql -h localhost -d departures_development -U barrettclark
```

同样，您需要将我的用户名替换为您自己的数据库用户名。

将此数据放入一个未在 `database.yml` 文件中注明的 schema 中，意味着它在 Rails 应用的视野之外。您在 schema dump 中看不到这个 schema 或这张表。不过，它在 Postgres 服务器内部是可见的。您可以通过在表名前包含 schema 名称（`shapefiles.airports`）在查询中引用该表。这在需要从 shapefile 执行 ETL 的导入场景中非常有用，或许您需要在数据进入目标数据库之前对其进行一些额外的处理。

#### Shapefile ETL

我在旅游业工作了几年，从未见过两个机场列表包含完全相同的机场。让我们看看刚才从 shapefile 导入的机场与我们已经拥有的机场匹配程度如何。为此，我们需要一个执行 `RIGHT OUTER JOIN` 的查询。如果您需要温习 SQL 连接，请参阅 [附录 C，“SQL Join 概述”。](Appendix C, "SQL Join Overview.")

查看两个表中所有机场的查询如下：

```sql
SELECT a1.iata, a1.state, a2.iata, a2.state
FROM airports a1
RIGHT OUTER JOIN shapefiles.airports a2 on a1.iata = a2.iata
WHERE a2.iata <> 'NONE' AND cntl_twr = 'Y'
ORDER BY a1.iata, a2.iata;
```

在您最喜欢的 SQL 编辑器中运行该查询，您会发现有些机场在现有的 airports 表中不存在。我们需要这些机场。我们必须拥有这些机场。

我们可以 `INSERT` 这些新机场，但从 Postgres 9.5 开始，我们获得了在同一个查询中更新现有记录的能力。没错，我们要进行一次 UPSERT！我们也可以在迁移中完成。使用 Rails 迁移生成器创建迁移（`rails g migration airports_upsert`）。我们将配置此迁移为不可逆，因为一旦更新了数据，就没有办法撤销。

##### 代码清单 9.1 机场 UPSERT 迁移

```ruby
class AirportsUpsert < ActiveRecord::Migration
  def up
    sql = <<-SQL.strip_heredoc
      -- 首先定义来自 shapefile 且我们可能想要插入的机场
      WITH shapefile_airports AS (
        SELECT iata, airpt_name, city, state, 'USA',
          latitude, longitude, NOW(), NOW()
        FROM shapefiles.airports
        WHERE iata <> 'NONE' AND cntl_twr = 'Y'
      )
      -- INSERT INTO SELECT FROM 查询
      INSERT INTO airports (
        iata, airport, city, state, country,
        lat, long, created_at, updated_at
      )
      SELECT * FROM shapefile_airports
      -- UPSERT!!
      ON CONFLICT (iata) DO UPDATE SET
        lat=EXCLUDED.lat,
        long=EXCLUDED.long,
        updated_at=NOW();
    SQL
    connection.execute(sql)
  end

  def down
    raise ActiveRecord::IrreversibleMigration
  end
end
```



在调试时，可以通过定义 CTE 形式的子查询来定义子查询，从而从数据中获取我们可能想要插入的完整机场列表。请回顾[第 5 章 “窗口函数、子查询和公用表表达式”](https://example.com)以温习公用表表达式（CTE）。

该表达式是将你的 `UPDATE` 语句推入一个 `INSERT INTO` 查询中，其中你使用 `SELECT FROM` 一个表，或者在这种情况下，使用 CTE。它不会排除已经存在的记录，因为我们在查询的最后阶段利用了 UPSERT 功能。

最后阶段是 UPSERT，它仅适用于 Postgres 9.5 及以上版本。对于任何已经拥有匹配 `iata` 值的记录，我们将更新三个字段。来自 shapefile 记录的值被放入一个我们可以调用的 `EXCLUDED` 记录中。我们将从 shapefile 机场中获取 `latitude`（纬度）和 `longitude`（经度），并且我们还将更新 `updated_at` 字段以指示记录更新的时间。

如果你使用的是较旧版本的 Postgres，则需要运行 [Listing 9.2](https://example.com) 中的 SQL 版本。

##### Listing 9.2 另一种机场 UPDATE SQL

[点击此处查看代码图片](https://example.com)

```sql
-- Begin by defining the airports from the shapefile that we might want to insert
WITH shapefile_airports AS (
  SELECT iata, airpt_name, city, state, 'USA',
    latitude, longitude, NOW(), NOW()
  FROM shapefiles.airports
  WHERE iata <> 'NONE' and cntl_twr = 'Y'
)
-- INSERT INTO SELECT FROM query
INSERT INTO airports (
  iata, airport, city, state, country,
  lat, long, created_at, updated_at
)
(
  SELECT * FROM shapefile_airports
  -- Filter for records that already exist
  WHERE NOT EXISTS (
    SELECT 1
    FROM airports
    WHERE airports.iata = shapefile_airports.iata
  )
)
```

运行迁移后，我们可以通过查看更新了多少条记录来确认 UPSERT 是否生效：

[点击此处查看代码图片](https://example.com)

```sql
# SELECT COUNT(*) FROM airports WHERE created_at <> updated_at;
count
-----
431
(1 row)
```

### 更新缺失的 `lonlat` 数据

现在是时候回到 `lonlat` 字段并为现有记录填充数据了。我们通过一个执行 UPDATE 查询的简单迁移来完成。由于迁移运行后无法撤销，因此此迁移也不是可逆迁移。迁移的内容如下：

[点击此处查看代码图片](http://www.bogus.com/)

```ruby
class UpdateAirportLonLat < ActiveRecord::Migration
  def up
    sql = <<-SQL.strip_heredoc
    UPDATE airports
    SET lonlat = ST_GeomFromText('POINT(' || long || ' ' || lat || ')',4326)
    WHERE lonlat IS NULL;
    SQL
    connection.execute(sql)
  end

  def down
    raise ActiveRecord::IrreversibleMigration
  end
end
```

现在我们拥有了所有的机场数据，并且我们使用了一些相当新的 Postgres 功能。

### 代码检查点

要查看此阶段的代码，请访问 https://github.com/DataVizToolkit/departures/tree/ch09.2。

### 本章小结

我们在本章中快速涵盖了大量内容。正如我在开头所说，这并不是为了对这些主题进行深度覆盖。我想为你提供一些通用 GIS 概念的关键亮点，以便你可以开始尝试使用它们。

在建立通用基础之后，我们探讨了 PostGIS 的一些关键方面：它是什么，如何获取，以及能用它做什么。你看到了一些奇怪的函数名称，例如 `ST_Distance`，然后你看到了如何使用它们。

我们只需通过简单的调整，就将 PostGIS 整合到了 Rails 应用中。感谢 ActiveRecord PostGIS 适配器所付出的艰苦努力，现在只需添加一个 gem 并更改数据库适配器名称就如此简单！

最后，我们通过导入 shapefile 将地理数据加载到应用的数据库中。你也可以像我们在之前的章节中那样加载文件，并使用 `Airport` 模型中的回调来处理地理信息。

## 第 10 章. 使用 Leaflet 和 Rails 制作地图

在本章中，你将学习如何使用一个名为 Leaflet 的 JavaScript 库来创建地图。我们将更新在本书中构建的所有三个应用程序。

我们首先通过更新天气应用来学习 Leaflet 地图绘制，以显示所有在 1836 年报告气温的气象站位置。

接下来，我们绘制加利福尼亚州所有机场的位置，并实现一种聚类策略，以在视觉上简化机场密集区域。绘制完机场后，我们将绘制州内两端两个机场之间的飞行路径。

最后，我们通过导入邮政编码的 shapefile 来更新马里兰州住宅销售应用，以便我们可以对它们进行地图标注。然后，我们通过添加颜色来表示中位数，将地图转换为分级统计图（choropleth）。

### Leaflet

Leaflet 是一个用于创建地图的 JavaScript 库。它定义了使用可伸缩矢量图形（SVG）在网页上绘制地理元素的功能。Leaflet 没有依赖项，可以与 d3 和 jQuery 等流行库结合使用。Leaflet 还拥有用于增加功能或更便捷地与地图内容提供商交互的插件。我们将使用几个来自 Mapbox 的插件。

### 地图瓦片 (Map Tiles)

Leaflet 可以实现很多酷炫的功能，但如果没有图像，你将看不到任何效果。你并不是直接获得一张巨大的地图图像来进行缩放和平移，而是获得地图的多个切片，Leaflet 将这些切片无缝地拼接在一起形成完整的地图。这些切片被称为“瓦片”（tiles）。你可以在图 10.1 中看到这些瓦片的外观示例。

![](img/1e4cbfbd882e2fabc1446128283888f8_138_0.png)

**图 10.1 渲染的地图瓦片**

当你平移时，系统会提供新鲜的瓦片。当你放大或缩小时，也会获得一组新的瓦片。每个缩放级别都有自己的一套地图瓦片图像。Leaflet 负责获取瓦片并将其放置在页面上。GIS 软件能够无缝转换地图投影并将其组合在一起的方式仍然令我惊叹。

### 地图图层 (Map Layers)

地图图层是一种组织地图内容的方式。前一节中拼接在一起的瓦片通常被称为基础图层（base layer）。这通常是指没有添加额外功能的地图。它可以是卫星视图、地形视图或提供商提供的任何其他视图。

你可以在基础图层之上添加包含各种功能或功能分组（例如：道路、交通、兴趣点）的图层。一个地图可以拥有数十个图层。每个图层的背景都是透明的，因此它们不会相互干扰。你还可以为地图添加控件，允许用户开启或关闭图层。

Leaflet 本身不提供基础图层，但可以与许多不同的地图瓦片提供商配合使用。在本章中，我将通过 Mapbox Leaflet 插件使用 Mapbox。其他提供商包括 Bing、Google 和 OpenStreetMap。你也可以运行自己的瓦片服务器。

### 将 Leaflet 整合到 Rails 中以可视化气象站

我们的第一张地图将非常简单。天气应用的数据库没有配置 PostGIS，也不需要配置。我们需要做的一切都在前端完成。

#### 为地图使用独立的 Rails 布局

我们要做的第一件事是创建一个新布局。我们所有应用中的通用布局都包含用于从 CDN 获取 D3 的 JavaScript 标签。Leaflet 与 D3 是分开的，且我们不会将两者结合使用。

创建一个新布局就像将应用布局复制到另一个文件然后编辑该新文件一样简单。我将新布局命名为 `map.html.erb`，它看起来像这样：

点击此处查看代码图片

```html
<!DOCTYPE html>
<html>
<head>
<title>NOAA Weather Data</title>
<%= stylesheet_link_tag 'application', media: 'all', 'data-turbolinks-track' => true %>
<%= javascript_include_tag "https://api.tiles.mapbox.com/mapbox.js/v2.2.4/mapbox.js" %>
<%= stylesheet_link_tag "https://api.tiles.mapbox.com/mapbox.js/v2.2.4/mapbox.css" %>
<%= javascript_include_tag 'application', 'data-turbolinks-track' => true %>
<%= csrf_meta_tags %>
</head>
<body data-mapbox-token="<%= ENV['MAPBOX_TOKEN'] %>">

<%= yield %>

</body>
</html>
```

主要区别在于移除了 D3 的引用，并包含了两个新的 Mapbox 引用。你还会注意到 `body` 标签中存储的额外数据。我们将拥有一个 Mapbox 的 API 令牌，我们不希望将其暴露在代码或 JavaScript 中。我们可以像使用其他服务一样调用环境变量，但将它们引入 JavaScript 环境需要一些额外的设置。`body` 标签上的 `data` 属性就是我们将该数据暴露给...

从服务端传递 JavaScript。在本地开发中，设置环境变量最简单的方法是将它们放入 `.env` 文件中。有关使用 `.env` 文件的更多信息，请参阅附录 A “Ruby 和 Rails 设置”。

> **安全注意事项**

将 API 令牌放入环境变量并通过 body 标签调用，是从“不将凭据放入源代码或源代码控制”的角度来解决安全问题的。尽管如此，页面中仍然可以看到访问令牌。你可以通过查看源代码来看到该访问令牌。如果安全性是一个关键考量，且你希望尝试限制凭据在 JavaScript 中的可见性，那么你需要通过另一个 SSL 终端节点暴露这些数据，或者将凭据保留在服务器上，完全不对 JavaScript 开放。

太棒了！天气应用现在已经配置好可以生成地图了。

#### Map 控制器

我们可以将地图放在与天气图表相同的控制器中，但我希望拥有完全独立的路由。最干净的方法是创建一个新控制器 (`rails g controller map index --skip-helper`)。我们需要两个动作（action），就像其他所有图表一样。第一个动作将提供视图，我们已经通过生成器为其创建了基础。一旦视图加载，JavaScript 将触发并从第二个控制器动作请求数据。Map 控制器如下所示：

[点击此处查看代码图片](link-to-image-placeholder)

```ruby
class MapController < ApplicationController
  layout "map"

  def index; end
  def map_data
    sql = <<-SQL.strip_heredoc
      SELECT *
      FROM weather_stations
      WHERE station_id IN (
        SELECT DISTINCT station
        FROM weather_readings
        WHERE reading_date < '1837-01-01'
        AND reading_type IN ('TMAX', 'TMIN')
      )
    SQL
    @stations = ActiveRecord::Base.connection.execute(sql)
  end
end
```

你可以在第二行看到我们指定了要使用不同的布局。index 动作不需要执行任何操作。我们可以完全省略它，但我喜欢把它留在那以表明它的存在。

map_data 动作执行了一个 SQL 查询。这次我没有将查询放入模型或数据库视图中。它不是很长，且专门用于应用程序的地图绘制方面。对我来说，放在这里感觉没问题。该查询的目的是为我们提供在 1836 年报告过温度读数的各种天气站列表。共有五个天气站符合这些标准。

在我们离开本节之前，为 map_data 动作添加路由：

[点击此处查看代码图片](link-to-image-placeholder)

```
get 'map/map_data', :defaults => { :format => 'json' }
```

#### Map 索引页

地图索引页非常简单。事实上，我复制了一个现有的图表视图并更新了函数。我还确保我们有一个目标 div 来放置地图。地图 div 有一个 ID，通常是 map，但它可以是你想要的任何名称（只要它是有效的）。以下是 map.html.erb 的内容：

[点击此处查看代码图片](Click here to view code image)

```html
<script>
$(document).on('ready page:load', function(event) {
  // apply non-idempotent transformations to the body
  makeMap();
});
</script>

<!-- A map will magically appear here -->
<div id="map"></div>
```

在思考基础页面时，我们还应该包含 CSS 来定义地图 div 的大小。app/assets/stylesheets/map.scss 如下所示：

```scss
body {
  margin: 0;
  padding: 0;
}
#map {
  position: absolute;
  top: 0;
  bottom: 0;
  width: 100%;
  height: 600px;
}
```

#### Map Data GeoJSON 视图

你可能已经注意到，我们没有在 map_data 动作中直接响应 JSON。这是因为我们需要将数据格式化为一种特殊的 JSON 格式，称为 GeoJSON。根据 GeoJSON.org 的定义，“GeoJSON 是一种用于编码各种地理数据结构的格式”。简单来说，它就是遵循地理软件特定约定的 JSON。

为了获取 GeoJSON，我们将为 map_data 视图使用一个 JSON 构建器（builder）文件。构建器文件类似于 ERB 文件。它可以访问会话中的实例变量，并知道如何迭代集合。构建器文件是响应结构化数据的绝佳方式。出于这个原因，XML 和 JSON 构建器在 Rails 项目中相当常见，尤其是对于 API。有关 JSON 构建器的更多信息，请参阅 JBuilder 文档：https://github.com/rails/jbuilder。

创建一个名为 app/views/map/map_data.json.jbuilder 的文件。文件内容如下：

[点击此处查看代码图片](Click here to view code image)

```ruby
json.type "FeatureCollection"
json.features @stations do |station|
  json.type "Feature"
  json.properties do
    json.set! "marker-color", "#9932CC"
    json.set! "marker-symbol", "circle"
    json.set! "marker-size", "small"
    json.title "#{station['station_id']} (#{station['name']})"
  end
  json.geometry do
    json.type "Point"
    json.coordinates [station['longitude'], station['latitude']]
  end
end
```

第二行迭代了控制器从数据库获取的 `@stations` 数组。每个天气站将成为我们构建的要素层（feature layer）中的一个要素（feature）。每个要素包含属性（properties）和几何形状（geometry）。

属性是你定义要素外观以及可用信息的地方。在这里，我们将标记颜色设置为紫色，并在标记中放入一个白色圆圈。我们包含一个名为 `title` 的属性来标识该要素。你可以根据需要定义任意数量的属性，并随意命名。在使用 D3 选择器在地图上对要素进行分组和过滤时，这些属性非常有用。

几何形状才是使之成为 GeoJSON 的关键。在[第 9 章，“在 Rails 中处理地理空间数据”](https://example.com)中，我讨论了一些几何数据类型。在这里你可以看到这是一个点（point）。它有一个单一的坐标（经度，纬度）。

格式化后的 JSON 响应如下所示（除了数组中实际有五个天气站）：

[点击此处查看代码图片](https://example.com)

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "marker-color": "#9932CC",
        "marker-symbol": "circle",
        "marker-size": "small",
        "title": "GM000004204 (JENA STERNWARTE)"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [
          "11.5842",
          "50.9267"
        ]
      }
    }
  ]
}
```

这五个点的 GeoJSON 负载并不大。但几何数据可能会非常庞大。想象一下，如果要列出绘制城市或国家边界线所需的所有点，需要大量的点才能使线条看起来正确。你可以删除部分点，这将使线条变得平滑并减小数据量。

平滑处理也会降低几何形状的保真度（精度）。当你缩小查看时可能不会注意到，但当你放大平滑数据集时，绝对会注意到。平滑处理不是我在本书中将要涵盖的技术。请记住这一点，当你看到地图在屏幕上缓慢绘制时，它可能正在进行繁重的计算。

#### 绘制天气站地图

现在剩下的唯一工作就是编写绘制地图的 JavaScript。我们使用了 Mapbox Leaflet 插件。这使我们能够访问 Mapbox 的地图影像基础层。Mapbox 插件还提供了一些额外的便利和功能。你需要创建一个账户并获取访问令牌。Mapbox 提供免费的入门计划，因此你可以免费探索和实验。如果你还没有注册，请现在注册，并确保将你的 API 令牌放入 `.env` 文件中，或者像前文讨论的那样将其作为环境变量可用。

我们的 `makeMap()` 函数代码如下所示：

```javascript
function makeMap() {
  // initialize the map on the "map" div with a given center and zoom
  L.mapbox.accessToken = $('body').data('mapboxToken');
  var map = L.mapbox.map('map', 'mapbox.streets')
    .setView([39.045753, -76.641273], 9);

  // Create a feature layer with the map_data GeoJSON
  var featureLayer = L.mapbox.featureLayer()
    .loadURL('/map/map_data.json')
    .addTo(map);

  // featureLayer.getBounds() returns the corners of the furthest-out
  // markers. map.fitBounds() makes sure the map contains these.
  featureLayer.on('ready', function(e) {
    map.fitBounds(featureLayer.getBounds());
  });
}
```

该函数分为三个阶段。第一步是使用 `mapbox.streets` 基础层在页面上放置一张地图。你可以看到我们如何调用填充在 body 标签中的环境变量来获取访问令牌。有了它，我们现在可以向 Mapbox 请求地图及其瓦片（tiles）。我们还将地图中心设在某个坐标上，并将缩放级别设置为 9。

通常有 18 个缩放级别，但不同的提供商和图层提供不同的保真度和缩放级别。卫星视图可能是受可用照片限制最多的图层。如果你在卫星视图中平移地图，你会发现当你循环浏览该提供商的可用影像目录时，会出现不同颜色的照片——因为它们并非在同一时间拍摄的。

此时，如果我们不再做其他操作，我们将拥有一张以巴尔的摩附近为中心的地图。它会是一张很漂亮的地图，但不会显示我们的任何数据。这就是 `makeMap()` 函数的第二个阶段。

要素层（feature layer）其实就是一种花哨的说法，指在基础层之上的另一个包含要素（内容）的图层。该图层是透明的，因此不会干扰基础层上的地图瓦片。我们从 `map_data` 动作获取的 GeoJSON 会告诉 Leaflet 将我们的要素放在哪里。第二阶段的最后一步是将新的要素层添加到地图中。这不会自动发生。在地图中可以定义多个图层，但并非所有图层同时可见。这给了用户选择查看内容的权限。在我们的例子中，我们只有一个图层，并且我们希望它是可见的。

最后一个阶段是在图层渲染完成后，将地图重新居中到可见的标记上。`fitBounds` 函数还会重置缩放级别以显示所有标记。在幕后，Mapbox 正在所有标记周围绘制一个名为**边界框（bounding box）**的东西。这简单来说就是一个矩形，其

每个角都被定义为一个坐标。这些坐标用于设置地图的框架和缩放级别。我们将在下一章中更详细地讨论边界框（bounding boxes）。

地图看起来像[图 10.2](#)。访问 http://localhost:3000/map/index 查看你的地图。我们在[第 4 章](#] “处理大型数据集”中加载了 1940 年的天气读数。尝试更新控制器中的查询以查看这些气象站。提示：查看 BETWEEN 比较运算符 (https://www.postgresql.org/docs/current/static/functions-comparison.html)。

![](img/1e4cbfbd882e2fabc1446128283888f8_144_0.png)
**图 10.2** 1836 年报告温度的气象站

### 代码检查点

要查看此阶段的代码，请访问 https://github.com/DataVizToolkit/weather/tree/ch10.1。

### 机场可视化

我们将处理的下一个应用是航班起飞应用。我们在[第 6 章](#] “弦图”中处理过起飞数据。现在我们将把注意力转向。

#### 标记（Markers）

该应用的设置与之前的应用非常相似。我们可以先将天气应用的地图布局复制到此应用的布局文件夹 (`app/views/layouts/map.html.erb`) 中。将布局中的标题标签更新为 Airports。

接下来我们需要一个新的控制器、视图和路由。将控制器命名为 `AirportsController`。重新执行“[地图控制器](#)”部分的步骤，以创建所需的文件和路由。你需要更新 `app/assets/javascripts/airports.js` 中的 `loadURL()` 调用，以使用 `airports/map_data.json` 路由。不要忘记复制 CSS 样式。

现在我们只需要更改两个文件：控制器和 GeoJSON。

控制器中的 `map_data` 操作需要从数据库中获取机场。机场数量很多。你可以提取所有机场并映射它们。Leaflet 可以处理，但由于我们不想把所有机场都放在地图上，运行起来会花一些时间。此外，包含所有这些要素的 GeoJSON 载荷也会变得非常臃肿，而且很可能没有人需要一次性看到所有机场。

相反，我们只获取加利福尼亚州的机场：

```ruby
@airports = Airport.where(state => "CA").where("iata !~ '[0-9]'")
```

第二个 where 条件过滤掉了 IATA 代码中包含数字的机场。这不能捕捉到所有小型机场，但能捕捉到其中大部分。机场的 GeoJSON 视图如下所示：

```ruby
json.type "FeatureCollection"
json.features @airports do |airport|
  json.type "Feature"
  json.properties do
    json.set! "marker-color", "#9932CC"
    json.set! "marker-symbol", "circle"
    json.set! "marker-size", "small"
    json.title "#{airport.squish} (#{airport.iata})"
  end
  json.geometry do
    json.type "Point"
    json.coordinates [airport.longitude, airport.latitude]
  end
end
```

如果你运行起飞应用并访问 http://localhost:3000/airports/index，你应该能看到图 10.3。

![](img/1e4cbfbd882e2fabc1446128283888f8_145_0.png)
**图 10.3** 加利福尼亚州机场标记

标记仍然很多。我们需要一个处理过多视觉信息的策略。我们需要整合信息，这可以通过标记聚合（marker clustering）来实现。

> **代码检查点**
要查看此阶段的代码，请访问 https://github.com/DataVizToolkit/departures/tree/ch10.1。

#### 标记聚合（Marker Cluster）

标记聚合将几个靠近的标记合并为一个单一单元。通常，你会看到一个带有数字的圆圈。Leaflet 可以通过 Marker Cluster 插件为我们处理。我们只需要更新两个文件。

首先，我们更新地图布局文件，以包含标记插件的脚本和样式文件。将这些放在地图布局中 Mapbox JavaScript 和样式表文件之后：

```erb
<%= javascripts_include_tag 'https://api.mapbox.com/mapbox.js/plugins/leaflet-markercluster/v0.4.0/leaflet.markercluster.js' %>
<%= stylesheets_link_tag 'https://api.mapbox.com/mapbox.js/plugins/leaflet-markercluster/v0.4.0/MarkerCluster.css' %>
<%= stylesheets_link_tag 'https://api.mapbox.com/mapbox.js/plugins/leaflet-markercluster/v0.4.0/MarkerCluster.Default.css' %>
```

我们需要更新的第二个文件是 `airports.js`，我们在其中绘制要素层。更新后的 JavaScript 如下所示：

```javascript
function makeMap() {
  // initialize the map on the "map" div with a given center and zoom
  L.mapbox.accessToken = $('body').data('mapboxToken');
  var map = L.mapbox.map('map', 'mapbox.streets')
    .setView([39.045753, -76.641273], 9);

  L.mapbox.featureLayer('/airports/map_data.json').on('ready', function(e) {
    var clusterGroup = new L.MarkerClusterGroup({
      maxClusterRadius: 35
    });
    e.target.eachLayer(function(layer) {
      clusterGroup.addLayer(layer);
    });
    map.addLayer(clusterGroup);

    map.fitBounds(clusterGroup.getBounds());
  });
}
```

我对脚本进行了一些微调，并利用了 Mapbox 允许我们将文件或路由传递给 `L.mapbox.featureLayer` 来处理 GeoJSON 的特性。我们不再为所有标记定义一个要素层，而是定义一个标记聚合组。每个聚合体作为图层添加到地图上。然后，我们获取聚合组中所有聚合体的整体边界框，以重新居中地图。

刷新浏览器，你应该能看到图 10.4。

![](img/1e4cbfbd882e2fabc1446128283888f8_147_0.png)
**图 10.4** 带有标记聚合的加利福尼亚州机场标记

这样好多了。现在我们可以看到机场的位置以及它们的集中程度。当你将鼠标悬停在其中一个聚合体上时，可以看到该聚合体代表的边界被高亮显示，如图 10.4 中的洛杉矶地区一样。

> **代码检查点**
要查看此阶段的代码，请访问 https://github.com/DataVizToolkit/departures/tree/ch10.2。

#### 绘制飞行路径

我们在机场地图上要做的最后一件事情是在两个机场之间绘制一条弧线，以表示飞行路径。这可能不是实际的飞行路径，而是考虑到地球曲率的最直接路径。首先，我们需要从 Mapbox Leaflet 插件中包含另一个用于生成弧线的文件。将此内容添加到地图布局中：

```erb
<%= javascript_include_tag "https://api.mapbox.com/mapbox.js/plugins/arc.js/v0.1.0/arc.js" %>
```

并在 `airports.js` 的 `map.fitBounds` 调用之前添加以下内容：

```javascript
// Add arc between BLH and CEC
var blh = { x: -114.7168764, y: 33.61916278 }
  , cec = { x: -124.2365333, y: 41.78015722 }
  , generator = new arc.GreatCircle(blh, cec, { name: 'BLH to CEC' })
  , line = generator.Arc(100, { offset: 10 });
L.geoJson(line.json()).addTo(map);
```

当你刷新地图时，你应该能看到一条轻微弯曲的线，从加利福尼亚州北端的机场（CEC - Jack McNamara 机场）延伸到南端（BLH - Blythe 机场），如图 10.5 所示。

![](img/1e4cbfbd882e2fabc1446128283888f8_148_0.png)
**图 10.5** 飞行路径

### 代码检查点

要查看此阶段的代码，请访问 https://github.com/DataVizToolkit/departures/tree/ch10.3。

### 邮政编码可视化

我们将处理的最后一个应用是马里兰州住宅销售应用。我们上一次处理这些数据是在第 5 章 “窗口函数、子查询和公用表表达式” 中，在那章中我们创建了每个邮政编码及其销售中位数的散点图。我们也可以在地图上按邮政编码可视化销售数据，并使用颜色来表示每个邮政编码的中位数。

### 为 PostGIS 更新马里兰州住宅销售应用

在我们可以绘制马里兰州邮政编码地图之前，我们需要更新应用和数据库以使用 PostGIS。为了实现这一点，我们需要更新三件事：

- 包含 `activerecord-postgis-adapter` gem 并运行 `bundle install`
- 将 `database.yml` 中的数据库适配器更新为 `postgis`



- 运行 `bundle exec rake db:gis:setup`

请参考 [第 9 章](Chapter 9) 以获取关于这些步骤的更多信息。

#### 邮政编码地理数据

我们已经在数据库中加载了邮政编码列表，但还没有定义邮政编码地理数据的任何内容。我发现最合适的是 shapefile。我们在 [第 9 章](Chapter 9) 中首次讨论了 shapefile。

#### 邮政编码 Shapefile

马里兰州在 [http://www.mdp.state.md.us/msdc/S5_Map_GIS.shtml](http://www.mdp.state.md.us/msdc/S5_Map_GIS.shtml) 提供了丰富的 GIS 数据。我们感兴趣的文件是邮政编码制表区（Zip Code Tabulation Area）的 Tiger Shape File，可以在 [http://www.mdp.state.md.us/msdc/census/cen2010/maps/tiger10/zcta2010.zip](http://www.mdp.state.md.us/msdc/census/cen2010/maps/tiger10/zcta2010.zip) 找到。下载 zip 文件后，你需要将内容解压到一个目录中。你可以通过命令行使用 unzip 命令来完成：

```
unzip zcta2010.zip -d tmp/maryland
```

该 shapefile 的投影坐标系是我们尚未遇到过的：NAD83 State Plane Maryland FIPS 1900 (meters)。这不是一个我们可以直接使用的投影。在导入数据之前，我们需要将此 shapefile 从 NAD83 基准重新投影到 WGS84 基准。4326 SRID 是一个 WGS84 投影，这正是我们希望为该数据使用的一种。

#### 重新投影邮政编码 Shapefile

更改 shapefile 的投影需要一些额外的软件。我对马里兰州数据的初步搜索一直指向 ExpertGPS。不过，我从未用过 ExpertGPS，因此无法评价其功能或易用性。然而，我使用过 QGIS（原名为 Quantum GIS），这也是我将用于此任务的工具。QGIS 支持 Windows、OS X、Linux 和 Android。请访问 [QGIS.org](QGIS.org) 查找适用于你平台的安装方法。在这些示例中，我使用的是 2.14.0 版本。

安装并运行 QGIS 后，打开你下载的 shapefile。在浏览器面板中导航到 `tmp/maryland/zctz_statewide_shoreline.shp` 文件并打开它。打开时，你应该会看到一个类似于 [图 10.6](Figure 10.6) 的选项窗口。找到 EPSG:102285 (NAD83 State Plane Maryland FIPS 1900) 的条目并选择确定。

![](img/1e4cbfbd882e2fabc1446128283888f8_150_0.png)
**图 10.6 QGIS 导入对话框**

你应该会在白色背景上看到马里兰州的轮廓以及所有的县。这个 shapefile 仅包含马里兰州，因此你不会看到美国其他地区或大西洋。为了以不同的投影导出图层，我们需要将其保存为新图层。在顶部菜单中选择 Layer（图层），然后选择 Save As（另存为）。

选择保存文件的位置。我将我的文件导出回了 tmp/maryland 目录。你还需要选择一个投影。选择 “Default CRS (EPSG: 4326 - WGS 84)”。我在图 10.7 的导出对话框中勾勒出了你需要设置的两个选项。

![](img/1e4cbfbd882e2fabc1446128283888f8_151_0.png)
**图 10.7 QGIS 导出对话框**

做出这些选择后点击确定，你就得到了一个重新投影的 shapefile！

#### 导入邮政编码 Shapefile

现在我们有了所需投影的 shapefile，我们使用在 [第 9 章](Chapter 9) 中用过的 `shp2pgsql` 命令来导入数据：

[点击此处查看代码图片]

我们还需要一个模型文件，以便在 ActiveRecord 和 Rails 中充分利用这些数据。我们使用 Rails 模型生成器来完成此操作，并告诉它跳过迁移，因为表已经存在。

[点击此处查看代码图片]

```
rails g model zipcode --skip-migration
```

现在我们的应用程序准备好处理地理空间邮政编码数据了。为了确认重新投影是否成功，我们可以查看其中一个邮政编码的质心：

[点击此处查看代码图片]

```
Zipcode.find_by(:zcta5ce10 => "21529").geom.centroid
```

你应该看到以下输出：

[点击此处查看代码图片]

```
#<RGeo::Geos::CAPIPointImpl:0x3fbfcf965e64 "POINT (-78.76859885632825 39.706068328507996)">
```

在操作过程中我弄错了几次，看到了在 20,000 范围内的坐标！它们无法正确映射。

### 映射邮政编码

控制器、路由、视图、JavaScript 和 CSS 都遵循我们在本章前两个应用程序中采用的相同模式。

#### 控制器和路由

我们可以使用 Rails 生成器设置控制器。我们不需要辅助文件，所以可以跳过它。

[点击此处查看代码图片]

```
rails g controller map --skip-helper
```

控制器操作如下所示：

[点击此处查看代码图片]

```
def index; end
def map_data
  @zipcodes = SalesFigure.zipcode_data
end
```

路由如下所示：

[点击此处查看代码图片]

```
get 'map/index'
get 'map/map_data', :defaults => { :format => 'json' }
```

#### 视图文件

在这个应用中我们将使用应用程序布局。在包含 D3 之后添加这两行：

[点击此处查看代码图片]

```
<%= javascript_include_tag "https://api.tiles.mapbox.com/mapbox.js/v2.2.4/mapbox.js" %>
<%= stylesheet_link_tag "https://api.tiles.mapbox.com/mapbox.js/v2.2.4/mapbox.css" %>
```

jQuery、D3 和 Leaflet 可以和谐共存。请确保你还在布局的 body 标签中添加 Mapbox 令牌：

[点击此处查看代码图片]

```
`<body data-mapbox-token="<%= ENV['MAPBOX_TOKEN'] %>">
```

地图视图文件 (`app/views/map/index.html.erb`) 如下所示：

[点击此处查看代码图片]

```
<script>
$(document).on('ready page:load', function(event) {
  // apply non-idempotent transformations to the body
  makeMap();
});
</script>

<!-- A map will magically appear here -->
<div id="map"></div>
```

样式表如下所示：

[点击此处查看代码图片]

```
body {
  margin: 0;
  padding: 0;
}

#map {
  position: absolute;
  top: 0;
  bottom: 0;
  width: 100%;
  height: 600px;
}

.map-legend ul {
  list-style: none;
  padding-left: 0;
}

.map-legend .swatch {
  width: 20px;
  height: 20px;
  float: left;
  margin-right: 10px;
}

.leaflet-popup-close-button {
  display: none;
}

.leaflet-popup-content-wrapper {
  pointer-events: none;
}
```

最后，在 `app/assets/javascripts/map.js` 中添加 JavaScript：

[点击此处查看代码图片]

```
function makeMap() {
  // initialize the map on the "map" div with a given center and zoom
  L.mapbox.accessToken = $('body').data('mapboxToken');
  var map = L.mapbox.map('map', 'mapbox.streets')
    .setView([39.045753, -76.641273], 9);

  var featureLayer = L.mapbox.featureLayer()
    .loadUrl('/map/map_data.json')
    .addTo(map);

  // featureLayer.getBounds() returns the corners of the furthest-out
  // markers. map.fitBounds() makes sure the map contains these.
  featureLayer.on('ready', function(e) {
    map.fitBounds(featureLayer.getBounds());
  });
}
```

#### 数据

现在我们需要编写查询来检索并格式化数据。你可以将查询放在模型中或控制器中。在此应用中，我选择了在 `SalesFigure` 模型中使用类方法：

[点击此处查看代码图片]

```
def self.zipcode_data
  sql = <<-SQL
    SELECT sales.id, sales.zipcode, sales.jurisdiction, sales.total_sales,
    sales.median_value, z.gid, z.statefp10, z.zcta5ce10, z.geoid10,
    z.classfp10, z.mtfcc10, z.funcstat10,
    ST_AsGeoJSON(z.geom)::JSON AS geometry
    FROM sales_figures sales
    JOIN zipcodes z ON sales.zipcode = z.zcta5ce10
  SQL
  connection.execute(sql)
end
```

在这个查询中，我通过 `ST_AsGeoJSON` 引入了另一个 PostGIS 函数。如果你查看其中一个邮政编码记录及其所有坐标，你会发现几何（`geom`）列被解析为坐标。这些坐标在数据库中实际上是以不同的格式存储的。我们需要将该 `geometry` 数据类型转换为**已知文本**（WKT）表示。我们还需要数据以 GeoJSON 格式呈现，PostGIS 可以为我们完成这一点。

如果你愿意，也可以添加模型关联。虽然在这个应用中我们不会使用这些关联，但清晰地记录关系总是有好处的。在 `SalesFigure` 模型中：

[点击此处查看代码图片]

```
has_many :zipcodes, :primary_key => :zipcode, :foreign_key => :zcta5ce10
```

然后在 `Zipcode` 中，反向关联为：

[点击此处查看代码图片]

```
belongs_to :sales_figure, :primary_key => :zipcode, :foreign_key => :zcta5ce10
```

现在唯一要做的事情就是格式化数据。我们将再次使用 JBuilder。`app/views/map/map_data.json.jbuilder` 如下所示：

[点击此处查看代码图片]

```
json.type "FeatureCollection"
json.features @zipcodes do |zipcode|
  json.type "Feature"
  json.id Integer(zipcode["id"])
  json.properties do
    json.zipcode zipcode["zipcode"]
    json.county zipcode["jurisdiction"]
    json.total_sales Integer(zipcode["total_sales"])
    json.median_value Integer(zipcode["median_value"])
  end
  json.geometry JSON.parse(zipcode["geometry"])
end
```



 在这个响应中，我们在 GeoJSON 的 `properties` 部分返回了更多的数据。这为前端提供了更多可以显示的信息，也提供了更多用于确定每个邮政编码如何渲染的信息。我们可以在 JSON 中定义显示颜色，但我们很快会在 JavaScript 中处理。另一件事是解析我们从数据库中提取的 GeoJSON 几何数据。尽管我们编写查询时让它返回 JSON，但它从数据库中出来时是字符串形式，我们需要将其强制转换回 JSON。类型强制转换是 ActiveRecord 在你使用模型执行查询时在幕后为你处理的神奇功能之一。由于我们没有使用这个功能，我们需要自己执行强制转换。你也可以看到我们将 `id` 强制转换为 `Integer` 的地方。

太好了！现在你应该已经准备好了所有部分，可以看到马里兰州的邮政编码了。一旦它们加载完成，它们应该是灰色的，看起来像[图 10.8](#figure-10-8)。

![](img/1e4cbfbd882e2fabc1446128283888f8_155_0.png)

> **代码检查点**
> 要查看此阶段的代码，请访问 https://github.com/DataVadmVizToolkit/residential_sales/tree/ch10.1。

### 等值区域图

等值区域图（choropleth map）是一种专题地图，其中区域根据地图上所显示统计变量的测量值进行着色或填充图案，例如人口密度或人均收入。它们可以在简单的地图中传达大量信息，并且在视觉上也具有吸引力。

将我们的灰色邮政编码转换为彩色等值区域图需要更新 `makeMap()` 函数。我们将分两步完成。首先，让我们添加一些颜色。以下是 `makeMap()` 的样子：

[点击此处查看代码图像](https://...)

```
function makeMap() {
  // initialize the map on the "map" div with a given center and zoom
  L.mapbox.accessToken = $('body').data('mapboxToken');
  var map = L.mapbox.map('map', 'mapbox.streets')
  .setView([39.045753, -76.641273], 9);
```

```
var featureLayer = L.mapbox.featureLayer()
  .loadURL('/map/map_data.json')
  .addTo(map);

var getStyle = function(feature) {
  return {
    weight: 2,
    opacity: 0.1,
    color: 'black',
    fillOpacity: 0.7,
    fillColor: getColor(feature.properties.median_value)
  };
}
var getColor = function(value) {
  return value > 750000 ? "#8c2d04" :
    value > 500000 ? "#cc4c02" :
    value > 400000 ? "#ec7014" :
    value > 300000 ? "#fe9929" :
    value > 200000 ? "#fec44f" :
    value > 100000 ? "#fee391" :
    value > 50000 ? "#fff7bc" :
    "#ffffe5";
};

// featureLayer.getBounds() returns the corners of the furthest-out
// markers. map.fitBounds() makes sure the map contains these.
featureLayer.on('ready', function(e) {
  featureLayer.eachLayer(function(layer) {
    var medianValue = layer.feature.properties.median_value;
    layer.setStyle(getStyle(layer.feature));
  });
  map.fitBounds(featureLayer.getBounds());
});
}
```

现在这些代码应该看起来很熟悉了。`getStyle` 和 `getColor` 函数是新的。我们从 GeoJSON 属性中获取中位数值，并用它来设置颜色。颜色越深，中位数值越高。等值区域图正在成形！你应该会看到类似于[图 10.9](http://example.com) 的地图。

![](img/1e4cbfbd882e2fabc1446128283888f8_157_0.png)

**图 10.9 马里兰州邮政编码等值区域图**

这些颜色很漂亮，我承认我可以整天看着它们。不过，我们还可以让它更有趣。让我们添加一些交互性，当你将鼠标悬停在每个邮政编码上时显示弹出框。我们还将添加点击邮政编码以缩放并更详细查看该邮政编码的功能。我们还应该添加一个图例。

我改编了 Mapbox 的等值区域图示例（[https://www.mapbox.com/mapbox.js/example/v1.0.0/choropleth](https://www.mapbox.com/mapbox.js/example/v1.0.0/choropleth)）。

**点击此处查看代码图像**

```
function makeMap() {
  // initialize the map on the "map" div with a given center and zoom
  L.mapbox.accessToken = $('body').data('mapboxToken');
  var map = L.mapbox.map('map', 'mapbox.streets')
  .setView([39.045753, -76.641273], 9);

  var featureLayer = L.mapbox.featureLayer()
  .loadURL('/map/map_data.json')
  .addTo(map);

  var popup = new L.Popup({ autoPan: false });
  var closeTooltip;
  var zoomToFeature = function(e) {
    map.fitBounds(e.target.getBounds());
  }
  var mousemove = function(e) {
    var layer = e.target;

    popup.setLatLng(e.latlng);
    popup.setContent('<div class="marker-title">Zipcode: ' + layer.feature.properties.zipcode
```

```
+ <div>'
+ 'Median value: $' + layer.feature.properties.median_value);

if (!popup_map) popup.openOn(map);
window.clearTimeout(closeTooltip);

// highlight feature
layer.setStyle({
  weight: 3,
  opacity: 0.3,
  fillOpacity: 0.9
});

if (!L.Browser.ie && !L.Browser.opera) {
  layer.bringToFront();
}

var mouseout = function(e) {
  var layer = e.target;
  layer.setStyle(getStyle(layer.feature));
  closeTooltip = window.setTimeout(function() {
    map.closePopup();
  }, 100);
}

var getStyle = function(feature) {
  return {
    weight: 2,
    opacity: 0.1,
    color: 'black',
    fillOpacity: 0.7,
    fillColor: getColor(feature.properties.median_value)
  };
};

var getColor = function(value) {
  return value > 750000 ? "#8c2d04" :
         value > 500000 ? "#cc4c02" :
         value > 400000 ? "#ec7014" :
         value > 300000 ? "#fe9929" :
         value > 200000 ? "#fec44f" :
         value > 100000 ? "#fee391" :
         value > 50000  ? "#fff7bc" :
         "#ffffe5";
};

function getLegendHTML() {
  var grades = [0, 50000, 100000, 200000, 300000, 400000, 500000, 750000],
      labels = [],
      from, to;

  for (var i = 0; i < grades.length; i++) {
    from = grades[i];
    to = grades[i + 1];
  }

  labels.push(
    '<li><span class="swatch" style="background:' + getColor(from + 1) + '"></span>' + 
    '$' + from + (to ? ' &ndash;' + to + ')') + '</li>';
  )

  return '<span>Median Value</span><ul>' + labels.join('') + '</ul>';
}

// featureLayer.getBounds() returns the corners of the furthest-out
// markers. map.fitBounds() makes sure the map contains these.
```

```
featureLayer.eachLayer(function(layer) {
	var medianValue = layer.feature.properties.median_value;
	layer.on({
		mousemove: mousemove,
		mouseout: mouseout,
		click: zoomToFeature
	});
	layer.setStyle(getStyle(layer.feature));
});

map.legendControl.addLegend(getLegendHTML());
map.fitBounds(featureLayer.getBounds());
});
```

我们还需要添加一些 CSS 来让图例和弹出框看起来正确。将其添加到 `map.scss`：

[点击此处查看代码图像](http://example.com)

```
.map-legend ul {
	list-style: none;
	padding-left: 0;
}

.map-legend .swatch {
	width: 20px;
	height: 20px;
	float: left;
	margin-right: 10px;
}

.leaflet-popup-close-button {
	display: none;
}

.leaflet-popup-content-wrapper {
	pointer-events: none;
}
```

现在当你刷新页面时，你应该会看到一个美观且交互式的等值区域图（[图 10.10](http://example.com)）！

![](img/1e4cbfbd882e2fabc1446128283888f8_159_0.png)

## **图 10.10 完整的马里兰州邮政编码等值区域图**

### 代码检查点

要查看此阶段的代码，请访问 https://github.com/DataVizToolkit/residential_sales/tree/ch10.2。

### 小结

在本章中，我们回顾了如何为 PostGIS 配置应用程序和数据库，并了解了 Leaflet JavaScript 地图库。我们更新了本书中一直在使用的三个应用程序，以绘制相关地图。我们在地图上放置了标记，显示 1836 年报告温度的五个气象站的位置。我们突出显示了加利福尼亚机场的位置，并了解了标记聚类来处理高浓度的标记。最后，我们绘制了马里兰州邮政编码的边界，并将该地图转换为等值区域图，以显示每个邮政编码中房屋销售的中位值。

# # 第 11 章 查询地理空间数据

你可以在数据库中存储纬度和经度，并在没有 PostGIS 的情况下制作地图。然而，除非数据库理解空间概念，否则我们无法向数据提出空间问题。这就是 PostGIS 及其提供的空间 SQL 函数发挥作用的地方。

在本章中，我们将探讨你需要向数据提出的两个最常见的空间问题："这个区域内有什么？"和"这个点附近有什么？"在回答第一个问题之前，我们需要讨论如何定义该区域。为此，我们使用一种称为边界框的东西。

## 在边界框内查找项目

假设你是一名物流协调员，负责管理你公司所有资产的位置。你想知道你的东西在哪里，对吧？哪些设备安全地存放在堆场里，哪些设备驻扎在各个工作现场？

我们可以通过定义每个位置并为其分配一个多边形或多重多边形来表示其边界来轻松回答这些问题。然后我们可以使用该几何图形作为边界框，并找到所有落在其中的记录。

### 什么是边界框？

我们在上一章"使用 Leaflet 和 Rails 制作地图"中首次接触到边界框。作为复习，边界框（bounding box），也称为 bbox 或包络线（envelope），是一个矩形，每个角落都定义为一个坐标。边界框包围着一个地理要素。因此，该要素被这个假想的框所包围。

边界框是 GIS 中的基本概念之一。记得在[第 10 章](#)中，我们发出了这个语句：

```
map.fitBounds(featureLayer.getBounds())
```

它向地图请求地图中所有要素的边界框，然后将地图的缩放级别设置为该边界框。

### 编写边界框查询

正如你在前面章节中所看到的，我们有几种方法可以构造一个为我们计算边界框的查询。我们可以直接使用 PostGIS，也可以让 ActiveRecord PostGIS 适配器来为我们完成。

### 使用 SQL 和 PostGIS 编写边界框查询

我使用 PostGIS 的首选方式是直接通过 SQL。这可能是因为我首先在 RGeo gem 和 ActiveRecord PostGIS 适配器完全成熟之前就学习了 PostGIS 空间 SQL 函数。ActiveRecord 适配器建立在 RGeo gem 之上，它们都发展了很多，现在相当不错了。

然而，并非所有 PostGIS 函数都有到 ActiveRecord PostGIS 适配器的直接映射。文档甚至告诉我们，"如果你想执行空间查询，比如说，查找给定区域内的所有点。对于这些查询，你需要使用 PostGIS 提供的标准空间 SQL 函数。"所以你可以自己决定你想在这条线上走多远的距离。我将会介绍

本章中使用PostGIS直接或在ActiveRecord中使用的两种选项。

下面是一个查询，它显示一个邮政编码及其边界框的格式化为众所周知文本（WKT）形式。实际的信封是一个几何对象，人类无法直接阅读。

[点击此处查看代码图片](link)

```sql
SELECT zcta5ce10,
ST_AsText(ST_Envelope(geom)) AS bbox_wkt
FROM zipcodes
LIMIT 1;
```

| zcta5ce10 | bbox_wkt |
| :--- | :--- |
| 21529 | POLYGON((-78.789527 39.67800499999998,-78.789527 39.72301699999998,-78.742523 39.72301699999998,-78.742523 39.67800499999998,-78.789527 39.67800499999998)) |

你可能已经注意到，我说过边界框有四个角，每个角都有一个坐标，但那个信封里却有五个点。第五个点与第一个点相同，这闭合了边界框，使其成为一个多边形（POLYGON）。

### 使用ActiveRecord编写边界框查询

我们也可以让ActiveRecord和RGeo为我们计算信封。我们可以在`rails console`中运行这个来看看效果：

[点击此处查看代码图片](link)

```ruby
>> zipcode = Zipcode.first; nil
Zipcode Load (0.8ms) SELECT "zipcodes".* FROM "zipcodes" ORDER BY "zipcodes"."gid" ASC
LIMIT 1
=> nil
>> zipcode.geom.envelope
=> #<RGeo::Geos::CAPIPolygonImpl:0x3fd4ff8c5adc "POLYGON ((-78.789527 39.678004999999982,
-78.74252300000002 39.678004999999982, -78.74252300000002 39.723016999999982, -78.789527
39.723016999999982, -78.789527 39.678004999999982))">
```

这两种计算信封的方法都相当简单直接。在需要创建边界框时，你可以选择最适合你的任何一种方式。有选择总是好的！

## 在边界框内查找项目

既然我们有了一个边界框，我们就可以在其中查找邮政编码。但我们需要明确我们所说的“在其中”具体指什么。一个点或一个多边形可以完全包含在边界框内，或者仅仅是与之重叠（相交）。

第一个查询将返回任何完全包含在边界框内的记录。你可以看到它返回了一个单独的邮政编码，这是好事，因为我们正是使用了这个邮政编码的边界框。

[点击此处查看代码图片](link)

```sql
-- @ 是包含于
SELECT zcta5ce10
FROM zipcodes
WHERE geom @
ST_Envelope('POLYGON ((
-78.789527 39.678004999999982,
-78.74252300000002 39.723016999999982,
-78.789527 39.723016999999982,
-78.789527 39.678004999999982))'::geometry);

zcta5ce10
-----------
21529
(1 row)
```

我们运行此查询的另一种方式是请求任何具有与边界框相交或重叠的几何图形的记录。只要另一个几何图形有一个点落在边界框内，它就被认为是相交的。

[点击此处查看代码图片](#)

```sql
-- && 是相交
SELECT zcta5ce10
FROM zipcodes
WHERE geom &&
ST_Envelope('POLYGON ((
-78.789527 39.678004999999982,
-78.74252300000002 39.678004999999982,
-78.74252300000002 39.723016999999982,
-78.789527 39.723016999999982,
-78.789527 39.678004999999982))'::geometry);

zcta5ce10
-----------
21529
21502
21524
(3 rows)
```

这里你可以看到还有另外两个邮政编码与源邮政编码的边界框重叠。请注意，我们并不是在比较每个邮政编码的边界框与源边界框。我们是在查看每个邮政编码的几何图形。

我们可以在Rails中运行相同的查询。RGeo没有提供辅助方法，因此我们需要将WHERE子句的空间SQL放入ActiveRecord查找方法中。

首先，我们将在`rails console`中使用`&&`运算符运行“包含”查询：

[点击此处查看代码图片](#)

```ruby
>> zipcode = Zipcode.first; nil
Zipcode Load (0.8ms) SELECT "zipcodes".* FROM "zipcodes" ORDER BY "zipcodes"."gid" ASC LIMIT 1
=> nil
>> zipcodes = Zipcode.where("geom && ?", zipcode.geom.envelope); nil
=> nil
>> zipcodes.map(&:zcta5ce10)
Zipcode Load (10.8ms) SELECT "zipcodes".* FROM "zipcodes" WHERE (geom && '0020000003000010e60000000100000005c053b2879c4113c74043d6c8de2ac309c053af857f3061c94043d6c')
=> ["21529", "21502", "21524"]
```

你在查询中看到的问号（?）是ActiveRecord用来将值替换到查询中的。你可以将变量直接放入查询中，但使用问号占位符提供了额外的安全性，可以避免SQL注入，因为ActiveRecord会对替换到查询中的值进行净化处理。

接下来，我们将在`rails console`中使用`@`运算符运行“包含于”查询：

[点击此处查看代码图片](#)

```ruby
>> zipcodes = Zipcode.where("geom @ ?", zipcode.geom.envelope); nil
=> nil
>> zipcodes.map(&:zcta5ce10)
Zipcode Load (10.2ms)  SELECT "zipcodes".* FROM "zipcodes" WHERE (geom @ '0020000003000010e60000000100000005c053b2879c4113c74043d6c8de2ac309c053af857f3061c94043d6c')
=> ["21529"]
```

查询中的信封没有以WKT格式显示，而是以几何对象显示。WKT表示是为了让我们能够看到几何对象的属性。

## 查找点附近的项目

现在，我们要从邮政编码转换到机场和航班出发应用。假设你需要构建一个航班搜索页面。典型的输入是出发日期、返程日期、出发机场和目的地机场。这在旅行术语中被称为“the cannonball”。

你在出发地输入“San Francisco”（旧金山），在目的地输入“New York City”（纽约市）。但这些都不是机场。我们需要知道“San Francisco”指的是SFO。此外，“New York City”可能指代多种含义。纽约市地区有三个机场，而且纽约市地区还有一个总的代码。

我们的应用对此一无所知。我们需要教它。

### 编写查询

步骤1（针对我们的airports表）是确保我们已经填充了`lonlat`值。我们在[第9章“在Rails中处理地理空间数据”](https://google.com)中添加了一个迁移。如果你还没有运行该迁移，请务必在继续之前运行它。或者，你可以在你最喜欢的SQL编辑器中运行此查询，如果你在加载数据之前已经运行了所有迁移，可能就需要这样做：

[点击此处查看代码图片](https://google.com)

```sql
UPDATE airports
SET lonlat = ST_GeomFromText('POINT(' || long || ' ' || lat || ')',4326)
WHERE lonlat IS NULL;
```

所有数据就绪后，我们可以向数据库提出一个问题：*列出离旧金山最近的三个机场。*

我们将搜索半径限制在200英里以内，这样在人口稀疏的地区，我们就不会推荐一个太远的机场。请注意，这个距离是直线距离，不是驾车距离。

[点击此处查看代码图片](https://google.com)

```sql
SELECT ST_Distance(
  lonlat,
  ST_GeomFromText('POINT(-122.3748433 37.61900194)',4326)
) AS distance_meters, id, iata, airport, city, state, country
FROM airports
WHERE ST_DWithin(
  -- 几何1
  lonlat,
  -- 几何2
  ST_GeomFromText('POINT(-122.3748433 37.61900194)',4326),
  -- 距离，单位为米（200英里）
  200 * 1609.34
)
ORDER BY 1
LIMIT 3;
```

| distance_meters | id | iata | airport | city | state | country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 5.22691384 | 2935 | SFO | San Francisco International | San Francisco | CA | USA |
| 16144.85676752 | 1689 | HAF | Half Moon Bay | Half Moon Bay | CA | USA |
| 16248.23050337 | 3007 | SQL | San Carlos | San Carlos | CA | USA |

该查询使用`ST_Distance`函数计算每个记录的`lonlat`到旧金山某个点的距离。我们还按照这个计算字段排序，它是查询中的第一个字段。我们通过在WHERE子句中使用`ST_DWithin`函数将搜索半径限制在200英里内。同样，对于该函数，我们将每个记录的`lonlat`值与旧金山的那个点进行比较。这两个函数的距离单位都是米，而1英里等于1609.34米。当然，你也可以直接写321868，而不是做这个计算。

### 使用ActiveRecord

查找点附近的项目是我们需要回退到使用标准空间SQL函数的另一个领域。我们可以通过将WHERE子句中的SQL作为作用域（scope）包含在Airport模型中，使其更“Rails风格”。

[点击此处查看代码图片]

```ruby
scope :close_to, -> (lon, lat, distance_in_meters = 200 * 1609.34) {
  select(sanitize_sql_array([%{
    ST_Distance(
      lonlat,
      ST_GeomFromText('POINT(?)',4326)
    ) AS distance_meters,
    *
  }, lon, lat])).
  where( [%{
    ST_DWithin(
      lonlat,
      ST_GeographyFromText('SRID=4326;POINT(?)'),
      ?
    )
  }, lon, lat, distance_in_meters]).
  order("1")
}
```

该作用域中的语法可能看起来有点奇怪。我们使用`%{}`来引用查询的文本。你也可以使用heredoc代替引号字面量。引号字面量更紧凑，在作用域中更合适。我们还在这个查询中使用了字段顺序进行排序。将字符串"1"传递给ActiveRecord的`order`，使我们能够像在原始SQL示例中那样使用字段顺序排序。

在模型中有了这个作用域后，我们就可以在`rails console`中这样运行查询：

[点击此处查看代码图片]

```ruby
>> sfo = Airport.find_by(:iata => "SFO"); nil
Airport Load (3.6ms) SELECT "airports".* FROM "airports" WHERE "airports"."iata" = $1 ORDER BY "airports"."id" ASC LIMIT 1
[["iata", "SFO"]]
=> nil
>> airports = Airport.close_to(sfo.long, sfo.lat).limit(3)
Airport Load (9.7ms) SELECT
ST_Distance(
  lonlat,
  ST_GeomFromText('POINT(-122.374889 37.618972)',4326)
) AS distance_meters,
*
FROM "airports" WHERE (
```



### 代码检查点

要查看此阶段的代码，请访问 [https://github.com/DataVizToolkit/departures/tree/ch11.1](https://github.com/DataVizToolkit/departures/tree/ch11.1)。

## 计算距离

我在[第9章](#)“在Rails中处理地理空间数据”中首次讨论了距离计算。本章早些时候，我在查询中使用了 `ST_Distance` 来查找最近的机场。它是我最常使用的PostGIS函数。

请记住，每个投影都会带来某种程度的失真。你是将地球或其某个部分投影到一个平面上。因此，距离可能会因为投影的失真而失真。如果使用局部投影，这种失真可能不那么明显。

精确的距离可能重要，也可能不重要。`ST_Distance` 的值可能已经足够好。你随时可以运行一个比较，用你的数据样本对比 `ST_Distance` 和 `ST_Distance_Spherical`。

以下是对距离方法的比较（改编自PostGIS文档中的示例 [http://postgis.net/docs/ST_Distance_Spheroid.html](http://postgis.net/docs/ST_Distance_Spheroid.html)），你可以运行以下查询来计算每个机场到旧金山的距离：

```sql
SELECT
  iata AS origin,
  'SFO' AS destination,
  ST_DistanceSpheroid(
    lonlat::geometry,
    ST_GeomFromText('POINT(-122.3748433 37.61900194)',4326),
    'SPHEROID["WGS 84",6378137,298.257223563]'
  )::numeric AS dist_meters_spheroid,
  ST_DistanceSphere(
    lonlat::geometry,
    ST_GeomFromText('POINT(-122.3748433 37.61900194)',4326)
  )::numeric AS dist_meters_sphere,
  ST_Distance(
    lonlat,
    ST_GeomFromText('POINT(-122.3748433 37.61900194)',4326)
  )::numeric AS dist_meters
FROM airports
ORDER BY 3, 4, 5;
```

| origin | destination | dist_meters_spheroid | dist_meters_sphere | dist_meters |
|--------|-------------|----------------------|--------------------|-------------|
| SFO | SFO | 0 | 0 | 0 |
| HAF | SFO | 16144.8567675205 | 16142.42401246 | 16144.85676752 |
| SQL | SFO | 16248.2305033691 | 16246.67141856 | 16248.23050337 |
| OAK | SFO | 17714.1248877347 | 17702.88462401 | 17714.12488773 |
| HWD | SFO | 22723.9299351756 | 22673.89418423 | 22723.92993518 |
| ... | | | | |
| X67 | SFO | 5997749.13498262 | 5990953.06645244 | 5997749.13498262 |
| SPN | SFO | 9181695.29244502 | 9169310.18933521 | 9181695.29244502 |
| YAP | SFO | 10199502.8283456 | 10188195.2826943 | 10199502.8283456 |
| ROR | SFO | 10653566.2887779 | 10642652.2232187 | 10653566.2887779 |
| ROP | SFO | 12691125.3698576 | 12674444.9697885 | 12691125.3698576 |

## 总结

本章包含大量查询和ActiveRecord的内容。我回顾了处理地理空间数据时最常需要回答的两个问题：“这个区域存在什么？”以及“这个点附近存在什么？”。在深入探讨第一个问题之前，我们首先需要了解边界框。

这些概念还能有更多应用。你可以为地图添加功能，以捕获地图上点击（或触摸）的坐标位置。根据该坐标，你可以搜索附近的兴趣点。你还可以向地图添加绘图工具，以绘制边界框，甚至创建新的几何图形。

天空才是极限，你现在拥有了去创建自己的精彩地理空间应用所需的基础知识。

## 后记

这本书包含了我所知道的大部分数据处理方法。我在前言中告诉过你，我喜欢数据。我喜欢处理它——清理数据，然后让它讲述一个故事。我希望这种热情透过我的文字传递出来，也希望能对你有所帮助。

这可能是书的结尾，但故事并未结束。运用你所学到的知识，去让你自己的数据“舞动”起来吧。

## 附录 A. Ruby 和 Rails 环境设置

本附录简要概述了为运行 Rails 和创建你的第一个 Rails 应用而设置环境所需的各项细节。你可以随意跳过部分内容。

### 安装 Ruby

我喜欢使用 RVM 来管理我的 Ruby 版本。我确实很喜欢基于项目的配置和设置。有些语言非常适配这种方式，而有些则更依赖于系统级的配置。

RVM gemsets 是创建我喜欢的那种隔离环境的完美方式。Rails 并不严格需要那种隔离。`Gemfile.lock` 定义了 gem 依赖关系（包括版本），这样即使你安装了同一个 gem 的多个版本，它也会选择正确的那个。

尽管如此，有时我还是会搞乱 gem 版本。能够直接删除 gemset 并为该应用重新安装一套干净的 gem 是件很棒的事。

一旦你安装了 RVM 并至少有一个 Ruby 版本，你就可以开始设置项目了。我采取的步骤通常如下：

```bash
echo 2.2.3 > .ruby-version
gem install bundler --no-rdoc --no-ri
rvm gemset create APPNAME
rvm gemset use APPNAME
gem install rails --no-rdoc --no-ri
```

我有一个目录用于存放所有项目，并且喜欢将 `.ruby-version` 文件放在该目录中，这样每当我切换到该目录时，我就会自动切换到已安装的最新 Ruby 版本。你也可以运行 `rvm use 2.2.3` 来手动切换版本。

### 创建应用

确保你仍在正确的 gemset 中。你可以运行 `rvm gemset list` 来验证。你已经安装了 Rails gem，所以可以准备创建应用了。我通常使用以下步骤创建一个新的 Rails 应用：

```bash
rails new APPNAME --skip-bundle -d postgresql
echo 2.2.3 > APPNAME/.ruby-version
echo APPNAME > APPNAME/.ruby-gemset
cd APPNAME
git init
git add . && git commit -am'Initial commit'
```

一个新的 Rails 应用会创建在以项目名称命名的子目录中。`.ruby-*` 文件告诉 RVM 为该项目设置你想要的 Ruby 版本和 gemset。我喜欢在开始进行配置更改之前做一次初始提交。`--skip-bundle` 开关告诉 Rails 应用生成器暂时不要安装任何 gem。通常，Rails 生成器在完成创建应用后会运行 `bundle install`。我们将在下一节中更详细地讨论这一点。

默认的开发数据库是 SQLite，因此我们必须告诉 Rails 我们想使用 Postgres。如果你有一些总是希望 Rails new 生成器使用的选项（比如这些），你可以将它们放在用户目录（`~/.railsrc`）中的一个配置文件里。

以下是我的 `.railsrc` 文件：

```
--skip-bundle
-d postgresql
```

### 更多 Gems

我现在不想安装 gem 的原因是，我还有更多想用的，也有一些不想用的。

我们需要修改的文件是位于应用根目录下的 `Gemfile`。以下是我通常进行的修改：

- 添加 Ruby 版本。Heroku 需要它。RVM 可以使用它。它也为其他开发者记录了预期。
- 有很多注释，你其实并不需要它们。
- 允许 Rails gem 进行小版本升级。通过在版本号前添加 `~>` 来实现。
- 注释掉 `coffee-rails`。我不喜欢 CoffeeScript。
- 添加这些 gem：
  - `rails_12factor`（组：生产环境）——如果你不使用 Heroku，可以省略此项
  - `dotenv-rails`（组：开发环境，测试环境）
  - `puma`
  - `newrelic_rpm`
  - `lograge`

经过这些调整，Gemfile 现在足以安装一些 gem 了。通过运行 `bundle install` 来执行此操作。这将创建（或更新）一个 `Gemfile.lock` 文件。这两个文件都应该被纳入你的源代码版本库中。

### 配置文件

现在是时候为应用设置一些依赖项了。我们有几项需要配置，比如数据库凭证，还有一些服务需要设置。

### Puma

Puma 是一个多线程 Web 服务器，非常出色。[清单 A.1](#) 展示了 Heroku 上典型的 `puma` 配置文件。如果你使用的是 Rails 5，Puma gem 已经包含在内。

**清单 A.1** config.puma.rb

```ruby
workers Integer(ENV['WEB_CONCURRENCY'] || 2)
threads_count = Integer(ENV['MAX_THREADS'] || 5)
threads threads_count, threads_count

preload_app!

rackup DefaultRackup
port ENV['PORT'] || 3000
environment ENV['RACK_ENV'] || 'development'
```



```ruby
ActiveRecord::Base.establish_connection
end
```

### New Relic

如果我们进行部署，我们将设置此配置。Heroku 提供 New Relic 作为附加组件，并且有一个免费级别。您也可以在开发模式下在 localhost 上使用 New Relic，这会很有用。在使用应用时访问 http://localhost:3000/newrelic 以查看仪表板。

### Log Rage

这完全是可选的，但一旦我开始使用它，我就没有停止过。您可以定义应用日志的格式。配置是针对每个环境单独进行的。我使用的配置如下，它放在 `config/environments/production.rb` 中。您也可以将其放在开发配置文件中。

[点击此处查看代码图片](url)

```ruby
# LogRage
config.lograge.enabled = true
config.lograge.custom_options = lambda do |event|
params = event.payload[:params].reject do |k|
['controller', 'action', 'format'].include? k
end
{
:params => params,
:time => event.time.xmlschema
}
end
```

### Dot Env

环境变量是告知应用凭据的首选方式。`dotenv-rails` gem 可以让您在开发过程中更容易地本地设置这些变量。我还发现这是记录应用依赖哪些环境变量的好方法。只需确保在 `.gitignore` 中包含 `.env` 即可。以下是一个包含一些数据库凭据的示例 `.env` 文件：

```
POSTGRES_HOST=localhost
POSTGRES_USER=developer
POSTGRES_PASSWORD=password
```

### Database

我喜欢从样板文件（database.yml, routes.rb）中删除注释。我还喜欢尽可能设置自己使用环境变量。这使您可以非常轻松地将应用程序放入 Docker 容器中。这就是 dot-env gems 发挥作用的地方。清单 A.2 展示了我清理后的 config/database.yml 文件。

#### 清单 A.2 数据库配置文件

[点击此处查看代码图片](url)

```yaml
default: &default
adapter: postgresql
encoding: unicode
pool: <%= ENV["DB_POOL"] || ENV['MAX_THREADS'] || 5 %>
host: <%= ENV["POSTGRES_HOST"] || "localhost" %>
username: <%= ENV["POSTGRES_USER"] || "developer" %>
password: <%= ENV["POSTGRES_PASSWORD"] || "password" %>

development:
  <<: *default
  database: maryland_residential_sales_development

# Warning: The database defined as "test" will be erased and
# re-generated from your development database when you run "rake".
# Do not set this db to the same as development or production.
test:
  <<: *default
  database: maryland_residential_sales_test

production:
  <<: *default
  database: maryland_residential_sales_production
```

### README

与 RDoc 相比，我更喜欢用 Markdown 来格式化文档，所以我将 README.rdoc 更改为 README.md (git mv README.rdoc README.md)。

删除样板内容，并放入与项目相关的信息。您应该包含以下内容：

- 项目名称
- 您正在使用的东西（记录 PostGIS 会是件好事）
- 运行项目的步骤
- 托管信息和托管项目的步骤
- 任何其他人需要知道的信息

### 完成设置

现在您已经拥有所需的所有构建块，是时候确保您已安装所有 gem 并且数据库准备就绪了。

```bash
bundle install
bundle exec rake db:create db:migrate
git add .
git commit -am 'Initial setup complete'
```

# 附录 B. Postgres 简要概述

这是关于为运行 Postgres 设置环境所需所有小事项的简要概述。

## 安装 Postgres

如果您以前从未使用过 Postgres 数据库，那么您的笔记本电脑或服务器上很可能没有安装 Postgres。如果您使用的是 OS X，您拥有 Postgres 客户端库，但没有数据库服务器本身。

### 从源代码安装

您可以下载 Postgres 的源代码，编译它并安装它。这为您提供了最大的控制权。访问 https://www.postgresql.org/ftp/source/ 下载源代码。安装说明可以在 https://www.postgresql.org/docs/current/static/install-procedure.html 找到。

### 包管理器

如果您使用的是 Linux 发行版，您可以访问 `apt` 或 `yum` 仓库中的 Postgres 和 PostGIS 包。

在 OS X 上，Homebrew 通常是我安装东西的首选工具。您可以使用 Homebrew 安装 Postgres（和 PostGIS）。这是我长期以来在 OS X 上安装 Postgres 和 PostGIS 的方式，但现在不再是我的首选方法了。

### Postgres.app

Heroku 的优秀人士制作了一个 OS X 应用程序，它运行 Postgres 服务器，包含 PostGIS，并且拥有在 OS X 上运行 Postgres 所需的所有环境内容（如头文件）。这就是我在开发机上使用的东西。

## SQL 工具

一旦有了数据库，您可能想在应用程序范围之外与之交互。您有几种选择如何做到这一点。

### 命令行

我喜欢命令行，在服务器上这可能是您唯一的选择。Postgres 命令行客户端是 `psql`。以下是一个 `psql` 命令示例：

[点击此处查看代码图片](Click here to view code image)

```bash
psql -U developer -d someapp_development -h localhost -p 5432 -W
```

您的 shell 用户名也将是 `psql` 的默认用户，因此除非您使用不同的数据库用户，否则无需指定用户名 (`-U`)。告诉 `psql` 您要连接哪个数据库使用 `-d` 开关。如果您连接到 localhost 上的数据库，则无需指定主机 (`-h`)，但养成包含它的习惯并无坏处。Postgres 的默认端口 (`-p`) 是 `5432`，因此除非您尝试访问不同的端口，否则无需指定它。`-W` 开关与 `--password` 相同。两者都告诉 `psql` 询问密码。

### GUI 工具

我喜欢两个不同的 GUI 应用程序来与 Postgres 数据库交互。它们都可以连接到您的本地数据库以及云中的数据库。

#### pgAdmin3

pgAdmin 是一个用于 Postgres 的开源工具。您可以在 OS X、Linux 和 Windows 上运行 pgAdmin。键位绑定不一定与您在给定操作系统上习惯的键位匹配，请注意这一点。

#### Navicat

Navicat 提供了几种不同的数据库客户端和应用程序的不同版本供选择。我非常喜欢 Navicat Essentials for PostgreSQL，以至于我购买了许可证。

## 批量导入数据

我在[第 1 章“D3 和 Rails”](Chapter 1, “D3 and Rails,”)中提到了导入数据，并编写了一个 rake 任务来逐条记录地执行此操作。有时这是不切实际的。例如，它会生成一个巨大的日志文件，并且处理大型数据文件需要很长时间。导入数据还有两种其他选择：COPY SQL 语句和 `\copy psql` 命令。两者都要求数据与表完全对齐，因此像 `created_at` 和 `updated_at` 这样的额外字段必须从表中删除，然后在数据加载后添加回来。在导入数据时，删除表上的所有索引并在数据导入后重新添加它们也可能是有帮助的。

### COPY SQL 语句

您可以使用此方法指定列名称，因此不必转换数据文件和/或表。这里需要注意的是，您无法使用此方法更正或转换任何数据。如果存在任何格式问题，这些必须与导入分开处理。但是，该文件必须位于与数据库相同的服务器上，因此此选项通常在生产环境中不实用。

尽管如此，它是一个方便的命令，特别是如果您正在开发原型或只是想查看一些数据。以下是一个假设的 SQL 语句，用于复制位于 `/usr/local/states.csv` 的带有标题的 CSV 文件。

[点击此处查看代码图片](Click here to view code image)

```sql
COPY states FROM '/usr/local/states.csv' DELIMITER ',' CSV HEADER;
```

## \copy PSQL 命令

当您无法将文件放入数据库服务器但仍需要导入大文件时，您需要使用 `\copy` 实用程序。在下面的内容中，您可以看到相同的示例，但在这种情况下，文件位于本地文件系统上，并且您使用 `psql` 命令连接到远程数据库。

[点击此处查看代码图片](Click here to view code image)

```bash
PGPASSWORD=SEKRET psql -h 111.222.333.444 \
  -U developer \
  -d awesome_production \
  -c "\copy states FROM 'states.csv' WITH CSV HEADER;"
```



 # pg_restore

除了为单个表批量导入数据外，还有一个层级更高一些的选项。你可以从一个数据库导出（dump）数据并将其加载到另一个数据库中。这两个数据库必须是相同版本，否则你需要处理一些额外的复杂步骤。

下面是一个简单的 `pg_restore` 命令，它假设你已经使用 `pg_dump` 命令创建了数据库备份文件。这是一个将数据加载到 Heroku 数据库的 `pg_restore` 示例。

```
pg_restore --verbose --clean --no-acl --no-owner \
-h 222.333.444.555 -U developer -d app_production \
-p 34567 ./latest.dump
```

### 列表 B.1 从 Heroku 加载本地数据库的 Rake 任务

```ruby
namespace :db do
  namespace :heroku do
    desc "capture DB Backup"
    task :capture_backup => :environment do
      if Rails.env == 'development'
        Bundler.with_clean_env do
          config = Rails.configuration.database_configuration[Rails.env]
          system "heroku pg:backups capture"
        end
      end
    end

    desc "Pull DB Backup"
    task :download_backup => :capture_backup do
      if Rails.env == 'development'
        Bundler.with_clean_env do
          config = Rails.configuration.database_configuration[Rails.env]
          system "curl -o latest.dump 'heroku pg:backups public url'"
        end
      end
    end

    desc "Load the PROD database from Heroku to the local dev database"
    task :load => :download_backup do
      if Rails.env == 'development'
        Bundler.with_clean_env do
          config = Rails.configuration.database_configuration[Rails.env]
          system <<~CMD
            pg_restore --verbose --clean --no-acl --no-owner -h localhost \
            -U #{config["username"]} -d #{config["database"]} latest.dump
            rm -rf latest.dump
          CMD
        end
      end
    end
  end
end
```

## 查询计划

你可以使用 `EXPLAIN ANALYZE` 命令来查看 Postgres 查询优化器认为执行查询最有效的方式。不过，你的本地机器配置可能与生产数据库不同，因此请务必考虑到这一点。

这里是一个在第 1 章中使用的查询示例：

```
EXPLAIN ANALYZE
SELECT SUM(total_sales) AS sum_total_sales, jurisdictions
FROM maryland_residential_sales_figures
GROUP BY jurisdictions

QUERY PLAN
-----------------------------------------------------------------
-----------------------------------------------
HashAggregate (cost=16.07..16.30 rows=24 width=14) (actual time=1.070..1.086 rows=24 loops=1)
Group Key: jurisdictions
-> Seq Scan on maryland_residential_sales_figures
(cost=0.00..13.71 rows=471 width=14) (actual time=0.064..0.256 rows=471 loops=1)
Planning time: 0.190 ms
Execution time: 1.224 ms
(5 rows)
```

当你看到 `seq scan` 时，这意味着系统将按顺序扫描整个表以查找正确的数据。如果你在 `WHERE` 子句中使用了某些字段，并且看到了顺序扫描，那么这些字段将是创建索引的良好候选对象。

# 附录 C. SQL 连接 (Join) 概览

我也一样，很多东西都需要查资料。连接有很多种类型，而我并不经常使用其中的大多数。这个附录主要是为了方便我自己，但也许你也会发现它很有用。

## 连接示例数据库设置

在这一附录中，我将通过命令行创建一个小型的示例数据库。可以说，这完全脱离了 Rails 的框架。你可以使用 `psql` 命令直接在命令行操作，或者使用附录 B“Postgres 简要概述”中列出的 GUI 工具之一。

```
CREATE DATABASE join_examples;

\connect join_examples;
```

这两行代码将创建一个空数据库，然后连接（进入）该数据库。既然有了数据库，我们就可以在其中放入一些示例数据。

```
CREATE TABLE t1 (num int, name char(1));
INSERT INTO t1 VALUES (1, 'a'), (2, 'b'), (3, 'c');

CREATE TABLE t2 (num int, value char(3));
INSERT INTO t2 VALUES (1, 'xxx'), (3, 'yyy'), (5, 'zzz');
```

## 内连接 (Inner Join)

如果你没有指定 **INNER** 或 **OUTER**，这就是默认的连接方式。通过内连接，你可以获得两个表中满足连接条件的全部记录。

```
join_examples=# SELECT * FROM t1 INNER JOIN t2 USING (num);
 num | name | value
-----+------+-------
   1 | a    | xxx
   3 | c    | yyy
(2 rows)
```

该查询也可以写成：

```
SELECT * FROM t1 JOIN t2 on t1.num = t2.num;
```

## 左外连接 (Left Outer Join)

这也被称为“左连接 (left join)”。首先执行内连接，然后包含连接左侧表中所有未匹配的记录。在示例查询中，`t1` 是左侧的表。我将其视为主表，因为它是查询请求选择的目标表。被连接进来的表则是右侧的表。

```
join_examples=# SELECT * FROM t1 LEFT JOIN t2 ON t1.num = t2.num;
 num | name | num | value
-----+------+-----+-------
   1 | a    |   1 | xxx
   2 | b    |     |
   3 | c    |   3 | yyy
(3 rows)
```

## 右外连接 (Right Outer Join)

这是左连接的反面，也被称为“右连接 (right join)”。首先执行内连接，然后包含连接右侧表中所有未匹配的记录。

```
join_examples=# SELECT * FROM t1 RIGHT JOIN t2 ON t1.num = t2.num;
 num | name | num | value
-----+------+-----+-------
   1 | a    |   1 | xxx
   3 | c    |   3 | yyy
     |      |   5 | zzz
(3 rows)
```

内连接和左连接是你最常用的核心方式，但了解还有哪些可用选项也是很有好处的。

## 全外连接 (Full Outer Join)

这也被称为“外连接 (outer join)”。它会给你两个表中的所有记录。首先执行内连接，然后包含其余所有记录。未匹配记录的字段值为空 (null)。

```
join_examples=# SELECT * FROM t1 FULL JOIN t2 ON t1.num = t2.num;
 num | name | num | value
-----+------+-----+-------
   1 | a    |   1 | xxx
   2 | b    |     |
   3 | c    |   3 | yyy
     |      |   5 | zzz
(4 rows)
```

## 笛卡尔积连接 (Cross Join)

我不记得自己是否使用过这种连接。它会给你两个表中行所有可能的组合。记录的数量将是 t1 的记录数 * t2 的记录数。

```
join_examples=# SELECT * FROM t1 CROSS JOIN t2;
 num | name | num | value
-----+------+-----+-------
   1 | a    |   1 | xxx
   1 | a    |   3 | yyy
   1 | a    |   5 | zzz
   2 | b    |   1 | xxx
   2 | b    |   3 | yyy
   2 | b    |   5 | zzz
   3 | c    |   1 | xxx
   3 | c    |   3 | yyy
   3 | c    |   5 | zzz
(9 rows)
```

## 自连接 (Self Join)

这看起来可能很奇怪，但你可以将一张表与其自身连接。当你需要将表中的数据与其自身进行比较时，这非常有用。例如，你可以列出一个经理（他同时也是一名员工）的所有下属员工。你会从连接后的表版本中获取经理的名字。

```
join_examples=# SELECT * FROM t2 JOIN t2a USING (value);
value | num | num
------+-----+-----
xxx   | 1   | 1
yyy   | 3   | 3
zzz   | 5   | 5
(3 rows)
```

你可以看到，由于连接的作用，`num` 字段被引入了第二次。这还展示了表别名 (table alias) 的用法，我们可以给表名（通常是很长的表名）起一个别名。这通常是原名称的一个简短缩写版本，我们可以在整个查询中使用它来引用该表，而无需重复书写冗长的表名导致查询语句变得杂乱。



## 在 informit.com/register 注册您的产品

### 获取额外权益并在下次购买时享受 35% 的折扣

- 下载可用的产品更新。
- 在适用时获取奖金资料。
- 接收关于新版本和相关产品的专属优惠。（在设置账户时，只需勾选该选项即可接收我们的通知。）
- 获取下次购买可享受 35% 折扣的优惠券，有效期为 30 天。您的优惠码将出现在 InformIT 购物车中。（您也可以在账户页面的“管理代码”部分找到它。）

注册权益因产品而异。具体权益将在您账户页面的“已注册产品”下列出。

InformIT.com——值得信赖的技术学习资源

InformIT 是全球领先的教育公司 Pearson 旗下信息技术品牌的在线之家。在 InformIT.com，您可以：

- 购买我们的书籍、电子书、软件和视频培训。
- 利用我们的特别优惠和促销活动 (informit.com/promotions)。
- 订阅特别优惠和内容时事通讯 (informit.com/newsletters)。
- 阅读信息技术专家的免费文章和博客。
- 访问数以千计的免费章节和视频课程。

与 InformIT 建立联系——访问 informit.com/community

了解 InformIT 的社区活动和计划。

Addison-Wesley · Cisco Press · IBM Press · Microsoft Press · Pearson IT Certification · Prentice Hall · Que · Sams · VMware Press

# 索引

## 符号

|| (双竖线)，用于字符串拼接，118
? (问号)，用于 ActiveRecord 查询，187

### A

#### ActiveRecord
- 柱状图控制器操作，25
- 基准测试与对比，63–64
- 回调，148
- 创建新模式 (schema)，131–132
- 查找某点附近的项目，189–190
- 基准测试助手函数，62
- 导入数据，12
- 局限性，74–75
- 加载承运商 (carrier) 数据，97
- 数据库维护，4
- PostGIS 与其的关系，146–147
- 拉取和分组数据，15–16
- 作用域 (scopes)，66–67
- 在简单多线图中，50
- 编写边界框 (bounding box) 查询，184–185

`Airport` 模型，弦图，95–96
美国统计协会 (ASA)，94
AND 查询，物化视图，110
Apache Bench，用于负载测试，68

#### 应用服务器 (Application servers)
- Rails 的替代方案，5
- Rails 的优势，4–5
- 启动 Rails 服务器，48

ASA (美国统计协会)，94

### B

#### 柱状图 (Bar charts)
- 常见用途，28
- 控制器操作，25
- JavaScript `makeBar()` 函数，26–28
- 比例的相对视图，24
- 视图与路由，24–25

`benchmark-ips`，63–64

BenchmarkingRecord 助手函数，62
对比与，63–64
日期解析与，65
识别瓶颈，68
局限性，68–69
定位瓶颈，64

二进制文件，Git 的使用，59

bisectData 函数，52–53

Bostock, Mike, 5, 16, 106

瓶颈 (Bottlenecks)
- 识别，68
- 定位，64

边界框 (Bounding boxes)
- 查找其内的数据，185–187
- 标记与，163
- 定义，183–184
- 编写边界框查询，184–185

箱线图。参见 Box plots

箱线图 (Box plots)
- JavaScript `makeBoxPlot()` 函数，36–40
- 概述，34–35
- 四分位数，35
- 视图，35–36

BTS (交通统计局)，94

构建工具，使用 Rake 作为，9–10

批量导入，PostgreSQL，202–203

批量插入任务，Rake，136–138

交通统计局 (BTS)，94

### C

计算距离，地理空间数据，190–191

基数函数 (cardinal function)，D3，127

承运商 (Carrier) 模型，弦图，96–97

笛卡尔坐标，应用于散点图，28–29

CDN (内容分发网络)，文件存储选项，60

Chart.js，D3 的替代方案，5

图表 (Charts)
- 警惕误导性图表，20
- 箱线图。参见 Box plots
- 弦图。参见 Chord diagram
- 饼图。参见 Pie charts
- 散点图。参见 Scatter plots

弦图 (Chord diagram)
- 为出发地添加样式，105–106
- `Airport` 模型，95
- 应用于航班出发，94
- `Carrier` 模型，96–97
- 创建视图，104–105
- `Departures` 模型，97–98
- 绘制不相连城市对图表，111–113
- 绘制图表，106–108
- 强制参照完整性，100–101
- 获取数据，101
- 最终确定矩阵，103–104
- 生成矩阵，101–103
- 加载机场数据，95–96
- 加载承运商数据，97
- 加载出发数据，98–100
- 用于优化慢查询的物化视图，110–111
- 概述，93
- 方阵格式，93–94
- 用于查找空航班航段的窗口函数，108–110

分级统计图 (Choropleth thematic map)，176–181

Clojure，Ruby 的替代方案，5

云端，文件存储于，60

`COALESCE` 函数，将数据转换为时间序列，119

代码分析 (Code profiling)，识别瓶颈，68

命令行工具，PostgreSQL，202

公用表表达式。参见 CTE (Common Table Expressions)

压缩，获取并加载远程压缩文件，61–62

配置文件，Ruby on Rails，197–199

内容分发网络 (CDN)，文件存储选项，60

Contrib 模块，PostgreSQL，144–145

控制器 (Controllers)
- 用于柱状图，25
- 用于热力图，87
- 用于地图，158–159, 164
- 用于住宅销售应用，15–16
- 用于散点图，29
- 与数据获取配合使用，46–47
- 用于天气应用，45

坐标，在散点图中显示，28

`\copy`，用于数据导入，12, 202–203

create_table 宏，133

create_view 宏，133

交叉连接 (Cross joins)，SQL，209

#### CSS
- 添加鼠标悬停效果，20–21
- 箱线图示例，26
- 定义地图 div，159
- 折线图示例，47
- 为分级邮编地图设置样式，180–181
- 为出发模型设置样式，105–106
- 为热力图设置样式，87
- 调整散点图的功能，33–34

#### CSV 库
- 加载承运商数据，97
- 数据类型转换，96

#### CTE (公用表表达式)
- 定义子查询，152
- 热力图与，166–90
- 概述，84–86
- 用于彼此构建的多部分查询，109
- 将数据转换为时间序列，117–121

curl，下载大文件，60

曲线函数 (curved function)，D3，127

### D

#### D3
- 作为绘图库的优势，5
- 基数和曲线函数，127
- 创建地图布局，157
- 方阵示例文档，93
- 在其中生成时间线，122
- 在 Rails 应用中引入 D3 JavaScript 库，14, 47
- 与 Leaflet 配合使用，155
- 定量比例尺，51

#### 数据 (Data)
- 在报告模式中访问，134
- 确认导入，13–14
- 评估格式，6–7
- 获取，101
- 地理空间数据。参见 Geospatial data
- 从 shapefiles 导入，150–151, 170–172
- 导入/迁移，8–9, 12–14
- 迭代与转换，37–39
- 加载，95–100
- 拉取与分组，15–16
- 查询“大数据”。参见 Queries, "big data"
- 清理，98
- 时间戳，115
- 转换为时间序列。参见 Time series data

**数据字典 (Data dictionaries)**
- 定义数据字段，7–8
- 修改，8–9

**数据字段 (Data fields)**
- 创建地理空间表字段，148
- 在 Rails 应用中定义，7–8
- 评估数据，6

**数据类型 (Data types)**
- 评估数据，6
- PostgreSQL，3–4
- 使用 CSV 库进行转换，96
- 类型检查，10

**数据库 (Databases)**
- PostgreSQL 的替代方案，4
- 配置文件，199
- 字段命名约定，7–8
- 将数据导入/迁移至，8–9
- 可移植性限制，73–74
- 报告。参见 Reporting databases
- 为 Rails 应用指定，3
- SQL 连接设置，207
- 事务型 vs. 报告型，129–130

**大型数据集 (Datasets, large)**
- 基准测试与，62–65
- 获取并加载远程压缩文件，61–62
- 云端文件存储，60
- Git 的使用，59–60
- 热链接与，60
- 索引，67–68
- 基准测试与统计的局限性，68–69
- 概述，59
- 查询“大数据”，65–66
- 作用域的使用，66–67

**日期解析 (Date parsing)**，基准测试与，65



数据类型，PostgreSQL，118–119

Datum，用于参考空间测量，142–143

DD（十进制角度），GIS入门，142

十进制角度（DD），GIS入门，142

度，GIS入门，142

度、分、秒（DMS），GIS入门，142

出发模型，弦图
- 添加样式，105–106
- 创建视图，104–105
- 绘制不连续的城市对图表，111–113
- 加载出发数据，98–100
- 概述，97–98

图表。参见图表

距离，计算，190–191

DMS（度、分、秒），GIS入门，142

Dot Env gem，环境变量，198

双管道（||），用于字符串连接，118

### E

效果，饼图，20–21

Elixir，作为应用服务器的替代方案，替代Ruby，5

飞地，地图要素，144

环境变量，198

错误处理，ETL任务，10

ETL（提取、转换、加载）
- 绘制折线图，48
- 数据的迭代和转换，37–39
- 形状文件，151–153
- 为Rails应用编写，10–11

EXPLAIN ANALYZE，Postgres查询优化器，204–205

### F

要素，地图上的，143–144

获取数据
- 为弦图，101
- 远程压缩文件，61–62
- 为天气应用，45–47

字段。参见数据字段

文件存储
- 云端，60
- Git LFS（大文件存储），59–60

过滤器，为箱线图中的数据添加，39

`first_value()`，窗口函数，82–83

`fitBounds`函数，重置缩放级别，163

焦点圆
- 连接时间序列数据，56–58
- 突出显示最高温度，52–53
- 突出显示最低温度，53–54

`focusMax`变量
- 连接焦点圆，56–58
- 在`weather`应用中显示温度变化，55–56
- 在折线图中突出显示最高温度，52–53

`focusMin`变量
- 连接焦点圆，56–58
- 在`weather`应用中显示温度变化，55–56
- 在折线图中突出显示最低温度，53–54

外键
- 链接表，130
- 为大数据加载而移除，100–101

格式
- 评估数据，6
- 弦图的方阵格式，93–94

FTP，用于数据下载，41–42

全外部连接，SQL，208

函数，JavaScript
- `makeBar()`，26–28
- `makeBoxplot()`，36–40
- `makeChordChart()`，104–108
- `makeHeatMap()`，87–90
- `makeLineChart()`，48–51
- `makeMap()`，161–163，176–177
- `makePie()`，21–24
- `makeScatter()`，30–33

函数，PostGIS，146

### G

`<g>`元素，SVG，用于组合形状，24

`gcloud`，文件存储选项，60

`Gemfile`，修改，196–197

Gems
- 添加，197–198
- 修改，196

Gemsets，RVM，195

`generate_series`函数，117

生成器
- 创建航班出发模型，97–98
- 创建饼图视图，14–15
- Scenic生成器，132–133

地理信息系统。参见GIS（地理信息系统）

GeoJSON
- 为GeoJSON格式化数据，174–175
- 标记聚类，166–167
- 标记，164
- 地图数据视图，159–161

地理空间数据
- ActiveRecord和PostGIS，146–147
- GIS入门，141–144
- PostGIS，144–146
- 总结，154
- 更新缺失的`lonlat`字段，153–154
- 在Rails中使用，147–149
- 处理形状文件，150–153

地理空间数据，查询
- 计算距离，190–191
- 查找边界框内的数据，185–187
- 查找某点附近的项目，187–190
- 概述，183
- 总结，191–192
- 编写边界框查询，184–185

`getColor`函数，分级统计图，177

`getStyle`函数，分级统计图，177

GHCN（全球历史气候网络）。另见时间序列数据，41

GIS（地理信息系统）
- ActiveRecord和PostGIS，146–147
- PostGIS，144–146
- 入门，141–144
- 邮政编码形状文件，169

Git，用于大型数据集，59–60

Git LFS（大文件存储），59–60

GitHub，59–60

全球历史气候网络（GHCN）。另见时间序列数据，41

Go，作为应用服务器的替代方案，替代Ruby，5

Google
- gcloud，60
- Leaflet地图，156

Google Charts，D3的替代方案，5

图形用户界面（GUI），PostgreSQL，202

图表库
- D3的优势，5
- 在Rails应用中使用，2

图表。参见图表

Grimm，Avdi，10

GUI（图形用户界面），PostgreSQL，202

### H

热图
- 控制器和视图，87
- JavaScript，88–90
- 查询，86–87

Heroku
- 文件大小限制，60
- New Relic附加组件，197–198
- Postgres.app，201

Highcharts，D3的替代方案，5

热链接，优点/缺点，60

HTTP，用于数据下载，41–42

### I

导入/迁移数据
- 替代方法，12
- 确认导入的数据，13–14
- 创建新模式，131–132
- 导入Rails应用，8–9
- 从形状文件，150–151
- 为报告模式中的表，135
- 邮政编码形状文件，170–172

索引
- 复合索引，67–68
- 单个索引，67
- 地图索引，159
- 为大数据加载而移除，100

内部连接，SQL，207–208

INSERT INTO查询，定义子查询，152

IQR（四分位距）函数，JavaScript，36–37

### J

Java，应用服务器替代方案，5

JavaScript
- 创建可读标签，19–20
- 创建/查看饼图，14–18
- 图表库。参见D3
- 热图，87–90
- Leaflet库。参见Leaflet
- makeBar()函数，26–28
- makeBoxPlot()函数，36–40
- makeChordChart()函数，104–108
- makeHeatMap()函数，87–90
- makeLineChart()函数，48–51
- makeMap()函数，161–163，176–177
- makePie()函数，21–24
- makeScatter()函数，30–33

连接。参见SQL连接

jQuery，155

JSON。另见GeoJSON，159–161

### L

标签
- 可读性，19–20
- 鼠标悬停效果，20–21

lambda，Ruby，136

last_value()，窗口函数，82–83

纬度
- 地图上的要素，143–144
- Rails中的地理空间数据，148–149
- GIS入门，141–142
- 地图投影，143
- 更新缺失数据，153–154

图层，Leaflet地图，156

布局，在Leaflet中创建新布局，157–158

LEAD，窗口函数，108–110

Leaflet
- 分级统计图，176–181
- 创建地图控制器，158–159
- 创建新布局，157–158
- 绘制航线，167–168
- 绘制气象站地图，161–163
- GeoJSON地图数据视图，159–161
- 导入邮政编码形状文件，170–172
- 地图索引，159
- 地图图层，156
- 地图瓦片，155–156
- 绘制邮政编码地图，172–176
- 标记聚类，165–167
- 标记，164–165
- 概述，155
- 为PostGIS更新住宅销售应用，168–170
- 可视化机场，163

左外部连接，SQL，208

#### 图例

- 饼图中的可读标签，19–20
- 调整散点图的功能，33–34
- 在散点图中的使用，30

折线图。另见多线图
- 将简单折线图应用于天气数据，45
- 常见用途，28
- 简单折线图的控制器，45
- 为`weather`应用获取数据，45–47
- `makeLineChart()`，48–50

线，地图上的要素，143–144

负载测试，识别瓶颈，68

Log Rage，定义应用日志格式，198

#### 日志

- 定义应用日志格式，198
- 在Rails应用中，12

#### 经度

- 地图上的要素，143–144
- Rails中的地理空间数据，148–149
- GIS入门，141–142
- 地图投影，143
- 更新缺失数据，153–154

#### `lonlat`字段

- 更新缺失数据，153–154
- 编写查找某点附近项目的查询，187–188

LPAD函数，将数据转换为时间序列，118–119

### M

`makeBar()`函数，JavaScript，26–28

`makeBoxplot()`函数，JavaScript，36–40

`makeChordChart()`函数，JavaScript，104–106

`makeHeatMap()`函数，JavaScript，87–90

`makeLineChart()`函数，JavaScript，48–51



makeMap()函数，JavaScript，161–163，176–177

makePie()函数，JavaScript，21–24

makeScatter()函数，JavaScript，30–33

地图图层，Leaflet，156

地图投影，经度与纬度，143

map-reduce，数据的迭代与转换，37

Mapbox Leaflet 插件，156，161，167

map_data action
- 执行查询，159
- 地图数据的 GeoJSON 视图，159–161
- 标记点，164

地图。另见 Leaflet
- 等值线主题地图，176–181
- 创建控制器，158–159
- 绘制气象站地图，161–163
- 地图数据的 GeoJSON 视图，159–161
- 索引，159
- 图层，156
- 使用 Leaflet 和 Rails，155
- 瓦片，155–156
- 邮政编码地图，172–176

标记点聚合插件，165

标记点，Leaflet
- 边界框，163
- 聚合，165–167
- 概述，164–165

物化视图
- 优化慢查询，110–111
- 在报表模式中的应用，132–134

矩阵格式。另见弦图的方阵格式

Metz, Sandi, 98

数据迁移
- 替代方法，12
- 创建新模式，131–132
- 将数据导入 Rails 应用，8–9，12–14
- 从 shapefiles 导入，150–151
- 在报表模式中迁移表，135
- 从邮政编码 shapefile 导入，170–172

分钟，GIS 入门，142

鼠标悬停/移出事件
- 为饼图添加效果，20–21
- 在折线图中高亮最高温度，51–53
- 在折线图中高亮最低温度，54–55
- 调整散点图功能，33–34

多线折线图
- 添加文本以显示温度变化，55–56
- 应用于天气数据，50–51
- 连接焦点圆圈，56–58
- 高亮最高温度，51–53
- 高亮最低温度，53–55

MySQL，PostgreSQL 的替代数据库，4

### N

Navicat，PostgreSQL 图形界面工具，202

New Relic 附加组件，Heroku，197–198

NOAA 天气数据，41–42

规范化，比较报表数据库与事务数据库，130

Norris, Dr. Jeff, 141

NVD3，D3 的替代方案，5

### O

对象，在报表模式中创建，132

OpenStreetMap，156

OS X，PostgreSQL 在 OS X 上，201

外连接，SQL，208–209

离群值，在箱线图中查看，34–35

### P

包管理器，安装 PostgreSQL，201

pgAdmin3，PostgreSQL 图形界面工具，202

pg_dump，批量导入，203

pg_restore，批量导入，203–204

Phoenix, Evan, 63

饼图
- 常见用途，28
- 创建自定义函数，21–24
- 创建视图，16–18
- 易于阅读的标签，19–20
- 鼠标悬停效果应用于切片和标签，20–21

点
- 地图上的要素，143–144
- 查找点附近的项目，187–190

多边形，地图上的要素，143–144

POODR (Practical Object-Oriented Design in Ruby)，98

PostGIS
- ActiveRecord 与，146–147
- 配置，147
- 函数，146，174，188，190–191
- 托管，147
- 安装，145
- 概述，144–146
- 空间查询，183
- 更新住宅销售应用以使用，168–170
- 在查询中使用函数，149
- 编写边界框查询，184–185

Postgres.app, Heroku, 201

PostgreSQL
- 替代数据库，4
- 与 Rails 配合使用的优势，3–4
- 批量导入，202–203
- 命令行与图形界面工具，202
- contrib 模块，144–145
- 将字符串转换为日期，117–118
- 安装，201
- pg_restore 命令，203–204
- 查询引擎，67
- 查询优化器，204–205
- 模式。另见模式
- 设置住宅销售应用，5–6
- 时间序列聚合。另见 PostgreSQL 中的时间序列聚合
- tsrange 和 daterange 数据类型，118–119
- 窗口函数，81–84

Practical Object-Oriented Design in Ruby (POODR)，98

PSQL \copy 命令，203

public，默认模式，131

Puma 网页服务器，197

### Q

QGIS (Quantum GIS)，169–171

量化比例尺，在 D3 中，51

四分位数
- 在箱线图中，35
- iqr (四分位距) 函数，36–37

查询。另见 SQL
- 在边界框内查找数据，185–187
- 查找点附近的项目，189–190
- 另见地理空间数据，查询
- map_data action 执行查询，159
- 使用物化视图优化查询，110–111
- 子查询，84
- 在查询中使用 PostGIS 函数，149
- 何时使用 CTE，109
- 编写边界框查询，184–185

查询，“大数据”
- 索引的使用，67–68
- 概述，65–66
- 作用域的使用，66–67

查询优化器，PostgreSQL，204–205

问号 (?)，在 ActiveRecord 查询中，187

### R

Rails 应用
- 创建，196
- 地理空间数据，147–149

Rails 应用，航班离场应用
- Airport 模型，95–96
- Carrier 模型，96–97
- Departures 模型，98–100
- 概述，94–95

Rails 应用，住宅销售应用
- 导入数据的替代方法，12
- 确认数据，13–14
- 创建饼图视图，14–18
- 使用 Rake 构建工具自定义重复任务，9–10
- 定义数据字段，7–8
- 评估数据，6–7
- 导入/迁移数据到应用，8–9
- 日志记录，12
- 概述，5–6
- 编写 ETL，10–11

Rails 应用，天气应用
- 获取数据，45–47
- 导入天气观测数据，42–43
- 导入气象站数据，44–45
- 概述，41–42
- 天气观测模型，41–42
- 气象站模型，44

rails console
- 定义 case 解析，65
- 确认导入的数据，13–14
- 编写边界框查询，185–187
- 编写生成器，创建饼图视图，14–15

Rake
- 批量插入任务，136–138
- 自定义重复任务，9–10
- 获取并加载远程压缩文件，61–62

README 文档，199

引用完整性，强制执行，100–101

报表数据库
- 在报表模式中创建对象，132
- 隔离报表活动，130
- 物化视图在报表模式中的应用，132–134
- 概述，129
- 总结，138
- 表在报表模式中的应用，134–138
- 与事务数据库比较，129–130
- 处理多个模式，131–132

RGeo gem，编写边界框查询，184–185

右连接，SQL，117–121

右外连接，SQL，208

角色，查看数据库角色，132

路由，映射邮政编码，172

row_number()，窗口函数，83–84

Ruby on Rails
- 配置文件，197–199
- 创建新的 Rails 应用，196
- 完成设置，199
- 安装，195
- lambda，136
- 修改 Gemfile，196–197
- 概述，4–5

ruby-prof
- 基准测试以定位瓶颈，64
- 分析代码，68

Rust，替代 Ruby 作为应用服务器，5

RVM
- 创建新的 Rails 应用，196–197
- 管理 Ruby 版本，195

### S

数据清洗，98

Scala，替代 Ruby 作为应用服务器，5

可缩放矢量图形。另见 SVG (Scalable Vector Graphics)

散点图
- 应用于抵押贷款还款，79–81
- 与其他图表比较，28–29
- 控制器 action，29
- 显示 x、y 坐标对，28
- JavaScript makeScatter() 函数，30–33
- 调整功能，33–34
- 视图与路由，29

Scenic 生成器，在报表模式中创建对象，132–133

模式
- 在报表模式中创建对象，132
- 在报表数据库中隔离活动，130
- 物化视图在报表模式中的应用，132–134
- shapefile 导入模式，150
- 表在报表模式中的应用，134–138
- 处理多个模式，131–132

作用域，查询“大数据”，66–67

秒，GIS 入门，142

SELECT，创建值序列，117

SELECT FROM，定义子查询，152

自连接，SQL，209–210

Shapefiles
- ETL (抽取、转换、加载)，151–153
- 从 shapefiles 导入，150–151
- 导入邮政编码 shapefile，170–172
- 概述，150
- 放入 EXCLUDED 记录，153

切片
- 创建易于阅读的标签，19–20
- 鼠标悬停效果在饼图中的应用，20–21

空间参考系统标识符 (SRID)，143

SQL
- 批量导入，202–203
- 将数据组合成时间序列，117–118
- CTE (公用表表达式)，84–86
- 在边界框内查找数据，185–187
- 查找点附近的项目，189–190
- 热力图，86–90
- 数据库可移植性方面的限制，73–74



- 至 ActiveRecord，74–75
- PostgreSQL 工具，202
- PostgreSQL 窗口函数，81–84
- 使用原因，73
- 重命名 SQL 语句文件以包含 schema，133
- 应用于抵押贷款还款的散点图，79–81
- 空间查询，183
- 子查询，84
- 小结，90–91
- 用户自定义函数，75–78
- 在 Rails 中使用，78–79
- 编写边界框查询，184–185

#### SQL 连接
- 将数据组合成时间序列，117–121
- 交叉连接，209
- 数据库设置，207
- 内连接，207–208
- 外连接，208–209
- 自连接，209–210
- Shapefile ETL 与，151–152
- SQLite，196

#### 方阵格式，用于和弦图
- 最终确定，103–104
- 生成，101–103
- 概述，93–94

- SRID（空间参考系统标识符），143
- ST_AsGeoJSON，PostGIS，174
- Stash，文件大小限制，59
- 统计，局限性，68–69
- ST_Centroid，PostGIS 函数，146
- ST_Distance，PostGIS 函数，146, 188, 190–191
- ST_DistanceSphere，PostGIS 函数，146
- ST_DWithin，PostGIS 函数，188
- ST_GeomFromText，PostGIS 函数，146
- focusMin 变量，53–54
- `<g>` 元素，用于对形状进行分组，24
- Leaflet 与，155

### T

#### 表
- 创建地理空间表字段，148
- 批量插入记录，136
- 使用外键进行关联，130
- 迁移，135
- 模型，135
- 与 schema 的关系，130
- 在报告 schema 中的使用，134–135

- 文本，在 `weather` 应用中显示温度变化，55–56
- 瓦片，Leaflet 地图，156

#### 时间序列聚合，在 PostgreSQL 中
- 基础时间线，121–124
- 高级时间线，124–127
- 查找航班航段，115–117
- `generate_series` 函数，117
- 概述，115
- 小结，127
- 将数据转换为时间序列，117–121

#### 时间序列数据
- 添加文本以显示温度变化，55–56
- 应用多线图，50–51
- 应用简单线图，45
- 连接焦点圆，56–58
- 创建 `weather` 应用，42–45
- 下载历史天气数据，41–42
- 为 `weather` 应用获取数据，45–47
- GHCN 示例，41
- 高亮最高温度，51–53
- 高亮最低温度，53–55
- `makeLineChart()`，48–50
- weather 控制器，45

#### 时间线，图形化
- 基础，121–124
- 高级，124–127

#### 时间戳
- 创建时间序列，117–118
- 数据，115

- 事务数据库，129–130
- tsrange 数据类型，PostgreSQL，118–119

### U
- “各街区 Uber 乘车量”（Bostock），106
- UPDATE 查询
    - 定义子查询，152–153
    - 更新缺失数据，153–154
- 用户自定义函数，75–78

### V
- 变量
    - 应用散点图表示两个变量的值，28–29
    - 连接焦点圆，56–58
    - 在 weather 应用中显示温度变化，55–56
    - 环境变量，198
    - 在线图中高亮最高温度，52–53
    - 在线图中高亮最低温度，53–54
- 视图
    - 条形图，24–25
    - 箱线图，35–36
    - 和弦图，104–105
    - 地图数据的 GeoJSON 视图，159–161
    - 热力图，87
    - 线图，47
    - 散点图，29

### W
- weather 应用。参见 Rails 应用，设置 weather 应用；时间序列数据
- 气象站，绘制地图，161–163
- wget，下载大文件，60
- 须线（whiskers），箱线图中，35
- 窗口函数，PostgreSQL
    - 查找空航班航段，108–110
    - first_value() 和 last_value()，82–83
    - lead 和 lag，82
    - 概述，81–82
    - PARTITION BY 和 OVER 子句，82–83
- WITH 查询。参见 CTE（公用表表达式）
- WKT（Well-Known Text）
    - 以 WKT 格式表示的边界框，184–185
    - 查询格式，187
    - 将 geometry 数据类型转换为 WKT，174–175

- 工作进程，在报告数据库中隔离活动，130

### X
- x, y 坐标对，应用散点图表示两个变量的值，28–29
- X, Y 轴，GIS 入门，141–142

### Z
- 邮政编码（Zip codes）
    - 等值区域专题地图，177–180
    - 在边界框内查找数据，185–187
    - 更新住宅销售应用，168–170
- 缩放级别，地图视图，162–163

## 代码片段

```
rails new residential_sales --skip-bundle -d postgresql
```

```
curl -o data.csv https://data.maryland.gov/api/views/ag7x-nwtv/rows.csv?accessType=DOWNLOAD
```

```
SELECT field, another_field FROM some_table;
```

```
rails generate coloringmodel precode
    year:integer geo_code:string jurisdiction:string \
    zipcode:string total_sales:integer median_value:float \
    mean_value:float sales_inside_pfa:integer \
    median_value_in_pfa:float mean_value_in_pfa:float \
    sales_outside_pfa:integer median_value_out_pfa:float \
    mean_value_out_pfa:float latitude:float longitude:float
```

```
rails generate task seed import_maryland_residential_sales
```

```
namespace :db do
  namespace :seed do
    desc "TODO"
    task import_maryland_residential_sales: :irrorment do
    end
  end
end
```

```
require 'csv'
namespace :db do
  namespace :seed do
    desc "Import Maryland Residential Sales CSV"
    task :import_maryland_residential_sales => :environment do
      def float(string)
        return nil if string.nil?
        Float(string.sub(/\$/, ''))
      end

      filename = File.join(Rails.root, 'db', 'data_files','data.csv')
      CSV.foreach(filename, :headers => true) do |row|
        puts $. if $. % 10000 == 0
        regex  = /.*(\d{2}\.\d*), (\-\d{2}\.\d*).*/
        latlng = row['Zip Code (Geocoded)'].match(regex)
        values = {
          :year                => row['Year'],
          :geo_code            => row['Geo Code'],
          :jurisdiction        => row['Jurisdictions'],
          :zipcode             => row['Zipcode'],
          :total_sales         => Integer(row['Tot_Sales']),
          :median_value        => float(row['MedianValue']),
          :mean_value          => float(row['MeanValue']),
          :sales_inside_pfa    => row['Sales_insidePFA'],
          :median_value_in_pfa => float(row['MedVal_inPFA']),
          :mean_value_in_pfa   => float(row['MeanVal_inPFA']),
          :sales_outside_pfa   => float(row['Sales_OutPFA']),
          :median_value_out_pfa => float(row['MedVal_OutPFA']),
          :mean_value_out_pfa  => float(row['MeanVal_OutPFA']),
          :latitude            => float(latlng[1]),
          :longitude           => float(latlng[2])
        }
        SalesFigure.create(values)
      end
    end
  end
end
```

```
>> zipcoded = "Maryland 21502 (39.64, -78.77)"
=> "Maryland 21502 (39.64, -78.77)"
>> latlng = zipcoded.match(/.*(\d{2}\.\d*), (-\d{2}\.\d*).*/)
=> #<MatchData "Maryland 21502 (39.64, -78.77)" 1:"39.64" 2:"-78.77">
>> latlng[1]
=> "39.64"
```

```
bundle exec rake db:seed:import_maryland_residential_sales
```

```
$ rails console
>> pp SalesFigure.first; nil
SalesFigure Load (0.6ms)  SELECT
"maryland_residential_sales_figures".* FROM "maryland_residential_sales_figures"  ORDER BY "maryland_residential_sales_figures"."id" ASC LIMIT 1
#<SalesFigure:0x007fd2c47b0a68
 id: 1,
 year: 2012,
 geo_code: nil,
 jurisdiction: "Allegany",
 zipcode: "21502",
 total_sales: 175,
 median_value: 98242.0,
 mean_value: 111950.0,
 sales_inside_pfa: 172,
 median_value_in_pfa: 97250.0,
 mean_value_in_pfa: nil,
 sales_outside_pfa: 3,
 median_value_out_pfa: 999.0,
 mean_value_out_pfa: 999.0,
 latitude: 39.6476079090005,
 longitude: -78.7730260849996,
 created_at: Fri, 11 Sep 2015 17:25:02 UTC +00:00,
 updated_at: Fri, 11 Sep 2015 17:25:02 UTC +00:00>
=> nil
```

```
<% javascript_include_tag
'https://cdnjs.cloudflare.com/ajax/libs/d3/3.5.17/d3.min.js' %>
```

```
rails g controller residential index
```

```
Rails.application.routes.draw do
  get 'residential/index'
  get 'residential/data', :defaults => { :format => 'json' }
  root :to => 'residential#index'
end
```

```
class ResidentialController < ApplicationController
  def index
  end

  def data
    totals = SalesFigure.group(:jurisdiction).sum(:total_sales)
    render :json => { :totals => totals }
  end
end
```



```
SELECT SUM("maryland_residential_sales_figures"."total_sales") AS sum_total_sales,
    jurisdiction AS jurisdiction
FROM "maryland_residential_sales_figures"
GROUP BY "maryland_residential_sales_figures"."jurisdiction"
```

```
$(function() {
  // 来源: http://bl.ocks.org/mbostock/3887235
  // 设置尺寸
  var width  = 960,
      height = 500,
      radius = Math.min(width, height) / 2;

  var totals = {};
  var color  = d3.scale.category20b();

  // 这是饼图将填充的圆形区域
  var arc = d3.svg.arc()
      .outerRadius(radius - 10)
      .innerRadius(0);

  // D3 提供了一个用于创建饼图和扇区的辅助函数
  var pie = d3.layout.pie()
      .sort(null)
      .value(function(d) { return totals[d]; });
```

```
// 向 body 添加一个 SVG 元素，并追加一个用于饼图的 G 元素
var svg = d3.select("body").append("svg")
    .attr("width", width)
    .attr("height", height)
    .append("g")
    .attr("transform", "translate(" + width / 2 + "," + height / 2 + ")");

// 获取数据并绘制扇区
$.getJSON('/residential/data', function(data) {
    totals = data.totals;
    // enter 是我们告诉 D3 为数据生成 SVG 元素的方式
    var g = svg.selectAll(".arc")
        .data(d3.keys(totals))
        .enter().append("g")
        .attr("class", "arc");

    // 使用调色板为饼图扇区着色
    g.append("path")
        .attr("d", arc)
        .style("fill", function(d) { return color(d.data); });

    // 添加辖区名称
    g.append("text")
        .attr("transform", function(d) {
            return "translate(" + arc.centroid(d) + ")";
        })
        .attr("dy", ".35em")
        .style("text-anchor", "middle")
        .text(function(d) { return d.data; });
});
```

```
// 将标签放在饼图外部（在一个新的弧/圆中）
var pos = d3.svg.arc().innerRadius(radius + 20).outerRadius(radius + 20);
g.append("text")
  .attr("transform", function(d) {
    return "translate(" + pos.centroid(d) + ")";
  })
  .attr("dy", ".35em")
  .style("text-anchor", "middle")
  .text(function(d) { return d.data; });
```

```
// 制作每个饼图切片
var g = svg.selectAll(".arc")
    .data(pie(d3.keys(totals)))
    .enter().append("g")
    .attr("class", "arc")
    .on("mouseover", function(d) {
        d3.select(this).select("text").style("font-weight", "bold")
        d3.select(this).select("text").style("font-size", "1.25em")
    })
    .on("mouseout", function(d) {
        d3.select(this).select("text").style("font-weight", "normal")
        d3.select(this).select("text").style("font-size", "1em")
    });
```

```
<!-- 一个饼图将在这里神奇地出现 -->
<script>
$(document).on('ready page:load', function(event) {
    // 对 body 应用非幂等转换
    makePie();
});
</script>
```

```
// 来源: http://bl.ocks.org/mbostock/3887235
// 首先定义一些基本变量
var width = 600,
    height = width,
    radius = width / 2.5,
    totals = {},

// D3 提供了一些调色板
color = d3.scale.category20b();


// 这是饼图将填充的圆形区域
var arc = d3.svg.arc()
    .outerRadius(radius - 10)
    .innerRadius(0);


// D3 提供了一个用于创建饼图和扇区的辅助函数
var pie = d3.layout.pie()
    .sort(null)
    .value(function(d) { return totals[d]; });


// 向页面添加一个 SVG 元素，并追加一个用于饼图的 G 元素
var svg = d3.select("body").append("svg")
    .attr("width", width)
    .attr("height", height)
    .append("g")
    .attr("transform", "translate(" + width / 2 + "," + height / 2 + ")");
```

```
$.getJSON('/residential/data', function(data) {
	totals = data.totals;

	// enter 是我们告诉 D3 为数据生成 SVG 元素的方式
	var g = svg.selectAll(".arc")
		.data(pie(d3.keys(totals)))
		.enter().append("g")
		.attr("class", "arc")
		.on("mouseover", function(d) {
			d3.select(this).select("text").style("font-weight", "bold")
			d3.select(this).select("text").style("font-size", "1.25em")
		})
		.on("mouseout", function(d) {
			d3.select(this).select("text").style("font-weight", "normal")
			d3.select(this).select("text").style("font-size", "1em")
		})
	;

	// 使用调色板为饼图扇区着色
	g.append("path")
		.attr("d", arc)
		.style("fill", function(d) { return color(d.data); });

	// 将标签放在饼图外部（在一个新的弧/圆中）
	var pos = d3.svg.arc().innerRadius(radius + 20).outerRadius(radius + 20);

	g.append("text")
		.attr("transform", function(d) { return "translate(" + pos.centroid(d) + ")"; })
		.attr("dy", ".35em")
		.style("text-anchor", "middle")
		.text(function(d) { return d.data; });
	});
}
```

```
<!-- 一个柱状图将在这里神奇地出现 -->
<div id="chart"></div>
```

```
<script>
$(document).on('ready page:load', function(event) {
  // 对 body 应用非幂等转换
  makeBar();
});
</script>
```

```
get 'residential/bar_chart'
get 'residential/bar_data', :defaults => { :format => 'json' }
```

```
// 柱状图
.axis path,
.axis line {
    fill: none;
    stroke: #000;
    shape-rendering: crispEdges;
}
```

```
.bar {
    fill: steelblue;
    &:hover {
        opacity: .85;
    }
}
```

```
.x.axis path {
    fill: none;
    stroke: #000;
    shape-rendering: crispEdges;
}
```

```
def bar_chart; end
def bar_data
  bar_data = SalesFigure.
    select(:id, :zipcode, :median_value).
    where(:jurisdiction => 'Baltimore').
    order('median_value DESC, zipcode')
  render :json => { :bar_data => bar_data }
end
```

```
function makeBar() {
  // 来源: http://bl.ocks.org/mbostock/5977197
  var margin = {top: 20, right: 20, bottom: 50, left: 50},
      width  = 960 - margin.left - margin.right,
      height = 500 - margin.top - margin.bottom;

  // 数据 -> 值
  var xValue = function(d) { return d.zipcode; },
      // 值 -> 显示
      xScale = d3.scale.ordinal().rangeRoundBands([0, width],
        .1),
      // 数据 -> 显示
      xMap   = function(d) { return xScale(xValue(d)); },
      xAxis  = d3.svg.axis().scale(xScale).orient("bottom");

  // 数据 -> 值
  var yValue = function(d) { return d.median_value; },
      // 值 -> 显示
      yScale = d3.scale.linear().range([height, 0]),
      // 数据 -> 显示
      yMap   = function(d) { return yScale(yValue(d)); },
      yAxis  = d3.svg.axis().scale(yScale).orient("left");

  var svg = d3.select("#chart").append("svg")
      .attr("width", width + margin.left + margin.right)
      .attr("height", height + margin.top +_epochs.ro margin.bottom)
    .append("g")
      .attr("transform", "translate(" + margin.left + "," + margin.top + ")");
}
```

```
$.getJSON('/residential/bar_data', function(data) {
    data = data.bar_data;
    xScale.domain(data.map(xValue));
    yScale.domain([0, d3.max(data, yValue)]);

    svg.append("g")
        .attr("class", "x axis")
        .attr("transform", "translate(0," + height + ")")
        .call(xAxis)
    .selectAll("text")
        .attr("x", 8)
        .attr("y", -5)
        .style("text-anchor", "start")
        .attr("transform", "rotate(90)");

    svg.append("g")
        .attr("class", "y axis")
        .call(yAxis)
    .append("text")
        .attr("transform", "rotate(-90)")
        .attr("y", 6)
        .attr("dy", ".71em")
        .style("text-anchor", "end")
        .text("中位数价值");

    svg.selectAll(".bar")
        .data(data)
      .enter().append("rect")
        .attr("class", "bar")
        .style("fill", "blue")
        .attr("x", xMap)
        .attr("width", xScale.rangeBand)
        .attr("y", yMap)
        .attr("height", function(d) { return height - yMap(d); });
});
```

```
def scatter_chart; end
def scatter_data
  data = SalesFigure.
    select(:id, :zipcode, :jurisdiction, :median_value, :total_sales).
    order(:jurisdiction)
  render :json => { :scatter_data => data }
end
```



 ```
function makeScatter() {
  // 来自 http://bl.ocks.org/weiglemc/6185069
  var margin = {top: 20, right: 20, bottom: 100, left: 150},
      width  = 960,
      height = 500 - margin.top - margin.bottom;

/*
 * 值访问器 (value accessor) - 返回给定数据对象需要编码的值。
 * 比例尺 (scale) - 将值映射到视觉显示编码，例如像素位置。
 * 映射函数 (map function) - 将数据值映射到显示值
 * 坐标轴 (axis) - 设置坐标轴
 */

// 设置 x 轴
    // 数据 -> 值
  var xValue = function(d) { return d.total_sales;},
      // 值 -> 显示
      xScale = d3.scale.linear().range([0, width]),
      // 数据 -> 显示
      xMap   = function(d) { return xScale(xValue(d));},
      xAxis  = d3.svg.axis().scale(xScale).orient("bottom");

// 数据 -> 值
var yValue = function(d) { return d.median_value; },
// 值 -> 显示
yScale = d3.scale.linear().range([height, 0]),
// 数据 -> 显示
yMap = function(d) { return yScale(yValue(d)); },
yAxis = d3.svg.axis().scale(yScale).orient("left");

// 设置填充颜色
var cValue = function(d) { return d.jurisdiction; },
    color = d3.scale.category20b();

// 将图形画布添加到网页正文中
var svg = d3.select("#chart").append("svg")
    .attr("width", width + margin.left + margin.right)
    .attr("height", height + margin.top + margin.bottom)
    .append("g")
    .attr("transform", "translate(" + margin.left + "," + margin.top + ")");

// 将工具提示 (tooltip) 区域添加到网页中
var tooltip = d3.select("body").append("div")
    .attr("class", "tooltip")
    .style("opacity", 0);

$.getJSON('/residential/scatter_data', function(data) {
    data = data.scatter_data;

    // 不希望点与坐标轴重叠，因此在数据域中添加缓冲
进来 xScale.domain([d3.min(data, xValue)-1, d3.max(data, xValue)+1]);
    yScale.domain([d3.min(data, yValue)-1, d3.max(data, yValue)+1]);

    // x 轴
    svg.append("g")
        .attr("class", "x axis")
        .attr("transform", "translate(0," + height + ")")
        .call(xAxis)
      .append("text")
        .attr("class", "label")
        .attr("x", width)
        .attr("y", -6)
        .style("text-anchor", "end")
        .text("总销售额");

    // y 轴
    svg.append("g")
        .attr("class", "y axis")
        .call(yAxis)
      .append("text")
        .attr("class", "label")
        .attr("transform", "rotate(-90)")
        .attr("y", 6)
        .attr("dy", ".71em")
        .style("text-anchor", "end")
        .text("中位数");

// 绘制点
svg.selectAll(".dot")
    .data(data)
    .enter().append("circle")
    .attr("class", "dot")
    .attr("r", 3.5)
    .attr("cx", xMap)
    .attr("cy", yMap)
    .style("fill", function(d) { return color(cValue(d));})
    .on("mouseover", function(d) {
        tooltip.transition()
            .duration(200)
            .style("opacity", .9);
        tooltip.html(d.zipcode + "<br/> (" + xValue(d)
            + ", $" + yValue(d) + ")")
            .style("left", (d3.event.pageX + 5) + "px")
            .style("top", (d3.event.pageY - 28) + "px");
    })
    .on("mouseout", function(d) {
        tooltip.transition()
            .duration(500)
            .style("opacity", 0);
    });

// 绘制图例
var legend = svg.selectAll(".legend")
    .data(color.domain())
   .enter().append("g")
    .attr("class", "legend")
    .attr("transform", function(d, i) {
      numCols = 8;
      xOff = (i % numCols) * 120 + 50;
      yOff = Math.floor(i / numCols) * 20
      return "translate(" + xOff + "," + yOff + ")"
    });

// 绘制图例彩色矩形
legend.append("rect")
    .attr("x", margin.left - 100)
    .attr("y", height + margin.top)
    .attr("width", 18)
    .attr("height", 18)
    .style("fill", color);

// 绘制图例文字
legend.append("text")
    .attr("x", margin.left - 100)
    .attr("y", height + 29)
    .attr("dy", ".35em")
    .style("text-anchor", "end")
    .text(function(d) { return d; })
});
```

```
.attr("class", function(d) {
 健康  return "dot " + cValue(d).replace(/\W+/g, "");
})
```

```
.style("fill", color)
.on("mouseover", function(d, i) {
    name = d.replace(/\W+/g, "")
    $('.dot').hide();
    $('.' + name).show();
})
.on("mouseout", function(d, i) {
    $('.dot').show(1);
});
```

```
// 用于计算四分位距 (interquartile range) 的函数。
function iqr(k) {
    return function(d, i) {
        var q1 = d.quartiles[0],
            q3 = d.quartiles[2],
            iqr = (q3 - q1) * k,
            i = -1,
            j = d.length;
        while (d[++i] < q1 - iqr);
        while (d[--j] > q3 + iqr);
        return [i, j];
    };
}
```

```
// 来自: http://bl.ocks.org/mbostock/4061502
// 来自: http://bl.ocks.orgs/jensgrubert/7789216
var margin = {top: 30, right: 50, bottom: 95, left: 50},
    width = 900 - margin.left - margin.right;
    height = 450 - margin.top - margin.bottom,
    min = Infinity,
    max = -Infinity,
    labels = false; // 是否在单个箱线图旁边显示文本标签？

$.getJSON('/residential/scatter_data', function(d) {
    // 为每个管辖区创建中值数组
    data = d.scatter_data.reduce(function(accum, obj) {
        indices = accum.map(function(arr) { return arr[0]; });
        idx = indices.indexOf(obj.jurisdiction);
        value = +obj.median_value;
        if (idx > -1) {
            accum[idx][1].push(value);
        } else {
            accum.push([obj.jurisdiction, [value]]);
        }
        if (value > max) { max = value; }
        if (value < min) { min = value; }
        return accum;
    }, []);
});

var chart = d3.box()
    .whiskers(iqr(1.5))
    .height(height)
    .domain([min, max])
    .showLabels(labels);

var svg = d3.select("#chart").append("svg")
    .attr("width", width + margin.left + margin.right)
    .attr("height", height + margin.top + margin.bottom)
    .attr("class", "box")
    .append("g")
    .attr("transform", "translate(" + margin.left + "," + margin.top + ")");

// x 轴
var x = d3.scale.ordinal()
    .domain( data.map(function(d) { return d[0] } ) )
    .rangeRoundBands([0 , width], 0.7, 0.3);

var xAxis = d3.svg.axis()
    .scale(x)
    .orient("bottom");

// y 轴
var y = d3.scale.linear()
    .domain([min, max])
    .range([height + margin.top, 0 + margin.top]);

var yAxis = d3.svg.axis()
    .scale(y)
    .orient("left");

// 绘制箱线图
svg.selectAll(".box")
    .data(data)
    .enter().append("g")
    .attr("transform", function(d) { return "translate(" +  x(d[0])  + "," + margin.top + ")"; } )
    .call(chart.width(x.rangeBand()));

// 添加标题
svg.append("text")
    .attr("x", (width / 2))
    .attr("y", 0 + (margin.top / 2))
    .attr("text-anchor", "middle")
    .style("font-size", "18px")
    //.style("text-decoration", "underline")
    .text("分管辖区的房屋销售中值");

// 绘制 y 轴
svg.append("g")
    .attr("class", "y axis")
    .call(yAxis);

// 绘制 x 轴
svg.append("g")
    .attr("class", "x axis")
    .attr("transform", "translate(0," + (height  + margin.top) + ")")
    .call(xAxis)
    .selectAll("text")
    .attr("x", -5)
    .attr("y", 5)
    .style("text-anchor", "end")
    .attr("transform", "rotate(-45)");
});
}
```

```
[
  ["管辖区1", [100, 200, 300]],
  ["管辖区2", [100, 200, 300]],
  ["管辖区3", [100, 200, 300]],
]
```

```
def scatter_data
  data = SalesFigure.
    select(:id, :zipcode, :jurisdiction, median_value, :total_sales).
    where('median_value > 1000').
    order(:jurisdiction)
  render :json => { :scatter_data => data }
end
```

```
rails new weather --database=postgresql
```

```
rails g model weather_reading station reading_date:date \
  reading_type reading_value:integer measurement_flag quality_flag \
  source_flag observation_time:integer
```

```
require 'csv'
namespace :db do
  namespace :seed do
    desc "Import NOAA weather CSV"
    task :import_noaa_weather => :environment do

      filename = File.join(Rails.root, 'db', 'data_files', '1836.csv')
      CSV.foreach(filename, :headers => false) do |row|
        puts $. if $. % 10000 == 0
        date_parts = row[1].match(/(\d{4})(\d{2})(\d{2})/)
        date = Date.civil(date_parts[1].to_i, date_parts[2].to_i, date_parts[3].to_i)
        data = {
          :station           => row[0],
          :reading_date      => date,
          :reading_type      => row[2],
          :reading_value     => Integer(row[3]),
          :measurement_flag => row[4],
          :quality_flag      => row[5],
          :source_flag       => row[6],
          :observation_time  => row[7]
        }
        WeatherReading.create(data)
      end
    end
  end
end
```



```
bundle exec rake db:seed:import_noaa_weather
```

```
rails g model weather_station station_id:index \
latitude:float longitude:float elevation:float state name \
gsn_flag hcn_flag wmo_id
```

```
bundle exec rake db:seed:import_noaa_stations
```

```ruby
# 导入 "Import NOAA weather station data"
import :import_noaa_stations => :environment do
  def safe_string(str)
    str.strip!
    str.empty? ? nil : str
  end

  filename = File.join(Rails.root, 'db', 'data_files', 'ghcnd-stations.txt')
  File.open(filename, "r") do |f|
    f.each_with_index do |line, index|
      puts index if index > 0 && index % 10000 == 0
      data = {
        :station_id => line[0..10],
        :latitude => safe_string(line[11..19]),
        :longitude => safe_string(line[20..29]),
        :elevation => safe_string(line[30..36]),
        :state => safe_string(line[38..39]),
        :name => safe_string(line[41..70]),
        :gsn_flag => safe_string(line[72..74]),
        :hcn_flag => safe_string(line[76..78]),
        :wmo_id => safe_string(line[80..84])
      }
      WeatherStation.create(data)
    end
  end
end
```

```
rails g controller weather index --no-helper
```

```
get 'weather/data', :defaults => { :format => 'json' }
```

```ruby
class WeatherController < ApplicationController
  def index; end
  def data
    readings = WeatherReading.
      joins(:weather_station).
      where(:reading_type => "TMAX").
      where("weather_stations.name = 'MILAN'").
      order("reading_type, reading_date").
      select("weather_readings.id, reading_date, reading_type,
      reading_value, source_flag, latitude, longitude, elevation, name")
    render :json => { :readings => readings }
  end
end
```

```ruby
has_one :weather_station, :foreign_key => 'station_id', :primary_key => 'station'
```

```sql
SELECT wr.id, wr.station, wr.reading_type, wr.reading_value,
       wr.source_flag,
       ws.latitude, ws.longitude, ws.elevation, ws.name
FROM weather_readings wr
JOIN weather_stations ws on station = ws.station_id
WHERE reading_type = 'TMAX'
ORDER BY reading_type, reading_date
```

```html
<script>
$(document).on('ready page:load', function(event) {
    makeLineChart();
});
</script>
```

```css
body {
  font: 10px sans-serif;
}

.axis path,
.axis line {
  fill: none;
  stroke: #000;
  shape-rendering: crispEdges;
}

.line {
  fill: none;
  stroke: steelblue;
  stroke-width: 1.5px;
}
```

```erb
<% javascript_include_tag 
"https://cdnjs.cloudflare.com/ajax/libs/d3/3.5.17/d3.min.js" %>
```

```javascript
// 基于 http://bl.ocks.org/mbostock/3884955
var margin = {top: 20, right: 80, bottom: 30, left: 50},
    width = 960 - margin.left - margin.right,
    height = 500 - margin.top - margin.bottom;

// 定义 x 和 y 值的访问器
var x = d3.time.scale().range([0, width]),
    y = d3.scale.linear().range([height, 0]);

// 设置 x 和 y 坐标轴
var xAxis = d3.svg.axis().scale(x).orient("bottom"),
    yAxis = d3.svg.axis().scale(y).orient("left");

// 日期格式化辅助函数和折线颜色
var parsedDate = d3.time.format("%Y-%m-%d").parse,
    color = d3.scale.category10();

// 将数据定义为一系列点的折线
var line = d3.svg.line()
    .x(function(d) { return x(d.reading_date); })
    .y(function(d) { return y(d.reading_value); });

// 将图表 SVG 添加到 body
var svg = d3.select("body").append("svg")
    .attr("width", width + margin.left + margin.right)
    .attr("height", height + margin.top + margin.bottom)
  .append("g")
    .attr("transform", "translate(" + margin.left + "," + margin.top + ")");

// 获取并处理数据
$.getJSON('/weather/data', function(data) {
  data = data.readings;

  // 注意：温度单位为十分之一摄氏度
  var readingTypes = function(reading) { return reading.reading_type };
  var readings = data.reduce(function(readings, reading) {
    reading.reading_date = parsedDate(reading.reading_date);
    reading.reading_value = reading.reading_value*0.1 * 9/5 + 32;
    indices = readings.map(readingTypes);
    idx = indices.indexOf(reading.reading_type);
    if (idx > -1) {
      readings[idx].values.push(reading)
    } else {
      readings.push({
        reading_type: reading.reading_type,
        values: [reading]
      });
    }
    return readings;
  }, []);
  color.domain(readings.map(readingTypes));

  // 设置坐标轴的上下范围
  x.domain(d3.extent(data, function(d) { return d.reading_date; }));
  y.domain(d3.extent(data, function(d) { return d.reading_value; }));

  // 将 x 轴放入图表
  svg.append("g")
      .attr("class", "x axis")
      .attr("transform", "translate(0," + height + ")")
      .call(xAxis);

  // 将 y 轴放入图表
  svg.append("g")
      .attr("class", "y axis")
      .call(yAxis)
    .append("text")
      .attr("transform", "rotate(-90)")
      .attr("y", 6)
      .attr("dy", ".71em")
      .style("text-anchor", "end")
      .text("温度 (°F)");

  // 创建折线的 SVG 元素并传入数据
  var station = svg.selectAll(".station")
      .data(readings)
      .enter().append("g")
      .attr("class", "station");

  // 根据数据生成点和折线
  station.append("path")
      .attr("class", "line")
      .attr("d", function(d) { return line(d.values); })
      .style("stroke", function(d) { return color(d.reading_type); });

  // 在折线末端添加读取类型的标签
  station.append("text")
      .datum(function(d) { return {reading_type: d.reading_type, value: d.values[d.values.length - 1]}; })
      .attr("transform", function(d) { return "translate(" + x(d.value.reading_date) + "," + y(d.value.reading_value) + ")"; })
      .attr("x", 3)
      .attr("dy", ".35em")
      .text(function(d) { return d.reading_type; });
});
```

```ruby
where(:reading_type => ["TMAX", "TMIN"]).
```

```javascript
color = d3.scale.ordinal()
            .domain(["TMAX", "TMIN"])
            .range(["red", "blue"]);
```

```javascript
// 添加聚焦圆点
var bisectDate = d3.bisector(function(d) { return d.reading_date; }).left,
    focusMax = svg.append("g").style("display", "none");

// 在交点处添加圆圈
focusMax.append("circle")
  .attr("class", "y")
  .style("fill", "none")
  .style("stroke", "black")
  .attr("r", 4);

// 添加矩形以捕获鼠标事件
svg.append("rect")
  .attr("width", width)
  .attr("height", height)
  .style("fill", "none")
  .style("pointer-events", "all")
  .on("mouseover", function() {
    focusMax.style("display", null);
  })
  .on("mouseout", function() {
    focusMax.style("display", "none");
  })
  .on("mousemove", mousemove);

function mousemove() {
  var x0 = x.invert(d3.mouse(this)[0]),
      iMax = bisectDate(readings[0].values, x0, 1),
      d0Max = readings[0].values[iMax - 1],
      d1Max = readings[0].values[iMax],
      dMax = x0 - d0Max.reading_date > d1Max.reading_date - x0 ? d1Max : d0Max;

  focusMax.select("circle.y")
    .attr("transform",
      "translate(" + x(dMax.reading_date) + "," + 
      y(dMax.reading_value) + ")");

  var focusMin = svg.append("g").style("display", "none");
  focusMin.style("display", null);

  var iMin = bisectDate(readings[1].values, x0, 1),
      d0Min = readings[1].values[iMin - 1],
      d1Min = readings[1].values[iMin],
      dMin = x0 - d0Min.reading_date > d1Min.reading_date - x0 ? d1Min : d0Min;

  focusMin.select("circle.y")
    .attr("transform",
      "translate(" + x(dMin.reading_date) + ", " +
      y(dMin.reading_value) + ")");
}

// 在最高温度折线上添加每日温度变化的文本标签
focusMax.append("text")
    .attr("class", "y1")
    .style("stroke", "white")
    .style("stroke-width", "3.5px")
    .style("opacity", 0.8)
    .attr("dx", 8)
    .attr("dy", "-.3em");
focusMax.append("text")
    .attr("class", "y2")
    .attr("dx", 8)
    .attr("dy", "-.3em");
```



`delta = (dMax.reading_value - dMin.reading_value).toFixed(1);`

`focusMax.select("text.y1")`
    `.text(delta + '°')`
    `.attr("transform",`
          `"translate(" + x(dMax.reading_date) + "," +`
                         `y(dMax.reading_value) + ")");`
`focusMax.select("text.y2")`
    `.text(delta + '°')`
    `.attr("transform",
          "translate(" + x(dMax.reading_date) + "," +
                         y(dMax.reading_value) + ")");

// 在最高温和最低温圆圈之间添加连线
`focusMax.append("line")`
    `.attr("class", "x")`
    `.style("stroke", "black")`
    `.style("stroke-dasharray", "3,3")`
    `.style("opacity", 0.5)`
    `.attr("y1", 0)`
    `.attr("y2", height);`

`focusMax.select(".x")`
`.attr("transform",`
`"translate(" + x(dMax.reading_date) + "," +`
`y(dMax.reading_value) + ")")`
`.attr("y2", y(dMin.reading_value) -`
`y(dMax.reading_value));`

`desc "Fetch and load a remote compressed file"`

`import_noaa_weather_via_http = -> :environment do`
  `require 'csv'`
  `require 'net/http'`

  `CONN = ActiveRecord::Base.connection`
  `bulk_insert = lambda { |rows|`
    `sql = <<-SQL.strip_heredoc`
      `INSERT INTO weather_readings (station, reading_date, reading_type,`
      `reading_value, measurement_flag, quality_flag, source_flag,`
      `observation_time, created_at, updated_at)`
      `VALUES #{rows.join(',')}`
    `SQL`
    `CONN.execute(sql)`
  `}`
  `uri =`
    `URI("http://www1.ncdc.noaa.gov/pub/data/ghcn/daily/by_year/1940.csv.gz")`

  `gzip = Net::HTTP.get(uri)`
  `data = ActiveSupport::Gzip.decompress(gzip)`
  `rows = []`
  `n = 0`

`CSV.parse(data) do |row|`
  `station        = CONN.quote(row[0])`
  `date_parts     = row[1].match(/(\d{4})(\d{2})(\d{2})/)`
  `reading_date   = CONN.quote("#{date_parts[1]}-#{date_parts[2]}-#{date_parts[3]}")`
  `reading_type   = CONN.quote(row[2])`
  `reading_value  = Integer(row[3])`
  `measurement_flag = CONN.quote(row[4])`
  `quality_flag   = CONN.quote(row[5])`
  `source_flag    = CONN.quote(row[6])`
  `observation_time = row[7].nil? ? 'NULL' : row[7]`
  `fields = "(#{station}, #{reading_date}, #{reading_type}, "`
  `fields += "#{reading_value}, #{measurement_flag}, "`
  `fields += "#{quality_flag}, #{source_flag}, "`
  `fields += "#{observation_time}, NOW(), NOW())"`
  `rows << fields`
  `n += 1`
  `if rows.count % 10000 == 0`
    `bulk_insert.call(rows)`
    `rows = []`
    `puts "...#{n} rows added"`
  `end`
`end`
`bulk_insert.call(rows)`
`puts "...#{n} rows added"`
`end`

`pg_restore -v -v -c -d weather_development -j3 db/data_files/weather_readings.dump`

`gem 'benchmark-ips', :group => :development`

`CONN = ActiveRecord::Base.connection; nil`
`str = 'foo'`
`def safe_string(str)`
  `str.nil? ? 'NULL' : "'#{str}'"`
`end`
`Benchmark.ips do |bm|`
  `bm.report 'ActiveRecord::Base.connection#quote' do`
    `CONN.quote(str)`
  `end`

  `bm.report 'safe_string method' do`
    `safe_string(str)`
  `end`

  `bm.compare!`
`end`

`ActiveRecord::Base.connection#quote`
		`8.425k i/100ms`
`safe_string method		14.442k i/100ms`

--------------------------------------------------------------------------
`ActiveRecord::Base.connection#quote	330.841k (± 9.3%) i/s - 1.643M`
`safe_string method		1.394M (±15.3%) i/s - 6.744M`

`Comparison:`
	`safe_string method: 1394023.4 i/s`
`ActiveRecord::Base.connection#quote: 330841.5 i/s - 4.21x slower`

`gem 'ruby-prof', :group => :development`

`require 'ruby-prof'`
`require 'date'`

`RubyProf.start`

`str = "17630104"`
`date = Date.parse(str)`

`result = RubyProf.stop`
`printer = RubyProf::GraphPrinter.new(result)`
`printer.print(STDOUT)`

`str = "17630104"`
`Benchmark.ips do |bm|`
  `bm.report 'Date Parse Regex' do`
    `date_parts = str.match(/(\d{4})(\d{2})(\d{2})/)`
    `date = "#{date_parts[1]}-#{date_parts[2]}-#{date_parts[3]}"`
  `end`

  `bm.report 'Date#parse' do`
    `date = Date.parse(str).to_s(:db)`
  `end`

  `bm.compare!`
`end`

`Calculating ---`

`Date Parse Regex	6.788k i/100ms`
`Date#parse	2.311k i/100ms`

`Date Parse Regex	171.007k (±10.1%) i/s -	848.500k`
`Date#parse	29.572k (±10.9%) i/s -	145.593k`

`Comparison:`

`Date Parse Regex:	171006.9 i/s`
`Date#parse:	29571.6 i/s - 5.78x slower`

`scope :temps, -> { where(:reading_type => ["TMAX", "TMIN"]) }`
`scope :with_weather_station, -> { joins(:weather_station) }`
`scope :with_fields, -> { select("weather_readings.id, reading_date, reading_type, reading_value, source_flag, latitude, longitude, elevation, name") }`
`scope :for_station, ->(station) { with_weather_station.with_fields.where("weather_stations.name = ?", station) }`
`scope :sorted, -> { order("reading_type, reading_date") }`
`scope :for_year, ->(year) { where(:reading_date => Date.new(year, 1, 1)..Date.new(year+1, 1, 1)) }`

`class WeatherController < ApplicationController`
  `def index; end`
  `def data`
    `year      = params[:year] || 1836`
    `readings =`
`WeatherReading.temps.for_station('MILAN').for_year(year).sorted`
    `render :json => { :readings => readings }`
  `end`
`end`

`class AddIndexToWeatherReadings < ActiveRecord::Migration`
  `def change`
    `add_index :weather_readings, :reading_date`
    `add_index :weather_readings, :reading_type`
  `end`
`end`

`class AddIndexToWeatherReadings < ActiveRecord::Migration`
  `def change`
    `add_index :weather_readings, [:reading_date, :reading_type]`
  `end`
`end`

`SELECT categories.* FROM categories`
    `INNER JOIN articles ON articles.category_id = categories.id`

`Article.joins(comments: :guest)`

`SELECT articles.* FROM articles`
`INNER JOIN comments ON comments.article_id = articles.id`
`INNER JOIN guests ON guests.comment_id = comments.id`

`Category.joins(articles: [{ comments: :guest }, :tags])`

`SELECT categories.* FROM categories`
`INNER JOIN articles ON articles.category_id = categories.id`
`INNER JOIN comments ON comments.article_id = articles.id`
`INNER JOIN guests ON guests.comment_id = comments.id`
`INNER JOIN tags ON tags.article_id = articles.id`

`CREATE FUNCTION one() RETURNS integer AS $$`
    `SELECT 1 AS result;`
`$$ LANGUAGE SQL;`

`SELECT one();`

`one`
`----`
`1`

`CREATE OR REPLACE FUNCTION pmt(`
	`interest double precision,`
	`principal integer)`
`RETURNS numeric AS $$`
	`SELECT ROUND(CAST((interest/100/12 * principal) / (1 - ((1 +`
	`(interest/100/12)) ^ -360)) AS numeric), 0)`
`$$ LANGUAGE SQL;`

`SELECT id, year, jurisdiction, zipcode, median_value, pmt(4.25, median_value::int)`
`FROM sales_figures`
`WHERE median_value > 999`
`ORDER BY 3, 6`
`LIMIT 5;`

| id | year | jurisdiction | zipcode | total_sales | median_value | pmt |
|---|---|---|---|---|---|---|
| 277 | 2012 | Montgomery | 20818 | 24 | 933500 | 4592 |
| 398 | 2012 | Talbot | 21662 | 10 | 890000 | 4378 |
| 274 | 2012 | Montgomery | 20815 | 301 | 825000 | 4059 |
| 243 | 2012 | Howard | 20777 | 36 | 797500 | 3923 |
| 288 | 2012 | Montgomery | 20854 | 511 | 797000 | 3921 |

`(5 rows)`

`rails g migration CreatePMTFunction`

`class CreatePmtFunction < ActiveRecord::Migration`

  `def up`
    `# 创建 pmt 函数`
    `sql = <<~SQL.strip_heredoc`
      `CREATE OR REPLACE FUNCTION pmt(`
        `interest double precision,`
        `principal integer`
      `)`
      `RETURNS numeric AS $$`
        `SELECT ROUND(`
          `CAST(`
            `(interest/100/12 * principal)`
            `/ (1 - ((1 + (interest/100/12))^ -360))`
            `AS numeric), 0)`
      `$$ LANGUAGE SQL;`
    `SQL`
    `execute(sql)`
  `end`

  `def down`
    `# 删除 pmt 函数`
    `execute("DROP FUNCTION pmt(double precision, integer);")`
  `end`
`end`

`config.active_record.schema_format = :sql`

`def self.mortgage_payment_data`
  `sql = <<-SQL.strip_heredoc`
    `SELECT id, year, jurisdiction, zipcode, total_sales,`
      `median_value, pmt(4.25, median_value::int)`
    `FROM sales_figures`
    `WHERE median_value > 999`
    `ORDER BY 3, 6;`
  `SQL`
  `connection.execute(sql)`
`end`



def scatter_data
  data = SalesFigure.mortgage_payment_data
  render :json => { :scatter_data => data }
end

```sql
SalesFigure.mortgage_payment_data
>> (12.6ms) SELECT id, year, jurisdiction, zipcode, total_sales,
median_value, pmt (4.25, median_value::int)
FROM sales_figures
WHERE median_value > 999
ORDER BY 3, 6
```

```
=> #<PG::Result:0x007cfb00458 status=PGRES_TUPLES_OK ntuples=383
fields=6 cmd_tuples=383>
```

```
>> data.first
```

```
=> {"id"=>"5", "year"=>"2012", "jurisdiction"=>"Allegany",
"zipcode"=>"21539", "total_sales"=>"8", "median_value"=>"66500",
"pmt"=>"327"}
```

```
>> data.count
```

```
=> 383
```

var xValue = function(d) { return +d.total_sales;}
var yValue = function(d) { return +d.pmt; }

```sql
SELECT id, station, reading_date, reading_value,
  lead(reading_value) OVER (PARTITION BY station ORDER BY reading_date) AS next_reading_value
FROM weather_readings
WHERE reading_type = 'TMAX'
LIMIT 5;
```

| id | station | reading_date | reading_value | next_reading_value |
| --- | --- | --- | --- | --- |
| 17959 | AG000060390 | 1940-01-01 | 224 | 202 |
| 56896 | AG000060390 | 1940-01-02 | 202 | 210 |
| 95806 | AG000060390 | 1940-01-03 | 210 | 191 |
| 134782 | AG000060390 | 1940-01-04 | 191 | 175 |
| 173950 | AG000060390 | 1940-01-05 | 175 | 173 |

(5 rows)

```sql
SELECT id, room,
  first_value (id) OVER (PARTITION BY room ORDER BY id) AS entrance_id
FROM readings
```

```sql
SELECT row_number() OVER(PARTITION BY jurisdiction ORDER BY median_value)
FROM sales_figures
WHERE median_value > 999
LIMIT 10;
```

| id | jurisdiction | zipcode | median_value | row_number |
|---|---|---|---|---|
| 5 | Allegany | 21539 | 66500 | 1 |
| 7 | Allegany | 21555 | 74000 | 2 |
| 9 | Allegany | 21562 | 76000 | 3 |
| 1 | Allegany | 21502 | 98242 | 4 |
| 8 | Allegany | 21557 | 107750 | 5 |
| 4 | Allegany | 21532 | 110000 | 6 |
| 3 | Allegany | 21530 | 113500 | 7 |
| 43 | Anne Arundel | 21225 | 182274 | 1 |
| 32 | Anne Arundel | 21061 | 217695 | 2 |
| 44 | Anne Arundel | 21226 | 217950 | 3 |

(10 rows)

```sql
SELECT * FROM (
  SELECT id, jurisdiction, zipcode, median_value,
    rank() OVER(PARTITION BY jurisdiction ORDER BY median_value),
    row_number() OVER(PARTITION BY jurisdiction ORDER BY median_value)
  FROM sales_figures
  WHERE median_value > 999
) AS subq
WHERE rank <> row_number;
```

| id | jurisdiction | zipcode | median_value | rank | row_number |
|-----|--------------|---------|--------------|------|------------|
| 95 | Baltimore | 21244 | 178250 | 9 | 10 |
| 256 | Howard | 21723 | 660000 | 19 | 20 |
| 289 | Montgomery | 20855 | 405000 | 19 | 20 |
| 347 | Prince George's | 20785 | 145000 | 8 | 9 |
| 419 | Washington | 21795 | 192500 | 7 | 8 |

(5 rows)

```sql
WITH subq AS (
  SELECT id, jurisdiction, zipcode, median_value,
    rank() OVER(PARTITION BY jurisdiction ORDER BY median_value),
    row_number() OVER(PARTITION BY jurisdiction ORDER BY median_value)
  FROM sales_figures
  WHERE median_value > 999
)
SELECT * FROM subq WHERE rank <> row_number;
```

```sql
WITH subq AS (
  SELECT id, jurisdiction, zipcode, median_value,
    row_number() OVER(PARTITION BY jurisdiction ORDER BY median_value DESC)
  FROM sales_figures
  WHERE median_value > 999
), most_expensive_zipcodes AS (
  SELECT * FROM subq WHERE row_number = 1
)
SELECT id, jurisdiction, zipcode, median_value
FROM most_expensive_zipcodes
ORDER BY median_value;
```

| id | jurisdiction | zipcode | median_value |
|:---:|:---|:---:|:---:|
| 3 | Allegany | 21530 | 113500 |
| 425 | Wicomico | 21830 | 172450 |
| 110 | Caroline | 21629 | 180450 |
| 385 | Somerset | 21821 | 192500 |
| 413 | Washington | 21756 | 236822 |
| ... | ... | ... | ... |
| 27 | Anne Arundel | 21035 | 612500 |
| 80 | Baltimore | 21210 | 655100 |
| 243 | Howard | 20777 | 797500 |
| 398 | Talbot | 21662 | 890000 |
| 277 | Montgomery | 20818 | 933500 |

(24 rows)

```ruby
def self.heatmap(station)
  sql = <<-SQL.strip_heredoc
    WITH days AS (
      SELECT dt
      FROM generate_series(
        '18360101'::timestamp, '18361231'::timestamp, '1 day'
      ) AS dt
    ), temperature_readings AS (
      SELECT id, reading_date, reading_value
      FROM weather_readings
      WHERE reading_type = 'TMAX'
        AND station = '#{station}'
      ORDER BY 2
    )
    SELECT tr.*
    FROM temperature_readings tr
    RIGHT JOIN days ON reading_date >= days.dt AND reading_date <= days.dt;
  SQL
  connection.execute(sql)
end
```

```ruby
def heatmap; end
def heatmap_data
  data = WeatherReading.heatmap('ITE00100554')
  render :json => data
end
```

```ruby
get 'weather/heatmap'
get 'weather/heatmap_data', :defaults => { :format => 'json' }
```

```javascript
function fahrenheit(celsius) {
  return +celsius * 0.1 * 9/5 + 32;
}
```

```javascript
function makeHeatMap() {
    var width     = 960,
        height    = 136,
        cellSize = 17, // 单元格大小
        // 蓝色、绿色、黄色、橙色、红色
        colors   = ['#0000FF', '#00FF00', '#FFFF00', '#FFA500', '#FF0000'],
        format   = d3.time.format("%Y-%m-%d"),
        decimal  = d3.format(".1f");

    // 绘制年份
    var svg = d3.select("body").selectAll("svg")
        .data(d3.range(1836, 1837))
        .enter().append("svg")
            .attr("width", width)
            .attr("height", height)
            .attr("class", "RdYlGn")
        .append("g")
            .attr("transform", "translate(" + ((width - cellSize * 53) / 2) + "," + (height - cellSize * 7 - 1) + ")");

    // 日历左侧的年份标签
    svg.append("text")
        .attr("transform", "translate(-6," + cellSize * 3.5 + ")rotate(-90)")
        .style("text-anchor", "middle")
        .text(function(d) { return d; });
```

```javascript
// 填充日历
var rect = svg.selectAll(".day")
    .data(function(d) { return d3.time.days(new Date(d, 0, 1),
        new Date(d + 1, 0, 1)); })
    .enter().append("rect")
        .attr("class", "day")
        .attr("width", cellSize)
        .attr("height", cellSize)
        .attr("x", function(d) { return d3.time.weekOfYear(d) * cellSize; })
        .attr("y", function(d) { return d.getDay() * cellSize; })
        .datum(format);

// 鼠标悬停提示
rect.append("title")
    .text(function(d) { return d; });

var monthPath = function(t0) {
    var t1 = new Date(t0.getFullYear(), t0.getMonth() + 1, 0),
        d0 = t0.getDay(), w0 = d3.time.weekOfYear(t0),
        d1 = t1.getDay(), w1 = d3.time.weekOfYear(t1);
    return "M" + (w0 + 1) * cellSize + "," + d0 * cellSize
        + "H" + w0 * cellSize + "V" + 7 * cellSize
        + "H" + w1 * cellSize + "V" + (d1 + 1) * cellSize
        + "H" + (w1 + 1) * cellSize + "V" + 0
        + "H" + (w0 + 1) * cellSize + "Z";
}
```

```javascript
// 较深的线条用于分隔年份中的月份
svg.selectAll(".month")
    .data(function(d) { return d3.time.months(new Date(d, 0, 1), new Date(d + 1, 0, 1)); })
    .enter().append("path")
    .attr("class", "month")
    .attr("d", monthPath);

d3.json('/weather/heatmap_data.json', function(error, readings) {
  var data = [],
      min  = Infinity,
      max  = -Infinity;
  readings.forEach(function(reading) {
    // 类型转换和温度转换
    var temperature = fahrenheit(reading.reading_value);
    data[reading.reading_date] = {
      id         : +reading.id,
      temperature : temperature,
      date       : new Date(reading.reading_date),
    };
    if (temperature < min) { min = temperature }
    if (temperature > max) { max = temperature }
  });

  var color = d3.scale.quantize().domain([min, max]).range(colors);

  rect.filter(function(key) { return key in data; })
      .style("fill", function(key) { return color(data[key].temperature); })
      .select("title")
      .text(function(key) { return key + ": " + decimal(data[key].temperature); });
});
```

```bash
rails new departures --skip-bundle -d postgresql
```



## 数据库模型与数据导入

### 机场模型

```ruby
rails generate model airport iata:string{4}:uniq airport \
  city state country lat:float long:float
```

### 机场数据导入

```ruby
require 'csv'
CSV::Converters[:blank_to_nil] = lambda do |field|
  field && field.empty? ? nil : field
end

namespace :db do
  namespace :seed do
    desc "Import airport data"
    task :import_airports => :environment do
      if Airport.count == 0
        filename = Rails.root.join('db', 'data_files', 'airports.csv')
        fixed_quotes = File.read(filename).gsub(/\"/, '""')
        CSV.parse(fixed_quotes, :headers => true, :header_converters => :symbol, :converters => [:blank_to_nil]) do |row|
          Airport.create(row.to_hash)
        end
      end
    end
  end
end
```

### 航空公司模型

```ruby
rails g model carrier code:string{7}:uniq description
```

### 航空公司数据导入

```ruby
desc "Import airline/carrier data"
task :import_carriers => :environment do
  if Carrier.count == 0
    filename = Rails.root.join('db', 'data_files', 'carriers.csv')
    CSV.foreach(filename, :headers => true, :header_converters => :symbol) do |row|
      Carrier.create(row.to_hash)
    end
  end
end
```

### 执行数据库迁移与导入

```bash
bundle exec rake db:migrate db:seed:import_carriers
```

### 航班数据模型

```ruby
rails g model departure  year:integer:index month:integer \
  day_of_month:integer day_of_week:integer dep_time:integer \
  crs_dep_time:integer arr_time:integer crs_arr_time:integer \
  unique_carrier:string{6}:index flight_num:integer \
  tail_num:string{8} actual_elapsed_time:integer \
  crs_elapsed_time:integer air_time:integer arr_delay:integer \
  dep_delay:integer origin:string{3}:index dest:string{3}:index \
  distance:integer taxi_in:integer taxi_out:integer \
  cancelled:boolean:index cancellation_code:string{1} \
  diverted:boolean carrier_delay:integer weather_delay:integer \
  nas_delay:integer security_delay:integer \
  late_aircraft_delay:integer
```

### 数据清理模块

```ruby
module DBSanitize
  def string(value)
    value.gsub!(/'/, ' ') unless value.nil?
    value.nil? ? 'NULL' : "'#{value}'"
  end
  def integer(value)
    value.nil? ? 'NULL' : Integer(value)
  end
  def boolean(value)
    value == '1'
  end
end
```

### 航班数据导入

```ruby
CSV::Converters[:na_to_nil] = lambda do |field|
  field && field == "NA" ? nil : field
end
desc "Import flight departures data"
task :import_departures => :environment do
  if Departure.count == 0
    filename  = Rails.root.join('db', 'data_files', '1999.csv')
    timestamp = Time.now.to_s(:db)
    CSV.foreach(
      filename,
      :headers            => true,
      :header_converters  => :symbol,
      :converters         => [:na_to_nil]
    ) do |row|
      puts "#{$.} #{Time.now}" if $. % 10000 == 0
      data = {
        :year            => integer(row[:year]),
        :month           => integer(row[:month]),
        :day_of_month    => integer(row[:dayofmonth]),
        :day_of_week     => integer(row[:dayofweek]),
        :dep_time        => integer(row[:deptime]),
        :crs_dep_time    => integer(row[:crsdeptime]),
        :arr_time        => integer(row[:arrtime]),
        :crs_arr_time    => integer(row[:crsarrtime]),
        :unique_carrier  => string(row[:uniquecarrier]),
        :flight_num      => integer(row[:flightnum]),
        :tail_num        => string(row[:tailnum]),
        :actual_elapsed_time => integer(row[:actualelapsedtime]),
        :crs_elapsed_time => integer(row[:crselapsedtime]),
        :air_time => integer(row[:airtime]),
        :arr_delay => integer(row[:arrdelay]),
        :dep_delay => integer(row[:depdelay]),
        :origin => string(row[:origin]),
        :dest => string(row[:dest]),
        :distance => integer(row[:distance]),
        :taxi_in => integer(row[:taxiin]),
        :taxi_out => integer(row[:taxiout]),
        :cancelled => boolean(row[:cancelled]),
        :cancellation_code => string(row[:cancellationcode]),
        :diverted => boolean(row[:diverted]),
        :carrier_delay => integer(row[:carrierdelay]),
        :weather_delay => integer(row[:weatherdelay]),
        :nas_delay => integer(row[:nasdelay]),
        :security_delay => integer(row[:securitydelay]),
        :late_aircraft_delay => integer(row[:lateaircraftdelay]),
        :created_at => string(timestamp),
        :updated_at => string(timestamp)
      }

      sql = "INSERT INTO departures (#{data.keys.join(',')})"
      sql += " VALUES (#{data.values.join(',')})"
      ActiveRecord::Base.connection.execute(sql)
    end
  end
end
```

### 使用pg_restore恢复数据

```bash
pg_restore -v -d departures_development -j3 db/data_files/departures.dump
```

### 添加外键约束

```ruby
add_foreign_key :departures, :carriers, :column => :unique_carrier, :primary_key => :code
add_foreign_key :departures, :airports, :column => :origin, :primary_key => :iata
add_foreign_key :departures, :airports, :column => :dest, :primary_key => :iata
```

## 航班矩阵分析

### Departure模型方法

```ruby
def self.departure_matrix
  sql = <<-SQL.strip_heredoc
    SELECT origin, dest, count(*)
    FROM departures
    WHERE unique_carrier = 'AA'
    GROUP BY 1, 2
    ORDER BY 1, 2
  SQL
  counts = connection.execute(sql)
  airports_matrix!(:counts => counts)
end
```

### Departure velopmentMatrix模块

```ruby
require 'matrix'

module DepartureMatrix
  def airports_matrix!(counts:)
    h_matrix = counts.each_with_object({}) do |record, hash|
      hash[record["origin"]] ||= Hash.new(0)
      hash[record["origin"]][record["dest"]] = Integer(record["count"])
    end

    airports = h_matrix.keys.sort
    total = Float(h_matrix.values.flat_map(&:values).sum)
    matrix = Matrix.build(airports.count) do |row, column|
      origin = airports[row]
      dest = airports[column]
      h_matrix.fetch(origin, {}).fetch(dest, 0) / total
    end
    [airports, matrix]
  end
end
```

### 数据处理示例

```ruby
h_matrix = counts.each_with_object({}) do |record, hash|
  hash[record["origin"]] ||= Hash.new(0)
  hash[record["origin"]][record["dest"]] = Integer(record["count"])
end
```

```ruby
evens = (1..10).each_with_object([]) { |item, array| array << item * 2 }
#=> [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]
```

```ruby
total = Float(h_matrix.values.flat_map(&:values).sum)
```

```ruby
matrix   = Matrix.build(airports.count) do |row, column|
  origin = airports[row]
  dest   = airports[column]
  h_matrix.fetch(origin, {}).fetch(dest, 0) / total
end
```

```ruby
m = Matrix.build(2, 4) {|row, col| col - row }
#=> Matrix[[0, 1, 2, 3], [-1, 0, 1, 2]]
```

## 航班矩阵可视化

### 控制器

```ruby
def index; end

def departure_matrix
  airports, matrix = Departure.departure_matrix
  render :json => {
    :airports => airports,
    :matrix   => matrix
  }
end
```

### 路由

```ruby
Rails.application.routes.draw do
  root 'departures#index'
  get 'departures/index'
  get 'departures/departure_matrix'
end
```

### 视图

```html
<div id="chart"></div>

<script>
$(document).on('ready page:load', function(event) {
  // apply non-idempotent transformations to the body
  makeChordChart('/departures/departure_matrix.json');
});
</script>
```

```html
<%= javascript_include_tag
'https://cdnjs.cloudflare.com/ajax/libs/d3/3.5.17/d3.min.js' %>
```

### 样式

```css
@import (http://fonts.googleapis.com/css?family=PT+Serif|PT+Serif:b|PT+Serif:
→i|PT+Sans|PT+Sans:b);

body {
    background: #fcfcfa;
    color: #333;
    font-family: "PT Serif", serif;
    margin: 1em auto 4em auto;
    position: relative;
    width: 960px;
}

svg {
    font: 10px sans-serif;
}

#circle circle {
    fill: none;
    pointer 디렉터리-events: all;
}

.group path {
    fill-opacity: .5;
}

path.chord {
    stroke: #000;
    stroke-width: .25px;
}

#circle:hover path.fade {
    display: none;
}
```

### D3.js和弦图函数

```javascript
function makeChordChart(route) {
  var width          = 720,
      height         = 720,
      outerRadius    = Math.min(width, height) / 2 - 30,
      innerRadius    = outerRadius - 24
      formatPercent  = d3.format(".1%"),
      color          = d3.scale.category20();

  var arc = d3.svg.arc()
      .innerRadius(innerRadius)
      .outerRadius(outerRadius);

  var layout = d3.layout.chord()
      .padding(.04)
      .sortSubgroups(d3.descending)
      .sortChords(d3.ascending);

  var path = d3.svg.chord()
      .radius(innerRadius);

  var svg = d3.select("#chart").append("svg")
      .attr("width", width)
      .attr("height", height)
    .append("g")
      .attr("id", "circle")
      .attr("transform", "translate(" + width / 2 + "," + height / 2 + ")");
```



```javascript
svg.append("circle")
    .attr("r", outerRadius);

svg.append("text")
    .attr("class", "chart_title")
    .attr("x", 0)
    .attr("y", -340)
    .attr("text-anchor", "middle")
    .style("font-size", "16px")
    .text("美国航空城市对 (1999)");

d3.json(route, function(error, data) {
  var airports = data.airports;

  // 计算弦图布局。
  layout.matrix(data.matrix);

  // 为每个起点添加一个分组。
  var group = svg.selectAll(".group")
      .data(layout.groups)
    .enter().append("g")
      .attr("class", "group")
      .on("mouseover", mouseover);

  // 添加鼠标悬停标题。
  group.append("title").text(function(d, i) {
    return airports[i] + ": " + formatPercent(d.value) + " 的起点";
  });

  // 添加分组圆弧。
  var groupPath = group.append("path")
      .attr("id", function(d, i) { return "group" + i; })
      .attr("d", arc)
      .style("fill", function(d, i) { return color(i); });

  // 添加文本标签。
  var groupText = group.append("text")
      .attr("x", 6)
      .attr("dy", 15);

  groupText.append("textPath")
      .attr("xlink:href", function(d, i) { return "#group" + i; })
      .text(function(d, i) { return airports[i]; });

  // 移除放不下的标签。:(
  groupText.filter(function(d, i) { 
    return groupPath[0][i].getTotalLength() / 2 - 16 < this.getComputedTextLength(); 
  }).remove();

  // 添加弦。
  var chord = svg.selectAll(".chord")
      .data(layout.chords)
      .enter().append("path")
      .attr("class", "chord")
      .style("fill", function(d chord(d) { return color(d.source.index); })
      .attr("d", path);

  // 为每条弦添加详细的鼠标悬停标题。
  chord.append("title").text(function(d) {
    return airports[d.source.index]
        + " → " + airports[d.target.index]
        + ": " + formatPercent(d.source.value)
        + "\n" + airports[d.target.index]
        + " → " + airports[d.source.index]
        + ": " + formatPercent(d.target.value);
  });

  function mouseover(d, i) {
    chord.classed("fade", function(p) {
      return p.source.index != i
          && p.target.index != i;
    });
  }
});
```

```sql
WITH base_query AS (
  SELECT id,
    unique_carrier,
    flight_num,
    tail_num,
    origin,
    dest,
    to_date((((year || '-'::text) || month) || '-'::text) || day_of_month, 'YYYY-MM-DD'::text) AS dep_date,
    dep_time,
    arr_time,
    actual_elapsed_time,
    dep_delay,
    arr_delay,
    diverted
  FROM departures
  WHERE unique_carrier = 'AA'
), departures_with_lead AS (
  SELECT *,
    LEAD(origin) OVER (PARTITION BY tail_num ORDER BY tail_num, dep_date, dep_time) AS next_origin
  FROM base_query
)
SELECT * FROM departures_with_lead
WHERE unique_carrier = 'AA'
  AND dest <> next_origin;
```

```ruby
class AaDepartures < ActiveRecord::Migration
  def up
    sql = <<~SQL.strip_heredoc
      CREATE MATERIALIZED VIEW aa_departures AS (
        WITH base_query AS (
          SELECT id,
                 unique_carrier,
                 flight_num,
                 tail_num,
                 origin,
                 dest,
                 to_date((((year || '-'::text) || month) || '-'::text) || 
                 day_of_month, 'YYYY-MM-DD'::text) AS dep_date,
                 dep_time,
                 arr_time,
                 actual_elapsed_time,
                 dep_delay,
                 arr_delay,
                 diverted
          FROM departures
          WHERE unique_carrier = 'AA'
        )
        SELECT *,
               LEAD(origin) OVER (PARTITION BY tail_num ORDER BY tail_num,
               dep_date, dep_time) AS next_origin
        FROM base_query
      );
      CREATE INDEX ON aa_departures USING btree (origin);
      CREATE INDEX ON aa_departures USING btree (dest);
      CREATE INDEX ON aa_departures USING btree (next_origin);
    SQL
    execute(sql)
  end

  def down
    execute("DROP MATERIALIZED VIEW aa_departures;")
  end
end
```

```ruby
def disjointed; end

def disjointed_matrix
  airports, matrix = Departure.disjointed_matrix
  render :json => {
    :airports => airports,
    :matrix   => matrix
  }
end
```

```javascript
makeChordChart('/departures/disjointed_matrix.json');
```

```ruby
def self.disjointed_matrix
  sql = <<-SQL.strip_heredoc
    SELECT dest, next_origin, count(*)
    FROM aa_departures
    WHERE dest <> next_origin
    AND next_origin IS NOT NULL
    GROUP BY 1, 2
    ORDER BY 1, 2
  SQL
  counts = connection.execute(sql)
  airports_matrix!(:counts => counts, :field1 => "dest", :field2 => "next_origin")
end

def airports_matrix!(counts:, field1: "origin", field2: "dest")
  h_matrix = counts.each_with_object({}) do |record, hash|
    hash[record[field1]] ||= Hash.new(0)
    hash[record[field1]][record[field2]] = Integer(record["count"])
  end
  airports = h_matrix.keys.sort
  total    = Float(h_matrix.values.flat_map(&:values).sum)
  matrix   = Matrix.build(airports.count) do |row, column|
    origin = airports[row]
    dest   = airports[column]
    h_matrix.fetch(origin, {}).fetch(dest, 0) / total
  end
  [airports, matrix]
end
```

```sql
SELECT tail_num, unique_carrier, count(*)
FROM departures
WHERE tail_num <> 'UNKNOWN'
GROUP BY 1, 2
ORDER BY 3 DESC
LIMIT 10;
```

| tail_num | unique_carrier | count |
|---|---|---|
| N509 | WN | 3313 |
| N513 | WN | 3309 |
| N502 | WN | 3287 |
| N514 | WN | 3272 |
| N103 | WN | 3271 |
| N501 | WN | 3264 |
| N105 | WN | 3259 |
| N82 | WN | 3256 |
| N63 | WN | 3256 |
| N510 | WN | 3248 |

(10 行)

```sql
SELECT id, month, day_of_month, dep_time, arr_time,
flight_num, origin, dest, distance
FROM departures
WHERE tail_num = 'N509'
ORDER BY year, month, day_of_month, dep_time
LIMIT 10;
```

| id | month | day_of_month | dep_time | arr_time | flight_num | origin | dest |
|---|---|---|---|---|---|---|---|
| 2042055 | 1 | 1 | 820 | 928 | 818 | SJC | SNA |
| 2134606 | 1 | 1 | 955 | 1110 | 754 | SNA | OAK |
| 2041051 | 1 | 1 | 1145 | 1259 | 841 | OAK | SNA |
| 2027659 | 1 | 1 | 1315 | 1425 | 724 | SNA | SJC |
| 2042206 | 1 | 1 | 1450 | 1600 | 868 | SJC | SNA |
| 2134637 | 1 | 1 | 1620 | 1731 | 780 | SNA | OAK |
| 2041020 | 1 | 1 | 1800 | 1915 | 836 | OAK | SNA |
| 2027721 | 1 | 1 | 1935 | 2045 | 795 | SNA | SJC |
| 2069352 | 1 | 1 | 2130 | 2233 | 1091 | SJC | LAX |
| 1963698 | 1 | 2 | 700 | 905 | 603 | LAX | PHX |

(10 行)

```sql
SELECT * FROM generate_series(2,4);
```

| generate_series |
|---|
| 2 |
| 3 |
| 4 |

```sql
SELECT *
FROM generate_series(
    '1999-01-01 00:00'::timestamp,
    '1999-12-31 23:00'::timestamp,
    '1 hour') AS hourly;
```

| hourly |
|---|
| 1999-01-01 00:00:00 |
| 1999-01-01 01:00:00 |
| 1999-01-01 02:00:00 |
| [...以此类推...] |

```sql
SELECT '19991225 1430'::timestamp AS THEDATE;
```

| thedate |
|---|
| 1999-12-25 14:30:00 |

(1 行)

```sql
(year::text || LPAD(month::text, 2, '0') || LPAD(day_of_month::text, 2, '0') || ' ' || LPAD(dep_time::text, 4, '0'))::timestamp AS departure_time
```

```sql
WITH hours AS (
  SELECT * FROM generate_series(
    '1999-01-01 00:00'::timestamp,
    '1999-12-31 23:00'::timestamp,
    '1 hour') AS hourly
),
flights AS (
    SELECT id, year, month, day_of_month, dep_time, arr_time,
    (year::text || LPAD(month::text, 2, '0') || LPAD(day_of_month::text, 2, '0') || ' ' || LPAD(dep_time::text, 4, '0'))::timestamp AS departure_time,
    (year::text || LPAD(month::text, 2, '0') || LPAD(day_of_month::text, 2, '0') || ' ' || LPAD(arr_time::text, 4, '0'))::timestamp AS arrival_time,
    flight_num, actual_elapsed_time, origin, dest, distance, tail_num
    FROM departures
    WHERE tail_num = 'N509'
    ORDER BY year, month, day_of_month, dep_time
)
SELECT ROW_NUMBER() OVER (ORDER BY hourly) AS row_id, hourly, id, departure_time, arrival_time, dep_time, arr_time, flight_num, actual_elapsed_time, origin, dest, distance, COALESCE(tail_num, 'NA')
FROM flights
RIGHT JOIN hours ON tsrange(hours.hourly, hours.hourly + '1 hour') @> departure_time
WHERE tsrange('1999-01-01 00:00'::timestamp, '1999-01-01 23:59'::timestamp) @> hourly;
```



 ```
WHERE hourly BETWEEN '1999-01-01 00:00'::timestamp AND '1999-01-01 23:59'::timestamp.
```

| hourly | id | 出发时间 | 到达时间 | dep_time | arr_time | 航班号 | 实际经过时间 | 出发地 | 目的地 | 距离 | 机尾编号 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1999-01-01 00:00:00 | □ | □ | □ | □ | □ | □



```javascript
// add dots for the departures on the x-axis (timeline)
svg.selectAll("dot")
    .data(departures)
    .enter().append("circle")
    .attr("r", 3.5)
    .attr("cx", function(d) { return x(new Date(d.departure_time)); })
    .attr("cy", function(d) { return height; });
```

```javascript
// ** draw curved lines from the departure time to the arrival time
var curve = svg.selectAll("curves")
    .data(departures)
    .enter().append("path")
    .attr("d", function(d) {
        var departureTime = new Date(d.departure_time);
        var middleTime = new Date(d.departure_time);
        var arrivalTime = new Date(d.arrival_time);
        middleTime.setMinutes(departureTime.getMinutes() + d.actual_elapsed_time/2)
        return curved([
            {x: x(departureTime), y: height},
            {x: x(middleTime), y: height - 15},
            {x: x(arrivalTime), y: height},
        ])
    })
    .on("mouseover", function() { focus.style("display", null); })
    .on("mouseout", function() { focus.style("display", "none"); })
    .on("mousemove", function(d) { mousemove(d) });
```

```javascript
// ** generate the text for the mouseover tooltip
function mousemove(d) {
    var departureTime = new Date(d.departure_time);
    var x0 = x(departureTime);
    var y0 = height - 30;
    focus.attr("transform", "translate(" + x0 + "," + y0 + ")");
    focus.select("text").text(d.origin + " -> " + d.dest);
}
```

```yaml
schema_search_path: "public,reporting"
```

```ruby
class AddReportingSchema < ActiveRecord::Migration
  def up
    sql = <<-SQL
    CREATE SCHEMA IF NOT EXISTS reporting;
    GRANT ALL ON SCHEMA reporting TO postgres;
    SQL
    execute(sql)
  end

  def down
    sql = "DROP SCHEMA IF EXISTS reporting;"
    execute(sql)
  end
end
```

```ruby
config.active_record.schema_format = :sql
```

```bash
rails generate scenic:model june_departure --materialized
```

```bash
mv db/views/june_departures_v01.sql → db/views/reporting.june_departures_v01.sql
```

```sql
SELECT
    id,
    unique_carrier,
    flight_num,
    tail_num,
    origin,
    dest,
    LEAD(origin) OVER(PARTITION BY tail_num ORDER BY day_of_month, dep_time) AS next_origin,
    to_date(year || '-' || month || '-' || day_of_month, 'YYYY-MM-DD') AS dep_date,
    dep_time,
    arr_time,
    actual_elapsed_time,
    dep_delay,
    arr_delay,
    diverted
FROM departures
WHERE year = 1999
    AND month = 6
    AND cancelled = false;
```

```ruby
class CreateJuneDepartures < ActiveRecord::Migration
  def change
    create_view "reporting.june_departures", materialized: true
    add_index "reporting.june_departures", :tail_num
    add_index "reporting.june_departures", :origin
    add_index "reporting.june_departures", :dest
    add_index "reporting.june_departures", :unique_carrier
    add_index "reporting.june_departures", [:dep_date, :dep_time]
  end
end
```

```ruby
class JuneDeparture < ActiveRecord::Base
  # NOTE: if you do not specify this, the schema is still in the
  # search path, so ActiveRecord will still find the table.
  # Name collisions between schema would be a problem.
  self.table_name = "reporting.june_departures"
  def self.refresh
    Scenic.database.refresh_materialized_view(table_name)
  end
end
```

```ruby
>> JuneDeparture.first
Load (8.5ms) SELECT "reporting"."june_departures".*
FROM "reporting"."june_departures" LIMIT 1
=> #<JuneDeparture id: nil, unique_carrier: "NW", flight_num: 570,
tail_num: "A367NW", origin: "MSP", dest: "MIA", next_origin: "MIA",
dep_date: "1999-06-01", dep_time: 738, arr_time: 1202,
actual_elapsed_time: 204, dep_delay: -2, arr_delay: -6, diverted: false>
```

```ruby
class CreateUaDepartures < ActiveRecord::Migration
  def change
    create_table 'reporting.ua_departures' do |t|
      t.string :unique_carrier, limit: 8
      t.integer :flight_num
      t.string :tail_num, limit: 8
      t.string :origin, limit: 3
      t.string :dest, limit: 3
      t.date :dep_date
      t.integer :dep_time
      t.integer :arr_time
      t.integer :actual_elapsed_time
      t.integer :dep_delay
      t.integer :arr_delay
      t.boolean :diverted
      t.string :next_origin, limit: 3

      t.timestamps null: false
    end
  end
end
```

```ruby
class UaDeparture < ActiveRecord::Base
  self.table_name = "reporting.ua_departures"
end
```

```ruby
namespace :db do
  namespace :reporting do
    desc "Insert UA Departures into the reporting schema"
    task :insert_ua_departures => :environment do
      UPDATE_LIMIT = 250_000
      CONN         = ActiveRecord::Base.connection

      def timestamp
        Time.now.utc.iso8601
      end
      def batch(sql_lambda:, limit: UPDATE_LIMIT, offset: 0, count: 0)
        sql = sql_lambda.call(limit,offset)
        if (cmd_tuples = CONN.execute(sql).cmd_tuples) > 0
          count += cmd_tuples
          if count % (UPDATE_LIMIT*10) == 0
            print "\n#{timestamp} records so far: #{count} "
          else
            print "."
          end
          batch(
            :sql_lambda => sql_lambda,
            :limit      => limit,
            :offset     => offset+=limit,
            :count      => count
          )
        else
          puts "\n#{timestamp} Total records: #{count}"
        end
      end

      sql = lambda do |limit, offset|
        <<-SQL
          WITH base_query AS (
            SELECT id,
              unique_carrier,
              flight_num,
              tail_num,
              origin,
              dest,
              to_date((((year || '-'::text) || month) || '-'::text) || day_of_month, 'YYYY-MM-DD'::text) AS dep_date,
              dep_time,
              arr_time,
              actual_elapsed_time,
              dep_delay,
              arr_delay,
              diverted,
              created_at,
              updated_at
            FROM departures
            WHERE unique_carrier = 'UA'
          ), ua_departures AS (
            SELECT *,
            lead(origin) OVER (PARTITION BY tail_num ORDER BY tail_num,
            dep_date, dep_time) AS next_next_origin
            FROM base_query
          )
          INSERT INTO reporting.ua_departures
          SELECT id, unique_carrier, flight_num, tail_num,
          origin, dest, dep_date, dep_time, arr_time,
          actual_elapsed_time, dep_delay, arr_delay,
          diverted, next_origin, created_at, updated_at
          FROM ua_departures
          LIMIT ${limit} OFFSET ${offset};
        SQL
      end

      batch(:sql_lambda => sql)
    end
  end
end
```

```sql
SELECT name, default_version,installed_version
FROM pg_available_extensions
WHERE name LIKE 'postgis%';
```

| name | default_version | installed_version |
| --- | --- | --- |
| postgis | 2.2.1 | 2.2.1 |

```sql
SELECT round(CAST(ST_DistanceSphere(ST_Centroid(the_geom),
ST_GeomFromText('POINT(-73.985664 40.748441)',4326)) AS numeric),2) AS
dist_meters
```

```ruby
class AddLonLatToAirports < ActiveRecord::Migration
  def change
    add_column :airports, :lonlat, :st_point, :geographic => true
    add_index :airports, :lonlat, :using => :gist
  end
end
```

```ruby
module Factories
  GEO = RGeo::Geographic.spherical_factory(:srid => 4326)
end

before_create :set_lonlat

private
def set_lonlat
  self.lonlat = Factories::GEO.point(longitude, latitude)
end
```

```ruby
class Airport < ActiveRecord::Base
  module Factories
    GEO = RGeo::Geographic.spherical_factory(:srid => 4326)
  end
  before_create :set_lonlat

  def longitude
    long
  end
  def latitude
    lat
  end
  def lonlat
    Factories::GEO.point(longitude, latitude)
  end

  private
  def set_lonlat
    self.lonlat = Factories::GEO.point(longitude, latitude)
  end
end
```

```ruby
sfo = Airport.find_by(:iata => "SFO")
lga = Airport.find_by(:iata => "LGA")
distance_meters = sfo.lonlat.distance(lga.lonlat)
distance_miles = distance_meters * 0.000621371
=> 2575.967196532552024
```

```sql
SELECT ST_DistanceSphere(
  ST_GeomFromText('POINT(-122.3748433 37.61900194)',4326), -- SFO
  ST_GeomFromText('POINT(-73.87260917 40.77724306)',4326)  -- LGA
)::NUMERIC * 0.000621371 AS dist_miles
```

```bash
curl -o tmp/airportx010g.shp.tgz http://dds.cr.usgs.gov/pub/data/nationalatlas/airprtx010g.shp_nt00822.tar.gz
cd tmp
tar xzvf airportx010g.shp.tgz
rm airportx010g.shp.tgz
```

```
CREATE SCHEMA shapefiles
AUTHORIZATION barrettclark; -- 替换为你的数据库用户名

shp2pgsql -s 4326 tmp/airprtx010g.shp.shp shapefiles.airports | psql -h localhost -d departures_development -U barrettclark

SELECT a1.iata, a1.state, a2.iata, a2.state
FROM airports a1
RIGHT OUTER JOIN shapefiles.airports a2 on a1.iata = a2.iata
WHERE a2.iata <> 'NONE' AND cntl_twr = 'Y'
ORDER BY a1.iata, a2.iata;

class AirportsUpsert < ActiveRecord::Migration
  def up
    sql = <<-SQL.strip_heredoc
      -- 首先从 shapefile 中定义我们可能需要插入的机场数据
      WITH shapefile_airports AS (
        SELECT iata, airpt_name, city, state, 'USA',
          latitude, longitude, NOW(), NOW()
        FROM shapefiles.airports
        WHERE iata <> 'NONE' AND cntl_twr = 'Y'
      )
      -- INSERT INTO SELECT FROM 查询
      INSERT INTO airports (
        iata, airport, city, state, country,
        lat, long, created_at, updated_at
      )
      SELECT * FROM shapefile_airports
      -- UPSERT（更新插入）!!
      ON CONFLICT (iata) DO UPDATE SET
        lat=EXCLUDED.lat,
        long=EXCLUDED.long,
        updated_at=NOW();
    SQL
    connection.execute(sql)
  end

  def down
    raise ActiveRecord::IrreversibleMigration
  end
end

-- 首先从 shapefile 中定义我们可能需要插入的机场数据
WITH shapefile_airports AS (
  SELECT iata, airpt_name, city, state, 'USA',
    latitude, longitude, NOW(), NOW()
  FROM shapefiles.airports
  WHERE iata <> 'NONE' AND cntl_twr = 'Y'
)
-- INSERT INTO SELECT FROM 查询
INSERT INTO airports (
  iata, airport, city, state, country,
  lat, long, created_at, updated_at
)
(
  SELECT * FROM shapefile_airports
  -- 过滤已存在的记录
  WHERE NOT EXISTS (
    SELECT 1
    FROM airports
    WHERE airports.iata = shapefile_airports.iata
  )
)

# SELECT COUNT(*) FROM airports WHERE created_at <> updated_at;
count
-------
  431
(1 row)

class UpdateAirportLonLat < ActiveRecord::Migration
  def up
    sql = <<-SQL.strip_heredoc
      UPDATE airports
      SET lonlat = ST_GeomFromText('POINT(' || long || ' ' || lat || ')',4326)
      WHERE lonlat IS NULL;
    SQL
    connection.execute(sql)
  end

  def down
    raise ActiveRecord::IrreversibleMigration
  end
end

<!DOCTYPE html>
<html>
<head>
  <title>NOAA 天气数据</title>
  <%= stylesheet_link_tag    'application', media: 'all', 'data-turbolinks-track' => true %>
  <%= javascript_include_tag "https://api.tiles.mapbox.com/mapbox.js/v2.2.4/mapbox.js" %>
  <%= stylesheet_link_tag "https://api.tiles.mapbox.com/mapbox.js/v2.2.4/mapbox.css" %>
  <%= javascript_include_tag 'application', 'data-turbolinks-track' => true %>
  <%= csrf_meta_tags %>
</head>
<body data-mapbox-token="<%= ENV['MAPBOX_TOKEN'] %>">

<%= yield %>

</body>
</html>

class MapController < ApplicationController
  layout "map"

  def index; end
  def map_data
    sql = <<-SQL.strip_heredoc
      SELECT *
      FROM weather_stations
      WHERE station_id IN (
        SELECT DISTINCT station
        FROM weather_readings
        WHERE reading_date < '1837-01-01'
          AND reading_type IN ('TMAX', ' Trang')
      )
    SQL
    @stations = ActiveRecord::Base.connection.execute(sql)
  end
end

get 'map/map_data', :defaults => { :format => 'json' }

<script>
$(document).on('ready page:load', function(event) {
  // 对 body 应用非幂等的变换操作
  makeMap();
});
</script>

<!-- 一张地图将在这里神奇地出现 -->
<div id="map"></div>

json.type "FeatureCollection"
json.features @stations do |station|
    json.type "Feature"
    json.properties do
        json.set! "marker-color", "#9932CC"
        json.set! "marker-symbol", "circle"
        json.set! "marker-size", "small"
        json.title "#{station['station_id']} (#{station['name']})"
    end
    json.geometry do
        json.type "Point"
        json.coordinates [station['longitude'], station['latitude']]
    end
end

{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "properties": {
        "marker-color": "#9932CC",
        "marker-symbol": "circle",
        "marker-size": "small",
        "title": "GM000004204 (JENA STERNWARTE)"
      },
      "geometry": {
        "type": "Point",
        "coordinates": [
          "11.5842",
          "50.9267"
        ]
      }
    }
  ]
}

// 初始化地图，设置中心点和缩放级别
L.mapbox.accessToken = $('body').data('mapboxToken');
var map = L.mapbox.map('map', 'mapbox.streets')
    .setView([39.045753, -76.641273], 9);

// 使用 map_data GeoJSON 创建要素图层
var featureLayer = L.mapbox.featureLayer()
    .loadURL('/map/map_data.json')
    .addTo(map);

// featureLayer.getBounds() 返回最远标记的边界角点。
// map.fitBounds() 确保地图包含这些标记。
featureLayer.on('ready', function(e) {
    map.fitBounds(featureLayer.getBounds());
});

`@airports = Airport.where(:state => "CA").where("iata !~ '[0-9]'")`

json.type "FeatureCollection"
json.features @airports do |airport|
    json.type "Feature"
    json.properties do
        json.set! "marker-color", "#9932CC"
        json.set! "marker-symbol", "circle"
        json.set! "marker-size", "small"
    end
    json.title "#{airport.airport.squish} (#{airport.iata})"
    json.geometry do
        json.type "Point"
        json.coordinates [airport.longitude, airport.latitude]
    end
end

<%= javascript_include_tag 'https://api.mapbox.com/mapbox.js/plugins/leaflet-markercluster/v0.4.0/leaflet.markercluster.js' %>
<%= stylesheet_link_tag 'https://api.mapbox.com/mapbox.js/plugins/leaflet-markercluster/v0.4.0/MarkerCluster.css' %>
<%= stylesheet_link_tag 'https://api.mapbox.com/mapbox.js/plugins/leaflet-markercluster/v0.4.0/MarkerCluster.Default.css' %>

function makeMap() {
  // 初始化地图，设置中心点和缩放级别
  L.mapbox.accessToken = $('body').data('mapboxToken');
  var map = L.mapbox.map('map', 'mapbox.streets')
    .setView([39.045753, -76.641273], 9);

  L.mapbox.featureLayer('/airports/map_data.json').on('ready', function(e) {
    var clusterGroup = new L.MarkerClusterGroup({
      maxClusterRadius: 35
    });
    e.target.eachLayer(function(layer) {
      clusterGroup.addLayer(layer);
    });
    map.addLayer(clusterGroup);

    map.fitBounds(clusterGroup.getBounds());
  });
}

<% javascript_include_tag "https://api.mapbox.com/mapbox.js/plugins/arc.js/v0.1.0/arc.js" %>

// 在 BLH 和 CEC 之间添加弧线
, blh = { x: -114.7168764, y: 33.61916278 }
, cec = { x: -124.23365333, y: 41.78015722 }
, generator = new Arc.GreatCircle(blh, cec, { name: 'BLH to CEC' })
, line = generator.Arc(100, { offset: 10 });
L.geoJson(line.json()).addTo(map);

unzip zcta2010.zip -d tmp/maryland

shp2pgsql -s 4326 -d \
  tmp/maryland/zipcodes.shp \
  zipcodes | psql -h localhost \
  -d residential_sales_development -U barrettclark

bundle exec rake db:structure.dump

rails g model zipcode --skip-migration

Zipcode.find_by(:zcta5ce10 => "21529").geom.centroid

#<Geo::Geos::CAPointImpl:0x3fbfcf965e64 "POINT (-78.76859885632825 39.706068328507996)">

rails g controller map --skip-helper

def index; end
def map_data
  @zipcodes = SalesFigure.zipcode_data
end

get 'map/index'
get 'map/map_data', :defaults => { :format => 'json' }

<%= javascript_include_tag "https://api.tiles.mapbox.com/mapbox.js/v2.2.4/mapbox.js" %>
<%= stylesheet_link_tag "https://api.tiles.mapbox.com/mapbox.js/v2.2.4/mapbox.css" %>
```



```html
<body data-mapbox-token="<%= ENV['MAPBOX_TOKEN'] %>">
```

```javascript
$(document).on('ready page:load', function(event) {
  // 对 body 应用非幂等变换
  makeMap();
});
```

```html
<!-- 地图将神奇地出现在这里 -->
<div id="map"></div>
```

css
```css
body {
  margin: 0;
  padding: 0;
}
#map {
  position: absolute;
  top: 0;
  bottom: 0;
  width: 100%;
  height: 600px;
}
.map-legend ul {
  list-style: none;
  padding-left: 0;
}
.map-legend .swatch {
  width: 20px;
  height: 20px;
  float: left;
  margin-right: 10px;
}
.leaflet-popup-close-button {
  display: none;
}
.leaflet-popup-content-wrapper {
  pointer-events: none;
}
```

javascript
```javascript
function initializeMap() {

    // 在 "map" div 上初始化地图，并设定中心点和缩放级别
    L.mapbox.accessToken = $('body').data('mapboxToken');
    var map = L.mapbox.map('map', 'mapbox.streets')
        .setView([39.045753, -76.641273], 9);

    var featureLayer = L.mapbox.featureLayer()
        .loadURL('/map/map_data.json')
        .addTo(map);

    // featureLayer.getBounds() 返回最外围标记的边界。
    // map.fitBounds() 确保地图包含这些区域。
    featureLayer.on('ready', function(e) {
        map.fitBounds(featureLayer.getBounds());
    });
}
```

ruby
```ruby
def self.zipcode_data
  sql = <<-SQL
    SELECT sales.id, sales.zipcode, sales.jurisdiction,
      sales.total_sales, sales.median_value, z.gid, z.statefp10,
      z.zcta5ce10, z.geoid10, z.classfp10, z.mtfcc10, z.funcstat10,
      ST_AsGeoJSON(z.geom)::JSON AS geometry
    FROM sales_figures sales
    JOIN zipcodes z ON sales.zipcode = z.zcta5ce10
  SQL
  connection.execute(sql)
end
```

```ruby
has_many :zipcodes, :primary_key => :zipcode, :foreign_key => :zcta5ce10
```

```ruby
belongs_to :sales_figure, :primary_key => :zipcode, :foreign_key => :zcta5ce10
```

ruby
```ruby
json.type "FeatureCollection"
json.features @zipcodes do |zipcode|
  json.type "Feature"
  json.id Integer(zipcode["id"])
  json.properties do
    json.zipcode zipcode["zipcode"]
    json.county zipcode["jurisdiction"]
    json.total_sales Integer(zipcode["total_sales"])
    json.median_value Integer(zipcode["median_value"])
  end
  json.geometry JSON.parse(zipcode["geometry"])
end
```

javascript
```javascript
// 在 "map" div 上初始化地图，并设定中心点和缩放级别
L.mapbox.accessToken = $('body').data('mapboxToken');
var map = L.mapbox.map('map', 'mapbox.streets')
  .setView([39.045753, -76.641273], 9);

var featureLayer = L.mapbox.featureLayer()
  .loadURL('/map/map_data.json')
  .addTo(map);

var getStyle = function(feature) {
  return {
    weight: 2,
    opacity: 0.1,
    color: 'black',
    fillOpacity: 0.7,
    fillColor: getColor(feature.properties.median_value)
  };
}

var getColor = function(value) {
  return value > 750000 ? "#8c2d04" :
         value > 500000 ? "#cc4c02" :
         value > 400000 ? "#ec7014" :
         value > 300000 ? "#fe9929" :
         value > 200000 ? "#fec44f" :
         value > 100000 ? "#fee391" :
         value > 50000  ? "#fff7bc" :
                         "#ffffe5"
};

// featureLayer.getBounds() 返回最外围标记的边界。
// map.fitBounds() 确保地图包含这些区域。
featureLayer.on('ready', function(e) {
  featureLayer.eachLayer(function(layer) {
    var medianValue = layer.feature.properties.median_value;
    layer.setStyle(getStyle(layer.feature));
  });
  map.fitBounds(featureLayer.getBounds());
});
```

```javascript
function makeMap() {
  // 在 "map" div 上初始化地图，并设定中心点和缩放级别
  L.mapbox.accessToken = $('body').data('mapboxToken');
  var map = L.mapbox.map('map', 'mapbox.streets')
    .setView([39.045753, -76.641273], 9);

  var featureLayer = L.mapbox.featureLayer()
    .loadURL('/map/map_data.json')
    .addTo(map);

  var popup = new L.Popup({ autoPan: false  });
  var closeTooltip;
  var zoomToFeature = function(e) {
    map.fitBounds(e.target.getBounds());
  }
  var mousemove = function(e) {
    var layer = e.target;

    popup.setLatLng(e.latlng);
    popup.setContent('<div class="marker-title">Zipcode: ' +
      layer.feature.properties.zipcode + '</div>' +
      'Median value: $' + layer.feature.properties.median_value);

    if (!popup._map) popup.openOn(map);
    window.clearTimeout(closeTooltip);

    // 高亮要素
    layer.setStyle({
      weight: 3,
      opacity: 0.3,
      fillOpacity: 0.9
    });

    if (!L.Browser.ie && !L.Browser.opera) {
      layer.bringToFront();
    }
}

var mouseout = function(e) {
  var layer = e.target;
  layer.setStyle(getStyle(layer.feature));
  closeTooltip = window.setTimeout(function() {
    map.closePopup();
  }, 100);
}

var getStyle = function(feature) {
  return {
    weight: 2,
    opacity: 0.1,
    color: 'black',
    fillOpacity: 0.7,
    fillColor: getColor(feature.properties.median_value)
  };
}

var getColor = function(value) {
    return value > 750000 ? "#8c2d04" :
           value > 500000 ? "#cc4c02" :
           value > 400000 ? "#ec7014" :
           value > 300000 ? "#fe9929" :
           value > 200000 ? "#fec44f" :
           value > 100000 ? "#fee391" :
           value >  50000 ? "#fff7bc" :
                          "#ffffe5";
};

function getLegendHTML() {
    var grades = [0, 50000, 100000, 200000, 300000, 400000, 500000, 750000],
        labels = [],
        from, to;

    for (var i = 0; i < grades.length; i++) {
        from = grades[i];
        to = grades[i + 1];

        labels.push(
            '<li><span class="swatch" style="background:' + getColor(from + 1) + '"></span> ' +
            '$' + from + (to ? '&ndash;$' + to : '+')) + '</li>';
    }

    return '<span>中位数 (Median Value)</span><ul>' + labels.join('') + '</ul>';
}

// featureLayer.getBounds() 返回最外围标记的边界。
// map.fitBounds() 确保地图包含这些区域。
featureLayer.on('ready', function(e) {
  featureLayer.eachLayer(function(layer) {
    var medianValue = layer.feature.properties.median_value;
    layer.on({
      mousemove: mousemove,
      mouseout: mouseout,
      click: zoomToFeature
    });
    layer.setStyle(getStyle(layer.feature));
  });
  map.legendControl.addLegend(getLegendHTML());
  map.fitBounds(featureLayer.getBounds());
});
}
```

css
```css
.map-legend ul {
  list-style: none;
  padding-left: 0;
}

.map-legend .swatch {
  width: 20px;
  height: 20px;
  float: left;
  margin-right: 10px;
}

.leaflet-popup-close-button {
  display: none;
}

.leaflet-popup-content-wrapper {
  pointer-events: none;
}
```

```javascript
map.fitBounds(featureLayer.getBounds())
```

sql
```sql
SELECT zcta5ce10,
ST_AsText(ST_Envelope(geom)) AS bbox_wkt
FROM zipcodes
LIMIT 1;
```

| zcta5ce10 | bbox_wkt |
|---|---|
| 21529 | POLYGON((-78.789527 39.67800499999998, -78.789527 39.72301699999998, -78.742523 39.72301699999998, -78.742523 39.67800499999998, -78.789527 39.67800499999998)) |

(1 行)

```ruby
>> zipcode = Zipcode.first; nil
  Zipcode Load (0.8ms)  SELECT  "zipcodes".* FROM "zipcodes"  ORDER BY "zipcodes"."gid" ASC LIMIT 1
=> nil
>> zipcode.geom.envelope
=> #<RGeo::Geos::CAPIPolygonImpl:0x3fd4ff8c5adc "POLYGON ((-78.789527 39.67800499999982, -78.74252300000002 39.67800499999982, -78.74252300000002 39.723016999999982, -78.789527 39.723016999999982, -78.789527 39.67800499999982))">
```

sql
```sql
-- @ 表示包含于 (contained by)
SELECT zcta5ce10
FROM zipcodes
WHERE geom @
 ST_Envelope('POLYGON ((
  -78.789527 39.678004999999982,
  -78.742523000000002 39.678004999999982,
  -78.742523000000002 39.723016999999982,
  -78.789527 39.723016999999982,
  -78.789527 39.678004999999982))'::geometry);
```

| zcta5ce10 |
|---|
| 21529 |

(1 行)

```sql
-- && 表示相交 (intersects)
SELECT zcta5ce10
FROM zipcodes
WHERE geom &&
ST_Envelope('POLYGON ((
-78.789527 39.678004999999982,
-78.74252300000002 39.678004999999982,
-78.74252300000002 39.723016999999982,
-78.789527 39.723016999999982,
-78.789527 39.678004999999982))'::geometry);
```

| zcta5ce10 |
|---|
| 21529 |
| 21502 |
| 21524 |

(3 行)



## SQL查询与空间分析

### 查询与数据操作

```sql
SELECT "zipcodes".* FROM "zipcodes" ORDER BY "zipcodes"."gid" ASC LIMIT 1
```

```sql
SELECT "zipcodes".* FROM "zipcodes" WHERE (geom && '0020000003000010e600000001000000005c053b2879c4113c74043d6c8d02ac309c053af857f3061c94043dc8d02ac309c053af857f3061c94043dc8bd230b9c3b2879c4113c74043dc8bd230b9c3b2879c4113c74043d6c8de2ac309')
```

```sql
SELECT "zipcodes".* FROM "zipcodes" WHERE (geom @ '0020000003000010e60000000100000005c053b2879c4113c74043d6c8de2ac309c053af857f3061c94043d6c8de2ac309c053af857f3061c94043dc8bd230b9c3c053b2879c4113c74043dc8bd230b9c3c053b2879c4113c74043d6c8de2ac309')
```

### 更新与空间计算

```sql
UPDATE airports
SET lonlat = ST_GeomFromText('POINT(' || long || ' ' || lat || ')',4326)
WHERE lonlat IS NULL;
```

```sql
SELECT ST_Distance(
  lonlat,
  ST_GeomFromText('POINT(-122.3748433 37.61900194)',4326)
) AS distance_meters, id, iata, airport, city, state, country
FROM airports
WHERE ST_DWithin(
  lonlat,
  ST_GeomFromText('POINT(-122.3748433 37.61900194)',4326),
  200 * 1609.34
)
ORDER BY 1
LIMIT 3;
```

| distance_meters | id | iata | airport | city | state | country |
|---|---|---|---|---|---|---|
| 5.22691384 | 2935 | SFO | 旧金山国际机场 | 旧金山 | CA | 美国 |
| 16144.85676752 | 1689 | HAF | 半月湾机场 | 半月湾 | CA | 美国 |
| 16248.23050337 | 3007 | SQL | 圣卡洛斯机场 | 圣卡洛斯 | CA | 美国 |
| (3 行) | | | | | | |

### 范围查询作用域

```ruby
scope :close_to, -> (lon, lat, distance_in_meters = 200 * 1609.34) {
  select(sanitize_sql_array([%{
    ST_Distance(
      lonlat,
      ST_GeomFromText('POINT(?)',4326)
    ) AS distance_meters,
    *
  }, lon, lat])).
  where( [%{
    ST_DWithin(
      lonlat,
      ST_GeographyFromText('SRID=4326;POINT(?)'),
      ?
    )
  }, lon, lat, distance_in_meters]).
  order("1")
}
```

### 使用查询

```ruby
sfo = Airport.find_by(:iata => "SFO")
airports = Airport.close_to(sfo.long, sfo.lat).limit(3)
```

```ruby
airports.map(&:distance_meters)
# => [5.22691384, 16139.66651997, 16248.55195813]
```

### 距离计算比较

```sql
SELECT
  'SFO' AS origin,
  'SFO' AS destination,
  ST_DistanceSpheroid(
    lonlat::geometry,
    ST_GeomFromText('POINT(-122.3748433 37.61900194)',4326),
    'SPHEROID["WGS 84",6378137,298.257223563]'
  )::numeric AS dist_meters_spheroid,
  ST_DistanceSphere(
    lonlat::geometry,
    ST_GeomFromText('POINT(-122.3748433 37.61900194)',4326)
  )::numeric AS dist_meters_sphere,
  ST_Distance(
    lonlat,
    ST_GeomFromText('POINT(-122.3748433 37.61900194)',4326)
  )::numeric AS dist_meters
FROM airports
ORDER BY 3, 4, 5;
```

| origin | destination | dist_meters_spheroid | dist_meters_sphere | dist_meters |
|---|---|---|---|---|
| SFO | SFO | 0 | 0 | 0 |
| HAF | SFO | 16144.8567675205 | 16142.42401246 | 16144.85676752 |
| SQL | SFO | 16248.2305033691 | 16246.67141856 | 16248.23050337 |
| OAK | SFO | 17714.1248877347 | 17702.88462401 | 17714.12488773 |
| HWD | SFO | 22723.9299351756 | 22673.89418423 | 22723.92993518 |
| ... | | | | |
| X67 | SFO | 5997749.13498262 | 5990953.06645244 | 5997749.13498262 |
| SPN | SFO | 9181695.29244502 | 9169310.18933521 | 9181695.29244502 |
| YAP | SFO | 10199502.8283456 | 10188195.2826943 | 10199502.8283456 |
| ROR | SFO | 10653566.2887779 | 10642652.2232187 | 10653566.2887779 |
| ROP | SFO | 12691125.3698576 | 12674444.9697885 | 12691125.3698576 |

## 环境配置与开发设置

### Ruby与环境配置

```bash
echo 2.2.3 > .ruby-version
gem install bundler --no-rdoc --no-ri
rvm gemset create APPNAME
rvm gemset use APPNAME
gem install rails --no-rdoc --no-ri
```

```bash
rails new APPNAME --skip-bundle -d postgresql
echo 2.2.3 > APPNAME/.ruby-version
echo APPNAME > APPNAME/.ruby-gemset
cd APPNAME
git init
git add . && git commit -am'Initial commit'
```

### Puma配置

```ruby
workers Integer(ENV['WEB_CONCURRENCY'] || 2)
threads_count = Integer(ENV['MAX_THREADS'] || 5)
threads threads_count, threads_count
```

```ruby
preload_app!
```

```ruby
rackup DefaultRackup
port ENV['PORT'] || 3000
environment ENV['RACK_ENV'] || 'development'
```

```ruby
on_worker_boot do
  ActiveRecord::Base.establish_connection
end
```

### 日志配置

```ruby
# LogRage
config.lograge.enabled = true
config.lograge.custom_options = lambda do |event|
  params = event.payload[:params].reject do |k|
    ['controller', 'action', 'format'].include? k
  end

  {
    :params => params,
    :time   => event.time.xmlschema
  }
end
```

### 数据库配置

```yaml
adapter: postgresql
encoding: unicode
pool: <%= ENV["DB_POOL"] || ENV['MAX_THREADS'] || 5 %>
host: <%= ENV["POSTGRES_HOST"] || "localhost" %>

username: <%= ENV["POSTGRES_USER"] || "developer" %>
password: <%= ENV["POSTGRES_PASSWORD"] || "password" %>
```

```yaml
development:
  <<: *default
  database: maryland_residential_sales_development
```

```yaml
test:
  <<: *default
  database: maryland_residential_sales_test
```

```yaml
production:
  <<: *default
  database: maryland_residential_sales_production
```

### 初始化设置

```bash
bundle install
bundle exec rake db:create db:migrate
git add .
git commit -am'Initial setup complete'
```

### 数据库操作

```bash
psql -U developer -d someapp_development -h localhost -p 5432 -W
```

```sql
COPY states FROM '/usr/local/states.csv' DELIMITER ',' CSV HEADER;
```

```bash
PGPASSWORD=SEKRET psql -h 111.222.333.444 \
-U developer \
-d awesome_production \
-c "\copy states FROM 'states.csv' WITH CSV HEADER;"
```

```bash
pg_restore --verbose --clean --no-acl --no-owner \
  -h 222.333.444.555 -U developer -d app_production \
  -p 34567 ./latest.dump
```

### Heroku数据库管理Rake任务

```ruby
namespace :db do
  namespace :heroku do
    desc "capture DB Backup"
    task :capture_backup => :environment do
      if Rails.env == 'development'
        Bundler.with_clean_env do
          config = Rails.configuration.database_configuration[Rails.env]
          system "heroku pg:backups capture"
        end
      end
    end

    desc "Pull DB Backup"
    task :download_backup => :capture_backup do
      if Rails.env == 'development'
        Bundler.with_clean_env do
          config = Rails.configuration.database_configuration[Rails.env]
          system "curl -o latest.dump 'heroku pg:backups public-url'"
        end
      end
    end

    desc "Load the PROD database from Heroku to the local dev database"
    task :load => :download_backup do
      if Rails.env == 'development'
        Bundler.with_clean_env do
          config = Rails.configuration.database_configuration[Rails.env]
          system <<-CMD
            pg_restore --verbose --clean --no-acl --no-owner -h localhost \
              -U #{config["username"]} -d #{config["database"]} latest.dump
            rm -rf latest.dump
          CMD
        end
      end
    end
  end
end
```

### 查询计划分析

```sql
EXPLAIN ANALYZE
SELECT SUM(total_sales) AS sum_total_sales, jurisdictions
FROM maryland_residential_sales_figures
GROUP BY jurisdictions
```

**查询计划 (QUERY PLAN)**

```
--------------------------------------------------------------------------------
HashAggregate (cost=16.07..16.30 rows=24 width=14)
  -> (actual time=1.070..1.086 rows=24 loops=1)
     Group Key: jurisdictions
     -> Seq Scan on maryland_residential_sales_figures
        (cost=0.00..13.71 rows=471 width=14) (actual time=0.064..0.256 rows=471 loops=1)
Planning time: 0.190 ms
Execution time: 1.224 ms
(5 rows)
```

```sql
CREATE DATABASE join_examples;
\connect join_examples;
```

```sql
CREATE TABLE t1 (num int, name char(1));
INSERT INTO t1 VALUES (1, 'a'), (2, 'b'), (3, 'c');
```

```sql
CREATE TABLE t2 (num int, value char(3));
INSERT INTO t2 VALUES (1, 'xxx'), (3, 'yyy'), (5, 'zzz');
```

```sql
join_examples=# SELECT * FROM t1 INNER JOIN t2 USING (num);
```
| num | name | value |
| :--- | :--- | :--- |
| 1 | a | xxx |
| 3 | c | yyy |
(2 行)

```sql
SELECT * FROM t1 JOIN t2 on t1.num = t2.num;
```

```sql
join_examples=# SELECT * FROM t1 LEFT JOIN t2 ON t1.num = t2.num;
```
| num | name | num | value |
| :--- | :--- | :--- | :--- |
| 1 | a | 1 | xxx |
| 2 | b | | |
| 3 | c | 3 | yyy |
(3 行)

```sql
join_examples=# SELECT * FROM t1 RIGHT JOIN t2 ON t1.num = t2.num;
```
| num | name | num | value |
| :--- | :--- | :--- | :--- |
| 1 | a | 1 | xxx |
| 3 | c | 3 | yyy |
| | | 5 | zzz |
(3 行)

```sql
join_examples=# SELECT * FROM t1 FULL JOIN t2 ON t1.num = t2.num;
```
| num | name | num | value |
| :--- | :--- | :--- | :--- |
| 1 | a | 1 | xxx |
| 2 | b | | |
| 3 | c | 3 | yyy |
| | | 5 | zzz |
(4 行)

```sql
join_examples=# SELECT * FROM t1 CROSS JOIN t2;
```
| num | name | num | value |
| :--- | :--- | :--- | :--- |
| 1 | a | 1 | xxx |
| 1 | a | 3 | yyy |
| 1 | a | 5 | zzz |
| 2 | b | 1 | xxx |
| 2 | b | 3 | yyy |
| 2 | b | 5 | zzz |
| 3 | c | 1 | xxx |
| 3 | c | 3 | yyy |
| 3 | c | 5 | zzz |
(9 行)

```sql
join_examples=# SELECT * FROM t2 JOIN t2 t2a USING (value);
```
| value | num | num |
| :--- | :--- | :--- |
| xxx | 1 | 1 |
| yyy | 3 | 3 |
| zzz | 5 | 5 |
(3 行)
