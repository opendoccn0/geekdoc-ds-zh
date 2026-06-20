
![](img/cover-image)

![Images](img/9780135438046.jpg)

# Excel 中的 Python

解锁强大的数据分析与自动化解决方案

利亚姆·巴斯蒂克

凯瑟琳·纽伊特

![Images](img/pub.jpg)

**Excel 中的 Python：解锁强大的数据分析与自动化解决方案**

经微软公司授权出版：培生教育集团

版权所有 © 2026 培生教育集团

新泽西州霍博肯市

保留所有权利。本出版物受版权保护，未经出版商事先许可，禁止任何形式的复制、存储于检索系统或以任何方式或任何手段（电子、机械、影印、录音或类似方式）进行传播。有关许可、申请表以及培生教育全球权利与许可部门内适当联系人的信息，请访问 [www.pearson.com/global-permission-granting.xhtml](http://www.pearson.com/global-permission-granting.xhtml)。

对于使用本文所含信息所引起的任何专利责任，本书概不承担。尽管在本书的编写过程中已采取一切预防措施，但出版商和作者对任何错误或遗漏不承担责任。对于因使用本文所含信息而造成的任何损失或损害，亦不承担任何责任。

ISBN-13: 978-0-13-543797-1

ISBN-10: 0-13-543797-0

美国国会图书馆控制号：存档

`$PrintCode`

## 商标

微软以及 [www.microsoft.com](http://www.microsoft.com) “商标”网页上列出的商标是微软公司集团的商标。所有其他商标均为其各自所有者的财产。

## 警告与免责声明

我们已尽一切努力确保本书尽可能完整和准确，但不提供任何明示或暗示的保证。所提供的信息按“原样”提供。作者、出版商和微软公司对因本书所含信息或因使用随附程序而引起的任何损失或损害，对任何个人或实体均不承担任何责任。

## 致谢

主编

朱莉·菲弗

产品经理

洛雷塔·耶茨

组稿编辑

舒拉夫·博斯

开发编辑

基蒂·威尔逊

执行编辑

桑德拉·施罗德

高级项目编辑

特蕾西·克鲁姆

文字编辑

丹·福斯特

索引编制

瓦莱丽·海恩斯·佩里

校对

金·温普塞特

技术编辑

欧文·奥杰

封面设计

Twist Creative, Seattle

封面插图

[stock.metket.com](http://stock.metket.com)/[stock.adobe.com](http://stock.adobe.com)

排版

丹妮尔·福斯特

图表

01-01, 01-02, 03-01 /

Python 软件基金会

## 献词

*献给我长期受苦的妻子南希和我的小怪物莱拉，感谢你们在我假装写这本书时给予的支持。这又是一本你们永远不会读的书！*

*自从莱拉出生以来，我让我的女儿在每本书中都加上她的至理名言（字面意思，从摇篮到巨著）：“爸爸，版税够再给我买一把吉他吗？”*

–利亚姆

*献给我的家人，特别是我的女儿们，感谢她们如此耐心地玩“猜猜我今天写了多少页？”的游戏。*

–凯瑟琳

## 内容概览

1.  *致谢*

2.  *关于作者*

3.  *引言*

4.  第 1 章 Python 与 Excel 中的 Python 简介

5.  第 2 章 了解 Excel 中的 Python

6.  第 3 章 使用 Python 库

7.  第 4 章 使用 Python 编辑器

8.  第 5 章 AI 与 Copilot 简介

9.  第 6 章 在 Excel 中将 Copilot 与 Python 结合使用

10.  第 7 章 在 Excel 中将 Copilot、Power Query 与 Python 结合使用

11.  结语

12.  *索引*

## 目录

1.  *致谢*

2.  *关于作者*

3.  *引言*

4.  第 1 章 Python 与 Excel 中的 Python 简介

    1.  Python 的历史与关键特性

        1.  欣赏 Python 的关键特性

    2.  使用 Excel 进行数据分析

    3.  集成 Python 与 Excel

        1.  初体验 Copilot

    4.  小结

5.  第 2 章 了解 Excel 中的 Python

    1.  访问 Excel 中的 Python

        1.  使用标准版 Excel 中的 Python

        2.  升级到 Excel 中的 Python 附加许可证

        3.  解读标准 Excel 中的 Python 许可证消息

    2.  Excel 中的 Python 入门

        1.  单击“插入 Python”按钮

        2.  直接在单元格中输入 Python

        3.  使用 Python 编辑器

    3.  在 Excel 中输入 Python 代码

        1.  尝试一个示例：“Hello World”

        2.  使用注释

        3.  初步了解 Excel 中的 Python 错误

        4.  了解变量

        5.  理解计算顺序

        6.  输入列表

    4.  预加载 Python 库快速预览

    5.  使用 NumPy 库定义数组

        1.  在 Python 中添加换行符

        2.  查看数组属性

        3.  尝试数组示例

    6.  访问 Excel 实体

        1.  使用 Python `xl()` 函数提取 Excel 数据

        2.  处理单元格

        3.  解决 Excel 实体挑战

    7.  了解 Excel 中的 Python 错误代码

        1.  `#PYTHON!`

        2.  `#BLOCKED!`

        3.  `#BUSY!`

        4.  `#CALC!`

        5.  `#CONNECT!`

        6.  `#SPILL!`

        7.  `#TIMEOUT!`

        8.  `#UNKNOWN!`

        9.  `#FIELD!`

    8.  使用 Python 对象进阶

        1.  重温变量

        2.  在字符串中存储数据

        3.  使用数字类型存储数字

        4.  使用布尔值表示 `True/False` 值

        5.  使用索引提取部分字符串

        6.  存储和使用日期

        7.  创建和使用字典

        8.  使用元组防止意外

        9.  使用集合查找列表中的唯一值

        10.  使用循环计数

        11.  创建自己的 Python 函数

    9.  小结

6.  第 3 章 使用 Python 库




## 第 3 章 Excel 中的 Python

1.  什么是 Python 库？

2.  使用 Excel 中 Python 的预加载库

    1.  pandas

    2.  NumPy

    3.  Matplotlib

    4.  seaborn

    5.  statsmodels

3.  微软推荐的 Python 库

4.  总结

## 第 4 章 使用 Python 编辑器

1.  Python 编辑器简史

2.  使用 Python 编辑器

    1.  认识 Python 编辑器

    2.  探索 Python 编辑器的显示选项

    3.  在 Python 编辑器中输入代码

    4.  使用 Python 编辑器功能创建代码

3.  总结

## 第 5 章 AI 与 Copilot 简介

1.  了解 AI 如何帮助你

2.  探索 AI 的演变

3.  理解 AI 的类型

    1.  弱人工智能

    2.  强人工智能

    3.  判别式、预测式和生成式 AI

    4.  聊天机器人

4.  认识 Microsoft Copilot

    1.  在 Excel 中启用 Copilot

    2.  借助 Copilot 探索数据

5.  使用 Copilot 辅助业务任务

    1.  使用 Copilot 为财务报告创建可视化

    2.  使用 Copilot 跟踪项目

    3.  使用 Copilot 辅助决策

6.  总结

## 第 6 章 在 Excel 中结合使用 Copilot 与 Python

1.  将 Excel 中的 Python 与 Copilot 结合

2.  使用 Copilot 和 Excel 中的 Python 执行高级分析

    1.  从 Copilot 高级分析中获得最佳结果

    2.  使用 Copilot 高级分析的快速模式

    3.  使用 Copilot 高级分析的深度思考模式

3.  根据计划与实际销售额计算预测

    1.  移动 Copilot 生成的 Python 洞察

    2.  使用 Copilot 修改结果

4.  使用汽车销售数据获取洞察并创建仪表板

    1.  向 Copilot 询问数据概览

    2.  格式化列名

    3.  探究数据关系

5.  总结

## 第 7 章 在 Excel 中结合使用 Copilot、Power Query 与 Python

1.  尝试在 Excel 的 Python 中使用外部数据

2.  认识 Power Query

    1.  允许 Power Query 为你执行转换

    2.  使用“视图”选项卡检查数据质量

    3.  检测并修复错误

    4.  为 Excel 中的 Python 准备数据

    5.  在查询与 Excel 之间创建连接

3.  将汽车销售数据提取到 Excel 的 Python 中

    1.  要求 Copilot 将 Excel 中的 Python 与 Power Query 查询连接

    2.  创建 DataFrame 以访问 Power Query 查询

    3.  要求 Copilot 分析汽车销售数据

4.  使用 OData 服务访问 Northwind 数据

    1.  从同一 OData 源创建另一个仅连接查询

    2.  在 Power Query 与 Excel 的 Python 中执行转换的比较

    3.  使用 Power Query 合并 Northwind 数据

    4.  使用 Excel 中的 Python 合并 Northwind 数据

    5.  根据 Copilot 的分析为 Northwind 创建仪表板

5.  使用 Copilot、Excel 中的 Python 和 Power Query 清洗 Kaggle Adventure Works 数据

6.  总结

## 后记

## 索引

## 致谢

我一直想写“思考 1 不适用”，现在我做到了。感谢我的家人（再次）在我埋头于键盘、喃喃自语着关于`pandas`或考拉熊的事情时给予我的支持。

同样感谢所有一路教导我的人。我从自己的错误中学到了很多，但从其他从业者那里学到的要多得多。你们知道你们是谁。还要感谢所有协助提供示例和技术输入、相信我们能出版这本书的人。感谢我们的编辑 Kitty Wilson，她终于如愿以偿，让我在同一个句子里用了两次“gotten”。你们不知道这有多伤人。

但最重要的是，感谢 Kathryn Newitt。我可能与 Kathryn 共享作者身份，但这一切都是她推动的。这是你的书，Kathryn，不是我的。为之自豪吧。

—Liam

自从 Liam 提出这本书的概念以来，它就稳步地走向了现实。我感谢 SumProduct 的同事们在我合著材料时给予的支持，也感谢 Pearson 团队使之成为可能。感谢 Kitty 在我作为新作者编辑我的部分时的耐心。我从这个过程中学到了很多，希望我们能再次合作。

`Excel 中的 Python`开启了 Excel 的数据分析能力，通过本书，你将获得探索其功能的工具。你并不孤单：`Copilot`将与你同行，`Python`和 Excel 社区也将为你提供支持。请务必与我们分享你的创作和发现。但请不要发送垃圾邮件！（如果你收到了那条，你就是真正的`Python`粉丝。）

—Kathryn

## 关于作者

**Liam Bastick, FCA, FCMA, CGMA, MVP** Liam 拥有超过 40 年的电子表格经验（比 Excel 的历史还长）。这很不错，考虑到他只有 21 岁（他就是不肯告诉我们单位）。鲜为人知的事实：两位作者出生在同一天，从此就一直互相“找茬”！

多年来，Liam 领导了多个建模团队，并于 2009 年底创立了精品咨询公司 SumProduct。他曾在多个国家工作，服务过许多国际知名客户，撰写了数千篇文章和十几本书。其中一本肯定很有趣。

他是美国注册会计师协会（AICPA）、特许公认会计师公会（ACCA）、澳大利亚和新西兰特许会计师公会（CAANZ）、澳大利亚注册执业会计师公会（CPAA）、特许管理会计师公会（CIMA）以及英格兰和威尔士特许会计师公会（ICAEW）的定期撰稿人。他计划集齐这些会员资格，然后建一家酒店。





利亚姆原籍海峡群岛，在英国接受教育后移居气候更温暖的澳大利亚。尽管他仍是德比郡队的狂热支持者，但这种“疗法”效果显著。利亚姆仍被《犯罪观察》节目和微软认定为 Excel 领域的最有价值专家（MVP）（全球约 130 位之一）。

此外，他是英格兰及威尔士特许会计师协会（ICAEW）会士、特许管理会计师公会（CIMA）会士，也是一位专业数学家。利亚姆于 2021 年荣获首届金融建模终身成就奖（FMI），并于 2023 年入围 Excel 终身成就奖（GES）三强。

他努力不让自己听起来那么无聊。

**凯瑟琳·纽伊特** 拥有英语语言文学学士学位和数学理科学士学位，为同为“书呆子”的同行撰写参考书似乎是顺理成章的一步。

凯瑟琳在职场的第一份工作是推销铁路制动系统，此后她的职业生涯一直稳步向前。

在利物浦一家软件公司工作超过四分之一个世纪期间，凯瑟琳曾前往欧洲、亚洲和美国，为通信、航运和仓储客户创建和维护软件应用程序。

在 SumProduct 工作期间，她利用自己的编程和培训经验，为许多 Microsoft Excel 应用程序撰写文章并提供培训。她编辑了许多她（毫无关联的）双胞胎兄弟撰写的 Excel 书籍。她对 Excel 与 Python 的协作感到兴奋，并非常高兴能晋升为本书的合著者。她真的需要多出去走走！

## 引言

当企业寻找具备强大 Excel 技能的候选人时，其目的并非找到能说出最多键盘快捷键或创建复杂公式的候选人，也不是寻找试图将 Power Query 用于所有事务的专家。相反，目标是找到对所有 Excel 功能都有足够了解，能够为工作选择并使用最佳工具的候选人。

将数据转化为信息对于企业做出明智、理性的决策至关重要，而 Excel 包含用于执行数据分析的出色功能。Excel 经过开发，使这一过程更高效、更富有成效，并且新功能不断添加。挑战在于 Excel 用户必须跟上所有新发展。本书聚焦于这样一个近期发展：Excel 中的 Python。

本书旨在帮助你理解如何在 Excel 中使用 Python、何时应该使用它，以及 Python 如何帮助执行数据分析。将多种 Excel 工具结合使用——例如将 Excel 中的 Python 与 Microsoft Copilot 和 Power Query 结合——可以提供强大而高效的解决方案，正如你将在本书中看到的那样。

### 本书适合谁

本书面向 Excel 的商业用户。虽然无法确切了解你的具体需求，但我们提供了示例，让你能够使用真实数据探索 Excel 中的 Python。我们从简单的示例开始，并逐步深入。最终，示例将展示 Excel 中的 Python 如何与 Copilot 和 Power Query 协同工作。本书提供的示例和技巧旨在能够迁移到你自己的数据和分析需求中。

你可能对 Python 有一些了解，也可能完全没有。有许多优秀的 Python 手册；本书并非其中之一。然而，当你读完本书时，你将掌握如何在 Excel 中使用 Python 的实用知识。

### 本书的组织结构

本书涵盖如何在 Excel 中使用 Python，以及如何有效利用人工智能（AI）来辅助处理复杂场景。第 1 章至第 4 章提供背景信息并介绍在 Excel 中使用 Python 的基础知识。第 5 章至第 7 章描述 AI 如何帮助你快速进入复杂数据分析。后记对本书进行回顾并展望未来。

# 第 1 章：Python 与 Excel 中的 Python 简介

本书假设你没有 Python 的先验知识。第 1 章通过探索 Python 是什么以及为何它现在被集成到 Excel 中，帮助你入门。它回顾了 Python 与 Excel 合作的历史，并描述了使 Python 成为扩展 Excel 功能理想选择的特性。它还探讨了结合这两种工具所带来的挑战。

本章介绍了 Excel 如何通过 Python 集成实现更多功能，并提供了一些简单的示例，这些示例将在后续章节中扩展。为了让你为本书的其余部分做好准备，本章介绍了 Python 的概念和词汇，以及一些你需要从一开始就了解的关键 Python 库。

#### 第 2 章：认识 Excel 中的 Python

本章解释了将 Excel 用作 Python 前端的基础知识，为后续的综合示例做准备。它还探讨了 Excel 中 Python 的可用性以及付费版和免费版之间的差异。你将学习如何激活 Python，并通过 Python 功能示例熟悉界面。你还将开始使用本书附带的可下载资源，包括可用于跟随示例操作的 Excel 工作簿，以及可供参考的解决方案工作簿。

在本章中，你将了解数组（与 Excel 的许多功能密切相关）和 pandas DataFrame（用于访问 Excel 数据实体）。你将通过示例学习哪些 Excel 语法和功能在与 DataFrame 交互时很有用。你还将了解可能遇到的错误代码、基本故障排除以及提高效率的新键盘快捷键。

#### 第 3 章：使用 Python 库

Python 库是高效将数据转化为有用信息的关键。它们使你能够访问在 Excel 中不易实现的功能，正如你将在本章的示例中看到的那样。

所有 Python 库，也称为*包*，都可以从 Python 包索引（PyPI）访问。本章描述了如何访问 PyPI，在撰写本文时，PyPI 列出了 673,608 个 Python 库。

本章总结了预加载到 Excel 中的 Python 库的特性，并介绍了 Microsoft 推荐在 Excel 中使用的 Python 库。本章还解释了使用预加载库的语法，并提供了你可以逐步操作以熟悉使用 Python 库的示例。在本章结束时，你将拥有坚实的基础，从而探索其他可用的库。

#### 第 4 章：使用 Python 编辑器

到目前为止，本书中的示例使用的是 Excel 中的 Python 公式栏。在本章中，你将重新审视其中一些示例，这次使用 Python 编辑器，它提供了带有彩色编码文本和公式的大型编辑空间。它对于创建新的 Python 代码以及审查和调试现有代码非常有用。在本章中，你将遇到需要更复杂代码的更深入示例。

#### 第 5 章：AI 与 Copilot 简介

本章关于 AI 的发展，特别关注 ChatGPT 和 Copilot。AI 是本书的重要组成部分，因为它可用于根据自然语言提示创建 Python 代码。理解 AI 的工作原理对于获得最佳结果很重要。本章探讨了可能性和潜在问题，为你使用 Copilot 在 Excel 中创建 Python 做好准备。

#### 第 6 章：在 Excel 中将 Copilot 与 Python 结合使用




# 第 1 章：Python 与 Excel 中的 Python 简介

Copilot 让那些自认为非程序员的用户也能轻松使用 Excel 中的 Python。正如可以通过录制宏来学习 Visual Basic for Applications (VBA)的语法一样，也可以利用 AI 来深入了解 Python 语法。本章将帮助你理解如何使用 AI 编写 Python 代码，然后进行调整和完善。你还将了解 Copilot 高级分析功能，它通过自然语言交互，利用 Python 从 Excel 数据中获取洞察。你将看到如何使用它快速创建信息丰富的仪表板。本章提供了示例，你可以通过实践，使用 Copilot 和 Excel 中的 Python 创建有效的解决方案。

## 第 7 章：在 Excel 中结合使用 Copilot、Power Query 连接器与 Python

本章涵盖 Power Query（Excel 内置的提取、转换和加载（ETL）引擎）的基础知识，并比较了使用 Power Query 与使用 Excel 中的 Python 进行数据清洗的过程。本章的示例将向你展示如何使用 Power Query 连接到本书下载资源中提供的外部数据。示例还展示了如何使用 Excel 中的 Python 进行数据分析。本章提供了关于根据任务和数据选择使用何种功能的建议。

本章汇集了本书涵盖的所有内容，并提供了一些复杂、实际的示例，这些示例将赋予你可应用于自身工作流程的技能。

## 后记

后记回顾了贯穿全书的旅程，以及紧跟新技术发展的重要性。

## 关于配套内容

熟悉新技术的一个好方法是使用它。更好的方法是用它来解决问题。本书旨在通过提供可供你实践的示例和用于检查你工作的解决方案来帮助你实现这一目标。为此，我们提供了数据和 Excel 文件，你可以从 *[`www.sumproduct.com/python-in-excel-book-resources`](https://www.sumproduct.com/python-in-excel-book-resources)* 下载。这些可下载的资源包括你需要完成书中所有示例的工作簿，以及所有示例的解决方案。

对于每一章，我们都提供了一个起始文件和一个完成文件：

*   每个起始文件的文件名中都包含 **Starter File** 字样。使用此文件来实践本章中介绍的示例。在学习每一章的过程中，你会被提醒下载资源的位置，并被邀请打开该章对应的起始文件。

*   文件名中包含 **Completed File** 字样的文件包含该章已完成的示例。你可以随时查看完成文件，但我们鼓励你在查看建议的解决方案之前，先自己尝试这些示例。

*   本书的配套内容也可以从 *[MicrosoftPressStore.com/pythonexcel/downloads](http://MicrosoftPressStore.com/pythonexcel/downloads)* 下载。

## 系统要求

在开始实践本书中的示例之前，请确保你的系统满足以下要求：

*   **操作系统：** Windows 11、Windows 10、Windows 8.1、Windows Server 2019 或 Windows Server 2016

*   **软件：** Office 365

*   **Excel 中的 Python 要求：** 运行当前通道（Current Channel）的 Windows 版企业版或商业版许可证，版本号为 2408（内部版本 17928.20114）或更高；运行月度企业通道（Monthly Enterprise Channel）的 Windows 版，版本号为 2408（内部版本 17928.20216）或更高；或具有企业版或商业版许可证的网页版 Excel

*   **Copilot 要求：** 文件位于与 Microsoft 365 Copilot 许可证关联的 OneDrive 或 SharePoint 文件夹中

Copilot Pro 可作为 Microsoft 365 用户的付费附加组件，或作为 Copilot for Microsoft 365（企业计划）的一部分供大型组织使用。

## 勘误、更新和书籍支持

我们已尽一切努力确保本书及其配套内容的准确性。你可以通过以下链接获取本书的更新——以已提交的勘误及相关更正列表的形式：

*[MicrosoftPressStore.com/pythonexcel/errata](http://MicrosoftPressStore.com/pythonexcel/errata)*

如果你发现尚未列出的错误，请在同一页面提交给我们。

如需额外的书籍支持和信息，请访问：

*[MicrosoftPressStore.com/Support](http://MicrosoftPressStore.com/Support)*

请注意，此页面不提供 Microsoft 软件和硬件的产品支持。如需 Microsoft 软件或硬件的帮助，请访问：

*[support.microsoft.com](http://support.microsoft.com)*

## Python 与 Excel 中的 Python 简介

**在本章中，你将：**

*   了解 Python 的创建方式和原因

*   探索 Excel 如何辅助数据分析

*   发现 Python 如何被用于 Excel 数据分析

本书旨在使你能够使用 Excel 中的 Python，高效地将数据转化为信息，从而帮助你的企业做出明智的决策。要理解 Excel 中的 Python 如何帮助解读数据，你首先需要了解 Python 是什么，以及哪些特性使其如此受欢迎。

### Python 的历史和关键特性

在 20 世纪 80 年代，Guido van Rossum 创建了后来被称为 Python 的语言。这是 Guido 在意识到一种新的编程语言可以加速 Amoeba 操作系统的开发时承担的一个副项目。^(1) 他创建这门语言的目标是从一开始就让编程变得简单易用。Guido 将 Python 命名为 Python，并非因为蛇，而是因为喜剧团体*蒙提·派森的飞行马戏团*（*Monty Python’s Flying Circus*），并且他长期以来一直抵制与蛇的关联。最初的 Python 标志，如图 1-1 所示，是基于名称的文本设计的。

![单词 python 以白色点状显示在黑色背景上。](img/f01xx01.jpg)

**图 1-1** 第一个 Python 标志没有蛇。

^(1) “Q&A with Guido van Rossum, inventor of Python,” Microsoft, accessed March 24, 2025, *[`learn.microsoft.com/en-us/shows/reactor/qa-with-guido-van-rossum-inventor-of-python`](https://learn.microsoft.com/en-us/shows/reactor/qa-with-guido-van-rossum-inventor-of-python)*.

直到 2006 年，Tim Parkin 才设计了当前的标志，如图 1-2 所示。Tim 的标志设计基于玛雅人对蛇的描绘，而非写实的蟒蛇。^(2)

![展示了现代 Python 标志。它由一个风格化的蛇侧影组成，顶部为蓝色，底部旋转为黄色。单词 python 位于蛇的旁边，右上角有 TM 字母。](img/f01xx02.jpg)

**图 1-2** Tim Parkin 于 2006 年设计了蛇形标志。

^(2) “PSF Trademark Frequently Asked Questions (FAQ),” Python Software Foundation, accessed March 24, 2025, *[`www.python.org/psf/trademarks-faq/`](https://www.python.org/psf/trademarks-faq/)*.

在 Python 开发一年后，团队做出了一个关键决定，将其设为开源语言，这在当时是一个新颖的想法。Python 将免费供所有人使用和分享。当 Python 在 1991 年发布时，它被推广给 Usenet（一个类似于当今在线论坛的讨论组网络）上精通代码的用户。世界各地热情的用户开始将其用于各种应用程序。

Python 被设计为易于学习，语法简单。它也是面向对象的，专注于数据属性和操作，而非过程式代码和指令列表。



Python 从其首个版本起就采用了模块化编程，这一方法论激发了当今数量庞大的 Python 库的诞生。除了 Guido 及其团队对 Python 语言本身的开发，其他程序员也为他们希望加入的功能编写了补丁。编程社区被鼓励去开发和分享 Python，这推动了库的演进，以解决跨多个平台、涵盖众多学科的任务。随着库让工作变得更加轻松，越来越多的人开始使用 Python，而库也得到了更多的改进。

Guido 希望创造一种不仅面向经验丰富的程序员的语言。他和他的团队在 1999 年提出了“人人学编程”（CP4E）计划。CP4E 的资金提案表达了“设计一种编程语言、一个开发环境以及相应的教学材料，使其适合教授初中和高中学生以及没有计算机经验的成年人学习编程”的意图。^(3) Python 显然是实现这一目标的理想选择，因为它易于学习且具有共享性，即使在那个早期发展阶段，也“有足够的（轶事）证据表明，Python 对于（几乎）不懂计算机的人来说很容易学习”。Python 库的数量和可用信息量可能会让编码经验较少的 Excel 用户感到望而生畏，但 Python 非常容易学习，即使经验非常不足的用户也能快速上手。

^(3) "Computer Programming for Everybody," Python.org, accessed March 24, 2025, [`legacy.python.org/doc/essays/everybody/`](https://legacy.python.org/doc/essays/everybody/).

虽然 Python 已被用于通用编程，如维护数据库、Web 开发甚至游戏开发，但 Guido 最初并未设想将其用于机器学习开发，因为他觉得人工智能（AI）并未实现 20 世纪 60 年代和 70 年代的早期承诺。然而，自 2010 年以来，Python 已被广泛用于机器学习和数据分析。大数据需要复杂的数据分析工具，而社区中编写和完善 Python 库的循环，创造了强大且易于获取的代码。

## 领会 Python 的关键特性

在继续探讨 Excel 之前，让我们先看看使 Python 如此受欢迎的一些关键特性：

*   Python 是一种通用编程语言，几乎可以用于任何事情，并且深受资深程序员的欢迎。

*   Python 易于学习。Python 被用于教孩子们编程，因为它入门简单，并且由于使用了易于识别的单词，代码具有良好的可读性。

*   Python 具有跨平台可移植性。从技术上讲，这意味着你可以在不同的操作系统上运行 Python 代码，而无需大量重写代码部分。在实践中，这意味着你可以在开源论坛中找到执行所需任务的 Python 代码，并在 Excel 中的 Python 里使用它。

*   许多开源库包含可应用于各种任务的代码和模块。

*   Python 是一种*解释型语言*，这意味着每次创建一行 Python 代码时，它都会被翻译成机器代码以立即执行。你可以逐行测试编写的代码，而不是编译一个长程序然后逐行搜索错误进行调试。你可以快速学习和应用新的语法，并且可以在运行时使用变量而无需预先定义它们。

*   由于 Python 是开源的并且极其流行，通常很容易找到代码作为特定任务的起点。

## 使用 Excel 进行数据分析

Windows 版 Excel 于 1987 年推出，比 Python 首次发布早了几年。Excel 最初是一个单工作表系统（每个文件只有一个工作表），集成了数学和金融函数。此后，它演变成一个允许多个工作表的应用程序，使用户能够组织他们的数据。让我们看看使 Excel 在数据分析方面如此有用的特性。

微软创建了第一个 Excel 加载项，然后允许 Excel 社区创建第三方加载项以提供额外功能。虽然 Excel 不是开源的，并且许多加载项不是免费的，但创建第三方加载项的能力使得微软和 Excel 社区之间能够协作，这与 Python 环境促进协作的方式类似。微软已经创建了几个能够实现高效数据分析的 Excel 加载项。

将数据转化为信息通常依赖于可视化。Excel 从一开始就包含了基本图表。数据透视表从 1994 年开始进一步增强了仪表板功能。

Visual Basic for Applications（VBA）允许用户自动化任务并与其他 Microsoft 应用程序（如 Word 和 Access）交互。2007 年，Excel 工具栏升级为功能区菜单，并引入了表格功能，促进了列格式中数据的一致性。

在 Excel 2010 中，Power Query 改变了数据访问和清理的方式，进一步自动化了与数据分析相关的繁琐工作。它允许通过连接器访问外部数据，并能够在 Excel 工作簿中处理更多数据。此外，Power Pivot 补充了 Power Query，能够在数据模型中转换数据和链接多个表。数据模型具有关系和层次结构；它存储大量数据，并允许从链接数据创建数据透视表和数据透视图。

Power Query 和 Power Pivot 分别带有自己的编码语言 M 和 DAX。得益于 Power Query 用户界面（UI），学习 M 并非必须，尽管熟悉该语言有助于充分利用该应用程序——特别是确保高效的加载时间。同样，了解 DAX 可以创建计算列和度量值以辅助数据分析。如果你觉得编码有挑战，AI 可以提供帮助。

AI 已越来越多地融入 Excel：

*   推荐图表是一项 AI 功能，可帮助分析师讲述引人入胜的故事。

*   快速分析提供图表、格式化和其他有用的可视化。

*   分析数据提供可视化，并可通过自然语言提示执行特定分析。

*   Microsoft Copilot（本书稍后将详细探讨）旨在与 Microsoft 产品协同工作，并持续改进以帮助用户充分利用可用数据。它也可用于创建 M 和 DAX 代码。图 1-3 展示了一个 Microsoft Copilot 提示的示例，图 1-4 展示了通过将 Copilot 生成的 M 代码粘贴到 Power Query 中新的空白查询的高级编辑器中可以创建的表格。正如你将在本书后面看到的，Copilot 也将成为你学习 Python 代码的得力助手。

![与 Copilot 聊天的截图。提示要求提供创建表格的 M 代码，Copilot 为用户创建了 M 代码以粘贴到高级编辑器中。](img/f01xx04.jpg)

**图 1-3** Copilot 根据提示创建 M 代码。

![查询 Query1 显示在 Power Query 编辑器中。有两列，Name 和 Amount，五行填充了名称和金额。](img/f01xx05.jpg)

**图 1-4** 通过将 Copilot 代码粘贴到 Power Query 中新的空白查询的高级编辑器中创建的表格

![提示图标。](img/tip.jpg) 提示

虽然 Copilot 可以帮助你创建 M 和 DAX 代码，但建议学习这些语言的基础知识，以便你能够发现错误并优化代码。

## 集成 Python 和 Excel

既然你已经预览了使 Excel 在数据分析方面如此有用的工具，让我们看看 Python 是如何与 Excel 集成的。



将 Python 集成到 Excel 的旅程始于 2015 年，当时在 Microsoft UserVoice（现见图 1-5）上有一个相关请求，但该平台现已迁移至 Microsoft Feedback（见图 1-6）。^(4)

![一张请求将 Python 添加为 Excel 脚本语言的截图。一位名为 Daniel 的用户于 2015 年 11 月 4 日提出了该请求，该请求已获得 6,779 票。](img/f01xx06.jpg)

**图 1-5** 2015 年在 Microsoft UserVoice 上关于 Excel 中 Python 脚本的请求

![一张在 Microsoft Feedback 集合中请求将 Python 添加为 Excel 脚本语言的截图。微软的回复表明该公司正在考虑该请求。](img/f01xx07.jpg)

**图 1-6** 该请求现在可以在 Microsoft Feedback 中看到。

^(4) “Python as an Excel scripting language,” Microsoft, accessed March 24, 2025, *[`feedbackportal.microsoft.com/feedback/idea/976c241d-74bd-ed11-83ff-000d3a1ab7d1`](https://feedbackportal.microsoft.com/feedback/idea/976c241d-74bd-ed11-83ff-000d3a1ab7d1)*.

这一集成成为论坛上最常被请求的功能之一。在集成正式推出之前，开发者们抓住机会通过第三方插件提供了对 Python 的访问。其中许多插件仍然可用，可以通过点击 Excel 中`Developer`选项卡上的`Add-Ins`按钮来访问。图 1-7 展示了搜索与 Python 相关插件的结果。

![显示了 Excel Apps 对话框，搜索框中输入了 python，并显示了三个应用。](img/f01xx08.jpg)

**图 1-7** 可以从 Excel 工作簿访问第三方插件。

如前所述，Python 非常适合数据分析，因为分析数据所需的大部分代码已经编写完成，并可在免费库中获取。此外，Python 的可扩展性意味着可以轻松分析大型数据集。

如果插件已经允许访问 Python，为什么用户还热衷于将 Python 引入 Excel？使用第三方插件存在一些缺点。许多公司因其潜在的安全风险而屏蔽它们：第三方插件不仅可以访问公司数据，还有可能引入病毒。因此，许多公司认为完全集成的 Python 平台是扩展其数据分析能力的理想方式。

Excel 中的 Python 也吸引了那些可能之前未考虑将 Python 与 Excel 结合使用的组织。这些公司的分析师可能对 Python 不熟悉，或者可能未在商业环境中使用过 Python。Excel 中的 Python 使得在同一个工作簿中结合 Python 和 Excel 分析成为可能——无需任何设置，正如你将在下一章中看到的。

在同一环境中使用 Python 和 Excel 确实涉及一些挑战。正如你将在第 2 章“了解 Excel 中的 Python”中发现的，尽管来自其他平台的大部分 Python 代码可以移植到 Excel，但存在一些差异和限制。

微软自 2017 年起与 Anaconda, Inc.合作，当时两家公司合作将 Anaconda 平台嵌入 Azure Machine Learning、Visual Studio 和 SQL Server。因此，Anaconda 成为 Excel 中 Python 的明显平台选择。尽管并非所有 Python 库都在 Anaconda 平台上可用，但正如你将在第 3 章“使用 Python 库”中看到的，有许多库可以帮助进行数据分析。

#### 初体验 Copilot

在本章结束时，让我们来看一个使用 Copilot 和 Excel 中的 Python 可以轻松完成的任务。我们包含这个示例是为了展示步骤的简便性和逻辑顺序，并让你初步体验本书后续将介绍的内容。

要开始此示例，请打开一个空白工作表，然后点击**Home**选项卡上的**Analyze Data**（见图 1-8）。

![显示了 Excel 功能区的 Home 选项卡，其中 Analyze Data 按钮被选中。](img/f01xx09.jpg)

**图 1-8** 可以从 Excel 的`Home`选项卡访问`Analyze Data`功能。

`Analyze Data`对话框出现。由于没有可用数据，该对话框建议使用示例数据来探索此功能（见图 1-9）。

![显示了 Analyze Data 对话框。它提示用户选择包含数据的工作表，或点击“Try an Example”按钮插入示例数据。](img/f01xx10.jpg)

**图 1-9** 如果当前工作表为空，`Analyze Data`对话框建议使用示例数据。

在`Analyze Data`对话框中点击**Try an Example**，Excel 将用 Microsoft 生成的示例数据填充当前工作表（见图 1-10）。

![显示了一个填充了 Microsoft 示例数据的 Excel 工作表。](img/f01xx11.jpg)

**图 1-10** 来自 Microsoft 培训数据库的示例数据被插入到工作表中。

现在，为了超越`Analyze Data`功能所能提供的范围，你可以使用 Copilot。从`Home`选项卡上`Copilot`按钮下的下拉菜单中选择`App Skills`。当`Copilot App Skills`窗格出现时，输入提示**using Python forecast the sales for 2018 to 2025**（见图 1-11）。

![Note icon.](img/note.jpg) 注意

你将在后面的章节中全面了解如何使用 Copilot。

![显示了 Copilot 对关于使用 Python 预测 2018 年至 2025 年销售额的提示的响应。用户被提示通过选择开始流程来使用高级分析。](img/f01xx12.jpg)

**图 1-11** Copilot 响应自然语言提示。

如图 1-12 所示，除了生成预测结果外，Copilot 还为仪表板建议了可视化方式。

![Excel 工作簿中显示了 2018 年至 2025 年每年的预测销售额。Copilot 建议了可用于进一步分析数据的提示。](img/f01xx13.jpg)

**图 1-12** Copilot 使用 Python 创建答案并建议后续步骤。

图 1-13 展示了`Python Editor`，你可以在此访问 Copilot 为生成结果而创建的 Python 代码。要在 Excel 中使用 Python 获得可靠的结果，理解为你生成的代码非常重要。你将在下一章开始学习更多关于 Python 代码的知识。

![Note icon.](img/note.jpg) 注意

你将在后面的章节中了解更多关于`Python Editor`的信息。

![Python Editor 窗格显示了 Copilot 为预测销售额生成的 Python 代码。](img/f01xx14.jpg)

**图 1-13** Copilot 为预测销售额创建的 Python 代码

这个快速示例让你初步体验了只需点击几下，就能在 Excel 中使用 Python 和 Copilot 完成的任务。

### 总结

在本章中，你了解了 Python 的历史及其作为创建数据分析工具语言的流行程度。你还探索了 Excel 如何通过`Power Query`和`Power Pivot`等功能发展以支持数据分析。数据分析师希望将 Python 和 Excel 结合起来，这导致了第三方插件的创建。微软官方将 Python 集成到 Excel 中，为更多用户开放了 Python 功能。此外，Excel 中的 AI 工具现在使得即使没有 Python 专业知识也能创建 Python 代码成为可能。然而，你必须对 Python 代码有一定的理解，才能检查和修改使用 AI 工具创建的代码。在下一章，你将开始学习在 Excel 中使用 Python 时会遇到的语法。

## 第 2 章

## 了解 Excel 中的 Python

**在本章中，你将：**

*   学习如何在 Excel 中访问 Python

*   开始在 Excel 中使用 Python

*   使用 Excel 中的 Python 输入数据

*   预览预装的 Python 库

*   使用`NumPy`定义数组

*   了解 Excel 中的 Python 实体



# 识别 Python in Excel 错误代码

*   探索 Python 对象

![Note icon.](img/note.jpg) 注意

要跟随本章中的示例操作，您必须下载随本书附带的资源。如果您尚未拥有这些资源，请访问 *[`www.sumproduct.com/python-in-excel-book-resources`](https://www.sumproduct.com/python-in-excel-book-resources)* 并将文件下载到与您的 Python in Excel 许可证相关联的文件夹中。对于本章，您将首先访问工作簿 `SP Python in Excel Example Starter File Chapter 2.xlsm`。

## 访问 Python in Excel

在撰写本文时，Python in Excel 的标准版通常可供多种 Microsoft 365 用户使用：

*   拥有企业和商业许可证并在 Windows 上运行当前通道（即接收最新更新的通道）且版本为 2408（内部版本 17928.20114）或更高版本的用户

*   在 Windows 上使用月度企业通道且版本为 2408（内部版本 17928.20216）或更高版本的用户

*   拥有企业和商业许可证的 Excel 网页版用户

这些许可证的用户可以访问 Python in Excel，无需执行任何安装。

Python in Excel 也作为预览版提供给在 Excel 网页版中使用家庭和个人许可证的用户，或在 Windows 上运行当前通道且内部版本为 17628.20164 的用户。

Python in Excel 目前在以下版本中不可用：

*   Excel for Mac

*   Excel for iPad

*   Excel for iPhone

*   Excel for Android

![Note icon.](img/note.jpg) 注意

要查看 Python in Excel 的最新可用性，请访问 *[`support.microsoft.com/en-us/office/python-in-excel-availability`](https://support.microsoft.com/en-us/office/python-in-excel-availability)*。

如果访问包含 Python 公式的工作簿的用户没有 Python in Excel 的访问权限，他们可以查看数据但无法重新计算。您将在本章后面了解更多相关信息。

### 使用 Python in Excel 的标准版

如果您使用 Python in Excel 的标准版，您可以完成本书中所有的 Python in Excel 示例。您还可以从 Excel 工作簿创建 Python 公式，并访问与 Anaconda 平台兼容的 Python 库。计算将使用企业级安全性在云端自动执行。计算速度将是标准的，尽管您可能对高级计算功能的访问有限，该功能可实现更快的计算速度。我们稍后会讨论这一点。

### 升级到 Python in Excel 附加许可证

如果您拥有前面列出的 Microsoft 许可证之一，您就有资格购买 Python in Excel 附加许可证，这是对标准 Python in Excel 的升级。您可以通过 Microsoft 365 管理中心执行此操作。在撰写本文时，费用为每位用户每月 24 美元。与 Python in Excel 的标准版相比，Python in Excel 附加许可证允许您更快地执行计算（通过高级计算功能），并让您更频繁地控制 Python 计算的执行频率。您将在本章后面了解更多相关信息。

![Note icon.](img/note.jpg) 注意

有关许可的更多信息，请参阅 *[`support.microsoft.com/en-us/office/python-in-excel-add-on-licensing-faq-6d90fc0e-f080-4799-9d28-9754c77fb308`](https://support.microsoft.com/en-us/office/python-in-excel-add-on-licensing-faq-6d90fc0e-f080-4799-9d28-9754c77fb308)*。

如果您最近升级到包含 Python in Excel 的 Microsoft 365 许可证，或最近购买了 Python in Excel 附加许可证，您可能不会立即看到 Python in Excel 功能。根据 Microsoft 的说法，许可证更新启用的功能可能需要时间自动更新，具体取决于您的设置。如果发生这种情况，并且您需要访问标准 Python in Excel 或高级附加功能，您可以手动更新许可证。为此，请转到 `文件` > `账户`，您将看到如 图 2-1 所示的屏幕，您可以在其中单击 `更新许可证`。

![A screenshot of the Account tab, showing buttons labeled Manage Account, Switch License, and Update License.](img/f02xx001.jpg)

**图 2-1** 要访问手动更新许可证的选项，请转到 `文件` 选项卡并选择 `账户`。

### 解读标准 Python in Excel 中的许可证消息

如前所述，使用标准 Python in Excel 功能，您可以有限地访问更快的计算速度。这些弹出消息会告知您是否有此访问权限以及是否已达到分配的月度限额：

*   **Python in Excel：您正在使用高级 Python 计算。** 您的工作簿正在使用 Python in Excel，并且您的 Microsoft 365 订阅允许您更快地计算公式。

*   **Python in Excel：您即将用完所有月度高级 Python 计算。** 您的高级计算限额即将达到。达到月度高级计算限额后，工作簿中的任何 Python 代码在当月剩余时间内将使用标准计算速度进行计算。

*   **超出限制：您正在使用标准 Python in Excel 计算速度。** 工作簿中的任何 Python 代码在当月剩余时间内将使用标准计算速度进行计算。

## 开始使用 Python in Excel

一旦您知道拥有提供 Python in Excel 访问权限的许可证，确保您处于与该许可证相关联的位置就很重要。例如，如果您的许可证与公司账户相关联，而您尝试使用个人 OneDrive 账户，则需要切换到与公司账户相关联的本地驱动器或文件夹。如果您发现即使拥有许可证也无法访问 Python in Excel，请检查文件位置。如果您尝试在未连接到有效许可证的位置使用 Python in Excel，您将遇到 `#BLOCKED!` 错误。您将在本章后面的“了解 Python in Excel 错误代码”部分了解使用 Python in Excel 时可能发生的错误。

一旦确保您处于访问 Python in Excel 的适当位置，有几种方法可以开始创建 Python 代码：

*   单击 `公式` 选项卡上的 `插入 Python` 按钮。

*   直接在工作表的单元格中输入 Python。

*   使用 Python 编辑器，您可以从 `公式` 选项卡打开它。

使用 Python in Excel 的第一种方法——单击插入 Python 按钮——允许您访问 Python in Excel 帮助窗格，这在您入门时很有用。其他两种访问 Python in Excel 的方法不提供 Python in Excel 帮助窗格。当您更熟悉使用 Python in Excel 时，您可能想使用它们。接下来我们将介绍所有三种方法。

![Note icon.](img/note.jpg) 注意

要跟随本节中的练习，请转到您放置本章资源的文件夹并打开工作簿 `SP Python in Excel Example Starter File Chapter 2.xlsm`。然后转到 `Python Syntax Examples` 工作表。

### 单击插入 Python 按钮

要通过单击插入 Python 按钮开始使用 Python in Excel，请转到 Excel 中的 `公式` 选项卡，找到标记为 `Python` 的部分，然后单击 `插入 Python` 选项（参见 图 2-2）。（您稍后将使用公式选项卡 Python 部分中的其他选项。）

![A screenshot of the Excel ribbon shows the Insert Python button on the Formulas tab.](img/f02xx002.jpg)

**图 2-2** 插入 Python 选项位于公式选项卡的 Python 部分。

当您单击 `插入 Python` 选项时，会发生一些变化：



*   公式栏中会出现一个绿色的 Python 提示符，如图 2-3 所示，并且绿色对勾旁边会出现一个带有方括号的新符号，取代了 *fx*（插入函数）符号。（你将在本章后面了解更多关于这个新符号的信息。）

![注意图标。](img/note.jpg) 注意

当公式栏显示绿色 PY 提示符时，单元格包含的是 Python 代码，而不是 Excel 公式。

![Excel 公式栏包含一个带有字母 PY 的绿色方框。这是一个 Python 提示符。](img/f02xx003.jpg)

**图 2-3** 当你选择 **插入 Python** 按钮时，公式栏会变为显示绿色的 Python 提示符。

*   会显示一个提示，告诉你使用 `Ctrl+Enter` 来提交代码。虽然你可以通过按 `Enter` 来提交 Excel 公式，但对于 Python 命令，你需要按 `Ctrl+Enter` 来提交代码。在 Excel 中的 Python 里，点击 `Enter` 会转到下一行 Python 代码，这允许你为单个单元格创建多行 Python 代码。要表示 Python 代码已完成，你必须按 `Ctrl+Enter` 或点击 Python 提示符左侧的绿色对勾。

*   屏幕右侧会出现一个“Excel 中的 Python”帮助窗格，提供关于 Excel 中的 Python 的帮助。由于 Excel 中的 Python 是一项新功能，Microsoft 提供了资源来帮助揭开其功能的神秘面纱（参见图 2-4）。

![“Excel 中的 Python”窗格提供入门帮助。有打开 Excel 中的 Python 文档和选择显示哪些部分的选项。每个部分都包含有关特定功能的更多信息。本图中显示的部分是 Excel 中的 Python 教程，其中包含一个模板链接。](img/f02xx004.jpg)

**图 2-4** “Excel 中的 Python”帮助窗格提供了学习此功能的资源。

`Tour Samples` 下拉筛选器允许你选择在“Excel 中的 Python”窗格中显示哪些部分（参见图 2-5）。默认设置是显示所有导览示例，但你可以选择最适合你需求的筛选器。

![菜单最初默认为 Tour Samples，但你可以选择 Get Started 或 All Tips。](img/f02xx005.jpg)

**图 2-5** 从下拉菜单中选择一个选项以选择要显示的部分。

从 `Tour Samples` 下拉筛选器中，你可以选择查看信息、打开模板以探索某个主题，或打开某个功能。如果你选择 `Tour Samples` 或 `All Tips`，你将看到所有可以探索的内容。图 2-6 展示了一些你可以探索的示例。

![在“Excel 中的 Python”帮助窗格的下拉菜单中选择了 Tour Samples，并显示了“使用 Pandas 描述”部分和“创建散点图”部分。每个部分都包含一个可视化图表、一个描述和一个“插入示例”按钮。](img/f02xx006new.jpg)

**图 2-6** 你可以选择一个示例来了解 Excel 中的 Python 能做什么。

如果你从下拉菜单中选择 `Get Started`，你将只看到入门功能。

图 2-7 展示了其中一个入门功能，名为 `Try Out the Python Editor`。顾名思义，它允许你访问 Python 编辑器。

![注意图标。](img/note.jpg) 注意

`Try Out the Python Editor` 部分适用于 Excel 中的 Python 新手，他们可能需要更多帮助来找到可用的功能。这不是你在本书中处理示例时将用来访问 Python 编辑器的方法。

![“Try Out the Python Editor”部分，显示了 Python 编辑器的图像、简要说明以及一个访问 Python 编辑器的按钮。](img/f02xx006.jpg)

**图 2-7** `Try Out the Python Editor` 部分

![注意图标。](img/note.jpg) 注意

“Excel 中的 Python”帮助窗格中显示的部分会随着 Excel 中的 Python 的发展而变化。最好查看它们并在发生更改时熟悉它们。

在某些版本的 Excel 中的 Python 中，“Excel 中的 Python”帮助窗格底部有一个 `Get More Premium Compute` 链接。你可以点击此链接注册 Excel 中的 Python 附加组件（参见图 2-8）。如果你在你的版本中没有看到此链接，请寻找一个菱形图标。

![“Excel 中的 Python”窗格的底部显示了该窗格中的最后一张卡片。卡片下方有一个注册 Excel 中的 Python 附加组件的选项。](img/f02xx007.jpg)

**图 2-8** 注册 Excel 中的 Python 附加组件的选项可从“Excel 中的 Python”窗格中获得。

#### 直接在单元格中输入 Python

访问 Excel 中的 Python 的第二种方法是直接在 Excel 单元格中输入 Python 代码。为此，你必须输入新的 Excel 函数 `PY()`，该函数表示该单元格将用于 Python 代码。

这是 `PY()` 函数的语法：

```
=PY(python_code, return_type)
```

其中 `python_code` 是要运行的 Python 代码，`return_type` 指示结果是被视为 Python 对象（`return_type` = `1`）还是 Excel 值（`return_type` = `0`）。

`PY()` 函数不是典型的 Excel 函数。它不能与其他 Excel 函数一起使用，并且 `python_code` 和 `return_type` 必须是静态值。虽然可以使用前面的语法输入 Python 代码，但你将输入 `=PY` 来更改提示符，输入 Python 代码，然后通过用户界面选择返回类型设置。使用 `=PY` 而不是输入 Excel `PY()` 函数的完整语法，可以让你充分利用 Python 环境来输入 Python 代码。

Excel IntelliSense 将 `PY()` 函数识别为用于创建 Python 公式的函数，如图 2-9 所示。

![显示了 Excel 公式栏。它包含公式 =py。IntelliSense 出现在公式栏下方，允许用户选择函数 PY。](img/f02xx008.jpg)

**图 2-9** IntelliSense 识别函数 `PY()`。

如果你选择 `PY()` 函数，图 2-3 中所示的绿色 Python 提示符和方括号符号会出现，但“Excel 中的 Python”窗格不会出现。

### 使用 Python 编辑器

我们刚刚讨论的两种访问 Excel 中的 Python 的方法——点击插入 Python 按钮和选择 `PY()` 函数——使你能够在公式栏中输入 Python 代码。访问 Excel 中的 Python 的第三种方法，我们现在将要探讨的，是使用 Python 编辑器。Python 编辑器是较新的开发成果，它为你提供了一个 Python 笔记本。

Python 编辑器是在 Excel 中的 Python 可供预览期间开发的。如果你在网上查找有关 Excel 中的 Python 的信息，你可能会看到关于诊断窗格的提及。诊断窗格已不复存在，它提供的功能现在是 Python 编辑器的一部分。如图 2-10 中的工具提示所示，Python 编辑器为你提供了一个集成开发环境（IDE）。它提供语法帮助和错误调试，对于更复杂的 Python 代码特别有用。（你将在本书后面使用 Python 编辑器来处理综合示例。）你可以通过点击 **公式** 选项卡 **Python** 部分中的 **编辑器** 来访问 Python 编辑器。

![Excel 功能区的截图显示在公式选项卡上选择了编辑器选项。](img/f02xx009.jpg)

**图 2-10** Python 编辑器从公式选项卡访问。

当你点击编辑器选项时，Python 编辑器会出现在屏幕右侧（参见图 2-11）。

![Python 编辑器的截图显示顶部有一个筛选栏，以及一个在当前单元格中添加 Python 单元格的提示。在此示例中未选择任何 Python 单元格。显示了一个由六个单元格组成的图标。](img/f02xx010.jpg)



**图 2-11** 当你点击“公式”选项卡上的“编辑器”时，Python 编辑器会出现在屏幕右侧。

由于你尚未输入任何 Python 代码，因此在 Python 编辑器中暂时看不到任何代码。窗格底部有一个选项，可以在当前选定的单元格中开始输入 Python 代码。（你将在第 4 章“使用 Python 编辑器”中熟悉 Python 编辑器的功能。）

### 在 Excel 中输入 Python 代码

我们将从一些基础示例开始，你将从公式栏输入 Python 代码。本节介绍一些 Python 语法，这些语法允许你使用 Excel 中的 Python 来访问和操作 Excel 数据。在本章后面，你将有机会探索更多 Python 语法，为本书后面更复杂的示例做准备。

#### 尝试一个示例：“Hello World”

让我们从学习新编程语言的经典示例“Hello World”开始。如果你熟悉其他 Python 接口，你可能期望使用 `print` 命令来实现这一点。然而，在 Excel 中，要让一个值出现在单元格中，并不需要使用 Python 的 `print` 命令。让我们看看输入 `print` 命令会发生什么。

在这个示例中，通过在公式栏中输入 Excel 函数 `PY()` 或在**公式**选项卡上选择**插入 Python**，来指明单元格 F8 将包含 Python 代码。一旦你看到绿色的 Python 提示符，就输入 Python 命令 `print("Hello World")`，如图 2-12 所示。

![注意图标。](img/note.jpg) 注意

Python 区分大小写。这意味着它对大写和小写字母的处理方式不同，因此注意大小写很重要。

![单元格 F8 的 Excel 公式栏包含绿色的 Python 提示符和命令 print("Hello World")。](img/f02xx011.jpg)

**图 2-12** 在 Python 单元格中输入 Python 代码

通过点击绿色对勾或按 `Ctrl+Enter` 来提交你输入的代码。Python 编辑器出现，显示结果（参见图 2-13）。

![Python 编辑器显示单元格 F8 中的 Python 代码和结果 Hello World。](img/f02xx012.jpg)

**图 2-13** Python 编辑器显示单元格 F8 中的 Python 代码。

虽然短语 `Hello World` 出现在 Python 编辑器中，但它并未出现在 Excel 工作表的单元格 F8 中（参见图 2-14）。

![Excel 工作表显示单元格 F8 中的单词 None。](img/f02xx013.jpg)

**图 2-14** `Hello World` 未出现在单元格 F8 中。

在 Excel 工作表的单元格 F8 中，你看到方括号中的字母 `PY`（`[PY]`）和单词 `None`。`[PY]` 表示显示的是 Python 对象。我们之前提到过，在单元格中显示 Python 代码结果有两种方式：作为 Python 对象或作为 Excel 值。还记得公式栏旁边出现的新符号吗？它是 Python 输出选项，你可以点击它在 Python 对象视图和 Excel 值视图之间切换（参见图 2-15）。

![显示单元格 F8 的 Excel 公式栏，其中包含在 Python 对象和 Excel 值视图之间切换 Python 输出的选项。](img/f02xx014.jpg)

**图 2-15** Python 输出选项可以切换以显示 Python 对象视图或 Excel 值视图。

除了点击符号，你还可以使用键盘快捷键 `Ctrl+Alt+Shift+M` 在这些输出选项之间切换。如果你将 Python 输出选项切换到 Excel 值，单元格中仍然会看到 `None`，如图 2-16 所示。选择此输出选项后，Python 编辑器会先显示 Python 对象，然后显示 Excel 值 `0 (None)`（参见图 2-17）。你现在在单元格 F8 中看到的内容等同于 Excel 中的空值。

![Excel 公式栏中的符号显示数字 123 和一个箭头，表示输出是 Excel 值。单元格 F8 中出现单词 None。](img/f02xx015.jpg)

**图 2-16** 选择 Python 输出选项以显示 Excel 值会导致 `None` 出现在单元格 F8 中。

![Python 编辑器显示输出 Hello World 和单元格 F8 中的 0 (None)，因为选择了 Python 输出选项 Excel 值。](img/f02xx016.jpg)

**图 2-17** 选择 Python 输出选项以显示 Excel 值会导致 `Hello World` 和 `0 (None)` 出现在 Python 编辑器中单元格 F8 的框中。

要让单词 `Hello World` 出现在 F8 中，你必须省略 Python 的 `print` 命令。只需在单元格 F8 中输入 `"Hello World"`，然后通过点击绿色对勾或按 `Ctrl+Enter` 提交 Python 代码（参见图 2-18）。

![单元格 F8 的 Excel 公式栏中的 Python 代码是 "Hello World"。](img/f02xx017.jpg)

**图 2-18** 在单元格 F8 中输入不带 `print` 命令的 `"Hello World"`。

单元格 F8 现在显示正确的值（参见图 2-19），你的第一个 Python 示例就完成了。

![Excel 工作表上的单元格 F8 包含文本 Hello World。](img/f02xx018.jpg)

**图 2-19** 当你省略 `print` 命令时，正确的值会出现在单元格 F8 中。

#### 使用注释

创建 Python 代码时，考虑其他工作簿用户很重要。不熟悉 Python 的 Excel 用户可能难以理解 Python 单元格的目的。创建代码时，输入注释来说明代码的功能很有帮助。Python 可能比许多其他编程语言更容易阅读，但如果你用解释每部分目的的说明来分隔代码行，仍然有助于读者理解。Python 中的注释行以 `#` 开头。

要查看注释的工作原理，选择单元格 F8，并准备在公式栏中输入新的 Python 代码行，方法是转到你已输入的“Hello World”代码的末尾，然后按 **Enter 开始新的代码行**。展开公式栏并输入以下 Python 代码（参见图 2-20）：

```
#This Python code displays 'Hello World'
```

![单元格 F8 的 Excel 公式栏有一个 Python 提示符和两行 Python 代码。第一行是 "Hello World"，第二行是 #This Python code displays 'Hello World'。](img/f02xx019.jpg)

**图 2-20** 注释行描述了代码的功能。

注释行用于提高代码的可读性，实际上不会改变代码或输出。因此，当你提交刚刚输入的 Python 代码时，单元格 F8 中的输出不会改变。

#### 初步了解 Excel 中的 Python 错误

你之前看到，在 Excel 中的 Python 输出文本不需要 Python 的 `print` 命令。但是，Python 接口确实将 `print` 识别为一个命令，如图 2-21 所示。

![带有 Python 提示符的 Excel 公式栏显示 print 命令。Python 接口将单词 print 识别为一个函数，语法出现在 IntelliSense 中。](img/f02xx020.jpg)

**图 2-21** Python 接口识别 Python 的 `print` 命令。

某些 Python 命令在 Excel 中的 Python 前端中无法识别。一个例子是 `input` 命令。此命令在其他 Python 平台上用于接受用户响应。以下是在允许 `input` 的平台上的 Python 代码，它提示用户输入姓名，然后输出响应：

```
print("Enter your name:")
x=input()
print("Hello, " + x)
```

你已经知道在 Excel 中的 Python 需要省略 `print` 命令。你需要从之前的代码中移除它，使其看起来像这样：

```
"Enter your name:"
x=input()
"Hello, " + x
```

现在你可以指明单元格 F9 将是一个 Python 单元格，并输入修改后的 Python 代码，如图 2-22 所示。



![F02xx022：以下 Python 代码已输入到单元格 F9 的 Excel 公式栏中："Enter your name:" x=input() "Hello, " + x](img/f02xx021.jpg)

**图 2-22** 尝试使用 Python `input()` 命令

通过点击绿色对勾或按 `Ctrl+Enter` 来提交单元格 F9 中的 Python 代码。图 2-23 展示了结果在工作表中的显示方式。

![Python 代码已提交，单元格 F9 中出现 #PYTHON! 错误。](img/f02xx022.jpg)

**图 2-23** 使用 Python 命令 `input` 会导致单元格 F9 中出现 `#PYTHON!` 错误。

你已经认识了新的 Excel 函数 `PY()`，现在你又触发了新的 Excel 错误 `#PYTHON!`。因为这是一个 Excel 错误，你可以通过将鼠标悬停在警告符号上来查看问题（参见图 2-24）。

![#PYTHON! 错误旁边的警告符号显示了关联的 Excel 中的 Python 错误消息。](img/f02xx023.jpg)

**图 2-24** 将鼠标悬停在警告符号上以获取有关遇到的错误的更多信息。

当发生错误时，Python 编辑器也会出现，并显示相同的错误消息（参见图 2-25）：

```
StdinNotImplementedError: raw_input was called, but this frontend does not support input requests.
```

![Python 编辑器显示单元格 F9 中的以下代码："Enter your name:" x=input() "Hello, " + x。它还显示了一个 Python 错误和此错误消息：StdinNotImplementedError: raw_input was called, but this frontend does not support input requests](img/f02xx024.jpg)

**图 2-25** Python 编辑器显示相同的错误消息。

虽然这不是一个真正的 Python 错误（因为 `input` 是被识别的），但它是一个 Excel 中的 Python 错误。如果你输入无法识别的 Python 语法，你将触发相同的 `#PYTHON!` 错误，但你会得到不同的消息，如图 2-26 所示：

```
NameError: name 'InvalidSyntax' is not defined.
```

![Python 编辑器显示在单元格 F9 中输入的 InvalidSyntax。它还显示错误消息“NameError: name 'InvalidSyntax' is not defined.”](img/f02xx025.jpg)

**图 2-26** Python 编辑器显示输入无法识别的语法时出现的错误消息。

这显然是不同类型的消息。如果在输入 Python 代码时遇到此错误消息，你应该检查以确保输入的命令正确。（你将在本章后面了解使用 Excel 中的 Python 时遇到的其他错误代码以及如何处理它们。）

#### 了解变量

现在是时候接触与数据交互的 Python 代码了。Python 可以处理各种数据结构。例如，*变量*是你附加到对象上的一个名称，以便你可以表明它是什么并再次引用它。为了让你的代码易于阅读，你可以使用变量来命名你的数据结构。

让我们回到本章一直在使用的示例工作表中单元格 F8 的“Hello World”示例。修改 Python 代码，使其如下所示（参见图 2-27）：

```
message="Hello World"
```

![单元格 F8 的 Excel 公式栏现在包含 Python 代码 message="Hello World"。](img/f02xx026.jpg)

**图 2-27** `message` 变量命名了输出 `Hello World` 这些词的对象。

这不会影响单元格 F8 中的输出，如图 2-28 所示。

![单元格 F8 仍然显示值 Hello World。](img/f02xx027.jpg)

**图 2-28** 使用变量来标识代码不会影响单元格 F8 中的输出。

如果你移动到单元格 G8 并将其指定为 Python 单元格，你可以引用变量 `message`（参见图 2-29）。

![注意图标。](img/note.jpg) 注意

请记住，Python 区分大小写，因此，例如，`message` 和 `Message` 不会被解释为同一个变量。

![当变量 message 输入到 Python 单元格 G8 时，IntelliSense 识别该变量。](img/f02xx028.jpg)

**图 2-29** 变量 `message` 现在在 Python 单元格中被识别。

IntelliSense 识别变量 `message`。当你提交 Python 代码时，单元格 G8 也包含输出 `Hello World`（参见图 2-30）。

![单元格 G8 也包含文本 Hello World。](img/f02xx029.jpg)

**图 2-30** 变量链接到输出 `Hello World`。

在选择变量名时，你必须遵循以下规则：

*   变量名必须以字母或下划线（`_`）开头。

*   变量名只能包含字母、数字和下划线。不能包含空格。

*   变量不能与关键字同名。例如，为 `True` 赋值将导致错误。

*   虽然你可以使用 Python 函数名作为变量名，但不建议这样做，因为这可能会引起混淆。

变量采用其附加对象的数据类型，并且你可以重新分配变量。如果你将变量重用于具有不同数据类型的对象，变量的数据类型也会随之改变。

#### 理解计算顺序

在一段 Python 代码中，很容易看出哪个变量定义在前。但是，当你在 Excel 中跨多个单元格和工作表使用 Python 时，Python 代码的顺序是怎样的？

在你刚刚完成的示例中，单元格 G8 在单元格 F8 的右侧，并且在单元格 F8 中定义的变量在单元格 G8 中被识别。现在，为单元格 E8 准备 Python 代码，并在该单元格中输入变量 `message`。如图 2-31 所示，变量 `message` 在单元格 E8 中未被识别。

![Python 单元格 E8 在 IntelliSense 中不显示 message 变量，因为它未被识别。](img/f02xx030.jpg)

**图 2-31** 变量 `message` 在单元格 E8 中未被识别。

对于 Excel 中的 Python，单元格 E8 在单元格 F8 之前。因此，在这种情况下，尝试在 E8 中使用来自 F8 的变量会导致 Python 错误，如下列消息所示（参见图 2-32）：

```
NameError: name 'message' is not defined.
```

![Python 编辑器为单元格 E8 显示 Python 错误和错误消息。](img/f02xx031.jpg)

**图 2-32** 尝试在单元格 E8 中使用变量 `message` 会导致错误。

计算顺序是从左到右、从上到下。这种从左到右的顺序也适用于工作簿中的工作表。这意味着在移动包含 Python 代码的工作表时必须小心。

#### 输入列表

既然你已经了解了 Python 计算的顺序和变量名的重要性，你可以开始使用 Excel 中的 Python 输入数据了。让我们从 Excel 和 Power Query 中熟悉的概念开始：列表。

列表简单且非常有用。它可以被视为单列或单行数据。它可能包含具有不同数据结构的数据对象。创建列表的 Python 语法使用方括号（`[]`）。

尝试创建一个数字列表，在单元格 E12 中输入以下 Python 代码（参见图 2-33）：

```
numbers_list=[1,2,3,4,5]
```

![单元格 E12 的 Excel 公式栏显示 Python 代码 numbers_list =[1,2,3,4,5]。](graphics/f02xx032.jpg)

**图 2-33** 输入数字列表。

使用 Excel 值视图，你会看到列表从单元格 E12 溢出，如图 2-34 所示。（*溢出*是指公式在单元格 E12 中，但结果溢出到周围的单元格——在这种情况下是 E13:E16。）

![工作表上的单元格 E12 包含一个溢出区域，其中包含数字 1、2、3、4 和 5。](img/f02xx033.jpg)

**图 2-34** Excel 值视图显示列表从 E12 溢出。



你可能已经习惯在 Power Query 的 M 代码中创建列表。Python 中的一个区别在于范围生成列表的方式。要使用范围，必须使用 Python 嵌套函数 `list(range)`。例如，图 2-35 展示了函数 `numbers_list=list(range(1,5))` 的用法。

![单元格 E12 的 Python 公式已更改为 numbers_list=list(range(1,5))。](img/f02xx034.jpg)

**图 2-35** 使用 Python 命令 `list(range)` 创建列表

如果你使用方法 `numbers_list=list(range(1,5))`，生成的范围会延伸到 `range()` 函数第二个参数之前的数字（参见图 2-36）。也就是说，列表不包含第二个参数，在本例中即数字 5。

![工作表上的单元格 E12 包含数字 1、2、3 和 4 的溢出范围。](img/f02xx035.jpg)

**图 2-36** 使用 `list(range)` 创建列表时，列表不包含第二个参数。

你已经以 Excel 值的形式查看了列表。现在将视图更改为 Python 对象视图，如图 2-37 所示。（注意在图 2-36 中，第 8 行和第 9 行被隐藏，以便我们专注于单元格 E12。）

![Excel 公式栏旁边的图标已更改为显示 Python 对象视图。工作表上的单元格 E12 包含单词 list。](img/f02xx036.jpg)

**图 2-37** 将视图更改为 Python 对象视图时，你会在单元格 E12 中看到 `list`。

一个插入数据图标出现在列表旁边（参见图 2-38）。你可以点击它查看更多信息。

![一个图标位于包含 Python 对象的单元格的右上角。它看起来像一个带有加号的列。它被称为插入数据图标，描述为“将数据提取到单元格”。](img/f02xx037.jpg)

**图 2-38** 插入数据图标可用于 Python 对象。

点击 **插入数据** 图标以打开如图 2-39 所示的菜单。

![列表对象旁边有一个菜单，菜单项包括操作、显示数据类型卡、字段和几个属性。](img/f02xx038.jpg)

**图 2-39** 插入数据图标菜单

你使用此菜单中字段下的选项将数据输入到下一个可用的 Excel 单元格。以下属性在图 2-40 中使用：

*   `arrayPreview`，类似于 Excel 值视图，用于单元格 F12。

*   `Python_str`，Python 语法中的列表，用于单元格 G12。

*   `Python_type`，Python 对象类型，用于单元格 H12。

*   `Python_typeName`，Python 对象的名称，用于单元格 I12。

![字段属性选项显示在单元格 F12 到 I12 中。F12 是溢出的列表值，G12 是 Python 语法 [1,2,3,4]，H12 是 <class 'list'>，I12 是 list。](graphics/f02xx039.jpg)

**图 2-40** 插入数据菜单中的字段属性选项显示在单元格 F12 到 I12 中。

此信息使用新的 Excel 函数显示在 Python 单元格中：

*   单元格 F12 中的 `=E12.arrayPreview`

*   单元格 G12 中的 `=E12.Python_str`

*   单元格 H12 中的 `=E12.Python_type`

*   单元格 I12 中的 `=E12.Python_typeName`

确保你仍然选中单元格 E12，返回 **插入数据** 菜单，然后选择 **显示数据类型卡**。图 2-41 显示了出现的数据类型卡。数据类型卡允许你查看 Python 对象中的数据——在本例中是列表对象。在此示例中，数据位于一个 4x1 的列表中，你可以看到所有数据，而无需将其提取到单元格中。

![数据类型卡显示在 Python 列表对象旁边。它以列的形式显示数据值，标题为 4x1 list。Anaconda 名称和徽标出现在卡片底部。](img/f02xx040.jpg)

**图 2-41** 插入数据菜单允许你查看数据类型卡。

访问单元格 E12 数据类型卡的另一种方法是右键单击此单元格并选择 **显示数据类型卡**（参见图 2-42）。

![图像](img/f02xx041.jpg)

**图 2-42** 快捷菜单允许你访问数据类型卡。

访问数据类型卡最简单的方法可能是点击 Python 对象图标，或者如你在图 2-43 中所见，使用键盘快捷键 **Ctrl+Shift+F5**。

![将鼠标悬停在 Python 单元格上时，你会看到显示卡片的选项和键盘快捷键 Ctrl+Shift+F5。](img/f02xx042.jpg)

**图 2-43** 点击 Python 对象图标也会显示数据类型卡。

你也可以在 Python 编辑器中查看 Excel 数据，如图 2-44 所示。（我们将在第 4 章中更详细地介绍 Python 编辑器。）这是除公式栏外唯一显示变量名的地方。

![Python 编辑器显示单元格 E12 中的 Python 代码以及生成的四行一列的列表。](img/f02xx043.jpg)

**图 2-44** Python 编辑器显示 Python 语法、Python 对象和 Excel 值。

你可以通过引用变量名向列表添加数据。在单元格 J12 中输入以下 Python 代码：

```
numbers_list.append(5)
numbers_list
```

因为你是向现有变量添加内容，所以不需要输入新变量，但你需要添加一行 Python 代码来输出现有变量。图 2-45 显示了 Excel 值视图中的结果：值 `5` 被添加到 `numbers_list` 的末尾。

![Excel 公式栏显示单元格 J12 的 Python 代码。在单元格 J12 中，一个垂直显示的列表包含数字 1、2、3、4 和 5。](img/f02xx044.jpg)

**图 2-45** 通过使用变量名向现有列表追加值

可以创建嵌套列表。我们的下一个示例展示了嵌套列表和数组之间的区别。在单元格 K12 中输入以下 Python 代码：

```
number_nested_list = [[1,2],[3,4],[5,6]]
```

图 2-46 显示了 Excel 值视图中的结果。

![Excel 公式栏显示单元格 K12 的 Python 代码。在单元格 K12 中，显示了一个嵌套列表；该列表包含成对显示的数值 1、2、3、4、5 和 6，共三行。Python 编辑器也显示了单元格 K12 中的 Python 代码，并指出结果是溢出值。](img/f02xx045.jpg)

**图 2-46** 输入嵌套列表

数字 1 到 6 现在以三行成对显示。虽然嵌套列表看起来像数组，但它具有列表的属性。为了理解我们的意思，在单元格 M12 中，使用以下 Python 代码将 `number_nested_list` 与其自身相加：

```
number_nested_list+number_nested_list
```

图 2-47 显示了结果。更多的值被添加到列表中，现在有六行；列表中的值没有相加。数组可以处理算术运算，而列表（即使是嵌套列表）则不能。从数学上讲，数组与矩阵相关。

![单元格 M12 的 Excel 公式栏包含 Python 代码。在单元格 M12 中，显示了一个包含数值 1、2、3、4、5 和 6 的嵌套列表，数字成对显示，然后在六行中重复。Python 编辑器也显示了单元格 M12 中的 Python 代码，并指出结果是溢出值。](img/f02xx046.jpg)

**图 2-47** 嵌套列表的行为不像数组。

Python 库 NumPy 允许你定义数组并在复杂数学和统计操作中使用它们。接下来我们将介绍它以及其他预加载的 Python 库。

### 预加载 Python 库的快速预览



在我们具体探讨 NumPy 库之前，需要简要介绍你可能会遇到的 Python 库基础知识。*Python 库*是一组可重用的代码模块、函数和其他 Python 对象的集合。Python 标准库是用 C 语言编写的，始终随 Python 一起分发。你将在下一章中更深入地了解 Python 库。现在，让我们专注于使用 Python 读取 Excel 数据所需的库。

Python in Excel 中预加载的库是因其适合处理 Excel 数据而被选中的。要打开初始化窗格（你可以在其中查看预加载的库），请点击**公式**选项卡中 **Python** 部分的**初始化**按钮（参见图 2-48）。

![Excel 功能区的公式选项卡，其中初始化按钮被选中。显示的工具提示建议你可以调整 Python in Excel 的默认设置和配置详情，例如导入开源 Python 库。](img/f02xx047.jpg)

**图 2-48** **公式**选项卡中 Python 部分的初始化按钮可打开初始化窗格。

图 2-48 中显示的工具提示表明你可以更改默认设置。在撰写本文时，这些详细信息仅供参考。

初始化窗格显示了已加载的库（参见图 2-49）。

![初始化窗格显示了 NumPy、pandas、matplotlib.pyplot、statsmodels、seaborn、excel 和 warnings 的预加载 import 语句。还显示了 xl() 函数的默认转换为 excel.set_xl_scalar_conversions(excel.convert_to_scalar) 和 excel.set_xl_array_conversions(excel.convert_to_dataframe)。窗格底部的提示说明初始化设置当前为只读。它还提到你可以通过创建一个单独的工作表（作为工作簿中的第一个工作表）并在该工作表上输入所需的 import 语句和设置来绕过此限制。提示还提醒你，Python 公式按行优先顺序计算，然后按工作表顺序计算，因此第一个工作表上的代码最先运行。](img/f02xx048.jpg)

**图 2-49** 初始化窗格在只读环境中显示初始化设置。

你可以在初始化窗格中看到，加载库的 Python 语法是 `import` *`library_full_name`* `as` *`library_alias`*。你还可以看到这些库当前已预加载：

*   **NumPy：** 此库允许你执行数学和逻辑操作，使用数组而非你已经见过的更繁琐的 Python 列表。

*   **pandas：** 此库建立在 NumPy 库之上，专为数据操作和数据分析而设计。pandas DataFrame 类似于 Excel 工作表中的数据，是将 Excel 数据作为 Python 对象读取的关键。DataFrame 包含二维数据和数据标签。

*   **Matplotlib：** 此库允许你快速创建绘图。你将在本书后面的某些示例中使用它。

*   **statsmodels：** 顾名思义，此库用于创建和分析统计模型。

*   **seaborn：** 此库包含使用 matplotlib.pyplot 的函数，以提供对更复杂和多样化可视化的访问。

其余的库和设置允许 Python in Excel 正常运行并与用户界面交互。你将在下一章中了解更多关于每个库可用的功能，并尝试一些示例。我们这里关注的库是 NumPy。

### 使用 NumPy 库定义数组

如前所述，预加载的 Python 库 NumPy 允许你定义数组。我们现在来看看 NumPy 中可用的数组。在以下示例中，你将输入一些简单的数组并查看它们如何交互。虽然数组通常用于数学运算，但在第一个示例中，你将输入数字和字符。语法类似于嵌套列表的语法，但它被包含在 `np.array` 函数中，其中 `np` 是 NumPy 库的简称或别名。

在这个示例中，你将输入迄今为止最长的 Python 代码行：

```
array1 = np.array([["Red","Orange","Yellow","Green","Blue","Indigo","Violet"],[1,2,3,4,5,6,7]])
```

如何输入如此长的代码行？你可以通过两种方式完成：要么确保不在此代码的各部分之间按 Enter 键，要么拆分该行的显示方式。让我们看看如何做到这一点。

#### 在 Python 中添加换行符

Python 被设计为易于使用，并且通常提供多种方式来完成同一任务。例如，它提供了两种拆分一行的方法：

*   你可以明确定义希望在哪里拆分该行。

*   当 Python 预期该行将继续时，你可以使用隐式拆分。

图 2-50 显示了前面提到的 `array1` 代码作为一行输入或复制到单元格 E21 中。

![单元格 E21 的 Excel 编辑栏包含作为一行输入的 array1 代码，并换行显示为三行。](img/f02xx049.jpg)

**图 2-50** `array1` 的代码作为单行代码输入。

代码的外观会因你的显示设置而异。单行 Python 代码可能会在 Excel 编辑栏中显示为多行。Python 编辑器显示 Python 行号，因此你可以看到每行中的 Python 代码（参见图 2-51）。

![Python 编辑器在行号 1 旁边显示单元格 E21 的 Python 代码。结果显示为 ndarray。](img/f02xx050.jpg)

**图 2-51** `array1` 的代码全部位于 Python 代码的第 1 行，即使它在编辑栏中占用了三行。

要控制代码在行间的断开位置并提高可读性，你可以使用反斜杠（`\`）。以下示例故意使用过多的换行来展示如何使用它们：

```
array1 = np.array([ \
             [ "Red","Orange",   \
              "Yellow","Green",         \
               "Blue","Indigo",         \
               "Violet"                 \
                                     ], \
             [1,2,3,4,5,6,7]])
```

图 2-52 显示了此代码在编辑栏中的样子，此处编辑栏已扩展以显示所有代码。

![单元格 E21 的 Excel 编辑栏显示 Python 代码已使用反斜杠字符拆分为七行，表明代码将在前六行的末尾继续。](img/f02xx051.jpg)

**图 2-52** 反斜杠可用于更改代码的显示方式。

在 Python 编辑器中，代码现在位于不同的行号上（参见图 2-53）。

![Python 编辑器显示单元格 E21 中的 Python 代码现在位于七行而不是一行。](img/f02xx052.jpg)

**图 2-53** 反斜杠将后续代码移至下一行，但通过指示代码将继续来保持代码的完整性。

由于 Python 的编程方式，你也可以在逻辑点将代码拆分成多行。例如，如果你删除第一个方括号后的反斜杠，如图 2-54 所示，代码仍然可以成功求值。

![Python 编辑器显示单元格 E21 中的 Python 代码可以在左方括号后隐式拆分，代码的下一部分将出现在下一行。](img/f02xx053.jpg)

**图 2-54** 第 1 行的左方括号告诉 Python 代码将在下一行继续。



事实上，由于本例中所有的续行都发生在括号内，因此它们都可以被移除（参见图 2-55）。圆括号和花括号的情况也是如此。以这种方式拆分代码，可读性会大大提高。

![Python 编辑器显示，如果移除反斜杠符号，单元格 E21 中的 Python 代码可以被隐式拆分，因为拆分点都发生在左括号之后和右括号之前。](img/f02xx054.jpg)

**图 2-55** Python 允许在所有类型的括号内拆分代码以提高可读性。

![提示图标。](img/tip.jpg) 提示

如果你为了可读性而拆分代码，请使用括号内的隐式换行。如果在拆分一行代码后遇到语法错误，你可以采用反斜杠的方法。

缩进是 Python 代码中的一个重要概念。本例中的缩进使得这个用于创建数组的单条 Python 命令具有可读性。本例遵循一条重要的 Python 规则，即第一行不能缩进。要查看如果第一行缩进会发生什么，请参见图 2-56，该图显示了 Python 编辑器中单元格 E21 的 Python 代码第一行被缩进的情况。这会产生一个错误，并显示以下错误消息：

```
IndentationError: unexpected Indent (4036100023.py,line 1)
```

![Python 编辑器显示单元格 E21 中的 Python 代码第一行被缩进。这会产生一个错误。](img/f02xx055.jpg)

**图 2-56** Python 代码的第一行绝不允许缩进。

错误消息表明存在意外的缩进。你可以通过移除第一行代码前的空格来轻松修正此问题。

我们将在本章后面讨论更复杂的 Python 代码时，进一步了解多条 Python 命令的缩进及其影响。

#### 查看数组的属性

既然你已经创建了第一个数组并整理了 Python 代码，你就可以研究你的创作了。使用 Excel 值视图查看单元格 E21 中的数据（参见图 2-57）。

![单元格 E21 包含一个数组，第一行是颜色红、橙、黄、绿、蓝、靛、紫，第二行是数字 1、2、3、4、5、6、7。](img/f02xx056.jpg)

**图 2-57** 使用 Excel 值视图查看数组会导致数组值溢出。

`np.array` 函数创建了一个数组，其中第一个列表的值位于第二个列表的值上方的一行中。当你使用 Python 对象视图时，可以访问数据类型卡来查看 Python 对象的属性（参见图 2-58）。

![单元格 E21 中 Python 对象的数据类型卡显示它是一个 2x7 的 ndarray。一个表格显示了数组中的值。](img/f02xx057.jpg)

**图 2-58** 查看 ndarray 的数据类型卡

请注意，本例中的 Python 对象称为 ndarray。*ndarray* 是 N 维数组，是一种多维数组，通常包含相同大小和类型的元素。我们很快将讨论数值型 ndarray 的操作，但首先处理不同的数据类型以了解列表的排列方式是很有用的。要将它们并排显示在列中，你可以在单元格 E25 中输入一个新的 ndarray `array2`，它由成对的列表组成（参见图 2-59）：

```
array2  = np.array([
             ["Red",1],
             ["Orange",2],
             ["Yellow",3],
             ["Green",4],
             ["Blue",5],
             ["Indigo",6],
             ["Violet",7]])
```

![单元格 E25 的 Excel 公式栏包含 array2 的 Python 代码，该代码已被隐式拆分为八行。](img/f02xx058.jpg)

**图 2-59** 使用每个列表中的数据对创建 ndarray

你可以使用 Excel 值视图查看单元格 E25，以列的形式查看 `array2` 的值（参见图 2-60）。

![单元格 E25 包含一个 ndarray，其中第一列包含单词 Red、Orange、Yellow、Green、Blue、Indigo 和 Violet，第二列包含数字 1、2、3、4、5、6 和 7。](img/f02xx059.jpg)

**图 2-60** 使用每个列表中的数据对创建的 ndarray 会生成数据列。

你可以查看相应对象的数据类型卡，以查看数据现在存储在一个 7x2 的 ndarray 中（参见图 2-61）。

![单元格 E25 中 Python 对象的数据类型卡显示一个 7x2 的 ndarray 和一个包含数组值的表格。](img/f02xx060.jpg)

**图 2-61** 使用每个列表中的数据对创建的 ndarray 会生成一个 7x2 的 ndarray。

#### 尝试数组示例

既然你知道如何将数据组织成 ndarray，你就可以尝试创建一些数值型 ndarray 并执行一些简单的操作。

在单元格 E33 中，输入以下 Python 代码以创建一个列格式的简单 ndarray：

```
num_array1 = np.array([1,2,3,4,5])
```

生成的 ndarray 是图 2-62 中所示的列向量。

![单元格 E33 的 Excel 公式栏包含 num_array1 的 Python 代码。单元格 E33 包含列中的 ndarray 值 1、2、3、4 和 5。](img/f02xx061.jpg)

**图 2-62** 列格式的数值型 ndarray

接下来，在单元格 G33 中输入以下代码，创建另一个行格式的数值型 ndarray：

```
num_array2 = np.array([[1,2,3,4,5]])
```

图 2-63 显示了生成的行向量。

![单元格 G33 的 Excel 公式栏包含 num_array2 的 Python 代码。单元格 G33 包含行中的 ndarray 值 1、2、3、4 和 5。](img/f02xx062.jpg)

**图 2-63** 行格式的数值型 ndarray

现在让我们使用另一个 NumPy 函数 `np.dot()` 来乘以向量。向量必须按正确的顺序相乘。让我们先尝试错误的顺序，看看会产生什么错误消息。检查这些简单示例中的错误消息将使你在更复杂的代码中更容易发现问题。

在单元格 E39 中输入以下 Python 代码：

```
array_dot_result = np.dot(num_array1,num_array2)
```

如图 2-64 所示，Python 编辑器显示以下错误消息：

```
ValueError: shapes (5,) and (1,5) not aligned: 5 (dim 0) != 1(dim 0)
```

![Python 编辑器显示计算单元格 E39 中 array_dot_result 的 Python 代码。发生了一个 Python 错误。](img/f02xx063.jpg)

**图 2-64** 数组在相乘之前必须对齐。

5x1 向量的形状是 (5,)，因为 Python 将其视为一维数组。如果你需要乘以这些数组，你需要使用更多的 NumPy 功能来重塑数组。然而，本例的重点不是解决错误，而是识别它。

如果你改变向量的顺序并输入以下代码，就可以乘以这些数组：

```
array_dot_result = np.dot(num_array2,num_array1)
```

图 2-65 显示了结果。

![Python 编辑器显示计算单元格 E39 中 array_dot_result 的 Python 代码。显示的结果是 55。](img/f02xx064.jpg)

**图 2-65** 对齐的数组可以相乘。

现在相应的形状 (1,5) 和 (5,) 已对齐，计算结果为 55（=(1x1)+(2x2)+(3x3)+(4x4)+(5x5)）。结果的数据类型卡显示一个 1x1 的 ndarray（参见图 2-66）。

![单元格 E39 中 Python 对象的数据类型卡显示一个 1x1 的 ndarray 和一个包含一行一列的表格。](img/f02xx065.jpg)

**图 2-66** 结果是一个 1x1 的 ndarray。

只要你遵循对齐规则，就可以乘以任何数组。例如，你可以通过在单元格 E41 中输入以下代码来创建一个 3x3 的 ndarray：

```
num_array3 = np.array([[1,2,3],[4,5,6],[7,8,9]])
```

图 2-67 显示了结果。



![单元格 E41 的 Excel 公式栏中包含用于计算 `num_array3` 的 Python 代码。单元格 E41 包含一个数组，其中第一行包含值 1、2 和 3；第二行包含值 4、5 和 6；第三行包含值 7、8 和 9。](img/f02xx066.jpg)

**图 2-67** 创建一个 3x3 的 ndarray

你可以通过在单元格 I41 中输入以下代码来创建一个 3x1 的 ndarray：

```
num_array4 = np.array([1,2,3])
```

图 2-68 展示了结果。

![该单元格的 Excel 公式栏中包含用于计算 `num_array4` 的 Python 代码。单元格 I41 包含一个单列的 ndarray，其中包含值 1、2 和 3。](img/f02xx067.jpg)

**图 2-68** 创建一个 3x1 的 ndarray

现在你可以在单元格 K41 中使用 `np.dot()` 来乘以这些数组：

```
array_dot_result2 = np.dot(num_array3,num_array4)
```

图 2-69 展示了结果——另一个 3x1 的数组：

```
14 =(1x1)+(2x2)+(3x3)
32 =(1x4)+(2x5)+(3x6)
50 =(1x7)+(2x8)+(3x9)
```

![单元格 K41 的 Excel 公式栏中包含用于计算 `array_dot_result2` 的 Python 代码。单元格 K41 包含一个单列的 ndarray，其中包含值 14、32 和 50。](img/f02xx068.jpg)

**图 2-69** 使用 `np.dot()` 乘以数组

你在本节中完成的示例很简单，但它们具有可扩展性。你可以使用 NumPy 库函数来操作海量数据数组。你将在第 3 章“使用 Python 库”中看到更多 NumPy 示例。

### 访问 Excel 实体

在本章中，你通过直接向 Python 单元格输入数据来创建了 Python 对象。现在让我们继续操作 Excel 工作簿中的其他数据。你可能还记得，pandas 是预加载的 Python 库之一。pandas 库的目的是共享有助于操作和分析数据的代码。特别是，pandas DataFrame 对于 Excel 中的 Python 至关重要；它使你能够处理表格数据。DataFrame 的行、列和列标题非常适合存储和分析 Excel 数据。

pandas 会尝试推断数据的数据类型，这在简单情况下效果很好，正如你将看到的。在本节中，你将了解如何使用数据类型卡和 Python 编辑器来检查 DataFrame，以熟悉与存储在 Python 对象中的 Excel 实体相关的属性。在本节中，你还将遇到 DataFrame 的一维形式，称为 series。

#### 使用 Python `xl()` 函数提取 Excel 数据

要将 Excel 数据提取到 pandas DataFrame 中，你需要使用一个特定的 Python 函数 `xl()`，这是 Excel 中的 Python 所独有的。其语法如下：

```
xl("source", headers = True/False)
```

在此语法中，`source` 是 Excel 对象，可以通过单元格引用或 Excel 标识符来标识。`headers` 选项是一个布尔值。

你可能熟悉在 Excel 中使用“插入表格”来创建表格。`headers` 参数类似于指定表格中是否存在列标题的选择。如果 `headers` 为 `True`，则 Excel 数据的第一行将用作标题。输出是一个 DataFrame 对象，尽管根据源的不同，它也可能是一个 series 或一个标量（即单个值）。在本节中，你将为不同的 Excel 对象创建示例并探索结果。

指定一个变量赋值给 DataFrame 对象是一个好习惯，你将使用以下语法来完成此操作：

```
x=xl("source", headers = True/False)
```

其中 `x` 是你用于标识 Python 对象的变量。

![注意图标。](img/note.jpg) 注意

对于本节中的 Excel 实体，你将使用工作簿 `SP Python in Excel Example.xlsm`，其中包含来自 Microsoft AdventureWorks 数据集的一些示例数据。

#### 处理单元格

最小的 Excel 实体是单个单元格。在本节中，我们将研究如何将 Excel 单元格中的数据提取到 Python 对象中。图 2-70 展示了“Range Data”工作表，其中包含一个尚未转换为表格的数据集。

![“Range Data”工作表包含一个按列排列的数据集。标题为 Year、Category、Product、Sales 和 Rating。此数据集中的所有数据都与自行车相关。](img/f02xx069new.jpg)

**图 2-70** “Range Data”工作表中的数据尚未转换为表格。

在单元格 O10 中输入以下 Python 代码以选择单元格 F11 中的数据：

```
df_single_cell = xl("F11")
```

图 2-71 展示了公式栏中的此 Python 代码以及工作表中的结果。

![注意图标。](img/note.jpg) 注意

你不需要输入等号 (=) 之后的语法。相反，你可以选择单元格，Excel 中的 Python 将为你生成语法。

![Excel 公式栏包含用于从单元格 F11 提取数据的 Python 语法。单元格 O10 中的结果是 2025，这是单元格 F11 中的年份值。](img/f02xx070new.jpg)

**图 2-71** 当 Python 读取单个 Excel 单元格时的 Python 对象显示该单元格的值。

数据类型卡表明，由于你提取了一个数值，它已被识别为整数（参见图 2-72）。

![单元格 O10 的数据类型卡显示其 Python 字符串值为 2025，其 Python 类型属于 'int' 类，Python 类型名称为 int。](img/f02xx071new.jpg)

**图 2-72** 当 Python 读取一个没有小数点的单个数值单元格时，Python 对象是一个整数。

如果你将 Python 语法更改为选择单元格 J11 中的数据，结果数据类型卡将对应于浮点数。Excel 格式被忽略，数据值被提取为 0.75 而不是 75%（参见图 2-73）。

![单元格 O10 的数据类型卡现在显示其 Python 字符串值为 0.75，其 Python 类型属于 'float' 类，Python 类型名称为 float。](img/f02xx072.jpg)

**图 2-73** 当 Python 读取一个带有小数点的单个数值单元格时，Python 对象是一个浮点数。

单个单元格的 Python 对象对应于单元格中找到的数据。文本单元格被读取为 Python 字符串。例如，如果你修改 O10 中的 Python 代码以从 H11 提取数据，该字符串的值将为 `Chains`（参见图 2-74）。

![单元格 O10 的数据类型卡现在显示其 Python 字符串值为 Chains，其 Python 类型属于 'str' 类，Python 类型名称为 str。](img/f02xx073.jpg)

**图 2-74** 当 Python 读取单个文本单元格时，Python 对象是一个字符串。

最后，让我们看看 Python 如何在单个单元格示例中识别日期。在单元格 K10 中添加标题 `Dates`，并在单元格 K11 中输入日期 `01 January 2025`。然后将单元格 O10 中的 Python 代码更改为从单元格 K11 提取数据。图 2-75 展示了结果。

![单元格 O10 的数据类型卡现在显示其 Python 字符串值为 2025-01-01 00:00:00，其 Python 类型属于 'datetime.datetime' 类，Python 类型名称为 datetime。](img/f02xx074new.jpg)

**图 2-75** 当 Python 读取包含日期的单个单元格时，Python 对象是一个 `datetime` 对象。

单个单元格值的示例演示了 Python 如何从数据值解释数据类型。检测日期的方式是 Excel 中 Python 的一个有用特性。你将在本章后面了解更多关于 `datetime` 对象的知识。接下来，我们将看一些提取多个单元格的示例。

##### 使用连续区域

*连续区域*是直接相邻的一组单元格。以“Range Data”工作表上的数据为参考，`F11:J12` 是连续的，但 `F11:J11, H12` 则不是。

在单元格 O12 中输入以下 Python 代码以从区域 `F10:J18` 提取数据：



```
df_contig_range = xl("F10:J18",headers = True)
```

图 2-76 展示了 Python 代码及其结果。

![注意图标。](img/note.jpg) 注意

正如你可以选择单个单元格而不是在等号后输入代码一样，你也可以选择一个区域而不是在等号后输入代码。

![单元格 O12 的 Excel 公式栏包含用于从单元格 F10 到 J18 提取数据的 Python 代码。单元格 O12 中的结果是一个 DataFrame。](img/f02xx075new.jpg)

**图 2-76** 当 Python 读取一个连续区域时，Python 对象是一个 DataFrame。

请注意，当你选择该区域时，第二个参数 `headers=True` 会包含在生成的语法中。图 2-77 中的数据类型卡片显示了一个 8x5 的 DataFrame，其中包含了数据的标题。行号也包含在卡片中，但不在 8x5 DataFrame 的五列中。该卡片已通过拖动右下角展开。

![单元格 O12 的数据类型卡片已展开，显示了区域中的所有数据和区域中的标题。](img/f02xx076new.jpg)

**图 2-77** 连续区域 `F10:J18` 的数据类型卡片显示了一个 8x5 的 DataFrame。

数据类型的确定方式与单个单元格示例中的方式大致相同。`Year` 和 `Sales` 是右对齐的数字列，`Category` 和 `Product` 是左对齐的文本，而 `Rating` 列中的小数点得以保留，表明它是一个浮点数。

单元格 `O12` 的 Excel 值从单元格 `O12` 溢出（参见图 2-78）。

![显示了原始 Excel 数据，以及包含区域 F10:J18 中数据的 DataFrame 的 Excel 值。](img/f02xx077new.jpg)

**图 2-78** 8x5 DataFrame 的 Excel 值从单元格 `O12` 溢出。

修改单元格 `O12` 中的 Python 代码，使其不输入第二个参数 `headers=True`：

```
df_contig_range = xl("F10:J18")
```

在 Excel 值视图中，结果看起来相同（参见图 2-79）。

![单元格 O12 的 Excel 公式栏包含不带 headers 参数的 Python 代码，DataFrame 的 Excel 值看起来与定义 headers 参数时相同。](img/f02xx078new.jpg)

**图 2-79** 当未定义 `headers` 参数时，从单元格 `O12` 溢出的 Excel 值保持不变。

切换到 Python 对象视图。数据类型卡片在第一行显示了标题详情，现在 DataFrame 是 9x5（参见图 2-80）。

![单元格 O12 的数据类型卡片显示了一个 9x5 的 DataFrame，其中第一行包含标题值。第一行的数据是左对齐的，因为它是文本，而其他数据反映了 8x5 DataFrame 上的数据类型。](img/f02xx079new.jpg)

**图 2-80** 单元格 `O12` 的数据类型卡片显示了一个 9x5 的 DataFrame，其中第一行包含标题值。

你可以得出结论：如果你将 `headers` 参数的值定义为 `True`，则数据的第一行将被视为 DataFrame 中的标题。

现在，修改单元格 `O12` 中的 Python 代码，删除等号右侧的所有内容，然后通过从工作表中选择数据 `F11:J18`（而不是通过键入区域）来选择另一个连续区域。图 2-81 展示了选择过程和生成的 Python 代码。

![单元格 F11:J18 被高亮显示，单元格 O12 的 Excel 公式栏包含 Python 代码 df_contig_range = xl(F11:J18, headers=True)。](img/f02xx080new.jpg)

**图 2-81** 所选数据不包含标题值，但 Python 代码中生成了 `headers=True`。

此示例表明，当你选择要提取到 DataFrame 的 Excel 数据时，默认行为是 `headers` 参数值默认为 `True`。因此，包含提取数据的 DataFrame 的维度为 7x5，其中第一行数据位于标题中（参见图 2-82）。这是在选择要提取到 Python 对象的数据时需要注意的一点。

![数据类型卡片显示了一个 7x5 的 DataFrame，包含七行数据。第一行数据出现在标题中。](img/f02xx081new.jpg)

**图 2-82** 所选数据不包含标题值，但由于 `headers=True`，第一行数据位于标题中。

现在删除第二个参数，使公式如下所示：

```
df_contig_range = xl("F11:J18")
```

数据类型卡片现在显示一个 8x5 的 DataFrame，标题信息包含列的数字（参见图 2-83）。默认情况下，如果未指定 `headers` 参数，则此参数的值为 `False`。

![数据类型卡片显示了一个 8x5 的 DataFrame，包含八行数据。第一行数据出现在 DataFrame 的第一行，标题为 0、1、2、3 和 4。](img/f02xx082new.jpg)

**图 2-83** 所选数据不包含标题值，并且未定义 `headers` 参数，因此第一行数据位于 DataFrame 的第一行。

这些示例帮助你理解将 Excel 数据提取到 DataFrame 时的默认行为。默认情况下，如果你选择数据而不是将其作为公式输入，则数据的第一行会出现在标题中。如果你将数据作为公式输入而未指定 `headers` 参数，则所有数据都会出现在 DataFrame 行中。随着你的 Python 代码变得越来越复杂，注意 `headers` 参数非常重要。

##### 引用 DataFrame

在我们一直在处理的示例中，变量 `df_contig_range` 允许你在其他 Python 代码中使用该 DataFrame。你可以在单元格 `O21` 中输入以下代码，以访问已提取到由 `df_contig_range` 标识的 Python 对象的数据：

```
df_point_at_contig_range = df_contig_range
```

图 2-84 展示了结果，使用了单元格 `O12` 和 `O21` 的 Excel 值视图。

![工作表显示了原始数据以及单元格 O12 和 O21 的 Excel 值视图。从每个单元格溢出的数据是相同的。](img/f02xx083new.jpg)

**图 2-84** 单元格 `O21` 访问了在单元格 `O12` 中定义的变量 `df_contig_range`。

在 Excel 中的 Python 中，也可以指向其他单元格中的数据，包括包含 Python 对象的单元格。但是，你必须小心使用此方法。结果可能会因原始 Python 单元格的显示方式而异。为了了解为什么在使用 Excel 单元格引用引用 Python 对象时需要小心，请输入以下 Python 代码，其中原始 Python 对象位于单元格 `O12`，你在单元格 `O21` 中引用该对象：

```
df_point_at_contig_range = xl("O12")
```

图 2-85 展示了结果：原始 Python 对象显示在单元格 `O12` 中，Excel 值显示在单元格 `O21` 中。

![工作表显示了原始数据和单元格 O12 中的 Python 对象。单元格 O21 的 Excel 值显示为溢出区域。](img/f02xx084new.jpg)

**图 2-85** 单元格 `O21` 显示溢出区域，该区域与单元格 `O12` 中 Python 对象的 Excel 值相同。

但是，如果你将单元格 `O12` 更改为显示 Excel 值，则结果会发生变化，如图 2-86 所示。现在单元格 `O21` 中只出现一个值。

![工作表显示了原始数据以及单元格 O12 和 O21 的 Excel 值视图。数据从单元格 O12 溢出，但单元格 O21 仅选择值 2025。](img/f02xx085new.jpg)

**图 2-86** 当从 `O12` 提取数据时，单元格 `O21` 仅选择溢出区域的第一个值。

使用动态数组，你可以在单元格引用后添加井号 (`#`) 来选择所有溢出的数据（参见图 2-87）。（你将在本章后面了解更多关于动态数组的属性。）



![工作表显示原始数据以及从单元格 O12 选中的溢出范围。](img/f02xx086new.jpg)

**图 2-87** 使用`O12#`选择溢出数组

如果使用单元格引用来标识 Python 单元格，必须确保始终在单元格引用后添加井号（#），以防 Python 单元格的 Excel 值显示为动态数组。这适用于除 null 之外的任何单元格值，包括 Python 对象（参见图 2-88）。

![工作表显示原始数据以及单元格 O12 中的 Python 对象。Excel 值从单元格 O21 溢出。](img/f02xx087new.jpg)

**图 2-88** 使用`O12#`同样适用于 Python 对象

使用 Excel 单元格作为 Python 对象引用时的另一个考虑因素是 Excel 引用是相对的。如果将单元格`O21`复制到单元格`U21`并为 Python 对象赋予新的变量名，Excel 单元格引用也会随之移动，如图 2-89 所示。

![工作表显示单元格 O12 中的 Python 对象。Excel 值从单元格 O21 溢出。](img/f02xx088new.jpg)

**图 2-89** 复制使用未锚定单元格引用来标识另一个 Python 对象的 Python 单元格可能导致错误。

由于 Excel 单元格引用未被锚定，它现在指向单元格`U12`而不是`O12`。`U12`为空，因此它是动态数组引用的无效目标。如果修改单元格`U21`中的公式以移除井号，结果将是`None`，这在 Excel 中等同于 null 值。`#REF!`错误是由动态数组引用空单元格引起的。

另一个问题，`#SPILL!`错误，当你引用包含 Python 对象的单元格而不是使用变量名时会出现。（我们将在本章后面详细讨论此错误。）如果目标单元格在 Excel 值视图中显示并具有`#SPILL!`错误，引用该单元格的 Python 单元格也会触发`#SPILL!`错误。

总之，在创建和引用 DataFrame 时，除非有需要相对引用 Excel 数据的特殊任务，否则应分配并使用变量名。

##### 执行 Python 计算

你已经知道 Python 代码可以引用上方或左侧（或在上一个工作表中）的数据。这会影响 Python 单元格中计算的刷新方式。使用 Excel 数据的 Python 单元格的默认行为是，当 Python 公式中使用的值发生更改时，Python 公式会按行优先顺序自动重新计算。这意味着从第 1 行的 A 列到 XFD 列，然后是第 2 行，依此类推，从第一个工作表到最后一个。如果此行为成为问题，可以从“公式”选项卡的“计算选项”设置中控制 Python 单元格的重新计算方式（参见图 2-90）。

![“公式”选项卡上已选择“计算选项”下拉菜单。当前选定的值是“自动”，其他选项是“部分”和“手动”。“自动”的工具提示表明，当前行为会在影响公式的值更改时自动重新计算工作簿。](img/f02xx089.jpg)

**图 2-90** 默认计算选项是“自动”。

“计算选项”的默认选项是“自动”，这意味着使用 Excel 数据和 Excel 公式的 Python 单元格将在公式引用的值发生更改时重新计算。你可以将“计算选项”更改为“部分”或“手动”。

###### 选择部分计算选项

“部分”计算选项更改了 Excel 实体（数据表和自动数据透视表除外）的计算方式（参见图 2-91）。在撰写本文时，如果你安装了 Python in Excel 加载项，这会影响使用 Excel 数据的 Python 对象。如果你没有安装加载项，选择**部分**或**手动**将阻止你手动重新计算单元格。（你将在本章后面了解更多相关信息。）

![图片](img/f02xx091.jpg)

**图 2-91** “部分”计算选项排除了某些 Excel 实体。

如果你安装了 Python in Excel 加载项并选择了“部分”，有四种方法可以手动重新计算使用 Excel 数据的 Python 单元格：

*   在**公式**选项卡上单击**立即计算**（或按**F9**）。

*   在**公式**选项卡上单击**计算工作表**（或按**Shift+F9**）。

*   更新单元格中的 Python 公式。

*   在**公式**选项卡的**Python**部分中单击**重置**选项。

图 2-92 显示了“立即计算”选项。

![已选择“立即计算”选项，工具提示表明将重新计算整个工作簿，并且仅在自动计算关闭时才需要使用此选项。](img/f02xx091.jpg)

**图 2-92** “立即计算”选项重新计算整个工作簿，包括使用 Excel 的 Python 单元格。

你可能已经注意到，在本节中，我们指的是使用 Excel 数据的 Python 单元格。这是因为“立即计算”和“计算工作表”选项不会重新计算不引用 Excel 数据的 Python 单元格。在查看“公式”选项卡的“Python”部分中刷新 Python 计算的选项之前，让我们看看不引用 Excel 数据的 Python 单元格会发生什么。

在单元格`O30`中，输入以下 Python 代码：

```python
import random
No_Excel = random.randint(1,10)
```

此 Python 代码加载 Python 库`random`，然后生成一个 1 到 10 之间的随机数。图 2-93 显示了一个结果，可能与你的不同。

![单元格 O30 的 Excel 公式栏包含 Python 代码，单元格 O30 中显示值 7。](img/f02xx092.jpg)

**图 2-93** 使用 Python 生成随机数

现在选择单元格**F9**，并注意单元格`O30`中的值发生了什么变化：它保持不变。

在**公式**选项卡的**Python**部分中，单击**重置**（参见图 2-94）。

![图片](img/f02xx093.jpg)

**图 2-94** “公式”选项卡“Python”部分中的“重置”功能会重置全局 Python 变量，并在计算类型为“自动”时触发计算。

请注意，“重置”下拉列表有两个项目：重置和重置运行时（参见图 2-95）。重置是默认选项，重置运行时类似，但不会重置全局 Python 变量。

![“公式”选项卡“Python”部分中的“重置运行时”下拉选项被突出显示，工具提示说明如果未启用手动计算，“重置运行时”会重启 Python 运行时并触发重新计算。](img/f02xx094.jpg)

**图 2-95** “重置运行时”会触发 Python 单元格的重新计算。

当你单击“重置”或“重置运行时”时，单元格`O30`中的值会被重新计算（参见图 2-96）。

![显示单元格 O30 的 Excel 公式栏。已单击“重置”按钮，单元格 O30 中的值已更改为 5。](img/f02xx095.jpg)

**图 2-96** 选择**重置**以重新计算单元格`O30`并生成不同的随机数。

总之，你可以使用“公式”选项卡“Python”部分中的“重置”选项来重新计算所有 Python 单元格。“立即计算”和“计算工作表”选项仅分别重新计算工作簿或工作表中使用 Excel 数据的 Python 单元格。“部分”计算设置仅在安装了 Python in Excel 加载项时才适用于 Python 单元格。“手动”计算设置也是如此。

###### 手动计算



“计算选项”下拉菜单中的“手动计算”选项适用于工作簿中的所有公式。如果选择此选项，可以通过使用“立即计算”或“计算工作表”来重新计算 Excel 公式。使用 Excel 引用的 Python 公式也会被重新计算。不使用 Excel 数据的 Python 单元格必须通过使用“公式”选项卡中 Python 部分的“重置”选项来重新计算。如果在未安装 Python in Excel 加载项的情况下将“计算”选项设置为“手动”，则在更新 Python 单元格时会出现错误。（你将在本章后面了解更多相关信息。）

在本节中，你已经创建了将 Excel 数据从连续范围提取到 DataFrame 中的 Python 单元格。你还了解了如何引用其他 DataFrame 以及如何重新计算 Python 单元格。这些经验将对你继续从其他 Excel 实体（从命名区域开始）提取数据有所帮助。

### 使用命名区域标识单元格

就像你用来引用 Python 对象的变量一样，*命名区域*是一个可以在 Excel 公式中用来标识单元格或单元格组的名称。

为单元格或单元格区域创建名称的规则同样适用于为表命名：

*   名称不区分大小写。

*   名称必须以字母、下划线（`_`）或反斜杠（`\`）开头。

*   名称长度不能超过 255 个字符。

*   名称不能包含空格，并且大多数标点符号不允许使用。

*   `r`和`c`不是有效的名称，因为它们是为行和列保留的。

*   名称不能与默认单元格名称相同。

单元格的默认名称是列字母后跟行号（例如，`A1`）。命名区域允许你输入一个有意义的名称，使公式更易于理解。

在你一直使用的同一个 Excel 工作簿（`SP Python in Excel Example.xlsm`）中，打开名为**Named Range**的工作表。选择单元格`F10:I15`中的数据。在名称框中，输入名称`NamedRange1`（参见图 2-97）。在名称框中输入命名区域后，必须按 Enter 键才能将其分配给单元格。

![单元格 F10:I15 中的数据被高亮显示。名称框中显示 NamedRange1。](img/f02xx096.jpg)

**图 2-97** 定义命名区域

你也可以在“公式”选项卡的“名称管理器”中定义命名区域（参见图 2-98）。名称管理器还会显示任何 Excel 表名，你将在下一节中使用它们。

![显示“定义的名称”下拉菜单，并且“名称管理器”被高亮显示。工具提示说明你可以“创建、编辑、删除和查找工作簿中使用的所有名称。名称可以在公式中用作单元格引用的替代。例如：= SUM(MySales) 而不是 =Sum(C20:C30)。”名称管理器的快捷键是 Ctrl+F3。](img/f02xx097.jpg)

**图 2-98** 命名区域可以在名称管理器中创建、修改和删除。

打开名称管理器，工作簿中的名称将显示出来，包括`NamedRange1`（参见图 2-99）。

![显示名称管理器。顶部是标有“新建”、“编辑”、“删除”和“筛选”的按钮。显示了一个数据表。“名称”列显示一个图标和区域或表的名称。“值”列显示区域中的当前值。“引用位置”列指示单元格引用，包括工作表名称。“作用域”列指示名称被识别的级别，默认为工作簿。选中了 NamedRange1，“引用位置”列中的值也出现在对话框底部的 Excel 公式栏中，可以在那里进行修改。](img/f02xx098.jpg)

**图 2-99** 命名区域`NamedRange1`出现在名称管理器中。

![注意图标。](img/note.jpg) 注意

删除工作表会导致名称引用的单元格被删除，但不会删除名称本身。例如，即使关联的引用已被删除（如`#REF!`错误所示），`VRange`在图 2-99 中仍然作为名称存在。要删除名称，必须在名称管理器中删除它。

Python in Excel 可以识别命名区域。要查看其工作原理，请在单元格`O10`中输入以下 Python 代码：

```python
df_named_range=xl("NamedRange1", headers=True)
```

`headers`参数的行为与单元格范围相同。图 2-100 显示了输入代码后的结果：原始数据显示在工作表上，命名区域`NamedRange1`中的数据从单元格`O10`溢出。

![Excel 公式栏显示单元格 O10 中的 Python 代码。原始数据显示在工作表上，命名区域 NamedRange1 中的数据从单元格 O10 溢出。](img/f02xx099.jpg)

**图 2-100** `NamedRange1`被提取到 DataFrame 中，并显示 Excel 值。

### 了解在 Python in Excel 中使用命名区域的限制

Python 函数`xl()`只允许定义一个 Excel 实体。你可能会想通过在一个命名区域中包含多个范围（即创建一个非连续区域，其中多组数据不相邻）来绕过这个限制。不要这样做。下一个示例演示了尝试将非连续命名区域提取到 DataFrame 中会发生什么。

在这个例子中，你将尝试提取标题和一些不在标题正下方的数据，这将创建数据的子集并保留标题。选择单元格`F10:J10`和`F12:J14`来创建一个命名区域，并将其命名为`NamedRangeNonContig`。在单元格`O17`中输入以下 Python 代码：

```python
df_named_range_nc=xl("NamedRangeNonContig", headers=True)
```

图 2-101 显示了尝试使用命名区域输入多个连续范围的结果：单元格`O17`包含错误代码`#BUSY!`，并显示错误消息。

![Excel 公式栏显示单元格 O17 中的 Python 代码。单元格 O17 包含错误代码#BUSY!，并显示错误消息。](img/f02xx100.jpg)

**图 2-101** 尝试提取引用多个连续范围的命名区域会导致错误。

错误消息是“Excel 在尝试计算一个或多个公式时资源不足。因此，这些公式无法被计算。”不要尝试使用引用多个连续范围的命名区域来提取数据。随着 Python in Excel 的开发，结果各不相同，但从未有用过！在这个例子中，如果你想从非连续区域提取数据，你可以提取单元格`F10:J14`中的数据，然后从 DataFrame 中删除数据。（你将在下一章学习如何转换 DataFrame 中的数据。）

删除单元格`O17`以移除错误。让我们继续讨论 Excel 表。

### 在 Excel 表中存储数据

到目前为止，你看到的 Excel 数据示例都使用了单元格引用或命名区域来访问数据。在 Python in Excel 中，你也可以选择 Excel 表中的所有数据。

使用 Excel 表而不是范围来存储数据的一个主要优势是它们是动态的——因此，如果你添加或删除行或列，表将引用当前数据。

打开当前工作簿中的**Table Data**工作表。数据当前位于从`F10`延伸到`J85`的范围中。在单元格`L10`中输入以下 Excel 公式：

```excel
=MAX(F11:F85)
```

这个公式只是找到“年份”列的最大值，即 2025（参见图 2-102）。

![单元格 L10 的 Excel 公式栏包含查找最新年份的 Excel 公式。单元格 L10 包含值 2025。](img/f02xx101new.jpg)

**图 2-102** 确定数据中的最新年份

现在在数据底部添加一行，使用以下值：

*   年份=2026

*   类别=工具

*   产品=扳手

*   销售额=1000

*   比率=50%



单元格`L10`中的值仍然是 2025，并且你可能会收到一个警告通知，提示公式省略了相邻单元格，如图 2-103 所示。

![Excel 公式栏显示 MAX 计算未更改。单元格 L10 旁边出现警告。消息提示公式省略了相邻单元格。](img/f02xx102new.jpg)

**图 2-103** 额外的行未包含在`MAX`计算中，并出现警告。

现在，你将为原始数据创建一个表格。删除底部行和单元格`L10`的内容。点击数据区域中的任意位置，然后按`Ctrl+A`选择整个范围。在**插入**选项卡上，选择**插入表格**（参见图 2-104）。

![在“插入”选项卡上，显示“表格”下拉菜单，并选中了“表格”选项。显示了快捷键 Ctrl+T。](img/f02xx103new.jpg)

**图 2-104** “插入表格”选项允许你组织和分析相关数据。

工具提示告诉你，创建表格对于组织和分析相关数据很有用，并且表格使排序、筛选和格式化数据变得更加容易。因为本例中你将分析数据，所以表格将特别有用。

当你选择“表格”选项时，系统会提示你确认范围以及数据中是否存在标题，如图 2-105 所示。

![范围内的数据被高亮显示，“创建表”对话框包含一个公式栏，其中显示当前范围以及复选框“我的表包含标题”。有“确定”和“取消”选项。](img/f02xx104new.jpg)

**图 2-105** “创建表”对话框允许你更改范围并确认标题的存在。

接受默认设置并点击**确定**。数据的格式发生变化，并出现上下文选项卡“表格设计”（参见图 2-106）。如果你的默认表格格式与我们的不同，你的表格可能有不同的颜色。（如果你正在阅读本书的印刷版，你将只看到黑白文本和图形。）

![注意图标。](img/note.jpg) 注意

只有当你在表格中选择了单元格时，“表格设计”选项卡才会出现。

![显示了“表格设计”选项卡。数据被高亮显示，每个列标题旁边都出现一个筛选按钮。](img/f02xx105new.jpg)

**图 2-106** 插入表格后，“表格设计”选项卡可用。

默认情况下，每个列都会添加一个筛选按钮。你可以通过使用“表格设计”选项卡“表格样式选项”部分中的“筛选按钮”复选框来切换此选项。有一个“表名称”框，本例中的表当前名为`Table2`。如果你已经在工作簿中尝试过创建表格，你的表名可能包含不同的数字。无论你的表当前叫什么名字，都将其重命名为`TblExcelData`，以便名称更有用。确保在输入名称后按`Enter`键确认。

![注意图标。](img/note.jpg) 注意

表的命名规则与上一节讨论的命名区域的命名规则相同。

现在你可以再次找到最新的年份。当你再次在单元格`L10`中输入`MAX`公式时，选择“年份”列中的所有数据（包括列标题），公式栏将显示该列的表格语法：

```
=MAX(TblExcelData[[#All],[Year]])
```

如图 2-107 所示，单元格`L10`中的结果是 2025。

![单元格 L10 的 Excel 公式栏显示使用了表格引用而不是单元格引用。单元格 L10 显示结果 2025。](img/f02xx106new.jpg)

**图 2-107** 选择整列会导致表格引用被插入到公式中。

现在在表格底部添加一行，使用以下值：

*   Year=2026
*   Category=Tools
*   Product=Spanner
*   Sales=1000
*   Rate=50%

结果更新为 2026，如图 2-108 所示。

![单元格 L10 的 Excel 公式栏显示使用了表格引用而不是单元格引用。单元格 L10 显示结果 2026。](img/f02xx107new.jpg)

**图 2-108** 向表格添加行会动态更改公式的结果。

这是一个简单的例子，但它展示了表格的一个强大特性：表格的语法也将被 Python 使用。在本例中，“年份”列中的数据通过`TblExcelData[[#All],[[Year]]`引用，它以表名开头，然后使用方括号（`[]`）表示正在引用列数据。`[#All ]`表示包含标题和数据，而`[Year]`是本例中你感兴趣的列。

你也可以使用这些表格引用：

*   `[#Data]`是表格中的数据，不包括标题。
*   `[#Headers]`仅是标题。
*   `[#Totals]`在“表格设计”选项卡中切换“汇总行”时选择汇总行；否则，它返回`null`。

##### 引用 Excel 表格

让我们继续创建一个 Python 单元格来读取数据。在你一直在使用的同一个工作表中，在单元格`O10`中输入以下 Python 代码：

```
df_table=xl("TblExcelData[#All]", headers=True)
```

图 2-109 显示了单元格`O10`的 Excel 值。

![单元格 O10 的 Excel 公式栏包含提取整个表 TblExcelData 的 Python 代码。显示了原始表格和单元格 O10 中的溢出数据。](img/f02xx108new.jpg)

**图 2-109** 使用 Python 将 Excel 表格提取到 DataFrame 中

将单元格`O10`的视图更改为 Python 对象视图，并查看数据类型卡片（参见图 2-110）。

![为 Python 单元格 O10 显示数据类型卡片。顶部的标题是 76x5 DataFrame。显示了前五行和后五行，它们之间有一行，每列包含一个省略号。](img/f02xx109new.jpg)

**图 2-110** 具有 5 列和 76 行的 Excel 表格的 Python 对象是一个 76x5 DataFrame。

处理非常大的数据集时，你无法在数据类型卡片上查看所有行。替代方法是查看 Excel 值或使用 Python 编辑器。（你将在第 4 章中使用 Python 编辑器复习本章的示例。）

为了完成关于 Excel 表格的这一节，请删除你在表格底部添加的最后一行，然后检查数据类型卡片以查看结果（参见图 2-111）。

![为 Python 单元格 O10 显示数据类型卡片。顶部是标题 75x5 DataFrame。已删除的行不再出现在底部。](img/f02xx110new.jpg)

**图 2-111** 删除最后一行以自动更新 Python 代码。

##### 引用动态数组

DataFrame 的 Excel 值视图是一个动态数组，因此 Python in Excel 可以提取动态数组也就不足为奇了。*动态数组*函数返回的结果可以包含多个值。结果可以向右和向下溢出到包含该函数的单元格。如果 Excel 中 Python 单元格中的 Python 代码的结果包含多个值，那么 Excel 值将显示为动态数组。（你已经在本章前面的“引用 DataFrame”部分遇到过这个概念。）你可以使用 Python in Excel 来引用由其他 Excel 函数创建的动态数组。

让我们从输入一个动态数组公式开始。打开工作表**Dynamic Array**，然后在单元格`F10`中使用 Excel 函数`RANDARRAY()`：

```
=RANDARRAY(5,6,10,300,TRUE)
```

此函数生成一个包含五行六列的数组。最小值为 10，最大值为 300。最后一个参数表示数组应包含整数（整数）。

![注意图标。](img/note.jpg) 注意



即使你使用本示例中显示的相同参数，你的结果也会与这里显示的结果有所不同。你的数组将有五行六列，但数组中的每个数字都将是 10 到 300 之间随机生成的数字。

在单元格`P10`中，输入以下 Python 代码：

```
df_dynamic_array= xl("F10#")
```

当你查看`P10`的 Excel 值时，你应该会发现从`P10`溢出的数组与从`F10`溢出的数组具有相同的值（参见图 2-112）。

![单元格 P10 的 Excel 公式栏包含用于提取从单元格 F10 溢出的动态数组的 Python 代码。原始动态数组和单元格 P10 的 Excel 值显示相同的值。](img/f02xx111.jpg)

**图 2-112** Python 单元格显示的动态数组值与引用的动态数组相同。

##### 访问 Power Query 查询中的数据

本章示例的数据一直存储在 Excel 工作簿中。要处理外部数据，Excel 中的 Python 可以访问 Power Query 查询中的数据。本节特别重要，因为 Excel 中的 Python 需要使用 Power Query 数据连接器来访问外部数据。如果你不熟悉 Power Query，我们将引导你了解如何提取我们将用于示例的数据。

Power Query 也称为获取和转换。你可以在“数据”选项卡的“获取和转换数据”部分找到它（参见图 2-113）。Power Query 是一个集成的提取、转换和加载（ETL）引擎，允许你从各种来源访问数据。

![图片](img/f02xx112.jpg)

**图 2-113** “数据”选项卡的“获取和转换数据”部分

在本示例中，你将使用 Power Query 连接器从外部源提取数据，以在 Excel 中的 Python 中使用。你不需要将数据加载到 Excel 工作簿中即可执行此操作。“获取数据”下拉菜单显示可用的源组。在图 2-114 中，“从文件”下拉菜单已打开，以显示该组的源。

![显示了“获取和转换数据”部分中的“获取数据”下拉菜单，并且“从文件”部分已展开以显示可用选项。](img/f02xx113.jpg)

**图 2-114** “数据”选项卡上“获取和转换数据”部分中的“获取数据”下拉菜单

在撰写本文时，“获取数据”下拉菜单的一个新替代方案正在预览中：获取数据（Power Query）对话框（参见图 2-115）。这个新对话框允许你在一个地方查看所有连接器，而不是打开多个下拉菜单。

![获取数据（Power Query）对话框已筛选以显示所有连接器。该对话框一次可以显示 30 个连接器。有一个滚动条可以查看更多选项。](img/f02xx114.jpg)

**图 2-115** 获取数据（Power Query）对话框显示所有可访问的源。

你作为本书可下载资源的一部分下载的工作簿之一是`Financial Sample.xlsx` Excel 工作簿。这是 Microsoft 提供的一个示例数据工作簿，你也可以在*[`learn.microsoft.com/en-us/power-bi/create-reports/sample-financial-download`](https://learn.microsoft.com/en-us/power-bi/create-reports/sample-financial-download)*访问。如果你还没有下载它，请立即下载并记下其位置。你将浏览到此位置以进行下一个示例。

在**数据**选项卡的**获取和转换数据**部分，使用**获取数据**下拉菜单访问**从文件**组，然后选择**从 Excel 工作簿**选项（参见图 2-116）。

![图片](img/f02xx115.jpg)

**图 2-116** “从 Excel 工作簿”连接器位于“从文件”组中。

当提示浏览工作簿的位置时，在浏览器中选择工作簿并选择导入。导航器对话框将出现（参见图 2-117）。

![显示了工作簿 Financial Sample.xlsx 的导航器对话框。该工作簿显示为一个文件夹，其中包含一个名为 financials 的表和一个名为 Sheet1 的工作表。右侧是一个预览窗格，其中包含“未选择要预览的项目”字样。](img/f02xx116.jpg)

**图 2-117** Excel 工作簿的导航器对话框

当你使用 Power Query 提取数据时，导航器对话框会根据你访问的数据类型而变化。在工作簿中，你可以从导航器对话框访问工作表和表。选择表**financials**以预览数据，如图 2-118 所示。

![显示了工作簿 Financial Sample.xlsx 的导航器对话框。该工作簿显示为一个文件夹，其中包含一个名为 financials 的表和一个名为 Sheet1 的工作表。选择了 financials 表，数据预览出现在右侧窗格中。对话框底部有标记为“加载”、“转换数据”和“取消”的按钮。](img/f02xx117.jpg)

**图 2-118** financials 表中的数据预览

选择表后，你可以看到数据的预览，并可以选择转换数据。不要选择加载它，否则你将把所有数据写入工作簿中一个名为`financials`的新工作表中。（如果你不小心这样做了，请删除`financials`工作表。）

单击**转换数据**按钮以显示 Power Query 编辑器（参见图 2-119）。

![显示了 Power Query 编辑器。它有一个功能区，其中包含用于转换数据的选项。左侧是“查询”窗格，其中包含 financials 表。中间部分显示数据的标题和行，右侧是“查询设置”窗格。此窗格包含“属性”部分和“应用的步骤”部分。](img/f02xx118.jpg)

**图 2-119** Power Query 编辑器

已对`Financial Sample`工作簿中的`financials`表进行了快照。菜单选项可用于转换数据。每次转换都会创建一个新步骤，所有步骤都记录在“应用的步骤”部分。某些步骤可以自动执行，这就是为什么显示了三个步骤。每个查询都有一个源步骤：对于本示例，源步骤标识工作簿。导航步骤选择表。更改的类型步骤根据对数据样本执行的算法检测每列的数据类型。

对于本示例，你将不执行进一步的转换。相反，你将数据加载到未加载到工作簿的 Power Query 查询中。为此，在**主页**选项卡上选择**关闭并加载**下拉菜单，然后选择**关闭并加载到**（参见图 2-120）。

![在“主页”选项卡上，“关闭并加载”下拉菜单已打开，并且“关闭并加载到”选项已突出显示。工具提示说此选项将保存你对此查询的更改，关闭查询编辑器窗口，并指定加载结果的位置。](img/f02xx119.jpg)

**图 2-120** 在**关闭并加载**下拉菜单上，选择**关闭并加载到**选项以指定加载结果的位置。

导入数据对话框出现，默认选项已选中（参见图 2-121）。它允许你控制输出，以便可以从查询访问数据，而无需将数据写入新的工作表。

![显示了导入数据对话框。它有选项可以选择你希望如何在工作簿中查看数据：表、数据透视表报告、数据透视图和仅创建连接。当前选择了“表”。它还有数据放置位置的选项：现有工作表或新工作表。当前选择了“新工作表”。还有一个选项可以将此数据添加到数据模型。](img/f02xx120.jpg)

**图 2-121** 导入数据对话框允许你指定数据在工作簿中的存储方式。

![注意图标。](img/note.jpg) 注意



如果在图 2-120 中选择了`关闭并上载`选项，新查询将使用图 2-121 中显示的默认设置。如果在输入新查询后选择`关闭并上载`选项，Excel 中的 Python 将跳过导入对话框，并假定应使用默认设置。

在“导入数据”对话框中，选择`仅创建连接`。保持`将此数据添加到数据模型`选项未选中，因为 Excel 中的 Python 无法访问数据模型中的数据。单击`确定`，将打开“查询和连接”窗格（参见图 2-122）。

![显示了“查询和连接”窗格。有两个选项卡：查询和连接。查询选项卡已打开。顶部的总计为 1 个查询，financials 出现在表格图标旁边。图标和查询名称下方是描述“仅连接”。](img/f02xx121.jpg)

**图 2-122** `financials`查询作为仅连接查询出现在“查询和连接”窗格中。

现在您已创建了到外部数据的连接，可以使用 Python 单元格来访问数据。打开名为`Power Query`的工作表。在单元格`F10`中，输入以下 Python 代码：

```
df_power_query = xl("financials")
```

图 2-123 显示了 Excel 值视图中的结果。

![单元格 F10 的 Excel 编辑栏包含从查询 financials 中提取数据的 Python 代码。financials 查询显示在“查询和连接”窗格中。来自 financials 查询的数据从单元格 F10 溢出显示。](img/f02xx122.jpg)

**图 2-123** `financials`查询已被提取到 DataFrame 中，Excel 值视图显示来自外部工作簿的数据。

该查询是外部工作簿中表格的快照。如果将鼠标悬停在“查询和连接”窗格中的`financials`查询上，然后可以单击`刷新`图标来刷新查询（参见图 2-124）。如果计算模式是自动的，Excel 会自动刷新 Python 单元格。

![图片](img/f02xx123.jpg)

**图 2-124** 单击图标可刷新查询。

要完成此示例，请将单元格`F10`更改为 Python 对象视图，并查看数据类型卡（参见图 2-125）。

![单元格 F10 包含一个 DataFrame，并显示了数据类型卡。显示了前四列，并有一个滚动条可以查看其余部分。显示了前五行和最后五行，中间有一行省略号。](img/f02xx124.jpg)

**图 2-125** `Power Query`查询的 DataFrame 是一个 700x16 的 DataFrame。

您现在已经看到了 Excel 中的 Python 引用的所有 Excel 实体。

![注意图标。](img/note.jpg) 注意

Excel 中的 Python 无法引用 Excel 的某些部分。您不能使用 Python 单元格引用以下 Excel 实体：

*   **公式：** 您不能在 Python 代码中使用 Excel 公式。

*   **图表：** Python 代码无法引用图表。如果您尝试引用包含迷你图的单元格，结果将是 `None`。

*   **数据透视表和数据透视图：** 使用 `xl()` 访问数据透视表或数据透视图名称会失败并出现 `#PYTHON!` 错误，因为 Excel 中的 Python 不识别这些名称。

*   **宏和 VBA 代码：** 您不能在 Python 公式中引用宏或 VBA 代码。

##### 引用 DataFrame 的元素

现在，让我们看看如何引用您创建的 DataFrame 的部分。正如您之前发现的，您可以通过使用与 DataFrame 名称关联的变量名或单元格位置来引用其他 Python DataFrame。最佳实践是使用变量名，以避免未锚定单元格引用导致的错误，并使公式更易于理解。

也可以引用 DataFrame 的部分。要查看其工作原理，请在工作表`Table Data`的单元格`V10`中输入以下 Python 代码：

```
df_table_column = df_table['Category']
```

此代码从 DataFrame `df_table` 中选择`Category`列。图 2-126 显示了单元格`V10`的 Excel 值视图。

![单元格 V10 的 Excel 编辑栏显示了从 DataFrame df_table 中访问 Category 列的 Python 代码。df_table 的 Excel 值从单元格 O10 溢出显示，Category 列从单元格 V10 溢出显示。](img/f02xx125new.jpg)

**图 2-126** 您可以引用现有 DataFrame 上的列。

将单元格`V10`更改为 Python 对象视图，并查看数据类型卡（参见图 2-127）。

![在单元格 V10 中，Python 对象是一个 series。数据类型卡显示一个 75x1 的 Series，并显示了 Category 列的前五个值和最后五个值。中间是一行省略号。](img/f02xx126.jpg)

**图 2-127** 单列的 DataFrame 是一个 series。

![注意图标。](img/note.jpg) 注意

包含一列的 DataFrame 被称为 *series*。

在引用行之前，您必须确定要提取的行。一种方法是指定列值。在单元格`Y10`中，输入以下 Python 代码以提取 2025 年的所有行：

```
df_table_row=df_table.loc[(df_table["Year"]==2025)]
```

在此代码中，您定位 `df_table` 的 `Year` 列具有数值 2025 的数据。双等号 (`==`) 是 Python 代码，用于指示列值应等于指定的值。图 2-128 显示了 Excel 值视图中的结果。

![单元格 Y10 的 Excel 编辑栏显示了当 Year 列为 2025 时，从 DataFrame df_table 中访问行的 Python 代码。选定的行从单元格 Y10 溢出显示。](img/f02xx127new.jpg)

**图 2-128** 基于列值从 DataFrame 中提取行

请注意，行号列（也称为索引列）也显示在此 DataFrame 的 Excel 值视图中。Excel 值视图通常不显示此内容。我们稍后将更仔细地查看此索引的使用，但首先让我们扩展此示例，以显示 2025 年类别为`Components`的行。将单元格`Y10`中的 Python 代码更改为以下内容：

```
df_table_row=df_table.loc[(df_table["Year"]==2025)&(df_table["Category"]=="Components")]
```

图 2-129 显示了结果。

![单元格 Y10 的 Excel 编辑栏显示了当 Year 列为 2025 且 Category 列为 Components 时，从 DataFrame df_table 中访问行的 Python 代码。选定的行从单元格 Y10 溢出显示。](img/f02xx128new.jpg)

**图 2-129** 基于多个列值从 DataFrame 中提取行

将视图更改为 Python 对象视图，并查看单元格`Y10`的数据类型卡（参见图 2-130）。此 DataFrame 是 DataFrame `df_table` 的缩减版本，此处显示的行号是 `df_table` 中的行号。

![单元格 Y10 包含一个 Python DataFrame，并显示了数据类型卡。它显示一个 7x5 的 DataFrame，其中 Year 为 2025 且 category 为 Components。](img/f02xx129new.jpg)

**图 2-130** 所选行的 DataFrame

您还可以使用数据类型卡上出现的行号列来引用 DataFrame 中的行。要查看实际操作，请在单元格`Y20`中输入以下 Python 代码：

```
df_table_row_index = df_table.iloc[0]
```

这将提取 DataFrame `df_table` 的第一行，如图 2-131 所示。

![单元格 Y20 的 Excel 编辑栏显示了使用行索引 0 从 DataFrame df_table 中访问行的 Python 代码。标题和值从单元格 Y20 以两列形式溢出显示。](img/f02xx130new.jpg)

**图 2-131** 使用行索引提取行会返回在 Excel 值视图中以列形式显示的 series 结果。



切换到单元格 Y20 的 Python 对象视图，并查看数据类型卡片（参见图 2-132）。

![Excel 单元格 Y20 显示一个 Python 序列。数据类型卡片已打开，显示一个包含五个值的 5x1 序列。](img/f02xx131new.jpg)

**图 2-132** 使用行索引提取一行会返回 5x1 序列的结果，而不是 1x5 序列。

重要的是要理解，以这种方式提取行将返回一列数据，并将标题作为行标识符；它不会返回一行数据。

本节的最后一个示例使用 `iloc()` 函数来定位一个单元格。在单元格 AC20 中输入以下 Python 代码：

```
df_table_cell_index = df_table.iloc[0,2]
```

此代码查找第一行和第三列中的值，如图 2-133 所示。（我们将在下一章讨论 pandas 库时更详细地探讨 `iloc()` 函数。）

![单元格 AC20 的 Excel 公式栏显示了使用行索引 0 和列索引 2 从 DataFrame df_table 访问值的 Python 代码。单元格 AC20 中的结果是 Chains。](img/f02xx132.jpg)

**图 2-133** 使用行索引和列索引提取一个值

将单元格 AC20 切换到 Python 对象视图，并查看数据类型卡片（参见图 2-134）。

![Python 对象也显示 Chains。数据类型卡片对应一个 Python 字符串。](img/f02xx133new.jpg)

**图 2-134** 使用行索引和列索引的结果是一个 Python 字符串。

如果你预期结果是一个 Python 字符串，那么你已经掌握了要领！

#### 解决 Excel 实体挑战

在本节中，你将有机会使用 Excel 实体示例中的一些代码以及一些新的 Python 代码来解决一个挑战。在你一直使用的同一个工作簿（`SP Python in Excel Example.xlsm`）中，打开 **Challenge** 工作表（参见图 2-135）。

![显示了 Challenge 工作表。一个数据区域列出了产品。挑战要求是“在不将数据区域转换为 Excel 表格的情况下，找出此处缺少的、在 TblExcelData 中的产品，并显示 TblExcelData 中该产品的信息。”](img/f02xx134.jpg)

**图 2-135** Challenge 工作表

如果你经常使用 Power Query，你就知道当从当前工作簿提取数据时，它会被转换为表格。对于那些希望将数据保持为区域的用户来说，这可能是个问题。Python 为这些用户提供了帮助：它可以将数据提取到 DataFrame 中，而不会影响数据格式。要了解这是如何工作的，首先在单元格 M14 中为数据区域创建一个 DataFrame：

```
df_data_range=xl("F10:F33")
```

将单元格 M14 保留为 Python 对象，并查看数据类型卡片（参见图 2-136）。

![数据区域的 DataFrame 出现在单元格 M14 中，并显示了数据类型卡片。Python 对象是一个 24x1 DataFrame，数据类型卡片显示了前五行和后五行，以及一个包含省略号的续行。](img/f02xx135.jpg)

**图 2-136** 首先为数据区域创建一个 24x1 DataFrame。

![注意图标。](img/note.jpg) 注意

虽然我们将在本例中逐步讲解每个阶段，但也可以通过使用几行 Python 代码来解决这个挑战。当你在第 4 章中探索 Python 编辑器时，你将看到如何做到这一点。

你已经将 `TblExcelData` 的 DataFrame 命名为 `df_table`。现在，你将连接这些 DataFrame 以查看哪些值不在两者中。这个过程称为*合并*。你需要执行的合并或连接类型称为*左反连接*（参见图 2-137）。

![一个维恩图显示了两个圆圈 A 和 B，圆圈 A 中除了与圆圈 B 重叠的部分外，其余部分都被阴影覆盖。](img/f02xx136.jpg)

**图 2-137** 左反连接获取 DataFrame A 中不存在于 DataFrame B 中的所有内容。

你需要在 Python 中执行两个步骤。首先，创建一个外连接，它包含每个 DataFrame 中的所有内容，然后排除第二个 DataFrame 中的数据。为此，在单元格 M15 中输入以下 Python 代码：

```
df_outer=pd.merge(df_table,df_data_range,how='outer',left_on='Product',right_on=0,indicator=True)
```

让我们分解一下。你正在使用 pandas 的 `merge` 功能将 DataFrame `df_table`（左 DataFrame）连接到 DataFrame `df_data_range`（右 DataFrame）。你已将连接类型（`how`）定义为外连接。你需要指定用于连接 DataFrame 的列。在 `df_table` 中，该列名为 `Product`，而在 `df_data_range` 的数据类型卡片中，列标题是数字 `0`。最后，因为 `indicator` 为 `True`，所以会创建一个列来提供有关合并的信息。（下一步你需要这个。）结果如图 2-138 所示，是一个 DataFrame。

![显示了单元格 M14 的数据类型卡片。显示了 75x7 DataFrame。前五个列名与 df_table DataFrame 中的相同。第六列来自 df_data_range 表。最后一列名为 _merge，该列每个可见行中的值都是单词 both。](img/f02xx137new.jpg)

**图 2-138** 外连接产生一个 75x7 DataFrame。

接下来，你保留 `_merge` 列值为 `left_only` 的行。这意味着产品存在于 `df_table` 中，但不存在于 `df_data_range` 中。在单元格 M16 中输入以下 Python 代码：

```
df_anti_join = df_outer[df_outer['_merge']=='left_only'].drop(columns=['_merge'])
```

图 2-139 显示了结果。

![显示了单元格 M15 的数据类型卡片。显示了 3x6 DataFrame。前五个列名与 df_table DataFrame 的相同。第六列来自 df_data_range 表，该表不包含记录，因为该产品缺失。](img/f02xx138new.jpg)

**图 2-139** 选择合并为 `left_only` 的行的结果是一个 3x6 DataFrame。

最后一列包含值 `nan`（有时显示为 `NaN`，代表“非数字”），因为数据缺失或未定义。它无法在 Excel 值视图中显示（参见图 2-140）。

![显示了单元格 M15 的 Excel 值视图。在最后一列中，值显示为 #NUM!，警告图标表示存在数字错误。](img/f02xx139new.jpg)

**图 2-140** `NaN` 值无法在 Excel 值视图中查看。

要完成此示例，你需要删除最后一列。为此，你可以使用单元格 M16 的 Python 代码中的 `drop` 命令。在单元格 M18 中输入以下 Python 代码：

```
dp_solution= df_anti_join.drop(0,axis='columns')
```

需要 `axis` 来告诉 Python 是删除列还是行。对于本例，你可以用 `1` 替换 `'columns'`，因为对 Python 来说意思相同，但使用 `'columns'` 使代码的目的更清晰。

你现在可以使用 Excel 值视图查看单元格 M17 的结果（参见图 2-141）。

![屏幕显示了原始数据区域的顶部、挑战问题以及前三个步骤的 DataFrame。解决方案使用从单元格 M18 溢出的 Excel 值视图显示。](img/f02xx140new.jpg)

**图 2-141** 解决方案的 Excel 值视图显示三行。

解决方案是动态的。要测试这一点，请从单元格 F10 中删除值 `Chains`。Python 结果会更新，并且产品 `Chains` 的行会显示在解决方案中（参见图 2-142）。



![屏幕显示原始数据范围的顶部、挑战问题以及前三个步骤的数据框。单元格 F10 中的“Chains”值已被删除。现在包含“Chains”行的解决方案，使用 Excel 值视图从单元格 M18 溢出显示。](img/f02xx141new.jpg)

**图 2-142** 从列表中删除产品“Chains”会导致结果更新。

本示例演示了如何使用 Python 解决实际问题。在尝试输入的 Python 代码时，你可能遇到了一些错误。在下一节中，你将了解可能的错误以及如何处理它们。

### 了解 Excel 中的 Python 错误代码

新功能带来新错误。本节描述每种 Python 错误发生的时间、原因以及如何避免错误。你之前已经遇到过`#PYTHON!`错误，所以我们就从这里开始。打开 Excel 工作簿 SP Python in Excel Example Starter File 第 2 章.xlsm，并选择名为**Python Syntax Examples**的工作表。

#### `#PYTHON!`

本质上，当 Python 代码无法编译时，就会发生`#PYTHON!`错误。当你使用`input` Python 函数时，就遇到了这个错误（参见图 2-143）。

![单元格 F9 的 Excel 公式栏包含 Python 代码“Enter your name:” x=input() “Hello, ” + x，并且单元格 F9 中出现#PYTHON!错误。](img/f02xx142.jpg)

**图 2-143** 使用`input`函数会导致错误。

当发生`#PYTHON!`错误时，你可以点击警告三角形以了解更多原因（参见图 2-144）。

![单元格中出现#PYTHON!错误。旁边的警告三角形被高亮显示，并显示一个 Python Error 菜单，其中包含一系列选项。选项包括 Help on This Error、Show Error Message、Show Calculation Steps、Edit in Python Editor、Ignore Error、Edit in Formula Bar 和 Error Checking Options。](img/f02xx143.jpg)

**图 2-144** 你可以点击警告三角形打开 Python Error 菜单，其中包含处理错误的选项。

让我们从 Help on This Error 开始，探索 Python Error 菜单中的选项列表。

##### Help on This Error

Help on This Error 选项会在屏幕右侧打开一个帮助窗格（参见图 2-145）。

![显示帮助窗格。顶部有一个搜索栏。其下是标题“How to Correct a #PYTHON! Error”。描述说“#PYTHON errors are returned by Python in Excel formulas when a formula can't run properly. See below for specific cases.”有五个可点击的章节标题以获取更多信息：External Error、Power Query Error、Python Execution Error、Service Error 和 Network Calls Are Unsupported。](img/f02xx144.jpg)

**图 2-145** 处理`#PYTHON!`错误的帮助窗格

帮助窗格选项提供了关于错误可能原因的更多信息：

*   **External Error：** 外部计算服务中发生错误。

*   **Power Query Error（尽管它实际上应该是 Python Interpreter Error）：** Python 解释器在运行 Python 代码时返回错误。

*   **Python Execution Error：** Excel 中的 Python 无法执行 Python 代码。你可以检查 Python 公式是否有错误，然后重试。

*   **Service Error：** 服务出现问题。你可以重试。

*   **Network Calls Are Unsupported：** Excel 中的 Python 支持从 Excel 工作表或 Power Query 数据源导入数据。为了保护你的安全，Python 中常见的外部数据函数（如`pandas.read_csv`和`pandas.read_excel`）与 Excel 中的 Python 不兼容。要导入外部数据，请使用 Excel 中的 Get & Transform 功能来访问 Power Query。

![注意图标。](img/note.jpg) 注意

在撰写本文时，第二部分的标题是 Power Query Error。这与描述不符，描述的是 Python 解释器错误。

##### Show Error Message

Show Error Message 选项会在错误对话框中显示有关特定错误的更多信息，如图 2-146 所示。

![显示 Python Error Message 对话框。第一行说 Python 解释器返回了以下错误，给出的错误是你尝试使用 input 函数时看到的 Python 错误。还有一个由字母和数字组成的 32 个字符的跟踪 ID 引用。](img/f02xx145.jpg)

**图 2-146** Python Error Message 对话框提供了有关`#PYTHON!`错误原因的更多信息。

该消息与你第一次在单元格 F9 中输入 Python 代码时将鼠标悬停在警告三角形上看到的消息相同。你也在 Python 编辑器中看到了它。跟踪 ID 可用于查找有关难以诊断的错误的更多信息。Excel 支持人员或 Excel 论坛可能会识别它。在这种情况下，从消息中可以清楚地看到，Python in Excel 不支持`input`请求。

##### Show Calculation Steps

Show Calculation Steps 选项旨在帮助你在复杂公式中找到问题。点击它会打开“求值公式”对话框（参见图 2-147）。

![显示“求值公式”对话框。单元格引用显示在“求值”框旁边。Python 代码行显示在此框中。对话框底部的消息邀请你求值带下划线的表达式。还有“步入”和“步出”按钮，允许你进入和退出代码。在本示例中，这些按钮被禁用。](img/f02xx146.jpg)

**图 2-147** “求值公式”对话框帮助你定位触发错误的 Python 代码行。

在本示例中，“求值公式”对话框不是特别有用，因为只有一行 Python 代码。但是，对于较长的代码段，“求值公式”对话框可以帮助你定位触发错误的代码行。如果你点击当前代码行的“求值”，结果是`#PYTHON!`。

##### Edit in Python Editor

顾名思义，Edit in Python Editor 选项会打开 Python 编辑器，显示有关当前所选单元格的信息（参见图 2-148）。

![显示 Python 编辑器，显示单元格 F9 的 Python 语法和完整的错误消息。](img/f02xx147.jpg)

**图 2-148** Python Error 菜单中的 Edit in Python Editor 选项会打开 Python 编辑器。

我们将在第 4 章中探讨 Python 编辑器中的错误故障排除。

##### Ignore Error

Ignore Error 选项会更改单元格的设置，使错误不会在 Excel 中被标记。你可以选择它来移除指示错误的图标。

##### Edit in Formula Bar

Edit in Formula Bar 选项会将你带到单元格的公式栏。

##### Error Checking Options

Error Checking Options 项会将你带到 Excel Options 对话框，并打开“公式”选项卡（参见图 2-149）。

![显示 Excel Options 对话框。显示“公式”选项卡，顶部出现“Change options related to formula calculation, performance, and error handling”。部分包括 Calculation Options、Working with Formulas、Error Checking 和 Error Checking Rules。](img/f02xx148.jpg)

**图 2-149** Python Error 菜单中的 Error Checking Options 项会打开 Excel Options 对话框。



Excel 选项对话框包含一些用于在 Excel 中使用 Python 的实用选项。公式选项卡的计算选项部分允许您查看和更改工作簿的计算设置。您可以使用 Python 加载项在部分或手动模式下运行 Python。（有关更多详情，请参阅本章前面的“升级到 Python in Excel 加载项许可证”部分。）如果您选择了忽略错误但又改变了主意，重置忽略的错误是一个很好的选项。（随着讨论的深入，您将了解更多 Excel 选项对话框中的相关项目。）

![注意图标。](img/note.jpg) 注意

如您所见，`#PYTHON!` 错误表示 Python 代码无法被计算。提供的错误消息应能提示您从何处着手排查。如果错误消息不熟悉，您通常可以在线找到帮助。使用 Python 的一个显著优势是，Python 社区鼓励分享代码和问题解决方案。

#### `#BLOCKED!`

`#BLOCKED!` 错误并非 Excel 中的 Python 所独有。当无法访问所需资源时，可能会返回此类型的错误。例如，当您使用 `IMAGE` 函数从源位置将图像插入单元格时，可能会遇到此错误。

在本章前面，我们提到过，如果您使用的是与公司账户关联的 Python in Excel 许可证，则不能使用个人 OneDrive 账户在 Excel 中使用 Python；相反，您需要在本地驱动器或与公司账户关联的文件夹中进行操作。如果您尝试在未连接到有效许可证的位置使用 Excel 中的 Python，将会遇到 `#BLOCKED!` 错误。图 2-150 中的示例展示了尝试使用未与 Python 许可证关联的位置编辑 Python 公式的情况。

![Excel 公式栏显示 Python 单元格中的 Python 代码。一个“需要许可证”对话框通知用户，有权访问此工作簿的帐户没有计算或编辑 Python 公式所需的许可证。](img/f02xx149.jpg)

**图 2-150** 当工作簿不在与有效 Python in Excel 许可证关联的位置时，尝试编辑 Python 单元格

访问此单元格的 Excel 值视图会导致出现 `#BLOCKED!` 错误（参见图 2-151）。

![Excel 公式栏显示 Python 单元格 K12 中的 Python 代码。单元格 K12 包含错误 #BLOCKED!。警告三角形被高亮显示，并显示消息“我们无法计算此函数，因为您没有所需的许可证”。](img/f02xx150.jpg)

**图 2-151** 计算 Python 单元格会导致 `#BLOCKED!` 错误，并显示许可证未与文件位置关联的消息。

请注意，某些单元格显示的是 `#FIELD!` 而不是 `#BLOCKED!`。这些单元格包含从关联 Python 单元格的“插入数据”菜单访问的 Python 属性（参见图 2-152）。

![图片](img/f02xx151.jpg)

**图 2-152** 包含与 Python 单元格关联的字段值的单元格，在没有有效 Python 许可证的情况下无法重新计算。

![注意图标。](img/note.jpg) 注意

如果工作簿位置未关联有效的 Python in Excel 许可证，您也可能在 Python 单元格中看到 `#UNKNOWN!`。

在 Excel 中使用 Python 时，`#BLOCKED!` 错误还有其他可能的原因。以下部分介绍了一些您可能看到的替代错误消息。

##### 允许连接体验

Excel 中的 Python 与许多其他功能一样，使用基于云的服务。一些公司对使用基于云的服务存在安全顾虑。如果您的公司有此顾虑，您可以通过转到 **文件** > **帐户** > **管理设置**，并在出现的隐私设置对话框中进行相应更改来关闭连接体验（参见图 2-153）。

![显示了隐私设置对话框。它允许您控制对 Office 中连接体验的访问，除非这些体验由您的组织管理。有一个复选框可以切换可选连接服务的开或关，并警告关闭连接服务将意味着某些体验将不可用。](img/f02xx152.jpg)

**图 2-153** 隐私设置对话框允许您关闭可选的连接体验。

您可以单击 **了解更多** 链接，了解“打开可选连接体验”设置如何影响您的 Microsoft Office 应用程序。如果您关闭此设置，则无法计算 Python 单元格。

##### 计算资源错误

计算资源错误消息也与使用 Microsoft Cloud 有关。它表示计算资源已被回收，并且自动重试失败。Microsoft 建议，如果您收到此错误消息，应重置 Python 运行时。如本章前面所述，重置选项位于公式选项卡的 Python 组中。您可以通过选择 **公式** 选项卡上 **Python** 组中的 **重置运行时**，或使用键盘快捷键 **Ctrl+Alt+Shift+F9** 来重置 Python 运行时。

重置 Python 运行时通常是解决在 Excel 中使用 Python 时遇到的错误的方案，因为它相当于“关闭并重新打开”。您可能还会发现，关闭并重新打开 Excel 工作簿会有所帮助。

##### 连接限制已超出

连接限制已超出消息表明您打开了多个包含 Python 单元格的 Excel 工作簿。解决方案是关闭其中一些工作簿。

##### 每日配额已超出

虽然目前没有与使用 Excel 中的 Python 相关的已发布限制，但每日配额已超出消息表明每日或每月配额已超出。请检查最新的许可信息。

##### 限制已超出

限制已超出消息可能表示连接限制或配额已超出。

##### 登录失败

如果您收到登录失败消息，请检查您的登录详细信息。

##### 不支持

如本书引言所述，Excel 中的 Python 在多个平台和版本上可用。使用 Excel 中的 Python 不可用的平台或版本来打开包含 Python 单元格的 Excel 工作簿，将触发不支持错误消息。您也可能看到以下替代消息之一：未满足要求、不支持的环境或错误的帐户类型。

##### Python 函数已禁用

如果您位于具有有效许可证的位置，并收到 Python 函数已禁用错误消息，请联系您的管理员。

![注意图标。](img/note.jpg) 注意

如果您遇到 `#BLOCKED!` 错误且之前未在 Excel 中运行过 Python，请检查前面列出的原因。如果您之前一直在 Excel 中成功运行 Python，然后遇到 `#BLOCKED!` 错误，您应该检查 Python 许可证的状态。如果许可证有效，请检查确保 Excel 文件的位置与该许可证关联。

#### `#BUSY!`

`#BUSY!` 错误不一定表示存在问题。当 Excel 中的 Python 重新计算 Python 单元格时，它可能会出现（参见图 2-154）。

![显示了挑战问题。每个 Python 单元格左侧都有一个绿色刷新圆圈，顶部单元格包含错误 #BUSY!。警告三角形被高亮显示，并显示消息“请稍候。公式正在计算”。](img/f02xx153.jpg)

**图 2-154** 当公式正在计算时，可能会出现 `#BUSY!` 消息。

`#BUSY!` 错误意味着 Python 计算正在 Microsoft Cloud 中运行。如果此错误在屏幕上停留超过一分钟，您可以重置 Python 运行时。提醒一下，您可以通过选择 **公式** 选项卡上 **Python** 组中的 **重置运行时**，或使用键盘快捷键 **Ctrl+Alt+Shift+F9** 来重置 Python 运行时。

#### `#CALC!`



在撰写本文时，微软文档指出，Excel 中的 Python 无法处理易失性函数，并以 Excel 函数 `RAND()` 为例。`RAND()` 返回一个从 0 到（但不包括）1 的随机小数值，并在每次工作表重新计算时重新计算。我们在当前工作簿的 Power Query 工作表上测试了这一点。你也可以试试：在单元格 M10 中输入 Excel 公式 `=RAND()`，然后将其向下拖动到单元格 M19。现在你就有了一个包含随机生成数字的区域 M10:M19。接下来，在单元格 P10 中输入以下 Python 代码：

```python
df_rand = xl("M10:M19")
```

图 2-155 展示了我们的结果，其中单元格 P10 显示了 Excel 值。（请记住，由于该函数返回随机数，你的结果将与我们的不同。）

![公式栏显示了访问区域 M10:M19 的 Python 代码。区域 M10:M19 包含一系列介于 0 和 1 之间、精确到九位小数的小数。单元格 P10 将相同的值溢出显示，精确到六位小数。](img/f02xx154.jpg)

**图 2-155** Excel 中的 Python 处理易失性函数

在撰写本文时，Excel 中的 Python 在引用易失性函数时似乎不会出现 `#CALC!` 错误。

![提示图标。](img/tip.jpg) 提示

如果你选择复制此示例，请在之后删除单元格 M10:M19 和 P10 的内容，以避免因持续重新计算而浪费资源。

可计算的数据量是有限制的。如果你处理的数据集包含超过 100 MB 的数据，你可能会遇到 `#CALC!` 错误。当这种情况发生时，最好减小数据集的大小。如何减小数据集的大小取决于数据集的创建方式。例如，如果数据集 A 是通过组合两个较小的数据集 B 和 C 创建的，然后在执行会减少数据集 A 中数据的转换时出现 `#CALC!` 错误，你应该考虑在组合数据集 B 和 C 以创建数据集 A 之前，是否可以减少其中的数据。

#### `#CONNECT!`

`#CONNECT!` 错误表示与云的通信存在问题。在 Excel 中的 Python 中，有几种错误消息可能与此错误相关。让我们逐一查看。

##### 服务不可用

如果无法从服务中检索到值，你可能会收到“服务不可用”消息。这意味着服务可能已超时。建议的解决方案是重置 Python 运行时。提醒一下，你可以通过选择**公式**选项卡中 **Python** 组里的**重置运行时**，或使用键盘快捷键 **Ctrl+Alt+Shift+F9** 来重置 Python 运行时。

##### 资源不可用

“资源不可用”消息也表示无法检索到值，但在此情况下，是因为服务的计算资源不可用。如果这是你在本次会话中尝试刷新的第一个 Python 值，请检查许可证和位置。如果许可证和位置没问题，或者错误发生在会话中途，那么请遵循熟悉的建议重置 Python 运行时：选择**公式**选项卡中 **Python** 组里的**重置运行时**，或使用键盘快捷键 **Ctrl+Alt+Shift+F9**。

##### 无法上传

“无法上传”消息通常表示数据上传存在临时问题。请重试。如果问题持续存在，你可以（正如你现在可能已经猜到的）重置 Python 运行时：选择**公式**选项卡中 **Python** 组里的**重置运行时**，或使用键盘快捷键 **Ctrl+Alt+Shift+F9**。

![注意图标。](img/note.jpg) 注意

如你所见，连接错误通常可以通过重试或重置 Python 运行时来解决。如其他错误类型所述，如果重置无法解决问题，你可以尝试关闭并重新打开 Excel 工作簿。

#### `#SPILL!`

如果你使用动态数组，你就会知道如何处理 `#SPILL!` 错误。当 Python 单元格中的公式返回结果时，它可以显示为 Python 对象或 Excel 值。当你将 Python 单元格显示为 Excel 值，并且结果包含多个值时，它将从 Python 单元格中溢出。任何可以返回多个值的公式都可以称为*动态数组公式*。表示为 Excel 值的 Python 公式通常属于此类。

让我们回到之前在工作簿 SP Python in Excel Example.xlsm 中的示例，并在 Range Data 工作表上找到 `df_contig_range`。当溢出区域为空时，将显示 Excel 值视图，如图 2-156 所示。

![公式栏显示了 df_contig_range 的 Python 代码。Excel 值从单元格 O12 正确溢出。](img/f02xx155new.jpg)

**图 2-156** Excel 值从单元格 O12 溢出。

在此示例中，区域 O12:S19 周围的边框表示溢出区域。如果我们在单元格 Q16 或溢出区域中的任何其他单元格中输入一个值，我们将得到 `#SPILL!` 错误，如图 2-157 所示。

![公式栏显示了 df_contig_range 的 Python 代码。单元格 O12 包含一个 #SPILL! 错误。警告三角形被高亮显示，消息显示“我们需要溢出数据的单元格不是空白的。”在溢出区域中，单元格 Q16 已输入一个值。](img/f02xx156.jpg)

**图 2-157** 如果溢出区域中的单元格已包含数据，Excel 值无法溢出。

你可能还记得，当我们在单元格 O21 中创建 Python 公式时，我们使用了单元格引用 `df_contig_range` 而不是变量：

```python
df_point_at_contig_range = xl("O12")
```

因此，单元格 O21 也包含一个溢出错误（参见图 2-158）。

![公式栏显示了 df_point_at_contig_range 的 Python 代码。显示的是 Excel 值视图。单元格 O12 包含一个 #SPILL! 错误。单元格 O21 也包含一个 #SPILL! 错误。警告三角形被高亮显示，消息显示“我们无法溢出此公式的结果。”](img/f02xx157.jpg)

**图 2-158** 引用包含 `#SPILL!` 错误的单元格会触发另一个 `#SPILL!` 错误。

因为该单元格正在被使用，所以错误被引用。请注意，错误消息略有不同，因为单元格 O21 的溢出区域中没有任何内容。即使我们将单元格 O21 的视图更改为 Python 对象视图，错误仍然存在（参见图 2-159）。

![公式栏显示了 df_point_at_contig_range 的 Python 代码。显示的是 Python 对象视图。单元格 O12 包含一个 #SPILL! 错误。单元格 O21 也包含一个 #SPILL! 错误。警告三角形被高亮显示，消息显示“我们无法溢出此公式的结果。”](img/f02xx158.jpg)

**图 2-159** 即使单元格显示为 Python 对象视图，引用包含 `#SPILL!` 错误的单元格也会触发另一个 `#SPILL!` 错误。

这是使用变量而不是单元格的另一个原因。如果你将单元格 O21 更改为使用变量 `df_contig_range`，则不会触发错误（参见图 2-160）。

![公式栏显示了修正后的 df_point_at_contig_range 的 Python 代码。显示的是 Excel 值视图。单元格 O12 包含一个 #SPILL! 错误。单元格 O21 成功溢出值。](img/f02xx159new.jpg)

**图 2-160** 引用变量，而不是包含 `#SPILL!` 错误的单元格，不会触发相同的错误，并且 Excel 值可以溢出。

所以，正如你所看到的，在 Excel 中使用 Python 时避免 `#SPILL!` 错误的一种方法是使用变量引用而不是单元格引用。在我们的示例中，O12 溢出区域中的问题单元格很容易发现（参见图 2-160）。对于更复杂的示例，你可以使用错误菜单来查找问题（参见图 2-161）。

![图片](img/f02xx160new.jpg)

**图 2-161** 单击 `#SPILL!` 错误旁边的警告箭头会弹出一个菜单，你可以在其中选择“选择阻碍单元格”选项。



如果你选择“选择阻碍单元格”，则会高亮显示有问题的单元格，并跳转到该单元格。如果存在多个阻碍单元格，它们都会被高亮显示，并且会跳转到第一个单元格（参见图 2-162）。

![单元格 O12 包含 #SPILL! 错误。单元格 R14 包含第一个阻碍，公式栏显示该单元格的内容。单元格 Q16 也被高亮显示为阻碍。](img/f02xx161.jpg)

**图 2-162** 如果你选择“选择阻碍单元格”，则会跳转到第一个阻碍。

一旦阻碍被移除，公式就可以在 Excel 值视图中溢出。如果你只是使用 Excel 值视图来轻松查看内容，你可以通过使用 Python 对象视图并在 Python 编辑器中检查 Excel 值来避免 `#SPILL!` 错误。对于繁忙的工作表以及处理可能超出工作表大小的大型数据集来说，这是一个不错的选择。

#### `#TIMEOUT!`

当 Python 公式的计算时间超过最大分配时间时，通常会触发 `#TIMEOUT!` 错误。此错误可能伴随两条消息：公式超时或 Python 公式超时。让我们来看看它们。

##### 公式超时

如果你收到“公式超时”消息，请重试计算。如果问题仍然存在，你知道该怎么做：重置 Python 运行时。提醒一下，你可以通过选择**公式**选项卡中**Python**组的**重置运行时**，或使用键盘快捷键 **Ctrl+Alt+Shift+F9** 来重置 Python 运行时。

##### Python 公式超时

同样，对于“Python 公式超时”消息，首先要做的是重试计算。如果问题仍然存在，请重置 Python 运行时：选择**公式**选项卡中**Python**组的**重置运行时**，或使用键盘快捷键 **Ctrl+Alt+Shift+F9**。

如果此消息频繁出现，请转到**文件** > **选项**以打开 Excel 选项对话框。然后，在**高级**选项卡上，在**计算此工作簿时**部分下进行如图 2-163 所示的选择。

![显示了 Excel 选项对话框。选择了“高级”选项卡，“计算此工作簿时”部分位于屏幕顶部。工作簿名称在下拉菜单中被选中，其中一个选项是更改 Python 公式超时（以秒为单位）的值。默认值为 30 秒。](img/f02xx162.jpg)

**图 2-163** 可以在 Excel 选项对话框中更改 Python 公式超时值。

通过单击 Python 公式超时选项旁边的信息图标，你可以获取有关更改该值会发生什么的更多信息，但你不会获得有关该值可以是多少的信息（参见图 2-164）。

![Python 公式超时设置的信息说明，这是为 Python 公式执行分配的最大时间长度。一旦达到此值，公式可能会被要求提前终止并返回 #TIMEOUT!。更改此设置将导致工作簿重新计算。](img/f02xx163.jpg)

**图 2-164** 更改 Python 公式超时值会导致工作簿重新计算。

Python 公式超时设置适用于所选的工作簿，不能设置为小于 30 秒或大于 7,999 秒（2 小时 13 分钟）。除非你经常遇到超时错误，否则不应增加超时限制。如果你必须为多个使用标准 Python in Excel 的工作簿设置较长的超时限制，你可能需要考虑获取 Python in Excel 附加组件以获得更快的计算时间。

如果你遇到 `#TIMEOUT!` 错误，第一步应该是重置 Python 运行时。同时考虑关闭并重新打开工作簿。如果打开了多个包含 Python 计算的工作簿，你可以尝试关闭其中一些。如果问题仍然存在，你可以在 Excel 选项对话框中增加 Python 公式超时设置。

请注意图 2-163 中的另一个选项：自动显示 Python 编辑器。如果选中此选项，当触发错误或使用 `print()` 函数时，Python 编辑器将打开。当包含错误或 `print()` 函数的单元格被重新计算时，它也会打开。因为你在本章中使用的示例有时旨在触发错误以演示某个要点，你会发现窗格会不断打开。如果这让你感到困扰，请删除包含错误的单元格或更改“自动显示 Python 编辑器”设置。

#### `#UNKNOWN!`

我们在本章前面讨论 `#BLOCKED!` 错误时简要提到了 `#UNKNOWN!` 错误。如果你在未连接到有效 Python in Excel 许可证的位置打开包含 Python 单元格的 Excel 工作簿，或者使用与 Python in Excel 不兼容的 Excel 版本，你可能会在 Python 单元格中看到 `#UNKNOWN!` 错误。

#### `#FIELD!`

我们在本章前面讨论 `#BLOCKED!` 错误时也简要提到了 `#FIELD!` 错误。如果你在未连接到有效 Python in Excel 许可证的位置打开包含 Python 单元格的 Excel 工作簿，或者使用与 Python in Excel 不兼容的 Excel 版本，你可能会在从 Python 单元格提取 Python 属性的单元格中看到此错误。图 2-165 显示了一个相关的错误消息，该消息表明无法找到本应从 Python 单元格中提取的字段。

![左侧有一个包含 #BLOCKED! 错误的单元格，其右侧的四个单元格每个都包含 #FIELD! 错误。最右侧的单元格被选中，错误三角形被高亮显示。错误消息是“我们找不到字段 Python_typeName”。](img/f02xx164.jpg)

**图 2-165** 如果包含从 Python 单元格提取到 Excel 单元格的 Python 数据的工作簿被重新计算，而 Python in Excel 不可用，则会触发 `#FIELD!` 错误。

### 使用 Python 对象进阶

既然我们已经介绍了很多构建块，你已经准备好接触更多 Python 概念，这些概念将帮助你在 Excel 中转换和分析数据，并构建有效的仪表板。正如前面所承诺的，本节涵盖几个关键的 Python 概念。你已经遇到的概念将在本节中总结，并使用 Excel 数据探讨新概念。

你熟悉将 Python 单元格显示为 Python 对象或 Excel 值。Python 中几乎所有东西都被视为对象。本节重点介绍在使用 Python in Excel 时有用的对象。你可以一次性阅读本节并跟随示例操作，或者在实际工作中遇到特定对象时再查阅本节。本节的示例位于工作簿 `SP Python in Excel Example.xlsm` 中一个名为“更多 Python 语法”的新工作表上。

![注意图标。](img/note.jpg) 注意

请记住，这不是一本 Python 手册。我们选择了能帮助你开始 Python in Excel 之旅的示例和信息。

#### 重新审视变量

你已经理解了使用变量名来标识 Python 对象的重要性。并且你已经学习了变量名的规则：

*   变量名必须以字母或下划线 (`_`) 开头。

*   变量名只能包含字母、数字和下划线。不能包含空格。

*   变量不能与关键字同名。例如，为 `True` 赋值将导致错误。

*   虽然你可以使用 Python 函数名作为变量名，但不建议这样做，因为这可能会引起混淆。

请记住，变量名区分大小写，因此 `df_frame` 和 `Df_frame` 是不同的变量。你可以使用新的语句来更改任何变量的赋值。这是在 Python in Excel 中需要注意的一点。



![提示图标。](img/tip.jpg) 提示

仅在解决方案需要时才使用 Excel 单元格引用。

让我们看一个示例。打开工作簿 `SP Python in Excel Example.xlsm` 中的工作表 **More Python Syntax**。在单元格 `F10` 中，输入以下 Python 代码：

```
df_variable_name = xl("'Range Data'!F10:J15", headers=True)
```

图 2-166 显示了结果。

![单元格 F10 的 Excel 编辑栏包含定义 df_variable_name 的 Python 代码。df_variable_name 的 Excel 值从单元格 F10 溢出显示。](img/f02xx165new.jpg)

**图 2-166** 使用变量 `df_variable_name` 指向一个 Excel 区域。

接下来，在单元格 `R10` 中输入以下引用 `df_variable_name` 的 Python 代码：

```
df_variable_name_ref=df_variable_name
```

图 2-167 显示了结果。

![单元格 R10 的 Excel 编辑栏包含定义 df_variable_name_ref 的 Python 代码。df_variable_name_ref 的 Excel 值从单元格 R10 溢出显示。F10 和 R10 的结果相同。](img/f02xx166new.jpg)

**图 2-167** 创建另一个指向 `df_variable_name` 的 Python 单元格会生成这些结果的副本。

现在，你将在单元格 `L10` 中使用变量 `df_variable_name`。这次，输入以下 Python 代码来引用单个单元格：

```
df_variable_name=xl("'Range Data'!G11")
```

图 2-168 显示了对单元格 `R10` 的影响。

![单元格 L10 的 Excel 编辑栏包含将 df_variable_name 定义为单个单元格的 Python 代码。df_variable_name 的 Excel 值位于单元格 R10 中。L10 和 R10 的结果相同。](img/f02xx167new.jpg)

**图 2-168** 将变量名重新赋值给单个单元格会更改引用该变量的 Python 单元格。

因此，你可以再次使用相同的变量名而不会遇到错误，也可以将其赋值给不同的 Python 对象。这被称为*动态类型*。这是一个灵活的特性，但也可能带来问题。如果你不小心将相同的变量名用于不同的对象，你将重新分配其目标，并且不会收到任何警告。正如你在本例中看到的，将变量名重新赋值给不同的对象并不是障碍。变量 `d_variable_name` 从引用 DataFrame 变为引用字符串，如图 2-169 所示。

![重新赋值的 df_variable_name 的数据类型卡显示一个值为 Components 的 Python 字符串。](img/f02xx168.jpg)

**图 2-169** 将变量名重新赋值给单个单元格会将 Python 对象更改为字符串。

#### 在字符串中存储数据

现在让我们看看 Python 字符串的属性。你已经在本章中一直在使用 Python 字符串。在 `F18` 中，输入以下 Python 代码：

```
message="Hello World"
```

图 2-170 显示了生成的 Python 对象的数据类型卡。

![变量 message 的数据类型卡显示一个值为 Hello World 的 Python 字符串。](img/f02xx169.jpg)

**图 2-170** Python 代码 `df_message = "Hello World"` 生成一个 Python 字符串。

字符串是文本数据，在 Python 中使用字符串比在许多其他语言（包括 VBA）中更容易。在这个例子中，你可以看到你使用双引号 (`"`) 来开始和结束字符串。你也可以使用单引号 (`'`)，但你必须保持选择的一致性：如果用单引号开始字符串，就必须用单引号结束。

你可以使用加号 (`+`) 符号连接字符串。要查看实际操作，请在单元格 `F19` 中输入以下 Python 代码。

```
message_plus="Hello "+'World'
```

图 2-171 显示了结果。

![单元格 F19 的 Excel 编辑栏显示了 message_plus 的 Python 代码。F19 和 F18 中的结果相同。](img/f02xx170.jpg)

**图 2-171** 连接 Python 字符串很容易。

请注意，此示例使用了双引号和单引号。如果你使用单引号，那么双引号可以成为文本的一部分，反之亦然。要查看其工作原理，请在单元格 `F20` 中输入以下 Python 代码：

```
message_plus_quotes="Hello "+'"World"'
```

如图 2-172 所示，结果在 `World` 周围有双引号。

![单元格 F20 的 Excel 编辑栏显示了 message_plus_quotes 的 Python 代码。F19 和 F18 中的结果相同，都是 Hello World，但在单元格 F20 中，单词 World 周围有双引号。](img/f02xx171.jpg)

**图 2-172** 你可以混合使用引号类型以在字符串中包含引号。

在我们继续将字符串与 Excel 数据一起使用之前，请在单元格 `F21` 中输入以下 Python 代码，看看重复字符串是多么容易：

```
message_repeated_plus_quotes="Hello "*3+'"World"'
```

图 2-173 显示了结果。

![单元格 F21 的 Excel 编辑栏显示了 message_repeated_plus_quotes 的 Python 代码。单元格 F20 显示结果 Hello Hello Hello "World"。](img/f02xx172.jpg)

**图 2-173** 你可以使用 `*` 和一个整数在结果中重复字符串。

字符串的一个常见用途是描述计算结果。要查看其工作原理，请在单元格 `F22` 中输入以下 Python 代码：

```
df_Sales = sum(xl("TblExcelData[[#Data],[Sales]]")[0])
```

此代码从 Excel 表格 `TblExcelData` 的 Sales 列中提取数据，将其放入 DataFrame，然后对 DataFrame 的第 0 列（即包含销售数据的列）求和。图 2-174 显示了结果。

![单元格 F22 的 Excel 编辑栏显示了 df_Sales 的 Python 代码。单元格 F22 显示结果 798300。](img/f02xx173.jpg)

**图 2-174** 对 DataFrame 中的一列求和的示例

为了使结果更易于理解，请在单元格 `H22` 中输入以下 Python 代码：

```
df_Sales_desc = f"The total sales is {df_Sales}"
```

图 2-175 显示了结果。

![单元格 H22 的编辑栏显示了 df_Sales_desc 的 Python 代码。单元格 H22 显示生成的字符串。销售总额为 798300。](img/f02xx174.jpg)

**图 2-175** 使用 fstring 将变量与文本组合的示例

此示例展示了 *fstring*（格式化字符串）的使用，用于在文本中包含变量。变量用花括号 (`{}`) 表示。你不需要为变量 `df_Sales` 指定数据类型。但是，因为它是一个数字，你可以添加逗号分隔符，使其显示为 798,300。要查看实际操作，请修改单元格 `H22` 中的代码，使其如下所示：

```
df_Sales_desc = f"The total sales is {df_Sales:,}"
```

图 2-176 显示了结果。

![单元格 H22 的 Excel 编辑栏显示了修改后的 df_Sales_desc 的 Python 代码。单元格 H22 显示生成的字符串：销售总额为 798,300。](img/f02xx175.jpg)

**图 2-176** 如果变量是数字，你可以添加逗号分隔符。

#### 使用数字类型存储数字

我们一直在查看字符串中显示的数值，所以让我们继续讨论数字的存储方式。要查看 DataFrame `df_Sales` 的存储方式，你可以使用该对象的数据类型卡。使用 Python 代码，你也可以使用 `type()` 函数。要查看其工作原理，请在单元格 `J22` 中输入以下 Python 代码：

```
type (df_Sales)
```

如果你查看 Excel 值，你会看到类是 `int`，代表整数（参见图 2-177）。

![单元格 J22 的 Excel 编辑栏显示了读取 df_Sales 类型的 Python 代码。单元格 J22 显示生成的类，int。](img/f02xx176.jpg)

**图 2-177** `type()` 函数揭示了数字的存储方式。

你将在本书示例中使用的另一种数字类型是浮点数。要了解其工作原理，请在单元格 `F23` 中输入小数 **56.78**，并在单元格 `J23` 中输入以下 Python 代码：

```
type(xl("F23"))
```




图 2-178 展示了结果。

![单元格 J23 的 Excel 公式栏显示了用于读取 56.78 类型的 Python 代码。单元格 J23 显示结果为 float 类型。](img/f02xx177.jpg)

**图 2-178** `type()` 函数揭示了小数的存储方式。

你有时可能需要将整数转换为浮点数，反之亦然。有函数可以实现这一点。要查看其工作原理，请在单元格 H23 中输入以下 Python 代码：

```
int(xl("F23"))
```

从 图 2-179 所示的数据类型卡可以看出，Excel 中的 Python 将该值转换为了整数。

![单元格 H23 的 Excel 公式栏显示了将 56.78 转换为整数的 Python 代码。单元格 H23 显示结果为整数 56。单元格 H23 的数据类型卡表明结果类为 int。](img/f02xx178.jpg)

**图 2-179** `int()` 函数通过移除小数点后的值将浮点数转换为整数。

要将整数转换为浮点数，请使用 `float()` 函数。要查看其实际效果，请在单元格 H24 中输入以下 Python 代码：

```
float(xl("H23"))
```

结果在 Excel 单元格中可能看起来有误导性，但如 图 2-180 中的数据类型卡所示，Excel 中的 Python 已将 56 转换为浮点数。

![单元格 H24 的 Excel 公式栏显示了将 56 转换为浮点数的 Python 代码。单元格 H24 仍然显示 56。单元格 H23 的数据类型卡表明结果类为 float，值为 56.0。](img/f02xx179.jpg)

**图 2-180** `float()` 函数通过添加小数点将整数转换为浮点数。

![注意图标。](img/note.jpg) 注意

Python 中的数学运算符与 Excel 中的相同，除了幂运算符。如果你想计算 2 的 3 次方，Python 表达式是 `2**3`。

##### 使用小数简化

对于本书中的示例，浮点数和整数类型就足够了。然而，还有其他一些类型可能有助于解决计算问题。例如，如果使用浮点数得到不准确的结果，小数类型会很有用。在这种情况下，你需要将浮点数转换为字符串，然后将字符串转换为小数。为此，你需要 decimal 库。要尝试一下，请在单元格 H25 中输入以下 Python 代码：

```
import decimal
decimal.Decimal(str(xl("F23")))
```

函数 `str()` 将数字转换为字符串，然后函数 `Decimal()` 将字符串转换为小数。图 2-181 展示了结果。

![单元格 H25 的 Excel 公式栏显示了将 56.78 转换为小数的 Python 代码。单元格 H25 显示 Decimal。](img/f02xx180.jpg)

**图 2-181** 你可以导入 decimal 库将浮点数转换为小数。

小数类型无法表示为 Excel 值。图 2-182 展示了单元格 H25 的数据类型卡。

![数据类型卡显示了一个小数。值为 56.78，类为 decimal.Decimal，类型为 decimal。](img/f02xx181.jpg)

**图 2-182** 数据类型卡显示了小数值和类 `decimal.Decimal`。

因为小数无法作为 Excel 值查看，所以这种转换仅在需要纠正罕见的浮点计算问题时才需要。

##### 创建和使用复数

一些数学计算使用复数。复数由实部和虚部表示。虚数的单位是 -1 的平方根，称为 `i`。复数的表达式是 `a + bi`，其中 `a` 是实部，`b` 是虚部。这是创建复数的 Python 函数：

```
complex(real, imaginary)
```

如果未指定参数 `real` 和 `imaginary`，它们默认为零。

要查看复数 Python 类型，请在单元格 H27 中输入以下 Python 代码：

```
complex(3,2)
```

图 2-183 展示了结果。

![Excel 公式栏显示了在单元格 H27 中创建复数的 Python 代码。单元格 H27 包含一个名为 complex 的 Python 对象。](img/f02xx182.jpg)

**图 2-183** 可以使用 `complex()` 函数创建复数。

如 图 2-184 所示，单元格 H27 的数据类型卡显示了你创建的复数。

![数据类型卡显示值为 (3+2j)，类型和类均为 complex。](img/f02xx183.jpg)

**图 2-184** 复数表示为 (3+2j)。

正如预期的那样，复数无法作为 Excel 值查看。

![注意图标。](img/note.jpg) 注意

Python 中使用 `j` 而不是 `i` 作为复数单位，这源于工程上使用 `j` 的惯例。这样做的好处是更容易与数字区分开来。在 Python 论坛上关于使用 `j` 而不是 `i` 的争论一直存在，但这不会改变。

#### 使用布尔值表示 `True/False` 值

既然你已经了解了数值对象，让我们继续学习布尔值，它用于表示 `True`/`False` 值。你之前在使用 Python 函数 `xl()` 时已经用过 `True` 和 `False`：

```
xl("source", headers = True/False)
```

![注意图标。](img/note.jpg) 注意

布尔类型 `True` 和 `False` 的首字母是大写的。请记住 Python 区分大小写。

解释布尔类型对于测试对象中是否存在数据很有用。以下是布尔运算符：

*   `and`（或 `False and True`）

*   `or`（或 `False or True`）

*   `not`（或 `not True`）

*   `==`

*   `!=`

*   `<`

*   `>`

每个对象都有一个布尔属性，大多数对象的求值结果为 `True`。有些对象的求值结果为 `False`、`0` 和其他空值，例如空字符串。当你使用 `print()` 命令时，你遇到了 Python 对象 `None`，因为这个命令在 Excel 前端不使用。`None` 是一个表示值缺失的 Python 常量，它的求值结果为 `False`。

要检查一个对象是 `True` 还是 `False`，你可以使用 `bool()` 函数。要查看其工作原理，请在单元格 H28 中输入以下代码：

```
bool(xl("H27"))
```

图 2-185 展示了结果。

![单元格 H28 的公式栏包含用于确定单元格 H27 中对象布尔值的 Python 代码。H28 中的结果是 Python 对象 TRUE。](img/f02xx184.jpg)

**图 2-185** 复数 Python 对象的布尔类型是 `True`。

图 2-186 展示了单元格 H28 的数据类型卡。

![单元格 H28 的数据类型卡显示值为 True，类为 bool，类型为 bool。](img/f02xx185.jpg)

**图 2-186** 布尔值是 `True`，结果的类和类型都是 `bool`。

#### 使用索引提取部分字符串

现在我们准备看看如何提取部分字符串。为此，你需要更多地了解 Python 索引。

Python 使用*从零开始的索引*，这意味着你从 0 开始计数。我们已经在 DataFrame 中看过索引，但它也可以用于许多其他 Python 对象。最简单的例子是在字符串中使用索引。要使用 Python 在 Excel 中获取字符串的部分内容，请在单元格 F30 中输入以下字符串作为 Excel 公式：

```
"Sales for Department Admin in June 2024"
```

然后将此数据提取到单元格 F31 的 DataFrame 中：

```
df_string_for_index = xl("F30")
```

此字符串中的每个字符（包括空格）都可以通过索引访问。Python 从任一端从 0 开始计数。要使用索引提取字符，请在字符索引周围使用方括号（`[]`）。要查看其工作原理，请在单元格 H31 中输入以下 Python 代码：

```
df_string_for_index[10]
```

结果是 `D`。从另一端计数也可以得到相同的结果。要查看其实际效果，请在单元格 H31 中输入以下代码：

```
df_string_for_index[-29]
```




从字符串中提取单词更为实用，这被称为*切片*。切片与之前学习 Python 语法时我们了解的从范围创建列表有相似之处，例如：

```
numbers_list=list(range(1,5))
```

你之前已经看到，使用这种方法时，范围会延伸到第二个数字之前的那个数字。切片的工作方式相同：起始区间包含在内，但停止区间不包含。要从`df_string_for_index`中提取单词`Department`，请将单元格 H31 中的 Python 代码替换为以下代码：

```
df_string_for_index[10:20]
```

第二个数字是最后一个字母之后字符的索引，而不是要提取的字符串的长度。你也可以从另一端开始，就像处理单个字符时那样。要尝试一下，请输入以下代码：

```
df_string_for_index[-29:-19]
```

你还可以添加第三个参数：`step`。`step`参数对于其他 Python 对象（如列表）可能很有用。在这里，它将从开头到结尾每隔三个字符取一个：

```
df_string_for_index[0::3]
```

结果是`Sef ptnAiiJe0`。每隔三个字符收集一次可能没什么用，但如果是 Excel 数据范围中的每隔三个项目呢？要看看这是否有用，请在单元格 F33:F45 中输入以下数据范围：

```
Company: A
Sales: 1000
Region: 1
Company: B
Sales: 200
Region: 2
Company: C
Sales: 4000
Region: 3
Company: D
Sales: 1500
Region: 4
```

然后在单元格 H33 中输入以下 Python 代码：

```
xl("F33:F44")[0::3]
```

图 2-187 展示了结果。

![单元格 H33 的 Excel 公式栏显示了从数据范围中提取每隔三行的 Python 代码。数据范围也已显示。单元格 H33 中的结果显示为 Excel 值，并溢出显示所有公司的行号和名称。](img/f02xx186.jpg)

**图 2-187** 你可以对数据范围进行切片以提取公司数据。

四个公司名称存储在一个 DataFrame 中，并带有它们的行号。请注意，这与选择行号不同。为了证明这一点，你可以将单元格 H33 中的 Python 代码替换为以下代码：

```
xl("F33:F44")[-12::3]
```

这给出了相同的结果，但是通过使用反向索引实现的。

### 存储和使用日期

作为 Excel 用户，你可能熟悉 Excel 存储日期的方式。日期是一个序列号，从 1900 年 1 月 1 日开始计数。你可以在 Excel 选项对话框中更改此设置，但出于本书的目的，你将使用标准设置。当你在单元格中输入日期时，Excel 会为你格式化日期使其看起来像日期，但将其存储为浮点数。如果你还指定了时间，你可以精确到毫秒。

没有输入时区的选项。日期的默认格式基于你计算机上的 Windows 语言和区域设置（参见图 2-188）。你也可以更改单元格格式以显示不同的日期格式，但存储的浮点数保持不变。

![显示了语言和区域设置。顶部是国家或地区。在此示例中，它是英国，但有一个下拉菜单可以更改它。还有一个区域格式设置，当前是推荐的，但有一个下拉菜单可以更改它。在此之下，区域格式设置显示为英语（英国），并显示了与该区域关联的日期和时间格式。一个信息图标警告说，某些应用可能需要关闭并重新打开才能使格式更改生效。](img/f02xx187.jpg)

**图 2-188** Excel 的日期格式基于用户的语言和区域设置。

在 Python 中，日期和日期时间存储在`datetime`对象中。在我们探讨如何创建`datetime`对象之前，你需要了解在 Python in Excel 中将 Excel 日期时间转换为 Python 对象是多么容易。在单元格 H46 中输入日期**2025 年 1 月 23 日**。图 2-189 中的示例显示了英国区域，单元格格式设置为显示月份名称以避免任何混淆。

![单元格 F46 包含英国格式的日期。设置单元格格式对话框显示日期类别，并选择了*2012 年 3 月 14 日类型。](img/f02xx188.jpg)

**图 2-189** 可以应用单元格格式来更改日期的显示方式。

![注意图标。](img/note.jpg) 注意

你可以以任何你喜欢的方式显示日期，因为格式不会改变其存储方式。

要查看日期格式的实际效果，请在单元格 H46 中输入以下 Python 代码：

```
df_date = xl("F46")
```

Python 对象显示在 Excel 单元格中，并使用默认的日期格式。图 2-190 显示了此示例的结果，尽管你的结果将显示你的默认日期格式。

![单元格 H46 包含将日期提取到单元格 F46 的 Python 代码。单元格 H46 显示为 Python 对象，使用 Excel 默认日期格式。](img/f02xx189.jpg)

**图 2-190** 当 Python 日期显示为 Python 对象时，使用 Excel 默认日期格式。

单元格 H46 的数据类型卡揭示了 Python 类型和类（参见图 2-191）。

![数据类型卡以 YYYY-MM-DD HH:MM:SS 格式显示值的日期部分。类是 datetime.datetime，类型是 datetime。](img/f02xx190.jpg)

**图 2-191** Python 日期的数据类型卡显示了日期的 Python 格式，其中包括时间。

在此示例中，你已经看到将 Excel 日期提取到 Python 中很容易。现在，让我们看看如何使用 Python 提取日期的一部分。在单元格 H47 中输入以下 Python 代码以从`df_date`中提取日期：

```
df_day=df_date.day
```

在单元格 H48 中输入以下 Python 代码以从`df_date`中提取月份：

```
df_month=df_date.month
```

在单元格 H49 中输入以下 Python 代码以从`df_date`中提取年份：

```
df_year=df_date.year
```

每个示例的结果都是一个整数，如图 2-192 所示。

![单元格 H49 的 Excel 公式栏显示了从 df_date 中提取年份的 Python 代码。单元格 H47、H48 和 H49 分别显示 df_date 的日期、月份编号和年份。](img/f02xx191.jpg)

**图 2-192** 从`datetime`对象中提取日期、月份编号和年份。

要提取月份名称，你必须使用不同的函数先将日期时间转换为字符串。为此，在单元格 H50 中输入以下 Python 代码：

```
df_month_name=df_date.strftime("%B")
```

图 2-193 显示了结果。

![单元格 H50 的 Excel 公式栏显示了从 df_date 中提取月份名称的 Python 代码。单元格 H50 显示 January。](img/f02xx192.jpg)

**图 2-193** 你可以使用`strftime()`函数提取月份名称。

你可以使用`strftime()`（代表“string from time”）来重新格式化日期的显示方式。要了解其工作原理，在单元格 H51 中输入以下 Python 代码：

```
df_reformat = df_date.strftime("%A  %d - %m - %Y")
```

此示例演示了提取日期组件的主要符号。时间段中其他常见的组件是`%H`表示小时，`%M`表示分钟。如你所见，这里的大小写也很重要。图 2-194 显示了使用`df_reformat`的结果。

![单元格 H51 的 Excel 公式栏显示了控制 df_date 显示的 Python 代码。单元格 H51 将日期显示为 Thursday 23 - 01 - 2025。](img/f02xx193.jpg)

**图 2-194** 你也可以使用`strftime()`函数来控制日期的显示方式。

### 创建和使用字典

Python 字典类似于列表，因为它是一个 Python 对象的集合。然而，每个对象都有一个键。要创建一个将产品链接到账户代码的简单字典，请在单元格 F53 中输入以下 Python 代码：



```
dict_Products = {"Chains":14827,
                 "Socks":14786,
                 "Shorts":14928,
                 "Tights":14848}
```

图 2-195 展示了结果。在此示例中，产品是键，它链接到一个账户代码。

![单元格 F53 的 Excel 公式栏显示了用于创建字典的 Python 代码。Python 对象 dict 出现在单元格 F53 中。](img/f02xx194.jpg)

**图 2-195** 创建一个 Python 字典

图 2-196 展示了单元格 F53 的数据类型卡。

![数据类型卡显示了标题 dict 以及输入的每一对键值。](img/f02xx195.jpg)

**图 2-196** Python 字典的数据类型卡

此数据类型卡包含的信息与你目前见过的卡片不同。没有 Python 类。类型 `dict` 是标题，每一对键值都显示为键下方的值。`dict` 对象的 Excel 值视图还在 `dict` 一词旁边显示一个字典图标。你可以点击这个看起来像两张纸堆叠的字典图标，查看一个类似的卡片，如图 2-197 所示。

![在工作表中，显示了单元格 F53 的 Excel 值。此单元格中有一个看起来像两张纸堆叠的 dict 图标。数据类型卡也已显示。](img/f02xx197new.jpg)

**图 2-197** 在 Excel 值视图中，可以通过 dict 图标访问 Python 字典的数据类型卡。

你可以使用类似的语法来更改或添加字典中的键值对。要在我们的字典示例中查看此操作，请在单元格 F54 中输入以下 Python 代码：

```
dict_Products = dict_Products | {"Bells":14852}
```

新值将被分配给键 `"Bells"`。如果该键存在，它将被赋予新值。如果该键不存在，则会添加一个新的键值对。请记住，Python 区分大小写，因此在更新键时务必小心。

检查单元格 F54 中的结果，然后在单元格 F55 中输入类似的 Python 代码，为 `"Bells"` 赋予一个新值：

```
dict_Products = dict_Products | {"Bells":17852}
```

你可以使用 `get()` 从字典中提取一个值。在单元格 F56 中输入以下 Python 代码，以获取键 `"Bells"` 对应的账户代码：

```
dict_Products.get("Bells")
```

你应该会看到你赋予键 `"Bells"` 的值。如果键不存在，你也可以包含一个错误处理。为此，请在单元格 F57 中输入以下 Python 代码：

```
dict_Products.get("jackets","N/A")
```

Excel 中的 Python 返回值 `"N/A"`，因为 `"jackets"` 不在字典中。

图 2-198 展示了本节的结果。

![获取 "jackets" 的 Python 代码位于单元格 F57 的公式栏中。由于未找到该键，F57 中显示 N/A。](img/f02xx196.jpg)

**图 2-198** 如果未找到键，可以指定一个错误处理。

#### 使用元组防止意外修改

如果你想创建一个无法更改的列表，你需要一个名为 *元组* 的 Python 对象，它类似于列表。你可以使用元组来避免意外更改数据。例如，要创建一个部门 `regions` 的元组，请在单元格 F59 中输入以下 Python 代码：

```
tp_regions="NORTH","SOUTH","EAST","WEST"
```

此元组的 Excel 值视图看起来像一个列表，如图 2-199 所示。

![创建元组 tp_regions 的 Python 代码位于单元格 F59 的公式栏中。元组的 Excel 值从单元格 F59 溢出显示。](img/f02xx197.jpg)

**图 2-199** 元组的 Excel 值视图看起来像一个列表。

要查看尝试更改元组元素之一会发生什么，请在单元格 H59 中输入以下 Python 代码：

```
tp_regions[0]="North"
```

在这种情况下，你试图将元组 `tp_regions` 中的第一个项目从 `"NORTH"` 更改为 `"North"`。图 2-200 展示了结果。

![尝试更改元组 tp_regions 中第一个项目的 Python 代码位于单元格 H59 的公式栏中。单元格 H59 中出现 Python 错误，并且 Python 编辑器已打开，显示错误消息 “TypeError: 'tuple' object does not support item assignment.”](img/f02xx198.jpg)

**图 2-200** 不允许尝试更改元组中项目的值。

如你所见，你只能被阻止更改现有元组中的值。但是，你可以使用相同的变量 `tp_regions` 指向一个新的元组。

![注意图标。](img/note.jpg) 注意

如果觉得元组难以理解，请不要担心；这是编程中的一个高级概念。它将在本书后面由 Copilot 生成的一些 Python 代码中使用，届时我们将探讨如何访问元组中包含的数据。

#### 使用集合查找列表中的唯一值

*集合* 是一个不能包含重复元素的列表。集合的一个实际用途是查找列表中的唯一值。要查看其工作原理，请在单元格 F64 中输入以下 Python 代码：

```
set_Products=set(df_contig_range[2])
```

图 2-201 使用 Excel 值视图展示了结果。

![从 df_contig_range 的 Products 列创建集合的 Python 代码位于单元格 F64 的公式栏中。唯一的 Products 从单元格 F64 溢出显示。](img/f02xx199.jpg)

**图 2-201** 集合可用于查找列表或列中的唯一值。

![注意图标。](img/note.jpg) 注意

你必须选择 DataFrame 的一列，而不是整个 DataFrame。

要在单元格 H64 中创建另一个集合，请在该单元格中输入以下 Python 代码：

```
set_challenge_Products=set(df_data_range[0])
```

本章前面的一个挑战是找出在 `df_contig_range` 中但不在 `df_data_range` 中的产品。一种查找产品的方法是创建集合并使用 `difference()`。为此，请在单元格 J64 中输入以下代码：

```
set_ProductsMatch = set_Products.difference(set_challenge_Products)
```

图 2-202 展示了结果。

![注意图标。](img/note.jpg) 注意

你可以以任意顺序输入这两个集合，得到的结果是相同的。

![查找两个集合差集的 Python 代码位于单元格 J64 的公式栏中。答案出现在单元格 J64 中。](img/f02xx200.jpg)

**图 2-202** 你可以使用 `difference()` 函数来查找一个集合中缺失的值。

还有两个其他常见的集合运算符：

*   **并集：** 查找存在于任一集合中的元素。

*   **交集：** 查找同时存在于两个集合中的元素。

你还可以对两个以上的集合执行操作。例如，如果你有三个集合——A、B 和 C——你可以使用以下代码来查找在 A 中但不在 B 或 C 中的元素：

```
set_differences = A.difference(B,C)
```

在本节中，你只是初步了解了集合的可能性。集合论在数学和数据分析中被广泛使用。

##### 使用条件表达式

条件表达式允许你根据问题的答案遵循一条路径。在 Python 中，条件表达式的关键词是 `if`、`elif` 和 `else`。

例如，要根据一个值设置费率，你可以输入以下 Python 代码：

```
value = 44
if value <=10:
    rate = 50
elif value <=30:
    rate = 40
elif value <=50:
    rate = 20
else:
    rate = 10
rate
```

当此 Python 代码在 Python 单元格中执行时，结果为 `20`。

![注意图标。](img/note.jpg) 注意

此处显示的代码中的缩进是必需的。如果你弄错了，Python 解释器会通知你！

如果你想用不同的值运行此代码，你需要使用循环。

#### 使用循环进行计数

为了探索循环，让我们从另一个简单的例子开始。从你之前创建的集合 `set_Products` 开始。你可以使用以下 Python 代码来计算集合中的实体数量：

```
count=0
for product in set_Products:
    count=count+1
count
```



当执行这段 Python 代码时，Python 单元格中的结果为`7`。

当`count`为`3`时，你可以停止计数。有两种方法可以实现。第一种方法是使用`break`跳出循环：

```
count=0
for product in set_Products:
    if count==3:
      break
    else:
         count=count+1
count
```

第二种方法是使用`continue`继续循环但跳过`count+1`：

```
count=0
for product in set_Products:
    if count==3:
        continue
    else:
        count=count+1
count
```

最后，这是一个简单的`while`循环示例，它也返回值`3`：

```
count=0
while count<=2:
    count=count+1
count
```

本节介绍的 Python 语法应该足以让你入门，但在结束本章之前，还有一个领域需要涵盖：你需要了解如何编写自己的 Python 函数。

### 创建你自己的 Python 函数

到目前为止，你一直在示例中使用预加载的 Python 函数。你也可以创建自己的函数。

Python `function`（函数）是一个被赋予函数名的代码块。命名函数的规则与命名变量的规则相同。与变量一样，将一个新函数赋给一个名称意味着该名称不再引用之前的函数。一旦创建了函数，你就可以在任何 Python 单元格中通过使用函数名来调用它。请记住 Python 的计算顺序：定义函数的单元格左侧和上方的单元格会在函数定义之前执行，因此它们不会识别该函数。

你会发现，当需要重复相同的代码行时，函数非常有用。在维护 Python 代码时，调用函数比每次出现这些行时都进行修改更高效。在创建可以使用该函数的新代码时，它也能节省时间和空间。要创建一个函数，你需要以关键字`def`开头。例如，在单元格 F91 中输入以下 Python 代码：

```
def fn_hello():
    return "Hello, I am a function"
fn_hello()
```

图 2-203 展示了结果。

![单元格 F91 的 Excel 公式栏包含定义 fn_hello()的 Python 代码。返回的文本显示在单元格 F91 中。](img/f02xx201.jpg)

**图 2-203** 创建一个基本函数

这个简单的例子向你展示了编写自己函数所需的基本语法。在定义和调用函数时，即使没有参数，你也必须在函数名后使用括号。在`def`语句后必须使用冒号（`:`），并且必须缩进`return`语句。与 Python 中一样，所有内容都区分大小写。

考虑这个带有参数和条件的例子：

```
def fn_UKtoUS(uk_word):
    if uk_word.lower() =="colour":
        return "color"
    elif uk_word.lower() =="analyse":
        return "analyze"
    else:
        return "No, I'm not changing it"
fn_UKtoUS("Colour")
```

在这个例子中，我们使用`lower()`将`uk_word`转换为小写。当参数设置为`"Colour"`时，运行函数的结果是`"color"`。参数`uk_word`是必需的。要输入可选参数，你必须指定默认值，如以下代码所示：

```
def fn_UKtoUS(uk_word,skip_colour=True):
    if uk_word.lower() =="colour" and not skip_colour:
        return "color"
    elif uk_word.lower() =="analyse":
        return "analyze"
    else:
        return "No, I'm not changing it"
fn_UKtoUS("Colour")
```

因为我们没有为`skip_colour`指定值，所以它的值是`True`。函数将返回`"No, I'm not changing it"`。在 Python 代码中，参数的顺序不必与函数定义的顺序相同。我们可以通过按名称指定参数，以任何顺序放置它们，如下所示：

```
fn_UKtoUS( skip_colour=False,uk_word="Colour")
```

这将返回值`"color"`。

### 总结

在本章中，你学到了很多，并完成了大量示例。你首先学习了 Python 在 Excel 中的可用位置以及如何访问它。通过简单的 Python 示例，你探索了 Excel 前端与其他平台的不同之处。你了解了 Python 对象的创建方式以及如何查看它们的属性。你从简单的 Python 对象入手，逐步学习到数组，并提取了 Excel 实体。你学习了如何排查在 Excel 中使用 Python 时遇到的错误。最后，你熟悉了更多的 Python 语法。

我们决定以这种方式介绍 Python 对象，因为本章的重点是 Python 与 Excel 数据交互的方式。你已经对 Python 对象和结构有了足够的了解，可以继续学习更复杂的 Python 代码，并为本书其余部分的示例做好了准备。即使你计划使用 AI 来编写 Python 代码，你也必须理解正在创建的内容，以便能够排查错误并调整生成的代码，从而讲述数据的故事。

在下一章中，你将学习 Python 社区创建的一些 Python 库，这些库通过使用经过验证的 Python 代码模块，帮助你执行高级数据分析。

## 第 3 章

## 使用 Python 库

**在本章中，你将：**

*   了解 Python 库的概述

*   探索 Python 在 Excel 中预加载的库

*   了解 Microsoft 推荐与 Python in Excel 一起使用的库

![注意图标。](img/note.jpg) 注意

要跟随本章中的示例，你必须下载随本书附带的资源。如果你还没有这些资源，请访问*[`www.sumproduct.com/python-in-excel-book-resources`](https://www.sumproduct.com/python-in-excel-book-resources)*，并将文件下载到与你的 Python in Excel 许可证关联的文件夹中。对于本章，你将首先访问工作簿**SP Python in Excel Example Starter File Chapter 3.xlsm**。

### 什么是 Python 库？

我们之前将 Python 库定义为可重用的代码模块、函数和其他 Python 对象的集合。Python 标准库包含在所有使用 Python 的平台上。Python 是一种开源语言，编程社区一直被鼓励开发和共享代码。因此，现在有无数的库可用于解决各种学科和许多不同平台上的任务。

一些 Python 库非常流行且对组织至关重要，以至于非营利组织 NumFOCUS 应运而生，旨在赞助选定的 Python 库。其目标是提供一个更正式的结构来支持和组织社区。此后，NumFOCUS 已扩展到涵盖许多开源项目。该组织“设想一个包容性的科学和研究社区，利用积极支持的开源软件为更美好的世界做出有影响力的发现。”NumFOCUS 由大型公司和成员捐款赞助。要了解更多信息，请参阅*[`www.numfocus.org`](https://www.numfocus.org)*。

Python in Excel 支持的 Python 库包括`pandas`、`NumPy`和`Matplotlib`。你已经发现`pandas`对于 Python in Excel 至关重要，你将在本章中学习`NumPy`和`Matplotlib`（包括`pyplot`模块），以及其他一些预加载的库。

在指代 Python 代码集合时，会使用各种术语，这可能会引起混淆：

*   *项目*（*project*）指的是文件和信息的集合，通常处于不同的发布版本中。随着功能的请求和提供，会创建多个发布版本。

*   *发布版本*（*release*）是项目的一个版本，在项目被修改并与社区共享时创建。一个发布版本包含一个或多个文件。

*   *文件*（*file*），也称为包（package）或库（library），是你可以在 Python in Excel 中搜索和下载使用的东西。



你可以通过访问 [`pypi.org`](https://pypi.org) 来查看当前有多少 Python 项目、版本和文件可用。在撰写本文时，PyPI 上有 673,608 个 Python 项目可用（参见 图 3-1）。

![PyPI 网站的主页如图所示。标题是“使用 Python 包索引查找、安装和发布 Python 包”，并有一个搜索栏，允许你搜索所需代码的项目。你也可以浏览 673,608 个可用项目。](img/f03xx001new.jpg)

**图 3-1** 可以在 PyPI 网站上查看可用的 Python 项目、版本和文件的数量。

由于 Excel 中的 Python 使用 Anaconda 平台，因此你可以导入 Excel 中 Python 的库是 Anaconda 支持的那些库。Anaconda 使你能够访问超过 400 个包以在 Excel 中使用。^(1) 本章并非试图涵盖所有可用的库，而是专注于预加载的库以及 Microsoft 推荐的、适合支持 Excel 中 Python 的库。与 Excel 中 Python 的许多功能一样，自我们撰写本章以来，推荐的库列表可能已经扩展。图 3-2 显示了截至撰写本文时的列表开头。

^(1) "Excel 中的 Python 包是什么？" Anaconda 博客，访问于 2025 年 6 月 10 日，[`www.anaconda.com/blog/what-are-python-packages-in-excel`](https://www.anaconda.com/blog/what-are-python-packages-in-excel)。

正如你在 第 2 章 "了解 Excel 中的 Python" 中所看到的，要在 Excel 中的 Python 中加载库，你需要使用语法 `import library_full_name as library_alias`。然而，并非所有推荐的库都使用这种标准的 `import` 语句，正如你将在本章末尾看到的，那里你也可以找到所有推荐库的列表。

![图片](img/f03xx002.jpg)

**图 3-2** Microsoft 为 Excel 中的 Python 推荐了 Anaconda 支持的库的一个子集。

### 在 Excel 中的 Python 中使用预加载的库

`pandas` 库对于处理 Excel 数据是必需的，而 Excel 中 Python 预加载的其他库之所以被选中，是因为它们适合处理 Excel 数据。你可能还记得，你可以通过单击 **公式** 选项卡上 **Python** 部分中的 **初始化** 按钮来打开初始化窗格，从而查看已加载的库（参见 图 3-3）。

![初始化窗格显示了 NumPy、pandas、matplotlib.pyplot、statsmodels、seaborn、excel 和 warnings 的导入语句。xl() 函数的默认转换也显示为 excel.set_xl_scalar_conversions(excel.convert_to_scalar) 和 excel.set_xl_array_conversions(excel.convert_to_dataframe)。](img/f03xx003.jpg)

**图 3-3** 初始化窗格显示了预加载的 Python 库。

这些 Python 库当前已预加载：

*   **NumPy：** 此库允许你执行数学和逻辑操作，使用数组而不是你已经见过的更笨重的 Python 列表。

*   **pandas：** 此库建立在 NumPy 库之上，专为数据操作和分析而设计。`pandas` DataFrame 类似于 Excel 工作表中的数据，是将 Excel 数据作为 Python 对象读取的关键。DataFrame 包含二维数据和数据标签。

*   **Matplotlib：** 此库使得快速创建绘图成为可能。`pyplot` 模块在 Excel 中的 Python 中是预加载的。`matplotlib.pyplot` 是一个应用程序编程接口 (API)，允许你使用 Matplotlib 库中的 Python 代码快速创建绘图，正如你将在本章的几个示例中看到的那样。

*   **statsmodels：** 顾名思义，此库有助于创建和分析统计模型。

*   **seaborn：** 此库具有使用 `matplotlib.pyplot` 的函数，可提供对更复杂和多样化可视化的访问。

在 第 2 章 中，你已经看到了一些使用 `pandas` 和 NumPy 的示例。接下来，我们将从 `pandas` 开始，仔细研究每个预安装的库。

#### pandas

在 第 2 章 中，当你研究如何将 Excel 实体提取为 Python 对象时，你广泛使用了 `pandas`。根据 Anaconda 的说法，`pandas` 的目的是在 Python 中进行数据分析。由于 `pandas` 也是从 Excel 读取数据的主要工具，它是 Excel 中 Python 的明星。`pandas` 对于将大型原始数据集转换为有用信息特别有用，在本节中，我们将研究如何使用 `pandas` 来清理和准备数据：

*   *清理数据* 意味着通过删除或更正包含错误、不一致或与任务无关的数据来提高数据质量；它也可能涉及填写缺失值。

*   *准备数据* 涉及将其转换为适合分析的格式。它可能包括合并（我们在 第 2 章 的挑战示例中已经研究过）和删除重复项。可能还需要数据透视和逆透视等转换来准备数据。

要尝试清理数据，请打开 **SP Python in Excel Example Starter File Chapter 3.xlsm** 工作簿并转到 **Pandas Clean and Transform** 工作表。你应该会看到一个缺少一些数据的数据集，如 图 3-4 所示。

![在 Pandas Clean and Transform 工作表上，有两列数据，标题为 Company Name 和 Sales，共五行。一行缺少公司名称，另一行缺少销售额。](img/f03xx004.jpg)

**图 3-4** 一个缺少一些值的数据集

你的任务是删除缺少数据的行。为此，请在单元格 `G10` 中输入以下两行 Python 代码：

```python
df_raw_data=xl("D10:E15", headers=True)
df_company_data=df_raw_data.dropna()
```

第一行很熟悉：你用它将 Excel 数据范围提取到 DataFrame 中。第二行包含函数 `dropna()`，其语法如下：

```python
DataFrame.dropna(*, axis=0, how=<no_default>, thresh=<no_default>, subset=None, inplace=False,
ignore_index=False)
```

正如你在语法中看到的，可以向此函数传递几个参数：

*   **`*`：** 此参数表示可以向函数传递一个元组。

*   **`axis`：** 此参数表示是删除包含缺失值的行（`0` 或 `'index'`）还是列（`1` 或 `'columns'`）。默认值为 `0`。

*   **`how`：** 此参数表示当行或列至少有一个 NA（空）值（`any`）或所有值都是 NA（`all`）时，是否从 DataFrame 中删除该行或列。默认值为 `all`。

*   **`thresh`（整数）：** 此参数允许你选择性地指定行或列有效的非 NA 值的数量。此参数不能与 `how` 结合使用。

*   **`subset`：** 你可以选择性地指定要沿另一个轴（行/列）考虑的标签。例如，如果你要删除行，这将是要包含的列的列表。

*   **`inplace`（布尔值）：** 此参数表示是修改 DataFrame 还是创建一个新的 DataFrame。默认值为 `False`。

![注意图标。](img/note.jpg) 注意



许多 Python 函数经过设计和修订，使其具有灵活性，以便在各种应用中使用。这意味着通常有一个很长的参数列表，可以根据函数使用的上下文以不同方式使用。对于本章定义的函数，我们提供的参数比你在本书练习中所需的要多。我们希望让你了解这些函数的使用方法，并提供在你成为更高级的 Python 用户时会受益的信息。作为 Python 初学者，你可能还不理解所有术语。

在单元格 G10 中使用的 Python 代码中，你使用了这些参数的默认值。

本示例中的 Python 代码会删除任何包含缺失值（NA）的行，并创建一个新的 DataFrame（参见图 3-5）。

![单元格 G10 的公式栏包含用于删除包含缺失值的行的 Python 代码。在单元格 G10 中，Excel 值视图显示了三行没有缺失值的数据。](img/f03xx005.jpg)

**图 3-5** 函数`dropna()`可用于删除具有指定数量缺失值的行或列。

在这种情况下，我们特意在 DataFrame 中保留了 Python 行索引，以显示选择了哪些行。但是，如果你想在不显示索引的情况下显示数据，可以将`reset_index()`函数添加到`dropna()`函数中：

```
df_raw_data=xl("D10:E15", headers=True)
df_company_data=df_raw_data.dropna().reset_index(drop=True)
```

另一种方法是指定数据缺失时要使用的值。要查看其工作原理，请在单元格 K10 中输入以下 Python 代码：

```
df_company_filled_data=df_raw_data.fillna("Data Missing")
```

这次，你使用的是`fillna()`，其语法如下：

```
DataFrame.fillna(value=None, *, method=None, axis=None, inplace=False, limit=None)
```

以下是你可以使用`fillna()`指定的参数：

*   **`value`：** 此参数可以是标量、字典、Series 或 DataFrame（但不能是列表），是用于填充空值的值（在此示例中，`value`是"`Data Missing`"）。对于更复杂的数据集，你可能会使用字典、Series 或 DataFrame 的值，并指定每个索引（对于 Series）或列（对于 DataFrame）要使用的值。不在字典、Series 或 DataFrame 中的值将不会被填充。

*   **`method`：** 此参数可以设置为`'bfill'`、`'ffill'`或`None`。这相当于向下填充或向上填充。在重新索引的 Series 中，`'ffill'`（代表*前向填充*）表示将最后一个有效观测值向前传播到下一个有效观测值，而`'bfill'`（代表*后向填充*）表示使用下一个有效观测值来填充空缺。

*   **`axis`：** 此参数指定沿哪个轴填充缺失值，对于 DataFrame 可以设置为`0`或`'index'`，或`1`或`'columns'`。对于 Series，此参数未使用。`axis`默认为`0`。

*   **`inplace (bool)`：** 此参数指示是修改 DataFrame 而不是创建一个新的。默认为`False`。请注意，如果设置为`True`，这将修改此对象的任何其他视图（例如 DataFrame 中列的无副本切片）。

*   **`limit`：** 如果为此参数指定了`method`，这是要前向填充或后向填充的连续 NaN（非数字）值的最大数量。换句话说，如果有一个空缺包含超过此数量的连续 NaN，则只会部分填充。如果未指定`method`，这是沿整个轴将填充 NaN 的条目最大数量。如果未设置为`None`，此参数必须大于`0`。默认为`None`。

如图 3-6 所示，你输入的代码指定了一个值来替代空白。

![单元格 K10 的公式栏包含用于替换缺失值的 Python 代码。在单元格 K10 中，Excel 值视图显示所有五行，缺失值已替换为"Data Missing"。](img/f03xx006.jpg)

**图 3-6** 函数`fillna()`可用于将缺失值替换为指定的替换值。

你也可以向下填充数据。为此，将单元格 K10 中的 Python 代码更改为以下内容：

```
df_company_filled_data=df_raw_data.fillna(method="ffill")
```

此代码指定了`method`参数而不是指定值。图 3-7 显示了输入此代码时得到的结果。

![注意图标。](img/note.jpg) 注意

在 Excel 中，你可以通过使用逗号跳过参数——例如，**=PIVOTBY(tbl[Item],tbl[Year],tbl[Rating],AVERAGE,,,-2)**。在 Python 中则不是这样。在 Python 中，如果你想跳过参数，必须命名你正在指定的参数。如果你输入逗号，将触发 Python 错误。

![单元格 K10 的公式栏包含用于向下填充缺失值的 Python 代码。在单元格 K10 中，Excel 值视图显示所有五行。之前有缺失值的单元格现在包含与上方单元格相同的值。](img/f03xx007.jpg)

**图 3-7** 函数`fillna()`也可用于通过向下填充来替换缺失值。

你还可以使用 pandas 创建额外的列来塑造数据。要了解其工作原理，让我们计算图 3-8 中所示值的移动平均值。

![在 Excel 工作表中，单元格 D18 包含标题"Values"，其下方是一列 10 个介于 14 和 99 之间的值。](img/f03xx008.jpg)

**图 3-8** 一列值

在单元格 G18 中输入以下几行 Python 代码：

```
df_values=xl("D18:D28", headers=True)
df_values["Moving Average"]=df_values.rolling(3).mean()
df_no_null_values=df_values.fillna(0)
```

其中一些代码你已经从遇到的示例中熟悉了。第一行是将 Excel 数据提取到名为`df_values`的 DataFrame 中。第二行不是创建一个新的 DataFrame；而是向`df_values`添加一个新列"Moving Average"。此行包含`rolling()`和`mean()`函数，我们将花点时间来看看。

这是`rolling()`的语法：

```
DataFrame.rolling(window, min_periods=None, center=False, win_
type=None, on=None, closed=None, step=None, method='single')
```

你可以使用这些参数来影响`rolling()`函数的执行方式：

*   **`window`：** 此参数可以设置为`integer`、`timedelta`、`str`、`offset`或`BaseIndexer`。你可以将此函数应用于移动窗口（在此示例中，窗口大小为三个值）或固定周期。此参数的解释取决于数据类型。如果是整数，则是每个窗口使用的固定观测值数量。不允许负整数。如果列类型是`datetime`，参数类型是`timedelta`、`str`或`offset`，则是每个窗口的时间周期。每个窗口是可变大小的，基于时间周期中包含的观测值。`BaseIndexer`子类是另一种参数类型，当你更熟练地使用`rolling()`函数时，可能需要研究。

*   **`min_periods`：** 此参数是窗口中具有值所需的最小观测值数量；如果观测值数量较小，结果为`np.nan`（即空）。对于由偏移量指定的窗口，`min_periods`默认为`1`。对于由整数指定的窗口，如本例所示，`min_periods`默认为窗口大小。（此示例中的最后一行代码替换了空值，允许使用 Excel 值视图显示 DataFrame。）

*   **`center` (bool)：** 如果此参数为`False`，则窗口标签设置为窗口索引的右边缘。如果为`True`，则是窗口索引的中心。默认为`False`。




## 参数说明

*   `win_type`：此字符串参数允许您创建加权移动平均。默认值为`None`，表示所有点权重相等。如果非空，字符串值必须是有效的`scipy.signal.windows()`函数。某些 SciPy 窗口类型需要在聚合函数中传递额外参数。这些额外参数必须与 SciPy 窗口类型方法签名中指定的关键字匹配。

*   `on`：对于 DataFrame，此参数是一个字符串，包含列标签或索引级别，用于计算滚动窗口，而不是 DataFrame 的索引。由于在此示例中您正在创建新列，因此未指定`on`参数。

*   `closed`：此参数是一个字符串，可以设置为`None`、`'right'`、`'left'`、`'both'`或`'either'`。`'right'`表示窗口中的第一个点不包括在计算中，`'left'`表示窗口中的最后一个点不包括在计算中。`'both'`本质上与`None`相同，表示包含所有点。`'either'`表示窗口中的第一个和最后一个点都不包括在计算中。默认值为`None`。

*   `step`：如果`window`是整数，则可以指定此参数。函数在每个步骤结果处评估`window`值，等同于切片`[::step]`。使用除`None`或`1`以外的`step`值将产生与输入形状不同的结果。

*   `method`：此参数可以设置为`'single'`（默认）或`'table'`。如果为`'single'`，则对单列执行滚动操作。如果为`'table'`，则对整个对象执行滚动操作。

## `mean()` 函数语法

```
DataFrame.mean(axis=0, skipna=True, numeric_only=False, **kwargs)
```

## 可能的参数

*   `axis`：此参数表示函数应用的轴；对于行，设置为`0`，对于列，设置为`1`。对于 Series，此参数未使用并默认为`0`。对于 DataFrame，您可以指定`axis=None`以跨两个轴应用聚合。

*   `skipna` (bool)：如果此参数设置为`True`（默认），则 NA/空值将从结果中排除（如此示例中所示）。

*   `numeric_only` (bool)：如果此参数设置为`True`，则仅包含`float`、`int`和`boolean`列。此参数不用于 Series。默认值为`False`。

*   `**kwargs`：此参数指定要传递给函数的其他关键字参数。数据类型为`dict`。

## 示例说明

根据您在此示例中对函数的了解，您可以看到您正在创建一个包含三个值的滚动窗口并计算这些值的平均值。由于窗口中前两行没有三个值，因此移动平均的返回值将为空。代码的最后一行将每个空值替换为`0`。图 3-9 显示了结果。

![单元格 G18 的公式栏包含用于创建移动平均列的 Python 代码。在单元格 G18 中，Excel 值视图显示两个溢出列：一个值列和一个移动平均列。](img/f03xx009.jpg)

**图 3-9** 使用 pandas 添加移动平均列

您可以通过更改`running()`中的`min_period`设置来计算运行平均值，而不是仅在有三个值可用时计算平均值。为此，将单元格 K18 中的 Python 代码更改为以下内容：

```
df_values=xl("D18:D28", headers=True)
df_values["Moving Average"]=df_values.rolling(3,min_periods=1).mean()
df_values
```

现在，您正在使用三个值（或可用窗口）的窗口计算运行平均值。图 3-10 显示了结果。

![单元格 G18 的公式栏包含用于创建具有灵活窗口的移动平均列的 Python 代码。在单元格 G18 中，Excel 值视图显示两个溢出列：一个值列和一个移动平均列。对于前两行，平均值是使用可用值计算的。](img/f03xx010.jpg)

**图 3-10** 使用 pandas 添加具有灵活窗口的移动平均列

了解如何通过使用参数来更改函数的工作方式将帮助您操作 AI 生成的 Python 代码以获得所需的结果。

pandas 是一个多功能的库，可以支持您的许多数据分析需求。我们涵盖的所有 pandas 内容都是可扩展的；pandas 可以处理具有数百万行的 DataFrame。

无论 DataFrame 的大小如何，另一个 pandas 函数`describe()`都可以告诉您更多信息。要了解其工作原理，请在单元格 J18 中输入以下 Python 代码：

```
df_desc_values=df_values.describe()
```

此函数创建一个新的 DataFrame，其中包含统计数据，以告诉您有关数据集分布的集中趋势、离散程度和形状的更多信息，不包括空值。提供的数据类型取决于 DataFrame 中数据的性质。您还可以指定以下参数：

*   `percentiles`：您可以使用此参数以类似列表的格式指定数字，以确定要包含的百分位数。默认值为`[.25, .5, .75]`，返回第 25、50 和 75 百分位数。

*   `include`：您可以使用此参数指定要包含的数据类型。（此参数不会影响当前示例，因为只有一种数据类型。）可能的值是`'all'`、以类似列表格式的 dtypes（即 Python 数据类型）和`None`。`None`是默认值。此参数对于 Series 被忽略。要将结果限制为数字类型，请将`include`设置为`numpy.number`数据类型。要将结果限制为对象列，请将`include`设置为`numpy.object`数据类型。您也可以使用字符串，通过使用`select_dtypes()`；例如，`df.describe(include=['O'])`，其中`'O'`表示对象，将包含字符串。要选择 pandas 分类列，请使用`'category'`。此参数允许您确定要包含在`describe()`输出中的 Python 对象。例如，分类列在统计中用于表示性别或观察时间。

*   `exclude`：您可以使用此参数指定要排除的数据类型。可能的值是以类似列表格式的 dtypes 和`None`。`None`是默认值。此参数对于 Series 被忽略。要排除数字类型，请提交数据类型`numpy.number`。要排除对象列，请提交数据类型`numpy.object`。您也可以使用字符串，通过使用`select_dtypes`（例如，`df.describe(exclude=['O'])`）。要排除 pandas 分类列，请使用`'category'`。

图 3-11 显示了使用参数的默认值时的结果。

![单元格 J18 的公式栏包含用于描述 DataFrame df_values 的 Python 代码。在单元格 J18 中，Excel 值视图显示三列。第一列描述统计计算，第二列和第三列分别显示该计算在值列和移动平均列的结果。](img/f03xx011.jpg)

**图 3-11** 使用 pandas 描述 DataFrame

您可以通过输入参数来更改返回的数据。要了解其工作原理，请将单元格 J18 中的 Python 代码更改为以下内容：

```
df_desc_values=df_values.describe(percentiles=[.10,.25,.40,.60,.80])
```

在这里，您正在指定要包含的百分位数。图 3-12 显示了结果。




![单元格 J18 的公式栏中包含描述 DataFrame df_values 的 Python 代码。percentiles 参数是一个类似列表的对象，包含百分位数 .10、.25、.40、.60 和 .80。在单元格 J18 中，Excel 值视图显示三列。第一列描述统计计算，第二列和第三列分别显示该计算在“值”和“移动平均”列上的结果。包含的百分位数为 10%、25%、40%、50%、60% 和 80%。](img/f03xx012.jpg)

**图 3-12** 使用 pandas 描述 DataFrame 时指定 `percentiles` 参数

请注意，即使代码中未将 50% 指定为 `percentiles` 的值，结果中也包含了它。

### NumPy

现在让我们看看 pandas 构建于其上的库：NumPy。NumPy 代表 Numerical Python，它允许你处理数组，这是数学中的一个重要工具。它还包括在线性代数和矩阵中工作的函数。与 pandas 类似，scikit-learn（又名 sklearn）和 SciPy（我们将在本章后面介绍）都是基于 NumPy 构建的。

我们之前使用过 NumPy 库，当时我们查看了创建和操作数组的 Python 语法示例，并使用了 `np.array()` 函数来创建数组（其中 `np` 是 NumPy 的别名）。`np.array()` 函数具有以下语法：

```
numpy.array(object, dtype=None, *, copy=True, order='K', subok=False, ndmin=0, like=None)
```

此函数接受以下参数：

*   **`object`：** 此参数定义为一个类似数组的对象。它可以是一个数组、任何暴露数组接口的对象、其 `array` 方法返回数组的对象，或任何（嵌套的）序列。如果 `object` 设置为标量，则返回一个包含 `object` 的 0 维数组。

*   **`dtype`：** 此参数是数组的所需数据类型。如果你未为 `dtype` 指定值，NumPy 将尝试为此参数使用默认值（在必要时应用提升规则）。

*   **`copy` (bool)：** 此参数默认为 `True`，这意味着数组数据会被复制。如果设置为 `None`，则仅在数组返回副本时才会进行复制。如果此参数设置为 `False`，如果无法避免复制，Python 将引发 `ValueError`。

*   **`order`：** 此参数的可能值为 `'K'`、`'A'`、`'C'` 和 `'F'`。此参数指定数组的内存布局。其影响取决于 `copy` 是设置为 `True` 还是 `False`。默认值为 `'K'`，不影响顺序。

*   **`subok` (bool)：** 此参数的默认值为 `False`，这意味着返回的数组将是一个基类数组。如果为 `True`，则子类将被传递。

*   **`ndmin`：** 此参数默认为 `0`。也可以设置为整数以指定返回数组的最小维度数。

*   **`like`：** 此类似数组的参数默认为 `None`。它允许创建非 NumPy 数组的数组。但是，在本书的示例中，我们将只创建 NumPy 数组。

![注意图标。](img/note.jpg) 注意

要了解有关这些参数的更多信息，请查看 *[www.numpy.org](http://www.numpy.org)* 文档。

#### 使用 NumPy 重塑 ndarrays

在第 2 章中，你通过传入数值创建了 ndarrays。让我们使用 NumPy 重新创建该章中的一个示例。打开 **NumPy Arrays** 工作表。在单元格 D10 中，输入以下 Python 代码以创建一个列格式的简单 ndarray：

```
num_array1 = np.array([1,2,3,4,5])
```

生成的 ndarray 是一个列向量。

接下来，创建另一个数字 ndarray，它是一行，从单元格 D17 溢出：

```
num_array2 = np.array([[1,2,3,4,5]])
```

图 3-13 显示了生成的行向量，以及单元格 D10 中的列向量。

![单元格 D17 的公式栏包含 num_array2 的 Python 代码。第 17 行包含从单元格 D17 溢出的行中的 ndarray 值 1、2、3、4 和 5，D 列包含从单元格 D10 溢出的列中的 ndarray 值 1、2、3、4 和 5。](img/f03xx013.jpg)

**图 3-13** 行格式的数字 ndarray 和已创建的列 ndarray

现在让我们使用另一个 NumPy 函数 `np.dot()` 来乘以向量。向量必须按正确的顺序相乘。让我们先尝试错误的顺序，看看产生的错误消息。在单元格 J17 中输入以下 Python 代码：

```
array_dot_result = np.dot(num_array1,num_array2)
```

你可能还记得，单列数组的默认形状是一维的，这导致了问题。如图 3-14 所示，由于数组形状不同，你会得到以下错误：

```
ValueError: shapes (5.) and (1,5) not aligned: 5 (dim 0) !- 1(dim 0)
```

![Python 编辑器显示在单元格 J17 中计算 array_dot_result 的 Python 代码。发生了一个 Python 错误：“ValueError: shapes (5.) and (1,5) not aligned: 5 (dim 0) !- 1(dim 0).”](img/f03xx14.jpg)

**图 3-14** 数组必须对齐才能相乘。

如第 2 章所述，如果你需要按此顺序乘以数组，则必须重塑它们。你可以使用进一步的 NumPy 功能进行重塑。让我们看看如何做到这一点。

你可以首先使用 `np.array()` 中的 `shape` 参数来操作数组 `num_array1`。在单元格 J10 中输入以下 Python 代码：

```
num_array1.shape = (5,1)
num_array1
```

一旦你提交此代码，你就会看到单元格 J17 中的 `#PYTHON!` 错误已修复。图 3-15 显示了使用 Excel 值视图的所有 ndarrays。

![注意图标。](img/note.jpg) 注意

此示例中包含第二行以显示 `num_array1`；如果没有它，你将在单元格 J10 中看到 Python 对象 `None`，因为没有输出。

![单元格 J10 的公式栏包含修改 num_array1 形状的 Python 代码。单元格 J17 包含 num_array1 和 num_array2 的乘积。](img/f03xx15.jpg)

**图 3-15** 使用 `shape()` 函数解决乘法问题

如果你回顾 `np.array()` 的参数，你可能会认为将单元格 D10 中的 Python 代码更改为以下代码将消除在单元格 J10 中使用 `shape()` 函数的需要：

```
num_array1 = np.array([1,2,3,4,5],ndmin=2)
```

然而，如图 3-16 所示（我们已从单元格 J10 中删除了代码，以便你可以看到结果），这会创建一个水平数组。

![单元格 D10 的公式栏包含修改 num_array1 形状的 Python 代码。一个水平数组现在从单元格 D10 溢出。](img/f03xx16.jpg)

**图 3-16** 使用 `ndmin` 参数会改变 ndarray 的方向。

函数算法已确定此数组最好表示为水平数组。但有几种方法可以改变对齐方式。第一种是使用另一个 NumPy 函数 `transpose()`。要查看其工作原理，请在单元格 D10 中添加另一行代码：

```
num_array1 = np.array([1,2,3,4,5],ndmin=2)
num_array1 = num_array1.transpose()
```

这会转置数组，然后乘法就可以工作了，如图 3-17 所示。

![单元格 D10 的公式栏包含修改 num_array1 形状的 Python 代码。第二行转置数组。一个垂直数组现在从单元格 D10 溢出，并且 ndarrays 的乘积已计算并从单元格 J17 溢出。](img/f03xx17.jpg)

**图 3-17** 你可以使用 `transpose()` 函数转置 ndarray 的轴。

重塑数组的另一种方法是使用 `reshape()` 函数。要查看其实际操作，请将单元格 D10 中的代码更改为以下 Python 代码：

```
num_array1 = np.array([1,2,3,4,5],ndmin=2)
num_array1 = np.reshape(num_array1,(5,1))
```



本书中的许多示例都依赖于 NumPy。正如你将看到的，当 NumPy 库与其他库的函数结合使用时，它确实能大放异彩。

既然我们已经了解了一些清理和操作 Excel 数据的方法，现在让我们来看看 Python in Excel 中预加载的库，这些库使你能够快速轻松地创建可视化图表，首先从 Matplotlib 开始，它包含预加载的模块 `matplotlib.pyplot`。

## Matplotlib

顾名思义，Matplotlib 是一个绘图库。它为其他库（如 SciPy）提供了绘图基础，并在数学和科学界被广泛使用。可视化是讲述数据故事的重要工具，Matplotlib 在进行数据分析时也非常有用。它允许你创建折线图、散点图、条形图、饼图和等高线图，以及直方图。

![Note icon.](img/note.jpg) 注意

在撰写本文时，动画在 Python in Excel 中无法正常工作。虽然你可以使用来自 `matplotlib.animation` 库模块的 Python 代码来制作动画可视化，但动画不会在 Excel 中显示。

要尝试使用 Matplotlib 的示例，你将使用你一直在使用的同一个工作簿中的新工作表，即 SP Python in Excel Example Starter File Chapter 3.xlsm。打开名为 **Matplotlib** 的工作表，其中包含一个数据区域，如 Figure 3-18 所示。

![在 Matplotlib Excel 工作表上，有一个包含标题 Company、Sales Invoiced 和 Sales Paid 的数据区域。](img/f03xx18.jpg)

**FIGURE 3-18** Matplotlib 工作表上的示例数据

### 条形图示例

让我们从一个简单的条形图开始，因为这种图表类型既熟悉又易于理解。Matplotlib 的优势之一是它使你能够轻松地自定义图表。你可能还记得，当 Matplotlib 预加载到 Python in Excel 时，实际上引用并导入的是使用别名 `plt` 的 `matplotlib.pyplot` 模块。`matplotlib.pyplot` 模块是绘图接口，因此也是这些 Matplotlib 示例中唯一需要的 Matplotlib 库部分。由于这是我们首次生成 Python 图像的示例，我们还将探索在显示和识别图像属性时可用的 Python in Excel 功能。

我们将用于第一个示例的函数是 `plt.bar()`，其语法如下：

```
matplotlib.pyplot.bar(x, height, width=0.8, bottom=None, *, align='center', data=None)
```

![Note icon.](img/note.jpg) 注意

此函数可用的语法非常广泛，我们选择不展示一些高级选项。当你对 Python 绘图更有经验，或者 AI 以你不熟悉的方式使用某个参数时，你可以访问 *[www.matplotlib.org](http://www.matplotlib.org)* 网站获取更多信息。

以下是此语法中的参数：

*   `x`：此参数可以是浮点数或类数组对象，用于提供条形图的 x 坐标。

*   `height`：此参数可以是浮点数或类数组对象，用于提供条形图的高度。

*   `width`：此参数可以是浮点数或类数组对象，用于提供条形图的宽度。默认设置为 `0.8`，单位为英寸，因为这是 Matplotlib 开发时的印刷行业标准。

*   `bottom`：此参数可以是浮点数或类数组对象，用于提供条形图底部的 y 坐标。默认值为 `0`。

*   `align`：此参数确定条形图相对于 x 坐标的对齐方式。可能的值为 `'center'` 和 `'edge'`，默认值为 `'center'`。根据值的不同，条形图的底部要么居中于 x 位置，要么每个条形图的左边缘与 x 位置对齐。要右对齐，你必须输入负的宽度值。

以下是你可用于自定义图表的其他一些参数：

*   `color`：此参数可以设置为单个颜色或条形图填充面的颜色列表。同时指定 `color` 和 `facecolor` 没有意义，因为 `facecolor` 会覆盖 `color`。

*   `facecolor`：此参数可以设置为单个颜色或条形图填充面的颜色列表。

*   `edgecolor`：此参数可以设置为单个颜色或条形图边缘的颜色列表。

*   `linewidth`：此参数可以是浮点数或类数组对象，用于确定条形图边缘的宽度。如果参数设置为 `0`，则不绘制边缘。

*   `tick_label`：此参数是一个字符串，如果需要，可用于刻度标签。

*   `label`：通常，此参数是一个指定单个标签的字符串。但是，如果要为每个条形图添加标签，它也可以是一个列表。

在此示例中，让我们从默认值开始，然后添加一些参数来优化图表。在单元格 `J10` 中输入以下 Python 代码：

```
df_range=xl("C10:E13", headers=True)
plt.bar(df_range['Company'],df_range['Sales Paid'])
```

这将创建一个称为图像的 Python 对象。Figure 3-19 显示了单元格 `J10` 中 Python 对象的数据类型卡。

![单元格 J10 的公式栏包含创建条形图的代码。单元格 J10 中有一个 Python 图像对象，数据类型卡显示了条形图及其大小，为 561 x 414。](img/f03xx19.jpg)

**FIGURE 3-19** 查看 Python 图像的数据类型卡

如果你将单元格 `J10` 的视图更改为 Excel 值，你会看到条形图——但它只在一个单元格中（参见 Figure 3-20）。

![单元格 J10 的公式栏包含创建条形图的代码。单元格 J10 以 Excel 值视图显示，单元格 J10 中出现了一个微小的条形图。](img/f03xx20.jpg)

**FIGURE 3-20** 如果你将 Python 图像视为 Excel 值，Python in Excel 会在单个单元格中创建图表。

一种解决方案是合并单元格以放大图像。但是，还有另一种方式可以查看条形图，并且可以通过几种不同的路径访问。一种方法是保持在 Excel 值视图中，然后右键单击图像。将出现如 Figure 3-21 所示的上下文菜单。

![单元格 J10 的上下文菜单提供了“在单元格上方显示图表”选项。](img/f03xx21.jpg)

**FIGURE 3-21** 在 Excel 值视图中右键单击图像会显示“在单元格上方显示图表”选项。

选择 **在单元格上方显示图表** 选项，将创建一个浮动图像对象，你可以选择它、将其拖动到工作表中的新位置，并通过拖动节点来调整其大小（参见 Figure 3-22）。

![公式栏显示单元格引用 J10，并且条形图的图片被选中。](img/f03xx22.jpg)

**FIGURE 3-22** “在单元格上方显示图表”选项提供了一个可以拖动和调整大小的条形图图片。

访问此浮动图像的另一种方法是保持在 Excel 值视图中，右键单击图像，然后从上下文菜单中选择 **单元格中的图片** 选项。然后从这个展开的菜单中选择 **创建引用**（参见 Figure 3-23）。

![单元格 J10 的上下文菜单在“单元格中的图片”下拉菜单中提供了“显示预览”选项。](img/f03xx23.jpg)

**FIGURE 3-23** 在 Excel 值视图中右键单击图像并选择 **单元格中的图片** > **创建引用** 是访问浮动图像的另一种方式。

你也可以使用“显示预览”选项来查看图表的样子，而不是在工作簿中插入浮动图像（参见 Figure 3-24）。你可以通过单击并拖动右下角来放大此图像预览。

![一个弹出窗口显示了条形图的图像。](img/f03xx24.jpg)

**FIGURE 3-24** “显示预览”允许你在不将条形图导入工作表的情况下查看其外观。



在工作簿中插入浮动图像最简单的方法，或许是点击包含以 Excel 值形式显示的 Python 图像的单元格旁边的图标（参见图 3-25）。

![一个图片和链接链的图标出现在包含柱状图的单个单元格旁边。"创建引用"图标的描述为："在单元格上方创建一个链接到此图片的新副本。"](img/f03xx25.jpg)

**图 3-25** "创建引用"图标出现在包含 Python 图像的单元格附近。

现在你已经知道如何在工作簿中查看图表，可以向 `bar()` 函数添加一些参数来自定义柱状图。将单元格 J10 中的 Python 代码更改为以下内容：

```
df_range=xl("C10:E13", headers=True)
plt.bar(df_range['Company'],df_range['Sales Paid'],color="red",tick_label =["1","2","3"])
```

此代码会更改柱状图，使其拥有红色柱条，并在底部显示新的标签（参见图 3-26）。

![注意图标。](img/note.jpg) 注意

如果你正在阅读本书的印刷版，将无法在图中看到颜色，但如果你在电脑上跟随示例操作，将会看到此处提到的颜色。作为额外收获，完成所有示例将帮助你更快地掌握这些内容。

![单元格 J10 的编辑栏包含 Python 代码，现已添加参数。结果显示在单元格 J10 和浮动图像中。柱条为红色，数字 1、2 和 3 作为刻度标签出现在三个柱条下方。](img/f03xx26.jpg)

**图 3-26** 你可以添加参数来更改柱状图的格式。

你还可以添加其他标签。因为添加标签对于许多类型的图表（而不仅仅是柱状图）都很常见，所以该功能与 `bar()` 函数是分开的。要查看实际效果，请在单元格 J10 的 Python 代码中添加更多行：

```
df_range=xl("C10:E13", headers=True)
plt.bar(df_range['Company'],df_range['Sales Paid'],color="red",tick_label =["1","2","3"])
plt.xlabel('Company')
plt.ylabel('Sales Paid')
plt.title('My Python Bar Plot ')
```

通过添加这些行，你指定了 x 轴和 y 轴的标签，并为图表添加了标题。图 3-27 展示了结果。

![单元格 J10 的编辑栏包含 Python 代码，现在添加了使用其他 Matplotlib 函数的更多行。结果显示在单元格 J10 和浮动图像中。标题 "My Python Bar Plot" 出现在图表上方，"Sales Paid" 在 y 轴上居中并平行于轴显示。x 轴标题 "Company" 出现在底部，位于刻度标签下方。](img/f03xx27.jpg)

**图 3-27** 你可以使用其他 Matplotlib 函数为多种图表类型创建标签和标题。

##### 箱线图示例

现在，让我们看一个创建箱线图的示例。在单元格 J23 中输入以下 Python 代码：

```
plt.boxplot(xl("D10:E50", headers=True))
```

你可以通过点击 Excel 值视图中单元格旁边的图标来显示此图表的浮动图像（参见图 3-28）。

![单元格 J23 的编辑栏包含创建箱线图的 Python 代码。结果显示在单元格 J23 和浮动图像中。](img/f03xx28.jpg)

**图 3-28** 你也可以使用 Matplotlib 创建箱线图。

我们不会回顾每种图表的所有参数，但让我们看看此示例中的一些参数。将单元格 J23 中的 Python 代码更改为以下内容：

```
plt.boxplot(xl("D10:E50", headers=True),vert=False,patch_artist=True)
```

这会更改图表的方向并添加更多颜色，如图 3-29 所示。

![单元格 J23 的编辑栏包含创建箱线图的 Python 代码，并指定了参数。结果显示在单元格 J23 和浮动图像中。图表现在是水平的，柱条为蓝色。](img/f03xx29.jpg)

**图 3-29** 你可以使用参数来更改箱线图的呈现方式。

##### 小提琴图示例

你可能会想，既然可以在 Excel 中创建柱状图和箱线图，为什么还需要在 Excel 中使用 Python？为了了解 Excel 中的 Python 如何超越 Excel 本身的功能，让我们创建一个小提琴图。小提琴图基于箱线图，但能显示数据中的峰值，可用于可视化数值数据的分布。

在单元格 J36 中输入以下 Python 代码：

```
plt.violinplot(xl("D10:E50", headers=True),vert=False)
```

你在操作箱线图时使用的 `vert` 参数也可以在这里使用。图 3-30 展示了单元格和浮动图像中的结果。

![单元格 J36 的编辑栏包含创建小提琴图的 Python 代码。结果显示在单元格 J23 和浮动图像中。](img/f03xx30.jpg)

**图 3-30** 你可以使用 Matplotlib 轻松创建小提琴图。

创建小提琴图时，没有参数可以使用不同的颜色，但你可以在图表创建后更改颜色。要了解其工作原理，请将单元格 J36 中的 Python 代码更改为以下内容：

```
violin_plot=plt.violinplot(xl("D10:E50", headers=True),vert=False)
for pc in violin_plot['bodies']:
    pc.set_facecolor('red')
    pc.set_edgecolor('black')
```

图 3-31 展示了结果。

![单元格 J36 的编辑栏包含创建小提琴图并更改其颜色的 Python 代码。结果显示在单元格 J23 和浮动图像中，现在显示为红色的小提琴图。](img/f03xx31.jpg)

**图 3-31** 更改小提琴图的颜色

![注意图标。](img/note.jpg) 注意

有关自定义小提琴图的更多信息，请参阅 *[www.matplotlib.org](http://www.matplotlib.org)* 上的文档和示例。

你已经学习了在 Excel 中使用 Python 创建图表和操作图表的基础知识。如前所述，Matplotlib 包含其他更专业的绘图库所使用的函数。特别是，seaborn 库基于 `matplotlib.pyplot` 模块构建，使你能够访问更复杂和多样化的可视化效果。

#### seaborn

seaborn 基于 Matplotlib，使你能够创建统计数据的可视化。它与 pandas 数据结构集成良好，使其非常适合 Excel 中的 Python，这也是它在 Excel 中的 Python 里预加载的原因。

要尝试使用 seaborn 的示例，你将使用你一直在使用的同一个工作簿中的新工作表，即 SP Python in Excel Example Starter File Chapter 3.xlsm。请使用 **Seaborn** 工作表进行这些示例。

![注意图标。](img/note.jpg) 注意

由于 Seaborn 工作表在工作簿中位于 Matplotlib 工作表之后，因此在使用 seaborn 时，你可以使用在 Matplotlib 工作表上定义的 DataFrame。

我们用柱状图介绍了 Matplotlib，所以也让我们从柱状图开始了解 seaborn。在单元格 C10 中输入以下 Python 代码：

```
sns.barplot(df_range,x="Company", y="Sales Invoiced")
```

在 Excel 值视图中，点击 **创建引用** 图标以创建浮动图像（参见图 3-32）。

![C10 的编辑栏包含使用 seaborn 创建柱状图的 Python 代码，并显示了柱状图的浮动图像。三个柱条为蓝色，每个柱条都显示公司名称。所选列的名称 "Company" 和 "Sales Invoiced" 分别出现在 x 轴和 y 轴旁边。](img/f03xx32.jpg)

**图 3-32** 使用 Python seaborn 库创建柱状图



你刚刚创建的 seaborn 条形图与上一节创建的 Matplotlib 条形图的主要区别在于，x 轴和 y 轴现在有了标签。语法也不同，因为使用 seaborn 时，你必须指定 x 轴和 y 轴，而不仅仅是输入列名。

以下是 `sns.barplot()` 的完整语法：

```
seaborn.barplot(data=None, *, x=None, y=None, hue=None, order=None, hue_order=None,
estimator='mean', errorbar=('ci', 95), n_boot=1000, seed=None, units=None, weights=None,
orient=None, color=None, palette=None, saturation=0.75, fill=True, hue_norm=None, width=0.8,
dodge='auto', gap=0, log_scale=None, native_scale=False, formatter=None, legend='auto',
capsize=0, err_kws=None, ci=<deprecated>, errcolor=<deprecated>, errwidth=<deprecated>,
ax=None, **kwargs)
```

不要被参数的数量吓到。你通常不需要使用所有参数，但它们的存在为你在想要自定义绘图时提供了许多选项。让我们看看你最可能使用的一些参数：

*   **`data`：** 此参数指定数据源，可以是 DataFrame、series、dict、array 或 array 列表。如果你没有指定 `x` 和 `y`（见下一个参数），数据将被解释为宽格式——类似于 Excel 数据透视表——这适用于简单的数据集。例如，对于时间序列数据，每个月会有一列，每年会有一行，每个值将出现在网格中的相应位置。否则，数据应为长格式，如本例所示。在长格式中，时间序列数据将按年、月和值列排列。如果你选择在此示例中不指定 `x` 和 `y`，则会有两个条形图用于数值数据，并有线条显示分布。

*   **`x`、`y` 和 `hue`：** 这些参数是绘制长格式数据的输入，来自数据。在此示例中，`x` 是 Company，`y` 是 Sales Invoiced。`hue` 表示应如何应用颜色。如果你在示例中添加 `hue="Company"`，条形图将呈现不同的颜色。

*   **`order` 和 `hue_order`：** 这些参数是字符串列表，用于确定绘制分类级别的顺序；如果未设置这些参数，则从数据对象中推断级别。

*   **`estimator`：** 此参数可以是字符串或可调用函数，该函数将向量映射到标量。它是一个用于在每个分类箱内进行估计的统计函数。

*   **`errorbar`：** `barplot()` 默认在图表上放置误差条。`errorbar` 参数用于创建误差条，可以设置为字符串或（`string`，`number`）元组，也可以设置为 `callable`（包括函数）或 `None`。它代表 `errorbar` 方法。作为字符串，它可以是 `'ci'`、`'pi'`、`'se'` 或 `'sd'`。这些值分别代表统计方法的置信区间、百分位区间、标准误差和标准差。如果 `errorbar` 设置为元组，它包含一个方法名称和一个 `level` 参数。如果设置为函数，它将向量映射到（`min`，`max`）区间。如果设置为 `None`，则隐藏误差条。

*   **`n_boot`：** 此参数指定用于计算置信区间的自助法样本数量。自助法对于非典型数据或小数据集很有用。

*   **`seed`：** 此参数是一个整数，可以由 `numpy.random.Generator` 或 `numpy.random.RandomState` 创建。它是用于可重现自助法的种子或随机数生成器。

*   **`units`：** 此参数由 `errorbar()` 函数使用，用于标识采样单元。

*   **`weights`：** 此参数计算加权统计量。其使用可能会限制其他统计选项。

*   **`orient`：** 此参数指定绘图的方向（垂直或水平）。值可以是 `'v' | 'h'` 或 `'x' | 'y'`。这些值通常根据输入变量的类型推断，但你可以有意设置此参数以解决当 `x` 和 `y` 均为数值或绘制宽格式数据时的歧义。

*   **`color`：** 此参数可以设置为任何 Matplotlib 颜色，用于指定绘图中元素的单一颜色。

*   **`palette`：** 此参数可以是调色板名称、列表或字典。它表示用于 `hue` 变量不同级别的颜色。它应该是可以被 `color_palette()` 解释的内容，或者是将 `hue` 级别映射到 Matplotlib 颜色的字典。

*   **`saturation`：** 此浮点数表示用于填充颜色的原始饱和度比例。大色块通常使用去饱和的颜色看起来更好，但如果你希望颜色与输入值完全匹配，应将此参数设置为 `1`。

*   **`fill`：** 此参数是布尔值。如果设置为 `True`，将使用实心色块。如果设置为 `False`，线条艺术将没有填充。

*   **`hue_norm`：** 此参数可以是元组或 `matplotlib.colors.Normalize` 对象。该设置表示当 `hue` 变量为数值时，应用于该变量的颜色图的数据单位归一化。如果 `hue` 是分类变量，则此参数无效。

*   **`width`：** 此参数是一个浮点数，表示在方向轴（条形图底部的轴）上分配给每个元素的宽度。当 `native_scale=True` 时，宽度相对于原始刻度中两个值之间的最小距离。

*   **`dodge`：** 此参数可以设置为 `'auto'` 或布尔值。当使用色调映射时，`dodge` 表示是否应沿方向轴（条形图底部的轴）缩小并移动元素以消除重叠。

*   **`gap`：** 此参数是一个浮点数，表示在方向轴（条形图底部的轴）上将发生的收缩量，以在错开的元素之间添加间隙。

*   **`log_scale`：** 此参数可以是布尔值、数字或一对布尔值或数字。如果你处理的数据集值范围很大，你可能会发现较小的值在标准线性刻度上难以区分。你可以使用此参数对轴应用对数刻度。当此参数设置为 `None` 或 `False` 时，seaborn 将沿用现有的轴刻度。

*   **`native_scale`：** 默认情况下，`barplot()` 函数假定其中一个轴是分类轴。在此示例中，每个公司有一个条形图。如果你对分类分组使用数值或日期时间数据，但需要保留底层数据属性，可以使用 `native_scale`。此参数是布尔值。当设置为 `True` 时，分类轴上的数值或日期时间值将保持其原始刻度，而不是转换为轴上的固定索引。例如，如果值为 2.4，轴上的索引为 2，当 `native_scale` 为 `True` 时，数据不会被更改为将值转换为 2。

*   **`formatter`：** 此参数是一个可调用函数，用于将分类数据转换为字符串。它影响分组和刻度标签。

*   **`legend`：** 此参数表示如何绘制图例，可以设置为 `'auto'`、`'brief'`、`'full'` 或 `False`。如果设置为 `'brief'`，数值型 `hue` 和 `size` 变量将用均匀间隔的值的样本表示。如果设置为 `'full'`，每个组都将在图例中获得一个条目。如果设置为 `'auto'`，你必须根据级别数量在简要或完整表示之间进行选择。如果设置为 `False`，则不添加图例数据，也不绘制图例。

*   **`capsize`：** 此参数是一个浮点数，表示误差条上帽线的宽度（即垂直于误差条末端的线），相对于条形间距。

![Note icon.](img/note.jpg) 注意



关于这些参数的更多信息，请参阅 `barplot()` 函数的网页：[`seaborn.pydata.org/generated/seaborn.barplot.xhtml`](https://seaborn.pydata.org/generated/seaborn.barplot.xhtml)。

要尝试其中一些参数，请将单元格 C10 中的 Python 代码更改为以下内容：

```python
sns.barplot(df_range,x="Company", y="Sales Invoiced", hue="Company",legend="full",fill=False)
```

这会更改绘图，为公司使用不同的颜色并显示完整的图例。将 `fill` 设置为 `False` 会导致仅显示条形的轮廓（参见 图 3-33）。

![C10 的公式栏包含使用 seaborn 创建条形图的 Python 代码，其中设置了一些参数。显示了条形图的浮动图像。三个条形未填充，其轮廓为不同颜色。出现了一个图例，解释哪种颜色对应哪家公司。](img/f03xx33.jpg)

**图 3-33** 调整 seaborn 条形图中的参数可以产生视觉影响。

你还可以使用一些 Matplotlib 函数为绘图添加细节，例如标题。为此，请在单元格 C10 的 Python 代码中添加第二行：

```python
sns.barplot(df_range,x="Company", y="Sales Invoiced", hue="Company",legend="full",fill=False)
plt.title("Seaborn and Matplotlib Together")
```

你可能还记得在 Matplotlib 示例中使用过 `plt.title()` 函数。你也可以使用它为使用其他库创建的绘图添加标题，如 图 3-34 所示。

![单元格 C10 的公式栏包含使用 seaborn 创建条形图并使用 Matplotlib 设置标题的 Python 代码。显示了条形图的浮动图像。条形图的标题现在是 Seaborn and Matplotlib Together。](img/f03xx34.jpg)

**图 3-34** 你可以使用 Matplotlib 函数来操作在 seaborn 中创建的图表。

你可以使用 seaborn 创建更多类型的绘图，涵盖多种类别，包括以下几种：

*   关系图，例如散点图
*   分布图，例如直方图
*   分类图，例如你刚刚创建的条形图
*   回归图，例如线性回归图
*   多图网格，例如用于小倍数图

我们将在本书的示例中遇到更多图表时进行探索。

### statsmodels

`statsmodels` 库已预加载到 Excel 中的 Python 中，使你能够访问统计计算和模型。它补充了 SciPy，后者是 Microsoft 推荐的用于 Excel 中 Python 的库之一。你将在下一节中了解 Microsoft 推荐的库，但首先，让我们看看 `statsmodels` 能做什么。

`statsmodels` 库包含以下功能：

*   它为回归分析提供了广泛的支持，包括普通最小二乘法（OLS）、加权最小二乘法（WLS）和广义最小二乘法（GLS）。
*   它提供自回归（AR）模型、移动平均（MA）模型、自回归积分移动平均（ARIMA）模型以及其他允许你研究时间数据的模型。
*   其假设检验工具包括 t 检验、卡方检验和拟合优度检验。
*   它适应数据的非正态分布。
*   它允许你使用误差估计技术。
*   它使你可以访问回归模型的残差图和影响诊断。

你不太可能单独使用 `statsmodels`。你可能还需要执行另一个导入以获取 API 模块，该模块提供了用于创建各种统计模型的类和函数。导入 API 模块的命令是 `import statsmodels.api`。

让我们看一个涉及生成数据并执行 OLS 回归的示例。（此示例基于 `statsmodels` 文档页面中提供的示例，网址为 [`www.statsmodels.org/stable/index.xhtml`](https://www.statsmodels.org/stable/index.xhtml)。）

要尝试使用 `statsmodels` 的示例，你将使用你一直在使用的同一工作簿中的新工作表，即 SP Python in Excel Example Starter File 第 3 章.xlsm。本示例使用 **Statsmodels** 工作表。在 Statsmodels 工作表的单元格 C10 中输入以下 Python 代码：

```python
import statsmodels.api as sm
ncount = 100
X = np.random.random((ncount, 2))
X = sm.tools.tools.add_constant(X)
beta = [1, .1, .5]
e = np.random.random(ncount)
y = np.dot(X, beta) + e
result=sm.OLS(y, X).fit()
```

图 3-35 显示了结果。该代码创建了一个新的 Python 对象，无法显示为 Excel 值。

![单元格 C10 的公式栏包含创建 OLS 回归的 Python 代码。单元格 C10 显示为类型为 RegressionResultsWrapper 的 Python 对象。显示了数据类型卡。该类是 statsmodels.regression.linear.model.RegressionResultsWrapper。](img/f03xx35.jpg)

**图 3-35** OLS 回归的结果存储在类型为 `RegressionResultsWrapper` 的 Python 对象中。

要显示结果，必须将结果连接成一个 ndarray，因此在单元格 C10 中添加另一行 Python 代码：

```python
import statsmodels.api as sm
ncount = 100
X = np.random.random((ncount, 2))
X = sm.tools.tools.add_constant(X)
beta = [1, .1, .5]
e = np.random.random(ncount)
y = np.dot(X, beta) + e
result=sm.OLS(y, X).fit()
df_result = np.concatenate((result.params, result.tvalues))
```

现在你应该有一个 ndarray，可以显示其 Excel 值（参见 图 3-36）。

![单元格 C10 的公式栏包含创建 OLS 回归的 Python 代码。显示了 Python 代码的最后两行。一个从单元格 C10 溢出的数组包含 OLS 回归的计算值。](img/f03xx36.jpg)

**图 3-36** OLS 回归的结果可以提取到 ndarray 中。

![注意图标。](img/note.jpg) 注意

如果你不熟悉 OLS 回归，你可能无法理解这里显示的统计计算。别担心：本示例的重点是演示这些库如何协同工作以生成你可以导出到 Excel 的结果。

### Microsoft 推荐的 Python 库

本节总结了 Microsoft 在撰写本文时推荐用于 Excel 中 Python 的所有库（参见 表 3-1）。随着 Excel 社区采用 Excel 中的 Python，此列表将会增长。

![注意图标。](img/note.jpg) 注意

大多数库可以使用标准的 Python `import` 语句导入，其语法如下：

```python
import library_full_name as library_alias
```

但是也有例外。例如，要导入 beautifulsoup4 库，你需要输入以下 Python 代码：

```python
from bs4 import beautifulsoup
```

如果标准 `import` 语句无法导入库，请查看该库的文档以找到推荐的 `import` 语句。

| 库 | 描述 | 功能 |
| --- | --- | --- |
| Astropy | Astropy 包提供了使用 Python 进行天文学和天体物理学的常用工具和功能。Astropy 允许你分析和可视化天文数据。要使用 Astropy，你需要一些天文学知识。 | *   灵活的坐标系<br>*   时间处理<br>*   数据操作<br>*   对物理单位和量的支持<br>*   光谱分析<br>*   可视化以及与 Matplotlib 集成以生成高质量绘图，包括天空图和光谱图<br>*   天体测量计算 |
| beautifulSoup4 | 并非所有网站都提供下载有用信息的链接。此库有助于网页抓取。你可以使用它来删除 HTML 标记并高效地保存来自网络的数据。 | *   高效解析并支持 HTML 和 XML<br>*   灵活搜索并使用属性、CSS 选择器、标签和正则表达式 |




# 轻松遍历解析树（父节点、兄弟节点、后代节点）

*   内容操作，例如修改各种元素

*   编码支持

 |

| Faker | 此库对于测试代码非常有用，因为它可以生成大量逼真的假数据，例如姓名、地址、电话号码和日期。如果每次更新 Python 单元格时 Faker 都重新生成数据，可能会浪费处理时间。你可以通过指定 `Faker.seed` 来避免这种情况。 |  

*   可定制以满足特定数据需求

*   多样化的数据类型

*   可复现性，因此如果你使用相同的随机生成器种子，你将获得相同的结果

*   支持多种区域设置、语言和地区

*   隐私保护，因为真实数据被替换为用于测试和开发的假数据

 |

| imbalanced-learn | 此库使用 scikit-learn，并且与 scikit-learn 类似，它用于机器学习。其目的是确保高度偏向某些类别的数据集得到重新平衡，以实现更均匀的采样。例如，它可用于欺诈检测数据集，其中可疑交易可能只占总数据的一小部分。 |  

*   重采样技术

*   类别平衡算法

*   与 scikit-learn 管道集成，允许你将重采样纳入机器学习工作流

 |

| IPython | IPython（“交互式 Python”的缩写）是一个用于交互式运行 Python 的系统。虽然它未被列为 Python in Excel 的预加载库之一，但它已经是 Python in Excel 工作方式不可或缺的一部分。 |  

*   无需使用 Python `print()` 函数即可在单元格中显示 Python 代码结果的能力

*   无需 `plt.show()` 函数即可查看图表的能力

 |

| Matplotlib | `matplotlib.pyplot`，正如你已经看到的，已预加载到 Python in Excel 中，是主要的绘图工具。许多其他包都基于 Matplotlib，例如 seaborn。请记住，Python in Excel 目前不支持动画。 |  

*   高质量绘图

*   大多数元素的可定制性

*   与其他 Python 库（如 NumPy 和 pandas）的集成

 |

| mlxtend | mlxtend 的名称来自“机器学习扩展”，此库旨在为数据科学提供有用的工具。 |  

*   数据预处理

*   可视化（使用 Matplotlib）

*   模型评估

*   集成方法

*   特征选择算法

*   关联规则挖掘（用于识别大型数据集中的模式）

 |

| NetworkX | NetworkX 允许你创建和操作复杂网络。它支持各种图和图表，包括无向图、有向图和多重图。在此上下文中，图表示多个节点/顶点和连接/边。 |  

*   图创建，使用自动或手动方法

*   图操作

*   用于最短路径计算、中心性度量、连通性测试和社区检测的算法

*   与 Matplotlib 和其他可视化库的集成

*   能够使用 Python 字典在图中存储数据（如第 2 章中所述）

*   与 pandas 和 NumPy 的集成

 |

| NLTK | NLTK 代表“自然语言工具包”，此库用于自然语言处理。在撰写本文时，以下语料库已预加载以供 Python in Excel 使用：`brown`、`punkt`、`stopwords`、`treebank`、`vader` 和 `wordnet2022`。 |  

*   分词（将文本拆分为单词或句子等）

*   文本分类（例如，垃圾邮件）

*   词性标注

*   专有名词识别

*   解析

*   词干提取

*   语料库或文本经典的可用性

*   Wordnet 接口，使得使用同义词、反义词和上位词进行语义分析成为可能

 |

| NumPy | 正如你已经知道的，NumPy 对于执行数学和逻辑运算非常有用，并且已预加载到 Python in Excel 中。 |  

*   针对性能和操作优化的 ndarrays

*   广播，允许对不同维度的数组执行操作，而无需先调整大小

*   与 SciPy 和 scikit-learn 的集成

 |

| pandas | 正如你所看到的，pandas 是 Python in Excel 的关键，它以 DataFrames 形式读取 Excel 数据。 |  

*   对序列（一维数据）和 DataFrames（二维数据，类似于表格）的操作

*   用于切片、索引、合并、重塑和聚合数据的数据操作工具

*   用于处理缺失值、过滤和转换数据的数据清洗功能

*   处理基于时间的数据的高级功能

*   与 Matplotlib 和 NumPy 的集成

 |

| Pillow | Pillow 支持 JPEG 和 PNG 等图像格式，使得打开、读取、编辑、操作和保存图像成为可能。 |  

*   以 JPEG、PNG、GIF、BMP、TIFF 和 WebP 等格式打开和保存图像

*   图像变换，例如裁剪、调整大小、旋转和翻转图像

*   图像增强，例如用于改变亮度、对比度、清晰度和色彩平衡的滤镜和功能

*   绘图工具

*   图像分析

*   带有透明度层的图像

 |

| plotnine | plotnine 是一个数据可视化和绘图库，用于使用分层视觉效果描述和构建图表。 |  

*   图形框架语法，使得以系统方式构建绘图成为可能，定义美学、几何、比例和主题

*   通过按顺序构建图层来创建散点图、折线图、条形图、直方图等的灵活性

*   与 pandas DataFrames（因此也与 Excel 数据）的集成

*   标签、主题和注释的可定制性

*   分面，使得为按类别分组的数据创建子图成为可能

 |

| Prince | Prince 建立在 pandas、Matplotlib 和 scikit-learn 库的功能之上，专为多变量探索性数据分析而设计。其中包含的一些用于汇总表格数据的方法包括主成分分析（PCA）、对应分析（CA）、多重对应分析（MCA）和判别对应分析（DCA），这些对于分析复杂数据集、检测模式以及为预测建模简化数据非常有用。 |  

*   PCA 用于降低数值数据集的维度，同时保留变异性

*   MCA 用于分类数据，允许使用多个变量简化数据集

*   CA 用于汇总列联表中分类数据集行与列之间的关系

*   DCA，是 CA 和判别分析的结合，用于对观测值进行分类

 |

| PyTables | PyTables 旨在帮助你浏览、处理和搜索大量数据。通过使用高效的压缩和磁盘资源来优化内存。 |  

*   层次结构

*   支持大型数据集

*   针对速度进行优化，特别是读写操作

*   使用基于索引的搜索机制高效查询数据集

*   使用多种压缩算法以减少存储空间，同时保持数据完整性

*   与 NumPy 集成，支持处理 ndarrays 和高级数值计算

*   数据模型的可定制性

 |

| PyWavelets | 小波是在时间和频率上局部化的数学基函数。它们可用于分析非平稳数据，即模式随时间不一致的数据。PyWavelets 允许你执行小波分析，进而分析信号和图像。小波变换使你能够分解或重构感兴趣的信号。PyWavelets 可用于金融分析，其中理解频率组成和时间定位非常重要。 |  

*   支持多种小波族

*   层次信号分析





### 连续频带信号分析

*   图像处理任务，包括去噪和压缩
*   与 NumPy 集成

| qrcode | `qrcode` 用于生成快速响应（QR）码图像。 |
| --- | --- |
| | *   自定义 QR 码生成 |
| | *   支持纠错，即使 QR 码受损或被遮挡也能读取 |

| scikit-learn | `scikit-learn`（通常称为 `sklearn`）旨在简化机器学习。它提供了分类、回归、聚类、降维、模型选择和预处理的解决方案。它是一个专用工具，使用了 `NumPy`、`SciPy` 和 `Matplotlib` 的模块。你可以用它来创建机器学习算法并解决数据分析任务。 |
| --- | --- |
| | *   识别数据集中的类别（例如用于垃圾邮件检测） |
| | *   预测连续范围内的值（例如房价预测） |
| | *   将相似的数据点分组（聚类） |
| | *   使用归一化和缩放等工具将数据转换为信息 |
| | *   交叉验证和超参数调优 |

| SciPy | `SciPy` 提供了用于优化、积分、插值、特征值问题、代数方程、微分方程和统计的算法，旨在用于科学数据。它基于 `NumPy`，提供了数组计算工具。它允许为此目的设计数据结构。 |
| --- | --- |
| | *   解决问题，包括线性和非线性规划 |
| | *   数值积分，包括求积和常微分方程求解器 |
| | *   用于矩阵运算、特征值计算和分解的高级线性代数例程 |
| | *   统计分布、检验和随机数生成 |
| | *   傅里叶变换、滤波和卷积 |
| | *   图像操作，包括调整大小和滤波 |

| seaborn | `seaborn`，如你所知，基于 `Matplotlib`，并提供统计数据的可视化。它与 `pandas` 数据结构集成良好，使其成为 Excel 中 Python 的理想选择，这就是它被预加载的原因。 |
| --- | --- |
| | *   内置函数用于可视化数据中的分布和关系 |
| | *   预定义主题，包括 `darkgrid`、`whitegrid` 和 `ticks` |
| | *   创建复杂网格以可视化数据子集 |
| | *   自动估计和聚合函数 |
| | *   用于分类和连续数据的广泛调色板 |

| snowballstemmer | `snowballstemmer` 是一个算法库，对 *词干提取* 很有用，即将单词还原为其基本或词根形式（词干）的过程，用于搜索引擎和信息检索。 |
| --- | --- |
| | *   多语言支持，包括英语、德语、法语、荷兰语、意大利语、西班牙语、俄语、丹麦语、挪威语、葡萄牙语、瑞典语和芬兰语 |
| | *   每种语言都有明确定义的规则，可产生一致的词干提取结果 |
| | *   速度优化，使其能够高效处理大型数据集 |

| squarify | `squarify` 库用于生成树状图，它使得使用嵌套矩形可视化层次结构数据成为可能，其中矩形的大小对应于与该数据点关联的值。 |
| --- | --- |
| | *   `squarified` 算法，确保矩形的长宽比接近正方形，提高可读性和呈现效果 |
| | *   自定义颜色、标签和大小 |
| | *   与 `Matplotlib` 集成，便于创建树状图并将其添加到可视化项目中 |

| statsmodels | 如你所见，`statsmodels` 已预加载到 Excel 中的 Python 中，允许访问统计计算和模型。它补充了 `SciPy`，这是本表中推荐的另一个库。 |
| --- | --- |
| | *   广泛支持回归分析，包括普通最小二乘法（`OLS`）、加权最小二乘法（`WLS`）和广义最小二乘法（`GLS`） |
| | *   自回归（`AR`）模型、移动平均（`MA`）模型和 `ARIMA` 模型等，用于研究时间数据 |
| | *   假设检验工具，包括 t 检验、卡方检验和拟合优度检验 |
| | *   适应数据的非正态分布 |
| | *   误差估计技术 |
| | *   创建新模型的能力 |
| | *   回归模型的残差图和影响诊断 |

| SymPy | `SymPy` 旨在允许在 Python 中使用符号数学。它提供符号计算而非数值近似，允许你处理精确的数学结果。符号计算本质上比数值计算更耗费计算资源，对于大规模计算，`SymPy` 可能比 `NumPy` 或 `SciPy` 更慢。 |
| --- | --- |
| | *   定义符号和操作代数表达式 |
| | *   微分、积分和极限等运算 |
| | *   代数和微分方程的符号解 |
| | *   矩阵代数、特征值和其他相关计算 |
| | *   组合数学和数论 |
| | *   数学表达式和图形的内置可视化功能 |
| | *   建立在 `Matplotlib` 的功能之上 |

| tabulate | `tabulate` 旨在使你能够生成结构良好且易于阅读的数据表。它支持多种 Python 数据类型，包括 `NumPy` 数组和 `pandas` DataFrame。 |
| --- | --- |
| | *   自定义表格样式、对齐和格式 |
| | *   预定义格式，允许为特定用例快速生成表格 |
| | *   与 `pandas` 和其他数据分析库集成 |

| TheFuzz | `TheFuzz`，顾名思义，使用模糊匹配进行文本匹配、去重和模糊搜索。使用此库时要小心，因为配置不正确可能导致误报，并且当文本字符串缺乏有意义或一致的结构时，`TheFuzz` 可能表现不佳。 |
| --- | --- |
| | *   计算字符串之间的 Levenshtein 距离（将一个字符串转换为另一个字符串所需的更改次数） |
| | *   能够在较大的文本主体中搜索术语 |
| | *   基于令牌的相似性匹配（其中字符串被令牌化、排序，然后进行比较） |
| | *   自定义评分机制 |
| | *   与 `pandas` 集成以处理大型数据集，实现高效的逐列字符串比较处理 |

| wordcloud | 词云是流行的文本可视化工具，其中单词的大小基于其使用频率。`wordcloud` 库可帮助你轻松创建词云，并根据你的要求进行自定义。 |
| --- | --- |
| | *   自定义字体、颜色、形状和大小 |
| | *   与 `Matplotlib` 和 `pandas` 集成，可以直接从 DataFrame 创建词云 |
| | *   使用图像掩码创建特定形状的词云，例如徽标或图标 |

**表 3-1** 微软推荐的库^(2)

^(2) "Open-Source Libraries and Python in Excel," Microsoft, accessed June 24, 2025, *[`support.microsoft.com/en-gb/office/open-source-libraries-and-python-in-excel-c817c897-41db-40a1-b9f3-d5ffe6d1bf3e#:~:text=How%20to%20import%20libraries,assigns%20it%20the%20alias%20np`](https://support.microsoft.com/en-gb/office/open-source-libraries-and-python-in-excel-c817c897-41db-40a1-b9f3-d5ffe6d1bf3e#:~:text=How%20to%20import%20libraries,assigns%20it%20the%20alias%20np)*.

##### 推荐 Python 库的许可

推荐的 Python 库适用六种不同的许可证（参见 表 3-2）。它们都可以免费使用，限制主要适用于库的修改和再分发。

| 库许可证 | 描述 | 更多信息 |
| --- | --- | --- |
| Apache 许可证，版本 2.0 | `NLTK` 根据 Apache 许可证，版本 2.0 获得许可，这是一种宽松的开源许可证。此许可证的关键属性包括以下内容： |
| | *   允许自由使用、修改和分发软件。 |





### Python 库许可证

| 许可证类型 | 描述 | 链接 |
| :--- | :--- | :--- |
| Apache License 2.0 | 用户可以将 NLTK 集成到专有产品中，而无需公开其源代码。它提供了针对专利索赔的强力保护。使用或重新分发该库需要对原始作者进行适当的署名。 | [`www.apache.org/licenses/LICENSE-2.0`](https://www.apache.org/licenses/LICENSE-2.0) |
| 2-Clause BSD License | snowballstemmer 根据 2-Clause BSD 许可证授权。此许可证允许用户在没有重大限制的情况下使用、修改和重新分发软件。您可以将该库用于商业和学术项目。如果您重新分发该库的版本，您需要包含原始版权声明。 | [`opensource.org/license/bsd-2-clause`](https://opensource.org/license/bsd-2-clause) |
| 3-Clause BSD License | 3-Clause BSD 许可证适用于以下库：<br><br>*   Astropy<br>*   NetworkX<br>*   NumPy<br>*   pandas<br>*   scikit-learn<br>*   seaborn<br>*   statsmodels<br>*   SciPy<br>*   SymPy<br><br>3-Clause BSD 许可证与 2-Clause BSD 许可证相同，但增加了一个条款：它不对开发者提供的软件提供任何保证或责任。 | [`opensource.org/license/bsd-3-clause`](https://opensource.org/license/bsd-3-clause) |
| MIT License | MIT 许可证适用于以下库：<br><br>*   beautifulSoup4<br>*   Faker<br>*   imbalanced-learn<br>*   mlxtend<br>*   Pillow<br>*   plotnine<br>*   Prince<br>*   PyTables<br>*   PyWavelets<br>*   qrcode<br>*   squarify<br>*   tabulate<br>*   TheFuzz<br>*   wordcloud<br><br>此许可证允许您自由使用、修改和分发该库，甚至用于商业应用。特别是，它允许您改编该库并共享修改后的版本，前提是您在重新分发的版本中包含原始版权声明。 | [`opensource.org/license/mit`](https://opensource.org/license/mit) |
| PIL License | Pillow 根据 PIL 许可证授权。规则很简单：您被允许出于任何目的使用、复制、修改和分发该库及其相关文档，前提是：<br><br>*   版权声明出现在所有副本中。<br>*   版权声明和许可声明都出现在支持文档中。<br><br>未经事先书面许可，不得在与软件分发相关的广告或宣传中使用 Secret Labs AB 的名称或作者的名称。 | [`openhub.net/licenses/pil`](https://openhub.net/licenses/pil) |
| Python Software Foundation (PSF) License | Matplotlib 根据 Python Software Foundation (PSF) 许可证授权，其规则更为开放：<br><br>*   您可以自由使用、修改和分发该库。<br>*   Matplotlib 适用于学术和商业应用。<br>*   对 Matplotlib 可以应用的项目或行业类型没有限制。 | [`spdx.org/licenses/PSF-2.0.xhtml`](https://spdx.org/licenses/PSF-2.0.xhtml) |

**表 3-2** Python 库许可证

### 总结

与第 2 章一样，本章提供了创建自己的 Python 代码和解释 AI 生成的代码所需的基础知识。由于开源方法和 Python 社区的热情，作为 Python 用户，您拥有大量可用资源。如果您是初学者，可能很难知道从哪里开始。本章的目标是向您介绍核心预加载库，并让您了解如何探索其他推荐库。

您在本章中处理的大多数示例都包含多行 Python 代码，当代码量很大时，使用公式栏就变得困难了。下一章将全部关于 Python 编辑器，您可以使用它在更大的编辑空间中创建、编辑和检查 Python 代码。您还可以使用 Python 编辑器，利用可用的过滤器来查找和查看多个 Python 单元格。Python 编辑器允许您创建 Python 代码，返回到工作表，处理其他 Excel 公式，然后在准备好时返回 Python 编辑器提交代码。

## 第 4 章

### 使用 Python 编辑器

**在本章中，您将：**

*   了解 Python 编辑器的历史和优势
*   学习如何使用 Python 编辑器并自定义其显示的信息

![Note icon.](img/note.jpg) 注意

要跟随本章中的示例，您必须下载随本书附带的资源。如果您还没有这些资源，请访问 [`www.sumproduct.com/python-in-excel-book-resources`](https://www.sumproduct.com/python-in-excel-book-resources) 并将文件下载到与您的 Python in Excel 许可证关联的文件夹中。对于本章，您将首先访问工作簿 **SP Python in Excel Example Starter File Chapter 4.xlsm**。

正如您在第 2 章“了解 Python in Excel”中所学，您可以使用 Python 编辑器作为在公式栏中输入公式的替代方法。正如您将在本章中看到的，在 Python 编辑器中输入和查看代码有其优势——例如，它非常适合较长的代码块。此外，在接下来的章节中，使用 Python 编辑器将是与 Python 交互的首选方法。

### Python 编辑器的简要历史

当 Python in Excel 的预览版首次发布时，并没有 Python 编辑器。用户必须在公式栏中输入 Python 代码，如果发生任何错误，将显示诊断窗格。也可以从“公式”选项卡访问诊断窗格（参见图 4-1）。

![An Excel ribbon is shown, with the Formulas tab open. In the Python (Preview) section of the Formulas tab, there is a Diagnostics button. The description for the button is “Open the diagnostics pane to see Python in Excel error logs.”](img/f04xx001.jpg)

**图 4-1** Python in Excel 的预览版最初有一个诊断窗格，但没有 Python 编辑器。

诊断窗格本质上列出了工作表中的问题。它将每个问题与一个单元格引用相关联。如果包含问题的单元格被刷新并且再次发生相同的问题，则会创建另一个条目。根据计算模式，问题消息列表可能会迅速累积，而摆脱这些消息的唯一方法是用户使用垃圾桶图标清除诊断窗格中的所有消息。在该预览版的 Python in Excel 中，用户只能在公式栏中查看和编辑代码。

预览版的用户很快提供了反馈，认为除了使用每个单元格的公式栏之外，允许用户在窗格中创建和编辑 Python 代码会更加用户友好。在其他平台中，Python 通常以笔记本格式创建和编辑，用户期望在 Excel 中看到类似的设施。当 Python 编辑器被添加到另一个预览版的 Python in Excel 时，它整合了诊断窗格的功能，并提供了一个空间来输入和编辑单个单元格中的 Python 代码，以及查看多个单元格中的 Python 代码。

### 使用 Python 编辑器

Python 编辑器是一个集成开发环境 (IDE)。以下是它包含的一些功能：

*   比公式栏更多的编辑空间，这使得 Python 编辑器对于较大的代码块特别有帮助
*   工作簿中所有 Python 单元格的可过滤视图，单元格按执行顺序显示
*   能够编辑 Python 单元格中的代码并在准备好时运行代码
*   能够更改单元格结果的视图
*   IntelliSense 帮助您高效地创建代码
*   使用颜色来区分代码对象
*   悬停功能用于查看完整语法




本节将介绍 Python 编辑器的功能，并向你展示如何使用它来查看和修改 Python 代码。

### 了解 Python 编辑器

要跟随本章中的示例操作，请打开工作簿 `SP Python in Excel Example Starter File Chapter 4.xlsm`，其中包含前面章节的示例。然后打开工作表 `New Sheet`。

你可以通过选择 `Formulas` 选项卡中 `Python` 部分的 `Editor` 来打开 Python 编辑器。当 Python 编辑器打开时，它会显示所有的 Python 单元格（参见 图 4-2）。

![Note icon.](img/note.jpg) 注意

首次打开 Python 编辑器时，默认行为是按执行顺序显示工作簿中的所有 Python 单元格。

![显示了工作表 New Sheet。Python 编辑器已打开，显示了单元格 O10 和 V10 中的 Python 代码，但这些单元格在当前工作表上并未填充内容。](img/f04xx002new.jpg)

**图 4-2** 在包含 Python 单元格的工作簿中，首次打开 Python 编辑器时，它默认显示所有单元格，除非你更改设置。

Python 编辑器底部的提示窗口允许你向当前选定的单元格（如果它尚未包含 Python 代码）或执行顺序中的下一个可用单元格添加 Python 代码。如 图 4-2 所示，如果单元格包含 Python 代码以外的内容，Python 编辑器会使用 `(cell not empty)` 这个短语来表示这一点。

你可以打开 Python 编辑器顶部的筛选下拉菜单，查看可用的选项，这些选项允许你控制显示哪些 Python 单元格（参见 图 4-3）。

![显示了 Python 编辑器，筛选下拉菜单已打开。选项分为两组：Worksheets 和 Show。在 Worksheets 部分，选项有 All Sheets、Current Sheet 和 Sheets。在 Show 部分，选项有 All Python Cells、Python Errors Only 和 Selected Python Cells。](img/f04xx003.jpg)

**图 4-3** Python 编辑器顶部的筛选器允许你控制显示哪些 Python 单元格。

筛选下拉菜单中的选项为你提供了多种选择，其中一些选项的功能是重叠的。要查看当前工作表上的所有 Python 单元格，你可以选择 `Current Sheet`，或者选择 `Sheets` 菜单，然后选择当前工作表（在本例中为 `New Sheet`）。如果你选择 `Selected Python Cells` 和 `All Sheets`，你将只看到当前工作表上选定范围内的 Python 单元格。如果你指定另一个工作表并选择 `Selected Python Cells`，你将看到该工作表上选定的单元格。熟悉筛选器行为的最佳方式是尝试不同的组合。

如果你只查看工作表 `New Sheet` 中的 Python 单元格，你会看到 图 4-4 所示的图像，而不是一个空窗格。这张图片可能是为了帮助刚接触 Excel 中 Python 的新用户，他们打开窗格是为了看看它是做什么的。

![显示了当前工作表的 Python 编辑器，该工作表不包含 Python 单元格。有一条消息说此工作表上没有 Python 单元格，还有一个网格图像。](img/f04xx004.jpg)

**图 4-4** 如果筛选器未选中任何 Python 单元格，则会显示代表 Excel 中 Python 的图像。

### 探索 Python 编辑器显示选项

在我们查看 Python 编辑器中的 Python 代码之前，让我们先看看可以更改 Python 编辑器显示方式的选项。要更改 Python 编辑器的位置和/或大小，你可以使用窗格顶部下拉菜单中的选项（参见 图 4-5）。或者，你也可以不使用这些菜单选项，只需单击并拖动窗格来移动它，以及单击并拖动窗格的边框来调整其大小。

![显示了当前工作表的 Python 编辑器，该工作表不包含 Python 单元格。窗格右上角的下拉菜单包含 Move、Resize、Help 和 Close 选项。](img/f04xx005.jpg)

**图 4-5** Python 编辑器顶部的下拉菜单中有移动、调整大小和关闭窗格的选项。

`Help` 选项打开的是 Excel 帮助窗格，而不是专门针对 Excel 中 Python 的帮助（参见 图 4-6）。

![显示了 Excel 帮助窗格。选项包括 Get Started 和 Import & Analyze，但它们是针对整个 Excel 的，而不仅仅是 Excel 中的 Python。](img/f04xx006.jpg)

**图 4-6** Python 编辑器中的 `Help` 选项访问的是 Excel 帮助窗格。

如果你想从帮助窗格中获取 Excel 中 Python 的帮助，可以搜索 `Python` 这个词（参见 图 4-7）。

![显示了 Excel 帮助窗格。搜索栏中已输入单词 Python，并显示了有关开始使用 Excel 中 Python 的提示。](img/f04xx007.jpg)

**图 4-7** 要从 Excel 帮助窗格获取 Excel 中 Python 的帮助，请搜索 `Python`。

回顾 第 2 章，如果工作簿中包含错误或使用了 `print()` 函数的 Python 单元格，Python 编辑器将自动打开，除非你更改了特定设置。该设置名为 `Show Automatically for This Workbook`。要找到它，请单击 Python 编辑器顶部的 `…`（更多选项）菜单。你可以选择或取消选择 `Show Automatically for This Workbook`，以指示当工作簿中包含错误或使用 `print()` 命令的 Python 单元格刷新时，Python 编辑器是否应自动打开（参见 图 4-8）。

![Note icon.](img/note.jpg) 注意

当你计划与不使用 Python 的用户共享工作簿时，最好确保选中 `Show Automatically for This Workbook` 选项。

![显示了 Python 编辑器。显示了 Show Automatically for This Workbook 选项，并且该选项已被选中。](img/f04xx008.jpg)

**图 4-8** 你可以指定当存在 Python 单元格时，Python 编辑器是否应自动显示。

### 在 Python 编辑器中输入代码

现在你已经了解了 Python 编辑器有哪些可用设置，接下来可以看看在这里输入 Python 代码与在编辑栏中输入有何不同。

使用 Python 编辑器而非编辑栏的一个优点是，无需指明单元格将用于 Python 代码。只需在工作表中选择一个单元格，就可以在 Python 编辑器中开始输入 Python 代码。要了解其工作原理，请打开工作表 `New Sheet`，在单元格 `D10` 的 Python 编辑器中输入以下 Python 代码：

```
print("Hello World")
```

图 4-9 显示了结果。你可能还记得 第 2 章 中的内容，`print()` 命令不会在 Excel 单元格中显示文本值。我们在这里使用它来比较在编辑栏和 Python 编辑器中使用此命令的情况。

![显示了 New Sheet 工作表的一部分和 Python 编辑器。工作表中选定的单元格是 D10，它是空的。在 Python 编辑器中，单元格 D10 的框中包含 Python 代码 print("Hello World")。](img/f04xx009.jpg)

**图 4-9** 在 Python 编辑器中输入 Python 代码

当你在 Python 编辑器中为单元格输入代码但尚未提交时，代码会被保留，但不会出现在该单元格的编辑栏中。你可以转到工作表的其他部分，输入 Excel 单元格和 Python 单元格，然后返回 Python 编辑器，`D10` 框中的代码将被保留，除非你单击底部的 `Cancel` 命令。要查看提交单元格 `D10` 的 Python 代码后会发生什么，请按 `Ctrl+Enter` 或单击单元格框中的 `Save` 图标（该图标看起来像一个软盘）（参见 图 4-10）。

![Note icon.](img/note.jpg) 注意



当你提交一个单元格的 Python 代码时，对其他单元格的影响取决于计算模式。如果你拥有付费的 Python in Excel 加载项，并且计算模式设置为手动，那么只有你正在处理的单元格会被更新。这可以节省宝贵的处理时间。

![Python 编辑器窗格的一部分被显示。D10 单元格的框中包含 Python 代码，磁盘图标被高亮显示，描述为“保存”。](img/f04xx010.jpg)

**图 4-10** 要提交 Python 代码，请点击**保存**图标，该图标看起来像一个软盘。

如图 4-10 所示，Python 编辑器单元格框顶部还有几个其他图标：

*   **D10 箭头：** 这会将你带到工作表中的 D10 单元格。

*   **撤销下拉菜单：** 你可以从此下拉菜单中选择撤销、重做或放弃所有更改。

*   **对象视图切换：** 你可以选择 Excel 或 Python 对象视图。你的选择适用于 Python 编辑器中的单元格框和工作表中的单元格。

*   **展开箭头：** 这个对角箭头会展开单元格框，使查看多行代码更容易。

### 使用 Python 编辑器功能创建代码

Python 编辑器旨在帮助你创建 Python 代码。了解可用的功能将帮助你学会如何识别并修复——以及避免——错误。在本节中，我们将通过一些示例来展示可用的功能。

将鼠标悬停在 Python 代码中的`print()`命令上，你会看到关于如何使用该函数的描述（参见图 4-11）。

![一个包含 print()函数定义的窗口被显示。](img/f04xx011.jpg)

**图 4-11** 将鼠标悬停在函数上会弹出关于如何使用它的完整描述。

在 Python 编辑器中，不同的对象具有独特的颜色。例如，注释是绿色的，文本是红色的，函数是棕色的，变量是蓝色的。要查看颜色在代码中的使用方式，请通过输入**Ctrl+Enter**或点击**保存**图标来提交你在 D10 单元格中输入的`print()`命令。图 4-12 显示了 Python 编辑器中的结果。

![注意图标。](img/note.jpg) 注意

请记住，如果你正在阅读本书的印刷版，你将只看到黑白文本和图形。但如果你正在使用我们强烈推荐的工作簿进行操作，你将看到我们在本章中讨论的所有颜色。

![New Sheet 工作表的一部分被显示，显示了 D10 单元格公式栏中的 Python 代码和 D10 单元格中的 None。Python 编辑器显示输出 Hello World 被解释但未在最终结果中显示。](img/f04xx012.jpg)

**图 4-12** 当你在 Python 编辑器中提交`print()`命令时，文本被识别但未输出到单元格。

现在，在单元格框中切换到 Excel 值视图并提交更改。图 4-13 显示了结果。在 Python 编辑器中，你可以看到代码已被接受，但单元格框中的最终结果是`0`，工作表单元格中的结果是`None`。

![New Sheet 工作表的一部分被显示，显示了 D10 单元格公式栏中的 Python 代码和 D10 单元格中的 None。Python 编辑器显示输出 Hello World 被解释但在最终结果中显示为 0。](img/f04xx013.jpg)

**图 4-13** 当你切换到 Excel 值视图时，D10 中`print()`命令的文本被识别，但单元格框中的 Excel 值是 0。

让我们再次查看第 2 章中的另一个示例，使用`input()`函数。在 D11 单元格中输入以下代码：

```
"Enter your name:"
x=input()
"Hello, " + x
```

在提交代码之前，将鼠标悬停在`input()`函数上。如图 4-14 所示，Python 编辑器识别了`input()`函数。

![New Sheet 工作表的一部分被显示，工作表中的 D11 单元格没有值。Python 编辑器显示 input()函数被识别并显示描述。](img/f04xx014.jpg)

**图 4-14** `input()`函数在 Python 编辑器中被识别。

现在，提交 D11 单元格中的 Python 代码。图 4-15 显示了结果：D11 单元格中出现了一个`#PYTHON!`错误，Python 编辑器提供了一条错误消息。

![New Sheet 工作表的一部分被显示，工作表中的 D11 单元格有一个 Python 错误。在 Python 编辑器中 D11 的单元格框中，一条错误消息表明前端不支持输入请求。](img/f04xx015.jpg)

**图 4-15** `input()`函数导致 Python 错误。

你可以立即在 Python 编辑器中查看错误。在执行之前没有被发现，是因为 Python 语法在 Excel 前端运行之前是正确的。

虽然 IntelliSense 可以帮助你输入正确的语法，但它不会警告你是否会有错误，因为错误只有在你提交代码时才会触发。如果你输入一个不存在的函数，也不会收到警告。要实际查看这一点，请在 D12 单元格中输入以下代码并提交：

```
notafunction("Hello")
```

图 4-16 显示了另一个错误结果。

![New Sheet 工作表的一部分被显示，工作表中的 D12 单元格有一个 Python 错误。在 Python 编辑器中 D12 的单元格框中，一条错误消息表明名称 notafunction 未定义。](img/f04xx016.jpg)

**图 4-16** 无效的 Python 代码在提交时被检测到。

在输入代码时，你可能会注意到 Python 试图为`notafunction()`显示帮助，因为它从名称后的括号中识别出它应该是一个函数。然而，它找不到该函数。如果没有提供详细信息，并且你在输入时没有看到 IntelliSense 建议该函数名称，请检查函数名称是否正确，以及你是否在当前代码之前（按计算顺序）创建了该函数。提交代码时触发的错误消息提供了足够的详细信息来定位错误源。

Python 编辑器还提供了一种快速检查单元格中值的方法。要了解其工作原理，请打开**Table Data**工作表。图 4-17 显示了该工作表 Y10 单元格中的一个 DataFrame，它在工作表中显示为 Excel 值。

![Table Data 工作表的一部分被显示。Y10 单元格包含一个 DataFrame，显示为 Python 对象。在 Python 编辑器中 Y10 的单元格框中，DataFrame 部分已被展开，可以查看值。](img/f04xx017.jpg)

**图 4-17** 你可以在单元格处于 Python 对象视图时使用 Python 编辑器查看 DataFrame 中的数据。

你可以使用 Python 编辑器查看任何 Python 单元格中的值。当工作表没有足够的空间来溢出 Excel 值视图时，这特别有用。

使用 Python 编辑器也可以是查看图像的更快方式。要尝试此操作，请打开**Matplotlib**工作表，该工作表显示了第 3 章“使用 Python 库”中的一个示例。在 Python 编辑器中，找到 J36 单元格的单元格框，并确保该单元格已选择 Excel 值视图。图 4-18 显示了结果。

![Matplotlib 工作表的一部分被显示，J36 单元格中有一个图像。一个浮动的小提琴图图像出现在单元格旁边。在 Python 编辑器中 J36 的单元格框中，有四行 Python 代码。](img/f04xx018.jpg)

**图 4-18** 查看创建和修改小提琴图的代码

注意单元格框中的结果是一个图像。点击它旁边的箭头可以在单元格框中查看图像。图 4-19 显示了结果。



![在 J36 的 Python 编辑器单元格框中，图像部分已展开以显示小提琴图。](img/f04xx019.jpg)

**图 4-19** 你可以在 Python 编辑器中查看图像结果。

即使选择了`Python 对象`视图，图像也会显示（参见图 4-20）。

![在 J36 的 Python 编辑器单元格框中，PngImageFile 部分已展开以显示小提琴图。](img/f04xx020.jpg)

**图 4-20** 无论选择哪种视图，你都可以在 Python 编辑器中查看图像结果。

你可以使用小提琴图示例来探索右键单击 Python 编辑器中的单元格框时打开的上下文菜单中可用的选项（参见图 4-21）。这些选项是为更高级的 Python 编码者准备的。

![在 J36 的 Python 编辑器单元格框中，显示了上下文菜单。菜单上的选项有：转到符号、更改所有匹配项、剪切、复制和粘贴。](img/f04xx021.jpg)

**图 4-21** Python 编辑器中的上下文菜单

顶部的选项`转到符号`允许你搜索装饰器或已定义的 Python 函数，以查看它们在更复杂的 Python 代码中的使用位置。选择`转到符号`选项会显示建议的函数列表（参见图 4-22）。

![注意图标。](img/note.jpg) 注意

*装饰器*是一个函数，它接受另一个函数作为参数，为其添加更多功能，并返回一个新函数。

![在 J36 的 Python 编辑器单元格框中，显示了符号搜索框，并已识别出 violin_plot 和 pc 作为可能的搜索符号。](img/f04xx022.jpg)

**图 4-22** `转到符号`选项已在代码中定位到两个 Python 函数。

如果你选择一个符号，然后返回上下文菜单并选择`更改所有匹配项`，该符号每次出现时都会被高亮显示。要查看实际效果，请选择建议的选项`violin_plot`，返回上下文菜单，然后选择`更改所有匹配项`。图 4-23 显示了结果。

![在 J36 的 Python 编辑器单元格框中，Python 编辑器高亮显示了符号 violin_plot 的所有出现位置。](img/f04xx023.jpg)

**图 4-23** 当你选择`violin_plot`，然后返回上下文菜单并选择`更改所有匹配项`时，Python 编辑器会高亮显示该符号的每次出现。

上下文菜单中的其他选项允许你剪切、复制和粘贴与所选符号关联的代码段。

### 总结

Python 编辑器旨在让你无需选择单个 Python 单元格即可轻松输入和查看 Python 代码。它是一个集成开发环境（IDE），允许你创建 Python 代码并将其存储，直到你准备好提交。宽大的编辑空间让你可以查看大段代码并查看 Python 对象中的值。你可以筛选以查看工作簿中的所有 Python 单元格，或专注于某个范围内的错误。

Python 编辑器包含几个有用的功能。例如，IntelliSense 可帮助你在 Python 编辑器中输入正确的代码。此外，你可以将鼠标悬停在 Python 编辑器中的函数上以查看其使用方法。Python 编辑器还以有助于你识别和修复错误的方式显示错误，并以不同颜色显示代码，以标识代码的不同部分。

你将使用 Python 编辑器来查看和自定义第 6 章和第 7 章中的示例，但首先你需要认识你的新助手——Copilot。

## 第 5 章：人工智能与 Copilot 简介

**在本章中，你将：**

*   了解人工智能（AI）如何帮助你完成工作
*   学习 AI 的历史
*   理解不同类型的 AI，包括生成式 AI 和聊天机器人
*   探索并学习使用 Microsoft Copilot 界面
*   在 Excel 中使用 Copilot 完成业务任务。

![注意图标。](img/note.jpg) 注意

要跟随本章中的示例，你必须下载随本书附带的资源。如果你还没有这些资源，请访问*[`www.sumproduct.com/python-in-excel-book-resources`](https://www.sumproduct.com/python-in-excel-book-resources)*并将文件下载到与你的 Python in Excel 许可证关联的文件夹中。对于本章，你将首先打开工作簿`SP Python in Excel Example Starter File Chapter 5.xlsm`。

### 学习 AI 如何帮助你

AI 是一种工具；尽管一些新闻文章和标题党用即将到来的末日警告来吸引你的注意力，但它本身并无好坏之分。AI 可能不会在工作场所取代你，尽管它可能会改变你的角色。虽然 AI 可以替代公式化的任务，例如回答购物网站上的常见问题（FAQ），但大多数员工在工作场所持续并扩大对 AI 的使用将涉及再培训以与 AI 协作。编码者可能开始使用 AI 生成代码，但我们仍然需要熟练调试和审计代码的人类编码者来使其正常工作。

随着组织继续使用 AI，角色将被重新定义。例如，如果聊天机器人接管了作为需要订单帮助的客户的第一联系点，那么以前担任该角色的员工将需要接受新角色的培训。新的角色将被创建来管理工作流程。许多员工将需要适应在工作的某些部分使用 AI。你的组织可能已经制定了在工作场所使用 AI 的策略，该策略考虑了 AI 对劳动力的影响。

AI 可以为你节省处理琐碎任务的时间。你可以用它来创建报告或演示文稿的初稿，或者更切合本书主题的是，创建代码。然后你可以进行最后的润色，并转向更有价值和更有趣的领域。在某些时候，我们大多数人都曾盯着空白页，不知从何开始。你现在可以向 AI 工具输入提示，并利用它来开始工作。

![注意图标。](img/note.jpg) 注意

你可以忽略 AI 或使用它来帮助你工作。无论哪种方式，你都可以肯定你的竞争对手会使用它。

与许多其他工具一样，如果你知道如何很好地使用它，你将从 AI 中获得最佳结果。通过练习，你将学会如何措辞提示并完善你的问题，以获得你需要的答案。本书中的示例侧重于 Python in Excel 和 Microsoft 的 Copilot AI。当你在本书的其余部分练习使用 Copilot 时，你将了解如何使用提示以及如何将本书中提供的提示调整为你自己的场景。

让我们来看一个 Copilot 交互。假设你正在思考如何使用 AI 来提高生产力。你可以向 Copilot 提出这个问题，如图 5-1 所示。

![显示了 Copilot 窗格，顶部有几个建议的提示。用户输入了问题“我如何才能更高效？”。](img/f05xx001.jpg)

**图 5-1** 你可以在 Copilot 界面中提出开放式问题。

图 5-2 显示了对这个问题的示例回复，其中顶部的建议与 Microsoft 相关。

![显示了 Copilot 窗格。窗格中出现了对用户问题“我如何才能更高效？”的回答。其中包括与 Microsoft 应用程序相关的建议。](img/f05xx002.jpg)

**图 5-2** Copilot 对提示的回复可能包含多个想法。

如果你向下滚动到建议的末尾，你会看到 Copilot 提供了进一步的提示以继续对话（参见图 5-3）。你可以提出更多问题或点击提供的链接以了解更多信息。

![显示了 Copilot 窗格。窗格中出现了对用户问题“我如何才能更高效？”的多个回答。窗格还显示了相关详细信息的链接。](img/f05xx003.jpg)




**图 5-3** 对提示的回复还会建议你可以提出的进一步问题，并链接到一些相关想法。

### 探索人工智能的演变

你可能想跳过这一节，因为你已经接触到大量关于人工智能及其将如何改变世界的新闻。但理解人工智能的工作原理是有效使用它的关键，因此让我们抛开所有炒作，思考一下人工智能的起源。

人工智能是计算机科学的一个分支，致力于创建能够执行传统上需要人类智能才能完成的任务的系统。具体领域包括理解语言、做出决策以及识别图像中的物体。

与许多其他技术进步一样，很难确定人工智能首次被构想的确切时间。多年来，许多机构都为人工智能的发展做出了贡献。共识是约翰·麦卡锡在 1955 年创造了 `artificial intelligence` 这个术语。那年夏天，一群学者受邀参加在美国研究型大学达特茅斯学院举行的一个研讨会，探讨“会思考的机器”的可能性。那个夏天所做工作的成果，使得人工智能领域作为计算机科学的一个分支得以确立。^(1)

^(1) “人工智能历史：人工智能时间线”，Coursera，访问于 2025 年 6 月 26 日，[`www.coursera.org/articles/history-of-ai`](https://www.coursera.org/articles/history-of-ai)。

人工智能的发展道路并非一帆风顺。在 20 世纪 70 年代取得了一些成功，包括创建了被视为第一个聊天机器人的 ELIZA。但随后是“人工智能寒冬”——一段对人工智能进展感到不满的时期——从 20 世纪 70 年代末一直持续到 90 年代初。

在人工智能最初构想及随后的几十年里，主要方法是符号式或基于规则的人工智能。专家为计算机提供“如果-那么”规则，并创建遵循流程图的算法。这意味着专家必须考虑每一种可能的情况，并提供规则来管理决策。这种方法最初创建了用于制造业和金融等行业的专家系统。主要问题是需要专家来维护算法，而且模型难以扩展。随着人工智能最初前景的动摇，投资也停滞了。

自 20 世纪 90 年代末以来，人工智能发展迅速，甚至进入了太空。美国宇航局的火星车除了使用遥控外，还使用人工智能在火星上导航。21 世纪 10 年代初，随着机器学习（ML）和深度神经网络（DNN）的发展，取得了突破。^(2)

^(2) “2010–2019：深度学习的崛起”，TNW，访问于 2025 年 6 月 26 日，[`thenextweb.com/news/2010-2019-the-rise-of-deep-learning`](https://thenextweb.com/news/2010-2019-the-rise-of-deep-learning)。

`机器学习`是计算机从数据中识别模式并利用这些模式做出决策的过程。机器学习是数据分析中的一个重要概念。算法用于发现数据中的模式和关联，然后提供见解和信息。机器学习有三种类型：

*   **监督学习：** 这种类型的机器学习可以看作是训练算法。系统被提供带有标签的数据，以便它可以将数据与标签关联起来。然后，算法可以应用于新数据。一个例子是垃圾邮件检测器，算法必须检测垃圾邮件的特征。

*   **无监督学习：** 对于这种类型的机器学习，提供的数据没有标签，目标是模式识别。无监督学习的一个例子是欺诈检测，算法必须检测不符合模式的异常数据点。

*   **强化学习：** 对于这种类型的机器学习，模型会收到关于结果的反馈，然后调整算法。强化学习的一个例子是训练模型玩策略游戏，这会促使算法进行调整。你可能认为所有模型都应该使用强化学习，但它有缺点：设置复杂，并且需要更多的计算资源。

深度神经网络是一种人工神经网络（ANN），它在接收的数据和结果之间具有多个层次。这赋予了 ANN 深度。每一层都进一步优化结果。DNN 利用这种分层结构来检测数据中的复杂模式。这需要处理能力以及大量相关数据，而这些数据在此前是不可用的。图形处理单元（GPU）最初设计用于渲染图形和视频，但它们可以同时处理大量数据，因此开始被用于机器学习。现在用于机器学习的数据来自互联网、社交媒体以及智能手机和平板电脑等消耗和创建信息的设备。

### 理解人工智能的类型

如今，人工智能无处不在。它帮助管理电子邮件平台中的垃圾邮件过滤器，为消息应用程序提供智能回复功能，并在许多网站上支持虚拟客户服务代理。在农业中，人工智能用于通过图像检测植物病害。在银行业，它通过识别交易中的异常模式来检测欺诈。

#### 弱人工智能

你在许多日常任务中遇到的人工智能被称为弱人工智能或 `弱人工智能`，它被设计用来执行特定任务。当你向虚拟助手询问天气预报，或从流媒体应用的推荐中选择下一部电视剧时，你就是在与弱人工智能互动。

弱人工智能通常在狭窄的任务范围内表现非常好，但它缺乏人类智能的特征，如常识以及将知识应用于不同情境的能力。当你尝试与虚拟助手交谈时，你会很快看到它的局限性。

#### 强人工智能

`强人工智能`这个术语用于目标是复制人类智能的情况。尽管强人工智能是一些优秀（和糟糕）电影的灵感来源，但它尚未真正存在。一个强人工智能系统将能够使用可用数据解决问题，并且还能从解决问题中学习并适应新情况。目前的人工智能系统依赖于在海量数据上进行训练，并且受限于可用数据的质量。这有时会导致问题，特别是当数据来自不可靠的来源时。

人工智能正在快速发展。虽然强人工智能尚未实现，但弱人工智能的应用范围正在扩大。得益于技术的改进和进步，许多人工智能应用已经在帮助你管理家庭和工作生活。

#### 判别式、预测式和生成式人工智能

在人工智能发展早期产生的人工智能通常被定义为两种类型之一：判别式人工智能或预测式人工智能。`判别式人工智能`分析数据并将其分类或归入类别。`预测式人工智能`则分析数据，并通过检测到的模式识别趋势，以预测未来结果。

最近，另一种类型的人工智能，`生成式人工智能`（GenAI）已经发展起来。GenAI 模型是使用可用数据训练的深度学习应用程序，用于生成新内容，这些内容可能是文本、图像或代码。GenAI 的一个领域是对话式人工智能，计算机可以使用自然语言参与对话。深度学习训练人工智能理解语言、解释含义，并根据上下文做出适当回应。我们将在本章稍后讨论聊天机器人时更仔细地研究 GenAI。

##### 自然语言处理

`自然语言处理`（NLP）是人工智能的一个分支，使计算机能够创建和理解人类语言。NLP 的目标是在人工智能系统中模拟人类的理解能力，使其能够理解并回答问题，并与人类进行对话。




自然语言处理（NLP）包含两种分析类型：句法分析和语义分析。*句法分析*是指确保句子的语法符合语法规则，以便提示词能被正确理解，且回复对用户而言是可理解的。而*语义分析*则涉及从上下文和经验中解读含义。句法和语义对于一个句子的合理性都至关重要。例如，完全可能造出一个语法正确但毫无意义的句子——比如“AI 写满了红色信息的空洞句子。”

为了创建能获得预期结果的提示词，你必须考虑这些提示词将如何被解读。NLP 算法旨在解读和回应人类语言。以下是它们使用的一些技术：

*   **解析：** NLP 算法试图通过一个称为*解析*的过程，将句子拆分为相关的组成部分。AI 可以解析一个非结构化的自然语言提示词，并创建一个结构化的表示。然后，它可以使用算法来处理这个结构化表示，并确定提示词的含义。

*   **词干提取：** 词干提取是将一个词还原为其基本形式或词根（或词干）的过程，用于搜索引擎和信息检索。NLP 算法使用词干提取来将具有相同词干的词分组。例如，“work”是“worked”和“working”的词干。

*   **文本分段：** NLP 算法不是将提示词拆分为相关组成部分，而是可以将文本划分为有意义的片段，以从提示词中提取含义。这个过程称为*文本分段*，是语义分析的一部分。

## 为 AI 创建有效提示词的技巧

理解 NLP 算法使用的技术可以帮助你创建更好的提示词。在编写提示词时，你可以运用这些技巧来帮助 AI 解析你的输入并给出有用的结果：

*   **分步进行：** 你不必将提示词写成一个长句子。事实上，连续提出几个相关问题以细化结果，通常效果更好。

*   **具体明确：** 具体性有助于 AI 理解你的需求。例如，如果你需要了解销售趋势，要求 AI 告诉你销售趋势，比仅仅要求它分析数据，更有可能得到你想要的结果。

*   **提供上下文：** 提供相关的背景信息会有所帮助，例如与数据相关的变量名。例如，如果你想让 Microsoft Copilot 更改 Python DataFrame 的格式，提供名称`df_sales_data`比指代“销售数据”更有帮助。同样，你可以引用 Excel 实体，如单元格引用和表名。

*   **迭代优化：** 迭代意味着采取步骤以更接近正确答案。再次提出相同的问题可能会得到不同的回应。在提示词之后跟进一个更具针对性的提示词，也可以让你更接近预期的答案。

# 聊天机器人

聊天机器人是近年来向公众开放的一种对话式 AI 应用，几家大公司已投入时间和资金进行开发。OpenAI 是一家成立于 2015 年的美国公司，其使命是“确保通用人工智能造福全人类。”^(3) OpenAI 于 2018 年推出了 GPT-1。GPT 代表生成式预训练 Transformer，其中*预训练*指在语言数据集上进行的广泛训练，而*Transformer*是使可扩展并行处理成为可能的架构。^(4) GPT-1 是预测性的，不具备深度思考能力；相反，它依赖于训练数据和模式识别。

^(3) “Our Vision for the Future of AGI,” OpenAI, accessed June 30, 2025, *[`openai.com/about/`](https://openai.com/about/)*.

^(4) “What Are Transformers in Artificial Intelligence,” AWS, accessed June 30, 2025, *[`aws.amazon.com/what-is/transformers-in-artificial-intelligence/#:~:text=Transformers%20are%20a%20type%20of,sequence%20into%20an%20output%20sequence`](https://aws.amazon.com/what-is/transformers-in-artificial-intelligence/#:~:text=Transformers%20are%20a%20type%20of,sequence%20into%20an%20output%20sequence)*.

2019 年，微软向 OpenAI 投资了 10 亿美元，这促成了 ChatGPT 的前身 GPT-3 在 2020 年发布。^(5) 2022 年 11 月，经过多年的研究和投资，OpenAI 发布了 ChatGPT。该模型建立在一个名为*大型语言模型*（LLM）的深度学习架构之上，该模型经过训练以预测和生成类似人类的文本。ChatGPT 将 AI 和聊天机器人带入了公众视野。到 2024 年，ChatGPT 应用已成为下载量排名前 10 的应用之一。^(6) 2023 年，微软向 OpenAI 投资了超过 100 亿美元，并开始使用 OpenAI 的 LLM 来创建 Bing 和 Microsoft Excel 中的 Copilot 等工具。

^(5) “OpenAI Forms Exclusive Computing Partnership with Microsoft to Build New Azure AI Supercomputing Technologies,” Microsoft, accessed Jun 30, 2025, *[`news.microsoft.com/source/2019/07/22/openai-forms-exclusive-computing-partnership-with-microsoft-to-build-new-azure-ai-supercomputing-technologies/`](https://news.microsoft.com/source/2019/07/22/openai-forms-exclusive-computing-partnership-with-microsoft-to-build-new-azure-ai-supercomputing-technologies/)*.

^(6) “Most Popular Apps (2025),” Business of Apps, accessed June 30, 2025, *[`www.businessofapps.com/data/most-popular-apps/`](https://www.businessofapps.com/data/most-popular-apps/)*.

然而，微软并非唯一开发聊天机器人技术的大公司。谷歌在 ChatGPT 发布前后，基于其自身的 LLM 技术推出了 Bard（现称为 Gemini），这是另一个 AI 聊天机器人。近年来，其他公司也发布了聊天机器人。

#### 聊天机器人回复的潜在问题

聊天机器人对提示词的回复并不总是如你所愿那样准确。生成式 AI（GenAI）基于可用的训练和信息创建新内容，但它确实存在一些弱点，包括：

*   **缺乏真正理解：** GenAI 实际上并不理解它读取或生成的文本。例如，它无法理解讽刺。

*   **幻觉：** AI 有时会将捏造的事实和引述呈现得如同真实。这与创造性不同。这种情况的发生是由于训练数据质量差或系统设计和训练存在缺陷。模糊或矛盾的提示词也可能引发幻觉。

*   **潜在偏见：** 如果 AI 系统训练的数据存在偏见——例如，数据带有性别歧视或种族歧视——那么 AI 也会带有偏见。

*   **计算和逻辑问题：** 尽管你可能习惯于将计算机视为巨型计算器，但聊天机器人寻找的是上下文信息，在处理数学概念时可能会遇到困难。

*   **依赖旧数据：** 根据版本和用户计划，AI 可能会给你提供它在网上找到的数据快照，但这并非最新信息。

#### ChatGPT 的功能

ChatGPT 能动态响应自然语言提示词。它经过训练，使用与提示词中相似的语言，这种语言可以是随意的、正式的或技术性的。如果你问：“下雨了吗？”ChatGPT 可能只会给你天气预报。如果你问：“老兄，我需要带伞吗？”你更可能得到一个包含“老兄”并描述今天天气是否需要带伞的回答。ChatGPT 也可能将你随意的语气解读为对话的开始，并通过询问你的计划来继续聊天。



ChatGPT 的回复语法正确，且通常与上下文相关。上下文包括当前对话中交换的信息。这是一个特别强大的功能，因为 ChatGPT 可以基于对话继续展开，提供更相关的信息，并对任何被拒绝的回复进行澄清。在某些版本中，如果有足够的内存可用，ChatGPT 可以记住偏好设置，并在所有交互中一致地使用它们。

ChatGPT 在总结数据方面特别有用。它可以总结任何文本，从简短的电子邮件到冗长乏味的书籍。（想都别想！）如果提示是确定关键见解，例如来自公司报告，它可以创建简洁的摘要。ChatGPT 还可以使用不同的风格重写文本，这对于复杂的法律文件或技术规范很有用。不过，ChatGPT 在总结和重写方面的能力存在局限性：它将根据其训练进行总结，可能不会挑选出知识渊博的研究人员会选择的相同关键信息。

使用 ChatGPT，你不仅限于使用英语。ChatGPT 目前支持 50 多种语言，并且可以在它们之间进行翻译，使你能够用同事和客户偏好的语言准备报告。它可以正确解释和翻译当地习语，并保留原文的语气和含义。

在本章前面，当 Copilot 就提高生产力提出建议时（参见图 5-1），你看到了聊天机器人可以产生新的想法。例如，你可以要求 ChatGPT 为一篇新文章或一个新的营销口号进行头脑风暴。由于 ChatGPT 没有个性，当被提示时，它也可以扮演角色，例如成为老师或创意写作伙伴。如果你愿意，它也可以响应语音提示。使用 ChatGPT 作为助手来规划你的工作可以节省时间，并帮助你专注于关键想法。由于 ChatGPT 可以适应提示，如果你需要从创建摘要转向更详细的关注点，你可以这样做，同时保留关于当前交互的信息。

ChatGPT 与本书最相关的方面是其使用编程语言分析数据和创建可视化的能力。ChatGPT 还可以解释可视化以协助数据分析。要从 ChatGPT 或任何其他 AI 平台（包括 Microsoft Copilot）获得准确的答案，你必须输入包含足够关于你需要的信息的提示，正如你将在下一节中看到的那样。

### 了解 Microsoft Copilot

Microsoft Copilot 使用了 ChatGPT 的元素，但 ChatGPT 是一个通用聊天机器人，而 Copilot 是为协助 Microsoft 365 用户而设计的。正如你在本章前面的示例中看到的，Copilot 对提示“我如何才能更高效？”的最初回应建议了 Microsoft 课程以及在 Microsoft 应用程序中使用 AI（参见图 5-1）。

你如何使用 Copilot 取决于你使用的应用程序。Copilot 由一套 AI 助手组成，这些助手嵌入到每个应用程序中并针对每个应用程序进行了定制。要访问接下来列出的所有应用程序中的 Copilot，你需要 Copilot Pro 许可证，我们将在本章后面讨论。在 PowerPoint 中，你可能会要求 Copilot 设计幻灯片并创建新图片，但在 Excel 中，你可能需要 Excel 公式的帮助，或者如你稍后将看到的，使用 Python 执行的高级数据分析。

Copilot 在桌面应用程序以及以下在线应用程序中可用：

*   **Copilot for Microsoft 365：** Copilot 集成到 Word、Excel、PowerPoint、Outlook 和 Teams 中。

*   **Copilot for Power Platform：** Copilot 在 Power Apps、Power Automate、Power Pages 和 Power BI 中可用，使用户能够构建应用程序、自动化工作流程和分析数据。

*   **Copilot for Dynamics 365：** Copilot 可以在两个领域与 Dynamics 365 一起使用：

    *   **客户关系管理（CRM）：** Copilot 使公司能够更好地管理客户和潜在客户数据。

    *   **企业资源规划（ERP）：** Copilot 通过预测洞察、付款跟踪和任务自动化支持 ERP 活动。

*   **GitHub Copilot：** Copilot 帮助开发人员在 Visual Studio Code、Visual Studio 和其他 IDE 中创建代码。

*   **Copilot in Azure：** Copilot 可以协助 Azure 云和边缘服务的设计和操作。

*   **Copilot Security：** Copilot 快速提供智能洞察和建议，以优化性能和保护基础设施。

*   **Copilot Studio：** 通过一个简单的低代码图形界面，组织可以在 Copilot Studio 中构建自己的定制对话代理（称为*copilots*，小写），以处理其数据、工作流程和业务场景。

我们不会详细介绍如何在每个领域使用 Copilot，但我们希望你理解 AI 现在是 Microsoft 365 生态系统不可或缺的一部分。当你在 Word 等应用程序中使用 Copilot 时，你可以访问来自 Microsoft 365 生态系统其余部分的信息。你在图 5-2 所示的示例中看到了这一点，其中第一个标题是“来自你的工作”。Copilot 使用 Microsoft Graph 网关访问来自你所有 Microsoft 应用程序的数据，并提供与你的提示相关的信息。然而，由于本书重点关注 Excel 中的 Copilot，主要信息来源将是 Excel 工作簿中的数据。

你可能还记得引言部分，本书中的示例需要 Microsoft 365 Copilot 许可证以及与该许可证关联的 OneDrive 或 SharePoint 文件夹中的文件。没有此类许可证的用户可以在`https://copilot.microsoft.com`访问 Copilot（参见图 5-4）。但是，此免费版本的 Copilot 未集成到应用程序中。免费版本的 Copilot 是一个自然语言聊天机器人，可以接受上传的文件和图像，并维持对话。

![显示了免费版本的 Copilot。窗格指出，你可以使用此版本存储和继续现有对话，并开始新对话。还显示了一个选项，允许你探索 Labs，其被描述为“实验性 AI 计划”。](img/f05xx004.jpg)

**图 5-4** 免费版本的 Copilot 可以在你的 Microsoft 登录名下保存以前的对话。

免费版本的 Copilot 可在桌面和移动设备上使用。图 5-5 显示了免费版本的 Copilot 被问到：“有哪些版本的 Copilot 可用？”Copilot 以表格格式提供答案作为回应。它还提供了一个提示窗口，其中有一个选项可以选择“快速响应”，只需 2 到 3 秒，“最适合日常对话”，或者选择“深入思考”，这需要更多的计算时间来返回更详细或更准确的答案，具体取决于上下文。（我们将在第 6 章“在 Excel 中使用 Copilot 与 Python”中更详细地探讨“深入思考”模式，届时我们将看到使用 Copilot 高级分析与 Python 的示例。）

![显示了免费的 Copilot 页面。提出了一个问题：“有哪些版本的 Copilot 可用？”显示了答案表格的顶部。在底部的提示窗口中，有一个选项可以选择“快速响应”，需要 2 到 3 秒，“最适合日常对话”，或者选择“深入思考”，可能需要大约 30 秒，“更适合更复杂的主题”。](img/f05xx005.jpg)

**图 5-5** 免费版本的 Copilot 允许你访问“深入思考”模式。



再次强调，要完成本书中的示例（我们强烈推荐这样做），你需要的不仅仅是免费版的 Copilot。你需要一个 Microsoft 365 Copilot Pro 许可证。Copilot Pro 可作为 Microsoft 365 用户的付费附加组件，或作为适用于大型组织的 Copilot for Microsoft 365（企业计划）的一部分。

Copilot Pro 许可证相比免费版提供了多项优势，包括以下内容：

*   **Microsoft 365 应用中的 Copilot：** 在 Word、Excel、PowerPoint、Outlook 和 OneNote 中直接使用 AI（需要 Microsoft 365 个人版或家庭版订阅）。

*   **Excel 中的数据分析：** 使用自然语言提示创建公式、分析趋势和可视化数据。

*   **高级写作和编辑：** 轻松重写、总结和润色文档与电子邮件。

*   **优先访问 GPT-4 Turbo：** 即使在高峰时段，也能获得更快、更可靠的响应。

*   **抢先体验新功能：** 成为首批尝试实验性工具和更新的用户。

*   **自定义 GPT：** 构建专为特定任务或兴趣量身定制的 AI 助手。

适用于 Microsoft 365 的付费 Copilot Pro 附加组件可在网页、移动平台以及 Windows 和 Microsoft Edge 上使用。它支持 20 多种语言，目前每月费用为 20 美元，无需年度承诺。

Microsoft 365 企业计划的用户可以购买 Microsoft 365 Copilot 附加组件，它提供与 Copilot Pro 附加组件相同的优势，同时保持企业级的安全性、隐私性和合规性。目前每位用户每月费用为 30 美元，按年计费。

![Note icon.](img/note.jpg) 注意

你可能从介绍中回忆起，要将 Copilot Pro 与你的文件一起使用，这些文件必须位于与你的 Copilot Pro 许可证关联的 OneDrive 或 SharePoint 文件夹中。当我们在本书中使用术语 Copilot Pro 时，我们指的是 Copilot Pro 附加组件或适用于 Microsoft 365 企业计划用户的 Microsoft 365 Copilot。

#### 在 Excel 中启用 Copilot

Excel 中的 Copilot 是一个专门训练的 AI 助手，旨在帮助你从数据中获得更多价值。如果你在“主页”选项卡上没有看到 Copilot（参见图 5-6），你必须采取一些步骤来启用它。

![显示 Excel 功能区。Copilot 图标出现在“主页”选项卡的右侧独立部分。描述为“使用 AI 的力量探索你的数据。Copilot 仅适用于存储在 OneDrive 或 SharePoint 中的文件。”](img/f05xx006.jpg)

**图 5-6** 如果在 Excel 中启用了 Copilot，Copilot 图标将出现在“主页”选项卡上。

如果 Copilot 图标未出现，第一步是确保你拥有 Copilot Pro 许可证（或者如果你使用的是 Microsoft 365 企业计划，则是 Microsoft 365 Copilot 许可证）。然后，确保你的许可证已更新。根据你的设置，许可证更新启用的功能可能需要时间自动更新。要手动更新你的许可证，请转到**文件** > **帐户**。当出现图 5-7 所示的屏幕时，单击**更新许可证**。

![Note icon.](img/note.jpg) 注意

如果你在美国境外，或者你的 Copilot 计费地址在其他地区，并且在启用“主页”选项卡上的 Copilot 时遇到问题，你应该查看 Microsoft 365 Copilot 的最新 Microsoft 公开路线图，因为你的地区可能存在一些差异。如果你遇到问题，请联系 Microsoft 支持。

![用于手动更新许可证的屏幕，显示“管理帐户”、“切换许可证”和“更新许可证”按钮。](img/f05xx007.jpg)

**图 5-7** 要访问手动更新许可证的选项，请转到**文件**选项卡，选择**帐户**，然后单击**更新许可证**。

如前所述，如果你想让 Copilot 处理一个文件，该文件必须保存到与你的许可证关联的 OneDrive 或 SharePoint 文件夹中。如果你有一个个人 OneDrive 文件夹和一个业务 OneDrive 文件夹，并且你的 Copilot 许可证与业务文件夹关联，你必须使用业务 OneDrive 文件夹。你还必须打开自动保存。如果你还没有这样做，Copilot 会通知你（参见图 5-8）。

![Copilot 窗格的屏幕截图，显示消息“自动保存已关闭”和一个“打开自动保存”按钮。](img/f05xx008.jpg)

**图 5-8** Copilot 要求你在使用 Copilot 之前打开自动保存。

![Note icon.](img/note.jpg) 注意

当你尝试在 Microsoft 应用中使用 Copilot 时，系统会提示你启用自动保存。

#### 在 Copilot 的帮助下探索数据

我们终于要进入本章的实践部分，在这里我们将了解如何使用 Copilot。要跟随本章中的示例，请打开工作簿 **SP Python in Excel Example Starter File Chapter 5.xlsm**。然后，打开名为 Transactions 的工作表，其中包含一个销售交易数据集，如图 5-9 所示。Transactions 工作表上的数据由 11 列和 1,500 行组成。

![Transactions 工作表的屏幕截图，显示列 Store ID、Store Name、City、Area m2、No. Sellers、Rental/Month/m2、Analysis Priority、Transaction Date 和 Product。屏幕外还有更多列。同样，显示了 23 行，但还有更多。](img/f05xx009.jpg)

**图 5-9** Transactions 工作表包含你将在本章中使用的数据。

##### 了解 Copilot 的数据要求

在开始使用 Copilot 处理此工作表或任何其他数据集之前，你必须了解，为了从 Copilot 获得最佳效果，你需要确保数据以特定方式格式化。在此示例中，数据位于名为 Transactions 的 Excel 表格中，该表格已设置为 Copilot 的最佳使用状态。

如果你将任何数据范围与 Copilot 一起使用，请确保它满足以下要求，其中许多也是 Excel 表格的属性，正如我们在第 2 章“了解 Excel 中的 Python”中所介绍的：

*   只有一个标题行，任何标题位于列的顶部

*   没有重复的标题，也没有空白标题

*   格式一致的数据

*   没有空行或空列

*   没有分类汇总

*   没有合并单元格

此示例的数据已经是合适的格式，因此你已准备好将其与 Copilot 一起使用。

##### 熟悉 Copilot 窗格

Copilot 窗格是一个 AI 界面，你可以在其中提示 Copilot 帮助你执行分析任务。要熟悉 Copilot 窗格及其使用方法，请通过定位**主页 > Copilot**打开窗格。由于 Copilot in Excel 的最新发展，根据你的 Excel 版本，此时你可能需要采取额外的步骤。可能会有一个下拉菜单，允许你在“聊天”和“应用技能”之间进行选择（参见图 5-10a）。如果你有此选项，必须选择“应用技能”。如果你选择默认值或选择“聊天”，你将无法完成练习。

![图片](img/f05xx0010a.jpg)

**图 5-10a** 在某些版本的 Excel 中，你必须选择“应用技能”。

Copilot 窗格出现，提供几个通用提示按钮以帮助你开始，如图 5-10b 所示。

![显示 Copilot 窗格。顶部有问候语和消息“这里有一些想法可以帮助你开始。”每个建议都出现在一个可点击的按钮上。此示例中的选项是“建议公式列”、“使用数据透视表或图表进行总结”和“使用 Python 获取更深入的分析结果”。](img/f05xx010.jpg)

**图 5-10b** 在 Excel 中打开 Copilot 窗格时，Copilot 会检测任何数据并建议提示。

![Note icon.](img/note.jpg) 注意

当我们在本书的其余部分提到 Excel 中的 Copilot 窗格时，如果图 5-10a 所示的下拉菜单可用，你应该始终选择“应用技能”。



我们将在下一章探讨将 Copilot 与 Python 结合使用的选项。现在，请点击提示 **使用数据透视表或图表进行汇总**。点击此按钮后，Copilot 便开始分析。在它思考时，一个围绕向下箭头的绿色圆圈会旋转，表示结果即将呈现（参见图 5-11）。

![Copilot 窗格已显示。一个绿色圆圈围绕着向下箭头，表示结果正在下方生成。](img/f05xx011.jpg)

**图 5-11** 分析进行时，围绕向下箭头的绿色圆圈会旋转。

![注意图标。](img/note.jpg) 注意

请记住，如果您阅读的是本书的印刷版，您将只能看到黑白文本和图表。但如果您在工作簿中跟随操作（我们强烈建议这样做），您将看到本章中提到的所有颜色。

图 5-12 展示了示例结果，其中 Copilot 为每个产品生成了一个“销售金额总和”数据透视表。

![Copilot 窗格已显示。正在分析的数据范围是 D10:N1510。Copilot 已生成一个按产品汇总的销售金额总和数据透视表，并显示了前五行。](img/f05xx012.jpg)

**图 5-12** Copilot 以表格形式呈现其分析得出的洞察。

![注意图标。](img/note.jpg) 注意

当您生成此示例的结果时，请不要忘记，当您使用 Copilot 或任何其他 AI 平台时，必须检查 AI 生成的数据以确保结果正确。正如我们在本书中反复强调的，您不能假设 AI 生成的响应是正确的。您必须检查生成的任何代码。

![注意图标。](img/note.jpg) 注意

尽管您使用的是与我们生成此处所示结果相同的数据，但您可能会收到不同的洞察。因为您将在未来阅读本书，届时您将使用更好版本的 Copilot，并将获得更好的结果和更多的洞察。

在 Copilot 窗格中显示的数据透视表下方，有一个将数据透视表添加到新工作表的选项。除了显示数据透视表外，Copilot 窗格还包括下方的描述性文本，并提供复制该文本的选项（参见图 5-13）。

![Copilot 窗格已显示。Copilot 描述了数据透视表结果，并提供了复制描述的选项。按钮显示了进一步的提示：使用 Python 获取更深入的分析结果、每个“商店 ID”的“销售金额”占总额的百分比，以及“产品”“冰淇淋”对应的“商店名称”是什么。](img/f05xx013.jpg)

**图 5-13** Copilot 描述分析结果并建议进一步的提示。

![注意图标。](img/note.jpg) 注意

如您所见，Copilot 使用自然语言来描述结果。

如果您点击数据透视表下方出现的 **添加到新工作表** 按钮，一个包含该数据透视表的工作表将被添加到工作簿的末尾。图 5-14 显示了添加到新工作表的数据透视表，以及从 Copilot 提供的结果中复制并粘贴到工作表上的描述。

![显示了一个新的工作表。Copilot 已插入数据透视表结果。描述性文本也显示在数据透视表旁边。](img/f05xx014.jpg)

**图 5-14** Copilot 将数据透视表插入新工作表，描述被手动复制并粘贴到文本框中以供参考。

将此工作表重命名为 **Copilot 窗格提示**，并将其移动到“Transactions”工作表的右侧。现在再次打开“Transactions”工作表，并注意当您选择一个单元格时，会看到 Copilot 图标（参见图 5-15a）。

![显示了“Transactions”工作表的一部分。Copilot 图标（看起来像一条彩虹色的丝带）出现在选中的单元格 D10 旁边。](img/f05xx015.jpg)

**图 5-15a** Copilot 图标显示在活动单元格旁边。

![注意图标。](img/note.jpg) 注意

在撰写本文时，Excel 中的 Copilot 处于过渡期。我们编写本书时确保我们的 Excel 版本是最新的——甚至超前。但印刷截止日期确实意味着从本书完成到出版之间存在时间差。

而 Copilot 已经利用了这一点！单元格内的图标外观已经改变（参见图 5-15b）。

![显示了“Transactions”工作表的一部分。Copilot 图标出现在选中的单元格 D10 旁边。该图标是两颗流星。](img/f05xx015b.jpg)

**图 5-15b** 在您的 Excel 版本中，Copilot 图标可能看起来有所不同。

如果您没有看到该图标，请检查“文件”>“选项”>“Copilot”中的以下设置。如果勾选了“仅对高度相关的建议显示 Copilot 图标”，您可以取消勾选它以更频繁地看到该图标。

点击 **Copilot** 图标，将出现图 5-16 所示的菜单。

![注意图标。](img/note.jpg) 注意

Copilot 菜单是上下文相关的，这意味着它会根据可用数据显示不同的选项。

![显示了“Transactions”工作表的一部分。选中了单元格 D10 旁边的 Copilot 图标，并显示了一个菜单。菜单建议了更多提示：使用 Python 获取更深入的分析结果、建议公式列、建议条件格式、使用数据透视表或图表进行汇总。最后一个菜单选项是“在重新打开此文档前隐藏”。](img/f05xx016.jpg)

**图 5-16** 点击活动单元格旁边的 Copilot 图标会显示一个菜单。

![注意图标。](img/note.jpg) 注意

Copilot 图标很方便，因为它允许您从工作表中运行 Copilot。但是，当不使用 Copilot 时，您可能不想每次选择单元格时都看到 Copilot 图标。因此，如果您不打算继续在该工作表上使用 Copilot，请选择 **在重新打开此文档前隐藏** 菜单选项。

在这种情况下，从 Copilot 菜单中选择 **建议条件格式**。Copilot 窗格出现，显示结果（参见图 5-17）。

![Copilot 窗格已显示。窗格顶部的描述说，对于“Transactions”工作表上 D10:N1510 中的数据，有一些条件格式建议。然后有几个按钮，每个按钮显示一个建议。](img/f05xx017.jpg)

**图 5-17** 从 Copilot 菜单中选择一个提示会打开 Copilot 窗格，结果显示在其中。

Copilot 窗格显示了对“Transactions”工作表上 `D10:N1510` 中数据的一些条件格式建议。每个建议都有一个按钮。在这种情况下，点击 **突出显示“Area m2”列中低于平均值的单元格**。如图 5-18 所示，Copilot 建议应用条件格式规则来突出显示低于平均值的值。它建议使用黄色填充颜色和黑色文本。

![Copilot 窗格已显示。顶部的描述说，对于所选选项，D10:N1510 中的数据有一个条件格式建议。格式建议是黄色填充颜色和黑色文本，并显示了一个示例。有一个“应用”按钮。](img/f05xx018.jpg)

**图 5-18** Copilot 建议一个格式规则并显示示例。

点击 **应用** 按钮，Copilot 将建议的格式应用到“Transactions”工作表中的现有表格，如图 5-19 所示。这是 Copilot 如何在简单任务上为您节省时间的一个绝佳示例。

![显示了“Transactions”工作表。在“Transactions”表格中，“Area m2”列中现在有一些值具有黄色背景。](img/f05xx019.jpg)

**图 5-19** Copilot 将格式应用于现有数据。

您也可以在 Copilot 窗格中输入自己的提示。要了解其工作原理，请输入通用提示 **显示数据洞察**。图 5-20 显示了示例结果。



![Copilot 窗格显示。Copilot 发现了销售额与交易日期之间的关系，并以图表形式呈现结果。](img/f05xx020.jpg)

**图 5-20** Copilot 在被要求提供洞察时会创建图表。

若要更进一步，请选择提示 **Can I see another insight?** 两次，然后选择 **Add all insights to grid**。图 5-21 展示了示例结果。

![注意图标。](img/note.jpg) 注意

同样，请记住，你得到的结果可能与我们的结果不匹配。一方面，你使用的 Copilot 版本可能比我们编写本书时使用的版本更新。此外，即使使用相同版本的 Copilot、相同的数据和相同的提示，当多次询问相同问题时，Copilot 通常也会返回不同的答案。我们将在本章后面更详细地讨论这一点。

![显示 Sheet2 工作表。其中包含响应洞察提示生成的所有图表：两个折线图、一个条形图和一个柱形图。](img/f05xx021.jpg)

**图 5-21** Copilot 可以创建一个包含多个洞察的新工作表。

前三个可视化是数据透视图，你可以自定义它们。要访问其中一个数据透视图的设置，只需单击该图表，设置应会出现在“数据透视图字段”窗格中，如图 5-22 所示。

![显示 Sheet2 工作表。第一个图表是数据透视图，并显示了该数据透视图的“数据透视图字段”窗格。字段窗格可用于更改数据透视图的设置。](img/f05xx022.jpg)

**图 5-22** Copilot 创建的数据透视图可以自定义。

![注意图标。](img/note.jpg) 注意

如果未显示“数据透视图字段”窗格，请选择数据透视图并访问 **PivotChart Analyze** 选项卡。在 **Show** 部分，单击 **Field List** 按钮。

Copilot 创建的第四个图表更简单——一个（相当不寻常的）柱形图，也可以自定义（参见图 5-23）。

![显示 Sheet2 工作表。最后一个图表是柱形图。图表设计选项卡和图表样式选项已打开，表明该图表可以轻松自定义。](img/f05xx023.jpg)

**图 5-23** Copilot 创建的图表可以自定义。

尝试图表上的设置，看看有哪些可能性。完成后，将 Sheet2 重命名为 **Copilot Pane Insights**，并将其移动到工作表 Copilot Pane Prompts 的右侧。

Copilot 窗格还有一些其他选项。例如，你可以单击 + 图标查看图 5-24 所示的菜单。

![显示 Copilot 窗格的一部分。+ 菜单已激活，选项包括 View Prompts、Add an Image 和 Ask an Agent。](img/f05xx024.jpg)

**图 5-24** 你可以单击 + 图标以显示选项菜单。

Copilot 窗格中的“添加图像”菜单选项类似于 Excel 数据选项卡上的“来自图片”下拉菜单（参见图 5-25）。

![显示 Excel 数据选项卡的一部分。“来自图片”下拉菜单显示了“来自文件的图片”和“来自剪贴板的图片”选项。](img/f05xx025.jpg)

**图 5-25** Excel 功能区数据选项卡上的“来自图片”下拉菜单类似于 Copilot 窗格中的“添加图像”菜单选项。

选择“添加图像”时，你可以将图片粘贴到提示框中，或选择另外两个选项之一：从此设备上传或从手机上传（参见图 5-26）。“添加图像”选项目前支持多种文件类型，包括以下格式：

*   .bmp

*   .jpg/jpeg

*   .gif

*   .tiff

*   .ico

*   .png

*   .webp

![显示 Copilot 窗格的一部分，展示了添加图像时可用的选项：从此设备上传和从手机上传。](img/f05xx026.jpg)

**图 5-26** 你可以从设备中选择图像或将其粘贴到 Copilot 提示框中。

Copilot + 菜单上的另一个选项是“询问代理”。当我们在本章前面查看 Copilot Pro 提供的功能时，我们看到 Copilot Studio 可用于构建自定义对话代理。如果你已经在 Copilot Studio 中创建了代理，可以通过单击 **Ask an Agent** 来访问它们。如果你尚未添加任何代理并单击 **Ask an Agent**，你将被带到“应用”对话框，其中显示所有预构建的代理——而不仅仅是适用于 Excel 的代理（参见图 5-27）。

![显示“应用”对话框。“代理”选项卡已打开，显示了一些可供下载的代理。](img/f05xx027.jpg)

**图 5-27** 代理在“应用”对话框中可用。

Copilot 窗格包含更多选项。提示窗口底部有一个 Web 图标（看起来像一个地球），它为你提供了使用 Web 数据的选项（参见图 5-28）。该窗口警告说，如果你打开 Web 内容，某些 Microsoft 365 数据可能会被共享。

![Web 图标提供了一个开关，允许你启用或禁用对 Web 内容的访问。你被警告说，为了满足你的请求，某些 Microsoft 365 数据可能会被共享。](img/f05xx028.jpg)

**图 5-28** 你可以在 Copilot 中启用或禁用 Web 内容。

Copilot 窗格顶部是“切换 Copilot”选项。这允许你在 Copilot 和代理之间切换（参见图 5-29）。如果你单击 **Get Agents**，Copilot 会将你带回“应用”对话框。

![“切换 Copilot”选项显示你可以选择 Copilot 或 Get Agents。](img/f05xx029.jpg)

**图 5-29** “切换 Copilot”允许你使用代理而不是 Copilot。

##### 制定有针对性的提示

既然我们已经了解了 Copilot 窗格中可用的选项，让我们看看如何输入有针对性的提示以提取特定的洞察。从 Copilot 获得你想要的结果是一门艺术。如果你曾经花时间在网上寻找晦涩的信息，你就知道每次得到答案时，你都需要完善你的问题才能获得正确的信息。

正如我们在本章前面讨论自然语言处理时提到的，迭代提示过程通常是获得聊天机器人所需结果的重要组成部分。它还可以帮助你确定哪些关键词可以帮助你更直接地找到答案。通过学习本章和下一章中的示例，你将学习如何使用关键词引导 Copilot 给出你需要的答案，并开始了解如何制定有效的提示。

即使使用有针对性的提示，你也可能发现必须多次询问相同的问题才能获得你想要的结果。Copilot 计算正确答案的方式与你习惯看到的计算机计算答案的方式不同；相反，它使用算法访问其训练过的数据并返回相关的答案。基本上，它找到一个它以前见过的答案。由于 Copilot 是在海量数据上训练的，它的答案会有所不同。（这与两个独立为同一场景提供仪表板的人会产生彼此不同的仪表板并没有太大不同。）因此，当你重复一个提示时，Copilot 用于找到合适答案的过程会有所不同，结果也会有所不同。例如，你可能会收到一个表格或一个图表，或者答案可能全是文本。你可以利用重复相同提示的想法，让 Copilot 生成一系列洞察来回答你的问题。



是时候开始尝试使用提示词，看看 Copilot 的实际表现了。打开 **Transactions** 工作表。在 Copilot 窗格中，输入提示词 **Show the amount only by year and store name in a table**。在这里，你指定了想要查看的数据关系以及希望结果呈现的格式。Copilot 会在 Copilot 窗格中显示结果——在本例中，是一个数据透视表（参见 图 5-30）。

![Copilot 窗格已打开，显示了 Copilot 对 Transactions 表中数据的分析，以及按商店名称汇总的销售额数据表格。交易日期的年份显示在第一列，前两家商店显示在接下来的两列中。有一个总计行。](img/f05xx030new.jpg)

**图 5-30** 通过输入特定的提示词，你可以引导 Copilot 提供符合你要求的输出。

你使用的设备和屏幕设置决定了在 Copilot 窗格中一次能看到多少 Copilot 的回复。对于本例，你可能在 Copilot 窗格中只能看到数据透视表的前两列或三列。你可以滚动查看回复的不同部分。你也可以展开 Copilot 窗格以查看更多回复，但通常无法展开到足以一次看完所有回复的程度。

![注意图标。](img/note.jpg) 注意

请记住，即使你使用的是本书示例所基于的相同数据，你的结果也会与这里显示的不同。一方面，你使用的 Copilot 版本将优于我们用来创建这些示例的版本。此外，正如我们在本章前面所说，即使使用相同版本的 Copilot、相同的数据和相同的提示词，当多次询问相同问题时，Copilot 通常也会返回不同的答案。

请注意，提示词中提到了 *amount* 和 *year*。基于此输入，Copilot 确定它需要访问 Sales Amount 和 Transaction Date 列的数据。

将数据透视表放在新工作表上，使得 Copilot 可以轻松创建和定位数据透视表，而无需进一步交互。但是，如果你想更改数据透视表的位置，可以将其复制并粘贴到新位置，或者从 **PivotTable Analyze** 选项卡中选择 **Move PivotTable** 选项（参见 图 5-31）。

![显示了包含 Copilot 创建的数据透视表的新工作表。数据透视表已被选中，并且数据透视表字段窗格已打开。在 PivotTable Analyze 选项卡上，Move PivotTable 选项被高亮显示。描述为“将数据透视表移动到工作簿中的另一个位置”。](img/f05xx031.jpg)

**图 5-31** 数据透视表可以复制并粘贴到新位置，也可以使用 PivotTable Analyze 选项卡上的 Move PivotTable 选项进行移动。

要查看另一个示例，请在 Transactions 工作表中，在 Copilot 窗格中输入以下提示词：**Show the top 3 products based on amount in a bar chart**。图 5-32 显示了示例结果。

![显示了 Copilot 窗格。Copilot 已计算出每个产品的 Sales Amount 列总和，并创建了一个包含三个柱形的条形图，代表销售额最高的三个产品。](img/f05xx032.jpg)

**图 5-32** Copilot 返回了一个条形图，显示了基于销售额的前三大产品。

你还可以使用 Copilot 向数据中添加其他有用的列。要了解其工作原理，请在 Transactions 工作表的 Copilot 窗格中输入以下提示词：**Add columns for the quarter and year of the date**。图 5-33 在全屏模式下显示了示例结果，因此可以在 Copilot 窗格中查看更多结果。

![显示了 Copilot 窗格。Copilot 已计算出年份和季度的公式。对每一列都给出了解释，并有一个包含两个新列和行值的表格。](img/f05xx033.jpg)

**图 5-33** Copilot 返回了 Year 和 Quarter 列的公式，以及这两个列的值表。

Copilot 生成两个 Excel 公式来创建提示词中指定的列，以及一个值表，该表显示了如果你接受 Copilot 的解决方案，当前工作表中 L 列和 M 列将出现的值。对于 Year 列，它创建了以下公式：

```
=YEAR([@[Transaction Date]])
```

此公式从每笔交易的 Transaction Date 列中提取年份，便于在表格中按日历年份对销售趋势进行分组和分析。

Copilot 为 Quarter 表创建了以下公式：

```
=INT((MONTH([@[Transaction Date]])-1)/3)+1
```

此公式通过将 Transaction Date 列中的月份转换为季度编号（从 1（第一季度）到 4（第四季度）），来确定每笔交易发生的季度。这有助于在表格中按季节性时段对销售和活动进行分组。

如果 Copilot 建议的列看起来正确，你可以选择 **Insert Columns** 选项。图 5-34 显示了对 Transactions 表的示例更改。

![显示了 Transactions 工作表。在 Transaction Date 列的右侧有两列，标题为 Year 和 Quarter。Quarter 列中的公式是在 Copilot 窗格中计算的那个。](img/f05xx034.jpg)

**图 5-34** Copilot 可以使用它计算出的 Excel 公式在表中插入新列。

让我们再考虑一个如何向 Copilot 提示的例子。这次，让我们要求 Copilot 找到一个有助于业务规划的见解。在这种情况下，我们将重点关注如何修改提示词可以让你更接近所需的见解。

在 Transactions 工作表中，在 Copilot 窗格中输入以下提示词：**What insights can you give me about underperforming stores?** 图 5-35 显示了示例结果。

![显示了 Copilot 窗格。Copilot 提供了一个折线图，显示了所有商店按年份划分的总销售额。](img/f05xx035.jpg)

**图 5-35** Copilot 返回了关于哪些年份商店表现不佳的信息。

我们现在可以看到所有商店在哪一年表现不佳，但看不到具体是哪些商店表现不佳。我们需要向 Copilot 提供更多关于我们想看什么的信息。在 Copilot 窗格中输入以下提示词：**What insights can you give me about which stores are underperforming?** Copilot 返回了一个计划，如 图 5-36 所示。

![显示了 Copilot 窗格。Copilot 提供了一个识别表现不佳商店的计划。](img/f05xx036.jpg)

**图 5-36** Copilot 返回了关于如何获取我们所请求见解的信息。

这是完整的计划：

*   **按商店和年份汇总销售额：** Copilot 建议使用一个数据透视表，以 Store Name 和 Year 作为行，以 Sales Amount 的总和作为值。

*   **识别表现不佳者：** Copilot 建议识别以下表现不佳者：

    *   多年来销售额持续较低的商店

    *   销售额逐年下降的商店

    *   销售额显著低于所有商店平均值或中位数的商店

*   **计算每个商店每年总销售额的示例公式：** Copilot 建议添加一个辅助列（如果需要）或使用数据透视表。它推荐使用此公式：

    ```
    =SUMIFS(Transactions[Sales Amount], Transactions[Store Name], [@[Store Name]],
    Transactions[Year], [@Year])
    ```

*   **与平均销售额比较：** Copilot 建议使用以下公式计算每个商店每年的平均销售额：

    ```
    =AVERAGEIFS(Transactions[Sales Amount], Transactions[Year], [@Year])
    ```

*   **标记表现不佳者：** Copilot 建议添加一列，其中包含以下公式，以标记低于平均水平的商店：

    ```
    =IF([@[Total Sales]] < [@[Average Sales]], "Underperforming", "OK")
    ```




图 5-37 展示了 Copilot 对提示的其余响应，其中提供了一些关于如何继续此计划的见解和想法。

![Copilot 窗格已显示。Copilot 提供了关于表现不佳门店的一些基本见解和建议，这些建议以按钮形式列出：显示 2023 年表现不佳门店列表、在图表中可视化表现不佳门店、比较表现不佳门店的销售趋势。](img/f05xx037.jpg)

**图 5-37** Copilot 返回了一些基本见解和进一步的建议。

在这种情况下，下一步是选择 **比较表现不佳门店的销售趋势**。图 5-38 展示了示例结果。

![Copilot 窗格已显示。Copilot 提供了一个折线图，显示了 Wide World Importers 按年份的销售额。图表还包含有关图表和限制的信息：“查询要求提供‘表现不佳门店’的销售趋势，但未指定表现不佳的定义。我假设具有高‘分析优先级’（例如 8 或以上）的门店是表现不佳的。例如，Wide World Importers 的销售额逐年增长：2022 年为 $18,379.60，2023 年为 $20,451.75，2024 年为 $26,129.63。”](img/f05xx038.jpg)

**图 5-38** Copilot 返回了一个图表，显示了 Wide World Importers 门店的表现。

由于 Wide World Importers 已被确定为潜在问题，且 2023 年似乎是表现不佳的一年，我们可以通过提供最终提示来完成与 Copilot 的对话：**给我关于 Wide World Importers 2023 年销售趋势的见解**。图 5-39 展示了示例结果。

![Copilot 窗格已显示。Copilot 提供了一个折线图，显示了 Wide World Importers 在 2023 年按交易日期的销售额。Copilot 指出有六个异常值。](img/f05xx039.jpg)

**图 5-39** Copilot 返回了一个图表，显示了 Wide World Importers 的异常值。

我们将在此停止对 Wide World Importers 命运的探究。正如你在本例中所看到的，你可以多次重复提问并提出新问题，以查看是否能获得更合适的结果。根据你在本节中的所见，你现在应该对如何设计多个提示以聚焦于所需信息有了概念。

![注意图标。](img/note.jpg) 注意

第 6 章，“在 Excel 中将 Copilot 与 Python 结合使用”，将探讨如何将从 Copilot 获取的所有见解和信息整合到一个工作表中。

### 使用 Copilot 协助业务任务

既然你已经了解了如何在 Excel 中使用 Copilot，现在是时候更具体地看看如何使用 Copilot 来协助特定的业务任务了。本节将通过一系列场景，展示可能由各种业务角色执行的任务。正如你将看到的，你可以使用自然语言提示，让你的 AI 助手在你自己执行相同任务所需时间的一小部分内完成复杂分析。

#### 使用 Copilot 为财务报告创建可视化

对于第一个场景，假设你是一名财务经理，需要根据 **Financial** 工作表准备一份月度业绩报告。以下是你可能使用的一个提示：**创建一个折线图，显示过去 12 个月中 Finance 表中的 Amount（金额）和 Expenses（支出）的月度总额**。

![注意图标。](img/note.jpg) 注意

此提示指定了可以找到数据的表格。如果你不指定表格，Copilot 可能会尝试从语言上解释列名。请记住，在提示中更具体有助于你从 Copilot 获得更准确的结果。

图 5-40 展示了示例结果。在这种情况下，Copilot 返回了一个图表，显示了过去 12 个月的金额和支出数据。

![Copilot 窗格已显示。Copilot 提供了一个折线图，显示了两条线——一条代表金额，一条代表支出，时间跨度为过去 12 个月。](img/f05xx040.jpg)

**图 5-40** Copilot 返回了一个图表，显示了过去 12 个月的金额和支出数据。

然而，Copilot 窗格中的图表缺少很多细节。如果你点击 **添加到新工作表**，Copilot 会将信息添加到一个新工作表中，该工作表在数据透视表旁边显示数据透视图（参见图 5-41）。多亏了 Copilot，你现在有了报告的关键可视化，你可以使用公司模板对其进行格式化。

![Copilot 创建了一个折线图，显示了金额总和与支出总和两条线。图表左侧是一个数据透视表，包含金额总和和支出总和列，以及 2024 年每个月的值。](img/f05xx041new.jpg)

**图 5-41** 一个包含金额总和和支出总和折线的数据透视图已在新工作表中创建，同时附带了底层的数据透视表。

如果你将 Copilot 创建的图表添加到新工作表，然后决定不使用它，只需删除新工作表即可。

#### 使用 Copilot 跟踪项目

现在假设你是一名项目经理。你正在管理多个营销活动，需要根据 **Project** 工作表的数据获取当前情况的概览。你可以使用此提示：**按团队总结项目状态，突出显示已过截止日期的任务**。

图 5-42 展示了示例结果。在这种情况下，Copilot 返回了一个条形图，显示了 IT、销售和运营团队已过截止日期的任务数量。

![Copilot 窗格已显示。Copilot 提供了一个条形图，条形标签为 IT、销售和运营，每个条形的长度表示延迟任务的数量。](img/f05xx041.jpg)

**图 5-42** Copilot 返回了一个条形图，按团队显示已过截止日期的任务数量。

根据 Copilot 的结果，你可能会调查运营团队为何陷入困境，并考虑诸如重新分配资源等解决方案。

#### 使用 Copilot 进行决策

在这个例子中，假设你是一名分析师，必须使用 **Financial** 工作表中的数据评估产品在各销售区域的表现。你可以使用此提示：**在柱状图中显示 2023 年每个门店 ID 按销售额排名前 5 的产品**。图 5-43 展示了一些示例结果。在这种情况下，Copilot 提供了一个柱状图，显示了按数量排名前五产品的五色条形簇。

![Copilot 窗格已显示。Copilot 提供了一个柱状图，显示了五色条形簇。描述总结了部分结果。](img/f05xx042.jpg)

**图 5-43** Copilot 返回了一个图表，显示了按数量排名前五的产品。

同样，Copilot 窗格中的图表仅显示了部分细节。如果你点击 **添加到新工作表**，Copilot 会将信息添加到一个新工作表中，该工作表在数据透视表下方显示数据透视图（参见图 5-44）。

![Copilot 创建的新工作表完整显示了柱状图，包含标签和图例。数据透视图底层的数据透视表也已显示。](img/f05xx043.jpg)

**图 5-44** 当 Copilot 结果添加到新工作表时，会显示更多细节。

### 总结

本章介绍了 AI 作为智能助手的潜力。了解 AI 的发展历程有助于你理解创建我们今天使用的聊天机器人所涉及的算法和训练。微软已投入时间和资金来提升 Microsoft 365 生态系统的 AI 能力。




尽管本书聚焦于 Excel，但 Copilot 能在所有 Microsoft 365 应用中提供节省时间的帮助，你应该善用这些辅助功能。在 Excel 中，Copilot 可通过“开始”选项卡或选中任意单元格（通过 Copilot 图标）来调用。你可以使用 Copilot 来协助创建公式并提供数据洞察。你可能需要多次向 Copilot 发出提示才能获得所需结果，随着使用次数增加，你将发现获取所需信息的最佳提示语。同时必须核查所有返回结果，因为其准确性无法保证。

本章展示了多个通过 Copilot 增强 Excel 使用体验的案例。下一步是结合 Python in Excel 与 Copilot，在 Excel 中执行更深入的数据分析。通过自然语言提示与 Copilot 交互，你可以创建复杂的 Python 分析模型和富有洞察力的可视化图表。你无需亲自编写 Python 代码，但可以运用 Python in Excel 技能来定制和验证代码，确保结果符合业务需求。掌握 Python in Excel 的使用方法、通用 AI 技术以及 Copilot 的专项应用，将使你能够深度挖掘 Excel 数据，生成企业所需的关键信息。

## 第六章：在 Excel 中结合使用 Copilot 与 Python

**本章你将：**

*   了解 Python in Excel 与 Copilot 如何协同工作

*   探索 Copilot 高级分析功能

*   在预测案例中运用 Copilot 高级分析

*   以 Copilot 为助手创建简易仪表板

![注意图标](img/note.jpg) 注意

要跟随本章示例操作，必须下载本书配套资源文件。若尚未获取，请访问 *[`www.sumproduct.com/python-in-excel-book-resources`](https://www.sumproduct.com/python-in-excel-book-resources)* 并将文件下载至与 Python in Excel 许可证关联的文件夹。本章将从打开工作簿 `SP Python in Excel Example Starter File Chapter 6.xlsm` 开始。

### Python in Excel 与 Copilot 的融合

你已深入了解 Python in Excel 和 Microsoft Copilot——这两个直到近期才加入 Excel 的重要功能。如今，你可以将它们结合使用，以前所未有的便捷与强大方式开展数据分析。

Python 是数据分析的理想工具，因为分析所需的大量代码已封装在免费库中。在第 3 章“使用 Python 库”中，你已探索了预装和推荐库的部分功能。Python 的另一个关键特性是可扩展性，它能轻松处理大规模数据集。

在 Python in Excel 发布前，分析师已开始创建并共享能将 Python 与 Excel 数据结合使用的应用程序。如前几章所述，许多企业将 Python in Excel（在 Excel 中原生支持 Python）视为更安全地运用 Python 能力的方式。要驾驭这种力量，分析师必须掌握 Python in Excel 的使用方法。在第 2 章“认识 Python in Excel”中，你已接触基础 Python 知识，但要进行详细数据分析和广泛可视化，需要更高级的 Python 技能。Copilot 正是助你进阶的理想助手。

如你所知，Microsoft Copilot 借鉴了通用聊天机器人 ChatGPT 的元素，但专为 Microsoft 365 用户设计。Copilot Pro 附加组件（或企业版计划的 Microsoft 365 Copilot）包含一套嵌入各 Microsoft Office 365 应用并量身定制的 AI 助手。例如在 Excel 中，Copilot 可协助处理 Excel 公式。在第 5 章“AI 与 Copilot 简介”中，你已看到 Copilot 在 Excel 中如何通过简单自然语言提示创建公式、设置工作簿格式等常见业务场景的应用示例。正如你在更具体的数据分析任务中所见，有时这意味着需要与 Copilot 进行多轮对话，而非单次提示，并且必须始终核查 Copilot 结果的准确性。Copilot 能帮助你快速进行趋势分析并生成富有洞察力的可视化图表。

虽然其他 AI 界面也能协助生成 Python 代码，但 Copilot 专为使用 Python in Excel 解决数据分析挑战而设计。本章将探索 Copilot 高级分析功能，展示其如何在不编写 Python 代码的情况下协助完成详细数据分析。本章虽未涵盖 Copilot 的全部功能，但通过示例展示了交互流程，以及如何通过 Copilot 与 Python in Excel 协作生成实用结果。

### 使用 Copilot 与 Python in Excel 执行高级分析

当在 Excel 中使用 Copilot 时，其解决方案基于 Excel 函数和可视化功能；本章中我们称之为“标准 Copilot”。如今 Copilot 已与 Python in Excel 集成，可通过 Python 代码分析数据并提供洞察；本章中我们称之为“Copilot 高级分析”。那些曾帮助你创建数据透视图的自然语言提示，现在可用于访问 Python in Excel 预装的 Python 库及其他经过训练的库。这位得力的 Excel 专家如今也成为了 Python 专家！你可以用自然语言描述需要执行的 Python 分析，Copilot 将通过高级分析生成 Python 代码，为你提供洞察并解释每个步骤。

要使用 Copilot 高级分析，你需要具备一定的 Python 知识。正如你在第 5 章所学，Copilot 可能出错，你需要掌握足够的 Python 基础来识别问题。凭借你的 Python 知识，加上 Copilot 的辅助，你将很快掌握更多可用于复杂数据分析的 Python 函数。

在进入新案例前，让我们使用包含第 5 章数据的工作簿 `SP Python in Excel Example Starter File Chapter 6.xlsm` 来体验 Copilot 高级分析。打开 `Transactions` 工作表，然后通过 Copilot 按钮下方的下拉菜单打开 Copilot App Skills 窗格。

图 6-1 展示了 Copilot App Skills 窗格及你在第 5 章处理过的交易数据。该窗格基于交易数据显示了多个提示建议按钮。

![交易工作表已打开，显示交易数据表格。Copilot 窗格也已打开，提供了与交易表数据相关的多个提示建议按钮。](img/f06xx001.jpg)

**图 6-1** 交易数据

如图 6-1 所示，Copilot 给出的提示之一是 `Get Deeper Analysis Results Using Python`。虽然没有按钮明确标注“Copilot 高级分析”，但当你输入或选择包含 Copilot 识别为 Python 功能相关关键词（最明显的是“Python”）的提示时，Copilot 将建议使用高级分析继续操作。为直观展示此功能，请点击建议提示 `Get Deeper Analysis Results Using Python`。Copilot 将响应并提供使用高级分析的选项（参见图 6-2）。



![Copilot 窗格已显示。顶部有一条警告，提示 AI 生成的内容可能不准确。随后 Copilot 提供使用高级分析的选项。共有三个步骤：Copilot 将创建一个新工作表、创建 Python 公式并将其插入工作簿，以及通过多条消息回复提示。在问题“准备开始了吗？”下方有两个按钮：`开始`和`使用深度思考开始`。](img/f06xx002.jpg)

**图 6-2** Copilot 提供使用高级分析的选项并描述该过程。

如图 6-2 所示，Copilot 窗格表示它将通过三个步骤进行高级分析：

1.  它将创建一个新工作表。

2.  它将创建 Python 公式并将其插入工作簿。

3.  它将通过多条消息回复提示。

在问题“准备开始了吗？”下方有两个按钮：`开始`和`使用深度思考开始`。`开始`触发默认的对话模式，即快速模式。`使用深度思考开始`触发另一种对话模式，即深度思考模式。Microsoft 设计 Copilot 以支持三种不同的对话模式：

*   **快速：** 要使用快速模式，请在提供高级分析的 Copilot 窗格中单击`开始`按钮（参见图 6-2）。此模式非常适合快速交互，您所寻求的响应是直接明了的。

*   **深度思考：** 在深度思考模式下，Copilot 需要更长时间来考虑分析，因为它使用了高级推理模型；响应可能需要长达 30 秒。此模式最适合需要更周全响应的复杂示例。当通过 `https://copilot.microsoft.com` 访问 Copilot 时，您也可以使用深度思考模式，但您的提示的处理优先级低于 Copilot Pro 用户创建的提示。深度思考模式在所有受支持的 Copilot 区域和语言中均可用。

*   **深度研究：** 此模式目前仅适用于 Copilot Pro。响应时间在 3 到 6 分钟之间，因为该模型被编程用于研究问题并返回详细响应。目前仅支持选择美式英语作为语言。

一旦您选择了一种对话模式，它将保持活动状态，除非您将其禁用。

稍后，我们将更仔细地了解快速和深度思考对话模式的工作原理，但首先让我们看看一些从 Copilot 高级分析中获得最佳结果的想法。

### 从 Copilot 高级分析中获得最佳结果

在第 5 章中，我们讨论了自然语言处理算法使用的技术。正如第 5 章中也讨论的那样，当您为 Copilot 编写提示时，您可以使用多种技术来帮助 AI 解析您的输入并提供有用的结果：

*   **使用步骤：** 您会注意到 Copilot 在解释结果时使用了步骤。您在创建提示时也可以使用相同的方法。您不必输入一个长句子。实际上，连续提出几个相关问题以细化结果通常效果更好。

*   **具体明确：** Copilot 可以使用 Python 生成各种见解和图表。为了帮助它理解您想要的方向，您必须具体明确。例如，如果您需要关注表现不佳的部门，那么提示 Copilot 提供销售趋势可能不会产生您想要的结果。要求 Copilot 关注 2024 年各部门的销售业绩将是一个更好的选择。

*   **为 Copilot 提供上下文：** 为了引导 Copilot，提供一些相关的背景信息以帮助其专注于您需要分析的数据非常重要。例如，提供表名和列名将确保分析相关数据。您还可以使用生成 Python 代码时创建的变量名来关注初始结果并产生更有针对性的见解。

*   **迭代：** 正如您在使用标准 Copilot 生成 Excel 代码时所看到的，您可以使用建议的提示或创建自己的提示来深入研究 Copilot 在执行高级分析时创建的 Python 见解。

*   **使用建议的提示：** 建议的提示可以帮助您了解当 Copilot 使用 Python 提供高级分析时可能产生的见解类型。

### 使用 Copilot 高级分析的快速模式

输入提示或选择提示建议后，Copilot 会为您提供通过选择`开始高级分析`或输入新消息来继续进行高级分析的选项。在这种情况下，单击**开始高级分析**，Copilot 会显示熟悉的旋转绿色圆圈围绕向下箭头，表示结果即将出现（参见图 6-3）。

![注意图标。](img/note.jpg) 注意

请记住，如果您阅读的是本书的印刷版，您将只能看到黑白文本和图形。但如果您在工作簿中操作（我们强烈推荐），您将看到本章中提到的所有颜色。

![Copilot 窗格已显示。显示了“开始高级分析”选项，绿色箭头周围有一个旋转的圆圈，表示该过程正在进行中。](img/f06xx003.jpg)

**图 6-3** 高级分析过程需要几秒钟完成。

图 6-4 显示了示例结果。

![显示了新工作表 Analysis1。它在单元格 A6 中包含一个 DataFrame，并显示了该 DataFrame 中数据的预览。Copilot 窗格也已显示。显示了回复“这是我正在加载到 A6 中以运行分析的内容”，并且 DataFrame 中的数据以表格形式显示。](img/f06xx004.jpg)

**图 6-4** 高级分析过程已添加了一个包含 DataFrame 的新工作表。

发生了一些事情。一个名为 `Analysis1` 的新工作表已添加到工作簿的末尾。在标题“分析工作表”下，第一部分标题为“从交易 [表]、交易 [工作表] 加载数据”。单元格 `A6` 是一个 Python 单元格，包含 DataFrame `Transactions_df`。

Copilot 窗格指示了在单元格 `A6` 中加载的内容。您可以单击 Copilot 窗格中的 `A6` 超链接跳转到网格中的 `A6`。您也可以单击`显示分析`以查看已创建的 Python 代码。在这种情况下，单击**显示分析**。图 6-5 显示了您可能在 Copilot 窗格中看到的示例代码。代码的第一行是注释，第二行创建了一个 DataFrame。

![Copilot 窗格已显示。一个标题为 Python 的框显示了两行 Python 代码。第一行是注释，第二行创建了一个 DataFrame。](img/f06xx005.jpg)

**图 6-5** 为单元格 `A6` 生成的 Python 代码

在图 6-5 所示的窗口中，单击**显示说明**以获取 Copilot 的代码描述。图 6-6 显示了示例结果。在此图中，Copilot 窗格已展开，以完整显示 Python 代码和描述。

![Copilot 窗格已显示。一个标题为 Python 的框显示了两行 Python 代码。第一行是注释，第二行创建了一个 DataFrame。描述为“该代码从交易、交易中加载数据”。](img/f06xx006.jpg)

**图 6-6** Copilot 窗格现在解释了为单元格 `A6` 生成的 Python 代码的功能。



在这个简单的示例中，Copilot 已将原始数据提取到新工作表上的一个 DataFrame 中，因此，如果你对 DataFrame 中的数据进行任何更改，原始数据不会受到影响。Copilot 尚未执行任何实际分析，因为需要更多信息。图 6-7 显示，在响应结束时，Copilot 提供了两个建议按钮，指出了它认为分析接下来可以采取的方向：显示每个产品随时间变化的销售趋势和按总销售额识别表现最佳的商店。它还为你提供了停止高级分析的选项。

![Copilot 窗格已显示。Copilot 正在请求关于分析哪个方面的信息，并建议了销售趋势、产品表现和商店比较。显示了两个建议按钮：显示每个产品随时间变化的销售趋势和按总销售额识别表现最佳的商店。还有一个停止高级分析选项。](img/f06xx007.jpg)

**图 6-7** Copilot 请求更多信息以确定分析方向。

要获取销售趋势，请点击**显示每个产品随时间变化的销售趋势**。图 6-8 显示了示例结果，表明 Copilot 对该提示没有取得任何成功——尽管是它自己建议的这个提示。在这种情况下，你可以尝试第二次使用相同的提示。

![Copilot 窗格已显示。建议的提示“显示每个产品随时间变化的销售趋势”已被使用，但响应是“我在处理此请求时遇到问题。尝试新的提示或查看建议的提示以获取灵感。”](img/f06xx008.jpg)

**图 6-8** Copilot 有时无法提供结果。

再次点击**显示每个产品随时间变化的销售趋势**。图 6-9 显示，第二次尝试使用此提示的结果更为成功。

![显示了 Analysis1 工作表。有一个新的部分标题“绘制每个产品的月度销售趋势”。单元格 A24 中出现了一个 Python 图像，其下方出现了一个折线图的浮动图像。Copilot 窗格提供了对该过程的描述。](img/f06xx009.jpg)

**图 6-9** 当你重复相同的提示时，Copilot 会生成一个可视化图表。

![注意图标。](img/note.jpg) 注意

请记住，有时你必须以不同的方式提问，有时你只需要再次提出相同的问题。使用生成式 AI，你通常不会得到两次相同的答案。

图 6-9 显示了 Copilot 对其在此情况下使用的过程的描述：

*要分析每个产品随时间变化的销售趋势，将按日期或合适的时间段（如月份或季度）汇总每个产品的总销售额。这将允许可视化每个产品的销售额随时间的变化情况。将为每个产品创建一个折线图，以清晰地显示这些趋势。*

Copilot 在单元格 `A24` 中创建了 Python 代码，你可以通过打开 Python 编辑器来查看（参见图 6-10）。

![注意图标。](img/note.jpg) 注意

请记住，你可以通过点击“公式”选项卡中 Python 部分的“编辑器”来访问 Python 编辑器。

![显示了单元格 A24 的 Python 编辑器窗格。创建折线图的 Python 代码包含 18 行代码。](img/f06xx010.jpg)

**图 6-10** 你可以使用 Python 编辑器查看 Copilot 生成的 Python 代码。

虽然在 Copilot 窗格中更容易看到流程，但 Python 编辑器在查看大段代码时更为方便，就像本例中的这段代码：

```python
#Plot monthly sales trends for each product
plt.rcParams['font.family'] = ['Meiryo','Batang','TH SarabunPSK','SimHei','DejaVu Sans']
# Convert Transaction Date to month for trend analysis
df = Transactions_df.copy()
df['Month'] = df['Transaction Date'].dt.to_period('M').dt.to_timestamp()
# Aggregate sales by product and month
sales_trend = df.groupby(['Month', 'Product'])['Sales Amount'].sum().reset_index()
# Plot sales trends for each product
plt.figure(figsize=(12,6))
for product in sales_trend['Product'].unique():
    product_data = sales_trend[sales_trend['Product'] == product]
    plt.plot(product_data['Month'], product_data['Sales Amount'], label=product)
plt.xlabel('Month')
plt.ylabel('Total Sales Amount')
plt.title('Monthly Sales Trends by Product')
plt.legend(title='Product', bbox_to_anchor=(1.05, 1), loc='upper left')
plt.tight_layout()
plt.show()
```

在这段代码中，使用了 Matplotlib 库中的函数来创建图表。第一个注释作为整个代码块的标题。第二行代码更改了运行时配置（`rc`）以选择字体。其余部分由注释行描述，每行都以井号（`#`）开头。你可能从第 3 章中创建自己的图表时认出了这段代码中的一些语法。

回顾 Copilot 生成的 Python 代码是有价值的，原因有三：

*   你需要确保没有任何地方看起来不正确。

*   你可能想要自定义它。

*   你可以从中学习并扩展你的 Python 词汇量。

![注意图标。](img/note.jpg) 注意

本章我们不会逐步讲解 Copilot 生成的所有 Python 代码，尽管我们确实指出了有趣的特性。主要目的是了解你可以通过 Excel 中的 Copilot 和 Python 访问的分析。

让我们更仔细地看看本例中 Copilot 生成的可视化图表（参见图 6-11）。

![显示了 Analysis1 工作表的一部分。一个彩色的折线图显示了每个产品的月度销售趋势。有六条线，可以看到一些值得关注的峰值。](img/f06xx011.jpg)

**图 6-11** 显示每个产品月度销售趋势的 Python 图表

Copilot 窗格在其响应中显示了此图像的较小版本（参见图 6-12）。

![Copilot 窗格已打开。顶部是图表的较小版本，其下方是对图表可能如何解释的说明。Copilot 建议了进一步关注的领域，例如特定产品或时间段，或跨城市或商店的趋势比较。](img/f06xx012.jpg)

**图 6-12** Copilot 在其响应中显示了图表的小版本。

Copilot 将结果输出到分析工作表。如图 6-12 所示，你可以点击“将结果添加到新工作表”来创建一个包含所选见解的新工作表。然后，你可以将其他见解复制到新工作表，并从 Copilot 生成的信息中快速创建一个仪表板。

![注意图标。](img/note.jpg) 注意

复制见解时，请记住计算顺序。如果你将图表从分析工作簿复制到工作簿中的现有工作表，该图表可能依赖于分析工作表中的一个或多个 DataFrame。你必须确保分析工作表被移动到你将图表复制到的工作表的左侧。你可以尝试使用本章中的示例来创建自己的仪表板，以熟悉该过程。

#### 使用 Copilot 高级分析的“深入思考”模式

回想一下，当你第一次选择使用高级分析时，Copilot 窗格为你提供了两个选项：开始和使用“深入思考”开始（参见图 6-13）。

![Copilot 窗格已打开。有关于高级分析如何工作的描述。在可见窗格的底部有两个按钮：开始和使用“深入思考”开始。](img/f06xx013.jpg)

**图 6-13** 当你的提示指定 Python 时，你可以使用快速模式或“深入思考”模式的高级分析。



既然你已经了解了点击“开始”使用快速模式时会发生什么，现在让我们来看看如何使用“深入思考”模式。在**交易**工作表打开的情况下，转到**Copilot**窗格。选择建议的提示**使用 Python 获取更深入的分析结果**，当 Copilot 提出使用高级分析时，点击**使用深入思考开始**。

正如你已经知道的，你的结果可能与这里讨论的不同。在我们的结果中，Copilot 提供了一个七步计划，并在一个名为`Analysis2`的新工作表中显示了结果，该工作表包含 16 个 Python 单元格。你可以在工作簿`SP Python in Excel 示例完成文件第 6 章.xlsm`的`交易深度分析`工作表上查看示例结果。Copilot 用于创建 Python 代码的计划在响应的开头进行了总结：

1.  数据质量与预处理：

    *   通过检查缺失或不一致的值来验证数据集的完整性。

    *   如果需要，将`交易日期`转换为日期时间格式，并创建额外的基于时间的列（例如，`月份`、`周`）。

    *   验证数值和分类特征的数据类型。

2.  探索性数据分析（EDA）：

    *   汇总统计：计算数值列（如`销售额`、`销售数量`、`面积（平方米）`和`每月每平方米租金`）的均值、中位数和四分位数。

    *   分布分析：绘制关键数值变量的直方图或密度图。

    *   类别计数：获取分类变量（如`产品`、`城市`和`商店名称`）的计数。

3.  时间序列分析：

    *   按产品重现并扩展月度销售趋势，并汇总整体销售趋势。

    *   通过按`年份`/`季度`/`月份`分组来识别季节性模式。

    *   执行移动平均平滑以突出随时间变化的趋势。

4.  比较分析：

    *   按`城市`和`产品`对数据进行分组，以比较不同区域的表现。

    *   使用聚合分析商店特征（`面积（平方米）`、`销售人员数量`和`每月每平方米租金`）对`销售额`的影响。

5.  相关性与回归分析：

    *   计算相关矩阵以检查数值变量之间的关系。

    *   考虑运行简单回归或多元回归，以了解商店特征对`销售额`的影响。

6.  高级洞察：

    *   异常值检测：识别异常交易或表现指标显著不同的商店。

    *   细分：根据销售表现和商店属性对商店进行聚类，以识别细分市场。

    *   趋势分解：如果需要时间序列建模，分解销售序列以检查季节性、趋势和残差成分。

7.  报告与可视化：

    *   用图表和表格总结发现，以突出更深入分析的关键洞察。

    *   确保整个数据集（所有 1500 行）都用于计算，以避免数据预览带来的偏差。

Copilot 总结道：“一旦这些步骤在 Python 中实现，它们将提供关于时间表现趋势和商店特征对销售表现影响的全面见解。”

这是一个令人印象深刻的计划。如果你是第一次查看数据集，使用来自深入思考模式的这样一个计划将是获取数据概览并发现任何问题的好方法。然而，如果你正在寻找几个关键的可视化来添加到仪表板，你可能会选择使用快速对话模式。

在这个例子中，我们不会详细介绍所有 16 个 Python 单元格，但让我们考虑第一个单元格`A6`。在与单元格`A6`相关的描述中，Copilot 将创建单元格`A6`中 Python 代码的步骤描述如下：“第一步是评估数据质量并执行预处理。这包括检查缺失或不一致的值、验证数据类型，并确保`交易日期`格式正确。”

图 6-14 显示了 Python 编辑器中单元格`A6`的 Python 代码。

![Python 编辑器窗格显示单元格 A6。此单元格中的 Python 代码检查交易工作表上的数据质量。代码块包含解释代码块各个部分的注释。](img/f06xx014.jpg)

**图 6-14** 深入思考模式下的 Copilot 高级分析已开始分析可用数据以检查其质量。

这是出现在 Copilot 窗格中单元格`A6`的完整 Python 代码块：

```
#Check for missing values, data types, and unique counts in key columns
# Step 1: Data Quality & Preprocessing
# Check for missing values and data types
missing_values = Transactions_df.isnull().sum()
data_types = Transactions_df.dtypes
# Check for unique values in categorical columns
unique_products = Transactions_df['Product'].nunique()
unique_cities = Transactions_df['City'].nunique()
unique_stores = Transactions_df['Store Name'].nunique()
# Ensure Transaction Date is datetime
Transactions_df['Transaction Date'] = pd.to_datetime(Transactions_df['Transaction Date'],
errors='coerce')
# Output summary
pd.DataFrame({
    'Missing Values': missing_values,
    'Data Type': data_types
})
```

![注意图标。](img/note.jpg) 注意

在本章中，我们为每个示例提供了完整的代码块供你参考。有时，我们会指出一些特性，以帮助你更熟悉 Python 代码的构建方式。根据你阅读的书籍格式，你可能能够将完整的代码块复制并粘贴到工作簿的单元格中。无论如何，代码可以在工作簿`SP Python in Excel 示例完成文件第 6 章.xlsm`中找到。我们建议你尝试这些代码，并通过更改参数进行实验。

单元格`A6`中的代码注释反映了 Copilot 响应中完整计划的步骤 1 的描述。单元格`A6`中的第一行 Python 代码向你提供了有关数据质量的信息。如果你不熟悉该数据集，这将非常有帮助。此外，你可以从这个代码块中学到一些 Python 代码知识。例如，你可以看到可以使用`nunique()`来检查分类列中的值，以确保没有意外的重复项。

此质量检查的结果显示在 DataFrame 预览中。图 6-15 显示了单元格`A6`中的代码从单元格`F9`溢出的结果，以便在 Excel 值视图中显示结果并包含所有行。如果你有一个更大的数据集，你可以将此步骤的结果放在一个新工作表上。

![显示了 Analysis2 工作表。单元格 A6 的预览显示了前五列和后五列是否有任何值缺失。所有列的结果显示从单元格 F9 溢出。](img/f06xx015.jpg)

**图 6-15** 深入思考模式下的 Copilot 高级分析已开始分析可用数据以检查其质量。

![注意图标。](img/note.jpg) 注意

如果你在 Excel 中使用自动计算模式，添加单元格将导致其他 Python 单元格重新计算，这将花费一些时间。然而，额外的时间通常是值得的，因为向工作表添加单元格可以帮助你解释结果并决定如何进行。

你可能会发现 Copilot 的一些洞察对你的数据不是特别有用。例如，在图 6-16 所示的示例结果中，有一个`销售额`异常值检测部分，没有发现任何异常值。虽然这提供了信息，但用陈述而不是空表格来表达会更好。

![显示了 Analysis2 工作表的一部分。单元格 A216 的预览显示了一个 DataFrame，在标题下没有行。](img/f06xx016.jpg)

**图 6-16** 深入思考模式下的 Copilot 高级分析有时会返回没有行的 DataFrame。




“深入思考”模式会建议一些对仪表板有价值的可视化内容。例如，在图 6-17 所示的`Analysis2`工作表结果中，单元格`A74`里，Copilot 已生成了用于创建图表的 Python 代码，该图表展示了带有移动平均线的月度销售总体趋势。如图所示，Copilot 将浮动图像显示在单元格`A74`下方。

![图中展示了 Analysis2 工作表的一部分。单元格 A74 包含一个 Python 图像和一个折线图的浮动图像，其中实线代表月度销售额，虚线代表三个月移动平均线。](img/f06xx017.jpg)

**图 6-17** Copilot 高级分析的“深入思考”模式可以生成有用的图表。

我们在第 3 章中探讨了如何使用`pandas`创建移动平均线，本示例中的 Python 代码使用了类似的功能。我们可以使用 Python 编辑器来查看单元格`A74`中的 Python 代码（参见图 6-18）。一个快速找到此单元格的方法是，在 Python 编辑器顶部选择筛选器`Selected Python Cells`，以仅查看当前在工作表或工作簿中选中的单元格。这个技巧在包含大量 Python 单元格的工作簿或工作表中尤其有用。

![Python 编辑器窗格显示了单元格 A74 中的代码，该代码创建了一个带有移动平均线的月度销售总体趋势图。此 Python 代码为代码块的每个部分都包含了注释。](img/f06xx018.jpg)

**图 6-18** 在高级分析的“深入思考”模式下，Copilot 创建了此 Python 代码以生成移动平均线图。

以下是 Python 编辑器中单元格`A74`显示的 Python 代码块：

```
#Overall monthly sales trend with moving average
#Time series analysis: Monthly and overall sales trends with moving average
plt.rcParams['font.family'] = ['Meiryo','Batang','TH SarabunPSK','SimHei','DejaVu Sans']
df = Transactions_df.copy()
df['Month'] = df['Transaction Date'].dt.to_period('M').dt.to_timestamp()
# Aggregate monthly sales
monthly_sales = df.groupby('Month')['Sales Amount'].sum().reset_index()
# Calculate 3-month moving average
monthly_sales['Sales_MA_3'] = monthly_sales['Sales Amount'].rolling(window=3, min_periods=1).mean()
# Plot overall monthly sales and moving average
fig, ax = plt.subplots(figsize=(12,6))
ax.plot(monthly_sales['Month'], monthly_sales['Sales Amount'], label='Monthly Sales', marker='o')
ax.plot(monthly_sales['Month'], monthly_sales['Sales_MA_3'], label='3-Month Moving Average',
linestyle='--', color='red')
ax.set_xlabel('Month')
ax.set_ylabel('Total Sales Amount')
ax.set_title('Overall Monthly Sales Trend with Moving Average')
ax.legend()
plt.tight_layout()
plt.show()
```

三个月移动平均线的计算与你在第 3 章中执行的移动平均线计算类似。它看起来像这样：

```
monthly_sales['Sales_MA_3'] = monthly_sales['Sales Amount'].rolling(window=3, min_periods=1).mean()
```

Copilot 使用 Matplotlib 的`subplots`功能，在单个图表中绘制了月度销售额（`'Sales Amount'`）和三个月移动平均线（`'Sales_MA_3'`）。

有时你需要修改 Copilot 生成的 Python 单元格或添加新单元格来显示结果。例如，图 6-19 显示单元格`A94`包含一个 Python 元组，在其下方的预览中有两个 DataFrame，尽管结果无法完全显示。

![Python 编辑器窗格显示单元格 A94。Python 代码为每个步骤都包含了注释。最后一步是“显示两个表格以供审查”，但它们无法在一个单元格中同时显示。](img/f06xx019.jpg)

**图 6-19** Copilot 高级分析的“深入思考”模式有时会返回无法完全显示的结果。

你可能还记得第 2 章的内容，*元组*是一个不可更改的静态列表。在此示例中，单元格`A94`包含一个 Python 元组，它是一个 DataFrame 列表。问题在于，我们无法在一个单元格中看到两个 DataFrame 的 Excel 值。要查看结果，我们可以添加更多 Python 单元格来分别显示每个 DataFrame，或者我们可以创建当前单元格的副本，修改原始单元格以计算第一个 DataFrame，并修改副本以显示第二个 DataFrame。如何处理此问题取决于你打算如何使用结果。在此示例中，我们将采用第二种方法。让我们在 Python 编辑器中查看单元格`A94`的代码（参见图 6-20）。

![Python 编辑器显示单元格 A94。Python 的最后一行生成了一个包含两个 DataFrame 的元组，结果无法完全显示。](img/f06xx020.jpg)

**图 6-20** 此示例中的结果是一个元组，无法完全显示。

以下是 Python 编辑器中单元格`A94`显示的 Python 代码块：

```
#Seasonal sales patterns by Year, Quarter, and Month
#Seasonal pattern analysis: Group by Year, Quarter, and Month
# Group sales by Year, Quarter, and Month
seasonal_sales = df.groupby(['Year', 'Quarter', 'Month'])['Sales Amount'].sum().reset_index()
# Pivot for easier comparison
quarterly_pivot = seasonal_sales.pivot_table(index=['Year', 'Quarter'], values='Sales Amount',
aggfunc='sum')
monthly_pivot = seasonal_sales.pivot_table(index=['Year', 'Month'], values='Sales Amount',
aggfunc='sum')
# Show both tables for review
quarterly_pivot.head(), monthly_pivot.head()
```

此 Python 代码首先按年、季度和月对销售额进行分组。然后创建两个透视表，一个显示按年和季度分组，另一个显示按年和月分组。最后一行尝试在一个单元格中显示两个透视表。这在其他 Python 平台中可能有效，但 Excel 无法在一个单元格中显示两个表格。要查看两个表格，我们将使用两个单元格。由于没有足够的空间从单元格`A94`溢出 Excel 值，我们需要将`A94`复制两次。让我们将其复制一次到单元格`G94`，再复制一次到单元格`K94`。在单元格`G94`中，我们可以修改 Python 代码，移除对月度计算的引用，仅显示`quarterly_pivot.head()`。最终代码如下：

```
#Seasonal sales patterns by Year and Quarter
#Seasonal pattern analysis: Group by Year and Quarter
# Group sales by Year and Quarter
seasonal_sales = df.groupby(['Year', 'Quarter'])['Sales Amount'].sum().reset_index()
# Pivot for easier comparison
quarterly_pivot = seasonal_sales.pivot_table(index=['Year', 'Quarter'], values='Sales Amount',
aggfunc='sum')
# Show table for review
quarterly_pivot.head()
```

在单元格`K94`中，我们可以修改 Python 代码，移除对季度计算的引用，仅显示`monthly_pivot.head()`。最终代码如下：

```
#Seasonal sales patterns by Year and Month
#Seasonal pattern analysis: Group by Year and Month
# Group sales by Year and Month
seasonal_sales = df.groupby(['Year', 'Month'])['Sales Amount'].sum().reset_index()
# Pivot for easier comparison
monthly_pivot = seasonal_sales.pivot_table(index=['Year', 'Month'], values='Sales Amount',
aggfunc='sum')
# Show table for review
monthly_pivot.head()
```

图 6-21 显示了这些单元格的 Excel 值。

![图中展示了 Analysis2 工作表的一部分。单元格 G94 和 K94 的 Excel 值溢出显示，分别展示了按年和季度以及按年和月的季节性销售模式。](img/f06xx021.jpg)

**图 6-21** 你可以修改 Copilot 在高级分析“深入思考”模式下生成的 Python 代码，以便在 Excel 中查看结果。

![注意图标。](img/note.jpg) 注意

正如你在本示例中所见，具备一些 Python 知识有助于解释 Copilot 返回的结果，并对其进行修改以纳入 Excel 报告。

除了在`Analysis2`工作表中创建的 Python 单元格外，Copilot 还通过将分析结果分为六个领域来总结分析：




对您的交易数据进行了全面分析：

1.  **数据质量：** 未发现缺失值，所有列的数据类型均合适。

2.  **探索性数据分析：** 汇总统计和直方图揭示了销售额、销售数量、面积、卖家数量和租金率的集中趋势和分布情况。类别计数显示了数据集中产品、城市和商店的多样性。

3.  **时间序列分析：** 可视化了月度和季度销售趋势，其中 3 个月移动平均线突出了整体销售模式和季节性。

4.  **比较分析：** 比较了不同城市和产品的销售情况，并总结了平均商店特征。这揭示了不同地区和商店特征与销售业绩之间的关系。

5.  **相关性与回归分析：** 相关性分析显示商店特征与销售之间存在弱关系。回归分析证实，在此数据集中，面积、卖家数量和租金率对销售额没有统计学上的显著影响。

6.  **高级洞察：** 未检测到销售额中的异常值。聚类分析根据商店属性和销售情况将其分为三组，这有助于识别表现相似的商店，以制定针对性策略。

这些结果提供了对您销售数据的透彻理解，突出了趋势、地区差异以及商店特征对销售的有限影响。如果您需要进一步的细分或可视化，请指定您的关注领域。

Copilot 随后提供了更多建议提示（参见图 6-22）。

![图片](img/f06xx022.jpg)

**图 6-22** Copilot 高级分析的“深入思考”模式建议进一步提示。

在进入下一节之前，请将 Analysis1 工作表重命名为 **交易快速分析**，将 Analysis2 工作表重命名为 **交易深度分析**。然后将这些工作表移动到“交易”工作表的右侧。通过点击提示框右侧的绿色按钮（在图 6-22 中突出显示）结束“深入思考”对话模式，返回到“快速”对话模式。

既然我们已经使用了 Copilot 高级分析的“快速”和“深入思考”两种对话模式，让我们来看一些更复杂的示例，了解如何使用 Copilot 高级分析。以下两节将通过示例介绍如何使用“快速”模式，帮助您学习如何构建有针对性的提示，从数据中获取关键洞察。

### 基于计划销售额和实际销售额计算预测

在本节中，我们将通过一个预测示例，该示例使用 Copilot 高级分析的有针对性提示来提供具体洞察。要亲自演练此示例，请打开当前工作簿（SP Python in Excel 示例入门文件 第 6 章.xlsm）中的 **预测** 工作表。如图 6-23 所示，此工作表包含您将用于此示例的数据。

![显示了“预测”工作表，上面有两个数据表。第一个表的第一列包含一月到六月，第二列和第三列包含每个月的计划销售额和实际销售额。在此表下方是第二个表，其中有一行显示七月和计划销售额。还有一列用于预测销售额，目前七月的该列为空。](img/f06xx023.jpg)

**图 6-23** 在此示例中，您必须根据计划销售额和实际销售额计算预测。

此示例的任务是绘制计划销售额与实际销售额的对比图，并计算七月的预测销售额。如果您已经在使用高级分析（即，如果您正在使用 Excel 中的 Copilot 和 Python），请确保您处于“快速”对话模式，而不是“深入思考”模式。不过，如果您已经退出高级分析，现在使用的是标准 Copilot，也不用担心。无论哪种方式，您都可以输入以下提示。如果您使用的是标准 Copilot，您只需多一步操作即可返回高级分析。输入此提示：**使用 C9:E15 范围内的数据绘制计划销售额和实际销售额，然后拟合线性模型并显示七月计划销售额为 $169,189.00 的预测值**。

如果您已经退出高级分析，现在使用标准 Copilot 输入提示，您应该会看到类似于图 6-24 所示的响应。如果您得到的是在 Excel 中实现此操作的建议，而不是使用 Excel 中的 Python，请在提示中添加“使用 Python”这几个字。

![显示了 Copilot 窗格。Copilot 建议使用高级分析。](img/f06xx024.jpg)

**图 6-24** Copilot 提供使用高级分析的选项并描述了该过程。

点击 **开始** 按钮。图 6-25 显示了示例结果。（请记住，您的结果可能与此处显示的不完全相同。）

![Copilot 创建了新的工作表 Analysis2。提示中指定的数据已加载到 DataFrame 中，并进行了预览。已创建了一个折线图，显示两条线，一条代表计划销售额，另一条代表实际销售额，并包含七月销售额的预测。](img/f06xx025.jpg)

**图 6-25** Copilot 使用高级分析创建了一个包含七月预测销售额的图表。

Copilot 在单元格 A6 中生成了 Python 代码，将指定的数据加载到 DataFrame 中，并在单元格 A9 中显示了 DataFrame 中数据的预览。在单元格 A19 中生成了创建折线图的 Python 代码，该图表的浮动图像显示了两条线——一条代表计划销售额，另一条代表实际销售额——以及七月销售额的预测。

#### 移动 Copilot 生成的 Python 洞察

有时您会希望将在高级分析中创建的洞察移动到现有工作表。在我们一直在处理的示例中，您可能希望将上一节中创建的图表移动到“预测”工作表。为此，您可以采取几种方法：

*   **移动工作表和浮动图像：** 将 Analysis2 工作表移动到“预测”工作表的左侧，并将浮动图像移动到“预测”工作表。这保留了计算顺序，但使用此方法时，您无法删除 Analysis2 工作表，因为浮动图像正在使用该工作表上的 Python 代码。这是最简单的方法，无需进一步解释。

*   **将 Python 单元格复制到另一个工作表：** 将 Python 单元格 A6 和 A19 复制到“预测”工作表，并确保 A19 的副本位于 A6 的副本之后，以保留计算顺序。复制 Python 单元格时，注意新位置中的单元格引用非常重要。（我们稍后将仔细研究这一点。）

*   **将 Python 代码复制到新单元格：** 将单元格 A6 复制到“预测”工作表，然后使用 Python 编辑器将单元格 A19 中的 Python 代码复制到新单元格中。

让我们更详细地看看第二种和第三种方法。

##### 将 Python 单元格复制到另一个工作表

复制 Python 单元格时，必须检查任何 Excel 引用。如果不这样做，最终可能会因 Python 代码访问错误的单元格而导致错误。例如，Analysis2 工作表中的单元格 A6 包含以下 Copilot 创建的 Python 代码：

```
Forecasting_C9_E15_df=xl("Forecasting!C9:E15", headers=True)
```

如果您将此单元格复制到“预测”工作表的单元格 F9，公式将更改为以下内容：

```
Forecasting_C9_E15_df=xl("Forecasting!H12:J18", headers=True)
```

Copilot 创建的原始公式使用相对引用，因此如果移动公式，它会更改为引用不同的单元格。您可以检查并相应地调整公式，但更好的方法是在复制单元格之前锚定引用——使用绝对引用而不是相对引用。为此，请将单元格 A6 中的 Python 代码更改为：



```
Forecasting_C9_E15_df=xl("Forecasting!$C$9:$E$15", headers=True)
```

现在，如果你将 Python 单元格复制到新位置，公式中的 Excel 单元格引用将被保留。

![Note icon.](img/note.jpg) 注意

为了说明相对引用和绝对引用，让我们以公式 `=SUM(A1,A2)` 为例。如果你将此公式向右移动一个单元格，公式将变为 `=SUM(B1,B2)`。这就是相对引用，当你需要将公式复制到一系列数据时，它非常有用。另一方面，如果你将原始公式更改为 `=SUM($A1,$A2)`，美元符号 (`$`) 就像一个锚点，这样即使你将公式向右移动一个单元格，它仍然是 `=SUM($A1,$A2)`。这就是绝对引用，当你希望公式始终使用相同的单元格时，它非常有用。

##### 将 Python 代码复制到新单元格

现在让我们看看将图表移动到 Forecasting 工作表的第三种方法，即从 Analysis2 工作表的 A19 单元格的 Python 编辑器中复制 Python 代码到 Forecasting 工作表的 G9 单元格。图 6-26 显示了所有复制到 Forecasting 工作表 G9 单元格的 Python 代码以及随之显示的浮动图像。

![折线图图像现在出现在 Forecasting 工作表上。Python 编辑器显示 G9 单元格的代码包含了来自 Analysis2 工作表两个单元格的 Python 代码。](img/f06xx026.jpg)

**图 6-26** 来自 Analysis2 工作表的 Python 代码已复制到 Forecasting 工作表的 G9 单元格。

回想一下第 3 章，你可以为 Python 图像单元格显示浮动图像。为此，请单击 **Insert Data** 图标并选择 **Display Plot over Cells**（参见图 6-27）。

![显示了 Forecasting 工作表的一部分。已为 G9 单元格访问了 Insert Data 菜单，并且 Display Plot over Cells 选项被高亮显示。浮动图像显示在菜单下方。](img/f06xx027.jpg)

**图 6-27** 要显示浮动图像，你可以选择 **Display Plot over Cells**。

Copilot 不限于使用预加载的 Python 库。如果你查看此示例中为 G9 单元格生成的 Python 代码，你会看到 Copilot 在过程中导入了适当的 Python 库。图 6-28 显示了 G9 单元格中 Python 代码的第一部分。

![G9 单元格的 Python 编辑器显示了 Python 代码的第一部分，包括对 sklearn Python 库的导入语句。](img/f06xx028.jpg)

**图 6-28** G9 单元格的 Python 代码从 `sklearn`（又名 `scikit-learn`）库导入了 `LinearRegression` 模块。

图 6-28 显示了以下 Python 代码行：

```
Forecasting_C9_E15_df=xl("Forecasting!$C9:$E15", headers=True)
#Plot Planned vs Actual Sales and show July prediction
# Plot Planned Sales and Actual Sales, fit linear model, and predict for July
plt.rcParams['font.family'] = ['Meiryo','Batang','TH SarabunPSK','SimHei','DejaVu Sans']
import seaborn as sns
from sklearn.linear_model import LinearRegression
# Prepare data
X = Forecasting_C9_E15_df['Planned Sales'].values.reshape(-1, 1)
y = Forecasting_C9_E15_df['Actual Sales'].values
# Fit linear regression
model = LinearRegression()
model.fit(X, y)
```

第一行将 `C9:E15` 中的数据导入到一个 DataFrame 中。此行之后是注释，然后导入了 `seaborn` 库。对于 Excel 中的 Python 来说，这个导入是不必要的，因为 `seaborn` 库是预加载的。然而，`seaborn` 是后来添加到预加载库中的，Excel 中的 Python 尚未更新以省略此导入。你的 Excel 中的 Python 版本可能已经更新，因此不会生成 `seaborn` 的导入语句。下一个导入访问了 `sklearn.linear_model` 模块的 `LinearRegression` 子模块。此示例中的下一行代码为 `X` 参数生成了一个二维数组：

```
X = Forecasting_C9_E15_df['Planned Sales'].values.reshape(-1, 1)
```

![Note icon.](img/note.jpg) 注意

`sklearn` 是 `scikit-learn` 的别名，它是第 3 章中列出的 Microsoft 推荐的库之一。

你可以对 `reshape()` 使用单括号 (`[]`) 来显式地将序列转换为二维数组。（在本章后面的汽车销售示例中，你将看到使用不同的代码行来实现类似的结果。）对于此示例，以下代码也可以工作：

```
X = Forecasting_C9_E15_df[['Planned Sales']].values
```

在这种情况下，Copilot 使用双括号来选择 DataFrame 并保留二维结构。这是一种风格选择，表明 Copilot 是使用不同的 Python 代码样本进行训练的。

![Note icon.](img/note.jpg) 注意

回想一下第 5 章，Copilot 使用算法来访问其训练数据并返回相关答案（不一定是“正确”答案）。通常有多种方法可以编写 Python 代码来获得相同的结果，并且由于 Copilot 是使用代码示例进行训练的，如果你重复提示，Copilot 可能会使用不同的 Python 代码来生成结果。

`LinearRegression()` 函数被赋值给变量 `model`，然后将数据的相关部分添加到模型中。

虽然 Analysis2 工作表显示了 DataFrame 和图表，但它没有显示预测七月销售额的数值。可以从 Python 编辑器中的代码中提取此数值。代码块的其余行如下（参见图 6-29）：

```
# Predict for July
planned_july = 169189.00
predicted_july = model.predict([[planned_july]])[0]
# Plot
fig, ax = plt.subplots(figsize=(8,5))
months = Forecasting_C9_E15_df['Month']
ax.plot(months, Forecasting_C9_E15_df['Planned Sales'], marker='o', label='Planned Sales')
ax.plot(months, Forecasting_C9_E15_df['Actual Sales'], marker='o', label='Actual Sales')
ax.scatter('July', predicted_july, color='red', label='Predicted Actual (July)', zorder=5)
ax.set_xlabel('Month')
ax.set_ylabel('Sales')
ax.set_title('Planned vs Actual Sales with July Prediction')
ax.legend()
plt.tight_layout()
plt.show()
```

![G9 单元格的 Python 编辑器显示了 Python 代码的第 13 到 27 行，包括一行计算七月预测值的代码。](img/f06xx029new.jpg)

**图 6-29** G9 单元格的 Python 代码计算了七月的预测值，以便将其添加到图表中。

让我们看看 Python 代码是如何生成图表的。行 `predicted_july = model.predict([[planned_july]])[0]` 计算了销售预测，尽管 `predicted_july` 的值没有被显式返回，因为这不是创建图表的必要步骤。要创建图表，将值保存在变量中就足够了。然而，本练习这部分的目标是从 Python 代码中获取更多信息，因此我们可能想知道这个值。一种找到预测值的方法是将这行代码复制到计算顺序中位于 G9 单元格之后的另一个单元格。图 6-30 显示了如果我们创建一个新的 Python 单元格 H9 并粘贴这行代码时出现的结果：`304540.2`。这给出了七月预测销售额的数值。（注意，我们本可以只在这里输入变量 `predicted_july`，因为它已经在 G9 单元格的 Python 代码中计算过了，但我们想突出显示用于计算该值的 Python 代码。）

![H9 单元格的 Python 编辑器包含一行计算 predicted_july 变量的 Python 代码。在 Forecast 工作表中，该变量的值 304540.2 出现在 H9 单元格中。G9 单元格包含一个 Python 图像对象，其浮动图像显示在 G9 单元格下方。它显示了计划销售额和实际销售额的线条，以及七月预测值的标记。](img/f06xx029.jpg)
```



**图 6-30** 单元格 `H9` 中的 Python 代码返回了七月的预测销售额。

本示例使用单元格 `H9` 是为了更方便地在结果旁边展示 Python 代码。我们也可以通过引用 `predicted_july` 变量，在单元格 `E19` 中显示结果，与其他数据放在一起。我们还假设收到了前六个月的新信息，一月和六月的实际销售额必须分别修改为 $300,050.36 和 $400,266.67。图 6-31 显示，在开启自动计算模式的情况下，当我们更改这些值时，结果和图表都会随之改变。

![预测工作表显示了一月和六月的新值。七月的预测销售额已更改为 $324,259.35。](img/f06xx030.jpg)

**图 6-31** 当前六个月的实际销售额发生变化时，七月的预测销售额会动态更新。

#### 使用 Copilot 修改结果

到目前为止，在本示例中，我们使用了 Python 代码知识来更改显示的结果，但也可以让 Copilot 更改 `Analysis2` 工作表中的结果。既然我们已经将所需的单元格复制到了 `Forecasting` 工作表，那么让我们来更改所使用的预测模型。在 `Analysis2` 工作表中，我们可以打开之前的对话或引用工作表中的数据。

##### 访问 Copilot 聊天记录

如果您关闭了 Copilot 并需要返回到之前的对话，请打开 Copilot 窗格并选择 **切换 Copilot**（参见 图 6-32）。

![Copilot 窗格左上角菜单旁显示“切换 Copilot”描述。](img/f06xx031.jpg)

**图 6-32** “切换 Copilot”菜单

![注意图标。](img/note.jpg) 注意

如果您的 Excel 版本在 Copilot 按钮下有一个下拉菜单，请确保选择 `App Skills` 而不是 `Chat`。

您可以点击 Copilot 旁边对话气泡中的加号（**+**）来开始新的 Copilot 对话。不过，在这种情况下，您是在查找聊天记录，因此请选择窗格底部的 **聊天记录** 选项（参见 图 6-32）。图 6-33 显示了示例结果，您可以在其中查看聊天记录、选择对话、删除对话或删除所有 Copilot 历史记录。要确定 Excel 中的 Copilot 对话保留多长时间，请查阅您组织的 Microsoft Purview 保留策略。您可以在 *[`learn.microsoft.com/en-us/purview/retention-policies-copilot`](https://learn.microsoft.com/en-us/purview/retention-policies-copilot)* 找到更多信息。

![Copilot 聊天窗格显示了之前的对话及其发生日期。每个对话的标题是该对话的第一个提示。](img/f06xx032.jpg)

**图 6-33** 您可以查看 Copilot 聊天记录、选择对话、删除对话或删除所有 Copilot 历史记录。

##### 继续分析预测示例中的数据

要继续预测示例，请选择以提示 **使用 `C9:E15` 范围内的数据绘制计划销售额和实际销售额，然后拟合线性模型并显示七月计划销售额为 $169,189.00 的预测结果** 开头的对话。如果由于公司设置，您无法访问 Copilot 聊天记录中的 Excel 对话，则需要通过输入以下提示开始新的对话：**将此工作表中的 Python 代码更改为使用多项式回归方法**。

无论您选择哪个提示，Copilot 都会返回一个与之前使用线性回归创建的图表相似的图表。图 6-34 显示了 `Analysis2` 工作表，其中 Python 编辑器已打开，以显示单元格 `A23` 中的代码使用了多项式回归。（在 图 6-34 中，我们移动了浮动图像以便您比较图表。）

![Analysis2 工作表显示了两个相似的图表：一个使用线性回归创建，另一个使用多项式回归创建。单元格 A23 的 Python 代码除了导入 sklearn 库的 LinearRegression 模块外，还导入了 PolynomialFeatures 模块以应用多项式特征。](img/f06xx033.jpg)

**图 6-34** 对与之前相同的数据使用多项式回归，会产生与使用线性回归创建的图表相似的图表。

要完成此示例，请将 Copilot 为预测数据创建的 `Analysis2` 工作表重命名为 **预测快速分析**，并将其移动到 `Forecasting` 工作表的右侧。在您应该能在下载文件中找到的工作簿 `SP Python in Excel Example Completed File Chapter 6.xlsm` 中，我们将多项式回归之前的工作表保存为 `预测快速分析 1`，多项式回归之后的工作表保存为 `预测快速分析 2`。

### 使用汽车销售数据获取洞察并创建仪表板

现在您已准备好进行一个更全面的示例，您将学习如何调查数据。在此示例中，您将与 Copilot 合作分析和优化数据，并生成用于创建简单仪表板的洞察。

本示例的数据来自 Kaggle 网站 *[`www.kaggle.com/datasets/suraj520/car-sales-data`](https://www.kaggle.com/datasets/suraj520/car-sales-data)*，可在工作簿 `SP Python in Excel Example Starter File Chapter 6.xlsm` 的 `Car_Sales_Data` 工作表中的 Excel 表格 `Car_Sales` 中找到。此数据集包含超过 240,000 行汽车销售交易，包括您期望的所有关键信息（参见 图 6-35）。

![注意图标。](img/note.jpg) 注意

如 图 6-35 所示，`Car_Sales_Data` 工作表上的 `Date` 列使用常规格式，这意味着它显示为序列号。这在本章后面会很重要！

![Car_Sales_Data 工作表包含一个表格，列包括日期、销售人员、客户姓名、汽车品牌、汽车型号、汽车年份、销售价格、佣金率和佣金收入。](img/f06xx034.jpg)

**图 6-35** `Car_Sales_Data` 工作表

#### 向 Copilot 询问数据概览

首次遇到数据集时，获取数据概览通常很有用，这正是 Copilot 可以帮助您的地方。要获取本示例的数据概览，请转到 `Car_Sales_Data` 工作表并打开 Copilot 窗格。然后选择提示 **使用 Python 获取更深入的分析结果**。当 Copilot 建议使用高级分析时，点击 **开始** 以使用快速对话模式。

正如您在本章所学，使用高级分析时，Copilot 首先将数据从源工作表提取到新的分析工作表 `Analysis1`（参见 图 6-36）。

![已为汽车销售数据创建了一个新的分析工作表。单元格 A6 包含一个 Python DataFrame 对象，并提供了其预览，显示了前五行和后五行。](img/f06xx035.jpg)

**图 6-36** Copilot 首先将源数据提取到新工作表上的 DataFrame 中。

从此时起，您的结果可能与我们显示的不同。以下是 Copilot 为此处显示的示例计划的步骤：

*对汽车销售数据的深入分析可以从多个角度进行，例如识别表现最佳的销售人员、分析随时间变化的销售趋势、研究最受欢迎的汽车品牌和型号，以及评估佣金模式。为了提供全面的概述，将采取以下步骤：1) 按销售人员汇总总销售额和佣金，2) 分析月度销售趋势，3) 识别最畅销的汽车品牌和型号，4) 检查佣金率和已赚佣金的分布情况。这些分析中的每一项都将使用完整数据集执行。*

为了实现这些结果，Copilot 在单元格 `A24` 中生成了 Python 代码，如 图 6-37 所示。



![Python 编辑器显示了单元格 A24 中 Python 代码的前 22 行，该代码提供了一个全面的汽车销售分析摘要。](img/f06xx037new.jpg)

**图 6-37** Copilot 在单元格 A24 中生成 Python 代码，以提供全面的汽车销售分析摘要。

以下是出现在单元格 A24 中的代码：

```python
#Comprehensive car sales analysis summary
# 1\. Total sales and commissions by salesperson
salesperson_summary = Car_Sales_df.groupby('Salesperson').agg(
    Total_Sales=('Sale Price', 'sum'),
    Total_Commission=('Commission Earned', 'sum'),
    Num_Cars_Sold=('Sale Price', 'count')
).sort_values('Total_Sales', ascending=False)
# 2\. Monthly sales trends
Car_Sales_df['Date'] = pd.to_datetime(Car_Sales_df['Date'], unit='d', origin='1899-12-30')
Car_Sales_df['YearMonth'] = Car_Sales_df['Date'].dt.to_period('M')
monthly_sales = Car_Sales_df.groupby('YearMonth').agg(
    Total_Sales=('Sale Price', 'sum'),
    Num_Cars_Sold=('Sale Price', 'count')
)
# 3\. Most sold car makes and models
make_model_counts = Car_Sales_df.groupby(['Car Make', 'Car Model']).size().reset_
index(name='Num_Sold')
make_model_counts = make_model_counts.sort_values('Num_Sold', ascending=False)
# 4\. Distribution of commission rates and earned commissions
commission_stats = Car_Sales_df[['Commission Rate', 'Commission Earned']].describe()
# Output all summaries as a dictionary for review
analysis_results = {
    'salesperson_summary': salesperson_summary,
    'monthly_sales': monthly_sales,
    'make_model_counts': make_model_counts,
    'commission_stats': commission_stats
}
analysis_results
```

当 Copilot 运行代码时，一个问题出现了。Copilot 在处理 `Car_Data` 表中 `Date` 列的格式时遇到了错误：“在尝试执行 A24 中的代码时发生了一个 #PYTHON 错误。我正在生成新代码以继续分析。”我们包含了 `Date` 列部分的处理过程，以演示 Copilot 如何从这类问题中恢复并继续分析。你使用的 Copilot 版本可能更主动，会在运行代码前检查数据。对于我们的数据，Copilot 发现了问题：

*错误发生是因为 'Date' 列（采用 Excel 序列日期格式）未正确转换为 datetime 对象。Excel 序列日期的正确单位是 'D'（大写），而不是 'd'。转换步骤将被修正，分析将重新运行以提供全面的摘要。*

然后，Copilot 使用修正后的转换步骤 2 重新运行代码，如 图 6-38 所示。

![Python 编辑器显示了单元格 A24 中 Python 代码的步骤 2，该步骤现在正在转换日期格式以防止计算错误。](img/f06xx038new.jpg)

**图 6-38** Copilot 在单元格 A24 中生成修正后的 Python 代码，以转换日期格式并防止错误发生。

以下是现在出现在单元格 A24 中的 Python 代码步骤 2：

```python
# 2\. Monthly sales trends
Car_Sales_df['Date'] = pd.to_datetime(Car_Sales_df['Date'], unit='D', origin='1899-12-30')
Car_Sales_df['YearMonth'] = Car_Sales_df['Date'].dt.to_period('M')
monthly_sales = Car_Sales_df.groupby('YearMonth').agg(
    Total_Sales=('Sale Price', 'sum'),
    Num_Cars_Sold=('Sale Price', 'count')
)
```

然后，Copilot 总结了结果：

*汽车销售数据的全面分析已完成。结果包括按销售人员划分的总销售额和佣金摘要、月度销售趋势、最畅销的汽车品牌和型号，以及佣金率和收入的统计数据。如果你想查看这些结果中的任何具体细节或可视化图表，请告诉我。*

结果以 Python `dict` 对象的形式输出。从 图 6-39 所示的 Copilot 窗格中，我们可以看到 `dict` 对象由四对标签和 DataFrame 构成。在 图 6-39 中，我们已将单元格 A27 格式化为自动换行。预览是一连串的数据。

![汽车销售数据分析表在单元格 A24 中包含一个 Python dict 对象，并在单元格 A27 中预览了该 dict 对象中的所有数据。在 Copilot 窗格中，一个包含两列（属性和值）的表格有四行。在属性列中，值分别是 salesperson_summary、monthly_sales、make_model_counts 和 commission_stats。值列中的值都是 DataFrame。](img/f06xx036.jpg)

**图 6-39** `dict` 对象的预览显示了一个包含所有数据的单元格。

我们可以删除这个预览，因为它不允许我们查看数据。我们可以创建 Python 单元格来自己显示每个 DataFrame，但我们有一位专家可以为我们做这件事。在 Copilot 窗格中输入此提示：**显示单元格 A24 中 Python 对象中的 DataFrame**。

Copilot 在工作表的单独部分预览了各个 DataFrame。图 6-40 显示了第一个 DataFrame。

![汽车销售数据分析表在单元格 A24 中包含一个 Python dict 对象。Copilot 添加了一个销售人员摘要 DataFrame 部分，其中包含单元格 A30 中的 DataFrame 对象及其下方的清晰预览。在 Copilot 窗格中，有关于提取 DataFrame 过程的描述。](img/f06xx037.jpg)

**图 6-40** Copilot 从 `dict` 对象中提取并提供了第一个 DataFrame 的预览。

正如你在本节中所看到的，如果 Copilot 以一种不友好的方式返回数据，你可以通过提示 Copilot 以不同的方式显示信息来解决这个问题。

#### 格式化列名

让我们暂时假设一位经理已经审阅了我们的分析，他们的反馈没有提及 Copilot 提供的任何见解。然而，经理抱怨生成的 DataFrame 中列名中的下划线。

要更改有问题的列名格式，我们可以输入以下提示：**将 salesperson_summary、monthly_sales 和 make_model_counts 中的列名中的下划线替换为空格，并将列名转换为句首字母大写格式**。

Copilot 创建 Python 代码来更新每个 DataFrame，并提供每个的预览（参见 图 6-41）。

![汽车销售数据分析表显示摘要 DataFrame 中的列名已更新为带空格的句首字母大写格式。salesperson_summary 的预览显示列名符合新要求。Copilot 窗格描述了该过程。](img/f06xx038.jpg)

**图 6-41** Copilot 重新格式化列名以满足提示的要求。

图 6-42 显示了 Copilot 生成的用于在单元格 A101 中创建元组的 Python 代码。

![Python 编辑器显示单元格 A101。Copilot 生成的 Python 代码将摘要 DataFrame 中的列名更新为带空格的句首字母大写格式。](img/f06xx042new.jpg)

**图 6-42** Copilot 生成 Python 代码以重新格式化列名，满足提示的要求。

以下是出现在单元格 A101 中的 Python 代码：

```python
#Update column names in summary DataFrames to sentence case with spaces
# Function to update column names: replace underscores with spaces and convert to sentence case
def update_colnames(df):
    df.columns = [col.replace('_', ' ').capitalize() for col in df.columns]
    return df
# Apply to all three DataFrames
dfs = [salesperson_summary, monthly_sales, make_model_counts]
for i, df in enumerate(dfs):
    dfs[i] = update_colnames(df)
salesperson_summary, monthly_sales, make_model_counts = dfs
salesperson_summary.head(), monthly_sales.head(), make_model_counts.head()
```

此代码定义了函数 `update_colnames(df)`，该函数接收并返回一个 DataFrame。然后它将 DataFrame 分组，并使用 `for` 循环来更新每一个。请注意，Copilot 的默认行为是更新 DataFrame，而不是更改创建 DataFrame 的原始 Python 代码。



如果我们想在创建列名的代码块中更改列名，可以在原始步骤 4 代码（如图 6-37 所示）之后，向单元格`A24`添加以下代码：

```python
# 5\. 更新列名的函数：将下划线替换为空格并转换为句首字母大写
def update_colnames(df):
    df.columns = [col.replace('_', ' ').capitalize() for col in df.columns]
    return df
# 应用于三个 DataFrame
dfs = [salesperson_summary, monthly_sales, make_model_counts]
for i, df in enumerate(dfs):
    dfs[i] = update_colnames(df)
salesperson_summary, monthly_sales, make_model_counts = dfs
```

提交此 Python 代码后，摘要 DataFrame 中的列名格式就正确了（参见图 6-43）。

![汽车销售数据分析表显示了综合汽车销售分析摘要部分。`salesperson_summary`的预览显示列名符合新要求。单元格`A24`的修改后代码显示在 Python 编辑器窗格中。](img/f06xx039.jpg)

**图 6-43** Copilot 最初生成的 Python 代码已被修改，以显示格式正确的列名。

现在我们已经在分析表的前面插入了重新格式化标题的代码（作为步骤 5），可以删除 Copilot 在第 100 到 142 行生成的用于更改列名的部分。

#### 探究数据关系

现在我们已经修复了表头的格式，报告看起来更好了，但有些数字看起来不太理想。一些销售人员在销售汽车方面很吃力。其中一个原因可能是他们没有降价来促成销售，因为这样做也会减少他们的佣金。我们可以通过输入以下提示来检查销售价格与所获佣金之间的相关性：**显示销售价格与所获佣金之间的相关性**。

由于数据点太多，Copilot 返回的散点图看起来像一个实心区域。相关系数 0.78 表明存在强相关性（参见图 6-44）。

![汽车销售数据分析表显示了销售价格与所获佣金之间的相关性以及散点图。单元格`A105`中计算了一个 Python 图像对象，其下方显示了该图的浮动图像。Copilot 窗格解释了结果。](img/f06xx040.jpg)

**图 6-44** 销售价格与所获佣金之间的相关性以散点图形式返回。

我们可以从另一个角度看待佣金：某些类型的汽车是否会产生更多佣金，这与销售价格有关吗？要找出答案，请在 Copilot 窗格中输入以下提示：**按汽车品牌分组数据，并计算平均销售价格和总佣金**。

Copilot 以 DataFrame 形式返回数据，并提议创建一个图表（参见图 6-45）。

![汽车销售数据分析表显示了按汽车品牌划分的平均销售价格和总佣金。Copilot 窗格描述了结果，并建议探索更多细节或创建图表。](img/f06xx041.jpg)

**图 6-45** 每个汽车品牌的数据并未揭示关于佣金的新信息。

由于每个汽车品牌的数据相当相似，创建可视化图表没有意义。相反，让我们通过输入以下提示来创建一个预测所获佣金的模型：**训练一个线性回归模型，根据销售价格预测所获佣金**。目标是使用线性回归将未知的佣金和已知的销售价格数学建模为一个线性方程。（我们在本章前面的预测示例中使用了类似的方法。）

Copilot 最初返回模型所需的数据，并提议创建一个可视化图表（参见图 6-46）。

![汽车销售数据分析表显示了用于根据销售价格预测所获佣金的线性回归模型摘要。Copilot 窗格描述了结果，并建议探索更多细节或创建图表。](img/f06xx042.jpg)

**图 6-46** 使用 Copilot 创建线性回归模型

让我们选择查看回归线的图表，以帮助可视化此模型。我们可以使用 Copilot 建议的提示之一：**显示销售价格与所获佣金的散点图及回归线**。

Copilot 显示了我们之前看到的散点图，但现在上面绘制了一条回归线（参见图 6-47）。

![汽车销售数据分析表显示了用于根据销售价格预测所获佣金的线性回归模型摘要。显示了销售价格与所获佣金的散点图及回归线。Copilot 窗格描述了结果，并建议探索更多细节或创建图表。](img/f06xx043.jpg)

**图 6-47** 使用 Copilot 创建线性回归模型的可视化图表

Copilot 在单元格`A137`中生成 Python 代码以创建线性回归模型摘要，如图 6-48 所示。

![Python 编辑器显示了在单元格`A137`中创建线性回归摘要的 Python 代码。](img/f06xx048new.jpg)

**图 6-48** Copilot 生成 Python 代码以创建线性回归模型摘要。

单元格`A137`中的 Python 代码如下所示：

```python
#用于根据销售价格预测所获佣金的线性回归模型摘要
from sklearn.linear_model import LinearRegression
from sklearn.metrics import r2_score
import numpy as np
# 准备回归数据
X = Car_Sales_df[['Sale Price']].values
y = Car_Sales_df['Commission Earned'].values
# 训练线性回归模型
model = LinearRegression()
model.fit(X, y)
# 预测并计算 R 平方
y_pred = model.predict(X)
r2 = r2_score(y, y_pred)
# 输出模型系数和 R 平方
pd.DataFrame({
    'Intercept': [model.intercept_],
    'Sale Price Coefficient': [model.coef_[0]],
    'R-squared': [r2]
})
```

![注意图标。](img/note.jpg) 注意

在此代码中，请注意我们之前在预测示例中提到的定义`X`参数的替代方法。

要检查模型，我们可以输入以下提示：**显示一个表格和图表，比较所有销售的实际佣金和预测佣金**。图 6-49 显示了结果。

![汽车销售数据分析表显示了比较实际佣金和预测佣金的表格和图表。完美预测线在图表中拟合良好。Copilot 窗格描述了结果，并建议更多提示。](img/f06xx044.jpg)

**图 6-49** 使用 Copilot 检查线性回归模型的准确性

模型看起来不错，管理层很高兴使用它。但现在他们希望你为他们创建一个 Excel 仪表板。

##### 创建一个简单的仪表板

你现在负责创建一个显示顶尖销售人员和收入趋势的仪表板。要开始，请输入以下提示：**创建一个仪表板布局，显示顶尖销售人员和收入趋势**。

Copilot 生成了一个表格和一个图表（参见图 6-50）。

![汽车销售数据分析表显示了顶尖销售人员的表格和显示月度收入趋势的图表。Copilot 窗格描述了结果，并建议更多提示。](img/f06xx045.jpg)

**图 6-50** Copilot 可以为你选择的仪表板创建 DataFrame 和图表。

仪表板目前的排列方式不太理想。当然，Copilot 可以帮助设计一个合适的仪表板。我们可以通过输入以下提示来要求它这样做：**如何组织一个仪表板以清晰地显示顶尖销售人员和收入趋势**。

Copilot 的回应如下：



为了使你的仪表板清晰有效，可以在一侧放置一个顶级销售人员排行榜表格，按总销售额、佣金和销售数量进行排名。在其旁边，添加一个折线图，显示随时间（例如按月）的收入趋势。这种布局让你能快速了解谁是最佳销售人员以及收入如何变化。你还可以在顶部添加摘要卡片，用于显示总收入或顶级销售人员等快速统计数据。

图 6-51 展示了如果我们添加 Copilot 创建的 DataFrame 和图表到一个新工作表，并遵循 Copilot 的建议，最终效果是什么样子。

![在一个新工作表中，Copilot 描述的仪表板包含一个顶级销售人员表格、一个月度收入趋势图，以及显示顶级销售人员和总收入的卡片。](img/f06xx046.jpg)

**图 6-51** Copilot 构建的仪表板

这个仪表板已经讲述了数据的故事，但我们可以添加自己的调整。例如，如果需要从趋势计算中移除最后一个月，我们可以继续与 Copilot 对话来完成此操作。

### 总结

本章向你介绍了 Copilot 高级分析，即 Copilot 在 Excel 中与 Python 协同工作。你已经了解了如何使用自然语言提示让 Copilot 创建广泛的 Python 代码块，利用 Python 库的功能，从数据中揭示模式和提取见解。你已经看到，你可以在快速对话模式下使用多个提示进行对话，或者使用深度思考模式提示 Copilot 调查数据并返回详细的观察结果。

我们鼓励你创建自己的提示，并使用 Copilot 的高级分析来探索数据。使用高级分析所做的任何操作都不会更改源数据，通过自己探索数据，你将熟悉如何与 Copilot 协作。此外，这种探索将让你看到你使用的 Copilot 版本比我们撰写本书时使用的版本好多少！

本章结合了你迄今为止在本书中学到的所有内容，展示了如何在 Excel 中使用 Copilot 与 Python。你已经了解了如何使用 Copilot 高级分析创建 Python 代码，你可以修改这些代码并用于创建动态报告和仪表板。最后一步是使用 Power Query 在外部数据与 Excel 中的 Copilot 和 Python 之间建立链接。因此，在下一章中，你将把 Power Query 添加到你用于执行数据分析的工具中。

## 第 7 章：在 Excel 中结合使用 Copilot、Power Query 和 Python

**在本章中，你将：**

*   通过示例了解为什么 Excel 中的 Python 无法导入外部数据

*   熟悉 Power Query

*   学习使用 Power Query 提取外部数据的基础知识

*   探索 Power Query 功能以检查和修复数据质量

*   结合使用 Copilot、Power Query 和 Excel 中的 Python 来转换和分析外部数据

![注意图标。](img/note.jpg) 注意

要跟随本章中的示例操作，你必须下载随本书附带的资源。如果你还没有这些资源，请访问 *[`www.sumproduct.com/python-in-excel-book-resources`](https://www.sumproduct.com/python-in-excel-book-resources)* 并将文件下载到与你的 Excel 中的 Python 许可证相关联的文件夹中。对于本章，你将首先访问工作簿 `SP Python in Excel Example Starter File Chapter 7.xlsm`。

### 尝试在 Excel 中的 Python 中使用外部数据

到目前为止，你一直在处理的示例数据与你用于访问 Excel 中的 Python 和 Copilot 的 Excel 工作簿位于同一文件中。在第 2 章“了解 Excel 中的 Python”中，你学习了 Excel 中的 Python 如何提取和操作 Excel 数据；在第 5 章“AI 和 Copilot 简介”中，你发现了 Copilot 如何帮助你在 Excel 中执行数据分析。在第 6 章“在 Excel 中结合使用 Copilot 和 Python”中，你学习了如何使用自然语言提示与 Copilot 高级分析来创建提供信息和见解的 Python 代码。

在本书中，你已经了解了如何使用自然语言提示生成 Python 代码来清理数据、执行统计分析、构建预测模型和创建仪表板。你已经看到 Copilot 可以通过使用 `pandas`、`Matplotlib` 和 `scikit-learn`（也称为 `sklearn`）等 Python 库来帮助你可视化见解。第 6 章中的示例展示了如何预测销售额和分析客户行为，演示了 Copilot 如何与 Excel 协同工作，提供一个智能的、AI 辅助的分析工具。

正如你在第 2 章中发现的，并非所有 Python 代码都与 Excel 中的 Python 兼容。例如，Excel 中的 Python 识别 `input()` 函数，但不允许使用它。如图 7-1 所示，当 Excel 中的 Python 遇到 `input()` 时，会抛出以下 Python 错误：

```
StdinNotImplementedError: raw_input was called, but this frontend does not support input requests.
```

![Python 编辑器在单元格 F9 中显示以下代码："Enter your name:" x=input() "Hello, " + x。它还显示一条 Python 错误消息，内容为“StdinNotImplementedError: raw_input was called, but this frontend does not support input requests.”](img/f07xx001.jpg)

**图 7-1** Python 编辑器在遇到 `input()` 时显示错误。

这个错误在我们的数据分析中不会造成问题，因为我们使用 Excel 数据作为输入，无需提示用户输入。如果用户在 Excel 单元格中输入一个值，然后该值被导入到 Python 单元格中，当刷新时，该值将被上传到该 Python 单元格。如果计算模式是自动的，那么更改 Excel 单元格会提示 Python 单元格重新计算。

然而，在某些情况下，你可能需要将来自其他来源的数据引入 Excel 中的 Python。因为 Excel 中的 Python 使用工作簿中的数据，如果你尝试直接将外部数据导入 Python 单元格，你会遇到错误。为了了解这是如何工作的，让我们再次查看第 6 章中的汽车销售数据示例。打开本章的工作簿：`SP Python in Excel Example Starter File Chapter 7.xlsm`。此示例的数据来自 Kaggle 网站 *[`www.kaggle.com/datasets/suraj520/car-sales-data`](https://www.kaggle.com/datasets/suraj520/car-sales-data)*，可在文件 `car_sales_data.csv` 中下载。此文件也可作为本章的下载内容。对于此示例，你需要确保文件已下载，并将其移动到与本章工作簿相同的计算机文件夹中。（将其移动到与工作簿相同的文件夹将使此练习的结果清晰明了。）

在 `SP Python in Excel Example Starter File Chapter 7.xlsm` 工作簿中，打开 **Car_Sales_Data** 工作表。你会看到它当前是空的。打开 Python 编辑器，并在单元格 C10 中输入以下 Python 代码：

```python
csv_file_path = 'car_sales_data.csv'
df_car_sales_data = pd.read_csv(csv_file_path)
```

此代码使用 pandas 库函数 `read.csv()` 来访问 .csv 文件，这是 Python 在非 Excel 中的 Python 平台上访问 CSV 文件的方式。提交代码，你会得到以下错误（参见图 7-2）：

```
FileNotFoundError: [Errno 2] No such file or directory: 'car_sales_data.csv'
```

![Car_Sales_Data 工作表在单元格 C10 中显示一个 Python 错误。Python 编辑器显示单元格 C10 中的 Python 代码，以及错误消息“FileNotFoundError: [Errno 2] No such file or directory: 'car_sales_data.csv'。”](graphics/f07xx002.jpg)



**图 7-2** 当 Python 编辑器尝试读取与工作簿位于同一位置的 `.csv` 文件时，遇到了错误。

现在你能明白为什么我们让你将下载的数据文件放在与工作簿相同的目录中了：你可以确定输入的文件路径是正确的。文件就在那里，但如你所见，无法通过这种方式导入。图 7-3 显示，如果我们尝试使用高级分析从该文件夹导入 `.csv` 文件，会得到类似的结果。

![显示了 Copilot 高级分析创建的“分析”工作表，单元格 A6 中有一个 Python 错误。Python 编辑器显示了单元格 A6 中的 Python 代码，并显示了与之前相同的错误消息。](img/f07xx003.jpg)

**图 7-3** 当你尝试使用 Copilot 高级分析从与工作簿相同的目录中提取 `.csv` 文件时，Python 编辑器遇到了错误。

![注意图标。](img/note.jpg) 注意

当你尝试此练习时，Copilot 可能已经更新，你可能会遇到不同的错误和消息。但是，你仍然无法使用 Excel 中的 Python 从外部源提取数据。

如果你尝试直接从 Kaggle 网站获取文件会怎样？在 Excel 中的 Python 之外的其他平台上，用 Python 实现这一点的最简单方法是从 `urllib` 库导入一个函数。要查看此方法在 Excel 中的 Python 中是否有效，请将单元格 `C10` 中的 Python 代码替换为以下代码：

```python
import urllib.request
kagglesite = "https://www.kaggle.com/datasets/suraj520/car-sales-data?resource=download"
readurl = urllib.request.urlopen(kagglesite)
getdata = readurl.read()
```

正如你现在可能预料的那样，当你提交代码时，会再次得到一个错误。不过，这次错误略有不同（参见图 7-4）：

```
URLError: <urlopen error Tunnel connection failed: 400 Bad Request>
```

![Car_Sales_Data 工作表在单元格 C10 中显示一个 Python 错误。Python 编辑器显示了单元格 C10 中的 Python 代码以及另一个错误消息：“URLError: <urlopen error Tunnel connection failed: 400 Bad Request>”。](img/f07xx004.jpg)

**图 7-4** 当 Excel 中的 Python 尝试读取 URL 时，Python 编辑器遇到了错误。

图 7-5 显示了尝试让 Copilot 高级分析执行相同任务的情况。如你所见，Copilot 给出了一个更易于理解的错误消息：“提供的 URL 是一个 Kaggle 下载页面，无法直接访问以进行数据导入。请上传 CSV 文件或提供原始数据文件的直接链接以进行进一步分析。”这比对上一个提示的响应要好，但我们仍然无法获取数据。

![Copilot 窗格显示了对从 Kaggle 网站访问数据请求的响应。虽然它认识到此请求无法完成，但它建议你“提供原始数据文件的直接链接以进行进一步分析”。](img/f07xx005.jpg)

**图 7-5** Copilot 对访问 Kaggle 网站数据的提示做出响应。

正如你所看到的，Excel 中的 Python 目前不支持导入外部数据的功能。将数据导入 Excel 中的 Python 的唯一方法是先在 Excel 中加载连接。这就是为什么你需要 Power Query。如果你不熟悉 Power Query，下一节将提供一些背景信息。

![注意图标。](img/note.jpg) 注意

本示例中使用的 Copilot 版本尚未经过训练，无法识别使用 Excel 中的 Python 无法实现外部数据上传。我们多次重新提问以确认。尽管如此，尽管我们收到的一些回复提到了使用 Power Query 作为替代导入方法，但 Copilot 也建议使用 Python 代码来导入 `.csv` 文件。

在进入下一节之前，请从 `Car_Sales_Data` 工作表中删除单元格 `C10`，以及 Copilot 生成的任何分析工作表。

### 了解 Power Query

Power Query 是 Microsoft 365 生态系统中数据导入、清洗和转换背后的引擎。Power Query 是一个提取、转换和加载（ETL）工具，这意味着当你使用它时，外部数据不会被更改；相反，提取的数据会被更改。本节旨在让你熟悉使用 Power Query 从外部源提取和检查数据所需的功能。你将在本章后面的示例中看到如何使用 Power Query 和 Python 来转换数据，并且你将在示例中遇到相关函数时了解它们。

![注意图标。](img/note.jpg) 注意

本节重点介绍桌面版 Excel 中的 Power Query，但类似的功能在其他熟悉的 Microsoft 应用程序（如 Power Apps 和 Power BI）中也可用。

Power Query 功能位于“数据”选项卡的“获取和转换数据”部分（参见图 7-6）。因此，Power Query 也被称为“获取和转换”。

![图片](img/f07xx006.jpg)

**图 7-6** 可以在“数据”选项卡的“获取和转换数据”部分访问 Power Query 功能。

“获取数据”下拉菜单通过连接器提供对外部数据的访问（参见图 7-7）。*连接器*是一种可以配置为访问外部数据源的工具。

![显示了“获取数据”下拉菜单，并且“从文件”菜单已打开。](img/f07xx007.jpg)

**图 7-7** “获取数据”下拉菜单提供了对众多数据源的访问。

“获取数据”下拉菜单顶部是“获取数据（预览）”选项。当你单击此选项时，会看到“获取数据（Power Query）”对话框，你可以在其中搜索任何数据源（参见图 7-8）。

![注意图标。](img/note.jpg) 注意

在撰写本文时，我们正在查看“获取数据”选项的预览版，并且我们假设它将对你普遍可用，因为这类似于在其他 Microsoft 应用程序（如 Power BI）中访问连接器的方式。因此，虽然我们在“获取数据”下拉菜单中看到“获取数据（预览）”选项，但你可能只会看到“获取数据”。

![显示了“获取数据”对话框。显示了四个常用连接器：文本/CSV、PDF、Excel 工作簿和文件夹，并有一个“查看更多”箭头。对话框顶部是一个搜索栏。](img/f07xx008.jpg)

**图 7-8** “获取数据”对话框允许你搜索和访问众多数据连接器。

对于本示例，让我们使用 `car_sales_data.csv` 文件作为源来探索一些 Power Query 功能。在“获取数据”对话框中，单击 **文本/CSV** 选项。当“导入数据”对话框出现时，浏览到你保存 `car_sales_data.csv` 文件的位置（参见图 7-9）。

![显示了“导入数据”对话框。它允许你浏览到要导入的文件的位置。浏览器已用于定位 car_sales_date.csv。](img/f07xx009.jpg)

**图 7-9** 当你选择文本/CSV 连接器时，系统会提示你浏览到正确的文件。

浏览到正确位置后，选择 **car_sales_data.csv** 文件并单击 **导入**。Power Query 会打开一个窗口，你可以通过查看内容来确认文件是否正确（参见图 7-10）。在此窗口中，你还可以更改一些导入设置。

![注意图标。](img/note.jpg) 注意

你看到的窗口格式取决于你正在导入的数据类型。在本示例中，只有一个工作表，因此显示该工作表上的数据。如果你访问的是数据库，你将看到一个导航器窗口，显示可供选择的表列表。你将在本章的一些示例中注意到导航器窗口。



![一个新的 Power Query 窗口显示了所选数据源的预览。它显示了标题和前 20 行数据。窗口顶部的选项是文件原始格式、分隔符和数据类型检测，窗口底部的选项是加载、转换数据和取消。有一条警告信息：“由于大小限制，预览中的数据已被截断。”](img/f07xx010.jpg)

**图 7-10** Power Query 显示一个预览所选数据源的窗口，你可以在其中检查数据并更改一些导入设置。

此窗口包含以下选项：

*   **文件原始格式：** 此选项允许你选择用于生成文件的字符集。此例中的默认值是 `1252: 西欧 (Windows)`，你可以保持不变。

*   **分隔符：** 你可以选择用于分隔文件中数据的符号。由于这是一个逗号分隔文件，默认分隔符是逗号，这正是你在此例中需要的。

*   **数据类型检测：** Power Query 可以对导入的数据运行算法，以确定每列的数据类型。此选项允许你停止检查、检查前 200 行（默认值）或检查整个数据集。最佳选项通常是默认值。即使你计划更改列的数据类型，检查前 200 行也能帮助你发现任何问题（稍后会详细介绍）。对于像 `car_sales_data.csv` 这样的大型数据集，检查整个数据集会花费更长时间，你可以在进入 Power Query 编辑器后再检查数据质量。

*   **加载：** 此下拉菜单允许你将数据直接加载到 Excel 工作簿中，绕过 Power Query 编辑器。选项有 `加载` 和 `加载到`。如果你计划在 Excel 中使用 Python 来清理数据，并且不需要在 Power Query 编辑器中查看数据，可以使用 `加载到`。（我们将在本章稍后更详细地探讨此选项。）除非你需要在 Excel 中 Python 将使用的 DataFrame 之外，再在工作簿中保留一份数据副本，否则不应使用此下拉菜单中的 `加载` 选项。

*   **转换数据：** 此选项会带你进入 Power Query 编辑器，你可以在其中使用用户界面 (UI) 来检查数据质量并执行转换。你通常会使用此选项，而不是 `加载` 或 `加载到`。

*   **取消：** 你可以单击此选项以取消导入并返回 Excel 工作簿。

你可以接受窗口顶部选项的默认设置，然后单击底部的 **转换数据**。Power Query 编辑器屏幕将出现，如 图 7-11 所示。在接下来的章节中，我们将重点介绍屏幕的各个部分，同时探索可用的功能。

![Power Query 编辑器完整显示，car_sales_data 查询显示在中心。功能区上可见“主页”选项卡。屏幕左侧是“查询”窗格，右侧是“查询设置”窗格。窗口底部是数据集的描述，显示“9 列，999+ 行”，以及消息“基于前 1000 行的列分析。”](img/f07xx011.jpg)

**图 7-11** Power Query 编辑器

### 允许 Power Query 为你执行转换

Power Query 可以自动执行一些数据转换。在 图 7-11 中，你可以看到数据的第一行已被提升为列标题，并且已检测到各列的数据类型。数据类型由每个标题中列名左侧的符号表示。`ABC` 符号表示列数据类型为文本。

图 7-11 右侧显示的“查询设置”窗格包含一个名为 `已应用步骤` 的列表。Power Query 处理表，你可以始终通过单击 `已应用步骤` 列表中的 `Source` 步骤来访问第一个表。要查看在该步骤中创建的表，请单击 **Source**，你将看到一个类似于 图 7-12 所示的表。

![Power Query 编辑器的顶部部分。在“查询设置”窗格中已选择 Source 步骤。公式栏显示 M 代码。car_sales_data 查询中的数据显示为文本，标题位于第一行。](img/f07xx012.jpg)

**图 7-12** 查看 Source 步骤

Power Query 使用 M（混合）代码。在 图 7-12 中，你可以在公式栏中看到 `Source` 步骤的以下 M 代码：

```
= Csv.Document(File.Contents("C:\Chapter 7 Resources\car_sales_data.csv"),
[Delimiter=",", Columns=9, Encoding=1252, QuoteStyle=QuoteStyle.None])
```

本书中的示例不需要你编写任何 M 代码。Power Query UI 的设计旨在让你无需创建或理解 M 代码即可执行许多有用的转换。你现在需要知道的是，每个步骤都会转换现有表并返回一个新表。当你将鼠标悬停在某个步骤上时，会看到步骤名称旁边有一个 `X`。如果你意外创建了一个错误的步骤，可以单击该步骤旁边的 `X` 将其删除。要查看删除步骤时会发生什么，请删除 图 7-13 中所示的 `Changed Type` 步骤。此步骤通过分析前 200 行数据来确定列类型。

![注意图标。](img/note.jpg) 注意

请记住，如果你阅读的是本书的印刷版，你将只能看到黑白文本和图表。但如果你在工作簿中跟着操作（我们强烈建议这样做），你将看到本章中提到的所有颜色。

![已应用步骤列表显示。它列出了三个步骤：Source、Promoted Headers 和 Changed Type。Changed Type 步骤左侧出现一个红色 X。](img/f07xx013.jpg)

**图 7-13** 要删除一个步骤，请单击步骤名称左侧出现的红色 `X`。

![注意图标。](img/note.jpg) 注意

在从 `已应用步骤` 列表中删除步骤之前，请记住你无法使用 `Ctrl+Z` 来撤销该操作。如果你意外删除了一个步骤，你需要从 UI 中重新创建它。

在 图 7-14 中，你可以看到 `Changed Type` 步骤已被删除。

![Power Query 编辑器的顶部部分。Changed Type 步骤不再出现在已应用步骤列表中。表中的所有列——包括 Data 列——都使用文本数据类型。](img/f07xx014.jpg)

**图 7-14** Changed Type 步骤已被删除。

要重新创建 `Changed Type` 步骤，你可以单击某列的 `ABC` 图标，然后从下拉菜单中选择所需的数据类型，如 图 7-15 所示。

![为 Date 列显示的数据类型下拉菜单。](img/f07xx015.jpg)

**图 7-15** 每个列标题左侧的图标会显示一个下拉菜单，允许你选择该列的数据类型。

从下拉菜单中选择 **日期** 作为 `Date` 列的数据类型，Power Query 会创建一个 `Changed Type` 步骤，该步骤仅更改 `Date` 列的数据类型（参见 图 7-16）。

![公式栏和表数据。在“查询设置”窗格中，已应用步骤列表中添加了一个 Changed Type 步骤。](img/f07xx016.jpg)

**图 7-16** 通过更改 `Date` 列的数据类型，你手动创建了一个仅更改 `Date` 列数据类型的 `Changed Type` 步骤。

![注意图标。](img/note.jpg) 注意

图 7-16 中的日期显示为 `dd/mm/yyyy` 格式，因为我们的区域设置为英国。



你可以一次性更改多个列的数据类型。执行此操作时，必须将它们全部设置为相同的数据类型，尽管它们最初可以是不同的数据类型。要查看其工作原理，请按住 `Ctrl` 键并选择 `Sale Price`、`Commission Rate` 和 `Commission Earned` 列标题，然后在 `Transform` 选项卡上，单击 `Data Type` 下拉菜单并选择 `Decimal Number`（参见 图 7-17）。

![在 Power Query 中，已选中 Sale Price、Commission Rate 和 Commission Earned 列。功能区显示 Transform 选项卡选项。已打开 Data Type 下拉菜单，并高亮显示了 Decimal Number。](img/f07xx017.jpg)

**图 7-17** 你可以使用 `Transform` 选项卡上的 `Data Type` 下拉菜单来更改列的数据类型。

列标题现在显示十进制数字图标，并且 `Changed Type` 步骤已更新以包含此更改（参见 图 7-18）。

![这些列现在显示为十进制数字。公式栏中的 M 代码提到了每个具有新数据类型的数据列。仍然只有一个 Changed Type 步骤，并且它已用此新更改进行了更新。](img/f07xx018.jpg)

**图 7-18** 数据类型更改已包含在 `Changed Type` 步骤中。

你可以用这种方式构建自己的 `Changed Type` 步骤，但使用 Power Query 算法通常更容易。要查看其工作原理，请删除 `Changed Type` 步骤，然后通过选择任何列标题并按 `Ctrl+A` 来选择所有列。然后转到 `Transform` 选项卡并选择 `Detect Data Type`。Power Query 会对选定的列运行算法。图 7-19 显示了结果：与你开始时相同的 `Changed Type` 步骤。

![所有列都被选中。Transform 选项卡上的 Detect Data Type 选项被高亮显示。](img/f07xx019.jpg)

**图 7-19** `Detect Data Type` 可用于所有列。

![注意图标。](img/note.jpg) 注意

如前所述，本章不会涵盖所有可能的转换，但我们将在示例中重点介绍任何必要的转换。

### 使用“视图”选项卡检查数据质量

即使你选择不使用 Power Query 来转换数据，你也应该了解可以从 `View` 选项卡访问的有用功能，以检查数据质量（参见 图 7-20）。

![显示了 Power Query 的 View 选项卡。它包括标记为 Layout、Data Preview、Columns、Parameters、Advanced 和 Dependencies 的部分。每个部分至少包含一个可选择的选项。](img/f07xx020.jpg)

**图 7-20** `View` 选项卡

`View` 选项卡上的第一个选项 `Query Settings` 是一个按钮，你可以单击它来切换 `Query Settings` 窗格的显示和隐藏，如果你不小心关闭了该窗格，这会很方便。同样，第二个选项 `Formula Bar` 允许你切换公式栏的显示和隐藏。例如，如果你不想看到 Power Query 生成的 M 代码，你可能想将其关闭。

`View` 选项卡的 `Data Preview` 部分是你检查数据的地方。例如，你可以选中 `Column Quality` 复选框，以查看每列中汽车销售数据的相关信息（参见 图 7-21）。

![Column Quality 复选框被选中，数据表中每个列标题下出现三个垂直点，显示有效、错误和空单元格的百分比。](img/f07xx021.jpg)

**图 7-21** `Column Quality` 复选框允许你在列标题下查看数据质量指示器。

每个标题下的线条也表示该列中数据的质量。如果一列中的所有数据都有效，则列标题下会有一条绿线；如果存在空单元格，则列标题下的部分线条将显示为灰色以显示分布情况。如果数据包含错误，你可能还会在列标题下看到表示未知错误的绿色短划线或表示意外错误的红色短划线。未知意味着该列中存在错误，并且无法确定其余数据的质量。确定一列中数据的质量称为 *列分析*。

你可能还记得，当你第一次查看 Power Query 编辑器时，窗格底部会显示一条关于用于确定列质量的行数的消息。图 7-22 放大了关于列分析设置的此消息。

![Power Query 编辑器底部的栏显示消息“Column profiling based on top 1000 rows”。](img/f07xx022.jpg)

**图 7-22** 列分析的设置显示在 Power Query 编辑器的底部。

如果你想对整个数据集进行列分析，请单击此消息并选择另一个设置：`Column Profiling Based On Entire Data Set`（参见 图 7-23）。根据你正在分析的数据集中的行数，此过程可能需要一些时间，因为它会导致 Power Query 检查整个数据集中的空值和错误。对于本书中的示例，你应将设置保留为 `Column Profiling Based on Top 1000 Rows`。

![显示了 Power Query 编辑器底部的栏被选中，并显示了更改列分析的选项：Column Profiling Based on Top 1000 Rows 和 Column Profiling Based on Entire Data Set。](img/f07xx023.jpg)

**图 7-23** 可以从 Power Query 编辑器底部的栏更改列分析的设置。

如果你将鼠标悬停在特定列的列质量数据上，将出现一个弹出框，显示分析数据集中值质量的数值分布（参见 图 7-24）。

![显示了 Car Model 列的列质量信息。一个弹出框显示每个部分的行数和一个省略号（三个点）以访问另一个菜单。](img/f07xx024.jpg)

**图 7-24** 通过将鼠标悬停在列的列质量数据上，你可以获取更多信息。

你可以单击列质量弹出框底部的省略号 (...) 菜单，以查看清理数据的选项（参见 图 7-25）。在 Power Query 中完成任务时，通常有不止一种可能的路径。省略号菜单提供了另一种方式，以便在发现数据问题时快速解决它们。

![显示了 Car Model 列的列质量弹出框。省略号（三个点）菜单已打开，显示了复制或操作所选列中数据的选项。](img/f07xx025.jpg)

**图 7-25** 将鼠标悬停在列质量弹出框底部的省略号 (...) 菜单上，允许你访问一些数据清理选项。

`View` 选项卡上的下一个复选框是 `Column Distribution`，你可以选中它以查看可视化效果（参见 图 7-26）。

![View 选项卡上的 Column Distribution 选项被选中，数据表中每个列标题下都显示了列分布。列图表按降序排序，其中最高的列代表出现最频繁的值。每个可视化效果下方是不同值的计数和唯一值的计数。](img/f07xx026.jpg)

**图 7-26** `Column Distribution` 选项提供了唯一值和不同值的可视化表示。

列图表让你了解每个列中值重复的频率。你可以将鼠标悬停在可视化效果上以查看更多详细信息（参见 图 7-27）。



![列分布显示在“销售价格”列标题下方。列图表按降序排序，其中最高的条形代表出现频率最高的值。可视化下方是不同值的计数和唯一值的计数。弹出菜单显示每个计数占所选列所有值的百分比。弹出框上有一个省略号（三个点）菜单。该菜单已打开，显示用于复制或操作所选列中数据的选项。](img/f07xx027.jpg)

**图 7-27** 将鼠标悬停在列分布的可视化表示上，会显示更多信息以及一个省略号菜单，其中包含基于该列中的值操作数据的选项。

在此示例中，您可以看到不同值的数量占数据的 98%，这意味着在正在分析的数据（共 1,000 行）中，相同的销售价格重复出现的频率不高。970 个唯一的销售价格构成了所分析的 1,000 行中的 970 行，占所分析数据的 97%。

“视图”选项卡中“数据预览”部分的最后一个复选框是“列配置文件”复选框。当您选中它时，Power Query 会为您提供“列统计信息”和“值分布”部分，以提供更多信息（参见图 7-28）。

![表格的“车型”列被选中，并且“视图”选项卡上的“列配置文件”复选框已选中。数据行下方出现一个“列统计信息”框，显示与所选列数据类型相关的统计信息。“值分布”框显示一个条形图，指示每个车型的出现次数。](img/f07xx028.jpg)

**图 7-28** “列统计信息”框显示所选列的上下文统计信息。

![注意图标。](img/note.jpg) 注意

我们使用“车型”列来演示“列配置文件”复选框，因为统计信息无需滚动即可显示，这意味着您可以查看图 7-28 中的所有“列统计信息”值。

统计数据不是静态的；您可以与之交互。例如，您可以右键单击图表中的某个条形，以查看该值可用的转换（参见图 7-29）。

![为 F-150 条形显示了一个弹出菜单。还有一个包含“复制”、“文本筛选器”和“替换值”选项的菜单。“文本筛选器”的下拉菜单也已显示。](img/f07xx029.jpg)

**图 7-29** 将鼠标悬停在值分布条形图的条形上，可以查看更多数据，右键单击该条形会显示基于该值的转换菜单。

您可能已经注意到值分布图上可用的省略号菜单。它允许您更改列中值的分组方式。此菜单中可用的选项取决于数据类型。对于“汽车制造商”列，您可以按值（默认）或按文本长度进行分组（参见图 7-30）。更改“分组依据”选项允许您以不同的方式查看数据，而无需更改查询中的数据。

![值分布框上的省略号菜单已打开，显示“复制”和“分组依据”选项。在“分组依据”下，有进一步的“值”（当前分组已选中）或“文本长度”选择。](img/f07xx030.jpg)

**图 7-30** 值分布条形图上的省略号菜单允许您复制数据或按值或按文本长度进行分组。

### 检测和修复错误

现在我们已经了解了检查数据质量的各种方法，让我们介绍一个可以检测和修复的错误。通过单击列名旁边的 **123** 图标并选择 **文本**，将“销售价格”列的数据类型更改为文本。您可能会看到图 7-31 中所示的消息。

![“销售价格”列被选中。显示一个对话框；上面写着“所选列已有类型转换。您是要替换现有转换，还是保留现有转换并将新转换作为单独的步骤添加？”对话框底部是“替换当前项”、“添加新步骤”和“取消”按钮。](img/f07xx031.jpg)

**图 7-31** 将“销售价格”列的数据类型更改为文本会提示您将其添加到当前步骤或新步骤。

单击 **替换当前项**，然后右键单击“销售价格”列的第 6 行。将出现图 7-32 中所示的菜单。

![显示“销售价格”列，并且第六行的值被选中。显示上下文菜单，其中“替换值”选项被突出显示。](img/f07xx032.jpg)

**图 7-32** 单元格的上下文菜单允许您替换值。

选择 **替换值** 以打开“替换值”对话框。将“替换为”值更改为 **I am not a number**（参见图 7-33）。（这就是您引入我们之前提到的错误的地方。）

![显示“替换值”对话框。“要查找的值”下显示原始值，“替换为”下显示文本 I Am Not a Number。对话框底部是“确定”和“取消”按钮。](img/f07xx033.jpg)

**图 7-33** 在“销售价格”列中输入文本以生成错误

单击 **确定** 并查看结果，结果如图 7-34 所示。如您所见，第 6 行的值是 I Am Not a Number，“应用的步骤”框现在包含一个“已替换的值”步骤。

![显示“销售价格”列的顶部，第 6 行的值是 I Am Not a Number。“应用的步骤”框现在包含一个“已替换的值”步骤。](img/f07xx034.jpg)

**图 7-34** 第 6 行现在包含文本。

接下来，将“销售价格”列的数据类型更改为小数。如图 7-35 所示，第 6 行现在包含一个错误，“应用的步骤”框现在包含一个“已更改的类型 1”步骤。

![显示“销售价格”列的顶部，第 6 行的值是错误。“应用的步骤”框现在包含一个“已更改的类型 1”步骤。](img/f07xx035.jpg)

**图 7-35** 第 6 行现在包含一个错误。

列标题下的条形通常是绿色的，但现在是红色并带有绿色虚线，表示无法确定数据质量，因为发生了错误。要查找错误，请转到 **视图** 菜单并选中 **列质量**、**列分布** 和 **列配置文件** 复选框。图 7-36 显示了结果。

![显示数据表的三列：车型、年份和销售价格。“销售价格”列被选中，并显示“列统计信息”和“值分布”部分。统计信息显示一个错误，并且已检查 1,000 行。值分布图表未计算，“值分布”框包含消息“计算分布时遇到错误。”](img/f07xx036.jpg)

**图 7-36** 由于存在错误，无法显示分布。

通过右键单击“销售价格”列中的列质量信息，您可以打开列质量弹出框，您可以在其中看到有一个错误（参见图 7-37）。您可以单击省略号菜单，然后选择“替换错误”选项，将导致错误的文本更改为数值。

![警告图标。](img/caution.jpg) 警告

使用“删除错误”时要小心；如果您选择删除错误，您也将删除包含该错误的行的其余部分。

![显示列质量弹出框中的省略号菜单，“替换错误”选项被突出显示。](img/f07xx037.jpg)

**图 7-37** 可以替换导致错误的值。

### 为 Excel 中的 Python 准备数据



在将查询中的数据加载到 Excel 中的 Python 之前，我们需要进行一些更改以做好准备。首先，让我们将数据恢复到原始状态，然后加载连接，以便 Excel 中的 Python 可以读取它。

首先，我们需要从“应用步骤”列表中删除 `Changed Type1` 步骤和 `Replaced Value` 步骤。然后，单击“销售价格”列的 ABC 图标，并将其数据类型更改为十进制数字。当您看到“更改列类型”对话框（参见图 7-31）时，单击 **替换当前** 以替换当前“已更改类型”步骤中的转换。图 7-38 显示了进行这些更改后的数据和步骤。

![显示了 car_sales_data 查询，现在没有错误，只有三个步骤：Source、Promoted Headers 和 Changed Type。](img/f07xx038.jpg)

**图 7-38** `car_sales_data` 查询，没有错误，只有三个步骤

![注意图标。](img/note.jpg) 注意

您可能想知道为什么要在 Power Query 中清理数据，而不是在 Excel 工作簿中清理。在 Excel 中清理大型数据集可能需要大量时间和处理能力，而我们在此处理的数据集非常大。如果外部数据发生变化，我们还可以通过刷新 Power Query 查询来重复清理过程。

##### 使用分组依据计算数据行数

正如我们刚才所说，本例中我们处理的数据集非常大。事实上，您可能会惊讶于它包含的行数。要使用 UI 确定具体有多少行，请单击列标题选择“日期”列，转到“主页”选项卡，然后单击 **分组依据**。如图 7-39 所示，将出现“分组依据”对话框。

![图像](img/f07xx039.jpg)

**图 7-39** “分组依据”对话框

我们可以使用“分组依据”对话框让 Power Query 计算数据集中的行数。可用的操作之一是“计数行”（参见图 7-39）。如果我们可以对整个查询使用此操作，我们就可以计算所有行。当“分组依据”对话框首次出现时，选中的是“基本”格式。如果您改为选择 **高级** 单选按钮，对话框将发生变化，在“日期”选择旁边包含一个省略号菜单（参见图 7-40）。您可以单击省略号并选择 **删除** 以删除分组，并让 Power Query 计算所有行。

![显示了“分组依据”对话框。日期分组旁边的省略号菜单已打开，并且“删除”选项被突出显示。](img/f07xx040.jpg)

**图 7-40** 当“分组依据”对话框选中“高级”选项时，您可以删除日期分组。

单击 **确定**，Power Query 会花费一点时间来计算行数。图 7-41 显示了结果：共有 2,500,000 行。一个 Excel 工作表只能容纳 1,048,576 行，但 Power Query 没有最大行数限制，尽管它受限于计算机上可用的处理能力。

![car_sales_data 查询现在有一个“已分组的行”步骤。此步骤的结果是一个名为 Count 的列，其中包含值 2,500,000。](img/f07xx041.jpg)

**图 7-41** Power Query 已计算查询中的行数，结果为 2,500,000。

##### 使用筛选器减少数据集

既然您已经看到了查询中的行数，就可以删除 `Grouped Rows` 步骤了。我们之前说过，您在 Power Query 中可以处理的行数取决于计算机的处理能力——您可能已经体验过某些步骤处理数据时等待时间比预期要长。我们不需要所有这些行来探索 Excel 中的 Python，因此让我们引入一个筛选器，将行数减少到当前 2,500,000 行的一小部分。这将减少我们处理示例时的处理时间。

通过删除不必要的列和行来减少数据集应尽可能靠近数据源进行，以确保效率。“尽可能靠近数据源”是指在转换过程中尽早进行。如果不减少数据集，您将花费计算资源处理最终将被删除的数据。在这种情况下，我们将在 Excel 访问数据之前以及 Excel 中的 Python 将其加载到 DataFrame 之前减少数据。

我们将通过选择 2020 年至 2022 年制造的汽车来对此数据集进行抽样。为此，请选择“汽车年份”列标题旁边的筛选箭头，然后选择 2020、2021 和 2022 旁边的复选框，如图 7-42 所示。

![显示了“汽车年份”列的筛选下拉菜单。显示了所有年份的值，并且已选择 2020、2021 和 2022。](img/f07xx042.jpg)

**图 7-42** 对“汽车年份”列进行筛选

单击 **确定**，将创建一个名为“已筛选的行”的新步骤，如图 7-43 所示。此步骤选择您所选年份制造的汽车。现在，示例数据集包含超过 500,000 行。这仍然是一个大型数据集，但只有原始数据集大小的五分之一左右。

![注意图标。](img/note.jpg) 注意

您可以按照本章前面“使用分组依据计算数据行数”一节中描述的过程检查数据集中的行数。如果您这样做，请务必在继续之前删除“已分组的行”步骤。

![显示了 car_sales_data 查询。它现在仅包含 2020、2021 和 2022 年的汽车数据。“已筛选的行”步骤已添加到“应用步骤”列表中。](img/f07xx043.jpg)

**图 7-43** `car_sales_data` 查询已准备就绪，可以加载。

#### 在查询和 Excel 之间创建连接

我们现在有一个包含汽车销售数据子集的查询，这样我们就可以处理示例，而无需等待 Python 处理数据。要使查询可供 Excel 中的 Python 使用，请转到 **主页** 选项卡，单击 **关闭并加载** 下拉菜单，然后选择 **关闭并加载到**（参见图 7-44）。

![显示了“主页”选项卡的一部分。“关闭并加载”下拉菜单已打开，“关闭并加载到”选项被突出显示。描述为“将更改保存到此查询，关闭查询编辑器窗口，并指定加载结果的位置。”](img/f07xx044.jpg)

**图 7-44** “主页”选项卡上的“关闭并加载到”选项

当您加载查询时，如果您从“主页”选项卡的“关闭并加载”下拉菜单中选择“关闭并加载”而不是“关闭并加载到”，则 Power Query 的默认行为是为每个新查询创建一个新的 Excel 工作表，并将查询加载到该工作表上的 Excel 表中。如果您删除新查询的工作表并忽略任何警告，每个查询将被转换为仅连接查询。仅连接查询是可以被其他查询和 Excel 中的 Python 访问的查询，但数据不会加载到工作簿中。在图 7-45 中，`Categories` 是一个意外加载到工作簿的仅连接查询。删除工作表将解决此问题。

![显示了一个新工作表。关联的查询出现在“查询和连接”窗格中。一条弹出消息说“Microsoft Excel 将永久删除此工作表。是否要继续？”](img/f07xx045new.jpg)

**图 7-45** 如果您意外使用了“关闭并加载”而不是“关闭并加载到”，可以删除创建的新工作表，查询将转换为仅连接查询。

如图 7-46 所示，“查询和连接”窗格出现在 Excel 工作簿中，“导入数据”对话框也出现了。此对话框允许您选择如何加载查询。



![“查询和连接”窗格包含 car_sales_data 查询。“导入数据”对话框提供了“表”、“数据透视表”、“数据透视图”和“仅创建连接”选项。输出可以发送到现有工作表或新工作表，并且数据可以添加到数据模型。](img/f07xx045.jpg)

**图 7-46** Excel 工作簿中已打开“查询和连接”窗格，同时“导入数据”对话框也已打开。

“导入数据”对话框提供了将数据作为表、数据透视表或数据透视图加载到工作簿中的选项。由于你正在将数据用于 Excel 中的 Python，因此无需将其加载到工作簿中；事实上，不必要地将数据加载到工作簿中会降低工作簿的效率。因此，请选择 **仅创建连接** 选项，然后单击 **确定**。

“查询和连接”窗格显示 `car_sales_data` 查询现已准备好用于 Excel 中的 Python（参见图 7-47）。

![“查询和连接”窗格包含 car_sales_data 查询。查询下方显示“仅连接”。查询右侧是一个刷新符号。](img/f07xx046.jpg)

**图 7-47** “查询和连接”窗格显示 `car_sales_data` 查询和“仅连接”消息。

图 7-47 显示了“查询和连接”窗格中 `car_sales_data` 查询右侧的刷新符号。此查询链接到 `car_sales_data.csv` 文件。查询中的任何转换都不会更改基础数据，但如果基础数据发生变化，你可以通过单击刷新符号来更新查询。

![注意图标。](img/note.jpg) 注意

如果在从工作簿刷新仅连接查询时遇到任何问题，请在“查询和连接”窗格中双击该查询以访问 Power Query 编辑器。然后，你可以通过单击“主页”选项卡上的“刷新预览”选项从 Power Query 编辑器刷新数据。当你选择“关闭并加载”下拉菜单时，你将没有“关闭并加载到”选项。这不是问题，因为你已经指明这是一个仅连接查询。当你使用“关闭并加载”时，更新后的数据将从工作簿中的仅连接查询中获得。

在这个关于 Power Query 的入门部分中，你已经学习了开始探索使用外部数据与 Copilot、Excel 中的 Python 和 Power Query 所需的基础知识。在本章的其余部分，我们将看一些示例，演示如何在 Excel 中的 Python 中访问 Power Query 查询，并比较在 Power Query 中转换数据的过程与在 Excel 中的 Python 中转换数据的过程。

### 将汽车销售数据提取到 Excel 中的 Python

在本章开头，你看到目前无法将外部数据导入 Excel 中的 Python。将数据导入 Excel 中的 Python 的唯一方法是首先在 Excel 中加载连接。你已经了解了如何使用 Power Query 来实现这一点，并在将数据加载到 Excel 中的 Python 之前发现问题。我们已经创建了一个名为 `car_sales_data` 的查询，用于链接到 `car_sales_data.csv` 文件中的数据。现在，为了展示如何链接 Power Query 查询和 Excel 中的 Python，让我们继续使用汽车销售数据。

#### 要求 Copilot 将 Excel 中的 Python 与 Power Query 查询连接起来

我们将首先在 Power Query 和 Excel 中的 Python 中使用 Copilot。请记住，如果你可以访问 Copilot 按钮下的下拉菜单，你必须为这些练习选择“应用技能”。打开 Copilot 并使用此提示来访问我们创建的查询：**使用 Python 分析 Power Query 查询 `car_sales_data` 中的数据**。图 7-48 显示了 Copilot 对此提示的潜在响应。如你所见，Copilot 表示无法访问该查询，并引导你完成将数据加载到 Excel 工作表中，然后使用 `PY` 函数在数据上运行 Python 代码的基本步骤。

![注意图标。](img/note.jpg) 注意

你可用的 Excel 中的 Python 功能可能比此处显示的功能更高级。

![Copilot 通过要求用户将 Power Query 查询 car_sales_data 加载到 Excel 工作表中来响应分析 car_sales_data 查询的请求。](img/f07xx047.jpg)

**图 7-48** Copilot 无法访问 `car_sales_data` 查询。

理想情况下，我们希望 Copilot 从查询中创建一个 DataFrame 以获得完整的解决方案，但它没有这样做。此外，它的响应不准确：你不需要将数据加载到 Excel 工作簿中供 Python 读取。Excel 中的 Python 可以直接从 Power Query 查询中读取数据。

#### 创建 DataFrame 以访问 Power Query 查询

你可以在新的 Python 单元格（单元格 C10）中手动创建一个 DataFrame，如图 7-49 所示，方法是输入你在第 2 章中学到的以下代码：

```
df_car_sales_query=xl("car_sales_data")
```

![显示 Car_Sales_Data 工作表。“查询和连接”窗格已打开并包含 car_sales_data 查询。创建 DataFrame 的 Python 代码位于单元格 C10 的编辑栏中，单元格 C10 包含一个 DataFrame。](img/f07xx048.jpg)

**图 7-49** `car_sales_data` 查询可以提取到 Python 单元格中的 DataFrame 中。

如第 2 章中广泛讨论的那样，你可以通过单击 Excel 单元格 C10 中的 PY 图标来显示数据类型卡片，从而检查 DataFrame 的内容。由于这是一个大型数据集，除非你需要在工作簿中显示所有数据，否则切换到 Excel 值视图既不必要也不方便。图 7-50 显示了单元格 C10 中 DataFrame 的数据类型卡片。如你所见，它是一个 575524X9 的 DataFrame，数据的前五行和后五行显示在列标题下。

![显示单元格 C10 中 DataFrame 的数据类型卡片。它是一个 575524X9 的 DataFrame，数据的前五行和后五行显示在列标题下。](img/f07xx049.jpg)

**图 7-50** DataFrame `df_car_sales_query` 的数据类型卡片

#### 要求 Copilot 分析汽车销售数据

现在你有了一个包含 `car_sales_data` 查询数据的 DataFrame，请尝试以下 Copilot 提示：**使用 Python 分析 `df_car_sales_query` 中的数据**。

Copilot 应该能够定位数据并提供使用高级分析的选项。当你单击 **开始** 以使用快速对话模式时，Copilot 首先概述了图 7-51 中所示的合理计划。

![Copilot 解释了如何探索 df_car_sales_query 中的数据：“将探索 df_car_sales_query 中的数据以了解其结构和关键统计信息。将检查列名、数据类型以及前几行的预览。将生成摘要统计信息以识别趋势、异常值和需要深入分析的潜在领域。”](img/f07xx050.jpg)

**图 7-51** 分析 DataFrame `df_car_sales_query` 中数据的计划听起来很合理。

图 7-52 显示 Copilot 还创建了四个 Python 单元格，从单元格 A6 开始。你将看到数据中存在重复。

![显示 Copilot 创建的 Analysis 工作表。单元格 A6 的标题是“显示汽车销售数据的数据结构、预览和摘要统计信息”。在单元格 A6 中，Python 对象是一个元组。Copilot 窗格显示单元格 A6 的 Python 代码以及代码功能的描述。](img/f07xx051.jpg)

**图 7-52** 单元格 A6 包含用于描述数据结构、预览和摘要统计信息的 Python 代码。

![注意图标。](img/note.jpg) 注意



回顾你在第 2 章学到的 Python 语法以及第 6 章中的示例，你会知道元组无法显示为 Excel 值。这就是为什么单元格 A6 的预览没有提供更多信息。还有另一个问题：虽然函数`df_car_sales_query.info()`在其他平台上可以运行，但在这里它不会输出值，因为它通常只是将结果打印到平台上。这就是为什么 Excel 工作簿中的结果是`None`。

要查看关于数据的更多信息，你可以在单元格 C6 中输入以下 Python 代码来创建自己的信息 DataFrame：

```
info = df_car_sales_query.dtypes.to_frame('dtypes')
info['non_null'] = df_car_sales_query.count()
info['unique_values'] = df_car_sales_query.apply(lambda srs: len(srs.unique()))
info['first_row'] = df_car_sales_query.iloc[0]
info['last_row'] = df_car_sales_query.iloc[-1]
info['memory_usage'] = df_car_sales_query.memory_usage().sum()
info
```

图 7-53 显示了结果，其中数据类型卡片显示了更多信息。

![显示了 Copilot 创建的分析工作表的一部分。显示了一个 9x6 的 DataFrame 的数据类型卡片，其中包含关于 df_car_sales_query 的关键信息。](img/f07xx052.jpg)

**图 7-53** 你可以创建自己的`info()`函数版本。

函数`df_car_sales_query.head()`和`df_car_sales_query.describe(include='all')`返回了值，你可以将这些函数分别复制到 Python 单元格 E6 和 G6 中。你也可以查看数据类型卡片来检查你创建的 DataFrame 中的值（参见图 7-54）。

![显示了 Copilot 创建的分析工作表的一部分。显示了一个 11x9 的 DataFrame 的数据类型卡片，位于单元格 G6 中，其中包含关于 df_car_sales_query 的统计数据。](img/f07xx053.jpg)

**图 7-54** 你可以将单元格 A6 中的其他结果提取到单元格 E6 和 G6 中，以查看剩余信息。

Copilot 创建的下一个 Python 单元格是单元格 A15。它显示`None`，所以我们应该检查 Copilot 在这个单元格中输入了什么（参见图 7-55）。你已经知道`info()`函数在 Excel 中的 Python 中不起作用，因为没有返回任何值。我们已经在单元格 C6 中创建了自己的 Python 代码来显示此信息，因此工作表中的“显示汽车销售数据的数据结构和类型”部分是多余的。

![显示了 Copilot 创建的分析工作表的一部分。单元格 A15 包含值 None。Copilot 窗格显示此单元格中的 Python 代码再次使用了 info()函数。](img/f07xx054.jpg)

**图 7-55** 单元格 A16 的 Python 代码再次使用了`info()`函数。

现在让我们看看 Copilot 创建的下一个单元格，单元格 A19。这看起来也很熟悉，因为它是你从 A6 的元组复制到单元格 E6 的第二个 DataFrame（参见图 7-56）。Copilot 窗格显示 Python 代码使用了`head()`函数，这是单元格 A6 中代码的一部分。

![显示了 Copilot 创建的分析工作表的一部分。单元格 A19 包含一个 Python DataFrame。Copilot 窗格显示 Python 代码使用了 head()函数，这是单元格 A6 中代码的一部分。](img/f07xx055.jpg)

**图 7-56** 单元格 A19 中的 Python 代码使用了单元格 A6 中 Python 代码的一部分。

最后一个 Python 单元格 A31 也使用了单元格 A6 中的代码。Copilot 窗格显示此 Python 代码使用了`describe(include='all')`函数，这是单元格 A6 中代码的一部分（参见图 7-57）。

![显示了 Copilot 创建的分析工作表的一部分。单元格 A31 包含一个 Python DataFrame。Copilot 窗格显示 Python 代码使用了 describe(include='all')函数，这是单元格 A6 中代码的一部分。](img/f07xx056.jpg)

**图 7-57** 单元格 A31 中的 Python 代码使用了单元格 A6 中 Python 代码的一部分。

你可以看到 Python 在多个单元格中重复了代码。这种重复使得难以很好地了解数据。为了更好地了解情况，我们可以将我们在单元格 C6 中创建的 Python 代码移动到单元格 A15，并删除单元格 E6 和 G6。我们可以通过创建足够的空间、将单元格 A32 中的代码复制到单元格 A18 并调整单元格引用来为单元格 A15 创建一个预览部分。单元格 A18 中的 Python 代码是：

```
=IFERROR(A15.arrayPreview,A15.Python_str)
```

图 7-58 显示了结果。如你所见，单元格 A15 现在包含一个 Python DataFrame，并且在单元格 A15 下方添加了一个预览部分来显示该 DataFrame 中的数据。

![注意图标。](img/note.jpg) 注意

此代码的目标是显示 Python 单元格 A15 的`arrayPreview`；如果发生错误，则显示`Python_str`。Excel 函数`IFERROR()`目前无法捕获`#SPILL!`错误，因为它是一个关于结果输出的错误，而不是关于结果**计算**的错误。因此，如果你没有为`arrayPreview`溢出添加足够的空间，你将在此单元格中得到一个`#SPILL!`错误。

![显示了 Copilot 创建的分析工作表的一部分。单元格 A15 现在包含一个 Python DataFrame。在单元格 A15 下方添加了一个预览部分来显示该 DataFrame 中的数据。](img/f07xx057.jpg)

**图 7-58** 单元格 A15 使用了创建的 Python 代码来替代`info()`函数。

Copilot 将到目前为止执行的分析总结如下：

汽车销售数据包括日期、销售人员、客户姓名、汽车品牌和型号、年份、销售价格、佣金率和佣金收入等信息。共有 575,524 条记录，包含各种汽车品牌和型号，数据涵盖多年。如果你想探索特定的趋势或见解，请告诉我你感兴趣的内容。

接下来，我们将继续一个使用来自 OData 源的外部数据的新示例。不过，在继续之前，请将“Analysis”工作表重命名为**汽车销售数据快速分析**，并将其移动到“Car_Sales_Data”工作表的右侧。关闭 Copilot 窗格。（一旦使用 Power Query 提取了以下示例中的数据，你将开始与 Copilot 的新对话。）

### 使用 OData 服务访问 Northwind 数据

如前所述，我们现在将逐步介绍一个使用来自 OData 源的外部数据的示例。OData 指的是开放数据协议，OData 服务允许你访问实时数据，从而实现最新的报告。我们将研究使用 Power Query 从 Northwind OData 服务中提取数据，该服务在*[`services.odata.org/northwind/northwind.svc/`](https://services.odata.org/northwind/northwind.svc/)*公开可用。

在 SP Python in Excel Example Starter File 第 7 章.xlsm 工作簿中，打开**Northwind**工作表。然后转到**数据**选项卡，在**获取和转换**部分选择**获取数据**下拉菜单，然后单击**获取数据（预览）**选项（在你的版本中可能称为获取数据）。出现“获取数据”对话框（参见图 7-59）。在此示例中，我们将使用 OData 连接器，因此我们需要在“获取数据”对话框的搜索栏中搜索它。当我们在搜索栏中输入字母**O**时，Excel 会建议新的源，例如 OData、Odbc、Oracle 数据库和文件夹。

![显示了“获取数据（Power Query）”对话框。用户在搜索栏中输入了字母 O。Excel 建议了新的源 OData、Odbc、Oracle 数据库和文件夹。](img/f07xx058.jpg)

**图 7-59** 可以通过“获取数据（Power Query）”对话框找到 OData 连接器。

选择**OData**连接器。出现 OData 源对话框。输入 URL *[`services.odata.org/northwind/northwind.svc/`](https://services.odata.org/northwind/northwind.svc/)*，如图 7-60 所示。



![OData 源对话框已显示。已输入 Northwind 的 URL，并提供了添加更多部分的选项。还有一个标记为“包含开放类型列”的复选框。](img/f07xx059.jpg)

**图 7-60** OData 源对话框，已选择“高级”选项

![注意图标。](img/note.jpg) 注意

图 7-60 显示了 OData 源对话框中已选择“高级”选项。对于本示例，你不需要使用高级功能，但了解可用功能会很有帮助。选择“高级”后，你会获得几个额外的选项。例如，你可以输入 URL 部分以构成完整的 URL。你可能希望分部分输入 URL，例如，当 URL 的一部分存储在 Power Query 参数中时。你可以看到每个 URL 部分的数据类型下拉菜单，该类型可以是文本或参数。选择“高级”后，你还可以选择包含开放类型列。开放类型是一种具有动态属性的结构化类型，开放类型列是某些 OData 源的一项功能。

OData 源对话框的“URL 预览”部分显示了之前输入的完整 URL，并在 URL 无效时显示警告三角形。本例中没有警告，因此你可以假设 URL 是正确的，并单击 **“确定”** 继续。

另一个 OData 源对话框出现（参见图 7-61）。其标题包含 Northwind 数据库的 URL。由于你是首次访问该网站，系统会提示你指定访问方式。

![另一个 OData 源对话框已显示。Northwind 数据库的 URL 作为标题出现，对话框左侧显示了“匿名”、“Windows”、“基本”、“Web API”和“组织帐户”选项卡。还有一个用于选择应用访问级别的下拉菜单。Northwind 数据库 URL 的默认级别是 https://services.odate.org/。](img/f07xx060.jpg)

**图 7-61** 如果这是你首次连接到某个站点，必须指定访问方式。

你需要在此处输入的详细信息取决于你访问的数据。本示例中的数据允许公开访问，因此你应该使用匿名访问，并将此设置应用于网站的顶层。（对于安全数据，你需要咨询网络管理员以获取登录详细信息。）对于本示例，你可以使用默认设置并单击 **“连接”**。导航器对话框出现（参见图 7-62）。

![图像](img/f07xx061.jpg)

**图 7-62** 导航器对话框允许你选择多个数据源并创建多个查询。

当你可能从多个可能的数据源中提取数据时，可以使用导航器对话框进行连接。（当你访问 Excel 工作簿或数据库时，也会看到它。）

如图 7-62 所示，你可以选中“选择多个项目”复选框，以查看数据集中可用的表列表。你可以通过勾选它们来选择多个表。选择每个表会在对话框右侧提供该表的预览。如果预览中显示的日期较旧，或者你知道数据最近已更改，可以单击“刷新”图标（在右上角高亮显示）以刷新连接并再次提取数据。

![注意图标。](img/note.jpg) 注意

如果你连接的是关系数据库，可以选择一个或多个表，然后单击“选择相关表”按钮，以自动选择与你手动选择的表具有直接关系的所有其他表。

要继续我们的示例，请选择 **Categories** 表，然后单击 **“转换数据”**。如图 7-63 所示，Power Query 编辑器屏幕出现，其中包含 Categories 查询，该查询在“应用的步骤”列表中有两个步骤：源和导航。我们之前示例中的 car_sales_data 查询也出现在“查询”窗格中。

![Power Query 编辑器现在包含 Categories 查询，“应用的步骤”列表包括“源”和“导航”步骤。car_sales_data 查询也出现在“查询”窗格中。](img/f07xx062.jpg)

**图 7-63** Categories 查询已从 OData 源创建。

如果你单击 Categories 查询的 **“源”** 步骤，可以看到访问 OData 源的 M 代码，如图 7-64 所示。

![Power Query 编辑器显示 Categories 查询的“源”步骤以及访问 OData 源的 M 代码。](img/f07xx063.jpg)

**图 7-64** Categories 查询的“源”步骤访问 OData 源。

“源”步骤始终显示从中提取数据的数据或连接。在本例中，“源”步骤允许你访问导航器对话框中的任何表。“导航”步骤深入到其中一个表——在本例中是 Categories 表。

![注意图标。](img/note.jpg) 注意

任何使用导航器对话框的连接都将具有“源”步骤和“导航器”步骤。

你现在可以将此数据加载到“查询和连接”窗格中。转到 **“主页”** 选项卡，单击 **“关闭并加载”** 下拉菜单，然后选择 **“关闭并加载到...”**（就像你对 car_sales_data 查询所做的那样）。当“导入数据”对话框出现时，你可以选择如何加载数据。你在此处做出的选择仅适用于尚未定义加载状态的查询，因此在本例中，car_sales_data 查询的加载状态不会受此选择影响。对于本示例，该查询将仅由 Python 访问，因此在“导入数据”对话框中选择 **“仅创建连接”**，如图 7-65 所示，然后单击 **“确定”**。

![“导入数据”对话框已显示，并选择了“仅创建连接”。](img/f07xx064.jpg)

**图 7-65** 在“导入数据”对话框中，为仅由 Python 访问的查询选择 **“仅创建连接”**。

Excel 创建了仅连接查询 Categories，该查询可以提取到单元格 C10 中的 Python DataFrame，如图 7-66 所示。（在此图中，我们还选择显示数据类型卡。）

![在 Excel 工作簿中，Northwind 工作表已打开，单元格 C10 中有一个 DataFrame。数据类型卡已打开，显示一个 8x3 的 DataFrame，其中包含一个名为 CategoryName 的列。“查询和连接”窗格已打开，其中列出了两个仅连接查询：car_sales_data 和 Categories。](img/f07xx065.jpg)

**图 7-66** 一个 8x3 的 DataFrame 包含来自 Categories 查询的数据。

我们很快将使用 Copilot 和 Excel 中的 Python 处理这些数据，因此让我们通过使用以下 Python 代码在 C10 中创建一个新的 DataFrame 来进行准备：

```
df_nw_categories = xl("Categories")
```

#### 从同一个 OData 源创建另一个仅连接查询

在本节中，让我们从我们一直在处理的同一个 OData 源获取另一个表。为此，你可以使用与 Categories 表相同的过程，但还有另一种方法：你可以使用“最近使用的源”。你可以从 Power Query 编辑器访问最近使用的源，也可以从 Excel 功能区“数据”选项卡的“获取和转换数据”部分访问它们（参见图 7-67）。

![图像](img/f07xx066.jpg)

**图 7-67** 使用最近使用的源访问外部数据

要查看访问最近使用的源的工作原理，请转到 Excel 功能区 **“数据”** 选项卡的 **“获取和转换数据”** 部分，然后单击 **“最近使用的源”** 图标（看起来像一张纸前面有一个时钟）。“最近使用的源”对话框出现（参见图 7-68）。从对话框中列出的选项中选择 Northwind 数据库 URL。（你还应该看到上一个示例中的 car_sales_data 连接。此处的示例还显示了另一个源的连接。）



![显示“最近源”对话框。顶部连接是选中的 Northwind 数据库 URL。其下方是 car_sales_data.csv 连接。](img/f07xx067.jpg)

**图 7-68** 访问最近源

点击 **连接** 以再次连接到该 URL。由于连接详情已从上次连接中保存，您将直接进入导航器对话框（参见 图 7-69）。

![显示导航器对话框。左侧窗格显示 Northwind 表，其中 Alphabetical_list_of_products 表被选中。右侧显示该表的数据。](img/f07xx068.jpg)

**图 7-69** 您从“最近源”对话框进入导航器对话框。

选择 **Alphabetical_list_of_products**。不要点击“转换数据”，而是选择 **加载** 下拉菜单，然后选择 **加载到**。现在您将看到与 `car_sales_data` 和 `Categories` 相同的“导入数据”对话框。在“导入数据”对话框中，选择 **仅创建连接** 并点击 **确定** 以创建一个新查询。如 图 7-70 所示，“查询和连接”窗格现在列出了 `Alphabetical_list_of_products` 以及 `car_sales_data` 和 `Categories` 查询。

![显示“查询和连接”窗格，Alphabetical_list_of_products 现在是窗格中的第三个查询，位于 car_sales_data 和 Categories 之后。](img/f07xx069.jpg)

**图 7-70** 已创建第三个查询 `Alphabetical_list_of_products`。

让我们为 `Alphabetical_list_of_products` 设置 DataFrame。在单元格 C12 中输入以下 Python 代码：

```python
df_nw_products = xl("Alphabetical_list_of_products ")
```

`Alphabetical_list_of_products` 对于查询来说不是一个友好的名称。最好将其称为 `Products`。您可能认为这会导致单元格 C12 中的 Python 代码出错，因为 `xl()` 函数使用的是名称 `Alphabetical_list_of_products`，但 Excel 中的 Python 即使在名称更改后也会保留与查询的链接。要查看实际效果，请在“查询和连接”**窗格**中右键单击查询 **Alphabetical_list_of_products**，选择 **重命名**，然后输入新名称 **Products**。如 图 7-71 所示，单元格 C12 中用于创建 DataFrame 的 Python 代码也更新为新名称。

![显示“查询和连接”窗格，Alphabetical_list_of_products 已重命名为 Products。单元格 C10 和 C12 中有 DataFrame。编辑栏显示单元格 C12 的 Python 代码，现在引用的是 Products。](img/f07xx070.jpg)

**图 7-71** 当查询重命名为 `Products` 时，DataFrame 引用会自动更新。

现在，您可以合并或联接从 Northwind 数据库提取的查询，以在同一个 DataFrame 中获取产品和类别信息。然后，您就可以使用组合后的数据来生成洞察和可视化。

### 在 Power Query 与 Excel 中的 Python 之间执行转换

既然您正在使用 Power Query 从外部源提取数据，您在执行转换时有了更多选择。您可以在 Power Query 中合并数据，也可以使用 Excel 中的 Python 进行合并。但是，无论使用哪种方法，当您从外部数据源提取数据时，都应该检查数据质量。

在本章前面，您使用了 Power Query 基于算法检测列的数据类型，还手动更改了列数据类型。考虑到可用的算法以及您之前探索过的列质量功能，在 Power Query 中执行这些检查是合理的。如果您打算在分析之前缩减数据集，那么在加载数据之前在 Power Query 中完成此操作也是合理的。正如我们在本章前面所说，通过删除不必要的列和行来缩减数据集应尽可能靠近数据源进行。

您在哪里处理其他转换——例如，为了合并名字和姓氏而格式化姓名，或从日期列中提取日、年和月——取决于几个因素，包括以下几点：

*   如果您经常使用 Power Query，并且有现有的代码和函数可以加速此过程，那么使用它们是合理的。

*   如果您将同一个查询用于多个目的——例如创建 Excel 报告或数据透视表——那么在查询中一次性进行更改是合理的。

*   如果您需要以不同的方式使用同一个连接——例如，您将使用查询为 Excel 报告显示额外的列，但 Python 数据分析只需要特定信息——那么您会希望使用 Python 来缩减数据。

我们可以继续列举，但您已经明白了。

如果您发现本应在 Power Query 阶段进行更多更改，您可以返回查询并进行更改。随着经验的积累，您将学会在哪里执行转换。不要忘记 Copilot 也可以为您提供 Power Query 的 M 代码；如果您需要一些数据整理方面的帮助，只需向 Copilot 提出正确的问题即可。

对于我们要处理的 Northwind 示例，我们将展示两种合并数据的方法。

### 使用 Power Query 合并 Northwind 数据

要在 Power Query 中合并 `Products` 和 `Categories` 查询，请在“查询和连接”窗格中右键单击 **Products**，然后从上下文菜单中选择 **合并**（参见 图 7-72）。

![显示“查询和连接”窗格，Products 查询的上下文菜单已打开。合并选项被高亮显示。](img/f07xx071.jpg)

**图 7-72** 您可以通过在“查询和连接”窗格中右键单击查询来访问合并选项。

合并对话框出现。如 图 7-73 所示，查询已默认为 `Products`，并显示了 `Products` 表的列。

![显示合并对话框。Products 显示在屏幕的上半部分，并带有说明“选择表和匹配列以创建合并表”。屏幕下半部分有第二个表的空间，以及一个联接种类下拉菜单。](img/f07xx072.jpg)

**图 7-73** 合并对话框允许合并两个查询。

合并涉及通过指定联接类型来联接两个包含相关数据的查询——在 `Products` 和 `Categories` 查询的情况下是 `CategoryID` 列。有几种联接类型，我们稍后会讨论它们。在这种情况下，您将接受默认的联接种类设置“左外部”，它获取第一个（顶部）表中指定列的所有值，并在第二个（底部）表中选择的列中查找任何匹配的值。重要的是在每个表中选择相同数量的列，并且这些列应该是相同的数据类型，以便能够比较值。为 `Products` 和 `Categories` 选择 `CategoryID` 列，如 图 7-74 所示。

![注意图标。](img/note.jpg) 注意

您可以使用模糊匹配来使用相似的值作为联接链接——例如，联接算法可以使用模糊匹配将“Apple”和“apple”视为相同的值。

![显示合并对话框，Categories 查询在屏幕的上半部分，Products 查询在屏幕的下半部分。显示了联接种类下拉菜单，展示了六种不同的联接类型。](img/f07xx073.jpg)

**图 7-74** 合并数据有六种联接类型可用。

如 图 7-74 所示，有六种联接类型。图 7-75 显示了维恩图和描述，以帮助您更好地理解联接类型。在此示例中，我们使用左外部联接，因为它将为我们提供每个类别的类别数据和产品。



![图中展示了六个维恩图。其中，连接的数据用深色阴影表示。每个图都包含两个相交的圆圈 A 和 B。第一个图中，A 的全部区域被阴影覆盖，表示左外连接。第二个图中，B 的全部区域被阴影覆盖，表示右外连接。第三个图中，A 和 B 的全部区域都被阴影覆盖，表示完全外连接。第四个图中，只有交集部分被阴影覆盖，表示内连接。第五个图中，A 中除了与 B 相交的部分外都被阴影覆盖，表示左外连接。第六个图中，B 中除了与 A 相交的部分外都被阴影覆盖，表示右外连接。](img/f07xx074.jpg)

**图 7-75** 连接类型说明

在“合并”对话框中完成选择后，单击**确定**。Power Query 会创建一个合并查询，你可以将其重命名为 `ProductsInCategories`（参见图 7-76）。

![图像](img/f07xx075.jpg)

**图 7-76** Power Query 编辑器显示合并后的查询。

在图 7-76 中，Power Query 编辑器显示了来自 Categories 的数据和一个名为 Products 的列。Products 列包含表。Products 列标题右侧的高亮图标是展开图标。要查看来自 Products 查询的数据，请单击此图标。如图 7-77 所示，将出现一个包含 Products 中列列表的对话框。

![一个对话框显示了 Products 查询中的列名及其旁边的复选框。所有复选框均被选中。对话框底部有一个标记为“使用原始列名作为前缀”的复选框。](img/f07xx076.jpg)

**图 7-77** 从合并查询中选择数据

对话框底部有一个标记为“使用原始列名作为前缀”的复选框。仅当新列名与现有列名相同，并且你希望将新列与数据来源的表关联时，才需要选择此选项。在这种情况下，你可以取消选中“使用原始列名作为前缀”复选框和 `CategoryID`（因为该列已存在于 Categories 查询中），然后单击**确定**。`ProductsInCategories` 现在扩展为 69 行（参见图 7-78）。

![Power Query 编辑器显示 ProductsInCategories 查询。来自 Products 的数据已被展开，每个类别都有多行数据。屏幕底部的摘要显示有 13 列和 69 行。](img/f07xx077.jpg)

**图 7-78** 查询现在包含 13 列和 69 行。

你现在可以创建一个仅连接查询来保存你的工作。如果你愿意，现在就可以创建一个 Python DataFrame。接下来，我们将探讨如何在 Python 中合并数据——当然，是在 Copilot 的帮助下！

#### 在 Excel 中使用 Python 合并 Northwind 数据

你已经了解了如何使用 Power Query 合并数据，现在你准备好学习如何在 Excel 中使用 Python 合并数据了。在 Northwind 工作表中，打开 Copilot 窗格（通过单击**“主页”**选项卡上的 **Copilot**），然后输入以下提示：**合并 `df_nw_categories` 中的数据与 `df_nw_products` 中的数据**。

![注意图标。](img/note.jpg) 注意

如果你的 Excel 版本中 Copilot 按钮下有一个下拉菜单，你必须选择“应用技能”选项，而不是默认的“聊天”选项。

当 Copilot 提供使用高级分析时，单击**开始**以使用快速对话模式。

请注意，本示例中使用的提示比较模糊；它没有指定要合并的列或要使用的连接类型。Copilot 可以为你弄清楚。它首先分析数据以确定如何连接，并给你一个类似图 7-79 的响应。

![Copilot 创建的新 Analysis 工作表已显示。右侧显示的 Copilot 窗格描述了如何确定键。工作表中有部分显示两个 DataFrame 的列，并预览两个 DataFrame 的前几行。](img/f07xx078.jpg)

**图 7-79** Copilot 首先定位用于合并的键。

图 7-80 显示了同一 Analysis 工作表的第 45 到 57 行。你可以看到 Copilot 已确定正确的键并合并了数据。图 7-80 中的 Copilot 窗格总结了已完成的操作，并提示用户进行下一步请求。

![Copilot 创建的 Analysis 工作表已显示。右侧打开的 Copilot 窗格描述了 DataFrame 的合并方式。单元格 A46 的编辑栏包含将数据合并到新 DataFrame 中的 Python 代码。](img/f07xx079.jpg)

**图 7-80** Copilot 已创建用于合并 Products 和 Categories 的 Python 代码。

如果你查看单元格 A46 中 DataFrame 的数据类型卡片，你会看到它目前只显示五行。这是因为 Python 代码的最后一行是关于显示标题的：

```
#Merge products and categories on CategoryID
# Merge df_nw_products with df_nw_categories on 'CategoryID'
df_merged = pd.merge(df_nw_products, df_nw_categories, on='CategoryID', suffixes=('_product',
'_category'))
df_merged.head()
```

如果你删除此代码的最后一行并提交剩余代码，你可以看到合并后的 DataFrame 与之前合并查询的行数相同，都是 69 行（参见图 7-78）。图 7-81 显示了在 Excel 中使用 Python 合并的 DataFrame。

![Copilot 创建的 Analysis 工作表已显示。右侧打开的 Copilot 窗格描述了 DataFrame 的合并方式。单元格 A46 的编辑栏包含将数据合并到新 DataFrame 中的 Python 代码，预览现在显示有 69 行。](img/f07xx080.jpg)

**图 7-81** 我们已修改 Python 代码以完整显示合并后的 Products 和 Categories DataFrame。

现在你有了合并 Categories 和 Products 的代码，将其复制到 Northwind 工作表的 C14 单元格。从这个工作表，提示 Copilot 创建一个显示每个类别产品数量的表格。你可以使用以下提示：**按类别汇总产品数量**。Copilot 在 Analysis 工作表的 A64 单元格返回一个新的 DataFrame 以及预览（参见图 7-82）。A64 单元格的编辑栏显示了将数据分组到新 DataFrame 中的 Python 代码。

![Copilot 创建的 Analysis 工作表已显示。右侧打开的 Copilot 窗格描述了 DataFrame 中数据分组的结果。单元格 A64 的编辑栏包含将数据分组到新 DataFrame 中的 Python 代码。](img/f07xx081.jpg)

**图 7-82** Copilot 已创建用于数据分组的 Python 代码。

要重复此过程以包含供应商，你可以使用以下提示：**按类别和供应商汇总产品数量**。Copilot 在 A79 单元格生成另一个分组表，如图 7-83 所示。

![Copilot 创建的 Analysis 工作表已显示。单元格 A79 的编辑栏包含按类别和供应商将数据分组到新 DataFrame 中的 Python 代码。](img/f07xx083new.jpg)

**图 7-83** Copilot 已创建按供应商分组数据的 Python 代码。

接下来，通过输入以下提示，要求 Copilot 为每个 DataFrame 提供可视化：**为每个类别的产品数量以及按类别和供应商的产品数量创建可视化**。Copilot 生成一个 Python 图像对象，并在一个浮动图像中显示结果（参见图 7-84）。

![Copilot 创建的 Analysis 工作表已显示。右侧显示的 Copilot 窗格描述了创建的可视化及其解释方式。单元格 A97 的编辑栏包含创建图像的 Python 代码。](img/f07xx082.jpg)



**图 7-84** Copilot 创建了一个包含两个可视化的浮动图像。

Copilot 在单元格 `A97` 中创建了以下 Python 代码：

```python
#Visualize product counts per category and by category-supplier
plt.rcParams['font.family'] = ['Meiryo','Batang','TH SarabunPSK','SimHei','DejaVu Sans']
fig, axes = plt.subplots(2, 1, figsize=(10, 12))
# Bar chart for products per category
axes[0].bar(product_count_per_category['CategoryName_category'], product_count_per_category['ProductCount'], color='skyblue')
axes[0].set_title('Number of Products per Category')
axes[0].set_xlabel('Category')
axes[0].set_ylabel('Product Count')
axes[0].tick_params(axis='x', rotation=30)
# Pivot for heatmap
pivot_table = product_count_by_category_supplier.pivot(index='CategoryName_category', columns='SupplierID', values='ProductCount').fillna(0)
# Heatmap for products by category and supplier
sns.heatmap(pivot_table, annot=True, fmt='.0f', cmap='YlGnBu', ax=axes[1])
axes[1].set_title('Number of Products by Category and Supplier')
axes[1].set_xlabel('Supplier ID')
axes[1].set_ylabel('Category')
plt.tight_layout()
plt.show()
```

此示例演示了你可以使用 Excel 中的 Copilot 和 Python 轻松创建在 Excel 中难以创建的可视化（例如，在 Excel 中创建热力图很麻烦，需要大量条件格式）。此示例还演示了使用 `pivot()` 函数创建 Python 数据透视表是多么容易。

![Note icon.](img/note.jpg) 注意

此示例展示了在 Python 单元格中创建的两个图表——柱状图和热力图——并显示为一个浮动图像。如果你希望图表显示在两个单独的图像中，可以自己分割代码或寻求 Copilot 的帮助。

#### 从 Copilot 的分析创建 Northwind 仪表板

为了讲述数据故事并辅助业务决策，演示文稿通常包含可视化仪表板，以快速识别趋势和问题。为了创建一个展示 Copilot 所执行分析的仪表板，让我们将 `Analysis1` 工作表中的一些有趣信息复制到 `Northwind` 工作表：

*   将 `Analysis1!A64` 复制到 `Northwind!C16`。

*   将 `Analysis1!A79` 复制到 `Northwind!C18`。

*   将 `Analysis1!A97` 复制到 `Northwind!C20`。

为了创建一个令人印象深刻的 Northwind 数据摘要，请点击 `Northwind` 工作表中单元格 `C20` 的**插入数据**图标，然后选择**在单元格上方显示绘图**。移动浮动图像，使可视化内容显示在 Python 单元格 `C16`、`C18` 和 `C20` 上方。该图像将工作簿接收者可能不理解的 Python DataFrame 隐藏在可视化内容下方，而这些可视化内容才是工作簿接收者感兴趣的。图 7-85 展示了结果：一个显示每个类别产品数量的柱状图和一个显示按类别和供应商划分的产品数量的热力图。

![显示 Northwind 工作表。它现在包含一个显示每个类别产品数量的柱状图和一个显示按类别和供应商划分的产品数量的热力图。](img/f07xx083.jpg)

**图 7-85** Northwind 工作表上的可视化讲述了 Northwind 数据的故事。

![Note icon.](img/note.jpg) 注意

在此示例中，你学习了如何在 Copilot 的帮助下，使用 Excel 中的 Power Query 和 Python 来提取和合并数据。在这种情况下，数据来自同一来源，但只要指定用于连接数据的键，你就可以合并任何查询或 DataFrame。

现在你已完成此示例，请将 `Analysis` 工作表重命名为 **Northwind 快速分析**，并将其移动到 `Northwind` 工作表的右侧。

### 使用 Copilot、Excel 中的 Python 和 Power Query 清理 Kaggle Adventure Works 数据

在分析数据以产生有助于指导业务的见解时，如果使用的数据包含错误或不一致，结果将不可靠。我们已经了解了如何在 Power Query 中检查和修复数据质量。在此示例中，我们将使用 Copilot 和 Excel 中的 Python 来清理使用 Power Query 提取的数据。

在本书的可下载资源中，找到 Excel 工作簿 **KaggleAdventureWorks.xlsx**，你将用作此示例的源文件。确保此文件与 第 7 章 工作簿位于同一文件夹中。

![Note icon.](img/note.jpg) 注意

使用 Power Query 时，你并不限于使用同一文件夹中的文件，但这样做更容易跟随示例操作。此外，在处理其他位置的外部源时，请记住网络延迟可能会影响处理时间。

打开 **Adventure Works** 工作表。然后转到**数据**选项卡，在**获取和转换**部分选择**获取数据**下拉菜单。将出现“获取数据 (Power Query)”对话框，提供多种数据源选项（参见 图 7-86）。

![显示“获取数据 (Power Query)”对话框。新建源选项包括文本/CSV、Excel 工作簿、PDF 和文件夹。](img/f07xx084.jpg)

**图 7-86** Excel 工作簿数据源连接器在“获取数据 (Power Query)”对话框中可用。

在“获取数据 (Power Query)”对话框中，选择 **Excel 工作簿**，在浏览器中找到并选择 **KaggleAdventureWorks** 文件，然后单击**导入**。

![Tip icon.](img/tip.jpg) 提示

如果收到指示文件正在使用的错误消息，请在导入前关闭该文件。早期版本的 Power Query 要求源文件关闭，但一些较新版本即使在源文件打开时也可以导入文件。

将出现 Navigator 对话框，显示 `KaggleAdventureWorks.xlsx` 中可用的四个工作表。选中“选择多项”框，并选择 `Region` 和 `Sales` 工作表（参见 图 7-87）。

![显示 Navigator 对话框。左窗格顶部的文件夹与工作簿同名。文件夹图标下有四个工作表图标：Product、Region、Reseller 和 Sales。已选择 Product 和 Sales，右窗格中的预览显示区域数据。](img/f07xx085.jpg)

**图 7-87** Navigator 对话框显示源工作簿的内容。

正如你在 第 2 章 中所学，为 Python 准备数据时，最好使用定义的区域或表。此示例的数据当前输入在工作表上，但未组织好。Power Query 将把数据转换为表。请记住，Power Query 中的每个步骤都会生成一个新表。

此示例的目的之一是展示 Copilot 与 Excel 中的 Python 如何处理格式不正确的数据。让我们从创建查询开始。在 Navigator 对话框中（参考 图 7-87），单击**加载**下拉菜单，然后单击**关闭并加载到**。在出现的“导入”对话框中，选择**仅创建连接**，然后单击**确定**。“查询和连接”窗格现在显示你有两个新查询，总共六个查询（参见 图 7-88）。

![显示“查询和连接”窗格。现在有六个查询，全部显示为仅连接查询。](img/f07xx086.jpg)

**图 7-88** 现在有六个查询，包括 Products 和 Sales。

你需要创建两个 Python 单元格，以允许 Excel 中的 Python 访问新 `Region` 和 `Sales` 查询中的数据。在 `C10` 中，输入以下 Python 代码：

```python
df_aw_region = xl("Region")
```

在单元格 `C12` 中，输入以下 Python 代码：

```python
df_aw_sales = xl("Sales")
```

如果你查看数据类型卡中的 `Region` 数据，你会发现它看起来组织得不太好（参见 图 7-89）。`df_aw_region` DataFrame 只有一列包含所有数据。这不是正确的格式。你可以使用 Power Query 来整理它，或者你可以请求 Copilot 帮助你。



![图中展示了 Adventure Works 工作表的一部分。`df_aw_region` 的数据类型卡片显示这是一个 11x1 的 DataFrame，所有数据都在一列中，且标题未被提升。](img/f07xx087.jpg)

**图 7-89** `df_aw_region` DataFrame 只有一列，其中包含了所有数据。

要使用 Copilot 整理数据格式，请输入以下提示：**使用 Python 清理 `df_aw_region` 中的数据**。当 Copilot 提议使用高级分析时，点击 **开始** 以使用快速对话模式。Copilot 随后会生成一个计划，如 图 7-90 所示。

![图中展示了 Copilot 创建的分析工作表的一部分。Copilot 建议检查并标准化数据，并在 A6 中创建了一个新的干净 DataFrame。](img/f07xx088.jpg)

**图 7-90** Copilot 理解了“清理数据”的含义。

Copilot 为单元格 A6 生成了以下用于清理数据的 Python 代码：

```
#Clean and standardize df_aw_region
# Standardize column names
cleaned_df = df_aw_region.copy()
cleaned_df.columns = cleaned_df.columns.str.strip().str.lower().str.replace(' ', '_')
# Remove duplicate rows
cleaned_df = cleaned_df.drop_duplicates()
# Check and handle missing values (simple fill or drop, depending on context)
missing_summary = cleaned_df.isnull().sum()
# For columns with all missing values, drop them
cols_all_missing = missing_summary[missing_summary == len(cleaned_df)].index
cleaned_df = cleaned_df.drop(columns=cols_all_missing)
# For columns with some missing values, fill with appropriate value (mean for numeric, mode for
categorical)
for col in cleaned_df.columns:
    if cleaned_df[col].isnull().any():
        if cleaned_df[col].dtype in [np.float64, np.int64]:
            cleaned_df[col] = cleaned_df[col].fillna(cleaned_df[col].mean())
        else:
            cleaned_df[col] = cleaned_df[col].fillna(cleaned_df[col].mode()[0])
cleaned_df.head()
```

这段代码执行了彻底的数据清理。通过它，Copilot 整理了列名、移除了重复项、检查了缺失值等等。当 Copilot 完成数据清理后，单元格 A6 的下一部分 Python 代码将数据转换为一致的表格格式，使其更容易创建可视化。图 7-91 展示了数据现在的样子。

![图中展示了 Copilot 创建的分析工作表的一部分。Copilot 通过将数据拆分到正确的列中，完成了清理过程。](img/f07xx089.jpg)

**图 7-91** Copilot 将数据转换为可用的列。

Copilot 为单元格 A18 生成了以下用于将数据拆分为列的 Python 代码：

```
#Split and reformat df_aw_region into proper columns
# Split the single column into separate columns using tab as the delimiter
split_df = cleaned_df['column1'].str.split('\t', expand=True)
# Use the first row as header, then drop it from the data
split_df.columns = split_df.iloc[0]
split_df = split_df.drop(0).reset_index(drop=True)
# Show the cleaned and properly structured DataFrame
split_df.head()
```

通过结合 Copilot 在分析工作表上为单元格 A6 和 A18 创建的 Python 代码，你可以在 Adventure Works 工作表的单元格 E10 中为 Product 查询创建一个新的、已清理和拆分的 DataFrame。这是合并后的代码：

```
#Clean and standardize df_aw_region
# Standardize column names
cleaned_df = df_aw_region.copy()
cleaned_df.columns = cleaned_df.columns.str.strip().str.lower().str.replace(' ', '_')
# Remove duplicate rows
cleaned_df = cleaned_df.drop_duplicates()
# Check and handle missing values (simple fill or drop, depending on context)
missing_summary = cleaned_df.isnull().sum()
# For columns with all missing values, drop them
cols_all_missing = missing_summary[missing_summary == len(cleaned_df)].index
cleaned_df = cleaned_df.drop(columns=cols_all_missing)
# For columns with some missing values, fill with appropriate value (mean for numeric, mode for
categorical)
for col in cleaned_df.columns:
    if cleaned_df[col].isnull().any():
        if cleaned_df[col].dtype in [np.float64, np.int64]:
            cleaned_df[col] = cleaned_df[col].fillna(cleaned_df[col].mean())
        else:
            cleaned_df[col] = cleaned_df[col].fillna(cleaned_df[col].mode()[0])
#Split and reformat df_aw_region into proper columns
# Split the single column into separate columns using tab as the delimiter
split_df = cleaned_df['column1'].str.split('\t', expand=True)
# Use the first row as header, then drop it from the data
split_df.columns = split_df.iloc[0]
df_clean_aw_region = split_df.drop(0).reset_index(drop=True)
```

如 图 7-92 所示，`df_aw_sales` DataFrame 现在已组织成列，数据看起来一致。

![图中展示了 Adventure Works 工作表的一部分。`df_aw_sales` 的数据类型卡片显示这是一个 57851x10 的 DataFrame，数据看起来一致并已组织成列。](img/f07xx090.jpg)

**图 7-92** `df_aw_sales` DataFrame 已组织成列。

现在你已经完成了数据整理，让我们看看 Copilot 能用你的 DataFrame 做什么。让我们从要求 Copilot 回答一个关于销售数据的问题开始。输入以下提示：**使用 `df_aw_sales` 预测未来的销售趋势**。图 7-93 中显示的 Copilot 响应表明单元格 A30 中存在 Python 错误，并且数据可能存在问题。

![图中展示了 Copilot 创建的分析工作表的一部分。单元格 A30 中存在一个 Python 错误，Copilot 已报告数据可能存在一个问题。](img/f07xx091.jpg)

**图 7-93** Copilot 遇到了一个问题。

Copilot 建议了以下提示：请求预览 `df_aw_sales` 以检查 'OrderDate' 和 'Sales' 列中是否存在缺失或无效数据。如果你选择此选项，Copilot 会检查数据并返回一个可能的解决方案，如 图 7-94 所示。

![图中展示了 Copilot 创建的分析工作表的一部分。单元格 A34 中有一个新的 DataFrame，它专注于 Order Date 和 Sales 列。在 Copilot 窗格中，Copilot 已识别出这些列中的数据必须首先进行转换。有一个建议的提示，要求 Copilot 转换数据。](img/f07xx092.jpg)

**图 7-94** Copilot 建议了一个解决方案。

Copilot 已在提示“将 'OrderDate' 从 Excel 序列号转换为日期时间格式并清理 'Sales' 值”中提出修复数据格式。如果你选择此选项，Copilot 会转换数据并创建一个新的 DataFrame，如 图 7-95 所示。

![图中展示了 Copilot 创建的分析工作表的一部分。单元格 A51 中有一个新的 DataFrame，它专注于 Order Date 和 Sales 列，这些列现在已转换为合适的格式。](img/f07xx093.jpg)

**图 7-95** Copilot 已成功清理数据。

Copilot 为单元格 A51 生成了以下用于数据清理的 Python 代码：

```
#Clean and preview 'OrderDate' and 'Sales' columns in df_aw_sales
# Convert 'OrderDate' from Excel serial to datetime
sales_clean = df_aw_sales.copy()
sales_clean['OrderDate'] = pd.to_datetime('1899-12-30') + pd.to_timedelta(sales_clean
['OrderDate'], unit='D')
# Clean 'Sales' values: remove $ and commas, convert to float
sales_clean['Sales'] = sales_clean['Sales'].replace('[\$,]', '', regex=True).astype(float)
# Preview cleaned columns
display_cols = sales_clean[['OrderDate', 'Sales']].head(10)
display_cols
```

为确保使用正确的格式，你可以修改原始提示，现在使用以下措辞：**使用 `display_cols` 预测未来的销售趋势**。现在数据格式正确，Copilot 生成了一个可视化（参见 图 7-96）。

![图中展示了 Copilot 创建的分析工作表的一部分。单元格 A66 中有一张新图片，并显示了一张历史销售和未来 30 天销售预测的浮动图片。](img/f07xx094.jpg)



### 总结

在本章中，你学习了使用 Power Query 将外部数据提取到 Excel 中的 Python 的基础知识。你还学习了如何从查询创建 DataFrame，然后使用 Excel 中的 Copilot 来帮助分析数据。当你阅读本书时，Copilot 可能已经能够直接从 Power Query 查询创建 DataFrame，而无需你先将其加载到 DataFrame 中。

虽然你可以使用 Excel 中的 Python 配合 Copilot 来转换数据，但正如你在本章最后一个示例中所看到的，数据质量是获得令人印象深刻且可靠结果的关键。如果你学会识别诸如金额列未存储为 Python 浮点数或日期存储为 Excel 序列号等问题，你将能更好地发现并清除数据中的问题。通过学习 Python 和 Power Query 中的数据清洗与转换技术，你将能更好地在将数据作为查询加载之前发现问题并消除导致错误的因素。（有关 Excel 和 Python 如何存储数字和日期的更多信息，请参阅第 2 章。）

本章展示了在快速对话模式下使用 Copilot，但别忘了你也可以使用深度思考模式来获取外部数据的概览或调查特定问题。

## 尾声

虽然本书涵盖了大量的代码、提示和解释，但关于 Excel 中的 Python、Copilot 和 Power Query，还有更多内容需要学习。正如你现在所理解的，这个工具包使你能够生成复杂的分析和令人印象深刻的见解。

通过学习本书中的示例，你所获得的知识不仅仅是技术熟练度。这本入门读物为你提供了所需的信息，以便在你使用 Copilot 和 Power Query 访问 Excel 中的 Python 时，探索可用的功能。Excel 中 Python 的功能正在迅速发展。Anaconda 和 Microsoft 持续增强 Python 在 Excel 中的能力，包括改进的性能、更丰富的可视化以及更直观的协作功能。关注更新和新功能将确保你保持在技术前沿。

既然你已经知道如何以更快的速度和更高的复杂度分析数据，你应该考虑探索以下内容：

*   **高级数据可视化：** 使用 `Matplotlib` 和 `seaborn` 等 Python 库，超越 Excel 传统的图表工具，以更好地解释和呈现你的信息。

*   **机器学习、高级预测分析和数据科学：** 超越基础的提取、转换和加载（ETL）工具，驾驭你的数据。通过练习，你可以使用 `scikit-learn`（又名 `sklearn`）、`pandas` 和 `NumPy` 等库，以及 Google 的 `TensorFlow` 等 AI 开源软件，在工作簿中直接创建复杂的统计分析、构建预测模型，甚至构建机器学习管道。

*   **开发 Python 驱动的仪表板：** 你已经在本书的示例中创建了一些简单的仪表板，但这只是使用 Excel 中的 Python 结合可刷新的 Power Query 连接器来获取多种外部数据集所能实现的仪表板功能的冰山一角。

*   **尝试 Copilot 不断发展的功能：** Copilot 可以生成 Excel 公式、M 代码和 Python 代码，并提供根据你的组织需求量身定制的智能建议。你应该持续关注 Copilot 的持续开发和不断演进的功能。

*   **自动化和生产力：** 你可以使用 Python 代码和 Excel 的公式引擎开发自己的脚本和自定义函数，以简化重复性任务。通过进一步阅读，你可以集成其他 Microsoft 365 应用程序来安排工作流程、触发事件，并设计稳健的多步骤流程，从而节省数小时的手动工作。

*   **协作和共享：** 通过实施共享增强型 Python 工作簿的最佳实践，你可以确保你的解决方案对同事和利益相关者来说是可访问且足够灵活的。



在一个对人工智能潜力如此警惕的世界里，你在本书中培养的技能将使你处于一个极佳的位置，能够在使用 Copilot 和 Power Query 在 Excel 中运用 Python 时，增加价值、应对复杂挑战并识别潜在机遇。

如果说近期电子表格技术的创新速度告诉了我们什么，那就是这并非最后一章。相反，它是一本新书——甚至是一个新时代的序言。我们只能做出有根据的猜测，但趋势表明，未来将创造以下所有可能性：

*   **更深度的 AI 集成：** 我们可以期待 Excel、Python 和 AI 之间出现更进一步、更深度的连接，使得在工作簿内部原生部署高级模型、自动化数据推理以及接收智能建议变得越来越可能。AI 需要一个计算引擎，而 Python 可能正好能提供它。

*   **思考得更深：** “深入思考”模式将随着时间的推移而改进，提供比当前软件更好的概览、更深刻的见解和更可靠的输出。

*   **增强的协作：** 随着云平台的发展，共享和协作处理由 Python 驱动的 Excel 工作簿应该会变得更加无缝，从而简化跨地域、技能组合和组织的团队协作。

*   **扩展的库支持：** 正如第 3 章所述，Python 在 Excel 中目前仅触及了当今可用的庞大 Python 库库的冰山一角。Microsoft、Anaconda 和开源社区正在迅速扩展可在 Excel 中安全高效运行的 Python 库集合，为分析、可视化和连接打开了新的大门。

*   **无代码和低代码增强：** Excel 中的 Python 和 AI 将变得更加直观。没有编码能力的用户应该很快就能掌握你在本书中学到的全部功能和灵活性。

你正处于前沿。但你必须保持在那里。运用你在本书中学到的一切，不要害怕犯错。你总可以再次尝试，就像 Copilot 在你重复提问时所做的那样！

## 索引

### 数字

*   `1×1 ndarray`，44

*   2-Clause BSD 许可证，168

*   3-Clause BSD 许可证，168

*   `3×1 ndarray`，45

*   `3×3 ndarray`，44

*   `3×6 DataFrame`，85

*   `8×3 DataFrame`，303

*   24×1 DataFrame，84

*   75×7 DataFrame，85

*   “2010−2019：深度学习的崛起”，188

### 符号

*   `#`，用于注释，22

*   `*`（星号），用于重复字符串，107

*   `\`（反斜杠），用于换行，37

*   `==` 布尔运算符，113

*   `<` 布尔运算符，113

*   `>` 布尔运算符，113

*   `!=` 布尔运算符，113

*   `,`（逗号分隔符），用于变量，109

*   `{}`（花括号），用于字符串，108

*   `[]`（方括号）

    *   与换行，38

    *   用于列表，28

    *   用于 Python 对象，21

    *   与 `reshape()` 一起使用，247

### A

*   加载项，访问，6

*   附加许可证，升级至，13。*另请参阅* 许可证

*   高级分析。*请参阅* Copilot 和 Excel 中的 Python

*   高级数据可视化，329

*   高级预测分析，329

*   AI（人工智能）

    *   聊天机器人，191–193

    *   Copilot 交互，186–187

    *   判别式，190

    *   ELIZA 聊天机器人，188

    *   演进，188–189

    *   通用 AI，189

    *   生成式，190

    *   有用性，185–187

    *   整合到 Excel 中，4

    *   狭义 AI，189

    *   NLP（自然语言处理），190

    *   OpenAI，191

    *   预测式，190

    *   提示词，190–191

    *   类型，189–193

*   `Alphabetical_list_of_products` 查询，305–306

*   Anaconda, Inc.，7

*   Anaconda 平台，131

*   分析数据，4，7–8。*另请参阅* 数据

*   `and`（或 `False and True`）布尔运算符，113

*   ANN（人工神经网络），189

*   反连接，84，309

*   Apache 许可证，版本 2.0，168

*   应用技能选项，8

*   AR（自回归）模型，161

*   ARIMA（自回归积分滑动平均）模型，161

*   数组示例，42–45

*   数组。*另请参阅* 动态数组；水平数组；ndarrays；溢出数组

    *   对齐和乘法，43–44

    *   使用 NumPy 库定义，35–45

    *   示例，42–45

    *   查看属性，39–41

*   星号（`*`），用于重复字符串，107

*   Astrophy Python 库，Microsoft 推荐，163

*   自动化和生产力，329

*   平均值。*请参阅* 移动平均图

*   轴，用于列和行，86

*   Azure，194

### B

*   反斜杠（`\`），用于换行，37

*   条形图示例

    *   Matplotlib 预加载库，146–152

    *   seaborn 预加载库，156

*   条形图，在 Copilot 中返回，218

*   beautifulSoup4 Python 库，Microsoft 推荐，163

*   `#BLOCKED!` 错误代码

    *   允许连接体验，93–94

    *   计算资源错误，94

    *   连接限制超出，94

    *   每日配额超出，94

    *   限制超出，94

    *   登录失败，94

    *   不支持，94

    *   出现情况，92–93

    *   Python 函数已禁用，95

*   书籍支持，xx

*   布尔值用于 True/False 值，113–114

*   箱线图示例，152–153

*   `#BUSY!` 错误代码，出现情况，95

### C



# *CALC! 错误代码，出现于*，95–96

# 立即计算选项，59

# 计算选项，58–61

# 计算顺序，27

# 汽车销售数据。*另请参阅* 数据

*   分析，294–299
*   数据关系，259–262
*   提取到 Excel 中的 Python，292–299
*   格式化列名，257–259
*   洞察与仪表板，252
*   请求数据概览，253–256

# `car_sales_data 查询`

*   筛选的行，289
*   刷新符号，291
*   三个步骤且无错误，286

# `Car_Sales_Data` 工作表，252，266

# `car_sales_data.csv` 文件，271

# 大小写敏感性，20，26

# 单元格引用，使用单元格引用识别 Python 单元格，57

# 单元格。*另请参阅* Python 单元格

*   连续区域，50–54
*   DataFrame，54–58
*   具有命名区域的单元格，61–64
*   Python 计算，58–61
*   引用 DataFrame，54–58
*   引用动态数组，70–71
*   查看，41
*   使用，47–50

# 具有命名区域的单元格，61–64

# 图表，在 Copilot 窗格中返回，215。*另请参阅* 数据透视图可视化；推荐的图表

# 聊天机器人响应，潜在问题，192

# 聊天机器人

*   GPT（生成式预训练 Transformer），191
*   概述，191–192
*   Transformer 模型，191–193

# ChatGPT

*   功能，192–193
*   流行度，192
*   发布，191

# 清理和拆分 DataFrame，322

# 清理数据，133。*另请参阅* pandas 预加载库

# 关闭并加载下拉菜单，76

# 代码，开始新行，22

# 编程语言，4–5。*另请参阅* Python 代码

# 协作与共享，329–330

# 颜色，在 Python 代码中使用，178

# 列名，格式化，257–259

# 列

*   更改数据类型，276–277
*   移除，86
*   选择，67
*   对 DataFrame 求和，108

# 逗号分隔符（`,`），与变量一起使用，109

# 命令，识别，23

# 逗号，用于跳过参数，136

# 注释，使用，22

# 配套内容，xix

# 已完成文件，xix

# 复数，112–113。*另请参阅* 数字

# 条件表达式，125

# `#CONNECT!` 错误代码

*   出现于，96
*   资源不可用，97
*   服务不可用，96
*   无法上传，97

# 连接体验，关闭，93

# 仅连接查询。*另请参阅* Power Query 查询；查询

*   类别，303
*   从 OData 源创建，304–306
*   刷新，292

# 上下文菜单，在 Python 编辑器中打开，183

# 连续区域，50–54

# Copilot

*   访问，194
*   分析汽车销售数据，294–299
*   协助业务任务，216–219
*   清理 Kaggle Adventure Works 数据，317–328
*   对话模式，224
*   数据要求，198
*   深度研究模式，224
*   在 Excel 中启用，196–197
*   不断演进的能力，329
*   免费版本，194–195
*   生成区域统计信息，327
*   线性回归模型，260–262
*   合并 DataFrame，327
*   概述，7–9，193–196
*   生成 Python 代码，228–230
*   提示建议，324
*   Excel 中的 Python 和 Power Query 查询，292–293
*   快速模式，224–231
*   请求数据概览，253–256
*   对提示的响应，8
*   针对性提示，209–216
*   深度思考模式，224，232–241
*   跟踪项目，218
*   将数据转换为列，322
*   用于决策，218–219
*   用于修改结果，250–252
*   版本，193–194
*   仪表板可视化，9
*   财务报告可视化，216–217

# Copilot 高级分析，获得最佳结果，224–225

# Copilot 和 Excel 中的 Python。*另请参阅* Excel 中的 Python

*   高级分析，222–224
*   结合使用，221–222
*   仪表板，263–264
*   基于计划与实际销售的预测，242–252
*   深度思考对话模式，224

# Copilot 应用技能窗格，8



*   Copilot 聊天记录，访问，250–251

*   Copilot for Dynamics 365，194

*   Copilot for Microsoft 365，193

*   Copilot for Power Platform，193

*   Copilot 图标，202–203

*   Azure 中的 Copilot，194

*   Excel 中的 Copilot，196–197。*另请参阅* Excel

*   Copilot 菜单，从中选择提示，203

*   Copilot 窗格

    *   添加图像菜单选项，207

    *   向数据添加列，211

    *   应用按钮，204

    *   询问代理选项，208

    *   图表，215，217

    *   启用和禁用网页内容，208

    *   输入提示，204

    *   文件类型，207

    *   格式规则，203

    *   生成 Excel 公式，212

    *   了解，199–209

    *   洞察，200，204–205，212–214

    *   打开，199

    *   选项，206

    *   数据透视图可视化，205–206

    *   在其中显示的数据透视表，201

    *   从这里开始分析，199–200

    *   切换 Copilot 选项，209

    *   针对性提示，209–216

*   Copilot Pro 许可证，195–196

*   Copilot Security，194

*   Copilot Studio，194

*   Copilot 生成的 Python 洞察，移动，244–249

*   复制

    *   洞察，231

    *   Python 单元格，57

    *   Python 单元格到工作表，244–245

    *   Python 代码到单元格，245–249

*   使用循环计数，125–126

*   Coursera，188

*   CP4E（面向所有人的计算机编程），2

*   创建引用图标，151

*   创建表对话框，66

*   CRM（客户关系管理），194

*   .csv 文件，遇到的错误，267

*   Ctrl 键。*请参阅* 键盘快捷键

*   花括号（`{}`），与字符串一起使用，108

### D

*   仪表板

    *   创建，263–264

    *   为 Northwind 创建，316–317

*   数据。*另请参阅* 分析数据；汽车销售数据；缺失数据；Northwind 数据

    *   在 Power Query 查询中访问，71–79

    *   清理，133，321

    *   插入，29–30

    *   准备，133

    *   存储在 Excel 表中，64–68

    *   存储在字符串中，106–109

*   数据分析，使用 Excel 进行，3–5。*另请参阅* pandas 预加载库

*   数据关系，259–262

*   数据科学，329

*   数据选项卡，获取和转换数据部分，71，73

*   数据类型卡片

    *   作为 DataFrame，52

    *   作为浮点数，48

    *   查看，30–31，40

*   数据类型卡片，查看，41

*   数据可视化，329

*   `[#Data]` 表引用，68

*   数据清理 Python 代码，325

*   创建信息 DataFrame，295–296

*   DataFrame。*另请参阅* pandas DataFrame；统计 DataFrame

    *   使用它们访问 Power Query 查询，293–294

    *   检查其内容，294

    *   清理和拆分，322

    *   作为连续区域，50

    *   创建，303

    *   为仪表板创建，263

    *   将 Excel 数据提取为，53

    *   将表提取到，69

    *   连接，85

    *   合并，327

    *   引用，54–58

    *   引用其元素，79–83

    *   引用其中的行，82

    *   用于选定行，81

    *   对列求和，108

*   日期格式，118，276

*   日期，存储和使用，116–120

*   datetime 对象，49，117–119

*   DAX 编码语言，4

*   十进制数，使用其简化，111

*   决策，使用 Copilot 进行，218–219

*   *装饰器*函数，183。*另请参阅* 函数；Python 函数

*   `df_aw_region DataFrame`，320

*   `df_car_sales_query`，分析其中的数据，294

*   `df_car_sales_query.info()` 函数，295

*   `dict` 对象，256

*   字典，创建和使用，120–122

*   判别式 AI，190

*   DNN（深度神经网络），189

*   drop 命令，86

*   `dropna()` 函数，134

*   动态数组工作表，打开，70

*   动态数组，引用，70–71。*另请参阅* 数组

### E

*   `elif` 条件表达式，125

*   ELIZA 聊天机器人，188

*   `else` 条件表达式，125

*   ERP（企业资源规划），194

*   勘误，xx

*   错误代码。*另请参阅* Excel 中的 Python

    *   `#BLOCKED!`，92–95

    *   `#BUSY!`，95

    *   `#CALC!`，95–96

    *   `#CONNECT!`，96–97

    *   `#FIELD!`，102–103

    *   `IndentationError`，39



### F

*   `Faker` Python 库，微软推荐，163

*   `False`/`True` 值，布尔值，113–114

*   `#FIELD!` 错误代码，92，102–103

*   字段属性选项，30

*   文件，在 Python 代码中的含义，130

*   `fillna()` 函数，135–136

*   财务报告，使用 Copilot 创建可视化，216–217

*   财务数据查询，提取到 DataFrame，77

*   财务数据表，数据预览，74

*   `float()` 函数，110

*   浮动图像。*另请参阅* 图像对象

    *   访问，150

    *   显示，246

    *   插入，151

*   浮点数，数据类型卡片作为浮点数，48

*   预测，基于计划和实际销售额，242–252

*   预测示例，分析数据，251–252

*   编辑栏，与 Excel 中的 Python 对比，176

*   公式选项卡

    *   转到，14

    *   重置功能，60–61

*   从 Excel 工作簿连接器，73

*   `fstring`，使用，108

*   全外部连接，309

*   函数。*另请参阅* 装饰器函数；Excel 函数；Python 函数

    *   `float()`，110

    *   `head()`，297

    *   `iloc()`，82

    *   `int()`，110

    *   `np.array`，40

    *   `strftime()`，119

    *   `type()`，109

*   模糊匹配，308

### G

*   GenAI（生成式 AI），190

*   通用 AI，189

*   获取和转换数据部分，数据选项卡，71，73

*   获取数据（Power Query）对话框，72，318

*   获取更多高级计算链接，17

*   入门功能，16

*   GitHub Copilot，194

*   GLS（广义最小二乘法），160

*   转到符号选项，Python 编辑器，183

*   GPT（生成式预训练 Transformer），191

*   GPU（图形处理单元），189

### H

*   `head()` 函数，297

*   标题选项，与 Excel 数据一起使用，46

*   `[#Headers]` 表引用，68

*   Hello World 示例，20–22，25–26，106

*   提示，显示，15

*   水平数组，144。*另请参阅* 数组

### I

*   `if` 条件表达式，125

*   `IFERROR()` 函数，298

*   `iloc()` 函数，82

*   图像对象，创建，148。*另请参阅* 浮动图像

*   图像，在 Python 编辑器中查看，181–182

*   `imbalanced-learn` Python 库，微软推荐，164

*   沉浸式 AI 集成，330

*   导入数据对话框，76–77，291

*   Python 代码的缩进，39

*   `IndentationError`，39

*   索引，115–116

*   `info()` 函数，创建其版本，296–298

*   初始化窗格，打开，34–35

*   内部连接，309

*   `input()` 函数，23–24，179–180，266

*   插入数据图标，29–30

*   插入数据菜单，31

*   插入 Python 按钮，点击，14–17。*另请参阅* Python

*   插入选项，66

*   洞察，复制，231

*   `int()` 函数，110

*   IntelliSense，26，180

*   `iPython` Python 库，微软推荐，164

### J

*   `j` 复数单位，113

*   连接链接，308

*   用于合并数据的连接，309

### K

*   Kaggle Adventure Works 数据，清理，317–328

*   Kaggle 网站，252，268–269



### L

*   `labels`，与图表一起使用，152
*   `语言和区域`设置，117
*   `左反连接`，84，309
*   `左外连接`，309
*   `库`支持，330。*另请参阅* 预加载的 Python 库；Python 库
*   `许可`
    *   `Copilot Pro`，195–196
    *   概述，12–13
    *   推荐的 Python 库，168–169
*   `换行`，在 Python 中添加，36–39
*   `线性回归`，251，260–262
*   `LinearRegression()`函数，248
*   `LinearRegression`模块，导入，246
*   `列表`。*另请参阅* 唯一列表值
    *   向列表添加数据，32
    *   向列表添加值，32
    *   输入列表，28–34
    *   嵌套列表，33
*   `循环`，使用循环计数，125–126
*   `低代码`和`无代码`增强功能，330
*   `lower()`函数，127
*   `小写`，127

### M

*   `M`编程语言，4，274
*   `MA`（移动平均）模型，161
*   `机器学习 (ML)`，188，329
*   `手动计算选项`，61
*   `数学运算符`，110
    *   箱线图示例，152–153
*   `Matplotlib`预加载库。*另请参阅* 图表
    *   条形图示例，146–152
    *   描述，35，132
    *   概述，145–146
    *   `plt.bar()`函数，146–147
    *   小提琴图示例，154–155
*   `Matplotlib` Python 库，微软推荐，164
*   `MAX`计算，65
*   `MAX`公式，67
*   `mean()`函数，138
*   `merge`函数，在 pandas 中使用，85
*   `合并`选项，查询和连接窗格，307–308
*   合并的查询，重命名，310
*   `合并`
    *   数据框，327
    *   过程，84
*   `Microsoft Copilot`。*另请参阅* Copilot 与 Excel 中的 Python
    *   访问，194
    *   分析汽车销售数据，294–299
    *   协助业务任务，216–219
    *   清洗 Kaggle Adventure Works 数据，317–328
    *   对话模式，224
    *   数据要求，198
    *   `深度研究`模式，224
    *   在 Excel 中启用，196–197
    *   不断发展的功能，329
    *   免费版本，194–195
    *   生成区域统计信息，327
    *   线性回归模型，260–262
    *   合并数据框，327
    *   概述，7–9，193–196
    *   生成 Python 代码，228–230
    *   提示词建议，324
    *   Excel 中的 Python 和 Power Query 查询，292–293
    *   `快速`模式，224–231
    *   请求数据概述，253–256
    *   对提示词的响应，8
    *   针对性提示词，209–216
    *   `深入思考`模式，224，232–241
    *   跟踪项目，218
    *   将数据转换为列，322
    *   用于决策，218–219
    *   用于修改结果，250–252
    *   版本，193–194
    *   仪表板可视化，9
    *   财务报告可视化，216–217
*   `Microsoft Copilot`与 Excel 中的 Python
    *   高级分析，222–241
    *   结合使用，221–222
    *   计算预测，242–252
    *   洞察和仪表板，252–264
*   `Microsoft 反馈`，5
*   `缺失数据`，136。*另请参阅* 数据
*   `MIT 许可证`，169
*   `ML`（机器学习），188，329
*   `mlxtend` Python 库，微软推荐，164
*   *《蒙提·派森的飞行马戏团》*，1
*   “最受欢迎的应用程序（2025 年），”192
*   `移动平均`图，236–237

### N

*   `命名区域`，61–64
*   `NaN`（非数字）值，86
*   `nan`值，86
*   `狭义人工智能`，189
*   `导航器`对话框，319
*   `ndarrays`。*另请参阅* 数组
    *   显示其 Excel 值，162
    *   使用 NumPy 重塑，142–145
    *   使用，40–41，44
*   `嵌套列表`，33
*   `NetworkX` Python 库，微软推荐，164
*   `NLP`（自然语言处理）
    *   解析，190
    *   词干提取，190
    *   文本分词，190
*   `NLTK` Python 库，微软推荐，164
*   `无代码`和`低代码`增强功能，330
*   `Northwind`数据。*另请参阅* 数据
    *   根据 Copilot 的分析创建仪表板，316–317
    *   使用 Power Query 合并，307–311
    *   使用 Excel 中的 Python 合并，311–316




*   以及 OData 服务，299–303

*   Northwind OData 服务，299

*   `not`（或 not True）布尔运算符，113

*   `np.array` 函数，40

*   `np.array` 参数，144

*   `np.dot()` 函数，42–43，45

*   数字，使用数字类型存储，109–113。*另请参阅* 复数；随机数

*   数值型 ndarray，42–45

*   数值变量，添加逗号分隔符，109。*另请参阅* 变量

*   NumFOCUS 非营利组织，129

*   NumPy 预加载库

    *   `copy`（布尔）参数，141

    *   使用其定义数组，35–45

    *   描述，132

    *   `dtype` 参数，141

    *   `like` 参数，142

    *   `ndmin` 参数，142

    *   `object` 参数，141

    *   `order` 参数，142

    *   参数，141–142

    *   塑造 `ndarray`，142–145

    *   `subok`（布尔）参数，142

*   NumPy Python 库，微软推荐，164

### O

*   对象。*请参阅* Python 对象

*   OData 连接器，查找和选择，299–300

*   OData 源，创建仅连接查询，304–306

*   OData 源对话框，300

*   OData 服务

    *   Categories 查询，302

    *   Navigator 对话框，301，305

    *   Categories 查询的源步骤，302

    *   用于访问 Northwind 数据，299–317

*   OLS（普通最小二乘法），160–162

*   OpenAI，191

*   "OpenAI 与微软建立独家计算合作伙伴关系，共同构建新的 Azure AI 超级计算技术"，191

*   "Excel 中的开源库和 Python"，163

*   操作系统，xx

*   "我们对通用人工智能未来的愿景"，191

### P

*   pandas DataFrame，将 Excel 数据提取到其中，46。*另请参阅* DataFrame

*   pandas 预加载库。*另请参阅* 数据清洗；数据分析

    *   `*` 参数，133

    *   添加移动平均列，138

    *   `axis` 参数，133

    *   计算滚动平均值，139

    *   更改返回的数据，140

    *   值列，136

    *   描述，35

    *   `how` 参数，134

    *   `inplace`（布尔）参数，134–135

    *   `merge` 函数，85

    *   参数，133–134

    *   percentiles 参数，139–141

    *   `read.csv()` 函数，267

    *   滚动窗口，138

    *   可扩展性，139

    *   `subset` 参数，134

    *   `thresh`（整数）参数，134

*   pandas Python 库，微软推荐，165

*   参数，跳过，136

*   Parkin, Tim，2

*   部分计算选项，59

*   部分字符串，使用索引提取，115–116。*另请参阅* 字符串

*   percentiles 参数，139–141

*   PIL 许可证，169

*   Pillow Python 库，微软推荐，165

*   数据透视图可视化，205–206。*另请参阅* 图表；推荐的图表

*   数据透视表

    *   在 Copilot 窗格中显示，201

    *   针对性提示，209–210

*   plotnine Python 库，微软推荐，165

*   图表。*另请参阅* Matplotlib 预加载库

    *   自定义，147

    *   在 Copilot 中显示，231

    *   使用标签，152

*   `plt.title()` 函数，160

*   多项式回归，251

*   幂运算符，110

*   Power Pivot，4

*   Power Query

    *   取消选项，273

    *   用于转换的“更改的类型”步骤，275–276

    *   更改列的数据类型，276–277

    *   清洗数据，280

    *   清洗 Kaggle Adventure Works 数据，317–328

    *   列分布选项，280–281

    *   列配置文件复选框，281

    *   列质量复选框，278

    *   列统计信息框，281

    *   使用 Excel 连接查询，290–292

    *   计算数据行数，286–288

    *   数据预览选项，278

    *   数据质量和“视图”选项卡，278–282

    *   数据源，272

    *   数据类型检测选项，272–273

    *   分隔符选项，272

    *   检测数据类型，277

    *   省略号 (.) 菜单，280，282

    *   错误更正，285

    *   错误检测和更正，283–285

    *   在 Excel 2010 中，4

    *   从工作簿中提取数据，84

    *   文件原始格式选项，272

    *   功能，270

    *   模糊匹配，308

    *   “获取数据”下拉菜单，270

    *   分组依据对话框，286–288

    *   联接链接，308

    *   用于合并数据的联接，309

    *   加载选项，273

    *   合并 Northwind 数据，307–311

    *   命名合并后的查询，310

    *   概述，269–273

    *   执行转换，274–277





*   在 Excel 中为 Python 准备数据，286–289
*   使用筛选器缩减数据集，288–289
*   替换错误选项，285
*   替换值，283–284
*   统计数据，282
*   Text/CSV 连接器，271
*   转换数据选项，273
*   转换，274–277，306–307
*   值分布条形图，282
*   Power Query 编辑器，显示，75，273
*   Power Query 查询。*另请参阅* 仅连接查询；查询
    *   访问其中的数据，71–78
    *   使用 DataFrame 访问，293–294
*   Power Query 工作表，打开，77
*   预测性 AI，190
*   预测分析，329
*   预加载的 Python 库。*另请参阅* 库支持；Python 库
    *   Matplotlib，132
    *   NumPy，132
    *   pandas，132
    *   预览，34–35
    *   seaborn，132
    *   statsmodels，132
*   Prince Python 库，微软推荐，165
*   `print()`命令，113，179。*另请参阅* Python print 命令
*   隐私设置对话框，93–94
*   生产力与自动化，329
*   项目
    *   在 Python 代码中的含义，130
    *   使用 Copilot 跟踪，218
*   `PY()`函数
    *   Hello World 示例，20–22
    *   语法，18
*   `[PY]`，外观，21
*   PyPI 网站，引用集合，130
*   PyTables Python 库，微软推荐，165
*   Python。*另请参阅* Excel；插入 Python 按钮
    *   在 Excel 中访问，11–13
    *   添加换行符，36–39
    *   大小写敏感性，20，26
    *   为结果编写代码，247
    *   直接输入到单元格中，18
    *   历史，1–2
    *   与 Excel 集成，5–9
    *   关键特性，3
    *   解决实际问题，87
    *   在 Excel 中使用标准版本，12
*   “Python 作为 Excel 脚本语言”，5
*   Python 计算，执行，58–61
*   Python 单元格。*另请参阅* 单元格
    *   复制到工作表，244–245
    *   显示 None，296
    *   Excel 函数，30
    *   限制，79
    *   重新计算，60
    *   复制的结果，57
*   Python 代码。*另请参阅* 编程语言
    *   访问，9
    *   注释，22
    *   提交，15
    *   复制到单元格，245–249
    *   创建，14
    *   使用 Copilot 创建，228–230
    *   使用 Python 编辑器创建，178–184
    *   用于数据清洗，325
    *   在 Excel 中输入，19
    *   `head()`函数，297
    *   Hello World 示例，20–22
    *   缩进，39
    *   维护，126
    *   引用代码集合，130
    *   重复，298
*   Python 命令，识别，23
*   Python 字典，创建和使用，120–122
*   Python 编辑器。*另请参阅* 试用 Python 编辑器部分
    *   访问，14，228
    *   向单元格添加 Python 代码，172
    *   检查单元格中的值，181
    *   提交单元格，177
    *   上下文菜单，183
    *   使用它创建代码，178–184
    *   `decorator`函数，183
    *   诊断窗格，171–172
    *   显示选项，174–176
    *   显示，9
    *   在其中显示 Python 代码，20
    *   输入代码，176–177
    *   错误消息，24
    *   功能，172
    *   筛选下拉菜单，172–174
    *   与编辑栏对比，176
    *   转到符号选项，183
    *   帮助选项，175
    *   历史，171–172
    *   单元格框顶部的图标，177
    *   IDE（集成开发环境），172
    *   打开，172
    *   窗格选项，174
    *   为此工作簿自动显示，176
    *   使用，18–19，172–184
    *   在其中查看 Excel 数据，32
    *   查看图像，181–182
*   `#PYTHON!`错误代码
    *   在编辑栏中编辑，90
    *   在 Python 编辑器中编辑，90
    *   错误检查选项，91
    *   求值公式对话框，89
    *   `外部错误`，88
    *   关于此错误的帮助，88
    *   `忽略错误`，90
    *   不支持网络调用，88
    *   出现，87，179–180
    *   Power Query 错误，88
    *   Python 执行错误，88
    *   服务错误，88
    *   显示计算步骤，89
    *   显示错误消息，89
*   Python 函数。*另请参阅* 装饰器函数；函数
    *   调用，126





*   对象的颜色，178
*   创建，126–127
*   设计与灵活性，134
*   `dropna()`，134
*   `fillna()`，135–136
*   获取相关信息，178
*   `input()`，179–180
*   `LinearRegression()`，248
*   `lower()`，127
*   `mean()`，138
*   命名，126
*   `reset_index()`，134
*   `reshape()`，247–248
*   `rolling()`，137–138
*   `shape()`，144
*   `xl()`，46

*   Excel 中的 Python。*另请参阅* Copilot 与 Excel 中的 Python；错误代码；Excel
    *   从帮助窗格访问，175
    *   在 Excel 中访问，11–13
    *   清洗 Kaggle Adventure Works 数据，317–328
    *   与 Power Query 查询连接，292–293
    *   错误，23–25
    *   外部数据，265–269
    *   获取更多高级计算链接，17
    *   帮助窗格，15
    *   合并 Northwind 数据，311–316
    *   Excel 中的标准版本，12
    *   转换，306–307
    *   升级到附加许可证，12–13

*   Python 索引，115–116

*   Python `input()` 命令，23–24，179–180，266

*   Python 库。*另请参阅* 库支持；预加载的 Python 库
    *   Astrophy，163
    *   beautifulSoup4，163
    *   Faker，163
    *   imbalanced-learn，164
    *   导入，163
    *   iPython，164
    *   加载，35，131
    *   许可，168–169
    *   Matplotlib，164
    *   Microsoft 推荐，163–169
    *   mlxtend，164
    *   NetworkX，164
    *   NLTK，164
    *   NumPy，164
    *   概述，34–35，129–131
    *   pandas，165
    *   Pillow，165
    *   plotnine，165
    *   Prince，165
    *   PyTables，165
    *   PyWavelets，166
    *   qrcode，166
    *   scikit-learn，166，246–247
    *   SciPy，166
    *   seaborn，166
    *   snowballstemmer，166
    *   squarify，167
    *   statsmodels，167
    *   SymPy，167
    *   tabulate，167
    *   TheFuzz，167
    *   wordcloud，167

*   Python `list(range)` 命令，28–29

*   Python 标志，1–2

*   Python 对象视图，21

*   Python 对象
    *   表示 True/False 值的布尔值，113–115
    *   复数，112–113
    *   字符串中的数据，106–109
    *   日期，116–120
    *   十进制数，111
    *   字典，120–122
    *   图像，148
    *   插入，29–30
    *   列表值与集合，123–125
    *   循环，125–126
    *   `ndarray`，40–41
    *   带数字类型的数字，109–113
    *   部分字符串与索引，115–116
    *   元组，122–123
    *   变量，103–106

*   Python 输出选项，21

*   Python 包索引，130

*   Excel 中的 Python 包，131

*   Python print 命令。*另请参阅* `print()` 命令
    *   省略，22
    *   识别，23

*   Python 运行时，重置，94

*   Python 软件基金会 (PSF) 许可证，169

*   Python 驱动的仪表板，329

*   PyWavelets Python 库，Microsoft 推荐，166

### Q

*   qrcode Python 库，Microsoft 推荐，166

*   Quack Analysis，4

*   查询。*另请参阅* 仅连接查询；Power Query 查询
    *   关闭并加载下拉菜单，290
    *   与 Excel 连接，290–292
    *   合并，308
    *   刷新，78

*   查询与连接窗格
    *   `car_sales_data` 查询，291
    *   “仅连接”消息，291
    *   将数据加载到，303
    *   合并选项，307–308
    *   打开，77

*   Microsoft Copilot 中的快速模式，225–231

### R

*   `RANDARRAY()` 函数，70

*   生成随机数，60。*另请参阅* 数字

*   增强可读性，38–39

*   `read.csv()` 函数，pandas 库，267

*   访问最近使用的源，304

*   推荐图表，4。*另请参阅* 图表

*   生成区域统计信息，327

*   回归分析，160

*   `RegressionResultsWrapper` 对象，161

*   强化学习，189

*   版本，在 Python 代码中的含义，130

*   重置运行时，60–61

*   `reset_index()` 函数，134





### R

*   `reshape()` 函数，使用单括号，145，247
*   右反连接，309
*   右外连接，309
*   `rolling()` 函数，137–138
*   滚动窗口，在 pandas 中创建，138
*   行索引，与 DataFrame 一起使用，82–83
*   行
    *   添加到表，68
    *   从 DataFrame 中提取，81
    *   在 DataFrame 中引用，82
*   缺失数据的行，移除，133
*   运行平均值，在 pandas 中计算，139
*   运行时。*参见* Python 运行时

### S

*   销售趋势，查看，326
*   销售值，变化，249
*   scikit-learn Python 库，微软推荐，166，246–247
*   SciPy Python 库，微软推荐，166
*   seaborn 预加载库
    *   描述，35，132
    *   参数，156–158
    *   `plt.title()` 函数，160
    *   `sns.barplot()` 函数，156
*   seaborn Python 库，微软推荐，166
*   set_Products，125
*   集合，使用集合查找唯一列表值，123–125
*   `shape()` 函数，144
*   共享与协作，329–330
*   显示数据类型卡片，30–31
*   sklearn 库，从中导入 LinearRegression 模块，246–247
*   蛇形标志，2
*   snowballstemmer Python 库，微软推荐，166
*   `sns.barplot()` 函数，156
*   数据源，访问，304
*   `#SPILL`! 错误代码，出现，58，97–100，298
*   溢出数组，选择，56。*另请参见* 数组
*   溢出范围，显示，55
*   方括号 (`[]`)
    *   与换行符，38
    *   与列表一起使用，28
    *   与 Python 对象一起使用，21
    *   与 `reshape()` 一起使用，247
*   squarify Python 库，微软推荐，167
*   起始文件，xix
*   统计计算与模型，160
*   统计数据。*参见* seaborn 预加载库
*   统计 DataFrame，创建，139–140。*另请参见* DataFrames
*   statsmodels 预加载库，35，132，160–162
*   statsmodels Python 库，微软推荐，167
*   `strftime()` 函数，119–120
*   字符串。*另请参见* 部分字符串
    *   将文本单元格读取为字符串，49
    *   在字符串中存储数据，106–109
*   监督学习，188–189
*   切换 Copilot 菜单，250
*   符号，选择，183–184
*   SymPy Python 库，微软推荐，167
*   系统要求，xx

### T

*   表数据工作表，打开，65
*   表设计选项卡，显示，66–67
*   表名称，规则，67
*   表引用，68
*   表。*参见* Excel 表；插入表选项
*   tabulate Python 库，微软推荐，167
*   文本，将变量与文本组合，108
*   文本单元格，读取为字符串，49
*   The Fuzz Python 库，微软推荐，167
*   “人工智能史：人工智能时间线”，188
*   深度思考对话模式，224，232–241
*   第三方加载项，访问，6
*   时间。*参见* datetime 对象
*   `#TIMEOUT!` 错误代码
    *   公式超时，101
    *   出现，101
    *   Python 公式超时，101–102
*   `[#Totals]` 表引用，68
*   示例导览下拉筛选器，15–16
*   交易工作表，针对性提示，211
*   转换
    *   创建，306–307
    *   使用 Power Query 执行，274–277
    *   Power Query 与 Excel 中的 Python，306–307
*   转换器，聊天机器人的一个方面，191
*   `transpose()` NumPy 函数，144–145
*   趋势，查看，326
*   真/假值，布尔值，113–114
*   试用 Python 编辑器部分，16–17。*另请参见* Python 编辑器
*   元组
    *   使用元组防止意外，122–123
    *   创建，257
    *   显示，295
*   `type()` 函数，与数字一起使用，109

### U

*   唯一列表值，使用集合查找，123–125。*另请参见* 列表
*   `#UNKNOWN!` 错误代码，93，102
*   无监督学习，189
*   更新，xx
*   更新结果，86
*   升级到 Python in Excel 附加许可证，12–13
*   URL 错误，268

### V

*   van Rossum, Guido，1–2
*   变量名
    *   选择，26–27
    *   重新赋值，105
*   变量。*另请参见* 数值变量
    *   与文本组合，108
    *   了解变量，25–27
    *   重新审视变量，103–105
*   VBA (Visual Basic for Applications)，3
*   视图
    *   Excel 值，39，41
    *   在视图之间切换，21
*   小提琴图示例，154–155
    *   上下文菜单中的选项，183




*   小提琴图，查看代码与修改，181

### W

*   “Excel 中的 Python 包是什么？”131

*   “人工智能中的 Transformer 是什么？”191

*   WLS（加权最小二乘法），160

*   wordcloud Python 库，微软推荐，167

### X

*   `xl()` 函数，用于提取 Excel 数据，46

### Z

*   基于零的索引，115–116

![Images](img/bm01.jpg)![Images](img/bm02.jpg)
