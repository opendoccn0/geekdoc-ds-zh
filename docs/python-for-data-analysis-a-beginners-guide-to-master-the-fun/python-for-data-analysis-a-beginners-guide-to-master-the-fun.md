

# 用于数据分析的Python

一本通过Pandas、Numpy和Ipython掌握数据科学与数据分析基础的初学者指南

![](img/01776f26893537d43e1f1a0d3d3fa012_0_0.png)

BRADY ELLISON

# 用于数据分析的Python

一本通过Pandas、Numpy和Ipython掌握数据科学与数据分析基础的初学者指南

Brady Ellison

© 版权所有 2021 - 保留所有权利。

未经作者或出版商直接书面许可，不得复制、转载或传播本书所含内容。

在任何情况下，出版商或作者均不对因本书所含信息直接或间接造成的任何损害、赔偿或金钱损失承担任何责任或法律责任。

法律声明：

本书受版权保护。仅供个人使用。未经作者或出版商同意，不得修改、分发、出售、使用、引用或转述本书的任何部分或内容。

免责声明：

请注意，本文档所含信息仅供教育和娱乐目的。已尽一切努力提供准确、最新、可靠、完整的信息。不声明或暗示任何类型的保证。读者承认作者不提供法律、金融、医疗或专业建议。本书内容源自多种来源。在尝试本书概述的任何技术之前，请咨询持证专业人士。

阅读本文档即表示读者同意，在任何情况下，作者均不对因使用本文档所含信息而造成的任何直接或间接损失负责，包括但不限于错误、遗漏或不准确之处。

# 目录

[引言](#)

[你应该记住的几点](#)

[所有技术工作都包含创造性元素](#)

[有些事情起初会比较困难](#)

[你并非无所不知](#)

[你不会独自工作](#)

[一些规则](#)

[致Python初学者](#)

[第1章：什么是数据科学/分析？](#)

[数据科学 vs. 数据分析](#)

[一个例子](#)

[数据生命周期](#)

[数据收集](#)

[数据清洗](#)

[数据整理](#)

[分析](#)

[应用](#)

[为什么选择Python？](#)

# 第2章：设置你的环境

[Anaconda](#)

[Windows Anaconda 安装](#)

[macOS Anaconda 安装](#)

[使用安装程序](#)

[使用命令行](#)

[Linux Anaconda 安装](#)

## 第3章：iPython & Jupyter

[iPython](#)

[iPython 安装与入门](#)

[iPython 特殊功能](#)

[获取对象信息](#)

[魔法函数](#)

[魔法函数列表](#)

[运行和编辑Python脚本](#)

[运行系统命令](#)

[Jupyter](#)

[它的作用是什么？](#)

[快速概览](#)

[理解模态](#)

[Jupyter 单元格魔法函数](#)

[IPyWidgets](#)

[交互式控件](#)

[控件类型](#)

[数值控件](#)

[布尔控件](#)

[选择控件](#)

## 第4章：Pandas

[设置你的环境](#)

[Pandas 数据结构](#)

[DataFrame 与 Series](#)

[为Series中的索引添加标签](#)

[将元组和字典转换为Series](#)

[访问DataFrame中的数据](#)

[删除列](#)

[如何在Pandas中读写数据](#)

[深入了解数据](#)

[将DataFrame写入文件](#)

[选择数据](#)

[创建绘图](#)

[创建新列](#)

[添加和删除列](#)

[进行统计分析](#)

[合并表格](#)

[处理文本数据](#)

[查找长度](#)

[资源](#)

[表A：读写数据表](#)

[表B：2019年每周数据](#)

[表C：用于DataFrame合并练习等的第二组2019年数据](#)

## 第5章：NumPy

- 安装
- NumPy数组的重要性
- 什么是NumPy数组？
- 创建数组
- 了解数组
- 基本数组操作
- 访问元素、切片和迭代数组
- 操作形状
- 堆叠数组
- 分割数组

# 结语与常见问题解答

- 我如何知道我的作品集里有足够的项目？
- 数据科学需要什么类型的电脑？
- 我需要掌握哪些技能？
- 数据科学/分析有前途吗？

## 我需要怎样才能成为一名数据分析师？

# 作者的其他著作

## 参考资料

# 引言

本书旨在提供Python和数据科学的实用知识，以及应用这些知识所需的一些工具。你可能对数据分析知之甚少或毫无经验，但对此感兴趣。你可能有一些编程经验。你可能以前处理过数据，并想使用Python。我们编写本书的方式，旨在以不同的方式帮助所有这些群体以及更多的人。它可以作为数据科学家使用的最新工具及其功能的入门指南。

我们将涵盖以下主题：

- 数据科学/分析及其应用
- IPython 和 Jupyter - 基本工具的介绍，以及如何导航和使用它们。你还将了解它在数据科学生态系统中的重要性。
- Pandas - 一个强大的数据管理Python库，让你能够对数据进行有趣的处理。你将学习入门所需的所有基础知识。
- NumPy - 一个强大的Python数值库。你将了解更多关于它的优势。

如果你不知道这些是什么，别担心。本书将详细解释它们并帮助你入门。在我们开始之前，有几点你应该记住。

# 你应该记住的几点

学习新事物时，拥有目标导向的心态而非限制性的心态很重要。这会让事情变得更容易，为你提供处理困难问题所需的毅力。没有专注和目标导向的心态，你很容易失去动力并最终放弃。以下是一些能让你茁壮成长的原则。

# 所有技术工作都包含创造性元素

学习技术领域的任何知识或任何涉及技术的东西，都有创造性的空间或需要创造力。你将在本书中学习基础知识，但不要将这些东西视为定律或规则会很有帮助。规则和定律就像协议。它们告诉我们事情应该如何完成，在什么情况下，以及如何完成。技术并非如此。我们不是在教你规则和定律。我们是在给你工具、技巧和诀窍，让你根据自己的判断使用。有些方法可能更适合个人，有些方法对于某些任务可能效率不高，有些是新的，有些是旧的，有些会立即奏效，有些则对每个人都不适用。我并不是说技术领域没有礼仪，它是有的，你会学到它，但技术本身的工作方式并非如此。所以，当你学习本书时，请记住这一点。

死记硬背和类似的方法可能有所帮助，但它们不会让你比同行成为更好的技术实践者。了解这一点很有帮助，因为当学生不记得如何精确执行特定任务或解决特定问题时，他们会感到担忧。你不必把语法记在脑子里（通过练习，这会来的）。你只需要记住你拥有的工具以及如何使用它们来完成任务。概念和逻辑至关重要。如果你需要记住语法，你总是可以查阅，或者你使用的工具会帮助你。

## 有些事情起初会更难

就像学习任何事物一样，你会发现Python的某些方面具有挑战性。这很正常。这并不意味着你缺乏成功所需的智慧。有时候，技术越用越熟悉，越接触越明白。有时你所学的只是更大图景中的一小部分。请记住，当你遇到这些感受时，它们并不代表你理解该主题的能力有问题。这些感受是你的大脑正在处理问题的信号，意味着一旦相关事物进入视野，它们就会被连接起来。

## 你并非无所不知

当你读完这本书时，你不会了解这个主题的所有知识，这没关系。你不会无所不知，因为没有人精通所有技术。你会发现你总是需要学习一些东西。大多数论述性领域[如果不是全部的话]要求我们不断调整和扩展技能。有时，我们可能会发现自己处于根本不需要这样做的角色中；在这样的领域，你可能已经足够胜任来履行职责并推进职业生涯。你的目标不应该是知道所有需要知道的事情。而是要有足够的能力为那些将雇佣你的人或你自己解决问题。如果你总认为需要掌握海量信息才能开始工作，那你将永远无法开始。你需要对自己在执行新任务时学习新事物的能力有信心。随着你通过这本书和生活经验的积累，你会做得越来越轻松。

## 你不会独自工作

在现实生活中，你不会独自完成所有工作。你会有其他人一起工作。你们会平衡彼此的弱点和优势。你不必消除所有弱点。准备好与他人合作。在扩展技能和培养职业道德的同时，你也应该提升自己的软技能。软技能关乎你与他人良好互动的能力。它们不一定是社交技能，尽管可以包括良好的沟通等社交能力。软技能可以是妥协能力、表达想法、倾听、可靠、敏感、尊重他人角色等。

## 一些规则

阅读本书时，请尝试自己完成练习并跟着做。不要只是在脑子里尝试。当你自己编写代码而不是复制粘贴时，你将能更好地实践和应用所学知识。你会发现编码时会做出某些假设，那些你认为理所当然的事情。当你在编写代码时犯错，这些假设就会显现出来。随着控制台输出错误，你将学会摒弃那些错误的假设并采纳新的假设。这意味着随着你的进步，你会发现做更复杂的事情变得容易。即使相关代码看起来是非常简单的一行语句，也不要掉以轻心，因为以后处理真正的多行代码时你可能需要回忆它。

## 致Python初学者

如果你不懂Python，你应该先阅读第一章，看看数据科学/分析是否是你想涉足的领域。如果你认为是，那么你应该将注意力转向学习Python。本书不会涵盖Python基础。这不应该让你气馁。Python易于理解，而且有很多线下场所提供Python互动课程。通过它们，你将学习开始本书所需的基础知识。如果你有一些编程经验，特别是C++和Javascript等语言，Python的语法会看起来更直接、更容易使用。跟着做时你不会遇到太多困难。

一个可以用来学习Python基础知识的有用资源是SoloLearn。SoloLearn是一个网站和移动应用，提供免费的互动编程语言课程。学习过程中，你会通过有趣的小测验进行测试。我们推荐它，因为它可以随时随地进行，非常移动友好，而且很有趣。在网站上，你会发现一个活跃的社区、挑战和其他任务，帮助你熟悉这门语言。学习它不会花费你超过一两周的时间。如果你来自其他编程语言，所需时间会更少。

在你对Python有了更多了解后，可以从第二章继续。

# 第1章：什么是数据科学/分析？

本章将概述数据分析的基础知识。对你正在做的事情及其作用有更广泛的了解，会使学习更容易。

## 数据科学 vs. 数据分析

数据分析师是数据科学家的一个子集，其角色专注于提供有助于机构或企业决策过程的见解。数据科学家可以执行数据分析师的职责，但他们还构建工具和产品（Liberty, 2019）。

数据科学家是强大搜索引擎算法背后的功臣，帮助找到最佳搜索结果。他们参与推荐算法，比如你可能在YouTube或Amazon上看到的那些（Data Science vs. Big Data vs. Data Analytics, 2016）。他们还参与机器学习、构建统计模型、人工智能等领域。他们的工作以产品为中心。

数据分析师使用工具和技术得出结论和见解，这些可以帮助机构或企业的决策。数据分析师存在于医疗保健、商业、游戏、旅行、电力管理系统和物流等不同领域（Data Science vs. Big Data vs. Data Analytics, 2016）。他们制作报告，让数据讲述故事，并根据发现建议行动。

做这些事情需要略有不同的知识或专业领域，但它们之间仍有很多共同点，无论是处理数据所用的工具还是技术。当你成为数据分析师时，有些技术和学科你不必学习，对于对特定领域感兴趣的数据科学家也是如此。你会发现数据科学家和数据分析师在日常工作中有很多相似之处。

## 一个例子

想象一下Ray的咖啡店，它突然将部分业务转移到线上，提供送货上门等服务。像任何同等规模的公司一样，Ray收集了大量数据，主要用于其运营。他们跟踪哪些产品畅销，哪些不畅销等等。为了举例，数据分析师可以以两种方式工作：帮助实现特定目标，或挖掘数据以获取有助于企业发展的见解。在挖掘见解时，他们可能从各种来源收集数据：销售数据、来自其网络应用的数据，甚至购买他们认为可能有用的数据。然后，他们清理数据并进入其他阶段。完成后，他们使用各种工具对数据进行观察，以提取有用信息。例如，他们可能注意到某些饮料在特定人群中很受欢迎，或者某些饮料在特定季节销量很好。

然后，他们可以将这些发现提交给公司，并建议他们应该做什么。他们可以告诉公司在冬季多生产Ray的热可可，或者更多地向Z世代做广告。Ray可能会选择利用这一点，或者决定不这样做。Ray也可能考虑是否应该扩展到某个社区。数据分析师随后会使用来自多个来源的数据，为公司做出最佳预测，以便Ray知道是否应该扩张。

在其他角色中，他们可以测试营销策略假设，以便Ray决定最佳策略。他们可以帮助构建新产品，以便Ray开拓新市场。他们可以预测趋势，以便Ray知道哪些产品应停产，哪些应开始生产。他们可以设计仪表板和实时报告工具，以便公司其他人可以实时了解业务各方面的表现。他们甚至可以构建机器学习模型，从而让Ray’s知道哪些客户可能成为长期客户，而不是那些只是路过的人。他们可以帮助优化物流，使Ray’s更高效地交付产品并提升客户满意度。他们可以帮助Ray’s为产品设定最佳价格。他们可以帮助Ray’s安排生产计划以减少浪费。简而言之，他们帮助企业保持健康和竞争力。

你会注意到，从事这些工作的人在企业中一直存在，甚至在数据分析师变得重要之前就已经存在。那么，发生了什么变化呢？过去，做这些决策的人通常需要使用预制工具来查看和处理数据。这些工具在今天仍然有用，执行这些任务的人仍在使用它们。然而，这类工具通常涉及查看和检查数据。由于这些工具是预制的，它们存在一些限制。在我们生活的这个时代，我们可以捕获更多数据，并且通常需要处理更多数据，因为存储数据变得非常便宜。亲自仔细检查数据变得不切实际。这意味着我们必须使用新的创造性工具来查看和挖掘数据。这就是Python与其他工具结合发挥作用的地方。

# 数据生命周期

数据生命周期指的是数据分析师在工作中涉及的步骤和流程。这些步骤不一定按顺序进行。它们有时会同时发生，或在项目的不同阶段来回进行。数据生命周期更多是一个展示模型，解释发生了什么或将工作分解为可区分的部分。当你工作时，你会体验到它，它并不是真正需要被教授的东西。在处理数据时，采取这些步骤是合理的。

## 数据收集

在第一阶段，数据分析师收集他们需要的数据。通常，这些数据来自各种来源，格式多样。他们可以获取CSV、JSON和XML等文件格式的数据。有时他们从互联网抓取数据，从API收集数据，从数据经纪人购买数据，或从数据库收集数据。如果数据有用且他们需要，他们会想办法获取。确定为实现目标可能需要哪些数据对他们来说也很重要。因此，最终，他们收集的数据是由他们的目标和兴趣指导的。

## 数据清洗

在这个阶段，数据分析师准备数据以便后续处理。数据清洗包括删除缺失数据、修复不完整数据、删除无关数据、删除重复项以及修复格式错误的数据。其他工作包括确保所有数据都是分析工具可以处理的格式。他们还确保数据中没有错误。这样做的目的是确保数据不会提供错误或误导性的结果。数据越干净，它就越准确和有洞察力。

## 数据整理

这个阶段的目的是塑造数据并将其组合成对我们更有用的方式。数据将被赋予结构、合并并正确索引。当我们讨论数据表时，这将更有意义。

## 分析

在这个阶段，进行分析。探索数据。构建统计模型。研究相关性以寻找因果关系，并将有意义的相关性组合在一起。运行各种统计分析并测试假设。然后，构建可视化、编写报告并制作演示文稿。

## 应用

在最后一个阶段，所有这些知识被整合起来以实现现实生活中的改变。这是提出干预建议、构建模型并进行现实测试的地方。将这个阶段视为执行阶段；它包括我们在Ray’s咖啡店示例中讨论的所有内容。

## 为什么选择Python？

你可以强迫任何编程语言做你想做的任何事情。你可以使用JavaScript——一种主要用于网络编程的语言——来进行数据分析。此外，数据科学中还使用其他语言：C、C++、Julia和R。然而，Python是使用最广泛的，也是数据科学课程最常用来教授学生的语言。

与我提到的任何其他语言不同，Python是最容易学习的语言。你几乎可以用英语阅读它，它的数学是直观的。它看起来并不陌生，而且很整洁。这使它成为初学者学习的完美语言。当你想到数据分析师为了工作必须知道和理解的所有事情时，像Python这样的语言因其直观性和易于阅读的语法而很合适。Python也是一种强大的语言，在许多领域有许多应用。它的易用性并不会使其变得不那么强大或有用。在科技的任何领域，你都会发现Python。无论你的抱负是什么，它都是一个多功能且值得学习的工具。

Python的另一个优点是它是免费的。它有许多库，并且得到广泛支持。这意味着你总是可以指望它受欢迎，并且当你遇到困难时，你会很容易找到问题的答案。我们将使用的每个工具都是基于Python的，并且它们都可以相互协作。随着我们的学习，你会看到它们如何相互关联。

# 第2章：设置你的环境

在本章中，我们将带你完成数据科学环境的设置。由于数据分析是数据科学的一个子集，这不应该让你感到惊讶。

## Anaconda

Anaconda是一个分发平台，它将下载你进行数据科学所需的所有包和工具。Anaconda简化了我们在本书中将使用的工具的安装。它还将在你的系统上安装Python。

在尝试安装Anaconda之前，请确保你的机器满足以下系统要求：

### 操作系统

- Windows 8或更新版本
- 64位macOS 10.13+
- Linux - Ubuntu、RedHat、CentOS 6+及其他

如果你没有上述操作系统，你仍然可以安装旧版本的Anaconda，但你可能会遇到一些问题，因为在本书中，我们将使用新版本。

### 系统架构

- Windows- 64位x86、32位x86
- macOS- 64位x86
- Linux- 64位x86、64位Power8/Power9

### 存储空间

- 至少5GB空间

## Windows Anaconda安装

在安装Anaconda之前，你需要验证你的系统架构是x86。按照以下说明操作：

打开Windows资源管理器。

双击C盘：它应该带你到根目录。在那里，你应该有一个名为“Programs (x86)”的文件夹。如果你找到了，你可以继续。

注意：无论你使用的是64位还是32位操作系统，这都不重要。

以下是为Windows操作系统安装Anaconda的说明。

访问此页面：Anaconda | Individual Edition

向下滚动并点击“Download”按钮。该页面将带你到页面底部的安装程序。

点击相应的安装程序进行下载。确保将文件下载到计算机上的“Download”文件夹中。曾发生过将安装程序下载到其他文件目录导致安装过程出现问题的情况。

如果你不知道应该选择64位还是32位版本：

- 右键单击“开始”按钮。
- 将出现一个菜单。选择“系统”。
- 将出现一个窗口，在“系统类型”下，它会告诉你它是64位还是32位。

Anaconda安装程序加载后立即打开。如果遇到问题，请暂时禁用防病毒软件；安装完成后可以重新启动它。

将出现许可协议页面。阅读并点击“我同意”。

默认情况下，下一页已选择“仅我”单选按钮。点击“下一步”。

如果默认选择的目录路径包含空格或Unicode字符，你应该转到根目录并创建一个没有空格或Unicode字符的新目录。例如，像这样的目录可能会导致错误，因为它包含空格：“C:\Users\Mike Wendling\。”在“Mike”和“Wendling”之间有一个空格。你可以采取以下步骤来修复此问题。

- 点击“浏览”。

# macOS 上的 Anaconda 安装

在 macOS 上安装 Anaconda 有两种方式：使用安装程序或使用命令行。我们推荐使用安装程序，但这里会介绍两种方法。

请按照以下步骤操作：

## 使用安装程序

访问以下链接：Anaconda | Individual Edition

向下滚动并点击“Download”按钮。

在 macOS 安装程序部分，你会找到两个安装程序。选择“Graphical Installer”选项并下载。

在终端中输入以下命令以验证安装程序文件的内容：`shasum -a 256 filename`

注意：如果你愿意，可以跳过此步骤，但不建议这样做。

打开文件并点击“Continue”开始安装。

在介绍和许可协议页面，回答所有提示。

系统会要求你选择一个目录。请确保安装目录是“~/opt”目录。你可以安装在任何位置，但这是推荐的位置。

在下一个屏幕，选择“Install for me only”选项。

点击继续。

会出现一个屏幕，询问你是否要安装 PyCharm，如果是，请点击链接。然后点击继续。

安装完成后。你会看到一个屏幕显示“The installation was completed successfully.”

恭喜，你已经安装了 Anaconda。

## 使用命令行

要使用命令行安装 Anaconda，请按照以下步骤操作。

访问此页面并点击“Download”按钮：Anaconda | Individual Edition。

在 macOS 部分下载 Command Line Installer。

在终端中输入以下命令以验证文件：

```
shasum -a 256 /path/filename
```

注意：`/path/filename` 应替换为安装路径和文件名。

在终端中输入以下命令以安装适用于 Python 3.7 的 Anaconda。

```
bash ~/Downloads/Anaconda3-2020.02-MacOSX-x86_64.sh
```

注意：无论你是否使用 Bash shell，都应该使用“bash”命令。

你可以将 `~/Downloads` 替换为你喜欢的目录。

你会收到一个提示：“In order to continue the installation process, please review the license agreement.” 按 Enter 键查看许可协议。

滚动到底部并输入“yes”表示同意。

系统会提示你按 Enter 键确认所选位置。你可以输入 CTRL-C 更改为另一个位置或取消。当你接受默认设置时，它会显示以下行：`PREFIX=/home/<user>/anaconda<2 or 3>`。继续安装。

注意：安装可能需要一些时间。这是正常的。

你会收到一个提示：“Do you wish the installer to initialize Anaconda3 by running conda init?” 推荐回答是 Yes，所以输入 yes。

安装程序会说：“Thank you for installing Anaconda!”

会出现一个安装 PyCharm 的链接。忽略它。

关闭并重新打开终端窗口，以使 Anaconda 安装生效。

恭喜，你已经安装了 Anaconda。

# Linux 上的 Anaconda 安装

为了能够使用 GUI 功能（这是 Anaconda 及其许多其他功能所必需的），你需要安装以下软件包。此表摘自 Anaconda 文档（Installing on Linux — Anaconda documentation, n.d.）：

| 发行版 | 命令 |
|---|---|
| Debian | `apt-get install libgl1-mesa-glx libegl1-mesa libxrandr2 libxss1 libxcursor1 libxcomposite1 libxdamage1 libxfixes3 libxi6 libxtst6 libglib2.0-0 libxext6 libgl1-mesa-glx` |
| RedHat | `yum install libXcomposite libXcursor libXi libXtst libXrandr alsa-lib mesa-libEGL libXdamage libXext libXfixes libXi libXtst libXcursor libXcomposite libXdamage libXrandr libXrender libXScrnSaver` |
| ArchLinux | `pacman -Sy libxau libxi libxss libxtst libxcursor libxcomposite libxdamage libxfixes libxrandr libxrender libxcb mesa glu alsa-lib` |
| OpenSuse/SLES | `zypper install libXcomposite1 libXi6 libXext6 libXau6 libX11-6 libXrandr2 libXrender1 libXss1 libXcursor1 libXdamage1 libXfixes3 libXtst6` |
| Gentoo | `emerge x11-libs/libXau x11-libs/libxcb x11-libs/libX11 x11-libs/libXext x11-libs/libXfixes x11-libs/libXrender x11-libs/libXrandr x11-libs/libXcursor x11-libs/libXcomposite x11-libs/libXdamage x11-libs/libXi x11-libs/libXtst x11-libs/libXScrnSaver media-libs/mesa media-libs/glu media-alsa/alsa-lib` |

然后，你只需按照以下说明操作即可。如果你使用的是 x86 系统，请执行此操作。

访问此链接：Anaconda | Individual Edition

向下滚动并点击 Download 按钮。它会将你带到页面下方。

在 Linux 部分，你会看到两个版本的 Anaconda。选择 x86 版本。

注意：为了说明方便，我们假设这是你的系统架构。

安装程序下载完成后，打开终端并运行以下命令：

```
sha256sum /path/filename
```

注意：这是为了检查安装包的数据完整性。在继续之前执行此操作非常重要。在“path”处输入文件的路径。在“filename”处输入包的文件名。

要安装适用于 Python 3.7 的 Anaconda，请在终端中输入以下命令。

```
bash ~/Downloads/Anaconda3-2020.02-Linux-x86_64.sh
```

即使你没有使用 Bash shell，也应该使用 bash 命令。你还需要将 `/Downloads/` 目录替换为你下载安装文件的目录。

你会收到一个提示：“In order to continue the installation process, please review the license agreement.” 点击 Enter 键查看许可协议。

滚动到底部并输入 yes 表示同意。

系统会提示你按 Enter 键确认所选位置。你可以输入 CTRL-C 更改为另一个位置或取消。当你接受默认设置时，它会显示以下行：`PREFIX=/home/<user>/anaconda<2 or 3>`。继续安装。

建议你安装在安装程序建议的默认位置。

你会收到一个提示：“Do you wish the installer to initialize Anaconda3 by running conda init?” 推荐回答是 Yes，所以输入 yes。

安装程序会说：“Thank you for installing Anaconda!”

会出现一个安装 PyCharm 的链接。忽略它。

关闭并重新打开终端窗口，以使 Anaconda 安装生效。或者，你可以输入以下命令：

```
source ~/.bashrc
```

恭喜，Anaconda 已安装完成。

# 第 3 章：iPython 与 Jupyter

在本章中，我们将介绍 iPython，然后转向 Jupyter。两者是相关的，因为 iPython 作为 Jupyter 的内核。本书中我们将要做的很多工作都将在 Jupyter 中进行。这解释了为什么它们共享本章。

## iPython

如果你熟悉的话，可以将 iPython 视为一个更高级的 Python REPL。Python 是交互式的，并具有许多你期望在 IDE 中获得的令人兴奋的功能。例如，当一个表达式不完整时，iPython 会感知到这一点，并且不会立即运行你的代码，就像在 IDE 中按 Enter 键一样。

以下是你可以从 iPython 中期待的一些功能（iPython Documentation — iPython 7.19.0 documentation, n.d.）：

- 深入的对象内省
- 跨不同会话的历史记录
- 带引用的输出缓存
- 全面的 Tab 补全，支持变量、关键字、文件名和函数
- 用于控制 iPython 环境和操作系统的魔法命令

-   轻松在不同环境设置间切换。
-   会话的记录与重载。
-   针对特殊用途的全面语法处理。
-   通过别名系统访问系统Shell。
-   轻松集成到其他工具和程序中。
-   包含对PDB调试器和Python性能分析器的访问。

如果这些功能听起来不太明白，别担心。我们很快就会讲到它们。

# iPython 安装与入门

在上一章安装Anaconda时，iPython就已经自动安装好了。为了确认这一点，你可以按照以下简单步骤操作：

打开Anaconda Powershell Prompt。你可以通过搜索找到它。

打开后，输入以下命令并按回车：

```
ipython
```

如果你看到类似下面的消息，说明你已经安装了iPython：

```
iPython 7.19.0—An enhanced Interactive Python. Type '?' for help.
```

请仔细查看，因为消息应该在第三行左右。

如果没有看到这个消息，你需要输入以下命令在你的系统上安装iPython：

```
conda install -c anaconda ipython
```

如果你输入了命令并且显示iPython已经安装，那么你就可以开始使用它了。要开始使用iPython，你不需要了解太多。正如我们所说，它的功能就像一个带有额外特性的Python REPL。

让我们做几个练习来说明这一点。

如果你还没有打开，请打开你的Anaconda Prompt。输入：`ipython`。

在iPython中，`In[1]`会出现在表达式之前，当你输入更多行时，这个数字会自动递增。在常规的Python REPL中，我们只有表达式前的`>>>`。输入下面的代码应该能说明这一点：

```
x = 20

y = 26

print(x + y)
```

当你按下回车，结果将是46。

如你所见，`In[1]`随着每一行代码的输入而递增。功能类似的`Out[1]`则给出了`In[x]`行的输出。要看到这一点，运行以下代码：

```
66 * 100

34 / 2
```

你会看到`Out[x]`行有一个与执行代码行对应的数字。如下所示：

iPython和常规REPL的另一个区别是语法高亮。正如你所知，语法高亮因其多种原因而很有价值。它提高了可读性并消除了代码的歧义，尤其是在处理更多行代码时。

# iPython 特殊功能

我们将简要介绍iPython的特殊功能。

## Tab补全

像大多数IDE一样，iPython允许代码补全，以便我们快速访问所需的方法。这样的功能使我们不必一直查看语法。

我们知道，Python中的每种数据类型都有其方法。我们将看一个Tab补全的例子。为此，在你的iPython REPL中输入以下代码：

```
Str = "love is everything"
```

在下一行，输入：

```
Str.
```

按下Tab键。方法将会出现。

你可以使用方向键导航这些方法。使用方向键导航到`upper()`方法，并按回车选择它。你会得到：

```
Str.upper
```

用括号完成代码，像这样：

```
Str.upper()
```

按回车。你会在输出中看到句子现在全部是大写了。

```
Python 3.8.5 (default, Sep  3 2020, 21:29:08) [MSC v.1916 64 bit (AMD64)]
Type 'copyright', 'credits' or 'license' for more information
IPython 7.19.0 -- An enhanced Interactive Python. Type '?' for help.

In [1]: Str = "love is everything"

In [2]: Str.upper()
Out[2]: 'LOVE IS EVERYTHING'

In [3]: _
```

## 获取对象信息

在iPython中，你可以使用以下语法获取关于一个对象（任何元素）的信息：

```
Object?
```

`?`是告诉iPython给你关于该元素信息的运算符。
用以下代码测试一下：

```
People = ["Amy", "James", "Kamil"]
People?
```

在最后一行之后，按回车，你应该会得到这样的输出：

```
Type: list
String form: ['Amy', 'James', 'Kamil']
Length: 3
```

Docstring:

Built-in mutable sequence.

If no argument is given, the constructor creates a new empty list.

The argument must be an iterable if specified.

要获取关于对象的更多详细信息，你可以使用双问号，像这样：

```
Str = "life is good"
Str??
```

输出：

```
Type: str
String form: life is good
Length: 12
```

Docstring:

```
str(object="") -> str
str(bytes_or_buffer[, encoding[, errors]]) -> str
```

Create a new string object from the given object. If encoding or errors is specified, then the object must expose a data buffer that will be decoded using the given encoding and error handler. Otherwise, returns the result of `object.__str__()` (if defined) or `repr(object)`. encoding defaults to `sys.getdefaultencoding()`. errors defaults to 'strict'.

# 魔法函数

iPython有一系列内置的“魔法”函数。它们有两种：面向行的函数和面向单元格的函数。魔法函数解决了在控制台上使用笨拙Python语法的问题。行魔法总是以`%`开头，它们的工作方式类似于命令行调用。行魔法将整行作为参数接收。参数传递时没有任何分隔符。它们可以返回可以在赋值右侧使用的结果。单元格魔法总是以`%%`开头，它们将该行作为参数，下一行作为另一个参数（iPython - Magic Commands - Tutorialspoint, n.d.）。

让我们看看`%timeit`魔法函数在两种模式下的使用。这个函数告诉我们一段代码执行所需的时间。

在iPython提示符中输入以下代码，亲自看看：

```
%timeit range(1000000)
```

你应该会得到类似这样的输出：

```
555 ns ± 3.4 ns per loop (mean ± std. dev. of 7 runs, 1000000 loops each)
```

请注意，结果可能因你的系统而异。

现在让我们看看相同的函数作为单元格魔法如何工作。输入这段代码：

```
%%timeit x= range(200000)

max(x)
```

按几次回车，你会得到类似这样的结果：

```
13.6 ms ± 72.1 µs per loop (mean ± std. dev. of 7 runs, 100 loops each)
```

随着你的成长，还有许多其他魔法函数会派上用场。

# 魔法函数列表

## %autocall [mode]

Autocall允许你调用函数而无需使用括号。它有三种模式：

- 0 - 表示关闭
- 1 - 默认模式
- 2 - 表示始终开启

为了说明，像下面这样的简单乘法函数在三种设置下可以有不同的调用方式：

```
def multi(x, y):
    z = x * y
    print(z)
```

在OFF或设置1下，你需要这样调用它：

```
multi(3, 9)
```

输出将是：27

如果没有括号，你会得到以下错误：

```
File "<ipython-input-24-3ed107be4e98>", line 1
    multi 3,9
          ^
SyntaxError: invalid syntax
```

当autocall处于默认状态时，你可以在没有括号的情况下调用函数。在始终开启的场景中，你始终可以在没有括号的情况下调用任何函数。

通过输入：`%autocall 1`将autocall恢复为默认值。输出将是：`Automatic calling is: Smart.`

要始终开启autocall，输入：`%autocall 2`。输出将是：`Automatic calling is: Full`

## %automagic

Automagic允许我们使用魔法函数而无需在它们前面加上`%`。默认情况下，此功能是开启的。例如，如果你在iPython提示符中输入`pwd`，你将得到当前工作目录作为输出。这个函数很有用，因为如果我们知道我们在哪里，我们就可以导航到我们想去的地方。

如果你输入`%automagic 0`，你将关闭automagic功能。这意味着当你输入`pwd`时，系统会抛出如下错误。

```
NameError  Traceback (most recent call last)
<ipython-input-30-86938b1e80ee> in <module>
----> 1 pwd

NameError: name 'pwd' is not defined
```

要获取当前目录，你必须输入带有`%`前缀的`pwd`，像这样：

```
%pwd
```

这样做有点麻烦，所以通过输入：`%automagic 1`开启automagic。你会得到这条消息：`Automagic is ON, % prefix IS NOT needed for line magics.`

## %cd

这个命令的工作方式与你的机器相同。它允许你更改目录。我们将在下一节中使用它。正式的语法是这样的：`%cd <directory>`。因为automagic是开启的，你可以省略`%`符号。

## %dhist

这个魔法命令会打印你访问过的所有目录。当你忙于工作，想回到某个特定目录却记不起它在哪里时，它很有用。这是一个快速查找并前往那里的方法。每次你使用`cd`命令，

# %edit

此命令会启动文本编辑器，允许你编辑 Python 脚本。我们将在下一节中了解其工作原理。

# %matplotlib

此命令将激活 matplotlib 支持。它不会导入库。TkAgg 是 matplotlib 的默认 GUI 工具包。你可以请求使用不同的 GUI 后端。要查看可用后端的列表，请输入：

```
%matplotlib --list
```

提醒一下：如果你不理解这些内容或觉得困惑，随着我们使用这些工具，情况会变得清晰。

# 运行和编辑 Python 脚本

我们将使用 iPython 来运行脚本并编辑该脚本。打开你的文本编辑器，编写以下代码，并将其保存为 .py 扩展名的文件：

```python
journey = ["Don't", "Stop", "Beleiving"]

for x in journey:
    print(x + "\n")
```

你可以将其复制并粘贴到文件中，不要修正拼写错误。我们稍后会处理。

打开 iPython 并切换到文件存储的目录。

语法如下：

```
cd <directory>
```

这是一个示例：

```
cd C:\Users\acer\python script
```

完成后，输入“run”后跟文件名。如下所示：

```
run believe.py
```

我们的代码输出应为：

```
Don't
Stop
Beleiving
```

我们立即看到歌词不正确。最后一个单词拼写错误，也许还可以加上一个感叹号。要编辑文件，我们不需要返回文本编辑器。我们可以通过 iPython 提示符打开它。

在下一行输入：edit filename，如下所示：

```
edit believe.py
```

iPython 将打开文件，然后你可以编辑它。记得修正拼写错误并添加感叹号：

```python
journey = ["Don't", "Stop", "Believing!"]
for x in journey:
    print(x + "\n")
```

编辑完成后，保存文件并关闭编辑器。iPython 将执行以下结果：

```
Don't
Stop
Believing!
```

以下是整体效果：

![](img/01776f26893537d43e1f1a0d3d3fa012_67_0.png)

如果你想检查已运行的命令，可以在下一行输入“history”并按回车键。控制台将按顺序显示你在本次会话中运行过的命令。

在此示例中，它将是：

```
cd C:\Users\awesomestudent\python script
run believe.py
edit believe.py
history
```

如果你查看代码，这些都是你运行过的所有命令，除非你一直在一个窗口中练习，并在本章的所有其他部分中继续操作。那样的话，你会看到更多内容。

# 运行系统命令

你将能够从 iPython 提示符运行系统命令。任何以感叹号开头的语句都将被视为操作系统的系统命令。以下是一些你可以运行来测试此功能的系统命令示例。

- `!dir` = 这将提供你所在目录的信息。
- `!date` – 这将根据你的系统提供日期。

系统命令的另一个有趣之处在于，你可以将其中一些命令分配给 Python 变量。例如，你可以有如下代码：

```python
var = !date
print(var)
```

输出将是：

```
['The current date is: Thu 12/10/2020 ', 'Enter the new date: (mm-dd-yy) ']
```

如你所见，输出在换行处被分割，形成一个列表。如果你输入：`var?`，它将显示如下内容：

Type: Slist

String form: ['The current date is: Thu 12/10/2020 ', 'Enter the new date: (mm-dd-yy) ']

Length: 2

File: c:\awesomestudent\lib\site-packages\ipython\utils\text.py

Docstring:

List derivative with a special access attributes.

These are normal lists, but with the special attributes:

- `.l` (or `.list`) : value as list (the list itself).
- `.n` (or `.nlstr`): value as a string, joined on newlines.
- `.s` (or `.spstr`): value as a string, joined on spaces.
- `.p` (or `.paths`): list of path objects (requires path.py package)

Any values which require transformations are computed only once and cached.

另一件令人兴奋的事情是，你可以同时处理 Python 表达式和系统表达式。

```python
myVar = "friends are all you need"
!echo = "She said {myVar}"
```

此代码的结果将是：

```
= "She said friends are all you need"
```

这非常方便。你也可以用它进行计算。运行以下代码查看：

```python
x = 2
y = 20
z = y / x
!echo "{y} divided by {x} equals to {z}"
```

输出将是：

```
"20 divided by 2 equals to 10.0"
```

当你去掉 `!echo "{y} divided by {x} equals to {z}"` 中的引号时，输出将没有任何引号，但它仍然有效。

# Jupyter

现在，我们将开始使用 Jupyter。

## 它有什么作用？

Jupyter 是一个重要的数据科学工具，具有独特的能力，可以容纳代码、人类语言和各种其他技术。数据科学家可以在多种语言中进行计算，并在同一空间中显示图形和构建报告。这些数据也可以导出为流行的格式，如 HTML、pdf 和 Excel 文件。Jupyter 的集成性、易用性和直观设计使其成为热门选择。Jupyter 也是一个服务器端程序，在浏览器中打开。还有一个可以在网上运行的云版本。我们将使用本地版本。

## 快速概览

本节的目的是让你熟悉使用 Jupyter。教导人们最好的方法之一是向他们展示事物是如何工作的。因此，在本节中，我们将大部分时间这样做。请跟着操作。

Jupyter 界面分为两部分：页眉和主体。它是基于 Web 的，在浏览器中运行，因此这些术语与网站相关的术语具有相同的含义。

主体由单元格组成。单元格是 Jupyter 中最关键的概念之一。每个单元格可以容纳不同的内容，一个可以容纳代码并运行它，另一个可以容纳 markdown（一种类似于 HTML 的语言），可以作为解释器或其他用途。你可以添加任意数量的单元格，一个单元格可以包含必要的任意多代码。markdown 允许你添加文本、图像，并使文档赏心悦目。你可以看到它如何成为处理数据和制作精美报告的工具。它通过将工具集成在一个地方，减少了需要使用的工具数量。

当你安装 Anaconda 时，Jupyter Notebooks 也应该被安装。你可以通过长路径或短路径访问它。

长路径是前往你的操作系统搜索并找到 Anaconda Navigator。窗口将打开一套随 Anaconda 附带的应用程序，有些已安装，有些待安装。通过点击启动按钮启动 Jupyter Notebooks。不要打开 JupyterLabs。

短路径是打开 Anaconda 提示符并输入：`jupyter notebook`，或从开始菜单点击程序图标。

完成后，你的默认浏览器将打开一个类似这样的页面。

![](img/01776f26893537d43e1f1a0d3d3fa012_74_0.png)

你会注意到列出了一些你的文件夹和文件。你可以从浏览器导航你的计算机，以在 Jupyter 中打开你想要的文件。在左上角，有三个选项卡：文件、运行和集群。文件选项卡是我们当前所在的选项卡。它根植于服务器启动的目录。

运行选项卡将显示在任何给定时刻正在运行的所有笔记本。随着你打开更多笔记本并工作，你可以来这里跟踪所有内容或关闭一些你不再需要的笔记本。这是因为关闭笔记本的页面/选项卡与关闭其内核不同。要完全关闭它，你必须关闭内核。在此选项卡下，如果笔记本服务器在本地运行，你还会找到正在运行的终端。

“集群”选项卡将为你提供 IPython Parallel 集群的摘要，但你需要安装 IPython Parallel 扩展才能使此功能工作。

要创建并打开一个新的笔记本，你需要导航到右上角。点击“新建”并选择“Python 3”。你将被带到另一个页面，界面如下：

![](img/01776f26893537d43e1f1a0d3d3fa012_75_0.png)

旁边带有 In[ ] 的水平块就是一个单元格的示例。单元格会根据其设置改变行为。点击单元格并在其中输入以下代码：

```
8 + 9
```

当你按下 Enter 键时，代码不会执行。你可以通过按 CTRL + Enter 或点击标题菜单部分中的播放/运行按钮来执行它。

代码的输出将是：17

你还会注意到，输入单元格和输出现在共享相同的编号。我们需要运行更多代码来展示其意义。

要添加另一个单元格，请按标题菜单上的 + 按钮。

现在，通过按键盘上的 B 键在新单元格下方添加另一个单元格（要使其生效，请点击页面其他位置或按 ESC）。点击上面的单元格并输入此代码：

```
print("I am first")
```

运行代码并按键盘上的 A 键。在你刚创建的新单元格中运行以下代码：

```
print("I am first")
```

正如你将看到的，代码输出相同的消息。如果是在任何其他情况下，我们将不知道这两个代码块中哪个先执行。我们会假设在前面的那个先执行，但那是错误的。这就是 In 和 Out 括号中的数字的作用。它们有助于判断哪个单元格的代码在哪个之前执行：2 在 3 之前，但单元格的排列方式不会告诉我们这一点。

![](img/01776f26893537d43e1f1a0d3d3fa012_76_0.png)

如果我们有多个运行不同代码的块，点击一个单元格执行，然后点击另一个，如此往复可能会很繁琐。笔记本通过允许我们按 Shift + Enter 来解决这个问题，这样我们就可以在焦点移到下一个单元格时再次按 Enter 来轻松执行代码。

在空单元格中输入以下代码：

```
if 10 > 2:
    print("Hello Jupyter" * 3)
```

取消焦点（不要运行代码），按 B 并在新单元格中输入此代码：

```
20 * 20
```

取消焦点并添加另一个单元格。在其中输入以下代码：

```
print("I am getting the hang of this")
```

**警告：不要复制粘贴上面的任何代码。这可能会导致错误。**

回到第一个单元格。按住 Shift 并按 Enter。你会看到代码执行，然后下一个单元格将被高亮显示。当你再次按 Enter 时，该代码将运行。你可以想象多次这样做，这样你就可以快速运行代码，而不是选择一个单元格并按 Enter 或多次导航到运行按钮。

现在，选择或创建一个新单元格。转到下拉菜单并选择 Markdown。你会看到类似 iPython 的 In[] 表达式消失了。这是因为我们告诉 Jupyter 我们不会在该单元格中运行 Python。在单元格中输入以下内容：

```
# Below I Am Going To Show You A Graph
# Remember I Am Just A Learner
*Still an awesome student though*
```

现在，运行代码，你会看到这三行分别等同于以下 HTML 标签：<H1>、<H2> 和 <em>。

在下方添加一个单元格并输入此代码：

```
import matplotlib.pyplot as plt

import numpy as np

fig, ax = plt.subplots()

ax.plot([1, 2, 3, 4], [5, 8, 2, 3])
```

现在，上面的 markdown 就有意义了。我们在笔记本中显示了一个图表，并且与之结合的是我们运行的数据。你可以看到如何使用所有这些工具构建一个引人注目的文档。你可以用 markdown 做很多事情来定制你的文档并添加多媒体。将其与所有其他 Python 工具结合使用，效果更佳。

![](img/01776f26893537d43e1f1a0d3d3fa012_77_0.png)

如果你想下载文档，可以转到“文件”并选择“下载”。你还可以探索那里的一些选项，如“另存为”选项。

Markdown 是一门相当容易学习的语言。下面是一个快速备忘单，帮助你入门（Lee, 2018）：

| 功能 | 语法 |
| :--- | :--- |
| H1 到 H6 标题 | # 标题文本 ## 标题文本 ### 标题文本 #### 标题文本 ##### 标题 |
| 斜体 | *此文本为斜体* |
| 粗体 | **此文本为粗体** |
| 引用块 | > 引用块段落必须在每行开头 > 有一个右箭头括号 |
| 无序列表 | - 项目符号项 - 项目符号项 - 项目符号项 - 使用两个空格缩进下一行 |
| 有序列表 | 1. 编号列表项 2. 编号列表项 3. 编号列表项 1. 有序列表可以 |
| 混合列表 | 1. 看我混合列表类型！ - 很棒吧 |
| 水平线 | ---------- 注意：你可以选择三个连字符、星号和下划线。 |
| 超链接 | 这是一个[示例链接](https://www.example.com) |
| 图片 | ![替代文本](http://example.com/image/path.jpg) |

忽略 markdown 当你用 \*反斜杠\* 前缀 markdown 时，格式将被忽略

内联代码 `一些内联代码`

代码块 这将支持一个代码块 多行代码 适合用于说明目的

删除线 ~~之间的文本将被划掉~~

硬换行 一些文本\ 新行但不是新段落

| 第一个标题 | 第二个标题 |
|---|---|
| 单元格 1 内容 | 单元格 2 |

+   - [x] 已完成任务 - [ ] 我尚未完成的事情 - [ ] \(可选) 要忽略的括号

表情符号 :emojicode:

# 理解模态

Jupyter 笔记本具有模态性，这意味着键盘的行为会根据工作模式而改变。在上一节中，尽管可能看起来如此，但我们一直很注意何时应该使用键盘快捷键，何时不应该。这是因为模态性。

有两种模式决定了笔记本的行为：编辑模式和命令模式。当单元格左侧的边距为蓝色时，你知道你处于命令模式。当单元格高亮显示为绿色时，你处于编辑模式。

让我们来说明模态性。点击一个单元格。输入 d 然后按 Tab。这就像我们在 iPython 部分学到的代码补全功能。你会得到可以导航的建议。因为单元格有绿色边框，所以你处于编辑模式。现在按 Esc。按 Esc 会激活命令模式。你会注意到，在此模式下按 Tab，笔记本会将下一个单元格高亮显示为绿色，而不是提供代码补全。

下面是一个根据激活模式列出的命令表。学习命令很重要，因为命令为我们提供了一种快速、简单的方式来操作笔记本。在小项目中，使用光标来回导航可能不是大问题，但如果你处理大型文档，这可能会拖慢你的速度。

以下表格取自 Tutorialspoint（Jupyter Notebook - Editing - Tutorialspoint, n.d.）。

# 命令模式（按 Esc 启用）

| 命令 | 操作 |
| :--- | :--- |
| F | 查找和替换 |
| Ctrl-Shift-F | 打开命令面板 |
| Ctrl-Shift-P | 打开命令面板 |
| Enter | 进入编辑模式 |
| P | 打开命令面板 |
| Shift-Enter | 运行单元格，选择下方 |
| Ctrl-Enter | 运行选定的单元格 |
| Alt-Enter | 运行单元格并在下方插入 |
| Y | 将单元格更改为代码 |
| M | 将单元格更改为 markdown |
| R | 将单元格更改为原始 |
| K | 选择上方单元格 |
| Up | 选择上方单元格 |
| Down | 选择下方单元格 |
| J | 选择下方单元格 |
| Shift-K | 扩展选择上方单元格 |
| Shift-Up | 扩展选择上方单元格 |
| Shift-Down | 扩展选择下方单元格 |
| Shift-J | 扩展选择下方单元格 |
| Ctrl-S | 保存并检查点 |
| S | 保存并检查点 |
| Shift-L | 切换所有单元格的行号，并持久化设置 |
| Shift-Space | 向上滚动笔记本 |
| 1 | 将单元格更改为标题 1 |
| 2 | 将单元格更改为标题 2 |
| 3 | 将单元格更改为标题 3 |
| 4 | 将单元格更改为标题 4 |
| 5 | 将单元格更改为标题 5 |
| 6 | 将单元格更改为标题 6 |
| A | 在上方插入单元格 |
| B | 在下方插入单元格 |
| X | 剪切选定的单元格 |
| C | 复制选定的单元格 |
| V | 在下方粘贴单元格 |
| Z | 撤销单元格删除 |
| D,D | 删除选定的单元格 |
| Shift-M | 合并选定的单元格，或当前单元格 |
| Shift-V | 在上方粘贴单元格 |
| L | 切换行号 |
| O | 切换选定单元格的输出 |
| Shift-O | 切换选定单元格的输出滚动 |
| I,I | 中断内核 |
| 0,0 | 重启内核（带对话框） |
| Esc | 关闭页面 |
| Q | 关闭页面 |
| Space | 向下滚动笔记本 |

## 编辑模式（按 Enter 键启用）

| 快捷键 | 操作 | 快捷键 | 操作 |
| :--- | :--- | :--- | :--- |
| Tab | 代码补全或缩进 | Ctrl-Home | 跳转到单元格开头 |
| Shift-Tab | 显示工具提示 | Ctrl-Up | 跳转到单元格开头 |
| Ctrl-] | 增加缩进 | Ctrl-End | 跳转到单元格末尾 |
| Ctrl-[ | 减少缩进 | Ctrl-Down | 跳转到单元格末尾 |
| Ctrl-A | 全选 | Ctrl-Left | 向左移动一个单词 |
| Ctrl-Z | 撤销 | Ctrl-Right | 向右移动一个单词 |
| Ctrl-/ | 注释 | Ctrl-M | 进入命令模式 |
| Ctrl-D | 删除整行 | Ctrl-Shift-F | 打开命令面板 |
| Ctrl-U | 撤销选择 | Ctrl-Shift-P | 打开命令面板 |
| Insert | 切换覆盖标志 | Esc | 进入命令模式 |
| Ctrl-Backspace | 删除光标前的单词 | Ctrl-Y | 重做 |
| Ctrl-Delete | 删除光标后的单词 | Alt-U | 重做选择 |
| Shift-Enter | 运行单元格，选中下方单元格 | Ctrl-Shift-Minus | 在光标处分割单元格 |
| Ctrl-Enter | 运行选中的单元格 | Down | 向下移动光标 |
| Alt-Enter | 运行单元格并在下方插入新单元格 | Up | 向上移动光标 |
| Ctrl-S | 保存并创建检查点 | | |

# Jupyter 单元格魔法函数

我们将简要介绍一些在 Jupyter 中最有用的魔法函数。

## %%js/javascript

这个魔法函数允许你在单元格中使用 Javascript 代码。当你想利用 JS 的其他工具来改进工作时，这会很方便。有些人更喜欢用 JavaScript 来完成某些任务。让我们来演示一下这是如何工作的。

在一个单元格中，输入以下代码：

```
%%js
let x = [2, 22, 9, 10, 50, 100]

function containsOdd(x){

console.log(x)

x.forEach(item => {

let be = item % 2

console.log(item)

if(be != 0){

alert("We found an odd number")

console.log("inner")

}

} )

}

containsOdd(x);
```

你应该会看到一个提示框显示：We found an odd number。我们特意用包含循环、数组和函数的多行代码来演示，以表明其功能不受限制。你可以在单元格中制作一个小型应用或添加 js 可视化效果并运行它。

## %%html

如果 Markdown 不是你的强项，而你更熟悉 HTML，你可以使用上面的魔法函数来使用 HTML。只需确保你的单元格设置为“代码”而不是“Markdown”。这是因为 Python 需要运行并渲染你的 HTML。

在代码单元格中输入以下内容：

```
%%html

<h1> This is H1 Tag </h1>

<p> This is a paragraph about how interesting it is that I have managed to do this in a notebook that essentially runs on Python. </br> Look, I have added a new line</p>
```

点击运行，你将看到 HTML 被渲染到页面上。

## %who_Is

这个魔法命令将列出单元格中的所有变量。你也可以指定想要查看的信息类型，例如函数、列表或字符串。

下表列出了一些你可以使用的重要魔法函数（Mueller, n.d.）：

| 魔法函数 | 仅类型即可提供状态？ | 描述 |
| :--- | :--- | :--- |
| %alias | 是 | 为系统命令分配或显示别名。 |
| %autosave | 是 | 显示或修改自动保存 Notebook 的间隔。 |
| %cls | 否 | 清除屏幕。 |
| %colors | 否 | 指定用于显示与提示符和输出相关的文本的颜色。 |
| %config | 是 | 允许你配置 IPython。 |
| %file | 否 | 输出包含对象源代码的文件名。 |
| %hist | 是 | 显示当前会话中发出的魔法函数命令列表。 |
| %install_ext | 否 | 安装指定的扩展。 |
| %load | 否 | 从另一个来源（如在线 URL 或本地文件）加载应用程序代码。 |
| %load_ext | 否 | 使用模块名称加载 Python 扩展。 |
| %lsmagic | 是 | 显示当前可用的魔法函数列表。 |
| %magic | 是 | 显示一个帮助屏幕，显示有关魔法函数的信息。 |
| %matplotlib | 是 | 设置用于绘图的后端处理器。使用 inline 后端会在 Notebook 中渲染绘图。 |
| %paste | 否 | 将剪贴板的内容粘贴到 IPython 环境中。 |
| %pdef | 否 | 显示如何调用对象（假设对象是可调用的）。 |
| %pdoc | 否 | 显示对象的文档字符串。 |
| %pinfo | 否 | 显示有关对象的详细信息（通常比 %pdoc 更多）。 |
| %pinfo2 | 否 | 显示有关对象的额外详细信息（如果可用）。 |
| %reload_ext | 否 | 重新加载先前安装的扩展。 |
| %source | 否 | 显示对象的源代码（假设源代码可用）。 |
| %unalias | 否 | 从列表中移除先前创建的别名。 |
| %unload_ext | 否 | 卸载指定的扩展。 |
| %%writefile | 否 | 将单元格的内容写入指定文件。 |

# IPyWidgets

IPyWidgets 是一个 Python 库，允许你创建交互式 HTML 图形用户界面，这些界面被称为小部件。它们种类繁多。你可以制作滑块、文本框、按钮等等。你可以用它们以创造性的方式探索数据，并在 Python 和 Javascript 等两种不同语言之间同步信息。小部件将通过 Python 渲染，但用户端（前端）的结果将是 HTML 和 JavaScript。这意味着你可以使用 Javascript 来通信数据。

## 小部件基础

要使用 iPyWidgets，你需要先导入它们。你需要使用以下代码来完成：

```python
import ipywidgets as widgets
```

小部件具有一种显示机制，允许它们被显示。小部件总是显示在单元格下方的输出区域。你也可以使用 `display()` 函数来显示小部件。

这意味着你可以通过两种方式之一显示小部件：

```python
widgets.IntSlider()
```

或者

```python
a = widgets.IntSlider()
```

```python
display(a)
```

试一试。输出将如下所示：

![](img/01776f26893537d43e1f1a0d3d3fa012_85_0.png)

根据你的具体情况，其中一种方式会比另一种更合适。你可以使用 `close()` 方法关闭一个小部件。通常，你会在小部件下方的下一个单元格中调用此方法。

你可以通过使用 `value` 属性来了解更多关于小部件属性的信息。它之所以有效，是因为小部件是对象。下面是一个示例：

```python
widgets.value
```

你也可以使用点表示法来更改小部件的值。像这样：

```python
widgets.value = 50
```

小部件还具有 `keys`、`description` 和 `disabled` 属性。你可以使用以下代码查看小部件状态属性的完整列表：

```python
widgets.keys
```

你可以像这样设置小部件的属性：

```python
widgets.Text(value="I believe in life", disabled=False)
```

![](img/01776f26893537d43e1f1a0d3d3fa012_86_0.png)

我们可以在单元格中声明小部件时就为其提供属性。我们也可以使用 `link` 或 `jslink` 方法来链接两个小部件的值，这样当一个的值更新时，另一个也会更新。

像这样：

```python
s = widgets.IntText()
b = widgets.IntSlider()
display(s, b)

link = widgets.jslink((s, 'value'),(b, 'value'))
```

警告：请勿复制粘贴。这可能会导致错误。请手动输入。

![](img/01776f26893537d43e1f1a0d3d3fa012_87_0.png)

当你将 ‘Int’ 替换为 ‘Float’ 时，滑块将使用 `widgets` 关键字来实例化小部件，从而显示并处理浮点数。实际上，我们必须这样做，因为我们在这里将它们导入为 `widgets`：

```python
import ipywidgets as widgets
```

我们本可以这样做，例如：

```python
import ipywidgets as wids
```

那么我们将使用关键字 “wids” 来进行我们的工作。像这样：

```python
wids.Text(value="life is peachy", disabled=True)
```

一旦你链接了小部件，你可以使用以下代码取消链接：

```python
#link.unlink()
```

# Interact

这个小部件让你可以交互式地探索数据和代码。这是小部件提供的最令人兴奋的功能之一，所以让我们在下面介绍它的一些特性和用途。

Interact 为函数的参数生成 UI 控件。当你操作控件时，函数会被调用。在探索一个函数之前，你需要先定义该函数。当你使用用户界面并更改参数的值，函数会执行并给出答案，然后实时显示出来。然而，它会根据你传递的参数表现不同。以以下函数为例：

```python
def h(x):
    return x
```

如果你传递 x=10，会出现一个滑块，它会持续传递滑块指示的任何数值，答案将在右侧返回。你会这样传递函数：

```python
interact(h, x=10);
```

根据你传递的其他参数类型，`interact` 会显示不同的内容。如果你传递一个字符串，`interact` 会给你一个文本框而不是滑块。如果你传递一个布尔值，它会给你一个复选框。以下是两者的示例：

```python
interact(h, x="Chocolate rocks!")
interact(h, x="True")
```

`interact` 可以处理具有多个参数的函数。你只需确保在这种情况下，“x”与你想要绑定到 UI 的参数匹配即可。

所以，如果你有一个像这样的函数：

```python
def f(o, l):
    return (o, l)
```

你可以为每个参数创建一个不同的 `interact` UI，像这样：

```python
interact(o="Life is summer", l=10)
```

`o` 将生成一个包含文字“Life is summer”的文本框，而 `l` 将给我们一个设置为十的滑块。

在某些情况下，你可能想创建一个具有固定值的 UI。这将防止该值在你探索数据功能时被更改。当你这样做时，`interact` 不会为具有固定值的参数生成 UI。以下是一些示例代码：

```python
def wix(a, b):
    return (a, b)

interact(wix, a=fixed(50), b=15)
```

正如我们所看到的，当你传递一个整数时，你会得到一个整数滑块。当你传递一个浮点数时，也会发生这种情况。在某些情况下，你可能想定义滑块的一些特性。你可能希望滑块有范围限制，或者每次增加十或三而不是一。

“Interact” 通过以下属性为你提供了这样做的能力：`min`、`max`、`step` 和 `value`。

“Min” 允许你设置滑块的最小值。这是滑块的下限，位于左侧。你可以将此数字设置为零、负数或正数。“Max” 设置滑块可以达到的最大值。“Step” 设置滑块移动时增加或减少的值。“Value” 是滑块实例化时的数字。

以下是下面的一个示例：

```python
interact(f, x=widgets.FloatSlider(min=-50.0, max=75.0, step=2, value=5))
```

这可以通过使用以下语法来简化：

```python
def f(a):
    return (a)

interact(f, a=(10.0, 90.0, 1.0))
```

上面的代码设置了一个浮点滑块，最小值为 10.0，最大值为 90.0，每次增加或减少 1.0。如果你只提供前两个参数，你将只设置最小值和最大值。你可能想知道上面的代码如何设置默认值。为此，你必须在定义函数时传递初始值，像这样：

```python
@interact(a=(-10, 50, 0.5))
def f(a=10):
    return a
```

上面的代码将给你一个默认值为十的滑块。

我们还没有讨论的另一件事是如何使用 `interact` 构建下拉菜单。为此，你必须传递一个列表而不是字符串。像这样：

```python
interact(f, a=['Pop', 'Rock', 'Classic', 'R&B', 'Hip Hop'])
```

上面的代码将生成一个包含列表中音乐类型的下拉菜单。在某些情况下，你想要一个可以传递非字符串值的下拉菜单。为此，你必须传递标签/值对。当一个人选择一个标签时，与该标签配对的值将被传递。下面是一个例子：

```python
interact(f, a=[('option one', 30), ('option two', 28), ('option three', 75), ('option four', 99)]);
```

在这种情况下，当你选择“option two”时，你会得到二十八，依此类推。

# 交互式控件

`interactive` 是另一个函数，其工作方式与 `interact` 非常相似，但它允许你重用控件并访问绑定到 UI 的数据。`interactive` 不像 `interact` 那样自动显示数据。因此，你必须在函数中定义一个显示方法。以下是 `interactive` 函数必须如何编写才能显示数据的语法：

```python
from IPython.display import display

def f(x, y):
    display(x + y)
    return x + y
```

当你运行以下代码时，`interactive` 会返回控件实例：

```python
widget = interactive(f, x=20, y=70)
```

# 控件类型

下面，我们将探讨控件的类型及其属性。你将能够使用包含的语法来制作自己的控件。本节将向你展示如何控制控件的不同特性。我们将从我们已经熟悉的控件开始，并逐步介绍新的控件。

# 数值控件

第一种类型的控件是数值控件。它们用于显示数字。整数和浮点数，有界和无界，在处理浮点数或整数时共享相同的结构。

下面是一个浮点滑块的示例，其中包含你可以操作的属性：

```python
widgets.FloatSlider(
    value=90.0,
    min=0.0,
    max=100.0,
    step=5.0,
    description='This is a Float slider:',
    disabled=False,
    continuous_update=False,
    orientation='horizontal',
    readout=True,
    readout_format='.1f',
)
```

列表中的前四个值你会很熟悉。我们已经讨论过这些。`description` 变量允许你设置将显示在滑块旁边的标签。在这种情况下，它会说“This is a Float slider”。`orientation` 告诉我们滑块应如何显示。`Int` 滑块的结构也将类似。

```python
widgets.IntSlider(
    value=7,
    min=0,
    max=100,
    step=1,
    description='This is an Int slider',
    disabled=False,
    continuous_update=False,
    orientation='horizontal',
    readout=True,
    readout_format='d'
)
```

如果你想让任一滑块垂直显示，你需要将 `orientation` 更改为 `vertical`。这样，它看起来更像一个推子。如果你通过更改 `description` 将其标记为“音量”，可能会更好。也许将音量设置为三十，因为它不太安静也不太响。像这样：

```python
widgets.IntSlider(
    value=30,
    min=0,
    max=100,
    step=1,
    description='Volume',
    disabled=False,
    continuous_update=False,
    orientation='vertical',
    readout=True,
    readout_format='d'
)
```

## 范围滑块

范围滑块生成一个 UI，允许你通过控制滑块上的两个点来定义一个范围。有 `Int` 范围滑块和 `Float` 范围滑块。以下是两者的语法：

```python
widgets.IntRangeSlider(
    value=[10, 50],
    min=0,
    max=100,
    step=1,
    description='Range Test:',
    disabled=False,
    continuous_update=False,
    orientation='horizontal',
    readout=True,
    readout_format='d',
)
widgets.FloatRangeSlider(
    value=[2.3, 8.0],
    min=0,
    max=10.0,
    step=0.1,
    description='Float Range Test:',
    disabled=False,
    continuous_update=False,
    orientation='horizontal',
    readout=True,
    readout_format='.1f',
)
```

你会注意到 `value` 参数现在传递了一个包含两个值的列表。内部的值定义了控制按钮在滑块上的默认位置。默认情况下，`Float` 范围滑块的范围是 2.3 到 8.0 (2.3 - 8.0)，`Int` 范围滑块的范围是十到五十 (10-50)。通过向任一方向移动按钮，我们可以扩大和缩小范围，或者增加或减少其音量。

## 进度条

`IntProgress` 允许用户可视化不同函数的进度。你可以在 `bar_style` 属性下为这些条形图提供类似 Bootstrap 的主题 - `success`、`info`、`warning` 或无。你可以使用 `FloatProgress` 或 `IntProgress` 来完成此操作。以下是两者的示例：

```python
widgets.IntProgress(
    value=50,
    min=0,
    max=100,
    step=1,
    description='Loading:',
)
```

# 有界文本部件

这些部件允许您显示类似文本框的部件，用于接受指定范围内的数字。当它们获得焦点时，用户可以选择使用右侧的箭头或方向键来增加或减少数值。或者，他们可以在字段中输入想要的数字，但如果输入的数字超出范围，文本框将显示红色边框并拒绝接受该值。

以下是 `BoundedIntText` 部件的语法。这意味着它只接受指定范围内的整数。

```python
widgets.BoundedIntText(
    value=5,
    min=0,
    max=18,
    step=1,
    description='Bounded Int Text:',
    disabled=False
)
```

以下是配置为接受 1.0 到 20.0 之间值的 `BoundedFloatText` 示例：

```python
widgets.BoundedFloatText(
    value=10.0,
    min=1.0,
    max=20.0,
    step=0.5,
    description='Bounded Float Text:',
    disabled=False
)
```

有界文本部件的替代方案是那些无界的部件。只要值符合指定的格式，这些部件可以接受任何值。例如，`IntText` 只接受整数，而 `FloatText` 只接受浮点数。当数字不符合格式时，文本框将显示红色边框。

以下是两者的示例：

```python
widgets.IntText(
    value=200,
    description='Put in any integer:',
    disabled=False
)
```

`IntText` 中的默认值将是 200。

```python
widgets.FloatText(
    value=11.5,
    description='Put in any float number:',
    disabled=False
)
```

文本框中的默认值将是 11.5。

# 布尔部件

顾名思义，布尔部件是开或关的部件，可以是 a 或 b，True 或 False。在这个类别中，我们只有三种部件。

第一个部件是切换按钮。根据用例，您可能希望将其值设置为 True 或 False。它们具有工具提示功能，当用户将光标悬停在按钮上时会显示解释。工具提示在 `tooltip` 属性下定义。它们还被赋予了类似 Bootstrap 的样式或完全没有样式。

这是一个示例：

```python
widgets.ToggleButton(
    value=False,
    description='Click me',
    disabled=False,
    button_style='',
    tooltip='You will see magic',
    icon='check'
)
```

下一个布尔部件是复选框。您可以在 "description" 参数下为其添加标签。下面是一个示例：

```python
widgets.Checkbox(
    value=False,
    description='Check to show',
    disabled=False
)
```

最后一个是只读部件，用于指示某事是否有效。该部件显示两个值：Valid 和 Invalid。`description` 属性指定当前是哪种情况。它的外观如下：

```python
widgets.Valid(
    value=False,
    description='Valid',
)
```

# 选择部件

选择部件是允许用户从多种选项中进行选择的部件。这些包括下拉列表、单选按钮等。要传递选项，请使用列表或值对。我们在讨论数值部件时已经看过了下拉部件，因此这里不再赘述。但是，我将展示您可以用于下拉部件的另一种语法：

```python
widgets.Dropdown(
    options=['1', '2', '3'],
    value='2',
    description='Number:',
    disabled=False,
)
```

列表中的下一个是单选按钮，当您希望一次只选择一个选项时，它们是最佳选择。这是一个示例：

```python
widgets.RadioButtons(
    options=['The Matrix', 'Matrix: Reloaded', 'Matrix: Revolutions'],
    value='The Matrix',
    description='Which is the best Matrix movie?:',
    disabled=False
)
```

该部件将展示《黑客帝国》系列电影，用户必须选择他们认为哪一部最好。他们不能选择一部或两部，因为这违背了问题的目的。

另一种类似于单选按钮的是选择部件，因为它们只允许用户选择一个选项。它们能够使用各种 UI 来实现这一点。我们来看一个不同 UI 的示例。

以下选择部件将显示一个带有行的文本框。当用户选择一个值时，该值将被高亮显示。它还有一个 `rows` 属性，用于指定框中的行数。

```python
widgets.Select(
    options=['The Matrix', 'Matrix: Reloaded', 'Matrix: Revolutions', 'Matrix 4'],
    value='Matrix: Revolutions',
    description='Choose a Matrix movie:',
    disabled=False
)
```

您也可以在滑块中呈现相同的选项。当用户移动滑块时，值将更改为他们想要的电影。以下是该示例：

```python
widgets.SelectionSlider(
    options=['The Matrix', 'Matrix: Reloaded', 'Matrix: Revolutions', 'Matrix 4'],
    value='sunny side up',
    description='Slide to pick a Matrix movie',
    disabled=False,
    continuous_update=False,
    orientation='horizontal',
    readout=True
)
```

`SelectMultiple` 允许您在按住 Shift 或 Ctrl 并使用方向键点击选项时选择多个选项。

```python
widgets.SelectMultiple(
    options=['The Matrix', 'Matrix: Reloaded', 'Matrix: Revolutions', 'Matrix 4'],
    value=['Matrix 4'],
    description='Add the Matrix movies you want',
    disabled=False
)
```

我们要讨论的最后一个选择部件是 `ToggleButtons` 选择部件。它的工作原理是呈现一组按钮。一次只能选择一个。在我们的示例中，让我们想象一下，当您按下带有电影名称的按钮时，该电影就会播放。按钮将被高亮显示以显示当前正在播放的电影。您还可以添加类似 Bootstrap 样式的工具提示。

```python
widgets.ToggleButtons(
    options=['The Matrix', 'Matrix: Reloaded', 'Matrix: Revolutions', 'Matrix 4'],
    description='Play a movie by clicking:',
    disabled=False,
    button_style='success',
    tooltips=['Neo has to choose', 'Neo Meets the Architect', 'Machines rain fire', 'No one knows'],
)
```

还有更多部件可以添加到您的文档中，为它们带来交互性。

# 第四章：Pandas

Pandas 是一个开源的 Python 库，提供易于使用的数据结构和其他数据分析工具。它在广泛的领域中有着广泛的应用。在本章中，我们将向您介绍 pandas。随着我们的进行，您将看到我们正在讨论的这些各种工具如何创建数据分析工具包。

以下是文档中列出的 pandas 的优点（Package overview — pandas 1.1.5 documentation, n.d.）：

-   轻松处理浮点和非浮点数据中的缺失数据（表示为 NaN）
-   大小可变性：可以从 DataFrame 和更高维对象中插入和删除列
-   自动和显式数据对齐：对象可以显式对齐到一组标签，或者用户可以简单地忽略标签，让 Series、DataFrame 等在计算中自动为您对齐数据
-   强大、灵活的 group by 功能，用于在数据集上执行拆分-应用-组合操作，用于聚合和转换数据
-   使将其他 Python 和 NumPy 数据结构中参差不齐、索引不同的数据转换为 DataFrame 对象变得容易
-   智能的基于标签的切片、花式索引和大型数据集的子集化
-   直观的数据集合并和连接
-   灵活的数据集重塑和透视
-   轴的分层标签（每个刻度线可以有多个标签）
-   强大的 IO 工具，用于从平面文件（CSV 和分隔符）、Excel 文件、数据库加载数据，以及从超快的 HDF5 格式保存/加载数据
-   时间序列特定功能：日期范围生成和频率转换、移动窗口统计、日期偏移和滞后

# 设置你的环境

当你安装 Anaconda 时，pandas 应该也已经被安装了。为了确保这一点，打开你的 Anaconda Prompt 并运行以下命令：

```
conda install pandas
```

如果 pandas 已经安装，它会告诉你。如果没有，pandas 将会被安装。

# Pandas 数据结构

pandas 有两种数据结构：DataFrame 和 Series。最好将它们理解为低维数据类型的容器。这意味着更复杂的数据结构内部包含着维度较少的数据。在我们的例子中，DataFrame 包含 Series，而 Series 包含标量。标量是只包含单个值的数据结构。它们可以是字符、数字或布尔值。

DataFrame 或 Series 内部的数据是可以更改的。Series 的长度不能更改，但可以向 DataFrame 添加列。这不应该让你担心，因为 pandas 中使用的大多数方法都会创建新对象，而不会修改原始数据。pandas 在适当的地方提供了不可变性。DataFrame 是二维的、大小可变的，并且通常包含标签不同的列。Series 是一维的，它们的大小不能更改，并且具有标签同质的列（Package overview — pandas 1.1.5 documentation, n.d.）。

要开始使用 pandas，请使用以下代码导入它：

```
import pandas as pd
```

pd 是 pandas 公认的别名。

我们将在 Jupyter 中使用 pandas。在 Jupyter notebook 中编写该代码以及之后的所有代码。创建一个新的 notebook 并开始工作。

# DataFrames 与 Series

我们将创建一个 DataFrame 结构来说明 pandas DataFrame 如何存储和显示数据。如果你了解 JSON 或熟悉 JavaScript 对象，语法将很容易理解。例如，列及其标签是属性，行是索引。

以下 DataFrame 结构捕获了《南方公园》的主要角色、他们的名字、年龄和性别。转到 Jupyter Notebooks，在导入 pandas 后输入此代码：

```
df = pd.DataFrame({
"Name": ["Eric Cartman",
"Stan Marsh",
"Kyle Broflovski",
"Kenny McCormick"],
"Age": [10, 10, 10, 10],
"Sex": ["male", "male", "male", "male"]}
)
```

当你在下一行输入 df 并运行时，它应该会给你一个像这样的表格：

| Name | Age | Sex |
|---|---|---|
| Eric Cartman | 10 | male |
| Stan Marsh | 10 | male |
| Kyle Broflovski | 10 | male |
| Kenny McCormick | 10 | male |

你会注意到这看起来更像你在 Excel 等程序中用来存储数据的表格。这就是 DataFrame 背后的概念，但这些数据可以以 Series 数据类型呈现。我们选择这个例子是为了展示 pandas 能够存储不同类型的数据。例如，在上面的例子中，存储了文本和数值数据。

如果你想单独访问表格中的名字，你可以输入：

```
df["Name"]
```

当你这样做时，pandas 将检索一个 Series，它是一列。左边的数字是行号或索引。它将输出类似这样的内容：

```
0 Eric Cartman
1 Stan Marsh
2 Kyle Broflovski
3 Kenny McCormick
```

在某些情况下，最好使用 Series。创建一个 Series 的语法如下：

```
shoppingList = pd.Series(['eggs', 'bread', 'milk', 'butter'])
```

如果你调用 shoppingList，你将得到类似这样的输出：

```
0 eggs
1 bread
2 milk
3 butter
```

这就是为什么我们说 DataFrame 中的列是 Series，因为它们具有相同的结构。Series 是一维结构，你可以通过索引访问它们的数据。Series 的索引可以自定义，这样你就不必使用数字来访问它们。

# 在 Series 中标记索引

所以，如果我们需要记录你一天做了多少个俯卧撑，我们可以用以下两种方式之一来呈现。

我们可以编写以下代码：

```
pushups = pd.Series([200, 100, 20, 50, 12, 20, 34])
```

这将给我们一个像这样的 Series：

```
0 200
1 100
2 20
3 50
4 12
5 20
6 34
```

所以，如果你想知道周三做了多少个俯卧撑，你会输入：pushups[2]。如果你能直接通过星期几的名称而不是一个可能任意的数字来访问数据，岂不是更好？事实证明你可以在 pandas 中做到这一点。方法如下：

```
pushups = [200, 100, 20, 50, 12, 20, 34]
```

```
#首先，构建一个数组/列表。
```

```
pushups = pd.Series(pushups, index=['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'])
```

```
#然后，你传递带有索引标签的数组索引参数
```

Series 的输出将如下所示：

```
Monday 200
Tuesday 100
Wednesday 20
Thursday 50
Friday 12
Saturday 20
Sunday 34
```

要找出周三做了多少个俯卧撑，你将输入：pushups['Wednesday']。

你仍然可以使用索引号访问数据。如果你想访问周三，你仍然可以使用 pushups[2]。

# 将元组和字典转换为 Series

在 pandas 中，你也可以将元组转换为 Series。所以，如果你有一个像这样的元组：

```
tups = ('Mind Freeze', 2020, 'May', '15')
```

要将其转换为 Series，你将使用以下语法：

```
s = pd.Series(tups)
```

print(s) 函数将给你这个输出：

```
0 Mind Freeze
1 2020
2 May
3 15
```

你也可以将字典转换为 Series。所以假设你有一个像这样的字典：

```
dict = {'Album' : 'Fires Within Fires', 'Artist' : 'Neurosis', 'Tracks' : 5, 'Year' : 2020, 'Rating': 85 }
```

```
#下面进行转换
```

```
Ds = pd.Series(dict)
```

你可以通过这种方式检索特定元素：

```
Ds[['Album', 'Artist']]
```

你的输出将是：

```
Album  Fires Within Fires
Artist  Neurosis
```

# 在 DataFrame 中访问数据

DataFrame 是二维的，不同于 Series。这意味着有两种方式可以访问它们的数据。它们可以使用行索引或列索引来访问数据。早些时候，我们在《南方公园》角色示例中说明了如何使用列索引访问 DataFrame 中的数据。你可以使用以下语法访问 DataFrame 中的数据行。

```
df.ix[0]
```

这将给我们以下输出，使用我们的《南方公园》示例：

```
Name  Eric Cartman
Age 10
Sex male
```

这样，我们就访问了 Cartman 的个人资料。
如你所见，我们所有的行仍然是数字。如果我们想更改它们，我们将使用以下语法：

```
df.index = ['first one', 'second one', 'third one', 'fourth one']
```

我们的《南方公园》DataFrame 的输出将如下所示：

| | Name | Age | Sex |
|---|---|---|---|
| first one | Eric Cartman | 10 | male |
| second one | Stan Marsh | 10 | male |
| third one | Kyle Broflovski | 10 | male |
| fourth one | Kenny McCormick | 10 | male |

如你所见，我们表格的行列没有名称，并且是空的。我们可以用以下语法来修复它。

```
df = df.set_index(['Order'])
```

输出将是：

| Order | Name | Age | Sex |
|---|---|---|---|
| first one | Eric Cartman | 10 | male |
| second one | Stan Marsh | 10 | male |
| third one | Kyle Broflovski | 10 | male |
| fourth one | Kenny McCormick | 10 | male |

现在，索引行有一个列属性，因此我们可以访问其内容。像这样：

```
df.ix[:, 'Order']
```

如果你想访问表格中的特定值，你必须使用以下语法：

```
df.ix[row, column]
```

这是一个例子：

```
df.ix['third one', 'Name']
```

输出：Kyle Broflovski

# 删除列

假设你有一个 DataFrame 中的数据，并且你发现其中一些数据与你的兴趣无关。你可以通过以下方式删除该列：

```
del df['Sex']
```

它将返回一个没有性别列的表格。

| Order | Name | Age |
|---|---|---|
| first one | Eric Cartman | 10 |
| second one | Stan Marsh | 10 |
| third one | Kyle Broflovski | 10 |
| fourth one | Kenny McCormick | 10 |

`df.drop('age', axis=1)` 将返回：

| 序号 | 姓名 |
| --- | --- |
| 第一个 | Eric Cartman |
| 第二个 | Stan Marsh |
| 第三个 | Kyle Broflovlski |
| 第四个 | Kenny McCormick |

# 如何在 Pandas 中读写数据

你可以使用 pandas 的 `read` 函数从多种格式读取数据——Excel、SQL、JSON、HTML、gbq、CSV 等。为每种文件格式添加 `read` 关键字前缀，如下所示：

```
computerUsage= pd.read_csv('data/computerUsage.csv')
```

`read` 方法后跟一个下划线，然后输入要读取的文件格式。这次，文件格式是 CSV。括号内是计算机上保存文件的目录路径，以便 pandas 可以访问它。

当你调用 DataFrame，输入其名称并按回车键时，将显示数据的前五行和后五行。

注意：本章末尾提供了此表格的一个版本，你可以用它来跟随操作。该版本在后面会被广泛使用，因此现在是否参与是可选的。

| | From | To | Code | Hearthstone | Passive | Reading |
|---|---|---|---|---|---|---|
| 1 | 1/1/2019 | 1/6/2019 | 0.09 h | 20.60 h | 2.13 h | 9.88 h |
| 2 | 1/7/2019 | 1/13/2019 | 0.00 h | 42.71 h | 1.60 h | 11.05 h |
| 3 | 1/14/2019 | 1/20/2019 | 0.09 h | 14.95 h | 0.00 h | 21.78 h |
| 4 | 1/21/2019 | 1/27/2019 | 0.00 h | 12.61 h | 0.09 h | 22.91 h |
| 5 | 1/28/2019 | 2/3/2019 | 0.00 h | 26.97 h | 5.83 h | 22.91 h |
| 26 | 7/1/2019 | 7/7/2019 | 11.44 h | 0.70 h | 9.64 h | 1.51 h |
| 27 | 7/8/2019 | 7/14/2019 | 11.80 h | 4.87 h | 3.74 h | 7.32 h |
| 28 | 7/15/2019 | 7/21/2019 | 0.74 h | 4.09 h | 4.15 h | 17.29 h |
| 29 | 7/22/2019 | 7/28/2019 | 4.37 h | 2.52 h | 8.77 h | 24.42 h |
| 30 | 7/29/2019 | 7/31/2019 | 5.01 h | 1.07 h | 3.89 h | 12.18 h |

[32 行 x 6 列]

以上是一个示例，显示了单个用户跨越数周的计算机使用情况 CSV 数据。我们看到了前五条和后五条记录。在底部，pandas 给出了 DataFrame 的维度。

如果你想访问 DataFrame 的前几行特定数量的数据，可以这样做：

```
computerUsage.head(10)
```

**注意：`head` 是用于从前面提取行的方法，`tail` 是用于获取最后行的方法。因此 `computerUsage.tail(10)` 将返回 DataFrame 的最后十行。**

`head` 提取前十行，因此你的输出将是：

| | From | To | Code | Hearthstone | Passive | Reading |
|---|---|---|---|---|---|---|
| 0 | 1/1/2019 | 1/6/2019 | 0.09 h | 20.60 h | 2.13 h | 9.88 h |
| 1 | 1/7/2019 | 1/13/2019 | 0.00 h | 42.71 h | 1.60 h | 11.05 h |
| 2 | 1/14/2019 | 1/20/2019 | 0.09 h | 14.95 h | 0.00 h | 21.78 h |
| 3 | 1/21/2019 | 1/27/2019 | 0.00 h | 12.61 h | 0.09 h | 22.91 h |
| 4 | 1/28/2019 | 2/3/2019 | 0.00 h | 26.97 h | 5.83 h | 22.91 h |
| 6 | 2/4/2019 | 2/10/2019 | 0.22 h | 33.45 h | 3.49 h | 10.72 h |
| 7 | 2/11/2019 | 2/17/2019 | 0.01 h | 39.99 h | 9.52 h | 7.54 h |
| 8 | 2/18/2019 | 2/24/2019 | 0.00 h | 43.20 h | 10.99 h | 5.54 h |
| 9 | 2/25/2019 | 3/3/2019 | 0.00 h | 10.63 h | 19.78 h | 6.71 h |

[ 10 行 x 6 列]

当你获取数据时，对数据有一个基本的概览总是好的。上述描述的方法对此很有帮助。下面是一个说明：

```
In [14]: import pandas as pd
        computerUsage = pd.read_csv("Weekly stats.csv")

In [15]: computerUsage.describe()
Out[15]:
         Code  Hearthstone  Passive  Reading
count  31.000000    31.000000  31.000000  31.000000
mean    6.301290    15.243226   9.817419   7.304839
std     6.462773    12.913442   5.757428   7.007145
min     0.000000     0.000000   0.000000   0.000000
25%     0.090000     5.005000   4.990000   1.220000
50%     4.600000    12.610000   9.760000   6.340000
75%    11.620000    20.825000  13.145000  10.755000
max    19.300000    43.200000  23.820000  24.420000
```

数据必须经过清理，以便表格中的 'h' 值不会将数值转换为字符串。CSV 文件被复制到正在运行的 Jupyter 目录中，这就是为什么目录（这部分 “(“Weekly stats.csv”)”）只包含文件名。

# 深入了解数据

我们可以通过使用以下命令来了解更多关于我们拥有的数据类型：

```
computerUsage.dtypes
```

输出将是：

From object

To object

Code float64

Hearthstone float64

Passive float64

Reading float64

dtype: object

注意：我们不需要使用括号来调用此函数，因为 `dtypes` 是 DataFrame 的一个属性。

结果告诉我们没有整数，只有浮点数和字符串。字符串在输出中被称为对象。如果 DataFrame 有整数，它们会像这样表示：int64。

要获取数据的技术摘要，请使用以下方法：

```
computerUsage.info()
```

输出将是：

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 31 entries, 0 to 30
Data columns (total 6 columns):
 #   Column  Non-Null Count  Dtype  
---  ------  --------------  -----  
 0   Column  31 non-null     object 
 1   Column  31 non-null     float64
 2   Column  31 non-null     float64
 3   Column  31 non-null     float64
 4   Column  31 non-null     float64
 5   Column  31 non-null     float64
dtypes: float64(5), object(1)
memory usage: 1.6+ KB
```

```
0  From       31 non-null   object
1  To         31 non-null   object
2  Code       31 non-null   float64
3  Hearthstone  31 non-null   float64
4  Passive    31 non-null   float64
5  Reading    31 non-null   float64
dtypes: float64(4), object(2)
memory usage: 1.6+ KB
```

上述方法首先告诉我们这是一个 DataFrame。它还告诉我们 DataFrame 中有多少条记录，并给出了列的名称。这些现在索引在最左侧。然后，它告诉我们最右侧列中每一行包含的数据类型。接着，它告诉我们这些数据类型的数据实例按行出现的数量。在底部，我们有数据占用的内存量。

# 将 DataFrame 写入文件

在项目工作中，你的同事可能希望你以特定格式发送文件。要读取任何包含数据的文件，你使用 `read` 方法。要将该数据转换为所需格式，我们使用 `to_` 方法。

这是一个示例：

```
computerUsage.to_excel('computerUsage.xlsx', sheet_name='computer usage', index=False)
```

如果你遵循上述语法，DataFrame 上的数据将存储为 Excel 文件。因为我们不需要记录索引，所以我们设置了 “False”。如果我们这样做，索引值将作为 Excel 中数据的一部分保存。让我们看看：

文件以 “xlsx” 扩展名存储在目录中。

打开后，你可以看到它包含所有数据：

![](img/01776f26893537d43e1f1a0d3d3fa012_137_0.png)

它可能看起来很奇怪，但数据仍然可以访问和使用。要读取，你只需要输入：

```
comp = pd.read_excel('computerUsage.xlsx', sheet_name='computer usage')

comp.head()
```

我们这里使用的数据在本章末尾作为表 A 提供。你可以按照那里的说明开始跟随操作。这样做很重要。

如你所见，输出与我们开头显示的前五行类似，只是缺少了 “h”（小时）：

| | From | To | Code | Hearthstone | Passive | Reading |
|---|---|---|---|---|---|---|
| 0 | 1/1/2019 | 1/6/2019 | 0.09 | 20.60 | 2.13 | 9.88 |
| 1 | 1/7/2019 | 1/13/2019 | 0.00 | 42.71 | 1.60 | 11.05 |
| 2 | 1/14/2019 | 1/20/2019 | 0.09 | 14.95 | 0.00 | 21.78 |
| 3 | 1/21/2019 | 1/27/2019 | 0.00 | 12.61 | 0.09 | 22.91 |
| 4 | 1/28/2019 | 2/3/2019 | 0.00 | 26.97 | 5.83 | 22.91 |

我们之前已经看到如何访问 DataFrame 中的特定数据，但我们使用的数据是从另一种格式转换而来的，这使得它的显示方式不同。例如，列变成了行索引。让我们看看当我们对这些数据尝试同样的操作时会发生什么。

我们将使用以下代码访问前五个 Hearthstone 和 Code 条目，以查看学生在课程的前五周是编码更多还是玩电子游戏：

```
firstweek = comp[['Code','Hearthstone']]
firstweek.head()
```

输出是：

| | Code | Hearthstone |
|---|---|---|
| 0 | 0.09 | 20.60 |
| 1 | 0.00 | 42.71 |
| 2 | 0.09 | 14.95 |
| 3 | 0.00 | 12.61 |
| 4 | 0.00 | 26.97 |

如果你想查看数据的最后五条记录，可以输入：

```
firstweek.tail()
```

如我们所见，这位学生在前五周里花了大量时间玩游戏，而不是编程。请注意，两列数据仍然保持与顶部相同的位置。要获取DataFrame的维度，你需要输入以下代码：

```
comp[['Hearthstone','Code']].shape
```

你的输出将是：

```
(31, 2)
```

这告诉你提取的数据中有多少列和多少行。它显示有三十一行和两列。根据你正在处理的项目需求，你可能想要筛选符合特定条件的数据。你可能想统计学生玩《炉石传说》超过三十周的时间，并将其与其他活动的时间进行比较。下面的例子就是做这个的：

```
comp = pd.read_excel('computerUsage.xlsx', sheet_name='computer usage')
hearthstone_hours = comp[comp["Hearthstone"] > 30]
hearthstone_hours.head()
```

在方括号中，我们提取了`Hearthstone`列，这给我们提供了一组数字。然后，我们使用条件运算符（>）来测试每个数字是否大于三十。如果是，我们就会提取满足该条件的行。这给我们提供了下面的表格。

```
In [34]: comp = pd.read_excel('computerUsage.xlsx', sheet_name='computer usage')
hearthstone_hours = comp[comp['Hearthstone'] > 30]
hearthstone_hours.head()
```

Out[34]:
| | From | To | Code | Hearthstone | Passive | Reading |
|---|---|---|---|---|---|---|
| 1 | 1/7/2019 | 1/13/2019 | 0.00 | 42.71 | 1.60 | 11.05 |
| 5 | 2/4/2019 | 2/10/2019 | 0.22 | 33.45 | 3.49 | 10.72 |
| 6 | 2/11/2019 | 2/17/2019 | 0.01 | 39.99 | 9.52 | 7.54 |
| 7 | 2/18/2019 | 2/24/2019 | 0.00 | 43.20 | 10.99 | 5.54 |
| 19 | 5/13/2019 | 5/19/2019 | 6.91 | 33.38 | 9.54 | 6.34 |

如我们所见，每当学生玩游戏很多时，他们就很难跟上其他活动，也许阅读除外。

假设你想找出在这段时间里，学生编程是否超过了某个特定小时数。你可以使用以下代码来检查每一行是否满足该条件。

```
comp = pd.read_excel('computerUsage.xlsx', sheet_name='computer usage')

comp["Code"] > 3.00
```

该代码将检查是否有某一周学生编程超过三小时。它返回一个Series，而不是DataFrame，如下所示：

```
0 False
1 False
2 False
3 False
4 False
5 False
6 False
7 False
8 False
9 False
10 False
11 False
12 False
13 True
14 True
15 True
16 True
17 True
18 True
19 True
20 True
21 True
22 True
23 True
24 True
25 True
26 True
27 True
28 False
29 True
30 True
Name: Code, dtype: bool
```

在现实场景中，返回的Series可能有成千上万行或数百行。手动逐一计数是不切实际的。如果我们想显示有多少条记录满足我们的条件，我们可以使用以下代码：

```
import pandas as pd

computerUsage = pd.read_excel('op.xlsx')

code_hours = computerUsage[computerUsage['Code'] > 3.00]
```

```
code_hours.shape
```

输出将是：(17, 6)

输出告诉我们，有十七周学生编程时间超过三小时。我们可以尝试使用所有Python条件运算符（如下所示）来执行相同的操作。它们允许我们编写代码来筛选数据，寻找比我们自己能做的更复杂的特征。即使数据文件有数千行长，我们的代码检索所需信息仍然需要时间。

| 运算符 | 功能 |
| --- | --- |
| == | 等于 |
| != | 不等于 |
| < | 小于 |
| > | 大于 |
| >= | 大于或等于 |
| <= | 小于或等于 |

为了说明这一点，我们获取了跨越三年多的计算机使用数据，追踪不同类型的活动。以下是数据的前五行和最后十行。

注意：你无法访问此数据，但你可以尝试使用本章末尾提供的数据，以你自己的方式跟随操作。

| From | To | Active | Energy | Code | Hearthstone | Noise/Admin/Random | Passive | Production | Reading | Work |
|---|---|---|---|---|---|---|---|---|---|---|
| 7/24/2017 | 7/24/2017 | 1.92 | 0.00 | 0.00 | 0.00 | 0.00 | 0.97 | 0.00 | 0.96 | |
| 7/25/2017 | 7/25/2017 | 6.84 | 1.83 | 0.25 | 0.71 | 0.00 | 4.02 | 0.02 | 0.92 | |
| 7/26/2017 | 7/26/2017 | 7.68 | 0.94 | 0.00 | 0.07 | 0.00 | 2.83 | 0.58 | 0.04 | |
| 7/27/2017 | 7/27/2017 | 6.55 | 0.00 | 0.00 | 0.00 | 0.00 | 1.25 | 0.00 | 0.60 | |
| 12/11/2020 | 12/11/2020 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | |
| 12/12/2020 | 12/12/2020 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | |
| 12/13/2020 | 12/13/2020 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | |
| 12/14/2020 | 12/14/2020 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | |
| 12/15/2020 | 12/15/2020 | 0.10 | 0.00 | 0.00 | 0.00 | 0.00 | 0.02 | 0.00 | 0.00 | |

在最后五天，我们看到没有任何活动。让我们使用之前的代码来统计用户每天阅读超过一小时的天数，并看看代码完成任务需要多长时间。

```
In [32]: Usage = pd.read_excel('UsageOverYrs.xlsx')
read_hours = Usage[Usage['Reading'] > 1.00]
%timeit read_hours.shape
read_hours.shape

1.97 µs ± 75.6 ns per loop (mean ± std. dev. of 7 runs, 1000000 loops each)

Out[32]: (225, 10)
```

代码告诉我们，在所有时间里，用户有225天阅读超过一小时。看看代码完成任务花了多长时间。你无法想象我们能像用Python那样快地获取这些信息。有趣的是，Python甚至可以用更大数据集和更复杂逻辑来完成此操作。你还可以考虑到这段代码是在一台慢得多的机器上运行的。

假设你想找出学生在阅读三小时或以上的日子里有多少精力。你将使用以下代码来找出。此代码将列数据与符合我们条件的行进行匹配。例如，如果这是一个大学生数据集，我们想要二十岁学生的姓名，我们会使用这样的代码。

```
students_20 = students.loc[students["Age"] == 20, "Name"]
```

所以，在我们的阅读示例中，代码将是这样的：

```
read_hours = Usage.loc[Usage['Reading'] > 3.00 ,'Active Energy']
```

数据的输出是五十三，向我们展示了DataFrame中有五十三行。

以下是数据的前五个结果：

```
427 6.268611
428 4.928056
429 5.991111
433 5.494167
436 4.469167

Name: Active Energy, dtype: float64
```

目前的数据表明，学生至少需要4.5小时的活跃精力才能阅读超过三小时。

# 选择数据

在某些情况下，你想从A点到B点选择数据，无论是列还是行数据。我们多年的数据包含超过1200天。我们可能对第500到600天之间的第2到4列感兴趣。

以下是相关代码：

```
five_six = Usage.iloc[500:601, 2:5]

five_six
```

以下是该部分的前五行和最后五行，仅显示我们想要的三列。

```
Active Energy Code Hearthstone

500 2.167500 0.0 0.0

501 0.731944 0.0 0.0

502 4.881667 0.0 0.0

503 0.155556 0.0 0.0

504 0.000000 0.0 0.0
```

```
Active Energy Code Hearthstone

596 10.151389 1.642222 1.481944

597 6.120278 0.640556 0.412222

598 8.585556 1.075278 1.415833

599 6.008333 1.128333 0.000000

600 5.645556 0.218611 0.000000
```

当你查看这两个选择的语法时，你会注意到方括号前的`loc`/`iloc`运算符。这些是必需的。仅使用方括号无法使用我们的表达式选择数据子集。在两个示例中，逗号之前，我们选择了想要的行，在逗号之后的部分，我们选择了想要的列。`loc`运算符最适合在你将使用条件表达式的场景中使用，就像我们的阅读小时示例一样。我们用来选择第500到600天之间的`iloc`运算符没有使用任何条件运算符。相反，我们只是使用了数字。以及冒号来选择我们感兴趣的数据部分。两者总是位于方括号之前。

它们还有另一个功能。如果我们愿意，它们可以为选定的数据赋值。以上面我们选择的那一百天为例。如果我们想将数字十赋值给代码列的前十个元素，我们会编写以下代码。

```
Usage.iloc[0:10, 3] = 10

Usage.head()
```

注意：将代码赋值给变量将不起作用。

这段代码前五行的输出如下：

| | From | To | Active Energy | Code | Hearthstone | Noise/Admin/Random | Passive | Production | Reading | Work |
|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 7/24/2017 | 7/24/2017 | 1.924444 | 10 | 0 | 0 | 0 | 0.965556 | 0 | 0.960556 |
| 1 | 7/25/2017 | 7/25/2017 | 6.836111 | 10 | 0.248889 | 0.707222 | 0 | 4.024722 | 0.016389 | 0.921111 |
| 2 | 7/26/2017 | 7/26/2017 | 7.682222 | 10 | 0 | 0.068333 | 0 | 2.834167 | 0.578056 | 0.040556 |
| 3 | 7/27/2017 | 7/27/2017 | 6.554444 | 10 | 0 | 0.003333 | 0 | 1.247778 | 0 | 0.603889 |
| 4 | 7/28/2017 | 7/28/2017 | 3.916111 | 10 | 0 | 0 | 0 | 0.053889 | 0 | 0.041111 |

突然间，这位学生在前十天里每天编码了十个小时。

早些时候，我们研究了方括号如何与条件运算符结合使用，从表格中筛选出特定类型的数据。`isin()` 方法的工作方式相同，但它在允许你执行的操作上更为复杂。例如，你可能对学生没有阅读或阅读了一小时的行感兴趣。为此，你需要使用以下代码。

```
reading_01 = Usage[Usage["Reading"].isin([0, 1.0])]
```

前五行的输出如下：

| From | To | Active Energy | Code | Hearthstone | Noise/Admin/Random | Passive Production | Reading | Work |
|---|---|---|---|---|---|---|---|---|
| 7/24/2017 | 7/24/2017 | 1.924444444 | 10 | 0 | 0 | 0 | 0.9655555556 | 0.9605555556 |
| 7/27/2017 | 7/27/2017 | 6.554444444 | 10 | 0 | 0.003333333333 | 0 | 1.247777778 | 0.6038888889 |
| 7/28/2017 | 7/28/2017 | 3.916111111 | 10 | 0 | 0 | 0 | 0.05388888889 | 0.04111111111 |
| 7/30/2017 | 7/30/2017 | 6.076666667 | 10 | 0 | 0 | 0 | 2.275833333 | 1.373055556 |
| 8/2/2017 | 8/2/2017 | 0 | 10 | 0 | 0 | 0 | 0 | 0.001666666667 |

你可以从左侧的日期列看出，日期并非按时间顺序排列。该函数只检索了学生没有阅读或阅读了一小时的日期。在我们前五个日期中，它只显示了他没有阅读的日期。

`isin()` 等同于以下代码：

```
reading_01 = Usage[(Usage["Reading"] == 0) | (Usage["Reading"] == 1.0)]
```

当你像这样链接多个条件语句时，每个条件都必须放在括号内。此外，pandas 不接受 `or`/`and` 运算符，要使用它们，你需要使用 `|` 表示或，使用 `&` 表示与。

# 创建图表

将所有这些计算机使用数据以图形或图表的形式展示出来会很好，这样我们可以获取更多见解。pandas 可以与 Matplotlib 协作完成此任务。我们将在本节讨论你可以执行此操作的方法。在开始使用之前，我们需要一起导入 pandas 和 Matplotlib。

```
import pandas as pd
import matplotlib.pyplot as plt
```

如果我们正在研究游戏是否对学生生产力有任何影响，专注于我们数据中的三个项目可能会对我们有帮助：炉石传说、阅读和编码。现在，我们将在本节中处理的数据已被编辑成如下所示：

提示：要使你的数据看起来像这样，请在电子表格程序（如 Google Sheets 或 Excel）中进行编辑，你无法访问此数据，但可以使用提供的数据进行练习。本章末尾的表 A 将是一个不错的选择。

| Days | Code | Hearthstone | Reading |
|---|---|---|---|
| 7/24/2017 | 0 | 0 | 0 |
| 7/25/2017 | 1.83 | 0.25 | 0.02 |
| 7/26/2017 | 0.94 | 0 | 0.58 |
| 7/27/2017 | 0 | 0 | 0 |
| 7/28/2017 | 0.01 | 0 | 0 |

我们需要使用 `set_index` 将第一列转换为索引，否则在绘制数据时，x 轴上将不会显示时间，如下所示。

![](img/01776f26893537d43e1f1a0d3d3fa012_152_0.png)

我们得到的只是数字，而不是日期。

我们像这样转换日期列：

```
Usage = pd.read_excel('UsageOverYrs.xlsx')
dataUsage = Usage.set_index('Days')
dataUsage.head()
```

我们首先提取数据，然后转换它并显示结果，以查看是否成功。现在数据已将日期作为索引。

要快速绘制数据，我们只需输入：

dataUsage.plot()

我们得到以下图表：

```
In [13]: Usage = pd.read_excel('UsageOverYrs.xlsx')
dataUsage = Usage.set_index('Days')
dataUsage.plot()

Out[13]: <AxesSubplot:xlabel='Days'>
```

![](img/01776f26893537d43e1f1a0d3d3fa012_153_0.png)

如果你想绘制表格中的一列，可以使用以下语法。

dataUsage['Code'].plot()

这将给你以下结果：

![](img/01776f26893537d43e1f1a0d3d3fa012_154_0.png)

这是我们将之前学到的选择方法与 `plot()` 方法相结合的结果。

你想使用散点图来比较表格中的两列。以阅读和炉石传说为例。你将使用以下代码：

```
dataUsage.plot.scatter(x="Reading",
y= "Hearthstone",
alpha=0.5)
```

我们可以从许多可用的图表类型中进行选择。在上面的例子中，我们使用了散点图。还有面积图、条形图、水平条形图、箱线图、密度图、直方图、核密度估计图和饼图。在某些情况下，你可能需要进行一些调整来呈现某些数据。例如，如果我想以饼图显示使用数据，我需要计算给定时间内每项活动的总小时数，并像这样绘制它：

```
df = pd.DataFrame({'hours': [603.41, 995.68 , 594.07]},
index=['Code', 'Hearthstone', 'Reading'])
plot = df.plot.pie(y='hours', figsize=(5, 5), autopct='%1.1f%%')
```

结果如下：

![](img/01776f26893537d43e1f1a0d3d3fa012_155_0.png)

如折线图所示，我们可以看到游戏占据了最多的时间，而阅读和编码占据了几乎相等的时间。

我们可能希望查看单独图表上的数据，以从时间线中获得更多见解。我们使用子图来实现，如下所示：

```
Usage = pd.read_excel('UsageOverYrs.xlsx')
dataUsage = Usage.set_index('Days')
area = dataUsage.plot.area(figsize=(12, 4), subplots=True)
```

![](img/01776f26893537d43e1f1a0d3d3fa012_156_0.png)

所有这些任务都由 Matplotlib 实现，它是一个 Python 库，允许我们可视化和自定义数据。这意味着你可以在 Matplotlib 中执行的任何操作，都可以与 pandas 一起完成。

# 创建新列

我们可以从现有列创建新列。例如，我们可能决定创建一个“高效”列，该列结合了编码和阅读列的值，因为这两者都可以被视为高效活动。我们将使用以下代码。

```
Usage = pd.read_excel('UsageOverYrs.xlsx')
dataUsage = Usage.set_index('Days')
dataUsage["Productive"] = dataUsage["Reading"] + dataUsage["Code"]
dataUsage.head(10)
```

第三行是神奇之处。我们首先在左侧的方括号中为新列命名，然后在赋值运算符后将右侧两列的值赋给它。代码将位于代码列和阅读列之间，将每一行相加。如果我们使用乘法运算符，它会将值相乘。每个值的总和被添加到新的“高效”列中。

**注意：请使用表 A 的数据进行此练习。**

以下是此代码的输出：

| Code | Hearthstone | Reading | Productive |
| :--- | :--- | :--- | :--- |
| 0 | 0 | 0 | 0 |
| 1.831389 | 0.248889 | 0.016389 | 1.847778 |
| 0.942778 | 0 | 0.578056 | 1.520833 |
| 0 | 0 | 0 | 0 |
| 0.012778 | 0 | 0 | 0.012778 |
| 0.091389 | 0 | 0.034167 | 0.125556 |
| 0.904722 | 0 | 0 | 0.904722 |
| 3.3375 | 0 | 0.0125 | 3.35 |
| 0.140556 | 0 | 0.080278 | 0.220833 |
| 0 | 0 | 0 | 0 |

我们还可以创建一个新列，该列的值是另一列值的乘积。创建一个将“Reading”列的值加倍的列，操作起来非常简单：

```
dataUsage["Doubled Reading"] = dataUsage["Reading"] * 2
```

输出结果为：

| Code | Hearthstone | Reading | Doubled Reading |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 1.831389 | 0.248889 | 0.016389 | 0.032778 |
| 0.942778 | 0 | 0.578056 | 1.156111 |
| 0 | 0 | 0 | 0 |
| 0.012778 | 0 | 0 | 0 |

你可以使用其他数值和逻辑运算符来处理数据，并将这些计算的结果保存到另一列中。

我们还可以重命名列名。下面是一个示例：

```
computerUsageNew = dataUsage.rename(
    columns={"Code": "Programming",
             "Hearthstone": "Gaming",
             "Reading": "Books/Research"})
computerUsageNew.head()
```

| Programming | Gaming | Books/Research |
| :--- | :--- | :--- |
| 0 | 0 | 0 |
| 1.831389 | 0.248889 | 0.016389 |
| 0.942778 | 0 | 0.578056 |
| 0 | 0 | 0 |
| 0.012778 | 0 | 0 |

如你所见，这个DataFrame中的列名更有意义了。如果有人不知道“Hearthstone”是什么，他们就不会明白该列衡量的是什么，而“Code”也是一个模糊的标签。

你也可以用其他方式操作列名，比如将它们全部改为大写或小写。像这样：

```
computerUsageNew = dataUsage.rename(
    columns={"Code": "Programming",
             "Hearthstone": "Gaming",
             "Reading": "Books/Research"})

columnsUp = computerUsageNew.rename(columns=str.upper)
```

这将给我们大写的列名。当然，你也可以手动输入大写标签。在处理很多列的情况下，手动操作可能更耗时。因此，像这样的函数有助于简化操作。

| PROGRAMMING | GAMING | BOOKS/RESEARCH |
|---|---|---|
| 0 | 0 | 0 |
| 1.831389 | 0.248889 | 0.016389 |
| 0.942778 | 0 | 0.578056 |
| 0 | 0 | 0 |
| 0.012778 | 0 | 0 |

# 添加和删除列

如果你把DataFrame看作一个字典，那么添加和删除列对你来说会很自然，因为语法是相同的。

以我们的计算机使用情况DataFrame（精简版）为例。我们可能想添加一个“Away”列，用于追踪学生何时在睡觉或忙于其他活动。我们可以通过从一天的小时数中减去所有其他列的值来获得“Away”数据。这不是一个完美的衡量标准，但它会给我们一个合理的估计。我们的代码将如下所示：

```
dataUsage['Away'] = 24 - dataUsage['Code'] + dataUsage['Reading'] + dataUsage['Hearthstone']
```

以下是该代码的前十行：

| Code | Hearthstone | Reading | Away |
|---|---|---|---|
| 0 | 0 | 0 | 24 |
| 1.831389 | 0.248889 | 0.016389 | 22.43389 |
| 0.942778 | 0 | 0.578056 | 23.63528 |
| 0 | 0 | 0 | 24 |
| 0.012778 | 0 | 0 | 23.98722 |
| 0.091389 | 0 | 0.034167 | 23.94278 |
| 0.904722 | 0 | 0 | 23.09528 |
| 3.3375 | 0 | 0.0125 | 20.675 |
| 0.140556 | 0 | 0.080278 | 23.93972 |
| 0 | 0 | 0 | 24 |

当我们添加一个新列时，必须填充它。这向我们展示了如何做到这一点。

因此，当我给一个列赋予一个标量值（如下所示）时，该值将填充整个列：

```
usage['Away'] = 'Unreliable'
```

输出结果将是：

| Code | Hearthstone | Reading | Away |
|---|---|---|---|
| 0 | 0 | 0 | Unreliable |
| 1.831389 | 0.248889 | 0.016389 | Unreliable |
| 0.942778 | 0 | 0.578056 | Unreliable |
| 0 | 0 | 0 | Unreliable |
| 0.012778 | 0 | 0 | Unreliable |

你可以像使用字典一样使用 `del` 或 `pop` 来删除列。例如：

```
del dataUsage['Away']
```

或者

```
reverseChange = dataUsage.pop('Away')
```

两者都会给你一个没有“Away”列的表格。

# 进行统计

在本节中，我们将讨论如何使用pandas进行一些简单的统计。之前，我展示了如何使用 `describe` 方法获取DataFrame统计信息的概要。我们将向你展示如何对数据进行其他计算。

如果你想找到特定列的平均值，可以这样做：

```
dataUsage['Reading'].mean()
```

输出结果为：0.4786995254722894

你可能想找到“Code”和“Reading”列的中位数。操作方法如下：

```
dataUsage[['Code', 'Reading']].median()
```

我们数据样本的输出是：

```
Code    0.0
Reading 0.0
dtype: float64
```

仔细观察，你会发现返回的是一个DataFrame。

你可以对你感兴趣的列使用 `describe`，像这样：

```
dataUsage[['Code', 'Reading', 'Hearthstone']].describe()
```

我们数据的输出是：

| | Code | Reading | Hearthstone |
|---|---|---|---|
| count | 1241 | 1241 | 1241 |
| mean | 0.486232 | 0.4787 | 0.80232 |
| std | 0.962752 | 0.960654 | 1.597422 |
| min | 0 | 0 | 0 |
| 25% | 0 | 0 | 0 |
| 50% | 0 | 0 | 0 |
| 75% | 0.475 | 0.462222 | 1.015278 |
| max | 6.713611 | 5.389722 | 11.208333 |

在某些情况下，你可能不想使用 `describe` 方法。你可能想定义你想要从每列获取的信息。你可以为此使用 `agg` 方法。以下是 `agg` 方法的实际应用：

```
dataUsage.agg({'Hearthstone': ['min', 'max', 'skew'],
'Reading': ['min', 'max', 'mean']})
```

这是计算的输出：

| | Hearthstone | Reading |
|---|---|---|
| max | 11.208333 | 5.3897223 |
| mean | NaN | 0.478700 |
| min | 0.0000002 | 0.000000 |
| skew | 2.637625 | NaN |

在接下来的例子中，我们将查看2019年的计算机使用数据。要参与练习，请使用本章末尾资源部分中的表B。数据是按周而不是按天统计的。

它看起来像这样：

注意：表B的“Month”列是数字而不是字符串。这是有意为之，我们试图说明一些问题。

| Code | Hearthstone | Reading | Month |
|---|---|---|---|
| 0 | 20.6 | 9.88 | Jan |
| 0 | 42.71 | 11.05 | Jan |
| 0.09 | 14.95 | 21.78 | Jan |
| 0 | 12.61 | 22.91 | Jan |
| 0 | 26.97 | 4.81 | Jan |
| 0.22 | 33.45 | 10.72 | Feb |
| 0.01 | 39.99 | 7.54 | Feb |
| 0 | 43.2 | 5.54 | Feb |
| 0 | 10.63 | 6.71 | Feb |

我们的行涵盖了53周而不是52周，以完全覆盖2019年1月1日至12月31日之间的日期。因此，表中的最后一周开始于2020年。

面对这样的DataFrame，我们可能想按月查找所有这些活动的平均值。这就是 `groupby` 方法的用武之地。

下面是一个例子：

```
weeklyData = pd.read_excel('weekly.xlsx')

weeklyData.groupby('Month').mean()
```

我们的输出将是：

| Month | Code | Hearthstone | Reading |
|---|---|---|---|
| Apr | 11.24939 | 15.76844 | 0.672833 |
| Aug | 6.303056 | 5.132153 | 10.03028 |
| Dec | 1.502056 | 8.988222 | 5.132333 |
| Feb | 0.055833 | 31.81813 | 7.626875 |
| Jan | 0.017833 | 23.56694 | 14.08711 |
| Jul | 6.37 | 3.027556 | 13.16456 |
| Jun | 13.77431 | 6.486389 | 2.040347 |
| Mar | 4.258958 | 4.176181 | 10.61986 |
| May | 12.10278 | 23.16799 | 2.194167 |
| Nov | 0.526111 | 7.864167 | 3.972083 |
| Oct | 4.618889 | 7.696389 | 1.974028 |
| Sep | 5.839222 | 0.871 | 10.44817 |

索引没有按时间顺序呈现，但我们得到了想要的信息。它们是按字母顺序排序的。如果我们必须让DataFrame按时间顺序排序，我们可以通过使用数字来表示月份，如下所示：

| Code | Hearthstone | Reading | Month |
|---|---|---|---|
| 0 | 20.6 | 9.88 | 1 |
| 0 | 42.71 | 11.05 | 1 |
| 0.09 | 14.95 | 21.78 | 1 |
| 0 | 12.61 | 22.91 | 1 |
| 0 | 26.97 | 4.81 | 1 |
| 0.22 | 33.45 | 10.72 | 2 |
| 0.01 | 39.99 | 7.54 | 2 |
| 0 | 43.2 | 5.54 | 2 |
| 0 | 10.63 | 6.71 | 2 |

我们的结果将按时间顺序排列，如下所示：

| Month | Code | Hearthstone | Reading |
|---|---|---|---|
| 1 | 0.017833 | 23.56694 | 14.08711 |
| 2 | 0.055833 | 31.81813 | 7.626875 |
| 3 | 4.258958 | 4.176181 | 10.61986 |
| 4 | 11.24939 | 15.76844 | 0.672833 |
| 5 | 12.10278 | 23.16799 | 2.194167 |
| 6 | 13.77431 | 6.486389 | 2.040347 |
| 7 | 6.37 | 3.027556 | 13.16456 |
| 8 | 6.303056 | 5.132153 | 10.03028 |
| 9 | 5.839222 | 0.871 | 10.44817 |
| 10 | 4.618889 | 7.696389 | 1.974028 |
| 11 | 0.526111 | 7.864167 | 3.972083 |
| 12 | 1.502056 | 8.988222 | 5.132333 |

在某些情况下，你可能只想提取某一项活动的数据，而不是整个数据框。以下是实现方法：

```python
weeklyData.groupby('Month')['Reading'].mean()
```

在上面的代码中，我仅检索了阅读数据的平均值，并按月份进行分组。我使用方括号选择了特定列，同时使用圆括号对元素进行分组。

输出结果如下：

| 月份 | 阅读 |
|---|---|
| 1 | 14.08711 |
| 2 | 7.626875 |
| 3 | 10.61986 |
| 4 | 0.672833 |
| 5 | 2.194167 |
| 6 | 2.040347 |
| 7 | 13.16456 |
| 8 | 10.03028 |
| 9 | 10.44817 |
| 10 | 1.974028 |
| 11 | 3.972083 |
| 12 | 5.132333 |

我们可以按多个特征对元素进行分组。到目前为止，我们只使用了月份。我们也可以尝试按季节分组，看看是否存在需要关注的季节性差异。让我们用A代表冬季，一直到D代表秋季。这样做的原因是，我们发现当涉及字符串时，数据会按字母顺序排列。我们的数据框将如下所示：

注意：表B已经如下所示。

| 代码 | 炉石传说 | 阅读 | 月份 | 季节 |
|---|---|---|---|---|
| 0 | 20.6 | 9.88 | 1 | A-WINTER |
| 0 | 42.71 | 11.05 | 1 | A-WINTER |
| 0.09 | 14.95 | 21.78 | 1 | A-WINTER |
| 0 | 12.61 | 22.91 | 1 | A-WINTER |
| 0 | 26.97 | 4.81 | 1 | A-WINTER |
| 0.22 | 33.45 | 10.72 | 2 | A-WINTER |
| 0.01 | 39.99 | 7.54 | 2 | A-WINTER |
| 0 | 43.2 | 5.54 | 2 | A-WINTER |
| 0 | 10.63 | 6.71 | 2 | A-WINTER |

现在，让我们分别按季节和月份对阅读数据进行分组，如下所示：

```python
weeklyData.groupby(['Seasons','Month'])['Reading'].mean()
```

我们的结果应该如下所示：

| 季节 | 月份 | 阅读 |
| :--- | :--- | :--- |
| A-WINTER | 1 | 14.08711 |
| | 2 | 7.626875 |
| | 12 | 5.132333 |
| B-SPRING | 3 | 10.61986 |
| | 4 | 0.672833 |
| | 5 | 2.194167 |
| C-SUMMER | 6 | 2.040347 |
| | 7 | 13.16456 |
| | 8 | 10.03028 |
| D-AUTUMN | 9 | 10.44817 |
| | 10 | 1.974028 |
| | 11 | 3.972083 |

如果你得到的结果不同，请检查你在方括号中输入季节和月份的顺序。

要获取数据框的所有值，你需要省略用于选择的方括号。如下所示：

```python
weeklyData.groupby(['Seasons','Month']).mean()
```

输出将是：

| 季节 | 月份 | 代码 | 炉石传说 | 阅读 |
| :--- | :--- | :--- | :--- | :--- |
| A-WINTER | 1 | 0.017833 | 23.56694 | 14.08711 |
| | 2 | 0.055833 | 31.81813 | 7.626875 |
| | 12 | 1.502056 | 8.988222 | 5.132333 |
| B-SPRING | 3 | 4.258958 | 4.176181 | 10.61986 |
| | 4 | 11.24939 | 15.76844 | 0.672833 |
| | 5 | 12.10278 | 23.16799 | 2.194167 |
| C-SUMMER | 6 | 13.77431 | 6.486389 | 2.040347 |
| | 7 | 6.37 | 3.027556 | 13.16456 |
| | 8 | 6.303056 | 5.132153 | 10.03028 |
| D-AUTUMN | 9 | 5.839222 | 0.871 | 10.44817 |
| | 10 | 4.618889 | 7.696389 | 1.974028 |
| | 11 | 0.526111 | 7.864167 | 3.972083 |

计数值方法可用于按类别查找条目数量。你可能想了解所有季节是否具有相同数量的条目，或者某些季节是否比其他季节有更多的周数，这可以解释数据中的一些差异。在深入探讨之前，让我们先了解一下这个函数的作用。

我们将在阅读类别中使用它，看看会发生什么。以下是我们运行的代码：

```python
#为了清晰起见，我们必须将阅读列中的值转换为整数。
weeklyData['Reading'] = weeklyData['Reading'].astype(int)

#然后我们在该列上运行value_counts方法
weeklyData['Reading'].value_counts()
```

这是我们得到的输出：

```
0     10
1      7
7      5
9      5
10     4
11     3
6      3
3      3
15     2
5      2
2      2
14     1
12     1
22     1
17     1
4      1
21     1
24     1
Name: Reading, dtype: int64
```

这些数据告诉你左侧的值在数据中出现了多少次。因此，有十周学生没有阅读或阅读时间少于一小时。有七周他阅读了一小时或更长时间，直到最后告诉我们学生有一周花了二十四小时或更多时间阅读。

现在，让我们按季节对阅读数据进行分组，看看结果如何：

```python
#我们再次将浮点数转换为整数
weeklyData['Reading'] = weeklyData['Reading'].astype(int)

#我们在这里应用计数
results = weeklyData.groupby('Seasons')['Reading'].count()
```

记住，我们试图找出有多少周或条目属于哪个季节。我们应该在索引中得到季节，在右侧得到条目数量，正如我们的输出所示：

| 季节 | 阅读 |
| :--- | :--- |
| A-WINTER | 14 |
| B-SPRING | 13 |
| C-SUMMER | 13 |
| D-AUTUMN | 13 |

你可以想象用这种方法来找出各种特征，比如有多少人购买了特定音乐会的不同类型的门票。你可以将季节列替换为票务等级，如普通票、金票、铂金票、钻石票和VIP票。你只需要发挥创造力。

# 合并表格

在现实世界中，你可能会发现自己需要处理多个数据源，并将它们合并。我们将展示如何做到这一点。我们将引入另一个数据表，以帮助我们更好地理解学生在2019年的计算机使用情况。该表将代表每周数据，但侧重于另一组活动，这将让我们更全面地了解学生的活动。这是资源部分中的表C。

它看起来如下：

| 外出 | 随机/管理工作 | |
|---|---|---|
| 24.8 | 11.59 | 0 |
| 24.09 | 22.25 | 0.05 |
| 18.65 | 31.92 | 1.61 |
| 20.9 | 18.03 | 15.23 |
| 23 | 20.31 | 7.01 |
| 27.75 | 25.13 | 11.71 |
| 18.35 | 17.14 | 8.72 |
| 20.85 | 19.02 | 7.7 |
| 34.13 | 22.91 | 8.79 |

花在作业和其他学校相关事情上的时间，以及花在随机事情（如观看YouTube视频或回复电子邮件）上的时间，都记录在这个表中。

提醒一下，我们原始的数据如下所示：

| 代码 | 炉石传说 | 阅读 | 月份 | 季节 |
|---|---|---|---|---|
| 0 | 20.6 | 9.88 | 1 | A-WINTER |
| 0 | 42.71 | 11.05 | 1 | A-WINTER |
| 0.09 | 14.95 | 21.78 | 1 | A-WINTER |
| 0 | 12.61 | 22.91 | 1 | A-WINTER |
| 0 | 26.97 | 4.81 | 1 | A-WINTER |
| 0.22 | 33.45 | 10.72 | 2 | A-WINTER |
| 0.01 | 39.99 | 7.54 | 2 | A-WINTER |
| 0 | 43.2 | 5.54 | 2 | A-WINTER |
| 0 | 10.63 | 6.71 | 2 | A-WINTER |

现在让我们探索如何合并数据以创建一个完整的视图。

连接方法是我们可以合并这些表格的一种方式。默认情况下，它会先将第二个表添加到最后一行，但你可以选择是按行还是按列添加表格。

由于我们不会在这里显示整个数据框，我们将使用shape方法来检查新的数据框是否更大。

以下是声明表格并检查其长度的代码。

```python
table1 = pd.read_excel('weeklyR.xlsx')
table2 = pd.read_excel('weeklyT2.xlsx')
print('First DataFrame is' ,table1.shape)
print('Second DataFrame is', table2.shape)
```

输出是：

First DataFrame is (53, 5)
Second DataFrame is (53, 3)

代码正确地告诉我们它们各有五十三行，但第一个表有五列，第二个表有三列。

现在，进行连接：

```python
table1 = pd.read_excel('weeklyR.xlsx')
table2 = pd.read_excel('weeklyT2.xlsx')
newTable = pd.concat([table1, table2], axis=0)
newTable.head()
```

我们将得到以下输出：

| | 代码 | 炉石传说 | 阅读 | 月份 | 季节 | 外出 | 随机/管理工作 |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 20.598333 | 9.8775 | 1 | A-WINTER | NaN | NaN |
| 1 | 0 | 42.7075 | 11.048889 | 1 | A-WINTER | NaN | NaN |
| 2 | 0.089167 | 14.953333 | 21.784167 | 1 | A-WINTER | NaN | NaN |
| 3 | 0 | 12.609167 | 22.914167 | 1 | A-WINTER | NaN | NaN |
| 4 | 0 | 26.966389 | 4.810833 | 1 | A-WINTER | NaN | NaN |

我们可以看到新列被添加了，但它们没有值。这是因为它们的值被添加到了上一个表的最后一行之后，正如我们之前讨论的那样。

现在让我们检查新数据框的大小：

```python
newTable.shape()
```

输出显示行数是原来的两倍：

```
(106, 8)
```

第49到57行如下所示：

| | | | | | | | |
|---|---|---|---|---|---|---|---|
| 49 | 0.009722 | 7.311667 | 7.174444 | 12 | A-WINTER | NaN | NaN |
| 50 | 1.243056 | 9.056667 | 2.830556 | 12 | A-WINTER | NaN | NaN |
| 51 | 3.204444 | 5.182778 | 0.401944 | 12 | A-WINTER | NaN | NaN |
| 52 | 0 | 16.67278 | 0 | 12 | A-WINTER | NaN | NaN |
| 0 | NaN | NaN | NaN | NaN | NaN | 24.79667 | 11.58806 |
| 1 | NaN | NaN | NaN | NaN | NaN | 24.08917 | 22.24861 |
| 2 | NaN | NaN | NaN | NaN | NaN | 18.64694 | 31.91833 |
| 3 | NaN | NaN | NaN | NaN | NaN | 20.90222 | 18.03278 |

在连接表时，我们使用了默认的 `axis=0` 设置。如果我们想按列添加新表，使行数保持不变，可以将其改为 `1`。`axis` 描述了 DataFrame 中固有的两个方向。`0` 轴垂直向下运行，`1` 轴水平从左向右运行。让我们来看一下：

```python
newTable = pd.concat([table1, table2], axis=1)

newTable.head()
```

输出结果为：

| | Code | Hearthstone | Reading | Month | Seasons | Away | Random/Admin | Work |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 20.59833 | 9.8775 | 1 | A-WINTER | 24.79667 | 11.58806 | 0 |
| 1 | 0 | 42.7075 | 11.04889 | 1 | A-WINTER | 24.08917 | 22.24861 | 0.049722 |
| 2 | 0.089167 | 14.95333 | 21.78417 | 1 | A-WINTER | 18.64694 | 31.91833 | 1.611944 |
| 3 | 0 | 12.60917 | 22.91417 | 1 | A-WINTER | 20.90222 | 18.03278 | 15.22861 |
| 4 | 0 | 26.96639 | 4.810833 | 1 | A-WINTER | 22.99833 | 20.30917 | 7.011944 |

如你所见，新表被添加到了右侧，我们可以通过以下代码确认新行已被添加：

```python
newTable.shape
```

输出结果为：

```
(53, 8)
```

在某些情况下，了解新 DataFrame 中特定数据的来源会很有帮助。为此，我们需要在 `concat` 方法中使用 `keys` 参数。`keys` 参数允许我们标记表中值的来源索引。

让我们再次合并表，这次我们将使用该参数：

```python
table1 = pd.read_excel('weeklyR.xlsx')
table2 = pd.read_excel('weeklyT2.xlsx')
newTable = pd.concat([table1, table2], axis=1, keys=['tab1', 'tab2'])
newTable.head()
```

我们的输出如下：

| | tab1 | tab2 | | | | | |
|---|---|---|---|---|---|---|---|
| | Code | Hearthstone | Reading | Month | Seasons | Away | Random/Admin Work |
| 0 | 0 | 20.598333 | 9.8775 | 1 | A-WINTER | 24.796667 | 11.588056 | 0 |
| 1 | 0 | 42.7075 | 11.048889 | 1 | A-WINTER | 24.089167 | 22.248611 | 0.049722 |
| 2 | 0.089167 | 14.953333 | 21.784167 | 1 | A-WINTER | 18.646944 | 31.918333 | 1.611944 |
| 3 | 0 | 12.609167 | 22.914167 | 1 | A-WINTER | 20.902222 | 18.032778 | 15.228611 |
| 4 | 0 | 26.966389 | 4.810833 | 1 | A-WINTER | 22.998333 | 20.309167 | 7.011944 |

如你所见，第一个表的数据被标记为 `tab1`，第二个表的数据被标记为 `tab2`，这为 DataFrame 增加了更多清晰度。

早些时候，当我们合并新表时，我们看到了一些缺失值，它们显示为 `NaN`。如果这是一个更大的数据集，要了解情况就会非常困难。能够知道我们的 DataFrame 中是否有任何缺失数据，以及如果有，缺失了多少元素，这一点很重要：

当我们使用默认设置（`axis=0`）合并表时，我们得到了这个结果：

```
49    0.009722  7.311667  7.174444  12  A-WINTER NaN  NaN  NaN
50    1.243056  9.056667  2.830556  12  A-WINTER NaN  NaN  NaN
51    3.204444  5.182778  0.401944  12  A-WINTER NaN  NaN  NaN
52    0         16.67278  0         12  A-WINTER NaN  NaN  NaN
0     NaN       NaN       NaN       NaN NaN       24.79667  11.58806  0
1     NaN       NaN       NaN       NaN NaN       24.08917  22.24861  0.049722
2     NaN       NaN       NaN       NaN NaN       18.64694  31.91833  1.611944
3     NaN       NaN       NaN       NaN NaN       20.90222  18.03278  15.22861
```

要找出表中有多少缺失值会花费相当长的时间。幸运的是，以下函数可以完美地完成这项工作：

```python
newTable = pd.concat([table1, table2], axis=0)

newTable.isna().sum()
```

输出结果详细如下：

```
Code 53
Hearthstone 53
Reading 53
Month 53
Seasons 53
Away 53
Random/Admin 53
Work 53
dtype: int64
```

`NaN` 值可能会妨碍进行某些计算。在这种情况下，我们可能希望用预定的值来填充它们。例如，我们可能希望值为 `0`。`fillna` 是一个 pandas 方法，允许我们用数据填充 NA 值。以下是我们如何操作：

```python
newTable.fillna(0)
```

此操作的输出结果为：

| | Code | Hearthstone | Reading | Month | Seasons | Away | Random/Admin | Work |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 20.598333 | 9.8775 | 1 | A-WINTER | 0 | 0 | 0 |
| 1 | 0 | 42.7075 | 11.048889 | 1 | A-WINTER | 0 | 0 | 0 |
| 2 | 0.089167 | 14.953333 | 21.784167 | 1 | A-WINTER | 0 | 0 | 0 |
| 3 | 0 | 12.609167 | 22.914167 | 1 | A-WINTER | 0 | 0 | 0 |
| 4 | 0 | 26.966389 | 4.810833 | 1 | A-WINTER | 0 | 0 | 0 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 48 | 0 | 0 | 0 | 0 | 0 | 8.023889 | 18.531667 | 35.808333 |
| 49 | 0 | 0 | 0 | 0 | 0 | 12.909167 | 32.3575 | 17.559722 |
| 50 | 0 | 0 | 0 | 0 | 0 | 11.698611 | 26.2175 | 29.279444 |
| 51 | 0 | 0 | 0 | 0 | 0 | 15.596389 | 23.173056 | 20.033333 |
| 52 | 0 | 0 | 0 | 0 | 0 | 1.918889 | 3.990556 | 0.289722 |

如你所见，我们所有的 `NaN` 值都已被替换为 `fillna` 方法括号中指定的值。

我们可能不想用预定的值来填充 DataFrame。我们希望下方或上方的框用最后记录的值来填充。`fill` 方法允许你这样做。

这是一个例子：

```python
newTable.fillna(method='ffill')
```

我们的输出结果为：

| | | Code | Hearthstone | Reading | Month | Seasons | Away | Random/Admin Work |
|---|---|---|---|---|---|---|---|---|
| tab1 0 | 0 | 20.598333 | 9.8775 | 1 | A-WINTER | NaN | NaN |
| 1 | 0 | 42.7075 | 11.048889 | 1 | A-WINTER | NaN | NaN |
| 2 | 0.089167 | 14.953333 | 21.784167 | 1 | A-WINTER | NaN | NaN |
| 3 | 0 | 12.609167 | 22.914167 | 1 | A-WINTER | NaN | NaN |
| 4 | 0 | 26.966389 | 4.810833 | 1 | A-WINTER | NaN | NaN |
| ... | ... | ... | ... | ... | ... | ... | ... |
| tab2 48 | 0 | 16.672778 | 0 | 12 | A-WINTER | 8.023889 | 18.531667 |
| 49 | 0 | 16.672778 | 0 | 12 | A-WINTER | 12.909167 | 32.3575 |
| 50 | 0 | 16.672778 | 0 | 12 | A-WINTER | 11.698611 | 26.2175 |
| 51 | 0 | 16.672778 | 0 | 12 | A-WINTER | 15.596389 | 23.173056 |
| 52 | 0 | 16.672778 | 0 | 12 | A-WINTER | 1.918889 | 3.990556 |

红色数字区域本应是 `NaN`，就像紫色区域一样。红色区域，一直到最后一行，被第一个表第五十三行的最后一个值填充了。因为右上角的列上方没有值，所以即使它们是空的，也无法被赋值。该方法的方向是向前的。这就是传递的 `ffill` 参数的含义：向前填充。如果我们希望紫色区域用 `tab2` 的第一行值来填充，我们可以这样做：

```python
newTable.fillna(method='bfill')
```

我们的前五行将如下所示：

| | | Code | Hearthstone | Reading | Month | Seasons | Away | Random/Admin Work |
|---|---|---|---|---|---|---|---|---|
| tab1 | 0 | 0 | 20.598333 | 9.8775 | 1 | A-WINTER | 24.796667 | 11.588056 | 0 |
| 1 | 0 | 42.7075 | 11.048889 | 1 | A-WINTER | 24.796667 | 11.588056 | 0 |
| 2 | 0.089167 | 14.953333 | 21.784167 | 1 | A-WINTER | 24.796667 | 11.588056 | 0 |
| 3 | 0 | 12.609167 | 22.914167 | 1 | A-WINTER | 24.796667 | 11.588056 | 0 |
| 4 | 0 | 26.966389 | 4.810833 | 1 | A-WINTER | 24.796667 | 11.588056 | 0 |

看看紫色区域是如何被填充的，但红色区域不会被填充，因为我们使用了 `bfill`。

你可以通过添加 `limit` 参数来限制一次填充的行数，如代码所示：

```python
newTable.fillna(method='bfill', limit=3)
```

查看此函数创建的第四十九到五十五行，我们看到：

| | | Code | Hearthstone | Reading | Month | Seasons | Away | Random/Admin | Work |
|---|---|---|---|---|---|---|---|---|---|
| tab1 | 49 | 0.009722 | 7.311667 | 7.174444 | 12 | A-WINTER | NaN | NaN | NaN |
| | 50 | 1.243056 | 9.056667 | 2.830556 | 12 | A-WINTER | 24.796667 | 11.588056 | 0 |
| | 51 | 3.204444 | 5.182778 | 0.401944 | 12 | A-WINTER | 24.796667 | 11.588056 | 0 |
| | 52 | 0 | 16.672778 | 0 | 12 | A-WINTER | 24.796667 | 11.588056 | 0 |
| tab2 | 0 | NaN | NaN | NaN | NaN | NaN | 24.796667 | 11.588056 | 0 |
| | 1 | NaN | NaN | NaN | NaN | NaN | 24.089167 | 22.248611 | 0.049722 |

这并非添加或删除数据方法的完整列表，但这些是最常见的方法。

# 处理文本数据

本节将说明如何使用 pandas 方法操作文本数据。我们将使用的表格如下所示：

| 姓名 | 流派 | 年龄 | 粉丝数 |
|---|---|---|---|
| Hughes, Doretha | Pop | 34 | 50000000 |
| Crissman, Cornell | Alternative | 23 | 1000000 |
| Cerny, Matthew | Dance | 19 | 20000000 |
| Chase, Gladys | Metal | 45 | 30000000 |
| Piasecki, Danika | Jazz | 50 | 400000 |
| Sosa, Eustolia | Indie | 26 | 7000000 |
| Critchlow, Effie | Progressive | 36 | 800000 |
| Urich, Arthur | Classical | 50 | 3000000 |
| Mcgeorge, Babara | Rap | 17 | 1000000 |
| Steve, Abraham | Instrumental | 30 | 10000000 |

这是一个虚构艺术家列表，包含他们的流派、年龄以及在 Twitter 上的粉丝数量。

我们将首先学习如何更改大小写。那么，让我们编写代码将流派列的值转换为大写。

我们使用代码从 Excel 导出此表格以便处理。你可以将此表格复制到电子表格程序中，并使用 pandas 导入它。

以下是我们用于更改流派列大小写的代码：

```
artists['Genre'].str.upper()
```

我们使用方括号选择列。然后，我们使用了 `str` 访问器，它帮助我们访问字符串方法。接着，我们应用了大写方法。

输出如下：

```
0         POP
1  ALTERNATIVE
2        DANCE
3        METAL
4         JAZZ
5        INDIE
6  PROGRESSIVE
7    CLASSICAL
8          RAP
9  INSTRUMENTAL
Name: Genre, dtype: object
```

代码遍历每个元素并将其更改为大写。记住这一点很重要。

我们可以从姓名列创建一个姓氏列。

当我们使用以下代码时，我们在逗号处分割字符串，将其转换为列表：

```
artists['Names'].str.split(",")
```

代码将返回：

```
0       [Hughes, Doretha]
1    [Crissman, Cornell ]
2      [Cerny, Matthew ]
3       [Chase, Gladys ]
4    [Piasecki, Danika]
5      [Sosa, Eustolia ]
6   [Critchlow, Effie]
7      [Urich, Arthur]
8   [Mcgeorge, Babara]
9      [Steve, Abraham]
Name: Names, dtype: object
```

要将这些包含两个项目的列表转换为另一列，我们需要这样做：

```
artists['Surname'] = artists['Names'].str.split(',').str.get(0)
artists['Surname']
```

此代码的结果是一个姓氏列：

```
0      Hughes
1    Crissman
2       Cerny
3       Chase
4    Piasecki
5        Sosa
6   Critchlow
7       Urich
8    Mcgeorge
9       Steve
Name: Surname, dtype: object
```

我们的 DataFrame 如下所示：

| | 姓名 | 流派 | 年龄 | 粉丝数 | 姓氏 |
|---|---|---|---|---|---|
| 0 | Hughes, Doretha | Pop | 34 | 50000000 | Hughes |
| 1 | Crissman, Cornell | Alternative | 23 | 1000000 | Crissman |
| 2 | Cerny, Matthew | Dance | 19 | 20000000 | Cerny |
| 3 | Chase, Gladys | Metal | 45 | 30000000 | Chase |
| 4 | Piasecki, Danika | Jazz | 50 | 400000 | Piasecki |

你需要找到一种方法从“姓名”列中移除姓氏，也许还要将“姓氏”列放在“姓名”列旁边。你可以自己解决这个问题。

你可以使用 `contains` 方法来查找字符串是否匹配。`contains` 方法将返回布尔值。

以下是一个示例：

```
artists['Names'].str.contains('Crissman')
```

代码的输出是：

```
0    False
1     True
2    False
3    False
4    False
5    False
6    False
7    False
8    False
9    False
Name: Names, dtype: bool
```

代码对每个元素检查条件。一旦找到匹配的字符串，它不会停止。在一个非常长的列表中，你想知道你的名字出现在哪一行，并将其提取出来，以便访问关于他们的所有其他信息。

以下代码帮助我们实现这一点：

```
artists[artists['Names'].str.contains('Crissman')]
```

它返回艺术家的资料，而不是布尔值。

| | 姓名 | 流派 | 年龄 | 粉丝数 |
|---|---|---|---|---|
| 1 | Crissman, Cornell | Alternative | 23 | 1000000 |

如果列表包含许多相似的名字，此代码将返回一个包含我们请求信息的 DataFrame。在我们的示例中，只有一个姓氏为 Crissman 的人。

还支持其他提取姓名 DataFrame 或 Series 的方法，但这些是常见的示例。

# 查找长度

然后 `len` 方法允许我们提取字符串的长度。你可以在 DataFrame 中使用它。在我们的示例中，我们将使用以下代码访问一列并返回每个元素的字符串长度：

```
artists['Names'].str.len()
```

输出将是：

```
0    15
1    18
2    15
3    14
4    16
5    15
6    16
7    13
8    16
9    14
Name: Names, dtype: int64
```

如果你只对了解 DataFrame 中最长的名字在哪里感兴趣，你必须首先找出表中所有名字的长度，并获取最大数字的索引。

```
artists['Names'].str.len().idxmax()
```

输出是：

```
1
```

索引 1。

要发现该索引处的名字是什么，我们必须使用以下代码：

```
artists.loc[artists['Names'].str.len().idxmax(), 'Names']
```

输出将是：

```
'Crissman, Cornell '
```

重申一下，这些函数可能看起来不是那么有用，但一旦你开始处理大型数据集，它们的重要性就变得显而易见。如果这是一个包含十万个名字的列表，使用它们比我们自己计数要好得多。`idxmax` 方法不适用于字符串。它适用于 `len` 方法返回的数字，选择最大的一个。`idxmin` 则相反。

我们希望我们的实践方法能帮助你开始使用 pandas。

# 资源

这是一个你可以用来练习或按照承诺进行练习的表格列表。

将它们复制并粘贴到 Excel 或 Google Sheets 中，并以你熟悉的格式下载到你的计算机（我们在这里使用了 Excel 格式：xlsx）。将它们添加到与你的 notebook 实例相同的目录中，然后使用 `read` 函数将它们导入 Jupyter 以进行练习。

## 表 A：读写数据表

| From | To | Code | Hearthstone | Passive | Reading |
|---|---|---|---|---|---|
| 1/1/2019 | 1/6/2019 | 0.09 | 20.6 | 2.13 | 9.88 |
| 1/7/2019 | 1/13/2019 | 0 | 42.71 | 1.6 | 11.05 |
| 1/14/2019 | 1/20/2019 | 0.09 | 14.95 | 0 | 21.78 |
| 1/21/2019 | 1/27/2019 | 0 | 12.61 | 0.09 | 22.91 |
| 1/28/2019 | 2/3/2019 | 0 | 26.97 | 5.83 | 4.81 |
| 2/4/2019 | 2/10/2019 | 0.22 | 33.45 | 3.49 | 10.72 |
| 2/11/2019 | 2/17/2019 | 0.01 | 39.99 | 9.52 | 7.54 |
| 2/18/2019 | 2/24/2019 | 0 | 43.2 | 10.99 | 5.54 |
| 2/25/2019 | 3/3/2019 | 0 | 10.63 | 19.78 | 6.71 |
| 3/4/2019 | 3/10/2019 | 2.47 | 8.82 | 15.2 | 9.28 |
| 3/11/2019 | 3/17/2019 | 0.63 | 7.88 | 12.96 | 10.79 |
| 3/18/2019 | 3/24/2019 | 0 | 0 | 18.91 | 10.11 |
| 3/25/2019 | 3/31/2019 | 0.54 | 0 | 23.82 | 12.29 |
| 4/1/2019 | 4/7/2019 | 18.14 | 12.78 | 9.76 | 1 |
| 4/8/2019 | 4/14/2019 | 14.2 | 19.79 | 9.14 | 1.35 |
| 4/15/2019 | 4/21/2019 | 9.53 | 20.62 | 9.08 | 0.86 |
| 4/22/2019 | 4/28/2019 | 4.6 | 18.71 | 15.81 | 0.16 |
| 4/29/2019 | 5/5/2019 | 8 | 6.95 | 13.62 | 0 |
| 5/6/2019 | 5/12/2019 | 13.47 | 24.88 | 10.48 | 0 |
| 5/13/2019 | 5/19/2019 | 6.91 | 33.38 | 9.54 | 6.34 |
| 5/20/2019 | 5/26/2019 | 19.3 | 21.03 | 10.98 | 1.18 |
| 5/27/2019 | 6/2/2019 | 8.67 | 13.39 | 10.25 | 1.26 |
| 6/3/2019 | 6/9/2019 | 15.79 | 5.14 | 12.48 | 0.26 |
| 6/10/2019 | 6/16/2019 | 13.17 | 12.53 | 10.68 | 0.72 |
| 6/17/2019 | 6/23/2019 | 10.43 | 6.45 | 14.68 | 1.46 |
| 6/24/2019 | 6/30/2019 | 15.72 | 1.83 | 13.33 | 5.73 |
| 7/1/2019 | 7/7/2019 | 11.44 | 0.7 | 9.64 | 1.51 |
| 7/8/2019 | 7/14/2019 | 11.8 | 4.87 | 3.74 | 7.32 |
| 7/15/2019 | 7/21/2019 | 0.74 | 4.09 | 4.15 | 17.29 |
| 7/22/2019 | 7/28/2019 | 4.37 | 2.52 | 8.77 | 24.42 |
| 7/29/2019 | 7/31/2019 | 5.01 | 1.07 | 3.89 | 12.18 |

## 表 B：2019 年每周数据

注意：要进行只需要月份而不需要季节的练习，请在导入前删除季节列。

| Code | Hearthstone | Reading | Month | Seasons |
|---|---|---|---|---|
| 0 | 20.6 | 9.88 | 1 | A-WINTER |
| 0 | 42.71 | 11.05 | 1 | A-WINTER |
| 0.09 | 14.95 | 21.78 | 1 | A-WINTER |
| 0 | 12.61 | 22.91 | 1 | A-WINTER |
| 0 | 26.97 | 4.81 | 1 | A-WINTER |
| 0.22 | 33.45 | 10.72 | 2 | A-WINTER |
| 0.01 | 39.99 | 7.54 | 2 | A-WINTER |
| 0 | 43.2 | 5.54 | 2 | A-WINTER |
| 0 | 10.63 | 6.71 | 2 | A-WINTER |
| 2.47 | 8.82 | 9.28 | 3 | B-SPRING |
| 5.2 | 7.88 | 10.79 | 3 | B-SPRING |
| 0 | 0 | 10.11 | 3 | B-SPRING |
| 9.36 | 0 | 12.29 | 3 | B-SPRING |
| 18.28 | 12.78 | 1 | 4 | B-SPRING |
| 14.2 | 19.79 | 1.35 | 4 | B-SPRING |
| 10.77 | 20.62 | 0.86 | 4 | B-SPRING |
| 5 | 18.71 | 0.16 | 4 | B-SPRING |
| 8 | 6.95 | 0 | 4 | B-SPRING |
| 13.47 | 24.88 | 0 | 5 | B-SPRING |
| 6.98 | 33.38 | 6.34 | 5 | B-SPRING |
| 19.3 | 21.03 | 1.18 | 5 | B-SPRING |
| 8.67 | 13.39 | 1.26 | 5 | B-SPRING |
| 15.79 | 5.14 | 0.26 | 6 | C-SUMMER |
| 13.17 | 12.53 | 0.72 | 6 | C-SUMMER |
| 10.43 | 6.45 | 1.46 | 6 | C-SUMMER |
| 15.71 | 1.83 | 5.73 | 6 | C-SUMMER |
| 11.44 | 0.7 | 1.51 | 7 | C-SUMMER |
| 11.13 | 4.87 | 7.32 | 7 | C-SUMMER |
| 0.72 | 4.09 | 17.29 | 7 | C-SUMMER |
| 3.21 | 2.52 | 24.42 | 7 | C-SUMMER |

# 表 C：DataFrame 组合练习及其他数据的第二组 2019 年数据

| 外出 | 随机/行政工作 | |
|---|---|---|
| 24.8 | 11.59 | 0 |
| 24.09 | 22.25 | 0.05 |
| 18.65 | 31.92 | 1.61 |
| 20.9 | 18.03 | 15.23 |
| 23 | 20.31 | 7.01 |
| 27.75 | 25.13 | 11.71 |
| 18.35 | 17.14 | 8.72 |
| 20.85 | 19.02 | 7.7 |
| 34.13 | 22.91 | 8.79 |
| 29.05 | 30.62 | 9.79 |
| 18.55 | 25.06 | 4.85 |
| 23.86 | 6.57 | 3.46 |
| 32.68 | 3.3 | 8.08 |
| 22.61 | 24.05 | 0.38 |
| 17.56 | 16.61 | 0.43 |
| 29.92 | 16.05 | 0.9 |
| 20.29 | 5.64 | 0.17 |
| 26.12 | 18.62 | 0.02 |
| 23.07 | 12.91 | 0.02 |
| 17.8 | 18.31 | 0.54 |
| 21.18 | 14.22 | 0.1 |
| 38.21 | 13.5 | 0.01 |
| 28.59 | 26.15 | 0.68 |
| 23.43 | 15.65 | 0.01 |
| 25.25 | 17.2 | 0.01 |
| 30.54 | 18.8 | 0.07 |
| 24.93 | 18.08 | 0.13 |
| 46.76 | 18.44 | 0.02 |
| 39.41 | 28.07 | 0.14 |
| 36.44 | 5.45 | 3.81 |
| 28.65 | 20.47 | 5.46 |
| 20.41 | 18.85 | 1.94 |
| 17.49 | 34.24 | 0.55 |
| 15.01 | 25.49 | 1.93 |
| 28.39 | 19.22 | 5.53 |
| 22.24 | 27.33 | 4.64 |
| 23.02 | 29.68 | 6.01 |
| 14.74 | 21.93 | 4.42 |
| 20.07 | 28.38 | 3.77 |
| 24.1 | 31.73 | 0.61 |
| 20.06 | 24.44 | 4.87 |
| 11.87 | 25.59 | 9.64 |
| 24.94 | 21.58 | 17.92 |
| 21.42 | 18.77 | 19.34 |
| 22.14 | 31.97 | 14.09 |
| 15.99 | 41.38 | 6.96 |
| 16.48 | 16.37 | 22.41 |
| 16.29 | 13.6 | 27.28 |
| 8.02 | 18.53 | 35.81 |
| 12.91 | 32.36 | 17.56 |
| 11.7 | 26.22 | 29.28 |
| 15.6 | 23.17 | 20.03 |
| 1.92 | 3.99 | 0.29 |

# 第 5 章：NumPy

NumPy 是 Numerical Python 的缩写。它是一个开源库，广泛应用于各个领域，是使用 Python 处理数值数据的通用标准。无论是进行小型个人项目还是深入研究，任何人都可以使用 NumPy。它能与其他数据科学工具良好集成。

NumPy 可以处理多维数组、ndarray 和矩阵数据结构。它还提供了多种高级数学函数，可用于对数据进行操作。它赋予了 Python 处理其本身无法自然支持的强大数据结构的能力。

# 安装

当你安装 Anaconda 时，NumPy 应该也已安装，但为了确认，请打开你的 Anaconda Prompt 并输入以下命令：

```
conda install numpy
```

如果已安装，它会显示：“All requested packages already installed.”

# NumPy 数组的重要性

我们已经提到 NumPy 数组是 NumPy 的一个重要特性。这可能让你想知道为什么我们不能直接用 Python 来完成工作。简单的答案是：效率低下。

Python 列表在一个列表中包含不同类型的数据。NumPy 数组要求输入其中的数据是同质的。这意味着数学运算可以比在数据类型不同的列表中快得多。这是因为语言解释器不必来回检查数据类型是否适合某个操作。在 NumPy 中不会发生这种情况，因为 NumPy 数组的数据类型是预先指定的。使用 NumPy 的另一个优势是它占用的内存更少。

# 什么是 NumPy 数组？

NumPy 数组，简称数组，是一个值的网格，包含已索引的数据以及关于如何解释这些数据的信息。数组中的所有元素都具有相同的数据类型。

数组可以通过整数、布尔值或另一个数组的元组进行索引。数组的秩是其维度，形状是给出其各维度大小的整数元组。NumPy 数组的维度被称为轴。可以使用方括号访问数组，就像使用 Python 列表一样（NumPy: the absolute basics for beginners — NumPy v1.19.dev0 Manual, n.d.）。

# 创建数组

要使用 NumPy 数组，你必须首先像这样导入 NumPy：

```
import numpy as np
```

你通过传递一个 Python 列表来创建一个数组。像这样：

```
arr = np.array([1, 2, 3, 4, 5])
```

NumPy 让你能够创建一个用零填充的数组。你在括号中传递你想要的数组长度，像这样：

```
np.zeros(8)
```

输出将是：

```
array([0., 0., 0., 0., 0., 0., 0., 0.])
```

使用 NumPy，你还可以创建一个用随机数填充的空数组。

方法如下：

```
np.empty(10)
```

就像上面一样，括号告诉 NumPy 数组中应该有多少个值。我们系统上的输出是：

```
array([2.78151378e-307, 1.24610994e-306, 3.44900369e-307,
4.22792214e-307,

3.11526468e-307, 3.11522054e-307, 3.56011818e-307,
2.33644129e-307,

4.00540117e-307, 4.89539676e-307])
```

你的输出会有所不同。每次运行它都会不同。人们使用 `np.empty` 是因为它更快。数字是根据你内存的状态输入的。以这种方式创建数组是可以的，但你需要记住稍后用你想要的值填充它。

你也可以快速创建一个具有特定范围元素的数组，像这样：

```
np.arange(5)
```

它会给你：

```
array([0, 1, 2, 3, 4])
```

你可以创建一个具有均匀间隔值的数组。这种 NumPy 函数接受三个参数：起点、终点和步长或间隔。下面，我们创建一个从九开始到二十一结束，以三为增量递增的数组。

```
np.arange(9, 21, 3)
```

输出应该是：

```
array([ 9, 12, 15, 18])
```

我们还可以创建在指定区间内线性间隔的数组（NumPy: the absolute basics for beginners — NumPy v1.19.dev0 Manual, n.d.）。以下数组将有五个从 0 到 30 的值。换句话说，我们根据 `num` 参数中给出的值来分割范围。

```
np.linspace(0, 30, num=5)
```

输出将是：

```
array([ 0. , 7.5, 15. , 22.5, 30. ])
```

数组的默认数据类型是 `np.float64`。我们可能不想使用该数据类型。因此，我们使用以下方法在数组中指定数据类型：

```
np.ones(5 , dtype=np.int64)
```

我们的输出将是：

```
array([1, 1, 1, 1, 1], dtype=int64)
```

如果我们没有指定，数据类型输出将是：

```
array([1., 1., 1., 1., 1.])
```

要创建二维数组，你必须传递多个序列，像这样：

```
arr2D = np.array([(1, 2, 4 , 6), (34, 23, 45, 23)])
arr2D
```

我们的输出将是这样的：

```
array([[ 1, 2, 4, 6],
[34, 23, 45, 23]])
```

数组具有格式或形状，就像 pandas 的 DataFrame 一样。这个数组有两行四列。我们可以利用这个知识来快速创建二维的空数组、零数组和全一数组。我们必须首先给出行的值和列的值。

下面我们创建一个用零填充的、有五行四列的数组。

```
ze = np.zeros((5, 4))
ze
```

我们的输出是：

```
array([[0., 0., 0., 0.],
[0., 0., 0., 0.],
[0., 0., 0., 0.],
[0., 0., 0., 0.],
[0., 0., 0., 0.]])
```

我们可以像这样指定我们希望数组填充的数据类型：

```
np.zeros((5, 4), dtype=np.int16)
```

我们的输出将是：

```
array([[0, 0, 0, 0],
[0, 0, 0, 0],
[0, 0, 0, 0],
[0, 0, 0, 0],
[0, 0, 0, 0]], dtype=int16)
```

`reshape` 方法允许你重塑一个数组。
考虑以下数组：

```
arr = np.arange(10)
arr
```

这就是该数组现在的样子：

```
array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```

如果你想让数组变成二维的，包含行和列，你可以像这样使用 `reshape`：

```
arr.reshape(2, 5)
```

上面的 `reshape` 方法将数组转换成了两行五列。因此，我们的输出是：

```
array([[0, 1, 2, 3, 4],
       [5, 6, 7, 8, 9]])
```

如果你想将数组变成三维数组，你需要在 `reshape` 方法中包含另一个参数，该参数指定你希望三维数组中包含多少个二维数组。

以以下二维数组为例。

```
arr = np.arange(30).reshape(6, 5)

print(arr)

[[ 0  1  2  3  4]
 [ 5  6  7  8  9]
 [10 11 12 13 14]
 [15 16 17 18 19]
 [20 21 22 23 24]
 [25 26 27 28 29]]
```

它有六行五列。我们可能希望从这个数组中得到两个二维数组，组成一个三维数组。我们可以这样做：

```
arr = np.arange(30)

arr.reshape(2, 3, 5)
```

第一个参数告诉 NumPy 我希望如何划分创建的数组。第二个参数指定每个数组应该有多少行，第三个参数指定列数。

我们的数组现在看起来像这样：

```
array([[[ 0,  1,  2,  3,  4],
[ 5, 6, 7, 8, 9],
[10, 11, 12, 13, 14]],

[[15, 16, 17, 18, 19],
[20, 21, 22, 23, 24],
[25, 26, 27, 28, 29]]])
```

打印出来，它看起来像这样：

```
[[[ 0 1 2 3 4]
[ 5 6 7 8 9]
[10 11 12 13 14]]

[[15 16 17 18 19]
[20 21 22 23 24]
[25 26 27 28 29]]]
```

要打印一个数组，你必须将其赋值给一个变量，并将该变量传递给 Python 的 `print` 方法，或者在 `print` 方法中直接声明该数组。

要将数组更改为二维或三维数组，你必须正确设置维度。如果你的数组无法被塑造成三行四列，NumPy 会抛出一个错误。你需要确保你的数组能够提供你想要的维度。

NumPy 的 `print` 方法很智能。如果你想打印的数组太大，它不会打印整个数组。它只会打印该数组的角落部分。

让我们看看：

```
print(np.arange(2000))
```

代码的输出是：

```
[ 0 1 2 ... 1997 1998 1999]
```

如果数组是二维数组：

```
print(np.arange(2000).reshape(100,20))
```

输出是：

```
[[ 0 1 2 ... 17 18 19]
[ 20 21 22 ... 37 38 39]
[ 40 41 42 ... 57 58 59]
...
[1940 1941 1942 ... 1957 1958 1959]
[1960 1961 1962 ... 1977 1978 1979]
[1980 1981 1982 ... 1997 1998 1999]]
```

# 了解数组

要获取关于数组的信息，你可以选择以下方法：

- ndim：提供关于数组维度的信息。
- size：size 会给你数组中元素的总数。
- shape：会告诉你数组有多少行和多少列。

让我们在之前打印的数组上使用它们。

```
arr.ndim
```

输出是：2

它给出 2，因为它是一个二维数组。

```
arr.size
```

输出是：2000

我们创建了一个包含两千个元素的数组。

```
arr.shape
```

输出是：(100,20)

我们创建了一个具有一百行和二十列的二维数组。

# 基本数组操作

NumPy 中的算术运算是按元素执行的。让我们来说明这一点。

```
arr1 = np.array([2, 4, 6, 8, 10])
arr2 = np.array([1, 2, 3, 4, 5])
ans = arr1 + arr2
ans
```

结果是：

```
array([ 3, 6, 9, 12, 15])
```

如你所见，每个值都与另一个数组中处于相同位置的值相加。索引 0 与索引 0 相加，1 与 1 相加，依此类推。

在其他语言中，你可以使用 `*` 运算符将一个矩阵与另一个矩阵相乘，但在 NumPy 中，情况并非如此。让我们来说明：

```
matrix1 = np.array([[0, 1, 2],
[3, 4, 6],
[7, 8, 9]])
matrix2 = np.array([[2, 4, 6],
[8, 10, 12],
[14, 16, 18]])
matrix1 * matrix2
```

我们的输出将是：

```
array([[ 0, 4, 12],
[ 24, 40, 72],
[ 98, 128, 162]])
```

如你所见，每个数字都与另一个数字相乘，就像我们在上一个例子中看到的那样。如果这是另一种语言，它会给我们一个矩阵乘积。要在 NumPy 中做到这一点，我们需要使用 `@` 或 `dot`。

方法如下：

```
matrix1 @ matrix2
```

输出是：

```
array([[ 36,  42,  48],
       [122, 148, 174],
       [204, 252, 300]])
```

另一种方法是：

```
matrix1.dot(matrix2)
```

输出相同：

```
array([[ 36,  42,  48],
       [122, 148, 174],
       [204, 252, 300]])
```

到目前为止，我们使用的方法输出另一个数组作为答案，而不是仅仅更改原始数组中的元素。如果你有兴趣更改数组中的元素，你必须使用 `*=` 或 `+=` 运算符。

让我们来说明这一点：

```
arr = np.zeros((2, 5), dtype=int)

arr += 4

arr
```

输出是：

```
array([[4, 4, 4, 4, 4],
       [4, 4, 4, 4, 4]])
```

我们向占据数组的所有零添加了四。如果数组原本填充的是二，我们就会得到一个填充六的数组。如果我们使用了 `*=`，我们会将每个数字乘以四，那么我们的数组就会填充八。

```
arr = np.array([[2, 2, 2, 2, 2],
                [2, 2, 2, 2, 2]])

arr *= 4

arr
```

输出：

```
array([[8, 8, 8, 8, 8],
       [8, 8, 8, 8, 8]])
```

我们对数组执行的许多一元操作在 NumPy 中都作为方法可用。如果我们需要添加数组中所有元素的总和，我们使用 `sum` 方法。如果我们想找到最大的数字，我们使用 `max` 方法，如果我们想找到最小的，我们使用 `min` 方法。

以下是这些操作的示例：

```
arr22 = np.array([[0, 1, 2, 3, 4],
                  [5, 6, 7, 8, 9]])

arr22.min()

Output: 0

arr22.max()

Output: 10

arr22.sum()

Output: 45
```

你可以在轴 0 或 1 上运行像这样的方法以及其他方法。例如，我们可能想找到每一行的总和。

```
arr = np.array([[ 36, 42, 48],
                [122, 148, 174],
                [204, 252, 300]])
arr.sum(axis=0)
```

它会给我们：

```
array([362, 442, 522])
```

要找到每一行的总和，我们使用：

```
arr.sum(axis=1)
```

这会给我们：

```
array([126, 444, 756])
```

我们可以以这种方式使用其他运算符。在某些情况下，你希望沿着每一行进行累积求和。

```
arr.cumsum(axis=1)
```

我们的输出是：

```
array([[ 36,  78, 126],
       [122, 270, 444],
       [204, 456, 756]], dtype=int32)
```

# 访问元素、切片和迭代数组

NumPy 中的一维数组与 Python 列表的功能类似。它们的访问、整合和切片方式相同。你应该感兴趣的是如何在多维数组上执行类似的功能。思考多维数组的最佳方式是将其视为一个棋盘，其中每个方格或索引都可以通过行号和列号定位。每个轴只能有一个值，但这在任何方面都没有限制。

假设我们有一个像这样的多维数组：

```
#这个数组代表棋盘上的方格

arr = np.arange(64).reshape(8, 8)

arr

array([[ 0,  1,  2,  3,  4,  5,  6,  7],
       [ 8,  9, 10, 11, 12, 13, 14, 15],
       [16, 17, 18, 19, 20, 21, 22, 23],
       [24, 25, 26, 27, 28, 29, 30, 31],
       [32, 33, 34, 35, 36, 37, 38, 39],
       [40, 41, 42, 43, 44, 45, 46, 47],
       [48, 49, 50, 51, 52, 53, 54, 55],
       [56, 57, 58, 59, 60, 61, 62, 63]])
```

如果我们想从棋盘上打印五十，我们需要使用以下语法，它接受两个参数。第一个是行，第二个表示列。

五十在第七行第三列。要访问它，我们需要输入：

```
arr[6, 2]
```

请记住，数组索引从零开始。这就是为什么我们在方括号中使用六和二，而不是七和三。

如果我们愿意，我们可以切片整行或整列。我们只需将切片作为参数之一传递，并选择一行或一列。

下面，我们切片第四列的所有行：

```
arr[0:7, 3]
```

我们的输出是整个第四列：

```
array([ 3, 11, 19, 27, 35, 43, 51])
```

这也可以通过以下代码实现：

```
arr[:, 3]
```

多维数组的迭代是沿着第一个轴进行的。让我们尝试一个例子，以便你能看到：

```
for row in arr:
    print(row)
```

我们的输出是：

```
[0 1 2 3 4 5 6 7]
[ 8 9 10 11 12 13 14 15]
[16 17 18 19 20 21 22 23]
[24 25 26 27 28 29 30 31]
[32 33 34 35 36 37 38 39]
[40 41 42 43 44 45 46 47]
[48 49 50 51 52 53 54 55]
[56 57 58 59 60 61 62 63]
```

输出与我们的数组完全相同。代码没有迭代每个元素，而是迭代行。如果你需要迭代每个元素，你需要使用 `flat` 方法。让我们使用 `flat` 方法：

```
for row in arr.flat:
    print(row)
```

输出将是：

```
0
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
44
45
46
47
48
49
50
51
52
53
54
55
56
57
58
59
60
61
62
63
```

如你所见，代码打印了数组中的每个元素，而不是每一行。

# 操作形状

我们讨论了 `reshape`，但还有其他方法可以让你操作数组的形状。我们将继续使用上一节中的棋盘数组。

我们数组的形状是 (8, 8)。

我们可以使用 `ravel` 方法来展平数组，像这样：

```
arr.ravel()
```

输出将是：

```
array([ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13, 14, 15, 16,
       17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33,
       34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50,
       51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63])
```

如果你用 `arr.shape` 检查形状，你会得到：(64,)

要检查形状，你必须先将 `ravel` 数组赋值给一个变量。

下一个方法可以用来转置数组：

```
arr.T
```

输出是：

```
array([[ 0,  8, 16, 24, 32, 40, 48, 56],
       [ 1,  9, 17, 25, 33, 41, 49, 57],
       [ 2, 10, 18, 26, 34, 42, 50, 58],
       [ 3, 11, 19, 27, 35, 43, 51, 59],
       [ 4, 12, 20, 28, 36, 44, 52, 60],
       [ 5, 13, 21, 29, 37, 45, 53, 61],
       [ 6, 14, 22, 30, 38, 46, 54, 62],
       [ 7, 15, 23, 31, 39, 47, 55, 63]])
```

数组仍然具有相同的形状，但元素的位置发生了变化。如果数组的形状是 (5, 6)，转置方法会将形状更改为 (6, 5)。该方法将行变为列，列变为行。

我们研究过的这些操作数组形状的方法不会改变原始数组，而是从原始数组生成一个新数组。如果你想改变原始数组，你必须使用 `resize`。下面是一个例子：

```
arr.resize(4, 16)
arr
```

我们的输出是：

```
array([[ 0,  1,  2,  3,  4,  5,  6,  7,  8,  9, 10, 11, 12, 13, 14, 15],
       [16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31],
       [32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47],
       [48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63]])
```

如果我们使用了 `reshape`，当我们调用保存数组的变量时，我们不会得到相同的结果。它会给我们原始数组。

# 堆叠数组

你可以水平或垂直地堆叠数组。堆叠正如其名。

假设你有两个数组，像这样：

```
arrA = ([[9, 7, 5, 8],
[5, 2, 19, 12]])

arrB = ([[20, 23, 55, 18],
[50, 42, 55, 89]])
```

你可以像这样垂直堆叠它们：

```
np.vstack((arrA, arrB))
```

我们的输出将是：

```
array([[ 9, 7, 5, 8],
[ 5, 2, 19, 12],
[20, 23, 55, 18],
[50, 42, 55, 89]])
```

你可以像这样水平堆叠它们：

```
np.hstack((arrA, arrB))
```

我们的输出将是：

```
array([[ 9,  7,  5,  8, 20, 23, 55, 18],
       [ 5,  2, 19, 12, 50, 42, 55, 89]])
```

`column_stack` 是另一个返回二维数组的方法。以下是它的工作原理。

```
arrA = ([ 9,  7,  5,  8, 20, 23, 55, 18])
arrB = ([ 5,  2, 19, 12, 50, 42, 55, 89])
np.column_stack((arrA, arrB))
```

我们的输出将是：

```
array([[ 9,  5],
       [ 7,  2],
       [ 5, 19],
       [ 8, 12],
       [20, 50],
       [23, 42],
       [55, 55],
       [18, 89]])
```

仔细看，这不是 `vstack`。`column_stack` 方法将相同索引的元素配对在每一行中。这在 `vstack` 中不会发生。

# 分割数组

你可以将一个数组分割成其他更小的数组。你可能想这样做的一个原因是，某一行中的数字可能与正在进行的计算相关。在本节中，我们将使用棋盘数组。以下是操作方法：

```
np.hsplit(arr, 4)
```

代码告诉 NumPy 将数组分割成四个独立的数组。这是我们的输出：

```
[array([[ 0,  1],
       [ 8,  9],
       [16, 17],
       [24, 25],
       [32, 33],
       [40, 41],
       [48, 49],
       [56, 57]]),
array([[ 2,  3],
       [10, 11],
       [18, 19],
       [26, 27],
       [34, 35],
       [42, 43],
       [50, 51],
       [58, 59]]),
array([[ 4,  5],
       [12, 13],
       [20, 21],
       [28, 29],
       [36, 37],
       [44, 45],
       [52, 53],
       [60, 61]]),
array([[ 6,  7],
       [14, 15],
       [22, 23],
       [30, 31],
       [38, 39],
       [46, 47],
       [54, 55],
       [62, 63]])
```

我们可以告诉 NumPy 从特定位置开始切割。下面，我们告诉它在第二列和第五列处分割数组。

```
np.hsplit(arr, (2, 5))
```

这是我们得到的输出：

```
[array([[ 0,  1],
       [ 8,  9],
       [16, 17],
       [24, 25],
       [32, 33],
       [40, 41],
       [48, 49],
       [56, 57]]),
array([[ 2,  3,  4],
       [10, 11, 12],
       [18, 19, 20],
       [26, 27, 28],
       [34, 35, 36],
       [42, 43, 44],
       [50, 51, 52],
       [58, 59, 60]]),
array([[ 5,  6,  7],
       [13, 14, 15],
       [21, 22, 23],
       [29, 30, 31],
       [37, 38, 39],
       [45, 46, 47],
       [53, 54, 55],
       [61, 62, 63]])
```

# 结语与常见问题解答

我们向你介绍了三个与数据分析领域相关的数据科学主题。你一直通过一些示例与我们一起学习，这些示例将帮助你熟悉这些工具的功能。你的下一步应该是通过在其他场景中使用它们来测试你的技能并磨练你的工具，以解决你遇到的问题。这是你成长的唯一途径。

如果你是一个有一些技术经验的人，你已经知道在遇到困难时如何研究事物并找到解决方案。如果你完全是新手，你可能在学习本书的过程中已经开始这样做了。我们期望你这样做，因为这在你作为数据分析师的角色中将非常重要。确定你不知道什么的最简单方法是思考你想做什么，并问自己是否能用你的技能来实现它。另一种方法是找到免费可用的数据，并问自己如何从数据中获得你好奇的见解。

例如，我们没有详细讨论使用 `matplotlib` 进行数据可视化。也许你可以专注于学习如何更熟练地使用它来满足你的需求。你也可以找到免费的公共数据集来练习。在练习时，你会学到各种技能，比如如何清理与你相关的国家的数据。其中一些数据可以下载，有些可以通过 API 获取。不要害怕去尝试。我的信息是：你拥有基础知识，即使可能需要一些研究，也能让你用数据做一些有趣的事情。数据分析师一直在这样做，这是建立你作品集的有效方法。

以下是一些你可以找到数据进行练习的地方：

## 国际货币基金组织数据

国际货币基金组织发布了关于广泛经济部门的数据。其数据来自世界不同地区，涵盖性别、贸易和许多其他主题。数据可免费下载。你可以将其用于数据清理练习、数据可视化和研究有趣的统计现象。请访问此处。

## 安然电子邮件

为了练习你的文本数据分析技能，你可以使用安然电子邮件。当安然公司倒闭时，这些电子邮件变得公开。它们可以在此处下载。

## 英国政府数据

英国拥有涵盖广泛主题的公开数据，如政府支出、健康、教育、国防、犯罪、商业、经济等——这是学习如何清理数据和进行数据可视化或报告的最佳场所。请访问此处。

## 联合国儿童基金会

联合国儿童基金会（UNICEF）是寻找新项目的绝佳平台。他们提供关于全球儿童生活的各类数据，涵盖教育、营养、儿童死亡率、艾滋病、贫困等多个领域。你可以利用这些数据练习数据可视化、数据清洗等技能。UNICEF提供的数据免费且来自全球各地。请在此访问该网站。

# 沃尔玛销售数据

若想尝试更商业化的数据，你可以使用沃尔玛在美国超过四十五家门店的销售数据。如果你充满好奇心，这份数据能让你提出许多问题。它提供了高度自由，非常适合数据处理项目。请在此访问该网站。

我们在第一章讨论的许多数据周期概念，在你实践时会变得更加清晰。它们将训练你的研究能力，帮助你判断哪些数据相关、哪些不相关，并学会挖掘对你有价值的信息。你可能会遇到需要更多数据源的情况，这时你需要获取数据并将其转换为统一格式，以使结果更准确。数据分析师经常需要这样做。

你也可以尝试像Kaggle这样的网站，上面有许多练习可以帮助你拓展技能并保持敏锐。它还提供数千个数据集和代码示例，几乎适用于任何领域。该平台免费且易于使用。

我们已经为你提供了足够的技能，助你迈出下一步。数据科学的核心在于运用基础知识解决新问题，并在需要时学习新事物，适应能力至关重要。

要获得理想的工作，你需要选择感兴趣的领域，并基于该领域进行练习和项目。找到该领域的数据集，完成该领域可能要求的任务。这样做时，你正在培养雇主所需的技能，并展示你具备按要求执行工作的能力。你的作品集很可能因此脱颖而出，因为它针对特定行业量身定制。例如，如果你想进入金融领域，就专注于金融数据。了解金融机构需要知道和处理哪些事务，数据科学家为他们做些什么，并进行相关练习。完成后，将其放入你的作品集。

# 作品集中需要多少个项目才算足够？

考虑作品集时，你应该从数量角度思考。一个出色的项目可能就足以让你获得聘用机会。你需要关注特定项目能帮助你作为数据分析师发展哪些能力。了解公司对数据科学家的要求，并在你选择的项目中重点拓展这些技能。公司会发布理想候选人的要求，但完美的候选人要么不存在，要么已在别处工作，要么仍在培养中。

# 数据科学需要什么样的电脑？

最低配置需要一台配备英特尔酷睿i3处理器和8GB内存的电脑。你还需要足够的存储空间。仅用于学习的话，任何电脑都可以，许多用于练习的数据集也不要求高配置。许多人更喜欢配备英特尔酷睿i5或更高处理器、16GB内存和1TB硬盘的电脑。固态硬盘（SSD）也有帮助，但可能价格较高。实际上，你可以购买处理器较弱、仅4GB内存的电脑来完成所需工作，但体验可能不佳。有些云平台允许你在云端运行更强大的计算和其他任务，而不是在本地系统上。这意味着你的电脑不必一直承担繁重工作。你可以用它进行测试，并在线运行实际工作。

# 我需要掌握哪些技能？

你需要具备基本的分析思维。还需要理解统计学。因此，如果你不懂统计，学习基础统计学会有帮助。你将练习使用API和从数据库中提取数据。SQL值得学习。

# 数据科学/分析领域有未来吗？

许多领域正日益自动化，数据科学也不例外。某些任务正在被自动化。然而，数据科学将长期存在，因为没人能预测企业可能面临的各类问题。数据科学涉及大量关键工作，其中许多难以自动化。自动化工具只是让数据科学家的工作更轻松，而非取代他们。

# 成为数据分析师需要什么条件？

这主要取决于你自己。没有严格的时间限制或时间表。如果你全身心投入，假设你有其他事务，一年是合理的。你不应只关注时间，而应专注于获取所需技能并磨练已有能力。最终是你的作品为你说话，而不是你从事数据科学的时间长短。

# 作者的其他著作

- 《Python入门：一周速成Python编程》
- 《Python机器学习：使用Python学习机器学习的逐步初学者指南》
- 《Python数据分析：使用Pandas、Numpy和Ipython掌握数据科学与数据分析基础的初学者指南》

# 参考文献

- 数据科学 vs. 大数据 vs. 数据分析。(2016, April 5). Simplilearn.com. https://www.simplilearn.com/data-science-vs-big-data-vs-data-analytics-article#:~:text=Data%20Analytics%20the%20science%20of%20examining%20raw%20data
- 在Linux上安装 — Anaconda文档。(n.d.). Docs.Anaconda.com. Retrieved December 22, 2020, from https://docs.anaconda.com/anaconda/install/linux/
- IPython - 魔法命令 - Tutorialspoint。(n.d.). Www.Tutorialspoint.com. Retrieved December 22, 2020, from https://www.tutorialspoint.com/jupyter/ipython_magic_commands.htm
- IPython文档 — IPython 7.19.0文档。(n.d.). Ipython.Readthedocs.Io. Retrieved December 22, 2020, from https://ipython.readthedocs.io/en/stable/
- Jupyter Notebook - 编辑 - Tutorialspoint。(n.d.). Www.Tutorialspoint.com. Retrieved December 22, 2020, from https://www.tutorialspoint.com/jupyter/jupyter_notebook_editing.htm
- Lee, J. (2018, July 18). 适用于初学者和专家的可打印Markdown速查表。MakeUseOf. https://www.makeuseof.com/tag/printable-markdown-cheat-sheet/
- Liberty, D. (2019, January 2). 数据科学 vs. 数据分析 - 有何区别？| Sisense. Sisense; Sisense. https://www.sisense.com/blog/data-science-vs-data-analytics/
- Mueller, J. P. (n.d.). 常见Jupyter Notebook魔法函数。Dummies. Retrieved December 22, 2020, from https://www.dummies.com/programming/python/common-jupyter-notebook-magic-functions/
- *NumPy：初学者绝对基础 — NumPy v1.19.dev0手册*。(n.d.). Numpy.org. https://numpy.org/devdocs/user/absolute_beginners.html
- *包概览 — pandas 1.1.5文档*。(n.d.). Pandas.Pydata.org. Retrieved December 22, 2020, from https://pandas.pydata.org/docs/getting_started/overview.html