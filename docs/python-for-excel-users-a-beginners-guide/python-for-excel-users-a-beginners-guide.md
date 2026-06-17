

# 面向Excel用户的Python编程

入门指南

周志俊 与 大卫·王

Chapman & Hall 系列丛书

# 面向Excel用户的Python编程

**引言：用Python提升你的数据分析能力**

在当今数据驱动的世界中，高效分析和解读信息的能力比以往任何时候都更为关键，尤其是在商业领域。《面向Excel用户的Python编程：入门指南》专为精通Microsoft Excel、但准备开启Python学习之旅的商科学生和专业人士量身打造。作为一种强大且用途广泛的编程语言，Python在数据分析领域已不可或缺。本书通过提供平行练习，架起了Excel与Python之间的桥梁，展示了Python如何以无与伦比的效率和灵活性增强商业分析任务。

通过并排比较、交互式Python练习以及“教学时刻”方法，本指南提供了独特而直观的学习体验。通过将熟悉的Excel任务转化为Python动态而多功能的生态系统，你不仅能提升数据分析技能，还能在编程方面建立自信。

**为什么选择Python？**

你知道吗？像ChatGPT这样的前沿技术正是由Python驱动的。确实，Python是许多机器学习算法的基础，包括大型语言模型（LLMs）。Python不仅仅是一种编程语言；它是理解和塑造数字世界的工具。尽管功能强大，Python简洁、易读的语法使其对每个人——从专业软件开发者到像你这样的公民开发者——都触手可及。被誉为“人民的语言”，Python正在革新我们在现代世界解决问题和实现自动化的方式。

**成为未来精通技术的领导者**

未来的领导者不仅是远见者——他们是利用技术力量推动变革、激励他人的创新者。本书将引导你穿越不同场景，帮助你理解商业问题与我们所采取的分析步骤之间的联系。

作为拥抱Python的商科学生，你正在将自己定位为面向未来的领导者，准备好在复杂的现代商业环境中游刃有余。

欢迎踏上这段旅程，它将提升你的分析能力，扩展你的技术素养，并将你转变为未来精通技术的领导者。

# 面向Excel用户的Python编程

## 入门指南

周志俊 与 大卫·王

CRC出版社
泰勒与弗朗西斯集团
博卡拉顿 伦敦 纽约

CRC出版社是
泰勒与弗朗西斯集团旗下品牌，隶属于Informa公司
CHAPMAN & HALL 系列丛书

设计封面图片：Shutterstock ID: 2217716843

第一版于2026年出版
由CRC出版社出版
地址：4 Park Square, Milton Park, Abingdon, Oxon, OX14 4RN
以及CRC出版社
地址：2385 NW Executive Center Drive, Suite 320, Boca Raton FL 33431

© 2026 周志俊 & 大卫·王

CRC出版社是Informa UK Limited旗下品牌

周志俊与大卫·王作为本书作者的权利已根据1988年《版权、设计与专利法》第77条和第78条予以确认。

保留所有权利。未经出版商书面许可，不得以任何形式或任何电子、机械或其他方式（无论是目前已知的还是未来发明的）重印、复制或利用本书的任何部分，包括影印和录制，或存储在任何信息存储或检索系统中。

如需获得影印或电子使用本作品材料的许可，请访问 www.copyright.com 或联系版权结算中心（CCC），地址：222 Rosewood Drive, Danvers, MA 01923, 978-750-8400。对于CCC未提供的作品，请联系 mpkbookspermissions@tandf.co.uk

商标声明：产品或公司名称可能是商标或注册商标，仅用于识别和解释，无意侵权。

英国图书馆编目出版数据
本书的编目记录可从英国图书馆获取

ISBN: 9781032936765 (精装)
ISBN: 9781032936758 (平装)
ISBN: 9781003567103 (电子书)

DOI: 10.1201/9781003567103

由Newgen Publishing UK使用Minion字体排版

获取支持材料：www.routledge.com/9781032936758

# 目录

- 引言 1
- 第1章 ■ 数据探索与清洗 21
- 第2章 ■ 基础计算 49
- 第3章 ■ 使用分组与数据透视表聚合数据 78
- 第4章 ■ 数据可视化与排名 125
- 第5章 ■ 条件函数与假设分析 194
- 第6章 ■ 记录查找与数据分段 225
- 第7章 ■ 文本处理 256
- 第8章 ■ 日期处理 283
- 第9章 ■ 表格连接与合并 314
- 索引 349

### 引言

在当今数据驱动的世界中，快速有效地分析信息的能力至关重要，尤其是在商业领域。《面向Excel用户的Python编程：入门指南》专为熟悉Microsoft Excel、但正在迈出Python学习第一步的商科学生和从业者设计。Python是一种强大且用途广泛的编程语言，在数据分析中已不可或缺。它为希望从Excel过渡到Python的商科学生和专业人士架起了一座桥梁，通过两个平台的平行练习，你将学习如何利用Python以高效和强大的方式提升商业分析任务。本书的并排比较、交互式Python环境和“教学时刻”方法提供了独特而直观的学习体验。通过将熟悉的基于Excel的任务转化为Python的多功能领域，这种方法能轻松提升你的数据分析技能，并建立你对编程的信心。

- 为什么选择Python？
在概述一些原因之前，你知道ChatGPT是基于Python构建的吗？是的，Python是大多数机器学习算法的基础，包括最先进的大型语言模型（LLMs）。

### 2 ■ 面向Excel用户的Python编程

然而，其简洁易读的语法使其对每个人——从专业软件开发者到像你们这样的公民开发者——都触手可及。在编程世界中，它也被称为“公民开发者的语言”或“人民的语言”。通过将Python与Excel示例结合使用，你将很快看到它们之间的相似之处以及编程在解决现实世界问题方面的强大能力。你现有的数据处理和分析技能将得到放大，为新的可能性打开大门。以下是商科学生学习Python的一些优势：

1.  **将Python与商业洞察力相结合**：作为商科学生，你对市场趋势、消费者行为和组织动态有着独特的理解。学习Python为你的工具箱增添了一项非凡的工具，使你能够将计算技术应用于这些商业概念。从自动化重复性任务到使用机器学习预测未来趋势，Python为你提供了做出数据驱动决策的技能，这可以推动你的职业和组织达到新的高度。
2.  **从Excel到Python：无缝过渡**：你们中的许多人已经熟悉Excel，这是商业分析领域的一个强大工具。现在，想象一下将这些技能与编程的力量相结合。Python的Pandas库，结合你的Excel知识，将使你能够在全新的水平上处理、分析和可视化数据。Excel与Python Pandas之间的这种协同作用，是你不仅精通数据分析，而且真正出类拔萃的门户。
3.  **自动化时代与Python的角色**：在当今快节奏的商业环境中，效率是关键。自动化不再是一个未来的概念，而是日常必需品。通过学习Python，你正在步入一个世界，在这个世界里，平凡的任务被自动化，复杂的数据被轻松解读，商业策略被精确优化。Python的多功能性及其与机器学习和自然语言处理（NLP）等各种技术的兼容性，使你处于现代商业创新的前沿。
4.  **赋能未来的商业领导者**：未来的领导者不仅是远见者；他们是利用技术力量塑造未来的创新者。Python不仅仅是一种

#### 1.1 本书特点

1.  Excel与Python并行练习
    本书最独特的特点是其并行讲解的方法。Python中介绍的每个概念都配有Excel中的相应任务。这种对比方法不仅突出了两个平台之间的异同，还通过在两种不同环境中应用相同的分析概念，加深了你的理解。
    本书包含九章，每章都提供了各种从简单到复杂的商业相关练习，所有练习都围绕一个贯穿全书的案例研究：校园书店。这些练习采用问答形式，旨在基于先前的Excel经验，逐步增强你使用Python进行数据分析的信心。这种方法旨在促进从Excel到Python的无缝过渡，确保你获得适用于商业分析任务的实用技能。
    此外，本书中的练习经过精心挑选，以反映真实的商业场景。无论是销售数据研究、财务分析还是绩效评估，你都将学习如何应用Python解决实际的商业问题。这些基于情境的练习确保你所获得的技能不仅是理论上的，而且能立即应用于专业环境。

2.  不仅仅是可读的书：可执行的Python笔记本
    在导论章节中，你将学习如何使用Jupyter设置你的Python环境。Jupyter是一个流行的基于浏览器的工具，用于编写和共享Python代码，以其易用性和强大功能而闻名。Jupyter Notebook是一个理想的平台，可以将Python代码、解释性文本和可视化内容整合在一个文档中。这种整合促进了互动式学习体验，不仅展示了代码的工作原理，还允许你在进行章节练习时实时执行代码片段。通过提供即时反馈和结果，Jupyter Notebook简化了理解Python代码的目的和应用、尝试不同方法以及交互式评估更改效果的过程。这种实践方法对学习者来说非常宝贵，因为它弥合了理论知识与实际应用之间的差距，使学习过程更具吸引力和体验性。

3.  使用“可教时刻”方法教授Python
    与大多数遵循传统、顺序结构（从变量声明开始，经过编程流程，再到数据类型）的Python书籍不同，我们的方法是在章节练习中需要时才引入概念。这种“**可教时刻**”策略通过在问题解决过程中自然出现时引入或澄清重要概念，温和地引导你进入Python编程的世界。例如，如果一个商业问题最好通过循环遍历可迭代数据对象（例如，列表、字典或Series等）来解决，我们就抓住机会解释Python中的“*可迭代*”是什么，并讨论常用的可迭代类型。同样，如果你第一次遇到for循环，我们会提供一个“**补充说明**”来详细讲解循环的基础知识，这是自动化重复任务的重要概念。此外，对于Python注释风格等特定功能的概述，会包含一个“**旁注**”以供快速参考。通过可教时刻学习Python不仅使材料与学习者更相关、更清晰，还增强了学习体验的直观性和记忆性。

4.  使用Pandas从Excel过渡到Python
    本书的主要特点之一是介绍Pandas，这是Python中一个强大的数据分析库。你将学习如何使用Pandas将Excel文件导入Jupyter Notebook，这是从基于Excel的数据分析过渡到Python的一项必备技能。
    后续章节将系统地探索一系列Pandas功能，与Excel中的熟悉任务并行。我们将在第1章开始深入探讨使用Pandas进行数据探索和清洗。接下来，第2章将教你如何添加计算列，而第3章将深入探讨使用Pandas的groupby和数据透视表进行数据聚合。第4章将向你介绍使用Pandas的绘图功能和matplotlib库创建可视化。第5章特别强调了np.where，这是一个促进按列条件计算的函数，类似于Excel的条件逻辑。当我们进入更高级的主题时，第6章涵盖了布尔索引和数据分类。第7章和第8章将指导你进行文本和日期处理，最后，第9章将展示如何合并和连接数据库。这些主题旨在加深你对Pandas强大功能的理解，以进行复杂的数据分析，并展示其相对于Excel的优势。

5.  拥抱Python的多功能性
    截至2025年，PyPI（Python包索引）上有超过655,000个Python库和包可用。Pandas只是其中之一。这个惊人的数字代表了涵盖几乎所有可想象的编程需求的庞大而多样的工具集，从数据科学和机器学习到应用开发和自动化。
    随着你阅读本书的深入，你会逐渐欣赏到Python的多功能性。与Excel在处理大型数据集和复杂计算方面存在限制不同，Python凭借其强大的库（如Pandas、Matplotlib、NumPy等）提供了可扩展性和高级分析能力。你将学习如何利用这些工具执行更高级的操作，并为数据处理和分析铺平道路。

6.  数据科学之旅
    本书是你提升数据分析技能的旅程伴侣。通过清晰的解释、真实的示例和实用的练习，它旨在使你从Excel到Python的过渡尽可能顺畅和愉快。无论你是希望提升分析技能的商业专业人士，还是为数据驱动世界职业生涯做准备的学生，《Python for Excel Users: A Beginner's Guide》都是完美的起点。它也是通往更广泛数据科学世界的垫脚石。当你熟悉Python后，一个充满可能性的领域将向你敞开。你将能够更好地探索Python的更高级主题，深入机器学习，甚至转型进入数据科学领域。
    现在，加入我们，探索商业分析与Python编程的激动人心的交汇点，迈出你数据分析未来的第一步。

#### 1.2 贯穿全书的案例：校园书店
我们的目标是帮助校园书店了解其业务运营并做出若干商业决策。该书店在其“Bookstore-Ch0x.xlsx”工作簿系列（其中x表示章节号）中使用名为“Invoice”的Excel工作表来组织其原始交易数据。该数据集捕获了书店四个地点从2023年1月1日至2023年3月31日的销售交易。它详细记录了1,000笔交易，每笔交易都有唯一的发票编号标识，并包括各种由商品编号和名称标识的产品，如夹克、钢笔和背包。该数据集提供了全面的交易细节，包括销售数量、标价、成本和适用的折扣，这些信息揭示了书店的定价策略和库存管理实践。此外，销售数据与特定员工和门店位置相关联，从而可以分析员工绩效和区域销售趋势。这一框架为在更高级的数据分析工作之前，详细研究书店的交易动态和运营细节奠定了基础。

#### 1.3 文件文件夹
有效学习Python和Excel需要动手实践。为了补充文本内容，本书包含五个文件文件夹。“Integrated Texts”文件夹包含Excel和Python的主要内容，包含所有章节的演示和解释。“Excel Files”文件夹包含每章的Excel文件。Excel解决方案可以在“Excel Solutions”文件夹中找到。对于Python学习者，“ipynb”文件夹提供了所有章节练习的Jupyter Notebook文件（ipynb代表交互式Python笔记本），包含详细的解释，包括导论章节的解释。“HTML”文件夹包含所有ipynb文件的HTML版本，方便你直接在网页浏览器中查看Python内容。最后，“Exercises”文件夹包含Python和Excel的章节末练习，每个子文件夹中都有新的数据集。这些练习是为寻求额外练习的用户和评估学生表现的教师设计的。

#### 1.4 EXCEL 演示

Excel 演示的主要目标是帮助读者利用现有的 Excel 经验，熟悉每项练习所需的数据分析任务，从而更顺畅地过渡到 Python 演示。详细的说明和截图将指导你使用特定的 Excel 函数来完成每章的练习。除非特别指明版本，所讨论的 Excel 函数在各种版本中通常都可用，包括 Windows Excel、Mac Excel 和 Office 365。需要注意的是，Excel 界面可能与提供的截图略有不同，特别是对于 Office 365 用户。虽然没有提供不同版本 Excel 的替代截图，但你通常可以在截图所示区域附近找到所需的功能。这种方法确保所有读者，无论使用哪个 Excel 版本，都能有效地导航完成练习所需的工具。

除了“Bookstore-Ch0x.xlsx”系列的练习文件外，我们还提供了名为“Bookstore-Ch0x-Completed.xlsx”的解答文件供你参考。强烈建议你在查阅解答文件之前，先尝试按照每章概述的步骤完成练习。

#### 1.5 PYTHON 演示

从 Excel 过渡到 Python 是一段变革性的旅程，本书旨在通过使用 Jupyter Notebook 的全面解释和分步教程来引导你完成这一过程。与 Excel 不同，Jupyter Notebook 是完全免费和开源的，在非常宽松的 BSD 许可证下发布。该许可证允许个人、教育机构和商业实体自由使用、修改和分发 Jupyter，无需支付任何许可费用。

Jupyter Notebook 由单元格组成，这些单元格可以包含可执行代码、文本（使用 Markdown 格式化）、方程式、可视化和多媒体元素。你在 Jupyter Notebook 中编写的代码具有高度的可移植性，允许你在 Windows、macOS 和 Linux 等各种平台上运行。有关安装说明以及如何开始使用 Jupyter Notebook，请查阅“HTML”文件夹中的“Preparatory.html”文件，其中详细介绍了通过 Anaconda Navigator 下载和启动 Jupyter Notebook 的过程。

对于章节练习，所有 Python 演示均以 Jupyter 的 ipynb 格式和 HTML 格式提供。你可以通过打开“ipynb”文件夹中的“Bookstore-Ch0x.ipynb”文件来操作 Python 代码，或者通过访问“Bookstore-Ch0x.html”文件直接查看渲染后的输出。这种设置确保你可以轻松地跟随练习并查看代码的结果。

#### 1.6 PYTHON 准备

##### 1.6.1 什么是 Python？

Python 是一种通用编程语言，在数据扮演关键角色的任何地方都具有适用性，例如数据科学、数学计算或机器学习。Python 由 Guido van Rossum 创建，于 1991 年发布，现在已成为最受欢迎的编程语言之一。

##### 1.6.2 Python 能做什么？

Python 通常用于但不限于：

- 大规模数据分析，
- 复杂的机器学习、数学和统计，
- 任务自动化，
- 企业软件开发，
- Web 开发（服务器端）。

##### 1.6.3 为什么 Python 如此受欢迎？

在最近的一项全球调查（www.tiobe.com/tiobe-index/）中，Python 被认为是最受欢迎的语言。在另一项调查（https://pypl.github.io/PYPL.html）中，Python 在所有计算机语言中获得了最高的受欢迎度（28.98% 的份额），其次是 Java 和 JavaScript。众所周知，对于从 `casual coders`（或 `citizen developers`，指那些为自己或小范围用户群体（例如财务分析师和会计师）创建应用程序的人）到专业软件工程师的任何人来说，Python 都是一种可行、易于使用的编程语言，可用于小型任务（如为新客户驱动一个简单的欢迎机器人）或执行极其复杂的代码（如为对冲基金分析大量金融数据）。它如此受欢迎有几个原因：

- Python 具有类似英语的简单语法。
- Python 独特的语法允许开发者用比其他编程语言更少的行数编写程序（即所谓的“Pythonic”风格）。
- Python 在解释器系统上运行，这意味着代码可以在编写后立即执行。这意味着，对于临时编码者，你可以立即找到结果并采取行动。
- Python 可在不同的平台（Windows、Mac、Linux、Raspberry Pi 等）上运行。
- Python 在编写代码方面的灵活性允许程序员以过程式、面向对象或函数式的方式组织他们的项目。

##### 1.6.4 学习和使用 Python 的优势

以下是学习和使用 Python 的几个优势：

- 普及性和可访问性：Python 拥有一个庞大的社区，支持大量的库，这有助于保持其对任何技能水平的可访问性。最重要的是，这些开源库都是免费的。
- 简单的语法：Python 编程语言具有易于学习的语法，并使用简单的英语单词。
- 可读性：用 Python 编写的代码行非常易于阅读。例如，Python 依赖更清晰的缩进来定义和分隔不同的作用域（例如循环、if-else、函数和类的作用域），而其他编程语言通常使用花括号、分号或括号来实现此目的。
- 可扩展性：你可以用 Python 启动一个程序，而无需担心在需要扩展时为其他平台重写代码的繁重工作。

现在，请按照以下说明安装并启动 Jupyter Notebook。或者，你可以打开位于“HTML”文件夹中的“Preparatory.html”文件，其中提供了相同的分步安装 Jupyter Notebook 的指导。

##### 1.6.5 如何开始？

许多 PC 和 Mac 已经安装了 Python。这意味着开始使用 Python 的最快方法是打开 Windows 命令行（cmd.exe）或 Mac 终端应用程序，然后简单地输入“python”或“ipython”进入 Python 解释器的命令行版本。

# 10 ■ 面向 Excel 用户的 Python

- iPython 代表交互式 Python。它是一个高级的交互式 Python shell。
- 它的交互式解释器像 Python 一样运行，但具有一些更简单、更愉快的功能，例如彩色高亮文本、语句自动完成和更好的编辑历史管理。
- 本书中使用的两个主要集成开发环境（IDE）工具——Jupyter 和 Spyder——都支持 iPython 语法特性。

下面的截图显示了在 Mac 终端中使用 iPython 的示例。该示例只是将 Python 用作计算器。所有算术运算符的详细信息将在后面很快讨论。

![](img/3b5ae3913594851f876e289e0b3b5e2a_16_0.png)

如果你的计算机上没有安装 Python，可以从以下链接下载：www.python.org/

当然，如果你更喜欢使用图形用户界面来获得更好的编码体验并与 Python 进行更好的交互，强烈建议你使用嵌入在 Anaconda Navigator 中的 Jupyter Notebook。

##### 1.6.6 Anaconda Navigator 简介

Anaconda Navigator 是一个开源软件包，包含 Jupyter Notebook、Spyder 和其他开发工具，用于实现数据分析和科学计算项目（例如机器学习、大规模数据处理等）。对于 Python 的商业用户来说，Anaconda Navigator 是学习、管理和共享数据分析项目的最佳选择。在本书中，所有需要交互式输入/输出的示例代码都使用 Jupyter Notebook 进行说明和解释。请注意，所有代码都可以在 Jupyter 和其他集成开发环境（IDE）上执行，因为 Python 基本上是一种高度可移植的跨平台语言。

##### 1.6.7 如何安装 Anaconda Navigator？

Anaconda Navigator 支持 Windows、MacOS 和 Linux（Ubuntu）。以下是下载 Anaconda 的链接：www.anaconda.com/download。你的电子邮件地址用于快速注册是可选的。下载页面会自动检测你的操作系统（OS）并显示适合你操作系统的安装程序。下面的截图是 Anaconda Navigator 的 Windows 安装程序示例，它始终支持最新版本的 Python。

![](img/3b5ae3913594851f876e289e0b3b5e2a_17_0.png)

安装过程与任何其他应用程序安装程序非常相似。你可以按照说明完成安装。大多数时候，我们需要做的就是接受默认设置。下面的截图显示了安装的开始。

## 12 ■ 面向 Excel 用户的 Python

你也可以选择想要安装的文件夹：

点击“安装”按钮后，安装过程可能需要一些时间才能完成。

安装完成后，你应该能在开始菜单中找到 Anaconda Navigator。现在，你可以像启动任何新应用程序一样启动它：

## 14 ■ 面向 Excel 用户的 Python

Anaconda Navigator 的主页如下图所示：

在 Windows 10 或更高版本上，你可以直接从开始菜单启动 Jupyter Notebook，而无需激活整个 Anaconda 平台。但是，如果你使用的是 Mac，你仍然需要激活 Anaconda 并在平台内启动 Jupyter。

Mac 用户注意事项：请注意，你需要知道你的芯片类型才能下载正确版本的 Anaconda 平台。这确保了兼容性和顺利安装。

- 如果你的 Mac 使用的是 Intel 芯片，请下载 Intel 版本。
- 如果你的 Mac 使用的是 Apple Silicon 芯片（例如 M1、M2），请下载 Apple Silicon 版本，如下图所示：

##### 1.6.8 Jupyter Notebook

如前所述，在本书中，我们主要使用 Jupyter Notebook 进行 Python 代码演示。Jupyter Notebook 是一个基于浏览器的交互式开发平台，支持 Python 计算和文档编写。当你首次启动 Notebook 时，你的默认浏览器（Google Chrome）会打开一个新标签页，显示当前 Windows 用户的根目录，如下所示：

## 16 ■ 面向 Excel 用户的 Python

它看起来可能只是一个文件资源管理器，但远不止于此。Jupyter Notebook 实际上包含了一个 Python 运行环境和一个基于 Markdown 的文档服务。

- Markdown 是一种轻量级标记语言（相对于超文本标记语言 HTML），用于使用纯文本编辑器创建格式化文本。Jupyter 采用 Markdown 作为其文档工具。
- 完整的 Markdown 语法可在以下网址获取：www.markdownguide.org/basic-syntax/#escaping-backticks

让我们点击 Jupyter 主页右上角的“New”下拉菜单，创建你的第一个 Python Notebook 项目：

一个典型的 notebook 文件由许多“单元格”组成。下图描绘了一个标准 notebook 文件中的五个选定组件。选定的项目都用红色框标出并编号。前四个项目位于顶部菜单上。项目 #5 展示了一个用于填写 Python 代码或代码描述的单元格。你可以使用项目 #1 插入新的单元格。要执行一个单元格中包含的 Python 语句，我们使用项目 #2。项目 #3 是一个下拉菜单，用于将单元格切换为 Python 代码块或 Markdown 格式的代码描述。项目 #4 提供了可用的 Jupyter Notebook 命令的完整列表。你可以尝试体验这些项目。

在第一个项目中，我们简单地将 Python 用作计算器来练习一些基本的算术运算。以下是 Python 的算术运算符：

| 运算符 | 名称 | 示例 |
| --- | --- | --- |
| + | 加法 | X+Y |
| - | 减法 | X-Y |
| * | 乘法 | X*Y |
| / | 除法 | X/Y |
| % | 取模 | X%Y |
| ** | 幂运算 | X**Y |
| // | 整除 | X//Y |

请注意，在本书的主要内容中，我们使用 **In[#]** 来指代 Jupyter 中的输入单元格，使用 **Out[#]** 来指代输出单元格，遵循其标准约定（例如 **In[12]:**，**Out[12]:**）。

```
In[#]:
# Comments starts with a #, and Python will ignore them.
# when you input an arithmetic expression, iPython will return the
# result in no time
# all you need to do is to input the expression as below and
click "Run"
8+9
Out[#]:
17
In[#]:
# Click "Run"
8-9
Out[#]:
-1
```

## 18 ■ 面向 Excel 用户的 Python

```
In[#]:
# You may change the input numbers below to have different outputs
8*9

Out[#]:
72

In[#]:
8/9 # division returns the quotient as a floating number

Out[#]:
0.8888888888888888

In[#]:
8%9 # modulo returns the remainder of a floor division

Out[#]:
8

In[#]:
8**9 # exponent returns the nth power to a given number

Out[#]:
134217728

In[#]:
8//9 # floor division returns the integer quotient

Out[#]:
0
```

上面的计算看起来非常直接。然而，它们的工作方式就像计算器一样。一旦计算完成并打印出结果，表达式中的值就会被丢弃。有时，你可能希望将这些值存储在命名变量中以备后用：

```
In[#]:
a=8; b=9 # assign 8 and 9 to two variables: a, b
# the semicolon separator is used when you want to write multiple statements in one line
```

与其他正式编程语言（如 Java 和 C++）不同，在 Python 中，你不必声明变量。当你第一次为变量赋初始值时，变量就创建了。

```
In[#]:
cl=a+b # assign the result of a+b to cl variable
print(cl) # ask Python to print cl
Out[#]:
17
```

最后一行使用了 Python 中最流行的输出函数：print()。我们将大量依赖这个函数，并在后续章节中对其进行更多介绍。

##### 1.6.9 Jupyter 的 Markdown

在 Jupyter 中，Markdown 单元格可用于在代码旁边编写富文本，这对于创建详细的代码文档、解释逻辑或以可读格式呈现结果和分析非常有用。你只需要使用项目 #3 的下拉菜单，从“Code”切换到“Markdown”，然后就可以在 Markdown 单元格中输入解释性文本。

Jupyter 中的 Markdown 对于创建不仅可执行而且可读且文档齐全的笔记本非常有用。它允许 Jupyter notebook 充当计算论文、报告或教程，结合了实时代码、叙述性文本和可视化。将解释性文本与代码结合并丰富格式化此文本的能力，确保了 Jupyter notebook 是数据分析、学术研究、教学甚至书籍撰写的多功能工具。事实上，我们书中的 Python 部分完全是在 Jupyter 中编写的，并且严重依赖“Code”和“Markdown”。

现在一切看起来都很好。你可以在“File”选项卡中找到“另存为”菜单项，并将你的第一个项目“calculator”保存到你的工作文件夹。注意：你可能已经注意到 Jupyter Notebook 项目的文件扩展名是 .ipynb。这个特定的扩展名表明你只能使用 Jupyter Notebook 打开该项目，因为该项目可能包含大量可执行 Python 代码之外的描述。

## 20 ■ 面向 Excel 用户的 Python

- 每种编程语言都有一个扩展名；Python 有一个名为 (.py) 的扩展名。与 .ipynb 文件不同，所有存储在 .py 扩展名中的 Python 文件都可以在 Python 解释器中执行。在 Jupyter 中，你可以使用“File”选项卡中的“Download As”，将你的项目保存为“calculator.py”，以便你的项目可以在其他 Python IDE 中执行。
- 如果你需要与未安装 Jupyter Notebook 的人共享你的项目，你可以使用“File”选项卡下的“Download As”选项，并将你的项目保存为“HTML”文件。这种方法确保你的项目可以在任何网页浏览器中查看。

# 第 1 章

## 数据探索与清洗

我们的目标是帮助校园书店了解其业务运营并做出若干业务决策。请参考引言章节回顾案例背景和分析目标。然而，在进行任何分析之前，第一步总是数据探索和数据清洗。也就是说，我们必须借此机会熟悉我们收到的数据，确保数据与我们需要的一致（例如，它是否与我们关注的业务流程匹配，是否包含我们请求的字段等），验证数据并清理数据以便进行分析，并执行一些初步分析以探索数据集中的模式。

### 1.1 数据探索与清洗的基本概念

数据探索和清洗是数据分析项目中的关键步骤。它是确保分析准确、可靠和富有洞察力的保障。这些步骤不仅提高了数据质量，还增强了分析的整体有效性，从而产生更具洞察力和价值的结果。

#### 1. 数据探索

- **理解数据：**
  数据探索使分析师能够对数据形成初步理解。这包括总结主要特征，通常使用可视化方法。它有助于理解数据的背景和相关性，确保数据与分析目标保持一致。
- **识别模式与关系：**
  通过探索数据，分析师可以识别趋势、模式和相关性。这对于提出假设和指导进一步分析至关重要。它还有助于检测异常值、离群点或意外结果，这些可能对理解潜在现象具有重要意义，也可能表明存在数据质量问题。
- **数据可视化：**
  使用可视化技术通常很有用，例如直方图、散点图和箱线图，它们提供了数据的图形表示，使模式和异常值更容易被发现。有效的可视化对于以清晰易懂的方式向利益相关者传达发现也至关重要。我们将在第4章深入探讨数据可视化。

#### 2. 数据清洗

- **提高数据质量：**
  数据清洗涉及纠正数据中的错误和意外失误，例如修复拼写错误或更正错误条目。它确保数据在不同数据集之间保持一致，这可能包括解决差异或标准化数据格式。
- **处理缺失数据：**
  缺失数据是数据清洗解决的另一个常见问题。正确处理缺失数据至关重要，因为它会显著影响分析得出的结果和结论。通过插补、删除或标记不完整记录等方法，数据清洗确保分析不会产生偏差或错误地倾斜。
- **移除无关数据：**
  此步骤涉及移除与分析无关的数据，这有助于减少噪声并专注于相关信息。它通过减少需要处理的数据量来提高分析过程的效率。
- **增强数据完整性：**
  数据清洗还包括根据已知标准或规则验证数据，例如数据库规范化。此过程检查数据完整性并确保数据可靠且适合分析。它通常涉及可以无缝集成的不同数据集，保持数据集之间的一致性和完整性。我们将在第6章介绍数据规范化和表连接。

### 1.2 理解“INVOICE_RAW”工作表

为了说明数据探索和清洗任务，我们准备了一个名为“**Invoice_raw**”的工作表，其中包含清洗前的原始交易数据。此工作表位于“Bookstore-Ch01.xlsx”工作簿中。虽然它尚未经过清洗，但它提供了校园书店销售交易的详细信息。以下是您可能从该数据集中发现的关键组成部分和见解摘要：

1. **数据集结构 - 列和行：**
   - 此工作簿中有16列（A:P）和2026行数据（2:2027）。第一行是标题行，显示每列的有意义标签。

2. **交易和产品：**
   - 销售交易通过唯一的**发票编号**标识，范围从1到1,000。每一行代表一个特定的销售明细项。具有相同**发票编号**的行代表一次销售中售出的多个商品。
   - 售出的产品通过**商品编号**和**商品**名称标识，包括夹克、钢笔、毛绒吉祥物、棒球帽、钥匙链、马克杯、贺卡和背包。

3. **日期和折扣：**
   - 所有交易发生在**2023年1月1日**至**2023年3月31日**之间，代表了校园书店在第一季度进行的交易。
   - 折扣因商品而异，范围从0%到20%，符合书店的折扣政策。

4. **成本、价格和数量：**
   - 每件商品都有**标价**和列出的**成本**。售价是**标价**减去折扣金额（= **标价** * **折扣**）。
   - 售出商品的**数量**各不相同，某些商品的多个条目表明一次交易可能包含多个销售商品，并且不同的商品适用不同的折扣率。

5. **库存：**
   - **库存数量**表示**2023年3月31日**每件商品的可用库存。请注意，**库存数量**代表特定日期可用库存的快照，在实时系统中只能根据新交易进行更新。在此工作表中，未提供此动态功能。

6. **员工：**
   - 销售与特定员工（**员工ID**和**姓名**）相关联，表明可以跟踪员工绩效。
   - **入职日期**和**周薪**分别表示员工的任期和薪水。

7. **门店信息：**
   - 交易与特定的**门店ID**和**门店名称**（北、西、东）相关联，并提供了地址。这可能表明区域销售业绩。

8. **重复项和聚合机会：**
   - 一些交易共享相同的**发票编号**，表明每次购买包含多个商品。
   - 聚合可以提供有关每张发票总销售额、员工销售业绩和库存周转率的见解。

### 1.3 探索和清洗任务

在现实世界的数据分析项目中，不同阶段会出现各种任务。在本书中，我们使用**问答**方法来演示如何使用多功能的Excel函数和Python的Pandas库执行这些任务。
以下是一些示例，我们将使用书店数据集来演示如何使用Excel和Python完成数据探索和清洗任务：

**Q1：** 此数据集中有多少家不同的门店？
**Q2：** 此数据集中有多少名不同的员工？
**Q3：** 销售交易总数是多少？是否有缺失值或零值？
**Q4：** 是否有重复记录？

### 1.4 EXCEL

您可以按照以下分步指南学习如何执行选定的四个数据探索和清洗任务：

**Q1：此数据集中有多少家不同的门店？**
Excel提供了多种方法从一列中获取不同的（唯一的）值。以下是一些最常见的方法：

- **UNIQUE函数**
  Excel中的UNIQUE函数适用于数值和分类（文本）值以及日期。它是一个多功能函数，可以从范围或数组中返回唯一值列表，无论数据类型如何。无论您的数据由数字、文本字符串还是日期组成，UNIQUE都将有效地识别并返回唯一条目。
  转到“Invoice”工作表。使用快捷键组合“Ctrl-End”快速转到此工作表的最后一行。然后将指针移动到单元格O2029。按照以下步骤完成UNIQUE函数：
  - 输入“=”以添加公式。
  - 缓慢输入“unique”，直到出现包含一些推荐函数供您选择的下拉列表。从列表中选择“UNIQUE”。
  - 输入“O2:O2027”以及结束括号以完成函数。
  - 按“Enter”执行公式。
  - 在公式栏中，您可能会发现完成的公式如下：

![](img/3b5ae3913594851f876e289e0b3b5e2a_31_0.png)

在范围（O2029:O2032）中，您可以看到返回的四个不同门店名称如下所列：

| 北 |
| 西 |
| 东 |
| 南 |

**COUNTA函数**
要快速找出有多少个不同的值，请将**COUNTA**与**UNIQUE**一起使用。**COUNTA**有助于计算**分类**列中所有非空单元格（对于数值列，应使用**COUNT**）。当您将其与**UNIQUE**一起使用时，它会告诉您有多少个唯一项目。以下是执行此操作的简单方法：

- 复制“**UNIQUE(O2:O2027)**”。
- 将其粘贴到单元格O2028中，但在前面添加一个“=”。
- 然后，用**COUNTA**将其包装起来，如下所示，确保正确关闭括号。

![](img/3b5ae3913594851f876e289e0b3b5e2a_32_0.png)

在单元格O2028中，您应该得到四作为门店数量。

**Q2：此数据集中有多少名不同的员工？**
按照**Q1**中概述的步骤，使用K列计算员工数量并创建所有员工的列表。如果操作正确，您将得到如下结果：

| 8 |
| Daniel Marquez |
| Kristin Lee |
| Valerie Gibson |
| Adriana Cisneros |
| Elizabeth Rodriguez |
| Nathaniel Marquez |
| Bradley Marshall |
| Carol Parker |

#### 问题三：销售交易总数是多少？是否存在缺失值或零值？

如前所述，具有相同发票号码的行项目表明它们是在单次交易中售出的。因此，为了计算交易总数，我们可以有效地使用 **COUNT** 结合 **UNIQUE**。需要强调的是，在这种情况下我们选择 **COUNT** 而非 **COUNTA**，因为 **COUNT** 旨在计算**数值**列中所有非空单元格的数量。

```
=COUNT(UNIQUE(A2:A2017))
```

要在 Excel 工作表中测试缺失值或零值，您可以使用 Excel 的筛选功能。这种方法对于较小的数据集或快速检查特别高效：

- 筛选零值：
  - 单击列标题以选择要检查的列。例如，**Discount** 列。
  - 转到“数据”选项卡并单击“筛选”。这会在列标题上添加下拉箭头。

![](img/3b5ae3913594851f876e289e0b3b5e2a_33_0.png)

- 单击您感兴趣的列（例如 **Discount**）的下拉箭头。然后使用复选框仅选择“0”。您可以先取消全选，然后如下面的屏幕截图所示选择“0”。

![](img/3b5ae3913594851f876e289e0b3b5e2a_34_0.png)

- 单击“应用筛选”按钮。这将筛选出单元格值为零的行。测试结果表明 **Discount** 列包含一些零值。在实践中，销售无折扣的商品是很常见的。

![](img/3b5ae3913594851f876e289e0b3b5e2a_34_1.png)

- 检查结果后，您可以单击“清除筛选”按钮将数据集恢复到原始视图。

- 筛选空白值：

![](img/3b5ae3913594851f876e289e0b3b5e2a_35_0.png)

- 与筛选零值类似，使用筛选下拉菜单选择“(Blanks)”以查看所有单元格值缺失的行。由于 **Discount** 列中没有任何缺失值，因此在这种情况下不会返回任何行。

- 使用高级筛选进行多条件测试：
使用筛选下拉菜单测试缺失值或零值的一个限制是您一次只能对一列执行此操作。如果您想测试多列，可以使用“高级筛选”。高级筛选功能可以根据您分配给它的复杂条件提取行。例如，如果您想测试 Discount 或 Quantity 列中的零值，可以按照以下步骤执行筛选：

- 将所有列标签复制到第 2041 行。
- 在 AF2 和 AG3 中都输入“0”，为 Quantity 和 Discount 列分配“Quantity = 0 OR Discount = 0”条件。确保两个“0”位于不同的行。如果在同一行（第 2 行）输入“0”，高级筛选将将其解释为“Quantity = 0 AND Discount = 0”，这代表一个更严格的条件。

![](img/3b5ae3913594851f876e289e0b3b5e2a_35_1.png)

- 转到 **数据** 选项卡。
- 在“排序和筛选”组中单击 **高级**。
- 选择“将筛选结果复制到其他位置”。
- 在“列表区域”字段中，选择整个数据集，包括列标签。选定的范围应为：$A$1:$P$2027。
- 在“条件区域”字段中，选择条件区域，包括标签。选定的范围应为：$AB$1:$AQ$3。
- 在“复制到”字段中，指定您希望放置唯一值的位置。例如，$AB$5，然后单击 **确定**。

![](img/3b5ae3913594851f876e289e0b3b5e2a_36_0.png)

您将看到如下测试结果。由于 **Quantity** 列没有零值，因此筛选返回的行与测试 **Discount** 列零值时相同。

![](img/3b5ae3913594851f876e289e0b3b5e2a_36_1.png)

您可以将测试范围扩展到其他列。请记住，显示在不同行中的条件通过“OR”组合。另一方面，显示在同一行中的条件通过“AND”组合。

#### 问题四：是否存在重复记录？

- **使用 COUNTIFS() 列出重复项：**
  您可以根据具体需求和偏好，使用多种方法的组合在 Excel 中列出重复行。如果您想创建重复项列表或标记重复项而不更改原始数据，可以使用 Excel 的 **COUNTIFS()** 创建公式，根据多列识别重复项。

- 我们的数据位于 A 到 P 列，第一行有标题。
- 在 U 列（或远离 P 列的另一列）中，在 U1 单元格中输入“Duplicates”。然后从 U2 开始，输入以下公式：

```
=COUNTIFS(A:A,A2,B:B,B2,C:C,C2,D:D,D2,E:E,E2,F:F,F2,G:G,G2,H:H,H2,I:I,I2,J:J,J2,K:K,K2,L:L,L2,M:M,M2,O:O,O2,P:P,P2)
```

![](img/3b5ae3913594851f876e289e0b3b5e2a_37_0.png)

**注意：** COUNTIFS(A:A,A2) 测试 A 列中是否有任何单元格包含与 A2 相同的值。由于书店数据有 A 到 P 列，上述公式将范围扩展到包含所有列。这就是为什么它有点长且繁琐。您可以将其复制并粘贴到 U2，而不是手动输入。

- 将公式从第 2 行向下拖动到第 2027 行的 U 列范围。如果检测到任何重复行，此公式将根据所有 A:P 列计算每行的出现次数。
- 将指针放在 U 列的标题“Duplicate”上。转到“数据”选项卡并单击“筛选”。这会在 U 列标题上添加下拉箭头。

![](img/3b5ae3913594851f876e289e0b3b5e2a_38_0.png)

- 单击 U 列的下拉箭头。然后使用复选框选择大于“1”的计数（本例中为“2”），如下面的屏幕截图所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_38_1.png)

- 单击“应用筛选”按钮。这将筛选出现次数大于一的行。结果表明，在此数据集中发现了 10 个重复行（20 条输出记录的一半）。此方法会突出显示数据中具有原始值的重复行，使其易于发现。

![](img/3b5ae3913594851f876e289e0b3b5e2a_39_0.png)

- **“删除重复项”功能**
  一旦发现重复行，您可以决定进一步的操作。要进行快速、手动的删除而不使用公式，您可以使用“删除重复项”功能：

  - 选择数据范围 A1:P2037，包括标题。
  - 转到功能区上的 **数据** 选项卡。
  - 单击 **删除重复项**。
  - 确保选中了“数据包含标题”选项。
  - 确保在删除重复项时选中了所有列，然后单击 **确定**。

![](img/3b5ae3913594851f876e289e0b3b5e2a_40_0.png)

- 仔细检查删除十个重复行的警告信息，然后单击 **确定**。

![](img/3b5ae3913594851f876e289e0b3b5e2a_40_1.png)

此方法通过删除重复条目来修改原始数据，仅在数据集中保留唯一值。

- **使用高级筛选删除重复项**
  高级筛选功能也可以将唯一值提取到其他位置：
  - 转到 **数据** 选项卡。
  - 在“排序和筛选”组中单击 **高级**。
  - 将列表区域选择为 $A$1:$P$2027。
  - 选择“将筛选结果复制到其他位置”。
  - 在“复制到”字段中，指定您希望放置唯一值的位置。例如，$AB$2041。
  - 选中“选择不重复的记录”框，然后单击 **确定**。

![](img/3b5ae3913594851f876e289e0b3b5e2a_41_0.png)

此方法生成一个没有重复项的新数据范围。它不会更改原始数据，并允许您为唯一值指定不同的位置。

### 1.5 PYTHON

有关如何使用 Python 的 Pandas 库使用书店数据集执行数据探索和清理任务，请参阅 Jupyter notebook 文件“Bookstore-Ch01.ipynb”以访问代码，或查看“Bookstore-Ch01.html”文件以查看所有代码的输出。您会发现 Pandas 多功能的数据探索和清理功能比 Excel 的间接方法更高效、更直接。这是因为 Pandas 可以自动处理缺失或不完整的数据，使业务用户更容易清理和预处理其数据集。

#### 1.5.1 Pandas 简介

Pandas 是一个用 Python 语言编写的开源库。Pandas 为处理数值数据和时间序列提供了高性能、快速、易于使用的数据结构和数据分析工具。Pandas 建立在 NumPy 库之上，使用 Python、Cython 和 C 等语言编写。在 Pandas 中，我们可以从各种文件格式（如 Microsoft Excel、JSON、SQL 等）导入数据。

如前所述，Pandas 是在业务环境中进行数据分析最强大的工具。它允许我们清理数据、转换数据，处理数据、创建可视化图表等。具体来说，Pandas 为商业用户提供了以下优势：

1.  数据结构：Pandas 提供了 Series 和 DataFrame 等数据结构，对于处理商业中常用的表格数据（如电子表格和数据库）更为直观。
2.  处理缺失数据：Pandas 可以自动处理缺失或不完整的数据，使商业用户更容易清理和预处理他们的数据集。
3.  高级索引与数据对齐：Pandas 提供了高级索引选项，例如多级索引和基于标签的索引，对于处理大型复杂数据集的商业用户来说更加友好。
4.  数据操作与分析工具：Pandas 内置了用于数据聚合、过滤、排序、分组、合并和透视的函数，这些对于商业用户分析数据并从中获取洞察至关重要。
5.  时间序列分析：Pandas 对处理时间序列数据有广泛的支持，这在金融、销售和其他商业领域中很常见。
6.  与其他库的兼容性：Pandas 与许多其他数据分析和可视化库兼容，例如 Matplotlib、Seaborn 和 Plotly，这使得商业用户更容易创建可视化图表并从数据中获取洞察。由于 Pandas 是构建在 NumPy 之上的，因此在需要时，你始终可以直接在 Pandas 数据结构上使用 NumPy 函数。

#### 1.5.2 安装与导入 Pandas

由于 Pandas 不是内置包，我们首次使用时必须使用 `pip install` 命令进行安装，如下所示。请记住，一旦你在 Jupyter 中安装了 Pandas，下次就不需要再安装了，因为你的 Jupyter 环境可以识别任何已安装的库。根据你的操作系统，有时你可能需要使用“重启内核”按钮来重启 Jupyter 内核以激活它。下面我们使用 **In[#]** 来指代 Jupyter 中的输入单元格，使用 **Out[#]** 来指代输出单元格，遵循其标准约定（例如 **In[12]:**）。

```
In[#]:
pip install pandas

Out[#]:
Requirement already satisfied: pandas in /Users/chou4291/anaconda3/lib/python3.11/site-packages (2.0.3)
Requirement already satisfied: python-dateutil>=2.8.2 in /Users/chou4291/anaconda3/lib/python3.11/site-packages (from pandas) (2.8.2)
Requirement already satisfied: pytz>=2020.1 in /Users/chou4291/anaconda3/lib/python3.11/site-packages (from pandas) (2023.3.post1)
Requirement already satisfied: tzdata>=2022.1 in /Users/chou4291/anaconda3/lib/python3.11/site-packages (from pandas) (2023.3)
Requirement already satisfied: numpy>=1.21.0 in /Users/chou4291/anaconda3/lib/python3.11/site-packages (from pandas) (1.24.3)
Requirement already satisfied: six>=1.5 in /Users/chou4291/anaconda3/lib/python3.11/site-packages (from python-dateutil>=2.8.2->pandas) (1.16.0)
Note: you may need to restart the kernel to use updated packages.
```

然后我们使用别名 `pd` 导入 Pandas。`pd` 别名在 Pandas 用户中很常用。

```
In[#]:
import pandas as pd
```

现在你的 Pandas 库已准备就绪，可以提供服务了。

> PANDAS DATAFRAME

DataFrame 是一个二维的带标签的数据结构，其列可以包含不同类型的数据。如果你熟悉 Microsoft Excel，你可以将 DataFrame 视为一个功能增强的 Excel 表格。你能在 Excel 中完成的大部分任务，在 Pandas DataFrame 中也能完成，反之亦然。事实上，你会了解到在许多方面 Pandas DataFrame 的表现优于 Excel。

#### 1.5.3 数据导入

我们的第一个任务是将 Bookstore.xlsx 读取为 Pandas 的数据框。对于 Excel 文件，Pandas 提供了通过 `pd.read_excel()` 方法读取它们的接口。

38 ■ Python for Excel Users

```
In[#]:

filepath = "/Users/chi2019/Desktop/Book/Excel Files/Bookstore-Ch01.xlsx" # 根据你的文件位置更改路径

# 对于 Windows 用户，需要添加前缀 r：
# filepath = r"\Users\chi2019\Desktop\Book\Excel Files\Bookstore-Ch01.xlsx"
```

在上面的代码片段中，我们首先指定了 `filepath`，它指向你系统上文件的位置。`filepath` 后面跟着一个注释，由“#”符号表示。这个注释是给人类读者看的；机器会忽略它。像这样添加注释是为代码行添加注释的标准做法。

**注意：** 在 Python 中，字符串必须用单引号（'）或双引号（"）括起来。两种类型的引号都可以接受，但你应该保持一致性，不要在同一个字符串中混合使用它们。

> WINDOWS 用户的前缀 r

在上面的例子中：“/Users/chi2019/Desktop/Book/Excel Files/Bookstore-Ch01.xlsx” 代表了 MacOS 中的标准路径格式，使用正斜杠作为路径分隔符。然而，如果你是 Windows 用户，你可能会有 “C:\Users\chi2019\Desktop\Book\Excel Files\Bookstore-Ch01.xlsx”。反斜杠是 Windows 中表示路径的常用方式。然而，在 Python 中，反斜杠被保留用于表示特殊字符。例如，“hello\nworld” – \n 表示换行。你可以尝试用 print(“hello\nworld”) 打印它。

因此存在冲突，因为 Windows 中的原始路径名通常包含反斜杠。但我们希望它们表示实际的反斜杠，而不是 Python 所理解的特殊字符。为了解决这个问题，你需要在文件路径前添加一个字母 r，使其像这样：

filepath = r"C:\Users\chi2019\Desktop\Book\Excel Files\Bookstore-Ch01.xlsx"。

r 代表“原始”，它将导致字符串中的反斜杠被解释为实际的反斜杠，而不是特殊字符。例如，r“hello\nworld” 表示字符 “hello\nworld”。同样，尝试用 print(r“hello\nworld”) 打印它。

在 MacOS 中，不需要 “r”，因为 Mac 在文件路径中使用正斜杠而不是反斜杠。当然，如果你指定的是相对路径，而不是原始的 Windows 路径，更好的方法是利用 Python 的跨平台路径分隔符："/Users/chi2019/Desktop/Book/Excel Files/Bookstore-Ch01.xlsx"。

```
In[#]:

invoice = pd.read_excel(filepath, sheet_name = "Invoice_raw", header = 0, usecols = "A:P", nrows = 2026)
```

- *read_excel()*
read_excel() 函数是 Python 中 Pandas 库的一部分，该库广泛用于数据操作和分析。此函数对于将数据从 Excel 文件（包括 .xls 和 .xlsx 格式）读取到 Pandas DataFrame 中特别有用，使得使用 Python 操作、分析和可视化数据变得容易。它可以读取旧版 .xls 文件以及较新版本 Microsoft Excel 使用的 .xlsx 格式。Pandas 的 read_excel() 可以通过名称或索引读取 Excel 文件的特定工作表，或者可以将所有工作表加载到一个 DataFrame 字典中。

除了指定文件路径的第一个参数外，它还提供了其他各种参数来自定义数据的读取方式，包括：

- sheet_name：指定要读取的工作表。默认读取第一个工作表。
- header：标识用作列标签的行（Python 从零开始索引）。默认为 0。
- nrows：指定要读取的数据行数（不包括表头）。
- usecols：通过名称或索引将读取的数据限制在选定的列中。
- index_col：使用其中一列作为 DataFrame 的索引。
- skiprows：从工作表的开头跳过指定数量的行，对于绕过 Excel 文件中的表头或格式很有用。
- dtype：定义列的数据类型。

40 ■ Python for Excel Users

在上面的例子中，我们使用 `read_excel()` 方法从 Bookstore.xlsx 读取数据，并将数据存储到数据框 `invoice` 中。第一个参数是我们刚刚定义的 `filepath`。第二个参数是 `sheet_name`，它指定了你要读取的工作表。在这种情况下，我们将 Bookstore-Ch01.xlsx 中确切的工作表名称 “Invoice”（区分大小写）赋值给此参数。

默认情况下，pandas 中的 `pd.read_excel()` 函数会将 Excel 文件的第一行解释为 DataFrame 的列标签（表头）。这由 `header` 参数控制，其默认值为 0，表示应使用第一行（索引 0）作为表头。如果你设置（`header=None`），DataFrame 将没有带标签的列，Excel 文件的第一行将被视为数据。你也可以通过将 header 参数设置为该行的索引来指定不同的行作为表头。例如，如果你想使用第四行（索引 3）作为表头，你会调用 `header=3`。

`usecols` 参数允许你指定要从 Excel 文件中读取哪些列。你可以提供一个整数列表，表示要包含的列的索引：（`usecols=[2, 3]`）。如果 Excel 文件有标题行，你可以按名称指定列：（`usecols=[“Column3”, “Column4"]`）。你也可以使用一个描述要包含的 Excel 列标签范围的字符串：（`usecols = “A:D"`）。

通过 `header`、`usecols` 和 `nrows`，你实际上可以从任何 Excel 工作表中读取特定的单元格。你可以自己尝试一下。

现在你可以通过调用 `head()` 函数来转储 `invoice` 的部分内容，快速打印出前 5 行。

```
In[#]:
print(invoice.head()) # 转储前 5 行

Out[#]:
   Invoice
   Number        Date Item Number             Item  Quantity  Discount  \n0       1  2023-01-01      PI-003           Jacket         3      0.00   
1       1  2023-01-01      PI-012              Pen         3      0.15   
2       2  2023-01-01      PI-012              Pen         3      0.10   
3       3  2023-01-01      PI-011  Stuffed Mascot         1      0.15   
4       3  2023-01-01      PI-007    Baseball Cap         3      0.15   

   Cost  List Price  Quantity in Stock  Emp ID             Name Start Date  \n0  25.87        43.12                 44  EMP-003  Daniel Marquez 2023-02-08   
1  25.07        41.79                 32  EMP-003  Daniel Marquez 2023-02-08   
2  25.07        41.79                 32  EMP-006    Kristin Lee 2022-01-05   
3   1.55         2.59                 22  EMP-002  Valerie Gibson 2022-04-09   
4   4.21         7.02                 14  EMP-002  Valerie Gibson 2022-04-09   
```

#### 1.5.4 数据探索与清洗

**问题1：此数据集中有多少家不同的商店？**
要查找 Pandas DataFrame 某一列中的唯一值，可以对该列使用 `unique()` 方法。此方法会返回一个按出现顺序排列的唯一值数组。然后，你可以使用 Python 的 `len()` 函数来获取该列中唯一值的数量。

```python
In[#]:
len(invoice["Store ID"].unique())
Out[#]:
4
```

上述代码用于确定“Store ID”列中不同商店标识符的数量。我们使用 Pandas 的标准访问器 `invoice["Store ID"]` 作为索引来访问 invoice 中的“Store ID”列。`invoice["Store ID"]` 的结果是一个 Pandas Series，类似于 Excel 工作表中的某一特定列。然后，我们结合使用 `unique()` 和 `len()` 得到唯一商店的数量为四。
使用相同的方法，你可以快速获取其他列的唯一值数量，例如员工数量和交易数量：

##### 问题2：此数据集中有多少名不同的员工？

```python
In[#]:
len(invoice["Emp ID"].unique())
Out[#]:
8
```

我们得到不同员工的数量为八。

##### 问题3：销售交易的总数是多少？是否存在缺失值或零值？

```python
In[#]:
len(invoice["Invoice Number"].unique())
Out[#]:
1000
```

此数据框中有一千笔销售交易。
要测试 Pandas DataFrame 特定列或所有列中的缺失值（例如 NaN 或 None），你可以结合使用 `isna()` 方法和 `any()` 方法来检查是否存在任何 NaN 或零值。如果某列中存在任何 `True` 值，则表示至少有一行包含 NaN。如果为 `False`，则表示该列中没有行包含 NaN。

```python
In[#]:

invoice.isna().any() # 检查所有列是否存在任何缺失值

Out[#]:

Invoice Number          False
Date                    False
Item Number             False
Item                    False
Quantity                False
Discount                False
Cost                    False
List Price              False
Quantity in Stock       False
Emp ID                  False
Name                    False
Start Date              False
Weekly Payment          False
Store ID                False
Store Name              False
Address                 False
dtype: bool
```

缺失值的测试结果表明，没有任何列包含缺失值，因为所有列都返回 `False`。

要测试 Pandas DataFrame 特定列或所有列中的零值，你可以使用简单的比较作为索引来查找零值。然后，对结果使用 `any()` 方法来检查是否存在任何零值。如果某列中存在任何 `True` 值，则表示至少有一行包含零值。如果为 `False`，则表示该列中没有行包含零值。

```python
In[#]:

(invoice == 0).any()

Out[#]:

Invoice Number          False
Date                    False
Item Number             False
Item                    False
Quantity                False
Discount                True
Cost                    False
List Price              False
Quantity in Stock       False
Emp ID                  False
Name                    False
Start Date              False
Weekly Payment          False
Store ID                False
Store Name              False
Address                 False
dtype: bool
```

`(invoice == 0)` 是一个逻辑测试（也称为布尔索引），它在整个 invoice DataFrame 上逐元素执行。如果 invoice 中的元素值为零，则返回 `True`，否则返回 `False`。在得到的逐元素布尔值上，我们进一步调用 `any()` 来沿每一列检查是否存在任何 `True` 值。如果某列中至少有一个 `True` 值，则该列返回 `True`，表示 invoice DataFrame 的该列中至少有一个零值。如果 `any()` 在某列中未找到 `True` 值，则相应的输出为 `False`。

`(invoice == 0).any()` 操作是一种简洁高效的方法，可以快速识别 DataFrame 中包含零值的列，使其成为数据分析中初步数据探索、清洗以及处理缺失值或占位符值的有用工具。

零值的测试结果表明，只有“Discount”列包含一些零值。这在实践中其实很常见。但如果你想列出包含零值的记录，你可以进一步使用布尔索引。此技术允许你根据指定的条件过滤 DataFrame。以下是如何列出特定列中包含缺失值或零值的记录：

```python
In[#]:

# 列出“Discount”列中包含零值的记录
zero_records = invoice[invoice["Discount"] == 0] # 布尔索引技术

print("“Discount”列中包含零值的记录：")
print(zero_records) # 结果显示有521行在“Discount”列中为零

Out[#]:

“Discount”列中包含零值的记录：
   Invoice  Date Item Number       Item Quantity Discount
   Number                                                  
0        1 2023-01-01    PI-003       Jacket      3      0.0   
15       8 2023-01-01    PI-007 Baseball Cap      3      0.0   
22      11 2023-01-01    PI-001       Hoodie      1      0.0   
29      15 2023-01-02    PI-002       T-Shirt      1      0.0   
30      16 2023-01-02    PI-012          Pen      1      0.0   
...     ...        ...       ...        ...    ...      ...
2015    996 2023-03-31    PI-006      Hat    1    0.0
2020    998 2023-03-31    PI-006      Hat    3    0.0
2021    998 2023-03-31    PI-007 Baseball Cap    1    0.0
2023    999 2023-03-31    PI-008      Mug    1    0.0
2025   1000 2023-03-31    PI-016  Handbag    2    0.0

         Cost List Price  Quantity in  Emp ID          Name
                       Stock                          
0       25.87      43.12           44  EMP-003  Daniel Marquez
15       4.21       7.02           14  EMP-006    Kristin Lee
22      26.00      43.34           45  EMP-004 Elizabeth Rodriguez
29       8.75      14.59           26  EMP-004 Elizabeth Rodriguez
30      25.07      41.79           32  EMP-004 Elizabeth Rodriguez
...      ...        ...          ...      ...          ...
2015    19.87      33.12           15  EMP-008 Nathaniel Marquez
2020    19.87      33.12           15  EMP-008 Nathaniel Marquez
2021     4.21       7.02           14  EMP-008 Nathaniel Marquez
2023    27.29      45.48           38  EMP-007     Carol Parker
2025    10.75      17.91           16  EMP-001 Bradley Marshall

         Start Date Weekly Payment Store ID Store Name  
0         2023-02-08           1139   ST-003      North
15        2022-01-05           1013   ST-002       West
22        2023-03-11           1144   ST-004      South
29        2023-03-11           1144   ST-004      South
30        2023-03-11           1144   ST-004      South
...             ...            ...      ...        ...
2015      2022-09-07           1072   ST-004      South
2020      2022-09-07           1072   ST-004      South
2021      2022-09-07           1072   ST-004      South
2023      2022-04-03           1175   ST-003      North
2025      2022-09-27           1084   ST-001       East

                                              Address
0              078 Cindy Shore, Los Angeles, CA 96017
15       845 Lloyd Walk Apt. 693, Los Angeles, CA 91326
22    2320 Saunders Square Suite 940, Los Angeles, C...
29    2320 Saunders Square Suite 940, Los Angeles, C...
30    2320 Saunders Square Suite 940, Los Angeles, C...
...                                                ...
2015  2320 Saunders Square Suite 940, Los Angeles, C...
2020  2320 Saunders Square Suite 940, Los Angeles, C...
2021  2320 Saunders Square Suite 940, Los Angeles, C...
2023              078 Cindy Shore, Los Angeles, CA 96017
2025  98982 Adam Ports Suite 231, Los Angeles, CA 91696

[521 rows x 16 columns]
```

##### 问题4：是否存在重复的交易？

重复行是指被记录了多次的行。有时你的数据集包含重复行。这通常意味着冗余记录被错误地存储了。要列出 Pandas DataFrame 中的重复行，你可以使用 `duplicated()` 方法并结合 Pandas 的 `布尔索引`。`duplicated()` 方法有一个参数 `keep`，你可以调整它来指定标记哪些重复项：keep="first"（默认值）：将除第一次出现外的所有重复项标记为 True。
keep="last"：将除最后一次出现外的所有重复项标记为 True。
keep=False：将所有重复项标记为 True。

这里我们想列出除第一次出现外的所有重复项：

```
In[#]:

duplicates = invoice[invoice.duplicated()] # keep="first" (default)
print(duplicates)

Out[#]:

   Invoice Number  Date Item Number          Item Quantity \n204           103 2023-01-09      PI-006            Hat        3   
359           186 2023-01-17      PI-003          Jacket        1   
424           221 2023-01-19      PI-013        Notebook        2   
685           350 2023-02-01      PI-009        Keychain        1   
792           406 2023-02-06      PI-011  Stuffed Mascot        1   
907           463 2023-02-10      PI-011  Stuffed Mascot        1   
969           491 2023-02-12      PI-006            Hat        1   
1341          675 2023-03-01      PI-007    Baseball Cap        3   
1805          893 2023-03-20      PI-012            Pen        3   
1820          899 2023-03-20      PI-009        Keychain        1   

   Discount  Cost List Price Quantity in Stock Emp ID \n204     0.10 19.87      33.12                 15 EMP-003   
359     0.00 25.87      43.12                 44 EMP-007   
424     0.20 27.87      46.45                 17 EMP-008   
685     0.15 11.12      18.53                 49 EMP-001   
792     0.15  1.55       2.59                 22 EMP-001   
907     0.10  1.55       2.59                 22 EMP-004   
969     0.15 19.87      33.12                 15 EMP-003   
1341    0.20  4.21       7.02                 14 EMP-002   
1805    0.10 25.07      41.79                 32 EMP-002   
1820    0.15 11.12      18.53                 49 EMP-002   

   Name Start Date  Weekly Store ID Store Name \n204     Daniel Marquez 2023-02-08  1139    ST-003     North   
359       Carol Parker 2022-04-03  1175    ST-003     North   
424   Nathaniel Marquez 2022-09-07  1072    ST-004     South   
685    Bradley Marshall 2022-09-27  1084    ST-001      East   
792    Bradley Marshall 2022-09-27  1084    ST-001      East   
907  Elizabeth Rodriguez 2023-03-11  1144    ST-004     South   
969     Daniel Marquez 2023-02-08  1139    ST-003     North   
1341    Valerie Gibson 2022-04-09  1115    ST-002      West   
1805    Valerie Gibson 2022-04-09  1115    ST-002      West   
1820    Valerie Gibson 2022-04-09  1115    ST-002      West   

   Address
204  078 Cindy Shore, Los Angeles, CA 96017
359  078 Cindy Shore, Los Angeles, CA 96017
424  2320 Saunders Square Suite 940, Los Angeles, C...
685    98982 Adam Ports Suite 231, Los Angeles, CA 91696
792    98982 Adam Ports Suite 231, Los Angeles, CA 91696
907    2320 Saunders Square Suite 940, Los Angeles, C...
969        078 Cindy Shore, Los Angeles, CA 96017
1341    845 Lloyd Walk Apt. 693, Los Angeles, CA 91326
1805    845 Lloyd Walk Apt. 693, Los Angeles, CA 91326
1820    845 Lloyd Walk Apt. 693, Los Angeles, CA 91326
```

```
In[#]:

len(duplicates) # you may quickly check the number of duplicates

Out[#]:

10
```

在对数据集进行任何更改或从中生成有用信息之前，建议删除所有重复项。要删除 pandas DataFrame 中的重复行并仅保留唯一行，可以使用 `drop_duplicates()` 方法。默认情况下，此方法保留每个重复行的第一次出现，并删除后续的重复项。

```
In[#]:

# Remove duplicates, keeping the first occurrence
invoice = invoice.drop_duplicates()
len(invoice) # check the number of records after deletion of duplicates

Out[#]:

2016
```

### 1.6 讨论

在本章中，你学习了如何导入 Python 的 Pandas 库，并使用 `read_excel()` 函数将 Excel 工作表加载到 Pandas DataFrame 中。练习向你介绍了 Pandas 强大的函数，用于识别唯一值、重复项和缺失数据。你可能已经注意到，与 Excel 相对迂回的方法相比，Pandas 提供了一种更高效、更直接的数据探索和清理方法。这种效率源于 Pandas 对缺失或不完整数据的自动化处理，这大大简化了业务用户清理和预处理其数据集的过程。

### 1.7 练习

校园书店还经营一家咖啡店，其交易记录保存在一个单独的数据集中。文件“Exercise-Ch01.xlsx”包含咖啡店的购买记录。使用本章涵盖的概念，以“Exercise-Ch01.xlsx”作为你的数据集完成以下练习：

- **E1：** 此数据集中有多少个唯一的产品项目？
- **E2：** 此数据集中有多少个唯一的供应商？
- **E3：** 购买交易的总数是多少？是否有任何缺失值或零值？
- **E4：** 是否有任何重复记录？

# 第 2 章
基本计算

数据分析远不止计算；它包括提出正确问题、探索数据以及根据分析结果有效讲述故事等关键步骤。然而，如果没有健全的计算实践，分析可能会产生有限甚至误导性的见解。例如，考虑一位希望了解客户延迟付款影响的企业主。为了评估付款延迟的严重性，必须计算自约定付款截止日期以来经过的天数。一旦准确计算出延迟付款的“账龄”，企业主就可以利用这些信息做出明智的决策，例如对逾期付款采取后续行动，或调整经常延迟付款客户的信用条款。

## 2.1 计算的基本概念

在不同业务场景中进行有效计算取决于几个关键属性：

1.  正确性：
    正确性是任何分析计算的基础，确保结果准确可靠。这确保了计算结果在数学上是准确的，并且符合特定领域的要求。数学正确性验证所有公式，从简单表达式到复杂的迭代和条件语句，都是无误的。另一方面，领域特定的正确性确保这些公式在给定的上下文中有意义，例如遵循特定的会计方法来计算折旧。这种双层正确性方法至关重要，因为它可以防止产生可能对决策过程产生不利影响的误导性或错误结论。

2.  效率：
    计算中的效率涉及在保持正确性的同时优化资源。高效的计算识别出能最大限度减少计算资源和时间使用的解决方案。在数据量可能非常庞大的大规模数据分析中，这一方面尤为重要。高效的计算不仅加快了处理速度，而且可以显著降低运营成本。挑战在于平衡正确性和效率，特别是在处理复杂数据集或算法时，以确保最节省资源的方法不会损害结果的准确性。

3.  可扩展性：
    这指的是计算适应和扩展的能力，从而促进进一步分析以提供更深入的见解。在客户付款延迟的背景下，可扩展性可能允许分析师根据账龄进一步分类付款，从而增强更高级的分析，以了解客户的付款行为、信誉和风险细分。

这些计算属性共同确保分析不仅准确且资源高效，而且能够适应不断变化的业务需求，并能够推动对数据的更深入见解。这些特性也提醒我们数据分析的多面性。它们将计算从纯粹的机械任务提升到包含更广泛的、面向过程的视角。

## 2.2 计算——从基础到复杂

计算的复杂性因场景而异。对于日常交易中通过将商品价格乘以订单数量来计算总成本等简单任务，一个简单且清晰的公式就足够了。然而，对于更复杂的任务，比如汇总数千笔交易（每笔交易包含多个项目）的总金额，计算设计会变得更加复杂，因为这是一个经典的聚合问题。尽管分析的复杂性范围广泛，从基础公式到复杂的基于深度神经网络（DNN）的算法，但计算的基本原理仍然植根于数学。关键的区别在于解决问题所需的计算架构。幸运的是，大多数业务分析场景并不需要DNN模型那样的计算复杂性。你将从本书中学到的内容将使你能够有效地处理大多数业务分析场景。在本章中，我们将专注于只需要少量公式的简单计算场景。后续章节将探讨解决高级分析问题所需的更复杂的计算设计。

## 2.3 使用书店数据集进行基础计算

在本章中，我们将使用“Bookstore-Ch02.xlsx”文件进行演示。在深入基础计算之前，请确保你熟悉“**Invoice**”工作表——这是一个经过清理的版本，已从“**Invoice_raw**”工作表中移除了重复的交易（如前一章所述）。强烈建议你复习**第1章**以了解“**Invoice**”工作表的数据结构。我们将使用这个精炼的数据集来展示如何使用Excel和Python进行基础计算，重点关注以下示例：

- **Q1：** 折扣前和折扣后的扩展额（价格与数量的乘积）是多少？
- **Q2：** 计算每个销售项目的利润（定义为利润 = (销售价格 – 成本) * 数量）。
- **Q3：** 如果由于CPI调整，我们将标价上调5%，计算新的利润。

## 2.4 EXCEL

Excel以其“所见即所得”的功能而闻名，这对于处理像上面提到的三个问题这样的简单计算特别有用。

### Q1：折扣前和折扣后的扩展额（价格与数量的乘积）是多少？

- **折扣前的扩展额**
  要计算折扣前的扩展额，你可以按照以下步骤插入新列并创建必要的公式：

1. **插入新列：**
   - 右键单击**List Price**列的列标题以调出上下文菜单。
   - 从菜单中选择“插入”，在List Price列右侧添加一个空白列。

![](img/3b5ae3913594851f876e289e0b3b5e2a_58_0.png)

2. **标记新列：**
   - 在新列中，在顶部单元格I1中输入标签“**Extension - No Discount**”。

![](img/3b5ae3913594851f876e289e0b3b5e2a_58_1.png)

3. **创建公式：**
   - 单击单元格I2以开始输入公式。
   - 输入“=”以开始公式。
   - 单击单元格H2以在公式中引用List Price。
   - 输入“*”以添加乘法运算符。
   - 单击单元格E2以引用**Quantity**。
   - 你在单元格I2中完成的公式应如下所示：“=H2*E2”

| E | F | G | H | I |
|---|---|---|---|---|
| Quantity | Discount | Cost | List Price | Extension - No Discount |
| 3 | 0 | 25.87 | 43.12 | =H2*E2 |

- 按“Enter”，此公式将计算**List Price**和**Quantity**的乘积。

| E | F | G | H | I |
|---|---|---|---|---|
| Quantity | Discount | Cost | List Price | Extension - No Discount |
| 3 | 0 | 25.87 | 43.12 | 129.36 |
| 3 | 0.15 | 25.07 | 41.79 | |

4. **向下填充公式：**
   现在我们希望将第一行的公式填充到所有其他行。在Excel中处理数千行时，高效地将公式向下填充到整个列对于节省时间和最小化潜在错误至关重要。在所有不同的方法中，我们强烈建议你“双击填充柄”：
   - 将单元格指针定位在单元格I2（第一个公式）的右下角（看起来像一个绿色的小点），直到指针变成一个小的黑色十字（这就是填充柄）。

| E | F | G | H | I |
|---|---|---|---|---|
| Quantity | Discount | Cost | List Price | Extension - No Discount |
| 3 | 0 | 25.87 | 43.12 | 129.36 |
| 3 | 0.15 | 25.07 | 41.79 | |

   - 双击填充柄。Excel将自动将公式向下复制到列中最后一个相邻的有数据的行。此方法假设其旁边列中有数据，这定义了停止的位置。

![](img/3b5ae3913594851f876e289e0b3b5e2a_60_0.png)

- **折扣后的扩展额**
  要计算折扣后的扩展额，你可以使用类似的过程添加一个新列J，标签为**Extension - Discounted**，并稍微修改公式。你在单元格J2中完成的公式应为：“=H2*E2*(1-F2)”以考虑提供的折扣：

![](img/3b5ae3913594851f876e289e0b3b5e2a_60_1.png)

修改后的公式允许你计算每个项目的折扣后扩展额。然后，你可以将两列的前几行并排进行视觉比较，以查看折扣的效果：

![](img/3b5ae3913594851f876e289e0b3b5e2a_60_2.png)

#### Q2：计算每个销售项目的利润。

要计算利润（定义为利润 = (销售价格 – 成本) * 数量），我们将添加一个额外的列：“Cost”，因为利润由销售价格（定义为折扣价）和成本之间的差额决定。考虑到这一点，你可以按照类似的过程添加一个新列K，标签为“Margin”，并根据利润的定义创建公式。我们将此留给你作为练习。你在单元格K2中完成的公式应为：“=(H2*(1-F2)-G2)*E2”以考虑折扣价或销售价格，如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_61_0.png)

注意：为了准确地制定利润计算公式，请确保你正确管理括号以反映适当的运算顺序。请根据下面提供的截图验证你的计算结果的前几行：

![](img/3b5ae3913594851f876e289e0b3b5e2a_61_1.png)

### Q3：如果由于CPI调整，我们将标价上调5%，计算新的利润。

我们的目标是确定如果将所有项目的标价提高5%，利润会受到怎样的影响。为了解决这个问题，创建一个新列并为每一行填充5%的值是低效的，因为没有必要重复一个常数值数千次。每一行应该存储可能在数据集中变化的数据值。如果我们有一个常量需要引用，重复常量值一千次绝对不是一个好主意。相反，我们需要一个更好的解决方案将常量添加到我们的公式中。

最直接的方法是直接将List Price提高5%，例如H2*(1+5%)。也就是说，将数值添加到公式中。然而，这种方法在可扩展性方面存在局限性，这是我们之前讨论过的一个关键属性。将5%“硬编码”直接放入公式中的问题是，如果你将来决定测试不同的增长率，如8%、10%或其他百分比，更新起来会很麻烦。

- **绝对引用**
  一个更好的策略是使用对包含常量值的单元格的“绝对引用”。这种方法允许在每次百分比变化时轻松调整，而无需广泛修改公式。在我们在Q3中实现“绝对引用”之前，让我们讨论一下Excel的不同引用方法。

> ### 补充说明 – EXCEL的引用方法

Excel在创建公式时提供两种主要的单元格引用类型：**相对引用**和**绝对引用**。理解这两者之间的区别对于有效的公式构建和在电子表格中动态管理数据至关重要。

#### 相对引用

Excel中的相对引用是在公式中使用单元格地址时的默认行为。这意味着当公式被复制并粘贴到另一个单元格时，引用会相对于公式的位置而改变。例如，如果你在单元格A1中有一个公式=B1+C1，并将此公式复制到A2，它将自动调整为=B2+C2。这种调整发生是因为Excel根据公式的新位置移动引用，这使得它在将相同操作应用于多行或多列时非常有用。

#### 绝对引用

在 Excel 中，通过在单元格引用的列标和/或行号前放置美元符号（$）来创建绝对引用。这会告诉 Excel 无论公式被移动或复制到何处，都保持该引用不变。例如，如果在单元格 A1 中输入 `=$B$1+C1` 并将其复制到 A2，公式将变为 `=$B$1+C2`。这里，B1 是绝对引用，在公式被向下复制时不会改变，而 C1 是相对引用，会调整为 C2。

#### 混合引用

除了纯粹的相对或绝对引用，Excel 还允许混合引用，即行或列中有一个保持固定。例如，`=B$1+C1` 确保当公式水平移动时，列 B 可能会改变，但行 1 保持固定。相反，`=$B1+C1` 将保持列 B 不变，但允许行号在公式被垂直复制时改变。

#### 提示：F4 键

实际上，你可能会发现使用 F4 键切换引用方法非常方便。F4 键是一个强大的快捷键，允许你在编辑公式时快速切换不同的单元格引用方法。这有助于你轻松地在相对、绝对和混合引用之间切换，而无需手动输入美元符号。

#### 使用场景

-   **相对引用** 适用于需要对多个数据点应用一致操作的场景。例如，计算每行所列不同项目的总成本。
-   **绝对引用** 在你需要引用特定、不变的单元格时至关重要，例如需要在工作表的各种计算中使用的税率或单位换算系数。
-   **混合引用** 在你需要混合行为时发挥作用，即保持公式的某些部分不变，同时允许其他部分调整。这在预算表或税率表中很有用，其中某些参数根据一个维度（行或列）变化，但在另一个维度上保持不变。

正确理解和应用这些引用类型可以显著提高你在 Excel 中的效率，使你能够创建更动态和稳健的电子表格。

现在，根据上面的补充说明，你可以按照以下步骤将绝对引用添加到公式中：

-   插入一个新列 L，标签为“边际 – 假设分析”。
-   将单元格指针移动到列 U，并输入“加价”作为 CPI 调整率的标签
-   在单元格 U2 中输入 5% 或 0.05，如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_64_0.png)

根据标价、折扣、加价和数量之间的数学关系制定公式。当引用单元格 U2 中的加价率时，使用 F4 键将引用切换为绝对格式：`$U$2`。最终公式应为：“`=(H2*(1-F2)*(1+$U$2)-G2)*E2`”，如下图所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_64_1.png)

-   双击填充柄，用公式填充列 L。
-   根据下面提供的截图，验证你的假设分析的前几行：

![](img/3b5ae3913594851f876e289e0b3b5e2a_64_2.png)

> **旁注 – 列宽调整：**
>
> 有时，单元格可能包含超出当前列宽的值，导致列之间重叠或井号符号（#）遮盖单元格内容等视觉混淆。在这些情况下，调整列宽以容纳较长的数据是标准做法。你可以将单元格指针移动到要调整的两列之间的列标题边界上。光标将变为列调整大小图标，看起来像一个带有左右箭头的垂直条。然后单击并向右拖动边界以增加左列的宽度，或向左拖动以减小宽度。或者，你可以双击列边界（调整大小图标），Excel 将自动调整宽度以适应该列中最长的条目。

##### Excel 的命名范围 – “定义名称”功能

在 Excel 中，使用绝对引用可确保单元格引用保持不变（或锁定），无论公式在工作表中的哪个位置被移动或复制。然而，其冗余的前缀 `$` 可能会导致可读性和维护问题，尤其是当公式或数据集变得更大、更复杂时。此外，绝对引用的概念特定于像 Excel 这样的电子表格软件，并不普遍适用于其他应用程序和编程语言。

Excel 的“定义名称”允许用户创建一个易于理解的名称，该名称引用一个单元格、单元格区域、公式或常量值。然后，这些名称可以在公式中使用。它增强了公式的可读性和可管理性。例如，使用 `=SUM(QuantitySold)` 比 `= SUM($E$2:$E$2017)` 更清晰。这里 `QuantitySold` 是一个假设的从 E2 到 E2017 的已定义区域。

要使用“定义名称”功能，首先将单元格指针定位到包含 5% 加价率的单元格 U2。接下来，单击屏幕顶部的“公式”选项卡。从“公式”功能区中，找到“定义名称”的下拉菜单，并选择“定义名称”，如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_65_0.png)

在出现的弹出窗口中，首先在“名称”框中输入变量名“markup”。接下来，展开“范围”下拉菜单，如果你希望将“markup”的使用限制在当前工作表内，请选择“Invoice”。此步骤是可选的；如果你希望“markup”成为可在不同工作表中访问的全局变量，请保持范围不变。在“备注”框中，你可以添加关于该变量的任何注释以备将来参考。最后，确保“引用位置”框正确指向单元格 U2。一旦所有内容都验证无误，单击“确定”以完成新变量“markup”的创建：

![](img/3b5ae3913594851f876e289e0b3b5e2a_66_0.png)

现在，添加一个新列 M 并将其标记为“边际 - 使用已定义变量的假设分析”。接下来，将光标放在单元格 M2 中，为边际构建一个新公式。这次，引用新定义的变量“markup”，而不是使用绝对引用。在编辑栏中开始输入“m”代表“markup”。Excel 的智能自动填充功能将显示一个变量和函数列表。从该列表中选择“markup”以将其纳入你的公式，而无需手动输入，如下图所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_66_1.png)

用第一个公式填充整列后，你会很快注意到结果与使用绝对引用获得的结果相同。

在 Excel 中使用“命名范围”功能具有许多好处，可以增强电子表格的功能性和可管理性。具体来说，此功能可以：1）提高公式的可读性和可理解性，2）简化公式创建，3）提高公式准确性，4）使维护和更新更容易，5）更高效地跟踪和导航公式，6）支持高级 Excel 功能，如宏和 VBA。更重要的是，Excel 中的这些已定义名称类似于编程中的变量。它们提供了一种更灵活的方式来用有意义的名称标记数据或计算，减少错误并提高代码可读性。

##### 旁注 – 名称管理器

随着你处理的 Excel 项目越来越复杂，管理多个已定义名称变得至关重要。Excel 的名称管理器是一个必不可少的工具，旨在帮助你高效地监督工作簿中定义的所有变量。

名称管理器是 Excel 中的一项功能，允许你查看、编辑、删除和创建在工作簿中使用的新名称。这些名称可以引用单个单元格、单元格区域、公式或常量，用于使公式创建更简单、更易读。

你可以从 Excel 的“公式”选项卡访问名称管理器。单击“公式”选项卡，然后单击功能区中的“名称管理器”。将打开一个对话框，显示工作簿中当前定义的所有名称。例如，我们刚刚定义的“markup”变量可以在名称管理器中找到：

![](img/3b5ae3913594851f876e289e0b3b5e2a_67_0.png)

注意：你可能会观察到“markup”的引用从单元格U2转移到了单元格V2。这是因为我们在定义“markup”之后插入了新的列M。Excel能智能识别此类位置变化，并自动相应地调整引用。这种针对位置偏移的自动调整同样适用于相对引用和绝对引用，当你在公式已建立后添加或移动被引用的列或行时。

使用名称管理器有助于保持管理名称的有序方法，尤其是在大型或复杂的电子表格中。它确保名称使用一致，并且可以集中更新或更正，从而减少错误并提高Excel项目的清晰度。

## 2.5 PYTHON

请参考Jupyter笔记本文件“Bookstore-Ch02.ipynb”获取代码，或查看“Bookstore-Ch02.html”文件以查看所有代码的输出。

### 2.5.1 编程的基本概念

正如其标题所示，编程是关于如何“编程”你的任务并让计算机执行程序。也就是说，首先需要弄清楚你想要完成什么。这些任务可能像算术计算一样简单，也可能像开发用于预测未来股价的机器学习模型一样复杂。无论复杂程度如何，每个任务都有相同的基本要素：`input`（输入）、`process`（处理）和`output`（输出）。

例如，如果你计划开发Python程序，根据存储在结构化Excel工作簿中的日记账分录数据自动生成财务报表（如利润表和资产负债表）。在这个场景中，显然`input`数据是包含结构化交易日记账数据的Excel工作簿。`output`是利润表和资产负债表的标准构成（作为商科学生，你应该在会计入门课程中学过这个过程）。最关键的部分是`process`，即为了财务报告目的而汇总分录。挑战在于如何将过程（会计规则）准确无误地转换为Python代码（Python规则）。

为了达到这个目标，你需要学习完成分析任务的Python方式。如果这是你的第一门编程课，请记住`Python way`（Python方式），就像其他编程语言一样，是建立在`coding conventions`（编码约定）之上的。也就是说，Python要求你使用类似英语的语句与它沟通。它不像你过去可能更熟悉的Excel中那些非代码的下拉菜单。

### 2.5.2 既然我们已经有了Excel，为什么还要学习Python？

你可能将过渡到Python视为进入一个充满挑战的新领域，那么既然你已经熟悉Excel，为什么还要费心学习Python呢？

首先，Python可以执行远超Excel能力范围的任务。虽然Excel用户友好的界面对于众多任务非常有效，但它有其局限性。例如，Excel难以处理非结构化数据，如社交媒体帖子、评论和其他网络内容。它也无法处理复杂的机器学习算法。Python是一种图灵完备的语言，能够执行你可能需要的任何计算。事实上，大多数最先进的大型语言模型（如GPT模型）和其他生成式AI模型都是基于Python构建的。

其次，Python比Excel更适合处理非常大的数据集。Excel有行数限制（每个工作表1,048,576行），并且在处理大文件时可能会变得迟缓。Python凭借Pandas和NumPy等库，可以高效地处理数百万行数据，进行复杂的数据分析和机器学习，而没有性能限制。另一方面，Excel的“所见即所得”（WYSIWYG）方法，即你对数据集所做的任何更改都会立即可见，这对于小数据集可能很有用。然而，对于较大的数据集，它会变得难以应对。

第三，Python的广泛使用和著名的社区支持使其成为许多领域中一项宝贵的技能。Python是开源的，这意味着它可以免费使用，即使用于商业应用。这在成本敏感的环境中可能比授权软件具有显著优势。开源也意味着Python由全球开发者社区持续改进，确保该语言及其库处于技术和安全实践的前沿。事实上，Python库的广度极大地扩展了你可以完成的任务范围，而无需从头开始。截至2025年中期，Python的标准库包含超过220个模块，提供广泛的功能和数据类型。除此之外，通过Python包索引（PyPI）（来源：维基百科）还有超过614,000个第三方库可供使用。这些库，例如我们将在本书中大量使用的开源Pandas，提供了强大的数据结构和工具，用于快速、高效的数据分析。使用Python的包管理器pip安装这些库非常简单，增强了Python在各种任务中的实用性和效率。

最后，Python拥有简单、类似英语的语法，对初学者特别友好。与C和Java等其他流行的编程语言相比，Python更容易上手，尤其是对于有商科背景的学生。这种易用性是许多经验丰富的程序员向新手推荐Python的原因。

总之，虽然Excel是许多小型商业应用的强大工具，但Python开辟了更广泛的的可能性，使其成为那些希望扩展分析和技术专长的人的关键技能。Python的受欢迎程度持续飙升，使其成为如果你想精通单一编程语言时的首选。

### 2.5.3 在Python中使用变量

Python定义变量的方法相当灵活。无需事先用特定数据类型声明变量，并且变量可以在初始赋值后动态切换类型。这种改变变量数据类型的灵活性在某种程度上类似于Excel处理命名单元格中值的方式，适应放入的任何内容。为了更好地理解，让我们在深入探讨书店问题之前，先看几个基本示例：

```
In[#]:

x = 5 # x is an integer (int)
print("x =", x)
x = "Carlos Santana" # now x is a string (str)
print("x Now is:",x)

Out[#]:

x = 5
x Now is: Carlos Santana
```

-   Python注释

正如你在前面的示例中观察到的，Python中的注释用于阐明代码。它们以井号（#）开头，并持续到行尾。注释可以放在行首或可执行代码之后。以下是如何使用它们：

```
In[#]:

# This is a comment
print("Hello, World!")  # This is also a comment

Out[#]:
Hello, World!
```

-   Python的print()

Python的print()函数可以在单个语句中无缝处理各种数据类型，无需类型转换。此外，它支持多种字符串格式化技术和占位符的使用，这将在后续章节中更详细地讨论。以下是一个基本示例，演示如何连接不同类型的变量：

```
In[#]:

name = "John"
weight = 70.8
print("My name is " + name + " and my weight is " + str(weight)) # no formatting print

Out[#]:
My name is John and my weight is 70.8
```

你可以通过用逗号分隔每个变量，在一行中同时为多个变量赋值：

```
In[#]:

x, y, z = "Aerosmith", "Boston", "Chicago"
print(x, y, z) # To print all three variables at once

Out[#]:
Aerosmith Boston Chicago
```

你可以选择使用`chained assignment`（链式赋值）一次为多个变量赋予相同的值。这种方法简化了变量初始化，可以使你的代码更清晰、更简洁：

In[#]:
Greatest_Band = Best_In_England = Love_Forever = "Beatles"
print(Greatest_Band, Best_In_England, Love_Forever)
Out[#]:
Beatles Beatles Beatles

#### • Python的命名规范

Python变量的命名规范非常简单：1) 只能包含字母数字字符和下划线（A-z, 0-9, 和 _），2) 不能以数字开头，3) 区分大小写（great、Great和GREAT代表三个不同的变量）。

### 2.5.4 基本数据类型

变量可以存储不同类型的数据。不同的数据类型可以进行不同的操作。与其他编程语言一样，Python支持许多内置数据类型。对于商业用户，你至少应该学习一些常用类型。我们将Python的基本（或原子）数据类型定义为存储在单个变量中的简单值。例如，你可以将一个整数如5，或一个小数如3.14，或一个字符串如“Python”，甚至一个逻辑值如True或False存储到一个变量中：

- 数值类型：`int`（整数），`float`（小数）
- 布尔类型：`bool`（布尔逻辑值：True/False）
- 字符串类型：`str`（字符串）

在本章中，我们将专注于数值数据类型，并计划在后续章节中探讨其他类型。

#### • 数值类型

Python支持多种算术运算来处理数值数据。让我们回顾一下这些基本的Python算术运算符：

| 运算符 | 名称 | 示例 |
| --- | --- | --- |
| + | 加法 | X+Y |
| - | 减法 | X-Y |
| * | 乘法 | X*Y |
| / | 除法 | X/Y |
| % | 取模 | X%Y |
| ** | 幂运算 | X**Y |
| // | 整除 | X//Y |

在导论章节中，我们使用Python作为计算器来探索一些基本的算术运算。现在，让我们通过将这些算术运算与变量使用相结合来加深理解：

```
In[#]:

x1 = 5
x2 = 6
y = x1 - x2 # 将 (x1-x2) 赋值给 y
print(x1, "-", x2, "=", y) # print() 可以将 x1, x2 和 y 与字符串连接起来

Out[#]:
5 - 6 = -1
```

你也可以通过使用类型转换函数如 `int()`、`float()` 和 `str()` 来指定变量的数据类型。这些函数分别将值转换为整数、浮点数和字符串数据类型：

```
In[#]:

x1 = float(1)    # x 将为 1.0
x2 = float(2.1)  # y 将为 2.1
x3 = float("3")  # z 将为 3.0
x4 = int(4.2)    # w 将为 4
x5 = str(3)
print(x1,x2,x3,x4,x5)

Out[#]:
1.0 2.1 3.0 4 3
```

### 2.5.5 复合赋值运算符

与许多编程语言一样，Python包含了`复合赋值`运算符，通过将算术运算与赋值结合起来简化代码。你可以使用复合赋值语法 `a += b` 来代替编写 `a = a + b`，这简化并缩短了代码。这个概念最初在C编程语言中引入，现在已被包括C、Java、C#和Python在内的多种流行语言广泛采用。理解这些运算符至关重要，因为它们被频繁使用，并能显著提高代码效率。下表总结了Python中所有可用的复合赋值运算符。

68 ■ Python for Excel 用户

| 复合赋值运算符 | 描述 |
|---|---|
| += | a+=b 表示 a=a+b（将 a+b 赋值给 a） |
| -= | a-=b 表示 a=a-b（将 a-b 赋值给 a） |
| *= | a*=b 表示 a=a*b（将 a*b 赋值给 a） |
| /= | a/=b 表示 a=a/b（将 a/b 赋值给 a） |
| %= | a%=b 表示 a=a%b（将 a%b 赋值给 a） |
| **= | a**=b 表示 a=a**b（将 a**b 赋值给 a） |
| //= | a//=b 表示 a=a//b（将 a//b 赋值给 a） |

```
In[#]:

a=0
b=10
a+=b
print(a)

Out[#]:

10
```

在上面的例子中，复合赋值 `a += b` 被用作表达式 `a = a + b` 的简写。这就是为什么在操作之后，`a` 的值变成了10。这种简化不仅使代码更清晰，而且在包括Python在内的许多编程语言中执行速度也稍快一些。

### 2.5.6 数据导入

正如我们在第1章中讨论的，Pandas使用 `pd.read_excel()` 方法方便地导入Excel工作表，该方法需要文件路径作为输入。加载数据后，我们将其存储在一个名为“invoice”的DataFrame中。为了确认所有行都已成功导入，我们显示DataFrame的最后五行。这是快速验证数据是否已正确加载到Pandas中的实用方法。

```
In[#]:

import pandas as pd

filepath = "/Users/chi2019/Desktop/Book/Excel Files/Bookstore-Ch02.xlsx" # 根据你的文件位置更改路径

# 对于Windows用户，添加前缀 r：
# filepath = r"C:\Users\chou4291\Desktop\Book\Bookstore-Ch02.xlsx"
```

```
In[#]:
invoice = pd.read_excel(filepath, sheet_name = "Invoice", header = 0,
usecols = "A:P", nrows = 2016)
print(invoice.tail(5)) # 显示 invoice DataFrame 的最后五行
Out[#]:
Invoice Number Date Item Number Item Quantity Discount \n2011 998 2023-03-31 PI-007 Baseball Cap 1 0.0
2012 999 2023-03-31 PI-004 Scarf 3 0.2
2013 999 2023-03-31 PI-008 Mug 1 0.0
2014 1000 2023-03-31 PI-005 Gloves 1 0.1
2015 1000 2023-03-31 PI-016 Handbag 2 0.0
Cost List Price Quantity in Stock Emp ID Name \n2011 4.21 7.02 14 EMP-008 Nathaniel Marquez
2012 6.79 11.32 39 EMP-007 Carol Parker
2013 27.29 45.48 38 EMP-007 Carol Parker
2014 13.32 22.20 17 EMP-001 Bradley Marshall
2015 10.75 17.91 16 EMP-001 Bradley Marshall
Start Date Weekly Payment Store ID Store Name \n2011 2022-09-07 1072 ST-004 South
2012 2022-04-03 1175 ST-003 North
2013 2022-04-03 1175 ST-003 North
2014 2022-09-27 1084 ST-001 East
2015 2022-09-27 1084 ST-001 East
Address
2011 2320 Saunders Square Suite 940, Los Angeles, C...
2012 078 Cindy Shore, Los Angeles, CA 96017
2013 078 Cindy Shore, Los Angeles, CA 96017
2014 98982 Adam Ports Suite 231, Los Angeles, CA 91696
2015 98982 Adam Ports Suite 231, Los Angeles, CA 91696
```

关于 `read_excel()` 方法中参数 `sheet_name`、`header`、`usecols` 和 `nrows` 的详细解释和用法，请参考第1章。

### 2.5.7 基本计算练习

**Q1：折扣前后的扩展额（价格与数量的乘积）是多少？**
从第1章中，我们了解到在Pandas中，你可以使用方括号加列标签来访问列数据，例如 `invoice["Quantity"]`。要引入一个由现有列计算得出的新列（例如“Extension - No Discount”），你可以使用以下方法：

70 ■ Python for Excel 用户

```
invoice["Extension - No Discount"] = invoice["Quantity"] *
invoice["List Price"]
```

在这个公式中，左侧的 `invoice["Extension - No Discount"]` 指定了一个新列，因为它之前不存在于DataFrame中。在右侧，该公式利用了Pandas的逐元素操作能力，将两个现有列的内容相乘，并将结果赋给新创建的列。需要注意的是，方程右侧只能引用现有列。现在，让我们实践一下：

```
In[#]:

invoice["Extension - No Discount"] = invoice["Quantity"] *
invoice["List Price"]
print(invoice.head(5)) # 显示前五行以进行验证

Out[#]:

   Invoice  Date Item Number          Item  Quantity  Discount \n   Number
0        1  2023-01-01      PI-003        Jacket         3      0.00
1        1  2023-01-01      PI-012            Pen         3      0.15
2        2  2023-01-01      PI-012            Pen         3      0.10
3        3  2023-01-01      PI-011  Stuffed Mascot         1      0.15
4        3  2023-01-01      PI-007    Baseball Cap         3      0.15

   Cost  List Price  Quantity in  Emp ID              Name  Start
                       Stock                          Date
0  25.87       43.12           44  EMP-003  Daniel Marquez  2023-02-08
1  25.07       41.79           32  EMP-003  Daniel Marquez  2023-02-08
2  25.07       41.79           32  EMP-006    Kristin Lee  2022-01-05
3   1.55        2.59           22  EMP-002  Valerie Gibson  2022-04-09
4   4.21        7.02           14  EMP-002  Valerie Gibson  2022-04-09

   Weekly Payment Store ID Store Name  \n0            1139   ST-003      North
1            1139   ST-003      North
2            1013   ST-002       West
3            1115   ST-002       West
4            1115   ST-002       West

   Address  Extension - No Discount
0  078 Cindy Shore, Los Angeles, CA 96017                  129.36
1  078 Cindy Shore, Los Angeles, CA 96017                  125.37
2  845 Lloyd Walk Apt. 693, Los Angeles, CA 91326          125.37
3  845 Lloyd Walk Apt. 693, Los Angeles, CA 91326            2.59
4  845 Lloyd Walk Apt. 693, Los Angeles, CA 91326           21.06
```

从输出中可以明显看出，新的“Extension - No Discount”列已成功添加为DataFrame的最后一列。

#### • 列的顺序

默认情况下，Pandas 中的新列会追加到末尾。然而，如果列的顺序对你的数据呈现或分析很重要，你可以使用以下高级技巧将新添加的列重新定位到所需位置：

```python
In[#]:
cols = invoice.columns.tolist()
type(cols)

Out[#]:
list

In[#]:
c = cols.pop()
cols

Out[#]:
["Invoice Number",
"Date",
"Item Number",
"Item",
"Quantity",
"Discount",
"Cost",
"List Price",
"Quantity in Stock",
"Emp ID",
"Name",
"Start Date",
"Weekly Payment",
"Store ID",
"Store Name",
"Address"]

In[#]:
cols.insert(8, c)
cols

Out[#]:
["Invoice Number",
"Date",
"Item Number",
"Item",
"Quantity",
"Discount",
"Cost",
"List Price",
"Extension - No Discount",
"Quantity in Stock",
"Emp ID",
"Name",
"Start Date",
"Weekly Payment",
"Store ID",
"Store Name",
"Address"]
```

```python
In[#]:
# The code snippet below involves advanced techniques and is
# therefore optional.
columns = invoice.columns.tolist()  # Get a list of all column names

# Move the last column to the desired position. In this case, the
# intended position is at index 8
middle_index = 8
columns.insert(middle_index, columns.pop())  # pop() removes and
# returns the last item

# Assign the re-ordered columns back to a copy of invoice to keep the
# original DataFrame clean
invoice_copy = invoice[columns] # The invoice_copy has the
# desired order
print(invoice_copy.head(5))

Out [#]:
```

| Invoice Number | Date | Item Number | Item | Quantity | Discount | Cost | List Price | Extension - No Discount | Quantity in Stock | Emp ID | Name | Start Date | Weekly Payment | Store ID | Store Name | Address |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 2023-01-01 | PI-003 | Jacket | 3 | 0.00 | 25.87 | 43.12 | 129.36 | 44 | EMP-003 | Daniel Marquez | 2023-02-08 | 1139 | ST-003 | North | 078 Cindy Shore, Los Angeles, CA 96017 |
| 1 | 1 | 2023-01-01 | PI-012 | Pen | 3 | 0.15 | 25.07 | 41.79 | 125.37 | 32 | EMP-003 | Daniel Marquez | 2023-02-08 | 1139 | ST-003 | North | 078 Cindy Shore, Los Angeles, CA 96017 |
| 2 | 2 | 2023-01-01 | PI-012 | Pen | 3 | 0.10 | 25.07 | 41.79 | 125.37 | 32 | EMP-006 | Kristin Lee | 2022-01-05 | 1013 | ST-002 | West | 845 Lloyd Walk Apt. 693, Los Angeles, CA 91326 |
| 3 | 3 | 2023-01-01 | PI-011 | Stuffed Mascot | 1 | 0.15 | 1.55 | 2.59 | 2.59 | 22 | EMP-002 | Valerie Gibson | 2022-04-09 | 1115 | ST-002 | West | 845 Lloyd Walk Apt. 693, Los Angeles, CA 91326 |
| 4 | 3 | 2023-01-01 | PI-007 | Baseball Cap | 3 | 0.15 | 4.21 | 7.02 | 21.06 | 14 | EMP-002 | Valerie Gibson | 2022-04-09 | 1115 | ST-002 | West | 845 Lloyd Walk Apt. 693, Los Angeles, CA 91326 |

正如你可能注意到的，Pandas 的列聚合功能非常高效。它允许对整列（在概念上类似于数学中的向量）进行聚合，而无需显式的重复循环或额外的填充操作。

使用这种高效的模式，我们可以快速推导出“Extension - Discounted”列的公式：

```python
In[#]:
invoice["Extension - Discounted"] = invoice["Quantity"] *
invoice["List Price"] * (1 - invoice["Discount"])
print(invoice.head(5))

Out[#]:
```

| Invoice Number | Date | Item Number | Item | Quantity | Discount | Cost | List Price | Quantity in Stock | Emp ID | Name | Start Date | Weekly Payment | Store ID | Store Name | Address | Extension - No Discount | Extension - Discounted |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 2023-01-01 | PI-003 | Jacket | 3 | 0.00 | 25.87 | 43.12 | 44 | EMP-003 | Daniel Marquez | 2023-02-08 | 1139 | ST-003 | North | 078 Cindy Shore, Los Angeles, CA 96017 | 129.36 | 129.3600 |
| 1 | 1 | 2023-01-01 | PI-012 | Pen | 3 | 0.15 | 25.07 | 41.79 | 32 | EMP-003 | Daniel Marquez | 2023-02-08 | 1139 | ST-003 | North | 078 Cindy Shore, Los Angeles, CA 96017 | 125.37 | 106.5645 |
| 2 | 2 | 2023-01-01 | PI-012 | Pen | 3 | 0.10 | 25.07 | 41.79 | 32 | EMP-006 | Kristin Lee | 2022-01-05 | 1013 | ST-002 | West | 845 Lloyd Walk Apt. 693, Los Angeles, CA 91326 | 125.37 | 112.8330 |
| 3 | 3 | 2023-01-01 | PI-011 | Stuffed Mascot | 1 | 0.15 | 1.55 | 2.59 | 22 | EMP-002 | Valerie Gibson | 2022-04-09 | 1115 | ST-002 | West | 845 Lloyd Walk Apt. 693, Los Angeles, CA 91326 | 2.59 | 2.2015 |
| 4 | 3 | 2023-01-01 | PI-007 | Baseball Cap | 3 | 0.15 | 4.21 | 7.02 | 14 | EMP-002 | Valerie Gibson | 2022-04-09 | 1115 | ST-002 | West | 845 Lloyd Walk Apt. 693, Los Angeles, CA 91326 | 21.06 | 17.9010 |

#### Q2：计算每个销售项目的利润。

基于我们在 Q1 中介绍的内容，在 Pandas 中添加一个新的计算列非常简单。因此，我们可以快速建立利润（定义为 Margin = (Sale Price – Cost) * Quantity）的公式，如下所示：

```python
In[#]:
invoice["Margin"] = invoice["Quantity"] * (invoice["List Price"] * (1 - invoice["Discount"]) - invoice["Cost"])
print(invoice.head(5))

Out[#]:
```

| Invoice Number | Date | Item Number | Item | Quantity | Discount | Cost | List Price | Quantity in Stock | Emp ID | Name | Start Date | Weekly Payment | Store ID | Store Name | Address | Extension - No Discount | Extension - Discounted | Margin |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 2023-01-01 | PI-003 | Jacket | 3 | 0.00 | 25.87 | 43.12 | 44 | EMP-003 | Daniel Marquez | 2023-02-08 | 1139 | ST-003 | North | 078 Cindy Shore, Los Angeles, CA 96017 | 129.36 | 129.3600 | 51.7500 |
| 1 | 1 | 2023-01-01 | PI-012 | Pen | 3 | 0.15 | 25.07 | 41.79 | 32 | EMP-003 | Daniel Marquez | 2023-02-08 | 1139 | ST-003 | North | 078 Cindy Shore, Los Angeles, CA 96017 | 125.37 | 106.5645 | 31.3545 |
| 2 | 2 | 2023-01-01 | PI-012 | Pen | 3 | 0.10 | 25.07 | 41.79 | 32 | EMP-006 | Kristin Lee | 2022-01-05 | 1013 | ST-002 | West | 845 Lloyd Walk Apt. 693, Los Angeles, CA 91326 | 125.37 | 112.8330 | 37.6230 |
| 3 | 3 | 2023-01-01 | PI-011 | Stuffed Mascot | 1 | 0.15 | 1.55 | 2.59 | 22 | EMP-002 | Valerie Gibson | 2022-04-09 | 1115 | ST-002 | West | 845 Lloyd Walk Apt. 693, Los Angeles, CA 91326 | 2.59 | 2.2015 | 0.6515 |
| 4 | 3 | 2023-01-01 | PI-007 | Baseball Cap | 3 | 0.15 | 4.21 | 7.02 | 14 | EMP-002 | Valerie Gibson | 2022-04-09 | 1115 | ST-002 | West | 845 Lloyd Walk Apt. 693, Los Angeles, CA 91326 | 21.06 | 17.9010 | 5.2710 |

#### Q3：如果由于 CPI 调整，我们将标价提高 5%，计算新的利润。

如前所述，Python 对变量的灵活性非常有利。对于像 Q3 这样的“假设”分析，你只需定义一个加价率变量，然后将其纳入计算“假设”利润的公式中：

```python
In[#]:
markup = 0.05 # Note that Python does not support numbers in the
# percentage format. That's why we use decimal.
invoice["Margin - What-If analysis"] = invoice["Quantity"] *
(invoice["List Price"] * (1 + markup) * (1 - invoice["Discount"]) -
invoice["Cost"])
print(invoice.head(5))

Out[#]:
```

| Invoice Number | Date | Item Number | Item | Quantity | Discount | Cost | List Price | Quantity in Stock | Emp ID | Name | Start Date | Weekly Payment | Store ID | Store Name | Address | Extension - No Discount | Extension - Discounted | Margin | Margin - What-If analysis |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 2023-01-01 | PI-003 | Jacket | 3 | 0.00 | 25.87 | 43.12 | 44 | EMP-003 | Daniel Marquez | 2023-02-08 | 1139 | ST-003 | North | 078 Cindy Shore, Los Angeles, CA 96017 | 129.36 | 129.3600 | 51.7500 | 58.218000 |
| 1 | 1 | 2023-01-01 | PI-012 | Pen | 3 | 0.15 | 25.07 | 41.79 | 32 | EMP-003 | Daniel Marquez | 2023-02-08 | 1139 | ST-003 | North | 078 Cindy Shore, Los Angeles, CA 96017 | 125.37 | 106.5645 | 31.3545 | 36.682725 |
| 2 | 2 | 2023-01-01 | PI-012 | Pen | 3 | 0.10 | 25.07 | 41.79 | 32 | EMP-006 | Kristin Lee | 2022-01-05 | 1013 | ST-002 | West | 845 Lloyd Walk Apt. 693, Los Angeles, CA 91326 | 125.37 | 112.8330 | 37.6230 | 43.264650 |
| 3 | 3 | 2023-01-01 | PI-011 | Stuffed Mascot | 1 | 0.15 | 1.55 | 2.59 | 22 | EMP-002 | Valerie Gibson | 2022-04-09 | 1115 | ST-002 | West | 845 Lloyd Walk Apt. 693, Los Angeles, CA 91326 | 2.59 | 2.2015 | 0.6515 | 0.761575 |
| 4 | 3 | 2023-01-01 | PI-007 | Baseball Cap | 3 | 0.15 | 4.21 | 7.02 | 14 | EMP-002 | Valerie Gibson | 2022-04-09 | 1115 | ST-002 | West | 845 Lloyd Walk Apt. 693, Los Angeles, CA 91326 | 21.06 | 17.9010 | 5.2710 | 6.166050 |

### 2.6 讨论

- **编程语言中变量声明的优势**
  在本章中，你已经学习了如何使用Excel的绝对引用、“定义名称”功能以及Python的变量声明来在计算中持续引用数据。你可能已经注意到，使用变量来辅助计算更具优势。
  在编程中，变量用于存储数据值。程序中的变量可以被声明为表示特定的值或数据结构，并且可以在整个程序中被多次引用。与Excel的绝对引用和命名区域相比，编程中的变量更具动态性。它们可以持有不同的数据类型和结构，在程序执行过程中可以改变值，并且是控制程序流程和逻辑不可或缺的部分。
  此外，变量可以被重新赋值和广泛操作。它们对于处理编程中的复杂逻辑和数据处理任务至关重要。Excel中的命名区域与变量有一些相似之处，因为它们都作为数据引用的别名，但编程中的变量通常更强大，因为它们在数据操作和控制流中扮演着核心角色。

- **Pandas的列聚合**
  Pandas的列聚合功能提供了几个显著优势，使数据操作和分析更高效、更用户友好。以下是一些关键好处：
  1. **简化代码**
     列聚合允许将复杂操作用一行代码表达，减少了编写冗长复杂循环的需要。这使得代码更简洁、更易读。
  2. **效率和性能**
     Pandas利用向量化操作，这意味着计算是针对整个列一次性执行的，而不是遍历每个元素。这导致了更快的执行时间，尤其是在处理大型数据集时。
  3. **易用性**
     Pandas为常见的聚合任务提供了高级函数（例如，`sum()`、`mean()`、`max()`、`min()`，详见后续章节），使得应用这些操作变得简单直接，无需深厚的编程专业知识。

  总之，Pandas的列聚合功能是一个强大的特性，在效率、简洁性和灵活性方面提供了显著优势，使其成为Python数据分析中不可或缺的工具。

### 2.7 练习

使用本章涵盖的概念，以“Exercise-Ch02.xlsx”作为你的数据集完成以下练习。请注意，“Exercise-Ch02.xlsx”是“Exercise-Ch01.xlsx”的清理版本，其中已删除了上一章中介绍的重复交易。

- **E1：** 折扣前和折扣后的扩展额（单价与订购数量的乘积）是多少？
- **E2：** 如果我们根据E1中计算的扩展额（折扣后）对每个订单应用5%的配送费用，计算新的成本。

# 第3章

## 使用分组依据和数据透视表聚合数据

数据分析的一个基本方面，尤其是在表格数据集中，是掌握数据汇总，这对于生成可操作的洞察至关重要。人类通常不擅长处理大量详细、未分类的数据。通过对数据进行分组和聚合，我们减少了认知负荷，将复杂的数据集转化为更易于管理和理解的部分。因此，在一个包含分类和数值数据列的数据集中，根据分类列中的值分组结果对某些数值列运行聚合是非常常见的。例如，按地区或客户人口统计数据分析销售额，或计算其他统计指标，使企业能够从数据中提取多维洞察。以这种方式构建数据有助于识别在更详细的表示中可能被忽略的关系、模式和异常。

### 3.1 分组依据聚合的一般准则

分组依据聚合是数据分析中的一个强大工具，允许你根据共同特征汇总和分析数据子集。以下是一些有效使用分组依据聚合的一般准则：

1. **设定明确目标**
   理解你的分析目的。你是想进行比较、识别趋势还是发现效率低下？你的目标将指导你如何分组以及使用哪些聚合。

2. **识别关键变量**
   确定你将使用哪些分类变量来对数据进行分组。这些可以是诸如时间段（参考第9章）、地理位置、产品类别或客户细分等属性。

3. **选择适当的聚合**
   决定哪些聚合函数最适合从你正在分析的数据中生成所需的输出。常用函数包括：
   - **求和：** 对每个组内的数值数据求和。
   - **平均值：** 计算每个组内的平均值。
   - **计数：** 统计每个组中的条目数量。
   - **最大值/最小值：** 识别每个组中的最高或最低值。
   - **标准差：** 衡量每个组内数据的变异或离散程度。

4. **清理和准备数据**
   确保你的数据在分组前是干净且经过适当预处理的。这可能涉及第1章中介绍的数据探索和清理任务：
   - 移除或填补缺失值。
   - 消除重复项或处理极端异常值（例如，异常高或低的值）。
   - 标准化分类数据（例如，确保标签或类别的一致性）。
   - 根据需要转换数据类型（例如，将天数转换为年龄类别，参考第9章）。

5. **高效使用软件工具**
   利用你的数据分析工具的功能。在Excel中，像数据透视表这样的功能可以促进快速分组和聚合。在Python中，像Pandas这样的库为复杂的分组依据操作提供了广泛的功能。

6. **可视化结果**
   以可视化方式呈现你的聚合数据以增强理解。使用图表、图形和表格来说明通过分组依据操作发现的趋势和摘要（参考第4章）。

7. **检查准确性和一致性**
   验证结果。确保你的聚合在逻辑上反映了分组后的数据，并检查任何可能表明数据或分组依据逻辑存在问题的异常或意外结果。

8. **迭代和优化**
   根据初步发现优化你的分组和聚合。分析可能会揭示新的模式或问题，需要不同的分组或额外的聚合函数。

遵循这些准则，你可以充分发挥分组依据聚合的潜力，从数据中提取有意义的洞察，从而促进更好的决策和战略规划。

### 3.2 使用书店数据集进行聚合

我们将使用“Bookstore-Ch03.xlsx”文件来演示分组依据聚合。该文件包含“发票”工作表，其中包含了第2章的扩展额和利润计算。在尝试下面的练习之前，请确保你理解其布局：

- **Q1：** 计算扩展额和利润的总额和平均值，并确定最大值和最小值。
- **Q2：** 分别按商店和员工分组，计算扩展额和利润的总额和平均值。
- **Q3：** 生成一份报告，比较每个商店对每件商品的利润贡献。

### 3.3 Excel

#### 3.3.1 Excel表格

**Excel表格**是Microsoft Excel中的一个结构化功能，使得处理数据比在传统基于区域的工作表中更容易。通过将数据区域转换为表格，你可以获得增强的功能，从而提高生产力和准确性。以下是Excel表格的一些关键特性：

- **结构化引用：** Excel表格允许你使用列名而不是单元格引用，这使得公式更易于理解和维护。
- **自动扩展：** 当你向表格添加数据时，它会自动扩展以包含新数据以及作为表格一部分的任何公式。
- **内置筛选、排序和搜索：** 表格带有内置控件，使得管理大型数据集更容易。
- **集成的汇总行：** 快速添加底部行用于总计或其他汇总函数，无需手动输入公式。

**与传统基于区域的工作表的比较：**

- **数据建模：** Excel表格允许用户创建可以分析相关数据集组的数据模型（参考第6章）。这种强大的类似数据库的功能在传统工作表中不受支持。
- **公式管理：** Excel表格使用结构化引用，这通常比传统基于区域的工作表中的A1样式引用更直观且不易出错。此外，在传统区域中需要手动设置的常见任务，如公式填充和更新，在表格中是自动化的。
- **可扩展性：** 表格在处理更大规模数据时性能更好。随着数据的增长，自动公式扩展和筛选等功能使得在表格中处理大型数据集比在常规区域中更容易。
- **附加功能：** 虽然传统区域灵活且适用于各种任务，但表格提供了附加功能，例如用于筛选的切片器，这在常规区域中不可用。

总体而言，与传统的基于区域的方法相比，Excel 表格提供了一种更高效、更不易出错的数据处理方式，尤其是在数据复杂性和数量增加时。因此，在本章中，我们将利用表格来演示分组聚合。

> 补充说明 – Excel 表格的引用

Excel 表格使用一种结构化引用系统，这与常规工作表中使用的传统单元格地址表示法有很大不同。Excel 表格引用系统中使用的表示法包括：

1.  **表格名称：** 每个表格都可以命名，此名称用作引用其中任何数据的基础。例如，对于名为 Sales 的表格，你可以在公式中使用 Sales 来引用该表格。
2.  **列引用：** 你不是通过标签字母来引用列，而是通过方括号括起来的标题名称来引用它们。例如，如果 Sales 表格中有一个名为“Revenue”的列，你可以将此列引用为 Sales[Revenue]。
3.  **其他引用：**
    *   **标题行：** 要引用列的标题，你可以使用 Sales[#Headers], [Revenue]。
    *   **当前行：** 在行内编写公式时，你可以在列名前添加 @ 来引用当前行。例如，[@Revenue] 指的是 Revenue 列当前行的单元格。
    *   **汇总行：** 要引用汇总行，你可以使用类似 Sales[#Totals], [Revenue] 的形式。

总的来说，结构化引用使得 Excel 表格中的公式更易于阅读和编写，因为它们使用有意义的列名而不是通用的单元格地址。这在维护大型数据集时特别有用，因为大量的各种传统单元格引用（例如，相对、绝对、混合引用）可能会变得混乱且容易出错。

然而，新的引用系统有时会让初学者感到困惑，难以记忆其引用表示法。幸运的是，在使用表格的结构化引用时，你通常不需要手动输入整个引用。Excel 提供了一种非常用户友好的方式，通过“指向并点击”方法来构建这些引用。例如，对于列引用，你只需在编辑栏中单击列标题，Excel 就会自动插入该列的正确结构化引用。

#### 3.3.2 将书店数据集转换为 Excel 表格

如前所述，要将“Invoice”工作表转换为 Excel 表格，请按照以下步骤操作：

1.  导航到“插入”选项卡，然后选择“表格”按钮。

2.  在出现的对话框中，确认为表格自动选择的区域。如果数据集的第一行包含标题，请确保勾选“表包含标题”框。对于“Invoice”工作表，区域应为 $A$1 到 $R$2017，如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_89_0.png)

3.  将“Invoice”工作表转换为 Excel 表格后，你会注意到几个立即的变化：

-   一个新的“表格”选项卡出现，专门用于配置 Excel 表格。其可见性取决于你的指针是否位于表格区域内。
-   你可以使用“表格名称”框重命名表格。
-   数据透视表和切片器可随时用于表格。
-   如有必要，可以将表格转换回传统区域。
-   删除重复项很简单——只需单击“删除重复项”。
-   可见性复选框允许你切换标题行、汇总行、筛选按钮等的显示。你还可以选择启用或禁用带格式的行/列，它们使用交替颜色以提高可读性，通常称为“斑马条纹”。
-   从右侧可用的选项中选择你首选的内置样式。

# 84 ■ 面向 Excel 用户的 Python

![](img/3b5ae3913594851f876e289e0b3b5e2a_90_0.png)

![](img/3b5ae3913594851f876e289e0b3b5e2a_90_1.png)

4.  在继续之前，首先将新表格重命名为“Sales”，以便更清晰地识别。强烈建议在创建任何公式之前，为你新创建的表格赋予有意义的名称。

![](img/3b5ae3913594851f876e289e0b3b5e2a_90_2.png)

现在，我们准备探索这三个示例。

#### Q1：计算扩展额和利润额的总计和平均值，并确定最大值和最小值。

-   **使用“汇总行”**
    在 Excel 表格中，快速获取一列总计和平均值的最快方法是利用“汇总行”复选框：
    1.  一旦你激活“汇总行”复选框，Excel 将自动滚动到表格底部，你将看到如下所示的“汇总”行：

![](img/3b5ae3913594851f876e289e0b3b5e2a_90_3.png)

2.  接下来，将光标移动到“汇总”行中“Extension - Discounted”列下的单元格。从出现的下拉菜单中，选择“平均值”以快速获得每件商品的平均扩展额 45.845，如上所示。对“Margin”列重复此过程，但这次选择“总和”以获得所有销售商品的总利润额，即 30062.032。

3.  随意探索下拉菜单中可用的不同聚合函数，以进一步利用便捷的“汇总行”功能。

-   **使用聚合函数**
    “汇总行”功能的一个限制是，你一次只能为一列选择一个聚合函数。如果你希望在同一列显示各种聚合，如 SUM、COUNT、AVERAGE、MAX 和 MIN，则需要手动开发额外的公式来处理这些计算。为了避免更改“Sales”表格的设置，我们将使用一个名为“Aggregation Functions”的单独工作表来演示使用 Excel 表格进行公式开发的优势：

    1.  在“Aggregation Functions”工作表的 B2 单元格中，导航到“开始”选项卡，打开“自动求和”下拉菜单，然后从列表中选择“求和”：

![](img/3b5ae3913594851f876e289e0b3b5e2a_91_0.png)

这是你在 B2 单元格中将得到的内容：

![](img/3b5ae3913594851f876e289e0b3b5e2a_91_1.png)

2.  将光标置于 SUM() 函数的括号内，导航到 Sales 表格（位于 Invoice 工作表中），并将单元格指针定位在“Extension - Discounted”列的标签上。等待光标变为向下箭头形状，然后单击列标签。公式现在应显示为：“=SUM(Table1[Extension - Discounted])”：

![](img/3b5ae3913594851f876e289e0b3b5e2a_92_0.png)

3.  按 Enter 接受公式。Excel 将自动将你返回到“Aggregation Functions”工作表。然后你可以验证结果是否为 92423.292：

![](img/3b5ae3913594851f876e289e0b3b5e2a_92_1.png)

4.  现在，重复步骤 1 到 3，为 Extension 列开发 Average、Max 和 Min 公式。或者，你可以通过向下拖动填充柄穿过整个“Extension”列来复制 SUM() 公式，然后根据需要将函数名称更改为 Average、Max 和 Min。一旦你为“Extension”列设置了所有聚合函数，你可以选择所有四个公式作为一个区域，并将整个区域复制到“Margin”列。这种快捷方法是可行的，因为 Margin 列紧邻“Extension - Discounted”列。完成这些步骤后，请根据下面提供的数字验证你的结果：

| | A | B | C |
|---|---|---|---|
| 1 | | Extension | Margin |
| 2 | Sum | 92423.292 | 30062.032 |
| 3 | Average | 45.8448869 | 14.91172222 |
| 4 | Max | 139.35 | 55.74 |
| 5 | Min | 2.072 | 0.522 |

#### Q2：按商店和员工分组，计算扩展额和利润额的总计和平均值。

Q1 展示了未分类聚合的示例。接下来，我们将探讨如何使用 Excel 的条件聚合函数（如 SUMIF()、AVERAGEIF()、COUNTIF()）以及强大的数据透视表来执行分类聚合。

-   **条件聚合函数**
    Excel 的条件聚合函数（或分组聚合）允许我们对正在聚合的数据应用条件。当你想要分析数据的某些子集而无需创建单独的表格时，这些函数特别有用。有三个常用的条件聚合函数：
    -   **SUMIF()：** 此函数对范围内满足指定条件的值求和。例如，SUMIF(range, criteria, sum_range) 可用于对 sum_range 中满足 range 中条件的单元格值求和。
    -   **AVERAGEIF()：** 与 SUMIF 类似，此函数使用通用公式 AVERAGEIF(range, criteria, average_range) 计算范围内满足指定条件的值的平均值。
    -   **COUNTIF()：** 此函数使用通用公式 COUNTIF(range, criteria) 计算范围内满足给定条件的单元格数量。

现在，让我们按照以下步骤来解决 Q2：

1.  首先导航到“Aggregations by Store”工作表，该工作表当前仅包含标题行：

#### 使用分组依据和数据透视表汇总数据

88 ■ 面向 Excel 用户的 Python

| A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|
| | | Extension | | | Margin | |
| | Sum | Average | Count | Sum | Average | Count |
| | | | | | | |
| | | | | | | |
| | | | | | | |

2. 分组依据聚合需要某一列中出现的所有唯一实例。在第 1 章中，我们介绍了 Excel 的 `UNIQUE()` 函数，它可以满足此要求，无需手动搜索所有唯一的单元格值。将光标置于单元格 A3 中，输入“=UNIQUE()”。在括号内，将光标指向 Sales 表，单击“Store Name”列标签，然后接受完成的公式：

![](img/3b5ae3913594851f876e289e0b3b5e2a_94_0.png)

3. 这将在单元格 A3 中创建“Store Name”列的唯一实例列表：

| A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|
| | | Extension | | | Margin | |
| | Sum | Average | Count | Sum | Average | Count |
| North | | | | | | |
| West | | | | | | |
| East | | | | | | |
| South | | | | | | |

4. 接下来，将指针放在单元格 B3 上，输入“=SUMIF(”。括号打开后，单击“fx”图标以在右侧启动“公式生成器”：

![](img/3b5ae3913594851f876e289e0b3b5e2a_95_0.png)

5. Excel 的“公式生成器”是配置 Excel 函数内参数的强大助手。在开发复杂函数（如条件聚合）时，它特别有用。它还为函数中定义的每个参数提供简要说明。对于 `SUMIF()`，如前所述，有三个必需参数：(range, criteria, sum_range)。你可以参考前面的步骤，将“Range”填写为“Sales[Store Name])”，“Criteria”填写为 A3 中的单元格值（此行为“North”），将“Sum_range”填写为“Sales[Extension – Discounted]”。一旦所有参数正确分配，你可以在“Result”预览部分查看结果：

90 ■ 面向 Excel 用户的 Python

![](img/3b5ae3913594851f876e289e0b3b5e2a_96_0.png)

6. 现在，将指针放在单元格 C3 上，使用与“SUMIF()”相同的参数值完成“AVERAGEIF()”。完成输入后，验证你的结果：

![](img/3b5ae3913594851f876e289e0b3b5e2a_96_1.png)

7. 对于只需要两个参数的“COUNTIF()”函数，重用前面函数的“Range”和“Criteria”值，并省略“Sum_range”，如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_96_2.png)

8. 现在，你可以将这三个完成的公式复制到所有其他商店：

![](img/3b5ae3913594851f876e289e0b3b5e2a_97_0.png)

9. 对于 Margin 部分，按照上述步骤 2 到 8 操作，但将“Sum_range”参数调整为引用“Sales[Margin]”以完成公式：

![](img/3b5ae3913594851f876e289e0b3b5e2a_97_1.png)

10. 对于按“Name”列（包含员工姓名）分组的条件聚合，重复上述步骤 2 到 9。使用“Aggregations by Name”工作表验证你的结果：

![](img/3b5ae3913594851f876e289e0b3b5e2a_97_2.png)

##### 数据透视表

Excel 的数据透视表是一个强大的工具，可以以简洁、动态的方式汇总和呈现大型数据集。它允许用户通过轻松重新组织和汇总选定的列和行，从数据集中提取分组依据的结果。数据透视表对于无需大量使用公式即可进行快速分组依据分析特别有用，这使其在商业应用中非常宝贵。

现在，请按照以下步骤在 Q2 中使用数据透视表：

1. 确保你的光标位于 Sales 表内。然后，在“表格”功能区中，单击“用数据透视表汇总”按钮：

![](img/3b5ae3913594851f876e289e0b3b5e2a_98_0.png)

**注意：** 创建数据透视表的另一种方法是，当光标位于 Sales 表上时，从“插入”功能区中选择“数据透视表”按钮，如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_98_1.png)

2. 在弹出的对话框中，确认已选择 Sales 表，并选择在新工作表中创建新的数据透视表，如下图所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_98_2.png)

3. 将出现一个新的“数据透视表分析”选项卡，使你能够配置新的数据透视表。例如，你可以将新创建的数据透视表重命名为“ByStore”。此外，你也可以将工作表重命名为“Pivot – by Store”。在“数据透视表分析”功能区上，可切换的“字段列表”按钮控制右侧主配置面板（标记为“数据透视表字段”）的可见性，如下图所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_99_0.png)

4. “数据透视表字段”面板提供拖放功能来配置数据透视表。例如，要开发按商店分组的聚合，你可以首先将“Store Name”从字段列表拖到“行”部分。然后，进一步将“Extension - Discounted”拖到“值”部分，如下图所示：

94 ■ 面向 Excel 用户的 Python

![](img/3b5ae3913594851f876e289e0b3b5e2a_100_0.png)

现在，你可以在左侧画布区域查看前两次拖放操作的结果：

| A | B |
|---|---|
| 行标签 | Extension - Discounted 的求和项 |
| East | 23126.8215 |
| North | 21546.2335 |
| South | 24775.2655 |
| West | 22974.9715 |
| 总计 | 92423.292 |

5. 你可能已经观察到，A 列中商店名称的顺序与“Aggregations by Store”工作表中显示的顺序不同。要重新排列行标签，请右键单击它，选择“移动”，然后选择适当的移动选项，如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_101_0.png)

经过几次移动后，你将获得与“Aggregations by Store”工作表中相同的顺序：

![](img/3b5ae3913594851f876e289e0b3b5e2a_101_1.png)

6. 要在数据透视表中包含平均金额，只需将“Extension - Discounted”字段再次拖到“值”部分。然后通过单击“值”部分中项目末尾的 Φ 图标来更改其聚合函数：

96 ■ 面向 Excel 用户的 Python

![](img/3b5ae3913594851f876e289e0b3b5e2a_102_0.png)

重复相同的过程以在数据透视表中包含记录计数。现在，你的“值”部分应如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_102_1.png)

7. 接下来，让我们更改数据透视表中的标签，以与“Aggregations by Store”工作表保持一致。双击“行标签”，直接将 A 列的标签重命名为“Stores”。对于其他列，双击它们的标签，并使用出现的对话框将它们分别重命名为“Sum-Ex”、“Average-Ex”和“Count-Ex”，如下所示：

97 ■ 使用分组依据和数据透视表汇总数据

![](img/3b5ae3913594851f876e289e0b3b5e2a_103_0.png)

8. 合并标签“Sum-Ex”、“Average-Ex”和“Count-Ex”上方的单元格，并使用“开始”功能区上的“合并后居中”将它们标记为“Extension”。这将为你提供一个格式整齐的表格，如下所示：

| | A | B | C | D |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | Extension | |
| 3 | Store | Sum-Ex | Average-Ex | Count-Ex |
| 4 | North | 21546.2335 | 44.15211783 | 488 |
| 5 | West | 22974.9715 | 45.31552564 | 507 |
| 6 | East | 23126.8215 | 45.43579862 | 509 |
| 7 | South | 24775.2655 | 48.38919043 | 512 |
| 8 | 总计 | 92423.292 | 45.8448869 | 2016 |

9. 对于 Margin 聚合，将“Margin”字段拖到“值”部分三次。要切换聚合函数，另一种方法是双击单元格 F3 和 G3 中的标签，并使用出现的对话框分别更改为“Average”和“Count”，如下图所示：

98 ■ 面向 Excel 用户的 Python

![](img/3b5ae3913594851f876e289e0b3b5e2a_104_0.png)

10. 优化格式后，最终的数据透视表如下所示：

| | A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|---|
| 1 | | | | | | | |
| 2 | | | Extension | | | Margin | |
| 3 | Store | Sum-Ex | Average-Ex | Count-Ex | Sum-Margin | Average-Margin | Count-Margin |
| 4 | North | 21546.2335 | 44.15211783 | 488 | 6943.7035 | 14.22890061 | 488 |
| 5 | West | 22974.9715 | 45.31552564 | 507 | 7475.4115 | 14.74440138 | 507 |
| 6 | East | 23126.8215 | 45.43579862 | 509 | 7599.3715 | 14.93000295 | 509 |
| 7 | South | 24775.2655 | 48.38919043 | 512 | 8043.5455 | 15.7100498 | 512 |
| 8 | 总计 | 92423.292 | 45.8448869 | 2016 | 30062.032 | 14.91172222 | 2016 |

11. 要创建按员工分组的数据透视表，无需从头开始。最快的方法是复制“Pivot – by Store”工作表。只需右键单击名为“Pivot – by Store”的选项卡，然后从菜单中选择“移动或复制”。在出现的对话框中，勾选“创建副本”并单击“确定”。将复制的工作表重命名为“Pivot – by Employee”：

![](img/3b5ae3913594851f876e289e0b3b5e2a_104_1.png)

#### 12. 接下来，将“Name”字段拖到“行”区域，并从“行”区域中移除“Store Name”：

![](img/3b5ae3913594851f876e289e0b3b5e2a_105_0.png)

此操作将提示 Excel 自动更新新数据透视表的内容，以反映按员工的汇总情况：

| | A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|---|
| 1 | | | | | | | |
| 2 | | | Extension | | | Margin | |
| 3 | Store | Sum-Ex | Average-Ex | Count-Ex | Sum-Margin | Average-Margin | Count-Margin |
| 4 | Adriana Cisneros | 12138.6625 | 46.68716346 | 260 | 3988.6525 | 15.34097115 | 260 |
| 5 | Bradley Marshall | 10988.159 | 44.12915261 | 249 | 3610.719 | 14.50087952 | 249 |
| 6 | Carol Parker | 12011.545 | 46.19825 | 260 | 3815.385 | 14.67455769 | 260 |
| 7 | Daniel Marquez | 9534.6885 | 41.81880921 | 228 | 3128.3185 | 13.72069518 | 228 |
| 8 | Elizabeth Rodriguez | 11908.3985 | 45.27908175 | 263 | 3819.8885 | 14.52429087 | 263 |
| 9 | Kristin Lee | 12333.5345 | 44.52539531 | 277 | 4002.8645 | 14.45077437 | 277 |
| 10 | Nathaniel Marquez | 12866.867 | 51.67416466 | 249 | 4223.657 | 16.96247791 | 249 |
| 11 | Valerie Gibson | 10641.437 | 46.26711739 | 230 | 3472.547 | 15.09803043 | 230 |
| 12 | Grand Total | 92423.292 | 45.8448869 | 2016 | 30062.032 | 14.91172222 | 2016 |

分组维度的就地替换凸显了 Excel 数据透视表的动态更新能力。当你在表格内添加或重命名列时，与这些列相关的任何公式都会自动调整以反映变化。

100 ■ 面向 Excel 用户的 Python

#### Q3：生成一份报告，比较每个商店对每件商品的利润贡献。

Q2 分别处理了按商店和按员工的汇总，而 Q3 则整合了按商店和按商品的维度。一种策略是在“行”区域中同时保留“Store Name”和“Item”，创建一个两级、瀑布式的层级表：

![](img/3b5ae3913594851f876e289e0b3b5e2a_106_0.png)

然而，当处理两个维度之间更复杂的组合时，瀑布式表格的视觉清晰度可能效果不佳：

| 行标签 | 利润总和 |
|---|---|
| **East** | **7599.3715** |
| Backpack | 902.556 |
| Baseball Cap | 126.823 |
| Gloves | 450.66 |
| Greeting Card | 106.225 |
| Handbag | 362.4015 |
| Hat | 578.062 |
| Hoodie | 947.271 |
| Jacket | 677.086 |
| Keychain | 266.728 |
| Magnet | 227.178 |
| Mug | 795.776 |
| Notebook | 843.0675 |
| Pen | 819.364 |
| Scarf | 300.16 |
| Stuffed Mascot | 51.4285 |
| T-Shirt | 144.585 |
| **North** | **6943.7035** |
| Backpack | 680.089 |
| Baseball Cap | 80.457 |
| Gloves | 367.41 |
| Greeting Card | 97.402 |
| Handbag | 204.006 |
| Hat | 495.248 |
| Hoodie | 600.451 |
| Jacket | 674.944 |

首选方法是将一个维度移到“列”区域，这通常能增强视觉呈现效果：

![](img/3b5ae3913594851f876e289e0b3b5e2a_107_0.png)

这种“透视”效果是此类二维分析被称为“透视分析”的主要原因。借助数据透视表布局，你可以通过“坐标”导航快速定位特定数据点。例如，你可以轻松看到西区商店为帽子贡献了 641 美元的利润。

![](img/3b5ae3913594851f876e289e0b3b5e2a_107_1.png)

在分析多维数据时，“瀑布式”方法虽然对顺序数据关系有用，但在视觉上可能变得繁琐。相比之下，透视法通过将维度分布在行和列上，可以提高可读性并快速访问特定的数据交叉点，使其成为更复杂分析的更优选择。在设计数据透视表以最好地满足分析需求时，考虑这一区别至关重要。

### 3.4 PYTHON

请参考 Jupyter notebook 文件 “Bookstore-Ch03.ipynb” 获取代码，或查看 “Bookstore-Ch03.html” 文件以查看所有代码的输出。

#### 3.4.1 Pandas 中的数据聚合

Pandas 中的数据聚合是一项关键技术，用于将多行数据合并为单个汇总统计信息或值，这些信息对于决策可能更具信息量。聚合数据有助于将复杂或大型数据集总结为更易于管理的形式。这使得人们能够一目了然地理解数据，并从总和、平均值、中位数或计数等关键统计信息中得出结论。在 Pandas 中，`sum()`、`mean()`、`max()`、`min()` 等聚合方法提供了一种通过跨行或跨列应用这些函数来快速总结和理解大型数据集的方式。

与 Excel 电子表格类似，Pandas DataFrame 通常包含具有异构数据类型的列。如前所述，在包含分类数据和数值数据的数据集中，通常基于分类分组对特定数值列执行聚合。Pandas 允许你根据某些标准（例如，类别或时间间隔）对数据进行分组，然后分别对这些组应用聚合函数。这种分组分析让你可以比较数据中不同细分市场或类别之间的指标。例如，考虑一个在多个地区运营的公司的销售数据集。该数据集包括地区、销售产品、销售日期和销售额等列。你可能希望按地区或产品对数据进行分组，以计算每个地区或产品的总销售额和平均销售额，从而比较不同地区或产品项目的销售表现。

为了便于对数据进行分类和分组以进行深入分析，Pandas 提供了两种用户友好的方法：`groupby()` 和 `pivot_table()`。这些方法是 Python 中分组聚合的强大工具，可帮助你有效地组织和总结数据。

#### 3.4.2 Pandas 的聚合方法

Pandas 的聚合方法允许在 DataFrame 或 Series 的不同轴（行或列）上进行灵活的数据聚合。这些方法是 Pandas 功能的一部分，旨在直接在 DataFrame 和 Series 对象上操作，为统计分析和数据探索提供了一套强大的工具：

- 1. sum()：计算算术总和。
- 2. mean()：计算算术平均值。
- 3. max()：查找最大值。
- 4. min()：查找最小值。
- 5. std()：计算标准差，衡量数据集相对于平均值的离散程度。
- 6. count()：计算非空值的数量。
- 7. median()：查找数据集的中位数。

#### 3.4.3 创建测试 DataFrame

为了说明 Pandas 聚合方法在行和列上的使用，我们将首先从头开始构建一个测试 DataFrame。手动创建 DataFrame 是测试目的的标准做法。以下代码生成一个仅包含数值数据的 DataFrame，使我们能够跨行和列执行聚合。此 DataFrame 特别代表三个地区四个季度的销售数据：

```python
import pandas as pd

# Define data as a dictionary
dic = {
    "Quarter 1": [15000, 12000, 13000],
    "Quarter 2": [16000, 14000, 13500],
    "Quarter 3": [17000, 15000, 14500],
    "Quarter 4": [18000, 16000, 15500]
}

# Create DataFrame
df = pd.DataFrame(dic, index=["North", "Central", "South"])

# Display the DataFrame
df
```

| | Quarter 1 | Quarter 2 | Quarter 3 | Quarter 4 |
|---|---|---|---|---|
| **North** | 15000 | 16000 | 17000 | 18000 |
| **Central** | 12000 | 14000 | 15000 | 16000 |
| **South** | 13000 | 13500 | 14500 | 15500 |

- 代码解释：
    1. `dic` 字典（参见下面的侧注）：
        键代表列标签（即四个季度），值是包含每个地区销售数字的列表。使用字典创建 DataFrame 确实是 Pandas 中一种常见且有效的方法。这种方法利用了字典中 `键-值` 对与 DataFrame 中 `列标签-数据行` 结构之间的自然对应关系。
    2. DataFrame 方法：
        `pd.DataFrame()` 函数创建 DataFrame。`index` 参数指定行标签，即地区（“North”、“Central”、“South”）。

##### • 侧注 – 字典

字典是 Python 的集合数据类型之一（你可以将它们视为数据容器）。其他常见的集合数据类型包括 `list`、`tuple` 和 `set`。字典（`dict`）是一种映射数据类型，将值与键关联起来，这与我们使用字母顺序作为键来查找单词含义的真实字典非常相似。字典用一对 `花括号` 表示，内部包含一个或多个 `键:值` 对。键可以是任何数据类型（通常首选字符串和数字）。数据值也可以是任何数据类型，包括列表、元组或字典等集合数据。这就是为什么在上面的例子中，我们可以将区域销售列表 [15,000, 12,000, 13,000] 分配给 “Quarter 1”。

##### 使用 {} 创建字典

下面是一个包含几个“用户名:密码”对的简单字典示例：

```python
passwords = {"Mary":"12345",
            "John":"98765"}
print(passwords)
```

```
{"Mary": "12345", "John": "98765"}
```

##### 使用 dict() 创建字典

你也可以使用 `dict()` 构造函数通过直接向 `dict()` 传递一组参数来创建字典，其中键是参数名，值是参数值：

##### 访问字典中的成员

在前面的章节中，你已经学习了如何使用`方括号`检索器配合索引（例如列标签或行索引号等）来访问DataFrame中的项目。字典采用相同的标准方法进行数据检索。例如，`passwords["Mary"]`将返回与键"Mary"配对的值：

```
In[#]:
passwords = dict(Mary = "12345",
                  John = "98765")
passwords
Out[#]:
{"Mary": "12345", "John": "98765"}
```

```
In[#]:
print(passwords["Mary"]) # 获取Mary的密码："12345"
Out[#]:
12345
```

- 旁注 – 列表

在Python的内置集合数据类型中，`list`是最常用的。让我们简要回顾一下Python `list`的一些关键用法。

##### 使用[]创建列表

创建列表最简单的方法是将一组数据项包裹在一对方括号中，并将数据项赋值给一个变量：

```
In[#]:
list_a = [1,2,3,4,5]
print(list_a)
Out[#]:
[1, 2, 3, 4, 5]
```

##### 使用list()创建列表

列表也可以使用`list()`方法来构造：

```
In[#]:
list_b = list([1,2,3])
print(list_b)
Out[#]:
[1, 2, 3]
```

你也可以在`list()`构造函数中结合`range()`方法来创建一系列数字的列表：

```
In[#]:
list_c = list(range(10)) # 注意range(10)生成从0到9的数字
print(list_c)
list_d = list(range(3, 9)) # range(3, 9)生成从3到8的数字
print(list_d)
Out[#]:
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
[3, 4, 5, 6, 7, 8]
```

你可以在列表中包含不同数据类型的数据点：

```
In[#]:
list_e = [89, "abc", 3.14, True, -240, "happy"] # list_e包含int、float、str和boolean类型的项目
print(list_e)
Out[#]:
[89, "abc", 3.14, True, -240, "happy"]
```

##### 访问列表中的成员

与字典和DataFrame一样，列表也使用方括号进行数据检索。要访问列表项，我们总是使用方括号括起来的索引号（例如[0]），因为列表是有序的可迭代对象。

```
In[#]:
print(list_e[1]) # 这返回"abc"，其索引号为1
Out[#]:
abc
```

#### 3.4.4 DataFrame中的聚合

- 列的聚合

现在，让我们开始使用sum()来快速计算DataFrame df中每个季度列的总和：

```
In[#]:
df.sum()
Out[#]:
Quarter 1    40000
Quarter 2    43500
Quarter 3    46500
Quarter 4    49500
dtype: int64
```

这相当直接，不是吗？虽然我们可以应用相同的结构来快速执行其他聚合方法，如mean()、max()、min()和count()，但这种方法可能显得繁琐或不够Pythonic（我们稍后会解释什么是Pythonic）。与其多次复制上述代码结构，我们可以使用`agg()`方法来简化这个过程，该方法接受其他方法作为参数：

```
In[#]:
df.agg(["sum", "mean", "max", "min", "count"])
Out[#]:
```

| | Quarter 1 | Quarter 2 | Quarter 3 | Quarter 4 |
|---|---|---|---|---|
| **sum** | 40000.000000 | 43500.0 | 46500.0 | 49500.0 |
| **mean** | 13333.333333 | 14500.0 | 15500.0 | 16500.0 |
| **max** | 15000.000000 | 16000.0 | 17000.0 | 18000.0 |
| **min** | 12000.000000 | 13500.0 | 14500.0 | 15500.0 |
| **count** | 3.000000 | 3.0 | 3.0 | 3.0 |

如上所示，通过将聚合方法名称列表传递给`agg()`方法，我们只需一行代码就能高效地获得所有聚合结果。`agg()`方法是Python的高阶函数之一。高阶函数是指接受一个或多个函数作为参数，或者返回一个函数作为其结果的函数。这是函数式编程中的一个强大概念，在Python中得到支持。

在Python中，一些常见的高阶函数示例包括`agg()`、`map()`、`apply()`、`filter()`和`sorted()`。

- 特定列的聚合

聚合方法也可以应用于特定的列，而不是整个DataFrame。我们只需要指定应该聚合哪些列：

```
In[#]:
df["Quarter 1"].agg(["sum", "mean", "max", "min"]) # 聚合"Quarter 1"列
Out[#]:
sum     40000.000000
mean    13333.333333
max     15000.000000
min     12000.000000
Name: Quarter 1, dtype: float64
```

```
In[#]:
df[["Quarter 1", "Quarter 3"]].agg(["sum", "mean", "max",
"min"]) # 聚合"Quarter 1"和"Quarter 3"列
Out[#]:
```

| | Quarter 1 | Quarter 3 |
|---|---|---|
| sum | 40000.000000 | 46500.0 |
| mean | 13333.333333 | 15500.0 |
| max | 15000.000000 | 17000.0 |
| min | 12000.000000 | 14500.0 |

- 行的聚合

DataFrame df是一个同质数据集，因为它仅包含两个维度（季度和地区）的数值数据。对于此类数据集，Pandas不仅支持垂直聚合，还支持水平聚合。要执行水平聚合，我们必须在聚合方法中指定`axis=1`作为额外参数。让我们从`sum()`方法开始这个过程：

```
In[#]:
df.sum(axis = 1)
Out[#]:
North     66000
Central   57000
South     56500
dtype: int64
```

你也可以将`axis=1`应用于`agg()`：

```
In[#]:
df.agg(["sum", "mean", "max", "min", "count"], axis = 1)
Out[#]:
```

| | sum | mean | max | min | count |
|---|---|---|---|---|---|
| North | 66000.0 | 16500.0 | 18000.0 | 15000.0 | 4.0 |
| Central | 57000.0 | 14250.0 | 16000.0 | 12000.0 | 4.0 |
| South | 56500.0 | 14125.0 | 15500.0 | 13000.0 | 4.0 |

- 特定行的聚合

聚合特定行需要使用特殊的访问器`loc`或`iloc`，我们将在第4章介绍。目前，让我们使用下面的示例来演示`loc`访问器的用法：

```
In[#]:
df.loc["North"].agg(["sum", "mean", "max", "min"])
Out[#]:
sum     66000.0
mean    16500.0
max     18000.0
min     15000.0
Name: North, dtype: float64
```

- 总结Pandas的轴设置

下图说明了由axis参数决定的两个聚合方向。请注意，`axis`的默认值为零。因此，在执行列聚合时，可以省略`axis`参数，因为它默认为垂直聚合。

![](img/3b5ae3913594851f876e289e0b3b5e2a_115_0.png)

#### 3.4.5 Pandas聚合练习

现在，让我们使用`read_excel()`方法将"Bookstore-Ch03.xlsx"文件中的"Invoice"工作表导入到Pandas DataFrame中：

```
import pandas as pd

filepath = "/Users/chi2019/Desktop/Book/Excel Files/Bookstore-Ch03.xlsx" # 根据你的文件位置更改路径

# 对于Windows用户，添加前缀r：
# filepath = r"C:\Users\chi2019\Desktop\Book\Excel Files\Bookstore-Ch03.xlsx"

sales = pd.read_excel(filepath, sheet_name = "Invoice", header = 0,
                      usecols = "A:R", nrows = 2016)
print(sales.head(5))
```

```
Out[#]:

   Invoice Number  Date Item Number  Item Quantity Discount
0              1  2023-01-01      PI-003      Jacket        3       0.00
1              1  2023-01-01      PI-012          Pen        3       0.15
2              2  2023-01-01      PI-012          Pen        3       0.10
3              3  2023-01-01      PI-011  Stuffed Mascot        1       0.15
4              3  2023-01-01      PI-007  Baseball Cap        3       0.15

   Cost  List Price  Extension - Discounted  Margin Quantity in Stock
0  25.87       43.12                 129.3600  51.7500                 44
1  25.07       41.79                 106.5645  31.3545                 32
2  25.07       41.79                 112.8330  37.6230                 32
3   1.55        2.59                   2.2015   0.6515                 22
4   4.21        7.02                  17.9010   5.2710                 14

   Emp ID          Name Start Date Weekly Payment Store ID Store Name
0  EMP-003  Daniel Marquez 2023-02-08           1139    ST-003      North
1  EMP-003  Daniel Marquez 2023-02-08           1139    ST-003      North
2  EMP-006    Kristin Lee 2022-01-05           1013    ST-002       West
3  EMP-002  Valerie Gibson 2022-04-09           1115    ST-002       West
4  EMP-002  Valerie Gibson 2022-04-09           1115    ST-002       West

                     Address
0  078 Cindy Shore, Los Angeles, CA 96017
1  078 Cindy Shore, Los Angeles, CA 96017
2  845 Lloyd Walk Apt. 693, Los Angeles, CA 91326
3  845 Lloyd Walk Apt. 693, Los Angeles, CA 91326
4  845 Lloyd Walk Apt. 693, Los Angeles, CA 91326
```

问题1：计算扩展额和利润额的总和与平均值，并确定最大值和最小值。

为了解决问题1，我们可以调用`agg()`函数来快速获取扩展额和利润额的总和、平均值、最大值和最小值：

##### Groupby()

`groupby()`函数用于根据某些标准将数据分割成组，对每个组独立应用一个函数，然后将结果组合成一个数据结构。它对于聚合数据、执行转换或根据需要过滤数据特别有用。以下代码片段按“Store Name”列中的值对销售DataFrame中的数据进行分组：

```python
by_store = sales.groupby("Store Name") # 调用sales的groupby()
# 函数，通过"Store Name"创建一个GroupBy对象
```

从技术上讲，groupby()函数的结果不是一个新的DataFrame。相反，它创建了一个GroupBy对象：

```python
type(by_store) # type()函数用于识别输入数据对象的类型
```

```
pandas.core.groupby.generic.DataFrameGroupBy
```

GroupBy对象是待进一步聚合的组的集合。你可以将其视为一种蓝图，描述DataFrame如何被分割成组。与DataFrame不同，GroupBy对象的内容不能直接打印：

```python
print(by_store) # 这行代码不会正常工作
```

```
<pandas.core.groupby.generic.DataFrameGroupBy object at
0x166c2a7b0>
```

相反，你必须使用`for`循环来探索GroupBy对象的内容。下面的补充说明提供了关于Python `for`循环的详细解释：

##### 补充说明 – Python的for循环

Python中的`for`循环会对一个数字序列、字符串或集合数据类型（如`list`、`tuple`、`dictionary`或`set`）中的每个元素重复执行一组嵌套语句。理解迭代（或循环）允许计算机执行重复操作非常重要，这是编程中自动化那些手动执行会繁琐或不切实际的任务的基础。迭代过程也是机器学习等领域更复杂算法的基础。

##### 遍历列表

在Python内置的集合数据类型中，`list`是最常用的。在前面的章节中，你已经学习了如何使用基于零的`索引`和`方括号`检索器来访问DataFrame中的项目。列表采用相同的标准方法进行数据检索。让我们从定义一个简单的列表开始，并检索列表中的元素：

```python
bands = ["Aerosmith", "Boston", "Chicago"] # 创建一个名为
# "bands"的列表，包含三个标志性的摇滚乐队
print(bands[0], bands[1], bands[2]) # 使用直接索引检索来
# 枚举并打印出"bands"列表中的所有三个成员
```

```
Aerosmith Boston Chicago
```

枚举方法的问题在于，当列表包含大量元素时，它会变得笨拙且不切实际。现在让我们演示如何创建一个`for`循环来轻松遍历整个"bands"列表：

```python
for band in bands: # `for`语句，用于遍历"bands"中的每个成员
    print(band) # 缩进的代码，对"bands"中的每个成员执行
```

```
Aerosmith
Boston
Chicago
```

如上所示，两行的`for`循环可以高效地管理任何长度的列表。这体现了迭代的力量。让我们更详细地讨论这两行的`for`循环：

##### The For Band in Bands Approach

与其他编程语言中必须指定最小或最大循环边界的`for`循环不同，Python允许你使用更自然、类似英语的语法（`for band in bands:`）来遍历可迭代对象中的每个元素并访问其数据。变量"band"充当迭代器，在每次迭代中代表"bands"列表中的每个项目。在这种情况下，它分别指代"Aerosmith"、"Boston"和"Chicago"。

##### 缩进提示符 ":"

在上面的`for`示例中，你可能已经注意到我们在`for`语句末尾添加了一个冒号。在`while`、`if`、`else`和其他引导缩进代码块的Python关键字末尾也需要`冒号`。这个必需的`标签:`提示Python执行其后作用域内的代码。

##### 缩进长度

请注意，Python使用缩进来指定跟在特定Python关键字（例如`for`、`if`、`else`等）后面的代码块的作用域。结束的`标签:`提示Python执行缩进的代码。尽管空格数量可以是任意的（至少需要一个空格），但Python建议使用四个空格（或一个`tab`）作为默认缩进。

##### 与传统方法比较

当然，你也可以使用传统的索引检索方法来实现`for`循环，尽管通常不推荐这样做，因为它的语法不够直观：

```python
for i in range(len(bands)): # 结合`len()`和`range()`来
    # 创建用于索引的计数器
    print(bands[i])
```

```
Aerosmith
Boston
Chicago
```

如上所示，传统方法需要使用一个计数器`i`，其范围从零到"bands"列表长度减一（在这种情况下是二）。这种开发`for`循环的旧式方法将`len()`方法与`range()`函数结合使用来确定迭代次数。由于其语法复杂性，与更简单、计算效率更高的`for band in bands`方法相比，这种方法不太受大多数Python程序员的青睐。

##### Pythonic的选择

除了在简单性、可读性、计算效率、代码更少更简洁方面的优势外，`for band in bands`方法更符合Python的设计哲学，通常被称为`Pythonic`，它鼓励可读性和简洁性。这种`Pythonic`方法在Python社区中被广泛采用，通常被认为是遍历列表和其他可迭代数据类型中项目的最佳实践。

##### 遍历字符串

事实上，在Python应用中遍历可迭代对象非常常见。例如，在第2章中，我们简要介绍了Python的`string`类型。Python的字符串（`str`）更像是一个有序的字符列表。你可以将`str`类型视为列表的一种特殊情况。既然字符串是列表，你也可以使用`for`循环遍历字符串中的字符：

```python
s = "Python"
for char in s: # 指定一个临时迭代器"char"来表示s中的每个字符
    print(char)
```

```
p
y
t
h
o
n
```

##### 非索引循环

有时，你只需要一个循环迭代特定次数，而不需要使用或引用循环的索引或迭代器。当不需要循环索引时，你可以使用下划线`_`作为占位符变量。在下面的示例中，循环恰好执行三次，由指定的`range(3)`决定。由于`print()`函数输出相同的字符串而不需要使用迭代器，我们使用下划线`_`作为占位符：

```python
for _ in range(3):
    print("I love Python!")
```

```
I love Python!
I love Python!
I love Python!
```

现在，让我们回到GroupBy对象`by_store`。由于`by_store`是可迭代的，我们可以使用`for`循环遍历它并打印其内容：

```python
for store in by_store:
    print(store)
```

```
（由于长度原因，结果已截断。请参考HTML输出获取完整详情。）
("East", Invoice      Date       Item       Item Quantity Discount \n                Number              Number
5              4 2023-01-01    PI-009 Keychain        2      0.10
6              4 2023-01-01    PI-009 Keychain        3      0.15
7              4 2023-01-01    PI-008      Mug        3      0.15
25            12 2023-01-02    PI-003    Jacket        2      0.10
26            12 2023-01-02    PI-004     Scarf        2      0.10
...            ...          ...        ...        ...      ...      ...

[509 rows x 18 columns])
("North", Invoice      Date Item Number              Item Quantity \n                Number
0              1 2023-01-01    PI-003            Jacket        3
1              1 2023-01-01    PI-012              Pen        3
16             9 2023-01-01    PI-008              Mug        3
17             9 2023-01-01    PI-016          Handbag        1
18             9 2023-01-01    PI-016          Handbag        3
...            ...          ...        ...        ...      ...

[488 rows x 18 columns])
("South", Invoice Date       Item       Item Quantity       Discount \n                Number              Number
11             6 2023-01-01    PI-005      Gloves        1      0.10
12             6 2023-01-01    PI-003      Jacket        2      0.20
19            10 2023-01-01    PI-004       Scarf        1      0.20
20            10 2023-01-01    PI-013    Notebook        3      0.20
21            10 2023-01-01    PI-016    Handbag        2      0.10
...            ...          ...        ...        ...      ...

[512 rows x 18 columns])
("West", Invoice  Date Item Number              Item Quantity \n                Number
2              2 2023-01-01    PI-012              Pen        3
3              3 2023-01-01    PI-011 Stuffed Mascot        1
4              3 2023-01-01    PI-007    Baseball Cap        3
8              5 2023-01-01    PI-012              Pen        2
9              5 2023-01-01    PI-014    Greeting Card        1
...            ...          ...        ...        ...      ...

[507 rows x 18 columns])
```

从输出中可以明显看出，销售DataFrame已被分为四组：“East”、“North”、“South”和“West”。每组包含与“Store Name”列中找到的唯一值之一相对应的数据行。

现在，让我们使用“Name”列创建 `by_employee` GroupBy 对象，并查看其内容：

```python
In[#]:
by_employee = sales.groupby("Name")  # 调用 groupby() 以“Name”（员工）创建 GroupBy 对象
for employee in by_employee:
    print(employee)

Out[#]:
（由于篇幅原因，完整结果已省略。请参考 HTML 输出获取完整详情。）
```

##### 将 Groupby() 与聚合方法结合使用

有了这两个 GroupBy 对象，我们现在可以利用 Python 多样的聚合方法来实现分组聚合。同样，我们先从 Pandas 的 `sum()` 方法开始，计算利润金额：

```python
In[#]:
sum_ex = by_store["Margin"].sum()
sum_ex

Out[#]:
Store Name
East    7599.3715
North   6943.7035
South   8043.5455
West    7475.4115
Name: Margin, dtype: float64
```

> 注意：值得注意的是，尽管销售 DataFrame 已在 `by_store` GroupBy 对象中被分组，但原始标签被保留下来，以便进行后续操作，例如聚合。但是，如果你尝试打印 `by_store["Margin"]`，它不会直接显示数据。这是因为 `by_store["Margin"]` 仍然是一个准备对象，等待特定命令来执行计算。只有在应用了像 `.sum()` 这样的聚合方法后，才会显示结果。

```python
In[#]:
print(by_store["Margin"])  # 它仍然是一个准备对象，而非数据对象

Out[#]:
<pandas.core.groupby.generic.SeriesGroupBy object at 0x166c4b170>
```

##### 问题 2：分别按门店和员工计算折扣后总额和利润的总额与平均值。

- 使用 `groupby()` 和 `agg()`

既然我们已经清楚地理解了为什么必须将 `groupby()` 与聚合方法结合使用，我们就可以着手解决 Q2 了：

```python
In[#]:
bystore_agg = by_store[["Extension - Discounted", "Margin"]].agg(["sum", "mean"])
bystore_agg
Out[#]:
```

| | Extension - Discounted | | Margin | |
|---|---|---|---|---|
| | sum | mean | sum | mean |
| Store Name | | | | |
| **East** | 23126.8215 | 45.435799 | 7599.3715 | 14.930003 |
| **North** | 21546.2335 | 44.152118 | 6943.7035 | 14.228901 |
| **South** | 24775.2655 | 48.389190 | 8043.5455 | 15.710050 |
| **West** | 22974.9715 | 45.315526 | 7475.4115 | 14.744401 |

```python
In[#]:
byEmployee_agg = by_employee[["Extension - Discounted", "Margin"]].agg(["sum", "mean"])
byEmployee_agg
Out[#]:
```

| | Extension - Discounted | | Margin | |
|---|---|---|---|---|
| Name | sum | mean | sum | mean |
| **Adriana Cisneros** | 12138.6625 | 46.687163 | 3988.6525 | 15.340971 |
| **Bradley Marshall** | 10988.1590 | 44.129153 | 3610.7190 | 14.500880 |
| **Carol Parker** | 12011.5450 | 46.198250 | 3815.3850 | 14.674558 |
| **Daniel Marquez** | 9534.6885 | 41.818809 | 3128.3185 | 13.720695 |
| **Elizabeth Rodriguez** | 11908.3985 | 45.279082 | 3819.8885 | 14.524291 |
| **Kristin Lee** | 12333.5345 | 44.525395 | 4002.8645 | 14.450774 |
| **Nathaniel Marquez** | 12866.8670 | 51.674165 | 4223.6570 | 16.962478 |
| **Valerie Gibson** | 10641.4370 | 46.267117 | 3472.5470 | 15.098030 |

一旦你掌握了如何结合 `groupby()` 和 `agg()`，你就可以在 Pandas DataFrame 中快速执行任何分类聚合。实际上，更高效的方法是绕过显式声明 GroupBy 对象，而是利用 Python 的方法链特性。这允许你将 `groupby()` 和 `agg()` 直接组合成一行代码，更具 Python 风格：

```python
In[#]:
bystore_agg_chain = sales.groupby("Store Name")[["Extension - Discounted", "Margin"]].agg(["sum", "mean"])
bystore_agg_chain

Out[#]:
```

| | Extension - Discounted | | Margin | |
|---|---|---|---|---|
| Store Name | sum | mean | sum | mean |
| **East** | 23126.8215 | 45.435799 | 7599.3715 | 14.930003 |
| **North** | 21546.2335 | 44.152118 | 6943.7035 | 14.228901 |
| **South** | 24775.2655 | 48.389190 | 8043.5455 | 15.710050 |
| **West** | 22974.9715 | 45.315526 | 7475.4115 | 14.744401 |

上面提供的聚合示例不包括 `max()` 和 `min()`。要包含它们，只需像之前演示的那样，在 `agg()` 方法中添加 `["max", "min"]`，然后重新运行修改后的代码即可。我们将此作为练习留给你完成。

##### 使用数据透视表

解决 Q2 的另一种方法是使用 Pandas 的 `pivot_table`。类似于 Excel 的数据透视表，Pandas 提供了这个强大的方法，通过基于原始 DataFrame 创建新表来总结和重组数据。它允许你执行数据聚合和转换，使数据分析和可视化更加容易。其语法也相当直观：

```python
In[#]:
pivot_bystore = pd.pivot_table(sales, values=["Extension - Discounted", "Margin"],
                                index="Store Name", aggfunc=["sum", "mean"])
print(pivot_bystore)
```

```python
Out[#]:
                  sum                              mean
  Extension - Discounted Margin Extension - Discounted Margin
Store Name
East          23126.8215 7599.3715          45.435799 14.930003
North         21546.2335 6943.7035          44.152118 14.228901
South         24775.2655 8043.5455          48.389190 15.710050
West          22974.9715 7475.4115          45.315526 14.744401
```

在上面的例子中，我们从 `sales` DataFrame 构建了一个数据透视表。我们首先将 `values` 参数分配给目标列：["Extension - Discounted", "Margin"]。代表行的 `index` 参数被设置为 "Store Name"，用于按门店分析。`aggfunc` 参数的功能类似于我们之前讨论的 `agg()` 方法。它接受一个聚合函数列表，在这个例子中，我们使用了 "sum" 和 "mean"。现在，我们可以快速复制粘贴上面的单元格，并将其索引更改为 "Name"，用于按员工分析：

```python
In[#]:
pivot_byEmp = pd.pivot_table(sales, values=["Extension - Discounted",
                                            "Margin"],
                             index="Name", aggfunc=["sum", "mean"])
print(pivot_byEmp)

Out[#]:
                  sum                              mean
  Extension - Discounted Margin Extension - Discounted Margin
Name
Adriana Cisneros 12138.6625 3988.6525          46.687163
Bradley Marshall 10988.1590 3610.7190          44.129153
Carol Parker     12011.5450 3815.3850          46.198250
Daniel Marquez    9534.6885 3128.3185          41.818809
Elizabeth Rodriguez 11908.3985 3819.8885          45.279082
Kristin Lee      12333.5345 4002.8645          44.525395
Nathaniel Marquez 12866.8670 4223.6570          51.674165
Valerie Gibson   10641.4370 3472.5470          46.267117

                  Margin
Name
Adriana Cisneros 15.340971
Bradley Marshall 14.500880
Carol Parker     14.674558
Daniel Marquez   13.720695
Elizabeth Rodriguez 14.524291
Kristin Lee      14.450774
Nathaniel Marquez 16.962478
Valerie Gibson   15.098030
```

##### 问题 3：生成一份报告，比较每个门店对每种商品的利润贡献。

早些时候，在使用 Excel 数据透视表解决 Q3 时，我们讨论了使用类似透视表的报告来分析具有两个或更多维度的数据的好处。Pandas 的 `pivot_table()` 支持类似的透视分析。要使用它，你只需指定 `index` 和 `columns` 参数：

```python
In[#]:
pivot_q3 = pd.pivot_table(sales, values="Margin",
                        index="Store Name", columns="Item", aggfunc="sum")
print(pivot_q3)

Out[#]:
Item        Backpack  Baseball Cap  Gloves  Greeting Card  Handbag  Hat
Store Name
East          902.556       126.823  450.66        106.225  362.4015  578.062
North         680.089        80.457  367.41         97.402  204.0060  495.248
South         745.760       152.823  466.20         90.334  352.5470  682.406
West          779.660       167.246  418.47        116.325  233.5575  641.000

Item        Hoodie  Jacket  Keychain  Magnet     Mug  Notebook
Store Name
East        947.271  677.086  266.7280  227.178  795.776   843.0675
North       600.451  674.944  396.3960  274.570  773.044  1003.3200
South       721.851  970.358  306.5655  299.253 1011.784   989.3850
West        784.702  741.780  267.6545  259.789  720.750   824.4875

Item          Pen   Scarf  Stuffed Mascot  T-Shirt
Store Name
East       819.3640  300.160        51.4285  144.5850
North      624.9805  245.242        64.7015  361.4425
South      856.9830  125.158        53.0920  219.0460
West       984.4505  197.098        57.2800  281.1615
```

你可以将结果与我们在 Excel 中得到的结果进行验证。

##### 迭代的力量

我们想用本章的最后一个例子来展示迭代的力量。我们首先创建一个包含销售 DataFrame 中三个分类列的列表。然后，使用一个简单的 `for` 循环，我们只需两行代码就可以为这三个维度生成数据透视表。这种基于迭代的自动化在 Excel 中即使有 VBA 支持也极难实现。然而，使用 Python，你可以愉快地利用如此强大的功能。

### 3.5 讨论

在本章中，你已经学习了如何使用 Pandas 的 `groupby()`、`agg()` 和 `pivot_table()` 函数，以及强大的 `for` 循环。Pandas 的聚合函数相比 Excel 的 `SUMIF()`、`AVERAGEIF()` 和数据透视表具有多项优势，尤其是在处理大型数据集或需要自动化和可重复性时。一些关键比较总结如下：

1. 易用性：
    1) Pandas：一旦熟悉了 Python 和 Pandas，这些函数对于数据操作来说非常直观。Python 脚本比复杂的 Excel 公式更具可读性，也更容易调试。编写代码的能力使得数据处理步骤更加明确和易于理解。
    2) Excel：对于不熟悉编程的用户来说，Excel 非常友好，数据透视表提供了拖放功能。`SUMIF()` 和 `AVERAGEIF()` 等公式对于简单任务来说很直接，但随着条件和数据集复杂性的增加，可能会变得繁琐。

2. 可扩展性：
    1) Pandas：非常适合处理大型数据集，远超 Excel 的行列限制。Pandas 能够轻松高效地处理数百万行的数据，并且性能经过优化。
    2) Excel：在行数和可处理的数据量方面存在限制，这使得它不太适合非常大的企业数据集。

3. 可重用性和自动化：
    1) Pandas：Python 脚本可以保存、重用和自动化。其强大的 `for` 循环允许通过脚本自动化重复性任务，这些脚本可以在最少的用户交互下执行，从而提高效率。
    2) Excel：虽然宏可以自动化任务，但它们通常需要手动设置，并且在处理数据结构变化方面不如 Python 脚本灵活。

4. 灵活性和功能性：
    1) Pandas：提供广泛的功能，用于复杂计算、转换和更复杂的统计操作。`groupby()` 和 `pivot_table()` 可以同时处理多个聚合函数，并且可以使用 `agg()` 应用自定义函数。
    2) Excel：数据透视表提供了强大的摘要工具，但应用不同的聚合或自定义计算很快就会变得受限且不那么直接。

总的来说，虽然 Excel 对于许多商业专业人士进行临时分析和处理较小数据集来说仍然是一个出色的工具，但 Pandas 提供了一个更强大、可扩展且适合自动化环境，以满足现代数据分析需求。

### 3.6 练习

使用本章涵盖的概念，以“Exercise-Ch03.xlsx”作为数据集完成以下练习。

- E1：生成采购成本的描述性统计，包括总成本、每单平均成本、最高成本和最低成本。
- E2：按供应商分组，计算采购成本的总额和平均值，以及订单数量。
- E3：创建一份报告，比较每个商店和商品的采购数量。

# 第 4 章

## 数据可视化与排名

数据可视化在数据分析中扮演着关键角色，它将复杂数据转化为图形表示，使得识别模式、趋势和见解变得更容易。它是一个强大的工具，通过使见解更易于人类理解和获取，弥合了数据与决策之间的鸿沟。“文字不如表格，表格不如图画；一图胜千言。”这句中国谚语强调了视觉表示通常比文本描述或表格数据更强大、更清晰的观点，这与数据可视化是向来自不同背景的受众传达发现的通用语言的理念相一致。通过将正确的视觉技术与深思熟虑的设计相结合，数据可视化使业务分析师和利益相关者能够从数据中提取价值、有效沟通并做出数据驱动的决策。

另一方面，数据排名是根据特定标准对数据点进行排序的过程，通常按值、相关性或重要性从高到低（或反之亦然）排序。它是数据分析中的一项关键技术，有助于识别表现最佳者、异常值或趋势。数据排名通常与数据可视化配对使用，因为可视化可以有效地传达排名数据的结果。条形图、饼图和热力图等图表通常用于表示排名，使用户更容易比较数据点、识别趋势并突出显示表现最佳或最差者。通过将排名与可视化相结合，复杂数据集变得更加易于访问，使用户能够快速掌握关键见解、发现异常值或观察模式。

### 4.1 数据可视化通用指南

要有效使用数据可视化，理解一些关键概念和指南非常重要。以下指南可帮助你为受众创建清晰、有效且富有洞察力的可视化，以便更好地理解信息并采取行动。

1. 图表类型
    - **饼图**：使用圆形的扇区表示整体的各个部分。最适合用于简单的比例比较。
    - **条形图**：使用矩形条显示分类数据，条的长度代表数值。通常用于比较不同类别的数量。
    - **折线图**：显示随时间或连续变量变化的数据趋势。适用于可视化时间序列数据或趋势。
    - **热力图**：使用颜色表示数据值，通常用于显示矩阵或网格中数据的强度（例如，相关性矩阵）。
    - **直方图**：通过将数据分组到区间来显示数据集的分布。有助于可视化特定范围内数据点的频率。
    - **散点图**：用于显示两个数值变量之间的关系或相关性。图中的模式可以指示关系、趋势或聚类。

2. 选择合适的可视化
    应根据数据类型和分析目标选择图表类型。例如：
    - 使用**饼图**或**条形图**比较类别。
    - 使用**折线图**显示随时间变化的趋势。
    - 使用**热力图**可视化矩阵数据或相关性。
    - 使用**散点图**理解两个变量之间的关系。

3. 详细设计
    - **颜色**：在帮助用户关注关键数据点方面起着关键作用。然而，应谨慎使用颜色，以避免杂乱或混淆。
    - **简洁性**：保持可视化简单，避免过度使用设计元素，这对于清晰度至关重要。过度复杂的设计可能会掩盖数据，而不是突出关键见解。
    - **一致的格式**：在不同的可视化中保持设计元素（字体、颜色、图表类型）的一致性，以保持专业和精致的外观。

4. 用数据讲故事
    - **叙述流程**：数据可视化通常用于讲述一个故事，引导受众通过一系列见解。为了有效讲故事，视觉效果应逻辑安排，引导至清晰的结论。
    - **强调关键点**：突出重要的数据点（使用颜色、大小或注释）有助于引导受众关注关键信息。
    - **考虑上下文**：考虑可视化将被使用的上下文，无论是用于报告、演示文稿还是交互式仪表板。
    - **了解你的受众**：根据受众的知识水平和需求定制可视化。技术专家可能需要详细数据，而高管可能更喜欢高层次的摘要。

### 4.2 数据排名通用指南

排名提供了更清晰的数据分布视图，并使得基于销售额或其他量化绩效指标优先进行决策变得更容易。然而，在解释排名数据时应谨慎，因为排名的标准可能会影响结果和见解：

1. 选择排名维度

排名维度是指你希望根据其对数据进行排名的特定类别或实体。在你的例子中，产品项目、客户、而存储的将是用于根据所选指标（如销售额、数量或收入）对数据进行排名的**维度**或**标准**。

#### 2. 选择合适的指标

确保你用于排名的变量或指标与分析或决策背景相关（例如，收入、客户满意度或销售量）。运用领域专业知识，确保排名反映底层现实，避免产生误导。

#### 3. 使用可视化辅助工具

通过图表或图形对排名进行可视化，以提高理解度。在可视化中清晰地突出显示表现最好或最差的项目，以便于解读。此外，条形图、散点图和热力图也是展示排名数据的有效工具。

#### 4. 注意异常值

排名可能会因异常值或极端值而产生偏差。检查数据集中的异常值，并考虑是否应将其包含在内，或通过数据探索技术进行处理。如有必要，应用适当的过滤器排除可能扭曲排名的极端值。

### 4.3 使用书店数据集进行数据排名与可视化

我们将使用“Bookstore-Ch04.xlsx”文件来演示如何在 Excel 和 Python 中利用数据可视化工具。在第 3 章中，我们介绍了使用 **Excel 表格**进行高级分析的好处。“Bookstore-Ch04.xlsx”中的“Invoice”工作表已被格式化为名为“sales”的 Excel 表格。在继续下面的练习之前，请花点时间熟悉 Excel 表格的基本操作。

- Q1：找出总金额最高的前十张发票。
- Q2：哪种产品最受欢迎？最受欢迎的三种产品是什么？当你使用不同的“受欢迎程度”衡量标准（如交易数量、销售数量或总销售额）时，你的答案会改变吗？
- Q3：创建一个饼图，显示总金额最高的前十种产品。
- Q4：创建一个条形图，比较每家商店的利润率和销售额。
- Q5：创建一个折线图，比较每家商店在过去三个月的销售额。
- Q6：制作一个热力图，分析每家商店在过去三个月的销售表现。

### 4.4 EXCEL

Q1：找出总金额最高的前十张发票。

Q1 是数据排名的典型示例，其中排名维度是发票标识符（即发票号），排名指标是发票金额。要计算每张发票的总金额，我们可以使用第 3 章介绍的数据透视表：

1. 从“Sales”表创建一个数据透视表，将“Invoice Number”拖到行区域，将“Extension – Discounted”拖到值区域。

![](img/3b5ae3913594851f876e289e0b3b5e2a_135_0.png)

这将在表格区域显示每张发票的扩展金额总和：

| 行标签 | 扩展金额 - 折扣后总和 |
|---|---|
| 1 | 235.9245 |
| 2 | 112.833 |
| 3 | 20.1025 |
| 4 | 196.5795 |
| 5 | 193.696 |
| 6 | 88.972 |
| 7 | 72.768 |
| 8 | 30.168 |
| 9 | 181.899 |
| 10 | 152.774 |
| 11 | 259.8605 |

2. 将 A 列重命名为“发票号”，B 列重命名为“发票金额”。然后，将指针放在 B 列的任意单元格上：

![](img/3b5ae3913594851f876e289e0b3b5e2a_136_0.png)

首先，我们将使用 Excel 传统的“条件格式”来突出显示前十张发票。然后，我们将展示如何使用数据透视表的排序和筛选更有效地满足我们的需求。

- **使用条件格式**
  1. 在“开始”功能区上，打开“条件格式”菜单，选择“最前/最后规则”，然后选择“前 10 项”，如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_136_1.png)

2. 在弹出窗口中，单击“确定”接受默认的“前 10 项”设置：

![](img/3b5ae3913594851f876e289e0b3b5e2a_137_0.png)

3. 再次打开“条件格式”菜单，选择“管理规则”：

![](img/3b5ae3913594851f876e289e0b3b5e2a_137_1.png)

4. 在弹出窗口中，将“应用于”范围从“$B$4”更新为“$B$4:$B$1003”，以排除底部的行（总计）：

![](img/3b5ae3913594851f876e289e0b3b5e2a_138_0.png)

5. 向下滚动表格以查看突出显示的“前 10 项”发票：

![](img/3b5ae3913594851f876e289e0b3b5e2a_138_1.png)

你可能已经注意到，虽然传统的“条件格式”为根据特定条件突出显示数据提供了出色的视觉辅助，但当应用于像书店工作簿这样的大型数据集时，它可能会变得效率低下。相比之下，直接在数据透视表中进行排序和筛选，或使用其他数据分析技术，可以为大型数据集提供更快、更具扩展性的解决方案。这些方法在处理和汇总大量数据时更高效，同时仍能提供清晰的洞察。

- **使用数据透视表的排序和筛选**

1. 我们首先清除之前条件格式的突出显示。打开“条件格式”菜单，选择“管理规则”。在弹出窗口中，选择要删除的格式规则：

![](img/3b5ae3913594851f876e289e0b3b5e2a_139_0.png)

单击图形图标 φ 并按确定以删除所选规则：

![](img/3b5ae3913594851f876e289e0b3b5e2a_139_1.png)

2. 然后，右键单击 B 列中的任意单元格，从弹出菜单中选择“排序”，并选择“降序”：

![](img/3b5ae3913594851f876e289e0b3b5e2a_139_2.png)

排序后的数据集将如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_140_0.png)

3. 右键单击 A 列中的任意单元格，从弹出菜单中选择“筛选”，然后选择“前 10 项”：

![](img/3b5ae3913594851f876e289e0b3b5e2a_140_1.png)

4. “前 10 项筛选”使你能够筛选数据以显示前 n 个或后 n 个值（默认为 10），或查找构成特定百分比的项目，或加起来达到特定总和的项目。在此示例中，选择“前 10 项”，如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_140_2.png)

金额最高的前 10 张发票将如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_141_0.png)

#### Q2：哪种产品最受欢迎？最受欢迎的三种产品是什么？当你使用不同的“受欢迎程度”衡量标准（如交易数量、销售数量或销售额）时，你的答案会改变吗？

Q1 演示了如何使用数据透视表的排序和筛选按发票进行数据排名。在 Q2 中，我们将排名维度转换为产品项目，并将排名指标扩展到包括三个衡量标准：交易数量、销售数量和销售额。尽管复杂性增加，但排名过程遵循与 Q1 相同的步骤。我们将这个问题留给你来完成，但你可以使用下面显示的已完成的数据透视表来验证你的答案：

1. 未应用筛选的数据透视表（按销售额降序排序）：

![](img/3b5ae3913594851f876e289e0b3b5e2a_141_1.png)

2. 按交易数量排名前 3：

| 产品 | 交易数量 | 销售数量 | 销售额 |
| :--- | :--- | :--- | :--- |
| 毛绒吉祥物 | 148 | 293 | 680.652 |
| 笔 | 133 | 271 | 10079.748 |
| 手套 | 132 | 271 | 5312.46 |
| **总计** | **413** | **835** | **16072.86** |

3. 按销售数量排名前 3：

| 产品 | 交易数量 | 销售数量 | 销售额 |
| :--- | :--- | :--- | :--- |
| 毛绒吉祥物 | 148 | 293 | 680.652 |
| 笔记本 | 131 | 278 | 11408.12 |
| 贺卡 | 131 | 273 | 1240.206 |
| 围巾 | 128 | 273 | 2721.328 |
| **总计** | **538** | **1117** | **16050.306** |

由于笔记本和贺卡并列，因此列出了四种产品。如果并列不是一个重要问题，通常无需实施“平局打破”策略。

4. 按销售额排名前 3：

| 产品 | 交易数量 | 销售数量 | 销售额 |
| :--- | :--- | :--- | :--- |
| 笔记本 | 131 | 278 | 11408.12 |
| 笔 | 133 | 271 | 10079.748 |
| 马克杯 | 130 | 247 | 10041.984 |
| **总计** | **394** | **796** | **31529.852** |

对于“哪个产品最受欢迎？”这个问题，我们将留给你来判断，因为根据你的个人或情境标准，应该很容易从上面三个已完成的表格中识别出最热门的产品。

#### Q3：创建一个饼图，显示总金额最高的前10个产品。

Q3是将数据排名与数据可视化相结合的一个例子。我们首先创建一个数据透视表，使用产品项目作为排名维度，销售额作为排名指标：

1.  按销售额降序对数据透视表进行排序，然后使用“前10项”筛选器来识别前10个产品：

| 产品 | 销售额 |
|---|---|
| 笔记本 | 11408.12 |
| 笔 | 10079.748 |
| 马克杯 | 10041.984 |
| 背包 | 9567.285 |
| 夹克 | 9428.188 |
| 连帽衫 | 9372.275 |
| 帽子 | 7205.256 |
| 手套 | 5312.46 |
| 钥匙链 | 3794.944 |
| 手提包 | 3549.762 |
| 总计 | 79760.022 |

2.  有几种方法可以从数据透视表创建图表。最常见的方法是转到“插入”选项卡，然后从下拉菜单中选择图表类型。你也可以从各种图表布局中进行选择。对于饼图，从“饼图”下拉菜单中选择“三维饼图”，如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_144_0.png)

3.  在数据透视表的右侧，你应该会立即看到如下所示的饼图：

![](img/3b5ae3913594851f876e289e0b3b5e2a_144_1.png)

4.  Excel的图表设置非常人性化，允许单独自定义图表的每个元素。只需指向并单击某个元素，右侧就会出现“格式”面板。这里有几个简单的示例供你尝试：

-   单击图表标题并将其重命名为“按产品划分的销售额”。
-   选择图例，并将其位置从“右侧”更改为“底部”。

下面的饼图反映了进行上述两项更改后的重新配置：

![](img/3b5ae3913594851f876e289e0b3b5e2a_145_0.png)

5.  要在饼图上添加或修改更多功能，请指向并单击整个饼图，然后按照以下步骤操作：

-   从“设计”功能区打开“**添加图表元素**”菜单，如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_145_1.png)

-   选择“**数据标签 -> 数据标签外**”，以在饼图的每个扇区上显示数据值：

![](img/3b5ae3913594851f876e289e0b3b5e2a_146_0.png)

-   指向并单击任何新添加的数据标签：

![](img/3b5ae3913594851f876e289e0b3b5e2a_146_1.png)

-   在右侧的配置面板中：
    1) 转到“**标签选项**”选项卡并展开选项。
    2) 取消选中“**值**”并选中“**百分比**”，将数据标签更改为百分比值，如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_147_0.png)

3) 展开“**数字**”选项，从“**类别**”菜单中选择“**百分比**”，并将“**小数位数**”设置为1，如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_147_1.png)

4) 修改后的百分比标签对于比较饼图中的部分特别有用：

![](img/3b5ae3913594851f876e289e0b3b5e2a_148_0.png)

-   有时，你可能想要强调饼图的特定扇区，例如“马克杯”产品，以吸引观众的注意。为此，只需双击“马克杯”扇区并将其从饼图中向外拖动。这种效果被称为“扇区分离”：

![](img/3b5ae3913594851f876e289e0b3b5e2a_148_1.png)

#### Q4：创建一个条形图，比较每个商店的利润率和销售额。

Q4可以使用比Q3更简单的流程完成，因为它不需要特定的排名：

1.  首先创建一个数据透视表，在“行”区域使用商店名称，在“值”区域同时使用利润率（“利润率”）和销售额（“折后金额”）。相应地调整标题行中的列标签：

| 商店 | 总销售额 | 总利润率 |
|---|---|---|
| 东部 | 23126.8215 | 7599.3715 |
| 北部 | 21546.2335 | 6943.7035 |
| 南部 | 24775.2655 | 8043.5455 |
| 西部 | 22974.9715 | 7475.4115 |
| 总计 | 92423.292 | 30062.032 |

2.  从数据透视表创建条形图（或柱形图）非常简单。将光标放在数据透视表内的任何单元格上，转到“数据透视表分析”功能区，然后单击“数据透视图”：

![](img/3b5ae3913594851f876e289e0b3b5e2a_149_0.png)

3.  条形图通常是数据透视表中用于快速比较的默认图表类型。你可以选择使用“添加图表元素”菜单轻松添加标题、包含格式为“货币”的数据标签，以及通过选择并删除网格线来移除它们，如下方完成的条形图所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_150_0.png)

##### 补充说明 – 切片器

**切片器**是一种可视化筛选工具，允许用户快速轻松地筛选数据透视表、数据透视图和Excel表格中的数据。它提供了一个用户友好的界面，其中包含代表特定字段值的可点击按钮，使用户只需单击所需的按钮即可轻松筛选数据。以Q4为例，以下是为数据透视图创建产品项目切片器的步骤：

1.  选择数据透视图。在“数据透视图分析”功能区中，单击“插入切片器”按钮：

![](img/3b5ae3913594851f876e289e0b3b5e2a_150_1.png)

2.  在弹出的可用字段列表中，选择“项目”：

![](img/3b5ae3913594851f876e289e0b3b5e2a_150_2.png)

3.  调整出现的切片器以显示所有产品。按住“Ctrl”键（或Mac上的“Command”键），然后单击“连帽衫”、“夹克”和“T恤”以筛选并仅显示服装相关产品：

![](img/3b5ae3913594851f876e289e0b3b5e2a_151_0.png)

4.  你可能已经注意到，数据透视表和数据透视图中的数据都已动态更新以反映筛选结果：

![](img/3b5ae3913594851f876e289e0b3b5e2a_151_1.png)

5.  你可以选择使用“填充颜色”菜单为整个工作表应用浅灰色背景。为此，通过单击左上角图标选择整个工作表，然后选择所需的颜色：

![](img/3b5ae3913594851f876e289e0b3b5e2a_152_0.png)

6.  这将隐藏工作表上的网格线，使其呈现干净、类似仪表板的切片器效果：

![](img/3b5ae3913594851f876e289e0b3b5e2a_152_1.png)

请随意自行探索这个启用了切片器的仪表板。在实践中，你可以在单独的工作表上创建多个图表，并使用具有高级设置的切片器来控制所有连接图表的动态变化。

#### Q5：创建一个折线图，比较每个商店在过去三个月的销售额。

趋势分析有助于识别一段时间内数据的模式或变动。有效的趋势分析可以显示你的数据是增加、减少还是保持稳定，并能检测周期性模式、季节性或长期趋势。它广泛应用于金融、经济、营销和商业分析中，以指导时间序列决策和进行预测。在不同的趋势分析工具中，**折线图**作为一种基础的可视化工具，简化了对这些趋势的识别。

“发票”工作表包含2023年第一季度以来的交易记录。要创建比较每个商店月度销售额的折线图，我们仍然可以使用数据透视表按“日期”列对销售额进行分组。

1.  要从“销售”表创建数据透视表，请将“日期”拖到“行”区域，将“商店名称”拖到“列”区域，将“折后金额”拖到“值”区域。Excel会自动在“行”区域添加两个日期属性：月份和日期，供你选择：

![](img/3b5ae3913594851f876e289e0b3b5e2a_153_0.png)

2.  由于目标是创建每个商店的月度销售额数据，请通过右键单击“行”区域中的“日期”和“月份”并选择“删除字段”来移除它们：

148 ■ 面向 Excel 用户的 Python

重命名标签后，数据透视表将如下所示：

| | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | 销售额 | 门店 | | | | |
| 4 | 月份 | 东部 | 北部 | 南部 | 西部 | 总计 |
| 5 | 一月 | 7558.5825 | 7108.679 | 8971.066 | 7043.711 | 30682.0385 |
| 6 | 二月 | 7033.2535 | 6441.9285 | 7490.5355 | 8162.8765 | 29128.594 |
| 7 | 三月 | 8534.9855 | 7995.626 | 8313.664 | 7768.384 | 32612.6595 |
| 8 | 总计 | 23126.8215 | 21546.2335 | 24775.2655 | 22974.9715 | 92423.292 |

3. 将光标置于数据透视表内，导航至“数据透视表分析”功能区，然后选择“数据透视图”。如前所述，此操作将生成一个默认的条形图，如下所示：

4. 选择条形图并导航至“设计”功能区。打开“更改图表类型”菜单，将当前条形图切换为所需的折线图：

5. 在“更改图表类型”菜单中，选择“折线图”以查看不同的折线图布局，并选择“带数据标记的折线图”：

更新后的折线图将如下所示：

6. 可选地，您可以调整纵轴的刻度，以便更好地展示销售趋势：

- 单击纵轴以在右侧启动“设置坐标轴格式”窗格。展开“坐标轴选项”，并将“边界”部分中的最小值增加到 5,000，如下图所示：

- 重新调整数值轴并添加图表标题后，您完成的折线图应如下所示：

从上述折线图中获得的一个见解是，西部门店在二月份创造了最高销售额，而其他门店在该月的销售额最低。鼓励您探索并从本章介绍的所有图表中发现更多有价值的见解。

#### Q6：开发一个热力图来分析过去三个月每个门店的销售表现。

当您希望使用代表不同数据值的颜色光谱来吸引受众时，热力图会特别有用。我们将使用与 Q5 相同的数据透视表（该表按月份汇总了门店销售额）来演示如何在 Excel 中使用“条件格式”创建热力图。

1. 选择门店-月份数据透视表中所有 12 个数据点的范围。确保不包含任何总计。导航至“开始”功能区，打开“条件格式”菜单，然后选择“色阶”以浏览所有可用的色阶：

2. 以“绿-黄-红”色阶为例，绿色通常代表较高的值，表示积极的结果或高绩效。黄色表示中等范围的值，表示中等绩效。红色表示较低的值，可能代表较差的绩效或需要关注的领域。下面的截图显示了使用“绿-黄-红”色阶作为热力图的数据透视表：

| 销售额 | 门店 | | | | | |
|---|---|---|---|---|---|---|
| 月份 | | 东部 | 北部 | 南部 | 西部 | 总计 |
| 一月 | | 7558.5825 | 7108.679 | 8971.066 | 7043.711 | 30682.0385 |
| 二月 | | 7033.2535 | 6441.9285 | 7490.5355 | 8162.8765 | 29128.594 |
| 三月 | | 8534.9855 | 7995.626 | 8313.664 | 7768.384 | 32612.6595 |
| 总计 | | 23126.8215 | 21546.2335 | 24775.2655 | 22974.9715 | 92423.292 |

如上图所示，南部门店一月份的销售额在所有 12 个数据点中最高，因此显示为最深的绿色。另一方面，北部门店二月份的销售额最低，因此显示为红色。

### 4.5 PYTHON

请参考 Jupyter notebook 文件 “Bookstore-Ch04.ipynb” 获取代码，或查看 “Bookstore-Ch04.html” 文件以查看所有代码的输出。

Python 提供了多种强大的可视化库。对于业务用户来说，Pandas 的内置绘图函数结合 Matplotlib 是最常用的。

#### 4.5.1 Pandas 绘图

Pandas 通过其 `DataFrame.plot()` 方法提供了便捷的高级绘图函数，该方法与 Matplotlib 集成。这允许用户直接从存储在 DataFrame 中的数据生成基本可视化，只需最少的代码。具体来说，Pandas 绘图允许您直接从 DataFrame 和 Series 创建各种类型的图表。

1. 基本图表：
   - 条形图：`df.plot(kind="bar")` 或 `df.plot.bar()`
   - 饼图：`s.plot(kind="pie")` 或 `s.plot.pie()`
   - 折线图：`df.plot(kind="line")` 或 `df.plot.line()`
   - 散点图：`df.plot(kind="scatter", x="column1", y="column2")` 或 `df.plot.scatter(x="column1", y="column2")`

2. 自定义图表：
   - `df.plot(kind="bar", title="My Title", xlabel="X-Axis", ylabel="Y-Axis", colormap="viridis")`

3. 与 Matplotlib 集成：
   - `import matplotlib.pyplot as plt` 以使用更高级的设置

#### 4.5.2 Matplotlib：

Matplotlib 是一个通用的低级库，是 Python 中许多其他可视化库的基础。它提供了对图表自定义的广泛控制，使其适用于创建跨不同领域的可视化。Matplotlib 的核心组件是 `pyplot` 模块，它是一组提供类似于 MATLAB 绘图函数接口的函数集合。`pyplot` 模块简化了创建和自定义图表的过程，使用户更容易生成各种可视化，如折线图、散点图、条形图、直方图、3D 图等。它具有高度可定制性，允许控制图形大小、颜色、标签和坐标轴。

本章的主要重点是 Pandas 的绘图功能。我们将在本章末尾深入探讨 Matplotlib 和其他高级 Python 可视化库。

#### 4.5.3 使用 Pandas 和 Matplotlib 的绘图练习¶

现在，让我们使用 `read_excel()` 方法将 “Bookstore-Ch04.xlsx” 文件中的 “Invoice” 工作表导入到 Pandas DataFrame 中：

```
In[#]:

import pandas as pd

filepath = "/Users/chi2019/Desktop/Book/Excel Files/Bookstore-Ch04.xlsx" # 根据您的文件位置更改路径

# 对于 Windows 用户，添加前缀 r：
# filepath = r"C:\Users\chi2019\Desktop\Book\Excel Files\Bookstore-Ch04.xlsx"

sales = pd.read_excel(filepath, sheet_name = "Invoice", header = 0, usecols = "A:R", nrows = 2016)
print(sales.head(5))
```

```
Out[#]:

   Invoice  Date Item Number       Item Quantity Discount  \n   Number                                                  
0        1 2023-01-01    PI-003        Jacket        3     0.00   
1        1 2023-01-01    PI-012          Pen        3     0.15   
2        2 2023-01-01    PI-012          Pen        3     0.10   
3        3 2023-01-01    PI-011 Stuffed Mascot        1     0.15   
4        3 2023-01-01    PI-007  Baseball Cap        3     0.15   

   Cost List Price Extension - Discounted Margin Quantity in Stock  \n0 25.87      43.12                 129.3600 51.7500               44   
1 25.07      41.79                 106.5645 31.3545               32   
2 25.07      41.79                 112.8330 37.6230               32   
3  1.55       2.59                   2.2015  0.6515               22   
4  4.21       7.02                  17.9010  5.2710               14   

   Emp ID       Name Start       Date  Weekly Store ID Store Name  \n0 EMP-003 Daniel Marquez 2023-02-08 Payment  1139    ST-003    North   
1 EMP-003 Daniel Marquez 2023-02-08 Payment  1139    ST-003    North   
2 EMP-006   Kristin Lee 2022-01-05 Payment  1013    ST-002      West   
3 EMP-002 Valerie Gibson 2022-04-09 Payment  1115    ST-002      West   
4 EMP-002 Valerie Gibson 2022-04-09 Payment  1115    ST-002      West   

   Address  
0 078 Cindy Shore, Los Angeles, CA 96017   
1 078 Cindy Shore, Los Angeles, CA 96017   
2 845 Lloyd Walk Apt. 693, Los Angeles, CA 91326   
3 845 Lloyd Walk Apt. 693, Los Angeles, CA 91326   
4 845 Lloyd Walk Apt. 693, Los Angeles, CA 91326
```

##### Q1：识别总金额最高的前 10 张发票。

在第 3 章中，我们探讨了如何使用 Pandas 的 `pivot_table()` 来汇总和重组原始 DataFrame 中的数据。为了解决 Q1，我们可以创建一个以“发票号码”为索引的数据透视表，按每张发票的“折扣后金额”进行聚合：

```
In[#]:

q1 = pd.pivot_table(sales, values="Extension - Discounted", index="Invoice Number", aggfunc="sum")
q1
```

##### 补充说明 – Pandas DataFrame 基础操作

Pandas 提供了一系列基础操作，在处理 DataFrame 中的数据时非常有用，总结和说明如下：

1.  **访问**：使用 `loc[]` 和 `iloc[]` 访问数据。
2.  **重命名**：使用 `rename()` 重命名行和列。
3.  **删除**：使用 `drop()` 删除行或列。
4.  **重新索引**：使用 `reindex()` 更改或添加索引。
5.  **添加列和行**：只需将新列（或行）赋值给 `df["new_column"]` 或 `df.loc["new_row"]`。
6.  **排序**：使用 `sort_values()` 按特定列排序。
7.  **筛选**：使用基于条件的筛选来选择特定行。

```
In[#]:

# 创建一个示例 5x5 DataFrame
df = pd.DataFrame({
    "A": [1, 2, 3, 4, 5],
    "B": [6, 7, 8, 9, 10],
    "C": [11, 12, 13, 14, 15],
    "D": [16, 17, 18, 19, 20],
    "E": [21, 22, 23, 24, 25],
}, index=["row1", "row2", "row3", "row4", "row5"])
# 显示 DataFrame
df

Out[#]:
```

| | A | B | C | D | E |
|---|---|---|---|---|---|
| row1 | 1 | 6 | 11 | 16 | 21 |
| row2 | 2 | 7 | 12 | 17 | 22 |
| row3 | 3 | 8 | 13 | 18 | 23 |
| row4 | 4 | 9 | 14 | 19 | 24 |
| row5 | 5 | 10 | 15 | 20 | 25 |

1.  **访问列和行**：
    你可以使用几种方式来访问 DataFrame 中的特定列或行：1) 使用直接的 `[]` 访问器配合命名标签来返回指定的列（不能用于行检索），2) 使用 `loc` 索引器（或访问器）配合命名标签来返回指定的列或行，以及 3) 使用 `iloc` 索引器（或访问器）配合索引位置数字来返回指定的列或行：

###### 直接 `[]` 访问器

```
In[#]:
print(df["A"], "\n") # 使用命名标签访问一列，返回一个新的 Series
print(df[["A", "C"]]) # 使用命名标签访问多列，返回一个新的 DataFrame

Out[#]:
row1    1
row2    2
row3    3
row4    4
row5    5
Name: A, dtype: int64
      A   C
row1  1  11
row2  2  12
row3  3  13
row4  4  14
row5  5  15
```

`df["A"]` 方法简单直接，允许你通过指定其标签来访问单列并返回一个 Pandas Series。要访问多列，你需要将列标签括在另一组方括号中，本质上是将一个列标签列表（如 `["A", "C"]`）传递给 `df[]` 访问器，并返回一个包含 "A" 和 "C" 列的新 DataFrame。
直接的 `[]` 访问器在 Pandas 中保留用于列检索，这意味着你不能用它直接访问行。要访问行，你需要使用像 `loc[]` 或 `iloc[]` 这样的索引器。

###### `loc[]` 索引器

`loc[]` 索引器使用行标签进行操作。要访问多行，请将行标签括在另一组方括号中，类似于使用 `df[]` 访问多列的方式：

```
In[#]:
print(df.loc["row1"], "\n") # 使用 loc 索引器通过标签访问一行，返回一个 Series
print(df.loc[["row1", "row3"]]) # 使用 loc 索引器通过指定标签访问多行，返回一个 DataFrame

Out[#]:
A     1
B     6
C    11
D    16
E    21
Name: row1, dtype: int64

   A  B   C   D   E
row1  1  6  11  16  21
row3  3  8  13  18  23
```

###### 花式索引

实际上，`loc[]` 的完整语法由两部分组成：`loc[行索引, 列索引]`，其中列索引是可选的。这种灵活性允许我们同时访问特定的行和列。这被称为花式索引，也称为高级索引。花式索引是指使用显式标签或索引的列表来选择元素。让我们看几个例子：

```
In[#]:

print(df.loc["row1", ["A", "C"]], "\n") # 使用花式索引从 row1 中选取非相邻的 "A" 和 "C" 列

Out[#]:
A     1
C    11
Name: row1, dtype: int64

In[#]:

print(df.loc[["row1", "row3"], ["A", "C"]]) # 使用花式索引从 row1 和 row3 中选取非相邻的 "A" 和 "C" 列

Out[#]:

   A   C
row1  1  11
row3  3  13
```

正如你可能注意到的，花式索引允许你根据特定标签或位置的列表任意选择非相邻的行和列。

###### `iloc[]` 索引器

Pandas 提供了另一个索引器 `iloc[]`，它使用位置索引数字而不是命名标签来访问行和列。`iloc[]` 的语法类似于 `loc[]`，但它基于索引位置进行操作：

```
In[#]:

print(df.iloc[0], "\n") # 使用 iloc 索引器通过索引访问一行，返回一个 Series
print(df.iloc[[0, 2]]) # 使用 iloc 索引器通过指定索引访问多行，返回一个 DataFrame

Out[#]:

A    1
B    6
C   11
D   16
E    21
Name: row1, dtype: int64

    A  B   C   D   E
row1 1  6  11  16  21
row3 3  8  13  18  23
```

`iloc[]` 索引器也支持花式索引：

```
In[#]:

print(df.iloc[[0, 2], [0, 2]]) # 使用花式索引通过索引选取非相邻的列和行

Out[#]:

    A   C
row1 1  11
row3 3  13
```

###### 使用 `loc[]` 和 `iloc[]` 进行切片

有时，我们需要使用起点和终点来选择一系列行或列，类似于我们在 Excel 中选择范围的方式。Python 提供了类似的表示法，称为数据切片。在 Pandas 中，数据切片可以使用 `loc[]` 和 `iloc[]` 索引器执行。语法很简单：对于 `loc[]`，使用 `loc[行切片, 列切片]`，其中行切片表示为 `"起始行标签":"结束行标签"`。对于 `iloc[]`，则使用 `"起始行索引":"结束行索引"`。符号 `:` 应该很熟悉，因为它在 Excel 的范围选择中也用于指定范围，如 `"A1:C10"`。
注意：一个小澄清是，在 `iloc[]` 中，结束索引是排他的，这意味着指定范围内的最后一行/列不被包含，而在 `loc[]` 中，结束标签是包含在内的。

```
In[#]:

print(df.loc["row1":"row3", "A":"C"]) # 切片列从 "A" 到 "C"，行从 row1 到 row3 的范围

Out[#]:

    A  B   C
row1 1  6  11
row2 2  7  12
row3 3  8  13
```

```
In[#]:

print(df.iloc[0:3, 0:3]) # 切片列从 "A" 到 "C"，行从 row1 到 row3 的范围

Out[#]:

    A  B   C
row1  1  6  11
row2  2  7  12
row3  3  8  13
```

请记住，使用 `iloc[]` 时，结束索引是被排除的。这就是为什么我们将结束索引增加到 3，以便选择与 `loc[]` 相同的范围。

###### 索引与切片的比较

索引和切片都是检索数据的强大方法，但它们用于不同的上下文。在索引中，你通过标签（例如，行的 "row1" 和 "row3"，列的 "A" 和 "C"）或通过索引位置（例如，`[0, 2]`）显式选择特定的行和列。另一方面，切片通常指使用起点和终点选择连续范围的行或列（例如，`0:3`），覆盖数据的连续部分。

下图说明了区别：
使用 `iloc[[0, 2], [0, 2]]` 进行花式索引的结果：

![](img/3b5ae3913594851f876e289e0b3b5e2a_167_0.png)

使用 `iloc[0:3, 0:3]` 进行切片的结果：

![](img/3b5ae3913594851f876e289e0b3b5e2a_167_1.png)

---

你可以更改列标签以更准确地反映 Q1 的上下文，如下所示。有关 `rename()` 和其他 DataFrame 操作的更多详细信息，请参阅第 157 页的补充说明。

```
In[#]:

q1.rename(columns = {"Extension - Discounted": "Amount"}, inplace = True)
q1

Out[#]:
```

| | Amount |
|---|---|
| Invoice Number | |
| 1 | 235.9245 |
| 2 | 112.8330 |
| 3 | 20.1025 |
| 4 | 196.5795 |
| 5 | 193.6960 |
| ... | ... |
| 996 | 50.8860 |
| 997 | 102.4190 |
| 998 | 180.0580 |
| 999 | 72.6480 |
| 1000 | 55.8000 |

1000 行 × 1 列

要检索 Pandas DataFrame 中特定列值最高的前 10 条记录，你可以使用 `nlargest()` 函数。此方法允许你高效地从特定列中获取值最大的行（并按降序排序）。

```
In[#]:

# 检索销售额最高的前 10 条记录
top_10_sales = q1.nlargest(10, "Amount")
top_10_sales

Out[#]:
```

| Invoice Number | Amount |
|---|---|
| 601 | 299.1730 |
| 840 | 294.8900 |
| 218 | 291.5145 |
| 489 | 281.1000 |
| 180 | 275.2080 |
| 643 | 262.0310 |
| 743 | 260.2600 |
| 11 | 259.8605 |
| 468 | 259.4025 |
| 260 | 257.3760 |

对于最低值，你可以改用 `nsmallest()` 函数：

```
In[#]:

# 检索销售额最低的后 10 条记录
bottom_10_sales = q1.nsmallest(10, "Amount")
bottom_10_sales

Out[#]:
```

| Invoice Number | Amount |
|---|---|
| 203 | 2.0720 |
| 422 | 2.0720 |
| 168 | 2.2015 |
| 406 | 2.2015 |
| 663 | 2.2015 |
| 600 | 2.3310 |
| 247 | 2.5900 |
| 924 | 2.5900 |
| 269 | 4.0480 |
| 547 | 4.0480 |

##### 2. 重命名列或行

你可以使用 `rename()` 方法，通过指定 `columns` 或 `index` 参数来重命名列或行。其语法为 `{"旧名称": "新名称", ...}`：

```python
# 重命名列
df_renamed_cols = df.rename(columns={"A": "Col_A", "B": "Col_B"}) # 重命名列 A 和 B

# 重命名行
df_renamed_rows = df.rename(index={"row1": "First", "row2": "Second"}) # 重命名行 row1 和 row2

print(df_renamed_cols, "\n") # 添加 "\n" 以打印换行
print(df_renamed_rows)
```

```
   Col_A  Col_B   C   D   E
row1      1      6  11  16  21
row2      2      7  12  17  22
row3      3      8  13  18  23
row4      4      9  14  19  24
row5      5     10  15  20  25

       A   B   C   D   E
First   1   6  11  16  21
Second  2   7  12  17  22
row3    3   8  13  18  23
row4    4   9  14  19  24
row5    5  10  15  20  25
```

##### 3. 删除行或列

你可以使用 `drop()` 方法，通过指定 `axis` 参数（0 表示行，1 表示列）来删除行或列：

```python
# 删除一列
df_drop_col = df.drop("B", axis=1)

# 删除一行
df_drop_row = df.drop("row2", axis=0) # 删除行时，可以省略 axis = 0，因为它是默认值

print(df_drop_col, "\n")
print(df_drop_row)
```

```
    A   C   D   E
row1  1  11  16  21
row2  2  12  17  22
row3  3  13  18  23
row4  4  14  19  24
row5  5  15  20  25

    A   B   C   D   E
row1  1   6  11  16  21
row3  3   8  13  18  23
row4  4   9  14  19  24
row5  5  10  15  20  25
```

在此示例中，我们通过指定 `axis=1` 从结果 DataFrame 中删除了 "C" 列。如果你不提供 `axis` 参数或将其设置为 0（默认值），Pandas 将尝试删除具有指定标签的行，如果标签与任何行索引不匹配，则可能会引发错误。

##### 4. 重新索引

重新索引允许你更改 DataFrame 的索引。它可以用来改变行或列的顺序。

```python
# 重新索引行
df_reindexed_rows = df.reindex(["row3", "row1", "row2", "row4",
"row5"]) # 重新索引行时，可以省略 index = []，因为它是默认值

# 重新索引列
df_reindexed_cols = df.reindex(columns = ["B", "A", "C", "D", "E"]) #
重新索引列时，需要指定 columns = []

print(df_reindexed_rows, "\n")
print(df_reindexed_cols)
```

```
    A   B   C   D   E
row3  3   8  13  18  23
row1  1   6  11  16  21
row2  2   7  12  17  22
row4  4   9  14  19  24
row5  5  10  15  20  25

    B   A   C   D   E
row1  6   1  11  16  21
row2  7   2  12  17  22
row3  8   3  13  18  23
row4  9   4  14  19  24
row5 10   5  15  20  25
```

##### 5. 添加新列和行

你可以通过赋值或对现有列（行）执行操作来添加新列（或行），或者直接赋值 `None` 来创建一个空白列或行。

```python
# 创建 df DataFrame 的副本
df_c = df.copy()

# 基于现有列添加新列
df_c["F"] = df_c["A"] + df_c["B"]

print(df_c)
```

```
       A   B   C   D   E   F
row1   1   6  11  16  21   7
row2   2   7  12  17  22   9
row3   3   8  13  18  23  11
row4   4   9  14  19  24  13
row5   5  10  15  20  25  15
```

```python
# 基于现有行添加新行
df_c.loc["row6"] = df_c.loc["row1"] + df_c.loc["row2"]

print(df_c)
```

```
       A   B   C   D   E   F
row1   1   6  11  16  21   7
row2   2   7  12  17  22   9
row3   3   8  13  18  23  11
row4   4   9  14  19  24  13
row5   5  10  15  20  25  15
row6   3  13  23  33  43  16
```

```python
# 使用 None 添加一个新的空白行
df_c.loc["row7"] = None

print(df_c)
```

```
       A     B     C     D     E     F
row1  1.0   6.0  11.0  16.0  21.0   7.0
row2  2.0   7.0  12.0  17.0  22.0   9.0
row3  3.0   8.0  13.0  18.0  23.0  11.0
row4  4.0   9.0  14.0  19.0  24.0  13.0
row5  5.0  10.0  15.0  20.0  25.0  15.0
row6  3.0  13.0  23.0  33.0  43.0  16.0
row7  NaN   NaN   NaN   NaN   NaN   NaN
```

```python
df
```

| | A | B | C | D | E |
|---|---|---|---|---|---|
| **row1** | 1 | 6 | 11 | 16 | 21 |
| **row2** | 2 | 7 | 12 | 17 | 22 |
| **row3** | 3 | 8 | 13 | 18 | 23 |
| **row4** | 4 | 9 | 14 | 19 | 24 |
| **row5** | 5 | 10 | 15 | 20 | 25 |

##### 6. 数据排序

你可以根据一个或多个列的值对 DataFrame 的行进行排序：

```python
# 按列 "A" 排序
df_sorted = df.sort_values(by="A", ascending=False)

print(df_sorted)
```

```
      A   B   C   D   E
row5   5  10  15  20  25
row4   4   9  14  19  24
row3   3   8  13  18  23
row2   2   7  12  17  22
row1   1   6  11  16  21
```

##### 7. 数据筛选

你可以根据条件筛选行，这种技术称为布尔索引。我们在第 1 章中已经见过一次，我们将在第 7 章中更详细地探讨这一点。

```python
# 筛选列 "A" 中值大于 3 的行
filtered_df = df[df["A"] > 3]

print(filtered_df)
```

```
      A   B   C   D   E
row4   4   9  14  19  24
row5   5  10  15  20  25
```

正如本笔记中介绍的，Pandas 提供了大量强大且用户友好的函数，远不止上述介绍的那些。在引言章节中，我们强调本书采用了 **Teachable Moment** 方法。该策略在应用的上下文中引入概念。我们将在后续章节中探索更多功能，使你的学习之旅更具相关性和实践性。

**问题 2：哪个产品最受欢迎？最受欢迎的前 3 个产品是什么？当你使用不同的“受欢迎程度”衡量标准（如交易数量、销售数量或总销售额）时，你的答案会改变吗？**

为了解决问题 2，我们首先创建一个以“Item”为索引的数据透视表，使用“count”和“sum”分别对每个商品的“Quantity”和“Extension - Discounted”进行聚合：

```python
q2 = pd.pivot_table(sales, values=["Quantity", "Extension - Discounted"], index="Item", aggfunc=["count","sum"])
q2
```

| | count | | sum | |
|---|---|---|---|---|
| | Extension - Discounted | Quantity | Extension - Discounted | Quantity |
| **Item** | | | | |
| **Backpack** | 127 | 127 | 9567.285 | 254 |
| **Baseball Cap** | 125 | 125 | 1575.639 | 249 |
| **Gloves** | 132 | 132 | 5312.460 | 271 |
| **Greeting Card** | 131 | 131 | 1240.206 | 273 |
| **Handbag** | 106 | 106 | 3549.762 | 223 |
| **Hat** | 125 | 125 | 7205.256 | 242 |
| **Hoodie** | 130 | 130 | 9372.275 | 243 |
| **Jacket** | 126 | 126 | 9428.188 | 246 |
| **Keychain** | 118 | 118 | 3794.944 | 230 |
| **Magnet** | 105 | 105 | 3286.710 | 188 |
| **Mug** | 130 | 130 | 10041.984 | 247 |
| **Notebook** | 131 | 131 | 11408.120 | 278 |
| **Pen** | 133 | 133 | 10079.748 | 271 |
| **Scarf** | 128 | 128 | 2721.328 | 273 |
| **Stuffed Mascot** | 148 | 148 | 680.652 | 293 |
| **T-Shirt** | 121 | 121 | 3158.735 | 246 |

尽管这种方法很简洁，但 values 和 aggfunc 的二对二组合会产生三个小问题：1) 在 q2 的列中创建了不需要的层次化索引（也称为 MultiIndex）；2) 计数函数被调用了两次，导致列重复；3) 第 1 级索引（第二级）包含重复的列标签。

1.  移除 MultiIndex：
要移除不需要的第 0 级索引，我们可以使用 `droplevel(n)` 函数，其中 n 指定要删除的 MultiIndex 的级别。在本例中，我们想移除第 0 级索引：

```python
q2.columns = q2.columns.droplevel(0)
q2
```

| | Extension - Discounted | Quantity | Extension - Discounted | Quantity |
|---|---|---|---|---|
| Item | | | | |
| Backpack | 127 | 127 | 9567.285 | 254 |
| Baseball Cap | 125 | 125 | 1575.639 | 249 |
| Gloves | 132 | 132 | 5312.460 | 271 |
| Greeting Card | 131 | 131 | 1240.206 | 273 |
| Handbag | 106 | 106 | 3549.762 | 223 |
| Hat | 125 | 125 | 7205.256 | 242 |
| Hoodie | 130 | 130 | 9372.275 | 243 |
| Jacket | 126 | 126 | 9428.188 | 246 |
| Keychain | 118 | 118 | 3794.944 | 230 |
| Magnet | 105 | 105 | 3286.710 | 188 |
| Mug | 130 | 130 | 10041.984 | 247 |
| Notebook | 131 | 131 | 11408.120 | 278 |
| Pen | 133 | 133 | 10079.748 | 271 |
| Scarf | 128 | 128 | 2721.328 | 273 |
| Stuffed Mascot | 148 | 148 | 680.652 | 293 |
| T-Shirt | 121 | 121 | 3158.735 | 246 |

2.  重命名列标签：
当处理重复的列标签时，你不能使用 `rename()` 来只更改一个特定的列，因为它会修改所有具有相同标签。相反，应直接使用列的位置（索引）来定位它。例如，如果你想重命名 `q2` 中的第二列（索引为一），可以这样分配新标签：

```
In[#]:

q2.columns.values[1] = "Count"
q2

Out[#]:
```

| | Extension - Discounted | Count | Extension - Discounted | Quantity |
|---|---|---|---|---|
| **Item** | | | | |
| **Backpack** | 127 | 127 | 9567.285 | 254 |
| **Baseball Cap** | 125 | 125 | 1575.639 | 249 |
| **Gloves** | 132 | 132 | 5312.460 | 271 |
| **Greeting Card** | 131 | 131 | 1240.206 | 273 |
| **Handbag** | 106 | 106 | 3549.762 | 223 |
| **Hat** | 125 | 125 | 7205.256 | 242 |
| **Hoodie** | 130 | 130 | 9372.275 | 243 |
| **Jacket** | 126 | 126 | 9428.188 | 246 |
| **Keychain** | 118 | 118 | 3794.944 | 230 |
| **Magnet** | 105 | 105 | 3286.710 | 188 |
| **Mug** | 130 | 130 | 10041.984 | 247 |
| **Notebook** | 131 | 131 | 11408.120 | 278 |
| **Pen** | 133 | 133 | 10079.748 | 271 |
| **Scarf** | 128 | 128 | 2721.328 | 273 |
| **Stuffed Mascot** | 148 | 148 | 680.652 | 293 |
| **T-Shirt** | 121 | 121 | 3158.735 | 246 |

使用相同的方法，我们将第一列重命名为“Redundant”，第三列重命名为“Total Sales”，第四列重命名为“Quantity Sold”：

```
In[#]:

q2.columns.values[0] = "Redundant"
q2.columns.values[2] = "Total Sales"
q2.columns.values[3] = "Quantity Sold"
q2
```

| | Redundant | Count | Total Sales | Quantity Sold |
|---|---|---|---|---|
| Item | | | | |
| Backpack | 127 | 127 | 9567.285 | 254 |
| Baseball Cap | 125 | 125 | 1575.639 | 249 |
| Gloves | 132 | 132 | 5312.460 | 271 |
| Greeting Card | 131 | 131 | 1240.206 | 273 |
| Handbag | 106 | 106 | 3549.762 | 223 |
| Hat | 125 | 125 | 7205.256 | 242 |
| Hoodie | 130 | 130 | 9372.275 | 243 |
| Jacket | 126 | 126 | 9428.188 | 246 |
| Keychain | 118 | 118 | 3794.944 | 230 |
| Magnet | 105 | 105 | 3286.710 | 188 |
| Mug | 130 | 130 | 10041.984 | 247 |
| Notebook | 131 | 131 | 11408.120 | 278 |
| Pen | 133 | 133 | 10079.748 | 271 |
| Scarf | 128 | 128 | 2721.328 | 273 |
| Stuffed Mascot | 148 | 148 | 680.652 | 293 |
| T-Shirt | 121 | 121 | 3158.735 | 246 |

3. 删除“Redundant”列：
现在我们可以使用 `drop()` 删除“Redundant”列。我们已经演示了重新赋值的方法来应用修改并将其保存到原始 DataFrame 本身，例如 `q2 = q2.drop()`。或者，你可以在 `drop()` 方法中将 `inplace` 参数设置为 True，以直接修改原始 DataFrame：

```
q2.drop(columns = "Redundant", inplace = True)
q2
```

170 ■ Python for Excel Users

```
Out[#]:
```

| Item | Count | Total Sales | Quantity Sold |
| :--- | :--- | :--- | :--- |
| Backpack | 127 | 9567.285 | 254 |
| Baseball Cap | 125 | 1575.639 | 249 |
| Gloves | 132 | 5312.460 | 271 |
| Greeting Card | 131 | 1240.206 | 273 |
| Handbag | 106 | 3549.762 | 223 |
| Hat | 125 | 7205.256 | 242 |
| Hoodie | 130 | 9372.275 | 243 |
| Jacket | 126 | 9428.188 | 246 |
| Keychain | 118 | 3794.944 | 230 |
| Magnet | 105 | 3286.710 | 188 |
| Mug | 130 | 10041.984 | 247 |
| Notebook | 131 | 11408.120 | 278 |
| Pen | 133 | 10079.748 | 271 |
| Scarf | 128 | 2721.328 | 273 |
| Stuffed Mascot | 148 | 680.652 | 293 |
| T-Shirt | 121 | 3158.735 | 246 |

##### • 旁注 – `inplace` 参数

在 Pandas 中，`inplace` 参数用于多个方法中，以控制操作是修改原始 DataFrame 或 Series，还是返回一个包含修改的新对象。当 `inplace=True` 时，操作是就地执行的，意味着原始对象被直接修改。当 `inplace=False`（这是默认值）时，该方法返回一个包含修改的新对象，而原始对象保持不变。

以下是一些使用 `inplace` 参数的 Pandas 方法示例：

- 1. `rename()`：更改 DataFrame 的轴标签（索引或列）。
- 2. `drop()`：从行或列中删除指定的标签。
- 3. `reindex()`：重置 DataFrame 的索引。
- 4. `sort_values()`：按值对 DataFrame 或 Series 进行排序。
- 5. `fillna()`：填充 DataFrame 或 Series 中的缺失值（NaN）。
- 6. `drop_duplicates()`：从 DataFrame 中删除重复的行。

请注意，Pandas 社区中已经有关于弃用 `inplace` 参数的讨论，因为它存在代码清晰度和一致性方面的问题。通常，建议使用默认行为（inplace=False），并在必要时将结果赋值给新变量或覆盖原始变量。

现在，我们可以简单地使用 `sort_values()` 结合 `nlargest()` 来回答 Q2：

```
In[#]:
##### 按“Count”列排序并取前3名
q2 = q2.sort_values(by="Count", ascending=False)
q2_top3_count = q2.nlargest(3, "Count")
print(q2_top3_count)

Out[#]:
          Count  Total Sales  Quantity Sold
Item
Stuffed Mascot    148      680.652            293
Pen              133    10079.748            271
Gloves           132     5312.460            271

In[#]:
##### 按“Total Sales”列排序并取前3名
q2 = q2.sort_values(by="Total Sales", ascending=False)
q2_top3_sales = q2.nlargest(3, "Total Sales")
print(q2_top3_sales)

Out[#]:
          Count  Total Sales  Quantity Sold
Item
Notebook       131    11408.120            278
Pen            133    10079.748            271
Mug            130    10041.984            247

In[#]:
##### 按“Quantity Sold”列排序并取前3名
q2 = q2.sort_values(by="Quantity Sold", ascending=False)
q2_top3_quantity = q2.nlargest(3, "Quantity Sold")
print(q2_top3_quantity)

Out[#]:
          Count  Total Sales  Quantity Sold
Item
Stuffed Mascot    148      680.652            293
Notebook       131    11408.120            278
Scarf          128     2721.328            273
```

##### Q3：创建一个饼图，显示总金额最高的前10种产品。

为了解决 Q3，我们可以稍微修改查找销售额最高的前3种产品的代码：

172 ■ Python for Excel Users

```
In[#]:

# 删除“Count”和“Quantity Sold”列
q3 = q2.drop(columns = ["Count", "Quantity Sold"])
q3.columns

Out[#]:

Index(["Total Sales"], dtype="object")

In[#]:

# 按“Total Sales”列排序并取前10名

q3 = q3.sort_values(by="Total Sales", ascending=False)
q3 = q3.nlargest(10, "Total Sales")
print(q3)

Out[#]:

          Total Sales
Item                 
Notebook  11408.120
Pen       10079.748
Mug       10041.984
Backpack   9567.285
Jacket     9428.188
Hoodie     9372.275
Hat        7205.256
Gloves     5312.460
Keychain   3794.944
Handbag    3549.762
```

现在，你可以使用 Pandas 的 `plot()` 函数快速生成饼图。Pandas 的 `plot()` 为每种图表类型提供了不同的参数，类似于 Excel 的图表格式设置面板。你只需要为这些参数分配适当的值。要创建一个带有阴影效果、切片分离和百分比数据标签的饼图，你需要使用以下参数：

- 1. kind = “pie”：使用 `kind` 参数，你可以使用 `plot()` 创建许多不同的图表类型，包括折线图（默认）、饼图、条形图、水平条形图（barh）、直方图（hist）、箱线图（box）、散点图（scatter）等。
- 2. figsize = (5, 5)：定义图表的尺寸（以英寸为单位）。这里，它创建了一个宽度和高度均为五英寸的图表。
- 3. title = “Sales by Product”：为图表添加标题。在这种情况下，标题将是“Sales by Product”。
- 4. autopct=“%1.1f%%”：格式化饼图上的百分比标签。格式字符串“%1.1f%%”使用 %-格式化（也称为 printf 风格格式化）。这意味着它将显示带有一位小数的百分比，后跟一个百分号。
- 5. shadow = True：为饼图添加阴影效果，使其具有 3D 外观，并使切片在视觉上更加明显。
- 6. explode = explode：这用于“分离”饼图的一个或多个切片以示强调。explode 参数通常是一个值列表，其中每个值对应一个特定切片应从中心拉出的距离。例如，`explode = [0, 0.1, 0, 0]` 会将第二个切片稍微（切片长度的 10%）拉离饼图。
- 7. ylabel = "": 通过将其设置为空字符串来移除 y 轴标签（默认标签是列标签，但饼图通常不需要它）。这使得图表更简洁，没有不必要的标签。

# • 旁注 – %-格式化

“%1.1f%%”的分解：

- 1. %：这是占位符，告诉 Python 你将插入一个值或变量。
- 2. 1.1：小数点前的 1 是输出字段的最小宽度。在这种情况下，这意味着数字在小数点前至少占用一个字符空间。然而，如果数字更大，将自动使用更多空间。小数点后的 .1 指定精度，意味着小数点后将有一位数字。
- 3. f：这表示浮点数，指定数字将被格式化为浮点数（带小数点的数字）。
- 4. %%：双 %% 用于显示字面百分号（%）。如果你使用单个 %，Python 会将其解释为格式字符串的一部分（变量或值的占位符）。双百分号将其转义，意味着输出将显示单个 % 符号。

虽然 Python 现在提供了更现代的字符串格式化方法（`str.format()` 和 f-strings），但 %-格式化风格仍然被广泛使用，特别是在需要格式化数字或字符串的函数参数中，例如图表。我们将在后续章节中，当有合适的学习机会时，探讨 `str.format()` 和 f-strings。

##### Q4：创建一个柱状图，比较每家门店的利润率和销售额。

为了解决 Q4，我们首先创建一个数据透视表，以“门店名称”为索引，使用“求和”来汇总每家门店的“利润率”和“扩展项 - 折后金额”数据：

```python
In[#]:
q4 = pd.pivot_table(sales, values=["Margin", "Extension - Discounted"], index="Store Name", aggfunc="sum")
q4
Out[#]:
```

| | Extension - Discounted | Margin |
|---|---|---|
| **Store Name** | | |
| **East** | 23126.8215 | 7599.3715 |
| **North** | 21546.2335 | 6943.7035 |
| **South** | 24775.2655 | 8043.5455 |
| **West** | 22974.9715 | 7475.4115 |

然后，我们重命名列，使其更准确地反映 Q4 的上下文：

```python
In[#]:
q4 = q4.rename(columns = {"Extension - Discounted": "Sales"})
q4
Out[#]:
```

| | Sales | Margin |
|---|---|---|
| **Store Name** | | |
| **East** | 23126.8215 | 7599.3715 |
| **North** | 21546.2335 | 6943.7035 |
| **South** | 24775.2655 | 8043.5455 |
| **West** | 22974.9715 | 7475.4115 |

柱状图通常需要较少的特殊参数，因为 Pandas 的 `plot()` 方法会自动使用索引作为 x 轴，数值列作为 y 值。但是，如果你需要更多控制——例如绘制特定列——你可以指定 `x=` 或 `y=` 参数来自定义图表。

```python
In[#]:
q4.plot(kind = "bar", figsize = (5, 5), title = "Sales and Margin by Store")
Out[#]:
<Axes: title={'center': 'Sales and Margin by Store'}, xlabel='Store Name'>
```

![](img/3b5ae3913594851f876e289e0b3b5e2a_181_0.png)

```python
In[#]:
# 仅指定 Margin 列作为 y 值
q4.plot(kind = "bar", y = "Margin", figsize = (5, 5), title = "Sales and Margin by Store")
Out[#]:
<Axes: title={'center': 'Sales and Margin by Store'}, xlabel="Store Name">
```

![](img/3b5ae3913594851f876e289e0b3b5e2a_182_0.png)

你可以通过将 `kind` 参数设置为 `barh` 来创建水平柱状图：

```python
In[#]:
q4.plot(kind = "barh", figsize = (5, 5), title = "Sales and Margin by Store")
Out[#]:
<Axes: title={'center': 'Sales and Margin by Store'}, ylabel="Store Name">
```

![](img/3b5ae3913594851f876e289e0b3b5e2a_183_0.png)

##### Q5：创建一个折线图，比较每家门店在过去三个月的销售额。

处理日期和时间数据对于企业根据趋势做出明智决策至关重要。虽然 Python 没有内置的日期和时间数据类型，但 Pandas 为包含日期时间数据的 DataFrame 列（或 Series）提供了 `dt` 访问器。这个访问器可以方便地访问各种日期时间属性和方法。例如，`dt.day`、`dt.month` 和 `dt.year` 可以直接返回日、月和年的数字：

```python
In[#]:
sales["Date"].dt.day, sales["Date"].dt.month, sales["Date"].dt.year
Out[#]:
(0       1
 1       1
 2       1
 3       1
 4       1
  ..
 2011   31
 2012   31
 2013   31
 2014   31
 2015   31
Name: Date, Length: 2016, dtype: int32,
0       1
1       1
2       1
3       1
4       1
..
2011    3
2012    3
2013    3
2014    3
2015    3
Name: Date, Length: 2016, dtype: int32,
0       2023
1       2023
2       2023
3       2023
4       2023
...
2011    2023
2012    2023
2013    2023
2014    2023
2015    2023
Name: Date, Length: 2016, dtype: int32)
```

因此，我们可以使用 `dt.month` 从“Date”列中获取月份编号，并将结果保存到一个 Series 中，如下所示：

```python
In[#]:
month = sales["Date"].dt.month
month
Out[#]:
0       1
1       1
2       1
3       1
4       1
..
2011    3
2012    3
2013    3
2014    3
2015    3
Name: Date, Length: 2016, dtype: int32
```

由于 `month` Series 与 sales DataFrame 共享相同的索引，我们可以创建一个以 `month` 为索引的数据透视表，使用“求和”来汇总每家门店的“扩展项 - 折后金额”数据：

```python
In[#]:
q5 = pd.pivot_table(sales, values="Extension - Discounted", index=month, columns = "Store Name", aggfunc="sum")
q5
Out[#]:
```

| Store Name | East | North | South | West |
|---|---|---|---|---|
| Date | | | | |
| 1 | 7558.5825 | 7108.6790 | 8971.0660 | 7043.7110 |
| 2 | 7033.2535 | 6441.9285 | 7490.5355 | 8162.8765 |
| 3 | 8534.9855 | 7995.6260 | 8313.6640 | 7768.3840 |

显然，索引列的当前名称“Date”并不合适。你可以使用 `index.name` 来重命名它：

```python
In[#]:
q5.index.name = "Month"
q5
Out[#]:
```

| Store Name | East | North | South | West |
|---|---|---|---|---|
| Month | | | | |
| 1 | 7558.5825 | 7108.6790 | 8971.0660 | 7043.7110 |
| 2 | 7033.2535 | 6441.9285 | 7490.5355 | 8162.8765 |
| 3 | 8534.9855 | 7995.6260 | 8313.6640 | 7768.3840 |

对于日期表示，使用整数并不常见。相反，人们通常更喜欢看到月份名称。一种常见的方法是使用字典将整数代码映射到其对应的月份名称：

```python
In[#]:
# 用于将月份编号映射到名称的字典
month_map = {
    1: "January", 2: "February", 3: "March", 4: "April", 5: "May", 6: "June",
    7: "July", 8: "August", 9: "September", 10: "October", 11: "November", 12: "December"
}
```

然后，使用 Pandas 的 `map()` 函数，你可以将 `q5.index` 中的整数映射到 `month_map` 字典中定义的月份名称：

```python
In[#]:
q5.index = q5.index.map(month_map)
q5
Out[#]:
```

| Store Name | East | North | South | West |
| :--- | :--- | :--- | :--- | :--- |
| **Month** | | | | |
| **January** | 7558.5825 | 7108.6790 | 8971.0660 | 7043.7110 |
| **February** | 7033.2535 | 6441.9285 | 7490.5355 | 8162.8765 |
| **March** | 8534.9855 | 7995.6260 | 8313.6640 | 7768.3840 |

##### 附注 – Pandas 的 `map()`

在 Pandas 中，`map()` 是一个 Series 方法，用于根据字典、函数或另一个 Series，将 Series（或 DataFrame 列）中的值映射到新值。它通常用于通过应用字典或函数进行映射来转换或替换列中的值。我们将在后续章节中看到更多 `map()` 的示例。

现在，使用修改后的 `q5`，我们可以调用 `plot()` 来快速创建如下折线图：

```python
In[#]:
q5.plot(kind = "line", title="Monthly Sales", marker="o")
Out[#]:
<Axes: title={"center": "Monthly Sales"}, xlabel="Month">
```

# Monthly Sales

![](img/3b5ae3913594851f876e289e0b3b5e2a_187_0.png)

最后一个参数 `marker` 指定了线上的每个数据点，这对于区分数据点或聚类很有用。在 Pandas 中，你可以使用几种常见的标记选项。在 Pandas 中，你有以下常见的标记选项：

```
"o": 圆形
"^": 上三角
"v": 下三角
"s": 正方形
"D": 菱形
"*": 星形
"x": X形
```

鼓励你自己尝试一下。

##### Q6：开发一个热力图，分析每家门店在过去三个月的销售表现。

Pandas 的 `plot()` 方法不包含内置的热力图函数，但你可以使用 Seaborn（它建立在 Matplotlib 之上）来创建热力图。

##### 附注 – Matplotlib 和 Seaborn

Seaborn 是一个流行的数据可视化 Python 库，它建立在 Python 的基础绘图库 Matplotlib 之上。Seaborn 通过提供更高级的接口、更具视觉吸引力的默认主题以及易于使用的常见图表类型函数，对 Matplotlib 进行了改进。例如，Seaborn 的 `heatmap()` 函数使得生成高级热力图变得容易。你可以轻松地为每个单元格添加注释，或使用不同的颜色映射。

##### 安装 Matplotlib 和 Seaborn

如果这是你第一次使用 Matplotlib 和 Seaborn，你需要在导入库之前使用 pip 安装它们。Matplotlib 和 Seaborn 都不是标准 Python 库的一部分，因此必须单独安装：

```python
In[#]:
pip install matplotlib seaborn
Out[#]:
Requirement already satisfied: matplotlib in /opt/anaconda3/lib/python3.12/site-packages (3.9.2)
Requirement already satisfied: seaborn in /opt/anaconda3/lib/python3.12/site-packages (0.13.2)
Requirement already satisfied: contourpy>=1.0.1 in /opt/anaconda3/lib/python3.12/site-packages (from matplotlib) (1.2.0)
Requirement already satisfied: cycler>=0.10 in /opt/anaconda3/lib/python3.12/site-packages (from matplotlib) (0.11.0)
Requirement already satisfied: fonttools>=4.22.0 in /opt/anaconda3/lib/python3.12/site-packages (from matplotlib) (4.51.0)
Requirement already satisfied: kiwisolver>=1.3.1 in /opt/anaconda3/lib/python3.12/site-packages (from matplotlib) (1.4.4)
Requirement already satisfied: numpy>=1.23 in /opt/anaconda3/lib/python3.12/site-packages (from matplotlib) (1.26.4)
Requirement already satisfied: packaging>=20.0 in /opt/anaconda3/lib/python3.12/site-packages (from matplotlib) (24.1)
Requirement already satisfied: pillow>=8 in /opt/anaconda3/lib/python3.12/site-packages (from matplotlib) (10.4.0)
Requirement already satisfied: pyparsing>=2.3.1 in /opt/anaconda3/lib/python3.12/site-packages (from matplotlib) (3.1.2)
Requirement already satisfied: python-dateutil>=2.7 in /opt/anaconda3/lib/python3.12/site-packages (from matplotlib) (2.9.0.post0)
Requirement already satisfied: pandas>=1.2 in /opt/anaconda3/lib/python3.12/site-packages (from seaborn) (2.2.2)
Requirement already satisfied: pytz>=2020.1 in /opt/anaconda3/lib/python3.12/site-packages (from pandas>=1.2->seaborn) (2024.1)
```

现在，你可以导入这两个库了。对于 Matplotlib，我们只导入其 `pyplot` 模块，它包含了绘图所需的基本函数，而不是导入整个库。

```python
import matplotlib.pyplot as plt
import seaborn as sns
```

**注意：** 如果库在安装后无法成功导入，你可能需要重启内核以重新加载所有模块，可以使用 Jupyter 功能区上的 `restart` 图标，或者转到 Jupyter 中的“Kernel”菜单并选择“Restart”。

在下面的示例中，我们使用 `hot`、`viridis`、`coolwarm` 来生成各种颜色图（cmap 参数）。其他一些颜色图选项包括 "cool"、"magma"、"plasma"、"inferno"、"cubehelix"、"Blues"、"Greens" 等。欢迎你尝试它们。我们还使用 `annot=True` 为热力图中的每个 `square` 单元格添加注释（即 Excel 术语中的“数据标签”）。每个注释表示单元格的值，并通过 `fmt=".2f"` 格式化为保留两位小数的浮点数：

```python
sns.heatmap(q5, cmap="hot", square=True, annot=True, fmt=".2f")
plt.show()
sns.heatmap(q5, cmap="viridis", square=True, annot=True, fmt=".2f")
plt.show()
sns.heatmap(q5, cmap="coolwarm", square=True, annot=True, fmt=".2f")
plt.show()
```

![](img/3b5ae3913594851f876e289e0b3b5e2a_190_0.png)

![](img/3b5ae3913594851f876e289e0b3b5e2a_190_1.png)

![](img/3b5ae3913594851f876e289e0b3b5e2a_191_0.png)

- **旁注 – 是否使用 show()？**
你已经看到上面的代码片段中出现了 `plt.show()`。当你调用 `plt.show()` 时，它会显示你在调用之前定义的所有图形及其关联的绘图。值得注意的是，在像 Jupyter Notebooks 这样的交互式环境中，绘图行为略有不同：绘图在创建时就会立即显示，因此 `plt.show()` 并非总是必需的。

在这些环境中，当你创建一个绘图时，它会自动显示，无需调用 `plt.show()`。这通常被称为内联绘图，因为绘图会直接出现在笔记本中。

然而，如果你想在单个 Jupyter 单元格中创建多个绘图，如上面的代码片段所示，你应该在每个绘图后调用 `plt.show()` 以立即显示它。否则，绘图会重叠在单个图形中，导致意外结果。在下面的示例中，只显示了最终的“coolwarm”热力图，因为前两个绘图被它覆盖了：

```python
sns.heatmap(q5, cmap="hot", square=True, annot=True, fmt=".2f")
sns.heatmap(q5, cmap="viridis", square=True, annot=True, fmt=".2f")
sns.heatmap(q5, cmap="coolwarm", square=True, annot=True, fmt=".2f")
```

![](img/3b5ae3913594851f876e289e0b3b5e2a_192_0.png)

如果你想交换绘图中的行和列，可以利用 `transpose()` 方法或 Pandas 的 `T` 属性。在 Pandas 中，`T` 属性是 `transpose()` 的缩写。它用于转置 DataFrame，这意味着它会交换行和列。当你需要改变数据的方向以进行进一步处理时，此操作特别有用。请注意，`T` 属性等效于在 DataFrame 上调用 `transpose()` 方法：

```python
sns.heatmap(q5.T, cmap="viridis", square=True, annot=True, fmt=".2f") # 为每个单元格添加注释并使用不同的颜色图
plt.show()
```

![](img/3b5ae3913594851f876e289e0b3b5e2a_193_0.png)

#### 4.5.4 模块化编程的力量

我们想用本章的最后一个例子来展示 Python 模块化编程的力量。大多数编程语言支持（并且实际上推荐）程序员使用模块化方法开发应用程序。模块化编程意味着将程序分离成独立的片段或构建块，每个片段都包含执行可重用功能所需的所有部分。

在 Python 中，模块可以被视为一段可重用的代码，可以导入并在其他 Python 程序中使用。具体来说，模块是一个包含 Python 代码的文件，定义了函数、类和其他对象，这些可以在 Python 程序中使用。请注意，文件可以有任何名称，但必须以 .py 扩展名结尾。

例如，你可以打开补充材料中的 `piechart.py` 文件。该文件定义了一个名为 `pie_plotting()` 的函数，该函数使用三个参数生成饼图：(df, dim, value)：

```python
import pandas as pd
import matplotlib.pyplot as plt

def pie_plotting(df, dim, value):
    pivot = pd.pivot_table(df, values=value, index=dim, aggfunc="sum")
    pivot[value].plot(kind = "pie", figsize = (5, 5), title = value + " - " + dim, autopct = "%1.1f%%",
                      shadow = True, ylabel = "")
    plt.show()
```

##### 创建和调用函数

在 Python 中，模块（或 .py 文件）中的构建块是一个函数，它以关键字 `def` 开头，后跟函数名和/或几个参数，如 `pie_plotting` 示例所示。一旦函数构建完成，你可以通过调用其名称并传递必要的参数（你分配给参数的值）来运行它。然后函数将执行其内部的代码或返回一些数据作为结果。如果你有一些使用 Excel 函数的经验，你可能知道函数如何接受输入参数并返回结果。在 Excel 中，我们将函数视为黑匣子，因为我们不需要知道函数的设计细节。但在 Python 中，你可以使用 Python 语句来定义自己的函数。

`pie_plotting` 函数接受三个参数，并使用它们来：1) 创建数据透视表，2) 根据 `value` 参数指定的数值列生成饼图，3) 调用 `plt.show()` 显示图表。现在，该模块已准备好被导入。

下面我们导入位于本地 `piechart.py` 文件中的 `piechart` 模块，并使用额外的 `from` 子句导入其唯一的函数：`pie_plotting`：

```python
from piechart import pie_plotting
```

现在，我们可以调用 `pie_plotting()`，因为它是一个本地定义的函数。首先，我们定义两个列表：第一个包含三个维度列名 ["Store Name", "Name", "Item"]，可用作数据透视表中的索引；第二个包含两个数值列名 ["Margin", "Extension - Discounted"]，用作数据透视表中的值。接下来，我们创建一个嵌套的 `for` 循环，将 6 种（3×2）索引和值的组合，连同销售 DataFrame，传递给 `pie_plotting()`，以自动化创建所有可能的饼图：

```python
dimensions = ["Store Name", "Name", "Item"]
values = ["Margin", "Extension - Discounted"]
for dim in dimensions:
    for value in values:
        pie_plotting(sales, dim, value)
```

![](img/3b5ae3913594851f876e289e0b3b5e2a_195_0.png)

![](img/3b5ae3913594851f876e289e0b3b5e2a_195_1.png)

![](img/3b5ae3913594851f876e289e0b3b5e2a_196_0.png)

![](img/3b5ae3913594851f876e289e0b3b5e2a_196_1.png)

![](img/3b5ae3913594851f876e289e0b3b5e2a_197_0.png)

![](img/3b5ae3913594851f876e289e0b3b5e2a_197_1.png)

### 4.6 讨论

在本章中，你学习了如何使用 Excel 的图表功能和 Pandas 的绘图方法。一些关键比较总结如下：

1. 易用性：
    1) Excel：Excel 非常用户友好，具有点击式界面。通过选择数据并从菜单中选择图表类型，可以快速创建饼图、条形图和折线图等图表。但是，创建复杂或重复的图表需要为每个图表执行手动步骤，这可能会变得繁琐。
    2) Pandas：Pandas 的绘图方法基于代码，与 Excel 的图形界面相比，对初学者来说不够直观。然而，一旦掌握，它们可以更快地创建图表，尤其是在处理较大数据集或自动化重复任务时。

2. 自动化和可重用性：
    1) Excel：Excel 需要手动步骤来创建每个图表。虽然你可以复制粘贴类似的图表或使用模板，但没有复杂的 VBA 脚本，自动化重复的图表创建是有限的。为更新的数据集重现相同的图表也需要手动干预。
    2) Pandas：Python 的自动化能力是一个主要优势。通过循环和可重用的函数，你可以轻松生成数十或数百个图表。一旦你编写了一个函数，就可以在新数据上重新运行它，确保一致性并节省大量时间。此外，结合 Seaborn 和 Matplotlib 等库，Pandas 的绘图可以实现复杂的可视化，而这在 Excel 中需要大量手动操作。

3. 可扩展性：
    1) Excel：Excel 能很好地处理中小型数据集，但处理大型数据集时性能会下降。图表更新变慢，处理非常大的数据时可能会崩溃。
    2) Pandas：Pandas 旨在高效处理大型数据集。它可以处理数百万行数据，执行转换并快速生成图表。

4. 自定义和控制：
    1) Excel：Excel 通过其 UI 提供了丰富的格式和图表自定义选项。用户只需点击几下即可自定义颜色、标签、数据点和图例。
    2) Pandas：Pandas 提供基本的自定义，但为了获得更多控制，你可以与 Matplotlib 集成。这使你能够对图表的每个元素进行精细控制，例如标签，网格线、刻度线等，提供了远超Excel的灵活性。

总而言之，Excel用户友好的图表功能非常适合使用小型数据集进行快速、一次性的可视化。另一方面，Pandas的绘图功能在自动化和处理大型数据集方面表现出色，使其在重复性绘图任务中更为高效。Python强大的自动化能力，结合循环、函数以及与Seaborn和Matplotlib等库的集成，为你提供了更大的灵活性和控制力，尤其适用于大型或复杂的可视化任务。

### 4.7 练习

运用本章涵盖的概念，以“Exercise-Ch04.xlsx”作为数据集完成以下练习。

- E1：创建一个条形图，显示采购金额最高的前五名供应商。
- E2：Excel：生成两个饼图，显示产品从高到低的排名，一个基于订单数量，另一个基于订单频率。
- Python：使用for循环生成一系列饼图，根据采购金额和订单数量，对产品、供应商和商店进行从高到低的排名。
  （提示：从本地piechart.py文件中的piechart模块导入pie_plotting函数。）
- E3：开发一个折线图和一个热力图，以可视化和比较每个商店按月分组的随时间变化的采购金额。

# 第5章

## 条件函数与假设分析

在编程中，有三种主要的控制流结构，它们决定了程序如何执行其指令：

1. **顺序流**
   这是最简单的流程，指令按照它们出现的顺序依次执行。每一行代码从上到下顺序运行。这种流程是基础性的，除非被循环或条件重定向，否则都会使用。

2. **循环（或迭代）流**
   循环使得只要特定条件为真，就可以重复执行一组指令。这种流程对于需要重复处理的任务非常有用，例如遍历列表或执行重复计算，直到达到某个条件或终点。常见的循环包括for和while循环。你已经在第3章学习了如何使用for循环。

3. **条件流**
   也称为决策流或控制流，条件流允许程序根据指定的条件在不同的路径之间进行选择。if、else if和else语句（或其他语言中的类似结构）使程序仅在满足特定条件时才执行代码的某些部分。这是本章的主要焦点。

除了构成Python等计算机编程语言逻辑的基础外，顺序、选择和迭代的使用还能够创建各种函数或脚本，这些函数或脚本驱动着许多分析工具（例如Excel、Tableau、Power BI）。这些逻辑流程促进了复杂的分析任务，包括使用条件进行决策的过程以及应用程序内工作流的部分自动化。在本章中，我们将探讨如何在Excel和Python中利用条件流进行决策。

### 5.1 使用书店数据集的条件流

我们将使用“Bookstore-Ch05.xlsx”文件来演示如何在Excel和Python中创建条件流。为简单起见，此工作簿包含两个从原始“Invoice”表中提取的小型工作表：“Item”和“Employee”。在开始练习之前，请花点时间查看这两个工作表。

- Q1：对于在东店工作的员工（使用Store=”ST-001”），将其每周工资提高5%。
- Q2：对于当前周薪在1,050美元至1,100美元之间的员工，将其工资提高3%。对于所有其他员工，加薪5%。
- Q3：对于周薪在1,050美元至1,100美元之间的员工，将其工资提高3%。对于收入低于1,050美元的员工，加薪5%。对于所有其他员工，加薪1%。
- Q4：添加一个名为“Store Name”的新列，使用下表将商店ID与其对应的商店名称匹配：

| Store | Store Name |
|---|---|
| ST-001 | East |
| ST-002 | West |
| ST-003 | North |
| ST-004 | South |

- Q5：Hoodie的毛利率（GMR）为40.01%。假设单位成本不变，计算实现42% GMR所需的标价。

### 5.2 EXCEL

Excel的控制流功能通过**AND()**、**OR()**、**NOT()**和**IF()**等函数实现。这些函数共同为Excel中的逻辑运算和控制流提供了坚实的基础。

#### 1. 逻辑运算符：AND()、OR()和NOT()

这三个函数的名称直观易懂：

- **AND()**和**OR()**使你能够组合多达255个条件。
- **NOT()**简单地对给定条件取反。

这些函数与比较运算符（如=、>和<）一起使用，构成了在Excel中创建逻辑测试的基础。

#### 2. 控制流：IF()

**IF()**函数通过根据逻辑测试的结果执行特定操作来扩展控制流。其语法包括三个关键部分，用逗号分隔：

- **逻辑测试**：要评估的条件，可以包含**AND()**、**OR()**、**NOT()**以及逻辑运算符（如=、>和<）。
- **真值（或操作）**：如果逻辑测试结果为**TRUE**，则返回的值或要执行的操作。在更复杂的情况下，这可以包括额外的测试或计算。
- **假值（或操作）**：如果逻辑测试结果为**FALSE**，则返回的值或要执行的操作。

**IF()**函数的一般语法如下：

```
IF(logical_test, value_or_action_if_true, value_or_action_if_false)
```

#### Q1：对于在东店工作的员工，将其每周工资提高5%。

Q1演示了一个基本的控制流，其中根据逻辑测试的结果直接返回特定值。

1. 在单元格G5中，键入“=IF(”，然后通过点击公式栏中的“fx”启动公式构建器：

![](img/3b5ae3913594851f876e289e0b3b5e2a_203_0.png)

2. 填写三个参数：

   - **逻辑测试：**检查“Store Name”是否为“East”。
   - **真值：**计算增加5%后的周薪。
   - **假值：**使用原始周薪。

完成的公式将如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_203_1.png)

3. 你可以使用下面的截图验证你的答案：

| F |
|---|
| **Q1** |
| $1,138.20 |
| $1,115.00 |
| $1,139.00 |
| $1,144.00 |
| $1,207.50 |
| $1,013.00 |
| $1,175.00 |
| $1,072.00 |

#### Q2：对于当前周薪在1,050美元至1,100美元之间的员工，将其工资提高3%。对于所有其他员工，加薪5%。

Q2演示了一个包含多个条件的测试，要求在IF()函数的逻辑测试中插入AND()。这需要创建一个嵌套函数。在Excel中，要在公式构建器中切换主函数及其嵌入函数，只需在公式栏中点击所需的函数名称，然后点击“fx”。这允许你直接编辑或查看特定函数的参数。

1. 在IF()的逻辑测试中插入AND()：

![](img/3b5ae3913594851f876e289e0b3b5e2a_204_0.png)

2. 在公式栏中点击AND()函数名称（在某些操作系统中，你可能需要进一步点击“fx”）以在主IF()函数及其嵌入的AND()之间切换：

![](img/3b5ae3913594851f876e289e0b3b5e2a_205_0.png)

![](img/3b5ae3913594851f876e289e0b3b5e2a_205_1.png)

3. 根据要求在AND()中完成条件：

![](img/3b5ae3913594851f876e289e0b3b5e2a_205_2.png)

4. 切换回主IF()以完成两个操作：

![](img/3b5ae3913594851f876e289e0b3b5e2a_205_3.png)

5. 你可以使用下面的截图确认你的答案：

![](img/3b5ae3913594851f876e289e0b3b5e2a_206_0.png)

#### Q3：对于周薪在1,050美元至1,100美元之间的员工，将其工资提高3%。对于收入低于1,050美元的员工，加薪5%。对于所有其他员工，加薪1%。

Q3在Q2条件的基础上增加了复杂性，以处理周薪超出1,050美元至1,100美元范围的情况。这需要使用嵌套的IF语句。

1. 首先，像在Q2中一样完成前两个参数：

![](img/3b5ae3913594851f876e289e0b3b5e2a_206_1.png)

2. 对于 **value_if_false**，添加另一个 **IF()** 来检查收入是低于 $1,050 还是高于 $1,100，并为每种情况定义相应的操作。嵌套的 **IF()** 将如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_207_0.png)

3. 切换回主 **IF()** 以再次检查设置：

![](img/3b5ae3913594851f876e289e0b3b5e2a_207_1.png)

4. 你可以通过以下截图确认你的答案：

![](img/3b5ae3913594851f876e289e0b3b5e2a_208_0.png)

#### Q4：添加一个名为“商店名称”的新列，以将商店 ID 与其对应的商店名称匹配。

在 Q4 中使用嵌套的 **IF** 语句涉及多个层次，使得条件难以维护和重用。对于此类匹配场景，Excel 支持 **SWITCH()** 函数，其行为类似于编程语言中的 **Switch** 或 **Case** 语句。它允许你将一个表达式与多个可能的值进行比较，并返回相应的结果。其通用语法函数如下：
*SWITCH(expression, value1, result1, [value2, result2], ..., [default_result])*

- **expression**：要评估的值。
- **value1, result1**：要匹配的第一个值及其对应的结果。
- **value2, result2** 等：额外的值-结果对（可选）。
- **default_result**：如果未找到匹配项则返回的结果（可选）。

1. 在单元格 I2 中，键入“=SWITCH(”并点击“fx”以打开 SWITCH() 的公式构建器。然后，根据参考表如下所示填写参数：

条件函数与假设分析 ■ 203

![](img/3b5ae3913594851f876e289e0b3b5e2a_209_0.png)

2. 你可以通过以下截图确认你的答案：

| I |
|---|
| **商店名称** |
| 东区 |
| 西区 |
| 北区 |
| 南区 |
| 东区 |
| 西区 |
| 北区 |
| 南区 |

##### 补充说明 – IFS() 和 VLOOKUP()

除了 **SWITCH()**，**IFS()** 和 **VLOOKUP()** 也可用于与 **SWITCH()** 类似的目的，但它们的结构不同。

###### 1. IFS()

**IFS()** 遵循与 **SWITCH()** 类似的 [test, value] 模式，但缺少“默认”功能。其通用语法如下：

```
IFS(logical_test1, value_if_true1, [logical_test2, value_if_true2], ...)
```

- **logical_test1, logical_test2, ...**：要评估的条件。这些是返回 **TRUE** 或 **FALSE** 的逻辑表达式。
- **value_if_true1, value_if_true2, ...**：当相应的逻辑测试评估为 **TRUE** 时要返回的值或操作。

以下是使用 **IFS()** 解决 **Q4** 的公式设置。“商店名称”的结果将与使用 **SWITCH()** 获得的结果相同。

![](img/3b5ae3913594851f876e289e0b3b5e2a_210_0.png)

###### 2. VLOOKUP()

Excel 中的 **VLOOKUP()** 函数是从表中查找和检索数据的强大工具。默认情况下，它执行近似匹配，但你可以通过将第 4 个参数 ([range_lookup]) 指定为 FALSE 或 0 来启用精确匹配测试。其语法如下：

```
VLOOKUP(lookup_value, table_array, col_index_num, [range_lookup])
```

- **lookup_value**：你要搜索的关键值，通常是一个引用的单元格。
- **table_array**：包含数据集的单元格范围，包括查找键和相关数据。
- **col_index_num**：相对于 table_array 中键列（索引为 1）的列号，用于检索所需数据。
- **range_lookup**：FALSE 或 0 表示精确匹配，TRUE 或省略表示近似匹配或范围测试。

对于 **Q4**，首先准备如下所示的表数组：

| M | N |
|---|---|
| 1 | 2 |
| **商店** | **商店名称** |
| ST-001 | 东区 |
| ST-002 | 西区 |
| ST-003 | 北区 |
| ST-004 | 南区 |

然后，在单元格 **K2** 中，创建一个 **VLOOKUP()** 公式，并使用公式构建器设置四个参数如下：

206 ■ 面向 Excel 用户的 Python

![](img/3b5ae3913594851f876e289e0b3b5e2a_212_0.png)

1) 引用包含“ST-001”的 **C2** 作为 **lookup_value**。
2) 选择参考表数组 **$M$3:$N$6**。请注意，范围必须使用绝对引用 ($) 以确保公式在填充到其他行时正常工作。
3) 为第三个参数分配 **2**，因为“商店名称”列（目标数据）是表数组中相对于键列的第二列。
4) 对于最后一个参数，选择 **0**（或 FALSE）以指定 **精确匹配测试**。

公式完成后，你可以将其向下复制以填充其他行。**IFS()** 和 **VLOOKUP()** 的结果分别放在 **J** 列和 **K** 列。

请注意，Excel 中的 **SWITCH()** 不适用于范围测试。它仅设计用于精确匹配，这意味着它无法评估一个值是否落在 <、> 或 BETWEEN 等范围内。对于基于范围的条件，你应该改用 **IFS()** 或 **VLOOKUP()** 函数。我们将在第 7 章中探讨使用 **VLOOKUP()** 或 **IFS()** 进行范围测试。

**Q5：连帽衫的毛利率 (GMR) 为 40.01%。假设单位成本保持不变，计算实现 42% GMR 所需的标价。**

Q5 是一个“假设分析”场景，而不是典型的条件问题。Excel 的“**假设分析**”工具提供了多种选项来处理此类场景。对于 Q5，我们可以利用“**单变量求解**”功能：

1. 在“商品”工作表中，使用以下公式计算连帽衫的毛利率 (GMR)：

*单位 GMR = (标价 – 成本) / 标价 x 100%*

使用此公式，你可以在单元格 E2 中计算连帽衫的 GMR，如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_213_0.png)

2. 要使用 Excel 的“**假设分析**”工具，请转到“数据”选项卡并打开“**假设分析**”菜单：

![](img/3b5ae3913594851f876e289e0b3b5e2a_213_1.png)

3. 从菜单中选择“单变量求解”：

![](img/3b5ae3913594851f876e289e0b3b5e2a_213_2.png)

208 ■ 面向 Excel 用户的 Python

4. 在 **单变量求解** 设置窗口中，输入以下参数：

- 目标单元格：E2（连帽衫当前的 GMR）
- 目标值：42%（目标 GMR 值）
- 通过更改单元格：$D$2（连帽衫的标价）

![](img/3b5ae3913594851f876e289e0b3b5e2a_214_0.png)

5. 点击 **确定**，单变量求解将计算实现 42% GMR 所需的标价：

![](img/3b5ae3913594851f876e289e0b3b5e2a_214_1.png)

然而，你可能会注意到与目标 GMR 存在轻微偏差。这通常是由于四舍五入或工具的迭代性质造成的，该工具在找到足够接近目标的解后就会停止，而不是达到更好的结果。我们将使用 Python 的计算库来解决这个问题，这些库提供更高的计算精度。

### 5.3 PYTHON

请参考 Jupyter notebook 文件“Bookstore-Ch05.ipynb”获取代码，或查看“Bookstore-Ch05.html”文件以查看所有代码的输出。

#### 5.3.1 控制流

`控制流`是计算机执行脚本中语句的顺序。大多数情况下，代码以`顺序`方式运行：从脚本的第一行到最后一行，除非脚本指定了改变顺序流的特定结构，例如条件语句（Python 中的 `if`、`elif`、`else`）和循环（Python 中的 `for`、`while`）。正如本章开头所提到的，1) 顺序流、2) 条件流和 3) 迭代流（循环）是计算机编程中的三种控制流类型。我们在前面的许多示例中已经频繁看到顺序流是如何工作的。我们也在一些前面的示例中使用了 `for`。所以它们对你来说并不陌生。

##### 条件语句 – if 语句

你已经有在 Excel 中使用 IF 函数的经验。要构建一个 if 语句，Python 采用类似的三部分结构：1) 逻辑测试（或条件），2) 当逻辑测试返回 True 时的操作，3) 当逻辑测试返回 False 时的操作。让我们从一个简单的例子开始：

```
In[#]:

a=0; b=4
if (a>b): # 逻辑测试。给定 a=0 和 b=4，测试结果为 False。
    print("Not possible.")  # 不会执行，因为条件不为 True。
else: # 以下缩进的语句将被执行，因为条件为 False。
    print("It’s simple math:")
    print("0 must be less than 4.")

Out[#]:

It’s simple math:
0 must be less than 4.
```

##### 缩进提示符“:”

在上面的 if 和 else 示例中，你应该已经注意到我们在每个 if 或 else 的末尾添加了一个冒号。冒号也是 for、while、elif 和其他 Python 关键字所必需的，这些关键字后面会跟着一个缩进的代码块（例如 try、except、函数、类等）。这个必需的标签：提示 Python 执行其后作用域内的代码。在上面的 if 和 else 示例中，if 末尾的冒号告诉 Python，下一行缩进的代码只有在测试条件为 True 时才运行，而 else 末尾的冒号意味着接下来的两行缩进的代码只有在测试条件为 False 时才运行。

##### if-elif-else 块

在一些更复杂的场景中，我们可能需要进行更多的逻辑测试以触发更精确的操作。例如，下面的 if 示例将根据结果打印出三条自定义消息之一

两种不同的条件测试。第一个条件测试 `a==b` 是否成立，如果为真则打印“相等”信息。在逻辑表达式中，`==` 用于测试相等性。如果不成立，我们进一步使用 `elif` 测试 `a<b`，如果为真则打印“小于”信息。如果仍然不成立，则意味着 a 必定大于 b（`else`），因此会打印出“大于”信息。你可以更改 a 和 b 的值来测试 `if-elif-else` 代码块。

```
In[#]:

a=0; b=4
if (a==b):
    print("a and b are equal.")
elif (a<b):
    print("a is less than b.")
else:
    print("a is greater than b.")

Out[#]:
a is less than b.
```

*将 if 与 and、or 和 not 结合使用*
在 Python 中，逻辑运算符 `and`（逻辑与）、`or`（逻辑或）和 `not`（逻辑非）用于组合多个条件或修改它们。它们常用于 `if-else-elif` 语句、循环和其他条件流程中。你也可以组合这些运算符来创建更复杂的条件逻辑。请记住，`not` 的优先级最高，其次是 `and`，然后是 `or`。使用括号可以明确并控制求值顺序。
以下是一个在贷款审批场景中组合不同逻辑运算符的示例：如果申请人年龄大于 22 岁，并且（收入超过 30,000 或信用评分高于 650），并且没有逾期还款记录，则批准贷款：

```
In[#]:

age = 25
income = 40000
credit_score = 700
late_payment_rec = False

if age > 22 and (income > 30000 or credit_score > 650) and not late_payment_rec:
    print("Loan approved")
else:
    print("Loan denied")

Out[#]:
Loan approved
```

在 Python 中，你也可以通过快速打印值来检查条件是 `True` 还是 `False`：

```
In[#]:
print(age > 22)
Out[#]:
True
```

##### • 旁注 – 布尔数据类型

布尔数据类型（`bool`）在我们需要 Python 根据给定条件做出决策时尤为重要。例如，在上面的代码片段中，第一个条件显示：`if age > 22`。这里我们要求 Python 评估 `age` 的当前值是否大于 22。如果是，Python 将在评估中返回 `True`。

基本上，Python 的 `bool` 类型只有两个值：`True` 和 `False`。请注意它们是区分大小写的（即必须大写）。事实上，Python 的 bool 类型是 `int` 类型的一个子类，这意味着 `True` 在内部表示为 1，`False` 表示为 0。你可以通过以下示例验证此行为：

```
In[#]:
print(True + 1)  # 输出：2（True 充当 1）
print(False * 10)  # 输出：0（False 充当 0）
Out[#]:
2
0
```

另请注意，除了正常的 `True`/`False` 布尔值外，Python 还将许多对象视为 `True` 或 `False`。例如，非零数字、非空字符串、列表等被视为 `True`，而零、`None` 和空集合（例如列表、字符串等）被视为 `False`：

```
In[#]:

name = "" # name 是一个空字符串
z = 0

if not z: # not z 返回 True
    print("z is zero")  # 这将执行

if not name: # not name 返回 True
    print("Name is empty")  # 这将执行

Out[#]:

z is zero
Name is empty
```

##### if-elif-else 不适合向量化条件操作

请注意，`if-elif-else` 代码块主要用于控制流以处理条件逻辑。它通过标量值（单个元素）或通过循环处理可迭代元素来操作。它还允许使用多个条件进行复杂的、嵌套的和顺序的逻辑。

然而，它在处理 DataFrame（如书店数据集）中的逐元素计算时效率不高。这是因为对于大型数据集，你需要使用循环来逐元素处理，这比我们在第 3 章介绍的向量化操作要慢。

对于逐元素的条件计算，我们可以利用 NumPy（通常缩写为 `np`）库中的 `np.where()` 函数。

#### 5.3.2 np.where()

NumPy 中的 `np.where()` 函数在使用 Pandas DataFrame 进行逐元素条件计算时非常有用。它允许你高效地对列或行应用条件，并根据条件是 `True` 还是 `False` 来赋值，类似于 Excel 的 IF() 函数，但更通用、更强大。

np.where() 的一般语法是：

```
np.where(condition, value_if_true, value_if_false)
```

该语法类似于 Excel 的 IF() 函数，但它允许为 `condition`、`value_if_true` 和 `value_if_false` 使用已定义的变量。这为处理复杂条件和操作提供了一种更简洁、更易于维护的方法。我们将使用书店数据集来演示其优越性。

#### 5.3.3 数据导入

与前面的章节一样，我们可以分别使用 read_excel() 方法将“Bookstore-Ch05.xlsx”文件中的“Item”和“Employee”工作表导入到 Pandas DataFrame 中。然而，这次我们将尝试通过设置 sheet_name = None 来一次性读取所有工作表：

```
In[#]:

import pandas as pd

filepath = "/Users/chi2019/Desktop/Book/Excel Files/Bookstore-Ch05.xlsx" # 根据你的文件位置更改路径
# 对于 Windows 用户，添加前缀 r：
# filepath = r"C:\Users\chi2019\Desktop\Book\Excel Files\Bookstore-Ch05.xlsx"

df = pd.read_excel(filepath, sheet_name = None)
df

Out[#]:
{"Item":  Item             Item  Cost  List Price
      Number
0     PI-001          Hoodie  26.00       43.34
1     PI-002          T-Shirt   8.75       14.59
2     PI-003          Jacket  25.87       43.12
3     PI-004           Scarf   6.79       11.32
4     PI-005          Gloves  13.32       22.20
5     PI-006            Hat  19.87       33.12
6     PI-007  Baseball Cap   4.21        7.02
7     PI-008            Mug  27.29       45.48
8     PI-009       Keychain  11.12       18.53
9     PI-010         Magnet  11.84       19.74
10    PI-011  Stuffed Mascot   1.55        2.59
11    PI-012            Pen  25.07       41.79
12    PI-013       Notebook  27.87       46.45
13    PI-014  Greeting Card   3.04        5.06
14    PI-015       Backpack  25.43       42.38
15    PI-016        Handbag  10.75       17.91,

"Employee":  Emp ID              Name  Store  Start Date  Weekly
                                                      Payment
0   EMP-001    Bradley Marshall  ST-001  2022-09-27     1084
1   EMP-002      Valerie Gibson  ST-002  2022-04-09     1115
2   EMP-003     Daniel Marquez  ST-003  2023-02-08     1139
3   EMP-004  Elizabeth Rodriguez  ST-004  2023-03-11     1144
4   EMP-005    Adriana Cisneros  ST-001  2022-04-13     1150
5   EMP-006         Kristin Lee  ST-002  2022-01-05     1013
6   EMP-007        Carol Parker  ST-003  2022-04-03     1175
7   EMP-008  Nathaniel Marquez  ST-004  2022-09-07     1072}
```

结果可能看起来合并了两个工作表，但实际上，df 是一个包含“Item”和“Employee”工作表的字典：

214 ■ Python for Excel Users

```
In[#]:
type(df)
Out[#]:
dict
```

两个工作表的键是它们在 Excel 中的原始工作表名称：

```
In[#]:
df.keys()
Out[#]:
dict_keys(["Item", "Employee"])
```

这意味着我们可以通过调用它们的键来分别获取“Item”和“Employee”：

```
In[#]:
df["Item"]
Out[#]:
```

| | Item Number | Item | Cost | List Price |
|---|---|---|---|---|
| 0 | PI-001 | Hoodie | 26.00 | 43.34 |
| 1 | PI-002 | T-Shirt | 8.75 | 14.59 |
| 2 | PI-003 | Jacket | 25.87 | 43.12 |
| 3 | PI-004 | Scarf | 6.79 | 11.32 |
| 4 | PI-005 | Gloves | 13.32 | 22.20 |
| 5 | PI-006 | Hat | 19.87 | 33.12 |
| 6 | PI-007 | Baseball Cap | 4.21 | 7.02 |
| 7 | PI-008 | Mug | 27.29 | 45.48 |
| 8 | PI-009 | Keychain | 11.12 | 18.53 |
| 9 | PI-010 | Magnet | 11.84 | 19.74 |
| 10 | PI-011 | Stuffed Mascot | 1.55 | 2.59 |
| 11 | PI-012 | Pen | 25.07 | 41.79 |
| 12 | PI-013 | Notebook | 27.87 | 46.45 |
| 13 | PI-014 | Greeting Card | 3.04 | 5.06 |
| 14 | PI-015 | Backpack | 25.43 | 42.38 |
| 15 | PI-016 | Handbag | 10.75 | 17.91 |

#### 5.3.4 使用 np.where() 进行控制流练习

**问题1：** 对于在东区门店（使用 Store="ST-001"）工作的员工，将其每周工资提高5%。

要使用 np.where()，我们首先需要导入 NumPy 库：

```
In[#]:
import numpy as np
```

如前所述，Python 条件语句（如 if-elif-else 块、np.where、循环等）的一个关键优势在于能够将条件和操作都定义为变量。这种灵活性显著提升了代码的可读性和可维护性。例如，Excel 中深度嵌套的 IF 公式可能难以开发、调试和维护。相比之下，Python 定义条件和操作的方式使代码更简洁、结构化，也更易于处理，尤其是在处理复杂逻辑时。例如，根据问题1的要求，我们可以先将 `condition` 以及 `value_if_true` 和 `value_if_false` 的操作定义为可调用的变量。然后在后续步骤中，将这些变量作为参数传递给 `np.where()`：

```
In[#]:
# 定义条件
cond_q1 = (emp["Store"] == "ST-001")

# 定义 value_if_true (是) 和 value_if_false (否) 的操作
yes_q1 = emp["Weekly Payment"] * 1.05
no_q1 = emp["Weekly Payment"]

emp["Q1"] = np.where(cond_q1, yes_q1, no_q1)
emp
```

| | Emp ID | Name | Store | Start Date | Weekly Payment | Q1 |
|---|---|---|---|---|---|---|
| 0 | EMP-001 | Bradley Marshall | ST-001 | 2022-09-27 | 1084 | 1138.2 |
| 1 | EMP-002 | Valerie Gibson | ST-002 | 2022-04-09 | 1115 | 1115.0 |
| 2 | EMP-003 | Daniel Marquez | ST-003 | 2023-02-08 | 1139 | 1139.0 |
| 3 | EMP-004 | Elizabeth Rodriguez | ST-004 | 2023-03-11 | 1144 | 1144.0 |
| 4 | EMP-005 | Adriana Cisneros | ST-001 | 2022-04-13 | 1150 | 1207.5 |
| 5 | EMP-006 | Kristin Lee | ST-002 | 2022-01-05 | 1013 | 1013.0 |
| 6 | EMP-007 | Carol Parker | ST-003 | 2022-04-03 | 1175 | 1175.0 |
| 7 | EMP-008 | Nathaniel Marquez | ST-004 | 2022-09-07 | 1072 | 1072.0 |

正如你可能注意到的，预先定义条件及其对应的操作，增强了维护控制流的灵活性，同时使 `np.where()` 的结构更加简洁。

**问题2：** 对于当前每周工资在1,050美元到1,100美元之间的员工，将其工资提高3%。对于所有其他员工，提高5%。

要解决问题2，我们可以使用与问题1类似的方法，预先定义条件和操作，并在 `np.where()` 中使用它们：

```
# 定义条件
cond_q2 = (emp["Weekly Payment"] >= 1050) & (emp["Weekly Payment"] <= 1100) # 关于 `&` 运算符的解释见下文

# 定义 value_if_true (是) 和 value_if_false (否) 的操作
yes_q2 = emp["Weekly Payment"] * 1.03
no_q2 = emp["Weekly Payment"] * 1.05
```

在 Python 中，逻辑运算符如 `and`、`or` 和 `not` 用于组合条件语句以控制程序流程。例如：if a > 5 and b < 10。但是，当对 Pandas DataFrame 或 NumPy 数组执行逐元素逻辑运算时，必须使用 `&`、`|` 和 `~` 代替。这些运算符旨在处理向量化操作数，并返回与输入数组形状相同的布尔值。例如：result = (col_a > 5) & (col_b < 10)。这就是为什么在前面的例子中使用 & 运算符来组合 cond_q2 中的两个条件。请注意，& 要求每个条件都用括号括起来以确保正确求值，而 and 则不需要。

```
In[#]:
emp["Q2"] = np.where(cond_q2, yes_q2, no_q2)
emp
Out[#]:
```

| | Emp ID | Name | Store | Start Date | Weekly Payment | Q1 | Q2 |
|---|---|---|---|---|---|---|---|
| 0 | EMP-001 | Bradley Marshall | ST-001 | 2022-09-27 | 1084 | 1138.2 | 1116.52 |
| 1 | EMP-002 | Valerie Gibson | ST-002 | 2022-04-09 | 1115 | 1115.0 | 1170.75 |
| 2 | EMP-003 | Daniel Marquez | ST-003 | 2023-02-08 | 1139 | 1139.0 | 1195.95 |
| 3 | EMP-004 | Elizabeth Rodriguez | ST-004 | 2023-03-11 | 1144 | 1144.0 | 1201.20 |
| 4 | EMP-005 | Adriana Cisneros | ST-001 | 2022-04-13 | 1150 | 1207.5 | 1207.50 |
| 5 | EMP-006 | Kristin Lee | ST-002 | 2022-01-05 | 1013 | 1013.0 | 1063.65 |
| 6 | EMP-007 | Carol Parker | ST-003 | 2022-04-03 | 1175 | 1175.0 | 1233.75 |
| 7 | EMP-008 | Nathaniel Marquez | ST-004 | 2022-09-07 | 1072 | 1072.0 | 1104.16 |

**问题3：** 对于每周工资在1,050美元到1,100美元之间的员工，将其工资提高3%。对于工资低于1,050美元的员工，提高5%。对于所有其他员工，提高1%。

要解决问题3，我们需要通过稍微修改问题2的预定义来开发一个嵌套的 np.where()：

```
In[#]:
# 定义条件
cond_q3_1 = (emp["Weekly Payment"] >= 1050) & (emp["Weekly Payment"] <= 1100)
cond_q3_2 = (emp["Weekly Payment"] < 1050)

# 定义 value_if_true (是) 和 value_if_false (否) 的操作
yes_q3 = emp["Weekly Payment"] * 1.03
no_q3 = np.where(cond_q3_2, emp["Weekly Payment"] * 1.05, emp["Weekly Payment"] * 1.01)
```

由于必须确定每位员工的每周工资具体落在哪个范围内，因此需要第二个 np.where() 来进行额外的条件检查，如上面的 no_q3 所示。

```
In[#]:

emp["Q3"] = np.where(cond_q3_1, yes_q3, no_q3)
emp

Out[#]:
```

| | Emp ID | Name | Store | Start Date | Weekly Payment | Q1 | Q2 | Q3 |
|---|---|---|---|---|---|---|---|---|
| 0 | EMP-001 | Bradley Marshall | ST-001 | 2022-09-27 | 1084 | 1138.2 | 1116.52 | 1116.52 |
| 1 | EMP-002 | Valerie Gibson | ST-002 | 2022-04-09 | 1115 | 1115.0 | 1170.75 | 1126.15 |
| 2 | EMP-003 | Daniel Marquez | ST-003 | 2023-02-08 | 1139 | 1139.0 | 1195.95 | 1150.39 |
| 3 | EMP-004 | Elizabeth Rodriguez | ST-004 | 2023-03-11 | 1144 | 1144.0 | 1201.20 | 1155.44 |
| 4 | EMP-005 | Adriana Cisneros | ST-001 | 2022-04-13 | 1150 | 1207.5 | 1207.50 | 1161.50 |
| 5 | EMP-006 | Kristin Lee | ST-002 | 2022-01-05 | 1013 | 1013.0 | 1063.65 | 1063.65 |
| 6 | EMP-007 | Carol Parker | ST-003 | 2022-04-03 | 1175 | 1175.0 | 1233.75 | 1186.75 |
| 7 | EMP-008 | Nathaniel Marquez | ST-004 | 2022-09-07 | 1072 | 1072.0 | 1104.16 | 1104.16 |

**问题4：** 添加一个名为“Store Name”的新列，将门店ID与其对应的门店名称匹配。

##### 字典与 map()

在第4章中，我们演示了如何使用字典将整数代码映射到其对应的月份名称。要解决问题4，我们可以应用相同的方法：

```
In[#]:

# 将门店ID映射到名称的字典
store_map = {
    "ST-001": "East", "ST-002": "West", "ST-003": "North", "ST-004": "South"
}

emp["Store Name"] = emp["Store"].map(store_map)
emp
```

## 220 ■ 面向 Excel 用户的 Python

Out[#]:

| 员工编号 | 姓名 | 门店 | 入职日期 | 周薪 | Q1 | Q2 | Q3 | 门店名称 |
|---|---|---|---|---|---|---|---|---|
| 0 | EMP-001 | Bradley Marshall | ST-001 | 2022-09-27 | 1084 | 1138.2 | 1116.52 | 1116.52 | 东区 |
| 1 | EMP-002 | Valerie Gibson | ST-002 | 2022-04-09 | 1115 | 1115.0 | 1170.75 | 1126.15 | 西区 |
| 2 | EMP-003 | Daniel Marquez | ST-003 | 2023-02-08 | 1139 | 1139.0 | 1195.95 | 1150.39 | 北区 |
| 3 | EMP-004 | Elizabeth Rodriguez | ST-004 | 2023-03-11 | 1144 | 1144.0 | 1201.20 | 1155.44 | 南区 |
| 4 | EMP-005 | Adriana Cisneros | ST-001 | 2022-04-13 | 1150 | 1207.5 | 1207.50 | 1161.50 | 东区 |
| 5 | EMP-006 | Kristin Lee | ST-002 | 2022-01-05 | 1013 | 1013.0 | 1063.65 | 1063.65 | 西区 |
| 6 | EMP-007 | Carol Parker | ST-003 | 2022-04-03 | 1175 | 1175.0 | 1233.75 | 1186.75 | 北区 |
| 7 | EMP-008 | Nathaniel Marquez | ST-004 | 2022-09-07 | 1072 | 1072.0 | 1104.16 | 1104.16 | 南区 |

match-case 与 map()

另外，我们也可以使用 Python 的 `match-case` 语句。这是一种处理多个条件的结构化方式，类似于其他计算机语言中的 switch-case。使用 Python 的 `match-case` 进行精确匹配案例既直接又直观。下面定义的 `map_store` 函数展示了在需要将特定值直接映射到相应输出的场景中如何工作。`match` 语句评估一个表达式或变量（本例中为 `id`）。它将该变量与 `case` 语句中定义的值或模式进行比较，并返回与匹配案例对应的预定义值。`_` 是一个通配符，当没有其他模式匹配时充当默认案例。

```
In[#]:

##### 使用 match-case 的函数
def map_store(id):
    match id:
        case "ST-001":
            return "东区"
        case "ST-002":
            return "西区"
        case "ST-003":
            return "北区"
        case "ST-004":
            return "南区"
        case _:
            return "未知"  # 默认案例

# 将函数映射到 DataFrame
emp["门店名称 2"] = emp["门店"].map(map_store) # 添加用于 match-case 的第二个门店名称
emp
```

Out[#]:

| 员工编号 | 姓名 | 门店 | 入职日期 | 周薪 | Q1 | Q2 | Q3 | 门店名称 | 门店名称 2 |
|---|---|---|---|---|---|---|---|---|---|
| 0 | EMP-001 | Bradley Marshall | ST-001 | 2022-09-27 | 1084 | 1138.2 | 1116.52 | 1116.52 | 东区 | 东区 |
| 1 | EMP-002 | Valerie Gibson | ST-002 | 2022-04-09 | 1115 | 1115.0 | 1170.75 | 1126.15 | 西区 | 西区 |
| 2 | EMP-003 | Daniel Marquez | ST-003 | 2023-02-08 | 1139 | 1139.0 | 1195.95 | 1150.39 | 北区 | 北区 |
| 3 | EMP-004 | Elizabeth Rodriguez | ST-004 | 2023-03-11 | 1144 | 1144.0 | 1201.20 | 1155.44 | 南区 | 南区 |
| 4 | EMP-005 | Adriana Cisneros | ST-001 | 2022-04-13 | 1150 | 1207.5 | 1207.50 | 1161.50 | 东区 | 东区 |
| 5 | EMP-006 | Kristin Lee | ST-002 | 2022-01-05 | 1013 | 1013.0 | 1063.65 | 1063.65 | 西区 | 西区 |
| 6 | EMP-007 | Carol Parker | ST-003 | 2022-04-03 | 1175 | 1175.0 | 1233.75 | 1186.75 | 北区 | 北区 |
| 7 | EMP-008 | Nathaniel Marquez | ST-004 | 2022-09-07 | 1072 | 1072.0 | 1104.16 | 1104.16 | 南区 | 南区 |

如上例所示，Python 的 `match-case` 结构可用于根据 pandas DataFrame 中现有列的值来确定新列的值。然而，由于 `match-case` 通常是逐行应用的，你需要将其与 pandas 的逐行操作（如 `map()` 或其他行迭代方法如 `apply()`）结合使用。

##### 问题 5：计算实现 42% GMR 所需的标价，假设单位成本保持不变。

要使用 Python 解决问题 5，我们只需开发一个公式来计算实现 42% GMR 所需的标价。在此之前，让我们先探讨一下 Python 中布尔索引的概念。布尔索引允许你根据应用于 DataFrame 列的特定条件来筛选数据。例如，如果我们只想提取对应于商品“连帽衫”的行，我们可以使用布尔索引来实现，如下所示：

```
In[#]:

cond_q5 = item["商品"] == "连帽衫" # 当只有一个条件时，可以省略括号
hoodie = item[cond_q5]
hoodie
```

Out[#]:

| 商品编号 | 商品 | 成本 | 标价 |
|---|---|---|---|
| 0 | PI-001 | 连帽衫 | 26.0 | 43.34 |

现在，我们可以通过手动求解方程来得出实现 42% GMR 的目标标价：

```
In[#]:

cost = hoodie.iloc[0, 2] # 使用 iloc[] 检索单位成本
GMR = .42
target_price = cost/(1 - GMR)
print(target_price)
```

Out[#]:

44.82758620689655

使用 Python 的方程求解器

或者，你可以利用 Python 多功能的方程求解器。对于像问题 5 这样的符号计算（或更具体地说是代数计算），`sympy` 库是一个绝佳的选择。它允许你以符号方式定义方程并进行代数求解。使用下面的代码片段，你无需手动求解方程；只需提供期望 GMR 的方程，该库将为你处理求解过程。

```
In[#]:

from sympy import symbols, Eq, solve # 从 sympy 导入必要的类

# 定义符号
x = symbols("x")

# 定义方程
equation = Eq((x - cost)/x, GMR)

# 求解 x
target_price = solve(equation, x)
print(target_price)
```

Out[#]:

[44.8275862068966]

你可以将这些结果与 Excel 的“假设分析”进行比较。上述两种方法的结果都比使用 Excel 获得的结果更精确。

### 5.4 讨论

Excel 的逻辑函数（例如 IF、AND、OR）和 Python 的 `np.where()` 都允许进行条件计算，但它们在处理向量化数据集的方式上存在显著差异：

1. 向量化操作
   1) Excel：Excel 的逻辑函数基于单元格逐个操作。你必须为每个单元格编写公式，或使用拖拽填充将逻辑应用于一系列数据。操作本身不是向量化的，需要手动重复。
   2) Python (np.where)：`np.where()` 本质上是向量化的，它一次性将条件应用于整个数据集（例如 Pandas DataFrame 或 NumPy 数组）。这使得它对于大型数据集更高效。
2. 性能
   1) Excel：对于大型数据集，性能可能会下降，尤其是在许多单元格中使用复杂或嵌套公式时。
   2) Python (np.where)：针对高效处理大型数据集进行了优化，利用了 NumPy 底层的 C 语言实现。
3. 可读性
   1) Excel：嵌套的 IF 函数可能变得难以阅读和维护，尤其是对于复杂条件。
   2) Python (np.where)：条件和操作可以预先定义和重用，从而产生更简洁、更易于维护的代码。
4. 可扩展性
   1) Excel：适用于中小型数据集，但对于大规模数据处理不太实用。
   2) Python (np.where)：可很好地扩展到大型数据集，并能与其他数据处理库集成。

总之，虽然 Excel 对于小规模操作用户友好且易于访问，但 Python 的 `np.where()` 在以编程方式处理向量化数据集方面要强大得多、高效得多且可扩展性更强。

### 5.5 练习

使用本章涵盖的概念，以“Exercise-Ch05.xlsx”作为数据集完成以下练习。该文件包含“商品”工作表中的当前商品详情，以及一个“新供应商”工作表，其中列出了三个潜在新供应商对每件商品的报价。

- E1：在“商品”数据集中，由于生咖啡豆价格上涨，对所有名称中包含“coffee”的商品应用 8% 的成本增加。
- E2：在“新供应商”数据集中，找出每件商品的最低报价。
- E3：确定哪家供应商为每件商品提供了最低价格。
- E4：将调整后的当前成本（增加 8% 后）与最低供应商报价进行比较。如果调整后的成本高于最低报价，则打印“更优价格！”，否则打印“保持原状。”

# 第六章
记录查询与数据分段

记录查询和数据分段是数据管理和分析中的核心任务。它们使你能够根据特定标准，从大型数据集中高效提取相关数据。这些技术是任何数据驱动决策过程的基础，因为它们简化了复杂的数据集，并提供有针对性、更精确的洞察。

1.  **记录查询**
    这涉及根据唯一键或匹配条件，在数据集中识别特定的数据点或行。例如，使用客户ID查找其购买历史，或根据SKU（库存单位）从目录中检索产品详情。
2.  **数据分段**
    它允许你隔离满足特定条件的数据子集，例如来自特定地区的销售记录、特定日期范围内的交易，或指定价格范围内的产品。

随着数据集规模和复杂性的增长，高效的记录查询和数据分段变得越来越重要。Excel和Python都提供了强大的工具来执行这些任务。无论是使用Excel处理小型、交互式数据集，还是使用Python自动化大规模分析，理解这两种工具都能让你选择最适合数据分析需求的方法。

## 6.1 使用书店数据集进行数据分段和记录查询

我们将使用“Bookstore-Ch06.xlsx”文件来演示如何利用Excel和Python中的数据可视化工具。“Bookstore-Ch06.xlsx”中的“Invoice”工作表已被格式化为名为“sales”的Excel表格。在继续下面的练习之前，请花点时间熟悉Excel表格的基本操作。

**Q1：** 创建一个按**员工**分组的数据透视表，包含两个汇总字段：“**折扣后总额之和**”和“**利润之和**”，如第3章Q2所示。参考下面的参考表，向数据透视表添加一个名为“**奖金率**”的新列。最后，通过添加另一个名为“**奖金金额**”的列来计算每位员工的奖金。

| 折扣后总额之和 | 奖金率 |
|---|---|
| 0 | 1% |
| $10,000 | 3% |
| $11,000 | 5% |
| $12,000 | 8% |

**Q2：** 使用**按员工**的数据透视表，参考下面的参考表，向数据透视表添加一个名为“**绩效等级**”的新列。

| 利润之和 | 绩效等级 |
|---|---|
| 0 | 不满意 |
| $2,000 | 发展中 |
| $3,000 | 合格 |
| $3,500 | 值得表扬 |
| $4,000 | 杰出 |

**Q3：** 提取2023年1月3日“棒球帽”的销售记录，并找出该交易的员工姓名。

**Q4：** 列出满足以下任一条件的交易详情：1）**Daniel Marquez Elizabeth**销售的**连帽衫**，数量至少为两件；或2）**Rodriguez**销售的**手提包**，且**无折扣**。

**Q5：** 根据Q4的条件，不显示记录，而是计算以下统计数据：1）记录**数量**，2）**总销售额**和3）**平均销售额**（**折扣后总额之和与平均值**），4）最晚的**销售日期**，以及5）最小的**销售数量**。

## 6.2 EXCEL

在第5章中，我们使用了**VLOOKUP()**函数进行精确匹配测试，方法是将第4个参数指定为0（或False）。现在，我们将使用它的第二种应用：通过选择第4个参数为1（或True）来进行范围测试。让我们回顾一下它的语法如下：

```
VLOOKUP(lookup_value, table_array, col_index_num, [range_lookup])
```

- **lookup_value**：你要搜索的关键值，通常是一个引用单元格。
- **table_array**：包含数据集的单元格区域，包括查找键和相关数据。
- **col_index_num**：相对于table_array中键列（索引为1）的列号，用于检索所需数据。
- **range_lookup**：FALSE或0表示精确匹配，TRUE或省略表示近似匹配或范围测试。

对于**Q1**和**Q2**，首先准备一个数据透视表，将“**姓名**”作为行，“**折扣后总额之和**”和“**利润之和**”作为值，遵循第3章Q2中的示例：

228 ■ Python for Excel Users

| | A | B | C |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | 行标签 | 折扣后总额之和 | 利润之和 |
| 4 | Adriana Cisneros | $12,138.66 | $3,988.65 |
| 5 | Bradley Marshall | $10,988.16 | $3,610.72 |
| 6 | Carol Parker | $12,011.55 | $3,815.39 |
| 7 | Daniel Marquez | $9,534.69 | $3,128.32 |
| 8 | Elizabeth Rodriguez | $11,908.40 | $3,819.89 |
| 9 | Kristin Lee | $12,333.53 | $4,002.86 |
| 10 | Nathaniel Marquez | $12,866.87 | $4,223.66 |
| 11 | Valerie Gibson | $10,641.44 | $3,472.55 |
| 12 | 总计 | $92,423.29 | $30,062.03 |

**Q1：** 参考Q1的参考表添加“奖金率”列，并在“奖金金额”列中计算每位员工的奖金。

1.  首先，创建如下参考表（$H$3:$I$6）：

| H | I |
|---|---|
| 折扣后总额之和 | 奖金率 |
| 0 | 1% |
| 10000 | 3% |
| 11000 | 5% |
| 12000 | 8% |

2.  在单元格D4中，创建一个VLOOKUP()公式，并使用公式生成器设置四个参数如下：

![](img/3b5ae3913594851f876e289e0b3b5e2a_235_0.png)

1) 引用B4，即第一位员工的折扣后总额，作为**lookup_value**。
2) 选择参考表区域$H$3:$I$6。
3) 将第三个参数指定为2，因为“**奖金率**”列（目标数据）是相对于表数组中键列（折扣后总额）的第二列。
4) 对于最后一个参数，选择**1**（或True）以指定**范围测试**。

3.  通过将“**折扣后总额之和**”乘以“**奖金率**”（步骤2的查找结果）来计算奖金金额。然后，将公式（D4和E4）向下复制到其余行。使用下面提供的截图验证你的结果：

| 行标签 | 折扣后总额之和 | 利润之和 | 奖金率 | 奖金金额 |
| :--- | :--- | :--- | :--- | :--- |
| Adriana Cisneros | $12,138.66 | $3,988.65 | 0.08 | $971.09 |
| Bradley Marshall | $10,988.16 | $3,610.72 | 0.03 | $329.64 |
| Carol Parker | $12,011.55 | $3,815.39 | 0.08 | $960.92 |
| Daniel Marquez | $9,534.69 | $3,128.32 | 0.01 | $95.35 |
| Elizabeth Rodriguez | $11,908.40 | $3,819.85 | 0.05 | $595.42 |
| Kristin Lee | $12,333.53 | $4,002.86 | 0.08 | $986.68 |
| Nathaniel Marquez | $12,866.87 | $4,223.66 | 0.08 | $1,029.35 |
| Valerie Gibson | $10,641.44 | $3,472.55 | 0.03 | $319.24 |
| **总计** | **$92,423.29** | **$30,062.03** | | |

230 ■ Python for Excel Users

**Q2：** 参考Q2的参考表添加“绩效等级”列。Q2是范围测试的另一个示例。只需按照Q1中概述的相同步骤完成即可：

1.  首先，创建如下参考表（$H$10:$I$14）：

| 利润之和 | 绩效等级 |
|---|---|
| 0 | 不满意 |
| 2000 | 发展中 |
| 3000 | 合格 |
| 3500 | 值得表扬 |
| 4000 | 杰出 |

2.  在单元格F4中，创建一个VLOOKUP()公式，并使用公式生成器设置四个参数如下：

![](img/3b5ae3913594851f876e289e0b3b5e2a_236_0.png)

3.  将F4中的公式向下复制到其他行后，你可以使用下面的截图验证你的结果：

| A | B | C | D | E | F |
|---|---|---|---|---|---|
| | | | | | |
| | | | | | |
| 行标签 | 折扣后总额之和 | 利润之和 | 奖金率 | 奖金金额 | 绩效等级 |
| Adriana Cisneros | $12,138.66 | $3,988.65 | 0.08 | $971.09 | 值得表扬 |
| Bradley Marshall | $10,988.16 | $3,610.72 | 0.03 | $329.64 | 值得表扬 |
| Carol Parker | $12,011.55 | $3,815.39 | 0.08 | $960.92 | 值得表扬 |
| Daniel Marquez | $9,534.69 | $3,128.32 | 0.01 | $95.35 | 合格 |
| Elizabeth Rodriguez | $11,908.40 | $3,819.89 | 0.05 | $595.42 | 值得表扬 |
| Kristin Lee | $12,333.53 | $4,002.86 | 0.08 | $986.68 | 杰出 |
| Nathaniel Marquez | $12,866.87 | $4,223.66 | 0.08 | $1,029.35 | 杰出 |
| Valerie Gibson | $10,641.44 | $3,472.55 | 0.03 | $319.24 | 合格 |
| 总计 | $92,423.29 | $30,062.03 | | | |

##### 附注 – VLOOKUP的规则

如第5章和本章所示，**VLOOKUP**是一个多功能函数，可以处理两种关键应用：**精确匹配**和**范围测试**。然而，在使用它进行记录查询时，需要考虑特定的规则和限制：

###### 1. 键列的位置

VLOOKUP只能检索表数组中键列**右侧**的列中的数据。它无法访问位于键列左侧的列。例如，在Q1中，如果“**折扣后总额之和**”位于第二列，“**奖金率**”位于第一列，VLOOKUP将无法检索到所需数据。为了最大化函数的可用性，请确保在构建表数组时，将潜在的键列放置在前几列。这种方法允许在检索额外数据列时具有更大的灵活性。另一种选择是使用**XLOOKUP**，它在较新版本的Excel中可用。此函数克服了VLOOKUP关于键列位置的限制，允许在任何方向进行查找。然而，与VLOOKUP相比，其语法稍微复杂一些。鼓励你进一步探索XLOOKUP，以了解其特性和优势。

###### 2. 范围数字的顺序

在Excel中使用**VLOOKUP**进行范围测试时，范围数字必须按**升序**排列。这是因为该函数在执行近似匹配时，会搜索**小于或等于**查找值的最接近匹配项。如果范围数字不是升序排列，VLOOKUP可能会返回错误结果或无法找到适当的范围，因为它依赖于序列来确定正确的边界。

###### 3. 分箱边界与标签的数量

在VLOOKUP的范围测试中，如Q1和Q2所示，分箱边界（或范围边界）的数量与标签（要检索的数据）的数量相匹配。然而，这与Pandas的**cut()**函数的运作方式不同。在cut()中，分箱边界的数量必须始终大于标签的数量，这遵循数学惯例。这是因为分箱边界代表“区间的边界”，需要一个额外的边界来正确地封闭所有区间。你将在Python部分学习如何使用cut()。

##### 旁注 – 使用IFS()进行范围测试

你也可以使用**IFS()**进行范围测试。请参考第5章介绍的IFS通用语法。与VLOOKUP不同，**IFS**中的[测试, 值]模式要求条件以**相反的顺序**构建。这意味着你必须将最大的边界数字作为第一个测试，然后是较小的边界，因为IFS返回**第一个计算结果为TRUE的条件**对应的值。

你可以遵循通用语法来探索如何使用**IFS**解决Q1和Q2。但是，请记住，对于较大的数据集或涉及重复范围检查的场景，**VLOOKUP**通常比使用多个IFS语句更高效。

**Q3：** 提取2023年1月3日“棒球帽”的销售记录，并找出该交易的员工姓名。

Excel提供了一个便捷的“**所见即所得**”（WYSIWYG）界面用于快速筛选，如Q3所示。当使用Excel表格时，这个过程会变得更加容易，因为筛选图标会自动添加到标题行。

1.  点击“日期”列标签上的筛选图标，打开筛选器构建器：

![](img/3b5ae3913594851f876e289e0b3b5e2a_239_0.png)

2.  取消选择所有默认选项，展开“一月”，然后选择“03”以筛选发生在2023年1月3日的交易。然后点击“应用筛选”：

![](img/3b5ae3913594851f876e289e0b3b5e2a_239_1.png)

3.  然后点击“商品”列上的筛选图标，取消选择所有默认选项，选择“棒球帽”，然后点击“应用筛选”：

![](img/3b5ae3913594851f876e289e0b3b5e2a_240_0.png)

4.  你可以通过下面的截图确认你的答案：

![](img/3b5ae3913594851f876e289e0b3b5e2a_240_1.png)

现在，我们知道处理这笔交易的员工是Carol Parker。

5.  在进入下一个问题之前，记得清除**日期**和**商品**筛选器：

![](img/3b5ae3913594851f876e289e0b3b5e2a_241_0.png)

**Q4：** 列出满足以下任一条件的交易详情：1）**Daniel Marquez**销售的**连帽衫**，数量至少为两件，或2）**Elizabeth Rodriguez**销售的**手提包**，且**无折扣**。

Q3中使用的筛选方法适用于可以应用于单列或“与”条件组合的简单标准。然而，当引入“或”条件时，如Q4所要求的，标准筛选器就变得不够用了。相反，我们需要使用Excel的**高级筛选**。**高级筛选**通过允许用户在单独的单元格区域中定义复杂的条件，为复合条件（例如，同时包含“与”和“或”的多列条件）提供了所需的灵活性。

1.  我们首先创建一个名为“**查询**”的新工作表。为Q4设置条件区域，并使用名称框将此区域定义为“**条件**”，如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_242_0.png)

“**条件**”区域的详细信息如下：

- **列标题（第2行）：**
  这些标题（商品、数量、折扣、姓名）**必须**与数据集的列标题完全匹配，以确保正确的筛选。这是执行高级筛选时最重要的规则。
- **连帽衫条件（第3行）：**
  1) **商品（连帽衫）：** 筛选“商品”为**连帽衫**的记录。
  2) **数量（>=2）：** 包括“数量”大于或等于2的连帽衫记录。
  3) **姓名（Daniel Marquez）：** 确保员工是**Daniel Marquez**。
  请记住，在高级筛选中，同一行中的条件应用**与**逻辑。因此，此行将筛选满足所有三个条件的记录。
- **手提包条件（第4行）：**
  1) **商品（手提包）：** 筛选“商品”为**手提包**的记录。
  2) **折扣（0）：** 仅包括**无折扣**的记录。
  3) **姓名（Elizabeth Rodriguez）：** 确保员工是**Elizabeth Rodriguez**。
  同样，此行应用**与**逻辑，筛选满足所有三个条件的记录。
- **整体逻辑：**
  条件区域中的每一行代表一个**或**条件。这意味着筛选器将包含满足**连帽衫条件（第3行）**或**手提包条件（第4行）**的记录。

此设置确保筛选器高效地检索所需记录，并以更好的可视化方式呈现**与**和**或**逻辑。

2.  在“查询”工作表中，转到“数据”选项卡，在“筛选”组下选择“高级”：

![](img/3b5ae3913594851f876e289e0b3b5e2a_243_0.png)

3.  按照以下步骤完成高级筛选器构建器中的三个参数：
  1) 选择“将筛选结果复制到其他位置”：

![](img/3b5ae3913594851f876e289e0b3b5e2a_243_1.png)

  2) 切换到“发票”工作表。在“列表区域”字段中，将光标移动到销售表的A1单元格左上角。当光标变为指向右下方的实心箭头时，双击直到“列表区域”字段显示“sales[#All]”。然后，按确定选择整个表格：

![](img/3b5ae3913594851f876e289e0b3b5e2a_243_2.png)

  3) 在“条件区域”框中，选择名为“条件”的区域：

![](img/3b5ae3913594851f876e289e0b3b5e2a_244_0.png)

  4) 在“复制到”框中，选择单元格A7作为显示筛选结果的位置。然后，按确定：

![](img/3b5ae3913594851f876e289e0b3b5e2a_244_1.png)

  5) 在单元格A7处，你应该看到六行符合条件的记录。你可以使用下面的截图验证你的结果：

| 发票号码 | 日期 | 商品编号 | 商品 | 数量 | 折扣 | 成本 | 标价 |
|---|---|---|---|---|---|---|---|
| 161 | 1/15/23 | PI-016 | 手提包 | 2 | 0 | 10.75 | 17.91 |
| 345 | 1/31/23 | PI-001 | 连帽衫 | 2 | 0.15 | 26 | 43.34 |
| 580 | 2/21/23 | PI-001 | 连帽衫 | 2 | 0.2 | 26 | 43.34 |
| 738 | 3/7/23 | PI-001 | 连帽衫 | 2 | 0 | 26 | 43.34 |
| 801 | 3/13/23 | PI-016 | 手提包 | 2 | 0 | 10.75 | 17.91 |
| 805 | 3/13/23 | PI-016 | 手提包 | 3 | 0 | 10.75 | 17.91 |

**Q5：** 根据Q4的条件，计算：1）记录**数量**，2）销售**总额**和3）**平均**销售额（**折扣后扩展金额的总和与平均值**），4）最晚的销售**日期**，以及5）最小销售**数量**。

Excel提供了一组**数据库函数**——例如**DSUM**、**DAVERAGE**、**DCOUNT**等——使用户能够根据特定条件对数据子集执行计算或聚合。这些函数的工作方式类似于**高级筛选**，因为两者都利用**条件区域**来定义查询数据的条件。这种方法符合**按示例查询（QBE）**的概念，用户通过结构化的示例来定义所需的输出。以下是一些关键数据库函数的说明：

- **DCOUNT/DCOUNTA**：计算满足条件的条目数量。**DCOUNTA**计算列中任何非空单元格，而**DCOUNT**仅计算包含数字的单元格。我们建议使用**DCOUNTA**，因为它更灵活，可以处理更广泛的数据类型。
- **DSUM**：计算满足给定条件的指定列中值的总和。
- **DAVERAGE**：计算满足条件的指定列中值的平均值。
- **DMAX/DMIN**：根据条件查找列中的最大值或最小值。

1.  在“**查询**”工作表上，选择第18行作为Q5的标题，答案将放在第19行。由于Q4的条件区域已定义为“**条件**”，因此可以将其重用于Q5的所有部分。

| 17 | Q5： | | | | |
|---|---|---|---|---|---|
| 18 | 记录数量 | 销售总额 | 平均销售额 | 最晚销售日期 | 最小销售数量 |
| 19 | | | | | |

2.  要计算记录数量，我们可以在单元格**A19**中快速使用**DCOUNTA**，如下所示。你会注意到参数与Q4高级筛选中使用的非常相似。关键区别在于包含了“**字段**”参数。与高级筛选不同，数据库函数基于“**条件**”执行聚合。这就是为什么我们需要指定“**字段**”来指示用于计算的列。对于**DCOUNTA**，你可以选择任何列，因为它只是计数。

240 ■ 面向 Excel 用户的 Python

![](img/3b5ae3913594851f876e289e0b3b5e2a_246_0.png)

3. 要计算总销售额，请在单元格 **B19** 中使用 **DSUM** 函数，如下所示。对于“字段”参数，选择“**折扣后扩展项的求和与平均值**”，因为聚合操作将根据指定的“**条件**”对该列的值进行求和。

![](img/3b5ae3913594851f876e289e0b3b5e2a_246_1.png)

4. 要计算平均销售额，请在单元格 **C19** 中使用 **DAVERAGE** 函数，如下所示。其三个参数与 **DSUM** 中使用的参数完全相同：

![](img/3b5ae3913594851f876e289e0b3b5e2a_247_0.png)

5. 要根据“**条件**”确定最新的销售日期，请在单元格 **D19** 中使用 **DMAX** 函数，如下所示。将“**日期**”设置为“**字段**”参数，**DMAX** 将返回最近的日期，因为它对应于该列中最大的数值。

![](img/3b5ae3913594851f876e289e0b3b5e2a_247_1.png)

6. 要查找最小销售数量，请在单元格 E19 中使用 **DMIN** 函数，如下所示。只需将“**数量**”设置为“**字段**”参数，即可获得结果。

![](img/3b5ae3913594851f876e289e0b3b5e2a_248_0.png)

7. 下面截图中的结果看起来是正确的，除了**最新销售日期**显示为一个大的整数而不是日期：

| 17 | Q5: | | | | |
|---|---|---|---|---|---|
| 18 | 记录数 | 总销售额 | 平均销售额 | 最新销售日期 | 最小销售数量 |
| 19 | 6 | $355.07 | $59.18 | 44998 | 2 |

这是因为 Excel 将日期存储为数值。要解决此问题，只需将单元格重新格式化为“**日期**”格式，它就会显示正确的日期：

| 17 | Q5: | | | | |
|---|---|---|---|---|---|
| 18 | 记录数 | 总销售额 | 平均销售额 | 最新销售日期 | 最小销售数量 |
| 19 | 6 | $355.07 | $59.18 | 3/13/23 | 2 |

Excel 的**数据库函数**和**高级筛选**为在电子表格中处理大量结构化数据的用户提供了直观的、类似数据库的查询体验。它们支持记录查找和筛选，充当了电子表格工具与数据库系统之间的桥梁。

## 6.3 PYTHON

请参考 Jupyter notebook 文件 “Bookstore-Ch06.ipynb” 获取代码，或查看 “Bookstore-Ch06.html” 文件以查看所有代码的输出。

### 6.3.1 Python 的记录查找

在第 5 章中，你学习了如何利用 Pandas 的布尔索引，根据各种逻辑条件有效地访问和筛选数据。鉴于 Python 处理逻辑运算（如 and、or 和 not）的能力，再加上能够将这些条件定义为可重用变量，布尔索引在数据检索和筛选方面相比 Excel 的查找和数据库函数具有显著优势。当处理大型数据集或需要自动化工作流的复杂数据转换时，此功能尤其强大。

### 6.3.2 Python 的数据分段

此外，Pandas 在数据分段方面表现出色，类似于在 Excel 中执行范围测试。`cut()` 函数是一个突出的功能，用于将连续数值数据划分为离散的区间或“桶”。这种将数据组织成类别的能力对于简化后续分析非常宝贵，在大规模数据环境中尤其有益。

然而，需要注意的是，虽然 Pandas 针对大规模数据操作和自动化处理进行了优化，但 Excel 在交互式数据操作方面也非常有效，特别是对于较小的数据集。

pd.cut() 的主要特点：

- 1. 数据分箱：pd.cut() 允许你将数据划分为你选择的区间，可以通过指定分箱数量或精确的分箱边界来实现。这有助于根据数据分布将数据分组到一定数量的类别中。
- 2. 可自定义分箱：你可以定义分箱的精确断点，或者让 Pandas 根据数据计算这些断点，以获得在值范围上大小相等的分箱。
- 3. 标签：可选地，你可以用有意义的名称而不是数字区间来标记分箱。
- 4. 包含或排除边界：你可以指定分箱是否应包含最右侧边界或最左侧边界，从而对分箱定义进行更精细的控制。

*pd.cut()* 的参数：
pd.cut() 的一般语法如下：

```
pd.cut(x, bins, labels = None, right = True)
```

- 1. x：你要进行分箱的输入类数组对象。这可以是一个 Pandas Series。
- 2. bins：可以是一个整数，指定等间距分箱的数量，或者是一个分箱边界的序列。
- 3. labels：可选的字符串数组，为分箱提供标签。
- 4. right：布尔值，指示分箱是否包含最右侧边界。默认为 True。

以下是一个示例，展示如何使用 `pd.cut()` 根据分箱和标签的设置将一系列年龄分组：

```
In[#]:
import pandas as pd

# 示例数据
ages = pd.Series([22, 55, 14, 42, 85, 18, 33, 61, 45, 41])

# 定义分箱数量，将最小和最大年龄的范围等分为四个区间
bins = 4

# 为分箱自定义标签；如果省略，则返回每个区间的分箱边界
labels=["Child", "Young Adult", "Adult", "Senior"]

# 对数据进行分箱
age_groups = pd.cut(ages, bins = bins, labels = labels)

print(age_groups)
```

```
Out[#]:

0           Child
1           Adult
2           Child
3    Young Adult
4         Senior
5           Child
6    Young Adult
7           Adult
8    Young Adult
9    Young Adult
dtype: category
Categories (4, object): ["Child" < "Young Adult" < "Adult" < "Senior"]
```

在上面的示例中，在 `pd.cut()` 中指定 `bins=4` 指示该函数自动将数据集（此处为年龄）的最小值和最大值之间的数据范围划分为四个等分的区间或分箱。标签被赋予有意义的名称而不是数字区间，增强了可读性。此外，你还可以选择定义一系列 `bin edges` 来自定义分箱区间。自定义分箱边界时，请确保提供的分箱边界数量比标签（或区间）数量多一个，以正确容纳范围。

```
In[#]:

# 定义分箱
bins = [0, 18, 35, 60, 100]

# 对数据进行分箱
age_groups = pd.cut(ages, bins = bins, labels = labels)

print(age_groups)

Out[#]:

0    Young Adult
1          Adult
2          Child
3          Adult
4         Senior
5          Child
6    Young Adult
7         Senior
8          Adult
9          Adult
dtype: category
Categories (4, object): ["Child" < "Young Adult" < "Adult" < "Senior"]
```

由于使用了不同的分箱，结果与之前的示例不同。

### 6.3.3 数据导入

与前面的章节一样，我们使用 read_excel() 方法将 “Bookstore-Ch06.xlsx” 文件中的 “Invoice” 工作表导入到 Pandas DataFrame 中：

```
In[#]:

import pandas as pd

filepath = "/Users/chi2019/Desktop/Book/Excel Files/Bookstore-Ch06.xlsx" # 根据你的文件位置更改路径

# 对于 Windows 用户，添加前缀 r：
# filepath = r"C:\Users\chi2019\Desktop\Book\Excel Files\Bookstore-Ch06.xlsx"

sales = pd.read_excel(filepath, sheet_name = "Invoice", header = 0, usecols = "A:R", nrows = 2016)
print(sales.tail())

Out[#]:

   Invoice Number       Date Item Number Item  Item Quantity Discount \n2011          998 2023-03-31      PI-007  Baseball Cap          1       0.0   
2012          999 2023-03-31      PI-004        Scarf          3       0.2   
2013          999 2023-03-31      PI-008          Mug          1       0.0   
2014         1000 2023-03-31      PI-005       Gloves          1       0.1   
2015         1000 2023-03-31      PI-016      Handbag          2       0.0   

   Cost  List Price  Extension - Discounted  Margin  Quantity in Stock \n2011  4.21        7.02                   7.020   2.810                14   
2012  6.79       11.32                  27.168   6.798                39   
2013 27.29       45.48                  45.480  18.190                38   
2014 13.32       22.20                  19.980   6.660                17   
2015 10.75       17.91                  35.820  14.320                16   

   Emp ID          Name Start       Date  Weekly Payment Store ID \n2011  EMP-008  Nathaniel Marquez 2022-09-07           1072   ST-004   
2012  EMP-007       Carol Parker 2022-04-03           1175   ST-003   
2013  EMP-007       Carol Parker 2022-04-03           1175   ST-003   
2014  EMP-001   Bradley Marshall 2022-09-27           1084   ST-001   
2015  EMP-001   Bradley Marshall 2022-09-27           1084   ST-001   

   Store Name                                            Address
2011     South  2320 Saunders Square Suite 940, Los Angeles, C...
2012     North              078 Cindy Shore, Los Angeles, CA 96017
2013     North              078 Cindy Shore, Los Angeles, CA 96017
2014      East  98982 Adam Ports Suite 231, Los Angeles, CA 91696
2015      East  98982 Adam Ports Suite 231, Los Angeles, CA 91696
```

#### 问题一：参考问题一的参考表，添加“奖金比例”列，并计算每位员工的“奖金金额”列。

首先，我们按照第3章说明的方法，创建一个按员工汇总销售额和利润率的数据透视表：

```
In[#]:

by_emp_sales = pd.pivot_table(sales, index="Name", values=["Extension - Discounted", "Margin"], aggfunc="sum")
by_emp_sales

Out[#]:
```

| Name | Extension - Discounted | Margin |
| :--- | :--- | :--- |
| **Adriana Cisneros** | 12138.6625 | 3988.6525 |
| **Bradley Marshall** | 10988.1590 | 3610.7190 |
| **Carol Parker** | 12011.5450 | 3815.3850 |
| **Daniel Marquez** | 9534.6885 | 3128.3185 |
| **Elizabeth Rodriguez** | 11908.3985 | 3819.8885 |
| **Kristin Lee** | 12333.5345 | 4002.8645 |
| **Nathaniel Marquez** | 12866.8670 | 4223.6570 |
| **Valerie Gibson** | 10641.4370 | 3472.5470 |

理解了 `pd.cut()` 的工作原理后，我们可以高效地创建分箱和标签来解决问题一。需要注意的是，我们通过使用 `max(by_emp_sales["Extension - Discounted"])` 将最高值设为上限，从而包含一个额外的分箱边界。这种方法遵循了分箱边界数量必须比标签数量多一个的原则：

```
In[#]:

# 定义分箱；使用最高值包含一个额外的分箱边界
q1_bins = [0, 10000, 11000, 12000, max(by_emp_sales["Extension - Discounted"])]

# 根据问题一为分箱自定义标签
q1_labels=[0.01, 0.03, 0.05, 0.08]

# 对数据进行分箱
bonus_rates = pd.cut(by_emp_sales["Extension - Discounted"], bins = q1_bins, labels = q1_labels)
bonus_rates
```

```
Out[#]:

Name
Adriana Cisneros    0.08
Bradley Marshall    0.03
Carol Parker        0.08
Daniel Marquez      0.01
Elizabeth Rodriguez 0.05
Kristin Lee         0.08
Nathaniel Marquez   0.08
Valerie Gibson      0.03
Name: Extension - Discounted, dtype: category
Categories (4, float64): [0.01 < 0.03 < 0.05 < 0.08]
```

##### astype() 函数

当你在 Pandas 的 `cut()` 函数中使用 `labels` 参数时，生成的对象类型是 `Categorical`。默认情况下，标签通常以字符串形式提供或可以推断为字符串，但你也可以直接将数值（如问题一中的奖金比例）分配为标签。然而，即使你使用数字（浮点数或整数）作为标签，生成的 `Categorical` 数据类型也不会更改为 `float` 或 `int`；它仍然是分类类型，但类别是数值。

由于我们需要生成的序列来进一步计算奖金金额，因此在分箱后，我们需要调用 Pandas 的 `astype()` 函数将分类结果转换为浮点类型。

```
In[#]:

# 使用 astype(float) 将分类值转换为浮点类型
by_emp_sales["Bonus Rate"] = bonus_rates.astype(float)
```

现在，我们可以计算奖金金额了：

```
In[#]:

by_emp_sales["Bonus Amount"] = by_emp_sales["Extension - Discounted"]
* by_emp_sales["Bonus Rate"]
by_emp_sales
```

| Name | Extension - Discounted | Margin | Bonus Rate | Bonus Amount |
| :--- | :--- | :--- | :--- | :--- |
| **Adriana Cisneros** | 12138.6625 | 3988.6525 | 0.08 | 971.093000 |
| **Bradley Marshall** | 10988.1590 | 3610.7190 | 0.03 | 329.644770 |
| **Carol Parker** | 12011.5450 | 3815.3850 | 0.08 | 960.923600 |
| **Daniel Marquez** | 9534.6885 | 3128.3185 | 0.01 | 95.346885 |
| **Elizabeth Rodriguez** | 11908.3985 | 3819.8885 | 0.05 | 595.419925 |
| **Kristin Lee** | 12333.5345 | 4002.8645 | 0.08 | 986.682760 |
| **Nathaniel Marquez** | 12866.8670 | 4223.6570 | 0.08 | 1029.349360 |
| **Valerie Gibson** | 10641.4370 | 3472.5470 | 0.03 | 319.243110 |

#### 问题二：参考问题二的参考表，添加“绩效等级”列。

为了解决问题二，我们可以使用与问题一类似的方法来对 `by_emp_sales` 数据集进行分段：

```
# 定义分箱；使用最高值包含一个额外的分箱边界
q2_bins = [0, 2000, 3000, 3500, 4000, max(by_emp_sales["Margin"])]

# 根据问题一为分箱自定义标签
q2_labels=["Unsatisfied", "Developing", "Adequate", "Commendable",
           "Outstanding"]

# 对数据进行分箱
performance = pd.cut(by_emp_sales["Margin"], bins = q2_bins, labels =
                      q2_labels)
performance

Out[#]:
Name
Adriana Cisneros           Commendable
Bradley Marshall           Commendable
Carol Parker               Commendable
Daniel Marquez             Adequate
Elizabeth Rodriguez        Commendable
Kristin Lee                Outstanding
Nathaniel Marquez          Outstanding
Valerie Gibson             Adequate
Name: Margin, dtype: category
Categories (5, object): ["Unsatisfied" < "Developing" < "Adequate" <
"Commendable" < "Outstanding"]
```

```
In[#]:
by_emp_sales["Performance level"] = performance
by_emp_sales
Out[#]:
```

| Name | Extension - Discounted | Margin | Bonus Rate | Bonus Amount | Performance level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Adriana Cisneros | 12138.6625 | 3988.6525 | 0.08 | 971.093000 | Commendable |
| Bradley Marshall | 10988.1590 | 3610.7190 | 0.03 | 329.644770 | Commendable |
| Carol Parker | 12011.5450 | 3815.3850 | 0.08 | 960.923600 | Commendable |
| Daniel Marquez | 9534.6885 | 3128.3185 | 0.01 | 95.346885 | Adequate |
| Elizabeth Rodriguez | 11908.3985 | 3819.8885 | 0.05 | 595.419925 | Commendable |
| Kristin Lee | 12333.5345 | 4002.8645 | 0.08 | 986.682760 | Outstanding |
| Nathaniel Marquez | 12866.8670 | 4223.6570 | 0.08 | 1029.349360 | Outstanding |
| Valerie Gibson | 10641.4370 | 3472.5470 | 0.03 | 319.243110 | Adequate |

从问题一和问题二中，我们知道 Pandas 中的 `pd.cut()` 函数用于将数据值分段并排序到分箱或类别中。此函数对于将连续变量转换为分类变量特别有用，它通过将数据分类到指定的区间（分箱）中，以便进行进一步分析，例如年龄组、分数范围或其他定量区间，如问题一和问题二所示。

#### 问题三：提取2023年1月3日“棒球帽”的销售记录，并找出该交易的员工姓名。

为了解决问题三，我们将开发一个布尔索引来查找满足条件的记录：

```
In[#]:
# 定义条件
cond_q3 = (sales["Item"] == "Baseball Cap") & (sales["Date"] == "1/3/2023")

# 使用布尔索引进行记录查找
q3 = sales[cond_q3]
print(q3)
```

```
Out[#]:

 Invoice Number  Date Item Number       Item Quantity Discount \n72             37 2023-01-03      PI-007 Baseball Cap        1     0.15   

 Cost List Price Extension - Discounted Margin Quantity in Stock \n72  4.21       7.02                  5.967  1.757                14   

 Emp ID          Name Start Date Weekly Payment Store ID Store Name \n72 EMP-007 Carol Parker 2022-04-03           1175    ST-003     North   

 Address
72 078 Cindy Shore, Los Angeles, CA 96017
```

要找到员工姓名，你可以通过列标签进一步检索：

```
In[#]:

print(q3["Name"])

Out[#]:

72    Carol Parker
Name: Name, dtype: object
```

#### 问题四：列出满足以下任一条件的交易详情：1) Daniel Marquez 销售的连帽衫，数量至少为两件，或 2) Elizabeth Rodriguez 销售的手提包，无折扣。

如下所示，我们开发了一个更长的复合条件来查找满足问题四要求的记录：

```
In[#]:

# 定义条件
cond_q4 = ((sales["Item"] == "Hoodie") & (sales["Name"] == "Daniel Marquez") & (sales["Quantity"] >= 2)) | (
           (sales["Item"] == "Handbag") & (sales["Name"] == "Elizabeth Rodriguez") & (sales["Discount"] == 0))

# 使用布尔索引进行记录查找
q4 = sales[cond_q4]
print(q4)

Out[#]:

 Invoice Number  Date Item Number       Item Quantity Discount \n312           161 2023-01-15      PI-016   Handbag        2     0.00   
670           345 2023-01-31      PI-001    Hoodie        2     0.15   
1146          580 2023-02-21      PI-001    Hoodie        2     0.20   
1473          738 2023-03-07      PI-001    Hoodie        2     0.00   
1606          801 2023-03-13      PI-016   Handbag        2     0.00   
1616          805 2023-03-13      PI-016   Handbag        3     0.00
```

252 ■ 面向 Excel 用户的 Python

| 成本 | 标价 | 扩展 - 折扣后 | 利润率 | 库存数量 |
|---|---|---|---|---|
| 312 | 10.75 | 17.91 | 35.820 | 14.320 | 16 |
| 670 | 26.00 | 43.34 | 73.678 | 21.678 | 45 |
| 1146 | 26.00 | 43.34 | 69.344 | 17.344 | 45 |
| 1473 | 26.00 | 43.34 | 86.680 | 34.680 | 45 |
| 1606 | 10.75 | 17.91 | 35.820 | 14.320 | 16 |
| 1616 | 10.75 | 17.91 | 53.730 | 21.480 | 16 |

| 员工 ID | 姓名 | 入职日期 | 周薪 | 门店 ID |
|---|---|---|---|---|
| 312 | EMP-004 | Elizabeth Rodriguez | 2023-03-11 | 1144 | ST-004 |
| 670 | EMP-003 | Daniel Marquez | 2023-02-08 | 1139 | ST-003 |
| 1146 | EMP-003 | Daniel Marquez | 2023-02-08 | 1139 | ST-003 |
| 1473 | EMP-003 | Daniel Marquez | 2023-02-08 | 1139 | ST-003 |
| 1606 | EMP-004 | Elizabeth Rodriguez | 2023-03-11 | 1144 | ST-004 |
| 1616 | EMP-004 | Elizabeth Rodriguez | 2023-03-11 | 1144 | ST-004 |

| 门店名称 | 地址 |
|---|---|
| 312 | 南区 | 2320 Saunders Square Suite 940, Los Angeles, C... |
| 670 | 北区 | 078 Cindy Shore, Los Angeles, CA 96017 |
| 1146 | 北区 | 078 Cindy Shore, Los Angeles, CA 96017 |
| 1473 | 北区 | 078 Cindy Shore, Los Angeles, CA 96017 |
| 1606 | 南区 | 2320 Saunders Square Suite 940, Los Angeles, C... |
| 1616 | 南区 | 2320 Saunders Square Suite 940, Los Angeles, C... |

请记住，在 Python 中使用 `&` 和 `|` 时，确保将各个条件用括号括起来以避免错误。如果复合条件较长，可以在开括号内使用换行，如上文 `cond_q4` 所示。Python 允许在圆括号、方括号和花括号内换行以提高可读性，但除非使用反斜杠（\）明确指定语句在下一行继续，否则应避免在这些括号外换行。

**Q5：根据 Q4 的条件，计算：1) 记录数，2) 总销售额和 3) 平均销售额（扩展 - 折扣后的总和与平均值），4) 最近销售日期，以及 5) 最小销售数量。**

为了解决问题 5，我们使用第 3 章介绍的聚合函数——`count`、`sum`、`mean`、`max` 和 `min`。我们首先创建一个空的 Series 对象，然后依次为每个元素分配聚合结果，因为每个元素需要不同的聚合函数：

```
In[#]:

q5 = pd.Series()
q5
```

```
Out[#]:

Series([], dtype: object)

In[#]:

q5["Record Count"] = q4["Name"].count()
q5["Total Sales"] = q4["Extension - Discounted"].sum()
q5["Average Sales"] = q4["Extension - Discounted"].mean()
q5["Latest Date of Sale"] = q4["Date"].max()
q5["Minimum Quantity Sold"] = q4["Quantity"].min()
print(q5)

Out[#]:

Record Count                       6.0
Total Sales                   355.072
Average Sales               59.178667
Latest Date of Sale    2023-03-13 00:00:00
Minimum Quantity Sold              2
dtype: object
```

## 6.4 讨论

记录查找和数据分段在数据科学中不可或缺，各自服务于不同的目的——数据分段用于将连续数据分类到不同的区间，记录查找用于根据条件查询或进一步操作数据。Python 的 `pd.cut()` 和 Pandas 的 `布尔索引` 提供了比 Excel 的 VLOOKUP 和数据库函数更灵活的编程方式，更适合自动化、大规模的数据操作：

- 1. 数据分段：
  1) Python 的 `pd.cut()` 专门用于将连续的数值数据分割到定义的区间（箱）中，使其非常适合分类分组和数据分析。它允许手动或自动精确定义箱的边界，并可以为每个箱应用描述性标签，以便清晰和易于分析。它还支持复杂的配置，如包含或排除箱边界，以及特殊处理最低数据值以确保准确分类。
  2) Excel 的 VLOOKUP 通常用于范围查找，它在排序的列中查找与指定值最接近的匹配项，并从另一列返回相应的值。这可用于将数据分类到预定义的范围中。它要求数据已排序才能进行近似匹配，并且由于某些规则或限制，灵活性较低。然而，对于熟悉 Excel 但不精通编程的用户来说，VLOOKUP 的近似匹配可能更容易使用。

- 2. 记录查找：
  1) Python 的布尔索引允许基于应用于多列的复杂逻辑条件来过滤和操作数据框。它支持在脚本中直接进行即时和交互式的数据查询和修改。对于大型数据集，它非常高效，允许进行复杂的查询和操作而不会出现显著的性能问题。它还提供了创建复杂条件并立即将更改应用于数据集的灵活性，便于高级数据操作和清理。
  2) Excel 的数据库函数，如 DSUM、DAVERAGE 等，允许对由特定标准定义的数据子集执行计算。这类似于执行条件聚合。对于没有编程技能的用户来说，它们可能更容易访问，因为它们使用 Excel 图形用户界面中的基于公式的方法。然而，设置复杂的标准范围可能不如 Python 中的布尔索引直观。此外，尽管它非常适合较小的数据集或孤立的任务，但随着数据规模和查询复杂性的增加，性能可能成为限制因素。

总之，虽然 Excel 提供了用户友好的界面，并且对于较小的数据集或更简单的任务已经足够，但 Pandas 在处理复杂的数据分段和记录查找方面更为强大，尤其是在处理大量数据时。

## 6.5 练习

使用本章涵盖的概念，以“Exercise-Ch06.xlsx”作为数据集完成以下练习。

**E1：** 创建一个按 **供应商** 分组的数据透视表，并参考下面的参考表，为数据透视表添加一个标记为“**类别**”的新列。

| 采购金额 | 类别 |
|---|---|
| 0 | 基础 |
| $2,000 | 中等 |
| $5,500 | 优选 |
| $7,000 | 高级 |

**E2：** 列出满足以下任一条件的交易详情：1) 由 **JavaFlow Packaging** 销售的 **研磨咖啡**，数量至少为 10 单位，或 2) 由 **JavaFlow Packaging** 销售的 **咖啡豆**，折扣不低于 10%。

**E3：** 根据 E2 的条件，不显示记录，而是计算以下统计数据：1) 记录 **数量**，2) **总** 和 3) **平均** 采购金额（**总和与平均值**），4) 最近 **采购日期**，以及 5) 最小 **采购数量**。

# 第 7 章

## 文本处理

文本处理在帮助企业从文本数据中提取洞察方面发挥着关键作用，这些数据在客户评论、电子邮件、社交媒体和内部报告等来源中大量存在。通过分析文本，组织可以发现模式、识别客户情绪并检测新兴趋势，从而为战略决策提供信息。例如，企业可以根据反馈分析来优化营销策略，通过解决常见投诉来提高客户满意度，或通过跟踪行业相关关键词来获取技术前沿。无论是应用于小规模任务还是大型数据集，文本分析都能帮助企业将非结构化信息转化为有价值的情报。然而，与你在前面章节中使用公式、数据透视表或聚合函数等工具分析的结构化数据不同，文本缺乏机器可读的格式。因此，在有效分析之前，需要进行额外的处理以提取结构和意义。

Excel 和 Python 都提供了处理文本数据的有效工具。Excel 提供了一套主要基于字符处理的文本函数。这些函数使用户能够以直接、公式驱动的方式操作、提取和转换文本，使其适用于广泛的任务，例如清理和格式化

### 7.1 使用书店数据集进行文本处理

我们将使用“Bookstore-Ch07.xlsx”文件来探索Excel和Python中的数据可视化工具。为简便起见，该工作簿包含三个小型工作表：“Text”、“Employee”和“Store”。“Text”工作表旨在练习Excel和Python中基于字符的基础函数。它采用了广为人知的全字母句“The quick brown fox jumps over the lazy dog”，该句因其包含英文字母表中的所有字母而常被用作测试句子。“Employee”和“Store”工作表源自原始的“Invoice”工作表，作为在书店场景中应用文本函数的示例。在开始练习之前，请花点时间熟悉这些工作表。

**问题1：** 在“Text”工作表上，使用基于字符的基础文本函数完成B列至L列中指定的任务。
**问题2：** 在“Employee”工作表上，为每位员工创建名字、姓氏和电子邮件地址的新列。电子邮件地址格式为：姓氏_名字@bk.com。
**问题3：** 在“Store”工作表上，从商店地址中提取街道、城市和邮政编码。
**问题4：** 对于街道地址包含“Suite”或“Apt.”的商店，返回“ComplexBuilding”。否则，返回“StandaloneUnit”。

### 7.2 Excel

Excel提供了多种基于字符的文本函数来解决上述问题。这些函数构成了在Excel中处理文本的基础，对于高效清理和组织数据至关重要：

- **LEN**：计算文本字符串中的总字符数，包括空格和标点符号。它有助于了解字符串的长度。
  示例：=LEN(“Excel”) 返回 5。
- **SEARCH**：查找特定字符或子字符串在文本字符串中的位置。注意它不区分大小写。
  示例：=SEARCH(“x”, “Excel”) 返回 2。
- **LEFT**：从字符串的最左侧字符开始提取指定数量的字符。
  示例：=LEFT(“Excel”, 2) 返回 “Ex”。
- **RIGHT**：从字符串的最右侧字符开始提取指定数量的字符。
  示例：=RIGHT(“Excel”, 2) 返回 “el”。
- **MID**：从文本字符串的指定位置开始提取指定数量的字符。
  示例：=MID(“Excel”, 2, 2) 返回 “xc”。
- **CONCAT**：将多个字符串连接成一个字符串。或者，你可以使用 & 运算符达到相同效果。
  示例：=CONCAT(“Hello”, “ “, “World”) 返回 “Hello World”，或者 =”Hello” & “ “ & “World” 产生相同结果。
- **SUBSTITUTE**：将字符串中的指定文本替换为另一个文本。
  示例：=SUBSTITUTE(“Excel is fun”, “fun”, “useful”) 返回 “Excel is useful”。
- **UPPER**：将字符串中的所有字符转换为大写。
  示例：=UPPER(“Excel”) 返回 “EXCEL”。
- **LOWER**：将字符串中的所有字符转换为小写。
  示例：=LOWER(“Excel”) 返回 “excel”。
- **PROPER**：将字符串中每个单词的首字母大写，并将其余字母转换为小写。
  示例：=PROPER(“excel functions”) 返回 “Excel Functions”。
- **TEXTSPLIT**：根据指定的分隔符将文本字符串拆分为数组，以分别返回拆分后的单词。
  示例：=TEXTSPLIT(“Excel,Text,Functions”, “,”) 在单独的列中返回 “Excel”、 “Text”、 “Functions”。

**问题1：在“Text”工作表上，使用基于字符的基础文本函数完成B列至L列中指定的任务。**

1.  在单元格 **B2** 中，使用 **LEN()** 函数，公式如下：
    ![](img/3b5ae3913594851f876e289e0b3b5e2a_265_0.png)
    结果将是 44。

2.  在单元格 **C2** 中，创建一个 **SEARCH()** 公式，并使用公式生成器设置前两个参数如下：
    ![](img/3b5ae3913594851f876e289e0b3b5e2a_265_1.png)
    结果将是 17。

3.  在单元格 **D2** 中，创建一个 **LEFT()** 公式，并使用公式生成器设置两个参数如下：
    ![](img/3b5ae3913594851f876e289e0b3b5e2a_266_0.png)
    结果将是“The quick ”。请注意，“quick”后面有一个空格，因为该公式从左侧检索了10个字符，包括空格。

4.  在单元格 **E2** 中，创建一个 **RIGHT()** 公式，并使用公式生成器设置两个参数如下：
    ![](img/3b5ae3913594851f876e289e0b3b5e2a_266_1.png)
    结果将是“ lazy dog.”，在“lazy”前有一个空格，并以“.”结尾。这是因为该公式从右侧检索了10个字符，包括空格和标点符号。

5.  在单元格 **F2** 中，创建一个 **MID()** 公式，并使用公式生成器设置三个参数如下：
    ![](img/3b5ae3913594851f876e289e0b3b5e2a_267_0.png)
    请注意，在 Start_num 中，我们引用了单元格 **C2** 的搜索结果。这意味着我们通过将 SEARCH() 嵌套在 MID() 中来创建一个嵌套函数，以动态使用搜索结果而非固定数字。结果将是“fox jumps ”。再次注意“jumps”后的空格。

6.  在单元格 **G2** 中，创建一个 **CONCAT()** 公式，并使用公式生成器设置要连接的字符串如下：
    ![](img/3b5ae3913594851f876e289e0b3b5e2a_267_1.png)
    结果将是“The quick brown fox jumps over the lazy dog. Over there.”。或者，你可以使用 & 运算符直接组合两个字符串。

7.  在单元格 **H2** 中，使用 **SUBSTITUTE()** 函数，并使用公式生成器设置三个参数如下：
    ![](img/3b5ae3913594851f876e289e0b3b5e2a_268_0.png)
    结果将是“The quick brown fox jumps over the funny dog.”。或者，你可以尝试使用 **REPLACE()** 函数。

8.  单元格 **I2**、**J2** 和 **K2** 演示了大小写转换操作。分别使用 **UPPER()**、**LOWER()** 和 **PROPER()** 函数，并自行验证结果。

9.  在单元格 **L2** 中，创建一个 **TEXTSPLIT()** 公式，并使用公式生成器配置前两个参数。确保将 **Col_delimiter** 设置为“ ”，因为该句子使用空格作为单词分隔符。你可以省略其他可选参数，如下所示：
    ![](img/3b5ae3913594851f876e289e0b3b5e2a_268_1.png)
    结果将如下图所示。该句子根据指定的分隔符“ ”被拆分为一个数组，每个单词显示在单独的列中。
    ![](img/3b5ae3913594851f876e289e0b3b5e2a_269_0.png)

**问题2：在“Employee”工作表上，为每位员工创建名字、姓氏和电子邮件地址的新列。电子邮件地址格式为：姓氏_名字@bk.com。**

为了解决问题2，我们可以使用 **TEXTSPLIT()** 并以“ ”作为分隔符来快速分离员工的名字和姓氏。然而，为了演示另一种常见方法，我们将结合使用 **LEFT()**、**RIGHT()** 和 **SEARCH()**。

1.  **LEFT()** 函数可以根据指定的长度提取字符串的前几个字符。但是，由于每位员工的名字长度各不相同，我们需要在 **Num_chars** 参数中使用 **SEARCH()** 函数来确定分隔符“ ”的位置。通过进一步从“ ”的位置减去1，我们可以获得名字的确切长度。在单元格F2中，我们创建嵌套的 **LEFT()** 函数，如下图所示：
    ![](img/3b5ae3913594851f876e289e0b3b5e2a_269_1.png)
    向下填充公式后的结果如下所示：

## 264 ■ 面向 Excel 用户的 Python

| F |
|---|
| **名字** |
| Bradley |
| Valerie |
| Daniel |
| Elizabeth |
| Adriana |
| Kristin |
| Carol |
| Nathaniel |

2.  **RIGHT()** 函数根据指定的长度提取字符串的最后几个字符。同样，由于每位员工的姓氏长度各不相同，我们首先使用 **SEARCH()** 函数找到分隔符 " " 的位置。接着，我们使用 **LEN()** 函数确定全名的总长度，并减去分隔符的位置，以计算出姓氏的确切长度。在单元格 **G2** 中，我们创建嵌套的 **RIGHT()** 函数，如下图所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_270_0.png)

结果如下所示：

| G |
|---|
| **姓氏** |
| Marshall |
| Gibson |
| Marquez |
| Rodriguez |
| Cisneros |
| Lee |
| Parker |
| Marquez |

3.  提取员工的名字和姓氏后，你可以使用 **CONCAT()** 函数或 **&** 运算符来生成他们的电子邮件地址。请参考下图验证你的结果：

| H |
|---|
| **电子邮件地址** |
| Marshall_Bradley@bk.com |
| Gibson_Valerie@bk.com |
| Marquez_Daniel@bk.com |
| Rodriguez_Elizabeth@bk.com |
| Cisneros_Adriana@bk.com |
| Lee_Kristin@bk.com |
| Parker_Carol@bk.com |
| Marquez_Nathaniel@bk.com |

**Q3：** 在“Store”工作表中，从商店地址中提取街道、城市和邮政编码。

为了解决 **Q3**，我们将使用 **TEXTSPLIT()** 函数，并以 ", " 作为分隔符，快速将商店地址拆分为街道、城市和邮政编码。

1.  在单元格 **D2** 中，创建一个 **TEXTSPLIT()** 公式，并使用公式构建器配置前两个参数。确保将 **Col_delimiter** 设置为 ", "，因为商店地址使用 ", " 作为分隔符。你可以省略其他可选参数，如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_272_0.png)

2.  添加列标签并向下填充公式。结果如下所示：

| D | E | F |
|---|---|---|
| 街道 | 城市 | 邮政编码 |
| 98982 Adam Ports Suite 231 | Los Angeles | CA 91696 |
| 845 Lloyd Walk Apt. 693 | Los Angeles | CA 91326 |
| 078 Cindy Shore | Los Angeles | CA 96017 |
| 2320 Saunders Square Suite 940 | Los Angeles | CA 91101 |

**Q4：** 对于街道地址包含“Suite”或“Apt.”的商店，返回“Complex Building”。否则，返回“Standalone Unit”。

Q4 是一个典型的文本搜索问题。然而，当 **SEARCH()** 函数在文本字符串中找不到指定的关键词（如本例中的“Suite”或“Apt.”）时，它会返回一个错误（#VALUE!）。这是因为 **SEARCH()** 期望找到关键词并返回其位置，但如果关键词不存在，则没有有效的位置。为了处理这种情况，我们通常使用 **ISERROR()** 函数来捕获这些错误。**ISERROR()** 检查 **SEARCH()** 的结果是否为错误，如果发生错误（**未找到**），则返回 **TRUE**，否则返回 **FALSE**（**已找到**）。这使我们能够通过检测和响应错误来构建更稳健的公式，而不是让它们中断计算。例如，我们可以将 **IF** 与 **ISERROR()** 结合使用，以在搜索失败时指定替代操作。

1.  在单元格 G2 中，我们首先创建一个 IF() 函数，并在其 Logical_test 参数中添加一个 AND() 函数，如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_273_0.png)

两个 **ISERROR()** 函数的组合测试仅在地址不包含“Suite”或“Apt.”时返回 **TRUE**；否则返回 **FALSE**。这表明该商店位于“Standalone Unit”而非“Complex Building”。

2.  根据步骤 1 的逻辑分析，我们确定“Standalone Unit”应分配给 Value_if_true 参数，而“Complex Building”应分配给 Value_if_false 参数：

![](img/3b5ae3913594851f876e289e0b3b5e2a_273_1.png)

3.  使用下图验证你的答案：

![](img/3b5ae3913594851f876e289e0b3b5e2a_274_0.png)

### 7.3 PYTHON

请参考 Jupyter notebook 文件“Bookstore-Ch07.ipynb”获取代码，或查看“Bookstore-Ch07.html”文件以查看所有代码的输出。

#### 7.3.1 Python 的字符串类型

*字符串作为列表*

Python 是处理文本的绝佳工具。在 Python 中，字符串（`str`）的行为类似于一个有序的字符列表。你可以将 `str` 类型视为 `list` 的一种特殊形式，因为与列表一样，字符串允许你使用索引访问单个元素。回想一下，Python 使用 `零基索引`，这意味着字符串中的第一个字符位于索引 0，第二个位于索引 1，依此类推。此外，Python 提供了 `负索引`，允许你从字符串末尾开始访问字符，其中 -1 指最后一个字符，-2 指倒数第二个，依此类推。

下表展示了如何使用 `零基索引` 和 `负索引` 来访问字符串“Python”中的字符：

| 零基索引 | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| 内容 | P | y | t | h | o | n |
| 负索引 | -6 | -5 | -4 | -3 | -2 | -1 |

*字符串索引*

要访问字符串或字符串变量中的字符，请使用其索引号并放在方括号内（例如 `[0]`）。以下是使用 `零基索引` 逐个打印字符串中每个字符的示例：

```
In[#]:
s = "Python" # 使用 `零基索引` 打印 s 中的每个字符：
print(s[0])
print(s[1])
print(s[2])
print(s[3])
print(s[4])
print(s[5])

Out[#]:
P
y
t
h
o
n
```

现在，让我们尝试负索引：

```
In[#]:
print(s[-6]) # 使用 `负索引` 打印每个字符：
print(s[-5])
print(s[-4])
print(s[-3])
print(s[-2])
print(s[-1])

Out[#]:
P
y
t
h
o
n
```

```
In[#]:
"create"[1] # 实际上，你可以使用方括号访问未定义字符串的任何部分

Out[#]:
"r"
```

##### 检查子字符串

检查特定字符序列是否存在于字符串中的最简单方法是使用 `in` 关键字。

```
In[#]:
print("thon" in s)

Out[#]:
True
```

你也可以检查一个短语是否 `not` 在字符串中：

```
In[#]:
print("Path" not in s)

Out[#]:
True
```

##### 遍历字符串

由于字符串是列表（因此是可迭代的），你可以使用 `for` 循环来处理字符串中的每个字符，如第 3 章所述。`for` 循环是执行数据序列（如数字范围、字符串、列表、字典或数组）中每个元素的重复操作的强大工具。使用 `for` 循环时，你会定义一个 `循环` 变量（例如 i、j、x、y 等）来表示循环执行期间序列的每个元素。在下面的示例中，`s` 是 `可迭代对象`（字符串），`char` 是循环变量，在循环迭代时表示字符串的每个字符：

```
In[#]:
for char in s: # 指定了一个临时变量或迭代器 "char"
    来表示 s 中的每个字符
        print(char)

Out[#]:
P
y
t
h
o
n
```

由于每个字符都可以使用索引号访问，我们也可以在循环中打印所有 `s[i]`：

```
In[#]:
for i in range(len(s)): # 临时变量 "i" 表示索引号
    从 0 到 5
        print(s[i])    # 使用 for 循环打印所有 s[i]

Out[#]:
P
y
t
h
o
n
```

##### 字符串切片

通常，你需要提取字符串的特定部分以进行进一步处理。Python 通过一个名为 `切片` 的功能使这变得简单，它允许你通过指定索引范围来检索子字符串。要切片字符串，请提供起始索引和结束索引，用冒号分隔并放在方括号内。Python 将返回从起始索引开始并在结束索引之前结束的子字符串（即，直到但不包括结束索引）。结束索引的排除类似于第 4 章介绍的 `iloc 切片`。

**注意：** 切片规则很简单：起始索引始终包含在内，而结束索引始终被排除（除非省略）。如果省略起始索引，则切片从第一个字符开始。例如，结束索引为 4 时，切片返回索引 0 到 3 的字符（直到但不包括 4），如下所示：

```
In[#]:
s1 = s[:4] # 省略起始索引，结束索引为 4
print(s1)

Out[#]:
Pyth
```

```
In[#]:
s2 = s[2:4] # 起始索引：2，结束索引：4，此切片返回
索引 2 到 3 的字符（4-1）
print(s2)

Out[#]:
th
```

你也可以使用负索引进行切片，其中起始索引包含在内：

```
In[#]:
s3 = s[-3:]
print(s3)

Out[#]:
hon
```

##### 修改字符串

Python 中的字符串是 `不可变的`，这意味着一旦创建，其内容就无法更改。每个字符都被视为一个整体字符串的一部分，因此你不能直接覆盖其中的任何部分。但是，你可以通过对原始字符串执行操作并将结果赋值给一个新变量来创建一个新字符串。例如，你可以使用 `replace()` 方法将一个子字符串替换为新的字符串。请记住，除非你明确地将修改后的字符串赋值给一个新变量，否则原始字符串保持不变：

```
In[#]:
s.replace("y","a") # 使用 replace() 将 s 中的任何 "y" 替换为 "a"
Out[#]:
"Pathon"

In[#]:
print(s) # s 保持不变，因为它是不可变的
Out[#]:
Python

In[#]:
ss=s.replace("y","a") # 但你可以将结果赋值给一个新变量 ss
print(ss)
Out[#]:
Pathon
```

##### 连接字符串

在 Python 中，你可以使用 + 运算符轻松地连接多个字符串。然而，请记住，虽然 + 用于连接字符串，但 * 运算符也可以应用于字符串以进行重复。其他数学运算符，如 – 或 /，对于字符串操作是无效的。

```
In[#]:
a = "Hello World!"

print(a + " " + s + "!") # 字符串连接
Out[#]:
Hello World! Python!

Out[#]:
print(s*5) # 字符串重复
PythonPythonPythonPythonPython
```

##### 其他字符串方法

Python 提供了多种方法来转换字符串，并通过将结果赋值给一个新变量来创建新字符串。以下是一些常用的方法：

- 1. upper(): 将整个字符串转换为大写。
- 2. lower(): 将整个字符串转换为小写。
- 3. title(): 将字符串中每个单词的首字母大写。
- 4. strip(): 删除字符串中所有前导和尾随空格。
- 5. split(): 根据指定的分隔符或定界符将字符串分割成子字符串列表。

**注意：** Python 中 split() 方法的默认分隔符是任何空白字符。这包括空格、制表符 (\t) 和换行符 (\n)。多个连续的空白字符被视为单个分隔符。这些方法中的每一个都返回一个新字符串，同时保持原始字符串不变。

```
In[#]:
a = "Hello, World!"
a1 = a.split(", ") # 根据分隔符分割 a 以返回分段单词的列表
print(a1)
type(a1) # aa 变成了一个列表
Out[#]:
["Hello", "World!"]
list

In[#]:
a = a + " "*10 # 在 a 的末尾附加 10 个空格，并将结果赋值回 a
a
Out[#]:
"Hello, World!          "

In[#]:
a = a.strip() # 使用 strip() 删除尾随空格
a
Out[#]:
"Hello, World!"
```

**Q1：完成基于字符的基础文本处理。**
使用字符串方法，我们可以如下解决 Q1：

## 274 ■ 面向 Excel 用户的 Python

```
In[#]:

fox = "The quick brown fox jumps over the lazy dog."

len(fox) # 获取测试句子的长度

Out[#]:

44

In[#]:

position = fox.find("fox") # 使用 find() 获取 "fox" 的位置；如果未找到则返回 -1
print(position)

Out[#]:

16

In[#]:

print(fox[:10]) # 从 0 到 9（不包括 10）切片前 10 个字符

Out[#]:

The quick

In[#]:

print(fox[-10:]) # 从 -10（包含）到 -1 切片最后 10 个字符

Out[#]:

lazy dog.

In[#]:

print(fox[position:(position+10)]) # 从 "fox" 的位置切片 10 个字符

Out[#]:

fox jumps

In[#]:

print(fox + " Over there.") # 使用 + 进行字符串连接

Out[#]:

The quick brown fox jumps over the lazy dog. Over there.

In[#]:

print(fox.replace("lazy", "funny")) # 使用 replace() 修改测试句子

Out[#]:

The quick brown fox jumps over the funny dog.

In[#]:

print(fox.upper())
print(fox.lower())
print(fox.title())
```

```
Out[#]:

THE QUICK BROWN FOX JUMPS OVER THE LAZY DOG.
the quick brown fox jumps over the lazy dog.
The Quick Brown Fox Jumps Over The Lazy Dog.

In[#]:

print(fox.split()) # 使用 split() 分割句子以返回分段单词的列表

Out[#]:

["The", "quick", "brown", "fox", "jumps", "over", "the", "lazy", "dog."]
```

在 Pandas 中使用字符串方法
像 `strip()`、`title()`、`split()` 等函数是 Python 内置的字符串方法，可以应用于单个字符串。但是，当处理 Pandas DataFrame 中的文本列时，这些方法不能直接应用于整个列，因为该列被视为 Pandas Series，而不是普通的 Python 字符串。要将这些字符串方法应用于 DataFrame 中的列，你需要使用 Pandas 的 `.str` 访问器，它为 Series 对象提供了向量化的字符串操作。在接下来的问题中，我们将使用书店数据框来演示如何将这些函数与 DataFrame 的文本列一起使用。

#### 7.3.2 使用 Pandas 处理书店数据

与第 5 章一样，我们使用 `read_excel()` 方法一次性导入“Bookstore-Ch07.xlsx”中的所有工作表：

```
In[#]:

import pandas as pd

filepath = "/Users/chi2019/Desktop/Book/Excel Files/Bookstore-Ch07.xlsx" # 根据你的文件位置更改路径

# 对于 Windows 用户，添加前缀 r：
# filepath = r"C:\Users\chi2019\Desktop\Book\Excel Files\Bookstore-Ch07.xlsx"

df = pd.read_excel(filepath, sheet_name = None)
df

Out[#]:

{"Text":
0 The quick brown fox jumps over the lazy dog
Text Total Length \n0 NaN

Position of "fox" First 10 Characters Last 10 Characters \n0 17 NaN NaN
10 Characters from "fox"  Add "Over there"  Replace "lazy" with "funny" \n0                       NaN              NaN                       NaN

Uppercase  Lowercase  Capitalize Words  Split Words
0       NaN        NaN               NaN         NaN ,
"Employee": Emp ID                Name  Store        Date  Weekly
Start
Payment
0          EMP-001    Bradley Marshall  ST-001  2022-09-27     1084
1          EMP-002      Valerie Gibson  ST-002  2022-04-09     1115
2          EMP-003     Daniel Marquez   ST-003  2023-02-08     1139
3          EMP-004 Elizabeth Rodriguez  ST-004  2023-03-11     1144
4          EMP-005  Adriana Cisneros   ST-001  2022-04-13     1150
5          EMP-006       Kristin Lee   ST-002  2022-01-05     1013
6          EMP-007       Carol Parker  ST-003  2022-04-03     1175
7          EMP-008  Nathaniel Marquez  ST-004  2022-09-07     1072,
"Store":  Store ID Store Name
Address
0  ST-001     East  98982 Adam Ports Suite 231, Los Angeles, CA 91696
1  ST-002     West    845 Lloyd Walk Apt. 693, Los Angeles, CA 91326
2  ST-003    North      078 Cindy Shore, Los Angeles, CA 96017
3  ST-004    South  2320 Saunders Square Suite 940, Los Angeles, C...}
```

然后我们为这两个字典条目分配更具描述性的 DataFrame 名称：

```
In[#]:
emp = df["Employee"]
store = df["Store"]
emp, store

Out[#]:
(    Emp ID                Name  Store Start Date  Weekly Payment
0  EMP-001    Bradley Marshall  ST-001 2022-09-27     1084
1  EMP-002      Valerie Gibson  ST-002 2022-04-09     1115
2  EMP-003     Daniel Marquez   ST-003 2023-02-08     1139
3  EMP-004 Elizabeth Rodriguez  ST-004 2023-03-11     1144
4  EMP-005  Adriana Cisneros   ST-001 2022-04-13     1150
5  EMP-006       Kristin Lee   ST-002 2022-01-05     1013
6  EMP-007       Carol Parker  ST-003 2022-04-03     1175
7  EMP-008  Nathaniel Marquez  ST-004 2022-09-07     1072,
    Store ID Store Name
Address
0  ST-001     East  98982 Adam Ports Suite 231, Los Angeles, CA 91696
1  ST-002     West    845 Lloyd Walk Apt. 693, Los Angeles, CA 91326
2  ST-003    North      078 Cindy Shore, Los Angeles, CA 96017
3  ST-004    South  2320 Saunders Square Suite 940, Los Angeles, C...})
```

Q2：在“Employee”工作表中，为每位员工创建名字、姓氏和电子邮件地址的新列。电子邮件地址的格式为：Lastname_Firstname@bk.com。
为了解决 Q2，我们可以应用 Q1 中演示的切片。然而，如前所述，将切片与 find() 结合用于 DataFrame 中的文本列需要逐行处理，这对于较大的数据集来说可能效率低下。相比之下，使用 `str.split()` 更高效、简洁且符合 Python 风格，特别是与解包赋值结合使用时：

```
In[#]:

emp[["First Name", "Last Name"]] = emp["Name"].str.split(expand=True)
emp

Out[#]:
```

| | Emp ID | Name | Store | Start Date | Weekly Payment | First Name | Last Name |
|---|---|---|---|---|---|---|---|
| 0 | EMP-001 | Bradley Marshall | ST-001 | 2022-09-27 | 1084 | Bradley | Marshall |
| 1 | EMP-002 | Valerie Gibson | ST-002 | 2022-04-09 | 1115 | Valerie | Gibson |
| 2 | EMP-003 | Daniel Marquez | ST-003 | 2023-02-08 | 1139 | Daniel | Marquez |
| 3 | EMP-004 | Elizabeth Rodriguez | ST-004 | 2023-03-11 | 1144 | Elizabeth | Rodriguez |
| 4 | EMP-005 | Adriana Cisneros | ST-001 | 2022-04-13 | 1150 | Adriana | Cisneros |
| 5 | EMP-006 | Kristin Lee | ST-002 | 2022-01-05 | 1013 | Kristin | Lee |
| 6 | EMP-007 | Carol Parker | ST-003 | 2022-04-03 | 1175 | Carol | Parker |
| 7 | EMP-008 | Nathaniel Marquez | ST-004 | 2022-09-07 | 1072 | Nathaniel | Marquez |

在上面的代码片段中，我们用一行代码完成了以下任务：

- `emp["Name"].str`：访问“Name”列的字符串方法，允许你对该 Series 的每个元素应用特定于字符串的操作。
- `.split()`：在每个空白分隔符处分割列中的每个字符串。在这种情况下，这会将名字和姓氏分开。
- `expand=True`：此参数告诉 Pandas 将结果放入单独的列中，而不是一个列表中。如果没有 `expand=True`，分割操作将返回一个列表的 Series。
- `emp[["First Name", "Last Name"]] = ...`：解包分割结果，并将生成的 Series 分别赋值给两个新列。

现在，我们可以根据需要生成电子邮件地址：

```
In[#]:

emp["Email Address"] = emp["Last Name"] + "_" + emp["First Name"] + "@bk.com"
emp

Out[#]:
```

| 员工ID | 姓名 | 门店 | 入职日期 | 周薪 | 名 | 姓 | 电子邮件地址 |
|---|---|---|---|---|---|---|---|
| EMP-001 | Bradley Marshall | ST-001 | 2022-09-27 | 1084 | Bradley | Marshall | Marshall_Bradley@bk.com |
| EMP-002 | Valerie Gibson | ST-002 | 2022-04-09 | 1115 | Valerie | Gibson | Gibson_Valerie@bk.com |
| EMP-003 | Daniel Marquez | ST-003 | 2023-02-08 | 1139 | Daniel | Marquez | Marquez_Daniel@bk.com |
| EMP-004 | Elizabeth Rodriguez | ST-004 | 2023-03-11 | 1144 | Elizabeth | Rodriguez | Rodriguez_Elizabeth@bk.com |
| EMP-005 | Adriana Cisneros | ST-001 | 2022-04-13 | 1150 | Adriana | Cisneros | Cisneros_Adriana@bk.com |
| EMP-006 | Kristin Lee | ST-002 | 2022-01-05 | 1013 | Kristin | Lee | Lee_Kristin@bk.com |
| EMP-007 | Carol Parker | ST-003 | 2022-04-03 | 1175 | Carol | Parker | Parker_Carol@bk.com |
| EMP-008 | Nathaniel Marquez | ST-004 | 2022-09-07 | 1072 | Nathaniel | Marquez | Marquez_Nathaniel@bk.com |

##### Q3：在“Store”工作表中，从门店地址中提取街道、城市和邮政编码。

我们可以使用Q2的字符串分割方法来解决Q3：

```
In[#]:

store[["Street", "City", "Zip Code"]] = store["Address"].str.split(", ", expand=True)
store
```

| | 门店ID | 门店名称 | 地址 | 街道 | 城市 | 邮政编码 |
|---|---|---|---|---|---|---|
| 0 | ST-001 | East | 98982 Adam Ports Suite 231, Los Angeles, CA 91696 | 98982 Adam Ports Suite 231 | Los Angeles | CA 91696 |
| 1 | ST-002 | West | 845 Lloyd Walk Apt. 693, Los Angeles, CA 91326 | 845 Lloyd Walk Apt. 693 | Los Angeles | CA 91326 |
| 2 | ST-003 | North | 078 Cindy Shore, Los Angeles, CA 96017 | 078 Cindy Shore | Los Angeles | CA 96017 |
| 3 | ST-004 | South | 2320 Saunders Square Suite 940, Los Angeles, C... | 2320 Saunders Square Suite 940 | Los Angeles | CA 91101 |

**Q4：对于街道地址中包含“Suite”或“Apt.”的门店，返回“Complex Building”。否则，返回“Standalone Unit”。**

如前所述，我们使用`in`关键字来检查子字符串是否存在于单个字符串中，或检查是否在可迭代对象（如列表）中存在。但是，当处理Pandas Series（如DataFrame中的文本列）时，你需要使用`.str.contains()`方法来检查列中每个字符串是否包含子字符串。

```
In[#]:

# 检查"Store Name"列的每个字符串中是否包含"East"
east = store["Store Name"].str.contains("East")
east

Out[#]:
0     True
1    False
2    False
3    False
Name: Store Name, dtype: bool
```

现在，我们可以创建条件并使用`np.where()`来解决Q4。请复习第5章以了解`np.where()`的用法。

280 ■ Python for Excel Users

```
In[#]:

import numpy as np

cond_q4 = (store["Address"].str.contains("Suite")) |
(store["Address"].str.contains("Apt."))
cond_q4

Out[#]:
0    True
1    True
2    False
3    True
Name: Address, dtype: bool

In[#]:
store["Q4"] = np.where(cond_q4, "Complex Building",
"Standalone Unit")
store

Out[#]:
```

| | 门店ID | 门店名称 | 地址 | 街道 | 城市 | 邮政编码 | Q4 |
|---|---|---|---|---|---|---|---|
| 0 | ST-001 | East | 98982 Adam Ports Suite 231, Los Angeles, CA 91696 | 98982 Adam Ports Suite 231 | Los Angeles | CA 91696 | Complex Building |
| 1 | ST-002 | West | 845 Lloyd Walk Apt. 693, Los Angeles, CA 91326 | 845 Lloyd Walk Apt. 693 | Los Angeles | CA 91326 | Complex Building |
| 2 | ST-003 | North | 078 Cindy Shore, Los Angeles, CA 96017 | 078 Cindy Shore | Los Angeles | CA 96017 | Standalone Unit |
| 3 | ST-004 | South | 2320 Saunders Square Suite 940, Los Angeles, C... | 2320 Saunders Square Suite 940 | Los Angeles | CA 91101 | Complex Building |

请注意，我们开发的条件与Excel中Q4的解决方案不同。在Excel中，我们不能直接使用OR来解决Q4，因为ISERROR()仅在存在错误时返回TRUE。这要求在使用ISERROR()时反转逻辑条件。相比之下，Python的np.where()直接支持任何逻辑表达式。此外，Python中的`.str.contains()`方法比Excel的SEARCH()函数更直接。因此，Python中的cond_q4解决方案比Excel的方法更简洁、可读且直观。

### 7.4 讨论

1. 功能与灵活性
    1) Excel：提供基本的文本处理函数，如LEFT()、RIGHT()、MID()、SEARCH()和ISERROR()。这些对于子字符串提取、查找字符或处理错误等简单任务来说已经足够。然而，当处理复杂逻辑时，这些函数可能会变得繁琐。例如，组合多个函数来处理嵌套逻辑或错误条件需要创造性的变通方法，使得公式冗长且可读性降低。
    2) Python：提供丰富的字符串操作方法（.split()、.strip()、.replace()、.contains()等），这些方法既直接又通用。通过Pandas进行向量化操作，可以高效地处理整列文本。像numpy（np.where）和Pandas这样的库支持直接进行逻辑操作，简化了复杂的条件语句。
2. 可读性与可维护性
    1) Excel：复杂的公式可能很快变得难以阅读、调试或维护，尤其是嵌套函数和条件逻辑。
    2) Python：Python代码更具模块化和可读性，函数和库使得即使复杂的任务也清晰简洁。
3. 可扩展性
    1) Excel：适用于中小型数据集，但由于性能限制，在处理大量数据时会遇到困难。
    2) Python：非常适合大规模文本处理，高效的向量化操作可以处理数百万行数据而不会出现显著的性能问题。
4. 高级功能
    1) Excel：受限于预定义函数；缺乏对高级文本分析（如分词、词干提取或情感分析）的原生支持。
    2) Python：提供广泛的库，如nltk用于基于术语的处理（例如，分词、词干提取、停用词移除）。支持更高级的语言模型和框架（例如，spaCy、Hugging Face Transformers）用于自然语言处理任务，如命名实体识别（NER）、文本生成或情感分析。

虽然Excel足以处理简单的文本处理任务，并且对商业用户来说广泛可用，但Python为文本分析提供了更强大、可扩展和通用的平台。Python使用`nltk`、`spaCy`或基于机器学习的语言模型（如`transformers`）等库处理高级任务的能力，使其成为寻求更深入见解或处理大型数据集或大型语言模型的用户的更优选择。

### 7.5 练习

使用本章涵盖的概念，以“Exercise-Ch07.xlsx”作为数据集完成以下练习。

- **E1：** 在“Text”工作表中，使用基于字符的基本文本函数完成B列到L列指定的任务。
- **E2：** 假设书店启动一个供应商推广项目，为其咖啡材料供应商开发简介网页。在“Supplier”工作表中，检索每个供应商名称的第一个单词作为“FirstWord”，并按照格式创建个人资料页面链接：“https://bookstore/suppliers/FirstWord”。
- **E3：** 在“Supplier”工作表中，从地址中提取街道、城市和邮政编码。

# 第8章

## 日期处理

日期信息是有效业务决策的基石，为数据提供时间背景和结构。它使组织能够跟踪随时间变化的趋势、预测未来表现并高效地管理日程安排。例如，与特定日期相关的销售数据可以帮助企业识别季节性模式、优化库存水平或规划营销活动。此外，精确的日期跟踪对于遵守监管截止日期、管理员工日程安排以及确保项目按时交付至关重要。通过利用日期信息，企业可以做出更明智、及时和战略性的决策，使其与运营和财务目标保持一致。

日期信息是有效数据分析不可或缺的一部分，Excel和Python都提供了强大的日期相关数据管理功能。Excel凭借其用户友好的界面和内置函数（如DATE、YEAR、MONTH和DAY），简化了商业用户常见的日期操作。它非常适合快速识别趋势、执行基本计算和创建基于时间的聚合。另一方面，Python通过Pandas和datetime等库提供了无与伦比的灵活性和可扩展性。这些工具允许进行高级日期解析、转换以及与更大的基于时间的工作流集成。通过探索Excel通过比较Excel和Python处理日期数据的方式，用户可以更好地理解它们各自的优势，并选择最符合其分析需求的工具。

在本章中，我们将比较Excel的日期函数与Python中Pandas和datetime库的方法。你会发现Python更广泛的功能，特别是在与时间序列数据相关的工作流集成方面，超越了Excel的限制。这使得Python成为一个引人注目的选择，因为它在处理更复杂或大规模的日期处理任务时具有多功能性，这证明了从Excel过渡到Python进行高级业务分析是值得的。

### 8.1 使用书店数据集进行日期处理

我们将使用“Bookstore-Ch08.xlsx”文件来探索Excel和Python中的数据可视化工具。该工作簿包含两个工作表：“**Date**”和“**Invoice**”。“**Date**”工作表旨在练习Excel和Python中的基本日期函数。“**Invoice**”工作表则作为在书店场景中应用日期函数的示例。请记住，“**Invoice**”数据集包含第一季度的交易数据。在开始练习之前，请花点时间熟悉这些工作表。

- **Q1：** 在“**Date**”工作表上，使用基本的日期函数或方法完成A列到E列中指定的任务。
- **Q2：** 作为书店经理，你可能需要使用“**Invoice**”数据集创建月度报告，以显示总销售额和平均销售额。
- **Q3：** 此外，你可能还想创建一个折线图来描绘每周的销售趋势，并找出销售额最高的前三周。
- **Q4：** 使用交易中的行项目数量作为活动量度，找出最繁忙的工作日。

### 8.2 EXCEL

Excel提供了几个内置函数来处理日期数据，使得提取、计算和操作日期变得简单直接：

- **TODAY：** 根据系统时钟返回当前日期，每天自动更新。它对于计算持续时间很有用。
- **YEAR：** 从给定日期中提取年份，帮助用户按年份分析数据或根据年度趋势对记录进行分组。
- **MONTH**：从日期中提取月份，实现逐月比较或识别季节性模式。
- **DAY**：从日期中检索月份中的天数，用于每日细分或精确调度。
- **DATE**：通过组合特定的年、月、日输入来构造一个日期，提供了一种创建日期值的方法。
- **WEEKNUM**：返回特定日期在一年中的周数。例如，WEEKNUM("01/10/2024")将返回2，因为它在一年的第二周内。
- **WEEKDAY**：将星期几作为数字返回（例如，1代表星期日，7代表星期六）。例如，WEEKDAY("01/10/2024")将返回4，代表星期三。
- **WORKDAY**：通过加上或减去指定的工作日数来计算未来或过去的日期，排除周末，并可选择排除节假日。例如，WORKDAY("01/10/2024", 5)会在该日期上加上五个工作日。这对于项目规划或计算截止日期至关重要。

这些函数对于常见的商业应用来说直观而强大，允许用户高效地处理和分析日期数据。

**Q1：在“Date”工作表上，使用基本的日期函数或方法完成A列到E列中概述的任务。**

1. 在单元格**A2**中，输入“=today()”：

![](img/3b5ae3913594851f876e289e0b3b5e2a_291_0.png)

如果结果显示为一个大的整数而不是正确的日期，如下所示，不用担心——这不是错误。

![](img/3b5ae3913594851f876e289e0b3b5e2a_291_1.png)

这是因为Excel将日期存储为整数，1900年1月1日表示为1，之后的每一天递增1。你可以通过使用单元格A2上的数字格式选项应用适当的日期格式来轻松解决这个问题。在本例中，我们应用**dd/mm/yyyy**格式，如下图所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_292_0.png)

应用后，你将看到日期以正确的格式显示：

| | A |
|---|---|
| 1 | **Today** |
| 2 | 12/3/2024 |

2. 在单元格**B2**、**C2**和**D2**中，分别输入以下公式：“=YEAR(A2)”、“=MONTH(A2)”、“=DAY(A2)”。这些公式将从**A2**中的日期提取年、月、日，产生如下所示的结果：

| B | C | D |
|---|---|---|
| **Year** | **Month** | **Day** |
| 2024 | 12 | 3 |

3. 在单元格E2中，创建一个**DATE()**公式，并使用公式生成器分别引用**B2**、**C2**和**D2**这三个参数，如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_293_0.png)

结果将与步骤1中获得的今天的日期相匹配。

4. 在单元格F2中，输入“=WEEKNUM(E2)”：

| F |
|---|
| **Week** |
| =WEEKNUM(E2) |

鉴于E2中的值为“12/3/2024”，结果将是49。

5. 在单元格**G2**中，输入“=WEEKDAY(E2, 2)”：

![](img/3b5ae3913594851f876e289e0b3b5e2a_294_0.png)

我们将第二个参数设置为2，使星期一对应1，依此类推。因此，鉴于**E2**中的值为“12/3/2024”，输出将是2。

6. 在单元格**H2**中，输入公式“=E2 + 10”，你将看到结果“12/13/2024”，因为Excel将日期存储为整数：

![](img/3b5ae3913594851f876e289e0b3b5e2a_294_1.png)

请注意，你的结果可能有所不同，因为我们使用了今天的日期作为**Q1**的参考示例。

**Q2：在“Invoice”工作表上，生成显示总销售额和平均销售额的月度报告。**

为了解决**Q2**，我们将利用第3章介绍的数据透视表。我们已经知道“**PivotTable Fields**”面板提供了拖放功能来自定义数据透视表。

1. 要创建按月分组的聚合，请将“**Date**”字段从列表拖到“**Rows**”部分。日期最初会展开为月份、日期和完整日期，如下图所示。由于我们只需要按月分组的数据，你可以通过右键单击这些项目并选择“Remove”来移除日期和完整日期级别。

![](img/3b5ae3913594851f876e289e0b3b5e2a_295_0.png)

2. 然后，进一步将“Extension – Discounted”拖到“Values”部分。要在数据透视表中包含平均金额，只需将“Extension – Discounted”字段再次拖到“Values”部分。然后通过单击“Values”部分中项目末尾的Φ图标来更改其聚合函数：

![](img/3b5ae3913594851f876e289e0b3b5e2a_296_0.png)

经过进一步格式化后，你可以查看上述拖放操作的结果，如下所示：

| | A | B | C |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | **Month** | **Sales Totals** | **Daily Average** |
| 4 | Jan | $30,682.04 | $45.45 |
| 5 | Feb | $29,128.59 | $44.88 |
| 6 | Mar | $32,612.66 | $47.13 |
| 7 | **Grand Total** | **$92,423.29** | **$45.84** |

**Q3：创建一个折线图来描绘每周的销售趋势，并找出销售额最高的前三周。**

为了解决**Q3**，我们首先使用**WEEKNUM()**获取“**Invoice**”工作表（或**sales**表）中每笔交易的周数。然后使用数据透视表创建按周分组的聚合。

1. 在单元格**S2**中，输入标签“Week”以向销售表添加新列。Excel表将自动扩展以包含**S**列，如下图所示。这是Excel表的一个关键特性：添加到表中的任何新列或新行都会自动纳入其范围。

![](img/3b5ae3913594851f876e289e0b3b5e2a_297_0.png)

2. 在单元格**S2**中，输入“=WEEKNUM(”并引用“**Date**”列：

![](img/3b5ae3913594851f876e289e0b3b5e2a_297_1.png)

公式被接受后，Excel表将自动将其应用于该列的所有行，如下图所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_297_2.png)

3. 接下来，通过将“**周**”字段拖动到“**行**”区域，并将“Extension – Discounted”拖动到“值”区域，创建一个按周分组的数据透视表：

![](img/3b5ae3913594851f876e289e0b3b5e2a_298_0.png)

请注意，Excel数据透视表在添加新列或新行后，并不总是会自动更新字段。如果“**周**”字段没有出现，你可以使用“**数据透视表分析**”选项卡中的“**刷新**”按钮来更新字段：

![](img/3b5ae3913594851f876e289e0b3b5e2a_298_1.png)

4. 现在，你可以按照第4章Q5中概述的步骤，创建一个折线图来可视化每周销售趋势。

![](img/3b5ae3913594851f876e289e0b3b5e2a_299_0.png)

5. 要找出销售额最高的三个星期，请参考第4章Q1中“使用数据透视表的排序和筛选”部分详述的步骤。我们鼓励你独立复习并完成这些步骤。你可以将你的结果（第11周、第1周、第10周）与下面提供的截图进行核对：

![](img/3b5ae3913594851f876e289e0b3b5e2a_299_1.png)

请注意，对数据透视表进行排序和筛选也会影响关联的数据透视图。为了保留原始的数据透视图，你可以考虑为此任务创建一个单独的数据透视表，以避免混淆。或者，你也可以在找出前三周后，移除排序和筛选效果。

**Q4：使用交易中的行项目数量作为活动度量，找出最繁忙的工作日。**

要解决Q4，我们可以应用与Q3类似的方法。首先，使用**WEEKDAY()**函数确定销售表中每笔交易的工作日编号。然后，使用数据透视表创建一个按工作日分组的聚合。然而，工作日编号可能不够直观，因此我们建议在生成数据透视表之前，使用**VLOOKUP**快速将其转换为更具描述性的名称（例如，“星期一”、“星期二”）。这将使数据更易于解读。

1. 在**W**列和**X**列中，输入如下所示的单元格值：

| W | X |
|---|---|
| Number | Weekday |
| 1 | Sunday |
| 2 | |

接下来，选择单元格**W2**和**W3**，并使用填充柄扩展序列，在**W**列中填充数字1到7。然后，选择单元格**X2**并拖动填充柄，在**X**列中填充相应的工作日，从星期日到星期六。完成的参考表将如下所示：

| W | X |
|---|---|
| Number | Weekday |
| 1 | Sunday |
| 2 | Monday |
| 3 | Tuesday |
| 4 | Wednesday |
| 5 | Thursday |
| 6 | Friday |
| 7 | Saturday |

2. 在单元格**T2**中，输入“=WEEKDAY(”并引用“Date”列，然后接受公式以填充该列的所有行：

![](img/3b5ae3913594851f876e289e0b3b5e2a_301_0.png)

3. 在单元格**U2**中，创建一个**VLOOKUP()**函数以执行精确匹配查找，如下图所示。有关精确匹配所需参数设置的详细说明，请参考第5章的**“补充说明 – IFS() 和 VLOOKUP()”**部分。

![](img/3b5ae3913594851f876e289e0b3b5e2a_301_1.png)

4. 接下来，通过将**“Weekday”**字段拖动到**“行”**区域，并将任何相关列拖动到**“值”**区域，创建一个按工作日分组的数据透视表。由于**Q4**关注的是交易中的项目数量作为度量，请通过点击项目末尾的Φ图标，将聚合函数更改为**“计数”**。

296 ■ Python for Excel Users

![](img/3b5ae3913594851f876e289e0b3b5e2a_302_0.png)

对结果进行排序后，你会发现最繁忙的工作日是**星期五**，共有324个行项目：

| | A | B |
|---|---|---|
| 1 | | |
| 2 | | |
| 3 | 行标签 | 发票编号计数 |
| 4 | Friday | 324 |
| 5 | Wednesday | 318 |
| 6 | Monday | 300 |
| 7 | Thursday | 299 |
| 8 | Sunday | 274 |
| 9 | Tuesday | 251 |
| 10 | Saturday | 250 |
| 11 | 总计 | 2016 |

### 8.3 PYTHON

请参考Jupyter notebook文件“Bookstore-Ch08.ipynb”获取代码，或查看“Bookstore-Ch08.html”文件以查看所有代码的输出。

在Python中，日期不是内置类型，而是通过专门的库来处理，这些库为处理日期和时间数据提供了强大的功能。主要工具是`datetime`模块和Pandas的`.dt`访问器。这两个工具相辅相成，可以无缝集成，为广泛的日期相关任务提供全面的解决方案。`datetime`模块适用于小型数据集或单个日期操作中的简单独立日期处理，而Pandas的`.dt`则针对处理大型数据集和执行复杂的时间序列分析进行了优化，使其成为数据密集型任务的更好工具。

#### 8.3.1 `datetime` 模块

`datetime`模块是Python标准库的一部分，因此通常被称为“模块”，而不是“库”。它提供了以下用于日期和时间操作的关键组件：

- `datetime.date`：一个表示日期组件（例如，年、月、日）的类。
- `datetime.time`：一个表示时间组件（例如，时、分、秒）的类。
- `datetime.datetime`：结合了日期和时间类的属性。
- `datetime.timedelta`：执行加减天、周或其他时间间隔等操作。
- `datetime.strftime`：一个强大的方法，既是通用的格式化器，也是日期和时间的访问器。
- `datetime.strptime`：一个将日期/时间字符串转换为datetime对象的方法。

298 ■ Python for Excel Users

以下代码片段从`datetime`模块导入了这四个类，并按照Q1的要求使用它们以及`strftime`和`strptime`方法。

##### Q1：完成基本的日期函数或方法。

我们首先使用`date`类中的`today()`。请注意，你的结果可能有所不同，因为我们使用的是今天的日期作为参考示例。

```
In[#]:
from datetime import date, time, datetime, timedelta

today = date.today()
print(today)

Out[#]:
2025-03-30
```

##### • 补充说明 – strftime的格式代码

除了默认格式，你还可以使用`strftime`的通用格式代码，以首选格式呈现日期：

###### 年、月、日的代码

**年份代码**

| 格式代码 | 描述 | 示例输出 |
|---|---|---|
| `%Y` | 完整年份（4位数字） | 2024 |
| `%y` | 两位数年份（最后两位） | 24 |

**月份代码**

| 格式代码 | 描述 | 示例输出 |
|---|---|---|
| %B | 完整月份名称 | December |
| %b | 缩写月份名称 | Dec |
| %m | 补零的数字月份 | 12 |

**日期代码**

| 格式代码 | 描述 | 示例输出 |
|---|---|---|
| %d | 月份中的日期（补零） | 03 |
| %-d | 月份中的日期（无前导零） | 3 |
| %A | 完整工作日名称 | Tuesday |
| %a | 缩写工作日名称 | Tue |
| %j | 年中的天数（补零） | 338 |

**其他格式代码**

| 格式代码 | 描述 | 示例输出 |
|---|---|---|
| %A | 完整工作日名称 | Tuesday |
| %a | 缩写工作日名称 | Tue |
| %U | 周数（星期日为第一天，00-53） | 48 |
| %W | 周数（星期一为第一天，00-53） | 49 |
| %H | 小时（00-23） | 14 |
| %I | 小时（01-12，12小时制） | 02 |
| %M | 分钟（00-59） | 30 |
| %S | 秒（00-59） | 45 |
| %p | AM/PM | PM |

```
In[#]:

print(today.strftime("%Y-%m-%d"))  # 数字月份（补零））
print(today.strftime("%m/%d/%Y"))  # 数字月份（补零））
print(today.strftime("%B %-d, %Y"))  # 完整月份名称（日期无前导零））

Out[#]:

2025-03-30
03/30/2025
March 30, 2025
```

300 ■ Python for Excel Users

如上所示，你可以使用不同组合的格式代码以及选定的分隔符（如空格、逗号等）来创建适合你特定需求的自定义日期格式。

你也可以使用内置属性访问日期组件，如下所示：

```
In[#]:

year = today.year
month = today.month
day = today.day
print(year, month, day)

Out[#]:
2025 3 30
```

`date`类还允许你创建任何自定义日期：

```
In[#]:

newdate = date(year, month, day) # 使用“date”生成日期，
月份和日期补零
print(newdate)
2025-03-30

Out[#]:
```

要提取与周相关的数据，你可以使用`strftime()`及其通用的格式代码：

```
In[#]:

###### 周数（基于星期日）
week_num_sunday = today.strftime("%U")

###### 周数（基于星期一）
week_num_monday = today.strftime("%W")

###### 工作日（完整名称）
weekday = today.strftime("%A")

print(f"周数（基于星期日）: {week_num_sunday}")
print(f"周数（基于星期一）: {week_num_monday}")
print(f"工作日: {weekday}")

Out[#]:
周数（基于星期日）: 13
周数（基于星期一）: 12
工作日: Sunday

In[#]:

print(today + timedelta(days=10)) # 在当前日期上加10天

Out[#]:
2025-04-09
```

请注意，你不能直接将10加到日期上，因为日期是一个对象，而不是整数。在Python中，你需要使用`timedelta(days=10)`来进行日期运算。

#### 8.3.2 Pandas 的 .dt 访问器

Pandas通过其`.dt`访问器扩展了Python的日期处理能力，该访问器作用于日期时间类型的Series。它非常适合处理时间序列数据和批量日期操作。

1.  **日期组件提取**：
    -   提取年、月、日、星期几、季度或一年中的第几天等日期组件。
2.  **时间序列操作**：
    -   重采样（例如，按月或按周分组）。
    -   用于时间序列分析的日期移位和滞后。
3.  **布尔标志**：
    -   检查属性，如闰年（`.is_leap_year`）或周末（`.dayofweek > 4`）。
4.  **自定义频率**：
    -   使用`pd.date_range`创建自定义日期范围，并调整频率以进行分析。

Pandas中的`.dt`访问器在概念上类似于我们在第7章见过的用于字符串操作的`.str`访问器。这两种访问器都提供了一种方法，可以对包含特定数据类型（`.dt`对应日期时间数据，`.str`对应字符串）的整个Pandas Series或DataFrame列应用操作，从而实现向量化操作。以下代码片段是一些使用Pandas的`.dt`访问器展示高级日期功能的示例：

# 302 ■ 面向Excel用户的Python

```
In[#]:

import pandas as pd

# 提取额外的组件（年、月、日之外）

dates = pd.Series(pd.to_datetime(["2024-12-01", "2024-12-03",
"2024-12-05"]))

print(dates.dt.quarter)     # 输出: 4, 4, 4
print(dates.dt.dayofweek)   # 输出: 6, 1, 3 (星期日, 星期二,
星期四)
print(dates.dt.strftime("%A"))   # 输出: Sunday, Tuesday, Thursday
print(dates.dt.strftime("%j"))   # 输出: 336, 338, 340
print(dates.dt.is_leap_year) # 输出: True, True, True

Out[#]:
0    4
1    4
2    4
dtype: int32
0    6
1    1
2    3
dtype: int32
0    Sunday
1    Tuesday
2    Thursday
dtype: object
0    336
1    338
2    340
dtype: object
0    True
1    True
2    True
dtype: bool

In[#]:

# 检查工作日
print(dates.dt.weekday < 5)  # 输出: False, True, True (周一至周五
= True)

Out[#]:
0    False
1    True
2    True
dtype: bool

In[#]:

# 使用格式代码进行自定义格式化
print(dates.dt.strftime("%A, %B %-d, %Y"))

Out[#]:
0    Sunday, December 1, 2024
1    Tuesday, December 3, 2024
2    Thursday, December 5, 2024
dtype: object
```

```
In[#]:

# 日期算术和偏移
from pandas.tseries.offsets import BDay

print(dates + BDay(3))  # 为每个日期增加3个工作日

Out[#]:
0    2024-12-04
1    2024-12-06
2    2024-12-10
dtype: datetime64[ns]

In[#]:

# 重采样和聚合
time_series = pd.Series([10, 20, 15, 25], index=pd.to_datetime(["2024-12-01", "2024-12-13", "2024-12-01", "2024-12-03"]))
print(time_series.resample("D").mean())  # 填充每日间隔
print(time_series.resample("W").mean())  # 按周重采样

Out[#]:
2024-12-01    12.5
2024-12-02     NaN
2024-12-03    25.0
2024-12-04     NaN
2024-12-05     NaN
2024-12-06     NaN
2024-12-07     NaN
2024-12-08     NaN
2024-12-09     NaN
2024-12-10     NaN
2024-12-11     NaN
2024-12-12     NaN
2024-12-13    20.0
Freq: D, dtype: float64
2024-12-01    12.5
2024-12-08    25.0
2024-12-15    20.0
Freq: W-SUN, dtype: float64

In[#]:

# 生成日期范围
date_range = pd.date_range(start="2024-12-01", end="2024-12-10", freq="B")
print(date_range)  # 范围内的工作日

Out[#]:
DatetimeIndex(["2024-12-02", "2024-12-03", "2024-12-04",
               "2024-12-05",
               "2024-12-06", "2024-12-09", "2024-12-10"],
              dtype="datetime64[ns]", freq="B")
```

上述示例说明了Pandas的`.dt`访问器如何提供基于时间的高级数据分析能力，支持可扩展的操作，如日期提取、重采样和时间序列准备。这些功能超越了Excel的公式驱动方法和Python内置的`datetime`模块，使其成为处理大型、时间索引数据集的强大工具。

#### 8.3.3 使用Pandas处理书店数据的日期

为了解决Q2到Q4，我们使用`read_excel()`方法从“Bookstore-Ch08.xlsx”中导入“Invoice”工作表：

```
In[#]:

import pandas as pd

filepath = "/Users/chi2019/Desktop/Book/Excel Files/Bookstore-Ch08.xlsx" # 根据你的文件位置更改路径

# 对于Windows用户，添加前缀r：
# filepath = r"C:\Users\chi2019\Desktop\Book\Excel Files\Bookstore-Ch08.xlsx"

sales = pd.read_excel(filepath, sheet_name = "Invoice")
print(sales.tail())

Out[#]:

   Invoice  Date       Item       Item Quantity Discount \n   Number         Number                       
2011    998 2023-03-31 PI-007 Baseball Cap      1      0.0   
2012    999 2023-03-31 PI-004      Scarf      3      0.2   
2013    999 2023-03-31 PI-008        Mug      1      0.0   
2014   1000 2023-03-31 PI-005     Gloves      1      0.1   
2015   1000 2023-03-31 PI-016    Handbag      2      0.0   

   Cost  List Extension - Margin  Quantity in Stock \n        Price Discounted                              
2011  4.21    7.02      7.020 2.810                14   
2012  6.79   11.32     27.168 6.798                39   
2013 27.29   45.48     45.480 18.190               38   
2014 13.32   22.20     19.980 6.660                17   
2015 10.75   17.91     35.820 14.320               16   

   Emp ID              Name Start Date  Weekly Store ID \n                                  Payment              
2011 EMP-008 Nathaniel Marquez 2022-09-07     1072 ST-004   
2012 EMP-007      Carol Parker 2022-04-03     1175 ST-003   
2013 EMP-007      Carol Parker 2022-04-03     1175 ST-003   
2014 EMP-001  Bradley Marshall 2022-09-27     1084 ST-001   
2015 EMP-001  Bradley Marshall 2022-09-27     1084 ST-001   

   Store Name                                          Address
2011    South 2320 Saunders Square Suite 940, Los Angeles, C...
2012    North              078 Cindy Shore, Los Angeles, CA 96017
2013    North              078 Cindy Shore, Los Angeles, CA 96017
2014     East 98982 Adam Ports Suite 231, Los Angeles, CA 91696
2015     East 98982 Adam Ports Suite 231, Los Angeles, CA 91696
```

##### Q2：生成显示总销售额和平均销售额的月度报告。

为了解决Q2，我们首先使用`.dt`访问器和`strftime()`格式代码来提取月份名称：

```
In[#]:
sales["Date"].dt.strftime("%B")

Out[#]:
0       January
1       January
2       January
3       January
4       January
...
2011    March
2012    March
2013    March
2014    March
2015    March
Name: Date, Length: 2016, dtype: object
```

接下来，使用提取的月份名称创建数据透视表，生成如下所示的月度汇总报告：

```
In[#]:
q2 = pd.pivot_table(sales, values="Extension - Discounted", index=
sales["Date"].dt.strftime("%B"), aggfunc=["sum", "mean"])
q2

Out[#]:
```

| | sum | mean |
|---|---|---|
| | Extension - Discounted | Extension - Discounted |
| Date | | |
| February | 29128.5940 | 44.882271 |
| January | 30682.0385 | 45.454872 |
| March | 32612.6595 | 47.128121 |

虽然简洁，但对“Date”和“Extension - Discounted”两列使用两个聚合函数会引入三个小问题：1) 索引名称仍然是“Date”而不是“Month”；2) 在q2的列中创建了一个不需要的层次化索引（MultiIndex）；3) 行不是按常规顺序排列。

为了解决第一个问题，我们通过将“Month”赋值给`q2.index.name`来重命名索引：

```
In[#]:
q2.index.name = "Month"
q2
Out[#]:
```

| | sum | mean |
|---|---|---|
| | Extension - Discounted | Extension - Discounted |
| Month | | |
| February | 29128.5940 | 44.882271 |
| January | 30682.0385 | 45.454872 |
| March | 32612.6595 | 47.128121 |

接下来，我们按照第4章Q2中概述的步骤来移除列中的MultiIndex：

```
In[#]:
q2.columns = q2.columns.droplevel(0) # 移除第0级索引
q2
Out[#]:
```

| | Extension - Discounted | Extension - Discounted |
|---|---|---|
| Month | | |
| February | 29128.5940 | 44.882271 |
| January | 30682.0385 | 45.454872 |
| March | 32612.6595 | 47.128121 |

你也可以重命名列标签以消除重复并增强清晰度：q2.columns = ["销售总额", "日均值"]
q2

| | 销售总额 | 日均值 |
|---|---|---|
| 月份 | | |
| 二月 | 29128.5940 | 44.882271 |
| 一月 | 30682.0385 | 45.454872 |
| 三月 | 32612.6595 | 47.128121 |

在 Pandas 中，你可以使用 `loc[]` 来重新排列特定的行：

```python
# 使用 loc[] 和行标签重新排列行
q2 = q2.loc[["January", "February", "March"]]
q2
```

| | 销售总额 | 日均值 |
|---|---|---|
| 月份 | | |
| 一月 | 30682.0385 | 45.454872 |
| 二月 | 29128.5940 | 44.882271 |
| 三月 | 32612.6595 | 47.128121 |

##### Q3：创建折线图以描绘每周销售趋势，并找出销售额最高的前三周。

与 Q2 类似，我们首先使用周数创建一个数据透视表，生成如下所示的每周汇总报告：

```python
q3 = pd.pivot_table(sales, values="Extension - Discounted", index=sales["Date"].dt.strftime("%U"), aggfunc="sum")
q3
```

| | Extension - Discounted |
|---|---|
| **Date** | |
| 01 | 8346.5425 |
| 02 | 6202.4730 |
| 03 | 7021.0645 |
| 04 | 6591.0520 |
| 05 | 5927.2600 |
| 06 | 7927.3525 |
| 07 | 7143.1990 |
| 08 | 7392.4025 |
| 09 | 6664.9965 |
| 10 | 8131.4195 |
| 11 | 9262.9400 |
| 12 | 6780.4990 |
| 13 | 5032.0910 |

然后，我们通过将 "Week" 赋值给 q3.index.name 来重命名索引：

```python
q3.index.name = "Week"
q3
```

| | Extension - Discounted |
|---|---|
| **Week** | |
| 01 | 8346.5425 |
| 02 | 6202.4730 |
| 03 | 7021.0645 |
| 04 | 6591.0520 |
| 05 | 5927.2600 |
| 06 | 7927.3525 |
| 07 | 7143.1990 |
| 08 | 7392.4025 |
| 09 | 6664.9965 |
| 10 | 8131.4195 |
| 11 | 9262.9400 |
| 12 | 6780.4990 |
| 13 | 5032.0910 |

为了清晰起见，我们进一步重命名列标签：

```python
q3.columns = ["销售总额"]
q3
```

| | 销售总额 |
|---|---|
| **Week** | |
| 01 | 8346.5425 |
| 02 | 6202.4730 |
| 03 | 7021.0645 |
| 04 | 6591.0520 |
| 05 | 5927.2600 |
| 06 | 7927.3525 |
| 07 | 7143.1990 |
| 08 | 7392.4025 |
| 09 | 6664.9965 |
| 10 | 8131.4195 |
| 11 | 9262.9400 |
| 12 | 6780.4990 |
| 13 | 5032.0910 |

现在，使用修改后的 q3，我们可以调用 plot() 来快速创建如下所示的折线图：

```python
q3.plot(kind = "line", title="Weekly Sales", marker="o")
```

![](img/3b5ae3913594851f876e289e0b3b5e2a_316_0.png)

要检索 Pandas DataFrame 中数值最大的前三周，你可以使用 `nlargest()` 函数，如第 4 章 Q1 中所介绍。此方法允许你从指定的数值列中获取数值最大的行（并按降序排列）。

```python
# 检索销售额最高的前三周
top_3_weeks = q3.nlargest(3, "销售总额")
top_3_weeks
```

| Week | 销售总额 |
|---|---|
| 11 | 9262.9400 |
| 01 | 8346.5425 |
| 10 | 8131.4195 |

**Q4：使用交易中的行项目数量作为活动度量，找出最繁忙的工作日。**

对于 Q4，我们使用星期名称创建一个数据透视表，生成如下所示的按工作日统计的项目报告：

```python
q4 = pd.pivot_table(sales, values="Invoice Number", index=sales["Date"].dt.strftime("%A"), aggfunc="count")
q4
```

| | Invoice Number |
|---|---|
| Date | |
| Friday | 324 |
| Monday | 300 |
| Saturday | 250 |
| Sunday | 274 |
| Thursday | 299 |
| Tuesday | 251 |
| Wednesday | 318 |

然后我们重命名索引名和列名：

```python
q4.index.name = "Weekday"
q4.columns = ["Count"]
q4
```

| | Count |
|---|---|
| Weekday | |
| Friday | 324 |
| Monday | 300 |
| Saturday | 250 |
| Sunday | 274 |
| Thursday | 299 |
| Tuesday | 251 |
| Wednesday | 318 |

```python
# 检索计数最大的最繁忙工作日
busiest_weekday = q4.nlargest(1, "Count")
busiest_weekday
```

| | Count |
|---|---|
| Weekday | |
| Friday | 324 |

### 8.4 讨论

下表并排比较了 Excel 的日期函数、Python 的 datetime 模块和 Pandas 的 .dt 访问器：

| 功能 | Excel 的日期函数 | Python 的 datetime 模块 | Pandas 的 .dt 访问器 |
| :--- | :--- | :--- | :--- |
| 数据结构 | 基于单元格（逐行） | 单个日期/时间对象 | 基于列/序列（向量化） |
| 操作 | 基本日期函数 (YEAR(), MONTH(), DAY(), WEEKDAY(), WORKDAY()) | 日期提取、日期算术 (timedelta)、解析、格式化 | 更多日期提取、灵活的时间算术、重采样 |
| 时间序列支持 | 有限（手动函数） | 无内置时间序列功能 | 内置时间序列工具 (resample(), date_range()) |
| 可扩展性 | 手动；对于大型数据集较慢 | 非为批量操作设计 | 对于大型数据集扩展性良好 |
| 向量化操作 | 无（公式驱动，逐行） | 无（处理单个对象） | 是（操作整个列） |
| 聚合与分组 | 使用数据透视表有限 | 需要手动实现 | 使用数据透视表和 groupby() 内置聚合 |
| 易用性 | 简单任务易于使用；UI 驱动 | 需要编程知识 | 需要基本的 Pandas 编程知识 |
| 自定义 | 限于 Excel 公式 | 使用 Python 高度可定制 | 使用 DataFrame 方法有广泛选项 |

##### 关键要点

1. Excel 的日期函数：
   1) 易于使用，但公式驱动，对于大型数据集不可扩展。
   2) 适合手动数据分析，但缺乏高级自动化。
2. Python 的 datetime 模块：
   1) 非常适合日期/时间操作、解析和格式化。
   2) 由于专注于单个对象，可扩展性有限。
3. Pandas 的 .dt 访问器：
   1) 最适合具有强大时间序列处理能力的大型数据集。
   2) 支持向量化操作，使其在基于时间的分析中更快、更高效。

虽然 Excel 的日期函数用户友好，但其可扩展性和自动化能力有限。Python 的 datetime 模块提供了强大的日期操作，但缺乏对时间序列聚合的原生支持。Pandas 的 .dt 访问器结合了两者的优点，能够为大型数据集提供强大、可扩展且高效的时间序列分析。

### 8.5 练习

使用本章涵盖的概念，使用“Exercise-Ch08.xlsx”作为数据集完成以下练习。

- **E1：** 使用“**采购订单**”数据集创建月度报告，显示采购的总金额和平均金额。
- **E2：** 创建折线图以描绘每周采购趋势，并找出采购金额最高的前三周。
- **E3：** 找出咖啡豆采购数量最高的工作日。

# 第 9 章
表连接与合并

在数据管理和分析中，信息很少存储在一个单一的、包罗万象的表中。例如，在前面使用“发票”工作表的章节中，我们将发票数据与产品项目、员工和门店相结合。虽然这种简化的方法看似方便，但它引入了**数据冗余**和**数据不一致**的风险。考虑一下四家门店的地址在 2,016 行交易数据中重复出现的情况。每笔交易条目都需要填写门店地址，这增加了记录错误和记录不一致的风险。此外，如果一家门店在四月份更改了地址，则“发票”工作表中的每个相关条目都必须更新以反映这一变化。如果不这样做，可能会产生同一门店地址的多个冲突版本。类似的冗余问题也可能出现在其他重复的数据字段中，例如产品名称、员工入职日期和其他经常引用的信息。

在**数据库理论**中，**规范化**通过最小化冗余并将其组织到多个相关表中来确保数据高效存储。此过程减少了数据重复，提高了**数据完整性**，并优化了**存储管理**。遵循**关系数据库设计**原则，相关数据存储在由共同保持一致性并防止数据不一致、插入错误和更新冲突等异常的关键。

虽然规范化提高了数据库的可靠性，但也意味着没有单个表包含进行综合分析所需的所有信息。例如，一个业务数据库可能会将客户详情、产品信息和订单交易存储在不同的表中。生成完整的销售报告需要使用共享字段（如 CustomerID 或 ProductID）连接这些表。这个**表连接**过程允许数据分析师从规范化结构中重建有意义的数据集，从而在保持底层数据库效率和一致性的同时，支持详细报告、高级分析和业务洞察。

在本章中，我们将探讨**表连接与合并**的概念，比较它们在两个强大工具中的工作方式：Python 中 Pandas 的 **join** 和 **merge** 方法，以及 Excel 中的 **Power Pivot**。虽然 Pandas 是一个基于代码的库，广泛用于数据科学，但 Excel 的 Power Pivot 为业务专业人士提供了图形界面。通过分步指南，本章将说明掌握表连接和合并如何显著改善你的数据分析工作流程。无论你是在编程环境还是电子表格应用程序中工作，理解如何执行表连接都是解锁企业级关系数据库的基础，支持从日常查询到高级数据建模和分析的任务。

## 9.1 常见的表连接类型

**表连接**至关重要，因为它们允许你基于共享字段（称为**键**）将相关记录组合在一起。通过使用共享键在表之间建立连接，连接可以实现更全面、更有意义的分析。如果没有表连接机制，处理规范化数据库将需要繁琐的手动查找，使分析效率低下且容易出错。

在关系数据库中，连接操作用于基于相关列或键组合两个或多个表中的行。**SQL（结构化查询语言）**——在关系数据库中开发的查询语言——定义了四种主要的连接操作类型：**内连接**、**外连接**（也称为**全外连接**）、**左连接**和**右连接**。每种连接类型根据表中键的匹配方式返回不同的行集。下图说明了四种不同连接类型的不同效果：

![](img/3b5ae3913594851f876e289e0b3b5e2a_322_0.png)

1. **内连接：**
   内连接仅返回两个表中都有匹配键的行。如果某个键在一个表中存在但在另一个表中不存在，则该行将不会包含在结果中。你可以将内连接视为两个数据表之间的**“交集”**。

2. **外连接（全外连接）：**
   外连接返回两个表中的所有行。如果某个键在一个表中存在但在另一个表中不存在，结果将包含该行，并用空值（或另一个指定值）填充缺失值。你可以将外连接视为两个数据表之间的**“并集”**。

3. **左连接：**
   左连接返回左表中的所有行以及右表中的任何匹配行。如果某个键在左表中存在但在右表中不存在，结果将包含该行，并用空值（或另一个指定值）填充缺失值。

4. **右连接：**
   右连接返回右表中的所有行以及左表中的任何匹配行。如果某个键在右表中存在但在左表中不存在，结果将包含该行，并用空值（或另一个指定值）填充缺失值。基本上，通过交换两侧的表，可以用左连接替换右连接。

考虑一个业务数据库，其中客户信息和订单记录分开存储。一个包含客户信息的 **Customer** 表包含 **CustomerID** 和 Name 等字段，而另一个 **Order** 表记录销售情况，包含 OrderID、**CustomerID** 和 Amount 等字段。如果我们需要查看已下订单的客户，使用共享 **CustomerID** 的**内连接**仅检索匹配的记录。但是，如果我们想查看**所有客户**，无论他们是否下过订单，从 **Customer** 到 **Order** 的**左连接**将更合适。这种方法确保即使没有订单的客户也被包含在内，尽管 **Amount** 字段为空值。这些简单的示例表明，通过不同的表连接，我们可以将客户信息链接到销售记录，并创建客户交易的不同视图。

- **使用书店数据集进行表连接**
我们将使用 "**Bookstore-Ch09.xlsx**" 文件来探索 **Excel** 和 **Python** 中的**表连接工具**。该工作簿包含一个合并的 "**Invoice**" 工作表，作为表连接的参考，以及五个**规范化表**："**Invoice Head**"、"**Invoice Items**"、"**Item**"、"**Employee**" 和 "**Store**"。这些表的结构旨在演示两个平台上的表连接功能。在深入练习之前，请花点时间查看这些工作表的内容，以更好地理解它们之间的关系。

**Q1：** 通过合并或连接表 "**Invoice Head**"、"**Invoice Items**"、"**Item**"、"**Employee**" 和 "**Store**"，创建一个与 "**Invoice**" 相同的统一表。

**Q2：** 使用 "**Invoice**" 数据集和新连接的数据集，计算每个商店的扩展和利润的总额和平均值。

## 9.2 EXCEL

要在 Excel 中解决这两个问题，我们需要使用 Excel 的 "**Power Pivot**" 工具。**Power Pivot** 是 Excel 2013 及更高版本中的内置功能。它是一个 Excel 加载项，使你能够分析大型数据集、构建复杂的数据模型，并使用来自各种来源的数据创建高级数据透视表。它支持关系数据模型和 **DAX**（数据分析表达式）公式，用于计算列和度量值，以实现强大的数据分析。请按照以下步骤开始使用 **Power Pivot**：

318 ■ 面向 Excel 用户的 Python

1. 在使用 Power Pivot 之前，请检查你的 Excel 版本，确保你拥有 Microsoft 365、Excel 专业增强版或高于 Excel 2013 的独立 Excel 版本。它目前仅在 Windows 版本的 Excel 上可用，不支持 Mac 版 Excel。
2. 要启用 "**Power Pivot**" 加载项，请转到“文件”→“选项”→“加载项”以打开 Office 加载项管理。然后，从下拉菜单中选择“**COM 加载项**”并单击**转到**，如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_324_0.png)

3. 现在，勾选“Microsoft Power Pivot for Excel”并单击确定。

![](img/3b5ae3913594851f876e289e0b3b5e2a_325_0.png)

4. 在“数据”选项卡上，在“数据工具”下，功能区上将出现“管理数据模型”按钮，如下所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_325_1.png)

**Q1：通过合并或连接表 “Invoice Head”、“Invoice Items”、“Item”、“Employee” 和 “Store” 来创建一个统一的表。**

1. 首先，将所有工作表转换为 Excel 表，并分别将它们重命名为 “head”、“lines”、“item”、“emp” 和 “store”。以下是 “head” 的示例：

![](img/3b5ae3913594851f876e289e0b3b5e2a_325_2.png)

2. 在“数据”选项卡上，在“数据工具”下，单击“管理数据模型”按钮以打开 “**Power Pivot**” 环境，如下图所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_326_0.png)

3. 在 **Power Pivot** 窗口中，单击功能区上的 **关系图视图** 以访问用于在已定义表之间创建关系的可视化工具：

![](img/3b5ae3913594851f876e289e0b3b5e2a_326_1.png)

4. 要使用共享列 “**Invoice Number**” 在 “**head**” 和 “**lines**” 表之间创建关系，只需将 “Invoice Number” 字段从 “**head**” 表拖动到 “**lines**” 表中的相应列。此操作将建立关系，如下图所示：

![](img/3b5ae3913594851f876e289e0b3b5e2a_326_2.png)

你可以单击连接 “**head**” 和 “**lines**” 的线来验证关系是否已正确建立，如下图所示：

### 表格连接与合并

5.  按照相同步骤创建其他关系：
    -   使用共享的“Item Number”列关联“lines”和“item”表：
    -   使用共享的“Emp ID”列关联“head”和“emp”表：
    -   使用“emp”和“store”表之间共享的“Store ID”列进行关联：

完成的数据模型包含五个相互关联的表，将显示在图表视图中，如下图所示。此可视化表示确认所有必要的关系已成功建立。

**问题2：** 使用新连接的数据集，计算每个商店的扩展金额和利润的总额与平均值，并将结果与“Invoice”工作表进行比较。

为了解决问题2，我们将使用 **Power Pivot 的计算字段** 功能来计算“**扩展金额 – 折后**”和“**利润**”，然后基于数据模型创建一个 **数据透视表**。这些任务涉及来自不同表的相关列，因此表连接至关重要。例如，计算“**lines**”表中的扩展金额需要来自“**item**”表的“**列表价格**”，通过共享的“**Item Number**”字段进行匹配。如果没有这种关系，此类计算将无法进行，这证明了表连接或合并在数据建模中的关键作用。

1.  在 Power Pivot 窗口中，单击功能区上的 **数据视图**，从图表视图切换到表格视图，在这里你可以查看和处理来自各个表的数据：

    然后，在底部的表选项卡中，选择“lines”表以处理其数据：

2.  要添加计算列，请单击表格最右侧的“添加列”单元格。输入“扩展金额 – 折后”作为新列的标签，如下图所示：

3.  在“扩展金额 – 折后”列的公式栏中，输入“`RELATED(`”并从字段列表中选择“item”[List Price]。字段列表将显示来自相关表的所有可用字段，从而能够通过引用跨表的相关数据来无缝开发 DAX 公式。

4.  现在，完成以下 DAX 公式以计算“扩展金额 – 折后”：

    ```
    =RELATED('item'[List Price]) * lines[Quantity] * (1 - lines[Discount])
    ```

    检查表格的前几行，确保数值计算正确：

    | 扩展金额 - 折后 |
    |---|
    | 129.36 |
    | 106.5645 |
    | 112.833 |
    | 17.901 |
    | 2.2015 |
    | 115.974 |
    | 47.2515 |
    | 33.354 |

5.  按照相同步骤，通过创建以下公式添加新的“利润”列：

    ```
    =lines[Extension - Discounted] - lines[Quantity] * RELATED('item'[Cost])
    ```

    检查前几行的答案：

    | 利润 |
    |---|
    | 51.75 |
    | 31.3545 |
    | 37.623 |
    | 5.271 |
    | 0.6515 |
    | 34.104 |
    | 13.8915 |
    | 11.114 |

6.  在 Power Pivot 功能区上，单击 **数据透视表** 下拉菜单并选择数据透视表，如下所示：

    在 **创建数据透视表** 对话框中，选择 **新工作表**，将数据透视表放置在新工作表上。

7.  你将被引导至数据透视表分析画布，在这里你可以看到数据模型中所有五个表的字段。与传统的数据透视表不同，此界面允许你访问相关表中的字段，提供数据的全面视图。

8.  从数据透视表字段窗格中展开“lines”和“store”表，将“store”表中的“**商店名称**”拖到行区域，并将“lines”表中的“**扩展金额 – 折后**”和“**利润**”各拖到值区域两次。然后将最后两个聚合函数更改为“**平均值**”，如下图所示：

9.  你的数据透视表现在将显示每个商店的销售总额、利润总额以及平均值。你可以通过以下截图验证你的答案：

    | 商店 | 扩展金额 - 折后 求和 | 利润 求和 | 扩展金额 - 折后2 平均值 | 利润2 平均值 |
    |---|---|---|---|---|
    | 东部 | $23,126.82 | $7,998.37 | $45.44 | $14.93 |
    | 北部 | $21,546.23 | $6,943.70 | $44.15 | $14.23 |
    | 南部 | $24,775.27 | $8,043.89 | $48.59 | $15.71 |
    | 西部 | $22,974.97 | $7,475.41 | $45.32 | $14.74 |
    | 总计 | $92,423.29 | $30,062.03 | $45.84 | $14.91 |

    上述数据透视表利用了所有相关表中的字段，实现了超越 Excel 标准功能的高级数据分析。此过程展示了 **Power Pivot** 中的表连接如何简化复杂的数据建模，并通过计算字段和聚合指标支持动态报告。

## 9.3 PYTHON

请参考 Jupyter notebook 文件“Bookstore-Ch09.ipynb”获取代码，或查看“Bookstore-Ch09.html”文件以查看所有代码的输出。

### 9.3.1 Pandas 的 Merge、Join 和 Concat

在许多现实场景中，数据分布在多个表中，每个表包含数据的特定方面或实体。表连接（或合并）在数据处理和分析中扮演着至关重要的角色，它通过组合相关数据、减少冗余、确保数据完整性、支持复杂分析以及提高性能来实现这一目标。它们是处理关系型数据库和结构化表格数据不可或缺的工具。

在 Pandas 中，`merge` 和 `join` 是两种用于基于特定键列或索引组合 DataFrame 的方法。虽然这两种方法实现的目标相似，但它们有不同的用例和语法。`merge` 用于基于列组合 DataFrame，而 `join` 用于基于索引组合 DataFrame。两种方法都提供了控制连接类型以及用于连接的键或索引的选项。另一方面，`concat` 是一个强大的工具，用于直接连接数据集，同时保留其索引和列/行标签，而不考虑数据集之间的关系。在 Pandas 中组合 DataFrame 时，你可以使用最适合你特定用例的方法。

- **Merge**
  Merge 是一个函数，它基于一个或多个公共列（键）组合 DataFrame。它类似于 SQL 的 join 操作。merge 函数提供了多种选项来控制连接类型（inner、outer、left 或 right）以及用于连接的列。

语法：

```
left_df.merge(right_df, how="inner", on=None, left_on=None, right_on=None, suffixes=[]...), 或

pd.merge(left_df, right_df, how="inner", on=None, left_on=None, right_on=None, suffixes=[]...)
```

- `left_df` 和 `right_df`：要合并的 DataFrame。
- `how`：连接类型（"inner"、"outer"、"left" 或 "right"）。默认为 "inner"。
- `on`：用于连接的列。必须在两个 DataFrame 中都存在。
- `left_on`：用作键的左侧 DataFrame 的列。
- `right_on`：用作键的右侧 DataFrame 的列。

##### 连接类型

正如本章开头所讨论的，在组合表时，根据分析目标使用不同类型的连接。内连接仅提取两个表中匹配的记录，提供相关数据的聚焦视图。相比之下，左连接返回第一个表的所有记录，同时包含第二个表的匹配项，确保不会丢失任何关键数据。右连接的工作方式类似，但优先考虑第二个表，而完全外连接则组合两个表的所有记录，在必要时填充缺失值。

下面的示例演示了两个 DataFrame 的内连接，其中两个 DataFrame 共享一个名为 key 的公共列。我们首先使用更 Pythonic 的 df.merge 语法：

```python
import pandas as pd

data1 = {"key": ["A", "B", "C", "D"], "value": [1, 2, 3, 4]}
data2 = {"key": ["B", "D", "E", "F"], "value": [5, 6, 7, 8]}

df1 = pd.DataFrame(data1)
df2 = pd.DataFrame(data2)

merged_df = df1.merge(df2, on="key", how="inner") # 使用 df1.merge 在相同的“key”列上创建内连接
print(df1,"\n", df2,"\n", merged_df)
```

### 9.3.2 数据导入

与第5章一样，我们使用 `read_excel()` 方法一次性导入“Bookstore-Ch09.xlsx”中的所有工作表：

```python
import pandas as pd

filepath = "/Users/chi2019/Desktop/Book/Excel Files/Bookstore-Ch09.xlsx" # 根据你的文件位置更改路径

# 对于Windows用户，需要添加前缀r：
# filepath = r"C:\Users\chi2019\Desktop\Book\Excel Files\Bookstore-Ch09.xlsx"

df = pd.read_excel(filepath, sheet_name = None)
# print(df) # 你可以自己打印所有数据框。
```

```python
df.keys() # 使用keys来列出字典条目
```

```
dict_keys(["Invoice", "Invoice Head", "Invoice Items", "Item", "Employee", "Store"])
```

为方便起见，我们随后为这六个字典条目分配更具描述性的DataFrame名称：

```python
invoice = df["Invoice"]
head = df["Invoice Head"]
lines = df["Invoice Items"]
item = df["Item"]
emp = df["Employee"]
store = df["Store"]
```

### 9.3.3 使用Pandas进行表连接与合并练习

在以下问题中，我们将使用 `merge()` 来演示如何使用共享键列连接Pandas DataFrame。虽然 `join()` 提供类似功能，但它主要基于DataFrame索引工作。请记住，在许多情况下，你可以根据DataFrame的结构，使用 `join()` 作为 `merge()` 的替代方案。

**问题1：通过合并或连接，将表“Invoice Head”、“Invoice Items”、“Item”、“Employee”和“Store”组合成一个统一的表。**

为了简化连接五个DataFrame的过程，我们将使用 `for` 循环一次性合并它们。首先，我们创建一个DataFrame名称列表，并用 `head` 作为主表初始化 `joined`。接下来，我们定义一个共享键列表，对应于用于连接的列。使用 `for` 循环，我们遍历DataFrame列表（不包括主表），并根据其

如上所示，内连接仅返回在df1和df2中都有匹配键的行，具体是键B和D。这代表了df1和df2的交集。此外，来自df1的重叠值列添加了后缀x，而来自df2的值列添加了后缀y。这有助于在合并后区分同名列。你也可以使用 `suffixes` 参数来定义自定义后缀。

下面的示例演示了一个内连接，其中两个数据框使用不同的列名作为键。这次我们使用 `pd.merge` 的语法：

```python
data1 = {"k1": ["A", "B", "C", "D"], "value": [1, 2, 3, 4]}
data2 = {"k2": ["B", "D", "E", "F"], "value": [5, 6, 7, 8]}

df1 = pd.DataFrame(data1)
df2 = pd.DataFrame(data2)

merged_df = pd.merge(df1, df2, left_on="k1", right_on="k2", how="inner") # 在两个不同的键列上进行内连接
print(df1,"\n", df2,"\n", merged_df)
```

```
  k1  value
0   A       1
1   B       2
2   C       3
3   D       4

  k2  value
0   B       5
1   D       6
2   E       7
3   F       8

  k1  value_x k2  value_y
0   B        2  B        5
1   D        4  D        6
```

在下面的示例中，我们演示了如何使用Python的 `方法链` 一次性对三个数据框执行 `outer` 连接：

```python
# 创建第一个数据框
df1 = pd.DataFrame({"key": ["A", "B", "C", "D"],
                    "value1": [1, 2, 3, 4]})
# 创建第二个数据框
df2 = pd.DataFrame({"key": ["B", "D", "E", "F"],
                    "value2": [5, 6, 7, 8]})
# 创建第三个数据框
df3 = pd.DataFrame({"key": ["A", "C", "E", "G"],
                    "value3": [9, 10, 11, 12]})
# 在“key”列上连接数据框
merged_df = pd.merge(pd.merge(df1, df2, on="key", how="outer"), df3,
                     on="key", how="outer")

print(merged_df)
```

```
   key  value1  value2  value3
0    A     1.0     NaN     9.0
1    B     2.0     5.0     NaN
2    C     3.0     NaN    10.0
3    D     4.0     6.0     NaN
4    E     NaN     7.0    11.0
5    F     NaN     8.0     NaN
6    G     NaN     NaN    12.0
```

在这个例子中，我们创建了三个数据框——df1、df2和df3——每个都包含一个键列和一个不同的值列。使用 `pd.merge()` 函数，我们在 `key` 列上执行 `outer` 连接，以组合所有三个数据框。生成的 `merged_df` 包含来自原始数据框的所有行，并在数据不可用的地方添加了缺失值（表示为 `NaN`）。

**注意：** `NaN` 代表“非数字”，是许多编程语言和库（包括Python及其流行的库如NumPy和Pandas）中使用的一种特殊浮点值。它表示数据集或计算中的缺失、未定义或不可表示的值。

##### 连接

除了 `merge`，还有一个 `join` 方法可用于基于索引组合DataFrame。与基于键列连接数据框的 `merge` 不同，要使用 `join` 方法，你需要将每个数据框的索引设置为键列。

语法：
`left_df.join(right_df, how="left", on=None, lsuffix="", rsuffix="", ...)`

- `right_df`：要与调用DataFrame（left_df）连接的DataFrame。
- `how`：连接类型（“left”、“right”、“outer”或“inner”）。默认为“left”。
- `on`：用于连接的列。默认为None（基于索引连接）。
- `lsuffix`：添加到left_df重叠列的后缀。
- `rsuffix`：添加到right_df重叠列的后缀。

下面的示例展示了如何使用 `set_index` 函数将索引设置为每个数据框中的键列，从而连接两个数据框。由于两个数据集都有相同的列名“Value”，因此有必要为 `lsuffix` 和 `rsuffix`（或至少其中一个）分配不同的后缀：

```python
# 创建两个DataFrame
data1 = {"ID1": [1, 2, 3, 4], "Value": [10, 20, 30, 40]}
data2 = {"ID2": [2, 4, 5, 6], "Value": [50, 60, 70, 80]}

df1 = pd.DataFrame(data1)
df2 = pd.DataFrame(data2)

# 将“ID”列设置为两个DataFrame的索引
df1 = df1.set_index("ID1")
df2 = df2.set_index("ID2")

# 在“ID1”和“ID2”列上连接DataFrame，因为它们是索引（内连接）
joined_df = df1.join(df2, how="inner", lsuffix = "_A", rsuffix = "_B")

print(joined_df)
```

```
   Value_A  Value_B
2       20       50
4       40       60
```

请注意，如果你执行 `df1.set_index(“ID”)` 而不将结果赋值回df1，则“ID1”列不会在df1中设置为索引。或者，你可以在 `set_index()` 方法中使用 `inplace=True` 参数来就地修改原始DataFrame。

##### 连接

Pandas的 `concat()` 用于沿特定轴（行或列）连接多个DataFrame或Series对象。以下是使用 `pd.concat()` 的一些关键特性和示例：

1. 沿行（axis=0）基本连接DataFrame：

```python
df1 = pd.DataFrame({"A": [1, 2], "B": [3, 4]})
df2 = pd.DataFrame({"A": [5, 6], "B": [7, 8]})

result = pd.concat([df1, df2], axis=0)
print(result)
```

```
   A  B
0  1  3
1  2  4
0  5  7
1  6  8
```

2. 沿列（axis=1）连接DataFrame：

```python
result = pd.concat([df1, df2], axis=1)
print(result)
```

```
   A  B  A  B
0  1  3  5  7
1  2  4  6  8
```

请注意，原始DataFrame的列标签被保留。你可以使用 `keys` 参数在列上创建MultiIndex，以区分原始DataFrame：

```python
result = pd.concat([df1, df2], axis=1, keys=["df1", "df2"])
print(result)
```

```
      df1     df2
       A  B  A  B
0      1  3  5  7
1      2  4  6  8
```

```python
print(result.columns)
```

```
MultiIndex([("df1", "A"),
           ("df1", "B"),
           ("df2", "A"),
           ("df2", "B")],
          )
```

3. 使用 `ignore_index` 参数处理索引重复：

```python
result = pd.concat([df1, df2], axis=0, ignore_index=True)
print(result)
```

```
   A  B
0  1  3
1  2  4
2  5  7
3  6  8
```

```python
result.loc[1,["A","B"]]
```

```
A    2
B    4
Name: 1, dtype: int64
```

4. 连接具有不同列的DataFrame：

```python
df3 = pd.DataFrame({"C": [1, 2], "D": [3, 4]})
result = pd.concat([df1, df3], axis=0)
print(result)
```

```
     A    B    C    D
0  1.0  3.0  NaN  NaN
1  2.0  4.0  NaN  NaN
0  NaN  NaN  1.0  3.0
1  NaN  NaN  2.0  4.0
```

在这种情况下，生成的DataFrame将包含来自两个原始DataFrame的所有列，并为缺失数据填充NaN值。

## 336 ■ 面向 Excel 用户的 Python

使用 `merge()` 函数根据各自的键进行合并。这种方法实现了合并过程的自动化，并简化了代码。

```
In[#]:

data_frames = [head, lines, item, emp, store] # 创建一个 DataFrame 名称列表
joined = data_frames[0] # 使用 `head` 作为主表初始化 `joined`
keys = ["Invoice Number", "Item Number", "Emp ID", "Store ID"] # 定义共享键列表
i=0 # 用于在 for 循环中访问键的计数器

for df in data_frames[1:]:
    joined = joined.merge(df, on=keys[i], how="inner") # 根据键将每个表与 `joined` DataFrame 进行合并
    i+=1
print(joined)

Out[#]:

   Invoice Number  Date     Emp ID Item Number  Quantity  Discount  
0               1  2023-01-01  EMP-003      PI-003         3      0.00   
1               1  2023-01-01  EMP-003      PI-012         3      0.15   
2               2  2023-01-01  EMP-006      PI-012         3      0.10   
3               3  2023-01-01  EMP-002      PI-007         3      0.15   
4               3  2023-01-01  EMP-002      PI-011         1      0.15   
...           ...         ...       ...         ...       ...       ...   
2011          998  2023-03-31  EMP-008      PI-001         2      0.15   
2012          999  2023-03-31  EMP-007      PI-008         1      0.00   
2013          999  2023-03-31  EMP-007      PI-004         3      0.20   
2014         1000  2023-03-31  EMP-001      PI-005         1      0.10   
2015         1000  2023-03-31  EMP-001      PI-016         2      0.00   

          Item  Cost  List Price  Quantity in Stock              Name  
0       Jacket  25.87       43.12                 44    Daniel Marquez   
1          Pen  25.07       41.79                 32    Daniel Marquez   
2          Pen  25.07       41.79                 32      Kristin Lee   
3  Baseball Cap   4.21        7.02                 14   Valerie Gibson   
4  Stuffed Mascot   1.55        2.59                 22   Valerie Gibson   
...         ...    ...         ...                ...               ...   
2011     Hoodie  26.00       43.34                 45  Nathaniel Marquez   
2012        Mug  27.29       45.48                 38      Carol Parker   
2013      Scarf   6.79       11.32                 39      Carol Parker   
2014     Gloves  13.32       22.20                 17  Bradley Marshall   
2015    Handbag  10.75       17.91                 16  Bradley Marshall   

   Store ID  Start Date  Weekly Payment Store Name  
0   ST-003  2023-02-08            1139      North   
1   ST-003  2023-02-08            1139      North   
2   ST-002  2022-01-05            1013       West   
3   ST-002  2022-04-09            1115       West   
4   ST-002  2022-04-09            1115       West   
...     ...         ...             ...        ...   
2011  ST-004  2022-09-07            1072      South   
2012  ST-003  2022-04-03            1175      North   
2013  ST-003  2022-04-03            1175      North   
2014  ST-001  2022-09-27            1084      East   
2015  ST-001  2022-09-27            1084      East   

                          Address  
0                078 Cindy Shore, Los Angeles, CA 96017  
1                078 Cindy Shore, Los Angeles, CA 96017  
2    845 Lloyd Walk Apt. 693, Los Angeles, CA 91326  
3    845 Lloyd Walk Apt. 693, Los Angeles, CA 91326  
4    845 Lloyd Walk Apt. 693, Los Angeles, CA 91326  
...  ...  
2011  2320 Saunders Square Suite 940, Los Angeles, C...  
2012                078 Cindy Shore, Los Angeles, CA 96017  
2013                078 Cindy Shore, Los Angeles, CA 96017  
2014  98982 Adam Ports Suite 231, Los Angeles, CA 91696  
2015  98982 Adam Ports Suite 231, Los Angeles, CA 91696  

[2016 rows x 16 columns]
```

虽然上面的 `for` 循环即使与 Excel 的 Power Pivot 相比也高效且简洁，但它可以变得更加 Pythonic。下面的优化代码片段使用了 Python 的 `zip()` 函数来配对 "data_frames" 和 "keys" 列表中的元素，从而消除了对单独索引计数器的需求：

```
In[#]:

joined_zip = data_frames[0] # 使用 `head` 作为主表初始化一个新的 `joined_zip`

# 使用 zip() 进行合并，无需索引计数器
for df, key in zip(data_frames[1:], keys):
    joined_zip = joined_zip.merge(df, on=key, how="inner")

print(joined_zip)

Out[#]:

   Invoice Number        Date Emp ID Item Number  Quantity Discount  
0               1  2023-01-01 EMP-003     PI-003        3     0.00   
1               1  2023-01-01 EMP-003     PI-012        3     0.15   
2               2  2023-01-01 EMP-006     PI-012        3     0.10   
3               3  2023-01-01 EMP-002     PI-007        3     0.15   
4               3  2023-01-01 EMP-002     PI-011        1     0.15   
...           ...         ...     ...        ...      ...      ...   
2011          998  2023-03-31 EMP-008     PI-001        2     0.15   
2012          999  2023-03-31 EMP-007     PI-008        1     0.00   
2013          999  2023-03-31 EMP-007     PI-004        3     0.20   
2014         1000  2023-03-31 EMP-001     PI-005        1     0.10   
2015         1000  2023-03-31 EMP-001     PI-016        2     0.00   

          Item  Cost  List Price  Quantity  
0       Jacket  25.87       43.12        44   
1          Pen  25.07       41.79        32   
2          Pen  25.07       41.79        32   
3  Baseball Cap   4.21        7.02        14   
4  Stuffed Mascot   1.55        2.59        22   
...         ...    ...         ...       ...   
2011     Hoodie  26.00       43.34        45   
2012        Mug  27.29       45.48        38   
2013      Scarf   6.79       11.32        39   
2014     Gloves  13.32       22.20        17   
2015    Handbag  10.75       17.91        16   

              Name  
0  Daniel Marquez   
1  Daniel Marquez   
2      Kristin Lee   
3   Valerie Gibson   
4   Valerie Gibson   
...               ...   
2011  Nathaniel Marquez   
2012      Carol Parker   
2013      Carol Parker   
2014  Bradley Marshall   
2015  Bradley Marshall   

    Store ID Start Date  Weekly Payment Store Name  
0    ST-003 2023-02-08          1139    North  
1    ST-003 2023-02-08          1139    North  
2    ST-002 2022-01-05          1013    West  
3    ST-002 2022-04-09          1115    West  
4    ST-002 2022-04-09          1115    West  
...  ...    ...                 ...     ...  
2011 ST-004 2022-09-07          1072    South  
2012 ST-003 2022-04-03          1175    North  
2013 ST-003 2022-04-03          1175    North  
2014 ST-001 2022-09-27          1084    East  
2015 ST-001 2022-09-27          1084    East  

    Address  
0    078 Cindy Shore, Los Angeles, CA 96017  
1    078 Cindy Shore, Los Angeles, CA 96017  
2    845 Lloyd Walk Apt. 693, Los Angeles, CA 91326  
3    845 Lloyd Walk Apt. 693, Los Angeles, CA 91326  
4    845 Lloyd Walk Apt. 693, Los Angeles, CA 91326  
...  ...  
2011 2320 Saunders Square Suite 940, Los Angeles, C...  
2012 078 Cindy Shore, Los Angeles, CA 96017  
2013 078 Cindy Shore, Los Angeles, CA 96017  
2014 98982 Adam Ports Suite 231, Los Angeles, CA 91696  
2015 98982 Adam Ports Suite 231, Los Angeles, CA 91696  

[2016 rows x 16 columns]
```

###### • 补充说明 – zip() 函数

`zip()` 函数是 Python 的一个内置函数，它接受可迭代对象（如列表、元组等），将它们聚合成对，并返回一个元组的迭代器。然后你可以在 `for` 循环中使用它，或者将 zip 对象转换为列表或元组。

下面是一个使用 `zip()` 配对三个列表的示例：

```
In[2]:

a = [[1, 2], [3, 4], [5, 6]]
b = ["rock", "paper", "scissors"]
c = ["x", "y", "z"]

zipped = zip(a, b, c)

for num, word, var in zipped: # 解包 zipped
    print(f"List a are {num}, list b are {word}, and list c are {var}")

Out[#]:
List a are [1, 2], list b are rock, and list c are x
List a are [3, 4], list b are paper, and list c are y
List a are [5, 6], list b are scissors, and list c are z
```

###### 关于 zip() 的关键须知

1. zip 对象只能迭代一次

请注意，`zip()` 返回的是一个 zip 对象。在 Python 中，zip 对象是一个迭代器，与可迭代对象（如列表和元组）不同，迭代器不存储数据元素。因此，它只能被迭代一次。这就是为什么下面第二次调用 "zipped" 时什么也不打印，因为它在第一次调用（第一个 `for` 循环）时就已经耗尽了：

```
In[#]:
for num, word, var in zipped: # 第二次调用 “zipped” 不打印任何内容
    print(f"List a are {num}, list b are {word}, and list c are {var}")
type(zipped)
Out[#]:
zip
```

如果你想存储可迭代的数据元素以供后续重用，你可以将 zip 对象转换为列表（或元组），然后根据需要多次遍历该列表：

```
In[#]:
zipped = zip(a, b, c)
list_of_zips = list(zipped) # 使用 list() 方法将 zip 对象转换为列表
for num, word, var in list_of_zips: # 使用列表进行循环
    print(f"List a are {num}, list b are {word}, and list c are {var}")
print(list_of_zips) # 列表仍然存在
Out[#]:
List a are [1, 2], list b are rock, and list c are x
List a are [3, 4], list b are paper, and list c are y
List a are [5, 6], list b are scissors, and list c are z
[([1, 2], “rock”, “x”), ([3, 4], “paper”, “y”), ([5, 6], “scissors”, “z”)]
```

###### 2. 最短长度规则

默认情况下，`zip()` 使用所有被合并的可迭代对象（如列表）中最短的长度。它会从输入列表中配对元素，直到最短的列表耗尽，然后丢弃较长列表中的多余元素。

```
In[#]:

a = [[1, 2], [3, 4]] # a 的长度最短
b = ["rock", "paper", "scissors"]
c = ["x", "y", "z", "test", 1, 2, 3]

zipped = zip(a, b, c)

for num, word, var in zipped: # 在最短列表处停止，因为
    zip 逐个配对元素
    print(f"List a are {num}, list b are {word}, and list c are {var}")

Out[#]:

List a are [1, 2], list b are rock, and list c are x
List a are [3, 4], list b are paper, and list c are y
```

`zip()` 函数在**线性建模**中特别有用，它将因变量（目标）与自变量（特征）配对，从而简化数据准备过程。这使得将配对输入传递给函数或模型变得更加直接。它在机器学习和统计建模中被广泛使用。

##### 问题2：使用新连接的数据集，按门店计算扩展额和利润的总额与平均值。

由于 `joined` 数据框中已包含所有必要的列，我们可以使用以下代码轻松创建 `Extension - Discounted` 和 `Margin` 列：

```
In[#]:

joined["Extension - Discounted"] = joined["List Price"] * \
    joined["Quantity"] * (1 - joined["Discount"])
joined["Margin"] = joined["Extension - Discounted"] - \
    joined["Quantity"] * joined["Cost"]
print(joined)
```

```
Out[#]:

   Invoice Number       Date Emp ID Item Number Quantity Discount
0              1 2023-01-01 EMP-003      PI-003        3     0.00
1              1 2023-01-01 EMP-003      PI-012        3     0.15
2              2 2023-01-01 EMP-006      PI-012        3     0.10
3              3 2023-01-01 EMP-002      PI-007        3     0.15
4              3 2023-01-01 EMP-002      PI-011        1     0.15
...          ...        ...      ...          ...      ...      ...
2011         998 2023-03-31 EMP-008      PI-001        2     0.15
2012         999 2023-03-31 EMP-007      PI-008        1     0.00
2013         999 2023-03-31 EMP-007      PI-004        3     0.20
2014        1000 2023-03-31 EMP-001      PI-005        1     0.10
2015        1000 2023-03-31 EMP-001      PI-016        2     0.00

         Item  Cost List Price Quantity              Name
0       Jacket 25.87      43.12       44    Daniel Marquez
1          Pen 25.07      41.79       32    Daniel Marquez
2          Pen 25.07      41.79       32      Kristin Lee
3  Baseball Cap  4.21       7.02       14    Valerie Gibson
4 Stuffed Mascot  1.55       2.59       22    Valerie Gibson
...          ...      ...       ...       ...            ...
2011      Hoodie 26.00      43.34       45 Nathaniel Marquez
2012         Mug 27.29      45.48       38      Carol Parker
2013       Scarf  6.79      11.32       39      Carol Parker
2014      Gloves 13.32      22.20       17  Bradley Marshall
2015     Handbag 10.75      17.91       16  Bradley Marshall

   Store ID Start Date  Weekly Payment Store Name
0   ST-003 2023-02-08            1139      North
1   ST-003 2023-02-08            1139      North
2   ST-002 2022-01-05            1013       West
3   ST-002 2022-04-09            1115       West
4   ST-002 2022-04-09            1115       West
...      ...        ...            ...       ...
2011   ST-004 2022-09-07            1072      South
2012   ST-003 2022-04-03            1175      North
2013   ST-003 2022-04-03            1175      North
2014   ST-001 2022-09-27            1084       East
2015   ST-001 2022-09-27            1084       East

                                          Address
0              078 Cindy Shore, Los Angeles, CA 96017
1              078 Cindy Shore, Los Angeles, CA 96017
2    845 Lloyd Walk Apt. 693, Los Angeles, CA 91326
3    845 Lloyd Walk Apt. 693, Los Angeles, CA 91326
4    845 Lloyd Walk Apt. 693, Los Angeles, CA 91326
...                                              ...
2011 2320 Saunders Square Suite 940, Los Angeles, C...
2012              078 Cindy Shore, Los Angeles, CA 96017
2013              078 Cindy Shore, Los Angeles, CA 96017
2014 98982 Adam Ports Suite 231, Los Angeles, CA 91696
2015 98982 Adam Ports Suite 231, Los Angeles, CA 91696
   Extension - Discounted    Margin
0              129.3600  51.7500
1              106.5645  31.3545
2              112.8330  37.6230
3                   17.9010   5.2710
4                    2.2015   0.6515
...                   ...      ...
2011                73.6780  21.6780
2012                45.4800  18.1900
2013                27.1680   6.7980
2014                19.9800   6.6600
2015                35.8200  14.3200

[2016 rows x 18 columns]
```

为了匹配“发票”表结构的列顺序，请按照以下步骤重新组织 `joined` 数据框，并将结果保存为名为 `new_invoice` 的新数据框。

```
In[#]:

cols = invoice.columns
cols

Out[#]:

Index(["Invoice Number", "Date", "Item Number", "Item", "Quantity",
       "Discount",
       "Cost", "List Price", "Extension - Discounted", "Margin",
       "Quantity in Stock", "Emp ID", "Name", "Start Date", "Weekly
       Payment",
       "Store ID", "Store Name", "Address"],
      dtype="object")

In[#]:

new_invoice = joined[cols] # 使用 invoice 的列顺序重新组织
"joined" 数据框
print(new_invoice)

Out[#]:

   Invoice Number        Date Item Number             Item  Quantity
0               1  2023-01-01      PI-003           Jacket         3
1               1  2023-01-01      PI-012              Pen         3
2               2  2023-01-01      PI-012              Pen         3
3               3  2023-01-01      PI-007       Baseball Cap         3
4               3  2023-01-01      PI-011  Stuffed Mascot         1
...           ...         ...         ...              ...       ...
2011          998  2023-03-31      PI-001           Hoodie         2
2012          999  2023-03-31      PI-008              Mug         1
2013          999  2023-03-31      PI-004            Scarf         3
2014         1000  2023-03-31      PI-005           Gloves         1
2015         1000  2023-03-31      PI-016         Handbag         2

   Discount  Cost  List Price  Extension - Discounted  Margin
0      0.00  25.87       43.12                 129.3600  51.7500
1      0.15  25.07       41.79                 106.5645  31.3545
2      0.10  25.07       41.79                 112.8330  37.6230
3      0.15   4.21        7.02                  17.9010   5.2710
4      0.15   1.55        2.59                   2.2015   0.6515
...    ...   ...         ...                     ...      ...
2011    0.15  26.00       43.34       73.6780  21.6780
2012    0.00  27.29       45.48       45.4800  18.1900
2013    0.20   6.79       11.32       27.1680   6.7980
2014    0.10  13.32       22.20       19.9800   6.6600
2015    0.00  10.75       17.91       35.8200  14.3200

   Quantity in Stock  Emp ID       Name Start Date
0                 44  EMP-003  Daniel Marquez 2023-02-08
1                 32  EMP-003  Daniel Marquez 2023-02-08
2                 32  EMP-006    Kristin Lee 2022-01-05
3                 14  EMP-002  Valerie Gibson 2022-04-09
4                 22  EMP-002  Valerie Gibson 2022-04-09
...              ...       ...          ...        ...
2011              45  EMP-008 Nathaniel Marquez 2022-09-07
2012              38  EMP-007    Carol Parker 2022-04-03
2013              39  EMP-007    Carol Parker 2022-04-03
2014              17  EMP-001 Bradley Marshall 2022-09-27
2015              16  EMP-001 Bradley Marshall 2022-09-27

   Weekly Payment Store ID Store Name
0            1139   ST-003      North
1            1139   ST-003      North
2            1013   ST-002       West
3            1115   ST-002       West
4            1115   ST-002       West
...           ...      ...        ...
2011         1072   ST-004      South
2012         1175   ST-003      North
2013         1175   ST-003      North
2014         1084   ST-001       East
2015         1084   ST-001       East

                                              Address
0              078 Cindy Shore, Los Angeles, CA 96017
1              078 Cindy Shore, Los Angeles, CA 96017
2    845 Lloyd Walk Apt. 693, Los Angeles, CA 91326
3    845 Lloyd Walk Apt. 693, Los Angeles, CA 91326
4    845 Lloyd Walk Apt. 693, Los Angeles, CA 91326
...                                                ...
2011  2320 Saunders Square Suite 940, Los Angeles, C...
2012              078 Cindy Shore, Los Angeles, CA 96017
2013              078 Cindy Shore, Los Angeles, CA 96017
2014    98982 Adam Ports Suite 231, Los Angeles, CA 91696
2015    98982 Adam Ports Suite 231, Los Angeles, CA 91696

[2016 rows x 18 columns]
```

现在，我们可以使用 `new_invoice` 数据框创建一个数据透视表：

```
In[2]:

pivot_new_invoice = pd.pivot_table(new_invoice, values=["Extension - Discounted", "Margin"],
                                   index="Store Name", aggfunc=["sum", "mean"])
pivot_new_invoice
```

| | 总和 | | 平均值 | |
|---|---|---|---|---|
| | Extension - Discounted | Margin | Extension - Discounted | Margin |
| 门店名称 | | | | |
| 东区 | 23126.8215 | 7599.3715 | 45.435799 | 14.930003 |
| 北区 | 21546.2335 | 6943.7035 | 44.152118 | 14.228901 |
| 南区 | 24775.2655 | 8043.5455 | 48.389190 | 15.710050 |
| 西区 | 22974.9715 | 7475.4115 | 45.315526 | 14.744401 |

## 9.4 讨论

Excel 的 Power Pivot 和 Pandas 的 `merge()` 与 `join()` 函数都为合并来自多个表的数据提供了强大的解决方案。然而，它们的设计、用例和工作流程存在显著差异，使得每个工具都适用于特定的任务，具体取决于用户的目标和技术背景。

1.  Excel 的 Power Pivot：面向业务的数据集成

Power Pivot 是一个基于图形用户界面的工具，专为业务分析师和非程序员设计。它通过允许用户使用拖放界面直观地创建表之间的关系，从而简化了数据集成。它还支持 DAX 公式，允许在 Excel 内直接进行高级计算，使其成为构建交互式报告、仪表板和摘要的理想选择。它与 Excel 的数据透视表和数据导入功能的无缝集成，使 Power Pivot 成为业务报告中高度易用的工具。然而，Power Pivot 受限于 Excel 的内存约束，并且不支持动态的、基于查询的连接。例如，它不像 SQL 或 Pandas 那样明确提供左连接、右连接或外连接。

2.  Pandas 的 Merge 和 Join：数据科学与自动化

Python 中的 Pandas 提供了 `merge()` 和 `join()`，提供了基于代码且高度灵活的表连接功能。使用 Pandas，用户可以执行各种类似 SQL 的连接，包括内连接、左连接、右连接、外连接和交叉连接。你还可以使用循环自动化连接过程，这在处理较大数据集时使过程非常高效。这些特性使得 Pandas 的 `merge()` 和 `join()` 方法适用于数据科学家、工程师以及任何处理大规模数据处理的人员。此外，Pandas 通过 `SQLAlchemy` 等库（参见下面的补充说明）的可扩展性，增强了其处理数据库操作（如执行 SQL）的能力。然而，Pandas 需要编码知识，并且缺乏 Excel `Power Pivot` 提供的直观、可视化的界面。

两种工具都擅长表连接，Pandas 通过编码提供了更大的灵活性，而 Power Pivot 则为业务用户提供了一个易于使用的、无需编码的解决方案。了解何时使用每种工具可以显著增强你的数据分析能力。作为业务用户，我们建议如果你偏好可视化界面、需要交互式报告，并且处理的是中等规模的数据集，则使用 Excel 的 Power Pivot。另一方面，如果你需要高级自动化、可扩展的数据处理以及处理大型数据集的能力，Pandas 绝对是一个更强大的解决方案。

### • 补充说明 – SQLAlchemy

Pandas 与 `SQLAlchemy` 的集成将其能力从数据框处理扩展到了企业级数据库。这使其成为从事需要复杂数据提取、转换和存储项目的宝贵工具。从技术上讲，`SQLAlchemy` 充当数据库抽象层，使 Pandas 能够连接到各种基于 SQL 的数据库，如 PostgreSQL、MySQL、SQLite 等。

要使用 `SQLAlchemy`，首先安装它并重启内核：

```
In[#]:

pip install sqlalchemy
Requirement already satisfied: sqlalchemy in /opt/anaconda3/lib/python3.12/site-packages (2.0.34)
Requirement already satisfied: typing-extensions>=4.6.0 in /opt/anaconda3/lib/python3.12/site-packages (from sqlalchemy) (4.11.0)
Requirement already satisfied: greenlet!=0.4.17 in /opt/anaconda3/lib/python3.12/site-packages (from sqlalchemy) (3.0.1)
Note: you may need to restart the kernel to use updated packages.
```

在下面的示例中，我们首先建立与 `SQLite` 数据库引擎的连接，并使用 Pandas 的 `to_sql()` 方法将两个数据框 `df_customers` 和 `df_orders` 写入数据库。接下来，我们定义一个 SQL 查询来动态连接这两个表，并应用一个简单的条件进行执行：

```
In[#]:

import pandas as pd
from sqlalchemy import create_engine

# Create SQLite In-Memory Database
engine = create_engine("sqlite://", echo=False)

# Sample DataFrames
df_customers = pd.DataFrame({
    "CustomerID": [1, 2, 3],
    "Name": ["Alice", "Bob", "Charlie"]
})

df_orders = pd.DataFrame({
    "OrderID": [101, 102, 103],
    "CustomerID": [1, 2, 2],
    "Product": ["Laptop", "Phone", "Tablet"]
})

# Write DataFrames to SQL Tables
df_customers.to_sql("customers", con=engine, index=False, if_exists="replace")
df_orders.to_sql("orders", con=engine, index=False, if_exists="replace")

# Execute SQL JOIN Query
query = """
SELECT customers.Name, orders.Product
FROM customers
JOIN orders ON customers.CustomerID = orders.CustomerID
WHERE customers.Name = "Bob"
"""
result = pd.read_sql_query(query, con=engine)

# Display the result
print(result)

Out[#]:

  Name Product
0  Bob   Phone
1  Bob  Tablet
```

如上例所示，Pandas 通过 SQLAlchemy 的可扩展性增强了其无缝执行各种数据库操作的能力。这种集成在处理大型数据集、复杂查询以及超出内存数据框处理范围的数据管道时特别有用。

## 9.5 练习

使用本章涵盖的概念，以“Exercise-Ch09.xlsx”作为数据集完成以下练习。

**E1：** 通过合并或连接表“**Purchase Order Head**”、“**Purchase Order Items**”、“**Item**”、“**Supplier**”和“**Store**”，创建一个与“**Purchase Order**”相同的统一表“**PO**”。

**E2：** 使用新连接的“**PO**”数据集，按门店计算 extension 的总和与平均值。

![](img/3b5ae3913594851f876e289e0b3b5e2a_354_0.png)

Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 索引

A

-   绝对引用
    -   Excel, 56–57
    -   变量, 64
-   数据聚合
    -   书店数据集, 80–101, 110–122
    -   分类分组, 102
    -   分类聚合, 87, 119
    -   Excel 与 Python 的比较, 122–124
    -   创建 DataFrame, 103–109
    -   Excel, 81–101
    -   使用 Pandas 的练习, 110–122
    -   Pandas DataFrames, 102
    -   透视分析, 101
    -   Python, 101–122
    -   非分类聚合, 87
    -   瀑布式方法, 100–101
-   聚合函数
    -   条件聚合，参见 Group-by aggregations
    -   Excel, 85–101
    -   数据透视表, 97
-   聚合方法
    -   groupby() 函数, 117
    -   Pandas, 102–103
-   Anaconda Navigator
    -   主页, 14
    -   安装, 11–15
    -   简介, 11
    -   Mac 用户, 15
-   算术运算符, 17
-   Astype() 函数, 248–249

B

-   条形图, 126
    -   Excel, 143–146
    -   方法, 143–144
    -   切片器, 144–146
    -   Python, 174–177
-   分箱
    -   cut() 函数, 244–246
    -   数据分段, 243–246
    -   边界, 232, 243, 247
-   布尔索引
    -   数据类型, 66, 211–212
    -   重复项, 45–47
    -   Python 的假设分析, 221–222
    -   记录查找, 243, 250–251
    -   零值测试, 44–45
    -   数据筛选, 165

C

-   校园书店案例研究, 6
-   类型转换函数, 67
-   Jupyter Notebook 中的单元格
    -   输入 In[#], 17–18
    -   Jupyter Notebook, 16–17
    -   输出 Out[#], 17–19
-   链式赋值, 65
-   编码约定, 63
-   列聚合
    -   Pandas, 73, 76–77
        -   轴设置, 109
    -   Python, 107–109
-   列顺序, 69–73
-   补充说明的使用, 4
-   复合赋值运算符, 67–68
-   计算
    -   基本概念, 49–50
    -   从基本到复杂, 50–51
    -   书店数据集, 51–75
    -   正确性, 49–50
    -   讨论, 76–77
    -   效率, 50
    -   Excel, 51–62
    -   练习, 69–75, 77
    -   可扩展性, 50
    -   Python, 62–75
-   Concat, 328, 333–334
-   条件流程
    -   书店数据集, 195–19, 226–227
    -   Excel 与 Python 的比较, 223
    -   条件语句, 209
    -   描述, 194–195
    -   缩进提示, 209
-   条件格式
    -   Excel, 130–132
    -   热力图, 151–152
-   控制流
    -   Excel, 196–198
    -   np.where() 函数, 216–221
    -   Python, 208–212
    -   结构, 194–195; *另见* 条件流程
-   COUNTA 函数, 26
-   Cut() 函数
    -   数据导入, 246–247
    -   数据分段, 250
    -   特性, 243–244
    -   参数, 244–246, 248

-   数据排名
    -   书店数据集, 128–129
    -   Excel 与 Python 的比较, 191–193
    -   条件格式, 130–132
    -   Excel, 129–137
    -   指南, 127–128
    -   数据透视表, 129, 132–137
    -   Python, 152–171
        -   删除冗余列, 169–170
        -   层次化索引, 167
        -   重命名列标签, 167–169
    -   作用, 125
    -   排序和筛选, 132–137
-   数据冗余, 314
-   数据科学, 5
-   数据分段
    -   高级筛选, 235–239, 242–243
    -   聚合函数, 252–253
    -   Excel 与 Python 的比较, 253–254
    -   复合条件, 251–252
    -   条件区域, 235–243
    -   数据库函数, 239–243
    -   描述, 225
    -   Excel, 227–232
    -   练习, 254–255
    -   筛选, 232–239
    -   Python, 243–253
-   数据可视化
    -   书店数据集, 128–129
    -   图表选择, 126–127
    -   Excel 与 Python 的比较, 191–193
    -   Excel, 137–152
    -   指南, 126–127
    -   Python, 171–187
    -   作用, 125
    -   数据叙事, 127
-   数据库函数, 239
    -   记录查找, 239–243
-   数据库理论, 314
-   DataFrame
    -   访问列/行, 157–161
    -   添加列/行, 164–165
    -   聚合, 107–109
        -   列, 107–108
        -   行, 108–109
        -   特定列, 108
        -   特定行, 109
    -   基本操作, 157–166

D

-   数据分析表达式 (DAX), 317
-   数据清洗, 48
    -   基本概念, 21–23
    -   书店数据集, 23–24
    -   练习, 25–35
    -   步骤, 22–23
    -   任务, 24–25
-   数据探索, 48
    -   基本概念, 21–23
    -   书店数据集, 23–24
    -   练习, 25–35
    -   步骤, 22
    -   任务, 24–25
-   数据导入
    -   一次性导入, 213–216
    -   Pandas, 37–41, 68
-   数据不一致性, 314–315
-   数据完整性, 315, 328
    -   清洗, 23

## 索引

- 创建，103–106
- `direct[]` 访问器，158
- 删除列/行，161–163
- 花式索引，159
- 数据筛选，165–166
- 分组聚合，116–119
- `iloc[]` 索引器，159–160
- `loc[]` 索引器，158–159
- 方法，104
- 重新索引，163
- 重命名列/行，161
- 使用 `loc[]` 和 `iloc[]` 进行切片，160–161
- 数据排序，165

- 筛选，232
- 基本操作，226
- 基于范围的工作表，81–82
- 引用系统，82

## 练习

- 数据聚合，110–122，124
- 计算，69–75，77
- 控制流，216–221，224
- 数据探索与清洗，25–35，48
- 日期处理，313
- Pandas 绘图函数，153–187，193
- 表连接与合并，335–344，346–347
- 文本处理，275–280，282

## 日期处理

- 书店数据集，284，304
- Excel 与 Python 的比较，312–313
- 日期，283，285–288
- Excel，284–297
- 练习，313
- 月度聚合，288–289，305–307
- 其他格式代码，299–301
- Pandas `.dt` 访问器，301–304
- 数据透视表字段，288–290
- Python，297–311
- 日代码，299
- 月代码，299
- 年代码，298

## F

- F4 键，57
- 文件夹，6
- 筛选，132–137，232–239
- 高级筛选，29–31，34，235–239，242–243
- Excel 功能，27
- `For band in bands` 方法，113
- 传统方法，114
- 缩进长度，114
- 缩进提示，114
- Python 的设计哲学，114–115
- `For` 循环
- 列表，113–114
- Python，112–113
- 表连接，337–338

### Datetime 模块，297–304

- `strftime` 格式代码，298–301

## 定义名称，59–61

## 字典

- 访问成员，105
- 创建，104
- `map()`，219–220
- 使用 `dict()`，104–105

## 下载

- Anaconda，11
- Python，10–11

## 重复记录

- Excel，31–35
- Python，45–47
- 移除，47

## G

### 分组聚合

- Excel，87–91
- `groupby()`，117–119
- 指导原则，79–80
- Python，102，111–112，116–119

### `groupby()` 函数，111–112

- 聚合方法，117

## E

## H

- 方程求解器，222–223

### Excel 表格

- 转换数据，82–101
- 功能，81

### 热力图，126

- Excel，151–152
- Python，181–187

### 直方图，126

## I

- `If` 语句
- Excel 中的 `IF()`，196–198
- 嵌套，200–202
- Python，209
- `If-elif-else` 块，209–210
- 逐元素条件计算，212
- `IFS()` 函数，204
- 范围测试，232
- 缩进提示
- 条件流，209
- `For band in bands` 方法，114
- 索引，158–159
- 移除 `MultiIndex`，167，306
- 重新索引，163
- 切片，161
- `inplace` 参数，170–171
- 输入，62
- 基于迭代的自动化，121–122

- 循环遍历，112–113
- 使用 `list()`，105–106
- 使用 `[]`，105
- 局部定义的函数，188–191
- 逻辑运算符
- 组合，210–211
- Excel，196
- Python，210，217–218
- 逻辑测试
- Excel，196–198
- Python，209–210
- 循环，194
- 字符串，遍历，115，270

## J

- 连接，328，331–332
- 使用，344–345
- Jupyter Notebook
- 优势，3–4
- 单元格，16–17
- 启动，15–16
- Markdown，19–20
- 准备工作，15–20

## M

- `map()`，180–181
- 字典，219–220
- `match-case` 语句，220–221
- 边际
- 数据聚合，84–101，110–119
- 数据排名与可视化，143–146
- Excel，55–62
- Python，73–75
- Markdown，16
- Jupyter Notebook，19–20
- `match-case` 语句
- `map()`，220–221
- Matplotlib
- 安装，182–183
- Pandas，153
- Seaborn，182–186
- 合并，328–329；另见表连接
- 练习，335–344，346–347
- 使用，344–345
- 方法链，119
- 缺失值
- Excel，27–31
- Pandas，42–44
- 混合引用，57
- 模块化编程，187–191
- 多条件
- Excel，198–200
- Python，219–221

## K

- 键
- `for` 循环，335–336
- 连接，328–329，330–333
- 配对，337
- 相关数据，315

## L

- 折线图，126
- Excel，147–151
- 数据处理，290–293
- 格式化，148–151
- 方法，147–151
- Python，177–181
- 日期处理，307–310
- 列表
- 访问成员，106

## N

- 名称管理器，61–62
- 命名约定，66
- 非索引循环，115
- 归一化，314–115

- 非数字（NaN），331

- `np.where()` 函数，212

- 控制流练习，216–221，224

- 嵌套，218

- 数值类型，66

## O

- 输出，62

## P

- Pandas

- 优势，36

- 轴设置，109

- 数据探索与清洗，41–47

- 数据导入，37

- DataFrame，37

- 效率，47

- 导入，36–37

- 安装，36–37

- 简介，35–36

- 从 Excel 过渡到 Python，4–5

- 并行练习方法，3

- 百分比（%）格式化，173–4

- 饼图，126

- Excel，137–142

- 格式化，138–142

- 方法，137–138

- 切片扩展，142

- Python，171–174

- 参数，172–173

- 数据透视表

- 条形图，143

- 日期处理，288–290

- Excel，91–102

- 边际聚合，97

- 方法，91–98

- 更新，98–99

- 使用，91

- 折线图，147–148

- Pandas，119–120

- 绘图，154–187

- 饼图，137–142

- 绘图函数

- 练习，153–187，193

- Pandas，152–153

- `plt.show()`，185–186

- Powerpivot 工具，317–323

- 计算字段，323–328

- 创建统一表，319–323

- 安装，317–319

- 使用，344

- 添加文件路径前缀，38–39

- `print()` 函数，64

- 过程，62

- 编程

- 基本概念，62–63

- 变量声明的优势，76

- Python

- 优势，2–3，9

- 相对于 Excel 的好处，63–64

- 注释，64

- 数据探索与清洗任务，25–35

- 演示，7–8

- 描述，8

- 安装，9–10

- Jupyter Notebook，15

- 流行度，8–9

- 准备工作，8–20

- 使用，1–2，5，8

## Q

- 按示例查询（QBE），239

- 问答方法，24

## R

- `read_excel()` 函数，39–40

- 数据导入，213

- 数据分段，246

- `usecols` 参数，40

- 记录查找

- Excel 与 Python 的比较，254

- 描述，225

- Excel，227–243

- Python，243

- `VLOOKUP()`，227–232

- 引用方法，56–62

- 关系数据库设计，314–315

- 相对引用，56

## S

- 销售趋势，290–293，307–310

- 散点图，126

- Seaborn，182–186

- 注释，183–185

- 安装，182–183

- 顺序流，194

- Excel，198–208

- Python，208–209

- 旁注使用，4

- 切片，160–161

- Excel，144–146

- 索引，161

- 较大数据集，276–278

- 字符串，271

- SQL（结构化查询语言），315

- SQLAlchemy，345–346

- 方括号

- Excel 中的列，82

- Pandas 中的列，69

- 字典，105

- 列表，105

- Python，252

- 存储管理，314

- 字符串

- 连接，272

- 索引，268–269

- 列表，作为，268

- 遍历，270

- 修改，271–272

- 其他方法，273

- Pandas，275

- 切片，271

- 分割，278–279

- 子字符串，269–270，279–280

- 类型，66，268–275

- `SWITCH()` 函数，202–203

## T

- 表连接

- 书店数据集，316

- 常见类型

- Excel，315–316

- Python，329–331

- Excel，317–328

- 练习，335–344，346–347

- 内连接，315–316，329–330

- 左连接，315–316，329

- 方法链，331

- 新数据集，323–328，340–344

- 外连接，315–316，329，331

- Python，328–334

- 右连接，315–316，329

- 可教时刻方法，4

- 零值测试

- Excel，27，29

- Pandas，43–44

- 文本处理，256

- 书店数据集，257–258

- 基于字符的方法，256–257

- Excel 与 Python 的比较，281–282

- Excel，258–268

- 函数，258–259

- 练习，275–280，282

- Pandas，275–280

- Python，268–280

- 字符串类型，268–275

- 文本搜索，266–268

- 总计行，84–85

- `transpose()` 方法，186

## U

- 唯一函数

- Excel，25–27

- Python，41–42

## V

- 变量

- 创建，18

- 数据类型，66–67

- 声明，76

- 编程，76

- Python，64–66

- `VLOOKUP()` 函数

- 日期处理，294

- 精确匹配测试，205

- 范围测试，227–232

- 规则，231–232

- 语法，227

## W

- 工作日报告，291–297，310–311

- `WEEKDAY()` 函数，293–297

- `WEEKNUM()` 函数，291–293

- 假设分析，206–208

- “所见即所得”（WYSIWYG）界面，232

## Z

- `zip()` 函数，338–339

- 最短长度规则，340