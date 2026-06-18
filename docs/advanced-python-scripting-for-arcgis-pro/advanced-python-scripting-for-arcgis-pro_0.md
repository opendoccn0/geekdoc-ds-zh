
![](img/cover.jpg)

![《ArcGIS Pro 高级 Python 脚本编程》第二版封面，作者：Paul A. Zandbergen。](img/cover.jpg)Esri Press，地址：380 New York Street, Redlands, California 92373-8100。版权所有 © 2024 Esri。第二版。保留所有权利。电子书 ISBN：9781589488045。美国国会图书馆已将印刷版编目如下：2020936496。本文档所含信息为 Esri 或其许可方的专有财产。本作品受美国版权法及其他国际版权条约和公约的保护。未经 Esri 书面明确许可，不得以任何形式或任何方式（电子或机械，包括影印和录制）或通过任何信息存储或检索系统复制或传播本作品的任何部分。所有请求应发送至：Attention: Director, Contracts and Legal Department, Esri, 380 New York Street, Redlands, California 92373-8100, USA。本文档所含信息如有更改，恕不另行通知。美国政府受限/有限权利：根据本协议交付的任何软件、文档和/或数据均受许可协议条款的约束。许可协议中的商业许可权利严格管理被许可方对软件、数据和文档的使用、复制或披露。在任何情况下，美国政府获得的权利不得大于受限/有限权利。至少，美国政府的使用、复制或披露须遵守 FAR >52.227-14 Alternates I, II, and III (DEC 2007)；FAR >52.227-19(b) (DEC 2007) 和/或 FAR >12.211/12.212（商业技术数据/计算机软件）；以及 DFARS >252.227-7015 (DEC 2011)（技术数据 – 商业项目）和/或 DFARS >227.7202（商业计算机软件和商业计算机软件文档）中规定的限制，如适用。承包商/制造商为 Esri，地址：380 New York Street, Redlands, California 92373-8100, USA。本出版物中提及的 Esri 产品或服务是 Esri 在美国、欧盟或某些其他司法管辖区的商标、服务标志或注册商标。要了解更多关于 Esri 标志的信息，请访问 links.esri.com/EsriProductNamingGuide。本文中提及的其他公司及其产品或服务可能是其各自所有者的商标、服务标志或注册商标。有关购买和分发选项（国内和国际），请访问 esripress.esri.com。188528

# 前言

编程已成为许多领域 GIS 专业人员技能组合中日益重要的一个方面。大多数 GIS 工作至少需要一些编程经验，而 Python 通常名列前茅。Python 脚本允许你自动化 ArcGIS® Pro 中的任务，而这些任务如果使用常规的菜单驱动界面会非常繁琐。同样由 Esri Press 出版的《Python Scripting for ArcGIS Pro》（2024）涵盖了学习 Python 编写脚本的基础知识，但并未深入探讨开发可供他人共享的工具所需的更高级技能。这正是本书——《ArcGIS Pro 高级 Python 脚本编程》第二版——的切入点。如果你想将 GIS 编程技能提升到新的水平，那么本书就是为你准备的。

在进一步介绍本书内容之前，有必要回顾一下历史。2013 年，Esri Press 出版了《Python Scripting for ArcGIS》。我编写这本书是为了提供一个易于理解的 Python 入门指南，用于使用 Python 2 为 ArcGIS Desktop 创建脚本。这本书很快在学生和专业人士中流行起来，但几年后，它已不再是最新的版本。

ArcGIS Pro 于 2015 年发布，进一步确立了 Python 作为 ArcGIS 中首选脚本语言的地位。ArcGIS Pro 使用 Python 3 版本，这与版本 2 有显著不同。随着行业开始从 ArcGIS Desktop 转向 ArcGIS Pro，人们对更新版本的该书的兴趣日益增长。ArcGIS 的变化以及 Python 版本的差异都要求一本全新的书——而不仅仅是现有书的代码小修小补。那本新书就是《Python Scripting for ArcGIS Pro》，目前已出到第三版。

地理空间社区对使用 Python 的兴趣持续增长。这导致了对开发 Python 工具以与他人共享、使用开源地理空间社区创建的第三方包，以及将 Python 应用于 Web GIS 等新领域的兴趣日益浓厚。本书《ArcGIS Pro 高级 Python 脚本编程》第二版涵盖了这些主题，同时教授 Python 编码的最佳实践。

本书的前一版是为 ArcGIS Pro 2.5 编写的，该版本使用 Python 3.6.9。ArcGIS Pro 软件的变更促使了第二版的编写。本书是为 ArcGIS Pro 3.2 编写的，该版本使用 Python 3.9.18。随着 ArcGIS Pro 未来版本添加新功能，本书中的代码在可预见的未来将继续有效。然而，大部分代码在 ArcGIS Desktop 10.*x* 中将无法工作，尽管有时只需要很小的改动。本书中有一章专门用于解释 Python 和 ArcGIS 版本之间的差异，以及如何将现有的脚本和工具从 ArcGIS Desktop 10.*x* 迁移到 ArcGIS Pro。此外，本书中的一些代码使用了 ArcGIS API for Python 2.2.0，该 API 随 ArcGIS Pro 3.2 一起安装。

本书旨在提升那些已经具备良好 Python 基础、能够为 ArcGIS 编写脚本的人员的技能。本书涵盖了如何将这些脚本开发成可供他人共享的工具和笔记本，以及其他一些更高级的任务。本书假定读者对 ArcGIS Pro 有良好的熟悉程度，包括管理数据、创建制图输出和运行工具。你应该熟悉 GIS 的基本概念，包括坐标系、数据格式、表操作和基本的空间分析方法。你还需要具备良好的 Python 基础以及使用 ArcPy™ 执行基本任务的能力，包括《Python Scripting for ArcGIS Pro》中涵盖的所有主题。

本书的主要读者是经验丰富的 ArcGIS Pro 用户，他们已经使用 Python 编写脚本一段时间来自动化其工作流程。如果你已经熟悉为 ArcGIS Desktop 10.*x* 编写 Python 脚本，你可能仍然需要考虑《Python Scripting for ArcGIS Pro》这本书，其中包含几章关于从在 ArcGIS Desktop 10.*x* 中使用 Python 转向在 ArcGIS Pro 中使用 Python 时发生重大变化的主题。这包括设置你的 Python 编辑器、处理栅格和地图脚本。

这本高级书籍也适用于 GIS 的高年级本科生和研究生课程。许多学院和大学都开设 GIS 编程课程，这已成为 GIS 学位和专业方向的核心技能之一。刚开始学习 Python 的学生应首先使用《Python Scripting for ArcGIS Pro》这本书。在那本书结束时，学生应该能够编写 Python 脚本来自动化 ArcGIS Pro 的任务。本书的主题在逻辑上紧随《Python Scripting for ArcGIS Pro》的主题之后。因此，《ArcGIS Pro 高级 Python 脚本编程》可以用作 GIS 编程第一门课程的第二本教科书，或者作为两门课程序列中第二门课程的主要教科书。



本书包含九章。在导论章节之后，第 2 章介绍了如何创建 Python 函数和类，这是开发更结构化、可复用代码的关键部分。接下来的三章涵盖了 Python 脚本工具和 Python 工具箱的开发，这使得与他人共享 Python 脚本的功能变得更加便捷。随后的两章讲解了如何管理 Python 包和环境，并演示了如何使用一些最广泛使用的第三方包。下一章展示了如何将脚本和工具从 ArcGIS Desktop 10.*x*迁移到 ArcGIS Pro，这包括从 Python 2 到 3 的迁移。最后一章介绍了 ArcGIS API for Python，它通过 Jupyter Notebook 将 Python 脚本的应用扩展到了 Web GIS 领域。

本书不涵盖更基础的主题，包括 Python 基础、设置 Python 编辑器、使用 ArcPy 编写脚本处理空间和表格数据、处理几何对象、栅格分析以及地图脚本。这些主题在《Python Scripting for ArcGIS Pro》一书中有详细讲解，本书不再重复。

本书各章均配有练习，以巩固章节中涵盖的概念。这些练习和数据可在[links.esri.com/AdvancedPythonData](https://links.esri.com/AdvancedPythonData)在线获取。有关本书的一般信息，请访问[links.esri.com/AdvancedPython](https://links.esri.com/AdvancedPython)。你应该先阅读每一章，然后完成相应的练习，再进入下一章的学习。根据你的学习风格和对编码的熟悉程度，你可以在阅读章节时尝试其中的一些代码，也可以先通读整章内容，然后再开始练习。要完成这些练习，你的计算机上必须安装 ArcGIS Pro 3.2 或更高版本。

本书将教你如何为 ArcGIS Pro 开发 Python 工具和笔记本。我希望这本书能增强你编写更高级脚本的信心，并将这些脚本开发成工具和笔记本与他人分享。我期待了解你对 Python 和 GIS 社区的贡献。我真诚地希望这本书能让你体验到 Python 编码的多功能性和强大之处。

Paul A. Zandbergen

加拿大不列颠哥伦比亚省温哥华

# 致谢

如此规模的著作，只有在众多人的支持下才能实现。

首先，我要感谢多年来在多所院校我课程中的众多学生。教授他人是学习某事的最佳方式，我很幸运能与许多有志于学习 Python 的 GIS 专业人士合作。关于这类书籍应包含哪些内容，我从他们身上学到了很多。

Esri Press 工作人员的贡献不可估量。他们在手稿撰写和编辑过程中持续提供的反馈非常宝贵。其他 Esri®员工也为本书留下了他们的印记，特别是 Noah Krach、David Wynne 和 Atma Mani。他们的内部视角使本书更加准确和完整。

自《Python Scripting for ArcGIS》第一版出版以来，我收到了来自众多学生、教师、GIS 专业人士和匿名审稿人的大量反馈。我已尽力将从他们那里学到的所有内容融入这本新书中。

我还要感谢我的父母，他们总是鼓励我选择一条能够满足我对世界好奇心，同时又能让世界变得更美好的职业道路。

最重要的是，没有家人持续的支持，这本书是不可能完成的。Marcia、Daniel 和 Sofia，感谢你们相信我，并允许我追求我的热情。

Paul A. Zandbergen

加拿大不列颠哥伦比亚省温哥华

# 第 1 章 高级 Python 脚本简介

## 1.1 引言

Python 已成为最广泛使用的编程语言之一，这种扩展包括了地理空间应用。Python 被用于许多任务，从使用桌面软件自动化数据处理，到通过网络抓取下载结构化数据，再到开发用于对云端托管影像进行分类的机器学习算法。Python 是一种多功能、开源的编程语言，支持多种平台。这些特点促使其在地理空间社区中日益普及。Python 也是与 ArcGIS® Pro 配合使用的首选脚本语言。

本书是《Python Scripting for ArcGIS Pro》（同样由 Esri Press 于 2024 年出版）的逻辑续篇，后者介绍了 Python 的基础知识并教你如何编写基本脚本以自动化工作流程。《Advanced Python Scripting for ArcGIS Pro》在《Python Scripting for ArcGIS Pro》的基础上，专注于更高级的脚本技术以及开发可与他人共享的工具和笔记本。本书还包括使用第三方包和 ArcGIS API for Python，这为将 Python 应用于地理空间应用开辟了新的、令人兴奋的可能性。

本书针对 ArcGIS Pro 和 Python 3 编写。本书涵盖的主题需要具备为 ArcGIS 编写 Python 脚本的丰富先前经验。每章使用的关键术语以绿色显示，并按字母顺序列在章末。Python 和 ArcPy™的基础知识，包括设置 Python 编辑器和使用 ArcPy 编写用于数据处理的基本脚本，在《Python Scripting for ArcGIS Pro》中有详细讲解。

## 1.2 在 ArcGIS Pro 中使用 ArcPy 进行 Python 脚本开发

ArcGIS Pro 支持将 Python 作为脚本语言使用，包括作为 ArcGIS Pro 一部分安装的`ArcPy`包。`ArcPy`提供了对 ArcGIS Pro 中所有可用工具的访问，包括那些属于 ArcGIS Pro 扩展模块的工具。这一特性使得 Python 脚本成为在 ArcGIS Pro 中自动化任务的一种有吸引力且高效的方法。

Python 脚本已成为 GIS 专业人士扩展 ArcGIS Pro 功能和自动化工作流程的基本工具。Python 是与 ArcGIS Pro 配合使用的首选脚本语言，并包含在每个 ArcGIS Pro 安装中。Python 也直接嵌入在 ArcGIS Pro 的许多工具中。例如，Python 是字段计算的标准表达式类型之一。再举一个例子，ArcGIS Pro 中的几个地理处理工具实际上就是 Python 脚本，尽管普通用户可能并不一定注意到（也不需要）。

使用本书的目标之一是学习如何开发新的地理处理工具，这些工具扩展了 ArcGIS Pro 的功能，但其外观和感觉与软件中的常规工具无异。这是通过使用 Python 脚本工具和 Python 工具箱来实现的。第二个目标是熟悉 ArcGIS API for Python，以将 Python 的应用扩展到 Web GIS 领域。这是通过使用笔记本实现的。

## 1.3 Python 版本与 ArcGIS

与其他编程语言相比，Python 经历的版本数量有限，这反映了一种渐进式变更和向后兼容的理念。Python 3 于 2008 年发布，是一次重大修订，主要目标是清理代码库并消除冗余。截至本书撰写时，最新版本是 3.12。本书使用 Python 3.9.18。




Python 3 中的一些变化是根本性的，这导致它与 Python 的向后兼容性理念相冲突。因此，并非所有用 Python 3 编写的代码都能在 Python 2 中运行。Python 3 中添加的一些新功能也被移植到了 Python 2 中，这个过程被称为向后移植。因此，通过仔细关注细节，是有可能编写出在两个版本中都能运行的代码的。

这两个版本的 Python 将在一段时间内继续共存，但 Python 2 的官方维护已于 2020 年结束。这意味着任何现有代码将继续运行，但不会对版本 2 进行进一步的改进。

ArcGIS Desktop 10.*x* 使用 Python 2，而 ArcGIS Pro 使用 Python 3，这带来了一些影响。如果你打算为两个版本的 ArcGIS 编写脚本，或者计划将脚本和工具从 ArcGIS Desktop 10.*x* 迁移到 ArcGIS Pro，你必须了解这两个版本 Python 之间的一些差异。存在一些资源和工具来协助这种转换，这将在第 8 章中介绍。

本书的目的是专注于使用 Python 3 为 ArcGIS Pro 编写脚本和开发工具。尽管 Python 代码在版本 3 和 2 之间并非 100% 向后兼容，但原则上可以编写出适用于两个版本的 Python 代码。然而，由于 ArcGIS Desktop 10.*x* 和 ArcGIS Pro 之间的根本差异，为一个版本编写的许多脚本和工具不太可能在另一个版本中运行。尽管如此，有时差异很小，识别和纠正这些差异的策略将在第 8 章中介绍。

## 1.4 ArcGIS API for Python 和 Jupyter Notebook

Python 和 ArcPy 使得使用脚本和工具扩展 ArcGIS Pro 的功能成为可能。ArcGIS Pro 是一个在桌面计算机上运行的软件应用程序，主要设计用于处理本地数据集。然而，地理空间数据及其应用越来越多地存在于网络上，这被称为 Web GIS。Web GIS 是一种分布式信息系统，允许你存储、管理、可视化和分析地理数据。ArcPy 在直接与 Web GIS 交互方面的功能有限。ArcGIS API for Python 是 Esri® 提供的另一个 Python 包，用于直接与 Web GIS 交互。该 API 补充了 ArcPy 在桌面 GIS 中的使用。

使用 ArcGIS API for Python 的代码通常在 Jupyter Notebook 中编写，这是一个开源的 Web 应用程序，其工作方式类似于 Python 编辑器，并提供内置的可视化功能。Notebook 也可以直接在 ArcGIS Pro 中使用。有关使用 ArcGIS API for Python 的详细信息将在第 9 章中介绍。

## 1.5 本书的结构

《Advanced Python Scripting for ArcGIS Pro》由九章组成，重点介绍为 ArcGIS Pro 开发工具和编写更高级的脚本。全文提供了示例代码。

第 1 章介绍了 ArcGIS Pro 的 Python 脚本，并展示了几个使用 Python 开发的示例脚本、工具和笔记本。

第 2 章演示了如何在 Python 中创建自定义函数和类。自定义函数和类使得组织更复杂的代码以及在多个脚本中使用代码的某些部分变得更加容易。自定义函数和类在脚本工具和 Python 工具箱中被广泛使用。

第 3 章解释了如何创建自定义脚本工具，这使得 Python 脚本可以作为具有熟悉工具对话框的常规地理处理工具使用。脚本工具是与其他用户共享 Python 脚本的首选方法之一，并且使得将 Python 脚本作为工具添加到更大的操作序列中变得更加容易。

第 4 章介绍了如何创建 Python 工具箱，作为 Python 脚本工具的替代方案。在 Python 工具箱中，工具对话框本身是用 Python 编写的，这通常更加健壮。

第 5 章概述了与他人共享工具的策略，包括如何组织文件、处理路径以及为工具提供文档。

第 6 章介绍了使用 conda 管理包。包允许你向 Python 添加功能，而 conda 是安装和管理这些包以及 Python 环境（控制哪些包可用）的便捷方式。

第 7 章描述了除 ArcPy 之外的一些选定内置模块和第三方包的使用，这些可以极大地增强脚本的功能。这些模块和包包括 `ftplib`、`urllib`、`openpyxl`、`json`、NumPy、Pandas 和 Matplotlib。

第 8 章解释了将脚本和工具从 ArcGIS Desktop 10.*x* 迁移到 ArcGIS Pro 的关键步骤，包括使用几个实用程序来促进此过程。

第 9 章介绍了 ArcGIS API for Python，它使得使用 Python 与 Web GIS 交互成为可能。本章还介绍了使用该 API 编写和记录 Python 代码的 Jupyter Notebook。生成的笔记本也可以与他人共享。

## 1.6 关于本书中代码的说明

本书中的大部分代码是为 ArcGIS Pro 3.2 编写的，它使用 Python 3.9.18。大多数代码将在 ArcGIS Pro 的早期版本中运行，除了最近添加的功能。随着新功能添加到 ArcGIS Pro 的未来版本中，本书中的代码在可预见的未来将继续有效。然而，许多代码将无法在 ArcGIS Desktop 10.*x* 中运行。本书中的一些代码还使用了 ArcGIS API for Python 版本 2.2.0。这是随 ArcGIS Pro 3.2 安装的版本，但 ArcGIS API for Python 也可以单独安装。如果单独安装，则需要 Python 3.9、3.10 或 3.11 才能使用 ArcGIS API for Python。

本书中的代码采用了官方 Python 代码风格指南（也称为 PEP 8）的编码约定。完整的风格指南可以在 [`www.python.org/dev/peps/pep-0008/`](https://www.python.org/dev/peps/pep-0008/) 找到。虽然不是强制性的，但遵循编码准则可以提高代码的一致性和可读性。

## 1.7 使用 Python 编辑器

编写脚本和开发工具需要一个 Python 编辑器。你应该已经熟悉使用 Python 编辑器并将其配置为使用正确的环境。有关使用 Python 编辑器的详细信息在《Python Scripting for ArcGIS Pro》中介绍。

本书中的代码并非特定于某个 Python 编辑器。IDLE 随每个 Python 安装默认安装，因此本书中的大多数代码示例都使用 IDLE 作为首选的 Python 编辑器。另一个推荐的编辑器是 PyCharm，一些代码示例也使用此编辑器。你可以自由选择你偏好的 Python 编辑器。无论使用哪个编辑器进行代码示例，Python 代码对于任何 Python 编辑器都是相同的。然而，要将 Python 编辑器与本书中的代码一起使用，必须将其配置为与默认环境 `arcgispro-py3` 或克隆环境一起工作。第 6 章提供了有关使用 conda 管理环境的详细信息，但 Python 编辑器的配置在《Python Scripting for ArcGIS Pro》中介绍。

你也可以使用 ArcGIS Pro 中的 Python 窗口来编写和测试 Python 代码。但是，Python 窗口最适合运行用于测试目的的短代码片段。本书中开发的更复杂和更长的脚本需要使用专用的 Python 编辑器，例如 IDLE 或 PyCharm。

## 1.8 探索示例脚本、工具和笔记本




本节通过几个示例来说明如何使用 Python 创建脚本、工具和笔记本。这些示例来源于 Esri 和 ArcGIS 用户社区。展示这些示例的目的之一，是让你更熟悉查看他人编写的 Python 代码和开发的工具。学习编写代码和开发工具的最佳方法之一，就是研究现有的示例。现阶段你无需完全理解所有代码，但这些示例将让你对本书后续内容有一个初步的了解。

### 示例 1：地形工具

地形工具由 Esri 开发，通过提供创建替代地形表示的功能，扩展了 ArcGIS Pro 中已有的能力。这些表示包括不同类型的山体阴影表面和等高线，可以极大地增强地形数据的制图显示效果。

这些工具以工具箱中的一组工具形式提供。每个工具由一个工具对话框组成，并对应一个 Python 脚本。尽管这些脚本是用 Python 编写的，但脚本的功能可以通过与任何其他地理处理工具相同的方式进行访问。下图展示了该工具箱在 ArcGIS Pro 中的外观。

![地形制图工具箱及其包含的各个工具列表。](img/ch01_fig001.jpg)

工具前的卷轴图标表明这些工具是用 Python 编写的，也称为 Python 脚本工具。

![Python 脚本工具的卷轴图标。](img/ch01_fig002.jpg)

工具对话框看起来与 ArcGIS Pro 中常规的地理处理工具对话框相似。以“光照等高线”工具为例，该工具提供了一种分析版本的田中手绘等高线符号化方法，包括为等高线着色和改变其粗细。假设一个特定的光照方向，地形被照亮部分的等高线绘制得较亮，未被照亮部分的等高线绘制得较暗。

该工具对话框看起来与 ArcGIS Pro 中常规的“等高线”工具非常相似。

![“光照等高线”工具的对话框。](img/ch01_fig003.jpg)

“光照等高线”工具有五个参数，其中两个是可选的。必需参数包括输入栅格（即数字高程模型，或 DEM）、要使用的等高距以及输出等高线要素类。可选参数包括要使用的基础等高线和 Z 因子。该工具的结果是一个新的折线要素类，其中每条等高线被分割成多个线段，并带有新的颜色（从白到黑的灰度）和适当粗细的属性。

下图展示了运行该工具后生成的光照等高线示例，等高线叠加在常规 DEM 之上，DEM 以灰度显示，从深色（低海拔）到浅色（高海拔）。假设的光照方向来自西北，这从等高线不同的光照级别中可以看出。

![运行工具后生成的光照等高线示例。](img/ch01_fig004.jpg)

“光照等高线”工具有效地执行了一系列步骤，这些步骤可以通过运行常规地理处理工具并应用符号化来完成。其中一些步骤包括：从 DEM 创建等高线、创建默认山体阴影、转换山体阴影亮度值、将此值网格重分类为五度间隔、将重分类后的网格转换为多边形、将等高线折线与这些多边形相交，以及基于折线的新属性分配符号化。该脚本工具的目的是自动化这些步骤，并提供一个用户友好的界面。

该工具使用了一个单独的 Python 脚本，可以打开该脚本以深入了解其功能。当你在 Python 编辑器中打开该脚本时，它看起来如下图所示。

![“光照等高线”工具 Python 脚本的一部分。](img/ch01_fig005.jpg)

该图仅显示了脚本的顶部部分。滚动浏览脚本时，你会发现其中包含了在 ArcGIS Pro 中使用现有工具需要执行的等效任务。例如，确保你拥有 Spatial Analyst 扩展模块的许可；运行 `Hillshade`、`Contour`、`Reclassify` 和 `Intersect` 等地理处理工具；以及使用图层文件应用符号化。你可以使用现有工具和一些手动操作来完成这些步骤，但 Python 脚本工具将所有这些步骤集成在一个易于使用的工具对话框中。

使用 Python 脚本工具的一个优点是，你可以查看底层代码。你不仅可以从他人的代码中学习，还可以复制它并为自己工作创建一个修改版本。

详细的文档、所有源代码以及用于试验这些工具的示例数据集，可以在 ArcGIS Online 上通过搜索“Terrain Tools Sample”在 `arcgis.com` 找到。

### 示例 2：随机样本

“随机样本”工具由作者开发，将在第 3 章中更详细地讨论。该工具基于输入要素类和用户定义的要素数量创建随机样本。输出保存为新的要素类。该工具被创建为一个 Python 脚本工具。工具对话框如下图所示。

![“随机样本”工具对话框，包含三个必需参数：输入要素、输出要素和要素数量。](img/ch01_fig006.jpg)

该工具提供了 ArcGIS Pro 中不可用的功能。一些在线资源，如 Stack Exchange (`https://stackexchange.com`) 和 Esri Support (`https://support.esri.com`)，提供了各种从要素类中随机选择要素的代码解决方案，但使用这些解决方案需要相当的编码技能。通过开发 Python 脚本工具，脚本变得更加用户友好。作为 Python 开发人员，你可以编写此类脚本，开发并测试 Python 脚本工具，然后将该工具提供给其他用户，这些用户无需学习 Python 即可使用该工具。

该工具的 Python 脚本如下图所示。

![“随机样本”工具的 Python 脚本。](img/ch01_fig007.jpg)

该工具的代码在第 3 章中有详细解释，包括开发和测试工具对话框的步骤。共享此类工具的策略在第 5 章中介绍。读完本书，你将能够开发像这个 Python 脚本工具这样的工具。

### 示例 3：3D 围栏工具箱

“3D 围栏”工具箱由 Esri 的应用原型实验室开发。该工具箱使得基于具有 Z 维度字段和至少一个值字段的点数据创建 3D 围栏图成为可能。该工具的一个应用示例是使用溢油后海水中石油测量的采样点。每个采样点不仅具有 x,y 坐标，还具有 Z 维度（深度）和测量值（石油浓度）。

该工具创建 3D 数据的垂直子集——即一个切片——并将此子集转换到 2D 平面上。感兴趣的值（例如，石油浓度）使用经验贝叶斯克里金法（EBK）进行插值。结果作为点被转换回原始坐标空间，形成一个“围栏”。这种转换允许更仔细地检查 3D 数据，而使用原始测量点云则更难做到这一点。

该工具相对复杂，但它也是完全用 Python 编写的。该工具在 Python 工具箱中以两个版本提供，如下图所示。

![包含两个独立工具的“3D 围栏”Python 工具箱。](img/ch01_fig008.jpg)



关于 Python 脚本工具和 Python 工具箱的详细内容分别在第 3 章和第 4 章中介绍。现阶段，只需了解在这两种情况下，所有代码均使用 Python 编写，且工具对话框的外观与 ArcGIS Pro 中的常规地理处理工具完全相同。

该工具对话框提供了大量用于输入、输出和分析设置的选项，反映了插值操作相对复杂的特性。与常规地理处理工具一样，部分参数设有建议的默认值。

![基于要素的栅栏工具对话框。](img/ch01_fig009.jpg)

该工具的一些关键参数包括：具有 Z 维度的输入点要素及用于测量目标值的字段、插值设置，以及用于创建栅栏的现有二维线性要素。

输出结果为三维点要素类。以下示例（由工具作者提供）展示了在 ArcGIS Pro 场景中运行基于要素的栅栏工具的结果，其中用于插值的原始点显示为红色，生成的三维栅栏则以颜色渐变表示。

![运行基于要素的栅栏工具后生成的栅栏示例。](img/ch01_fig010.jpg)

与预期相符，这些工具关联的 Python 代码相对较长且复杂。整个代码超过 1000 行，不过脚本中也包含了注释、说明和空行以方便阅读。

![三维栅栏 Python 工具箱的部分 Python 代码。](img/ch01_fig011.jpg)

尽管代码初看复杂，但您可能已识别出一些现有工具，例如`Copy Features`、`Add Field`和`Empirical Bayesian Kriging`。整个工作流程十分精细，若在 ArcGIS Pro 中逐步手动完成将相当繁琐。开发如此复杂的工具需要高级编码技能和大量时间投入。然而，一旦创建完成，该工具便可重复使用，并可与其他用户共享。

该工具的所有文档和源代码均可在 ArcGIS Online 的`arcgis.com`上通过搜索`3D Fences`找到。

### 示例 4：用于野火分析的 Notebook

如前面的示例所示，Python 和 ArcPy 使得扩展 ArcGIS Pro 的功能成为可能。以下示例使用 ArcGIS API for Python 来操作 Web GIS。该示例是 ArcGIS API for Python 文档中提供的示例 notebook 之一。这个特定的 notebook 展示了对 2017 年加利福尼亚州托马斯大火的分析。图中显示了该 notebook 的顶部部分，作为在线文档的一部分。

![作为 ArcGIS API for Python 在线文档一部分的加利福尼亚野火分析示例 notebook。](img/ch01_fig012.jpg)

Notebook 将 Python 代码与文本、图形和其他元素结合在一起。当您运行部分代码时，结果会交互式更新。与更传统的 Python 编辑器相比，notebook 提供了一种不同的 Python 代码工作界面，它不会生成一个具有熟悉工具对话框界面的 ArcGIS Pro 工具。相反，用户直接与代码交互，并在 notebook 内显示结果。

Notebook 可以直接在 ArcGIS Pro 中打开。图中显示了在 ArcGIS Pro 中打开的同一个 notebook。

![在 ArcGIS Pro 中打开的示例 notebook。](img/ch01_fig013.jpg)

用户可以检查代码、更新数据集或分析参数，然后运行代码以在 notebook 内查看更新后的结果。以下示例展示了野火前后影像的并排对比。用户可以输入一个新地址进行地理编码，运行代码，然后查看更新后的影像。

![示例 notebook 中包含影像并排对比的部分。](img/ch01_fig014.jpg)

您还可以使用 ArcGIS API for Python 执行多种类型的分析，类似于 ArcGIS Pro 中的地理处理工具。图中展示了使用地图代数计算归一化烧伤比以确定火灾影响的示例，该分析使用了火灾前后的影像。

![示例 notebook 中使用地图代数的 Python 代码部分。](img/ch01_fig015.jpg)

结果经过符号化处理后被添加到 notebook 中的地图显示中。地图在背景卫星图像上显示了烧毁区域（红色）。

![示例 notebook 中用于创建结果地图显示的 Python 代码部分。](img/ch01_fig016.jpg)

该 notebook 可以在[`developers.arcgis.com/python/samples/`](https://developers.arcgis.com/python/samples/)的示例 notebook 中通过搜索`Thomas Fire`找到。

尽管 notebook 没有地理处理工具那种熟悉的界面，但它提供了一种更交互式的方式来处理代码和结果。Notebook 可以与他人共享，并托管在 ArcGIS Enterprise 门户中。使用 notebook 使得记录和共享工作流程变得更加容易。使用 ArcGIS API for Python 创建 notebook 的详细内容在第 9 章中介绍。

这些示例对您有益，因为它们揭示了您最初为何要开发这些工具和 notebook。也许您使用 ArcGIS Pro 已有一段时间，并疑惑为何没有针对某项特定任务的工具。或者您已建立了一个需要许多重复任务的工作流程，正在寻找一种方法来自动化这些步骤。又或者您希望记录您的工作流程，并不仅共享代码，还共享数据和结果。拥有开发特定脚本、工具或 notebook 的强烈动机，将使您在着手提升 Python 技能时更加顺利。

一旦您学会了如何使用 Python 开发脚本、工具和 notebook，您会发现继续学习 Python 脚本的最佳方式之一是研究他人编写的现有代码。使用示例代码也可以加速创建您自己的脚本、工具和 notebook 的过程。

## 需要记住的要点

*   ArcGIS Pro 支持使用脚本来自动化工作流程。Python 是用于 ArcGIS Pro 的首选脚本语言。ArcGIS Pro 拥有庞大的用户社区，并且越来越多的第三方 Python 包可供使用，以提供额外的功能。

*   本书侧重于更高级的脚本技术以及用于共享的脚本、工具和 notebook 的开发。所涵盖的主题需要具备为 ArcGIS 编写 Python 脚本的丰富先前经验。Python 和 ArcPy 的基础知识，包括设置 Python 编辑器和使用 ArcPy 编写用于数据处理的基本脚本，在《Python Scripting for ArcGIS Pro》一书中有介绍。

*   ArcGIS Pro 使用 Python 3，而 ArcGIS Desktop 10.*x*使用 Python 2。本书侧重于 ArcGIS Pro 和 Python 3 的使用，但将脚本和工具从 ArcGIS Desktop 10.*x*迁移到 ArcGIS Pro 的内容在第 8 章中介绍。

*   除了使用 ArcPy 为 ArcGIS Pro 编写脚本和开发工具外，本书还介绍了使用 ArcGIS API for Python 操作 Web GIS。这包括使用 notebook，它提供了一种交互式的方式来处理 Python 代码、地理空间数据集和分析结果。使用 notebook 使得记录和共享工作流程变得更加容易。

*   继续学习 Python 脚本的最佳方式之一是研究他人发布的作品。有许多已发布的示例，展示了使用 ArcPy 为 ArcGIS Pro 开发的 Python 脚本和工具，以及使用 ArcGIS API for Python 为 Web GIS 开发的示例 notebook。

## 关键术语

*   <dfn class="calibre18">向后移植</dfn>

*   <dfn class="calibre18">向后兼容性</dfn>

*   <dfn class="calibre18">conda</dfn>




*   环境
*   Jupyter Notebook
*   笔记本
*   Python 编辑器
*   Python 脚本工具
*   Python 工具箱
*   脚本
*   脚本语言
*   Web GIS

## 复习问题

*   ArcGIS Pro 使用哪个版本的 Python？
*   使用 Python 为 ArcGIS Pro 开发脚本和工具的主要目标是什么？
*   推荐使用哪些 Python 编辑器来为 ArcGIS Pro 编写脚本和开发工具？
*   ArcGIS Pro 的 Python 工具和笔记本之间有哪些异同点？
*   ArcPy 和 ArcGIS API for Python 之间有哪些异同点？
*   讨论本章介绍的一个示例，并解释它如何增加了 ArcGIS Pro 中不可用的功能。

# 第 2 章 创建 Python 函数和类

## 2.1 简介

本章描述如何在 Python 中创建自定义函数，这些函数可以从同一脚本的其他部分或从另一个脚本中调用。函数被组织成模块，而模块可以组织成一个 Python 包。ArcPy 本身就是一个组织成包的模块集合。通过创建自定义函数，你可以将代码组织成逻辑部分，并重用经常需要的过程。本章还描述了如何在 Python 中创建自定义类，这使得将函数和变量分组变得更加容易。

自定义函数和类对于编写更长、更复杂的脚本非常重要。它们允许你更好地组织代码，并重用重要的元素。对函数和类的良好理解也很重要，因为它们在本书的其他章节中经常使用。许多其他人发布的示例脚本和工具都包含自定义函数和类。

## 2.2 函数和模块

在深入创建自定义函数和模块之前，有必要快速回顾一下函数和模块。<dfn id="PythonAdv-2.xhtml_function" class="calibre18">函数</dfn>是执行特定任务的代码块。Python 包含许多内置函数，例如 `help()`、`int()`、`print()` 和 `str()`。大多数函数需要一个或多个<dfn id="PythonAdv-2.xhtml_argument" class="calibre18">参数</dfn>，它们作为函数的输入。

使用函数被称为<dfn id="PythonAdv-2.xhtml_call" class="calibre18">调用</dfn>函数。当你调用一个函数时，你需要为它提供参数。考虑 `print()` 函数：

```
name = "Paul"
print(name)
```

结果是

```
Paul
```

在这个例子中，`print()` 函数的参数是一个名为 `name` 的变量，该变量的值为 `Paul`。`print()` 函数将该值输出到控制台。

函数的一般语法是

```
<function>(<arguments>)
```

在此语法中，`<function>` 代表函数的名称，后跟括号中的函数参数。函数参数也称为<dfn id="PythonAdv-2.xhtml_parameter" class="calibre18">形参</dfn>，这两个术语经常互换使用。

Python 有几十个内置函数。有关内置函数的完整列表，请参阅 [`docs.python.org/3/library/functions.html`](https://docs.python.org/3/library/functions.html)。在典型的 Python 脚本中，你将使用几个内置函数。

你也可以从其他模块导入额外的功能。一个<dfn id="PythonAdv-2.xhtml_module" class="calibre18">模块</dfn>就像一个可以导入到 Python 中以扩展其功能的扩展。通常，一个模块由几个专门的函数组成。模块使用一个名为 `import` 的特殊语句导入。import 语句的一般语法是

```
import <module>
```

一旦你在脚本中导入了一个模块，该模块中的所有函数都可以在该脚本中使用。以 `random` 模块为例。你可以导入此模块来访问多个函数。以下代码使用 `random` 模块的 `randrange()` 函数生成一个 1 到 99 之间的随机数。

```
import random
random_number = random.randrange(1, 100)
print(random_number)
```

生成随机数的代码已经编写好，并与 Python 用户社区共享。任何需要它的人都可以自由使用此代码。`random` 模块包含多个函数，其中许多函数密切相关。每当你的脚本需要一个随机数时，你不必自己编写代码。你可以导入 `random` 模块并使用其任何函数。

使用最广泛的模块之一是 `os` 模块，它包含几个与操作系统相关的函数。例如，`os.mkdir()` 函数在当前工作目录中创建一个新文件夹，如下所示：

```
import os
os.mkdir("test")
```

使用非内置函数的模块中的函数的一般语法如下：

```
import <module>
<module>.<function>(<arguments>)
```

换句话说，你必须首先使用 `import <module>` 导入模块，然后在调用函数时使用 `<module>.<function>(<arguments>)` 引用该模块。

在为 ArcGIS Pro 编写脚本时，你可以使用 ArcPy 包在脚本中访问 ArcGIS Pro 的功能。ArcPy 被称为<dfn id="PythonAdv-2.xhtml_package" class="calibre18">包</dfn>，因为它由多个模块、函数和类组成，但要使用 ArcPy，你只需像导入模块一样导入它即可。这就是为什么大多数地理处理脚本都以如下方式开始：

```
import arcpy
```

一旦你导入了 ArcPy，你就可以使用它的众多函数之一。例如，`arcpy.Exists()` 函数确定数据集是否存在，并返回布尔值 `True` 或 `False`。以下代码确定 shapefile 是否存在：

```
import arcpy
print(arcpy.Exists("C:/Data/streams.shp"))
```

此代码遵循常规的 Python 语法 `<module>.<function>(<arguments>)`，其中 `arcpy` 是模块，`Exists()` 是函数，即使 ArcPy 在技术上被认为是一个包。

ArcPy 包括多个模块，包括数据访问模块 `arcpy.da`。此模块用于描述数据、执行编辑任务和遵循数据库工作流。`da.Describe()` 函数确定数据集的类型以及数据集的多个属性。例如，以下代码确定 shapefile 的几何形状类型：

```
import arcpy
desc = arcpy.da.Describe("C:/Data/streams.shp")
print(desc["shapeType"])
```

对于折线 shapefile，结果是 `Polyline`。

使用 ArcPy 模块函数的一般语法是

```
arcpy.<module>.<function>(<arguments>)
```

在前面的示例代码中，`Describe()` 是 `arcpy.da` 模块的一个函数。

在引用函数时，重要的是要引用它所属的模块。例如，ArcPy 还包含一个 `Describe()` 函数。因此，`arcpy.Describe()` 和 `arcpy.da.Describe()` 都是有效的函数，但它们的工作方式不同。

既然你已经回顾了函数和模块的使用，下一节将介绍如何创建你自己的自定义函数。

## 2.3 创建函数




除了使用现有函数外，你还可以创建自己的<dfn id="PythonAdv-2.xhtml_custom_function" class="calibre18">自定义函数</dfn>，这些函数可以在同一脚本内或其他脚本中被调用。一旦编写了自己的函数，你就可以在需要时重复使用它们。这种能力使代码更高效，因为你无需为同一任务反复编写代码。

Python 函数使用`def`关键字定义。`def`语句包含函数名称，后跟括号中的任何参数。`def`语句的语法是

```
def <functionname>(<arguments>):
```

语句末尾有一个冒号，`def`语句之后的代码与任何代码块一样进行缩进。这个缩进的代码块就是<dfn id="PythonAdv-2.xhtml_function_definition" class="calibre18">函数定义</dfn>。

例如，考虑以下脚本`helloworld.py`：

```
def printmessage():
    print("Hello world")
```

在这个例子中，函数`printmessage()`没有参数，但许多函数使用参数来传递值。在同一脚本的其他地方，你可以直接调用此函数，如下所示：

```
printmessage()
```

完整的脚本如下：

```
def printmessage():
    print("Hello world")
printmessage()
```

当脚本运行时，函数定义不会被执行。换句话说，以`def`开头的代码行及其后的代码块不会执行任何操作。在第三行代码中，函数被调用，然后执行。脚本的结果是

```
Hello world
```

这是一个简单的例子，但它说明了自定义函数的基本结构。通常，函数更为复杂。考虑以下示例：你想创建一个表或要素类中所有字段名称的列表。ArcPy 没有执行此操作的函数。但是，`ListFields()`函数允许你创建表中字段的列表，然后你可以使用`for`循环遍历列表中的项目以获取字段名称。名称列表可以存储在列表对象中。代码如下：

```
import arcpy
arcpy.env.workspace = "C:/Data"
fields = arcpy.ListFields("streams.shp")
namelist = []
for field in fields:
    namelist.append(field.name)
```

现在，假设你预计会经常使用这些代码行——在同一脚本或其他脚本中。你可以简单地复制这些代码行，将它们粘贴到需要的地方，并进行任何必要的更改。例如，你需要将参数`"streams.shp"`替换为感兴趣的要素类或表。

你可以定义一个自定义函数来执行相同的步骤，而不是复制和粘贴整个代码。首先，你必须给函数一个名称——例如，`listfieldnames()`。以下代码定义了该函数：

```
def listfieldnames():
```

现在你可以通过名称从脚本的其他地方调用该函数。在这个例子中，调用函数时，你想<dfn id="PythonAdv-2.xhtml_pass" class="calibre18">传递</dfn>一个值给函数——即表或要素类的名称。为了实现这一点，函数必须包含一个参数来接收这些值。该参数必须包含在函数的定义中，如下所示：

```
def listfieldnames(table):
```

`def`语句之后是一个缩进的代码块，其中包含函数执行的操作。这个代码块与之前的代码行相同，但现在要素类的<dfn id="PythonAdv-2.xhtml_hard-coded" class="calibre18">硬编码</dfn>值被函数的参数替换，如下所示：

```
def listfieldnames(table):
    fields = arcpy.ListFields(table)
    namelist = []
    for field in fields:
        namelist.append(field.name)
```

注意函数中没有留下任何硬编码的值。缺乏硬编码是自定义函数的典型特征，因为你希望函数可以在其他脚本中重用。

最后需要的是函数将值传递回去的方式，也称为<dfn id="PythonAdv-2.xhtml_returning" class="calibre18">返回</dfn>值。返回值确保函数不仅创建名称列表，还返回该列表，以便任何调用该函数的代码都可以使用它。这通过使用`return`语句来实现。函数的完整描述如下：

```
def listfieldnames(table):
    fields = arcpy.ListFields(table)
    namelist = []
    for field in fields:
        namelist.append(field.name)
    return namelist
```

一旦定义了函数，就可以直接从同一脚本中调用它，如下所示：

```
fieldnames = listfieldnames("C:/Data/hospitals.shp")
```

运行代码会使用先前定义的函数返回表或要素类中字段名称的列表。注意，新函数`listfieldnames()`可以直接调用，因为它在同一脚本中定义。

一个重要的方面是函数定义相对于调用该函数的代码的位置。自定义函数只能在定义之后才能被调用。正确的代码组织如下：

```
import arcpy
arcpy.env.workspace = "C:/Data"
def listfieldnames(table):
    fields = arcpy.ListFields(table)
    namelist = []
    for field in fields:
        namelist.append(field.name)
    return namelist
fieldnames = listfieldnames("hospitals.shp")
print(fieldnames)
```

如果在函数定义之前调用该函数，将返回以下错误：

```
NameError: name 'listfieldnames' is not defined
```

因此，包含多个函数的复杂脚本通常以定义多个函数（和类）开始，然后在脚本后面调用这些函数。

此外，通常会在定义函数的代码块周围添加空行以提高可读性，如图所示。

![IDLE 中名为 functions.py 的脚本窗口，其中包含与文本中相同的代码，但在函数前后有空行。](img/ch02_fig001.jpg)

示例函数使用一个名为`table`的参数，这使得可以向函数传递一个值。一个函数可以使用多个参数，并且参数可以设置为可选。参数应按顺序排列，先列出必需的参数，然后是可选的参数。通过指定默认值使参数可选。

自定义函数可用于许多其他任务，包括处理几何对象。接下来，将解释一个示例脚本，然后将其转换为自定义函数。该示例脚本计算表示河段的每个折线要素的弯曲度指数。在此上下文中，弯曲度定义为表示河段的折线长度除以折线第一个和最后一个顶点之间的直线距离。相对笔直的河段弯曲度指数接近 1，而蜿蜒的河段具有更高的值，最高可达 1.5 或 2。该计算可以通过使用`Polyline`对象的属性来完成——即`length`、`firstPoint`和`lastPoint`。打印要素类中每个折线要素弯曲度指数的脚本如下：

```
import arcpy
import math
arcpy.env.workspace = "C:/Data/Hydro.gdb"
fc = "streams"
with arcpy.da.SearchCursor(fc, ["OID@", "SHAPE@"]) as cursor:
    for row in cursor:
        oid = row[0]
        shape = row[1]
        channel = shape.length
        deltaX = shape.firstPoint.X - shape.lastPoint.X
        deltaY = shape.firstPoint.Y - shape.lastPoint.Y
        valley = math.sqrt(pow(deltaX, 2) + pow(deltaY, 2))
        si = round(channel / valley, 3)
        print(f"Stream ID {oid} has a sinuosity index of {si}")
```



首先简要说明一下脚本的工作原理。脚本使用搜索游标获取每条折线的唯一标识符和几何对象。几何对象的`length`属性代表折线的长度。通过几何对象的`firstPoint`和`lastPoint`属性（它们返回一个`Point`对象）计算折线首尾顶点之间的直线距离。利用这些顶点的 x,y 坐标，根据勾股定理计算距离。将两个距离相除得到弯曲度指数，为便于显示，数值会四舍五入到三位小数。

请看下图所示的河网。

![以蜿蜒折线表示的河网。](img/ch12_fig002.jpg)

脚本的输出结果是打印每条河段的弯曲度指数。

![17 条折线的弯曲度指数打印结果。](img/ch12_fig003.jpg)

弯曲度指数的计算需要几行代码，这些代码在其他地方也可能有用，因此适合封装成自定义函数。该自定义函数接收一个几何对象并返回弯曲度指数。使用自定义函数的脚本如下：

```python
import arcpy
import math
arcpy.env.workspace = "C:/Data/Hydro.gdb"
fc = "streams"
def sinuosity(shape):
    channel = shape.length
    deltaX = shape.firstPoint.X - shape.lastPoint.X
    deltaY = shape.firstPoint.Y - shape.lastPoint.Y
    valley = math.sqrt(pow(deltaX, 2) + pow(deltaY, 2))
    return channel / valley
with arcpy.da.SearchCursor(fc, ["OID@", "SHAPE@"]) as cursor:
    for row in cursor:
        oid = row[0]
        shape = row[1]
        si = round(sinuosity(shape), 3)
        print(f"Stream ID {oid} has a sinuosity index of {si}")
```

这个自定义函数名为`sinuosity()`，其唯一参数是一个名为`shape`的几何对象。调用函数时，将几何对象传递给函数，函数返回弯曲度指数值。

脚本使用`round()`函数将浮点数四舍五入到指定的小数位数。这种舍入方式的唯一问题是会去掉末尾的零——例如，1.300 会被打印为 1.3。另一种方法是使用格式代码来自定义打印格式。脚本最后两行使用格式代码的代码如下：

```python
si = sinuosity(shape)
print(f"Stream ID {oid} has a sinuosity index of {si:.3f}")
```

格式代码`.3f`表示输出格式为带三位小数的浮点数。这种格式化也包含四舍五入——例如，数字 1.4567 会被格式化为 1.457。

同样，通常会在定义函数的代码块前后添加空行以提高可读性。

![IDLE 脚本窗口中名为 sinuosity.py 的脚本，代码与文中相同，但函数前后有空行。](img/ch02_fig004.jpg)

创建函数有以下几个好处：

*   如果一个任务需要多次执行，创建函数可以减少你需要编写和管理的代码量。执行任务的实际代码只需编写一次作为函数；之后，你可以根据需要调用这个自定义函数。

*   创建函数可以减少多次迭代造成的代码混乱。例如，如果你想为工作空间列表中所有地理数据库的所有要素类创建字段名列表，这将很快形成一个相对复杂的嵌套`for`循环集合。使用函数来创建字段名列表可以移除其中一个`for`循环，并将其放在单独的代码块中。

*   复杂任务可以分解为更小的步骤。通过将每个步骤定义为函数，复杂任务看起来就不那么复杂了。定义良好的函数是组织较长脚本的好方法。

自定义函数不仅可以直接从同一脚本中调用，也可以从其他脚本中调用，下一节将讨论这一点。

## 2.4 从其他脚本调用函数

一旦在脚本中创建了函数，就可以通过导入包含该函数的脚本从另一个脚本中调用它们。对于相对复杂的函数，值得考虑将它们制作成单独的脚本，特别是如果它们需要定期使用。函数不再是脚本内定义的一部分，而是成为单独脚本的一部分，可以从其他脚本中调用。

回顾之前的`helloworld.py`脚本示例：

```python
def printmessage():
    print("Hello world")
```

可以通过导入`helloworld.py`脚本从另一个脚本调用`printmessage()`函数。例如，脚本`print.py`如下导入该脚本：

```python
import helloworld
helloworld.printmessage()
```

脚本`print.py`将`helloworld.py`脚本作为模块`helloworld`导入。模块名称等于脚本名称减去`.py`扩展名。函数使用常规的函数调用语法调用——即`<模块>.<函数>`。

在示例脚本中，`helloworld`模块被导入到`print.py`脚本中。`import`语句使 Python 查找名为`helloworld.py`的文件。`import`语句中不能使用路径，因此了解 Python 在哪里查找模块非常重要。

Python 查找模块的第一个位置是当前文件夹，即`print.py`脚本所在的文件夹。可以使用以下代码获取当前文件夹，其中`sys.path`是系统路径列表：

```python
import sys
print(sys.path[0])
```

也可以使用`os`模块获取当前文件夹，如下所示：

```python
import os
print(os.getcwd())
```

接下来，Python 会查看在安装 Python 本身或后续配置期间设置的所有其他系统路径。这些路径包含在名为`PYTHONPATH`的环境变量中。注意，这不是地理处理环境设置，而是 Python 环境的变量。要查看这些路径的完整列表，请使用以下代码：

```python
import sys
for path in sys.path:
    print(path)
```

`sys.path`函数返回一个路径列表，迭代使打印输出更易于阅读。在典型场景中，列表将包含如图所示的路径。

![Python 系统路径列表。](img/ch02_fig005.jpg)

<details id="1"><summary>描述</summary>

IDLE 中的交互式解释器，打印出路径列表，以`C:/Testing`开头，后跟几个以`C:\Program Files\ArcGIS\Pro`开头的路径。</details>

列表中的第一个元素是当前脚本的路径（即`C:\Scripts`），通过`sys.path[0]`返回。其余路径会根据 ArcGIS 的安装方式和所使用的环境而有所不同。在路径列表中，你会注意到两种类型（除了当前文件夹）。首先是与 ArcGIS Pro 核心安装相关的路径——即`\ArcGIS\Pro\bin`、`\ArcGIS\Pro\Resources\ArcPy`和`\ArcGIS\Pro\Resources\ArcToolbox\Scripts`。这些路径使得诸如`import arcpy`之类的操作成为可能。其次是与所使用的特定 Python 环境相关的路径——在本例中是默认环境`arcgispro-py3`。这是 Python 本身及其所有附加包的安装位置。如果你使用不同的环境，路径列表将具有相同的结构，但`arcgispro-py3`将被该环境的名称和位置所取代。

如果你想导入的模块（即脚本）在不同的文件夹中——即不在脚本的当前文件夹中，也不在`sys.path`中的任何文件夹中——该怎么办？你有两个选择，如下所示：

**选项 1：** 使用代码追加路径。



你可以临时将路径添加到脚本中。例如，如果要调用的脚本位于文件夹 `C:\Myscripts` 中，可以在调用函数前使用以下代码：

```python
import sys
sys.path.append("C:/Myscripts")
```

`sys.path.append()` 语句是一个临时解决方案，以便脚本可以在当前会话中调用另一个脚本中的函数。

**选项 2：** 使用路径配置（`.pth`）文件。

你可以通过将路径配置文件添加到已经是 `sys.path` 一部分的文件夹中，来访问不同文件夹中的模块。通常使用 `site-packages` 文件夹——例如，`C:\Program Files\ArcGIS\Pro\bin\Python\envs\arcgispro-py3\Lib\site-packages`。路径配置文件具有 `.pth` 扩展名，并包含将被追加到 `sys.path` 的路径。可以使用基本文本编辑器创建此文件。作为 ArcGIS Pro 安装的一部分，一个名为 `ArcGISPro.pth` 的路径配置文件被放置在 Python 的 `site-packages` 文件夹中。该文件本身看起来如图中的示例。

![ArcGISPro.pth 文件。](img/ch12_fig006.jpg)

<details id="2"><summary>描述</summary>

在记事本中打开的 `ArcGISPro.pth` 文件，显示了各种 `import os` 和 `import sys` 语句，后跟几个路径，包括 `C:\Program Files\ArcGIS\Pro\bin`。
</details>

路径配置文件使位于特定文件夹中的所有模块都可用。你不应该对这个默认的 `.pth` 文件进行任何更改。如果你经常处理位于不同文件夹中的脚本，可以自己创建一个 `.pth` 文件。例如，如果要导入的模块位于文件夹 `C:\Myscripts` 中，你可以创建一个 `.pth` 文件并将其放置在 Python 的 `site-packages` 文件夹中。一个复杂情况是，默认环境 `arcgispro-py3` 无法修改，因此任何额外的 `.pth` 文件都不会被识别。此选项仅在使用克隆环境时可用。因此，对于许多典型用户来说，在脚本本身内添加路径更方便。

重新审视前面计算折线弯曲度指数的示例，以说明如何从其他脚本调用自定义函数。包含自定义函数的脚本名为 `rivers.py`，内容如下：

```python
import math
def sinuosity(shape):
    channel = shape.length
    deltaX = shape.firstPoint.X - shape.lastPoint.X
    deltaY = shape.firstPoint.Y - shape.lastPoint.Y
    valley = math.sqrt(pow(deltaX, 2) + pow(deltaY, 2))
    return channel / valley
```

此脚本必须导入 `math` 模块，因为它在脚本中使用。不需要导入 ArcPy，因为那是在另一个脚本中完成的，该脚本使用搜索游标创建几何对象。请注意，`rivers.py` 脚本不包含任何硬编码。这种缺乏硬编码的情况对于自定义函数来说很典型，因为你希望代码可重用且无需修改。

调用自定义函数的脚本名为 `river_calculations.py`，内容如下：

```python
import arcpy
import rivers
arcpy.env.workspace = "C:/Data/Hydro.gdb"
fc = "streams"
with arcpy.da.SearchCursor(fc, ["OID@", "SHAPE@"]) as cursor:
    for row in cursor:
        oid = row[0]
        shape = row[1]
        si = round(rivers.sinuosity(shape), 3)
        print(f"Stream ID {oid} has a sinuosity index of {si}")
```

该脚本必须导入 ArcPy 以使用搜索游标创建几何对象。它还必须使用 `import rivers` 将 `rivers.py` 脚本作为模块导入。导入模块使自定义函数在当前脚本中可用。调用自定义函数时，必须包含模块——即 `rivers.sinuosity()` 而不仅仅是 `sinuosity()`。

通过将自定义函数编写在单独的脚本中，你创建了一个可被其他脚本使用的模块，这显著提高了代码的可用性。

## 2.5 将代码组织成模块

通过创建定义自定义函数的脚本，你正在将脚本用作模块。事实上，所有 Python 脚本文件都是模块。这就是为什么你可以通过首先导入脚本（模块），然后使用诸如 `<module>.<function>` 的语句来调用函数。回顾示例：

```python
import random
random_number = random.randrange(1, 100)
print(random_number)
```

`random` 模块由 `random.py` 文件组成，位于 Python 自动识别的文件夹之一——即 `C:\Program Files\ArcGIS\Pro\bin\Python\envs\arcgispro-py3\Lib`。`random.py` 脚本（模块）包含多个函数，包括 `randrange()`。

上一节中的 `rivers.py` 脚本是另一个例子。使用 `import rivers` 导入模块后，可以使用 `rivers.sinuosity()` 调用自定义函数。尽管示例代码仅使用了一个函数，但它可以轻松扩展以包含其他与河流相关的函数。

这种方法使得在脚本中创建函数并从另一个脚本调用它们变得容易。然而，它也引入了一个复杂情况：如何区分脚本自身运行和从另一个脚本调用它？需要一种提供脚本执行控制的结构。如果脚本自身运行，则执行函数。如果模块被导入到另一个脚本中，则函数不会执行，直到被显式调用。

考虑示例 `hello.py` 脚本，其中包含一个函数以及确保函数工作的测试代码：

```python
def printmessage():
    print("Hello world")
printmessage()
```

这种类型的测试是合理的，因为当你单独运行脚本时，它确认了函数可以工作。如果没有最后的 `print` 消息，你将无法看到函数是否正常工作。但是，当你导入此模块以使用函数时，如下所示：

```python
import hello
```

测试代码会立即运行并打印消息：

```
"Hello world"
```

当你将脚本文件作为模块导入时，你不希望测试代码自动运行，而只在调用特定函数时运行。你需要能够区分脚本自身运行和将其作为模块导入到另一个脚本中。这就是变量 `__name__` 的用武之地（两边各有两个下划线）。对于任何脚本，此变量的值为 `"__main__"`。当脚本作为模块导入时，该变量被设置为模块的名称。在包含函数的脚本中使用 `if` 语句可以区分脚本和模块，如下所示：

```python
def printmessage():
    print("Hello world")
if __name__ == "__main__":
   printmessage()
```

在这种情况下，模块的测试（即 `printmessage()`）仅在脚本自身运行时运行。如果你将模块导入到另一个脚本中，除非调用函数，否则不会运行任何代码。

这种结构不仅限于测试。在一些地理处理脚本中，几乎整个脚本由一个或多个函数组成，只有最后几行代码在脚本确实自身运行时调用函数。结构如下：

```python
import arcpy
<根据需要导入其他模块>
def mycooltool(<参数>):
    <代码行>
    ...
if __name__ == "__main__":
    mycooltool(<参数>)
```

这种结构提供了对运行脚本的控制，并使得以两种方式使用同一脚本成为可能——自身运行或从另一个脚本调用。

考虑第 1 章讨论的 Illuminated Contours 工具相关的脚本。该脚本首先导入几个模块，然后是一个名为 `illuminatedContours()` 的函数。

![IDLE 中的脚本窗口，显示 IllumContours.py 脚本，包括一个名为 illuminatedContours 的自定义函数。](img/ch02_fig007.jpg)

整个脚本实际上被编写为一个函数，而脚本的最后几行调用该函数，如图所示。



![IllumContours.py 脚本结尾。](img/ch02_fig008.jpg)

<details id="3"><summary>描述</summary>

IllumContours.py 脚本的底部部分，包含语句 `if __name__ == '__main__'`，其后是调用 `illuminatedContours` 函数的代码。</details>

`if __name__ == "__main__":` 之后的代码块仅在脚本独立运行时执行。该脚本通常在 ArcGIS Pro 中运行 Illuminated Contours 工具时运行。在 ArcGIS Pro 中运行该脚本不被视为从另一个脚本调用，因为该脚本不是作为模块导入的，而是通过在 ArcGIS Pro 中运行工具来调用的。因此，该代码块会运行。代码使用 `arcpy.GetParameterAsText()` 函数从工具接收参数，第 3 章将对此进行更详细的解释。最后一行代码是调用 `illuminatedContours()` 函数以执行任务。

这种结构的好处是该函数可以用于其他方式。例如，你可以编写一个脚本，将 `IllumContours.py` 脚本作为模块导入，然后调用 `illuminatedContours()` 函数，而无需对脚本进行任何更改或使用工具对话框。

许多包含自定义函数的脚本仅起辅助作用，通常不会独立运行。再次考虑计算折线蜿蜒指数的 `rivers.py` 脚本：

```python
import math
def sinuosity(shape):
    channel = shape.length
    deltaX = shape.firstPoint.X - shape.lastPoint.X
    deltaY = shape.firstPoint.Y - shape.lastPoint.Y
    valley = math.sqrt(pow(deltaX, 2) + pow(deltaY, 2))
    return channel / valley
```

如果没有折线作为输入，脚本就没有什么可计算的。运行脚本不会产生错误，但也不会执行任何操作，因为函数从未被调用。为了明确说明脚本需要特定的输入（这些输入不是脚本的一部分），可以将以下代码添加到脚本中：

```python
if __name__ == "__main__":
    print("This script requires geometry objects as inputs.")
```

在这种情况下，当脚本独立运行时，会打印消息，并且清楚地表明脚本在没有特定输入的情况下不会执行任何计算。

## 2.6 创建类

在前面的章节中，你已经了解了如何创建自己的自定义函数并将代码组织成模块。这种方法大大提高了代码的可重用性，因为你可以编写一段代码，并通过在同一脚本内或从另一个脚本调用它来多次使用它。然而，这些函数和模块有其局限性。主要局限性在于函数不像变量那样存储信息。每次函数运行时，它都是从头开始。

在某些情况下，函数和变量密切相关。例如，考虑一个具有多个属性的土地地块，例如土地用途、总评估价值和总面积。该地块还可能有与之相关的程序，例如如何根据土地用途和总评估价值估算财产税。这些函数需要属性的值。这些值可以作为变量传递给函数。如果函数必须更改变量怎么办？这些值可以由函数返回。然而，变量的传递和返回可能会变得繁琐。

更好的解决方案是使用 <dfn id="PythonAdv-2.xhtml_class" class="calibre18">类</dfn>。类提供了一种将密切相关函数和变量分组的方式，以便它们可以相互交互。类还使得处理同一类型的多个 <dfn id="PythonAdv-2.xhtml_object" class="calibre18">对象</dfn> 成为可能。例如，每个土地地块可能具有相同的属性。将与一种数据类型相关的函数和变量分组在一起的概念是 <dfn id="PythonAdv-2.xhtml_oop" class="calibre18">面向对象编程</dfn> (OOP) 的一个重要方面。类是这些相关函数和变量的容器。类使得可以创建由这些函数和变量定义的对象。作为类一部分的函数称为 <dfn id="PythonAdv-2.xhtml_method" class="calibre18">方法</dfn>，作为类一部分的变量称为 <dfn id="PythonAdv-2.xhtml_property" class="calibre18">属性</dfn>。接下来的示例将更清楚地解释方法和属性的使用。

ArcPy 包含许多类，例如 `env` 类，它可以访问和设置环境设置，以及 `Result` 类，它定义了地理处理工具返回的 `Result` 对象的属性和方法。然而，在 Python 中创建自己的 <dfn id="PythonAdv-2.xhtml_custom_class" class="calibre18">自定义类</dfn> 会开启许多新的可能性。

Python 类使用 `class` 关键字定义，如下所示：

```python
class <classname>(object):
```

括号中对 `object` 的引用意味着正在创建的自定义类基于 Python 中的一种通用类类型。由于引用是隐式的，因此可以省略，如下所示：

```python
class <classname>():
```

语句末尾的冒号意味着 `class` 语句之后的代码与任何代码块一样缩进。这个缩进的代码块是 <dfn id="PythonAdv-2.xhtml_class_definition" class="calibre18">类定义</dfn>。一个类通常由一个或多个函数组成，这意味着类的一般结构如下：

```python
class <class>(object):
    def <function1>(<arguments>):
        <code>
    def <function2>(<arguments>):
        <code>
```

考虑一个简单的例子：

```python
class Person(object):
    def setname(self, name):
        self.name = name
    def greeting(self):
        print("My name is (0).".format(self.name))
```

`class` 关键字用于创建一个名为 `Person` 的 Python 类。该类包含两个方法定义——这些本质上是函数定义，只是它们写在 `class` 语句内部，因此被称为方法。`self` 参数指的是对象本身。你可以随意命名它，但按照惯例几乎总是称为“self”。

类可以被视为一个蓝图。它描述了如何制作某物，你可以从这个蓝图创建许多 <dfn id="PythonAdv-2.xhtml_instance" class="calibre18">实例</dfn>。从类创建的每个对象都称为该类的实例。创建类的实例有时被称为 <dfn id="PythonAdv-2.xhtml_instantiating" class="calibre18">实例化</dfn> 该类。

接下来，你将看到如何使用这个类。你首先创建一个对象：

```python
me = Person()
```

使用赋值语句创建 `Person` 类的一个实例。创建此实例看起来像调用函数，但你正在创建一个 `Person` 类型的对象。一旦创建了实例，你就可以使用类的属性和方法，如下所示：

```python
me.setname("Abraham Lincoln")
me.greeting()
```

运行此代码会打印以下内容：

```
My name is Abraham Lincoln.
```

这个例子相对简单，但它说明了一些关键概念。首先，使用 `class` 关键字创建一个类。其次，类的变量称为属性，它们可以像所有变量一样存储值。当你创建类的实例时，你可以传递这些属性的值。第三，类的函数称为方法，它们可以像所有函数一样执行任务。当你创建类的实例时，你可以将函数作为类的方法来调用。单个类可以包含许多属性和方法。



现在回到地块的例子。你想要创建一个名为 `Parcel` 的类，它具有两个属性（土地用途和总评估价值）以及一个与地块相关的方法（计算税款）。在此示例中，假设财产税按如下方式计算：对于单户住宅，税款 = 0.05 × 价值；对于多户住宅，税款 = 0.04 × 价值；对于所有其他土地用途，税款 = 0.02 × 价值。换句话说，税款计算基于土地用途。

创建 `Parcel` 类的代码如下：

```python
class Parcel(object):
    def __init__(self, landuse, value):
        self.landuse = landuse
        self.value = value
    def assessment(self):
        if self.landuse == "SFR":
            rate = 0.05
        elif self.landuse == "MFR":
            rate = 0.04
        else:
            rate = 0.02
        assessment = self.value * rate
        return assessment
```

名为 `Parcel` 的类是使用 `class` 关键字创建的。该类包含两个方法：`__init__()` 和 `assessment()`。`__init__()` 方法是一个特殊方法，用于初始化对象。此方法除了 `self` 之外，必须至少有一个参数。在此示例中，该方法有三个参数：`self`、`landuse` 和 `value`。然而，当使用该类创建对象时，第一个参数（`self`）不会被使用，因为它代表对象本身，并且在使用类时由系统隐式提供。`__init__()` 方法用于通过为属性赋值来初始化（或指定）一个对象及其初始属性。现在可以使用该类来创建 `Parcel` 对象，这些对象具有名为 `landuse` 和 `value` 的属性。

接下来，看看如何使用这个类。以下代码创建了该类的一个实例：

```python
myparcel = Parcel("SFR", 200000)
```

此代码创建了一个 `Parcel` 对象，并为两个属性分配了值。你现在可以使用这些属性。例如，以下代码打印两个属性的值：

```python
print(myparcel.landuse)
print(myparcel.value)
```

结果如下：

```
SFR
200000
```

这部分代码仅用于确认 `Parcel` 对象已创建且属性具有值。你也可以检查对象的类型，如下所示：

```python
print(type(myparcel))
```

结果是

```
<class '__main__.Parcel'>
```

此检查确认对象的类型是 `Parcel`。`__main__` 部分表示类定义位于当前脚本中。

到目前为止，代码仅用于创建 `Parcel` 类的实例并确认对象的属性。`assessment()` 方法是进行实际计算的地方。创建了 `Parcel` 对象后，你可以使用其属性和方法，如下所示：

```python
print(f"Land use: {myparcel.landuse}")
mytax = myparcel.assessment()
print(f"Tax: {mytax}")
```

运行此代码的结果如下：

```
Land use: SFR
Tax: 10000.0
```

`assessment()` 方法用于计算这一个地块的税款，其中土地用途是单户住宅（SFR），价值为 200,000 美元。在此示例中，对象的属性值是在脚本中硬编码的，但在现实场景中，这些值将存储在数据库中。你可以为数据库中的每个地块运行财产税计算，为每个地块创建一个新实例来执行计算。

在许多情况下，你可能希望在多个脚本中使用该类。这可以通过将类放入模块来实现——即创建一个包含类定义的单独脚本，然后可以从另一个脚本调用它。这种方法类似于为函数创建一个单独的脚本，该脚本可以从其他脚本调用，正如本章前面所述。

在此示例中，`Parcel` 类的现有代码被复制到一个名为 `parcelclass.py` 的单独脚本中，代码如下：

```python
class Parcel(object):
    def __init__(self, landuse, value):
        self.landuse = landuse
        self.value = value
    def assessment(self):
        if self.landuse == "SFR":
            rate = 0.05
        elif self.landuse == "MFR":
            rate = 0.04
        else:
            rate = 0.02
        assessment = self.value * rate
        return assessment
```

在此示例中，使用该类的脚本名为 `parceltax.py`，代码如下：

```python
import parcelclass
myparcel = parcelclass.Parcel("SFR", 200000)
print(f"Land use: {myparcel.landuse}")
mytax = myparcel.assessment()
print(f"Tax: {mytax}")
```

有几点需要注意。导入名为 `parcelclass` 的模块是为了能够使用 `Parcel` 类。这种方法仅在 `parcelclass.py` 脚本与 `parceltax.py` 脚本位于同一文件夹中，或者位于 Python 查找模块的已知位置之一时才有效。使用 `<module>.<class>` 结构（即 `parcelclass.Parcel`）创建一个 `Parcel` 对象。此示例仅创建了一个 `Parcel` 对象，但此过程可以针对数据库表中的任意数量的地块重复进行。

在单独的脚本中创建类可以让你更好地组织代码，并使得在多个脚本中重用该类成为可能。

类也可以用于处理几何对象。回想一下前面部分中使用的名为 `sinuosity()` 的自定义函数，它使用了几何对象。你可以使用自定义类来创建对象，而不是使用自定义函数，这样函数就变成了类的一个方法。

创建 `River` 类的代码如下：

```python
import math
class River(object):
    def __init__(self, shape):
        self.shape = shape
    def sinuosity(self):
        channel = self.shape.length
        deltaX = self.shape.firstPoint.X - self.shape.lastPoint.X
        deltaY = self.shape.firstPoint.Y - self.shape.lastPoint.Y
        valley = math.sqrt(pow(deltaX, 2) + pow(deltaY, 2))
        return channel / valley
```

`River` 类的唯一属性是几何对象，尽管可以使用额外的属性。`sinuosity()` 方法与前面部分中使用的自定义函数 `sinuosity()` 相同，但现在引用的是 `River` 对象而不是几何对象。该方法的参数是对象（即 `self`），而自定义函数的参数是传递给函数的几何对象（即 `shape`），并且方法的代码块使用 `self.shape` 而不是 `shape`。

通常会在代码块周围添加空行以提高可读性，如图所示。

![包含代码块之间空格的完整 rivers.py 脚本。](img/ch02_fig009.jpg)

<details id="4"><summary>描述</summary>

IDLE 中名为 `rivers.py` 的脚本的脚本窗口，其中的代码与文本中相同，但在类定义和函数前后各有一个空行。</details>

使用该类计算蜿蜒指数的代码如下：

```python
import arcpy
import rivers
arcpy.env.workspace = "C:/Data/Hydro.gdb"
fc = "streams"
with arcpy.da.SearchCursor(fc, ["OID@", "SHAPE@"]) as cursor:
    for row in cursor:
        oid = row[0]
        shape = row[1]
        segment = rivers.River(row[1])
        si = round(segment.sinuosity(), 3)
        print(f"Stream ID {oid} has a sinuosity index of {si}")
```

因为该类是在单独的脚本（即 `rivers.py`）中创建的，所以必须将其作为模块导入。在 `for` 循环中，使用 `rivers.River()` 为输入要素类中的每一行创建一个新的 `River` 对象，其中 `rivers` 是模块，`River` 是类。该对象被赋值给一个变量（即 `segment`），然后可以使用 `segment.sinuosity()` 作为该对象的方法来调用计算蜿蜒指数的函数。



`River` 类示例仅使用了一个方法，在这种情况下，该类相对于自定义函数并未提供额外的功能。然而，该类可以通过添加额外的属性和方法进行扩展，从而有效地将多个函数以有意义的方式组合在一起。例如，你可以通过使用高程数据来创建与河段坡度相关的方法，或者创建与河道属性、流向或其他水文相关信息相关的方法。

## 2.7 使用包

当你拥有多个函数和类时，将它们放在单独的模块（脚本）中通常是合理的。随着模块集合的增长，你可以考虑将它们分组为包。包本质上是另一种类型的模块，但它包含多个彼此密切相关（并且可能相互依赖）的模块。常规模块存储为 `.py` 文件，但包存储为文件夹（或目录）。从技术上讲，包是一个包含名为 `__init__.py` 文件的文件夹。此文件定义了包的通用属性。此脚本不需要定义任何内容；它可以只是一个空文件，但它必须存在。如果 `__init__.py` 不存在，则该目录只是一个目录，而不是一个包，并且无法被导入。`__init__.py` 文件使得可以将包作为模块导入。例如，要导入 ArcPy，你使用 `import arcpy` 语句，但你引用的不是名为 `arcpy.py` 的脚本文件。相反，你引用的是一个名为 `arcpy` 的文件夹，其中包含一个名为 `__init__.py` 的文件。

ArcPy 是 Python 包的一个示例，因为它位于名为 `arcpy` 的文件夹中，并且除了许多其他文件外，还包含一个名为 `__init__.py` 的文件。为了在你的脚本中使用 ArcPy 的功能，你使用 `import arcpy` 语句。导入仅由单个 Python 文件（`.py`）组成的模块也使用相同的语法。因此，从编写自己脚本的实际角度来看，ArcPy 看起来和感觉上像一个模块，但从代码组织的角度来看，ArcPy 是一个包。因此，你有时会看到 ArcPy 被称为模块。尽管这种描述在代码组织方面并不正确，但在 Python 社区中，“模块”和“包”这两个术语经常互换使用。

考虑一下这如何应用于创建你自己的包。例如，如果你有一个想称为 `mytools` 的包，你必须有一个名为 `mytools` 的文件夹，并且在此文件夹内必须有一个名为 `__init__.py` 的文件。一个名为 `mytools` 的包（包含两个模块：`analysis` 和 `model`）的结构如下：

`C:\Myfolder`：系统路径

`C:\Myfolder\mytools`：`mytools` 包的目录

`C:\Myfolder\mytools\__init__.py`：包代码

`C:\Myfolder\mytools\analysis.py`：`analysis` 模块

`C:\Myfolder\mytools\model.py`：`model` 模块

要使用该包，你的代码将如下所示：

```python
import sys
sys.path.append("C:/Myfolder")
import mytools
output = mytools.analysis.<function>(<arguments>)
```

这是一个简化的示例，但它说明了模块和包是如何组织的，包括 ArcPy。

除了“包”这个术语，你可能还遇到过 <dfn id="PythonAdv-2.xhtml_site_package" class="calibre18">site package</dfn> 这个术语。site package 是一个本地安装的包，可供该计算机的所有用户使用。site 指的是本地计算机。一个包成为 site package 与其安装方式有关，而不是其实际内容。因为“site package”这个术语与包在本地计算机上的安装方式有关，而不是其内容，所以从编写代码的实际角度来看，包和 site packages 之间的区别并不重要。

默认的 Python 环境包含许多包，可以在 `Lib\site-packages` 文件夹中找到。例如，一个常用的包是 NumPy，它用于操作大型数据数组。NumPy 作为默认环境一部分的路径是 `C:\Program Files\ArcGIS\Pro\bin\Python\envs\arcgispro-py3\Lib\site-packages\numpy`。此文件夹的内容包括几个文件夹和文件，其中包括一个 `__init__.py` 文件。

![NumPy 包包含的文件夹和 .py 文件。](img/ch12_fig010.jpg)

NumPy 的 `__init__.py` 文件包含该包及其子包的基本描述，以及几个测试例程。通常，你不需要查看这些文件的内容，但检查包的结构将使你更好地了解 Python 作为编程语言的组织方式。

ArcGIS Pro 的安装包括 ArcPy 和 Python，并且 ArcPy 所在的文件夹会被 Python 自动识别。ArcPy 到底安装在哪里？通常，位置是

`C:\Program Files\ArcGIS\Pro\Resources\ArcPy\arcpy`

![显示 arcpy 文件夹位置的文件夹结构。](img/ch12_fig011.jpg)

请注意，ArcPy 并未安装在 Python 的 `Lib\site-packages` 文件夹中，而其他所有包（例如 NumPy）都安装在那里。原因之一是，对于每个新的 Python 环境，所有包都会被复制，并且每个环境可以有不同的包。因为 ArcPy 必须是每个环境的一部分，所以它被单独保存在 `Pro\Resources` 文件夹中，而不是 `Pro\bin\Python` 文件夹中。另一个原因是 ArcPy 是专有的——即不是开源的，而 `Lib\site-packages` 文件夹中的包是开源的。

当你探索 ArcPy 所在文件夹的内容时，你会注意到一个名为 `arcpy` 的子文件夹（这使得 ArcPy 作为一个你可以导入的 Python 包而得名）。此文件夹包含一个名为 `__init__.py` 的文件，这使其成为一个 Python 包，而不是一个引用名为 `arcpy.py` 文件的模块。你还会看到许多其他听起来很熟悉的文件，包括 `analysis.py`、`cartography.py`、`geocoding.py` 等。

![ArcPy 包包含的文件夹和 .py 文件，包括 sa 文件夹和 __init.py 文件。](img/ch02_fig012.jpg)

`arcpy` 文件夹还包括几个子文件夹，其中包括 `sa` 文件夹，该文件夹包含属于 `arcpy.sa` 模块的脚本。例如，`Neighborhood.py` 脚本包含 `arcpy.sa` 的 Neighborhood 类的实现。

通常，你不需要直接处理这些文件，但出于教育目的，检查它们是可以的。只是不要做任何更改！

## 要点回顾

*   自定义函数和类允许你将代码组织成有意义的元素，并在需要时重用这些元素。使用自定义函数和类有许多好处，包括限制重复代码、减少代码中的杂乱，以及能够将复杂任务分解为更小的步骤。

*   自定义函数可以使用 `def` 关键字创建。`def` 语句后面的代码块定义了函数的功能。自定义函数可以包含参数，尽管这不是必需的。

*   自定义函数可以从同一脚本内调用，也可以从另一个脚本调用。在同一脚本中创建自定义函数时，函数定义必须在调用该函数的代码之前。从另一个脚本调用函数时，你必须首先将包含该函数的脚本作为模块导入。因此，模块是一个常规的 `.py` 文件，其中至少包含一个函数（或类）。

*   为了区分是单独运行脚本还是将其作为模块导入到另一个脚本中，你可以使用 `if __name__ == "__main__":` 语句。

*   导入模块时，不能使用路径，因此模块（即脚本）必须与导入模块的脚本位于同一文件夹中，或者位于系统路径之一。你也可以使用 `sys.path.append()` 向脚本添加路径。



# 第 3 章 创建 Python 脚本工具

## 3.1 简介

本章描述了将 Python 脚本转换为脚本工具的过程。脚本工具使您能够将脚本集成到工作流中，并扩展 ArcGIS Pro 的功能。脚本工具可以使用其工具对话框作为独立工具运行，也可以在模型中使用或由其他脚本调用。脚本工具有一个工具对话框，其中包含传递给脚本的参数。开发脚本工具相对容易，并能极大地提升使用脚本的体验。工具对话框减少了用户错误，因为可以使用下拉列表、复选框、组合框和其他机制来指定参数。这种使用工具对话框的方式为用户输入提供了实质性的控制，大大减少了为错误检查编写大量代码的需要。创建脚本工具也使得与他人共享脚本变得更加容易。

## 3.2 脚本工具与 Python 工具箱

在深入探讨如何创建脚本工具之前，区分可以在 ArcGIS Pro 中使用 Python 开发的两种工具类型非常重要。本章的重点是如何创建`脚本工具`，也称为 Python 脚本工具。这些工具的代码被编写为 Python 脚本，并在工具运行时调用该脚本。脚本工具的工具对话框是在 ArcGIS Pro 内部创建的。工具属性和参数是使用 ArcGIS Pro 应用程序的界面选项手动创建的。这种方法提供了一种直观且易于学习的方式来创建和测试脚本工具。虽然大多数脚本工具使用 Python，但也可以使用其他接受参数的脚本语言。例如，您可以使用`.com`、`.bat`、`.exe`或`.r`文件代替`.py`文件。脚本工具调用单个脚本文件，尽管在工具运行时可以从主脚本调用其他脚本。

第二种方法是使用`Python 工具箱`创建工具。在这种方法中，整个工具对话框都是用 Python 编写的，脚本被保存为`.pyt`文件，该文件在 ArcGIS Pro 中被识别为 Python 工具箱。创建 Python 工具箱不使用 ArcGIS Pro 中的任何界面选项，工具箱完全在 Python 编辑器中创建。Python 工具箱只能用 Python 编写，单个 Python 工具箱可以包含多个工具，所有工具都写在同一个脚本文件中。第 4 章将详细介绍如何创建 Python 工具箱。

当您首次学习如何使用 Python 为 ArcGIS Pro 创建工具时，建议从脚本工具开始，因为过程更直观。一旦您在创建脚本工具方面获得了一些经验，您也可以开始使用 Python 工具箱。相同的任务可以使用两种方法完成，选择在很大程度上取决于个人偏好和经验。

第 4 章末尾将重新讨论脚本工具和 Python 工具箱的一些优缺点。

## 3.3 为什么要创建自己的工具？

许多 ArcGIS Pro 工作流由一系列操作组成，其中一个工具的输出成为另一个工具的输入。ModelBuilder 和脚本可用于自动按顺序运行这些工具。使用 ModelBuilder 创建并保存的任何模型都是一个工具，因为它位于工具箱（`.atbx`或旧版`.tbx`文件）或地理数据库中。因此，模型通常在 ArcGIS Pro 内部运行。然而，Python 脚本（`.py`文件）可以通过两种方式运行：

**选项 1：** 作为`独立脚本`。脚本从操作系统或 Python 编辑器内部运行。要使脚本使用`ArcPy`，必须安装并授权 ArcGIS Pro，但脚本运行时不需要打开 ArcGIS Pro。例如，您可以直接从操作系统安排脚本在指定时间运行。

**选项 2：** 作为 ArcGIS Pro 中的工具。脚本被转换为工具，以便在 ArcGIS Pro 内部运行。这样的工具就像任何其他工具一样：它位于工具箱中，可以从工具对话框运行，也可以从其他脚本、模型和工具调用。

使用工具而不是独立脚本有几个优点。这些好处适用于脚本工具和 Python 工具箱。

*   工具包括一个`工具对话框`，这使得用户更容易使用内置验证和错误检查来输入参数。

*   工具成为地理处理不可或缺的一部分。因此，可以从 ArcGIS Pro 内部访问该工具。也可以在 ModelBuilder 和 Python 窗口中使用该工具，并从另一个脚本调用它。

*   可以创建自定义类，以便更容易地将相关的函数和变量分组。可以使用`class`关键字创建自定义类。属于类的函数称为方法，属于类的变量称为属性。可以从同一脚本或另一个脚本调用类。

*   随着自定义函数和类集合的增长，您可以考虑将其制作成一个包，就像`ArcPy`包一样。

## 关键术语

*   `参数`
*   `调用（函数）`
*   `类`
*   `类定义`
*   `自定义类`
*   `自定义函数`
*   `格式代码`
*   `函数`
*   `函数定义`
*   `硬编码`
*   `初始化`
*   `实例`
*   `实例化`
*   `方法`
*   `模块`
*   `对象`
*   `面向对象编程（OOP）`
*   `包`
*   `参数`
*   `传递（值）`
*   `属性`
*   `返回（值）`
*   `站点包`

## 复习题

*   在脚本中创建自定义函数和类有哪些好处？
*   解释定义自定义函数或自定义类的代码相对于使用该函数或类的代码可以位于何处。
*   描述创建自定义函数的步骤。
*   描述创建自定义类的步骤。
*   如何导入一个不在当前运行脚本同一文件夹中的模块（包含您的自定义函数或类）？
*   什么是 Python 包，它与 Python 模块有何不同？
*   解释`ArcPy`包的代码是如何组织的，以及它安装在哪里。




*   工具与其被调用的应用程序完全集成。因此，任何环境设置都会从 ArcGIS Pro 传递到该工具。

*   使用工具可以编写工具消息。

*   可以为工具提供文档，其访问方式与系统工具的文档相同。

*   共享工具使得与他人共享脚本功能变得更加容易。

*   设计良好的工具意味着用户无需了解 Python 即可使用该工具。

尽管有诸多好处，但开发一个健壮的工具需要付出努力。如果脚本的主要目的是自动化仅由脚本作者执行的任务，那么开发脚本工具的额外努力可能并不必要。另一方面，打算与他人共享的脚本通常受益于被制作成工具。

## 3.4 创建脚本工具的步骤

脚本工具通过以下步骤创建：

1.  创建一个执行预期任务的 Python 脚本，并将其保存为 `.py` 文件。

2.  创建一个自定义工具箱（`.atbx` 文件），用于存储脚本工具。

3.  将脚本工具添加到自定义工具箱。

4.  配置工具属性和参数。

5.  修改脚本，使其能够接收工具参数。

6.  测试你的脚本工具是否按预期工作。根据需要修改脚本或工具的参数，以使脚本工具正常工作。

你可以在 ArcGIS Pro 的目录窗格的项目选项卡上创建新的自定义工具箱。右键单击 `Toolboxes` 并单击 `New Toolbox`。选择要保存工具箱的文件夹，并为工具箱命名。

![显示工具箱文件夹的目录窗格项目选项卡。](img/LR_CC_01.jpg)

你也可以直接在文件夹或地理数据库内创建新的工具箱。在这种情况下，右键单击文件夹或地理数据库，然后单击 `New > Toolbox`。虽然可以在地理数据库内创建工具箱，但共享工具箱的唯一方法是共享整个地理数据库。独立工具箱保存为单独的 `.atbx` 文件，更容易共享。

独立工具箱可以位于计算机上的任何位置。对于给定的项目，将工具箱放置在组织项目数据集和其他文件的同一文件夹中是合理的，但你也可以为自定义工具箱设置一个单独的文件夹，特别是当它们在多个项目中使用时。独立工具箱具有文件扩展名——例如，`C:\Demo\MyCoolTools.atbx`。地理数据库内的工具箱与其他地理数据库元素一样，没有文件扩展名——例如，`C:\Demo\Study.gdb\MyCoolTools`。

要创建脚本工具，请右键单击自定义工具箱，然后单击 `New > Script`。需要工具箱的写入权限才能添加新的脚本工具。因此，你无法向 ArcGIS Pro 中的任何系统工具箱添加工具。

新建脚本对话框有四个面板：常规、参数、执行和验证。

![新建脚本对话框，包含常规、参数、执行和验证面板。](img/LR_CC_03_01.jpg)

常规面板用于指定工具名称、标签、工具箱位置和若干选项。参数面板用于指定工具参数，这些参数将控制用户与工具的交互方式。执行面板是查看和编辑 Python 代码的地方。验证面板提供了更多选项来控制工具的行为和外观。并非所有这些信息都必须一步完成。你可以输入一些基本信息，保存它，然后稍后再返回编辑工具属性。

本章将详细回顾创建脚本工具所需的所有信息。然而，首先考虑用于说明的示例脚本很重要。这样，信息就有了上下文，也更有意义。

示例脚本已创建为独立脚本。该脚本根据用户指定的计数从输入要素类中创建随机样本要素，并将生成的样本保存为新的要素类。完整的代码如下所示，随后是同一脚本的图示。图中的语法高亮有助于阅读脚本。

```python
# Python script: random_sample.py
# Author: Paul Zandbergen
# This script creates a random sample of input features based on
# a specified count and saves the results as a new feature class.
```

```python
# Import modules.
import arcpy
import random
```

```python
# Set inputs and outputs. Inputfc can be a shapefile or geodatabase
# feature class. Outcount cannot exceed the feature count of inputfc.
inputfc = "C:/Random/Data.gdb/points"
outputfc = "C:/Random/Data.gdb/random"
outcount = 5
```

```python
# Create a list of all the IDs of the input features.
inlist = []
with arcpy.da.SearchCursor(inputfc, "OID@") as cursor:
    for row in cursor:
        id = row[0]
        inlist.append(id)
```

```python
# Create a random sample of IDs from the list of all IDs.
randomlist = random.sample(inlist, outcount)
```

```python
# Use the random sample of IDs to create a new feature class.
desc = arcpy.da.Describe(inputfc)
fldname = desc["OIDFieldName"]
sqlfield = arcpy.AddFieldDelimiters(inputfc, fldname)
sqlexp = f"{sqlfield} IN {tuple(randomlist)}"
arcpy.Select_analysis(inputfc, outputfc, sqlexp)
```

![IDLE 中的脚本窗口，显示 random_sample.py 脚本，代码与文本中相同。](img/ch03_fig003.jpg)

关于该脚本有几点需要解释。首先，理解脚本的一般逻辑很重要。该脚本创建一个包含所有输入要素唯一 ID 的列表，并使用 `random` 模块的 `sample()` 函数创建一个包含随机样本唯一 ID 的新列表。这个新列表用于从输入要素中选择要素，结果保存为新的要素类。其次，输入要素类、输出要素类和要选择的要素数量在脚本中是硬编码的。第三，该脚本适用于 shapefile 和地理数据库要素类。这是通过在设置搜索游标时使用 `OID@`、使用 `OIDFieldName` 属性读取存储唯一 ID 的字段名称，以及使用 `AddFieldDelimiters()` 函数确保无论要素类类型如何都能使用正确的 SQL 语法来实现的。

SQL 语法也值得稍作讨论。WHERE 子句使用 IN 运算符将要素的唯一 ID 与随机选择的 ID 列表进行比较，如下所示：

```python
sqlexp = f"{sqlfield} IN {tuple(randomlist)}"
```

在 SQL 中，此列表必须放在一对括号中，这在 Python 中相当于一个元组。为确保正确的字符串格式，使用了 f 字符串，但这种格式也可以使用 `.format()` 完成。测试脚本时，可以添加以下代码来检查 WHERE 子句的样子：

```python
print(sqlexp)
```

对于地理数据库要素类，WHERE 子句如下所示：

```
OBJECTID IN (1302, 236, 951, 913, 837)
```

对于 shapefile，WHERE 子句如下所示：

```
"FID" IN (820, 1095, 7, 409, 145)
```

要选择的实际 ID 值会随着脚本的每次运行而改变，因为 `sample()` 函数会创建新的随机选择，无论之前的结果如何。

WHERE 子句用作 Select 工具的第三个参数，该工具创建输出要素类。该脚本不适用于独立表，因为 Select 工具仅适用于要素类。要处理独立表，可以改用按属性选择图层工具。




尽管脚本运行正确，但修改输入需要在 Python 编辑器中打开脚本、输入参数并运行脚本。使用工具对话框可以更方便地共享此脚本的功能。脚本工具的目标是让用户能够指定用于采样的输入要素类、保存结果的输出要素类，以及随机样本中包含的要素数量。换言之，目标是创建一个脚本工具，其工具对话框整合了这些功能，如图所示。

![随机采样工具对话框，包含三个必需参数：输入要素、输出要素和要素数量。](img/ch13_fig004.jpg)

对最终工具对话框的外观有一个预期或可视化非常重要，因为这有助于准备脚本，并指导脚本工具创建过程中的决策。简单地在纸上画出你期望的最终工具对话框外观会有所帮助。在开发和测试脚本工具的过程中，某些细节可能会发生变化，但有一个目标会很有帮助。

回到代码示例，关于这个脚本有几点值得注意。首先，脚本被分成几个部分，每个部分前面都有<dfn id="PythonAdv-3.xhtml_comments" class="calibre18">注释</dfn>，这样脚本的逻辑更容易理解。脚本工具运行不需要注释，但如果脚本工具的用户可能会查看底层代码，注释将使其更容易理解。其次，脚本使用了几个<dfn id="PythonAdv-3.xhtml_hard-coded_values" class="calibre18">硬编码值</dfn>，包括一个输入要素类、一个输出要素类和一个要素数量。这种硬编码方式对于独立脚本来说很典型。为了便于将脚本用作脚本工具，硬编码仅限于将成为工具参数的变量。脚本的其他地方不使用任何硬编码。

要准备将脚本用作脚本工具，请遵循以下准则：

*   首先，确保你的脚本作为独立脚本能够正确运行。正确运行需要使用硬编码值。

*   确定哪些值将成为脚本工具中的参数。在脚本顶部附近为这些值创建变量，并确保硬编码值仅用于为变量赋值一次。脚本的其余部分不应包含硬编码值，只使用变量。

尽管如果输入要素类存在，独立脚本将正确运行，但要将其用作脚本工具的一部分，脚本需要进行修改。通过将值的硬编码限制在将用作工具参数的变量上，可以方便地进行这些修改。

回到“新建脚本”对话框，现在需要在“常规”面板中完成脚本工具的基本信息。

![“新建脚本”对话框的“常规”面板。](img/LR_CC_03_011.jpg)

应包含以下信息：

*   工具的名称用于从 Python 运行工具时。名称不能包含任何空格，并遵循适用于 Python 函数名的大多数规则。

*   工具的标签是工具在工具箱中的显示名称。标签名称可以包含空格。以“获取计数”工具为例。在 ArcGIS Pro 中，该工具以其标签“Get Count”（带空格）显示，但要从 Python 调用该工具，则使用其名称“GetCount”（不带空格）。

![“获取计数”工具对话框。](img/ch13_fig006.jpg)![“工具属性”对话框的“常规”面板，包括名称 GetCount 和标签 Get Count。](img/ch03_fig007.jpg)

*   脚本工具所在工具箱的名称。这可以是一个独立的 .atbx 文件，也可以是地理数据库内的工具箱（地理数据库内的元素没有文件扩展名）。

*   工具的简要说明。说明是可选的，这意味着脚本工具可以在没有说明的情况下运行。但是，提供说明将使工具更容易理解。你输入的说明将在用户将鼠标悬停在工具对话框中的“帮助”图标上时显示。

*   工具的图标。默认情况下，这是地理处理窗格中所有脚本工具使用的典型图标。你可以单击图标，通过导航到磁盘上的图像文件来选择不同的图标，但对于典型的 Python 脚本工具，不建议这样做。

对于示例脚本工具，对话框如图所示。

![随机采样工具的“新建脚本”对话框。](img/LR_CC_03_02.jpg)

下一步是在“执行”选项卡下将 Python 代码添加到脚本工具。对于新的脚本工具，会提供一个模板。

![自定义函数的模板。](img/ch03_figC.jpg)

该模板非常基础。它包含一行导入 ArcPy 的代码和一个自定义函数的结构。你不必使用此模板。

你可以通过从 Python 编辑器复制粘贴或指向现有的 Python 脚本文件（.py）来输入 Python 代码。你也可以直接在代码框中键入代码。

单击左上角的“浏览”图标，导航到现有的 Python 脚本文件。以这种方式输入 Python 代码时，现有代码将被替换。.py 文件的路径显示在顶部。

![来自 C 盘、Scripts、Demo 的现有 Python 文件](img/ch03_figB.jpg)

尽管你可以继续设置工具参数和验证，但此时你也可以保存信息并稍后返回。单击“确定”以保存脚本工具属性。脚本工具现在出现在自定义工具箱中。

![名为 MyScriptTools.atbx 的自定义工具箱，其中包含名为 Random Sample 的脚本工具。](img/ch03_fig009.jpg)

虽然它看起来像一个完成的脚本工具，但该工具远未完成。当你双击脚本工具时，工具对话框会打开，但没有参数。

![没有任何参数的随机采样工具对话框。](img/ch03_fig010.jpg)

当你单击“运行”时，工具会运行与脚本工具关联的 Python 脚本。在此阶段，脚本仍然使用硬编码值。如果 Python 脚本没有产生任何错误，脚本工具将产生所需的输出，在本例中是一个包含五个要素样本的新要素类。

![显示工具成功完成的随机采样工具对话框。](img/ch13_fig011.jpg)

因为脚本工具的运行方式与任何常规地理处理工具相同，所以它产生了地理处理消息，并在地理处理历史记录中添加了一个新条目。

![确认工具成功完成的消息，包含开始和结束时间。](img/ch03_fig012.jpg)

尽管脚本工具运行正确并产生了所需的输出，但以这种方式运行工具意义不大。你是通过从 ArcGIS Pro 内部调用它来运行带有硬编码值的独立脚本，但脚本工具并不友好。用户必须编辑脚本才能更改硬编码值。仍然缺少的是工具参数，这样用户就可以使用工具对话框来设置这些值，而不是编辑脚本中的硬编码值。

是时候回到工具参数了。右键单击脚本工具，然后单击“属性”。此步骤将显示脚本工具属性，与“新建脚本”对话框具有相同的四个面板，但这次窗口显示为“工具属性：Random Sample”。在“常规”面板中，你可以编辑在早期步骤中设置的属性。

![随机采样工具的“工具属性”对话框，“常规”选项卡下已完成填写。](img/LR_CC_03_021.jpg)

单击“参数”选项卡以查看脚本工具的参数。



![随机采样工具的工具属性对话框，参数选项卡下未填写任何参数。](img/ch03_fig014.jpg)

默认情况下，不会列出任何参数，但大多数工具至少需要一个输入参数和一个输出参数。脚本工具的参数以表格形式组织。表格中的每一行代表一个参数，每一列代表该参数的一个属性。接下来的章节将详细探讨工具参数。

## 3.5 探索工具参数

所有地理处理工具都有参数。用户在工具对话框中输入参数值。相比之下，对于独立脚本，这些值通常在脚本中硬编码。要创建脚本工具，必须使用工具对话框来设置参数。当脚本工具运行时，来自工具对话框的参数值会传递给脚本。脚本读取这些值并在代码中使用它们。创建和公开参数需要以下步骤：

*   在脚本中包含接收参数值的代码
*   在脚本工具属性中设置参数

这些步骤不需要按顺序完成，但两者都必须完成，脚本工具才能按预期工作。

接下来，你将通过一个内置工具——多环缓冲区工具——来了解这些步骤是如何实现的。这个工具是一个很好的例子，因为它包含多种类型的参数，并且它是一个可以查看代码的脚本工具。该工具的对话框如图所示。

![多环缓冲区工具对话框。](img/ch03_fig015.jpg)

多环缓冲区工具总共有八个参数，其中前三个是必需的。你可以在工具属性下查看这些参数的详细信息。要调出工具属性，请在地理处理窗格中，导航到工具箱 > 分析工具 > 邻域分析下的多环缓冲区工具。右键单击多环缓冲区工具，然后单击属性。

![地理处理窗格中的多环缓冲区工具。](img/ch03_fig016.jpg)

<details id="6"><summary>描述</summary>

地理处理窗格显示分析工具工具箱邻域分析工具集下的多环缓冲区工具，并显示右键单击选项，包括属性。</details>

在工具属性窗口中，查看常规面板中的属性。在执行面板中，注意 Python 脚本的位置：`C:\Program Files\ArcGIS\Pro\Resources\ArcToolBox\Scripts\MultiRingBuffer.py`。选项呈灰色显示，因为你无法更改此脚本工具。

![多环缓冲区工具的工具属性对话框。](img/ch03_fig017.jpg)

<details id="7"><summary>描述</summary>

对话框的常规选项卡下已填写条目，包括脚本文件的灰色位置和灰色选项。</details>

单击参数面板以查看八个参数的属性。参数的列出顺序控制了它们在工具对话框中的显示顺序。还要注意，参数编号从零开始。当工具执行时，参数的值会传递给脚本，并且可以使用从零开始的索引来访问。

![多环缓冲区工具的参数列表。](img/ch03_fig018.jpg)

<details id="8"><summary>描述</summary>

多环缓冲区工具的工具属性对话框，参数选项卡下列出了索引值从 0 到 6 的参数列表。</details>

信息还显示了每个参数的详细信息，包括标签、名称、数据类型、参数是必需还是可选、方向（输入或输出）以及其他几个属性。例如，输入要素参数由一个要素图层组成，这是一个必需的输入参数。

查看现有脚本工具的参数很有帮助，特别是当你将属性与工具对话框进行比较时。例如，“仅外部多边形”参数是一个布尔参数，这意味着它在工具对话框中显示为一个复选框。默认值为 false，这意味着当工具对话框打开时，它默认未被选中。

现在你对这个脚本工具的参数有了更好的理解，是时候检查 Python 脚本，看看参数是如何处理的了。当用户在多环缓冲区工具对话框中指定参数值后，就可以运行该工具。工具运行后，用户指定的参数值会传递给脚本。查看脚本，了解这些参数值是如何被脚本接收的。要查看 Python 脚本，请单击工具属性窗口的执行选项卡。

显示了 `MultiRingBufffer.py` 脚本的内容。你也可以在 Python 编辑器中打开 `.py` 文件，但要小心不要进行任何更改。

![IDLE 中的脚本窗口，显示 MultiRingBuffer.py 脚本的代码。](img/ch03_fig020.jpg)

`MultiRingBuffer.py` 脚本包含介绍性注释和几个模块的导入。这里感兴趣的部分在更下面。

![IDLE 中的脚本窗口，显示从第 36 行开始的 MultiRingBuffer.py 脚本代码，其中包含参数值列表。](img/ch03_fig023.jpg)

脚本使用 ArcPy 的 `GetParameterAsText()` 和 `GetParameter()` 函数接收工具参数。注意总共有八个参数，索引值从 0 到 7。脚本中的这些参数与工具对话框中的参数完全匹配。当用户使用工具对话框指定工具参数并单击运行时，参数的值会作为列表传递给脚本。这些值根据其索引值被读取。根据每个参数的性质，使用 `GetParameterAsText()` 和 `GetParameter()` 函数的组合。本节将更详细地探讨这两个函数。

`GetParameterAsText()` 函数的语法是

```
<variable> = arcpy.GetParameterAsText(<index>)
```

此函数的唯一参数是工具对话框上的索引号，它指示参数的数字位置。在工具对话框上设置的参数作为列表发送到脚本，`GetParameterAsText()` 函数将这些参数值分配给脚本中的变量。`GetParameterAsText()` 函数以文本字符串形式接收参数，即使工具对话框上的参数是不同的数据类型。数值、布尔值和其他数据类型都会转换为字符串，并且包含额外的代码来正确解释这些字符串到其正确的类型。例如，“仅外部多边形”参数的代码如下：

```
outsidePolygons = arcpy.GetParameterAsText(6)
if outsidePolygons.lower() == 'true':
    sideType = 'OUTSIDE_ONLY'
else:
    sideType = ''
```

工具对话框上的“仅外部多边形”参数是一个布尔值 `True` 或 `False`。这些值被转换为字符串，因此，条件语句使用字符串值 true 而不是布尔值 `True`。

参数值格式化的另一个例子是缓冲区单位参数，在脚本中称为 `unit`。在工具对话框中，用户从下拉列表中选择单位（例如，英尺或公里）。在脚本中，该值接收如下：

```
unit = arcpy.GetParameterAsText(3).upper()
```

字符串方法 `upper()` 用于将输入字符串转换为大写，结果为 FEET 或 KILOMETERS。

工具对话框上的距离参数由脚本使用 `GetParameter()` 函数接收。使用此函数是因为该参数包含多个值（在这种情况下是双精度浮点数），而不是单个值。`GetParameter()` 函数将此参数读取为浮点数列表。



使用`GetParameterAsText()`和`GetParameter()`函数的替代方法是使用`sys.argv`，即系统参数。`sys.argv`的索引编号从 1 开始，因此`sys.argv[1]`等同于`GetParameterAsText(0)`。使用`sys.argv`有其局限性，包括它接受的字符数有限，因此更推荐使用`GetParameterAsText()`和`GetParameter()`函数。

脚本`MultiRingBuffer.py`使用了一个自定义函数`get_parameter_values()`来接收参数值，该函数在脚本后续部分被调用。接收参数值并非必须使用自定义函数，许多更简单的脚本并不采用这种做法。

每个工具参数都有一个关联的数据类型。数据类型的好处之一是，除非值的数据类型正确，否则工具对话框不会将值发送给脚本。用户输入的参数在发送给脚本之前，会根据参数数据类型进行检查。这是使用工具而非独立脚本的一个优势，因为脚本无需检查无效参数。

多环缓冲区工具的参数数据类型包括要素图层、要素类、双精度浮点数列表、四个字符串和一个布尔值。脚本工具的参数可以使用许多其他数据类型，从地址定位器到 Z 域。应谨慎选择参数的数据类型，因为它们控制着工具对话框与脚本之间的交互。

为参数分配数据类型后，工具对话框会使用此数据类型来检查参数值。例如，如果您输入的是不同数据类型元素的路径，工具对话框将生成错误。在示例中，输入要素参数是一个要素图层，因此输入栅格的路径（如`C:\Raster\elevation`）会生成错误并阻止工具运行。

![多环缓冲区工具对话框，其中输入要素参数的条目显示错误。](img/ch03_fig024.jpg)![输入要素错误消息。](img/ch03_fig025.jpg)

<details id="10"><summary>描述</summary>

弹出窗口显示输入要素的错误消息 ERROR 000732：数据集 `C:\Raster\elevation` 不存在或不受支持。</details>

这种内置的错误检查机制可防止用户使用不正确的参数运行工具。当工具运行时，对话框已经验证了输入要素参数是要素图层，脚本中无需额外代码来验证这一点。

在使用工具对话框中的下拉菜单选择数据集以及浏览文件夹查找数据时，也会使用数据类型属性。只有与参数数据类型匹配的数据才会显示。这可以防止输入不正确的数据路径。在前面的示例中，如果栅格数据集`C:\Raster\elevation`作为图层添加到当前地图中，该栅格图层将不会显示在输入要素参数的下拉选项中。

## 3.6 设置工具参数

您可以在创建脚本工具时为其设置工具参数。也可以在脚本工具创建后，通过访问脚本工具属性进行编辑。无论在哪个阶段设置参数，其工作原理都是相同的。

此处用于说明的示例是之前创建的随机采样脚本工具，当时未设置任何参数。右键单击该脚本工具并单击“属性”，以打开脚本工具的属性。

![随机采样工具的工具属性对话框，显示参数选项卡，未列出任何参数。](img/ch03_fig0141.jpg)

您可以通过单击表格中的单元格来完成每个参数的属性设置。有些属性必须键入（如标签），而其他属性则必须从选项列表中选择（如数据类型）。工具的第一个参数是输入要素。对于标签属性，输入“输入要素”。标签是显示在工具对话框中的名称，因此标签应具有意义。标签中允许使用空格。

要移动到下一个单元格，请单击该单元格或按 Tab 键。名称属性会根据标签属性自动填充一个不含空格的默认名称。此默认名称通常已足够。

![随机采样工具的参数选项卡。](img/ch03_fig027.jpg)

<details id="11"><summary>描述</summary>

随机采样工具的工具属性对话框，显示参数选项卡，第一个参数的标签为“输入要素”，名称为“Input_Features”。</details>

另外，请注意，一旦指定了第一个参数的最低要求属性，就会为下一个参数添加一个新行。但首先，您必须完成第一个参数的属性设置。

接下来，单击数据类型属性的单元格。此步骤将打开“参数数据类型”对话框。默认设置为“字符串”，但您可以从下拉选项列表中选择适当的类型。

![参数数据类型对话框，显示默认选项为“字符串”。](img/ch13_fig028.jpg)

选择“要素图层”作为类型，然后单击“确定”关闭“参数数据类型”对话框。

![参数数据类型对话框，显示已选择“要素图层”选项。](img/ch13_fig029.jpg)

要素图层意味着，在工具对话框中，用户可以使用下拉列表从当前地图中的要素图层中进行选择，也可以浏览磁盘上的要素类。数据类型的另一个选项是要素类，它与要素图层的不同之处在于，它只允许使用磁盘上的要素类，不允许使用当前地图中的要素图层。

参数数据类型还有其他几个选项。例如，您可以选择多种数据类型（例如，要素图层和表视图），这意味着所有这些类型在工具对话框中都成为此参数的有效条目。还有一个选项是使用“多值”，这使得可以将多个相同数据类型的值作为单个参数输入。这些值作为值列表传递给脚本。使用“值表”选项可以以表格格式输入多个值。这些选项允许更复杂的工具参数。熟悉其他地理处理工具有助于解释这些选项提供的选择。诸如相交和联合之类的工具使用这种值表格式，也称为值表。例如，联合工具的第一个参数是输入要素，但它允许您选择多个要素图层及其关联的等级。组合起来，这些要素图层和等级仅代表单个工具参数。

![联合工具对话框，显示输入要素参数的三个条目。](img/ch03_fig030.jpg)

具有多个值的参数作为字符串传递给脚本，各个列表元素用分号分隔。Python 的`split()`方法可以从字符串创建元素列表。语法如下：

```python
import arcpy
input = arcpy.GetParameterAsText(0)
input_list = input.split(";")
```

作为替代方案，具有多个值的参数也可以使用`arcpy.GetParameter()`处理。在这种情况下，结果是一个值列表，可以通过索引或遍历列表来获取各个值。

对于由值表组成的参数，您可以使用`GetParameter()`获取一个`ValueTable`对象，而不是字符串或列表。在`ValueTable`对象中，值存储在行和列的虚拟表中。`ValueTable`是一个专门为这种类型的参数设计的 ArcPy 类。

由于选项的多样性，在编写脚本时，了解从工具对话框传递给脚本的参数的数据类型非常重要。



回到随机采样脚本工具示例，目前的参数属性如图所示。

![随机采样工具当前的参数，已设置一个参数。](img/LR_CC_03_03.jpg)

<details id="12"><summary>描述</summary>

随机采样工具的工具属性对话框，显示参数选项卡，第一个参数的标签为“输入要素”，名称为“Input_Features”，数据类型为“要素图层”。</details>

对于第一个参数的其余属性，默认值已足够。这些默认值包括类型为“必填”，方向为“输入”。

类型有三个选项：必填、可选和派生。必填意味着工具运行时必须指定参数值。可选意味着脚本运行时不需要该值。通常，当类型属性设置为可选时，会在*第 73 页*工具属性或脚本中指定参数的默认值。派生参数仅用于输出参数，不会出现在工具对话框中。派生参数用于多种情况，包括以下几种：

*   当工具输出单个值而非数据集时，这种单个值通常称为<dfn id="PythonAdv-3.xhtml_scalar" class="calibre18">标量</dfn>

*   当工具使用其他参数的信息创建输出时

*   当工具修改输入而不创建新输出时

所有工具都应具有输出，以便工具可以在模型中使用并从脚本中调用。有时确保工具有输出的唯一方法是使用<dfn id="PythonAdv-3.xhtml_derived_parameter" class="calibre18">派生参数</dfn>。具有派生参数的工具示例包括“获取计数”和“添加字段”工具。“获取计数”工具的输入参数是要素类、表或栅格，输出是行数的计数。此计数是一个标量变量，作为`Result`对象返回。该计数包含一个输出参数，是一个派生参数，不会出现在工具对话框中。工具属性确认“获取计数”工具有两个参数，但由于“行计数”变量是派生输出参数，因此它不会出现在工具对话框中。

![“获取计数”工具的工具属性对话框，显示“行计数”变量作为派生输出参数。](img/ch03_fig032.jpg)

<details id="13b"><summary>描述</summary>

标签为“行计数”，名称为“row_count”，数据类型为“长整型”，类型为“派生”，方向为“输出”。</details>

方向属性定义参数是工具的输入还是输出。方向只有两个选项：输入和输出。对于派生参数，参数方向会自动设置为输出。每个工具都应至少有一个输出参数。拥有输出参数使得工具可以在模型构建器中使用。虽然从技术上讲，脚本可以在没有输出参数的情况下运行，但为了使模型构建器工作，每个工具都需要一个输出，以便它可以作为模型中另一个工具的输入。

回到随机采样脚本工具，目前的工具对话框由单个参数组成。

![随机采样工具对话框，显示“输入要素”作为唯一参数。](img/ch13_fig033.jpg)

第二个参数由工具要创建的输出要素组成。参数属性如下：

*   标签：输出要素

*   名称：Output_Features

*   数据类型：要素图层

*   类型：必填

*   方向：输出

第三个参数由要随机选择的要素数量组成。参数属性如下：

*   标签：要素数量

*   名称：Number_of_Features

*   数据类型：长整型（Long）

*   类型：必填

*   方向：输入

使用长整型数据类型确保只输入整数值。如果输入文本或小数，工具将无法运行。必须考虑另一个参数属性，即过滤器属性。从逻辑上讲，要素数量应该是正数，而不是负数或零。过滤器属性可用于设置允许值的范围。此属性的选项有“无”、“范围”和“值列表”。单击单元格并选择“范围”选项会弹出“范围过滤器”对话框。输入最小值为 1，最大值为一个非常大的值——例如 1000000000。最大值留空不是一个选项，这意味着在这种情况下你必须选择一个任意的最大数字。

![“范围过滤器”对话框，最小值设置为 1，最大值设置为 1000000000。](img/ch13_fig034.jpg)

单击“确定”关闭“范围过滤器”对话框。参数属性现在如图所示。

![三个参数已完成。](img/LR_CC_03_04.jpg)

<details id="13"><summary>描述</summary>

随机采样工具的工具属性对话框，显示参数选项卡，三个参数（输入要素、输出要素和要素数量）的设置已完成。</details>

这些设置完成了随机采样脚本工具的工具参数。如果必须修改参数的顺序，请右键单击一行并单击“上移”或“下移”。如果必须删除参数，请右键单击一行并单击“删除”。对于随机采样脚本工具，参数的顺序和数量是正确的，无需进一步更改。单击“确定”保存工具属性。

工具对话框现在如图所示。

![随机采样工具对话框，包含三个必填参数：输入要素、输出要素和要素数量。](img/ch13_fig036.jpg)

在目前讨论的参数属性中，过滤器属性需要更多讨论。过滤器属性允许你限制为参数输入的值。有几种过滤器类型，类型取决于参数的数据类型。例如，对于长整型和双精度型数据类型，类型是“范围”和“值列表”。“范围”过滤器允许你指定最小值和最大值，“值列表”过滤器允许你指定一组特定值。这些过滤器类似于地理数据库的范围和编码值域。当数据类型是要素图层或要素类时，只有一种过滤器，称为“要素类型”。这允许你根据几何类型（包括点、折线和面要素）过滤参数的有效条目。

![“要素类型过滤器”对话框，显示“全部”、“点”、“多点”、“面”、“折线”、“注记”和“尺寸”等选项。](img/ch13_fig037.jpg)

可用的过滤器类型包括以下几种：

*   面积单位——英亩、公顷等

*   要素类型——点、折线、面等

*   字段——短整型、长整型、浮点型、双精度型、文本等

*   文件——自定义文件扩展名（例如 .csv、.txt 等）

*   线性单位——英寸、英尺、米等

*   范围——介于指定最小值和最大值之间的值

*   时间单位——秒、分钟、小时等

*   行驶模式单位类型——时间、距离、其他

*   值列表——一组特定的自定义值

*   工作空间——文件系统、本地数据库或远程数据库

大多数数据类型只有一种过滤器类型。例如，如果参数的数据类型设置为“要素类”，则唯一可能的过滤器类型是“要素类型”。许多数据类型根本没有过滤器类型。过滤器类型对哪些值是有效输入施加特定控制。仔细设置过滤器类型可以提高工具的稳健性。

还有几个参数属性尚未介绍，包括类别、依赖关系、默认值、环境和符号系统。这些属性在随机采样示例脚本工具中未使用，但它们对于某些工具可能很重要。本节将简要介绍每个属性。



`Category` 属性允许你在工具对话框中组织工具参数。你可以通过输入名称来创建自己的类别。一旦使用过某个类别，该名称就会作为其他参数的下拉选项出现。同一类别中的参数在脚本工具对话框中会被组织成一个可展开的分组。这种分组有时用于参数较多的工具。以经验贝叶斯克里金工具为例，它拥有不少于 15 个工具参数。其中几个可选参数被分组到类别中，以使工具对话框更易于阅读。

![经验贝叶斯克里金工具对话框。](img/ch13_fig038.jpg)

<details id="14"><summary>描述</summary>

对话框包含多个用于可选参数的类别，其中一个类别名为“附加模型参数”。</details>

类别中的参数可以根据需要在工具对话框中折叠或展开。

![展开的附加模型属性。](img/ch13_fig039.jpg)

<details id="15"><summary>描述</summary>

经验贝叶斯克里金工具对话框的一部分，其中“附加模型参数”类别已展开，显示该类别中的参数。</details>

`Dependency` 属性可用于输入参数和派生输出参数。在许多情况下，一个工具参数与另一个参数密切相关。例如，考虑 `Delete Field` 工具。

![显示三个必需参数的 Delete Field 工具对话框：输入表、方法和字段。](img/ch03_fig040.jpg)

第一个参数是输入表，第二个参数 `Method` 提供两个选项：`Delete Fields` 和 `Keep Fields`。只有在选择了输入表后，字段列表才会填充。

![删除字段选项列表。](img/ch03_fig041.jpg)

<details id="16"><summary>描述</summary>

Delete Field 工具对话框，其中输入表参数已填写，导致删除字段参数出现下拉选项列表。</details>

同一工具中一个参数对另一个参数的这种<dfn id="PythonAdv-3.xhtml_dependency" class="calibre18">依赖</dfn>关系是通过 `Dependency` 属性控制的。在 `Delete Field` 工具的示例中，`Field` 参数的 `Dependency` 属性被设置为输入表。

使用 `Dependency` 属性的第二个原因是处理派生输出参数。例如，当输入参数被工具修改时，派生输出参数的 `Dependency` 属性会被设置为该输入参数。在 `Delete Field` 工具的情况下，输出参数的 `Dependency` 属性被设置为输入表。

`Default` 属性允许你指定脚本工具对话框打开时参数的值。如果未指定默认值，工具对话框上的参数值将为空白。默认值通常用于布尔参数。

`Environments` 属性提供了设置默认值的另一个选项。此属性提供一个包含环境设置的下拉列表。你选择一个特定的设置，参数的默认值将从地理处理框架的环境中获取。

`Symbology` 属性允许你指定图层文件的路径。默认情况下，地理处理工具的输出会被添加到当前地图中。此行为可以通过在地理处理选项中勾选“将输出数据集添加到打开的地图”来设置。以这种方式添加的图层的符号系统遵循在 ArcGIS Pro 中向地图添加数据的常规规则——换句话说，没有自定义符号系统。`Symbology` 属性可以设置为自定义图层文件（`.lyrx`）。此选项仅适用于图层文件有意义的输出，例如要素图层、栅格、TIN 等。设置 `Symbology` 属性不会控制输出是否添加到打开的地图，因为此选项由地理处理选项控制。

## 3.7 编辑工具代码以接收参数

尽管随机样本脚本工具的工具对话框已创建，但该工具尚未准备好使用。仍然缺少的是对 Python 脚本的修改，以便在工具运行时接收工具参数。

在测试脚本工具时，你将交替运行工具和编辑脚本，直到工具按预期工作。你有几种编辑脚本的选项。

第一个选项是在工具属性窗口的“执行”选项卡上直接更改代码。编辑代码时，每个更改的行前面都会出现一个黄色图标。

![编辑脚本的第一个选项——直接在执行选项卡上。](img/ch03_figA.jpg)

单击“确定”后，更改会保存到 Python 脚本文件（`.py`）中。虽然你可以通过这种方式对代码进行小的更改，但“执行”选项卡不提供常规 Python 编辑器的功能。因此，此选项建议用于非常小的编辑。

第二个选项是在 Python 编辑器中打开 Python 脚本。你可以通过几种方式执行此操作。在工具属性窗口的“执行”面板中，单击 `在脚本编辑器中打开` 按钮。这将在默认的 Python 编辑器（通常是 IDLE）中打开 `.py` 文件。关闭工具属性窗口后，你也可以在“目录”窗格中右键单击 Python 脚本工具，然后单击 `编辑`。这也会在默认的 Python 编辑器中打开 `.py` 文件。

最后，你可以使用文件资源管理器导航到 `.py` 文件，并在你首选的 Python 编辑器中打开它。

在 ArcGIS Pro 中处理 `.py` 文件的默认 Python 编辑器是 IDLE。使用的特定应用程序是作为活动环境一部分安装的那个。

你可以在地理处理选项下更改在 ArcGIS Pro 中使用的默认 Python 编辑器。在 ArcGIS Pro 中，单击 `项目 > 选项 > 地理处理`。你也可以单击“分析”选项卡，然后单击“地理处理”组右下角的图标。你可以通过导航到应用程序来选择你的脚本编辑器。

![用于更改默认 Python 编辑器的地理处理选项。](img/ch03_figE.jpg)

例如，默认环境的 IDLE 路径是 `C:\Program Files\ArcGIS\Pro\bin\Python\envs\arcgispro-py3\Scripts\idle.exe`。运行克隆环境时，路径会有所不同。但是，如果你想使用 IDLE，则无需指定此路径，因为它是默认值。因此，你可以将此路径留空。

PyCharm 的路径通常类似于：`C:\Program Files\JetBrains\PyCharm ComMunity Edition 2023.3.2\bin\pycharm64.exe`。无论你使用哪个环境，PyCharm 的路径都是相同的，但要处理脚本，你必须在 PyCharm 中配置环境。

在 Python 编辑器中编辑脚本不会阻止脚本工具使用该脚本。因此，在测试脚本工具期间，你可以将脚本保持在 Python 编辑器中打开。从逻辑上讲，你必须将更改保存到脚本中才能生效。执行脚本工具时，工具会调用关联的脚本。此调用独立于使用 Python 编辑器。换句话说，无论你的 Python 编辑器是否打开以及脚本是否打开，都不会影响脚本工具的执行。此外，当脚本工具调用脚本时，不会向你的 Python 编辑器的交互式解释器打印任何消息。

现在考虑对脚本进行必要的更改。以下代码显示了必须修改的原始脚本部分：

```python
inputfc = "C:/Random/Data.gdb/points"
outputfc = "C:/Random/Data.gdb/random"
outcount = 5
```



脚本中硬编码的三个变量必须修改为参数，使用 `GetParameterAsText()` 或 `GetParameter()` 函数。前两个参数都是字符串，使用 `GetParameterAsText()` 函数即可处理这些值。第三个参数是数字，这意味着可以使用 `GetParameter()` 函数。修改后的代码如下：

```
inputfc = arcpy.GetParameterAsText(0)
outputfc = arcpy.GetParameterAsText(1)
outcount = arcpy.GetParameter(2)
```

`GetParameterAsText()` 函数也可用于非字符串参数，但必须将值强制转换为适当的类型。例如，第三个参数也可以按如下方式接收：

```
outcount = int(arcpy.GetParameterAsText(2))
```

重要的是要认识到，`GetParameterAsText()` 以字符串形式返回值，而 `GetParameter()` 以对象形式返回值。因此，在选择使用 `GetParameter()` 还是 `GetParameterAsText()` 时，必须基于对传递给脚本的值的良好理解。

一旦你对脚本进行了这些更改并保存了脚本文件，该工具就可以运行了，可以像任何常规地理处理工具一样使用。

![已填写参数的随机采样工具对话框。](img/ch13_fig042.jpg)

该工具根据指定的数量创建输入要素的随机选择，并将结果保存到新的要素类中。新的要素类作为要素图层添加到活动地图中。

![显示工具成功完成的随机采样工具对话框。](img/LR_CC_03_05.jpg)

工具的执行会产生消息，并在地理处理历史记录中添加一个新条目。

![确认工具成功完成并显示开始和结束时间的工具消息。](img/LR_CC_03_06.jpg)

通常，工具在第一次测试时不会完美运行，你可能会发现自己需要以迭代方式调整 Python 脚本和工具参数，直到工具按预期执行。

你也可以通过尝试输入错误或无效的参数值来测试工具的健壮性。例如，如果为要素数量输入负数会发生什么？或者，如果输入的数字大于输入要素类中的要素数量会发生什么？

## 3.8 自定义工具行为

一旦指定了脚本工具的参数，你就可以添加自定义行为。自定义行为的示例包括：

*   某些参数可能需要根据其他参数中包含的值来启用或禁用。

*   一些参数可能受益于根据其他参数中的值指定默认值。

*   警告和错误消息可能需要自定义。

工具行为可以在“工具属性”对话框的“验证”选项卡上设置。在“验证”面板中，你可以使用 Python 代码，该代码使用一个名为 `ToolValidator` 的 Python 类。`ToolValidator` 类控制工具对话框如何根据用户输入进行更改。它还用于描述工具产生的输出数据，这对于在 ModelBuilder 中使用工具非常重要。

`ToolValidator` 类使得创建更健壮的工具成为可能。此处不提供自定义工具行为的详细描述。有关 `ToolValidator` 类的详细信息可以在 ArcGIS Pro 帮助中找到，主题为“自定义脚本工具行为”和“编程 ToolValidator 类”。`ToolValidator` 类仅在脚本工具属性的“验证”面板中使用。验证代码用 Python 编写，可以使用 Python 编辑器进行编辑，但代码嵌入在工具箱中，而不是作为单独的脚本文件。

## 3.9 使用消息

将脚本作为脚本工具运行的优势之一是能够编写出现在工具对话框和地理处理历史记录中的消息。调用工具的工具和脚本也可以访问这些消息。当脚本作为独立脚本运行时，消息仅打印到交互式解释器——没有工具对话框，也没有地理处理历史记录供以后检索消息。此外，独立脚本不允许共享消息。

但是，由于脚本工具的工作方式与 ArcGIS Pro 中的任何其他地理处理工具相同，它们会自动创建消息。例如，当随机采样工具运行时，它会打印简单的消息，指示脚本何时开始运行以及何时完成。有几个 ArcPy 函数可用于编写额外的消息。这些函数包括：

*   `AddMessage()` — 用于一般信息消息（严重性 = 0）

*   `AddWarning()` — 用于警告消息（严重性 = 1）

*   `AddError()` — 用于错误消息（严重性 = 2）

*   `AddIDMessage()` — 用于警告和错误消息

*   `AddReturnMessage()` — 用于所有消息，与严重性无关

`AddReturnMessage()` 函数可用于检索先前运行的工具返回的所有消息，无论严重性如何。地理处理消息的原始严重性得以保留——例如，错误消息会作为错误消息打印。其他一些消息函数会创建自定义消息。本节将使用随机采样脚本工具来说明这些消息函数的使用。

当随机采样工具的用户输入的值超过输入要素的数量时，脚本会失败，并报告错误，如图所示。

![显示工具失败并带有详细错误和警告消息的工具消息。](img/LR_CC_03_07.jpg)

当 `outcount` 的值大于 `inlist` 的值时，`random.sample()` 函数会导致错误。错误消息有一定的信息性（“样本量大于总体或为负数”），但不够友好。特别是对于不熟悉 Python 代码的用户，该消息不是很有帮助。该消息可能具有误导性，因为它似乎指的是默认环境（`arcgispro-py3`）中 `random.py` 脚本的潜在问题。对于没有脚本经验的典型 ArcGIS Pro 用户来说，这样的消息令人困惑和沮丧。

为了使工具更健壮，可以在脚本中添加一个检查，将要选择的要素数量与输入要素的数量进行比较。输入要素的数量使用“获取计数”工具确定。这段额外的代码应跟在接收工具参数的代码块之后，如下所示：

```
fcount = arcpy.GetCount_management(inputfc)[0]
if outcount > int(fcount):
```

当要选择的要素数量超过输入要素的数量时，使用 `AddError()` 函数返回自定义消息：

```
 arcpy.AddError("The number of features to be selected "
                   "exceeds the number of input features.")
```

发生此错误时，脚本应结束。可以使用以下代码结束脚本：

```
 sys.exit(1)
```

退出代码 1 表示存在问题，这就是脚本结束的原因。当脚本正常结束时使用退出代码 0。这行代码还需要在脚本顶部添加 `import sys`。

当要选择的要素数量不超过输入要素的数量时，脚本应照常继续，如下所示：

```
else:
    <rest of script>
```

更新后的脚本现在如图所示。

![更新后的 random_sample.py 脚本。](img/LR_CC_03_09.jpg)

<details id="17"><summary>描述</summary>

IDLE 中的脚本窗口显示了 `random_sample.py` 脚本，其中包含根据文本对代码的更新，包括接收参数和检查输入要素数量与要选择的要素数量。</details>



当对脚本进行这些更改后，如果要选择的要素数量超过输入要素数量，工具就会失败。

![随机采样失败。](img/LR_CC_03_08.jpg)

<details id="18"><summary>描述</summary>

随机采样工具对话框中，要选择的要素数量设置为 5000，导致出现“随机采样失败”消息。</details>

错误消息向用户提供了关于工具失败原因的具体反馈。

![工具消息显示开始和结束时间、“执行失败”消息，以及根据文本的自定义消息。](img/LR_CC_03_10.jpg)

即使工具失败，给用户的反馈也更具体，不会弹出与 Python 代码相关的、可能引起误解的消息。

不同的场景可能不会导致错误，但需要警告或其他类型的消息。例如，对于随机采样工具，如果要选择的要素数量与输入要素数量相同会怎样？这个数字不会导致工具失败，但工具实际上只是复制了输入要素而没有进行任何更改。可以使用`AddWarning()`函数来报告警告消息：

```python
if outcount == int(fcount):
    arcpy.AddWarning("The number of features selected "
                     "is the same as the number of input features. "
                     "This means the tool created a copy of the "
                     "input features without creating a sample.")
```

此代码添加到脚本末尾，但在`else`块内。

警告消息不会阻止工具完成，但工具对话框会报告工具已完成但带有警告，如图所示。

![随机采样工具对话框的下半部分，显示消息：“随机采样已完成但带有警告。”](img/ch13_fig049.jpg)

“查看详情”链接会显示自定义消息，如图所示。

![工具消息显示开始和结束时间以及根据文本的自定义消息。](img/LR_CC_03_11.jpg)

使用`AddIDMessage()`函数可以实现另一级别的控制。此函数使得在脚本工具中使用系统消息成为可能。该函数的语法如下：

```
AddIDMessage(message_type, message_ID, {add_argument1},
             {add_argument2})
```

消息类型可以设置为`ERROR`、`INFORMATIVE`或`WARNING`。消息 ID 号表示特定的 Esri 系统消息。根据消息的不同，可能需要额外的参数。在以下示例代码中，如果输出要素类已存在，则生成消息 ID 号为 12 的错误消息：

```python
import arcpy
infc = arcpy.GetParameterAsText(0)
outfc = arcpy.GetParameterAsText(1)
if arcpy.Exists(outfc):
    arcpy.AddIDMessage("ERROR", 12, outfc)
else:
    arcpy.CopyFeatures_management(infc, outfc)
```

错误消息 12 的语法是

```
000012: <value> already exists
```

此消息有一个参数，在此情况下是要素类的名称。

有超过 1000 个消息代码，ArcGIS Pro 帮助页面没有所有消息的单一列表。您可以在帮助页面中输入消息代码来查看描述，但无法浏览和搜索消息描述。在 Python 中，您可以使用`arcpy.GetIDMessage()`函数来获取与特定消息 ID 关联的描述，如下所示：

```python
import arcpy
m_id = 12
print(arcpy.GetIDMessage(m_id))
```

结果是

```
%s already exists
```

模运算符（`%`）是文件名的占位符。

为了使此信息更有用，您可以构建一个包含所有消息 ID 及其关联字符串值的字典，如下所示：

```python
import arcpy
dict_id = {}
for k in range(1000000):
    v = arcpy.GetIDMessage(k)
    if v:
        dict_id[k] = v
```

错误代码由六位数字组成，从 1 到 999999，这就是为什么`range`函数的参数设置为 1000000。并非所有可能的数字都是有效的错误代码，这就是为什么只有当消息有值时才将其添加到字典中。字典创建后，您可以搜索感兴趣的系统消息。例如，以下代码打印所有字符串中包含 JSON 的系统消息：

```python
for k,v in dict_id.items():
    if "JSON" in v:
        print(k, v)
```

结果打印如下：

```
1303 Invalid JSON in WebMap.
1451 Unable to parse service configuration JSON.
2092 Failed to export diagram layer definition to JSON.
...
```

在脚本工具中使用系统消息可以将您的工具与 ArcGIS Pro 的地理处理框架进行额外集成，尽管筛选特定的消息代码可能很繁琐。

## 3.10 处理独立脚本和工具的消息

Python 脚本可以作为独立脚本或作为工具运行。消息处理方式对两者略有不同。但是，脚本可以设计为处理这两种场景。独立脚本无法查看消息，必须将它们打印到交互式解释器。对于工具，使用`AddError()`等函数而不是打印消息，以确保消息出现在地理处理环境中，包括地理处理历史。标准做法是编写一个消息处理例程，将消息同时写入交互式解释器和地理处理环境，对前者使用`print()`函数，对后者使用 ArcPy 函数如`AddError()`、`AddWarning()`和`AddMessage()`。

## 3.11 自定义工具进度信息

当工具运行时，其进度信息可以采取多种形式。进度对话框的外观可以使用 ArcPy 进度器或进度指示器函数进行控制。ArcPy <dfn id="PythonAdv-3.xhtml_progressor" class="calibre18">进度器</dfn>函数包括以下内容：

*   `SetProgressor()`—设置进度器类型

*   `SetProgressorLabel()`—更改进度器的标签

*   `SetProgressorPosition()`—按增量移动步骤进度器

*   `ResetProgressor()`—重置进度器

进度器有两种类型：默认和步骤。在默认类型中，进度器连续来回移动，但不能清楚地指示进度。进度器上方的标签提供有关当前地理处理操作的信息。

![默认进度器示例。](img/ch13_fig051.jpg)

在步骤进度器中，显示完成的百分比。在处理大型数据集时，此信息可能很有用。

![步骤进度器示例，完成 50%。](img/ch13_fig052.jpg)

进度器类型使用`SetProgressor()`函数设置。此函数建立一个进度器对象，允许将进度信息传递给工具对话框。工具对话框的外观可以使用默认进度器或步骤进度器进行控制。

此函数的语法如下：

```
SetProgressor(type, {message}, {min_range}, {max_range},
              {step_value})
```

进度器`type`是默认或步骤。`message`是工具执行开始时出现的进度器标签。其余三个参数仅用于步骤进度器，表示起始值、结束值和步长间隔。在典型的步骤进度器中，起始值设置为 0，结束值设置为地理处理操作中完成的步骤数，步长间隔设置为 1。



`SetProgressorLabel()` 函数用于更新进度器的标签，该标签通常是每个步骤特有的唯一字符串。`SetProgressorPosition()` 函数用于根据已完成步骤的百分比，以增量方式移动步骤进度器。这些函数通常结合使用，以便在每次增量时更新标签。工具执行完成后，可以使用 `ResetProgressor()` 函数将进度器重置到其原始位置。此函数仅在需要单独显示进度的第二系列步骤时使用。工具完成后无需重置进度器的位置。

以下示例脚本演示了步骤进度器的使用。该脚本与一个脚本工具相关联，该工具将所有 shapefile 从一个工作空间复制到地理数据库。使用了步骤进度器，步骤数量源自列表中的要素类数量。在 `for` 循环中，标签更改为正在复制的 shapefile 的名称，复制完成后，步骤进度器按增量移动。脚本如下：

```python
import arcpy
import os
arcpy.env.workspace = arcpy.GetParameterAsText(0)
outworkspace = arcpy.GetParameterAsText(1)
fclist = arcpy.ListFeatureClasses()
fcount = len(fclist)
arcpy.SetProgressor("step", "Copying shapefiles to geodatabase...", 
                    0, fcount, 1)
for fc in fclist:
    arcpy.SetProgressorLabel(f"Copying {fc}...")
    fcdesc = arcpy.Describe(fc)
    outfc = os.path.join(outworkspace, fcdesc.baseName)
    arcpy.CopyFeatures_management(fc, outfc)
    arcpy.SetProgressorPosition()
```

运行脚本会显示一个步骤进度器，显示已完成的百分比。该百分比根据步骤进度器参数计算得出——即步骤在完成时会自动转换为百分比。

![步骤进度器显示 25% 完成，并显示消息“正在复制 rivers.shp。”](img/ch13_fig053.jpg)

一个重要的考虑因素是步骤进度器中使用的步骤数量。在许多脚本中，事先并不知道需要处理多少个要素、要素类、字段或记录。例如，使用搜索游标的脚本可能会遍历数百万条记录。如果每次迭代算作一步，进度对话框将需要更新数百万次，这可能会严重降低性能。因此，可能需要在脚本中包含一个部分，用于确定迭代次数（要素、要素类、行或其他情况），然后根据迭代次数确定适当的步骤数量。确定步骤数量的代码示例可在 ArcGIS Pro 帮助主题“控制脚本工具的进度器”中找到。

## 要点回顾

*   尽管 Python 脚本可以在 ArcGIS Pro 之外作为独立脚本运行，但在 ArcGIS Pro 内创建自定义工具具有许多好处。工具允许脚本更紧密地集成到 ArcGIS Pro 地理处理框架中。工具还使得与可能没有 Python 使用经验的其他人共享工作流变得更加容易。

*   你可以通过两种方式开发在 ArcGIS Pro 中使用 Python 的工具：脚本工具和 Python 工具箱。脚本工具使用 ArcGIS 用户界面的元素创建，而 Python 工具箱则完全在 Python 中创建。

*   脚本工具可以在工具箱（`.atbx`）中创建，并引用一个单独的 Python 脚本文件（`.py`），该文件在工具运行时被调用。

*   为了使工具可用且有效，必须创建脚本工具参数。创建工具参数包括在脚本工具属性中设置参数，以及在脚本中包含接收参数值的代码。脚本工具参数定义了工具对话框的外观。

*   有效的工具具有精心设计的参数。每个参数都有几个属性，包括数据类型，例如要素类、表、值、字段或其他。参数属性提供了对每个参数允许输入的详细控制。这种控制确保从脚本工具对话框传递到脚本的参数符合预期。

*   所有脚本工具都应具有输出，以便该工具可以在 ModelBuilder 和其他工作流中使用。有时实现输出的唯一方法是使用派生参数，这些参数不会出现在工具对话框中。

*   可以使用 `ToolValidator` 类进一步自定义工具行为。

*   可以使用各种消息函数来编写出现在工具对话框和地理处理历史中的消息。进度器的外观也可以修改。如果工具可能执行多次迭代，此进度指示器尤其相关。

## 关键术语

*   注释
*   自定义行为
*   依赖关系
*   派生参数
*   硬编码值
*   进度器
*   Python 工具箱
*   标量
*   脚本工具
*   独立脚本
*   工具对话框

## 复习题

*   与使用独立 Python 脚本相比，使用自定义工具有哪些好处？

*   描述创建脚本工具的步骤。

*   在创建脚本工具时，需要注意哪些工具属性？

*   为了将独立脚本用作脚本工具的一部分，必须对代码进行哪些更改？

# 第 4 章 Python 工具箱

## 4.1 简介

本章介绍如何创建 Python 工具箱。Python 工具箱提供了创建 Python 脚本工具的替代方案。一个 Python 工具箱可以包含一个或多个工具。从用户的角度来看，Python 工具箱中的工具就像常规地理处理工具一样工作。脚本工具的许多好处也适用于 Python 工具箱中的工具。从开发者的角度来看，最大的区别在于 Python 工具箱完全用 Python 编写。这一特性使得 Python 工具箱成为那些在开发工具和编写 Python 脚本方面更有经验的人的首选方法。本章描述了在 Python 工具箱中创建工具的步骤，包括如何定义参数。

## 4.2 创建和编辑 Python 工具箱

Python 工具箱是一个扩展名为 `.pyt` 的 Python 文件。使用 `.pyt` 文件扩展名意味着 ArcGIS Pro 会自动将该文件识别为 Python 工具箱。一个 Python 工具箱由一个或多个工具组成。这意味着如果你的 Python 工具箱包含多个工具，它们都是同一个 `.pyt` 文件中相同 Python 代码的一部分。

要在 ArcGIS Pro 中创建新的 Python 工具箱，请在目录中右键单击要创建它的文件夹，然后单击“新建” > “Python 工具箱”。

![弹出窗口打开，显示你可以在 ArcGIS Pro 中创建的新元素，包括 Python 工具箱。](img/ch14_fig001.jpg)

此步骤将创建一个具有默认名称的新 Python 工具箱。

![具有默认名称和 .pyt 文件扩展名的新 Python 工具箱，其中列出了一个工具。](img/ch14_fig002.jpg)



Python 工具箱的符号类似于 ArcGIS Pro 中常规工具箱的符号，但其前方会显示一个小的脚本图标。系统还会添加一个具有默认名称的新工具。你也可以通过右键单击“工具箱”文件夹并点击“新建 Python 工具箱”来创建一个新的 Python 工具箱。你可以在“目录”窗格中重命名 Python 工具箱。

系统添加了一个名为 Tool 的默认工具，但这个默认工具只是一个临时占位符。双击该工具会弹出工具对话框，但此时该工具没有任何参数。

![没有参数的默认工具对话框。](img/ch14_fig004.jpg)

当创建新的 Python 工具箱时，ArcGIS Pro 会从头开始创建一个基本模板。这就是为什么你通常应该在 ArcGIS Pro 内部创建新的 Python 工具箱，而不是从 Python 编辑器中的一个新的空脚本文件开始。或者，你可以将模板中的代码复制到你自己的脚本文件中。

要查看模板并开始修改代码，请右键单击 Python 工具箱，然后点击“编辑”。此步骤会在 ArcGIS Pro 中配置的默认脚本编辑器中打开 `.pyt` 文件的内容。请注意，你正在编辑的是 Python 工具箱本身以及属于该工具箱的所有工具——而不是单个工具的代码。回想一下，在创建 Python 脚本工具时，每个脚本工具都有其关联的脚本，因此你需要分别编辑每个工具的代码，而不是自定义工具箱的代码。在 Python 工具箱中，所有工具的代码都位于单个 `.pyt` 文件中。

当你通过在 ArcGIS Pro 中右键单击 Python 工具箱并点击“编辑”来打开 `.pyt` 文件时，会使用 ArcGIS Pro 中配置的默认脚本编辑器。这通常是 IDLE，除非你在“地理处理选项”下指定了不同的编辑器。你也可以直接在 Python 编辑器中打开 `.pyt` 文件。但请记住，`.pyt` 文件格式通常不被你的操作系统识别为 Python 文件。这意味着要在 PyCharm 等 Python 编辑器中处理 `.pyt` 文件，你通常必须启动应用程序并从应用程序内部打开 `.pyt` 文件，而不是依赖操作系统中的快捷方式和文件关联。

新 Python 工具箱的模板如下图所示。

![IDLE 中的脚本窗口，显示了 Python 工具箱的模板代码。](img/ch14_fig006.jpg)

使用此模板的详细信息将在本章后面介绍。此时，重要的是要认识到代码位于 `.pyt` 文件中，而不是具有 `.py` 扩展名的常规脚本文件中。`.pyt` 文件是一个文本文件，就像 `.py` 文件一样，因此可以在常规文本编辑器中打开。然而，在 Python 编辑器中，具有 `.pyt` 扩展名的文件并不总是被识别为 Python 文件类型。虽然 IDLE 将 `.pyt` 文件识别为 Python 代码，但许多其他 IDE（包括 PyCharm）则不然。当 IDE 不将 `.pyt` 文件的内容识别为常规 Python 代码时，将没有语法高亮或其他代码处理功能。

你可以暂时将 `.pyt` 文件另存为 `.py` 文件来克服此限制，但要在 ArcGIS 中测试 Python 工具箱，你必须将其改回 `.pyt`，这很麻烦。然而，一些 Python 编辑器允许你将 `.pyt` 文件与 Python 文件关联。在 PyCharm 中，打开 `.pyt` 文件后，点击“文件” > “文件属性” > “与文件类型关联”。在“注册新文件类型关联”对话框中，确保文件模式设置为 `.pyt`，并在“在 PyCharm 中打开匹配文件”的选项中选择 Python。

![PyCharm 中的“注册新文件类型关联”对话框，用于将 .pyt 文件与 Python 文件关联。](img/ch04_fig008.jpg)

一旦你点击“确定”，`.pyt` 文件就会被识别为 Python 代码，你就可以使用 PyCharm 的一些功能，包括语法高亮和错误检查。在 PyCharm 中，你还可以通过点击“文件” > “设置” > “编辑器” > “文件类型”来查看和修改关联的文件类型。

![PyCharm 中的“设置”对话框，显示“编辑器 > 文件类型”面板，其中 .py、.pyw 和 .pyt 文件显示为 Python 文件。](img/ch04_fig009.jpg)

无论使用哪种 IDE，请记住你无法从 Python 编辑器中运行 `.pyt` 文件。你只能通过在 ArcGIS Pro 内部使用 Python 工具箱中的工具来测试代码。

现在让我们仔细看看模板代码。Python 工具箱代码包含一个名为 `Toolbox` 的 Python 类，该类定义了工具箱的特征。这部分代码如下：

```python
class Toolbox:
    def __init__(self):
        """Define the toolbox (the name of the toolbox is the name of  
        the .pyt file)."""
        self.label = "Toolbox"
        self.alias = "toolbox"
        # List of tool classes associated with this toolbox
        self.tools = [Tool]
```

`Toolbox` 类包含一个名为 `__init__()` 的方法，该方法定义了 Python 工具箱的属性。这些属性包括别名和标签。别名只能包含字母和数字，不能有空格或其他字符。

本章使用与第 3 章相同的随机采样工具示例进行说明。通常，你不会为同一个工具开发脚本工具和 Python 工具箱，但使用相同的示例脚本便于比较。`Toolbox` 类的第一部分如下：

```python
class Toolbox:
    def __init__(self):
        self.label = "Random Sampling Tools"
        self.alias = "randomsampling"
```

当你修改 `.pyt` 文件时，可以在 ArcGIS Pro 中检查更改是否生效。确保在 Python 编辑器中保存你的 `.pyt` 文件并刷新你的目录视图。例如，在进行之前的更改后，右键单击 Python 工具箱并点击“属性”。

![Python 工具箱的工具箱属性，显示名称、标签和别名的条目。](img/ch14_fig010.jpg)

你无法直接在 ArcGIS Pro 中更改这些属性，因为更改只能通过编辑 `.pyt` 文件来完成。无需在 Python 编辑器中关闭 `.pyt` 文件，但请确保在 ArcGIS Pro 中检查结果之前保存你的编辑。

如果你的代码包含错误——例如，为别名使用了无效字符——你将在工具箱属性中看到结果，如下图所示。许多其他错误则不那么容易识别。

![Python 工具箱的工具箱属性，显示错误消息，因为别名包含空格。](img/LR_CC_02.jpg)

`Toolbox` 类的下一个属性至关重要。模板代码是

```python
self.tools = [Tool]
```

`self.tools` 属性包含一个列表，其中列出了工具箱中定义的所有工具。模板只包含一个工具，默认情况下称为 `Tool`。每个工具在 `.pyt` 文件中被创建为一个类，其第一部分如下：

```python
class Tool:
    def __init__(self):
        """Define the tool (tool name is the name of the class)."""
        self.label = "Tool"
        self.description = ""
```

类的名称必须与 `Toolbox` 类的 `self.tools` 属性中使用的工具名称相对应。这些类的命名遵循 Python 中类的常规命名约定——即每个单词首字母大写，中间没有空格。`Tool` 类包含一个名为 `__init__()` 的方法，该方法定义了工具的属性。这些属性包括 `self.label` 和 `self.description`。工具的名称由类本身的名称确定。标签是在 ArcGIS Pro 中作为工具显示名称出现的内容，而工具名称则允许你从另一个脚本或工具中调用该工具。



`__init__()` 方法还有一个在模板中未显示的属性。`self.category` 属性使得在 Python 工具箱内将工具组织成工具集成为可能。设置工具属性时，只需包含那些被赋予值的属性，其他属性可以省略。

对于随机采样工具，目前的代码如下：

```
class Toolbox:
    def __init__(self):
        self.label = "Random Sampling Tools"
        self.alias = "randomsampling"
        self.tools = [RandomSample]
class RandomSample:
    def __init__(self):
        self.label = "Random Sample"
```

此代码更新了工具在 ArcGIS Pro 中的显示，如图所示。

![一个名为“Random Sample”的 Python 工具箱工具。](img/LR_CC_03.jpg)

`Tool` 类除了 `__init__()` 方法外，还包含其他几个方法。尽管它们都在模板中列出，但并非所有方法都是必需的。以下简要描述了这些方法中的每一个，并说明它们是否是必需的。本章后面的章节将更详细地探讨这些方法。

*   `getParameterInfo()` — 可选。定义工具参数，类似于脚本工具的“参数”面板。
*   `isLicensed()` — 可选。允许你设置工具是否有执行许可。
*   `updateParameters()` — 可选。用于工具参数的内部验证。
*   `updateMessages()` — 可选。用于工具参数验证产生的消息。
*   `execute()` — 必需。这是工具的源代码，实际任务在此执行，类似于脚本工具中的脚本文件。

要在 Python 工具箱内创建一个功能完整的工具，需要以下三个方法：(1) `__init__()`，用于定义工具的属性；(2) `getParameterInfo()`，用于定义工具参数；(3) `execute()`，用于执行工具的实际任务。从技术上讲，工具可以在没有 `getParameterInfo()` 方法的情况下运行（因为它是可选的），但不使用此方法意味着工具对话框没有参数，这意义不大。接下来的章节将提供关于如何设置 `getParameterInfo()` 和 `execute()` 方法的详细信息。其他函数提供了额外的功能，但工具运行并非必需。

到目前为止的示例只使用了一个工具。单个 Python 工具箱可以包含多个工具。要创建多个工具，`self.tools` 属性被赋值为一个工具列表，并且每个工具都重复 `Tool` 类。基本结构如下：

```
class Toolbox:
    def __init__(self):
        self.label = "My Cool Tools"
        self.alias = "mycooltools"
        self.tools = [CoolTool1, CoolTool2]
class CoolTool1:
    def __init__(self):
        self.label = "Cool Tool 1"
    def getParameterInfo(self)
        # 参数定义
    def execute(self, parameters, messages):
        # 源代码
class CoolTool2:
    def __init__(self):
        self.label = "Cool Tool 2"
    def getParameterInfo(self)
        # 参数定义
    def execute(self, parameters, messages):
        # 源代码
```

此结构说明了与脚本工具的另一个关键区别。在 Python 工具箱中，所有工具的代码都位于同一个 `.pyt` 文件中，而在包含多个脚本工具的自定义工具箱中，每个脚本工具都关联其自己的 Python 脚本文件。

## 4.3 定义工具和工具参数

与脚本工具一样，Python 工具箱中的工具必须具有参数才有用。在 Python 工具箱中，工具参数使用 `getParameterInfo()` 方法定义。每个参数都创建为一个 `Parameter` 对象。`Parameter` 类的语法如下：

```
Parameter({name}, {displayName}, {direction}, {datatype}, 
          {parameterType}, {enabled}, {category}, {symbology}, 
          {multiValue})
```

此类的每个参数对应于工具参数的一个属性。请注意，没有一个类参数是必需的，但逻辑上需要其中几个来创建有意义的工具参数。除了 `enabled` 和 `multiValue` 是布尔值外，所有这些类参数都是字符串。因为典型的工具参数可能需要几个这样的类参数，并且它们的值（通常是字符串）可能很长，所以通常使用替代表示法，其中每个类参数单独占一行。单个输入工具参数的通用示例如下所示：

```
def getParameterInfo(self):
    param0 = arcpy.Parameter(
        displayName="Input Features",
        name="in_features",
        datatype="GPFeatureLayer",
        parameterType="Required",
        direction="Input")
```

因为所有类参数都是命名的，所以在语法中不需要使用相同的顺序，并且如果未使用某个类参数，则不需要包含它。前面的表示法依赖于隐式行延续。因为类参数被一对括号包围，所以开括号之后的所有行都被读取为单行代码，直到闭括号。实际上，前面的代码与以下代码相同：

```
def getParameterInfo(self):
    param0 = arcpy.Parameter(displayName="Input Features", 
name="in_features", datatype="GPFeatureLayer", 
parameterType="Required", direction="Input")
```

使用新行分隔每个类参数来分解语法使代码更易于阅读和编辑，但这种风格不是必需的。然而，几乎所有已发布的 Python 工具箱示例都使用这种风格。

`Parameter` 类用于创建 `Parameter` 对象，该对象被赋值给一个变量。变量可以按任何名称命名（在变量名规则范围内），但许多示例使用 `param0`、`param1`、`param2` 等名称。编号从零开始，因为此系统便于使用索引号，正如本节后面将清楚的那样。一个常用的替代方法是使用与参数的 `name` 属性相似或相同的变量。你使用的变量命名风格是个人偏好问题。

一旦创建了参数对象，就可以定义其他属性。例如，回想一下在创建脚本工具时使用 `Filter` 属性。当应用于要素图层时，`Filter` 属性使得设置允许的要素类型（例如，点、折线或面）成为可能。在定义 Python 工具箱中的工具属性时，可以使用类似的方法。过滤器使用 `Parameter` 类的 `filter` 属性设置。此属性使用 ArcPy 中的 `Filter` 类，该类允许你使用创建脚本工具时使用的相同过滤器。过滤器的两个选项是 `list` 和 `type`。例如，以下代码在工具参数上设置过滤器，以便只能选择折线：

```
param0.filter.list = ["Polyline"]
```

总之，通过为使用该类的语法中包含的某些参数提供值来创建 `Parameter` 对象。一旦对象被创建，就可以使用对象的属性为其他属性赋值。这些属性在对象首次创建时未被赋值。

除了 `filter`，其中一些属性包括 `displayOrder`（工具在工具对话框中的显示顺序）、`parameterDependencies`（指示参数之间的依赖关系）和 `value`（参数的值）。除了属性，`Parameter` 对象还有几个方法，这些方法大多用于消息。

一旦定义了工具参数，`getParameterInfo()` 方法的最后一步是将参数作为列表返回，如下所示：

```
parameters = [parm0, param1, ...]
return parameters
```



回到随机采样工具的示例，以下是第一个参数的定义方式：

```python
def getParameterInfo(self):
    input_features = arcpy.Parameter(
        name="input_features",
        displayName="Input Features",
        datatype="GPFeatureLayer",
        parameterType="Required",
        direction="Input")
    parameters = [input_features]
    return parameters
```

这仅仅是第一个参数，但它有助于确认目前的代码运行正常。返回 ArcGIS Pro，双击随机采样工具以打开工具对话框。

![显示输入要素参数的随机采样工具对话框。](img/LR_CC_04.jpg)

你也可以通过打开工具属性来检查参数属性。在 Python 工具箱中右键单击随机采样工具，然后单击“属性”。在“参数”面板中单击以查看参数属性。

![随机采样工具的工具属性对话框，显示包含输入要素参数属性的“参数”面板。](img/LR_CC_05.jpg)

与创建脚本工具时的结果相比，结果看起来完全相同。区别在于所有属性都是使用 Python 代码创建的，而不是使用“工具属性”对话框。你无法在对话框内对这些属性进行任何更改，因为 Python 工具箱文件在 ArcGIS Pro 内是只读的。

随机采样工具的第二个参数是输出要素图层或要素类。参数定义如下：

```python
output_features = arcpy.Parameter(
    name="output_features",
    displayName="Output Features",
    datatype="GPFeatureLayer",
    parameterType="Required",
    direction="Output")
```

随机采样工具的第三个参数是要选择的要素数量。参数定义如下：

```python
no_of_features = arcpy.Parameter(
    name="number_of_features",
    displayName="Number of Features",
    datatype="GPLong",
    parameterType="Required",
    direction="Input")
```

为了使工具参数被识别，必须返回它们的值。按如下方式更新最后两行代码：

```python
parameters = [input_features, output_features, no_of_features]
return parameters
```

工具对话框现在开始看起来像一个完成的工具，如图所示。

![包含三个参数的随机采样工具对话框：输入要素、输出要素和要素数量。](img/LR_CC_06.jpg)

你可能还记得第 3 章，有一个参数属性仍然缺失。要素数量必须是大于 1 的正整数，这需要使用过滤器。过滤器通过`Parameter`对象的`filter`属性访问。参数的数据类型限制了可以使用哪些过滤器。对于整数，`Range`和`ValueList`都是有效的过滤器类型，因此你必须先设置类型，然后设置该类型要使用的值。代码如下：

```python
no_of_features.filter.type = "Range"
no_of_features.filter.list = [1, 1000000000]
```

你可以检查工具参数的属性以确认已应用范围过滤器，尽管你将无法查看过滤器的值。

![随机采样工具的工具属性对话框，其中为要素数量参数添加了范围过滤器。](img/LR_CC_07.jpg)

到目前为止，Python 工具箱的完整代码如下。注意`filter`属性的代码位于创建要素数量参数的代码行之后，并且具有相同的缩进。

```python
import arcpy
class Toolbox:
    def __init__(self):
        self.label = "Random Sampling Tools"
        self.alias = "randomsampling"
        self.tools = [RandomSample]
class RandomSample:
    def __init__(self):
        self.label = "Random Sample"
        self.description = ""
    def getParameterInfo(self):
        input_features = arcpy.Parameter(
        name="input_features",
        displayName="Input Features",
        datatype="GPFeatureLayer",
        parameterType="Required",
        direction="Input")
    output_features = arcpy.Parameter(
        name="output_features",
        displayName="Output Features",
        datatype="GPFeatureLayer",
        parameterType="Required",
        direction="Output")
    no_of_features = arcpy.Parameter(
        name="number_of_features",
        displayName="Number of Features",
        datatype="GPLong",
        parameterType="Required",
        direction="Input")
    no_of_features.filter.type = "Range"
    no_of_features.filter.list = [1, 1000000000]
    parameters = [input_features, output_features, no_of_features]
    return parameters
```

代码也以图形形式提供，作为正确代码组织和缩进的参考。图中的代码包含空行以提高可读性。

![IDLE 中的脚本窗口，显示 My Python Toolbox.pyt 文件，其中包含与文本中相同的代码，但添加了空行以提高可读性。](img/LR_CC_08.jpg)

到目前为止，创建工具参数的一个关键方面被忽略了。注意`datatype`属性被设置为`GPFeatureLayer`和`GPLong`。尽管这些数据类型的含义是直观的（即分别是要素图层和长整型），但它们的名称与创建脚本工具时“数据类型”属性选项列表中使用的名称不同。这种差异可能导致混淆。创建脚本工具时，你可以滚动列表直到找到感兴趣的数据类型，而无需担心类型的准确名称。在 Python 工具箱中为工具参数定义数据类型属性时，必须输入正确的数据类型值。存在超过 150 种数据类型。表 4.1 显示了一些最常见数据类型的小样本。第一列显示了创建脚本工具时数据类型下拉列表中出现的值，而第二列显示了在 Python 工具箱中指定工具参数的数据类型属性时应使用的值。

表 4.1. Python 工具箱中的参数数据类型

| 数据类型 | datatype 属性的关键字 | 描述 |
| --- | --- | --- |
| 地址定位器 | `DEAddressLocator` | 用于地理编码的数据集，存储地址属性、关联索引和定义将地点的非空间描述转换为空间数据的过程的规则。 |
| 面积单位 | `GPArealUnit` | 面积单位类型和值，例如平方米或英亩。 |
| 布尔值 | `GPBoolean` | 布尔值。 |
| 坐标系 | `GPCoordinateSystem` | 一个参考框架，例如由一组点、线和/或面以及一组用于定义二维和三维空间中点位置的规则组成的 UTM 系统。 |
| 数据集 | `DEDatasetType` | 相关数据的集合，通常分组或存储在一起。 |
| 日期 | `GPDate` | 日期值。 |
| 双精度 | `GPDouble` | 以双精度、64 位值存储的任何浮点数。 |
| 要素类 | `DEFeatureClass` | 具有相同形状类型（点、多点、折线和面）的空间数据集合。 |
| 要素数据集 | `DEFeatureDataset` | 共享公共地理区域和相同空间参考系统的要素类集合。 |
| 要素图层 | `GPFeatureLayer` | 对要素类的引用，包括符号系统和渲染属性。 |
| 字段 | `Field` | 表中存储单个属性值的列。 |
| 文件 | `DEFile` | 磁盘上的文件。 |
| 文件夹 | `DEFolder` | 指定磁盘上存储数据的位置。 |
| 图层 | `GPLayer` | 对数据源的引用，例如 shapefile、coverage、地理数据库要素类或栅格，包括符号系统和渲染属性。 |




| 图层文件 | DELayer | 图层文件存储图层定义，包括符号系统和渲染属性。 |
| 线性单位 | GPLinearUnit | 线性单位类型和值，例如米或英尺。 |
| 长整型 | GPLong | 整数值。 |
| 地图 | GPMap | ArcGIS Pro 地图。 |
| 栅格波段 | DERasterBand | 栅格数据集中的一个图层。 |
| 栅格数据图层 | GPRasterDataLayer | 栅格数据图层。 |
| 栅格数据集 | DERasterDataset | 由一个或多个栅格构建的单一数据集。 |
| 栅格图层 | GPRasterLayer | 对栅格的引用，包括符号系统和渲染属性。 |
| Shapefile | DEShapefile | Shapefile 格式的空间数据。 |
| 空间参考 | GPSpatialReference | 用于存储空间数据集的坐标系，包括空间域。 |
| SQL 表达式 | GPSQLExpression | 用于定义和操作关系数据库中数据的语法。 |
| 字符串 | GPString | 文本值。 |
| 表 | DETable | 表格数据。 |
| 表视图 | GPTableView | 用于查看和编辑目的的表格数据表示，存储在内存或磁盘上。 |
| 文本文件 | DETextfile | 文本文件。 |
| 值表 | GPValueTable | 值列的集合。 |
| 工作空间 | DEWorkspace | 容器，例如地理数据库或文件夹。 |

大多数 `datatype` 属性类似于创建脚本工具时数据类型下拉列表中的术语，但没有空格，并以 `DE`（数据元素）或 `GP`（地理处理）为前缀。完整列表可在 ArcGIS Pro 帮助页面“在 Python 工具箱中定义参数数据类型”中找到。

## 4.4 使用源代码

到目前为止完成的步骤创建了工具对话框，但工具尚未准备好运行。必须添加执行任务的代码。此代码被称为工具主体的<dfn id="PythonAdv-4.xhtml_source_code" class="calibre18">源代码</dfn>——其余代码用于定义工具及其参数，并自定义工具行为。回想一下，对于 Python 脚本工具，必须使用 `GetParameterAsText()` 和 `GetParameter()` 函数修改脚本，以接收用户在工具对话框中输入的参数值。

Python 工具箱中工具的源代码位于 `execute()` 方法中。此方法具有用于处理参数和消息的参数：

```python
def execute(self, parameters, messages):
```

参数 `parameters` 指的是在 `getParameterInfo()` 方法中定义的参数列表。每个参数的值使用 `Parameter` 对象的 `valueAsText()` 或 `value()` 属性从此列表中获取。以下代码展示了一个包含两个参数的通用示例：

```python
def execute(self, parameters, messages):
    in_fc = parameters[0].valueAsText
    out_fc = parameters[1].valueAsText
```

变量名不必与在 `getParameterInfo` 方法中分配给参数的名称相同。

考虑一下这对于示例随机采样工具是如何工作的。回想一下第 3 章讨论的执行感兴趣任务的原始独立脚本，如下图所示。

![IDLE 中的脚本窗口，显示独立 random_sample.py 脚本的代码。](img/ch14_fig018.jpg)

整个脚本代表源代码，并被复制到 `execute()` 方法中。必须修改变量的硬编码值。具体来说，必须修改以下代码行，以便使用 `valueAsText()` 和 `value()` 属性获取值：

```python
inputfc = "C:/Random/Data.gdb/points"
outputfc = "C:/Random/Data.gdb/random"
outcount = 5
```

修改后的代码如下：

```python
inputfc = parameters[0].valueAsText
outputfc = parameters[1].valueAsText
outcount = parameters[2].value
```

前两个参数值使用 `valueAsText` 作为字符串接收，第三个参数使用 `value` 作为整数接收。

原始脚本中的一些元素可以放在 Python 工具箱文件的顶部，包括导入模块和设置环境属性。`.pyt` 文件的顶部现在如下：

```python
import arcpy
import random
```

原始脚本的其余部分，包括已经讨论过的修改，成为 `execute()` 方法中工具的源代码。为了显示目的，在删除注释和空行后，这部分代码如下：

```python
def execute(self, parameters, messages):
    inputfc = parameters[0].valueAsText
    outputfc = parameters[1].valueAsText
    outcount = parameters[2].value
    inlist = []
    with arcpy.da.SearchCursor(inputfc, "OID@") as cursor:
        for row in cursor:
            id = row[0]
            inlist.append(id)
    randomlist = random.sample(inlist, outcount)
    desc = arcpy.da.Describe(inputfc)
    fldname = desc["OIDFieldName"]
    sqlfield = arcpy.AddFieldDelimiters(inputfc, fldname)
    sqlexp = f"{sqlfield} IN {tuple(randomlist)}"
    arcpy.Select_analysis(inputfc, outputfc, sqlexp)
```

方法末尾不需要返回，因为结果隐含在输出参数中——即工具将结果保存到新的要素类，并将其作为活动地图中的要素图层返回。如果某些工具不将任何内容保存到磁盘或不返回用于活动地图的对象，则可能需要指定要返回的值。

此时，工具已完成并准备使用。你可以在 ArcGIS Pro 中测试该工具，以确认工具对话框按预期工作，并且输出正确。工具对话框看起来像任何其他地理处理工具。

![随机采样工具对话框，已填写三个参数：输入要素，points；输出要素，points_Sample；以及要素数量，5。](img/LR_CC_09.jpg)

工具执行会在地理处理历史中创建一个条目，并附带相关消息。

![工具消息确认随机采样工具成功完成，显示开始和结束时间。](img/LR_CC_10.jpg)

消息可能涉及运行脚本，这与运行脚本工具时报告的消息相同。但请记住，正在运行的“脚本”不是单独的 `.py` 文件，而是 Python 工具箱文件中此工具的 `execute()` 方法内的代码。然而，从用户的角度来看，使用工具的体验是相同的。

`Tool` 类还包括几个尚未使用的方法，包括 `isLicensed()`、`updateParameters()` 和 `updateMessages()`。所有这些方法都是可选的，这意味着你可以保留它们在模板中不修改，或者完全从代码中删除它们。在这三个方法中，`updateParameters()` 方法最重要，因为它提供了对工具参数行为以及参数如何相互交互的额外控制。有关如何使用此方法的详细信息在 ArcGIS Pro 帮助主题“在 Python 工具箱中自定义工具行为”中有更深入的解释。

## 4.5 比较脚本工具和 Python 工具箱

脚本工具和 Python 工具箱都可以用于使用 Python 创建自定义工具。你使用的方法在很大程度上取决于个人偏好。然而，了解一些相似之处和不同之处很重要。

首先，两种方法都会生成集成到地理处理框架中的工具。工具对话框的工作方式与标准工具相同，并且工具可以在脚本和模型中使用。




其次，在组织结构方面，脚本工具是自定义工具箱（`.atbx`）的一部分，每个脚本工具都关联一个 Python 脚本文件（`.py`）。工具对话框的设计使用 ArcGIS Pro 的界面元素完成，这些信息存储在 `.atbx` 文件中。相比之下，单个 Python 工具箱可以包含多个工具，但所有代码都存储在单个 `.pyt` 文件中。此外，工具对话框的设计完全通过 Python 代码实现。

第三，脚本文件和 Python 工具箱都可以使用 Python 编辑器进行编辑，但 `.pyt` 文件默认不被识别为 Python 文件，因此需要对你的 IDE 进行自定义配置。这一差异也影响调试过程，因为 IDE 只能调试 `.py` 文件。

第四，与脚本工具和 Python 工具箱关联的代码都可以使用密码进行保护。

第五，脚本工具和 Python 工具箱的文档编写方式类似。第 5 章将讨论此主题。

## 需要记住的要点

*   Python 工具箱为创建 Python 脚本工具提供了一种替代方案。从用户的角度来看，Python 工具箱中的工具就像常规地理处理工具一样工作。从开发者的角度来看，最大的区别在于 Python 工具箱完全用 Python 编写。这一特性使得 Python 工具箱成为那些在工具开发方面更有经验的人的首选方法。

*   Python 工具箱是一个具有 `.pyt` 扩展名的 Python 文件，ArcGIS Pro 会自动识别它。单个 Python 工具箱可以包含一个或多个工具。ArcGIS Pro 中 Python 工具箱的名称就是 `.pyt` 文件的名称。

*   新建 Python 工具箱时提供的基本模板是开始编写代码的有用方式。在 Python 工具箱中，所有工具的代码都位于单个 `.pyt` 文件中。

*   一些 Python IDE（包括 PyCharm）可以配置为将 `.pyt` 文件识别为 Python 代码，这有助于编写正确的语法。但是，你无法从 IDE 运行 `.pyt` 文件，只能通过在 ArcGIS Pro 中使用 Python 工具箱内的工具来测试代码。

*   Python 工具箱的代码包含一个 `Toolbox` 类，该类定义了工具箱的特征，包括工具列表。代码还包含每个工具的 `Tool` 类，类的名称与特定工具相对应。

*   每个 `Tool` 类包含多个方法，包括用于定义工具属性的 `__init__()`、用于设置工具参数的 `getParameterInfo()` 以及用于执行工具实际任务的 `execute()`。设置工具参数需要仔细考虑，特别是每个参数的数据类型。

*   脚本工具和 Python 工具箱都可以用于使用 Python 创建自定义工具。你使用的方法在很大程度上取决于个人偏好。然而，了解一些相似之处和不同之处非常重要。

## 关键术语

*   <dfn class="calibre18">隐式行延续</dfn>

*   <dfn class="calibre18">Python 工具箱</dfn>

*   <dfn class="calibre18">源代码</dfn>

## 复习题

*   什么是 Python 工具箱？

*   描述使用 Python 工具箱创建自定义工具的步骤。

*   Python 工具箱的代码中包含哪些类，它们各自的作用是什么？

*   在 Python 工具箱的代码中，执行每个工具实际任务的代码位于何处？

*   脚本工具和 Python 工具箱之间有哪些相似之处和不同之处？

# 第 5 章 共享工具

## 5.1 简介

ArcGIS Pro 地理处理框架旨在促进工具的共享。自定义工具箱和 Python 工具箱可以添加到项目中，并集成到常规工作流中。自定义工具箱可以包含任意数量的工具，包括模型工具和脚本工具。脚本工具可以通过分发工具箱文件（`.atbx`）、旧版工具箱文件（`.tbx`）以及关联的 Python 脚本（`.py`）来共享。然而，共享脚本工具面临几个障碍。

主要障碍之一是脚本创建者可用的资源可能与共享脚本工具的用户可用的资源不同。这些资源包括项目、数据集、脚本、图层文件以及工具使用的任何其他文件。另一个障碍是这些资源在本地计算机或网络上的组织方式。路径在共享工具时是一个持续存在的问题。尽管共享 Python 工具箱因所有代码都可以驻留在单个 `.pyt` 文件中而变得容易，但其中一些相同的障碍也适用于 Python 工具箱。

本章提供了关于如何分发工具的指南，包括如何构建通常与共享工具一起分发的文件结构。还讨论了共享工具的替代方法，包括使用地理处理包和 Web 工具。地理处理包通过自动将数据、工具和支持文件整合到单个文件中进行共享，使得共享自定义工具变得相对容易。

## 5.2 选择分发工具的方法

为与他人共享而开发的工具可以从简单到复杂不等。最简单的情况是一个包含一个或多个脚本工具的单个自定义工具箱文件，或一个单个 Python 工具箱文件，没有额外的文件。在一个更典型的示例中，共享工具可以由一个包含多个脚本的工具箱文件或一个 Python 工具箱文件和一些文档组成。一个更复杂的示例包含一个工具箱文件、多个脚本、文档、用于符号系统的图层文件、示例数据和其他资源。第 5.4 节介绍了这些文件的推荐文件夹结构。

共享工具最常见的方法之一是简单地将所有文件以其原始文件夹结构提供。这通常涉及使用文件压缩实用程序创建包含文件夹及其内容的单个 zip 文件。然后可以将此 zip 文件发布到网上或通过电子邮件发送。收件人可以下载文件并提取内容以访问各个文件夹和文件。然后将工具箱添加到项目中以访问工具。

共享工具也可以通过其他几种方式完成。如果用户可以访问相同的本地网络，则可以将包含工具的文件夹复制到所有用户都可访问的文件夹中。可以直接从网络添加工具箱，无需将任何文件复制到用户的计算机。另一种选择是将工具发布为地理处理包或 Web 工具，然后可以通过本地网络或 ArcGIS Online 进行共享。

方法在很大程度上取决于工具创建者与预期用户之间的关系，以及用户的软件和技能。例如，如果工具主要是为同一组织内的其他人使用而开发的，则在本地网络上提供工具可能是最有效的方法。要向广泛的用户群体提供工具，使用 zip 文件可能是最方便的。

还有其他几个考虑因素会影响如何共享工具，包括输入和输出数据的位置以及工具所需的许可产品和扩展模块。例如，在 zip 文件方法中，任何工具数据都必须与工具一起打包，因为典型用户无法访问本地网络上的数据。

## 5.3 处理许可问题



使用 zip 文件方法分发的工具将在用户的计算机上运行，而该计算机可能没有运行这些工具所需的产品或许可证。因此，脚本应包含检查所需产品级别（`ArcGIS Pro Basic`、`Standard` 或 `Advanced`）和扩展许可证（`ArcGIS 3D Analyst™`、`ArcGIS Spatial Analyst™` 等）的逻辑。为便于使用共享工具，必须在工具的文档中说明所需的产品级别和扩展。

## 5.4 使用标准文件夹结构共享工具

推荐使用标准文件夹结构（例如图中的示例）以便于共享自定义工具。虽然没有强制要求使用此特定结构，但它提供了一个良好的起点。

![一个名为 Tools 的文件夹的目录视图，其中包含 Data、Doc、Layers 和 Scripts 子文件夹。](img/FolderStructure_p119.jpg)

根文件夹（即本例中的 `Tools`）包含一个或多个自定义工具箱（`.atbx` 文件），其中可能包括模型工具和脚本工具，或一个或多个 Python 工具箱。自定义工具箱也可以位于地理数据库内，但 `.atbx` 文件应位于 `Tools` 文件夹中。

`Data` 文件夹包含示例数据集，用户可以在尝试在自己的数据上使用工具之前，使用这些数据集来了解工具的功能。工具执行时也可能需要某些数据，例如查找表，这些数据也包含在此文件夹中。许多模型工具和脚本工具使用工作空间，可以在 `Data` 文件夹或单独的 `Scratch` 文件夹中提供用于临时数据的默认文件地理数据库（`scratch.gdb`）。分发 ArcGIS Pro 文档（`.aprx` 文件）是可选的，但如果示例数据集是共享工具的一部分，这可能会有所帮助。

`Doc` 文件夹用于工具文档，应清楚说明运行工具所需的产品级别和扩展。根文件夹中通常包含一个 `README` 文件（`readme.txt`），用于解释工具的工作原理，通常包括工具必须如何安装的特殊说明、工具创建者的联系信息、版本号等。更详细的用户手册可以作为 Microsoft Word 或 PDF 文件在 `Doc` 文件夹中提供。经验丰富的 Python 编码人员可能会打开实际的脚本，并从脚本中的注释和代码中学习。然而，许多其他用户可能永远不会查看脚本，而只使用工具对话框。良好的文档确保用户无需打开实际脚本即可充分利用工具，并理解其功能及局限性。

`Layers` 文件夹包含单独的图层文件（`.lyr` 或 `.lyrx`），用于为输出分配符号系统，以便在 ArcGIS Pro 项目中使用。可以指导用户自行应用此符号系统，也可以将其编码到脚本中。

`Scripts` 文件夹包含脚本工具中使用的 Python 脚本。对于仅包含一个或多个 Python 脚本的相对简单的工具，可能不需要单独的 `Scripts` 文件夹，`.py` 文件直接放在根文件夹中。脚本也可以嵌入到工具箱中，在这种情况下，没有单独的脚本文件。

其他相关文件可能包括脚本库、动态链接库（`DLL`）、文本文件、XML 文件、图像和可执行文件，例如 `.exe` 和 `.bat`（批处理）文件。

此处讨论的结构只是众多可能结构中的一种。本节使用一些已发布工具的示例来展示工具作者使用的一些典型结构。所有示例均从 [www.arcgis.com](https://www.arcgis.com) 下载。您可以通过按名称搜索工具来获取实际工具。

`Angle to Points` 工具使用最简结构。该工具由一个包含两个脚本工具的工具箱文件（`.atbx`）组成。脚本工具的代码嵌入在工具箱文件中，这意味着没有单独的 `.py` 文件。代码嵌入将在本章后面的章节中介绍。该工具箱不包含示例数据或单独的文档文件。

![包含两个脚本工具的 Angle to Points 工具箱。](img/ch5figA.jpg)

`Average Lines` 工具使用更复杂的文件结构。该工具由一个包含一个脚本工具的工具箱文件（`.atbx`）组成。脚本工具的代码作为 `.py` 文件提供在子文件夹（`script_src`）中。一个图层文件（`.lyrx`）提供在子文件夹（`symbol`）中，用于为工具的输出设置符号系统。该工具箱不包含示例数据或单独的文档文件。

![包含一个脚本工具的 Average Lines 工具箱。](img/ch5figB.jpg)

Esri 应用程序原型实验室的 `Distributive Flow Lines` 工具由一个包含单个工具的 Python 工具箱、根文件夹中包含示例数据的文件地理数据库、一个包含工具基本描述的 `readme.txt` 文件以及指向在线资源的链接（用于解释工具功能）组成。

![一个名为 Distributive Flow Lines 的 Python 工具箱的目录视图，其中包含支持文件，包括一个包含示例数据的地理数据库。](img/ch15_fig003.jpg)

第 1 章讨论的 `Terrain Tools` 代表了更复杂的文件结构，因为这些工具使用了许多不同的文件。

![Terrain Mapping 工具箱的目录视图，其中包含多个包含支持文件的子文件夹。](img/ch15_fig004.jpg)

根文件夹中的单个自定义旧版工具箱文件（`.tbx`）包含 14 个脚本工具。根文件夹中的 `readme.txt` 文件提供了工具的基本描述，包括对文档和示例数据集的引用。`Doc` 文件夹中提供了作为 PDF 文件的综合用户手册。`Samples` 文件夹包含用于练习使用工具的数据集，包括用于开始使用示例的地图文档（`.mxd`）。这些 `.mxd` 文件可以导入到 ArcGIS Pro 中，并且这些工具设计为与 ArcGIS Desktop 10.*x* 和 ArcGIS Pro 配合使用。与每个工具关联的 Python 脚本位于 `Scripts` 文件夹中。为协助创建输出的符号系统，还单独的文件夹中提供了一组自定义颜色渐变和图层文件。其他支持文件位于 `SkyLuminance` 文件夹中。

这些示例说明，已发布的工具采用了多种文件夹和文件结构。没有单一的必需结构，最合适的文件夹结构在很大程度上取决于必须随特定工具附带的文件的性质。通常，必要的文件应易于定位，这可以通过为文件和文件夹使用有意义的名称来实现。

## 5.5 处理路径

路径是处理数据和工具不可或缺的一部分。当共享工具时，路径变得尤为重要，因为如果没有正确记录文件的位置，工具将无法运行。

如果您使用过 ArcGIS Pro 来创建项目或工具，您可能熟悉绝对路径和相对路径。绝对路径也称为完整路径。它们以驱动器字母开头，后跟冒号，然后是文件夹和文件名——例如，`C:\Data\streams.shp`。相对路径是指相对于当前文件夹的位置。



考虑以下示例，其中两个 shapefile 位于 `C:\AllData\Shapefiles\Final` 文件夹中：`boundary.shp` 和 `locations.shp`。相对于彼此，除了文件名外，无需知道路径。现在考虑一个示例，其中你想运行一个使用 shapefile `locations.shp` 和 `floodzone.shp` 的工具。这些文件位于两个不同的文件夹中，因此它们的相对路径是 `Final\locations.shp` 和 `Project\floodzone.shp`。更高级别的文件夹——即 `AllData\Shapefiles`——对于相对于彼此定位文件是不需要的。

![根文件夹 C:\AllData 及其子文件夹。](img/FolderStructure_p122.jpg)

<details id="19"><summary>描述</summary>

一个名为 `C:\AllData` 的根文件夹的目录视图，包含各种子文件夹，其中包括 `Shapefiles\Final`，其中包含名为 `boundary.shp` 和 `locations.shp` 的 shapefile。</details>

使用相对路径使得移动或重命名文件夹成为可能。例如，如果 `AllData` 文件夹被重命名为 `Data`，所有相对路径保持不变。同样，如果驱动器从 `C` 修改为 `E`，所有相对路径也保持不变。

相对路径的一个限制是它们不能跨多个磁盘驱动器。如果某些文件位于 `C` 驱动器，而另一些位于 `E` 驱动器，则只有绝对路径才能保留所有文件的正确位置。

绝对路径和相对路径都可以在模型工具和脚本工具中使用，但通常，共享工具应依赖于相对路径。

旧版工具箱（`.tbx`）包含一个“使用相对路径存储工具”的选项。选中此选项时，与每个脚本工具关联的脚本文件（`.py`）使用相对路径。未选中该选项时，则使用绝对路径。例如，如果 `.tbx` 文件的路径是 `C:\Tools\NewTools.tbx`，而工具箱内脚本工具的 `.py` 文件路径是 `C:\Tools\copy_fcs.py`，由于文件位于同一根文件夹（即 `C:\Tools`），你可以使用相对路径。相反，如果 `.py` 文件的路径是 `C:\Scripts\copy_fcs.py`，则需要使用绝对路径。编辑旧版工具箱时，需要仔细考虑如何设置此属性。

当前工具箱（`.atbx`）以不同方式管理路径。如果 `.py` 文件与 `.atbx` 文件位于同一文件夹（或位于存储 `.atbx` 文件的子文件夹中），则使用相对路径。例如，`C:\Tools\Project.atbx` 和 `C:\Tools\copy_fcs.py`。当 `.py` 文件位于不同位置时，则使用绝对路径。例如：`C:\Tools\Project.atbx` 和 `C:\Scripts\copy_fcs.py`。创建和编辑当前工具箱（`.atbx`）时，你应该了解你的文件相对于彼此的位置。然而，与旧版工具箱不同，没有工具属性来指定使用相对路径还是绝对路径，因为它由工具箱管理。

相对路径是相对于工具箱文件所在的当前文件夹。这不仅适用于脚本文件，也适用于示例数据集、工具文档中引用的文件、用于符号属性的图层文件以及样式表。

在脚本中使用路径时，了解这如何影响工具执行非常重要。例如，如果脚本使用图层文件（`.lyrx`）为工具输出应用符号，你应该避免使用该文件的绝对路径。当你共享该工具时，其他用户不太可能使用相同的文件夹结构，绝对路径将不再正确。将工具箱移动到不同的文件夹结构不会改变脚本中的路径，因为 ArcGIS Pro 不会检查和修改代码。使用相对路径的解决方案将在下一节中介绍。

在回顾了路径的使用之后，值得在共享工具的背景下重新审视相对路径。对于此讨论，使用本章前面讨论的相同示例文件夹结构，如图所示。

![名为 Tools 的文件夹的目录视图副本，包含子文件夹 Data、Doc、Layers 和 Scripts。](img/FolderStructure_p119.jpg)

在此示例中，脚本工具将引用 `Scripts` 文件夹中的脚本。它还可能引用 `Doc` 文件夹中的工具文档。脚本本身可能引用 `Data` 和 `Layers` 文件夹中的数据。如果保持标准文件夹结构并使用相对路径，当脚本工具与另一个用户共享时，这些引用将继续有效。如果包含脚本工具的工具箱文件（`Toolbox.atbx`）被移动到与其他文件夹和文件分离的不同位置，则脚本工具调用的脚本文件将无法找到，脚本将无法工作。工具对话框将打开，但在执行工具时，将出现以下错误消息：

```
ERROR 000576: Script associated with this tool does not exist.
Failed to execute (<toolname>).
```

因此，为了使脚本工具正常工作，必须保持文件夹结构。避免此错误的另一个解决方案是将脚本嵌入工具箱，而不是使用单独的 `.py` 文件。嵌入脚本将在本章后面的章节中更详细地解释。

## 5.6 查找数据和工作空间

通常，如果你的脚本将作为脚本工具或 Python 工具箱与他人共享，最好避免在脚本中使用硬编码路径。相反，路径是从工具对话框上的参数派生的，并将这些路径传递给脚本。对于脚本工具，脚本使用 `GetParameterAsText()` 和 `GetParameter()` 函数读取这些参数。

然而，有时需要使用硬编码路径来定位文件。例如，可能需要一个现有的图层文件来设置输出参数的符号。或者工具可能需要使用查找表。根据信息的性质，它可能已经包含在脚本中（例如，查找表可以编码为 Python 字典），但这并非总是可能。因此，即使某些文件不是作为用户指定的参数提供的，它们也可能是工具运行所必需的。相反，这些文件由脚本作者提供，并作为共享工具的一部分分发。遵循前面建议的文件夹结构，可以将这些文件放在 `Data` 文件夹中，从而使得数据文件可以相对于脚本的位置被找到。如果必要的文件是用于符号的图层文件，也可以使用单独的 `Layer` 文件夹。文件的确切位置并不重要——重要的是它们可以从脚本内部被定位。

可以使用以下代码找到脚本的路径：

```python
scriptpath = sys.path[0]
```

或：

```python
scriptpath = os.getcwd()
```

运行此代码将生成一个包含脚本完整路径但不包含脚本本身名称的字符串。如果脚本运行所需的文件位于 `Data` 文件夹中（根据建议的文件夹结构），可以使用 Python 模块 `os.path` 来创建指向数据的路径。



到目前为止使用的文件夹结构可以作为一个示例。`Tools` 文件夹包含共享工具，包括根文件夹中的工具箱、`Scripts` 文件夹中的脚本以及 `Data` 文件夹中的数据文件。脚本工具启用了相对路径，因此 `Tools` 文件夹可以被移动，甚至重命名，脚本工具仍然能够正常工作。为了运行，脚本需要一个名为 `lookup` 的地理数据库表，该表位于 `Data` 文件夹中名为 `TestData.gdb` 的文件地理数据库中。表和地理数据库的名称可以在脚本中硬编码，因为脚本的作者同时也是表的作者和 `Data` 文件夹的创建者。但是，不应在脚本中硬编码绝对路径，而应使用相对路径：`\Data\TestData.gdb\lookup`。这将使 `Tools` 文件夹能够移动到任何位置，而脚本工具的用户不会受限于脚本作者最初使用的绝对路径。

脚本中引用 `lookup` 表的代码如下：

```python
import arcpy
import os
toolpath = os.getcwd()
tooldatapath = os.path.join(toolpath, "Data")
datapath = os.path.join(tooldatapath, "TestData.gdb", "lookup")
```

请注意，脚本中硬编码了三个元素：地理数据库表的实际文件名、文件地理数据库以及数据所在的文件夹。这些元素由工具的作者创建，因此可以在脚本中硬编码，因为它们不依赖于用户输入。

某些工具可能需要使用临时工作空间来写入中间数据。虽然可以在脚本中设置特定的临时工作空间，但这样的工作空间不可靠，因为脚本工具不应包含自己的地理数据库来写入结果。一个稳健的解决方案是使用临时 GDB 环境设置，它指向一个文件地理数据库的位置。此位置可以使用 `arcpy.env` 类的 `scratchGDB` 属性来访问。此属性是只读的，此环境设置的主要目的是在脚本和模型中使用。使用临时 GDB 是可靠的，因为当脚本工具运行时，保证此地理数据库存在。用户可以在 ArcGIS Pro 中指定临时工作空间，但如果未设置临时工作空间，则临时 GDB 默认为当前用户的文件夹。

你可以通过在 Python IDE 的交互式窗口中运行以下代码来检查临时 GDB 的位置：

```python
>>> import arcpy
>>> print(arcpy.env.scratchGDB)
```

结果如下：

```
C:\Users\<username>\AppData\Local\Temp\scratch.gdb
```

在 Python 窗口中运行相同的代码会显示与当前项目关联的默认临时 GDB，如下所示：

```
C:\Users\<username>\AppData\Local\Temp\ArcGISProTemp………\scratch.gdb
```

无论位置如何，此文件地理数据库都保证存在。地理数据库的位置和名称不应在脚本中硬编码，但如有必要，可以使用 `arcpy.env.scratchGDB` 获取。将输出写入临时 GDB 使你的脚本具有可移植性，因为你不需要在运行时验证它是否存在。

硬编码路径通常使用的另一个场景是使用图层文件来符号化输出。考虑本章前面提到的 Terrain Tools。文件结构如图所示。

![包含 LayerFiles 子文件夹的 Terrain Tools 目录视图，其中有一个名为 Illuminated Contours.lyr 的图层文件。](img/ch15_fig009.jpg)

原始工具包含 14 个脚本工具和数十个图层文件，但此处仅显示一个脚本工具和一个图层文件作为示例。脚本 `IllumContours.py` 位于 `Scripts` 文件夹中，而脚本中引用的图层文件位于 `LayerFiles` 文件夹中。在脚本中，对图层文件的引用设置如下：

```python
# set the symbology
scriptPath = sys.path[0]
one_folder_up = os.path.dirname(scriptPath)
toolLayerPath = os.path.join(one_folder_up, "LayerFiles")
lyrFile = os.path.join(toolLayerPath, "Illuminated Contours.lyr")
```

这是使用相对路径的一个很好的例证。脚本的位置用于查找 `Scripts` 文件夹的父文件夹。然后，通过组合此父文件夹和 `LayerFiles` 文件夹来获取图层文件的路径。图层文件是在脚本中使用硬编码文件夹和文件名的最常见原因之一。如果脚本工具的作者仔细考虑了相对路径的使用，并且脚本工具的用户不更改文件夹结构以及文件夹和文件的名称，那么它就能很好地工作。

尽管前面的示例使用了脚本工具，但相同的方法也可以用于 Python 工具箱。

## 5.7 嵌入脚本、密码保护工具

创建脚本工具时，通常在脚本工具属性中引用 Python 脚本文件，并单独提供脚本文件，通常放在根文件夹或单独的 `Scripts` 子文件夹中。提供脚本文件允许用户清楚地看到正在使用哪些脚本，并且可以打开脚本查看代码。同样，通过共享 Python 工具箱，用户可以打开 `.pyt` 文件查看代码。

脚本也可以嵌入到自定义工具箱中。代码随后包含在工具箱中，不再需要单独的脚本文件。这种方法可以使工具的管理和共享更加容易。

你可以使用工具属性将脚本嵌入到工具中。右键单击感兴趣的脚本工具，然后单击“属性”。你可以在“执行”面板中查看与脚本工具关联的 Python 脚本文件。除非脚本已经嵌入，否则脚本文件的位置显示在顶部。

![Random Sample 工具的工具属性，显示了脚本文件的路径。](img/ch5figC.jpg)

你可以通过单击脚本文件位置左侧的工具箱图标来嵌入脚本。执行此操作后，脚本文件的位置将显示为……已嵌入……。

![已嵌入的 Random Sample 脚本工具。](img/ch5figD.jpg)

一旦脚本嵌入到工具中，就可以共享工具箱而无需将脚本作为单独的文件包含在内。换句话说，只需共享 `.atbx` 文件就足够了，脚本工具运行时不需要提供单独的 `.py` 文件。但是，当脚本嵌入时，原始脚本并未被删除——它只是被复制并嵌入到工具中。

当脚本嵌入时，代码仍然出现在工具属性的“执行”选项卡下。你可以直接在代码框中编辑 Python 代码。你也可以通过单击“在脚本编辑器中打开”按钮在 Python IDE 中打开 Python 代码。这将在默认编辑器（通常是 IDLE）中打开一个临时脚本文件。你可以对脚本进行更改，当你保存脚本并退出编辑器时，更改将嵌入到工具中。

嵌入脚本是减少需要管理和共享的文件数量的一种有用方法，它还减少了一些处理相对路径和绝对路径的复杂性。但是，嵌入不适用于使用多个脚本的脚本工具。例如，与脚本工具关联的脚本可能引用工具执行所需的其他脚本，通常称为“辅助”脚本。嵌入仅适用于与脚本工具关联的主脚本，而不适用于辅助脚本。在这种情况下，你不应嵌入主脚本，而应在共享工具箱时提供所有必要的 `.py` 文件。



你可以通过点击绿色箭头图标将嵌入的代码导出为 Python 脚本文件。这允许你将代码保存为单独的 `.py` 文件。然后，你可以在 Python 集成开发环境中处理该代码。当你以这种方式导出嵌入的代码时，工具属性将指向保存的 `.py` 文件。代码仍然会出现在工具属性中，但你现在看到的是 `.py` 文件的内容，而不是嵌入的代码。当你点击 `在脚本编辑器中打开` 按钮时，`.py` 文件会打开，并且它不再是一个临时文件。

常规脚本文件无法设置密码保护。如果你共享包含单个 `.py` 文件的工具，任何用户都可以使用 Python 编辑器或文本编辑器打开这些脚本。用户可以修改代码或将其复制用于自己的脚本。事实上，这个特性是使用 Python 如此吸引人的原因之一。然而，有时脚本的内容可能需要隐藏，例如登录凭据和其他敏感信息。如果你需要为脚本文件设置密码保护，可以先嵌入脚本，然后点击锁图标设置密码。

![随机样本脚本工具的工具属性对话框，前面显示设置密码对话框。](img/ch15_fig012.jpg)

设置密码不会影响脚本工具的执行。

因为 Python 工具箱由单个 `.pyt` 文件组成，所以不需要嵌入单独的脚本文件来减少文件数量。为了防止用户查看 Python 工具箱的内容，你可以<dfn id="PythonAdv-5.xhtml_encrypt" class="calibre18">加密</dfn>该文件。在 ArcGIS Pro 的目录窗格中，右键单击 Python 工具箱并点击 `加密`。

点击 `加密` 会弹出设置密码对话框。如警告消息所示（如图所示），设置密码会覆盖现有的未加密文件，因此你应该先备份 Python 工具箱。因为 Python 工具箱由单个文件组成，你无法像为脚本工具设置密码那样为单个工具设置密码，你只能加密整个 Python 工具箱。另一方面，你无法加密自定义工具箱，只能加密工具箱内的单个脚本工具。

![Python 工具箱的设置密码对话框。](img/ch15_fig013.jpg)

要解密加密的 Python 工具箱，请右键单击 Python 工具箱并点击 `解密`。加密和解密也可以分别使用 ArcPy 的 `EncryptPYT()` 和 `DecryptPYT()` 函数来完成。

## 5.8 为工具编写文档

共享工具时，良好的文档很重要。文档包括工具开发的背景信息以及工具工作原理的具体细节。文档还可以解释特定的概念，这些概念对其他用户来说可能是新的。

许多编码人员在脚本内部提供关于 Python 脚本如何工作的详细注释。虽然这是良好的做法，但请记住，共享工具的用户可能没有 Python 经验。使用 Python 开发工具的好处之一是，完成的工具在外观和感觉上与其他任何地理处理工具相同。因此，你不应该仅依赖脚本内部的注释来解释工具的使用方法。

工具文档是使用与数据集和其他项目相同的元数据创建工具创建的。你可以为工具箱和单个工具创建文档，这适用于包含脚本工具的自定义工具箱和 Python 工具箱。

要编辑工具箱或工具的元数据，请右键单击它并点击 `编辑元数据`，这将打开该工具箱或工具的元数据。

![采样工具工具箱 (Sampling Tools.tbx) 的元数据，包括标题、缩略图、标签和摘要等条目。](img/ch15_fig014.jpg)

你可以上传缩略图图像、输入标签、提供摘要，并输入其他几条描述性信息。点击屏幕顶部的 `保存` 按钮以保存你的编辑。

为工具箱和工具编写文档的选项相似，但有几个重要区别。工具的元数据包括语法和代码示例部分。

![工具元数据，包含语法和代码示例部分。](img/ch15_fig015.jpg)

语法部分尤其重要，因为它提供了使工具对话框更具信息性的机会。以 `随机样本` 工具为例。可以如图所示输入对话框说明。

![Number_of_Features 的对话框说明。](img/ch15_fig016.jpg)

<details id="20"><summary>描述</summary>

`Number_of_Features` 参数的对话框说明，内容为：“要从输入要素中选择的要素数量。该数量需要是大于零且小于输入要素数量的整数。”</details>

当元数据保存后，它就成为工具文档的一部分，并作为工具对话框的一部分使用。当工具对话框打开时，将鼠标悬停在工具参数左侧的蓝色信息图标（小写 *i*）上，会弹出对话框说明。

![悬停在信息图标上时弹出的窗口。](img/ch15_fig017.jpg)

<details id="21"><summary>描述</summary>

`随机样本` 工具对话框，弹出窗口显示了来自元数据的 Number of Features 参数的对话框说明。</details>

许多用户可能不会花时间查看单独文件或源代码中的详细文档，但他们可能会欣赏直接从工具对话框获取对话框说明。

在大多数情况下，脚本工具和 Python 工具箱的文档编写方式相同，但有一个重要区别，与元数据的存储位置有关。对于包含一个或多个脚本工具的自定义工具箱，元数据作为 `.atbx` 文件的一部分存储。在那里存储元数据意味着当你通过编辑元数据为工具箱或工具编写文档时，不会创建额外的文件。另一方面，Python 工具箱由具有 `.pyt` 文件扩展名的文本格式组成，这种格式不允许保存元数据。相反，元数据存储在与 Python 工具箱或单个工具同名的单独 XML 文件中。

考虑以下具有单个工具的 Python 工具箱示例。

![名为 SamplingTools.pyt 的 Python 工具箱，包含一个名为 Random Sample 的工具。](img/ch15_fig018.jpg)

将文档作为元数据的一部分进行编辑，会为 Python 工具箱生成一个名为 `<ToolboxName>.pyt.xml` 的 XML 文件，并为每个工具生成一个名为 `<ToolboxName>.<ToolName>.pyt.xml` 的 XML 文件。当你开始编辑元数据时，这些文件会自动创建。

![SamplingTools.pyt 的元数据包括 SamplingTools.pyt.xml 和 SamplingTools.RandomSample.pyt.xml。](img/ch15_fig019.jpg)

这种存储元数据的方法可能导致文件名过长。它也可能导致混淆。例如，在 Windows 的文件资源管理器中，你可以选择显示或不显示文件扩展名。当不显示文件扩展名时，XML 文件看起来像 `.pyt` 文件，即使默认的文件关联正确识别了文件类型。

![不显示文件扩展名时，XML 文件看起来像 .pyt 文件，因为它们名称末尾内置了“.pyt”。](img/ch15_fig020.jpg)

因此，建议显示文件扩展名。在文件资源管理器中，你可以在 `查看` 选项卡下勾选 `文件名扩展名` 选项。

共享带有文档的 Python 工具箱时，XML 文件也必须一起共享。如果省略了 XML 文件，Python 工具箱将继续像以前一样工作，但元数据中将没有文档。

还有其他方式提供文档，可以在脚本本身内或磁盘上，如下所示：



## 5.9 示例工具：Terrain Tools

本节通过一个示例来回顾共享工具文件的组织结构以及相关文档。示例中的 Terrain Tools 在第 1 章已介绍，并在本章前面部分被引用。Terrain Tools 是一组脚本工具集合，提供了在 ArcGIS 中表示地形和表面的改进方法。这些工具以自定义工具箱文件的形式分发，可在 ArcGIS Desktop 1.3 及更高版本中使用，并可导入到 ArcGIS Pro 1.0 及更高版本中。

可以通过在 arcgis.com 上搜索 "Terrain Tools Sample" 来下载一个 zip 文件。解压后，其文件组织结构与建议的文件夹结构非常相似。

![Terrain Tools 文件夹的目录视图，包含多个子文件夹。](img/ch15_fig021.jpg)

单个 `.tbx` 文件包含 14 个脚本工具。相关的 Python 脚本文件位于 `Scripts` 文件夹中。`Samples` 文件夹包含用于测试工具的数据集、每个工具的输出示例，以及用于查看这些示例的地图文档（`.mxd`）文件。地图文档可以导入到 ArcGIS Pro 中。大多数工具会将输出添加到当前地图，而 `LayerFiles` 文件夹包含图层文件（`.lyr`），用于为这些要素图层或栅格图层提供符号化。额外的颜色渐变表位于一个单独的文件夹中。

`Doc` 文件夹中提供了一份详细的 PDF 手册。该手册包含工具的背景介绍、工具附带文件的说明，以及每个工具的详细解释。

![Terrain Tools 手册中关于 Illuminated Contours 工具的描述摘录。](img/ch15_fig022.jpg)

工具文档也作为每个工具的元数据提供。例如，`Illuminated Contours` 工具包含多个工具参数，点击每个参数的信息图标会显示一个简短的描述。

![Illuminated Contours 工具对话框。](img/ch15_fig023.jpg)![显示 Contour Interval 参数简短描述的弹出窗口。](img/ch15_fig024.jpg)

点击工具对话框右上角的帮助图标，会显示该工具的详细描述，其内容与 PDF 文档中的信息一致。

![从手册中复制的 Illuminated Contours 工具描述的弹出窗口。](img/ch15_fig025.jpg)

最后，脚本本身也以注释的形式包含了文档。

![`illumContours.py` 脚本顶部包含作者注释的部分。](img/ch15_fig026.jpg)

Terrain Tools 相对复杂。在 14 个工具中，每个关联的脚本通常有大约 100 行代码。一些底层算法也很高级，依赖于研究人员和制图师社区发表的技术。用户手册长达 66 页。尽管具有这种复杂性，但一致的文档和示例使得这些工具易于使用。

此外，由于提供了所有原始源代码，您可以从代码中学习并根据自己的需要进行修改。

## 5.10 创建地理处理包

到目前为止描述的分发共享工具的方法虽然稳健，但也比较繁琐。它通常需要您手动将数据、工具和支持文件整合到一个文件夹中。作为替代方案，ArcGIS Pro 使用<dfn id="PythonAdv-5.xhtml_geoprocessing_packages" class="calibre18">地理处理包</dfn>，这是一种更便捷的方式来分发与地理处理工作流相关的所有工具和文件。本节将描述什么是地理处理包以及如何创建它。

地理处理包是一个扩展名为 `.gpkx` 的单个压缩文件。这个单一文件包含运行地理处理工作流所需的所有文件，包括自定义工具、输入数据集和其他支持文件。此文件可以发布到网上、通过电子邮件发送，或通过本地网络共享。虽然这个文件听起来与本章前面描述的 zip 文件用法相同，但地理处理包的创建方式不同，并且具有额外的功能。

地理处理包是从地理处理历史中的一个或多个条目创建的，这些条目是通过成功运行一个或多个工具（包括自定义工具）生成的。创建和共享地理处理包的基本工作流如下：

1.  在 ArcGIS Pro 中将数据和自定义工具添加到项目。
2.  通过运行一个或多个工具来创建地理处理工作流。
3.  在“历史记录”窗格中，选择一个或多个条目，右键单击所选内容，然后单击“共享为” > “地理处理包”。
4.  通过完成“地理处理包”窗格中的条目来创建 `.gpkx` 文件，该窗格包含多个选项来配置包的创建和共享方式。
5.  共享生成的 `.gpkx` 文件。

步骤 3 的一个替代方法是使用 ArcGIS Pro 中的“共享”选项卡。单击“共享” > “地理处理”，然后选择感兴趣的工具。此步骤也会打开“地理处理包”窗格。

创建地理处理包时，您不仅共享了工具，还共享了每个工具的运行方式。这些设置包括：

*   每个工具的参数设置
*   每个工具使用的输入和输出数据
*   运行工具时生效的环境设置
*   您选择添加到包中的任何其他文件

“地理处理包”窗格包含多个详细信息，需要仔细考虑。例如，您可以创建一个本地 `.gpkx` 文件，或者直接将包上传到您的 ArcGIS Online 门户。共享包时，还必须提供包的基本描述和标签。

![地理处理包窗格。](img/ch15_fig027.jpg)

<details id="22"><summary>描述</summary>

显示 `RandomSample.gpkx` 文件创建路径、摘要描述、标签和各种其他选项的地理处理包窗格。</details>

还会执行检查以确保各个工具具有最低级别的文档，包括描述。在“地理处理包”窗格中，您可以单击“分析”按钮，在创建包之前识别潜在问题。包的分析会打开一个名为“消息”的新选项卡。此选项卡包含任何警告或错误消息。

![显示没有任何错误或警告的消息面板的地理处理包窗格。](img/ch15_fig028.jpg)

分析会检查工具参数是否具有描述。如果没有创建文档，则会报告为错误消息。考虑在使用没有任何文档的相同脚本工具时的结果，如图所示。

![显示所有工具参数缺少语法对话框解释的错误消息面板的地理处理包窗格。](img/ch15_fig029.jpg)



每个工具参数都需要最低限度的描述。除非地理处理包中所有工具的所有参数都具有项目描述，否则无法创建地理处理包。此要求仅适用于模型工具和脚本工具，因为所有标准工具已经具备此描述。一旦填写了描述并解决了任何其他错误，您就可以创建地理处理包。

地理处理包窗格上的“工具”选项卡允许您从地理处理历史记录中添加其他工具，而“附件”选项卡允许您添加其他文件，例如 PDF 格式的文档或未包含在工具执行中的其他数据集。

地理处理包窗格具有工具的外观和感觉，但它本身不是工具，您在地理处理窗格中搜索时不会找到它。作为使用地理处理包窗格创建地理处理包的替代方案，您可以使用数据管理工具工具箱中的“包工具集”中的工具。那里的工具让您对地理处理包的创建方式和工具的共享方式有更精细的控制。“打包结果”工具允许您基于地理处理历史记录中的条目创建地理处理包，并包含地理处理包窗格中不可用的几个高级选项。另一方面，地理处理包窗格包含在将工具共享为地理处理包之前分析工具的功能。

![“打包结果”工具对话框。](img/ch05_fig030.jpg)

“打包结果”工具仅创建本地 `.gpkx` 文件。要将包共享到 ArcGIS Online，您可以使用“共享包”工具。请注意，如果您使用的是 ArcGIS Pro 的命名用户许可，地理处理包窗格和“共享包”工具都会自动识别您的 ArcGIS Online 凭据。

`.gpkx` 文件也可以通过电子邮件、USB 驱动器或其他文件共享机制进行共享。地理处理包的接收者可以在 ArcGIS Pro 中打开内容，以检查所使用的数据集和工作流。复制到本地文件夹后，`.gpkx` 文件会显示在目录窗格的“项目”选项卡上。

![RandomSample.gpkx 文件的目录视图。](img/ch15_fig031.jpg)

单个 `.gpkx` 文件包含再次运行地理处理工作流所需的所有资源，包括工具、参数设置、数据集和其他文件。工具可以包括系统工具和自定义工具。因此，如果地理处理结果是使用脚本工具创建的，则包含该脚本工具的工具箱以及工具运行所需的基础 `.py` 文件都包含在地理处理包中。其他支持文件也可以是 `.gpkx` 文件的一部分，包括文档、文本文件、图像等。

要使用地理处理包内的工具和数据，请在目录窗格中右键单击 `.gpkx` 文件，然后单击“添加到项目”。数据图层将添加到打开的地图中，执行的工作流将添加到地理处理历史记录中。添加地理处理包会使工作流看起来像是在您当前的 ArcGIS Pro 会话中在您的计算机上运行的，即使该地理处理包是在其他人的计算机上创建的。

当地理处理包添加到项目时，实际文件将提取到本地文件夹：`C:\Users\<Your Name>\Documents\ArcGIS\Packages`。将根据包的名称创建一个新文件夹，该文件夹包含所有原始文件，以及作为包的一部分创建的几个附加文件。如果您下载了地理处理包并正在寻找基础源代码（在 `.py` 或 `.pyt` 文件中），您可以在此文件夹中找到这些文件。

将地理处理包添加到项目的替代方法是使用“提取包”地理处理工具，该工具允许您将地理处理包的内容提取到您选择的文件夹中，而无需将其添加到项目。

使用地理处理包的最大好处是，无论资源位于何处，所有必要的资源都会自动组合到单个文件中。所有资源不需要像使用 zip 文件的更传统方法所要求的那样手动整合到单个文件夹中。

尽管本节中的示例使用了包含脚本工具的自定义工具箱，但相同的步骤可用于为 Python 工具箱中的工具创建地理处理包。此外，如果自定义工具箱或 Python 工具箱包含多个工具，即使只执行了其中一个工具，整个工具箱也会成为地理处理包的一部分。这是因为工具不能与其 Python 工具箱分离存在。但是，当将地理处理包添加到项目时，只有在创建地理处理包之前执行的工具才会添加到项目的地理处理历史记录中。

## 5.11 创建 Web 工具

创建地理处理包的替代方法是将工具共享为 Web 工具。此方法允许您共享一个可以通过组织的 ArcGIS Enterprise 门户在多个应用程序中访问的工具。创建 Web 工具类似于创建地理处理包，因为它也依赖于地理处理历史记录中的条目。换句话说，您在 ArcGIS Pro 中运行一个或多个工具，然后创建一个复制此工作流的 Web 工具。

成功运行一个或多个工具后，导航到“历史记录”窗格，右键单击一个工具，然后单击“共享为” > “Web 工具”。您也可以使用“共享”选项卡。单击“共享” > “Web 工具”，然后选择感兴趣的工具。“共享为 Web 工具”窗格将打开。此窗格不是常规的地理处理工具，而是一个窗格，类似于地理处理包窗格。

![“共享为 Web 工具”窗格。](img/ch15_fig032.jpg)

此窗格有许多需要考虑的细节，需要仔细注意。这些细节包括“常规”选项卡和“配置”选项卡下的多个选项。“内容”选项卡允许您添加其他工具。一旦提供了最低要求的信息，您就可以单击“分析”按钮执行多项检查，就像创建地理处理包时的步骤一样。

通过组织的 ArcGIS Enterprise 门户共享 Web 工具需要管理员或 Web 工具发布者权限。普通用户可能未被分配这些权限。由于这些工具识别命名用户许可的登录凭据，没有权限的用户可能会看到图中所示的错误消息。

![错误消息：无法将 Web 工具共享到 ArcGIS Online。关闭窗格，切换活动门户，然后重试。](img/ch15_fig033.jpg)

此问题无法在 ArcGIS Pro 内部解决，但需要通过您的 ArcGIS Online 账户管理员更改您的权限。

一旦工具作为 Web 工具共享，任何连接到 ArcGIS Enterprise 门户的用户都可以使用它。Web 工具作为地理处理服务在 ArcGIS 服务器上运行。Web 工具可以通过多种方式使用，包括使用 ArcGIS API for JavaScript™ 或 ArcGIS Enterprise 中的 ArcGIS Web AppBuilder 构建的自定义 Web 应用程序。Web 工具可以在 Python 脚本中使用，通过 ArcPy 的 `ImportToolbox()` 函数引用 Web 工具的 URL。Web 工具也可以在 ArcGIS Pro 中使用。在目录窗格中，单击“门户”选项卡以搜索感兴趣的 Web 工具。您也可以通过单击“插入” > “连接” > “新建 ArcGIS 服务器”直接连接到 Web 工具的 URL。

对 Web 工具的详细讨论超出了本书的范围。您可以在 ArcGIS Pro 帮助页面“使用 Web 工具共享分析”中找到有关如何创作、发布和使用 Web 工具的详细信息。

## 需要记住的要点



# ArcGIS Pro 地理处理框架与 Python 包管理

## 地理处理框架概述

ArcGIS Pro 地理处理框架旨在促进工具的共享。脚本工具和 Python 工具箱可以添加到项目中并集成到常规工作流中。工具箱可以包含任意数量的工具，包括模型工具和脚本工具。脚本工具可以通过分发工具箱文件（`.atbx`）和随附的 Python 脚本（`.py`）以及运行工具所需的任何其他资源来共享。Python 工具箱由单个 `.pyt` 文件组成，可以通过分发此 `.pyt` 文件以及任何其他资源来共享。

## 工具共享的文件夹结构

为确保自定义工具正常工作，运行工具所需的资源应以标准文件夹结构提供。此结构包括用于脚本、数据和文档的文件夹。没有单一的必需结构，但文件的组织方式受工具的复杂性以及随工具分发的文件数量和类型的强烈影响。

## 路径设置

绝对路径仅在文件未移动且文件夹未重命名时有效。要共享工具，应为每个脚本工具启用相对路径。相对路径相对于当前文件夹，对于脚本工具而言，即工具箱所在的位置。相对路径无法跨越多个磁盘驱动器。

## 工具文档

自定义工具可以通过编辑工具箱或工具的元数据进行记录。元数据包括基本描述、每个工具功能的摘要以及工具参数的具体说明。也可以以 Microsoft Word 或 PDF 格式的用户手册或指南形式提供单独的文档。

## 地理处理包与 Web 工具

地理处理包和 Web 工具提供了分发自定义工具的替代方式。地理处理包是一个具有 `.gpkx` 扩展名的单个压缩文件，包含运行地理处理工作流所需的所有文件，包括自定义工具、输入数据集和其他支持文件。Web 工具类似于地理处理包，但该工具是作为地理处理服务共享到门户的。地理处理包和 Web 工具都是通过首先在 ArcGIS Pro 中运行自定义工具，然后共享地理处理历史记录中的条目来创建的。

## 关键术语

*   `absolute path`
*   `embedded`
*   `encrypt`
*   `geoprocessing package`
*   `relative path`
*   `root folder`
*   `scratch workspace`
*   `web tool`

## 复习问题

*   脚本工具和 Python 工具箱在共享方式上有哪些区别？
*   描述用于共享自定义工具和运行工具所需资源的典型文件夹结构。
*   描述创建工具文档的一些方式以及这些信息存储的位置。
*   什么是地理处理包，与共享自定义工具相比，共享地理处理包有哪些好处？
*   从自定义工具创建 Web 工具的步骤是什么？

# 第 6 章 管理 Python 包和环境

## 6.1 简介

Python 的优势之一在于，除了内置模块的标准库外，大量的第三方包扩展了其功能。一个庞大的用户社区开发并支持这些包。ArcGIS Pro 安装了许多在 GIS 和空间数据分析工作流中使用的重要包。为了安装、维护和跟踪这些包，ArcGIS Pro 使用了一个名为 `conda` 的包管理器。除了管理 Python 包，`conda` 还管理 Python 环境，允许您为不同的项目管理不同的包集合。本章解释了包的使用以及 `conda` 在 ArcGIS Pro 中如何用于管理环境和包。

## 6.2 模块、包和库

核心 Python 安装附带了许多称为内置模块的模块。大约有 200 个这样的内置模块，无论 Python 如何安装，它们都可用。前面的章节使用了其中几个模块，包括 `math`、`os` 和 `random`。所有内置模块的完整列表可以在 Python 文档的“Python 模块索引”部分找到。这些模块显著增加了 Python 的功能，体现了 Python 的“自带电池”理念。

除了内置模块，Python 功能还可以通过使用*第三方库*来扩展，更准确地称为`packages`。需要对术语进行一些澄清。Python 中的`module`由单个具有 `.py` 扩展名的文件组成。模块的名称与不带 `.py` 扩展名的文件名相同。Python 中的包是公共文件夹下模块的集合。该文件夹是通过将所有模块放在具有特殊 `__init__.py` 文件的目录中创建的。当您导入模块时，使用语法 `import <module>`。导入包时使用相同的语法——例如，`import arcpy`。`ArcPy` 是一个包，由许多模块和其他元素组成，但当您想将 `ArcPy` 的功能引入脚本时，您将其视为模块。因此，当您将模块导入脚本时，您使用 `import` 语句引用模块和包。因此，“模块”和“包”这两个术语经常互换使用，但就其代码组织方式而言，它们并不相同。

除了模块和包这两个术语，您还会看到`library`这个术语。在某些编程语言中，“库”一词有特定含义，但在 Python 中并非如此。在 Python 的上下文中，库大致指模块的集合。Python 中的`standard library`一词指的是 Python 语言的语法和语义，它与核心 Python 安装捆绑在一起，包括内置模块。`third-party library`一词指的是可以添加到 Python 中超出标准库可用范围的组件。这些组件通常以包的形式存在，这里将使用这个术语而不是含义更宽松的“库”。

## 6.3 Python 发行版

当您访问 Python 主页下载并安装软件时，您获得的是 Python，包括标准库。然而，此安装只是众多 Python`distributions`之一。Python 发行版不仅指软件的版本（例如 3.9.18），还指其目标操作系统（例如 Windows、Linux、Mac）以及可能已添加的包。不同的发行版针对不同的受众和使用场景。



ArcGIS Pro 包含一个自定义发行版，该发行版安装了与 ArcGIS Pro 兼容的 Python 版本（例如，适用于 ArcGIS Pro 3.2 的版本 3.9.18）以及相关软件包，包括 `ArcPy`。这被称为 ArcGIS Pro Python 发行版。此发行版包含一个名为 `conda` 的包管理器，下一节将更详细地解释。`conda` 与 Anaconda 的 Python 发行版紧密耦合。Anaconda 是一家私营公司，专注于开发面向数据科学应用的 Python 和 R 发行版。

Anaconda 发行版是一个大型发行版，包含超过 8,000 个用于 Python 和 R 的软件包。ArcGIS Pro Python 发行版不使用 Anaconda 发行版，但它确实使用了由 Anaconda 开发和维护的 `conda`。

## 6.4 包管理器

考虑到 Python 有大量可用的软件包，有效地管理它们非常重要。管理意味着能够添加软件包、更新软件包、删除软件包以及检查已安装的软件包。这些任务由包管理器执行。

Python 有一个内置的包管理器，称为 PIP，它以 `pip` 模块的形式提供。PIP 是核心 Python 发行版的一部分，可用于从命令行执行包管理任务。例如，要安装一个软件包，你可以使用以下命令：

```
pip install <name of package>
```

PIP 被 Python 开发者广泛使用，但它可能很繁琐。其中一个挑战是可用软件包的数量巨大。Python 包索引（PyPI）是一个在线资源，包含数万个软件包。PIP 旨在 PyPI 中查找你所需的软件包并安装它们。然而，筛选你需要哪些软件包、管理这些软件包的不同版本以及跟踪哪些软件包已安装，可能会变得具有挑战性。此外，PIP 主要旨在处理纯 Python 包。纯 Python 包仅包含 Python 代码，不包括编译扩展或其他编程语言的代码。许多 Python 包包含编译扩展，而 PIP 无法很好地处理这些扩展。

作为替代方案，Anaconda 创建并维护了一个名为 `conda` 的包管理器，这是管理 ArcGIS Pro 软件包的首选方式。`conda` 不仅用作包管理器，还用于管理 Python 环境。下一节将解释什么是 Python 环境，然后更详细地介绍 `conda` 的使用。

尽管 PIP 是一个优秀的包管理器，但 `conda` 是 ArcGIS Pro 推荐的包管理器。这一推荐部分是因为 `conda` 可用于同时管理环境和软件包。然而，PIP 在管理软件包方面仍然具有一些 `conda` 所不具备的价值。`conda` 有几个优点，包括它是 Anaconda 发行版的一部分，该发行版在 Python 社区中被广泛使用。它也是 ArcGIS Pro 的首选包管理器。Esri 创建了一个用户友好的 `conda` 界面，该界面集成在 ArcGIS Pro 软件中。

## 6.5 Python 环境

能够向核心 Python 安装添加软件包，使得你的脚本可以完成更复杂的任务。这也引入了额外的复杂性，因为不同的项目或任务可能需要不同的软件包。许多项目可能根本不需要额外的软件包，而其他项目可能需要大量的软件包。不同的项目可能需要同一软件包的不同版本。一个特定的软件包可能需要另一个软件包才能运行。换句话说，你的每个脚本可能需要一组不同的软件包才能成功运行，这些要求可能包括你直接导入脚本之外的软件包。特定项目的软件包要求称为依赖项。为了管理这些依赖项，Python 使用所谓的虚拟环境。在此上下文中，虚拟环境是 Python 及其添加的所有软件包的唯一安装。你可以在同一台计算机上创建多个虚拟环境，而不是在不同的计算机上安装具有特定软件包集的不同版本的 Python。这些环境被称为虚拟环境，因为它们复制了在不同计算机上进行不同安装的样子，但实际上驻留在单台计算机上。这些隔离的配置通常也被称为 Python 环境，或简称为环境。由于 ArcGIS Pro 使用 `conda` 作为包管理器，你还会看到“conda 环境”这个术语。请注意，Python 环境与 ArcGIS Pro 中的地理处理环境不同。尽管它们使用相同的术语，但这两类环境完全无关。

ArcGIS Pro 有一个默认环境。当你首次安装 ArcGIS Pro 并开始用 Python 编写脚本时，你使用的是默认环境。默认环境名为 `arcgispro-py3`。这个默认环境在逻辑上包含 Python 标准库，但也包含许多其他常用软件包。你可以通过进入包管理器来查看默认环境。在 ArcGIS Pro 中，单击“项目”选项卡，然后单击“包管理器”，有时也称为 ArcGIS Pro 后台区域。

![Python 包管理器界面。](img/ch16_fig001.jpg)

包管理器为 `conda` 提供了一个用户界面。该界面是作为 ArcGIS Pro 的一部分开发的，旨在使 `conda` 更易于使用。第 6.8 节探讨了使用命令行来使用 `conda` 作为包管理器的替代方案。

默认选择的项目环境名为 `arcgispro-py3`。这个名称指的是安装此环境文件的文件夹，通常位于此处：`C:\Program Files\ArcGIS\Pro\bin\Python\envs\arcgispro-py3\`。顺便提一下，`ArcPy` 的文件位于一个略有不同的位置：`C:\Program Files\ArcGIS\Pro\Resources\ArcPy`。

包管理器显示默认环境中安装了哪些软件包。默认环境包含支持 ArcGIS Pro 中 Python 相关功能所需的所有软件包，以及一些支持典型 GIS 工作流的其他软件包。你不会看到 Python 标准库中的任何模块，例如 `math` 或 `os`，只会看到添加到核心 Python 安装中的第三方软件包。这包括 `ArcPy` 以及广泛使用的软件包，如 `NumPy` 和 `SciPy`。你可以滚动浏览软件包列表，并单击某个条目以阅读其描述。

![在软件包列表中选中的 NumPy，以及该软件包的描述。](img/ch16_fig002.jpg)

侧面板包含软件包的版本号，以及指向软件包主页的链接。请注意，没有删除或修改软件包的选项，因为你无法修改默认环境 `arcgispro-py3`。

软件包列表可以分为几个主要类别，包括以下内容：

*   Jupyter Notebooks 及其支持工具（`IPython`、`Jupyter console`、`JupyterLab`、用于笔记本转换的 `nbconvert`）

*   数据分析（`Pandas`、用于处理 Excel 文件的 `openpyxl`）

*   处理日期（`pytz`、`python-dateutil`）

*   可视化（`Matplotlib`）

*   处理网络数据（`urllib3`、`Requests`）

*   科学数据（用于处理 HDF5 数据的 `h5py`、用于处理 netCDF 数据的 `netCDF4`、用于处理数组的 `NumPy`）

*   科学例程和统计（`SciPy`）



*   通用 Python 工具（future、pip）

当某个包作为默认环境的一部分安装后，你可以在脚本中立即使用它。例如，你可以运行 `import numpy`，这不会导致错误。

![Python 窗口，转录窗口中显示代码“import numpy”。](img/ch16_fig003.jpg)

默认环境中安装了超过 250 个包，但这只是 ArcGIS Pro Python 发行版中潜在可用包的一小部分。要查看其余的包，请在包管理器中点击“添加包”。你可以滚动浏览包列表，或按名称搜索特定包。例如，其中一个包名为 scikit-learn。

![包列表中 scikit-learn 的搜索结果，包含包的描述。](img/ch16_fig004.jpg)

scikit-learn 包包含许多机器学习算法。此包未包含在默认环境中。请注意，没有“安装”按钮，因为它无法添加到默认环境。因此，当你运行 `import sklearn` 时，会导致错误。尽管该包被称为 scikit-learn，但在导入时它被称为 `sklearn`。

![Python 窗口显示“import sklearn”导致错误。](img/ch16_fig005.jpg)

请注意错误是 `No module named 'sklearn'`。要使用此包，必须先将其添加到环境中。添加包需要一个与默认环境分开的新环境。

## 6.6 使用 conda 管理环境

默认环境 `arcgispro-py3` 无法修改。该环境保持*原始*状态。通过保持默认环境的原始状态，如果某个环境不再工作，你可以切换回默认环境。

因此，如果你想添加一个包用于脚本，必须先创建一个新环境。你可以使用包管理器创建一个。点击“环境管理器”按钮。

![Python 包管理器的一部分，显示当前环境和“环境管理器”按钮。](img/ch16_fig006.jpg)

在“环境管理器”对话框中，你可以添加之前创建的环境、克隆默认环境，以及删除不再需要的环境。如果你之前没有使用过环境，列出的唯一环境是默认的 `arcgispro-py3` 环境。

![“环境管理器”对话框，显示 arcgispro-py3 环境。](img/ch16_fig007.jpg)

你可以通过点击顶部的“克隆 arcgispro-py”按钮或默认环境右侧的“克隆环境”按钮来创建默认环境的副本。当你点击任一“克隆”按钮时，会出现“克隆环境”对话框。名称和路径已填入其默认名称，但你可以根据需要更改这些名称。

![“克隆环境”对话框，已填入新环境的名称和文件夹。](img/ch16_fig008.jpg)

新环境和克隆环境的默认位置如下：

`%LocalAppData%\ESRI\conda\envs`

符号 `%LocalAppData%` 用于表示用户配置文件中的通用位置。对于典型用户，此位置对应于本地计算机上的以下文件夹：

`C:\Users\<Your Name>\AppData\Local\ESRI\conda\envs`

确认新环境的名称和路径后，点击“确定”继续。新环境将添加到“环境管理器”对话框的环境列表中。安装可能需要几分钟时间，因为包正在被复制。

![“环境管理器”对话框，显示 arcgispro-py3-clone 环境以及默认环境。](img/ch16_fig009.jpg)

创建新环境后，必须先激活才能使用。在“环境管理器”对话框中，右键单击所需环境并点击“激活”。当你选择不同的环境时，必须重启 ArcGIS Pro 才能使更改生效。包管理器中的警告消息会提醒你重启。

![“环境管理器”对话框，包含激活、重命名或克隆新创建环境的选项。](img/ch16_fig010.jpg)

你也可以在“环境管理器”对话框中通过右键单击特定环境并点击“删除”来移除环境。你无法移除默认环境。你也无法移除当前项目的活动环境，因此要移除环境，必须先激活不同的环境。

“环境管理器”对话框显示位于两个已知位置的所有环境。第一个位置是默认 `arcgispro-py3` 环境所在的位置：

`C:\Program Files\ArcGIS\Pro\bin\Python\envs`

第二个位置是新环境通常所在的位置：

`C:\Users\<Your Name>\AppData\Local\ESRI\conda\envs`

如果你在其他位置创建了环境，可以使用“环境管理器”对话框中的“添加现有环境”按钮将其添加。

使用包管理器克隆环境可能并不总是有效。如果克隆失败，包管理器右下角的“任务”部分会出现错误消息。

![“环境管理器”对话框的一部分，显示错误消息：创建环境失败。](img/ch16_fig011.jpg)

将鼠标悬停在错误上会显示具体的 conda 错误。当这些错误持续存在时，建议使用命令行中的 conda，如本章后面所述。

## 6.7 使用 conda 管理包

ArcGIS Pro 中的包管理器使得将包添加到特定环境变得容易。要将包添加到活动环境，请在包管理器中点击“添加包”按钮。你可以滚动到感兴趣的包或按名称搜索。考虑前面使用的 scikit-learn 包示例。

![包列表中 scikit-learn 的搜索结果，包含包的描述和“安装”按钮处于活动状态。](img/ch16_fig012.jpg)

当活动环境可以修改时，“安装”按钮会出现。一旦你点击“安装”，会提示你“安装包”对话框以确认安装。对于 scikit-learn，该包依赖于其他几个包，这些包已列出。此包列表是前面讨论的依赖关系的示例。

![scikit-learn 包的“安装包”对话框，包括依赖关系列表。](img/ch16_fig013.jpg)

确认你同意条款和条件，然后点击“安装”。对于某些包，安装可能需要相当长的时间（即几分钟或更长时间），特别是如果该包有许多依赖关系。并非所有包都有依赖关系，因此“安装包”对话框可能仅显示许可协议。

新包安装后，可以在 Python 窗口中使用。对于 scikit-learn，安装包后，你可以在 Python 窗口中运行 `import sklearn`。

![Python 窗口在转录部分显示“import sklearn”。](img/ch16_fig014.jpg)

默认情况下，“添加包”下显示的是包的最新版本。然而，某些项目可能需要特定版本的包，因此“安装”按钮旁边的“版本”下拉箭头允许你选择较旧的版本。仅显示与 ArcGIS Pro 安装的 Python 版本兼容的版本。可能有更新版本的包可用，但可能仅与更高版本的 Python 兼容。



软件包可能会随时间推移而过时。点击包管理器中的 `Update Packages` 按钮，可以查看当前活动环境中已安装的软件包列表，并查看哪些更新可用。您可以选择更新特定软件包，也可以点击 `Update All` 按钮来更新活动环境的所有软件包。您无法更新默认环境的软件包。

可以通过点击包管理器中的 `Installed` 按钮来查看已安装软件包列表，从列表中选择一个软件包，然后点击 `Uninstall` 按钮，从而将软件包从活动环境中移除。虽然可以移除软件包（包括一些属于默认环境的软件包），但您无法移除 ArcGIS Pro 所必需的软件包。这包括 `ArcPy` 和 Python 本身。当您查看这些必需的软件包时，即使在克隆环境中工作，`Uninstall` 按钮也不可见。

尽管您无法移除在 ArcGIS Pro 中运行 Python 所需的软件包，但您可能会无意中删除或移动属于克隆环境的文件。在这种情况下，您可能会“破坏”该环境，环境管理器将显示相应的警告消息：“Broken Environment. Cannot be activated.”。当这种情况发生时，您可以尝试通过右键单击损坏的环境并点击 `Repair` 来修复问题。

您也可能将环境破坏到无法修复的程度，此时环境管理器将显示错误消息：“Invalid Environment”。

![带有错误消息的环境管理器。](img/ch6figA.jpg)

通常，修复这些问题即使不是不可能，也是极其困难的。与其尝试修复损坏或无效的环境，不如切换回默认的 `arcgispro-py3` 环境，并着手移除出问题的环境。然后，通过克隆默认环境重新开始。这就是为什么您不能从默认环境中移除软件包的原因之一。保持默认环境的纯净状态，可以避免因环境问题而不得不重新安装 ArcGIS Pro 软件。

## 6.8 使用命令行与 conda

包管理器提供了一种用户友好的方式来管理环境和软件包。然而，重要的是要认识到，它仅仅是作为 ArcGIS Pro 的一部分开发的、用于运行 `conda` 包管理器的用户界面。有时您可能希望直接使用命令行来使用 `conda`。一些 Python 开发者更喜欢使用命令行，了解如何使用它是一个好习惯。

完整的命令参考可以在在线 `conda` 文档中找到。以下是一些用于管理 ArcGIS Pro 环境和软件包的关键命令。

要在 Windows 中启动命令提示符，请搜索名为 `Python Command Prompt` 的应用程序。该应用程序位于 ArcGIS 程序组中，并使用默认环境启动命令提示符。

![显示默认环境的 Python 命令提示符。](img/ch16_fig016.jpg)

关于命令提示符显示的内容，有几点需要说明。首先，`(arcgispro-py3)` 部分显示的是活动环境，它控制着正在运行的 Python 版本以及可用的软件包。由于当前使用的 Python 版本隐含在环境中，因此没有明确提及。其次，`C:\Program Files\ArcGIS\Pro\bin\Python\envs\arcgispro-py3` 部分显示了当前环境的起始位置，但这个路径很容易更改。例如，`cd\` 命令可以跳回根目录，而 `cd <dir>` 命令可以跳转到现有目录。

![Python 命令提示符演示使用 cd 命令跳转到 C:\Demo 目录。](img/ch16_fig017.jpg)

使用 `conda` 时，您无需担心文件夹，因为 `conda` 命令无论在哪个文件夹下都能工作。这种灵活性是使用 `conda` 环境的好处之一。

现在您可以输入 `conda` 命令了。首先使用 `conda` 的 `info` 命令列出所有可用环境会很有帮助。在提示符下输入以下内容，然后按 Enter 键：

```
conda info --envs
```

在此示例中，`info` 是 `conda` 命令，`--envs` 是一个命名参数。此命令类似于使用带参数的函数，尽管语法略有不同。除非您已经创建了新环境，否则此命令将仅显示位于 `C:\Program Files\ArcGIS\Pro\bin\Python\envs` 的默认环境 `arcgispro-py3`。

您可以使用 `conda` 中的 `create` 命令来克隆默认环境，如下所示：

```
conda create --clone arcgispro-py3 --name testing-env
```

在此示例中，`create` 是 `conda` 命令，`--clone` 和 `--name` 是命名参数。`--clone` 参数指定了要克隆的环境，`--name` 参数为新环境命名。无需指定默认环境的位置。如果您不指定要创建的新环境的位置，它将在默认位置 `C:\Users\<Your Name>\AppData\Local\ESRI\conda\envs` 创建。新环境的名称可以是您选择的任何名称，但不应包含空格，且不应已存在。

执行该命令后，您将收到一系列消息，包括可能的警告消息，提示您的路径包含空格。执行完成后，您可以导航到 `C:\Users\<Your Name>\AppData\Local\ESRI\conda\envs` 以确认已创建一个以您的环境名称命名的新文件夹。当您启动 ArcGIS Pro 并导航到包管理器时，您将在环境管理器对话框中看到一个新条目。

![环境管理器对话框，其中包含一个名为 testing-env 的新环境，以及默认环境。](img/ch016_fig018.jpg)

您也可以通过指定名称来克隆默认环境以外的现有环境，如下所示：

```
conda create --clone testing-env --name testing2-env
```

同样，当您使用默认位置 `C:\Users\<Your Name>\AppData\Local\ESRI\conda\envs` 时，无需提供环境的路径。

`conda remove` 命令可用于移除现有环境：

```
conda remove --name testing2-env --all
```

`conda` 命令 `remove` 也可以移除特定的软件包或功能，但 `--all` 参数表示要移除整个环境——即所有软件包。

您无法移除默认的 `arcgispro-py3` 环境。

创建环境后，必须激活它。要激活环境并使其成为 ArcGIS Pro 未来会话的默认环境，您可以使用 `proswap` 命令：

```
proswap testing-env
```

此命令返回一条消息，表明活动的 ArcGIS Pro 环境已更改为您的新环境。`proswap` 命令不是标准 `conda` 命令的一部分，而是 ArcGIS Pro 安装所特有的。请注意，`proswap` 命令前没有 `conda`。您可以通过启动 ArcGIS Pro 并在包管理器中检查活动环境来测试结果。

您可以使用相同的命令切换回 `arcgispro-py3`：

```
proswap arcgispro-py3
```

使用 `proswap` 也会更改命令提示符的环境。您可以使用 `activate` 命令为当前命令提示符激活一个环境，而无需更改 ArcGIS Pro 中的活动环境：

```
activate testing-env
```

请注意，`activate` 命令前没有 `conda`。结果是命令提示符的下一行将以新活动环境的名称开头。

![Python 命令提示符显示新活动环境的名称：testing-env。](img/ch16_fig019.jpg)



新的活动环境仅适用于当前命令提示符会话，对 ArcGIS Pro 没有影响。如果您想将克隆的环境用作 ArcGIS Pro 中的新活动环境，请使用 conda 中的 `proswap` 命令或使用 ArcGIS Pro 中的包管理器。

除了管理环境，您还可以在命令提示符中使用 conda 来管理包。首先，必须确保已激活正确的环境：

```
proswap testing-env
```

然后，您可以使用 conda 中的 `install` 命令将特定包添加到活动环境中。例如，以下是添加 scikit-learn 包的代码：

```
conda install scikit-learn
```

此命令会提示您确认将要安装和更新的内容。请注意，要安装的包的名称是 `scikit-learn`，这与将其导入脚本时引用的名称（即 `sklearn`）不同。尝试使用 `conda install sklearn` 会导致找不到该名称包的消息。然而，对于许多包，这些名称是相同的。

输入 `y`（表示是）并按 Enter 键继续安装。安装完成后，您可以使用 conda 中的 `list` 命令确认包的添加：

```
conda list
```

此命令生成的列表与您在包管理器中看到的活动环境列表相同。安装新包时，不需要指定版本号，默认情况下会安装最新的兼容版本。只有在安装包的早期版本时才需要版本号。例如，在撰写本文时，`scikit-learn` 的最新兼容版本是 `1.3.0`。要安装早期版本，您可以指定版本号，如下所示：

```
conda install scikit-learn=1.2.0
```

注意等号周围没有空格。这不是 Python 代码，使用空格会导致错误。

您可以使用 conda 中的 `uninstall` 命令以类似方式移除包：

```
conda uninstall scikit-learn
```

这里不需要包含版本号，无论安装的是哪个版本，因为一个环境中只能有一个版本的包。

Python 包相互依赖的情况并不少见。例如，`scikit-learn` 包只有在同一环境中也安装了其他几个包时才能正常工作。此外，某些包可能需要更新才能与新添加的包一起工作。这些包之间的相互依赖性是使用 conda 等包管理器的主要原因之一，因为它会跟踪依赖关系并同时管理给定环境中的所有包。

## 6.9 环境与 IDE

当您使用包管理器创建并激活新环境时，需要重启 ArcGIS Pro 才能使用此新环境。当您向活动环境添加包时，更改会在 ArcGIS Pro 的当前会话中生效。当您创建一个环境并希望在 PyCharm 等 IDE 中使用此环境时，必须将 IDE 配置为使用此特定环境。这类似于将 IDE 设置为使用默认环境，但您必须指向新环境的位置。IDLE 需要为每个环境使用单独的应用程序，而 PyCharm 的单个安装可用于任意数量的环境。

## 需要记住的要点

*   核心 Python 安装包含大约 200 个内置模块。您可以将这些模块导入脚本以使其功能可用。

*   除了内置模块，Python 的功能还可以通过使用第三方包来扩展。这些包组织在在线 Python 包索引（PyPI）中，其中包含大量包。

*   Python 作为标准 ArcGIS Pro 安装的一部分进行安装。ArcGIS Pro 使用特定的 Python 发行版，其中包含一些在 GIS 和数据分析工作流中最重要的包。

*   为了安装、维护和跟踪包，ArcGIS Pro 使用名为 conda 的包管理器。您可以使用命令行与 conda 交互，但 ArcGIS Pro 中的包管理器也提供了一个用户界面来访问 conda 的一些最重要功能。

*   除了管理 Python 包，conda 还用于管理 Python 环境，这允许您为不同的项目创建和使用不同的包集合。

*   ArcGIS Pro 中的默认环境名为 `arcgispro-py3`，包含超过 250 个包，其中包括 ArcGIS Pro 中 Python 相关任务所需的许多包。此默认环境无法修改。要安装其他包，您可以使用 conda 克隆默认环境，然后对此克隆环境进行更改。

*   由于 ArcGIS Pro 可以使用多个环境，因此将 Python IDE 配置为使用包含给定任务所需包的特定环境非常重要。

## 关键术语

*   Anaconda 发行版

*   conda

*   依赖项

*   发行版

*   环境

*   库

*   模块

*   包

*   包管理器

*   标准库

*   第三方库

*   虚拟环境

## 复习题

*   什么是 Python 包？

*   运行 ArcGIS Pro 时，默认的 Python 环境名称是什么？

*   Python 中的依赖项是什么？

*   为什么 Python 环境被称为虚拟环境？

*   描述为 ArcGIS Pro 创建新 Python 环境并使用包管理器或 conda 命令行安装包的过程。

*   在 IDLE 和 PyCharm 中为 ArcGIS Pro 使用不同的 Python 环境需要哪些步骤？

# 第 7 章 地理处理必备的 Python 模块和包

## 7.1 简介

本章介绍了一些常用于支持使用 Python 的 GIS 工作流的众多模块和包。成千上万的 Python 模块和包反映了 Python 的普及性和多功能性。这里的重点是少数几个补充 ArcPy 功能以支持地理处理工作流的模块和包。它们包括一些尚未在前面章节中介绍过的 Python 内置模块，以及一些第三方包。



Python 标准库包含大约 200 个内置模块。所有模块的完整列表可以在 Python 在线文档的 Python 模块索引中找到，包括 `fileinput`、`math`、`os`、`random`、`sys` 和 `time`。这些模块是任何 Python 安装的一部分。你可以通过导入模块直接使用这些模块的功能——例如，`import os`。本章将介绍一些用于执行特定任务的额外内置模块。在查阅 Python 模块索引中的模块时，请注意有些模块已被弃用，这意味着它们仍然保留在软件中，但已被更好的替代方案所取代。保留它们是为了提高向后兼容性，但不应用于新项目。

此外，Python 包索引（PyPI）是一个包含超过 500,000 个包的在线仓库，这些包可以添加到你的 Python 安装中。管理这些包的最佳方式是通过 conda。ArcGIS Pro 随附 ArcGIS Pro Python 发行版，其中包含 PyPI 中所有可用包的一个小子集。当安装 ArcGIS Pro 时，只有这些包的一个子集是默认环境 `arcgispro-py3` 的一部分。可以使用 conda 将额外的包添加到克隆的环境中。如果你有兴趣使用特定的 Python 包，首先检查它是否是默认环境的一部分。如果是，你可以继续使用默认环境。如果不是，请查阅第 6 章关于创建新的 conda 环境和添加包的步骤。本章中的所有包都是默认环境的一部分。

表 7.1 总结了本章涵盖的模块和包。类型指示为“标准库”，表示它是标准 Python 安装的一部分，或 `arcgispro-py3`，表示该包已添加到 ArcGIS Pro 的默认环境中。这种区分很重要，因为当你使用 ArcGIS 中的包管理器查看已安装的包时，你不会看到标准模块列出，但你可以将它们导入到你的脚本中。

### 表 7.1. 本章涵盖的标准模块和第三方包

| 任务 | 模块或包 | 类型 |
| --- | --- | --- |
| ZIP 文件 | `zipfile` | 标准库 |
| XML 文件 | `xml.dom` | 标准库 |
| 处理网页 | `urllib.request` | 标准库 |
| CSV 文件 | `csv` | 标准库 |
| Excel 文件 | `openpyxl` | `arcgispro-py3` |
| JSON 文件 | `json` | 标准库 |
| NumPy 数组 | `numpy` | `arcgispro-py3` |
| Panda 数据框 | `pandas` | `arcgispro-py3` |
| 绘制二维图形 | `matplotlib` | `arcgispro-py3` |

还有许多其他包可能引起你的兴趣，但该表涵盖了一些最广泛使用的包。

## 7.2 使用 `zipfile` 处理 zip 文件

许多 GIS 数据集很大，并且由许多单独的文件组成。考虑一个 shapefile，它包含多个具有相同名称但不同文件扩展名（例如 .shp、.shx、.dbf、.prj 等）的文件。或者考虑一个文件地理数据库，它由一个包含众多文件的单独文件夹组成。传输单个文件很繁琐，并且可能损坏文件夹结构。一种广泛使用的便于文件传输的方法是使用 zip 文件。

Zip 文件最初是作为一种支持无损数据压缩的格式开发的，它可以在不牺牲数据质量的情况下减小文件大小。此外，zip 文件使得将许多文件（包括底层文件夹结构）组合成单个文件成为可能。这种能力使得 zip 文件成为将 GIS 数据集和支持文件打包成单个文件以便传输的首选格式。

Zip 文件通常使用 .zip 文件扩展名。操作系统识别这种文件类型，并具有创建和提取 zip 文件的内置工具。许多文件实用程序也适用于 zip 文件，包括 Windows 上的 WinZip 和 7-Zip，它们提供了对创建和提取 zip 文件过程的额外控制。其他几种格式具有类似的压缩和归档能力，包括 .7z、.dmg、.gz 和 .tar。对于本节，重点仅放在 zip 文件上，但使用这些其他格式可以完成类似的步骤。

使用 Python 处理 zip 文件是通过 `zipfile` 模块完成的，该模块是标准库的一部分。

`zipfile` 模块的主要类是 `ZipFile`。在典型的脚本中，你通过指向一个现有的 zip 文件或创建一个新的 zip 文件来创建一个 `ZipFile` 对象，然后使用该对象的方法执行特定任务。通过指向现有的 zip 文件创建 `ZipFile` 对象的工作方式如下：

```python
import zipfile
zip = open("C:/Demo/test.zip", "rb")
myzip = zipfile.ZipFile(zip)
```

参数 `"rb"` 表示你正在以二进制模式读取文件内容。你可以使用 `namelist()` 方法检查 zip 文件的内容，如下所示：

```python
for file in myzip.namelist():
    print(file)
```

你可以使用相同的方法遍历 zip 归档中的所有文件并逐个提取它们：

```python
for file in myzip.namelist():
    out = open(file, "wb")
    out.write(myzip.read(file))
    out.close()
```

此代码将每个文件提取到当前工作目录，默认情况下是脚本的位置。你可以使用 `os.chdir()` 更改此目录。或者，你可以在保存每个本地文件时指定路径，如下所示：

```python
out = open(f"C:/Temp/{file}", "wb")
```

然而，在大多数情况下，你不需要逐个遍历 zip 文件中的文件，因为你只是想提取所有文件，这可以使用 `extractall()` 方法更轻松地完成。为清晰起见，显示整个脚本，如下所示：

```python
import zipfile
zip = open("C:/Demo/test.zip", "rb")
myzip = zipfile.ZipFile(zip)
myzip.extractall()
```

你可以指定一个文件夹来提取文件，使用以下方法：

```python
myzip.extractall("C:/Temp")
```

你可以使用 `zipfile` 模块为一个或多个文件创建一个新的 zip 归档。你通过指定一个尚不存在的新 .zip 文件并使用 `"w"` 参数以获得写入权限来创建一个 `ZipFile` 对象。你还可以指定压缩类型。如果省略压缩类型，则使用默认的 `ZIP_STORED`。将单个文件添加到 zip 归档的代码如下：

```python
import zipfile
zfile = zipfile.ZipFile("mytiff.zip", "w", zipfile.ZIP_DEFLATED)
zfile.write("landcover.tif")
zfile.close()
```

同样的方法可用于遍历目录中的文件列表。该脚本遍历列表，并使用 `write()` 方法将每个文件添加到同一个 zip 归档中。例如，以下脚本使用 `os.listdir` 创建文件夹中所有文件的列表，然后如果它们使用特定的文件扩展名，则添加每个文件：

```python
import os
import zipfile
zfile = zipfile.ZipFile("shapefiles.zip", "w")
files = os.listdir("C:/Project")
for f in files:
    if f.endswith("shp", "dbf", "shx"):
        zfile.write(f"C:/Project/{f}")
zfile.close()
```

请注意，大多数 shapefile 包括额外的文件扩展名。一种更稳健的方法是使用 ArcPy 函数（如 `ListFeatureClasses()`）创建文件夹中所有 shapefile 的列表，然后添加所有具有相同基本名称的文件，无论其文件扩展名如何。



也可以处理整个文件夹及其内容。为此，可使用 `os.walk()` 创建文件夹内所有文件路径的列表。这种方法同样能保留文件夹结构。以下脚本将创建一个包含特定文件夹全部内容（包括所有子文件夹）的压缩包：

```python
import os
import zipfile
mydir = "C:/Demo/Project"
zfile = zipfile.ZipFile("newzip.zip", "w")
for root, dirs, files in os.walk(mydir):
    for file in files:
        filepath = os.path.join(root, file)
        zfile.write(filepath)
zfile.close()
```

这种方法可用于为包含一个或多个文件地理数据库的文件夹创建压缩包，因为从文件管理的角度看，文件地理数据库就是一个包含众多文件的文件夹。处理这些单独的文件并不实际，因此可以将整个文件夹添加到压缩包中。

## 7.3 使用 `xml.dom` 处理 XML 文件

可扩展标记语言（XML）是一种常见的文件格式，用于多种应用。XML 用于在系统（包括 GIS）之间构建、存储和传输数据。XML 与 HTML 类似，但 HTML 主要用于显示，而 XML 主要用于存储数据。最简单的 XML 形式由带有精心放置标签的文本组成。这些标签使得识别 XML 文件中的特定元素成为可能。诸如 KML（用于 Google Earth）和 GPX（用于 GPS 设备）等格式是 XML 的专用版本。Microsoft Office 文档（例如 .docx、.xlsx）也基于 XML。

XML 文件使用标签，但它们以称为树结构的层次结构组织。这种结构由根元素、子元素和元素属性组成。根元素是所有其他元素的父元素。XML 中的元素也称为节点。XML 的基本结构如下：

```xml
<root>
    <child>
        <subchild> ... </subchild>
    </child>
</root>
```

注意标签是如何成对出现的——例如 `<child>` 和 `</child>`。第一个标签是起始标签，第二个使用正斜杠（`/`）的是结束标签。示例标签说明了树结构，但当作为文本打开时，XML 如下所示：

```xml
<root> <child> <subchild> … </subchild> </child> </root>
```

由于树结构，标签呈现“嵌套”状态，这使得使用简单的字符串操作来处理 XML 文件变得繁琐。可以将 XML 文件作为文本读取，并使用标签来查找所需信息。然而，这种方法容易出错，因此使用专门的 Python 模块来简化读取 XML 文件的过程。要读取 XML 文件的内容，首先必须解析文档。解析 XML 文件会将其分解为树结构。一旦创建了树结构，你就可以上下导航该结构以定位感兴趣的元素或节点。

Python 有几个内置模块用于处理 XML 文件，包括 `xml.dom`、`xml.sax` 和 `xml.etree`（称为 ElementTree）。也有用于处理 XML 文件的第三方包，包括 Beautiful Soup。这些模块和包各有优缺点。

考虑以下简单 KML 文件的示例，以纯文本形式显示：

```xml
<Placemark>
    <TimeStamp>
        <when>2020-01-14T21:05:02Z</when>
    </TimeStamp>
    <styleUrl>#paddle-a</styleUrl>
    <Point>
        <coordinates>-122.536226,37.86047,0</coordinates>
    </Point>
</Placemark>
```

此示例本质上是一个带有时间戳和一对坐标的点位置。

本例中感兴趣的值是坐标，处理后的结果应类似于：

```
x,y,z (-122.536226, 37.86047, 0.0)
```

从文本文件中手动复制和粘贴这些值很容易，但要处理包含数千个点位置以及更复杂数据的 XML 文件，这个过程必须自动化。

以下代码演示了使用 `xml.dom.minidom` 模块获取坐标。该脚本解析 XML 文件，然后读取感兴趣元素的值，如下所示：

```python
from xml.dom import minidom
kml = minidom.parse("example.kml")
placemarks = kml.getElementsByTagName("Placemark")
coords = placemarks[0].getElementsByTagName("coordinates")
point = coords[0].firstChild.data
x,y,z = [float(c) for c in point.split(",")]
```

此脚本被分解以解释如何使用 `xml.dom.minidom` 模块。`minidom` 模块是文档对象模型（DOM）的简化实现。DOM 是一种 API，被许多编程语言用于处理 XML 文件。典型的脚本首先将 XML 文件（或示例中的 KML 文件）解析为 `Document` 对象，这本质上是元素的树结构。解析时，使用 `parse()` 函数。一旦获得 XML 文件内部元素的树结构，`Document` 对象的各种方法就可以处理这些元素。`getElementsByTagName()` 方法根据特定标签获取 `Element` 对象列表。在示例中，感兴趣的元素称为 Placemark。在给定元素内，使用相同的 `getElementsByTagName()` 方法移动到下一个标签，该标签代表树结构中的下一级。一旦定位到感兴趣的元素，`firstChild.data` 属性会将值作为字符串返回。最后，为了获得正确的输出，字符串被分割，值被转换为浮点数。

还有其他几种替代方法。例如，`childNodes()` 方法可以从 XML 文件获取元素列表，`getAttribute()` 方法可以获取元素的值。

如示例所示，处理 XML 文件有点像使用智能文本处理——即遍历标签层次结构，搜索特定标签，并将字符串分解为信息片段以供进一步使用。

处理 XML 文件有几个挑战，包括存在多种“风格”的 XML，以及不完整或缺失的标签。XML 的这些特性部分解释了为什么有多个模块和包用于处理 XML 文件，每个模块和包相对于给定任务都有其优缺点。

HTML 文件和 XML 文件有很多共同点，包括使用标签。因此，一些用于处理 XML 文件的技术也可用于处理 HTML 文件。例如，流行的包 Beautiful Soup 用于处理 XML 文件以及抓取 HTML 格式的网页。

## 7.4 使用 `urllib` 处理网页

网页通常用作 GIS 工作流中的信息源。网络地址是统一资源定位符（URL）。Python 的标准库包含 `urllib` 包，该包由几个用于处理 URL 的模块组成。本节重点介绍使用 `urllib.request` 模块打开和读取 URL。

要打开网页，首先导入 `urllib.request` 模块，然后使用 `urlopen()` 函数。打开网页后，你可以使用 `read()` 方法开始读取其内容，如下所示：

```python
import urllib.request
url = urllib.request.urlopen("https://www.esri.com/")
html = url.read()
```



阅读整个网页并不常见。更典型的场景是从网页下载一个或多个文件。为此，请使用 `urlretrieve()` 函数。该函数的参数是一个 URL 和一个本地文件名。以下示例下载一个 zip 文件并将其保存为本地文件：

```python
import urllib.request
url = "https://opendata.toronto.ca/gcc/bikeways_wgs84.zip"
file = "bikeways.zip"
urllib.request.urlretrieve(url, file)
```

本地文件名可以与正在下载的文件相同，但如果保持相同的文件扩展名，也可以使用不同的名称。本地文件保存到当前工作目录，通常是脚本所在的位置。可以使用 `os.chdir()` 更改此目录。

某些文件，如 TXT 或 CSV，可以直接使用 `urlopen()` 函数读取，如下所示：

```python
import urllib.request
url = "https://wordpress.org/plugins/readme.txt"
content = urllib.request.urlopen(url)
for line in content:
    print(line)
```

`urllib.request` 模块包含用于相关任务的功能，包括身份验证、使用代理和处理 cookie。`urllib` 包的其他模块包含用于错误处理和解析 URL 的功能。尽管 `urllib` 提供了打开和读取网页的强大功能，但一个广泛推荐的替代方案是 `requests` 包。该包不是标准库的一部分，必须作为包安装，但它是 argispro-py3 默认环境的一部分。`requests` 包是最受欢迎的 Python 包之一，已成为处理网页的事实标准。

以下示例说明了如何使用 `requests` 包下载 zip 文件：

```python
import requests
url = "https://opendata.toronto.ca/gcc/bikeways_wgs84.zip"
file = "bikeways.zip"
response = requests.get(url)
open(file, "wb").write(response.content)
```

`requests` 模块的 `get()` 函数创建一个 `Response` 对象。该对象允许你使用 `content` 属性访问网页的内容。要保存网页的内容，需要打开一个本地文件并写入内容。这个过程相对于使用 `urllib` 可能显得稍微复杂一些，但 `Response` 对象提供了极大的灵活性。例如，它可以处理 JSON 对象，而 JSON 对象已成为共享表格和空间数据的流行方式。

## 7.5 使用 `csv` 处理 CSV 文件

纯文本文件广泛用于存储和传输数据，但其缺乏格式可能会带来困难。因此，<dfn id="PythonAdv-7.xhtml_comma-separated_values" class="calibre18">逗号分隔值</dfn> (CSV) 就显得非常有用。CSV 文件是一种纯文本文件，其中的值用逗号分隔。CSV 文件比其他形式的纯文本更健壮，因为值之间的分隔符是可预测的——即逗号。

在查看 CSV 文件的使用之前，有必要简要回顾一下处理文本文件的方法，以展示它们的异同。处理文本文件的一种常见方法是使用 `open()` 函数，如下所示：

```python
f = open("C:/Data/mytext.txt")
for line in f:
    <some task>
f.close( )
```

此函数通常用于小文件，但对于较大的文件会成为问题，因为整个文件会被读入内存。一个很好的替代方案是 `fileinput` 模块，它创建一个对象以在 `for` 循环中迭代行，如下所示：

```python
import fileinput
infile = "C:/Data/mytext.txt"
for line in fileinput.input(infile)
    <some task>
```

下面是一个处理文本文件的更完整的示例。该示例是相关的，因为相同的脚本用于说明如何处理 CSV 文件（在本节中）和 Excel 文件（在下一节中）。该示例从文本文件中读取坐标以创建点要素。每行以 ID 号开头，后跟 x 坐标和 y 坐标。这三个值用空格分隔。这些坐标存储在名为 `points.txt` 的纯文本文件中，如图所示。

![名为 points.txt 的文本文件。](img/ch17_fig004.jpg)

<details id="23"><summary>描述</summary>

在记事本中打开的名为 `points.txt` 的文本文件，包含多行文本，其中包括 ID 号和用空格分隔的相应坐标对。</details>

这些坐标用于创建点要素。脚本读取文本文件的内容，并使用 `split()` 方法将每行文本解析为点 ID 号、x 坐标和 y 坐标的单独值。脚本遍历输入文本文件的行，并为每一行创建一个 `Point` 对象。最后一行代码创建点要素。使用 `with` 语句可确保正确关闭文件并避免任何数据锁定。脚本如下：

```python
import arcpy
fgdb = "C:/Demo/Data.gdb"
infile = "C:/Data/points.txt"
fc = "trees"
sr = arcpy.SpatialReference(26910)
arcpy.env.workspace = fgdb
arcpy.CreateFeatureclass_management(fgdb, fc, "Point", 
                                    "", "", "", sr)
with arcpy.da.InsertCursor(fc, ["SHAPE@"]) as cursor:
    point = arcpy.Point()
    with open(infile) as f:
        for line in f:
            point.ID, point.X, point.Y = line.split()
            cursor.insertRow([point])
```

脚本的结果是一个名为 `trees` 的新要素类，其中包含多个点要素。

存储在 CSV 文件中的相同坐标在另一个遵循相同一般步骤的脚本中使用。相同坐标的 CSV 版本如图所示。正如预期的那样，值之间的分隔符是逗号，没有空格。

![在记事本中打开的名为 points.csv 的 CSV 文件，包含相同的坐标，用逗号分隔。](img/ch17_fig005.jpg)

CSV 文件在记事本中显示，记事本不应用任何格式。但请记住，如果你安装了 Microsoft Office，打开 CSV 文件的默认应用程序是 Microsoft Excel，尽管 CSV 文件不是电子表格格式。

在 Python 中处理 CSV 文件是使用 `csv` 模块完成的，该模块是标准库的一部分。你首先导入 `csv` 模块，打开 CSV 文件，然后使用 `csv.reader()` 函数读取文件内容，如下所示：

```python
import csv
f = open("C:/Data/test.csv")
for row in csv.reader(f)
    <some task>
f.close()
```

这段代码看起来类似于处理常规文本文件，但使用了 `csv` 模块。一个关键区别是每行（或行）内容的读取方式。对于文本文件，你必须知道单行文本中值之间的分隔符是什么，并相应地使用 `split()` 方法。相反，对于 CSV 文件，分隔符预期是逗号，因此不需要指定分隔符。相反，当使用 `csv.reader()` 函数时，值以列表形式返回。以下是完整的脚本，其中更改部分已突出显示：

```python
import arcpy
import csv
fgdb = "C:/Data/Demo.gdb"
infile = "C:/Data/points.csv"
fc = "trees"
sr = arcpy.SpatialReference(26910)
arcpy.env.workspace = fgdb
arcpy.CreateFeatureclass_management(fgdb, fc, "Point", 
                                    "", "", "", sr)
with arcpy.da.InsertCursor(fc, ["SHAPE@"]) as cursor:
    point = arcpy.Point()
    with open(infile) as f:
        for line in csv.reader(f):
            point.ID, point.X, point.Y = line[0], line[1], line[2]
            cursor.insertRow([point])
```

为了清晰起见，`for` 循环可以写成如下形式：

```python
 point.ID = line[0]
            point.X = line[1]
            point.Y = line[2]
```

正如代码示例所示，两个脚本之间的差异很细微。通常，与文本文件相比，处理 CSV 文件更健壮，因为 CSV 格式更可预测。



ArcGIS Pro 将 CSV 文件识别为一种数据格式。在目录窗格中查看时，CSV 文件显示为一个带有文本图标的条目，如图所示。

![CSV 文件的目录视图，带有指示文本的图标。](img/ch17_fig006.jpg)

当添加到地图时，CSV 文件显示为一个表，如图所示。

![CSV 文件在地图内容中显示为独立表。](img/ch17_fig007.jpg)

CSV 文件可以直接在许多将表作为输入的地理处理工具中使用，包括 `XY 表转点` 和 `导出表`。当 CSV 文件不包含带有字段名的标题行时，会添加默认字段名——即 `Field1`、`Field2` 等。该图展示了将 CSV 文件用作表输入行源的示例。

![导出表工具对话框，显示文件 points.csv 作为输入参数。](img/ch17_fig008.jpg)

尽管 CSV 文件可以在 ArcGIS Pro 中直接使用，但在 Python 中使用它们能提供更大的灵活性。

## 7.6 使用 `openpyxl` 处理 Excel 文件

另一种广泛用于数据处理的格式是 Excel 电子表格。除了表格信息外，Excel 文件还可以包含其他元素，包括公式、图表和图像。尽管 Excel 文件通常用于处理表格信息，但它们不是数据库格式。适用于数据库表的典型规则不适用于电子表格。例如，电子表格可以包含空行和空列，这在数据库表中是不支持的。

尽管 Excel 电子表格不代表数据库格式，但它们在数据输入和处理方面使用如此广泛，以至于能够在 Python 中处理它们是一项有用的技能。许多 GIS 工作流也使用 Excel 文件，无论是作为数据输入还是作为在其他应用程序中使用的输出。

Python 中有几个模块可以处理 Excel 文件，但最广泛使用的是 `openpyxl`。这个包不是 Python 标准库的一部分，但它是 ArcGIS Pro 中 `arcgispro-py3` 默认环境的一部分。`openpyxl` 包处理 `.xlsx` 格式的 Excel 文件。要处理 `.xls` 格式的文件，你可以使用 `xlrd` 包作为替代方案。你也可以使用 Pandas（在第 7.9 节讨论）来处理任一 Excel 格式。

典型的 Excel 文件与纯文本或 CSV 格式的表格数据有些不同。首先，一个 Excel 文件可以包含多个工作表，每个工作表代表一个单独的表。除了打开 Excel 文件外，你还必须指向一个特定的工作表。其次，Excel 工作表中的数据输入在单元格中，这些单元格按行和列组织。你必须引用一个特定的单元格，然后获取其值。`openpyxl` 模块提供了用于这些任务的函数和类。

第一步是打开一个 Excel 文件，也称为工作簿。你可以使用 `openpyxl.load_workbook()` 函数，如下所示：

```python
import openpyxl
book = openpyxl.load_workbook("C:/Data/Example.xlsx")
```

此函数返回一个 `Workbook` 对象。

接下来，可以使用 `Workbook` 对象的方法来获取 Excel 文件中的工作表。你可以使用 `sheetnames` 属性获取所有工作表的列表：

```python
sheets = book.sheetnames
```

你可以使用 `worksheet()` 方法并指定索引号来获取特定的工作表：

```python
sheet = book.worksheets[0]
```

一旦你有了单个工作表，就可以通过引用行和列开始处理单元格及其值。你必须首先引用一个单元格，然后才能使用该单元格的值。例如，可以按如下方式引用单个单元格：

```python
b3 = sheet["B3"]
print(b3.value)
```

第一行代码返回一个 `Cell` 对象，`value` 属性返回单元格值。获取单元格的另一种方法是写出列和行号：

```python
b3 = sheet.cell(column=2, row=3)
print(b3.value)
```

请注意，第一行或列的整数是 1，而不是零 (0)。

更典型的场景是读取所有单元格，而不是一个或多个特定单元格。你可以通过使用 `iter_cols()` 方法迭代列或使用 `iter_rows()` 方法迭代行来读取所有单元格。以下示例使用 `iter_cols()` 读取工作表中的所有单元格值：

```python
for col in sheet.iter_cols():
    for cell in col:
        print(cell.value)
```

使用 `iter_rows()` 方法迭代行的工作方式如下：

```python
for row in sheet.iter_rows():
    for cell in row:
        print(cell.value)
```

两种方法都打印所有单元格的所有值，但顺序不同。第二种方法（即逐行读取值）更典型，因为它类似于读取文本或 CSV 文件中的行。

默认情况下，`iter_cols()` 和 `iter_rows()` 方法会持续读取，直到没有更多具有有效单元格值的列或行。这些方法不会在遇到空列时停止读取，而是继续读取行和列，直到没有更多具有值的单元格为止。

使用 `iter_cols()` 和 `iter_rows()` 的替代方法是从其起始值（数字 1）开始迭代列或行，直到读取完具有有效单元格值的最大列数或行数。这个最大值可以使用工作表的 `max_col` 或 `max_row` 属性获得。

因为单元格值可能为空，所以你可能需要检查单元格是否包含值。检查单元格是否包含值的代码是

```python
if cell.value != None:
```

此代码可以更简单地重写为

```python
if cell.value:
```

之前用于处理 CSV 文件的相同脚本经过调整，如下所示以处理 Excel 文件。提醒一下，该脚本从文件中读取坐标以创建点要素。此文件的 Excel 版本如图所示。

![带有 ID 号和相应坐标对的文本文件的 Excel 版本。](img/ch17_fig009.jpg)

使用 `openpyxl` 模块处理 `.xlsx` 格式 Excel 文件的脚本如下。与之前一样，相对于处理文本文件的更改已突出显示。

```python
import arcpy
import openpyxl
```

```python
fgdb = "C:/Data/Demo.gdb"
infile = "C:/Data/points.xlsx"
fc = "points"
sr = arcpy.SpatialReference(26910)
arcpy.env.workspace = fgdb
arcpy.CreateFeatureclass_management(fgdb, fc, "Point", 
                                    "", "", "", sr)
with arcpy.da.InsertCursor(fc, ["SHAPE@"]) as cursor: 
    point = arcpy.Point()
    book = openpyxl.load_workbook(infile) 
    sheet = book.worksheets[0] 
    for i in range (1, sheet.max_row + 1): 
        point.ID = sheet.cell(row = i, column = 1).value
        point.X = sheet.cell(row = i, column = 2).value
        point.Y = sheet.cell(row = i, column = 3).value 
        cursor.insertRow([point])
```

在此脚本解决方案中，`load_workbook()` 函数打开 Excel 文件。通过使用 `worksheets[0]` 选择感兴趣的工作表，这选择了第一个（也是唯一的）工作表。接下来，脚本从第一行（第 1 行）开始迭代工作表的行，直到没有更多行（`max_row`）。`range` 函数不包含结束值，因此添加了 `a + 1` 以确保包含 Excel 表中的最后一个值。另一种迭代方式是使用 `sheet.iter_rows()`。因为总共只有三列，所以脚本中指定了列号。对于许多列，另一种解决方案是使用 `for row in sheet.iter_rows():` 和 `for cell in row:` 迭代行和列。最后，使用 `value` 属性获取单元格值，并将这些值分配给 `Point` 对象的 `ID`、`X` 和 `Y` 属性。



`openpyxl`模块可用于执行许多其他任务，包括处理单元格格式和样式；修改颜色、字体、图案和边框；处理公式；以及处理图表。简而言之，Excel 中执行的大多数任务都可以在一定程度上使用 Python 实现自动化。

此外，需要注意的是，ArcGIS Pro 有两个处理 Excel 文件的标准工具。这些工具是`Excel to Table`（将 Excel 文件中的单个工作表转换为 ArcGIS Pro 兼容的表格格式）和`Table to Excel`（将 ArcGIS Pro 中的表格转换为包含单个工作表的 Excel 文件）。这两个工具都支持`.xls`和`.xlsx`格式。这些工具对 Excel 中表格数据的组织方式做出了一些假设，因此可能不适用于所有表格数据集。像`openpyxl`这样的模块让你能更精细地控制如何管理 Excel 文件中的数据（包括处理多个工作表的能力），但对于格式规范、仅使用单个工作表的 Excel 文件，ArcGIS Pro 中的标准工具可能就足够了。

## 7.7 使用`json`处理 JSON

JavaScript 对象表示法（JSON）是一种基于文本的数据格式，用于在应用程序之间共享数据。JSON 起源于 JavaScript 编程语言。然而，JSON 已成为其自身的标准，并被认为是语言无关的，这意味着它独立于特定的编程语言。因此，它被广泛用于不同平台上的多种编程语言，并已成为事实上的信息共享标准。这种用法包括空间数据集。

考虑一个简单的 JSON 文件示例。以下示例通过姓名、爱好、年龄和子女来描述一个人。每个子女也有姓名和年龄。

```json
{
    "firstName": "Jennifer",
    "lastName": "Smith",
    "hobbies": ["dancing", "tattoos", "geocaching"],
    "age": 42,
    "children": [
        {
            "firstName": "Mark",
            "age": 7
        },
        {
            "firstName": "Ashley",
            "age": 11
        }
    ]
}
```

请注意，其缩进和括号的使用与 Python 不同，因为它基于 JavaScript。该示例说明 JSON 支持数字和字符串等数据类型，以及列表和对象。还要注意，其结构看起来有点像 Python 字典。JSON 建立在两种结构类型之上：(1) 名称/值对的集合，以及 (2) 值的有序列表。这些类型是编程中的通用数据结构，这使得 JSON 可以与多种编程语言互换使用。

在 Python 中直接处理 JSON 对象可以使用标准库中的`json`模块来实现。该模块可用于在 JSON 和 Python 之间进行转换。Python 中的 JSON 对象是通过将整个对象作为字符串输入来创建的。以下示例使用这个简化的 JSON：

```json
{
    "name": "Joe",
    "languages": ["Python", "Java"]
}
```

因为 JSON 是一种基于文本的格式，所以 JSON 对象是作为字符串创建的，如下所示：

```python
import json
person = '{"name": "Joe", "languages": ["Python", "Java"]}'
```

可以使用`json`模块的`loads()`函数将 JSON 对象转换为 Python 字典，如下所示：

```python
py_person = json.loads(person)
print(py_person["languages"])
```

结果打印如下：

```
['Python', 'Java']
```

JSON 对象也可以存储为扩展名为`.json`的文本文件。`json`模块的`load()`函数可以读取此文件并将其转换为 Python 字典。在以下示例中，`person.json`文件包含与前面引用的 JSON 对象相同的文本：

```python
import json
person = open("person.json")
py_person = json.load(person)
print(py_person["languages"])
```

可以使用`json`模块的`dumps()`函数将 Python 字典转换为 JSON 对象，如下所示：

```python
import json
person = {"name": "Joe", "languages": ["Python", "Java"]}
json_person = json.dumps(person)
print(json_person)
```

结果将整个 JSON 对象打印为一个字符串。

`dump()`函数可用于将 JSON 对象写入文件，如下所示：

```python
import json
person = '{"name": "Al", "languages": ["Python", "C"]}'
json_file = open("newperson.json", "w")
json.dump(person, json_file)
json_file.close()
```

为了提高 JSON 文件的可读性，使用美化打印 JSON（也称为 Pretty JSON 或 PJSON）很有用。例如，前面的示例将 JSON 对象打印为一个简单字符串，如下所示：

```python
import json
person = {"name": "Joe", "languages": ["Python", "Java"]}
json_person = json.dumps(person)
print(json_person)
```

结果是一个普通字符串：

```
{"name": "Joe", "languages": ["Python", "Java"]}
```

可以通过使用`dumps()`函数的附加参数来修改格式，包括缩进：

```python
json_person = json.dumps(person, indent=4)
```

结果是一个更清晰地展示 JSON 对象组织结构的格式，如下所示：

```json
{
    "name": "Joe",
    "languages": [
        "Python",
        "Java"
    ]
}
```

通过添加参数`sort_keys=True`可以实现额外的排序。使用 PJSON 对实际数据没有影响，并且保存到文件时，文件扩展名相同。

JSON 被广泛用于数据共享，并已成为地理空间社区中流行的格式。作为这种广泛接受度的一个例证，ArcGIS Pro 有用于与 JSON 相互转换的标准工具——即`Features to JSON`和`JSON to Features`。JSON 也用于使用 ArcGIS REST API 创建的服务中。此外，GeoJSON 格式已被开发为一种将地理数据表示为 JSON 的文件格式。这两种格式都被广泛使用，许多应用程序可以处理这两种格式。JSON 的文件扩展名是`.json`，而 GeoJSON 的文件扩展名是`.geojson`。

你可以在 Python 脚本中以多种方式处理 JSON 对象。首先，JSON 被广泛用作从在线资源下载数据时的替代文件格式——例如，使用`urllib`或`requests`。其次，你可以使用 ArcGIS Pro 中的标准工具（如`Features to JSON`）转换现有的空间数据。第三，你可以直接在脚本中处理 JSON 对象——例如，通过使用`arcpy.da`模块的游标或在脚本本身中创建 JSON 对象（如前面的示例所示）。一些额外的示例说明了其中一些场景。

前面的 JSON 文件示例不包含地理数据，因此继续使用一个包含地理数据的示例会很有帮助。考虑一个包含单个多边形要素和少量属性的宗地要素类。

![ArcGIS Pro 中宗地多边形的几何形状和属性。](img/ch17_fig010.jpg)

当此多边形要素转换为 JSON 时，空间数据仅表示为文本，可以使用简单的文本编辑器（如记事本）查看。JSON 文件的第一部分包括属性表中的字段信息（`FID`和`PARCEL_ID`）、几何类型（多边形）和空间参考（工厂代码 2277）。请注意，`Shape`字段未包含在内，因为此信息通过几何类型、坐标系和实际坐标来捕获。

![记事本中 polygon.json 文件的第一部分，显示字段和空间参考信息。](img/ch17_fig011.jpg)



JSON 文件的第二部分包含要素信息——在本例中，仅有一个多边形。该信息由两个属性字段的值以及顶点的坐标组成。总共有五个顶点，但第一个和最后一个顶点的坐标值相同且位置重合。环引用表明 JSON 支持使用外环和内环来表示带孔的多边形，但本例中仅需一个环。

![在记事本中显示的 polygon.json 文件第二部分，展示了属性和坐标。](img/ch17_fig012.jpg)

通常不会详细查看 JSON 文件的内容，但它展示了整个空间数据集（包括坐标系、属性结构、属性值和要素）如何仅以文本形式表示。

此处使用的格式采用 PJSON 以提高可读性。若不使用额外格式，整个 JSON 文件将是一长行文本，更难解读。以下是未格式化 JSON 文件的示例。

```json
{"displayFieldName":"","fieldAliases":{"FID":"FID","PARCEL_ID":"PARCEL_ID"},"geometryType":"esriGeometryPolygon","spatialReference":{"wkid":102739,"latestWkid":2277},"fields":[{"name":"FID","type":"esriFieldTypeOID","alias":"FID"},{"name":"PARCEL_ID","type":"esriFieldTypeString","alias":"PARCEL_ID","length":15}],"features":[{"attributes":{"FID":0,"PARCEL_ID":"0206042001"},"geometry":{"rings":[[[3116036.110156253,10071403.570008084],[3115768.3600355834,10071482.069851086],[3115847.3598775864,10071747.569976255],[3116114.2300787568,10071667.570136249],[3116036.110156253,10071403.570008084]]]}}]}
```

如本节前面所述，Python 的`json`模块可以在 JSON 和 Python 对象之间进行转换，ArcGIS Pro 中的地理处理工具可以在存储为文件的 JSON 对象和要素类之间进行转换。此外，ArcPy 函数`AsShape()`可以在 JSON 对象和 ArcPy 几何对象之间进行转换。此功能使得可以使用 JSON 对象来存储和创建空间数据，而无需将数据保存到文件。`arcpy.AsShape()`函数的语法如下：

```
AsShape(geojson_struct, {esri_json})
```

第一个参数是表示为 Python 字典的 JSON 对象。第二个参数指定对象是 JSON（`True`）还是 GeoJSON（`False`）对象。以下示例创建一个带有坐标系的单点要素 JSON 对象，并将其转换为 ArcPy `Point`对象：

```python
import arcpy
geo = {"x": -124.7548, "y": 46.5783, 
       "spatialReference": 
    {"wkid": 4326}}
point = arcpy.AsShape(geo, True)
```

`AsShape()`函数根据输入的 JSON 对象返回一个几何对象。点通过使用`"x"`和`"y"`创建。折线通过使用`"paths"`创建，多边形通过使用`"rings"`创建。例如，以下示例基于坐标列表创建一个`Polyline`对象：

```python
import arcpy
geo = {
    "paths": [
        [[166.4359,19.5043], [166.4699,19.5098],
         [166.5086,19.4887], [166.5097,19.4668],
         [166.4933,19.4504], [166.4617,19.4410]]],
    "spatialReference": {"wkid":4326}}
polyline = arcpy.AsShape(geo, True)
```

请注意，为了减少显示行数，最后一个示例并未完全保持 PJSON 格式。

到目前为止使用的 JSON 对象相对简单，因为它们只包含单个要素。一个使用多个点要素的 JSON 对象示例如下：

```json
{"features":[{"geometry":{"x":3116036,"y":10071403}},
             {"geometry":{"x":3115768,"y":10071482}},
             {"geometry":{"x":3115847,"y":10071747}}]}
```

此 JSON 对象也可以使用`load()`或`loads()`函数转换为 Python 字典，将每个点转换为几何对象需要遍历`features`键。

本节中的示例说明了如何通过将 JSON 对象编写为 Python 字典来创建几何对象。更复杂的 JSON 对象可以从文本文件中读取，并使用`json`模块的`load()`函数转换为 Python 字典。

## 7.8 使用 NumPy 数组

NumPy 是一个用于促进大数据集快速处理的 Python 包。NumPy 是“numerical Python”的缩写，该包旨在支持科学计算。它通常发音为*NUM-pie*，但有时也发音为*NUM-pee*。它是名为 SciPy（发音为*Sigh Pie*）的更大 Python 包集合的一部分，该集合还包括 Matplotlib、IPython 和 Pandas。NumPy 使用一种称为 NumPy 数组的数据结构，也称为多维数组或 n 维数组。

为什么使用 NumPy？首先，与其他模块或包执行类似任务相比，它通常运行更快。其次，它包含许多其他包中没有的处理和分析算法。第三，NumPy 数组数据结构被许多其他包使用，因此 NumPy 用于数据交换。在 GIS 背景下，NumPy 通常用于处理大型栅格数据集，作为遥感或空间分析工作流的一部分。

Python 使用几种数据结构，通常分为两类。第一类是数字，包括整数和浮点数。第二类是序列，包括字符串、列表和元组。NumPy 使用一种称为数组的不同数据结构。从设计上讲，这种结构更接近计算机硬件的工作方式，这是它更快的原因之一。数组是为科学计算设计的。它们类似于 Python 列表，但是是 n 维的，而列表只有一维。

NumPy 数组通常由数字组成，这些值通过正整数元组进行索引。数组是多维的，数组的每个维度称为一个轴。数组中的轴数也称为秩。每个轴都有一个长度，即该轴中的元素数量，就像列表一样。单个维度中的所有数字都是相同的类型。数组支持切片和索引的使用，就像列表一样。一个简单数组的示例是`[0, 1, 2, 3]`。此数组的维度或秩为 1，因为它只有一个轴。第一个（也是唯一的）轴的长度为 4。一维（或 1D）NumPy 数组类似于列表。

考虑如何创建此数组，如下所示：

```python
import numpy as np
a = np.array([0, 1, 2, 3])
```

导入 NumPy 包，按照惯例，它被导入为`np`，但并非必须以此方式导入。NumPy 数组对象使用`array()`函数创建，该函数的参数是一个 Python 列表。此示例有效地将列表转换为数组。

创建数组后，您可以检查其一些属性。`ndim`属性返回数组的维度，如下所示：

```python
print(a.ndim)
```

此属性返回值 1。

您可以使用`len()`函数确定数组的长度（或大小）：

```python
print(len(a))
```

此函数返回第一个维度的长度——在本例中为 4。

接下来，考虑一个 2D 数组：

```python
b = np.array([[0, 1, 2, 3], [4, 5, 6, 7], [8, 9, 10, 11]])
print(b.ndim)
print(len(b))
```

示例中`array()`函数的参数是一个列表的列表。代码返回数组维度的值为 2，第一个维度的大小值为 3。`shape`属性返回所有维度的大小：

```python
print(b.shape)
```



### NumPy 数组的维度与创建

此属性返回值为 (3, 4)。该示例数组也被称为 3 × 4（三乘四）数组。二维 NumPy 数组类似于表格或矩阵。在此示例中，表格有三列四行，尽管行和列的概念并不完全适用于数组。

可以按如下方式创建三维数组：

```python
import numpy as np
c = np.array([[[1], [2], [3]], [[4], [5], [6]]])
```

此代码创建了一个具有三个维度的数组，其 `shape` 属性为 (2, 3, 1)，即一个 2 × 3 × 1 数组。三维数组没有等价的术语，尽管有时被称为三维矩阵。同样的方法可以继续用于创建四维、五维及更高维度的数组。这一特性是 NumPy 数组被称为 n 维数组的原因，其中 n 是一个正整数。

重要的是要理解这里维度的含义。创建 NumPy 数组时，维度是数据维度，而不是坐标空间的维度。在 GIS 中，通常将二维视为空间（x,y 坐标），三维视为水平加垂直空间（x,y,z 坐标）。在 NumPy 数组中，位置（x,y 或 x,y,z）只是一个维度。坐标通常作为元组存储在这个维度中。例如，二维空间中一个点的坐标（例如，(1512768, 3201482)）本身就是一个秩为 1 的数组，因为它只有一个轴。因此，NumPy 中的维度与 GIS 中考虑坐标时通常所想的不同。基本上，坐标代表一个维度，其他维度可以是属性值和时间等事物。

以下示例将两个点表示为一个 NumPy 数组，每个点包含一个 ID 和一对 x,y 坐标：

```python
import numpy as np
newarray = np.array([(1, (471316, 5130448)), (2, (470402, 5130249))])
```

此代码表示一个二维数组，第一维代表属性值（本例中为 ID），第二维代表坐标（本例中为 x,y 值的元组，但也可以是 x,y,z）。

### 创建 NumPy 数组

NumPy 数组可以通过多种方式创建。值可以直接输入到代码中，如前面的示例所示。Python 序列（如列表和元组）可以转换为数组。现有数据源也可以转换，包括表格、要素类和栅格数据集。最后，一些 NumPy 函数可以从头开始创建数组。这些函数包括用于创建仅包含零值的数组的 `zeros()` 函数、用于创建仅包含一值的 `ones()` 函数，以及用于创建数字序列的 `arrange()` 函数。这些函数的 `shape` 参数设置数组的维度和每个维度的大小。例如，以下代码创建一个值为零的二维 3 × 5 数组：

```python
import numpy as np
zeroarray = np.zeros((3, 5))
```

此代码创建如下数组：

[[0, 0, 0, 0, 0],

[0, 0, 0, 0, 0],

[0, 0, 0, 0, 0]]

`arrange()` 函数可以将数字序列转换为数组，类似于 Python 的内置 `range()` 函数。以下示例创建一个一维数组：

```python
import numpy as np
newarray = np.arange(1, 10)
```

此代码创建如下数组：

[1, 2, 3, 4, 5, 6, 7, 8, 9]

数组对象的 `reshape()` 方法可以将数字序列修改为所需的数组：

```python
import numpy as np
array3x3 = np.arange(1, 10).reshape((3, 3))
```

此代码基于原始数组中的值创建一个 3 × 3 数组，如下所示：

[[1, 2, 3],

[4, 5, 6],

[7, 8, 9]]

这里的示例仅使用一维和二维数组，因为它们易于可视化，但相同的方法和函数可用于任何多维数组。

### 数据类型

与 Python 中常见的情况一样，数据类型源自值。考虑以下数组：

```python
import numpy as np
a = np.array([2, 3, 4])
print(a.dtype)
```

此代码返回 `int32` 作为数据类型——即 32 位整数。您可以在创建数组时显式指定数据类型，而不是依赖动态分配，如下所示：

```python
import numpy as np
b = np.array([2, 3, 4], dtype="float32")
```

此代码将数据类型指定为 32 位浮点数，即使值是整数。

### 从现有数据转换

从头开始创建 NumPy 数组并不常见，尽管它们允许您使用易于可视化的值来练习操作数组。在 GIS 工作流中，更常见的场景是将现有数据集转换为 NumPy 数组进行处理。ArcPy 包含几个用于此转换的函数。要在栅格数据和 NumPy 数组之间转换，ArcPy 有两个函数。它们是 ArcPy 的常规函数，而不是 `arcpy.sa` 模块的函数：

*   `NumPyArrayToRaster()`

*   `RasterToNumPyArray()`

要在要素类、表格和 NumPy 数组之间转换，`arcpy.da` 模块有四个函数：

*   `FeatureClassToNumPyArray()`

*   `NumPyArrayToFeatureClass()`

*   `TableToNumPyArray()`

*   `NumPyArrayToTable()`

还有一个名为 `ExtendTable()` 的附加函数，它基于一个公共属性字段将 NumPy 数组的内容连接到现有表。此函数相当于表连接，但在表和 NumPy 数组之间进行。

### 使用 `FeatureClassToNumPyArray()` 函数

这些函数的使用通过 `arcpy.da` 模块的 `FeatureClassToNumPyArray()` 函数的示例来说明。此函数的语法如下：

```
FeatureClassToNumPyArray(in_table, field_names, {where_clause}, 
                         {spatial_reference}, {explode_to_points}, 
                         {skip_nulls}, {null_value})
```

此函数的第一个必需参数是输入要素类、图层、表或表视图。第二个必需参数是字段名称的列表或元组。对于单个字段，可以使用字符串。您可以使用星号（`*`）来访问所有字段，但通常不建议使用此用法。为了获得更好的性能，您应该将字段范围缩小到当前任务所需的字段。可以使用几何标记（例如，`SHAPE@XY`），但不能使用完整的几何对象（即，`SHAPE@`）。这里的参数类似于 `arcpy.da` 模块中游标类使用的参数。创建游标对象时，第一个参数是要素类、图层、表或表视图，第二个参数是字段名称的列表或元组，包括几何标记。

以下示例脚本将要素类的一个字段转换为 NumPy 数组并计算一个简单的统计量：

```python
import arcpy
import numpy
input = "C:/Data/Usa.gdb/Counties"
c_array = arcpy.da.FeatureClassToNumPyArray(input,("POP2010"))
print(c_array["POP2010"].sum())
```

这个计算使用 ArcGIS Pro 中的工具或不使用 NumPy 的简单 Python 脚本就很容易完成，但 NumPy 通常快得多，并且包含 ArcPy 中没有的其他功能。以下示例使用 `corrcoef()` 函数来确定数据库表中两个变量之间的双变量相关系数：

```python
import arcpy
import numpy
input = "C:/Project/health.dbf"
field1 = "VAR3"
field2 = "VAR4"
h_array = arcpy.da.TableToNumPyArray(input, (field1, field2))
print(numpy.corrcoef((h_array[field1], array[field2]))[0][1])
```

在此脚本中，使用 ArcPy 的 `TableToNumPyArray()` 函数基于两个感兴趣的字段创建一个二维 NumPy 数组，并使用 NumPy 的 `corrcoef()` 函数创建数组两个轴之间的双变量相关矩阵。由于该函数返回一个 2 × 2 矩阵（以数组形式），因此末尾的两个索引用于仅获取感兴趣的一个值，即单个相关系数。

### 结构化数组

要处理地理数据，我们经常需要一个结构化数组，它包含字段或结构体，用于将数据映射到表中的字段。以下是一个结构化数组的简单示例：



```
import numpy
a = numpy.array([(1, 2.4, "Hello"), (2, 3.7, "World")],
                dtype=[("field0", "int32"), ("field1", "float32"),
                ("field2", (str, 10))])
```

为了分解说明，这个数组中的每个元素都是一个包含三个元素的记录。这些元素被赋予了默认的字段名 `field0`、`field1` 和 `field2`。数据类型分别是 32 位整数、32 位浮点数和一个最多 10 个字符的字符串。请注意，这些值是以元组的形式输入的，因此它只是一个单维数组。结果是一个长度为 2 的一维数组。

你现在应该能够理解 ArcGIS Pro 帮助页面中关于“在 ArcGIS 中使用 NumPy”的示例了。该示例展示了如何使用结构化数组首先将地理数据创建为 NumPy 数组，然后将其转换为要素类。

```
import arcpy
import numpy
outfc = "C:/Data/Texas.gdb/fd/pointlocations"
pt_array = numpy.array([(1, (471316.38, 5000448.78)),
                       (2, (470402.49, 5000049.21))],
                       numpy.dtype([("idfield", numpy.int32),
                       ("XY", "<f8", 2)]))
sr = arcpy.Describe("C:/Data/Texas.gdb/fd").spatialReference
arcpy.da.NumPyArrayToFeatureClass(pt_array, outfc, ["XY"], sr)
```

这个 NumPy 数组包含一个二维数组，其中存储了 ID 字段的值和包含 x,y 坐标的元组。`NumPyArrayToFeatureClass()` 函数用于从该数组创建要素类。虽然将数组转换为要素类远不如反向操作常见，但该示例的语法有助于理解如何为地理数据创建结构化数组。

除了单独使用 NumPy 之外，使用 NumPy 的一个主要原因是 NumPy 数组被其他 Python 包所使用，包括 GDAL（栅格和矢量数据处理）、Matplotlib（创建图表）、Pandas（数据处理和分析）以及 SciPy（科学计算）。所有这些包都是 ArcGIS Pro 中 `arcgispro-py3` 默认环境的一部分。

## 7.9 使用 Pandas 进行数据分析

表格数据在 GIS 工作流中被广泛使用，包括使用各种格式，如文本文件、CSV 文件、Excel 文件、地理数据库表等。Python 可以处理所有这些格式，但通常需要为特定格式使用特定的模块或包。Pandas 已成为 Python 中处理表格数据最广泛使用的包之一，其优势之一是能够处理多种格式。Pandas 作为 `arcgispro-py3` 默认环境的一部分被安装。Pandas 这个名称源自“面板数据”一词，该术语在统计学中用于描述在多个时间段内进行观测的数据集。

与任何其他包一样，Pandas 必须在脚本中导入。通常按如下方式导入：

```
import pandas as pd
```

使用 `import-as` 并非必须，但许多使用 Pandas 的脚本都采用这种表示法。

Pandas 中最重要的数据结构之一是 DataFrame。Pandas DataFrame 是一个用于存储值的二维结构。它基本上是一个包含行和列的表格。列有名称（类似于字段），行有索引值。你可以从头创建一个 DataFrame，也可以通过从其他格式（如 NumPy 数组或 CSV 文件）转换来创建 DataFrame。以下示例使用 CSV 文件。

使用 Pandas 读取 CSV 文件可以通过 `read_csv()` 函数完成。该函数返回一个 `DataFrame` 对象，如下所示：

```
import pandas as pd
df = pd.read_csv("health.csv")
```

你可以通过打印来检查 DataFrame 的内容。一种常见的方法是使用 DataFrame 对象的 `head()` 方法仅打印前几行。默认情况下，此方法打印前五行，但你可以指定一个不同的整数值，如下所示：

```
print(df.head(10))
```

结果是 Pandas DataFrame 的前 10 行，如图所示。

![打印的 Pandas DataFrame 前 10 行，数据按行和列组织。](img/ch17_fig013.jpg)

你也可以使用 `tail()` 方法打印最后几行，或使用 `sample()` 方法打印随机样本行。

该示例说明了 DataFrame 的基本结构。DataFrame 由行和列组成。列名来自输入文件的标题行。行有一个从零开始的索引号。这种基本结构类似于其他应用程序（包括 ArcGIS Pro 和 Excel）组织表格数据的方式。Pandas 如此强大的原因在于，它能轻松地将数据加载到可用的结构中，然后操作数据。

选择特定列进行操作可以通过将列名指定为列表来完成，如下所示：

```
df[["FIPS", "Diabetes"]]
```

这里需要双括号：外层括号表示你要选择列，内层括号指定一个列名列表。

要处理结果，你可以将结果赋值给一个新的 DataFrame。你可以打印结果以确认内容，如下所示：

```
small_df = df[["FIPS", "Diabetes"]]
print(small_df.head())
```

可以通过更改列名列表的顺序来更改列的顺序，如下所示：

```
new_df = df[["FIPS", "Median_hh_income", "Diabetes"]]
print(new_df.head())
```

结果将按新指定的列名顺序打印，如图所示。

![打印的 Pandas DataFrame 前五行，仅包含按指定顺序排列的三列。](img/ch17_fig014.jpg)

DataFrame 是一个二维数据结构，但如果列数减少到一列，它实际上就变成了一个一维数据结构。在 Pandas 中，这种结构被称为 Pandas Series。你可以从头创建一个 Pandas Series，通过从另一个源读取数据，或者仅从现有 DataFrame 中选择一列。以下示例说明了后一种方法：

```
import pandas as pd
df = pd.read_csv("health.csv")
s = df["Diabetes"]
print(s.head())
```

结果打印出单列，如图所示。

![打印的 Pandas Series 前五行，仅包含单列。](img/ch17_fig015.jpg)

Pandas Series 是一个用于存储值的一维数据结构，类似于列表或一维 NumPy 数组。如打印结果所示，行有索引，列有名称，但由于它只有一列，因此不显示为标题。

回到 DataFrame 的操作，选择和重新排序列只是使用 Pandas 可以完成的众多任务之一。另一个常见任务是筛选特定值。例如，原始数据包含美国每个县的记录。要获取仅包含一个州的行的 DataFrame，请使用如下表达式：

```
STATE_NAME == "Florida"
```

此代码返回 `True` 或 `False` 的值，类似于 SQL 语句。以下代码使用此表达式筛选数据，并将结果存储为新的 DataFrame 对象。为清晰起见，显示了整个代码，如下所示：

```
import pandas as pd
df = pd.read_csv("health.csv")
fl_df = df[df.STATE_NAME == "Florida"]
print(fl_df.head())
```

结果是一个新的 DataFrame 对象，仅包含与感兴趣州对应的行。

![打印的 Pandas DataFrame 前五行，包含佛罗里达州各县的数据。](img/ch17_fig016.jpg)

最后一个示例很好地说明了 Pandas 在将数据组织到可用结构中并操作数据方面的有效性。只需几行代码即可读取 CSV 文件并根据值筛选数据。



许多其他数据操作也是可能的，包括计数、描述性统计和聚合。以下示例仅展示了其中几种可能性。

以下脚本筛选出特定列具有最大值的记录：

```python
import pandas as pd
df = pd.read_csv("health.csv")
print(df.loc[df["Obese"].idxmax()])
```

在此示例中，`df["Obese"].idxmax()` 返回列名 `Obese` 具有最大值的行的索引，而 `df.loc[]` 返回该索引对应的行。

结果打印出最高的肥胖率，如图所示。

![打印了单个州（阿拉巴马州）健康数据的 Pandas DataFrame 单条记录。](img/ch17_fig017.jpg)

以下脚本按州确定 `Obese` 列的中位数：

```python
import pandas as pd
df = pd.read_csv("health.csv")
new_df = df.groupby("STATE_NAME").median()["Obese"]
print(new_df.head(10))
```

在此示例中，`groupby("STATE_NAME")` 根据列名 `STATE_NAME` 聚合数据，`median()` 方法在聚合的基础上确定每列的中位数，而 `["Obese"]` 仅选择感兴趣的列以供打印。

结果打印出每个州的肥胖症中位数，如图所示。

![打印了按州划分的肥胖症中位数的前 10 条记录。](img/ch17_fig018.jpg)

这些示例说明了 Pandas 使用 Python 操作数据的多功能性。Pandas 可以完成许多其他任务，包括处理缺失数据、重塑数据（透视、追加行或列、排序）、创建子集（删除重复项、过滤）、汇总数据、聚合数据、合并数据集（表关联）以及基本绘图。

此外，Pandas 可以读取多种格式的数据，包括 NumPy 数组、文本文件、CSV 文件、Excel 文件（`.xls` 和 `.xlsx`）、JSON 字符串、HTML 文件、SQL 表以及其他多种格式。这种多功能性，结合使用 DataFrames 的有效数据操作技术，使 Pandas 成为数据科学社区中最受欢迎的 Python 包之一。它并没有使其他包过时，但学习了 Pandas 的程序员往往会大大减少对 `csv` 和 `openpyxl` 等单独模块/包的使用。

Pandas 的功能通过 GeoPandas 包得到扩展。该包扩展了 Pandas 使用的数据类型，以允许进行几何操作。GeoPandas 的两个主要数据结构是 `GeoSeries` 和 `GeoDataFrames`，分别用于存储矢量对象的几何图形和属性。其结果是一套强大的矢量数据操作工具。在底层，GeoPandas 使用了其他几个 Python 包来处理地理空间数据，包括用于几何操作的 Shapely、用于文件访问的 Fiona 以及用于绘图的 Matplotlib。一旦你开始使用开源 Python 包，你就会意识到它们经常被一起使用。

## 7.10 使用 Matplotlib 进行数据可视化

Python 的标准库包含有限的数据可视化功能，但有许多可用的包来支持创建 2D 和 3D 图形。其中使用最广泛的是 Matplotlib。Matplotlib 使得创建各种图形成为可能，这些图形增强了 ArcGIS Pro 中的图形。Matplotlib 的功能与 MATLAB 的绘图能力相当，该软件的用户会发现学习 Python 中的 Matplotlib 相对容易。MATLAB 是一种专有的编程语言和数值计算环境。

Matplotlib 包包含用于简单任务的 `pyplot` 模块，但也存在许多其他模块用于更复杂的任务，例如控制线条样式、颜色、字体等。Matplotlib 是 `arcgispro-py3` 默认环境的一部分。本节说明如何使用 `matplotlib.pyplot` 创建基本图形。

使用 `pyplot` 模块的第一步是按如下方式导入它：

```python
import matplotlib.pyplot as plt
```

使用 `import-as` 不是必需的，但使用它来缩短代码是常见的做法。同样，使用名称 `plt` 也不是必需的，但许多脚本使用这种表示法。

Matplotlib 严重依赖 NumPy 数组，NumPy 按如下方式导入：

```python
import numpy as np
```

然而，基本绘图不需要 NumPy，因此并非所有脚本都需要此代码。

创建基本图形可以使用 `pyplot` 模块的 `plot()` 函数完成。2D 绘图的基本语法是

```
plot(x, y, <format>)
```

`x` 和 `y` 的值可以从现有数据中获取，但也可以直接在函数中作为列表输入。`format` 参数是一个字符串，使用颜色、标记样式和线条样式的代码。`format` 参数是可选的，默认值为 `"b-"`，表示一条蓝线。以下示例使用绿色（`"g"`）圆圈（`"o"`）创建五个点的散点图。

```python
plt.plot([1, 2, 3, 4, 5], [2, 4, 3, 5, 4], "go")
```

你可以使用 Python 列表输入图形的值，但在内部所有序列都会转换为 NumPy 数组。然而，除非你专门使用 NumPy 数组作为输入，否则不需要导入 NumPy。

最后一步是使用 `show()` 使图形显示出来：

```python
plt.show()
```

到目前为止的整个脚本如下：

```python
import matplotlib.pyplot as plt
plt.plot([1, 2, 3, 4, 5], [2, 4, 3, 5, 4], "go")
plt.show()
```

运行脚本会在一个简单的查看器中显示图形，如图所示。

![查看器显示五个点的散点图，用绿色圆圈表示。](img/ch17_fig019.jpg)

查看器的性质在不同的 Python IDE 中略有不同，但绘图本身是相同的。你也可以不显示图形，而是将其保存到本地文件，如下所示：

```python
plt.savefig("demoplot.png")
```

可以添加许多细节来控制图形的显示。`axis()` 函数以列表形式控制 x 轴和 y 轴的值，如下所示：[`xmin`, `xmax`, `ymin`, `ymax`]。

```python
plt.axis([0, 6, 0, 6])
```

这些以及其他代码行在使用 `plot()` 创建图形之后，但在显示或保存图形之前使用。

可以使用 `xlabel()` 和 `ylabel()` 函数添加轴标签：

```python
plt.xlabel("variable x")
plt.ylabel("variable y")
```

现在完整的脚本如下：

```python
import matplotlib.pyplot as plt
plt.plot([1, 2, 3, 4, 5], [2, 4, 3, 5, 4], "go")
plt.axis([0, 6, 0, 6])
plt.xlabel("variable x")
plt.ylabel("variable y")
plt.savefig("demoplot.png")
```

生成的图形是一个带有坐标轴和标签的散点图，如图所示。

![五个点的散点图，用绿色圆圈表示，带有格式化的坐标轴和标签。](img/ch17_fig020.jpg)

虽然数据值可以直接作为列表或 NumPy 数组输入到脚本中，但更典型的是从现有数据源读取值。考虑一个示例 CSV 文件，其中包含全球平均海平面上升的时间序列（来源：CSIRO，2015）。数据包括年份和以英寸为单位的海平面值。

![记事本中作为 CSV 文件的年度海平面数据集。](img/ch17_fig021.jpg)

在以下代码示例中，Pandas 用于读取 CSV 文件的内容。每个感兴趣的变量都创建为一个 Pandas Series，这是一个像列表一样的值序列。Matplotlib 用于创建两个变量之间的散点图，包括坐标轴标签和标题。`plot()` 函数的 `markersize` 参数根据观测数量设置合适的大小。代码如下：

```python
import matplotlib.pyplot as plt
import pandas as pd
df = pd.read_csv("sealevel.csv")
year = df["Year"]
sea_levels = df["CSIRO Adjusted Sea Level"]
plt.plot(year, sea_levels, "ro", markersize=2.0)
plt.xlabel("Year")
plt.ylabel("Sea Level (inches)")
plt.title("Rise in Sea Level")
plt.savefig("sealevel.png")
```



最终得到的是一个专业级的图表，仅需几行代码即可生成。

![显示 1880 年至 2000 年期间海平面上升的散点图。](img/ch17_fig022.jpg)

Matplotlib 包含创建许多其他类型图表的功能。熟悉其可能性的最佳方式之一是查看 Matplotlib 主页上的示例图库。

![使用 Matplotlib 可以创建的示例图库。](img/ch07_fig023.jpg)

每个示例都链接到创建该特定示例的完整代码，源代码可以下载为 Python 脚本文件（`.py`）或 notebook 文件（`.ipynb`）。

## 需要记住的要点

*   Python 标准库包含几个在地理处理脚本中广泛使用的附加模块。还可以添加许多其他第三方包来支持 Python 中的 GIS 工作流。

*   Zip 文件广泛用于压缩、组织和传输 GIS 数据集。Python 中的 `zipfile` 模块可以检查 zip 文件的内容、从 zip 文件中提取文件以及创建 zip 文件。

*   XML 文件广泛用于存储数据集。有几个模块和包可以解析 XML 文件的内容并读取感兴趣元素的内容。

*   访问网页内容可以使用 `urllib` 模块完成。典型任务包括读取特定页面的内容或使用 URL 下载文件。一个常用的替代方案是 `requests` 包。

*   处理 CSV 格式的表格数据可以使用 `csv` 模块完成，而 `openpyxl` 包则广泛用于处理 Excel 文件。

*   JSON 已成为一种广泛使用的数据共享格式，`json` 模块可以在 JSON 对象和 Python 之间进行转换。ArcGIS 中的几个工具和 ArcPy 中的函数也可用于处理 JSON 对象。

*   使用 NumPy 包支持的 NumPy 数组数据结构可以方便地快速处理大型数据集。NumPy 数组也广泛用于其他数据分析和可视化包中。有几个工具可用于在 ArcGIS 中的空间数据集和 NumPy 数组之间进行转换。

*   Pandas 已成为在 Python 中处理表格数据的广泛使用的包。Pandas 中的 DataFrame 数据结构对于从不同格式读取数据以及操作数据以进行进一步分析非常有效。

*   Matplotlib 提供了一套完整的工具，用于使用 Python 创建专业级的图形。

*   许多其他包可以扩展脚本的功能。能够使用其中一些包将使你成为更高效的编码者。

## 关键术语

*   <dfn class="calibre18">数组</dfn>

*   <dfn class="calibre18">（NumPy 数组的）轴</dfn>

*   <dfn class="calibre18">内置模块</dfn>

*   <dfn class="calibre18">子元素 (XML)</dfn>

*   <dfn class="calibre18">逗号分隔值 (CSV)</dfn>

*   <dfn class="calibre18">已弃用</dfn>

*   <dfn class="calibre18">目录</dfn>

*   <dfn class="calibre18">可扩展标记语言 (XML)</dfn>

*   <dfn class="calibre18">提取</dfn>

*   <dfn class="calibre18">GeoJSON</dfn>

*   <dfn class="calibre18">JavaScript 对象表示法 (JSON)</dfn>

*   <dfn class="calibre18">无损数据压缩</dfn>

*   <dfn class="calibre18">节点 (XML)</dfn>

*   <dfn class="calibre18">NumPy</dfn>

*   <dfn class="calibre18">NumPy 数组</dfn>

*   <dfn class="calibre18">解析</dfn>

*   <dfn class="calibre18">Pandas</dfn>

*   <dfn class="calibre18">Pandas DataFrame</dfn>

*   <dfn class="calibre18">Pandas Series</dfn>

*   <dfn class="calibre18">美化 JSON (PJSON)</dfn>

*   <dfn class="calibre18">Python 模块索引</dfn>

*   <dfn class="calibre18">Python 包索引 (PyPI)</dfn>

*   <dfn class="calibre18">（NumPy 数组的）秩</dfn>

*   <dfn class="calibre18">根元素 (XML)</dfn>

*   <dfn class="calibre18">电子表格</dfn>

*   <dfn class="calibre18">结构体</dfn>

*   <dfn class="calibre18">结构化数组</dfn>

*   <dfn class="calibre18">标签 (XML)</dfn>

*   <dfn class="calibre18">树结构 (XML)</dfn>

*   <dfn class="calibre18">统一资源定位符 (URL)</dfn>

*   <dfn class="calibre18">zip 文件</dfn>

## 复习题

*   解释 XML 文件的结构以及使用 Python 读取存储在 XML 中的数据所采用的方法。

*   在 Python 中处理 Excel 文件有哪些挑战？

*   描述 JSON 文件的结构，并解释这种结构如何影响 JSON 对象在 Python 中的使用。

*   是什么让 Pandas 在读取和操作数据集方面如此高效？

*   描述 Matplotlib 包的一些功能。

# 第 8 章 将脚本从 Python 2 迁移到 3

## 8.1 简介

本章探讨如何将为 ArcGIS Desktop 10.*x* 开发的脚本迁移到 ArcGIS Pro。迁移需要处理 Python 语言的变化、ArcGIS 软件的变化以及 ArcPy 的特定变化。将详细讨论每种变化，包括促进迁移的策略。

## 8.2 脚本迁移概述

本书的重点是使用 Python 为 ArcGIS Pro 开发脚本和工具。但是，有时你可能需要处理一个较旧的脚本或工具，并将其迁移到 ArcGIS Pro。在某些情况下，较旧的脚本或工具可能无需任何更改即可在 ArcGIS Pro 中完美运行。在其他情况下，你可能会遇到几个错误和其他问题。要有效地将使用 Python 为 ArcGIS Desktop 10.*x* 开发的脚本和工具迁移到 ArcGIS Pro，你必须意识到几个变化。应考虑三种类型的变化。

首先，ArcGIS Desktop 10.*x* 使用 Python 2，而 ArcGIS Pro 使用 Python 3。尽管 Python 2 和 3 之间的大部分 Python 语言保持不变，但两者之间存在几个重要差异。对于 GIS 工作流中使用的典型脚本，这些差异通常仅限于几种类型，本章将对此进行回顾。有几个实用程序可以促进与迁移脚本相关的 Python 元素的工作。

其次，ArcGIS Pro 在几个方面与 ArcGIS Desktop 10.*x* 不同。软件界面的外观和感觉不同，许多典型的工作流也不同。此外，并非 Desktop 10.*x* 中的所有工具都在 ArcGIS Pro 中可用，支持的数据格式也发生了变化。

第三，ArcPy 包也发生了变化。最显著的是，ArcGIS Desktop 10.*x* 中的 `arcpy.mapping` 模块被 `arcpy.mp` 模块取代，但 ArcPy 包还有其他一些更细微的变化。

以下各节将更详细地讨论每种类型的变化。

## 8.3 Python 2 和 3 之间的变化



### Python 版本演进与关键差异

Python 作为一门编程语言，诞生于 1980 年代末期。其第一个版本于 1991 年发布。自那时起，该语言经历了巨大的发展，尽管其结构性变化是渐进式的。Python 的相对稳定性是其优势之一。Python 2 于 2000 年发布，其最后一个更新版本 Python 2.7.18 于 2020 年发布。随着时间的推移，许多功能被添加进来，但众多渐进式变化导致了一些问题，包括不一致性、歧义和错误。Python 3 的创建，部分原因就是为了解决这些问题并“清理”该语言。Python 3 于 2008 年发布，最新版本是 Python 3.12。Python 2 和 3 共存了一段时间，但近年来，偏好已强烈转向 Python 3。共识是任何新项目都应使用 Python 3 创建。

Python 的基本原则之一是<dfn id="PythonAdv-8.xhtml_backward_compatibility" class="calibre18">向后兼容性</dfn>。很少有功能被移除，这是 Python 2 中出现问题的原因之一。向后兼容性通常是一件好事，因为为旧版本（例如 2.5）编写的脚本在运行较新版本的 Python（例如 2.7）时将继续工作。然而，修复 Python 2 中某些问题所必需的变更性质意味着 Python 3 与 Python 2 不兼容。换句话说，并非所有用 Python 2 编写的代码都能在 Python 3 中正确运行，反之亦然。Python 3 本身将是向后兼容的，这意味着，例如，用 Python 3.9 编写的脚本将在较新版本的 Python 3（例如 3.12）中正确运行。尽管如此，Python 3 的某些方面已被移植回 Python 2.6 和 2.7。在<dfn id="PythonAdv-8.xhtml_backporting" class="calibre18">移植</dfn>中，Python 3 中新增或不同的某些功能被添加到这些版本中。此措施不足以确保完全的向后兼容性，但通过仔细规划，可以编写在 Python 2 和 Python 3 中都能正确运行的代码。功能的移植也有助于将脚本从 Python 2 迁移到 Python 3。移植适用于 Python 语言本身，但不适用于其所有包，包括 ArcPy。

Python 2 的维护于 2020 年 1 月 1 日结束。此日期被视为官方生命周期结束或停止支持日期。Python 软件基金会将不再对 Python 2.7 进行任何添加或改进，也不会有 2.8 版本。Python 2.7 将继续存在，代码将继续工作，但不会添加新功能。对于某些应用，Python 2.7 将在未来许多年内仍是使用的版本。然而，更大的 Python 社区，包括地理空间社区，已转向 Python 3。如果你是 Python 新手，你应该专注于学习 Python 3，并且只在需要将脚本从 Python 2 迁移到 3，或某些项目需要同时支持两个版本时才学习 Python 2。也就是说，这两个版本的相似之处远大于不同之处。

本节其余部分将回顾 Python 2 和 3 之间一些最关键的区别，这些区别与为 ArcGIS Pro 编写脚本最为相关。许多其他资源更详细地记录了这些差异，包括官方 Python 文档。例如，在 Python how-tos 下搜索“Porting Python 2 Code to Python 3”：`https://docs.python.org/3/howto/`。

### 打印

Python 2 中的 `print` 语句在 Python 3 中是一个内置函数，如下所示：

Python 2：`print "Hello World"`

Python 3：`print("Hello World")`

尽管变化只是一对括号，但由于打印使用的频率非常高，尤其是在测试脚本时，这一变化意义重大。因为这段代码在脚本中使用如此广泛，大多数 IDE 都有内置检查。例如，在 IDLE 中用 Python 3 运行 Python 2 代码会产生语法错误消息，如图所示。

![IDLE 中的 SyntaxError 弹出窗口：“调用‘print’时缺少括号。你的意思是 print(“Hello World”) 吗？”](img/ch18_fig001.jpg)

`print()` 函数是功能被移植的一个好例子。换句话说，Python 3 代码在 Python 2.7 中运行良好。

### Unicode 字符串和编码

Python 3 中的所有字符串（类型 `str`）都是<dfn id="PythonAdv-8.xhtml_unicode_string" class="calibre18">Unicode 字符串</dfn>，而 Python 2 默认使用 ASCII 字符串，并通过在字符串前添加 *u*（例如 `u"text"`）来使用 Unicode 字符串。Unicode 比 ASCII 更通用。因此，在 Python 3 中，尤其是在处理不同语言的字符集时，字符串类型的混淆更少。

Python 3 默认使用称为 UTF-8 的字符编码系统。为确保你的脚本使用此编码系统，特别是那些也可能在旧版 Python 中使用的脚本，你可以在脚本顶部添加以下行：

```
# coding: utf-8
```

此注释确保 Python 了解脚本的编码系统，无论使用哪个版本运行脚本。你会在从 ArcGIS Pro 的 Python 窗口导出的脚本顶部看到这行代码。

### 整数类型

Python 3 中的所有整数都是长整数，其类型称为 `int`。Python 2 同时使用短整数（类型 `int`）和长整数（类型 `long`）。

### 真除法

Python 2 中的整数除法有些令人困惑。考虑以下示例：

Python 2：`7/2 # returns 3`

整数除法返回一个整数，任何小数部分都被忽略。整数除法也称为<dfn id="PythonAdv-8.xhtml_floor_division" class="calibre18">地板除法</dfn>。要获得小数部分，也称为浮点数或<dfn id="PythonAdv-8.xhtml_true_division" class="calibre18">真除法</dfn>，至少一个输入必须是浮点数。

Python 2：`7/2.0 # returns 3.5`

在 Python 3 中，所有整数除法都返回一个浮点数（类型 `float`），无论操作数或结果是否为整数。

Python 3：`7/2 # returns 3.5`

Python 3：`8/2 # returns 4.0`

在 Python 3 中，可以使用地板除法运算符（`//`）来实现地板除法：

Python 3：`7//2 # returns 3`

### 输入

Python 2 中用于获取用户输入的 `raw_input()` 函数等同于 Python 3 中的 `input()` 函数。

Python 2：`newvar = raw_input()`

Python 3：`newvar = input()`

### 打开文件

Python 2 中的 `file()` 函数在 Python 3 中被 `open()` 函数取代。

Python 2：`myfile = file("newtext.txt")`

Python 3：`myfile = open("newtext")`

`open()` 函数已被移植到 Python 2.7。

### 使用范围

Python 3 中的 `range()` 函数与 Python 2 中的 `xrange()` 函数相同。Python 2 包含 `range()` 和 `xrange()` 函数。Python 3 仅包含 `range()` 函数。Python 2 中的 `range()` 函数返回一个列表，而 Python 3 中的 `range()` 函数返回一个 `range` 对象而不是列表。对于大范围的值，使用 `range` 对象的优势在于并非所有值都同时存储。要将值作为列表获取，你可以在 Python 3 中使用 `list()` 函数。

Python 2：`mylist = range(3) # my list is [0, 1, 2]`

Python 3：`mylist = list(range(3)) # my list is [0, 1, 2]`

### 使用 `next()` 迭代

Python 2 中的 `next()` 方法在 Python 3 中被 `next()` 函数取代。

Python 2：`row = rows.next()`

Python 3：`row = next(rows)`

`next()` 函数返回迭代器中的下一个项目。此变化意义重大，因为迭代在地理处理任务中广泛使用，包括游标对象的使用。

### 使用字典



要遍历字典中的项目，Python 2 同时使用 `iteritems()` 和 `items()` 方法，但前者在 Python 3 中已被移除。

Python 2: `mydictionary.iteritems()`

Python 3: `mydictionary.items()`

类似地，`iterkeys()` 和 `itervalues()` 方法也被移除，Python 3 仅使用 `keys()` 和 `values()` 作为替代。

## 8.4 Python 2to3 程序

Python 2to3 程序极大地简化了脚本的迁移工作。该工具读取 Python 2 代码，并应用一系列<dfn id="PythonAdv-8.xhtml_fixer" class="calibre18">修复器</dfn>将代码转换为 Python 3。2to3 程序作为标准库的一部分安装，可以从命令行运行。例如，考虑以下名为 `myscript.py` 的脚本：

```python
def greet(name):
    print "Hello, {0}!".format(name)
print "What's your name?"
name = raw_input()
greet(name)
```

这段代码是 Python 文档中的标准测试脚本。要将此脚本迁移到 Python 3，请在命令行中运行以下命令：

```
2to3 myscript.py
```

隐含的假设是脚本位于当前目录中。否则，你必须导航到正确的目录或提供完整路径。例如：

```
2to3 C:\Testing\myscript.py
```

结果将打印到屏幕上，如图所示。

![使用 2to3 程序测试脚本结果的 Python 命令提示符。](img/ch18_fig002.jpg)

结果以一系列差异的形式组织，称为<dfn id="PythonAdv-8.xhtml_diff" class="calibre18">差异</dfn>。一个差异包含所有必须删除的行（由减号 `-` 指示）和所有必须添加的行（由加号 `+` 指示）。如结果所示，只有第 1 行（`def greet(name):`）和第 5 行（`greet(name)`）保持不变。必要的更改包括将 `print` 语句更改为 `print()` 函数，以及将 `raw_input` 函数更改为 `input()` 函数。

你也可以通过添加 `-w` 标志将更改直接写入源文件，如下所示：

```
2to3 -w myscript.py
```

新脚本如下：

```python
def greet(name):
    print("Hello, {0}!".format(name))
print("What's your name?")
name = input()
greet(name)
```

Python 2to3 程序也用于 Analyze Tools for Pro 地理处理工具，该工具将在第 8.7 节讨论。

还有许多其他资源可以帮助学习 Python 3 和迁移你的代码。这些资源包括几本在线书籍和教程，其中包括备受推崇的在线书籍《Supporting Python 3: An In-depth Guide》，作者是 Lennart Regebro（[`python3porting.com`](http://python3porting.com)）。

## 8.5 ArcGIS Pro 中的更改

ArcGIS Pro 经过完全重新设计，以实现桌面 GIS 的现代化。用户界面和典型工作流程与 ArcGIS Desktop 10.*x* 不同。然而，与编写 Python 脚本最相关的一些更改与用户界面无关。ArcPy 功能的具体更改将在本章后面的部分讨论，而本节重点介绍另外两个重要更改：支持的数据格式和地理处理工具的可用性。

ArcGIS Pro 支持多种空间和非空间数据格式。这些格式包括本地数据集以及 Web 服务。其中一些格式是 Esri 原生的（例如，shapefile 和文件地理数据库），而其他格式则由不同的公司开发（例如，Microsoft Excel）或是开源工作（例如，由开放地理空间联盟开发的 GeoPackages）。

然而，一些数据格式不再受支持。最相关的是个人地理数据库（`.mdb` 文件）。这种格式在 ArcGIS Desktop 10.*x* 中被广泛使用，但近年来其使用已不被鼓励，并且你无法在 ArcGIS Pro 中读取此格式的数据。类似地，ArcGIS Pro 不再支持覆盖。这种格式可以追溯到更早版本的 Esri 软件（即 ArcInfo），其使用一直在稳步下降。如果你的一些数据仍然是这些格式，或者你在从其他来源定位数据时遇到这些格式，你将需要使用 ArcGIS Desktop 10.*x* 软件来处理它。

在 ArcGIS Pro 中，其他几种类型的数据集是只读的。这些数据集包括几何网络，它们被公用设施网络取代。栅格目录也是只读的，并被栅格镶嵌取代。你仍然可以读取这些类型的数据集，这允许你在 ArcGIS Pro 中将其复制或转换为更新的等效格式。

ArcGIS Desktop 10.*x* 中的几个地理处理工具在 ArcGIS Pro 中不再可用。这些工具包括所有专门为 ArcGIS Pro 中不再支持的数据格式（包括个人地理数据库和覆盖）设计的工具。例如，整个覆盖工具箱因此被移除。

此外，一些工具被具有类似功能的其他工具取代。例如，几何网络在 ArcGIS Pro 中是只读数据集，因为此功能被公用设施网络取代。此更改包括一组新工具。举一个例子，ArcGIS Desktop 10.*x* 中 `Create Geometric Network` 工具的近似等效工具是 ArcGIS Pro 中的 `Create Utility Network` 工具。

## 8.6 ArcPy 的更改

在 ArcGIS Desktop 10.*x* 和 ArcGIS Pro 之间，ArcPy 的大部分内容保持不变。大多数模块、类和函数没有改变。然而，ArcPy 有几个重要的更改。以下是对最重要更改的详细探讨。

最明显且可能是最重要的更改是 `arcpy.mapping` 模块被 `arcpy.mp` 模块取代。因此，任何对 `arcpy.mapping` 的引用都会产生错误。考虑以下示例脚本：

```python
import arcpy
mxd = "C:/Project/Demo.mxd"
mapdoc = arcpy.mapping.MapDocument(mxd)
```

此脚本基于现有的 `.mxd` 文件创建一个 `MapDocument` 对象。使用 ArcGIS Pro 的 Python 环境运行该脚本会产生以下错误：

```
AttributeError: module 'arcpy' has no attribute 'mapping'
```

重要的是要认识到，要使用的 ArcPy 版本不能在脚本中设置，因为它由环境控制。ArcGIS Pro 中的默认环境是 `arcgispro-py3`，其中包含适用于 ArcGIS Pro 的当前版本的 ArcPy。示例脚本可能在使用 ArcGIS Desktop 10.*x* 的 Python 环境的 IDLE 或 PyCharm 中运行良好，但在使用 ArcGIS Pro 环境的相同编辑器中会产生错误。

`arcpy.mapping` 和 `arcpy.mp` 之间的差异很大，仅仅对模块名称进行搜索和替换是不够的。首先是术语的更改。例如，ArcGIS Pro 中的项目和地图在 ArcGIS Desktop 10.*x* 中分别称为地图文档和数据框。然而，许多其他元素在术语上是相同的，或者至少非常相似。例如，图层仍然是图层。其次是通用功能的更改，例如 ArcGIS Pro 支持多个布局的能力，而 ArcGIS Desktop 10.*x* 仅支持单个布局。

综合来看，这些差异使得更新使用 `arcpy.mapping` 模块的旧脚本变得繁琐。没有工具可以促进映射脚本的自动迁移。迁移脚本需要很好地理解 `arcpy.mp` 模块，然后根据脚本的要求，有选择地识别 `arcpy.mapping` 模块中的（近似）等效项。




尽管存在许多差异，但大多数脚本执行与地图相关任务的通用逻辑保持不变。考虑以下使用`arcpy.mapping`模块的脚本示例。该脚本指向一个地图文档，并列出名为 City 的数据框中的所有图层。如果图层名称为 Parks，则将可见性属性设置为`True`，并将透明度设置为 50%。脚本如下：

```
import arcpy
mxd = "C:/Project/Demo.mxd"
mapdoc = arcpy.mapping.MapDocument(mxd)
df = arcpy.mapping.ListDataFrames(mapdoc, "City")[0]
lyrlist = arcpy.mapping.ListLayers(mapdoc, "", df):
for lyr in lyrlist:
    if lyr.name = "Parks":
        lyr.visible = True
        lyr.transparency = 50
mapdoc.save()
del mxd
```

现在考虑使用`arcpy.mp`模块的相同脚本：

```
import arcpy
aprx = "C:/Project/NewDemo.aprx"
project = arcpy.mp.ArcGISProject(aprx)
maps = project.listMaps("City")[0]
lyrlist = maps.listLayers()
for lyr in lyrlist:
    if lyr.name = "Parks":
        lyr.visible = True
        lyr.transparency = 50
aprx.save()
del aprx
```

一些最明显的差异是 ArcGIS Pro 使用项目和地图，而不是地图文档和数据框。一个更微妙但重要的区别是，列表函数被相应对象上的方法所取代。然而，脚本的基本结构和逻辑保持不变。该逻辑包括：指向一个项目（地图文档），通过其名称识别单个地图（数据框），列出感兴趣地图（数据框）中的所有图层，遍历图层列表，并根据图层名称更新其属性。因此，迁移脚本需要进行许多小的更改，但脚本的基本结构大部分保持不变。

除了`arcpy.mp`模块外，ArcPy 还有其他一些更改。ArcGIS Pro 引入了六个新模块：`arcpy.charts`、`arcpy.geocoding`、`arcpy.ia`、`arcpy.metadata`、`arcpy.sharing`和`arcpy.wmx`。新的图表模块`arcpy.charts`使得在项目中创建图表成为可能。它包含了 ArcGIS Pro 中所有可用图表的类。新的地理编码模块`arcpy.gecoding`旨在与定位器属性配合使用，以支持自动化地理编码。新的图像分析模块`arcpy.ia`提供了对 ArcGIS Image Analyst 扩展功能的访问，用于栅格数据的管理和分析。其中一些工具与 Spatial Analyst 扩展中的工具重复，但有些是独特的图像工具，例如用于特征检测的深度学习工具和用于运动图像分析的工具。新的元数据模块`arcpy.metadata`访问项目的元数据并将其导出为标准元数据格式。新的共享模块`arcpy.sharing`使得从 ArcGIS Pro 中的地图创建共享草稿作为 Web 图层成为可能。此共享草稿可以转换为服务定义文件。该模块有助于基于在 ArcGIS Pro 中创建的地图配置 Web 图层。工作流管理器模块`arcpy.wmx`包含工作流管理器工具箱的地理处理工具。这些工具为多用户地理数据库环境提供了集成框架。它们有助于简化和标准化大型组织中的业务流程。所有这些模块都提供了典型用户可能不需要的专门功能。

更一般地说，一些 ArcPy 函数被移除，同时添加了新的函数。表 8.1 列出了所有通用 ArcPy 函数的更改，但不包括 ArcPy 模块的函数。

表 8.1 ArcPy 函数的更改

| ArcGIS Pro 中不再可用的 ArcPy 函数 | ArcGIS Pro 中的新 ArcPy 函数 |
| --- | --- |
| GetPackageInfo | AIOFileOpen |
| GetUTMFromLocation | ArealUnitConversionFactor |
| LoadSettings | ClearCredentials |
| RefreshActiveView | FromCoordString |
| RefreshCatalog | FromGeohash |
| RefreshTOC | GenerateOptimalCoordinateSystem |
| SaveSettings | GetAllMessages |
|  | SetProduct |
|  | GetLogMetadata |
|  | GetPortalDescription |
|  | GetPortalInfo |
|  | ImportCredentials |
|  | IsBeingEdited |
|  | LinearUnitConversionFactor |
|  | Render |
|  | SetLogMetadata |
|  | SetMessageLevels |
|  | SetParameterSymbology |
|  | SignInToPortal |

考虑到 ArcPy 有超过 100 个函数，这些更改是适度的，并且主要涉及专门任务。在 ArcGIS Desktop 10.*x*中可用的八个 ArcPy 函数在 ArcGIS Pro 中不再可用。其中三个函数与刷新在 ArcMap 中打开的地图文档中的视图显示有关，这在 ArcGIS Pro 中不再适用。添加了几个新函数，其中一些与 ArcGIS Online 相关，反映了 Web 服务在 ArcGIS Pro 中日益增长的重要性。

ArcPy 中的类也发生了变化。表 8.2 列出了所有通用 ArcPy 类的更改，但不包括 ArcPy 模块的类。

表 8.2 ArcPy 类的更改

| ArcGIS Pro 中不再可用的 ArcPy 类 | ArcGIS Pro 中的新 ArcPy 类 |
| --- | --- |
| Graph | AIO |
| GraphTemplate | AIODirEntry |
|  | AIOFile |
|  | Chart |
|  | CloudDirEntryOp |
|  | CloudFileOp |
|  | CloudOp |
|  | CloudPathType |
|  | RasterInfo |
|  | SeachNeighborhoodStandard3D |

有两个类不再可用：`Graph`和`GraphTemplate`。它们已被`Chart`类取代。虽然概念上相似，但 ArcGIS Pro 的图表功能与 ArcGIS Desktop 10.x 中的图表不同。此更改需要一个新的类来支持 ArcGIS Pro 中引入的不同类型的图表。还添加了其他几个新类，包括一个`AIO`类和相关类，以提供一种统一的方式来管理本地和云文件。

最后，如上一节所述，一些地理处理工具在 ArcGIS Pro 中不再可用。以下工具箱及其所有工具在 ArcGIS Pro 中不可用：Coverage (`arcpy.arc`)、Schematics (`arcpy.schematics`)和 Tracking Analyst (`arcpy.ta`)。此外，Parcel Fabric 工具箱 (`arcpy.fabric`) 被 Parcel 工具箱 (`arcpy.parcel`) 取代。完整列表可在 ArcGIS Pro 帮助主题“ArcGIS Pro 中不可用的工具”（位于工具参考 > 附录下）中找到。

由于这些更改，ArcPy 在 ArcGIS Pro 和 Desktop 10.*x*之间不向后兼容。为 ArcGIS Desktop 10.*x*编写的脚本可能无法在 ArcGIS Pro 中正确运行，反之亦然。可以编写通用的 Python 代码，使其在 Python 2 和 3 中都能正确运行。但是，如果您的代码涉及本节讨论的任何 ArcPy 更改，那么为一个应用程序编写的脚本将无法在另一个应用程序中正确运行。另一方面，如果您的脚本不使用映射模块，也不使用本节列出的少数 ArcPy 函数和类中的任何一个，那么通过仔细注意细节，可以编写一个在两个 Python 版本中都能正确工作的单一脚本或工具。某些项目可能需要同时支持 ArcGIS Desktop 10.*x*和 ArcGIS Pro。根据脚本或工具的具体要求，一个项目可能需要两个版本，并对代码进行轻微修改。

## 8.7 分析 Pro 的工具




### 适用于 Pro 的分析工具

ArcGIS Pro 包含一个实用的地理处理工具，用于协助迁移脚本和工具，即 `Analyze Tools for Pro`。此工具使用 Python `2to3` 实用程序来报告将脚本或工具从 Python 2 迁移到 3 时可能出现的问题，并评估代码在 ArcGIS Desktop 10.*x* 和 ArcGIS Pro 之间使用 `ArcPy` 的任何差异。实际上，它为 `2to3` 实用程序提供了一个图形用户界面（或“包装器”），该界面被方便地设计为一个地理处理工具，同时还检查 `ArcPy` 的使用情况。你也可以在命令提示符中使用 `2to3` 实用程序，它提供了 `Analyze Tools for Pro` 工具所不具备的功能。使用命令提示符包括能够自动将一组预定义的修复应用到代码中。相比之下，`Analyze Tools for Pro` 工具不会更改任何代码，而是生成一份包含建议更改的报告以供审查。

除了使用 Python `2to3` 实用程序外，`Analyze Tools for Pro` 工具还会查找其他一些更改，包括 ArcGIS Pro 中不再支持的地理处理工具和数据格式。`Analyze Tools for Pro` 工具也可作为 ArcGIS Desktop 10.*x* 中的地理处理工具使用。

由于 `Analyze Tools for Pro` 是一个常规的地理处理工具，因此可以从 Python 运行它。该工具的一般语法为

```
AnalyzeToolsForPro_management(input, {report})
```

作为对比，`Analyze Tools for Pro` 工具对话框如图所示。

![适用于 Pro 的分析工具对话框。](img/ch18_fig003.jpg)

唯一的必需参数是 `input`，它可以由一个 Python 文件（`.py`）、一个 Python 工具箱（`.pyt`）、一个地理处理工具箱（`.atbx` 或 `.tbx`）或一个工具名称组成。由于工具名称不是实际文件，因此必须首先使用 `arcpy.ImportToolbox` 加载该工具所属的工具箱。你只能在从 Python 调用工具时导入工具箱，而不能在使用工具对话框时导入。使用 `Analyze Tools for Pro` 工具最常见的方式是测试现有的 `.py`、`.pyt`、`.tbx` 或 `.atbx` 文件。当使用工具箱作为输入时，分析的不是工具对话框，而是底层的 Python 脚本。当使用 Python 工具箱或常规工具箱时，所有工具和脚本将同时被分析。

第二个参数是一个可选的输出文本文件，用于记录识别出的问题。当使用工具对话框运行该工具时，问题也会作为运行工具产生的消息的一部分被打印出来。

考虑一个来自《Python Scripting for ArcGIS》（Esri Press, 2013）一书的示例工具，该工具是为 ArcGIS Desktop 10.*x* 编写的。此工具为在 ArcGIS Pro 中使用而更新的版本在第 3 章中进行了说明。工具箱被指定为输入，输出留空，如图所示。

![适用于 Pro 的分析工具对话框，输入设置为 C:\Testing\Random Tools.tbx，输出留空。](img/ch18_fig004.jpg)

当工具运行时，结果是一个警告，如图所示。

![警告消息：适用于 Pro 的分析工具已完成，但有警告。](img/ch18_fig005.jpg)

`View Details` 链接会显示作为消息一部分识别出的脚本中的具体问题。请注意，消息引用的是 Python 文件（即 `random_percent.py`），而不是工具箱文件。问题仅针对脚本识别，而不是针对工具对话框的设计或其验证。

![工具消息，警告指向 random_percent.py 脚本第 15 行和第 19 行的错误。](img/ch18_fig006.jpg)

消息的格式可能使其读起来有些繁琐，但具体问题及其行号已列出，如下所示：

```
Line 15: row = rows.next() -> row = next(rows)
Line 19: row = rows.next() -> row = next(rows)
```

如第 8.3 节所述，Python 的 `next()` 方法被 `next()` 函数取代。这个修复相对容易。

你可以直接从消息中复制文本。或者，你可以指定一个输出文本文件来获取相同的信息，这样更便于编辑。对于同一个工具箱，原始文本文件如图所示。

![记事本中的文本文件，显示了 Random Tools 工具箱中工具所使用的 random_percent.py 脚本的错误。](img/ch18_fig007.jpg)

关于运行 `Analyze Tools for Pro` 工具，有几个要点：

*   当使用工具对话框运行该工具时，输出文件是可选的，因为结果也会作为工具消息的一部分打印到地理处理历史记录中以供查看。但是，当从 Python 运行该工具时，你必须指定一个输出文本文件来查看结果，或者在工具执行后使用 `print(arcpy.GetMessages())` 打印消息。

*   虽然可以使用工具箱文件作为输入，但该工具仅检查关联的脚本文件。换句话说，工具对话框可能包含错误（例如，根本没有参数），但这些问题不会被识别出来。如果找不到脚本，该工具会产生一个 `Failed to execute` 错误。因此，请使用该工具来测试你的代码，而不是测试你的工具对话框设计的健壮性。

*   该工具不会对底层脚本文件进行任何更改，仅报告问题以供审查。

接下来是一些典型的、存在问题的代码行，以及 `Analyze Tools for Pro` 工具如何处理它们。

考虑以下使用 `mapping` 模块的脚本：

```
import arcpy
mxd = "C:/Project/Demo.mxd"
mapdoc = arcpy.mapping.MapDocument(mxd)
```

此脚本产生以下错误：

```
Found REMOVED Python method mapping.MapDocument
```

该工具正确识别了 `mapping` 模块的问题，因为它不再存在（尽管 `MapDocument` 是 `mapping` 模块的一个类，而不是方法）。

考虑以下列出并打印工作空间中要素类的脚本：

```
import arcpy
arcpy.env.workspace = "C:/Project"
fcs = arcpy.ListFeatureClasses()
for fc in fcs:
    print fc
```

此脚本产生以下错误：

```
Line 5: print fc -> print(fc)
```

这个错误很容易解决，因为 `print` 语句被 `print()` 函数取代。

考虑以下使用个人地理数据库的脚本，该格式在 ArcGIS Pro 中不再受支持：

```
import arcpy
arcpy.env.workspace = "C:/Testing/Study.mdb"
fcs = arcpy.ListFeatureClasses()
```

`Analyze Tools for Pro` 工具识别出此脚本的问题，并产生以下警告：

```
WARNING 001682: Found NOTYETIMPLEMENTED Personal GeoDatabase C:/Testing/Study.mdb within script C:\Scripts\test.py@2
```

如果你运行该脚本，它不会产生任何错误，但列表将为空，因为个人地理数据库作为一种格式不再受支持，因此它不是一个有效的工作空间。此错误不会阻止脚本运行，但结果并非预期。

最后，考虑一个包含 ArcGIS Pro 中不再存在的工具的脚本：

```
import arcpy
arcpy.env.workspace = "C:/Project"
infc = "streets"
outfc = "centerlines"
width = 50
arcpy.CollapseDualLinesToCenterline_arc(infc, outfc, width)
```

此脚本产生以下错误：

```
Found REMOVED tool CollapseDualLinesToCenterline_arc
```

`Collapse Dual Lines to Centerline` 工具旨在与覆盖范围一起使用，而此格式不再受支持。因此，所有与覆盖范围一起使用的工具都被移除，`Analyze Tools for Pro` 工具正确地报告了缺失的工具。

这些示例说明了 `Analyze Tools for Pro` 工具可以识别与迁移脚本相关的许多问题。它为迁移脚本提供了一个良好的起点，但它可能无法正确识别所有问题。重要的是，它不会识别你的脚本或工具对话框设计中的任何逻辑问题。

在运行脚本和模型时，一个内置选项会检查与 ArcGIS Pro 的兼容性。它位于 `Project > Options > Geoprocessing` 下。



![用于内置选项的复选框：分析脚本和模型工具以检查与 ArcGIS Pro 的兼容性。](img/ch18_fig008.jpg)

默认情况下，此选项未被勾选。勾选后，任何运行的地理处理工具或模型都会被检查是否存在兼容性问题。任何问题都会作为错误在工具消息中报告。

## 需要记住的要点

*   为 ArcGIS Desktop 10.*x* 开发的 Python 脚本、脚本工具和 Python 工具箱可能无法在 ArcGIS Pro 中正常工作。迁移脚本需要解决 Python 语言的变化、ArcGIS 软件的变化以及 ArcPy 的特定变化。

*   ArcGIS Desktop 10.*x* 使用 Python 2，而 ArcGIS Pro 使用 Python 3。尽管 Python 2 和 Python 3 之间大部分 Python 语言保持不变，但你应该意识到几个重要的差异。一些最相关的差异包括：(1) Python 2 中的 `print` 语句在 Python 3 中被 `print()` 函数取代；(2) Python 3 中的所有字符串都是 unicode 字符串；(3) Python 3 中的所有整数都是长整数，整数除法返回浮点数；(4) `file()` 函数被 `open()` 函数取代；(5) `next()` 方法被 `next()` 函数取代。

*   Python 2to3 程序通过读取 Python 2 代码并应用一系列修复器将代码转换为 Python 3，从而简化脚本迁移过程。ArcGIS Pro 中的“分析 Pro 工具”地理处理工具为此实用程序提供了图形用户界面。

*   ArcGIS Pro 与 ArcGIS Desktop 10.*x* 在软件界面的外观和感觉上有所不同，这反过来又影响了 ArcPy 中某些元素的引用方式。此外，并非 Desktop 10.*x* 中的所有工具都在 ArcGIS Pro 中可用，支持的数据格式也发生了变化。其中最相关的不再支持的格式是个人地理数据库（.mdb 文件）。

*   ArcPy 包已经进行了许多具体更改。最值得注意的是，ArcGIS Desktop 10.*x* 中的 `arcpy.mapping` 模块被 `arcpy.mp` 模块取代，但 ArcPy 还包括其他一些更细微的变化。ArcGIS Pro 引入了六个新模块：`arcpy.chart`（用于创建图表）、`arcpy.geocoding`（用于处理定位器属性）、`arcpy.ia`（用于影像处理和分析）、`arcpy.metadata`（用于管理元数据内容）、`arcpy.sharing`（用于从 ArcGIS Pro 中的地图创建共享草稿作为 Web 图层）和 `arcpy.wmx`（用于工作流管理）。ArcGIS Pro 还引入了几个与 ArcGIS Online 相关的新函数。在类方面，`Chart` 类取代了 `Graph` 和 `Graph Template` 类，反映了 ArcGIS Pro 中图表功能的增强。

*   Python 3 代码与 Python 2 不向后兼容，但通过仔细规划，可以编写在 Python 2 和 Python 3 中都能正确运行的代码。然而，ArcPy 在 ArcGIS Pro 和 Desktop 10.*x* 之间不向后兼容。你为 ArcGIS Pro 编写的一些脚本可能在 Desktop 10.*x* 中正常工作，但由于 ArcPy 的变化，这种兼容性可能具有挑战性，甚至不可能实现。根据工作流的性质以及使用的数据格式和工具，一些脚本可能需要为每个应用程序使用不同的版本。

*   ArcGIS Desktop 10.*x* 和 ArcGIS Pro 中的“分析 Pro 工具”地理处理工具可以识别与迁移脚本相关的许多问题。重要的是，它不会识别你的脚本或工具对话框设计中的任何逻辑问题。

## 关键术语

*   <dfn class="calibre18">回移植</dfn>

*   <dfn class="calibre18">向后兼容性</dfn>

*   <dfn class="calibre18">差异</dfn>

*   <dfn class="calibre18">修复器</dfn>

*   <dfn class="calibre18">地板除法</dfn>

*   <dfn class="calibre18">真除法</dfn>

*   <dfn class="calibre18">Unicode 字符串</dfn>

## 复习题

*   为什么并非所有用 Python 3 编写的代码都与版本 2 兼容？请列举一些具体原因。

*   什么是回移植？它如何影响为 Python 2 和 3 编写脚本？

*   Python 2 和 3 之间哪些关键差异影响了为 ArcGIS Pro 迁移地理处理脚本？

*   ArcGIS Desktop 10.*x* 和 ArcGIS Pro 之间 ArcPy 的一些最相关的变化是什么？

*   “分析 Pro 工具”工具通常能识别脚本中的哪些问题？

# 第 9 章 ArcGIS API for Python

## 9.1 简介

Python 和 ArcPy 使得扩展 ArcGIS Pro 的功能成为可能。ArcGIS Pro 是一个运行在台式计算机上的软件应用程序，主要设计用于处理本地数据集。然而，越来越多的地理空间数据及其应用存在于网络上，被称为 <dfn id="PythonAdv-9.xhtml_Web_GIS" class="calibre18">Web GIS</dfn>。Web GIS 是一种分布式信息系统，允许你存储、管理、可视化和分析地理数据。采用 Esri 技术的 Web GIS 示例包括 ArcGIS Online 和 ArcGIS Enterprise。

通常，Web GIS 包括托管在 ArcGIS Online 或 ArcGIS Enterprise 中的数据集，以及其他在线资源。你可以通过将托管的数据集引入地图，然后叠加本地数据集，在 ArcGIS Pro 中处理这些数据集。然而，ArcPy 在直接处理此类 Web 图层方面的功能有限。这就是 ArcGIS API for Python 的用武之地。

ArcGIS API for Python 是一个 Python 包，用于独立于 ArcGIS Pro 直接处理 Web GIS。它提供了用于执行任务的工具，例如创建地图、地理编码、矢量和栅格分析以及管理数据。这些任务与 ArcPy 中的功能相当，但专为 Web GIS 设计。此外，ArcGIS API for Python 提供了管理 Web GIS 组织的工具，例如管理用户、组和项目。这些任务在 ArcPy 中没有等效功能。

在使用 ArcPy 编写脚本和创建工具时，你会使用 Python 编辑器，如 IDLE 或 PyCharm。例如，你在 Python 编辑器中编写脚本，并将其作为独立脚本或 ArcGIS Pro 中的脚本工具运行。即使你运行的是 Python，ArcGIS Pro 也提供了运行脚本工具和检查结果的用户界面。ArcGIS API for Python 设计为独立于 ArcGIS Pro 与 Web GIS 配合工作。虽然像 PyCharm 这样更传统的 Python 编辑器可能足以完成某些任务，但它无法提供像 ArcGIS Pro 这样的桌面软件级别的数据可视化。要有效地处理 Web GIS，你需要一个内置可视化工具的 IDE。这就是笔记本的用武之地。笔记本源于 <dfn id="PythonAdv-9.xhtml_IPython" class="calibre18">IPython</dfn>，它代表“交互式 Python”，并提供了比默认 Python 解释器更有用的功能。包括 PyCharm 在内的几个 IDE 都采用 IPython 作为其解释器。此外，笔记本具有可视化工具和其他交互式组件，使其成为一个交互式编码环境。

本章描述了 ArcGIS API for Python 的功能以及如何开始使用笔记本编写代码。

## 9.2 什么是 ArcGIS API for Python？

ArcGIS API for Python 是一个 Python 包，用于执行 Web GIS 的可视化、空间数据管理、空间分析和系统管理。它在设计和数据结构使用方面采用了 Python 的最佳实践。这个包使得 Python 程序员更容易开始使用 ArcGIS，而不必精通 ArcGIS Pro 等桌面应用程序。



ArcGIS API for Python 是基于 ArcGIS Online 和 ArcGIS Enterprise 提供的 ArcGIS REST API 实现的。这意味着你通常处理的是托管在你的组织中或公开可用的数据集。你还可以使用 ArcGIS API for Python 添加新内容，并且可以将本地和在线数据集结合用于可视化或分析。

与任何典型的 Python 包一样，ArcGIS API for Python 由模块、类和函数组成。这些功能的总体组织方式与 ArcPy 有些类似，但具体的模块、类和函数名称不同，执行任务的方式也略有差异。本章稍后通过一些示例，这种组织结构将变得更容易理解。

顾名思义，ArcGIS API for Python 不仅是一个 Python 包，还是一个应用程序编程接口（API）。API 是一组工具的集合，允许两个应用程序相互交互。API 的另一个现实世界示例是 ArcGIS REST API，它包含允许应用程序向 ArcGIS Online 或 ArcGIS Enterprise 发出请求的工具。表述性状态转移（REST）是一种以允许用户读取 URL 的方式组织站点的风格。ArcGIS 使用 REST 架构风格创建站点，其导航方式类似于你浏览计算机文件夹的方式。ArcGIS API for Python 与 ArcGIS REST API 进行交互。ArcGIS API for Python 可以被视为 ArcGIS REST API 的 Pythonic 封装，这两个 API 共同作为 Python 代码和 Web GIS 门户之间的接口。ArcGIS API for Python 将 ArcGIS REST API URL 的构建封装在 Pythonic 函数中，因此你无需手动构建 URL 并向服务器进行身份验证，而是可以调用预构建的函数来执行这些任务。

总之，ArcGIS API for Python 既是一个 API，也是一个 Python 包。它包含使 Python 脚本能够使用 ArcGIS REST API 的工具，而 ArcGIS REST API 又会向 ArcGIS Online 或 ArcGIS Enterprise 服务发出请求。

## 9.3 ArcGIS API for Python 的安装

ArcGIS API for Python 以名为 `arcgis` 的 Python 包形式分发。`arcgis` 包作为 ArcGIS Pro 默认环境 `arcgispro-py3` 的一部分安装，这使得开始使用该 API 变得容易。

你可以通过包管理器确认已安装的 `arcgis` 包版本。

![显示已安装 arcgis 包版本的 Python 包管理器。](img/ch19_fig000.jpg)

随 ArcGIS Pro 3.2 安装的 `arcgis` 包版本是 2.2.0，但此版本可能会频繁更新。

重要的是要认识到，你不需要使用 ArcGIS Pro 应用程序来使用 ArcGIS API for Python，但可以通过 ArcGIS Pro 完成安装。你可以在与 ArcGIS Pro 使用的环境不同的独立 conda 环境中安装 ArcGIS API for Python。

该 API 不是开源的，但它是一个免费的库，你可以将其安装在计算机上，无论是否安装了 ArcGIS Pro。该 API 是平台无关的，这意味着你可以将其安装在 Windows、Linux 或 macOS 操作系统上。然而，为了充分利用该 API，拥有 Esri 用户凭据是有益的。没有这些凭据，你的使用将仅限于公共数据源。

### 在没有 ArcGIS Pro 的计算机上安装

在某些情况下，你可能希望在未安装 ArcGIS Pro 的计算机上安装 ArcGIS API for Python。这包括任何运行 Linux 或 macOS 的计算机，这些系统不受 ArcGIS Pro 支持。使用 ArcGIS API for Python 2.2.0 需要 Python 3.9、3.10 或 3.11。随着 API 版本的变化，这些要求可能会随时间而改变。在未安装 ArcGIS Pro 的计算机上工作时，建议使用 Anaconda 发行版。此发行版包含 conda 作为包管理器，但你也可以使用 PIP 或 Pipenv。

使用 conda 时，可以通过在 Python 命令提示符中输入以下 conda 命令来安装 ArcGIS API for Python：

```
conda install -c esri arcgis
```

这将确认将安装 `arcgis` 包，并会提示你输入 `y`（是）以继续。请注意，`-c` 标志代表 `--channel`。通道是 conda 查找包的位置。此标志确保要安装的包从正确的来源获取。Esri 在 Anaconda Cloud 上维护自己的通道，以将其公共包与更广泛的用户社区共享。要使用 PIP 安装 API，请输入以下命令：

```
pip install arcgis
```

最后，你可以使用 Pipenv 安装 API。Pipenv 用于安装包和管理环境，类似于 conda。它结合了 PIP（用于安装包）和 virtualenv（用于管理环境）的功能。要使用 Pipenv 安装 API，请输入以下命令：

```
pipenv install arcgis
```

经验丰富的 Python 开发人员可以使用这三个选项中的任何一个在未安装 ArcGIS Pro 的计算机上安装 ArcGIS API for Python，但鼓励那些在环境管理和包安装方面经验较少的人使用 Anaconda 发行版的 Python 和 conda 作为包管理器。

在未安装 ArcGIS Pro 的计算机上安装和运行 ArcGIS API for Python 时，有几个重要注意事项：

*   强烈建议使用 Anaconda 发行版的 Python，因为它包含许多有用的包以及 conda 等实用程序。Anaconda 发行版不包含 `arcgis` 包。尽管 ArcGIS API for Python 是免费的，但它不是开源的。因此，你必须始终将安装 `arcgis` 包作为单独的步骤。Anaconda 发行版适用于 Windows、macOS 和 Linux。

*   推荐的包管理器是 conda，它是 Anaconda 发行版的一部分。但是，如果没有 ArcGIS Pro，你无法通过专门为 ArcGIS Pro 开发的 GUI 使用 conda。相反，你必须通过命令提示符使用 conda，或者使用 Anaconda 内置的称为 Navigator 的界面。不建议混合使用 conda 和 PIP/Pipenv。如果你使用 Anaconda 发行版，conda 是你的最佳选择。如果你使用的是其他发行版，你可以使用 PIP 或 Pipenv 代替。

*   Anaconda 发行版附带了几个已安装的 IDE，因此无需大量额外配置即可相对容易地开始编写代码。PyCharm 适用于 Windows、macOS 和 Linux，但需要一些额外配置才能使用正确的环境。

最后，`arcgis` 包的典型安装包括所有依赖项。这些在 ArcGIS API for Python 的系统要求中有详细记录，包括 Pandas、NumPy、Matplotlib、Jupyter Notebook 和 PyShp 等包。如果当前环境尚未包含这些包，它们将在安装 `arcgis` 包时自动安装。如果当前环境中可用 ArcPy，则可用于某些任务；如果 ArcPy 不可用，则将使用 PyShp 包代替。可以添加标志 `--no-deps` 来安装不带依赖项的 API，如下所示：

```
conda install -c esri arcgis --no-deps
```

然后可以手动添加任何任务的依赖项。请查阅 ArcGIS API for Python 的文档以确定哪些依赖项适用于 API 的某个功能。

## 9.4 Jupyter Notebook 基础



在更详细地介绍 ArcGIS API for Python 并查看代码示例之前，你需要一个编写代码的地方。你可以在任何常规的 Python IDE 中使用 ArcGIS API for Python，包括 IDLE 或 PyCharm。然而，由于大多数 IDE 没有强大的内置可视化功能，使用具有此功能的专用 IDE 是有意义的。是时候介绍 Jupyter Notebook 了，它是与 ArcGIS API for Python 配合使用的最简单的 IDE。

`Jupyter Notebook` 是一个开源的 Web 应用程序，用于创建包含代码、文本、图像和其他元素的文档。它是一个 Web 应用程序这一事实意味着你在 Web 浏览器（如 Chrome 或 Firefox）中创建文档。你的 Web 浏览器实际上就是你的 IDE，但你是在一个笔记本中编写代码，而不是在常规的 HTML 页面中。

Jupyter Notebook 支持多种编程语言。最重要的是 Python、R、Julia 和 Scala。如果你好奇的话，Jupyter 这个名字来源于这三种语言的首字母：Ju(lia) + Pyt(hon) + (e)R = Jupyter。尽管支持多种语言，但 Jupyter Notebook 的运行需要 Python。一个 `notebook` 以扩展名为 `.ipynb` 的文件形式存储。这个扩展名反映了 Jupyter Notebook 起源于 IPython 这一事实。`.ipynb` 格式是一种基于 JSON（JavaScript 对象表示法）的开源格式。单个笔记本文档包含用户创建的所有代码、文本、图像、外部链接和其他元素。笔记本的这一特性使得分享你的工作相对容易，因为你只需要将你的 `.ipynb` 文件发送给某人即可。

关于使用笔记本的更多细节将在你了解如何创建笔记本之后介绍。

## 9.5 创建和打开笔记本

由于 Jupyter Notebook 是推荐的用于 ArcGIS API for Python 的 IDE，因此它作为 ArcGIS Pro 的 `arcgispro-py3` 默认环境的一部分安装。在包管理器中，你可以查看与经典 Jupyter Notebook 和下一代界面 JupyterLab 相关的几个包。

你可以通过多种方式使用笔记本：(1) 在 ArcGIS Pro 应用程序中打开笔记本；(2) 在独立的 Jupyter Notebook 或 JupyterLab 中打开笔记本；或 (3) 打开由 ArcGIS Enterprise 托管的笔记本，称为 ArcGIS Notebooks。本节描述前两种方法，而第 9.15 节将解释 ArcGIS Notebooks。

最简单和最方便的方法是直接在 ArcGIS Pro 中打开笔记本。你可以在 ArcGIS Pro 应用程序内直接创建、编辑和运行笔记本。

你可以使用 ArcGIS Pro 中的目录窗格创建一个新的空笔记本。右键单击要创建新笔记本的文件夹，然后单击“笔记本”。

![目录窗格中的弹出窗口，显示创建笔记本的选项。](img/ch09_fig001.jpg)

输入笔记本文件的名称并按 Enter。文件夹中将创建一个扩展名为 `.ipynb` 的新文件。此格式被 ArcGIS Pro 识别，因此你会在目录窗格的文件夹中看到一个新条目。

![目录窗格中名为 Notebook_demo.ipynb 的新条目。](img/ch19_fig002.jpg)

你也可以通过“插入”选项卡单击“新建笔记本”来创建笔记本。这允许你将笔记本文件保存到你选择的文件夹，并且新笔记本将添加到目录窗格的“笔记本”节点下。

要打开笔记本，请在目录窗格中双击文件，或右键单击文件，然后单击“打开笔记本”。笔记本将在 ArcGIS Pro 的主查看器窗口中打开。

![ArcGIS Pro 界面，主查看器中打开了一个新笔记本。](img/ch19_fig003.jpg)

打开笔记本会显示“笔记本”选项卡，其中包含用于创建新笔记本、保存对当前笔记本的编辑、导出笔记本和中断内核的按钮。`内核` 是一个运行和审查笔记本中代码的程序。笔记本有一个用于 Python 的内核，但其他编程语言也有内核。在笔记本中处理 Python 代码时，你不是像在交互式解释器中那样运行代码行或运行脚本文件（`.py`），而是运行代码片段。内核就像在后台运行的程序，以便可以执行笔记本中的代码。内核特定于环境，在这种情况下是 ArcGIS Pro 应用程序的活动环境。

ArcGIS Pro 中的笔记本视图类似于其他视图，可以移动和调整大小。笔记本视图与 ArcGIS Pro 应用程序的其余部分交互。例如，你可以将数据集从目录窗格或活动地图中的数据层拖到笔记本的代码中，就像使用 Python 窗口一样。同样，在笔记本中运行地理处理工具会在历史记录窗格中生成条目。

![ArcGIS Pro 中的笔记本视图。](img/ch19_fig004.jpg)

笔记本视图包含多个菜单和工具，稍后将讨论。然而，首先重要的是回顾如何在 ArcGIS Pro 之外运行笔记本。虽然直接在 ArcGIS Pro 中使用笔记本很方便，但使用 Jupyter Notebook 或 ArcGIS API for Python 并不需要 ArcGIS Pro。以下步骤向你展示如何在 ArcGIS Pro 之外运行笔记本。在 Windows 中，搜索名为“Python 命令提示符”的应用程序。此步骤将打开命令提示符窗口。

![Python 命令提示符窗口。](img/ch19_fig005.jpg)

请注意命令提示符使用的是 `arcgispro-py3` 环境或其克隆。这很重要，因为此环境确保 `arcgis` 包和 Jupyter Notebook 都可用。

接下来，你必须导航到硬盘上要存储笔记本的现有文件夹。如果你有要使用的现有笔记本，请导航到这些笔记本所在的文件夹。如果你不熟悉命令提示符，这里有一些有用的命令，你输入命令并按 Enter 运行。命令如下：

转到根文件夹：`cd\`

向下进入一个文件夹：`cd <文件夹名称>`

向上返回一个文件夹：`cd..`

更改驱动器：`<驱动器号>:`

转到特定文件夹：`cd <驱动器号>:\路径\<文件夹名称>`

正如你可能猜到的，`cd` 代表“更改目录”。在此示例中，假设目标文件夹是 `C:\Demo`。因此，你必须首先运行 `cd\` 命令，然后运行 `cd demo` 命令。或者，你可以一步运行 `cd c:\demo`。在命令行中，驱动器号和目录名称不区分大小写。在此示例中，假设文件夹 `C:\Demo` 已存在。你也可以使用 `mkdir` 命令创建文件夹，该命令代表“创建目录”。

![Python 命令提示符窗口，其中包含导航到 C:\Demo 文件夹的命令。](img/ch19_fig006.jpg)

这些命令将你带到目标文件夹（也称为工作空间），现在你可以使用命令 `jupyter notebook` 启动 Jupyter Notebook。

此命令会打印出几条消息，包括你的笔记本的 URL。URL 以 `http://localhost:8888/` 开头，后跟一个 `token`。此令牌是必要的，因为它包含有关所使用的特定 Python 环境（即 `arcgispro-py3` 或其克隆）以及笔记本位置（即 `C:\Demo`）的信息。令牌看起来像这样：

```
http://localhost:8888/?token=e2d3d028255a303a2df06cddcfc5fcd2114ee7af95b8b32c
```

![Python 命令提示符窗口，其中包含消息，包括 URL 和令牌。](img/ch19_fig007.jpg)



尽管命令提示符窗口保持打开状态，但你的默认网页浏览器应用程序会自动打开。此 URL 通常是 `http://localhost:8888/tree`，这意味着它指向你的桌面计算机作为本地服务器。URL 中的 "tree" 部分表示它正在显示你工作文件夹内的文件夹和文件——在本例中为 `C:\Demo`。此时，工作文件夹本身的位置并未出现在界面中。如果你在此文件夹中有现有的笔记本，它们会以列表形式显示。如果你尚未创建任何笔记本，页面会显示消息 "The notebook list is empty."。

![浏览器窗口指向 tree URL，显示消息 "The notebook list is empty."。](img/ch19_fig008.jpg)

现在你已准备好创建笔记本文件。在 Files 选项卡的右上角，点击 New > Python 3。

![点击 New 按钮后出现的下拉选项列表，包括 Python 3。](img/ch19_fig009.jpg)

浏览器窗口中会打开一个新标签页。

![浏览器窗口中出现一个名为 Untitled 的新标签页。](img/ch19_fig010.jpg)

点击 Jupyter 徽标旁边的 Untitled 标签，这会弹出 Rename Notebook 对话框。你可以输入一个有意义的名称。允许使用空格，无需指定文件扩展名。点击 Rename 按钮以应用更改。

名称会出现在页面顶部。对笔记本的更改会自动保存，如名称旁边的 (autosaved) 标签所示。你也可以点击 Save 按钮。网页浏览器标签页的名称已更改，URL 中也包含了该名称——例如，`http://localhost:8888/notebooks/demo_notebook.ipynb`。

![浏览器窗口的标签页和 URL 显示名称：demo_notebook。](img/ch19_fig011.jpg)

点击标记为 Home Page 的浏览器标签页，你将看到刚刚创建的笔记本文件的新条目。文件扩展名 `.ipynb` 会显示出来。如果你关闭笔记本标签页，可以通过在 Home Page 标签页上双击笔记本条目来重新打开它。

![浏览器窗口在 Home 标签页上显示笔记本的新条目。](img/ch19_fig012.jpg)

如果你使用文件资源管理器导航到计算机上的目标文件夹，你会看到新创建的 `.ipynb` 文件。但是，你无法通过双击打开 `.ipynb` 文件，因为你只能从具有适当 Python 内核运行的应用程序内部打开笔记本。

你现在已了解了两种使用笔记本的方式：(1) 直接从 ArcGIS Pro 内部，以及 (2) 使用命令提示符在网页浏览器中启动 Jupyter Notebook。后者被称为经典 Jupyter Notebook。这两种方法都可用于创建新笔记本、编辑现有笔记本以及在笔记本中运行代码。通常，这两种方法提供相同的功能，并且可以互换使用。例如，你可以在 ArcGIS Pro 中开始处理一个新笔记本，然后稍后在网页浏览器中打开它，反之亦然。然而，一些差异值得注意。首先，如前面的步骤说明所示，直接在 ArcGIS Pro 中使用笔记本步骤更少，也更方便。其次，两种方法都需要一个包含必要包的 conda 环境。直接在 ArcGIS Pro 中工作时，使用的环境是应用程序当前会话中的活动环境。从命令提示符启动 Jupyter Notebook 时，环境是从命令提示符设置的。第三，菜单和工具相似但不完全相同。直接在 ArcGIS Pro 中使用笔记本时，某些元素由应用程序控制，因此从笔记本界面中移除了。这些元素包括保存笔记本和中断内核的选项，它们是 ArcGIS Pro 中 Notebook 选项卡的一部分，但在经典 Jupyter Notebook 中是常规的菜单和工具选项。最后，也许最重要的是，你可以在未安装 ArcGIS Pro 的计算机上使用网页浏览器启动 Jupyter Notebook，无论笔记本是如何创建的。

尽管存在这些差异，一旦你创建了新笔记本并开始编写代码，两种方法的感觉和提供的功能都是相同的。

回想一下，使用笔记本的第三种方式是使用 ArcGIS Enterprise 托管它们。这些托管笔记本的界面与 ArcGIS Pro 中的 Notebook 视图几乎完全相同。

## 9.6 在笔记本中编写代码

既然你已经创建了笔记本，就可以开始编写代码了。笔记本中的 Python 代码按单元格组织。<dfn id="PythonAdv-9.xhtml_cell" class="calibre18">单元格</dfn>就像小的代码块。你逐行在单元格中输入代码，然后运行该单元格的代码。一个单元格可以只包含一行代码，但也可以包含多行。一个笔记本通常包含多个单元格。

你将代码行输入到单元格中。要运行代码，请在键盘上按 `Ctrl + Enter`，或点击单元格前面的 Run 图标。结果会立即打印在单元格下方。

![包含单行代码的单元格，结果立即打印在下方。](img/ch19_fig013.jpg)

这个简单的例子说明了关于笔记本的几个关键点。首先，代码按单元格组织，代码逐单元格运行。其次，结果打印在单元格下方以便立即检查。如后面的示例所示，结果不仅限于打印文本，还可以包括图形、地图和其他可视化。

你可以通过在每行代码后按 Enter 键为单个单元格添加多行代码。回想一下，在典型的 Python IDE 交互窗口中，按 Enter 键会导致该行代码运行。在笔记本中，当你点击 Run 或 `Ctrl + Enter` 时，单个单元格的所有代码行都会运行。以下示例显示了一个包含四行代码的单元格，当单元格运行时，生成的字符串被打印出来。

![包含四行代码的单元格，运行这四行代码的结果立即打印在下方，显示为 GIS。](img/ch19_fig014.jpg)

结果不仅在打印消息时返回。考虑以下示例代码，它计算字符串中特定字符的出现次数。

![包含两行代码的单元格，返回字符串 "Jupyter Notebook" 中 "e" 的计数。](img/ch19_fig015.jpg)

当单元格运行时，结果显示为输出。因此，在笔记本中使用 `print()` 函数打印消息并非必要。

![结果立即打印在单元格下方，未使用 print() 函数。](img/ch19_fig016.jpg)

正如你可能注意到的，笔记本使用了 IPython 界面的元素，如输入提示符 `In[n]` 的使用所示，其中 `n` 是一个正整数。此数字从 1 开始，并为额外的单元格递增。但是，每次你再次运行同一个单元格时，该数字也会增加。例如，你可以对单元格的代码进行更改并再次运行该单元格。输入提示符和输出提示符的数字会因此更新。

![单元格再次运行后，输入提示符和输出提示符的数字已更新。](img/ch19_fig017.jpg)

输入和输出的数字对代码执行没有影响。它们只是跟踪代码运行的顺序。可以通过点击 Kernel > Restart（仅在使用 Jupyter Notebook 时可用）来重启内核以重置这些数字。如前所述，内核是笔记本用于检查和执行 Python 代码的执行后端。本章中的示例通常从数字 1 开始每个新示例，但从数字 1 开始并非代码运行所必需。



## 9.7 在笔记本中使用 Markdown

可以通过点击笔记本顶部菜单中的“插入单元格下方”按钮（一个加号）来添加新单元格。当你点击顶部菜单的“运行”按钮时，当前单元格会被执行，并自动在下方添加一个新单元格。使用 `Shift + Enter` 键盘快捷键（而不是 `Ctrl + Enter`）运行单元格时，也会触发同样的操作。你也可以通过按键盘上的 `b` 键来添加单元格，但这要求你的光标不在单元格内——否则，你只是输入了字符 `b`。

以下示例展示了两个单元格的使用，每个单元格都有自己的输出。

![两个代码单元格，每个单元格的结果都直接打印在其下方。](img/ch19_fig018.jpg)

尽管笔记本中的代码是逐单元格输入的，但所有先前使用的变量都存储在内存中并可被使用。从这个意义上说，笔记本就像一个常规的 Python 脚本，但它被组织成代码块（称为单元格），并且这些单元格可以彼此独立地运行。

将代码组织成单元格会带来一些问题。例如，如果你更新了一个变量，那么在该变量可以在另一个单元格中使用之前，必须先运行为该变量赋值的单元格。考虑以下示例，其中第一个单元格中的字符串被修改（通过将“Notebook”改为“Notebok”引入了一个拼写错误），但该单元格未被运行。运行使用该变量的第二个单元格会导致不正确的答案，因为它仍在使用变量的早期值。在示例代码中，即使字符串“book”并未出现在字符串“Jupyter Notebok”中，结果仍打印 `True`。

![尽管变量已更新但存在拼写错误，结果仍打印 True。](img/ch19_fig019.jpg)

解决方案是首先运行已对变量进行更改的单元格，然后运行使用该变量的单元格。当你习惯了默认运行整个 Python 脚本时，这有点违反直觉。

![更新变量并重新运行两个单元格后，结果打印 False。](img/ch19_fig020.jpg)

手动运行每个单元格的替代方法是使用“单元格”菜单中的“全部运行”选项。当你在笔记本中有许多单元格并在顶部进行了更改时，此选项非常有用。“全部运行”命令按笔记本中列出的顺序运行所有单元格并更新结果。

有许多工具可用于管理笔记本中的单元格。你可以选择一个单元格并使用工具栏中的某个工具，包括插入单元格（加号）、删除单元格（剪刀）、复制单元格、粘贴单元格、向上移动单元格（向上箭头）和向下移动单元格（向下箭头）。在“编辑”菜单下还有几个额外的选项，包括合并单元格和拆分单元格。

在笔记本中导航单元格时，你可能已经注意到它们如何在绿色和蓝色之间变化。当单元格为绿色时，你的光标在单元格内，你可以输入代码或文本。当单元格为蓝色时，单元格被选中，但你的光标不在单元格内以编写代码。这种单元格的颜色编码在使用键盘快捷键时特别有用，因为当你的光标在单元格内时，它们可能不起作用。

如果你一直在更传统的 IDE 中编写常规的 Python 脚本，那么在笔记本中处理单元格需要一点时间来适应。然而，将代码组织在单元格中有很多优点。你可以修复错误并再次运行代码，而无需使用多个窗口。考虑以下示例，它使用了 Python 2 中的 `print` 语句，而不是图中所示的 `print()` 函数。

![使用 print 语句导致语法错误。](img/ch19_fig021.jpg)

你可以更新代码行并再次运行单元格。你不需要在不同的窗口中检查打印结果（运行独立脚本时的典型做法），也不需要将代码行复制并粘贴到新行（使用交互式解释器时的典型做法）。你也不需要运行笔记本中的所有单元格，因为你可以进行更改，然后只运行感兴趣的单元格。

![将 print 语句更改为 print() 函数后成功运行代码。](img/ch19_fig022.jpg)

### 在笔记本中使用 Markdown

使用笔记本的优势之一是你可以向笔记本中添加代码以外的元素。这些元素包括格式化文本、URL、图形、数学符号、HTML 页面和各种类型的多媒体。这些元素可以使用一种称为 Markdown 单元格的特殊单元格类型添加。Markdown 是一种轻量级标记语言，在数据科学社区中广泛使用。它是一种文本到 HTML 的转换工具，允许你用纯文本编写，然后应用一些格式化到 HTML，以便结果可以在 Web 浏览器中查看。标记语言类似于 HTML，使用相同的开始和结束标签——即 `<tagname> </tagname>`——以及特殊的格式化符号。

当你向笔记本添加新单元格时，默认情况下单元格类型设置为“代码”，但你可以通过选择单元格（即单元格的颜色为蓝色或绿色）并执行以下操作之一来更改它：(1) 使用工具栏上的下拉选项将单元格类型从“代码”更改为“Markdown”；(2) 在顶部菜单中，点击“单元格” > “单元格类型” > “Markdown”；或 (3) 使用 `m` 键盘快捷键。

一旦单元格类型更改为 Markdown，你就可以输入文本并应用格式化。格式化包括使用标题、引用块、编号或项目符号列表以及斜体或粗体文本。除了文本，你还可以添加以下类型的元素：

*   换行符和水平线

*   用于说明而非执行的 Python 代码

*   URL 和其他外部链接

*   数学符号和方程式

*   表格

*   图像、视频和动画

标题使用井号（`#`）创建，后跟一个空格。可以添加额外的井号用于其他标题级别。普通文本不使用特殊符号。当你输入标题时，一些格式化会立即可见，如图所示。

![为三种标题样式应用的初步格式化。](img/ch19_fig023.jpg)

然而，格式化的最终渲染仅在运行单元格时应用，如图所示。

![三种标题样式的最终渲染。](img/ch19_fig024.jpg)

要返回编辑 Markdown 单元格的内容，请双击该单元格。

相同的格式化也可以使用标记标签完成。例如，对于标题 1，你可以使用 `<h1>` 标签——即 `<h1>标题</h1>`——而不是使用单个井号。

![应用于文本的三个标题标签，没有任何格式化。](img/ch19_fig025.jpg)

当你使用这些标签时，没有格式化会立即可见，但标签会以不同的颜色显示。同样，渲染在运行单元格时应用，如图所示。

![三种标题样式的最终渲染。](img/ch19_fig024.jpg)

粗体文本使用双星号（`**`）、双下划线（`__`）或 `<b>` 标签。斜体文本使用单星号（`*`）、单下划线（`_`）或 `<i>` 标签。

![用于粗体和斜体文本的特殊符号和标签。](img/ch19_fig027.jpg)

同样，你可以通过运行单元格来渲染文本，如图所示。

![粗体和斜体文本的最终渲染。](img/ch19_fig028.jpg)

项目符号列表可以使用破折号（`-`）、加号（`+`）或星号（`*`）后跟一个空格来创建。你可以使用制表符或两个空格来创建嵌套列表。

![用于项目符号列表的三种不同特殊符号。](img/ch19_fig029.jpg)

渲染结果如图所示。

![使用不同符号但外观相同的三个项目符号列表的最终渲染。](img/ch19_fig030.jpg)



可以通过以数字 1 开头，后跟一个点和一个空格来创建编号列表，如图所示。

![使用编号创建编号列表。](img/ch19_fig031.jpg)

渲染结果如下图所示。

![编号列表的最终渲染效果。](img/ch19_fig032.jpg)

常规文本格式化可能有点棘手。例如，简单地在一行文本后按回车键不会产生换行。但是，按两次回车键会开始一个新段落。你可以使用两个空格或 `<br>` 标签进行换行。推荐使用 `<br>` 标签，因为两个空格并不明显可见。

![创建换行和新段落的替代方法。](img/ch19_fig033.jpg)

渲染结果如下图所示。

![换行和新段落的最终渲染效果。](img/ch19_fig034.jpg)

引用块是通过使用右箭头括号（`>`），也称为大于符号，后跟一个可选的空格来实现的。该符号必须在引用块的每一行开头使用。

![使用 > 符号创建引用块的示例。](img/ch19_fig035.jpg)

渲染结果如下图所示。

![引用块的最终渲染效果。](img/ch19_fig036.jpg)

可以使用三个连字符（`---`）、三个星号（`***`）或三个下划线（`___`）来添加水平线。

![用于添加水平线的三种不同特殊符号。](img/ch19_fig037.jpg)

渲染结果如下图所示。

![使用不同符号创建的三条水平线的最终渲染效果，它们显示为相同的段落。](img/ch19_fig038.png)

Markdown 中的外部链接使用一组方括号表示链接文本，后跟括号中的 URL，如图所示。

![使用方括号和括号表示示例 URL。](img/ch19_fig039.jpg)

渲染结果如下图所示。

![示例 URL 的最终渲染效果。](img/ch19_fig040.jpg)

可以通过点击顶部菜单中的 `Edit > Insert Image` 并浏览本地存储的文件来插入本地图片。插入图片后，文件名前会加上一个感叹号（`!`）。

![使用感叹号、方括号和括号表示本地图片。](img/ch19_fig041.jpg)

渲染结果如下图所示。

![图片的最终渲染效果。](img/ch19_fig042-N.jpg)

你可以使用与外部链接（如 URL）相同的语法插入外部图片，只是前面加上一个感叹号。

![使用感叹号、方括号和括号表示使用 URL 的外部图片。](img/ch19_fig043.jpg)

渲染结果如下图所示。

![图片的最终渲染效果。](img/ch19_fig044.jpg)

你也可以使用 `<img>` 标签插入图片。可以指定其他属性，例如 `width` 和 `height`。

![使用 <img> 标签指定宽度。](img/ch19_fig045.jpg)

渲染结果如下图所示。

![指定宽度的图片的最终渲染效果。](img/ch19_fig042-N1.jpg)



### Markdown 单元格与 ArcGIS API for Python 入门

有时您可能希望包含示例代码用于说明，但代码本身不应被执行。示例代码可以通过 Markdown 包含，方法是将代码块用三个反引号（```）括起来，这支持多行。您可以通过在开头的反引号后添加编程语言来添加语法高亮。对于行内代码，您可以使用单个反引号或 `<code>` 标签。

![使用反引号和 `<code>` 标签包含用于说明的代码。](img/ch19_fig047.jpg)

渲染结果如图所示。

![示例代码的最终渲染效果，分别在单独的行上和与常规文本行内显示。](img/ch19_fig048.jpg)

请注意，在 Markdown 中使用代码是说明概念或解释 Python 代码的一种方式。代码不会运行，也不会执行语法检查。

数学符号和表达式可以通过在文本两侧各加一个美元符号（$）来创建，如下所示：`$mathematical symbol or expression$`。数学符号和表达式的语法使用 LaTeX，这是一种用于制作技术和科学文档的排版语言。笔记本识别在 Markdown 单元格中编写的 LaTeX 代码，并使用 MathJax JavaScript 库渲染符号。在笔记本中使用 LaTeX 的能力是笔记本在数学和物理等领域流行的原因之一。

例如，以下表达式创建一个简单的行内公式，如图所示。

![使用 `$` 符号编写数学公式。](img/ch19_fig049.jpg)

渲染结果如图所示。

![数学公式的最终渲染效果。](img/ch19_fig050.jpg)

单独一行的数学表达式在两侧用双美元符号（$$）括起来，如图所示。

![使用 `$$` 符号在单独一行编写数学公式。](img/ch19_fig051.jpg)

渲染结果如图所示。

![单独一行数学公式的最终渲染效果。](img/ch19_fig052.jpg)

由于 Markdown 使用许多特殊符号进行格式化，当您需要这些字符时该怎么办？您可以使用反引号生成字面字符。例如，以下代码创建星号和美元符号，如图所示。

![在特殊符号前使用反引号。](img/ch19_fig053.jpg)

渲染结果如图所示。

![特殊符号的最终渲染效果。](img/ch19_fig054.jpg)

所示示例仅涵盖了使用 Markdown 单元格的一些关键元素。许多在线资源更详细地介绍了在笔记本中使用 Markdown 的方法。Markdown 提供了一种增强笔记本的好方法，因为除了 Python 代码本身，您还可以添加解释、提供背景信息以及包含可视化内容。

Markdown 有几种样式，在语法和功能上略有不同。例如，GitHub 平台使用一种称为 GitHub Flavored Markdown (GFM) 的 Markdown 方言，它与标准 Markdown 不同。Jupyter Notebook 大体遵循 GFM，但有细微差别。

以下图像展示了发布在 ArcGIS API for Python 帮助页面上的一个示例笔记本，名为“Chennai Floods 2015—A Geographic Analysis”。笔记本以 2015 年发生的洪水事件的一些背景信息开始，随后是降雨和洪水的各种可视化和分析。该示例说明了在单个笔记本中使用 Markdown 单元格和代码单元格。

![笔记本以关于金奈洪水的背景信息开始。](img/ch19_fig055.jpg)![笔记本关于降雨空间分析的部分，包括 Markdown、Python 代码和交互式地图。](img/ch19_fig056.jpg)![笔记本关于洪水救援营地的部分，包括 Markdown、Python 代码和交互式地图。](img/ch19_fig57.jpg)

使用笔记本的好处之一是，您可以在单个文档中并排提供运行工作流的代码和文档。用户可以阅读使用 Markdown 编写的文档，同时与代码进行交互。

## 9.8 启动 ArcGIS API for Python

既然您已经了解了如何启动笔记本，现在是时候开始使用 ArcGIS API for Python 了。首先，您必须导入 `arcgis` 包，如图所示。

![包含代码的单元格：`import arcgis`。](img/ch19_fig058.jpg)

请注意，对于剩余的示例，界面的输入提示（`In[ ]`）和输出提示（`Out[ ]`）在图中被省略。

您可以执行快速检查以确认 Python 和 ArcGIS API for Python 的当前版本，如图所示。

![包含显示当前 Python 版本（3.9.18）和 ArcGIS API for Python 版本（2.2.0.1）代码的单元格。](img/ch19_fig059.jpg)

ArcGIS API for Python 包括几个模块，最重要的是 `gis` 模块。`gis` 模块允许您管理 GIS 的内容，以及用户及其角色。`gis` 模块的主要类是 `GIS`。`GIS` 对象表示您通过 ArcGIS Online 或 ArcGIS Enterprise 实例使用的 GIS。此对象成为您使用 ArcGIS API for Python 的入口点。

要开始，请导入 `GIS` 类，如图所示。

![包含代码的单元格：`from arcgis.gis import GIS`。](img/ch19_fig060.jpg)

当使用 `from-import` 导入 `GIS` 类时，不需要先使用 `import arcgis`。接下来，创建一个 `GIS` 对象，如图所示。

![包含代码的单元格：`mygis = GIS()`。](img/ch19_fig061.jpg)

`GIS` 类有几个可选参数，包括 URL、用户名和密码。URL 可以是 ArcGIS Online 的网址或本地门户的地址，格式为：`https://gis.example.com/portal`。如果这些参数留空，您将使用匿名登录到 ArcGIS Online。提供用户凭据的示例代码如图所示。

![使用 URL、用户名和密码创建 GIS 对象的代码。](img/ch19_fig062.jpg)

要创建笔记本并使用 ArcGIS API for Python，您不需要提供用户凭据，但您的使用将仅限于公共数据集。要使用组织内托管的数据集，您必须使用用户凭据进行身份验证。使用 ArcGIS Online 门户时，API 的某些功能会使用信用点，这是身份验证可能必要的另一个原因。

`arcgis.gis` 模块的 `GIS` 类的完整语法可以在在线 API 参考中找到，如下所示：

```
class arcgis.gis.GIS(url=None, username=None, password=None, 
                     key_file=None, cert_file=None, 
                     verify_cert=True, set_active=True, 
                     client_id=None, profile=None, **kwargs)
```

ArcGIS API for Python 文档中的语法表示法与 ArcPy 文档中使用的表示法略有不同。回想一下，ArcPy 类和函数的可选参数用花括号 `{ }` 括起来，而在前面的示例中，任何可选参数都被赋予默认值或初始化为 `None`。任何必需参数都列在没有默认值的地方，但 `GIS` 类的参数都不是必需的。还要注意，文档中的语法以关键字 `class` 开头，但在实际代码中并不使用。

在帮助页面“Working with Different Authentication Schemes”主题下详细描述了验证用户凭据的替代方法。一个有用的替代方法是使用 ArcGIS Pro 应用程序中的活动门户进行连接，称为 `pro` 身份验证方案，如下所示：

```
from arcgis.gis import GIS
mygis = GIS("pro")
```



此身份验证仅在 ArcGIS Pro 本地安装并同时运行时有效。ArcGIS Pro 中的凭据用于身份验证，无需在代码中指定这些凭据。

下一步是创建一个基本地图显示，以可视化您的空间数据。`GIS` 对象包含一个用于此目的的地图部件。部件就像在笔记本中运行的迷你应用程序。笔记本包含多个用于信息显示和用户交互的部件，但地图部件是作为 `arcgis` 包的一部分添加的。

![包含代码的单元格：mymap = mygis.map(Amsterdam)。](img/ch19_fig063.jpg)

该部件会创建一个以所提供位置为中心的地图。您也可以提供经纬度坐标的元组。当提供通用位置描述、地址或地标时，这些位置会使用默认的地理编码器进行地理编码。如果您未指定位置，地图部件将返回世界地图。

您可以通过输入地图部件的名称来调出显示。

![包含代码的单元格：mymap。](img/ch19_fig064.jpg)

在此情况下，显示使用的是默认的 ArcGIS Online 底图。缩放级别基于地理编码位置的性质。

![包含代码的单元格：mymap，随后是阿姆斯特丹及其周边地区的底图。](img/ch19_fig065.jpg)

使用笔记本的一个关键好处是，您可以直接在笔记本中显示 GIS 的地图，并且结果会与您的代码交互式更新。例如，您可以使用地图部件的 `basemap` 属性更改底图。

![包含更新底图代码的单元格，随后是阿姆斯特丹的灰色矢量底图。](img/ch19_fig066.jpg)

在前面的示例中，几行代码被合并到一个单元格中。使用一个单元格并非必需，但它允许您一次进行多项更改。它还确保整个代码块被运行，而不是单独运行多个单元格。

尽管 Jupyter Notebook 相对直观易用，但在开始使用时遇到使其正常运行的问题是很常见的。使用地图部件时的一个常见问题是完全没有响应。代码似乎已运行，但没有地图显示出来，也没有错误消息。这种情况通常意味着您的浏览器有问题。您可以更改操作系统上的默认浏览器并重新启动 Jupyter Notebook，或者您可以将命令提示符窗口中的 URL 复制到不同的浏览器中。仅复制 `http://localhost:8888/tree` 是不够的——您还必须复制令牌。完整的 URL 如下所示：

`http://localhost:8888/?token=e2d3d028255a303a2df06cddcfc5fcd2114ee7af95b8b32c`

其他常见问题包括用户凭据身份验证困难，因为有多种身份验证方案可用。如果您在本地安装了 ArcGIS Pro，并且保持 ArcGIS Pro 同时运行，那么 `pro` 身份验证是一个方便的变通方法。

## 9.9 添加内容

既然您已经启动并运行了笔记本，并且可以使用 `arcgis` 包来调出简单的地图显示，那么是时候添加新内容了。该示例使用一个新笔记本，并从一个不同研究区域的地图开始，如图所示。

![包含创建 GIS 对象和曼哈顿地图代码的单元格。](img/ch19_fig067.jpg)

您可以使用 `GIS` 对象的 `content` 属性来搜索内容。`content` 属性返回 `ContentManager` 类的一个实例。此类的 `search()` 方法用于定位感兴趣的项目。到目前为止，代码行是

```
search_result = mygis.content.search("NYC Taxi Raw Data", "Feature Layer")
```



`search()` 方法包含查询（字符串形式）、项目类型、最大项目数量等多个参数。在以下示例中，搜索的是与纽约市出租车数据相关的要素图层，最多返回五个项目。结果是一个 `Item` 对象列表。

![包含搜索纽约市出租车数据要素图层代码的单元格，随后是前五个项目的打印输出。](img/Notebooks_p250.jpg)

由于使用了匿名登录，结果由 ArcGIS Online 中符合搜索条件且公开可用的项目组成。在 ArcGIS Online 中发布的项目是动态的，内容可能迅速变化。因此，相同的搜索在几个月后可能会产生不同的结果。

项目可以是多种类型，包括 Web 地图、要素服务、影像服务等。每个项目都有一个唯一的标识符和一个众所周知的 URL。通过将搜索限制在特定的项目类型，列表中只会返回这些类型。由于项目以 Python 列表的形式返回，你可以使用索引来获取特定项目。当你查询单个项目时，会显示该项目的丰富表示，包括缩略图、简要描述、类型、修改日期以及指向门户中项目页面的超链接。

![包含检索单个项目代码的单元格，随后是该项目的描述。](img/ch19_fig069.jpg)

本例中的项目是一个要素图层集合，它可以包含一个或多个要素图层。这个特定的要素图层集合包含四个要素图层。将此项目添加到地图小部件时，所有这些图层都会被添加。你也可以使用索引来选择特定的图层进行操作，如图所示。

![包含使用索引零获取单个要素图层代码的单元格，随后是 URL。](img/ch19_fig070.jpg)

结果是一个单个要素图层的 URL。请注意，第二行代码引用要素图层变量并非必需，在此示例中仅用于确认结果。现在可以使用 `add_layer()` 方法将该图层添加到地图显示中，如图所示。

![包含将出租车数据添加到地图小部件代码的单元格，随后是纽约曼哈顿的底图，上面有出租车数据的点要素。](img/ch19_fig071.jpg)

你可以使用 `arcgis.mapping` 模块的功能来自定义添加到地图小部件的图层的符号系统。有关此功能的详细描述，请参阅 ArcGIS API for Python 的文档。

## 9.10 创建内容

除了使用 Web GIS 中已有的数据外，你还可以通过将数据发布到 GIS 来创建内容。以下示例（如图所示）使用一个新的笔记本，并从一个不同研究区域——加拿大不列颠哥伦比亚省温哥华——的地图开始。

![包含多行代码的单元格，用于创建具有用户凭证的 GIS 对象和加拿大不列颠哥伦比亚省温哥华的地图。](img/ch19_fig072.jpg)

由于任务涉及向 ArcGIS Online 发布新项目，匿名登录是不够的。为了使代码示例正常工作，你必须使用具有发布者权限的 ArcGIS Online 凭证，或者采用 `pro` 认证方案。第二行代码中的 URL、用户名和密码必须替换为你的凭证。

本例中要添加的数据位于本地计算机上的一个 CSV 文件中。该数据包含温哥华市超过 10 万棵街道树木的位置。该笔记本的目的是使用 Pandas 读取此数据集，然后将此数据作为新项目发布到 ArcGIS Online。

导入 Pandas 后，通过读取本地 CSV 文件创建一个 `DataFrame` 对象。为了便于发布数据的过程，创建了一个包含 100 条记录的随机样本用于演示。使用 `sample()` 方法将此样本创建为一个新的 `DataFrame` 对象。为了在笔记本中检查数据，显示了前五行。

![创建样本树木数据的代码。](img/ch19_fig073.jpg)

<details id="25"><summary>描述</summary>

包含多行代码的单元格，用于导入 Pandas、读取树木数据的本地 CSV 文件、创建 DataFrame 并显示五行样本。</details>

该数据集包含唯一 ID、街道地址、纬度和经度等字段，以及每棵树的描述性详细信息。由于数据集列数太多无法全部显示，前五行的显示包含一个滑动条以滚动浏览各列。

此示例还说明了 Pandas 在笔记本中使用的多功能性。它不仅可以轻松地从本地和在线资源读取数据集，还可以直接在笔记本内显示数据样本。此功能与其他 IDE 不同，在其他 IDE 中，结果通常在单独的窗口中查看，格式设置不太方便。

为了使属性更易于管理，选择了最相关的字段并进行了组织。结果作为一个新的 `DataFrame` 对象返回，如下所示。

![包含选择和重新排序字段代码的单元格，随后是前五行的显示。](img/ch19_fig074.jpg)

一旦以 `DataFrame` 对象的形式获得了所需的数据集，下一步就是将数据作为要素集合导入。导入可以使用 `ContentManager` 类的 `import_data()` 方法完成。此类的一个名为 `content` 的实例作为 `GIS` 对象的属性可用。`DataFrame` 对象是 `import_data()` 方法的参数。

![包含将 DataFrame 作为要素集合导入代码的单元格。](img/ch19_fig075.jpg)

这里的第二行代码不是必需的。添加它是为了确认结果是一个要素集合。

要将要素集合发布为 ArcGIS Online 中的项目，必须将要素集合转换为 JSON 对象。为此，将要素集合的属性转换为 Python 字典，然后在 `json.dumps()` 函数中使用此字典来创建 JSON 对象。

![包含将 Pandas DataFrame 转换为 Python 字典，然后再转换为 JSON 对象的多行代码的单元格。](img/ch19_fig076.jpg)

最后一步是使用 `ContentManager` 类的 `add()` 方法将 JSON 对象发布为项目。为了使发布的项目更可用，提供了几个项目属性作为字典，包括标题、描述、多个标签和类型。这些都不是必需的，但它们代表了良好的实践。在这种情况下，唯一必需的键是用于指定 JSON 对象的 `text` 键。

![创建字典然后发布的代码。](img/ch19_fig077.png)

<details id="26"><summary>描述</summary>

包含多行代码的单元格，包括创建具有项目属性的字典然后发布该项目，随后是已发布项目的描述。</details>

此单元格中的最后一行代码显示了已发布项目的快照。一旦项目发布，就可以将其作为图层添加到地图显示中。

另一种解决方案是先将 CSV 文件发布为 ArcGIS Online 中的项目，然后使用 `GIS` 对象的 `publish()` 方法将其发布为要素图层。此解决方案不需要使用 Pandas 或使用 JSON 对象将数据转换为要素集合。完整的代码解决方案在图中显示为一个单元格。

![将要素图层添加到地图的代码。](img/ch19_fig078.jpg)

<details id="27"><summary>描述</summary>

包含多行代码的单元格，用于创建 GIS 对象、读取树木数据的本地 CSV 文件、发布 CSV 文件、将项目发布为要素图层，并将要素图层添加到地图。</details>

这种替代解决方案发布整个 CSV 文件，包括所有记录和所有字段。使用 Pandas 提供了更大的灵活性，因为它允许在发布数据之前进行数据清理和过滤。在这两种情况下，结果都是一个托管要素图层，可以添加到显示中。

![添加了点要素图层的地图小部件，底图是加拿大不列颠哥伦比亚省温哥华。](img/ch19_fig079.jpg)

`arcgis.gis` 模块的 `ContentManager` 类中还有许多其他可用的方法。除了添加项目外，这些方法还包括批量更新、克隆、创建服务、删除项目和共享。

## 9.11 执行分析

使用 ArcGIS API for Python 还可以执行许多其他任务，包括地理编码、处理影像和执行网络分析。许多在本地数据上使用 ArcGIS Pro 和 ArcPy 的工作流程，可以使用 ArcGIS API for Python 在 Web GIS 上复制，而无需使用 ArcGIS Online 或 Portal for ArcGIS 的界面手动执行这些任务。本节重点介绍执行空间分析任务，这些任务与在 ArcGIS Pro 中使用地理处理工具相当。

ArcGIS API for Python 包含几个模块来执行专门的分析任务。这些模块包括用于栅格和影像分析的 `arcgis.raster` 模块、用于网络分析的 `arcgis.network` 模块，以及用于大数据集分布式分析的 `arcgis.geoanalytics` 模块。一些更基础的分析工具是 `arcgis.features` 模块的一部分，用于处理矢量数据集。

`arcgis.features` 模块允许你对要素图层执行空间分析任务。这些任务被组织在几个子模块中。这种组织方式类似于 ArcGIS Pro 中的地理处理工具被组织到工具箱和工具集中。然而，ArcGIS API for Python 中的函数与 ArcGIS Pro 中的地理处理工具没有直接的对应关系。回想一下，ArcGIS 中的每个地理处理工具都是 ArcPy 中的一个函数，但 ArcGIS API for Python 并非如此。另一方面，ArcGIS Pro 中的许多地理处理工具在 ArcGIS API for Python 中有一个类似的功能，但它们被组织到不同的模块中，可能有稍微不同的名称，而且它们的语法通常也有些不同。这些相似之处和差异将通过一个缓冲区分析的示例来说明。

缓冲区分析是空间分析中最广泛使用的示例之一，用于说明 ArcGIS API for Python 中空间分析函数的性质。在 ArcGIS Pro 中，缓冲区工具使用输入要素类根据缓冲距离创建输出面要素类。使用 ArcGIS API for Python 的 `arcgis.features.use_proximity` 子模块中的 `create_buffers()` 函数可以完成相同的过程。此函数的一般语法如下：

```



`use_proximity.create_buffers(input_layer, distances=[], field=None, units='Meters', dissolve_type='None', ring_type='Disks', side_type='Full', end_type='Round', output_name=None, context=None, gis=None, estimate=False, future=False)`

```
请注意，ArcGIS API for Python 中的语法与 ArcPy 中使用的语法不同。在 `create_buffers()` 的语法示例中，`input_layer` 参数是必需的，因为没有指定默认值。另一方面，`field` 参数是可选的，因为语法中显示了默认值。有时默认值为 `None`。回想一下，ArcPy 中函数的语法表示法使用花括号来表示可选参数，并且语法本身不显示默认值。这些差异主要是文档创建过程中做出的选择的结果，并不反映函数功能上的差异。

如果你仔细比较 `create_buffers()` 函数的语法与 ArcPy 的 `buffer()` 函数的语法，你会注意到 `create_buffers()` 函数有几个额外的参数。这些参数包括用于指定函数运行在哪个 GIS 上的 `gis` 参数，以及用于返回运行操作所需信用点数的 `estimate` 参数。除了函数名、语法表示法和几个参数的差异外，两个函数完成的任务相同——即在输入要素周围创建缓冲区多边形。

以下笔记本使用 `create_buffers()` 函数在点要素周围创建多边形要素。输入是托管在 ArcGIS Online 中的要素图层。代码首先创建一个 `GIS` 对象。使用 `ContentManager` 类的 `get()` 方法获取要素图层集合。`get()` 方法的参数是一个唯一的项目 ID。同一个项目也可以通过搜索“USA Airports”并筛选结果来获取。

![在机场周围创建缓冲区多边形。](img/ch19_fig080.jpg)

<details id="28"><summary>描述</summary>

两个单元格包含使用用户凭据创建 GIS 对象并使用唯一项目 ID 获取要素图层集合的代码，随后是对该项目的描述，该项目由美国机场组成。</details>

此特定项目包含多个图层，因此使用索引来获取仅表示主要机场的第一个图层。打印 URL 以进行确认。接下来，从 `arcgis.features` 模块导入 `use_proximity` 子模块。`create_buffers()` 函数创建缓冲区多边形。该函数使用三个参数：输入图层、距离值（作为列表）和单位。函数的输出被赋值给一个变量，并打印该变量的类型以进行确认。

![包含获取机场要素图层并将其用作 create_buffers() 函数输入的代码的单元格。](img/ch19_fig081.jpg)

结果是一个内存中的要素集合，不会作为项目发布。如果你希望将输出存储为要素图层，请指定函数的 `output_name` 参数。

最后一步是创建地图显示并添加机场和缓冲区多边形。

![包含创建地图小部件并将机场和缓冲区图层添加到显示中的代码行的单元格。](img/ch19_fig082.jpg)

地图显示设置为单个州——佛罗里达州，以显示缓冲区的特写，而不是显示数据的完整范围。

![佛罗里达州的地图显示，显示该州机场周围 50 英里的缓冲区。](img/ch19_fig083.jpg)

`use_proximity` 子模块包含几个用于执行邻近分析的其他函数，包括 `create_drive_time_areas()` 和 `find_nearest()`。`arcgis.features` 模块包含几个用于分析的其他子模块：`analyze_patterns`、`elevation`、`enrich_data`、`find_locations`、`hydrology`、`manage_data` 和 `summarize_data`。为了方便起见，这些子模块中的所有函数也组织在 `analysis` 子模块下。由于函数名称与 ArcGIS Pro 中标准工具的名称不完全匹配，因此识别特定的感兴趣函数有些复杂。此外，函数到模块和子模块的组织方式与工具箱和工具集中的地理处理工具的组织方式不匹配。查看所有可用函数的最简单方法是浏览 ArcGIS API for Python 的文档：[`developers.arcgis.com/python/api-reference/`](https://developers.arcgis.com/python/api-reference/)。

尽管 ArcGIS API for Python 中的分析函数数量众多，但 ArcGIS Pro 中的许多地理处理工具在 API 中没有等效函数。另一方面，ArcGIS API for Python 中的一些函数在 ArcGIS Pro 中没有等效项。例如，`arcgis.learn` 模块包含几个支持基于人工智能（AI）的深度学习工具的工具，包括使用计算机视觉工具进行对象识别和像素分类。

## 9.12 ArcPy 与 ArcGIS API for Python 的对比

到目前为止的示例说明了 ArcGIS API for Python 如何允许你自动化 Web GIS 任务，类似于 ArcPy 如何自动化 ArcGIS Pro 中的工作流。笔记本非常适合使用 ArcGIS API for Python 编写代码，因为它能够与本地和在线资源交互，并可视化表格数据、地图、图表和其他元素，而无需使用单独的应用程序进行显示。另一方面，使用 ArcPy 的 Python 脚本通常在更传统的 IDE（如 PyCharm）中编写，并且使用 ArcGIS Pro 来可视化结果或通过工具对话框获取用户输入。

重要的是要认识到，`arcpy` 和 `arcgis` 都是由 Esri 创建的 Python 包，并且都作为默认 `arcgispro-py3` 环境的一部分安装。两者都可以在任何配置为使用此环境（或具有相同包的其他 conda 环境）的 IDE 中使用。例如，你可以在 ArcGIS Pro 的 Python 窗口或 IDLE 或 PyCharm 中导入 `arcgis` 包。

![Python 窗口，转录部分显示导入 arcgis 包并打印版本号 2.2.0.1 的代码。](img/ch09_fig084.jpg)

本章前面示例中的所有代码在 Python 窗口或 Python IDE 中都能正确运行，但可视化方式不同。考虑以下示例代码，该代码导入 `arcgis` 包，创建一个 `GIS` 对象，然后创建一个地图显示。

![IDLE 中的交互式解释器，包含创建 GIS 对象并显示加拿大不列颠哥伦比亚省温哥华地图视图的代码。](img/ch19_fig085.jpg)

当调用地图显示时，结果是对 `MapView` 对象的引用，而不是地图的图形显示。这个结果信息量较少，但代码可以运行，并且对象引用确认了 `MapView` 对象已创建。考虑前面将 CSV 文件作为项目添加到 ArcGIS Online 并将其发布为要素图层的示例。当代码从交互式地图显示元素中剥离时，代码如下：

```
from arcgis.gis import GIS

mygis = GIS(URL, username, password)

csv = "C:/Demo/trees.csv"

data_prop = {"title": "Vancouver trees",
             "description": "CSV file of street trees in the City",
             "tags": "trees, csv"}

trees_csv_item = mygis.content.add(item_properties = data_prop, 
                                   data = csv)

tree_feature_layer = trees_csv_item.publish()
```



此脚本可以使用常规的 Python IDE 运行，并执行相同的任务，得到相同的结果。能够在笔记本中显示中间步骤和结果很有帮助，尤其是在调试代码时，但无论代码是作为独立脚本运行还是在笔记本中运行，其功能都是一样的。同样，你可以在笔记本中使用 ArcPy，而无需使用 ArcGIS API for Python。请看以下运行 Clip 工具的地理处理脚本示例。脚本导入了 ArcPy，设置了本地工作空间，并使用 `Clip()` 函数来执行任务。

![包含多行代码的单元格，用于导入 ArcPy 并运行 Clip 工具。](img/ch19_fig086.jpg)

在笔记本中运行此代码，与在另一个 IDE 中运行脚本会产生相同的结果。最后一行代码通常不是独立脚本的一部分，而是添加到笔记本中以确认输出文件已创建，类似于向 IDE 的交互窗口打印消息。

总之，`arcpy` 和 `arcgis` 包都可以在任何运行 conda 环境（且已安装这两个包）的 Python IDE 中使用，包括 `arcgispro-py3` 默认环境。对于使用 ArcPy 的脚本，更传统的 IDE 更为自然；而对于 ArcGIS API for Python 的功能，笔记本则是一个很好的匹配。某些任务可能需要在同一个脚本或笔记本中同时使用这两个包，此时选择使用哪个 IDE 在很大程度上取决于个人偏好。

## 9.13 使用 JupyterLab

Jupyter Notebook 因其多功能性和强大功能而迅速流行起来。能够在 Jupyter Notebook 中编写代码、检查结果并获得丰富的输出，这对数据科学界、教育工作者以及应用开发者都极具吸引力。

该领域的发展日新月异。Project Jupyter 是一个始于 2014 年的非营利性开源项目。该项目在早期的 IPython 项目基础上开发了 Jupyter Notebook。Project Jupyter 的内涵远不止用户界面，但 Jupyter Notebook 界面是其最直观的成果。其下一代界面被称为 JupyterLab。JupyterLab 的开发始于 2017 年，这个新界面最终将取代经典的 Jupyter Notebook。两个版本的界面支持相同的笔记本文档格式。

<dfn id="PythonAdv-9.xhtml_JupyterLab" class="calibre18">JupyterLab</dfn> 是一个用于处理文档、编写代码和开发交互式计算工作流的下一代基于 Web 的用户界面。这个新界面保留了 Jupyter Notebook 的大部分功能，并增加了许多在典型 IDE 中常见的其他特性。

要启动 JupyterLab，请在运行 conda 环境时，在 Python 命令提示符中输入以下命令。请注意，命令中有一个空格，尽管界面名称本身没有空格：

```
jupyter lab
```



此命令会启动一个浏览器窗口，与经典的 Jupyter Notebook 类似。其 URL 通常为 `http://localhost:8888/lab`。界面由一个主工作区、一个可折叠的左侧边栏和顶部的菜单栏组成。主工作区用于排列文档和执行其他活动。

![显示 JupyterLab 界面的浏览器窗口。](img/ch19_fig087.jpg)

界面首次打开时，左侧边栏会显示“文件浏览器”选项卡，允许您浏览当前工作空间内的文件。地理数据库会被识别为一个文件夹。

“启动器”面板允许您开始一项新活动——例如，一个笔记本或一个 Python 脚本。您也可以通过在“文件浏览器”窗口中双击文件来打开现有的笔记本。笔记本打开后，许多控件和显示方式都与经典的 Jupyter Notebook 类似。您可以以几乎相同的方式编写代码并与之交互。

JupyterLab 代表了一种现代化的 IDE，用于以笔记本格式处理 Python 代码。您也可以运行独立的 Python 脚本。尽管 JupyterLab 最终将取代 Jupyter Notebook，但两种界面将共存一段时间，并且创建和使用笔记本的体验在两者之间是相似的。

## 9.14 文档和帮助文件

有大量在线资源可帮助您进一步了解 ArcGIS API for Python。这些资源包括官方指南、API 参考和示例笔记本。

帮助页面位于 [`developers.arcgis.com/python/`](https://developers.arcgis.com/python/)。

![使用 ArcGIS API for Python 的在线指南。](img/ch19_fig089.jpg)

帮助页面遵循与 ArcGIS 其他元素帮助页面相同的组织结构。它提供了 API 的概述，并详细介绍了各个模块。帮助页面包含每个模块功能的说明以及详细的代码示例。

完整的文档称为 API 参考，位于 [`developers.arcgis.com/python/api-reference/`](https://developers.arcgis.com/python/api-reference/)。

![GitHub 上的 ArcGIS API for Python 的 API 参考。](img/ch19_fig090.jpg)

在这里，您将找到所有模块、类和函数的完整列表及其语法。

![`create_buffers()` 函数的 API 参考。](img/ch19_fig091.jpg)

<details id="29"><summary>描述</summary>

显示部分模块和类的 API 参考部分，其中包含 `create_buffers()` 函数语法的示例。</details>

因此，在使用 ArcGIS API for Python 时，您通常需要查阅两套资源：用于一般性说明的通用帮助页面，以及用于完整功能和语法的 API 参考。通常，当您刚开始使用 ArcGIS API for Python 时，您会更多地依赖通用帮助页面来了解各种可能性。一旦您积累了经验，当您需要查找特定类和函数的语法时，API 参考将变得更加重要。

最后，还有一个不断增长的示例笔记本库，位于 [`developers.arcgis.com/python/samples/`](https://developers.arcgis.com/python/samples/)。

您可以在线预览笔记本，也可以将其下载到本地计算机上使用。与任何 Python 代码一样，您可以将部分代码重用于您自己的脚本和笔记本中。

## 9.15 ArcGIS Notebooks

ArcGIS 功能的最新补充是使用 ArcGIS Notebooks。ArcGIS Notebooks 使用与 Jupyter Notebook 和 ArcGIS Pro 内的笔记本相同的方法，但笔记本文件由 ArcGIS Enterprise 托管。ArcGIS Notebooks 的托管方式与门户中的其他项目（如地图、工具和要素图层）相同，并且可以为用户分配角色来创建和编辑笔记本。

ArcGIS Notebooks 使用 ArcGIS Notebook Server 托管在 ArcGIS Enterprise 门户中。托管笔记本是通过 Docker 容器实现的，该容器提供了一个虚拟化的操作系统来运行笔记本。运行笔记本所需的所有资源都已提供，无需在本地安装任何内容。例如，使用 ArcGIS Notebooks 时，您无需在本地安装 ArcGIS Pro 或 Python，但仍然可以在笔记本中使用 Python 的所有功能。这包括 ArcPy 和 ArcGIS API for Python。

使用 ArcGIS Notebooks 减少了组织中个人用户繁琐的软件安装和配置工作。个人用户无需设置特定的 conda 环境，因为它已经是 Docker 容器的一部分。除了 ArcPy 和 ArcGIS API for Python 之外，还有数百个 Python 包可用，这些包与 ArcGIS Pro 的 Python 发行版中的包有大量重叠。在笔记本会话期间可以安装额外的包。

ArcGIS Notebooks 的安装和配置建立在 ArcGIS Enterprise 基础部署之上。详细步骤请参阅 ArcGIS Enterprise 的帮助页面，地址为 [`enterprise.arcgis.com/en/notebook/`](https://enterprise.arcgis.com/en/notebook/)。

一旦 ArcGIS Notebooks 开始运行，创建和编辑笔记本的过程与在 ArcGIS Pro 中使用笔记本或使用独立的 Jupyter Notebook 类似，并且各种方法之间的 Python 代码是相同的。ArcGIS Notebooks 界面包含与经典 Jupyter Notebook 相同的元素。可以添加现有笔记本，可以共享笔记本，并且托管的笔记本可以保存为本地的 `.ipynb` 文件。这些功能为使用笔记本格式共享和协作工作流提供了许多新的可能性。

## 要点回顾

*   ArcGIS API for Python 是一个 Python 包，用于在不使用 ArcGIS Pro 的情况下处理 Web GIS。它提供了用于创建地图、地理编码、矢量和栅格分析以及管理数据等任务的工具，这些工具与 ArcPy 中用于桌面 GIS 的工具相当，但专为 Web GIS 设计。
*   ArcGIS API for Python 不仅是一个 Python 包，还是一个应用程序编程接口，它包含供 Python 脚本使用的工具，这些工具使用 ArcGIS REST API，而后者又会创建对 ArcGIS Enterprise 服务的请求。
*   推荐用于使用 ArcGIS API for Python 的 IDE 是 Jupyter Notebook，它是一个开源的 Web 应用程序。Jupyter Notebook 非常适合使用 ArcGIS API for Python 编写代码，因为它能够与本地和在线资源交互，并可视化表格数据、地图、图形和其他元素。
*   笔记本中的 Python 代码被组织成单元格，每个单元格可以包含一行或多行代码。结果直接打印在每个单元格下方。实际的 Python 代码与您在其他 IDE 中使用的代码相同。
*   除了 Python 代码，笔记本还可以通过使用 Markdown 单元格包含许多其他元素。您可以添加标题、格式化文本、块引用、示例代码、外部链接、图像、多媒体文件等。使用 Markdown 极大地增强了笔记本记录和共享工作流的能力。
*   您可以通过导入 `arcgis` 包开始使用 ArcGIS API for Python，该包作为 `arcgispro-py3` 环境的一部分安装。`arcgis` 包包含多个模块，其中最重要的是 `gis` 模块，它允许您管理 GIS 的内容以及用户及其角色。`gis` 模块的主要类是 `GIS` 类，该对象代表您通过 ArcGIS Online 或 ArcGIS Enterprise 实例处理的 GIS。`GIS` 对象包含一个地图小部件，允许您可视化您的 GIS。您可以通过在 ArcGIS Online 中搜索项目将内容添加到笔记本中。您也可以通过发布项目来创建内容。许多在本地数据上使用 ArcGIS Pro 和 ArcPy 的工作流可以使用 ArcGIS API for Python 在 Web GIS 上复制。ArcGIS API for Python 包含多个模块来执行专门的分析任务，包括栅格和影像分析、网络分析以及大型数据集的分布式分析。一些更基础的分析工具是 `arcgis.features` 模块的一部分。
*   Jupyter Notebook 界面非常适合使用其他 Python 包，包括用于数据操作和分析的 Pandas。JupyterLab 界面提供了额外的功能，并最终将取代经典的 Jupyter Notebook 界面。两个版本都支持相同的笔记本格式。
*   ArcGIS Notebooks 使用与 Jupyter Notebook 和 ArcGIS Pro 中的笔记本相同的方法，但笔记本文件由 ArcGIS Enterprise 托管。ArcGIS Notebooks 为在 ArcGIS 内使用笔记本格式共享和协作工作流提供了许多新的可能性。

## 关键术语

*   <dfn class="calibre18">应用程序编程接口 (API)</dfn>
*   <dfn class="calibre18">单元格（在笔记本中）</dfn>
*   <dfn class="calibre18">容器 (Docker)</dfn>
*   <dfn class="calibre18">IPython</dfn>
*   <dfn class="calibre18">JupyterLab</dfn>
*   <dfn class="calibre18">Jupyter Notebook</dfn>
*   <dfn class="calibre18">内核</dfn>
*   <dfn class="calibre18">地图小部件</dfn>
*   <dfn class="calibre18">Markdown</dfn>
*   <dfn class="calibre18">笔记本</dfn>
*   <dfn class="calibre18">平台无关</dfn>
*   <dfn class="calibre18">Pythonic</dfn>
*   <dfn class="calibre18">表述性状态转移 (REST)</dfn>
*   <dfn class="calibre18">令牌</dfn>
*   <dfn class="calibre18">Web GIS</dfn>

## 复习题

*   ArcPy 和 ArcGIS API for Python 之间有哪些关键的相似之处和不同之处？
*   Jupyter Notebook 的哪些特性使其非常适合使用 ArcGIS API for Python 编写 Python 代码？
*   使用 Markdown 可以向笔记本中添加哪些类型的内容？
*   描述将本地数据集作为项目发布到 ArcGIS Online 的过程。
*   在什么情况下可以使用匿名登录来使用 ArcGIS API for Python，在什么情况下需要提供用户凭据？
*   将 Python 代码编写为笔记本而不是独立的 Python 脚本或脚本工具有哪些优势？有哪些局限性？

# 关于 Esri Press

Esri Press 是一家美国图书出版商，隶属于 Esri——全球地理信息系统 (GIS) 软件、位置智能和制图领域的领导者。自 1969 年以来，Esri 一直以地理科学和地理空间分析（我们称之为 The Science of Where^®）支持客户。我们采用地理方法解决问题，通过现代 GIS 技术将其变为现实，并致力于利用科学和技术建设一个可持续的世界。

在 Esri Press，我们的使命是通过开发印刷和数字出版物，向专业人士、学生、教育工作者和公众传播、启发和教授 GIS 知识。我们的目标是提高 ArcGIS 的采用率，并支持 Esri 的愿景和品牌。我们力争成为出版优秀 GIS 书籍的领导者，并致力于改善我们全球用户、作者和同事的工作和生活。

## 选题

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

## 贡献者

*   Christian Harder
*   Matt Artz

## 商务

*   Catherine Ortiz
*   Jon Carter
*   Jason Childs

## 相关书目

[](https://www.esri.com/en-us/esri-press/browse/python-scripting-for-arcgis-pro-third-edition)![](img/PythonScripting-4c-S.jpg)

**Python Scripting for ArcGIS Pro**
Paul A. Zandbergen
9781589488014

[](https://www.esri.com/en-us/esri-press/browse/top-20-essential-skills-for-arcgis-pro)![](img/Top20AGPro_cover_4c_S.jpg)

**Top 20 Essential Skills for ArcGIS Pro**
Bonnie Shrewsbury and Barry Waite
9781589487505

[](https://www.esri.com/en-us/esri-press/browse/)![](img/Top20_Python_CMYK_S.jpg)

**Top 20 Essential Skills for Python in ArcGIS**
Daniel Yaw, GISP, and David Crawford
9781589487987

[](https://www.esri.com/en-us/esri-press/browse/getting-to-know-arcgis-pro-3-2)![](img/GTKAGPro3-2_cover_4c-S.jpg)

**Getting to Know ArcGIS Pro 3.2**
Michael Law and Amy Collins
9781589487772

有关 Esri Press 书籍、电子书和资源的信息，请访问我们的网站 [**esripress.com**](https://www.esri.com/en-us/esri-press/overview)。

![《Advanced Python Scripting for ArcGIS Pro》第二版的封底。](img/back.jpg)

*文字记录：*

**Advanced Python Scripting for ArcGIS^® Pro, second edition**

通过这本易于遵循的指南，轻松应对复杂的空间数据任务，学习编写专门的 Python 脚本并为 ArcGIS Pro 中的空间数据开发工具。

本书面向对 Python 有良好基础的用户，探讨如何将脚本开发成工具和笔记本以与他人共享、使用第三方包以及学习其他更专业的任务。读完本书后，您将能够自信地编写更高级的脚本、将其开发成工具和笔记本，并与他人共享。

每章末尾都包含有用的要点回顾、关键术语和复习题，以巩固您对 Python 的理解。配套数据和教程可在线获取。《Advanced Python Scripting for ArcGIS Pro》延续了《Python Scripting for ArcGIS Pro》（Esri Press，2024）中讲解的主题，并已针对 ArcGIS Pro 3.2 进行了更新。

《Advanced Python Scripting for ArcGIS Pro》充满了高级技术和实用示例，非常适合希望提升 Python 技能并增强工作流的更有经验的 ArcGIS Pro 用户。

**Paul A. Zandbergen 博士**是温哥华岛大学 GIS 项目的教授。他的教学包括 GIS 入门、空间分析与建模、空间统计和 GIS 编程等课程。他的研究重点是犯罪分析、环境科学、公共卫生、空间生态学和水资源等领域空间分析技术的稳健性。他的研究得到了美国国家科学基金会、美国国家司法研究所和美国国立卫生研究院的资助。他已发表了 50 多篇期刊文章和书籍章节。他是《Python Scripting for ArcGIS》（2013 年由 Esri Press 出版）和《Python Scripting for ArcGIS Pro》第三版（2024）的作者。他与家人居住在加拿大不列颠哥伦比亚省温哥华市。

由 Esri Press 出版。
