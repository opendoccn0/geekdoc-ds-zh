 
 ![](img/cover.jpg)

![《Python Scripting for ArcGIS Pro》第三版封面，作者 Paul A. Zandbergen。一条由代码行组成的蛇形图形蜿蜒穿过一幅以蓝色、紫色和绿色渲染的地图。](img/cover.jpg)

iv

Esri Press, 380 New York Street, Redlands, California 92373-8100

Copyright © 2024 Esri. 第三版 保留所有权利。

印刷版 ISBN: 9781589488014

电子书 ISBN: 9781589488021

美国国会图书馆已将印刷版编目如下：2024932402

本文档中包含的信息为 Esri 或其许可方的专有财产。本作品受美国版权法及其他国际版权条约和公约保护。未经 Esri 明确书面许可，不得以任何形式或任何方式复制或传播本作品的任何部分，包括电子或机械方式，包括影印和录音，或通过任何信息存储或检索系统。所有请求应发送至：Esri 合同与法律部主任，地址：380 New York Street, Redlands, California 92373-8100, USA。

本文档中包含的信息如有变更，恕不另行通知。

美国政府受限/有限权利：根据本协议交付的任何软件、文档和/或数据均受许可协议条款的约束。许可协议中的商业许可权利严格约束被许可方对软件、数据和文档的使用、复制或披露。在任何情况下，美国政府获得的权利不得超过受限/有限权利。最低限度而言，美国政府的使用、复制或披露受以下限制：FAR §52.227-14 备选方案 I、II 和 III（2007 年 12 月）；FAR §52.227-19(b)（2007 年 12 月）和/或 FAR §12.211/12.212（商业技术数据/计算机软件）；以及 DFARS §252.227-7015（2011 年 12 月）（技术数据——商业物品）和/或 DFARS §227.7202（商业计算机软件和商业计算机软件文档），以适用者为准。承包商/制造商为 Esri，地址：380 New York Street, Redlands, California 92373-8100, USA。

本出版物中引用的 Esri 产品或服务是 Esri 在美国、欧盟或某些其他司法管辖区的商标、服务标志或注册商标。要了解有关 Esri 标志的更多信息，请访问 `links.esri.com/EsriProductNamingGuide`。此处提及的其他公司和产品或服务可能是其各自所有者的商标、服务标志或注册商标。有关购买和分销选项（国内和国际），请访问 `esripress.esri.com`。

188530

# 前言

对于 Python 脚本编写的新手来说，欢迎来到一个全新的世界！编程已成为许多领域 GIS 专业人员技能组合中越来越重要的一部分。大多数 GIS 工作都需要至少一些编程经验，而 Python 通常位居列表之首。如果你想快速启动你的 GIS 编程技能，这本书就是为你准备的。

Python 脚本编写允许你在 ArcGIS® Pro 中自动执行那些使用常规菜单驱动界面会很繁琐的任务。例如，考虑将 1,000 个 shapefile 转换为地理数据库中的要素类。你可以运行适当的工具 1,000 次来完成任务，但肯定有更高效、更稳健的方法来完成它。这就是 Python 脚本编写的用武之地，你只需要几行代码就可以执行该任务。在本书进行到大约一半时，你将编写一个恰好能做到这一点的脚本。

在进一步了解本书内容之前，有必要介绍一些历史背景。2013 年，Esri® Press 出版了《Python Scripting for ArcGIS》。我写这本书是为了作为使用 Python 为 ArcGIS Desktop 创建脚本的易懂入门指南。当时，ArcGIS Desktop 是 10.1 版本，使用的是 Python 2。这本书很快在学生和专业人士中流行起来，但几年后，这本书就不再是最新的了。

ArcGIS Pro 于 2015 年发布，进一步确立了 Python 作为 ArcGIS 平台内首选 scripting 语言的地位。ArcGIS Pro 使用 Python 3，这与 Python 2 有显著不同。随着行业开始从 ArcGIS Desktop 10.x 转向 ArcGIS Pro，人们对本书的更新版本产生了兴趣。ArcGIS 的变化以及 Python 版本的差异 necessitated 一本全新的书——而不仅仅是对现有书进行少量代码更新。

本书的第二版于 2020 年发布，是为使用 Python 3.6.9 的 ArcGIS Pro 2.5 编写的。ArcGIS Pro 软件的变化促使了这第三版的诞生。当前这本书是为使用 Python 3.9.18 的 ArcGIS Pro 3.2 编写的。本书中的大部分代码在 ArcGIS Pro 的早期版本中也能工作，除了最近添加的功能。随着新功能被添加到未来版本的 ArcGIS Pro 中，本书中的代码将继续有效。然而，许多代码在 ArcGIS Desktop 10.x 中无法工作。

本书旨在让 Python 脚本编写的强大功能惠及那些编写代码经验有限的人。本书从基础开始，例如什么是脚本编写以及如何编写和运行简单的代码行。随后，本书介绍如何编写在 ArcGIS Pro 中处理空间数据的脚本。假定读者对 ArcGIS Pro 有良好的熟悉度，包括管理数据、创建制图输出和运行工具。你还应熟悉 GIS 的基本概念，包括坐标系统、数据格式、表格操作和基本空间分析方法。如果你有任何编程语言的代码编写经验，这会有所帮助，但不是必需的。

为什么选择 Python？有几个原因。首先，Python 是免费且开源的，这意味着它可以自由分发和共享。其次，它是一种强大且多功能的编程语言，尽管仍然相对容易学习。第三，Python 是处理 ArcGIS Pro 的首选语言，这在软件的功能中得到了强烈体现。

尽管 Python 是 ArcGIS Pro 安装的一部分，但重要的是要记住 Python 并非由 Esri 开发。一个庞大且活跃的 Python 社区维护并持续改进 Python。当你在本书中学习 Python 基础知识时，额外的好处是你可能会发现 Python 在 ArcGIS Pro 之外的其他用途。许多入门计算机科学课程使用 Python 来解释计算机编程的基本概念。本书向你介绍了一些这些基础知识，但重点是编写专门为在 ArcGIS Pro 中处理空间数据而设计的代码。

不存在特定于 ArcGIS 的 Python 语言版本，因此你也可以使用任何通用的 Python 书籍来学习 Python 语法。然而，你在 ArcGIS Pro 中处理的任务，例如管理要素类、创建几何对象和运行地理处理工具，与其他 Python 书籍中用作示例的更通用任务不同。这种地理空间内容的缺失使得经验丰富的 ArcGIS Pro 用户难以拿起一本通用的 Python 书籍就开始为 ArcGIS Pro 编写脚本。学生和专业人员都将从本书中受益匪浅，本书涵盖 Python，并特别强调为 ArcGIS Pro 编写脚本。


 
本书的主要读者对象是经验丰富的 ArcGIS Pro 用户，他们希望学习 Python，但编程或脚本编写经验有限。那些已经熟悉使用 Python 为 ArcGIS Desktop `10.*x*` 编写脚本的人，可能希望重点关注与《Python Scripting for ArcGIS》一书相比有显著差异的内容，包括第 2 章关于使用 Python 编辑器的内容，以及第 11 章关于地图脚本的内容。与前一本书相比，有几章也得到了扩展，包括第 4 章 Python 基础、第 8 章空间数据和表格数据的处理、第 9 章几何处理，以及第 10 章栅格数据。

本书也适用于 GIS 的高年级本科生和研究生课程。许多高校都开设了 GIS 编程课程，这已成为 GIS 学位和专业方向的核心技能之一。

本书包含 11 章。前几章介绍了如何设置 Python 编辑器以配合 ArcGIS Pro 使用、ArcGIS Pro 中的地理处理基础，以及 Python 语言的基础知识。根据你的背景和经验，你可能已经熟悉其中的一些内容。其余章节涵盖了编写处理空间数据的 Python 脚本，包括运行工具、描述数据、处理和创建数据、处理栅格数据以及地图脚本等章节。到本书结束时，你将能够编写 Python 脚本来自动化 ArcGIS Pro 中的任务。

尽管本书涵盖了编写 Python 脚本以配合 ArcGIS Pro 使用的基础知识，但其他技能将帮助你充分利用使用 Python 的优势。完成本书后，下一步顺理成章是继续学习 Esri Press 出版的《Advanced Python Scripting for ArcGIS Pro》（2024）。该书涵盖了更高级的主题，包括创建脚本工具和 Python 工具箱；共享工具；使用 `conda` 管理包；使用 `ArcPy™` 之外的第三方包；将脚本和工具从 ArcGIS Desktop `10.*x*` 迁移到 ArcGIS Pro；以及使用 ArcGIS API for Python 和 Jupyter Notebook。这些主题与《Python Scripting for ArcGIS Pro》中涵盖的主题逻辑上紧密衔接。

本书各章均配有练习，以巩固章节中介绍的概念。这些练习和数据可在线获取，网址为 [links.esri.com/PythonPro3rdEditionData](https://links.esri.com/PythonPro3rdEditionData)。有关本书的一般信息，请访问 [links.esri.com/PythonPro3rdEdition](https://links.esri.com/PythonPro3rdEdition)。你应该先阅读每一章，然后完成配套练习，再进入下一章。根据你的学习风格和对编码的熟悉程度，你可以在阅读章节时尝试运行其中的一些代码，也可以先通读整章，然后再开始练习。你应该按顺序完成章节和练习，因为每一章介绍的概念都建立在前面章节的基础之上。要完成这些练习，你的计算机上必须安装 ArcGIS Pro 3.2 或更高版本。

本书将教你自动化 ArcGIS Pro 任务的技巧。也许在本书结束时，你会成为一名 Python 爱好者，或者你只需使用书中的一个脚本就能节省数小时的工作。无论如何，除了编写 ArcGIS Pro Python 脚本的具体技能外，你还将学习编写代码的基本逻辑。这些知识将超越眼前的具体任务而发挥作用。我希望这本书能够帮助那些可能有些畏惧的人揭开"编写代码"的神秘面纱，并展示编写代码并不难学。编码作为一种解决问题的方法，不仅是一种强大的工具，而且适用于许多领域。我真诚地希望这本书能让你体验到 Python 编码的多功能性和强大威力。

Paul A. Zandbergen

加拿大，不列颠哥伦比亚省，温哥华

# 致谢

如此规模的一本书的问世，离不开众多人士的支持。

首先，我要感谢多年来在多所机构修读我课程的众多学生。教学相长，我很幸运能够与许多有志于学习 Python 的 GIS 专业人士共事。关于这样一本书需要包含哪些内容，我所了解的很多知识都来自他们。

Esri Press 员工的贡献不可低估。他们在书稿撰写和编辑过程中持续的反馈弥足珍贵。其他 Esri 员工也在本书上留下了他们的印记，特别是 Noah Krach、David Wynne、Jeff Barrette 和 Nawajish Noman。他们的内部视角使本书更加准确和完整。

自第一本书《Python Scripting for ArcGIS》出版以来，我收到了来自众多学生、教师、GIS 专业人士和匿名审稿人的大量反馈。我已尽力将从他们那里学到的所有知识融入到这本新书中。

我还要感谢我的父母，他们总是鼓励我寻找一条职业道路，让我能够满足自己对世界的好奇心，同时努力让世界变得更美好。

最重要的是，没有家人的持续支持，这本书是不可能完成的。Marcia、Daniel 和 Sofia，感谢你们对我的信任，让我能够追求自己的热爱。

Paul A. Zandbergen

加拿大，不列颠哥伦比亚省，温哥华

# 第 1 章 Python 简介

## 1.1 引言

Python 是一种既简单又强大的编程语言。对于那些曾艰难学习编程语言的人来说，这一事实可能会带来惊喜。本章介绍了 Python 的一些主要特性，以及它作为编程语言用于编写 `ArcGIS® Pro` 脚本的应用。随后介绍了《Python Scripting for ArcGIS Pro, third edition》的逻辑和结构，并给出了 Python 的使用示例。

本书是 Esri Press（加利福尼亚州雷德兰兹）2013 年出版的《Python Scripting for ArcGIS》的完全更新和修订版，后者是为 ArcGIS Desktop `10.x` 编写的。当前这本书是为 ArcGIS Pro 编写的。它不仅纳入了 ArcGIS 软件和 Python 编程语言的变化，还包含了以前在 ArcGIS 中不可用的功能。

## 1.2 探索 Python 的特性

Python 具有多项特性，使其成为配合 ArcGIS Pro 使用的首选编程语言。其中包括：

它`简单易学`。与其他高度结构化的编程语言（如 `C++`）相比，Python 更容易学习。其`syntax`（即定义符号组合以形成正确结构化的语句或表达式的规则）简单，这让你有更多时间专注于解决问题，而不是学习语言本身。每章中使用的关键术语以蓝色显示，并按字母顺序列于每章末尾。

它`免费且开源`。Python 是`免费开源软件（FOSS）`。你可以自由分发该软件的副本，阅读源代码，对其进行修改，并在新的免费程序中使用其中的部分代码。Python 之所以运行良好，原因之一是它由活跃且专注的用户社区创建，并不断得到改进。Python 的 FOSS 特性使 `Esri®` 能够在其 ArcGIS Pro 软件中分发 Python。


 
它是`cross-platform`（跨平台的）。Python 支持多种不同平台，包括 Windows、macOS 和 Linux。Python 程序在这些平台上运行时只需极少修改，甚至无需修改。由于 ArcGIS Pro 仅在 Windows 上运行，这一点看似优势不大，但 Python 的用户社区非常庞大，部分原因就在于其跨平台特性。

它是`interpreted`（解释型的）。许多编程语言需要将程序从源代码语言（如 C++）转换为计算机能够理解的二进制代码。这种转换需要编译器，并涉及各种选项。Python 是一种解释型语言，这意味着它在运行前不需要编译成二进制代码。你可以直接从源代码运行程序，这使得 Python 比其他一些编程语言更易于使用，也更具可移植性。

它是`object oriented`（面向对象的）。Python 是一种面向对象编程（OOP）语言。面向对象的程序涉及一组相互交互的对象，而非传统的任务列表。许多现代编程语言都支持面向对象编程。

这些特性使 Python 成为世界上最流行的编程语言之一，而且其受欢迎程度仍在持续增长。它已成为高校教授计算机编程入门课程的广泛使用的语言。Python 的流行也意味着有大量学习资源可供使用。

Python 还有许多其他优点，包括其开源特性催生了众多第三方包，这些包可以安装以扩展功能。

需要认识到的是，Python 并非专门为与 GIS 软件或地理空间数据集协同工作而创建的。它是一种通用编程语言，可用于众多任务，从开发 Web 应用程序到创建游戏，从自动化操作系统流程到开发机器学习算法。这种多功能性意味着你在本书中学习的 Python 技能也将有助于完成与 GIS 无关的其他任务。而或许正是由于其通用性，Python 在地理空间社区中被广泛使用。这种适应性部分是因为 Python 易于学习，可用于许多不同的任务，但也因为 Python 拥有庞大的开发者社区，以及随之增长的扩展其功能的包库，包括用于地理空间任务的包。Esri 已完全将 Python 作为与 ArcGIS Pro 协同工作的关键编程语言之一。其他几种 GIS 软件应用程序也使用 Python 作为编程语言，你学习 Python 的投入将超越其在 ArcGIS Pro 中的使用而获得回报。

## 1.3 脚本编写与编程

尽管 Python 是一种编程语言，但它通常被称为脚本语言。那么区别是什么呢？一般来说，脚本语言指的是在另一个程序中自动化某些功能，而编程语言涉及开发更复杂的多功能应用程序。脚本编写是一种编程任务，允许你连接各种现有组件以完成新的相关任务。脚本是让你将各种现有元素组合在一起的粘合剂。另一方面，编程允许你从零开始构建组件，以及包含这些组件的应用程序。与这些底层原语和计算机原始资源打交道的语言被称为系统语言。系统语言的例子包括 C++ 和 .NET 语言（如 C#）。脚本语言使用内置 DSL 内置的高级函数，并掩盖了一些系统语言管理的细节。脚本语言的例子包括 Python、Perl、PHP、R 和 Ruby。

例如，Esri 主要依赖 C++ 作为编程语言来创建 ArcGIS Pro 软件及其所有组件或对象。然后你可以使用 .NET 语言编写自己的软件，使用这些相同的对象，并创建自己的对象。但你也可以使用脚本访问 ArcGIS Pro 的现有功能，并以新的方式连接这些功能以扩展该功能。

Python 的优势之一是它既是脚本语言又是编程语言，尽管它不如 C++ 等系统语言那样深入。你可以将其用于相对简单的脚本以及更高级的编程任务。本书的重点是编写 Python 脚本以在 ArcGIS Pro 中执行任务。Python 也可用于应用程序开发，但这些方面的内容在本书中不予讨论。本书将 Python 用作解释型语言，直接与 ArcGIS Pro 中的现有功能协同工作。

## 1.4 在 ArcGIS Pro 中使用脚本编写

ArcGIS Pro 支持将 Python 用作脚本语言。Python 可以访问 ArcGIS Pro 中的所有工具，包括作为扩展一部分的工具。这一特性使 Python 脚本编写成为自动化任务的吸引人且高效的方法。尽管使用 C++ 等系统语言或 .NET 语言也可以实现相同的自动化，但脚本编写通常需要的工作量要少得多。

Python 脚本编写已成为 GIS 专业人员扩展 ArcGIS Pro 功能和自动化工作流程的基本工具。在 ArcMap 软件的早期版本中，典型的方法是使用内置的 Visual Basic for Applications (VBA) 编程工具。在 ArcMap 10.x 中，VBA 在很大程度上被 Python 取代，而在 ArcGIS Pro 中，Python 的使用只会得到加强。尽管应用程序开发将继续使用 .NET 等语言，但 Python 具有多项优势，尤其对于非全职程序员的 GIS 专业人员而言。

作为与 ArcGIS Pro 协同工作的首选脚本语言，Python 包含在每个 ArcGIS Pro 安装中。Python 还直接嵌入到 ArcGIS Pro 的许多工具中。例如，Python 是字段计算的标准表达式类型之一。再举一个例子，ArcGIS Pro 中的几个地理处理工具由 Python 脚本组成，尽管普通用户不一定注意到这一事实（或需要注意到）。Esri 已正式将 Python 作为与桌面 ArcGIS 协同工作的首选脚本工具，而 ArcGIS Pro 进一步将 Python 集成到桌面软件界面中。

## 1.5 Python 的历史与版本

Python 由 Guido van Rossum 在荷兰的 Centrum voor Wiskunde en Informatica (CWI) 创建，于 1991 年首次发布。Van Rossum 一直积极参与 Python 的持续开发，但随后有众多贡献者加入。Python 这个名字的灵感来自英国喜剧团体 Monty Python——一个常见的误解是这个名字与蛇类有关。

Python 的特性包括字符串、数字、列表和字典等基本数据类型，以及许多面向对象编程语言中常见的高级元素。Python 的稳健性反映了需要包含所有程序员都需要的基本功能，以及更复杂编程语言中常见的更高级功能。


 
与其他语言相比，Python 经历的版本数量有限，体现了渐进式变更和向后兼容的理念。Python 2 于 2000 年推出，其最新（也是最终）版本为 2.7。随着每个版本的发布，新功能不断加入，但随着时间的推移，一些不一致性和设计缺陷也逐渐渗入代码中。Python 3 于 2008 年作为重大改版发布，主要目标是清理代码库并消除冗余。截至撰写本文时，最新版本为 3.12。

Python 3 中的一些更改是**根本性的**，这导致与 Python 的向后兼容理念*决裂*。因此，并非所有用 Python 3 编写的代码都能在 Python 2 中运行。Python 3 中的一些新功能已被添加到 Python 2 中，这一过程称为**向后移植**。只要仔细注意细节，就可以编写出在两个版本中都有效的代码。

目前两个版本的 Python 都在使用中，这可能会造成困惑。两个版本将继续共存一段时间，但 Python 2.7 的官方维护已于 2020 年停止。任何现有代码将继续运行，但版本 2.7 将不再进行进一步改进。第 4 章涵盖了 Python 语言的基础知识。现在重要的是说明两个版本与 ArcGIS Pro 的关系。

当 Python 首次被选为与 ArcMap 9.0 配合使用的脚本语言时，所选版本是 Python 2。此后，每个新版本的 ArcGIS Desktop 软件都随附了当时最新的 Python 2 版本。例如，ArcGIS Desktop 10.8.2 使用 Python 2.7.18。开发 ArcGIS Pro 时，从一开始就设计为使用 Python 3。截至撰写本文时，ArcGIS Pro 的最新版本是 3.2，该版本与 Python 3.9.18 配合使用。选择 Python 3 是合理的，因为 Python 2 即将退役，同时也得益于 Python 3 中其他软件包的可用性，而这些软件包在 2010 年 ArcGIS Desktop 10.0 推出时并不可用。

ArcGIS Desktop 10.x 使用 Python 2.7，而 ArcGIS Pro 使用 Python 3.9，这一事实具有诸多影响。如果你要为两个版本编写脚本，就必须学习两个 Python 版本之间的差异，以及 ArcGIS Desktop 10.x 和 ArcGIS Pro 的功能。如果你已经是一名经验丰富的 Python 程序员，并计划将脚本和工具从 ArcGIS Desktop 10.x 迁移到 ArcGIS Pro，也同样如此。有许多资源和实用程序可协助完成此转换。

本书的目的是专注于使用 Python 3 为 ArcGIS Pro 编写脚本。ArcGIS Desktop 10.x 与 Python 2.7 之间的一些最相关差异在选定章节中有所提及，但书中的所有代码都是为 ArcGIS Pro 和 Python 3 编写的。尽管 Python 代码在版本 3 和 2 之间并非 100% 向后兼容，但原则上可以编写适用于两个版本的 Python 代码。然而，由于 ArcGIS Desktop 10.x 和 ArcGIS Pro 之间存在根本性差异，许多为一个版本编写的脚本不太可能在另一个版本中运行。不过，有时差异很小。

如果你相对较新接触 ArcGIS，你可能唯一熟悉的桌面软件就是 ArcGIS Pro。本书预期用户对 ArcGIS Pro 有良好的熟悉度，但不需要有 Python 经验。如果你只熟悉 ArcGIS Pro，你基本上可以忽略偶尔提及 ArcGIS Desktop 10.x 或 Python 2 的注释。

## 1.6 本书结构

《Python Scripting for ArcGIS Pro》共包含 11 章，解释了 Python 的结构和语法，并说明了如何为 ArcGIS Pro 编写脚本。全书提供了示例代码。每章末尾附有复习题供讨论。

第 1 章介绍 Python，解释为什么使用 Python 为 ArcGIS Pro 编写脚本，并展示了使用 Python 开发的几个示例脚本。

第 2 章解释如何使用 Python 编辑器编写和测试代码。本书使用了多种不同的编辑器，包括 `IDLE` 和 `PyCharm`。第 2 章还描述了 ArcGIS Pro 中的 Python 窗口，它允许你直接从 ArcGIS Pro 内部运行一行或多行 Python 代码。在 Python 窗口中编写的代码可以保存为脚本，而现有脚本中的代码也可以加载到 Python 窗口中。

第 3 章介绍 ArcGIS 地理处理框架，包括工具的使用和 `ModelBuilder` 应用程序。有经验的 ArcGIS Pro 用户将熟悉大部分内容，但良好的复习将是有益的。了解现有地理处理工具集可以实现什么功能，将有助于编写有效的脚本。同样，Python 脚本和 `ModelBuilder` 经常结合使用，因此良好的 `ModelBuilder` 知识建议用于充分利用 Python 脚本编写。

第 4 章解释 Python 语言的基础知识，包括数据类型和数据结构、变量、关键字、语句和表达式、方法、函数和模块的使用；控制工作流；以及编写脚本的最佳实践。第 4 章涵盖了面向 Python 初学者的基本语法。有经验的 Python 用户将熟悉这些内容。

第 5 章描述 `ArcPy`，它使得使用 Python 执行 ArcGIS Pro 中常见的许多任务成为可能。`ArcPy` 包含众多模块、类和函数，提供了将 ArcGIS Pro 与 Python 集成的有效方式。第 5 章还包括处理数据路径、环境设置和许可。

第 6 章包括数据探索技术，包括描述数据，以及在使用数据进行其他操作之前使用列表来表征数据。

第 7 章描述错误处理技术，用于预判常见错误并使代码更加健壮。还涵盖了代码调试环境，它允许你以交互方式测试代码。

第 8 章介绍如何操作空间和表格数据，包括使用游标、搜索数据以及处理表和字段。本章的课程使得使用 Python 对空间数据运行 `SQL` 查询以及为字段计算编写表达式成为可能。

第 9 章描述如何处理空间对象的几何属性，包括如何使用现有要素的属性以及创建新要素。

第 10 章描述如何在 Python 中处理栅格，包括 ArcGIS `Spatial` `Analyst` 扩展的工具。`ArcPy` 的 `Spatial` `Analyst` 模块包含许多专门的地图代数运算符和其他用于在空间分析中使用栅格的类。

第 11 章描述用于自动化制图任务的 `ArcPy` 制图模块。本章包括处理工程、地图和图层，以及导出和打印布局。

如果你是一名有经验的开发人员，已经使用 Python 为 ArcGIS Desktop 10.x 编写过脚本和工具，并希望提升技能以转向 ArcGIS Pro，本书中的许多章节将涵盖你已经了解的内容。你可能希望重点关注相对于为 ArcGIS Desktop 10.x 编写的《Python Scripting for ArcGIS》一书变化最大的章节。这些章节包括第 2 章（关于使用 Python 编辑器）和第 11 章（关于地图脚本编写）。


 
与上一版相比，本书的多个章节也进行了大幅扩充和改进。第 4 章关于 Python 基础的内容进行了全面修订，将所有语法更新至 Python 3，并新增了关于元组、字典和集合的操作，格式化打印，布尔逻辑，长代码行处理以及文件管理等章节。第 8 章新增了关于字段计算中 Python 表达式的内容。第 9 章大幅扩充了更多关于几何对象操作的示例。第 10 章关于栅格的内容新增了 Image Analyst 和 Spatial Analyst 扩展模块扩展功能的章节，以及使用 Raster Cell Iterator 和使用栅格函数的内容。

为了保持合理篇幅，本书未包含一些与 ArcGIS Pro Python 脚本编写相关的重要主题。这些主题在《Advanced Python Scripting for ArcGIS Pro》第二版（Esri Press，2024）中有详细讲解。这些主题包括创建脚本工具和 Python 工具箱；共享工具；使用`conda`管理包；使用`ArcPy`以外的第三方包；将脚本和工具从 ArcGIS Desktop 10.x 迁移到 ArcGIS Pro；以及使用 ArcGIS API for Python 和 Jupyter Notebook。这些主题与本书涵盖的内容逻辑上紧密衔接。因此，如果你已经掌握了《Python Scripting for ArcGIS Pro》中的所有主题，下一步顺理成章就是继续学习《Advanced Python Scripting for ArcGIS Pro》。

## 1.7 探索 Python 的使用方式

本节通过几个示例来说明如何使用 Python 创建用于 ArcGIS Pro 的脚本。这些示例与本书后续章节中使用的脚本类似。展示这些示例的目的之一是让你熟悉阅读 Python 代码。学习编写代码的最佳方法之一就是研究现有示例。目前不要求你完全理解这些代码，但这些示例能让你对后续内容有个初步了解。

#### 示例 1：将 shapefile 复制到地理数据库

在 ArcGIS Pro 中，将数据集从一种格式复制到另一种格式是一项常见任务。例如，假设你在一个文件夹中有多个 shapefile，需要将这些 shapefile 复制到文件地理数据库中的新要素数据集内。此外，你只想复制多边形 shapefile。下图显示了一个包含多个 shapefile 的典型文件夹。

![名为 Data 的文件夹目录视图，包含五个 shapefile，其中包括两个多边形 shapefile。](img/ch01_fig001.jpg)

在 ArcGIS Pro 中完成此任务需要运行多个工具。你必须运行`Create File Geodatabase`和`Create Feature Dataset`来建立所需的数据库结构。然后，你有多种选项来复制 shapefile，包括`Feature Class to Feature Class`、`Feature Class to Geodatabase`或`Copy Features`。在 ArcGIS Pro 中，通常需要为每个要复制的 shapefile 运行这些工具。`Feature Class to Geodatabase`工具允许使用多个 shapefile 作为输入要素，但必须在工具对话框中手动选择。对于少量 shapefile，运行这些工具并不困难，但如果有 100 个或更多 shapefile 需要复制呢？运行工具 100 次将非常繁琐且容易出错。这正是 Python 脚本大显身手的地方。

以下脚本可以完成此任务。通读脚本，看看能否理解其大致逻辑。

```
import arcpy, os
ws = "C:/Data"
gdb = "Database.gdb"
prj = "myprojection.prj"
arcpy.env.workspace = ws
arcpy.CreateFileGDB_management(ws, gdb)
sr = arcpy.SpatialReference(os.path.join(ws, prj))
arcpy.CreateFeatureDataset_management(gdb, "Polygons", sr)
fc_list = arcpy.ListFeatureClasses()
for fc in fc_list:
    fc_desc = arcpy.Describe(fc)
    if fc_desc.shapeType == "Polygon":
        newfc = os.path.join(gdb, "Polygons", fc_desc.basename)
        arcpy.CopyFeatures_management(fc, newfc)
```

相同的代码也作为完整脚本显示在 Python 编辑器中。

![作为完整脚本的代码。](img/ch01_fig002.jpg)

目前不要求你完全理解这些代码。后续章节将指导你如何编写和运行这类脚本。第 2 章关于 Python 编辑器的内容解释了在哪里编写这些代码。第 4 章关于 Python 基础的内容解释了 Python 脚本中使用的语法。第 5 章和第 6 章涵盖了`ArcPy`的基础知识，用于在 Python 脚本中使用地理处理工具。

示例脚本可以实现比地理处理工具更多的功能，例如创建文件夹中所有 shapefile 的列表，并仅筛选出多边形 shapefile。如果没有脚本，这些在 ArcGIS Pro 中都是手动任务。

运行脚本的结果是生成一个新的地理数据库，其中包含一个要素数据集，该数据集包含复制的多边形要素类。

![Data 文件夹的目录视图。](img/ch01_fig003.jpg)

<details id="1"><summary>描述</summary>

Data 文件夹包含一个名为`Database.gdb`的文件地理数据库、一个名为`Polygons`的要素数据集，以及两个名为`parks`和`zip`的多边形要素类。</details>

这 14 行精心编写的代码将整个任务自动化。该脚本可以处理任意数量的输入，因为代码被编写为读取和处理文件夹内容，无论其中包含多少个 shapefile。手动复制 100 个或更多 shapefile 的繁琐重复任务被 Python 脚本的一次运行所取代。当然，开发脚本需要技巧、时间和努力，但一旦脚本编写完成，它可以多次使用，并可根据不同场景进行修订。

归根结底，编写脚本所投入的时间和精力，通常会被使用脚本自动化重复任务所节省的时间所抵消。

#### 示例 2：沿线路创建点

下一个示例在 Python 代码方面稍微复杂一些。考虑一个包含一条或多条折线的要素类。任务是在每条折线上按等间距间隔创建点。这需要读取每个要素的几何图形，并根据几何属性相对于间隔的关系创建点。下图显示了沿折线等间距放置点的示例，以说明 Python 脚本实现的效果。

![左侧是一条单独的折线，右侧是同一条折线叠加了等间距的点。](img/ch01_fig004.jpg)

以下脚本可以完成此任务。通读脚本，看看能否理解其大致逻辑。注意如何添加注释以使脚本更易于理解。脚本包含按距离或按百分比放置点的选项，以及是否包含端点的选项。


 
 ```
## 导入模块并设置工作空间
import arcpy, os
home = "C:/Data"
arcpy.env.workspace = home
## 脚本参数
in_fc = "route.shp"
out_fc = "points9.shp"
interval = 500
use_percent = False
end_points = True
## 创建输出要素类
desc = arcpy.Describe(in_fc)
sr = desc.spatialReference
arcpy.CreateFeatureclass_management(home, out_fc, "POINT", 
                                    "", "", "", sr)
## 添加字段以从输入传递 FID
fid_name = "NEW_ID"
arcpy.AddField_management(out_fc, fid_name, "LONG")
## 基于输入线创建新点
with arcpy.da.SearchCursor(in_fc, ["SHAPE@", "OID@"]) as search_cur:
     with arcpy.da.InsertCursor(out_fc, ["SHAPE@", 
                                fid_name]) as insert_cur:
        for row in search_cur:
            line = row[0]
            if line:
                if end_points:
                    insert_cur.insertRow([line.firstPoint, row[1]])
                cur_length = interval
                max_position = 1
                if not use_percent:
                    max_position = line.length
                while cur_length < max_position:
                      insert_cur.insertRow(
                              [line.positionAlongLine(cur_length, 
                              use_percent), row[1]])
                    cur_length += interval
                if end_points:
                    insert_cur.insertRow([line.lastPoint, row[1]])
```

同样的代码也以完整脚本的形式展示在 Python 编辑器中。

![Python 脚本在 Python 编辑器中显示，与文本中的代码相同。](img/ch01_fig005.jpg)

同样，目前并不要求你完全理解这段代码，但你可能能够识别出一些看起来熟悉的元素，尤其是在红色注释（前面带有井号）的帮助下。

这个示例脚本比第一个示例更长、更复杂。如果你没有使用过 Python 或其他编程语言，这段代码可能看起来令人生畏。然而，本书的目的是让你熟悉 Python 语法及其背后的逻辑，以便在 ArcGIS Pro 中执行各种任务。编写这个示例脚本所需的具体技能将在第 8 章和第 9 章中讲解。到本书结束时，你不仅能够理解这个脚本，还能编写类似复杂度的脚本。随着每一章的学习，你的技能将逐步提升，从编写第一行代码到编写能够自动化 ArcGIS Pro 工作流的复杂脚本。

即使你刚开始学习如何编写 Python 脚本，也能从这些示例中受益，因为它们能让你了解为什么要开发这样的脚本。也许你使用 ArcGIS Pro 已经有一段时间了，并且曾想过为什么某个特定任务没有相应的工具。或者你已经建立了一个需要大量重复操作的工作流，正在寻找一种方法来自动化这些步骤。拥有开发特定脚本的强烈动机，将使你在开始学习编写脚本的基础知识时更加容易。

一旦你学会了使用 Python 编写脚本的基础知识，你会发现继续学习 Python 脚本的最佳方法之一就是使用现有代码。使用示例代码还可以加快编写自己脚本的过程。很快你就能编写自动化自己工作流的脚本。

## 要点回顾

- ArcGIS Pro 支持使用脚本自动化工作流。Python 是与 ArcGIS Pro 配合使用的首选脚本语言。

- Python 并非由 Esri 创建。它是一种开源编程语言，因此可以由第三方（包括 Esri）免费分发。

- Python 易于使用。它拥有庞大的用户社区，并且有丰富的学习资源。越来越多可用于 Python 的软件包提供了额外的功能。

- ArcGIS Pro 使用 Python 3，而 ArcGIS Desktop 10.x 使用 Python 2。本书仅涵盖 ArcGIS Pro 和 Python 3 的使用。Esri Press 出版的《Python Scripting for ArcGIS》一书涵盖了 Python 2 和 ArcGIS Desktop 10.x 的使用。

- Python 的优势之一是它既是脚本语言又是编程语言。你可以用它编写相对简单的脚本，也可以用于更高级的编程任务。使用 Python 为 ArcGIS Pro 开发脚本是本书的重点。

- Python 是一种解释型语言，这意味着它不需要编译。Python 脚本直接从源代码运行，这使得 Python 比 `C#` 等编译型语言的代码更易于使用且更具可移植性。

- 继续学习 Python 脚本的最佳方法之一是研究他人发布的工作成果。有许多为 ArcGIS Pro 开发的 Python 脚本发布示例可供使用。

## 关键术语

- 向后移植

- 向后兼容性

- 跨平台

- 数据类型

- 自由开源软件 (FOSS))

- 解释型语言

- 面向对象

- 面向对象编程 (OOP))

- 编程语言

- 脚本

- 脚本语言

- 系统语言

- 语法

## 复习问题

- Python 有哪些关键特性使其适合作为与 ArcGIS Pro 配合使用的脚本语言？

- Python 是一种解释型语言，这意味着什么？

- 脚本与编程之间有哪些区别？

- ArcGIS Pro 使用的是哪个版本的 Python？

- 投入时间和精力学习 Python 的原因有哪些？

- 使用 Python 为 ArcGIS Pro 开发脚本的主要目标是什么？

# 第 2 章 使用 Python 编辑器

## 2.1 简介

本章介绍使用 Python 编辑器或集成开发环境（IDE）来编写和测试脚本的方法。Python 社区使用许多不同的 IDE，经验丰富的开发者通常对特定编辑器有强烈的个人偏好。虽然选择使用哪个 IDE 很重要，但无论使用哪个编辑器，Python 代码都是相同的。

本章解释了运行 Python 代码的各种方式，并介绍了几种 IDE，包括 `IDLE` 和 `PyCharm`。Notebook 为传统 IDE 提供了一种替代方案来编写 Python 代码，并允许你直接在 ArcGIS Pro 中与数据和地图进行交互。ArcGIS Pro 中的 Python 窗口则提供了另一种直接在 ArcGIS Pro 中编写 Python 代码的方式，无需在单独的应用程序中工作。

## 2.2 Python 安装


 
在了解如何使用 Python 代码之前，先回顾一下 Python 的安装方式会很有帮助。Python 是作为 ArcGIS Pro 安装的一部分进行安装的。这包括了使用 Python 进行常见 GIS 相关工作流所需的所有包。<dfn id="PythonScr-2.xhtml_package" class="calibre20">包</dfn>（package）指的是由第三方创建的功能，可以添加到你的 Python 安装中。为了更方便地管理和安装 Python 包，Python 社区使用<dfn id="PythonScr-2.xhtml_package_manager" class="calibre20">包管理器</dfn>（package managers）。ArcGIS Pro 集成了一种广泛使用的包管理器，称为 <dfn id="PythonScr-2.xhtml_conda" class="calibre20">conda</dfn>。

使用 conda 最简单的方式是从 ArcGIS Pro 内部进行操作。启动 ArcGIS Pro 并创建一个新项目。单击顶部菜单中的"项目"（Project），然后单击"包管理器"（Package Manager）。这将弹出一个用户友好的 conda 界面。

![适用于 Python、R 和系统库的包管理器。](img/ch02_fig001a.jpg)

包管理器会显示当前活动的**环境**以及该环境中当前已安装的包，并允许你更新和添加包。包是通过**环境**来管理的。<dfn id="PythonScr-2.xhtml_environment" class="calibre20">环境</dfn>（environment）指的是已安装的特定版本的 Python 及其附带的包。它们被称为<dfn id="PythonScr-2.xhtml_virtual_environment" class="calibre20">虚拟环境</dfn>（virtual environments），因为它们模拟了在不同计算机上的不同安装效果，但实际上位于同一台计算机中。它们也被称为<dfn id="PythonScr-2.xhtml_Python_environment" class="calibre20">Python 环境</dfn>（Python environments）。默认环境名为 `arcgispro-py3`。首次安装 ArcGIS Pro 时，这是唯一可用的环境。该环境附带了 200 多个最常用的用于 GIS 相关工作流的 Python 包。

特定任务可能需要额外的专业包，你可以向现有环境中添加包。包管理器为你提供了超过 9,000 个专业包的访问权限。然而，默认环境 `arcgispro-py3` 无法修改，会保持原始状态。因此，要添加包，你首先需要克隆默认环境。你可以使用包管理器来克隆环境。克隆实际上会创建原始 Python 安装的副本，然后你可以通过添加包来修改该副本。

对于本书，你不需要克隆环境或更新、添加包。`arcgispro-py3` 环境包含了运行所有章节代码所需的全部功能。有关使用 conda 克隆环境和管理包的详细信息，在《Advanced Python Scripting for ArcGIS Pro》（Esri Press，2024）一书的第 6 章中有深入介绍。

尽管回顾一下如何使用包管理器安装 Python 是有用的，但当你刚开始学习使用 Python 编程时，通常不需要对此安装进行更改。默认环境包含正确版本的 Python（ArcGIS Pro 3.2 对应 Python 3.9.18），并包括大多数任务所需的全部包。当你更新软件时——例如更新到 ArcGIS Pro 3.3——Python 版本和包会自动更新。

最后，了解一下 Python 的安装位置是有用的。对于典型的 ArcGIS Pro 安装，Python 安装在以下文件夹中：

`C:\Program Files\ArcGIS\Pro\bin\Python`

默认环境安装在以下子文件夹中：

`C:\Program Files\ArcGIS\Pro\bin\Python\envs\arcgispro-py3`

根据 ArcGIS Pro 的安装方式，这些路径在你的计算机上可能略有不同。本章的以下部分假设使用上述路径。一个常见的替代路径是：

`C:\Users\<username>\AppData\Local\Programs\ArcGIS\Pro\bin\Python`

其中 `<username>` 是单个用户的名称。

你可以使用文件资源管理器确认 ArcGIS Pro 在你计算机上的安装位置，并相应地更新以下部分中的路径。

## 2.3 使用 Python 编辑器或 IDE

计算机脚本本质上是一个命令列表，可以由程序或脚本引擎运行。脚本通常是具有特定文件扩展名的纯文本文档，包含用脚本语言编写的指令。大多数脚本可以使用基本文本编辑器打开和编辑。然而，使用专门的脚本编辑器来处理脚本，可以在编写脚本时提供额外的功能，并且允许你运行脚本。

你可以通过多种方式使用 Python。最基本的方法是使用所谓的<dfn id="PythonScr-2.xhtml_command_line" class="calibre20">命令行</dfn>（command line）或<dfn id="PythonScr-2.xhtml_command_prompt" class="calibre20">命令提示符</dfn>（command prompt）。如果你使用过其他编程语言，你可能熟悉这种类型的界面。要在 Windows 中访问 Python 命令行，请搜索名为 **Python Command Prompt** 的应用程序。该应用程序位于 ArcGIS 程序组中。

![Windows 中的 Python 命令行。](img/ch02_fig001.jpg)

在典型的计算机上，这并不是唯一的 Python 命令提示符。例如，如果你安装了 ArcGIS Desktop 10.*x*，你在 ArcGIS 程序组中还有一个名为 **Python (command line)** 的命令提示符，它使用 Python 2.7。如果你安装了其他使用 Python 的程序，你可能会有额外的命令提示符。在使用 ArcGIS Pro 时，你应该使用该软件安装的特定命令提示符，这可以确保你拥有与 ArcGIS Pro 兼容的正确 Python 版本，并且可以访问必要的包。

注意命令提示符中的第一行以 `(arcgispro-py3)` 开头，这是作为 ArcGIS Pro 一部分安装的默认 Python 环境。顾名思义，此环境专门用于 ArcGIS Pro 和 Python 3。

环境之后是特定环境在你本地硬盘上安装的完整路径。此路径会因 ArcGIS Pro 的安装方式而异。该路径是运行 Python 时的默认工作目录；在许多情况下，你可能希望将其更改为你选择的自定义目录。

尽管此界面提供了对 Python 所有功能的完全访问，但它在编写和测试脚本方面的支持有限。因此，与其使用命令提示符界面，通常更高效的做法是使用 Python 编辑器。<dfn id="PythonScr-2.xhtml_Python_editor" class="calibre20">Python 编辑器</dfn>（Python editor）具有菜单驱动的界面和用于组织和测试 Python 脚本的工具，使 Python 的使用更加便捷。

Python 编辑器也被称为<dfn id="PythonScr-2.xhtml_integrated_development_environment_(IDE)" class="calibre20">集成开发环境（IDE）</dfn>（integrated development environment，IDE）。"Python 编辑器"和"Python IDE"这两个术语经常互换使用。存在许多 IDE，包括几个开源和商业软件应用程序。有些 IDE 是为特定平台开发的，如 Windows、macOS 或 Linux，而另一些则设计用于一种或多种特定的编程语言，如 Java 或 .NET 语言。

Python 编辑器的完整列表可以在 Python 维基页面（[`wiki.python.org/moin/PythonEditors`](https://wiki.python.org/moin/PythonEditors)）上找到。你使用的编辑器在很大程度上是个人偏好问题，经验丰富的 Python 程序员有他们自己喜欢的编辑器。Python 语法在不同的编辑器中保持不变，因此你不需要为不同的编辑器使用不同的脚本。


 
本章后续讨论的两种 IDE 分别是 IDLE 和 PyCharm。选择这些编辑器是因为它们代表了从非常基础到相对高级的功能范围。然而，本书中的所有代码都可以由任何已正确配置以与 ArcGIS Pro 配合使用的 IDE 来运行。

除了 IDLE 和 PyCharm，本章还讨论了使用 Notebook 和 Python 窗口来编写和运行 Python 代码。这两种方法不被视为 IDE，但它们提供了一些相同的功能。

## 2.4 使用 IDLE

随任何 Python 安装一起提供的默认 IDE 是集成开发环境（IDLE）。注意其中的 `L` 是大写的。IDE 是用于 Python 编辑器的一般术语，而 IDLE 则是作为处理 Python 脚本的默认应用程序提供的特定编辑器。IDLE 虽然基础，但由于它是随 Python 一起安装的默认编辑器，熟悉它是有好处的。你在第 1 章中看到的 Python 代码截图就是使用 IDLE 的。任何安装了 Python 的计算机都会安装 IDLE，因此你可以确定它是可用的。IDLE 也常被称为 Python Shell。"Shell" 是一个通用计算术语，用于描述用户界面，与命令行界面相对。

要访问 IDLE，在 Python 命令提示符中输入 `idle` 命令。你在 `>` 符号所在行末尾的闪烁光标处输入。

![在 Python 命令提示符中输入 idle 命令。](img/ch02_fig002.jpg)

然后按 Enter 键。此命令会启动 IDLE。

![IDLE Shell 界面。](img/ch02_fig003.jpg)

注意顶部应用程序的名称是 IDLE Shell 3.9.18。该应用程序通常被称为 IDLE 和 Shell，你会在一些菜单选项中看到这些引用。因为你从 `arcgispro-py3` 环境启动了 IDLE，所以使用的 Python 版本是与 ArcGIS Pro 一起安装的版本。在撰写本文时，ArcGIS Pro 3.2 对应的版本是 3.9.18，但这会随着软件的未来版本而变化。

由于先启动命令提示符再启动 IDLE 有些不便，你也可以在桌面上创建 IDLE 的快捷方式，或将其添加到 ArcGIS Pro 程序组中。对于典型的 ArcGIS Pro 安装，运行 IDLE 的路径如下：

```
C:\Program Files\ArcGIS\Pro\bin\Python\envs\arcgispro-py3\Lib\idlelib\idle.bat
```

虽然没有为 IDLE 创建程序快捷方式，但文件资源管理器有一个内置快捷方式。浏览到存放一个或多个 Python 脚本的文件夹。当你右键单击 Python 脚本时——即扩展名为 `.py` 的文件——会弹出各种处理该文件的选项，包括 Edit with IDLE (ArcGIS Pro)。此选项仅在本地计算机上安装了 ArcGIS Pro 时才会出现。

![使用 IDLE 打开现有脚本的内置快捷方式。](img/ch02_fig003a.jpg)

如果你有另一个 Python 安装或其他 Python 编辑器，可能会出现其他选项。例如，如果你安装了 ArcMap 10.x，则会有 Edit with IDLE (ArcGIS Desktop) 选项。此选项会打开随 ArcMap 10.x 安装的 IDLE 版本——即使用 ArcMap 10.8.2 时的 Python 2.7.18.4。也可能会有 Edit with IDLE 选项，这通常与独立于 ArcGIS Pro 或 ArcMap 10.x 的单独 Python 安装相关联。

单击 Edit with IDLE (ArcGIS Pro) 会打开用于与 ArcGIS Pro 配合使用的正确版本的 IDLE。脚本会在脚本窗口中打开。要启动 Shell，请单击 Run > Python Shell。

这个内置快捷方式很有帮助，因为它使用了 ArcGIS Pro 中的活动环境。默认情况下，这是 `arcgispro-py3` 环境，但如果 ArcGIS Pro 应用程序正在使用不同的环境，那么以这种方式启动 IDLE 时将使用该环境。这个特性很有帮助，因为其他快捷方式（例如程序组或桌面快捷方式中的条目）仅针对一个环境。然而，从 IDLE 内部并不立即清楚正在使用哪个环境。你必须打开 ArcGIS Pro 并检查活动环境。

或者，要从 IDLE 内部检查正在使用的环境，请在 IDLE Shell 中运行以下代码：

```
>>> import numpy
>>> print(numpy.__file__)
```

注意 `file` 前后各有两个下划线。此代码会打印其中一个包的文件所在位置——在此示例中为 NumPy 包。此位置间接告诉你正在使用的环境。使用默认环境时，结果如下所示：

```
C:\Program Files\ArcGIS\Pro\bin\Python\envs\arcgispro-py3\lib\site-packages\numpy\__init__.py
```

在 IDLE 中，结果如下图所示。

![在 IDLE 中检查 NumPy 包文件位置的 Python 代码。](img/ch02_fig003b.jpg)

结果确认正在使用的环境是 `arcgispro-py3`。

尽管 IDLE 是作为 ArcGIS Pro 安装的一部分安装的，但不会创建程序快捷方式，因为每个环境都有不同的 IDLE 版本。因此，在使用你为 IDLE 创建的任何快捷方式时要小心，因为它们仅针对一个环境。

要在 Windows 中添加此快捷方式，请右键单击桌面，然后单击 New > Shortcut。在对话框中，输入运行 IDLE 的路径。如果你不确定该位置是否正确，也可以浏览到该文件。

![为 IDLE 创建桌面快捷方式。](img/ch02_fig004.jpg)

单击 Next，在下一个对话框中，输入一个有意义的名称，例如 IDLE for Pro。此步骤默认会创建一个带有通用图标的快捷方式。

![IDLE 的通用图标。](img/ch02_fig005.jpg)

你可以将通用图标替换为实际的 IDLE 图标。右键单击快捷方式，单击 Properties，在 Shortcut 选项卡上，单击 Change Icon。浏览到 `idle.ico` 文件，该文件通常位于以下位置：

```
C:\Program Files\ArcGIS\Pro\bin\Python\envs\arcgispro-py3\Lib\idlelib\Icons\idle.ico
```

此文件会将图标替换为实际的 IDLE 图标。

![IDLE 的特定图标。](img/ch02_fig006.jpg)

你现在可以双击图标来启动 IDLE。

每个 Python 安装都带有其自己的 IDLE 版本。如果你安装了 ArcGIS Desktop 10.x，你通常会在 ArcGIS 程序组下有一个名为 IDLE (Python GUI) 的快捷方式。如果你使用的是 ArcMap 10.8.2，并使用此快捷方式启动 IDLE，你会看到它使用的是 Python 2.7.18.4。要与 ArcGIS Pro 配合使用，你应该只使用前面提到的位置中安装的与 ArcGIS Pro 一起安装的 IDLE 版本。使用此版本的 IDLE 可确保你拥有正确的 Python 版本，并可以访问与 ArcGIS Pro 配合使用所需的包。

可以从帮助菜单获取 IDLE 各种菜单项的描述。在 IDLE Shell 菜单栏上，单击 Help > IDLE Help 查看这些描述。有关 IDLE 的更多信息，请访问 [`www.python.org/idle`](https://www.python.org/idle)。

注意 IDLE Shell 窗口中的最后一行以符号 `>>>` 开头。此符号是交互式 Python 解释器的提示符。此提示符表示你可以在此处输入代码并按 Enter，交互式解释器将执行你的命令。

准备好写你的第一行 Python 代码了吗？在 IDLE 的提示符处，在提示符后输入以下文本：

```
>>> print("Hello World")
```

当你按 Enter 时，会出现以下输出：

```
Hello World
>>>
```


 
这里发生了什么？当你按下回车键时，交互式 Python 解释器会读取输入的命令，在下一行打印出 `Hello World`，然后在再下一行给出新的提示符，等待下一次输入。这里的 `print` 一词指的是将文本输出到屏幕上，而不是将文件发送到外部打印机。

现在你已经明白为什么 Python 被称为`解释型编程语言`了。当你输入完命令并按下回车键时，这些命令会被解释并立即执行。

你还会注意到交互式 Python 解释器的另一个特点。只要你输入一些文本，它就会根据输入的性质显示不同的颜色。例如，当你输入 `print` 这个词时，它会变成紫色。同样，字符串 `"Hello World"` 是绿色的。而 print 的输出是蓝色的。

![解释代码元素的颜色标注。](img/ch02_fig007.jpg)

这种颜色标注是交互式 Python 解释器展示代码元素如何被解释的一种方式。在这个例子中，紫色代表函数，绿色代表字符串，蓝色代表输出。这种`语法高亮`是学习代码和编写时检查错误的有用手段。然而要注意，不同 Python 编辑器之间的语法高亮约定各不相同，所以不要太依赖特定的配色方案。

如果你输入了其他对交互式 Python 解释器来说没有意义的内容呢？例如：

```
>>> I like eggs and bacon for breakfast.
```

你会立即收到语法无效的反馈：

```
SyntaxError: invalid syntax
>>>
```

当你学习 Python 语法基础时，直接在交互式 Python 解释器中工作是很有用的。你可以立即得到结果，并且可以持续输入新的代码行，而不用担心保存工作。然而，当你准备编写稍微复杂一些的多行代码时，将其写成可保存的脚本文件会更有益。请记住，写入交互式 Python 解释器的代码通常不打算被保存——尽管你可以将其复制到脚本中并在那里继续。

接下来，你将看到编写脚本与在交互式 Python 解释器中编写代码有何不同。在 IDLE Shell 菜单栏上，点击 File > New File。这个命令会打开一个名为 `untitled` 的新窗口。这是一个脚本窗口，没有提示符。

![在 IDLE 中打开新的脚本窗口。](img/ch02_fig008.jpg)

现在输入与之前相同的代码行：

```
print("Hello World")
```

注意同样的语法高亮也会出现。然而，当你按下回车键时，光标会跳到下一行，但除此之外没有任何反应。这种无反应是因为`脚本`本身不是交互式的。脚本必须作为程序`运行`，命令才能被执行。不过，在运行脚本之前，必须先保存它。在菜单栏上，点击 File > Save As，将你的脚本保存为 `hello.py`。文件扩展名 `.py` 表示这是一个 Python 脚本。

![hello.py 脚本文件的内容。](img/ch02_fig009.jpg)

现在是运行脚本的时候了。在菜单栏上，点击 Run > Run Module。字符串 `Hello World` 被打印到交互式 Python 解释器中。

![打印到交互式 Python 解释器中的文本。](img/ch02_fig010.jpg)

在编程时，同时打开交互式 Python 解释器和你的脚本是非常有用的。如果你想快速尝试某些内容或检查某行代码的语法，可以使用交互式 Python 解释器。另一方面，脚本窗口包含你想要保存并持续工作的实际代码行。你可以通过将结果输出到交互式 Python 解释器来测试你的脚本。

IDLE 是一个不错的基础编辑器，大多数有经验的 Python 程序员都熟悉它。然而，它的功能有些有限，大多数程序员至少会使用另一个 IDE——有时甚至是多个。本书中使用的另一个 IDE 是 PyCharm，接下来将对其进行介绍。在本书的其余部分，假设你可以使用 IDLE 和 PyCharm。然而，你的 Python 代码语法是相同的，与编辑器无关。编辑器之间的主要区别在于 Python 脚本的创建、组织和测试方式，但实际代码是相同的。

## 2.5 使用 PyCharm 作为你的 Python IDE

`PyCharm` 是这里讨论的第二个 IDE。PyCharm 由一家名为 JetBrains 的公司开发。PyCharm 拥有许多面向专业开发人员的功能，其中很多我们目前还用不到，但它在 Python 程序员中很受欢迎。PyCharm 既有付费的专业版，也有免费的社区版；后者对本书来说已经足够。虽然专门针对 Python，PyCharm 也支持其他几种编程语言，包括 JavaScript 和 HTML。

PyCharm 必须单独下载和安装。你可以从 [`www.jetbrains.com/pycharm`](https://www.jetbrains.com/pycharm) 下载该软件。下载并安装 Windows 版本的免费社区版后，需要进行一些配置。如你所记得的，IDLE 是作为 ArcGIS Pro 的一部分安装的。这种安装确保了编辑器使用正确的环境。PyCharm 的情况并非如此，它是独立于 ArcGIS Pro 安装的。

安装 PyCharm 时允许你添加桌面快捷方式，但你也可以手动添加，使用以下文件，不过版本号会随时间变化：

```
C:\Program Files\JetBrains\PyCharm Community Edition 2023.3.2\bin\pycharm64.exe
```

桌面快捷方式如下：

![PyCharm 桌面快捷方式。](img/ch02_fig024.jpg)

以下步骤概述了如何配置 PyCharm，假设 PyCharm 是按照初始默认设置安装的。

双击桌面快捷方式启动 PyCharm Community Edition。如果提示导入 PyCharm 设置，选择 Do Not Import Settings 选项并点击 OK。

在 Welcome to PyCharm 对话框中，点击左侧面板的 Customize，然后选择你喜欢的颜色主题。以下截图中使用的是 Light 颜色主题。

![在欢迎对话框中选择 Light 颜色主题。](img/ch02_fig024a.jpg)

点击左侧面板的 Projects，然后点击 New Project。在 New Project 对话框中，指定项目的位置并为项目命名。

![为项目指定名称和位置。](img/ch02_fig024b.jpg)

接下来，你需要配置 PyCharm 以使用正确的环境来与 ArcGIS Pro 一起工作。对于 Interpreter Type，选择 Custom Environment。对于 Environment，选择 Select Existing。对于 Type，从下拉选项中选择 Conda。对于 Path to Conda，浏览到以下 conda 可执行文件：

```
C:\Program Files\ArcGIS\Pro\bin\Python\Scripts\conda.exe
```

点击 Reload Environments。对于 Environment，从下拉选项中选择 `arcgispro-py3`。

![配置 Conda 以使用正确的环境与 ArcGIS Pro 一起工作。](img/ch02_fig024c.jpg)

点击 Create。这会在你选择的目录中使用选定的解释器 `arcgispro-py3` 启动一个新项目。活动的解释器显示在右下角。

![使用选定解释器的新项目。](img/ch02_fig024d.jpg)


 
“欢迎使用 PyCharm”对话框仅在首次启动 PyCharm 应用程序时出现。因此，了解在项目已打开时如何设置正确的解释器是很有用的。例如，考虑这样一种情况：你使用作为 PyCharm 一部分安装的默认系统解释器。在这种情况下，活动的解释器是 Python 3.12（或最新版本的 Python）。此版本不允许你与 ArcGIS Pro 一起工作。

![PyCharm 的默认系统解释器，Python 3.12。](img/ch02_fig024e.jpg)

要访问 PyCharm 中的菜单选项，请单击 PyCharm 徽标右侧的主菜单图标。

![PyCharm 主菜单。](img/ch02_fig024f.jpg)

你可以在 `File` > `Settings` 下更改现有项目的活动解释器，但通常更有用的是为以后的新项目设置解释器。

从 `File` 菜单中，单击 `New Projects Setup` > `Settings for New Projects`。单击左侧面板中的 `Python Interpreter` 选项。如果你之前在 PyCharm 中配置过 `arcgispro-py3` 环境，它将出现在 Python Interpreter 的下拉选项中。你可以选择此环境并单击 `OK` 关闭 Settings 对话框。如果 `arcgispro-py3` 没有出现在下拉选项中，你需要按照下面的配置步骤操作。

单击 Project Interpreter 下拉箭头右侧的 `Add Interpreter`。

![在 PyCharm 中选择项目解释器。](img/ch02_fig025.jpg)

单击 `Add Local Interpreter` 选项以打开 Add Python Interpreter 对话框。单击左侧的 `Conda Environment` 选项。`Conda Executable` 条目当前为空。单击 `Conda Executable` 条目右侧的浏览图标以打开 Conda Executable 对话框。浏览到 `conda.exe`，路径如下：

`C:\Program Files\ArcGIS\Pro\bin\Python\Scripts\conda.exe`

单击 `OK` 选择此 `conda.exe` 文件并关闭 Conda Executable 对话框。

现在已选择 conda 可执行文件，下一步是选择正确的环境。单击 `Load Environments` 按钮并选择 `Use Existing Environments`。使用下拉列表将 `Use Existing Environments` 选项设置为 `arcgispro-py3`。

![Conda Executable 对话框的完整设置。](img/ch02_fig026.jpg)

如果你之前没有克隆过环境，唯一出现的环境是 `arcgispro-py3`。下拉菜单显示两个选项：路径 `C:\Program Files\ArcGIS\Pro\bin\Python` 和 `arcgispro-py3`，但只有后者是实际的环境。路径出现在这里是因为它是 conda 可执行文件的位置。

![现有的 Python 环境是 arcgispro-py3。](img/ch02_fig027a.jpg)

如果你克隆了环境，这些克隆的环境也会出现在下拉选项中。

![包含克隆环境的下拉选项。](img/ch02_fig027b.jpg)

对于本书，使用默认环境 `arcgispro-py3` 就足够了。使用下拉菜单选择此环境。

单击 `OK` 关闭 Add Python Interpreter 对话框。

Settings 对话框现在显示 `arcgispro-py3` 作为 Python Interpreter。

![默认现在设置为 Python Interpreter。](img/ch02_fig027c.jpg)

设置正确的解释器后，将显示属于 `arcgispro-py3` 环境的包列表。这与 ArcGIS Pro 的 Package Manager 中显示的列表相同。但是，不应在 PyCharm 中管理环境，而应通过 Package Manager 使用 conda 进行管理。

应用这些设置后，你需要启动一个新项目以使用正确的解释器。从 `File` 菜单中，单击 `New Project`。New Project 对话框允许你指定项目的名称和位置，并且默认已选择现有的 conda 环境。

![选择了 conda 环境的新项目。](img/ch02_fig027d.jpg)

请注意，对话框中的 Environment 显示为 `C:\Program Files\ArcGIS\Pro\bin\Python`，但实际使用的环境是 `arcgispro-py3`，它是下拉选项中显示的第一个（通常也是唯一的）环境。

单击 `Create` 创建项目。

![创建新项目。](img/ch02_fig027e.jpg)

项目打开时，当前解释器显示在右下角。

![当前解释器，arcgispro-py3。](img/ch02_fig027f.jpg)

这确认正在使用正确的解释器。

要在 PyCharm 中显示交互式解释器，请单击左侧的 Python Console 图标。

![Python Console 图标。](img/ch02_fig027g.jpg)

你可以放大 Python Console 以更好地查看内容。还建议开启软换行以更好地查看长行文本。单击 Output Actions 图标（位于 Python Console 图标列表的底部）并选择 `Soft-Wrap` 选项。

![选择了 Soft-Wrap 选项。](img/ch02_fig027h.jpg)

此选项确保无论窗口宽度如何，长行文本始终在控制台中保持可见。Python Console 是一个交互式解释器，类似于 IDLE Shell。

![带有 Python Console 的 PyCharm 界面。](img/ch02_fig027.jpg)

请注意 Python Console 如何显示正确的 Python 版本（3.9.18）以及正确的解释器（`arcgispro-py3`）。你现在可以通过键入一行代码并按 Enter 将此控制台用作交互式解释器。PyCharm 对交互式解释器使用不同类型的提示符。IDLE 中的 `>>>` 提示符被替换为 `In [n]`，其中 `n` 是一个整数，随着每个新提示符而增加。

在提示符处键入以下代码：

```
print("Hello World")
```

然后按 Enter。命令被执行，文本被打印到下一行，并出现一个新的提示符。

![在 Python Console 中运行代码。](img/ch02_fig028.jpg)

要在脚本文件中编写代码，请在左侧的 Project 面板中，右键单击你的工作文件夹，然后单击 `New` > `Python File`。命名后，你的脚本将保存到工作文件夹并显示在左侧面板中。你可以编写脚本，然后通过右键单击脚本内部并单击 `Run` 来运行它。你也可以通过在 Project 面板中右键单击脚本内部并单击 `Run`，或从 `Run` 菜单中单击 `Run` 来运行脚本。

结果会打印到脚本下方的新窗口中。这与之前的 Python Console 不同，而是专门用于显示当前脚本运行结果的新 Run 窗口。无论结果如何呈现，Python 代码和结果都与之前使用 IDLE 的示例相同。

![脚本结果打印到 PyCharm 的 Run 窗口中。](img/ch02_fig029.jpg)

PyCharm 有很多选项和功能，使其成为一个相对复杂的 IDE。用户界面也可能让初学者感到畏惧。如果你刚开始学习编程，IDLE 是一个很好的起点，但建议你尝试 PyCharm，以熟悉不同的界面并学习额外的功能。PyCharm 还使在同一应用程序中运行多个环境变得更加容易。

本书中的示例使用 IDLE 作为主要 Python 编辑器，并参考 PyCharm 来说明 IDLE 中不可用的功能。选择 Python 编辑器在很大程度上取决于你，但建议你尝试几种，以确定你觉得哪种更容易使用。你也可以从与同事或同学讨论他们使用哪种 IDE 中受益。本书中的代码示例可以在任何与 Python 3 兼容的 IDE 中使用，前提是将其配置为使用正确的 ArcGIS Pro 环境。

## 2.6 其他 IDE 说明


 
除了 PyCharm 等专用 Python 编辑器外，通用代码编辑器也可用于编写 Python 脚本。这些编辑器通常提供语法高亮、格式化选项以及其他代码处理功能。广泛使用的代码编辑器示例包括 Microsoft Visual Studio 和 Eclipse。通常，这些代码编辑器支持多种编程语言。因此，有经验的代码开发人员可以使用单个编辑器来处理多种语言。例如，Visual Studio 主要用于使用 C# 开发运行在 .NET 框架上的应用程序，但也可以用于 Python。同样，Eclipse 广泛用于 Java 开发，但通过添加 PyDev 模块，也可以用它来编写 Python。

需要注意的是，像 Visual Studio 和 Eclipse 这样的编辑器具有大量初学者 Python 编码人员不需要的功能。为了让学习曲线不那么陡峭，如果你刚开始学习 Python，建议你使用 IDLE 或 PyCharm 等专用 Python 编辑器。专用 Python 编辑器相比其他编辑器有一些优势，包括编写 Python 脚本几乎不需要自定义配置。

## 2.7 使用 Notebook

除了 IDLE 或 PyCharm 等 Python 编辑器外，Notebook 也被广泛用于编写和运行 Python 代码。本节介绍什么是 Notebook，以及如何在 ArcGIS Pro 中使用它们来处理 Python 代码。

Jupyter Notebook 是一个开源 Web 应用程序，支持多种编程语言，包括 Julia、Python 和 R。虽然 Jupyter Notebook 不具备传统 IDE 的全部功能，但它提供了一种直观且交互式的代码开发方式。Jupyter Notebook 在数据科学和可视化应用中很受欢迎。这种方法已被整合到 ArcGIS Pro 中，称为 ArcGIS Notebook。你可以在 ArcGIS Pro 中创建 Notebook 来编写和运行 Python 代码，而无需使用单独的应用程序。

Notebook 以 `.ipynb` 扩展名的文件形式存储。单个 Notebook 文档包含的不仅仅是代码，还可以包含普通文本、图像、外部链接以及用户创建的其他元素。这与扩展名为 `.py` 的 Python 脚本文件有本质区别，后者只包含代码和注释形式的普通文本。

你可以在 Web 浏览器中使用 Jupyter Notebook 或 JupyterLab 等 Web 应用程序来处理 `.ipynb` 文件。更多信息请参见 [`jupyter.org`](https://jupyter.org)。然而，在使用 Python 处理 GIS 相关工作流时，处理 Notebook 最方便的方式是直接在 ArcGIS Pro 内部进行。

在 ArcGIS Pro 的功能区中，单击 **Analysis** 选项卡，在 **Geoprocessing** 组中，单击 **Python** 按钮的下拉箭头，然后单击 **Python Notebook**。

![ArcGIS Pro 中的 Python Notebook。](img/ch02_fig30a.jpg)

直接单击 **Python** 按钮也会打开一个新的 Notebook，但下拉菜单可以让你看到可以在 **Python Notebook** 和 **Python Window** 之间进行选择。**Python 窗口**是在 ArcGIS Pro 中运行 Python 代码的另一种方式，这将在下一节中解释。

Notebook 打开后，它会以新视图的形式出现在 ArcGIS Pro 的主窗口中。新的 Notebook 以 `.ipynb` 文件的形式存储在你的项目主文件夹中。新的 Notebook 也会出现在 **Catalog** 窗格中的 **Notebooks** 文件夹下。

Notebook 中的代码以单元格（cell）的形式组织。单击 Notebook 中的空单元格。

![带有空单元格的新 Notebook。](img/ch02_fig30b.jpg)

轮廓变为绿色。输入以下代码行：

```
print("Hello Notebook!")
```

![在 Notebook 单元格中输入的代码。](img/ch02_fig30c.jpg)

在单元格上方的工具栏中，单击 **Run** 按钮。

单元格中的代码运行，结果打印在单元格下方。下方会添加一个新的空单元格。

![在执行代码下方添加的新空单元格。](img/ch02_fig30d.jpg)

你也可以通过按 `Ctrl+Enter` 来运行当前选中的单元格。你可以通过在每行后按 Enter 键，在单个单元格中添加多行代码。这与在 Python 编辑器的交互窗口中运行代码相比有些违反直觉，因为在交互窗口中按 Enter 键会运行该行代码。

Notebook 中的代码以单元格的形式组织。单元格运行后，其旁边的数字表示运行顺序。Notebook 提供了管理单元格的工具，包括合并、复制、粘贴和移动。除了 Python 代码外，Notebook 还可以包含其他元素，包括格式化文本、URL、图形、数学符号、HTML 页面以及各种类型的多媒体。

在 ArcGIS Pro 中使用 Notebook 的好处之一是无需安装或配置 Python 编辑器。在 Notebook 中运行 Python 代码时，会自动使用 ArcGIS Pro 中的活动环境。Notebook 也可以托管在 ArcGIS Enterprise 或 ArcGIS Online 中。

Notebook 缺少 Python 编辑器中的一些功能，例如语法检查和调试，但与 ArcGIS Pro 应用程序的紧密集成使它们成为处理 Python 代码的有意义的替代方案。本书的其余章节依赖于更传统的 Python IDE，如 IDLE 和 PyCharm。本书中的大多数代码也可以使用 ArcGIS Pro 中的 Notebook 来运行。但是，编写和测试代码的外观和感觉会有所不同，尤其是在查看结果方面。

## 2.8 使用 Python 窗口

你也可以通过使用 Python 窗口，直接在 ArcGIS Pro 内部使用 Python。要在 ArcGIS Pro 中打开 Python 窗口，单击 **Analysis** 选项卡，然后在 **Python** 旁边的下拉箭头处，单击 **Python 窗口**图标。

![ArcGIS Pro 中的 Python 窗口图标。](img/ch02_fig030.jpg)

在 Python 窗口中，顶部部分称为 **transcript**（记录），底部部分称为 **Python prompt**（Python 提示符）。记录最初是空白的。它提供了先前输入的 Python 代码及其结果的记录。

![没有任何代码的空 Python 窗口。](img/ch02_fig031.jpg)

你可以在 Python 提示符中输入你的代码行。请注意，它被称为提示符，即使没有 `>>>` 符号。

![在提示符中输入了单行代码的 Python 窗口。](img/ch02_fig032.jpg)

代码输入后，按 Enter 键运行代码。代码行被复制到记录中，结果出现在记录中的下一行。

![代码行和结果出现在记录中的 Python 窗口。](img/ch02_fig033.jpg)

Python 窗口允许快速测试相对简单的代码行，但没有单独的脚本窗口。因此，Python 窗口相当于 IDLE 中的交互式解释器和 PyCharm 中的控制台，但缺乏 IDE 的完整功能。

## 2.9 关于本书中 Python 脚本和示例代码的重要说明

Python 脚本，顾名思义，就是模块。模块是 Python 组织代码的最高级别。包含 Python 脚本的实际文件是一个简单的文本文件，因此任何文本编辑器都可以用来编写脚本。Python 脚本的文件扩展名是 `.py`，它会自动与 Python 编辑器关联。因此，即使 Python 脚本具有 `.py` 文件扩展名，其内容也是没有任何格式的纯文本。

当你使用 Python 编辑器时，代码会以语法高亮和其他功能的形式变得生动起来，如前面的示例所示。这些功能使审查现有代码和编写新代码变得更加容易。


 
使用记事本（Notepad）等基本文本编辑器编写 Python 脚本时要小心。文本编辑器并非专门为编写代码而设计，它们无法保留脚本的正确格式，也不提供语法高亮或任何其他有助于编写格式正确脚本的工具。请确保你的编辑器是专门为处理 Python 代码而设计的，例如本章中讨论的示例 IDE。

Python 脚本名称必须以字母开头，后面可以跟任意数量的字母、数字或下划线。脚本名称不应使用 Python 关键字。第 4 章将介绍 Python 关键字。

每当书中的示例代码前面出现提示符（`>>>`）时，表示代码正在交互式解释器中编写，例如 ArcGIS Pro 中的 Python 窗口或 IDLE 中的交互式窗口。按下 Enter 后，代码行会立即执行。前面带有提示符的代码示例如下：

```
>>> print("Hello World")
```

正如前面的示例所示，并非所有编辑器都使用相同的 `>>>` 符号。例如，PyCharm 中的 Python 控制台使用 `In [n]` 的表示法，其中 `n` 代表行号。ArcGIS Pro 中的 Python 窗口则完全不使用符号。因此，`>>>` 符号仅用于表示代码应以交互方式运行，无论使用哪种编辑器以及前面是否有符号（如果有的话）。

每当示例代码前面没有提示符时，如下所示，表示代码正在写入脚本窗口。代码必须保存为扩展名为 `.py` 的脚本文件，然后必须从脚本中运行才能执行。

```
print("Hello World")
```

脚本的运行结果会打印到交互式窗口中。然而，本书中的大多数示例代码既可以在交互式解释器中运行，也可以作为脚本的一部分运行。

## 在 Python 窗口中编写和运行代码

Python 窗口是一种快速便捷的方式，用于编写简短的 Python 代码来运行地理处理工具，同时充分利用 Python 的完整功能。它还为初学者学习 Python 提供了很好的途径。

Python 窗口可用于运行一行或多行 Python 代码。这是一个试验语法和处理短代码片段的有用场所。术语*片段*（*snippet*）在编程中用于表示一小部分代码，通常只有几行。脚本编写思路可以在 Python 窗口中进行测试，然后再将代码用于更大的独立脚本中。ArcGIS Pro 中直接提供的 Python 功能也为访问和执行地理处理任务提供了高效的机制。

Python 窗口是 ArcGIS Pro 中的一个*窗格*（*pane*），类似于地理处理窗格或目录窗格。窗格可以根据需要调整大小、移动和停靠。虽然按照 ArcGIS Pro 的术语它是一个窗格，但大家都称之为 Python 窗口。

![ArcGIS Pro 中的 Python 窗口。](img/ch02_fig034.jpg)

Python 窗口的底部是交互式 Python 解释器，也称为 Python 提示符或输入部分。在这里你可以逐行输入 Python 代码。注意默认消息是"在此处输入 Python 代码"，但一旦你开始使用 Python 窗口，此消息就会消失。这里没有像某些其他交互式解释器那样的命令提示符（`>>>`）。

Python 窗口的顶部称为记录（transcript）或输出部分。当在提示符中输入 Python 代码并运行代码行时，记录部分会显示此代码及其结果。记录提供了所有先前输入的 Python 代码的记录，这也是其名称的由来。

记录部分和提示符部分之间的分割一开始可能有点违反直觉，因为它不同于 IDLE 等其他交互式解释器。在 IDLE 中，你输入一行代码，按 Enter，结果会打印到同一窗口的下一行。另一方面，输入和输出之间的分割在其他用户界面中很常见，而且相对容易习惯。

在 Python 窗口的提示部分中逐行输入 Python 代码。按 Enter 后，代码被执行，结果立即显示在记录部分中。考虑以下示例。

在提示符中输入以下代码行：

```
x = 7
```

此代码将值 7 赋给变量 `x`。

![Python 窗口中的代码行。](img/ch02_fig035.jpg)

当你在代码行末尾按 Enter 时，代码被执行。代码行现在出现在记录部分中。

![已执行的代码出现在 Python 窗口的记录部分中。](img/ch02_fig036.jpg)

接下来，输入以下代码行：

```
x * 3
```

执行此代码会进行简单的计算。当你输入代码并按 Enter 时，代码出现在记录部分中，下一行显示计算结果。

![已执行的代码和结果出现在 Python 窗口的记录部分中。](img/ch02_fig037.jpg)

你可以继续以这种方式输入代码以执行更长的工作流程。

要清除记录，请在记录部分内部右键单击，然后单击"清除记录"。请记住，当你清除记录时，代码中使用的任何变量在当前会话中仍保留其值。所有先前执行的代码也保留在内存中，即使它不再显示在 Python 窗口中。当你关闭 Python 窗口时，所有代码也保留在内存中，记录的内容保持不变。当你保存项目时，记录的内容和你使用的所有代码都会被保存。此功能允许你从上次离开的地方继续处理代码。

在某些情况下，单行代码无法单独运行。考虑以下代码示例：

```
x = 17
if x == 17:
    print("Correct")
```

此示例为名为 `x` 的变量赋值，然后检查该值。在现实场景中，`x` 的值可能来自外部来源，例如用户。`if` 语句表示代码块的开始，因此下一行必须缩进。`if` 语句属于*多行结构*的一部分——必须至少有一行额外的代码才能执行。换句话说，第二行代码无法单独运行。

Python 窗口识别此结构，因此当你输入第二行代码并按 Enter 时，代码不会运行，而是提示符跳到下一行。

![if 语句后的代码块开始。](img/ch02_fig038.jpg)

Python 窗口还会为下一行代码添加*缩进*。当你键入下一行代码时，它会自动缩进，因为 `if` 语句后面总是跟着带缩进的代码块。

你现在可以继续输入第三行也是最后一行代码。

![if 语句后的代码块。](img/ch02_fig039.jpg)

默认情况下，Python 窗口不会假设多行结构已完成，你可以继续编写代码块而无需运行代码。当你按 Enter 时，光标跳到缩进的下一行代码。

![新的缩进代码行。](img/ch02_fig040.jpg)

当你完成代码块的编写并想要运行它时，只需在提示符处按 Enter 而不输入任何新代码。此步骤会运行代码块，代码会显示在记录中，包括任何结果。

![已执行的代码和结果出现在 Python 窗口的记录部分中。](img/ch02_fig041.jpg)


 
当一行代码未被执行而是跳转到下一行代码时，它也被称为<dfn id="PythonScr-2.xhtml_secondary_prompt" class="calibre20">辅助提示符（secondary prompt）</dfn>。辅助提示符使得在一次性运行之前可以完成多行代码。Python 窗口会自动识别多行结构，例如 `if` 语句示例。这种用法与其他 Python IDE 的功能一致。

Python 的所有核心功能，以及 ArcGIS Pro 中的所有地理处理工具，都可以在 Python 窗口中使用。在编程术语中，这意味着功能是<dfn id="PythonScr-2.xhtml_exposed" class="calibre20">公开的（exposed）</dfn>。此外，在 Python 中工作的一个优势是你可以与地图中的图层进行交互。

以下是在 Python 窗口中使用地理处理工具的示例。Get Count 工具用于确定要素类或表的行数。在此示例中，要素类是从当前地图中的图层获取的，并打印 Get Count 工具的结果。

![对地图图层运行 Get Count 工具的结果。](img/ch02_fig042.jpg)

名为 `rivers` 的图层位于当前地图中，因此可以直接通过其名称调用。你也可以引用磁盘上的要素类和其他数据集；第 5 章将涵盖此主题。同样，此时不必担心语法问题。基本思想是 Python 窗口可用于调用任何可用的地理处理工具。你可以在 ArcGIS Pro 中测试代码、练习 Python 语法并保存代码。

当你运行一行代码时，Python 窗口的提示部分将被禁用，你会在提示的左上角看到一个 X，并有一系列圆点移动以指示代码正在运行，如图所示。

![Python 窗口中代码运行示例。](img/ch02_fig043.jpg)

通常，此指示器只显示很短的时间，但如果 X 保持可见且你希望取消，可以单击 X 停止代码。

最初，从 Python 窗口运行工具似乎比使用常规工具对话框更费力。然而，使用 Python 窗口有许多优点：

* 除了能够使用所有常规地理处理工具外，还可以使用其他非工具功能，例如列出和描述数据、处理环境设置以及访问地理处理消息。

* 自动完成功能可以协助编写正确的代码，包括地理处理工具所需的语法。第 2.11 节涵盖自动完成。

* 可以使用 `if-else` 逻辑实现条件执行。

* 可以使用 `for` 和 `while` 循环对多组数据进行迭代。

* 可以访问标准 Python 模块中的任何功能，包括字符串、文件和文件夹的操作。

* Python 提供了对许多第三方包的访问，扩展了数据操作的可能性。

* 在 Python 窗口中编写的代码块可以保存到 Python 文件中，以便在 Python 编辑器中使用，并且可以将现有脚本文件中的代码加载到 Python 窗口中。

其中一些优点将在以下章节中探讨，而其他优点将在后续章节中介绍。

## 2.11 在 Python 窗口中获取帮助

在 Python 窗口中工作时，犯小错误是很常见的。考虑以下示例，其中图层的名称输入不正确。

![Python 窗口中的错误消息示例。](img/ch02_fig044.jpg)

<details id="2"><summary>描述</summary>

错误 000732：输入行：数据集 river 不存在或不受支持。执行失败（GetCount）。</details>

图层 `river` 在当前地图中不存在——它应该是 `rivers`。报告了几条消息，指示工具由于参数无效而未运行。你可以单击错误代码链接到 ArcGIS 帮助页面，获取有关错误的详细说明。

无需再次输入代码行，你可以使用上箭头键和下箭头键访问先前输入的代码。你只需调出上一行代码并进行更改。

将光标放在提示符内，按上箭头调出上一行代码。

![使用上箭头调出先前的代码行。](img/ch02_fig045.jpg)

然后进行更正并运行代码。

![运行更正后的代码的结果。](img/ch02_fig046.jpg)

上箭头键和下箭头键减少了在访问先前代码行时所需的重新输入量。

通过使用<dfn id="PythonScr-2.xhtml_autocompletion_prompt" class="calibre20">自动完成提示（autocompletion prompts）</dfn>，也可以减少输入需求。例如，当你开始输入 `arcpy.Get` 时，会显示一个下拉列表，列出所有以 `Get` 开头的 ArcPy 函数。你可以通过单击列表中的项目来进行选择，提示符将填充该项目。

![Python 窗口中自动完成提示的示例。](img/ch02_fig047.jpg)

此功能大大减少了记忆地理处理工具和其他函数确切名称的需求，限制了拼写错误的数量，并且比输入完整名称快得多。

Python 窗口的自动完成提示还包括设置参数值的辅助功能。例如，当你开始输入工具参数且需要输入要素类时，会提示可用图层的列表，如图所示。

![Python 窗口中参数提示的示例。](img/ch02_fig048.jpg)

<details id="3"><summary>描述</summary>

三个可用图层包括 rivers、soils 和 wetlands。</details>

在这种情况下，地图包含三个图层，每个图层都是 Get Count 工具的有意义输入参数。你选择感兴趣的图层，提示符将填充该图层的名称。生成的代码自动包含正确的语法——在这种情况下，图层名称周围使用引号，参数周围使用括号。

![完整且正确代码的示例。](img/ch02_fig049.jpg)

<details id="4"><summary>描述</summary>

count = arcpy.management.GetCount('rivers').</details>

Python 窗口中的提示还扩展到先前代码行中使用的变量。例如，当你开始输入 `print(co` 时，会提示一个列表，其中包含以字母 `co` 开头的、可以合理使用的元素。在此示例中，这包括变量 `count`，它在前一行中被赋值。

![Python 窗口中自动完成提示的示例。](img/ch02_fig050.jpg)

<details id="5"><summary>描述</summary>

自动完成提示包括 `compile()`、`complex()`、`ConnectionAbortedError()` 等，直到 `count`。</details>

自动完成的另一个有用方面是语法辅助。例如，当你开始输入 `print(` 时，Python 窗口会自动在末尾添加右括号，即使你还没有完成输入左括号后面的内容。

有效利用这些提示可以减少必要的输入量并减少拼写错误。提示还会提醒你正确的语法，因此它们可以帮助你学习如何编写 Python 代码。

Python 窗口提供的另一个帮助示例是显示通用工具语法。当在提示符中输入工具的准确名称时，会弹出一个窗口显示工具语法，如图所示。

![弹出窗口中工具语法的示例。](img/ch02_fig051.jpg)

此弹出窗口显示特定工具的参数并解释每个参数。将鼠标悬停在蓝色信息图标上会显示工具的解释，单击该图标会链接到工具的在线帮助页面。


 
 `Get Count` 工具只有一个参数，语法也很直观。然而，对于一些不常用的工具，语法可能就没那么直观 isme 了。有些工具还有大量参数，如果不查阅语法，编写代码会更加困难。

图中所示的例子说明了一个很少使用且参数众多的工具。在提示中提供语法信息，有助于写出正确的语法。

![参数众多工具的语法示例。](img/ch02_fig052.jpg)

弹出窗口包含两个部分。上半部分显示工具的语法，下半部分显示当前活动参数的说明。该活动参数会随着你的输入实时更新，说明内容也会相应变化。

Python 窗口完全集成在地理处理框架中。例如，在 Python 窗口中运行的任何地理处理工具的输出都会添加到当前地图中。此外，在 Python 窗口中运行的任何工具都会出现在地理处理历史记录中，可通过历史记录窗格访问。

下图中的示例展示了如何从 Python 窗口运行 `Buffer` 工具，使用当前地图中的图层作为输入。生成的地理数据库要素类被添加到当前地图中，该工具也被添加到地理处理历史记录中。

![在 Python 窗口中运行 Buffer 工具的结果被添加到当前地图，该工具被添加到地理处理历史记录。](img/ch02_fig053.jpg)

另一种减少输入的方法是直接拖放元素到 Python 窗口。在 Python 窗口打开的情况下，你可以从 ArcGIS Pro 的其他窗格中拖放许多元素，包括地理处理窗格中的工具、内容窗格中的一个或多个图层，甚至是从历史记录窗格中已经运行过的工具。下图展示了将之前运行过的工具从地理处理历史记录拖放到 Python 窗口的提示部分时的情况。

![将 Buffer 条目从地理处理历史记录拖入 Python 窗口提示部分后的代码。](img/ch02_fig054.jpg)

<details id="6"><summary>说明</summary>

记录部分显示了运行 `Buffer` 工具的代码，只有前三个参数。提示部分显示了来自历史记录的代码，所有参数都已填写完整。</details>

语法可能看起来有些不同，但工具参数实际上是相同的。第 5 章详细介绍了如何在 Python 中处理工具参数。

能够将地理处理历史记录条目拖放到 Python 窗口是学习 Python 语法的好方法。你可以使用常规的工具对话框运行地理处理工具，然后将代码片段从历史记录窗格拖放到 Python 窗口中查看其语法。

## 2.12 探索 Python 窗口选项

在 Python 窗口中右键单击还可以使用其他几个选项。在记录部分，你可以选择一行或多行，右键单击，然后点击 `复制`。你也可以在记录部分右键单击，然后点击 `全选` 选项再进行复制。如果你想将代码复制到另一个文件（如不同 IDE 中的脚本）中，这会很有用。其他选项还可以让你清除记录或保存整个记录。

提示部分包含右键选项 `复制`、`剪切`、`粘贴` 和 `全选`。此外，`清除窗口` 可以移除提示部分中的任何代码，`加载代码` 允许你从 Python 文件中导入现有代码。

在这些选项中，`保存记录` 和 `加载代码` 是最有用的几个。以下各节将更详细地讨论这些功能。

## 2.13 在 Python 窗口中保存工作

Python 窗口非常适合运行相对较短的 Python 代码段。你可以试验 Python 语句并立即获得结果。单行代码也可以再次运行。然而，Python 窗口并不用于创建较长和更复杂的 Python 代码。为此，你需要 Python 脚本。

要在其他编辑器中使用你已经在 Python 窗口中写好的代码，可以通过在 Python 窗口中右键单击，然后点击 `保存记录` 来保存内容。Python 窗口的内容可以保存为 Python 文件（`.py`），然后你可以在你首选的 IDE 中打开。

考虑前面章节中图所示的例子。

![Python 窗口记录部分中的示例代码。](img/ch02_fig055.jpg)

<details id="7"><summary>说明</summary>

`count = arcpy.management.GetCount('points')`

`print(count)`

`22`</details>

将记录保存为 Python 文件后，可以在不同的 Python 编辑器中打开脚本——在本例中，如图所示为 IDLE。

![IDLE 中 getcount.py 脚本的内容。](img/ch02_fig056.jpg)

脚本包含 Python 窗口记录部分的所有代码行，而任何结果都以 `#` 符号开头的注释形式显示。第一行代码还提供了关于使用 UTF-8 编码的注释。这行代码表示该代码使用 8 位块来表示字符，这是编码字符的几种方式之一。第 4 章提供了更多关于 <dfn id="PythonScr-2.xhtml_encoding" class="calibre20">编码</dfn> 的信息。

现在你可以在你选择的 Python 编辑器中编辑脚本了。

## 2.14 将代码加载到 Python 窗口

Python 窗口是一个交互式解释器，通常你可以用它快速执行几行短代码。然而，你也可以将已经写好并保存为文件的代码加载到 Python 窗口中。你可以从 Python 编辑器或文本编辑器中复制代码并粘贴到 Python 窗口中。你也可以使用 `加载代码` 选项来导入脚本的完整内容。

考虑之前导出的脚本（即 `getcount.py`）。从 Python 窗口中空的提示部分开始，右键单击并点击 `加载代码`。然后选择一个 Python 脚本文件，例如 `getcount.py` 脚本。

![加载到 Python 窗口中的 getcount.py 脚本内容。](img/ch02_fig057.jpg)

当现有脚本被加载时，注意所有行都会被添加到提示部分，包括任何注释。脚本中的代码行在加载时不会逐一运行。这允许你在运行代码之前预览所有代码行并进行任何必要的修改。

当你按 `Enter` 键运行代码时，代码会被执行并出现在记录中，同样包括任何注释。

![在 Python 窗口中运行加载脚本的结果。](img/ch02_fig058.jpg)

通常，你不会想在 Python 窗口中运行冗长的脚本，但与输入或复制粘贴单个代码行相比，加载现有代码块可以节省时间。

能够将工作保存为脚本、从脚本加载现有代码，以及从现有脚本复制粘贴代码，使得在 Python 窗口和 Python 编辑器之间来回切换更加容易。最终，你通常会希望将最终代码保存为脚本文件以供将来使用。

## 2.15 为 ArcGIS Desktop 10.x 使用 IDE

尽管本书严格专注于在 ArcGIS Pro 中使用 Python，但许多仍在使用 ArcGIS Desktop 10.x 的用户可能会发现他们需要为两个版本运行脚本。同时运行两个版本可能会带来挑战，因为你使用的是两个不同版本的 Python。这两个版本可以共存于一台计算机上，但你需要调整 IDE 的使用方式。本节解释了如何配置 IDE，以便你可以同时运行两个版本。


 
首先，在 ArcGIS Desktop 10.x 中使用 IDLE 非常直接，因为它在典型安装时会作为快捷方式安装。你可以通过搜索名为 `IDLE` (Python GUI) 的应用程序来启动 IDLE。该应用程序位于 ArcGIS 程序组中。运行此应用程序会弹出 Python Shell。

![Python 2.7.18.4 的 Python Shell](img/ch02_fig059.jpg)

此版本的 IDLE 运行 Python 2.7.18.4，无法用于运行为 Python 3 编写、供 ArcGIS Pro 使用的脚本。不过，其界面与 IDLE 3.9.18 Shell 几乎完全相同。ArcGIS Desktop 10.x 仅使用单一环境，因此你无需担心不同版本的 IDLE。

PyCharm 是处理两个 Python 版本的绝佳选择，因为其配置相对简单。单个 PyCharm 安装可以使用多个解释器。要为此目的配置 PyCharm，请点击 `File` > `New Projects Setup` > `Settings for New Projects`。在设置对话框中，点击左侧面板中的 `Project Interpreter`。忽略下拉菜单中的现有选项，而是点击右侧的 `Add Interpreter`。然后点击 `Add Local Interpreter`。在添加 Python 解释器对话框中，点击左侧的 `System Interpreter`。PyCharm 很可能已经识别了作为典型 ArcGIS 安装一部分安装的解释器，包括 `C:\Python27\ArcGIS10.8\python.exe`。如果未识别此解释器，你可以手动浏览到此文件。

![在 PyCharm 中添加 Python 2.7 解释器](img/ch02_fig060.jpg)

选择系统解释器后，它将显示为项目解释器。此解释器的包列表也会显示出来。点击 `OK` 以应用项目解释器。你可能需要重新启动计算机才能使设置生效。在 PyCharm 中启动新项目时，你可以选择使用其中一个预先配置的解释器。在新建项目对话框中，点击 `Existing interpreter` 选项。你现在可以选择使用适用于 ArcGIS Desktop 10.x 的 Python 2.7 解释器，或适用于 ArcGIS Pro 的 Python 3.9 解释器。

![在 PyCharm 中使用现有解释器的选项](img/ch02_fig061.jpg)

PyCharm 可以轻松地在 Python 2.7 和 Python 3.9 之间切换，也可以在 ArcGIS Pro 的多个环境之间切换——所有这些只需单个 PyCharm 安装即可完成。这种能力使 PyCharm 成为具有多个版本或环境的复杂项目的强大 IDE。

## 要点回顾

- 使用 Python 需要使用编辑器，例如通用代码编辑器或专用 Python 编辑器。随每个 Python 版本安装的默认 Python 编辑器称为 `IDLE`。本书使用 `IDLE` 和 `PyCharm`。PyCharm 必须单独安装和/或配置。
- `IDLE` 默认已安装，但你可能需要手动添加桌面快捷方式。`PyCharm` 需要单独安装，然后进行若干配置步骤，以便为 ArcGIS Pro 使用正确的 Python 环境。
- 尽管每个编辑器的外观和感觉不同，但所有编辑器都允许你使用交互式解释器逐行运行 Python 代码，以及作为完整的 Python 脚本运行。实际的 Python 代码是相同的，不依赖于所使用的编辑器。
- 如果你的项目需要同时为 ArcGIS Pro 和 ArcGIS Desktop 10.x 编写脚本，建议使用 `PyCharm` 作为编辑器，因为它可以更轻松地处理多个版本和环境。`IDLE` 需要为每个 Python 版本和环境使用不同的版本。
- Notebook 是传统 Python 编辑器（如 `IDLE` 和 `PyCharm`）的良好替代方案。Notebook 已集成到 ArcGIS 中，无需安装或配置。Notebook 中的 Python 代码按单元格组织。除了 Python 代码外，Notebook 还可以包含格式化文本、URL、图像和其他几种元素。
- ArcGIS Pro 包含 Python 窗口，它作为 Python 的交互式解释器工作。Python 窗口是一种快速便捷的方式，可以在利用 Python 全部功能的同时运行地理处理工具。它还为初学者学习 Python 提供了绝佳途径。
- 你在 Python 窗口的提示部分输入代码，转录部分记录所有已运行的代码，以及任何结果或消息。
- Python 窗口与 ArcGIS Pro 中的地理处理框架完全集成。你可以使用当前地图中的图层作为工具输入，输出会添加到当前地图中，执行的工具会添加到地理处理历史记录中。你还可以将图层和工具拖入 Python 窗口，以辅助编写代码。
- Python 窗口包含多种类型的自动完成提示，以辅助编写正确的语法并减少拼写错误。
- 你可以将 Python 窗口中的代码保存到脚本文件，也可以将现有脚本中的代码加载到 Python 窗口中。

## 关键术语

- autocompletion prompt
- command line
- command prompt
- conda
- console
- encoding
- environment
- exposed
- IDLE Shell
- indentation
- integrated development environment (IDE))
- Integrated DeveLopment Environment (IDLE))
- interactive interpreter
- interpreted programming language
- Jupyter Notebook
- module
- multiline construct
- notebook
- package
- package manager
- pane
- print
- prompt
- PyCharm
- Python editor
- Python environment
- Python Shell
- Python window
- run
- script
- secondary prompt
- snippet
- syntax highlighting
- transcript
- virtual environment


 
 ## 复习问题

*   IDE 代表什么？
*   Python 是一种解释型语言，这意味着什么？
*   每个版本的 Python 都自带哪个 Python 编辑器？
*   有哪些推荐的 Python 编辑器可用于 ArcGIS Pro？
*   推荐的 Python 编辑器之间有哪些异同点？
*   安装和/或配置每个推荐的 Python 编辑器的一般步骤是什么？
*   使用 ArcGIS Pro 时的默认 Python 环境是什么？
*   什么是语法高亮？
*   Python 脚本文件的文件扩展名是什么？
*   如何在 ArcGIS Pro 中打开 Python 窗口？
*   Python 窗口的两个部分是什么，各自有什么用途？
*   Python 窗口中有哪些典型的自动完成提示示例，它们如何帮助你编写正确的代码？
*   Python 窗口的哪些特性表明它与 ArcGIS Pro 的地理处理框架完全集成？
*   如何将 Python 窗口中的代码保存到脚本文件，以及如何将现有脚本加载到 Python 窗口中？

# 第 3 章 ArcGIS Pro 中的地理处理

## 3.1 简介

本章介绍 ArcGIS Pro 中的地理处理框架，包括工具、模型和脚本的使用。理解地理处理框架有助于编写高效的 Python 脚本。Python 和 ModelBuilder 经常配合使用，因此充分了解 ModelBuilder 对于充分发挥 Python 脚本的作用至关重要。

## 3.2 什么是地理处理？

ArcGIS Pro 中的地理处理可用于执行空间分析和建模，以及自动化 GIS 任务。一个典型的地理处理工具接收输入数据（要素类、栅格或表），执行地理处理任务，并生成输出数据。ArcGIS Pro 包含一千多个地理处理工具。地理处理工具的示例包括创建缓冲区、向表中添加字段以及对地址表进行地理编码等工具。

![地理处理工具的概念示意图。](img/ch03_fig001.jpg)

地理处理通过创建序列来组合一系列工具，从而支持工作流的自动化。一个工具的输出有效地成为下一个工具的输入。在 ArcGIS Pro 中，可以通过模型和脚本来组合地理处理工具，从而创建这些自动化工作流。

ArcGIS Pro 中的地理处理框架由一组用于组织和运行工具的窗口和对话框组成。该框架使得创建、运行、管理、记录和共享地理处理工作流变得容易。地理处理包含一组操作数据的工具。基本的地理处理框架包括以下内容：

*   一组工具，按工具箱和工具集进行组织
*   查找和运行工具的方法
*   环境设置和其他控制工具运行方式的地理处理选项
*   用于指定工具参数和控制工具执行的工具对话框
*   ModelBuilder，一种用于创建模型的可视化编程语言，支持工具的序列化
*   用于使用 Python 运行工具的 Python 窗口
*   记录正在执行的工具的地理处理历史
*   创建 Python 脚本并将其用作工具的方法

以下各节将更详细地描述这些组件。该地理处理框架的一些特性使得以一致而灵活的方式使用工具成为可能。这些特性包括：

*   所有工具都可以从其工具箱中访问，这为访问工具、模型和脚本提供了一致的流程。
*   所有工具都以类似的方式进行记录，从而实现一致的编目和搜索。
*   所有工具都具有类似的用户界面（工具对话框），用于指定工具参数。

## 3.3 使用工具箱和工具

地理处理工具对数据集执行操作。具体可用的工具取决于你拥有的许可级别：Basic、Standard 或 Advanced。然而，几乎所有常用工具都属于 Basic 许可。工具的可用性还取决于你是否拥有扩展模块的许可，例如 ArcGIS 3D Analyst™、ArcGIS Network Analyst™ 和 ArcGIS Spatial Analyst™。不过，无论许可级别或扩展模块如何，工具的组织方式都保持不变。

地理处理工具通常通过"地理处理"窗格访问。要在 ArcGIS Pro 中打开此窗格，请单击"分析"选项卡，然后单击"工具"。

![地理处理窗格。](img/ch03_fig002.jpg)

使用"地理处理"窗格定位工具有多种方式：

*   可以按名称搜索工具。
*   可以将工具添加到收藏夹列表——默认情况下已有一个包含常用工具的列表。
*   最近运行过的工具将显示在收藏夹下方。
*   可以浏览到"工具箱"来定位特定工具。
*   通过 Portal for ArcGIS 提供的工具单独列出。

地理处理工具按工具箱进行组织——例如，分析工具、制图工具和地理编码工具等。

![地理处理窗格中的工具箱。](img/ch03_fig003.png)

每个工具箱通常包含一个或多个工具集，每个工具集包含一个或多个工具。

![工具箱示例："分析工具"，包含工具集和工具。](img/ch03_fig004.png)

考虑到可用工具的数量，如果你不知道在哪里查找，浏览可能会很繁琐。

你可以通过多种方式找到所需的工具。首先，一些最常用的工具可以直接从 ArcGIS Pro 的"分析"选项卡访问。但是，"分析库"下列出的工具只有少数几个。

![分析库中的工具。](img/ch03_fig005.png)

尽管这里的工具数量有限，但你可以自定义"分析库"以显示经常使用的工具。

其次，你可以搜索工具。"地理处理"窗格顶部包含一个搜索栏。在此处输入搜索词以查看可用工具。搜索会返回名称完全匹配的工具，以及描述中出现该词或提供类似功能的其他工具。

![搜索词"buffer"的工具搜索结果。](img/ch03_fig006.jpg)

搜索词"buffer"会返回 Buffer、Buffer 3D、Graphic Buffer 等工具，以及 Select Layer By Location 等包含距离选项的工具。除了实际工具名称外，你还可以输入描述分析性质的概念性术语。例如，"proximity"（邻近性）、"overlay"（叠加）、"summary"（汇总）或"regression"（回归）等术语会推荐这些一般类型分析中可能有用的工具。

滚动浏览搜索结果，然后双击感兴趣的工具以打开工具对话框。

## 3.4 工具的类型和类别

ArcGIS Pro 包含几种不同类型的工具，每种工具用不同的符号表示。

内置工具：这些工具使用 ArcObjects 和 C++ 等编译编程语言构建。Esri 在编写软件时创建这些工具，ArcGIS Pro 中的大多数工具都是内置工具。

![内置工具的锤子符号。](img/ch03_fig007.jpg)


 
 **脚本工具**：这些工具由 Python 脚本组成，可通过工具对话框访问。当执行工具时，会运行脚本来执行地理处理操作。

![脚本工具的脚本符号。](img/ch03_fig008.jpg)

**模型工具**：这些工具是使用模型构建器创建的。

![模型工具的模型符号。](img/ch03_fig009.jpg)

尽管这些类型的工具是使用不同方法创建的，但所有工具的工具对话框看起来都相同，这是 ArcGIS Pro 中地理处理框架的优势之一。

工具还分为两类：

*   **系统工具**：这些工具由 Esri 创建，作为常规 ArcGIS Pro 软件的一部分进行安装。具体可用的系统工具取决于产品许可级别和扩展模块数量。大多数系统工具是内置工具，但 Esri 也编写了一些脚本工具。

*   **自定义工具**：这些工具通常由脚本工具和模型工具组成。自定义工具可以由用户创建，也可以从第三方获取并添加到 ArcGIS Pro 中。

在使用地理处理工具时，你可能不会注意到哪些工具是系统工具，哪些是自定义工具，因为它们的设计工作方式相同。一旦创建了自定义工具，就可以像任何系统工具一样将其添加到地理处理工作流中。

## 3.5 使用工具对话框运行工具

当你找到某个工具时，可以通过单击它来打开，这将弹出工具对话框。每个工具都有必须在运行前指定的参数。**工具参数**是文本字符串、数字或其他输入。**工具对话框**提供了一个易于使用的界面来指定这些参数。工具对话框允许浏览和选择数据集、从列表中选择选项以及输入值。

大多数工具需要一个或多个输入数据集。其他常见参数是称为**关键字**的预设文本字符串。尽管每个工具都有一个或多个参数，但并非所有参数都是必需的。可选参数具有由工具设置的默认值。你可以通过不更改参数或不指定值来接受默认值。关键字的默认值通常在首次打开工具对话框时显示。图中显示了 Clip 工具对话框的示例。

![Clip 工具对话框。](img/ch03_fig010.jpg)

你可以通过几种方式获取工具帮助。将鼠标悬停在右上角的蓝色问号上时，会弹出一个窗口，显示工具的简要摘要。如果你不熟悉该工具，此描述有助于确保你选择了正确的工具。

![显示 Clip 工具摘要的弹出窗口。](img/ch03_fig011.jpg)

单击蓝色问号符号将使用默认浏览器打开该工具的在线帮助页面。该帮助提供了对工具更完整的描述，包括工具参数的详细说明。

![Clip 工具的在线帮助页面。](img/ch03_fig012.jpg)

在后续章节中，你将更详细地查看帮助页面，以了解如何在 Python 脚本中使用工具的示例。

在工具对话框中，你还可以将鼠标悬停在参数名称左侧出现的蓝色信息符号上，以获取每个参数的帮助。

![使用信息符号从工具对话框中获取工具参数帮助。](img/ch03_fig013.jpg)

工具对话框包含必须为工具运行而指定的参数。请注意，Clip 工具共有三个参数。标有小红色星号的参数是必需的，需要输入值。某些工具还有可选参数，这通过没有星号符号来表示。你不需要为可选参数指定值即可运行工具。将使用默认值。

工具对话框有几种确保输入正确的机制。例如，你可以单击下拉箭头从当前地图中的要素图层列表中进行选择，而不是键入路径和文件名。仅当地图中有可接受的要素图层可供选择时，下拉箭头才会出现。

![工具对话框中可供选择的要素图层下拉列表。](img/ch03_fig014.jpg)

你还可以使用"浏览"按钮浏览磁盘上的数据。这些选项不仅可以防止拼写错误，还可以检查有效的数据输入。例如，Union 工具的输入要素必须由面要素类组成，因此选择和浏览选项仅显示面要素类。

你还可以通过从"内容"窗格或"目录"窗格中拖动要素图层来指定参数。

考虑一个已完成参数的示例对话框。输入要素是一个名为 `roads` 的要素类，它将被一个名为 `floodzones` 的要素类裁剪。输出要素类是一个名为 `roads_clip` 的要素类。

![Clip 工具的已完成参数。](img/ch03_fig015.jpg)

当你单击"运行"时，Clip 工具开始运行。底部会出现一个进度条，显示工具正在执行。完成后，会出现一个确认消息，带有对勾标记和两个链接："查看详细信息"和"打开历史记录"。

![工具成功完成后的工具对话框。](img/ch03_fig016.jpg)

"查看详细信息"链接会弹出工具执行的摘要，包括参数和地理处理消息。此摘要对于警告或错误特别有帮助。

![Clip 工具执行摘要。](img/ch03_fig017.jpg)

"历史记录"窗格显示当前会话中运行的所有地理处理工具的完整列表。

![历史记录窗格。](img/ch03_fig018.jpg)

将鼠标悬停在历史记录中的某个条目上，或单击该条目，会弹出与"查看详细信息"链接相同的单个工具信息。双击某个条目会打开工具对话框，其中参数已预先填充。查看地理处理历史记录在几个方面都很有价值。首先，你可以查看用于运行工具的参数。在运行了许多工具之后，很容易忘记你使用的所有参数。其次，你可以直接从历史记录中再次运行相同的工具。工具对话框将填充与以前相同的参数，你可以使用这些相同的参数或修改它们。最后，你可以查看任何警告或错误消息。地理处理历史记录作为项目的一部分保存，因此你可以在将来返回查看。

当工具运行完成后，生成的要素类默认会作为要素图层添加到当前地图的内容中。但是，并非所有工具创建的输出都可以添加到地图中。例如，"获取计数"工具只有一个输入参数，即要素类或表。

![获取计数工具对话框。](img/ch03_fig019.jpg)

单个参数是输入行，以 `roads` 作为要素类。

输出是输入要素类或表中的行数。

![获取计数工具执行摘要，道路行数为 6,644。](img/ch03_fig020.jpg)

在这种情况下，查看工具运行结果的唯一方法是检查工具执行的摘要。

请再次花点时间查看工具对话框中的工具参数。当指定了不正确的参数时，会出现错误符号。


 
 ![“裁剪要素”参数错误的错误符号。](img/ch03_fig021.jpg)

将鼠标悬停在符号上会显示简要说明，而单击该符号则会弹出更详细的错误信息。在本例中，裁剪要素不存在。

![参数错误的错误信息。](img/ch03_fig022.jpg)

有时会出现警告符号，表示运行该工具可能会导致不期望的结果。

![参数导致不期望输出的警告符号。](img/ch03_fig023.jpg)

警告信息不会阻止工具运行，但您可能希望在运行工具前查看警告。在本例中，输出数据集已存在，如果执行该工具，它将被覆盖。

![要素类已存在参数的警告信息。](img/ch03_fig024.jpg)

这条信息很常见。一旦工具执行完毕，工具对话框保持打开状态，工具参数继续填充相同的值。由于工具已创建输出要素，该要素类已经存在。

## 3.6 指定环境设置

地理处理操作受环境设置的影响。这些设置作为附加参数，影响工具的运行方式。您可以从“分析”选项卡查看环境。通过“环境”对话框，您可以查看和设置所有地理处理操作的环境。

![“环境”对话框。](img/ch03_fig025.jpg)

有许多设置可用，但最重要的一个是当前工作空间。大多数地理处理工具使用数据集作为输入，然后输出新的数据集。工作空间包含这些数据集所在位置的路径。数据集的完整路径和文件名可能相当长——例如，`C:\Data\project_A12\water\final.gdb\roads`。设置工作空间后，您只需在工具对话框中指定基本名称。在前面的示例中，您将工作空间设置为 `C:\Data\project_A12\water\final.gdb`，然后在指定工具参数时只需输入基本名称 `roads`。这种快捷方式避免了每次都要输入这些冗长路径（并可能引入拼写错误）。设置当前工作空间后，它将成为您在磁盘上浏览文件时的默认位置。

当前工作空间的示例如下图所示。

![当前工作空间示例，C:\Demo\Project.gdb。](img/ch03_fig026.jpg)

设置工作空间后，您只需输入要素类的基本名称即可指定该工作空间内的要素类。一旦输入基本名称并再次将鼠标悬停在参数内，完整路径就会显示出来。

![对工具参数使用基本名称 roads 和 zones。](img/ch03_fig027.jpg)

当前工作空间适用于输入和输出数据集。有效的工作空间包括文件夹（用于独立数据集，如 shapefile）、地理数据库和地理数据库要素数据集。默认工作空间是项目的默认地理数据库。

有两种类型的工作空间：（1）当前工作空间，默认指定输入的来源和输出的放置位置；（2）临时工作空间，主要由模型和脚本工具用于写入中间数据。

还有针对特定数据类型（如地理数据库、栅格或 TIN [不规则三角网]）和特定功能类型（如地统计分析）的设置。通常，您只需为工作流设置其中少数几个环境，因为许多环境不适用于您正在使用的数据和工具。

环境始终处于工作状态。换句话说，即使您没有指定它们，它们也有默认值，在工具运行时使用。例如，默认输出坐标系与输入相同。因此，当您运行工具时，坐标系不会改变，除非您在“环境”对话框中另行指定。

环境可以在多个级别指定，并且有一个特定的层次结构来控制这一过程：

* 第一级别是应用程序。在“分析”选项卡上，单击“环境”以打开“环境”对话框。在此处创建的任何设置都会传递给由应用程序调用的地理处理工具。

* 第二级别是单个工具。每个工具对话框都有一个“环境”选项卡。单击此选项卡时，仅显示与该工具相关的环境。在此处创建的任何设置仅应用于工具的当前运行，这些设置会临时覆盖从“环境”对话框传递的应用程序设置。这些设置不会保存到工具中，而仅适用于工具的单一执行。

![“裁剪”工具的环境设置。](img/ch03_fig028.jpg)

* 第三级别是模型。环境可以作为模型属性的一部分创建。在模型中创建的任何设置都会覆盖应用程序设置传递的设置。模型环境作为模型的一部分保存。

* 第四级别也是最终级别是脚本。环境设置可以编码到 Python 脚本中，这些设置会覆盖应用程序或工具对话框传递的设置。这些设置作为脚本文件中 Python 代码的一部分保存。

通常，环境在此层次系统中向下传递，但您可以在每个级别覆盖这些设置。在实践中，您通常在应用程序级别设置一些环境设置，只有在有特定原因时才使用较低级别。例如，当您只需要一个工具的输出坐标系与其余分析不同时，可以在该工具的级别设置环境。

Python 脚本工具和 Python 工具箱在 ArcGIS Pro 应用程序内运行，因此，来自应用程序的环境设置会传递给这些工具。然而，独立于 ArcGIS Pro 运行的独立 Python 脚本无法识别应用程序的环境设置。因此，独立脚本可能需要代码来专门处理相关的环境设置。

## 3.7 使用批处理和动态命名

大多数工具使用有限数量的输入数据集。例如，“裁剪”工具仅使用单个输入要素类，并使用单个裁剪要素类进行裁剪。如果您想使用类似的设置在多个输入数据集上运行相同的工具呢？这就是批处理的用武之地。在 ArcGIS Pro 地理处理的上下文中，批处理意味着使用不同的参数多次运行单个工具，而无需进一步干预。

大多数地理处理工具都可以批处理模式运行。批处理的逻辑是，使用仅略有修改的参数多次运行相同的工具。每次运行称为一次迭代。在需要处理的多个输入要素类的情况下，批处理工具会遍历所有输入要素类，并对每个要素类执行相同的任务。

要打开地理处理工具的批处理版本，请在“地理处理”窗格的工具列表中，右键单击某个工具，然后单击“批处理”。

![地理处理工具的“批处理”选项。](img/ch03_fig029.jpg)

工具名称被替换为批处理版本——例如，“裁剪”工具的“批处理裁剪”。

![“批处理裁剪”工具对话框。](img/ch03_fig030.jpg)


 
对于具有多个输入参数的工具，您必须选择使用哪个参数作为批处理参数。您只能选择其中一个。例如，对于`Clip`工具，您可以使用多个输入要素类与同一个裁剪要素类进行裁剪，或者使用一个输入要素类与多个裁剪要素类进行裁剪，但不能同时使用两种方式。

您可以创建临时批处理工具，也可以将批处理工具保存到工具箱中。如果您预计会进行多次相同类型的批处理，后者将是一个不错的选择。

在对话框的下一个面板中，您输入工具参数。批处理工具对话框看起来与同一工具的常规版本非常相似，但所选的批处理参数现在具有多个条目。下图显示了一个已完成的批处理工具对话框示例。

![已完成的批处理工具对话框，包含三个输入要素：parks、rivers 和 soils。](img/ch03_fig031.jpg)

批处理输入是逐个输入的。每次输入一个值时，都会创建一个新的空行来输入下一个值。对于其他参数，您只需提供一个值，这与常规工具相同。在这种情况下，输出需要一些特殊考虑。`Batch Clip`工具为每个输入要素类创建一个输出要素类。为了避免为每个输出输入唯一名称，使用了一种称为动态命名的特殊命名技术。这种技术在输出要素类的名称中使用变量`%Name%`。这种技术意味着名称的第一部分从输入要素类获取，后面跟着名称的其余部分——在本例中为`_clip`。在该示例中，输入要素类名为`parks`、`rivers`和`soils`，相应的输出要素类名为`parks_clip`、`rivers_clip`和`soils_clip`。如果未使用`%Name%`变量，该工具将在每次迭代时创建相同的输出要素类，实际上会覆盖之前的结果。

使用`%Name%`的动态命名依赖于一种称为内联变量替换的技术。实际上，变量的值被另一个值替换。这种技术在`ModelBuilder`中使用，并在此应用于批处理工具。

动态命名不仅适用于要素类或栅格数据集的名称。您还可以指定输出的其他元素，包括工作空间、目录路径和文件扩展名。`%Workspace Name%`变量允许您指定工作空间或文件夹名称。这意味着，例如，每个输出可以保存到其自己的文件夹中。`%Path%`变量允许您指定目录位置——即数据集中除名称之外的任何路径部分。`%Extension%`变量使得可以指定不同的文件扩展名。

并非所有批处理工具都需要动态命名。例如，考虑`Add Field`工具。在批处理模式下运行此工具允许您向多个输入要素类添加相同的新字段。由于该工具会更新每个输入要素类，因此没有需要命名的输出文件。

![批处理添加字段工具对话框。](img/ch03_fig032.jpg)

在批处理模式下运行工具对于设置许多地理处理任务非常有用。尽管填写批处理工具需要一些工作，但一旦填写了批处理参数值，该工具就会在批处理模式下多次运行，无需额外的用户输入。然而，在批处理模式下运行工具并不会减少工具运行所需的时间。例如，使用 20 个输入要素类在批处理模式下运行`Clip`工具所需的时间，与使用相同参数单独运行`Clip`工具 20 次所需的时间相同。节省的是更快速设置的时间，而不是更快的工具执行时间。

批处理模式并非适用于所有地理处理工具。最值得注意的是，某些工具已经可以与多个输入数据集一起工作——例如`Intersect`和`Union`。对于这些工具，批处理选项是禁用的。

某些工具允许您处理多个输入，但它们仍然可以在批处理模式下运行。考虑栅格域中的`Cell Statistics`工具。该工具允许您输入多个栅格，并按单元格计算特定的叠加统计量。

![单元统计工具对话框。](img/ch03_fig034.jpg)

在批处理模式下，输入栅格不能用作批处理参数，但可以使用叠加统计量作为批处理参数。批处理模式允许您为多个输入栅格确定多个统计量。

![批处理单元统计工具对话框。](img/ch03_fig035.jpg)

此处使用动态命名来捕获叠加统计量的名称。在该示例中，工具执行后，输出栅格名为`statistics_MEAN`、`statistics_MAXIMUM`和`statistics_MINIMUM`。

回想一下，在设置工具以批处理模式运行时，您可以选择创建临时批处理工具或将批处理工具保存到工具箱中。保存批处理工具使其可以重复使用。这也使得可以更深入地了解批处理工具的工作原理。考虑前面使用`Batch Clip`工具处理三个输入要素类的示例。该批处理工具被保存到自定义工具箱文件中。

![批处理裁剪工具对话框。](img/ch03_fig036.jpg)

工具执行后，该工具将作为模型工具添加到工具箱中。事实上，所有批处理工具都是作为模型创建的，无论它们是作为临时工具创建的还是保存到工具箱中的。后一种选项使得在工具执行后更容易找到模型工具，并且可以在其他项目中使用。

![作为模型保存到自定义工具箱的批处理工具。](img/ch03_fig037.jpg)

双击模型工具会弹出带有选定批处理参数的`Batch Clip`工具，但参数值不会被保留。

![批处理裁剪模型工具对话框。](img/ch03_fig038.jpg)

批处理地理处理使某些任务的自动化变得更加容易，但也存在局限性。首先，只有一个工具参数可以用作批处理参数。其次，批处理参数的值必须逐个输入。因此，批处理对于处理相对较少数量的数据集很有用，但对于大量数据集来说不是一个现实的选择。另一方面，Python 脚本没有这样的限制。

除了在批处理模式下运行常规地理处理工具外，还有一些特定的批处理系统工具可用。例如，数据管理工具箱包含`Project`工具，该工具使用与输入要素类不同的坐标系创建新的要素类。`Project`工具仅使用单个输入要素类。另一方面，`Batch Project`工具是该工具的批处理版本，允许多个输入要素类。通过以批处理模式运行`Project`工具也可以实现相同的功能，但参数控件略有不同。

![批处理投影工具对话框。](img/ch03_fig039.jpg)

其他批处理系统工具包括`Batch Import Data`、`Batch Update Fields`、`Batch Build Pyramids`和`Batch Calculate Statistics`。这些批处理系统工具大多数都编写为脚本工具。

## 3.8 使用模型和 ModelBuilder


 
单个工具的执行是完成某些 GIS 任务的实用方式。然而，在典型的 GIS 工作流中，通常需要运行一系列工具才能获得所需结果。你可以简单地逐个运行工具来完成整个序列，但这种方式存在局限性，尤其是当工作流冗长且重复时。ModelBuilder 是创建这种工具序列的一种方法，其中一个工具的输出成为另一个工具的输入。ModelBuilder 类似于一种可视化编程语言——它不使用基于文本的指令，而是使用可视化流程图来编排地理处理任务。在此语境下，模型是地理处理任务序列的可视化表示。在 ArcGIS Pro 中，模型就是工具，一旦创建，它们就像任何其他工具一样工作。

你可以在模型中使用任何系统工具或自定义工具，单个模型中使用的工具数量没有限制。模型还可以包含其他模型（因为模型本身就是工具），并且可以使用迭代循环和条件来控制模型的流程。

在了解如何创建和运行模型之前，首先熟悉模型的基本元素。元素是模型的构建块。元素包括工具、数据变量、值变量和连接器。

![模型的元素，包括工具、输入数据、输出数据、值和连接器（以箭头表示）。](img/ch03_fig040.jpg)

地理处理工具是模型的基本构建块。工具对地理数据执行地理处理操作。数据变量引用磁盘上的数据（或地图中的图层）。数据变量可以是输入或输出。值变量是字符串、数字、布尔值（`True` 或 `False`）、空间参考、线性单位和范围等项目。简而言之，值变量包含除磁盘数据引用之外的任何内容。变量既可用作工具的输入，也可用作工具的输出。派生数据，即一个工具的输出，成为另一个工具的输入。

数据与值通过连接器与工具相连。连接器箭头显示地理处理任务的方向。连接器有四种类型：(1) 数据连接器，将数据和值变量连接到工具；(2) 环境连接器，将包含环境设置的变量连接到工具；(3) 前置条件连接器，将变量连接到工具；以及 (4) 反馈连接器，将工具的输出反馈回同一工具或先前工具作为输入。

![模型中使用的四种连接器类型。](img/ch03_fig041.jpg)

连接器创建模型过程。一个模型过程至少包含一个工具以及连接到该工具的变量。连接器箭头指定处理顺序。典型的模型包含多个相连的过程。复杂的模型可以包含数百个过程。

在 ModelBuilder 中创建模型和运行工具包含以下几个步骤：

1. 创建模型。
2. 向模型中添加数据和工具。
3. 创建连接器并填写工具参数。
4. 保存模型。
5. 运行模型。
6. 检查模型结果。

以下将详细解释每个步骤，并附以示例。

## 1. 创建模型

创建模型主要有两种方式：(1) 在 ArcGIS Pro 的**分析**选项卡上，单击 ModelBuilder 按钮；或 (2) 在**目录**窗格中的工具箱上右键单击，然后单击**新建** > **模型**，这将在 ModelBuilder 中打开一个新的空白模型。

![ModelBuilder 中的新空白模型。](img/ch03_fig042.jpg)

## 2. 向模型中添加数据和工具

可以通过从**内容**窗格中拖动图层，或从**目录**窗格中拖动磁盘上的数据集到模型窗口来添加数据。可以通过在 ModelBuilder 选项卡上使用**工具**下拉箭头并按名称搜索工具来添加工具。也可以通过从**地理处理**窗格中拖动工具来添加工具。在下图所示的模型中，名为 `roads` 的要素类已作为数据元素添加，`Buffer` 工具已作为工具添加。由于 `Buffer` 工具的输出是一个新的要素类，因此它会自动作为派生数据元素添加。

![向模型中添加元素，包括数据和工具。](img/ch03_fig043.jpg)

## 3. 创建连接器并填写工具参数

当你最初将工具和数据拖动到模型中时，该过程尚无法运行，因为尚未指定必需的参数值。当过程的任何部分在模型中显示为灰色时，意味着参数仍然缺失。参数可以通过打开每个工具的工具对话框来指定，然后像对任何工具一样指定工具参数。设置参数会在数据集和工具之间创建连接箭头，即连接器。一旦为某个过程设置了所有必需参数，模型过程元素就会变为特定颜色，以表明它们已准备好运行。

![工具参数已完成的可运行模型过程。](img/ch03_fig044.jpg)

## 4. 保存模型

可以通过单击 ModelBuilder 选项卡上的**保存**来保存模型。单击**属性**可以更改模型的名称及其标签。

## 5. 运行模型

一旦指定所有参数，模型就可以运行了。可以通过单击 ModelBuilder 选项卡上的**运行**来运行整个模型。也可以通过右键单击工具并单击**运行**来单独运行单个过程。模型进度对话框会显示模型中包含的工具的运行进度。当模型运行完成后，模型元素（数据输入除外）会显示阴影，以表明工具已运行且输出数据集已创建。

![已执行工具和输出数据集带有阴影的完整模型过程。](img/ch03_fig045.jpg)

## 6. 检查模型结果

默认情况下，模型创建的输出数据集被视为中间数据，这意味着它们会保存到磁盘，但不会自动添加到地图中。要检查模型结果，可以右键单击包含输出数据集的模型元素，然后单击**添加到显示**，这将把数据集添加到当前地图中，以便你可以检查结果。

可以使用相同的步骤向模型中添加额外的工具和数据。在下图所示的示例模型中，`roads` 图层先进行缓冲区分析，然后与名为 `floodzones` 的图层进行相交。相交结果再使用 `basin` 图层进行裁剪。

![向模型中添加的额外工具。](img/ch03_fig046.jpg)

ModelBuilder 中的模型作为地理处理工具序列的可视化流程图。ModelBuilder 界面提供了一种直观的方式来创建这一序列。关键在于模型是工具箱中的一个工具，这使得模型可以保存以供将来使用和共享。到目前为止开发的模型相对简单。然而，单个模型中使用的数据集和工具数量没有限制。复杂的模型可以包含许多地理处理任务。

使用模型创建地理处理工作流的优势包括：

- ModelBuilder 提供了创建工作流的直观界面。
- 模型提供了记录工作流的有效机制。
- 模型可以组织在工具箱中并进行共享。

由于模型是工具箱中的一个工具，因此可以安排在特定时间运行。当你在工具对话框中单击**运行**时，默认情况下工具会立即运行。也可以单击**运行**按钮右侧的下拉箭头，来安排工具的执行时间。


 
 ![调度工具执行。](img/ch03_fig047.jpg)

调度功能包括以特定频率运行工具的选项——例如，每天在同一时间运行。历史窗格列出了所有计划运行的工具。这些调度选项适用于任何地理处理工具，而不仅仅是模型工具。你还可以通过编写 Python 脚本来调度模型，该脚本导入包含模型的工具箱，然后安排脚本在特定时间运行，以作为脚本的一部分来运行模型。

ModelBuilder 有很多内容需要学习，这超出了本书的范围。ArcGIS Pro 帮助页面提供了关于 ModelBuilder 的详尽文档。

可以通过单击 ModelBuilder 选项卡上的导出按钮，将模型导出为 Python 脚本。模型可以导出为 Python 文件（`.py`），也可以发送到 Python 窗口。将模型导出为 Python 代码有助于了解工具和环境在 Python 中的使用方式，但存在局限性，因为并非 ModelBuilder 中的所有功能都能完美地转换为 Python。例如，某些模型工具和行内变量替换必须用等效的 Python 功能来替代。由于这些功能上的差异，无法将 Python 代码导出为模型。

## 3.9 使用脚本

正如可以使用 ModelBuilder 创建运行一系列工具的模型一样，也可以使用脚本语言来创建和运行这一序列。脚本语言相对容易学习，ArcGIS Pro 中使用的脚本语言是 Python。

脚本与模型类似：ModelBuilder 用于创建模型，Python 用于创建脚本。ModelBuilder 是一种可视化编程语言，Python 是一种基于文本的编程语言。而且正如模型是 ArcGIS Pro 中的工具一样，脚本也可以成为工具。脚本创建后，可以作为一个独立的工具来运行，也可以在模型或另一个脚本中使用。脚本还可以作为独立脚本在 ArcGIS Pro 外部运行。在这种情况下，它们不是地理处理工具，但将脚本作为脚本工具添加到工具箱中相对容易。

如果模型和脚本如此相似，为什么要使用脚本而不是模型呢？ModelBuilder 是一种直观的工具创建方式，对于 ArcGIS Pro 初学者来说相对容易学习。它不需要编程经验，也几乎没有语法需要学习。许多地理处理工作流都可以使用在 ModelBuilder 中创建的模型来完成。这些模型可以共享和修改。然而，ModelBuilder 存在一定的局限性，一些更复杂的地理处理操作无法仅通过模型来完成。脚本可以完成而模型无法完成的一些具体事项包括：

* 某些底层任务只能在脚本中完成。例如，游标可以让你遍历表中的记录，读取现有行并插入新行。

* 脚本允许更高级的编程逻辑，例如高级错误处理和使用更高级的数据结构。许多脚本语言，包括 Python，都通过额外的包进行了扩展，提供了更高级的功能。

* 脚本可用于包装其他软件——即，将应用程序粘合在一起。这种能力促进了各种软件应用程序的集成。例如，Python 可用于访问 Microsoft Excel 或统计软件环境 R 中的功能。

* 脚本可以作为独立脚本在 ArcGIS Pro 外部的磁盘上运行。在大多数情况下，你的计算机上仍然必须安装 ArcGIS Pro，但脚本运行时不需要打开 Arc
GIS Pro。

可以使用 Python 编辑器创建和运行 Python 脚本。你也可以在 ArcGIS Pro 的 Python 窗口中运行 Python 代码。Python 窗口类似于交互式解释器，代码会立即执行。

要在 Python 中运行工具，请键入工具名称后跟其参数。例如，图中所示的 Python 代码运行了裁剪工具。

![在 Python 窗口中执行裁剪工具的 Python 代码。](img/ch03_fig048.jpg)

<details id="9"><summary>描述</summary>

Python 代码：`arcpy.Clip_analysis('rivers', 'basin', 'rivers_clip')`</details>

结果会打印到 Python 窗口，生成的要素类会添加到当前地图中。

![在 Python 窗口中运行裁剪工具代码的结果。](img/ch03_fig049.jpg)

请注意，Python 代码使用了 `arcpy`。这是 ArcPy 包，第 5 章将详细介绍。现在不要太担心代码的确切语法。基本概念是，你可以通过键入工具名称后跟其参数来运行工具。

可以在 Python 窗口中输入 Python 代码并立即运行。你也可以使用文本编辑器或 Python 编辑器在磁盘上创建和运行 Python 文件。Python 文件的扩展名为 `.py`，称为<dfn id="PythonScr-3.xhtml_script" class="calibre20">脚本</dfn>。脚本是可以从操作系统、Python 编辑器或使用运行脚本的脚本工具来运行的程序。以下是每种方式的示例。

图中显示了 IDLE 中包含的脚本 `clip_example.py` 的代码。这段代码是裁剪工具帮助页面上提供的脚本的修改版本。同样，现在不要太担心确切的语法。

![在 IDLE 中运行裁剪工具的 Python 脚本。](img/ch03_fig050.jpg)

你可以浏览到此脚本的位置，然后双击文件来运行它。你不需要打开 ArcGIS Pro 或在 Python 编辑器中打开脚本即可运行。你可以通过检查 ArcGIS Pro 中的数据来确认脚本执行的结果。直接运行脚本有几个好处——最值得注意的是，你可以设置脚本在特定时间运行，无需用户干预。

运行脚本的另一种方式是使用 Python 编辑器，例如 IDLE 或 PyCharm。你可以在编辑器中打开脚本，验证其内容，然后运行脚本。与直接从操作系统运行脚本一样，你不需要打开 ArcGIS Pro 应用程序即可运行脚本，尽管你的计算机上需要安装并许可 ArcGIS Pro 才能使用任何地理处理工具。使用 Python 编辑器运行脚本的好处之一是，消息会打印到交互式窗口，包括任何错误消息。

运行脚本的第三种方式是创建运行脚本的脚本工具。例如，你可以创建自己的工具箱，创建脚本工具（例如，`My Clip Tool`），然后将 `clip_example.py` 脚本添加到此工具中。

![带有脚本工具的自定义工具箱。](img/ch03_fig051.jpg)

<details id="10"><summary>描述</summary>

MyAnalysis.tbx 带有脚本工具 My Clip Tool。</details>

然后，你可以在 ArcGIS Pro 中像运行任何其他地理处理工具一样运行该脚本。在 ArcGIS Pro 中作为脚本工具运行脚本的好处是，你可以将脚本工具与其他工具和模型集成。该工具有自己的对话框，可以 lec 可以添加到 ModelBuilder 的模型中，或被另一个脚本调用。以这种方式运行脚本也不需要任何 Python 知识，因为该工具的外观和感觉与常规地理处理工具相似。这种相似性使脚本工具适合共享。

到目前为止，这里使用的脚本是基本的，实际上与常规裁剪工具相比并没有做更多的事情。然而，创建功能超过现有工具的脚本相对容易——后面的章节将介绍这些脚本。

## 3.10 将脚本作为工具运行


 
 如前所述，脚本可以通过多种方式运行。将脚本作为工具运行是将 Python 脚本集成到 ArcGIS Pro 工作流中的一种好方法。事实上，Esri 编写的许多标准工具都是用 Python 编写的。例如，考虑分析工具箱中的提取工具集。请注意，按属性分割工具是一个脚本工具，如图所示。

![按属性分割工具位于分析工具 > 提取下，旁边有一个滚动图标。](img/ch03_fig052.jpg)

当你打开工具对话框时，它看起来像一个带有多个必需参数的常规工具。因此，从普通 ArcGIS Pro 用户的角度来看，所有地理处理工具看起来都是一样的，包括脚本工具。

![按属性分割工具对话框。](img/ch03_fig053.jpg)

对于 ArcGIS Pro 中的大多数系统工具，无法查看底层代码。但是，对于脚本工具，你可以通过打开脚本来深入了解。要查看脚本的内容，请右键单击脚本工具，然后单击编辑。编辑显示该工具调用一个名为 `splitbyattribute.py` 的脚本。这些脚本通常位于 `C:\Program Files\ArcGIS\Pro\Resources\ArcToolBox\Scripts`。ArcGIS Pro 附带的数十个系统工具是脚本工具，其内容可以通过这种方式查看。

附加到按属性分割工具的 `splitbyattribute.py` 脚本如图所示。

![在 IDLE 中显示的脚本文件 splitbyattribute.py。](img/ch03_fig054.jpg)

阅读这段代码可以为你编写自己的代码提供一些思路。该脚本太长，无法在此详细讨论。但是，基本思想是你可以创建一个脚本并将其作为工具添加到工具箱中，使其成为另一个用户无需直接使用 Python 代码即可使用的脚本工具。

请记住...(此处省略后续内容以符合要求，实际应完整翻译)

请记住，并非所有系统工具都会更新以反映 Python 脚本编写的最新可能性。例如，批量投影脚本仍然使用 `arcgisscripting` 模块，即 ArcPy 包的前身。Esri 不一定更新所有代码，因为该工具使用旧代码可以正常工作。但是，与早期版本相比有重大改动的工具可能会被重写。

作为系统工具一部分的脚本工具是只读的，无法编辑。但是，你可以复制部分代码，或者将脚本文件本身复制到其他位置并对脚本进行编辑。

## 3.11 安排 Python 脚本在指定时间运行

独立脚本可以设置为在指定时间运行。调度对于执行常规数据维护任务等事情很有用。调度步骤如下：

1. 在搜索栏中，输入任务计划程序。单击搜索结果中的任务计划程序条目。
2. 双击添加计划任务（或创建基本任务）。
3. 完成向导中的选项。

配置你希望脚本运行的时间。当要求单击你希望 Windows 运行的程序时，单击浏览按钮选择 Python 脚本。

许多 Python 脚本需要参数才能运行。这些可以设置为计划任务的一部分。在向导的最后一个对话框中，勾选"单击完成时打开此任务的属性对话框"复选框。

在打开的对话框中，要运行的脚本显示在操作选项卡下。对于要带参数运行的脚本，设置可能需要更改为包含 Python 可执行文件、脚本和要传递给脚本的参数的字符串。传递参数类似于从脚本工具向脚本传递参数的方式。如果运行脚本所需的所有信息都硬编码在脚本本身中，则不需要参数。

安排 Python 脚本在指定时间运行看起来相对简单，但存在潜在的障碍。首先，计算机必须打开才能执行计划任务。其次，计划任务通常需要管理访问权限，并且在设置任务时必须提供登录信息。最后，许多基于 Windows 的 PC 配置为在一定时间不活动后锁定或注销当前用户，这可能会干扰计划任务的运行。在你依赖以这种方式运行脚本之前，值得测试你的计算机配置以确保计划任务正常运行。

## 要点回顾

- ArcGIS Pro 中的地理处理框架提供了一个强大而灵活的系统，用于组织和运行工具。
- ArcGIS Pro 有许多工具，作为地理处理框架的一部分组织在工具箱和工具集中。不同类型的工具包括内置工具、脚本工具和模型工具。
- 通过指定工具参数来运行工具，包括输入和输出数据集以及其他控制工具执行方式的参数。
- 环境也控制工具的执行方式，可以在不同级别设置。最重要的环境设置是当前工作空间。
- 你可以使用模型和脚本创建自己的工具。创建自己的工具后，它们的工作方式与常规工具完全相同。
- ModelBuilder 提供了一种可视化编程语言，用于创建地理处理任务序列。模型就像流程图。
- Python 提供了一种基于文本的编程语言，用于创建地理处理和其他任务序列。Python 代码可以直接在 ArcGIS Pro 内的 Python 窗口中运行。Python 脚本（`.py` 文件）通常由更复杂的代码组成，可以通过多种方式执行：直接从操作系统内部、使用 IDLE 等 Python 编辑器，或从 ArcGIS Pro 中的脚本工具。
- 模型和脚本工具都在 ArcGIS Pro 地理处理框架中像工具一样工作。模型可以转换为脚本，但脚本不能转换为模型，因为它们的功能不同。

## 关键术语

- 批处理模式
- 批处理
- 内置工具
- 连接符
- 当前工作空间
- 自定义工具
- 动态命名
- 元素（模型的）
- 环境设置
- 地理处理
- 地理处理框架
- 地理处理工具
- 内联变量替换
- 迭代
- 关键字（工具参数的）
- 模型
- ModelBuilder
- 模型过程
- 模型工具
- 临时工作空间
- 脚本
- 脚本工具
- 系统工具


 
 *   <dfn class="calibre20">工具箱</dfn>
*   <dfn class="calibre20">工具对话框</dfn>
*   <dfn class="calibre20">工具参数</dfn>
*   <dfn class="calibre20">工具集</dfn>
*   <dfn class="calibre20">变量</dfn>
*   <dfn class="calibre20">工作空间</dfn>

## 复习问题

*   描述 ArcGIS Pro 中地理处理框架的一些通用要素。
*   ArcGIS Pro 中的三种工具类型是什么？
*   解释系统工具与自定义工具之间的区别。
*   提供常用环境的示例，并说明它们如何影响地理处理工具的运行。
*   ArcGIS Pro 中批处理的优势和局限性是什么？
*   解释批处理中动态命名的用途。
*   ArcGIS Pro 中模型工具与脚本工具有哪些相似点和不同点？
*   为什么你会考虑开发脚本来实现特定工作流的自动化，而不是使用模型？
*   在 ArcGIS Pro 中实现工作流自动化的背景下，运行 Python 代码的典型方式有哪些？

# 第 4 章

## 4.1 引言

本章涵盖 Python 语言的基础知识，包括数据类型和数据结构、变量、关键字、语句和表达式、方法、函数以及模块的使用。这些要素构成了 Python 代码编写的基本语法。本章第二部分涉及工作流控制，包括条件语句、分支和循环的使用。这些结构是 ArcGIS Pro 地理处理脚本的重要组成部分，也是批处理操作的基础。本章第三部分专门介绍编写脚本的最佳实践，包括命名约定、代码组织和注释提供。

## 4.2 查找 Python 文档和资源

在深入了解 Python 语法之前，回顾一下在哪里查找 Python 文档是很有用的。如果你是通过典型的 ArcGIS Pro 安装来安装 Python 的，可以从 `IDLE` 中找到指向 Python 手册的链接。启动 `IDLE`，从顶部菜单中点击 `Help` > `Python Docs`。Python 手册包含了你计算机上安装的 Python 版本的完整文档。

同样的 Python 文档也可以在线获取，网址为 [`docs.python.org`](http://docs.python.org)。你可以找到适用于各种 Python 版本的多个版本的文档，包括 `2.7`、`3.6`、`3.7`、`3.8` 等。随着更新的发布，可用的版本会随时间变化。你还可以下载 PDF、HTML 和文本格式的完整文档。

Python 文档内容广泛。例如，Python 库参考的 PDF 版本超过 2,000 页。如果你刚开始学习 Python，这可能会让人望而生畏。然而，这些文档并不是要逐页阅读的。相反，文档通常用于有选择地查找特定任务的语法。本章将向你介绍 Python 的基础知识，这将使你掌握有效使用文档所需的基本术语。

Python 官方网站 [`www.python.org`](https://www.python.org) 还包含许多学习 Python 的额外资源，包括 [`wiki.python.org/moin/BeginnersGuide`](https://wiki.python.org/moin/BeginnersGuide) 上的"Python 初学者指南"，以及 [`wiki.python.org/moin/BeginnersGuide/NonProgrammers`](https://wiki.python.org/moin/BeginnersGuide/NonProgrammers) 上的一套入门教程。你很快就会意识到，Python 拥有由庞大而活跃的用户社区创建的丰富资源。

## 4.3 使用数据类型和结构

Python 使用多种数据类型，包括字符串、数字、布尔值、列表、元组、字典等。对象的<dfn id="PythonScr-4.xhtml_data_type" class="calibre20">数据类型</dfn>决定了它可以具有什么类型的值以及可以对其执行什么操作。<dfn id="PythonScr-4.xhtml_string" class="calibre20">字符串</dfn>值由字符组成，可以包括字母、数字或其他类型的字符。有两种数值数据类型：<dfn id="PythonScr-4.xhtml_integer" class="calibre20">整数</dfn>（整数）和<dfn id="PythonScr-4.xhtml_float" class="calibre20">浮点数</dfn>（小数）。<dfn id="PythonScr-4.xhtml_Boolean" class="calibre20">布尔值</dfn>只能包含 `True` 或 `False` 值。列表、元组和字典是更复杂的数据类型，由数据元素的集合组成。

某些数据类型可以包含多个值，这些被称为<dfn id="PythonScr-4.xhtml_data_structure" class="calibre20">数据结构</dfn>。数据结构是以某种有意义的方式组织的元素集合——例如，按顺序编号的元素。Python 中最基本的数据结构是<dfn id="PythonScr-4.xhtml_sequence" class="calibre20">序列</dfn>，其中每个元素被分配一个数字，即<dfn id="PythonScr-4.xhtml_index" class="calibre20">索引</dfn>。字符串、列表和元组都是序列的示例。由于序列具有相同的内在数据结构，你可以对任何类型的序列执行某些操作；本章后面将展示使用序列的示例。

字符串、数字和元组是<dfn id="PythonScr-4.xhtml_immutable" class="calibre20">不可变的</dfn>，这意味着你不能修改它们，只能用新值替换它们。列表和字典是<dfn id="PythonScr-4.xhtml_mutable" class="calibre20">可变的</dfn>，这意味着数据元素可以被修改。以下各节将说明这些概念。

## 4.4 使用数字

数字可以是整数或浮点数。整数是整数——即没有小数部分的数字，也就是没有小数点——例如，`1` 和 `−34`。浮点数或浮点数是具有小数点的数字——例如，`1.0` 和 `−34.8307`。尽管整数和浮点数都是数值数据类型，但根据 Python 语法的不同，它们的表现也不同，因此这种区别很重要。

考虑一个简单的例子：

```
>>> 3 − 8
−5
```

结果是 `−5`。很简单。用 Python 术语来说，数字 `3` 和 `8` 被称为<dfn id="PythonScr-4.xhtml_operand" class="calibre20">操作数</dfn>，减号是<dfn id="PythonScr-4.xhtml_operator" class="calibre20">运算符</dfn>。在多种类型的运算符中，本节重点介绍算术运算符。

算术运算符的另一个基本示例：

```
>>> 5 + 12
17
```

接下来，考虑 Python 中除法的使用：

```
>>> 7 / 2
3.5
```

代码的结果是 `3.5`。即使分子和分母都是整数，结果也以浮点数形式报告，以捕获小数部分。这被称为<dfn id="PythonScr-4.xhtml_true_division" class="calibre20">真除法</dfn>或浮点除法。

另一种产生整数的除法称为<dfn id="PythonScr-4.xhtml_floor_division" class="calibre20">地板除法</dfn>，使用 `//` 符号。你只需将除法符号 (`/`) 输入两次。考虑以下示例：

```
>>> 7 // 2
3
```

结果是 `3`。除法的结果被截断（不是四舍五入）到零位小数。使用负数进行地板除法时可能会有些棘手。在这种情况下，取整运算符向"上"取整到最近的整数，但从数学角度来说，它是在向下取整，因为结果是负数。考虑以下示例：

```
>>> −7 // 2
−4
```


 
`−4`的结果乍一看可能有些反直觉，因此在使用向下取整除法时要小心。还要注意，即使结果是整数，向下取整除法也并不总是返回整数类型。当分子或分母中有一个是浮点数时，实际返回值也将是浮点数，但它仍然会舍入到最接近的整数。

```
>>> −7.0 // 2
−4.0
```

下一个计算呢？

```
>>> 17 % 4
1
```

这里的`%`运算符代表取模，即除法后的余数。因此，`17 % 4`计算的是`17`除以`4`的余数，结果为`1`。

如果计算中包含浮点数会怎样？

```
>>> 17.0 % 4
1.0
```

结果是浮点数，这与前面的除法示例一致。

接下来，考虑 Python 中的乘法：

```
>>> 3 * 8
24
```

如果使用浮点数呢？

```
>>> 3.0 * 8
24.0
```

这并不意外。

最后，对于指数运算，指数运算符使用`**`符号。你只需将乘法符号(`*`)输入两次即可。考虑以下示例：

```
>>> 8 ** 3
512
```

同样，使用浮点数会影响结果：

```
>>> 8.0 ** 3
512.0
```

整数和浮点数的基本算术运算符总结在表 4.1 中。

表 4.1. Python 中整数和浮点数的常用运算符

| 运算符 | 说明 | 整数 | 浮点数 |
| --- | --- | --- | --- |
| 示例 | 结果 | 示例 | 结果 |
| --- | --- | --- | --- |
| `−` | 减法 | `9 – 2` | `7` | `9 – 2.0` | `7.0` |
| `+` | 加法 | `9 + 2` | `11` | `9 + 2.0` | `11.0` |
| `/` | 除法 | `9 / 2` | `4.5` | `9 / 2.0` | `4.5` |
| `//` | 向下取整除法 | `9 // 2` | `4` | `9 // 2.0` | `4.0` |
| `%` | 取模 | `9 % 2` | `1` | `9 % 2.0` | `1.0` |
| `*` | 乘法 | `9 * 2` | `18` | `9 * 2.0` | `18.0` |
| `**` | 指数 | `9 ** 2` | `81` | `9 ** 2.0` | `81.0` |

以下各节将探讨其他运算符的使用。

## 4.5 使用变量与命名

Python 脚本使用变量来存储信息。变量基本上是一个代表或引用某个值的名称。你也可以将其视为存储值的容器。例如，你可能想使用变量`x`来表示数字`17`。在 Python 中可以这样做：

```
>>> x = 17
```

在这个赋值语句中，你将值`17`赋给变量`x`。一旦给变量赋值，你就可以在表达式中使用该变量。例如：

```
>>> x = 17
>>> x * 2
34
```

注意，你必须先给变量赋值，然后才能使用它。代码行`x * 2`要求前面必须有代码行`x = 17`，该行将值`17`赋给`x`。

如果在赋值之前就使用变量会怎样？你会得到一个错误。考虑以下示例，其中变量`y`在代码的前面部分没有使用：

```
>>> y * 2
```

这段代码将产生一条错误消息，其中包含以下内容：

```
NameError: name 'y' is not defined
```

务必确保在使用变量之前，变量已经被赋值。

有必要简要提一下其他编程语言。如果你熟悉 C++或 Java 等语言，你会学到必须先声明变量并定义其类型（例如字符串、数值等），然后才能给它赋值。Python 不要求你声明变量，你可以直接给它赋值。如果你没有使用过其他编程语言，Python 中变量的使用是直观的。它也很高效，并且能减少代码行数。

Python 如何知道你的变量是什么类型？类型隐含在你赋给它的值中。例如，`x = 17`意味着`x`是整数，而`x = 17.629`意味着`x`是浮点数，`x = "GIS"`意味着`x`是字符串。这种赋值方式称为动态赋值，有时也称为动态类型。

你可以通过给变量赋新值来改变其类型。例如：

```
>>> a = 0.123
>>> 2 * a
0.246
>>> a = 123
>>> 2 * a
246
```

最初，变量`a`被赋值为`0.123`，因此是浮点数。后来在代码中，同一个变量被赋值为`123`，变成了整数。这个示例说明了 Python 中动态赋值的后果。

可以在同一行中给多个变量赋值，这能使你的脚本更紧凑。例如：

```
>>> x, y, z = 1, 2, 3
```

等同于：

```
>>> x = 1
>>> y = 2
>>> z = 3
```

有时你必须在脚本中使用某个变量，但可能事先不知道它的值会是什么。Python 有两种方法可以让你在不赋值的情况下创建变量。第一种选项创建一个空字符串：

```
k = ""
```

注意，引号之间没有空格。

第二种选项创建一个无类型的变量：

```
p = None
```

从技术上讲，如果你使用`type()`函数检查数据类型，这个变量的类型是`NoneType`，但它仅仅意味着该变量没有值。

编写代码时，你可以自行决定变量名称。你有相当大的灵活性，但命名变量时需要遵守一些基本规则：

* 变量名称只能由字母、数字和下划线(`_`)组成。不允许使用空格或其他特殊字符。
* 变量名称不能以数字开头。因此，`var3`是有效的变量名称，但`3var`不是。
* Python 关键字不能用作变量名称。关键字包括`if`和`try`等语句。在本章后面，你将看到更多关键字，并学习如何查看 Python 中的所有关键字。
* Python 函数不应被用作变量名称。这包括`print()`和`type()`等函数。虽然将函数用作变量名称不会立即产生错误，但如果它在同一脚本中使用，会干扰该函数的正常使用。
* 变量名称区分大小写。因此，`var3`和`Var3`是两个不同的变量。

除了使变量在技术上正确的规则外，以下是创建良好变量名称的一些指导原则：

* 使用描述性名称。提前考虑变量的命名将帮助你编写易于理解的代码。它还可以帮助你记住变量的含义。例如，名为`count`的变量比简单称为`c`的变量更有意义。
* 遵循惯例。大多数编程语言都有某些传统，Python 有官方的 Python 代码风格指南（PEP 8）。变量名称的建议风格是使用简短的全小写名称，必要时用下划线分隔单词以提高可读性。避免使用下划线作为首字母，因为这个符号在 Python 中有特殊含义。完整的风格指南可以在 https://www.python.org/dev/peps/pep-0008 找到。
* 保持简短。虽然长变量名称在技术上是可行的，但为什么要将变量命名为`number_of_cells_in_a_raster_dataset`这样的名称呢？冗长的名称会增加拼写错误的几率，并使你的代码更难阅读。
* 避免混淆。通常，避免在变量名称中使用以下内容：小写字母`l`、大写字母`I`和大写字母`O`。前两个字母彼此相似，且与数字`1`相似，第三个看起来像数字`0`。

Python 脚本的命名遵循相同的基本规则和指导原则。

以下是一些良好变量名称的示例：

* `counter`
* `field5`
* `my_file`


 
以下是会导致错误的变量名示例：

*   `1var`（以数字开头）
*   `del`（Python 关键字）
*   `name$`（包含特殊字符）
*   `my name`（包含空格）

最后，以下是不会导致错误但不推荐的变量名示例：

*   `dataSize`（使用了大写字母）
*   `FEATURECLASS`（全部使用大写）
*   `gisprojectdatabasetablerelationship`（太长且令人困惑）
*   `o10LOil`（字符令人困惑）

这些不好的示例中的第一个，`dataSize`，采用了一种称为驼峰命名法（camel case）的风格，也写作 `camelCase`。在这种风格中，变量名由两个或多个单词组合而成，不使用空格或下划线，其中第一个单词全部小写，其余单词的首字母大写。这种风格很流行，但《Python 代码风格指南》不鼓励使用它。如果你想严格遵循官方风格，不应使用驼峰命名法。然而，驼峰命名法是其他编程语言（如 C++ 和 Java）中最典型的变量命名风格。因此，使用多种语言的程序员在 Python 中也经常使用这种风格，因为它不会导致语法问题。

遵循风格指南的更好替代方案是 `datasize`，或者使用 `data_size` 来提高可读性。后一个示例称为蛇形命名法（snake case），也称作 `snake_case`，其中单词之间用下划线分隔，不使用空格。

无论使用哪种风格，命名约定最重要的是**一致性**。因此，如果你采用了某种风格，就要在整个代码中保持一致。这不仅适用于变量，也适用于其他代码元素以及脚本名称本身。一致性使代码元素更容易识别。

## 4.6 编写语句和表达式

一旦有了可以使用的变量，你就可以开始编写 Python 语句和表达式了。

表达式是一个值或值的表示。例如，`2 * 17` 是一个表达式，表示值为 `34`。简单表达式通过使用运算符和函数由字面量值（如 `17`）构建而成。第 4.10 节将介绍函数。更复杂的表达式可以通过组合更简单的表达式来创建。表达式也可以包含变量。

另一方面，语句是告诉计算机执行某操作的指令。这可以包括通过赋值改变变量的值、将值打印到屏幕、导入模块以及许多其他操作。

表达式和语句之间的区别有点微妙，但很重要。考虑以下示例：

```
>>> 2 * 17
34
```

这里，`2 * 17` 是一个表达式。它有一个值（`34`），该值会自动打印到交互式 Python 解释器的屏幕上。现在考虑代码的可读性和可维护性。命名约定的一致性有助于其他程序员（以及未来的你自己）更快地理解代码库。

处理字符串时，你可以使用单引号（`' '`）或双引号（`" "`）。在 Python 中，这两种引号具有相同的作用，可以互换使用。引号就像书挡，告诉计算机字符串从哪里开始、在哪里结束。有两种方式表示书挡提供了灵活性。例如，如果你用一对双引号包围文本，你就可以在字符串中使用任意数量的单引号，反之亦然。例如：

```
>>> print("I said: 'Let's go!'")
```

在这个字符串周围使用单引号会造成混淆。这也会产生语法错误，因为字符串的结尾无法被正确读取。

```
>>> print('I said: "Let's go!"')
```

```
SyntaxError: invalid syntax
```

尽管两种引号可以互换使用，但它们必须成对使用。两种引号中的任意一种都可以用作开头引号，但只有相同类型的引号才能用作结尾引号。例如：

```
>>> name = "Paul'
SyntaxError: EOL while scanning string literal
```

结果是特定类型的语法错误，称为行尾错误（End Of Line error），或 `EOL`，因为找不到结尾引号。

提醒一下，Python 中的引号始终是直的，无论是单引号（`'`）还是双引号（`"`）。在 Python 编辑器中输入引号时，它们会自动格式化为正确的形式。在文字处理应用程序中输入引号时，它们通常会自动格式化为卷曲或倾斜的引号——例如，`"new text."` 这些引号在书写文本时在排版上是正确的，但将这些引号复制到 Python 中会产生错误：

```
x = "new text"
SyntaxError: invalid character in identifier
```

字符串在地处理脚本中经常使用，尤其是在定义工具参数时。例如，路径或部分路径用于定义工具的输入和输出，这些路径以字符串形式存储。因此，字符串运算符在处理不同工作空间中的数据集时非常重要。

考虑一些可以用字符串做的事情。例如，你可以通过简单地"相加"来连接字符串：

```
>>> x = "G"
>>> y = "I"
>>> z = "S"
>>> print(x + y + z)
GIS
```

在字符串上使用算术运算符可能看起来违反直觉。然而，当你考虑到字符串只是字符序列时，将现有组合成一个新的序列就很有道理了。而组合事物最简单的方式就是使用加号（`+`）运算符。

将字符串组合成新字符串时，你可能想通过使用围绕空格的双引号（`" "`）来添加间距。例如：

```
>>> x = "Geographic"
>>> y = "Information"
>>> z = "Systems"
>>> print(x + " " + y + " " + z)
Geographic Information Systems
```


 
字符串可以包含数字字符。然而，当尝试将字符串和数字组合时，数字必须首先转换为字符串。考虑以下示例：

```
>>> temp = 32
>>> print("The temperature is " + temp + " degrees")
```

结果会显示一条错误消息，因为不能将字符串和数字相加：

```
TypeError: must be str, not int
```

你可以使用`str()`函数将数字转换为字符串。正确的代码如下：

```
>>> temp = 100
>>> print("The temperature is " + str(temp) + " degrees")
The temperature is 100 degrees
```

在这个示例中，`str()`是一个函数的例子。将变量的值从一种类型转换为另一种类型称为<dfn id="PythonScr-4.xhtml_casting" class="calibre20">类型转换</dfn>（casting）。前面的示例代码是使用`+`运算符连接字符串进行格式化的另一个例子。第 4.13 节介绍了格式化字符串的其他方法。

在 Python 中，字符串默认是<dfn id="PythonScr-4.xhtml_Unicode" class="calibre20">Unicode</dfn>字符串。一般来说，你可以将字符串视为"纯文本"。文本以特定字符存储，不同的语言使用不同的字符集。这种多样性可能在不同的计算机平台之间造成问题，字符可能无法正确显示。当你尝试阅读不同语言的网页或电子邮件时，你可能已经遇到过这种情况。为了克服这些问题，Unicode 系统被设计用来表示每种语言中的每个字符。这与其他类型的字符串形成对比——例如，ASCII（美国信息交换标准代码）仅限于 256 个字符。当你想到世界上所有的语言（例如，中文、法语、德语、俄语、泰语等）时，256 个不同的字符显然是不够的。

ASCII 和 Unicode 都是<dfn id="PythonScr-4.xhtml_encoding_system" class="calibre20">编码系统</dfn>——即在计算机使用的字节中表示现实世界字符的标准方案。ASCII 仅使用单个字节，这就是总共 256 个字符的来源（即 1 字节等于 8 位，2（二进制）的 8 次方等于 256）。Unicode 最广泛使用的标准是 UTF-8（8 位 Unicode 转换格式）。该标准使用 1 到 8 个字节。它与 ASCII 向后兼容，但为世界上所有主要语言提供支持。UTF-8 可以包含大约 110 万个不同的字符代码，尽管目前只有约 10%被分配给现实世界中的字符。当今世界上大多数网页都使用 UTF-8。

因为 Python 使用 Unicode 字符串，你可以处理来自许多不同语言的字符。你可以使用`\u`转义序列在 Unicode 中写入特定字符。例如，Unicode 0394 用于希腊语大写字母 delta：

```
>>> "\u0394"
'Δ'
```

再举一个例子，Unicode 00E7 用于带软音符的拉丁语小写字母`c`：

```
>>> "\u00E7"
'ç'
```

最后，Unicode 0B89 用于泰米尔语字母 U：

```
>>> "\u0B89"
'உ'
```

你不需要记住这些代码中的任何一个。关键是，Python 支持来自世界上所有主要语言的字符。而且由于 Python 采用广泛使用的 UTF-8 标准，有许多在线工具可用于查找任何给定字符的代码。

默认情况下，Python 中的字符串是 Unicode 字符串。其他形式的编码也可以在 Python 中使用，但必须在脚本开头的注释中指定。

## 4.8 使用列表

Python 中另一个重要的数据类型是列表。<dfn id="PythonScr-4.xhtml_list" class="calibre20">列表</dfn>由一系列用括号（`[ ]`）括起来的项目组成，有时称为方括号，项目之间用逗号分隔。项目本身可以由数字、字符串或几种其他数据类型组成，包括列表。单个列表中的所有项目通常是相同的数据类型，尽管这不是必需的。列表在地理处理脚本中经常使用。例如，你可能希望创建工作空间中所有要素类的列表，并对列表中的所有要素类执行操作。

创建列表的一种方法是输入所有项目。以下示例创建了一个数字列表：

```
>>> mylist = [1, 2, 4, 8, 16, 32, 64]
```

注意项目之间用逗号分隔，后面跟着一个空格。空格不是必需的，但它使列表更易于阅读。

列表项不限于数字，也可以由字符串组成：

```
>>> mywords = ["jpg", "bmp", "tif", "img"]
```

你可以使用`print()`函数打印列表的内容，如下所示：

```
>>> print(mywords)
["jpg", "bmp", "tif", "img"]
```

注意打印时项目保持其原始顺序。列表是项目的有序序列。第 4.15 节讨论了如何操作列表，包括项目的顺序。

一般来说，列表的元素都是相同的类型，如给出的示例所示。然而，元素可以是不同的类型，如下例所示：

```
>>> newlist = [1, 2, 4, 8, "jpg", "bmp"]
```

虽然这种格式是允许的，但很少有场景会让你使用这样的列表。

## 4.9 使用 Python 对象

既然你已经看到了 Python 中的几种不同数据类型（即数字、字符串和列表），重要的是要重新审视 Python 是一种<dfn id="PythonScr-4.xhtml_object-oriented_programming" class="calibre20">面向对象</dfn>编程语言以及 Python 中的一切都是对象的概念。每个<dfn id="PythonScr-4.xhtml_object" class="calibre20">对象</dfn>都有以下内容：（1）一个值；（2）一个标识，即唯一标识符；以及（3）一个类型，即对象可以容纳的值的种类。

考虑以下示例：

```
>>> name = "Paul"
```

这条语句创建了一个对象（`name`），该对象有一个值（`Paul`）：

```
>>> name
'Paul'
```

该对象还有一个唯一标识符，它根据使用的特定计算机而有所不同。你可以使用`id()`函数获取这个唯一标识符：

```
>>> id(name)
593835200
```

唯一标识符由计算机提供，用于跟踪对象（及其值和属性），但知道实际使用的数字并不重要。

最后，对象有一个类型，可以使用`type()`函数确定：

```
>>> type(name)
<class 'str'>
```

另一个重要的概念是 Python 中的变量是动态的。考虑以下示例：

```
>>> var1 = 100
>>> type(var1)
<class 'int'>
>>> var2 = 2.0
>>> type(var2)
<class 'float'>
```

变量的对象类型由分配给它的值的性质决定。这个特性在某种程度上是 Python 独有的，因为在许多其他编程语言中，变量必须首先声明（并给定类型），然后保持不变。

对象类型转换可以使用类型转换来完成。考虑以下示例：

```
>>> var = 100
>>> type(var)
<class 'int'>
>>> 2 * var
200
```

名为`var`的变量是一个整数，你可以在计算中使用它。接下来，该变量被转换为字符串：

```
>>> newvar = str(var)
>>> type(newvar)
<class 'str'>
>>> print(newvar)
100
>>> 2 * newvar
'100100'
```

一旦变量被转换为字符串，值仍然是 100，但现在它是一个字符串，而不是整数。当你打印该值时，它看起来仍然像一个数字。一旦你对它执行操作——例如，使用算术运算符——就很清楚该值不再是数字了。在这个示例中，对字符串使用乘法运算符会导致该值被打印两次，即`'100100'`而不是`200`。

然而，尝试将诸如`"Paul"`这样的字符串转换为数字是不合逻辑的。例如：

```
>>> name = "Paul"
>>> newname = int(name)
```

结果是一条错误消息：

```
ValueError: invalid literal for int() with base 10: 'Paul'
```


 
将数字转换为字符串通常用于实现打印消息等任务。反之，将字符串转换为数字也被广泛使用。一个典型的场景是当脚本从文本文件或其他来源读取值时，这些来源包含文本和数字的组合。一旦识别出数字部分，就可以使用类型转换确保这些值被读取为数字而不是字符串。将整数转换为浮点数，反之亦然，也很常见。

## 4.10 使用函数

Python 表达式和语句使用变量、函数以及其他元素。变量在本章前面已经讨论过。函数就像一个用于执行操作的小程序。你已经见过几个函数，包括`int()`、`print()`、`str()`和`type()`。本节将更仔细地介绍函数是什么以及如何使用它们。

函数的一般语法是

```
<function>(<parameters>)
```

在此语法中，`<function>`代表函数的名称，后面跟着括号中的函数参数。函数参数也称为实参，这些术语通常可以互换使用。因此，一般语法也可以写成：

```
<function>(<arguments>)
```

大多数函数需要一个或多个参数，这些参数作为函数的输入。使用函数被称为**调用函数**。当你调用函数时，你为它提供参数，然后它返回一个值。由于它返回一个值，函数调用是一种表达式。

考虑你已经熟悉的`print()`函数。

```
>>> name = "Paul"
>>> print(name)
Paul
```

在这个例子中，`print()`函数的参数是一个变量，这个变量有一个值。`print()`函数通过将其打印到代码的下一行，将值输出到交互式解释器。

在 Python 3 中使用 print 语句会导致语法错误：

```
>>> name = "Paul"
>>> print name
SyntaxError: Missing parentheses in call to 'print'
```

Python 包含一组称为**内置函数**的核心函数，你可以在任何语句或表达式中直接使用它们。`print()`、`str()`和`type()`函数都属于这些内置函数。另一个内置函数的例子是幂函数`pow()`，如下所示：

```
>>> pow(2,3)
8
```

`pow()`函数返回 2 的 3 次方，即值 8。在这种情况下，参数是 2 和 3，函数返回的值是 8。

要查看可用的内置函数，你可以使用`dir()`函数，如下所示：

```
>>> dir(__builtins__)
```

`dir()`函数返回指定对象的所有属性和方法。在这个例子中，`builtins`是一个包含所有内置函数的模块，`dir(__builtins__)`返回这些函数的列表。如果你首先使用`import builtins`导入该模块，你也可以使用`dir(builtins)`。

你还可以查阅 Python 文档来查看可用的内置函数。对于 Python 3.9，完整的内置函数列表可以在这里查看：[`docs.python.org/3.9/library/functions.html`](https://docs.python.org/3.9/library/functions.html)。

Python 包含几十个内置函数——数量太多，无法在这里详细回顾，但其中一些将在接下来的示例中使用。一旦你确定了要使用的函数，你可能需要查看该函数的描述和语法。这个描述存储在文档字符串（docstring）中。你可以使用`__doc__`属性来查看文档字符串。例如：

```
>>> print(pow.__doc__)
```

在这个例子中，在交互式 Python 解释器中`print()`函数不是必需的，但它能提供稍好的输出格式。

打印文档字符串的一个更直观的替代方法是使用内置的`help()`函数，如下所示：

```
>>> help(pow)
```

`help()`函数打印`pow()`函数的描述：

```
Help on built-in function pow in module builtins:
pow(x, y, z=None, /)
Equivalent to x**y (with two arguments) or x**y % z (with three arguments)
Some types, such as ints, are able to use a more Visualization algorithm when invoked using the three-argument form.
```

在线 Python 文档通常提供更详细的信息，如图所示。

![在线 Python 文档中对 pow() 函数的解释。](img/ch04_fig001.jpg)

`pow()`函数有三个参数，它们用逗号分隔。其中两个参数是必需的（`x`和`y`），第三个（`z`）是可选的，这由方括号表示。描述中提到了（`**`），这是 Python 中用于幂运算的基本运算符。

表 4.2 列出了其他几个常见的内置函数。这个列表并不详尽，但包含了一些更常用的函数。

表 4.2. Python 中常见的内置函数

| 函数 | 描述 | 示例 | 返回值 |
| --- | --- | --- | --- |
| `abs(x)` | 返回数字的绝对值 | `abs(-8)` | 8 |
| `float(x)` | 将字符串或数字转换为浮点数 | `float("8.0")` | 10.0 |
| `int(x)` | 将字符串或数字转换为整数 | `int("8")` | 8 |
| `pow(x,y[,z])` | 返回 x 的 y 次方 | `pow(4, 3)` | 64 |
| `round(x[,n])` | 将给定的浮点数四舍五入到小数点后 n 位 | `round(2.3648, 2)` | 2.36 |
| `str(x)` | 返回给定对象的字符串表示 | `str(10)` | "10" |

Python 不限于内置函数，还可以使用模块访问其他函数，如 4.20 节所述。你也可以创建自己的函数。

## 4.11 使用方法

方法类似于函数。方法是与对象相关联的函数——例如，数字、字符串或列表。方法的使用方式如下：

```
<object>.<method>(<arguments>)
```

这个语法看起来像是调用函数，但现在对象被放在方法之前，用一个点号分隔它们。这种点号的使用称为**点号表示法**。点号表示法在面向对象编程中被广泛使用。它表示点号后面的内容属于点号前面的内容。在这种情况下，方法属于对象。本章后面的部分将说明点号表示法的其他用途。

这里有一个简单的例子：

```
>>> topic = "Geographic Information Systems"
>>> topic.count("i")
2
```

在这个例子中，变量`topic`被赋值为一个字符串。由于该变量被定义为字符串，Python 自动使与字符串对象相关的所有方法可用。在代码的第二行，`count()`方法被调用。在这种情况下，参数是一个子字符串（字母`i`），结果是该子字符串在字符串对象中出现次数的计数。`count()`方法是区分大小写的，就像大多数 Python 语法一样，所以大写字母`I`不会被计数。

方法不限于字符串——Python 的许多内置数据类型都有相关的方法，它们在使用 Python 脚本处理对象时被广泛使用。以下部分包含更多使用方法的示例。

## 4.12 处理字符串


 
字符串是一种有用的内置数据类型，在 Python 脚本中经常使用。许多地理处理参数都是字符串——例如，工作空间中的项目名称、地理数据库中的要素类名称以及表中的字段名称。在许多情况下，这些字符串比较复杂。例如，要素类的路径可能看起来像 `C:\EsriPress\Python\Data\zipcodes.shp`。因此，回顾一些额外的字符串方法来处理字符串是很有用的。

`lower()` 方法返回字符串值的小写版本：

```
>>> mytext = "GIS is cool"
>>> print(mytext.lower())
gis is cool
```

`upper()` 方法返回字符串值的大写版本：

```
>>> mytext = "GIS is cool"
>>> print(mytext.upper())
GIS IS COOL
```

`title()` 方法返回字符串值的标题格式版本——也就是说，每个单词都以大写字母开头：

```
>>> mytext = "GIS is cool"
>>> print(mytext.title())
Gis Is Cool
```

字符串（以及列表等其他 Python 序列）具有索引定位系统，使用方括号括起来的一系列值。字符串中的每个字符都被分配一个索引编号。Python 是一种从零开始的语言，这意味着序列中的第一个字符从索引零 `[0]` 开始。空格与其他任何字符一样被计数。考虑以下字符串：

```
>>> mystring = "Geographic Information Systems"
```

获取第一个字符的代码如下：

```
>>> mystring[0]
'G'
```

这种方法可用于获取任何字符：

```
>>> mystring[23]
'S'
```

您可以使用负索引编号从末尾开始计数。列表中的最后一项的索引是 `−1`。这使得无需知道确切数量就能获取最后一项：

```
>>> mystring[-1]
's'
```

因此，对于任何给定的字符串，您可以使用两个索引编号指向特定字符：基于正向索引的正索引和基于反向索引的负索引。

![术语 "Geography" 的正向索引和反向索引](img/ch04_fig002.jpg)

为了说明图中示例字符串的这种模式：

```
>>> text = "Geography"
>>> text[5]
'a'
>>> text[-4]
'a'
```

从字符串中获取单个字符（或者更一般地说，从序列中获取单个元素）称为索引。

字符串可以被切片成更小的字符串。切片使用两个由冒号分隔的索引。第一个索引是您想要包含的第一个字符的编号。第二个索引是您不想包含的第一个字符的编号。例如，以下代码创建一个列表，包含从索引编号 11 开始的元素，直到但不包括索引编号 22 的元素：

```
>>> mystring = "Geographic Information Systems"
>>> mystring[11:22]
'Information'
```

最初，切片可能会令人困惑，并且是常见的错误来源。理解切片的关键是认识到第二个索引是不想包含的第一个字符的编号。请仔细考虑以下示例：

```
>>> text = "Geography"
>>> text[2:5]
"ogr"
```

第一个索引编号 2 对应字母 `o`——这是要包含的第一个字符。第二个索引编号 5 对应字母 `a`——这是不想包含的第一个字符。因此，要包含的最后一个字符是索引编号 4 处的字母 `r`，而字母 `a` 不会被返回。

省略其中一个索引意味着您没有对范围设置限制。例如，以下代码返回一个字符串，包含从索引编号 11 开始的字符，直到并包括最高索引编号或最后一个字符：

```
>>> mystring = "Geographic Information Systems"
>>> mystring[11:]
'Information Systems'
```

另一方面，以下代码返回一个字符串，包含从最低索引编号（即零）开始的字符，直到并包括索引编号 9：

```
>>> mystring = "Geographic Information Systems"
>>> mystring[:10]
'Geographic'
```

这种索引定位系统也用于其他序列，包括列表；第 4.15 节将更详细地回顾索引编号的使用。

`find()` 方法识别子字符串，并在找到字符串时返回最左边的索引编号。当字符串未找到时，返回 `−1`。

```
>>> mystring = "Geographic Information Systems"
>>> mystring.find("Info")
11
```

Python 的 `find()` 方法是区分大小写的，Python 的大多数功能也是如此，如下所示：

```
>>> mystring = "Geographic Information Systems"
>>> mystring.find("info")
−1
```

返回的值 `−1` 意味着子字符串未找到。

`in` 关键字与 `find()` 方法类似，但返回布尔值 `True` 或 `False`：

```
>>> mystring = "Geographic Information Systems"
>>> "Info" in mystring
True
```

`join()` 方法用于连接列表中的元素：

```
>>> list_gis = ["Geographic", "Information", "Systems"]
>>> string_gis = " "
>>> string_gis.join(list_gis)
'Geographic Information Systems'
```

在这里，列表中的元素被连接成单个字符串。字符串对象（`string_gis`）有一个名为 `join()` 的方法。字符串对象的值，在本例中是一个空格（`" "`），而 `join()` 方法的参数是要连接成单个字符串的元素列表。

与 `join()` 方法相反的是 `split()` 方法。`split()` 方法的参数是将输入字符串分割成元素列表的分隔符。以下示例也使用了空格，但它可以是任何字符。

```
>>> pythonstring = "Geoprocessing using Python scripts"
>>> pythonlist = pythonstring.split(" ")
>>> pythonlist
['Geoprocessing', 'using', 'Python', 'scripts']
```

另一个常用于操作路径和文件名的方法是 `strip()` 方法。通用的 `strip()` 方法允许您从现有字符串的两端移除任意顺序的任意字符组合。例如：

```
>>> mytext = "Commenting scripts is good"
>>> mytext.strip("Cdo")
'mmenting scripts is g'
```

请注意，`strip()` 方法并不特定：它从字符串的开头或结尾移除参数中列出的任何字符，无论这些字符在参数中列出的顺序如何，也无论所有字符是否都包含在字符串的任一端。

`lstrip()` 和 `rstrip()` 方法通过分别将剥离限制在字符串的左侧或右侧，提供了更多的控制。例如：

```
>>> mytext = "Commenting scripts is good"
>>> mytext.rstrip("Cdo")
'Commenting scripts is g'
```

请注意，在这种情况下，开头的 `Co` 没有被移除，因为 `rstrip()` 方法只移除尾部字符。

调用不带任何参数的 strip 方法之一会移除前导或尾随空格，在编码中也称为空白字符。这种方法对于清理可能在其他程序中格式化的字符串很有用。考虑以下示例：

```
>>> white = " this is my text "
>>> white.strip()
'this is my text'
```

除了 `strip()`，您还可以使用 `strip(" ")`。

`replace()` 方法更加具体，它将所有出现的特定子字符串替换为另一个子字符串。这类似于文本编辑器中的查找和替换操作。例如：

```
>>> mygis = "Geographic Information Systems"
>>> mygis.replace("Systems", "Science")
'Geographic Information Science'
```


 
 `replace()` 方法也可用于从文件名中移除文件扩展名，方法是将子字符串替换为空字符串（`""`）。这种方法比 `strip()` 方法更具体，因为它会在子字符串出现的任何位置将其移除，然后进行替换。例如：

```
>>> myfile = "streams.shp"
>>> myfile.replace(".shp", "")
'streams'
```

`replace()` 方法比剥离方法更可靠。考虑使用 `rstrip()` 方法的相同示例代码：

```
>>> myfile = "streams.shp"
>>> myfile.rstrip(".shp")
'stream'
```

`rstrip()` 方法不仅移除了文件扩展名，还从文件名中移除了另一个字符——"streams" 末尾的字母 `s`。它会从字符串末尾移除任意字符，而不考虑参数中列出的字符顺序。这种移除显然不是期望的结果，因此不推荐用剥离方法来处理文件扩展名。

## 4.13 打印与字符串格式化

打印在脚本中被广泛用于检查变量值和确认步骤已完成。打印也是向用户请求输入以及以消息形式向用户提供结果所必需的。`print()` 函数将变量值作为消息输出到交互式解释器，这些值通常包含字符串。如前面的示例所示，这有时需要对变量进行类型转换，如下所示：

```
>>> temp = 100
>>> print("The temperature is " + str(temp) + " degrees")
The temperature is 100 degrees
```

然而，这种字符串拼接方式有时会显得繁琐。更好的替代方案是使用字符串格式化，它为字符串的使用提供了更灵活、更可靠的方法，包括用于打印目的。字符串格式化可以通过多种方式实现。

其中最常用的技术之一是使用 `format()` 方法。其最基本的用法是使用占位符或替换字段将值插入到字符串中。考虑将前面的示例改写为使用 `format()` 方法：

```
>>> temp = 100
>>> print("The temperature is {0} degrees".format(temp))
The temperature is 100 degrees
```

在此示例中，`{0}` 是一个替换字段，由花括号 `{ }` 包围的索引编号组成。任何不包含在花括号中的内容都被视为字面文本。替换字段中的值被 `format()` 方法的参数所替换——在本例中，即变量 `temp` 的值。

索引编号不是必需的，以下代码产生相同的结果：

```
>>> print("The temperature is {} degrees".format(temp))
```

这种字符串格式化方法不限于单个替换字段，如下所示：

```
>>> username = "Paul"
>>> password = "surf$&9*"
>>> print("{0}'s password is {1}".format(username, password))
Paul's password is surf$&9*
```

同样，索引编号也不是必需的，以下内容也是正确的：

```
>>> print("{}'s password is {}".format(username, password))
```

默认情况下，`format()` 方法的参数应与替换字段的顺序相同。因此索引编号是可选的。但是，索引编号使得参数可以按不同顺序使用。考虑以下示例，通过调整索引编号使参数按不同顺序使用：

```
>>> print("{1}'s password is {0}".format(password, username))
Paul's password is surf$&9*
```

`format()` 方法被广泛用于以一致的方式组织打印消息。另一种技术是使用 `%` 运算符作为占位符，有时称为"旧式"字符串格式化。使用这种方法，前面的示例如下：

```
>>> username = "Paul"
>>> password = "surf$&9*"
>>> print("%s's password is %s" %(username, password))
Paul's password is surf$&9*
```

在此示例中，`%s` 的使用表示该占位符用于字符串。其他选项包括用于整数的 `%i` 和用于十进制数的 `%d`。

尽管这两种字符串格式化方法之间的差异似乎很细微，但 `format()` 方法的使用更受青睐。例如，索引的使用使得重新排列参数的显示顺序成为可能。

除了 `format()` 方法和 `%` 运算符之外，一种更新的字符串格式化方法称为 f-字符串。f-字符串也称为格式化字符串字面量。它们是前缀带有字母 `f` 的字符串字面量，并包含花括号中的表达式。这些表达式在运行时被替换为它们的值。

考虑前面的示例，但现在使用 f-字符串，如下所示：

```
>>> temp = 100
>>> print(f"The temperature is {temp} degrees")
The temperature is 100 degrees
```

此示例展示了 f-字符串与 `str.format()` 的使用方式相似，但更简洁。

f-字符串也适用于多个值：

```
>>> username = "Paul"
>>> password = "surf$&9*"
>>> print(f"{username}'s password is {password}")
```

尽管其他字符串格式化方式仍然可以使用，但 f-字符串简洁、可读且方便。它们也很快，且不容易出错。因此，强烈建议使用 f-字符串。

## 4.14 使用布尔逻辑

Python 也支持布尔逻辑，它围绕表达式和对象的真值构建。许多表达式在布尔上下文中求值，这使你能够评估条件（即它们是真还是假），并根据这些条件的结果决定如何继续。布尔逻辑在 Python 中以各种方式实现，包括布尔数据类型、布尔变量、布尔表达式和布尔运算符。本节将通过示例回顾这些概念。

Python 提供了布尔数据类型，它只能有两个值之一，`True` 或 `False`。例如，你可以检查变量是否具有某个值，结果只能是 `True` 或 `False`。以下代码将一个数字赋给变量，然后检查该数字是否小于另一个数字：

```
>>> x = 7
>>> x < 10
True
```

或者你可以检查该数字是否等于另一个数字：

```
>>> x = 3
>>> x == 8
False
```

单个等号（`=`）用于赋值语句，而双等号（`==`）用于检查两个对象是否具有相同的值。

这些表达式被称为布尔表达式，即求值为 `True` 或 `False` 的表达式。这些表达式可以使用逻辑或布尔运算符。逻辑运算符包括等于（`==`）、不等于（`!=`）、小于（`<`）、大于（`>`）等。结果可以赋给变量：

```
>>> x = 7
>>> t = x < 10
>>> t
True
```

该变量的数据类型是布尔型：

```
>>> type(t)
<class 'bool'>
```

布尔值 `True` 和 `False` 是区分大小写的，`true` 或 `TRUE` 会产生错误。例如：

```
>>> a = True
```

创建一个布尔值，而

```
>>> a = true
```

产生错误：

```
NameError: name 'true' is not defined
```

布尔表达式也可以使用 Python 关键字 `and`、`or` 和 `not` 来使用布尔运算符。考虑一个被设置为 `True` 的布尔变量：

```
>>> a = True
```

`not` 运算符在逻辑上将其反转：

```
>>> not a
False
```

`and` 和 `or` 运算符用于比较两个布尔值。`or` 运算符在任一布尔值为 `True` 时结果为 `True`：

```
>>> a = True
>>> b = False
>>> a or b
True
```


 
`and`运算符只有在两个布尔值都为`True`时才返回`True`：

```
>>> a and b
False
```

布尔运算符是区分大小写的。例如，使用`And`或`AND`会产生错误。

```
>>> a AND b
SyntaxError: invalid syntax
```

字符串或数字等数据类型可能看起来没有真假之分，但如果字符串为空或数字为零呢？你可以使用`bool()`函数来检查一个值的真假，该函数判断对象是真还是假。请看下面的例子：

```
>>> text = "Something"
>>> bool(text)
True
```

当字符串包含至少一个字符时，该字符串的求值结果为`True`。那么当字符串为空时呢？

```
>>> notext = ""
>>> bool(notext)
False
```

空字符串的求值结果为`False`。

数值类型的结果类似：

```
>>> number = 123
>>> bool(number)
True
>>> zero = 0
>>> bool(zero)
False
```

数字零（`0`或`0.0`）的求值结果为`False`，而任何其他数字的求值结果都为`True`。

另外两个 Python 关键字值得一提：`is`和`None`。首先，`is`关键字用于判断两个变量是否引用同一个对象。

```
>>> var1 = [1, 2, 3]
>>> var2 = var1
>>> var1 is var2
True
```

使用`is`关键字的表达式返回一个布尔值。该表达式判断两个变量是否引用同一个对象，而不是它们是否具有相同的值。例如，下面的代码比较了两个具有相同值的变量，但它们是不同的对象。

```
>>> var1 = [1, 2, 3]
>>> var2 = [1, 2, 3]
>>> var1 is var2
False
```

这些例子说明了`is`关键字与等于（`==`）运算符之间的区别，后者比较的是变量的值，而不是对象本身。

```
>>> var1 = [1, 2, 3]
>>> var2 = [1, 2, 3]
>>> var1 == var2
True
```

Python 中的`None`关键字用于定义空值或根本没有值。`None`本身是一种数据类型，即`NoneType`：

```
>>> x = None
>>> type(x)
<class 'NoneType'>
```

`None`数据类型的求值结果为`False`：

```
>>> bool(x)
False
```

`None`数据类型有时用于检查用户输入是否具有有效值。这与数字零或空字符串不同。

```
>>> empty = ""
>>> empty == None
False
```

布尔逻辑，包括本节中的关键字，在脚本中被广泛用于评估条件，并根据这些条件确定适当的行动方案。

## 4.15 列表操作

列表是一种多功能的 Python 数据类型，可以通过多种方式进行操作。在之前的章节中，你已经了解了如何将列表中的项目连接成单个字符串，以及如何将单个字符串分割成列表中的项目。在本节中，你将看到更多操作列表的方法。

考虑以下列表：

```
>>> cities = ["Austin", "Baltimore", "Cleveland", "Denver", "Eugene"]
```

可以使用 Python 内置的`len()`函数来确定列表中的项目数量，如下所示：

```
>>> print(len(cities))
5
```

列表可以使用`sort()`方法进行排序。默认排序是按字母数字顺序，但可以通过使用`sort()`方法的`reverse()`参数来反转排序，如下所示：

```
>>> cities.sort(reverse=True)
>>> print(cities)
['Eugene', 'Denver', 'Cleveland', 'Baltimore', 'Austin']
>>> cities.sort()
>>> print(cities)
['Austin', 'Baltimore', 'Cleveland', 'Denver', 'Eugene']
```

注意`sort()`等方法会修改列表但不返回任何内容。这就是添加打印消息的原因，这样你可以看到列表发生了什么变化。在使用交互式解释器时，你可以简单地使用`cities`而不是`print(cities)`，结果会是一样的。然而，在独立脚本中测试代码时，`print(cities)`会使消息出现在交互窗口中，而仅使用`cities`则不会执行任何操作。因此，建议使用打印消息进行测试。

Python 中的列表是序列，就像字符串一样。因此，与字符串一样，Python 列表是有索引的，从索引零`[0]`开始。这些索引号可以获取列表中的特定项目，或将列表切片成更小的列表。从前面的列表中获取第二项的代码如下：

```
>>> cities[1]
'Baltimore'
```

你可以使用负索引号从末尾开始计数。列表中的最后一项的索引是`-1`。使用负索引号可以在不知道确切数量的情况下获取最后一项：

```
>>> cities[-1]
'Eugene'
```

以下代码获取倒数第二项：

```
>>> cities[-2]
'Denver'
```

使用索引不会修改原始列表，而只是从列表中获取项目作为值。

列表可以被切片成更小的列表。同样，这与字符串切片的工作原理相同。切片使用两个由冒号分隔的索引。第一个索引是你想要包含的第一个元素的编号。第二个索引是你不想包含的第一个元素的编号。例如，以下代码创建一个列表，包含从索引号`2`开始的元素，直到但不包括索引号为`4`的元素：

```
>>> cities[2:4]
['Cleveland', 'Denver']
```

省略其中一个索引意味着你不限制范围。例如，以下代码创建一个新列表，包含从索引号`2`开始的项，直到并包括最高索引号：

```
>>> cities[2:]
['Cleveland', 'Denver', 'Eugene']
```

以下代码获取直到但不包括索引号`2`的项：

```
>>> cities[:2]
['Austin', 'Baltimore']
```

使用单个索引号——例如，`cities[1]`——返回单个项目的值——在本例中，是一个字符串。相比之下，切片返回一个新列表，即使它只包含单个项目。注意其中的区别。以下是从列表中获取第二项作为字符串的代码：

```
>>> cities[1]
'Baltimore'
```

以下是从列表中获取第二项作为新列表的代码：

```
>>> cities[1:2]
['Baltimore']
```

这种区别很重要，因为字符串和列表是不同类型的对象，你可以对每种类型执行不同的操作。如果你有一个只有一个元素的列表，并且你想获取该元素的值——即，不作为列表？请使用索引零`[0]`。

```
>>> mylist = ["Peter"]
>>> mylist[0]
'Peter'
```

另一个重要的列表操作是使用`in`关键字确定成员关系。它检查某事是否为真，并返回`True`或`False`的值。请看下面的例子：

```
>>> cities = ["Austin", "Baltimore", "Cleveland", "Denver", "Eugene"]
>>> "Baltimore" in cities
True
>>> "Seattle" in cities
False
```

可以使用`del`语句删除元素。例如，以下代码根据索引号从列表中删除特定元素：

```
>>> cities = ["Austin", "Baltimore", "Cleveland", "Denver", "Eugene"]
>>> del cities[2]
>>> cities
['Austin', 'Baltimore', 'Denver', 'Eugene']
```

除了使用索引号之外，你还可以使用方法来操作列表。你已经看到了`sort()`方法。其他常用的列表方法包括`append()`、`count()`、`extend()`、`index()`、`insert()`、`pop()`和`remove()`。下面简要讨论其中一些列表方法。

`append()`方法将一个元素追加到列表末尾：

```
>>> cities = ["Austin", "Baltimore"]
>>> cities.append("Cleveland")
>>> cities
['Austin', 'Baltimore', 'Cleveland']
```

`count()`方法确定一个元素在列表中出现的次数：

```
>>> yesno = ["True", "True", "False", "True", "False"]
>>> yesno.count("True")
3
```

`extend()`方法允许你一次追加多个值：

```
>>> list1 = [1, 2, 3, 4]
>>> list2 = [11, 12, 13, 14]
>>> list1.extend(list2)
>>> list1
[1, 2, 3, 4, 11, 12, 13, 14]
```


 
 `index()` 方法用于查找某个值首次出现的索引：

```
>>> mylist = ["The", "quick", "fox", "jumps", "over", "the", "lazy", "dog"]
>>> mylist.index("the")
5
```

请记住，Python 是区分大小写的，因此结果是索引号 5，而不是零（0）。

`insert()` 方法可以将元素插入到列表中的指定位置，如下所示：

```
>>> cities = ["Austin", "Cleveland", "Denver", "Eugene"]
>>> cities.insert(1, "Baltimore")
>>> cities
['Austin', 'Baltimore', 'Cleveland', 'Denver', 'Eugene']
```

`pop()` 方法从列表中的指定位置移除一个元素，并返回该元素的值，如下所示：

```
>>> cities = ["Austin", "Baltimore", "Cleveland", "Denver", "Eugene"]
>>> cities.pop(3)
'Denver'
>>> cities
['Austin', 'Baltimore', 'Cleveland', 'Eugene']
```

`pop()` 方法与 `del` 语句实现的功能相同。唯一的区别是 `pop()` 方法返回被移除元素的值，而 `del` 语句则不返回。

`remove()` 方法移除某个值的首次出现，如下所示：

```
>>> numbers = [1, 0, 1, 0, 1, 0, 1, 0, 1, 0]
>>> numbers.remove(0)
>>> numbers
[1, 1, 0, 1, 0, 1, 0, 1, 0]
```

你不需要记住所有这些方法。代码自动完成提示会通过列出所有适用的方法来帮助你。例如，考虑 Python 窗口中的以下代码示例。在你创建了一个名为 `cities` 的列表后，交互式 Python 解释器会在你开始输入下一行代码时将其识别为列表。因此，在输入 `cities` 后跟一个点（`.`）之后，你会看到一个列表方法的下拉列表，如下图所示。

![Python 窗口中显示名为 cities 的列表的方法下拉列表。](img/ch04_fig003.jpg)

<details id="11"><summary>描述</summary>

列表包括 `append()`、`clear()`、`copy()`、`count()`、`extend()`、`index()`、`insert()`、`pop()`、`remove()`、`reverse()` 等。</details> 

一旦你选择了某个方法，系统会提示你该方法的语法，如下图所示。

![Python 窗口中显示 remove() 方法语法提示。](img/ch04_fig004.jpg)

前面的示例展示了如何通过直接在代码中输入值来创建列表的元素。你也可以先创建一个空列表，然后再向其中添加元素，如下所示：

```
>>> letters = [ ]
>>> letters.append("A")
```

如果你从函数或其他来源获取元素，并且需要一个列表来添加它们，这会很有帮助。

创建列表的另一种方法是将另一个包含感兴趣元素的对象进行转换。这个其他对象必须是<dfn id="PythonScr-4.xhtml_iterable" class="calibre20">可迭代对象</dfn>（iterable），或者说迭代器对象，这意味着你应该能够遍历其内容。序列是可迭代对象的一个例子，包括字符串、列表和元组。内置的 `list()` 函数从可迭代对象中的元素创建一个列表。

考虑以下示例：

```
>>> letter_string = ("GIS")
>>> letter_list = list(letter_string)
>>> print(letter_list)
['G', 'I', 'S']
```

`list()` 函数创建一个包含字符串中每个字符的列表。这类似于使用 `str()` 和 `int()` 在字符串和整数之间进行转换。然而，`list()` 函数的用法略有不同。例如，它不能反向工作，你不能使用 `str()` 将列表转换回原始字符串：

```
>>> str(letter_list)
"['G', 'I', 'S']"
```

另一个限制是你不能将数字转换为列表。例如：

```
>>> numbers = 123
>>> list(numbers)
```

这会产生一个错误：

```
TypeError: 'int' object is not iterable
```

数字不是可迭代的，因此它们不是 `list()` 函数的有效参数。要将数字转换为列表，你必须先将值转换为可迭代对象，例如字符串，如下所示：

```
>>> list(str(numbers))
['1', '2', '3']
```

要将实际值作为元素添加到列表中（而不是单个数字），你可以从一个空列表开始，然后添加该数字，如下所示：

```
>>> number = 123
>>> number_list = []
>>> number_list.append(number)
>>> print(number_list)
[123]
```

`list()` 函数也可以用于元组和字典；接下来的部分将更详细地介绍这些元素。对于字典，`list()` 函数仅返回字典的键（唯一对象）。

```
>>> ages = {"Adam": 23, "Beatrice": 25, "Calvin": 19}
>>> list(ages)
['Adam', 'Beatrice', 'Calvin']
```

对于元组，即不可变对象的序列，元组的每个元素都成为列表中的一个元素。例如：

```
>>> mytuple = (4, 5, 6)
>>> list(mytuple)
[4, 5, 6]
```

`list()` 函数的另一个常见用途是从另一个函数创建的对象中创建值列表。例如，内置的 `range()` 函数创建一个值列表。以下代码创建一个包含值 1 到 5 的对象：

```
>>> r = range(1, 6)
```

`range()` 函数返回一个 range 对象，而不是列表。`list()` 函数从这个 range 对象创建一个列表，如下所示：

```
>>> list(r)
[1, 2, 3, 4, 5]
```

列表是编写地理处理脚本时常见的数据类型。第 6 章提供了更多使用列表的示例。

## 4.16 使用元组

列表在 Python 中很常见，在编写地理处理脚本时你经常会使用列表，包括项目、地图、图层、要素类、字段等的列表。列表用途广泛，因为你可以用多种方式修改它们，如上一节所述。然而，有时你可能希望使用一个不允许其元素被修改的列表。这就是元组的用武之地。<dfn id="PythonScr-4.xhtml_tuple" class="calibre20">元组</dfn>（tuple，与 "quintuple" 押韵）是一个元素序列，就像列表一样，但元组是不可变的，意味着它不能被更改。元组的语法很简单——用逗号分隔一系列值，你就得到了一个元组。例如，以下代码返回一个包含五个元素的元组：

```
>>> mytuple = 1, 2, 3, 4, 5
>>> mytuple
(1, 2, 3, 4, 5)
```

创建元组时，没有必要使用括号，尽管通常会添加括号以提高清晰度。如何获得只有一个元素的元组？添加一个逗号，即使逗号后面没有元素：

```
>>> 6,
(6,)
```

使用元组就像使用列表一样。元组中的元素有索引，可以用来获取元组的特定元素。例如：

```
>>> x = ("a", "b", "c")
>>> x[0]
'a'
```

然而，元素的序列不能被修改。因此，删除、追加、移除等列表操作不被元组支持。元组上唯一可用的方法是 `count()` 和 `index()`，因为这些方法不会修改元素序列。其他操作，如切片，可以应用但会返回不同的元组。运行以下代码会切分一个元组并返回另一个元组：

```
>>> x = ("a", "b", "c", "d", "e", "f", "g")
>>> x[2:5]
('c', 'd', 'e')
```

注意，切片操作返回另一个元组，而原始元组保持不变。你不能修改元组的元素，这与列表的元素不同。

如果不能修改元组，为什么元组很重要？首先，一些内置的 Python 函数返回元组——在这种情况下，你必须处理它们。其次，元组经常用于字典，这将在下一节介绍。此外，ArcGIS Pro 中的许多地理处理工具使用列表和元组作为输入参数。虽然列表和元组不能互换使用，但有时它们用于相同的目的。

内置的 `tuple()` 函数将可迭代对象转换为元组。以下代码展示了如何将列表转换为元组。


 
 ```
>>> mylist = [1, 2, 3]
>>> tuple(mylist)
(1, 2, 3)
```

`tuple()`函数同样适用于字符串和字典，但不适用于数字，这与`list()`函数相同。

## 4.17 使用字典

列表和元组可用于将元素组织成一种结构，并且可以通过索引号（从`[0]`开始）来引用元素。使用索引号工作得很好，但它有其局限性。考虑以下城市列表的示例：

```
>>> cities = ["Austin", "Baltimore", "Cleveland", "Denver"]
```

假设你想建立一个数据库，包含每个城市所属的州。你可以通过创建如下列表来实现：

```
>>> states = ["Texas", "Maryland", "Ohio", "Colorado"]
```

由于索引号是一一对应的，你可以使用一个列表的索引号来访问另一个列表中的元素。例如，要获取 Cleveland 所在的州，可以使用以下代码：

```
>>> states[cities.index("Cleveland")]
'Ohio'
```

这个过程虽然有用，但比较繁琐。例如，有些列表包含很多元素，逐一查看每个列表的内容会很乏味。此外，在州和城市的示例中，有些州会有多个城市。而且，仅对其中一个列表进行细微修改就会破坏整个序列。你可以使用元组来确保序列不被更改，但这也有其局限性。你真正需要的是一种能够按以下方式工作的查找表：

```
>>> statelookup["Cleveland"]
'Ohio'
```

查找表通常用于根据另一个表中的对应值来显示信息。ArcGIS Pro 中的表连接操作就是使用查找表的一个例子。在 Python 中，实现查找表的一种方式是使用字典。字典由键及其对应值组成的对构成。这些对也称为字典的项。字典项由一个键、后跟冒号、然后是相应的值组成。各项之间用逗号分隔。字典本身用花括号括起来。

前面示例的字典如下：

```
>>> statelookup = {"Austin": "Texas", "Baltimore": "Maryland", "Cleveland": "Ohio", "Denver": "Colorado"}
```

你现在可以使用这个字典来查找每个城市所在的州：

```
>>> statelookup["Cleveland"]
'Ohio'
```

字典中各项的创建顺序并不重要。字典可以被修改，只要键值对保持完整，字典就能继续正常工作。创建字典时请记住，键必须是唯一的，但值不必唯一。在前面的示例中，字典可以包含同一州内的多个城市，但字典不应包含重复的城市名称。

字典可以在创建的同时进行填充，如前面的示例所示。你也可以先仅使用花括号创建一个空字典，然后再向其中添加项。以下是创建新空字典的代码：

```
>>> zoning = {}
```

可以使用方括号和赋值语句来添加项，如下所示：

```
>>> zoning["RES"] = "Residential"
```

你可以继续向字典中添加项。代码如下：

```
>>> zoning["IND"] = "Industry"
>>> zoning["WAT"] = "Water"
>>> print(zoning)
```

```
{'IND': 'Industry', 'RES': 'Residential', 'WAT': 'Water'}
```

可以使用相同的语法来修改项。使用已存在的键设置值会覆盖现有值。代码如下：

```
>>> zoning["IND"] = "Industrial"
>>> print(zoning)
{'IND': 'Industrial', 'RES': 'Residential', 'WAT': 'Water'}
```

可以使用方括号和`del`语句来删除项，如下所示：

```
>>> del zoning["WAT"]
>>> print(zoning)
{'IND': 'Industry', 'RES': 'Residential'}
```

字典有多个方法。`keys()`方法返回一个视图对象，显示字典中所有键的列表，如下所示：

```
>>> zoning.keys()
dict_keys(['IND', 'RES'])
```

字典视图对象就像是键和值的一个窗口。`list()`函数获取视图对象中键的列表，如下所示：

```
>>> list(zoning.keys())
['IND', 'RES']
```

`values()`方法返回一个视图对象，显示字典中所有值的列表。`list()`函数获取值的列表，如下所示：

```
>>> list(zoning.values())
['Industrial', 'Residential']
```

`items()`方法返回一个视图对象，显示字典中所有项的列表——即所有键值对。`list()`函数获取项的列表，如下所示：

```
>>> list(zoning.items())
[('IND', 'Industrial'), ('RES', 'Residential')]
```

字典和列表有几个共同特点。两者都是可变的，这意味着可以添加或删除元素。两者都可以嵌套，这意味着列表可以包含列表，列表可以包含字典，字典可以包含列表，等等。然而，列表和字典在访问元素的方式上有所不同。列表元素通过其在列表中的位置来访问，而字典元素则通过其键来访问。此外，列表被视为序列，元素根据列表的创建方式进行排序。字典不是序列，元素不会以这种方式排序。

后续章节将提供多个在编写地理处理脚本时使用字典的示例。

## 4.18 使用集合

除了列表、元组和字典之外，Python 还包含另一种用于组织元素的数据类型，称为集合。集合是一个无序且不重复的元素集合。这一特性使集合类似于列表，但集合中的元素没有顺序，且元素是唯一的。创建集合类似于创建列表或元组，但元素用花括号括起来：

```
>>> number_set = {0, 1, 2, 4, 5}
```

当输入重复元素时，它们会自动被移除。

```
>>> number_set = {1, 1, 1}
>>> number_set
{1}
```

集合的元素必须是不可变的，包括整数、浮点数、字符串和元组。

也可以通过`set()`函数将列表或元组转换为集合来创建集合。例如：

```
>>> mylist = ["G", "I", "S"]
>>> myset = set(mylist)
>>> myset
{'I', 'S', 'G'}
```

这个示例说明元素的顺序不一定被保留，因为集合的元素是无序的。

你也可以使用字符串作为`set()`函数的参数，但由于字符串是可迭代的，每个唯一字符都会成为集合的一个元素：

```
>>> mytext = "Mississippi"
>>> myset = set(mytext)
>>> myset
{'p', 's', 'i', 'M'}
```

可以创建空集合，但空花括号（`{ }`）会被解释为空字典。因此，创建空集合的唯一方法是使用`set()`函数：

```
>>> newset = set()
>>> type(newset)
<class 'set'>
```

一些可以对列表和元组执行的操作也可以应用于集合——例如，`len()`函数和`in`运算符：

```
>>> myset = set("tesselation")
>>> myset
{'t', 'l', 'i', 's', 'a', 'n', 'o', 'e'}
>>> len(myset)
8
>>> "s" in myset
True
```

集合的一个优势是可以使用各种运算符轻松地进行操作。考虑以下两个集合：

```
>>> set1 = {1, 2, 4, 7 strengths of sets is that they can be easily manipulated using various operators. Consider the following two sets:

```
>>> set1 = {1, 2, 4, 7, 8}
>>> set2 = {1, 5, 8, 10}
```

两个集合的并集包含任一集合中的所有元素。可以使用并集运算符（`|`）或`union()`方法：

```
>>> set1 | set2
```


 
 ```
>>> set1.union(set2)
```

结果为

```
{1, 2, 4, 5, 7, 8, 10}
```

两个集合的交集由两个集合共有的所有元素组成：

```
>>> set1 & set2```

或

```
>>> set1.intersection(set2)
```

结果为

```
{8, 1}
```

还可以使用其他几个运算符来比较两个或多个集合，包括确定两个集合的差集（`difference()` 方法或 `-` 运算符）、确定两个集合是否有共同元素（`isdisjoint()` 方法），以及确定一个集合是否为另一个集合的子集（`issubset()` 方法或 `<=` 运算符）。

集合是可变的，与列表一样，因此可以使用多种方法进行修改，包括 `add()`、`pop()`、`remove()` 和 `update()`。另一方面，集合不支持索引，因为集合中的元素是无序的。

## 4.19 处理路径

当文件在计算机中组织时，使用文件夹结构来方便通过路径检索文件。路径由文件夹名称组成，以反斜杠（`\`）分隔，后面可选地跟有文件名。工作区路径的一个示例是 `C:\EsriPress\Python\Data\`。shapefile 路径的一个示例是 `C:\EsriPress\Python\Data\rivers.shp`。

尽管反斜杠在书写路径时很常见，但 Python 将反斜杠视为转义字符。例如，`\n` 表示换行，`\t` 表示制表符。因此，在 Python 中，应避免在路径中使用反斜杠。以下示例说明了这种行为。尝试以下路径：

```
>>> mypath = "C:\Projects\Nanaimo\Data.gdb"
```

看起来很简单。但当你按 Enter 键运行这行代码时，会出现错误，如图所示。

![在 IDLE 交互式解释器中使用字符串中的反斜杠字符时的错误消息。](img/ch04_fig005.jpg)

语法错误是由路径中使用了 `\N` 引起的。因为 `\n` 用于换行，所以底层假设是你想输入 `\n` 而不是 `\N`。如果你改用 `\n` 会怎样？

```
>>> mypath = "C:\Projects\nanaimo\Data.gdb"
```

没有出现错误。但并非一切正常：

```
>>> print(mypath)
C:\Projects
anaimo\Data.gdb
```

尽管路径在引号中，因此是一个字符串，但使用 `\n` 会导致出现一个新行，字符 `\` 和 `n` 被丢弃。使用 `\t` 时会出现类似问题。此代码会导致添加一个制表符，字符 `\` 和 `t` 被丢弃：

```
>>> mypath = "C:\Projects\temp.gdb"
>>> print(mypath)
C:\Projects	emp.gdb
```

因此，你不应在路径中使用普通反斜杠（`\`），即使你在任何给定路径中没有使用 `\n` 或 `\t`。你忘记并不小心在脚本中引入错误的可能性太大了。

在 Python 中，有三种正确指定路径的方法：

* 使用正斜杠（`/`）——例如，`"C:/EsriPress/Python/Data"`

* 使用两个反斜杠（`\\`）——例如，`"C:\\EsriPress\\Python\\Data"`

* 通过在字符串前放置字母 `r` 来使用字符串字面量——例如，`r"C:\EsriPress\Python\Data"`

字母 `r` 代表"原始字符串"，这意味着反斜杠不会被读取为转义字符。

你使用的路径风格是个人偏好问题。建议采用一种风格并坚持使用。本书使用正斜杠，例如 `"C:/EsriPress/Python/Data"`，但了解其他类型的表示法也是有好处的。

一些编码人员用来减少输入并避免拼写错误的一种方法是直接从文件管理器复制他们的路径。打开你的文件管理器（即文件资源管理器），浏览到感兴趣的文件夹。一旦文件夹显示在顶部导航栏中，右键单击该栏，然后单击"复制地址为文本"。

![在文件资源管理器中将路径复制为文本。](img/ch04_fig006.jpg)

然后你可以将确切的路径粘贴到脚本中。但是当你这样做时，路径使用标准反斜杠（`\`）。例如：

```
C:\Projects\Data\Study_Area\Itaquaquecetuba
```

为了避免替换每个反斜杠，在前面输入 `r` 字符会更快：

```
r"C:\Projects\Data\Study_Area\Itaquaquecetuba"
```

这种易用性是这种书写路径风格流行的原因之一。

在 Python 中，路径以字符串形式存储。例如，以下代码将 shapefile 的路径赋值给字符串变量：

```
>>> inputfc = "C:/EsriPress/Python/Data/rivers.shp"
```

一旦路径被赋值给变量，该路径就可以用于引用磁盘上的数据。

## 4.20 使用模块

Python 中可用的函数远不止内置函数。使用它们需要使用模块。模块就像一个扩展，可以导入 Python 中以扩展其功能。通常，一个模块由几个专门的函数组成。模块使用称为 `import` 的特殊语句导入。`import` 语句的一般语法如下：

```
>>> import <module>
```

一个常用的模块是 `math` 模块。将其导入 Python 的方式如下：

```
>>> import math
```

一旦你导入了一个模块，该模块中的所有函数都可以在 Python 中使用。要调用导入模块中的函数，你仍然必须通过以下方式引用模块本身：

```
<module>.<function>
```

注意，该语法使用了与对象和方法相同的点表示法。这里使用点表示法来表示该函数属于该模块。

例如，要使用 `math` 模块的余弦函数 `cos()`，请使用以下代码：

```
>>> math.cos(1)
0.54030230586813977
```

重要的是要认识到，此代码仅在导入模块后才能工作。例如，如果你以 `math.cos(1)` 作为第一行代码开始，而没有首先导入 `math` 模块，你会收到一条包含以下内容的错误消息：

```
NameError: name 'math' is not defined
```

注意，`math.cos()` 函数假设输入值为弧度。要获取函数的描述，请使用 `help()` 函数：

```
>>> help(math.cos)
```

注意结果：

```
Help on built-in function cos in module math:
cos(...)
    cos(x):
    Return the cosine of x (measured in radians).
```

`help()` 函数是访问 Python 中模块、函数、类和方法文档的便捷方式。

要获取模块中所有函数的列表，请使用 `dir()` 函数：

```
>>> dir(math)
```

此函数按字母顺序打印 `math` 模块的所有函数，作为 Python 列表。

所有模块也都有自己的文档。例如，`math` 模块在 Python 3.9 中的详细说明见 [`docs.python.org/3.9/library/math.html`](https://docs.python.org/3.9/library/math.html)。

使用语法 `<module>.<function>` 调用函数的原因之一是，来自不同模块的函数可以具有相同的名称。如果你确定在同一脚本中不会使用多个同名的函数，可以使用 `import` 语句的变体来缩短代码：

```
>>> from math import cos
>>> cos(1)
0.54030230586813977
```

一旦你使用 `from <module> import <function>` 语句，就可以在不带模块前缀的情况下使用该函数。

另一个模块是 `time` 模块。你可以使用以下代码查看 `time` 模块的函数：

```
>>> import time
>>> dir(time)
```

该代码打印 `time` 模块中所有函数的列表。尝试一些更简单的函数。`time.time()` 函数将当前时间确定为自"纪元"或参考日期以来的秒数。它是平台相关的——对于 UNIX，它是 1970 年 1 月 1 日 0 时，这也是 Python 默认使用的。


 
 ```
>>> time.time()
1539107680.2387223
```

结果因平台而异，但你可以使用该函数可靠地为某事计时。例如，如果你想确定执行某个过程需要多长时间，你可以在过程前后记录时间以确定差值。

`localtime()` 函数将秒数转换为构成当前本地日期和时间的各个组成部分：

```
>>> time.localtime()
```

```
time.struct_time(tm_year=2024, tm_mon=2, tm_mday=21, tm_hour=15, tm_min=26, tm_sec=40, tm_wday=2, tm_yday=52, tm_isdst=0)
```

代码返回一个包含以下元素的元组：年、月、日、时、分、秒、星期几（星期一为 0）、一年中的第几天，以及夏令时。

`asctime()` 函数将时间转换为字符串，如下所示：

```
>>> time.asctime()
'Wed Feb 21 15:26:40 2024'
```

`keyword` 模块可用于查看 Python 关键字列表。关键字绝不应被用作变量名，因此查看关键字列表是很有用的，如下所示：

```
>>> import keyword
>>> print(keyword.kwlist)
['False', 'None', 'True', 'and', 'as', 'assert', 'break', 'class', 'continue', 'def', 'del', 'elif', 'else', 'except', 'finally', 'for', 'from', 'global', 'if', 'import', 'in', 'is', 'lambda', 'nonlocal', 'not', 'or', 'pass', 'raise', 'return', 'try', 'while', 'with', 'yield']
```

检查该列表，注意其中包含 `import`，以及 `del` 和 `in`。你会逐渐熟悉这些关键字中的许多——例如，本章后面关于工作流的部分会涵盖 `if`、`elif` 和 `else` 语句。

Python 中还有许多其他可用的模块，后续章节将在全书中提供示例。同样重要的是要认识到，你可以从其他来源导入模块。最相关的例子是 ArcPy。ArcPy 被称为包，因为它包含多个模块，但从编写脚本的角度来看，它看起来像一个模块。当你编写用于 ArcGIS Pro 的脚本时，通常首先要做的是导入 ArcPy，以访问 ArcGIS Pro 中的所有工具。ArcPy 使用与本章中已经见过的相同的 `<module>.<function>` 语法。第 5 章将更详细地介绍这种语法，以及更详细地介绍 ArcPy 的功能。

## 4.21 使用条件语句控制工作流

到目前为止，你所看到的代码具有简单的顺序流程。每个语句或表达式按出现顺序运行一次。更复杂的应用程序要求你有选择地运行代码的某些部分或重复其中的部分。分支是控制脚本中工作流的一种方式。它基本上意味着决定走一条路径还是另一条路径。分支通常使用 `if` 结构及其变体。在 `if` 结构下，脚本可以根据设置的条件进入某段代码或跳过它。考虑一个使用 `random` 模块的简单示例。

```
import random
x = random.randint(1, 6)
print(x)
if x == 6:
    print("You win!")
```

`random.randint(1, 6)` 表达式创建一个 1 到 6 之间的随机整数，就像掷一个骰子一样，并打印该值。如果该值为 6，则打印字符串 "You win!"。如果该值不等于 6 会发生什么？什么都不发生——下一行代码被跳过。

所有 `if` 结构都有一个为真或为假的条件。条件通常是通过使用比较运算符来创建的。基本运算符列在表 4.3 中。注意，"等于"的符号是双等号（`==`），而不是你可能预期的单等号（`=`）。单等号的使用保留用于为变量赋值。因此，`x = 6` 是赋值，而 `x == 6` 是条件。

表 4.3. Python 中的比较运算符

| 运算符 | 描述 | 示例条件 | 结果 |
| --- | --- | --- | --- |
| `==` | 等于 | `4 == 9` | `False` |
| `!=` | 不等于 | `4 != 9` | `True` |
| `>` | 大于 | `4 > 9` | `False` |
| `<` | 小于 | `4 < 9` | `True` |
| `>=` | 大于或等于 | `3 >= 3` | `True` |
| `<=` | 小于或等于 | `3 <= 2` | `False` |

还要注意分支结构语法的一些要点。首先，`if` 语句后面跟着一个冒号——这种语法是必需的，表示下一行缩进代码的开始。其次，`if` 语句可以单独使用——也就是说，后面不必跟着 `elif` 或 `else` 语句，这与其他编程语言中通常的要求不同。第三，`if` 语句后面的行是缩进的——这种缩进是 Python 编程中至关重要的一部分。

回顾一下，`if` 语句的基本结构如下：

```
if x == 6:
    print("You win!")
```

在第一行代码中，关键字 `if` 后面跟着一个条件，然后是一个冒号。接着是一个代码块——即一个或多个以相同方式缩进的行。如果条件求值为 `True`，则运行构成该块的代码行。如果条件求值为 `False`，则跳过这些代码行，程序继续执行 `if` 结构之后的下一个语句。注意，这里没有你可能熟悉的其他编程语言中的 `endif` 语句。那么 Python 如何知道你已到达 `if` 结构的末尾呢？当你停止缩进代码时——因此，准确的缩进是使这种结构正常工作的关键。

`if` 结构有几种使用 `elif` 和 `else` 语句的变体。在以下示例中，`elif` 语句仅在 `if` 语句中的条件为 `False` 时执行。`elif` 语句可以根据需要重复多次，让你可以为每个可能的输入指定一个操作。`else` 语句仅在所有前面的条件都为 `False` 时执行，并且只能在单个 `if` 结构中使用一次。`else` 语句（如果使用）位于所有 `elif` 语句之后，不包含条件——仅当之前的条件都不求值为 `True` 时执行，并且不测试任何附加条件。例如：

```
import random
x = random.randint(0,6)
print(x)
if x == 6:
    print("You win!")
elif x == 5:
    print("Try again!")
else:
    print("You lose!")
```

`if` 结构及其变体被称为控制结构，因为该结构指导一系列语句的执行顺序。在 `if` 结构下，只执行代码的某些部分，而其他部分则被跳过。

## 4.22 复合语句和缩进

上一节中缩进的使用需要更多解释。通过缩进一行，代码成为一个块。代码块是一个或多个连续的行，缩进量相同。缩进在视觉上将行区分开来——但在逻辑上也是如此。

块通常用作控制结构（如 `if` 语句）的一部分。块构成语句或语句组，如果条件为 `True` 则运行。Python 中的缩进不是可选的；它是定义块的唯一方式。


 
更一般地说，`if`语句是复合语句的一个例子。其他复合语句的例子包括`for`、`try`、`while`和`with`。本章的后续部分以及其他章节会介绍这些语句。Python 中的复合语句包含一组语句或一个代码块，这些代码块通过缩进来创建。

复合语句的开始由前一行代码末尾的冒号定义。冒号之后的所有行都应该缩进。缩进不正确会导致语法错误。例如，考虑前面使用`if`语句的示例代码，但这次没有任何缩进，如图所示。

![IDLE 中 if 语句后没有缩进的代码示例，导致语法错误。](img/ch04_fig007.jpg)

这个错误说明了缩进的重要性。

你可以使用制表符或空格来创建缩进。Python 社区对于哪种更好——以及如果使用空格的话应该用多少个空格——存在一些争论，但这种选择很大程度上是个人偏好问题。关键是保持一致性——也就是说，如果你用四个空格来缩进代码块，就始终使用四个空格。混合使用制表符和空格可能在视觉上看起来相同，但这种不一致会导致问题。常见的风格是使用一个制表符，或者两个空格或四个空格。选择权在你——只要保持一致即可。一些 IDE 有内置工具可以自动在制表符和空格之间转换，这使得在代码中创建一致的缩进风格更加容易。

Python 编辑器有助于使用正确的缩进。首先，在你写完以冒号结尾的语句并按回车键后，下一行会自动缩进，通常是使用制表符，如图所示。

![if 语句后的自动缩进。](img/ch04_fig008.jpg)

其次，一旦你开始了代码块，每次在代码行末尾按回车键时，下一行都会以与上一行相同的方式缩进。尽管有这样的辅助功能，但在你开始编写 Python 代码时，缩进错误仍然很常见。

缩进在某种程度上是 Python 独有的。许多其他编程语言，包括 Java 和 C++，使用大括号来表示一组语句。Java 中的一个简化示例如下：

```
if (<condition>) {
    <statement1>
    <statement2>
}
```

请注意，这不是有效的 Python 代码——Python 中的大括号用于字典和集合。

Python 代码不使用大括号，而是使用缩进，这种语法使代码更短、更易读。然而，一直使用带大括号的语言编写代码的程序员可能需要一段时间来适应缩进作为 Python 代码的关键部分。

## 4.23 使用循环结构控制工作流

控制工作流的另一种方法是使用循环结构，也称为循环。循环允许你重复代码的某一部分，直到达到指定条件或用完所有可能的输入。Python 有两种基本的循环结构形式：`while`循环和`for`循环。

下面是一个简单的`while`循环示例：

```
i = 0
while i <= 10:
    print(i)
    i += 1
```

变量`i`被设置为初始值零（`0`）。`while`语句检查该变量的值。如果此条件求值为`True`，则运行代码块。在这个代码块中，计数器变量的值被打印出来，在下一行，该值增加`1`。经过一次循环迭代后，变量的值因此变为`1`。代码块重复执行，直到条件求值为`False`。代码的结果是打印出数字`0`到`10`。有更简单的方法可以实现这个结果，但这个示例用于说明`while`语句的使用。

`while`语句需要一个退出条件。退出条件中使用的变量（在前面的代码中是`i`）称为哨兵变量或循环变量。哨兵变量与其他某个值或某些值进行比较。重要的是确保你的退出条件是健壮的——也就是说，经过一定次数的重复后，必须达到退出条件；否则，循环将持续进行。例如，如果你的脚本如下所示：

```
i = 0
while i <= 10:
    print(i)
```

在这种情况下，哨兵变量在`while`循环中没有改变，退出条件永远不会达到。这段代码会导致无限循环。你应该避免脚本中出现无限循环，因为这通常意味着你必须强制终止应用程序才能退出。因此，请确保确认退出条件确实会在某个时刻达到。

然而，有几种选项可以用来退出无限循环。通常，按`Ctrl+C`可以停止脚本运行。你会在交互式解释器中看到`KeyboardInterrupt`消息。`Ctrl+C`通常在 IDLE 中有效。Python 编辑器如 PyCharm 提供了额外的选项，包括停止按钮（一个红色的小方块）。

另一方面，你还需要确保退出条件有可能在某个时刻求值为`True`——否则，代码块将永远不会运行。例如，看下面的代码：

```
i = 12
while i <= 10:
    print(i)
    i += 1
```

在这个脚本中，代码块永远不会运行，因为分配给哨兵变量的值（`12`）使得`while`循环中的条件永远无法求值为`True`。这可能看起来是简单的逻辑，但随着脚本变得越来越复杂，更容易忽视这些简单的问题。

`while`循环根据条件重复代码的一部分。另一方面，`for`循环也重复代码的一部分，但不是基于条件。相反，`for`循环通常基于序列，如字符串或列表。`for`循环对序列中的每个元素重复执行代码块。当到达序列末尾时，循环结束。

下面是一个简单的`for`循环示例：

```
mylist = ["A", "B", "C", "D"]
for letter in mylist:
    print(letter)
```

在这个示例中，`letter`是一个变量的名称，对于循环的每次迭代，该变量被赋予列表中的不同值。

结果是打印出序列中的每个值。`for`循环遍历序列中的每个值，直到序列结束。前面的示例代码使用了列表，但`for`循环也可以用于遍历字符串、元组和字典。

需要注意的是，当编写`for`循环来遍历列表时，你通常不知道列表包含多少个元素。除非你首先检查列表的长度，否则无法知道`for`循环内部的代码块会执行多少次。你可以确定的是，`for`循环会重复执行，直到代码遍历完列表的所有元素。

## 4.24 处理长代码行

尽管 Python 中的大多数代码行往往较短，但有时你可能会写出长代码行。考虑以下示例，你想打印一个长字符串：

```
message = "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua."
print(message)
```


 
你可以在 Python 编辑器中使用长代码行，但这会给阅读带来不便。与典型的文字处理应用程序不同，长代码行不会自动换行以适应窗口。相反，你必须横向滚动才能看到整行代码，或者将窗口调得更宽。下图中的示例展示了在 IDLE 的脚本窗口中，代码行只有部分可见的情况。

![IDLE 中的示例脚本，其中单行代码中的长字符串被截断。](img/ch04_fig009.jpg)

使代码更易读的解决方案是手动将代码行拆分为多行。你可以将光标放在代码行内，按 Enter 键，并放置反斜杠进行续行，如下所示：

```
message = "Lorem ipsum dolor sit amet, consectetur \
adipiscing elit, sed do eiusmod tempor incididunt \
ut labore et dolore magna aliqua."
print(message)
```

反斜杠表示代码行继续，在 Python 编辑器中，前三行被视为单行代码。

![IDLE 中的示例脚本，使用反斜杠将长代码行拆分为三行可读的代码。](img/ch04_fig010.jpg)

《Python 代码风格指南》建议单行代码最多 79 个字符，但这更多是出于实际的考虑，以便管理脚本窗口的大小。

除了反斜杠，Python 还使用隐式续行。这包括使用圆括号（`(` `)`）、方括号（`[` `]`）和花括号（`{` `}`）。考虑一个包含多个元素的长列表的例子，例如所有加拿大的省和地区：

```
provinces = ["Alberta", "British Columbia", "Manitoba", "New Brunswick", "Newfoundland and Labrador", "Northwest Territories", "Nova Scotia", "Nunavut", "Ontario", "Prince Edward Island", "Quebec", "Saskatchewan", "Yukon"]
```

该列表长达 222 个字符，远远超出了可管理窗口的容纳范围。

![IDLE 中的示例脚本，省份列表在 New Brunswick 之后被截断。](img/ch04_fig011.jpg)

可以不使用反斜杠，而是通过按 Enter 键来拆分代码行，如下所示：

```
provinces = ["Alberta", "British Columbia", "Manitoba",
"New Brunswick", "Newfoundland and Labrador",
"Northwest Territories", "Nova Scotia",
"Nunavut", "Ontario", "Prince Edward Island",
"Quebec", "Saskatchewan", "Yukon"]
```

Python 列表需要一对括号，但第一行没有以闭合括号结尾。因此，Python 解释器会继续读取下一行（或多行），直到遇到闭合括号为止。包括闭合括号在内的所有内容都是同一行代码的一部分。续行是通过语法隐式实现的——在本例中，即一对括号。

这个例子存在一点可读性问题，因为乍一看，很容易忽略括号，而且所有代码行都从同一位置开始。因此，通常会使用一种特殊的缩进形式，将后续代码行与开括号对齐，如下所示：

```
provinces = ["Alberta", "British Columbia", "Manitoba",
             "New Brunswick", "Newfoundland and Labrador",
             "Northwest Territories", "Nova Scotia",
             "Nunavut", "Ontario", "Prince Edward Island",
             "Quebec", "Saskatchewan", "Yukon"]
```

在典型的 Python 编辑器中，包括 IDLE，如果你在输入开括号（或圆括号或花括号）后按 Enter 键且没有使用闭合括号（或圆括号或花括号），这种缩进会自动应用。缩进是通过空格创建的，但在运行代码时这些空格会被忽略。

![IDLE 中的示例脚本，在将代码拆分为多行时，省份的代码行在开括号后自动缩进。](img/ch04_fig012.jpg)

这种缩进没有特定的名称，但可以描述为将缩进与开括号（或圆括号或花括号）对齐。

隐式续行适用于任何使用圆括号、方括号或花括号的情况。函数使用圆括号，而具有多个参数的函数经常使用续行。考虑 ArcGIS Pro 中的 Emerging Hot Spot Analysis 工具。以下是 ArcGIS Pro 帮助页面中该工具参考的示例之一：

```
import arcpy
arcpy.env.workspace = r"C:\STPM"
arcpy.EmergingHotSpotAnalysis_stpm("Homicides.nc", "COUNT", "EHS_Homicides.shp", "5 Miles", 2, "#", "FIXED_DISTANCE", "3")
```

第三行长达 133 个字符。可以使用隐式续行来提高脚本的可读性，如下图所示。

![隐式续行。](img/ch04_fig013.jpg)

<details id="12"><summary>描述</summary>

IDLE 中的示例脚本，使用隐式续行将 `EmergingHotSpotAnalysis()` 函数的参数拆分为多行。</details>

缩进不必与开括号对齐，本质上可以放在任何位置以提高可读性。这种风格称为**悬挂缩进**。

![IDLE 中的示例脚本，使用悬挂缩进将函数的参数拆分为多行。](img/ch04_fig014.jpg)

通常，隐式续行比使用反斜杠更受青睐。这种偏好给前面长字符串的例子带来了一个问题，因为没有圆括号、方括号或花括号可供使用。解决方案是添加一对圆括号用于续行。这种语法又带来了另一个问题，因为字符串内的任何换行都会导致错误：`EOL while scanning string literal`，其中 `EOL` 代表 End Of Line（行尾）。

![由于字符串内换行导致的语法错误。](img/ch04_fig015.jpg)

该错误是由第一行字符串缺少闭合引号引起的。缺少引号并不表示隐式续行。解决方案是为每一行使用一对引号，如下图所示。

![为每一行使用引号，允许使用字符串进行隐式续行。](img/ch04_fig016.jpg)

续行可能比较繁琐，尤其是要建立有意义且一致的对齐方式，但它能极大地提高代码的可读性。

## 4.25 获取用户输入

许多 Python 脚本需要来自脚本外部的输入。这些输入可以通过多种方式获取，包括使用 `input()` 函数：

```
>>> x = input("")
```

在交互式 Python 解释器中运行这行代码允许用户输入一个值。具体如何进行取决于所使用的 IDE。例如，当在 IDLE 中运行前一行代码时，光标会跳到下一行代码，但没有命令提示符。

![IDLE 中的交互式解释器，显示光标没有命令提示符。](img/ch04_fig017.jpg)

输入一个值并按 Enter 后，命令提示符会再次出现在下一行，你可以在代码中使用该值。以下示例要求用户输入一个整数值：

```
>>> x = input("Type an integer and press Enter: ")
```

消息会打印到下一行，光标在消息末尾暂停，等待用户输入一个值。

```
Type an integer and press Enter:
```

用户输入一个值并按 Enter 后，该值会被赋给变量。`input()` 函数始终返回字符串。因此，如果你想将数字输入用作数字，必须将该值转换为整数。例如，以下代码计算用户输入的平方值，并将结果打印到消息：


 
 ```
>>> x = input("Type an integer and press Enter: ")
Type an integer and press Enter: 12
>>> y = int(x)**2
>>> print("The squared value of your integer is: {0}".format(y))
The squared value of your integer is: 144
```

不同的 Python 编辑器在使用 `input()` 函数获取用户输入时略有差异。例如，同样的代码在 PyCharm 中显示如下图所示。

![PyCharm 中的 Python 控制台，显示用于用户输入的 >? 提示符。](img/ch04_fig018.jpg)

实际的 Python 代码是相同的，但 `>?` 提示符清楚地表明需要用户输入一个值。

另一方面，ArcGIS Pro 中的 Python 窗口并未设置为以这种方式接收用户输入。当你在 Python 窗口中运行相同的代码时，将会收到错误信息。

![在 Python 窗口中使用 input() 函数时的错误信息。](img/ch04_fig019.jpg)

对于大多数任务而言，Python 窗口作为交互式解释器工作正常，但它不具备常规 Python IDE 的所有功能。

尽管用户输入有时很重要，但地理处理脚本的输入通常不是用户会键入的值。相反，用户输入包括输入要素类和工具参数等内容。

## 4.26 文件管理

许多任务需要处理文件夹和文件。Python 有几个内置模块来简化这些任务。其中最重要的是 `os` 模块，它包含多个与操作系统相关的函数。

一个常用的函数是 `os.mkdir()` 函数，它创建一个新文件夹，也称为目录。以下示例在当前工作目录中创建一个新文件夹：

```
import os
os.mkdir("test")
```

如前面章节所述，要使用某个模块，必须先将其导入。然后可以使用 `<module>.<function>` 语法调用该函数。

默认情况下，当前工作目录是存储脚本的文件夹。你也可以通过指定完整路径在不同位置创建文件夹：

```
import os
os.mkdir("C:/Data/testing")
```

这里的隐含假设是 `C:\Data` 已经存在。

与其编写完整路径，通常更常见的是将不同元素组合成一个路径。考虑一个示例：某个变量包含一个与脚本不同的工作目录，你希望在该工作目录内创建一个或多个目录。你可以使用 `os.path.join()` 函数创建完整路径：

```
import os
folder = "C:/Projects/Demo"
subfolder = "test1"
newpath = os.path.join(folder, subfolder)
os.mkdir(newpath)
```

注意，在这个示例中，`os.path` 是 `os` 模块的子模块，`join()` 是 `os.path` 模块的函数。`os.path.join()` 函数将两个字符串连接成一个新字符串，并确保在两个字符串之间包含正确的反斜杠。你也可以使用常规字符串连接来创建此路径，如下所示：

```
newpath = folder + "/" + subfolder
```

然而，检查使用哪个反斜杠以及使用多少个才能创建有效路径是很繁琐的，因此建议在创建路径时使用 `os.path.join()`。

你可以使用 `os.listdir()` 函数创建文件夹中的文件列表。该函数返回一个文件名列表。以下示例打印指定文件夹中所有文件的名称：

```
import os
folder = "C:/Projects/Demo"
files = os.listdir(folder)
for f in files:
    print(f)
```

一种常见场景是查找具有特定文件扩展名的文件。你可以使用字符串方法 `endswith()` 检查每个文件名的文件扩展名。该方法是区分大小写的，这意味着你应该首先使用 `lower()` 方法将文件名转换为小写。以下示例打印指定文件夹中所有扩展名为 `.gif` 或 `.GIF` 的文件名称：

```
import os
folder = "C:/Demo"
files = os.listdir(folder)
for f in files:
    if f.lower().endswith(".gif"):
        print(f)
```

除了说明 `os` 模块的使用外，本示例还说明了如何使用 `for` 循环遍历列表，以及如何使用 `if` 语句检查条件。注意，如果文件夹中没有 GIF 文件，脚本将不会输出任何内容。

还有其他一些观察值得注意。首先，`os.listdir()` 返回一个字符串列表，因此变量 `files` 是一个列表。使用 `for` 循环来遍历该列表。列表的每个元素都是一个字符串，因此变量 `f` 是一个字符串。`lower()` 方法返回小写字符串，因此 `f.lower()` 也是一个字符串。最后，`endswith()` 方法根据字符串是否以特定后缀结尾返回一个布尔值。这一结果使得可以直接在条件中使用它。

`os` 模块还有许多其他用途；后续章节将介绍其中一些。例如，`os.path.exists()` 用于确定特定文件文件夹是否已经存在，`os.walk()` 用于浏览特定文件夹的所有文件夹、子文件夹和文件名。

还有其他几个模块可用于处理文件夹和文件。它们包括 `glob` 模块（"global" 的缩写），用于搜索文件名模式；以及 `shutil` 模块（"shell utilities" 的缩写），用于文件操作，如复制、重命名或删除。

## 4.27 为脚本添加注释

编写良好的脚本包含帮助用户理解它们的注释。以 `generatepointsfromlines.py` 脚本为例，该脚本由"从线生成点"地理处理工具使用。第一部分提供了脚本名称、作者和简要描述。在本例中，该工具由 Esri 工作人员编写。注释以井号（`#`）开头，也称为哈希标记。脚本运行时，任何以 `#` 符号开头的行都不会被执行。在 IDLE 中，注释的默认颜色为红色。

![点脚本。](img/ch04_fig020.jpg)

<details id="13"><summary>描述</summary>

IDLE 中 generatepointsfromlines.py 脚本的内容，脚本顶部带有注释。</details>

使用井号并不是表明某行是注释的唯一方式。有时也使用双井号（`##`），尽管该符号通常用于临时注释掉代码，或将其变为注释以便稍后使用。效果是相同的：以一个或多个井号开头的代码行不会作为脚本的一部分运行。

注释也可以放在代码片段之后的同一行上。例如，考虑同一 `generatepointsfromlines.py` 脚本中的示例。在所示示例中，一行代码后面跟着同一行上的注释。注释前面有一个井号，显示为红色。

![IDLE 中脚本的屏幕截图，其中一行代码后面跟着同一行上的注释，注释前面有一个井号。](img/ch04_fig021.jpg)

同样，井号后面的文本不会运行，但同一行上前面的代码会被执行。

有时你的注释需要多行。与其他语言不同，Python 没有编写多行注释的方法。考虑以下示例：

```
# This is a comment,
but this is not.
```

第一行将被忽略并作为注释读取，但第二行将被读取为代码并导致错误。因此，你必须用 `#` 符号开始每一行注释，如下所示：

```
# This is a comment,
# and so is this.
```

另一种方法是使用多行字符串，将注释包裹在一对三引号内，也称为三重引号：

```
"""
This is a multiline string,
which is technically not a comment,
but is widely used.
"""
```


 
使用三引号意味着其中的值是一个字符串。由于它没有赋值给变量，因此在脚本中的任何地方都不会被使用。它在运行时不会执行任何操作，实际上起到了注释的作用。然而，三引号也用于文档字符串（docstrings），直接在脚本中为函数和类等提供文档说明。由于三引号用于文档字符串，因此不推荐将其用于注释。

注释用于提供脚本作者以及脚本工作原理的通用描述，以及关于特定代码元素的相关细节。注释有助于他人理解脚本的工作原理，也可以帮助原始编码者记住代码是如何创建的以及为什么这样创建。

脚本并非必须包含注释才能正常工作。然而，使用注释是良好的编码实践——既是为使用脚本的其他人提供服务，也是为自己提醒代码的工作原理。至少，每个脚本都应包含一个标题部分，描述脚本的功能、创建者及创建时间，以及脚本运行的要求。

除了注释，你还可以使用空行来组织代码。从技术上讲，Python 脚本中的空行在执行时会被忽略，但它们使代码更易于阅读。通常，空行用于将相关的代码行保持在一起，并将它们与其他部分分开。与注释一样，空行对于脚本正常工作不是必需的，但它们使代码更易于阅读。

## 4.28 遵循编码规范

Python 强制执行某些编码标准，不符合这些标准的代码将产生错误。此外，编码规范有助于确保你的代码不仅无错误，而且高效、可移植且易于理解。这些规范在《Python 代码风格指南》中正式规定，也称为 **PEP 8**。这是更大的 Python 增强提案（PEPs）集合的一部分。

以下是针对目前所涵盖主题的几条编码规范。这些规范反映了 PEP 8 以及其他考虑因素。随着你对 Python 了解的深入并开始编写自己的脚本，你可以参考完整的 PEP 8 指南 [`www.python.org/dev/peps/pep-0008`](https://www.python.org/dev/peps/pep-0008)。以下是一些要点。

### 变量名

* 以字符开头，避免使用特殊字符，如星号（`*`）。

* 全部使用小写，例如 `mycount`。

* 如果有助于提高可读性，可以使用下划线，例如 `count_final`。

* 使用描述性的变量名，避免使用俚语或缩写。

* 保持变量名简短。

### 脚本名称

* 脚本名称应遵循上述变量命名规范——即全部使用小写，并使用下划线提高可读性。

### 缩进

* 建议使用单个制表符来定义每个缩进级别。

* 切勿混合使用制表符和空格进行缩进。

### 注释

* 脚本应包含充分的注释。每个逻辑部分都应有解释。

* 每个脚本都应有一个标题，包含脚本名称、脚本工作原理的描述、其要求、作者以及编写时间。

重要的是要认识到，遵循 Python 规范并不是强制性的——也就是说，如果你偏离了规范，不一定会导致错误。然而，遵循规范将提高代码的一致性和可读性。

## 要点回顾

本章向你介绍了 Python 语言的基础知识。关于 Python 还有很多需要学习的内容，但这些基础知识将使你能够开始编写地理处理脚本。关于 Python 需要记住的几点：

* Python 基础知识包括数据类型和数据结构、变量、关键字、语句和表达式、方法、函数和模块。这些元素构成了用 Python 编写代码的基本语法。Python 是一种面向对象的编程语言。每个对象都有一个值、一个标识和一个类型。

* Python 语法在很大程度上是区分大小写的。

* Python 中的数据类型包括数字（整数和浮点数）、字符串、列表、元组、字典、集合和布尔值。

* 变量用于存储值。变量名应全部使用小写，且只能包含字符、数字和下划线。变量通过赋值语句赋予值。

* Python 的单个代码行通常由表达式（表示一个或多个值）或语句（执行某些操作）组成。

* Python 包含多个内置函数，可以通过函数调用来使用。要使用非内置函数，必须先导入它所属的模块，然后使用 `<module>.<function>` 调用该函数。

* 字符串可以使用 Python 的内置字符串对象方法进行操作，包括查找特定子字符串、连接字符串、按分隔符拆分字符串、从字符串开头和结尾剥离字符、转换字符串的大小写等。

* 列表是一种多功能的 Python 数据类型。可以使用元素的索引号（从 `0` 开始）获取列表中的特定元素——例如，`mylist[0]`。可以使用多个内置 Python 函数和方法来操作列表。这些方法包括对列表进行排序、将列表切片为更小的列表、删除元素、追加元素、插入元素等。

* 元组和字典是 Python 中重要的数据结构。元组是元素的序列，与列表一样，但元组的元素不能更改。字典由键及其对应值的对组成。字典的工作方式与查找表相同。

* Python 脚本中的工作流可以使用控制和循环结构来控制。这些结构使用缩进来标识代码块。缩进是 Python 语法的一部分，不是可选的。

* 在 Python 中处理路径需要仔细考虑反斜杠的使用。替代方案包括使用正斜杠（`/`）、两个反斜杠（`\\`）或字符串字面量（在字符串前添加字母 `r`）。

* 可以通过将一行代码拆分为多行来提高长代码行的可读性。行延续可以使用反斜杠实现，而隐式行延续则依赖于括号、方括号和大括号的使用。

* 强烈建议为脚本添加注释，以解释脚本的工作原理。脚本中以 `#` 或 `##` 开头的行被视为注释，在运行脚本时不会执行。

* 《Python 代码风格指南》包含许多编写 Python 代码的规范。虽然不是强制的，但遵循编码规范可以提高代码的一致性和可读性。

## 关键术语

* argument（参数）

* assignment（赋值）

* backslash（反斜杠）

* block (of code)（代码块）

* Boolean（布尔值）

* Boolean expression（布尔表达式）

* Boolean logic（布尔逻辑）

* Boolean operator（布尔运算符）

* branching（分支）

* built-in function（内置函数）

* calling (a function)（调用函数）

* camel case（驼峰命名法）

* casting（类型转换）

* comment（注释）


 
 *   比较运算符

*   复合语句

*   条件

*   控制结构

*   数据结构

*   数据类型

*   字典

*   目录

*   点号表示法

*   动态赋值

*   编码系统

*   转义字符

*   退出条件

*   指数

*   表达式

*   浮点数

*   地板除法

*   f-string

*   函数

*   悬挂缩进

*   不可变的

*   隐式行连接

*   缩进

*   索引

*   索引操作

*   索引定位系统

*   整数

*   项（字典的）

*   可迭代对象

*   键（字典的）

*   关键字

*   行连接

*   列表

*   字面量

*   查找表

*   循环

*   循环

*   循环变量

*   方法

*   模块

*   模数

*   可变的

*   对象

*   面向对象编程

*   操作数

*   运算符

*   包

*   参数

*   替换字段

*   哨兵变量

*   序列

*   集合

*   切片

*   蛇形命名法

*   语句

*   字符串

*   字符串格式化

*   字符串字面量

*   真除法

*   元组

*   Unicode

*   值（字典的）

*   变量

*   视图对象

*   空白字符

*   基于零的语言

## 复习题

*   Python 中的主要数据类型有哪些？哪些数据类型是序列？哪些数据类型是可变的，哪些是不可变的？

*   描述真除法和地板除法之间的区别。

*   解释变量的动态赋值是什么意思。

*   给出良好的变量名示例，并解释为什么它们是好的。

*   Python 中表达式和语句有什么区别？请举例说明。

*   解释 Python 中引号的用法。

*   什么是 Unicode 字符串？

*   说出 Python 中的五个内置函数，并提供每个函数用法的示例。

*   什么是点号表示法？

*   描述序列的正向索引和反向索引的用法。提供使用字符串和列表切片的示例。

*   说出 Python 中字符串对象的三个方法，并提供每个方法用法的示例。

*   Python 中列表和元组之间有哪些主要相似之处和不同之处？

*   描述使用布尔表达式来评估条件。

*   描述创建字典以及向字典添加新项的步骤。

*   为什么在 Python 中编写路径时通常应避免使用反斜杠？

*   描述如何在 Python 代码中实现分支。

*   Python 中的复合语句是什么？

*   描述 Python 中的两种主要循环结构。

*   可以使用哪些方法将一行长代码拆分为多行以提高可读性？

*   为什么应该在脚本中添加注释？

# 第 5 章 使用 Python 进行地理处理

## 5.1 引言

本章介绍 `ArcPy` 包，它实现了 `ArcGIS Pro` 与 Python 的紧密集成。`ArcPy` 包含许多模块、类和函数，使得在 Python 脚本中使用 `ArcGIS Pro` 的所有地理处理工具成为可能。本章概述 `ArcPy` 的功能，重点介绍地理处理工具的使用。它还涵盖与运行地理处理工具相关的附加非工具函数，包括建立环境、设置数据路径和管理许可。后续章节将介绍 `ArcPy` 中的其他功能。

## 5.2 使用 ArcPy 包

`ArcGIS Pro` 的地理处理功能可以通过 `ArcPy` 包在 Python 中访问。Python 中的包是模块和其他元素的集合，用于扩展 Python 的功能。包的工作方式类似于模块，但包包含多个模块以及函数和类。


 
ArcPy 在 ArcGIS Desktop 10 版本中引入，目标是让 Python 脚本编写更加简单和强大。在 ArcGIS Desktop 10.*x* 之前，ArcGIS 的地理处理功能在 Python 中是通过 `arcgisscripting` 模块来访问的。为早期版本 ArcGIS Desktop 编写的脚本通常使用这个模块。本书的重点是 ArcPy，较旧的模块不在本书中介绍。虽然 `arcgisscripting` 在 ArcGIS Pro 中仍然受支持，但不鼓励使用。

ArcPy 按照模块、函数和类进行组织，以下各节将对其进行介绍。

## 5.3 导入 ArcPy

使用 ArcPy 首先要导入这个包。因此，一个典型的地理处理脚本以如下代码行开头：

```
import arcpy
```

一旦导入 ArcPy，你就可以运行 ArcGIS Pro 安装的工具箱中的所有地理处理工具。

ArcPy 包含多个模块，包括用于处理数据的模块（`arcpy.da`）、地图脚本模块（`arcpy.mp`）、图像分析与解译模块（`arcpy.ia`），以及地图代数与栅格分析模块（`arcpy.sa`）。导入 ArcPy 后，你就可以开始使用它的模块、函数和类了。

在脚本中导入 ArcPy 不仅会暴露 ArcPy 的功能，还会执行两项重要的检查：ArcPy 的可用性和许可的可用性。首先，它会确定 ArcPy 是否确实可用，这需要 ArcPy 已安装，并且用于运行脚本的 Python 编辑器已配置为使用 ArcPy。ArcPy 是作为 ArcGIS Pro 安装的一部分进行安装的，ArcPy 包是默认 `arcgispro-py3` 环境的一部分。因此，如果你的计算机上安装了 ArcGIS Pro，那么你也有 ArcPy。当你使用 IDLE 编写代码时，如果你使用的是作为 ArcGIS Pro 安装一部分安装的 IDLE 版本，ArcPy 是可用的。其他 IDE（例如 PyCharm）的默认安装需要额外的步骤才能使 ArcPy 可用。如果 ArcPy 不可用，代码行 `import arcpy` 将生成以下错误消息：

```
ImportError: No module named arcpy
```

当 ArcPy 可用时，第二项检查是是否有可用的许可。重要的是要认识到 ArcPy 是 ArcGIS Pro 的一部分，因此需要许可。Python 本身是开源软件，许多其他 Python 包也是如此。这意味着该软件可以自由分发。另一方面，ArcPy 不是开源的，因此有必要检查是否有可用的许可。如果 ArcPy 已安装但没有可用的许可，代码行 `import arcpy` 将生成以下错误消息：

```
RuntimeError: NotInitialized
```

在 ArcGIS Pro 的 Python 窗口中编写代码时，你不需要导入 ArcPy 或检查许可。因为你是在 ArcGIS Pro 应用程序内部运行代码，所以 ArcPy 的可用性和许可是隐含的。任何在 ArcGIS Pro 外部运行的 Python 脚本——例如，使用 IDLE 或 PyCharm——必须使用 `import arcpy`。

## 5.4 设置工作空间

通常，脚本中的首要任务之一是设置当前工作空间。工作空间为你将要处理的文件提供默认位置，例如地理处理工具的输入和输出。例如，以下是将当前工作空间设置为 `C:\Data` 的方法：

```
import arcpy
arcpy.env.workspace = "C:/Data"
```

请注意，路径是一个字符串变量。

独立的 Python 脚本也有一个当前工作目录，默认情况下是脚本的位置。你可以使用 `os.getcwd()` 获取当前工作目录，并可以使用 `os.chdir()` 更改它。然而，这些选项不足以处理地理空间数据集，因为并非 ArcGIS Pro 中的所有有效工作空间都能被 Windows 操作系统识别。因此，地理处理脚本中的工作空间应该使用 `arcpy.env.workspace` 来设置。

工作空间是多个环境之一，这些环境作为 ArcPy 的 `env` 类的属性暴露出来。第 5.9 节将更详细地解释类。这些属性可以检索当前值或设置值。在前面的代码中，`env` 是一个类，`workspace` 是这个类的属性。在 ArcPy 中使用类时，语法为

```
arcpy.<class>.<property>
```

你将在本章后面看到更多这种语法的示例。

另一种选择是仅导入 `env` 类。你可以使用 `from import` 语句仅导入模块或包的一部分。以下代码仅导入 `env` 类。导入该类后，你可以将访问环境属性的方式从 `arcpy.env` 简化为 `env`。

```
from arcpy import env
env.workspace = "C:/Data"
```

虽然这种方法很常见，但它并没有节省多少输入。因此，建议使用 `arcpy.env.workspace` 而不是 `from arcpy import env` 后跟 `env.workspace`。

你可以通过使用 `from import as` 语句为模块或模块的一部分指定自定义名称，从而进一步控制导入，如下所示：

```
from arcpy import env as myenv
myenv.workspace = "C:/Data"
```

虽然使用自定义名称不会缩短代码长度，但可以使代码更易读。

`from <module> import <class> as *` 语句更进一步。在这种情况下，模块的内容直接导入到命名空间中，这意味着你不再需要为内容添加前缀或使用模块名称。

```
from arcpy import env as *
workspace = "C:/Data"
```

Python 中的命名空间是一个确保所有名称都是唯一的且可以无冲突使用的系统。简单来说，命名空间是脚本中使用的名称的集合。当你使用 `from <module> import *` 或 `from <module> import <class> as *` 时，你是将所有名称直接导入到当前命名空间中。

## 5.5 使用地理处理工具

ArcPy 让你可以访问 ArcGIS Pro 中的所有地理处理工具。在 Python 中，地理处理工具通过名称来引用。这个名称与工具标签不完全对应，工具标签是工具在 ArcGIS Pro 中的显示方式。工具名称通常与工具标签相同，但不包含空格。例如，数据管理工具箱中的"添加字段"工具在 ArcPy 中的名称是 `AddField`。

除了使用工具名称外，引用工具还需要工具箱别名。这是因为不同工具箱中的多个工具可以共享相同的名称。例如，有多个裁剪工具：分析工具箱中的一个（即裁剪）和数据管理工具箱中的一个（即裁剪栅格，但在 ArcPy 中的名称是 `Clip`）。工具箱别名与工具箱的名称或标签都不相同——它通常是缩写版本。例如，数据管理工具箱的别名是"management"。

分析工具箱中的裁剪工具引用为 `Clip_analysis()`。工具集的名称（即本例中的提取）不被引用。另一方面，数据管理工具箱中的裁剪栅格工具引用为 `Clip_management()`。

Python 代码行中的工具可以通过两种方式访问。使用工具最简单的方法是调用其对应的函数。所有地理处理工具在 ArcPy 中都可作为函数使用。Python 中的函数是执行特定任务的定义好的功能片段；因此，ArcGIS Pro 中的每个地理处理工具在 ArcPy 中都是一个函数是合理的。通过函数调用工具的语法为


 
 ```
arcpy.<toolname_toolboxalias>(<parameters>)
```

例如，以下代码运行了裁剪（Clip）工具：

```
import arcpy
arcpy.env.workspace = "C:/Data"
arcpy.Clip_analysis("streams.shp", "study.shp", "result.shp")
```

工具也可以通过使用与工具箱别名名称匹配的模块来调用。访问工具的另一种方式是首先将工具箱作为模块调用，然后将工具作为该模块的函数调用，最后传入工具的参数。其语法为

```
arcpy.<toolboxalias>.<toolname>(<parameters>)
```

以下是运行裁剪（Clip）工具的示例：

```
import arcpy
arcpy.env.workspace = "C:/Data"
arcpy.analysis.Clip("streams.shp", "study.shp", "result.shp")
```

两种方法都是正确的；使用哪种方法取决于个人偏好和编码习惯。

关于 Python 语法，有几点快速提醒：

* Python 区分大小写，因此 `Clip` 是正确的，但 `clip` 不行。当你使用 `clip_analysis` 时，会收到错误消息，因为找不到该函数：`AttributeError: module 'arcpy' has no attribute 'clip_analysis'`。

* 代码行中空格或空白的使用对执行没有影响。例如，`workspace="C:/Data"` 与 `workspace = "C:/Data"` 是相同的。建议使用空白来提高可读性，但不是必需的。但是，不要在模块、函数、类、方法和属性之间包含空格。例如，`env.workspace` 是正确的，但 `env. workspace`（中间有空格）不行。此外，不要在函数及其参数之间包含空格，因此 `<toolname>(<parameters>)` 是正确的，但 `<toolname> (<parameters>)` 不行。

* Python 中的引号始终是直的，不是倾斜或卷曲的，因此请使用 `" "` 而不是 `"" ""`。在 Python 编辑器中输入代码时，正确的引号样式会自动输入。但是，从其他应用程序（如 Microsoft Word 文档或 PDF 文件）复制代码时，可能会出现不正确的引号。

运行地理处理工具的一个关键方面是为参数获取正确的语法。每个地理处理工具都有参数，包括必需参数和可选参数，这些参数为工具提供运行所需的信息。常见参数包括输入数据集、输出数据集和控制工具运行的关键字。参数本身具有属性，例如：

* `Name:` 每个工具参数的唯一名称

* `Type:` 期望的数据类型，例如要素类、整数、字符串或栅格

* `Direction:` 参数定义的是输入值还是输出值

* `Required:` 参数是必须提供值还是可选的

ArcGIS Pro 中每个工具的文档有助于描述其参数和属性。一旦提供了有效的参数集，工具就可以运行了。大多数参数都指定为字符串。字符串由标识参数值的文本组成，例如数据集的路径或关键字。

裁剪（Clip）工具的文档（部分如下图所示）描述了其参数。

![裁剪（Clip）工具的图表，显示参数、说明和数据类型。](img/ch05_fig001.jpg)

<details id="14"><summary>说明</summary>

| 名称 | 说明 | 数据类型 |
| --- | --- | --- |
| in_features | 将被裁剪的要素。 | 要素图层；场景图层；文件；建筑场景图层 |
| clip_features | 用于裁剪输入要素的要素。 | 要素图层 |
| out_feature_class | 将要创建的数据集。 | 要素类；文件 |
| cluster_tolerance（可选） | 分隔所有要素坐标的最小距离，以及坐标可以在 x 或 y（或两者）方向上移动的距离。对于坐标精度较低的数据，将该值设置得较高；对于精度极高的数据，将该值设置得较低。注意：更改此参数的值可能导致失败或意外结果。建议不要修改此参数。它已从工具对话框的视图中移除。默认情况下，使用输入要素类的空间参考 x,y 容差属性。 | 线性单位 |

</details>

裁剪（Clip）工具有四个参数，最后一个参数（`cluster_tolerance`）是可选的。裁剪（Clip）工具的语法为

```
Clip(in_features, clip_features, out_feature_class,
     {cluster_tolerance})
```

裁剪（Clip）工具的名称后面跟着括号中的工具参数。参数之间用逗号分隔。可选参数用大括号 `{ }` 括起来。参数之间使用单个空格，但这只是为了提高可读性，不是必需的。

地理处理工具的语法通常遵循相同的一般模式，如下：

* 必需参数在前，可选参数在后。此顺序反映了 ArcGIS Pro 中地理处理框架工具的一般设计。

* 输入数据集通常是第一个或前几个参数，如果存在输出数据集，则紧随其后。接下来是其他必需参数，最后是可选参数。此顺序并不总是完全遵循，尤其是对于具有许多参数的工具。

* 输入数据集的参数名称以 `in_` 为前缀（例如 `in_data`、`in_features`、`in_table`、`in_workspace`），输出数据集的参数名称以 `out_` 为前缀（例如 `out_data`、`out_features`、`out_table`）。

将必需参数列在前面，使得在不需要可选参数时可以轻松省略它们。然而，有时某些可选参数必须设置。由于参数必须按照工具语法中列出的顺序指定，这意味着某些可选参数可能需要跳过。

例如，考虑缓冲区（Buffer）工具的语法：

```
Buffer(in_features, out_feature_class, 
       buffer_distance_or_field, {line_side}, 
       {line_end_type}, {dissolve_option}, {dissolve_field},
       {method})
```

缓冲区（Buffer）工具的代码示例如下：

```
import arcpy
arcpy.env.workspace = "C:/Data/study.gdb"
arcpy.Buffer_analysis("roads", "buffer", "100 METERS")
```

使用此示例，如何指定可选的 `dissolve_option` 参数并跳过其他跟随在必需参数之后的可选参数？指定此参数可以通过不同的方式实现，如下：

* 通过使用空字符串（`""`）、井号（`"#'`）或值 `None` 来设置可选参数

* 通过名称指定必须设置的参数，跳过所有其他参数

缓冲区（Buffer）工具有三个必需参数和五个可选参数。要指定融合选项（例如 `LIST`）和用于此融合的字段（例如 `CODE`），必须跳过两个可选参数。这可以通过几种方式完成：

```
arcpy.Buffer_analysis("roads", "buffer", "100 METERS", "", "", 
                      "LIST", "CODE")
```

```
arcpy.Buffer_analysis("roads", "buffer", "100 METERS", "#", "#", 
                      "LIST", "CODE")
```

```
arcpy.Buffer_analysis("roads", "buffer", "100 METERS", None, None, 
                      "LIST", "CODE")
```

```
arcpy.Buffer_analysis("roads", "buffer", "100 METERS", 
                      dissolve_option="LIST", dissolve_field="CODE")
```

在这四种情况下，可选参数 `line_side` 和 `line_end_type` 都保留为其默认值。


 
 `None` 的使用值得简要讨论。`None` 是 Python 关键字，用于定义空值或根本没有值。它与空字符串不同，但在设置工具参数的上下文中具有相同的效果。`None` 在 Python 中是它自己的数据类型——即 `NoneType`。这个关键字首字母大写，因此使用 `none` 是错误的，会产生错误。它也与使用相同字符的字符串不同，使用 `"none"`、`"None"` 或 `"NONE"` 同样会产生错误。这些相似的词可能会导致混淆，因为某些地理处理工具的参数值使用 `NONE` 作为选项之一。因此，在不同的情况下，参数的值可以设置为 `<parameter_name>="NONE"`。在这个例子中，`NONE` 是一个字符串，与 Python 关键字 `None` 不同。因此，当你在工具文档的代码示例中看到 `"NONE"` 时，参数被设置为这个字符串，这对该工具具有特定的含义。这并不意味着参数被设置为空值。

到目前为止的示例中，工具的参数使用实际的文件名（例如，`roads`）。因此，文件名是硬编码的。也就是说，参数没有设置为变量，而是直接使用值。虽然这种语法正确且工作正常，但使用变量代替硬编码值通常能使代码更灵活。首先，你必须创建变量并为其赋值。然后你可以将变量用于参数。这些变量在函数调用时传递给工具。例如，对于 Clip 工具，代码如下所示：

```
import arcpy
arcpy.env.workspace = "C:/Data"
infc = "streams.shp"
clipfc = "study.shp"
outfc = "result.shp"
arcpy.Clip_analysis(infc, clipfc, outfc)
```

请注意，变量名不需要与工具语法中的参数名相同。例如，在 Clip 工具的语法中，输入要素的参数名是 `in_features`，而脚本使用 `infc` 作为变量。你基本上可以使用任何有效的变量名，但良好的实践是给变量起有意义的名称。

在这个示例脚本中，数据集的名称仍然硬编码在脚本本身中，但不在调用 Clip 工具的具体代码行中。下一步合乎逻辑的步骤是让变量的值由用户、另一个脚本或工具提供，这意味着文件名不再出现在脚本中。例如，以下代码运行 Copy 工具，输入和输出要素类通过使用 `arcpy.GetParameterAsText()` 函数从用户输入获取：

```
import arcpy
infc = arcpy.GetParameterAsText(0)
outfc = arcpy.GetParameterAsText(1)
arcpy.Copy_management(infc, outfc)
```

基于用户输入设置工具参数通常用于脚本工具。以这种方式使用变量可以给你更大的灵活性，并使你的大部分代码可重用。

关于 Python 中的变量名，这里有一些快速提醒。变量名可以由任何有效的字符组合组成。然而，建议采用一致的编码风格。例如，Python 代码风格指南建议使用全部小写字符，并且仅在提高可读性时使用下划线——例如，`my_clip` 或 `clip_result`。变量名也应保持简短（但有意义的），以减少输入需求和相关的拼写错误——例如，使用 `clipfc` 而不是 `clipfeatureclass`。

## 5.6 使用 `Result` 对象

ArcPy 将工具的输出作为 `Result` 对象返回。当工具的输出是新的或更新的要素类时，`Result` 对象包含数据集的路径。然而，对于其他工具，`Result` 对象可以包含字符串、数字或布尔值。`Result` 对象的优点之一是你可以跟踪有关工具运行的信息。这不仅包括输出，还包括消息和参数。

例如，在以下代码中，运行了一个地理处理工具，输出作为 `Result` 对象返回：

```
import arcpy
arcpy.env.workspace = "C:/Data"
mycount = arcpy.GetCount_management("streams.shp")
print(mycount)
```

这段代码显示 `Result` 对象的字符串表示——例如：

```
3153
```

当工具的输出包含要素类时，`Result` 对象包含数据集的路径。例如，以下代码运行 Clip 工具：

```
import arcpy
arcpy.env.workspace = "C:/Data"
myresult = arcpy.Clip_analysis("streams.shp", "study.shp", 
                               "result.shp")
print(myresult)
```

运行代码会显示输出数据集路径的字符串表示：

```
C:/Data/result.shp
```

`Result` 对象可以用作另一个函数的输入。例如，在以下代码中，使用 Buffer 工具对要素类进行缓冲。输出多边形要素类作为对象返回，该对象用作 Get Count 工具的输入，如下所示：

```
import arcpy
arcpy.env.workspace = "C:/Data/study.gdb"
buffer = arcpy.Buffer_analysis("str", "str_buf", "100 METERS")
count = arcpy.GetCount_management(buffer)
print(count)
```

你可能已经猜到接下来要说什么。你可以创建一系列地理处理操作，与 ModelBuilder 中相同，并且只有最终期望的输出返回给调用脚本的应用程序。

`Result` 对象还具有属性和方法，如下所示，而 5.12 节涵盖了与消息相关的方法。

虽然许多工具只有一个输出，但有些工具有多个输出。`Result` 对象的 `getOutput()` 方法可以使用索引号获取特定的输出，如下所示：

```
count = arcpy.GetCount_management(buffer).getOutput(0)
```

输出也是索引的，因此你也可以直接使用索引号获取特定的结果：

```
count = arcpy.GetCount_management(buffer)[0]
```

## 5.7 使用工具箱

当 ArcPy 导入 Python 时，所有系统工具箱都可用。当创建自定义工具并存储在自定义工具箱中时，这些工具只有在导入自定义工具箱后才能在 Python 中访问。因此，即使自定义工具箱已添加到 ArcGIS Pro 的项目中，Python 在导入之前并不知道这个工具箱。导入使用 `arcpy.ImportToolbox()` 函数完成。以下代码说明了如何导入工具箱：

```
import arcpy
arcpy.ImportToolbox("C:/Data/sampletools.atbx")
```

请注意，`ImportToolbox()` 函数引用磁盘上的实际文件——即工具箱（`.atbx`）文件，而不是工具箱的名称。

导入工具箱后，在 Python 中访问工具的语法是：

```
arcpy.<toolname>_<toolboxalias>
```

此语法与从系统工具箱访问工具相同。ArcPy 依赖工具箱别名来访问和运行正确的工具。系统工具箱具有定义良好的别名，但自定义工具箱可能并非如此。工具箱的别名不同于名称（即 `.atbx` 文件的文件名）和标签（即工具箱的显示名称）。虽然工具箱默认会被赋予一个别名（例如，`NewToolbox`），但良好的实践是始终定义自定义工具箱别名，以及工具名称和标签。然而，如果未定义工具箱别名，可以将临时别名设置为 `ImportToolbox()` 函数的第二个参数，如下所示：

```
arcpy.ImportToolbox("sampletools.atbx", mytools)
```

设置别名后，可以使用 Python 访问工具箱中的工具。例如，如果 `sampletools.atbx` 文件包含一个名为 `MyModel` 的工具，访问此工具的语法是：

```
arcpy.MyModel_mytools(<parameters>)
```

或者 alternatively：


 
 ```
arcpy.mytools.MyModel(<parameters>)
```

`ImportToolbox()` 函数还可以从互联网或本地服务器添加地理处理服务——例如，使用 ArcGIS Server 连接（`.ags`）文件。

尽管 ArcPy 提供了对 ArcGIS Pro 中所有地理处理工具的访问，但可用的工具取决于许可级别（Basic、Standard 或 Advanced）以及是否有任何扩展模块可用。此外，还可以安装自定义工具箱，从而添加新工具。

一旦确定了某个工具，可以使用 Python 内置的 `help()` 函数来访问该工具的语法。例如，以下代码打印 Clip 工具的语法：

```
print(help(arcpy.Clip_analysis))
```

虽然直接从 Python 内部访问语法很有帮助，但建议查看工具的在线帮助，因为帮助提供了工具及其参数的说明，以及 Python 代码示例。

## 5.8 使用函数

Python 中的函数执行特定任务。ArcGIS Pro 中几乎所有的地理处理工具都以函数形式提供在 ArcPy 中。此外，ArcPy 还提供了几个不属于工具的函数。函数可以列出数据集、检索数据集的属性、检查数据是否存在、验证数据集名称，以及执行许多其他有用的任务。这些函数专为 Python 工作流设计，因此仅在 ArcPy 中可用，而不作为 ArcGIS Pro 中的工具。这些函数有时被称为**非工具函数**。总而言之，ArcGIS Pro 中几乎所有的地理处理工具都是 ArcPy 中的函数，但并非所有 ArcPy 函数都是 ArcGIS Pro 中的地理处理工具。

函数的一般形式与工具类似。函数具有参数（也称为参数），这些参数可以是必需的或可选的。函数返回值。这些值可以是数据集的路径、字符串、数字、布尔值或地理处理对象。

ArcPy 中函数的语法与工具相同：

```
arcpy.<functionname>(<arguments>)
```

例如，以下代码确定数据集是否存在，然后打印 `True` 或 `False`：

```
import arcpy
print(arcpy.Exists("C:/Data/streams.shp"))
```

`arcpy.Exists()` 函数返回一个布尔值。其他函数返回其他类型的值，包括字符串和数字。

ArcPy 函数可以分为以下几类：

* ArcGIS Online/Portal
* 游标（Cursor）
* 数据存储（Data store）
* 描述数据（Describing data）
* 环境（Environment）
* 字段（Field）
* 常规（General）
* 常规数据（General data）
* 地理数据库管理（Geodatabase administration）
* 几何（Geometry）
* 许可和安装（Licensing and installation）
* 列出数据（Listing data）
* 日志记录（Logging）
* 消息和错误处理（Message and error handling）
* 参数（Parameter）
* 进度对话框（Progress dialog）
* 发布（Publishing）
* 栅格（Raster）
* 空间参考和变换（Spatial reference and transformation）
* 工具和工具箱（Tool and toolbox）

这些类别主要是为了对函数进行逻辑组织而创建的，但这些类别的名称不会出现在 Python 语法中。与工具不同，这些函数总是直接调用，而不引用类别。ArcGIS Pro 帮助提供了 ArcPy 函数的完整列表以及每个函数的详细说明。后续章节将重新讨论其中几个函数。

从技术上讲，几乎所有的地理处理工具都是 ArcPy 中的函数，它们像任何其他 Python 函数一样被访问。为了避免混淆，ArcPy 函数被分为**工具函数**和**非工具函数**，两者之间有几个重要区别：

* 文档位于 ArcGIS Pro 帮助的不同部分。工具在"工具参考"（Tool Reference）下记录。文档也可以在 ArcGIS Pro 中运行工具时从工具对话框获取。非工具函数仅在 ArcPy 文档中记录，位于 ArcGIS Pro 帮助页面的 Python 选项卡下。
* 工具按许可级别（Basic、Standard 和 Advanced）和扩展模块（3D Analyst、Network Analyst、Spatial Analyst 等）进行许可。工具参考指明了每个工具所需的许可级别。另一方面，非工具函数不单独许可。所有 ArcPy 非工具函数都可以在 ArcPy 中使用，与许可级别无关。
* 工具产生地理处理消息，可以通过各种函数访问。非工具函数不产生这些消息。
* 调用工具需要使用工具箱别名或模块名称，而非工具函数则不需要。

后续章节将探讨许多这些非工具函数。

## 5.9 使用类作为工具参数

许多工具参数都很直接——例如，要素类、字段名称和数值。它们相对容易处理，通常可以使用简单的字符串值来指定。然而，有些工具参数更为复杂——例如，使用坐标系统作为参数，或在使用栅格数据时使用重分类表。这是类发挥作用的一种场景。ArcPy 类通常用作工具参数的快捷方式，否则这些参数会有更复杂的等价形式。类可以用来创建对象，一旦对象创建，就可以使用其属性和方法。

考虑本章前面使用的 ArcPy `env` 类的例子。环境作为 `env` 类的属性公开。例如，`workspace` 是 `env` 类的一个属性，因此语法变为 `env.workspace`。

在 ArcPy 中设置类属性的语法是：

```
arcpy.<classname>.<property> = <value>
```

如前所述，设置当前工作空间的代码如下：

```
import arcpy
arcpy.env.workspace = "C:/Data"
```

另一个经常使用的 ArcPy 类是 `SpatialReference` 类。这个类有几个属性，包括坐标系统参数。然而，要使用这些属性，必须首先实例化该类，这意味着需要创建一个对象。类就像对象的蓝图，你可以使用类的实例基于蓝图创建对象。创建类新实例的语法是：

```
arcpy.<classname>(parameters)
```

例如，创建 `arcpy.SpatialReference` 类新实例的代码如下：

```
import arcpy
prjfile = "C:/Data/myprojection.prj"
spatialref = arcpy.SpatialReference(prjfile)
```

在这个例子中，`SpatialReference` 是通过读取现有投影（`.prj`）文件创建名为 `spatialref` 的 `SpatialReference` 对象的类。实际的 `.prj` 文件已经存在于磁盘上，用于创建对象或类的实例。在这个例子中，`SpatialReference` 是 ArcPy 类的名称，只有一种正确的写法。另一方面，变量名 `spatialref` 是由脚本作者选择的，可以使用任何其他有意义的名称——例如，`sr` 或 `my_spref`。

一旦对象创建，就可以使用对象的属性。例如，对于 `SpatialReference` 类，可以使用定义空间参考文件的任何特定参数，如坐标系统参数、容差和域。例如，以下代码基于现有的 `.prj` 文件创建空间参考对象，然后使用 `name` 属性获取空间参考的名称，如下所示：

```
import arcpy
prjfile = "C:/Data/streams.prj"
spatialref = arcpy.SpatialReference(prjfile)
print(spatialref.name)
```


 
运行代码会打印空间参考的名称，例如：

```
NAD_1983_StatePlane_Florida_East_FIPS_0901_Feet
```

类通常用于避免使用冗长复杂的字符串。一个很好的例子是使用类来处理复杂的工具参数。大多数工具参数使用简单的字符串定义，包括数据集名称、路径、关键字、字段名称等。然而，有些参数难以用简单字符串定义，因为这些参数需要更多的属性。例如，考虑要素类的坐标系统。对于 shapefile，它存储在 `.prj` 文件中——一种扩展名为 `.prj` 的普通文本文件。在记事本中打开 `.prj` 文件，内容如下图所示。

![记事本中的 .prj 文件](img/ch05_fig002.jpg)

处理这种类型的字符串可能有些繁琐。如果能够简单地使用坐标系统的名称或引用包含字符串值的 `.prj` 文件，将会方便得多。使用 `SpatialReference` 类就是完成此任务的方法。

例如，可以创建 `SpatialReference` 对象并将其用于定义新要素类的输出坐标系统。新要素类使用"创建要素类"工具创建。该工具的语法如下：

```
CreateFeatureclass(out_path, out_name, {geometry_type}, 
                   {template}, {has_m}, {has_z}, 
                   {spatial_reference}, {config_keyword}, 
                   {spatial_grid_1}, {spatial_grid_2}, 
                   {spatial_grid_3}, {out_alias}, {oid_type})
```

以下代码创建空间参考对象，并将其用于定义新（空）要素类的输出坐标系统：

```
import arcpy
out_path = "C:/Data"
out_name = "lines.shp"
prjfile = "C:/Data/streams.prj"
spatialref = arcpy.SpatialReference(prjfile)
arcpy.CreateFeatureclass_management(out_path, out_name, 
                                    "POLYLINE", "", "", "", 
                                    spatialref)
```

使用 `SpatialReference` 对象比直接处理 `.prj` 文件中包含的实际字符串值要容易得多。

## 5.10 处理坐标系统

上一节使用现有的 `.prj` 文件来创建 `SpatialReference` 对象。这种方法对于 shapefile 来说有些独特，因为 shapefile 将坐标系统存储在单独的文件中。例如，名为 rivers 的 shapefile 由多个文件组成，其中之一就是 `rivers.prj`。其他空间数据格式不会将空间参考信息存储在单独的文件中，因此需要另一种方法。

第一种替代方法是使用 `arcpy.Describe()` 或 `arcpy.da.Describe()` 函数。这种方法可用于确定任何数据集的空间参考信息，包括要素类、栅格数据集、TIN 等。这些函数的详细使用方法在第 6 章中介绍。

第二种替代方法是使用坐标系统的名称。例如，使用前面示例中的名称的代码如下：

```
sr = arcpy.SpatialReference("NAD 1983 StatePlane Texas Central FIPS 
                            4203 (US Feet)")
```

用作 `SpatialReference` 类输入参数的投影名称与 `name` 属性并不相同，这可能会造成混淆。考虑以下示例：

```
import arcpy
sr = arcpy.SpatialReference("Hawaii Albers Equal Area Conic")
print(sr.name)
```

结果是

```
Hawaii_Albers_Equal_Area_Conic
```

投影名称中的空格在 `name` 属性中被替换为下划线（`_`）。这是最常见的差异，但有些坐标系统还有其他差异。考虑以下示例：

```
import arcpy
sr = arcpy.SpatialReference("NAD 1983 HARN Florida GDL Albers 
                            (Meters)")
print(sr.name)
```

`name` 属性不包含单位：

```
NAD_1983_HARN_Florida_GDL_Albers
```

另一个常见问题是替代书写风格的使用。例如，投影名称 "UTM Zone 10N NAD1983" 会产生错误，因为唯一认可的名称是 "NAD 1983 UTM Zone 10N"，尽管这两种风格在典型的元数据文档中都有使用。这些细微的差异使得使用投影名称容易出错。为了克服其中一些挑战，可以使用 `arcpy.ListSpatialReferences()` 函数来搜索正确的投影名称，如本节末尾所述。

第三种替代方法是使用工厂代码而不是名称。此代码也称为 well-known ID（WKID）。前面示例中使用的相同坐标系统的代码为

```
sr = arcpy.SpatialReference(2277)
```

为了说明其工作原理，以下示例使用坐标系统的 WKID，然后打印名称以确认，无论该坐标系统是投影坐标系统还是地理坐标系统，以及其线性单位是什么。代码如下：

```
import arcpy
sr = arcpy.SpatialReference(2277)
print(sr.name)
print(sr.type)
print(sr.linearUnitName)
```

结果如下：

```
NAD_1983_StatePlane_Texas_Central_FIPS_4203_Feet
Projected
Foot_US
```

尽管最初记住坐标系统的唯一 ID 号码似乎有违直觉，但在许多 GIS 工作流中，你最终只会使用少数几种独特的坐标系统。掌握这些 WKID 值将会非常方便，并使你的代码比使用完整名称时简洁得多。

除了手动查找坐标系统的 WKID 值外，还可以使用 `SpatialReference` 类的 `factoryCode` 属性，如下所示：

```
import arcpy	
prjfile = "C:/Data/bike_routes.prj"
sr= arcpy.SpatialReference(prjfile)
print(sr.factoryCode)
```

此代码打印 WKID 值：

```
2277
```

最后，你可以使用 well-known text 字符串（即 WKT 文件）来创建 `SpatialReference` 对象。这种格式最初由开放地理空间联盟（OGC）开发。WKT 文件在开源地理空间社区中广泛使用，因此它允许你在开源软件和 ArcPy 之间交换坐标系统信息。`SpatialReference` 类的文档中提供了代码示例。

为了方便识别正确的空间参考名称，可以使用 `ListSpatialReferences()` 函数搜索所有有效名称。该函数的一般语法为

```
arcpy.ListSpatialReferences({wild_card}, {spatial_reference_type})
```

通配符允许按名称搜索，而空间参考类型则按类型过滤结果——即 `GCS` 表示地理坐标系统，`PCS` 表示投影坐标系统。例如，以下代码打印名称中包含 Hawaii 且为投影的所有空间参考名称：

```
import arcpy
srs_hawaii = arcpy.ListSpatialReferences("*Hawaii*", "PCS")
for sr in srs_hawaii:
    print(sr)
```

结果打印了夏威夷的几十种坐标系统的名称。结果的第一行如下：

```
Projected Coordinate Systems/Continental/North America/Hawaii Albers Equal Area Conic
```

关于每个空间参考的限定信息包含在内，以正斜杠分隔。这种结构反映了你在 ArcGIS Pro 中导航到特定空间参考的方式。


 
为了缩小搜索范围，你可以创建多个列表，并确定两者共有的元素。这可以通过集合（set）轻松实现，因为集合提供了更多的操作选项。例如，以下代码打印出佛罗里达州所有使用州平面坐标系（`SPCS`）且单位为英尺的空间参考名称：

```
import arcpy
srs_fl = arcpy.ListSpatialReferences("*Florida*")
srs_sp = arcpy.ListSpatialReferences("*State Plane*")
srs_ft = arcpy.ListSpatialReferences("*Feet*")
srs = set(srs_fl) & set(srs_sp) & set(srs_ft)
for sr in srs:
    print(sr)
```

该脚本创建了三个列表，每个列表使用不同的通配符。这些列表被转换为集合，并使用按位与运算符（`&`）获取三个集合共有的元素。

一旦确定了正确的空间参考名称，就可以将其作为`SpatialReference`类的参数使用。

处理空间参考信息是大多数地理处理脚本的关键方面。因此，对于常用的数据集，将精确的名称或工厂代码随时准备好是非常有用的。

## 5.11 使用环境

环境本质上是影响工具运行方式的隐藏参数。你已经了解了如何在 Python 中使用`env`类设置环境。本节将更详细地介绍这些设置，因为环境是控制地理处理工作流的基础。

环境作为`env`类的属性公开。这些属性可以检索当前值或进行设置。每个属性都有名称和标签。标签显示在 ArcGIS Pro 的"环境"对话框中，但 Python 只使用名称。从环境类访问属性的语法为：

```
arcpy.env.<property>
```

例如，要设置当前工作空间，请使用以下代码：

```
import arcpy
arcpy.env.workspace = "C:/Data"
```

`env`类还有许多其他属性。完整列表可以在 ArcPy 文档中找到。一些重要的属性包括范围、输出坐标系、临时工作空间和 XY 域。某些属性特定于要素类或栅格数据集。例如，像元大小、压缩和掩膜仅用于栅格数据集。以下代码将像元大小设置为 30：

```
import arcpy
arcpy.env.cellSize = 30
```

此代码意味着任何由地理处理工具创建的输出栅格都将使用 30 的像元大小，无论输入栅格的像元大小如何。单位由输出的坐标系统设置，这是另一个环境。

`env`类的属性不仅可以为运行地理处理工具指定环境，还可以用于检索其当前值。例如，以下代码检索 XY 容差的当前设置：

```
import arcpy
print(arcpy.env.XYT hemorragTolerance)
```

运行代码会打印 XY 容差参数的当前值。除非之前已设置该值，否则将打印默认值`None`。

要查看`env`类的所有属性的完整列表，请使用`dir()`函数，如下所示：

```
import arcpy
print(dir(arcpy.env))
```

结果为

```
['MDomain', 'MResolution', 'MTolerance', ...]
```

还有一个特别重要的环境。你可能还记得在第 3 章中，地理处理选项包括允许地理处理工具覆盖现有数据集的选项。在 ArcGIS Pro 中，此选项不是"环境"对话框的一部分，而是项目"选项"对话框中"地理处理"下的单独条目。在 ArcPy 中，覆盖是`env`类的一个属性。此`overwriteOutput`属性的默认值为`False`。以下代码将该值设置为`True`：

```
import arcpy
arcpy.env.overwriteOutput = True
```

在测试代码时，通常在脚本中设置此属性，因为它允许你覆盖同一脚本早期运行的输出，而无需手动删除文件或重命名输出。

## 5.12 处理工具消息

当工具运行时，会生成关于工具成功或失败完成的消息。工具与用户之间的通信通过消息实现。这些消息中的典型信息包括：

- 运行工具开始和结束的准确时间
- 工具运行进度信息（信息消息）
- 运行工具时潜在问题的警告（警告消息）
- 阻止工具完成的任何错误（错误消息）

当从 ArcGIS Pro 中运行工具时，可以通过在工具运行完成后点击工具对话框底部的"查看详细信息"链接来访问这些地理处理消息。下图显示了已完成工具的示例。

![查看详细信息显示缓冲区工具已完成。](img/ch05_fig003.jpg)

当你点击"查看详细信息"时，弹出的对话框包含有关参数和环境的详细信息，以及任何消息、错误或警告。

![工具已完成，无错误或警告。](img/ch05_fig004.jpg)

消息也会显示在"历史记录"窗格中。你可以通过使用已完成工具对话框底部的"打开历史记录"链接，或从"分析"选项卡打开"历史记录"窗格来查看此窗格。工具运行后的典型历史记录如图中示例所示。将鼠标悬停在或点击已运行的工具上，会弹出与工具对话框上的"查看详细信息"链接相同的弹出窗口。

![运行缓冲区工具的历史记录窗格。](img/ch05_fig005.jpg)

当从 ArcGIS Pro 的 Python 窗口运行工具时，如果存在阻止工具成功完成的情况，将打印错误消息。当工具按预期运行时，仅打印对`Result`对象的引用。示例显示了如何使用 Python 窗口运行相同的缓冲区工具。

![已在 Python 窗口中运行的缓冲区工具。](img/ch05_fig006.jpg)

请注意，在示例中，环境包含在代码中 congenitally，但它们也可以在 ArcGIS Pro 应用程序级别设置。

当使用 Python 窗口中的代码运行工具时，工具的执行也会被添加到地理处理历史记录中。然而，除了时间之外，条目是相同的，地理处理历史记录不会显示工具是通过工具对话框还是从 Python 窗口运行的。

![历史记录显示缓冲区工具运行了两次。](img/ch05_fig007.jpg)

当运行独立的 Python 脚本时，不会向地理处理历史记录中添加任何条目。换句话说，在 Python 编辑器中运行的脚本与 ArcGIS Pro 之间不存在直接链接。无论 ArcGIS Pro 是否正在运行，脚本都会运行，并且 ArcGIS Pro 中没有脚本运行和执行工具的记录。

考虑在 IDLE 中作为独立 Python 脚本的相同代码。

![已在 IDLE 中运行的 Python 脚本。](img/ch05_fig008.jpg)

当脚本按预期运行时，唯一发生的情况是 Python Shell 在命令提示符处打开。

![IDLE Shell 打开，但信息很少。](img/ch05_fig009.jpg)

运行脚本的结果信息量不大。缺乏错误消息表明脚本运行成功，但唯一的检查方法是打开 ArcGIS Pro 并检查结果。为了使运行独立脚本更具信息量，你可以从脚本内部获取地理处理消息。你可以打印消息、将其写入文件或查询它们。这可以使用`arcpy.GetMessages()`函数实现。此代码在图中进行了说明。

![获取消息的代码已添加到脚本中。](img/ch05_fig010.jpg)

此代码将地理处理消息打印到交互式解释器，如图所示。

![地理处理消息打印到交互式解释器。](img/ch05_fig011.jpg)


 
处理消息需要更仔细地了解。首先，所有消息都有一个 `severity` 属性。该属性是一个整数，取值为 `0`（信息）、`1`（警告）或 `2`（错误）。表 5.1 更详细地描述了这三个严重级别。

## 表 5.1 消息的严重级别

| 严重级别 | 描述 |
| --- | --- |
| `severity = 0`（信息消息） | 顾名思义，此类消息提供有关工具运行的信息。这包括一般信息，如工具的进度、工具的开始和完成时间，以及有关工具结果的信息。这些消息从不用于指示问题。 |
| `severity = 1`（警告消息） | 警告消息指示可能存在的问题。这可能是工具执行期间可能导致问题的情况，或者结果可能不符合您预期的情况。警告消息不会阻止工具运行，但它们需要检查。 |
| `severity = 2`（错误消息） | 错误消息指示存在阻止工具运行的情况。通常，这意味着一个或多个参数设置无效。 |

警告和错误消息都附带一个六位数的 ID 代码。这些 ID 代码都有文档记录，每个 ID 代码的描述可能有助于识别潜在问题的原因以及如何处理它们。

上次工具运行的消息由 ArcPy 维护，可以使用 `GetMessages()` 函数检索。该函数返回一个包含上次运行工具的所有消息的单个字符串。可以通过提供 `severity` 参数来过滤消息。

检索消息并打印它们的基本语法是

```
print(arcpy.GetMessages())
```

以下是在独立脚本中检索 Clip 工具消息的示例：

```
import arcpy
arcpy.env.workspace = "C:/Data"
infc = "streams.shp"
clipfc = "study.shp"
outfc = "result.shp"
arcpy.Clip_analysis(infc, clipfc, outfc)
print(arcpy.GetMessages())
```

运行代码会产生如下消息列表：

```
Start Time: March-19-24 6:20:51 PM
Analyzing input features...
Dissolving clip features...
Clipping input features...
Succeeded at March-19-24 6:20:51 PM (Elapsed Time: 0.45 seconds)
```

可以使用 `arcpy.GetMessage()` 函数检索单个消息。（注意这与 `GetMessages()` 函数不同）。该函数只有一个参数，即消息的索引号。例如，以下代码仅检索第一条消息：

```
print(arcpy.GetMessage(0))
```

结果是

```
Start Time: March-19-24 6:22:39 PM
```

上次工具运行的消息数量可以使用 `arcpy.GetMessageCount()` 函数获取。该函数对于仅检索最后一条消息特别有用。由于您通常不会提前知道运行工具可能产生多少条消息，因此可以使用消息计数来检索最后一条消息。获取消息计数的代码是

```
arcpy.GetMessageCount()
```

要仅检索最后一条消息，您可以使用以下代码：

```
count = arcpy.GetMessageCount()
print(arcpy.GetMessage(count-1))
```

结果如下：

```
Succeeded at March-19-24 6:24:34 PM (Elapsed Time: 0.11 seconds)
```

除了获取消息数量外，您还可以使用 `arcpy.GetMaxSeverity()` 函数查询消息的最大严重级别，如下所示：

```
print(arcpy.GetMaxSeverity())
```

在前面运行 Clip 工具的示例中，运行该代码将返回值 `0`，因为唯一的消息是信息消息。

尽管 `GetMessage()`、`GetMessageCount()` 和 `GetMaxSeverity()` 函数很有用，但在实践中 `GetMessages()` 函数使用最广泛。消息在工具失败时最为重要，因此 `GetMessages()` 函数通常与错误处理技术结合使用。

到目前为止讨论的函数允许您检索上次运行的工具的消息，因为这些消息由 ArcPy 维护。但是，一旦运行了另一个工具，就无法再检索先前运行的工具的消息。即使在运行多个工具后仍能检索消息，您可以使用 `Result` 对象来检索和解释地理处理工具消息。与运行工具以创建保存到磁盘的新输出文件不同，地理处理操作的结果作为对象返回。例如：

```
import arcpy
arcpy.env.workspace = "C:/Data"
myresult = arcpy.GetCount_management("streams.shp")
```

`Result` 类具有多个属性和方法。`messageCount` 属性返回消息数量，`getMessage()` 返回特定消息。例如，运行以下代码检索消息数量，然后是最后一条消息：

```
import arcpy
arcpy.env.workspace = "C:/Data"
result = arcpy.GetCount_management("streams.shp")
count = result.messageCount
print(result.getMessage(count-1))
```

请注意，语法与使用通用消息函数相似，但并不完全相同。使用 `arcpy.GetMessage()` 时，您是在调用函数；而使用 `<object>.getMessage()` 时，您是在检索对象的属性。与调用消息函数相比，`Result` 类有几个优点，最值得注意的是在运行多个工具后可以维护消息。`Result` 类还有几个额外的属性和方法，包括计算输出数量的选项以及处理地理处理工具特定输出的能力。

## 5.13 处理许可

运行地理处理工具需要 ArcGIS Pro 许可。当然，在 ArcGIS Pro 内部运行工具时 Enumeration 是这样，运行使用这些工具的独立 Python 脚本也是如此。如果许可不可用，工具将失败并返回错误消息。更高级别的许可提供更多工具的访问权限。例如，如果您拥有 Basic 许可并尝试运行需要 Advanced 许可的工具，该工具将无法运行。

来自 ArcGIS Pro 扩展模块（如 3D Analyst 或 Spatial Analyst）的工具需要该扩展模块的额外许可。因此，如果您没有 Spatial Analyst 许可并尝试运行属于 Spatial Analyst 工具箱的工具，该工具将无法运行。例如，在以下代码中，使用栅格数字高程模型（DEM）作为输入调用 Spatial Analyst 模块中的 `Slope` 函数：

```
import arcpy
arcpy.sa.Slope("C:/Data/dem", "DEGREE")
```

如果没有可用的 ArcGIS Spatial Analyst 许可，将生成以下错误：

```
ERROR 000824: The tool is not licensed.
Failed to execute (Slope).
```

在讨论如何使用 Python 处理许可之前，重要的是要考虑 ArcGIS Pro 的许可方式。三种许可类型如下：

* Named User 许可
* Single Use 许可
* Concurrent Use 许可

Named User 许可是 ArcGIS Pro 的默认许可类型。产品类型和扩展模块由管理员分配给组织的成员。您可以在 ArcGIS Pro 中的 Project > Licensing 下查看许可。下图显示了一个典型示例，但产品类型和扩展模块因用户而异。许可通过要求用户登录 ArcGIS Pro 来控制。

![Named User 许可及可用的 Esri 扩展模块。](img/ch05_fig012.jpg)

Single Use 许可仅授权单个用户在一台计算机上使用 ArcGIS Pro。配置此许可后，用户无需登录。这种许可类型在 ArcGIS Pro 中并不常见。


 
并发使用许可允许多个用户从网络中的任何计算机共享访问 ArcGIS Pro。这使得管理员能够管理共享许可池的分配。配置好此许可后，用户无需登录。

使用指定用户许可时（这是 ArcGIS Pro 最常见的许可类型），产品级别和扩展模块由用户账户设置，并且这些会自动从 ArcPy 获得。因此，某些函数（如 `arcpy.CheckOutExtension()` 和 `arcpy.CheckInExtension()`）不起作用，仅在使用并发许可时才需要使用。

在 Python 中运行的每个地理处理工具都会检查以确保其具有适当的许可。为避免脚本因未许可的工具而失败，可以在脚本开头检查许可。可以检查以下六种产品的许可：

* `arcview` (Basic)
* `arceditor` (Standard)
* `arcinfo` (Advanced)
* `engine` (Engine Runtime)
* `enginegeodb` (Engine Geodatabase Update)
* `arcserver` (Server)

产品级别可以通过在导入 ArcPy 之前导入适当的产品模块来设置。例如，要将桌面产品许可级别设置为 ArcGIS Desktop Basic (`arcview`)，脚本应以以下代码开头：

```
import arcview
import arcpy
```

桌面产品级别在导入 ArcPy 后无法设置。如果未显式设置许可，则许可会在首次导入 ArcPy 时根据可用的最高许可级别进行初始化。因此，通常不需要在 Python 中设置产品级别，也不会看到很多脚本包含它。

`arcpy.CheckProduct()` 函数可以检查请求的许可是否可用。例如，以下代码确定 ArcGIS Desktop Advanced (`arcinfo`) 许可是否可用：

```
if arcpy.CheckProduct("arcinfo") == "Available":
```

`CheckProduct()` 的唯一参数是一个字符串，应为前面列出的六种产品代码之一。它不区分大小写，因此 `"arcinfo"` 与 `"ArcInfo"` 相同。`CheckProduct()` 函数的结果是一个字符串，可能有以下五种值之一：

* `AlreadyInitalized`（许可已在脚本中设置）
* `Available`（请求的许可可设置）
* `Unavailable`（请求的许可不可设置）
* `NotLicensed`（请求的许可无效）
* `Failed`（请求期间发生系统故障）

`arcpy.ProductInfo()` 函数报告当前的产品许可是什么，如下所示：

```
import arcpy
print(arcpy.ProductInfo())
```

`ProductInfo()` 函数返回一个字符串值，如果尚未设置许可，则值为 `NotInitialized`，否则返回当前的产品许可（例如，`ArcInfo`）。

如前所述，来自 ArcGIS Pro 扩展模块（如 3D Analyst 或 Spatial Analyst）的工具需要该扩展模块的额外许可。`arcpy.CheckExtension()` 函数用于检查许可是否可用。例如：

```
import arcpy
arcpy.CheckExtension("spatial")
```

扩展模块的许可名称也不区分大小写。此外，许可名称不使用空格。例如，Data Reviewer 扩展模块的许可名称是 `DataReviewer`，也可以写作 `datareviewer`。

`CheckExtension()` 函数返回一个字符串，可能有以下四种值之一：

* `Available`（请求的许可可设置）
* `Unavailable`（请求的许可不可设置）
* `NotLicensed`（请求的许可无效）
* `Failed`（许可请求期间发生系统故障）

确定许可可用性后，`CheckOutExtension()` 函数可以获取许可。脚本运行需要该许可的工具后，`CheckInExtension()` 函数可以归还许可。例如，以下代码首先检查 3D Analyst 的许可可用性，如果许可可用，则获取许可并在工具运行完成后归还：

```
import arcpy
arcpy.env.workspace = "C:/Data"
if arcpy.CheckExtension("3D") == "Available":
    arcpy.CheckOutExtension("3D")
    arcpy.Slope_3d("dem", "slope", "DEGREES")
    arcpy.CheckInExtension("3D")
else:
    print("3D Analyst license is unavailable.")
```

`CheckOutExtension()` 函数返回一个字符串，有三种可能的返回值：(1) `NotInitialized`，(2) `Unavailable`，和 (3) `CheckedOut`。通常，应在使用 `CheckOutExtension()` 函数之前使用 `CheckExtension()` 函数先确定许可的可用性。`CheckInExtension()` 函数返回一个字符串，有三种可能的返回值：(1) `NotInitialized`，(2) `Failed`，和 (3) `CheckedIn`。

ArcGIS Pro 最广泛使用的许可类型是指定用户许可。对于这种类型的许可，在脚本中检查任何必要扩展模块的许可可用性非常重要，可以使用 `CheckExtension()` 函数。但是，如果没有可用的许可，则无法使用 ArcPy 签出扩展模块，这只能通过管理用户账户来解决。

## 5.14 访问 ArcGIS Pro 帮助

ArcGIS Pro 帮助页面包含大量关于使用 ArcPy 和使用 Python 运行地理处理工具的信息。ArcGIS Pro 的主要支持页面是 [`pro.arcgis.com/en/pro-app/help`](https://pro.arcgis.com/en/pro-app/help)。Python 选项卡会显示 ArcGIS Pro Python 参考，其中包括 ArcPy 所有功能的官方文档。所有 ArcPy 函数和类都列出了详细描述，并提供了示例代码。还包括 ArcPy 各种模块的单独部分，例如数据访问、Image Analyst、Spatial Analyst 和制图模块。第 6、8 和 9 章涵盖数据访问模块（`arcpy.da`）；第 10 章涵盖 Image Analyst 模块（`arcpy.ia`）和 Spatial Analyst 模块（`arcpy.sa`）；第 11 章涵盖制图模块（`arcpy.mp`）。

![ArcGIS Pro Python 参考。](img/ch05_fig013.jpg)

所有帮助页面都包含示例代码。例如，`Exists()` 函数的帮助页面（Python 选项卡 > ArcPy 函数 > 通用数据函数）包括该函数的一般描述、关于函数用法的额外讨论，以及函数语法和函数参数的解释。

![Exists() 函数的帮助页面。](img/ch05_fig014.jpg)

示例代码假定您熟悉 Python 脚本，但通常提供了函数（或类）如何使用的良好示例。您可以复制全部或部分代码并粘贴到 Python 编辑器中，为自己的脚本获得一个良好的开端。

![使用 Exists() 函数的示例代码。](img/ch05_fig015.jpg)

单个地理处理工具也包括帮助页面，解释工具的工作原理，以及工具语法和示例 Python 代码。回想一下，ArcGIS Pro 中的所有地理处理工具都是 ArcPy 的函数。因此，如果您正在寻找如何在 Python 中使用地理处理工具的解释，应该查看该工具的文档，因为它未列在 ArcPy 函数下。换句话说，当您浏览到 Python 选项卡并单击 ArcPy 函数时，您看到的是所有非工具函数。工具函数的文档可以在"工具参考"选项卡下通过单击"工具"找到。这里的工具按工具箱和工具集组织，与 ArcGIS Pro 中的"地理处理"窗格中的组织方式相同。


 
 每个工具的帮助页面可以通过多种方式访问。首先，从主支持页面 [`pro.arcgis.com/en/pro-app/help`](https://pro.arcgis.com/en/pro-app/help) 出发，你可以使用工具名称进行搜索。搜索某个术语会列出名称或描述中包含该术语的所有工具帮助页面。如果你不确定工具的确切名称，这会很有帮助。例如，搜索术语"join"会调出空间连接（Spatial Join）、连接要素（Join Features）和连接字段（Join Field）等工具的帮助页面。其次，从主支持页面，你可以导航到"工具参考"选项卡并浏览到特定工具，但这种方法要求你知道该工具所在的工具箱和工具集。第三，在 ArcGIS Pro environment 中，当你打开工具对话框时，可以点击右上角附近的浅蓝色帮助图标（使用 `?` 符号），这会使用你的默认浏览器应用程序打开该工具的帮助页面。

所有工具参考页面都具有相同的结构。例如，下图中展示了"分析"工具箱中"提取"工具集内裁剪（Clip）工具的帮助页面。

![ArcGIS Pro 中裁剪工具的帮助页面。](img/ch05_fig016.jpg)

在工具描述之后，会提供 Python 语法，并对每个参数进行详细说明。代码示例通常较短，但展示了该工具的具体用法。

## 要点回顾

* ArcPy 包提供了从 Python 访问 ArcGIS Pro 中地理处理功能的途径。ArcPy 按模块、函数和类进行组织。

* ArcGIS Pro 中几乎所有的地理处理工具都以 ArcPy 函数的形式提供。将 ArcPy 导入 Python 脚本后，你就可以运行 ArcGIS Pro 安装时附带的标准工具箱中的地理处理工具。运行工具的语法为 `arcpy.<toolname_toolboxalias>(<parameters>)`。每个工具的文档提供了运行该工具所需的必需参数和可选参数的详细信息。ArcPy 中还提供了额外的非工具函数，以支持地理处理和其他任务。

* ArcPy 中的类用于创建对象。常用的类有 `env` 类和 `SpatialReference` 类。设置类属性的语法为 `arcpy.<classname>.<property> = <value>`。

* 运行工具产生的消息可以使用消息函数获取，包括 `GetMessages()`、`GetMessage()` 和 `GetMaxSeverity()`。消息可以包含信息、警告或错误消息。

* 提供了多个函数用于检查产品和扩展模块的可用许可、检出许可以及归还许可。

* ArcGIS Pro 的帮助页面包含许多 Python 代码示例，包括各个地理处理工具的帮助页面。

## 关键术语

* class（类）
* environment（环境）
* factory code (of a coordinate system)（坐标系的工厂代码）
* function（函数）
* hard-coded（硬编码）
* instance（实例）
* instantiated（实例化）
* method（方法）
* namespace（命名空间）
* nontool function（非工具函数）
* object（对象）
* package（包）
* property（属性）
* toolbox alias（工具箱别名）
* tool label（工具标签）
* tool name（工具名称）
* well-known ID (WKID)（熟知 ID）)
* well-known text (WKT)（熟知文本）)
* workspace（工作空间）

## 复习问题

* 解释 ArcGIS Pro 中的地理处理工具与 ArcPy 中的函数之间的关系。

* 地理处理工具的必需参数和可选参数究竟有何区别，这对在脚本中使用这些工具编写代码有何影响？

* 举例说明如何使用变量作为参数，而不是使用硬编码值，以使代码更具通用性。

* 解释 `Result` 对象的一些用途。

* 为什么类被用作地理处理工具的输入参数？

* 描述在脚本中引用数据集坐标系的一些方法。

* 脚本中通常设置哪些环境？

* 哪些 ArcPy 函数用于从脚本中运行的地理处理工具获取有意义的消息？每个函数的用途是什么？

* 解释 ArcGIS Pro 的许可方式，以及这对编写脚本时处理许可有何影响。

# 第 6 章 探索空间数据

## 6.1 简介

本章介绍了几种探索空间数据的方法，包括检查数据集是否存在、描述数据集以及在工作空间中列出数据集。列表函数不仅用于列出数据集，还用于列出工作空间、字段和表等元素。可以使用内置的 Python 函数来操作列表。列表在脚本中很常见，因为它们可以遍历元素以实现工作流的自动化。

## 6.2 检查数据是否存在

要在 ArcGIS Pro 中使用地理处理工具，通常需要在工具对话框中通过从可用图层列表中选择或浏览到正确的数据集来指定输入数据集。工具对话框具有内置的机制来验证工具参数。例如，如果你输入了不存在的数据集名称，工具对话框中该参数旁边会出现错误消息，阻止你运行工具。然而，在 Python 脚本中，你可能需要确定数据集是否确实存在。这项任务可以使用 `arcpy.Exists()` 函数来完成。该函数返回布尔值 `True` 或 `False`，指示该元素是否存在。`Exists()` 函数用于确定要素类、表、数据集、工作空间、图层和其他文件是否存在。

`Exists()` 函数的语法为

```
arcpy.Exists(<dataset>)
```

例如，以下代码确定 shapefile 是否存在：

```
import arcpy
print(arcpy.Exists("C:/Data/streams.shp"))
```

返回值（`True` 或 `False`）会打印到屏幕上。

使用 Python 时，你应该记住两种类型的路径：

* <dfn id="PythonScr-6.xhtml_system_path" class="calibre20">系统路径</dfn>—这些是 Windows 操作系统识别的路径。

* <dfn id="PythonScr-6.xhtml_catalog_path" class="calibre20">目录路径</dfn>—这些是只有 ArcGIS Pro 识别的路径。


 
例如，`C:\Data` 和 `C:\Data\streams.shp` 是 Windows 能够识别的系统路径，因此 Python 也能识别。另一方面，`C:\Data\study.gdb\final\streets` 是 ArcGIS Pro 中使用的目录路径。在这个例子中，`study.gdb` 是一个文件地理数据库，`final` 是要素数据集，`streets` 是要素类。这类目录路径能被 ArcGIS Pro 识别，但不能被 Windows 或 Python 识别。系统路径的存在性可以在 Python 中使用 `os.path.exists()` 来确定。然而，这些函数对目录路径不起作用。要在 Python 中处理目录路径，必须使用 ArcPy 函数，例如 `Exists()`。

关于目录路径和地理数据库类型，还有几点需要注意。文件地理数据库以 ".gdb" 表示——例如，`study.gdb`。企业级地理数据库以 ".sde" 表示——例如，`study.sde`。

目录路径由两部分组成：工作空间和基本名称。在前面的例子中，`C:\Data\study.gdb\final` 是工作空间，`streets` 是基本名称。系统路径也包含基本名称，即路径中最后一部分且不含斜杠的部分。例如，在 `C:\Data\streams.shp` 中，基本名称是 `streams.shp`。识别基本名称对于管理数据集（例如将其转换为不同格式）非常重要。

处理地理数据库内部的元素存在一些挑战。例如，ArcPy 如何解释 `C:\Data\study.gdb\final` 这样的字符串？"final" 被解释成要素类、要素数据集、栅格还是表？这种解释取决于具体上下文。例如，如果该字符串用于设置当前工作空间，"final" 被视为要素数据集的名称；但如果该字符串用于指定输出要素类，"final" 则被视为要素类的名称。下一节将介绍如何确定所用元素的类型，从而消除对目录路径解释的猜测。

## 6.3 描述数据

地理处理工具适用于所有类型的地理空间数据。每种数据类型都有控制脚本流程的属性。ArcPy 函数可以确定地理处理工具输入要素类的属性，包括要素类型（点、折线、面等）。通常需要数据集的属性来验证工具参数。例如，使用 Union 工具时，输入要素参数必须由面要素类组成，其他几何类型无效。工具对话框内置了验证功能，防止选择无效要素类型的要素类。在 Python 脚本中，必须在使用工具之前使用函数来确定数据集的要素类型。

ArcPy 有两个用于描述数据集的函数：`arcpy.Describe()` 和 `arcpy.da.Describe()`。两者执行相同的任务，但函数的结构略有不同。两个函数都很常用，因此最好都了解。

首先，`Describe()` 函数是 ArcPy 的常规函数，类似于 `Exists()` 或 `ImportToolbox()`。`Describe()` 函数返回一个 `Describe()` 对象，可以使用该对象检查其属性，例如数据类型。`Describe()` 对象的属性是动态的，这意味着可用的属性会随着被描述对象的性质而变化。这种行为提供了很大的灵活性，但也可能导致困惑，因为在确定数据类型之前，你无法知道哪些属性可用。

其次，`da.Describe()` 函数是 `arcpy.da` 模块（即数据访问模块）的函数。除了描述数据外，该 ArcPy 模块还用于编辑任务以及支持数据库工作流，例如版本管理、复本、域和子类型。后续章节会将数据访问模块用于其他任务，但本章的重点是描述数据。`da.Describe()` 函数返回与 `Describe()` 函数相同的信息，但以字典形式呈现。这两个函数之间的区别将在后面更详细地讨论，包括几个代码示例来说明。

使用 `Describe()` 函数描述数据集的语法是：

```
arcpy.Describe(<input dataset>, {datatype})
```

运行代码会返回一个包含数据集属性的 `Describe` 对象。这些属性可以使用 `<object>.<property>` 表示法来访问。例如，以下代码描述一个 shapefile，然后打印几何形状类型：

```
import arcpy
desc = arcpy.Describe("C:/Data/streams.shp")
print(desc.shapeType)
```

对于折线 shapefile，结果是 `Polyline`。在这个例子中，`desc` 是函数返回的 `Describe` 对象，`shapeType` 是该对象的一个属性。

同样的任务可以使用 `da.Describe()` 函数来完成。该函数的语法是：

```
arcpy.da.Describe(<input dataset>, {datatype})
```

运行代码会返回一个描述输入数据集的字典。Python 字典由键及其对应的值组成。字典中的键对应于 `Describe()` 函数返回的 `Describe` 对象的属性。换句话说，字典包含与对象相同的信息，但字典使用的是键及其对应的值，而不是属性和它们的值。

例如，以下代码使用 `da.Describe()` 函数完成了与前面脚本相同的任务：

```
import arcpy
desc = arcpy.da.Describe("C:/Data/streams.shp")
print(desc["shapeType"])
```

打印结果相同——即 `Polyline`。代码略有不同，因为 `da.Describe()` 函数返回的是字典。在这个字典中，`shapeType` 是键，`Polyline` 是对应的值。

尽管语法不同，两个函数完成的任务相同。`da.Describe()` 函数是 ArcPy 功能中较新加入的。因此，你会更广泛地看到 `Describe()` 函数的使用。然而，对于新脚本，建议使用 `da.Describe()` 函数。虽然 `Describe()` 函数的使用速度比 `da.Describe()` 函数快，但后者更加透明，因为键是随时可见的。

你可能已经注意到，两个函数都有 `datatype` 作为可选参数。当存在命名冲突时可以使用此参数。考虑前面名为 `C:\Data\study.gdb\final` 的目录路径示例。如果你知道 "final" 是要素数据集而不是要素类或栅格，可以将数据类型指定为参数以避免任何混淆。

`Describe()` 函数和 `da.Describe()` 函数都可以用于各种数据集，包括地理数据库要素类、shapefile、栅格和表。对于两个函数，结果都是动态的。对于 `Describe()` 函数，对象的属性是动态的；而对于 `da.Describe()` 函数，字典的键是动态的。动态意味着可用的属性或键取决于被描述的数据类型。

由于属性众多，它们被组织成一系列 syracuse 属性组。这种分组不影响语法——属性组的名称不会出现在语法中——但它为所有属性提供了逻辑上的组织。

一个重要的属性组是 `FeatureClass`。它包括前面示例代码中使用的 `shapeType` 属性。`FeatureClass` 属性提供对 `FeatureClass` 数据类型的访问，该数据类型可以是地理数据库、shapefile 或其他类型的要素类。

在许多情况下，你必须访问属性以正确指定工具参数。例如，以下代码确定要素的几何形状类型，并且仅在形状类型为面时运行 Clip 工具：


 
 ```
import arcpy
arcpy.env.workspace = "C:/Data"
infc = "streams.shp"
clipfc = "study.shp"
outfc = "streams_clip.shp"
desc = arcpy.da.Describe(clipfc)
type = desc["shapeType"]
if type == "Polygon":
    arcpy.Clip_analysis(infc, clipfc, outfc)
else:
    print("The clip features are not polygons.")
```

代码通常可以缩短。例如，脚本中的第 6、7、8 行可以用以下一行代码替换：

```
if arcpy.da.Describe(clipfc)["shapeType"] == "Polygon":
```

尽管这段代码短了很多，但也更难阅读一些，因此将代码拆分成更小、更易懂的步骤是良好的实践。此外，你可能需要中间步骤。例如，如果你必须访问其他属性，将字典赋值给一个变量可能会更有帮助，这样你就可以在脚本后面再次使用它，而不必再次使用 `da.Describe()`。

还有许多其他有用的属性组，包括 `Dataset` 属性。该属性组包括数据集类型和空间参考等属性。以下代码描述了一个 shapefile，并打印了数据集类型和空间参考名称：

```
import arcpy
fc = "C:/Data/streams.shp"
desc = arcpy.da.Describe(fc)
sr = desc["spatialReference"]
print("Dataset type: " + desc["shapeType"])
print("Spatial reference: " + sr.name)
```

对于一个名为 `streams.shp` 的 shapefile，数据集类型是要素类。然而，在很多情况下，数据集类型并不那么明显。以下代码确定了地理数据库中某个元素的数据集类型：

```
import arcpyoram
element = "C:/Data/study.gdb/final"
desc = arcpy.da.Describe(element)
print("Dataset type: " + desc["datasetType"])
```

确定数据类型可能很重要，因为地理数据库中的元素没有文件扩展名。名为 "final" 的元素可能是要素类、要素数据集、地理数据库表或任何其他有效的数据类型。有效的数据集类型有很多，包括 `FeatureClass`、`FeatureDataset`、`RasterBand`、`RasterDataset` 和 `Table`。`Describe()` 和 `da.Describe()` 函数的 ArcGIS Pro 帮助页面包含了完整有效的数据集类型列表。

这两个描述数据集的函数还可以访问许多其他相关属性。这些属性包括文件路径、目录路径、名称、文件名和基本名称。运行以下代码会打印其中几个属性：

```
import arcpy
arcpy.env.workspace = "C:/Data/study.gdb"
element = "roads"
desc = arcpy.da.Describe(element)
print("Data type: " + desc["dataType"])
print("File path: " + desc["path"])
print("Catalog path: " + desc["catalogPath"])
print("File name: " + desc["file"])
print("Base name: " + desc["baseName"])
print("Name: " + desc["name"])
```

结果如下：

```
Data type: FeatureClass
File path: C:/Data/study.gdb
Catalog path: C:/Data/study.gdb/roads
File name: roads
Base name: roads
Name: roads
```

路径和名称可能会令人困惑，因此可以使用这些属性来确认它们的值，特别是对于地理数据库中的元素，因为它们没有文件扩展名。第 10 章提供了在栅格上使用 `Describe()` 和 `da.Describe()` 函数的更多示例。

## 6.4 列出数据

批处理，即使用不同参数多次运行单个工具，是开发地理处理脚本的主要原因之一。在第 3 章中，你看到了几种使用批处理的方法，包括以批处理模式运行工具的选项。然而，使用批处理模式有局限性，而脚本为批处理提供了更强大、更灵活的框架。

批处理中的关键任务之一是清点可用数据，以便脚本在处理过程中遍历数据。ArcPy 包含多个用于清点数据的函数。这些函数返回一个列表，即由一系列项目组成的列表。列表可以包含任何类型的数据，但在使用 ArcPy 的列表函数时，字符串是最常见的类型。

使用列表的原理是，脚本可以循环遍历列表中的值，逐个处理每个值。在 Python 中处理列表通常需要使用 `for` 循环。ArcPy 的列表函数包括 `ListFields()`、`ListIndexes()`、`ListDatasets()`、`ListFeatureClasses()`、`ListFiles()`、`ListRasters()`、`ListTables()`、`ListWorkspaces()` 和 `ListVersions()`。

这些函数的参数相似。有些函数需要输入数据集，因为感兴趣的项目位于数据集或对象内部。其他函数不需要数据集，因为感兴趣的项目位于当前工作空间中。需要工作空间是因为你不能向这些函数传递路径。所有函数都有一个通配符参数（`*`），用于定义名称过滤器。<dfn id="PythonScr-6.xhtml_wildcard" class="calibre20">通配符</dfn>是代表一个或多个字符的符号。在 ArcPy 列表函数的上下文中，通配符用于仅列出名称符合特定条件的元素。

使用最广泛的列表函数之一是 `arcpy.ListFeatureClasses()` 函数，它返回当前工作空间中的要素类列表。该函数的语法如下：

```
arcpy.ListFeatureClasses({wild_card}, {feature_type}, 
                         {feature_dataset})
```

该函数有三个参数，都是可选的。这些参数可以按名称、要素类型或要素数据集来限制列表。例如，以下代码返回当前工作空间中所有要素类的列表，不设置任何可选参数：

```
import arcpy
arcpy.env.workspace = "C:/Data"
fclist = arcpy.ListFeatureClasses()
```

所有列表函数都返回一个列表。要确认列表的内容，可以使用如下语句打印值：

```
print(fclist)
```

打印的要素类列表如下——例如：

```
['floodzone.shp', 'roads.shp', 'streams.shp', 'wetlands.shp', 'zipcodes.shp']
```

Python 元素列表由方括号 `[ ]` 包围，元素之间用逗号分隔。对于要素类列表，元素是代表要素类名称的字符串。

通配符按名称限制列表。例如，以下代码创建 list 当前工作空间中所有以字母 `w` 开头的要素类：

```
fclist = arcpy.ListFeatureClasses("w*")
```

`ListFeatureClasses()` 函数中的第二个参数是要素类型。该参数将列表限制为匹配某些数据属性，例如仅点要素类。例如，以下代码创建当前工作空间中所有点要素类的列表：

```
fclist = arcpy.ListFeatureClasses("", "point")
```

注意通配符使用了空字符串（`""`）。参数必须按照语法定义的顺序输入，不能跳过，除非你明确按名称引用它们。使用 `"*"` 对该参数的效果与空字符串相同。有效的要素类型包括 annotation、arc、dimension、edge、junction、label、line、multipatch、node、point、polygon、polyline、region、route 和 tic。其中几种要素类型代表与 coverage 相关的传统类型，这些类型在 ArcGIS Pro 中已不再支持。

要创建当前工作空间中栅格数据集的列表，请使用 `arcpy.ListRasters()` 函数。其语法与 `ListFeatureClasses()` 函数相近：

```
arcpy.ListRasters({wild_card}, {raster_type})
```

这两个参数是可选的，允许你按名称或类型限制列表。以下代码创建当前工作空间中所有栅格数据集的列表：

```
import arcpy
arcpy.env.workspace = "C:/Data"
rasterlist = arcpy.ListRasters()
```


 
要将列表限制为所有 TIFF 图像的栅格，请按如下方式指定栅格类型参数：

```
rasterlist = arcpy.ListRasters("", "TIF")
```

栅格类型参数应指定为文件扩展名，而非格式的通用名称。例如，TIFF 文件的文件扩展名为 `.tif`，因此 `"TIF"` 是正确的语法。同样，JPEG 文件的文件扩展名为 `.jpg`，因此 `"JPG"` 是正确的语法。栅格数据类型的语法不区分大小写，因此 `"TIF"` 和 `"tif"` 都是正确的。另请注意，Esri GRID 格式没有文件扩展名，该格式的正确语法为 `"GRID"`（同样不区分大小写）。有效的栅格数据类型包括 `BMP`、`GIF`、`IMG`、`JP2`、`JPG`、`PNG`、`TIF` 和 `GRID`。

另一个常用的列表函数是 `arcpy.ListFields()`。该函数列出指定数据集的要素类或表中的字段。其语法为

```
arcpy.ListFields(dataset, {wild_card}, {field_type})
```

`ListFields()` 函数有三个参数，其中只有第一个参数（`dataset`）是必需的。`dataset` 是要素类或表，其字段将作为值返回到列表中。例如，以下代码创建一个 shapefile 中所有字段的列表：

```
import arcpy
arcpy.env.workspace = "C:/Data"
fieldlist = arcpy.ListFields("roads.shp")
```

两个可选参数允许您按名称或字段类型限制列表。以下代码创建一个 shapefile 中所有整数字段的列表：

```
fieldlist = arcpy.ListFields("roads.shp", "", "Integer")
```

有效的字段类型包括 `BLOB`（二进制大对象）、`Date`、`Double`、`Geometry`、`GlobalID`、`GUID`、`Integer`、`OID`、`Raster`、`Single`、`SmallInteger` 和 `String`。字段类型以字符串形式书写，不区分大小写。

请注意，`ListFields()` 函数使用的字段类型名称与 ArcGIS Pro 应用程序中使用的名称并不完全相同。类型 `Integer` 被称为 `Long`；`Single` 被称为 `Float`；`SmallInteger` 被称为 `Short`；`String` 被称为 `Text`。这种命名可能会造成混淆，因为 `arcpy.AddField()` 函数与 ArcGIS Pro 应用程序的术语一致。使用 `AddField()` 函数添加字段时，上述字段类型分别被称为 `LONG`、`FLOAT`、`SHORT` 和 `TEXT`。

`ListFields()` 函数返回一个 `Field` 对象列表。相比之下，大多数其他列表函数返回字符串列表。`Field` 对象代表表中的一列。`Field` 对象属性包括 `name`、`alias`、`type` 和 `length`。下一节将包含使用这些属性的示例。请注意，`type` 属性使用的字段类型与 `ListFields()` 函数相同——即长整型被称为 `Integer`，以此类推。

另一个有用的列表函数是 `arcpy.ListFiles()`。该函数返回工作空间中所有文件的列表。`ListFiles()` 函数的一般语法为

```
arcpy.ListFiles({wild_card})
```

唯一的参数是一个可选的通配符，用于限制结果。`ListFiles()` 函数类似于在文件管理器应用程序（如 Windows 资源管理器）中打开感兴趣的文件夹。这与在 ArcGIS Pro 的目录窗格中查看文件略有不同。考虑以下名为 Greenway 的文件夹的目录视图示例：

![名为 Greenway 的文件夹的目录视图，根文件夹中有多个文件以及一个 Project 子文件夹。](img/ch06_fig001.jpg)

文件夹 `C:\Greenway` 包含各种子文件夹，以及一个文件地理数据库（`.gdb`）、一个 Microsoft Excel 文件（`.xlsx`）、一个工具箱文件（`.tbx`）、一个 shapefile（`.shp`）和多个 CSV 文件（`.csv`）。对该文件夹使用 `ListFiles()` 函数的代码如下：

```
import arcpy
arcpy.env.workspace = "C:/Testing/Demo/Greenway"
for file in arcpy.ListFiles():
    print(file)
```

结果打印如下：

```
datasheet1.csv
datasheet2.csv
datasheet3.csv
Greenway.aprx
Greenway.gdb
Greenway.tbx
ImportLog
Index
parks.dbf
parks.prj
parks.sbn
parks.sbx
parks.shp
parks.shp.xml
parks.shx
Project
Report.docx
survey_results.xlsx
```

这些结果说明了关于 `ListFiles()` 函数的几点。首先，包含子文件夹，但这些文件夹内的内容不包含在内。例如，Project 文件夹内的 shapefile 不在文件列表中。其次，包含文件地理数据库，但其内容不包含在内。例如，`Greenway.gdb` 文件内的要素类不在列表中。第三，单个 shapefile 由多个具有相同基本名称和不同文件扩展名的文件组成。`ListFiles()` 函数将所有这些文件单独列出，而在目录视图中它们仅构成一个 shapefile 条目。最后，某些文件在 ArcGIS Pro 的目录视图中不显示，但它们被列出了。这些文件包括名为 `Report.docx` 的 Microsoft Word 文档。

这些结果表明 `ListFiles()` 函数采用文件管理视角，不考虑底层数据的性质。因此，在处理 shapefile 和地理数据库等空间数据格式时，建议使用其他 ArcPy 列表函数，包括 `ListFeatureClasses()`、`ListWorkspaces()`、`ListDatasets()` 等。

`ListFiles()` 函数通常用于列出独立文件，即非空间数据集，包括 CSV 文件、Microsoft Excel 文件和纯文本文件（`.txt`）。例如，以下示例代码仅创建工作空间中 CSV 文件的列表：

```
import arcpy
arcpy.env.workspace = "C:/Testing/Demo/Greenway"
for file in arcpy.ListFiles("*.csv"):
    print(file)
```

结果打印如下：

```
datasheet1.csv
datasheet2.csv
datasheet3.csv
```

与打印文件名不同，典型的 GIS 工作流使用 CSV 文件列表来执行更有意义的操作，例如将每个 CSV 文件中的数据复制到地理数据库表中，或使用每个 CSV 文件中的数据创建新要素。第 8 章将重新审视这些示例。

## 6.5 工作空间和列出数据

使用 ArcPy 的列表函数时，必须了解所使用的工作空间以及工作空间在空间数据格式上下文中的含义。考虑这样一种情况：您有一个文件夹，其中包含 shapefile 和带有多个要素类的文件地理数据库。

![名为 MyData 的文件夹的目录视图](img/ch06_fig002.jpg)

<details id="15"><summary>描述</summary>

MyData 文件夹包含一个名为 City.gdb 的地理数据库，其中有要素类 bus_routes 和 bus_stops，以及根文件夹中的 shapefile facilities.shp、parks.shp 和 roads.shp。</details>

考虑将工作空间设置为 MyData 时对该文件夹使用 `ListFeatureClasses()` 函数会发生什么：

```
import arcpy
arcpy.env.workspace = "C:/Testing/MyData"
fcs = arcpy.ListFeatureClasses()
print(fcs)
```

结果打印如下：

```
['facilities.shp', 'parks.shp', 'roads.shp']
```

生成的要素类列表仅包含 shapefile。为什么地理数据库内的要素类不是结果的一部分？答案在于仔细审视工作空间的使用。例如，shapefile `parks.shp` 的工作空间是 `C:\MyData`。然而，地理数据库要素类 `bus_routes` 的工作空间是地理数据库本身——即 `C:\MyData\City.gdb`。要列出地理数据库要素类，必须将地理数据库指定为工作空间，如下所示：

```
import arcpy
arcpy.env.workspace = "C:/Testing/MyData/City.gdb"
fcs = arcpy.ListFeatureClasses()
print(fcs)
```

结果打印如下：

```
['bus_routes', 'bus_stops']
```


 
地理数据库中的要素与 shapefile 及其他独立数据集需要采用不同的方法，原因在于"工作空间"的定义方式不同。地理数据库内部要素的工作空间就是该地理数据库本身，而对于独立数据集，工作空间则仅仅是根文件夹。

要更好地掌握工作空间，可以使用 `arcpy.ListWorkspaces()` 函数。考虑一个更复杂的文件夹结构，其中包含一个含有更多 shapefile 的子文件夹，以及两个文件地理数据库。

![名为 Project 的文件夹目录视图。](img/ch06_fig003.jpg)

<details id="16"><summary>描述</summary>

Project 文件夹包含一个名为 Shapefiles 的子文件夹，其中有名为 facilities.shp、parks.shp 和 roads.shp 的 shapefile；一个名为 City.gdb 的地理数据库，其中有名为 bus_routes 和 bus_stops 的要素类；一个名为 Water.gdb 的地理数据库，其中有名为 monitoring、streams 和 watersheds 的要素类；以及根文件夹中一个名为 boundaries.shp 的 shapefile。</details>

当脚本中的工作空间设置为 `C:\Project` 时，`ListFeatureClasses()` 函数仅返回 shapefile `boundaries.shp`。可以使用 `ListWorkspaces()` 函数列出已设置工作空间内的工作空间。该函数的一般语法为

```
arcpy.ListWorkspaces({wild_card}, {workspace_type})
```

该函数的两个参数是可选的。考虑如何将 `ListWorkspaces()` 函数用于更复杂的文件夹结构：

```
import arcpy
arcpy.env.workspace = "C:/Project"
wspaces = arcpy.ListWorkspaces()
print(wspaces)
```

结果打印如下：

```
['C:/Project\\City.gdb', 'C:/Project\\Shapefiles', 
 'C:/Testing\\Water.gdb']
```

结果包含两个地理数据库和包含 shapefile 的文件夹。这三个元素中的每一个都是脚本中已设置工作空间内的独立工作空间。

`ListWorkspaces()` 函数可识别五种不同类型的工作空间：

* `ACCESS`（个人地理数据库）
* `COVERAGE`（coverage）
* `FILEGDB`（文件地理数据库）
* `FOLDER`（shapefile）
* `SDE`（企业级地理数据库）

前两种类型是数据格式的遗留工作空间，已不再受支持。工作空间类型可以作为 `ListWorkspaces()` 函数的第二个参数进行设置，如下所示：

```
wspaces = arcpy.ListWorkspaces("", "FILEGDB")
```

结果打印如下：

```
['C:/Project\\City.gdb', 'C:/Project\\Water.gdb']
```

这个示例很有帮助，因为它允许你列出工作空间中的所有地理数据库。由于没有名为 `ListGeodatabases()` 或类似的 ArcPy 函数，因此可以通过列出所有文件地理数据库工作空间来完成此任务。或者，也可以使用 `ListFiles()` 函数并根据文件扩展名 `.gdb` 过滤结果。

使用 `ListWorkspaces()` 函数时，有几点需要注意：

* 尽管个人地理数据库和 coverage 作为工作空间类型受支持，但这些数据格式在 ArcGIS Pro 中已不再受支持，不鼓励使用。
* `FOLDER` 工作空间类型有些误导性：任何可能包含 shapefile 或其他数据集的常规系统文件夹都包含在内，即使该文件夹不包含任何文件。该函数不会确定是否存在任何 shapefile 或其他空间数据集。

处理复杂的文件夹结构会带来额外的挑战。考虑以下示例：一个文件夹在子文件夹结构中包含多个地理数据库和 shapefile。

![名为 Project 的更复杂文件夹的目录视图。](img/ch06_fig004.jpg)

<details id="17"><summary>描述</summary>

Project 文件夹包含一个名为 Planning 的子文件夹，其中有名为 Education.gdb 的地理数据库，包含名为 schools 和 units 的要素类；一个名为 Shapefiles 的子文件夹，其中有名为 facilities.shp、parks.shp 和 roads.shp 的 shapefile；根文件夹中有两个名为 City.gdb 和 Water.gdb 的地理数据库；以及根文件夹中一个名为 boundaries.shp 的 shapefile。</details>

在此示例中，名为 `Education.gdb` 的文件地理数据库位于名为 `Planning` 的子文件夹中。考虑在此处使用 `ListWorkspaces()` 函数：

```
wspaces = arcpy.ListWorkspaces()
```

结果打印如下：

```
['C:/Project\\City.gdb', 'C:/Project\\Planning', 
 'C:/Project\\Shapefiles', 'C:/Project\\Water.gdb']
```

文件夹 `C:\Planning` 包含在结果中，因为它被识别为 `FOLDER` 工作空间——不是因为它包含空间数据集，而是因为它是一个常规系统文件夹。文件地理数据库 `Education.gdb` 未被识别，因为它位于子文件夹中，而非脚本中设置的工作空间内。

地理数据库中的要素数据集又增加了一层复杂性。考虑以下地理数据库 `Transportation.gdb`。

![名为 Transportation.gdb 的地理数据库目录视图。](img/ch06_fig005.jpg)

<details id="18"><summary>描述</summary>

Transportation 地理数据库包含一个名为 Cycling 的要素数据集，其中有名为 bike_routes 和 crossings 的要素类；以及地理数据库根目录中名为 roads 和 traffic_lights 的要素类。</details>

当将地理数据库设置为工作空间时，`ListFeatureClasses()` 函数返回数据库根目录中的两个要素类 `roads` 和 `traffic_lights`，但不返回要素数据集内的要素类。要获取这些要素类，需要将要素数据集 `Cycling` 设置为工作空间，如下所示：

```
import arcpy
arcpy.env.workspace = "C:/Project/Transportation.gdb/Cycling"
fcs = arcpy.ListFeatureClasses()
print(fcs)
```

结果打印如下：

```
['bike_routes', 'crossings']
```

需要认识到，要素数据集可以作为工作空间使用，但它们不是 `ListWorkspaces()` 函数返回的工作空间类型。换句话说，如果工作空间设置为文件地理数据库，使用 `ListWorkspaces()` 将返回空列表。如果要专门查找要素数据集，请使用 `arcpy.ListDatasets()` 函数。

该函数的一般语法为

```
arcpy.ListDatasets({wild_card}, {feature_type})
```

应用于示例地理数据库时，该函数返回要素数据集，如下所示：

```
import arcpy
arcpy.env.workspace = "C:/Project/Transportation.gdb"
dsets = arcpy.ListDatasets()
print(dsets)
```

结果打印如下：

```
['Cycling']
```

`ListDatasets()` 函数还可以返回其他几种地理数据库元素，包括几何网络、网络、栅格目录、拓扑等。

至此，应该清楚的是，由于不同的数据格式和子文件夹结构，列出文件夹中的所有数据变得复杂。为了便于处理更复杂的文件夹和文件结构，可以使用 `arcpy.da.Walk()` 函数。这是数据访问模块的一个函数，专门设计用于在文件夹和数据库结构中"遍历"上下。

`da.Walk()` 函数的一般语法为

```
arcpy.da.Walk(top, {topdown}, {onerror}, {followlinks}, {datatype}, 
              {type})
```

唯一必需的参数是将要使用的顶级工作空间。可选参数可以按数据类型过滤结果，以及控制函数的其他方面。

结果是每个目录或工作空间的三元组，包括工作空间、文件夹名称和文件名称。要查看结果，必须遍历元组的元素。考虑前面 MyData 文件夹的示例，如图所示。

![名为 MyData 的文件夹目录视图。](img/ch06_fig002.jpg)

<details id="19"><summary>描述</summary>

MyData 文件夹包含一个名为 City.gdb 的地理数据库，其中有名为 bus_routes 和 bus_stops 的要素类，以及根文件夹中名为 facilities.shp、parks.shp 和 roads.shp 的 shapefile。</details>


 
 `da.Walk()` 函数可以按如下方式应用于该结构：

```
import arcpy
walk = arcpy.da.Walk("C:/MyData")
for dirpath, dirnames, filenames in walk:
    print(dirpath, dirnames, filenames)
```

顶层工作空间设置为 `C:\MyData`。使用 `for` 循环来迭代生成的元组中的项目。对于每个"层级"，`da.Walk()` 函数返回工作空间、文件夹名称和文件名称，如下所示：

```
C:/MyData ['City.gdb'] ['facilities.shp', 'parks.shp', 'roads.shp']
C:\MyData\City.gdb [] ['bus_routes', 'bus_stops']
```

仔细考虑结果。第一个"层级"是 `C:\MyData` 文件夹。结果包括工作空间（`C:\MyData`）、一个文件夹名称（`City.gdb`）和三个文件名称（在本例中为 shapefile）。接下来，函数"遍历"到下一层级，即 `City.gdb` 地理数据库。结果是工作空间（`C:\MyData\City.gdb`）、没有文件夹名称（因此为空列表）和两个文件名称（在本例中为地理数据库要素类）。

对于更复杂的文件夹结构，`da.Walk()` 函数的结果可能变得有些难以阅读。考虑前面示例中的 Project 文件夹，如图所示。

![名为 Project 的文件夹的目录视图。](img/ch06_fig004.jpg)

<details id="20"><summary>描述</summary>

Project 文件夹包含一个名为 Planning 的子文件夹，其中有一个名为 Education.gdb 的地理数据库，包含名为 schools 和 units 的要素类；一个名为 Shapefiles 的子文件夹，包含名为 facilities.shp、parks.shp 和 roads.shp 的 shapefile；根文件夹中有两个名为 City.gdb 和 Water.gdb 的地理数据库；以及根文件夹中一个名为 boundaries.shp 的 shapefile。</details>

使用 `C:\Project` 文件夹作为参数的 `da.Walk()` 函数的结果如下：

```
C:/Project ['City.gdb', 'Planning', 'Shapefiles', 'Water.gdb'] ['boundaries.shp']
C:\Project\City.gdb [] ['bus_routes', 'bus_stops']
C:\Project\Planning ['Education.gdb'] []
C:\Project\Planning\Education.gdb [] ['schools', 'units']
C:\Project\Shapefiles [] ['facilities.shp', 'parks.shp', 'roads.shp']
C:\Project\Water.gdb [] ['streams', 'monitoring', 'watersheds']
```

所有元素都被打印出来，包括所有工作空间、文件夹和文件名称，但结果有些难以阅读。更常见的是专注于特定任务，例如列出所有要素类及其目录路径。可以使用 `da.Walk()` 函数的 `datatype` 参数来过滤结果。此外，可以修改代码以迭代文件名称列表并分别打印每个要素类，如下所示：

```
import arcpy
walk = arcpy.da.Walk("C:/Project")
for dirpath, dirnames, filenames in walk:
    for file in filenames:
        print(file)
```

结果打印如下：

```
boundaries.shp
bus_routes
bus_stops
schools
units
facilities.shp
parks.shp
roads.shp
streams
monitoring
watersheds
```

`da.Walk()` 函数返回的文件名称仅包含基本名称，没有任何路径组件。要在脚本的其他部分使用结果，通常需要完整路径。可以通过使用 `os.path.join()` 和目录路径来添加完整路径：

```
import arcpy
import os
walk = arcpy.da.Walk("C:/Project", datatype="FeatureClass")
for dirpath, dirnames, filenames in walk:
    for file in filenames:
        print(os.path.join(dirpath, file))
```

结果打印如下：

```
C:/Project\boundaries.shp
C:\Project\City.gdb\bus_routes
C:\Project\City.gdb\bus_stops
C:\Project\Planning\Education.gdb\schools
C:\Project\Planning\Education.gdb\units
C:\Project\Shapefiles\facilities.shp
C:\Project\Shapefiles\parks.shp
C:\Project\Shapefiles\roads.shp
C:\Project\Water.gdb\streams
C:\Project\Water.gdb\monitoring
C:\Project\Water.gdb\watersheds
```

此示例说明了 `da.Walk()` 如何导航复杂的文件夹结构，而无需事先了解工作空间的确切性质。该函数还能识别要素数据集。考虑前面示例中的地理数据库 `Transportation.gdb`，如图所示。

![名为 Transportation.gdb 的地理数据库的目录视图。](img/ch06_fig005.jpg)

<details id="21"><summary>描述</summary>

Transportation 地理数据库包含一个名为 Cycling 的要素数据集，其中有名为 bike_routes 和 crossings 的要素类；以及地理数据库根目录中名为 roads 和 traffic_lights 的要素类。</details>

读取此地理数据库中所有要素类的代码如下：

```
import arcpy
import os
walk = arcpy.da.Walk("C:/Transit/Transportation.gdb", 
                     datatype="FeatureClass")
for dirpath, dirnames, filenames in walk:
    for file in filenames:
        print(os.path.join(dirpath, file))
```

结果打印如下：

```
C:/Transportation.gdb\traffic_lights
C:/Transportation.gdb\roads
C:\Transportation.gdb\Cycling\bike_routes
C:\Transportation.gdb\Cycling\crossings
```

此代码可以列出所有要素类，而无需为每个要素数据集单独设置工作空间。

## 6.6 在 `for` 循环中使用列表

一旦获得所需值的列表，就可以使用该列表对多个数据集进行批处理。这种处理通常使用 `for` 循环来完成。`for` 循环逐个迭代列表中的元素；当没有剩余值可供迭代时，循环结束。前面使用 `da.Walk()` 的示例已经展示了使用 `for` 循环的例子。尽管此函数返回元组，但使用 `for` 循环对元素进行迭代与处理列表相同。本节将更仔细地研究使用 `for` 循环进行迭代。

例如，考虑将 `for` 循环用于栅格数据。代码如下：

```
import arcpy
arcpy.env.workspace = "C:/Data"
tifflist = arcpy.ListRasters("", "TIF")
for tiff in tifflist:
    arcpy.BuildPyramids_management(tiff)
```

在此示例中，`ListRasters()` 函数用于创建 TIFF 文件列表。`for` 循环迭代列表中的每个元素，并为每个栅格构建金字塔。此代码变得强大，因为它可以自动化繁琐的任务。例如，为数百个栅格构建金字塔可能非常耗时。此处使用的几行 Python 代码足以完成此任务，而且无论只有几个栅格数据集还是数百个，代码都是相同的。

在另一个示例中，将 `for` 循环与 `ListFields()` 函数结合使用，可以提供字段及其属性的详细描述。以下代码创建单个 shapefile 中的字段列表，然后打印每个字段的名称、类型和长度：

```
import arcpy
arcpy.env.workspace = "C:/Data"
fieldlist = arcpy.ListFields("roads.shp")
for field in fieldlist:
    print("{0} is a field of type {1} with a length of {2}".
          format(field.name, field.type, field.length))
```

Python 列表通常用于自动化重复性任务。考虑一种场景，其中原始数据由单个文件夹中的多个 shapefile 组成。你的任务是读取所有 shapefile 并将它们复制到现有的地理数据库中。以下是此任务的代码：

```
import arcpy
import os
arcpy.env.workspace = "C:/Transportation"
outgdb = "C:/Transportation/City.gdb"
fcs = arcpy.ListFeatureClasses()
for fc in fcs:
    desc = arcpy.da.Describe(fc)
    outfc = os.path.join(outgdb, desc["baseName"])
    arcpy.CopyFeatures_management(fc, outfc)
```


 
有几点需要注意。shapefile 的文件扩展名为 `.shp`。要移除该扩展名，`da.Describe()` 函数会获取 shapefile 的 `baseName` 属性。例如，对于名为 `rivers.shp` 的 shapefile，其 `baseName` 属性为 `rivers`，该值即用作输出要素类的名称。然而，复制要素工具需要完整路径，即 `C:\Transportation\City.gdb\rivers`。此完整路径可使用 `os.path.join()` 获取。

当存在子文件夹时，需要采用略有不同的方法。考虑一个名为 `City` 的文件夹，其包含带有 shapefile 的子文件夹，以及一个名为 `City_Copy` 的文件夹（内含地理数据库），文件结构如下图所示。

![名为 City 的文件夹的目录视图。](img/ch06_fig009.jpg)

<details id="22"><summary>描述</summary>

`City` 文件夹包含一个名为 `Environment` 的子文件夹，其中有 `parks.shp` 和 `trails.shp` 两个 shapefile；一个名为 `Transportation` 的子文件夹，其中有 `bike_routes.shp`、`facilities.shp` 和 `roads.shp` 三个 shapefile；一个名为 `Zoning` 的子文件夹，其中有一个名为 `neighborhoods.shp` 的 shapefile；以及一个名为 `City_Copy` 的文件夹，其中包含一个名为 `Study.gdb` 的空地理数据库。</details>

你的任务是将所有 shapefile 复制到现有地理数据库中。这些 shapefile 位于不同的文件夹中。这种文件夹结构使 `ListFeatureClasses()` 函数的使用变得复杂，因为每个文件夹都是一个独立的工作空间。`da.Walk()` 函数是一种替代且更高效的方法，用于定位所有 shapefile 并将其复制。以下是完成此任务的代码：

```
import arcpy
import os
workspace = "C:/City"
outgdb = "C:/City_Copy/Study.gdb"
walk = arcpy.da.Walk(workspace, datatype="FeatureClass")
for dirpath, dirnames, filenames in walk:
    for file in filenames:
        infc = os.path.join(dirpath, file)
        desc = arcpy.da.Describe(infc)
        outfc = os.path.join(outgdb, desc["baseName"])
        arcpy.CopyFeatures_management(infc, outfc)
```

此代码与之前的解决方案在几个方面有所不同。首先，由于工作空间已在 `da.Walk()` 函数中显式设置，因此未使用 `env.workspace`。其次，`da.Walk()` 函数返回的文件名不包含完整路径，因此输入要素类的路径必须使用 `os.path.join()` 来创建。

脚本的结果是将所有 shapefile 复制到目标地理数据库中，如下图所示。

![名为 Study.gdb 的地理数据库的目录视图，包含六个要素类：bike_routes、facilities、neighborhoods、parks、roads 和 trails。](img/ch06_fig010.jpg)

后续章节将在许多其他工作流场景中使用 `for` 循环。

## 6.7 列表的使用

列表是一种多功能的 Python 数据类型，可以通过多种方式进行操作。虽然要素类、字段或栅格的列表是使用 ArcPy 函数创建的，但列表的操作使用的是 Python 内置的列表函数和方法。以下是一些最常见的内置函数和方法的示例。

可以使用 Python 内置的 `len()` 函数来确定工作空间中要素类的数量。代码如下：

```
import arcpy
arcpy.env.workspace = "C:/Data/Example.gdb"
fcs = arcpy.ListFeatureClasses()
print(len(fcs))
```

对于包含五个要素类的地理数据库，此代码会打印数字 `5`。

可以使用 `sort()` 方法对列表进行排序。默认排序为字母数字顺序，但可以使用 `sort()` 方法的 `reverse` 参数来反转排序。以下代码创建一个要素类列表，按字母数字顺序排序，并打印其名称。然后反转排序，再次打印名称。代码如下：

```
import arcpy
arcpy.env.workspace = "C:/Data/Example.gdb"
fcs = arcpy.ListFeatureClasses()
fcs.sort()
print(fcs)
fcs.sort(reverse=True)
print(fcs)
```

对于包含五个要素类的地理数据库，结果如下所示：

```
['hospitals', 'parks', 'roads', 'streams', 'wetlands']
['wetlands', 'streams', 'roads', 'parks', 'hospitals']
```

在处理要素类、表、字段、栅格或其他空间数据类型的列表时，可以使用索引、切片和列表方法。

处理列表的另一种额外方法称为<dfn id="PythonScr-6.xhtml_list_comprehension" class="calibre20">列表推导式</dfn>。Python 中的列表推导式是一种通过迭代可迭代对象来创建列表的简洁方式。它提供了与 `for` 循环类似的紧凑语法。考虑以下 `for` 循环的通用示例：

```
for <item> in <list>:
    <expression>
```

使用列表推导式的等效写法为：

```
[<expression> for <item> in <list>]
```

列表推导式的语法使用方括号，这意味着结果始终是一个列表。

典型的 `for` 循环可以重写为列表推导式。考虑以下代码：

```
squares = []
for x in range(6):
    squares.append(x * x)
print(squares)
```

结果为

```
[0, 1, 4, 9, 16, 25]
```

该脚本创建一个空列表，在 `for` 循环中，将数字 `0` 到 `5` 进行平方，并将这些值添加到列表中。使用列表推导式，可以用一行代码获得相同的结果，如下所示：

```
squares = [x * x for x in range(6)]
print(squares)
```

下面是另一个典型的列表推导式示例。在此示例中，现有列表中的每个字母都被转换为小写，结果是一个仅包含小写字符串的新列表：

```
old_list = ["G", "I", "S"]
new_list = [letter.lower() for letter in old_list]
print(new_list)
```

结果为

```
['g', 'i', 's']
```

列表推导式还支持使用条件进行元素筛选。使用此类条件的通用形式为：

```
[<expression> for <item> in <list> if <condition>]
```

以下示例使用列表推导式，通过 `isdigit()` 方法评估字符串中的字符是否为数字来进行筛选。结果是一个仅包含实际为数字的字符的新列表。

```
mystring = "This string is 28 characters"
digits = [x for x in mystring if x.isdigit()]
print(digits)
```

结果为

```
['2', '8']
```

列表推导式可以与 ArcPy 的列表函数结合使用。以下脚本使用 `ListFields()` 函数创建要素类的字段列表。回想一下，`ListFields` 函数返回一个 `Field` 对象列表。可以通过迭代这些 `Field` 对象并使用 `name` 属性来获取字段名称列表，如下所示：

```
import arcpy
fc = "C:/Data/Study.gdb/zones"
field_names = []
for f in arcpy.ListFields(fc):
    field_names.append(f.name)
print(field_names)
```

使用列表推导式，可以用更简洁的方式完成相同的任务：

```
import arcpy
fc = "C:/Data/Study.gdb/zones"
field_names = [f.name for f in arcpy.ListFields(fc)]
print(field_names)
```

这些示例说明，列表推导式为常规 `for` 循环提供了一种简洁的替代方案。大多数 `for` 循环都可以重写为列表推导式。Python 不仅支持列表推导式，还为集合和字典提供了类似的语法。

## 要点回顾

* ArcPy 包含多个用于探索空间数据的函数，包括检查数据集中是否存在数据集以及描述工作空间中的数据集。数据集列表通常很有用，因为它们允许你迭代元素以实现工作流自动化。

* `Exists()` 函数用于确定数据集是否存在。`Describe()` 和 `da.Describe()` 函数用于确定数据集的属性。这些函数确保脚本的输入符合预期。


 
 *   列表函数便于批量处理。一旦创建了元素列表，就可以设计脚本来遍历列表中的所有元素。例如，`ListFeatureClasses()`函数会创建工作空间中所有要素类的列表，而`for`循环则遍历列表中的所有元素，对每个要素类执行相同的操作。列表函数适用于不同类型的元素，包括工作空间、文件、数据集、要素类、字段、栅格、表格等。

*   在探索数据时，了解所使用的工作空间以及目录路径和系统路径的使用至关重要。ArcPy 中的大多数列表函数都会返回当前工作空间中的数据元素。可以使用多个`ListWorkspaces()`、`ListDatasets()`和`ListFiles()`等函数来仔细探索数据集。

*   由于不同的数据格式和子文件夹结构，列出所有数据元素会变得复杂。为了便于处理更复杂的情况，可以使用`da.Walk()`函数在文件夹和数据库结构中“上下遍历”，以获取文件夹内的所有元素。

*   在处理列表时，列表推导式提供了一种简洁的替代方案，可以替代常规的`for`循环。

## 关键术语

*   目录路径

*    dynamic (property)

*   列表推导式

*   系统路径

*   通配符

## 复习问题

*   `Describe()`和`da.Describe()`函数之间的主要相似点和不同点是什么？

*   解释系统路径和目录路径之间的区别，以及它们如何影响在文件夹中探索数据。

*   使用`ListFeatureClasses()`函数时，如何确定结果是由 shapefile、地理数据库要素类还是两者组成？

*   描述如何使用`da.Walk()`列出具有复杂子文件夹结构的文件夹中的所有数据元素。

*   举例说明如何使用`for`循环遍历数据元素列表以执行重复性任务。

*   什么是列表推导式，在什么情况下你会考虑使用它？

# 第 7 章 调试与错误处理

## 7.1 简介

本章讨论调试程序，并回顾最常见的 Python 错误。还将讨论错误处理程序，包括如何充分利用`try-except`语句。

无论你在编写代码时多么小心，错误都不可避免。Python 有三种主要类型的错误：语法错误、异常和逻辑错误。语法错误会阻止代码从一开始就运行。当发生异常时，脚本会在运行过程中停止。逻辑错误意味着脚本会运行，但会产生不需要的结果。下面将回顾语法错误和异常，并介绍如何处理它们的策略。

## 7.2 处理语法错误

语法错误涉及拼写、标点、缩进以及 Python 语言的其他约定。常见的语法错误包括关键字或变量拼写错误、缺少标点符号以及缩进不一致。看看你是否能发现以下代码中的错误：

```
import arcpy
arcpy.env.workspace = "C:/Data/mydata.gdb"
fclist = arcpy.ListFeatureClasses()
for fc in fclist
    count = arcpy.GetCount_management(fc)
    print(count)
```

`for`循环第一行末尾缺少冒号。当你尝试运行此代码时，会显示以下语法错误：

```
SyntaxError: invalid syntax
```

Python 集成开发环境（IDE）具有内置的检查过程，其工作方式类似于文字处理应用程序中的拼写检查器。以 IDLE 中的示例脚本为例。

![有错误的脚本。](img/ch07_fig001.jpg)

<details id="23"><summary>描述</summary>

IDLE 中的脚本窗口，代码与文中相同——即`for`循环第一行末尾缺少冒号。</details>

从顶部菜单中，单击"运行" > "检查模块"。此过程执行语法检查而不运行代码。会弹出对话框报告语法错误。

![SyntaxError 对话框。](img/ch07_fig002.jpg)

<details id="24"><summary>描述</summary>

名为 SyntaxError 的弹出对话框，消息报告"invalid syntax"。</details>

在脚本本身中，语法错误的位置也会显示为红色条。

![红色条显示错误位置。](img/ch07_fig003.jpg)

<details id="25"><summary>描述</summary>

IDLE 中的脚本窗口，代码与文中相同，在第 4 行末尾显示红色水平条以指示语法错误的位置。</details>

错误检查不会确切告诉你错误是什么（即缺少冒号），只会显示语法错误的位置。

将第 4 行更改为以下代码，添加冒号，即可修复语法错误：

```
for fc in fclist:
```

当你单击"运行" > "检查模块"时，不会出现错误消息，并且交互式解释器会打开。这意味着脚本已准备好运行。

基本错误检查还包括缩进和间距。例如，以下代码块使用了不一致的缩进：

```
for fc in fclist:
    count = arcpy.GetCount_management(fc)
      print(count)
```

在 IDLE 中检查此代码会产生以下消息：

```
SyntaxError: unexpected indent
```

如果缩进混合使用了空格和制表符，也可能出现类似的错误。特别是当你从其他来源（如 Microsoft Word、Microsoft PowerPoint 或 Adobe PDF）复制时，代码块在视觉上看起来可能缩进正确，但可能混合使用了空格和制表符。

其他 IDE 也具有类似的基本语法检查功能。PyCharm 中的语法错误检查在你编写代码时进行，但显示方式较为微妙。语法错误显示为红色波浪线，就像 Microsoft Word 和其他应用程序中显示的拼写错误一样。这可能使显示难以察觉，因为语法错误通常只有单个字符宽。

![PyCharm 中显示为红色波浪线的语法错误。](img/ch07_fig006.jpg)

<details id="26"><summary>描述</summary>

PyCharm 中的脚本窗口，代码与前面示例相同，在`for`循环第一行末尾显示红色波浪线。</details>

此外，流行的显示主题 Darcula（深色背景，浅色代码）使这些颜色有些难以发现。图中使用的浅色显示主题（浅色背景，深色代码）通常更容易看到这些颜色。

当你将光标放在语法错误的位置时，错误会显示在应用程序左下角的状态栏中。当你将光标悬停在语法错误的位置时，会弹出窗口显示语法错误。

![PyCharm 语法错误显示为"Colon expected."。](img/ch07_fig007.jpg)

<details id="27"><summary>描述</summary>

PyCharm 中的脚本窗口，代码与前面示例相同，显示弹出窗口消息"Colon expected."。</details>

能够在编写代码时识别语法错误会很有帮助。此外，PyCharm 可以生成包含脚本中所有错误和警告的报告。从顶部菜单中，单击"代码" > "检查代码"，然后选择当前脚本。考虑以下有两个语法错误的脚本：


 
 ```
import arcpy
arcpy.env.workspace = "C:/Data/mydata.gdb"
fclist = arcpy.ListFeatureClasses()
for fc in fclist
    count = arcpy.GetCount_management(fc)
      print(count)
```

PyCharm 的代码检查会产生如下结果，如图所示。

![PyCharm 中的检查结果窗口，显示一系列语法错误、样式违规和拼写错误。](img/ch07_fig008.jpg)

检查结果包括两个语法错误：缺少冒号和缩进不一致，但也有一些警告和拼写问题。虽然这些问题可能值得关注，但它们并不会阻止代码运行。有些警告是语法错误的重复，而有些拼写问题则与数据集或变量名称有关，这些名称不适用常规的拼写规则。

在此情境下，PyCharm 的另一个有用功能是检查变量名称的内部一致性。考虑以下代码：

```
import arcpy
arcpy.env.workspace = "C:/Data/mydata.gdb"
fclist = arcpy.ListFeatureClasses()
for fc in mylist:
    count = arcpy.GetCount_management(fc)
    print(count)
```

这段代码没有语法问题，但变量 `fclist` 在第 3 行被赋值，而在第 4 行被错误地引用为 `mylist`。这个变量名称不是语法错误，也不会阻止代码运行。然而，代码无法正确运行，因为 `mylist` 尚未被赋值。PyCharm 将此问题报告为未解析的引用。

![未解析的引用 'mylist'。](img/ch07_fig009.jpg)

<details id="28"><summary>描述</summary>

PyCharm 中的脚本窗口，显示与文本中相同的代码，弹出一个窗口，显示消息"未解析的引用 'mylist'。"</details>

与语法错误一样，反馈不会告诉你如何精确修复问题，但它会为你指明正确的方向。

PyCharm 等编辑器提供的内置代码检查功能使其比 IDLE 更加多功能，因为 IDLE 只能捕获语法错误。

## 7.3 识别异常

语法错误令人沮丧，但与其他错误相比，它们相对容易发现。考虑以下已修正语法的示例：

```
import arcpy
arcpy.env.workspace = "C:/Data/mydata.gdb"
fclist = arcpy.ListFeatureClasses()
for fc in fclist:
    count = arcpy.GetCount_management(fc)
    print(count)
```

当你再次运行脚本时，它不会报语法错误。但如果没有打印出计数呢？这是错误吗？可能是工作空间不正确，也可能是工作空间中没有要素类。也可能是所有要素类都是空的？

编程语言通常不将这些情况称为错误，而是区分正常的事件流程和某些*异常的*情况。可能存在错误，也可能只是你没有预料到的事件。这些事件被称为<dfn id="PythonScr-7.xhtml_exception" class="calibre20">异常</dfn>。异常是指在脚本运行过程中检测到的错误。当检测到异常时，脚本会停止运行，除非异常被正确处理。异常被称为"抛出"，即"脚本抛出了一个异常"。如果异常被正确处理——也就是说，它被"捕获"了——程序可以继续运行。本章后面的章节提供了异常和正确错误处理技术的示例。

## 7.4 使用调试

当代码产生异常或逻辑错误时，你可能需要更仔细地查看脚本中变量的值，这可以通过调试过程来实现。<dfn id="PythonScr-7.xhtml_debugging" class="calibre20">调试</dfn>是一种系统性的方法，用于查找脚本中的错误。调试过程从简单到复杂不等。调试过程包括以下内容：

* 仔细查看错误消息的内容
* 在脚本中添加打印消息
* 有选择地注释掉代码
* 使用 Python 调试器

本节将更详细地回顾这些方法。请记住，大多数情况下，调试并不能告诉你脚本为什么没有正确运行，但它会告诉你*在哪里*运行失败——也就是说，在哪一行代码上失败了。通常，你仍然需要弄清楚错误发生的原因。

### 仔细查看错误消息的内容

ArcPy 生成的错误消息通常是有信息量的。考虑以下示例：

```
import arcpy
arcpy.env.workspace = "C:/Data"
infcs = ["streams.shp", "floodzone.shp"]
outfc = "union.shp"
arcpy.Union_analysis(infcs, outfc)
```

此脚本对两个输入要素类执行联合操作，这两个要素类以列表形式输入。结果应该是在同一工作空间中的新输出要素类。错误消息如下：

```
ExecuteError: Failed to execute. Parameters are not valid.
ERROR 000366: Invalid geometry type
Failed to execute (Union).
```

ArcPy 产生的这个特定错误消息也被称为 `ExecuteError` 异常。该消息很有用，因为它包含了 `Invalid geometry type` 的文本。仔细检查输入要素类后发现，其中一个输入（`streams.shp`）是线要素类，而联合工具仅适用于面要素。因此，错误消息并没有确切地告诉你问题所在（即，它没有说 `streams.shp` 是线几何类型，联合工具不接受这种几何类型），但它确实为你指明了正确的方向。

当错误消息中包含特定的错误代码时，例如 `ERROR 000366`，你可以在 ArcGIS Pro 帮助中了解更多信息。你可以通过输入错误代码来搜索错误消息的含义——即，`"000366"`。

![000366 代码显示为"无效的几何类型"。](img/ch07_fig010.jpg)

<details id="29"><summary>描述</summary>

错误代码包含描述，说明几何类型无效，以及解决方案，检查操作支持哪种几何类型并应作为输入使用。</details>

并非所有错误消息都如此有用。考虑以下脚本：

```
import arcpy
arcpy.env.workspace = "C:/mydata"
infcs = ["streams.shp", "floodzone.shp"]
outfc = "union.shp"
arcpy.Union_analysis(infcs, outfc)
```

此脚本与之前相同，但使用了不同的工作空间（`C:\mydata`），该工作空间不存在。IDLE 中的错误消息如下：

```
Traceback (most recent call last):
  File "C:\Data\myunion.py", line 5, in <module>
    arcpy.Union_analysis(infcs, outfc)
  File "C:\Program Files\ArcGIS\Pro\Resources\ArcPy\arcpy\analysis.py", line 737, in Union
    raise e
  File "C:\Program Files\ArcGIS\Pro\Resources\ArcPy\arcpy\analysis.py", line 734, in Union
    retval = convertArcObjectToPythonObject(gp.Union_analysis(*gp_fixargs((in_features, out_feature_class, join_attributes, cluster_tolerance, gaps), True)))
  File "C:\Program Files\ArcGIS\Pro\Resources\ArcPy\arcpy\geoprocessing\_base.py", line 498, in <lambda>
    return lambda *args: val(*gp_fixargs(args, True))
arcgisscripting.ExecuteError: Failed to execute. Parameters are not valid.
ERROR 000732: Input Features: Dataset streams does not exist or is not supported
Failed to execute (Union).
```

该错误消息具有误导性。它似乎暗示错误在代码的第 5 行（执行联合操作的地方），并且工具参数存在问题。实际上，错误在第 2 行，那里定义了无效的工作空间，而无效参数消息的原因是无法从不存在的工作空间中获取任何要素类。内置的错误报告功能并不总是报告更具体的错误消息，例如"工作空间不存在"。


 
仔细检查错误信息非常有用，因为它们可能包含解决问题的答案。但不要盯着它们看太久，因为错误可能是另一回事，而错误信息也可能具有误导性。

## 在脚本中添加 print 消息

当你有多行包含地理处理工具的代码时，错误发生在哪一行并不总是清楚的。在这种情况下，在每个地理处理工具或其他重要步骤之后打印消息可能会很有用，以确认它们已成功运行。考虑以下代码：

```
import arcpy
arcpy.env.overwriteOutput = True
arcpy.env.workspace = "C:/Data"
arcpy.Buffer_analysis("roads.shp", "buffer.shp", "1000 METERS")
print("Buffer completed")
arcpy.Erase_analysis("buffer.shp", "zone.shp", "erase.shp")
print("Erase completed")
arcpy.Clip_analysis("erase.shp", "wetlands.shp", "clip.shp")
print("Clip completed")
```

如果出现错误消息，无论错误信息多么晦涩难懂，print 消息都会说明哪些步骤已完成。然后，错误很可能可以追溯到未执行的 print 消息之前的代码块。

打印还用于检查脚本中变量的值。考虑第 6 章中的示例，其中一个脚本用于将工作空间中的现有 shapefile 复制到地理数据库中：

```
import arcpy
import os
arcpy.env.workspace = "C:/Transportation"
outgdb = "C:/Transportation/City.gdb"
fcs = arcpy.ListFeatureClasses()
for fc in fcs:
    desc = arcpy military.Describe(fc)
    outfc = os.path.join(outgdb, desc["baseName"])
    arcpy.CopyFeatures_management(fc, outfc)
```

如果输出要素类没有创建，但运行脚本没有产生任何有意义的错误怎么办？路径和文件名是常见问题，因此你可以尝试的一种方法是打印输出要素类的值作为检查。通常，你会注释掉或通过注释移除脚本的其余部分，以仅关注路径和文件名：

```
import arcpy
import os
arcpy.env.workspace = "C:/Transportation"
outgdb = "C:/Transportation/City.gdb"
fcs = arcpy.ListFeatureClasses()
for fc in fcs:
    desc = arcpy.da.Describe(fc)
    outfc = os.path.join(outgdb, desc["baseName"])
    print(outfc)
    ##arcpy.CopyFeatures_management(fc, outfc)
```

打印输出看起来像这样：

```
C:/Transportation/City.gdb\arterials
C:/Transportation/City.gdb\bike_routes
C:/Transportation/City.gdb\major_roads
```

打印输出允许你确认值是否符合预期，然后你可以将精力集中在脚本的其他可能问题上。

添加 print 消息可能很有效，但当你已经对可能导致错误的原因有比较好的了解时，它们最有用。打印消息的一个缺点是，错误修复后必须清理这些消息，这可能需要大量的工作。

## 有选择地注释掉代码

有选择地注释掉代码涉及移除某些行，以查看这是否消除了脚本中的错误。前面部分中的脚本已经展示了这种方法的一个示例。如果你的脚本具有典型的顺序工作流，你可以自下而上进行。例如，以下代码说明了如何使用双井号（`##`）注释掉较低的代码行以隔离错误：

```
import arcpy
arcpy.env.overwriteOutput = True
arcpy.env.workspace = "C:/Data"
arcpy.Buffer_analysis("roads.shp", "buffer.shp", "1000 METERS")
##arcpy.Erase_analysis("buffer.shp", "streams.shp", "erase.shp")
##arcpy.Clip_analysis("erase.shp", "wetlands.shp", "clip.shp")
```

你可以通过在代码行开头手动输入两次井号来注释掉代码。Python IDE 也包含用于此任务的内置功能，因此你可以一步注释掉多行代码。例如，在 IDLE 中，你高亮一行或多行，然后点击 Format > Uncomment Region。

与打印消息一样，注释掉代码行并不能确定错误发生的原因，而只是帮助你隔离错误发生的位置。

## 使用 Python 调试器

另一种更系统的调试代码方法是使用 Python 调试器。调试器是一种允许你逐行执行代码、在代码中设置断点以检查该点的条件，以及跟踪某些变量在整个代码中如何变化的工具。Python 有一个名为 `pdb` 的内置调试器包。它可能使用起来比较麻烦，因为它缺少用户界面，只能从命令行使用。然而，IDLE 和 PyCharm 等 Python 编辑器包含调试环境，使用起来更容易。在下面的示例中，使用了 IDLE 调试器。这个调试器提供基本功能，足以说明调试的工作原理。

典型的调试过程如下：

1. 检查是否有任何语法错误并保存脚本。
2. 设置断点，允许你在特定行暂停运行脚本。
3. 使用调试器运行脚本。
4. 逐步执行脚本，密切关注相关变量的值。

本节前面使用的脚本在这里用于说明这些步骤。首先，运行检查以确定任何语法问题。检查语法后，在脚本中设置断点。调试逐行执行脚本，但这个过程可能很繁琐。断点在脚本中的特定点手动设置。调试器将运行直到达到断点。要在 IDLE 的脚本中设置断点，将光标放在感兴趣的行上，右键单击，然后点击 Set Breakpoint。带有断点的行变为黄色。在示例脚本中，断点设置在 `for` 循环的行以及输出要素类的路径和文件名所在的行上。

![断点以黄色高亮显示。](img/ch07_fig011.jpg)

设置断点后，你可以启动调试器。在 IDLE 中，你从 Python Shell（或交互窗口）开始，而不是从脚本窗口。如果 Python Shell 不可见，从脚本窗口的顶部菜单中，点击 Run > Python Shell。从 Python Shell 的顶部菜单中，点击 Debug > Debugger。在提示符下方，打印消息 `[DEBUG ON]`。

![IDLE 中的交互式解释器，打印了 [DEBUG ON] 消息。](OEBPS/image/ch07_fig012.jpg)

同时，Debug Control 窗口出现。

![IDLE 中的 Debug Control 窗口。](img/ch07_fig013.jpg)

所有控件都是灰色的，因为脚本尚未开始运行。要开始调试，返回脚本窗口，然后像往常一样运行脚本。因为你是在调试模式下运行它，所以只运行脚本的第一行。Debug Control 窗口打开并显示此第一行代码后的条件。

![IDLE 中的 Debug Control 窗口，显示第一行代码后的条件。](img/ch07_fig014.jpg)

调试过程中的后续步骤从 Debug Control 窗口控制。点击 Go 按钮运行脚本直到第一个断点。这一步会显示脚本中该行变量的条件。

![IDLE 中的 Debug Control 窗口，显示第一个断点处的条件。](img/ch07_fig015.jpg)

Debug Control 窗口确认断点的位置（即脚本中的第 6 行）并显示重要的变量。在这种情况下，它显示变量 `fcs` 的值，如下所示：

```
['arterials.shp', 'bike_routes.shp', 'major_roads.shp']
```


 
这一结果仅仅确认了该变量被赋予了一个有意义的值——在本例中，是一个指向工作空间中要素类的字符串列表。你可以滚动对话框底部的面板来查看所有变量。该列表不仅包含你在脚本中创建的变量，还包括正在使用的特定模块及其路径等信息。

再次点击 **Go**，代码将运行到下一个断点。这次变量 `fc` 被添加进来，并包含要素类列表中第一个元素的值。再次点击 **Go**，将显示输出要素类的完整路径。

![IDLE 中的调试控制窗口，显示第二个断点处的状态，变量 fc 的值已添加。](img/ch07_fig016.jpg)

在随后的每一步中，`fc` 和 `outfc` 的值都会更新为列表中的下一个元素。实际上，你正在逐次逐步执行 `for` 循环的每次迭代。这一过程是确认迭代正确运行的有效方式。

所有断点执行完毕后，调试器停止运行，调试控制窗口中的选项再次变灰。

IDLE 中的调试过程还提供了其他几个选项。**Step** 工具允许你逐行逐步执行脚本，而不跳转到指定的断点。**Over** 和 **Out** 工具允许你根据需要跳过部分代码。例如，如果当前代码行包含对不同模块、函数或方法的调用，使用 **Step** 工具会进入该过程内部。使用 **Over** 工具则会执行该行代码而不进入该过程内部——即"跳过"该过程的细节。一旦进入某个过程内部，你可以使用 **Out** 工具跳出该过程，而无需逐步执行其余代码行。此功能允许你快进并返回到调用该过程的下一行代码。一般而言，逐行逐步执行脚本并非必要，而且实际上可能会调出正在使用的模块中的代码，这些代码通常无需查看。因此，强烈建议使用选择性断点。

最后，**Quit** 工具结束当前脚本的调试，但调试模式保持开启状态。要完全停止调试，请在 Python Shell 的顶部菜单中点击 **Debug**，然后取消勾选 **Debugger**。此步骤会在提示符下方打印 `[DEBUG OFF]`。

PyCharm 中的调试过程以类似方式工作，尽管界面的功能略有不同。在 PyCharm 中，你可以通过点击行号旁边——即行号与代码之间——来添加断点。

![PyCharm 中的脚本窗口，显示与文本中相同的代码，第 5 行和第 8 行前面有红点表示断点。](img/ch07_fig019.jpg)

要开始调试，请在顶部菜单中点击 **Run > Debug**。此步骤会在下方面板中调出调试工具窗口。该窗口提供了一套完整的调试控制功能，包括各种工具栏和用于跟踪变量的窗口。

使用 PyCharm 进行调试程序的详细回顾超出了本章的范围。PyCharm 包含许多调试选项，这些在其在线文档中有详细描述。尽管功能强大，但这些工具需要时间学习。对于相对简单的独立脚本自动化地理处理任务而言，使用 PyCharm 中的语法检查和 **Inspect Code** 工具通常已经足够。

## 7.5 使用调试技巧与诀窍

以下是一些有助于调试脚本的一般技巧和诀窍：

*   请记住，ArcGIS Pro 经常会对文件加锁，这可能会阻止脚本覆盖该文件。如果你打开 ArcGIS Pro 查看结果，可能需要关闭 ArcGIS Pro 应用程序以释放所有锁。

*   处理大型文件时，先在具有相似属性的小型文件上尝试你的代码。

*   对于长列表的迭代，考虑添加计数器仅处理少量元素，以确保代码在完整处理整个列表之前能正确运行。

*   通过插入打印消息或在代码中设置断点作为正式调试程序的一部分，来观察变量值的变化。

*   在应该发生重复的代码块内部放置断点。

*   如果在调试时 Python 编辑器不停止运行，你可以使用键盘上的 `Ctrl+C` 中断代码。一些 Python 编辑器（包括 PyCharm）有实际的 **Stop** 按钮。

## 7.6 异常的错误处理

尽管调试程序有助于编写正确的代码，异常错误仍可能在脚本中发生。异常是指在脚本运行过程中检测到的错误。异常的一个关键原因是许多脚本依赖用户输入，而你无法始终控制其他用户提供的输入。因此，编写良好的脚本包含用于处理异常的错误处理程序。编写错误处理程序是为了避免脚本失败且不提供有意义的反馈。

要处理异常，你可以使用条件语句配合 `if` 语句检查某些场景。你在前面的章节中已经遇到过一些例子。例如，可以使用 Python 内置函数如 `os.path.exists()` 来确定路径是否存在。对于目录路径，你可以使用 ArcPy 的 `Exists()` 函数来确定数据集是否存在。例如，以下代码确定 shapefile 是否存在：

```
import arcpy
arcpy.env.workspace = "C:/Data"
shape_exists = arcpy.Exists("streams.shp")
print(shape_exists)
```

`Exists()` 函数可用于当前工作空间中的要素类、表、数据集、shapefile、工作空间、图层和文件。该函数返回一个布尔值，指示该元素是否存在。

除了确定数据是否存在，你还可以使用 ArcPy 的 `Describe()` 和 `da.Describe()` 函数来确定数据是否为正确的类型。例如，如果你的脚本需要要素类，你可以使用 `datasetType` 属性来确定它是要素类还是其他类型。

为许多可能的错误编写条件语句是繁琐的。而且不可能预见每一个错误。在本节前面的示例代码中，你必须检查以下几点：(1) 工作空间是否有效，(2) 工作空间中是否至少有一个要素类，(3) 该要素类是否至少包含一个要素。这些检查很容易使脚本中的代码量翻倍。

有两种策略可以让你检查错误并以有意义的方式报告它们：

*   在 `try-except` 语句中使用 Python 异常对象。

*   使用 ArcPy 消息函数报告消息。

条件语句的一个强大替代方案是使用 Python 异常对象。当 Python 遇到错误时，它会引发（raise）或抛出（throw）一个异常，这通常意味着脚本停止运行。如果此类异常对象未被处理，也称为捕获（caught）或截获（trapped），脚本将以运行时错误终止，有时称为回溯（traceback）。

考虑尝试除以零的简单示例。在 Python 窗口中，这会导致运行时错误，如图所示。

![Python 窗口中显示 "division by zero" 消息，紧随代码行 1/0 之后。](img/ch07_fig020.jpg)

以下各节说明了异常是如何被引发的，以及 `try-except` 语句如何有效地截获错误。

## 7.7 引发异常


 
当脚本运行过程中出现问题时，异常会自动抛出，如前面章节示例所示。你也可以使用`raise`语句自行抛出异常。例如，可以使用`raise Exception`语句抛出一个通用异常，如下所示：

```
raise Exception
```

该语句会产生类似如下的结果：

```
Traceback (most recent call last):
  File "<string>", line 1, in <module>
Exception
```

你还可以添加特定的消息，如下所示：

```
raise Exception("invalid workspace")
```

该语句会产生如下结果：

```
Exception: invalid workspace
```

你可以通过导入`builtins`模块并使用`dir()`函数列出所有异常类型来查看多种异常类型，如下所示：

```
import builtins
dir(builtins)
```

运行此代码会产生一长串输出（此处未完整显示）：

```
['ArithmeticError', 'AssertionError', 'AttributeError', 'BaseException', 'BlockingIOError', 'BrokenPipeError', 'BufferError', 'BytesWarning' ...]
```

请注意，此代码还会打印`builtins`模块的其他元素，包括所有内置函数和常量，但异常会首先打印出来。

这些异常中的每一个都可以在`raise`语句中使用。例如：

```
raise ValueError
```

该语句会产生如下结果：

```
ValueError
```

此示例是一个命名异常——即通过名称调用特定的异常。命名异常允许脚本以不同方式处理特定的异常，这非常有益。使用通用的`Exception`则称为未命名异常。

Python 内置异常的完整描述可以在 Python 文档中找到。在文档中，转到"Library Reference"（库参考），然后浏览至"Built-in Exceptions"（内置异常）部分。文档还展示了错误的层次结构：例如，`ZeroDivisionError`是几种算术错误（`ArithmeticError`）之一。

## 7.8 处理异常

脚本中的异常可以被处理——即使用`try-except`语句捕获或拦截。当异常被正确处理时，脚本不会产生运行时错误，而是向用户报告更有意义的错误消息。如果发生错误，脚本会完成并报告信息消息。

考虑以下将两个用户输入的数字相除的脚本：

```
x = input("First integer: ")
y = input("Second integer: ")
print(int(x)/int(y))
```

该脚本运行正常，直到第二个数字输入零（`0`）时，会产生如下错误消息：

```
ZeroDivisionError: division by zero
```

`try-except`语句可以捕获此异常并提供额外的错误处理，如下所示：

```
try:
    x = input("First integer: ")
    y = input("Second integer: ")
    print(int(x)/int(y))
except ZeroDivisionError:
    print("The second integer cannot be zero.")
```

注意`try-except`语句的结构。第一行代码仅包含`try`语句，后跟冒号。接下来是一个缩进代码块，包含你要执行的操作。然后是`except`语句，包含一个特定的异常，后跟冒号。接下来是一个缩进代码块，如果抛出该特定异常，则会执行此代码块。异常`ZeroDivisionError`是一个命名异常，这意味着它是内置的。

在此示例中，一个简单的`if`语句可能同样有效地确定`y`的值是否为零（`0`）。然而，对于更复杂的代码，你可能需要许多这样的`if`语句，而单个`try-except`语句就足以捕获错误。

多个`except`语句可以捕获不同的命名异常。例如：

```
try:
    x = input("First integer: ")
    y = input("Second integer: ")
    print(int(x)/int(y))
except ZeroDivisionError:
    print("The second integer cannot be zero.")
except ValueError:
    print("Only integers are valid entries.")
```

你也可以通过将它们指定为元组，用单个代码块捕获多个异常，如下所示：

```
except (ZeroDivisionError, ValueError):
    print("Your entries were not valid.")
```

在这种情况下，错误处理不针对特定类型的异常，只打印一条消息，无论两个错误中的哪一个导致了异常。此处的错误消息不太具体，因为它描述了几个异常。虽然以这种方式组合异常可以使代码更短，但通常更推荐使用更具体的单个异常。

异常对象本身也可以通过提供额外的参数来调用：

```
except (ZeroDivisionError, ValueError) as e:
    print(e)
```

运行此代码允许你捕获异常对象本身，你可以打印它来查看发生了什么，而不是打印自定义错误消息。

有时很难预测所有可能发生的异常类型。特别是在依赖用户输入的脚本中，你可能无法预见所有可能的场景。因此，要捕获所有异常，无论类型如何，你可以简单地从`except`语句中省略特定异常，如下所示：

```
try:
    x = input("First integer: ")
    y = input("Second integer: ")
    print(int(x)/int(y))
except Exception as e:
    print(e)
```

在此示例中，异常是未命名的。

你可能想知道这与简单地不使用`try-except`语句并允许错误发生，从而产生错误消息有何不同。关键区别在于，当你使用`try-except`语句时，脚本会继续并正常完成。如果错误未被捕获，脚本会在处理过程中停止。因此，使用`try-except`语句，无论错误如何，其后的任何代码仍将被执行，而未捕获的错误将导致脚本在该部分代码运行之前终止。因此，捕获错误会产生更健壮且对用户更友好的脚本。

`try-except`语句还可以包含`else`语句，这类似于条件语句。例如：

```
while True:
    try:
        x = input("First integer: ")
        y = input("Second integer: ")
        print(int(x)/int(y))
    except:
        print("Please try again.")
    else:
        break
```

在此示例中，当抛出异常时，`try`代码块会在`while`循环中重复执行。只有当没有抛出异常时，`else`代码块中的`break`语句才会终止循环。如果用户输入无效值，如字符串、浮点数或第二个输入为值`0`，脚本不会产生错误，而是提示用户重试。只有在提供有效输入时，脚本才会打印结果。

`try-except`语句的另一个补充是`finally`语句。无论前面`try`、`except`或`else`代码块的结果如何，`finally`代码块始终会被执行。此代码块通常包含清理任务，可以包括检查许可证或删除对文件的引用。

除了使用现有的编号异常外，你还可以创建自己的异常。考虑以下示例代码，其中要求用户提供新密码，脚本检查输入是否至少包含六个字符：

```
try:
    password = input("Enter a new password: ")
    if len(password) > 5:
        print("Your password is long enough.")
    else:
        raise ValueError
except ValueError:
    print("Your password is too short.")
```


 
 这里使用了命名异常`ValueError`，但还可以执行许多其他类似的检查，包括允许的字符、使用大写和小写字母、使用字母和数字的混合等。这些错误中的任何一个也都将是`ValueError`异常。因此，针对密码太短的情况有一个特定的异常会很有帮助。这可以通过使用自定义异常来实现。这涉及使用`class`关键字创建一个自定义类，如下所示：

```
class TooShortError(ValueError):
    pass
```

自定义异常被赋予一个名称，并基于现有的`ValueError`异常。

创建新类使用关键字`class`，后跟类名和任何参数。代码行以冒号结尾，因此至少需要一行不执行任何操作的代码。这行代码通过使用`pass`关键字来实现，意思是"这里没有要执行的代码"。

整个脚本现在如下所示：

```
class TooShortError(ValueError):
    pass
try:
    password = input("Enter a new password: ")
    if len(password) > 5:
        print("Your password is long enough.")
    else:
        raise TooShortError
except TooShortError:
    print("Your password is too short.")
```

创建自定义类位于脚本顶部，因为任何类都必须在它们可以被使用之前定义。脚本的其余部分相同，但命名异常`ValueError`被替换为自定义异常`TooShortError`。使用自定义异常类使您的代码更易于理解。

## 7.9 处理地理处理异常

到目前为止，引发的异常是相当通用的。当然，Python 脚本可能由于许多原因而失败，这些原因并不特定于地理处理工具，如前面的示例所示。然而，由于与地理处理工具相关的错误在性质上有些独特，它们值得更多关注。

您可以将错误分为两类：地理处理错误和其他所有错误。当地理处理工具写入错误消息时，ArcPy 会生成一个系统错误。具体来说，当地理处理工具无法运行时，它会抛出`ExecuteError`异常，该异常可用于处理特定的地理处理错误。它不是内置的 Python 异常类之一，但它是由 ArcPy 生成的，因此必须使用`arcpy.ExecuteError`类。

考虑这个示例：

```
import arcpy
arcpy.env.workspace = "C:/Data"
in_features = "streams.shp"
out_features = "streams.shp"
try:
    arcpy.CopyFeatures_management(in_features, out_features)
except arcpy.ExecuteError:
    print(arcpy.GetMessages(2))
except:
    print("There has been a nontool error.")
```

复制要素工具会生成一个错误，因为输入和输出要素类不能相同，如下所示：

```
Failed to execute. Parameters are not valid.
ERROR 000725: Output Feature Class: Dataset C:/Data\streams.shp already exists.
Failed to execute (CopyFeatures).
```

在示例代码中，第一个`except`语句捕获任何地理处理错误，第二个`except`语句捕获任何其他与地理处理无关的错误。此示例说明了命名异常和未命名异常如何在同一脚本中使用。重要的是首先检查命名异常，例如`except arcpy.ExecuteError`，然后检查未命名异常。如果先检查未命名异常，该语句将捕获所有异常，包括任何`arcpy.ExecuteError`异常。您将永远不会知道是否发生了命名异常（您在脚本中放置的异常）。

在较大的脚本中，可能难以确定错误的精确位置。您可以使用 Python`traceback`模块来隔离错误的位置和原因。

`traceback`结构如下：

```
import arcpy
import sys
import traceback
try:
    <block of code including geoprocessing tools>
except:
    tb = sys.exc_info()[2]
    tbinfo = traceback.format_tb(tb)[0]
    pymsg = ("PYTHON ERRORS:\nTraceback info:\n" + tbinfo + 
             "\nError Info:\n" + str(sys.exc_info()[1]))
    msgs = "ArcPy ERRORS:\n" + arcpy.GetMessages(2) + "\n"
    arcpy.AddError(pymsg)
    arcpy.AddError(msgs)
    print(pymsg)
    print(msgs)
```

在此代码中，捕获了两种类型的错误：地理处理错误和所有其他类型的错误。地理处理错误使用`arcpy.GetMessages()`函数获取。错误通过`arcpy.AddError()`返回以用于脚本工具，并使用`print()`打印到标准 Python 输出。所有其他类型的错误使用`traceback`模块检索。应用了一些格式化，错误被返回以用于脚本工具并打印到标准 Python 输出。

以下是使用`finally`语句的`try-except`语句的另一个示例。在此示例中，创建了一个自定义异常类来处理许可错误。许可在`try`代码块中签出，许可在`finally`代码块中作为一部分签入。这些步骤确保无论运行前面代码块的结果如何，许可都会被签入，如下所示：

```
class LicenseError(Exception):
    pass
import arcpy
try:
    if arcpy.CheckExtension("3D") == "Available":
        arcpy.CheckOutExtension("3D")
    else:
        raise LicenseError
    arcpy.env.workspace = "C:/Raster"
    arcpy.Slope_3d("elevation", "slope")
except LicenseError:
    print("3D license is unavailable")
except:
    print(arcpy.GetMessages(2))
finally:
    arcpy.CheckInExtension("3D")
```

通用的`ExecuteError`异常类很有用，一些脚本依赖于简单但有效的`try-except`语句而不使用额外的异常类。然而，最好采用更明确的错误检查，包括自定义异常，如前面示例中的`LicenseError`异常。

使用`try-except`语句进行错误捕获很常见。有时，您会看到整个脚本被包裹在`try-except`语句中。它看起来类似于以下内容，其中`try`代码块可以包含数百行代码：

```
import arcpy
import sys
import traceback
try:
    ## multiple lines of code here
except:
    tb = sys.exc_info()[2]
    tbinfo = traceback.format_tb(tb)[0]
    pymsg = ("PYTHON ERRORS:\nTraceback info:\n" + tbinfo + 
             "\nError Info:\n" + str(sys.exc_info()[1]))
    msgs = "ArcPy ERRORS:\n" + arcpy.GetMessages(2) + "\n"
    arcpy.AddError(pymsg)
    arcpy.AddError(msgs)
```

这种错误处理方法对于复杂脚本来说是一种相对常见的结构，并且以这种或稍作修改的形式被广泛使用。

## 7.10 使用其他错误处理方法

除了用于捕获脚本中错误的`try-except`语句外，还可以使用几种其他错误处理方法。其中一些在其他章节中有所涉及，但在这里值得进一步提及：

* 分别使用`arcpy.ValidateTableName()`和`arcpy.ValidateFieldName()`函数验证表名和字段名。
* 使用`arcpy.CheckProduct()`函数检查产品的许可，使用`arcpy.CheckExtension()`函数检查扩展模块的许可。
* 检查数据锁——如果输入数据上存在数据锁，许多地理处理工具将无法正常运行。

## 7.11 注意常见错误

以下是扫描脚本和检查数据时需要注意的几个常见错误。

### 常见 Python 代码错误

* 简单的拼写错误


 
 *   忘记导入模块，例如 `arcpy` 或 `os`
*   大小写敏感——例如，`mylist` 与 `myList`
*   路径——例如，使用单个反斜杠（`\`），如 `C:\Data\newstreams.shp`
*   忘记在语句后添加冒号（`for`、`while`、`else`、`try`、`except`）
*   不正确或不一致的缩进
*   条件语句（`==`）与赋值语句（`=`）的混淆

### 常见的地理处理相关错误

*   忘记检查数据是否存在。工作空间或要素类名称中的一个小小拼写错误就会导致脚本失败。务必仔细检查脚本的输入是否存在。
*   忘记检查是否允许覆盖输出。默认设置是不覆盖输出，因此除非明确允许覆盖，否则尝试覆盖现有文件的脚本将无法运行。一种常见情况是：运行脚本时它有效（至少部分有效），但再次运行时却失败了，因为第一次运行的结果正在被覆盖。修复这个问题可能很简单，只需将 `env` 类的 `overwriteOutput` 属性设置为 `True`。
*   数据正在被其他应用程序使用。你可能正在尝试运行脚本，但由于同时在 ArcGIS Pro 中使用该数据，脚本无法运行。这种情况很常见，因为你通常会在脚本中使用数据之前先对其进行探索。关闭 ArcGIS Pro 然后再次尝试运行脚本，可能会解决脚本错误。
*   未检查工具返回的参数和对象的属性。例如，Get Count 工具生成计数——即数字——这听起来很合理。但实际上，它返回的是一个 `Result` 对象，该对象会被打印到"结果"窗口中，因此你必须使用 `getOutput()` 方法来获取该数字。类似地，要素类与要素图层之间的区别可能看起来微不足道，但这可能是脚本正确执行与失败之间的关键差异。仔细检查脚本语法，并确定输入和输出的确切性质。

值得注意的是，许多地理处理相关错误在使用脚本工具或 Python 工具箱时是可以预防的。这些工具中包含了防止无效参数的验证功能。

其中一些建议可能看起来十分基础，但如果你知道从哪里查找，解决方案往往可以很简单。优秀 Python 脚本的语法可以相对简单，这正是使用 Python 的魅力之一。

## 要点回顾

*   地理处理脚本中的错误是不可避免的。这些错误包括语法错误、异常和逻辑错误。Python IDE（如 PyCharm）的优点之一是它们提供交互式语法检查和其他代码检查功能，这使得在编写代码时更容易纠正问题。虽然语法错误相对容易发现，但脚本中可能还存在其他类型的错误，阻止脚本正确执行。通过引入错误处理程序，可以使脚本更加健壮。
*   存在多种调试方法。相对简单的方法包括：仔细检查错误消息、在代码中添加打印语句以查看中间结果、以及有选择地注释掉代码。如果这些方法不足以 Declared 和修复错误，可以使用 Python  reusable 器。 reusable 器允许你逐行仔细地逐步执行代码，以查看错误消息并检查变量的状态。断点通常用于逐步执行较大的代码块，而不是逐行评估脚本。具体的 reusable 步骤因使用的 IDE 而略有不同。
*   reusable 程序通常可以确定错误发生的位置，但无法确切说明错误发生的原因。因此，始终注意常见错误（包括 Python 编码错误和 ArcGIS Pro 地理处理错误）是一个好习惯。
*   基本的错误处理程序包括：检查数据是否存在、确定数据输入是否为正确的类型、检查许可和扩展模块、以及验证表和字段名称。通常，使用 `if` 语句进行这种类型的错误处理。
*   几乎不可能预见每一种错误，而检查这些错误的代码会变得过于冗长而难以编写。当脚本中出现问题时，会自动引发异常。这些异常可以使用 `try-except` 语句来捕获。这种语句可以识别错误的类型。可以根据错误实施定制化的错误处理程序。可以向 `try-except` 语句添加额外的语句，包括 `else` 和 `finally`，以确保高效的错误捕获。
*   内置异常包括通用的 `Exception` 类以及许多其他命名异常。你也可以创建自己的自定义异常，这使你的脚本更加健壮且更易于理解。
*   错误消息有助于识别错误的性质以及如何修复脚本。这些消息包括一般的 Python 消息以及由 `arcpy.ExecuteError` 异常类产生的错误消息。

## 关键术语

*   断点
*   注释掉代码
*   自定义类
*   自定义异常
*   调试器
*   调试
*   错误处理
*   异常
*   异常对象
*   缩进
*   逻辑错误
*   命名异常
*   间距
*   语法错误
*   回溯
*   未命名异常

## 复习问题

*   列举一些最常见的语法错误示例。
*   什么是异常？处理异常如何使脚本更加健壮？
*   描述一些典型的调试程序。
*   解释使用 Python 调试器的步骤。
*   解释使用 `try-except` 语句处理异常的方法。
*   描述自定义异常的使用如何使代码更加健壮。

# 第 8 章 操作空间和表格数据

## 8.1 简介

本章将更深入地介绍用于数据处理的 ArcPy 数据访问模块 `arcpy.da`。该模块允许控制编辑会话、编辑操作、游标支持、将表和要素类与 NumPy 数组相互转换以进行额外处理的功能，以及对版本控制和复本工作流的支持。本章重点介绍游标，游标用于遍历表中的行。不同类型的游标可以搜索记录、添加新记录以及修改现有记录。搜索游标在 Python 中执行 SQL 查询表达式。本章还涵盖文本和字段名称的验证。

## 8.2 使用游标访问数据


 
在第 6 章中，你已经了解了如何使用列表函数来迭代列表中的一组值，包括要素类、表和字段。类似的方法可以与游标一起使用，以处理表中的行。游标是一个数据库技术术语，用于访问表中的一组记录。从概念上讲，它的工作方式与列表函数类似，即使用游标来操作记录列表。游标可用于迭代表中的记录，或向表中插入新记录。表中的记录被称为行。在 ArcGIS Pro 中，游标还可以用于逐行读取和写入几何图形到记录中。

三种类型的游标分别是搜索游标、插入游标和更新游标。这些游标具有以下特征：

*   搜索游标检索行。这种类型的游标根据属性值查找特定记录，类似于执行查询，同时读取所有记录的几何图形和属性值。

*   插入游标插入行。这种类型的游标向表中添加新行，然后可以用新的属性值和新的几何图形填充这些行。

*   更新游标更新和删除行。这种类型的游标修改现有的属性值或从表中删除行。

每种游标类型都由 `arcpy.da` 模块的相应类创建：`arcpy.da.SearchCursor`、`arcpy.da.InsertCursor` 和 `arcpy.da.UpdateCursor`。这三种游标都可以作用于表、表视图、要素类或要素图层。表 8.1 描述了每个类的游标方法。所有三个游标类都创建一个游标对象，可用于访问行对象。游标对象支持的方法取决于创建的游标类型。

表 8.1：每个类的游标方法

| 游标类 | 方法 | 描述 |
| --- | --- | --- |
| `da.SearchCursor` | `reset()` | 将游标重置回第一行 |
| `da.InsertCursor` | `insertRow(row)` | 将行对象插入表中 |
| `da.UpdateCursor` | `deleteRow()` | 从表中删除一行 |
| | `reset()` | 将游标重置回第一行 |
| | `updateRow(row)` | 使用修改后的行对象更新当前行 |

游标只能向前导航。如果脚本必须通过迭代对数据进行多次遍历，则必须重置游标。游标可以使用 `for` 循环或 `while` 循环来迭代表中的记录。

所有三种游标都有两个必需参数：输入表和字段名称列表（或元组）。每种游标的一般语法如下：

```
arcpy.da.InsertCursor(in_table, field_names, {datum_transformation}, 
                      {explicit})
```

```
arcpy.da.SearchCursor(in_table, field_names, {where_clause}, 
                      {spatial_reference}, {explode_to_points} 
                      {sql_clause}, {datum_transformation})
```

```
arcpy.da.UpdateCursor(in_table, field_names, {where_clause}, 
                      {spatial_reference}, {explode_to_points} 
                      {sql_clause}, {datum_transformation}, 
                       {explicit})
```

使用游标从表中检索的每一行都作为字段值的列表（或元组）返回，顺序与 `field_names` 参数***指定***的顺序相同。其底层逻辑是，游标设置为迭代表中的所有记录，但仅使用给定任务所需的几个特定字段。此功能限制了使用游标时所需的处理量。

以下是使用搜索游标迭代表中行的示例。在示例代码中，`SearchCursor` 对象检索表中的行。`for` 循环迭代表中的行，并打印给定字段的属性值。

```
import arcpy
fc = "C:/Data/study.gdb/roads"
cursor = arcpy.da.SearchCursor(fc, "STREET_NAME")
for row in cursor:
    print("Street name = {0}".format(row[0]))
```

`SearchCursor` 类的 `field_names` 参数指定为字段名称字符串的列表或元组。然而，如果仅使用单个字段（如此处的情况），则可以使用单个字符串代替。因此，`"STREET_NAME"` 和 `["STREET_NAME"]` 都是正确的。对于多个字段，必须使用列表（或元组），例如 `["STREET_NAME", "STREET_TYPE"]`。

请思考一下为什么这里使用 `row[0]` 而不仅仅是 `row`，即使仅使用单个字段来设置游标。原因是 `SearchCursor` 对象返回一个值元组。因此，必须使用索引零 `[0]` 来获取元组的第一个（也是唯一一个）元素。

roads 要素类的属性表如下图所示。

![roads 要素类的属性表，其中包含一个名为 STREET_NAME 的字段。](img/ch08_fig001.jpg)

脚本结果打印如下：

```
Street name = DEW DROP
Street name = LION
Street name = HARRIER MARSH
Street name = POWELL
Street name = WEST
Street name = CLEAR LAKE
Street name = MARC TAYLOR
...
```

本章稍后还会再次讨论如何处理这些值。

游标也支持 `with` 语句。`with` 语句的优势在于保证资源释放、关闭、释放数据锁和重置迭代，无论游标是否成功完成运行。数据锁将在本节稍后部分再次讨论。

使用 `with` 语句的前一个示例编码如下：

```
import arcpy
fc = "C:/Data/study.gdb/roads"
with arcpy.da.SearchCursor(fc, "STREET_NAME") as cursor:
    for row in cursor:
        print("Street name = {0}".format(row[0]))
```

以下代码说明了如何插入新行。使用 `InsertCursor` 类创建游标对象。创建游标后，使用 `insertRow()` 方法插入新行将包含的值。代码如下：

```
import arcpy
fc = "C:/Data/study.gdb/roads"
with arcpy.da.InsertCursor(fc, "STREET_NAME") as cursor:
    cursor.insertRow(["NEW STREET"])
```

新值必须指定为列表或元组，即使仅使用单个值也是如此。

你可以使用循环插入多行，如下所示：

```
with arcpy.da.InsertCursor(fc, "STREET_NAME") as cursor:
    x = 1
    while x <= 5:
        cursor.insertRow(["NEW STREET"])
        x += 1
```

默认情况下，新行插入到表的底部。表中未包含在游标中的字段将被分配该字段的默认值。通常，此值将为 null，但该值因数据库格式而异，并且使用域设置的任何默认值也将被应用。

请注意，在这种情况下，插入游标添加新行并将新属性值写入指定字段，但不会创建新的几何图形。第 9 章将讨论如何写入几何图形。

更新游标更新或删除游标当前位置的行。`updateRow()` 方法更新行。从游标检索到行对象后，根据需要修改行，然后通过调用 `updateRow()` 方法将修改后的行传递到表中。

在以下示例中，使用 `UpdateCursor` 类创建游标对象。在 `for` 循环中，使用另一个字段（`Shape_Area`）的值更新行中一个字段（`Acres`）的值。如果 `Shape_Area` 字段的单位是平方英尺，则必须将值除以 `43560` 以获得以英亩为单位的面积。使用行对象上的 `updateRow()` 方法更新行。

```
import arcpy
fc = "C:/Data/study.gdb/zones"
with arcpy.da.UpdateCursor(fc, ["ACRES", "SHAPE_AREA"]) as cursor:
    for row in cursor:
        row[0] = row[1] / 43560
        cursor.updateRow(row)
```


 
在设置游标对象时使用了两个字段。在示例代码中，`row[0]` 指第一个字段（`"ACRES"`），`row[1]` 指第二个字段（`"SHAPE_AREA"`）。`row[0]` 的新值是使用 `row[1]` 的现有值计算得出的。`Acres` 字段中的任何现有值都将被覆盖。

`deleteRow()` 方法删除 `UpdateCursor` 当前位置所在行。游标检索到行对象后，调用 `deleteRow()` 方法即可删除该行，如下所示：

```
import arcpy
fc = "C:/Data/study.gdb/roads"
with arcpy.da.UpdateCursor(fc, "STREET_NAME") as cursor:
    for row in cursor:
        if row[0] == "MAIN ST":
            cursor.deleteRow()
```

插入和更新游标支持编辑操作，因此创建游标对象时会对表设置锁。数据锁可防止多个进程在两个不同的应用程序中同时更改同一个表。锁有两种类型：共享锁和独占锁。访问表或数据集时会应用共享锁。例如，在 ArcGIS Pro 中打开要素类并执行查询会对数据集产生共享锁。可以存在多个共享锁，但如果已存在共享锁，则不允许存在独占锁。对表或数据集进行更改时会应用独占锁。示例包括在 ArcGIS Pro 中编辑和保存要素类、在 ArcGIS Pro 中更改表或要素类的架构，以及在 Python 中对要素类使用插入或更新游标。

插入和更新游标会对表或要素类应用独占锁，阻止其他进程进行更改。此外，如果已存在独占锁，则无法应用插入和更新游标。例如，两个脚本无法同时在同一个数据集上创建插入或更新游标。

脚本创建独占锁后，该锁会一直存在，直到脚本释放该锁。锁可以通过以下几种方式释放：

`Option 1:` 在 `with` 语句内部使用游标，这可以保证关闭游标并释放数据库锁。这是推荐的方法。

`Option 2:` 使用 `del` 语句显式删除游标。

`Option 3:` 调用游标上的 `reset()` 方法，该方法适用于 `arcpy.da` 的 `SearchCursor` 和 `UpdateCursor` 类。

以下示例说明了这些方法。以下是使用 `with` 语句的上述示例：

```
import arcpy
fc = "C:/Data ​​/study.gdb/roads"
with arcpy.da.InsertCursor(fc, "STREET_NAME") as cursor:
    cursor.insertRow(["NEW STREET"])
```

使用 `del` 语句的相同示例如下：

```
import arcpy
fc = "C:/Data/study.gdb/roads"
cursor = arcpy.da.InsertCursor(fc, "STREET_NAME")
cursor.insertRow(["NEW STREET"])
del cursor
```

如果没有 `del` 语句，锁可能会不必要地阻止其他应用程序或脚本访问数据集。在 `with` 语句中使用游标时，不需要 `del` 语句。

一个常见错误是将 `del` 语句包含在较早的迭代中，这会在完成对所有行的迭代之前删除变量。请考虑以下示例：

```
import arcpy
fc = "C:/Data/study.gdb/roads"
cursor = arcpy.da.UpdateCursor(fc, "STREET_NAME")
for row in cursor:
    if row[0] == "MAIN ST":
        cursor.deleteRow()
    del cursor
```

在此示例中，`del` 语句是缩进的，因此游标变量在第一次迭代后被删除。正确的脚本如下：

```
import arcpy
fc = "C:/Data/study.gdb/roads"
cursor = arcpy.da.UpdateCursor(fc, "STREET_NAME")
for row in cursor:
    if row[0] == "MAIN ST":
        cursor.deleteRow()
del cursor
```

使用 `reset()` 方法的相同示例如下：

```
import arcpy
fc = "C:/Data/study.gdb/roads"
cursor = arcpy.da.UpdateCursor(fc, "STREET_NAME")
for row in cursor:
    if row[0] == "MAIN ST":
        cursor.deleteRow()
cursor.reset()
```

`reset()` 方法仅适用于 `arcpy.da` 的搜索和更新游标。它将游标重置回第一行。此重置使得可以使用同一游标执行第二次迭代。此任务并不常见，因为大多数任务只需要单次迭代。

## 8.3 在 Python 中使用 SQL 表达式

地理处理中最常见的步骤之一是使用结构化查询语言（SQL）应用查询。SQL 基于属性、运算符和计算定义一个或多个条件。例如，SQL 用于 ArcGIS Pro 地理处理工具中，如 `Select` 工具和 `Select Layer By Attributes` 工具。

可以使用 `SearchCursor` 类在 Python 中执行 SQL 查询。`SearchCursor` 类的语法如下：

```
arcpy.da.SearchCursor(in_table, field_names {where_clause}, 
                      {spatial_reference}, {explode_to_points}, 
                      {sql_clause}, {datum_transformation})
```

可选的 `where_clause` 参数由 SQL 表达式组成。SQL 语法可能会因所查询数据集的类型而略有不同，并且在搜索游标参数中使用 SQL 时适用相同的语法规则。

以下代码显示了使用 SQL 表达式的示例：

```
import arcpy
fc = "C:/Data/study.gdb/roads"
with arcpy.da.SearchCursor(fc, ["STREET_NAME", "CLASSCODE"], 
                           '"CLASSCODE" = 1') as cursor:
    for row in cursor:
        print(row[0])
```

请注意，`where_clause` 参数是 `'"CLASSCODE" = 1'`。实际的 SQL WHERE 子句是 `"CLASSCODE" = 1`，它对字段名使用双引号。但搜索游标的 `where_clause` 参数必须是字符串；因此，整个 SQL WHERE 子句用单引号括起来。

字段分隔符因数据格式而异，这可能会造成混淆。例如，虽然文件地理数据库和 shapefile 使用双引号（`"CLASSCODE"`），但企业级地理数据库不使用任何字段分隔符（`CLASSCODE`）。为避免混淆，请使用 `arcpy.AddFieldDelimiters()` 函数。此函数的语法为

```
arcpy.AddFieldDelimiters(datasource, field)
```

该函数识别正在使用的数据集类型，例如 shapefile 或企业级地理数据库，并添加正确的分隔符。在以下示例代码中，字段名首先被赋给一个变量，`AddFieldDelimiters()` 函数在 SQL 表达式中使用该字段名之前为其添加正确的分隔符。为了提高可读性，`where_clause` 参数也使用了变量：

```
import arcpy
fc = "C:/Data/zipcodes.shp"
fieldname = "CITY"
delimfield = arcpy.AddFieldDelimiters(fc, fieldname)
sqlwhere = delimfield + " = 'LONGWOOD'"
with arcpy.da.SearchCursor(fc, ["NAME", "CLASSCODE"], 
                           sqlwhere) as cursor:
    for row in cursor:
        print(row[0])
```


 
有必要对 `where_clause` 做一个简要说明。这里实际的 SQL WHERE 子句是 `"CITY" = 'LONGWOOD'`。在该语句中，`"CITY"` 是用双引号括起来的字段名，`'LONGWOOD'` 是目标值。由于该值是字符串，根据 SQL 语法必须使用单引号。而要将整个子句作为 `where_clause` 参数使用时，整个表达式必须是一个字符串。这就带来了一个问题，因为两种引号都会导致语法错误。`""CITY" = 'LONGWOOD'"` 和 `'"CITY" = 'LONGWOOD''` 都无法得到正确的字符串，因为引号的使用不一致。一种解决方案是使用转义字符（`\`）来确保引号被正确读取。正确的字符串是

```
sqlwhere = "\"CITY\" = 'LONGWOOD'"
```

在这段代码中，转义字符确保 `"CITY"` 被正确读取为字段名。`AddFieldDelimiters()` 函数使得转义字符的使用变得不必要，也让编写 `where_clause` 参数不那么令人困惑。

另一种方法是使用 Python 中的三引号。原始表达式 `"CITY" = 'LONGWOOD'` 被三引号包围，这也能确保该表达式被读取为字符串：

```
sqlwhere = """"CITY" = 'LONGWOOD'"""
```

三引号在 Python 中还用于组织跨多行的长字符串，包括脚本内部的文档字符串（docstrings），但此处使用三引号的功能是强制将其作为字符串使用，无论三引号对之间使用了哪种引号。三引号可以使用双引号（`""" """`）或单引号（`''' '''`）。使用转义字符（`\`）还是三引号主要取决于个人偏好。

SQL 也常用于工具函数中——例如，在"选择"工具中。"选择"工具的通用语法是

```
Select(in_features, out_feature_class, {where_clause})
```

`where_clause` 参数是一个 SQL 表达式，为了避免对正确的字段分隔符产生混淆，以下示例代码使用了 `GreaterThanOrEqualTo()` 函数：

```
import arcpy
infc = "C:/Data/zipcodes.shp"
fieldname = "CITY"
outfc = "C:/Data/zip_select.shp"
delimfield = arcpy.AddFieldDelimiters(infc, fieldname)
arcpy.Select_analysis(infc, outfc, delimfield + " = 'LONGWOOD'")
```

除了 SQL WHERE 子句之外，还可以使用有限数量的其他 SQL 子句。`SearchCursor` 和 `UpdateCursor` 类都有可选的 `sql_clause` 参数。支持的子句包括 DISTINCT、GROUP BY、ORDER 和 TOP。这些子句让你对结果有更多的控制。要有效使用这些 SQL 关键字，需要简要了解 SQL 语句的写法。ArcGIS Pro 中使用的 SQL 语句的基本结构是

```
SELECT * FROM <table> WHERE <condition>
```

这个基本结构从数据库表中选择记录。通配符 `*` 表示默认包含所有字段，而条件就是 WHERE 子句。可以向该语句添加额外的关键字——例如，ORDER BY。这个 SQL 关键字允许你按升序对结果进行排序，如下所示：

```
SELECT * FROM <table> WHERE <condition> ORDER BY <field>
```

该语句根据特定字段中的值对结果进行排序。ORDER BY 关键字位于 WHERE 子句之后，被称为后缀子句。

另一个 SQL 关键字的例子是 TOP，它允许你选择特定数量的记录，如下所示：

```
SELECT TOP 5 * FROM <table> WHERE <condition>
```

该语句仅选择满足条件的前五条记录。TOP 关键字位于 WHERE 子句之前，被称为前缀子句。

回到 Python 和 ArcPy，游标类仅支持有限数量的 SQL 关键字。DISTINCT 和 TOP 是前缀子句，ORDER BY 和 GROUP BY 是后缀子句。`sql_clause` 参数由一对 SQL 前缀和后缀子句组成，组织在列表或元组中。如果只想使用一个子句，另一个则指定为 `None`。

例如，以下代码使用 ORDER BY 关键字按升序对结果进行排序：

```
import arcpy
fc = "C:/Data/study.gdb/roads"
fields = "STREET_NAME"
sql = (None, "ORDER BY STREET_NAME")
with arcpy.da.SearchCursor(fc, fields, sql_clause=sql) as cursor:
    for row in cursor:
        print(row[0])
```

结果按升序打印街道名称：

```
BIRD HOUSE
BIRD HOUSE
CEDAR BEND
CLEAR LAKE
CLEAR LAKE
CLEAR LAKE
COMANCHE
DEW DROP
EAGLES NEST
...
```

DISTINCT 关键字仅选择不同的（即唯一的）值，并移除任何重复项。DISTINCT 是一个前缀子句，可以与后缀子句组合使用，如下所示：

```
sql = ("DISTINCT", "ORDER BY STREET_NAME")
```

结果按升序打印街道名称，但移除了重复项：

```
BIRD HOUSE
CEDAR BEND
CLEAR LAKE
COMANCHE
DEW DROP
EAGLES NEST
...
```

使用 `sql_clause` 参数并不排除同时使用 `where_clause` 参数。你可以在同一个游标中将 SQL WHERE 子句与任何组合的 SQL 前缀和后缀子句结合使用。

这些关键字的使用存在限制。首先，并非所有数据格式都支持它们。DISTINCT 和 ORDER BY 仅在地理数据库中受支持，shapefile 和 DBF 表等格式不支持。TOP 仅受 SQL Server 数据库支持。其次，一次只能使用一个前缀子句和一个后缀子句，因为该参数必须由列表或元组中的一对值组成。

尽管 SQL 子句提供了额外的功能，但它们仅代表 SQL 中可用关键字的一小部分。ArcPy 并不能让你通过游标完全访问 SQL 的功能。另一方面，这些关键字提供了 ArcGIS Pro 中地理处理工具常规 SQL 选项所没有的功能。

最后，应当注意的是，`sql_clause` 参数提供的许多功能都可以使用 Python 函数来实现。例如，如果将值读取为 Python 列表，可以使用内置的排序函数。以下代码展示了如何实现：

```
import arcpy
fc = "C:/Data/study.gdb/roads"
fields = "STREET_NAME"
mylist = []
with arcpy.da.SearchCursor(fc, fields) as cursor:
    for row in cursor:
        mylist.append(row[0])
mylist.sort()
print(mylist)
```

该脚本创建了一个新的空列表，在 `for` 循环中，使用 `append()` 方法将每条记录的值添加到列表中。然后使用 `sort()` 方法对列表进行排序。类似的方法可以用来实现其他 SQL 关键字的功能。

## 8.4 处理表和字段名称

处理多个数据集时，确定表和字段是否具有有效且唯一的名称非常重要。这在地理数据库中创建数据时尤为重要，以避免意外覆盖数据。第 6 章介绍的 `Exists()` 函数可以确定特定表在给定工作空间中是否唯一，但还有其他几个函数可以确保数据库完整性。

表必须具有有效的名称，这意味着名称不能包含无效字符（如空格）或以无效字符开头（如数字）。`arcpy.ValidateTableName()` 函数可以获取特定工作空间的有效表名。该函数的语法是

```
arcpy.ValidateTableName(name, {workspace})
```


 
该函数接受一个表名和一个工作空间，并返回该工作空间下的有效表名。如果表名已经有效，函数将返回与输入相同的字符串。如果输入名称包含无效字符，则会被替换为下划线（`_`）。特定数据库还可能存在保留字，这些保留字不能用于表名（例如单词 "table" 本身）。

例如，以下脚本确定 `new roads` 是否为文件地理数据库的有效表名：

```
import arcpy
tablename = arcpy.ValidateTableName("new roads", "C:/Data/study.gdb")
print(tablename)
```

在此示例中，表名返回值为 `new_roads`。添加了下划线，因为表名不能包含空格。在将数据从禁止的位置移动到地理数据库时，通常需要验证表名。例如，以下代码使用复制要素工具将文件夹中的所有 shapefile 复制到地理数据库。使用 `baseName` 属性从文件名中移除 `.shp` 文件扩展名，并在将 shapefile 复制到要素类之前验证名称，如下所示：

```
import arcpy
import os
arcpy.env.workspace = "C:/Data"
outworkspace = "C:/Data/study.gdb"
fclist = arcpy.ListFeatureClasses()
for shapefile in fclist:
    fcname = arcpy.Describe(shapefile).baseName
    newfcname = arcpy.ValidateTableName(fcname, outworkspace)
    outfc = os.path.join(outworkspace, newfcname)
    arcpy.CopyFeatures_management(shapefile, outfc)
```

关于此示例需要注意的一点是，脚本实际上使用了两个工作空间。第一个工作空间通过 `arcpy.env.workspace` 设置为 `C:\Data`。该工作空间可以列出此文件夹中的所有要素类。但是，复制的目标位置是地理数据库，即 `C:\Data\study.gdb`，这是第二个工作空间。无法同时使用 `arcpy.env.workspace` 设置两个工作空间，因此为了避免直接输入第二个工作空间的完整路径，将路径赋值给一个变量。还要注意，第二个工作空间用于 `ValidateTableName()` 函数的第二个参数，以确保使用正确的工作空间类型（即地理数据库）来验证表名。

另一种方法是在第一个工作空间不再需要后（即要素类列表（即 shapefile）创建完成后），使用 `arcpy.env.workspace` 设置第二个工作空间。替代方案如下：

```
import arcpy
arcpy.env.workspace = "C:/Data"
fclist = arcpy.ListFeatureClasses()
arcpy.env.workspace = "C:/Data/study.gdb"
for shapefile in fclist:
    fcname = arcpy.Describe(shapefile).baseName
    outfc = arcpy.ValidateTableName(fcname)
    arcpy.CopyFeatures_management(shapefile, outfc)
```

这些代码示例还说明 `ValidateTableName()` 适用于要素类，而不仅仅是名称可能暗示的独立表。

类似的方法可以应用于字段名，使用 `arcpy.ValidateFieldName()` 函数。字段名必须有效才能添加，因此如果不先验证字段名，脚本可能会在运行时失败。该函数的语法为

```
arcpy.ValidateFieldName(name, {workspace})
```

`ValidateFieldName()` 函数接受一个字段名和一个工作空间，并返回该工作空间下的有效字段名。无效字符会被替换为下划线。以下代码验证新字段的名称，然后使用返回值通过添加字段工具添加新字段：

```
import arcpy
import os
fc = "C:/Data/roads.shp"
fieldname = arcpy.ValidateFieldName("NEW%^", os.path.dirname(fc)))
arcpy.AddField_management(fc, fieldname, "TEXT", "", "", 12)
```

在此示例中，字符串 `"NEW%^"` 被替换为 `"NEW__"`。

与 `ValidateTableName()` 函数类似，`ValidateFieldName()` 函数不会判断字段名是否已存在，因此脚本仍可能失败，或现有字段仍可能被覆盖。要判断字段名是否已存在，可以使用 `ListFields()` 函数创建表或要素类中字段的列表，然后将新字段名与此列表进行比较。

判断表名是否已存在的另一种方法是使用 `arcpy.CreateUniqueName()` 函数。该函数通过在输入名称后附加数字，在指定工作空间中创建唯一名称。此数字会递增，直到名称唯一为止。例如，如果名称 "Clip" 已存在，`CreateUniqueName()` 函数会将其更改为 "Clip0"；如果此名称也已存在，函数会将名称更改为 "Clip1"，依此类推。该函数只能在工作空间内创建唯一的表名，不适用于字段名。例如：

```
import arcpy
arcpy.env.workspace = "C:/Data"
unique_name = arcpy.CreateUniqueName("buffer.shp")
arcpy.Buffer_analysis("roads.shp", unique_name, "100 FEET")
```

当此代码首次运行且文件 `buffer.shp` 不存在时，生成的要素类名为 `buffer.shp`。当代码再次运行时，生成的要素类名为 `buffer0.shp`。该函数提供了使用 `env` 类的 `overwriteOutput` 属性覆盖现有文件的替代方案。

您可能会注意到，ArcGIS Pro 中的大多数地理处理工具对话框使用类似的方法为输出数据集提供默认名称。例如，当对要素类运行裁剪工具时，默认输出是输入要素类名称后加 `_Clip`，如 `rivers_Clip`。当再次对同一要素类运行裁剪工具且工作空间未更改时，默认名称变为 `rivers_Clip1`。

## 8.5 解析表名和字段名

ArcGIS Pro 地理处理环境始终对要素类和表使用完全限定名称。例如，要处理名为 `roads` 的要素类，地理处理工具不仅必须知道名称，还必须知道路径、数据库名称和数据所有者。在处理地理数据库时，这些信息至关重要。将数据集的完全限定名称拆分为其组成部分通常称为**解析**。可以使用 `arcpy.ParseTableName()` 函数来完成此任务。该函数的语法为

```
arcpy.ParseTableName(name, {workspace})
```

`ParseTableName()` 函数返回单个字符串，其中数据库名称、所有者名称和表名称之间用逗号分隔。例如，以下代码对要素类列表使用 `ParseTableName()` 函数获取完全限定名称的组成部分，然后将这些组成部分拆分为列表：

```
import arcpy
arcpy.env.workspace = "C:/Data/study.gdb"
fcs = arcpy.ListFeatureClasses()
for fc in fcs:
    fullname = arcpy.ParseTableName(fc)
    namelist = fullname.split(", ")
    databasename = namelist[0]
    ownername = namelist[1]
    fcname = namelist[2]
    print(databasename)
    print(ownername)
    print(fcname)
```

类似的方法可用于使用 `arcpy.ParseFieldName()` 函数将表中字段的完全 qualified 名称拆分为其组成部分。该函数返回一个字符串，其中数据库名称、所有者名称、表名称和字段名称之间用逗号分隔。

## 8.6 用于字段计算的 Python 表达式

除了使用 ArcPy 编写地理处理和其他工作流的脚本外，Python 还用于 ArcGIS Pro 的其他部分。多个工具使用 Python 编写表达式作为工具参数之一。这些工具包括计算字段、计算字段和计算值。

以计算字段工具为例，它是典型 GIS 工作流中使用最广泛的工具之一。

![计算字段工具对话框。](img/ch08_fig002.jpg)


 
"计算字段"工具用于计算表中某个字段的值。它可以是一个对所有记录都相同的单一值，也可以基于其他字段的值，包括使用多种运算符。在此语境下，"计算"不仅仅是对数值的操作，还包括其他数据类型，如字符串、日期和几何。

"计算字段"工具支持四种表达式类型：Python、Arcade、SQL 和 VBScript。Python 是默认选项，也是使用最广泛的。Arcade 是 Esri 专门为 ArcGIS 平台编写的表达式语言。Arcade 具有与其他脚本语言（如 Python 和 JavaScript）部分相同的功能，但它的安全漏洞更少。由于与通用脚本语言相比，Arcade 仅用于少数特定任务，因此它也相对简单。本节末尾包含一个在 Python 脚本中使用 Arcade 表达式的示例。SQL 表达式仅受 ArcGIS Online 中托管的要素服务和企业级地理数据库支持，此处不做讨论。

使用"计算字段"工具时，待计算的字段必须已经存在，且现有值将被覆盖。

最简单的表达式示例是为每条记录输入相同的值。例如，要向字段中写入字符串，表达式由一个 Python 字符串组成：

```
TEXTFIELD = "Sample text"
```

可以使用双引号或单引号。不带引号的字符串会导致错误。完成的工具对话框如下图所示。

![已完成输入参数和 Python 表达式的"计算字段"工具对话框。](img/ch08_fig003.jpg)

在完成的工具对话框中，你选择感兴趣的字段作为"字段名称"参数——例如，`TEXTFIELD`。一旦选择了字段，字段名称就会显示在表达式框的顶部——即 `TEXTFIELD =`。然后你可以在其下方输入表达式。例如，要输入表达式 `TEXTFIELD = "Sample text"`，你只需输入 `"Sample text"` 作为表达式，因为 `TEXTFIELD =` 部分已经是工具对话框的一部分。在下面的示例中，包含完整的表达式以显示字段名称。

![已完成的 Python 表达式 TEXTFIELD = "Sample text"。](img/ch08_fig004.jpg)

要向字段中写入数字，表达式由整数或浮点数组成：

```
NUMFIELD = 123.456
```

字段的数据类型很重要，因为它决定了哪些值是有效的。例如，`TEXT` 字段可以包含字符串和数字（作为字符串），但数字字段（`SHORT`、`LONG`、`FLOAT`、`DOUBLE`）不能包含字符串。理解数据类型是相关的，因为"计算字段"工具的内置验证不会考虑字段的数据类型。当你点击验证图标（绿色对勾）时，表达式会在不考虑字段数据类型的情况下进行验证。因此，表达式可能是有效的（即使用正确的 Python 语法），但工具运行时会出错，因为数据类型没有意义。例如，考虑将字符串写入数字字段：

```
NUMFIELD = "TEST"
```

该表达式被认为是有效的，但运行工具会失败并报告错误：

```
Failed on input OID 1, could not write value 'TEST' to output field NUMFIELD.
```

许多表达式不是由每条记录的相同值组成，而是使用其他字段的值。例如，你可以复制现有字段的值而不做任何更改。表中的字段必须使用由感叹号包围的字段名来引用，如下所示：

```
TEXTFIELD = !CODE!
```

该表达式将 `CODE` 字段的值复制到工具中选择的字段——即 `TEXTFIELD`。

感叹号的使用需要一些时间来适应，因为这是这些表达式中引用字段的独特方式。你正在编写 Python 代码，但为了让代码使用现有字段，你必须使用感叹号。这种语法在常规 Python IDE 中不起作用。

你可以使用运算符进行计算。考虑一个名为 `ACRES` 的字段，它使用 `Shape_Area` 字段中以平方英尺为单位的值进行计算。转换计算如下：

```
ACRES = !Shape_Area! / 43560
```

可以使用所有常规的 Python 运算符，包括加法（`+`）、减法（`−`）、乘法（`*`）、除法（`/`）、整除（`//`）、取模（`%`）和幂运算（`**`）。你可以添加空格以提高可读性，但空格不会影响表达式。除了使用感叹号引用现有字段名外，适用常规的 Python 语法。

处理字符串时，可以使用字符串方法来操作值。字符串方法使用 Python 常规的 `<对象>.<方法>` 点表示法，其中对象是引用字段。例如，以下代码将引用字段的值创建为小写字符串：

```
TEXTFIELD = !CODE!.lower()
```

还可以使用索引和切片。以下示例仅复制现有字符串的前三个字符：

```
TEXTFIELD = !CODE![:3]
```

你还可以使用 Python 的几个内置函数，包括 `max()`、`min()`、`round()` 和 `sum()`。以下示例从字段列表中计算最大值：

```
max([!NUM1!, !NUM2!, !NUM3!])
```

Python 的内置模块可以直接使用，包括 `math`。考虑一个名为 `VALUE` 的现有字段，其数字必须进行对数转换，或转换为其对数值，且新数字必须写入名为 `LOG_VALUE` 的字段：

```
LOG_VALUE = math.log(!VALUE!)
```

Python 的许多其他内置模块对于创建表达式很有用，包括 `datetime`、`random`、`time` 等。你不需要像脚本中那样先导入这些模块才能在表达式中使用它们。

除了处理表中现有字段的值外，你还可以使用几何对象的属性。这类似于第 9 章中详细解释的游标中使用 `SHAPE@` 令牌。例如，以下表达式使用 `area` 属性将每个要素的面积写入名为 `AREA` 的字段：

```
AREA = !Shape.area!
```

请注意，此版本与前面的 `!Shape_Area!` 不同，后者引用名为 `Shape_Area` 的字段，该字段是任何多边形地理数据库要素类字段的一部分。前面的表达式通过 `Shape` 字段引用几何对象，然后使用面积属性。

单位转换是内置的，这很方便。以下代码直接计算以英亩为单位的面积：

```
ACRES = !Shape.area@acres!
```

其他属性包括 `type`、`extent`、`centroid`、`firstPoint`、`lastPoint`、`length`、`isMultipart` 和 `partCount`。例如，以下表达式确定每个要素的部分数，并将此数字写入名为 `PCOUNT` 的字段：

```
PCOUNT = !Shape.partCount!
```

许多典型表达式可以写成单行代码。更复杂的表达式可以使用代码块来构建。此功能允许你在 Python 中编写自定义函数以执行更复杂的计算。

以下示例说明了如何编写此类函数。表达式调用函数并传递参数。在以下示例中，自定义函数名为 `m2_to_ft2`，参数是要素面积（以平方米为单位）的浮点数。该函数将面积从平方米转换为平方英尺。

```
Area_SQFT = m2_to_ft2(!Shape.area!)
```

此函数使用 `math` 模块，因此必须在代码块中导入此模块，如下所示：

```
import math
```


 [ Translation ]


自定义函数在代码块中使用 `def` 关键字定义，后跟函数名称以及括号中的参数（如有）。在本例中，参数是要素面积。以下示例中该变量称为"area"，但也可以命名为其他名称：

```
def m2_to_ft2(area):
```

包含 `def` 语句的代码行以冒号结尾，其后是缩进的代码块，用于执行函数本身。在本示例中，将平方米面积转换为平方英尺。该值必须使用 `return` 语句从函数中返回，如下所示：

```
 return math.pow(3.2808, 2) * area
```

完整的表达式和代码块如图所示。

![使用与文本相同的代码将平方米面积转换为平方英尺的表达式和代码块。](img/ch08_fig005.jpg)

确定平方英尺面积也可以使用单行表达式完成，但该示例说明了代码块的工作原理。

下面是一个更复杂的示例，使用现有文本字段的值来分配数值代码。这类似于栅格重分类，但应用于表格值。在该示例中，使用 `if-else` 结构为唯一土地利用类别分配整数值。表达式引用包含描述性类别的现有 `LU_TXT` 文本字段，数值写入 `LU_NUM` 字段。表达式为：

```
LU_NUM = reclass(!LU_TXT!)
```

代码块如下：

```
def reclass(landuse):
    if (landuse == "GOVERNMENT"):
        return 1
    elif (landuse == "INSTITUTIONAL"):
        return 2
    else:
        return 3
```

在大多数情况下，在表达式或代码块中运行代码会产生相同的结果。一个例外是处理随机数时。考虑创建 0 到 100 之间随机数的 Python 代码：

```
random.random() * 100
```

可以将此代码作为表达式运行，将结果写入字段：

```
RAND100 = random.random() * 100
```

虽然此代码生成随机数，但由于 `random` 模块的 `random()` 函数只被调用一次，每条记录的结果相同。如何为每条记录获取不同的随机数？这就需要自定义函数。表达式为：

```
RAND100 = rand()
```

此表达式调用名为 `rand()` 的自定义函数，但不传递任何参数。代码块如下：

```
import random
def rand():
    return random.random() * 100
```

代码看起来相同，但通过使用自定义函数，`random()` 函数会为表中的每条记录调用。

这些代码块可能变得复杂。可以将代码导出为 `.cal` 文件，这些 `.cal` 文件可以稍后再次导入。`.cal` 文件是一个文本文件，包含表达式和代码块的内容，格式化为可导入。虽然 `.cal` 文件不是 Python 脚本文件，但可以将其作为文本文件打开并处理其中的 Python 代码。

前面的示例已经说明可以在表达式中使用几何对象。不仅可以读取属性，还可以修改它们。以下示例说明如何使用代码块将点要素的 x 坐标按一定距离平移。

要使用几何对象，字段名称必须设置为 `Shape` 字段。此语法类似于使用 `SHAPE@` 设置游标。表达式调用自定义函数：

```
Shape = shift(!Shape!)
```

代码块定义了一个自定义函数，将 x 坐标平移 25 个单位（坐标系的单位）：

```
def shift(shape):
    point = shape.getPart(0)
    point.X += 25
    return point
```

这段代码需要一些解释。首先，使用 `Shape` 字段意味着引用实际的几何对象，而不仅仅是属性。引用几何对象是必需的，因为要修改要素的几何形状。其次，几何对象被传递给函数。第三，理论上，要素可能由多个部分组成，因此使用 `getPart()` 方法并指定索引零 `[0]`，以获取几何的第一部分（也是唯一部分），即一个点。最后，平移点要素的 x 坐标，并返回新的点。

由于计算字段工具会修改数据，几何编辑会以类似于属性值的方式写入要素类。

此代码块相对复杂，同样的任务可以使用游标完成。第 9 章将更深入地 revisit 使用游标读写几何。

计算字段工具对话框的"辅助工具"部分内置了几个有用的元素，可帮助编写表达式和代码块。此部分列出了常用的代码元素，如 `math` 模块的函数（例如 `math.log()`）和字符串对象的方法（例如 `lower()`）。该部分还包括帮助编写代码块的元素，包括 `if-else`、`for`、`while` 等，以及常见任务的模板。例如，有一个创建顺序号的代码块模板。表达式调用自定义函数，如下所示：

```
NEWID = SequentialNumber()
```

代码块定义自定义函数，如下所示：

```
rec = 0
def SequentialNumber():
    global rec
    pStart = 1
    pInterval = 1
    if (rec == 0):
        rec = pStart
    else:
        rec = rec + pInterval
    return rec
```

代码使用 `global` 关键字，使得可以修改当前作用域之外的变量。通过在函数内部将变量 `rec` 定义为全局变量，该变量可以在函数外部使用。

结果如图所示。

![使用与文本相同的代码创建顺序号的表达式和代码块。](img/ch08_fig006.jpg)

更多示例可在 ArcGIS Pro 帮助页面的"计算字段 Python 示例"主题下找到。

到目前为止的示例展示了如何在计算字段工具的工具对话框中编写 Python 表达式。由于这是一个常规的地理处理工具，它也是 ArcPy 中的一个函数。该工具的语法如下：

```
CalculateField(in_table, field, expression, {expression_type}, 
               {code_block}, {field_type}, {enforce_domains})
```

语法并不完全遵循工具对话框的设计，因为表达式类型在语法中列在表达式之后，但在工具对话框中显示在表达式之前。这是因为表达式类型有默认值——即 Python。请注意，在工具对话框中表达式类型被称为 Python，但在脚本中使用该函数时，正确的表达式类型应写为 `PYTHON3`。由于它是默认值，通常不需要使用它。

考虑前面将值从一个字段复制到另一个字段的示例。以下脚本向要素类添加一个新的文本字段，并使用计算字段工具将现有字段 `CODE` 的值复制到新字段，如下所示：

```
import arcpy
arcpy.env.workspace = "C:/Demo/City.gdb"
fc = "parcels"
arcpy.AddField_management(fc, "NEWCODE", "TEXT", "", "", "20")
arcpy.CalculateField_management(fc, "NEWCODE", "!CODE!")
```

前面讨论的任何表达式也可以使用。然而，使用代码块略有不同，因为代码块包含多行。解决方案是使用跨多行的字符串变量，使用三引号，如下所示：


 
 ```
import arcpy
arcpy.env.workspace = "C:/Demo/City.gdb"
fc = "parcels"
arcpy.AddField_management(fc, "LU_NUM", "SHORT")
expression = "reclass(!LU_TXT!)"
codeblock = """
def reclass(landuse):
    if (landuse == "GOVERNMENT"):
        return 1
    elif (landuse == "INSTITUTIONAL"):
        return 2
    else:
        return 3"""
arcpy.CalculateField_management(fc, "LU_NUM", expression, "", 
                                codeblock)
```

虽然可以使用"计算字段"工具更新字段值，但另一种替代方案是使用更新游标。例如，在前面的示例中，根据`LU_TXT`字段的值更新`LU_NUM`字段，你可以对这两个字段设置更新游标，然后使用类似的`if-else`结构来分配新值。

作为对比，使用更新游标的代码解决方案如下：

```
import arcpy
arcpy.env.workspace = "C:/Demo/City.gdb"
fc = "parcels"
arcpy.AddField_management(fc, "LU_NUM", "SHORT")
with arcpy.da.UpdateCursor(fc, ["LU_TXT", "LU_NUM"]) as cursor:
    for row in cursor:
        if row[0] == "GOVERNMENT":
            row[1] = 1
        elif row[0] == "INSTITUTIONAL":
            row[1] = 2
        else:
            row[1] = 3
        cursor.updateRow(row)
```

两种解决方案同样有效，不过使用更新游标的方案更简洁，因为它不需要创建自定义函数。

有必要简要提及一下 Arcade，因为 Arcade 表达式可以在 Python 脚本中使用。考虑前面的示例，其中对字段进行对数变换。此任务可以使用"计算字段"工具中的以下 Python 表达式来完成：

```
LOG_VALUE = math.log(!VALUE!)
```

Arcade 表达式也引用字段名，但字段名前需要加上`$feature`。Arcade 有许多内置函数，包括`log()`。完成相同计算的 Arcade 表达式如下：

```
LOG_VALUE = log($feature.VALUE)
```

除了语法差异之外，在"计算字段"工具中编写 Arcade 表达式时，你只需使用一块代码，而不是分别输入表达式和代码块。在工具对话框中，该代码如下图所示。

![Calculate Field tool dialog box with an Arcade expression that is the same as in the text.](img/ch08_fig007.jpg)

你也可以在脚本中使用 Arcade 表达式，如下所示：

```
import arcpy
arcpy.env.workspace = "C:/Demo/City.gdb"
fc = "parcels"
expression = "log($feature.VALUE)"
arcpy.CalculateField_management(fc, "LOG_VALUE", expression, 
                                "ARCADE")
```

在 Python 脚本中使用 Arcade 表达式几乎没有优势，而且它们可以很容易地用 Python 稍作修改后重写。但此功能使得重用已有的、更复杂的 Arcade 表达式成为可能。

## 8.7 处理文本文件

到目前为止，本书中处理的大多数数据，如路径、值、值列表等，都位于脚本内部或 GIS 格式的数据文件中，例如 shapefile、地理数据库和数据库表。然而，在许多情况下，数据也位于纯文本文件或其他表格数据格式中。Python 有多个函数可用于处理不同的格式。在许多情况下，这些文件来自其他应用程序，而 Python 可用于操作这些文件以在 ArcGIS Pro 中使用。本节介绍纯文本文件（`.txt`）的使用。

你可以使用`open()`函数打开文本文件，其语法如下：

```
open(name, {mode}, {buffering})
```

唯一必需的参数是文件名，该函数返回一个文件对象。例如，以下代码从磁盘打开一个现有的文本文件：

```
f = open("C:/Data/sample.txt")
```

仅使用文件名作为参数会返回一个可供读取的文件对象。如果你想执行其他操作，例如写入文件，则必须通过指定模式来明确说明。最常见的模式值如下：

`r`：读取模式

`w`：写入模式

`+`：读/写模式（添加到其他模式）

`b`：二进制模式（添加到其他模式——例如，`rb`、`wb`等）

`a`：追加模式

如果未提供模式参数，则默认使用读取模式。写入模式允许你向文件写入。读/写模式可以添加到任何其他模式，以表示允许读取和写入。二进制模式允许你更改文件的处理方式。默认情况下，Python 假设你处理的是包含字符的文本文件。如果你正在处理其他类型的文件，例如图像，你可以在模式中添加`b`——例如，`"rb"`。追加模式意味着写入文件的任何数据都会自动添加到文件末尾。

`buffering`参数控制文件的缓冲。使用缓冲时，Python 可能会使用内存而不是磁盘空间来提高性能。对于中等大小的文件，通常不需要缓冲。

要创建新的文本文件，你可以使用`open()`函数并指定写入模式：

```
f = open("C:/Data/mytext.txt", "w")
```

存在多个文件方法来操作文本文件的内容，包括`write()`、`read()`和`close()`。考虑以下示例：

```
f = open("C:/Data/mytext.txt", "w")
f.write("Geographic Information Systems")
f.close()
```

运行此代码会创建一个新的文件对象。如果文件`mytext.txt`已经存在，现有文件将被覆盖，因此请谨慎操作。如果你以这种方式在脚本中创建文件供他人使用，可能需要添加检查以确定文件是否已存在。`write()`方法将字符串写入文件，`close()`方法关闭文件（并保存其内容）。

读取文件的代码如下：

```
f = open("C:/Data/mytext.txt")
f.read()
```

结果是

```
'Geographic Information Systems'
```

如果只是打开文件以读取其内容，则无需指定模式，因为读取模式是默认的。`read()`方法用于读取文本文件的内容。当未指定参数时，脚本读取文件的整个内容。可以提供可选参数来指示要读取的字符数。

大多数文本文件由多行组成，可以使用多个文件方法来处理行。你可以使用`readline()`方法读取单行。要读取文件的所有行并将它们作为列表返回，可以使用`readlines()`方法。

接下来，看一些示例。考虑如下图所示的文本文件。

![Text file called sqltext.txt in Notepad, with the words Structured, Query, and Language, each on a separate line.](img/ch08_fig008.jpg)

读取此文件的内容可以通过多种方式实现，首先从`read()`方法开始，如下所示：

```
f = open("C:/Data/sqltext.txt")
f.read()
```

结果是

```
'Structured\nQuery\nLanguage'
```

请注意，`read()`方法读取所有行并将结果作为单个字符串返回。返回文本文件中的行分隔符是字符`\n`。

接下来是`readline()`方法。例如：

```
f = open("C:/Data/sqltext.txt")
f.readline()
```

结果是

```
'Structured\n'
```

再次运行：

```
f.readline()
```

结果是

```
'Query\n'
```

再次运行：

```
f.readline()
```

结果是

```
'Language'
```

`readline()`方法从文本文件中读取下一行并将其作为字符串返回。继续使用`readline()`方法会返回后续的行。行分隔符（`\n`）也会返回。

最后，`readlines()`方法读取文件中的所有行并将结果作为列表返回。例如：

```
f = open("C:/Data/sqltext.txt")
f.readlines()
```

结果是


 
 ```
['Structured\n', 'Query\n', 'Language']
```

使用`write()`和`writelines()`方法可以实现多行文件的写入。要添加新行，必须使用行分隔符（`\n`）。例如：

```
f = open("C:/Data/tintext.txt", "w")
f.write("Triangulated\nIrregular\nNode")
f.close()
```

运行此代码会创建一个包含三行的新文本文件，如图所示。

![记事本中名为 tintext.txt 的文本文件，包含 Triangulated、Irregular 和 Node 三个词，每个词各占一行。](img/ch08_fig009.jpg)

`writelines()`方法可用于修改某一行的字符串。例如：

```
f = open("C:/Data/tintext.txt")
lines = f.readlines()
f.close()
lines[2] = "Network"
f = open("C:/Data/tintext.txt", "w")
f.writelines(lines)
f.close()
```

在此示例中，`readlines()`方法用于将文本文件的内容以列表形式返回。然后关闭文件，并为列表中的一个元素赋予新值。再次以写入模式打开文件，并使用`writelines()`方法更新该行的字符串值。运行此代码后，文本文件如图所示。

![记事本中名为 tintext.txt 的文本文件，包含 Triangulated、Irregular 和 Network 三个词，每个词各占一行。](img/ch08_fig010.jpg)

请记住，新行不会自动添加，这意味着您必须自己使用行分隔符（`\n`）来添加。

通常，您应该通过调用`close()`方法来关闭文件。当以读取模式打开文件时，调用此方法并不关键，因为当您退出使用该文件的程序时，文件对象会自动关闭。

处理文件时，逻辑上的第一步是打开文件。如前面的示例所示，打开文件通常使用内置的`open()`函数完成。接下来需要学习的是如何正确关闭文件。通常，当脚本终止时，已打开的文件会自动关闭，但无法确切知道这何时发生。这种不确定状态可能导致不良行为。关闭文件还可以防止文件被不必要地锁定。写入文件时，完成后应始终关闭它，因为 Python 可能会将您写入的数据缓存在内存中，如果程序崩溃，数据可能根本无法写入。因此，在脚本中正确关闭文件是一种良好的做法。

关闭文件的另一种方法是使用`with`语句，其形式如下：

```
with open(<file>) as <variable>:
    <code to process file>
```

`with`语句会在`with`代码块完成后自动关闭文件，即使发生错误也是如此。这种情况下不需要使用`close()`方法。因此，强烈建议在打开文件时使用`with`语句。它使代码更简洁，并便于错误处理。基于前面的示例，以下代码使用`with`语句创建一个新的空文本文件并写入一些文本：

```
with open("C:/Data/with.txt", "w") as f:
    f.write("Use more with statements.")
```

可以使用`close()`方法关闭文件，如前面的示例所示。这种方法可以通过使用`try-finally`结构来增强健壮性。例如：

```
f = open("mytext.txt")
try:
    <code to process file>
finally:
    f.close()
```

使用`try-finally`结构可以确保无论前面代码行中出现任何错误，文件都会被关闭。

在前面的示例中，您了解了如何将新值写入特定行。使用 Python 修改文本文件是一种常用的技术。许多来自其他应用程序的数据文件都是文本格式，但不能直接被 ArcGIS Pro 使用。与其手动操作文本文件，不如使用 Python 来自动化此任务。在前面的示例中，在特定位置进行了更改。然而，更常见的是执行查找和替换搜索，以便在必要时对文本进行更改。

考虑以下包含地理坐标的文本文件示例：

```
ID: 1, Latitude: 35.099722, Longitude: -106.527550
ID: 2, Latitude: 35.133015, Longitude: -106.583581
ID: 3, Latitude: 35.137142, Longitude: -106.650632
ID: 4, Latitude: 35.093650, Longitude: -106.573590
```

为了使文件更易于使用，您希望它看起来如下所示：

```
1 35.099722 -106.527550
2 35.133015 -106.583581
3 35.137142 -106.650632
4 35.093650 -106.573590
```

一种方法是在文本编辑器中打开文件并执行查找和替换搜索。然而，同样可以直接在 Python 中完成。这需要您遍历文件的内容并重复执行相同的操作。您可以通过多种方式遍历文件。在大多数情况下，您可以坚持使用一种方法，但了解其他一些选项也很有用，尤其是在尝试理解他人的代码时。

虽然遍历单个字符可能很有用，但更常见的是遍历文本文件中的行。您可以通过多种方式遍历文本行。

首先，Python 中的文件可以直接在`for`循环中使用，以遍历其各行。代码如下：

```
with open("C:/Data/mytext.txt") as f:
    for line in f:
        <processing>
```

这段代码可能是遍历文本行最优雅的版本，因为代码简短，并且直接利用了可以遍历文件中各行这一特性。

也可以使用`readlines()`方法实现遍历。例如：

```
with open("C:/Data/mytext.txt") as f:
    while True:
        line = f.readline()
        if not line:
            break
        <processing>
```

对于相对较小的文件，您可以使用`read()`方法（将整个文件读取为字符串）或`readlines()`方法（将文件读取为字符串列表）一步读取整个文件。例如：

```
with open("C:/Data/mytext.txt") as f:
    for line in f.readlines():
        <processing>
```

使用`read()`方法或`readlines()`方法读取整个文件可能会占用过多内存。一种替代方法是使用`while`循环配合`readline()`方法。第二种替代方法是使用`fileinput`模块代替`open()`函数。该模块允许您创建一个可以在`for`循环中遍历的对象。以下示例使用`fileinput`模块的`input()`函数，这类似于使用 ArcPy 处理要素类和函数时使用游标：

```
import fileinput
with fileinput.input("C:/Data/mytext.txt") as f:
    for line in f:
        <processing>
```

使用哪种方法在很大程度上取决于个人偏好，但当文件可能较大时，通常使用`fileinput`。

现在您已经了解了遍历行的通用结构，是时候看一个实际示例并重新审视我们一直在使用的名为`coordinates.txt`的文本文件了，如图所示。

![记事本中名为 coordinates.txt 的文本文件，包含四行文本，包括 ID、纬度和经度的值，与前面的文本一致。](img/ch08_fig011.jpg)

假设您想将其简化为一个仅包含相关属性值并以空格分隔的文本文件，而不包含字段名称（`ID`、`Latitude`、`Longitude`）。您可以通过遍历各行并使用字符串的`replace()`方法来实现这一点。操作文本文件时，将结果保存到新文件是一种良好的做法。这样，如果代码未完全按预期执行，您不会丢失任何原始数据。


 
以下脚本以`read()`模式打开一个现有文件，并以`write()`模式创建一个新的输出文件。使用`for`循环遍历输入文件中的每一行。在随后的代码块中，`replace()`方法被使用了三次，用于从每一行中移除特定的字符串。生成的字符串被写入输出文件。代码如下：

```
with open("C:/Data/coordinates.txt") as input:
    with open("C:/Data/coordinates_clean.txt", "w") as output:
        for line in input:
            mystr = line.replace("ID: ", "")
            mystr = mystr.replace(", Latitude:", "")
            mystr = mystr.replace(", Longitude:", "")
            output.write(mystr)
```

该示例还展示了嵌套`with`语句的使用——第一个用于读取现有文本文件，第二个用于写入新的空文本文件。使用嵌套`with`语句的替代方法是将它们合并为单行代码，如下所示：

```
with open("C:/Data/coordinates.txt") as input, open(
          "C:/Data/coordinates_clean.txt", "w") as output:
```

使用合并语句减少了对额外缩进级别的需求，但代码行可能会变得冗长且复杂。

运行此代码后，结果如下图所示的文本文件。

![记事本中名为 coordinates_clean.txt 的文本文件，包含四行仅由数值组成、不含任何其他文本的内容。](img/ch08_fig012.jpg)

第 9 章展示了如何使用此类文本文件创建新的几何图形。

## 8.8 处理 CSV 文件

尽管文本文件被广泛使用，但它们通常缺乏标准化的格式。例如，如果你必须将文本文件转换为数据库表，通常需要打开每个文本文件以确定需要进行何种清理。作为替代方案，另一种广泛使用的格式是逗号分隔值（CSV）。顾名思义，CSV 文件由纯文本组成，没有任何格式，但感兴趣的值之间用逗号分隔。

下图展示了一个 CSV 文件示例。

![记事本中的 CSV 文件示例，包含由逗号分隔的数值行。](img/ch08_fig013.jpg)

该文件看起来像一个纯文本文件，但感兴趣的值之间用逗号分隔。值之间没有空格。CSV 文件可以通过将现有文本文件保存为`.csv`文件扩展名来创建，或者从电子表格或数据库应用程序中导出文件来创建。

如果你使用 Microsoft Office，在 Windows 操作系统中查看 CSV 文件可能会产生误导，因为它们显示为 Microsoft Excel CSV 文件。这是 Microsoft Office 使用的文件类型关联，CSV 文件与常规 Excel 文件并不相同。然而，当你在 Windows 文件资源管理器中双击 CSV 文件时，该文件会像 Excel 工作表一样打开。

![显示为 Excel 工作表的 CSV 文件。](img/ch08_fig014.jpg)

 glazed

CSV 文件可以通过使用内置的`csv`模块在 Python 脚本中使用。`csv`模块包含处理 CSV 文件所需的所有功能，最值得注意的是`csv.reader()`函数。

考虑以下读取 CSV 文件内容的示例：

```
import csv
with open("C:/Data/csv_example.csv") as f:
    reader = csv.reader(f)
    for row in reader:
        print(row)
```

结果如下：

```
['ID', 'POINT_X', 'POINT_Y']
['1', '510812.53', '3899995.64']
['2', '510594.00', '3899400.97']
['3', '509414.30', '3898450.97']
...
```

首先导入`csv`模块，并使用`with`语句中的`open()`函数打开 CSV 文件。接下来，`csv.reader()`函数逐行读取文件内容，即逐行或逐行读取。这类似于设置游标，尽管 ArcPy 使用游标类，而`csv.reader()`是一个函数。

`csv.reader()`函数使得遍历各行成为可能，对于每一行（或记录），该函数返回一个值列表。由于结果是列表，因此便于操作。例如，你可以使用索引获取 ID 值：

```
print(row[0])
```

类似地，你可以将坐标赋值给变量。此特定 CSV 文件的第一行有一个小问题。第一行包含一个标题，其中包括字段名称。虽然这是相关信息，但你不需要这些值来创建坐标对表。你可以在迭代之前使用 Python 内置的`next()`函数跳过第一行。该函数确保迭代从第二行开始，即坐标信息开始的位置。

以下代码读取 CSV 文件，跳过第一行，并将 ID 号和坐标赋值给变量：

```
import csv
with open("C:/Data/csv_example.csv") as f:
    reader = csv.reader(f)
    next(reader)
    for row in reader:
        ID = row[0]
        xcoord = row[1]
        ycoord = row[2]
        print(ID, xcoord, ycoord)
```

仅为确认，值打印如下：

```
1 510812.53 3899995.64
2 510594.00 3899400.97
3 509414.30 3898450.97
4 510486.66 3898251.44
...
```

打印仅作为另一个任务的临时占位符，例如使用坐标创建新要素。第 9 章将介绍此任务。

尽管 CSV 文件的内容可以直接使用 Python 进行操作，但使用表作为输入参数的地理处理工具通常接受 CSV 文件作为有效输入。例如，XY 表转点工具基于表中的 x,y 坐标创建新的点要素类，该表可以是 CSV 格式。以下代码展示了 XY 表转点工具的示例：

```
import arcpy
arcpy.env.workspace = "C:/Data"
csvfile = "csv_example.csv"
outfc = "testpoints.shp"
arcpy.XYTableToPoint_management(csvfile, outfc, "POINT_X", "POINT_Y")
```

尽管某些地理处理工具接受 CSV 文件作为输入，但能够直接在 Python 中读取和操作 CSV 文件为清理和处理其内容提供了更多选项。

## 要点回顾

* ArcPy 数据访问模块`arcpy.da`提供对编辑和使用游标操作数据的支持。
* 游标可以遍历表中的行。迭代通常使用`for`循环完成。
* 搜索游标遍历记录并查找感兴趣的要素。插入游标添加新记录并创建新要素。更新游标进行更改，包括修改属性值和删除记录。
* Python 中的 SQL 表达式可以使用搜索游标查询数据。在 Python 中使用 SQL 进行的查询使用 WHERE 子句。`AddFieldDelimiters()`函数有助于确保查询的正确语法。其他支持的 SQL 子句包括 DISTINCT、GROUP BY、ORDER 和 TOP。
* 可以使用`ValidateTableName()`和`ValidateFieldName()`函数分别验证表名和字段名。这些函数将所有无效字符转换为下划线（`_`）。`CreateUniqueName()`函数可以通过在现有名称后添加数字来创建唯一名称。
* 可以使用 ArcPy 解析函数`ParseTableName()`和`ParseFieldName()`将表名和字段名解析为单独的元素。
* Python 还用于在计算字段工具中编写表达式。这包括基于另一个现有字段计算字段值的基本表达式，以及使用代码块中自定义函数的更复杂计算。
* 文本文件的内容可以在 Python 中进行操作。`open()`函数创建文件对象，可以使用多种方法读取和写入文本，包括`read()`、`readline()`、`readlines()`、`write()`和`writelines()`。对文件更常见的操作之一是遍历其行以重复执行相同的操作，例如替换字符串以使文本文件更易于使用。


 
CSV 文件是处理表格数据时广泛使用的一种文本文件替代格式。可以使用 Python 内置的 `csv` 模块来读取 CSV 文件的内容。

## 关键术语

*   游标（cursor）
*   逗号分隔值（CSV）)
*   自定义函数（custom function）
*   数据锁（data lock）
*   转义字符（escape character）
*   独占锁（exclusive lock）
*   插入游标（insert cursor）
*   行分隔符（line separator）
*   对数转换（log-transformed）
*   模式（mode）
*   解析（parsing）
*   后缀子句（postfix clause）
*   前缀子句（prefix clause）
*   行（row）
*   搜索游标（search cursor）
*   共享锁（shared lock）
*   SQL 子句（SQL clause）
*   SQL 表达式（SQL expression）
*   SQL 关键字（SQL keyword）
*   SQL 语句（SQL statement）
*   结构化查询语言（SQL）)
*   三引号（triple quotes）
*   更新游标（update cursor）

## 复习问题

*   三种游标分别是什么，各自的作用是什么？
*   解释数据锁是如何产生的，以及如何移除它们。
*   编写 SQL 表达式时，为什么引号有时会成为问题？请说明解决此问题的策略。
*   在 ArcPy 函数中编写查询时，支持哪些 SQL 子句？
*   举例说明如何使用 ArcPy 函数验证数据集名称。
*   解释如何使用自定义函数通过"计算字段"工具执行字段计算。
*   描述在脚本中从文本文件或 CSV 文件读取数据的步骤。

# 第 9 章 处理几何图形

## 9.1 简介

本章介绍如何处理几何图形，包括如何从现有要素读取几何对象的属性，以及如何根据坐标信息创建新的几何对象。单个要素（如点、折线和多边形）可以分解为其顶点。几何图形通过由这些顶点的坐标列表创建几何对象来写入。能够读写几何图形可以实现对要素类、要素以及构成要素的部件和顶点的精细控制。

## 9.2 使用几何对象和令牌

要素类中的每个要素都由顶点组成。顶点是一对 x,y 坐标。这些顶点可以通过几何对象（如点、折线和多边形）来访问。可以通过在要素类的几何字段（通常名为 `Shape`）上设置游标来处理几何对象及其属性。设置游标时使用几何令牌代替字段名。以下示例展示了如何使用搜索游标通过 `SHAPE@` 令牌读取要素类的几何对象。

```
import arcpy
fc = "C:/Data/roads.shp"
with arcpy.da.SearchCursor(fc, "SHAPE@") as cursor:
    <processing>
```

回顾第 8 章，使用 `with` 语句处理游标是最佳实践，可以释放任何潜在的数据锁。或者，也可以不使用 `with` 语句编写相同的脚本，如下所示：

```
import arcpy
fc = "C:/Data/roads.shp"
cursor = arcpy.da.SearchCursor(fc, "SHAPE@") as cursor:
<processing>
```

如果不使用 `with` 语句，游标对象通常在脚本末尾删除，即 `del cursor`，不过对于搜索游标来说，删除不是必需的，因为它不会产生独占锁。

`SHAPE@` 令牌可以访问完整的几何对象及其所有属性。访问完整的几何对象可能很耗时。因此，处理大型数据集完整几何对象的脚本可能会变得相对较慢。如果，如果只需要几何的特定属性，可以使用特定的几何令牌作为快捷方式来访问这些几何属性。例如，`SHAPE@XY` 返回一个表示要素质心的 x,y 坐标元组，`SHAPE@LENGTH` 返回要素的长度。使用这些令牌通常比使用 `SHAPE@` 访问完整几何对象更快。以下示例计算折线要素类中所有要素的总长度：

```
import arcpy
fc = "C:/Data/roads.shp"
with arcpy.da.SearchCursor(fc, "SHAPE@LENGTH") as cursor
    length = 0
    for row in cursor:
        length += row[0]
        print(length)
```

在此示例中，搜索游标使用了 `SHAPE@LENGTH` 几何令牌。当只需要特定属性时，使用几何令牌就足够了。你可以将几何令牌视为访问特定属性的快捷方式。更复杂的操作以及创建新几何图形需要使用 `SHAPE@` 访问完整的几何对象。

## 9.3 理解几何对象

要素类中的每个要素由一个或多个定义点、折线或多边形要素的顶点组成。对于点要素类，每个点要素由单个顶点组成。折线和多边形要素由多个顶点组成。每个顶点是定义位置的一对 x,y 坐标。下图说明了点、折线和多边形如何在笛卡尔坐标空间中由顶点定义。这些示例仅为概念性的，不代表真实的坐标系。

![点、多边形和折线的顶点。](img/ch09_fig001.jpg)

<details id="31"><summary>描述</summary>

不同要素类型的顶点。点的顶点为 (2,4)；折线的顶点为 (1,2)、(2,1) 和 (4,1)；多边形的顶点为 (4,4)、(6,4)、(6,3)、(5,2) 和 (4,3)。</details>

ArcPy 有多个用于处理几何对象的类。首先，通用的 `arcpy.Geometry` 类用于创建几何对象。`Geometry` 类的一般语法如下：

```
arcpy.Geometry(geometry, inputs, {spatial_reference}, 
               {has_z}, {has_m})
```

`geometry` 参数将几何类型指定为字符串，即 point、polyline、polygon 或 multipoint。`inputs` 参数表示用于创建对象的坐标（即顶点）。这些顶点可以是 `Point` 或 `Array` 对象的形式，本节稍后将进行解释。

几何对象通常用于在内存中执行任务，而不是创建新的临时要素类或修改现有要素类。考虑以下示例代码，它使用 `Geometry()Geometry` 类来确定要素类中所有要素的总长度：


 
 ```
import arcpy
fc = "C:/Data/roads.shp"
geoms = arcpy.CopyFeatures_management(fc, arcpy.Geometry())
length = 0
for geom in geoms:
    length += geom.length
print(length)
```

关于这个示例，有几点观察值得注意。`Geometry`类有两个必需参数，但它们并未显式声明。相反，这些参数是隐式提供的，因为`arcpy.Geometry()`是地理处理工具的输出参数。因此，该代码适用于任何类型的几何。名为`roads.shp`的线要素类具有`length`属性，这在某种程度上是直观的，但同样的代码也适用于点和面要素。对于面要素，结果是多边形要素周长的总和。对于点要素，结果为零。所有几何对象都具有相同的属性和方法，但有些不适用于特定类型，包括点要素的`area`和`length`。

尽管通用的`Geometry`类可以创建任何类型的几何，ArcPy 还有另外四个几何类：`MultiPoint`、`PointGeometry`、`Polygon`和`Polyline`。此外，ArcPy 还使用另外两个类来辅助构建几何：`Array`和`Point`。这些类之间的关系需要一些解释。

最基本的对象是`Point`对象，它使用`Point`类创建。该对象等效于单个顶点，用于创建所有其他几何对象。`Point`类的一般语法为

```
arcpy.Point({X}, {Y}, {Z}, {M}, {ID})
```

所有参数都不是必需的，这允许您创建一个空的`Point`对象，稍后填充其属性。然而，从逻辑上讲，除非您至少有一个 x,y 坐标对，否则使用`Point`对象是没有意义的。以下示例创建单个`Point`对象：

```
point = arcpy.Point(4.900160, 52.378424)
```

如示例所示，`Point`对象通常不过是一对 x,y 坐标。在此示例中，坐标代表荷兰阿姆斯特丹中央车站的纬度和经度，但重要的是要认识到空间参考不是`Point`类的一部分。

`Point`对象不是几何对象，但它可用于构建几何。此任务可以使用`PointGeometry`类完成。该类的一般语法为

```
arcpy.PointGeometry(inputs, {spatial_reference}, {has_z}, {has_m})
```

请注意，此语法与`Geometry`类的语法相同，除了几何参数——对于此类，几何参数在其几何对象类型中是隐含的，即点要素。`PointGeometry`类具有空间参考参数。以下代码说明了`Point`对象如何使用`PointGeometry`类构建几何对象：

```
point = arcpy.Point(4.900160, 52.378424)
pointgeo = arcpy.PointGeometry(point, 4326)
```

空间参考由地理坐标系（`GCS`）的工厂代码指示，该坐标系使用世界大地测量系统 1984（`WGS84`）基准。作为替代，可以使用名称`"GCS_WGS_1984"`。一旦创建了几何对象，它就可以用于地理处理操作或在要素类中创建新要素。第 9.7 节和第 9.9 节讨论了这些示例。

重要的是要认识到`Point`和`PointGeometry`对象之间的区别。`Point`对象不过是一对 x,y 坐标，具有有限数量的属性和方法。例如，无论坐标的性质如何，它都没有空间参考。`PointGeometry`对象是几何对象，因此具有更多数量的属性和方法，包括空间参考。

线要素和面要素由多个顶点组成，使用两个或多个`Point`对象构建。为了方便处理多个`Point`对象，ArcPy 使用`Array`类。该类专门用于构建线和多边形几何对象。以下示例显示如何使用两个`Point`对象创建一个`Polyline`对象：

```
point1 = arcpy.Point(0, 0)
point2 = arcpy.Point(100, 100)
array = arcpy.Array([point1, point2])
polyline = arcpy.Polyline(array)
print(polyline.length)
```

结果输出`141.4213562373095`。

在此示例中，`Array`对象使用两个`Point`对象的列表创建。从概念上讲，`Array`对象类似于列表，但它专门用于存储`Point`对象，而不是其他类型的元素。`Array`对象创建单个`Polyline`对象。因为它是几何对象，您可以处理其属性，例如`length`。由于未设置空间参考，`length`属性的单位未定义。

您可以创建多个几何对象，并直接使用几何对象的方法进行比较。例如，以下代码创建两个`Polyline`对象并确定它们是否相交：

```
import arcpy
point1a = arcpy.Point(0,0)
point1b = arcpy.Point(100, 100)
point2a = arcpy.Point(100, 0)
point2b = arcpy.Point(0, 100)
array1 = arcpy.Array([point1a, point1b])
array2 = arcpy.Array([point2a, point2b])
polyline1 = arcpy.Polyline(array1)
polyline2 = arcpy.Polyline(array2)
print(polyline1.crosses(polyline2))
```

结果输出`True`，因为两条线在位置(50, 50)处相交。

尽管这两条线很简单，且未使用真实世界的坐标系，但它们说明了几何对象的多功能性。几何属性和几何对象之间的关系可以在不将任何文件写入磁盘且不运行任何地理处理工具的情况下确定。

创建`Polygon`对象的语法类似，但有效的面要素至少需要三个`Point`对象，如下所示：

```
import arcpy
point1 = arcpy.Point(0,0)
point2 = arcpy.Point(100, 0)
point3 = arcpy.Point(50, 50)
array = arcpy.Array([point1, point2, point3, point1])
polygon = arcpy.Polygon(array)
print(polygon.area)
```

此示例中的`Array`对象由四个`Point`对象组成，因为起始顶点被重复以确保正确闭合。这与在 ArcGIS Pro 中手动编辑要素时闭合多边形类似。

到目前为止的示例使用简单的要素，但它们说明了几何对象的关键点。坐标值用于以`Point`对象的形式创建顶点。这些`Point`对象用于使用`PointGeometry`类构建几何对象。多个`Point`对象使用`Array`类组合，该类用于使用`Polyline`和`Polygon`类构建几何对象。到目前为止的一个简化假设是几何对象仅由单个部分组成；第 9.5 节讨论了多部分对象。

使用几何对象有几个好处。首先，通过创建几何对象，您可以将要素写入要素类。典型场景是从坐标值表创建要素。其次，几何对象可用于地理处理操作。无需创建临时要素类来保存几何，您可以在内存中创建几何对象并直接在地理处理工具中使用它们。下一节将研究如何利用您对几何对象的理解来读取现有要素的属性；随后的一节将讨论如何将新几何写入要素类。

## 9.4 读取几何


 
 对几何对象的理解有助于读取几何数据。现有要素类的几何对象（及其顶点）可以使用搜索游标进行访问。搜索游标设置在几何字段上，可用于返回整个几何对象（即 `SHAPE@`）或通过几何令牌返回特定属性（例如 `SHAPE@LENGTH`）。使用搜索游标时，点要素返回一个 `PointGeometry` 对象，该对象由一个 `Point` 对象组成。其他要素类型（例如，折线和多边形）为每个要素返回多个 `Point` 对象。这些 `Point` 对象组织成折线和多边形的过程因要素可以具有多个部分而变得有些复杂。

在以下示例中，搜索游标和 `for` 循环遍历点要素类的各行。几何令牌检索点要素的 x,y 坐标，然后将其打印出来。脚本如下：

```
import arcpy
fc = "C:/Data/Demo.gdb/marinas"
with arcpy.da.SearchCursor(fc, ["SHAPE@XY"]) as cursor:
    for row in cursor:
        x, y = row[0]
        print("{0}, {1}".format(x,y))
```

请注意，在此示例中，`SHAPE@XY` 令牌返回一个坐标元组，这些坐标使用 `x, y = row[0]` 分配给变量 `x` 和 `y`。另一种替代方法是在设置游标时使用两个单独的令牌——即 `["SHAPE@X", "SHAPE@Y"]`，然后使用 `x = row[0]` 和 `y = row[1]`。

该要素类由点要素组成，如图所示。每个点都有一对 x,y 坐标。

![点要素。](img/ch09_fig002.jpg)

在该要素类上运行脚本会返回一系列 x,y 坐标对，如下所示：

```
3069300.0599277616, 10129811.119859427
3047366.5099629313, 10121935.790137678
3047945.780129835, 10126083.489847511
3049913.8099864274, 10129118.71999751
3056989.9798891693, 10125885.980071917
3058335.0999023467, 10133584.949910179
...
```

点要素类相对简单，因为每个要素只有一个 `Point` 对象。折线和多边形每个要素由多个 `Point` 对象组成。这些 `Point` 对象组织在一个 `Array` 对象中，如上一节所述。要处理这些 `Array` 对象，需要额外的迭代。在典型脚本中，`for` 循环遍历表中的行，第二个 `for` 循环遍历每个数组对象中的 `Point` 对象。

在以下示例代码中，`for` 循环遍历 shapefile 中的行。对于每一行，打印唯一标识符字段的值——没有它，就无法判断每个折线要素的起点和终点。对于每一行，获取一个几何对象，然后使用 `getPart()` 方法获取几何第一部分（也是唯一部分）的 `Point` 对象数组。下一节将更详细地讨论处理多个部分的问题。`for` 循环遍历 `Array` 对象中的所有 `Point` 对象并打印 x,y 坐标。代码如下：

```
import arcpy
arcpy.env.workspace = "C:/Data/Demo.gdb"
fc = "pipes"
with arcpy.da.SearchCursor(fc, ["OID@", "SHAPE@"]) as cursor:
    for row in cursor:
        print("Feature {0}: ".format(row[0]))
        for point in row[1].getPart(0):
            print("{0}, {1}".format(point.X, point.Y))
```

此示例代码假设不存在多部分要素。

另外，请注意使用字符串 `"OID@"` 来引用唯一标识符字段。该字段对于 shapefile 通常称为 `FID`，对于地理数据库要素类通常称为 `OBJECTID`。无需确定正在使用哪种数据格式，字符串 `"OID@"` 作为令牌指向唯一标识符，而不论字段名称如何。例如，如果对地理数据库要素类使用字符串 `"FID"`，搜索游标将返回错误 `RuntimeError: A column was specified that does not exist`。使用 `OID@` 使代码更加健壮。shapefile 与地理数据库要素类之间的另一个区别是，`FID` 值从 0 开始，而 `OBJECTID` 值从 1 开始。此编号系统与这里的代码示例无关，但打印输出将根据所使用的数据格式而略有不同。

pipes 要素类如图所示，为强调起见显示了顶点——这些顶点通常对于折线要素不可见。该要素类由三条折线组成，它们在一个位置具有重合的几何。

![三条折线要素，在一个位置具有重合几何，为强调起见显示了顶点。](img/ch09_fig003.jpg)

在前面的脚本运行于 pipes 要素类时，会打印三个要素中每个要素的顶点 x,y 坐标列表。表示管道交点的重合顶点为强调起见进行了阴影处理，如下所示：

```
Feature 1: 
3114489.914429754, 10071031.541552678
3114455.196651429, 10071041.880114675
Feature 2: 
3114457.9210554212, 10071051.170778498
3114455.196651429, 10071041.880114675
Feature 3: 
3114455.196651429, 10071041.880114675
3114435.4978719205, 10071047.747557
```

关于此脚本，还应注意其他几点。首先，`getPart()` 方法使用索引零，如 `getPart(0)`。该方法仅返回几何对象的第一个部分，其索引为 `[0]`。对于常规（即单部分）要素类，第一个部分也是唯一的部分。其次，该脚本可用于折线和多边形要素类，但不能用于点要素类。

读取几何数据的最后一个示例是针对多边形要素类。该脚本与前面的脚本基本相同，因为它适用于折线和多边形要素类。唯一的小改动在于打印输出的（可选）格式：

```
import arcpy
arcpy.env.workspace = "C:/Data/Demo.gdb"
fc = "parcels"
with arcpy.da.SearchCursor(fc, ["OID@", "SHAPE@"]) as cursor:
    for row in cursor:
        print("Feature {0}: ".format(row[0]))
        for point in row[1].getPart(0):
            print("{0:.2f}, {1:.2f}".format(point.X, point.Y))
```

打印格式使用格式代码来指定输出的精度。此处使用的格式代码为 `(0:.2f)` 和 `(1:.2f)`，其中 `2` 表示精度位数，`f` 表示浮点数。此格式代码将打印输出限制为两位小数，以使输出更易于阅读。

脚本中使用的要素类由单个地块组成，如下图所示，为强调起见添加了顶点。起始顶点以不同颜色显示。

![多边形要素，为强调起见显示了顶点，起始顶点以不同颜色显示。](img/ch09_fig004.jpg)

当脚本在 parcels 要素类上运行时，会打印顶点 x,y 坐标列表。

```
Feature 1: 
427837.21, 5450864.65
427837.80, 5450898.34
427842.31, 5450898.89
427846.84, 5450899.18
427851.39, 5450899.24
427859.98, 5450899.11
427859.42, 5450867.42
427837.21, 5450864.65
```

第一个和最后一个 x,y 坐标对相同，如高亮显示。对于多边形要素，起点和终点顶点是重合的，因此它们的坐标相同。

接下来的两节将回顾处理要素几何时的两个复杂情况：多部分要素和带孔洞的多边形。

## 9.5 处理多部分要素


 
要素类中的要素可以具有多个部分，使其成为<dfn id="PythonScr-9.xhtml_multipart_feature" class="calibre20">多部分要素（multipart features）</dfn>。当某个要素具有多个物理部分但仅有一组属性时，有时需要使用此类要素。多部分要素的经典例子是夏威夷州：每个岛屿都是一个独立的部分，但为了使夏威夷在属性表中显示为单条记录，这些部分必须构成一个单一要素。

![以面要素形式显示的夏威夷群岛。](img/ch09_fig005.jpg)

对于点要素，这些要素被称为<dfn id="PythonScr-9.xhtml_multipoint_feature" class="calibre20">多点要素（multipoint features）</dfn>；而对于折线和面要素，则被称为多部分要素。要确定某个要素是否为多部分要素，可使用几何对象的`isMultipart`属性。如果部分数量大于一，该属性将返回`True`值。几何对象的`partCount`属性返回要素的几何部分数量。然而，当要素类包含多部分要素时，并不意味着要素类中的每个要素都是多部分的。这就是为什么`isMultipart`和`partCount`等属性是几何对象（即每个单独要素）的属性，而非整个要素类的属性。

处理多部分几何的语法与处理单部分要素的语法类似。关键区别在于，对于多部分要素，每个要素返回的是包含多个`Point`对象数组的数组，而不是单部分要素的单个`Point`对象数组。因此，处理几何的脚本不仅必须遍历表的行，还必须遍历每个几何对象的部分，然后再遍历每个几何部分的`Point`对象数组。

以下示例代码说明了如何对折线和面要素类执行此迭代：

```
import arcpy
arcpy.env.workspace = "C:/Data/Demo.gdb"
fc = "multipart_features"
with arcpy.da.SearchCursor(fc, ["OID@", "SHA@"]) as cursor:
    for row in cursor:
        print("Feature {0}: ".format(row[0]))
        partnum = 1
        for part in row[1]:
            print("Part {0}:".format(partnum))
            for point in part:
                print("{0}, {1}".format(point.X, point.Y))
            partnum += 1
```

此脚本适用于单部分和多部分要素。对于单部分要素，部分数量为一，第二个`for`循环中的代码块对每个几何对象仅运行一次。对于多部分要素，第二个`for`循环中的代码块对每个部分重复执行。此脚本适用于折线和面要素类，但不适用于点要素类。

回想一下，前面的脚本使用了`getPart(0)`来将迭代限制为仅两次：第一次遍历要素类中的折线或面要素（或记录），第二次遍历每个要素的单个`Point`对象数组。此迭代仅在不存在多部分要素的假设下才能工作。然而，当可能存在多部分要素时，脚本还必须遍历每个要素的部分。

当应用于前面示例 quarter 中使用的单部分管道要素类时，输出如下：

```
Feature 1: 
Part 1:
3114489.914429754, 10071031.541552678
3114455.196651429, 10071041.880114675
Feature 2: 
Part 1:
3114457.9210554212, 10071051.170778498
3114455.196651429, 10071041.880114675
Feature 3: 
Part 1:
3114455.196651429, 10071041.880114675
3114435.4978719205, 10071047.747557
```

该脚本打印要素 ID 和部分编号，然后是每个部分的顶点。对于单部分要素，部分编号始终为 1。然而，当在具有多部分要素上运行脚本时，每个部分的顶点会分别打印。例如，当脚本应用于夏威夷州的要素类（所有岛屿都是一个多部分要素的一部分）时，输出如下：

```
Feature 1:
Part 1:
829161.2377500497, 2245088.4863696164
829562.0140070709, 2244825.5500601856
830272.0191802941, 2245082.653893076
...
```

```
Part 2:
757434.8462445247, 2276341.3831276996
757032.135862602, 2276024.285794495
756636.4266655683, 2276085.913662538
...
```

```
Part 3:
710001.6202032189, 2315999.2709145965
712130.1452008054, 2315404.376263119
712929.5685427614, 2315461.879625261
...
...
Part 11:
448104.910351872, 2455572.1504373224
449256.0443817233, 2455521.0768535445
449660.53156614857, 2456094.041689389
...
```

总计，夏威夷要素类包含一个要素和 11 个部分。

## 9.6 处理带孔洞的面

除了多部分要素外，<dfn id="PythonScr-9.xhtml_polygon_with_holes" class="calibre20">带孔洞的面（polygons with holes）</dfn>在处理几何时也带来了独特的挑战。如果面包含孔洞，几何对象将由多个环组成：一个外环和一个或多个内环。<dfn id="PythonScr-9.xhtml_ring" class="calibre20">环（ring）</dfn>是定义二维区域的闭合路径。<dfn id="PythonScr-9.xhtml_path" class="calibre20">路径（path）</dfn>是一系列具有起始顶点（from）和终止顶点（to）的顶点。有效的环由有效的路径组成，其中 from 点和 to 点具有相同的 x,y 坐标。<dfn id="PythonScr-9.xhtml_exterior_ring" class="calibre20">外环（exterior ring）</dfn>定义为顺时针环，<dfn id="PythonScr-9.xhtml_interior_ring" class="calibre20">内环（interior ring）</dfn>定义为逆时针环。此约定用于区分各环，但方向本身没有其他含义。这一特性与折线不同，在折线中方向用于建立诸如网络流向等属性。

对于带孔洞的面，几何对象返回一个数组，其中包含描述外环和所有内环顶点的`Point`对象。外环始终首先返回，然后是内环。<dfn id="PythonScr-9.xhtml_null_point" class="calibre20">空点（null point）</dfn>——即没有值的`Point`对象——用作环之间的分隔符。

读取带孔洞面几何的脚本与前面章节中处理多部分要素的脚本类似。第三个`for`循环被替换为检查空点出现的代码块。以下是完整的脚本。

```
import arcpy
arcpy.env.workspace = "C:/Data/Demo.gdb"
fc = "polygon_holes"
with arcpy.da.SearchCursor(fc, ["OID@", "SHAPE@"]) as cursor:
    for row in cursor:
        print("Feature {0}: ".format(row[0]))
        partnum = 1
        for part in row[1]:
            print("Part {0}:".format(partnum))
            for point in part:
                if point:
                    print("{0}, {1}".format(point.Y, point.Y))
                else:
                    print("Interior Ring")
            partnum += 1
```

唯一的补充是一个`if-else`语句。对于具有环的几何对象，空点用作环之间的分隔符。因此，如果空点之后的下一个对象是点对象，则意味着存在一个内环。此代码块对每个空点分隔符运行，从而使每个内环的顶点分别列出。

带孔洞的面很常见，尤其是在描述自然要素（如植被和土壤）的要素类中。图中的示例展示了一个典型的土壤面。

![具有多个孔洞的面要素。](img/ch09_fig006.jpg)

在土壤面上运行脚本会产生以下输出：一个单一要素（要素 1），具有一个外环（第 1 部分）和多个内环。在此示例中，环未编号。输出如下：


 
 ```
Feature 1:
Part 1:
549563.387926 1623728.65919
549615.387903 1623700.65924
...
Interior Ring
547042.700688 1625044.65659
546906.386611 1624984.65647
...
Interior Ring
548234.35805 1621938.65839
548210.169534 1621866.65838
...
Interior Ring
546255.274993 1623827.6562
546215.180853 1623815.65616
...
```

考虑到目前讨论过的一些挑战，编写一个能够处理所有可能情况的要素类几何读取脚本会变得相当复杂。这样的脚本必须考虑：（1）几何类型——即点、折线或多边形要素；（2）多部分要素的存在；以及（3）带孔洞多边形的存在。该脚本需要多个`if-else`语句，并配有单独的代码块来应对这些挑战。

## 9.7 写入几何

如前面章节所述，几何对象可以使用 ArcPy 的几何类来创建。本节讨论如何使用这些几何对象写入新要素。在典型场景中，顶点的坐标是从单独的文件中获取的。

新要素是使用`arcpy.da`模块的`InsertCursor`类创建的。此过程需要创建一个几何对象，然后使用`insertRow()`方法将结果保存为要素。这些步骤建立在前面讨论如何创建几何对象的章节基础之上。回顾前面创建点几何对象的示例：

```
point = arcpy.Point(4.900160, 52.378424)
pointgeo = arcpy.PointGeometry(point, 4326)
```

此处需要使用`PointGeometry`类，部分原因是为`Point`对象分配坐标系。然而，在使用插入游标时，隐含的假设是要素类已经存在，因此`PointGeometry`类并非必需。如果要素类不存在，可以使用`CreateFeatureclass()`函数创建一个新的空要素类。该函数的语法如下：

```
CreateFeatureclass(out_path, out_name, {geometry_type}, {template}, 
                   {has_m}, {has_z}, {spatial_reference}, 
                   {config_keyword}, {spatial_grid_1}, 
                   {spatial_grid_2}, {spatial_grid_3}, 
                   {out_alias})
```

唯一必需的参数是新要素类的位置路径（文件夹或地理数据库）以及新要素类的名称。几何的默认值是`Polygon`。空间参考没有默认值，因此如果未指定，坐标系统将为"未知"。

以下代码示例创建一个新的空要素类并添加一个新点要素：

```
import arcpy
fgdb = "C:/Data/Demo.gdb"
arcpy.env.workspace = fgdb
fc = "newpoints"
arcpy.CreateFeatureclass_management(fgdb, fc, "Point", 
                                    "", "", "", 4326)
point = arcpy.Point(4.900160, 52.378424)
with arcpy.da.InsertCursor(fc, "SHAPE@") as cursor:
    cursor.insertRow([point])
```

`CreateFeatureclass()`函数创建了一个具有正确几何类型和坐标系统的新空要素类。不需要使用`PointGeometry`类来从`Point`对象创建几何对象，因为当插入游标设置在此要素类上时，空间参考是隐含的。此方法仅适用于点要素，因为相对于折线和多边形而言，点要素较为简单。当使用插入游标创建新的折线或多边形 written 要素时，应分别使用`Polyline`或`Polygon`类来创建几何对象。

一旦在新要素类上设置了插入游标，就可以通过调用游标对象的`insertRow()`方法来创建新点要素。这是`InsertCursor`类的唯一方法。如果未提供参数，则会添加一个不含几何或属性值的空行。在示例脚本中，参数是一个`Point`对象，用于创建新点要素。`Point`对象必须以列表或元组的形式提供。几何被写入要素类，但如果要素类包含任何附加字段，则不会更新属性值。因此，唯一被填充的属性是`OBJECTID`字段（即值为 1）和几何字段（即`Point`）。

由于点要素相对简单，可以使用`SHAPE@XY`几何令牌代替几何对象`SHAPE@`。前面的示例代码完全相同，只是游标对象有所不同：

```
with arcpy.da.InsertCursor(fc, "SHAPE@XY") as cursor:
```

使用此几何令牌会产生相同的结果并提高性能。使用几何令牌创建新几何仅适用于处理点要素。创建新的折线或多边形要素始终需要完整的几何对象`SHAPE@`。

创建新要素通常使用插入游标完成，如前面的示例所示。也存在不需要使用游标的替代方案。回顾前面在内存中创建新几何对象的示例：

```
point = arcpy.Point(4.900160, 52.378424)
pointgeo = arcpy.PointGeometry(point, 4326)
```

由于几何对象可以用作地理处理操作的输入，因此几何对象可以在将输入复制到新要素类的工具中使用，例如复制要素工具。该工具的一般语法如下：

```
CopyFeatures(in_features, out_feature_class, {config_keyword}, 
             {spatial_grid_1}, {spatial_grid_2}, {spatial_grid_3})
```

要创建新要素，几何对象或多个几何对象用作输入要素，这些对象被复制到新的输出要素类。这种写入几何的方法不需要使用游标。此任务的代码如下：

```
import arcpy
arcpy.env.workspace = "C:/Data/Demo.gdb"
point = arcpy.Point(4.900160, 52.378424)
pointgeo = arcpy.PointGeometry(point, 4326)
arcpy.CopyFeatures_management(pointgeo, "points")
```

这段代码是一种简洁而优雅的创建新要素的方法，相同的方法也可以用于折线和多边形要素。与使用游标相比，以这种方式复制几何对象存在一些缺点。首先，复制几何时无法创建或更新要素的属性。因此，如果必须同时创建新要素和属性值，则必须使用游标。其次，创建许多要素，尤其是当它们包含许多顶点时，可能会降低性能，因为所有几何对象必须同时加载到内存中才能复制到要素类。使用游标时，可以在每次迭代游标对象时创建每个新要素，这在处理大量要素时可以获得更好的性能。

目前讨论的两种方法——即将几何对象复制到要素类和使用插入游标——也适用于折线和多边形要素。考虑一个从 x,y 坐标对列表创建新多边形要素的脚本。由于坐标以列表形式提供，脚本必须遍历列表，为每个坐标对创建一个`Point`对象，并将这些`Point`对象添加到`Array`对象中。此过程需要设置一个空的`Point`对象和一个空的`Array`对象，如下所示：

```
import arcpy
point = arcpy.Point()
array = arcpy.Array()
coordinates = [[3116036.11, 10071403.50],
               [3115768.36, 10071482.07],
               [3115847.82, 10071747.21],
               [3116114.23, 10071667.17]]
```

接下来，代码遍历坐标对列表，并在每次迭代时创建一个新的`Point`对象。每个`Point`对象都被添加到`Array`对象中：

```
for coord in coordinates:
    point.X = coord[0]
    point.Y = coord[1]
    array.add(point)
```

最后，通过使用`Array`对象作为输入并设置空间参考来构造几何对象：

```
polygon = arcpy.Polygon(array, 2277)
```


 
到目前为止，脚本仅在内存中创建了几何对象。要在要素类中创建新的面要素，可以使用之前用于点要素的两种相同方法。第一种方法是使用插入游标。此过程需要创建一个新的面要素类，在几何对象`SHAPE@`上设置插入游标，并使用`insertRow()`方法写入新几何。完整的解决方案如下：

```
import arcpy
fgdb = "C:/Data/Demo.gdb"
fc = "newpoly"
arcpy.env.workspace = fgdb
point = arcpy.Point()
array = arcpy.Array()
coordinates = [[3116036.11, 10071403.50],
               [3115768.36, 10071482.07],
               [3115847.82, 10071747.21],
               [3116114.23, 10071667.17]]
for coord in coordinates:
    point.X = coord[0]
    point.Y = coord[1]
    array.add(point)
polygon = arcpy.Polygon(array)
arcpy.CreateFeatureclass_management(fgdb, fc, "Polygon", 
                                    "", "", "", 2277)
with arcpy.da.InsertCursor(fc, "SHAPE@") as cursor:
    cursor.insertRow([polygon])
```

请注意，在此解决方案中，空间参考在创建新要素类时设置，而在创建几何对象时无需设置。结果是一个新的面要素，如下图所示，为强调起见显示了顶点。

![显示为矩形的面要素，四个顶点被突出显示。](img/ch09_fig007.jpg)

第二种方法是使用"复制要素"工具复制几何对象，而无需使用游标。完整的解决方案如下：

```
import arcpy
arcpy.env.workspace = "C:/Data/Demo.gdb"
fc = "newpoly"
point = arcpy.Point()
array = arcpy.Array()
coordinates = [[3116036.11, 10071403.50],
               [3115768.36, 10071482.07],
               [3115847.82, 10071747.21],
               [3116114.23, 10071667.17]]
for coord in coordinates:
    point.X = coord[0]
    point.Y = coord[1]
    array.add(point)
polygon = arcpy.Polygon(array, 2277)
arcpy.CopyFeatures_management(polygon, fc)
```

在此解决方案中，必须为几何对象设置空间参考，因此它是创建`Polygon`对象时的参数之一。

在到目前为止的示例中，坐标信息都是硬编码到脚本中的。常见的情况是坐标存储在单独的文件中，例如数据库表或文本文件。以下示例从文本文件中读取坐标。该文本文件列出了 21 个点，每个点以 ID 号开头，后跟 x 坐标和 y 坐标。这三个值以空格分隔。这些坐标存储在一个名为`points.txt`的纯文本文件中。

![包含 21 个点及其 x、y 坐标的纯文本文件。](img/ch09_fig008.jpg)

这些坐标将用于创建一个新的面——请注意，列表中第一个点和最后一个点的坐标是相同的：`1 542935 1619969`和`21 542935 1619969`。

此任务的脚本解决方案看起来与之前创建面的示例类似，但使用`fileinput`模块来读取文本文件的内容。脚本的第一部分与之前的示例类似，如下所示：

```
import arcpy
import fileinput
fgdb = "C:/Data/Demo.gdb"
textfile = "C:/Data/points.txt"
fc = "lake"
sr = arcpy.SpatialReference(2236)
arcpy.env.workspace = fgdb
arcpy.CreateFeatureclass_management(fgdb, fc, "Polygon", 
                                    "", "", "", sr)
with arcpy.da.InsertCursor(fc, ["SHAPE@"]) as cursor:
    array = arcpy.Array()
    point = arcpy.Point()
```

唯一的补充是导入`fileinput`模块、指向输入文本文件，以及将坐标系统设置为变量。

接下来，必须使用文本文件中的值设置`Point`对象的属性。此步骤需要`fileinput`模块读取文本文件，以及`split()`方法将文本解析为点 ID 号、x 坐标和 y 坐标的单独字符串。脚本必须遍历输入文本文件的每一行，为每一行创建一个`Point`对象，并将每个`Point`对象添加到`Array`对象中。这些代码行如下所示：

```
 for line in fileinput.input(textfile):
        point.ID, point.X, point.Y = line.split()
        array.add(point)
```

`split()`方法使用方法的参数作为分隔符返回字符串列表。当未指定参数时（如此处的情况），`split()`方法使用连续空格作为分隔符。对于每一行，`split()`方法返回三个字符串的列表。然后将这些值分配给`Point`对象的`ID`、`X`和`Y`属性。

最后几行代码从`Point`对象数组创建`Polygon`对象，并创建面要素。文本文件被关闭以避免任何数据锁定，如下所示：

```
 polygon = arcpy.Polygon(array)
    cursor.insertRow([polygon])
    fileinput.close()
```

脚本的结果是一个名为`lake`的新要素类，其中包含单个面要素，如下图所示。

![表示湖泊的面要素。](img/ch09_fig009.jpg)

脚本解决方案使用游标来创建新的面要素，但将几何对象复制到新要素类的替代方案同样有效。

## 9.8 使用游标设置空间参考

要素类的空间参考描述了坐标系统、空间域和精度。空间参考通常在创建要素类时设置，如前面的示例所示。但是，指定空间参考不是必需的，当未指定时，会导致坐标系统未知。在这种情况下，可以使用"定义投影"工具在要素类创建后记录其坐标系统信息。

空间参考适用于要素类中的所有要素。因此，默认情况下，从游标返回的对象几何的空间参考与游标打开的要素类的空间参考相同。然而，在某些情况下，您可能正在处理与要素类具有不同空间参考的几何——例如，如果您有一个使用州平面坐标系统的要素类，而您想使用具有通用横轴墨卡托（UTM）坐标的文本文件插入新要素。在这种情况下，您可以在插入游标上设置空间参考以确保正确转换。您将在要素类上打开插入游标，并将游标的空间参考设置为 UTM，从而声明要插入的几何必须从 UTM 转换为州平面。

您还可以设置搜索游标的空间参考。指定与要素类空间参考不同的空间参考会导致几何被转换为游标的空间参考。

考虑一个使用州平面坐标系中的点要素类并编写脚本将点要素的 x,y 坐标对以十进制度数导出的示例。`SearchCursor`类在要素类的州平面坐标上建立只读游标，但此游标的空间参考设置为所需的地理坐标系统，即十进制度数。设置空间参考使用以下代码完成：

```
import arcpy
arcpy.env.workspace = "C:/Data"
mytext = "C:/Data/result.txt"
fc = "hospitals.shp"
prjfile = "C:/Projections/GCS_NAD_1983.prj"
sr = arcpy.S,SpatialReference(prjfile)
with arcpy.da.SearchCursor(fc, ["SHAPE@"], "", sr) as cursor:
```

接下来，使用`open()`函数创建输出文件。此函数以写入模式（`"w"`）打开文件，以便可以向其中写入新文本行，如下所示：

```
 output = open("result.txt", "w")
```


 
下一步是遍历各行，为每一行创建一个几何对象，并使用 `write()` 方法将 x,y 坐标写入输出文件。这部分代码如下：

```
for row in cursor:
    point = row[0]
    output.write(f"{point.X} {point.Y}\n")
```

坐标以十进制度数的形式写入字符串，点要素的坐标之间用空格分隔，并使用换行符（`\n`）使每对坐标从新的一行开始。最后一步是使用 `close()` 方法关闭输出文件。完整代码如下：

```
import arcpy
arcpy.env.workspace = "C:/Data"
mytext ="C:/Data/result.txt"
fc = "hospitals.shp"
prjfile = "C:/Projections/GCS_NAD_1983.prj"
sr = arcpy.SpatialReference(prjfile)
with arcpy.da.SearchCursor(fc, ["SHAPE@"], "", sr) as cursor:
    output = open(mytext, "w")
    for row in cursor:
        point = row[0]
        output.write(f"{point.X} {point.Y}\n")
    output.close()
```

在此示例中，空间参考是通过使用现有的投影文件（`.prj`）来设置的，但也可以从现有要素类中获取，或者使用工厂代码来获取。

## 9.9 使用几何对象处理地理处理工具

地理处理工具的输入通常由要素类组成。然而，有时这些要素类尚不存在，需要从几何信息中创建。在这种情况下，您可以创建一个新的要素类，使用游标填充该要素类，然后在地理处理工具中使用该要素类。但是，这种工作流程可能会变得繁琐。正如本章前面所讨论的，另一种选择是使用几何对象代替临时要素类，以简化地理处理。本节将更详细地探讨这种替代方案。

例如，以下代码从坐标列表创建几何对象列表，然后将几何对象用作缓冲工具的输入，如下所示：

```
import arcpy
arcpy.env.workspace = "C:/Data"
coordlist = [[523017.4, 4260650.0],
             [523125.8, 4260732.6],
             [523084.1, 4260787.2]]
pointlist = []
sr = arcpy.SpatialReference("NAD 1983 UTM Zone 10N")
for x, y in coordlist:
    point = arcpy.Point(x,y)
    pointgeometry = arcpy.PointGeometry(point, sr)
    pointlist.append(pointgeometry)
arcpy.Buffer_analysis(pointlist, "buffer.shp", "10 METERS")
```

在示例代码中，几何对象被创建为 `Point` 对象的列表。首先，使用 `pointlist = []` 创建一个空列表来存储几何对象。在 `for` 循环中，使用坐标对列表通过 `Point` 类创建 `Point` 对象。这些对象由 `PointGeometry` 类使用，以创建具有空间参考的几何对象，并将其追加到列表中。这个几何对象列表成为缓冲工具的输入。另一种选择是首先基于坐标列表创建一个要素类，但如果该要素类没有其他用途，使用几何对象将产生更高效的代码。除了最终期望的结果外，不会向输出写入任何文件。

几何对象也可以直接作为地理处理工具的输出创建。例如，以下代码使用几何对象作为复制要素工具的输出。结果是一个几何对象列表，可用于确定某些属性，如下所示：

```
import arcpy
fc = "C:/Data/roads.shp"
geolist = arcpy.CopyFeatures_management(fc, arcpy.Geometry())
length = 0
for geometry in geolist:
    length += geometry.length
print(f"Total length: {length}")
```

使用几何对象可以提高代码的效率，因为它避免了创建临时要素类和使用游标读取所有要素的步骤。

## 要点回顾

* 点、折线和面是几何对象的示例。您可以通过在要素类的 Shape 字段上设置游标来处理几何对象及其属性。您可以处理完整的几何对象（即 `SHAPE@`），包括其所有属性，如长度和面积，但也可以使用几何令牌（例如 `SHAPE@XY`）作为特定属性的快捷方式。

* 几何对象通常用于在内存中执行任务，而不是创建新的临时要素类或修改现有要素类。

* 读取几何可以使用搜索游标来完成。读取多部分要素和带孔多边形的属性需要特定的方法。

* ArcPy 包含多个用于处理几何对象的类。最基本的是 `Point` 类，它相当于单个顶点，用于创建所有其他几何对象。折线和面要素由多个顶点组成，使用两个或多个 `Point` 对象构建。

* 可以使用插入游标在要素类上创建新要素，或者使用地理处理工具将几何对象复制到新要素类。要素由顶点构建，顶点是使用 `Point` 对象创建的。坐标可以直接输入到脚本中，或从文件中读取以创建 `Point` 对象。要创建折线和面要素，多个 `Point` 对象被组合到一个 `Array` 对象中。

* 可以在游标上设置空间参考，以便在与要素类不同的坐标系统中处理几何。

## 关键术语

* 外环

* 格式代码

* 几何对象

* 几何令牌

* 内环

* 多部分要素

* 多点要素

* 空点

* 路径

* 带孔多边形

* 环

* 单部分要素

* 顶点

## 复习问题

* 解释在使用游标时，何时使用完整几何对象（即 `SHAPE@`），何时使用不同的几何令牌。

* ArcPy 中 `Point` 和 `PointGeometry` 类有什么区别？

* 描述读取现有要素的几何并打印顶点坐标所涉及的步骤。

* 多部分要素和带孔多边形如何影响您处理几何对象的方式？

* 描述基于坐标值列表使用几何对象创建新要素所涉及的步骤。

* ArcPy 中的 `Array` 类有什么用途，何时使用它？

# 第 10 章 栅格处理

## 10.1 简介


 
栅格是一种独特的空间数据类型，许多地理处理工具专门设计用于利用栅格数据结构。ArcPy 包含 `arcpy.sa`（空间分析）和 `arcpy.ia`（图像分析）模块，它们提供了访问大量地理处理工具的功能，用于处理影像和栅格数据。本章介绍如何使用 ArcPy 处理栅格对象、列出和描述栅格，以及执行栅格数据分析和处理。ArcPy 还将地图代数集成到 Python 环境中。此外还涵盖了 `arcpy.sa` 和 `arcpy.ia` 模块的其他函数和类，包括支持工具参数的特定类、用于遍历单个像元的栅格像元迭代器，以及复制栅格函数功能的函数。

## 10.2 理解栅格数据

在栅格数据模型中，地球表面被表示为大小相等的单元格网格，也称为像素。每个单元格代表地球的一小部分。单元格的属性告诉我们关于该部分地球的信息。

术语"影像"和"栅格"经常互换使用，但它们 zorrog 但它们并不相同。影像是二维的图像表示——例如，航空照片或卫星影像。栅格是用于以单元格形式存储信息的数据模型。在 GIS 中，影像以栅格数据集的形式存储。栅格数据集是存储在磁盘或地理数据库中的栅格空间数据模型。然而，许多栅格数据集并不代表影像——例如，高程数据或降雨量的栅格。实际上，所有影像都是栅格，但并非所有栅格都是影像。许多用于影像处理的工具也适用于其他类型的栅格，因此这种区别对于学习如何执行栅格数据集的处理和分析并不总是关键的。

有些栅格仅存储关于单元格的一条信息——例如，高程栅格可能只存储以米为单位的高程值。这些信息可以存储在单个栅格波段中，波段代表栅格数据集中的一个图层。其他栅格存储关于单元格的多条信息——例如，卫星影像可能捕获不同波长的信息。这需要多个波段。

在栅格数据集中，每个单元格包含该位置的属性信息。通常，属性是通过取每个单元格所占据空间的平均值来确定的。例如，如果 Landsat 影像的单元格大小为 30 米，则每个单元格对应地面上 30×30 米的区域。为给定单元格记录的属性（例如，反射率值）代表该 30×30 米区域的平均值。因此，单元格较小的栅格覆盖地面上的较小区域，提供更详细的细节。栅格的单元格大小也称为栅格的空间分辨率。较小的单元格大小意味着更多细节，即更高的空间分辨率。其他类型的分辨率包括光谱分辨率（波段数量）、时间分辨率（频率）和辐射分辨率（传感器的灵敏度）。

栅格数据类型基于数据所代表的内容。它们包括连续栅格，用于高程或降雨等现象；离散栅格，用于土地利用和土壤等现象；以及通过飞机、无人机和卫星获取的影像。影像是连续栅格的一种特殊形式，因为单元格值通常以连续比例尺存储反射率值。

栅格数据集可以存储在多种格式中，包括独立格式如 TIFF（`.tif` 文件扩展名）和 Esri GRID（无文件扩展名）。栅格数据集也可以存储在地理数据库中。栅格数据集是组织成一个或多个波段的任何有效栅格格式。多个栅格数据集可以拼接在一起，以创建更大区域的镶嵌数据集。镶嵌数据集是存储在目录中的栅格数据集的集合。

ArcGIS Pro 具有许多用于管理、分析、可视化和共享栅格数据的功能。ArcPy 有多种方法可以在 Python 脚本中使用这些功能。这些方法包括：

* 许多针对栅格和影像的数据管理任务可以使用 ArcPy 函数完成。例如，ArcGIS Pro 中的数据管理工具箱包含一个栅格工具集，其中有几十个用于栅格数据基本操作的地理处理工具，包括处理栅格数据集、处理镶嵌和管理栅格数据集的属性。其他用于栅格数据的工具可以在其他工具箱和工具集中找到——例如，用于栅格与其他格式之间的投影转换。

* ArcGIS Pro 的空间分析和图像分析扩展模块包含许多其他专门用于处理影像和栅格数据的地理处理工具。这些工具中的大多数分别作为 `arcpy.sa` 和 `arcpy.ia` 模块的函数提供。

* `arcpy.sa` 和 `arcpy.ia` 的其他函数复制了 ArcGIS Pro 中栅格函数的功能。栅格函数包含地理处理工具中未提供的功能。

* 栅格数据集可以转换为 NumPy 数组，以便在其他 Python 包中使用。

以下各节将回顾这些功能。

## 10.3 使用空间分析和图像分析模块

ArcGIS Pro 包含两个用于处理栅格数据和影像的扩展模块：空间分析和图像分析。这些扩展模块的功能在 ArcPy 中分别通过 `arcpy.sa` 和 `arcpy.ia` 模块实现。这些模块提供的功能与其各自工具箱中的工具基本相同。例如，您可以使用 `arcpy.sa` 模块来运行坡度工具。此外，`arcpy.sa` 和 `arcpy.ia` 模块将地图代数直接集成到 Python 环境中。地图代数是一种定义语法，用于通过应用运算符组合栅格图层以创建新的栅格图层。这两个模块为地图代数运算符提供支持。这些运算符与地理处理工具（如栅格计算器）中使用的运算符相同——例如，加法（`+`）、乘法（`*`）和布尔与（`&`）。

空间分析和图像分析模块的功能在很大程度上重叠。两个模块共有的工具包括地图代数、叠加、图像分类和统计分析工具。空间分析独有的工具包括许多通用栅格分析工具（例如，距离分析、插值、重分类等工具），以及更多特定领域的工具（例如，地下水、水文和太阳辐射工具）。图像分析独有的工具包括用于深度学习和运动影像分析的专用工具。所有这些工具都可以通过 ArcPy 中的 `arcpy.sa` 和 `arcpy.ia` 模块使用。

这两个模块结合起来提供了对大量栅格地理处理工具的访问。考虑以下运行坡度工具的代码：


 
 ```
import arcpy
elev = arcpy.Raster("C:/Raster/elevation")
outraster = arcpy.sa.Slope(elev)
```

示例代码使用 `Raster` 类创建了一个栅格对象；下一节将对此进行更详细的讨论。请注意，Slope 工具是通过 `arcpy.sa.Slope` 调用的，这看似遵循了所有工具使用的常规语法：`arcpy.<toolboxalias>.<toolname>`。然而，备选的 `arcpy.<toolname>_<toolboxalias>` 语法在此处并不适用，因此 `arcpy.Slope_sa` 是无效的。由于 `sa` 是一个模块，而不仅仅是工具箱的别名，代码可以简化为如下形式：

```
import arcpy
from arcpy.sa import *
elev = arcpy.Raster("C:/Raster/elevation")
outraster = Slope(elev)
```

语句 `from arcpy.sa import *` 从 `arcpy.sa` 模块导入了所有函数，因此工具可以直接调用——例如，使用 `Slope` 而非 `arcpy.sa.Slope`。起初，这可能看起来节省不了多少，但想象一下在一个脚本中有几十个函数——省略几十次 `arcpy.sa` 会使你的代码更短、更易读。

空间分析（Spatial Analyst）和图像分析（Image Analyst）与其他扩展模块一样，需要许可证。第 5 章详细介绍了许可相关内容。ArcGIS Pro 中最常见的许可类型是**指定用户许可**（Named User license）。使用这种许可类型时，扩展模块的许可由用户账户设置。在运行 `arcpy.sa` 或 `arcpy.ia` 中的工具之前，你应检查空间分析或图像分析许可是否可用。

典型的脚本通过以下方式完成此任务：

```
import arcpy
arcpy.env.workspace = "C:/Raster"
if arcpy.CheckExtension("Spatial") == "Available":
    print("Spatial Analyst license is available.")
    <map algebra or geoprocessing tools>
    print("Processing complete.")
else:
    print("Spatial Analyst license is unavailable.")
```

对于**并发使用许可**（Concurrent Use licenses），你可以使用 `CheckOutExtension()` 函数在脚本内获取扩展模块的许可。第 5 章提供了代码示例。

由于两个扩展模块之间存在重叠，许多工具可通过 `arcpy.sa` 和 `arcpy.ia` 两个模块使用。这种重叠也影响了许可的使用方式。以 Con 工具为例，该工具可使用空间分析或图像分析许可。以下脚本使用 `arcpy.ia` 模块中的 Con 工具：

```
import arcpy
from arcpy.ia import *
arcpy.env.workspace = "C:/Raster/Study.gdb"
inras = Raster("elevation")
where = "VALUE >= 1500"
outras = Con(inras, 1, 0, where)
outras.save("outcon")
```

考虑以下场景：运行时图像分析许可不可用，但空间分析许可可用。脚本仍能成功完成，因为至少有一个必要的许可是可用的。也就是说，对于在 `arcpy.sa` 和 `arcpy.ia` 中都可用的工具，你无需担心在脚本中使用哪个模块。即便如此，只有少量工具在 `arcpy.ia` 中可用而在 `arcpy.sa` 中不可用，而 `arcpy.sa` 包含的工具数量远多于前者。因此，大多数使用两个模块共有工具的脚本应采用 `arcpy.sa` 模块。

## 10.4 使用栅格对象

ArcPy 包含一个 `Raster` 类，用于引用栅格数据集。栅格对象可以通过三种方式创建：（1）引用磁盘上的现有栅格，（2）运行地理处理工具，或（3）使用地图代数语句。栅格对象在 Python 脚本中处理栅格数据集时非常重要，因为它们被广泛用作地理处理工具的输入和输出。

栅格对象的语法为：

```
Raster(inRaster, {is_multidimensional})
```

`inRaster` 参数是输入栅格数据集或栅格数据集列表。你也可以使用 `RasterInfo` 对象作为输入，它描述了一组栅格属性。后一种方法适用于在创建新栅格数据集时修改现有栅格的某些属性。`is_multidimensional` 参数是一个布尔值，用于指示输入是否为多维数据。默认值为 `False`。多维数据表示在不同时间和不同深度或高度捕获的数据，这在气象学和海洋学数据中很常见。多维数据的常见格式有 netCDF 和 HDF。然而，由多个波段组成的栅格数据集不被视为多维数据。

以下代码演示了如何通过引用磁盘上的栅格来创建栅格对象：

```
import arcpy
arcpy.env.workspace = "C:/Raster"
myraster = arcpy.Raster("elevation")
```

`Raster` 类是 ArcPy 的常规类，不属于 `arcpy.sa` 或 `arcpy.ia` 模块。因此，上述示例代码不需要使用这些模块。

许多地理处理工具会返回栅格对象，如下所示：

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = "C:/Raster"
outraster = Slope("elevation")
```

由于使用了 Slope 工具，因此需要使用 `arcpy.sa` 模块。在这两种情况下，生成的栅格对象可用于 Python 语句、其他地理处理工具和地图代数表达式中。

栅格对象具有许多属性，包括 `bandCount`、`compressionType`、`format`、`height`、`width`、`pixelType`、`spatialReference` 等。这些属性大多为只读。同样的属性也可以使用 `Describe()` 和 `da.Describe()` 函数获取，第 10.5 节将对此进行更详细的说明。虽然最佳实践是使用栅格对象访问栅格数据集的属性，但使用 `Describe()` 和 `da.Describe()` 函数也是有效的，有时甚至是必需的。

以下示例展示了如何访问这些属性。该脚本通过引用磁盘上的栅格数据集创建栅格对象，并打印选定的属性，如下所示：

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = "C:/Raster/Study.gdb"
ras = Raster("elevation")
print(ras.catalogPath)
print(ras.compressionType specifying)
print(ras.format)
print(ras.pixelType)
print(ras.spatialReference.name)
```

大多数属性返回字符串或数值，可以直接打印。`spatialReference` 属性返回一个 `SpatialReference` 对象，该对象又具有许多属性。此处打印 `SpatialReference` 对象的 `name` 属性以供说明。

对于此栅格数据集，结果如下：

```
C:\Raster\Study.gdb\elevation
LZ77
FGDBR
S16
NAD_1983_Transverse_Mercator
```

非多维栅格对象只有一个方法：`save()`。从地理处理工具或地图代数表达式返回的栅格对象（变量和相关数据集）默认为临时的。当变量超出作用域时——例如，当 ArcGIS Pro 关闭或独立脚本关闭时——变量和数据集将被删除。可以使用 `save()` 方法使栅格对象变为永久。`save()` 方法的语法为：

```
Raster.save({name})
```

基于前面的示例，Slope 工具返回的栅格对象是临时的，但可以使用以下代码将其变为永久：

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = "C:/Raster"
outraster = Slope("elevation")
outraster.save("slope")
```

地理处理操作和地图代数表达式产生临时输出，而你需要单独的步骤来保存结果，这可能看起来违反直觉。通常，你希望结果是磁盘上的文件。请记住，使用栅格的典型工作流通常涉及多个步骤。如果只需要最终输出，对中间步骤使用临时输出可以减少输出文件数量和存储需求。

多维栅格对象具有额外的方法，用于获取多维数据的属性、名称和值。


 
 ## 10.5 描述栅格属性

栅格可以使用 `Describe()` 和 `da.Describe()` 函数进行描述。第 6 章讨论了这些函数。两个函数都返回指定数据元素的属性。这些属性是动态的，这意味着它们取决于被描述的数据类型。例如，当 `Describe()` 函数用于栅格时，除了特定于该栅格元素的属性外，还会返回一组通用属性。

作为提醒，这两个函数提供对相同信息的访问，但方式略有不同。`Describe()` 函数将信息作为 `Describe` 对象的属性返回，而 `da.Describe()` 函数将信息作为字典返回，其中键对应于属性。尽管这种差异影响语法，但两个函数的一般功能是相同的。

上一节讨论了如何使用栅格对象访问栅格数据集的属性，这些属性与 `Describe()` 和 `da.Describe()` 函数的功能有大量重叠。然而，在某些情况下，使用这两个函数比使用栅格对象更方便。这包括处理栅格波段，而不是处理栅格数据集。因此，有必要对这两个重要的栅格数据元素进行明确区分：

* 栅格数据集——存储在磁盘或地理数据库中的栅格空间数据模型。栅格数据集可以存储为多种格式，包括 TIFF、JPEG、IMAGINE、Esri GRID 和 MrSID。栅格数据集可以是单波段或多波段的。

* 栅格波段——栅格数据集中的一个图层，表示特定电磁频谱范围的数据值，或通过对原始影像波段进行处理而得出的其他值。例如，许多类型的卫星影像包含多个波段。

这些元素的属性各不相同。例如，格式（TIFF、JPEG 等）是栅格数据集的属性，而像元大小则是栅格波段的属性。通用的 `dataType` 属性可用于确定数据元素的类型。然而，所有属性都使用相同的 `Describe()` 和 `da.Describe()` 函数进行访问。

以下代码说明了 `Describe()` 函数的使用，该函数返回一个具有可访问属性的对象：

```
import arcpy
arcpy.env.workspace = "C:/Raster"
raster = "landcover.tif"
desc = arcpy.Describe(raster)
print(desc.dataType)
```

对于此 TIFF 格式的栅格示例，`dataType` 属性返回类型 `RasterDataset`。可以使用 `da.Describe()` 获得相同的信息，但该函数返回一个字典。在此字典中，`dataType` 是键，`RasterDataset` 是对应的值：

```
desc = arcpy.da.Describe(raster)
print(desc["dataType"])
```

尽管两个函数都可用于获取相同的信息，但本章的其余部分使用 `da.Describe()`，因为字典提供了几个优势。

仅特定于栅 datasets 的属性包括以下内容：

* `bandCount`——栅格数据集中的波段数

* `compressionType`——压缩类型（LZ77、JPEG、JPEG2000 或无），其中压缩可减小磁盘上文件的大小

* `format`——栅格格式（GRID、IMAGINE、TIFF 等）

* `permanent`——指示栅格的永久状态：如果栅格是临时的则为 `False`，如果栅格是永久的则为 `True`

* `sensorType`——用于捕获影像的传感器类型

一旦确定某个元素是栅格数据集，就可以访问这些属性。例如，以下代码包含用于描述 TIFF 文件的几个属性：

```
import arcpy
from arcpy import env
env.workspace = "C:/Raster"
raster = "landcover.tif"
desc = arcpy.da.Describe(raster)
print(desc["dataType"])
print(desc["bandCount"])
print(desc["compressionType"])
```

此 `.tif` 文件是单波段未压缩的 TIFF，因此属性 `bandCount` 返回值 `1`，`compressionType` 返回值 `None`。所有这些属性也可以使用栅格对象来确定。

许多其他通常与栅格相关的属性只能针对单个栅格波段进行访问。例如，像元分辨率是重要的栅格属性，但同一栅格数据集中的各个波段可以具有不同的分辨率。几个属性是特定于栅格波段的，包括以下内容：

* `height`——行数

* `isInteger`——指示栅格波段是否为整数类型

* `meanCellHeight`——y 方向的像元大小

* `meanCellWidth`——x 方向的像元大小

* `noDataValue`——栅格波段的 NoData 值

* `pixelType`——像素类型，如 8 位整数、16 位整数、单精度浮点数等

* `primaryField`——字段的索引

* `tableType`——表的类名

* `width`——列数

对于单波段栅格数据集，不必指定波段本身（毕竟只有一个），可以通过描述栅格数据集直接访问属性。例如，以下代码确定单波段栅格的像元大小和像素类型：

```
import arcpy
from arcpy import env
env.workspace = "C:/Raster"
raster = "landcover.tif"
desc = arcpy.da.Describe(raster)
print(desc["meanCellHeight"])
print(desc["meanCellWidth"])
print(desc["pixelType"])
```

对于此示例，代码返回值 `30.0` 乘 `30.0` 和 `U8`——意味着像元大小为 30 乘 30 米，像素类型为无符号 8 位整数。无符号整数不存储负值，而有符号整数则存储。这些属性不报告水平单位，必须从空间参考信息中获取。例如，以下代码确定空间参考的名称和单位：

```
spatialref = desc["spatialReference"]
print(spatialref.name)
print(spatialref.linearUnitName)
```

然而，对于多波段栅格，必须指定单个波段。没有特定波段，无法确定像元大小、高度、宽度和像素类型等属性。考虑以下名为 `tm.img` 的栅格示例，它由三个波段组成，使用相同的脚本：

```
import arcpy
from arcpy import env
env.workspace = "C:/Raster"
raster = "tm.img"
desc = arcpy.da.Describe(raster)
print(desc["meanCellHeight"])
```

由于栅格数据集 `tm.img` 包含多个波段，无法针对栅格数据集本身访问波段特定属性，代码返回错误：

```
KeyError: 'meanCellHeight'
```

特定波段使用 `Band_1`、`Band_2` 等引用。以下代码说明了如何访问多波段栅格数据集中某个波段的属性：

```
import arcpy
from arcpy import env
env.workspace = "C:/Raster"
rasband = "sentinel.tif/Band_1"
desc = arcpy.da.Describe(rasband)
print(desc["dataType"])
print(desc["meanCellHeight"])
```

此代码返回数据类型 `RasterBand` 以及此特定栅格波段的像元大小。

栅格中的单个波段有时引用为 `Layer_1`、`Layer_2` 等，而不是 `Band_1`、`Band_2` 等。可以使用 `children` 属性确定波段的名称。此属性返回一个字典，就像 `da.Describe()` 函数返回的字典一样。可以使用字典的键访问每个波段的属性，就像可以访问栅格数据集的属性一样。以下示例代码确定多波段栅格数据集的波段名称：


 
 ```
import arcpy
arcpy.env.workspace = "C:/Raster"
landsat = "tm.img"
desc = arcpy.da.Describe(landsat)
for rband in desc["children"]:
    print(rband["name"])
```

对于典型的多波段栅格数据集，结果如下：

```
Layer_1
Layer_2
Layer_3
```

在编写处理栅格的脚本时，您可能需要确定波段数。适用于单波段栅格的代码可能不适用于多波段栅格。栅格数据集的`bandCount`属性可以确定波段数。如果波段数大于 1，则该栅格数据集被视为多波段。您可以使用波段数，利用基础名称`Layer_`或`Band_`生成波段名称列表。

以下示例代码打印单波段和多波段栅格的行数和列数。对于多波段栅格，将打印每个波段的属性。

```
import arcpy
from arcpy import env
env.workspace = "C:/Raster"
raster = "tm.img"
rdesc = arcpy.da.Describe(raster)
bandcount = rdesc["bandCount"]
if bandcount == 1:
    print("Raster name: " + str(rdesc["baseName"]))
    print("No. rows: " + str(rdesc["height"]))
    print("No. columns: " + str(rdesc["width"]))
if bandcount > 1:
    counter = 1
    while counter <= bandcount:
        band = "Layer_" + str(counter)
        bdesc = arcpy.da.Describe(raster + "/" + band)
        print("Raster name: " + str(rdesc["baseName"]))
        print("Band name: " + str(bdesc["baseName"]))
        print("No. rows: " + str(bdesc["height"]))
        print("No. columns: " + str(bdesc["width"]))
        counter += 1
```

该脚本使用栅格数据集的`bandCount`属性来确定栅格是单波段还是多波段。对于单波段栅格数据集，获取栅格的名称、高度和宽度，无需指定特定波段。对于多波段栅格数据集，脚本遍历名为`Layer_1`、`Layer_2`等的波段，直到达到波段总数。确定每个波段的名称、高度和宽度。

对于典型的多波段栅格数据集，输出如下：

```
Raster name: tm
Band name: Layer_1
No. rows: 1913
No. columns: 1990
Raster name: tm
Band name: Layer_2
No. rows: 1913
No. columns: 1990
Raster name: tm
Band name: Layer_3
No. rows: 1913
No. columns: 1990
```

在此示例中，多波段栅格中所有波段的属性相同，但情况并非总是如此。

请注意，此示例代码假设波段名称以`"Layer_"`开头，但如果不确定，可以使用`children`属性来确认名称，这是一个更健壮的解决方案。

虽然您可以使用`Describe()`或`da.Describe()`描述多波段栅格中的波段，但某些类型的分析可能需要您将波段作为栅格对象访问。这是通过 .

## 10.6 列出栅格

到目前为止的示例都是针对单个栅格数据集进行处理。在许多情况下，脚本用于执行多个栅格数据集的加工和分析任务。这时就需要用到列表函数。第 6 章解释了列表函数，但本章将重新介绍这些函数，以演示它们在处理栅格数据集时的用法。`ListRasters()`函数返回工作空间中栅格名称的 Python 列表。该函数的语法为

```
ListRasters({wild_card}, {raster_type})
```

可选的`wild_card`参数根据栅格的名称来限制列表。可选的`raster_type`参数根据栅格的类型来限制列表——例如，JPEG 或 TIFF。

以下代码演示了如何使用`ListRasters()`函数打印工作空间中的栅格名称列表：

```
import arcpy
arcpy.env.workspace = "C:/raster"
rasterlist = arcpy.ListRasters()
for raster in rasterlist:
    print(raster)
```

输出如下：

```
elevation
landcover.tif
tm.img
```

打印每个栅格的名称，以及可选的文件扩展名。例如，ERDAS IMAGINE 格式的文件扩展名为`.img`，TIFF 格式为`.tif`，JPEG 格式为`.jpg`，等等。Esri GRID（全球资源信息数据库）格式或存储在地理数据库中的栅格不添加文件扩展名。因此，当没有文件扩展名时，请务必确定您处理的是 GRID 格式的栅格还是地理数据库中的栅格。

`ListRasters()`函数的参数可以过滤结果。例如，以下代码打印工作空间中 ERDAS IMAGINE 格式的栅格列表：

```
import arcpy
arcpy.env.workspace = "C:/Raster"
rasterlist = arcpy.ListRasters("*", "IMG")
for raster in rasterlist:
    print(raster)
```

获取栅格名称后，可以使用其他函数来描述数据或执行其他处理任务。重要的是要认识到，`ListRasters()`函数返回的是栅格数据集名称的列表，而不是栅格对象。以下示例演示了如何遍历栅格名称列表，并为每个栅格数据集创建栅格对象：

```
import arcpy
arcpy.env.workspace = "C:/Raster"
rasterlist = arcpy.ListRasters()
for raster in rasterlist:
    myras = arcpy.Raster(raster)
    print(myras.name)
    print(myras.format)
```

该脚本打印每个栅格对象的名称和格式，但打印它们只是作为更有意义的任务的临时占位符。一旦获取了栅格对象，就可以将它们用于地理处理工具和地图代数语句中。

## 10.7 使用地理处理工具进行栅格分析

在脚本中处理栅格数据的一个重要方面是执行栅格数据分析。Spatial Analyst 和 Image Analyst 扩展模块中的大多数工具都可作为`arcpy.sa`和`arcpy.ia`模块的函数使用。前面的章节已经展示了从这些模块运行工具的示例，但这里将更详细地重新审视这一过程。

考虑以下从`arcpy.sa`模块运行坡度工具的示例：

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = ("C:/Raster")
elev = arcpy.Raster("C:/Raster/"elevation")
outraster = S hymn(elev)
```

坡度工具的语法如下：

```
Slope(in_raster, {output_measurement}, {z_factor}, 
      {method}, {z_unit}, {analysis_target_device})
```

然而，将此语法与坡度工具的对话框进行比较时，似乎缺少了一些内容。工具对话框显示输出栅格为必需参数，但`arcpy.sa`中函数的语法缺少此参数。

![坡度工具对话框显示输出栅格为必需参数。](img/ch10_fig001.jpg)

使用`arcpy.sa.Slope`运行坡度工具的输出是一个栅格对象，该对象被赋值给一个变量，如下所示：

```
outraster = Slope(elev)
```

将输出作为栅格对象返回与其他地理处理工具不同，其他工具的输出是工具的参数。重要的是要认识到，除非将输出赋值给变量，否则栅格对象不会被存储。例如，考虑以下代码行：


 
 ```
Slope(elev)
```

此代码运行 `Slope` 工具并返回一个栅格对象，但结果未被存储，因此这行代码实际上没有完成任何操作。

该栅格对象是临时的，但可以通过调用栅格对象的 `save()` 方法将其永久保存。不过，你无需将栅格对象设为永久，即可在同一脚本的后续步骤中使用它们。

以下示例先运行 `Slope` 工具，然后运行 `Con` 工具，根据 10 度的阈值将生成的坡度栅格分为两类：

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = "C:/Raster/Study.gdb"
elev = Raster("elevation")
slope = Slope(elev)
slope_con = Con(slope, 1, 0, "VALUE >= 10")
slope_con.save("slope_class")
```

脚本的结果是一个名为 `slope_class` 的新栅格数据集，其值为 0 和 1。运行 `Slope` 工具的结果仅作为临时栅格对象存储在内存中。这种脚本编写方式比将所有中间数据集写入磁盘更快，而且节省了文件存储空间。

如前面的示例所示，将地理处理工具作为 `arcpy.sa` 或 `arcpy.ia` 的函数运行时，其输出是一个栅格对象。此输出不是函数的参数。然而，某些栅格工具还有其他输出，这些输出则以不同的方式处理。

以 `Viewshed` 工具为例，该工具确定从一组观察位置可见的位置。此工具的一般语法如下：

```
Viewshed(in_raster, in_observer_features, {z_factor}, 
         {curvature_correction}, {refractivity_coefficient}, 
         {out_agl_raster})
```

必需的输入是输入表面栅格（例如，高程栅格）和一个或多个用作观察位置的点或折线要素。一个可选参数是 `out_agl_raster`，这被称为地面以上高度（AGL）栅格。AGL 表示必须添加到原本不可见单元格的高度，以使其至少被一个观察者看到。

首先，在不指定 AGL 输出的情况下运行 `Viewshed`：

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = "C:/Visibility"
dem = Raster("elevation")
obs = "summits.shp"
view = Viewshed(dem, obs)
view.save("view.tif")
```

`Viewshed` 工具的结果是一个栅格对象，可以根据需要将其永久保存。要获取可选的 AGL 输出，必须将其指定为函数的参数：

```
view = Viewshed(dem, obs, out_agl_raster="agl.tif")
```

AGL 输出直接保存为磁盘上的栅格数据集，而不是作为栅格对象返回。运行该工具仍然返回视域结果作为栅格对象，但第二个输出直接作为文件保存在磁盘上。

并非所有栅格工具都创建栅格数据集作为输出。以 `TabulateArea` 工具为例，该工具在两个数据集之间创建交叉制表，并将结果输出为表格。此工具的一般语法如下：

```
TabulateArea(in_zone_data, zone_field, in_class_data, class_field, 
             out_table, {processing_cell_size}, {classes_as_rows})
```

两个数据输入可以是整数栅格或要素图层。两个字段指定执行交叉制表时使用的区域和分类值。此工具的典型应用是使用高程区域栅格（例如，低、中、高）和土地利用（水域、草地、森林等），确定每个高程区域中每种土地利用类型的面积。输出表格包含每个区域中各类面积的汇总。

由于 `TabulateArea` 工具的输出是表格，因此不像其他栅格工具那样作为栅格对象返回，而是将输出表格指定为工具参数。以下脚本在高程区域和土地利用之间执行交叉制表，并将结果保存为地理数据库表格：

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = "C:/Raster/Study.gdb"
zones = Raster("elev_zones")
lc = Raster("landcover")
TabulateArea(zones, "VALUE", lc, "VALUE", "crosstab")
```

在此示例中，你无需将输出赋值给变量，因为输出表格已保存为永久的地理数据库表格。由于该工具不创建栅格输出，因此该工具返回结果对象，而不是像其他地理处理工具那样返回栅格对象。你无需使用此结果对象来保存输出表格，但它确实使得在后续步骤中使用输出或检索消息成为可能。

## 10.8 使用地图代数运算符

除了提供对所有地理处理工具的访问外，`arcpy.sa` 和 `arcpy.ia` 模块还包括地图代数运算符。这些运算符大多可作为数学工具集中的地理处理工具使用，但也可在 Python 中作为运算符使用。以下示例使用 `Times` 工具将高程值从英尺转换为米：

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = ("C:/Raster)
inras = arcpy.Raster("elev_ft")
outras = Times(inras, "0.3048")
outras.save("elev_m")
```

可以不使用 `Times` 工具，而是使用地图代数运算符（`*`）。代码的倒数第二行如下：

```
outras = inras * 0.3048
```

这种替代方式更短，但更重要的是，它使得相对容易地编写更复杂的地图代数表达式成为可能。

考虑适宜性模型的示例，其中你创建三个栅格，每个栅格代表适宜性模型中的不同因素。在最终分析步骤中，你想将这三个栅格相加并确定平均适宜性得分。你的代码可以如下：

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = ("C:/Raster")
f1 = arcpy.Raster("factor1")
f2 = arcpy.Raster("factor2")
f3 = arcpy.Raster("factor3")
temp1raster = Plus(f1, f2)
temp2raster = Plus(temp1raster, f3)
outraster = Divide(temp2raster, "3")
outraster.save("final")
```

`Plus` 工具必须使用两次才能将三个栅格相加，因为该工具一次只能使用两个输入。`Divide` 工具将三个栅格的和除以 3。使用地图代数表达式，此代码可以缩短如下：

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = ("C:/Raster")
f1raster = arcpy.Raster("factor1")
f2raster = arcpy.Raster("factor2")
f3raster = arcpy.Raster("factor3")
outraster = (f1 + f2 + f3) / 3
outraster.save("final")
```

这种表达式的使用节省了大量代码，并且更容易识别代表适宜性模型逻辑的地图代数表达式。如果这种语句看起来很熟悉，那可能是因为你之前使用过 `Raster Calculator`。

`Raster Calculator` 工具对话框如图中示例所示。

![栅格计算器工具对话框，显示用于创建地图代数表达式的栅格和工具类别部分。](img/ch10_fig002.jpg)

该对话框允许你通过从图层和工具中选择来创建表达式。例如，适宜性模型所需的表达式为

```
("factor1" + "factor2" + "factor3") / 3
```

在 `Raster Calculator` 工具对话框中，输出栅格在单独的条目中指定，如图所示。

![栅格计算器工具对话框，其中输入了来自文本的表达式作为地图代数表达式。](img/ch10_fig003.jpg)


 
该表达式看起来与之前使用的 Python 代码完全相同。实际上，栅格计算器工具中的地图代数表达式使用的是 Python 语法。例如，注意栅格名称周围的双引号，它们在表达式中是字符串。栅格计算器工具是少数不属于 ArcPy 的地理处理工具之一。它可以作为独立工具使用，也可以作为 ModelBuilder 中的工具使用，但它不是 ArcPy 中的函数。原因是你可以直接在脚本中编写地图代数表达式，而无需使用单独的函数。

表 10.1 列出了 `arcpy.sa` 和 `arcpy.ia` 模块中可用的地图代数运算符。它们分为四类：算术运算、位运算、布尔运算和关系运算。最后一列显示了空间分析工具中的等效工具。

表 10.1 地图代数运算符

| 类别 | 运算符 | 描述 | 空间分析工具 |
| --- | --- | --- | --- |
| 算术运算 | `-` | 减法 | Minus |
| | `-` | 一元负号 | Negate |
| | `%` | 取模 | Mod |
| | `*` | 乘法 | Times |
| | `/` | 除法 | Divide |
| | `//` | 整数除法 | n/a |
| | `+` | 加法 | Plus |
| | `+` | 一元正号 | n/a |
| | `**` | 幂运算 | Power |
| 位运算 | `>>` | 位右移 | Bitwise Right Shift |
| | `<<` | 位左移 | Bitwise Left Shift |
| 布尔运算 | `~` | 布尔补 | Boolean Not |
| | `&` | 布尔与 | Boolean And |
| | `^` | 布尔异或 | Boolean XOr |
| | `&#124;` | 布尔或 | Boolean Or |
| 关系运算 | `<` | 小于 | Less Than |
| | `<=` | 小于等于 | Less Than Equal |
| | `>` | 大于 | Greater Than |
| | `>=` | 大于等于 | Greater Than Equal |
| | `==` | 等于 | Equal To |
| | `!=` | 不等于 | Not Equal |

对每个运算符的详细讨论超出了本章的范围，但有一些观察值得注意：

* 大多数运算符在数学工具集中都有等效工具，但有两个没有：`//`（整数除法）和 `+`（一元正号）。不过，可以使用其他工具的组合来完成相同的任务。

* 数学工具集中的许多工具在 Python 中没有等效的地图代数运算符，包括常用的工具如 `Abs`、`Int`、`Float`、`Exp10` 和 `Log10`。

下面通过几个示例说明一些最常见的地图代数运算符。考虑一个高程栅格，其值范围约为 1,500 到 4,000 英尺。在适宜性模型的一部分中，你想识别 2,500 到 3,000 英尺之间的区域。以下脚本使用地图代数执行此任务，并将结果保存到新栅格：

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = "C:/Raster/Study.gdb"
elev = arcpy.Raster("elevation")
goodelev = (elev > 2500) & (elev < 3000)
goodelev.save("elev_good")
```

结果为新的栅格数据集，其值为 1（高程在 2,500 到 3,000 之间）和 0（所有其他高程值）。如果输出用于后续分析步骤，通常不需要将结果保存为新的永久栅格。然而，在测试代码时，你可能需要保存中间步骤以可视化结果并确认其正确性。

注意地图代数语句如何使用括号来确保运算符按正确的顺序运行。例如，没有括号的相同语句是

```
elev > 2500 & elev < 3000
```

该语句会产生错误：

```
ValueError: The truth value of a raster is ambiguous. Invalid use of raster with Boolean operator or function. Check the use of parentheses where applicable.
```

具体来说，`& elev` 是无效的，因为 `elev` 栅格对象不是布尔值。正确使用括号可确保布尔与运算符（`&`）位于两个布尔栅格之间。有关使用地图代数运算符的详细信息，包括运算符优先级，请参阅 ArcGIS Pro 帮助主题"在地图代数中使用运算符"。

为了扩展该示例，考虑一个使用修改后的安德森土地覆盖分类系统的土地覆盖栅格。土地覆盖值范围从 11（开阔水域）到 95（挺水草本湿地）。感兴趣的土地覆盖值为 41（落叶林）、42（常绿林）和 43（混交林）。脚本必须识别这些森林区域，这可以使用布尔或（`|`）运算符来实现。最后，必须将高程范围和感兴趣的土地覆盖类型结合起来，生成一个仅包含 2,500 到 3,000 英尺之间森林区域的栅格。脚本解决方案如下：

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = "C:/Raster/Study.gdb"
elev = arcpy.Raster("elevation")
lc = arcpy.Raster("landcover")
goodelev = (elev > 2500) & (elev < 3000)
goodland = (lc == 41) | (lc == 42) | (lc ==43)
result = goodelev & goodland
result.save("final")
```

在此解决方案中，仅将最终结果保存为永久栅格。地图代数运算还有许多其他应用。地图代数运算符可以与常规工具结合使用，以创建更复杂的表达式。

## 10.9 使用 `arcpy.sa` 和 `arcpy.ia` 模块的类

`arcpy.sa` 和 `arcpy.ia` 模块包含几个类，主要用于定义栅格工具的参数。通常，这些类用作栅格工具参数的快捷方式，否则这些参数需要更复杂的字符串值。

以重分类工具为例。使用该工具时，栅格单元会根据重映射表（也称为重分类表）获得新值。重映射表显示了每个旧值如何映射到新值。图中的工具对话框显示了一个示例，其中土地覆盖栅格作为适宜性模型的一部分被重分类为几个新值。

![重分类工具对话框，显示土地覆盖值被重分类为新的整数值。](img/ch10_fig004.jpg)

在此示例中，输入值由描述土地覆盖类型的字符串组成，但这些值也可以是数字。

重分类工具的语法为

```
Reclassify(in_raster, reclass_field, remap, {missing_values})
```

将重映射表的所有值直接作为参数输入会很复杂，因为该表可能有很多条目。相反，使用 `remap` 参数，以便可以将重映射表创建为单独的对象。根据重分类的性质，可以使用两个类作为 `remap` 参数：

* `RemapValue`——要重分类的单个输入值列表

* `RemapRange`——要重分类的输入值范围列表

`RemapValue` 对象的语法为

```
RemapValue(remapTable)
```

`remapTable` 对象使用 Python 列表的列表来定义，其中每个列表包含旧值和新值，类似于工具对话框中的重映射表。用于 `RemapValue` 对象的重映射表语法为

```
[[oldValue1, newValue1], [oldValue2, newValue2], ...]
```

以下代码说明了如何使用重映射对象对表示土地覆盖的栅格进行重分类：

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = "C:/Raster"
myremap = RemapValue([["Brush/transitional", 2],
                      ["Water", 0], ["Barren land", 1],
                      ["Built up", 1], ["Agriculture", 3],
                      ["Forest", 5], ["Wetlands", 4]])
outreclass = Reclassify("landuse", "LANDUSE", myremap)
outreclass.save("lu_reclass")
```

除非需要将输入中的 NoData 值分配为不同的值，否则不需要为 NoData 添加条目。使用重分类工具对话框时，你可以选择将在工具对话框中创建的重映射表保存为文本文件，或将以前创建的重映射表作为文本文件加载到工具对话框中。对于脚本，重映射表必须在脚本中创建为 Python 列表。


 
`RemapRange`对象的工作方式类似，但使用的是范围而非单个值。用于`RemapRange`对象的重映射表语法为

```
[[startValue, endValue, newValue], ...]
```

以下代码展示了如何使用重映射对象对高程栅格进行重新分类：

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = ("C:/Raster")
myremap = RemapRange([[1, 1000, 0], [1000, 2000, 1],
                      [2000, 3000, 2], [3000, 4000, 3]])
outreclass = Reclassify("elevation", "VALUE", myremap)
outreclass.save("elev_recl")
```

请注意，第一个范围的结束值（1–1000）与第二个范围的起始值（1000–2000）相同，依此类推。这种重映射表在数据连续时很常见，例如高程栅格的情况。除了`Reclassify`工具外，重映射表还用于`Weighted Overlay`工具。

`arcpy.sa`模块还包含许多其他类。它们可以根据逻辑功能分为几类。表 10.2 列出了这些类别。

**表 10.2 `arcpy.sa`模块的类类别**

| 类别 | 描述 |
| --- | --- |
| Fuzzy | 定义模糊逻辑分析的隶属函数 |
| Horizontal Factor | 标识路径距离工具的水平因子 |
| Kriging Model | 定义使用克里金法创建表面的模型 |
| Neighborhood | 定义一系列工具的输入邻域 |
| Overlay | 创建加权叠加和加权求和工具的输入表 |
| Radius | 标识 IDW 和克里金工具的半径 |
| Remap | 定义重分类和加权叠加工具中使用的重映射表 |
| Time | 标识太阳辐射工具中使用的时间间隔 |
| Topo | 定义 Topo To Raster 工具的输入 |
| Transformation Function | 定义按函数重缩放工具的变换类型 |
| Vertical Factor | 标识路径距离工具的垂直因子 |

`arcpy.ia`模块包含几个类，包括`Mensuration`，用于处理像素块和栅格集合：`PixelBlock`、`PixelBlockCollection`和`RasterCollection`。这些类主要用于准备栅格数据以供其他工具使用。

在`arcpy.sa`模块中更广泛使用的类中，除了已经讨论过的重映射类之外，还有邻域类，它们定义了不同形状和大小的邻域。例如，考虑`Focal Statistics`工具。该工具以及`Neighborhood`工具箱中的其他工具都需要定义特定的邻域。

![Focal Statistics 工具对话框，显示邻域参数设置。](img/ch10_fig005.jpg)

邻域设置因邻域类型而异。例如，对于默认的矩形邻域，设置包括以单元格或地图单位表示的高度和宽度。然而，对于楔形邻域，参数包括起始角度、结束角度以及以单元格或地图单位表示的半径。

![楔形邻域类型的设置，包括半径、起始角度、结束角度和单位类型。](img/ch10_fig006.jpg)

由于这些参数的可变性，邻域函数包含一个邻域对象。例如，`Focal Statistics`工具的语法如下：

```
FocalStatistics(in_raster, {neighborhood}, {statistics_type},
                {ignore_nodata}, {percentile_value}))
```

六种邻域对象各自具有其独特的参数集。它们如下：

* `NbrAnnulus`—定义环形邻域，通过指定内圆和外圆的半径（以地图单位或单元格数表示）来创建。
* `NbrCircle`—定义圆形邻域，通过指定半径（以地图单位或单元格数表示）来创建。
* `NbrIrregular`—定义不规则邻域，通过核文件来创建。
* `NbrRectangle`—定义矩形邻域，通过指定高度和宽度（以地图单位或单元格数表示）来创建。
* `NbrWedge`—定义楔形邻域，通过指定半径和两个角度（以地图单位或单元格数表示）来创建。
* `NbrWeight`—定义权重邻域，标识要包含在邻域内的单元格位置以及用于乘以输入栅格单元格值的权重。

例如，`NbrRectangle`对象的语法为

```
NbrRectangle({width}, {height}, {units})
```

以下代码定义了一个邻域对象，并在`FocalStatistics`函数中使用它：

```
import arcpy
from arcpy.sa import *
arcpy.env.workspace = "C:/Raster"
mynbr = NbrRectangle(5, 5, "CELL")
outraster = FocalStatistics("landuse", mynbr, "VARIETY")
outraster.save("lu_var")
```

在此示例中，输出是基于 5×5 单元格矩形邻域的土地覆盖多样性栅格。

许多其他类别的类较为专业，仅用于一个或少数几个工具。例如，地形类包含九个类，但仅用于`Topo to Raster`工具。

## 10.10 使用栅格单元格迭代器

`arcpy.sa`模块提供了另一种处理栅格数据的方法，称为栅格单元格迭代器（RCI）。栅格单元格迭代器，也称为栅格迭代器，可以遍历一个或多个栅格的所有单元格。您可以读取和写入单个单元格值，单元格通过其在栅格中的位置引用，使用由行和列对组成的索引系统。这种处理栅格的方法与地理处理工具不同，后者通常处理整个栅格，而不显式检查每个位置的单个单元格值。

RCI 的典型任务包括为特定单元格赋值、创建空栅格以及处理 NoData 值。RCI 作为 ArcPy 的`arcpy.sa`模块的一部分提供。ArcGIS Pro 应用程序没有直接等效的功能，因此无法使用地理处理工具复制相同的功能。

RCI 的功能可以通过两种方式使用：（1）使用在栅格对象上定义的隐式迭代器，以及（2）使用显式的`RasterCellIterator`类。关键区别在于，隐式迭代器仅适用于单个栅格数据集，而显式迭代器设计用于处理多个栅格数据集。在本节中，仅讨论隐式迭代器。有关显式迭代器的详细信息，请参阅 ArcGIS Pro 帮助页面中`RasterCellIterator`类的文档。

使用 RCI 需要使用`Raster`类创建的栅格对象。以下代码创建一个名为`vegras`的栅格对象：

```
from arcpy.sa import *
vegras = Raster("C:/Raster/vegetation.tif")
```

在此栅格对象上定义了一个隐式迭代器，它枚举行和列索引对。无需额外的代码即可开始使用迭代器，因为它在创建栅格对象时即可用。按照惯例，行通常用小写字母`i`表示，列用字母`j`表示。栅格中任何单元格的位置都可以通过其索引对`[i, j]`来引用。单元格值可以使用此索引对获取——例如，`vegras[i, j]`。

以下代码遍历栅格对象中的所有单元格，并使用此索引表示法打印每个单元格的位置及其值：

```
for i, j in vegras:
    print(i, j, veg[i, j])
```

考虑一个只有五行五列的小栅格，具有五个不同的单元格值，如图所示。


 
 ![栅格包含五种不同的像元值（1、2、3、4 和 5），以不同颜色显示。](img/ch10_fig007.jpg)

前述示例脚本输出的顶部部分如下：

```
0 0 5
0 1 5
0 2 2
0 3 5
0 4 2
1 0 5
1 1 2
...
```

完整输出共 25 行，每个像元一行。打印整个栅格的像元值本身并无实际用途，但它说明了隐式栅格迭代器的用途——检查所有像元的值，以及使用索引表示法定位单个像元。

使用 RCI 的一个常见任务是为特定栅格像元赋值并修改栅格数据集。当从现有栅格数据集创建栅格对象时，其 `readOnly` 属性设置为 `True`。要修改栅格数据集，必须将此属性设置为 `False`。一旦栅格像元被赋予新值，必须使用 `save()` 方法保存栅格数据集。完整脚本如下：

```
from arcpy.sa import *
vegras = Raster("C:/Raster/vegetation.tif")
vegras.readOnly = False
for i, j in vegras:
    if vegras[i, j] == 4:
        vegras[i, j] = 2
vegras.save()
```

在此脚本中，栅格迭代器用于遍历所有像元，如果像元值等于 4，则将其替换为 2。结果栅格如图所示。

![栅格包含四种不同的像元值（1、2、3 和 5），以不同颜色显示，像元值 4 已更改为 2。](img/ch10_fig008.jpg)

这种细粒度控制的另一个示例是根据特定位置更改像元值。以下脚本更改栅格数据集中单行像元的值：

```
from arcpy.sa import *
vegras = Raster("C:/Raster/vegetation.tif")
vegras.readOnly = False
for i, j in vegras:
    vegras[4, j] = 5
vegras.save()
```

在此脚本中，第 4 行的所有像元值都被替换为 5。结果栅格如图所示。

![栅格包含四种不同的像元值（1、2、3 和 5），以不同颜色显示，最底行已更改为值 5。](img/ch10_fig009.jpg)

使用栅格迭代器的另一个典型示例是处理 NoData 值。NoData 像元值在 Python 中对应于值 `NaN`。`NaN` 代表"非数字"，用于表示缺失值。可以使用 `math` 模块或 `NumPy` 包来处理 `NaN` 值。以下脚本使用 `math.nan`（一个浮点型 `NaN` 值）将特定像元值更改为 NoData。

```
import math
from arcpy.sa import *
vegras = Raster("C:/Raster/vegetation.tif")
vegras.readOnly = False
for i, j in vegras:
    if vegras[i, j] == 3:
        vegras[i, j] = math.nan
vegras.save()
```

在此脚本中，所有值为 3 的像元都被替换为 NoData 值。结果栅格如图所示。

![栅格包含三种不同的像元值（1、2 和 5），以不同颜色显示，像元值 3 不再可见。](img/ch10_fig010.jpg)

要查询像元值是否为 NoData，可以使用 `math.isnan()` 函数。该函数判断一个值是否为 `NaN`，并返回布尔值。

其中一些结果也可以使用其他方法实现——例如，使用重分类等地理处理工具，或使用 `Con` 语句的地图代数表达式。但 RCI 提供了这些方法无法实现的额外细粒度控制，并且更改是直接对现有栅格数据集进行的，而不是生成新的栅格对象。更高级的示例请参阅栅格像元迭代器文档。

## 10.11 使用 Spatial Analyst 函数

`arcpy.sa` 和 `arcpy.ia` 模块包含许多用于处理栅格数据的附加函数。这些函数大多基于 ArcGIS Pro 中的栅格函数。ArcGIS Pro 中的栅格函数是直接将处理应用于栅格数据集的像元，而不将新栅格写入磁盘的操作。这种处理与地理处理工具形成对比，后者通常将结果以新栅格数据集的形式写入磁盘。使用栅格函数时，计算在栅格显示时应用于像元，因此仅处理屏幕上可见的像元。栅格函数的输出是一个虚拟栅格图层。

在 ArcGIS Pro 应用程序中，可以从**影像**选项卡访问栅格函数，点击**栅格函数**，将弹出栅格函数窗格。

![栅格函数窗格 adaptable，显示"分析"类别下选中的栅格函数。](img/ch10_fig011.jpg)

栅格函数包含许多函数。有些函数等效于地理处理工具（例如，加权叠加），而其他函数则是唯一的（例如，风寒）。每个函数都有一个对话框，外观类似于地理处理工具对话框。

![风寒属性对话框，带有参数，类似于地理处理工具对话框。](img/ch10_fig012.jpg)

栅格函数对话框和地理处理工具对话框有几个区别，但关键区别在于栅格函数的输出是新的虚拟栅格图层，而不是保存到磁盘的新栅格数据集。这就是为什么栅格函数对话框显示**创建新图层**（而不是**运行**），并且没有输出参数。

栅格函数以栅格函数模板（RFT）的形式存储。可以使用函数编辑器创建包含一系列栅格函数的工作流。函数编辑器是一种可视化编程语言，类似于 ModelBuilder，但专为影像和栅格分析工作流设计。这些工作流可以保存为新的 RFT。栅格函数使用 Python 编写，但代码在 ArcGIS Pro 中不易访问。可以在 ArcGIS Pro 安装文件夹中找到一些相关的 `.py` 文件，通常位于 `C:\Program Files\ArcGIS\Pro\Resources\Raster\Functions\System`。图中显示了脚本 `Windchill.py` 作为示例。

![IDLE 中的脚本窗口，显示 Windchill.py 脚本的代码。](img/ch10_fig013.jpg)

您也可以创建自己的自定义栅格函数，这些函数使用 Python 编写。尽管栅格函数使用 Python，但它们不使用 ArcPy。例如，前述的 `Windchill.py` 脚本不使用 `import arcpy`，而是主要依赖 `NumPy` 进行栅格数据处理。

尽管栅格函数不使用 ArcPy，但许多栅格函数也是 `arcpy.sa` 和 `arcpy.ia` 模块的函数。这些函数有效地复制了功能，但使得从 ArcPy 内部使用选定的栅格函数成为可能。这些函数中的许多不需要 Spatial Analyst 或 Image Analyst 许可，但它们是 `arcpy.sa` 和 `arcpy.ia` 模块的一部分。

以 `arcpy.sa` 的 `WindChill()` 函数为例。该函数的语法如下：

```
WindChill(temperature_raster, wind_speed_raster, {temperature_units}, 
          {wind_speed_units}, {wind_chill_units})
```

该函数使用温度和风度输入栅格，使用众所周知的公式计算风寒因子。温度单位的默认值是华氏度，风度单位的默认值是英里每小时（`mph`）。以下示例脚本使用默认单位创建新的风寒栅格，如下所示：

```
from arcpy.sa import *
arcpy.env.workspace = "C:/Raster"
t = "temperature.tif"
ws = "windspeed.tif"
chill = WindChill(t, ws)
chill.save("windchill.tif")
```

由于 `WindChill()` 函数的输出是临时栅格对象，因此使用 `save()` 方法将其保存为永久文件。


 
需要认识到，`WindChill()`函数是`arcpy.sa`模块中的一个函数，因此它可以在使用其他 ArcPy 功能的脚本中使用。该功能与 ArcGIS Pro 中“栅格函数”窗格中名为“风寒”的栅格函数完全相同。但是，您无需导入此功能，因为与地理处理工具不同，ArcGIS Pro 中的栅格函数无法使用 ArcPy 调用。此外，脚本`WindChill.py`也不会被直接使用。如果您有兴趣了解计算的确切执行方式，可以参考此脚本，但执行计算的实际代码在导入`arcpy.sa`模块时即可使用。底层代码被复制以进一步增强 ArcPy 的功能。

数十种栅格函数可作为`arcpy.sa`和`arcpy.ia`模块的函数使用。这些函数按多个类别组织，包括分析、外观、波段指数、分类、转换、校正、数据管理、距离、水文、数学、重分类、统计和表面。其中一些函数需要 Spatial Analyst 或 Image Analyst 许可，但许多不需要。尽管与地理处理工具存在一些重叠，但许多函数提供了独特的分析和处理能力。

## 10.12 使用 NumPy 数组

还有两个函数需要提及：`NumPyArrayToRaster()`和`RasterToNumPyArray()`。这些是常规的 ArcPy 函数，不是`arcpy.sa`或`arcpy.ia`模块的函数。这两个函数允许在栅格和 NumPy 数组之间进行转换。

NumPy 数组旨在处理非常大的数据集。NumPy 是一个用于 Python 科学计算的 Python 包。NumPy 是"numerical Python"的缩写，通常发音为 NUM-pie，但有时也发音为 NUM-pee。除其他功能外，NumPy 提供了一个强大的 n 维数组对象。这种类型的对象使得在数据库之间移动数据成为可能。例如，SciPy 包包含许多可能对应用程序有用的算法，如傅里叶变换、最大熵模型和多维图像处理等。与其尝试在 ArcGIS Pro 中构建执行这些专门功能的工具或模型，不如编写一个将栅格转换为 NumPy 数组的脚本，然后调用 SciPy 包中的专门函数。一个通用脚本如下：

```
import arcpy
import scipy
from arcpy.sa import *
inRaster = arcpy.Raster("C:/Raster/myraster")
my_array = RasterToNumPyArray(inRaster)
outarray = scipy.<module>.<function>(my_array)
outraster = NumPyArrayToRaster(outarray)
outraster.save("C:/Raster/result")
```

这是一个简化的示例，引用了一个通用的 SciPy 函数，但它说明了如何使用 NumPy 数组函数将数据导出以使用另一个包进行处理，并将结果导入回 ArcGIS Pro 兼容的格式——所有这些都在同一个 Python 脚本中完成。

除了支持专门功能外，NumPy 数组还用于更简单的任务以提高性能。NumPy 数组被读入内存，这使得处理它们非常快。例如，以下脚本在将栅格转换为 NumPy 数组后确定栅格的基本描述性统计：

```
import arcpy
import numpy
raster = "C:/Raster/elevation"
array = arcpy.RasterToNumPyArray(raster)
print(array.min())
print(array.max())
print(array.mean())
print(array.std())
```

相同的基本统计也可以直接作为栅格对象的属性获得，如下所示：

```
import arcpy
dem = arcpy.Raster("C:/Raster/elevation")
print(dem.minimum)
print(dem.maximum)
print(dem.mean)
print(dem.standardDeviation)
```

尽管两种解决方案产生相同的统计结果，但使用 NumPy 数组通常更快。此外，NumPy 包含许多其他在 ArcPy 中没有直接等效功能的函数——例如，中位数和方差。

在某些情况下，您可以直接将栅格和其他数据集读入 NumPy，而无需依赖 ArcGIS 转换函数。考虑一个 ASCII 格式的高程数据集示例。此文本文件遵循特定类型的格式。ASCII 是一种常用的格式，用于在应用程序和平台之间传输数据。这种类型的文件可以使用 ArcGIS Pro 中的 ASCII 转栅格工具转换为栅格数据集，但也可以使用`numpy.loadtext()`函数直接读取到 NumPy 数组。在文本编辑器中打开时，表示栅格数据的典型 ASCII 文件如下图所示。

![在记事本中作为文本打开的 ASCII 文件。](img/ch10_fig014.jpg)

前六行代表头信息，包括列数和行数、左下角单元格的左下角 x,y 坐标、单元格大小和 NoData 值。读取 ASCII 文件时，这前六行不应属于实际的高程值。您可以使用`numpy.loadtxt()`函数的`skiprows`参数跳过前六行，如下所示：

```
import numpy
infile = "C:/Project/dem.asc"
array = numpy.loadtxt(infile, skiprows=6)
print array.min()
print array.max()
print array.mean()
print array.std()
```

能够使用 NumPy 和 SciPy 处理栅格数据集，可以获得许多额外的分析功能。

## 要点回顾

- ArcPy 包含`arcpy.sa`（Spatial Analyst）和`arcpy.ia`（Image Analyst）模块，它们提供了许多地理处理工具来访问和处理影像和栅格数据。
- ArcPy 的`Raster`类用于引用栅格数据集。栅格对象在使用 Python 脚本处理栅格数据集时非常重要，因为它们被广泛用作地理处理工具和地图代数语句的输入和输出。
- ArcPy 包含几个用于处理栅格数据的函数。`Describe()`和`da.Describe()`函数描述栅格数据集和栅格波段。`ListRasters()`函数列出工作空间中的栅格。
- `arcpy.sa`和`arcpy.ia`模块将栅格分析和地图代数集成到 Python 环境中。除了提供对 Spatial Analyst 和 Image Analyst 工具箱中所有工具的访问外，这些模块还包含几个地图代数运算符，使栅格脚本编写更加高效。
- `arcpy.sa`和`arcpy.ia`模块还包含几个类，主要用于定义栅格工具特有的特定参数。
- 栅格单元迭代器可以遍历一个或多个栅格的所有单元。单元通过其在栅格中的位置使用由行和列对组成的索引系统来引用。您可以读取和写入栅格单元值，这提供了地理处理工具中找不到的详细控制级别。
- ArcGIS Pro 中的栅格函数是直接将处理应用于栅格数据集单元的操作，而无需将新栅格写入磁盘。许多栅格函数也可作为`arcpy.sa`和`arcpy.ia`的函数使用，为栅格数据的处理和分析提供额外的功能。此功能包括几个不可用作地理处理工具的专门函数。
- 转换函数可用于将栅格导出到 NumPy 数组，从而可以使用其他 Python 包的分析函数。

## 关键术语

- ASCII
- 单元格
- 压缩
- 连续栅格


 
 *   离散栅格
*   头文件
*   影像
*   地图代数
*   地图代数运算符
*   镶嵌数据集
*   多波段栅格
*   邻域
*   NumPy 数组
*   像元
*   栅格
*   栅格波段
*   栅格像元迭代器 (RCI)
*   栅格数据集
*   栅格函数
*   栅格迭代器
*   栅格对象
*   重映射表
*   单波段栅格
*   空间分辨率

## 复习题

*   什么是`raster`对象，为什么使用栅格的地理处理操作和地图代数表达式通常会产生临时输出？
*   `arcpy.sa`和`arcpy.sa`模块中哪些函数用于处理栅格，哪些函数是常规的 ArcPy 函数？
*   栅格数据集和栅格波段之间有什么区别，这些区别如何影响使用 Python 访问其属性的方式？
*   在 Python 脚本中使用地图代数语句而不是等效的地理处理工具来完成相同任务，有哪些优势？
*   举例说明使用 Python 进行地图代数处理栅格的用法。
*   描述使用 Python 对栅格数据集进行重新分类的步骤。
*   解释栅格像元迭代器如何用于修改栅格数据集，以及它提供了哪些地理处理工具所没有的功能。
*   ArcGIS Pro 中的栅格函数与`arcpy.sa`或`arcpy.ia`中的等效函数有什么区别？

# 第 11 章 地图脚本

## 11.1 简介

本章介绍 ArcPy 制图模块，也称为`arcpy.mp`。该模块的主要目的是操作现有项目（`.aprx`）和图层文件（`.lyrx`）的内容。这包括处理地图、图层和表格；应用符号系统；以及管理布局。

制图模块包含许多函数和类。要利用 Python 使用该制图模块，需要对 ArcGIS Pro 中的制图相关任务有很好的熟悉度，因为许多函数和类复制了 ArcGIS Pro 应用程序中的典型工作流。

## 11.2 使用 ArcPy 制图模块

ArcPy 制图模块可自动化 ArcGIS Pro 工作流，以加快重复性任务。ArcPy 制图模块的一些典型用途包括：

*   查找具有特定数据源的图层，并将其替换为另一个数据源
*   修改多个地图中特定图层的显示属性
*   生成描述项目内容的报告，包括地图、图层、表格和布局
*   在项目的多个布局中搜索并替换文本字符串

高度可视化的 ArcGIS Pro 环境是创建新项目以及在项目中创建地图、图层和布局的推荐应用程序。然而，一旦创建完成，ArcPy 制图模块可以自动化某些制图任务，尤其是跨多个元素的重复性任务。ArcPy 制图模块允许您自动化许多通常使用 ArcGIS Pro 执行的任务。

使用 ArcPy 制图模块遵循 ArcGIS Pro 会话中使用的工作流。例如，典型的工作流包括打开项目、修改地图属性、添加图层、修改该图层的属性、更改布局的多个元素，然后将该布局导出为 PDF 文件。使用 ArcPy 制图模块的函数和类的脚本可以自动化这些步骤。

## 11.3 引用项目

ArcGIS Pro 中的项目以`.aprx`文件形式存储在磁盘上，例如`C:\Mapping\Study.aprx`。ArcPy 制图模块允许您引用和操作`.aprx`文件，以及包含单个图层属性的图层文件（`.lyrx`）。

您可以通过两种方式开始使用 ArcPy 制图模块处理项目：（1）引用存储在磁盘上的现有`.aprx`文件，或（2）使用当前 ArcGIS Pro 会话中的项目。`arcpy.mp.ArcGISProject()`函数可实现这两种方式。该函数的语法为

```
arcpy.mp.ArcGISProject(aprx_path)
```

`aprx_path`参数是一个字符串，表示磁盘上`.aprx`文件的完整路径。以下代码引用 ArcGIS Pro 项目：

```
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Study.aprx")
```

这种方法用途广泛，因为它既可以在 ArcGIS Pro 应用程序内工作，也可以在独立脚本中工作。因此，这种语法是最广泛使用和推荐的方法。

要使用 ArcGIS Pro 中的当前项目，使用关键字`CURRENT`（全部大写字母）：

```
aprx = arcpy.mp.ArcGISProject("CURRENT")
```

要使用`CURRENT`关键字，必须正在运行 ArcGIS Pro，并且此方法只能从 ArcGIS Pro 应用程序内部使用。这包括在 ArcGIS Pro 的 Python 窗口中运行代码或运行脚本工具。`CURRENT`关键字不适用于独立脚本，因为在运行时不识别 ArcGIS Pro 应用程序。

当使用现有的`.aprx`文件时，脚本可以独立于 ArcGIS Pro 运行。使用系统路径打开 ArcGIS Pro 项目是推荐的，因为它使您的代码更加通用，并让您对脚本的运行方式有更多控制。不过，使用`CURRENT`关键字可以快速在 Python 窗口中测试代码。每当您在示例脚本中看到使用`CURRENT`关键字时，通常可以将其替换为`.aprx`文件的完整路径。

`ArcGISProject()`函数返回一个`ArcGISProject`对象。换句话说，`ArcGISProject`既是`arcpy.mp`模块的函数，也是其类。`ArcGISProject`类提供对项目的许多不同属性和方法的访问。该类还提供对项目中其他对象的访问。例如，要获取地图、图层或布局，必须首先引用`ArcGISProject`对象。因此，`ArcGISProject`对象通常是制图脚本中创建的第一个对象引用。


 
一旦创建了`ArcGISProject`对象，就可以读取和修改项目的属性。在了解如何进行这些更改之前，首先考虑如何保存它们。如果你在 ArcGIS Pro 中处理一个项目并进行更改（例如添加图层），可以通过两种方式保存`.aprx`文件：单击**保存**或**另存为**。使用**保存**时，更改会保存到同一个`.aprx`文件中；使用**另存为**时，更改会保存到你指定的新`.aprx`文件中。在脚本环境中，`ArcGISProject`对象使用`save()`和`saveACopy()`方法。`saveACopy()`方法与 ArcGIS Pro 应用程序中的**另存为**选项功能相同。

当在脚本中引用`ArcGISProject`对象时，`.aprx`文件会被锁定。此锁定阻止其他应用程序对该文件进行更改。因此，当脚本中不再需要某个项目时，使用 Python 的`del`语句移除对该项目的引用是一种良好的做法。该语句不会删除实际的`.aprx`文件，只会删除内存中对对象的引用。因此，地图脚本通常具有以下结构：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Study.aprx")
<修改项目属性的代码>
aprx.save()
del aprx
```

当脚本运行结束时，Python 会自动移除对对象的引用，因此`del`语句不是必需的，但它仍然可以降低出现意外锁定的可能性。

要引用磁盘上的`.aprx`文件，必须提供完整路径——例如，`C:\Mapping\Study.aprx`。与处理数据集和其他文件不同，仅设置工作空间对`.aprx`文件来说是不够的。考虑以下代码：

```
import arcpy
arcpy.env.workspace = "C:/Mapping"
aprx = arcpy.mp.ArcGISProject("Study.aprx")
```

设置工作空间没有任何效果，并且会产生错误，除非脚本与`.aprx`文件位于同一文件夹中。换句话说，类似`arcpy.mp.ArcGISProject("Study.aprx")`的引用仅在脚本和`.aprx`文件位于同一文件夹时才有效。否则，必须提供完整路径。然而，许多脚本出于其他原因使用工作空间。如果`.aprx`文件位于该工作空间中，可以使用以下代码来引用完整路径：

```
import arcpy
import os
ws = "C:/Mapping"
arcpy.env.workspace = ws
aprxpath = os.path.join(ws, "Study.aprx")
aprx = arcpy.mp.ArcGISProject(aprxpath)
```

## 11.4 访问项目属性和方法

`ArcGISProject`对象的属性包括基本的描述性属性，例如`activeMap`（与聚焦视图关联的地图）、`dateSaved`（项目上次保存的日期）、`documentVersion`（上次保存时的文档版本）和`filePath`（完整的项目路径和文件名）。这些属性都是只读的。其他几个属性是可读写的，包括`defaultGeodatabase`（项目的默认地理数据库位置）、`defaultToolbox`（项目的默认工具箱）和`homeFolder`（项目的主文件夹位置）。

例如，以下代码打印一些只读属性：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
print(aprx.documentVersion)
print(aprx.filePath)
del aprx
```

`del`语句确保移除项目锁定。

脚本的打印输出如下：

```
3.2.0
C:/Mapping/Demo.aprx
```

要更改其中一个读写属性，必须为属性分配新值，并保存项目，如下所示：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
aprx.defaultGeodatabase = "C:/Mapping/Data.gdb"
aprxorer.save()
del aprx
```

尽管代码的第三行看起来像一个简单的赋值语句，但该代码会验证地理数据库的完整路径和文件名。如果地理数据库不存在，赋值语句将导致错误。

在查看这些示例时，请记住它们可用于自动化更复杂的任务，例如对多个项目进行更改，而不仅仅是一个。

除了属性之外，`ArcGISProject`对象还提供了几种方法，包括已经提到的`save()`和`saveACopy()`方法，以及用于处理项目内容的方法。这里将详细回顾这些方法。

`importDocument()`方法可以将地图文档（`.mxd`文件）、球体文档（`.3dd`文件）和场景文档（`.sxd`）导入到项目中。ArcGIS Desktop 10.x 使用单独的应用程序来处理这些文档——即分别使用 ArcMap、ArcGlobe 和 ArcScene。这些应用程序的功能已集成到 ArcGIS Pro 中。你还可以导入地图文件（`.mapx`）、布局文件（`.pagx`）和报告文件（`.rptx`）的内容。该方法的语法如下：

```
ArcGISProject.importDocument(document_path, {include_layout}, 
                             {reuse_existing_maps})
```

`document_path`变量是一个字符串，表示文档的完整路径和名称。一次只能导入一个文档，因此要导入多个文档，必须重复该方法。地图文档始终包含布局，而球体文档和场景文档则不包含。可选的`include_layout`参数是一个布尔值，用于指示是否要导入布局。默认值为`True`。如果将此参数设置为`False`，则仅导入地图文档的数据框作为地图，而不导入布局。可选的`reuse_existing_maps`参数是一个布尔值，用于在导入布局文件（`.pagx`）时避免重复地图。以下示例说明如何导入地图文档：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
aprx.importDocument("C:/Mapping/Austin.mxd")
aprx.saveACopy("C:/Mapping/Demo_copy.aprx")
del aprx
```

地图文档由一个或多个数据框和一个布局组成。原始数据框和布局将转换为 ArcGIS Pro 地图和布局格式。使用 Python 中的此方法导入地图文档与在 ArcGIS Pro 中执行相同任务类似。在 ArcGIS Pro 的目录窗格中，浏览到`.mxd`文件，右键单击，然后单击**导入并打开**。`arcpy.mp`模块尝试在 ArcGIS Pro 中复制其中一些地图工作流，但存在差异。在这种情况下，`importDocument()`方法提供了排除布局的选项（这在 ArcGIS Pro 的**导入并打开**中是不可能的），而在 ArcGIS Pro 中使用**导入并打开**会在视图中打开其中一个地图或布局（这是`importDocument()`所做不到的）。

导入地图文档时，重要的是要准确识别正在导入的内容。`.mxd`文件中的每个数据框都会成为`.aprx`文件中的一个地图。此地图包含所有图层及其符号系统。`.mxd`文件中唯一的布局会成为`.aprx`文件中的一个布局。此布局包含所有布局元素，包括比例尺、图例等。你不会导入任何数据文件。图层继续引用相同的数据源，并且不会复制任何数据文件。

`ArcGISProject`类包含几种处理损坏数据源的方法：`listBrokenDataSources()`、`updateConnectionProperties()`和`updateFolderConnections()`。`ArcGISProject`类的其他几种方法用于列出项目的内容。这些方法包括：

- `listColorRamps()`—返回`ColorRamp`对象的列表
- `listLayouts()`—返回`Layout`对象的列表
- `listMaps()`—返回`Map`对象的列表
- `listReports()`—返回`Report`对象的列表


 
这些方法返回一个对象列表，因此在 ArcPy 中类似于列表函数。然而，它们不是 `arcpy.mp` 的函数，而是 `ArcGISProject` 对象的方法。这些方法返回一个对象列表，每种对象类型对应 `arcpy.mp` 模块中的一个类。以下各节将介绍如何使用这些方法及其返回的对象。

`copyItem()` 和 `deleteItem()` 方法也支持管理项目的内容。`copyItem()` 方法用于复制现有的布局、地图或报表。该方法对于布局和报表特别有用，因为目前不存在创建这些项目类型的功能。布局、地图或报表的副本会在项目中以新名称创建。`deleteItem()` 方法用于永久删除项目项，如布局、地图或报表。

在项目中创建地图是通过 `createMap()` 方法完成的。这类似于使用 ArcGIS Pro 界面插入新地图。该方法的语法为

```
createMap({name}, {map_type})
```

您可以为新地图提供一个可选名称，但如果未提供名称，则使用地图的默认名称——例如，`Map`、`Map1` 等。`map_type` 参数用于指定地图类型。选项包括 `GLOBE`、`MAP`（默认）和 `SCENE`。底图会自动添加。该方法返回一个新的 `Map` 对象。

`closeViews()` 方法可以关闭项目中给定类型的所有视图。可以关闭的视图类型包括布局、地图和报表。此方法对当前在 ArcGIS Pro 中打开的项目有效，如果在应用程序外部运行则无效。

`arcpy.mp` 模块的一个局限性是无法用于从零开始创建新项目，您只能处理现有项目。同样，您无法创建新的布局、布局元素或报表。例外的是，`GraphicElement` 和 `TextElement` 对象都有一个 `clone()` 方法，用于在布局上创建这些元素的副本。

如果需要在脚本中从零开始创建新项目，一种变通方法是在 ArcGIS Pro 中制作一个基本模板项目。该项目仅包含最少的元素——即至少包含一个地图和一个布局，然后您可以使用 `arcpy.mp` 操作其内容。

## 11.5 使用地图

ArcGIS Pro 中的地图代表符号化地理数据图层和表格数据的集合。一个项目包含一个或多个地图，每个地图通常包含一个或多个图层，并且可以包含一个或多个表格。地图、图层和表格非常适合用于列表，这有助于实现任务自动化。

要在 ArcGIS Pro 中可视化地图的内容，请打开地图视图或将地图框添加到布局中。同一地图可以在多个地图视图或地图框中显示。更改地图的图层也会更改引用该地图的所有地图视图和地图框。

使用 `ArcGISProject` 类的 `listMaps()` 方法访问地图。该方法返回项目中的 `Map` 对象列表。其语法为

```
ArcGISProject.listMaps({wild_card})
```

获得项目中的地图列表后，您可以检查它们或修改其属性。运行以下代码可打印项目中的所有地图列表：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
maps = aprx.listMaps()
for m in maps:
    print(m.name)
del aprx
```

关于变量命名需要说明一下。前面的示例代码使用变量名 `maps` 表示地图列表，但这个列表可以命名为其他任何名称，例如 `mymaps` 或 `maplist`。在示例脚本中遍历地图列表时，使用变量名 `m`。直观上，`map` 会是一个好的变量名。然而，`map()` 是 Python 的内置函数之一。它将函数应用于可迭代对象的所有元素，并返回一个 map 对象。这个函数及其返回的对象与 ArcGIS Pro 中的地图完全不同。在代码中使用变量 `map` 会与使用 `map()` 函数产生冲突，而且一般来说，使用内置函数和关键字作为变量名是不良的编码实践。因此，无论变量名 `map` 看起来多么直观，都不应在脚本中使用。本章示例大多使用变量名 `m`，但好的替代方案包括 `mymap`、`map1`、`newmap` 等。另一种替代方案是使用 `mp`，但这个名称可能会导致混淆，因为它本身就是映射模块的名称，因此应避免使用。

在 ArcGIS Pro 中，可以有多个使用相同名称的地图。在 Python 中引用地图时，相同的名称会造成混淆，因此为每个地图指定唯一名称非常重要，这样可以通过 `name` 属性引用它们。

如果只想处理其中一个地图，可以使用其索引号，如下所示：

```
m = aprx.listMaps()[2]
```

地图列表的顺序与 ArcGIS Pro 中使用的顺序相同，即按字母顺序排列。您还可以使用 `ArcGISProject.listMaps()` 方法的可选 `wild_card` 属性，根据地图名称过滤返回的列表。但请记住，`ArcGISProject.listMaps()` 始终返回 `Map` 对象列表，即使列表中只有一个地图。因此，即使将列表过滤为只获取一个地图，您仍然必须使用索引从列表中获取该地图。例如，以下代码获取名为 `Parks` 的单个 `Map` 对象：

```
m_parks = aprx.listMaps("Parks")[0]
```

索引零 `[0]` 从列表中获取第一个（也是唯一一个）地图。

通配符不区分大小写，您可以使用星号和字符的组合来限制结果。例如，`parks` 与 `Parks` 相同，而 `Park*` 会将结果限制为以 `Park` 字符开头的地图，包括 `Park`、`Parks`、`Park Management` 等。

访问地图的另一种方式是使用 `MapFrame` 对象。地图框是布局中用于显示地图内容的元素。您可以列出布局中的所有地图框，然后通过 `MapFrame` 对象的属性访问与地图框关联的地图。因此，获取 `Map` 对象的两种方法是 `ArcGISProject.listMaps()` 方法和 `MapFrame.map` 属性。前者返回地图列表，而后者返回单个地图。第 11.11 节和第 11.12 节提供了有关使用布局和地图框的更多信息。您可以使用 `arcpy.mp` 处理项目中的地图和地图框，但无法访问地图视图。`arcpy.mp` 模块包含一个 `MapView` 类，但它打印或访问的是不包含页面布局元素且独立于保存到项目的任何地图视图的 web 地图。

`Map` 对象具有多个属性。您已经看到过 `name` 属性，它是可读写的。其他重要属性包括 `mapType`、`mapUnits` 和 `referenceScale`。`mapType` 属性是只读的，对于 2D 地图返回字符串值 `MAP`，对于 3D 地图返回 `SCENE`。地图类型很重要，因为类型会影响如何使用地图的相机。相机控制 2D 地图的比例和范围等显示属性，以及 3D 地图的观察位置。`mapUnits` 属性是只读的，返回为地图设置的地图单位的字符串。`referenceScale` 属性是可读写的，用于访问地图的参考比例。以下代码读取这些属性：


 
 ```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
m = aprx.listMaps("Parks")[0]
print(m.mapType)
print(m.mapUnits)
print(m.referenceScale)
del aprx
```

典型的结果如下：

```
MAP
Foot_US
100000.0
```

`Map`对象还有若干用于管理其内容的方法。这些方法大多可分为两大类：（1）添加、移除或重新排列图层和表格的方法，以及（2）列出现有图层和表格的方法。用于操作地图中图层的最相关方法如下：

* `addBasemap()`—在地图中添加或替换底图图层
* `addDataFromPath()`—通过提供本地路径或 URL 向地图添加图层
* `addLayer()`—使用基本放置选项向地图添加图层
* `addTable()`—向地图添加表格
* `insertLayer()`—通过指定特定位置向地图添加图层
* `moveLayer()`—将图层或图层组移动到图层堆栈中的特定位置
* `removeLayer()`—从地图中移除图层
* `removeTable()`—从地图中移除表格

下一节关于处理图层的部分将更详细地介绍这些方法中最重要的部分。用于列出地图内容的两个方法是`Map.listLayers()`（返回`Layer`对象列表）和`Map.listTables()`（返回`Table`对象列表）。

各种方法通常协同工作。例如，你可以使用`Map.listLayers()`获取地图中的特定图层，然后使用`Map.addLayer()`或`Map.insertLayer()`将该`Layer`对象添加到同一项目中的不同地图。

你可能还注意到了`arcpy.mp`模块的工作模式。你创建一个对象（例如，`ArcGISProject`），然后使用该对象的列表方法（例如，`ArcGISProject.listMaps()`）获取特定元素（例如，`Map`对象）。该方法返回一个对象列表，你再使用另一个列表方法（例如，`Map.listLayers()`）获取下一级元素（例如，`Layer`对象）。这种组织方式为你的代码提供了面向对象的流程。这一流程与 ArcPy 的其他方面略有不同，后者采用独立的列表函数（例如，`ListFeatureClasses()`）而非方法。

## 11.6 处理图层

ArcGIS Pro 中的地图通常包含一个或多个图层。图层是对数据源的引用，例如 shapefile、地理数据库要素类或栅格，它定义了数据在地图上的符号化方式。`arcpy.mp`中有两个类用于处理图层：`Layer`和`LayerFile`。这两种类型的对象都用于管理图层，它们的许多属性和方法相似。每种都反映了引用图层的略有不同的方法，本节将对此进行说明。

可以使用`Map.listLayers()`方法访问地图中的图层。其语法为

```
Map.listLayers({wild_card})
```

无需参数。可以使用可选的`wild_card`参数来限制结果。该方法返回`Layer`对象列表，这些对象具有属性和方法。例如，以下代码遍历项目中的地图，然后打印每个地图中所有图层的名称：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
maps = aprx.listMaps()
for m in maps:
    print("Map: " + m.name)
    lyrs = m.listLayers()
    for lyr in lyrs:
        print(lyr.name)
del aprx
```

你可以使用索引号或`wild_card`参数，或两者兼用，来引用特定图层。例如，以下代码返回名为`Parks`的地图中名为`city_parks`的图层，并打印该图层的数据源：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
m = aprx.listMaps("Parks")[0]
parklyr = m.listLayers("city_parks")[0]
print(parklyr.dataSource)
```

由于列表方法返回 Python 列表，因此需要索引零`[0]`来返回地图对象和列表对象，而不是列表。地图中图层的索引号是根据内容列表中图层的从上到下顺序生成的。

生成的数据源为

```
C:\Mapping\Data.gdb\city_parks
```

`Layer`对象具有许多属性，你已经看到了`name`和`dataSource`。然而，ArcGIS Pro 中的多种图层类型代表不同类型的数据。`arcpy.mp`模块使用单个`Layer`对象来表示所有类型。ArcGIS Pro 中的不同图层类型包括 3D 图层、底图图层、要素图层、组图层、网络分析图层、网络数据集图层、栅格图层和 Web 图层。不使用单个图层类型属性来确定图层类型，而是使用`is*`属性来确定图层类型——例如，`is3DLayer`、`isBasemapLayer`、`isFeatureLayer`等。这些属性返回布尔值，取决于图层是否为该类型。缺乏单个属性来确定图层类型，使得确定地图中的图层类型变得繁琐，因为你必须使用一系列`if`语句来检查每种类型。例如，考虑一个包含多个图层的地图。

![名为 Parks 的地图的内容窗格，包含以下图层：historical_landmarks、city_parks 和 World Topographic Map。](img/ch11_fig001.jpg)

以下代码检查图层中的三种类型：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
m = aprx.listMaps("Parks")[0]
lyrs = m.listLayers()
for lyr in lyrs:
    if lyr.isBasemapLayer:
        print(lyr.name + " is a basemap layer")
    if lyr.isFeatureLayer:
        print(lyr.name + " is a feature layer")
    if lyr.isRasterLayer:
        print(lyr.name + " is a raster layer")
del aprx
```

结果打印如下：

```
historical_landmarks is a feature layer
city_parks is a feature layer
World Topographic Map is a basemap layer
```

该脚本仅考虑了一些最常见的图层类型。图层类型很重要，因为并非所有图层都支持所有属性。例如，`definitionQuery`属性（图层的定义查询）适用于要素图层，但不适用于栅格图层。因此，在使用某些属性之前检查图层类型是常见的做法。

几种专门的图层类型没有`is*`属性，包括注记、尺寸要素、地形数据集、拓扑数据集等。由于无法确定这些图层的类型，你可能需要在尝试获取或设置其值之前检查特定图层是否支持某个属性。

确定图层类型的另一种替代方法是使用`Layer`对象上的`supports()`方法，在尝试将属性应用于该图层之前测试图层是否支持特定属性。这种测试比先确定图层类型再确定属性是否适用于该类型更容易。`supports()`方法的语法为

```
Layer.supports(layer_property)
```

`supports()`方法返回布尔值，指示图层是否支持该属性。一次只能测试一个属性。并非所有属性都需要使用`supports()`进行测试。例如，布尔属性在该图层类型不支持该图层属性时返回`False`值，因此你可以直接检查属性而无需先使用`supports()`。

以下示例代码确定地图中的图层是否支持定义查询：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
m = aprx.listMaps("Parks")[0]
lyrs = m.listLayers()
for lyr in lyrs:
    dq = str(lyr.supports("DEFINITIONQUERY"))
    print(lyr.name + " supports definition query: " + dq)
del aprx
```

结果打印如下：

```
historical_landmarks supports definition query: True
city_parks supports definition query: True
World Topographic Map supports definition query: False
```

`supports()`方法的使用大大减少了错误捕获的需要，因为你可以预先确定特定属性是否适用于特定图层。


 
`Layer`对象还有其他一些值得关注的属性，尤其是与显示和符号系统相关的属性：

* `brightness`——介于−100 到 100 之间的整数值
* `contrast`——介于−100 到 100 的整数值
* `showLabels`——一个布尔值，用于控制是否绘制标注
* `symbology`——提供对图层符号系统的访问，返回一个`Symbology`对象
* `transparency`——介于 0 到 100 之间的整数值
* `visible`——一个布尔值，用于控制是否绘制图层

所有这些属性都是可读可写的。整数类型的属性通常是使用`supports()`方法来检查的典型属性。以下示例代码测试图层是否支持透明度，如果支持，则将透明度属性设置为 50%：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
m = aprx.listMaps("Parks")[0]
lyr = m.listLayers("city_parks")[0]
if lyr.supports("TRANSPARENCY"):
    lyr.transparency = 50
aprx.save()
del aprx
```

`Layer`对象除了`supports()`方法外，还有其他几种方法。这些方法包括`saveACopy()`方法，用于将图层保存到磁盘上的图层文件（`.lyrx`）。保存图层的副本使其可以在不同的项目中使用。

正如本节开头提到的，另一个可以处理图层的类是`LayerFile`。`arcpy.mp.LayerFile()`函数引用磁盘上的图层文件（`.lyr`或`.lyrx`）。这种方法类似于引用项目文件（`.aprx`）的方式。`LayerFile()`函数的语法是

```
arcpy.mp.LayerFile(lyr_file_path)
```

`LayerFile()`函数的参数是现有`.lyr`或`.lyrx`文件的完整路径和文件名。例如：

```
lyrx = arcpy.mp.LayerFile("C:/Mapping/examplelyr.lyrx")
```

`LayerFile()`函数返回一个`LayerFile`对象，这意味着`LayerFile`既是`arcpy.mp`的函数，也是其类。`LayerFile`类包含属性和方法，用于提供对图层文件中各个图层的访问。

ArcGIS Pro 可以读取`.lyr`和`.lyrx`文件。`.lyr`格式是来自 ArcGIS Desktop 10.*x*的遗留格式。`.lyr`和`.lyrx`文件之间存在显著差异，它们不能互换使用。因此，在 ArcGIS Pro 中，您只能保存`.lyrx`文件。所以，如果您正在修改`.lyr`文件，必须使用`LayerFile.saveACopy()`方法保存更改。另一方面，在 ArcGIS Pro 中使用遗留的`.lyr`文件来添加图层或为现有图层分配符号系统相对容易，并且图层及其符号系统可以作为项目的一部分保存，而无需将其保存为`.lyrx`文件。

图层名称可能会令人困惑。图层的名称是在 ArcGIS Pro 的"内容"窗格中显示的名称。该名称可能与图层的源数据集名称相同，也可能不同。默认情况下，当数据集添加到地图时，图层的名称与源数据集的名称相同，但图层名称可以更改。无论如何，图层名称没有文件扩展名。例如，要素类的名称可能是`hospitals.shp`，但作为 ArcGIS Pro 中的图层，默认名称是`hospitals`。

还要记住，字符串是区分大小写的，所以`Hospitals`与`hospitals`不同。要使您的语句不区分大小写，可以使用基本的字符串运算符。例如：

```
if lyr.name.lower() == "hospitals":
```

还有其他几个图层属性涉及名称。`dataSource`属性返回图层源的完整路径，包括完整的工作空间路径和数据集名称。例如，对于在"内容"窗格中显示为`Hospitals`的图层，`name`属性将是`Hospitals`，而`dataSource`属性可能是类似`C:\Data\hospitals.shp`的值。`dataSource`属性是只读的，而`name`属性是可读可写的。最后，`longName`属性对于描述组图层很有用，因为它包含组图层文件夹结构。

## 11.7 添加、移除、插入和移动图层

使用`arcpy.mp`模块的典型任务之一是操作一个或多个地图中的图层。这种操作包括添加、移除、插入和移动图层。`Map`对象具有用于这些任务的方法。每种方法一次处理一个图层。要处理多个图层，您需要某种形式的迭代来重复这些步骤。

可以在 ArcGIS Pro 中从 ArcGIS Online 向地图添加底图。要添加底图，请单击"地图"选项卡，单击"底图"，然后选择一种底图类型。`Map.addBasemap()`方法在 ArcPy 中复制此功能。该函数的语法是

```
Map.addBasemap(basemap_name)
```

唯一必需的参数是底图在 ArcGIS Pro 底图画廊中显示的名称。如果地图中没有底图，将添加新的底图。如果已有底图，将用新的底图替换它。一次只能使用一个底图。考虑以下地图内容，其中包含一个地形底图，如图所示。

![名为 Parks 的地图的"内容"窗格，包含一个底图图层"World Topographic Map"。](img/ch11_fig001.jpg)

以下代码将现有底图替换为另一个底图：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
m = aprx.listMaps("Parks")[0]
m.addBasemap("Imagery")
aprx.save()
del aprx
```

结果是地形底图被影像底图替换。

![名为 Parks 的地图的"内容"窗格，包含"World Imagery"底图。](img/ch11_fig003.jpg)

请注意，`basemap_name`参数基于底图画廊中的显示名称（即`Imagery`），而不是添加到地图后的图层名称（即`World Imagery`）。

![ArcGIS Pro 中的底图画廊，包括 Imagery、Topographic 等。](img/ch11_fig004.jpg)

您可以使用`Map.removeLayer()`方法移除底图。

在 ArcGIS Pro 中，您可以通过从"目录"窗格拖动数据集到地图，或单击"地图"选项卡上的"添加数据"来向地图添加数据。此功能在 ArcPy 中使用`Map.addDataFromPath()`方法复制。该方法的语法是

```
Map.addDataFromPath(data_path)
```

`data_path`参数是一个表示本地路径或 URL 的字符串。以下代码将要素类添加到现有地图：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
m = aprx.listMaps("Parks")[0]
m.addDataFromPath("C:/Mapping/Data.gdb/sidewalks")
aprx.save()
del aprx
```

该要素类作为图层添加，遵循图层权重和几何类型的标准规则，与从 ArcGIS Pro 应用程序中添加图层的方式相同。在此示例中，面要素图层被添加到现有点要素图层下方和现有折线要素图层上方。

![名为 Parks 的地图的"内容"窗格，添加了 sidewalks 折线要素图层，位于 historical_landmarks 和 city_parks 之间。](img/ch11_fig005.jpg)

可以使用`Map.removeLayer()`方法移除图层。该方法的语法是

```
Map.removeLayer(remove_layer)
```

`remove_layer`参数是一个`Layer`对象。这意味着您不能直接通过名称或索引调用图层，而必须先创建一个`Layer`对象。如前面的示例所示，您可以使用`Map.listLayers()`方法结合图层名称和索引来创建`Layer`对象。移除特定图层的代码如下：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
m = aprx.listMaps("Parks")[0]
lyr = m.listLayers("historical_landmarks")[0]
m.removeLayer(lyr)
aprx.save()
del aprx
```

此代码移除了特定图层，如图所示。

![名为 Parks 的地图的"内容"窗格，移除了 historical_landmarks 图层。](img/ch11_fig006.jpg)


 
如果你事先知道要移除图层的索引号，仅使用索引号就足够了。当你使用图层名称创建`Layer`对象时，仍然必须使用索引零`[0]`，因为`Map.listLayers()`方法返回的是`Layer`对象的列表。

除了通过引用磁盘上的数据向地图添加新图层外，你还可以通过引用`Layer`或`LayerFile`对象来添加图层。你可以使用`Map.addLayer()`和`Map.insertLayer()`方法来添加图层。这些方法的工作方式类似，但后者提供了更精细的图层放置控制。这两种方法中第一种的语法如下：

```
Map.addLayer(add_layer_or_layerfile, {add_position})
```

第一个参数是对现有`Layer`或`LayerFile`对象的引用，而第二个可选参数决定图层的放置位置。放置选项包括基于图层权重规则和几何的`AUTO_ARRANGE`（默认）、`BOTTOM`（图层堆栈的底部）和`TOP`（图层堆栈的顶部）。以下代码示例通过引用磁盘上的`.lyrx`文件创建`LayerFile`对象，然后将此图层添加到地图中，如下所示：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
m = aprx.listMaps("Parks")[0]
lyr = arcpy.mp.LayerFile("C:/Mapping/hospitals.lyrx")
m.addLayer(lyr)
aprx.save()
del aprx
```

基于默认的`AUTO_ARRANGE`放置选项，图层被添加到顶部位置。

![名为 Parks 的地图的“内容”窗格，其中 hospitals 要素图层已添加至顶部。](img/ch11_fig007.jpg)

此语法看起来与`addDataFromPath()`方法类似，但`.lyrx`文件不仅包含对源数据的引用，还包含图层文件作者创建的自定义符号系统。`.lyrx`文件可以使用"保存为图层文件"地理处理工具创建。创建图层文件通常用于在项目之间和用户之间共享符号系统。

`Map.addLayer()`方法也可以使用`Layer`对象代替`LayerFile`对象。这种方法的典型应用是在一个地图中引用图层，然后将其添加到同一项目中的另一个地图。以下代码引用 Parks 地图中名为`city_parks`的图层，然后将此图层添加到 Facilities 地图：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
m1 = aprx.listMaps("Parks")[0]
lyr = m1.listLayers("city_parks")[0]
m2 = aprx.listMaps("Facilities")[0]
m2.addLayer(lyr, "BOTTOM")
aprx.save()
del aprx
```

这种方法可以扩展到包含多个项目。例如，你可以在一个项目中引用图层并将其添加到不同的项目中，而无需在磁盘上创建图层文件。

`Map.insertLayer()`方法与`Map.addLayer()`方法非常相似。其语法如下：

```
Map.insertLayer(reference_layer, insert_layer_or_layerfile, 
                {insert_position})
```

第一个参数是`Layer`对象，代表地图中用于放置参考目的的现有图层。第二个参数是`Layer`或`LayerFile`对象，代表要添加的图层，也称为"源图层"。第三个参数是字符串，用于确定图层将被添加在图层堆栈中参考图层的`BEFORE`还是`AFTER`。以下示例代码将源图层插入到图层堆栈中的特定位置：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
m1 = aprx.listMaps("Parks")[0]
lyr = m1.listLayers("city_parks")[0]
m2 = aprx.listMaps("Facilities")[0]
reflyr = m2.listLayers("parcels")[0]
m2.insertLayer(reflyr, lyr, "BEFORE")
aprx.save()
del aprx
```

最后，`Map.moveLayer()`方法依赖于相同的参考图层概念来控制堆栈中的放置位置。其语法为

```
Map.moveLayer(reference_layer, move_layer, {insert_position})
```

此方法获取现有图层并将其移动到图层堆栈中的新位置，位于参考图层的`BEFORE`或`AFTER`。此方法仅可用于在同一地图内移动图层。

## 11.8 处理图层符号系统

处理图层的一个重要方面是其符号系统。当你使用`Layer`对象时，其符号系统会被保留。例如，当在一个地图中引用图层并使用`Map.insertLayer()`方法将其添加到另一个地图时，符号系统是相同的。此外，你可以通过`Layer`对象的属性修改符号系统的某些方面，包括亮度、对比度和透明度。这些属性是可读写的。然而，符号系统的许多其他方面需要更精细的控制。处理符号系统是通过`Symbology`类完成的，该类可以通过`Layer`对象的`symbology`属性访问。在典型的工作流程中，你引用图层的`symbology`属性，对`Symbology`对象进行更改，然后将这些更改应用到图层。

`Symbology`类有两个定义图层如何符号化的属性：`colorizer`（用于栅格图层）和`renderer`（用于要素图层）。这些属性返回用于符号化图层的着色 pluralizer 或渲染器。你还可以使用`updateColorizer()`（用于栅格图层）和`updateRenderer()`（用于要素图层）方法更改 pluralizer 或渲染器的类型。

由于`Symbology`类同时用于栅格图层和要素图层，在进行更改之前必须检查图层类型。`colorizer`和`renderer`属性分别返回`Colorizer`和`Renderer`对象。栅格图层和要素图层有多个类，每个类根据符号系统的性质具有不同的属性。所有类都有一个共同的`type`属性，可用于确定 pluralizer 和渲染器的类型。

考虑以下示例地图，包含多个图层，如图所示。

![Plan 地图的图层。](img/ch11_fig008.jpg)

<details id="32"><summary>描述</summary>

名为 Parks 的地图的"内容"窗格，包含多个要素图层（facilities、trails 和 parks）和两个栅格图层（landuse 和 elevation）。</details>

这些图层使用默认设置添加到新的空地图中。`Symbology`类可用于确定 pluralizer 或渲染器的类型。一个复杂的因素是，并非所有栅格图层或要素图层都具有有效的 pluralizer 或渲染器。因此，除了检查图层类型（栅格或要素）外，还必须确保图层支持 pluralizer 或渲染器。你可以使用 Python 内置的`hasattr()`函数（"has attribute"的缩写）执行此检查。此函数检查对象是否具有命名属性，并返回布尔值。

以下示例代码遍历地图中的图层。对于每个图层，它使用`Layer`对象的`symbology`属性创建`Symbology`对象。然后执行两项检查：（1）图层类型，以及（2）图层是否支持 pluralizer 或渲染器。

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Symbology.aprx")
m = aprx.listMaps("Plan")[0]
lyrs = m.listLayers()
for lyr in lyrs:
    sym = lyr.symbology
    if lyr.isFeatureLayer:
        if hasattr(sym, "renderer"):
            print(lyr.name + ": " + sym.renderer.type)
    if lyr.isRasterLayer:
        if hasattr(sym, "colorizer"):
            print(lyr.name + ": " + sym.colorizer.type)
```

地图中五个图层的结果打印如下：

```
facilities: SimpleRenderer
trails: SimpleRenderer
parks: SimpleRenderer
landuse: RasterUniqueValueColorizer
elevation: RasterStretchColorizer
```


 
对于三个要素图层，默认符号系统是 `SimpleRenderer`。对于土地利用栅格，默认符号系统是 `RasterUniqueValueColorizer`。对于高程栅格，默认符号系统是 `RasterStretchCalculator`。

栅格图层有三种色彩映射器：

* `RasterClassifyColorizer`——类似于 ArcGIS Pro 中栅 as 的"分类"符号系统
* `RasterUniqueValueColorizer`——类似于 ArcGIS Pro 中栅格的"唯一值"符号系统
* `RasterStretchColorizer`——类似于 ArcGIS Pro 中栅格的"拉伸"符号系统

与 ArcGIS Pro 中栅格的符号系统选项相比，缺少了几种，包括"离散"、"山体阴影"和"矢量场"。

![ArcGIS Pro 中栅格图层的符号系统选项：拉伸、离散、山体阴影和矢量场。](img/ch11_fig009.jpg)

要素图层有五种渲染器：

* `GraduatedColorsRenderer`——类似于 ArcGIS Pro 中要素的"分级色彩"符号系统
* `GraduatedSymbolsRenderer`——类似于 ArcGIS Pro 中要素的"分级符号"符号系统
* `SimpleRenderer`——类似于 ArcGIS Pro 中要素的"单一符号"符号系统
* `UnclassedColorsRenderer`——类似于 ArcGIS Pro 中要素的"未分类色彩"符号系统
* `UniqueValueRenderer`——类似于 ArcGIS Pro 中要素的"唯一值"符号系统

与 ArcGIS Pro 中要素的符号系统选项相比，缺少了几种。它们包括"双变量色彩"、"图表"、"字典"、"点密度"和"比例符号"。

![ArcGIS Pro 中要素图层的符号系统选项包括单一符号、唯一值、分级色彩和双变量色彩。](img/ch11_fig010.jpg)

<details id="33"><summary>描述</summary>

其他选项包括未分类色彩、分级符号、比例符号、点密度、图表和字典。</details>

栅格图层和要素图层的不同符号系统类型说明了为什么脚本必须检查图层类型以及支持哪些符号系统。

尽管 `Symbology` 对象的属性是只读的，但其方法可用于更改色彩映射器或渲染器的类型。此外，`Symbology` 对象的属性可以访问色彩映射器或渲染器对象，而后者又可以访问可以更改的属性。以下是几个示例，说明如何为不同类型的图层和符号系统进行这些更改。

首先，更改 polyline 要素图层的符号系统。类型（`SimpleRenderer`）保持不变，但修改颜色。`SimpleRenderer` 类有一个 `symbol` 属性，它返回一个 `Symbol` 对象。可以使用 `Symbol` 对象的 `color` 属性修改 polyline 的颜色。符号的颜色使用特定颜色模型的 Python 字典来设置。以下代码使用 RGB（红、绿、蓝）值更新 polyline 的颜色：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Symbology.aprx")
m = aprx.listMaps("Plan")[0]
lyr = m.listLayers("trails")[0]
sym = lyr.symbology
red = {"RGB": [255, 0, 0, 100]}
if lyr.isFeatureLayer and hasattr(sym, "renderer"):
    sym.renderer.symbol.color = red
    lyr.symbology = sym
aprx.save()
del aprx
```

结果是 polyline 的颜色被更改。

![trails 的符号系统更改为红色线条。](img/ch11_fig011.jpg)

代码需要一些解释。前四行代码创建感兴趣的 `Layer` 对象。下一行 `sym = lyr.symbology` 创建一个 `Symbology` 对象。红色使用 RGB 值以字典形式创建。尽管 RGB 只使用三个值（红、绿、蓝），但 ArcGIS Pro 中的颜色模型使用一个称为 alpha 或透明度的附加值。该值与透明度相反。换句话说，alpha 值为 100 意味着 0% 透明度。执行两项检查以确保图层是要素图层并支持渲染器。还可以执行一项额外检查以确保渲染器类型为 `SimpleRenderer`，但此处省略了该检查。代码行 `sym.renderer.symbol.color = red` 将 RGB 值分配给 `Symbol` 对象的 `color` 属性，该对象使用 `SimpleRenderer` 对象的 `symbol` 属性获得，而 `SimpleRenderer` 对象又是 `Symbology` 对象的属性。到目前为止，代码尚未更改图层，仅更改了 `Symbology` 对象。因此，必须使用 `lyr.symbology = sym` 将新符号系统应用于图层。然后，最后保存项目以使更改生效。

这段代码可能看起来相对复杂，仅仅为了更改 polyline 要素图层的颜色，但请记住，这种方法可用于更改多个项目中多个地图中许多图层的颜色。

使用 `Symbol` 类可以对基本符号属性进行精细控制，包括颜色、轮廓颜色和大小。还可以通过引用其名称来使用符号库中的预定义样式。

![符号系统窗格显示线要素的预定义样式库。](img/ch11_fig012.jpg)

一旦确定样式的名称，就可以使用 `Symbol` 类的 `applySymbolFromGallery()` 方法更新符号系统。代码如下：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Symbology.aprx")
m = aprx.listMaps("Plan")[0]
lyr = m.listLayers("trails")[0]
sym = lyr.symbology
if lyr.isFeatureLayer and hasattr(sym, "renderer"):
    sym.renderer.symbol.applySymbolFromGallery("Dashed 4:4")
    lyr.symbology = sym
aprx.save()
del aprx
```

某些符号具有相同的名称，特别是对于点符号，相同名称用于不同大小的相同符号。`Symbol.applySymbolFromGallery()` 方法有一个可选的第二个参数，可以使用索引编号返回所需的符号。例如，默认库中包含三个名为 Hospital 的符号。

![符号系统窗格显示名为 Hospital 的点要素预定义样式库，包含三个符号。](img/ch11_fig013.jpg)

索引编号对应于库中符号的顺序，从零开始。以下代码应用三个符号中的第二个，前提是使用点要素图层：

```
sym.renderer.symbol.applySymbolFromGallery("Hospital", 1)
```

由于不同项目可能具有不同的符号集合，可以使用 `Symbol.listSymbolsFromGallery()` 方法创建符号列表，然后使用大小或颜色等属性来识别感兴趣的符号。

到目前为止的示例都假设使用 `SimpleRenderer`，并且这种类型保持不变。要素图层的其他渲染器类型有 `GraduatedColorsRenderer`、`GraduatedSymbolsRenderer` 和 `UniqueValueRenderer`。每种渲染器类型具有不同的属性，需要稍微不同的方法来修改符号系统。下一节将回顾 `GraduatedColorsRenderer` 的使用。

## 11.9 应用分级色彩符号系统


 
ArcGIS Pro 中的分级色彩符号系统是一种定量专题制图技术，它使用一系列颜色来展示要素属性值的差异。这种地图类型也被称为**面量图（choropleth map）**，广泛用于绘制人口、就业、种族、教育等定量变量。通常，分级色彩制图中使用的变量会经过归一化处理，这意味着它们会根据基础人口或面积进行调整。例如，不是直接绘制失业人数的计数，而是将总人口作为归一化变量，从而得到失业人口的比例或百分比。此外，分级色彩制图通过使用分类断点将具有相似值的要素归入同一类别。在 ArcGIS Pro 中创建分级色彩地图需要做出以下决策：用作感兴趣变量的字段、用于归一化的字段（如有）、分类方法、类别数量以及色带。这些决策在 `arcpy.mp` 中通过 `GraduatedColorsRenderer` 类来实现。

尽管现有的要素图层可能已经应用了这种类型的渲染器，但更常见的情况是图层使用默认渲染器（即 `SimpleRenderer`），需要将其更改为目标渲染器。可以使用 `Symbol.updateRenderer()` 方法来更改渲染器。

以下脚本打开一个项目，并引用现有地图中的单个图层。这个面要素图层是分级色彩地图中最常用的要素图层类型。使用 `sym = lyr.symbology` 创建一个 `Symbology` 对象。执行两项检查以确保该图层是要素图层且支持渲染器。代码如下：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("Housing.aprx")
mymap = aprx.listMaps("State")[0]
lyr = mymap.listLayers("Counties")[0]
sym = lyr.symbology
if lyr.isFeatureLayer and hasattr(sym, "renderer"):
    sym.updateRenderer("GraduatedColorsRenderer")
```

到目前为止，这段代码与前面的示例几乎相同。然而，最后一行代码有所不同，因为这里不是使用现有渲染器，而是使用 `Symbol.updateRenderer()` 方法来更改图层的渲染器。结果是现有渲染器（无论其类型如何）被 `GraduatedColorsRenderer` 替换。`GraduatedColorsRenderer` 类包含多个读写属性，类似于在 ArcGIS Pro 中创建分级色彩地图时的设置。

以下示例使用空置房屋的原始计数（在名为 `VACANT` 的字段中），并通过所有住房单元的原始计数（在名为 `HSE_UNITS` 的字段中）进行归一化，得到一个分数。使用五个类别应用等间距分类：

```
sym.renderer.classificationField = "VACANT"
sym.renderer.normalizationField = "HSE_UNITS"
sym.renderer.classificationMethod = "EqualInterval"
sym.renderer.breakCount = 5
```

创建分级色彩符号系统的下一步是应用色带。可以使用 `GradautedColorsRenderer` 类的 `colorRamp` 属性来应用色带。该属性提供对 `ColorRamp` 类的访问，从而可以使用项目中可用的任何色带。色带不是直接按名称引用的，而是使用 `ArcGISProject.listColorRamps()` 方法获取的。该方法确保色带存在且被正确引用。该方法的参数是基于色带名称的通配符。由于该方法返回列表，因此需要使用索引来获取色带本身而非列表，如下所示：

```
sym.renderer.colorRamp = aprx.listColorRamps("Yellow-Orange-Red (5 Classes)")[0]
```

最后，使用 `lyr.symbology = sym` 将新符号系统应用到图层，并保存项目以使更改生效：

```
lyr.symbology = sym
aprx.saveACopy("Housing_Choropleth.aprx")
del aprx
```

要查看项目中所有色带的列表，请使用以下代码：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("Housing.aprx")
ramps = aprx.listColorRamps()
for ramp in ramps:
    print(ramp.name)
```

一个典型的项目有数百个色带。具体数量取决于是否创建了自定义色带。另请注意，ArcGIS Pro 将色带称为**配色方案（color schemes）**。存在多种类型的色带，并非所有色带都适用于分级色彩制图。此外，某些色带可用于任意数量的类别（例如 `Yellow-Green-Blue (Continuous)`），而某些色带则是为特定数量的类别创建的（例如 `Yellow-Orange-Brown (5 Classes)`）。建议在脚本中使用之前，先在 ArcGIS Pro 应用程序中熟悉特定的色带 API。

## 11.10 将符号系统应用于栅格图层

栅格图层支持三种着色器，用于通过 `arcpy.mp` 处理其符号系统：`RasterClassifyColorizer`，类似于 ArcGIS Pro 中栅格的分类符号系统；`RasterStretchColorizer`，类似于 ArcGIS Pro 中栅格的拉伸符号系统；以及 `RasterUniqueValueColorizer`，类似于 ArcGIS Pro 中栅格的唯一值符号系统。

`RasterUniqueValueColorizer` 通常用于土地利用等分类数据。考虑前面使用默认符号系统的栅格图层示例。

![显示名为 landuse 的栅格图层的"内容"窗格，使用 LANDUSE 值的唯一值符号系统。](img/ch11_fig015.jpg)

<details id="34"><summary>描述</summary>

这些值包括灌木/过渡地、水域、荒地、建成区、农业用地、森林和湿地。</details>

此处使用的着色器类型是正确的，描述性标签也有意义，但颜色不恰当。`RasterUniqueValueColorizer` 类可以更新这些颜色。

以下脚本打开一个项目，并引用现有地图中的单个栅格图层。使用 `sym = lyr.symbology` 创建一个 `Symbology` 对象。执行检查以确保图层正在使用 `RasterUniqueValueColorizer`。

```
import arcpy
aprx = arcpy.mp.ArcGISProject("Rasters.aprx")
studymap = aprx.listMaps("Study")[0]
lyr = studymap.listLayers("landuse")[0]
sym = lyr.symbology
if sym.colorizer.type == "RasterUniqueValueColorizer":
```

`RasterUniqueValueColorizer` 类的属性可以修改栅格图层的符号系统。例如，`colorRamp` 属性可以应用不同的色带，但这无法对特定颜色进行精细控制。相反，每个土地利用类别被赋予特定的颜色。

在处理颜色之前，必须指定 `field` 属性。该字段由着色器用于确定唯一值集。感兴趣的字段名为 `LANDUSE`，设置如下：

```
sym.colorizer.field = "LANDUSE"
```

下一步比较棘手，因为栅格唯一值符号系统的特性使然。着色器的 `groups` 属性返回 `ItemGroup` 对象的列表。`ItemGroup` 代表项目的类别，默认情况下只有一个 `ItemGroup`。`ItemGroup` 类的 `items` 属性返回 `RasterItems` 的列表。每个 `RasterItems` 对象代表感兴趣的唯一值。`color` 和 `label` 属性可以修改每个唯一值的符号系统。在以下代码中，为标签为 `Water` 的项目赋予新颜色：

```
for group in sym.colorizer.groups:
    for item in group.items:
        if item.label == "Water":
            item.color = {'RGB': [0, 0, 255, 100]}
```

下一步是为每个项目分配自定义颜色，如下所示：


 
 ```
if item.label == "Brush/transitional":
    item.color = {'RGB': [170, 255, 0, 100]}
if item.label == "Barren land":
    item.color = {'RGB': [170, 115, 0, 100]}
if item.label == "Built up":
    item.color = {'RGB': [175, 175, 175, 100]}
if item.label == "Agriculture":
    item.color = {'RGB': [225, 225, 0, 100]}
if item.label == "Forest":
    item.color = {'RGB': [115, 175, 0, 100]}
if item.label == "Wetlands":
    item.color = {'RGB': [0, 255, 185, 100]}
```

最后，使用`lyr.symbology = sym`将新的符号系统应用到图层，并保存项目以使更改生效。

```
lyr.symbology = sym
aprx.saveACopy("Rasters_Landuse.aprx")
```

结果如下图所示。

![栅格图层土地利用，每个土地利用类别使用更有意义的色彩。](img/ch11_fig016.jpg)

第二个用于修改栅格图层符号系统的着色器是`RasterStretchColorizer`。该着色器将值从最小值到最大值沿色带进行拉伸。该类包含色带和拉伸类型的属性。代码示例可以在 ArcGIS Pro 帮助页面中找到。

第三个用于修改栅格图层符号系统的着色器是`RasterClassifyColorizer`。该着色器类似于要素图层的分级色彩符号系统。该类包含分类字段、类别数量、分类方法和色带的属性。代码示例可以在 ArcGIS Pro 帮助页面中找到。

## 11.11 处理布局

地图脚本也可用于处理布局。ArcGIS Pro 中的单个项目可以包含多个布局。`ArcGISProject.listLayouts()`方法获取项目中的布局列表。该方法的一般语法为

```
ArcGISProject.listLayouts({wildcard})
```

该方法返回一个`Layout`对象列表，每个对象引用一个单页布局。该方法的唯一参数是基于布局名称的通配符，用于过滤结果。`Layout`对象提供对名称、页面大小和页面单位等属性的访问。特定的页面布局通过`name`属性引用。因此，项目中的每个布局具有唯一名称非常重要。`Layout`对象还提供对布局中所有元素的访问，以及多种导出方法。

以下示例代码获取项目中所有布局的列表，并打印它们的名称：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
lyts = aprx.listLayouts()
for lyt in lyts:
    print(lyt.name)
del aprx
```

您可以通过结合使用名称和/或索引来获取特定布局：

```
lyt = aprx.listLayouts("Parks")[0]
```

如前面的示例所示，需要索引零`[0]`来获取`Layout`对象而不是列表。

典型的布局包含多个元素，包括地图、图表、图例、文本、比例尺、指北针等。其中几个元素在`arcpy.mp`模块中都有自己的类，这使得可以操作每个元素的属性。可以更改的典型属性包括名称、大小和位置，而其他属性则因元素类型而异。布局元素不能使用脚本创建，除了克隆图形和文本元素，因此它们必须已经存在于项目中。您可以使用`Layout.listElements()`方法获取特定布局中的所有元素。该方法的语法为

```
Layout.listElements ({element_type}, {wildcard})
```

该方法包含两个可选参数。默认情况下，`Layout.listElements()`方法返回所有元素的列表，但可以使用元素类型参数和通配符来过滤此列表。

以下代码确定单个布局的所有元素，并打印它们的名称和类型：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
lyt = aprx.listLayouts("Parks")[0]
elemslyt = lyt.listElements()
for elem in elems:
    print(elem.name + " " + elem.type)
del aprx
```

打印输出可能如下所示：

```
Legend LEGEND_ELEMENT
Alternating Scale Bar MAPSURROUND_ELEMENT
North Arrow MAPSURROUND_ELEMENT
Title TEXT_ELEMENT
Study Area MAPFRAME_ELEMENT
```

脚本中可以使用的特定元素类型如下所列。每种元素类型对应`arcpy.mp`模块中的一个类，如下所示：

* `GRAPHIC_ELEMENT`—用于`GraphicElement`对象
* `LEGEND_ELEMENT`—用于`LegendElement`对象
* `MAPFRAME_ELEMENT`—用于`MapFrame`对象
* `MAPSURROUND_ELEMENT`—用于`MapsurroundElement`对象
* `PICTURE_ELEMENT`—用于`PictureElement`对象
* `TEXT_ELEMENT`—用于`TextElement`对象

每种元素类型都有不同的属性，但它们都有`name`属性。在 ArcGIS Pro 中创建元素时，此属性在元素属性对话框中设置。应为元素指定唯一名称，以便能够唯一标识该元素。所有元素类型还具有`type`属性，用于确定元素类型。

某些元素是组元素的一部分。分组对于文本元素很常见。`Layout.listElements()`方法将组元素内的元素作为扁平列表返回，因此您无需浏览组元素结构。例如，如果组元素由三个元素组成，该方法将返回四个元素作为列表：一个用于组元素本身，一个用于每个单独的元素。

并非布局中通常找到的所有元素都有自己的元素类型。例如，比例尺和指北针等元素属于`MapSurroundElement`类。所有文本元素，无论它们是标题还是注释，都属于`TextElement`类。同样，这些元素都不能使用脚本创建，它们必须已经存在才能进行处理。

一旦确定了哪些布局元素可用，就可以使用以下方式引用特定元素：(1) 元素的索引号，(2) `element_type`参数，以及 (3) 适当的`wild_card`参数。例如，要处理标题元素，可以使用以下三个代码示例来获取仅包含标题的对象。

直接使用索引号，假设标题在元素列表中的索引为 3，代码为

```
title = lyt.listElements()[3]
```

使用`element_type`参数，假设标题是第一个或唯一的文本元素：

```
title = lyt.listElements("TEXT_ELEMENT")[0]
```

使用`wild_card`参数，假设标题元素确实名为`Title`，但情况可能并非总是如此：

```
title = lyt.listElements("", "Title")[0]
```

对于`element_type`和`wild_card`参数，`Layout.listElements()`方法返回包含单个对象的列表。在此列表上使用索引零`[0]`将返回对象而不是列表。

一旦引用了特定元素，就可以访问各种属性。这些属性大多数是读写的，因此也可以修改。唯一不能修改的属性是`type`属性。


 
如果你无法创建或删除大多数布局元素，那你能对它们做些什么呢？首先，你可以使用 `elementHeight` 和 `elementWidth` 属性更改元素的大小。这些属性都以页面单位表示。其次，你可以通过修改 `elementPositionX` 和 `elementPositionY` 属性来更改元素的位置。这些属性也以页面单位表示。几种元素类型还具有 `elementRotation` 属性，用于控制元素的旋转角度（以度为单位）。第三，`name` 属性是可读写的，因此你可以更改名称。请记住，元素应该已经具有唯一的名称以便区分它们。第四，可以使用 `visible` 属性更改元素的可见性。此属性为布尔值。最后，特定元素类型具有可以修改的独特属性。例如，`PictureElement` 类具有 `sourceImage` 属性，它由表示图像数据源路径的文本字符串组成。由于这是一个可读写的属性，因此你可以使用脚本更新布局上的图像，如下例所示：

 ```
 import arcpy
 aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
 lyt = aprx.listLayouts("Parks")[0]
 photo = lyt.listElements("PICTURE_ELEMENT")[0]
 photo.sourceImage = "C:/Mapping/logo.png"
 aprx.save()
 del aprx
 ```

在此示例中，假设感兴趣的布局中只有一个 `PictureElement` 对象。如果有多个相同类型的元素，可以使用通配符参数根据名称过滤结果。

`TextElement` 对象有些独特，因为它具有可以更改的 `text` 属性。对于其他元素，你无法更改内容。例如，你无法更改比例尺的类型或图例中的条目。但对于文本元素，你可以更改内容。以下示例说明了如何更新特定文本字符串：

 ```
 import arcpy
 aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
 lyt = aprx.listLayouts("Parks")[0]
 title = lyt.listElements("TEXT_ELEMENT")[0]
 title.text = "New Study Area"
 aprx.save()
 del aprx
 ```

除了文本字符串本身，你还可以更新文本的角度和以磅为单位的文本大小。然而，文本的许多其他属性无法使用 `arcpy.mp` 访问，包括字体、样式、颜色等。

## 11.12 使用地图、地图框和相机

地图是在 ArcGIS Pro 中引用和管理图层的主要对象。`arcpy.mp` 模块包含一个 `Map` 类，它表示表格化和符号化地理数据图层的集合。在 ArcGIS Pro 应用程序中，可视化地图内容的唯一方法是使用地图视图或通过地图框将地图添加到页面布局中。地图框就像是页面布局上地图的容器。使用地图框可以区分页面布局上的地图显示与任何地图视图。例如，地图框内地图的范围是唯一的，并且独立于任何地图视图。然而，内容并非独立的。因此，地图框就像是在页面布局上打开了另一个地图视图。可以使用 `ArcGISProject.listMaps()` 方法访问项目中的地图。此方法返回 `Map` 对象的列表。布局上的地图框使用 `Layout.listElements()` 方法访问，通过将 `MAPFRAME_ELEMENT` 作为元素类型进行过滤。此方法返回 `MapFrame` 对象的列表。你可以使用 `MapFrame` 对象的 `map` 属性访问地图。换句话说，如果你首先在布局中引用 `MapFrame` 对象，你可以通过查找地图框中显示的 `Map` 对象来确定关联的地图。无法使用 `arcpy.mp` 访问地图视图。`MapView` 类用于 web 地图打印，与保存到项目的地图视图无关。

如前所述，地图框是用于显示地图中地理信息的布局元素。同一个地图可以被多个地图框使用。一旦在脚本中引用了地图框，你可以使用其 `map` 属性访问关联的地图，从而管理地图上的图层。此外，你可以更改地图框引用的 `Map` 对象，允许你在保持布局上地图框的同时切换地图。此功能包括在 2D 和 3D 地图之间切换。

`MapFrame` 对象的另一个重要相关属性是 `camera` 属性。此属性提供对 `Camera` 对象的访问，该对象控制地图框中显示数据的位置和查看位置。`arcpy.mp` 的 `Camera` 对象提供对地图框中 2D 和 3D 显示的访问。`Camera` 对象控制视图的 XYZ 值。对于 2D 地图，XY 值基于地图框的中心，而 Z 值不受支持。对于 3D 地图，XYZ 值表示相机相对于视图的位置。`Camera` 对象还包括一个 `scale` 属性，它仅适用于 2D 地图，因为它们具有平面视图。`camera` 对象的 `mode` 属性返回查看器模式，对于 3D 地图为 `GLOBAL` 或 `LOCAL`，对于 2D 地图为 `MAP`。由于两种显示类型都可用，因此其他一些属性需要仔细解读。例如，2D 地图的 `pitch` 属性具有固定的 `-90.0` 值，这意味着垂直向下看。

地图框的范围使用 `MapFrame` 类的 `Camera` 属性进行控制。尽管范围不是 `Camera` 类的直接属性，但它是基于 `X`、`Y` 和 `scale` 属性的派生属性。为了方便处理范围，`Camera` 类包含两种方法：`getExtent()` 用于获取 2D 地图框的现有范围，`setExtent()` 用于基于现有 `Extent` 对象设置地图范围。一个常见的任务是使多个地图框的范围相等，这些方法可以用于此任务。以下代码示例获取一个地图框的范围，并将相同的范围应用于同一布局中的第二个地图框：

 ```
 import arcpy
 aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
 lyt = aprx.listLayouts("Parks")[0]
 mf1 = lyt.listElements("MAPFRAME_ELEMENT", "Park A")[0]
 ext = mf1.camera.getExtent()
 mf2 = lyt.listElements("MAPFRAME_ELEMENT", "Park B")[0]
 mf2.camera.setExtent(ext)
 aprx.save()
 del aprx
 ```

`Camera.getExtent()` 方法返回一个 `Extent` 对象。范围是由左下角和右上角的坐标在地图单位中指定的矩形。在示例中，`Extent` 对象是从 `Camera` 对象获取的，但范围可以通过其他方式获取。例如，你可以使用 `MapFrame.getLayerExtent()` 方法获取图层的范围。空间数据集（包括要素类和栅格）的范围可以使用 `Describe()` 和 `da.Describe()` 函数获取。单个几何对象也具有 `extent` 属性，它返回一个 `Extent` 对象。

## 11.13 导出和打印布局

使用 `arcpy.mp` 自动化的最常见任务之一是将布局导出到文件。导出布局可以使用与 `Layout` 对象关联的导出方法完成。每种文件格式都有不同的方法，如下所示：

- `exportToAIX()`
- `exportToBMP()`
- `exportToEMF()`
- `exportToEPS()`
- `exportToGIF()`
- `exportToJPEG()`
- `exportToPAGX()`
- `exportToPDF()`
- `exportToPNG()`
- `exportToSVG()`
- `exportToTGA()`
- `exportToTIFF()`


 
这些方法的工作方式都类似。导出方法的唯一必需参数是输出文件的路径和文件名。所有方法还有一个可选参数用于设置文件分辨率，大多数类型的默认值为每英寸 96 点（`dpi`）。每种方法还有用于颜色模式、图像质量和压缩的附加参数，这些参数因文件格式而异。这些参数与 ArcGIS Pro 应用程序中“导出”和“打印”窗格的设置相匹配。

例如，`exportToBMP()` 方法的语法如下：

```
exportToBMP(out_bmp, {resolution}, {bmp_color_mode}, 
            {bmp_image_compression}, {embed_color_profile}, 
            {clip_to_elements})
```

而 `exportToJPEG()` 方法的语法如下：

```
exportToJPEG(out_jpg, {resolution}, {jpeg_color_mode}, 
             {jpeg_quality}, {embed_color_profile}, 
             {clip_to_elements})
```

这些示例说明了由于每种图像格式的差异而导致参数上的细微差别。例如，颜色模式和压缩在不同格式之间有所不同，因此这些参数是唯一的。

JPEG 的颜色模式参数可以设置为 8 位灰度或 24 位彩色（默认），JPEG 图像质量是一个介于 0 到 100 之间的值（默认 80），用于控制压缩量。JPEG 文件是网络上流行的格式，因为文件大小比许多其他格式更小，但该算法使用有损压缩，这意味着原始图像中的某些数据会丢失了，而且绘图和文本等元素可能变得模糊。对于地图图像，更广为推荐的格式是 PNG：

```
exportToPNG(out_png, {resolution}, {color_mode}, 
            {transparent_background}, {embed_color_profile}, 
            {clip_to_elements})
```

PNG 文件支持高位深并使用无损压缩，不会丢失数据，这使其非常适合保持地图图像的显示质量。PNG 文件的颜色模式选项包括 8 位自适应、8 位灰度、24 位真彩色（默认）和 32 位带 Alpha 通道。以下代码将单个布局导出为 PNG 图像：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
lyt = aprx.listLayouts("Parks")[0]
lyt.exportToPNG("C:/Mapping/parks.png")
```

由于只创建单个图像，在脚本中包含路径和文件名就足够简单了。当导出多个布局时，可以使用布局名称来生成输出文件的名称，如下所示：

```
import arcpy
aprx = arcpy.mp.ArcGISProject("C:/Mapping/Demo.aprx")
lyts = aprx.listLayouts()
for lyt in lyts:
    png_name = f"C:/Mapping/Images/{lyt.name}.png"
    lyt.exportToPNG(png_name)
```

与地图不同，单个项目中的布局不能有相同的名称，这是为了在脚本中区分它们所必需的。

PDF 已成为导出布局的广泛使用的格式，部分原因是它可以在不同平台上查看和打印。PDF 文件也可以在其他应用程序中编辑，并保留布局中的大部分信息，包括地理配准信息、注记和标注。PDF 的导出方法包括几个附加参数，如下所示：

```
exportToPDF(out_pdf, {resolution}, {image_quality}, 
            {compress_vector_graphics}, {image_compression}, 
            {embed_fonts}, {layers_attributes}, {georef_info}, 
            {jpeg_compression_quality}, {clip_to_elements}, 
            {output_as_image}, {embed_color_profile}, 
            {pdf_accessibility})
```

默认分辨率为 300 `dpi`，默认质量比率设置为 `BEST`。图像压缩默认设置为 `ADAPTIVE`，它对包含许多独特颜色的大型图像使用 JPEG，对所有其他图像使用 `DEFLATE`。还有用于嵌入字体（默认是 `True`）、包括要素属性（默认是 `LAYERS_ONLY`）以及启用坐标系统信息导出（默认是 `True`）的参数。

由于 PDF 文档在导出布局方面应用如此广泛，`arcpy.mp` 包含了一个 `PDFDocument` 类来管理 PDF 文件，包括合并多个文件、删除页面和管理文档安全设置。`PDFDocument` 类只有一个属性：`pageCount`，它是一个表示页数的整数。`PDFDocument` 类有六个方法：`appendPages()`、`deletePages()`、`insertPages()`、`saveAndClose()`、`updateDocProperties()` 和 `updateDocSecurity()`。

`arcpy.mp` 中的两个函数有助于处理 PDF 文档。`PDFDocumentOpen()` 函数通过指向磁盘上的 PDF 文件返回一个 `PDFDocument` 对象，而 `PDFDocumentCreate()` 函数在内存中创建一个新的 `PDFDocument` 对象。使用这些函数的典型场景是创建 PDF 格式的地图册。你可以使用 `PDFDocumentCreate()` 函数在内存中创建一个新的（空的）`PDFDocument`，然后使用 `PDFDocument` 对象的 `appendPages()` 或 `insertPages()` 方法添加页面。

以下代码使用 `PDFDocumentCreate()` 函数创建一个空的 `PDFDocument`，并将三个现有的 PDF 文件追加到此内存中的文档。`saveAndClose()` 方法保存生成的 PDF，如下所示：

```
import arcpy
pdfpath = "C:/Mapping/MapBook.pdf"
pdfdoc = arcpy.mp.PDFDocumentCreate(pdfpath)
pdfdoc.appendPages("C:/Mapping/Cover.pdf")
pdfdoc.appendPages("C:/Mapping/Map1.pdf")
pdfdoc.appendPages("C:/Mapping/Map2.pdf")
pdfdoc.saveAndClose()
del pdfdoc
```

## 11.14 使用 Python 访问 CIM

除了已经讨论过的功能之外，你还可以使用 Python 访问 Esri® 制图信息模型（`CIM`）。`CIM` 是一种技术规范，用于记录 GIS 数据集的制图描述，适用于地图、场景、布局、图层、符号和样式。该规范以 JSON 格式表示，这使得查看其内容和结构成为可能。`CIM` 允许你进行使用 `arcpy.mp` 的其他功能无法实现的更具体的更改。例如，你可以使用 `Layer.getDefinition()` 方法获取图层的 `CIM` 定义，修改符号系统的某些属性，然后使用 `Layer.setDefinition()` 方法将这些更改应用到图层。使用 `arcpy.mp` 的功能直接修改的属性仅限于相对简单的属性，但 `CIM` 使你能够访问在 ArcGIS Pro 应用程序中处理的所有属性。

更详细的解释可以在 ArcGIS Pro 帮助页面的“Python CIM Access”主题中找到。`CIM` 的规范也托管在 GitHub 上：[`github.com/esri/cim-spec`](https://github.com/esri/cim-spec)。

## 11.15 arcpy.mp 的其他功能

使用 `arcpy.mp` 还可以完成其他几项任务，这里未详细涵盖。这些包括：

* 对要素图层应用唯一值渲染器
* 管理图层的标注属性
* 使用书签
* 更新和修复数据源
* Web 地图打印
* 使用报表
* 创建地图系列

这些主题中的每一个都在 ArcGIS Pro 帮助页面中有详细记录。

## 要点回顾

* `arcpy.mp` 模块使自动化制图任务成为可能。几个特定的制图类和函数允许操作项目、地图、图层、表格和布局。


 
 `arcpy.mp`模块的功能反映了 ArcGIS Pro 中生成制图输出的一些典型工作流程。然而，某些任务并不属于`arcpy.mp`模块。例如，创建新项目或向项目添加新布局只能通过 ArcGIS Pro 完成。使用`arcpy.mp`，您只能操作现有的项目、地图和布局。`arcpy.mp`模块通常用于自动化某些重复性任务，例如更新地图中多个图层的数据源、将同一图层添加到项目中的每个地图，或替换多个项目中的文本。

项目可以通过引用磁盘上的`.aprx`文件或调用当前打开的项目来访问。`ArcGISProject`类的属性可以读取、修改和保存。来自 ArcGIS Desktop 10.*x*的旧版地图文档（`.mxd`文件）可以使用`ArcGISProject.importDocument()`方法导入。

项目中的地图可以使用`ArcGISProject.listMaps()`方法访问。`Map`类的属性可以读取、修改和保存。

地图中的图层可以使用`Map.listLayers()`方法访问。`Layer`类的属性可以读取、修改和保存。`Layer`类的`supports()`方法可用于确定图层是否支持特定属性。地图中的图层可以使用`Map`类的方法进行操作，包括添加底图、从路径添加数据、添加图层、移动图层和移除图层。

`Layer`对象的`symbology`属性通过返回`Symbology`对象来访问图层的符号系统。可以通过修改着色器（对于栅格图层）或渲染器（对于要素图层）来操作图层的符号系统。可修改的属性包括符号类型、颜色、大小等。还可以通过应用符号系统库中的样式来操作符号系统。

地图脚本也可用于处理布局。ArcGIS Pro 中的单个项目可以包含多个布局。`ArcGISProject.listLayouts()`方法获取项目中的布局列表。`Layout`对象提供对基本属性的访问，如布局的名称、页面大小和页面单位，以及布局的所有元素和几种导出方法。

页面布局中的单个元素可以使用`Layout.listElements()`方法访问。可以修改单个元素，但这些更改通常仅限于更改大小和位置。除文本和图片外，无法使用脚本修改布局元素的实际内容。

将地图添加到布局时，会创建地图框。`MapFrame`对象可以访问其关联的地图，以及`Camera`对象，后者控制地图框中显示数据的位置和查看位置。

布局可以导出为各种格式，包括 JPEG、PDF 和 PNG。

您可以使用 Python 访问制图信息模型，从而对制图设置进行细粒度访问。

## 关键术语

*   alpha
*   着色器
*   颜色模式
*   颜色模型
*   配色方案
*   压缩
*   数据框
*   范围
*   图层
*   布局
*   无损压缩
*   有损压缩
*   地图
*   地图文档
*   地图框
*   地图视图
*   不透明度
*   项目
*   渲染器
*   比例尺
*   符号系统
*   模板

## 复习题

*   描述如何确定 ArcGIS Pro 项目（`.aprx`文件）中的内容，包括地图、图层和布局。
*   哪些图层属性可以直接使用`arcpy.mp`模块进行更改？
*   描述在同一 ArcGIS Pro 项目中引用一个地图中的图层并将其添加到另一个地图中的步骤。
*   解释`Layer`和`LayerFile`对象之间的区别。
*   分别有哪些着色器和渲染器可用于修改栅格图层和要素图层的符号系统？
*   描述将要素图层的符号系统从默认符号系统更改为使用特定颜色或符号的步骤。
*   解释如何使用`Camera`类来控制地图框的范围。
*   在 ArcGIS Pro 中处理项目、地图和布局时，有哪些常见任务无法使用`arcpy.mp`模块完成？

# 关于 Esri Press

Esri Press 是美国图书出版商，隶属于 Esri——全球地理信息系统（GIS）软件、位置智能和制图领域的领导者。自 1969 年以来，Esri 一直为客户提供地理科学和空间分析支持，我们称之为"The Science of Where^®"。我们采用地理方法解决问题，通过现代 GIS 技术将其付诸实践，并致力于利用科学和技术建设可持续的世界。

在 Esri Press，我们的使命是通过开发印刷和数字出版物，向专业人士、学生、教育工作者和公众介绍、启发和教授 GIS 知识。我们的目标是提高 ArcGIS 的采用率，并支持 Esri 的愿景和品牌。我们努力成为出版优秀 GIS 书籍的领导者，并致力于改善全球用户、作者和同事的工作与生活。

## 选题策划

*   Stacy Krieg
*   Claudia Naber
*   Alycia Tornetta
*   Craig Carpenter
*   Jenefer Shute

## 编辑

*   Carolyn Schatz
*   Mark Henry
*   David Oberman

## 制作

*   Monica McGregor
*   Victoria Roberts

## 销售与市场

*   Eric Kettunen
*   Sasha Gallardo
*   Beth Bauler

## 撰稿人

*   Christian Harder
*   Matt Artz

## 商务

*   Catherine Ortiz
*   Jon Carter
*   Jason Childs

## 相关书目

[ArcGIS Pro 高级 Python 脚本编程](https://www.esri.com/en-us/esri-press/browse/advanced-python-scripting-for-arcgis-pro-second-edition)

Paul A. Zandbergen

9781589488038

[ArcGIS Pro 必备 20 项核心技能](https://www.esri.com/en-us/esri-press/browse/top-20-essential-skills-for-arcgis-pro)

Bonnie Shrewsbury and Barry Waite

9781589487505

[ArcGIS Python 必备 20 项核心技能](https://www.esri.com/en-us/esri-press/browse/)

Daniel Yaw, GISP, and David Crawford

9781589487987

[ArcGIS Pro 3.2 入门](https://www.esri.com/en-us/esri-press/browse/getting-to-know-arcgis-pro-3-2)

Michael Law and Amy Collins

9781589487772


 
如需了解 Esri Press 的图书、电子书和资源信息，请访问我们的网站 [`esripress.com`](https://www.esri.com/en-us/esri-press/overview)。

![《Advanced Python Scripting for ArcGIS Pro》封底。](img/back.jpg)

*转录：*

## Python Scripting for ArcGIS® Pro

通过这本专为编程或脚本经验有限的用户设计的权威、易懂的指南，解锁 Python 在 ArcGIS Pro 中的强大功能。

从学习编写 Python 脚本以在 ArcGIS Pro 中自动执行任务开始。本书从 Python 编程基础入手，然后深入讲解如何编写实用的 Python 脚本以处理 ArcGIS Pro 中的空间数据。你将学习如何使用地理处理工具；描述、创建和更新数据；以及执行专业任务。通过分步说明、实用示例和深入指导，你将能够编写脚本来自动化和优化 ArcGIS Pro 工作流。

每章末尾包含有助于记忆的要点、关键术语和复习题，以巩固你对 Python 的理解。相应的数据和教程可在线获取。

无论你是 Python 新手还是已有一定经验，《Python Scripting for ArcGIS Pro》都是学习利用 Python 编码的多功能性来解决问题、提高 ArcGIS Pro 生产力和效率的首选资源。

**Paul A. Zandbergen 博士**是温哥华岛大学 GIS 项目的教授。他的教学涵盖 GIS 入门、空间分析与建模、空间统计和 GIS 编程等课程。他的研究聚焦于空间分析技术在犯罪分析、环境科学、公共卫生、空间生态学和水资源等领域的稳健性。他的研究获得了美国国家科学基金会、美国国家司法研究所和美国国立卫生研究院的资助。他已发表 50 余篇期刊文章和书籍章节。他是 2013 年 Esri Press 出版的《Python Scripting for ArcGIS》以及 2024 年第二版《Advanced Python Scripting for ArcGIS Pro》的作者。他与家人居住在加拿大不列颠哥伦比亚省温哥华。

由 Esri Press 出版。
