

Matthias Hofmann

## 科学数据：使用Python的50步指南

## 相关推荐

![](img/7b97f048c0dcbcd71de44d33ce7170a6_1_0.png)

*有机化学：100个必知反应机理*
Roman Valiulin，2023
ISBN 978-3-11-078682-8，电子书 ISBN 978-3-11-078683-5

![](img/7b97f048c0dcbcd71de44d33ce7170a6_1_1.png)

*毒性：77个必知的有机化合物（包括离子液体）毒性预测*
Mohammad Hossein Keshavarz，2023
ISBN 978-3-11-118912-3，电子书 ISBN 978-3-11-119092-1

![](img/7b97f048c0dcbcd71de44d33ce7170a6_1_2.png)

*自然科学家的数据管理*
*使用Python进行数据提取与存储的实用指南*
Matthias Hofmann，2023
ISBN 978-3-11-078840-2，电子书 ISBN 978-3-11-078843-3

![](img/7b97f048c0dcbcd71de44d33ce7170a6_1_3.png)

*高能材料化学*
Thomas M. Klapötke，2022
ISBN 978-3-11-073949-7，电子书 ISBN 978-3-11-073950-3

Matthias Hofmann

## 科学数据：使用Python的50步指南

DE GRUYTER

**作者**
Dr. Matthias Hofmann
Peter-und-Paul-Weg 1
84558 Tyrlaching
Germany
matthias.j.hofmann@gmx.de

ISBN 978-3-11-133457-8
电子书 (PDF) ISBN 978-3-11-133460-8
电子书 (EPUB) ISBN 978-3-11-133470-7

**美国国会图书馆控制号：2024938451**

**德国国家图书馆出版的书目信息**
德国国家图书馆将此出版物收录于《德国国家书目》；详细的书目数据可在互联网上查阅：http://dnb.dnb.de。

© 2024 Walter de Gruyter GmbH, Berlin/Boston
封面图片：背景：arunromkaew / iStock / Getty Images Plus，前景：solidcolours / iStock / Getty Images Plus
排版：VTeX UAB, Lithuania
印刷与装订：CPI books GmbH, Leck

www.degruyter.com

谨以此书永远纪念我的母亲，**Anita** Hofmann，

她以身作则，教会了我善良之美。本书是对您慷慨精神以及您对我们所有人深远影响的致敬。愿您爱与慈悲的遗产能激励更多人。

## 致谢

如果没有我在学术界和化学工业界有幸共事的人们的帮助和支持，撰写本书是不可能的。

我还要感谢De Gruyter团队，允许我将本书作为《自然科学家的数据管理——使用Python进行数据提取与存储的实用指南》的延伸来撰写，旨在帮助研发科学家提升其数据处理、分析和可视化能力。我比以往任何时候都更加确信，这些能力需要被整体看待，并且对于任何现代科学领域的从业者来说都是其技能组合中不可或缺的一部分。

最后，也是永恒地，我的感激之情献给Katharina。

## 使命

本书旨在作为一本“实践指南”，指导如何处理在自然科学（如化学或材料科学）背景下生成的数据的底层处理流程。

参考数据-信息-知识-智慧（DIKW）金字塔，本书的目标是提供系统性地攀登该模型各层级的方案，以加速并提升您的研究质量。此处展示的一切仅作为支持科学工作流中常见挑战的工具。因此，重点在于使用高级编程语言Python来实现此处描述的所有概念。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_6_0.png)

本书的假设场景是从零开始建立一个研究项目。除了所需的物理准备工作外，以下概念建议从数据管理、分析和可视化的角度，为项目的成功额外设置步骤。该过程通过一个简化的现实世界示例加以说明。

https://doi.org/10.1515/9783111334608-201

*科学数据：使用Python的50步指南*汇编了自然科学家所必需的数据处理步骤。它旨在指出大学所教授的经典自然科学与日益增长的技术/数字能力需求之间的二元性。本书涵盖了一个具有代表性的用例，其中技术问题和科学方面得到了同等考虑。在初始化可持续的Python环境后，讨论从这些技术方面转向更科学的问题，例如提取有意义的特征和多目标优化。贯穿各章节的简洁的“问题-解决方案-讨论”结构，辅以Python代码片段，强调了本书作为实践者指南的抱负。它将让您深入理解如何在常见的自然科学背景下分析实验数据，以及如何确保您的发现得到可持续利用。

## 目标读者

本书面向愿意提升数据处理技能和能力、以确保其实验结果长期可访问性的自然科学研究生。本书的另一个潜在读者是希望确保实验收集的数据在多届学生中得到可持续长期使用的大学教授。另一个可能的目标读者群体可能是所述领域中无法或不愿意雇佣全职开发人员来处理高级数据库环境、且科学人员缺乏强大数据管理背景的中小型企业。从这个意义上说，本书的目标是促进科学家和数据工程师之间对彼此需求的相互理解。

本书最大的价值可能内在地属于（自认为的）*科学数据主义者*。尽管我未能找到该术语的严格定义，¹ 但据我理解，它指的是（受过训练的）研发科学家将*数据科学*工具作为“附加组件”来提升其自然科学工作的速度和质量。

## 前提假设

本书不要求对Python或数据管理有深入的先验知识。一些脚本语言的经验无疑是有帮助的，但对于理解本书的关键思想以及所提供的代码片段并非必需。

此处展示的示例是在Windows机器上使用Python 3创建的。

1 ... 据我所知。

## 本书不涵盖...

本书并非旨在成为用于组织与示例科学问题相关数据的所有*包*和函数的全栈参考。因此，不会详细解释*参数*和*关键字参数*，即传递给Python函数的参数。特别是对于那些在示例中未使用的参数。在此，建议参考相关包的详尽且最新的在线文档。对于这些网站，适合您安装版本的文档可随时获取。²,³,⁴ 此外，本书并不声称在每一行代码或语法上都展现编程卓越。相反，它浓缩了我过去几年在自然科学背景下日常使用Python所积累的经验。简而言之：这是一本由所谓的*实践者*为有志于成为实践者的人所写的书。

## 本书内容

### 基础

总结了为成功启动研发项目的第一步。特别是，涵盖了让Python运行起来、通过虚拟环境管理Python包、配置spyder集成开发环境（IDE）以及创建GitHub账户和仓库的好处。还包括通过*Github Desktop*进行同步以及*Markdown*的基础知识。

### 组织

在深入探讨之前，我们将首先回顾需要在整个过程中牢记的总体概念草图，以免偏离目标。接下来，我们将演示如何通过*poetry*包初始化项目并跟踪所创建的环境。此外，*poetry*也有助于在项目完成（或处于中间状态）后共享项目。本节中的其余概念涵盖了本地驱动器上的路径处理、编写便捷函数的好处、*toml*文件的使用，并引入了*测试*的概念。

2 https://pandas.pydata.org/docs/
3 https://seaborn.pydata.org/api.html
4 https://matplotlib.org/stable/api/index

## 与常见数据格式的接口

处理实验结果或其他源文件是动手进行科学研发工作不可或缺的一部分。相应地，本节将介绍如何读取Microsoft® Excel®、txt、Microsoft® Word®和pdf文件的内容。此外，还简要介绍了从网站检索信息的方法。本节最后简要介绍了*正则表达式*以及读写SQLite数据库。

## 规划实验和/或基于历史数据/信息

这是白纸方法与历史数据现实相遇的地方。本节介绍了从零开始提出有意义实验的概念，以及利用现有实验结果和条件的概念。

## 收集实验数据 / 实验室工作阶段

这里我们描述了在实验室工作阶段高效收集实验数据的方法。对于第一种方法，即使用已有的专用Python包，我们进而转向构建缺失的部分⁵（在我们看来）。

## 实验结果的可视化

对于实验结果的可视化，本节演示了使用matplotlib、seaborn和plotly包进行绘图。此外，还介绍了一些可视化多维数据集的概念。

## 探索科学问题（建模与建议）

本节涵盖了研发过程的核心，该过程最受益于深厚的科学知识与先进的数据处理和分析技能的结合。这正是前面提到的*科学数据学家*往往大放异彩的地方。

科学背景无疑有助于选择*相关*的数据和信息。然而，对定义的输入和获得的输出之间的关系进行建模，则更多地属于数据科学的范畴。通过不同工具获得的模型——理想情况下是*数字孪生*——研发科学家可以模拟并从而验证系统行为。这清楚地表明了*自然科学*与*数据科学*在*数据科学*过程核心的紧密联系。

此外，本节提出了一种处理实验次数过少的方法⁶。本节最后介绍了应用多目标优化数值求解“逆向设计问题”的想法，以及形式化因果推断的入门知识。

⁵ 理想情况下，这些开发成果应尽可能提供给更广泛的受众。

⁶ 由于许多实验成本高昂和/或耗时，处理相对较小的数据集相当常见。

## 分享项目

理想情况下，分享你的工作成果标志着一个希望成功的项目圆满结束。本节再次展示了`poetry`包是构建分发文件和将包发布到包索引（如Python Package Index (PyPI)）的有效工具。此外，还演示了通过`streamlit`应用程序分享内容的选项。

### 延伸阅读

这个总结性章节涉及额外的主题，例如使用`black`包确保*代码风格*、配置`pre-commit`，以及使用`PyQt`包构建独立解决方案的入门指南。

## 本书使用的约定

本书使用以下排版约定：

*斜体*
用于新术语、URL、文件名、文件扩展名、路径名和目录。

`等宽字体`
用于命令、选项、变量、属性、键、函数、类型、类、方法和模块。

**小型大写字母**
用于结构化查询语言（SQL）关键字和查询。

> 此环境表示附加信息。

> 此环境表示应注意所描述的问题。

> 此环境表示基于提及的代码片段进行一些练习的选项。

## 关于代码片段

对于你认为对项目有用的代码片段，我们感谢但不一定要求注明出处。注明出处通常包括标题、作者、出版商和ISBN。对于当前情况，可以是“*Scientific Data: A 50 Steps Guide using Python* by Matthias Hofmann, 2024, De Gruyter, ISBN-978-3-11-133457-8”。
以下展示的示例实验结果文件和Python脚本可免费获取，地址为：

- https://www.degruyter.com/document/isbn/9783111334608/html，以及
- https://github.com/mj-hofmann/Concepts-Use-Case。

## Microsoft® 版权内容

本书中对Microsoft产品的引用和截图符合Microsoft版权内容使用条件（https://www.microsoft.com/en-us/legal/intellectualproperty/copyright/permissions）。因此，它们的使用已获得Microsoft的许可。

## 目录

致谢 — VII

引言与挑战 — 1

基础 — 3

- 1. 动手实践Python — 4
- 2. 使用虚拟环境 — 6
- 3. 配置你的集成开发环境 — 9
- 4. 拥有GitHub账户 — 12
- 5. 为专用项目创建仓库 — 14
- 6. 同步GitHub桌面版 — 16
- 7. 了解基本Markdown — 19

组织 — 21

- 8. 心中要有整体概念草图 — 25
- 9. 使用poetry初始化项目 — 27
- 10. 跟踪环境 — 30
- 11. 正确设置路径 — 32
- 12. 准备分享 — 35
- 13. 编写便捷函数 — 38
- 14. 使用TOML文件进行配置 — 41
- 15. 习惯测试 — 43

与常见数据格式的接口 — 47

- 16 读取Excel文件 — 48
- 17 读取文本文件 — 51
- 18 从Word文件中读取文本 — 54
- 19 从Word文件中读取表格 — 57
- 20 读取PDF文件 — 59
- 21 解析网站内容 — 61
- 22 利用正则表达式 — 64
- 23 写入数据库 — 67
- 24 从数据库读取 — 71

规划实验和/或基于历史数据/信息 — 77

- 25 利用现有实验 — 78
- 26 规划实验 — 81
- 27 结合使用历史实验和计划实验 — 87

收集实验数据 / 实验室工作阶段 — 93

- 28 使用专用模块 – 利用现有资源 — 94
- 29 使用专用模块 – 构建缺失部分 — 99

实验结果的可视化 — 103

- 30 matplotlib的简洁性 — 105
- 31 创建自定义matplotlib样式 — 109
- 32 seaborn的便利性 — 112
- 33 plotly的交互性 — 115
- 34 表示多维数据 — 118
- 35 以有趣的方式表示多维数据 — 124

探索科学问题（建模与建议） — 131

- 36 选择相关数据和信息 — 132
- 37 使用gplearn构建模型 — 138
- 38 玩转模型或“假设分析” — 145
- 39 玩转模型或 – jupyter notebook — 153
- 40 玩转模型或 – voila — 157
- 41 玩转模型或 – streamlit — 160
- 42 处理实验次数过少的情况 — 166
- 43 应用多目标优化求解逆向问题 — 173
- 44 确保预期的因果关系 — 180

分享项目 — 187

- 45 构建分发文件 — 188
- 46 推送到包索引 — 190
- 47 分享streamlit应用程序 — 193

延伸阅读 — 197

- 48 通过black确保代码风格 — 198
- 49 配置pre-commit — 201
- 50 通过PyQt构建独立解决方案 — 204

结语 — 207

图表列表 — 211

索引 — 215

## 引言与挑战

在当代科学领域，数据科学在各学科中的重要性和影响力怎么强调都不为过。这一趋势在化学和材料科学等领域尤为重要，因为实验数据的生成和分析是研究工作的基础。然而，尽管数据的可用性及其潜在洞察力不断增加，这些领域的自然科学家教育往往未能使他们掌握必要的数据（科学）技能。

传统上，化学家和材料科学家的教育重点在于理论知识和实验技术。虽然精通实验操作无疑是必要的，但有效分析结果数据并从中得出有意义见解的能力同样至关重要。不幸的是，这些领域的许多科学家缺乏充分利用现代数据分析技术潜力所需的培训和专业知识。

通过将数据技能融入自然科学家的培训中，我们可以为研究质量和创新带来诸多益处。例如，机器学习算法等数据科学技术在创造具有所需性能的新材料或优化化学过程方面展现了巨大潜力。这些进步不仅加快了发现的步伐，还使研究人员能够应对其各自领域中日益复杂的挑战。

此外，精通数据分析使科学家能够从大型数据集中提取有价值的见解，识别出使用传统方法可能不明显的模式、趋势和相关性。这种增强的分析能力不仅加强了科学发现的严谨性和有效性，还促进了学术和工业研究环境中研究实践的可重复性和透明度。

弥合传统科学训练与现代数据驱动研究需求之间的差距，需要在教育和专业发展方面付出共同努力。将专注于数据分析技术以及管理和分析科学数据最佳实践的常规内容纳入现有的化学和材料科学课程至关重要。

最终，为自然科学家配备强大的数据科学技能可以极大地提升其研究工作的质量、影响力和相关性。此外，促进化学家/材料科学家与数据科学家之间的跨学科合作将进一步催化创新，并推动解决紧迫科学挑战的进展。将数据科学作为科学训练不可或缺的一部分，不仅有益，而且对于驾驭现代科学领域的复杂性是必要的。

## 基础知识

接下来的页面中介绍的概念将作为后续讨论的基础。请记住，这里采用了一种高度*个人化*的方法。

其目的是涵盖那些有助于从长远来看使你的代码库更易于维护和共享的主题。图1展示了*为什么*你应该选择此处介绍的方法（包括使用专用版本控制系统）的示意图。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_18_0.png)

通过跳过设置版本控制系统和专用环境的初始工作，你可以更快地开始，但你也会在复杂性达到相当低的水平时就达到（时间需求方面的）极限。

## 1 动手实践 Python

### 问题

你想在你的机器上安装 Python 并定期使用软件包。

### 背景

如果你是从零开始在你的机器上操作，你需要安装 Python 以及一些额外的软件包，例如用于可视化和分析的包，这些包并非 Python 自带。*Anaconda* 已被证明是一个可靠的所谓*发行版*，用于简化软件包管理和部署。

### 解决方案

从 https://www.anaconda.com/ 下载安装程序（适用于 Windows 或 Mac），并按照安装向导的说明操作。
要验证安装状态，请打开 *Anaconda Prompt* 并输入命令 `conda --version` 和 `python --version`，以获取如图1.1所示的已安装版本。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_19_0.png)

**图 1.1：** 通过 Anaconda Prompt 验证 Anaconda 和 Python 的安装。

### 讨论

除了提供发行版外，Anaconda 还通过其通讯和定期的*数据科学现状报告*^1 成为获取更多信息的宝贵资源，该报告突出了行业趋势。

### 延伸阅读

如果你在验证安装时遇到问题，请查阅 Anaconda 故障排除指南 (https://docs.anaconda.com/reference/troubleshooting/) 以查找可能的错误来源。此外，在某些情况下，以管理员身份运行 Anaconda Prompt（如果你有此类权限）可能会有所帮助。

^1 https://www.anaconda.com/state-of-data-science-report-2023

## 2 使用虚拟环境

### 问题

你想确保特定版本的软件包的特定组合/选择能够与特定版本的 Python 安装一起运行。

### 背景

通常，没有必要从头开始构建例如数据处理管道的每一个部分。事实上，正如后面的概念将展示的，我们明确希望尽可能多地（以及尽可能多地被认为有用的）使用已有的东西，并将其调整以适应我们的需求。

然而，这带来的一个缺点是，我们依赖于代码中使用的软件包的定义版本。这就是*虚拟环境*的用武之地。通过依赖这些环境，可以将定义好的 Python 和软件包版本组合绑定在一起，并编译用于分发。

### 解决方案

打开随 Anaconda 安装附带的 *Anaconda Navigator*，导航到左侧菜单中的 *Environments*，然后如图2.1所示点击 *Create* 按钮。

在此示例中，我们使用 Python 版本 3.9.16 创建一个名为 py39 的虚拟环境。

### 讨论

为了验证 py39 环境是否成功创建，我们再次依赖 Anaconda Prompt。启动此控制台后，主路径左侧将出现一个 (*base*) 字符串，表明我们当前使用的是随 Anaconda 安装的基础环境（参见概念1）。使用表2.1中总结的 conda 命令，我们可以在不同的环境之间切换，检查相应的 Python 版本，并使用以下命令列出已安装的软件包（包括版本信息）

```
pip list
```

包含输出的命令截图如图2.2所示。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_22_0.png)

**图 2.1：** 通过 Anaconda Navigator 创建虚拟环境 py39。

**表 2.1：** 使用 conda 管理虚拟环境的常用命令概览。

| 任务 | 命令 |
| --- | --- |
| 验证 conda 安装并检查版本 | conda info |
| 激活环境 ENVNAME（在尝试在此环境中安装软件包之前） | conda activate ENVNAME |
| 返回基础环境 | conda deactivate |
| 列出已安装的软件包 | conda list |
| 列出所有环境及其位置 | conda env list |
| 导出环境信息（平台 + 软件包特定） | conda env export ENVNAME>ENV.yml |
| 从 .yml 文件导入环境 ENVNAME | conda env create -n ENVNAME --file ENV.yml |

### 延伸阅读

一份列出 conda 命令摘要的备忘单可在线获取 (https://docs.conda.io/projects/conda/en/latest/_downloads/843d9e0198f2a193a3484886fa28163c/conda-cheatsheet.pdf)。

此外，恢复你刚刚创建的环境的信息可以保存到一个 yml 文件中，以便在其他场合重新创建它，或者使用以下命令与同事和/或其他贡献者共享

![](img/7b97f048c0dcbcd71de44d33ce7170a6_23_0.png)

**图 2.2：** 从 Python 版本为 3.9.13 的 Anaconda 基础环境切换到之前创建的 Python 版本为 3.9.16 的虚拟环境 py39。已安装软件包的概览可通过 `pip list` 命令访问。

```bash
conda env export >py39.yml
```

请注意，使用 *Anaconda Navigator* 的 *Environments* 部分中的 *Backup* 按钮也可以将环境导出为 yml 文件。按照上述备忘单中的命令，可以从 yml 文件重新创建相应的环境。

## 3 配置你的集成开发环境

### 问题

你想在你选择的 IDE¹ 中使用之前（参见概念2）创建的虚拟环境进行脚本编写和编码。

### 背景

到目前为止创建的虚拟环境仅定义了一组可用于特定脚本任务的工具。将其“打包”到环境中，允许代码在稍后时间运行，因为 Python（尤其是第三方软件包）的新版本会发布。使用虚拟环境还可以确保你和在不同物理机器上工作的同事之间顺利协作。本节展示了如何在 IDE（即进行编码的程序）中使用虚拟环境概念。

### 解决方案

打开 *Anaconda Prompt*，激活我们希望 IDE 了解的环境，并显示其信息摘要。命令和控制台输出如图3.1所示。

我们特别关注 *active env location* 行中提供的信息。这是环境安装的 Python 及其已安装软件包“所在”的路径。接下来，我们希望将此信息与我们选择的 IDE *spyder* 共享。因此，我们打开此应用程序，导航到 *Tools ⇒ Preferences ⇒ Python interpreter*。在标有“Use the following Python interpreter”的文本输入框中，我们粘贴刚刚获得的 *active env location*，后跟 *python.exe*，如图3.2所示。

成功指定环境后，其名称和 Python 版本将打印在 IDE 的底行。重启后，控制台窗口中可能会显示类似图3.3所示的错误消息。要解决此问题，请在 *Anaconda Prompt* 中运行建议的命令，等待安装完成，然后重启 spyder。

¹ 这里我们将使用 *spyder*，它随 *Anaconda* 的安装一起提供。

https://doi.org/10.1515/9783111334608-005

![](img/7b97f048c0dcbcd71de44d33ce7170a6_25_0.png)

**图 3.1：** 通过命令 conda activate concepts 和 conda info 定位活动虚拟环境以供 IDE 进一步使用。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_25_1.png)

**图 3.2：** 在 spyder IDE 中指定虚拟环境 concepts 的 Python 可执行文件。

### 讨论

在其他流行的集成开发环境（IDE）中，例如 Visual Studio Code (VS Code)² 或 PyCharm³，也可以在多个虚拟环境之间进行切换。

### 延伸阅读

有关在 VSCode 和 PyCharm 中处理多个虚拟环境的更多信息，请参阅以下链接。

- VS Code: https://code.visualstudio.com/docs/python/environments
- PyCharm: https://www.jetbrains.com/help/pycharm/creating-virtual-environment.html#python_create_virtual_env

## 4 拥有一个 GitHub 账户

### 问题

你希望既能高效、安全地独立工作，也能与协作者在共享代码库上进行团队协作。此外，你希望能够跟踪代码随时间的变化、追踪错误，并能恢复到特定的历史状态。

### 背景

在编写新代码时，你通常会“搞出些问题”。这在你独立编写代码时是如此，在团队协作时更是如此。在这种情况下，额外的挑战在于，一个贡献者引入的更改可能会如何影响你原本的更改计划。为了跟踪所有这些修改并将它们整合成一个统一的、可工作的代码库，*GitHub* 能够满足你的需求。相应地，Git 是当今使用最广泛的版本控制系统。¹

### 解决方案

访问 https://github.com/，点击 *Sign Up* 按钮并按照引导流程操作。完成后，你将能够登录到你的主页，查看如图 4.1 所示的近期活动概览。

### 讨论

请注意，在软件开发/编程领域，拥有和使用 GitHub 账户就像使用 Twitter、LinkedIn、Facebook 等其他类型的社交媒体一样普遍。

它既是一种向世界分享你工作成果的方式，也是一个从成功项目中学习的绝佳场所。只需浏览代码片段，就能了解你正在参与的某个项目中某些方面是如何实现的。

除了 GitHub，还有 GitLab，它可以被视为 GitHub 的“私有”版本，只有特定人员才能访问源代码。因此，GitLab 通常用于企业环境。与 GitHub 相比，GitLab 有一些显著的优势，例如它为开发者提供了无限数量的私有仓库，并且可以与内置的持续集成系统配合使用。²

¹ https://www.bairesdev.com/blog/which-version-control-system-developers-use/
² https://www.upgrad.com/blog/github-vs-gitlab-difference-between-github-and-gitlab/

https://doi.org/10.1515/9783111334608-006

### 延伸阅读

使用 Git 本身可能就是一个挑战，许多书籍对此都有非常详细的介绍。要获得对 Git 的初步印象和/或复习，请查看以下链接。

- GitHub 快速入门：https://docs.github.com/en/get-started/quickstart/hello-world
- Git 速查表：https://education.github.com/git-cheat-sheet-education.pdf

## 5 为专用项目创建仓库

### 问题

你需要一些“空间”来存储你的代码、支持信息、上下文以及少量数据。¹

### 背景

假设你想以可追溯的方式，将一组 Python 脚本、所使用的包、实验数据、见解和得出的结论汇编在一起，那么使用 GitHub 上的仓库（参见概念 4）就是可行的方法。此外，仓库可以指定为 *private*（私有）或 *public*（公开）。这定义了谁可以看到你的仓库。你还应该创建一个包含 README 文件的仓库，以便提供更详细描述的空间，添加一个基于 Python 模板的 *.gitignore* 文件，并根据你的需要选择一个许可证。²

确认创建仓库后，我们将被重定向到仓库的主页，如图 5.1 所示。

### 解决方案

导航到你的 GitHub 个人资料中的 *Repositories* 部分，然后点击 *New* 按钮。出现的页面允许你定义一个仓库³名称并设置简短描述。

### 讨论

请注意，你刚刚创建的仓库已经包含三个文件：

- *.gitignore*：此文本告诉版本控制系统在项目中应忽略哪些文件或文件夹。通常，临时的“辅助”文件会被排除在外。一些开发者也想排除生成的图像或 pdf 文件。由于这在很大程度上取决于预期用途，只需知道，这个文件是控制文件是否被跟踪的地方。
- *LICENCE*：包含有关为项目*选择*的许可证的信息。
- *README*：应包含仓库涵盖内容的描述、如何运行它、可能的问题、大纲，以及任何你认为对其他尝试使用它的人可能相关的其他内容。

¹ GitHub 会阻止大于 100 MB 的文件。
² https://choosealicense.com/
³ 通常，“repository”一词缩写为“repo”。

https://doi.org/10.1515/9783111334608-007

有趣的是，之前定义的简短描述已经出现在下面文件列表下方的 README⁴ 渲染版本中，如图 5.1 所示。

### 延伸阅读

- 关于 GitHub 上的大文件：https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github。
- GitHub.com 的仓库大小限制：https://stackoverflow.com/questions/38768454/repository-size-limits-for-github-com。
- 设置仓库可见性：https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/setting-repository-visibility。
- 选择许可证：https://choosealicense.com/。
- .gitignore 使用指南：https://github.com/kenmueller/gitignore。

⁴ README 使用 Markdown 格式（参见概念 7）。

## 6 同步 GitHub Desktop

### 问题

你希望在本地计算机上处理代码库和存储在仓库（参见概念 5）中的文件，并使用 GitHub 的版本控制功能。

### 背景

按照前面的步骤，我们有了一个专用的“空间”或仓库，可以*在线*存储代码和文件。为了将此仓库镜像到我们的机器上（同时也为了允许与他人协作），我们希望对其进行同步。强烈推荐使用 *GitHub Desktop* 应用程序来完成此目的。

### 解决方案

首先，访问 https://desktop.github.com/ 下载 *GitHub Desktop*，并按照安装向导提供的步骤安装应用程序。

导航到你要处理的仓库的主页，例如 https://github.com/mj-hofmann/Concepts-Use-Case，点击绿色的 *Code* 按钮，然后点击文本 *Open with GitHub Desktop*。

要完成同步，请确认你希望将文件*本地*存储的位置，然后点击 *Clone* 按钮，如图 6.1 所示。

**图 6.1：** 使用“Open with GitHub Desktop”功能将仓库克隆到指定的本地路径。必须通过点击 *Clone* 按钮来确认操作。

成功完成后，前面概念（参见概念 5）中提到的三个文件现在可以在你的机器上进行进一步修改、跟踪更改，并镜像回在线仓库（参见图 6.2）。

https://doi.org/10.1515/9783111334608-008

### 讨论

你可能想知道为什么让相同的文件同时存在于在线和本地机器上很重要。这里描述场景的关键思想是使用 *GitHub* 上的在线版本，即所谓的 *remote*（远程）或 *origin*（源），作为你的代码和/或项目状态的最新“已批准”版本。

对本地代码库的更改在你保存文件后就会被跟踪，但只有在你执行提交和推送操作后才会在线可用。*GitHub Desktop* 会为你处理这些，但当然你也可以使用命令行来执行这些步骤。¹

团队合作使这种方法更加有趣。通常，开发新功能、分析数据集的某些方面以及汇编摘要都是在本地完成的。一旦你对结果满意，就将其镜像到在线版本。你的本地副本和远程副本之间的这种“来回”是版本控制系统的*决定性*模式。

相应地，README 文件已被更改，以说明使本地更改在*远程*上可用的过程。

¹ 有关命令的概述，请参阅下面提到的一些速查表。

### 延伸阅读

- git – 简明指南：https://rogerdudler.github.io/git-guide/.
- git：https://git-scm.com/.
- git 工作流：https://www.atlassian.com/git/tutorials/comparing-workflows.
- git 速查表：https://education.github.com/git-cheat-sheet-education.pdf.
- git 速查表（GitLab）：https://about.gitlab.com/images/press/git-cheat-sheet.pdf.

## 7 了解基础 Markdown

### 问题

你希望在代码仓库的首页上有一个格式正确的 *README* 文件（参见概念 5），其中包含章节、列表、格式化的代码片段和图片。

### 背景

*Markdown* 是一种轻量级标记语言，用于通过文本编辑器创建格式化文本。它广泛应用于博客、即时通讯、在线论坛、协作软件、文档页面和自述文件中。¹

### 解决方案

在你的 *README* 文件中使用 Markdown，根据表 7.1 介绍格式。

**表 7.1：** 最常用 Markdown 命令概览。

| 任务 | 命令 |
|---|---|
| 创建标题 | # 标题 |
| 创建子标题 | ## 子标题 |
| 新段落 | 添加一个空行 |
| 换行 | 在行末添加两个空格 |
| 添加水平线 | --- |
| 粗体文本 | *文本* |
| 斜体文本 | _文本_ |
| 等宽文本 | `文本` |
| 项目符号 | - 项目 1 |
| 添加链接 | [链接](http://example.com) |
| 添加图片 | ![图片](http://link-to-image.png) |

### 讨论

如果编写 Markdown 不是你的日常工作，使用交互式编辑器（参见下方列表）在速度和实现预期输出方面都会有所帮助。

关于在代码仓库中使用 *README* 文件，请注意它们也可以在线编辑，并带有预览标签页，如图 7.1 所示。为了将这些更改同步到你本地的代码仓库副本，请在 *GitHub Desktop* 中点击“Pull origin”按钮。GitHub Desktop 启动时会自动检查你的机器状态与 *origin* 之间的差异。

¹ https://en.wikipedia.org/wiki/Markdown

https://doi.org/10.1515/9783111334608-009

![](img/7b97f048c0dcbcd71de44d33ce7170a6_35_0.png)

图 7.1：在 *GitHub* 的在线编辑器中编辑 *README* 文件。

### 延伸阅读

以下列表总结了一些使用 Markdown 编辑 README 文件的实用在线工具。

- StackEdit：https://stackedit.io/
- 创建 README：https://www.makeareadme.com/
- Readme 生成器：https://readme.so/

## 组织结构

到目前为止，所涵盖的概念主要集中在如何为你自己、你的同事以及任何你希望参与贡献的人设置一个可持续使用的 Python 环境。

现在，让我们转换一下思路，介绍贯穿本书剩余部分的自然科学用例，并使用 *概念* 格式将其分解为更小的部分。这些 *概念* 的目标是足够具体以突出所涉及的挑战，同时又足够通用或抽象，以便能够迁移到 *你的* 科学问题中。

## 科学挑战是什么？

在下文中，我们将考虑一个假设的粘合剂配方¹案例，该配方由 A、B 和 C 三种组分组成。配方的核心挑战在于以一种可能“理想”的方式平衡多个因素，即找到一个可接受的性能折衷方案。在许多情况下，产品质量——无论如何量化——都与配方成本相对立。

在我们的例子中，我们希望找到组分 A、B 和 C 的 *最优* 组合，以生产出具有以下特性的产品，如图 2 所示：

![](img/7b97f048c0dcbcd71de44d33ce7170a6_36_0.png)

- 良好的可操作性，
- 强大的粘合力，
- 短的固化时间和
- 低成本。

同样重要的是要注意，科学家的主要任务不是将“找到最优解”本身作为最终目标。相反，任务是建立对你可以改变的因素（此处为组分 A、B 和 C 的比例）与观察到的（即测量的）特性变化之间关系的系统性或机理性理解。一旦你理解（或有能力建模）这些关系，你将能够将“最优解”作为副产品识别出来。不仅如此：你将能够基于 *一个* 数据集，识别出与不同目标或场景相关的多个最优解。

> ¹ https://www.acs.org/careers/chemical-sciences/fields/formulation-chemistry.html

https://doi.org/10.1515/9783111334608-010

## 你实际上如何量化这些特性？

通常，确定合适且可靠的方法来量化上述特性要更具挑战性。然而，这应被视为制定实验计划中最关键的一点。只有那些能够以可靠、可重复和精确方式确定的特性才应被用于“表征”。

另一个需要注意的方面是 *一致性*。坚持你选择的方法，即使你在进行一定数量的实验后发现你选择的方法并非绝对完美。这种可能引起争议的方法背后的理念如下：假设你的方法不恰当地引入了某种偏差（例如，仪器校准错误），接受这种偏差，并记住优化任务的挑战或目标。如前所述，这通常是识别某些特性的最大值和最小值。如图 3 所示，错误的量化 *不会* 损害你的总体结论。简而言之：*如果你在“错误地”做事，请确保你始终如一地错误。*²

![](img/7b97f048c0dcbcd71de44d33ce7170a6_37_0.png)

这也揭示了配方实验的集合比单个实验包含更多信息。

> ² 如果你对这种方法感到不适，请考虑你通常甚至没有意识到从实验中得出的绝对值实际上是不正确的。

出于我们的考虑，我们 *选择* 使用表 2 中列出的可测量特性作为我们目前仅粗略定义的目标的代理指标。

**表 2：** 用作优化潜在目标代理指标的可测量特性概览。

| 目标特性 | 测量的代理指标 |
|---|---|
| 良好的可操作性 | 在规定条件下测量的粘度 |
| 强大的粘合力 | 拉拔强度值 |
| 短的固化时间 | 热流 calorimetry 参数 |
| 低成本 | 组分比例乘以单位成本的总和 |

## 如何存储和访问数据？

在许多情况下，依赖有序的文件夹结构来存储实验结果和组成仍然是一个有效的选择。一方面，这带来了相当大的自由度，但另一方面，它需要一些批判性思维来考虑：

- 需要多少个（子）文件夹？
- 各个文件之间的关系是什么？
- 实验能否被唯一标识？

在本书贯穿使用的例子中，实验的唯一标识由中心文件 *composition.xlsx* 提供。对于在大型系列中组织实验，可能有比使用简单的 Microsoft® Excel® 文件更复杂的解决方案。然而，考虑到此类文件的主要目的：提供实验的唯一标识，使用这种方法具有一定的优势。给定以下易于记忆的条件，使用这种方法将加快你的日常处理流程：

- 每个变量存储在自己的列中（从上到下）。
- 每个观测值或“实验”存储在自己的行中（从左到右）。³
- 不要合并单元格。
- 不要在一列中使用混合值类型。⁴
- 在适用的情况下，在列标题中包含单位。
- 尽可能避免在列标题中使用特殊字符。⁵

³ https://pandas.pydata.org/Pandas_Cheat_Sheet.pdf
⁴ 应用这种类似数据库特性的一种方法是对单元格使用数据验证。
⁵ 即使是当今的商业软件仍然存在对括号、百分号等特殊字符处理不当的问题。

任何其他能够提供样本组成、样本处理及相应结果的*唯一*标识的系统都足够了。

鉴于实验的唯一标识，我们只需“附加”测量量。为尽可能简化流程，只需在各自的子文件夹中沿用该标识即可。建议的文件夹结构概览如图4所示。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_39_0.png)

在给定示例中，我们的样本标识号以*P23_X_*开头，后跟一个三位十进制数字。⁶ 这隐含地假设了在本示例项目范围内，实验数量不会超过999个。如果你认为这个数字不足以满足你的项目需求，可以自由选择在标识号末尾使用四位或五位数字。⁷

6 此标识号可以轻松地与自定义的二维码系统结合使用，以避免拼写错误（参见 https://pypi.org/project/qrcode/）。

7 与常用的文件名*编码*方法不同，建议的标识号本身没有任何固有含义。这意味着你无法从其命名中得知，例如，实验*P23_X_13*具有特定的组成。别担心，这些信息并未丢失，我们只是会通过不同的方式获取它。

## 8 脑中要有整体概念草图

### 问题

在处理后续章节详述的细节时，尤其是对于但不限于自然科学领域的科学家来说，很容易“只见树木，不见森林”。

### 背景

通常，研发科学家并非软件开发者。这没关系。然而，在处理进行自然科学研究获得的部分“庞大¹”数据量时，后者的某些技能无疑是有帮助的。

### 解决方案

从非常高的层面来看，如图8.1所示的“数据-信息-知识-智慧”（DIKW）金字塔²是科学过程的一个有用模型。*数据*是通往*智慧*之路的基础。然而，研发科学家的关键作用并不仅仅体现在这第一个也是至关重要的步骤中。只有在这些阶段，假设你正在采用*数据驱动*的方法，他们才可能最具价值。科学家既受过训练，也具备识别表征物质的适当方法并从中提取有意义信息的直觉。

如何有效地从实验数据中提取信息并构建更大规模的模型，将是后续页面的主要主题。这里的关键思想是为自然科学家提供额外的工具，帮助他们更高效、更少个人错误地执行重复性任务。

再次强调，这里的目的是为科学家如何处理工作量提供一种更高效的方式，而不是改变科学家所做的事情。总体而言，这里介绍的技术旨在帮助研发科学家通过利用一些编码来加速常规流程，从而腾出时间用于更有价值的任务，成为更优秀的研发科学家。

> 当你觉得本章内容“太多”时，请退一步，思考其中涵盖的主题是否对你试图解决的*科学*问题有帮助。这里呈现的一切都只是达到目的的手段。

1 这高度依赖于你所在的领域。
2 https://en.wikipedia.org/wiki/DIKW_pyramid

https://doi.org/10.1515/9783111334608-011

![](img/7b97f048c0dcbcd71de44d33ce7170a6_41_0.png)

图8.1：DIKW金字塔草图。金字塔的每一层都基于初始数据增加价值，并可用于回答高层次的问题。重要的是，没有下层坚实的基础，就无法达到更高的层次。

如果所提出的概念不支持、不启用或不加速我们的流程，那么本章可能并非为你正在处理的用例而写。

## 9 使用 poetry 初始化项目

### 问题

你想设置一个项目，以便轻松地与你的社区共享。关于共享方面的更多细节，请参见概念12中的概述。

### 背景

为了避免“...但它在我的机器上能运行”这个常见陷阱，需要妥善处理*依赖管理*。下面将介绍一个支持此过程的工具。

### 解决方案

poetry 包是一个用于 Python 的依赖管理和打包工具。它允许你声明项目所依赖的库，并将为你管理（安装/更新）它们。Poetry 提供了一个锁文件以确保可重复安装，并且可以为分发构建你的项目。¹

> 请注意，poetry 应始终安装在专用的虚拟环境中，以将其与系统的其余部分隔离。在任何情况下，都不应将其安装在将由 poetry 管理的项目环境中。这确保了 poetry 自身的依赖项不会被意外更新或卸载。

理想情况下，使用 poetry 的项目应从头开始创建。因此，打开 *Anaconda Prompt* 并导航到要创建包 concepts_use_case 的文件夹。为此，在命令行中运行

```
poetry new concepts_use_case
```

生成的文件夹结构如图9.1所示。

1 https://python-poetry.org/docs/

https://doi.org/10.1515/9783111334608-012

![](img/7b97f048c0dcbcd71de44d33ce7170a6_43_0.png)

图9.1：使用 poetry new 命令创建的 concepts_use_case 包的文件夹结构。

### 讨论

生成的结构包含

-   一个 *concepts_use_case* 文件夹，其中包含一个 `__init__.py` 文件：这是待开发模块源代码的存放位置。你也可以创建与子模块对应的额外子文件夹。
-   一个 *test* 文件夹，其中包含一个 `__init__.py` 文件：这是 poetry 建议用于添加已开发模块测试的位置（另见概念15）
-   一个 *README.md* 文件，用于共享有关包用途、安装指南、说明以及与项目相关的其他值得分享主题的基本信息，以及
-   *pyproject.toml* 文件：此文件是此初始化过程最重要的结果。它协调你的项目及其依赖项。目前，它看起来像这样：

要向项目添加额外的依赖项，请使用 `poetry add` 命令加上你希望在项目中使用的包。这将

-   修改 *pyproject.toml* 文件以包含添加的包的名称和版本约束，以及
-   自动找到合适的版本约束并安装该包及其依赖项。

### 延伸阅读

有关通过 poetry 进行基本使用²和管理依赖项规范³的更多信息，请参阅在线文档。

2 https://python-poetry.org/docs/basic-usage/
3 https://python-poetry.org/docs/dependency-specification/

## 10 跟踪环境

### 问题

你想使用版本控制来跟踪虚拟环境。

### 背景

到目前为止，我们已经使用 conda 虚拟环境创建了一个定义的“Python 加包”组合。我们还定义了我们的 *Concepts-Use-Case* 仓库，即存储与我们项目相关文件的位置。现在是时候将这两个世界结合起来了。

### 解决方案

打开 *Anaconda Prompt* 并通过以下命令激活概念环境

```bash
conda activate concepts
```

接下来，我们导航到同步仓库的本地路径，并通过以下命令将环境信息导出到一个 *.yml* 文件

```bash
cd C:\Users\LocalAdmin\Documents\GitHub\Concepts-Use-Case
conda env export >concepts.yml
```

第一行将目录更改为环境路径。第二条命令将环境属性导出到 *concepts.yml* 文件。在 *GitHub Desktop* 中，我们看到文件 *concepts.yml* 已出现在跟踪的更改列表中。为了使其生效，我们遵循 *提交* 和 *推送* 工作流程。

### 讨论

在前面的步骤中，我们编译了关于如何构建虚拟环境的信息，将其保存在 *concepts.yml* 文件中，并使其在 *Concepts-Use-Case* 仓库中接受版本控制。这允许在以后恢复环境，从而能够重新运行未来开发的代码——使你当前的努力具有前瞻性。

> 请记住，在安装额外的包或更新已安装的包后，定期更新导出的 *.yml* 文件。

https://doi.org/10.1515/9783111334608-013

或者，也可以通过 *Anaconda Navigator* 的 *Environments* 部分使用 *Backup* 功能来获取 .yml 文件。反之，也可以使用 *Import* 功能从给定的 .yml 文件重新创建虚拟环境（参见图 10.1）。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_46_0.png)

**图 10.1：** *Anaconda Navigator* 的截图，展示了通过 "Backup" 和 "Import" 功能分别导出和导入环境信息的选项。

## 11 正确设置你的路径

### 问题

你需要在特定的文件夹结构中定位文件和文件夹。

### 背景

如前所述，依赖一个有组织的文件夹结构可以作为管理（中小型）研究项目生成的实验数据的合适方式。在某种程度上，它可以被视为“穷人的数据库”。

但即使你很幸运，所在机构有可用的数据库，也可能存在某些情况无法适用。无论是系统中（尚未）支持的某种特定实验类型，还是仅为某些组合所做的辅助实验或次要考虑。在这些情况下，只需使用数据库提供的信息，作为本节引言中提到的 composition.xlsx 的替代来源，作为你的识别号来源。

### 解决方案

使用 Python 的面向对象文件系统模块 `pathlib`。

**代码清单 11.1：** 使用 `pathlib` 管理目录。

```python
import pathlib

# get current path/working directory
path = pathlib.Path().cwd()

# information
print(f"This script is located in path {path}")

# This script is located in path # C:\Users\LocalAdmin\Documents\n10 # GitHub\data_playbook_II\_Manuscript\022

# get parent directory
path_parent = path.parent

# define path holding data
path_to_data = path_parent / "_data"

# iterate "_data" contents
for e in path_to_data.iterdir():
    # info
    print(e)

# C:\Users\LocalAdmin\Documents\GitHub\Concepts-Use-Case\_data\_raw
```

https://doi.org/10.1515/9783111334608-014

```python
# check for "nature" of variable
print(f"{e} is a directory: {e.is_dir()}")

# loop folder contents
for i in path_to_data.rglob("*"):
    # info
    print(i.name)

# _raw
# application
# calorimetry
# composition.xlsx
# application.json
# P23_X_001.xls
# P23_X_002.xls
# ...
# P23_X_020.xls
```

### 讨论

`pathlib` 模块提供了表示文件系统路径的类，其语义适用于不同的操作系统。¹

向上导航一个文件夹层级就像访问路径变量的 `parent` 属性一样简单。在我们的例子中，我们想仔细查看包含我们实验结果的 `_data` 文件夹的内容。要导航到那里，变量 `path_parent` 通过分隔符 `\` 和字符串 `_data` 进行扩展。

在编写这段代码时，使用 `iterdir` 方法迭代此路径的内容仅返回了 `_raw` 文件夹。隐式定义的变量 `e` 的类型是 `pathlib.WindowsPath`。依赖 `is_dir` 方法，确认 `_raw` 是一个目录路径。²

但这并不是我们真正想要的。相反，我们打算获取 `_data` 文件夹中所有文件的概览，即解析所有可能的子文件夹。为此，我们使用 `rglob` 方法，该方法递归返回所有匹配给定相对模式的现有文件（任何类型，包括目录）。使用 `*` 作为搜索模式将列出所有文件和目录路径。为了截断实际的信息性打印输出，我们应用 `name` 或 `stem` 属性，它们分别返回带和不带最后一个后缀的最终路径组件。

1 https://docs.python.org/3/library/pathlib.html

2 其他有用的 "is_" 方法包括 `is_file()`、`is_systemlink()` 和 `is_absolute()`。有关更多可用方法，请参阅文档。

### 延伸阅读

请参阅 `pathlib` 的文档，以全面了解 `os` 和 `pathlib` 包的相应函数。³

## 12 准备共享

### 问题

你希望能够轻松地将作为特定项目一部分开发的函数和类与同事或你正在处理的另一个项目共享——不一定是现在，但提前规划是好的。

### 背景

假设你在一个自然科学研发领域工作，其中某些任务是重复性的，那么“退后一步”（这是个著名的说法）、识别共同的子任务并将它们分解成更小的部分通常是有益的。经过一些思考，你可能会发现你在这个特定项目中正在处理的某个方面也与你工作的其他部分相关，或者可能与你的一些同事相关。正如本节开头的问题陈述所指出的，这在某个活动开始时并不一定显而易见。因此，本概念的目标是在你获得这种启示时做好充分准备。

### 解决方案

建议的解决方案是使用 poetry¹ 进行 Python 包管理和依赖管理。它是开发、构建和发布 Python 包整个工作流程中非常有价值的工具。

如概念 9 所介绍，*pyproject.toml* 是所有 poetry 相关流程的核心。它包含有关要开发的包、版本号、作者和所需包信息等信息，如代码清单 12.1 所示。

**代码清单 12.1：pyproject.toml**

```toml
[tool.poetry]
name = "project23helpers"
version = "0.1.0"
description = ""
authors = ["Matthias_Hofmann_<97462230+mj-hofmann@users.noreply.github.com>"]
readme = "README.md"

[tool.poetry.dependencies]
python = "^3.9"

[build-system]
requires = ["poetry-core"]
build-backend = "poetry.core.masonry.api"
```

1 https://python-poetry.org/

https://doi.org/10.1515/9783111334608-015

这种类型的文件收集了 poetry 构建、分发和发布你的包所需的所有信息。

- *pyproject.toml* 可以生成
  - 要么使用控制台中的 `poetry new` 命令，从头开始导航到目标文件夹（参见概念 9），
  - 要么使用控制台中的 `poetry init` 命令，导航到已包含一些文件的目标文件夹。²

### 讨论

之前介绍的 `poetry new` 和 `poetry init` 命令在某些方面有所不同。主要区别在于它不会创建有用的文件夹结构，而只创建如图 12.1 所示的 *pyproject.toml* 文件。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_51_0.png)

为了模拟 `poetry new` 命令的行为，只需添加 *tests* 和 *concept_use_case*³ 目录，每个目录包含一个空的 `__init__.py` 文件，即可生成如图 12.2 所示的文件夹结构。

> 2 我使用此方法在已存在且已同步（参见 git 概念）的 *Concepts-Use-Case* 文件夹中创建了 *pyproject.toml* 文件。
> 3 文件夹的精确命名应取自 12.1 中给出的 `packages` 关键字。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_52_0.png)

**图 12.2：** 使用 `poetry new` 创建的包的文件夹结构。

拥有此结构，组织你的项目并考虑测试（参见概念 15）将有助于构建你的包。

要最终构建你的包，只需导航到包含 *pyproject.toml* 文件的文件夹并运行 `poetry build`。此命令将创建另一个名为 *dist* 的文件夹（参见图 12.3），其中包含 *.whl* 和 *.tar.gz* 文件，可以像 https://pypi.org/ 上已知的那样进行安装和共享。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_52_1.png)

**图 12.3：** 在包含 *pyproject.toml* 文件的文件夹中运行 `poetry build` 将创建一个 *dist* 文件夹，其中包含 *source* 和 *wheel* 文件。

### 延伸阅读

有关如何使用 poetry 将包发布到公共或私有仓库的更多信息，请参阅文档⁴以及概念 45 和概念 46。

⁴ https://python-poetry.org/docs/repositories/

## 13 编写便捷函数

### 问题

在日常工作中，某些任务会反复出现，例如定位包含实验数据的文件夹。你不想把时间浪费在一遍又一遍地编写相同的代码上。

### 背景

在多个脚本或代码片段中，反复编写上述基础任务的代码，既繁琐又容易出错。这也违反了软件开发的*不要重复自己（DRY）*原则。¹

### 解决方案

将这类便捷函数收集到你包的一个专用模块中。典型的模块名可能是 *utils* 或 *helpers*。在我们的示例中，我们希望在 helpers 模块中定义一个名为 `get_data_path` 的函数，该函数返回数据文件夹的 `pathlib.WindowsPath` 路径。一个可能的实现如代码段 13.1 所示。

**清单 13.1:** concepts_use_case/helpers.py

```python
import pathlib


def get_data_path(
    use_parent=False, use_parent_parent=False
) -> pathlib.WindowsPath:
    """
    Retrieve path to "_data" based on current working directory

    Returns
    -------
    pathlib.WindowsPath

    """

    # get current path as base assumption
    path = pathlib.Path().cwd()

    if use_parent and not use_parent_parent:
        # use parent of current path
        path = path.parent

    if use_parent and use_parent_parent:
        # use grandparent of current path
        path = path.parent.parent

    # append relative subfolder information
    path = path / "_data"

    # check for type of path
    if path.is_dir():
        # info
        print("✓_The_specified_path_exists_and_is_a_directory.")
        print(f"___Returning_{path}_as_"_data"-path.")
    else:
        # raise Exception and show information
        raise FileNotFoundError(
            f"The_specified_path_is_not_a_folder_path.\n_data\n________________currently_expected_at_{path}."
        )

    # return path
    return path
```

使用该函数来识别数据路径，就像代码段 13.2 所示的那样简单。通过调用 helpers 模块中的 `get_data_path` 函数，包含数据文件的路径被作为变量 `path_data` 返回。

**清单 13.2:** Concepts-Use-Case/_scripts/02_writing_convenience_functions.py

```python
# import custom module
from concepts_use_case import helpers

# get path to data
path_data = helpers.get_data_path(use_parent=True)

#    The specified path exists and is a directory.
#    Returning C:\Users\LocalAdmin\Documents\GitHub\n
#    Concepts-Use-Case\_data as "_data"-path.
```

### 讨论

在本书的语境下，*便捷函数*指的是将你期望执行或已经在不同代码片段中多次执行的操作，定义为一个简写版本的函数。典型的例子包括但不限于：

- 检查文件夹和/或文件是否存在，
- 检查文件夹内文件扩展名的有效性，
- 根据给定假设验证文件夹内的层级结构，
- 验证文件名，
- 解析文件名以识别模式，
- ...

这个列表还可以扩展。同时请注意，如果你想采用*面向对象*的方法来处理与单个样本对应的测量数据，这些函数可以很容易地转换为方法。²

¹ https://deviq.com/principles/dont-repeat-yourself
² 该概念在 *tainstcalorimetry* 包中用于处理热流式量热数据 (https://pypi.org/project/tainstcalorimetry/)。

https://doi.org/10.1515/9783111334608-016

## 14 使用 TOML 文件进行配置

### 问题

你想以一种对 Python 友好的方式定义配置文件。

### 背景

关于用户或项目偏好以及（用户特定的）设置信息可以使用配置文件来处理。*配置*可以指代，例如，首选颜色、科学绘图中的线宽、字体类型或大小，以及与特定用户或用户组相关的许多其他内容。为了管理从一个用户切换到另一个用户所需的更改，配置文件是一个非常宝贵的工具。

### 解决方案

构建一个 Tom's Obvious Minimal Language (TOML) 文件，它“易于解析成各种语言的数据结构”。¹ 通过 tomli² 或 tomllib³ 包可以实现与 TOML 文件的交互。

**清单 14.1:** 解析 TOML 文件 *settings.toml*。

```python
import tomli
import matplotlib.pyplot as plt

# define filename
file = "settings.toml"

# Opening a Toml file using tomllib
with open(file, "rb") as toml:
    # load
    toml_dict = tomli.load(toml)

# define user
USER = "UserA"

name = toml_dict[USER]["name"]
user_id = toml_dict[USER]["id"]
user_color = toml_dict[USER]["color"]
linestyle = toml_dict[USER]["linestyle"]

# plot
plt.plot(
    [0, 0.7, 1], [0, 0.9, 1],
    color=user_color, linestyle=linestyle
    )
# add title
plt.title(f"Plot_for_user_{name}")
```

在代码段 14.1 中切换到 UserB 并检查相应的结果图。

### 讨论

应用于操作系统、基础设施设备和应用程序的参数、选项、设置和偏好，如配置文件中所定义的，其性质可能非常多样。在自然科学研究与开发领域，相关的用例是多种多样的。为了说明 TOML 配置文件的使用，请考虑以下潜在应用。

- 你正在使用各种方法为多个样本收集连续的实验数据。这些样本应该在“跨方法”时显示为相同的颜色。颜色映射可以使用 TOML 文件来实现。
- 你正在收集实验数据以及一个“参考”。参考数据应该以不太显眼的颜色和透明度显示，这符合常被引用的“视觉引导”原则。“参考”的外观可以使用 TOML 文件进行调整。
- 你正尝试使用你的凭据（例如，用户名和密码的组合）登录到受密码保护的数据库或基于云的实验数据存储解决方案。为了避免一遍又一遍地输入用户名和密码，它们可以*本地*存储在 TOML 文件中，并由一段用于与数据源交互的代码进行解析。⁴

### 延伸阅读

tomli-w 包是 tomli 的只写对应包，提供了 dump 和 dumps 函数。⁵ 由于 tomli 旨在保持最小化，它不包含写入功能，因为大多数 TOML 用例都被视为只读。

¹ https://realpython.com/python-toml/
² https://pypi.org/project/tomli/
³ 此模块不支持写入 TOML。
⁴ 请记住将此类文件存储在他人无法访问的私有文件夹中。工业研究公司和大学等组织通常提供一套关于如何利用此概念的法规和指南。
⁵ https://pypi.org/project/tomli-w/

https://doi.org/10.1515/9783111334608-017

## 15 习惯测试

### 问题

你想确保函数按照预期执行和完成操作。这应该对通过变量和关键字指定的不同输入都成立。

### 背景

有时，函数的行为并不像最初计划的那样。这种意外行为的原因包括：

- 函数实际上无法完成预期的功能。
- 函数在给定特定输入的情况下无法执行预期的操作。

显然，你想区分这两种情况，并尽快找到解决方案。

### 解决方案

使用 pytest 包来测试你的代码。核心思想是将函数执行过程中出现的（返回）值与你的预期进行比较。如果测试通过，你的代码至少在这些特定的测试用例下表现如你所料。

要使用 pytest 包，我们需要在我们的示例环境 *concepts* 中安装它。因此，我们打开 *Anaconda Prompt*，激活 *concepts* 环境，并使用 poetry 添加依赖项，如下所示。

```bash
conda activate concepts
cd C:\Users\LocalAdmin\Documents\GitHub\Concepts-Use-Case
poetry add pytest
```

这些步骤将更新 *pyproject.toml* 文件。pytest 包现在列在其依赖项部分，如图 15.1 所示。

下面的代码段 15.1 展示了使用 pytest 的一个基本示例。为了专注于测试思想，我们首先在文件中定义要测试的函数 `my_add_function`。在其最简单的应用中，它可用于将两个整数 *a* 和 *b* 相加。这种行为通过函数 `test_f` 进行测试。再看一下 `my_add_function`，它也可以用于将浮点数相加和相减。为了确保这种行为在更多情况下成立，我们定义了函数 `test_f_multi` 并对其进行*参数化*，以便“一次性”测试多个用例。

## 44 — 适应测试

![](img/7b97f048c0dcbcd71de44d33ce7170a6_59_0.png)

图 15.1：自定义 TOML 文件的截图，其中在依赖项部分列出了 pytest。

清单 15.1：通过文件 test_code.py 展示 pytest 基本用法的示例。

```python
import pytest

# function to be tested; could also be taken from another module
#   via import
def my_add_function(a, b):
    # return sum
    return a + b

# test defined function "my_add_function" for one case
def test_f():

    # define expected in and outputs
    a = 1
    b = 2
    r = 3

    # use defined function
    ret = my_add_function(a, b)
    # check
    assert ret == r

# test defined function "my_add_function" for multiple scenarios
@pytest.mark.parametrize(
    "a, b, _result", [
        (1.2, 2.6, 3.8),
        (3.7, -1.1, 2.6),
        (2, 4, 6),
        (-1.1, -0.9, -2),
        (-1.1, -0.9, -2.0),
])
def test_f_multi(a, b, result):
    # use defined function
    ret = my_add_function(a, b)
    print(ret)
    # check
    assert ret == result
```

要最终运行测试，我们导航到文件 test_code.py 所在的文件夹，并在控制台中运行 pytest 命令（参见图 15.2）。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_60_0.png)

**图 15.2：** 执行 pytest 命令后的控制台截图。通过“6 passed”消息确认成功。

> 修改 my_add_function 使其返回一个整数值，然后重新运行 pytest。

### 讨论

pytest 框架使得编写简短、可读的测试变得容易，并且可以扩展以支持应用程序和库的复杂功能测试。¹ 当然，这个包提供的功能远不止上面几行所示。

¹ https://docs.pytest.org/en/7.4.x/

运行 `pytest` 而不指定文件名，将运行当前目录和子目录中所有格式为 `test_*.py` 或 `*_test.py` 的文件。

虽然 `pytest` 主要用于 API 测试，但其应用在自然科学领域也同样有益。潜在的用例包括测试来自不同代仪器或控制软件版本的实验结果文件的解析。此外，导出的文件可以由相应的用户进行修改和调整。为了确保您设想的功能正常运行，`pytest` 可以成为您的一个重要工具。

### 延伸阅读

关于使用 `pytest` 进行测试的更详细介绍，可参阅在线教程² 和项目文档。³

² https://www.tutorialspoint.com/pytest/pytest_introduction.htm
³ https://docs.pytest.org/en/7.4.x/

## 与常见数据格式的接口

实验数据有多种形式。根据所使用的设置和设备，结果可能是 xlsx、csv、txt 或其他格式。

以下章节介绍了与每种类型文件进行接口的方法。在所有情况下，关键思想是将各自的文件视为数据源，提取被认为是相关的部分，并将它们压缩成一个表格。

## 16 读取 Excel 文件

### 问题

您想要解析 Excel 文件的内容。

### 背景

许多实验设备提供了将结果导出为 Excel 类型格式的功能。从热分析到物理表征再到光谱和湿化学方法，整个分析光谱的分析方法都是如此。
除了丰富的科学方法外，还有许多 Excel 文件的子类型，例如较旧的 xls 文件。无论它们的实验来源以及在 Excel 类型文件演变中的确切位置如何，如果丢弃（或多或少大的）部分文件内容，它们都可以被视为表格。

### 解决方案

使用 pandas 中的 read_excel 函数来解析 Excel 文件。通过指定适当的关键词，可以从各自的源文件中以预期的，即表格形式提取表格数据。
在最简单的情况下，可以使用函数式方法从 Excel 文件中解析数据，即通过调用 read_excel 函数并指定适当的关键词。因此，建议在 Microsoft® Excel® 或任何其他电子表格工具中打开文件，并查看相关部分（参见图 16.1）。代码清单 16.1 演示了以表格形式提取原始数据表内容的过程。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_63_0.png)

图 16.1：打开的 Microsoft® Excel® 文件的截图，用于识别被认为是相关的部分。

https://doi.org/10.1515/9783111334608-020

**清单 16.1：** 使用函数式方法读取 Excel 文件的内容。

```python
import pandas as pd

# define file
file = "sample_data.xlsx"

# read from sheet "Raw data"
raw_data = pd.read_excel(
    io=file,
    sheet_name="Raw_data",
    header=[0,1]
)

# "flatten" multi-index column names
raw_data.columns = ["_".join(i) for i in raw_data.columns]
```

此外，可以使用面向对象的方法通过 pandas 解析 Excel 文件。下面将对此进行演示。parse 方法中的调用关键词与上述情况中使用的关键词匹配。同样，数据可以传输到表格化的 pd.DataFrame 中，如代码清单 16.2 所示。

**清单 16.2：** 使用面向对象方法读取 Excel 文件的内容。

```python
# initialize object
xl_file = pd.ExcelFile(file)

# show available sheets
for sheet in xl_file.sheet_names:
    # info
    print(sheet)

# Experiment info
# Raw data

# parse "Experiment info" sheet
info = xl_file.parse(
    sheet_name="Experiment_info",
    header=None
)
```

### 讨论

典型的错误和/或意外行为来源包括在 pd.read_excel 函数中使用以下关键词：

- *decimal* 定义用作小数分隔符的字符。对于欧洲风格的数据，请使用逗号。
- *engine* 用于与各种可用的 Excel 类型格式进行接口，例如 *xlsx*、*xls*、*odf*、*ods*、*odt*。
- `header` 定义用作生成的 pd.DataFrame 列标题的零索引行号。

### 延伸阅读

`read_excel` 函数的完整文档可在 https://pandas.pydata.org/docs/reference/api/pandas.read_excel.html 获取。

## 17 读取文本文件

### 问题

您想要解析文本文件的内容。

### 背景

许多实验设备提供了将结果导出为文本类型格式的功能。从热分析到物理表征再到光谱和湿化学方法，整个分析光谱的分析方法都是如此。
除了方法众多之外，还有大量的文本文件子类型，例如 *csv* 文件。机器供应商创建具有自定义扩展名的其他文件类型，进一步增加了复杂性。要检查您是否确实在处理文本类型文件，请尝试使用您选择的文本编辑器打开目标文件。¹
与之前讨论的从实验设备获得的 Excel 类型结果文件（参见概念 16）不同，文本文件不一定采用可以轻松转换为所需 pd.DataFrame 结构的表格格式。

### 解决方案

至少有两种方法可以解析文本文件的内容，如下所示。
第一种方法依赖于使用 *pandas* 包的 `read_csv` 函数。通过指定适当的关键词，可以从各自的源文件中以*预期*形式提取表格数据。这需要在源文件中的已知位置有一个表格数据块。在图 17.1 和代码清单 17.1 所示的示例中，我们假设此数据块从第 17 行开始。

> 将声明为标题的行号更改为 16 以外的值，并检查其后果。

**清单 17.1：** 使用函数式方法读取文本文件的内容。

```python
import pandas as pd

# define file
file = "sample_data.csv"

# read via pandas function
```

¹ Notepad ++ (https://notepad.plus/) 是一个推荐的解决方案，它附带了许多功能。

https://doi.org/10.1515/978311334608-021

## 52 阅读文本文件

![](img/7b97f048c0dcbcd71de44d33ce7170a6_67_0.png)

图 17.1：打开的 csv 文件截图，用于识别被认为是相关的部分。

```python
data_1 = pd.read_csv(
    filepath_or_buffer=file,
    sep=",",  # 定义列分隔符
    header=16 # 定义用作标题的行
)
```

解析文本数据的第二种方法依赖于首先将文件内容作为字符串读取，然后对这些读取内容进行一些后续处理。这里创建的 `contents` 变量是一个字符串列表。为了在这种方法中识别“数据块”，我们需要指定列分隔符（与前一种方法相同），并设定对数据行中列数的预期。在这里，我们希望一个数据行恰好由八列组成。代码段 17.2 的最后几行展示了如何将原始文本文件中的数据行列表转换为 `pd.DataFrame`。

清单 17.2：将文本文件的内容作为字符串读取。

```python
with open(file, mode="r") as f:
    # 读取
    contents = f.readlines()

# 定义列分隔符
col_sep = ","

# 将字符串列表限制为“数据行”
contents = [i for i in contents if len(i.split(col_sep)) == 8]

# 将字符串列表转换为 DataFrame
data_2 = pd.DataFrame(
    data=[i.split(col_sep) for i in contents[1:]],
    columns=[i.strip("\n") for i in contents[0].split(col_sep)],
)

# 类型转换
for c in data_2.columns:
    # 尝试转换为浮点数
    try:
        data_2[c] = data_2[c].astype(float)
    except:
        pass

#           Time ...           时间标记
# 0         0.013566 ...  "测量位置
# 1         0.479865 ...       "信号正确
# 2         1.316828 ...
# 3         4.652765 ...
# 4         6.652765 ...
#           ... ...
# 1112  5931.300226 ...
# 1113  5941.498468 ...
```

### 讨论

典型的错误和/或意外行为来源包括在 `read_csv` 函数中使用以下关键字：

- `decimal` 定义用作小数分隔符的字符。对于欧洲风格的数据，请使用逗号。
- `encoding` 定义读取或写入时使用的编码。²

### 延伸阅读

`read_csv` 函数的完整文档可在 https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html 获取。

² Python 标准编码列表汇总于 https://docs.python.org/3/library/codecs.html#standard-encodings

## 18 从 Word 文件中读取文本

### 问题

你想要解析 Word 文件的内容。

### 背景

与 Microsoft® Excel® 和 Microsoft® Power Point® 一样，Microsoft® Word® 仍然是记录实验的常用工具。由于其易用性以及众多的格式和突出显示功能，在某些情况下，它可以是记录实验过程文本形式的合适选择。

历史上，收集大量格式完全相同的协议来记录，例如，浓度系列内的组成和行为是常见做法。为了便于使用，可以应用 Word 格式的文档模板来支持这种类型的工作流程。在本概念和下一个概念（见概念 19）中，将演示解析单个 Word 文件的内容。

此外，这些文件类型的内容可以格式化为（除其他外）文本或表格。¹ 这些都可以被解析并汇编以供进一步分析。

### 解决方案

要解析 Word 文件的文本内容，*python-docx*² 包是一个很好的起点。

待解析的 Word 文件的截图如图 18.1 所示。从高层次来看，它包含表格外的一些文本和表格单元格内的一些文本。

这里我们想要提取 Word 文档的*文本*部分。如代码段 18.1 所示，基于文件路径实例化了一个新的 `docx.document.Document` 对象。内容可通过段落的 `text` 属性访问。为了将文件内容作为单个字符串获取，可以如代码段 18.1 所示组合段落的文本。

**清单 18.1：** 使用 python-docx 包读取 Microsoft® Word® 文件 *sample.docx* 的内容。

```python
# https://pypi.org/project/python-docx/
from docx import Document

# 定义文件
file = "sample.docx"

# 初始化
doc = Document(file)

# 初始化段落列表
list_p = []

# 获取文本内容
for paragraph in doc.paragraphs:
    # 将文本追加到列表
    list_p.append(paragraph.text)

# 将内容编译为一个字符串
content_text = "\n".join(list_p)

# 显示文本内容
print(content_text)

# 你好，
# 我是一个包含表格的测试文档

# ... 和一些文本。
```

¹ 可访问内容类型的讨论在此仅限于这两种情况。
² https://pypi.org/project/python-docx/

https://doi.org/10.1515/9783111334608-022

![](img/7b97f048c0dcbcd71de44d33ce7170a6_70_0.png)

图 18.1：包含文本和表格数据的 Microsoft® Word® 文件截图，作为实验协议的示例。

### 讨论

虽然 Microsoft® Word® 似乎不是记录实验最明显的选择，但它具有一些值得考虑的积极方面。假设你因任何原因需要提供一份高度完善的实验过程文档，包括特定的格式要求，Microsoft® Word® 实际上可能是为此目的的*自然*选择，因为它在大多数笔记本电脑上可用，并且在整个研究设施中“无需额外成本”供用户使用，并且直观易用。它允许格式化和极大的灵活性，以适应特定实验的细节。此外，文本数据和表格数据之间的分离可以清晰地划分。此外，轻松创建模板以供以后填写的能力对许多人很有吸引力。

当模板的格式在实验过程中发生变化时，麻烦就开始了。假设一组实验不会太详尽³，也不会花费太多时间，因此你确信可以使用*这个*模板，那么 Word 文件可以是一种完全不错的文档类型。

此外，最近人工智能（AI）的可用性甚至可以促进 Microsoft® Word® 类文件在以文本形式记录实验结果方面的作用。收集到的文本可以，例如，提交给 AI 工具以某种方式总结或转换内容。

### 延伸阅读

收集 Microsoft® Word® 文件内容的另一种方法基于 zipfile 和 ElementTree 包。⁴ 也推荐使用 docx2txt、docx 和 docx2python 包。⁵

³ 不管那意味着什么。
⁴ https://dadoverflow.com/2022/01/30/parsing-word-documents-with-python/
⁵ https://theautomatic.net/2019/10/14/how-to-read-word-documents-with-python/

## 19 从 Word 文件中读取表格

### 问题

你想要解析 Word 文件的表格内容。

### 背景

如前一个概念（见概念 18）所述，Microsoft® Word® 文件可用于以丰富的格式详细记录实验过程和结果。

除了注释和描述性文本外，表格数据是科学数据处理不可或缺的一部分。示例包括描述制剂组成的表格和与这些制剂对应的特征参数集合。下面将演示从示例 Microsoft® Word® *sample.docx* 文件中提取表格数据到 `pd.DataFrame`。

### 解决方案

与概念 19 一样，我们依赖 python-docx¹ 包来解析 Word 文件的内容。

这里我们想要提取 Word 文档的*表格*部分。如代码段 19.1 所示，基于 Microsoft® Word® 文件的路径实例化了一个新的 `docx.document.Document` 对象。由此，可以逐一提取 `docx.table.Table` 对象。在当前示例文件中，我们将专注于第一个表格。最后，表格单元格的内容被组合成一个 `pd.DataFrame`（见图 19.1），这是本书中许多考虑的目标结构。

**清单 19.1：** 使用 python-docx 包读取 Microsoft® Word® 文件 *sample.docx* 的表格内容。

```python
# https://pypi.org/project/python-docx/
from docx import Document
import pandas as pd

# 定义文件
file = "sample.docx"

# 初始化
doc = Document(file)

# 初始化表格内容列表（作为元组）
list_t = []
```

¹ https://pypi.org/project/python-docx/

https://doi.org/10.1515/9783111334608-023

## 58 — 从 Word 文件中读取表格

```python
# 使用文件中的第一个表格
table = doc.tables[0]

# 获取表格内容
for row in table.rows:
    # 通过列表推导式获取行的单元格文本
    content_row = [cell.text for cell in row.cells]
    # 将元组追加到列表
    list_t.append(content_row)

# 将列表转换为 pd.DataFrame
content_table = pd.DataFrame(
        list_t[1:],  # 从第二行开始使用内容作为表格主体
        columns=list_t[0]  # 使用第一行作为表头
        )

# 显示文本内容
print(content_table)

#    column A column B
# 0  cell 1   cell 2
# 1  cell 3
# 2           cell 4
```

![](img/7b97f048c0dcbcd71de44d33ce7170a6_73_0.png)

图 19.1：从多个 Microsoft® Word® 源文件中提取和组合表格内容以创建“整体”表格的概念图。

### 讨论

为确保从多个 Microsoft® Word® 文件中提取相同类型的表格，这些表格需要遵循相同的原则构建，即为了简化，应具有相同数量和名称的列。例如，Word 文档中的第一个表格可能包含关于成分的信息，而第二个表格可能包含关于粒度特性的信息。为了便于将从多个文件中收集的表格进行拼接，这些表格应具有相同数量的列，最重要的是，具有相同的列名。²

² 注意大小写字符以及尾随空格。在各个源文件中未妥善考虑的任何方面，都将在后续步骤中需要额外的工作量。

## 20 读取 PDF 文件

### 问题

你想要解析 PDF 文件的内容。

### 背景

有多种实验设备能够创建 PDF 格式的报告。这种做法在服务分析领域很常见，通常由大型研究机构的中央分析部门执行。
在这种情况下，（内部）客户或顾客向分析团队提供一个或多个样品，要求根据特定的标准操作程序（SOP）进行表征。从客户的角度来看，除了与各个样品对应的实验值之外，其他一切¹ 都是已知的。
此分析请求产生的报告可能以 PDF 形式呈现，用于文档记录²，总结仪器设置信息、实验原始数据表格以及从中得出的特性。
由于这些类型的报告通常由自动化流程或随实验设备附带的软件定期生成，因此可以在接收端进行解析，以提取*数据*和*信息*（参见概念 22）。

### 解决方案

PyPDF2 包³ 提供了一种便捷的方式，可以将 PDF 文件的文本内容读取到 `str` 变量中。
如代码段 20.1 所示，通过指定 PDF 的路径生成一个 `PyPDF2._reader.PdfReader` 对象。使用简单的 for 循环，提取每一页的文本内容并将其追加到字符串类型的 `text` 变量中。

**清单 20.1：** 使用 PyPDF2 包读取 PDF 文件的内容。

```python
# 导入所需模块
import PyPDF2

file = "sample1.pdf"

# %% 读取

# 创建 pdf 文件对象
pdfFileObj = open(file, 'rb')

# 创建 pdf 读取器对象
pdfReader = PyPDF2.PdfReader(pdfFileObj)

text = ""

# 循环页面
for page_num, page in enumerate(pdfReader.pages):
    # 信息
    print(f"Reading_text_from_page_{page_num+1}.")

    # 从页面提取文本
    text += page.extract_text()
```

概念 22 演示了如何使用正则表达式从这个字符串类型的变量中提取所需的 pd.DataFrame 结构。

### 讨论

在 Python 包索引（PyPI）上肯定有许多能够解析 PDF 文件的包。对于此处描述的解析 PDF 文本内容并将其认为相关的内容转换为 pd.DataFrame 以进行进一步处理的过程，结合使用 PyPDF2 和 re 包已被证明是可靠且足够强大的。

### 延伸阅读

PyPDF2 是一个免费且开源的纯 Python PDF 库，能够拆分、合并、裁剪和转换 PDF 文件的页面。它还可以向 PDF 文件添加自定义数据、查看选项和密码。PyPDF2 还可以从 PDF 中检索文本和元数据。⁴

处理 PDF 文件的替代包包括 PyMuPDF⁵ 和 pikepdf。⁶

¹ 指实验程序，包括样品制备、设备设置等。
² 要求可能源于组织政策、公司之间的协议，或满足其他监管机构要求的认证需求。在某些情况下，法律要求组织提供带日期的分析证明。
³ https://pypi.org/project/PyPDF2/
⁴ https://pypi.org/project/PyPDF2/
⁵ https://pypi.org/project/PyMuPDF/
⁶ https://pypi.org/project/pikepdf/

## 21 解析网站内容

### 问题

你想要解析网站的（表格）内容。

### 背景

互联网上有许多与研发领域的科学家相关的列表。其中许多与法规问题有关。

一个例子是所谓的*高度关注物质候选清单*。¹ 这份由欧洲化学品管理局（ECHA）发布的清单会定期更新，并且由于其相关的法律影响，可能对科学家的研究方向产生严重后果。

简而言之，如果你在实验室中使用的某种物质出现在此清单上，你将不再被允许在商业产品中使用超过一定阈值浓度的该物质。在工业研究环境中，这伴随着通知客户、合作伙伴以及——对我们科学家来说最重要的——未来研究重点领域的要求。因此，你肯定想知道该清单是否已扩展。

### 解决方案

使用 pandas 的 `read_html` 方法解析网站的表格内容。给定 URL，该方法返回网站上包含的 pd.DataFrame 列表。根据代码段 21.1，我们选择此页面上的第一个 DataFrame 作为我们感兴趣的内容。

**清单 21.1：** 读取 html 网站的表格内容。

```python
import pandas as pd

# 定义 url
url = "https://echa.europa.eu/en/candidate-list-table"

# 读取
echa_candidates = pd.read_html(url)[0]

# “第二页”的 url
fragment_url = "https://echa.europa.eu/en/candidate-list-table?p_p_id_=disslists_WAR_disslistsportlet&p_p_lifecycle=0&p_p_state=normal&p_p_mode=view&_disslists_WAR_disslistsportlet_haz_detailed_concern=&_disslists_WAR_disslistsportlet_orderByCol=dte_inclusion&_disslists_WAR_disslistsportlet_substance_identifier_field_key=&_disslists_WAR_"
```

¹ https://echa.europa.eu/de/candidate-list-table

## 62 — 解析网站内容

![](img/7b97f048c0dcbcd71de44d33ce7170a6_77_0.png)

图 21.1：官方网站上 ECHA 候选清单的截图。

检查生成的 pd.DataFrame，我们发现它并未包含表头中引用的全部 235 个条目（参见图 21.1）。

为什么会这样？显然，一页只显示 50 个项目。要查看“下一页”，我们必须点击右下角的“下一步”按钮。点击后，我们看到重定向到一个长得多的统一资源定位符（URL）。在概念层面上，多个参数被附加到基础 URL 以重定向到表格的其他部分。通过浏览页面，我们看到 URL 中“cur”参数后的数字发生了变化。为了获取所有化学品的完整列表，我们收集与各个 URL 对应的 DataFrame，最后如代码段 21.2 所示，使用 pd.concat 方法将它们组合起来。

**清单 21.2：** 组合从多个 html 网站获取的 pd.DataFrames 的表格内容。

```python
# “第二页”的 url
fragment_url = "https://echa.europa.eu/en/candidate-list-table?p_p_id=disslists_WAR_disslistsportlet&p_p_lifecycle=0&p_p_state=normal&p_p_mode=view&_disslists_WAR_disslistsportlet_haz_detailed_concern=&_disslists_WAR_disslistsportlet_orderByCol=dte_inclusion&_disslists_WAR_disslistsportlet_substance_identifier_field_key=&_disslists_WAR_disslistsportlet_delta=50&_disslists_WAR_disslistsportlet_orderByType=desc&_disslists_WAR_disslistsportlet_dte_inclusionFrom=&_disslists_WAR_disslistsportlet_dte_inclusionTo=&_disslists_WAR_disslistsportlet_doSearch=&_disslists_WAR_disslistsportlet_deltaParamValue=50&_disslists_WAR_disslistsportlet_resetCur=false&_disslists_WAR_disslistsportlet_cur="

# 初始化候选列表
list_candidates = []

# 循环
for i in range(1,10):
    try:
        # 获取
        candidates = pd.read_html(f"{fragment_url}{i}")[0]
```

### 讨论

网络爬虫，即为特定目的收集互联网上可用数据的领域，本身就是一个独立的领域。除了技术层面，还需要考虑法律问题，特别是当打算将个人数据用于商业目的时。这显然应该也**不能**成为此处的主要话题。

如上所述，一些基本的网络爬虫技术应该成为现代研究者的工具箱中的一部分，以自动化一些——坦白说——繁琐的工作，例如在各种网页上查找列表，从而腾出更多时间用于更具创造性和增值性的工作。

### 延伸阅读

*《Python网络爬虫权威指南》*² 对*真正的*网络爬虫方法进行了详细介绍。

在 https://realpython.com/beautiful-soup-web-scraper-python/ 上提供了关于 bs4 包的基础介绍。该包旨在简化从网页中抓取信息的过程。³

2 https://www.oreilly.com/library/view/web-scraping-with/9783111334608-027/
3 https://pypi.org/project/beautifulsoup4/

## 22 利用正则表达式

### 问题

你想从非结构化文本数据中提取*相关*¹部分。

### 背景

回顾概念20，其中PDF文件的文本数据被收集为一个str类型的变量，我们设定了将实验结果表格提取为pd.DataFrame的任务。后者可以作为后续绘图和分析步骤的基础。

查看从PDF中提取的文本数据（见图22.1），从视觉上很容易识别出*数据部分*。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_79_0.png)

图22.1：通过文本编辑器看到的、正则表达式所应用的str变量。

> 1 必然地，*相关*这个术语高度依赖于上下文和用例。为了有个概念，非结构化数据的相关部分可能是一个*被解读为*实验原始数据表格的部分。

https://doi.org/10.1515/9783111334608-026

### 解决方案

re包使得识别那些视觉上明显的“数据行”变得容易。一般的顺序步骤如下：

- 定义一个要在原始字符串中搜索的*模式*。该模式定义了我们期望数据行在文本中出现的方式。
- 在字符串中查找此模式，并将返回的值收集为一个列表。
- 基于先前获得的值列表和模式构建一个pd.DataFrame。²

**代码清单22.1：** 利用re包中的正则表达式从str类型的变量中识别实验数据值，并将其转换为pd.DataFrame。

```python
import re
import pandas as pd

# 使用命名捕获组定义模式
pattern = re.compile(
    "^(?P<T_C>\d\S+)\s(?P<gamma_mN_m>\S+)\s(?P<c_mg_L>\S+)\n\s(?P<t_s>\S+)\s(?P<P5>\d+)$",
    flags=re.M
)

# 搜索
findings = re.findall(pattern, text)

# 元组列表转为DataFrame
values = pd.DataFrame(
    findings,
    columns=pattern.groupindex.keys()
)

# 转换
for _c in values.columns:
    values[_c] = values[_c].str.replace(",", ".").astype(float)
```

### 讨论

正则表达式当然不是从文本中提取信息最直观的方式，但它们是一个极其强大的工具。与正则表达式用于验证邮政编码、电话号码或电子邮件地址的典型用例相比，用于自然科学研究与开发的正则表达式通常更容易编写，因为源数据通常是高度结构化的——可能以一种相当出人意料的方式。

> ² 在所示示例中，使用了*命名捕获组*，以避免基于索引映射列值和列名的复杂性。

简而言之，如果作为人类读者的你很容易区分*数据行*和*信息行*，那么将其转化为一个或多个正则表达式模式应该相当直接。

### 延伸阅读

当然，也有考虑使用生成式转换模型来构建正则表达式。³

然而，作为自然科学家，通常喜欢理解事物是如何完成和工作的，投入一些时间理解构建正则表达式的基础知识绝非浪费时间。关于如何构建正则表达式来解析自然科学实验结果文件的更详细描述，请参阅*《自然科学家数据管理》*⁴·⁵。

3 https://blog.enterprisedna.co/chatgpt-for-regular-expressions/
4 https://www.degruyter.com/document/doi/10.1515/9783110788433/html?lang=en
5 https://github.com/mj-hofmann/Data-Management-for-Natural-Scientists

## 23 写入数据库

### 问题

你想在数据库中收集与特定*对象*相关的数据和信息。这可以看作是概念24中描述过程的逆向方式。

### 背景

在典型情况下，上述“对象”可以是来自化学反应、物理混合物或两者组合的化合物配方或混合物。与之相关的*信息*可能包括，例如，关于其何时创建、由谁创建、与之相关的项目，或者关于创建了多少材料的信息。相关的*数据*可以以在表征过程中使用众多可用方法生成的实验结果文件的形式出现。这里的*数据*指的是从实验设备获得的、未经进一步处理或用户干预的未处理文件。根据制造商和分析类型，这些结果可能以任何文件格式出现，从文本文件（csv, txt）到二进制文件（pdf, xlsx, 各个机器供应商的专有格式）。

### 解决方案

为了允许将与单个实验、原材料或原材料混合物相对应的数据和信息进行“归类”，代码部分23.1演示了数据库及其包含表的创建。

为了介绍这个概念，创建了一个名为`example.db`的本地SQLite数据库¹。在此数据库内，定义了一个名为*experiments*的*表*。出于显示目的，此表包含四列：

- *id*列用作表的主键，即它在表中是唯一的。
- *file_pdf_name*存储文本类型的值，用于收集存储在*file_pdf*列中的二进制大对象（BLOB）类型数据的名称。
- *file_pdf*存储BLOB类型的数据，例如从分析设备获得的未处理实验原始数据文件或图像。
- *experiment_name*存储实验的人类可读名称。

> 1 SQLite数据库的使用与Python自然结合。无论选择哪种数据库，此处概述的概念都可以应用于其他类型的数据库。

https://doi.org/10.1515/9783111334608-027

代码清单23.1：创建一个SQLite数据库及其内部的一个表，用于存储与对象（例如配方或反应组成）相对应的数据和信息。

```python
import sqlite3

try:
    sqlite_connection = sqlite3.connect("example.db")
    cursor = sqlite_connection.cursor()

    # 创建表
    statement_create_table = '''CREATE TABLE experiments (
                                id INTEGER PRIMARY KEY,
                                file_pdf_name TEXT NOT NULL,
                                file_pdf BLOB NOT NULL,
                                experiment_name TEXT NOT NULL
                                );'''

    # 执行表创建
    cursor.execute(statement_create_table)
    sqlite_connection.commit()
    print("SQLite_table_created")

except sqlite3.Error as error:
    print("Error_while_connecting_to_sqlite:", error)

finally:
    if sqlite_connection:
        sqlite_connection.close()
        print("The_SQLite_connection_is_closed")
```

创建后，我们需要用与示例实验相关的数据和信息填充experiments表，如代码部分23.2所述。为方便起见，我们定义了一个插入函数，该函数接受主键、实验名称和要插入的文件作为参数。本示例中使用的PDF文件在实际用例中当然可以替换为图像、Microsoft® Excel®文件和其他文件类型。

代码清单23.2：将数据和信息写入SQLite数据库*example.db*。

```python
import sqlite3
from pathlib import Path

# 将二进制数据转换的辅助函数
def convert_to_binary_data(filename):
    # 转换为二进制格式
    with open(filename, "rb") as file:
        # 提取数据
        blob_data = file.read()
    # 返回
    return blob_data

# 重新考虑目标表的结构
# CREATE TABLE experiments (
```

## 24 从数据库中读取数据

### 问题

你希望选择存储在与特定对象关联的数据库中的*数据*和*信息*，以便进行进一步分析。这可以看作是概念23中描述过程的逆向操作。

### 背景

将“所有内容”集中存放在一个地方并易于访问，是进行实验研究并取得成功的首要且最重要的步骤之一。这里的“所有内容”必然特指所有预先通过实验或其他可靠来源收集的数据和信息。

更具体地说，我们可能对某个特定项目中所有样本使用*方法X*收集的所有实验原始数据感兴趣，以便进行进一步分析。这种进一步分析可能是——取决于原始数据的类型——诸如识别峰位、计算特定范围内的积分值，或者简单到从列表中选择特定值。从这个意义上说，选项几乎是无穷无尽的，主要受限于你心中所想的分析类型以及特定科学领域内“常规应用”的分析方法集合。这里的关键思想是：通过获取从相应设备获得的实际实验原始数据（如xlsx、pdf、txt、csv或其他专有格式），你将能够追溯性地提出并回答问题，即使这些问题*并非*你最初数据收集和分析工作的重点。

> 将实验原始数据文件与配方或反应批次相关的其他信息一起存储，是确保后续分析灵活性的一种方式。

### 解决方案

从先前生成的*example.db*中检索实验原始数据的第一种方法依赖于sqlite3包。在定义了从数据库检索实验数据的路径后，代码段24.1中定义了辅助函数`write_to_file`。它接收存储在数据库中的二进制数据，并将其写入本地文件。这样，它就可以使用脚本进行常规的后续处理。定义的读取函数以实验的标识号作为参数，并根据数据库中的信息将文件保存到本地文件夹。

https://doi.org/10.1515/9783111334608-028

**代码清单 24.1：** 从SQLite数据库*example.db*中读取数据。

```python
import sqlite3
from pathlib import Path

# define target path
target_path = Path.cwd() / "from_download"
# create directory if it does not exist
if not target_path.exists():
    # create
    target_path.mkdir()


def write_to_file(data, filename):
    """
    converts binary data to proper format and writes it to filename.
    """
    # Convert binary data to proper format and write it on Hard Disk
    with open(filename, "wb") as file:
        # write data
        file.write(data)

    # info
    print("Stored_BLOB_data_into:_", filename, "\n")


# # target table
# '''CREATE TABLE experiments (
#     id INTEGER PRIMARY KEY,
#     file_pdf_name TEXT NOT NULL,
#     file_pdf BLOB NOT NULL,
#     experiment_name TEXT NOT NULL
#     );'''

def read(experiment_id):
    """
    read database contents related to "experiment_id"
    """
    try:
        sqlite_connection = sqlite3.connect("example.db")
        cursor = sqlite_connection.cursor()
        print("Connected_to_SQLite")

        # define query
        sqlite_fetch_blob_query = """SELECT * FROM experiments
                WHERE id = ?"""

        # fetch query
        cursor.execute(sqlite_fetch_blob_query, (experiment_id,))

        # get record
        record = cursor.fetchall()

        for row in record:
            print(f"id___:_{row[0]}")
            print(f"name_:_{row[3]}")
            # info
            print("..._Storing_pdf_on_disk.\n")
            # pdf
            print(f"___~_{row[1]}_found.")
            write_to_file(row[2], target_path /
                f"{experiment_id:03d}_aka_{Path(row[1]).stem}.pdf"
                )

        # close
        cursor.close()

    except sqlite3.Error as error:
        print("sqlite3.Error:_", error)

    finally:
        if sqlite_connection:
            sqlite_connection.close()
            print("The_SQLite_connection_is_closed")


# read data and information from database + storing files locally
# for further processing.
read(1)
read(2)
```

请注意，此代码片段只有在先前概念23中的代码已执行并且生成的SQLite数据库文件*example.db*存在时才能成功运行。

代码段24.2展示了读取数据库内容并将结果存储在本地文件中的另一种方法。其主要区别在于依赖SQLAlchemy包。因此，我们构建一个查询，通过变量results获取所有表内容，并在for循环中除了将实验数据保存为本地文件外，还定义了一些打印输出。

**代码清单 24.2：** 从SQLite数据库*example.db*中读取*数据*和*信息*。

```python
import sqlalchemy
from pathlib import Path

# define target path
target_path = Path.cwd() / "from_download"
# create directory if it does not exist
if not target_path.exists():
    # create
    target_path.mkdir()

def write_to_file(data, filename):
    """
    converts binary data to proper format and writes it to filename.
    """
    # Convert binary data to proper format and write it on Hard Disk
    with open(filename, "wb") as file:
        # write data
        file.write(data)

    # info
```

### 讨论

在上面的例子中，重要的是要理解，这里不涉及提取转换加载（ETL）管道意义上的处理。主要重点是“原样”存储实验获得的数据。但这为什么与你的日常工作相关呢？首先，这是确保后续分析灵活性的一种方式。假设你有一个合适的文件解析器，你将能够关注文件内容的不同方面，而这些方面你目前可能并未意识到。今天你可能对实验数据感兴趣，但在不同情况下，特别是当出现意外结果时，你可能对元数据（测量是哪天进行的？哪个用户执行了测量？）感兴趣。这也是促进研究机构或工业研究内部协作的一种方式。由于研究人员可能对特定效应或观察结果有不同的视角或假设，他们也可能希望以（略微）不同的方式查看相同的数据。经典的例子包括光谱学中宽峰的位置，或者热分析中某个斜率超过阈值的起始时间。通常，这些看待同一数据集的略微不同的方式，在高度结构化的组织中会导致创建大量的方法或标准操作程序（SOP）。由于数量庞大，维护它们需要相当大的——可能是不必要的过度——努力。有了原始数据，每个研究人员都可以根据自己的专业知识查看它，并可能发现与其他观点的差异比预期的要小。

### 延伸阅读

通常，处理单个“扁平”表就足以收集仅对应于待分析单个样本的科学数据和信息。在需要将与样本相关的实验结果与其组成信息相关联的情况下，必须定义各个表之间的关系。构建关系型数据库的关键思想总结在 https://www.sqlitetutorial.net/sqlite-create-table/。

## 74 — 从数据库中读取

```python
print(f"Stored_blob_data_into:_{filename}")

# # 目标表
# '''CREATE TABLE experiments (
#     id INTEGER PRIMARY KEY,
#     file_pdf_name TEXT NOT NULL,
#     file_pdf BLOB NOT NULL,
#     experiment_name TEXT NOT NULL
#     );'''

engine = sqlalchemy.create_engine(
    "sqlite:///example.db",
    echo=True
    )

inspector = sqlalchemy.inspect(engine)

# 获取可用表的信息
for t in inspector.get_table_names():
    print(t)

# 获取 experiments 表中可用列的信息
for idx, c in enumerate(inspector.get_columns("experiments")):
    print(f"{idx}_:_{c['name']}")

# 查询语句
query = "SELECT_*_FROM_experiments"
# 获取查询的所有结果
results = engine.connect().execute(sqlalchemy.text(query)).fetchall()

# 遍历结果行
for result in results:
    # 指示符
    print("\n========================")
    for idx, (col, entry) in enumerate(zip(
            inspector.get_columns("experiments"),
            result
            )):
        # 如果是“非 BLOB”数据则打印输出
        if idx in [0, 1, 3]:
            print(f"{idx}_|_{col['name']:<15}_:_{entry}")
        # 如果是 BLOB 数据则保存到文件
        else:
            # 信息
            print(f"{idx}_|________________________>>_binary_content_<<")
            # 将 BLOB 写入文件
            write_to_file(
                entry,
                target_path / f"{result[0]:03d}_aka_{result[idx-1]}"
                )

# 关闭引擎
engine.dispose()
```

### 讨论

SQLAlchemy 的优势之一体现在其众多便捷功能上。如果你想了解数据库中某个表的结构，`get_table_names` 和 `get_columns` 函数可以提供帮助。此外，相应的返回值可以轻松转换为 `pd.DataFrames` 以进行进一步检查。

最重要的是，SQLAlchemy 不仅限于 SQLite 数据库。它还允许连接到其他方言。¹ 所有方言都需要安装相应的数据库应用程序编程接口（DBAPI）驱动程序。支持的方言包括 PostgreSQL、MySQL、MariaDB、SQLite、Oracle 和 Microsoft SQL Server。

### 延伸阅读

SQLAlchemy 包提供了某些更高级的查询功能，如上所示，其目标正是改变你对数据库和结构化查询语言（SQL）的思考方式。² 其主要特性总结在 https://www.sqlalchemy.org/features.html。

1 有关支持的方言列表，请参见此处 https://docs.sqlalchemy.org/en/20/dialects/index.html

2 https://www.sqlalchemy.org/philosophy.html

## 规划实验和/或基于遗留数据/信息进行开发

既然你已经掌握了正确设置 Python 以及与科学实践中可能遇到的最常见数据格式进行交互的技术或操作部分，现在是时候转向科学了。以下概念将涵盖：

- 如何通过按照定义的结构重新排列文件，使现有的实验数据和信息能够被此处描述的编程/脚本方法访问。
- 用于规划实验的实验设计（DOE）工具如何支持执行“正确”的实验。
- 如何将已有的实验与根据 DOE 方法规划的实验结合使用。这里至关重要的是要理解，这种支持是相互的：在使用系统方法设计新实验时，你可以考虑已经完成的实验以及哪些方法行不通，即应避免哪些成分或参数范围。如果你想坚持传统的实验创建方式，从系统的 DOE 方法中获得一些灵感，可能会带来你之前未曾想到的令人惊讶的配方/成分。不妨一试。

## 25 利用现有实验

### 问题

你希望使与特定项目相关的数据和信息易于访问，以便进一步处理。

### 背景

在你的学术或工业生涯中，你经常会在一些数据已经收集之后才加入一个项目。在学术环境中，你可能被要求继续一位前学生的工作，他“已经在这方面做了一些事情”。同样，在工业研究的情况下，你可能正在处理一个特定的衍生项目，该项目的数据来自一个母项目。然而，更常见的是，项目层面的人员变动可能要求你根据可用数据快速了解过去的活动。

### 解决方案

迄今为止，大多数组织仍然依赖于有组织的文件夹结构方法来处理与所进行实验相关的数据。在本书剩余部分使用的示例中，我们将仔细研究一个由三种成分 A、B 和 C 组成的配方。根据定义的方案混合这些成分后，所得材料会经过不同类型的表征。实验程序的概述如图 25.1 所示。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_93_0.png)

为了以编程方式检查整个实验集的完整性，在没有数据库解决方案作为单一事实来源的情况下，将相同类型的数据分类存放在单独的文件夹中是有益的。如图 25.2 所示，建议使用包含各自结果的单组分文件夹。在示例中，一个用于实验成分，每个表征方法各一个。

https://doi.org/10.1515/9783111334608-030

![](img/7b97f048c0dcbcd71de44d33ce7170a6_94_0.png)

图 25.2：根据涉及的不同方法分别访问实验数据的文件夹结构。

以下代码行（见代码部分 25.1）从 Microsoft® Excel® 文件中解析可用的配方。以下步骤检查相应实验表征的可用性。最重要的是，成分文件中定义的配方标识符必须在其他表征类型中被识别，以便进行映射。

清单 25.1：从上述有序文件夹结构中读取实验原始数据。

```python
import pathlib
import pandas as pd

# 定义数据的基础路径
data_path = pathlib.Path().cwd().parent.parent / \
    "_Data_and_code" / "_data" / "_raw"

# 获取成分数据
compositions = pd.read_excel(
    data_path / "composition" / "composition.xlsx"
    )

# 获取 Vicat 表征数据
data_vicat = pd.read_csv(data_path / "vicat" / "vicat.csv")

# 获取应用数据
data_application = pd.read_json(
    data_path / "application" / "application.json"
    )

# 获取未处理的量热文件列表
data_calorimetry = pd.Series(
    i.name for i in (data_path / "calorimetry").iterdir()
    )

# 构建摘要表
overview = compositions[["id"]].reset_index()
# 检查对应的实验结果
overview["calorimetry"] = [
    True if data_calorimetry.str.match(i).any()
    else False for i in overview["id"]]
overview["vicat"] = [
    True if data_vicat["id"].str.match(i).any()
    else False for i in overview["id"]]
overview["application"] = [
    True if data_application["id"].str.match(i).any()
    else False for i in overview["id"]]

# 获取摘要
overview.sum()
# index                                          1540
# id            P23_X_001P23_X_002P23_X_003P23_X_004P23_X_005P...
# calorimetry                                          56
# vicat                                                 56
# application                                           56
```

正如 overview 变量所示，每个配方都有量热、Vicat 和应用数据，其成分在 *composition.xlsx* Microsoft® Excel® 文件中指定。

### 讨论

当你开始新项目时，获得这种高层次的概览尤为重要。在某些情况下，可能需要重新排序和重命名文件，以便于轻松关联，即定义不同类型实验和成分之间的关系。

> 请记住，如果适用，请让可能在同一项目上工作的同事参与进来。

数据的存储方式和文件的命名方式可能成为冲突的来源，因为有些人即使对于实验结果文件也更喜欢“有意义的名称”。他们可能更喜欢像 *A52_B19_C29* 这样的名称，而不是仅仅使用 *P23_X_001* 作为唯一标识符。对此要持开放态度：结合使用标识符（便于机器映射）和信息（增强人类可访问性）的方法可能是一个解决方案。前面的例子可以命名为 *P23_X_001_A52_B19_C29*。

### 延伸阅读

有关有组织文件夹方法的更详细讨论，请参阅 *Data Management for Natural Scientists*。¹

1 https://www.degruyter.com/document/doi/10.1515/9783110788433/html

## 26 规划实验

### 问题

你希望规划一组可能数量不多的实验，同时确保获得最大的信息增益。

### 背景

实验设计（DOE）被定义为应用统计学的一个分支，涉及受控测试的规划、执行、分析和解释，以评估控制一个或一组参数值的因素。¹ 从直观角度来看，DOE方法对于大多数接受过自然科学训练的人来说并不自然，他们通常更倾向于使用“阶梯式研究”。这一点在比较DOE与图26.1中概述的经典单变量一次（OFAT）方法时尤为明显。

以仅改变两个参数（例如化学反应的反应时间和反应温度）这一非常基础的例子为例，OFAT建议除一个参数外，其余所有参数保持不变。在这种情况下，“结果端”的任何变化，例如实验产率，都可以完全归因于被改变的那个特定参数。一方面，这在*因果关系*的明确归因方面具有积极意义。² 另一方面，OFAT方法系统地忽略了组合效应或交互效应。但仅仅因为我们在选定的实验集中不观察它们，并不意味着它们不存在。³

然而，DOE方法旨在根据系统模式同时改变多个参数。这必然意味着执行实际实验的研究人员或技术人员在控制感上有所减弱。交互效应变得比单一因果关系更为重要。但DOE也有一些积极方面：

- 与OFAT方法相比，需要执行更少的实验就能获得对给定系统相当程度的理解。
- 能够处理复杂的现实世界配方，而不是简化的模型系统，因为你可以轻松地同时改变五到八个参数。
- 能够根据已收集的实验证据预测预期结果。

¹ https://asq.org/quality-resources/design-of-experiments
² 这正是科学家们所追求的！
³ 一个经典的——或许过于简化的——这种因果交互作用的例子是咖啡的加糖。假设你有一杯咖啡。改变系统的参数是：1) 加一勺糖，2) 搅拌。单独加糖和单独搅拌都不会改变你咖啡的甜度。只有两者结合才会。使用DOE，你至少会被邀请进行这类交互实验，这可能会带来天壤之别。

https://doi.org/10.1515/9783111334608-031

![](img/7b97f048c0dcbcd71de44d33ce7170a6_97_0.png)

图 26.1：OFAT和DOE方法的并排比较。

### 解决方案

使用`dexpy`包，采用DOE方法设计实验。在我们的例子中，我们希望获得由组分A、B和C组成的三元配方的建议组成。在这类混合物中，各组分的相对含量之和为1，因此本质上我们处理的是一个双参数场景。⁴ 由于`dexpy`并非专门设计用于处理此类情况，因此需要对生成的`pd.DataFrames`进行一些调整。如图26.1所示，我们仍然会收到一份建议实验的列表。

**清单 26.1：** 使用`dexpy`为三元配方创建一组建议实验。

```python
import dexpy.optimal
from dexpy.model import ModelOrder
import pandas as pd
import numpy as np

# ensure repeatability of experiments generation
np.random.seed(15)

# define components names and limits to be used in the design
column_names = ['A', 'B']
actual_lows = {'A': 0.4, 'B': 0.1}
actual_highs = {'A': 0.65, 'B': 0.3}

# create the "optimal" design taking varying two factors (A and B)
formulation_design = dexpy.optimal.build_optimal(
    2,
    order=ModelOrder.quadratic,
    run_count=6
    )
# manually define "center points"
center_points = [
    [0.2, 0.2],
```

⁴ ... 为了便于理解的可视化。

为了可视化由`dexpy`创建的三元配方，使用了`mpltern`包来实现此类组成的三元投影。⁵ 在散点图中，每个点代表一个待制备并随后分析的目标实验组成。三角形内的位置代表了A、B和C的相对含量。

**清单 26.2：** 可视化由`dexpy`获得的三元配方建议实验。

```python
# combine the dexpy suggested "optimal" points and manually added
# center point to obtain all experiments
formulation_design = pd.concat([
    formulation_design,
    pd.DataFrame(center_points*2, columns=formulation_design.columns)
    ])

# "inform model about settings"; apply "true" column names
formulation_design.columns = column_names

# map "-1 .. 1" range to true values according to variables
# "actual_lows" and "actual_highs"
actual_design = dexpy.design.coded_to_actual(
    formulation_design,
    actual_lows,
    actual_highs
    )

# infer content of third component "C" (relative contents of
# components have to add up to 1)
actual_design["C"] = 1 - actual_design["A"] - actual_design["B"]

# discard "illegal ones" (only contents of A, B and C>=0 are allowed)
actual_design = actual_design.query("C >= 0")

# reset index to allow for appropriate color mapping
actual_design = actual_design.reset_index(drop=True)

# info
print(actual_design)

# save design to Excel
actual_design.to_excel("design.xlsx")
```

```python
# %% visualization

import matplotlib.pyplot as plt
from matplotlib import colors
import mpltern  # allows to use "projection="ternary"

# copy formulation design data
data = actual_design.copy()

# define figure
fig = plt.figure()
# initialize ternary plot
ax = fig.add_subplot(projection="ternary")

# define settings for discrete colorbar
cmap = plt.cm.viridis
norm = colors.BoundaryNorm(np.arange(-0.5, len(data)+0.5, 1), cmap.N)

# indicate compositions of formulations as scattered dots in
# ternary diagram
pc = ax.scatter(
    data.A,
    data.B,
    data.C,
    c=data.index,
    cmap=cmap, norm=norm
    )

# highlight ranges
ax.axspan(actual_lows["A"], actual_highs["A"], fc="k", alpha=0.2)
ax.axlspan(actual_lows["B"], actual_highs["B"], fc="k", alpha=0.2)

# add "equal ratio line"
ax.axline(
    [0.0, 1.0, 0.0],
    [0.4, 0.0, 0.6],
    color="k",
    )
# add info text
ax.text(0.3, 0.3, 0.4, 'equal_ratio_A:C', ha='right',
        va='center', size=8)

# set labels
ax.set_tlabel('A', size=20)
ax.set_llabel('B', size=20)
ax.set_rlabel('C', size=20)

# define title
ax.set_title("$dexpy$_Suggested_Experiments")

# define axis for color bar axis
cax = ax.inset_axes([1.05, 0.1, 0.05, 0.95], transform=ax.transAxes)
colorbar = fig.colorbar(pc, cax=cax, ticks=range(len(data)))
colorbar.set_label("Experiment_#", rotation=270, va="baseline")

# save figure
plt.savefig("dexpy_experiments.png", dpi=300, bbox_inches="tight",
            transparent=True)
```

![](img/7b97f048c0dcbcd71de44d33ce7170a6_100_0.png)

图 26.2：`dexpy`包为由组分A、B和C组成的配方建议的实验，考虑了用户定义的边界，并以常用的三元相图形式展示。

经过上述处理后，待执行实验的最终可视化结果如图26.2所示。

> 三元图入门：
- 三角形的顶点标记了纯化合物A、B和C。
- 在每条底边上，对顶点所标记的化合物不存在。在这些底边上，相应的二元混合物存在渐变过渡。
- 一个点越靠近三角形的某个顶点，该化合物的含量就越高。

在添加的*等比例 A:C*线上，A与C的比例保持恒定为0.4:0.6，即2:3。在该线的右上方，混合物是二元的，即由两种组分组成，而在左下端则是纯化合物B。介于两者之间，向初始的二元A:C混合物中添加了越来越多的组分B。

### 讨论

DOE无疑是一种（工业）科学方法，需要一些时间来适应。根据你所从事的领域，进行尽可能少的实验以确保最大信息增益的重要性或多或少有所不同。在生产型环境中，一个实验可能意味着占用，比如说，六个人一天的时间，并生产出10吨不可销售的产品，你肯定会比在传统的研发型环境中更仔细地思考其必要性，在后者中，多生产一个配方可能只需要一个人15分钟的时间和可忽略不计的额外原材料成本。

从这个意义上说，作为研发科学家，我们处于一个有利的位置，可以将实验设计（DOE）作为额外的灵感来源或待进行实验集的建议清单。你还可以舍弃某些建议的实验，从而牺牲所得模型的部分预测能力，但同时也可以添加你所选DOE工具未预见到的其他实验。毕竟，后续的分析将从额外的数据点中受益。这对于重复实验以获得重复性估计尤其如此。

### 延伸阅读

其他支持DOE的Python包有DoEgen⁶和doepy。⁷
也有许多使用DOE方法的商业软件解决方案可用。在工业研究中最受欢迎的包括JMP⁸和MODDE。⁹这些软件包的优势无疑在于，它们允许通过复杂的图形用户界面（GUI）以高度用户友好的方式进行更精细的调整。
*实验设计与分析手册*¹⁰中详细概述了优化实验设计和分析所需的工具。

6 https://pypi.org/project/DoEgen/
7 https://pypi.org/project/doepy/
8 https://www.jmp.com/en_us/home.html
9 https://www.sartorius.com/en/products/process-analytical-technology/data-analytics-software/doe-software/modde
10 https://www.routledge.com/Handbook-of-Design-and-Analysis-of-Experiments/Dean-Morris-Stufken-Bingham/p/book/9780367570415

## 27 结合使用现有和计划中的实验

### 问题

你希望基于（或在）已有的表征结果获得额外的见解。

### 背景

延续概念26中概述的案例，其中使用dexpy包获得了由A、B和C组分组成的三元混合物的配方组成，可能会出现以下情况：假设之前创建的某个混合物被确定为满足第一组“技术”标准。在与潜在客户进行一些测试运行后，发现需要进一步修改以满足某些先前未知的关于颜色和储存稳定性的约束。基于现有的专业知识，一位同事决定添加另外两种化合物X和Y，以少量添加来抵消这些不良影响，从而增加了额外的复杂性。本质上，原来的三元配方变成了五组分混合物，如图27.1所示。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_102_0.png)

但这是否意味着之前对三元系统的实验对更新后的问题没有价值？当然不是。三元混合物可以被视为五组分混合物的“简单情况”，其中组分X和Y的相对含量设为零。从这个角度来看，我们一直在收集五组分配方的实验数据。挑战在于将这种理解转化为以下代码行。

### 解决方案

基于已为三元混合物进行的实验来理解五组分系统的关键在于：

- 将现有实验“重写”为新的“更广泛”的实验。
- 通过DOE包生成一组新的建议实验。我们再次使用dexpy（如概念26中介绍的）。
- 根据相似性标准，筛选出被认为不相关或与现有实验重复的建议实验。

建议的流程如代码清单27.1所示。一个重要的步骤是确定两个实验在组成上有多“不同”。这就是*距离度量*的用武之地。这个术语指的是函数，它确定一个值来描述*n*维空间中观测值之间的成对差异，表示为一个非负实数。简单来说，它允许我们回答这类问题：*配方4号与配方8号的差异用单个数字表示是多少？这个差异比配方5号和16号之间的差异大还是小？*

**清单27.1：** 通过dexpy将现有的三组分配方升级为五组分配方。

```python
import pandas as pd
import numpy as np
import dexpy
from scipy.spatial.distance import pdist, squareform

# parse available ternary mixtures
compositions_3 = pd.read_excel("design.xlsx", usecols="B:D")

# "upgrade" three component to five component formulation
compositions_5 = compositions_3.copy()
compositions_5[["X", "Y"]] = 0

# determine concentration ranges taking into account maximum
# additions of components X and Y
compositions_5_max = compositions_5.copy()
# assume maximum addition of X to be 0.1
compositions_5_max["X"] = 0.1
# assume maximum addition of Y to be 0.2
compositions_5_max["Y"] = 0.2

# within a "formulation", relative contents add up to 1
compositions_5_max = compositions_5_max.div(
    compositions_5_max.sum(axis=1), axis=0
)

# "describe" rescaled formulations to get inputs for DOE
limits = compositions_5_max.describe().loc[["min", "max"],:]

# ensure repeatability of experiments generation
np.random.seed(15)

# define components names and limits to be used in the design
column_names = ['A', 'B', 'X', 'Y']
actual_lows = {
    'A': limits.at["min", "A"],
    'B': limits.at["min", "B"],
    'Y' : 0,
    'X' : 0
    }
actual_highs = {
    'A': limits.at["max", "A"],
    'B': limits.at["max", "B"],
    'Y' : limits.at["max", "Y"],
    'X' : limits.at["max", "X"],
    }

# create the "optimal" design taking varying two factors (A and B)
formulation_design = dexpy.optimal.build_optimal(
    len(column_names),
    order=dexpy.model.ModelOrder.quadratic,
    run_count=15
    )

# "inform model about settings"; apply "true" column names
formulation_design.columns = column_names

# map "-1 .. 1" range to true values according to variables
# "actual_lows" and "actual_highs"
proposed_design = dexpy.design.coded_to_actual(
    formulation_design,
    actual_lows,
    actual_highs
    )

# infer content of third component "C" (relative contents of
# components have to add up to 1)
proposed_design["C"] = 1 - proposed_design["A"] - \
    proposed_design["B"] - proposed_design["X"] - \
    proposed_design["Y"]

# discard "illegal ones" (only contents of A, B and C >= 0
# are allowed)
proposed_design = proposed_design.query("C>=0")

# reset index to allow for appropriate color mapping
proposed_design = proposed_design.reset_index(drop=True)

# info
print(proposed_design)

# combine proposed design and already existing 3 component design
overall_design = pd.concat([
    compositions_5,
    proposed_design
    ]).reset_index(drop=True)

# info
print(overall_design)

# save results
overall_design.to_excel("design_5_components.xlsx", index=False)

# calculate euclidian difference between individual experiments?
# how much are they distinct?
distances = pdist(overall_design.values, metric='euclidean')
dist_matrix = pd.DataFrame(squareform(distances))

# restrict to most distinct
helper = dist_matrix.iloc[:8,8:][dist_matrix > 0.45]. \
    dropna(axis=1, how="all")

# info
print(
    "Most distinct experiments to legacy experiments:",
    "_".join([str(i) for i in helper.columns])
    )
```

> 查看dist_matrix变量，并比较初始三元配方与基于其构建的前五个五组分配方之间的差异。¹

### 讨论

这里描述的“混合物中的混合物”场景在工业研究环境中相当常见。很多时候，配方能力，即这些组分是什么以及如何混合，是整个公司成功与失败的关键。²

显然，这种游戏也可以反过来玩。一个配方项目可以从混合开始，例如，将一种溶剂、一种抗氧化剂和十种不同类型的硬化剂作为筛选研究。为了简化制造，一个工艺要求可能是将配方中使用的硬化剂数量限制在某个阈值。假设筛选出的硬化剂组分的组成（以“足够精确的水平”；这涉及到领域和专业知识）可以从产品信息或分析中获得，那么进行的实验可以被重写：在这种情况下，最终配方中的化合物数量可以减少，假设筛选出的硬化剂本身由相同组分以不同相对比例组成。在这种情况下，深入一个层次有助于减少实验集的表观复杂性。从某种意义上说，科学家的任务是找到尽可能简单的实验表示，以便提取最大的见解。

1 例如，使用命令 dist_matrix.head(8).median().plot(kind="bar")。
2 只需回想一下可口可乐那著名的配方。

### 延伸阅读

除了使用数值选项构建实验设计外，dexpy 包还允许您考虑分类数据。³

³ https://statease.github.io/dexpy/example-coffee.html

## 收集实验数据 / 实验室工作阶段

我们正稳步但缓慢地迈向“真正的”动手实验室工作领域。除了准备性工作，我们将更关注与许多表征方法（如光谱学、热分析和湿化学分析，仅举几例）相关的、数据密集型的任务。最终，您将得到一个单独的结果文件或一个数据库系统中的条目。这可能由设备制造商提供的软件、您的研究所或公司提供的解决方案，或许可的第三方解决方案来协助完成。无论哪种方式，为了将您在实际获得的实验数据上的领域和专业知识融入其中，您需要能够对其进行“处理”。

能够简单地使用现有的解决方案，即处理特定任务的 Python 包，当然是更方便的情况（参见概念 28）。

如果您不知道现有的解决方案，并且在您可用的公共或私有软件包索引中也找不到合适的解决方案，那么您别无选择，只能构建所需的解决方案，以高效且——最重要的是——可重复的方式执行您期望的工作流程（参见概念 29）。

以下将描述这两种场景。

## 28 使用专用模块——利用现有资源

### 问题

您已从特定类型的分析仪器收集了一组基于文件的实验原始数据，并且心中有特定的分析类型。制造商提供的软件包不允许对生成的结果进行科学分析，而仅设计用于控制机器设置和实验程序。

### 背景

令众多科学家和分析从业者惊讶和震惊的是，分析仪器附带的标准软件通常不允许从“典型”结果中提取用户指定的特征。当然，上述典型形状可能因供应商销售仪器的应用领域不同而有或多或少的差异。尽管如此，这仍然是许多方面大量变通方法和手动工作的来源。即使软件提供了某种类型的分析并且制造商也打算如此，但以合理、用户友好且吸引人的方式跨一组实验（例如在概念 26 中创建的配方集）比较这些参数的能力，往往无法开箱即用。

为了克服这种分析和可视化能力的不足，大多数研究人员依赖于大量手动工作和或多或少发展的 Microsoft® Excel® 技能的结合。

### 解决方案

导航到 https://pypi.org/，并尝试根据各自的描述和提供的关键词，识别一个满足您要求的软件包。假设我们收集了实验热流热量测定结果，¹ 可能提供的合适搜索词是方法名称和设备制造商。图 28.1 显示了 Python 软件包索引（PyPI）主页的截图。

当您运行搜索时，您将获得一个按相关性排序的软件包列表，因为搜索引擎是这样假设的。请准备好*不会*找到您最终将使用的解决方案作为顶级结果（参见图 28.2）。

¹ 例如，使用来自 https://www.tainstruments.com/new-tam-air/ 的工具

https://doi.org/10.1515/9783111334608-034

![](img/7b97f048c0dcbcd71de44d33ce7170a6_110_0.png)

图 28.1：PyPI 主页的截图。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_110_1.png)

图 28.2：PyPI 上的关键词搜索。

根据软件包与您正在寻找的关键词的匹配程度，它将在列表中出现得更高或更低。此外，考虑安装多个旨在解决您心中任务的软件包，并遵循您选择的软件包附带的——希望提供的——示例。在本例中，我们将继续使用 tainstcalimetry 包，其主页如图 28.3 所示。

按照那里建议的示例用法，第一步是定义实验原始数据的本地路径。解析结果后，它们可用于进一步的绘图和分析任务，如代码部分 28.1 所述。

清单 28.1：使用 tainstcalimetry 进行基本绘图和分析。

```python
import TAInstCalorimetry.tacalorimetry as ta

# intialize "Measurement" object
measurements = ta.Measurement(
    folder="data", show_info=True, auto_clean=False
)

# plot
measurements.plot()
# set axes limits in plot
ta.plt.ylim(0, 3)
ta.plt.xlim(0, 48)
# show plot
ta.plt.show()

# get peaks
peaks = measurements.get_peaks(
    show_plot=False,
    cutoff_min=60,
)

# plot
measurements.plot()
# get axes for further modification
ax = ta.plt.gca()

# set axis limitis
ax.set_ylim(0,3)
ax.set_xlim(0, 15)

# loop plots and get corresponding peaks
for line in ax.lines:
    # get label
    label = line.get_label()
    # get color
    color = line.get_color()
    # plot vertical incator line in matching color
    ax.axvline(
        float(peaks[peaks["sample_short"] == label]["time_s"])/3600,
        color=color,
        linewidth=0.5
    )

# save plot
ta.plt.savefig("plot.png", dpi=300, bbox_inches="tight")
```

![](img/7b97f048c0dcbcd71de44d33ce7170a6_111_0.png)

图 28.3：PyPI 上 taintscolorimetry 包的主页。

基本绘图允许您仅用几行代码即可比较收集的实验数据。峰值位置的评估也是如此。上面的大部分代码实际上致力于根据心中的想法指定绘图：并排比较样品，并指示识别出的峰值位置（参见图 28.4）。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_112_0.png)

### 讨论

由于这些“辅助”软件包在撰写本文时是由研究人员而非实际仪器制造商提供的，因此在 PyPI 上针对同一分析仪器提供多个软件包的情况相当常见。因此，您可能需要付出一些努力来识别最适合您需求的那个。此外，不要害怕直接联系 PyPI 上项目主页上列出的维护者（除非他们在项目页面上明确表示不希望被联系）。他们中的许多人会很高兴收到进一步的意见，并会感谢额外贡献者的支持。

### 延伸阅读

与常见分析设备相关的可用软件包包括：

- aprheology² 允许处理来自 Anton Paar 流变仪的实验结果。³
- bruker-utils⁴ 是一个函数模块，用于在 Python 中轻松处理 Bruker NMR 数据。
- tainstcalorimetry⁵ 允许与 TAM Air 量热计的实验结果文件进行接口。

² https://pypi.org/project/aprheology/
³ https://www.anton-paar.com/us-en/products/group/rheometers/
⁴ https://pypi.org/project/bruker-utils/
⁵ https://pypi.org/project/tainstcalorimetry/

## 29 使用专用模块——构建缺失的部分

### 问题

您已从特定类型的分析设备收集了一组基于文件的实验原始数据，并且心中有某种分析类型。供应商提供的软件包不允许对生成的结果进行科学分析*并且*（与概念 28 相反）您找不到一个提供足够便利性来处理与此类实验原始数据相关的日常任务的 Python 包。

### 背景

令众多科学家和分析任务从业者惊讶和震惊的是，分析设备附带的标准软件通常不允许从“典型”结果中提取用户指定的特征。当然，上述典型形状可能因供应商销售仪器的应用领域不同而有或多或少的差异。尽管如此，这仍然是许多方面大量变通方法和手动工作的来源。即使软件提供了某种类型的分析并且制造商也打算如此，但以合理、用户友好且吸引人的方式跨一组实验（例如在概念 26 中创建的配方集）比较这些参数的能力，往往无法开箱即用。

为了克服这种分析和可视化能力的不足，大多数研究人员依赖于手动工作和或多或少发展的 Microsoft® Excel® 技能的结合。

### 解决方案

结合现有 Python 包的功能，以实现您期望的“所见即所得”的能力。就自然科学数据而言，这些任务通常可以简化为以下步骤：

- 将表格实验数据提取到 pd.DataFrame
- 从该 pd.DataFrame 中提取，即挑选特征值，和/或
- 从 pd.DataFrame 中提取更多参数，这些参数本身无法访问，而是依赖于更专门的分析，例如使用 scipy 和/或 lmfit 包。

代码部分 29.1 介绍了基于人工创建的结果文件执行“获取数据”和“获取峰值”任务的脚本。

https://doi.org/10.1515/9783111334608-035

#### 29.1 将脚本构建为实现 `get_data` 函数的第一步。

```python
import pathlib
import pandas as pd
import matplotlib.pyplot as plt

# path to file
data_path = pathlib.Path().cwd() / "calorimetry"

# pick one file
data_file = next(data_path.iterdir())

# parse file
data = pd.read_excel(data_file)

# plot
data.plot(x="time_s")
```

根据代码部分 29.2，下一步是定义 `get_data` 和 `get_peaks` 函数。

#### 29.2 定义 `get_data` 和 `get_peaks` 函数。

```python
# convert script to function
def get_data(file : pathlib.Path, show_plot : bool = True):
    """
    read experimental heat flow calorimetry data form file and
    return as pd.DataFrame

    Parameters
    ----------
    file : pathlib.Path
       DESCRIPTION.
    show_plot : bool, optional
       DESCRIPTION. The default is True.

    Returns
    -------
    data : TYPE
       DESCRIPTION.

    """
    # info
    print(file.name)

    # parse file
    data = pd.read_excel(file)

    if show_plot:
        # plot
        data.plot(x="time_s", label=file.name)

    # return
    return data
```

```python
def get_peak(file : pathlib.Path, show_plot : bool = True):
    """
    read experimental heat flow calorimetry data form file and
    return indication for peak position.

    Parameters
    ----------
    file : pathlib.Path
        DESCRIPTION.
    show_plot : bool, optional
        DESCRIPTION. The default is True.

    Returns
    -------
    TYPE
        DESCRIPTION.
    TYPE
        DESCRIPTION.

    """

    # get data
    data = get_data(file)

    # add file name to peak
    data["file"] = file

    # get index corresponding to maximum heat flow
    idxmax = data["normalized_heat_flow_w_g"].idxmax()

    if show_plot:
        # plot
        data.plot(x="time_s", label=file.name)
        # add indicator line
        plt.axvline(data.at[idxmax, "time_s"], color="red", alpha=0.5)

    # return peak "position" a.k.a. time and "maximum row"
    return data.at[idxmax, "time_s"], data.loc[idxmax,:]
```

总之，定义的函数将在代码部分 29.3 中使用。

#### 29.3 使用上述定义的 `get_data` 和 `get_peaks` 函数。

```python
# initialize generator based on the directory
files = data_path.iterdir()

d1 = get_data(next(files))
d2 = get_peak(next(files))

# %% get list of peaks

# init list
peaks_list = []

# loop files
for file in data_path.iterdir():
    # info
    print(file)
    # get peak info
    _, this_peak = get_peak(file, show_plot=False)
    # add to "results list"
    peaks_list.append(this_peak)

# compile peaks list to DataFrame
peaks = pd.DataFrame(peaks_list)

# info
print(peaks)
```

### 讨论

如果你费心创建了诸如上述 `get_data` 和 `get_peaks` 这样的实用工具，非常感谢能在你（可信的）网络内分享它们（参见概念 45）。

> 为了测试你的函数的功能，建议将它们转移到一个新的模块（即文件）并在本地安装。因此，
- 使用 `poetry new` 初始化新包，
- 将之前的脚本复制并转移到包内的一个或多个模块中，
- 使用 `pip install -e .` 在本地安装该包，
- 可选地，使用 `poetry build` 在本地构建该包以便分享。

### 延伸阅读

基于这个想法，概念 28 中引用的包已经被创建。

## 实验结果的可视化

为了在介绍各种绘图选项时同时提供 *数据* 和 *信息*，以下脚本（分别为代码部分 29.1 和代码部分 29.2）已被编制。它们用于将 *干净的* 数据收集到 Microsoft® Excel® 文件中，以便于绘图。

#### 29.1 从多个源文件收集实验 *数据* 以进行进一步处理和可视化。

```python
import pathlib
import pandas as pd
from mycalohelpers import basics

# data base path
path_data = pathlib.Path().cwd().parent / "_data" / "_raw"

# init list of dataFrames
list_df_calo = []

# collect calorimetry data
for file in (path_data / "calorimetry").iterdir():
    # info
    print(file.name)
    # get data
    this_calo_data = basics.get_data(file)
    # add file information
    this_calo_data["experiment"] = file.stem  # filename w/o extension
    # append data to list
    list_df_calo.append(this_calo_data)

# compile calorimetry data
data_calorimetry = pd.concat(list_df_calo)

# get calorimetry raw data
data_vicat = pd.read_csv(
    path_data / "vicat" / "vicat.csv",
    ).iloc[:,1:]

# save "cleaned" data

# define path to "cleaned" data
path_data_cleaned = path_data.parent / "_cleaned"

# make folder if it doesn't exist
if not path_data_cleaned.exists():
    # make the folder
    path_data_cleaned.mkdir()

# write cleaned data to this folder
data_calorimetry.to_excel(
    path_data_cleaned / "calorimetry.xlsx", index=False)
data_vicat.to_excel(path_data_cleaned / "vicat.xlsx", index=False)
```

#### 29.2 从多个源文件收集信息以进行进一步处理和可视化。

```python
import pathlib
import pandas as pd
from mycalohelpers import basics

# data base path
path_data = pathlib.Path().cwd().parent / "_data" / "_raw"

# init list of dataFrames
list_df_calo = []

# collect calorimetry data
info_application = pd.read_json(
    path_data / "application" / "application.json"
    )

# collect calorimetry information
# init list of dataFrames
list_info_calo = []

# collect calorimetry data
for file in (path_data / "calorimetry").iterdir():
    # info
    print(file.name)
    # get data
    _, this_calo_info = basics.get_peak(file, show_plot=False)
    # add file information
    this_calo_info["id"] = file.stem  # file name without extension
    # append data to list
    list_info_calo.append(this_calo_info)

# compile calo info
info_calo = pd.concat(list_info_calo)

# drop filename column
info_calo = info_calo.drop(columns=["file"])

# %% combine all parameters

parameters = pd.merge(
    left=info_application,
    right=info_calo,
    left_on="id",
    right_on="id"
    )


# define path to "cleaned" data
path_info_cleaned = path_data.parent.parent / "_parameters"

# make folder if it doesn't exist
if not path_info_cleaned.exists():
    # make the folder
    path_info_cleaned.mkdir()

# write cleaned data to this folder
parameters.to_excel(
    path_info_cleaned / "parameters.xlsx", index=False)
```

## 30 matplotlib 的简洁性

### 问题

你希望以一种简单的方式表示实验数据和信息，同时允许高度的自定义。

### 背景

以一种“有意义”的方式可视化实验结果，可能是自然科学家 *最* 重要的任务之一，因为一组引人注目的视觉效果是有效传达你发现的方式。科学期刊可能设定了最高的标准，只有经过彻底验证和同行评审的研究才能提供给更广泛的受众。

但这真的是科学工作的主要部分吗？大多数可视化和绘图都是在实验完成后“即时”进行的，以获得对测量有效性的印象。一切是否按计划进行？机器是否有问题？是否使用了正确的设置？这些是收到新的实验结果时经常首先提出的问题。

一旦满足了这些标准，典型的下一步是比较多个实验。样品 A 与样品 B 相比如何？从样品 A 到 D 的系列中是否存在趋势？为什么样品 C 与模式存在偏差？

你希望能够高效且高质量地执行这些常规绘图任务，而无需将数据从一个文件复制到另一个文件，以便根据你的特定偏好比较结果并进行可视化。

### 解决方案

使用正确排序的数据和 `matplotlib` 包来可视化你的结果，如代码部分 30.1 所示。`matplotlib` 的基本功能是 `plot`。它接受要绘制的数据点和许多允许自定义的额外关键字。这里我们将遍历所有样本，选择其中一些，并根据它们的身份自定义绘图。

#### 30.1 使用 `matplotlib` 进行自定义可视化。

```python
import pathlib
import pandas as pd
import re
import matplotlib.pyplot as plt
import datetime

# get calorimetry data
```

https://doi.org/10.1515/9783111334608-037

## 106 — matplotlib 的简洁性

```python
data = pd.read_excel(pathlib.Path().cwd().parent.parent /
    "_Data_and_code" / "_data" / "_cleaned" / "calorimetry.xlsx"
    )

# %% plot

for sample_name, sample_data in data.groupby(by="experiment"):
    # restrict plotting to some samples 4, 7, 9, 13
    if not re.match(".*((04)|(07)|(09)|(13))$", sample_name):
        # go to next experiment
        continue

    # define specific appearance for a "reference", here #09
    if sample_name == "P23_X_009":
        # set linestyle
        linestyle="--"  # dashed
        color="gray"
    else:
        # default linestyle
        linestyle="-"  # solid
        color=None

    # info
    print(sample_name)

    # plot
    plt.plot(
        sample_data["time_s"]/60,  # -> [min]
        sample_data["normalized_heat_flow_w_g"]*1000,  # -> [mW/g]
        label=sample_name,
        linewidth=1,
        linestyle=linestyle,
        color=color
        )

# add range
plt.axvspan(0, 15, color="gray", alpha=0.2)

# indicative line
plt.axvline(20, color="red", alpha=0.2)
# add text
plt.text(21, 5, "Assumed_end_of\nequilibration",
         size=8, verticalalignment="top")

# add legend
plt.legend(frameon=False)

# set limit
plt.xlim(left=0)

# add labels
plt.xlabel("Time_/_[min]")
plt.ylabel("Normalized_Heat_Flow_/_[mW/g]")

plt.text(
    1, -0.25,
    f"Timestamp:_{datetime.date.today()}",
    transform=plt.gca().transAxes,
    ha="right",
    size=8,
    color="gray",
    style="italic"
    )

# save figure
plt.savefig("plot.png", dpi=300, bbox_inches="tight")
```

生成的图表也可以保存为多种格式，用于文档记录和/或出版（参见图 30.1）。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_122_0.png)

**图 30.1：** 实验热流热量测定结果的并排比较，包括一条视觉上明显的（虚线）引导线。

强大的自定义选项带来的好处，是以（一些）代码冗长为代价的，相较于其他绘图库。

### 讨论

matplotlib 的灵活性和大量选项是以复杂性为代价的。与其他绘图库（参见概念 32 和概念 33）相比，要实现*一个*可视化效果需要编写许多行代码。从另一个角度看，你需要这么多行代码才能获得你心中*那个*可视化效果，因为 matplotlib 高度精确且可定制。作为一名自然科学工作者，我认为学习它非常值得，因为它允许你生成即时图表和出版级质量的图表。

### 延伸阅读

要了解 matplotlib 提供的可能性概览，请参阅其*图库*，¹ 这是一个宝贵的资源。

¹ https://matplotlib.org/stable/gallery/index.html

## 31 创建自定义 matplotlib 样式

### 问题

你希望所有 matplotlib 图表（以及基于该绘图库构建的图表）都按照定义的指南进行样式化。

### 背景

如概念 30 所述，matplotlib 提供了巨大的灵活性，但代价是代码有些冗长。如果没有合适的辅助工具，在较长时间内保持图表的“正确”，即一致的格式，本身就是一个挑战。

这起初可能看起来不那么重要，但请记住，这类视觉干扰会累积。最终，如果你迷失在整理视觉杂乱中，识别关键的实验效应可能会变得更加困难。

### 解决方案

为了节省你配置的时间，例如标签位置、默认字体和大小等，还有一个选项是添加自定义的 *mplstyle* 类型的 matplotlib 样式文件。在此文件中，可以配置在线模板文件中定义的任何参数。¹ 此类文件的示例见代码清单 31.1。

**清单 31.1：** 用于配置 matplotlib 可视化外观的 *mplstyle* 文件示例。

```python
# Plot settings
axes.titlesize : 18
axes.labelsize : 12
lines.linewidth : 1.5
lines.markersize : 10
xtick.labelsize : 10
ytick.labelsize : 10
axes.prop_cycle : cycler(color=['c', 'm', 'y', 'k'])
axes.facecolor : white
axes.edgecolor : gray
axes.labelcolor : (0.07843, 0.42745, 0.98431, 1.0)  # light blue
axes.spines.top : False
axes.spines.right : False
xtick.color : gray
ytick.color : gray
```

¹ https://matplotlib.org/stable/tutorials/introductory/customizing.html

https://doi.org/10.1515/9783111334608-038

要使名为 p23 的新样式在我们的图表中可用，我们需要将其移动到 matplotlib 的配置目录并重新加载样式库。一旦可用，我们可以按照代码清单 31.2 中的描述检查新可用的样式。

**清单 31.2：** 使用 matplotlib 进行自定义可视化。

```python
import pathlib
import pandas as pd
import re
import matplotlib
import matplotlib.pyplot as plt
import datetime
import shutil

# %% make the stylefile available

# define path to stylefile
stylefile = pathlib.Path().cwd() / "p23.mplstyle"

# add user defined styles folder
config_path = pathlib.Path(matplotlib.get_configdir()) / "stylelib"
# make path if it does no exist
if not config_path.exists():
    # make path
    config_path.mkdir()

# copy user defined stylefile to matplotlib config directory
shutil.copy(
        str(stylefile),
        str(config_path / stylefile.name)
        )

# reload the libary
matplotlib.style.reload_library()

# show available styles
for style in matplotlib.style.available:
    # show
    print(style)
```

使用或更确切地说应用新可用的样式 p23，就像按照代码清单 31.3 设置 matplotlib 样式一样简单。

**清单 31.3：** 使用 matplotlib 进行自定义可视化。

```python
# apply the style
plt.style.use(["p23"])
```

除了样式选择和将 p23 样式添加到 matplotlib 样式库的初始工作外，该脚本与概念 30 相比没有变化。生成的图表如图 31.1 所示。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_126_0.png)

图 31.1：使用自定义 p23 matplotlib 样式的热流热量测定曲线概览。

### 讨论

使用 matplotlib 样式配置图表外观是在项目内保持一致性的便捷方式。请注意，可以将多个可用样式作为 Python 列表提供给 matplotlib.style.use 函数。结果，为一个样式指定的关键字会被为下一个样式指定的关键字覆盖。因此，更改函数中声明的样式的顺序可能会影响图表在某些方面的最终外观。

> 尝试添加 bmh 样式作为格式化默认值的额外来源。更改所提供样式的顺序，并通过 matplotlib.style.available 属性检查可用选项。

### 延伸阅读

matplotlib 的图库² 提供了其可用选项的概览，这是一个宝贵的资源。

SciencePlots 包³ 配置 matplotlib 以根据主要科学期刊的要求生成图表。

² https://matplotlib.org/stable/gallery/index.html
³ https://pypi.org/project/SciencePlots/

## 32 seaborn 的便捷性

### 问题

你想要快速表示实验数据和信息，并愿意牺牲一些自定义选项。

### 背景

通常，比较实验数据是进一步评估的第一步。因此，你可能希望将最新的实验数据集与所有来自相同类型实验程序的数据进行比较，或者你可能希望将比较限制在选定的数据中。在这两种场景中，执行基本绘图任务的能力将为你节省大量时间。

### 解决方案

使用正确排序的数据和 seaborn 来可视化你的结果，如代码清单 32.1 所示。seaborn 包在依赖*长数据格式*时效果最佳，即符合我们自然科学工作者的期望和需求。¹ 在此格式中，所有表格数据被格式化为包含一个数值列和一个或多个表示数值上下文的列。在我们的示例中，归一化热流数据列代表数值列，实验列定义了这些值的上下文。

**清单 32.1：** 使用 seaborn 包进行可视化。

```python
import pathlib
import pandas as pd
import re
import matplotlib.pyplot as plt
import datetime
import seaborn as sns

# mpl style also influences seaborn plot
plt.style.use(["p23"])

# get calorimetry data
data = pd.read_excel(pathlib.Path().cwd().parent.parent /
    "_Data_and_code" / "_data" / "_cleaned" / "calorimetry.xlsx"
    )

# scale data
```

<sup>1</sup> https://en.wikipedia.org/wiki/Wide_and_narrow_data

https://doi.org/10.1515/9783111334608-039

## 32 Seaborn

```python
data["Time_/_[min]"] = data["time_s"]/60
data["Normalized_Heat_Flow_/_[W/g]"] = \
    data["normalized_heat_flow_w_g"]*1000

# plot
sns.lineplot(
    data=data[data["experiment"].str.match(".*((04)|(07)|(09)|(13))$")],
    x="Time_/_[min]",
    y="Normalized_Heat_Flow_/_[W/g]",
    hue="experiment"
    )

# add range
plt.axvspan(0, 15, color="gray", alpha=0.2)

# indicative line
plt.axvline(20, color="red", alpha=0.2)
# add text
plt.text(21, 5, "Assumed_end_of\nequilibration", size=8,
         verticalalignment="top")

# add legend
plt.legend(frameon=False, title="Experiment_ID",
           title_fontsize="small", alignment="left")

# set limit
plt.xlim(left=0)

# add text
plt.text(
    1, -0.25,
    f"Timestamp:_{datetime.date.today()}",
    transform=plt.gca().transAxes,
    ha="right",
    size=8,
    color="gray",
    style="italic"
    )

# save figure
plt.savefig("plot.png", dpi=300, bbox_inches="tight")
```

生成的图表如图 32.1 所示。

### 讨论

Seaborn 众多开箱即用的功能是以牺牲一定的自定义体验为代价的。然而，与其他绘图库（参见概念 30 和概念 33）相比，只需几行代码就能实现令人印象深刻的可视化效果。如果要显示的数据符合所需的“长”格式，并且目标图表接近内置的可用图表类型，情况确实如此。为了弥补自定义体验的不足，可以使用 matplotlib 进一步修改 seaborn 图表。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_129_0.png)

图 32.1：使用 seaborn 包可视化热流热量测定曲线。

此外，之前定义的 matplotlib 样式也可用于自定义 seaborn 图表的外观。

### 延伸阅读

要了解 seaborn 提供的各种可能性，请参阅其*图库*，<sup>2</sup> 这是一个宝贵的资源。

## 33 plotly 的交互性

### 问题

你希望以交互式和快速的方式呈现实验数据和信息，并愿意牺牲一些自定义选项。

### 背景

通常，比较实验数据是进一步评估的第一步。例如，你可能希望将最新获得的一组实验数据与同一类型实验程序的所有数据进行比较，或者你可能希望将比较限制在选定的数据范围内。在这两种情况下，执行基本绘图任务的能力将为你节省大量时间。

### 解决方案

使用正确排序的数据和 plotly 包¹，以交互式方式可视化你的结果，如代码段 33.1 所示。

**清单 33.1：** 使用 plotly 进行可视化。

```python
import pathlib
import pandas as pd
import plotly.express as px

# get calorimetry data
data = pd.read_excel(pathlib.Path().cwd().parent.parent /
    "_Data_and_code" / "_data" / "_cleaned" / "calorimetry.xlsx"
    )

# scale data / unit conversion
data["Time_/_[min]"] = data["time_s"]/60
data["Normalized_Heat_Flow_/_[W/g]"] = \
    data["normalized_heat_flow_w_g"]*1000

# make lineplot
fig = px.line(
    data[data["experiment"].str.match(".*((04)|(07)|(09)|(13))$")],
    x="Time_/_[min]",
    y="Normalized_Heat_Flow_/_[W/g]",
    color="experiment",
    title="Overview_line_plot",
    markers=True,
    symbol="experiment",  # symbols by experiment
    )

# save figure as interactive html
fig.write_html("plot.html")

# save figure as png (requires the "kaleido"-package)
fig.write_image("plot.png")
```

> ¹ https://pypi.org/project/plotly/

https://doi.org/10.1515/9783111334608-040

使用 plotly 或其更底层的接口 plotly-express 的真正好处在于，只需几行代码就能创建交互式图表。为了保持图 33.1 中所示的交互性（其中单个查看器可以定义检查哪些实验和哪些区域），可以将 plotly 图形导出为超文本标记语言（HTML）格式，该格式可由 Google Chrome、Microsoft Edge 等浏览器应用程序打开。在示例中，未选中的实验在图例中以灰色显示。此外，将鼠标指针悬停在各个绘图线上，将在信息框中突出显示相应数据点的特征。有多种选项可用于配置交互级别和作为悬停文本显示的信息。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_131_0.png)

**图 33.1：** plotly 图形的交互式图像导出为 HTML 文件。将鼠标悬停在曲线上可提供有关测量点的附加信息。单击右侧的图例条目可以显示或隐藏与单个样本相关的曲线。

此外，seaborn 允许你将图表保存为静态图像，如图 33.2 所示。

概览折线图

![](img/7b97f048c0dcbcd71de44d33ce7170a6_132_0.png)

图 33.2：plotly 图形的静态图像导出。

### 讨论

plotly 众多开箱即用的功能是以牺牲一定的自定义体验为代价的。然而，与其他绘图库（参见概念 30 和概念 32）相比，只需几行代码就能实现令人印象深刻的交互式可视化效果。如果你要显示的数据符合所需格式，并且目标图表接近内置的可用图表类型，情况确实如此。

### 延伸阅读

要了解 plotly 提供的各种选项，请参阅其图库，² 这是一个宝贵的资源。

² https://plotly.com/python/

## 34 表示多维数据

### 问题

你希望以可视化方式表示多维实验数据。

### 背景

以易于理解的方式呈现多维数据是配方化学领域的关键挑战之一。要显示的数据的一端是某种混合物的选定组成。在当前示例中，该混合物根据一组特定的方法进行表征（在我们的案例中，确定了粘度、最大拉拔力以及峰位置和相应归一化热流的热流热量测定特性），如图 34.1 所示。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_133_0.png)

这里，为了论证，我们有三个初始确定的值（也称为输入）和四个测量或得到的参数（也称为输出）。在更现实的设置中，独立定义的输入和得到的输出的数量可能要大得多。除了这些数值上可用的数字之外，你可能心中对*因果关系*有某些假设。例如，两种组分的比例可能与实验确定的特性相关。

### 解决方案

plotly 包¹ 的 parallel_coordinates 函数提供了一种便捷的方式来可视化多维数据，可以交互式地（如果保存为 HTML）可视化数据。

¹ https://pypi.org/project/plotly/

https://doi.org/10.1515/9783111334608-041

如 34.1 所示可视化你的结果。派生的特性，例如组分的浓度比，可以作为附加列添加到 pd.DataFrame 中。

**清单 34.1：** 使用 parallel_coordinates 可视化多维数据。

```python
import pathlib
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import plotly.express as px
import seaborn as sns

# get composition
composition = pd.read_excel(pathlib.Path().cwd().parent.parent /
    "_Data_and_code" / "_data" / "_raw" / "composition" /
    "composition.xlsx",
    usecols="B:E"
    )

# get parameters
parameters = pd.read_excel(pathlib.Path().cwd().parent.parent /
    "_Data_and_code" / "_parameters" / "parameters.xlsx"
    )

# combine composition and parameters to "data"
data = pd.merge(composition, parameters)

# show columns
for c in data.columns:
    print(c)

# add more columns for hypothesis testing
data["A:B"] = data["A"]/data["B"]
data["A:C"] = data["A"]/data["C"]
data["B:C"] = data["B"]/data["C"]

# configure and save plot
# parallel coordinates plot
fig = px.parallel_coordinates(
    data,
    color="normalized_heat_flow_w_g", # color by heat flow
    dimensions=[ # select columns (order left to right maintained)
        "A",
        "C",
        "B",
        "A:B",
        "A:C",
        "B:C",
        "time_s",
        "viscosity_mpas",
        "pull_off_force_N",
        ],
    labels={
        "time_s": "Calorimetry_Peak\nPosition_/_[s]",
        },
    color_continuous_scale=px.colors.sequential.Bluered,
    range_color=(
        data["normalized_heat_flow_w_g"].min(),
```

## 120 — 表示多维数据

```python
data["normalized_heat_flow_w_g"].max()
),
# https://plotly.com/python/builtin-colorscales/
color_continuous_midpoint=data["normalized_heat_flow_w_g"].median()
)

# save as html file
fig.write_html("plot.html")


# findings
# playing in html: correlation "pull_off_force_N" <-> "B:C"
# add scatter plot
sns.scatterplot(
    data=data,
    x="B:C",
    y="pull_off_force_N",
    hue="normalized_heat_flow_w_g"
    )

# save plot
plt.savefig("plot_scatter.png", dpi=300, bbox_inches="tight")

# %% correlation matrix

corr = data.corr(numeric_only=True)

# Getting the Upper Triangle of the correlation matrix


plt.figure(figsize=(8,6))
sns.heatmap(corr,
    # https://seaborn.pydata.org/tutorial/color_palettes.html
    cmap=sns.color_palette("coolwarm", as_cmap=True),
    vmin=-1.0, vmax=1.0,
    annot=True,
    annot_kws={"fontsize" : 8},
    fmt=".2f",
    mask=np.triu(corr),
    square=True)

plt.gca().set_facecolor("white")
plt.grid(None)

# save plot
plt.savefig("plot_matrix.png", dpi=300, bbox_inches="tight")

# filter correlations
kk = corr.filter(regex="[ABC]$", axis=0)
    .filter(regex="^((?!ABC).)*$")
    .reset_index()
    .melt(id_vars=["index"])
    .sort_values(by="value", ascending=False)
    .reset_index(drop=True)

print(kk)

#     index                 variable     value
# 0     B:C          pull_off_force_N  0.545471
# 1     B          pull_off_force_N  0.468142
# 2     A:C          viscosity_mpas  0.267888
# 3     B:C  normalized_heat_flow_w_g  0.229945
```

在图34.2所示的最终平行坐标图中，数值以垂直方式显示在各自的列中。对应于一个*观测值*（即数据表中的一行，也就是pd.DataFrame中的一行）的结果由一条单独的线表示。行数等于所考虑的实验次数。使用平行坐标图，似乎可以总结整个配方项目（当然是在有限范围内）的关键发现。在此图中，相邻颜色之间“平行，即不相交”的线表示高相关系数。相反，“交叉”的线表示负相关。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_136_0.png)

这些相关性也可以使用seaborn的heatmap函数提供的传统相关矩阵来验证。为了熟悉高相关系数值和低相关系数值的表示方式，图34.3的平行坐标图和图34.4的相关热力图中分别展示了变量A和B:C之间的低相关值与变量B:C和B之间的高相关值，以供比较。

### 讨论

plotly图表的交互性在多维数据的平行坐标表示中再次大放异彩。它为理解项目数据提供了真正的“动手”体验。主要特点包括

## 122 — 表示多维数据

![](img/7b97f048c0dcbcd71de44d33ce7170a6_137_0.png)

**图34.3：** 与图34.2相同，但维度经过重新排列以突出显示相关性。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_137_1.png)

**图34.4：** 示例数据集中相关系数的热力图，表示由组分A、B和C组成的三元配方与测量的实验特性之间的关系。

- 通过左键单击鼠标，为一个或多个目标特性选择特定的值范围，即“目标走廊”。只有落在此范围内的观测值（即实验）将被突出显示，而其余实验将变灰（见图34.3）。
- 沿其中一个轴上下移动上述目标范围。这允许回答以下类型的问题：
    - 当某个输入的浓度增加（或减少）时，特定的输出特性如何变化？
    - 如果要将特定的输出特性向某个方向修改，输入应如何改变？
- 通过拖放移动（即重新排列列顺序），以揭示正相关（平行线）或负相关（交叉线）。

### 延伸阅读

有关plotly其他可用选项的概述，请参阅该项目的*画廊*。²

## 35 以有趣的方式表示多维数据

### 问题

你希望以一种易于理解的方式（最好是非专业受众也能理解）来可视化表示多维实验数据。

### 背景

以易于理解的方式向不熟悉数据细节的受众（例如，在更广泛的会议演讲背景下）展示多维数据，是科学数据展示领域的关键挑战之一。所呈现数据的高维度也可能导致观众注意力的流失。由于过度简化（即降低维度）可能不可行或不是你的首选解决方案，因此使用*切尔诺夫*脸型表示法可能值得一试。

### 解决方案

使用ChernoffFace包¹生成切尔诺夫脸型图表。这里的关键思想是以类似人类卡通脸的形式显示多变量数据。眼睛、耳朵、嘴巴和鼻子等个体特征通过其形状、大小、位置和方向来表示变量的值。使用人脸背后的理念是，人类可以轻松识别人脸并注意到微小的变化。

剩下的就是适当地缩放你的实验数据，以便可以使用切尔诺夫脸进行显示，如代码段35.1所示。

**清单35.1：** 使用ChernoffFace包可视化多维数据。

```python
import pathlib
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import matplotlib.cm
from sklearn import preprocessing

# import
from ChernoffFace import chernoff_face, single_chernoff_face

# %% get calorimetry data
# get composition
composition = pd.read_excel(pathlib.Path().cwd().parent.parent / 
    "_Data_and_code" / "_data" / "_raw" / "composition" /
    "composition.xlsx",
    usecols="B:E"
    )

# get parameters
parameters = pd.read_excel(pathlib.Path().cwd().parent.parent / 
    "_Data_and_code" / "_parameters" / "parameters.xlsx"
    )

# combine composition and parameters to "data"
data = pd.merge(composition, parameters)

# filter for complete datasets
data = data.dropna(axis=0)

data = data.set_index("id")

# normalize columns --> scale results from 0.1 to 0.9 in each column
dev=0.1
# init "scaler"
min_max_scaler = preprocessing.MinMaxScaler(
    feature_range=(dev, 1-dev))
# scale columns
for c in data.columns:
    # Min Max Scaling
    data[c] = min_max_scaler.fit_transform(
        np.array(data[c]).reshape(-1,1))

selected = data.head(12)

# Make Chernoff faces (all)
fig = chernoff_face(
    data=selected,
    n_columns=4,
    long_face=False,
    titles=[str(i) for i in selected.index],
    color_mapper=matplotlib.cm.tab20b,
    figsize=(8, 5),
    dpi=200
    )

plt.text(0, 1.5, "Composition_and_Results", fontweight="bold",
         transform=fig.axes[0].transAxes, size=16)

# tune layout and show
fig.tight_layout()
plt.show()

# Make Chernoff faces (composition)
fig = chernoff_face(
    data=selected.filter(regex="[ABC]"),
    n_columns=4,
    long_face=False,
    titles=[str(i) for i in selected.index],
    color_mapper=matplotlib.cm.tab20b,
    figsize=(8, 5),
    dpi=200
    )

plt.text(0, 1.5, "Compositions", fontweight="bold",
         transform=fig.axes[0].transAxes, size=16)

# show
plt.show()


# %% results

# Make Chernoff faces (results)
fig = chernoff_face(
    data=selected.filter(regex="^((?![ABC]).)*$"),
    n_columns=4,
    long_face=False,
    titles=[str(i) for i in selected.index],
    color_mapper=matplotlib.cm.tab20b,
    figsize=(8, 5),
    dpi=200
    )

plt.text(0, 1.5, "Results", fontweight="bold",
         transform=fig.axes[0].transAxes, size=16)


# Display
fig.tight_layout()

plt.show()

# validate similarity of experiments 3 and 9 via table
print(selected.filter(regex="00(1|3|4)", axis=0).T)


# %%

# "FaceSize": 0.5,
# "ForeheadShape": 0.5,
# "EyesVerticalPosition": 0.5,
# "EyeSize": 0.5,
# "EyeSlant": 0.5,
# "LeftEyebrowSlant": 0.5,
# "LeftIris": 0.5,
# "NoseLength": 0.5,
# "MouthSmile": 0.5,
# "LeftEyebrowTrim": 0.5,
# "LeftEyebrowRaising": 0.5,
# "MouthTwist": 0.5,
# "MouthWidth": 0.5,
# "RightEyebrowTrim": 0.5,
# "RightEyebrowRaising": 0.5,
# "RightEyebrowSlant": 0.5
# "RightIris": 0.5,


for i, val in enumerate([.2, .5, .8]):
    # init figure
    fig = plt.figure(figsize=(2, 3), dpi=200)
```

¹ https://pypi.org/project/ChernoffFace/

² https://doi.org/10.1515/9783111334608-042

## 绘图
```python
single_chernoff_face({
    "FaceSize" : val,
    "EyeSize" : val,
    "MouthWidth" : val,
    "MouthSmile" : val,
    "RightIris" : 0.25,  # look "right" on right eye
    "LeftIris" : 0.25  # look "right" on left eye
    },
    rescale_values=False,
    # color_mapper=matplotlib.cm.tab20b,
    figure=fig
    )
# title
plt.title(f"All_values_{val}.")
# save
plt.savefig(f"faces/all_{val}.png", dpi=300, bbox_inches="tight")

# loop experiments
for i, (experiment_no, experiment) in enumerate(
        selected.filter(regex="^(?![ABC]).)*$").iterrows()):
    # init figure
    fig = plt.figure(figsize=(2, 2), dpi=200)
    # plot
    face = single_chernoff_face({
            "FaceSize" : experiment["viscosity_mpas"],
            "ForeheadShape" : experiment["pull_off_force_N"],
            "MouthWidth" : experiment["time_s"],
            "MouthSmile" : experiment["normalized_heat_flow_w_g"],
            },
        rescale_values=False,
        color_mapper=matplotlib.cm.tab20b,
        figure=fig
        )
    # add title
    plt.title(experiment_no)
    # save
    plt.savefig(f"faces/{experiment_no}.png",
                dpi=300, bbox_inches="tight")
```

为了理解这些数值的含义，图35.1展示了参数*FaceSize*、*EyeSize*、*MouthWidth*和*MouthSmile*在取值为0.2、0.5和0.8时的面部特征。

类似地，从图35.2中可以直观地识别出由A、B和C组成的三元化合物配方的相似或不相似之处。

> 从上述代码段35.1中获取图35.2所表示的数值，并确认在底层的pd.DataFrame中也存在这种“视觉上体验到的相似性”。

128 — 以有趣的方式表示多维数据

所有值为0.2。所有值为0.5。所有值为0.8。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_143_0.png)

图35.1：分三步（0.2、0.5和0.8）增加Chernoff面的FaceSize、EyeSize、MouthWidth和MouthSmile属性。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_143_1.png)

图35.2：使用ChernoffFace包表示所研究配方的实验属性。

### 讨论

在撰写本文时，使用Chernoff面来表示多维数据在自然科学，特别是化学和材料科学领域并非标准做法。然而，由于上述优点，预计它们可能成为一种有价值的技术，尤其是在需要在短时间内向不熟悉“你的”主题的受众（也称为数据叙事²）传达复杂实验结果的背景下。

² 与此主题相关的文献有很多。

### 延伸阅读

科学文献中描述了通过Chernoff面进行多变量数据图形化表示的多种应用。³

³ https://www.sciencedirect.com/science/article/abs/pii/B9780127347509500137

## 探索科学问题（建模与建议）

到目前为止，我们主要处理了“组织性”问题，并为从精心规划、执行和分析的实验中获取价值奠定了基础。接下来的概念将侧重于建模方面。这些模型的目标是使您能够根据*所有*实验证据，对系统（最可能的）预期行为做出有根据的预测。

需要非常明确的是，预测，即期望值并非“凭空而来”，而是基于*您的*实验数据和分析结果，如图5所示。这也强调了深思熟虑且准确地进行实验的重要性——每一个实验数据点都很重要！

![](img/7b97f048c0dcbcd71de44d33ce7170a6_146_0.png)

另一方面，由于建模中考虑了潜在的全部实验结果集，因此可以减少对单一实验配方结果过度解读的倾向。如果只有一个结果不太“吻合”，建议重复该实验。

## 36 挑选相关数据和信息

### 问题

为了准备后续介绍的建模步骤，您希望将所有输入和输出信息合并到一个表格中。

### 背景

为了构建所研究系统的模型，您需要掌握“所有”信息，以便用数学方法描述*输入*和*输出*之间的关系。换句话说：您希望理解当您改变组成（即输入）时，系统如何响应，即输出。

在某个时刻，您必须划定界限。考虑到您在该领域的领域知识和经验，在此背景下，您认为什么是“相关”的？还需要考虑商业方面和业务决策，至少如果您从事工业研究的话。无论输入和输出是什么，建议从更简单的模型逐步过渡到更复杂的模型。

在输入方面，我们首先希望关注A、B和C的相对含量所表示的组成。如果这不能解释观察到的效果，则可以扩展输入，包括混合过程的特征或配方开发过程中引入的其他工艺参数。如果这仍然不能解释观察到的效果，则可以进一步扩展输入，包括A、B和C组分的批次及其相应存放时间。

在输出方面，良好的做法是将输出限制在与特定科学或业务目标相关的特征上。例如，您可能希望超过某个材料拉伸强度值，以便将您的粘合剂标记为“超强”。同时，它应尽可能便宜，并允许一定的加工时间。加工时间要求可以转化为——在测量方面——从热流热量测定法得出的维卡时间和峰值位置的最小值。

### 解决方案

在我们的示例中，使用pandas包实现了准备好的输入和输出的组合，如代码段36.1所示。有了这些，创建可视化就成为一项简单的任务（参见概念30、概念32和概念33）。

### 清单36.1：使用pandas挑选相关数据和信息。

```python
1 import pathlib
2 import pandas as pd
3 import plotly.express as px
4 
5 
6 # %% collect data from individual sources
7 
8 # define base path to data
9 data_base_path = pathlib.Path().cwd().parent.parent\n10     / "_Data_and_code"
11 
12 # get composition
13 composition = pd.read_excel(
14     data_base_path / "_data" / "_raw" / "composition"\n15     / "composition.xlsx",
16     usecols="B:E"
17     )
18 
19 # get parameters (except Vicat)
20 parameters_i = pd.read_excel(pathlib.Path().cwd().parent.parent /
21     "_Data_and_code" / "_parameters" / "parameters.xlsx"
22     )
23 
24 # get parameters (only Vicat)
25 parameters_ii = pd.read_excel(pathlib.Path().cwd().parent.parent /
26     "_Data_and_code" / "_parameters" / "vicat.xlsx",
27     names=["id", "vicat_set_min"]  # set column names explicitly
28     )
29 
30 
31 # %% combine composition and parameters to "data"
32 
33 merged = pd.merge(composition, parameters_i)
34 merged = pd.merge(merged, parameters_ii)
35 
36 # copy for later use
37 data = merged.copy()
38 
39 # optionally: filter for complete datasets
40 data = data.dropna(axis=0)
41 
42 # set "id" column as index
43 data = data.set_index("id")
44 
45 # save
46 data.to_excel(data_base_path / "_data" / "_cleaned"\n47              / "data_and_parameters.xlsx",)
48 
49 # restrict to "first" experiments (--> mock early project phase)
50 data = data.filter(regex=".*[01]\d$", axis=0)
51 
52 
53 # %% parallel coordinates plot
54 
55 # plot
56 fig = px.parallel_coordinates(
57     data_frame=data,
```

## 134 — 选择相关数据和信息

```python
color="time_s"
)

# write html file
fig.write_html("first_experiments.html")

# %% ternary scatter

# plot
fig = px.scatter_ternary(
    data,
    a="A",
    b="B",
    c="C",
    hover_name=data.index,
    color="time_s",
    size="time_s",
    size_max=15,
    title="time_s"
    )

# write html file
fig.write_html("first_experiments_ternary.html")

# %% same info from vicat and calorimetry

import matplotlib.pyplot as plt
import seaborn as sns

# use custom style
plt.style.use("p23")

# get experiment run
merged["run_#"] = merged["id"].str.extract("(\d+)$").astype(int)

# assign class
def assign_experiment_set_number(experiment_run : int):
    # assign
    if experiment_run < 10:
        return "Set_1"
    elif experiment_run < 25:
        return "Set_2"
    else:
        return "Set_3"

# get assignment
merged["set_#"] = merged["run_#"].\
    apply(assign_experiment_set_number)

# initialize plot
fig, axs = plt.subplots(1, 3,
                        sharey=True, sharex=True, figsize=(8,3))

# define x and y variables
x = 'time_s'
y = 'vicat_set_min'

# add scatterplots
sns.scatterplot(
    data=merged[merged["set_#"].str.contains("1")],
    x=x, y=y,
    alpha=0.5,
    ax=axs[0]
    )

sns.scatterplot(
    data=merged[merged["set_#"].str.contains("1|2")],
    x=x, y=y,
    alpha=0.5,
    hue="set_#",
    ax=axs[1]
    )

sns.scatterplot(
    data=merged,
    x=x, y=y,
    alpha=0.5,
    hue="set_#",
    ax=axs[2]
    )

# Annotation
# https://matplotlib.org/stable/tutorials/text/annotations.html
axs[0].text(
    6000, 80,
    "_Workability_+_",
    ha="left",
    va="bottom", rotation=70, size=8,
    bbox=dict(
        boxstyle="rarrow,pad=0.5",
        fc="lightblue", ec="gray",
        lw=1
        ))

axs[1].get_legend().remove()
axs[1].set_ylabel("")
axs[0].set_xlabel("")
axs[1].set_xlabel("")

# Put a legend to the right of the current axis
axs[2].legend(
    loc='center_left',
    bbox_to_anchor=(1, 0.5),
    title="Experimental_set_#",
    alignment="left",
    frameon=False
    )


plt.tight_layout()

# save
plt.savefig("vicat_vs_calorimetry.png",
            dpi=300, bbox_inches="tight")
```

除了使用上述流程手动组装输入和输出之外，另一种方法是将两者都存储在专用的关系数据库管理系统（RDBMS）或其他根据您的需求量身定制的解决方案中。

### 讨论

至关重要的是要认识到，在项目生命周期内，需求可能会发生变化。以上述例子为例，一个相当模糊的需求，例如“可工作性”，可能会根据项目期间收到的反馈而提高到最初假设的水平之上。就量热特性和维卡特性而言，这将导致这两个属性的值都更高。

此外，将输入和输出放在一起，可以轻松监控项目进展，如图 36.1 所示。通常，大部分新的见解都是从初始实验组（此处为“Set 1”）中获得的。后续和额外的实验可能会证实初始实验的发现，并偶尔在一定程度上将可达到的输出范围向上和向下扩展。

![图 36.1：项目实验特性总结。其中引用的“Sets”指的是在项目不同阶段运行的实验组，例如“识别趋势/筛选”、“限制到重点领域”和“微调”。](img/7b97f048c0dcbcd71de44d33ce7170a6_151_0.png)

如果您正在经历这种“在已知范围内测量”的情况，那么是时候重新考虑您的整个实验装置了。您可能需要问自己的问题包括：

- 配方是否必须扩展以包含另一个组分 D，才能进入新的输出范围？
- 现有的实验设备是否足够精确，能够分辨由输入变化引起的变化？

### 延伸阅读

通常，并非数据集中的所有特征对于获得最佳模型性能都很重要。除了依赖于领域和专家知识来判断哪些特征在给定数据集中是相关的之外，还有更系统化的方法，如*特征选择*¹和*特征工程*。²

然而，系统化的方法通常对较大的数据集效果最好。在自然科学中，我们往往*不*处于拥有数百、数千甚至更多观测值（即实验）的便利境地。在大多数情况下，我们不得不接受少得多的数据，因为在实验室中创建额外的观测值意味着使用昂贵的材料和劳动力。因此，建议采用领域知识和系统方法相结合的方法。

1 https://pypi.org/project/featurewiz
2 https://pypi.org/project/auto-feature-engineering/

## 37 使用 gplearn 构建模型

### 问题

您希望基于实验数据构建一个“连接”输入和（被认为是相关的）输出的模型，以加深对所分析系统的理解。

### 背景

假设我们已经运行了相当数量的实验，即改变了我们示例配方中*输入*端的相对含量，并收集了所有（被认为是）相关的*输出*端特性。此时，是时候建立输入和输出之间的“关系”了。用自然科学的术语来说，这也与以下表达相关联：

- 确定结构-性能关系，
- 将原因映射到结果，
- 找出*原因*

等等。建立这种输入和输出之间联系的传统方法是基于领域，即专家知识，它表明，例如，输入端两个组分的比例或差异与输出端的某些特性相关。下面概述的方法描述了如何以系统的方式提出这一假设，并根据现有实验数据进行检验（见图 37.1）。

![图 37.1：使用模型连接所研究系统的*输入*和*输出*。](img/7b97f048c0dcbcd71de44d33ce7170a6_153_0.png)

### 解决方案

使用 gplearn 包¹在 Python 中实现遗传编程。它特别专注于解决符号回归问题。后者是一种机器学习技术，旨在识别最能描述某种关系的潜在数学表达式。

关键思想很简单，就是选择基本输入和*输出*。在我们的案例中，我们选择组分 A、B 和 C 的相对含量作为输入，测量的拉拔力作为输出。²除了输入和输出，我们还需要定义（或允许）一组特定的函数，根据这些函数可以组合输入。如代码清单 37.1 所示，我们允许加法、减法、乘法和除法等运算，基于 A、B 和 C 的相对含量生成新特征。给定这些设置，gplearn 首先构建一个由简单的随机公式组成的种群，以表示已知自变量（即输入）和其因变量目标（即输出）之间的关系，从而预测新数据。

**清单 37.1：** 使用 gplearn 对输入和测量的实验输出之间的关系进行建模。

```python
1 import pathlib
2 import numpy as np
3 import pandas as pd
4 import seaborn as sns
5 import matplotlib.pyplot as plt
6 
7 
# %% collect data from individual sources
8 
9 # define base path to data
10 data_base_path = pathlib.Path().cwd().parent.parent\
11     / "_Data_and_code"
12 
13 # get data
14 data = pd.read_excel(data_base_path / "_data" / "_cleaned"\
15     / "data_and_parameters.xlsx")
16 
17 # filter
18 data = data.query("time_s > 120")
19 
20 
21 # set outlier values to NaN
22 data.loc[data["id"].str.match(
23     ".*((029)|(044)|(046)|(019)|(024)|(024)|(026)|(009)|(021))"
24     ), "vicat_set_min"] = np.NaN
```

1 https://pypi.org/project/gplearn/

2 我们假设，对于每个响应或输出，需要确定*一个*模型。这基于这样的理念：是配方的*组成导致*了，例如，观察到的拉拔力，进而导致了确定的热特性。当然，观察到的特性之间可能存在相关性，但根本原因在于配方的组成。

## 140 — 使用 gplearn 构建模型

```python
data.loc[data["id"].str.match(
    ".*((040)|(041)|(050)|(052)|(031)|(008)|(012)|(011)|(029)|(015)|(020)|(044)|(060)|(004))"
    ), "time_s"] = np.NaN

data.loc[data["id"].str.match(
    ".*((023)|(028)|(033)|(024)|(020)|(030))"
    ), "pull_off_force_N"] = np.NaN

data.loc[data["id"].str.match(
    ".*((006)|(016)|(031)|(032)|(060)|(025)|(048)|(012)|(018)|(023)|(028)|(010))"
    ), "viscosity_mpas"] = np.NaN


# 复制
data_all = data.copy()

# %% 输出概览

last_n = 4

# 绘制箱线图
sns.boxplot(
    data=data.iloc[:,-last_n:]/data.iloc[:,-last_n:].max(),
    orient="horizontal"
    )


# %% 构建模型

from sklearn.model_selection import train_test_split
from sklearn.linear_model import Ridge

from gplearn.genetic import SymbolicTransformer

list_of_summary_dicts = []
list_of_predictions = []

for factor_columns in [
            ['A', 'B', 'C']
            ]:
    for target_column in [
            # 'viscosity_mpas',
            'pull_off_force_N',
            'time_s',
            # 'normalized_heat_flow_w_g',
            # 'vicat_set_min'
            ]:

        # 信息
        print(f"\n__===__Evaluating_for_{target_column}__===__")

        # 使用备份数据
        data = data_all[~data_all[target_column].isna()]
        # 仅使用子集
        data = data.iloc[:25,:] # 最多 30

        # 信息
        print(f"==> Considering {len(data)} experiments")

        # 排序 "out"
        X = data[factor_columns]

        # "响应选择"
        y = data[target_column]

        # "手动划分" 训练和测试数据
        test_regex = ".*[5]$"
        test_regex_col = "id"

        # 选择
        X_test = data[data[test_regex_col].str.match(
            test_regex)][factor_columns]
        X_train = data[~data[test_regex_col].str.match(
            test_regex)][factor_columns]
        y_test = data[data[test_regex_col].str.match(
            test_regex)][target_column]
        y_train = data[~data[test_regex_col].str.match(
            test_regex)][target_column]

        # 根据 gplearn 教程中关于
        # SymbolicTransformer 的内容：
        # 核心思想：应用符号转换器，然后应用
        # sklearn 中的 "Ridge" 回归
        est = Ridge()
        est.fit(X_train, y_train)
        score_no_trans = est.score(X_train, y_train)
        print("Score without transform:", score_no_trans)

        # 定义函数集
        function_set = ['add', 'sub', 'mul', 'div', 'sqrt',
                        'log', 'abs', 'neg']

        # 初始化转换器
        gp = SymbolicTransformer(
                generations=20,  # 20
                population_size=2000,  # 2000
                hall_of_fame=100,
                n_components=10,
                function_set=function_set,
                parsimony_coefficient=0.0005,  # "auto",  #0.0005,
                max_samples=0.9,
                verbose=1,
                random_state=0,
                #n_jobs=3
                )

        # 使用训练数据 "训练" 符号转换器
        gp.fit(X_train, y_train)

        # 应用训练好的转换器
        gp_features = gp.transform(X_train)
        new_data = np.hstack((X_train, gp_features))

        est = Ridge()
        est.fit(new_data, y_train)
        score_trans = est.score(new_data, y_train)
        print("Score with transform:", score_trans)

        #
        # 应用于 "测试" 数据

        # 转换测试集
        X_test_transformed = np.hstack((
                X_test,
                gp.transform(X_test)
                ))

        pred = est.predict(X_test_transformed)

        plt.scatter(y_test, pred)
        plt.xlabel("experimentally_measured")
        plt.ylabel("predicted")
        plt.plot([0,1], [0,1], transform=plt.gca().transAxes)
        plt.title(target_column)
        # 显示
        plt.show()

        # 偏差作为条形图
        predictions = pd.DataFrame({
                "test" : y_test,
                "pred" : pred,
                "sample" : data.loc[list(y_test.index),
                                    test_regex_col]
                })

        predictions.plot(
                kind="barh"
                )

        plt.yticks(
                range(len(predictions.index)),
                predictions["sample"]
                )

        plt.title(target_column)
        # 显示
        plt.show()

        # 构建摘要字典
        summary_dict = {
                "factor_columns" : factor_columns,
                "target_column" : target_column,
                "score_no_trans" : score_no_trans,
                "score_trans" : score_trans,
                "predictions" : predictions,
                "symbolic_transformer" : gp,
                "ridge_estimator" : est
                }

        # 添加到列表
        list_of_summary_dicts.append(summary_dict)

        # 向预测数据框添加列
        predictions["target_column"] = target_column
        predictions["factor_columns"] = "_//_".join(factor_columns)

        # 添加到列表
        list_of_predictions.append(predictions)


# 字典列表转换为数据框
compiled_results_df = pd.DataFrame.from_records(
                            list_of_summary_dicts)

# 数据框列表合并为总数据框
compiled_predictions = pd.concat(list_of_predictions)

# 保存
compiled_results_df.to_pickle("compiled_results.pcl")

# 保存
compiled_predictions.to_excel("compiled_results.xlsx")
```

为了评估所得模型的质量，基本上有两种操作模式，两者都依赖于真实的实验数据（见图 37.2）。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_158_0.png)

**图 37.2：** 拉拔力的实验值与 gplearn 预测值的比较。

- 仅使用部分实验可用数据来构建 gplearn 模型，并使用模型*未知*的观测值进行验证。这种方法的缺点是没有利用所有实验证据来构建最佳可能的模型。然而，我们基于*现有*实验数据获得了模型质量的估计。³
- 使用所有实验可用数据来构建 gplearn 模型。这将基于所有可用的实验证据为您提供最佳可能的模型。使用这种方法，无法从预测质量的角度评估模型。⁴

后两种方法的区别仅在于验证实验可用的时间点。它们可能在建模时已知（场景 1），也可能仅在进行额外实验后才知（场景 2）。有趣的是，这是一个选择问题——至少对于当前正在进行的项目而言是如此。

### 讨论

由于 gplearn 中使用的符号回归方法是一种机器学习技术，模型的质量以及与实际观测值的相应一致性将随着可用数据量（即观测值）的增加而提高。因此，建议在项目过程中跟踪某些质量指标。一个基本的指标可以是考虑所有先前观测值的模型预测值与实际测量值之间的偏差。

在进行一定数量的实验后，该值预计会等于某个值，理想情况下为零。此时，您的模型质量不再发生变化。它不会变差，也不会随着额外实验而变好。换句话说：在实验误差范围内，您通过进行更多实验不会获得更多的洞察。鉴于现有设备，您已经学到了系统中可学的一切。如果您“过早”达到这一点，可能是时候重新考虑您的分析工具在解析由改变输入引起的观测特性变化方面的能力了。

### 延伸阅读

gplearn 包的详细文档，包括基础和高级用例，可在线获取。⁵

³ 此方法在所提供的代码片段中使用。这也是在无法进行进一步实验（例如由于原材料不可用等原因）的情况下，对历史数据进行建模的推荐选项。

⁴ 此方法推荐用于“活跃”项目，因为可以通过将预测的实验结果与即将进行的实验的实际结果进行比较来获得模型质量的评估。

⁵ https://gplearn.readthedocs.io/en/stable/

## 38 玩转模型或“假设分析”

### 问题

您有一个现有模型（参见第 37 节关于使用 gplearn 生成模型的概念），该模型关联了您的输入（如相对组分含量、加工参数和储存条件）和输出（如与您研究问题相关的特性响应），并且您希望*假设*给定的输入组合，在现有实验证据的支持下，获得特性的预测值。

### 背景

沿用第 37 节中引入的“连接”*已进行*实验输入和输出的桥梁模型，这里我们以不同的方式使用它。假设模型有效，¹ 我们可以根据给定的输入集获得预期输出的预测，如图 38.1 所示。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_160_0.png)

图 38.1：使用模型获得输出的预测值。该方法可用于识别最有希望的候选物，以便在实验室中制备和表征。

但这为什么相关呢？与传统的去实验室的方法相比，使用模型来“获得”结果的优势在于*无需*去实验室，并节省了大量的时间和原材料。与其在现实中进行这些实验，不如让模型基于已有的实验数据来完成工作。在现实生活中，这种方法可以有多种用途。例如，如果您只有有限的原材料来进行另外三个实验，但您最初计划的一组十个实验尚未完成，您需要确定优先级。为什么不利用这十个配方的预测特性来选择

¹ 我们还能做什么呢，对吧？

https://doi.org/10.1515/9783111334608-046

### 解决方案

使用先前生成的模型（参见概念37）并将其保存到*pickle*文件中，然后定义一个函数，用于在给定配方的特定相对组成时获取响应值的预测。如代码段38.1所示，因此定义了函数`get_prediction_for`。计算出的预测值可用于将预测值与其实验对应值（如果存在）进行比较，或在给定的输入范围内生成预期（即预测值）的“地图”。²

**代码清单38.1：** 基于先前根据实验数据生成的模型，预测实验响应（即输出）。

```python
import pathlib
import pandas as pd

# %% get raw data
#

# define base path to data
data_base_path = pathlib.Path().cwd().parent.parent \
    / "_Data_and_code"

# get model
models = pd.read_pickle("compiled_results.pcl")

# get experiments and models
experiments = pd.read_excel("compiled_results.xlsx")

# get compositions
compositions = pd.read_excel(
    data_base_path / "_data" / "_cleaned" \
    / "data_and_parameters.xlsx",
    )

# merge
experiments = pd.merge(
    experiments,
    compositions,
    left_on="sample",
    right_on="id",
    how="left",
    # how="outer"
    )


# %% build grid

import numpy as np

# rough
# fracts = np.arange(-0.001, 1.001, .1)
# fine
fracts = np.arange(-0.001, 1.001, .05)
# # very fine
# fracts = np.arange(-0.001, 1.001, .025)
# # very very fine
# fracts = np.arange(-0.001, 1.001, .01)

# init list
concs = []

for f in fracts:
    for i in range(len(fracts)):
        concs.append(f)

# init list
concsII = []

for i in range(len(fracts)):
    for f in fracts:
        concsII.append(f)

# init DataFrame
grid = pd.DataFrame()

# fill DataFrame
grid["A"] = concs
grid["B"] = concsII
grid["C"] = 1 - grid["A"] - grid["B"]

# filter
grid = grid.query("C >= 0")

# clean
del fracts, concs, concsII, i, f


# %% model function

from sklearn.utils import check_array

def get_prediction_for(pcl, model_nr, experimental_settings,
                       show_info=True):
    """
    get a prediction for a gplearn model given defined
    experimental settings, i.e., formulation composition
    """

    # info
    if show_info:
        print("predicting", pcl.at[model_nr, "target_column"])
        print("with input for", pcl.at[model_nr, "factor_columns"])

    # convert to Series
    experimental_settings = pd.Series({
        "A" : experimental_settings[0],
        "B" : experimental_settings[1],
        "C" : experimental_settings[2]
    })

    # get transformer
    transformer = pcl.at[model_nr, "symbolic_transformer"]

    # "harvest" input
    x_list = []
    for entry in pcl.at[model_nr, "factor_columns"]:
        # get input
        x_list.append(experimental_settings[entry])

    # type conversion
    X = check_array(np.array([x_list], dtype=float))

    # transform
    X_transformed = np.hstack((
        X,
        transformer.transform(X)
    ))

    # get estimator
    estimator = pcl.at[model_nr, "ridge_estimator"]

    # estimate
    prediction = estimator.predict(X_transformed)[0]

    # return
    return float(prediction)

# %% options

# # target = "viscosity_mpas"
# # target = "characteristic_vicat_time_min"
target = "pull_off_force_N"
target = "time_s"

# get model number based on target characteristic name
model_nr = int(models[models["target_column"]
                == target].index.values[0])

# %% prediction for one composition

# define formulation
a, b, c = 0.4, 0.15, 0.45

# info
print(f"Getting prediction for a={a}, b={b} and c={c}.")

# get predicted value
prediction = get_prediction_for(
    pcl=models,
    model_nr=model_nr,
    experimental_settings=[a, b, c],
    show_info=False
    )

# show results
print(f"==> Calculated {target}: {prediction:.2f}.")


# %%

predictions = []
# get predictions for each combination of components A, B
# and C in the "formulation grid"
for a, b, c in zip(grid.A, grid.B, grid.C):
    predictions.append(
            get_prediction_for(
                pcl=models,
                model_nr=model_nr,
                experimental_settings=[a, b, c],
                show_info=False
            )
        )

del a, b, c

# append
grid["target"] = predictions

# %%

import matplotlib.pyplot as plt
import mpltern

# filter data
grid = grid.query("target >= 0")

grid = grid.query("A >= 0.1")
grid = grid.query("B <= 0.5")
grid = grid.query("C >= 0.15")

# select experiments
experiments_selected = experiments[
        experiments["target_column"]==target]

# define colormap
cmap = "inferno"

# init figure
fig = plt.figure(figsize=(10, 5))
ax = fig.add_subplot(projection='ternary')

# define "levels"
levels = np.linspace(
    grid["target"].min(),
    grid["target"].max(),
    6  # num
    )

# text
for i, row in experiments_selected.iterrows():
    ax.text(
        row["A"],
        row["B"],
        row["C"],
        f'{row["pred"]:.0f} s ',
        ha='right', va='center'
        )

cs = ax.tricontourf(
    grid.A,
    grid.B,
    grid.C,
    grid.target, # color code by
    levels=levels,
    alpha=0.8,
    vmin=levels.min(),
    vmax=levels.max(),
    cmap=cmap
    )

# scatter plot
ax.scatter(
    experiments_selected["A"],
    experiments_selected["B"],
    experiments_selected["C"],
    c=experiments_selected["pred"],
    vmin=levels.min(),
    vmax=levels.max(),
    edgecolors="black",
    cmap=cmap
    )

# set labels
ax.set_tlabel("A")  # "top"
ax.set_llabel("B")  # "left"
ax.set_rlabel("C")  # "right"

# # set limits
# ax.set_tlim(0.25, 1)  # "top"
# ax.set_rlim(0.2, 1)  # "right"

# grids
ax.grid(axis='t', color="gray")
ax.grid(axis='l', which='minor', linestyle='--', color="gray")
ax.grid(axis='r', which='both', linestyle=':', color="gray")

# add color bar
cax = ax.inset_axes([1.05, 0.1, 0.05, 0.8],
                    transform=ax.transAxes)
colorbar = fig.colorbar(cs, cax=cax)
colorbar.set_label(target, rotation=270, va="baseline")

# save
plt.savefig(
    "ternary.png",
    bbox_inches="tight",
    dpi = 300
    )
```

响应变量的预测值显示在图38.2的三元图中。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_166_0.png)

> 尝试通过在代码段38.1中移除相应的注释，来使用三元图中网格间距的一些指定选项（粗略、精细、非常精细、极其精细）。此外，尝试使用`get_prediction_for`函数来处理另一个可用的`model_nr`选项。

### 讨论

关于使用模型预测和物理实验的互补方法，没有太多可说的。

- 特性的预测可用于根据迄今为止可用的实验数据选择“最有希望”的候选方案。
- 特性预测值与其实际实验值之间的偏差可被视为模型质量的度量。
- 应将额外收集的实验数据纳入实验中，以更好地描述实验现实。³
- 将特性预测（与特定配方/工艺组合相关）并通过实验验证视为一个迭代过程。理想情况下，随着实验次数的增加，预测值与实验值之间的偏差应减小。⁴

迭代预测、运行所提出的实验以及重新计算模型的概念在图38.3中进行了概述。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_167_0.png)

### 延伸阅读

相同的原则也用于概念39，其中可视化是通过*jupyter notebook*实现的。

² 当处理包含多个组分的高维配方时，这一点尤其棘手。此时，先前的经验和/或专家知识有助于理解所建议的预测。这里可以提出的相关问题包括：模型预测是否符合我的预期？考虑到我之前的观察，这些预测是否有意义？我能从预测/可视化中学到什么？强烈建议采用专家知识与建模相结合的互补方法。

³ 请记住乔治·博克斯的名言：“*所有模型都是错的，但有些是有用的*”。

⁴ 假设选择了合理的配方空间，即输入和响应的范围“性质良好”，即没有阶跃式或其他类型的非常规行为。为了应对后一种行为，可以相应地调整输入空间，或者可以生成多个模型。

## 39 与模型互动——或使用 Jupyter Notebook

### 问题

你希望使用图形用户界面（GUI）从一个经过实验验证的模型中获取预测结果，以加深对所分析系统的理解。

### 背景

创建数据驱动模型是任何旨在阐明混合组分相互作用的现代研发项目的重要组成部分。如概念38所述，“互动”是理解其在现实世界应用中意义不可或缺的一部分。因此，需要一种便捷的方式来基于模型生成预测，而无需手动输入待预测特定特性的配方相对含量。

### 解决方案

使用 `notebook` 包¹ 作为基于 Web 的笔记本环境，进行 Python 交互式计算。可通过 `pip install notebook` 安装，并使用命令 `jupyter notebook` 从控制台启动。

在这些交互式笔记本中，可以轻松构建基本的 GUI（参见图39.1），例如使用滑块² 来定义配方的相对组成。

在代码清单39.1中，展示了一个基本输入 GUI 的创建，以及模型计算结果的计算和基本可视化。为简化起见，配方的原材料相关成本是基于相对含量和组件的定义价格³ 计算得出的。

**清单39.1：** 在 Jupyter Notebook 中构建基本 GUI。

```
1 import ipywidgets as widgets
2 from ipywidgets import interactive
3 import matplotlib.pyplot as plt
4 
5 a = widgets.FloatSlider(value=.40, min=0.40, max=0.65, step=0.01,
6                     description='A', readout=True, readout_format='.2f')
7 b = widgets.FloatSlider(value=.25, min=0.04, max=0.35, step=0.01,
8                     description='B', readout=True, readout_format='.2f')
9 c = widgets.FloatSlider(value=.30, min=0.00, max=0.40, step=0.01,
10                    description='C', readout=True, readout_format='.2f',
11                    disabled=True)
12 
13 # calculate value of C from A and B
14 def update_c(*args):
15     c.value = 1 - a.value - b.value
16 
17 # update C value based on A and B
18 a.observe(update_c, 'value')
19 b.observe(update_c, 'value')
20 
21 # stack components in vertical box
22 ui = widgets.VBox([a, b, c])
23 
24 # define function to be called on interaction with UI
25 def f(a, b, c):
26 
27     # calculate model here
28     model_value = 4*a + 3*b + c/a
29 
30     # get checksum
31    sum = a + b + c
32
33    # plot
34    plt.pie(
35        [a, b, c],
36        labels=["A", "B", "C"]
37    )
38
39    # composition info
40    plt.text(-1, 1, f"A:_{a:.2f}\nB:_{b:.2f}\n\nC:_{c:.2f}\n\nSum:_{sum}\n")
41
42    # result info
43    plt.text(1, 1, f"Result:_{model_value:.2f}\n")
44
45 # define output
46 out = widgets.interactive_output(f, {'a': a, 'b': b, 'c': c})
47
48 # show UI and result of function called in "interactive_output"
49 display(ui, out)
```

创建了三个滑块 a、b 和 c 来定义配方的组成。作为边界条件，组分 C 的含量被计算为使组分 A 和 B 的相对含量总和为1。每次移动其中一个滑块时，都会根据该组成计算相关的材料成本，作为一个简化的模型函数。

> 将上述代码中的简单模型替换为概念38中使用的模型。

### 讨论

如上所述，Jupyter Notebook 是一种广泛使用且备受推崇的方式，可通过 GUI 交互式地使用 Python。代码在单元格中运行，图表直接显示在定义代码下方，并且整个脚本可以通过 Markdown 进行增强，添加更多细节、流程和信息，以便日后更容易理解内容。此外，Jupyter Notebook 也常用于学习目的，是 Python 世界之旅的起点。⁴

> 要直接运行 Jupyter Notebook 文件，可以从命令行运行命令 `jupyter notebook path_to_file`。

### 延伸阅读

如果你更喜欢使用传统的 Python 文件而不是 Jupyter Notebook，可以使用以下命令将后者转换为 Python 文件：

```
jupyter nbconvert --to script *.ipynb
```

## 40 与模型互动——或使用 Voila

### 问题

你希望使用一个独立的 GUI 从经过实验验证的模型中获取预测结果，以加深对系统的理解。

### 背景

如前一个概念39所述，创建和“互动”模型是研发项目的重要组成部分。拥有一个*独立的* GUI 在之前的基础上又增加了一层便利性。

### 解决方案

使用 `voila` 包¹ 将概念39中描述的交互式 `jupyter` 笔记本转换为在 Web 浏览器中运行的独立应用程序。
要在浏览器中运行独立应用程序，请在命令行中执行：

```
voila path_to_file
```

或者，也可以使用代码清单40.1中概述的批处理脚本启动应用程序。²

**清单40.1：** 使用 voila 将 Jupyter Notebook 作为独立应用程序运行。

```
@echo OFF
rem https://gist.github.com/maximlt/531419545b039fa33f8845e5bc92edd6

set CONDAPATH=C:\Users\MatthiasHofmann\anaconda3
set ENVNAME=base

if %ENVNAME%==base (set ENVPATH=%CONDAPATH%)^
else (set ENVPATH=%CONDAPATH%\envs\%ENVNAME%)

call %CONDAPATH%\Scripts\activate.bat %ENVPATH%

REM Changing directory to path of jupyter notebook
cd "C:\Users\MatthiasHofmann\Documents\GitHub\data_playbook_II_\Manuscript\074"

REM Call notebook via voila
voila basic_ui.ipynb

REM Keeping console open
pause
```

浏览器中显示的 GUI 如图40.1所示。顶部区域的滑块用于设置配方组分 A 和 B 的相对含量。与前一个概念一样，组分 C 被计算以补足配方。随着滑块的移动，也会创建一个简化的原材料成本模型。³

**图40.1：** 浏览器中独立 voila 应用程序的截图。

根据所选的组成，计算结果以文本信息形式显示。

### 讨论

在 Jupyter Notebook 之上使用 voila，为*使用* GUI 增加了一层便利性，且没有额外的杂乱。它允许拥有一个干净的界面，并专注于工作的实际（科学）内容。可以将其视为处理实验数据的“后期阶段”之一。只有当你确切知道应该显示什么时，构建这种类型的界面才有意义。然而，使用 voila 时，你与数据的距离会稍远一些。从这个意义上说，其使用可以被视为一种权衡，其好处应根据具体情况评估。

### 延伸阅读

voila 的使用示例库可在线获取。⁴

¹ https://pypi.org/project/notebook/
² 可用小部件列表可在此处访问：https://ipywidgets.readthedocs.io/en/stable/index.html。其中包括用于浮点数和整数输入的滑块、进度条、文本输入和输出字段、复选框和按钮等。
³ 除了基本的“价格”模型外，也可以使用任何其他响应模型。在此示例中选择价格是为了方便。
⁴ https://www.learnpythonwithjupyter.com/
¹ https://pypi.org/project/voila/
² 参见 https://github.com/itsergiu/voila/blob/main/start_voila_in_conda_env.bat
³ 尽管对于自然科学家的思维过程来说并不立即明显，但与配方组成相关的成本可以被视为一个模型。当已知单位成本和相对含量时，计算价格不涉及不确定性，因此可能会感觉不寻常。从这个意义上说，成本模型在不确定性方面可以被认为优于自然科学属性模型。然而，从概念上讲，将相对含量映射到*一个*特性具有相似性——科学模型通常只是更复杂一些。
⁴ https://voila-gallery.org/

## 41 与模型互动 - streamlit

### 问题

你希望使用一个独立的图形用户界面（GUI）从模型（基于实验确定的发现）获取预测结果，以加深对系统的理解。

### 背景

如前一个概念39所述，创建并“玩转”模型是研发项目的重要组成部分。拥有一个*独立的*GUI，是在之前状态基础上增加的又一层便利。

### 解决方案

使用 streamlit 包¹ 来构建和分享基于你的（科学）数据的应用程序。

要通过 pip 安装，请使用命令 `pip install streamlit`。安装成功与否可以通过命令 `streamlit hello` 来验证，该命令会在浏览器中打开如图41.1所示的介绍性应用程序。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_175_0.png)

图 41.1：调用 streamlit hello 后在浏览器中显示的应用程序。

¹ https://pypi.org/project/streamlit/

https://doi.org/10.1515/9783111334608-049

下一步，我们构建包含 streamlit 包提供的小部件的脚本。当滑块被移动、按钮被点击或用户以任何其他方式与界面交互时，整个脚本将被重新运行。² 要调用脚本并在浏览器中打开应用程序，我们可以在命令行中运行

```
streamlit run path_to_file
```

与 voila 应用程序的情况类似（参见概念40），streamlit GUI 可以使用批处理脚本启动，如代码段41.1所示。第一步是激活所需的 Python 环境，切换到 streamlit 应用程序所在的目录，并使用命令 `streamlit run` 加上文件名作为参数来调用它。

**代码段 41.1：** 使用 *批处理* 脚本运行 streamlit 应用程序。

```
@echo OFF
rem https://gist.github.com/maximlt/531419545b039fa33f8845e5bc92edd6

set CONDAPATH=C:\Users\MatthiasHofmann\anaconda3
set ENVNAME=base

if %ENVNAME%==base (set ENVPATH=%CONDAPATH%)^
else (set ENVPATH=%CONDAPATH%\envs\%ENVNAME%)

call %CONDAPATH%\Scripts\activate.bat %ENVPATH%

REM Changing directory to path of the python (.py) file
cd "C:\Users\MatthiasHofmann\Documents\GitHub\ndata_playbook_II\_Manuscript\076"

REM Call the python script via streamlit
streamlit run code.py

REM Keeping console open
pause
```

生成的应用程序包含一些耦合的滑块，用于定义由A、B和C组分组成的三元配方的相对组成，类似于概念40中所示的。相应的代码在代码段41.2中给出。

**代码段 41.2：** streamlit GUI 的源代码。

```
import streamlit as st
import pandas as pd
import plotly.express as px

# add title
st.title("Cost_Modelling_for_Example_Formulation")

# calculate value of C from A and B
def update_c(*args):
    # calculate relative content of component C
    calc_value = 1 - st.session_state.a - st.session_state.b

    # set new value of slider "c"
    st.session_state["c"] = calc_value

# add horizontal role divider
st.divider()

# add Info text
"""This part of the formulation serves to define the
*relative* contents of components A, B and C in the
formulation. The content of C is calculated to
complement the formulation to an overall content of 1.
"""

# make sliders
a = st.slider("A", value=0.45, min_value=0.40, max_value=0.65,
             key="a", on_change=update_c)
b = st.slider("B", value=0.25, min_value=0.04, max_value=0.35,
             key="b", on_change=update_c)
c = st.slider("C", value=0.30, min_value=0.00, max_value=0.40,
             key="c", disabled=True)

# initialize session states
if "a" not in st.session_state:
    st.session_state["a"] = a

if "b" not in st.session_state:
    st.session_state["b"] = b

if "c" not in st.session_state:
    st.session_state["c"] = c

# write text
st.write(f"Sum_of_components_A,_B_and_C:_{a+_b_+_c:.2f}")

if a + b + c == 1:
    # success box
    st.success("Components_add_up_to_1!")
else:
    # error box
    st.error("Components_do_not_add_up_to_1!")

# add horizontal role divider
st.divider()

# caption
st.caption("Calculation")

# add Info text
"""
In this section, the theoretical cost assuming a certain unit
cost scenario (see sidebar for selection) and taking into account
the selected formulation is calculated.
"""

# add options to sidebar
cost_option = st.sidebar.selectbox(
    "Select_a_cost_scenario",
    ("optimistic", "pessimistic"),
    index=1  # select "pessimistic" scenario as default
    )

# define structure for unit costs (for simplicity: dict of dicts)
unit_cost = {
    "optimistic" : {"a" : 2.0, "b": 3.7, "c" : 5.3},
    "pessimistic" : {"a" : 2.9, "b": 5.7, "c" : 58.3},
    }

# calculate cost (== use a "model")
this_scenario_cost = \
    a * unit_cost[cost_option]["a"] + \
    b * unit_cost[cost_option]["b"] + \
    c * unit_cost[cost_option]["c"]

# Info text
f"""
Assuming the **{cost_option}** scenario, the chosen formulation
is connected to a unit cost of {this_scenario_cost:.2f} Euro/kg.
"""

# add horizontal role divider
st.divider()

# caption
st.caption("Visualization")

# add Info text
"""
This section visualizes the chosen composition and resulting cost.
"""

# build dataframe for visualization
data = pd.DataFrame.from_dict({
    "component" : ["A", "B", "C"],
    "relative_content" : [a, b, c],
    "price_contribution": [
        a * unit_cost[cost_option]["a"],
        b * unit_cost[cost_option]["b"],
        c * unit_cost[cost_option]["c"]
        ]
    })

# calculate relative price contribution
data["relative_price_contribution"] = \
    data["price_contribution"] / data["price_contribution"].sum()

# Define tabs
tab_comp, tab_price = st.tabs(["Composition", "Pricing"])


with tab_comp:
    # make plotly plot
    fig = px.pie(
        data,
        values="relative_content",
        names="component",
        hover_data=["relative_price_contribution"],
        hole=0.4,  # make pie chart a donut chart
        title="Relative_Formulation_Contents",
        color='component',
        color_discrete_map={
            'A':'lightcyan',
            'B':'cyan',
            'C':'royalblue'
            }
    )

    # This is the default. So you can also omit the theme argument.
    st.plotly_chart(fig, theme="streamlit", use_container_width=True)

with tab_price:
    fig = px.pie(
        data,
        values="relative_price_contribution",
        names="component",
        hover_data=["relative_content"],
        hole=0.4,  # make pie chart a donut chart
        title="Relative_Pricing_Contents",
        color='component',
        color_discrete_map={
            'A':'lightcyan',
            'B':'cyan',
            'C':'royalblue'
            }
        )

    # This is the default. So you can also omit the theme argument.
    st.plotly_chart(fig, theme="streamlit", use_container_width=True)

# show DataFrame
data
```

坚持使用这个简单的成本模型，我们现在可以从侧边栏选择*乐观*或*悲观*的成本场景（见图41.2）。此外，我们选择根据用户的选择，以相对含量或相对成本贡献的方式来可视化配方。

### 讨论

为了实现从传统脚本（这是许多自然科学家进入Python世界的起点）到构建应用程序的过渡，强烈建议使用 streamlit。它允许你保持代码的“脚本式”特性。要进行过渡，请使用以下命令运行你的脚本

```
streamlit run my_script.py
```

并等待浏览器打开。当你逐个添加交互功能时，streamlit 应用程序会在重新加载时发生变化和增长。你想要能够更改，例如，配方组分的相对含量？只需将现有的固定数字变量替换为滑块（参见代码段41.2）。类似地，更改场景，即可以通过从下拉菜单中选择多个离散选项来实现。根据你的用例，你的应用程序可能还有更多相关的小部件。同样，广泛的在线文档是宝贵的信息来源。³

![](img/7b97f048c0dcbcd71de44d33ce7170a6_180_0.png)

图 41.2：根据用户输入可视化三元配方组分和成本组成的最终 streamlit GUI。

### 延伸阅读

有关在社区云中部署、管理和共享应用程序的信息，请参见概念47。

³ https://docs.streamlit.io/library/api-reference/widgets

## 42 应对实验数据不足的问题

### 问题

你希望基于实验数据构建模型，但目前实验数据（还）不够充足。

### 背景

与传统的*数据科学*主题不同，*科学数据*领域的主要挑战之一在于缺乏——注意：这是个流行词！——“大数据”，即大量的*观测值*。与例如购买相关或用户活动相关的数据不同，实验数据并非偶然产生。实验需要经过周密规划（带有明确目的）（概念26和概念27），仔细执行并精确分析。只有这样，你才能达到开展类似数据科学活动的起点。换言之：观测，即实验，成本高昂，通常涉及相当多的——有偿——工作时间。因此，可以理解的是，实验性的高质量实验数据，讽刺地成为了许多自然科学领域数据科学项目中最稀缺的资源，例如在（或多或少）常规环境下进行的工业配方研究。

### 解决方案

将统计*自助法*与你所掌握的实验流程知识相结合。

从更广泛的意义上说，自助法属于*重采样方法*的范畴。其核心思想是从已有的（实验）数据集中建模整个系统的特征。更技术性地说，自助法假设，通过对现有样本数据进行*有放回的重采样*，可以模拟从样本数据推断总体的过程，如图42.1所示。

本质上，自助法让你能够用更少的资源做更多的事。在我们的案例中，我们可以解决（总是）手头实验数据不足的问题。通过采用类似自助法的方法，我们可以基于实际进行的实验，并结合实验流程的（统计）知识，更好地描绘实验输入与相应结果之间的“真实”关系。由此，我们可以生成额外的（你也可以称之为“合成的”）实验，这些实验可用于创建改进的模型。

让我们深入探讨允许我们这样做的基本假设。归根结底，关键在于认识到，即使是化学和材料科学——至少在本文所涵盖和阐述的领域背景下——也并非精确科学。不确定性潜伏在*输入*和*输出*两端，如图42.2所示。实验链两端的不确定性来源与以下问题相关：

- 化合物是否按照计划精确称量？
- 精确称量的化合物是否被妥善记录？
- 所使用的化合物是否符合声明的规格？
- 所使用的容器和设备是否没有前次实验的残留痕迹？
- 材料是否经历了某些老化效应？
- 分析设备是否经过适当校准和维护？
- 分析设备是否被正确操作？

这些当然只是需要考虑的少数几点。¹ 既然存在如此多的潜在误差来源，处理这些情况基本上有两种方式。要么你试图消除所有误差，这在经济上意义不大，而且更糟的是，我们最终得到的实验会更少。或者，我们可以接受这些不确定性所提供的知识，并利用它们为我们少量但已有的实验增添见解。

¹ 更不用说“未知的未知”了。

接下来，我们将从实际进行的实验出发，为它们“设想替代性的结局和开端”，同时考虑与输入端或输出端相关的不确定性。

在*输入*端，不确定性主要源于将计划转化为现实的精确度。为简单起见，我们假设指定的质量以0.25克的精度进行称量。根据你的实际流程，不确定性可能更大或更小，这取决于混合设备的转速、施加的储存温度等等。此外，这些限制可以在某个合理的阈值之上增加，以了解更多关于你的系统的信息。有趣的是，这也是人际因素开始发挥作用的部分。一个悲观的人对他人的工作信心不足，可能会在这里定义更大的潜在误差范围，而一个更积极的人可能会采用上例中天平上指定的精度。

如代码清单42.1所示，我们选取前15个实验作为给定数据，并希望基于*计划的*称重样本生成额外的实验。考虑到每批次大小为100克，我们假设每个称重步骤的最大个体误差为0.75克。因此，我们假设每个实际组分的质量可能低于或高于此值，与其他组分的含量无关。为简单起见，我们将只抽取一个随机值来增加或减少计划质量。在给定的示例中，基于实际进行的15个实验，我们最终得到总共60个配方。生成的45个实验可以被视为“替代实验”，你甚至可能在不知不觉中进行过这些实验。

**清单42.1：** 在自然科学实验中融入自助法。

```python
import pathlib
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

# ensure consistent random state
np.random.seed(seed=202309)

# define data path
path_data = pathlib.Path().cwd().parent.parent \
    / "_Data_and_code" / "_data"

# get formulation composition
compositions_meas = pd.read_excel(
    path_data / "_raw" / "composition" / "composition.xlsx",
    usecols="B:E",
    nrows=15,  # restrict to first 15 experiments
    ).set_index("id")

# assume formulation batches of 100g in each experiments
compositions_meas *= 100

# check total mass
compositions_meas["total_mass_g"] = compositions_meas.sum(axis=1)

# add information on origin
compositions_meas["source"] = "experiment"

# # "push back index"
# compositions = compositions.reset_index()

# define a function to pull a random(!) error
def get_random_uncertainty(limit : float = 1):
    """
    returns a random floating-point number to be used as error
    """

    # get uncertainty
    uncertainty = np.random.uniform(-limit, limit)

    # return
    return uncertainty

# init list of dicts
list_dicts = []

# set(!) weigh-in maximum error
error_limit = 0.75  # [g]

# get possibly analyzed alternatives for each target(!) formulations
for i, row in compositions_meas.iterrows():
    # number of "created" experiments per actual experiments
    for _ in range(3):
        # determine "alternative" possible compositions of experiments
        _a = row["A"] + get_random_uncertainty(limit=error_limit)
        _b = row["B"] + get_random_uncertainty(limit=error_limit)
        _c = row["C"] + get_random_uncertainty(limit=error_limit)

        # merge "alternative" composition to a row
        _row = {"id" : i, "A" : _a, "B" : _b, "C" : _c,
                "source" : "generated"}
        # append to list
        list_dicts.append(_row)

# convert list of dicts to DataFrame
compositions_created = pd.DataFrame(list_dicts).set_index("id")

# calculate total mass
compositions_created["total_mass_g"] = compositions_created. \
    iloc[:,:3].sum(axis=1)

# combine the dataframe
compositions = pd.concat([compositions_meas, compositions_created])

# calculate new relative contents
for comp in ["A", "B", "C"]:
    # scale
    compositions[comp] /= compositions["total_mass_g"]
```

## 42 应用多目标优化解决逆向问题

### 问题

你希望获得关于如何混合特定组分以获得实验数据支持的衍生特性的建议。

### 背景

到目前为止，我们使用了更复杂（实验特性）或更简单（单位成本）的模型，在假设某些配方组分输入的情况下，来获得预测值。换句话说，我们一直在回答这类问题：*如果我们选择A、B和C组分的特定混合物，成本是多少，预期的实验特性（基于现有实验数据和基于此构建的模型）是什么？*

当然，这是一个很好的工具，但在大多数情况下，更相关的问题是反过来提出的，例如：*一个混合物的组分是什么，其最大单位成本为X，且不超过特定的粘度Y，同时拉拔力至少为Z？* 除了成本和科学考虑之外，在项目的后期阶段可能会引入额外的约束，例如需要将某种组分的含量保持在临界水平以下，以满足最终客户产品的分类要求法规。

从技术术语上讲：我们使用带约束的多目标优化。

### 解决方案

使用pymoo包¹在Python中利用多目标优化。

*pymoo*包背后的理念是提供一组约束，例如最大成本和最小开放时间要求。基于可用模型，该工具将提供一组可能的输入配置（也称为*设计空间*），以实现所需的输出（也称为*目标空间*）——如果可行的话——如代码段43.1所示。为了延续之前将模型视为输入和输出之间“桥梁”的比喻（参见概念37中的图37.1），我们现在将从另一个方向，即从右向左走过这座桥。

1 https://pypi.org/project/pymoo/

https://doi.org/10.1515/9783111334608-051

174 — 应用多目标优化解决逆向问题

清单43.1：使用pymoo包在约束条件下进行多目标优化。

```python
# %% pymoo tutorial
# see https://pymoo.org/getting_started/part_2.html

import pathlib
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import plotly.express as px

from pymoo.core.problem import ElementwiseProblem

# algorithm
from pymoo.algorithms.moo.nsga2 import NSGA2
from pymoo.operators.crossover.sbx import SBX
from pymoo.operators.mutation.pm import PM
from pymoo.operators.sampling.rnd import FloatRandomSampling

# termination
from pymoo.termination import get_termination

# minimize
from pymoo.optimize import minimize

# compromise programming
from pymoo.decomposition.asf import ASF

from sklearn.utils import check_array

class MyProblem(ElementwiseProblem):

    def __init__(self):
        super().__init__(
            n_var=3,  # number of variables/"factors"
            n_obj=2,  # number of objectives/"responses"
            n_ieq_constr=3,  # number of inequality constraints
            n_eq_constr=1,  # number of equality constraints
            xl=np.array([0.0, 0.0, 0.0]),  # lower limits
            xu=np.array([1.0, 1.0, 1.0])  # upper limits
        )

        # file to gplearn model
        self.gplearn_models = pd.read_pickle(
            pathlib.Path().cwd().parent /
            "073" / "compiled_results.pcl")

        # define name of variables
        self._names_var = ["A", "B", "C"]
        self._names_obj = ["time_s", "cost"]

        # info
        print(self.gplearn_models.iloc[:,:2])

        # info
        print("MyProblem_initialized")

    def _evaluate(self, x, out, *args, **kwargs):
```

170 — 处理实验数据不足

```python
# plot
for sample, sample_data in compositions.groupby(by="id"):
    # set source as index column
    sample_data = sample_data.set_index("source")
    # restrict to columns A, B and C
    sample_data = sample_data.iloc[:,:3]

    # show experiments
    p = sample_data.plot(kind="line", marker="o")

    # add guide to the eye lines
    for i in sample_data.loc["experiment",:]:
        # add horizontal line
        plt.axhline(i, linewidth=0.75, alpha=0.75, color="k")

    # add label
    plt.ylabel("Relative_content_/_[1]")

    # add title
    plt.title(f"Experiments_based_on_{sample}")

    # rotate x-ticks
    plt.xticks(rotation=70)

    # set figure size
    plt.gcf().set_size_inches(4,8)

    # show plot
    plt.show()

    break
```

> 调整代码以生成更多，例如30或1000个基于最初实际进行的15个实验的生成实验。对应于图42.3的图表如何变化？这与你作为自然科学家的直觉相符吗？

在上面的代码中，只考虑了输入端。这一侧的不确定性源于所涉及设备的（指定的）（不）精确性，或执行计划的精确性——从这个意义上说，是人为因素。因此，最大不确定性范围在一定程度上必须被*假设*，而不能被精确测量。

另一方面，*输出*，即提取的特性（如峰位置、粘度等），与不确定性计算相关的最大误差可以通过对同一样本重复进行*测量*来获得。² 基于这些重复测量，可以确定评估不确定性的最大误差。

² 当然，这仅在非破坏性测试以及样本在后续测量之间没有（显著）变化的情况下才可能，即非反应性混合物。如果你的情况无法对同一样本进行重复测量，你将不得不采取次优方法来估计方法的最大误差：制备相同配方的多个批次并进行测量以创建重复样本。

最后，随机修改的输入与相应的随机修改输出相结合，将使你能够访问许多额外的“替代结局”，这些结局由于统计原因你未曾观察到。但尽管如此，基于一些现有实验和一些过程知识，手头观察数据不足的问题可以大大缓解。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_186_0.png)

**图42.3：** 基于最初“假设”的实验，考虑典型过程误差的替代“生成”三元配方。

### 讨论

可能会产生这样的问题：为什么（或为什么不）从某个范围中抽取随机均匀分布的不确定性来修改预期的输入值和观察到的输出是有意义的。坚持这一程序的一个显著原因是认识到这样一个事实：我们不确定我们的*锚点*，即实际进行的实验本身是否严格按照计划制备，以及观察到的实验结果（或衍生特性）是否位于现在均匀分布的中心。³ 至少在大多数现实场景中似乎是这样，尤其是在试图以*事后*方式理解历史数据时。

在这种方法中应该考虑什么？首先，至关重要的是“真实”实验*锚点*彼此之间要足够远。只有这样，实验方法才能分辨出通过修改研究组分的某些方面和/或应用的处理参数所引起的效果。上述概述的概念的目标是将最初“硬性”的测量实验值转化为一个潜在替代结果的“云”，这些结果在考虑输入和处理端的误差以及表征误差的情况下可能发生。该过程的概述如图42.4所示。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_187_0.png)

### 延伸阅读

关于引导法的介绍，请参阅*Bootstrap Methods- With Applications in R*⁴和*Bootstrapping- An Integrated Approach with Python and Stata*。⁵

³ 至少在输出端，可以认为观察值服从非均匀分布，前提是输入被精确知道并如实记录。
⁴ https://link.springer.com/book/10.1007/978-3-030-73480-0
⁵ https://www.degruyter.com/document/doi/10.1515/9783110693348/html?lang=en

## 43 应用多目标优化解决逆向问题

```python
# 问题重写为“最小化”和“小于等于”

# 变量
x0 == A
x1 == B
x2 == C

# 目标
f1 : 最大化开放时间，即 "time_s" == 最小化
    负的 (!) "time_s"
f2 : 最小化成本（本地定义）

# 不等式约束
# 参见 https://pymoo.org/constraints/index.html
g1 : A >= 0
g2 : B >= 0
g3 : C >= 0

# 等式约束
h1 : A + B + C = 1

walkthrough://vscode_getting_started_page
# 参数范围 --> 在 __init__ 中定义
所有组分 A、B 和 C 的范围为 0 .. 1
```

```python
# 目标函数
# "time_s" 的模型
f1 = -self.get_prediction_for(1, x, show_info=False)
# 配方成本的模型
f2 = self.get_cost(x)

# 不等式约束
g1 = 0.25 - x[0]  # 组分 A 的最小值为 0.25
g2 = x[1] - 0.4   # 组分 B 的最大值为 0.4
g3 = -x[2]

# # 等式约束（“组分之和必须为 1”）
h1 = x[0] + x[1] + x[2] - 1

# 目标的最小/最大值
out["F"] = [f1, f2]
# 不等式约束
out["G"] = [g1, g2, g3]
# 等式约束
out["H"] = [h1]


def get_cost(self, x):
    # 成本函数，单位：欧元/千克
    return x[0]*14.00 + x[1]*8.00 + x[2]*3.75


def get_prediction_for(self, model_nr,
        experimental_settings, show_info=True):

    # 信息
    if show_info:
        print("predicting", self.gplearn_models.at[
                model_nr, "target_column"])
        print("with_input_for", self.gplearn_models.at[
                model_nr, "factor_columns"])

    # 转换为 Series
    experimental_settings = pd.Series({
            "A" : experimental_settings[0],
            "B" : experimental_settings[1],
            "C" : experimental_settings[2]
            })

    # 获取转换器
    transformer = self.gplearn_models.at[
        model_nr, "symbolic_transformer"]

    # “收集”输入
    x_list = []
    for entry in self.gplearn_models.at[
            model_nr, "factor_columns"]:
        # 获取输入
        x_list.append(experimental_settings[entry])

    # 类型转换
    X = check_array(np.array([x_list]), dtype=object)

    # 转换
    X_transformed = np.hstack((
                        X,
                        transformer.transform(X)
                        ))

    # 获取估计器
    estimator = self.gplearn_models.at[
        model_nr, "ridge_estimator"]

    # 估计
    prediction = estimator.predict(X_transformed)[0]

    # 返回
    return prediction


# 定义待求解的“问题”
problem = MyProblem()


# %% 初始化算法

algorithm = NSGA2(
        pop_size=1500,  # “帕累托前沿”上的结果数量
        n_offspring=5,
        sampling=FloatRandomSampling(),
        crossover=SBX(prob=0.9, eta=15),
        mutation=PM(eta=20),
        eliminate_duplicates=True
        )

# %% 定义终止准则

termination = get_termination("n_gen", 15)


# %% 优化

res = minimize(
    problem,
    algorithm,
    termination,
    seed=1,
    save_history=True,
    verbose=True
)

# “获取”结果
X = res.X  # --> “设计空间”
F = res.F  # --> “目标空间”

# %% 汇总预测结果

predictions = pd.concat([
    pd.DataFrame(X, columns=problem._names_var),
    pd.DataFrame(F, columns=problem._names_obj)
], axis=1)
# 修正最大化目标 "time_s" 列的符号
predictions["time_s"] *= -1

# 显示目标空间的散点图
predictions.plot(x="time_s", y="cost", marker="o", linestyle="")
plt.show()

# 显示设计空间
fig = px.scatter_ternary(predictions, "A", "B", "C",
                          hover_data=["time_s", "cost"])

fig.write_html("design_space.html")
```

请注意，pymoo 允许您调整众多参数，并根据所选约束，从相同的、基于实验支持的底层模型中得出不同的结论和推荐操作。在上面的代码片段中，我们利用了*不等式约束*（例如“组分 B 的相对含量必须低于某个阈值”）以及*等式约束*（“所有使用组分的相对含量之和必须为一”）。可以根据需要向优化中添加更多约束。

> 增加 `pop_size` 和 `get_termination` 函数中指定的值，以检查其对获得的预测值数量的影响。您也可以尝试添加额外的（不）等式约束。

### 讨论

所提方法的一个基本假设是模型的独立性。这意味着每个特性，即输出，都可以由相应的输入来描述。换句话说：给定一组特定的输入（在我们的情况下仅为组分 A、B 和 C 的相对组成），我们可以获得第一个属性的预测、第二个属性的预测，依此类推。某些输出特性之间可能存在相关性甚至因果关系（参见概念 44）的观察，在此场景中并不相关。

用于多目标优化的另一个替代包是 pyomo。² 请注意，pymoo 只是另一个工具。其目的是提供一系列可供选择的选项。通常，pymoo 用于在考虑指定约束的情况下，在*设计空间*和*目标空间*之间建立联系。尽管约束通常会显著缩小可能性范围，但可能仍有众多“解决方案”可供选择。此时，选择*您的*解决方案再次是一个选择/偏好的问题。

在介绍*设计空间*和*目标空间*之间关系的示例中，输入 x1 和 x2 的某种组合与输出 f1 和 f2 的某种组合相关联（参见图 43.1 和图 43.2）。由于假设的约束，设计空间和目标空间中都存在一个“缺口”。有趣的是，根据满足与输出 f1 和 f2 相关的约束的重要性权重，“最佳”解决方案可能会从缺口的一端移动到另一端。

![图 43.1：由 pymoo 包识别的最优解。每个点对应于多目标优化问题的一个解。假设优化目标 f1 和 f2 的重要性相等，“星号”解代表该集合中的首选解。](img/7b97f048c0dcbcd71de44d33ce7170a6_193_0.png)

² https://pypi.org/project/Pyomo/

## 目标重要性为 10:1 时的最佳折衷方案

![图 43.2：由 pymoo 识别的解，并假设多目标优化目标的权重为 10:1，高亮显示了设计空间（星号）。在实际场景中，这对应于，例如，获得配方，其中降低成本“比满足特定经验属性标准重要 x 倍”。](img/7b97f048c0dcbcd71de44d33ce7170a6_194_0.png)

## 44 确保预期的因果关系

### 问题

您有一个关于输入、观测输出之间，或仅输出之间因果关系的假设，您希望基于现有实验数据对其进行验证/证伪。

### 背景

拥有一个统计模型是很好的，但理解因果关系，即*为什么*，甚至在科学家的心智模型中，才是对特定系统“理解”的关键。这意味着，即使有一个功能完美的“统计”模型可用，除非科学家理解相互作用的*为什么*，否则他或她不会完全满意。

### 解决方案

使用 dowhy 包（读作 *do why*？）¹ 进行因果推断，该包支持对因果假设进行显式建模和测试。

dowhy 包背后的思想是在变量和结果之间绘制因果关系。伴随着这种假设的关系，有一个被称为*因果图*的心智模型，它表示可观测量之间的原因或影响。该图也可以被理解为具有一定领域知识水平的科学家提出的一个假设。dowhy 包仅帮助检查可用数据是否与关于因果图的指定假设相矛盾。

该包易于访问的*四步接口*旨在通过以下方式鼓励机器学习领域的非专家进行因果思维和分析：

1.  建模一个因果推断问题，考虑领域知识和假设，即创建一个*因果图*，
2.  考虑前一步骤中做出的假设，确定因果效应的表达式，即*因果估计量*，
3.  使用统计方法（如匹配或工具变量）估计该表达式，最后
4.  使用各种稳健性检查来测试估计的有效性。

¹ https://pypi.org/project/dowhy/
https://doi.org/10.1515/9783111334608-052

在以下示例中，我们通过 dowhy 生成了一组合成数据，并使用上述介绍的四步方法进行分析。数据生成和基本可视化在代码部分 44.1 中给出。

## 清单 44.1：使用 dowhy 进行因果分析。

```python
# based on
# https://microsoft.github.io/dowhy/example_notebooks/tutorial
# -causalinference-machinelearning-using-dowhy-econml.html
# https://microsoft.github.io/dowhy/example_notebooks/dowhy_
# confounder_example.html?highlight=slope

# imports
import matplotlib.pyplot as plt
# import two modules from "dowhy" in one line
import dowhy.datasets, dowhy.plotter
import seaborn as sns

# set treatment (viscosity) as causal for the outcome (performance)
effect = True

# build sample data set
data_dict = dowhy.datasets.xy_dataset(
    20,  # number of samples
    effect=effect,
    num_common_causes=1,
    is_linear=False,
    sd_error=0.75
)

# get DataFrame
df = data_dict['df']
# rename columns to match the envisioned example
df.columns = ["Viscosity", "Performance", "Temperature", "pH"]
# tune values
df["Temperature"] += 20
df["Performance"] += 75
# show info / DataFrame structure
print(df.head())

# specify "outcome", "treatment" and "cause"; these are the terms
# used in causal analysis
outcome = "Performance"
treatment = "Viscosity"
# one cause
common_causes = "Temperature"
# # two causes
# common_causes = ["Temperature", "pH"]

# plot sample data via (dowhy built-in) function
dowhy.plotter.plot_treatment_outcome(
    df[treatment],
    df[outcome],
    df["pH"]
)
# show plot
plt.show()
```

## 182 — 确保预期的因果关系

```python
# make custom "plot_treatment_outcome"-like plot
x = "pH"  # use "pH" as variable on the x axis
for _c in [treatment, outcome]:
    plt.scatter(
        df[x],
        df[_c],
        label=_c
        )
# plot cosmetics
plt.xlabel(x)
plt.ylabel("\n".join([treatment, outcome]))
plt.legend(frameon=False, fontsize=12)
# save custom plot
plt.savefig(
    "modified_plotter_type.png",
    dpi=300,
    bbox_inches="tight"
    )
# show
plt.show()

# pairplot to show variable dependencies
sns.pairplot(
    df,
    height=3.5,
    corner=True,  # don't add axes to the upper triangle
    diag_kind="hist"
    )

# save pairplot
plt.show()

# %% step 1: Model the problem as a causal graph
#

# define model, i.e. build causal graph
model= dowhy.CausalModel(
    data=df,
    treatment=treatment,
    outcome=outcome,
    common_causes=common_causes
    )


# %% step 2: Identify causal effect using properties of the formal
# causal graph
#

identified_estimand = model.identify_effect(
    proceed_when_unidentifiable=True
    )
print(identified_estimand)

# %% step 3: Estimate the causal effect
#

estimate = model.estimate_effect(
    identified_estimand,
    method_name="backdoor.linear_regression"
    )
```

```python
print(estimate)
# ## Realized estimand
# b: Performance~Viscosity+Temperature
# Target units: ate

# ## Estimate
# Mean value: 1.876112877792039
print(f"DoWhy estimate of causal effect is {estimate.value}")
# DoWhy estimate of causal effect is 1.876112877792039

# Plot slope of line between action and outcome = causal effect
dowhy.plotter.plot_causal_effect(
    estimate,
    df[treatment],
    df[outcome]
    )
# show
plt.show()


# %% step 3b: Getting more from the "estimate"
#

# get intercept and slope
intercept = estimate.intercept
slope = estimate.value
# get error information
std_error = estimate.get_standard_error()[0]
ci = estimate.get_confidence_intervals()[0]

# plot "experimental" data and best causal fit
plt.plot(
    df[treatment],
    df[outcome],
    "ko",  # black (k) dot markers (o)
    zorder=1  # plot markers on top layer
    )
plt.plot(
    df[treatment],
    df[treatment]*slope+intercept,
    "r-",  # red solid line
    alpha=0.5,  # opacity
    zorder=1  # plot markers on top layer
    )
# plot fit lines from each experimental point
for _i, _row in df[["Viscosity", "Performance"]].iterrows():
    # info
    for _s in ci:
        plt.axline(
            (_row["Viscosity"], _row["Performance"]),
            slope=_s,
            alpha=.10,
            zorder=0
            )

# get axes
ax = plt.gca()

# info text
```

```python
plt.text(0.05, 0.1,  # x and y-coordinates
         f"Slope:_{slope:.2f}_\$\pm$_{std_error:.2f}",  # 2-decimals
         transform=ax.transAxes  # use axes coordinate system
         )

# specify y-range
plt.ylim(bottom=0)
# label cosmetics
plt.xlabel(treatment)
plt.ylabel(outcome)

# get literal results description
estimate.interpret()

# save plot
plt.savefig(
    "modified_causal_effect.png",
    dpi=300,
    bbox_inches="tight"
    )

# show plot
plt.show()

# %% step 4: Refuting the estimate
#
# A) Adding a random common cause variable
res_random = model.refute_estimate(
    identified_estimand,
    estimate,
    method_name="random_common_cause"
    )
print(res_random)
# Refute: Add a random common cause
# Estimated effect:1.876112877792039
# New effect:1.876864110685575
# p value:0.49

# B) Replacing treatment with a random (placebo) variable
res_placebo = model.refute_estimate(
    identified_estimand,
    estimate,
    method_name="placebo_treatment_refuter",
    placebo_type="permute"
    )
print(res_placebo)
# Refute: Use a Placebo Treatment
# Estimated effect:1.876112877792039
# New effect:0.025135938683012428
# p value:0.48
```

总之，我们提出了一个由*因果图*（见图 44.1）表示的假设，并使用 dowhy 提供的严谨方法来检验目前可用的（实验）数据是否与该假设相矛盾。所选方法的驳斥证实了我们示例中粘度与功率之间的因果关系（见图 44.2）。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_200_0.png)

图 44.1：表示实验参数与结果之间关系假设的因果图；就因果分析而言，*性能*被视为*结果*，*粘度*被视为*处理*，*温度*被视为影响粘度和性能的*共同原因*。接下来要回答的问题是，考虑到所有可用数据，粘度（*处理*）是否对性能（*结果*）的观测值具有因果效应。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_200_1.png)

图 44.2：基于 dowhy 结果的性能（y 轴上的结果）与粘度（x 轴上的处理）之间因果关系的可视化。

> 通常，*数据*并非*拟合*到模型，而是调整或“调优”模型参数以“拟合”由收集的*数据*所代表的实验结果。

### 讨论

运用*因果推断*的概念既带来好处也带来挑战。先前介绍的*因果图*应被理解为用于“对照”可用实验数据进行检验的潜在（思维）模型或假设。幸运的是，自然科学家通常会在头脑中创建这些模型。这也是理解特定系统内关系的整体过程中的一步，在这个过程中，数据科学方法与专业知识或“直觉”相结合。如果你已经有一些假设，你可以将它们绘制为因果图，并用现有数据进行检验。与这些模型相关的挑战在于，它们很少被如此彻底地记录下来，并且大多只存在于少数人的头脑中。将其可视化地固定下来有几个优点，包括：

-   模型对同事和合作者更广泛、更清晰的可访问性，促进更高质量的交流和讨论，
-   为后续可视化假设演变提供带时间戳记录的可能性，以及
-   基于实验数据对所描述假设进行系统验证的可能性。

至关重要的是要认识到，一个假设，即因果图，不能被主动证明是正确的。只能发现现有的实验数据与所提出的因果图不一致。从这个意义上说，因果推断所能提供的唯一事情，就是在给定（有限的）实验数据的情况下，对以因果图描述的假设进行证伪。因此，如果一个因果图*尚未*被证伪，这可能意味着假设的模型实际上是正确的，或者你只是还没有收集到足够的实验数据来证伪它。所以，即使有了这个额外的工具，仍然需要经验丰富的科学家的判断。

### 延伸阅读

*因果分析*领域的先驱是朱迪亚·珀尔。在他的《*为什么*》一书中，他提供了关于这个主题的信息丰富且有趣的概述，以及这种方法可能尚未进入常规自然科学研究的一些原因。有关最新版本 dowhy 的更详细信息可在线获取。²

## 分享项目

在你为个人日常使用开发了一套实用的函数和工具之后，你可能会考虑与所在机构的同事分享你的进展，或者只是想有一个便捷的方式以便日后返回使用，或在其他设备上使用。

## 45 构建用于分发的文件

### 问题

你收集了一些你认为有用的函数，并希望与同事分享，这样他们就不会浪费时间重复已有的工作。

### 背景

让我们面对现实：在你作为自然科学家的工作中，某个时刻你会想，自己是否真的是第一个尝试基于现有实验文件执行特定操作的人，例如解析其内容以与对应其他样本的同类文件进行比较。你很可能不是。此外，这本应是特定设备供应商应该考虑的事情，而不是你。然而，实际上，为了成为一名依赖坚实数据基础的高效科学家，你也需要掌握这方面的技能。事实上，近年来，自然科学研究与开发技能似乎比以往任何时候都更紧密地与数据管理和分析技能联系在一起。

### 解决方案

使用 poetry-package¹ 来打包和分发你的代码。
手头有合适的 toml 文件（参见概念 12），构建源代码和轮子归档就像导航到项目文件夹并运行

```
poetry build
```

命令一样简单。完成后，将在 toml 文件所在层级创建一个名为 dist 的文件夹，其中包含 .tar.gz 和 .whl 文件。这些文件可以被分发并用于安装。这些文件还包含有关生成包版本的信息，在我们的例子中是 0.1.0（参见截图图 45.1）。

1 https://pypi.org/project/poetry/

https://doi.org/10.1515/9783111334608-054

![](img/7b97f048c0dcbcd71de44d33ce7170a6_204_0.png)

**图 45.1：** 由命令 `poetry build` 在 *dist* 文件夹中生成的文件。

### 讨论

除了 Python 打包权威机构 (PyPA)² 建议的方法外，还有许多其他方式可以打包 Python 项目。正如一篇博客文章³ 所概述的，现有的 Python 包专注于环境管理、Python 版本管理、包管理、包构建和发布，或这些方面的组合。根据你的工作重点，某些工具可能比其他工具更相关。

### 延伸阅读

使用 `poetry` 的 `build` 命令的 `--format` 选项，可以将生成的文件限制为仅 *wheel* 或 *sdist*。⁴

² https://packaging.python.org/en/latest/tutorials/packaging-projects/
³ https://alpopkes.com/posts/python/packaging_tools/
⁴ https://python-poetry.org/docs/cli/#build

## 46 推送到包索引

### 问题

你想通过包索引将一组（被认为是）有用的函数作为 Python 包分享出去，这样同事和/或 Python 社区就不会浪费时间重复已有的工作。

### 背景

通常，在你学习 Python 的早期阶段，你就接触过作为 Python 社区开发和共享的软件仓库和来源的 The Python Package Index (PyPI)。一旦你觉得准备好为这个社区做出贡献，就有机会从用户转变为包作者。
你所需要的，只是 PyPI 上的一个账户。

> 为了理解发布包的过程，强烈建议使用 TestPyPI 而不是 PyPI。顾名思义，它是 The Python Package Index 的一个独立实例，允许你尝试分发工具和流程，而不会影响真实的索引。因此，下面将演示发布到 TestPyPI。

### 解决方案

要将包发布到包索引，我们需要从相应索引的网站获取一个账户，并相应地配置 poetry。
导航到 https://test.pypi.org/，注册一个账户并登录（参见图 46.1）。
下一步，我们需要从 TestPyPI 获取一个令牌，以便能够发布创建的包。因此，我们可以按照链接到 https://test.pypi.org/manage/account/token/，或者通过账户设置页面导航到那里，以到达图 46.2 所示的页面。
接下来，我们需要在 poetry 中指定发布包的位置以及使用哪个凭据。要发布的仓库或索引通过 `poetry config` 命令声明。这里我们想将 TestPyPI 引用为 `test-pypi`，并将 `https://test.pypi.org/legacy/` 设置为应用程序编程接口 (API) 端点，文件将被上传到该端点。总体而言，需要运行以下命令来配置 poetry 以发布到 TestPyPI 的专用端点。

```
poetry config repositories.test-pypi https://test.pypi.org/legacy/
```

![](img/7b97f048c0dcbcd71de44d33ce7170a6_206_0.png)

**图 46.1：** TestPyPI 登录页面的截图。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_206_1.png)

**图 46.2：** 在 TestPyPI 中创建令牌。

一旦我们指定了发布位置，就需要指定如何发布以及使用哪个用户账户发布。可以使用以下命令将之前获得的令牌与 poetry 中的 `test-pypi` 仓库关联起来

```
poetry config pypi-token.test-pypi pypi-XXX
```

其中 `pypi-XXX` 代表按下图 46.2 所示的 *Create token* 按钮后显示的一次性可见令牌。要最终将构建的包发布到 TestPyPI，我们导航到包的 `toml` 文件所在的目录并执行命令

```
poetry publish -r test-pypi
```

在控制台通知后，新发布的包将在你的 TestPyPI 账户的 *Your projects* 部分可见。

### 讨论

如前所述，TestPyPI 的目的是让你熟悉将自定义构建的 Python 包发布到索引的过程。如果你决定发布到“真正的”PyPI，上述过程中的以下步骤需要一些小的调整：

- 在 https://pypi.org/ 创建并登录你的账户。
- 从 https://pypi.org/manage/account/token/ 获取你的令牌。
- 使用以下命令将获得的令牌存储在 poetry 中

```
poetry config pypi-token.pypi pypi-XXXXXXXX
```

其中“pypi-XXXXXXXX”代表之前获得的令牌。

- 使用以下命令发布到 PyPI

```
poetry publish
```

无需明确指定要发布的仓库。

> 请注意，以特定版本号将你的项目发布到 PyPI 必然只能进行一次。这意味着在你对源代码进行了一些添加或更改后，你将无法使用相同的版本号重新发布你的包。为了帮助进行版本管理，poetry 提供了 `version` 命令，¹ 它显示项目的当前版本，或者如果提供了有效的版本升级规则（如 major、minor 或 patch），则“升级”项目的版本并将新版本写回 pyproject.toml。

### 延伸阅读

除了使用公开可访问的包索引 PyPI 和 test PyPI 之外，也可以在私有仓库中托管创建的包。²

¹ https://python-poetry.org/docs/cli/#version
² https://packaging.python.org/en/latest/guides/hosting-your-own-index/

## 47 分享 streamlit 应用程序

### 问题

你想部署，即（公开）提供一个使用 streamlit 开发的应用程序（参见概念 41），以便与特定群体分享你的发现和知识。

### 背景

通过以下方式启动 streamlit 应用程序

```
streamlit run file.py
```

将允许你在本地主机的浏览器中打开该应用程序。这可能是与*你的*数据进行交互和理解的一大步。然而，从此表示中得出的数据和信息通常需要被更大的团队理解。这在学术和工业研究的大多数领域都是如此。

### 解决方案

使用 streamlit¹（参见概念 41）结合你的 GitHub 账户（参见概念 4）来分享基于你的（科学）数据的 streamlit 应用程序。

要开始部署应用程序，像往常一样使用 `streamlit run file.py` 运行应用程序（参见概念 41）。在右上角，你会找到一个如图 47.1 所示的 *Deploy* 按钮。

从那里，你将被提示根据图 47.2 选择 *Streamlit Community Cloud* 或 *Custom deployment* 选项。

继续使用社区云选项，我们将被重定向到 https://streamlit.io/ 登录页面，在那里我们可以选择使用 GitHub 账户（参见概念 4）登录，如图 47.3 所示。授予权限后（参见图 47.4），streamlit 将能够从 https://share.streamlit.io/ 部署基于驻留在现有 GitHub 仓库中的文件的应用程序。

要进行部署，你需要指定 GitHub 仓库、分支和文件位置，如图 47.5 所示。

成功部署后，你的应用程序将通过提供的统一资源定位符 (URL) 访问。也可以指定应用程序是否

¹ https://pypi.org/project/streamlit/

https://doi.org/10.1515/9783111334608-056

## 47 分享 Streamlit 应用程序

![](img/7b97f048c0dcbcd71de44d33ce7170a6_209_0.png)

图 47.1：之前（概念 41）开发的 Streamlit 应用程序在浏览器中显示的截图。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_209_1.png)

图 47.2：点击图 47.1 中所示的“部署”按钮后可用的选项。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_209_2.png)

图 47.3：使用 GitHub 账户登录 Streamlit。

应允许任何拥有链接的人访问，或者仅允许通过电子邮件地址识别的用户列表中的特定用户访问。此外，在 Streamlit 的社区版本中，可以更改最初分配的 URL。²

> 2 上述应用程序可在 https://ternaryformulationmodel.streamlit.app/ 获取。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_210_0.png)

图 47.4：Streamlit 向 GitHub 请求权限。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_210_1.png)

图 47.5：要在 *Community Cloud* 中部署 Streamlit 应用程序，需要定义 GitHub 仓库、分支以及主文件的路径。

该应用程序也可以通过智能手机上的浏览器访问，如图 47.6 所示，具有自定义的图形用户界面（GUI）。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_211_0.png)

图 47.6：在社区云中部署的 Streamlit 应用程序在智能手机上打开。

### 讨论

如果依赖额外的依赖项，提供 `requirements.txt` 至关重要。³

### 延伸阅读

有关 Streamlit 的更多最新资源可在 Streamlit 博客部分 https://blog.streamlit.io/、应用程序库和文档中找到。

³ https://docs.streamlit.io/streamlit-community-cloud/deploy-your-app/app-dependencies

以下概念旨在解决迄今为止尚未涉及的其他方面。同样，重点是让你作为科学家的生活更轻松，以便你有更多时间专注于你的科学问题。

## 48 通过 black 确保代码风格

### 问题

你编写了一段代码或脚本，它——终于——能做你想做的事了，即内容是正确的，但格式不符合 Python 社区建议的众多惯例和规则。

### 背景

构成主要 Python 发行版中标准库的 Python 代码的编码惯例在 *PEP8* 文档中进行了总结。¹ 它也作为编写 Python 代码的指南和最佳实践汇编。

人们往往在专注于代码内容而非其格式的紧张时刻，倾向于忽略这些惯例。

### 解决方案

使用 `black` 包² 来确保你的代码符合 PEP8 的强制性格式化，以“节省时间和精力用于更重要的事情”。

使用包管理工具（如 `pip`）安装 black 后，导航到要格式化的目录或文件。在此示例中，我们要格式化代码清单 48.1 中所示文件的代码。因此，我们需要导航到包含该文件的目录并执行命令

**清单 48.1：** *未*使用 black 格式化的示例代码。

```python
import pathlib

def check_file_type(filename : str):
    # convert to Path
    file = pathlib.Path(filename)

    # get extension
    extension = file.suffix

    # return
    return extension
```

```python
# build dict of files to be read
files_dict = {
    "A" : "a.xlsx",
    "B" : "file_B.pdf",
    "C": "ResultsFileC.png"
}

# dict comprehension
file_exts = {k:check_file_type(v) for (k,v) in files_dict.items()}
```

```
black code_unformatted.py
```

请注意，使用 black 进行格式化不会修改文件的名称，只会修改其内容。

格式化过程完成后，控制台会打印出图 48.1 所示的成功消息。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_214_0.png)

**图 48.1：** 使用 black 成功重新格式化代码的通知。

结果是，格式化后的文件（见代码清单 48.2）不再包含连续的双空格和多余的换行符等。³

**清单 48.2：** 使用 black 格式化后的代码清单 48.1 中的代码。

```python
import pathlib

def check_file_type(filename: str):
    # convert to Path
    file = pathlib.Path(filename)

    # get extension
    extension = file.suffix

    # return
    return extension
```

```python
# build dict of files to be read
files_dict = {"A": "a.xlsx", "B": "file_B.pdf",
              "C": "ResultsFileC.png"}

# dict comprehension
file_exts = {k: check_file_type(v) for (k, v) in files_dict.items()}
```

³ 为了满足本书的格式要求，手动添加了一个额外的换行符。

### 讨论

black 包会就地格式化整个文件。这意味着无法将格式化限制在文件内的某些行。如上所述，这也意味着只有文件的内容被更改，其名称不会更改。当整个目录传递给 black 进行格式化时，文件和文件夹也是如此。

### 延伸阅读

代码风格在线上有完整描述。⁴

## 49 配置 pre-commit

### 问题

你希望确保与代码库相关的“维护”任务，例如代码格式化（见概念 48），*确实*被执行。

### 背景

当使用 git 等版本控制系统时，你希望在将更改提交到仓库*之前*识别代码中的基本问题。因此，想法是在实际提交更改之前，以自动化方式完成所有这些工作。

### 解决方案

使用 pre-commit 包¹ 来管理和维护多语言的预提交钩子。

第一步，我们将使用以下命令安装 pre-commit 包

```
pip install pre-commit
```

为了告诉 pre-commit 在提交前采取哪些操作，我们需要在仓库的根目录中创建一个名为 *.pre-commit-config.yaml* 的配置文件。这可以用来指向公共仓库。如果你正在寻找 Python 代码的格式化程序，配置文件可以包含代码清单 49.1 中所示的内容。

**清单 49.1：** 用于格式化 Python 代码的示例 *.pre-commit-config.yaml* 文件。

```yaml
repos:
-   repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v2.3.0
    hooks:
    -   id: check-yaml
    -   id: end-of-file-fixer
    -   id: trailing-whitespace
-   repo: https://github.com/psf/black
    rev: 22.10.0
    hooks:
    -   id: black
```

¹ https://pypi.org/project/pre-commit/

要安装 git 钩子脚本，我们需要运行命令

```
pre-commit install
```

命令行会显示消息 *pre-commit installed at .git\hooks\pre-commit* 来确认。通过此设置，每次提交到仓库时，pre-commit 都会自动运行。

要仅对单个文件（例如概念 48 中使用的未格式化 Python 文件）运行 pre-commit，请使用命令

```
pre-commit run --files code_unformatted.py
```

由于此文件不符合配置文件中定义的格式化选项的要求，控制台中会出现一些“Failed”消息（见图 49.1）。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_217_0.png)

**图 49.1：** pre-commit 针对*未*满足定义格式化要求的文件运行后生成的报告。

再次运行相同的命令，将得到整体“Passed”响应（见图 49.2），因为检测到的偏差已被处理，以符合通过 *.pre-commit-config.yaml* 文件传递给 pre-commit 的代码格式化工具提供的最佳实践和惯例。

![](img/7b97f048c0dcbcd71de44d33ce7170a6_218_0.png)

图 49.2：第二次运行后，pre-commit 针对满足定义格式化要求的文件生成的报告。

### 讨论

pre-commit 的目的是什么？主要思想是在你将更改提交到仓库（见概念 6）之前，捕获感知到的“错误”、不一致以及与普遍接受的最佳实践的偏差。因此，利用了 pre-commit 钩子。通常，Git 钩子是在 Git 仓库中发生特定事件时自动运行的脚本。它们允许你自定义 Git 的内部行为，并在开发生命周期的关键点触发可自定义的操作。它们存储在主项目文件夹内的隐藏 .git 文件夹中。

这里介绍了用于格式化 Python 代码的 pre-commit，但 pre-commit 适用于任何编程语言。幸运的是，已经有一个典型的 pre-commit 操作列表可供选择，例如修剪尾随空格以修复文件末尾。支持的钩子的完整列表可在线找到。² 如果你缺少某个操作，可以从 git 仓库创建新的钩子，该仓库可以是可安装的包或公开可执行文件。因此，该仓库必须包含一个 .pre-commit-hooks.yaml 文件。³

> 要关闭 pre-commit，请运行 `pre-commit uninstall`。

### 延伸阅读

更多信息可在 https://pre-commit.com/ 获取。

² https://pre-commit.com/hooks.html
³ https://pre-commit.com/#new-hooks

## 50 通过 PyQt 构建独立解决方案

### 问题

你希望在一个具有现代图形用户界面（GUI）的独立桌面应用程序中处理、即可视化和分析数据。

### 背景

到目前为止，我们主要是在脚本层面进行科学数据的读取、分析和显示。这对于更熟练的用户来说可能已经足够，但它限制了应用程序对更广泛受众的可访问性。

### 解决方案

使用 PyQt5 包¹ 来访问 Qt 跨平台 C++ 库的 Python 绑定。它们实现了高级应用程序编程接口（API），用于访问现代桌面和移动系统的许多方面。PyQt5 提供了构建一个有吸引力的 GUI 所需的所有元素。由于我们打算使用 plotly 来可视化捕获的实验数据（在概念 33 中了解更多关于生成交互式图表的信息），我们还需要安装 PyQtWebEngine 包。²

使用 PyQt5 需要一定的面向对象编程（OOP）经验无疑是有益的。这里我们使用文件 `main.py` 来调用我们自定义的窗口，该窗口继承自 `QMainWindow` 类，如代码段 50.1 所示。

**清单 50.1：** 启动 PyQt5 GUI 的主文件。

```python
from PyQt5.QtWidgets import QApplication

# custom defined main window of the application
import MainWindow

if __name__ == "__main__":
    # create and instance of QApplication
    app = QApplication([])
    # use the custom MainWindow
    window = MainWindow.MainWindow()
    window.show()
    app.exec_()
```

¹ https://pypi.org/project/PyQt5/
² https://pypi.org/project/PyQtWebEngine/

https://doi.org/10.1515/9783111334608-060

实际的功能，即其实现，定义在代码段 50.2 所示的 *MainWindow.py* 文件中。它定义了窗口的大小和标题文本，以及各个 *控件* 的类型和位置。我们希望有一个区域来显示预期的图表，一个显示的样本文件列表，一个按钮和一个下拉列表来设置图表类型。该按钮用于在显示实验原始数据，即“曲线”和相应的提取特征之间切换。³

**清单 50.2：** PyQt5 GUI 预期功能的实现。

```python
from PyQt5 import QtWebEngineWidgets
from PyQt5.QtWidgets import QMainWindow
from PyQt5.QtWidgets import QWidget, QHBoxLayout
from PyQt5.QtWidgets import QListWidget, QPushButton, QComboBox
import pathlib
import pandas as pd
import plotly
import plotly.express as px

import project23helpers.calorimetry as calo

class MainWindow(QMainWindow):
    button_init_text = "Show_Parameters"
```

生成的 GUI 截图如图 50.1 所示。

### 讨论

像上述基于 PyQt5 的独立 GUI 这样的应用程序，正是“所有内容汇聚之处”。或者，你可以创建并共享 Web 应用程序（参见概念 47）以轻松分发你的工作。无论选择哪种类型的应用程序，一个总体的应用程序将结合许多先前介绍的概念，从使用版本控制管理相应的代码，从实验结果文件中提取数据，将这些辅助包打包到你自己的自定义包中，以及识别合适的可视化方法。

尽管在撰写本文时已有更新版本的 PyQt 可用，⁴ 但上面显示的代码示例使用的是 PyQt5，因为这是所使用的 Anaconda 发行版的一部分。

³ 在这个基础展示中，我们仅将峰值位置作为唯一的“特征”值。当然，对于特定情况，还有更多值可以作为特征来考虑。

⁴ https://pypi.org/project/PyQt6/

206 — 通过 PyQt 构建独立解决方案

![图 50.1：使用 PyQt5 创建的用于可视化热流量热数据的 GUI 截图。](img/7b97f048c0dcbcd71de44d33ce7170a6_221_0.png)

要将 PyQt5 GUI 应用程序转换为真正的独立解决方案，可以使用额外的 Python 包，例如 pyinstaller⁵ 或 auto-py-to-exe，⁶ 后者基于前者构建。

### 延伸阅读

一个关于使用 Python 创建 GUI 应用程序的完整教程可在线获取。⁷

⁵ https://pypi.org/project/pyinstaller/
⁶ https://pypi.org/project/auto-py-to-exe/
⁷ https://www.pythonguis.com/pyqt5-tutorial/

## 结语

从高层次来看，自然科学研究与开发是一项高度协作的工作，可能比以往任何时候都更加如此。在工业环境中尤其如此，因为需要众多利益相关者参与。

作为一个简化的例子，考虑一个具有两个设计变量 $x_1$ 和 $x_2$，以及一个称为 *响应* 的目标的系统（见图 6）。现实世界的系统当然更复杂，但对于更高维度的问题，其思想是相同的。

从纯粹的 *数据* 角度来看，（部分）角色的职责是明确定义的。研究人员“设定空间”，即 *在哪里* 寻找以及 *寻找什么*。这定义了，例如，应使用哪些材料来满足特定的性能标准，以及应使用哪些方法进行量化。

![图 6](img/7b97f048c0dcbcd71de44d33ce7170a6_222_0.png)

接下来，研究人员建立一个模型（要么更传统地在头脑中，要么基于数据科学方法），以更广泛地理解所研究 *系统* 内的关系。这对应于生成一个与迄今为止收集的实验证据一致的理论超平面，如图 7 所示。当科学家能够从有限的实验证据预测系统行为时，他们就认为自己 *理解* 了一个系统。这个阶段的一个典型问题可能是：*如果我增加 $x_1$，响应会发生什么变化？*

使产品可供更广泛客户群使用的下一个障碍可能是监管限制。由于对环境和安全问题的日益认识和重视，某些组件可能不适合在客户应用中广泛使用，即使它们从技术角度来看提供了出色的性能。因此，引入监管方面将裁剪可访问的设计空间，如图 8 所示。

208 — 结语

![图 7](img/7b97f048c0dcbcd71de44d33ce7170a6_223_0.png)

![图 8](img/7b97f048c0dcbcd71de44d33ce7170a6_223_1.png)

“裁剪设计空间”的同样原则也适用于纳入额外的技术和/或商业约束。例如，由于法律原因，可能必须省略某个设计空间，或者不应超过某个成本上限。市场细分也起着重要作用。由于许多产品有 *基础*、*中级* 和 *高级* 版本以及相应的价格标签，这些都应反映在技术能力中。总而言之，这导致特定产品的合格设计空间进一步受限（见图 9）。

![图 9：由于商业原因而被丢弃的部分可能选项。最终的设计空间由红色圆圈标出。](img/7b97f048c0dcbcd71de44d33ce7170a6_224_0.png)

如果“幸存”的选项不符合任何额外的约束，那么除了放松迄今为止采取的一些约束，或者找到一种聪明的方法来识别实验超平面上的额外点之外，别无他法。¹

凭借你在各自研究领域的创造力和知识，并配备前面章节中描述的工具，你将为日常工作的质量提升做好准备，将你的科学推向新的高度。

¹ 假设所创建的模型在你的组织可接受的范围内是有效的。

## 图表列表

- 图 1 比较有无版本控制设置时，维护日益复杂项目所需工作量和时间的演变。—— 3
- 图 1.1 通过 Anaconda Prompt 验证 Anaconda 和 Python 的安装。—— 4
- 图 2.1 通过 Anaconda Navigator 创建虚拟环境 py39。—— 7
- 图 2.2 从 Python 版本为 3.9.13 的 Anaconda 基础环境切换到之前创建的 Python 版本为 3.9.16 的虚拟环境 py39。已安装包的概览可通过 `pip list` 命令访问。—— 8
- 图 3.1 通过命令 `conda activate concepts` 和 `conda info` 定位活动的虚拟环境，以便在集成开发环境（IDE）中进一步使用。—— 10
- 图 3.2 在 spyder IDE 中指定虚拟环境 concepts 的 Python 可执行文件。—— 10
- 图 3.3 缺少 spyder-kernels 模块错误。—— 11
- 图 4.1 我的 GitHub 账户的示例主页。—— 13
- 图 5.1 新创建的仓库 Concepts-Use-Case 的主页。—— 15
- 图 6.1 使用“Open with GitHub Desktop”功能将仓库克隆到指定的本地路径。该操作必须通过按下 Clone 按钮来确认。—— 16
- 图 6.2 README.md 文件的更改在界面左侧的 Changes 选项卡中指示。提交消息“Update README”用于人类可读的更改跟踪。要使更改在远程生效，请单击 Commit to main，然后单击“Push origin”按钮。—— 17
- 图 7.1 在 GitHub 的在线编辑器中编辑 README 文件。—— 20
- 图 2 配方组成与其通过实验表征应用和/或计算可获得的最终性能之间的概念关系。—— 21
- 图 3 由于实验误差是测量中固有的，“真实”值往往无法立即获得。在表征方法的限制范围内，保持真实值与测量值之间在不同样本中的相同趋势更为重要。—— 22
- 图 4 建议的文件夹结构。—— 24
- 图 8.1 数据 – 信息 – 知识 – 智慧（DIKW）金字塔示意图。金字塔的每一层都基于初始数据增加价值，并可用于回答高层次的问题。重要的是，没有来自较低层次的坚实基础，就无法达到较高的层次。—— 26
- 图 9.1 使用 `poetry new` 命令创建的 concepts_use_case 包的文件夹结构。—— 28
- 图 10.1 Anaconda Navigator 截图，显示了通过“Backup”和“Import”功能分别使用 yml 文件导出和导入环境信息的选项。—— 31
- 图 12.1 Python 项目文件夹中高亮显示的 pyproject.toml 文件截图。—— 36
- 图 12.2 使用 `poetry new` 创建的包的文件夹结构。—— 37
- 图 12.3 在包含 pyproject.toml 文件的文件夹内运行 `poetry build` 将创建一个 dist 文件夹，其中包含源文件和 wheel 文件。—— 37
- 图 15.1 自定义的 Tom's Obvious Minimal Language (TOML) 文件截图，在依赖项部分列出了 pytest。—— 44
- 图 15.2 执行 `pytest` 命令后的控制台截图。“6 passed”消息确认成功。—— 45

https://doi.org/10.1515/9783111334608-062

## 图表列表

图 16.1 打开的 Microsoft® Excel® 文件截图，用于识别被认为相关的部分。— 48

图 17.1 打开的 csv 文件截图，用于识别被认为相关的部分。— 52

图 18.1 包含文本和表格数据的 Microsoft® Word® 文件截图，作为实验方案的示例。— 55

图 19.1 从多个 Microsoft® Word® 源文件中概念性地提取和组合表格内容以创建“整体”表格。— 58

图 21.1 官方网站上欧洲化学品管理局 (ECHA) 候选清单的截图。— 62

图 22.1 通过文本编辑器查看的、应用正则表达式的 str 变量。— 64

图 25.1 后续章节中考虑的配方示例。该配方由 A、B 和 C 组分组成，并通过多种方法进行表征。— 78

图 25.2 根据涉及的不同方法，分别访问实验数据的文件夹结构。— 79

图 26.1 单变量一次 (OFAT) 和实验设计 (DOE) 方法的并排比较。— 82

图 26.2 dexpy 包为由 A、B 和 C 组分组成的配方建议的实验，考虑了用户定义的边界，并显示在常用的三元相图中。— 85

图 27.1 基于已有部分实验数据的现有配方创建新配方的概念示意图。— 87

图 28.1 Python 包索引 (PyPI) 着陆页的截图。— 95

图 28.2 PyPI 上的关键词搜索。— 95

图 28.3 PyPI 上 tainstcalorimetry 包的主页。— 96

图 28.4 基于 tainstcalorimetry 包的实验数据和提取的峰位信息表示。— 97

图 30.1 实验热流热量测定结果的并排比较，包括一条视觉上明显的（虚线）引导线。— 107

图 31.1 使用自定义 p23 matplotlib 样式的热流热量测定曲线概览。— 111

图 32.1 使用 seaborn 包可视化热流热量测定曲线。— 114

图 33.1 plotly 图形的交互式图像导出为超文本标记语言 (HTML) 文件。将鼠标悬停在曲线上可提供有关测量点的附加信息。点击右侧的图例条目可以显示或隐藏与单个样品相关的曲线。— 116

图 33.2 plotly 图形的静态图像导出。— 117

图 34.1 单个配方的特征。组成可以用相对含量表示。测量的属性/特征被分配给这些特定的 A、B 和 C 组分。— 118

图 34.2 使用 plotly 的 parallel_coordinates 函数显示与所研究配方的组成和实验属性相关的多维数据。— 121

图 34.3 与图 34.2 相同，但重新排列了维度以突出相关性。— 122

图 34.4 示例数据集中相关系数的热图，表示由 A、B 和 C 组分组成的三元配方与测量的实验特征之间的关系。— 122

图 35.1 分三步（0.2、0.5 和 0.8）增加 Chernoff 面孔的 FaceSize、EyeSize、MouthWidth 和 MouthSmile 属性。— 128

图 35.2 使用 ChernoffFace 包表示的所研究配方的实验属性。— 128

图 5 从单个实验到连续模型。— 131

图 36.1 项目实验特征总结。其中引用的“Sets”指的是在项目不同阶段运行的实验组，例如“识别趋势/筛选”、“限制到重点领域”和“微调”。— 136

图 37.1 使用模型连接所研究系统的*输入*和*输出*。— 138

图 37.2 实验值与 gplearn 预测的拉拔力值的比较。— 143

图 38.1 使用模型获得输出的预测值。该方法可用于识别最有希望的候选物，以便在实验室中进行制备和表征。— 145

图 38.2 实验观察到的特征*峰位*值与先前推导的 gplearn 模型获得的预测值并排显示。— 151

图 38.3 迭代模型构建、预测实验结果、进行这些实验以证明/证伪模型预测，并将新的实验值纳入模型的概念示意图。— 152

图 39.1 通过 jupyter notebook 获得的图形用户界面 (GUI) 截图。— 154

图 40.1 浏览器中独立的 voila 应用程序截图。— 158

图 41.1 调用 streamlit hello 后在浏览器中显示的应用程序。— 160

图 41.2 根据用户输入可视化三元配方组分和成本组成的最终 streamlit GUI。— 165

图 42.1 自举概念示意图：可以通过从现有子集中“有放回地”重采样来推断整个系统的特征。— 167

图 42.2 作为实验不确定性解释的自举法。— 167

图 42.3 基于最初“假设”的实验，考虑典型工艺误差的替代“生成”三元配方。— 171

图 42.4 计划输入与测量输出之间的关系。考虑自举方法，单个点被“软化”为可能的替代结果的“云”。— 172

图 43.1 pymoo 包识别的最优解。每个点对应多目标优化问题的一个解。假设优化目标 *f1* 和 *f2* 具有同等重要性，则“星号”解代表该集合中的首选解。— 178

图 43.2 pymoo 识别的解以及突出显示的设计（星号），假设多目标优化目标的权重为 10:1。在实际场景中，这对应于，例如，获得配方，其中降低成本“比满足特定经验属性标准更重要 x 倍”。— 179

图 44.1 表示关于实验参数和结果之间关系的假设的因果图；在因果分析方面，*性能*被视为*结果*，*粘度*被视为*处理*，*温度*被视为影响粘度和性能的*共同原因*。接下来要回答的问题是，考虑所有可用数据，粘度（*处理*）是否对性能（*结果*）的观测值具有因果效应。— 185

图 44.2 基于 dowhy 结果的性能（y 轴上的结果）和粘度（x 轴上的处理）之间因果关系的可视化。— 185

图 45.1 由命令 poetry build 在 *dist* 文件夹中生成的文件。— 189

图 46.1 TestPyPI 着陆页的截图。— 191

图 46.2 在 TestPyPI 中创建令牌。— 191

图 47.1 之前（概念 41）开发的 streamlit 应用程序在浏览器中显示的截图。— 194

图 47.2 点击图 47.1 中显示的 *Deploy* 按钮后可用的选项。— 194

图 47.3 使用 GitHub 账户登录 streamlit。— 194

图 47.4 streamlit 向 GitHub 发出的权限请求。— 195

图 47.5 要在社区云中部署 streamlit 应用程序，需要定义 GitHub 仓库、分支以及其中主文件的路径。— 195

图 47.6 在智能手机上打开的、部署在社区云中的 streamlit 应用程序。— 196

图 48.1 使用 black 成功重新格式化代码的通知。— 199

图 49.1 pre-commit 在针对不符合定义格式要求的文件运行后生成的报告。— 202

图 49.2 pre-commit 在第二次运行后针对符合定义格式要求的文件生成的报告。— 203

图 50.1 使用 PyQt5 创建的用于可视化热流热量测定数据的 GUI 截图。— 206

图 6 科学家和技术人员在由所研究的设计变量 x1 和 x2 开辟的设计空间内收集的实验响应数据。— 207

图 7 对现有实验数据建模，以获得设计空间组分或条件对测量结果影响的整体图景。— 208

图 8 由于法规原因，一部分可能的选项被丢弃（浅灰色圆圈）。— 208

图 9 由于商业原因，一部分可能的选项被丢弃。最终的设计空间由红色圆圈表示。— 209

## 索引

穷人数据库 32
管理员 5
Anaconda 4, 6, 205
Anaconda Navigator 6, 31
Anaconda Prompt 4, 6, 9, 27, 30
锚点 172
auto-py-to-exe 206

bat 157
批处理脚本 157, 161
black 198
自举法 166
版本号递增规则 192

捕获组 65
因果分析 186
因果图 180, 184, 185
因果推断 180, 185
因果关系 180
原因与结果 118
速查表
- conda 7
ChernoffFace 124
类 204
代码风格 XI
编码
- 命名 24
协作 12
集体性 22
conda 7
配置文件 41
一致性 22
约束 173
转换 156

依赖管理 27
设计空间 178
dexpy 82, 87
方言 75
数字孪生 X
距离度量 88
分布 4
docx 56
docx2python 56
docx2txt 56
DoEgen 86
doepy 86
领域知识 90
dowhy 180
DRY 38

ElementTree 56
等式约束 177

特征工程 137
特征选择 137
基于文件的 94
扁平 70
扁平表 70
文件夹
- 导航 33
文件夹结构 23
公式化 21, 90

图库 108, 111, 114, 117, 123
- matplotlib 108, 111
- plotly 117, 123
- seaborn 114
遗传编程 139
GitHub 12, 16
GitHub Desktop 16, 20
GitLab 12
gplearn 139

辅助函数 38
钩子 203

不等式约束 177
__init__.py 36
输入 118, 132
交互 81
迭代 152

jupyter notebook 155
jupyter notebook 156
- 转换 156

阶梯研究 81
许可证 15
lmfit 99
本地安装 102
长格式 113
长数据格式 112

主版本号 192
Markdown 19
matplotlib 105
次版本号 192
mplstyle 109
mpltern 83
多目标优化 173

命名捕获组 65
导航
- 文件夹 33
笔记本 153

面向对象 40, 49
面向对象编程 (OOP) 204
目标空间 178
观测 166
最优 21
优化 173
最优解
- 变化 22
有组织的文件夹结构 78
原点 17
输出 118, 132

包 4
pandas 48, 51, 61
parallel_coordinates 118
补丁 192
pathlib 32, 33
模式 65, 66
pd.concat 62
PEP8 198
个人主观意见 3
pickle 146
pikepdf 60
pip
- list 6
pip install
- 本地 102
pip list 6
plotly 115, 118
poetry 35
poetry 188
poetry add 28
后验分析 69
pre-commit 201
预测 131
私有仓库 192
生产力 12
Prompt 4
代理 23
PyCharm 11
pyinstaller 206
pymoo 173
PyMuPDF 60
pyomo 178
PyPDF2 59, 60
pyproject.toml 35
PyQt5 204
PyQtWebEngine 204
pytest 43
- 参数化 43
python-docx 54, 57

re 60, 65
read_csv 51
read_excel 48
README 14, 15
read_method 61
正则表达式 60
正则表达式 X, 60
远程 17
仓库
- 私有 14
- 公有 14
仓库 14

科学数据 166
科学数据工作者 VIII
SciencePlots 111
scipy 99
脚本 204
seaborn 112, 121
服务分析 59
有意义的命名 80
SQLAlchemy 73, 75
sqlite3 71
streamlit 160, 193
Streamlit Community Cloud 193
支持的钩子 203
符号回归 139
系统 207

表格 67
tainstcalorimetry 95
.tar.gz 37
目标
- 变化 22
三元图 85
三元相图 85
测试 IX
测试 IX
toml IX, 188
tomli 41
tomli-w 42
tomllib 41
故障排除 5

唯一标识 23
utils 38

版本控制 16, 30
版本控制系统 14
虚拟环境 6, 7, 9, 10, 21, 30
Visual Studio Code (VS Code) 11
voila 157

网络爬虫 63
.whl 37

yml 7
.yml文件
- 导入 31
- 保存 31

zipfile 56