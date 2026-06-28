# Python 人文数据分析案例研究







## 前言

人文学科及相关社会科学领域的研究越来越多地涉及使用计算机软件分析机器可读数据。但对于学生和研究者来说，学习支持这类计算工作的技术和视角仍然很困难。面向人文科学（Geisteswissenschaften）研究者的大学课程和书籍数量依然很少，且分布不均。这是令人遗憾的，因为人文学科的学者本可以从不断扩大的、可信赖的机器可读数据资源库中获益。我们编写本书正是为了回应这一状况。我们的目标是让数据分析中常用的技巧和实践更易于理解，并详细描述研究者如何在其工作中使用编程语言 Python 及其软件生态系统。当读者读完本书时，他们将在定量数据分析方面具备更高的熟练度，并准备好超越仅仅思考如何使用大型数据集和大型文本集合的阶段；他们将准备好开始为那些确实引人关注的问题提出答案。

本书的写作对象是特定的读者群体：熟悉 Python 编程语言并希望在与其兴趣相关的研究中使用 Python 的人文学科及相关社会科学的学生和研究者。（精通 Python 以外编程语言的读者在学习本书前几章时，应该能毫无困难地掌握 Python 的语法。）这样的读者群体确实存在——或者正在形成——这一点是显而易见的。Python 是法国中等教育的官方编程语言，也是美国大学中教授最广泛的编程语言（Ministère de l'Éducation Nationale et de la Jeunesse 2018; Guo 2014）。在高收入国家，如美国、英国、德国和加拿大，该语言正日益成为软件开发的主导语言（Robinson 2017）。学习基础知识的障碍微乎其微。这是一本应该让所有对数据密集型研究感兴趣的好奇黑客都能轻松阅读的书。

本书的局限性在于，它偶尔会省略对程序和模型数学或算法细节的详细阐述，选择专注于支持读者的实际工作。我们通过在每章末尾的“延伸阅读”部分提供描述相关算法和模型的著作作为参考来弥补这一不足。本书假定读者具备基本的数学和数学符号知识；缺乏这方面背景知识的读者可以从复习一些数学入门读物中获益，例如 Juola 和 Ramsay (2017)。

尽管本书重点在于分析文本数据和表格数据集，但那些希望使用 Python 研究图像和音频数据的人也会发现本书的大部分内容很有用。这里介绍的技术和库也经常用于分析图像和声音记录。例如，灰度图像经常被表示为固定长度的强度序列。由于文本文档通常表示为固定长度的词频序列，许多用于分析图像数据的工具也可用于文本。虽然对语音和音乐录音的底层分析需要熟悉信号处理以及本书未涵盖的库，但分析从录音中提取的特征（例如 Bertin-Mahieux 等人 2011）很可能会使用本书中介绍的技术和软件。

本书同样未讨论使用计算工具和数字资源（无论是通常的，还是在人文科学领域的）所带来的实践和方法论影响。我们将那些认为从自然科学和社会科学中借鉴有用的（计算）方法是不受欢迎或不可取的观点也归入此类（例如 Ramsay 2014）。上世纪和本世纪发表的学术著作已经深入探讨了这个话题（Pickering 1995; Suchman 等 1999; McCarty 2005; Cetina 2009; Hayles 2012）。此外，我们相信，来自人文学科和解释性社会科学的学生和研究者已经熟悉这样的观点：方法并非中立，知识是情境化的，解释与描述密不可分。事实上，在人文科学（Geisteswissenschaften）中，很少有观点被如此频繁和持续地讨论。

我们聚在一起写这本书，是因为我们共同坚信，在人文研究中，使用 Python 进行计算机辅助数据分析的工具和技术是有用的。我们每个人都通过不同的路径得出了这个结论。我们中的一位是因为对现有的文本语料库探索和分析工具感到不满而开始编程的。其余的人则出于希望超越与文学研究（以及程度稍轻的文化研究）相关的“细读”方法论单一文化的心态而转向数据分析。我们逐渐认识到，一种有原则的方法混合——包括借鉴自社会科学和自然科学某些角落的方法——使得研究能够关注随时间推移和在多个尺度上观察到的模式。

我们感谢过去几年我们所举办研讨会上众多参与者的反馈。我们还要感谢 Antal van den Bosch, Bob Carpenter, Christof Schöch, Dan Rockmore, Fotis Jannidis, James Dietrich, Lindsey Geybels, Jeroen de Gussem 以及

Walter Daelemans 对他们的建议和评论表示感谢。我们还要感谢几位匿名审稿人对本书早期版本提出的宝贵意见。

2020年3月，Folgert Karsdorp, Mike Kestemont, and Allen Riddell

## 作者贡献

*作者按姓氏字母顺序排列。*

-   第1章由FK构思，由FK撰写，由FK、MK和AR审阅和编辑。练习由FK构思和撰写，由MK编辑，由FK、MK和AR审阅。
-   第2章由FK和MK构思，由FK和MK撰写，由FK、MK和AR审阅和编辑。练习由FK构思和撰写，由MK编辑，由FK、MK和AR审阅。
-   第3章由FK和MK构思，由FK和MK撰写，由FK、MK和AR审阅和编辑。练习由FK构思和撰写，由MK编辑，由FK、MK和AR审阅。
-   第4章由FK构思，由FK撰写，由FK、MK和AR审阅和编辑。练习由FK构思和撰写，由MK编辑，由FK、MK和AR审阅。
-   第5章由AR构思，由AR撰写，由FK、MK和AR审阅和编辑。练习由FK构思和撰写，由MK编辑，由FK、MK和AR审阅。
-   第6章由AR构思，由AR撰写，由FK、MK和AR审阅和编辑。练习由AR和FK构思和撰写，由MK编辑，由FK、MK和AR审阅。
-   第7章由AR构思，由AR和FK撰写，由FK、MK和AR审阅和编辑。练习由FK构思和撰写，由MK编辑，由FK、MK和AR审阅。
-   第8章由MK和FK构思，由MK和FK撰写，由FK、MK和AR审阅和编辑。练习由FK构思和撰写，由MK编辑，由FK、MK和AR审阅。
-   第9章由AR构思，由AR撰写，由FK、MK和AR审阅和编辑。练习由FK和AR构思和撰写，由MK编辑，由FK、MK和AR审阅。

*所有作者均同意最终出版版本。*

# I

# 数据分析基础

# 第1章

# 引言

### 1.1 定量数据分析与人文学科

近年来，定量方法在历史学、文学研究和音乐学等人文科学领域的应用显著增加。如今，听说历史学家使用地理空间数据、文学学者应用计算语言学技术，或音乐学家采用模式匹配方法，已并非罕见。类似的发展也出现在考古学、人类学和新闻学等邻近人文学科的领域中。我们推测，这一发展的一个重要驱动力是廉价计算资源的出现以及图书馆和档案馆的大规模数字化（参见，例如，Imai 2018, 1; Abello, Broadwell, and Tangherlini 2012; Borgman 2010; Van Kranenburg, De Bruin, and Volk 2017）。在人文学科研究中，分析成千上万，甚至数百万份文献、物品或图像已变得常见得多；定量方法之所以如今如此有吸引力，一个重要原因在于，它们有望提供在这些大型集合中检测和分析模式的方法。

一个展示数据丰富的书籍历史和文化分析前景的近期例子是 Bode (2012)。Bode 对澳大利亚文学大型在线书目 *AusLit* 的分析，展示了如何利用定量方法以一种在缺乏数据丰富和计算机辅助方法的情况下无法实现的方式，来增强我们对文学史的理解。Bode 的研究植根于澳大利亚文学研究的文化唯物主义关注点，他使用数据分析揭示了澳大利亚小说家人口统计中未被承认的变化，追踪了19世纪90代英国出版商进入澳大利亚图书市场的情况，并识别了澳大利亚文学文化系统性地偏离英国实践的途径。另一个展示数据密集型研究潜力的诱人例子见于 Da Silva and Tehrani (2016)。利用大型民间故事数据库的数据，Da Silva and Tehrani (2016) 研究了民间故事的国际传播。基于定量分析，他们展示了民间故事的传播如何受到语言、人口历史和迁移的影响。第三个也是最后一个例子——可以被视为文学文本计算分析的一个里程碑——是 Burrows (1987) 关于简·奥斯汀作品的颇具影响力的专著。Burrows 使用相对简单的统计方法来分析那些通常不引人注目、但常见的人类读者容易忽略的词语的频率。通过这样做，他记录了奥斯汀句式风格的标志，并仔细记录了人物说话风格的差异。这本书说明了，即使不应用于包含数百万文本的数据集，定量分析也能对文学文本产生有价值且持久的见解。

尽管近期对定量分析的兴趣可能给人一种人文学术已进入新时代的印象，但我们不应忘记，它是更早开始的发展的一部分。事实上，对一些人来说，如今我们在人文学科研究中观察到的如此突出的“量化转向”并非人文学术的新特征；它标志着对既定实践的回归。例如，使用线性回归等定量方法是1960年代和1970年代社会史的一个标志（Sewell Jr. 2005）。在文学研究中，有许多使用定量方法来探索文学社会史（Williams 1961; Escarpit 1958）和研究个别作家文学风格（Yule 1944; Muller 1967）的例子。事实上，“细读”的创始人之一 I. A. Richards 本人就关注词语频率表的分析和使用（Igarashi 2015）。

随着对文化史的兴趣取代了对社会史的兴趣（其中定量方法曾不可或缺），定量方法在1980年代失宠。历史学中这种研究重点的重新调整被称为“文化转向”。在 William Sewell 广为流传的论述中，他提供了两个关于他和他的同辈在1970年代转向社会史和定量方法的原因。首先，由于定量方法与1960年代学生视为有缺陷的社会特征相关联，人们对使用定量方法的“潜在矛盾心理”在1960年代日益增长。定量方法与 Sewell 所称的“福特主义社会经济调节模式”的不良方面相关联，包括压制性的标准化、大科学、企业一致性和国家官僚机构。像 Sewell 这样的前社会史学家觉得，“采用定量方法意味着我们参与了大科学的官僚主义和简化逻辑，而这正是我们希望批判的体系的一部分”（Sewell Jr. 2005, 180–81）。其次，定量方法的“抽象经验主义”被视为未能充分关注人的能动性和经验的复杂性问题，而文化史正是聚焦于这些问题（182）。

我们并未声称了解当前定量方法复兴的原因。也许这与人文学科中先前占主导地位的方法，如批判和细读，在某种意义上“耗尽了动力”有关，正如 Latour (2004) 所提出的那样。这在某种程度上解释了为什么研究人员现在（重新）探索定量方法。或者，也许与使用定量方法相关的实际或感知成本已降低到一个程度，使得其潜在收益——对许多人来说，与1960年代大致相同——现在吸引了研究人员。

然而，明确的是，目前人文学科的大学课程并未投入足够时间让学生彻底接触并参与数据密集型和定量研究，这使得人文学生和学者难以从旁观者转变为（围绕定量研究的讨论的）积极参与者。因此，本书的目的正是为了帮助人文学生和学者适应他们日益增长的

本书旨在满足那些希望了解如何运用数据密集型、计算机辅助方法来处理理论性和描述性问题的读者的需求。通过若干案例研究，本书提供了使用Python编程语言进行量化数据分析的指南。Python语言在学术界、工业界以及公共部门得到了广泛应用。它是法国中等教育的官方编程语言，也是美国大学中最普遍教授的编程语言（Ministère de l’Éducation Nationale et de la Jeunesse 2018; Guo 2014）。如果你对用Python学习数据处理感到不适，请放心，提高你的Python熟练度很可能是值得的。在本书中，我们不专注于学习编程本身；相反，我们希望强调量化方法如何能够在人文学科研究的特定背景下得到有意义的应用。本书聚焦于文本数据分析，因为该领域已有数十年的研究积累，且当前研究依然充满活力。尽管在音乐、音频和图像分析领域涌现出了许多新的研究机会，但它们超出了本书的范围（参见例如Clarke and Cook 2004; Tzanetakis et al. 2007; Cook 2013; Clement and McLaughlin 2016）。所有章节都始终围绕真实世界的数据集展开，旨在说明量化数据分析如何能在解决人文学科相关研究问题中发挥超越辅助工具的作用。

### 1.2 本书概览

本书分为两部分。第一部分涵盖了收集、清洗、表示和转换文本及表格数据的基本技术。这些技术有时被称为“数据处理”，是使用量化方法从数据中提取有意义洞察的任何努力的先决条件。第一部分的四章为读者阅读本书第二部分的数据分析内容做好了准备。为了展示一个完整的数据分析流程，本章对历史烹饪书籍进行了探索性数据分析。简而言之，我们演示了完整数据分析所需的步骤，以及Python如何简化这些步骤的应用。在勾勒出量化数据分析的主要组成部分之后，我们在第二章退一步来描述数据收集和交换的基本技术。本章围绕一个案例研究展开，即提取和可视化莎士比亚《哈姆雷特》中角色的社交网络，详细介绍了不同的数据交换模型，以及如何使用Python来有效地收集、读取和存储不同的数据格式，如CSV、JSON、PDF和XML。第三章建立在第二章的基础上，聚焦于如何表示文本以便进一步分析（例如文档比较）的问题。允许此类比较的一种强大表示形式是所谓的“向量空间模型”。本章详细介绍了如何从文本文档中提取的词频来构建文档-词项矩阵。为了说明向量空间模型的潜力和优势，本章分析了大量古典法国戏剧语料库，并展示了这种表示方法如何用于量化评估文本和亚体裁之间的相似性和距离。虽然例如在文学研究、历史学和民俗学中的数据分析通常专注于文本文档，但后续分析往往需要处理和分析表格数据。第一部分的最后一章（第四章）详细介绍了如何使用流行的数据分析库“Pandas”来处理此类表格数据。本章以儿童命名实践的历时发展为中心，演示了如何高效地利用Pandas来量化描述和可视化命名的长期变迁。第一部分涵盖的所有主题，对于之前有过一些编程经验的读者来说都应该易于理解。

第二部分展示了使用Python进行数据分析的更详细和精细的例子。建立在第四章知识的基础上，第二部分的第一章（第五章）使用Pandas库对一份关于文学阅读和古典音乐欣赏的问卷调查结果进行统计描述。本章详细介绍了重要的汇总统计量，使我们能够分析例如不同群体之间的回答差异是否可以归因于某些人口统计学差异。第五章为第六章介绍概率知识铺平了道路。本章围绕《联邦党人文集》中几篇论文作者身份存疑的经典案例展开，演示了如何应用概率论，特别是贝叶斯推断，来阐明这个至今仍引人入胜的案例。第七章讨论了使用Python创建地理地图的一系列基础技术。本章分析了一个描述美国内战期间重要战役的数据集。通过运用叙事制图技术，本章深入剖析了战争的轨迹。在这段简短的插曲之后，第八章回到了作者身份存疑的主题，提供了关于建模作者写作风格的常用和关键技术的更详细、更全面的概述。本章旨在复现一项围绕十二世纪一场具有挑战性的作者身份争议的文体计量分析。基于一系列不同的文体计量技术（包括Burrows’s Delta、凝聚层次聚类和主成分分析），本章说明了量化方法如何有助于将关于文档真实性的直觉客观化。第二部分的最后一章（第九章）将前面的章节联系起来，并挑战读者整合所学的数据分析技术，并将其应用于一个关于美国最高法院判决趋势的案例。本章详细介绍了混合成员模型或“主题模型”，并运用这些模型来揭示最高法院决策中的主题变迁。请注意，第二部分的不同章节对读者的背景准备有不同的假设。例如，关于作者身份存疑的第六章，对于那些对概率和统计有一定了解的读者来说可能会更容易一些。每一章开头都会讨论所假设的背景知识。

### 1.3 相关书籍

我们的专著旨在填补该领域的一个特定空白，即提供一个连贯的、专著篇幅的讨论，阐述如何在人文学科中使用Python进行数据分析。为了管理读者的期望，我们认为有必要说明本书希望如何定位自身，与该领域一些不可避免地与之交叉和重叠的现有文献相区别的。为了简洁起见，我们仅限于讨论更近期的著作。首先需要强调的是，除了传统专著之外的其他资源，在围绕人文学科量化研究的社区中也扮演着至关重要的角色。例如（多语言）网站《The Programming Historian》，${ }^{1}$它是一个教程平台，提供丰富多样的入门课程，针对特定的数据分析技能（Afanador-Llach et al. 2019）。

对Python的关注使我们的工作与许多近期使用编程语言R的教科书区别开来（R Core Team 2013）。R是一个稳健且成熟的脚本平台，主要面向统计学家，也用于社会科学和人文学科。Wickham and Grolemund (2017)提供了使用R进行数据分析的通用入门介绍。也可以参考Jockers (2014)或Arnold and Tilton (2015)，它们的目标读者是人文学者。与之有些相关的还有两本关于语料库语言学和计量语言学的优秀教科书：Baayen (2008) 和 Gries (2013)，但它们对于语言学之外的受众来说可能不易理解。此外，还有一些关于Python数据分析的优秀通用入门书籍，例如McKinney (2017)和Vanderplas (2016)。这些手册本身是宝贵的资源，但它们的缺点在于并非专门针对人文学者。我们本书对人文学科数据分析的专注，显然使其与这些教科书区分开来——尽管读者在后续阶段可能会发现参考它们是有用的。

### 1.4 如何使用本书

本书采用实践方法，其中对量化方法和分析的描述与解释，与具体的编程代码实现交替进行。我们坚信，这种动手实践的方法能够促进学习过程，使研究人员能够将新获得的知识应用并采纳到自己的研究问题中。虽然我们通常假设一个线性的阅读顺序，但所有章节的构造都使得它们*可以*独立阅读，代码示例也不依赖于前面章节的实现。因此，熟悉例如数据交换或操作表格数据等原则和技术的读者，可以放心地跳过第二章和第四章。

本章的剩余部分，就像本书的所有章节一样，包含了Python代码，你应该能够在你的计算环境中执行这些代码。这里呈现的所有代码都假设你的计算环境满足基本要求：即在Linux、macOS或Microsoft Windows系统上安装了Python（版本3.6或更高）。一个

${ }^{1}$ https://programminghistorian.org/.



Python 可以从 Python 软件基金会²获取，也可以通过操作系统的包管理器获取（例如，基于 Debian 的 Linux 系统上的 `apt`，或 macOS 上的 `brew`）。Python 新手可能希望安装 Anaconda³ Python 发行版，它捆绑了本书中使用的大多数 Python 包。我们特别建议 macOS 和 Windows 用户使用此发行版。

#### 1.4.1 你应该知道什么

如前所述，这不是一本从零开始教授编程的书，我们假设读者已经具备一些关于编程和 Python 的基本知识。然而，我们不要求读者已经精通这门语言。一个相对简短的编程和 Python 入门介绍就足以跟上进度（例如，参见 Matthes 2016 的 *Python Crash Course*）。以下代码块作为对一些重要编程原则和 Python 方面的复习。同时，它们也让你测试自己是否对 Python 有足够的了解来开始阅读本书。我们建议你将这些示例以及本书其余部分的所有代码块在所谓的“Jupyter notebooks”（参见 https://jupyter.org/）中执行。Jupyter notebooks 提供了一个执行代码、编写笔记和创建可视化的绝佳环境。本书中的代码被分配了 DOI 10.5281/zenodo.3563075，可以从 https://doi.org/10.5281/zenodo.3563075 下载。

##### 变量

首先，你应该知道变量是使用赋值运算符 `=` 定义的。例如，要定义变量 x 并将值 100 赋给它，我们这样写：

```
x = 100
```

数字，例如 1、5 和 100，被称为整数，在 Python 中的类型为 `int`。带有小数部分的数字（例如 9.33）的类型为 `float`。字符串数据类型（`str`）通常用于表示文本。字符串可以用多种方式表示：它们可以用单引号或双引号括起来。例如：

```
saying = "It's turtles all the way down"
```

##### 序列索引

从本质上讲，Python 字符串是字符序列，其中字符是长度为一的字符串。像字符串这样的序列可以被索引以检索其中的任何组成字符。例如，要检索上面定义的字符串的第一个字符，我们这样写：

```
print(saying[0])
```

```
I
```

请注意，与许多其他编程语言一样，Python 从零开始计数，这就是为什么字符串的第一个字符使用数字 0 索引的原因。我们使用函数 `print()` 将检索到的值打印到屏幕上。

##### 循环

你还应该了解“循环”的概念。循环涉及一系列 Python 指令，这些指令会重复执行，直到满足特定条件。例如，我们可能循环（或有时称为迭代）字符串中的字符，并将每个字符打印到屏幕上：

```
string = "Python"
for character in string:
    print(character)
```

```
P
y
t
h
o
n
```

##### 列表

字符串是字符序列。Python 提供了许多其他序列类型，允许我们存储不同的数据类型。最常用的序列类型之一是列表。列表具有与字符串类似的属性，但允许我们在其中存储任何类型的数据：

```
numbers = [1, 1, 2, 3, 5, 8]
words = ["This", "is", "a", "list", "of", "strings"]
```

我们可以使用与字符串相同的语法来索引和切片列表：

```
print(numbers[0])
print(numbers[-1])  # 使用 -1 检索序列中的最后一项
print(words[3:])  # 使用切片语法检索子序列
```

```
1
8
['list', 'of', 'strings']
```

##### 字典和集合

字典（`dict`）和集合（`set`）在 Python 中是无序的数据类型。字典由条目或“键”组成，每个键都持有一个值：

```
packages = {
    'matplotlib': 'Matplotlib is a Python 2D plotting library',
    'pandas': 'Pandas is a Python library for data analysis',
    'scikit-learn': 'Scikit-learn helps with Machine Learning in Python'
}
```

字典中的键是唯一的且不可变。要查找给定键的值，我们使用该键“索引”字典，例如：

```
print(packages['pandas'])
```

```
Pandas is a Python library for data analysis
```

集合表示唯一、不可变对象的无序集合。例如，以下代码块定义了一个字符串集合：

```
packages = {"matplotlib", "pandas", "scikit-learn"}
```

##### 条件表达式

我们预计你熟悉条件表达式。Python 提供了 `if`、`elif` 和 `else` 语句，用于条件执行某些代码行。例如，假设我们想打印列表中所有包含字母 i 的字符串。以下代码块中的 `if` 语句*在循环中的当前字符串包含字符串 i 的条件下*执行打印函数：

```
words = ["move", "slowly", "and", "fix", "things"]
for word in words:
    if "i" in word:
        print(word)
```

```
fix
things
```

##### 导入模块

Python 通过其标准库中的模块提供了大量的额外功能。<sup>4</sup> 我们假设你知道“导入”模块和包的概念，以及如何使用新导入的功能。例如，要导入模块 `math`，我们这样写：

```
import math
```

`math` 模块提供了对各种数学函数的访问，例如 `log()`（用于计算数字的自然对数）和 `sqrt()`（用于计算数字的平方根）。这些函数可以如下调用：

```
print(math.log(2.7183))
print(math.sqrt(2))
```

```
1.0000066849139877
1.4142135623730951
```

##### 定义函数

除了使用内置函数和从模块导入的函数外，你还应该能够定义自己的函数（或者至少能识别函数定义）。例如，以下函数接受一个字符串列表作为参数，并返回以子字符串 *ing* 结尾的字符串数量：

```
def count_ing(strings):
    count = 0
    for string in strings:
        if string.endswith("ing"):
            count += 1
    return count

words = [
    "coding", "is", "about", "developing", "logical", "event", "sequences"
]
print(count_ing(words))
```

```
2
```

##### 读写文件

你还应该具备读取文件的基本知识（尽管我们将在第 2 章详细讨论这一点）。下面给出一个示例，我们读取文件 `data/aesop-wolf-dog.txt` 并将其内容打印到屏幕上：

```
f = open("data/aesop-wolf-dog.txt")  # 打开一个文件
text = f.read()  # 读取文件内容
f.close()  # 关闭文件连接
print(text)  # 打印文件内容
```

```
THE WOLF, THE DOG AND THE COLLAR A comfortably plump dog happened to run into a wolf. The wolf asked the dog where he had been finding enough food to get so big and fat. 'It is a man,' said the dog, 'who gives me all this food to eat.' The wolf then asked him, 'And what about that bare spot there on your neck?' The dog replied, 'My skin has been rubbed bare by the iron collar which my master forged and placed upon my neck.' The wolf then jeered at the dog and said, 'Keep your luxury to yourself then! I don't want anything to do with it, if my neck willThe request was rejected because it was considered high risk



#### 1.4.3 练习

每章末尾都有一系列难度递增的练习。首先是“简单”练习，用于复习本章的一些基本概念和编程技巧。接下来是“中等”练习，要求你深入理解本章所学知识。最后是“挑战”练习，旨在激励你更进一步，将本章概念应用于新的问题和数据集。首次学习时可以跳过某些练习，稍后再回过头来做，但我们建议最终完成所有练习，因为这是确保理解材料的最佳方式。

### 1.5 美国烹饪史的探索性数据分析

本章剩余部分将进行简单的探索性数据分析，作为后续章节的入门介绍。“探索性数据分析”这一术语源自数学家约翰·图基，他将其描述为一种鼓励使用简单统计方法和图形表示来探索数据集的研究方法或途径。这些探索性分析旨在获取关于特定领域的全新视角、见解和假设。探索性数据分析是一个广为人知的术语，图基（有意）将其模糊地描述为“不需要概率、显著性或置信度”的分析，且“具有主动的敏锐性而非被动描述性，真正强调对意外发现的重视”（参见 Jones 1986）。因此，在探索性数据分析中，选择何种技术应用具有很大的自由度。本章将介绍若干常用的探索性技术（例如绘制原始数据、绘制简单统计量、组合图表），所有这些技术都旨在帮助我们发现模式和规律。

作为研究对象，我们将分析一个包含七十六本烹饪书的数据集——*Feeding America: The Historic American Cookbook*（《滋养美国：美国历史烹饪书》）。烹饪书对于人文学者、历史学家和社会学家具有特殊意义，因为它们是洞察一个文化物质和经济图景的重要“透镜”（参见 J. Mitchell 2001; Abala 2012）。*Feeding America*合集由密歇根州立大学图书馆特藏部（2003）编纂，收录了美国烹饪史的代表性样本，时间跨度从十八世纪末到二十世纪初。该合集中最古老的烹饪书是阿米莉亚·西蒙斯1796年所著的《美国烹饪术》，据信这是第一本由美国人在美国本土撰写并*在美国*出版的烹饪书。虽然西蒙斯著作中的许多食谱大量借鉴了以英国为主的烹饪传统，但它最为人所知的是引入了玉米等美国本土食材。需要注意的是，几乎所有这些烹饪书都由女性撰写；直到二十世纪末，男性才开始进入烹饪书领域。在1861年美国内战爆发之前，烹饪书的出版量急剧增加，美国几乎所有大城市都有出版商。内战后的岁月里，印刷版烹饪书的数量出现了第二次增长，有趣的是，由于1880年代“新移民”（例如来自意大利和俄罗斯的天主教徒和犹太移民）的影响，这些烹饪书显示出越来越明显的外国烹饪传统的影响。一个明显的例子是合集中最年轻的烹饪书，由伯莎·伍德于1922年撰写，正如伍德在序言中所述，“旨在将其他民族的食物与美国人的食物在健康方面进行比较”。二十世纪初的各种重大事件，如第一次世界大战和大萧条，也在美国烹饪发展史上留下了各自的印记（关于Feeding America项目和美国烹饪史的更详细深入讨论，请参见 Longone 的著作）。

尽管这简要概述必然不够完整，但它已经突显了美国烹饪历史的复杂性。本章的主要目标是通过运用一系列探索性数据分析技术，揭示一些重要的烹饪发展。具体而言，我们将探讨以下两个研究问题：

1.  在十九世纪，哪些食材不再流行，哪些变得受欢迎？
2.  我们能否在Feeding America烹饪书合集中观察到移民浪潮的影响？

我们的语料库——Feeding America烹饪书数据集——由七十六个以XML编码的文件组成，包含“食谱类型”、“食材”、“计量单位”和“烹饪器具”的标注。由于处理XML是一个复杂的话题（将在第2章介绍），我们将使用一个更简单的、经过预处理的逗号分隔版本，以便我们专注于使用Python进行探索性数据分析的基础。本章将介绍一些用于在Python中进行数据分析的重要库和包。虽然我们将涵盖足以理解所有Python代码的内容，但我们将略过相当多的理论和技术细节。我们请您不必过于担心这些细节，因为它们将在后续章节中得到更系统和严谨的解释。

### 1.6 使用表格数据进行烹饪

Python数据分析库（Pandas）是最受欢迎和著名的Python（表格）数据操作和数据分析库。它集成了众多功能，旨在使数据分析高效、快速且便捷。因此，该库特别适合探索性数据分析。本章仅会触及Pandas众多功能的冰山一角，关于该库的详细内容，请参阅第4章。让我们首先导入Pandas库并将烹饪书数据集读入内存：

```python
import pandas as pd

df = pd.read_csv("data/feeding-america.csv", index_col='date')
```

如果这段代码看起来有些晦涩，请放心：我们将逐步引导您。第一行导入了Pandas库。我们使用别名pd进行导入（理解为“将pandas库导入为pd”）。导入库后，我们使用pandas.read_csv()函数加载烹饪书数据集。read_csv()函数接受一个字符串参数，该参数表示烹饪书数据集的文件路径。该函数返回一个所谓的DataFrame对象，由列和行组成——很像一个电子表格。然后，这个数据框被存储在变量df中。

要检查返回数据框的前五行，我们调用其head()方法：

```python
df.head()
```

| date | book_id | ethnicgroup | recipe_class    | region | ingredients                                                          |
|------|---------|-------------|-----------------|--------|----------------------------------------------------------------------|
| 1922 | fofb.xml | mexican    | soups           | ethnic | chicken;green pepper;rice;salt;water                                 |
| 1922 | fofb.xml | mexican    | meatfishgame    | ethnic | chicken;rice                                                         |
| 1922 | fofb.xml | mexican    | soups           | ethnic | allspice;milk                                                        |
| 1922 | fofb.xml | mexican    | fruitvegbeans   | ethnic | breadcrumb;cheese;green pepper;pepper;sar...                        |
| 1922 | fofb.xml | mexican    | eggscheesedairy | ethnic | butter;egg;green pepper;onion;parsley;pepper;s...                    |

数据集中的每一行代表来自七十六本烹饪书中的一本中的一个食谱，并提供有关其来源、族群、食谱类别、地区以及制作食谱所需食材等信息。每一行都有一个索引号，由于我们加载数据时使用了index_col='date'，因此该索引号与食谱所在烹饪书的出版年份相同。

为了开始我们的探索性数据分析，让我们首先从数据集中提取一些基本统计信息，从合集中的食谱数量开始：

```python
print(len(df))
```

```
48032
```

len()函数是一个内置的通用函数，用于计算不同类型集合（如字符串、列表和集合）的长度或大小。食谱

根据不同的食谱类别进行分类，例如“汤类”、“面包与甜点”和“蔬菜菜肴”。要获取所有食谱类别的列表，我们访问`recipe_class`列，随后对该列调用`unique()`函数：

```python
print(df['recipe_class'].unique())
```

```
[
    'soups'
    'meatfishgame'
    'fruitvegbeans'
    'eggscheesedairy'
    'breadsweets'
    'beverages'
    'accompaniments'
    'medhealth'
]
```

这八种食谱类别中，有些出现的频率高于其他类别。为了了解这些类别的频率分布，我们使用`value_counts()`方法，该方法统计每个唯一值出现的次数。同样，我们首先使用`df['recipe_class']`检索`recipe_class`列，然后在该列上调用`value_counts()`方法：

```python
df['recipe_class'].value_counts()
```

```
breadsweets              14630
meatfishgame             11477
fruitvegbeans             7085
accompaniments            5495
eggscheesedairy           4150
soups                     2631
beverages                 2031
medhealth                  533
```

该表显示，“面包与甜点”是最常见的食谱类别，其次是“肉类、鱼类和野味”食谱，以此类推。绘制这些数值就像在`value_counts()`返回的Series对象上调用`plot()`方法一样简单（见图1.1）。在下面的代码块中，我们将参数`kind`设置为`'bar'`以创建条形图。所有条形的颜色设置为第一个默认颜色。为了使图表略显美观，我们将条形宽度设置为0.1：

```python
df['recipe_class'].value_counts().plot(kind='bar', color="C0", width=0.1)
```

我们继续探索数据。在研究关于食材流行度变化的首个问题之前，了解数据在时间上的分布情况至关重要。以下代码绘制了集合中每个记录年份的食谱数量（见图1.2）。请密切关注井号后的注释：

![](img/cae2854033051047b827a2ff337bc3c4_31_0.png)

图1.1. 八种最常见食谱类别的频率分布。

![](img/cae2854033051047b827a2ff337bc3c4_31_1.png)

图1.2. 集合中每个记录年份的食谱数量。

```python
import matplotlib.pyplot as plt

grouped = df.groupby('date')  # 将同一年的所有行分组
recipe_counts = grouped.size()  # 计算每组的大小
recipe_counts.plot(style='o', xlim=(1810, 1930))  # 绘制组大小
plt.ylabel("number of recipes")  # 为Y轴添加标签
plt.xlabel("year of publication")  # 为X轴添加标签
```

这里，`groupby()`将同一年的所有行分组到单独的数据框中。然后，通过调用`size()`提取这些组的大小（即特定年份记录的食谱数量）。最后，通过调用`plot()`绘制这些原始计数。（注意，我们将样式设置为‘o’以绘制点而不是线。）虽然无法辨别出明确的趋势，但对图表的目视检查似乎暗示食谱数量逐年略有增加——但进一步的分析将不得不确认我们可能观察到的任何趋势是否真实。

### 1.7 美国烹饪史中的风味趋势

在探索了数据集的一些基础方面之后，我们可以开始第一个研究问题：我们能否观察到某些食材使用随时间变化的某些趋势？“ingredients”列提供了每个食谱的食材列表，每个食材用分号分隔。我们将这些食材列表转换为一种更方便的格式，以便更容易地绘制它们随时间的使用频率。下面，我们首先使用`str.split(';')`将食材字符串分割成实际的Python列表。接下来，我们将同一年的所有食谱分组，并使用`sum()`合并它们的食材列表。通过在下一步应用`Series.value_counts()`，我们获得了每年的食材频率分布。为了确保食材频率的任何增加不是仅仅由于食谱数量增加造成的，我们应该通过将每个食材计数除以每年的记录食谱数量来进行归一化。这在最后一行完成。

```python
#### 将食材字符串分割成列表
ingredients = df['ingredients'].str.split(';')
#### 将同一年的所有行分组
groups = ingredients.groupby('date')
#### 合并同一年的列表
ingredients = groups.sum()
#### 计算每年的计数
ingredients = ingredients.apply(pd.Series.value_counts)
#### 归一化计数
ingredients = ingredients.divide(recipe_counts, 0)
```

这些代码行相当复杂。但别担心：现阶段没有必要理解所有细节（完成第4章后会变得更容易）。生成的数据框由代表集合中特定年份的行和代表单个食材的列组成（这种格式将在第3章中重新讨论）。这使我们能够方便地提取、操作和绘制单个食材的时间序列。调用`head()`方法允许我们检查新数据框的前五行：

```python
ingredients.head()
```

| date | butter | salt | water | flour | ... | avocado | rock cod fillet |
|---|---|---|---|---|---|---|---|
| 1803 | 0.57 | 0.44 | 0.41 | 0.35 | ... | nan | nan |
| 1807 | 0.36 | 0.35 | 0.40 | 0.22 | ... | nan | nan |
| 1808 | 0.53 | 0.37 | 0.39 | 0.35 | ... | nan | nan |
| 1815 | 0.40 | 0.32 | 0.32 | 0.43 | ... | nan | nan |
| 1827 | nan | 0.07 | 0.60 | nan | ... | nan | nan |

| date | lime | yeast | dried flower |
|---|---|---|---|
| 1803 | nan | nan | nan |
| 1807 | nan | nan | nan |
| 1808 | nan | nan | nan |
| 1815 | nan | nan | nan |
| 1827 | nan | nan | nan |

使用食材数据框，我们将首先探索三种食材的使用情况，这些食材已被不同的烹饪历史学家讨论过：西红柿、泡打粉和肉豆蔻（例如，参见Kraig 2013）。随后，我们将使用它来采用一种数据驱动的探索技术，自动寻找可能随时间发生过某些变化的食材。

让我们从西红柿开始。虽然在整个19世纪都有种植和食用，但西红柿在19世纪早期的美国菜肴中并不常见。这种不喜欢的原因之一是西红柿被认为是有毒的，阻碍了它们在1900年代早期的广泛普及。在整个19世纪，西红柿只是逐渐变得更受欢迎，直到大约1880年，利文斯顿培育出一种新的西红柿品种，将西红柿转变为一种商业作物，并引发了一场真正的西红柿狂潮。乍一看，这些发展似乎反映在《Feeding America》食谱集的西红柿时间序列中（见图1.3）：

```python
ax = ingredients['tomato'].plot(style='o', xlim=(1810, 1930))
ax.set_ylabel("fraction of recipes")
ax.set_xlabel("year of publication")
```

这里，`ingredients['tomato']`从我们的食材数据框中选择“tomato”列。然后，这些列值被用于绘制时间序列图。为了突出此图中的上升趋势，我们可以添加一条“最小二乘线”作为参考。以下代码块实现了一个实用函数`plot_trend()`，它用这样的趋势线增强我们的时间序列图（见图1.4）：

![](img/cae2854033051047b827a2ff337bc3c4_34_0.png)

图1.3. 每年包含西红柿的食谱的相对频率。

![](img/cae2854033051047b827a2ff337bc3c4_34_1.png)

图1.4. 每年包含西红柿的食谱的相对频率，并附有拟合趋势线。

```python
import scipy.stats
```

```python
def plot_trend(column, df, line_color='grey', xlim=(1810, 1930)):
    slope, intercept, _, _, _ = scipy.stats.linregress(
        df.index, df[column].fillna(0).values)
    ax = df[column].plot(style='o', label=column)
    ax.plot(
        df.index,
        intercept + slope * df.index,
        '--',
        color=line_color,
        label='_nolegend_')
    ax.set_ylabel("fraction of recipes")
    ax.set_xlabel("year of publication")
    ax.set_xlim(xlim)
```

```python
plot_trend('tomato', ingredients)
```

函数`plot_trend()`的最后几行绘制了趋势线。为此，它使用了Python的绘图库Matplotlib，我们在本章前一段时间导入了它。该图表说明了为什么添加趋势线通常很有用。虽然单个数据点似乎表明频率增长相对较强，但趋势线实际上暗示了一种更渐进、更保守的增长。

另一个经历有趣发展的食材例子是泡打粉。下面的图表显示了泡打粉的使用在1880年左右迅速增加，这距离英国化学家阿尔弗雷德·伯德发现第一种现代泡打粉版本仅过了四十年。泡打粉的使用方式类似于酵母，但被认为更好，因为它作用更快。这种提高的烹饪效率的好处反映在19世纪末泡打粉的快速流通上：

```python
plot_trend('baking powder', ingredients)
plot_trend('yeast', ingredients)
plt.legend()  # 为图表添加图例
```

图1.5中的图表显示了两个明显的趋势：（i）酵母使用量在19世纪早期逐渐减少，（ii）随后泡打粉的兴起取代了酵母在美国厨房中的地位。

作为最后一个例子，我们探讨了肉豆蔻的使用。肉豆蔻是一种相对较小的棕色种子，是一个有趣的案例，因为它有着相当引人注目的历史。这种种子被认为非常有价值，以至于在1667年的《布雷达条约》中，荷兰人愿意用曼哈顿交换小小的鲁恩岛（印度尼西亚班达群岛的一部分），随后在垄断其种植的过程中，鲁恩岛的当地居民被荷兰殖民者残忍地屠杀。在19世纪早期，肉豆蔻仍然极其昂贵，同时在美国烹饪中也非常受欢迎和时尚。然而，在整个19世纪，肉豆蔻逐渐在美国厨房中失宠，为其他精致（且昂贵）的调味品腾出了空间。图中的



### 1.8 美国烹饪的大熔炉

在更好地了解烹饪原料使用方面的一些重要变化之后，我们转向第二个研究问题：我们能否在《*Feeding America*》食谱集中观察到移民浪潮的*影响*？十九世纪的美国经历了多次移民浪潮。尽管前三十年的移民相对较少，但大规模移民始于1830年代，来自英国、爱尔兰和德国的人们开始涌入。其他移民里程碑包括1848年的《瓜达卢佩-伊达尔戈条约》，该条约赋予超过7万墨西哥居民美国公民身份，以及从1880年代左右开始的“新移民”，数以百万计的（主要是）欧洲人踏上了前往美国的漫长旅程（参见，例如，Themstrom、Orlov和Handlin 1980）。在本节中，我们将探讨这三波移民潮是否在《*Feeding America*》食谱集中留下了印记。

《*Feeding America*》数据集的编纂者为大量食谱的族裔来源提供了高质量的注释。这些信息存储在我们上一节定义的`df`数据框的“ethnicgroup”列中。⁶ 我们将首先研究这些注释在多大程度上可以帮助我们识别外国烹饪传统的（增长）影响。为了获得数据中不同族裔群体及其分布的概览，我们使用`value_counts()`方法构建了一个频率表：

⁶ 在《*Feeding America*》数据中，“ethnicgroup”变量取值之一为“oriental”（东方的）。“Oriental”一词在当今的大学环境中不太可能遇到，除非你恰好在伦敦的亚非学院学习，或者在巴伐利亚州立图书馆的“东欧、东方和亚洲阅览室”查阅书籍。正如这些例子所暗示的，这个术语在西方殖民主义的语境之外意义不大。在其有影响力的论述中，萨义德（Said, 1978）认为，“东方”是一套被构建的表征，它构成并限制了关于生活在西欧和北美之外人群的论述（Young 1990, ch. 7）。

这里需要注意一点，虽然$\chi^2$使我们能够估计某些食材的“关键性”，但它并没有告诉我们这种效应的方向，即某个特定食材对其中一个还是两个集合都具有显著性。接下来，我们将通过创建一个简单但信息丰富的可视化图表（灵感来自Kessler 2017）来探索效应的方向。该可视化是一个简单的散点图，其中X轴代表食材在内战后时代的频率，Y轴代表战前的频率。让我们先创建图表；然后我们将解释如何阅读和解读它。

```python
#### 步骤1：计算每年食材的累计数量
counts = df['ingredients'].str.split(';').groupby('date').sum().apply(
    pd.Series.value_counts).fillna(0)

#### 步骤2：构建战前和战后年份的频率排名
pre_cw = counts[counts.index < 1864].sum().rank(method='dense', pct=True)
post_cw = counts[counts.index > 1864].sum().rank(method='dense', pct=True)

#### 步骤3：合并战前和战后的数据框
rankings = pd.DataFrame({
    'Pre-Civil War': pre_cw,
    'Post-Civil War': post_cw
})

#### 步骤4：生成图表
fig = plt.figure(figsize=(10, 6))
```

图1.7. 散点图显示了内战前后时代具有显著性的食材。

```python
plt.scatter(
    rankings['Post-Civil War'],
    rankings['Pre-Civil War'],
    c=rankings['Pre-Civil War'] - rankings['Post-Civil War'],
    alpha=0.7)

#### 添加20种最具显著性食材的注释
for i, row in rankings.loc[keyness.head(20).index].iterrows():
    plt.annotate(i, xy=(row['Post-Civil War'], row['Pre-Civil War']))

plt.xlabel("Frequency rank Post-Civil War")
plt.ylabel("Frequency rank Pre-Civil War")
```

这些代码行相当复杂。同样，如果你不完全理解也不必担心。你不需要完全理解。创建图1.7所示的图表涉及以下四个步骤。首先，我们构建一个包含未归一化食材计数的数据框，列出食谱集中每种食材在每年出现的频率（步骤1）。在第二步中，我们将计数数据框拆分为战前和战后数据框，计算每个时代食材的累计计数，并最终根据食材的累计计数创建排名列表。在第三步中，战前和战后的数据框被合并为排名数据框。剩下的代码行（步骤4）生成实际的图表，这涉及调用pyplot.scatter()来创建散点图，以及一个循环来为最具显著性的前二十种食材添加标签注释（pyplot.annotate()）。

图表的解读如下：在右上角，我们找到战前战后都频繁使用的食材。在两个时代都很少使用的食材位于左下角。更有趣的食材位于左上角和右下角附近。这些食材要么是战前频繁使用但战后很少使用（左上角），要么相反（右下角）。利用这些信息，我们可以对先前计算的关键性数字进行更详细的解读，并观察到像pearlash（珍珠灰）、saleratus（发酵粉）、rice water（米汤）和loaf sugar（块糖）这样的食材在战前具有显著性，而橄榄油、泡打粉和香草则在更现代的时期具有显著性。我们留给你去尝试不同的时间范围设置以及突出显示更多关键食材。这里展示的简要分析和技术旨在展示执行简单探索性数据分析的优势，通过它我们可以评估和确认现有的假设，并可能提出新的问题和进一步研究的方向。

$\chi^2$检验统计量识别出肉豆蔻是区分两个时代最明显的食材（与其在文献中描述的受欢迎程度下降相符）。肉豆蔻皮（mace）是由肉豆蔻的红色种子制成的香料，因此，它在最具显著性食材排名中也位居前列也就不足为奇了。另一个有趣的组合是泡打粉和pearlash。我们之前将酵母的衰落与泡打粉的兴起联系起来，但没有将pearlash纳入图景。尽管如此，这样做是合理的，因为pearlash（或*碳酸钾*）可以被认为是第一种化学膨松剂。当与酸（例如柑橘）结合时，pearlash会发生化学反应，产生二氧化碳副产品，使产品变得松软。Pearlash的引入通常归功于美国第一本食谱的作者，即前面提到的阿米莉亚·西蒙斯（Amelia Simmons）。

```python
from sklearn.feature_selection import chi2

#### 将索引转换为标签列表，其中每个标签指示一行数据是来自内战前还是内战后：
labels = [
    'Pre-Civil War' if year < 1864 else 'Post-Civil War'
    for year in ingredients.index
]
#### 用零替换缺失值（.fillna(0)），
#### 并计算chi2统计量：
keyness, _ = chi2(ingredients.fillna(0), labels)
#### 将keyness值转换为Series，并按降序排序：
keyness = pd.Series(
    keyness, index=ingredients.columns).sort_values(ascending=False)
```

检查keyness系列的前几项可以让我们概览最能清晰区分战前和战后时代的$n$种食材：

```python
keyness.head(n=10)
```

| Ingredient      | Keyness |
|----------------|---------|
| nutmeg         | 1.07    |
| rice water     | 1.06    |
| loaf sugar     | 1.06    |
| mace           | 0.96    |
| pearlash       | 0.76    |
| lemon peel     | 0.69    |
| baking powder  | 0.61    |
| soda           | 0.59    |
| vanilla        | 0.53    |
| gravy          | 0.45    |

虽然可视化并观察上述趋势肯定很有趣，但上面给出的例子是文献中众所周知的案例。然而，探索性数据分析的真正有趣目的是发现*新的*模式和规律，揭示*新的*问题和假设。因此，采用一种不依赖于该主题现有知识的方法对于探索性分析来说会更有趣。

例如，这样一种方法是衡量某些词语在文集中的“独特性”或“关键性”。我们可以，例如，衡量哪些食材对来自美国北部各州的食谱具有显著性，与那些源自南部各州的食谱相比。同样，我们可能感兴趣的是，在食谱食材方面，是什么区分了内战后时代与战前时代。衡量“独特性”需要对独特性的含义进行定义和形式化。一个著名且常用的衡量词语关键性的定义是皮尔逊的$\chi^2$检验统计量，它估计某个观察到的差异（例如，番茄在内战前后的使用频率）是偶然结果的可能性。机器学习库scikit-learn$^5$在函数chi2()中实现了这个检验统计量。下面，我们演示如何使用此函数来发现区分内战前时代与战后时代的食材：

$^5$http://scikit-learn.org/stable/.

图1.6显示了十九世纪美国烹饪中肉豆蔻使用量的明显衰减，这与烹饪历史中的这些叙述性描述一致：

```python
plot_trend('nutmeg', ingredients)
```

图1.5. 每年包含泡打粉和酵母的食谱的相对频率。



### 1.9 进一步阅读

在本章中，我们介绍了探索性数据分析这一广泛主题，并将其应用于十九世纪美国历史食谱集的分析。上述分析旨在展示，计算基本统计数据和生成基础可视化图表对于构建对特定数据集的直觉至关重要；并且，当策略性地使用时，它们有助于形成新的假设和研究问题。能够进行此类探索性练习，对于任何数据分析师来说都是一项关键技能，因为它有助于提升和掌握数据清洗、数据操作和数据可视化技能。探索性数据分析是验证数据集中的某些假设并识别特定模式的关键第一步，这将加深对研究问题的理解，并有助于评估解决该问题所需的方法论。除了（初步）回答了一系列研究问题外，本章的探索性分析无疑也遗留了许多未解决的重要问题，同时提出了各种新的问题。在接下来的章节中，我们将介绍一系列统计和机器学习模型，利用它们可以更系统、更严格、更具批判性地处理这些问题和议题。因此，我们能在本章给出的最重要的进一步阅读指南就是直接进入后续章节。

```python
df['ethnicgroup'].value_counts(dropna=False).head(10)
```

| ethnicgroup | count |
| :--- | :--- |
| NaN | 41432 |
| jewish | 3418 |
| creole | 939 |
| french | 591 |
| oriental | 351 |
| italian | 302 |
| english | 180 |
| german | 153 |
| spanish | 123 |
| chinese | 66 |

来源未知的食谱值为NaN（代表“非数字”），默认情况下，`value_counts()`会排除NaN值。然而，了解那些来源未知或未分类的食谱数量会很有趣。为了将这些食谱纳入概览，将参数`dropna`设置为`False`。从上表可以清楚地看出，绝大多数食谱没有提供关于其族群来源的信息。排名靠前的已知族群包括犹太、克里奥尔、法国等。作为外来烹饪影响增加的一个简单指标，我们预计会观察到独特族群数量随时间推移而增加。图1.8中的图表似乎证实了这一预期，该图显示了每年被记录的不同族群的平均数量：

```python
grouped = df.groupby(level='date')
# compute the number of unique ethnic groups per year,
# divided by the number of books
n_groups = grouped['ethnicgroup'].nunique() / grouped['book_id'].nunique()
n_groups.plot(style='o')

# add a least squares line as reference
slope, intercept, _, _, _ = scipy.stats.linregress(
    n_groups.index,
    n_groups.fillna(0).values)

# create the plot
plt.plot(
    n_groups.index, intercept + slope * n_groups.index, '--', color="gray")
plt.xlim(1810, 1930)
plt.ylabel("Average number of ethnic groups")
plt.xlabel("Year of publication")
```

图1.8显示了每年族群数量的逐渐增加，在大约1830年、1850年、1880年和1900年出现了（小的）峰值。必须强调的是，这些结果并不能确凿地支持美国食谱中外来影响不断增加的假设，因为它很可能反映了我们相对较小的食谱数据集的伪影。然而，探索性数据分析的目的并非提供确凿的答案，而是为未来的研究指出可能有趣的路径。

![](img/cae2854033051047b827a2ff337bc3c4_42_0.png)

为了获得对图1.8所勾勒的发展趋势更详细的描述，让我们尝试聚焦于一些外来的烹饪贡献。我们将采用与之前类似的策略，使用关键性分析来找出区分标注了族群信息与未标注族群信息的食谱的食材。这里的“关键性”定义略有不同，是频率排名的差异。考虑图1.9所示的图表以及以下代码块中的不同编码步骤：

```python
# step 1: add a new column indicating for each recipe whether
#         we have information about its ethnic group
df['foreign'] = df['ethnicgroup'].notnull()

# step 2: construct frequency rankings for foreign and general recipes
counts = df.groupby('foreign')['ingredients'].apply(
    ';'.join).str.split(';').apply(pd.Series.value_counts).fillna(0)

foreign_counts = counts.iloc[1].rank(method='dense', pct=True)
general_counts = counts.iloc[0].rank(method='dense', pct=True)

# step 3: merge the foreign and general data frames
rankings = pd.DataFrame({
    'foreign': foreign_counts,
    'general': general_counts
})

# step 4: compute the keyness of ingredients in foreign recipes
# as the difference in frequency ranks
keyness = (rankings['foreign'] -
           rankings['general']).sort_values(ascending=False)

# step 5: produce the plot
fig = plt.figure(figsize=(10, 6))
plt.scatter(
    rankings['general'],
    rankings['foreign'],
    c=rankings['foreign'] - rankings['general'],
    alpha=0.7)

for i, row in rankings.loc[keyness.head(10).index].iterrows():
    plt.annotate(i, xy=(row['general'], row['foreign']))

plt.xlabel("Frequency rank general recipes")
plt.ylabel("Frequency rank foreign recipes")
```

该图是另一个散点图，突出了一些对标注了族群信息的食谱具有特色的食材。一些值得注意的食材包括橄榄油、大蒜、酱油（syou）和蛋黄酱。橄榄油和大蒜很可能都是由地中海移民进口的，而酱油（也称为soye）则是由华人新移民带来的。最后，虽然蛋黄酱是法国的发明，但它在美国的引入通常归功于理查德·海尔曼（Richard Hellmann），他于1903年从德国移民到纽约市。他的海尔曼蛋黄酱（Hellmann's Mayonnaise）及其标志性的蓝色缎带罐装在两次世界大战期间非常流行，并且至今仍然是美国的热门品牌。

总之，本文简要的分析足以促使我们进一步研究十九世纪美国历史移民浪潮与不断变化的烹饪传统之间的联系。研究表明，在整个十九世纪过程中，我们看到了独特食谱来源数量的逐渐增加，这与重要的移民里程碑事件相吻合。

#### 练习

##### 简单

- 1. 加载食谱数据集，并提取“region”列。打印数据集中独特区域的数量。
- 2. 使用同一个“region”列，生成数据中各区域的频率分布。
- 3. 创建一个条形图，展示数据集中标注的不同区域。

##### 中等

- 1. 使用函数`plot_trend()`为你自己选择的三种或更多食材创建时间序列图。
- 2. 回到第1.7节。创建一个条形图，展示战前和战后时代最具特色的十种食材，使用皮尔逊卡方检验统计量作为关键性度量。
- 3. 发酵粉的发明提高了烹饪效率。发酵粉使用量的增加与描述蛋糕、甜食和面包的食谱数量之间是否存在关系？（后者食谱在原始数据的recipe_class列中值为"breadsweets"。）生成两个时间序列图：一个是涉及发酵粉作为原料的食谱的绝对数量，另一个是绘制"breadsweets"食谱随时间变化的绝对数量。

##### 挑战

- 1. 使用代码生成第1.7节的散点图，并尝试不同的时间框架设置，以找出其他时期的特色词汇。例如，你能将二十世纪的食谱与十九世纪的食谱进行比较吗？
- 2. 改编第1.8节的散点图代码，找出两个特定族群的特色食材。（例如，你可以对比犹太烹饪和克里奥尔烹饪传统中的典型食材。）这些结果与图1.9有何不同？（提示：对于这个练习，你可以简单地改编本章最后的代码块，并使用其中提出的关键性度量的简化版本。）
- 3. 使用“region”列创建散点图，比较美国东北部与中西部使用的特色食材。为了增加难度，你可以使用皮尔逊卡方检验统计量作为关键性度量。



### 2.2 纯文本

如今，海量数据以机器可读的格式提供。其中许多数据对人文学科和解释性社会科学的研究者具有重要价值。主要资源包括古登堡计划（Project Gutenberg）、^2^互联网档案馆（Internet Archive）^3^和欧洲数字图书馆（Europeana）。^4^这些资源以令人眼花缭乱的文件格式呈现数据，范围从简单的、非结构化的文本文件到复杂的、错综的数据库。此外，不同资源库组织其馆藏访问的方式也各不相同：像维基百科这样的组织会提供其数据库的每日转存（dump）^5^，用户可以下载到自己的机器上。其他机构，如欧洲数字图书馆（Europeana），^6^则通过应用程序编程接口（API）提供对其数据的访问，允许相关方使用特定查询来搜索馆藏。访问和处理现有数据，而非自己创建数据，是从事人文学科及相关社会科学数据分析的一项重要技能。

数字数据以反映约定的文件格式存储，这些约定使我们能够交换数据。最常见的文件格式之一是“纯文本”格式，其中数据表现为一系列人类可读的字符。在 Python 中，我们可以将此类纯文本文件读入类型为 `str` 的对象。本章的数据存储为一个压缩的 tar 归档文件，可以使用 Python 标准库 `tarfile` 进行解压缩：

```python
import tarfile
tf = tarfile.open('data/folger.tar.gz', 'r')
tf.extractall('data')
```

随后，我们使用以下代码将单个纯文本文件读入内存：

```python
file_path = 'data/folger/txt/1H4.txt'
stream = open(file_path)
contents = stream.read()
stream.close()
```

```python
print(contents[:300])
```

    Henry IV, Part I
    by William Shakespeare
    Edited by Barbara A. Mowat and Paul Werstine
    with Michael Poston and Rebecca Niles
    Folger Shakespeare Library
    http://www.folgerdigitaltexts.org/?chapter=5&play=1H4
    Created on Jul 31, 2015, from FDT version 0.9.2
    
    Characters in the Play
    ======================

在此，我们打开一个文件对象（所谓的*流*）以访问莎士比亚戏剧之一（*亨利四世，第一部*）的纯文本版本内容，并将其赋值给 `stream`。此文件的位置使用路径作为函数 `open()` 的唯一参数来指定。请注意，该路径是一个所谓的“相对路径”，它指示了从 Python 当前在计算机文件系统中的位置出发，如何*相对*地找到所需的文件。按照惯例，纯文本文件使用 `.txt` 扩展名来表明它们包含纯文本。然而，这不是强制性的。打开文件对象后，通过调用 `read()` 方法，文件的实际内容被读取为一个字符串对象。打印前 300 个字符表明我们确实获得了一系列人类可读的字符。至关重要的是，一旦不再需要，文件连接应立即关闭：调用 `close()` 可确保到原始文件的数据流被切断。打开、读取和关闭文件的一个常见且更安全的快捷方式如下：

```python
with open(file_path) as stream:
    contents = stream.read()
```

```python
print(contents[:300])
```

    Henry IV, Part I
    by William Shakespeare
    Edited by Barbara A. Mowat and Paul Werstine
    with Michael Poston and Rebecca Niles
    Folger Shakespeare Library
    http://www.folgerdigitaltexts.org/?chapter=5&play=1H4
    Created on Jul 31, 2015, from FDT version 0.9.2
    
    Characters in the Play
    ======================

此代码块中使用 `with` 语句可确保在执行完缩进块后 `stream` 会自动关闭。这种 `with` 块的原理是它会执行其作用域下的所有代码；然而，一旦完成，无论发生什么情况，即使用于读取文件时发生了错误，它都会关闭文件。在更抽象的层面上，这种 `with` 用法是 Python 中所谓“上下文管理器”的一个例子，它允许我们按照想要的方式和时间分配和释放资源。因此，上面的代码示例既是极其安全也是首选的文件打开和读取方法：没有它的话，在文件关闭之前如果发生读取错误，代码执行将被中止，并且无法严格保证文件对象是否会被关闭。在没有进一步指定的情况下，`stream.read()` 会加载文件对象的全部内容，或者换句话说，它读取所有字符，直到遇到文件结束标记（EOF）。

重要的是要认识到，即使是看似简单的纯文本格式也需要大量约定：众所周知，计算机内部只能存储二进制信息，即零和一的数组。因此，为了存储字符，我们需要某种“映射”来指定纯文本文件中的字符应如何使用数字进行编码。这种映射称为“字符编码标准”。最古老的字符编码标准是 ASCII 标准（美国信息交换标准代码的缩写）。这个标准在计算领域占据主导地位，并为一组源自英文字母表的、受限的 128 个基本字符（包括一些数字、空白字符和标点符号）定义了一个具有影响力的映射。（128（$2^7$）个不同的字符是使用每个字符七位时可以编码的最大符号数量。）ASCII 在计算早期非常重要，但在近几十年来，它已逐渐被更全面的编码标准所取代，这些标准也涵盖了其他非西方语言中使用的字符。

如今，计算领域越来越依赖所谓的 Unicode 标准，该标准涵盖了超过 128,000 个字符。Unicode 标准通过多种实际编码标准实现，例如 UTF-8 和 UTF-16。对每个人来说幸运的是——处理不同的编码非常令人沮丧——UTF-8 已成为文本编码的标准。由于 UTF-8 是 ASCII 的一个构造巧妙的超集，所有有效的 ASCII 文本文件都是有效的 UTF-8 文件。如今，Python 假定以文本模式打开进行读取或写入的任何文件都使用计算机系统上的默认编码；在 macOS 和 Linux 发行版上，这通常是 UTF-8，但在 Windows 上则未必如此。在后一种情况下，你可能需要向 `open()` 提供一个额外的 `encoding` 参数，并确保你使用正确的编码加载文件。

### 2.3 CSV

纯文本格式是一种人类可读、非二进制格式。然而，这并不一定意味着此类文件的内容总是“原始数据”，即无结构化的文本。事实上，存在许多简单的数据格式，用于帮助构建纯文本文件中所包含的数据。例如，我们在第1章简要提到的 CSV 格式，就是一种非常常见的选择，用于存储数据的文件通常以 .csv 为扩展名。CSV 代表逗号分隔值。它以类似电子表格的方式存储表格信息。其最简单形式中，CSV 文件中的每一行代表一个单独的数据条目，该条目的属性列在一系列使用分隔符（例如逗号）分隔的字段中：

```
csv_file = 'data/folger_shakespeare_collection.csv'
with open(csv_file) as stream:
    # call stream.readlines() to read all lines in the CSV file as a list.
    lines = stream.readlines()

print(lines[:3])
[
    'fname,author,title,editor,publisher,pubplace,date',
    '1H4,William Shakespeare,"Henry IV, Part I",Barbara A. [...]',
    '1H6,William Shakespeare,"Henry VI, Part 1",Barbara A. [...]',
]
```

这个示例文件包含了关于福尔杰莎士比亚丛书的书目信息，其中每一行代表一部特定作品。每一行都记录了一系列字段，包含作品的文件名、作者、标题、编辑、出版者、出版地和出版日期。可以看到，文件中的第一行包含一个所谓的“表头”，它列出了每一行中各个字段的名称。文件中的所有字段，无论是表头还是记录，都由分隔符分隔，在这种情况下是逗号。逗号分隔符只是一种约定，原则上任何字符都可以用作分隔符。例如，制表符分隔格式（扩展名 .tsv）是另一种广泛使用的格式，其中一行上相邻字段之间的分隔符是制表符（`\t`）。加载和解析 CSV 或 TSV 文件的数据通常需要将文件内容解析为一个列表的列表：

```
entries = []
for line in open(csv_file):
    entries.append(line.strip().split(','))

for entry in entries[:3]:
    print(entry)

['fname', 'author', 'title', 'editor', 'publisher', 'pubplace', 'date']
[
    '1H4',
    'William Shakespeare',
    '"Henry IV',
    'Part I"',
    'Barbara A. Mowat',
    'Washington Square Press',
    'New York',
    '1994',
]
[
    '1H6',
    'William Shakespeare',
    '"Henry VI',
    'Part 1"',
    'Barbara A. Mowat',
    'Washington Square Press',
    'New York',
    '2008',
]
```

在这个代码块中，我们遍历 CSV 文件的所有行。在删除任何尾随空白字符（使用 `strip()`）后，每一行通过调用 `split(',')` 转换为字符串列表，然后添加到 `entries` 列表中。请注意，这种解析结构化文件的临时方法虽然看起来简单，但既天真又危险：例如，我们没有处理空行或损坏的行（缺少条目）。存储在文件中的字符串变量，如文本标题，也可能包含逗号，导致解析错误。此外，表头未被自动检测或正确处理。因此，建议使用专门适用于读取和解析 CSV 文件的程序包，这些程序包提供经过充分测试、灵活且更健壮的解析过程。例如，Python 的标准库自带 `csv` 模块，它可以帮助我们以更安全的方式解析此类文件。请查看以下代码块。请注意，我们为了演示目的显式地将 `delimiter` 参数设置为逗号（`','`），尽管这在读取器函数的签名中实际上是默认值。

```
import csv

entries = []
with open(csv_file) as stream:
    reader = csv.reader(stream, delimiter=',')
    for fname, author, title, editor, publisher, pubplace, date in reader:
        entries.append((fname, title))
```

```
for entry in entries[:5]:
    print(entry)
('fname', 'title')
('1H4', 'Henry IV, Part I')
('1H6', 'Henry VI, Part 1')
('2H4', 'Henry IV, Part 2')
('2H6', 'Henry VI, Part 2')
```

这段代码与我们的临时方法非常相似，关键的区别在于我们将容易出错的逗号解析工作留给了 `csv.reader`。请注意，读取器返回的每一行立即被“解包”成包含七个变量的列表，对应于文件表头中的字段。然而，这些变量中的大多数实际上在后续代码中并未使用。为了缩短这些行并提高其可读性，也可以将解包语句重写如下：

```
entries = []
with open(csv_file) as stream:
    reader = csv.reader(stream, delimiter=',')
    for fname, _, title, *_ in reader:
        entries.append((fname, title))
```

```
for entry in entries[:5]:
    print(entry)
('fname', 'title')
('1H4', 'Henry IV, Part I')
('1H6', 'Henry VI, Part 1')
('2H4', 'Henry IV, Part 2')
('2H6', 'Henry VI, Part 2')
```

这个代码块中的 `for` 语句增加了一点语法糖，可以方便地提取感兴趣的变量（对于处理其他类型的序列也很有用）。首先，它将常规变量名与下划线结合，以解包变量列表。这些下划线允许我们忽略不需要的变量。下面，我们通过示例展示如何仅表示对集合中第一个和第三个元素感兴趣：

```
a, _, c, _, _ = range(5)
print(a, c)

0 2
```

接下来，这个 `*_` 是什么意思？这些星号的用法在下面的代码行中进行了说明：

```
a, *l = range(5)
print(a, l)

0 [1, 2, 3, 4]
```

使用这种“元组解包”方法，我们通过将可迭代对象拆分为“第一个，其余”元组来进行解包，这大致相当于：⁸

```
seq = range(5)
a, l = seq[0], seq[1:]
print(a, l)

0 range(1, 5)
```

为了进一步证明这种“星号”变量的有用性，请考虑以下示例，其中可迭代对象被分割成“第一个，中间，最后一个”三元组：

```
a, *l, b = range(5)
print(a, l, b)

0 [1, 2, 3] 4
```

显然，这种语法提供了有趣的功能，可以快速解包可迭代对象，例如 CSV 文件中的行。
除了上面使用的 CSV 读取器（即 `csv.reader`）之外，`csv` 模块还提供了另一个读取器对象 `csv.DictReader`，它将 CSV 文件的每一行转换为一个字典。在这些字典中，键代表 CSV 文件的列名，值指向对应的单元格：

```
entries = []

with open(csv_file) as stream:
    reader = csv.DictReader(stream, delimiter=',')
    for row in reader:
        entries.append(row)

for entry in entries[:5]:
    print(entry['fname'], entry['title'])
```

```
1H4 Henry IV, Part I
1H6 Henry VI, Part 1
2H4 Henry IV, Part 2
2H6 Henry VI, Part 2
3H6 Henry VI, Part 3
```

⁸ 熟悉 Lisp 或 Scheme 等编程语言的读者在这里会感觉很自在，因为这些“第一个，其余”对让人想起 Lisp 的 `car` 和 `cdr` 操作。

CSV 格式对于简单的数据集通常非常有用（我们将在第4章再举一个例子），但对于更复杂的数据，人文学科及相关社会科学的学者通常会采用表达力更强的格式。在本章的后面，我们将讨论 XML，这是一种广泛使用的数字文本格式，用于以比纯文本或类 CSV 格式允许的更结构化的方式交换数据。然而，在此之前，我们将首先讨论另外两种常见的文件格式：PDF 和 JSON，并演示如何从中提取数据。

### 2.4 PDF

便携式文档格式（PDF）是一种常用的文件格式，用于以保留文本或内联图像格式的方式交换数字文档。作为 Adobe 自九十年代初以来的免费但专有格式，它于2008年作为开放标准发布，并由国际标准化组织（ISO）以 ISO 32000-1:2008 发布。PDF 文档封装了其布局、字体、图形等的完整描述，使其能够在屏幕上一致且可靠地显示，与软件、硬件或操作系统无关。作为一种固定布局的文档交换格式，便携式文档格式过去是、现在仍然是最流行的文档共享格式之一。应该强调的是，PDF 主要是一种显示格式。作为（科学）数据存储和交换的来源，PDF 很不合适，应优先使用其他文件格式。然而，正是由于 PDF 的无处不在，研究人员经常需要从 PDF 文件（例如 OCR 处理过的书籍）中提取信息，而这可能是一件麻烦事。因此，在本节中，我们将演示如何使用 Python 解析和从 PDF 文件中提取文本。

与 CSV 格式不同，Python 的标准库没有提供用于解析 PDF 文件的模块。幸运的是，大量的第三方包填补了这一空白，例如 pyPDF2、pdfrw 和 pdfminer。这里，我们将使用 pyPDF2，它是一个纯 Python 库，用于解析、拆分或合并 PDF 文件。该库可从 Python 包索引（PyPI）获得，可以通过在命令行运行 `pip install pypdf2` 来安装。安装后，我们如下导入该包：

```
import PyPDF2 as PDF
```

读取和解析 PDF 文件可以使用该库的 `PdfFileReader` 对象来完成，如以下代码行所示：

[9] https://pythonhosted.org/PyPDF2/.
[10] https://github.com/pmaupin/pdfrw.
[11] http://www.unixuser.org/~euske/python/pdfminer/index.html.
[12] https://pypi.python.org/pypi.
[13] 请注意，如果遵循本书的安装说明（见第1章），PyPDF2 库已经安装。

此外，不使用 UTF-8 编码的文件也可以通过指定另一个编码参数来打开。这在以下代码块中进行了演示，我们在其中读取了 *安娜·卡列尼娜* 的开头一行——采用 KOI8-R⁷ 编码：

```
with open('data/anna-karenina.txt', encoding='koi8-r') as stream:
    # Use stream.readline() to retrieve the next line from a file,
    # in this case the 1st one:
    line = stream.readline()

print(line)
Все счастливые семьи похожи друг на друга, каждая несчастливая семья
несчастлива по-своему.
```

在讨论了纯文本文件和文件编码的基础知识后，我们现在转向其他更结构化的数字数据形式。



### 2.5 JSON

JSON，JavaScript对象表示法，是一种用于存储和交换数据的轻量级数据格式，也是网络上的主流数据交换格式。JSON的流行部分源于其简洁的语法，这些语法借鉴了JavaScript和其他流行编程语言中的惯例。JSON使用四种基本数据类型来存储信息——字符串（用双引号括起来）、数字（类似于Python的浮点数<sup>14</sup>）、布尔值（true或false）和null（类似于Python的None）——以及两种用于数据集合的数据结构——对象（类似Python的字典，是一个名称/值对的集合）和数组（一个有序的值列表，非常像Python的列表）。

让我们首先来了解JSON对象。对象用花括号（{}）括起来，由逗号分隔的名称/值对组成。JSON的名称/值对与Python的字典语法非常相似，因为它们采用`name: value`的形式。如以下JSON片段所示，名称表示为带双引号的字符串：

```
{
    "line_id": 14,
    "play_name": "Henry IV",
    "speech_number": 1,
    "line_number": "1.1.11",
    "speaker": "KING HENRY IV",
    "text_entry": "All of one nature, of one substance bred,"
}
```

正如Python的字典不同于列表，JSON对象也不同于数组。JSON数组使用与Python相同的语法：方括号括起来，元素用逗号分隔。这是一个示例：

```
[
    {
        "line_id": 12664,
        "play_name": "Alls well that ends well",
        "speech_number": 1,
        "line_number": "1.1.1",
        "speaker": "COUNTESS",
        "text_entry": "In delivering my son from me, I bury a second husband."
    },
    {
        "line_id": 12665,
        "play_name": "Alls well that ends well",
        "speech_number": 2,
        "line_number": "1.1.2",
        "speaker": "BERTRAM",
        "text_entry": "And I in going, madam, weep o'er my father's death"
    }
]
```

<sup>14</sup> JSON没有整数类型，因此无法表示非常大的整数值。

需要注意的是，值本身可以是对象或数组，从而能够构建嵌套结构。如上面的示例所示，开发者可以自由地在JSON中混合和嵌套数组以及包含名称-值对的对象。

Python的`json`模块提供了许多用于方便地编码和解码JSON对象的函数。将Python对象或对象层次结构编码为JSON字符串可以使用`json.dumps()`完成——dumps代表“dump s(tring)”：

```
import json

line = {
    'line_id': 12664,
    'play_name': 'Alls well that ends well',
    'speech_number': 1,
    'line_number': '1.1.1',
    'speaker': 'COUNTESS',
    'text_entry': 'In delivering my son from me, I bury a second husband.'
}

print(json.dumps(line))
{"line_id": 12664, "play_name": "Alls well that ends well",
"speech_number": 1, "line_number": "1.1.1", "speaker": "COUNTESS",
"text_entry": "In delivering my son from me, I bury a second husband."}
```

类似地，要将Python对象序列化到文件，我们使用函数`json.dump()`：

```
with open('shakespeare.json', 'w') as f:
    json.dump(line, f)
```

函数`json.load()`用于将JSON文件解码（或反序列化）为Python对象，而`json.loads()`将JSON格式的字符串解码为Python对象。下面的代码块给出了一个示例，其中我们加载了一个包含OCLC WorldCat提供的173版莎士比亚《*麦克白*》书目记录的JSON片段。我们在下面打印该片段的一小部分：

```
with open('data/macbeth.json') as f:
    data = json.load(f)

print(data[3:5])
[
    {
        'author': 'William Shakespeare.',
        'city': 'Fairfield, IA',
        'form': ['BA'],
    },
```

15 https://docs.python.org/3.7/library/json.html.
16 http://www.worldcat.org/.

---

一个PdfFileReader实例提供了多种方法来访问PDF文件的信息。例如，要检索PDF文件的页数，我们调用方法PdfFileReader.getNumPages()：

```
n_pages = pdf.getNumPages()
print(f'PDF has {n_pages} pages.')
```

PDF有113页。

类似地，调用PdfFileReader.getPage(i)从PDF文件中检索单个页面，然后可以用于进一步处理。在下面的代码块中，我们首先检索PDF的第一页，然后在返回的PageObject上调用extractText()来提取该页的实际文本内容：

```
page = pdf.getPage(1)
content = page.extractText()
print(content[:150])
```

Front
MatterFrom the Director of the Folger Shakespeare Library
Textual Introduction
Synopsis
Characters in the Play
ACT 1
Scene 1
Scene 2
Scene 3
ACT

请注意，数据解析远非完美；尤其是行尾，通常特别难以正确提取。此外，从PDF中的连续文本区域正确提取数据可能具有挑战性，因为PDF作为一种显示格式，并不一定跟踪这些文本块的原始*逻辑*阅读顺序，而只是存储它们在页面上的“坐标”。例如，当从一个包含页眉、三个文本栏和页脚的PDF页面中提取文本时，我们无法保证提取的数据与页面上呈现的顺序一致，尽管直观上这似乎是最符合人类阅读顺序的逻辑顺序。虽然存在优秀的解析器旨在缓解此类解释性伪影，但这是PDF的一个重要局限性，需要牢记：PDF非常适合人类阅读，但对于机器阅读或长期数据存储则不那么理想。

在结束这个关于在Python中读取和解析PDF文件的简短章节时，我们将演示如何实现一个简单但实用的实用函数，将（部分）PDF文件转换为纯文本。下面的函数pdf2txt()实现了一个从PDF文件中提取文本内容的过程。它接受三个参数：（i）PDF文件的文件路径（fname），（ii）要提取文本的页码（page_numbers）（如果为None，则提取所有页面），以及（iii）是否将所有页面连接成单个字符串，还是返回一个表示每页文本的字符串列表（concatenate）。

这个过程相对简单，但一些额外的解释来刷新你的Python知识也不会有害。函数定义后面的几行提供了一些文档。本书中的大多数函数都经过了仔细的文档化，我们建议读者也这样做。函数体由七行组成。首先，我们创建一个PdfFileReader对象的实例。然后我们检查是否为参数page_numbers提供了参数。如果没有提供参数，我们假设用户希望将所有页面转换为字符串。否则，我们只转换与给定页码对应的页面。如果page_numbers是单个页面（即单个整数），我们将其转换为列表后再继续。在倒数第二行，我们通过调用extractText()进行实际的文本提取。请注意，页面的提取发生在所谓的“列表推导式”内部，这是Python基于现有列表创建列表的语法结构，与数学上的集合构建符号相关。最后，如果concatenate设置为True，我们使用'\n'.join(texts)将所有文本合并为单个字符串。如果为False（默认值），我们直接返回文本列表。

```
def pdf2txt(fname, page_numbers=None, concatenate=False):
    """Convert text from a PDF file into a string or list of strings.

    Arguments:
        fname: a string pointing to the filename of the PDF file
        page_numbers: an integer or sequence of integers pointing to the
            pages to extract. If None (default), all pages are extracted.
        concatenate: a boolean indicating whether to concatenate the
            extracted pages into a single string. When False, a list of
            strings is returned.

    Returns:
        A string or list of strings representing the text extracted
        from the supplied PDF file.

    """
    pdf = PDF.PdfFileReader(fname, overwriteWarnings=False)
    if page_numbers is None:
        page_numbers = range(pdf.getNumPages())
    elif isinstance(page_numbers, int):
        page_numbers = [page_numbers]
    texts = [pdf.getPage(n).extractText() for n in page_numbers]
    return '\n'.join(texts) if concatenate else texts
```

该函数的调用方式如下：

```
text = pdf2txt(file_path, concatenate=True)
sample = pdf2txt(file_path, page_numbers=[1, 4, 9])
```

44 • 第2章



```python
{
    'isbn': ['1421813572'],
    'lang': 'eng',
    'oclcnum': ['71720750'],
    'publisher': '1st World Library',
    'title': 'The tragedy of Macbeth',
    'url': ['http://www.worldcat.org/oclc/71720750?referer=xid'],
    'year': '2005',
},
{
    'author': 'by William Shakespeare.',
    'city': 'Teddington, Middlesex',
    'form': ['BA'],
    'isbn': ['1406820997'],
    'lang': 'eng',
    'oclcnum': ['318064400'],
    'publisher': 'Echo Library',
    'title': 'The tragedy of Macbeth',
    'url': ['http://www.worldcat.org/oclc/318064400?referer=xid'],
    'year': '2006',
},
]
```

使用 `json.load()` 反序列化JSON文档（即将其转换为Python对象）后，可以像访问普通的Python列表或字典对象一样访问它。例如，要构建这173个版本所使用的语言的频率分布，我们可以编写如下代码：

```python
import collections

languages = collections.Counter()
for entry in data:
    languages[entry['lang']] += 1

print(languages.most_common())

[('eng', 164), ('ger', 3), ('spa', 3), ('fre', 2), ('cat', 1)]
```

对于不熟悉 `collections` 模块及其 `Counter` 对象的人来说，其工作原理如下：`Counter` 对象是用于统计不可变对象的字典子类。元素作为字典键（可通过 `Counter.keys()` 访问）存储，其计数作为字典值（可通过 `Counter.values()` 访问）存储。作为字典的子类，`Counter` 继承了所有常规字典可用的方法（例如 `dict.items()`、`dict.update()`）。默认情况下，键的值被设置为零。这允许我们为每次出现的键递增其计数（参见第4行和第5行）。`Counter.most_common()` 方法用于构建包含n个最常见元素的列表。该方法以 `(key, value)` 元组的形式返回键及其计数。

### 2.6 XML

在跨人文学科的数字应用中，XML或可扩展标记语言<sup>18</sup>是建模文本的主流格式，尤其是在数字学术编辑领域，学者们关注文本的电子版本（Pierazzo 2015）。XML是一种强大且非常通用的格式，用于丰富（文本）数据。XML是一种所谓的“标记语言”：它定义了一种语法，允许进行“语义”数据注释，从而可以在纯文本文件中的原始、原始数据之上添加多层有意义的描述性元数据。例如，XML允许明确文档中单词的功能或含义。仅举一个例子，将戏剧的文本作为纯文本阅读，并不能提供任何关于特定话语属于哪一幕或哪一场，或者是由哪个角色说出的形式线索。XML允许我们通过使其显式化来跟踪此类信息。XML的语法最好通过示例来解释，因为它非常直观。让我们考虑以下使用莎士比亚著名的“十四行诗18”的简短但具有说明性的示例：

```python
with open('data/sonnets/18.xml') as stream:
    xml = stream.read()

print(xml)
```

```xml
<?xml version="1.0"?>
<sonnet author="William Shakespeare" year="1609">
  <line n="1">Shall I compare thee to a summer's <rhyme>day</rhyme>?</line>
  <line n="2">Thou art more lovely and more <rhyme>temperate</rhyme>:</line>
  <line n="3">Rough winds do shake the darling buds of <rhyme>May</rhyme>,</line>
  <line n="4">And summer's lease hath all too short a <rhyme>date</rhyme>:</line>
  <line n="5">Sometime too hot the eye of heaven <rhyme>shines</rhyme>,</line>
  <line n="6">And often is his gold complexion <rhyme>dimm'd</rhyme>;</line>
  <line n="7">And every fair from fair sometime <rhyme>declines</rhyme>,</line>
  <line n="8">By chance, or nature's changing course, <rhyme>untrimm'd</rhyme>;</line>
  <volta/>
  <line n="9">But thy eternal summer shall not <rhyme>fade</rhyme></line>
  <line n="10">Nor lose possession of that fair thou <rhyme>ow'st</rhyme>;</line>
  <line n="11">Nor shall Death brag thou wander'st in his <rhyme>shade</rhyme>,</line>
  <line n="12">When in eternal lines to time thou <rhyme>grow'st</rhyme>:</line>
  <line n="13">So long as men can breathe or eyes can <rhyme>see</rhyme>,</line>
  <line n="14">So long lives this, and this gives life to <rhyme>thee</rhyme>.</line>
</sonnet>
```

第一行（`<?xml version="1.0"?>`）是一种“序言”，声明我们使用的XML的确切版本——在我们这个例子中，就是1.0版。根据XML语法，包含序言是可选的，但它是指定文件附加信息（如其编码`<?xml version="1.0" encoding="utf-8"?>`）的好地方。如果提供，序言应始终位于XML文档的第一行。实际内容在序言之后才开始。一眼就能看出，XML使用类似HTML（参见第2.7节）的方式编码文本片段，使用开始标签（例如`<line>`、`<rhyme>`）和相应的结束标签（`</line>`、`</rhyme>`），它们被尖括号包围。每个开始标签通常必须对应一个结束标签，否则在处理文件时会遇到解析错误。尽管如此，XML确实允许“单独”元素，例如本示例中第8行后的`<volta/>`标签，它指定了十四行诗中经典的“转折点”。可以说，这些标签是“自闭合”的，它们也被称为“空”标签。重要的是，XML标签不允许重叠。因此，以下行将不构成有效的XML：

```xml
<line n="11">
    Nor shall Death brag thou wander'st in his <rhyme>shade,</rhyme>
</line></rhyme>
```

这里的问题在于，在关闭父元素`</line>`之前，`<rhyme>`元素应该已经用相应的结束标签（`</rhyme>`）关闭了。此限制源于XML是一种*层次结构*标记语言：它假设我们可以并且应该将文本文档建模为分支节点的树状结构。在这棵树中，元素不能有多个直接父元素，因为否则层次结构将是不明确的。唯一的例外是所谓的根元素，它是树中的最高节点。因此，它本身没有父元素，也就不能有兄弟节点。所有非根元素都可以根据需要有任意多个兄弟节点和子节点。例如，我们十四行诗中的所有`<line>`元素都是兄弟节点，因为它们有一个共同的直接父元素，即`<sonnet>`标签。XML中元素不能重叠的事实常常令人沮丧，人们经常为这种层次格式所施加的限制想出创造性的解决方法。

XML没有预定义标签；它只定义了一种语法来定义这些标签。因此，用户可以发明并使用自己的标签集和标记约定，只要文档在形式上符合XML标准语法。当文档完全符合XML标准时，我们称其为“格式良好”，这可以使用验证应用程序进行检查（例如，参见W3Schools验证器<sup>19</sup>）。为了获得更高的描述精度，XML标签可以采用所谓的“属性”，属性由名称和值组成。例如，`sonnet`元素有两个属性：属性名`author`和`year`分别映射到值"William Shakespeare"和"1609"。名称不使用双引号，但值使用；它们通过等号（`=`）连接。单个标签内的名称和元素对由空格字符分隔。只有开始标签和独立标签可以带属性（例如`<volta n="1"/>`）；结束标签不能。根据XML标准，属性列出的顺序无关紧要。

<sup>18</sup> https://www.w3.org/XML/.
<sup>19</sup> http://www.w3schools.com/xml/xml_validator.asp.

如今，人文学科的研究人员投入大量时间和精力为其研究创建数字数据集，例如用XML编码了丰富标记的学术版本。然而，一旦数据被注释，后续提取文本内容并充分利用辛苦编码的信息可能会具有挑战性。因此，能够高效地解析XML至关重要。幸运的是，Python为此提供了必要的功能。在本节中，我们将使用lxml库中包含的一些功能，该库在Python生态系统中通常用于XML解析，尽管也存在许多替代包。应该注意的是，存在像XSLT（可扩展样式表语言转换<sup>20</sup>）这样的语言，它们特别适合处理XML文档。根据您希望完成的任务类型，这些语言可能比Python更容易实现XML文档的某些转换和操作。另一方面，像XSLT这样的语言是较不通用的编程语言，可能缺少对更通用功能的支持。

#### 2.6.1 解析XML

我们首先导入lxml的核心模块`etree`：

```python
import lxml.etree
```

导入`etree`后，我们可以开始解析表示我们十四行诗的XML数据：

```python
tree = lxml.etree.parse('data/sonnets/18.xml')
print(tree)
```

```
<lxml.etree._ElementTree object at 0x1161aa9b0>
```

我们现在已通过`lxml.etree.parse()`函数读取并解析了我们的十四行诗，该函数接受文件路径作为参数。我们还将解析函数返回的XML树结构赋值给了`tree`变量，从而允许后续处理。如果我们直接打印变量`tree`，我们将看不到文件中的原始文本，而是看到树的对象类型，即`lxml.etree._ElementTree`类型。为了更仔细地查看可打印文本形式的原始XML，我们在打印之前使用`lxml.etree.tostring(tree)`将树转换为字符串对象（注意，包含XML元数据的文件初始行不再包含在内）：

```python
# 需要解码以将字节对象转换为实际字符串
print(lxml.etree.tostring(tree).decode())
```

```xml
<sonnet author="William Shakespeare" year="1609">
  <line n="1">Shall I compare thee to a summer's <rhyme>day</rhyme>?</line>
  <line n="2">Thou art more lovely and more <rhyme>temperate</rhyme>:</line>
  <line n="3">Rough winds do shake the darling buds of <rhyme>May</rhyme>,</line>
  <line n="4">And summer's lease hath all too short a <rhyme>date</rhyme>:</line>
```

<sup>20</sup> https://www.w3.org/Style/XSL/.



#### 2.6.2 创建 XML

在解释了*解析* XML 的基础知识后，我们现在转向创建 XML，这在数据交换方面同样重要。XML 是长期存储数据的绝佳格式，一旦数据集被分析和丰富，XML 就是一个强大的输出格式，用于导出和共享数据。在以下代码块中，我们读取另一首莎士比亚十四行诗（*《第116首十四行诗》*）的纯文本版本：

```python
with open('data/sonnets/116.txt') as stream:
    text = stream.read()
```

```python
print(text)
```

```
Let me not to the marriage of true minds
Admit impediments. Love is not love
Which alters when it alteration finds,
Or bends with the remover to remove:
O no; it is an ever-fixed mark,
That looks on tempests, and is never shaken;
It is the star to every wandering bark,
Whose worth's unknown, although his height be taken.
Love's not Time's fool, though rosy lips and cheeks
Within his bending sickle's compass come;
Love alters not with his brief hours and weeks,
But bears it out even to the edge of doom.
If this be error and upon me proved,
I never writ, nor no man ever loved.
```

接下来，我们将尝试使用与“《第18首十四行诗》”相同的标记来丰富这个原始文本。我们首先创建一个根元素并向其添加两个属性：

```python
root = lxml.etree.Element('sonnet')
root.attrib['author'] = 'William Shakespeare'
root.attrib['year'] = '1609'
```

根元素通过 `Element()` 函数初始化。初始化元素后，我们可以像填充普通 Python 字典一样向其添加属性。在将根节点转换为 `lxml.etree._ElementTree` 的实例后，我们将其打印到屏幕上：

```python
tree = lxml.etree.ElementTree(root)
stringified = lxml.etree.tostring(tree)
print(stringified)
```

```
b'<sonnet author="William Shakespeare" year="1609"/>'
```

注意实际字符串前打印的 `b`。此前缀表示我们处理的是字节串，而不是 Unicode 字符：

```python
print(type(stringified))
```

```
<class 'bytes'>
```

对于某些应用程序，需要将此类对象解码为适当的字符串：

```python
print(stringified.decode('utf-8'))
```

```
<sonnet author="William Shakespeare" year="1609"/>
```

向根元素添加子元素是通过初始化新元素，然后将其追加到根元素来实现的：

```python
for nb, line in enumerate(open('data/sonnets/116.txt')):
    node = lxml.etree.Element('line')
    node.attrib['n'] = str(nb + 1)
    node.text = line.strip()
```

接下来，我们将演示如何导航 XML 树。通常我们只对树中的特定元素感兴趣，例如 `<rhyme>` 标签内的押韵词，而不是整个树的复杂结构。高级方法 `iterfind()` 允许我们轻松遍历树中的所有元素并搜索特定元素。要查询树中的所有押韵元素，我们将字符串 `"//rhyme"` 作为参数传递给此函数：此字符串可以使用 XPath²¹ 查询语法进行格式化，这是一种用于查询 XML 文件的搜索语言。我们无法在此完全涵盖该查询语法，但在我们当前的情况下，双反斜杠仅仅表示我们对 `<rhyme>` 元素感兴趣，无论它们在树中出现的位置如何。同样，打印押韵元素本身并不十分直观，因为我们只打印了关于表示押韵词的 Python 对象的相当平淡的信息。我们可以使用此类元素的 `tag` 属性来打印标签名称，使用 `text` 属性来提取元素中包含的文本，即实际的押韵词：

```python
for rhyme in tree.iterfind('//rhyme'):
    print(f'element: {rhyme.tag} -> {rhyme.text}')
```

```
element: rhyme -> day
element: rhyme -> temperate
element: rhyme -> May
element: rhyme -> date
element: rhyme -> shines
element: rhyme -> dimm'd
element: rhyme -> declines
element: rhyme -> untrimm'd
element: rhyme -> fade
element: rhyme -> ow'st
element: rhyme -> shade
element: rhyme -> grow'st
element: rhyme -> see
element: rhyme -> thee
```

到目前为止，我们一直按照 `<rhyme>` 元素出现的简单顺序遍历它们：我们尚未真正利用 XML 树的层次结构。现在让我们看看如何实际地导航和遍历 XML 树。首先，我们选择根节点或顶节点，它构成了整个树的起点：

```python
root = tree.getroot()
print(root.tag)
```

```
sonnet
```

如上所述，我们 XML 文件中的 `<sonnet>` 根元素具有两个额外属性。元素的属性值可以通过属性 `attrib` 访问，该属性允许我们以类似字典的方式访问元素的属性信息，即通过基于键的索引：

```python
print(root.attrib['year'])
```

```
1609
```

既然我们已经选择了根元素，就可以开始深入树的结构了。让我们先找出根元素有多少个子节点。元素的子元素数量可以通过使用 `len()` 函数来获取：

```python
print(len(root))
```

```
15
```

根元素有十五个子元素，即：十四个 `<line>` 元素和一个 `<volta>` 元素。具有子元素的元素功能类似于可迭代集合，因此其子元素可以按如下方式迭代：

```python
children = [child.tag for child in root]
```

现在，在遍历树时，我们如何提取诗歌中的实际文本呢？我们可以简单地调用每个元素的 `text` 属性吗？

```python
print('\n'.join(child.text or '' for child in root))
```

```
Shall I compare thee to a summer's
Thou art more lovely and more
Rough winds do shake the darling buds of
And summer's lease hath all too short a
Sometime too hot the eye of heaven
And often is his gold complexion
And every fair from fair sometime
By chance, or nature's changing course,

But thy eternal summer shall not
Nor lose possession of that fair thou
Nor shall Death brag thou wander'st in his
When in eternal lines to time thou
So long as men can breathe or eyes can
So long lives this, and this gives life to
```

答案是*否*，因为 `<rhyme>` 元素中包含的文本将不会被包含：`text` 属性只会产生特定元素下包含的第一段纯文本，而不会包含元素子元素中的文本或其后的后续文本片段，例如诗句末尾的标点。这里 `itertext()` 方法就派上用场了。此函数构建一个迭代器，遍历 `<line>` 元素子树的整个文本内容。对于第一行诗句，这给出了以下文本“后代”：

```python
print(''.join(root[0].itertext()))
```

```
Shall I compare thee to a summer's day?
```

因此，要提取我们行中的实际文本，我们可以使用类似以下的代码行：

```python
for node in root:
    if node.tag == 'line':
        print(f"line {node.attrib['n']: >2}: {''.join(node.itertext())}")
```

```
line  1: Shall I compare thee to a summer's day?
line  2: Thou art more lovely and more temperate:
line  3: Rough winds do shake the darling buds of May,
line  4: And summer's lease hath all too short a date:
line  5: Sometime too hot the eye of heaven shines,
line  6: And often is his gold complexion dimm'd;
line  7: And every fair from fair sometime declines,
line  8: By chance, or nature's changing course, untrimm'd;
line  9: But thy eternal summer shall not fade
line 10: Nor lose possession of that fair thou ow'st;
line 11: Nor shall Death brag thou wander'st in his shade,
line 12: When in eternal lines to time thou grow'st;
line 13: So long as men can breathe or eyes can see,
line 14: So long lives this, and this gives life to thee.
```

²¹ http://www.w3schools.com/xml/xml_xpath.asp.



```python
root.append(node)
# 典型情况下（但并非总是）会在八度音阶和六度音阶之间插入“转行”节点
if nb == 8:
    node = lxml.etree.Element('volta')
    root.append(node)
```

我们使用函数 lxml.etree.to_string() 的 pretty_print 参数来打印新填充的树结构，以获得人类可读的、缩进的树状输出：

```python
print(lxml.etree.tostring(tree, pretty_print=True).decode())
```

```xml
<sonnet author="William Shakespeare" year="1609">
  <line n="1">Let me not to the marriage of true minds</line>
  <line n="2">Admit impediments. Love is not love</line>
  <line n="3">Which alters when it alteration finds,</line>
  <line n="4">Or bends with the remover to remove:</line>
  <line n="5">O no; it is an ever-fixed mark,</line>
  <line n="6">That looks on tempests, and is never shaken;</line>
  <line n="7">It is the star to every wandering bark,</line>
  <line n="8">Whose worth's unknown, although his height be taken.</line>
  <line n="9">Love's not Time's fool, though rosy lips and cheeks</line>
  <volta/>
  <line n="10">Within his bending sickle's compass come;</line>
  <line n="11">Love alters not with his brief hours and weeks,</line>
  <line n="12">But bears it out even to the edge of doom.</line>
  <line n="13">If this be error and upon me proved,</line>
  <line n="14">I never writ, nor no man ever loved.</line>
</sonnet>
```

细心的读者可能已经注意到，还有一个难点有待解决：必须以某种方式操作现有树结构，使得押韵词被包含在适当的标签内。这并非易事，因为与此同时，我们要确保诗句末尾的标点符号不被包含在该元素内，因为严格来说，它不属于押韵的一部分。下面的较长代码片段处理了这个问题。我们为每一行添加了详细的注释。花些时间通读一下吧。

```python
# 遍历树中的所有节点
for node in root:
    # 让 volta 节点保持原样。continue 语句指示
    # Python 跳到循环中的下一个项。
    if node.tag == 'volta':
        continue
    # 我们截取并存储诗句末尾的标点符号：
    punctuation = ''
    if node.text[-1] in ',;.:':
        punctuation = node.text[-1]
        node.text = node.text[:-1]
    # 使用 split 方法创建单词列表
    words = node.text.split()
    # 我们将押韵词与其他单词分开：
    other_words, rhyme = words[:-1], words[-1]
```

```python
# 用除押韵词外的所有文本替换节点的文本
node.text = ' '.join(other_words) + ' '
# 我们创建押韵元素，并将标点符号（如果有）放在其 tail 属性中
elt = lxml.etree.Element('rhyme')
elt.text = rhyme
elt.tail = punctuation
# 我们将押韵元素添加到该行中：
node.append(elt)
```

```python
tree = lxml.etree.ElementTree(root)
print(lxml.etree.tostring(tree, pretty_print=True).decode())
```

```xml
<sonnet author="William Shakespeare" year="1609">
    <line n="1">Let me not to the marriage of true <rhyme>minds</rhyme></line>
    <line n="2">Admit impediments. Love is not <rhyme>love</rhyme></line>
    <line n="3">Which alters when it alteration <rhyme>finds</rhyme>,</line>
    <line n="4">Or bends with the remover to <rhyme>remove</rhyme>:</line>
    <line n="5">O no; it is an ever-fixed <rhyme>mark</rhyme>,</line>
    <line n="6">That looks on tempests, and is never <rhyme>shaken</rhyme>;</line>
    <line n="7">It is the star to every wandering <rhyme>bark</rhyme>,</line>
    <line n="8">Whose worth's unknown, although his height be <rhyme>taken</rhyme>.</line>
    <line n="9">Love's not Time's fool, though rosy lips and <rhyme>cheeks</rhyme></line>
    <volta/>
    <line n="10">Within his bending sickle's compass <rhyme>come</rhyme>;</line>
    <line n="11">Love alters not with his brief hours and <rhyme>weeks</rhyme>,</line>
    <line n="12">But bears it out even to the edge of <rhyme>doom</rhyme>.</line>
    <line n="13">If this be error and upon me <rhyme>proved</rhyme>,</line>
    <line n="14">I never writ, nor no man ever <rhyme>loved</rhyme>.</line>
</sonnet>
```

这段代码除了操作某些元素的 tail 属性外，不包含任何新功能。通过为一个元素的 tail 属性赋值，我们可以指定紧跟在该元素之后、在任何后续元素开始之前显示的文本。在获得了设想的丰富 XML 结构后，我们现在将树保存到 XML 文件中。为了添加 XML 声明并指定正确的文件编码，我们向 lxml.etree.tostring() 函数提供了一些额外的参数：

```python
with open('data/sonnets/116.xml', 'w') as f:
    f.write(
        lxml.etree.tostring(
            root,
            xml_declaration=True,
            pretty_print=True,
            encoding='utf-8').decode())
```

我们当前这两首十四行诗的编码方式，是 XML 文档的一个绝佳示例，其中元素既可以包含子元素，也可以包含“自由”文本。实际上，这种文档在人文领域非常常见（例如，许多文本版本都将是这种类型），被称为混合内容 XML，意味着仅包含纯文本的节点可以与其他元素直接成为兄弟节点。与不允许此类元素混合的 XML 相比，混合内容 XML 的解析可能相对更具挑战性。在下面这个较长的示例中，我们创建了一个十四行诗的替代版本，其中所有文本节点都被包裹在 w 元素（用于单词中的纯字母字符串）和 c 元素（用于标点和空格）中。这种 XML 内容不能再被称为“混合”内容，因为纯文本永远不会直接成为树层级结构中非文本元素的兄弟节点。虽然这种文件极其冗长，因此对人类来说更难阅读，但在某些情况下，它对机器来说可能解析起来更简单。一如既往，你的处理方法将取决于你所处理问题的具体情况。

```python
root = lxml.etree.Element('sonnet')
# 为根节点添加 author 属性
root.attrib['author'] = 'William Shakespeare'
# 为根节点添加 year 属性
root.attrib['year'] = '1609'
```

```python
for nb, line in enumerate(open('data/sonnets/116.txt')):
    line_node = lxml.etree.Element('line')
    # 为每个 line 节点添加 n 属性（行号）
    line_node.attrib['n'] = str(nb + 1)

    # 为单词和非单词创建不同的节点
    word = ''
    for char in line.strip():
        if char.isalpha():
            word += char
        else:
            word_node = lxml.etree.Element('w')
            word_node.text = word
            line_node.append(word_node)
            word = ''

            char_node = lxml.etree.Element('c')
            char_node.text = char
            line_node.append(char_node)

    # 不要忘记最后一个单词：
    if word:
        word_node = lxml.etree.Element('w')
        word_node.text = word
        line_node.append(word_node)

    rhyme_node = lxml.etree.Element('rhyme')
    # 我们使用 xpath 找到该行中最后一个 w 元素
    # 并将其包裹在一个 rhyme 元素中
    rhyme_node.append(line_node.xpath('//w')[-1])
    line_node.replace(line_node.xpath('//w')[-1], rhyme_node)

    root.append(line_node)

    # 添加 volta 节点
    if nb == 8:
```

```python
node = lxml.etree.Element('volta')
root.append(node)

tree = lxml.etree.ElementTree(root)
xml_string = lxml.etree.tostring(tree, pretty_print=True).decode()
# 打印树的一个片段：
print(xml_string[:xml_string.find("</line>") + 8] + '   ...')
```

```xml
<sonnet author="William Shakespeare" year="1609">
  <line n="1">
    <w>Let</w><c> </c><w>me</w><c> </c><w>not</w><c> </c><w>to</w><c> </c>
    <w>the</w><c> </c><w>marriage</w><c> </c><w>of</w><c> </c>
    <rhyme><w>minds</w></rhyme><c> </c>
  </line>
  ...
```

#### 2.6.3 TEI

一个在 XML 和人文学科计算工作中经常被提及的名称是文本编码倡议（TEI²²）。这是一个国际学术联盟，维护着一套指南，规定了如何在人文学术研究中标记文本的“最佳实践”。TEI 目前被用于人文学科领域的各种数字项目中，但也用于所谓的 GLAM 部门（画廊、图书馆、档案馆和博物馆）。TEI 提供了一个庞大的在线标签描述集合，可用于注释和丰富文本。例如，如果有人在编辑一部手抄本，其中抄写员划掉了一个词并在行间添加了更正，TEI 指南建议使用 `<del>` 元素来转录被删除的词，并使用 `<add>` 元素来标记上标添加内容。TEI 在当前版本的指南（此版本称为 P5）中提供了超过 500 个标签。

TEI 提供的是*指南*，而非标准，这意味着它允许用户和项目根据自己的特定需求自由调整这些指南。尽管有许多项目使用 TEI，但完全符合 P5 规范的项目却不多，因为通常会对 TEI 指南进行小的修改，使其适用于特定项目。这可能会让开发者感到沮丧，因为即使一个文档声称“使用 TEI”或“符合 TEI”，人们也永远不知道这具体意味着什么。

对于数字文本分析，有许多使用“受 TEI 启发”的 XML 编码的优秀数据集。Folger 数字文本就是这样一个数据集。所有 XML 编码的文本都位于 data/folger/xml 目录下。这个资源提供了非常丰富和详细的标记：除了关于剧本的广泛元数据或参与演员的详细描述外，实际的诗句行也以某种方式编码，使我们确切知道哪个角色说了哪句台词²²。

²² http://www.tei-c.org/index.xml.



特定行，或某行所属的场景或幕。这使我们能够进行比使用戏剧的纯文本版本丰富得多的文本分析。

如前所述，XML没有预定义任何标签，因此允许开发者灵活定义自己的元素名称集合。然而，这种做法的潜在危险在于，当来自不同XML应用程序的XML文档混合时，会产生名称冲突。为避免此类名称冲突，XML允许指定所谓的XML命名空间。例如，Folger XML文件的根元素指定了以下命名空间：

```xml
<TEI xmlns="http://www.tei-c.org/ns/1.0">
```

通过在根级别指定命名空间，所有子元素的标签名称在内部都会加上提供的命名空间前缀。这意味着像author这样的标签名称会转换为{http://www.tei-c.org/ns/1.0}author，至关重要的是，在遍历文档时需要考虑这一点。例如，虽然标题被包含在title标签名中，但提取文档标题需要为title加上指定的命名空间前缀：

```python
tree = lxml.etree.parse('data/folger/xml/0th.xml')
print(tree.getroot().find('.//{http://www.tei-c.org/ns/1.0}title').text)
```

Othello

请注意，由于引入了命名空间，我们无法再在没有此命名空间前缀的情况下找到原始元素：

```python
print(tree.getroot().find('title'))
```

None

为了减少搜索查询的杂乱，lxml允许将命名空间作为参数传递给其搜索函数，例如find()和xpath()。通过提供一个命名空间映射（类型为dict），该映射由自定义前缀（键）和相应的命名空间（值）组成，搜索查询可以简化为prefix:tag的形式，其中“prefix”指命名空间的键，“tag”指特定的标签名。以下示例说明了如何使用这些命名空间映射：

```python
NSMAP = {'tei': 'http://www.tei-c.org/ns/1.0'}
print(tree.getroot().find('//tei:title', namespaces=NSMAP).text)
```

Othello

### 2.7 HTML

在本节中，我们将简要讨论如何解析和处理HTML，这是数字文本分析的另一个常见数据来源。HTML是HyperText Markup Language的缩写，是网页的标准标记语言。HTML通常被认为是XML的“表亲”，因为这两种标记语言都源自一个共同的祖先（SGML），而SGML如今已基本过时。历史上，HTML一个吸引人且创新的功能是它能够支持超文本：通过所谓的直接引用链接（现在更常称为超链接）连接的文档和文件。HTML文档可能包含对数字文本分析有价值的数据，但由于缺乏非常严格的格式标准和设计不佳的网站，这些数据通常难以获取。

为了解锁这些数据，本节将介绍另一个名为“BeautifulSoup”<sup>23</sup>的第三方库，它是用于解析、操作、导航、搜索，以及最重要的从HTML文件中提取数据的最受欢迎的Python包之一。本章对BeautifulSoup的介绍必然是简短的，无法涵盖其所有功能。有关全面介绍，请读者参阅该库网站上提供的优秀文档。此外，我们应该强调，虽然BeautifulSoup直观且易于使用，但来自网络的数据通常极其嘈杂，因此处理起来具有挑战性。

以下代码块展示了莎士比亚*亨利四世*中一段简化的HTML片段：

```html
<html>
  <head>
    <title>Henry IV, Part I</title>
  </head>
  <body>
    <div>
      <p class="speaker">KING</p>
      <p id="line-1.1.1">
        <a id="ftln-0001">FTLN 0001</a>
        So shaken as we are, so wan with care,
      </p>
      <p id="line-1.1.2">
        <a id="ftln-0002">FTLN 0002</a>
        Find we a time for frighted peace to pant
      </p>
      <p id="line-1.1.3">
        <a id="ftln-0003">FTLN 0003</a>
        And breathe short-winded accents of new broils
      </p>
      <p id="line-1.1.4">
        <a id="ftln-0004">FTLN 0004</a>
        To be commenced in strands afar remote.
      </p>
    </div>
  </body>
</html>
```

<sup>23</sup>https://www.crummy.com/software/BeautifulSoup/.

本质上，就像XML一样，HTML由标签和内容组成。标签是被尖括号包围的元素名称（例如，`<html>`），通常成对出现，即`<html>`和`</html>`，其中第一个标签作为起始标签，第二个作为结束标签。请注意，结束标签在标签名称前添加了一个斜杠。`<html>`元素构成了HTML文档的根，并包围所有子元素。`<head>`元素提供关于特定文档的元信息。在此片段中，`<head>`提供了关于文档标题的信息，标题被包含在`<title>Henry IV, Part I</title>`中。HTML文档的主体提供了渲染网页上可见的所有内容。此处，主体由一个单独的div元素组成，该元素在HTML文件中常用于表示划分或部分。div元素有五个子元素，都是定义段落的`<p>`元素。`<p>`元素通过其属性的使用提供额外的元信息：第一个段落属于类"speaker"；其余段落被分配了显式的ID（例如，`id="line-1.1.4"`）。段落元素内部的`<a>`标签定义了超链接，可用于从一个页面导航到另一个页面，或到页面上的不同位置。

要将此片段解析为Python对象，我们使用BeautifulSoup的主要工具类BeautifulSoup，通过它可以将HTML文档表示为Python中的嵌套数据结构：

```python
import bs4 as bs

html_doc = """
<html>
  <head>
    <title>Henry IV, Part I</title>
  </head>
  <body>
    <div>
      <p class="speaker">KING</p>
      <p id="line-1.1.1">
        <a id="ftln-0001">FTLN 0001</a>
        So shaken as we are, so wan with care,
      </p>
      <p id="line-1.1.2">
        <a id="ftln-0002">FTLN 0002</a>
        Find we a time for frighted peace to pant
      </p>
      <p id="line-1.1.3">
        <a id="ftln-0003">FTLN 0003</a>
        And breathe short-winded accents of new broils
      </p>
      <p id="line-1.1.4">
        <a id="ftln-0004">FTLN 0004</a>
        To be commenced in strands afar remote.
      </p>
    </div>
"""
```

```python
html = bs.BeautifulSoup(html_doc, 'html.parser')
```

解析文档后，BeautifulSoup对象提供了多种导航或搜索数据结构的方法。以下代码块展示了一些常见的导航和搜索操作：

```python
# 打印文档的 <title> (来自 head)
print(html.title)
<title>Henry IV, Part I</title>

# 打印第一个 <p> 元素及其内容
print(html.p)
<p class="speaker">KING</p>

# 打印特定元素的文本，例如 <title>
print(html.title.text)
Henry IV, Part I

# 打印第一个 <p> 元素的父标签（及其内容）
print(html.p.parent)
<div>
<p class="speaker">KING</p>
<p id="line-1.1.1">
<a id="ftln-0001">FTLN 0001</a>
So shaken as we are, so wan with care,
</p>
<p id="line-1.1.2">
<a id="ftln-0002">FTLN 0002</a>
Find we a time for frighted peace to pant
</p>
<p id="line-1.1.3">
<a id="ftln-0003">FTLN 0003</a>
And breathe short-winded accents of new broils
</p>
<p id="line-1.1.4">
<a id="ftln-0004">FTLN 0004</a>
To be commenced in strands afar remote.
</p>
</div>

# 打印第一个 <p> 元素的父标签名称
print(html.p.parent.name)
div
```

```python
# 查找所有出现的 <a> 元素
print(html.find_all('a'))

ResultSet([
    <a id="ftln-0001">FTLN 0001</a>,
    <a id="ftln-0002">FTLN 0002</a>,
    <a id="ftln-0003">FTLN 0003</a>,
    <a id="ftln-0004">FTLN 0004</a>,
])

# 查找具有特定 ID 的 <p> 元素
print(html.find('p', id='line-1.1.3'))

<p id="line-1.1.3">
<a id="ftln-0003">FTLN 0003</a>
        And breathe short-winded accents of new broils
    </p>
```

上面的例子展示了在BeautifulSoup的帮助下，可以多么轻松地导航和操作HTML文档。数字文本分析中的一个常见任务是从网页中提取所有显示的文本。接下来，我们将实现一个简单的实用函数，将Folger数字文本中的HTML文档转换为纯文本。此函数的核心在于方法BeautifulSoup.get_text()，它从HTML文档中检索所有文本内容。考虑以下代码块，该块实现了一个将HTML文档转换为字符串的函数：

```python
def html2txt(fpath):
    """将HTML文件中的文本转换为字符串。

    参数:
        fpath: 指向HTML文件名的字符串

    返回:
        一个字符串，表示从提供的HTML文件中提取的文本。

    """
    with open(fpath) as f:
        html = bs.BeautifulSoup(f, 'html.parser')
    return html.get_text()

fp = 'data/folger/html/1H4.html'
text = html2txt(fp)
start = text.find('Henry V')
print(text[start:start + 500])
```

Henry V, Romeo and Juliet, and others. Editors choose which version to use as their base text, and then amend that text with words, lines or speech prefixes from the other versions that, in their judgment, make for a better

62 • 第二章

或更精确的文本。其他编辑决策涉及的选择包括：一个陌生的词汇是否能根据该时期的其他著作来理解，或者是否应该更改；以及莎士比亚文本中因四个偶然因素而出现的词语的决策。

虽然方便，但此函数只是作为现有BeautifulSoup功能的一个包装器。如果该函数能用于从文档中提取特定组件（如幕或场），它会更有趣。此外，访问此类结构化信息在第2.8节中将至关重要，我们将在该节尝试从莎士比亚戏剧中提取人物互动。

接下来，我们将通过利用Folger数字文本的超文本标记来增强该函数，这使我们能够定位和提取特定的数据组件。集合中的每个文本都包含一个带有指向各幕和场的超链接的目录。这些目录被格式化为HTML表格，其中每个部分由一行（`<tr>`）表示，幕由具有`act`类属性的表格数据元素（`<td>`）表示，场由具有`class="scene"`的列表元素（`<li>`）表示：

```python
with open(fp) as f:
    html = bs.BeautifulSoup(f, 'html.parser')
toc = html.find('table', attrs={'class': 'contents'})
```

从这些表格中提取超文本引用（`href`），使我们能够在HTML文档中定位它们对应的元素。下面的`toc_hrefs()`函数实现了一个检索此类超文本引用列表的过程。为此，它首先遍历表格行，然后遍历表格数据元素，最后遍历包含超文本引用的`a`标签：

```python
def toc_hrefs(html):
    """Return a list of hrefs from a document's table of contents."""
    toc = html.find('table', attrs={'class': 'contents'})
    hrefs = []
    for tr in toc.find_all('tr'):
        for td in tr.find_all('td'):
            for a in td.find_all('a'):
                hrefs.append(a.get('href'))
    return hrefs
```

在Folger数字文本的一个文档上测试此函数表明，该函数按预期工作：

```python
items = toc_hrefs(html)
print(items[:5])
['#FromTheDirector', '#TextualIntroduction', '#synopsis',
'#characters', '#line-1.1.0']
```

下一步是找到HTML文档中与提取的`href`列表对应的元素。`href`可以引用`div`或`a`元素。`get_href_div()`函数旨在通过搜索`id`等于`href`的`div`元素或`name`等于`href`的`a`元素来定位与特定`href`对应的`div`元素。在后一种情况下，我们仍需定位相关的`div`元素。这通过找到相对于提取的`a`元素的下一个`div`元素来实现：

```python
def get_href_div(html, href):
    """Retrieve the <div> element corresponding to the given href."""
    href = href.lstrip('#')
    div = html.find('div', attrs={'id': href})
    if div is None:
        div = html.find('a', attrs={'name': href}).findNext('div')
    return div
```

剩下的就是增强我们之前的`html2txt()`实现，添加检索与提取的`href`列表对应的实际文本的功能。这里，我们使用一个“列表推导式”，它（i）遍历所有用`toc_hrefs()`提取的`href`，（ii）检索与特定`href`对应的`div`元素，以及（iii）通过调用`get_text()`方法检索`div`的实际文本：

```python
def html2txt(fname, concatenate=False):
    """Convert text from a HTML file into a string or sequence of strings.

    Arguments:
        fpath: a string pointing to the filename of the HTML file.
        concatenate: a boolean indicating whether to concatenate the
            extracted texts into a single string. If False, a list of
            strings representing the individual sections is returned.

    Returns:
        A string or list of strings representing the text extracted
            from the supplied HTML file.

    """
    with open(fname) as f:
        html = bs.BeautifulSoup(f, 'html.parser')
    # Use a concise list comprehension to create the list of texts.
    # The same list could be constructed using an ordinary for-loop:
    #    texts = []
    #    for href in toc_hrefs(html):
    #        text = get_href_div(html, href).get_text()
    #        texts.append(text)
    texts = [get_href_div(html, href).get_text() for href in toc_hrefs(html)]
    return '\n'.join(texts) if concatenate else texts
```

作为本节关于使用Python和BeautifulSoup解析HTML的简短介绍的结尾，我们演示如何在莎士比亚的一部戏剧上调用`html2txt()`函数：

```python
texts = html2txt(fp)
print(texts[6][:200])
```

```
Scene 3

Enter the King, Northumberland, Worcester, Hotspur,
and Sir Walter Blunt, with others.

KING, to Northumberland, Worcester, and Hotspur
FTLN 0332 My blood hath been too cold and tempera
```

#### 2.7.1 从网络获取HTML

到目前为止，我们一直在处理存储在本地机器上的数据，但HTML编码的数据当然通常是从网络上获取的，即从远程服务器下载。虽然网络抓取不是本书的主要焦点，但了解Python非常适合查询网络是有用的。²⁴ 从网页下载HTML内容很简单，例如，使用Python标准库`urllib`中的一个专用函数：

```python
import urllib.request

page = urllib.request.urlopen(
    'https://en.wikipedia.org/wiki/William_Shakespeare')
html = page.read()
```

我们首先使用`request.urlopen()`函数与网页建立连接（`page`），并向其传递维基百科关于威廉·莎士比亚的英文页面的地址。然后，我们可以通过调用`read()`方法将页面内容作为字符串提取出来。要从此页面中提取文本，我们可以再次应用BeautifulSoup：

```python
import bs4

soup = bs4.BeautifulSoup(html, 'html.parser')
print(soup.get_text().strip()[:300])
```

```
William Shakespeare - Wikipedia document.documentElement.className="client-js";RLCONF={"wgBreakFrames":!1,"wgSeparatorTransformTable":["",""],"wgDigit
```

²⁴ 关于使用Python进行网络抓取的详细描述，请参见Mitchell (2015)。

不幸的是，我们看到提取的文本中不仅包含文本，还泄露了一些JavaScript代码，这些对我们来说并不有趣。为了从结果中明确移除这些JavaScript或与样式相关的代码，我们可以首先完全剔除`script`（以及内联的`style`）元素，然后再次提取文本，接着进行一些美化操作以移除多余的换行符：

```python
import re

for script in soup(['script', 'style']):
    script.extract()
text = soup.get_text()
text = re.sub('\s*\n+\s*', '\n', text)  # remove multiple linebreaks:
print(text[:300])
```

```
William Shakespeare - Wikipedia William Shakespeare From Wikipedia, the free encyclopedia Jump to navigation Jump to search This article is about the poet and playwright. For other persons of the same name, see William Shakespeare (disambiguation). For other uses of "Shakespeare", see Shakespeare (
```

遵循与之前类似的策略，我们从检索到的网页中提取所有超链接：

```python
links = soup.find_all('a')
print(links[9].prettify())
```

```
<a href="/wiki/Chandos_portrait" title="Chandos portrait">
  Chandos portrait
</a>
```

提取的链接既包含指向外部页面的链接，也包含指向同一页面其他部分的链接（后者缺少`href`属性）。网页之间的这种链接在万维网上至关重要，万维网应被视为一个相互链接的页面组成的复杂网络。网络提供了一种以创新方式建模信息的迷人方式，并且位于本章下一节的核心。

### 2.8 提取人物互动网络

本章前面的部分有些枯燥地列举了各种常见文件格式，这些格式在存储和交换用于人文量化分析的数据时可能很有用。现在是时候超越上面介绍的简单任务，并清楚地展示我们如何在实际应用中使用这些数据格式了。如引言中所宣布的，我们将以著名的《哈姆雷特》人物网络分析案例研究为例进行后续工作。



文学作品中虚构角色之间的关系可以被概念化为社会网络。近年来，对这类虚构社会网络的计算分析逐渐流行起来。网络分析可以通过形式化地描绘单部作品中的角色关系，从而为文学虚构研究做出贡献。然而，更有趣的是将网络分析应用于更大的作品集时，它能够揭示角色网络的抽象和普遍模式及结构。

研究说话者之间的关系是许多戏剧研究中的核心关注点（参见，例如，Ubersfeld等人 1999）。文学研究中一个著名的例子，也是本章灵感来源的，是Moretti（2011）对《*哈姆雷特*》的分析。在计算语言学领域，近年来也取得了进展，研究重点包括，例如，十九世纪小说的社会网络分析（Elson, Dames, and McKeown 2010）、《*爱丽丝梦游仙境*》（Agarwal, Kotalwar, and Rambow 2013）、漫威图像小说（Alberich, Miro-Julia, and Rossello 2002），或法国古典戏剧中的爱情关系（Karsdorp, Kestemont, Schöch, and Van den Bosch 2015）。

在更详细地描述我们将从莎士比亚戏剧中创建何种网络之前，我们将以稍微更正式的方式介绍网络的一般概念。²⁵ 在网络理论中，网络由*节点*（有时称为*顶点*）和连接节点对的*边*组成。考虑以下节点集（$V$）和边集（$E$）：$V = \{1, 2, 3, 4, 5\}$，$E = \{1 \leftrightarrow 2, 1 \leftrightarrow 4, 2 \leftrightarrow 5, 3 \leftrightarrow 4, 4 \leftrightarrow 5\}$。符号 $1 \leftrightarrow 2$ 表示节点1和2通过一条边相连。那么，网络 $G$ 被定义为节点 $V$ 和边 $E$ 的组合，即 $G = (V, E)$。在Python中，我们可以如下定义这些顶点和边的集合：

```
V = {1, 2, 3, 4, 5}
E = {(1, 2), (1, 4), (2, 5), (3, 4), (4, 5)}
```

这种情况下，我们称之为“无向”网络，因为边没有方向性，这样一对中的节点是相互指向的。相比之下，有向网络由指向单一方向的边组成，这通常是网页上链接的情况。

为了从这些集合构建一个实际的网络，我们将使用第三方包 NetworkX，²⁶ 这是一个直观的Python库，用于创建、操作、可视化和研究网络结构。考虑以下代码：

```
import networkx as nx

G = nx.Graph()
G.add_nodes_from(V)
G.add_edges_from(E)
```

²⁵ 关于网络理论的优秀且全面的介绍，请参见 Newman (2010)。
²⁶ https://networkx.github.io/。

构建完成后，可以使用 Matplotlib 通过 networkx.draw_networkx() 来可视化网络 G（见图2.2）：

```
import matplotlib.pyplot as plt

nx.draw_networkx(G, font_color="white")
plt.axis('off')
```

在对网络有了基本理解之后，现在让我们在文学文本的背景下定义社会网络。我们将从莎士比亚戏剧中提取的网络中，节点由说话者表示。决定两个说话者之间连接（即一条边）的因素则不那么直接，并且强烈依赖于我们希望捕捉的关系类型。这里，如果两个说话者“相互互动”，我们就在他们之间构建边。我们主张，如果说话者A的一次发言之前或之后紧跟说话者B的发言，那么说话者A和B就在互动。<sup>27</sup>

此外，为了追踪角色互动的频率，我们方法中的每条边都将保存一个计数，表示两个说话者互动的次数。这个数字因此成为边的一个所谓属性或特性，需要明确存储。最终结果可以被描述为一个网络，其中说话者表示为节点，说话者之间的互动表示为加权边。在定义了我们旨在构建的社会网络类型之后，我们面临的真正挑战是以易于交换的数据格式从莎士比亚戏剧中提取这样的网络。

幸运的是，莎士比亚的 Folger Digital Texts 提供了说话者轮次的注释，这为角色网络的构建提供了丰富的信息来源。既然我们能够解析XML，我们就可以从数据文件中提取说话者轮次：说话者轮次及其发出的文本内容被封闭在 sp 标签内。其对应说话者的ID存储在 who 属性中。考虑以下片段：

```
<sp xml:id="sp-0200" who="#Rosalind_AYL">
  <speaker xml:id="spk-0200">
    <w xml:id="w0035750">ROSALIND</w>
  </speaker>
  <ab xml:id="ab-0200">
    <w xml:id="w0035760" n="1.2.30">What</w>
    <c xml:id="c0035770" n="1.2.30"> </c>
    <w xml:id="w0035780" n="1.2.30">shall</w>
    <c xml:id="c0035790" n="1.2.30"> </c>
    <w xml:id="w0035800" n="1.2.30">be</w>
    <c xml:id="c0035810" n="1.2.30"> </c>
    <w xml:id="w0035820" n="1.2.30">our</w>
    <c xml:id="c0035830" n="1.2.30"> </c>
    <w xml:id="w0035840" n="1.2.30">sport</w>
    <pc xml:id="p0035850" n="1.2.30">,</pc>
    <c xml:id="c0035860" n="1.2.30"> </c>
    <w xml:id="w0035870" n="1.2.30">then</w>
    <pc xml:id="p0035880" n="1.2.30">?</pc>
  </ab>
</sp>
```

有了这些关于说话者轮次的信息，实现一个提取角色互动网络的函数就变得很简单了。考虑下面的函数 character_network()，它接受一个 lxml.ElementTree 对象作为参数，并返回一个表示为 networkx.Graph 对象的角色网络：

```
NSMAP = {'tei': 'http://www.tei-c.org/ns/1.0'}

def character_network(tree):
    """Construct a character interaction network.

    Construct a character interaction network for Shakespeare texts in
    the Folger Digital Texts. Character interaction networks
    are constructed on the basis of successive speaker turns in the texts,
    and edges between speakers are created when their utterances follow one another.

    Arguments:
        tree: An lxml.ElementTree instance representing one of the XML
            files in the Folger Shakespeare collection.

    Returns:
        A character interaction network represented as a weighted,
        undirected NetworkX Graph.
    """
    G = nx.Graph()
    # extract a list of speaker turns for each scene in a play
    for scene in tree.iterfind('.//tei:div2[@type="scene"]', NSMAP):
        speakers = scene.findall('.//tei:sp', NSMAP)
        # iterate over the sequence of speaker turns...
        for i in range(len(speakers) - 1):
            # ... and extract pairs of adjacent speakers
            try:
                speaker_i = speakers[i].attrib['who'].split(
                    '_')[0].replace('#', '')
                speaker_j = speakers[i + 1].attrib['who'].split(
                    '_')[0].replace('#', '')
                # if the interaction between two speakers has already
                # been attested, update their interaction count
                if G.has_edge(speaker_i, speaker_j):
                    G[speaker_i][speaker_j]['weight'] += 1
                # else add an edge between speaker i and j to the graph
                else:
                    G.add_edge(speaker_i, speaker_j, weight=1)
            except KeyError:
                continue
    return G
```

请注意，这段代码采用了XPath语法中的搜索表达式。例如，我们传递给 tree.iterfind() 的表达式使用了所谓的谓词（(@type="scene")）来选择所有具有值为"scene"的"type"属性的div2元素。在返回的XML树部分，我们只选择说话者元素（sp）并解析其 who 属性，以帮助我们重建或至少近似戏剧这部分进行的对话。

让我们在莎士比亚的一部戏剧《*哈姆雷特*》上测试这个函数：

```
tree = lxml.etree.parse('data/folger/xml/Ham.xml')
G = character_network(tree.getroot())
```

提取出的社会网络包含38个节点（即，唯一的说话者）和73条边（即，唯一的说话者互动）：

```
print(f"N nodes = {G.number_of_nodes()}, N edges = {G.number_of_edges()}")
```

```
N nodes = 38, N edges = 73
```

<sup>27</sup>我们这里的方法与Moretti（2011）自己的方法不同，他是手动提取这些互动，而我们遵循完全自动化的方法。对Moretti而言，“如果两个角色之间交流过一些言语，他们就连接起来了：一次互动，就是一个言语行为”（Moretti 2011）。



网络分析的一个引人入胜的特点是能够可视化提取出的网络。这种可视化将是一个图，其中说话者由节点表示，说话者之间的交互由边表示。为了让我们的网络图更具洞察力，我们将让节点的大小反映交互的次数。我们首先提取并计算节点大小：

```python
import collections

interactions = collections.Counter()

for speaker_i, speaker_j, data in G.edges(data=True):
    interaction_count = data['weight']
    interactions[speaker_i] += interaction_count
    interactions[speaker_j] += interaction_count

nodesizes = [interactions[speaker] * 5 for speaker in G]
```

在上面的代码块中，我们再次使用了一个 `Counter`，如前所述，它是一个字典，其中的值表示键的出现次数。接下来，我们使用 NetworkX 的绘图功能来创建图 2.3 中所示的人物网络可视化：

```python
# 创建一个15x15的空图形
fig = plt.figure(figsize=(15, 15))
# 使用弹簧布局算法计算节点的位置
pos = nx.spring_layout(G, k=0.5, iterations=200)
# 然后，将边添加到可视化中
nx.draw_networkx_edges(G, pos, alpha=0.4)
# 随后，将加权节点添加到可视化中
nx.draw_networkx_nodes(G, pos, node_size=nodesizes, alpha=0.4)
# 最后，将标签（即说话者ID）添加到可视化中
nx.draw_networkx_labels(G, pos, fontsize=14)
plt.axis('off')
```

从生成的图中可以清楚地看到，NetworkX 能够通过使用所谓的布局算法（这里我们相当随意地选择了 `spring_layout`，但存在许多其他布局策略）来生成一个吸引人的可视化。生成的图将哈姆雷特置于中心位置，这很容易理解，因为他在该剧所唤起的社会故事世界中具有明显的中心性。较不核心的角色同样被推向图的边缘。如果我们想弱化交互频率，转而关注交互的事实本身，我们可以完全移除边的权重，因为这些权重在莫雷蒂的图中没有扮演明确的角色。下面我们复制原始图（`G0`），并将其所有权重设为1，然后重新绘制网络：

```python
from copy import deepcopy
G0 = deepcopy(G)

for u, v, d in G0.edges(data=True):
    d['weight'] = 1
```

![](img/cae2854033051047b827a2ff337bc3c4_85_0.png)

```python
nodesizes = [interactions[speaker] * 5 for speaker in G0]

fig = plt.figure(figsize=(15, 15))
pos = nx.spring_layout(G0, k=0.5, iterations=200)
nx.draw_networkx_edges(G0, pos, alpha=0.4)
nx.draw_networkx_nodes(G0, pos, node_size=nodesizes, alpha=0.4)
nx.draw_networkx_labels(G0, pos, fontsize=14)
plt.axis('off')
```

请注意，在这种不加权的视角下，例如两个掘墓人被推向了更外围的位置，这反映了一个事实：涉及掘墓人的对话的实际长度不再被考虑在内。

72 • 第2章

![](img/cae2854033051047b827a2ff337bc3c4_86_0.png)

图 2.4. *哈姆雷特*中不带权重的人物交互网络可视化。

莫雷蒂（2011）提出的一个实验与此相关，涉及对图的操作。莫雷蒂提出了以下具有挑战性的干预：

> 再说说主人公。对于文学评论家来说，[人物网络的可视化]很重要，因为它是文本中非常有意义的一部分；关于它总是有很多可以说的；我们从未想过讨论《哈姆雷特》——没有哈姆雷特。但这正是网络理论诱使我们去做的：拿走哈姆雷特网络……，然后移除哈姆雷特，看看会发生什么。（Moretti 2011）

图 2.5. *哈姆雷特*中移除哈姆雷特这一角色后的人物交互网络可视化。

从原始文本中移除哈姆雷特可能具有挑战性，但从我们的网络模型中将他作为一个节点移除则轻而易举：

```python
G0.remove_node('Hamlet')
```

我们现在准备好绘制没有哈姆雷特的《哈姆雷特》人物网络（见图 2.5）：

```python
fig = plt.figure(figsize=(15, 15))
pos = nx.spring_layout(G0, k=0.5, iterations=200)
nodesizes = [interactions[speaker] * 5 for speaker in G0]
nx.draw_networkx_edges(G0, pos, alpha=0.4)
nx.draw_networkx_nodes(G0, pos, node_size=nodesizes, alpha=0.4)
nx.draw_networkx_labels(G0, pos, fontsize=14)
plt.axis('off')
```

在解读结果时，莫雷蒂描述了没有哈姆雷特的情况下网络如何趋于崩溃，将与宫廷相关联的角色与其他角色分离开来。我们确实看到，局外人（小团体）——比如掘墓人和他的同伴——在这个密度低得多的网络中变得孤立，并且由于失去了与哈姆雷特的联系，被放逐到故事世界的边缘。

如果想将数据导出到 NetworkX 之外的其他软件中进行分析，NetworkX 支持多种导出格式（如 XML、CSV、GraphML 和 JSON），这些格式可以轻松地加载到其他软件中。²⁸ 例如，将《哈姆雷特》网络序列化为 JSON 格式的人类可读文件很容易，在 JSON 格式下重新加载数据后重建网络图也同样简单：

```python
import json
from networkx.readwrite import json_graph

with open('hamlet.json', 'w') as f:
    json.dump(json_graph.node_link_data(G), f)

with open('hamlet.json') as f:
    d = json.load(f)

G = json_graph.node_link_graph(d)
print(f"Graph with {len(G.nodes())} nodes and {len(G.edges())} edges.")
```

Graph with 38 nodes and 73 edges.

### 2.9 结论与延伸阅读

关于网络理论——或者莎士比亚——还有很多可以说的。这个案例研究旨在说明，各种用于结构化数据操作的技术在人文数据科学中扮演着重要角色。在前面的内容中，我们探讨了一些常见的数据格式以交换数字数据，以及如何使用 Python 来读取、解析、操作和写入这些格式。除了本章讨论的格式外，还存在许多其他数据格式，例如 epub、doc(x) 或 postscript，仅举几例。在文档格式之间进行转换是件苦差事，通常对于处理大量文件，使用 Python 以外的工具有时更有用。Pandoc，²⁹ 自称为通用文档转换器，擅长从 Office Open XML (.docx) 和 OpenDocument (.odt) 文件中提取文本。

²⁸ 有关所有导出格式的完整概述，请参阅 NetworkX 文档，https://networkx.github.io/documentation/networkx-1.10/reference/readwrite.html。
²⁹ https://pandoc.org.

在特定项目中应选择哪种数据格式，始终取决于该特定项目的临时需求。XML 在人文学科中经常被使用，因为它相对易于阅读且易于操作，这在例如学术编辑领域是一个重要的优势，因为人类编辑需要密集地与其数字数据进行交互。因此，对于文本数据集，XML 提供的树状模型通常是一种直观且有吸引力的方法。尽管如此，XML 也可以被认为是一种相当冗长的格式：对于更简单或文本导向较少的数据集，应用 XML 相比于更简单的表格模型（如 CSV）可能感觉像是“杀鸡用牛刀”，而后者通常已经能让用户走得很远。

由于其冗长性，XML 处理所需时间相对较长，这解释了为什么在网络环境中进行数据交换时较少使用它。在这个领域，开发者通常更喜欢更简单但高度灵活的 JSON 格式。请注意，所有 XML 结构也可以通过在 JSON 中组合对象和列表的层次结构来表达，但对于（文本）学者来说，JSON 在手动操作时可能不那么直观，尤其是当这些嵌套结构变得更深更复杂时。JSON 也很重要，因为这是所谓的 API 或“应用程序编程接口”经常返回的数据格式。这些是存在于网络上的服务，可以使用 URL 进行查询。然而，这些 API 返回的不是 HTML 编码的页面（旨在浏览器中可视化），而是“纯数据”，例如编码为 JSON 对象，旨在供各种第三方应用程序进一步处理。目前，API 仍然以不稳定著称，其接口或“查询端点”经常随时间变化（这就是为什么我们没有在本章中介绍它们），但一旦你准备好查询人文学科中正在涌现的一些优秀服务——阿姆斯特丹国立博物馆³⁰ 提供的 API 就是一个特别丰富的例子——你会很高兴你已经对解析 JSON 有了一定的了解。

总而言之，人们可以自由采用任何特定的数据建模策略，这在很大程度上取决于手头的任务以及例如在冗长性和易于操作性之间的权衡。无论最终做出何种选择，读者应始终记住，*数据集的好坏取决于其文档记录*。如果你想让你的数据对其他人（甚至是你未来的自己）有用，一个好习惯是随数据附带一个 README 文件，简要说明数据的来源以及你对它执行的操作。除了描述你发布数据所依据的许可证外，README 也是阐述你在（重新）建模数据时做出的一些设计选择的好地方，因为这些选择通常很容易被遗忘，且后期难以重建。在编码时记录此类干预措施可能看起来不必要，但它们对我们制作的学术数据的可持续性贡献巨大。出于同样的原因，学者们应始终尽量避免使用依赖于特定、有时是商业软件产品的专有数据格式：这些数据格式的寿命仅与支持它的软件一样长。此外，在昂贵的软件产品的情况下，使用封闭数据格式会阻止相当大一部分

³⁰ https://www.rijksmuseum.nl/en/api.



#### 练习

##### 简单

- 1. 荷兰作家约斯特·范·登·冯德尔常被视为十七世纪最重要的荷兰剧作家之一。文件 data/vondel-stcn.csv 包含了荷兰短标题目录（STCN）记录的其作品的 335 条书目记录。请使用 Python 的 csv 模块将此文件读入一个记录列表。每条记录应是一个包含四个元素的列表：(i) 出版年份，(ii) 标题，(iii) 作者姓名，(iv) 出版商姓名。
- 2. 使用 collections 模块中的 Counter 对象，构建冯德尔作品出版商的频率分布。打印出最常见的五个出版商。
- 3. 冯德尔作品的出版地点名称包含在出版商名称中。对于本练习，你可以假设地点名称是字符串的最后一个单词。编写一个过程来提取所有地点名称，并将它们存储在一个列表中。使用 Counter 对象构建频率分布，并打印出最常见的五个地点名称。

##### 中等

- 1. 在本练习中，我们将要求你为莎士比亚的《*罗密欧与朱丽叶*》和《*奥赛罗*》创建并绘制人物关系网络。XML 编码的剧本可在 data/folger/xml/Rom.xml 和 data/folger/xml/Oth.xml 找到。将这两种可视化与《*哈姆雷特*》的可视化进行比较。评论你观察到的任何差异。
- 2. 打印三个网络（即包括《*哈姆雷特*》的图）中每个网络的节点数和边数。哪个网络的节点数最多？哪个网络的边数最多？
- 3. 《*哈姆雷特*》的人物关系网络有 38 个节点和 73 条边。然而，节点之间*可能*存在许多其他边。也就是说，莎士比亚本可以选择让其他更多角色相互互动。这种潜在性被利用的程度称为网络密度。网络密度计算为已实现边数除以潜在边数。NetworkX 提供了函数 nx.density() 来计算网络密度。使用此函数计算三个人物关系网络的密度。哪个网络的密度最高？密度值与三个可视化结果相比如何？

##### 挑战

- 1. 在网络理论中，许多数学概念通常用于表征网络中单个节点的地位、行为或整体重要性。节点的“度”是一个简单的概念，它仅指一个节点参与的总边数（在无向图中）。在线查阅 NetworkX 中此函数的文档，并为每部文本（《*罗密欧与朱丽叶*》、《*奥赛罗*》和《*哈姆雷特*》）计算度最高的三个角色节点。结果是否将每部剧的同名主角排在最高位？*更具挑战性的版本：*度量还有一个“加权”变体，它不仅考察边的数量，还考察其强度。实现此变体，看看这是否改变了整体情况。
- 2. 梵高书信项目已对文森特·梵高（1853–1890）所有现存的书信（包括他写给别人的和收到的）进行了数字化编码。所有书信均遵循 TEI 指南以 XML 格式编码。完整的书信语料库可在文件夹 data/vangoghxml 中找到。在本练习中，你需要使用 lxml 模块加载并解析其中一封信。XML 编码的书信在根级别指定了两个命名空间。因此，为了轻松提取某些标签，我们需要指定一个命名空间映射，该映射包含两个命名空间的键和值。你应该使用的命名空间映射是：

```
NSMAP = {None: 'http://www.tei-c.org/ns/1.0',
         'vg': 'http://www.vangoghletters.org/ns/'}
```

加载并解析 XML 文件 data/vangoghxml/let001.xml。然后查询 XML 树以找到信件的作者（使用标签 author）和收件人（使用标签 vg:addressee）。

- 3. 梵高书信总共有 929 封。在本练习中，你需要提取所有信件的作者和收件人。为此，你需要编写一个 for 循环，遍历 data/vangoghxml 中的所有 XML 文件。有多种方法可以遍历目录中的所有文件，但一个非常方便的方法是使用 Python 的 os 模块中的 os.scandir() 函数。创建两个列表，authors 和 addressees，在其中存储每封信的作者和收件人。之后，回答以下三个问题：
    - (1) 文森特·梵高写了多少封信？
    - (2) 文森特·梵高收到了多少封信？
    - (3) 文森特·梵高给谁写的信最多？

## 3 使用向量空间模型探索文本

### 3.1 引言

在现实世界中，关于空间的推理简单而直接：我们对日常生活中两个地方相隔多远都有直观的估计，并且习惯于据此规划旅行路线。我们知道如何在网上数字地图甚至老式地图册中查找地点的位置。我们理解一个地方的经纬度坐标如何能捕捉其在地球上的确切位置。我们掌握这些数据如何能轻松用于检索附近的地点，即“邻里”的概念。即使对于完全虚构的世界，如中洲，研究也表明，读者会对文学叙事中编码的空间结构形成类似的概念（参见 Louwerse and Nick 2012; Louwerse, Hutchinson, and Cai 2012）。在本章中，我们将探讨这种空间推理能在多大程度上应用于文本数据：是否可能将文本仅仅视为空间中的点，它们具有精确的坐标，使我们能够计算两个文本之间的距离？是否可能将整个语料库绘制在抽象地图上并检查其内部结构？

为了以空间方式研究文本，我们需要一种能够使用“坐标系统”建模文本个体特征的表示方法——就像现实世界中的地点也有一组独特的坐标，描述其在不同维度上的属性（例如经度、纬度，以及海拔）。为此，我们将介绍*向量空间模型*，一种简单但强大的表示策略，帮助我们将文本文档编码成具体的数字（或“坐标”），以进行后续处理。文本即地图的隐喻将帮助读者理解为什么几何学，即对空间（点）的数学研究，在当今计算文本分析中如此核心（本章亦然）。就像真实地图上的位置一样，几何学为我们提供了成熟的方法来探索文本之间的关系、相似性和差异。有趣的是，这些方法通常对特定文档中哪些文本属性可能显著需要相对较少的假设。

为什么这种对（文本）数据的空间视角实际上是可取的？为了说明这种方法的潜力，本章将贯穿始终使用一个简单但真实世界的例子，即由 Schöch (2017) 在一篇论文中定量探索过的古典时期和启蒙时代（十七至十八世纪）法语戏剧语料库，该论文将作为本章的基准。我们将重点关注取自三个研究充分的子类型的剧作：*悲剧*、*喜剧*和*悲喜剧*。读者，即使完全不熟悉这种特定文学的人，也会对哪些文本将出现在这些流派中有非常清晰的预期，因为这些是流派标签。然而，同样的读者可能缺乏形式化地解释这种相似性并将他们自然的直觉以更具体的方式表达出来的依据。我们将探讨向量空间模型如何帮助我们从定量、几何的角度理解这些子类型之间的差异。当我们将这些不同的流派作为空间数据绘制时，会出现什么样的词汇差异（如果有的话）？悲喜剧子类型是否显示出喜剧和悲剧标志的词汇混合，还是相对更接近于其中一种构成流派？

本章的第一节（3.2 节）详细阐述了为准备真实语料库进行数值处理时可以采取的几个底层预处理步骤。它还讨论了将语料库转换为词袋表示的利弊，同时批判性地反思了在实际代码中实现这种模型时的众多设计选择。然后，在 3.3 节中，这些新见解与第二章的见解相结合，对上述介绍的戏剧文本进行专门的案例研究。为了高效地表示和处理表示为向量的文本，本章使用了 Python 的主要数值库 NumPy（3.5 节），它是许多 Python 数据分析库的核心（Walt, Colbert, and Varoquaux 2011）。对于尚未完全熟悉此包的读者，我们在本章末尾提供了介绍性概述，更熟练的编码者可以安全地跳过。最后，本章介绍了“最近邻”的概念（3.3.2 节），并解释了它如何用于研究法语文本集合。

### 3.2 从文本到向量

顾名思义，词袋表示法根据文本包含的单个单词对其进行建模，或者换句话说，在词汇层面进行建模。这种表示法丢弃了词语出现顺序中的任何可用信息。在词袋模型中，像 "the boy ate the fish"、"the fish ate the boy" 和 "the ate fish boy the" 这样的词序列都是等价的。虽然语言学家一致认为语法是人类语言的重要组成部分，但将文本表示为词袋却粗暴地忽略了这一信息：它通过简单地计算每个唯一单词在文本中出现的次数来建模文本，而不管它们在原始文档中的顺序或位置（Jurafsky and Martin, in press, chp. 6; Sebastiani 2002）。虽然丢弃此信息最初



#### 3.2.1 文本预处理

表 3.1
一个包含四个文档（行）和由四个词组成词汇表（列）的向量空间表示示例。对于每个文档，表格列出了每个词汇项的出现频率。

|       | roi | an ge | sang | per du |
|-------|-----|-------|------|--------|
| $d_{1}$ | 1   | 2     | 16   | 21     |
| $d_{2}$ | 2   | 2     | 18   | 19     |
| $d_{3}$ | 35  | 41    | 0    | 2      |
| $d_{4}$ | 39  | 55    | 1    | 0      |

乍一看，这种表示方法极其有限，但以词频来表示文本，经过数十年在信息检索和定量文本分析中的应用，已证明其有效性。

在使用向量空间模型时，一个语料库——即一个文档集合，每个文档被表示为词袋——通常被表示为一个矩阵，其中每一行代表集合中的一个文档，每一列代表集合词汇表中的一个词，每个单元格代表某个特定词在文档中出现的频率。在这种表格设置中，每一行可被解释为向量空间中的一个*向量*。以这种方式排列的矩阵通常被称为*文档-词矩阵*——或者，当行与词相关联、列与文档相关联时，称为*词-文档矩阵*。表 3.1 展示了一个文档-词矩阵的例子。

在这个表格中，每个文档 $d_i$ 被表示为一个向量，本质上是一列数字——在我们当前的例子中是词频。向量空间无非是一组数值向量的集合，这些向量可以相加，也可以乘以一个数。以这种方式表示的文档可以根据其*坐标*（或*分量*）进行比较。例如，通过比较四个文档的第二个坐标，我们观察到前两个文档（$d_1$ 和 $d_2$）的计数相似，这可能表明这两个文档在某种程度上更为相似。为了获得关于文档相似度更准确和全面的图景，我们需要使用*所有*分量来更整体地比较文档。在我们的例子中，每个文档代表四维向量空间中的一个点。我们可以假设相似的文档使用相似的词语，因此在这个空间中彼此邻近。为了说明这一点，我们演示如何使用第一和第三分量来可视化这些文档。

图 3.1 中的图表直观地表明，文档 $d_1$ 和 $d_2$ 在空间中占据相邻位置，两者都远离其他两个文档。随着维度数量的增加（现实世界文档的集合通常具有包含数万个独特词汇的词汇表），可视化分析文档之间的相似性将变得不可行。为了量化高维空间中两个文档之间的距离（或相似性），我们可以采用距离函数或度量，将两个向量之间的距离表示为一个非负数。此类距离度量的实现和应用将在第 3.3.1 节中讨论。

图 3.1. 四个文档（表示为向量）存在于二维空间的演示。

在对向量空间模型有了基本的理论理解之后，我们转向实现一个从纯文本构建文档-词矩阵的过程的实践部分。这本质上涉及三个连续的步骤。第一步，我们确定集合的词汇表，可选择使用每个独特词汇（类型）在语料库中出现频率的信息来过滤词汇表。第二步是计算词汇表中每个元素在每个独立文档中出现的次数。第三步也是最后一步，将第二步得到的词袋构建成一个文档-词矩阵。图 3.2 中最右边的表格表示此过程生成的文档-词矩阵。下一节将说明这在实践中如何运作。

表示文本文档的一种常见方式是使用字符串（与 Python 的 `str` 类型相关）。考虑以下代码块，它将上述图中的十个迷你文档表示为一个字符串列表。

图 3.2. 从文本集合中提取文档-词矩阵。

```python
corpus = [
    "D'où me vient ce désordre, Aufide, et que veut dire",
    "Madame, il était temps qu'il vous vînt du secours:",
    "Ah! Monsieur, c'est donc vous?",
    "Ami, j'ai beau rêver, toute ma rêverie",
    "Ne me parle plus tant de joie et d'hyménée;",
    "Il est vrai, Cléobule, et je veux l'avouer,",
    "Laisse-moi mon chagrin, tout injuste qu'il est;",
    "Ton frère, je l'avoue, a beaucoup de mérite;",
    "J'en demeure d'accord, chacun a sa méthode;",
    "Pour prix de votre amour que vous peignez extrême,"
]
```

为了构建语料库中每个“文本”的词袋表示，我们必须首先将字符串处理成不同的词。这个过程称为“分词”或“词语分割”。一个简单的分词器可能会沿着（连续的）空格分割文档。在 Python 中，这样的分词器可以通过使用字符串方法 `split()` 来简单实现。如下面的代码块所示，该方法采用一种分词策略，即令牌由一个或多个空格实例（例如空格、制表符、换行符）分隔：

```python
document = corpus[2]
print(document.split())
```

['Ah!', 'Monsieur', ',', 'c\'est', 'donc', 'vous?']

所使用的分词策略往往对最终文档-词矩阵的组成产生深远影响。例如，如果我们决定不将单词小写化，*Il*（‘他’）会被视为不同于 *il*，而我们通常会认为它们是同一词*类型*的实例。一个同样重要的问题是，我们是否应该包含或忽略标点符号。那么缩写词形呢？*qu'il* 是否应该还原为 *que* 和 *il*？

这些选择看似简单，但它们可能对最终的文本表示，以及随后基于此表示的分析产生强烈影响。遗憾的是，除了建议仔细记录分词程序外，这里很难提供具体的建议。为了说明其复杂性，考虑建模文本之间主题差异的问题。对于这个问题，某些语言标记，如标点符号，可能并不相关。然而，对于另一个问题，相同的语言标记可能至关重要。例如，在作者归属研究中，已证明标点符号是作者身份最强的预测指标之一（Grieve 2007）。我们之前谈到文本小写化，这是另一个常见的预处理步骤。在这里，我们也应该意识到它对最终文本表示的某些后果。例如，它使在后续分析中识别专有名词或句子开头变得复杂。有时，减少文本表示中记录的信息是出于必要性：研究人员可能只有固定的计算资源预算来分析语料库。

这里最好的建议是遵循既定的策略，并详尽地记录所采取的预处理步骤。分发预处理中使用的代码是一个非常好的主意。许多应用使用现成的分词器来预处理文本。在下面的例子中，我们应用 *Natural Language ToolKit*（NLTK）（Bird, Klein, and Loper 2009）提供的一个针对法语优化的分词器，并将语料库中的每个文档分割成一个词语令牌列表：

```python
import nltk
import nltk.tokenize

# download the most recent punkt package
nltk.download('punkt', quiet=True)

document = corpus[3]
print(nltk.tokenize.word_tokenize(document, language='french'))
```

['Ami', ',', "j'ai", 'beau', 'rêver', ',', 'toute', 'ma', 'rêverie']

可以观察到，这个分词器能正确分割句末标点（如句号），但保留了缩略形式，如 j'ai。需要注意的是，附着形式 j 并未被还原为 je。这个例子说明了分词器可能带有一定的预设假设，这些假设应当通过明确说明（例如，准确指明分析中所用的具体分词器）来加以澄清。

根据当前的分词结果，去除（重复的）孤立标点符号可以通过过滤非标点标记来实现。为此，我们实现了一个名为 `is_punct()` 的简单实用函数，它用于检查给定的输入字符串是否是单个标点符号或一系列标点符号：

```
import re

PUNCT_RE = re.compile(r'[^\w\s]+$')

def is_punct(string):
    """检查 STRING 是否是一个标点符号或一系列标点符号。

    参数:
        string (str): 要检查是否包含标点符号的字符串。

    返回:
        bool: 如果字符串是（一系列）标点符号则返回 True，否则返回 False。

    示例:
        >>> is_punct("!")
        True
        >>> is_punct("Bonjour!")
        False
        >>> is_punct("¿Te gusta el verano?")
        False
        >>> is_punct("...")
        True
        >>> is_punct("«..."")
        True

    """
    return PUNCT_RE.match(string) is not None
```
该函数使用了正则表达式 `[^\w\s]+$`。对于正则表达式记忆有些模糊的读者，我们简要解释其组成部分。`\w` 匹配 Unicode 字符（包括数字字符），`\s` 匹配 Unicode 空白字符。通过使用集合表示法 `[]` 和否定符号 `^`，即 `[^\w\s]`，该正则表达式匹配任何*不*被 `\w` 或 `\s` 匹配的字符，即不是单词或空白字符，从而是标点字符。`+` 表示该表达式应匹配一个或多个标点字符，`$` 匹配字符串的末尾，这确保了字符串只有在完全由标点字符组成时才会被匹配。

使用 `is_punct()` 函数，可以通过 `for` 循环或列表推导式来过滤所有非标点标记。以下代码块展示了这两种循环机制的用法，它们本质上是等价的：

```
tokens = nltk.tokenize.word_tokenize(corpus[2], language='french')
```

```
# 使用标准 for 循环
tokenized = []
for token in tokens:
    if not is_punct(token):
        tokenized.append(token)
print(tokenized)
```

```
# 使用列表推导式
tokenized = [token for token in tokens if not is_punct(token)]
print(tokenized)
```
['Ah', 'Monsieur', "c'est", 'donc', 'vous']
['Ah', 'Monsieur', "c'est", 'donc', 'vous']

在分词并移除标点后，我们得到一个字母数字字符串序列（"单词"或"词符"）。理想情况下，我们将这些预处理步骤封装在单个函数中，例如 `preprocess_text()`，它返回一个词符列表并移除所有孤立的标点符号。考虑以下实现：

```
def preprocess_text(text, language, lowercase=True):
    """预处理文本。

    执行一个文本预处理过程，该过程将一个字符串对象转换为不含标点符号的词符列表。

    参数:
        text (str): 代表文本的字符串。
        language (str): 指定文本语言的字符串。
        lowercase (bool, optional): 设置为 True 以将所有词符转换为小写形式。默认为 True。

    返回:
        list: 从文本中提取的词符列表，不包括标点符号。

    示例:
        >>> preprocess_text("Ah! Monsieur, c'est donc vous?", 'french')
        ["ah", "monsieur", "c'est", "donc", "vous"]

    """
    if lowercase:
        text = text.lower()
    tokens = nltk.tokenize.word_tokenize(text, language=language)
    tokens = [token for token in tokens if not is_punct(token)]
    return tokens
```
`lowercase` 参数可用于将所有词符转换为小写形式。为了测试这个新函数，我们将其应用于 `corpus` 中的一些示例文档：

```
for document in corpus[2:4]:
    print('Original:', document)
    print('Tokenized:', preprocess_text(document, 'french'))
```
Original: Ah! Monsieur, c'est donc vous?
Tokenized: ['ah', 'monsieur', "c'est", 'donc', 'vous']
Original: Ami, j'ai beau rêver, toute ma rêverie
Tokenized: ['ami', "j'ai", 'beau', 'rêver', 'toute', 'ma', 'rêverie']

解决了文档字符串语料库的预处理问题后，我们可以继续进行构建文档-词项矩阵所需的后续步骤。默认情况下，语料库的词汇表将包含所有文档中的所有单词（即所有唯一的单词类型）。然而，我们也可以采用不同的策略来构建词汇表。这里同样适用的一个有用经验法则是：我们应尽量限制词汇表中的单词数量，以得到一个紧凑的模型，同时又不丢弃潜在有用的信息。因此，通常会应用一个阈值或频率截断值，忽略信息量较少的词汇项。例如，我们可以决定忽略在整个语料库中只出现一次的单词（所谓的“哈帕克斯词”或简称“哈帕克斯”）。要建立这样的词汇表，通常需要扫描整个语料库，并统计每个唯一单词的出现次数。随后，我们从词汇表中移除所有只出现一次的单词。给定一个项目序列（例如列表或元组），在 Python 中统计项目数量是直接了当的，尤其是在使用专门的 `Counter` 对象时（这在第二章中讨论过）。在下面的示例中，我们计算 `corpus` 中所有标记的频率：

```
import collections

vocabulary = collections.Counter()
for document in corpus:
    vocabulary.update(preprocess_text(document, 'french'))
```
`Counter` 实现了一些专门用于方便快速计数的方法。例如，`Counter.most_common` 方法返回出现频率最高的 $n$ 个项目：

```
print(vocabulary.most_common(n=5))
```
[('et', 3), ('vous', 3), ('de', 3), ('me', 2), ('que', 2)]

如观察所见，词汇表中最常见的单词是功能词（或通常称为“停用词”），例如 *me*（人称代词）、*et*（连词）和 *de*（介词）。频率列表中排名靠后的单词通常是内容词，其意义比功能词更具体。这种单词类型的基本区别将在本书的不同地方再次出现（例如，见第 8 章）。使用上面构建的 `Counter` 对象，很容易构建一个忽略这些哈帕克斯词的词汇表：

```
print('原始词汇表大小:', len(vocabulary))
pruned_vocabulary = {
    token for token, count in vocabulary.items() if count > 1
}
print(pruned_vocabulary)
print('精简后的词汇表大小:', len(pruned_vocabulary))
```
原始词汇表大小: 66
{'il', 'est', 'a', 'je', 'me', "qu'il", 'que', 'vous', 'de', 'et'}
精简后的词汇表大小: 10

为加深印象，Python 集合是一种非常适合表示词汇表的数据结构。Python 集合，与其在数学中的同名概念一样，是一个无序且元素不重复的序列。因为集合只记录不同的元素，所以我们能确保其中出现的所有单词都是唯一的。类似地，我们可以构建一个排除 *n* 个最频繁标记的词汇表：

```
n = 5
print('原始词汇表大小:', len(vocabulary))
pruned_vocabulary = {token for token, _ in vocabulary.most_common()[n:]}
print('精简后的词汇表大小:', len(pruned_vocabulary))
```
原始词汇表大小: 66
精简后的词汇表大小: 61

请注意，使用如此简单的频率阈值确实可以大幅缩减精简后词汇表的大小。概括这两个具体程序，我们现在可以实现一个 `extract_vocabulary()` 函数，该函数根据给定的最小和最大频率计数从已分词的语料库中提取词汇表：

```
def extract_vocabulary(tokenized_corpus,
                      min_count=1,
                      max_count=float('inf')):
    """从已分词的语料库中提取词汇表。

    参数:
        tokenized_corpus (list): 表示为字符串列表的列表的已分词语料库。
        min_count (int, optional): 词汇表项在语料库中的最小出现次数。
```



max_count（整数，可选）：语料库中某个词汇项的最大出现次数。默认为 inf。

返回值：
列表：按字母顺序排列的语料库中唯一单词列表，其出现频率符合指定的最小和最大计数要求。

示例：
```python
>>> corpus = [['the', 'man', 'love', 'man', 'the'],
...            ['the', 'love', 'book', 'wise', 'drama'],
...            ['a', 'story', 'book', 'drama']]
>>> extract_vocabulary(corpus, min_count=2)
['book', 'drama', 'love', 'man', 'the']
```

```python
vocabulary = collections.Counter()
for document in tokenized_corpus:
    vocabulary.update(document)
vocabulary = {
    word for word, count in vocabulary.items()
    if count >= min_count and count <= max_count
}
return sorted(vocabulary)
```

请注意，默认的最大计数设置为无穷大（max_count=float('inf')）。这确保了除非另有指定，否则不会过滤掉任何高频词。该函数可以按如下方式调用：

```python
tokenized_corpus = [
    preprocess_text(document, 'french') for document in corpus
]
vocabulary = extract_vocabulary(tokenized_corpus)
```

一旦确定了所需的词汇表，我们就可以继续进行创建文档-术语矩阵的第二步。回顾一下，第二步包括确定词汇表中的每个单词在每个文档中出现的次数。有多种实现方式。我们将演示其中两种。首先，我们将向量空间模型表示为一个 Counter 对象列表，每个文档对应一个 Counter 对象。使用列表推导式，可以轻松实现如下：

```python
bags_of_words = []
for document in tokenized_corpus:
    tokens = [word for word in document if word in vocabulary]
    bags_of_words.append(collections.Counter(tokens))
```

```python
print(bags_of_words[2])
```

```
Counter({'ah': 1, "c'est": 1, 'donc': 1, 'monsieur': 1, 'vous': 1})
```

当我们打印上面虚拟语料库中的第二个文档时，可以看到 Counter 对象不会在文档中存储计数为零的单词，这就是为什么我们语料库中的一些 Counter 对象只包含很少的元素。这种数据类型在内存影响方面是高效的，因为无需为文本中未出现的项目预留内存。相比之下，文档-术语矩阵的传统表格表示使用更多内存，因为它会分配内存来存储零计数。下一个代码块中使用 corpus2dtm() 函数构建了这样一种更冗长的表示。所谓的“稀疏矩阵”（例如，来自 scipy.sparse 库）克服了此类频率表中的稀疏性问题，并将在本书接下来的章节中出现（例如，参见第 8 章）。

```python
def corpus2dtm(tokenized_corpus, vocabulary):
    """将分词后的语料库转换为文档-术语矩阵。

    参数：
        tokenized_corpus (列表)：分词后的语料库，表示为字符串列表的列表。
        vocabulary (列表)：唯一单词列表。

    返回值：
        列表：一个列表的列表，表示语料库中每个文档的术语在 `vocabulary` 中的频率。

    示例：
        >>> tokenized_corpus = [['the', 'man', 'man', 'smart'],
                               ['a', 'the', 'man', 'love'],
                               ['love', 'book', 'journey']]
        >>> vocab = ['book', 'journey', 'man', 'love']
        >>> corpus2dtm(tokenized_corpus, vocabulary)
        [[0, 0, 2, 0], [0, 0, 1, 1], [1, 1, 0, 1]]

    """
    document_term_matrix = []
    for document in tokenized_corpus:
        document_counts = collections.Counter(document)
        row = [document_counts[word] for word in vocabulary]
        document_term_matrix.append(row)
    return document_term_matrix
```

```python
document_term_matrix = corpus2dtm(tokenized_corpus, vocabulary)
```

变量 document_term_matrix 现在包含了语料库的表格表示。每一行对应一个文档，每一列对应词汇表中的一个元素。表 3.2 显示了此表的前几行和几列。

#### 表 3.2

法文文本玩具语料库文档-术语矩阵表示的初始行和若干列。行使用从零开始的索引进行编号，列标题显示词汇表的相应元素。

| a | ah | ami | amour | ... | cléobule | d'accord | d'hyménée | d'où |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | ... | 0 | 0 | 0 | 1 |
| 1 | 0 | 0 | 0 | ... | 0 | 0 | 0 | 0 |
| 2 | 0 | 1 | 0 | ... | 0 | 0 | 0 | 0 |
| 3 | 0 | 0 | 1 | ... | 0 | 0 | 0 | 0 |
| 4 | 0 | 0 | 0 | ... | 0 | 0 | 1 | 0 |

虽然 Python 的列表是*构建*文档-术语矩阵的便捷数据类型，但在需要访问和操作矩阵时就不那么有用了。接下来，我们将使用 Python 的标准科学计算包 NumPy，它使我们能够使用更少的计算资源和更少的努力来存储和分析文档-术语矩阵。为了不打乱本章的叙述流程，我们在此不详细介绍这个包：经验较少的读者可以参考本章末尾的入门概述，其中相当详细地讨论了该包的主要特点（第 3.5 节）。

### 3.3 映射类型

#### 加载语料库

在前面的内容中，我们已经演示了如何构建文档-术语矩阵，以及创建此文本表示通常涉及哪些文本预处理步骤（例如，文本清洗和字符串分割）。这个文档-术语矩阵现在准备好被转换成二维 NumPy 数组，从而能够更高效地存储和操作。得到的对象的 shape 属性可以打印出来，以验证表格的维度是否仍然正确对应于我们原始的向量空间模型（即，10 行，每个文档一行，66 列，词汇表中每个术语一列）。

```python
import numpy as np
```

```python
document_term_matrix = np.array(document_term_matrix)
print(document_term_matrix.shape)
```

```
(10, 66)
```

向量空间模型已被证明对于众多计算文本数据的方法（如文本分类、信息检索和风格计量学（参见第 8 章））具有不可估量的价值。在本章的剩余部分，我们将使用一个真实世界语料库的向量空间表示。研究对象将是一部法国古典主义与启蒙时期（17 世纪至 18 世纪）的戏剧集，其中包含法国戏剧史上著名人物（如莫里哀和皮埃尔·高乃依）的作品。使用向量空间模型，我们旨在说明词袋模型如何有助于研究语料库中三个子类型之间的词汇差异。在深入探讨语料库中的类型信息细节之前，让我们首先将这部法国戏剧集加载到内存中，然后将其转换为文档-术语矩阵。

正在研究的戏剧文本集是更大的*Théâtre Classique*语料库的一部分，该语料库由 Paul Fièvre 在 http://www.theatre-classique.fr/ 上策划。除了其范围和质量之外，此数据集的一个显著特点是所有文本均以精心编码的 XML 格式提供（参见上一章的第 2.6 节）。下面显示了其中一个 XML 文件（504.xml）的摘录，为节省空间进行了轻微编辑：

```xml
<div1 type='acte' n='1'>
  <head>ACTE I</head>
  <stage>Le Théâtre représente un salon où il y a plusieurs issues.</stage>
  <div2 type='scene' n='1'>
    <head>SCÈNE PREMIÈRE.</head>
    <sp who='FABRICE'>
      <speaker>FABRICE, seul.</speaker>
      <stage>ARIETTE.</stage>
      <l id="1">J'aime l'éclat des Françaises,</l>
      <l id="2">L'air fripon des Milanaises,</l>
      <l id="3">La fraîcheur des Hollandaises,</l>
      <l id="4">Le port noble des Anglaises ;</l>
      <l id="5">Allemandes, Piémontaises,</l>
      <l id="6">Toutes m'enivrent d'amour,</l>
      <l id="7">Et m'enflamment tour tour !....</l>
      <l id="8">Mais mon aimable Jeanette</l>
      <l id="9">Est si belle, si bien faite,</l>
      <l id="10">Qu'elle fait tourner la tête ;</l>
      <l id="11">Elle enchante tous les yeux,</l>
      <l id="12">Elle est l'objet de mes vœux.</l>
      <l id="13">J'aime l'éclat, etc.</l>
      <stage>Il sort.</stage>
    </sp>
  </div2>
</div1>
```

该集包含不同戏剧（子）类型的剧作，其中三种将在本章中进行研究：喜剧、悲剧和悲喜剧。每部戏剧的类型都编码在 <genre> 标签中，并且，如上文摘录所示，这些戏剧中的所有口头文本（即直接对话）都包含在 <l> 标签内。其余文本位于 <p> 标签内。



#### 探索语料库

两个元素都可以通过简单的XPath表达式（参见上一章第2.6节）检索，如以下代码块所示：

```python
import os
import lxml.etree
import tarfile

tf = tarfile.open('data/theatre-classique.tar.gz', 'r')
tf.extractall('data')

subgenres = ('Comédie', 'Tragédie', 'Tragi-comédie')

plays, titles, genres = [], [], []
for fn in os.scandir('data/theatre-classique'):
    # Only include XML files
    if not fn.name.endswith('.xml'):
        continue
    tree = lxml.etree.parse(fn.path)
    genre = tree.find('//genre')
    title = tree.find('//title')
    if genre is not None and genre.text in subgenres:
        lines = []
        for line in tree.xpath('//l|//p'):
            lines.append(' '.join(line.itertext()))
        text = '\n'.join(lines)
        plays.append(text)
        genres.append(genre.text)
        titles.append(title.text)
```

让我们检查一下该语料库中戏剧子类型（此后简称为“类型”）的分布情况（见图3.3）：

```python
import matplotlib.pyplot as plt

counts = collections.Counter(genres)

fig, ax = plt.subplots()
ax.bar(counts.keys(), counts.values(), width=0.3)
ax.set(xlabel="genre", ylabel="count")
```

我们显然有一个相对偏斜的分布：最常见的喜剧类型数量几乎是亚军悲剧类型的两倍。而好奇的悲喜剧类型——其名称中的矛盾修辞法暗示着它是喜剧和悲剧的奇特混合——作为类型标签在数据集中则要少见得多。

![图3.3. 《经典戏剧》语料库中戏剧子类型的分布](img/cae2854033051047b827a2ff337bc3c4_107_0.png)

迄今为止，我们讨论文学类型时表面上的直截了当，从文学理论（例如，Devitt 1993；Stephens and McCallum 2013）乃至更广泛的文化理论（Chandler 1997）的角度来看，并不完全合理。尽管在谈论文学时，“类型”似乎是一个（误导性地）直观的概念，但它也是一个极具争议性和争议性的概念：类型仅仅是人们用来指代某些“文本变体”或“文本模式”的惯例标签，而这些文本变体或模式很难用明确、更不用说客观的标准来界定。它们当然不是互斥的——一部“侦探小说”也可能是一部“爱情小说”——并且它们可以在复杂的层次结构中重叠——一部“侦探小说”可以被视为“惊悚小说”的下义词。此外，类型属性可以从文本的各个层面提取，包括风格、主题和背景，成功的作者通常喜欢融合类型（例如，“历史惊悚小说”）。因此，类型分类很少不遭质疑，其应用可能是一个高度主观的问题，个人品味或学者所依据的范式将发挥重要作用。由于类型研究涉及的（跨）主观性，量化方法可以为类型分类提供有价值的第二种意见，就像保罗·菲乌夫提供的那样。这个语料库中的文本是否存在任何词汇差异，似乎与提出的分类相关，或者可能与之矛盾？词袋模型中的文本属性能否为悲喜剧的特殊地位提供新的视角？等等。

将剧本加载到内存后，我们可以将该集合转换为文档-词矩阵。在以下代码块中，我们首先使用之前定义的`preprocess_text()`函数对每个剧本进行预处理，该函数返回每个剧本的小写词元列表。随后，我们使用`extract_vocabulary()`构建词汇表，并剪除所有在集合中出现少于两次的词。最后一步是通过计算集合中每个文档的所有剩余词汇的词元计数来组装文档-词矩阵。

```python
plays_tok = [preprocess_text(play, 'french') for play in plays]
vocabulary = extract_vocabulary(plays_tok, min_count=2)
document_term_matrix = np.array(corpus2dtm(plays_tok, vocabulary))
```

```python
print(f"document-term matrix with "
      f"|D| = {document_term_matrix.shape[0]} documents and "
      f"|V| = {document_term_matrix.shape[1]} words.")
```

document-term matrix with |D| = 498 documents and |V| = 48062 words.

我们现在可以开始分析了：我们已经以NumPy矩阵（一个二维数组）和标签列表的形式，拥有了一个高效的词袋表示，该列表明确地编码了该表中每个文档向量的类型。

让我们首先天真地绘制可用文档，就好像词袋模型中两个特定词的频率计数就是地图上简单的二维坐标一样。在Schöch（2017）的先前工作中，对这些类型具有相当强区分力的两个词是“monsieur”（*先生*）和“sang”（*血*），因此我们将使用这些词作为起点。我们可以从文档-词矩阵中选择相应的列，首先在词汇表中检索它们的索引。词汇表中单词的索引与词袋表中相应列的索引对齐：因此，我们将始终使用词汇表中某个项目的索引，从词袋模型中检索正确的频率列。（第4章详细讨论的Pandas库，在处理所谓的DataFrame对象时，大大简化了这一过程。）

```python
monsieur_idx = vocabulary.index('monsieur')
sang_idx = vocabulary.index('sang')
```

```python
monsieur_counts = document_term_matrix[:, monsieur_idx]
sang_counts = document_term_matrix[:, sang_idx]
```

虽然NumPy针对数值数据进行了优化，但字符串列表也可以转换为数组。为了方便稍后检索特定类型标签在列表中的位置，我们也将对我们的类型标签列表执行同样的操作：

```python
genres = np.array(genres)
```

列向量`monsieur_counts`和`sang_counts`长度相同，包含每个文档中两个词的频率计数。现在，使用相应类型标签列表中的标签，我们可以将每个文档绘制为由两个计数向量定义的二维空间中的一个点。请仔细注意在for循环中传递给scatter()函数的前两个参数，在该循环中我们遍历三种类型：使用“布尔索引”机制，我们选择相关文档的频率计数，并将它们作为一组绘制在每次迭代中。图3.4是使用以下代码块生成的：

![图3.4](img/cae2854033051047b827a2ff337bc3c4_109_0.png)

```python
fig, ax = plt.subplots()

for genre in ('Comédie', 'Tragédie', 'Tragi-comédie'):
    ax.scatter(
        monsieur_counts[genres == genre],
        sang_counts[genres == genre],
        label=genre,
        alpha=0.7)

ax.set(xlabel='monsieur', ylabel='sang')
plt.legend()
```

这个初始的“文本地图”告诉了我们什么？从这个图中我们可以看出，这两个词的使用似乎非常独特。许多悲剧似乎大量使用“sang”一词，而该词在喜剧中几乎不存在。相反，“monsieur”一词明显受到喜剧作者的青睐，它可能主要用作呼语，因为据说对话在这一特定子类型中更为典型（Schöch 2017）。有趣的是，悲喜剧似乎介于其他两种类型之间，因为它们似乎对这些词的极端频率要少得多。

#### 类型向量

我们是否有更客观的方法来验证这些印象？第一个选择是采取更综合的观点，查看这些术语在三种类型中的平均使用情况。在下面的代码块中，我们计算每个类型子群的几何平均值或“质心”。这在NumPy中很容易实现，它有一个专用的`numpy.mean()`函数，我们可以将其应用于整个词袋模型。通过将axis参数设置为零，我们表明我们对按列计算的平均值感兴趣（而不是，例如，我们需要指定axis=1来按行计算平均值）。（如果这一切对你来说都是新的，请学习第3.5节的材料。）注意我们如何再次利用布尔索引机制，在下面的每一行中仅检索与特定类型相关的向量：

```python
tr_means = document_term_matrix[genres == 'Tragédie'].mean(axis=0)
co_means = document_term_matrix[genres == 'Comédie'].mean(axis=0)
tc_means = document_term_matrix[genres == 'Tragi-comédie'].mean(axis=0)
```

得到的平均向量将为词汇表中的每个词保存一个一维列表或向量：

```python
print(tr_means.shape)
```

```
(48062,)
```

我们仍然可以使用预先计算的索引从这些摘要向量中检索单个词的平均频率：

```python
print('Mean absolute frequency of "monsieur"')
print(f'  in comédies: {co_means[monsieur_idx]:.2f}')
print(f'  in tragédies: {tr_means[monsieur_idx]:.2f}')
print(f'  in tragi-comédies: {tc_means[monsieur_idx]:.2f}')
```

Mean absolute frequency of "monsieur"
in comédies: 45.46
in tragédies: 1.20
in tragi-comédies: 8.13

这些词的平均频率再次揭示了我们三种类型之间的显著差异。这在将平均值绘制在散点图中时也变得明显（见图3.5）：

```python
fig, ax = plt.subplots()

ax.scatter(co_means[monsieur_idx], co_means[sang_idx], label='Comédies')
ax.scatter(tr_means[monsieur_idx], tr_means[sang_idx], label='Tragédie')
```

#### 3.3.1 计算文档之间的距离

让我们稍作停顿，仔细看看我们语料库以三个质心形式呈现的简化表示。本章旨在探索如何使用词袋模型将空间推理应用于文本。在这个模型定义的空间中，我们现在应该明白，为什么具有相似向量表示的文档彼此更为接近。本章接下来的设想是：向量之间的几何距离确实可以作为人类判断两篇文档不相似性的代理指标。为了实践这一点，需要选择一个精确的向量空间距离定义。让我们回顾并说明一些计算文档向量之间距离的既定方法，并基于我们的三个体裁向量进行演示。为简化起见，我们为每个体裁定义一个向量。我们将使用这个“迷你”向量空间中的点来介绍一些既定的距离度量。

#### 欧几里得距离

让我们从空间中两点之间可能最直观的距离开始，即“直线距离”。欧几里得距离直观地衡量连接两点的直线长度。这些直线在图3.6中以灰色显示。计算这些直线的确切长度需要应用欧几里得距离。使用数学符号，我们将一个向量表示为 \vec{x}。因此，给定两个具有n个坐标的向量 \vec{a} 和 \vec{b}，连接两点的直线长度计算如下：

$$d_2(\vec{a}, \vec{b}) = \sqrt{\sum_{i=1}^n (a_i - b_i)^2}$$

并非所有人都熟悉这些数学符号，因此让我们简要解释如何阅读这个公式。首先，$d_2$ 是一个接受两个向量（$\vec{a}$ 和 $\vec{b}$）的函数。其次，$\sum_{i=1}^{n}$ 是一个求和符号（sigma符号），它是表达变量值之和的便捷记法。这里的值是向量 $\vec{a}$ 的第 $i$ 个值与向量 $\vec{b}$ 的第 $i$ 个值之间的平方差，即 $(a_i - b_i)^2$。我们对所有 $n$ 个坐标计算这些差异（因此sigma符号上方有小 $n$；下方的表达式 $i = 1$ 表示我们从序列的第一个元素开始）。最后，我们对这个总和取平方根（$\sqrt{\cdot}$）。有时，公式的细节以代码形式会变得更清晰。欧几里得距离的公式相对容易翻译成下面的Python函数（得益于NumPy的简洁性，它基本可以归结为一行代码）：

```python
def euclidean_distance(a, b):
    """Compute the Euclidean distance between two vectors.

    Note: `numpy.linalg.norm(a - b)` performs the
    same calculation using a slightly faster method.

    Arguments:
        a (numpy.ndarray): a vector of floats or ints.
        b (numpy.ndarray): a vector of floats or ints.

    Returns:
        float: The euclidean distance between vector a and b.

    Examples:
        >>> import numpy as np
        >>> a = np.array([1, 4, 2, 8])
        >>> b = np.array([2, 1, 4, 7])
        >>> round(euclidean_distance(a, b), 2)
        3.87
    """
    return np.sqrt(np.sum((a - b)**2))
```

在下面的代码块中，我们将此距离度量应用于三个向量的两两组合：

```python
tc = euclidean_distance(tragedy, comedy)
print(f'tragédies - comédies: {tc:.2f}')

ttc = euclidean_distance(tragedy, tragedy_comedy)
print(f'tragédies - tragi-comédies: {ttc:.2f}')

ctc = euclidean_distance(comedy, tragedy_comedy)
print(f' comédies - tragi-comédies: {ctc:.2f}')
```

tragédies - comédies: 50.84
tragédies - tragi-comédies: 12.98
comédies - tragi-comédies: 39.88

得到的距离清楚地证实了我们在图表中得到的视觉印象：悲剧喜剧混合体相对于喜剧而言与悲剧更为相似（即更相似），因为在我们的例子中，对应向量之间的距离更小。

#### 余弦距离

对欧几里得距离的一个有趣替代是几何学中著名的余弦距离，它可能是计算文档向量之间不相似性时最广泛使用的度量。当计算空间中两个文档之间的距离时，欧几里得距离直接查看两个文档的精确坐标：可以这么说，它用一条直线连接它们，并返回那条线的长度。然而，余弦距离对此则采取了完全不同的视角：它主要不关心这两个点本身，而是将它们解释为从空间原点出发的箭头或向量——这些向量在图3.7中以灰色虚线显示。

为了估算两个文档之间的相似性，该度量将测量由它们定义的两个向量之间角度的大小。两个向量之间的相似性是通过它们之间夹角的余弦值来衡量的，因为角度的余弦值随着角度的减小而增大。因此，根据这个度量，指向相同方向（即它们之间夹角很小）的向量将被评为彼此接近，即使向量的大小差异很大且连接它们的直线长度很长。

计算两个向量 $\vec{a}$ 和 $\vec{b}$ 之间余弦距离的数学公式稍微复杂一些：

$$ d_{\cos}(\vec{a}, \vec{b}) = 1 - \frac{\vec{a} \cdot \vec{b}}{|\vec{a}| |\vec{b}|} \quad (3.2) $$

让我们稍微解析一下这个公式。右边分数中的分子涉及一个*点积*。这是将 $\vec{a}$ 中的每个元素与其在 $\vec{b}$ 中对应的元素相乘后求和，即：

$$ \vec{a} \cdot \vec{b} = \sum_{i=1}^n a_i b_i = a_1 b_1 + a_2 b_2 + \dots + a_n b_n. \quad (3.3) $$

使用NumPy，点积可以通过 `numpy.dot()` 计算（见下文）。在分数的分母中，我们看到如何计算 $\vec{a}$ 和 $\vec{b}$ 的向量范数（也称为长度或大小），即 $|\vec{a}|$ 和 $|\vec{b}|$，然后将这两个数字相乘。向量的范数可以使用以下函数计算：

```python
def vector_len(v):
    """Compute the length (or norm) of a vector."""
    return np.sqrt(np.sum(v**2))
```

还有一个方面需要解释：公式中的分数被从1中减去。为什么是这样？公式中的分数实际上对应于余弦*相似性*（对于非负向量，它始终介于0和1之间）。为了将这个数字转换为距离，我们取其补数，即用1减去它。

有了这些见解，我们现在就可以实现一个计算向量之间余弦距离的函数了：

```python
def cosine_distance(a, b):
    """Compute the cosine distance between two vectors.

    Arguments:
        a (numpy.ndarray): a vector of floats or ints.
        b (numpy.ndarray): a vector of floats or ints.

    Returns:
        float: cosine distance between vector a and b.
```



注意：
    另请参阅 scipy.spatial.distance.cdist

```
示例：
    >>> import numpy as np
    >>> a = np.array([1, 4, 2, 8])
    >>> b = np.array([2, 1, 4, 7])
    >>> round(cosine_distance(a, b), 2)
    0.09

"""
return 1 - np.dot(a, b) / (vector_len(a) * vector_len(b))
```

我们可以再次计算向量之间的距离：

```
tc = cosine_distance(tragedy, comedy)
print(f'tragédies - comédies:        {tc:.2f}')

ttc = cosine_distance(tragedy, tragedy_comedy)
print(f'tragédies - tragi-comédies: {ttc:.2f}')

ctc = cosine_distance(comedy, tragedy_comedy)
print(f' comédies - tragi-comédies: {ctc:.2f}')

tragédies - comédies:        0.93
tragédies - tragi-comédies:  0.10
 comédies - tragi-comédies:  0.51
```

余弦距离与欧几里得距离的结果一致：悲剧与悲喜剧之间的夹角相对较小。

#### 街区距离

街区距离是一种度量标准，它通过计算两个点在空间中的坐标绝对差之和来确定它们之间的距离。（街区距离也称为曼哈顿距离和 $L_1$ 距离。）为了直观理解其实际含义，请看图 3.8 中所示的曼哈顿区域。
想象一下，你站在第十大道和第 39 街的交叉口（位置 A），你想去第三大道和第 47 街的交叉口（位置 B）吃午饭。那有多远？暂时忽略飞行的可能性，你应该沿着曼哈顿街道的网格状结构行进。如果你按照地图上指示的路线，你会向东走 4 个街区，向北走 4 个街区，再向东走 5 个街区，最后再向北走 5 个街区。总计 18 个街区，本质上，街区距离就是如此：两个点之间的水平和垂直距离之和。让我们

通过向量空间模型探索文本 • 103

![](img/cae2854033051047b827a2ff337bc3c4_117_0.png)

更正式地描述这一点。给定空间中两个点 $a$ 和 $b$，其坐标分别为 $a_1,a_2$ 和 $b_1,b_2$，街区距离 $d$ 可以使用以下方程计算：

$$d_1(a, b) = |a_1 - b_1| + |a_2 - b_2|$$ (3.4)

将曼哈顿示例中的数字代入，我们得到：$d_1(A, B) = |0 - 9| + |9 - 0| = 18$。注意，我们需要计算两个值之间的绝对差（即 $|x - y|$），因为两点之间的距离永远不能为负——这是 *距离函数* 定义的一部分。就像地理地标一样，当文档被表示为空间中的点时，我们也可以计算它们之间的街区距离。然而，由于文档向量通常包含大量维度，因此需要更通用的街区距离公式。使用求和符号（$\Sigma$），我们可以写出以下公式：

$$d_1(\vec{a}, \vec{b}) = \sum_{i=1}^{n} |a_i - b_i|$$ (3.5)

该公式在 Python 中可以实现如下：

```
def city_block_distance(a, b):
    """Compute the city block distance between two vectors.

    Arguments:
        a (numpy.ndarray): a vector of floats or ints.
        b (numpy.ndarray): a vector of floats or ints.

    Returns:
        {int, float}: The city block distance between vector a and b.

    Examples:
        >>> import numpy as np
        >>> a = np.array([1, 4, 2, 8])
        >>> b = np.array([2, 1, 4, 7])
        >>> city_block_distance(a, b)
        7
    """
    return np.abs(a - b).sum()
```

# 104 • 第 3 章

![](img/cae2854033051047b827a2ff337bc3c4_118_0.png)

图 3.9。类型向量街区距离度量的图示。

这与我们关于向量的示例如何直观关联？就像曼哈顿街道规划的情况一样，我们基本上也是沿着两个轴向将网格投影到我们的空间上，并应用类似的曼哈顿推理。这在图 3.9 中进行了可视化，我们绘制了数据点之间的各个路径。

由于街区距离提供了对距离概念的全新视角，因此比较该度量标准产生的质心内距离与我们之前获得的距离会很有趣：

```
tc = city_block_distance(tragedy, comedy)
print(f'tragédies - comédies:          {tc:.2f}')

ttc = city_block_distance(tragedy, tragedy_comedy)
print(f'tragédies - tragi-comédies: {ttc:.2f}')

ctc = city_block_distance(comedy, tragedy_comedy)
print(f' comédies - tragi-comédies: {ctc:.2f}')

tragédies - comédies:          69.27
tragédies - tragi-comédies: 17.90
 comédies - tragi-comédies: 51.37
```

街区距离是一个著名的距离函数，其“内部机制”并不难理解。虽然它在文本分析中似乎不再被频繁使用，但与街区距离有家族相似性的函数确实会不时出现。例如，在关于文体计量学的章节（8）中，我们将看到流行的 Burrows Delta 方法实际上是对街区距离的小小变体。

#### 比较度量标准

为简单起见，到目前为止我们只使用了三个类型向量的有限示例。这个虚拟案例的主要问题在于，我们只考虑了一个二维向量空间，该空间由两个精心挑选的词项变量组成，我们已经知道它们是某些考虑类型的显著特征。对于词汇表中所有其他包含数万个术语的词，我们根本不知道它们是否表现出同样显著的模式。如果我们在整个词汇表（也包括那些在三个类型中使用可能不太明显的词）上应用这些度量标准，我们会看到不同的模式吗？让我们来探究一下：

```
import scipy.spatial.distance as dist

genre_vectors = {
    'tragédie': tr_means,
    'comédie': co_means,
    'tragi-comédie': tc_means
}

metrics = {
    'cosine': dist.cosine,
    'manhattan': dist.cityblock,
    'euclidean': dist.euclidean
}

import itertools

for metric_name, metric_fn in metrics.items():
    print(metric_name)
    for v1, v2 in itertools.combinations(genre_vectors, 2):
        distance = metric_fn(genre_vectors[v1], genre_vectors[v2])
        print(f'    {v1} - {v2}: {distance:.2f}')

cosine
    tragédie - comédie: 0.04
    tragédie - tragi-comédie: 0.01
    comédie - tragi-comédie: 0.03
manhattan
    tragédie - comédie: 7147.94
    tragédie - tragi-comédie: 5169.35
    comédie - tragi-comédie: 8153.33
euclidean
    tragédie - comédie: 356.95
    tragédie - tragi-comédie: 250.69
    comédie - tragi-comédie: 505.08
```

这个代码块需要一些额外的解释。我们首先导入 SciPy 版本的距离度量标准，这些标准是我们之前手动编码的。SciPy（“科学 Python”）是 Python 生态系统中另一个有影响力的包，主要与语言的科学用途相关。这仅仅是为了说明目的，因为这些实现应该与我们自己的实现完美并行。接下来，我们将类型向量和新导入的函数分别存储在单独的字典中，以便于循环。最后，我们从标准库中导入 itertools 模块，该模块提供了 itertools.combinations() 函数，用于提取可迭代对象元素之间的所有唯一组合。该代码块的主要目标是计算数据中所有类型对之间的距离。我们之前的观察似乎在这个比较中得到了证实：如果我们考虑完整的词汇表，所有度量标准都一致认为悲剧与悲喜剧之间的距离相对小于喜剧与悲喜剧之间的距离。然而，也存在一些有趣的差异：对于余弦距离，喜剧与悲喜剧之间的距离小于喜剧与悲剧之间的距离，这是其他度量标准所没有显示出来的。

当我们检查距离度量返回的实际数字时，我们发现街区距离和欧几里得距离与余弦距离相比非常巨大，而余弦距离很好地限制在 0 和 1 之间。这是由于余弦计算通过使用上述分数中基于大小的分母自动归一化了距离度量。由于街区距离和欧几里得距离不执行这种归一化，它们对文档长度更为敏感。此外，这也解释了为什么余弦



#### 3.3.2 最近邻

直觉上，向量空间中的任何文本都会被高度相似的数据点所包围。这些相似数据点的聚类可能向我们揭示文本的行为或特征。这种假设常被称为“局部”推理形式，因为我们假设实际上可以通过仅考察数据点的直接邻域（而非整个空间）来刻画其特征。这引出了数据分析中的一个重要概念，即“最近邻”。例如，在法国戏剧类型中，我们可以预期一部悲剧（tragédie）的最近邻总是另一部悲剧——而当某部特定文本不符合这一规律时，这可能意味着该文档值得进一步关注，因为其行为模式异常。因此，运用最近邻方法来分析我们的语料库，可能是一种进行“异常值检测”的有趣方式。

下面我们定义了一个函数 `nearest_neighbors()`，它以文档-术语矩阵作为输入。该函数利用 SciPy 的 `pdist` 函数计算所有向量之间的距离。我们选择这个函数，是因为一种更简单的实现——遍历矩阵的文档向量并为每个项返回其最近邻的索引——将会极其缓慢。`pdist` 返回一个所谓的“压缩距离矩阵”，我们使用 `squareform` 函数将其转换为常规的方阵形式距离矩阵。在这种方阵距离矩阵中，单元格存储着点 *i* 和 *j* 之间的距离。所有对角线上的距离（即 *i=j* 的位置）都为零，因为这些代表文档与自身的距离。为了方便提取每个文档的最近邻，同时忽略对角线上的零值，我们首先将所有对角线值设置为无穷大。随后，我们可以使用 NumPy 方便的 `numpy.argmin()` 函数，它返回数组中最小值的索引，即最近邻的索引。

```python
def nearest_neighbors(X, metric='cosine'):
    """Retrieve the nearest neighbor for each row in a 2D array.

    Arguments:
        X (numpy.ndarray): a 2D array.
        metric (str): the distance metric to be used,
            one of: 'cosine', 'manhattan', 'euclidean'

    Returns:
        neighbors (list): A list of integers, corresponding to
            the index of each row's nearest neighbor.

    Examples:
        >>> X = np.array([[1, 4, 2], [5, 5, 1], [1, 2, 1]])
    """
    distances = dist.pdist(X, metric=metric)
    distances = dist.squareform(distances)
    np.fill_diagonal(distances, np.inf)
    return distances.argmin(1)
```

```python
neighbor_indices = nearest_neighbors(document_term_matrix)
```

从数组 `genres` 中，我们可以检索出数据集中每个文档原始的类型标签。然后，使用 `nearest_neighbors()` 返回的索引，我们可以查找其最近邻的类型：

```python
nn_genres = genres[neighbor_indices]
print(nn_genres[:5])
# Output: ['Comédie' 'Tragédie' 'Comédie' 'Comédie' 'Comédie']
```

实际分配给各个条目的类型与检索出的最近邻类型之间有何对应关系？我们可以通过统计两个数组中标签对的重叠数量并除以总对数来量化这种对应关系。使用 NumPy，此类操作轻而易举：

```python
overlap = np.sum(genres == nn_genres)
print(f'Matching pairs (normalized): {overlap / len(genres):.2f}')
# Output: Matching pairs (normalized): 0.90
```

在大约 90% 的情况下，我们看到文本的最近邻确实属于同一类型。这种最近邻方法允许我们以多种方式重新审视我们的数据集。例如，使用 `Counter`，我们可以查看每个类型列表中最近邻的类型分布：

```python
print(collections.Counter(nn_genres[genres == 'Tragédie']).most_common())
print(collections.Counter(nn_genres[genres == 'Comédie']).most_common())
print(collections.Counter(nn_genres[genres == 'Tragi-comédie']).most_common())
# Output:
# [('Tragédie', 130), ('Tragi-comédie', 16), ('Comédie', 4)]
# [('Comédie', 298), ('Tragédie', 7), ('Tragi-comédie', 5)]
# [('Tragi-comédie', 20), ('Tragédie', 10), ('Comédie', 8)]
```

生成的分布显示了与每种类型最常关联的最近邻类型。同样，我们可以遍历悲喜剧（tragi-comédies），并计算每个文本到其他类型均值的距离。

```python
t_dists, c_dists = [], []
for tc in document_term_matrix[genres == 'Tragi-comédie']:
    t_dists.append(cosine_distance(tc, tr_means))
    c_dists.append(cosine_distance(tc, co_means))
```

```python
print(f'Mean distance to comédie vector: {np.mean(c_dists):.3f}')
print(f'Mean distance to tragédie vector: {np.mean(t_dists):.3f}')
# Output:
# Mean distance to comédie vector: 0.060
# Mean distance to tragédie vector: 0.042
```

另一个选择是将生成的距离绘制在所谓的箱线图中，该图可以为每个列表显示一些有用的统计数据，例如中位数：

```python
fig, ax = plt.subplots()
ax.boxplot([t_dists, c_dists])
ax.set(
    xticklabels=('Tragédie', 'Comédie'), ylabel='Distances to genre means')
```

图 3.10 中，悲喜剧到悲剧类型向量的平均距离在其中位距离方面再次相对较小。该图中的任何“异常值”都显示为位于“须”之外的单个数据点（默认使用空心圆圈）。似乎有两部悲喜剧显示出与悲剧质心之间出乎意料的较大距离，距离分数大于 0.7。因此，这些意外的异常值需要进行更深入的分析，可采用更传统的解释学方法。检索这些异常值的原始标题，可以通过首先识别两个最极端距离的索引来实现：

```python
t_dists = np.array(t_dists)
outliers = t_dists.argsort()[::-1][:2]
```

使用负步长索引（`[:-1]`），我们反转了 `numpy.argsort()` 的结果（该函数默认按升序排列），而我们关注的是最大的距离。随后，我们选择前两个索引：即箱线图中的两个异常值。最后，我们使用这些索引从本章开头提取的相应标题列表中检索原始标题：

```python
tc_titles = np.array(titles)[genres == 'Tragi-comédie']
print('\n'.join(tc_titles[outliers]))
# Output:
# STRATONICE, TRAGI-COMÉDIE
# BÉRÉNICE, TRAGI-COMÉDIE EN PROSE.
```

对于第二个异常值 *Bérénice*，其文本为散文体这一事实本身或许可以解释其与悲剧质心的显著距离：语料库中的悲剧大多以诗歌形式创作——尽管散文悲剧也存在，例如伏尔泰 1759 年的《苏格拉底》。缺乏（典型的）押韵词，以及其他因素，可能导致词汇上的差异。对于菲利普·基诺（Philippe Quinault）创作于 1660 年的第一部异常作品 *Stratonice*，则需要其他解释依据，因为这是一部明确的诗歌体作品。在这种情况下，主题上的差异似乎导致了其与典型悲剧的词汇距离。基诺在该剧中大量借鉴的普鲁塔克古典素材，在当时的同代人眼中就已缺乏“戏剧张力”（Brooks 2009, 198）。事实上，该素材中唯一具有显著戏剧性的场景在 *Stratonice* 中被完全删除，这有助于解释为何它在用词上表现得如此“非悲剧化”。

尽管如此，*Stratonice* 仍被赋予了（当时的）悲喜剧标签，这表明类型问题在 17 世纪的法国与当今一样充满争议。这一时期的一些作品甚至在不同版本的同一文本中吸引了不同的类型标签（Hammond 2007）。计算方法可以帮助我们建模这种遗传上的流动性，并做出细微的概括，而这些概括若非如此，在人文研究中可能难以实现。抽象地看前文讨论的异常值，所有上述测量都增加了（额外的）定量证据，例如支持现有关于混合子类型悲喜剧的文本通常更接近典型悲剧而非平均喜剧的观点。因此，我们的结果与关于该子类型的既有认识相符：悲喜剧并非仅仅加入了一些表面悲剧元素的喜剧；其核心是悲剧，只是添加了一些幽默转折以缓和戏剧性。然而，定量方法不仅为确认既定观点提供了手段，还提供了识别异常值的新方法，这些异常值有助于挑战和完善文学史上的现有视角。



### 3.4 延伸阅读

本章介绍了文本的向量空间模型，以及如何将文本表示为向量来量化文本间的相似度。我们引入了若干重要的文本预处理技术，并展示了 NumPy 在此背景下的应用——NumPy 是一个提供多维数值数据存储与操作所需数据结构的库。作为案例研究，我们考察了法国古典与启蒙时期的一个戏剧语料库。运用距离度量的概念，我们阐明了如何在向量空间中追溯文档之间的（不）相似性。同样，最近邻的概念被证明是探索语料库形态结构乃至检测异常值的有效策略。

本章为本书后续将要涉及的一些更高级的数据分析奠定了重要基础。预处理文本是几乎所有定量文本分析所必需的，后续章节中将经常出现类似本章所处理的预处理步骤。同样，对（表示为词汇表的）数值数据表的灵活操作是数据科学的基础。最后，最近邻推理是许多极具影响力的机器学习算法的基础，这些算法可用于自动对文档进行分类。在关于文体计量学的章节中，我们将看到伯罗斯 Delta 其实是最近邻算法的一个简单变体。

正如现在显而易见的，我们经常相当详细地讨论某些基础算法的实现。这可能显得多余：如果我们可以直接从 SciPy 或 NumPy 等参考库中导入经过验证的实现，为何要从头重新编写一个距离函数？我们坚持进行此类底层讨论，主要是因为我们相信黑箱操作是解释性研究最大的敌人。如果我们开始使用（并接受）距离度量作为人类判断的代理，那么理解——至少是直觉了解——这些距离度量的内部工作原理及其所携带的定量偏差，就至关重要。

Bird、Klein 和 Loper (2009) 提供了更详细的文本预处理技术描述，其更新版本可在线获取。¹ Jurafsky 和 Martin（即将出版）的第 2 章全面涵盖了文本归一化，包括词形还原和词干提取。Vanderplas (2016) 详细介绍了使用 NumPy 的方方面面。Jurafsky 和 Martin（即将出版）的第 6 章涵盖了向量空间模型和距离度量。Manning 和 Schütze (1999) 的第 16 章涵盖了最近邻分类。对向量空间模型的概念基础感兴趣的读者可能希望参考线性代数导论，例如 Axler (2004)。

¹ http://www.nltk.org/book/。

#### 练习

在本章的练习中，我们将运用向量空间模型来探索一个丰富而独特的“连锁信”收藏，这些信件由 VanArsdale (2019) 收集、转录并数字化。这里，我们聚焦于最大的连锁信类别之一：“幸运连锁信”。这些信件的收件人被警告要远离罪恶，信中常包含祈祷文，并强调根据基督教信仰规范行为。这些连锁信最典型且同样引人入胜的特点是，它们明确要求被复制并分发给若干后续收件人。如果收件人不遵从信件的要求，从而中断了连锁，那么他或她将受到惩罚，厄运也将不可避免。

以下代码块将语料库加载到内存中。创建了两个列表，一个用于存储信件内容，一个用于存储其年份。信件按时间顺序加载。

```python
import csv

letters, years = [], []
with open("data/chain-letters.csv") as f:
    reader = csv.DictReader(f)
    for row in reader:
        letters.append(row["letter"])
        years.append(int(row["year"]))
```

##### 简单

- 1. 使用第 3.2.1 节的预处理函数创建 (i) 语料库的分词版本，以及 (ii) 表示语料库词汇表的列表。有多少个不同的单词（即词形）？
- 2. 将分词后的信件转换为文档-词项矩阵，并将该矩阵转换为二维 NumPy 数组。语料库中共有多少个词项？
- 3. 每封信的平均单词数是多少？（提示：使用 NumPy 的 sum() 和 mean() 函数帮助你完成必要的算术运算。）

##### 中等

- 1. 多年来，连锁信的长度发生了显著变化。计算 1950 年之前信件的平均长度，并与 1950 年之后信件的平均长度进行比较。（提示：将年份列表转换为 NumPy 数组，并使用布尔索引对文档-词项矩阵进行切片。）
- 2. 制作散点图以可视化信件长度随时间的变化。为 X 轴和 Y 轴添加标签，并调整数据点的透明度以提高可见度。大约在哪一年，信件突然变得长得多？
- 3. 不仅信件的长度发生了变化，信件的内容也发生了变化。语料库中早期的信件仍然带有强烈的宗教色彩，而较新的例子则更强调迷信信念。VanArsdale (2019) 指出了附言“It works!”的一个有趣发展。该短语首次被证实出现在 1979 年，但几年之内，所有后续信件都以此声明结尾。提取并打印 *Jesus* 和 *works* 这两个词在 1950 年之前和之后所写信件中的总频率。

²幸运连锁信通常被认为起源于“天书信”（Himmelsbrief），这或许可以解释这些宗教色彩。

##### 挑战

- 1. 计算语料库中最古老和最年轻信件之间的余弦距离。随后，计算两封最古老信件之间的距离（任何两封来自 1906 年的信件均可）。最后，计算两封最年轻信件之间的距离。描述你的结果。
- 2. 使用 SciPy 的 `pdist()` 函数计算语料库中所有信件之间的余弦距离。随后，将得到的压缩距离矩阵转换为常规的方形距离矩阵。计算信件之间的平均距离。对 1950 年之前写的信件进行同样的操作，并将其平均距离与 1950 年之后写的信件进行比较。描述你的结果。
- 3. Matplotlib 中的函数 `pyplot.matshow()` 以矩阵或数组作为参数，并将其绘制为图像。使用此函数为整个信件收藏绘制一个方形距离矩阵。为了增强可视化效果，请使用 `pyplot.colorbar()` 函数添加颜色条，该函数提供了颜色与余弦距离之间的映射。描述生成的图表。你观察到多少个聚类？

### 3.5 附录：使用 NumPy 将文本向量化

*熟悉 NumPy 的读者可以安全地跳过本节。*

NumPy（Numerical Python 的缩写）是 Python 中科学计算和数据分析的事实标准库。任何对使用 Python 进行大规模数据分析感兴趣的人，都强烈建议（至少）掌握该库的基础知识。本节介绍构建数组（第 3.5.1 节）、操作数组（第 3.5.2 节）和使用数组进行计算（第 3.5.3 节）的要点。NumPy 功能的完整说明可在其在线文档中找到。

### 3.5.1 构建数组

NumPy 的主要工具是 N 维数组对象 `ndarray`，它与 Python 的 `list` 类型有很多共同之处，但允许以更高效的方式存储和操作数值数据数组。NumPy 通常使用别名 `np` 导入：

114 • 第 3 章

```python
import numpy as np
```

NumPy 数组可以通过将列表对象转换为数组或使用 NumPy 提供的例程来构建。例如，要在列表的基础上初始化一个浮点数数组，我们这样写：

```python
a = np.array([1.0, 0.5, 0.33, 0.25, 0.2])
```

类似地，可以使用以下方式创建整数数组：

```python
a = np.array([1, 3, 6, 10, 15])
```

NumPy 数组与 Python 内置列表之间的一个关键区别是，NumPy 数组的所有元素都具有特定且固定的类型，而 Python 列表允许混合类型并可自由更改（例如，混合 str 和 int 类型）。虽然 Python 的动态类型列表为程序员提供了极大的灵活性，但 NumPy 的固定类型数组在存储和操作方面都更加高效。可以通过在初始化时设置 dtype 参数来显式控制数组的数据类型。例如，要显式地将数组元素的数据类型设置为 32 位整数（足以计算几乎所有人类生成文本中的单词数），我们这样写：

```python
a = np.array([0, 1, 1, 2, 3, 5], dtype='int32')
print(a.dtype)
```

```
int32
```

int32 中的末尾数字 32 指定了可用于存储数组中数字的位数。例如，int8 类型的数组只能表示 -128 到 127 范围内的整数。int64 允许整数在 -9,223,372,036,854,775,807 到 9,223,372,036,854,775,807 的范围内。（Python 原生的 int 没有固定界限。）指定数据类型的优势在于这样做可以节省内存。存储一个 int8 类型的整数需要一个字节，而 int64 类型则需要 8 个字节。这种差异可能看起来微不足道，但一旦我们开始处理记录数百万或数十亿词频的数组时，这种差异将变得显著。与整数一样，我们也可以为浮点数指定类型，例如 float32 和 float64。除了占用更少的内存空间外，float32 类型的数字精度也低于 float64。要更改现有数组的数据类型，我们使用 `ndarray.astype()` 方法：

```python
a = a.astype('float32')
print(a.dtype)
```

```
float32
```

NumPy 数组对其维度是显式的，这是 NumPy 数组与 Python 列表对象的另一个重要区别。数组的维度数量通过属性 `ndarray.ndim` 访问：



#### 3.5.1 构建与访问 NumPy 数组

要创建一个二维数组，我们可以将一个有序序列（即列表或元组）传递给 `np.array`：

```python
a = np.array([[0, 1, 2], [1, 0, 2], [2, 1, 0]])
print(a.ndim)
2
```

同理，一个序列的序列的序列将产生一个三维数组：

```python
a = np.array([[[1, 3, 3], [2, 5, 2]], [[2, 3, 7], [4, 5, 9]]])
print(a.ndim)
3
```

除了数组的维度数，我们还可以使用 `ndarray.shape` 属性获取每个维度的大小：

```python
a = np.array([[0, 1, 2, 3], [1, 0, 2, 6], [2, 1, 0, 5]])
print(a.shape)
(3, 4)
```

可以看出，对于一个有 3 行 4 列的数组，其形状为 `(3, 4)`。请注意，形状元组的长度对应于数组的维度数 `ndim`。可以通过将 `shape` 返回的元素相乘（即 3 行乘以 4 列等于 12 个元素）来计算数组中的元素总数。

在展示了如何基于 Python 的列表对象创建 NumPy 数组之后，让我们现在介绍几种使用 NumPy 提供的过程从头构建数组的方法。当数组的形状（和类型）已知但实际内容未知时，这些方法特别有用。与 Python 的列表不同，NumPy 数组不旨在调整大小，因为增大和缩小数组是一项开销很大的操作。幸运的是，NumPy 提供了多个函数来构建具有初始占位符内容的预定大小的数组。首先，我们来看看 `numpy.zeros()` 函数，它创建一个用零填充的数组（默认类型为 `float64`）：

```python
print(np.zeros((3, 5)))
array([[0., 0., 0., 0., 0.],
       [0., 0., 0., 0., 0.],
       [0., 0., 0., 0., 0.]])
```

`numpy.zeros()` 的 `shape` 参数决定了构造的数组的形状。当 `shape` 是一个整数时，将构建一个一维数组：

```python
print(np.zeros(10))
array([0., 0., 0., 0., 0., 0., 0., 0., 0., 0.])
```

`numpy.ones()` 和 `numpy.empty()` 函数的行为类似，其中 `numpy.ones()` 创建一个全为 1 的数组，而 `numpy.empty()` 尽可能快地创建一个数组，但不保证其内容。

```python
print(np.ones((3, 4), dtype='int64'))
array([[1, 1, 1, 1],
       [1, 1, 1, 1],
       [1, 1, 1, 1]])

print(np.empty((3, 2)))
array([[0.0e+000, 4.9e-324],
       [4.9e-324, 9.9e-324],
       [1.5e-323, 2.5e-323]])
```

如果需要生成填充有随机值的数组，NumPy 的子模块 `numpy.random()` 实现了丰富多样的函数来生成随机内容。这里，我们演示一个在 0 到 1 之间采样随机浮点数的函数。该函数的工作方式与以前相同，并根据 `size` 参数生成一维或多维数组：

```python
print(np.random.random_sample(5))
array([0.59069989, 0.66125295, 0.84899624, 0.66321875, 0.62405594])

print(np.random.random_sample((2, 3)))
array([[0.38960553, 0.93494862, 0.34722036],
       [0.31784036, 0.3871856,  0.36851059]])
```

NumPy 中与 Python 的 `range` 函数对应的是 `numpy.arange()`，它生成数字序列作为数组对象。`range` 和 `numpy.arange()` 之间一个有趣的区别是后者接受浮点数作为参数，这使我们能够轻松创建如下所示的浮点序列：

```python
a = np.arange(0, 2, 0.25)
print(a)
array([0., 0.25, 0.5, 0.75, 1., 1.25, 1.5, 1.75])
```

#### 3.5.2 数组的索引与切片

NumPy 数组的索引和切片行为类似于访问 Python 列表中的元素。从一维数组中访问单个元素可以通过在方括号内指定其对应的索引来完成：

```python
a = np.arange(10)
print(a[5])
5
```

类似地，可以对数组进行切片以获取子数组，就像 Python 列表一样：

```python
print(a[3:8])
array([3, 4, 5, 6, 7])
```

NumPy 数组的强大之处在多维数组中变得更为明显。虽然 Python 的列表和 NumPy 的一维数组只允许单个索引（或切片），但多维数组允许每个维度（有时称为轴）使用一个（切片）索引，用逗号分隔。这种语法为索引和操作数组提供了强大的机制。让我们从一个简单的例子开始。在下面的代码块中，我们从第三个文档中检索单词 *monsieur*（先生）的频率。[^3] 这是通过提供两个用逗号分隔的索引来完成的，第一个对应于第三个文档的行索引，第二个指向单词 *monsieur* 所在的列：

```python
word_index = vocabulary.index('monsieur')
document_term_matrix = np.array(document_term_matrix)
print(document_term_matrix[2, word_index])
17
```

请注意，这些索引的顺序对应于 `document_term_matrix` 的形状，其中第一个索引处的值表示文档数量，第二个位置的值表示词汇表的大小。

要获取一系列文档中给定单词的频率，我们在第一个位置使用 Python 的切片约定。下面的代码行检索一个数组，包含文档-术语矩阵中前五个文档中 *monsieur* 的频率：

```python
print(document_term_matrix[:5, word_index])
array([ 9, 0, 17, 9, 11])
```

[^3] 这里，我们假设你已经执行了本章之前直到（并包括）“探索语料库”下的第一个代码块的所有代码，以便你有 `document_term_matrix` 对象可用。

118 • 第 3 章

这里，逗号的左侧指定一个切片（即前五行），逗号右侧的索引表示列索引（对应于 *monsieur*）。类似地，要构建一个包含多个特定列频率的数组，我们也可以使用切片索引。考虑以下索引操作，它构建一个数组，包含第六个文档中第 10 到 40 列单词的计数：

```python
print(document_term_matrix[5, 10:40])
array([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0,
       0, 0, 0, 0, 0, 0, 0])
```

要访问特定列（或列集合）的所有行，我们编写如下代码：

```python
column_values = document_term_matrix[:, word_index]
```

相同的机制可用于访问特定行（或行集合）的所有列，如下所示：

```python
print(document_term_matrix[5, :])
array([0, 0, 0, ..., 0, 0, 0])
```

当数组的索引数少于数组的维度数时，NumPy 会假定缺失的索引是完整的。这就是为什么以下更简洁（且常见）的表示法与前面的示例等效：

```python
print(document_term_matrix[5])
array([0, 0, 0, ..., 0, 0, 0])
```

除了整数和切片索引外，NumPy 还提供了许多“花式”索引技术（“花式”确实是这种索引形式的常用术语）。我们将演示其中两种：（i）序列索引，和（ii）布尔索引。序列索引在访问数组中的不连续元素时特别有用。例如，要构建一个包含几个不连续文档单词计数的数组，可以给出一个整数序列作为行索引：

```python
print(document_term_matrix[(1, 8, 3), :])
array([[0, 0, 0, ..., 0, 0, 0],
       [0, 0, 0, ..., 0, 0, 0],
       [0, 0, 0, ..., 0, 0, 0]])
```

类似于前面的示例，我们可以创建一个仅包含少数列的缩减数组。以下示例展示了如何构建一个包含单词 *monsieur*、*madame* 和 *amour* 单词计数的缩减数组：

```python
words = 'monsieur', 'madame', 'amour'
word_indexes = [vocabulary.index(word) for word in words]
print(document_term_matrix[:, word_indexes])
```



我们以最后一个高级索引技术——*布尔索引*来结束本节。假设我们感兴趣的是所有包含单词 *de* 的文档。使用纯Python，我们可以通过`for`循环遍历`文档-词项矩阵`（见上文）的所有行，并检查每行中对应 *de* 的列的频率是否大于零来解决此问题。不幸的是，这种策略效率相当低下且速度缓慢，尤其是在处理大型数字列表时。NumPy通过所谓的“向量化操作”提供了更高效的解决方案。但在解释这个方案之前，我们首先需要讨论向量化操作的概念。考虑以下数字列表：

```
numbers = [0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55]
```

假设我们想通过将每个数字乘以10来更新这个列表。在纯Python中，实现这一点的一个简单方法是通过列表推导式，如以下代码块所示：

```
print([number * 10 for number in numbers])
```

```
[0, 10, 10, 20, 30, 50, 80, 130, 210, 340, 550]
```

使用NumPy优化的向量化机制，这可以重写为：

```
numbers = np.array(numbers)
print(numbers * 10)
```

```
array([  0,  10,  10,  20,  30,  50,  80, 130, 210, 340, 550])
```

通过这种表示法，Python的`for`循环被一种用C等低级编程语言编写的优化操作所取代。对于这个特定例子，纯Python和NumPy之间的性能差异可能几乎察觉不到。然而，对于更大的数字列表，性能差异变得越来越重要。IPython的“魔法命令”`%timeit`使我们能够方便地计时特定代码的执行速度。让我们计时执行将一百万个数字的列表乘以10所需的时间：

```
numbers = list(range(1000000))
%timeit [number * 10 for number in numbers]
```

确切的执行时间可能因机器而异，但上述示例的执行时间通常在毫秒范围内。使用NumPy向量化操作进行相同计算的计时返回小得多的数字，通常用*微秒*来描述：

```
numbers = np.arange(1000000)
%timeit numbers * 10
```

数字比较（例如，5 < 10）也可以向量化。假设我们有一个数字列表，并且想过滤所有小于10的数字。在Python中，这个问题的一个解决方案可以如下实现：

```
numbers = [0, 1, 1, 2, 3, 5, 8, 13, 21, 34, 55]
print([number for number in numbers if number < 10])
```

```
[0, 1, 1, 2, 3, 5, 8]
```

使用NumPy的向量化数字比较操作，我们可以将其重写为以下形式：

```
numbers = np.array(numbers)
print(numbers[numbers < 10])
```

```
array([0, 1, 1, 2, 3, 5, 8])
```

这是如何工作的呢？方括号内的部分 (numbers < 10) 执行向量化比较操作，该操作返回一个新的布尔值数组，表示数字比较的结果（即，True或False）：

```
print(numbers < 10)
```

```
array([ True, True, True, True, True, True, True, False, False, False, False])
```

我们可以使用这样的布尔数组（掩码）从原始数字数组中选择所有与True值关联的元素。换句话说，使用布尔数组，我们可以过滤所有通过条件表达式的数字。现在让我们回到过滤文档-词项矩阵以仅包含单词 *de* 至少出现一次的文本的问题。布尔索引机制可以用于检索这些文本，如下所示：

```
print(document_term_matrix[document_term_matrix[:, vocabulary.index('de')] > 0])
```

```
array([[0, 0, 0, ..., 0, 0, 0],
       [0, 0, 0, ..., 0, 0, 0],
       [0, 0, 0, ..., 0, 0, 0],
       ...,
       [0, 0, 0, ..., 0, 0, 0],
       [0, 0, 0, ..., 0, 0, 0],
       [0, 0, 0, ..., 0, 0, 0]])
```

#### 3.5.3 聚合函数

我们现在简要概述一下NumPy中用于聚合数据的一些最重要函数，包括用于求和值和查找数组中最大值的函数。其中许多也作为Python中的内置函数提供。然而，就像上面讨论的向量化操作一样，它们的NumPy对应物经过高度优化并在编译代码中执行，从而允许快速的聚合计算。为了说明利用NumPy优化聚合函数的性能提升，让我们从计算数组中所有数字的总和开始。这可以通过Python的内置函数`sum()`实现：

```
numbers = np.random.random_sample(100000)
print(sum(numbers))
49954.070754395325
```

使用NumPy对`numbers`中的值求和，可以通过函数`numpy.sum()`或方法`ndarray.sum()`完成：

```
print(numbers.sum())  # equivalent to np.sum(numbers)
49954.070754395
```

虽然语法相似，但NumPy的求和函数比Python的内置函数快几个数量级：

```
%timeit sum(numbers)
%timeit numbers.sum()
```

除了速度更快之外，`numpy.sum()`被设计为可以处理多维数组，并因此提供了一种便捷灵活的机制来沿给定轴计算总和。首先，我们需要解释“轴”的概念。二维数组，如文档-词项矩阵，有两个轴：第一个轴 (axis=0) 沿行垂直向下，第二个轴 (axis=1) 沿列水平横跨数组。这在图3.11中进行了说明。

根据这个定义，计算每行的总和是沿着第二个轴发生的：对于每一行，我们计算其各列的总和。同样，计算每列的总和是沿着第一个轴发生的，这涉及沿其行向下运行。让我们用一个例子来说明。要计算文档-词项矩阵中每一行的总和，换句话说，文档长度，我们沿着列轴 (axis=1) 求和：

```
sums = document_term_matrix.sum(axis=1)
```

类似地，计算整个语料库中每个单词的频率（即每列的总和）通过将参数`axis`设置为0来完成：

```
print(document_term_matrix.sum(axis=0))
array([2, 2, 2, ..., 4, 3, 2])
```

最后，如果未指定`axis`的值，`numpy.sum()`将对数组中的所有元素求和。因此，要计算文档-词项矩阵中的总词数，我们写：

122 • 第3章

![图3.11。二维NumPy数组中轴排序的可视化。](img/cae2854033051047b827a2ff337bc3c4_136_0.png)

```
print(document_term_matrix.sum())
5356076
```

NumPy提供了许多其他聚合函数，例如`numpy.min()`和`numpy.max()`用于计算数组或沿某个轴的最小值/最大值，或`numpy.mean()`用于计算算术平均值（参见第5章）。然而，讨论这些函数中的任何一个都超出了本NumPy简要介绍的范围，有关信息请读者参阅NumPy优秀的在线文档。

#### 3.5.4 数组广播

在前面的内容中，我们已经简要触及了数组算术的概念。我们以对这个概念稍详细的描述来结束本次NumPy介绍，并引入更高级的“数组广播”概念，它指的是NumPy在算术运算期间处理不同形状数组的方式。没有广播，数组算术只允许在两个数组（例如`a`和`b`）具有完全相同的形状时进行。这是必需的，因为算术运算符是“逐元素”求值的，这意味着操作在数组`a`中的每个元素和数组`b`中对应的元素（即具有相同位置索引）上执行。以下代码块中给出了一个例子，其中我们用数组`a`中的数字乘以数组`b`中的数字：

![图3.12。将标量值2广播到形状为(3,)的数组。](img/cae2854033051047b827a2ff337bc3c4_137_0.png)

```
a = np.array([1, 2, 3])
b = np.array([2, 4, 6])
print(a * b)
array([ 2,  8, 18])
```

本质上，数组广播提供了对不同形状的数组执行数组算术的方法，通过“拉伸”较小的数组以匹配较大数组的形状，从而使它们的形状兼容。细心的读者可能已经注意到，在解释向量化算术运算的概念时，我们已经遇到过数组广播的一个例子。一个类似的例子是：

```
a = np.array([1, 2, 3])
print(a * 2)
array([2, 4, 6])
```

在这个例子中，数组`a`中的数字乘以标量2，严格来说，这违反了两个数组必须具有完全相同形状的“规则”。然而，计算正确进行，其效果就像我们用`np.array([2, 2, 2])`乘以`a`一样。NumPy的广播机制将数字2拉伸成一个与数组`a`形状相同的数组。这个拉伸过程如图3.12所示。

广播操作是“吝啬的”，避免分配中间数组（例如，`np.array([2, 2, 2])`）来执行计算。然而，将数组广播概念化为拉伸操作有助于更好地理解广播何时应用，以及何时不能应用。为了确定是否可以将数组算术应用于两个数组，NumPy会评估两个数组维度的兼容性。两个维度

数组仅在满足以下条件之一时才兼容：（i）它们具有相同的尺寸，或（ii）其中一个维度为1。NumPy逐元素比较两个数组的形状，从最内层维度开始，然后向外逐层进行。请参见图3.13，该图的上半部分展示了4×3数组与包含3个元素的一维数组相乘的过程。

由于一维数组的元素数量与较大数组最内层维度的尺寸（即3和3）相匹配，因此较小的1×3数组可以广播到较大的4×3数组上，从而使它们的形状匹配（参见该图的下半部分）。另一个例子是将一个4×3数组与一个1×4数组相乘。然而，如图3.14所示，这种数组组合无法应用数组广播，因为左侧数组的最内层维度（即3）与一维数组的元素数量（即4）不兼容。经验法则是，要将一个二维数组与一个一维数组相乘，后者的元素数量应与前者的最外层维度相匹配。

## 第4章
## 处理表格数据

文学研究中的数据分析往往涉及对文本文档的分析（见第2章和第3章）。但这并非常态。人文及相关社会科学领域的数据密集型研究，总体上更可能涉及对表格数据而非文本文档的分析。表格数据集将机器可读数据（数字和字符串）组织成一系列记录。每条记录与固定数量的字段相关联。表格数据集通常在电子表格程序（如LibreOffice Calc或Microsoft Excel）中查看。本章以一个姓名学（专门研究命名实践的领域）的案例研究为背景，展示了在Python中分析表格数据的标准方法。

在本章中，我们将回顾一个外部库——Pandas（Mckinney 2012b），该库在第1章中曾简要提及。本章将详细说明学者们如何利用该库来加载、操作和分析表格数据。表格数据无处不在，通常是对前几章所分析的文本数据集的补充。（随文本文档附带的元数据通常以表格格式存储。）作为示例数据，我们聚焦于一个历史数据集，该数据集包含美国儿童命名记录。选择这些数据是因为它们与现有的关于命名实践的历史和社会学研究相关联——Fischer (1989)、Sue和Telles (2007)以及Lieberson (2000)只是众多例子中的三个——并且因为它们为实践诸如列选择或绘制时间序列等操作提供了有用的背景。此处呈现的材料对于来自不同脚本语言背景（如R或Matlab）的学者尤其有用，因为这些语言中也存在类似的操作程序。我们将详细介绍Pandas包中的许多高级函数，例如便捷的`groupby()`方法以及用于拆分和合并数据集的方法。数据可视化的基础知识也将被介绍，本书后续章节将在此基础上展开。例如，读者将学习如何使用Pandas DataFrame的`plot()`或`hist()`方法制作直方图和折线图。

作为本章的案例研究，我们将探讨儿童命名实践的历时发展。在其著作《品味问题》中，Lieberson (2000)从跨文化和社会历史的视角审视了儿童命名实践的长期转变。他的一项关键观察涉及过去两个世纪中儿童命名变化速度的加快。19世纪的数据表明命名实践相当保守，最受欢迎的名字在很长时期内几乎没有变化，而更近期的数据则显示出与时尚趋势的相似性（例如，参见Acerbi、Ghirlanda和Enquist 2012），其中主导名字的变化速度显著增加。正如Lieberson (2000)和Lieberson与Lynn (2003)深入解释的那样，要精确找出导致这种命名实践转变的因素极其困难，因为它与众多社会学、人口学和文化变迁（如工业化、识字率普及和核心家庭衰落）同时发生。我们并不试图在本章中为观察到的转变找到一个结论性的解释。本章更务实的目标是，一方面展示如何使用Python和Pandas来描绘这种文化变迁的实例，另一方面复制文献中旨在解释命名实践转变的部分分析。

本章的结构如下：首先，在4.1节中，我们介绍用于操作和分析表格数据的最重要的第三方库：Pandas。随后，在4.2节中，我们将展示如何运用该库来描绘Lieberson (2000)所探讨的命名实践的长期转变。之后，我们在4.3节处理几个小型案例研究。这些案例研究一方面用于进一步探究美国命名实践中的一些变化，另一方面用于演示高级数据处理技术。最后，我们在4.4节以概述一些关于使用Python分析表格数据的进一步阅读资源来结束本章。

### 4.1 加载、检查和汇总表格数据

在本节中，我们将演示如何使用Python加载、清理和检查表格数据。作为示例数据集，我们将使用美国社会保障局提供的婴儿姓名数据。¹ 该数据的转储文件可在 `data/names.csv` 文件中找到，其中包含从19世纪至今美国儿童命名的记录。对于每一年，该数据集提供了所有出现至少五次的女孩和男孩姓名。在分析数据集之前，首要任务是将其加载到Python中。为了体会Pandas库实现的加载功能，我们将首先用纯Python编写自己的数据加载程序。`csv`模块是Python标准库的一部分，可用于方便地读取逗号分隔值文件（参见第2章）。以下代码块实现了一个简短的程序，生成一个名为`data`的变量，它是一个婴儿姓名记录列表。每条记录由一个字典表示，字典包含以下键：“name”（姓名）、“frequency”（频率，绝对数值）、“sex”（性别，“boy”或“girl”）和“year”（年份）。

¹ https://www.ssa.gov/OACT/babynames/limits.html.

```python
import csv
```

```python
with open('data/names.csv') as infile:
    data = list(csv.DictReader(infile))
```

回顾第2章，`csv.DictReader`假定提供的CSV文件包含一个带有列名的标题行。对于每一行，这些列名用作字典的键，其对应单元格的内容作为值。`csv.DictReader`返回一个生成器对象，这要求在上面的赋值中调用`list`以给我们一个字典列表。以下代码打印第一个字典：

```python
print(data[0])
```

```python
OrderedDict([
    ('year', '1880'),
    ('name', 'Mary'),
    ('sex', 'F'),
    ('frequency', '7065'),
])
```

检查`data`中的（有序）字典时，我们立即遇到了数据值类型的一个“问题”。在上面的示例中，对应“frequency”的值类型是`str`，而将其表示为整数会更合理。同样，年份1880也被表示为字符串，但整数表示将使我们能够更方便、高效地选择、操作和排序数据。这个问题可以通过重新创建数据列表来解决，在该列表中，将对应“frequency”和“year”的值更改为`int`类型：

```python
data = []
```

```python
with open('data/names.csv') as infile:
    for row in csv.DictReader(infile):
        row['frequency'] = int(row['frequency'])
        row['year'] = int(row['year'])
        data.append(row)
```

```python
print(data[0])
```

```python
OrderedDict([
    ('year', 1880),
    ('name', 'Mary'),
    ('sex', 'F'),
    ('frequency', 7065),
])
```



#### 4.1.1 使用 Pandas 读取表格数据

既然我们已经将数值转换为更合适的数据类型，让我们首先检查数据集的一些通用属性。首先，数据集覆盖的时间跨度是多少？可以通过以下表达式获取最早命名记录的年份：

```python
starting_year = min(row['year'] for row in data)
print(starting_year)
```

```
1880
```

第一个表达式遍历数据中的所有行，并提取每行中对应年份的值。调用内置函数 `min()` 可以获取最小值，即数据集中的最早年份。类似地，要获取最近的数据年份，我们使用函数 `max()`：

```python
ending_year = max(row['year'] for row in data)
print(ending_year)
```

```
2015
```

将起始年份和结束年份的差值加一，我们就能得到数据集涵盖的年数：

```python
print(ending_year - starting_year + 1)
```

```
136
```

接下来，让我们验证数据集是否为每年提供了至少十个男孩和十个女孩的名字。以下代码块旨在说明，在没有使用专用表格数据分析库的情况下，分析工作会变得多么繁琐。

```python
import collections
```

```python
# 步骤 1：创建计数器对象来存储女孩和男孩名字的数量
# 关于 Counter 对象的介绍，请参见第 2 章
name_counts_girls = collections.Counter()
name_counts_boys = collections.Counter()
```

```python
# 步骤 2：遍历数据并递增计数器
for row in data:
    if row['sex'] == 'F':
        name_counts_girls[row['year']] += 1
    else:
        name_counts_boys[row['year']] += 1
```

```python
# 步骤 3：遍历所有年份，并断言至少存在
# 10 个女孩名字和 10 个男孩名字
for year in range(starting_year, ending_year + 1):
    assert name_counts_girls[year] >= 10
    assert name_counts_boys[year] >= 10
```

在这个代码块中，我们首先创建了两个 Counter 对象，一个用于女孩，一个用于男孩（步骤 1）。这些计数器旨在存储每年的女孩和男孩名字数量。在步骤 2 中，我们遍历数据中的所有行，并检查每行关联的性别是女性（F）还是男性（M）。如果性别是女性，我们就更新女孩名字计数器；否则更新男孩名字计数器。最后，在步骤 3 中，我们检查每年是否观察到了至少十个男孩名字和十个女孩名字。尽管这个特定的例程仍然相对简单直接，但很容易看出，当我们尝试实现稍复杂的问题时，这类例程的复杂性会迅速增加。此外，这类例程往往比较难以维护，因为一方面，阅读代码并不能立即明确它应该完成什么；另一方面，由于代码相对冗长，错误很容易潜入。

如何让事情变得更容易呢？可以使用 Python 数据分析库 Pandas。这是一个高级的第三方包，旨在让处理表格数据变得更简单、更直观。该包对各种格式的表格数据分析有出色的支持，例如 SQL 表、Excel 电子表格和 CSV 文件。该库的核心只有两种主要数据类型（即用于一维数据的 Series 和用于二维数据的 DataFrame），它为金融、统计、社会科学以及——正如我们试图在本章中展示的——人文学科中的数据分析提供了一个高度灵活、高效且易于使用的框架。虽然本章无法全面详尽地介绍这个库，但我们相信，本章对 Pandas 最重要功能的讲解，应该能为初读者和来自其他编程语言的读者提供足够的背景知识，以继续学习本书的其余内容。

首先，让我们使用约定的别名 `pd` 导入 Pandas 库：

```python
import pandas as pd
```

Pandas 为各种丰富的数据格式提供读取函数，例如 Excel、SQL、HTML、JSON，甚至是保存在剪贴板中的表格数据。要加载 CSV 文件的内容，我们使用 `pandas.read_csv()` 函数。在以下代码块中，我们使用此函数来读取和加载婴儿名字数据：

```python
df = pd.read_csv('data/names.csv')
```

`read_csv()` 的返回值是一个 DataFrame 对象，这是 Pandas 中用于二维数据的主要数据类型。要查看此数据框的前 *n* 行，可以使用 `DataFrame.head()` 方法：

```python
df.head(n=5)
```

|    | year | name      | sex | frequency |
|----|------|-----------|-----|-----------|
| 0  | 1880 | Mary      | F   | 7065      |
| 1  | 1880 | Anna      | F   | 2604      |
| 2  | 1880 | Emma      | F   | 2003      |
| 3  | 1880 | Elizabeth | F   | 1939      |
| 4  | 1880 | Minnie    | F   | 1746      |

在我们之前尝试用纯 Python 加载婴儿名字数据集时，我们必须将 `year` 和 `frequency` 列的值强制转换为 `int` 类型。使用 Pandas 则无需这样做，因为 Pandas 的读取函数旨在自动推断列的数据类型，从而允许异构类型的列。DataFrame 对象的 `dtypes` 属性提供了每列所用数据类型的概览：

```python
print(df.dtypes)
```

```
year            int64
name            object
sex             object
frequency       int64
dtype: object
```

这表明 `read_csv()` 已经准确地推断出了不同列的数据类型。由于 Pandas 使用 NumPy 存储数据（见第 3 章），上图显示的数据类型是继承自 NumPy 的数据类型。字符串以不透明的 Python 对象形式存储（因此是 `object`），整数存储为 64 位整数（`int64`）。请注意，在使用整数时，虽然 Python 允许我们使用任意大的数字，但 NumPy 和 Pandas 通常使用 64 位整数（即介于 $-2^{63}$ 和 $2^{63} - 1$ 之间的整数）。

#### 数据选择

可以使用在 Python 字典中熟悉的语法通过名称访问列：

```python
df['name'].head()
```

```
0       Mary
1       Anna
2       Emma
3       Elizabeth
4       Minnie
```

请注意，`DataFrame.head()` 方法既可以对单列调用，也可以对整个数据框调用。该方法是多种既可以作用于列也可以作用于数据框的方法之一（就像 `copy()` 是列表和字典类的方法一样）。以这种方式访问列会生成一个 Series 对象，这是 Pandas 中主要的一维数据类型。Series 对象是构建在 NumPy 的 `ndarray` 对象之上的高级数据结构（见第 3 章）。Series 对象底层的数据可以通过 `Series.values` 属性检索：

```python
print(type(df['sex'].values))
```

```
<class 'numpy.ndarray'>
```

Series 对象底层的数据类型是 NumPy 的一维 `ndarray` 对象。类似地，DataFrame 对象构建在二维 `ndarray` 对象之上。`ndarray` 对象可以被视为 Pandas 的 Series 和 DataFrame 对象的底层对应物。虽然 NumPy 及其数据结构对于科学计算中的许多用例已经足够，但 Pandas 专门添加了为数据分析目的而设计的各种丰富功能。

让我们继续探索访问数据框的方式。通过提供列名列表来选择多列：

```python
df[['name', 'sex']].head()
```

|    | name      | sex |
|----|-----------|-----|
| 0  | Mary      | F   |
| 1  | Anna      | F   |
| 2  | Emma      | F   |
| 3  | Elizabeth | F   |
| 4  | Minnie    | F   |

要选择 DataFrame 对象的特定行，我们采用与从列表、字符串或其他有序序列类型中检索多个项相同的切片语法。我们将切片提供给 `DataFrame.iloc`（“整数位置”）属性。

```python
df.iloc[3:7]
```

|    | year | name      | sex | frequency |
|----|------|-----------|-----|-----------|
| 3  | 1880 | Elizabeth | F   | 1939      |
| 4  | 1880 | Minnie    | F   | 1746      |
| 5  | 1880 | Margaret  | F   | 1578      |
| 6  | 1880 | Ida       | F   | 1472      |

也可以使用整数位置检索单行：

```python
df.iloc[30]
```

|           |          |
|-----------|----------|
| year      | 1880     |
| name      | Catherine|
| sex       | F        |
| frequency | 688      |

每个 DataFrame 都有一个 `index` 和一个 `columns` 属性，分别表示行索引和列名。与这些属性关联的对象都称为“索引”，是 `Index`（或其子类之一）的实例。像 Python 元组一样，`Index` 旨在表示一个不可变的序列。然而，该类比普通元组功能强大得多，因为 `Index` 的实例支持 NumPy 数组支持的许多操作。

```python
print(df.columns)
```

```
Index(['year', 'name', 'sex', 'frequency'], dtype='object')
```



print(df.index)

RangeIndex(start=0, stop=1858436, step=1)

在加载数据时，我们并未指定数据集中的哪一列应作为“索引”使用，即一个可用于标识和选择表中特定行的对象。因此，`read_csv()`函数默认认为索引缺失，并自动创建一个RangeIndex对象。RangeIndex类似于`range`函数生成的不可变数字序列，本质上是一个有序的数字序列。

有时，存储在CSV文件中的数据集包含一列天然索引，其值可用于引用行。也就是说，有时数据集具有有意义的“行名”，我们希望像通过列名访问列一样，通过这些行名来访问行。在这种情况下，我们可以在加载数据集时识别该索引，或者在加载后设置索引。`read_csv()`函数接受一个参数`index_col`，用于指定哪一列应作为生成DataFrame的索引。例如，要使用`year`列作为DataFrame的索引，我们可以这样写：

```python
df = pd.read_csv('data/names.csv', index_col=0)
df.head()
```

| year | name | sex | frequency |
|---|---|---|---|
| 1880 | Mary | F | 7065 |
| 1880 | Anna | F | 2604 |
| 1880 | Emma | F | 2003 |
| 1880 | Elizabeth | F | 1939 |
| 1880 | Minnie | F | 1746 |

要在DataFrame构建后更改其索引，可以使用`DataFrame.set_index()`方法。此方法接受一个位置参数，代表我们希望用作索引的列名。例如，要将索引设置为`year`列，我们可以这样写：

```python
# 首先在不指定索引的情况下重新加载数据
df = pd.read_csv('data/names.csv')
df = df.set_index('year')
df.head()
```

| year | name | sex | frequency |
|---|---|---|---|
| 1880 | Mary | F | 7065 |
| 1880 | Anna | F | 2604 |
| 1880 | Emma | F | 2003 |
| 1880 | Elizabeth | F | 1939 |
| 1880 | Minnie | F | 1746 |

默认情况下，此方法返回一个具有新索引的DataFrame版本（旧索引被丢弃）。将DataFrame的索引设置为其某一列，使我们能够使用数据框的`loc`属性通过索引标签选择行。例如，要选择1899年的所有行，我们可以这样写：

```python
df.loc[1899].head()
```

```
      name sex  frequency
year                       
1899    Mary   F     13172
1899    Anna   F      5115
1899   Helen   F      5048
1899 Margaret   F      4249
1899     Ruth   F      3912
```

我们可以进一步指定感兴趣的值。通过向DataFrame的`.loc`属性传递行索引的一个元素和一个列名，可以选择与特定年份（如1921年）关联的行的特定列。考虑以下示例，其中我们索引1921年的所有行，然后选择`name`列：

```python
df.loc[1921, 'name'].head()
```

```
year
1921        Mary
1921      Dorothy
1921       Helen
1921    Margaret
1921         Ruth
```

如果我们想将整个数据框视为NumPy数组，也可以使用访问NumPy数组元素的相同语法来访问数据框的元素。如果这是我们希望实现的目标，我们可以将相关的行和列索引传递给DataFrame的`.iloc`属性：

```python
print(df.iloc[10, 2])
```

```
1258
```

在上面的代码块中，第一个索引值10指定了第11行（包含('Annie', 'F', 1258)），第二个索引2指定了第3列（`frequency`）。

NumPy数组的索引，从而也是DataFrame对象的索引，可以变得更加复杂，正如我们将在后续示例中尝试展示的那样。首先，我们可以根据特定的行索引选择多个列。例如，要选择1921年行的`name`和`sex`列，我们可以这样写：

```python
df.loc[1921, ['name', 'sex']].head()
```

```
        name sex
year           
1921    Mary   F
1921  Dorothy   F
1921    Helen   F
1921 Margaret   F
1921     Ruth   F
```

类似地，我们可以使用多个行选择标准，如下所示：

```python
df.loc[[1921, 1967], ['name', 'sex']].head()
```

| year | name | sex |
|---|---|---|
| 1921 | Mary | F |
| 1921 | Dorothy | F |
| 1921 | Helen | F |
| 1921 | Margaret | F |
| 1921 | Ruth | F |

在此示例中，我们选择年份为1921年或1967年的行的`name`和`sex`列。为了确认1967年的行确实被选中，我们可以使用DataFrame的`.tail()`方法查看最后几行：

```python
df.loc[[1921, 1967], ['name', 'sex']].tail()
```

| year | name | sex |
|---|---|---|
| 1967 | Zbigniew | M |
| 1967 | Zebedee | M |
| 1967 | Zeno | M |
| 1967 | Zenon | M |
| 1967 | Zev | M |

相同的索引机制可用于DataFrame的`.iloc`进行位置索引，如下例所示：

```python
df.iloc[[3, 10], [0, 2]]
```

| year | name | frequency |
|---|---|---|
| 1880 | Elizabeth | 1939 |
| 1880 | Annie | 1258 |

更复杂的是使用整数切片选择一系列行和列。在下面的代码块中，我们选择从位置1000到1100的所有行，以及最后两列：

```
1880 M 274
1880 M 271
```

请记住，DataFrame对象底层的数据结构是一个二维NumPy ndarray对象。可以通过`values`属性访问底层的ndarray。因此，同样的索引和切片机制可以直接应用在这个更底层的数据结构上，即：

```python
array = df.values
array_slice = array[1000:1100, -2:]
```

在前面的内容中，我们介绍了在Pandas中处理表格数据的基础知识。自然，关于Pandas的对象还有很多可以说的。接下来，我们将介绍Pandas提供的其他各种功能（例如，更高级的数据选择策略和绘图技术）。为了使本章对Pandas功能的介绍更加生动，我们将通过探索Lieberson (2000)中讨论的命名实践的长期变化来实现。

### 4.2 映射文化变迁

#### 4.2.1 命名实践的更替

Lieberson (2000) 探讨了过去两个世纪中命名实践的文化变迁。如前所述，他描述了新生儿最常用名字变化速率的加速。量化映射命名实践中的文化变迁可以通过考虑它们的“更替序列”（参见Acerbi和Bentley 2014）来实现。更替可以定义为在特定时间点$t$，进入按受欢迎程度排序的排名列表第$n$位的新名字的数量。计算更替序列涉及以下步骤：首先，我们可以计算一个年度受欢迎程度指数，该指数包含特定年份的所有唯一名字，并按其使用频率降序排列。随后，可以将这些受欢迎程度指数按时间顺序排列，使我们能够将每年的指数与前一年进行比较。对于排名列表中的每个位置，我们统计在连续两年之间排名中发生的“变动”次数。这个“变动次数”就称为更替。计算我们集合中所有时间步的更替即可得到更替序列。

为了说明这些步骤，考虑表4.1中的一个示例，该表包含五个按时间顺序排列的排名列表。

表4.1
五个时间点上名字受欢迎程度排名的示例。

| 排名 | $t_1$ | $t_2$ | $t_3$ | $t_4$ | $t_5$ |
|---|---|---|---|---|---|
| 1 | John | John | Henry | Henry | Henry |
| 2 | Henry | Henry | John | John | John |
| 3 | Lionel | William | Lionel | Lionel | Lionel |
| 4 | William | Gerard | William | Gerard | Gerard |
| 5 | Gerard | Lionel | Gerard | William | William |

对于每两个连续的时间点，例如$t_1$和$t_2$，统计在特定位置$n$进入排名列表的新名字数量。在$t_1$和$t_2$之间，位置1和2的新名字数量等于零，而位置3有一个不同的名字（即William）。当我们比较$t_2$和$t_3$时，最高排名的更替等于一，因为Henry取代了John的位置。接下来，我们将重新回顾这些步骤，并在Python中实现一个函数`turnover()`来为任意时间序列数据计算更替序列。

第一步是计算年度受欢迎程度指数，由特定年份按使用频率排序的领先名字组成。由于我们无法直接访问使用频率，我们将根据名字的频率值构建这些排名。每个年度受欢迎程度指数将由一个Series对象表示，其中包含名字，名字的顺序代表其排名。以下代码块实现了一个创建年度受欢迎程度指数的小函数：

```python
def df2ranking(df, rank_col='frequency', cutoff=20):
    """将数据框转换为受欢迎程度指数。"""
    df = df.sort_values(by=rank_col, ascending=False)
    df = df.reset_index()
    return df['name'][:cutoff]
```

在此函数中，我们使用`DataFrame.sort_values()`方法按频率值对DataFrame对象的行进行降序排序（即`ascending=False`）。<sup>2</sup> 随后，我们通过重置其索引，将DataFrame的索引替换为（默认的）RangeIndex。最后，我们返回`name`列，并切片该Series对象到提供的截止值，从而检索到$n$个最受欢迎的名字。

下一步是为集合中的每一年计算受欢迎程度指数，并将它们按时间顺序排列。这可以通过多种方式实现。我们将展示其中两种。第一种解决方案在以下代码块中实现：

```python
girl_ranks, boy_ranks = [], []
for year in df.index.unique():
    for sex in ('F', 'M'):
        if sex == 'F':
            year_df = df.loc[year]
```

> <sup>2</sup> 并列（具有相同频率的行）没有以任何特别有意义的方式解决。如果对具有相同频率的项目排序很重要，请提供一个列列表而不是单个列作为`by`参数。跟踪并列需要不同的方法。



#### 4.5 案例研究：婴儿姓名的流行度

```python
ranking = df2ranking(year_df.loc[year_df['sex'] == sex])
ranking.name = year
girl_ranks.append(ranking)
else:
    year_df = df.loc[year]
    ranking = df2ranking(year_df.loc[year_df['sex'] == sex])
    ranking.name = year
    boy_ranks.append(ranking)

girl_ranks = pd.DataFrame(girl_ranks)
boy_ranks = pd.DataFrame(boy_ranks)
```

让我们逐行分析这个实现。首先，我们创建两个列表（`girl_ranks` 和 `boy_ranks`），它们将保存女孩和男孩名字的年度流行度指数。其次，我们通过调用索引的 `unique()` 方法遍历集合中的所有年份，这会产生一个包含唯一整数的 NumPy 数组。我们想为男孩和女孩创建单独的流行度排名，这就是为什么我们在第三步中遍历两种性别。接下来，我们通过以下步骤为特定年份和性别构建流行度指数：(i) 在 `df` 中选择所有行都是男孩名字的数据，(ii) 从特定年份中子选择行，并且 (iii) 将函数 `df2ranking()` 应用于步骤 i 和 ii 产生的数据框。`Series` 对象具有 `name` 属性，使开发者能够为 `Series` 命名。当多个 `Series` 组合成一个 `DataFrame` 时，`Series` 变成列，此时为 `Series` 对象命名特别有用。（我们稍后将演示这一点。）在第四步为年度流行度指数命名后，我们将其附加到特定性别的排名列表中。最后，我们在最后两行中构建两个新的 `DataFrame` 对象，分别表示男孩和女孩名字的年度流行度指数。在这些 `DataFrame` 中，每一行代表一个年度流行度指数，每一列代表一个名字在该指数中的位置。产生的数据框的行索引是基于我们提供给每个单独 `Series` 对象的 `name` 属性构建的。

上述解决方案很难理解，而且相当冗长。我们现在将演示第二种解决方案，它更容易阅读，更加简洁，并且稍微更快。这种方法使用了 `DataFrame.groupby()` 方法。使用 `groupby()` 通常涉及两个元素：我们想要聚合行的列和一个以行为输入并产生单个结果的函数。以下代码行说明了如何计算数据集中每个名字的中位数年份（也许可以解释为其常规使用期中点的估计值）：

```python
# we use reset_index() to make year available as a column
df.reset_index().groupby('name')['year'].median().head()
```

| name     |         |
|----------|---------|
| Aaban    | 2,011.50|
| Aabha    | 2,013.00|
| Aabid    | 2,003.00|
| Aabriella| 2,014.00|
| Aada     | 2,015.00|

要查看早已过时的名字（例如，“Zilpah”、“Alwina”、“Pembroke”），我们只需按升序对序列排序：

```python
df.reset_index().groupby('name')['year'].median().sort_values().head()
```

```
name
Roll     1,881.00
Zilpah   1,881.00
Crete    1,881.50
Sip      1,885.00
Ng       1,885.00
```

掌握了这个新工具，我们大大简化了之前的操作，注意到如果我们想按数据框的索引（而不是其列之一）进行分组，我们通过使用 `level=0` 关键字参数来实现：

```python
boy_ranks = df.loc[df.sex == 'M'].groupby(level=0).apply(df2ranking)
girl_ranks = df.loc[df.sex == 'F'].groupby(level=0).apply(df2ranking)
```

现在构建每个数据框只需要一行代码！这个实现使用了两个关键部分：`DataFrame.groupby()` 和 `DataFrame.apply()`。首先，让我们更详细地解释 `DataFrame.groupby()` 方法。`groupby()` 用于根据某些标准将数据集分割成 n 组行。考虑以下示例数据集：

```python
import numpy as np

data = pd.DataFrame({
    'name': [
        'Jennifer', 'Claire', 'Matthew', 'Richard', 'Richard', 'Claire',
        'Matthew', 'Jennifer'
    ],
    'sex': ['F', 'F', 'M', 'M', 'M', 'F', 'M', 'F'],
    'value': np.random.rand(8)
})
data
```

```
       name sex     value
0  Jennifer   F  0.084494
1     Claire   F  0.490563
2   Matthew   M  0.762219
3   Richard   M  0.190028
4   Richard   M  0.438183
5     Claire   F  0.443288
6   Matthew   M  0.774311
7  Jennifer   F  0.426748
```

要根据 `sex` 列将此数据集分成组，我们可以这样写：

```python
grouped = data.groupby('sex')
```

`DataFrame.groupby()` 产生的每个组都是 `DataFrame` 的实例。这些组被“存储”在一个所谓的 `DataFrameGroupBy` 对象中。可以通过 `DataFrameGroupBy.get_group()` 方法检索特定的组，例如：

```python
grouped.get_group('F')
```

```
          name sex     value
0     Jennifer   F  0.084494
1        Claire   F  0.490563
5        Claire   F  0.443288
7     Jennifer   F  0.426748
```

`DataFrameGroupBy` 对象是可迭代的，如以下代码块所示：

```python
for grouper, group in grouped:
    print('grouper:', grouper)
    print(group)
```

```
grouper: F
       name sex     value
0  Jennifer   F  0.084494
1     Claire   F  0.490563
5     Claire   F  0.443288
7  Jennifer   F  0.426748
grouper: M
       name sex     value
2   Matthew   M  0.762219
3   Richard   M  0.190028
4   Richard   M  0.438183
6   Matthew   M  0.774311
```

也许 `DataFrameGroupBy` 对象最有趣的属性是它们使我们能够方便地根据其分组执行后续计算。例如，要计算每个性别组 `value` 列的总和或平均值，我们这样写：

```python
grouped.sum()
```

```
        value
sex         
F        1.45
M        2.16
```

```python
grouped['value'].mean()
```

```
sex
F    0.36
M    0.54
```

这两个聚合操作也可以使用更通用的 `DataFrameGroupBy.agg()` 方法执行，该方法接受一个用于聚合组的函数作为参数。例如，要计算组的总和，我们可以使用 NumPy 的 `sum` 函数：

```python
grouped['value'].agg(np.sum)
```

```
sex
F    1.45
M    2.16
```

Pandas 的方法也可以用作聚合操作。由于无法抽象地引用 `DataFrame` 或 `Series` 方法（即，没有附加实例），方法使用字符串命名：

```python
grouped['value'].agg(['size', 'mean'])
```

```
      size      mean
sex                 
F        4  0.362148
M        4  0.541168
```

同样，要构建一个新的 `DataFrame`，将所有唯一的名字聚合成一个字符串，我们可以这样写：

```python
def combine_unique(names):
    return ' '.join(set(names))
```

```python
grouped['name'].agg(combine_unique)
```

```
sex
F         Jennifer Claire
M    Matthew Richard
```

除了聚合数据，我们还可以将函数应用于 `DataFrameGroupBy` 对象的单个 `DataFrame` 对象。在上述为男孩和女孩名字创建年度流行度排名的解决方案中，我们将函数 `df2ranking()` 应用于 `groupby(level=0)` 产生的每个组（回忆一下，`level=0` 是我们如何使用索引作为分组器）。对 `df2ranking()` 的每次调用都返回一个 `Series` 对象。一旦函数应用于所有年份（即，组），年度流行度指数就会组合成一个新的 `DataFrame` 对象。

一个排名列表的长度为 *n*，时间为 *t*。为了计算这个数字，需要一个程序来比较两个排名 *A* 和 *B* 并返回它们的差异大小。数据类型 `set` 是一个无序的、类似容器的唯一元素集合。Python 的 `set` 对象实现提供了许多方法来比较两个集合。例如，`set.intersection()` 返回两个集合的交集（即，同时存在于两个集合中的所有元素）。另一个比较方法是 `set.union()`，它返回一个新集合，其中包含在任一集合中找到的所有元素（即，它们的并集）。一个对我们目的有用的方法是 `set.difference()`，它返回所有在集合 *A* 中但不在集合 *B* 中的元素。考虑以下示例：

```python
A = {'Frank', 'Henry', 'James', 'Richard'}
B = {'Ryan', 'James', 'Logan', 'Frank'}
```

```python
diff_1 = A.difference(B)
diff_2 = A - B
```

```python
print(f"Difference of A and B = {diff_1}")
print(f"Difference of A and B = {diff_2}")
```

```
Difference of A and B = {'Henry', 'Richard'}
Difference of A and B = {'Henry', 'Richard'}
```

请注意，两个集合之间的差异可以通过显式调用 `set.difference()` 方法（`diff_1`）或隐式地通过从集合 *A* 中减去集合 *B*（`diff_2`）来计算。通过获取 `set.difference()` 产生的集合的长度，我们得到集合 *A* 中新元素的数量：

```python
print(len(A.difference(B)))
```

虽然 `set.difference()` 提供了一种计算两个唯一元素容器之间差异的方便方法，但如何将此方法应用于我们的数据框 `boy_ranks` 和 `girl_ranks`（其行本质上是 NumPy 数组）并不直接。然而，这些行可以通过使用上面讨论的 `DataFrame.apply()` 方法转换为 set 对象：

```python
boy_ranks.apply(set, axis=1).head()
```

```
year
1880    {Joe, William, Louis, Fred, Thomas, Albert, Ch…
1881    {William, Louis, Fred, Thomas, Albert, Charles,
1882    {Clarence, William, Louis, Fred, Thomas, Alber…
1883    {Clarence, William, Louis, Fred, Thomas, Alber…
1884    {Clarence, William, Louis, Fred, Thomas, Alber…
```

可选参数 `axis=1` 表示该“函数”应应用于数据框的每一行，或者换句话说，应从每一行的元素创建一个集合（参见第 3.5.4 节）。（使用 `axis=0`，该函数将应用于每一列。）现在我们已经将行转换为集合对象...



将我们的数据框转换为集合对象后，可以使用 `set.difference()` 来计算两个相邻年度流行度指数之间的差异。然而，为了实现这一点，我们首先需要实现一个遍历所有相邻年份对的过程。我们将展示两种实现方式。

第一种实现采用简单的 `for` 循环，它遍历数据框的索引（即年份），并将特定年份 *t* 的名称集合与前一年（*t* − 1）的名称集合进行比较。考虑以下代码块：

```python
def turnover(df):
    """Compute the 'turnover' for popularity rankings."""
    df = df.apply(set, axis=1)
    turnovers = {}
    for year in range(df.index.min() + 1, df.index.max() + 1):
        name_set, prior_name_set = df.loc[year], df.loc[year - 1]
        turnovers[year] = len(name_set.difference(prior_name_set))
    return pd.Series(turnovers)
```

让我们逐行分析 `turnover()` 函数。首先，使用 `df.apply(set, axis=1)`，我们将原始数据框转换为一个 Series 对象，该对象由每年前 *n* 个名称（表示为集合对象）组成。在第四行初始化字典 `turnovers` 后，我们在第五至七行遍历所有相邻年份对。对于每一年，我们检索其对应的名称集合（`name_set`）和前一年的名称集合（`prior_name_set`）。随后，在第七行，我们统计 `name_set` 中不在 `prior_name_set` 中的名称数量，并将该数字添加到字典 `turnovers` 中。最后，我们基于 `turnovers` 字典构建并返回一个新的 Series 对象，该对象由计算出的更替值组成，并以年份作为其索引。该函数的调用方式如下：

```
boy_turnover = turnover(boy_ranks)
boy_turnover.head()
```

```
1881    1
1882    1
1883    0
1884    1
1885    0
```

现在让我们看看第二种 `turnover()` 的实现。这种实现更广泛地利用了 Pandas 库提供的功能，使其与第一种实现相比，更少冗长且更简洁。考虑以下函数定义：

```python
def turnover(df):
    """Compute the 'turnover' for popularity rankings."""
    df = df.apply(set, axis=1)
    return (df.iloc[1:] - df.shift(1).iloc[1:]).apply(len)
```

与之前类似，我们首先将原始数据框 `df` 的行转换为集合对象。返回语句更为复杂。在讨论细节之前，让我们先描述其背后的基本思想。回想一下，Python 允许我们使用算术运算符 $-$ 来计算两个集合之间的差异，例如 $A - B$，其中 $A$ 和 $B$ 都是集合类型。此外，请记住 NumPy 数组（以及 Pandas Series）允许向量化操作，如加法、乘法和减法。这两者的结合为我们提供了执行集合差异向量化计算的手段：对于由 $n$ 个集合对象组成的两个数组（或 Series）$A$ 和 $B$，我们可以通过编写 $A - B$ 来计算成对的集合差异。考虑以下示例：

```python
A = np.array([{'Isaac', 'John', 'Mark'}, {'Beth', 'Rose', 'Claire'}])
B = np.array([{'John', 'Mark', 'Benjamin'}, {'Sarah', 'Anna', 'Susan'}])

C = A - B
print(C)
```

```
array([{'Isaac'}, {'Rose', 'Claire', 'Beth'}], dtype=object)
```

使用向量化操作计算两个 NumPy 数组之间的“成对差异”是通过比较具有匹配索引的元素来实现的，即比较 A 和 B 中位置 0 的元素，比较 A 和 B 中位置 1 的元素，依此类推。相同的机制也用于在 Series 对象上执行向量化操作。然而，虽然 NumPy 数组的成对比较基于匹配的位置索引，但两个 Series 对象之间的成对比较可以基于其他索引类型执行，例如标签索引。`turnover()` 的第二个函数定义中的表达式 `df.iloc[1:] - df.shift(1).iloc[1:]` 以如下方式利用此功能。首先，使用 `df.shift(1)`，我们将 Series 对象的索引“移动”1 位，生成一个新的 Series，其索引增加了 1：

```python
s = boy_ranks.apply(set, axis=1)
s.shift(1).head()
```

```
year
1880                                                         NaN
1881                           {Joe, William, Louis, Fred, Thomas, Albert, Ch...
1882                  {William, Louis, Fred, Thomas, Albert, Charles...
1883              {Clarence, William, Louis, Fred, Thomas, Alber...
1884              {Clarence, William, Louis, Fred, Thomas, Alber...
```

其次，移动 Series 对象的索引使我们能够使用向量化操作来计算相邻年度流行度指数之间的差异，即 `df.iloc[1:] - df.shift(1).iloc[1:]`。在此成对比较中，原始 Series 中对应于例如 1881 年的集合，与移位 Series 中相同年份的集合进行比较，而后者实际上代表了原始数据中 1880 年的集合。最后一个问题是：为什么我们要从第二项开始对 Series 对象进行切片？这是因为我们无法计算数据中第一年的更替率，所以我们对原始和移位的 Series 对象都从第二项（即数据集中的第二年）开始切片。`df.iloc[1:] - df.shift(1).iloc[1:]` 返回一个新的 Series 对象，其中的集合代表特定年份的所有新名称：

```python
differences = (s.iloc[1:] - s.shift(1).iloc[1:])
differences.head()
```

```
year
1881    {Charlie}
1882    {Clarence}
1883            {}
1884    {Grover}
1885            {}
```

计算年度更替率的最后一步是将函数 `len()` 应用于此新 Series 对象中的每个集合：

```python
turnovers = differences.apply(len)
turnovers.head()
```

```
year
1881    1
1882    1
1883    0
1884    1
1885    0
```

既然我们已经解释了第二种 `turnover()` 实现的所有代码行，让我们通过调用该函数来结束本节：

```python
boy_turnover = turnover(boy_ranks)
boy_turnover.head()
```

```
year
1881    1
1882    1
1883    0
1884    1
1885    0
```

```python
girl_turnover = turnover(girl_ranks)
girl_turnover.head()
```

```
year
1881    0
1882    2
1883    1
1884    1
1885    0
```

![Figure 4.1. Visualization of the absolute turnover for girl names in the United States of America.](img/cae2854033051047b827a2ff337bc3c4_160_0.png)

这需要消化的内容很多。掌握 Pandas 这样一个丰富而复杂的库需要时间、耐心和练习。随着你对这个库越来越熟悉，你将越来越多地看到让代码更简单、更清晰、更快捷的机会。我们的建议是从一个更详细的解决方案开始。这不总是最有效的解决方案，但它确保你理解所有各个步骤。当这样的初稿解决方案有效时，你可以尝试用 Pandas 提供的各种工具逐步替换某些部分。

#### 4.2.2 可视化更替率

在上一节中，我们展示了如何计算年度更替率。我们现在通过创建一些可视化图表来提供更多关于计算出的更替率序列的洞察。Pandas 库的真正卖点之一是它让我们能够轻松地绘制数据。遵循“展示，不要讲述”的原则，让我们演示一下 Pandas 的绘图功能。要生成每个年度绝对更替率的简单图表（见图 4.1），我们编写如下代码：

```python
ax = girl_turnover.plot(
    style='o',
    ylim=(-0.1, 3.1),
    alpha=0.7,
    title='Annual absolute turnover (girls)')
ax.set_ylabel("Absolute turnover")
```

![Figure 4.2. Histogram of the turnover for girl names in the United States of America.](img/cae2854033051047b827a2ff337bc3c4_161_0.png)

Pandas 的两种核心数据类型（Series 和 DataFrame）都具有 `plot()` 方法，该方法使我们能够高效便捷地生成高质量的数据可视化。在上面的例子中，在 Series 对象 `girl_turnover` 上调用 `plot()` 方法，生成了每个年度绝对更替率的简单可视化。请注意，Pandas 自动为 X 轴添加了一个标签，该标签对应于 `girl_turnover` 的索引名称。在方法调用中，我们指定了三个参数。首先，通过指定 `style='o'`，我们告诉 Pandas 生成一个带点的图。其次，参数 `ylim=(-0.1, 3.1)` 设置了图的 Y 轴范围。最后，我们使用 `title="Annual absolute turnover (girls)."` 为图表分配了一个标题。

`plot()` 生成的默认图表类型是“线形图”。其他类型包括“柱状图”、“直方图”、“饼图”等等。要创建年度更替率的直方图（见图 4.2），我们可以编写类似以下的代码：

```python
girl_turnover.plot(kind='hist')
```

虽然我们可以看出现代社会更替率较高的趋势，但年度更替率的可视化并没有给我们提供一个易于解读的画面。为了使这种视觉直觉更加清晰和



为了验证其有效性，我们可以采用平滑函数，该函数旨在捕捉数据中的重要模式，同时过滤掉噪声。一种相对简单的平滑函数称为“移动平均”或“滚动均值”。简而言之，此平滑函数为集合中的每个数据点计算前 $w$ 个数据点的平均值。例如，如果 $w = 5$ 且当前数据点来自2000年，则我们取过去五年的平均周转率。Pandas 通过 `Series.rolling()` 方法实现了多种“滚动”功能。此方法的 `window` 参数允许用户指定窗口大小，即前 $w$ 个数据点。通过随后在 `Series.rolling()` 产生的结果上调用 `Series.mean()` 方法，我们便获得了数据的滚动平均值。考虑以下代码块，其中我们将窗口大小设置为25：

```python
girl_rm = girl_turnover.rolling(25).mean()
ax = girl_rm.plot(title="Moving average turnover (girls; window = 25)")
ax.set_ylabel("Absolute turnover")
```

图4.3中生成的可视化结果证实了我们的直觉，因为我们观察到现代周转率有明显的增加。那么，在男孩名字的变化率中，是否存在类似的加速趋势呢？

#### 移动平均周转率（男孩；窗口 = 25）

图4.4. 男孩名字的移动平均周转率可视化（窗口为25年）。

```python
boy_rm = boy_turnover.rolling(25).mean()
ax = boy_rm.plot(title="Moving average turnover (boys; window = 25)")
ax.set_ylabel("Absolute turnover")
```

图4.3中男孩周转率的滚动平均可视化表明，存在类似的加速趋势。因此，我们的分析似乎为 Lieberson (2000) 的观点提供了额外证据，即过去两个世纪以来，儿童常用名字的变化率有所增加。接下来，我们将更深入地探讨美国儿童命名实践在过去两个世纪中的变化。

### 4.3 变化的命名实践

在上一节中，我们发现美国儿童常用名字的变化率存在快速加速的现象。在本节中，我们将揭示命名实践发生的一些具体变化，以及一些有趣的变化模式。我们将通过三个小型案例研究来逐步展开，并在此过程中展示 Pandas 库的一些更高级功能。

#### 4.3.1 名字多样性的增加

与名字变化率加速相关的一个发展是名字的多样化。多位学者观察到，在过去两个世纪中，越来越多的名字被使用，而与此同时，最受欢迎的名字被使用的频率却越来越低（Lieberson 2000）。在本节中，我们尝试用一些实证证据来支持这两个论点。

第一个论点可以通过考察名字的类符比（type-token ratio）随时间推移的变化来探讨。年度类符比是通过将特定年份出现的唯一名字数量（即类型频率）除以这些名字的频率总和（即符例频率）来计算的。对于每一年，我们的数据集都提供了在该年至少出现五次的所有唯一名字的出现频率。因此，计算类符比可以通过将行数除以名字频率总和来实现。以下函数实现了此计算：

```python
def type_token_ratio(frequencies):
    """Compute the type-token ratio of the frequencies."""
    return len(frequencies) / frequencies.sum()
```

接下来，我们将函数 `type_token_ratio()` 应用于按性别分类的年度名字记录。执行以下代码块将生成图4.5所示的女孩名字类符比随时间变化的可视化图。

```python
ax = df.loc[df['sex'] == 'F'].groupby(
    level=0)['frequency'].apply(type_token_ratio).plot()
ax.set_ylabel("type-token ratio")
```

让我们拆解这条长而复杂的语句。首先，使用 `df.loc[df['sex'] == 'F']` 选择所有女性名字的行。其次，使用 `groupby(level=0)` 将所得数据集按年份分组（回顾一下，索引的第一级，即level 0，对应于各行的年份）。随后，我们将函数 `type_token_ratio()` 应用于每个年度子数据集。最后，调用 `plot()` 方法创建计算出的类符比的折线图。使用一个简单的 for 循环，我们便可以为女孩和男孩的名字创建类似的类符比可视化图（见图4.6）：

```python
import matplotlib.pyplot as plt

# create an empty plot
fig, ax = plt.subplots()

for sex in ['F', 'M']:
    counts = df.loc[df['sex'] == sex, 'frequency']
    tt_ratios = counts.groupby(level=0).apply(type_token_ratio)
```

图4.5. 美国女孩名字类符比随时间变化的可视化。

图4.6. 美国女孩和男孩名字类符比随时间变化的可视化。

图4.7. 每年最高相对名字频率的可视化。结果显示最受欢迎名字的使用频率随时间推移明显下降。

```python
# Use the same axis to plot both sexes (i.e. ax=ax)
tt_ratios.plot(label=sex, legend=True, ax=ax)
ax.set_ylabel("type-token ratio")
```

乍一看，上述可视化似乎与名字多样化的假设相悖。毕竟，类符比直到1900年代初期仍保持相对较高，与现代大致相当。难道20世纪初的人们和现在一样具有创造性吗？不，并非如此。要理解20世纪初相对较高的比例，需要考虑到数据集缺少1935年（美国社会保障号码系统引入之前）之前的许多记录。因此，20世纪初的类符比峰值本质上是数据的伪影。1935年之后，数据更加完整可靠。从1960年代开始，我们可以观察到类符比的稳步增长，这更符合多样性增加的假设。

现在让我们转向第二个与多样性相关的发展：我们能否观察到最受欢迎名字使用频率的下降？解决这个问题需要我们计算每年每个名字的相对频率，然后取出特定年份的最高相对频率。考虑以下代码块及其在图4.7中的相应可视化：

```python
def max_relative_frequency(frequencies):
    return (frequencies / frequencies.sum()).max()
```

```python
# create an empty plot
fig, ax = plt.subplots()
```

```python
for sex in ['F', 'M']:
    counts = df.loc[df['sex'] == sex, 'frequency']
    div = counts.groupby(level=0).apply(max_relative_frequency)
    div.plot(label=sex, legend=True, ax=ax)
ax.set_ylabel("Relative frequency")
```

如前所述，我们为两性构建了年度数据集。最高相对频率通过首先计算相对频率（frequencies / frequencies.sum()），然后通过 `Series.max()` 方法在生成的比例向量中找到最大值来计算。结果明确表明最受欢迎名字的相对频率有所下降，这为多样性假设提供了进一步的证据。

#### 4.3.2 对以n结尾的名字存在偏好吗？

人们在多种场合注意到，命名实践中最引人注目的变化之一是以字母n结尾的男孩名字流行度的爆炸式增长。在本节中，我们将演示如何使用 Python 和 Pandas 库来可视化这一发展。在讨论更详细的技术细节之前，让我们先暂停片刻，尝试提出一个更抽象的问题描述。

本质上，我们旨在构建名字结尾字母的年度频率分布。以以下名字集合为例：John, William, James, Charles, Joseph, Thomas, Henry, Nathan。为了计算这组名字结尾字母的频率分布，我们统计每个唯一结尾字母在集合中出现的次数。因此，字母 n 出现两次，字母 y 出现一次。计算集合中所有年份的频率分布，使我们能够研究这些分布中任何可能的趋势。

计算这些频率分布涉及以下两个步骤。第一步是提取数据集中每个名字的最后一个字母。随后，我们计算这些字母的年度频率分布。在解决第一个问题之前，我们首先创建一个代表数据集中所有男孩名字的新 Series 对象：

```python
boys_names = df.loc[df['sex'] == 'M', 'name']
boys_names.head()
```

```
year
1880        John
1880    William
```



1880 James
1880 Charles
1880 George

下一步是提取此Series对象中每个名字的最后一个字符。为此，我们可以借助一个简单的for循环来提取所有结尾字母，最终构建一个新的Series对象。但必须强调的是，使用Python的for循环遍历DataFrame或Series对象效率相当低下且速度缓慢。在处理Pandas对象（以及类似的NumPy对象）时，几乎总是存在更高效、更快捷的解决方案。事实上，每当试图对DataFrame、Series或NumPy的ndarray使用for循环时，都应尝试用向量化操作重新表述手头的问题。Pandas为Series和Index对象提供了多种“向量化字符串函数”，包括但不限于首字母大写函数（`Series.str.capitalize()`）、查找子串函数（`Series.str.find()`）以及分割字符串函数（`Series.str.split()`）。要将`boys_names`中的所有名字转为小写，我们编写如下代码：

```
boys_names.str.lower().head()
```

year
1880 John
1880 william
1880 james
1880 charles
1880 george

类似地，要提取所有以字母o作为第一个元音的名字，我们可以使用正则表达式，编写如下代码：

```
boys_names.loc[boys_names.str.match('[^aeiou]+o[^aeiou]',
                                  case=False)].head()
```

year
1880 John
1880 Joseph
1880 Thomas
1880 Robert
1880 Roy

函数`Series.str.get(i)`提取Series或Index对象中每个元素的第i个位置的元素。例如，要提取每个名字的第一个字母，我们编写：

```
boys_names.str.get(0).head()
```

year
1880 J
1880 W
1880 J
1880 C
1880 G

类似地，要检索每个名字的最后一个字母，只需将参数设为-1调用该函数：

```
boys_coda = boys_names.str.get(-1)
boys_coda.head()
```

```
year
1880 n
1880 m
1880 s
1880 s
1880 e
```

现在我们已经提取了数据集中每个名字的最后一个字母，可以继续下一个任务，即计算这些字母在每年的频率分布。与之前类似，我们可以通过在`boys_coda`的索引上使用`Series.groupby()`方法将数据按年份分组。随后，对每个年度子集调用`Series.value_counts()`方法，得到其值的频率分布。通过提供参数`normalize=True`，计算出的频率被归一化到0到1的范围内。考虑以下代码块：

```
boys_fd = boys_coda.groupby('year').value_counts(normalize=True)
boys_fd.head()
```

```
year name
1880 n 0.18
    e 0.16
    s 0.10
    y 0.10
    d 0.08
```

这最后一步完成了名字末尾字母年度频率分布的计算。基于标签定位的索引器`Series.loc`使我们能够方便地从这些分布中选择和提取数据。例如，要选择1940年的频率分布，我们编写如下代码：

```
boys_fd.loc[1940].sort_index().head()
```

```
name
a 0.03
b 0.00
c 0.00
d 0.07
e 0.16
```

类似地，要选择1960年字母n、p和r的相对频率，我们编写：

156 • 第4章

```
boys_fd.loc[[(1960, 'n'), (1960, 'p'), (1960, 'r')]]
```

```
year  name
1960  n      0.19
      p      0.00
      r      0.05
```

虽然对于选择数据很方便，但作为具有多个索引（在Pandas中表示为MultiIndex）的Series对象，对于对每个字母进行时间序列分析来说就不那么方便了。更好的表示形式是一个DataFrame对象，其列标识唯一的姓名末字母，索引代表每个对应年份。为了将Series“重塑”为此形式，我们可以使用`Series.unstack()`方法：

```
boys_fd = boys_fd.unstack()
boys_fd.head()
```

```
name    a     b     c     d   ...      w     x     y     z
year  ...                                ...
1880  0.03  0.01  0.01  0.08  ...    0.01  0.00  0.10  0.00
1881  0.03  0.01  0.01  0.08  ...    0.01  0.01  0.10  0.00
1882  0.03  0.01  0.01  0.08  ...    0.01  0.00  0.10  0.00
1883  0.03  0.00  0.01  0.08  ...    0.01  0.00  0.09  0.00
1884  0.03  0.01  0.01  0.08  ...    0.01  0.00  0.10  0.00
```

可以观察到，`Series.unstack()`将`boys_fd`索引的`name`级别解堆叠或透视到列轴。因此，该方法生成一个新的DataFrame对象，其中索引的最内层级别（即姓名末字母）作为列标签，最外层级别（即年份）作为行索引。请注意，新的DataFrame对象包含NaN值，表示缺失数据。这些NaN值是将Series转置为DataFrame对象的结果。Series表示只存储特定年份观察到的姓名末字母的频率。然而，由于DataFrame本质上是一个矩阵，因此需要指定每个单元格的内容，从而填充年份和姓名末字母的每种组合。Pandas使用默认值NaN填充缺失的单元格。本质上，我们DataFrame中的NaN值代表在特定年份未出现的姓名末字母。因此，将这些值表示为零更有意义。可以使用`DataFrame.fillna()`方法将NaN值转换为不同的表示形式。在以下代码块中，我们将NaN值填充为零：

```
boys_fd = boys_fd.fillna(0)
```

将Series对象转换为DataFrame的目标是更方便地绘制各个字母的时间序列图。执行以下代码块将为`boys_fd`中的八个有趣字母（即列）生成时间序列图（见图4.8；绘制其余字母留作读者练习）：

```
import matplotlib.pyplot as plt
```

```
fig, axes = plt.subplots(nrows=2, ncols=4, sharey=True, figsize=(12, 6))
```

![](img/cae2854033051047b827a2ff337bc3c4_171_0.png)

图4.8. 男孩名字末字母频率随时间变化的可视化。

```
letters = ["a", "d", "e", "i", "n", "o", "s", "t"]
axes = boys_fd[letters].plot(
    subplots=True,
    ax=axes,
    title=letters,
    color='C0',
    grid=True,
    legend=False)

# The X axis of each subplot is labeled with 'year'.
# We remove those and add one main X axis label
for ax in axes.flatten():
    ax.xaxis.label.set_visible(False)
fig.text(0.5, 0.04, "year", ha="center", va="center", fontsize="x-large")
# Reserve some additional height for space between subplots
fig.subplots_adjust(hspace=0.5)
```

在解释这些图表之前，让我们先解释一下用于创建图表的一些参数。使用`pyplot.subplots()`，我们创建一个图形和一组子图。子图分布在两行（`nrows=2`）和四列（`ncols=4`）中。参数`sharey=True`表示所有子图应共享Y轴（即具有相同的限制），并使一些Y轴标签不可见。子图通过调用`boys_fd`的`plot()`方法填充。为此，需要将参数`subplots`设置为True，以确保每个变量（即列）在单独的图中可视化。通过指定`ax`参数，我们告诉Pandas在构建的子图中绘制不同的图形（即`ax=axes`）。最后，当提供标题列表作为`title`参数时，每个子图获得自己的标题。其余代码行有助于清理图表。

从图4.8可以观察到几点。首先，名字末字母*n*使用频率的时间序列图证实了以字母*n*结尾的男孩名字流行度急剧上升的推断。多年来，数字逐渐增加，然后在1990年代和2000年代突然飙升。第二个观察到的现象是名字末字母*e*以及字母*d*的稳步下降。最后，我们注意到字母*i*在1990年代末期相对突然的流行。

#### 4.3.3 美国的中性名字

在最后一节中，我们将梳理数据集中的顶级中性名字（关于中性名字演变的讨论，参见Barry和Harper 1982）。有些名字，如Frank或Mike，过去和现在主要是给男孩的，而另一些则同时用于男性和女性。本节的目标是创建一个顶级*n*中性名字的可视化，描绘每个名字在男孩和女孩之间的使用比例随时间的变化。创建此可视化需要对Pandas库进行一些相对高级的使用。但在深入技术细节之前，让我们先确定“*n*个最具中性特点的名字”意味着什么。可以说，一个名字的中性程度可以根据其在男孩和女孩之间的使用比例来定义。一个50-50分配的名字似乎比一个5-95分配的名字更具中性。此外，与使用比例波动强烈的名字相比，那些多年来保持50-50分配的名字在指代男孩还是女孩方面更加模糊。

第一步是确定哪些名字确实在男孩和女孩之间交替使用。可以使用方法`DataFrame.duplicated()`来过滤DataFrame对象的重复行。默认情况下，该方法搜索完全重复的行，即如果两行所有值都相同，则被视为重复。通过为参数`subset`提供一个值，我们指示方法仅考虑一列或多列来识别重复行。因此，通过向`subset`提供值`'name'`，我们可以检索在特定年份出现多次的行。由于名字仅在同时出现于两种性别时才被列出两次，此方法为我们提供了特定年份所有中性名字的列表。考虑以下代码行：

```
d = df.loc[1910]
duplicates = d[d.duplicated(subset='name')]['name']
duplicates.head()
```

```
year
1910     John
1910     James
1910     William
1910     Robert
1910     George
```

有了过滤中性名字的方法，我们可以继续下一步，即计算检索到的中性名字在男孩和

女孩。要计算这个比例，我们需要检索每个名字在两性中的使用频率。默认情况下，`DataFrame.duplicated()` 会将除首次出现外的所有重复项标记为 `True`。如果我们想构建一个重复项列表，这是预期的行为。然而，出于我们的目的，我们需要所有重复项，因为我们需要两性的使用频率来计算使用比例。幸运的是，`DataFrame.duplicated()` 方法提供了 `keep` 参数，当设置为 `False` 时，可以确保所有重复项都被标记为 `True`：

```
d = d.loc[d.duplicated(subset='name', keep=False)]
d.sort_values('name').head()
```

```
name  sex  frequency
year
1910  Abbie   M              8
1910  Abbie   F             79
1910  Addie   M              8
1910  Addie   F            495
1910  Adell   M              6
```

现在我们拥有计算每个中性名字使用比例的所有必要数据。然而，考虑到表格当前的结构，直接计算这个数字并不直接。这个问题可以通过使用之前讨论过的 `DataFrame.pivot_table()` 方法来透视表格来解决：

```
d = d.pivot_table(values='frequency', index='name', columns='sex')
d.head()
```

```
sex        F    M
name
Abbie     79    8
Addie    495    8
Adell     86    6
Afton     14    6
Agnes   2163   13
```

然后，使用向量化操作可以方便地计算最终的使用比例：

```
(d['F'] / (d['F'] + d['M'])).head()
```

```
name
Abbie    0.91
Addie    0.98
Adell    0.93
Afton    0.70
Agnes    0.99
```

我们需要重复这个过程来计算数据集中每年的中性使用比例。这可以通过将必要的步骤包装到一个函数中来实现，随后使用 "分组-然后-应用" 的组合。考虑以下代码块：

```
def usage_ratio(df):
    """计算中性名字的使用比例。"""
    df = df.loc[df.duplicated(subset='name', keep=False)]
    df = df.pivot_table(values='frequency', index='name', columns='sex')
    return df['F'] / (d['F'] + d['M'])
```

```
d = df.groupby(level=0).apply(usage_ratio)
d.head()
```

```
year name
1880 Addie 0.97
      Allie 0.77
      Alma 0.95
      Alpha 0.81
      Alva 0.20
```

我们现在可以继续创建中性比例随时间变化的可视化图表。目标是为每个名字创建一个简单的折线图，反映二十世纪男孩和女孩之间的使用比例。和之前一样，如果我们把当前的 Series 对象转换成一个 DataFrame，其中列标识所有名字，索引代表年份，那么创建这个可视化会容易得多。可以使用 `Series.unstack()` 方法将序列重塑为所需的格式：

```
d = d.unstack(level='name')
d.tail()
```

| name      | Aaden | Aadi | Aadyn | Aalijah | ... | Zyien | Zyion | Zyon | Zyree |
|-----------|-------|------|-------|---------|-----|-------|-------|------|-------|
| **year**  |       |      |       |         | ... |       |       |      |       |
| **2011**  | nan   | nan  | nan   | 0.32    | ... | nan   | 0.15  | 0.16 | nan   |
| **2012**  | nan   | 0.08 | nan   | 0.33    | ... | nan   | 0.14  | 0.26 | nan   |
| **2013**  | nan   | 0.08 | nan   | 0.50    | ... | nan   | 0.23  | 0.15 | 0.50  |
| **2014**  | nan   | nan  | nan   | 0.36    | ... | nan   | 0.20  | 0.21 | nan   |
| **2015**  | nan   | nan  | nan   | 0.41    | ... | nan   | 0.09  | 0.16 | nan   |

数据集中有 9,025 个中性名字，但并非所有名字在性别方面的模糊程度都相同。如前所述，那些使用比例在男孩和女孩之间保持在 50-50 分割左右的名字，似乎是最中性的名字。理想情况下，我们构建一个中性名字的排名，代表每个名字距离这种 50-50 分割的接近程度。可以通过以下步骤构建这样的排名。首先，我们计算每个名字每年使用比例与 0.5 的绝对差的平均值。其次，我们按升序对所得的平均差异进行排序。最后，取这个排序列表的索引，我们就得到了一个根据名字在多长时间内保持中性而排名的列表。以下代码块实现了这个计算：

```
unisex_ranking = abs(d - 0.5).fillna(0.5).mean().sort_values().index
```

![](img/cae2854033051047b827a2ff337bc3c4_175_0.png)

图 4.9. 数据中八个最中性名字的可视化，显示了整个二十世纪男孩和女孩之间的使用比例。

请注意，在计算绝对差值后，剩余的 NaN 值被填充为 0.5。这些 NaN 值代表缺失数据，它们被处以最大绝对差值，即 0.5 的惩罚。剩下的就是创建我们的可视化图表。鉴于我们构建数据框 `d` 的方式，这可以通过首先索引出 *n* 个最中性的名字，然后调用 `DataFrame.plot()` 来实现（见图 4.9）：

```
# 创建一个图形和子图
fig, axes = plt.subplots(
    nrows=2, ncols=4, sharey=True, sharex=True, figsize=(12, 6))

# 将时间序列绘制到子图中
names = unisex_ranking[:8].tolist()
d[names].plot(
    subplots=True, color="C0", ax=axes, legend=False, title=names)

# 清理一些冗余的标签并调整间距
for ax in axes.flatten():
    ax.xaxis.label.set_visible(False)
    ax.axhline(0.5, ls='--', color="grey", lw=1)
fig.text(0.5, 0.04, "year", ha="center", va="center", fontsize="x-large")
fig.subplots_adjust(hspace=0.5)
```

有趣的是，观察到美国最中性的四个名字似乎是 Alva、Jessie、Marion 和 Tommie。当我们向下看列表时，比例曲线变得越来越嘈杂，曲线忽上忽下。我们可以通过计算比例的滚动平均值来使这些线条平滑一些。请看以下代码块及其在图 4.10 中的可视化：

![](img/cae2854033051047b827a2ff337bc3c4_176_0.png)

图 4.10. 数据中 $n$ 个最中性名字的可视化，显示了整个二十世纪男孩和女孩之间的使用比例。此可视化采用滚动平均来平滑曲线中的部分噪声。

```
# 创建一个图形和子图
fig, axes = plt.subplots(
    nrows=2, ncols=4, sharey=True, sharex=True, figsize=(12, 6))

# 将时间序列绘制到子图中
d[names].rolling(window=10).mean().plot(
    color='C0', subplots=True, ax=axes, legend=False, title=names)

# 清理一些冗余的标签并调整间距
for ax in axes.flatten():
    ax.xaxis.label.set_visible(False)
    ax.axhline(0.5, ls='--', color="grey", lw=1)
fig.text(0.5, 0.04, "year", ha="center", va="center", fontsize="x-large")
fig.subplots_adjust(hspace=0.5)
```

### 4.4 结论与进一步阅读

在前面的内容中，我们介绍了用于进行 Python 数据分析的 Pandas 库。基于一个关于美国命名实践的案例研究，我们展示了如何利用 Pandas 来操作和分析表格数据。此外，还演示了如何利用 Pandas 库的时间序列和绘图功能来有效地分析、可视化和报告历史数据中的长期历时性变化。高效地操作和分析表格数据是许多定量数据分析所需的技能，这种技能将在后面的章节中被广泛使用。不用说，本章对库的介绍只是触及了 Pandas 功能的皮毛。要更全面地入门，我们建议读者参考《Python for Data Analysis》（McKinney 2012b）和《Python Data Science Handbook》（Vanderplas 2016）这两本书。这些著作更详细地描述了 Pandas 使用的基础数据类型，并提供了更多涉及表格数据集的常见计算示例。

#### 练习

##### 简单

- 1. 以年份列作为索引，重新加载姓名数据集（data/names.csv）。总行数是多少？
- 2. 打印男孩名字的行数和女孩名字的行数。
- 3. `Series.value_counts()` 方法计算 Series 对象中唯一值的计数。使用此函数找出数据集中是男性名字还是女性名字更多。
- 4. 找出有多少个不同的女性名字的累计频率超过 100。

##### 中等

- 1. 在第 4.3.2 节中，我们分析了以字母 *n* 结尾的男孩名字中的偏差。对女孩名字重复该分析。你是否观察到了任何值得注意的趋势？
- 2. 一些名字使用了很长时间。在本练习中，我们研究哪些名字现在和过去都在使用。编写一个名为 `timespan()` 的函数，它接受一个 Series 对象作为参数，并返回 Series 最大值和最小值之差（即 `max(x) - min(x)`）。将此函数应用于数据集中的每个唯一名字，并打印出时间跨度最长的五个名字。（提示：使用 `groupby()`、`apply()` 和 `sort_values()`）。
- 3. 计算每年女性和男性名字的平均长度和最大长度（以字符为单位）。绘制你的结果并评论你的发现。

##### 挑战

- 1. 编写一个函数来计算字符串中的元音字符数量。哪些名字中有八个元音字符？（提示：结合使用你编写的函数和 `apply()` 方法）。为简单起见，你可以假设以下字符明确代表元音字符：{'e', 'i', 'a', 'o', 'u', 'y'}。
- 2. 计算整个数据集中男性名字和女性名字中元音字符的平均使用量。哪种性别与更高的平均元音使用量相关？你认为这种差异相当显著吗？试试看



在本书的第一部分“数据分析基础”中，我们已经涵盖了大量内容。引言章（第一章）围绕美国历史食谱的案例研究展开，旨在为全书奠定基础。该章以相对宏观的视角介绍了一些成熟的库，如NumPy和Pandas，旨在粗略勾勒Python及其生态系统在人文学科定量数据分析中的潜力。在第二章，我们退后一步，专注于Python作为数据整理的实用工具：我们讨论了多种成熟的文件格式，这些格式使Python能够与当今以数字化形式存在的丰富学术数据进行交互，例如本章核心探讨的各种莎士比亚文献。

随后，第三章聚焦于一个历史法国戏剧语料库，以及如何将这样一个语料库数值化表示为文档-词项矩阵的问题。几何学是本章的核心，它提供了一个直观的框架，将文本视为空间中的向量，并估计它们之间的距离，例如基于词汇使用情况的相似度。在第一部分的最后一章（第四章），我们详细介绍了专门服务于处理此类表格数据的学者的Pandas库。通过一个看似简单的历年人名数据集，展示了Pandas的例程如何协助学者进行高度复杂的历时分析。

本书的第二部分“高级数据分析”将建立在前面涵盖的主题之上。例如，读取和解析结构化数据将是每一章开头都会回归的主题。向量空间模型也是一个将不止一次被重新审视的表示策略；像NumPy和Pandas这样一些无处不在的库也是如此：这些库已经成为学术Python世界中的关键工具。第二部分的每一章都涵盖了人文学科定量研究中成熟应用的更高级入门介绍。我们从介绍一些统计学基础开始，这将立即为后续更高级的章节（包括关于概率论的第六章）奠定基础。接着，我们进入一章关于在Python中绘制地图和进行（历史）地理空间分析的内容。最后，我们以两个更具体但广为人知的应用结束：文体测量学（第八章），即对写作风格的定量研究（特别是在作者归属的背景下），以及主题建模（第九章），一种混合成员方法，能够对大量文档集合的语义进行建模。

## 5 统计学基础：谁读小说？

### 5.1 引言

本章描述常用汇总统计量的计算和使用。诸如均值、中位数和标准差之类的汇总统计量旨在捕捉一组数值的显著特征，或者更准确地说，捕捉生成观测值的潜在（或许是假设的）概率分布的特征。¹ 汇总统计量有点像文本的释义或摘要。对于诗歌，你几乎总是想要诗歌本身（类似于了解潜在的分布），而不是释义（即汇总统计量）。然而，如果一个文本，比如小说，极其冗长或出人意料地可预测，你可能会愿意接受一个释义。汇总统计量具有类似的功能：有时我们没有足够的时间或（计算机）内存来分析或存储所有来自感兴趣现象的观测值，我们只能退而求其次，采用摘要，*无奈之举*。在其他幸运的情况下，例如当我们处理的数据被认为来自正态分布时，汇总统计量可能几乎捕捉了我们关心的所有信息。汇总统计量，就像释义一样，在向可能没有时间或精力检查所有基础数据的广大受众传达分析结果时也很有用。

本章回顾如何使用汇总统计量来捕捉一组观测值的位置——通常是“典型”值——以及离散程度。同时还描述了如何使用汇总统计量来描述多变量观测值各组成部分之间的关联性。这些汇总统计量是在分析美国综合社会调查（GSS）问卷回复的背景下引入的。我们将特别关注关于文学阅读的问题回复。我们将探究具有某些人口统计特征（例如高于平均水平的收入或教育程度）的受访者是否更可能报告阅读过小说（在过去十二个月内）。在开始时，我们将给出汇总统计量的定义，然后回顾一些常见的具体例子。在介绍每种统计量时，我们将提供一个如何使用该统计量来分析GSS问卷回复的例子。最后，本章还介绍了一些常用的统计量来表征变量之间的关系。

在继续之前，有一个警告。以下对汇总统计量及其使用的回顾非常非正式。本章的目标是向读者介绍在人文学科数据分析中经常遇到的汇总统计量。其中一些统计量是本书后续章节将要讨论的应用的核心，例如关于文体测量学的章节（见第八章）。对该主题的深入处理，特别是关于汇总统计量与概率分布参数之间联系的讨论，可以在标准教科书中找到（例如，参见Casella和Berger（2001）的第六章）。

### 5.2 统计量

值得陈述统计量的正式定义。幸运的是，它将使我们可能不假思索使用的概念变得陌生化，比如样本均值和样本标准差。统计量是观测值集合 $x_1, x_2, \dots, x_n$ 的一个函数。（这样一个集合将简称为 $x_{1:n}$。）例如，一系列数值的总和就是一个统计量。用符号表示，这个统计量可以写作：

$$T(x_{1:n}) = \sum_{i=1}^{n} x_i \quad\quad (5.1)$$

给定一个数字列表 `x`，使用 `sum(x)` 可以很容易地用Python计算出这样的统计量。

一个序列的最大值是一个统计量。最小值同样也是。如果我们抛掷硬币100次并记录结果（即“正面”或“反面”），感兴趣的统计量可能包括“正面”出现的比例和“正面”出现的总次数。如果我们用整数1编码“正面”，用整数0编码“反面”，那么上面的统计量 $T(x_{1:n})$ 将记录硬币落在“正面”的总次数。

取决于你对生成感兴趣观测值的过程的信念，某些统计量可能比其他统计量更具信息性。如果你相信你的数据来自正态分布，那么一个序列的均值是一个重要的统计量；如果你相信你的数据来自均匀分布，那么一个序列的最大值则更有用。统计量仅仅是一系列观测值的函数。它的有用性在不同的应用中差异很大。²

汇总统计量和上述定义的统计量之间没有正式的区别。如果有人将统计量称为汇总统计量，

---
¹ 关于概率分布的简要介绍，请参见第六章。
² 对统计学和概率学有先前了解的人应该注意，这个定义有点非正式。如果观测值被理解为随机变量的实现值（通常如此），那么统计量本身就是一个随机量。例如，当人们谈论统计量的抽样分布时，他们使用的正是统计量的这个定义。



然而，统计量极有可能是一个广为人知、常用于衡量位置或离散程度的常见指标，例如均值或方差。

### 5.3 位置与离散程度的总结

在本节中，我们将回顾下文讨论的统计量的定义，这些统计量旨在捕捉位置和离散程度：均值、中位数、方差以及熵。不过，在描述这些统计量之前，让我们先介绍我们将要使用的数据。

#### 5.3.1 数据：美国的小说阅读情况

为了说明统计量的用途，我们将参考一个包含来自综合社会调查³（GSS）在1998年和2002年调查回应的数据集。具体来说，我们将重点关注关于文学阅读问题的回答。GSS是一项自1972年起在美国进行的全国性调查。（自1994年以来，GSS在偶数年进行。）1998年和2002年的GSS包含了与文化和艺术相关的问题。⁴ GSS特别有用，因为它易于获取——任何人都可以下载和分享数据——并且数据收集过程非常严谨——调查由训练有素的访员面对面进行。GSS也尽可能接近于美国住户的简单随机抽样（当前人口约3.2亿）。⁵ 鉴于美国的规模和人口，这项调查的存在本身就值得注意。像GSS提供的个体随机样本特别有用，因为利用它们很容易对更大分布的特征以及前述估计的变异性做出有根据的推测。⁶

在1998年和2002年，受访者被问及在过去十二个月里，他们是否“阅读过小说、短篇小说、诗歌或戏剧，而非工作或学校要求的”。回答被记录在`readfict`变量中。⁸ 由于这个问题是更大规模调查的一部分，我们拥有大量关于每位受访人口统计的额外信息。这些信息使我们能够描绘出那些可能自称阅读散文小说的人的生动画像。除了关于阅读活动和音乐会出席情况的问题回答外，我们还将查看样本中的以下命名变量：⁹

-   `age`：受访者的年龄
-   `sex`：受访者的性别（由调查工作人员记录）
-   `race`：受访者的种族（对问题“您认为自己属于哪个种族？”的逐字回答）
-   `reg16`：16岁时居住的地区（新英格兰¹⁰、中大西洋¹¹、太平洋¹²等）。图5.1中包含了一张显示九个地区（加上“外国”）的地图。
-   `degree`：获得的最高教育学位（无、高中、学士、研究生学位）
-   `realrinc`：受访者的收入（以不变美元计，基准年=1986）

图5.1. 美国人口普查局使用的地理区域。

> 旁注
> 在GSS的背景下，“种族”被定义为受访者对问题“您认为自己属于哪个种族？”的逐字回答。在其他情况下，该术语可能有不同的定义和用法。例如，在另一项重要的调查——美国人口普查中，许多人被问到类似的问题，该术语是根据一项1977年的法规来定义的，该法规涉及祖先来源（Council 2004）。加拿大（北美的另一个主要移民国家）的统计权威机构则完全不鼓励使用该术语。加拿大的政府统计工作使用诸如“可见少数族裔”和“族裔来源”之类的变量，每个都有其自身复杂且不断变化的定义（Government of Canada 1998, 2015）。

GSS调查结果以多种格式分发。在我们的情况下，GSS数据集存储在名为`GSS7214_R5.DTA`的文件中。该文件使用过时的Stata格式，Stata是一款专有的非免费统计软件包。幸运的是，Pandas库提供了一个函数`pandas.read_stata()`，可以读取使用此格式的文件。加载数据集后，我们将筛选数据，只包含感兴趣的变量和调查回答。在本章中，我们重点关注1998年、2000年和2002年的上述变量。

```python
# Dataset GSS7214_R5.DTA is stored in compressed form as GSS7214_R5.DTA.gz
import gzip
import pandas as pd

with gzip.open('data/GSS7214_R5.DTA.gz', 'rb') as infile:
    # we restrict this (very large) dataset to the variables of interest
    columns = [
        'id', 'year', 'age', 'sex', 'race', 'reg16', 'degree', 'realrinc',
        'readfict'
    ]
    df = pd.read_stata(infile, columns=columns)

# further limit dataset to the years we are interested in
df = df.loc[df['year'].isin({1998, 2000, 2002})]
```

大多数受访者都对所提问题给出了回答。然而，在某些情况下，受访者要么不知道问题的答案，要么拒绝提供答案。当受访者未提供问题答案时，GSS数据会将该值记录为缺失值。在DataFrame中，这样的值被记录为NaN（“非数字”，在其他地方也用作表示未定义的浮点值的标准值）。尽管处理缺失数据会增加分析的复杂性，但处理调查中此类数据的方法已经成熟（Hoff 2009, 115–123）。由于缺失数据模型超出了本书的范围，我们将简单地排除包含缺失值的记录。

由于最初讨论描述位置的汇总统计量时，聚焦于受访者年度收入（`realrinc`）的回答——这是一个有些人拒绝回答的问题——我们现在将使用以下代码排除该变量存在缺失值的记录：

```python
# limit dataset to exclude records from individuals who refused
# to report their income
df = df.loc[df['realrinc'].notnull()]
```

最后一步，我们需要调整美元的通货膨胀。受访者收入`realrinc`以1986年不变美元报告。<sup>13</sup> 以下代码行将1986年美元数量调整为2015年水平。这是一个重要的调整，因为自1986年以来，由于通货膨胀，美元的价值已大幅下降。通货膨胀是使用美国消费者价格指数<sup>14</sup>计算的，该指数通过记录购买一个典型的、经常且广泛消费的“市场篮子”商品需要多少美元，来估算给定年份一美元的价值。使用美国CPI，我们可以说，例如，1986年一个典型家庭价值100美元的食品杂货，相当于2015年的215美元。

```python
# inflation measured via US Consumer Price Index (CPI), source:
# http://www.dlt.ri.gov/lmi/pdf/cpi.pdf
cpi2015_vs_1986 = 236.7 / 109.6
assert df['realrinc'].astype(float).median() < 24000  # reality check
df['realrinc2015'] = cpi2015_vs_1986 * df['realrinc'].astype(float)
```

经过此预处理后，我们可以制作一个显示按自报种族分组（由GSS编码为“white”、“black”或“other”，见图5.2）的年度家庭收入直方图：

```python
import matplotlib.pyplot as plt
df.groupby('race')['realrinc2015'].plot(kind='hist', bins=30)
plt.xlabel('Income')
plt.legend()
```

对偏态数据或像收入这样通常以乘法形式讨论的数据取对数是一种常见做法（例如，在北美和欧洲，谈论加薪时，使用百分比比绝对数字更常见）。将数据转换为对数尺度的好处是，数值上较大的差异会被映射到更窄的范围。我们将在此遵循这一惯例。以下代码行创建了一个新变量`realrinc2015_log10`，并使用该变量生成了一个新图。在图5.3的新图中，更容易目视估计每个群体的典型年家庭收入。例如，我们可以看到与受访者的典型收入相关联的是那些

> <sup>13</sup>Hout (2004) 提供了关于解释GSS中收入相关变量的有用指南。
> <sup>14</sup>https://en.wikipedia.org/wiki/United_States_Consumer_Price_Index.

³http://gss.norc.org/.
⁴综合社会调查的官方网站是http://gss.norc.org/，本章使用的数据是“GSS 1972-2014 Cross-Sectional Cumulative Data (Release 5, March 24, 2016)”，于2016年5月5日从http://gss.norc.org/get-the-data/stata下载。虽然本章只使用了1998年至2002年之间的数据，但累积数据集包含有用的变量，如受访者以不变美元计的收入（realinc），这些变量并未包含在单年份数据集中。
⁵简单随机抽样是通过从总体中重复选择个体来构建的，选择任何特定个体的机会等于选择任何其他个体的机会。
⁶例如，给定一个来自正分布的随机样本，可以同时估计均值和该估计本身的变异性（均值的标准误）。
⁷https://gssdataexplorer.norc.org/variables/2129/vshow.
⁸受访者还被问及是否去看过“古典音乐或歌剧表演，不包括学校演出”。对此问题的回答记录在`gomusic`变量中（见https://gssdataexplorer.norc.org/variables/1412/vshow）。
⁹GSS包含许多其他可能构成有趣分析部分的变量。例如，变量`educ`记录完成的最高教育年限，`res16`记录受访者16岁时居住地的类型（例如，农村、郊区、城市等）。
¹⁰https://en.wikipedia.org/wiki/New_England.
¹¹https://en.wikipedia.org/wiki/Mid-Atlantic_states.
¹²https://en.wikipedia.org/wiki/Pacific_States.



### 5.4 位置

在1998年至2002年间进行的调查中，有5,447名受访者向调查员报告了他们的年收入。图5.2中的直方图显示了他们的回答。在本节中，我们将探讨如何总结样本集合（如报告的家庭收入样本）中观测值的常用策略。当我们有太多观测值无法可视化，或者需要在不传递数据集或不使用直方图等可视化辅助工具的情况下向他人描述数据集时，这些策略尤其有用。当然，直接将整个数据集交给感兴趣的方往往是最有效的：数据集的最佳“摘要”就是数据集本身。

图5.2显示了以2015年不变美元计价的年度家庭收入。自认为“白人”的受访者比例高于与自认为非“白人”受访者相关的典型收入。

```python
import numpy as np
df['realrinc2015_log10'] = np.log10(df['realrinc2015'])
df.groupby('race')['realrinc2015_log10'].plot(kind='hist', bins=30)
plt.xlabel(r'$\log10(\mathrm{Income})$')
plt.legend()
```

报告的家庭收入存在极大的多样性。如果我们想要总结观察到的特征，有几种选择。我们可以报告最大值与最小值的比率，因为这是二十一世纪当前十年新闻中常见的一种摘要：人们经常听到公司收入最高员工与收入最低员工的比率。在这种情况下，可以使用与序列（`pandas.Series`的实例）关联的`max()`和`min()`方法来计算该比率。使用这些方法与对底层序列使用`numpy.min()`或`numpy.max()`效果相同。

```python
print(df['realinc2015'].max() / df['realinc2015'].min())
```

749.1342599999999

这表明我们样本中最富有的个人收入比最贫穷的个人高约750倍。这种比率有一个缺点：它对最大值和最小值之间的值描述甚少。如果我们对例如收入超过或低于30,000美元的受访者数量感兴趣，这个比率并不是一个直接有用的摘要。为了解决这个问题，让我们考虑更熟悉的摘要统计量。最初，我们将重点介绍两种旨在捕捉样本“典型”值的摘要统计量。此类统计量被描述为测量分布的*位置*。（提醒术语：*样本*总是来自某个底层分布的样本。）

第一种统计量是平均值或*算术平均数*。算术平均数是观测值之和除以值的数量。虽然还有其他“平均数”在流通（例如，几何平均数、调和平均数），但在人文和社会科学的数据分析中，算术平均数是使用最频繁的。*n*个值 $(x_1, x_2, \dots, x_n)$ 的平均数通常写作 $\bar{x}$，定义为：

$$
\bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i. \quad \quad (5.2)
$$

在Python中，可以用多种方式计算平均数：`pandas.Series`的方法`mean()`、`numpy.ndarray`的方法`mean()`、函数`statistics.mean()`和函数`numpy.mean()`。以下代码演示了如何计算我们的`realrinc2015`观测值的平均数：

```python
print(df['realrinc2015'].mean())
```

51296.749024906276

第二种广泛使用的摘要统计量是中位数。样本或分布的中位数值是中间值：一个将样本分成两半的值。也就是说，如果我们将样本中的值从小到大排序，中位数值就是中间的那个值。如果样本中的值个数为偶数，则中位数是两个中间值的算术平均数。以下是计算中位数的方法：

```python
print(df['realrinc2015'].median())
```

37160.92814781022

这两种位置度量——平均数和中位数——通常并不相同。在本例中，它们相差相当可观，超过14,000美元。这不是一个小数目；根据综合社会调查（GSS），14,000美元超过了美国个人典型年收入的三分之一。

例如，考虑1998年、2000年和2002年拥有学士学位受访者的家庭收入平均数和中位数。由于我们的家庭收入数据是以不变美元计价的，并且调查之间的时间间隔很短，我们可以将这些子样本大致视为来自同一底层分布的简单随机样本（不同规模）。¹⁵ 也就是说，我们应该预期，在调整通货膨胀后，与拥有学士学位的受访者相关的收入分布大致相同；在这种情况下，变异是由于抽样过程造成的，而不是收入分布有意义的变化。

¹⁵ 虽然美国在2001年3月至2001年11月期间经历了衰退，但时间很短。当然，将2006年、2008年和2010年的样本视为大致来自同一时期是不合适的，因为存在2007–2008年的金融危机。

```python
df_bachelor = df[df['degree'] == 'bachelor']
# observed=True指示pandas忽略没有观测值的类别
df_bachelor.groupby(['year', 'degree'], observed=True)['realrinc2015'].agg(
    ['size', 'mean', 'median'])
```

| year | degree   | size |     mean |   median |
| :--- | :------- | :--- | :------- | :------- |
| 1998 | bachelor |  363 | 63,805.51 | 48,359.36 |
| 2000 | bachelor |  344 | 58,819.41 | 46,674.82 |
| 2002 | bachelor |  307 | 85,469.23 | 50,673.99 |

我们可以观察到，在这个样本中，平均数高于中位数，且变异性也更大。这让我们体验到这两种统计量作为摘要的不同之处。回顾我们开始时的类比：如果摘要统计量类似于散文或诗歌的转述，那么平均数和中位数就类似于不同的转述策略。

考虑到这些信息，我们完全有理由问，为什么平均数作为一种数据摘要策略如此熟悉，实际上，甚至比中位数等其他摘要统计量更熟悉。平均数的一个优点是，如果你试图选择一个数字，使其最接近从样本中随机选择的值（并且当距离与数字和随机选择值之间距离的平方成比例时会被惩罚），那么这个数字就是唯一的“正确”猜测。中位数则没有这个特定的属性。

如果考虑我们的数据有一个或多个错误值时会发生什么，中位数和平均数之间的鲜明对比就显而易见了。让我们假设有人在将调查员的数据输入计算机时，不小心在其中一个受访者的收入上多加了一个“0”。（这种特定错误非常常见，以至于有一个绰号：它被称为“胖手指”错误。）也就是说，输入的数字是1,436,180美元，而不是143,618美元。这个小错误对平均数有严重影响：

```python
realrinc2015_corrupted = [
    11159, 13392, 31620, 40919, 53856, 60809, 118484, 1436180
]
print(np.mean(realrinc2015_corrupted))
```

220802.375

相比之下，中位数没有改变：

```python
print(np.median(realrinc2015_corrupted))
```

47387.5

由于中位数对极端值不那么敏感，它通常被称为“稳健”统计量。

中位数的另一个优点是，它通常是数据集中实际出现的值。例如，在报告受访者报告的中位数收入时，通常至少有一个家庭的收入等于中位数收入。就收入而言，*这个特定家庭*就是典型家庭。从这个意义上说，有一个被识别的家庭获得典型收入或具有典型规模。相比之下，通常没有家庭与平均值相关联。一个家庭的平均子女数可能是1.5或2.3，这不对应于任何观察到的家庭规模。

如果转换为合适的数值表示，分类数据也可以使用平均数来描述。考虑`readfict`问题的非数字回答。回想一下，`readfict`问题询问受访者在过去十二个月内是否阅读过任何非工作或学校要求的小说、短篇故事、诗歌或戏剧。这个问题的回答是“是”或“否”。如果我们用数字重新编码回答，将“否”替换为0，将“是”替换为1，那么没有什么能阻止我们计算这些值的平均数或中位数。

```python
readfict_sample = df.loc[df['readfict'].notnull()].sample(8)['readfict']
readfict_sample = readfict_sample.replace(['no', 'yes'], [0, 1])
readfict_sample
```

```
37731    0
42612    1
37158    1
35957    1
41602    1
42544    1
35858    0
36985    1
```

```python
print("Mean:", readfict_sample.mean())
print("Median:", readfict_sample.median())
```

```
Mean: 0.75
Median: 1.0
```

### 5.5 离散程度

正如平均数或中位数可以描述一系列数字中的“典型值”一样，也存在许多方法来描述一系列数字中值的多样性。本节回顾了人文和社会科学定量工作中经常使用的描述。

```python
import matplotlib.pyplot as plt
df['realrinc2015'].plot(kind='hist', bins=30)
```

图5.4显示了所有受访者的报告家庭收入。平均收入约为51,000美元。报告的收入差异很大。将图5.4与图5.5中一组虚构的模拟收入直方图进行对比：



## 5.5 离散度的变化

可视化的两个系列看起来可能不同，但它们也有相似之处。例如，它们各自具有相同的观测数量（$n = 5447$）和共同的均值。但这些观测值显然来自不同的分布。图表清楚地表明，一个系列比另一个更集中。量化这种印象的一种方法是报告每个系列的*范围*。范围是系列中的最大值减去最小值。

```python
# simulate incomes from a gamma distribution with identical mean
alpha = 5
sim = np.random.gamma(
    alpha, df['realrinc2015'].mean() / alpha, size=df.shape[0])
sim = pd.Series(sim, name='realrinc2015_simulated')
sim.plot(kind='hist', bins=30)
```

```python
# Name this function `range_` to avoid colliding with the built-in
# function `range`.
def range_(series):
    """Difference between the maximum value and minimum value."""
    return series.max() - series.min()

print(f"Observed range: {range_(df['realrinc2015']):,.0f}\n"
      f"Simulated range: {range_(sim):,.0f}")
```

Observed range: 505,479
Simulated range: 203,543

虚构收入的范围远小于观测到的受访者收入的范围。另一个熟悉的衡量数值集合离散度的方法是样本*方差*及其平方根——样本*标准差*。Pandas Series 都提供了这两种计算方法：

```python
print(f"Observed variance: {df['realrinc2015'].var():.2f}\n"
      f"Simulated variance: {sim.var():.2f}")
```

Observed variance: 4619178856.92
Simulated variance: 536836056.00

```python
print(f"Observed std: {df['realrinc2015'].std():.2f}\n"
      f"Simulated std: {sim.std():.2f}")
```

Observed std: 67964.54
Simulated std: 23169.72

样本方差大致定义为与均值偏差的平方的均值。用符号表示为：

![](img/cae2854033051047b827a2ff337bc3c4_195_0.png)

分母使用 $n-1$（而不是 $n$）可以得出对底层分布方差更可靠的估计。^[这种估计更可靠，指的是在底层分布具有定义方差的情况下，随着样本数量的增加，它会更接近底层分布的方差。] 当处理大量观测值时，$\frac{1}{n-1}$ 和 $\frac{1}{n}$ 之间的差异可以忽略不计。DataFrame 和 Series 的 `std()` 方法使用这个定义，Python 的 `statistics.stdev()` 也是如此。不幸的是，给定相同的函数名，`numpy.std()` 使用不同的定义，必须通过附加参数 `ddof=1` 指示其使用校正后的估计值。下面的代码块展示了可用的各种 `std` 函数及其结果。

```python
# The many standard deviation functions in Python:
import statistics

print(f"statistics.stdev: {statistics.stdev(sim):.1f}\n"
      f"      sim.std: {sim.std():.1f}\n"
      f"      np.std: {np.std(sim):.1f}\n"
      f"  np.std(ddof=1): {np.std(sim, ddof=1):.1f}")
```

statistics.stdev: 23169.7
      sim.std: 23169.7
      np.std: 23167.6
  np.std(ddof=1): 23169.7

其他常见的离散度度量包括平均绝对偏差（围绕均值）和四分位距（IQR）。平均绝对偏差用符号定义为 $\frac{1}{n} \sum_{i=1}^{n} |x_i - \bar{x}|$。在 Python 中，我们可以使用 Series 和 DataFrame 类相关的 `mad()` 方法来计算平均绝对偏差。在这种情况下，我们可以这样写：`df['realinc'].mad()`。四分位距是上四分位数和下四分位数之间的差值（即四分位距或 IQR）。从箱线图可视化中可能熟悉 IQR。箱线图使用 IQR 来限定矩形（即“箱子”）的范围。在我们的系列中，第 25 百分位数是 $20,000，第 75 百分位数是 $61,000。图 5.6 中所示箱线图中的箱子宽度等于 IQR。

根据上下文，一种离散度度量可能比另一种更合适。虽然范围因其简单性而具有吸引力，但如果您感兴趣的值可能被建模为来自具有重尾或长尾的分布，那么范围可能对样本大小敏感。

掌握了多种离散度度量方法，我们就可以探究 GSS 数据，并询问我们是否看到了预期的收入模式。大学毕业生的收入是否比最高学历为高中文凭的受访者更具变异性？一个与对该问题肯定回答一致的证据是：拥有学士学位的受访者的收入平均绝对偏差大于只有高中文凭的受访者：

![](img/cae2854033051047b827a2ff337bc3c4_197_0.png)

```python
df.groupby('degree')['realrinc2015'].mad().round()
```

degree
lt high school  19,551.00
high school     23,568.00
junior college  33,776.00
bachelor        45,055.00
graduate        77,014.00

鉴于我们开始本章时的问题，我们也可以调查阅读小说是否与受访者收入的变异性有关联。为简单起见，我们将自己限制在拥有学士或研究生学位的受访者：

```python
df_bachelor_or_more = df[df['degree'].isin(['bachelor', 'graduate'])]
df_bachelor_or_more.groupby(['degree', 'readfict'],
                           observed=True)['realrinc2015'].mad().round()
```

degree     readfict
bachelor   yes      48,908.00
           no      119,523.00
graduate   yes      82,613.00
           no      133,028.00

更大的变异性主要是由于未报告阅读小说的受访者往往赚得更多这一事实驱动的。查看这些子组的均值提供了额外的背景：

```python
df_bachelor_or_more.groupby(['degree', 'readfict'],
                           observed=True)['realrinc2015'].mean().round()
```

degree | readfict | 
--- | --- | 
bachelor | yes | 71,251.00
| no | 139,918.00
graduate | yes | 113,125.00
| no | 153,961.00

可以想象各种叙述或生成模型可能解释这种差异。验证其中任何一种叙述可能都需要比 GSS 提供的更详细的个人信息。

谁阅读（或写作）散文小说的问题已被无数研究者探讨过。著名研究包括 Hoggart (1957)、R. Williams (1961)、Radway (1991) 和 Radway (1999)。Felski (2008) 和 Collins (2010) 是近期工作的例子。在调查进行期间，关于出版业有用的通用背景可在 Thompson (2012) 中找到。

#### 5.5.1 分类值的变化

我们经常想要度量数据集中发现的分类值的多样性。考虑以下三个假想的人群，他们以与 GSS 相同的形式报告自己的教育背景。有三组人，每组有八名受访者。

```python
group1 = [
    'high school', 'high school', 'high school', 'high school',
    'high school', 'high school', 'bachelor', 'bachelor'
]
group2 = [
    'lt high school', 'lt high school', 'lt high school', 'lt high school',
    'high school', 'junior college', 'bachelor', 'graduate'
]
group3 = [
    'lt high school', 'lt high school', 'high school', 'high school',
    'junior college', 'junior college', 'bachelor', 'graduate'
]
```

```python
# calculate the number of unique values in each group
print([len(set(group)) for group in [group1, group2, group3]])
# calculate the ratio of observed categories to total observations
print([len(set(group)) / len(group) for group in [group1, group2, group3]])
```

[2, 5, 5]
[0.25, 0.625, 0.625]

多样性最少的响应组是组 1。组 1 中只有两个不同的值（“类型”），而组 2 和组 3 中有五个不同的值。



#### 5.5 度量多样性

表5.1
显示美国特定地区拥有指定学位类型的受访者比例。表中展示了三个地区的数据：东南中部、新英格兰和太平洋地区。

| 地区 | 学位 | 比例 |
| :--- | :--- | :--- |
| 新英格兰 | 高中 | 0.50 |
| | 学士 | 0.30 |
| | 研究生 | 0.10 |
| | 初级学院 | 0.10 |
| | 低于高中 | 0.10 |
| 东南中部 | 高中 | 0.60 |
| | 低于高中 | 0.10 |
| | 学士 | 0.10 |
| | 初级学院 | 0.10 |
| | 研究生 | 0.10 |
| 太平洋 | 高中 | 0.50 |
| | 学士 | 0.20 |
| | 初级学院 | 0.10 |
| | 研究生 | 0.10 |
| | 低于高中 | 0.10 |

计算不同值的数量（或比例）是度量小规模分类数据样本多样性的一种简单方法。但计算不同值的数量仅适用于（相对于类别数量而言）规模较小且大小相同的样本。例如，计算美国各地区报告的不同学位数量将不起作用，因为所有可能的值至少出现一次（即每个地区都有五个不同的学位）。然而，我们知道某些地区的学位类型变异性更大，如表5.1所示。为简化问题，表5.1仅展示了三个地区：东南中部、新英格兰和太平洋地区。

我们仍然希望能够概括观察到的类别的变异性，即使在观察到的不同类别数量相同的情况下也是如此。回到我们的三组人群，我们可以看到第2组和第3组拥有相同数量的不同类别。然而，第3组比第2组更多样化；第2组的成员中，“高中”、“初级学院”、“学士”和“研究生”类别各有一个。如果我们查看按组划分的学位计数表（表5.2），这一点就很容易看出来。

#### 表5.2 按组划分的学位计数。

| 组 | 学位 | 计数 |
| :--- | :--- | :--- |
| 第1组 | 高中 | 6 |
| | 学士 | 2 |
| | 低于高中 | 4 |
| | 高中 | 1 |
| 第2组 | 初级学院 | 1 |
| | 学士 | 1 |
| | 研究生 | 1 |
| | 低于高中 | 2 |
| | 高中 | 2 |
| 第3组 | 初级学院 | 2 |
| | 学士 | 1 |
| | 研究生 | 1 |

幸运的是，信息论中有一种度量方法，可以将对分类值多样性的判断提炼为一个单一的数字。这种度量称为*熵*（更准确地说，*香农熵*）。[^17] 理解这种度量方法工作原理的一种方式是考虑这样一个任务：仅使用具有“是”或“否”回答的问题来识别调查受访者属于哪个类别。例如，假设你感兴趣的量化多样性的类别是最高教育程度，并且随机选择了一位来自第2组的受访者。现在考虑以下问题：为了确定其教育背景，我们*平均*需要向这位受访者询问的*最少*问题数量是多少？第2组有如上所示的自报最高学位受访者。一半的受访者的教育背景是`低于高中`，因此一半的时间我们只需要问一个问题，“你高中毕业了吗？”，因为答案会是“否”。另一半的时间我们需要问更多问题。无论我们如何排列问题顺序，有时我们都需要问三个问题才能确定受访者的类别。我们需要问的问题数量是该群体异质性的一种度量。异质性越强，我们需要问的“是或否”问题就越多。异质性越弱，我们需要问的问题就越少。在极端情况下，当所有受访者都属于同一类别时，我们需要问零个问题，因为我们知道随机选择的受访者属于哪个类别。

[^17]: 辛普森指数和赫芬达尔-赫希曼指数是其他常见的多样性度量指标。这些指标本质上捕捉了与香农熵相同的信息。

如果每个类别的成员频率相等，那么我们需要问的“是或否”问题的平均数量就等于（香农）熵。虽然当类别成员频率不等时，这个类比就不完全成立了，但上述描述仍然是该概念的一个有用概括。而且这个类比之所以失效，是有充分理由的：虽然很明显，对于两个类别，必须至少问一个问题才能弄清楚受访者属于哪个类别，但我们仍然认为区分以下情况很重要——事实上熵正是这样做的——即90%的受访者属于两个类别之一的情况，与50%的受访者属于两个类别之一的情况之间的区别。¹⁸

虽然熵通常用于描述概率分布，但这种度量也用于描述样本。对于样本，我们将观察到的频率分布视为对感兴趣类别分布的估计。如果我们有$K$个感兴趣的类别，并且$p_k$是抽取类型$k$实例的经验概率，那么该分布的熵（通常记为$H$）为：

$$H = -\sum_{k=1}^{K} p_k \log(p_k). \tag{5.4}$$

熵的测量单位取决于所使用的对数的底数。计算熵时使用的底数可以是2或$e$，导致测量单位分别为“比特”或“纳特”。¹⁹ 可以在Python中使用函数`scipy.stats.entropy()`计算熵，该函数接受有限概率分布或未归一化的类别计数向量。`scipy.stats.entropy()`接受类别计数序列这一点在此案例中特别有用，因为我们正是用这样的序列来描述我们的学位多样性。

以下代码块说明了熵与我们之前提到的模拟受访者群体（group1, group2, group3）多样性的预期相符。（请注意，`scipy.stats.entropy()`默认以纳特为单位度量熵。）

```python
import collections
import scipy.stats

# Calculate the entropy of the empirical distribution over degree
# types for each group
for n, group in enumerate([group1, group2, group3], 1):
    degree_counts = list(collections.Counter(group).values())
    H = scipy.stats.entropy(degree_counts)
    print(f'Group {n} entropy: {H:.1f}')
```

```
Group 1 entropy: 0.6
Group 2 entropy: 1.4
Group 3 entropy: 1.6
```

正如我们所看到的，第1组多样性最低，第3组多样性最高。第2组的多样性介于第1组和第3组之间。这正是我们所预期的。

现在我们有了度量观察到的类型变异性的策略，剩下的就是将其应用于感兴趣的数据。以下代码块说明了使用熵来比较美国不同地区受访者对学位问题回答的变异性：

```python
df.groupby('reg16')['degree'].apply(
    lambda x: scipy.stats.entropy(x.value_counts()))
```

```
reg16
foreign              1.51
new england          1.35
middle atlantic      1.32
e. nor. central      1.25
w. nor. central      1.21
south atlantic       1.26
e. sou. central      1.20
w. sou. central      1.29
mountain             1.21
pacific              1.28
```

查看熵值，我们可以看到来自新英格兰各州的受访者报告的教育背景多样性高于其他州的受访者。这里的熵给我们提供了与不同值比例相似的信息，但这种度量方法既更好地符合我们对多样性的直觉，又能在更广泛的场景中使用。

¹⁸ 对于初次接触熵的读者，Frigg和Werndl（2011）提供了有用的介绍。

¹⁹ 在计算熵时，$0 \cdot \log(0)$ 等于零。这可能会引起一些困惑，因为在其他情况下$\log(0)$是无定义的。例如，在Python中，`0 * math.log(0)`会引发`ValueError`。支持$0 \cdot \log(0) = 0$的论点基于对该表达式极限的考察，即$\lim_{x \searrow 0} x \cdot \log(x)$。

### 5.6 度量关联性

#### 5.6.1 度量数字之间的关联性

在分析数据时，我们常常希望描述两个变量之间的关联性。回到本章开始时提出的问题——报告具有某些特征的受访者是否更有可能阅读小说——我们可能怀疑，知道某个地区拥有高于平均水平的高级学位人群比例，能“告诉我们一些信息”，回答关于该地区阅读过小说的人口比例是否也高于平均水平的问题。非正式地说，我们怀疑较高教育水平与较高的小说阅读率相关。在本节中，我们将探讨关联性概念的两种形式化方法：相关系数和秩相关系数。



在本节中，我们试图避免使用暗示任何两个变量之间存在因果关系的语言。我们不打算在本章中讨论因果关系这一主题。两个变量可能因为多种原因而相互关联。变量也可能因偶然性而产生关联。

数据中可见的一个关联是，年长个体往往拥有更高的收入。为了更深入地探讨这种关系，我们将首先把GSS样本限定为一个相对同质的群体：年龄在23至30岁之间且拥有学士学位的受访者。为了进一步将样本限定为可能全职就业的个体，我们还将排除任何年收入低于10,000美元的受访者。下面的第一段代码用于组装子样本。第二段代码创建散点图，使我们能够查看子样本中年龄与收入之间的关系。

```
df_subset_columns = ['age', 'realrinc2015_log10', 'reg16', 'degree']
min_income = 10_000
df_subset_index_mask = ((df['age'] >= 23) & (df['age'] <= 30) &
                        (df['degree'] == 'bachelor') &
                        (df['realrinc2015'] > min_income))
df_subset = df.loc[df_subset_index_mask, df_subset_columns]
# discard rows with NaN values
df_subset = df_subset[df_subset.notnull().all(axis=1)]
# age is an integer, not a float
df_subset['age'] = df_subset['age'].astype(int)
```

在上面的代码块中，我们也移除了学位或年龄存在NA值（无响应、“我不知道”响应等）的受访者。由于不再需要担心任何NaN值，我们可以将年龄转换为整数序列（而非浮点值）。

```
# Small amount of noise ("jitter") to respondents' ages makes
# discrete points easier to see
_jitter = np.random.normal(scale=0.1, size=len(df_subset))
df_subset['age_jitter'] = df_subset['age'].astype(float) + _jitter
ax = df_subset.plot(
    x='age_jitter', y='realrinc2015_log10', kind='scatter', alpha=0.4)
ax.set(ylabel="Respondent's income (log10)", xlabel="Age")
```

拥有学士学位的受访者的收入往往随年龄增长而增加。23岁学士学位持有者的中位数收入约为25,000美元（$10^{4.4}$），而30岁学士学位持有者的中位数收入约为48,000美元（$10^{4.7}$）。观察23至30岁受访者的收入，中位数收入似乎每年增长约8%。使用$\log_{10}$尺度，我们这样表达：对数收入每年增长0.035（$10^{0.035} - 1 \approx 8\%$）。这种关于收入与年龄（23至30岁之间）关系的描述足够简单，可以用一个将对数收入与年龄关联起来的方程来捕捉：log income ≈ 0.035 × age + 3.67。这个方程方便地提供了一个估算受访者对数收入的程序：将其年龄乘以0.035，然后加上3.67。

这个方程也描述了一条直线。下面的代码块将这条线叠加到第一个散点图上（见图5.8）：

```
ax = df_subset.plot(
    x='age_jitter', y='realrinc2015_log10', kind='scatter', alpha=0.4)
slope, intercept = 0.035, 3.67
xs = np.linspace(23 - 0.2, 30 + 0.2)
label = f'y = {slope:.3f}x + {intercept:.2f}'
ax.plot(xs, slope * xs + intercept, label=label)
ax.set(ylabel="Respondent's income (log10)", xlabel="Age")
ax.legend()
```

描述对数收入与年龄之间的关系还有其他不那么简洁的方法。例如，图5.9中的*曲线*似乎确实更好地概括了对数收入与年龄之间的关联。特别是，该曲线似乎捕捉到了数据中可见的一个关联特征：年龄与收入之间的关联随时间减弱。曲线可以捕捉到这个概念，而直线则不能。

# Spearman等级相关系数与Kendall等级相关系数

有两种常用的汇总统计量，可以简单地表达一个变量随另一个变量增加（或减少）而可靠增加（或减少）的程度：Spearman等级相关系数（通常用ρ表示）和Kendall等级相关系数（用τ表示）。正如它们的全名所示，这些统计量测量的是相似的东西。这两种度量都将两个变量之间的关联提炼为介于-1和1之间的一个数字，其中正值表示正单调关联，负值表示负单调关联。DataFrame类提供了一个方法`DataFrame.corr()`，可以计算各种相关系数，包括ρ和τ。如下方代码所示，描述年龄与对数收入相关性的τ值为正，正如我们所预期的。

```
df_subset[['age', 'realrinc2015_log10']].corr('kendall')
```

| | age | realrinc2015_log10 |
|---|---|---|
| age | 1.00 | 0.20 |
| realrinc2015_log10 | 0.20 | 1.00 |

两个变量之间还有无数其他可以用数学函数很好近似的关系类型。线性关系和二次关系（如前两幅图所示）只是众多关系中的两种。例如，许多涉及人类的现场协作工作（比如，在餐厅厨房准备食物）的生产力，随着参与者超过一人后会迅速增加（可能归因于分工和专业化），但随着更多参与者的到来，会出现收益递减。并且在某些时候，增加更多人手往往会损害协作质量。（习语“厨师太多煮坏汤”常用来描述这种情况。）参与者数量与协作质量之间的这种关系，用线性函数或二次函数来近似效果很差。更好的近似是参与者数量的曲线函数。在这种情况下，增加额外的工人会提高协作的生产力，但最终增加更多人手会开始损害生产力——不过其损害程度并不完全等同于最初增加几位工人时的帮助程度。如果你相信两个变量之间存在这样的关系，像Spearman的ρ和Kendall的τ这样的汇总统计量不太可能捕捉到你所观察到的关系。在这种情况下，你很可能需要明确地对（非线性）关系进行建模。

#### 5.6.2 衡量分类变量间的关联

在历史研究中，分类数据无处不在。因为分类数据通常不与任何类型的排序相关联，所以我们不能使用单调关联的定量度量。（太平洋州，如俄勒冈州，并不比新英格兰州大或小。）因此，为了描述分类值变量之间的关系，我们需要寻找新的统计量。

在我们的数据集中，有几个特征既非数值型也非有序型，例如关于受访者在美国哪个地区长大的信息（reg16）。变量readfict也是一个分类变量。很容易想象，我们可能想要讨论个人成长的地区与其对其他问题的回答之间的关联，然而我们不能使用上一节描述的统计量，因为这些类别缺乏任何广泛认同的排序。例如，性别或受访者16岁时居住的地区没有排序意义，因此我们无法计算Kendall的τ这样的相关系数。

传统上，研究两个分类值变量之间可能存在的关联的起点是一个表格（*列联表*或*交叉表*），记录响应的频率分布。Pandas库中的crosstab()函数将生成这些表格。以下列联表显示了关于小说阅读（readfict）问题和关于16岁居住地区（reg16）问题的所有响应：

```
df_subset = df.loc[df['readfict'].notnull(), ['reg16', 'readfict']]
pd.crosstab(df_subset['reg16'], df_subset['readfict'], margins=True)
```

| | readfict | | |
|---|---|---|---|
| reg16 | yes | no | All |
| foreign | 67 | 33 | 270 |
| new england | 73 | 26 | 190 |
| middle atlantic | 198 | 72 | 276 |
| e. nor. central | 247 | 87 | 334 |
| w. nor. central | 109 | 28 | 137 |
| south atlantic | 178 | 98 | 99 |
| e. sou. central | 90 | 45 | 135 |
| w. sou. central | 123 | 53 | 100 |
| mountain | 66 | 31 | 97 |
| pacific | 154 | 36 | 176 |
| All | 1305 | 509 | 1814 |

涉及取值可能性较少的分类变量的列联表（如上所示）可以方便地通过堆叠条形图或分段条形图进行可视化。（自我报告的）小说读者在美国各地区的相对密度在图5.10的可视化中更容易理解，该图是通过使用pandas.crosstab()函数创建的DataFrame的plot.bar(stacked=True)方法生成的：

```
pd.crosstab(df_subset['reg16'],
            df_subset['readfict']).plot.barh(stacked=True)
# The pandas.crosstab call above accomplishes the same thing as the call:
# df_subset.groupby('reg16')['readfict'].value_counts().unstack()
```



![](img/cae2854033051047b827a2ff337bc3c4_208_0.png)

图 5.10. 堆叠条形图，展示了美国各地区虚构文学读者的相对密度。

虽然表格中的数据有明确的解读方式，但从中提取有用信息仍然比较困难。如果类别更多，难度还会更大。我们从这个数据中理所当然地期望回答的一个问题是关于（自称）虚构文学读者的地理分布：美国某些地区是否倾向于拥有更高密度的虚构文学读者？如果确实如此，这将为文学阅读在空间上存在差异的观点提供支持，并值得我们关注特定读者群体中文学消费的方式。（这一建议在 Radway (1991; 1999, 4) 中有讨论。）那么，认为像俄勒冈这样的太平洋沿岸州比像新泽西这样的东北部州拥有更高密度的虚构文学读者，这合理吗？堆叠条形图确实让我们看到了一些情况，但我们仍然很难根据报告的虚构文学阅读*密度*对所有地区进行排序。

我们可以通过暂时忽略响应的全局分布，转而单独关注每个地区回答“是”或“否”的响应*比例*来回答这个问题。给定交叉表，计算一个区域内的响应比例，只需要除以相关轴（这里是行）的计数总和。为了进一步辅助我们的工作，我们还将按照“是”回答的比例对表格进行排序。`pandas.crosstab()` 的相关参数是 `normalize`，我们需要将其设置为 `index` 以对行进行归一化。

```python
pd.crosstab(
    df_subset['reg16'], df_subset['readfict'],
    normalize='index').sort_values(
        by='yes', ascending=False)
```

| readfict | yes | no |
| :--- | :--- | :--- |
| **reg16** | | |
| pacific | 0.81 | 0.19 |
| w. nor. central | 0.80 | 0.20 |
| e. nor. central | 0.74 | 0.26 |
| new england | 0.74 | 0.26 |
| middle atlantic | 0.73 | 0.27 |
| w. sou. central | 0.70 | 0.30 |
| mountain | 0.68 | 0.32 |
| foreign | 0.67 | 0.33 |
| e. sou. central | 0.67 | 0.33 |
| south atlantic | 0.64 | 0.36 |

可以使用与之前相同的 `plot.bar(stacked=True)` 方法来制作表达此表格信息的堆叠条形图：

```python
pd.crosstab(
    df_subset['reg16'], df_subset['readfict'],
    normalize='index').plot.barh(stacked=True)
plt.legend(
    loc="upper center",
    bbox_to_anchor=(0.5, 1.15),
    ncol=2,
    title="Read fiction?")
```

从图 5.11 的图中可以看出，被划分为大西洋南部类别（例如南卡罗来纳州）的州中，readfict “是”响应者的观察密度最低，而在被划分为太平洋沿岸类别的州中则最高。

地区之间的差异是明显的，至少在视觉上如此。我们这些地区中许多都有可观的样本量，因此我们有理由怀疑自报的虚构文学阅读情况可能存在相当大的地理差异。然而，在样本量较小的情况下，我们会担心在堆叠条形图或列联表中可见的差异很可能是偶然造成的：例如，如果“是”是 readfict 问题的常见回答，并且许多人在太平洋沿岸州长大，那么即使我们确信虚构文学阅读与受访者成长的地区在条件上是独立的，我们也肯定会看到生活在太平洋沿岸州并报告在过去十二个月阅读过虚构文学的人。

#### 5.6.3 互信息

这个关于互信息的简短章节假设读者熟悉离散概率分布和随机变量。以前没有接触过概率的读者可能希望跳过本节。

互信息是衡量两个分类变量之间依赖性的统计量（Cover 和 Thomas 2006, 第 2 章）。如果两个分类结果共同出现的频率不超过随机机会所能预测的，互信息将趋于接近零。互信息的定义如下：

> $$I(X, Y) = \sum_{x \in \mathcal{X}} \sum_{y \in \mathcal{Y}} \text{Pr}(X=x, Y=y) \log \frac{\text{Pr}(X=x, Y=y)}{\text{Pr}(X=x)\text{Pr}(Y=y)}$$ (5.5)

其中 $X$ 是一个在集合 $\mathcal{X}$ 上取值的随机变量，$Y$ 是一个在 $\mathcal{Y}$ 上取值的随机变量。正如我们处理熵一样，我们使用响应的经验分布来估计计算互信息所需的联合分布和边缘分布。例如，如果我们将 `readfict` 的响应与 $X$ 关联，将 `reg10` 的响应与 $Y$ 关联，我们将使用该响应对在所有记录的响应中的相对频率来估计 $\text{Pr}(X = \text{yes}, Y = \text{pacific})$。

仔细观察互信息方程，可以理解为什么如果两个变量在统计上独立，它们之间的互信息将为零：求和中的每个 $\frac{\text{Pr}(X=x,Y=y)}{\text{Pr}(X=x)\text{Pr}(Y=y)}$ 项都将等于 1，而互信息（这些项的对数之和）将为零，因为 $\log 1 = 0$。当两个结果共同出现的频率超过机会所能预测的，项 $\frac{\text{Pr}(X=x,Y=y)}{\text{Pr}(X=x)\text{Pr}(Y=y)}$ 将大于 1。

我们现在将计算 `reg16` 问题响应和 `readfict` 问题响应之间的互信息。

```python
# Strategy:
# 1. Calculate the table of Pr(X=x, Y=y) from empirical frequencies
# 2. Calculate the marginal distributions Pr(X=x)Pr(Y=y)
# 3. Combine above quantities to calculate the mutual information.

joint = pd.crosstab(
    df_subset['reg16'], df_subset['readfict'], normalize='all')

# construct a table of the same shape as joint with the relevant
# values of Pr(X = x)Pr(Y = y)
proba_readfict, proba_reg16 = joint.sum(axis=0), joint.sum(axis=1)
denominator = np.outer(proba_reg16, proba_readfict)

mutual_information = (joint * np.log(joint / denominator)).sum().sum()
print(mutual_information)
# 0.006902379486166968
```

在上面的代码单元中，我们使用了 `numpy.outer()` 函数来快速构造两个概率分布成对乘积的表格。给定一个长度为 $n$ 的数组 $v$ 和一个长度为 $m$ 的数组 $u$，`numpy.outer()` 将通过乘以来自两个数组的元素来构造一个 $n \times m$ 的数组，其中索引为 $i,j$ 的条目是 $v$ 的第 $i$ 个条目和 $u$ 的第 $j$ 个条目的乘积。

互信息始终是非负的。较高的值表示更强的依赖性。使用受教育程度变量和 readfict 变量进行相同的计算，我们发现互信息更高。

互信息有许多应用。本节记录了该量对于评估两个变量在统计上是否独立，以及根据它们的依赖程度对分类变量对进行排序的有用性。

### 5.7 结论

本章回顾了用于位置、离散度和关联性的常见摘要统计量的使用。当变量的分布是规则的时候，摘要统计量通常是我们与其他人交流分布信息所需的全部。在其他情况下，由于缺乏时间或存储器来保存来自感兴趣现象的所有观察值，我们被迫使用摘要统计量。因此，在前面的章节中，我们看到了如何使用摘要统计量来描述 GSS（社会综合调查，一个非常适合应用这些摘要统计量的非常有用的研究）响应中的显著模式。

应该清楚的是，本章只是触及了表面：如今，学者们在（Python）数据分析生态系统中有更复杂的统计方法可用。尽管如此，为变量计算简单的摘要统计量仍然是任何数据分析的重要第一步，尤其是在探索阶段。摘要统计量有助于思考变量的分布，这对于为大型数据集（学者可能不是自己创建的，因此可能不熟悉）进行（和报告）健全的定量分析至关重要。此外，在本书的后面部分，读者会注意到看似简单的平均值



### 5.8 延伸阅读

方差往往是更复杂方法的基础组成部分。以Burrows的Delta为例，这是一种风格计量学中的距离度量，研究者若没有扎实理解均值和标准差等概念，将无法完全领会其精髓。

本章第5.6节探讨了几种衡量变量间关联的基本方法。关联的汇总性度量常常能有效深化我们对许多数据集中常见相关性的认识，并促使我们寻求对数据更为简洁的描述。在此也应强调，用于传达结果的简单而成熟的统计量具有重要价值：如果一个简单且被广泛理解的统计量就能完成任务，那么使用更复杂的分析就应三思而行。

虽然并非必须才能欣赏汇总统计量的用途，但理解概率理论能够让我们更深刻地认识许多常见汇总统计量的起源。关于概率的精彩导论，请参阅Grinstead和Snell（2012）。互信息（Mutual information）在Cover和Thomas（2006）的第2章中有介绍。

#### 练习

泰特美术馆由英国的四座艺术博物馆组成。这些博物馆——包括伦敦的泰特不列颠美术馆、泰特现代美术馆、利物浦泰特美术馆以及康沃尔的泰特圣艾夫斯美术馆——收藏了英国的国家艺术藏品，以及国际性的现代与当代艺术收藏。泰特美术馆已开放了约7万件艺术品的元数据。在以下一系列练习中，我们将运用本章的一些汇总统计量来探索和描述这个数据集。

这些元数据以CSV文件形式存储在数据文件夹中，文件名为tate.csv，压缩形式为tate.csv.gz。我们使用以下代码行来解压并加载它：

```
tate = pd.read_csv("data/tate.csv.gz")
# 移除未提供合适年份信息的对象：
tate = tate[tate['year'].notnull()]
tate = tate[tate['year'].str.isdigit()]
tate['year'] = tate['year'].astype('int')
```

##### 简单

- 1. 该数据集提供了收藏中大多数艺术品的尺寸信息（以毫米为单位）。计算这些艺术品的宽度（列width）、高度（列height）和总面积（即长度乘以高度）的平均值和中位数。对于这个艺术品样本，中位数是比平均值更好的猜测吗？
- 2. 绘制艺术品宽度、高度和面积的直方图。为什么在绘图前对数据取对数是合理的？
- 3. 计算收藏中艺术品宽度和高度的*极差*。你认为极差是衡量这些数据离散程度的合适指标吗？请解释你的观点。

##### 中等

- 1. 随着后现代主义的兴起，艺术品的尺寸变得更加多样化和极端。绘制艺术品尺寸（Y轴）随时间（X轴）变化的散点图。在散点图中添加一条代表每年平均尺寸的线。你观察到了什么？（提示：使用列year，将数据转换为对数刻度以获得更好的可见性，并降低散点图中点的透明度，例如alpha=0.1。）
- 2. 为了更好地理解尺寸随时间的变化，创建两个箱线图，分别总结1950年前和1950年后艺术品尺寸的分布。解释箱线图的各个组成部分。这两个箱线图与上一个练习中的散点图有什么关联？
- 3. 在本练习中，我们将创建一种替代性可视化来展示艺术品形状的变化。以下代码块实现了函数`create_rectangle()`，我们可以用它根据指定的宽度和高度绘制矩形。

```
import matplotlib

def create_rectangle(width, height):
    return matplotlib.patches.Rectangle(
        (-(width / 2), -(height / 2)), width, height,
        fill=False, alpha=0.1)

fig, ax = plt.subplots(figsize=(6, 6))
row = tate.sample(n=1).iloc[0]  # 抽取一件艺术品进行绘图
ax.add_patch(create_rectangle(row['width'], row['height']))
ax.set(xlim=(-4000, 4000), ylim=(-4000, 4000))
```

从1950年之前的作品中抽取2000件，从1950年之后创作的作品中抽取2000件。使用上面的代码，在两个单独的子图中绘制每个时期艺术品的形状。解释结果。

##### 挑战

- 1. “艺术家”列提供了收藏中每件艺术品的艺术家姓名。某些艺术家的出现频率高于其他艺术家，在本练习中，我们将调查泰特收藏在艺术家方面的多样性。首先，计算整个收藏中艺术家频率的熵。然后，计算并比较1950年前和1950年后艺术品的熵。描述并解释你的结果。
- 2. 对于收藏中的大多数艺术品，元数据提供了关于所描绘主题的信息。这些信息存储在“subject”列中。艺术作品可以被归入一个或多个类别，例如“自然”、“文学与虚构”以及“工作与职业”。在本练习中，我们调查一些类别之间的关联和依赖关系。首先计算“情感”类别与“观念与思想”类别之间的互信息。这个相对较高的互信息分数对于这些概念意味着什么？接下来，计算“自然”与“抽象”之间的互信息。我们应如何解释这些类别之间的信息分数？（提示：要计算类别之间的互信息，首先将数据转换为文档-词项矩阵可能有用。）
- 3. 在博客文章《艺术的尺寸》中，James Davenport对泰特收藏中艺术品的尺寸提出了三个有趣的论断，这篇文章也是我们这些练习的灵感来源。我们完整引用作者的话：
    1. *总的来说，人们更喜欢制作4x3比例的艺术品*：这可能是由艺术用品供应商提供的标准画布尺寸驱动的。
    2. *竖幅作品多于横幅作品*：我认为这很有趣，并推测可能是由于肖像画和油画。
    3. *人们使用黄金比例*：尽管没有明显的使用依据，但在所谓的“黄金比例”（约1:1.681…）附近，横幅和竖幅作品都出现了聚集。
    你能为这些论断提供定量支持吗？你是否完全同意James Davenport的所有陈述？

<sup>20</sup>本练习的想法取自James Davenport的博客文章《艺术的尺寸》，文章链接为：https://web.archive.org/web/20190708205952/https://ifweassume.blogspot.com/2013/11/the-dimensions-of-art.html。

# 6 概率导论

概率在日常语言中用于描述不确定事件以及对过去和未来事态的置信度。例如，报纸作者可能会写到第二天举行的选举的可能结果，或者一个学生可能会谈到他们刚刚完成的考试及格的可能性。本章讨论概率在从经验中学习这一解释框架（即贝叶斯推断）中的应用。贝叶斯推断提供了（1）概率的一种解释，以及（2）如何根据证据更新概率（即如何从经验中学习）的处方。这两点都很重要。将概率陈述视为关于置信度的陈述，在我们需要沟通或比较自己对一个假设（或模型）可信度的判断与他人判断时非常有用，这在历史研究过程中时常发生。而拥有一种从证据中学习的方法之所以重要，是因为能够评估证据（特别是新证据）如何支持或削弱理论是很有价值的。

本章的目标是阐述应用于作者归属任务的贝叶斯推断。本章首先对概率和贝叶斯推断进行非正式讨论。通过一个虚构的作者归属案例，为读者后续在本章中深入理解相关内容做准备。这部分引言之后是对概率和贝叶斯法则的正式阐述。这次介绍应能使读者熟悉在人文及相关社会科学数据分析中遇到的基本术语。在这次正式介绍之后，我们将回到作者归属任务。本章的大部分内容用于详细研究《联邦党人文集》中几篇文章存在作者争议的经典案例。

需要提醒的是：本章并未提供概率的完整入门介绍。理解本章内容需要对标准离散概率分布有所熟悉。这种熟悉程度通常在专门讲授概率的入门数学或统计学课程中获得。我们将在本章末尾讨论合适的预备读物。对于许多类型的人文数据，一个特定的离散概率分布——本章将重点介绍的一个——具有非常重要的意义：



### 6.1 不确定性与托马斯·品钦

为了引出从证据中学习的贝叶斯任务，我们先考虑以下情景。有人提出，美国著名小说家托马斯·品钦在其漫长的文学生涯中，可能曾使用笔名发表作品（例如 Winslow 2015）。假设在1960年至2010年间出版的文学小说中，由托马斯·品钦（使用本名或笔名）所写的概率为0.001%，即十万分之一。再假设存在一种文体计量测试，该测试在90%的情况下能正确识别出一部小说是由品钦所写（即真阳性率——在某些领域称为“灵敏度”——等于0.9）。然而，该测试有1%的时间会错误地将作品归于品钦名下（即假阳性率等于0.01）。在此情景中，我们假设测试如描述般有效；我们或许可以想象品钦本人为其准确性作证，或者该测试在无数应用中始终表现出这些特性。假设一部（非品钦所著的）小说于2010年出版，并在品钦作者身份的文体计量测试中呈阳性。那么，这部小说由品钦创作的概率是多少？

这个问题的一个答案由贝叶斯法则给出，其公式如下，其合理性将在稍后阐述：

$$Pr(\text{品钦}|\checkmark) = \frac{Pr(\checkmark | \text{品钦}) Pr(\text{品钦})}{Pr(\checkmark | \text{品钦}) Pr(\text{品钦}) + Pr(\checkmark | \neg \text{品钦}) (1 - Pr(\text{品钦}))} \quad (6.1)$$

其中 $\checkmark$ 表示小说测试呈阳性的事件，品钦表示小说由品钦所写的事件。前一段文字为我们提供了公式右侧所有量的数值，其中我们使用表达式 $Pr(A)$ 来表示事件 $A$ 发生的概率。

```python
pr_pynchon = 0.00001
pr_positive = 0.90
pr_false_positive = 0.01
print(pr_positive * pr_pynchon /
      (pr_positive * pr_pynchon + pr_false_positive * (1 - pr_pynchon)))
0.000899199712256092
```

贝叶斯法则得出如下答案：在测试呈阳性的情况下，品钦确实是该小说作者的概率约为千分之一。虽然这比百分之一的基线概率要高得多，但考虑到测试所述的准确性（90%），这个结果似乎并不令人印象深刻。

> **旁注**
> 理解这个法则的一个更直观的方法是使用自然频率。在1960年至2010年间出版的每一百万部小说中，有十部是品钦写的。在这十部小说中，九部会在测试中被正确识别为品钦的小说。在剩下的999,990部非品钦所著的小说中，大约有一万部会在测试中被错误地识别为品钦的小说。假设你有一批测试呈阳性的小说样本，其中有多少部实际上是品钦写的？答案是真阳性数与总阳性数之比，即9/10009 ≈ 0.0009，或0.09%。因此结论是相同的。尽管测试呈阳性，但所讨论的小说仍不太可能是品钦的作品。

这个例子说明了贝叶斯学习的基本特征：我们从一个*先验概率*开始，即对1960年至2010年间出版的小说由品钦所写可能性的描述，然后根据证据（使用文体计量测试得到的阳性结果）更新我们的信念，从而得到一个新的*后验概率*。虽然我们尚未讨论为何使用这个*特定*程序——它要求将信念程度表示为0到1之间的概率——值得遵循，但我们现在至少对贝叶斯学习涉及的内容有了初步的了解。

这个扩展的引入性例子为我们准备好了本章核心的案例研究：美国宪法两位签署者亚历山大·汉密尔顿和詹姆斯·麦迪逊之间关于数篇具有重要历史意义的散文的作者身份争议。这个案例研究，继罗伯托·布萨与托马斯·沃森的相遇之后，是人文计算（*avant la lettre*，即“先驱”）最著名的实例，这也不会有坏处。我们希望，这个案例研究能清晰地阐明贝叶斯推断所应对的挑战：即描述——至少向我们自己，也可能向其他学生或研究者——*观察到一片证据如何改变我们先前信念*的挑战。

### 6.2 概率

本节提供概率及其在贝叶斯推断中作用的正式介绍。概率是当代自然科学和社会科学的通用语言；正如本章案例研究所示，在人文学科研究中使用概率也并非没有先例。作者身份归属是介绍在历史研究中使用概率的合适场所，因为作者身份归属任务具有明确的轮廓，并涉及使用概率来描述关于遥远过去事件的信念——这比其他涉及使用概率的研究更具有历史研究的典型特征。

概率是介于0和1之间的数字。就我们的目的而言——并且在贝叶斯处理概率的一般框架中——概率表达信念的程度。例如，气候学家会使用一个概率（或一个概率分布）来表达他们对“德国明年最高气温将高于去年”这一假设的信念程度。如果一位研究者对该假设赋予的概率高于另一位研究者，我们说第一位研究者认为该假设更*可信*，就像在不太正式的讨论中我们可能会说的那样。

为了具体起见，我们将把概率（信念程度）的讨论锚定在一个特定案例上。我们将讨论一位学者在研究一个作者身份争议案件时所表达的概率。1964年，弗雷德里克·莫斯特勒（1916-2006）和大卫·华莱士（1928-2017）调查了十二篇有争议的散文的作者身份，这些散文于1787年至1788年间以笔名在纽约报纸上发表。争议双方是在欧洲移民殖民北美历史上著名的两位人物：亚历山大·汉密尔顿和詹姆斯·麦迪逊。两人都声称自己是这十二篇散文的唯一作者。这十二篇散文是更大的一组八十五篇散文的一部分，统称为*《联邦党人文集》*。这些散文主张批准美国宪法。在研究结论中，莫斯特勒和华莱士给出了概率来描述他们对每篇散文作者身份的信念程度。例如，他们报告称，《联邦党人文集》第62篇由麦迪逊所写的概率大于99.9%（赔率为30万比1），而第55篇由麦迪逊所写的概率为99%（100比1）。在当前语境下，看看莫斯特勒如何表达他们的结论很有用：“从信念程度的意义上说，麦迪逊极有可能是那些有争议的《联邦党人文集》散文的作者，可能的例外是第55篇，我们的证据在那里较弱；合适的调整后赔率是麦迪逊100比1”（Mosteller 1987, 139）。

现在应该清楚概率是什么了。然而，信念程度的*量化*描述解决了什么问题可能不完全清楚。例如，为什么需要说我相信明天下雨的概率是0.8，而我完全可以说“我相信明天很可能下雨”？或者，联系到当前案例，说麦迪逊极有可能是《联邦党人文集》第62篇的作者，与说支持麦迪逊为该文作者的赔率是30万比1，有什么区别？那些对量化*整体上*持怀疑态度的人可能会考虑以下背景，作为使用数字来细致区分信念程度的理由。在现代社会，我们熟悉需要区分不同信念程度的情况。法律体系提供了一个便利的例子来源。无论你是否熟悉使用普通法系（如美国）或大陆法系（如法国）的司法管辖区的司法程序，支持定罪的证据必须达到某个*水平*的观念应该很熟悉（Clermont and Sherwin 2002）。如果你被召去担任公民陪审团成员（在普通法系中）或作为法官仲裁纠纷（在大陆法系中），仅仅*怀疑*例如杰西偷了赖利的自行车可能不够；你可能会被要求评估你是否“排除合理怀疑”地相信杰西偷了赖利的自行车。另一个需要做出细致区分的经典案例是病人的医学诊断。



了解信念程度之间的细微差别在决定购买保险合同（例如旅行保险）时会很有用。知情的决定需要权衡（1）保险合同的成本，（2）所保事件发生后产生的成本，以及（3）该事件发生的概率。

> **旁注**
用日常语言连贯地讨论概率已足够具有挑战性，因此有人尝试对术语进行标准化。例如，考虑政府间气候变化专门委员会关于处理不确定性的指导说明：<sup>a</sup>

| 术语 | 结果的可能性 | 概率比 | 对数概率比 |
| :--- | :--- | :--- | :--- |
| 几乎肯定 | > 99% 概率 | > 99 (或 99:1) | > 4.6 |
| 很可能 | > 90% 概率 | > 9 | > 2.2 |
| 可能 | > 66% 概率 | > 2 | > 0.7 |
| 可能性相当 | 33% 至 66% 概率 | 0.5 至 2 | 0 至 0.7 |
| 不太可能 | < 33% 概率 | < 0.5 | < −0.7 |
| 很不可能 | < 10% 概率 | < 0.1 | < −2.2 |
| 极其不可能 | < 1% 概率 | < 0.01 | < −4.6 |

<sup>a</sup>http://www.ipcc.ch/pdf/supporting-material/uncertainty-guidance-note.pdf.

#### 6.2.1 概率与信念程度

概率是用数字表达信念程度的众多方式之一。（“合理性”和“可信性”等词的形式也会被用来指代“信念程度”。）它们是一种特别好的方式吗？也就是说，概率是否配得上作为表达信念程度的规范方式的地位？其特征尺度（0 到 1）乍看之下，相比其他连续尺度（例如 -2 到 2、1 到 5，或 -∞ 到 ∞）并无特别优势。当我们可能偏好自己特定的——或许更个人熟悉的——尺度时，为何要将自己限制在这个尺度内？目前，以 1 到 5 “星”的尺度来评审产品（书籍、电影、餐厅、酒店等）极为普遍。而 0 到 1 的尺度则很少使用。

稍加思考就会发现，概率使用的尺度具有几个与涉及信念程度的深思熟虑的一组最低要求相吻合的数学特性。例如，下界 0 的存在，与以下观念一致：如果我们相信某个事件不可能发生（例如，已经未能发生的事件），那么就不可能有我们信念程度更低的事件。同样，上界 1 的存在，与以下假设一致：如果我们相信某个事件必然发生（例如，已经发生的事件），那么就不可能有更合理的事件。任何有界区间都具有此特性；而其他区间，如零到无穷、开区间或自然数，则不具备。

概率的使用也与一套最小规则集——“信念公理”或“概率公理”相关联，在考虑事件合取或析取的综合概率时必须遵循这些规则（Hoff 2009, 13–14; Casella and Berger 2001, 7–10）。<sup>1</sup>（事件 A 和 B 的合取通常表示为“A 且 B”，析取表示为“A 或 B”。）这些规则常被用来推导其他规则。例如，根据所有概率必须介于 0 和 1 之间的规则，我们可以得出结论：要么事件 A 发生要么事件 B 发生的综合事件 C（通常写作 C = A ∪ B，其中 ∪ 表示两个集合中元素的并集）的概率也必须介于 0 和 1 之间。

> **旁注**
概率公理，尽管其术语“公理”表面上看似要求严格，但实际上对事件的深思熟虑只施加了最低限度的约束。遵守它们既非个人也非普遍服从更广泛的（普遍化的）认识论倾向（例如“理性”）的标志。这些公理要求很少。它们本质上要求我们愿意对我们的信念程度进行界定和排序。它们并没有说明我们的初始信念应该是什么。如果我们对自己或接受别人说（例如）一个事件比另一个事件更可能发生感到不安（例如，《威尼斯商人》的作者是人类而非非人类的可能性更大），那么如果概率的使用要继续下去，就必须作为思想实验来进行。<sup>a</sup> 然而，这样的思想实验会找到充分的实用理由：支持概率实用性的观察证据和证词存在于一系列实践活动中，如工程、城市规划和环境科学。而且我们无需明确支持概率公理就能使用它们或推荐使用它们。

<sup>a</sup> 对科学知识主张历史的悲观看法可能会体现在这种拒绝比较或以信念程度进行谈论中。

当我们用概率表示信念程度时，我们使用以下标准符号。事件 A 发生的信念程度记为 Pr(A)。事件可通过合取或析取进行聚合：A 或 B 本身是一个事件，A 且 B 也是。在事件 B 已经发生的条件下事件 A 发生的信念程度记为 Pr(A|B)。关于此背景下“事件”的形式定义和概率的全面处理，鼓励读者查阅专门的概率论著，如 Grinstead and Snell (2012) 或 Hacking (2001)。<sup>2</sup>

使用此符号，我们可以陈述概率公理：<sup>3</sup>

1.  $0 \leq \Pr(A) \leq 1$。
2.  如果 $A$ 和 $B$ 是互斥事件，则 $\Pr(A \text{ or } B) = \Pr(A) + \Pr(B)$。
3.  $\Pr(A \text{ and } B) = \Pr(B)\Pr(A|B)$。

这些公理中的每一条都可以转化为对我们描述信念程度的方式的合理约束。<sup>4</sup> 关于公理 1 的论证已在上文提供。公理 2 意味着，当可能事件的集合扩大时，我们对其中一个事件会发生的信念程度不应降低。（我对明天下雨的信念程度必须小于或等于我对明天下雨 *或* 下雪的信念程度。）公理 3 要求，当复杂事件被分解为组成部分时，其概率应是可计算的。大致思想如下：我们应该能够自由地推理 $A$ 和 $B$ 同时发生的概率，方法是首先考虑 $B$ 发生的概率，然后考虑在 $B$ 已经发生的条件下 $A$ 发生的概率。

从概率公理可以推导出一个规则，贝叶斯规则，它提供了一种从观察中学习的方法。贝叶斯规则为我们提供了一个有用的处方，说明我们对一个假设的信念程度在观察到与该假设相关的证据后应如何改变（或“更新”）。例如，我们可以使用贝叶斯规则来计算，在观察到单词 *upon* 在第 51 号联邦党人文集中出现的次数（证据）后，我们对麦迪逊是第 51 号联邦党人文集作者（一个假设）的信念应如何改变。（*Upon* 在汉密尔顿的早期著作中比在麦迪逊的著作中出现得更为可靠。）

贝叶斯规则具有非凡的普适性。如果我们能将我们对假设 $H$ 的 *先验* 信念描述为 $\Pr(H)$（例如，麦迪逊是第 51 号联邦党人文集作者的假设，$\Pr(\text{Madison})$），并描述在假设成立的情况下观察到证据 $E$ 的可能性，$\Pr(E|H)$（例如，在麦迪逊作者身份的假设下观察到 *upon* 的可能性，$\Pr(\text{upon}|\text{Madison})$），贝叶斯规则告诉我们如何“更新”我们对假设的信念，以得出我们对假设的 *后验* 信念程度，$\Pr(H|E)$（例如，$\Pr(\text{Madison}|\text{upon})$），前提是我们确实观察到了指定的证据。形式上，在存在 $K$ 个竞争假设的情况下，贝叶斯规则如下所示，

$$ \Pr(H_k|E) = \frac{\Pr(E|H_k)\Pr(H_k)}{\sum_{j=1}^{K} \Pr(E|H_j)\Pr(H_j)}, \quad \quad (6.2) $$

<sup>1</sup> 形式上，信念公理比概率公理更具普遍性。然而，如果你使用信念公理和 0 到 1 的尺度，你就同时满足了信念公理和概率公理（Hoff 2009, 13–14）。
<sup>2</sup> Grinstead 和 Snell 的《概率导论》非常出色，并且可以在网上免费获取。参见 https://math.dartmouth.edu/~prob/prob/prob.pdf
<sup>3</sup> 考虑为信念函数的 $\Pr$，在经过非常微小的调整后，满足信念公理，同时也尊重概率公理。感兴趣的读者可查阅 Jaynes (2003) 或 Kadane (2011)。
<sup>4</sup> E. T. Jaynes 赞同地引用拉普拉斯的话：“概率论只不过是化为计算的常识”（Jaynes 2003, 24）。



其中，Pr($H_k|E$) 表示在观察到证据 $E$ 的条件下，假设 $k$（$H_k \in \mathcal{H}$）的概率。此处我们假设假设之间相互排斥，并且穷尽了所有可能假设的空间。用符号表示，我们可以说假设 $H_k, k = 1, \dots, K$ 划分了假设空间：$\cup_{k=1}^K H_k = \mathcal{H}$ 且 $\cap_{k=1}^K H_k = \emptyset$。贝叶斯规则源自概率公理。本章的附录（附录 6.5.1）提供了贝叶斯规则的推导。要更充分地理解贝叶斯规则，可以考虑将其应用于我们感兴趣的问题（即假设）。我们将在下一节转向这项任务。

### 6.3 示例：贝叶斯规则与作者归属

在《联邦党人文集》争议文章作者归属的案例中，假设空间 $\mathcal{H}$ 很容易理解：一篇争议文章要么由汉密尔顿撰写，要么由麦迪逊撰写。确定初始的“先验”假设也没有太大困难：一篇有争议的《联邦党人文集》文章的作者——我们应该对具体的（有争议的）文章不加区分——是汉密尔顿和麦迪逊的可能性是相等的。也就是说，在观察到任何关于该文章的信息之前，一篇争议文章由汉密尔顿撰写的概率等于 0.5，这与我们认为该文章由麦迪逊撰写的概率相同。用符号表示，如果我们用 $H$ 表示汉密尔顿是作者的事件，那么 $\{H, \neg H\}$ 划分了所有可能假设的空间。$\Pr(H) = \Pr(\neg H) = 0.5$ 表达了我们最初对汉密尔顿是作者的假设和麦迪逊（即非汉密尔顿）是作者的假设的不偏不倚。

在此示例中，给定一个关于作者的假设，证据是单词 *upon* 在文章中的出现或缺失。这个单词是莫斯特勒和华莱士确定的几个单词之一，这些单词在已知作者的文章中具有独特的模式，并且被广泛认为是与写作主题内容没有强烈联系的常见“功能”词。这些功能词被视为有望用于独立于主题的作者“风格”标记（第 8 章深入探讨了功能词在作者研究中的附加价值）。下面的代码块将构建一个表格，描述 *upon* 在汉密尔顿的五十一篇文章和麦迪逊的三十六篇文章中出现的频率。${^5}$

> ^5此处使用的数据集包括所有有争议的文章、《联邦党人文集》中的所有文章以及一些额外的（无争议的）文章。《联邦党人文集》中的七十七篇文章于 1787 年 10 月至 1788 年 8 月间在《独立报》和《纽约包裹报》上发表。其中十二篇有争议。约翰·杰伊写了五篇，汉密尔顿写了四十三篇，麦迪逊写了十四篇。有三篇是汉密尔顿和麦迪逊合著的；他们的作者归属没有争议（Mosteller 1987, 132）。额外的文章（也归类在《联邦党人文集》标题下）是由汉密尔顿在七十七篇连载文章之后发表的。为了更好地了解麦迪逊风格的变异性，分析中包含了该时期麦迪逊的额外文章。此处使用的数据集包括所有这些文章。从莫斯特勒和华莱士使用的原始来源中完美复制该数据集目前尚不存在。创建一个这样的数据集将是一项非常有价值的服务。

第一个代码块通过随机抽样几篇文章（使用 DataFrame 的 sample() 方法）并显示几个熟悉单词的频率，介绍了《联邦党人文集》文章的词频，这些数据存储在一个 CSV 文件 federalist-papers.csv 中。包含词频的数据集以传统方式组织，每行对应一篇文章，列名以词汇表中的（小写）元素命名。

```python
import pandas as pd
import numpy as np
np.random.seed(1)  # fix a seed for reproducible random sampling

# only show counts for these words:
words_of_interest = ['upon', 'the', 'state', 'enough', 'while']
df = pd.read_csv('data/federalist-papers.csv', index_col=0)
df[words_of_interest].sample(6)
```

```
      upon  the  state  enough  while
68      2  142     10       0      0
36      6  251     25       0      0
74      3  104      2       0      0
63      0  290      6       0      0
40      0  294      6       0      0
54      2  204     16       0      0
```

为了显示已知作者文章中 *upon* 的频率，我们首先验证数据集是否符合我们的预期。是否如我们所料，有十二篇有争议的文章？数据集包含一个名为 "AUTHOR" 的列，该列记录了关于文章作者归属的公认观点（即在莫斯特勒和华莱士的研究之前）。我们可以通过查找 AUTHOR 为 "HAMILTON OR MADISON"（即有争议）的行来识别与争议文章相关的行：

```python
# values associated with the column 'AUTHOR' are one of the following:
# {'HAMILTON', 'MADISON', 'JAY', 'HAMILTON OR MADISON',
#  'HAMILTON AND MADISON'}
# essays with the author 'HAMILTON OR MADISON' are the 12 disputed essays.
disputed_essays = df[df['AUTHOR'] == 'HAMILTON OR MADISON'].index
assert len(disputed_essays) == 12  # there are twelve disputed essays
# numbers widely used to identify the essays
assert set(disputed_essays) == {
    49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 62, 63
}
```

现在我们通过定位数据集中 "AUTHOR" 列关联的值为 "HAMILTON" 或 "MADISON"（表示独家作者）的行，来收集作者已知的文本。我们使用 Series.isin() 方法来识别 Series 中哪些元素属于提供的序列。isin() 方法返回一个新的布尔值 Series。

```python
# gather essays with known authorship: the undisputed essays of
# Madison and Hamilton
df_known = df.loc[df['AUTHOR'].isin(['HAMILTON', 'MADISON'])]
print(df_known['AUTHOR'].value_counts())
```

```
HAMILTON  51
MADISON  36
Name: AUTHOR, dtype: int64
```

每篇文章中 *upon* 的频率记录在标签为 "upon" 的列中，类似于熟悉的向量空间表示（参见第 3.1 节）。重叠的直方图直观地传达了已知作者文章中 *upon* 用法的差异。以下代码块创建了这样的图，并使用 DataFrame 方法 groupby() 实际上生成了两个具有统一 "AUTHOR" 值（即 "HAMILTON" 或 "MADISON" 但不同时是两者）的 DataFrame：

```python
df_known.groupby('AUTHOR')['upon'].plot.hist(
    rwidth=0.9, alpha=0.6, range=(0, 22), legend=True)
```

事实上，这种差异足够显著，以至于直方图的视觉辅助并非严格必要。汉密尔顿使用 *upon* 的频率远高于麦迪逊。我们可以通过比较任意数量的摘要统计量（参见第 5 章）来了解这一点，包括 *upon* 的最大频率、平均频率或中位数（第 50 百分位数）。这些摘要统计量可以通过 DataFrame 方法 describe() 方便地生成：

```python
df_known.groupby('AUTHOR')['upon'].describe()
```

```
          count      mean       std  min   25%  50%   75%    max
AUTHOR                                                            
HAMILTON   51.0  7.333333  4.013858  2.0  4.00  6.0  10.00  20.00
MADISON    36.0  1.250000  1.573473  0.0  0.00  0.5   2.25   5.00
```

在这个特定案例中，通过考虑 *upon* 至少出现一次（即出现一次或多次）的文章比例，我们可以更清楚地看到两位作者使用 *upon* 的差异。在我们的样本中，汉密尔顿总是使用 *upon*，而在麦迪逊的文章中，我们观察到 *upon* 的可能性是一半对一半。

```python
# The expression below applies `mean` to a sequence of binary observations
# to get a proportion. For example,
# np.mean([False, False, True]) == np.mean([0, 0, 1]) == 1/3
proportions = df_known.groupby('AUTHOR')['upon'].apply(
    lambda upon_counts: (upon_counts > 0).mean())
print(proportions)
```

```
AUTHOR
HAMILTON    1.0
MADISON     0.5
Name: upon, dtype: float64
```

在前面的代码块中，我们使用了 DataFrame 的 `groupby()` 方法和 SeriesGroupBy 的 `apply()` 方法——参见第 4.2.1 节。回顾一下，SeriesGroupBy 的 `apply()` 方法的工作方式如下：给定一个可调用参数（例如，一个函数或 lambda 表达式），`apply()` 会用 `groupby()` 方法生成的各个离散 Series 来调用该参数。在这个案例中，`apply()` 首先将 lambda 应用于与汉密尔顿相关的 *upon* 计数序列，然后应用于与麦迪逊相关的计数序列。lambda 表达式本身使用了科学计算中的一个常见模式：它计算一系列二元（0 或 1）观测值的平均值。当值 1 表示特征存在，0 表示特征不存在——就像这里的情况——那么平均值将给出特征存在的观测值的比例。例如，如果我们正在研究五篇文章中某个特定特征的存在情况，我们可能会计算 `np.mean([0, 0, 1, 1, 0])`，得出答案为 \( \frac{2}{5} = 0.4 \)。

完成了这些繁重的工作后，我们可以创建一个条形图，显示每位作者的已知作者文章中包含 *upon* 的比例（参见图 6.2）。

```python
proportions.plot.bar(rot=0)
```

```
proportions

AUTHOR
HAMILTON    1.00
MADISON     0.50
```



#### 6.3.1 随机变量与概率分布

汉密尔顿比麦迪逊更频繁、更一致地使用 *upon* 这个词。*upon* 出现在汉密尔顿全部五十一篇论文中（100%），但仅出现在麦迪逊三十六篇论文中的十八篇（50%）。观察到这一差异，我们应该得出结论：在一篇有争议的论文中观察到一词或多次出现 *upon*，更符合作者是汉密尔顿的假设，而非麦迪逊是作者的假设。至于究竟更符合多少，则需要通过计算确定。

在一篇有争议的论文中观察到 *upon* 这个词，几乎不能作为汉密尔顿撰写了该论文的决定性证据；麦迪逊偶尔也会使用 *upon*，而且即使从未观察到他使用这个词，我们也要考虑到各种不大可能的事件也可能在麦迪逊撰写的论文中添加一个 *upon*，例如编辑的插入。这些考虑将有助于我们精确描述证据的概率——如果我们想用贝叶斯法则来更新我们对有争议论文作者的认知，就需要这个概率。

以下是在假设汉密尔顿是作者的前提下，对证据概率（在一篇有争议的论文中观察到一词或多次出现 *upon*）的描述。假设我们认为观察到 *upon* 远非决定性证据。回顾一下，概率只是对信念程度的描述（按比例缩放至0到1之间，并遵循概率公理），我们可能会说，如果汉密尔顿撰写了那篇有争议的论文，其包含一个或多个 *upon* 的概率是0.7。用符号表示，我们写作 Pr(E|H) = 0.7。我们使用 Pr(E|H) 表示在已知汉密尔顿是作者的前提下，在一篇未观察过的论文中观察到 *upon* 一词的概率。

现在让我们考虑麦迪逊。观察麦迪逊使用 *upon* 的频率，我们预期如果争议论文确实由他所写，他使用这个词（一或多次）的可能性是五五开。设定 Pr(E|¬H) = 0.5 是合理的。假设我们现在拿到一篇有争议的论文，并观察到 *upon* 确实出现了一次或多次。贝叶斯法则告诉我们，在观察到这一证据后，我们的信念应如何改变：

> $$Pr(H_j|E) = \frac{\Pr(E|H_j)\Pr(H_j)}{\sum_{k=1}^{K} \Pr(E|H_k)\Pr(H_k)} \quad (6.3)$$

由于假设空间被 $H$ 和 $\neg H$（“非 H”）所划分，该公式可以重写。因为我们只有两个可能的作者（汉密尔顿或麦迪逊），我们可以用 $H$ 表示汉密尔顿撰写了争议论文的假设，用 $\neg H$ 表示麦迪逊（即非汉密尔顿）撰写了争议论文的假设。既然我们已经确定了等式右侧所有项的值，我们就可以完成计算：

> $$Pr(H|E) = \frac{\Pr(E|H)\Pr(H)}{\Pr(E|H)\Pr(H) + \Pr(E|\neg H)\Pr(\neg H)}$$
> $$= \frac{(0.7)(0.5)}{(0.7)(0.5) + (0.5)(0.5)} \approx 0.58$$

在这个案例中，我们对汉密尔顿是作者的信念程度从0.5增加到0.58，这是合理的：汉密尔顿使用 *upon* 的频率远高于麦迪逊，因此在一篇争议论文中看到这个词，应该会增加（或者至少，肯定不会降低）汉密尔顿是作者这一说法的可能性。*其改变的精确程度，正是贝叶斯法则所带来的贡献。*

在前面的例子中，我们简化了分析，只关心一个词是否出现了一次或多次。在这种特定情况下，这种简化没有产生影响，因为我们处理的是一个单词存在与否就具有区分度的情况。评估常见词（即通常至少出现一次）的用法区分度，需要使用离散概率分布。一种能让我们模拟作者使用 *by* 和 *whilst* 等词语差异的分布是负二项分布。在处理文本文档中单个词频率的模型时，负二项分布几乎总是比二项分布更好的选择。负二项分布能够捕捉到而二项分布不能的关键文本特征是不常见词的 *突发性* 或 *传染性*：如果一个不常见的词，比如地名或人名，出现在文档中，那么再次看到该词的概率应该上升（Church and Gale 1995）。⁶

考察麦迪逊和汉密尔顿使用 *by* 这个词的频率，很容易发现一种模式。根据我们现有的样本，麦迪逊使用 *by* 的频率明显高于汉密尔顿：麦迪逊通常每千词使用该词十三次；汉密尔顿通常每千词使用约六次。为了复现这些频率计算，我们首先将所有词频率观察值缩放为每千词频率。完成此操作后，我们排除非汉密尔顿或麦迪逊撰写的论文，然后展示 *by* 的平均频率。

```python
df = pd.read_csv('data/federalist-papers.csv', index_col=0)
author = df['AUTHOR']  # save a copy of the author column
df = df.drop('AUTHOR', axis=1)  # remove the author column
df = df.divide(df.sum(axis=0))  # rate per 1 word
df *= 1000  # transform from rate per 1 word to rate per 1,000 words
df = df.round()  # round to nearest integer
df['AUTHOR'] = author  # put author column back
df_known = df[df['AUTHOR'].isin(['HAMILTON', 'MADISON'])]

df_known.groupby('AUTHOR')['by'].describe()
```

| AUTHOR | count | mean | std | min | 25% | 50% | 75% | max |
|---|---|---|---|---|---|---|---|---|
| HAMILTON | 51.00 | 7.02 | 4.93 | 1.00 | 5.00 | 6.00 | 9.00 | 34.00 |
| MADISON | 36.00 | 12.92 | 4.09 | 5.00 | 10.00 | 12.50 | 15.00 | 23.00 |

我们可以通过两个重叠的直方图来可视化作者使用 *by* 的差异：

```python
df_known.groupby('AUTHOR')['by'].plot.hist(
    alpha=0.6, range=(0, 35), rwidth=0.9, legend=True)
```

观察图6.3中的频率分布，可以清楚地看到，两位作者使用 *by* 这个词的频率存在系统性差异的证据。汉密尔顿的高使用频率（第75百分位数为12）低于麦迪逊使用该词的典型频率（麦迪逊的中位数为12.5）。

有一个案例，即《联邦党人文集》第83篇，在直方图中清晰可见，它由汉密尔顿撰写，并具有非常高的 *by* 使用频率。这种高频率有一个简单的解释。《联邦党人文集》第83篇的主题是陪审团审判制度，可以理解，该篇论文包含了三十六次双词序列 *by jury*。如果我们忽略出现在序列 *by jury* 中的 *by*，那么 *by* 的出现频率约为每千词7次，这完全符合根据其他文本所预期的汉密尔顿的使用频率范围。《联邦党人文集》第83篇提供了一个极好的警示案例，说明一个看似与内容无关的“功能词” *by* 实际上与文本内容密切相关。我们可以通过查询DataFrame来验证这个异常值确实是《联邦党人文集》第83篇：

```python
print(df_known.loc[df_known['by'] > 30, 'by'])
```

```
83    34.0
Name: by, dtype: float64
```

我们还可以利用《联邦党人文集》第83篇的全文来验证，双词短语 *by jury* 在文中出现了三十六次。暂且不计这些出现，我们可以进一步检查 *by*（不包括 *by jury* 中的）的频率约为每千词7次。

```python
with open('data/federalist-83.txt') as infile:
    text = infile.read()

# a regular expression here would be more robust
by_jury_count = text.count(' by jury')
by_count = text.count(' by ')
word_count = len(text.split())  # crude word count
by_rate = 1000 * (by_count - by_jury_count) / word_count
```

```python
print('In Federalist No. 83 (by Hamilton), without "by jury", '
      f'"by" occurs {by_rate:.0f} times per 1,000 words on average.')
```

In Federalist No. 83 (by Hamilton), without "by jury", "by" occurs 7 times per 1,000 words on average.

⁶ Simon (1955) 曾指出负二项分布的这一特性。该特性对 Mosteller 和 Wallace 选择的相关性在 Airolidi 等人 (2006) 的第3.1节中有讨论。



在上面的代码块中，我们读入一个包含《联邦党人文集》第83篇文本的文件，并计算短语 *by jury* 出现的次数，以及不包含 *jury* 的 *by* 出现的次数。然后，我们将不包含 *jury* 的 *by* 的出现次数标准化为每1,000词的频率，以便与在其他地方观察到的频率进行比较。

虽然采用我们之前用于 *upon* 的方法来处理当前案例会很方便，但不幸的是，我们无法这样做。单词 *by* 出现在所有已知作者的文章中；我们之前使用的方法将不再奏效。也就是说，如果我们预期两位作者在每1,000词中至少使用一次 *by*，那么给定 *by* 至少出现一次的情况下，作者是汉密尔顿的概率非常高，同样，给定 *by* 至少出现一次的情况下，作者是麦迪逊的概率也非常高。在这种情况下——当 Pr(*E*|*H*) ≈ Pr(*E*|¬*H*) 时——贝叶斯法则保证我们能学到的东西很少：Pr(*H*|*E*) ≈ *P*(*H*)。为了利用未知文章中 *by* 的频率信息，我们需要一个更细致的模型来描述每位作者使用 *by* 的倾向。我们需要精确回答以下这类问题：如果我们从麦迪逊的著作中随机抽取1,000词，我们有多大概率在其中找到六个 *by* 的实例？找到超过十二个实例的概率有多大？找到四十个或更多实例会有多么令人惊讶？

#### 负二项分布

我们需要一个足够有表现力的模型来回答所有这些问题。这个模型必须能够说明，从一位作者已知的文章中随机抽取1,000词，找到 *x* 个 *by* 实例的概率是一个特定的概率值。用符号表示，我们将使用符号 *X* 表示从一篇文章中随机抽取1,000词并报告 *by* 实例数量的“实验”，并用小写 *x* 表示该实验的一个具体实现。这让我们可以写作 *p* = Pr(*X* = *x*|*H*) = *f*(*x*)，表示在文本由汉密尔顿所写的前提下，观察到每1,000词 *x* 个 *by* 词元的速率的概率。无论我们选择什么函数 *f* 来建模 *X*（称为*随机变量*），它都需要遵守概率公理。例如，根据公理1，它报告的概率值不能小于零或大于一。有许多函数（称为“概率质量函数”）可以完成这项任务。有些函数在捕捉我们观察到的（或确信会观察到的）*by* 频率变异性方面，会比其他函数更忠实。也就是说，有些函数能更好地对齐我们在给定汉密尔顿是作者的情况下，对观察到相关 *by* 频率的信念程度。候选分布包括泊松分布、二项分布和负二项分布。我们将遵循 Mosteller 和 Wallace 的做法，使用负二项分布。

如果一个*随机变量* *X* 服从参数为 *α* 和 *β* 的负二项分布，则：

$$\text{Pr}(X = x \mid \alpha, \beta) = \binom{x + \alpha - 1}{\alpha - 1} \left( \frac{\beta}{\beta + 1} \right)^{\alpha} \left( \frac{1}{\beta + 1} \right)^{x}$$

> Mosteller 和 Wallace 详细阐述了他们选择负二项分布的理由（Mosteller and Wallace 1964, 28–35）。

概率论导论 • 217

> **旁注**

随机变量被定义为一个从样本空间映射到实数的函数。一个随机变量 X，用于表示抛硬币是否落在“正面”，将与样本空间 $S = \{H, T\}$ 相关联，其中 $H$ 和 $T$ 表示抛硬币的两种可能结果（$H$ 表示“正面”，$T$ 表示“反面”）。这些可能的结果中的每一个都与一个概率相关联。在这种情况下，$\Pr(H)$ 和 $\Pr(T)$ 可能都等于 0.5。随机变量 $X$ 取数值；这里，如果随机实验（即“抛硬币”）的结果是 $H$，则 $X$ 取值为 1，否则随机变量取值为 0。也就是说，我们观察到 $X=1$ 当且仅当随机实验的结果是 $H$。与样本空间相关联的概率函数 $\Pr$ 诱导出一个与 $X$ 相关联的概率函数，我们可以写作 $\Pr_{X}$。这个函数必须满足概率公理。用符号表示，可写作 $\Pr_{X}(X=x_{i}) = \Pr(\{s_{j} \in S : X(s_{j})=x_{i}\})$（Casella and Berger 2001, section 1.1–1.4）。

这个函数 $\Pr(X=x \mid \alpha, \beta)$ 是一个概率质量函数（缩写为“pmf”）。<sup>8</sup> 如果一个随机变量遵循此分布，我们也可以写作 $X \sim \text{NegBinom}(\alpha, \beta)$，并说 $X$ 服从负二项分布。给定一个由此类随机变量抽取的序列，我们会发现该序列的均值为 $\frac{\alpha}{\beta}$，方差为 $\frac{\alpha}{\beta^{2}}(\beta+1)$。<sup>9</sup> 从上述负二项 pmf 推导这些结果是大多数概率课程和入门教科书涵盖的内容。

例如，如果 $X \sim \text{NegBinom}(5, 1)$，那么根据上述 pmf，观察到 $X=6$ 的概率约为 10%。观察到 $X=14$ 的概率则低得多，为 0.5%。我们可以通过将上述负二项 pmf 转换为 Python 代码来验证这些计算。以下函数 `negbinom_pmf()` 使用了一个可能不熟悉的函数 `scipy.special.binom(a, b)`，该函数如其名所示，计算二项式系数 $\binom{a}{b}$。

```python
import scipy.special

def negbinom_pmf(x, alpha, beta):
    """Negative binomial probability mass function."""
    # In practice this calculation should be performed on the log
    # scale to reduce the risk of numeric underflow.
    return (scipy.special.binom(x + alpha - 1, alpha - 1) *
            (beta / (beta + 1))**alpha * (1 / (beta + 1))**x)
```

<sup>8</sup> 当处理连续随机变量时，我们需要“概率密度函数”或“pdfs”。然而，处理这些函数需要额外注意，因为一个点的概率总是为零——就像物理对象在一点的质量也为零一样。

<sup>9</sup> 负二项分布的参数化遵循 Gelman 等人 (2003) 描述的参数化方法。Mosteller 和 Wallace 使用了不同的负二项分布参数化方法。参数化的选择不影响结果。

```python
print('Pr(X = 6):', negbinom_pmf(6, alpha=5, beta=1))
print('Pr(X = 14):', negbinom_pmf(14, alpha=5, beta=1))
```

```
Pr(X = 6): 0.1025390625
Pr(X = 14): 0.00583648681640625
```

关于离散分布和概率质量函数的进一步讨论，对于理解负二项分布作为工具提供上述问题答案的直接用处并非必要。通过适当选择参数 α 和 β，负二项分布（及其相关的概率质量函数）能够为具有我们感兴趣形式的问题提供精确答案，例如以下问题：汉密尔顿所著的1000词文章中包含六个 *by* 实例的可能性有多大？此外，负二项分布可以为这类问题提供看似合理的答案，其中合理性是根据我们的信念程度来定义的。

答案与我们关于 *by* 合理频率的信念相符程度，取决于参数 α 和 β 的选择。找到合适的参数并不困难，如下图所示。图中显示了从汉密尔顿文章中观察到的 *by* 频率，以及从三种不同参数设置的负二项分布中模拟出的频率。我们如何得到这些精确的参数设置将在附录中讨论（见 6.5.2）。

图 6.4 中的第一个图将展示我们在汉密尔顿（无争议的）文章中观察到的 *by* 频率的经验分布。这些观察到的频率是我们关于汉密尔顿使用 *by* 倾向的所有信息，因此我们将选择一个大致表达相同信息的负二项分布。

```python
df_known[df_known['AUTHOR'] == 'HAMILTON']['by'].plot.hist(
    range=(0, 35), density=True, rwidth=0.9)

df_known[df_known['AUTHOR'] == 'HAMILTON']['by'].describe()
```

```
count    51.00
mean      7.02
std       4.93
min       1.00
25%       5.00
50%       6.00
75%       9.00
max      34.00
```

现在我们知道我们要找什么——一个在1到10之间有大量概率质量，且对大于40的观测值支持极少的分布——我们可以查看各种负二项分布，看看是否有合适的



作为对我们关于汉密尔顿在1787年左右使用*by*一词倾向的信念程度的近似（参见图6.5）。

```python
import itertools
import matplotlib.pyplot as plt

x = np.arange(60)
alphas, betas = [5, 6.5, 12, 16], [1.5, 0.5, 0.7]
params = list(itertools.product(alphas, betas))
pmfs = [negbinom_pmf(x, alpha, beta) for alpha, beta in params]

fig, axes = plt.subplots(4, 3, sharey=True, figsize=(10, 8))
axes = axes.flatten()

for ax, pmf, (alpha, beta) in zip(axes, pmfs, params):
    ax.bar(x, pmf)
    ax.set_title(fr'$\alpha$ = {alpha}, $\beta$ = {beta}')
plt.tight_layout()
```

参数为 $\alpha = 5$ 和 $\beta = 0.7$ 的模型，是（视觉上）与经验分布相似的模型之一。事实上，如果我们接受 $NegBinom(5, 0.7)$ 作为对汉密尔顿使用*by*一词的信念程度建模，那么该分布有一个吸引人的特点：它预测的*by*一词平均使用率与我们在语料库中汉密尔顿论文里观察到的相同。我们可以通过从该分布中模拟抽样，并将我们采样值的汇总统计量与我们目前遇到的观察结果进行比较来验证这一点。

```python
def negbinom(alpha, beta, size=None):
    """Sample from a negative binomial distribution.

    Uses `np.random.negative_binomial`, which makes use of a
    different parameterization than the one used in the text.
    """
    n = alpha
    p = beta / (beta + 1)
    return np.random.negative_binomial(n, p, size)
```

```python
samples = negbinom(5, 0.7, 10000)
# 将样本放入pandas Series中，以便计算汇总统计量
pd.Series(samples).describe()
```

```
count    10,000.00
mean          7.08
std           4.12
min           0.00
25%           4.00
```

图6.6. *by*一词在麦迪逊论文中的观察相对频率。

```
+   50%    6.00
75%    9.00
max    29.00
```

具有固定参数的负二项分布——上述代码块中使用了 α=5 和 β=0.7——就像一个能回答我们问题的“神谕”。对于有争议论文中观察到的任何*by*使用率，我们都可以回答这个问题：“假设汉密尔顿是有争议论文的作者，观察到*by*使用率为x的概率是多少？”答案是固定α和β值下的 Pr(X=x|α,β)，这是我们可以直接用 negbinom_pmf(x, alpha, beta) 函数计算出的结果。既然我们有了一种在假设汉密尔顿是作者的前提下计算*by*使用概率的方法，我们就可以计算一个量，它扮演着与前一节 Pr(E|H) 相同的角色。这将使我们能够利用贝叶斯规则来计算在给定论文中观察到的*by*使用率的情况下，我们对汉密尔顿是有争议论文作者这一主张的信念程度。

现在让我们考虑麦迪逊使用*by*一词的一些合理模型。为了使用贝叶斯规则，我们需要能够表征在假设麦迪逊是作者的情况下，不同*by*使用率的可能性有多大。

```python
df_known[df_known['AUTHOR'] == 'MADISON']['by'].plot.hist(
    density=True,
    rwidth=0.9,
    range=(0, 35) # 与汉密尔顿相同的尺度
)
```

```python
x = np.arange(60)
alphas, betas = [100, 50, 28, 10], [23, 4, 1.3]
params = list(itertools.product(alphas, betas))
pmfs = [negbinom_pmf(x, alpha, beta) for alpha, beta in params]

fig, axes = plt.subplots(4, 3, sharey=True, figsize=(10, 8))
axes = axes.flatten()

for ax, pmf, (alpha, beta) in zip(axes, pmfs, params):
    ax.bar(x, pmf)
    ax.set_title(fr'$\alpha$ = {alpha}, $\beta$ = {beta}')
plt.tight_layout()
```

如果 $\alpha$ 为50，$\beta$ 为4，该模型与麦迪逊论文中*by*使用率的经验分布相似。大多数值介于5到25之间，负二项分布的理论均值与经验均值相近。将这两种（理想化的）*by*使用模型与我们在已知作者的论文中观察到的*by*使用率进行比较（参见图6.8）。

```python
authors = ('HAMILTON', 'MADISON')
alpha_hamilton, beta_hamilton = 5, 0.7
alpha_madison, beta_madison = 50, 4
```

#### 汉密尔顿 vs. 麦迪逊（观察值）

#### 汉密尔顿 vs. 麦迪逊（模型）

图6.8. 两种（理想化的）*by*使用模型与我们在已知作者的论文中观察到的*by*使用率的比较。

```python
# 观察值
fig, axes = plt.subplots(2, 1, sharex=True, sharey=True)
df_known.groupby('AUTHOR')['by'].plot.hist(
    ax=axes[0],
    density=True,
    range=(0, 35),
    rwidth=0.9,
    alpha=0.6,
    title='Hamilton v. Madison (observed)',
    legend=True)

# 模型
simulations = 10000
for author, (alpha, beta) in zip(authors, [(alpha_hamilton, beta_hamilton),
                                            (alpha_madison, beta_madison)]):
    pd.Series(negbinom(alpha, beta, size=simulations)).plot.hist(
        label=author,
        density=True,
        rwidth=0.9,
        alpha=0.6,
        range=(0, 35),
        ax=axes[1])
axes[1].set_xlim((0, 40))
axes[1].set_title('Hamilton v. Madison (model)')
axes[1].legend()
plt.tight_layout()
```

有了负二项分布作为我们对每位作者使用*by*一词信念程度的粗略模型，我们就具备了使用贝叶斯规则并评估在有争议论文中观察到给定*by*使用率应如何说服我们汉密尔顿或麦迪逊是作者的可能性所需的一切。

假设我们面对一篇有争议的论文，观察到*by*一词每1,000个词出现14次——这正是第57篇论文中观察到的使用率。对已知作者论文使用率的简单观察告诉我们，对于汉密尔顿来说，14次的*by*使用率相当高（在我们的样本中平均为每1,000词9次）；14次更接近麦迪逊的预期使用率。因此我们应该预期，贝叶斯规则所建议的计算将增加支持麦迪逊的几率。与之前一样，使用 Pr(H) = Pr(¬H) = 0.5，我们使用负二项分布的概率质量函数来计算在汉密尔顿撰写的论文中观察到每1,000词出现14次的*by*的概率，以及在麦迪逊撰写的论文中观察到每1,000词出现14次的*by*的概率（这些概率类似于前一节的 Pr(E|H) 和 Pr(E|¬H)）。我们将用 *X* 而不是 *E* 来表示观察到的*by*使用率。所以 Pr(X = 14|H) = Pr(X = 14|α<sub>Hamilton</sub>, β<sub>Hamilton</sub>) = 0.022 且 Pr(X = 14|¬H) = Pr(X = 14|α<sub>Madison</sub>, β<sub>Madison</sub>) = 0.087。我们找到这些值的方法是使用上面定义的 negbinom_pmf() 函数。

```python
likelihood_hamilton = negbinom_pmf(14, alpha_hamilton, beta_hamilton)
print(likelihood_hamilton)

0.021512065936254765

likelihood_madison = negbinom_pmf(14, alpha_madison, beta_madison)
print(likelihood_madison)

0.08742647980678281
```

```math
Pr(H|X = 14, \hat{\theta}) = \frac{\text{Pr}(X = 14|H)\text{Pr}(H)}{\text{Pr}(X = 14|H)\text{Pr}(H) + \text{Pr}(X = 14|\neg H)\text{Pr}(\neg H)}
= \frac{\text{Pr}(X = 14|\alpha_{Hamilton}, \beta_{Hamilton})\text{Pr}(H)}{\text{Pr}(X = 14|\alpha_{Hamilton}, \beta_{Hamilton})\text{Pr}(H) + \text{Pr}(X = 14|\alpha_{Madison}, \beta_{Madison})\text{Pr}(\neg H)}
\approx \frac{(0.02)(0.5)}{(0.02)(0.5) + (0.08)(0.5)}
\approx 0.2
```

```python
pr_hamilton = likelihood_hamilton * 0.5 / (likelihood_hamilton * 0.5 + likelihood_madison * 0.5)
print(pr_hamilton)

0.19746973662561154
```

在上面的代码中，我们使用了*似然*这一术语来表示给定假设下证据的概率，即 Pr(E|H)。

贝叶斯规则告诉我们如何更新我们对于汉密尔顿是否撰写了这篇假设有争议论文的信念，我们只知道该论文中*by*实例的出现率是每1,000词14次。在这种情况下，结果不利于汉密尔顿是作者，大约以4比1的几率支持麦迪逊。未知论文中*by*的使用率只是我们在评估为“汉密尔顿撰写了第52号论文”这一主张赋予多少可信度时可能考虑的一条证据。莫斯泰勒和华莱士在其分析中考虑了三十个词的使用率（*by*属于“句末词”组）（莫斯泰勒和华莱士 1964, 67–68）。

### 6.4 延伸阅读

本章介绍了贝叶斯推断，这是从经验中学习的一种技术。在众多从观察中学习的方法中，贝叶斯推断提供了一个具体的方案，使用概率来描述信念程度，并基于观察来更新信念程度。贝叶斯推断的另一个吸引人的特点是其通用性。只要我们能够描述我们对事件发生的先验信念程度，以及描述在各种关于该事件的假设下某些观察结果的可能性，贝叶斯规则就为我们提供了一个在考虑观察后更新我们对事件发生的信念程度的方案。回顾我们最后结束的例子，贝叶斯推断为我们提供了一种有原则的方法，来得出“麦迪逊（而非汉密尔顿）撰写了《联邦党人文集》第62篇的可能性极大”的主张，这是基于在第62篇论文中观察到的词语使用率。这是1950年之前写作的历史学家无法证实的主张。多亏了贝叶斯推断以及莫斯泰勒和华莱士的工作，支持这一主张的证据和程序对所有对这一有争议作者身份案例感兴趣的人来说都是可及的。

关于与本章相关的核心背景阅读，我们推荐格兰斯坦德和斯内尔（2012）的著作，该书提供了离散和连续概率的导论。他们的书由美国数学学会出版，可在 https://math.dartmouth.edu/~prob/prob/prob.pdf 在线获取。对于那些对与本章讨论主题相关的延伸阅读感兴趣的人，我们推荐一本关于贝叶斯推断的入门教材。那些精通单变量微积分和概率的人会发现霍夫（2009）的书很有帮助。虽然霍夫（2009）使用R编程语言进行计算和可视化结果，但所提供的代码可以轻松地翻译成Python。

#### 练习

##### 简易题

1.  以下哪个术语用于表示先验信念？ (a) Pr(E|H), (b) Pr(H|E), 或者 (c) Pr(H)。



### 6.5 附录

#### 6.5.1 贝叶斯法则

为了推导贝叶斯法则，我们首先从概率的第三条公理开始：

$$ \Pr(A \text{ and } B|C) = \Pr(B|C)\Pr(A|BC). $$

如果我们让 $C$ 代表一个包含所有可能事件的事件（$A$ 和 $C = A$），那么关于条件概率可以有一个更简单的表述：

$$ \Pr(A|B) = \frac{\Pr(A \text{ and } B)}{\Pr(B)} $$

将 $A$ 和 $B$ 分别替换为 $H_j$ 和 $E$，我们得到了贝叶斯法则的初始形式：

$$ \Pr(H_j|E) = \frac{\Pr(E \text{ and } H_j)}{\Pr(E)} = \frac{\Pr(H_j|E)\Pr(E)}{\Pr(E)} $$

分母 $\Pr(E)$ 可以通过使用边缘概率规则展开：${}^{11}$

$$ \Pr(E) = \sum_{k=1}^K \Pr(E \text{ and } H_k) = \sum_{k=1}^K \Pr(E|H_k)\Pr(H_k) $$

将初始表述中的 $\Pr(E)$ 替换掉，我们得到最终、熟悉的贝叶斯法则形式：

$$ \Pr(H_j|E) = \frac{\Pr(E|H_j)\Pr(H_j)}{\sum_{k=1}^K \Pr(E|H_k)\Pr(H_k)} $$

${}^{11}$ 离散随机变量的边缘概率规则如下：$\Pr(X=x) = \sum_{y \in \mathcal{Y}} \Pr(X=x, Y=y) = \sum_{y \in \mathcal{Y}} \Pr(X=x|Y=y)\Pr(Y=y)$，其中 $\mathcal{Y}$ 是 $Y$ 可能取值的集合。用文字表述，边缘概率规则告诉我们，如果我们知道联合分布 $\Pr(X=x, Y=y)$，如何计算边缘分布 $\Pr(X=x)$。（根据概率的第三条公理，我们可以观察到 $X$ 和 $Y$ 的联合分布等于给定 $Y$ 的条件下 $X$ 的条件分布乘以 $Y$ 的边缘分布，即 $\Pr(X=x|Y=y)\Pr(Y=y)$。）

#### 6.5.2 拟合负二项分布

找到使抽样概率（作为 $\alpha$ 和 $\beta$ 的函数）最大化的 $\alpha$ 和 $\beta$ 值是棘手的。在已知样本均值 $\bar{x}$ 和 $\alpha$ 值的情况下，使抽样概率（作为 $\beta$ 的函数）最大化的 $\beta$ 值可以通过求函数的临界点来找到。（答案是 $\hat{\beta} = \frac{\alpha}{\bar{x}}$，推导过程留给读者作为练习。）找到一个良好的 $\alpha$ 值具有挑战性。这里阻力最小的路径是数值优化。幸运的是，SciPy 包带有一个通用的优化函数，该函数往往可靠且需要最小的配置：

```
# `x` 是汉密尔顿“by”一词的使用频率（每1,000词）样本
x = np.array([13, 6, 4, 8, 16, 9, 10, 7, 18, 10, 7, 5, 8, 5, 6, 14, 47])
pd.Series(x).describe()
```
```
count    17.00
mean     11.35
std      10.02
min       4.00
25%       6.00
50%       8.00
75%      13.00
max      47.00
```
```
import scipy.optimize
import scipy.special

# 函数 `negbinom_pmf` 在文本中已定义。
```
```
def estimate_negbinom(x):
    """Estimate the parameters of a negative binomial distribution.

    Maximum-likelihood estimates of the parameters are calculated.
    """

    def objective(x, alpha):
        beta = alpha / np.mean(x)  # beta的最大似然估计有闭式解
        return -1 * np.sum(np.log(negbinom_pmf(x, alpha, beta)))

    alpha = scipy.optimize.minimize(
        lambda alpha: objective(x, alpha),
        x0=np.mean(x),
        bounds=[(0, None)],
        tol=1e-7).x[0]
    return alpha, alpha / np.mean(x)
```
```
alpha, beta = estimate_negbinom(x)
print(alpha, beta)
2.9622181810843915 0.2609207724271226
```

# 第7章

## 用地图叙事

### 7.1 引言

本章讨论在Python中绘制地理地图的一些基本技术。人文和社会科学领域的学者早已认识到地图作为一种熟悉且富有表现力的媒介，在诠释、解释和传播学术工作方面的价值。当我们分析的对象与发生在地球表面或附近的事件相关联时，这些对象通常可以与真实坐标（即经纬度对）相关联。当拥有这样的坐标对时，一项常见的任务是评估它们之间是否存在有趣的空间模式。通常，经纬度对会附带某种时间戳，指示事件发生的时间或日期。当有此类时间戳时，事件通常可以按顺序在地图上可视化。本章概述了在地图上以这种方式展示事件叙事所需的基本步骤。

作为我们的研究对象，我们将探索一个记录了美国内战（1861-1865年）384场重要战役的数据集，该数据集由美国政府收集，具体是美国战场保护计划的一部分——内战遗址咨询委员会（CWSAC）。¹ 除了介绍在地理地图上绘制数据的一些最重要概念外，本章的目标是利用叙事地图技术来理解内战的一些重要历史事件和发展。特别是，我们将关注战争的*轨迹*，并展示战争的两个主要对手——联邦军队和邦联军队——之间的力量平衡是如何在地理和时间维度上发生变化的。

本简短章节的其余部分结构如下：与任何其他数据分析一样，我们将在第7.2节开始加载、清理和探索我们的数据。随后，我们将演示如何绘制简单的

> ¹ 此类自由获取且精心整理的数据的存在本身值得一提。战争，特别是那些与民族认同相关的战争，往往有很好的文献记录。就美国而言，军事冲突仍然使其区别于其他发达经济体。该国在2000年代入侵了两个国家，并在多个国家持续进行军事行动。美国政府在军事上的花费超过世界上任何其他国家。

2. 以下哪个术语用于描述在给定假设下观察结果的可能性？(a) Pr(E|H), (b) Pr(E), 或 (c) Pr(H|E)。

3. 回顾本章引言中关于品钦的例子。假设我们改进了我们的文体学测试，将小说正确识别为品钦所写的概率从90%提高到99%。假阳性率也降低了，现在等于0.1%。小说是品钦所写的概率仍然是0.001%。假设另一篇文本通过了我们的文体学测试。该文本是品钦所写的概率是多少？

4. 莫斯特勒和华莱士以每1,000词的频率来描述麦迪逊和汉密尔顿的用词。虽然大多数文章更长——通常在2,000到3,000词之间——但假设每篇文档都是1,000词，并包含固定数量的目标词，这使我们能够比较不同长度的文本。在这种情况下，四舍五入引入的误差不会产生重大影响。¹⁰ 计算 *upon*、*the* 和 *enough* 的每1,000词频率。

## 中等难度

莫斯特勒和华莱士在开始调查有争议的《联邦党人文集》文章的作者时，重点关注了少数几个词，通过仔细阅读文章，他们发现这些词具有独特性：*while*、*whilst*、*upon*、*enough*。关注 *enough* 这个词。假设你正要检查一篇有争议的文章，看看 *enough* 是否出现。

- 1. 在麦迪逊的文章中，*enough* 这个词至少出现过多少次？在汉密尔顿的文章中，这个词至少出现过多少次？
- 2. 确定你认为可信的 Pr(H)、Pr(E|H) 和 Pr(E|¬H) 的值。（这里的 Pr(E|H) 是指当作者是汉密尔顿而非麦迪逊时，*enough* 一词出现在有争议文章中的概率。）
- 3. 假设你得知 *enough* 出现在有争议的文章中。你对作者的看法如何改变？

##### 挑战性

- 1. 考虑 *of* 一词在已知作者身份文本中的出现频率。如果你使用二项分布（而非负二项分布）来建模每位作者使用 *of* 一词（以每1,000词的频率表示），你会为汉密尔顿关联的参数 θ 赋予什么值？为麦迪逊呢？
- 2. 使用上面选择的参数值，假设你观察到一篇有争议的文章中 *of* 的频率是每1,000词8次。这是否构成支持麦迪逊是作者的证据，还是支持汉密尔顿是作者的证据？

¹⁰ 每篇文章不是1,000词的序列。一篇文章是固定长度的词序列（假设我们可以就分词规则达成一致）。麦迪逊和汉密尔顿的写作样本平均长度约为2,000词，而目标词是常见词，因此这种偏离我们已知事实的做法所造成的后果将是有限的。



#### 冷港战役

**其他名称：** 第二次冷港战役

**地点：** 汉诺威县

**战役：** 格兰特陆路战役（1864年5月至6月）

**日期：** 1864年5月31日至6月12日

**主要指挥官：** 中将尤利西斯·S·格兰特和少将乔治·G·米德 [联邦军]；将军罗伯特·E·李 [邦联军]

**参战兵力：** 总计170,000人（联邦军108,000人；邦联军62,000人）

**估计伤亡：** 总计15,500人（联邦军13,000人；邦联军2,500人）

**战役描述：** 5月31日，谢里登的骑兵夺取了旧冷港的关键十字路口。6月1日清晨，谢里登的部队主要依靠他们新的连发卡宾枪和浅壕沟，击退了邦联步兵的进攻。邦联援军从里士满和托托波托莫伊溪战线赶来。6月1日晚些时候，联邦第六军团和第十八军团抵达冷港，并对邦联工事发起进攻，取得了一些成功。到6月2日，双方军队都已进入战场，形成了一条从贝塞斯达教堂延伸到奇克哈莫尼河的七英里战线。6月3日黎明，第二军团和第十八军团，随后是第九军团，沿贝塞斯达教堂-冷港战线进攻，在所有地点都遭到惨重伤亡。格兰特在他的回忆录中评论说，这是他希望自己从未下令发动的唯一一次进攻。双方军队在这些战线上对峙，直到6月12日夜间，格兰特再次向他的左翼推进，向詹姆斯河进发。6月14日，第二军团在威尔科克斯渡口乘船渡河。6月15日，其余部队开始在韦亚诺克一座2200英尺长的浮桥上渡河。格兰特放弃了通往里士满的防御严密的进路，试图迅速将他的军队转移到河的南岸，以威胁彼得斯堡。

**战役结果：** 邦联军胜利

**CWSAC参考编号：** VA062

**保护优先级：** 1.1（A类）

**国家公园单位：** 里士满国家战场公园

图7.1. CWSAC对冷港战役的摘要。
*来源：* 国家公园管理局，https://web.archive.org/web/20170509065005/ https://www.nps.gov/abpp/battles/va062.htm.

使用Cartopy包绘制地理地图，这是Python在地理空间数据处理和分析方面（正在成为）的标准工具（第7.3节）。因此，在第7.5节中，我们将运用这些初步步骤和技术来绘制美国内战的发展进程。最后一节提供了一些额外阅读材料的建议。

### 7.2 数据准备

此处使用的数据收集自美国内战遗址咨询委员会²网站；图7.1显示了冷港战役³页面的截图，该战役涉及170,000人。内战遗址咨询委员会的数据被Arnold (2018)进一步整理成一个csv文件⁴。我们将首先查看Arnold整理的表格中的冷港战役：

```python
import pandas as pd

df = pd.read_csv(
    'data/cwsac_battles.csv', parse_dates=['start_date'], index_col=0)
df.loc[df['battle_name'].str.contains('Cold Harbor')].T
```

| 字段 | 值 |
|---|---|
| battle | VA062 |
| url | http://www.nps.gov/abpp/battles/va062.htm |
| battle_name | 冷港战役 |
| other_names | 第二次冷港战役 |
| state | VA |
| locations | 汉诺威县，弗吉尼亚州 |
| campaign | 格兰特陆路战役 [1864年5月-6月] |
| start_date | 1864-05-31 00:00:00 |
| end_date | 1864-06-12 |
| operation | 0 |
| assoc_battles | NaN |
| results_text | 邦联军胜利 |
| result | 邦联 |
| forces_text | 总计170,000人（联邦军108,000人；邦联军62,000人） |
| strength | 170,000.00 |
| casualties_text | 总计15,500人（联邦军13,000人；邦联军2,500人） |
| casualties | 15,500.00 |
| description | 5月31日，谢里登的骑兵夺取了... |
| preservation | 1.1 |
| significance | A |
| strength_mean | 170,000.00 |
| strength_var | 166,666.67 |

对于每场战役，数据集提供了一个日期（我们将使用start_date列）和至少一个地点。例如，对于冷港战役，提供的地点是弗吉尼亚州汉诺威县。数据集中的地点名称就像英语地点描述一样精确。很多时候，数据集包含诸如列克星敦之类的地点名称，这些名称并不能指向一个地点——甚至不是少数几个地点——在北美。因为这里使用的地点名称是精确的，所以很容易为指定的地点找到合适的经纬度对——甚至是一系列描述边界多边形的经纬度对。例如，可以将弗吉尼亚州汉诺威县与一个描述该行政区的多边形相关联。⁵ 这个特定多边形的中心位于纬度37.7，经度-77.4。

有几种在线服务，给定一个地点名称（如弗吉尼亚州汉诺威县），会提供与该名称相关的经纬度。这些服务被称为“地理编码”服务。访问这些服务的程序各不相同。其中一种服务已被用于对location列中的所有地名进行地理编码。⁶ 这种地理编码产生的映射自然地表达为一个Python字典。以下代码块从其序列化形式加载此字典，并将每场战役的地点的经纬度对添加到战役表df中。

```python
import pickle
import operator

with open('data/cwsac_battles_locations.pkl', 'rb') as f:
    locations = pickle.load(f)

# 首先，排除2场（共384场）未与指定地点关联的战役
df = df.loc[df['locations'].notnull()]

# 其次，提取与战役关联的第一个地点名称。
# （持续数天的战役通常与多个（附近的）地点相关联。）
df['location_name'] = df['locations'].str.split(';').apply(
    operator.itemgetter(0))

# 最后，将纬度（lat）和经度（lon）添加到每一行
df['lat'] = df['location_name'].apply(lambda name: locations[name]['lat'])
df['lon'] = df['location_name'].apply(lambda name: locations[name]['lon'])
```

在将每场战役与一个地点关联起来之后，我们可以通过展示战争中一些更著名的战役来检查我们的工作。由于许多最著名的战役也是最血腥的，我们可以按记录伤亡人数显示前三场战役：

```python
columns_of_interest = [
    'battle_name', 'locations', 'start_date', 'casualties', 'lat', 'lon',
    'result', 'campaign'
]
df[columns_of_interest].sort_values('casualties', ascending=False).head(3)
```

| battle | battle_name | locations | start_date | casualties | lat | lon | result | campaign |
|---|---|---|---|---|---|---|---|---|
| PA002 | 葛底斯堡战役 | 亚当斯县，宾夕法尼亚州 | 1863-07-01 | 51,000.00 | 39.87 | -77.22 | 联邦 | 葛底斯堡战役 [1863年6月-7月] |
| GA004 | 奇克莫加战役 | 卡图萨县，佐治亚州；沃克县，佐治亚州 | 1863-09-18 | 34,624.00 | 34.90 | -85.14 | 邦联 | 奇克莫加战役 [1863年8月-9月] |
| VA048 | 斯波特瑟尔韦尼亚县府战役 | 斯波特瑟尔韦尼亚县，弗吉尼亚州 | 1864-05-08 | 30,000.00 | 38.18 | -77.66 | 未分胜负 | 格兰特陆路战役 [1864年5月-6月] |

一切看起来都正确。葛底斯堡和斯波特瑟尔韦尼亚县府的战役大致位于同一经度线上，这符合我们的预期。现在我们可以将这些战役绘制在美国地图上。

### 7.3 投影与底图

在我们能够在当今美国地图上直观地识别一个地点之前，我们需要一张二维地图。因为美国内战，像所有其他战争一样，并不是发生在一个二维表面上，而是发生在一个球形行星的表面上，所以我们需要首先确定一个将球面一部分表示在二维平面上的程序。有无数种方法可以将球面一部分扭曲成二维。⁷ 一旦感兴趣的三维表面被“展平”成二维，我们需要从中挑选一个特定的矩形作为我们的地图。这个过程通常涉及选择一些比基于二维可视化工作经验可能预期的更多的参数。例如，除了在二维中指定矩形所需的两个点之外，我们还需要固定几个特定于投影的参数。幸运的是，当人们感兴趣的地区是熟悉的地理区域（如与美国大陆相关的陆地）时，这些参数有合理的默认选择。我们在此采用的广泛使用的投影称为“兰伯特保形圆锥投影”⁸。

一旦我们有了投影和边界矩形，我们将首先绘制我们感兴趣的陆地，以及任何感兴趣的政治边界。由于陆地和政治边界往往会随时间变化，有广泛的数据可供选择。这些数据以多种格式存在。一种广泛使用的格式是“shapefile”格式。使用shapefile格式的数据可以通过文件使用的扩展名来识别。一个shapefile由至少三个独立的文件组成，这些文件使用以下扩展名：.shp（要素几何）、.shx（要素索引）和.dbf（每个形状的属性）。熟悉关系数据库的人可能会理解其大致概念：一个由三个通过...链接在一起的表组成的数据库。

---
² https://web.archive.org/web/20170430064531/https://www.nps.gov/abpp/battles/bystate.htm.
³ 一场涉及170,000人的战役。
⁴ https://web.archive.org/web/20170430064531/https://www.nps.gov/abpp/battles/bystate.htm.
⁵ https://en.wikipedia.org/wiki/Hanover_County,_Virginia.
⁶ 随本书附带的文件fetch_battle_lat_lon.py包含用于对当前数据集执行此任务的代码。
⁷ 最广泛使用的投影是Web Mercator。⁸ 然而，需要强调的是，这种投影也受到地理学家的广泛鄙视，因为它假设地球是一个球体而不是椭球体。
⁸ https://en.wikipedia.org/wiki/Lambert_conformal_conic_projection.



![](img/cae2854033051047b827a2ff337bc3c4_248_0.png)

图7.2. 展示美国内战发生区域的地理地图。

通用索引。我们将使用美国政府提供的一份shapefile文件，该文件恰好随Matplotlib库一同分发。下面的代码块将创建一个底图，显示我们感兴趣的美国区域（参见图7.2）。

```python
import matplotlib.pyplot as plt
import cartopy.crs as ccrs
import cartopy.io.shapereader as shapereader
from cartopy.feature import ShapelyFeature

# Step 1: Define the desired projection with appropriate parameters
# Lambert Conformal Conic (LCC) is a recommended default projection.
# We use the parameters recommended for the United States described
# at http://www.georeference.org/doc/lambert_conformal_conic.htm :
# 1. Center of lower 48 states is roughly 38°, -100°
# 2. 32° for first standard latitude and 44° for the second latitude

projection = ccrs.LambertConformal(
    central_latitude=38,
    central_longitude=-100,
    standard_parallels=(32, 44))

# Step 2: Set up a base figure and attach a subfigure with the
# defined projection
fig = plt.figure(figsize=(8, 8))
m = fig.add_subplot(1, 1, 1, projection=projection)
# Limit the displayed to a bounding rectangle
m.set_extent([-70, -100, 40, 25], ccrs.PlateCarree())

# Step 3: Read the shapefile and transform it into a ShapelyFeature
shape_feature = ShapelyFeature(
    shapereader.Reader('data/st99_d00.shp').geometries(),
    ccrs.PlateCarree(),
    facecolor='lightgray',
    edgecolor='white')
m.add_feature(shape_feature, linewidth=0.3)

# Step 4: Add some aesthetics (i.e. no outline box)
m.outline_patch.set_visible(False)
```

确定底图是制作地图最困难的部分。既然我们已经有了底图，那么将地点绘制为点并将文本标签与点关联起来，就与在XY轴上可视化数值数据的形式相同了。在继续之前，让我们先实现一个将地图创建包装到更便捷函数中的过程。下面定义的`civil_war_basemap()`函数使我们能够在一个网格上显示单个或多个底图，这在我们后续的地图叙述中将证明是有用的。

```python
def basemap(shapefile,
            projection,
            extent=None,
            nrows=1,
            ncols=1,
            figsize=(8, 8)):
    f, axes = plt.subplots(
        nrows,
        ncols,
        figsize=figsize,
        dpi=100,
        subplot_kw=dict(projection=projection, frameon=False))
    axes = [axes] if (nrows + ncols) == 2 else axes.flatten()
    for ax in axes:
        ax.set_extent(extent, ccrs.PlateCarree())
        shape_feature = ShapelyFeature(
            shapereader.Reader(shapefile).geometries(),
            ccrs.PlateCarree(),
            facecolor='lightgray',
            edgecolor='white')
        ax.add_feature(shape_feature, linewidth=0.3)
        ax.outline_patch.set_visible(False)
    return f, (axes[0] if (nrows + ncols) == 2 else axes)

def civil_war_basemap(nrows=1, ncols=1, figsize=(8, 8)):
    projection = ccrs.LambertConformal(
        central_latitude=38,
        central_longitude=-100,
        standard_parallels=(32, 44))
    extent = -70, -100, 40, 25
    return basemap(
        'data/st99_d00.shp',
        projection,
        extent=extent,
        nrows=nrows,
        ncols=ncols,
        figsize=figsize)
```

### 7.4 绘制战斗地图

我们将创建的下一张地图显示三场战役的位置：(i) 巴吞鲁日，(ii) 芒福德维尔，和 (iii) 第二次马纳萨斯。这些地点的经纬度已在之前的步骤中添加到了战斗数据框`df`中。为了在我们的底图上绘制这些战斗，我们需要将经纬度坐标对转换为地图投影坐标（以米为单位记录）。以下代码块展示了在通用坐标——嗯，至少是行星范围——的经纬度与特定地图的XY坐标之间进行转换的过程。

```python
# Richmond, Virginia has decimal latitude and longitude:
#     37.533333, -77.466667
x, y = m.transData.transform((37.533333, -77.466667))
print(x, y)

300.0230091310149 1438.2958976923019

# Recover the latitude and longitude for Richmond, Virginia
print(m.transData.inverted().transform((x, y)))

[37.533333 -77.466667]
```

我们关注的三场战役由标识符LA003、KY008和VA026指定。为方便起见，我们构建了一个由这三场战役组成的新数据框：

```python
battles_of_interest = ['LA003', 'KY008', 'VA026']
three_battles = df.loc[battles_of_interest]
```

除了在地图上添加三个点之外，我们还将用标明战役名称的标签来注释这些点。下面的代码块构建了我们将使用的标签：

```python
battle_names = three_battles['battle_name']
battle_years = three_battles['start_date'].dt.year
labels = [
    f'{name} ({year})' for name, year in zip(battle_names, battle_years)
]
print(labels)
```

['Baton Rouge (1862)', 'Munfordville (1862)', 'Manassas, Second (1862)']

注意我们使用了与`start_date`列关联的`year`属性。该属性通过`dt`属性访问。用于文本列的`str`属性“命名空间”是Pandas使用此特定约定的另一个重要案例（参见第4章）。

在下一个代码块中，我们使用这些标签来注释所选战役的位置（参见图7.3）。首先，使用Matplotlib的`scatter()`函数的关键字参数`transform`，我们可以像使用Matplotlib绘制任何值一样来绘制它们。其次，用于添加注释（文本标签）到绘图的函数有多个参数。前三个参数很容易理解：(i) 标签的文本，(ii) 被注释点的坐标，以及 (iii) 文本标签的坐标。直接指定文本标签的坐标在我们这种情况下很困难，因为坐标的单位是米。或者，我们可以使用不同的坐标系来表示从所选点出发的距离（“偏移”）。在这种情况下，我们使用图形设计中熟悉的“点”单位，通过将`textcoords`参数设置为`'offset points'`来实现。

```python
# draw the map
f, m = civil_war_basemap(figsize=(8, 8))
# add points
m.scatter(
    three_battles['lon'],
    three_battles['lat'],
    zorder=2,
    marker='o',
    alpha=0.7,
    transform=ccrs.PlateCarree())
# add labels
for x, y, label in zip(three_battles['lon'], three_battles['lat'], labels):
    # NOTE: the "plt.annotate call" does not have a "transform=" keyword,
    # so for this one we transform the coordinates with a Cartopy call.
    x, y = m.projection.transform_point(x, y, src_crs=ccrs.PlateCarree())
    # position each label to the right of the point
    # give the label a semi-transparent background so it is easier to see
    plt.annotate(
        label,
        xy=(x, y),
        xytext=(10, 0),
        # xytext is measured in figure points,
        # 0.353 mm or 1/72 of an inch
        textcoords='offset points',
        bbox=dict(fc='#f2f2f2', alpha=0.7))
```

¹⁰ 一个点等于0.353毫米或1/72英寸。

![](img/cae2854033051047b827a2ff337bc3c4_252_0.png)

这张地图虽然确实可读，但除了展示三场战役的位置外——而这些战役之间并无直接关联——并没有向我们展示太多信息。因此，作为叙述，这张地图还有很大的改进空间。由于我们的数据将每场战役与开始日期和伤亡人数相关联，我们有机会通过这些数据来叙述战争的发展。在下一节中，我们介绍通过*一系列*地图同时显示这些数据（日期和伤亡人数）的想法。

### 7.5 绘制战争发展地图

与每场战役相关的联邦军和邦联军伤亡人数是最容易添加到地图上的信息。在每个战役位置绘制的圆圈大小可以传达关于伤亡人数的信息。检查图7.3所示三场战役的伤亡情况，我们可以看到伤亡人数差异很大：

|              | battle_name | locations                   | start_date |
|--------------|-------------|-----------------------------|------------|
| battle       |             |                             |            |
| LA003        | Baton Rouge | East Baton Rouge Parish, LA | 1862-08-05 |
| KY008        | Munfordville| Hart County, KY             | 1862-09-14 |



#### 批量处理

```
VA026   Manassas, Second    Prince William County, VA 1862-08-28

 casualties    lat      lon        result \
battle
LA003      849.00  30.54   -91.10          Union
KY008    4,862.00  37.29   -85.88    Confederate
VA026   22,180.00  38.66   -77.43    Confederate

                                        campaign
battle
LA003   Operations Against Baton Rouge [July-August 1862]
KY008   Confederate Heartland Offensive [June-October ...
VA026              Northern Virginia Campaign [August 1862]
```

绘制一个面积与伤亡人数成正比的圆圈，就能达到传达每场战役人员伤亡信息的目的。在这种情况下，圆圈的绝对大小没有意义，但相对大小有意义。例如，芒福德维尔战役的伤亡人数是巴吞鲁日战役的5.7倍，因此圆圈的面积是后者的5.7倍。在使用Matplotlib制作散点图时，无论我们处理的是地图还是常规的二维图，我们都通过参数`s`来指定标记的大小。下面的函数将相关步骤封装成一个函数。为了避免遮挡地图上可见的政治边界，我们使用`alpha`参数使彩色圆圈透明。由于数据集包含一个表示战役军事“结果”的指标（“Confederate”（南方邦联）、“Inconclusive”（未决）或“Union”（联邦）），我们还将根据结果变量的值使用不同颜色的圆圈。与南方邦联胜利相关的战役将用蓝色表示，标记为“未决”的战役用橙色表示，联邦胜利则用绿色表示。地图如图7.4所示。

```python
import itertools
import matplotlib.cm

def result_color(result_type):
    """辅助函数：为战争中的每一方返回一种定性颜色。"""
    result_types = 'Confederate', 'Inconclusive', 'Union'
    # 定性颜色映射，适用于分类数据
    color_map = matplotlib.cm.tab10
    return color_map(result_types.index(result_type))

def plot_battles(lat, lon, casualties, results, m=None, figsize=(8, 8)):
    """在纬度、经度处绘制面积与伤亡人数成正比的圆圈。"""
    if m is None:
        f, m = civil_war_basemap(figsize=figsize)
    else:
        f, m = m
    # 制作一个与伤亡人数成正比的圆圈
    # 除以一个常数，否则圆圈会覆盖地图的大部分区域
    size = casualties / 50
    for result_type, result_group in itertools.groupby(
            zip(lat, lon, size, results), key=operator.itemgetter(3)):
        lat, lon, size, results = zip(*list(result_group))
        color = result_color(result_type)
        m.scatter(
            lon,
            lat,
            s=size,
            color=color,
            alpha=0.8,
            label=result_type,
            transform=ccrs.PlateCarree(),
            zorder=2)
    return f, m
```

```python
lat, lon, casualties, results = (three_battles['lat'],
                              three_battles['lon'],
                              three_battles['casualties'],
                              three_battles['result'])
plot_battles(lat, lon, casualties, results)
plt.legend(loc='upper left')
```

为了在地图上绘制所有战役（而不仅仅是这三场），我们需要确保每场战役都与伤亡数据相关联。我们可以通过检查整个表格并找出伤亡变量为NaN（非数字）值的所有行来实现这一点。选择此类行的最简单方法是使用`Series.isnull()`方法（参见第4章）。使用这个方法，我们可以查看是否有任何战役没有伤亡数据。事实上，有65场这样的战役，其中三场如下所示：

```python
df.loc[df['casualties'].isnull(), columns_of_interest].head(3)
```

| battle | battle_name | locations | start_date | casualties | lat | lon | result |
|---|---|---|---|---|---|---|---|
| AR007 | Chalk Bluff | Clay County, AR | 1863-05-01 | nan | 36.38 | -90.42 | Confederate |
| AR010 | Bayou Forche | Pulaski County, AR | 1863-09-10 | nan | 34.75 | -92.25 | Union |
| AR011 | Pine Bluff | Jefferson County, AR | 1863-10-25 | nan | 34.27 | -91.93 | Union |

在CWSAC网站上查阅几场总伤亡人数未知的战役的完整记录，可以发现这些战役通常是联邦军队伤亡人数较少（< 100人）的小规模战役。总伤亡人数未知是因为邦联军队的伤亡人数未知，*而不是*因为没有关于这些战役的信息。

如果这类战役的数量可以忽略不计，我们可能会倾向于忽略它们。然而，由于这类战役数量很多（382场中有65场，占17%），采取另一种方法似乎是审慎的。根据日期、地点和联邦军队伤亡人数来估计总伤亡人数将是最佳方法。一个合理的次佳方法（也是我们将在此采用的方法）是用一个合理的估计值替换未知值。由于我们可以从伤亡人数未知的战役的文字描述中观察到，它们确实倾向于与少于100名联邦军队伤亡人数相关联，我们可以用一个合理估计的总伤亡人数来替换这些未知值。一个这样的估计是218人伤亡，这个数字与一场相对较小的战役相关联，例如已知伤亡人数的第20百分位数（或0.20分位数）。（一个序列的第20百分位数是指低于该数值的观测值占20%。）这可能是一个适度的高估，但考虑到我们知道没有已知伤亡人数的战役确实涉及了许多伤亡，这肯定比丢弃这些战役更可取。

以下代码块显示了观测伤亡人数的第20百分位数，随后将任何为NaN的伤亡人数替换为该0.20分位数值。

```python
print(df['casualties'].quantile(0.20))
```

```
218.4
```

```python
df.loc[df['casualties'].isnull(
), 'casualties'] = df['casualties'].quantile(0.20)
```

既然我们有了每场战役的伤亡人数，并且有了可视化这些信息的策略，我们可以着手可视化美国内战的时间序列。我们知道内战始于1861年，结束于1865年。通过查看记录每个日历年战役数量的表格，可以大致了解冲突的轨迹。每场战役开始的年份不是我们表格中的一个值，因此我们需要提取它。幸运的是，我们可以通过`year`属性访问整数年份。该属性嵌套在与datetime值列关联的`dt`属性下。有了可访问的年份，我们可以整理一个按年份记录战役数量的表格：

```python
df.groupby(df['start_date'].dt.year).size()
# 或者，df['start_date'].dt.year.value_counts()
```

```
start_date
1861 34
1862 93
1863 95
1864 131
1865 29
```

同样，我们可以整理一个按年份记录所有战役总伤亡人数的表格：

```python
df.groupby(df['start_date'].dt.year)['casualties'].sum()
```

```
start_date
1861 16,828.60
1862 283,871.60
1863 225,211.80
1864 292,779.80
1865 60,369.20
```

这些表格至少提供了战争的大致年表；战争始于1861年，结束于1865年这一点很清楚。通过认识到战争如何依赖于季节，可以获得关于战争轨迹的额外信息。冬季月份（北美的12月、1月和2月）的战役比春季、夏季和秋季要少。许多因素导致了这种依赖性，尤其是在冬季月份在崎岖地形上移动大量士兵、装备和食物的后勤困难。通过将月份添加到我们的数据集中并重新整理按月份显示总伤亡人数的表格，我们可以理解这一点。

```python
df.groupby(df.start_date.dt.strftime('%Y-%m'))['casualties'].sum().head()
```

```
start_date
1861-04          0.00
1861-05         20.00
1861-06        198.00
1861-07      5,555.00
1861-08      3,388.00
```

剩下的就是将这些月度统计数据与地理信息结合起来。为此，我们将绘制一系列月度地图，每张地图显示特定月份发生的战役和相应的伤亡。考虑以下代码块，它运用了本章开发的许多想法和函数。（注意，由于涉及的图表数量众多以及地图生成的高分辨率，此代码可能需要一些时间才能执行。）

```python
import calendar
import itertools

f, maps = civil_war_basemap(nrows=5, ncols=12, figsize=(18, 8))

# 预定义一个日期的可迭代对象。战争始于1861年4月，
# 邦联政府于1865年春天解散。
dates = itertools.product(range(1861, 1865 + 1), range(1, 12 + 1))

for (year, month), m in zip(dates, maps):
    battles = df.loc[(df['start_date'].dt.year == year)
                     & (df['start_date'].dt.month == month)]
    lat, lon = battles['lat'].values, battles['lon'].values
    casualties, results = battles['casualties'], battles['result']
    plot_battles(lat, lon, casualties, results, m=(f, m))
    month_abbrev = calendar.month_abbr[month]
    m.set_title(f'{year}-{month_abbrev}')

plt.tight_layout()
```

这一系列地图如图7.5所示。这些地图清晰地显示了战争的轨迹。战争的结束尤为明显：我们看到1864年夏天之后没有重大的南方邦联胜利。虽然我们知道战争在1865年春天结束，但1864年6月之后普遍的联邦胜利（绿色圆圈）清晰地表明，在战争的最后日子到来之前，战争已经多么不利于南方邦联。这些战役的结果和时间非常重要。林肯在1864年面临连任，而在年初，由于部分原因，竞选非常激烈



### 7.6 延伸阅读

这一简短章节仅仅触及了人文与社会科学中制图应用可能性的表面。我们已经展示了如何使用 Python 库 Cartopy 绘制地理地图。此外，还演示了如何将历史数据叠加到这些地图上，以及随后这些地图如何有助于传达历史叙事。历史地理信息系统（简称 GIS）是一个广泛且快速发展的领域（例如，参见 Gregory 和 Ell 2007；Knowles 和 Hiller 2008）。那些对处理大型地理空间数据集进行严肃工作感兴趣的人，可能会发现需要专用的地理空间软件。用于进行地理空间工作的主要开源软件是 QGIS。<sup>12</sup>

前面展示的一系列地图提供了美国内战整体轨迹的紧凑叙事。缺失了很多。实际上，缺失太多。我们无法了解 1861 年至 1865 年间相互战斗的士兵们的生活。然而，作为一种传达美国政府内战战场咨询委员会<sup>11</sup>网站所包含核心数据的方法，这些地图确实发挥了有用的作用。

> <sup>11</sup> http://acw-battle-data.readthedocs.io/en/latest/resources/cwsac_battles.html.
>
> <sup>12</sup> https://www.qgis.org/.

#### 练习

##### 简单

1.  数据集包含每场战斗军事“结果”的指标（“邦联”、“未决”或“联邦”）。邦联赢得了多少场战斗？联邦军队又赢得了多少场？
2.  如第 7.3 节所述，兰勃特等角圆锥投影只是众多可用地图投影之一。为了感受地图投影之间的差异，尝试使用常见的墨卡托投影<sup>13</sup>绘制内战底图。
3.  在我们的分析中，我们将所有战斗视为同等重要。然而，其中一些战斗比其他战斗发挥了更决定性的作用。Arnold (2018) 提供的数据集使用四类分类系统对每场战斗的重要性进行了分类。<sup>14</sup> 调整代码以绘制月度系列地图，仅绘制重要性等级为 A 的战斗。这如何改变美国内战的整体轨迹？（提示：在要绘制的战斗选择中添加一个条件。）

##### 中等

Evald Tang Kristensen（1843–1929）是丹麦民间故事最重要的收集者之一（Tangherlini 2013）。在他漫长的职业生涯中，他旅行了近 70,000 公里，从 1,800 多个不同的可识别地点（Storm 等人 2017）记录了 4,500 多位故事讲述者的故事。他的日志提供了对其故事收集过程的独特见解，并揭示了民俗研究者所应用方法的有趣方面。在接下来的练习中，我们试图揭示他的一些收集方法。为此，我们使用丹麦地图，可以通过 `denmark_basemap()` 函数显示（见图 7.6）：

```python
def denmark_basemap(nrows=1, ncols=1, figsize=(8, 8)):
    projection = ccrs.LambertConformal(
        central_latitude=50, central_longitude=10)
    extent = 8.09, 14.15, 54.56, 57.75
    return basemap(
        'data/denmark/denmark.shp',
        projection,
        extent=extent,
        nrows=nrows,
        ncols=ncols,
        figsize=figsize)

fig, m = denmark_basemap()
```

**图 7.6.** 丹麦地理地图。

1.  Tang Kristensen 日志页面的历史 GIS 数据存储在 CSV 文件 `data/kristensen.csv` 中（我们感激地使用了由 Storm 等人 (2017) 提供并描述的数据；另见 Tangherlini 和 Broadwell 2014）。数据中的每一行对应 Kristensen 旅行中的一个停留点。使用 Pandas 加载数据并在地图上绘制每个停留点。每个停留点的地理坐标存储在表格的 `lat`（纬度）和 `lon`（经度）列中。（提示：降低每个停留点的透明度，以便更好地了解经常访问的地方。）
2.  Kristensen 进行了多次实地考察以收集故事，这些记录在四卷本《记忆与经历》（*Minder and Oplevelser*）中。在这些实地考察中的每一次，Kristensen 都在不同地点停留多次。他的实地考察在 `FT` 列中编号。创建一个新地图，并绘制 Kristensen 在第 10、50 和 100 次实地考察中停留的地点。为每次实地考察赋予不同的颜色，并在地图上添加相应的图例。
3.  Kristensen 在实地考察期间访问的地点数量差异很大。制作一个图表，X 轴按时间顺序排列旅行，Y 轴为他在特定年份访问的地点数量。你可以使用数据中的 `Year` 列。该图表能告诉你关于 Kristensen 职业生涯的什么信息？

##### 挑战性

1.  为了进一步了解 Kristensen 职业生涯的发展，你将制作一个图表，为收集中的每一年显示一张丹麦地图，标出 Kristensen 在该年访问的所有地点。（提示：密切注意我们如何创建内战的序列地图。）
2.  Kristensen 旅行中访问的地点之间的距离差异很大。在本练习中，我们的目标是量化他旅行的距离。Kristensen 在每次实地考察中访问各个地点的顺序在 `Sequence` 列中描述。基于此数据，我们可以计算每个连续地点之间的距离。要计算连续地点之间的距离，请使用欧几里得距离（参见第 3 章）。随后，计算每次实地考察的总距离，并按时间顺序绘制总距离。
3.  在地图上绘制第 190 次实地考察，用直线连接两个连续的停留点。在线查找如何使用 `pyplot.plot()` 在两点之间绘制直线。

> <sup>13</sup> https://scitools.org.uk/cartopy/docs/v0.15/crs/projections.html.
>
> <sup>14</sup> https://acw-battle-data.readthedocs.io/en/latest/resources/cwsac_battles.html#significance.

---

# 第 8 章

## 文体学与希尔德加德的声音

### 8.1 引言

宾根的希尔德加德，有时被称为“莱茵河的女预言家”，是十二世纪著名的拉丁散文作家。在整个中世纪，女性作家都很少见，她大量的神秘主义著作一直是众多研究的主题。她书信集的最近一项研究是一篇文体学论文，聚焦于一些传统上归于希尔德加德的可疑信件的真实性（Kestemont, Moens, and Deploige 2015）。为此，希尔德加德的信件与两位同时代著名书信作家的信件进行了比较：有影响力的思想家克莱尔沃的伯纳德，以及她的最后一任秘书热姆布卢的吉尔伯特。图 8.1（摘自原始论文）提供了这三种作品写作风格差异的鸟瞰可视化。由希尔德加德、克莱尔沃的伯纳德和热姆布卢的吉尔伯特撰写的文档分别被赋予前缀 `H_`、`B_` 和 `G_`。灰色印刷的单词显示了哪些特定词语可以被认为是每位作者写作风格的特征。从面板左侧的散点图可以看出，这些作品明显分为每个作者三个清晰的集群，表明这三位作者采用了截然不同的写作风格。

本章的目标是重现 Kestemont, Moens, and Deploige (2015) 报告的文体分析（部分）。虽然第 6 章已经简要触及了计算文体学的主题，但本章提供了对定量建模文档写作风格本质的更详细和全面的概述（Holmes 1994, 1998）。这一直是计算人文学科中的一个重要主题，并在该领域持续受到广泛关注（Siemens and Schreibman 2008）。文体学通常关注于根据文档的元数据建模文档的写作风格，甚至将其视为元数据的函数（关于文学和计算文学文体学中风格定义的讨论，参见 Herrmann, Dalen-Oskam, and Schöch 2015）。一个典型的问题例如，文档作者的身份如何



#### 主成分分析

![](img/cae2854033051047b827a2ff337bc3c4_263_0.png)

这些分析基于文档写作风格的可预测性——这是一个在*作者身份研究*领域中至关重要的问题，而第六章讨论的《联邦党人文集》正是该领域的一个标志性案例（Mosteller 和 Wallace，1964）。虽然作者身份研究无疑是文体计量学最流行的应用，但该领域正迅速扩展其范围，涵盖其他文体研究领域。例如，在“文体年代测定”（Stamou 2008）中，学者们试图（相对或绝对地）确定文本的年代。这对于专注于单一作者作品的历时性研究，或在研究创作确切日期未知或存在争议的历史文本时，可能是一种有用的历时研究方法。文体计量学的其他近期应用已针对与体裁（Schoch 2017）、人物互动（Karsdorp, Kestemont, Schoch, 和 Van den Bosch 2015）、文学分期（Jannidis 和 Lauer 2014）或社交媒体用户年龄和性别（Nguyen 等人 2013）相关的元变量。然而，本章介绍的可视化技术，如聚类树，其用途显然超出了文体计量学分析的范畴。

与人文学科计算中的大多数应用一样，文体计量学也由一个重要的*建模*组件支撑：它旨在将文档简化为紧凑的数字表示或“模型”，这对于回答有关这些文档的研究问题非常有用（McCarthy 2004a, 2004b）。因此，本章旨在介绍目前该领域常见的几种建模策略，并充分关注它们的优缺点。我们首先在第 8.2 节详细阐述“作者身份归属”任务，其目标是通过计算将作者归属于具有争议或未知作者身份的文档。接下来的两节涵盖了两种在文体计量学中非常常见、但同样广泛适用于数字文本分析的探索性文本分析的重要技术。首先，在第 8.3 节，我们将讨论“层次凝聚聚类”作为可视化探索写作风格之间距离和相似性的一种方法。然后，在第 8.4 节，我们将探索第二种互补的聚类技术，即“主成分分析”，它是复现图 8.1 中希尔德加德及其男性同行可视化的基础。最后，从实践和理论角度来看，可操作性和可处理性是高效模型的关键品质：理想情况下，文体计量模型应该高效且易于在实验中操作。因此，除了作为复现计算分析的练习外，本章的第二个目标是展示 Python 在文体计量实验中的可能性。

### 8.2 作者身份归属

作者身份研究可能是文体计量学目前最流行、也是最成功的应用（Holmes 1994, 1998）。在作者身份研究中，更广泛的目标是将文本的写作风格建模为其作者的函数，但此类研究有多种形式（Koppel, Schler, 和 Argamon 2009; Stamatatos 2009; Juola 2006）。例如，“作者身份画像”是一项相当通用的任务，即研究文本的写作风格与作者的社会经济和/或人口统计背景（包括性别或年龄等变量）之间的关系，这项任务通常与语料库语言学研究密切相关。虽然画像方法可用于推断关于文本作者的相当一般的信息，但其他研究则旨在更精确地识别作者。在这种识别或验证研究中，必须区分归属研究和验证研究。在作者身份*归属*中，文档作者的识别被视为一个标准的文本分类问题，尤其是在近年来，作者身份归属任务越来越多地使用与机器学习相关的标准化方法来解决（Sebastiani 2002）。给定每位作者的一些示例文档（“训练数据”），其想法是训练一个统计分类器，该分类器能够对相关作者之间的写作风格差异进行建模，就像如今的垃圾邮件过滤器学习在电子邮件客户端中将垃圾邮件与正常邮件分开一样。训练好这个分类器后，它可以应用于新的、未见过的文档，然后这些文档就可以被归属于算法在训练过程中遇到的候选作者之一。

作者身份归属是文体计量学中的一种识别设置，非常类似于警察列队指认：给定一组候选作者，我们选出最可能的候选人。这种设置必然假设正确的目标作者包含在可用的候选作者中。有人指出，这种设置在现实世界的案例研究中并非完全不切实际，但通常情况下，学者们不能严格保证匿名文本的正确作者出现在可用的训练数据中（Juola 2006, 238）。例如，对于一些文艺复兴时期的戏剧，我们可以合理地假设某部特定文本的作者*要么*是莎士比亚*要么*是马洛（没有其他人），但对于前现代文学的许多其他案例研究，我们不能假设我们拥有实际作者的训练材料。这就是引入验证设置的原因：在*作者身份验证证*设置中，算法被给予一位作者的全部作品（可能只包含单个文档）以及一篇匿名文档。系统的任务是决定这篇未见过的文档是否也是由该作者撰写的。验证设置要困难得多，但也现实得多。有趣的是，每个归属问题本质上也可以转化为一个验证问题。

如今，在作者身份归属方面可以获得准确的结果，尽管已有充分证据表明，随着 (i) 候选作者数量增加和 (ii) 文档长度减小，归属技术的性能会显著下降。根据经验实验的具体条件，关于一篇文档应包含多少单词才能可靠地识别其作者的估计存在很大差异。基于一个当代英语数据集（117 位作者的 19,415 篇文章），Rao 和 Rohatgi（相当保守地）建议将 6,500 个单词作为下限（Rao, Rohatgi, 等人 2000）。请注意，这个数字仅涉及测试文本，算法也必须能够访问（足够长的）训练文本——正如 Moore 的名言所说：“数据，越多越好。”无论是归属还是验证，当面对不同的“体裁”或更普遍的“文本变体”时，仍然存在重大问题。虽然区分*单一*文本变体（例如，所有涉及的文本都是小说）*内部*的作者相对容易，但识别算法的性能在跨体裁设置中会严重下降，例如，归属算法在小说上训练，但随后在戏剧上进行测试（Stamatatos 2013）。在较小程度上，这些观察结果也适用于跨主题归属。

在导论中简要讨论的宾根的希尔德加德案例，可以被视为文体计量作者身份归属中的一个“经典”案例：它提供了一个相对简单但真实的例证，说明了数据科学方法能为传统文献学带来的附加价值。作为一名女性作家，希尔德加德的活动在十二世纪以男性为主导的神职世界中是有争议的。此外，女性无法接受正式的拉丁语训练，因此她的语言能力有限。正因为如此，希尔德加德得到了男性秘书的帮助，他们在她的文本被抄写和流传之前，协助校订和纠正（例如语法）错误。



#### 8.2.1 巴罗斯的Delta算法

她的最后一位秘书——热姆布卢的修士吉贝尔——是本分析的次要焦点。现存两封通常归于希尔德加德本人的信件，但文献学家指出，这些信件在风格和语气上与吉贝尔的著作更为接近。这些文本可在 `data/hildegard/texts` 文件夹中找到，其标题已缩写：`D_Mart.txt`（*圣马丁幻视*）和 `D_Missa.txt*（*致吉贝尔的幻视*）。请注意，前缀 `D_` 反映了其存疑的作者身份。下文我们将应用定量文本分析，以探明是否能为以下论点提供量化证据支持：即吉贝尔，或许甚至比希尔德加德本人更多地参与了这些信件的撰写。由于我们的焦点仅涉及两位作者，且两者均与这些信件的产生有至少某种程度的关联，因此从*归属*视角来探讨此案例是合理的。

巴罗斯的Delta算法是一种作者归属技术，由巴罗斯（Burrows 2002）提出。约翰·F·巴罗斯被普遍认为是当今计算风格学的奠基人之一，这在很大程度上归功于他那部开创性的专著，该专著报告了对简·奥斯汀全部作品的计算研究（Burrows 1987; Craig 2004）。该技术试图将一篇匿名文本归属于一系列候选作者中的一位，前提是有可用的范例文本作为训练材料。尽管巴罗斯最初并未将Delta界定为如此，但我们将探讨它如何被视为一种用于文本分类的朴素机器学习方法。虽然该算法简单、直观且易于实现，但它已被证明在许多情况下能产生惊人的好结果，尤其是当文本相对较长时（例如整部小说）。作为一种文本分类方法，巴罗斯的Delta算法包含两个连续步骤。首先，在拟合（即训练）阶段，该方法从候选作者中获取若干范例文本。随后，在测试（即预测）阶段，该方法接收一系列新的、未见过的文本，并尝试将每篇文本归属于训练阶段遇到的某位候选作者。Delta的核心分配技术简单而直观：它将一篇新文本归属于与其风格最相似的训练文档，即与测试文档在风格距离上最小的训练文档。在机器学习文献中，这也被称为“最近邻”分类器，因为Delta将最近邻的作者身份外推至测试文档（参见第3.3.2节）。此类学习的其他常用术语包括*基于实例的学习*和*基于记忆的学习*（Aha, Kibler, and Albert 1991; Daelemans and Van den Bosch 2005）。在当前语境下，“训练”一词有些误导性，因为训练通常仅限于将训练样本存储在内存中并计算一些简单的统计数据。大部分实际工作是在预测阶段完成的，此时计算文档之间的风格距离。

在预测阶段，用于在训练样本中检索文档最近邻的度量标准至关重要。巴罗斯的Delta本质上就是这样一个度量标准，巴罗斯最初将其定义为“在给定文本组中，一组词变量的z分数与目标文本中同一组词变量的z分数之间的绝对差的平均值”（Burrows 2002）。假设我们有一篇包含 *n* 个独特词汇的文档 **d**，经过向量化后表示为长度为 *n* 的向量 **x**。那么，每个相对词频的z分数可定义为：

$$ z(\vec{x}_i) = \frac{\vec{x}_i - \mu_i}{\sigma_i}. \quad (8.1) $$

其中，\(\mu_i\) 和 \(\sigma_i\) 分别代表该词在参考语料库中的频率的样本均值和样本标准差。假设我们有另一篇可用的文档表示为向量 \(\vec{y}\)，并且我们想计算 \(\vec{x}\) 和 \(\vec{y}\) 之间的Delta或风格差异。根据巴罗斯的定义，\(\Delta(\vec{x}, \vec{y})\) 是它们中词汇z分数绝对差的平均值：

$$ \Delta(x, y) = \frac{1}{n} \sum_{i=1}^{n} |z(x_i) - z(y_i)| \quad (8.2) $$

公式最右侧部分的竖线表示我们取观测差的*绝对值*。2008年，阿尔加蒙发现该公式可以一种有趣的方式重写（Argamon 2008）。他将完整的z分数计算重新加入先前的公式中：

$$ \Delta(x, y) = \frac{1}{n} \sum_{i=1}^{n} \left| \frac{x_i - \mu_i}{\sigma_i} - \frac{y_i - \mu_i}{\sigma_i} \right| \quad (8.3) $$

阿尔加蒙指出，由于 *n*（即词袋模型使用的词汇量大小）实际上对每篇文档都是相同的，在实践中，我们可以省略 *n*，因为它不会影响返回的距离排序：

$$ \Delta(x, y) = \sum_{i=1}^{n} \left| \frac{x_i - \mu_i}{\sigma_i} - \frac{y_i - \mu_i}{\sigma_i} \right| \quad (8.4) $$

巴罗斯的Delta对文档向量应用了一种非常常见的缩放操作。注意，我们可以从公式中取出除以标准差的部分，并在拟合阶段预先将其应用于 \(x_{1:n}\) 和 \(y_{1:n}\)，作为一种缩放。如果 \(\sigma_{1:n}\) 是一个包含训练集中每个词频率标准差的向量，\(\mu_{1:n}\) 是一个包含训练数据中每个词对应均值的向量，我们可以这样操作（使用向量化表示）：

$$ x_{1:n} = \frac{x_{1:n} - \mu_{1:n}}{\sigma_{1:n}}, \quad y_{1:n} = \frac{y_{1:n} - \mu_{1:n}}{\sigma_{1:n}} \quad (8.5) $$

这实际上是机器学习和文本分类中非常常见的向量缩放策略。如果我们预先执行此缩放操作（在训练阶段），实际的Delta度量标准将变得更加简单：

$$ \Delta(x, y) = \sum_{i=1}^{n} |x_i - y_i| \quad (8.6) $$

第8.2.3节将展示如何用Python实现巴罗斯的Delta度量。但首先，我们必须描述计算风格学分析中常用的语言特征：功能词。

#### 8.2.2 功能词

巴罗斯的Delta，如同莫斯特勒和华莱士工作以来的许多其他风格学研究一样，是基于功能词运作的（Kestemont 2014）。这一语言范畴可宽泛地定义为语言中一小类（通常很短的）词（介词、小品词、限定词等），它们语法化程度高，并且与名词或动词相比，通常单独出现时只承载很少的意义（例如“the”与“cat”）。功能词在作者识别研究中是极具吸引力的特征：它们是分布广泛、频率较高的变量，因此不专门与某个单一主题或体裁相关。重要的是，心理语言学研究表明，语法语素在人类语言处理中受到的有意识控制较少，因为它们不会主动吸引认知注意力（Aronoff and Fudeman 2005, 40–41）。这表明功能词对风格模仿或伪造具有相对较强的抵抗力。有趣的是，尽管功能词是文本中极其常见的元素，但在非数字化的文学批评中却很少引起学术关注，或者正如巴罗斯的名言：“在大多数关于英国小说的讨论中，我们行事仿佛其三分之一、五分之二、一半的材料并不存在，这并非一个广为人知的事实”（Burrows 1987, 1）。

在第3章中，我们讨论了向量空间模型的主题，并展示了如何将文本文档表示为这种模型。在本章中，我们将采用机器学习库scikit-learn（Pedregosa et al. 2011）中实现的专用文档向量化器来构建这些模型。使用scikit-learn的CountVectorizer对文本进行向量化时，构建一个仅限于功能词的文本表示非常简单。通过将其 `max_features` 参数设置为一个值 *n*，我们可以自动将最终的词袋模型限制为在语料库中累积频率最高的 *n* 个词，这些词通常就是功能词。

首先，我们从 `data/hildegard/texts` 文件夹加载将用于分析的三部作品集。这些包括热姆布卢的吉贝尔的全部书信集（`6_ep.txt`）、希尔德加德的书信集（`H_epNG.txt`，仅限于吉贝尔开始担任她秘书之前的信件，因此NG代表“非吉贝尔”），以及克莱尔沃的伯纳德的书信集（`B_ep.txt`），他是一位极具影响力的同时代知识分子，我们将其书信集纳入分析……

1http://scikit-learn.org/stable/.



背景语料库。为了抽象这些拉丁语作品中拼写和词形变化的差异，我们将以词形还原的形式处理它们，这意味着令牌将被替换为其词典主词（例如，宾格形式 *filium* 被还原为主格 *filius*）。（关于词形还原的更多细节可以在原始论文中找到。）

```python
import os
import tarfile
```

```python
tf = tarfile.open('data/hildegard.tar.gz', 'r')
tf.extractall('data')
```

接下来，我们定义一个函数，用于从目录加载所有文本并将其分割成相等大小的连续窗口，每个窗口包含 `max_length` 个词形。使用这些窗口，我们可以确保只比较长度相同的文本。在文体计量学中，文档长度的归一化并非不重要，因为许多方法依赖于精确的频率计算，当比较长文档和短文档时，这些计算可能变得不稳定。

```python
def load_directory(directory, max_length):
    documents, authors, titles = [], [], []
    for filename in os.scandir(directory):
        if not filename.name.endswith('.txt'):
            continue
        author, _ = os.path.splitext(filename.name)

        with open(filename.path) as f:
            contents = f.read()
        lemmas = contents.lower().split()
        start_idx, end_idx, segm_cnt = 0, max_length, 1

        # extract slices from the text:
        while end_idx < len(lemmas):
            documents.append(' '.join(lemmas[start_idx:end_idx]))
            authors.append(author[0])
            title = filename.name.replace('.txt', '').split('_')[1]
            titles.append(f"{title}-{segm_cnt}")

            start_idx += max_length
            end_idx += max_length
            segm_cnt += 1

    return documents, authors, titles
```

我们现在从具有无可争议作者身份的信件收藏目录中加载每个窗口为10,000个词形的片段——这是一个相当宽泛的长度。

```python
documents, authors, titles = load_directory('data/hildegard/texts', 10000)
```

接下来，我们使用scikit-learn的CountVectorizer²将加载的文本样本转换为向量空间模型。我们限制特征列为语料库中累积频率最高的三十个项目。通过 `token_pattern` 参数，我们可以传递一个正则表达式，该表达式对词形应用基于空格的分词。

```python
import sklearn.feature_extraction.text as text

vectorizer = text.CountVectorizer(
    max_features=30, token_pattern=r"(?u)\b\w+\b")
v_documents = vectorizer.fit_transform(documents).toarray()

print(v_documents.shape)
print(vectorizer.get_feature_names()[:5])
```

```
(36, 30)
['a', 'ad', 'cum', 'de', 'deus']
```

指定受限词汇表的另一种更明智的方式是使用预定义的单词列表。Kestemont, Moens, and Deploige (2015)定义了一个包含65个功能词的列表，可以在文件 `data/hildegard/wordlist.txt` 中找到。从这个文本集中最常用单词的原始列表中，作者们仔细移除了一些单词（实际上是词形），这些词可能不被用作功能词，以及人称代词。人称代词在文体计量分析中通常被“剔除”，因为它们与作者外部因素（如体裁或叙事视角）密切相关。移除它们通常会使归因结果更稳定。

被忽略的单词项目和注释可以在以井号开头的行中找到，这些行应被移除（此外，人称代词用星号标出）。只有列表中（忽略空行和以井号开头的行之后）的前65个词形被纳入分析。接下来，我们使用这个预定义的功能词列表重新向量化该集合。scikit-learn的CountVectorizer内置支持这种方法：

```python
vocab = [
    l.strip()
    for l in open('data/hildegard/wordlist.txt')
    if not l.startswith('#') and l.strip()
][:65]

vectorizer = text.CountVectorizer(
    token_pattern=r"(?u)\b\w+\b", vocabulary=vocab)
v_documents = vectorizer.fit_transform(documents).toarray()
```

² 注意我们调用了向量化器 `fit_transform()` 方法的 `toarray()`，以确保我们处理的是密集矩阵，而不是默认返回的稀疏矩阵。

```python
print(v_documents.shape)
print(vectorizer.get_feature_names()[:5])
```

```
(36, 65)
```

```
['et', 'qui', 'in', 'non', 'ad']
```

回顾一下，Burrows's Delta假设词频是归一化的。在此上下文中，归一化意味着将每个文档向量除以其长度，其中长度通过向量范数（如分量之和（$L_1$ 范数）或欧几里得长度（$L_2$ 范数，参见第3章））来度量。$L_1$ 归一化是一种巧妙的说法，即每个文档向量中的绝对词频将通过除以它们的总和（即文档的总词数，或文档向量的总和）转换为相对频率。Scikit-learn的预处理函数指定了许多归一化函数和类。我们使用函数 `normalize()` 将绝对频率转换为相对频率：

```python
import sklearn.preprocessing as preprocessing

v_documents = preprocessing.normalize(v_documents.astype(float), norm='l1')
```

#### 8.2.3 使用 Delta 计算文档距离

公式 8.6 中 Delta 指标的最后一种表述等同于曼哈顿距离或城市街区距离，这在第 3 章中已经讨论过。在本节中，我们将重新审视之前介绍的一些距离度量。我们将使用 SciPy 库（Jones, Oliphant, Peterson, et al. 2001–2017）提供的优化实现来计算不同的距离指标。在下面的代码块中，我们首先使用 scikit-learn 的 `StandardScaler` 类将相对频率转换为 z 分数。随后，我们可以使用 SciPy 的 `cityblock()` 距离轻松计算特定文档与集合中所有其他文档之间的 Delta 距离：

```python
import scipy.spatial.distance as scidist
```

```python
scaler = preprocessing.StandardScaler()
s_documents = scaler.fit_transform(v_documents)
```

```python
test_doc = s_documents[0]
distances = [
    scidist.cityblock(test_doc, train_doc) for train_doc in s_documents[1:]
]
```

使用 NumPy 的 `argmin` 函数检索 `test_doc` 的最近邻非常简单：

```python
import numpy as np
```

```python
print(authors[np.argmin(distances) + 1])
```

```
H
```

到目前为止，我们仅为 *单个* 匿名文本检索了最近邻。然而，一个 `predict()` 函数应该接受一系列匿名文本作为输入，并返回每个文本的最近邻。这就是 SciPy 的 `cdist()` 函数派上用场的地方。使用 `cdist()` 函数，我们可以高效地计算两个 *集合* 项之间的成对距离（因此函数名中有 `c`）。我们首先将原始数据分成两组，第一组由我们的训练数据组成，第二组包含测试数据，其中每个作者至少由一篇文本表示。对于这种数据划分，我们使用 scikit-learn 的 `train_test_split()` 函数，如下所示：

```python
import sklearn.model_selection as model_selection

test_size = len(set(authors)) * 2
(train_documents, test_documents, train_authors,
 test_authors) = model_selection.train_test_split(
    v_documents,
    authors,
    test_size=test_size,
    stratify=authors,
    random_state=1)

print(f'N={test_documents.shape[0]} test documents with '
      f'V={test_documents.shape[1]} features.')

print(f'N={train_documents.shape[0]} train documents with '
      f'V={train_documents.shape[1]} features.')
```

```
N=6 test documents with V=65 features.
N=30 train documents with V=65 features.
```

如观察所得，该函数返回一个测试文档和作者的数组，其中每个作者在测试集中至少由两篇文档表示。这是通过将 `test_size` 参数设置为整个数据集中不同作者数量的两倍，并将 `authors` 作为 `stratify` 参数的值来控制的。最后，通过将 `random_state` 设置为固定的整数（1），我们确保每次运行代码时都能得到 *相同的* 随机划分。

在机器学习中，*仅* 在可用的训练数据上校准分类器，并在准备好实际测试分类器之前忽略我们的保留数据，这一点非常重要。因此，在使用 Delta 的归属实验中，最好将我们的均值和标准差计算仅限于训练项目。为了解决这个问题，我们首先根据训练文档拟合缩放的均值和标准差。随后，我们根据拟合的参数转换文档-词项矩阵：

```python
scaler = preprocessing.StandardScaler()
scaler.fit(train_documents)
```



`train_documents` = `scaler.transform(train_documents)`
`test_documents` = `scaler.transform(test_documents)`

最后，为了计算测试集和训练集文档之间的所有成对距离，我们使用SciPy的`cdist`函数：

```
distances = scidist.cdist(
    test_documents, train_documents, metric='cityblock')
```

执行上述代码块将得到一个 3 × 33 的矩阵，其中保存了每个测试文本（第一维度）到所有训练文档（第二维度）的距离。为了找出每个测试项距离最小的训练索引，我们可以再次使用NumPy的`argmin()`函数。请注意，我们需要指定 `axis=1`，因为我们感兴趣的是第二维度（即到训练文档的距离）上的最小距离：

```
nn_predictions = np.array(train_authors)[np.argmin(distances, axis=1)]
print(nn_predictions[:3])

['G' 'H' 'B']
```

我们现在准备将上面收集到的所有代码片段组合起来。我们将实现一个方便的 `Delta` 类，它包含一个用于拟合/训练归属器的 `fit()` 方法，以及一个用于实际归属阶段的 `predict()` 方法。同样，对于相对词频的缩放，我们使用了前述的 `StandardScaler`。

```
class Delta:
    """基于Delta的作者归属器。"""

    def fit(self, X, y):
        """拟合（或训练）归属器。

        参数:
            X: 一个大小为 NxV 的二维数组，其中 N 表示
                训练文档的数量，V 表示使用的特征数量。
            y: 一个列表（或 NumPy 数组），包含 X 中每篇文档
                的观测作者。

        返回:
            Delta: 一个已训练（已拟合）的 Delta 实例。

        """
        self.train_y = np.array(y)
        self.scaler = preprocessing.StandardScaler(with_mean=False)
        self.train_X = self.scaler.fit_transform(X)

        return self

    def predict(self, X, metric='cityblock'):
        """预测 X 中每篇文档的作者归属。

        参数:
            X: 一个大小为 NxV 的二维（稀疏）矩阵，其中 N
               表示测试文档的数量，V 表示归属器拟合阶段
               使用的特征数量。
            metric (str, optional): 用于计算文档间距离的
               度量标准。默认为 'cityblock'。

        返回:
            ndarray: X 中每篇文档的预测作者。
        """
        X = self.scaler.transform(X)
        dists = scidist.cdist(X, self.train_X, metric=metric)
        return self.train_y[np.argmin(dists, axis=1)]
```

#### 8.2.4 作者归属评估

在我们可以将 Delta 归属器应用于任何未见过的文本并确切解读结果之前，我们需要评估我们的系统。为了确定归属系统的成功率，我们将系统的准确率计算为正确归属数与所有归属数之比。下面，我们使用 Delta 归属器将每个测试文档归属于与训练集相关联的作者之一。最后几行计算了我们归属的准确率分数：

```
import sklearn.metrics as metrics

delta = Delta()
delta.fit(train_documents, train_authors)
preds = delta.predict(test_documents)

for true, pred in zip(test_authors, preds):
    _connector = 'WHEREAS' if true != pred else 'and'
    print(f'Observed author is {true} {_connector} {pred} was predicted.')

accuracy = metrics.accuracy_score(preds, test_authors)
print(f"\nAccuracy of predictions: {accuracy:.1f}")
Observed author is G and G was predicted.
Observed author is H and H was predicted.
Observed author is B and B was predicted.
Observed author is B and B was predicted.
Observed author is B and B was predicted.
Observed author is G and G was predicted.

Accuracy of predictions: 1.0
```

准确率达到100%，我们可以相当确信归属器表现良好。然而，由于训练文本是从同一文档中抽取的10,000词的样本，因此这些结果可能有点过于乐观。更符合原则且稳健的方法是使用保留数据集来评估系统性能。考虑以下代码块，它预测了由克莱尔沃的伯纳德撰写的保留文档 `B_Mart.txt` 的作者归属。

```
with open('data/hildegard/texts/test/B_Mart.txt') as f:
    test_doc = f.read()

v_test_doc = vectorizer.transform([test_doc]).toarray()
v_test_doc = preprocessing.normalize(v_test_doc.astype(float), norm='l1')

print(delta.predict(v_test_doc)[0])
B
```

正确的归属增加了我们对模型性能和归属准确性的信心。测试目录列出了另外两篇文档 `D_mart.txt` 和 `D_missa.txt`，其作者身份未知——或者至少是有争议的。我们的归属器能否为这些未解决的作者归属问题提供一些线索？

这些有争议的文档中最短的一篇包含3,301个词元。因此，让我们重新将训练数据加载到相同长度的训练窗口中，并重新拟合我们的向量化器和分类器：

```
train_documents, train_authors, train_titles = load_directory(
    'data/hildegard/texts', 3301)

vectorizer = text.CountVectorizer(
    token_pattern=r"(?u)\b\w+\b", vocabulary=vocab)
v_train_documents = vectorizer.fit_transform(train_documents).toarray()
v_train_documents = preprocessing.normalize(
    v_train_documents.astype(float), norm='l1')

delta = Delta().fit(v_train_documents, train_authors)
```

对于测试文档，我们可以遵循相同的策略，尽管我们确保重用先前拟合的向量化器：

```
test_docs, test_authors, test_titles = load_directory(
    'data/hildegard/texts/test', 3301)

v_test_docs = vectorizer.transform(test_docs).toarray()
v_test_docs = preprocessing.normalize(v_test_docs.astype(float), norm='l1')
```

我们现在准备好让我们的 Delta 分类器预测有争议的文档了：

```
predictions = delta.predict(v_test_docs)

for filename, prediction in zip(test_titles, predictions):
    print(f'{filename} -> {prediction}')

Mart-1 -> B
Mart-1 -> G
Missa-1 -> G
Missa-2 -> G
```

与原始论文中报告的结果一致，我们发现我们的重新实现将未见过的文档归属于热姆布吕的吉贝尔，而不是传统上归属于的希尔德加德。我们对这些归属有多确定？请注意，我们的 `Delta.predict()` 方法默认使用原始的曼哈顿距离，但我们也可以轻松地传入其他度量标准。因此，我们可以通过指定不同的距离度量来评估归属的稳健性。下面我们指定“余弦距离”。在文本应用中，余弦距离通常被探索为曼哈顿距离的替代方案（参见第3章）。在作者研究中，也已表明余弦度量有时是更可靠的选择（参见，例如，Evert等人，2017年）。

```
predictions = delta.predict(v_test_docs, metric='cosine')
for filename, prediction in zip(test_titles, predictions):
    print(f'{filename} -> {prediction}')

Mart-1 -> B
Mart-1 -> G
Missa-1 -> G
Missa-2 -> G
```

归属结果保持稳定。虽然这种分类设置是解决此问题的有用方法，但它只产生一个类别标签，而不能深入洞察数据集的内部结构。为了更深入地了解数据结构，从不同角度使用互补的计算技术来处理问题可能是富有成效的。因此，在接下来的两节中，我们将概述两种替代的、互补的技术：“层次聚合聚类”和“主成分分析”，它们可用于可视化数据集的内部结构。

### 8.3 层次聚合聚类

前几节介绍的 Burrows 的 Delta 最初被构想为一种分类方法：给定一组带标签的训练示例，它能够使用最近邻推理将新样本分类到其在训练期间遇到的作者类别之一。这种分类设置通常被称为监督方法，因为它依赖于已经带标签的示例，因此包含了一种形式的外部监督。这些正确的标签通常借用气象学中的术语，被称为“真实标签”，因为它们被认为是可信赖的标签。然而，在许多情况下，你不会有任何带标签的示例。例如，在文学研究的情况下，你可能正在处理一个匿名文本语料库，没有任何关于文本作者签名的真实标签（这是本章练习中的一种情况）。尽管如此，我们可能仍然有兴趣通过尝试检测在写作风格上比其他文本更相似或更不相似的文本来研究语料库的整体结构。当进行这样的分析时

仅考虑实际数据，且无法获取真实标准，我们称之为探索性数据分析或无监督学习。

聚类是探索性数据分析的一种常见形式（参见第1章），可用于文体学研究，也适用于许多其他文本问题，例如作者特征分析。其基本思想是通过文体风格比较文本，试图检测出在文体上更为相似的文本簇，这些簇可能源于共享特征（例如，共同的作者或文体风格标记）。可以区分出许多常用的聚类方法。下文我们将首先探讨层次聚类，也称为“凝聚式聚类”。这种聚类方法采用自下而上的策略：首先检测高度相似的低级文本簇，然后将这些文本组合成簇，最终与其他已检测到的簇合并。此类模型通常使用树状图或“树形图”（稍后将提供示例）进行可视化，展示在过程中后续簇合并的阶段。因此，它提供了一种高效的可视化方式，使数据集的主要结构一目了然。由于树与分支的隐喻，该模型本质上具有强烈的层次性。

本节中，我们将对希尔德加德的作者身份问题应用层次聚类分析。为评估分析的准确性，我们首先为所有已知作者的文档构建树形图。为此，我们首先重新加载上述使用的数据，根据 $L1$ 范数进行标准化，最后对相对词频进行缩放：

```python
vectorizer = text.CountVectorizer(
    token_pattern=r"(?u)\b\w+\b", vocabulary=vocab)

v_documents = vectorizer.fit_transform(documents).toarray()
v_documents = preprocessing.normalize(v_documents.astype(np.float64), 'l1')
scaler = preprocessing.StandardScaler()
v_documents = scaler.fit_transform(v_documents)

print(f'N={v_documents.shape[0]} documents with '
      f'V={v_documents.shape[1]} features.')
```

N=36 documents with V=65 features.
向量化过程生成一个36 × 65的矩阵，对应文集中的36个文本段和预定义的包含65个词元的词汇表。预处理（即向量化、标准化和缩放）后，仅需几行代码即可进行完整的聚类分析和可视化：

```python
import matplotlib.pyplot as plt
import scipy.cluster.hierarchy as hierarchy

# 1. Calculate pairwise distances
dm = scidist.pdist(v_documents, 'cityblock')

# 2. Establish branch structure
linkage_object = hierarchy.linkage(dm, method='complete')
```

![img/cae2854033051047b827a2ff337bc3c4_278_0.png](img/cae2854033051047b827a2ff337bc3c4_278_0.png)

```python
# 3. Visualize
def plot_tree(linkage_object, labels, figsize=(10, 5), ax=None):
    if ax is None:
        fig, ax = plt.subplots(figsize=figsize)
    with plt.rc_context({'lines.linewidth': 1.0}):
        hierarchy.dendrogram(
            linkage_object,
            labels=labels,
            ax=ax,
            link_color_func=lambda c: 'black',
            leaf_font_size=10,
            leaf_rotation=90)
    # Remove ticks and spines
    ax.xaxis.set_ticks_position('none')
    ax.yaxis.set_ticks_position('none')
    for s in ax.spines.values():
        s.set_visible(False)

plot_tree(linkage_object, authors)
```

树形图应从下往上阅读，其中原始文本显示为树的叶节点。向上移动时，我们看到这些原始节点如何通过垂直分支逐步合并到新节点中。随后，这些新创建的非原始节点最终合并到更高级别的节点，此过程持续进行，直到所有节点在顶部合并为单个根节点。在垂直轴上，我们看到数字，可理解为不同节点之间的距离：通向某个节点的分支越长，合并的节点之间的距离就越远。聚类分析表现良好：树分为三个连贯的簇，每个簇仅包含来自一位作者的文本。

未知作者身份的文档如何融入此树？在将它们的文档向量“堆叠”到整个文集的向量之后，我们重新运行聚类分析，得到下方的树状图。（读者应注意，我们对向量化器和缩放器使用的是 `transform()` 函数，而非 `fit()` 或 `fit_transform()`，因为我们不希望重新拟合这些对象，而是以与应用于无可争议作者身份文本时完全相同的方式使用它们。）

```python
v_test_docs = vectorizer.transform(test_docs[1:])
v_test_docs = preprocessing.normalize(v_test_docs.astype(float), norm='l1')
v_test_docs = scaler.transform(v_test_docs.toarray())

all_documents = np.vstack((v_documents, v_test_docs))

dm = scidist.pdist(all_documents, 'cityblock')
linkage_object = hierarchy.linkage(dm, method='complete')

plot_tree(linkage_object, authors + test_titles[1:], figsize=(12, 5))
```

有趣的是，即使没有对文档长度进行标准化（为了不使可视化显得杂乱），图8.3中的争议文本与热尔贝·德·热姆布洛所著的文档聚类在一起。D_Mart.txt 相对较高的分支位置表明它并非其作品的核心部分，但相似性仍然非常显著。因此，聚类分析为我们的初步结果增添了一些细微差别，并提供了值得探索的新假设。在下一节中，我们将探讨第二种聚类技术，以增加另一个视角。

266 • 第8章

![img/cae2854033051047b827a2ff337bc3c4_280_0.png](img/cae2854033051047b827a2ff337bc3c4_280_0.png)

图8.4. 三位作者（宾根的希尔德加德(H)、热姆布洛的热尔贝(G)和克莱尔沃的伯纳德(B)）的36个写作样本在两个词变量维度上的距离的二维可视化。

### 8.4 主成分分析

在最后一节中，我们将介绍一种在文体学中常用的技术，称为主成分分析（或PCA）。PCA源于多元统计学，近年来已定期应用于文学语料库（Binongo and Smith 1999; Hoover 2007）。PCA是一种有用的技术，可用于文本分析，因为它能够对语料库进行直观的可视化。之前创建的文档-术语矩阵表示一个36 × 65的矩阵：即我们有36个文档（来自3位作者），每个文档由65个词频特征表示。此类矩阵中的列也称为维度，因为我们的文本可以被视为具有65个轴的几何空间中的点。我们习惯于将这些点绘制在仅具有少量轴（例如，2或3个）的几何空间中，使用成对坐标，反映它们在每个维度上的得分。例如，让我们根据两个随机选择的维度（即代表 *super* 和 *propter* 的维度）绘制这些文本（见图8.4）：

```python
words = vectorizer.get_feature_names()
authors = np.array(authors)
x = v_documents[:, words.index('super')]
y = v_documents[:, words.index('propter')]

fig, ax = plt.subplots()
```

![img/cae2854033051047b827a2ff337bc3c4_281_0.png](img/cae2854033051047b827a2ff337bc3c4_281_0.png)

```python
for author in set(authors):
    ax.scatter(x[authors == author], y[authors == author], label=author)
ax.set(xlabel='super', ylabel='propter')
plt.legend()
```

为了使我们的图表更具可读性，我们可以为每个文本绘制作者的姓名，而不是多色圆点。为此，我们首先需要使用 `scatter()` 绘制一个空白的散点图，其中点不可见。接下来，我们用字符串标签覆盖这些点的垂直和水平中心。生成的图表如图8.5所示。

```python
fig, ax = plt.subplots()
ax.scatter(x, y, facecolors='none')
for p1, p2, author in zip(x, y, authors):
    ax.text(p1, p2, author[0], fontsize=12, ha='center', va='center')
ax.set(xlabel='super', ylabel='propter')
```

令人遗憾的现实是，我们只检查了每个数据点的65个变量中的2个。人类很难想象，更不用说同时绘制超过3个维度的数据。许多现实世界的数据集甚至远多于65个维度，因此在这些情况下问题变得更加突出。PCA是众多用于降低数据集维度的技术之一。其基本思想是...

#### 8.4.1 应用PCA

在深入了解该技术背后的原理之前，我们有必要先大致了解PCA可能产生的输出类型。如今，有许多Python库可以快速运行PCA。前面提到的scikit-learn库为此提供了一个非常高效、简洁的对象。下面我们实例化这样一个对象，并用它来降低我们原始36 × 65矩阵的维度：

```python
import sklearn.decomposition

pca = sklearn.decomposition.PCA(n_components=2)
documents_proj = pca.fit_transform(v_documents)

print(v_documents.shape)
print(documents_proj.shape)
```

```
(36, 65)
(36, 2)
```

请注意，形状信息显示我们新数据集的维度确实被限制为 `n_components`，这是我们在调用PCA构造函数时设置为2的参数。这些新创建的每一列都被称为一个“主成分”（PC），可以预期它们描述了数据的一个重要方面。显然，PCA成功地为我们原本包含65列的数据集提供了一个二维“摘要”。因为我们的数据集现在是低维的，我们可以使用上面介绍的相同绘图技术来绘制它。下面的代码生成了图8.6中的可视化。

```python
c1, c2 = documents_proj[:, 0], documents_proj[:, 1]

fig, ax = plt.subplots()
ax.scatter(c1, c2, facecolors='none')

for p1, p2, author in zip(c1, c2, authors):
    ax.text(p1, p2, author[0], fontsize=12, ha='center', va='center')

ax.set(xlabel='PC1', ylabel='PC2')
```

![图8.6. 一个散点图，展示了三位作者的36篇文本在PCA的前两个成分中的分布。](img/cae2854033051047b827a2ff337bc3c4_283_0.png)

按照惯例，我们将第一个成分绘制在水平轴上，第二个成分绘制在垂直轴上。生成的图显示出更多的作者结构：文本现在形成了按作者划分的、非常清晰的簇。与层次聚类一样，PCA也是一种无监督方法：我们在分析中从未包含任何关于文本来源的信息。因此，令人着迷的是，该分析似乎仍然能够自动区分我们三位作者的写作风格。第一个成分负责我们文本在图中的水平分布；有趣的是，我们看到这个成分主要将希尔德加德与她同时代的两位男性区分开来。另一方面，第二个成分在垂直轴上更有利于区分克莱尔沃的伯纳德和让布卢的吉尔伯特。这从图8.7所示的更简化的可视化中也可以清楚看出，该图由以下几行代码生成：

```python
fig, ax = plt.subplots(figsize=(4, 8))

for idx in range(pca.components_.shape[0]):
    ax.axvline(idx, linewidth=2, color='lightgrey')
    for score, author in zip(documents_proj[:, idx], authors):
        ax.text(
            idx, score, author[0], fontsize=10, va='center', ha='center')

ax.axhline(0, ls='dotted', c='black')
```

![主成分](img/cae2854033051047b827a2ff337bc3c4_284_0.png)

*图8.7. 分别展示了三位作者的36个写作样本在PCA的第一个（PC1）和第二个（PC2）成分中的分布。PC1和PC2在三位作者之间实现了不同的区分。*

```python
ax.set(
    xlim=(-0.5, 1.5),
    ylim=(-12, 12),
    xlabel='PCs',
    ylabel='Component scores',
    xticks=[0, 1],
    xticklabels=["PC1", "PC2"])
```

请注意，在第一个成分中样本的分布如何实现了希尔德加德与其他人之间的清晰区分。这种清晰的区分在第二个成分中消失了，但有趣的是，第二个成分显示了另外两位作者之间更清晰的对立关系。

#### 8.4.2 PCA背后的原理

PCA是如何工作的？对PCA的形式化描述需要一些线性代数知识（例如，参见Shlens 2014）。当从词频角度分析文本时，重要的是要认识到这些频率之间存在许多微妙的相关性。考虑英语冠词*the*和*a*这一对：每当一个文本中定冠词的频率升高时，就会增加同一文本中不定冠词频率降低的可能性。这是因为*the*和*a*可以被视为“位置同义词”：这些冠词永远不能出现在文本中的同一个语法位置（它们相互排斥），因此作者在创建名词短语时必须在两者之间做出选择。这自动意味着，如果一个作者明显偏好不定冠词，他（她）几乎肯定会使用更少的定冠词。两个变量之间的这种相关性实际上也可以用一个单一的新变量*y*来描述。如果一个文本在这个抽象变量*y*上得分很高，这可能意味着（他）她使用了很多定冠词，但不定冠词使用得少得多。另一方面，*y*的低分或负分可能代表相反的情况，即作者明显偏好不定冠词而非定冠词。最后，*y*得分为零可能意味着作者没有明显的偏好。这个抽象的*y*变量是一个简单的例子，但可以将其比作一个主成分。PCA也会试图压缩词频中包含的信息，通过提出新的、压缩的成分来消除这些信息的相关性，并将其总结到少得多的维度中。因此，PCA通常会间接地发现文本之间在作者归属背景下有趣的微妙对立。让我们回退几步：

```python
pca = sklearn.decomposition.PCA(n_components=2)
pca.fit(v_documents)

print(pca.components_.shape)
```

```
(2, 65)
```

我们得到一个形状（2 × 65）看起来很熟悉的矩阵：我们有两个主成分（参见 `n_components`），它们各自对原始文档-词项矩阵中的原始词特征都有一个得分。`pca`对象的另一个有趣属性是解释方差比：

```python
pca = sklearn.decomposition.PCA(n_components=36)
pca.fit(v_documents)

print(len(pca.explained_variance_ratio_))
```

```
36
```

`explained_variance_ratio_`属性在我们的案例中为36个主成分中的每一个提供一个得分。这些是归一化的得分，总和为1：

```python
print(sum(pca.explained_variance_ratio_))
```

```
1.0000000000000002
```

直观地说，解释方差表示每个PC保留了原始数据集中多少原始方差，或者换言之，当单独考虑时，它提供了原始数据多精确的摘要。成分通常根据这个标准进行排序，因此第一个主成分（参见上面的水平维度）是单独保留原始数据中最多原始变异的成分。通常，只保留2或3个成分，因为当一起考虑时，人们通常会看到这些PC已经解释了大部分原始方差，因此其余部分可以安全地丢弃。此外，解释方差< 0.05的成分通常被忽略，因为它们最终增加的信息非常少（Baayen 2008）。我们可以使用一个小的条形图来可视化这种分布（见图8.8），其中的条形表示解释方差，我们还跟踪当我们逐个成分分析时所解释的累积方差。

```python
var_exp = pca.explained_variance_ratio_
cum_var_exp = np.cumsum(var_exp)

fig, ax = plt.subplots()

ax.bar(
    range(36),
    var_exp,
    alpha=0.5,
    align='center',
    label='individual explained variance')

ax.step(
    range(36),
    cum_var_exp,
    where='mid',
    label='cumulative explained variance')
```



![](img/cae2854033051047b827a2ff337bc3c4_287_0.png)

图 8.8. 成分列表中的累积和单独解释方差。

```python
ax.axhline(0.05, ls='dotted', color="black")
ax.set(ylabel='Explained variance ratio', xlabel='Principal components')
ax.legend(loc='best')
```

如你所见，前三个成分共同解释了原始方差的很大一部分；随后的成分（PCs）增加的比例相对较小，只有前几个成分达到了0.05的水平（图中以黑色虚线表示）。令人惊讶的是，我们看到仅第一个成分就能占到总方差的很大一部分。在建模方面，解释方差得分非常有价值：当你像我们之前所做的那样，在前两个成分中绘制文本时，可以安全地说，总解释方差等于以下简单的总和：

```python
print(var_exp[0] + var_exp[1])
```

```
0.5418467851531001
```

因此，PCA不仅生成了一个可视化结果，还给出了一个得分，表示该表示相对于原始数据的忠实程度。一方面，鉴于我们将完整的数据集压缩到了仅有两列的格式，这个得分是相对较高的。另一方面，我们必须意识到，其他成分可能仍然捕捉到了关于我们文本的相关信息，而这些信息在二维可视化中并未显示。

#### 8.4.3 载荷（Loadings）

PCA生成的成分是什么样子的？回想一下，在scikit-learn中，一旦PCA对象被拟合，我们就可以轻松地检查这些成分：

```python
pca = sklearn.decomposition.PCA(n_components=2).fit(v_documents)
print(pca.components_)
```

```
array([[-0.01261718, -0.17502663, 0.19371289, ..., -0.05284575,
        0.15797111, -0.14855212],
       [ 0.25962781,  0.0071369,  0.05184334, ..., -0.05141676,
       -0.06927065,  0.04312771]])
```

事实上，将拟合好的pca对象应用于新数据（即transform()步骤），相当于原始数据矩阵与成分矩阵的相当直接的乘法运算。scikit-learn增加的唯一一步是减去原始矩阵的列均值，以便将值以零为中心。（暂时不要介意transpose()方法，我们稍后会解释。）

```python
X_centered = v_documents - np.mean(v_documents, axis=0)
X_bar1 = np.dot(X_centered, pca.components_.transpose())
X_bar2 = pca.transform(v_documents)
```

结果正如你可能预期的那样，是一个形状为36 x 2的矩阵，即我们之前已经使用过的坐标对。我们在此代码块中使用的numpy.dot()函数指的是所谓的点积，这是一种特定类型的矩阵乘法（参见第3章）。这种矩阵乘法也称为线性变换，其中每个新成分都会为每个原始特征分数分配一个特定的权重。这些权重，即成分矩阵中包含的数字，通常也被称为载荷，因为它们反映了每个词对每个主成分的重要性。PCA的一个巨大优势是它允许我们以非常直观的方式检查和可视化这些权重或载荷，这使我们能够更具体地解释可视化结果：我们也可以在散点图中绘制词载荷，因为我们可以将成分分数与向量化器词汇表中的原始单词对齐。为了方便起见，我们首先转置成分矩阵，这意味着我们翻转矩阵并将行向量转换为列向量。

```python
print(pca.components_.shape)
comps = pca.components_.transpose()
print(comps.shape)
```

```
(2, 65)
(65, 2)
```

这也是为什么我们几个代码块之前需要transpose()方法，因为我们必须确保X和成分矩阵的维度匹配。现在我们可以更容易地将这个转置矩阵与我们的向量化器词汇表进行“配对”，并根据它们在PC1上的载荷对这些单词进行排序：

```python
vocab = vectorizer.get_feature_names()
vocab_weights = sorted(zip(vocab, comps[:, 0]))
```

我们现在可以检查这个排名列表的顶部和底部，以找出哪些项目在PC1上具有最强的载荷（无论是正向还是负向）：

```python
print('Positive loadings:')
print('\n'.join(f'{w} -> {s}' for w, s in vocab_weights[:5]))
```

```
Positive loadings:
a -> -0.10807762935669124
ac -> 0.1687221258690923
ad -> 0.09937937586060344
adhuc -> -0.14897266503028866
ante -> -0.006326890556843035
```

```python
print('Negative loadings:')
print('\n'.join(f'{w} -> {s}' for w, s in vocab_weights[-5:]))
```

```
Negative loadings:
uidelicet -> -0.052845746442774184
unde -> 0.17621949750358742
usque -> -0.03736204189807938
ut -> -0.1511522714405677
xque -> 0.013536731659158457
```

现在我们理解了每个单词对每个成分都有特定的“权重”或重要性，那么很清楚，除了文本之外，我们还应该能够在成分矩阵定义的二维空间中绘制单词。可视化结果如图8.9所示；其底层代码完全类似于我们之前的散点图代码：

```python
l1, l2 = comps[:, 0], comps[:, 1]

fig, ax = plt.subplots(figsize=(10, 10))
ax.scatter(l1, l2, facecolors='none')

for x, y, l in zip(l1, l2, vocab):
    ax.text(
        x, y, l, ha='center', va='center', color='darkgrey', fontsize=12)
```

如果我们首先绘制文本，然后将此图与载荷图叠加，就会变得真正有趣。我们可以通过在所谓的双轴上绘制载荷来实现这一点，该轴与我们首先绘制文本的轴相对。一个添加了额外信息的完整示例如下。生成的可视化结果如图8.10所示。

```python
import mpl_axes_aligner.align

def plot_pca(document_proj, loadings, var_exp, labels):
    # 首先绘制文本：
    fig, text_ax = plt.subplots(figsize=(10, 10))
    x1, x2 = documents_proj[:, 0], documents_proj[:, 1]
    text_ax.scatter(x1, x2, facecolors='none')
    for p1, p2, author in zip(x1, x2, labels):
        color = 'red' if author not in ('H', 'G', 'B') else 'black'
        text_ax.text(
            p1,
            p2,
            author,
            ha='center',
            color=color,
            va='center',
            fontsize=12)

    # 在轴标签中添加方差信息：
    text_ax.set_xlabel(f'PC1 ({var_exp[0] * 100:.2f}%)')

    text_ax.set_ylabel(f'PC2 ({var_exp[1] * 100:.2f}%)')

    # 现在绘制载荷：
    loadings_ax = text_ax.twinx().twiny()
    l1, l2 = loadings[:, 0], loadings[:, 1]
    loadings_ax.scatter(l1, l2, facecolors='none')
    for x, y, loading in zip(l1, l2, vectorizer.get_feature_names()):
        loadings_ax.text(
            x,
            y,
            loading,
            ha='center',
            va='center',
            color='darkgrey',
            fontsize=12)

    mpl_axes_aligner.align.yaxes(text_ax, 0, loadings_ax, 0)
    mpl_axes_aligner.align.xaxes(text_ax, 0, loadings_ax, 0)
    # 添加穿过原点的线：
    plt.axvline(0, ls='dashed', c='lightgrey', zorder=0)
    plt.axhline(0, ls='dashed', c='lightgrey', zorder=0)
```

```python
# 拟合 PCA：
pca = sklearn.decomposition.PCA(n_components=2)
documents_proj = pca.fit_transform(v_documents)
loadings = pca.components_.transpose()
var_exp = pca.explained_variance_ratio_

plot_pca(documents_proj, loadings, var_exp, authors)
```

这样的图是很好的可视化工具，因为它们显示了数据集中主要的文体结构，同时指出了每个成分的可靠性。此外，载荷清楚地表明了哪些词在确定文本之间的关系方面发挥了重要作用。位于图最左侧的载荷可以说是绘制在同一区域的文本的典型特征。正如你在本分析中所看到的，有一些非常常见的词元被三位作者以相当不同的方式使用：Hildegard经常使用 *in*（可能是因为她总是描述她*在*异象中见证的事物），而 *et* 的高频使用则揭示了Guibert散文中长句、并列句的使用。Bernard of Clairvaux经常使用 *non*，这可能是他喜爱对立推理的结果。比喻地说，载荷可以被解释为小的“磁铁”：在绘制散点图时，你可以想象首先绘制载荷。接下来，文本被放置在图的中央，然后根据它们的词频，它们被这些词“磁铁”吸引，这最终决定了它们在图中的位置。

因此，载荷图是解释PCA结果的一个绝佳工具。在这方面，聚类树更像一个黑匣子，但这些树状图可以用来可视化更大的数据集。从理论上讲，仅限于两三个维度的PCA可视化并不旨在可视化包含超过大约三到四部作品的大型数据集，因为两个维度只能显示有限的信息（Binongo and Smith 1999）。从理论角度来看，最后一个优势是，PCA显式地尝试对我们已知存在于词变量之间的相关性进行建模。距离度量，例如Delta或聚类分析中使用的曼哈顿距离，在这方面要“天真”得多，因为它们没有显式地建模这种微妙的相关性。

我们现在准备好将作者存疑的其他文本纳入分析——这些文本在图8.11中以红色显示，但我们排除了之前分析过的Bernard of Clairvaux的测试文本。我们分析的阶段已经达到了结果应该与本章开头所示的图相当相似的程度，因为我们尽可能地遵循了原始的实现。这些来源不明的文本是



![](img/cae2854033051047b827a2ff337bc3c4_293_0.png)

图 8.11. 对三位作者的9篇文本进行主成分分析（前两个维度）的词语载荷。红色文本表示作者身份存在争议的文本。

可以明显看出，这些文本被吸引到由吉贝尔的样本（以G_为前缀）所主导的区域；因此，散点图揭示出，在功能词频率方面，这些有争议的文档与吉贝尔·德·热姆布洛的著作集（他是希尔德加德的最后一位秘书）的相似度，远高于与神秘主义者本人著作的相似度。从这项分析中我们至少可以得出结论：这些写作样本不能被视为希尔德加德写作风格的典型代表，这应该会引起对其真实性的怀疑，并结合其他历史证据进行考量。

```python
all_documents = preprocessing.scale(np.vstack((v_documents, v_test_docs)))
pca = sklearn.decomposition.PCA(n_components=2)
documents_proj = pca.fit_transform(all_documents)
loadings = pca.components_.transpose()
var_exp = pca.explained_variance_ratio_

plot_pca(documents_proj, loadings, var_exp,
         list(authors) + test_titles[1:])
```

### 8.5 结论

作者身份鉴定是语文学中一个古老而重要的问题，但如今，文体鉴定问题正在一个更加多样化的领域中被研究，包括法医语言学和网络安全研究。计算建模本身就为许多与社会相关的问题带来了附加值，并且在执行这项困难任务时，通常比人类读者偏见更少。然而，任何在人文领域进行的严肃鉴定研究都不应仅仅依赖于硬性的数字：必须始终仔细考虑额外的、文本外部的证据，并且每当遇到与常规研究结果截然相反的归属结果时，都应引起担忧。

与此同时，文体计量学常常带来新的定量证据，可能会对有关文本作者身份的先入之见提出质疑。例如，上述案例研究就对一个几个世纪以来作者身份毫无争议的文本提出了有趣的问题。同时，读者应该注意到，参与这项研究的希尔德加德学者（Jeroen Deploige 和 Sarah Moons）仍然选择将有争议的文本编辑为希尔德加德《作品全集》的一部分，因为与她作品的联系是明确无误的。这应该提醒我们，作者身份和真实性往往更多的是一个（概率性的）程度问题，而非性质上的（二元）区别。正是由于这些学术上的渐变，定量方法有助于客观化我们自身的直觉。

### 8.6 延伸阅读

文体计量学是数字文本分析中一个受欢迎且快速发展的分支。然而，技术介绍和教程在该领域仍然稀缺，尤其是在Python方面。Baayen广受好评的关于R语言分析的书包含许多有用的章节（Baayen 2008），Jockers的入门书也是如此（Jockers 2014）。专门针对作者身份问题，三篇相对技术性的综述论文通常被列为奠基性读物：Koppel, Schler, and Argamon (2009), Stamatatos (2009), and Juola (2006)。一些近期的合集，例如Schreibman, Siemens, and Unsworth (2004) 或 Siemens and Schreibman (2008)，包含关于文体计量学和定量文体学的相关章节。

#### 练习

##### 简单

尤利乌斯·凯撒（公元前100-44年），著名的罗马政治家，也是一位成就斐然的拉丁散文作家。他以其战争评论集而闻名，其中包括记述内战的《内战记》（*Bellum Civile*）和报道其在高卢军事远征的《高卢战记》（*Bellum Gallicum*）。

凯撒亲自撰写了这些文本的大部分内容，但《高卢战记》第八卷除外，该卷据信是由凯撒的一位将军奥卢斯·希尔提乌斯所写。另外三部战争评论流传于凯撒的传统中，有时被归功于凯撒本人：《亚历山大里亚战记》（Bellum Alexandrinum）、《阿非利加战记》（Bellum Africum）和《西班牙战记》（Bellum Hispaniense）。然而，究竟谁真正撰写了这些作品仍然不清楚：例如，凯撒的古代传记作者苏埃托尼乌斯暗示，剩下的作品要么是希尔提乌斯，要么是另一位名叫奥皮乌斯的将军所写。

Kestemont 等人 (2016) 通过文体计量学的论证认为，希尔提乌斯很可能撰写了其中另一部作品，而另外两部评论可能既不是凯撒也不是希尔提乌斯所写。尽管这项发表使用了相当复杂的作者身份验证技术，但像上一节介绍的简单的聚类分析也可以用来构建类似的论证。我们将在接下来的一组练习中进行。

数据集存储为一个压缩的 tar 归档文件 `caesar.tar.gz`，可以使用以下代码行解压缩：

```python
import tarfile

tf = tarfile.open('data/caesar.tar.gz', 'r')
tf.extractall('data')
```

解压缩归档文件后，您可以在 `data/caesar` 下找到一系列文本，这些文本代表了我们从这些作品中提取的连续的1000个单词的片段。例如，纯文本文件 `caesar_civ3_6.txt` 代表凯撒的内战评论第三卷的第六个1000词样本，而希尔提乌斯对《高卢战记》第八卷的贡献则以 `hirtius_gal8` 为前缀。包含代码 `alex`、`afric` 和 `hispa` 的样本包含了那些有争议的战争评论。

1.  从磁盘加载文本，并将它们存储在一个列表（texts）中。为每个文本保留一个描述性标签（例如 gal18）在一个并行列表（titles）中，并用作者标签填充另一个列表（authors）。语料库中有多少文本？
2.  使用 CountVectorizer 对象将文本转换为向量空间模型，并仅保留出现频率最高的10,000个词。打印向量空间模型的形状，并确认行数和列数是否正确。
3.  将计数归一化为相对频率（即，应用 L1 归一化）。

##### 中等

1.  使用归一化频率计算语料库中所有文档之间的成对距离。选择合适的距离度量标准，并说明选择理由。
2.  在计算出的距离矩阵上运行层次聚类分析。使用函数 plot_tree() 将结果绘制为树状图。哪篇有争议的文本在风格上总体上最接近希尔提乌斯的第八卷？
3.  尝试使用其他一些距离度量标准，并重新计算树状图。选择特定的距离度量标准对结果有何影响？

##### 具有挑战性

开膛手杰克是19世纪最著名和最臭名昭著的连环杀手之一。或许是因为他从未被抓获或确认身份，围绕伦敦白教堂区谋杀案的谜团随着时间的推移而愈发加深。在谋杀案发生期间（以及随后几年），据称开膛手杰克向警方发送了大量信件，宣布和/或描述他的罪行，这为罪行蒙上了更深的神秘色彩。然而，有多个原因表明，大多数此类信件的真实性一直备受争议。

在最近的一项研究中，Nini (2018) 使用文体计量学方法对这些信件的合法性提出了新的见解。Nini 解释说，其合法性值得怀疑，因为有相当数量的信件是从英国各地的不同地方寄出的，这虽然并非严格不可能，但使得它们来自同一发送者的可能性降低。正如 Nini (2018) 所解释的，这增加了许多信件是骗局的怀疑，甚至可能是记者为了增加报纸销量而写的。

Nini 的研究特别关注四封早期信件，这些信件不晚于1888年10月1日被伦敦警方收到：至关重要的是，这些信件早于最早信件的内容在公众中广泛传播。这四封“出版前”信件在数据集中通过以下简写代码的存在来标识：SAUCY JACKY、MIDIAN、DEAR BOSS、FROM HELL。如果这些文档由同一个人所写，这将构成关键的历史证据，或者正如 Nini 所指出的：“这四个文本尤其重要，因为任何将它们联系起来的语言相似性都不能用媒体的影响来解释，而对于其他文本，这种解释则不能被排除。”

在接下来的练习中，我们将尝试复制他的一些发现，并评估这些“出版前”信件是否由同一个人所写。

1.  Nini (2018) 中使用的开膛手杰克语料库保存在压缩的 tar 归档文件 data/jack-the-ripper.tar.gz 中。将文本文件加载到一个列表中，并将文件名转换为清晰易读的标签列表（即，取实际文件名并移除扩展名）。使用 scikit-learn 的 CountVectorizer 构建文本的向量空间模型。根据原始论文 (Nini 2018)，有一些关键的预处理细节可用

这些选项允许你在实例化 CountVectorizer 时近似作者的方法。请查阅在线文档：³

-   该论文依赖词组二元特征（即两个连续单词的序列），而非我们之前所做的单独单词或单词“一元特征”（参见 `ngram_range` 参数）。
-   由于所有文本都相对较短，Nini 避免使用实际词频（因为这可能不可靠），而是使用二元特征（参见 `binary` 参数）。
-   作者详细阐述了为何选择移除一组八个非常常见的二元词组，这些词组在语料库中超过20%的文档中出现（参见 `max_df` 参数）。
-   作者明确允许单字母单词进入词汇表（例如 I 或 a），因此请确保重复使用上面使用的 `token_pattern` 正则表达式，而不是默认设置。最后，使用 `sklearn.preprocessing.scale()` 以按列的方式（`axis=1`）标准化结果矩阵中的值。

2.  使用余弦距离度量和 Ward 连接法（如论文所述）对语料库进行层次聚类分析。生成的树状图将难以阅读，因为它比本章示例有更多叶节点。首先，通读 `scipy.cluster.hierarchy` 中 `dendrogram()` 函数的文档。接下来，定制现有的 `plot_tree()` 函数以提高图表的可读性：

    -   将 “orientation” 参数更改为垂直树（即叶节点在 Y 轴上）。在这种新设置下，你可能还需要调整 `leaf_rotation` 参数。
    -   找到一种方法为“出版前信件”节点着色。这并非易事，因为你需要在绘制图表后访问其中的标签，同时还需要从 `dendrogram()` 函数返回的字典中提取一些信息。
    -   提供足够大的 `figsize` 以使生成的图表尽可能清晰可读（例如 `(10, 40)`）。

    结果是否证实了 Nini (2018) 的结论，即其中一些“出版前信件”很可能出自同一作者之手？哪些信件是（或不是）？

3.  本章描述的 PCA 分析有助于更深入地理解文本间距离背后的基础特征。在语料库上运行主成分分析，并使用上面定义的 `plot_pca()` 函数绘制结果。然而，起初散点图可能非常难以阅读。对现有代码实施以下自定义：

    -   将出版前信件着色为红色。
    -   由于词汇表比上面大得多，我们需要使可视化更清晰。通过选择前两个主成分中具有最极端值的载荷，来限制传递给 `plot_pca()` 的载荷数量。一种方法是将每个单词的两个主成分得分相互相乘，然后取绝对值。如果结果得分排列正确，最高值将揭示最极端、因此也是最有趣的载荷。

    Nini 认为四封出版前信件中有一封与其他三封的作者出处不同。你能找出这封信中典型的、而其他信件中非典型的特定二元词组吗？

## 9 美国最高法院判决意见的主题模型，1900–2000年

### 9.1 引言

在本章中，我们将使用一种无监督的文本模型——混合成员模型或“主题模型”——来揭示美国最高法院发布判决文本中的趋势。与许多国家法院一样，法院发布的判决往往涉及可以归为少数几个类别的主题，如合同法、刑事诉讼、民权、州际关系和正当程序。根据年代的不同，法院发布与这些法律领域相关的判决的频率差异巨大。例如，与刑事诉讼相关的判决（例如，关于可采纳证据和可接受警务实践的规定）在20世纪70年代和80年代很常见，但在今天却很少见。正如人们所预料的，海事法在1950年之前涉及的案件远多于现在。主题模型可以用来使这些趋势变得可见。

对趋势的这种探索主要旨在说明无监督方法在文本标注方面的有效性。标注特定最高法院判决讨论了哪些法律领域，历史上需要法律专家的参与。由于法律专家通常成本高昂，这些标签非常昂贵。更重要的是，对于非专家以及除了执行标注的专家之外的其他专家来说，这些标签的产生过程是不透明的。因此，能够在没有人工标注文本的情况下粗略识别判决中讨论的主题，对该领域的学者具有相当大的吸引力。¹

本章描述了混合成员模型如何在没有人类读者直接监督或标注的情况下，粗略识别判决的主题。为了说明我们的方向，考虑图9.1，它显示了1903年至2008年间每年判决中与“主题”相关的所有单词的比例，该主题的特征是频繁出现诸如school、race、voting、education和minority等词。（模型识别这些特定词的方式在第9.3.1节中描述。）熟悉美国历史的人不会惊讶地看到，与这个频繁共现词组（*school*、*race*、*voting*、*education* 和 *minority*）相关的（稍后将描述）判决数量在20世纪50年代末急剧增加。橙色垂直线显示了1954年，即 *Brown v. Board of Education of Topeka*（347 U.S. 483）判决的年份。该判决裁定，学区（美国某州内负责教育的政府实体）不得为黑人和白人学生设立分开的学校。*Brown v. Board of Education of Topeka* 是几项与少数族裔民权和投票权相关的判决之一：1960年代和1970年代见证了多项对处理美国民权运动核心问题的两部标志性法律的法律挑战：1964年《民权法案》和1965年《投票权法案》。²

为了理解无监督的混合成员模型如何允许我们识别语义相关的词组以及这些词组随时间流行的趋势，我们首先介绍一类更简单的无监督模型，它们是混合成员模型的基本构建块：混合模型。介绍完混合模型后，我们将转向文本数据的混合成员模型，即俗称的主题模型。在本章结束时，你应该已经对主题模型有足够的了解，可以使用它来对任何大型文本语料库进行建模。

### 9.2 混合模型：泰特美术馆的艺术品尺寸

混合模型是*无监督模型*的范例。顾名思义，无监督模型不是监督模型。监督模型，如最近邻分类器（参见第3章和第8章）或逻辑回归，在有标签示例和决策规则形式描述的背景下“学习”做出正确的预测。从这个特定意义上说，它们是受监督的。这些监督模型通常根据它们所做的预测进行评估：给它们一个输入，它们会产生一个输出或输出上的分布。例如，如果我们有一个预测17世纪法国戏剧类型（悲剧、喜剧或悲喜剧）的模型，我们提供给模型的输入是戏剧的文本，输出是类型标签或标签上的概率分布。如果我们输入皮埃尔·高乃依的《熙德》（1636年）的文本，模型可能以10%的概率预测悲剧，20%预测喜剧，70%预测悲喜剧。³

相比之下，无监督模型不涉及依赖标记数据的决策规则。无监督模型押注数据中的模式足够强大，以至于不同的潜在观测类别会“显现”出来。（这也是聚类分析背后的一般直觉（见第8.3节）。）我们将用一个例子来具体说明这个想法。经典的无监督模型是正态（或高斯）*混合模型*，该模型的典型设置是当数据具有多峰性时。在本节中，我们使用来自英国四个艺术博物馆约63,000件二维艺术品的尺寸观测值来估计正态混合模型的参数。这样做不会使我们远离主题建模——正态分布的混合出现在许多主题模型变体中——并且应该能清楚我们所谓的无监督模型是什么意思。

我们通过验证来自四个博物馆（泰特美术馆）的艺术品尺寸具有显著的多峰性来开始分析。首先，我们需要加载数据。一个包含艺术品描述元数据的CSV文件存储

---

³ [https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.CountVectorizer.html](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.CountVectorizer.html)。

¹ 提供法律文本离散标签的主要商业供应商包括 Westlaw（由汤森路透拥有）和 LexisNexis（由 RELX Group，前身 Elsevier 拥有）。

² 对《投票权法案》提出挑战的一个例子是由白人占多数的州政府提起的 *South Carolina v. Katzenbach*（383 U.S. 301）。在 *South Carolina v. Katzenbach* 案中，南卡罗来纳州认为《投票权法案》的一项规定侵犯了该州管理自己选举的权利。在《投票权法案》之前，像南卡罗来纳这样的州通过识字测试和人头税来阻止或以其他方式阻止非白人投票，从而行使他们的“权利”。2013年，最高法院五名共和党任命的法官削弱了《投票权法案》的一项基本条款，为佐治亚州等州重新实施选民阻挠措施铺平了道路（V. Williams 2018）。

³ 《熙德》传统上被归类为悲喜剧（参见第3章）。



#### 1900–2000年美国最高法院意见书主题模型

为了了解我们版本数据集中所有艺术品宽度和高度的分布情况，我们使用以下代码块，利用所有记录生成这两个特征的平滑直方图（"核密度估计"）。这些直方图如图9.2所示。

```python
import matplotlib.pyplot as plt
import numpy as np

fig, axes = plt.subplots(1, 3, figsize=(10, 6))
df.plot(
    x='width_log10',
    y='height_log10',
    kind='scatter',
    alpha=0.02,
    ax=axes[0])
axes[0].set(xlabel=r'Width ($\log_{10}$)', ylabel=r'Height ($\log_{10}$)')

df['width_log10'].plot(
    kind='density', title=r'Width ($\log_{10}$)', ax=axes[1])
df['height_log10'].plot(
    kind='density', title=r'Height ($\log_{10}$)', ax=axes[2])
xlim = (1.2, 3.8)
axes[1].set_xlim(*xlim)
axes[2].set_xlim(*xlim)
plt.tight_layout()
```

仔细观察测量值的分布，我们可以看到不止一个明显的众数。上面的图表应使我们怀疑，我们可能正在处理三个（或更多）不同单峰分布的叠加。如果我们确信确实存在三个正态分布的叠加，那么我们看到的三个众数就是底层分布的众数。

让我们假设这里确实存在三个潜在（或组成）正态分布来继续讨论。我们可以通过假设观察到的每个样本都来自这三个分布之一，来将这一直觉形式化。我们假设的这种形式化最终足以指定一个特定的概率分布（也称为抽样模型）。这个模型被称为正态（或高斯）混合模型。（混合模型可以与任意分布相关联；正态分布是最常用的。）二维正态混合模型有多个我们需要估计的参数。这个过程在原理上与估计单个正态分布的参数没有区别——例如，使用样本均值和样本协方差。（关于参数估计的讨论，请参见第6章。）除了三个潜在正态分布的均值和协方差外，我们还需要估计混合比例。（混合比例有时称为混合权重或组成权重（Bishop 2007, 110–113））。混合比例也是模型的参数。这些参数有特殊的解释：它们可以解释为描述来自每个潜在正态分布的样本比例。因为每个观测值必须来自这三个分布之一，所以混合比例之和为1。

在这种情况下，单个观测值 $x_i$ 的概率密度用符号表示如下：

$p(\vec{x}_i) = \theta_1 \text{Normal}(\vec{x}_i|\vec{\mu}_1, \Sigma_1) + \theta_2 \text{Normal}(\vec{x}_i|\vec{\mu}_2, \Sigma_2) + \theta_3 \text{Normal}(\vec{x}_i|\vec{\mu}_3, \Sigma_3)$

$0 \le \theta_i \le 1 \text{ for } i \in \{1, 2, 3\}$

$\theta_1 + \theta_2 + \theta_3 = 1$

其中 Normal($\vec{x}|\mu$, $\Sigma$) 是均值为 $\mu$、协方差为 $\Sigma$ 的二元正态分布的概率密度函数（pdf）。$^5$ 概率密度函数是概率质量函数的连续类比，在第6章中讨论过。

所有观测值的概率密度是单个观测值概率密度的乘积：

$p(\vec{x}) = \prod_{i}^{n} p(\vec{x}_i)$

$= \prod_{i}^{n} \theta_1\text{Normal}(\vec{x}_i|\vec{\mu}_1, \vec{\Sigma}_1) + \theta_2\text{Normal}(\vec{x}_i|\vec{\mu}_2, \vec{\Sigma}_2) + \theta_3\text{Normal}(\vec{x}_i|\vec{\mu}_3, \vec{\Sigma}_3)$ (9.1)

估计这个模型的参数 $\theta_1, \vec{\mu}_1, \Sigma_1, \theta_2, \vec{\mu}_2, \Sigma_2, \theta_3, \vec{\mu}_3, \Sigma_3$，可以采用不止一种方法。这里我们将使用广泛采用的策略，即通过找到使观测值概率最大化的值来估计参数。（这正是同样需要使用样本均值来估计正态分布参数 $\mu$ 的"最大似然"方法。）寻找正态混合模型参数的最大似然估计值的实用策略是成熟的。"期望最大化"是最常见的技术。在这个特定设置中（即具有三个分量的二元正态混合模型），策略的选择不会有太大差异。由于 scikit-learn 库提供了一种方便的方法来估计这里的参数，我们将使用它。以下几行代码足以估计所有感兴趣的参数：

```python
import sklearn.mixture as mixture

gmm = mixture.BayesianGaussianMixture(n_components=3, max_iter=200)
gmm.fit(df[['width_log10', 'height_log10']])

# order of components is arbitrary, sort by mixing proportions (decending)
order = np.argsort(gmm.weights_)[::-1]
means, covariances, weights = gmm.means_[order], gmm.covariances_[order], gmm.weights_[order]

# mu_1, mu_2, mu_3 in the equation above
print("$\mu$'s =", means.round(2))
# Sigma_1, Sigma_2, Sigma_3 in the equation above
print("$\Sigma$'s =", covariances.round(4))
# theta_1, theta_2, theta_3 in the equation above
print("$\Theta$'s =", weights.round(2))
```

$\mu$'s = array([[2.45, 2.4 ],
       [2.01, 2.21],
       [2.27, 2.05]])
$\Sigma$'s = array([[[0.1114, 0.1072],
       [0.1072, 0.1283]],

       [[0.0047, 0.0042],
       [0.0042, 0.0047]],

       [[0.0001, 0.0001],
       [0.0001, 0.0001]]])
$\Theta$'s = array([0.68, 0.21, 0.11])

更清晰地说，参数估计值为：

$\hat{\mu}_1 = (2.45, 2.4)$  $\hat{\Sigma}_1 = \begin{bmatrix} 0.11 & 0.11 \\ 0.11 & 0.13 \end{bmatrix}$

$\hat{\mu}_2 = (2.01, 2.21)$ $\hat{\Sigma}_2 = \begin{bmatrix} 0.005 & 0.004 \\ 0.004 & 0.005 \end{bmatrix}$

$\hat{\mu}_3 = (2.27, 2.05)$ $\hat{\Sigma}_3 = \begin{bmatrix} 0.0001 & 0.0001 \\ 0.0001 & 0.0001 \end{bmatrix}$

$\hat{\theta} = (0.68, 0.21, 0.11)$

---

数据以压缩形式 `tate.csv.gz` 存放在数据文件夹中。我们使用以下几行代码加载它并检查前两条记录：

```python
import pandas as pd

df = pd.read_csv("data/tate.csv.gz", index_col='artId')
df[[
    "artist", "acquisitionYear", "accession_number", "medium", "width",
    "height"
]].head(2)
```

| artist | acquisitionYear | accession_number | medium | width | height |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Blake, Robert | 1,922.00 | A00001 | Watercolour, ink, chalk and graphite on paper.... | 419 | 394 |
| Blake, Robert | 1,922.00 | A00002 | Graphite on paper | 213 | 311 |

在这里我们可以看到，前几个条目与罗伯特·布莱克（1762–1787）有关。第一个条目是一件使用水彩、墨水、粉笔和石墨在纸上创作的艺术品。它的宽度为419毫米，高度为394毫米。⁴

在继续之前，我们将过滤掉18条记录，否则这些记录会挑战我们的模型并使可视化更加困难。数据集中的绝大多数记录涉及中等尺寸的素描、绘画和画作。（宽度的第99百分位数约为2米。）然而，数据集确实包括一些使用铝、钢和大理石等材料的巨型作品。下面第一行代码将我们的分析限制在宽度小于8米且高度小于8米的艺术品上，过滤掉所有这些巨型作品。第二行代码将我们的分析限制在宽度至少20毫米且高度至少20毫米的艺术品上。这有助于过滤掉那些可能将深度错误地记录为高度或宽度的艺术品。

```python
df = df.loc[(df['width'] < 8000) & (df['height'] < 8000)]
df = df.loc[(df['width'] >= 20) & (df['height'] >= 20)]
```

因为我们将使用正态分布来建模数据，所以我们取测量值的对数（以10为底），这将使我们使用该模型所暗示的，即每个观测值都来自正态分布，变得更加可信。这种转换的代价很小：我们必须记住，我们的值是在对数尺度上，其中2等于100毫米，3等于1000毫米，依此类推。

```python
import numpy as np

df["width_log10"] = np.log10(df["width"])
df["height_log10"] = np.log10(df["height"])
```

> ⁴截至撰写本文时，可以在 https://www.tate.org.uk/art/artworks/blake-a-figure-bowing-before-a-seated-old-man-with-his-arm-outstretched-in-benediction-a00001 查看这件作品。

^5 即，Normal($x|\mu$, $\Sigma$) 是 $p(x|\mu, \Sigma) = \frac{1}{(2\pi)^p} |\Sigma|^{-1/2} \exp -\frac{1}{2} (x-\mu)^T \Sigma^{-1} (x-\mu)$ 的简写，其中 $x$ 和 $\mu$ 是 $p$ 维向量，$\Sigma$ 是 $p \times p$ 协方差矩阵。这里 $p$ 是2，因为我们正在对宽度和高度的观测值进行建模。



其中，参数上方的尖帽符号表示它们是假设的潜在分布参数的估计值。

在上面的代码块中，我们可以看到scikit-learn将混合比例称为“权重”，并且观测值被分配到了三个成分分布中。表达公式9.1所指定的正态混合模型的一种等价方式，明确展示了单个观测值与潜在分布之间的关联。在这里详细讨论并给出这个例子的原因，将在下一节变得清晰。想象一下，每件艺术品的宽度和高度测量值都来自三个总体中的一个。我们如何得到所观测样本的生成故事将包含以下要素：

1.  对于每个潜在分布 $k \in \{1, 2, 3\}$，从一个先验分布中抽取均值和协方差参数 $\mu_k$ 和 $\Sigma_k$。⁶
2.  对于每件艺术品 $i$
    *   以概率 $\theta_1$、$\theta_2$ 和 $\theta_3$，抽样其潜在归属 $z_i$，其中 $z_i \in \{1, 2, 3\}$；
    *   从相关的正态分布 Normal($\mu_{z_i}$, $\Sigma_{z_i}$) 中抽样艺术品 $i$ 的宽度和高度。

虽然我们的模型增加了许多新变量（$z_i$），但不难证明，对于任何观测集合，该叙述所赋予的概率与公式9.1所描述模型赋予的概率是相同的。

图9.3中的图通过绘制椭圆，可视化了我们刚刚估计的潜在正态分布，这些椭圆指示了根据每个潜在正态分布，观测值可能被发现的位置。图9.3包含了额外信息。它还显示了对于每个观测值，哪个成分分布最有可能负责产生该观测值。值得注意的是，这些潜在归属与三类艺术品合理地对应得很好。几乎所有的布面油画都与最大的潜在类别1相关。大多数蚀刻画和版画属于潜在类别2。而超过95%的潜在类别3的艺术品是纸上使用墨水或石墨的素描。⁷

有多种方式可以解释这个结果，尽管模型没有提供关于候选类别或将实例分配到类别的信息，但它仍然“分类”了艺术品。此时，我们不想提供任何特定的解释，只是将该模型作为无监督模型的一个例子。但是，我们要提醒读者，不要将从混合模型或混合成员模型中得出的归属具体化。当处理由人类产生的制品，如文本和艺术品时，混合模型和主题模型应被视为探索性数据分析的有用工具，仅此而已。

⁶ 这种情况下常见的先验分布是正态-逆威沙特分布（Hoff 2009, chp. 7）。
⁷ 我们将重现这些发现作为练习。请注意，我们泰特美术馆数据中超过60%的记录与J.M.W. Turner (1775–1851) 相关。泰特美术馆收藏了超过30,000件Turner的作品（油画、水彩画和素描）。

![图9.3。泰特艺术品的无监督模型。散点图点是观测到的宽度和高度对。颜色表示预测的潜在类别。虚线对角线上的点是正方形，宽度等于高度。](img/cae2854033051047b827a2ff337bc3c4_307_0.png)

很大程度上由于其在最小人工干预下识别显著模式的成功，混合模型是数据分析的主力。如果我们能够描述一个生成过程——一个以概率分布为中心角色的叙述——它产生了观测到的样本，那么我们通常可以对感兴趣的特征进行建模，而无需依赖人类专家提供的标签。在任何专家标签不可靠、昂贵或原则上不可取的环境中，这都很方便。此外，在历史数据分析中，我们经常面临这样的情况：描述潜在感兴趣特征的“专家标签”原则上不可用，因为它们只能由同时代的人提供（而这些人已不在世）。在这种情况下，无监督模型可以提供一种前进的方向。

如果这个特定的例子——用正态分布对艺术品的宽度和高度建模——看起来与文本文档的形态建模相去甚远，我们向您保证它是相关的。虽然我们下面描述的标准主题模型（“潜在狄利克雷分配”）没有采用正态混合模型，但其他主题模型确实有。对历史学家而言，一个令人感兴趣的模型是“动态主题模型”，它使用正态分布对大型文档语料库中随时间变化的词语使用进行建模（Blei and Lafferty 2006; Glynn et al. 2018）。另一个采用正态分布的主题模型是“相关主题模型”，已被用于研究科学史（Blei and Lafferty 2007）。一个采用狄利克雷分布而非正态分布的模型更为人所知，是因为前者的数学可处理性：在处理狄利克雷分布和分类分布的组合时，可以进行简化，而处理正态分布和分类分布的组合时则不能。这些数学简化降低了估计模型参数的计算负担。如果未来的计算约束消失，涉及（逻辑）正态分布的主题模型可能会更频繁地使用，因为它们比标准主题模型中的狄利克雷分布更具表现力。<sup>8</sup>

### 9.3 文本的混合成员模型

混合成员模型是我们刚刚遇到的混合模型的推广。当应用于文本数据时，混合成员模型通常被称为“主题模型”。“主题模型”这个名称并不是特别有信息量。（这就像把我们的艺术品模型称为“形态模型”一样（不）有用。）混合成员模型使我们能够自动区分数据中的不同观测组，其中每个组都有其自己特定的混合模型。例如，在我们的艺术品模型中，每个组可能是一个不同的博物馆藏品，或者，当我们的观测是大型语料库中的单个词时，每个观测“组”就是一个文档。

在本章中，我们感兴趣的是通过美国最高法院发布的判决意见来探索其历史。为了使用混合成员模型对文档进行建模，我们需要对现有的混合模型进行两项修改。首先，我们需要将正态分布替换为更适合建模非负计数（如词频）的分布。在这种情况下，我们将使用分类分布，这是可用的最简单的离散数据模型之一。分类分布是伯努利分布的多变量版本。（离散概率分布在第6章讨论）。其次，我们需要允许每个观测（文档）关联其自己特定的混合比例集合。如果我们想继续与艺术品模型的类比，我们需要稍微调整一下故事。如果我们有来自不同博物馆的多个不同艺术品藏品，一个混合成员模型将为每个博物馆分别推断混合比例。如果我们这样做——并拟合一个艺术品的混合成员模型——一组艺术品将扮演与语料库中单个文档相同的角色。

在最高法院语料库的情况下，我们观察到的是词，被分组到文档中。我们的文档将是由个别法官发布的*意见书*。虽然许多公布的最高法院判决有一个代表多数派书写的单一作者，但许多判决包含不同的文件，即不同作者的意见书。一位强烈反对

<sup>8</sup> 对于有兴趣在主题模型的背景下比较正态分布（以逻辑正态分布的形式出现）和狄利克雷分布的读者，可以在Mimno (2012b) 的第4章找到全面的评述。



多数意见法官可能会撰写一份“异议意见”。同意多数决定但希望提供额外或替代性理由的法官会撰写“协同意见”，并贡献自己的观点。这些文本中的每一份都算作一份“文件”。⁹

每份文本，连同引用、发布年份等关联元数据，都以行分隔的JSON格式存储在压缩文件`data/supreme-court-opinions.jsonl.gz`中。Pandas库知道如何读取这类数据，前提是先解压缩。下面的代码块将语料库加载到一个DataFrame中，并显示与1944年判决*Korematsu v. United States*¹⁰相关的记录，该判决命令包括美国公民在内的日裔美国人进入拘留营。¹¹

```python
import os
import gzip
import pandas as pd

with gzip.open('data/supreme-court-opinions-by-author.jsonl.gz',
               'rt') as fh:
    df = pd.read_json(
        fh, lines=True).set_index(['us_reports_citation', 'authors'])

df.loc['323 US 214']
```

| authors | case_id | text |
|---|---|---|
| black | 1944-018 | \nOPINION BY: BLACK\nOPINION\nMR. JUSTICE BLAC... |
| frankfurter | 1944-018 | \nCONCUR BY: FRANKFURTER\nMR. JUSTICE FRANKFUR... |
| roberts_o | 1944-018 | \nDISSENT BY: ROBERTS; MURPHY; JACKSON\nMR. JU... |
| murphy | 1944-018 | \nMR. JUSTICE MURPHY, dissenting.\nThis exclus... |
| jackson_r | 1944-018 | \nMR. JUSTICE JACKSON, dissenting.\nKorematsu ... |

| authors | type | year |
|---|---|---|
| black | opinion | 1944 |
| frankfurter | concur | 1944 |
| roberts_o | dissent | 1944 |
| murphy | dissent | 1944 |
| jackson_r | dissent | 1944 |

上述记录显示，雨果·布莱克法官为法院撰写了多数意见。（最高法院的法官被授予“大法官”头衔，通常被称为“大法官”。）法兰克福特法官撰写了一份协同意见，而欧文·罗伯茨、弗兰克·墨菲和罗伯逊·杰克逊法官则撰写了异议意见。`text`变量存储了相关文本。下面的代码块显示了墨菲法官异议意见的前几行。

```python
print(df.loc['323 US 214'].loc['murphy', 'text'][:500])
```

> 墨菲大法官异议意见。以军事必要性为由，在没有戒严法的情况下，将“所有日裔人士，无论是否为外籍”，排除在太平洋海岸地区之外，不应被批准。这种排除跨越了“宪法权力的边缘”，并堕入了种族主义的丑陋深渊。在处理与战争进程和战事相关的事务时，我们必须给予军事当局的判断极大的尊重和考虑。

我们可以通过绘制年份的直方图来了解本语料库涵盖的时间跨度。图9.4显示，该语料库包含了从1794年到2008年间出版的34,677份文本。

```python
df['year'].hist(bins=50)
```

```python
df['year'].describe()
```

```
count    34,677.00
mean      1928.82
std         48.82
min       1794.00
25%       1890.00
50%       1927.00
75%       1974.00
max       2008.00
```

在对语料库包含的内容以及什么算作一份文件有了大致了解后，我们需要再采取一个步骤来获得我们的可观测项，即单个单词。构建词汇表和将存储为字符串的文本进行分词，此时应该是一项熟悉的任务了（参见第3章）。在第3章我们仔细构建了一个文档-词项矩阵，而在这里，我们让软件包scikit-learn为我们执行许多步骤。下面的代码块使用scikit-learn的`CountVectorizer`来为语料库中的34,677份意见构建一个文档-词项矩阵。为了使计算过程和后续对拟合模型的分析更简单，我们将忽略大小写，将所有单词转换为小写，并从词汇表中排除（罕见的）出现在少于100份文本中（约占文档的0.3%）的单词。我们还将使用scikit-learn内置的英语停用词列表来排除非常常见的单词（即“停用词”）。虽然移除低频词和停用词既不必要也不推荐（Schofield, Magnusson, and Mimmo 2017），但在本教学环境中，我们移除这些词是为了减少拟合主题模型所需的大量时间。

```python
import sklearn.feature_extraction.text as text

# min_df: 忽略出现在少于`n`份文档中的单词
# stop_words: 忽略非常常见的单词（"the", "and", "or", "to", ...）
vec = text.CountVectorizer(
    lowercase=True, min_df=100, stop_words='english')
dtm = vec.fit_transform(df['text'])

print(f'Shape of document-term matrix: {dtm.shape}. '
      f'Number of tokens {dtm.sum()}')
```

```
Shape of document-term matrix: (34677, 13231). Number of tokens 36139890
```

此时，我们对观测项（语料库中的单词）有了一个紧凑的表示，并按文档分组。这恰好是第3章介绍的熟悉的文档-词项矩阵。就我们当前的目的而言，我们可以坚持使用向量器返回的高效稀疏矩阵。文档-词项矩阵本身并不直接出现在混合成员模型中。我们在这里使用它，是因为它是一个方便且高效的数据结构，用于存储词频。

在混合成员模型中，每份最高法院文件$d$的单词$w_{d,1},w_{d,2},...,w_{d,n_d}$将与$K$个分类分布的混合相关联。在上一节中，三个潜在分布捕捉了艺术作品形态的异质性，而描述人类撰写文本的有用模型通常需要更多的潜在分布。一个典型的潜在分布数量是100、200或500。在主题建模的背景下，这个数字通常被称为我们相信模型应考虑到的“主题”或语义域的数量。$K$是模型的一个参数，但我们预先固定它。（存在一些文本混合成员模型可以从数据中推断$K$（Buntine and Mishra 2014）。在像这样的大型语料库进行探索性数据分析的背景下，大多数高于50的$K$值都会产生有用的结果。在实践中，时间和计算预算通常要求选择一个小于500的$K$。$^{12}$

然而，一旦我们确定了$K$的固定值，单个文档$d$（被视为一个单词序列$w_{d,1}, w_{d,2}, \ldots, w_{d,n_d}$）的混合模型形式，就类似于公式9.1中遇到的形式。主要区别在于成分分布的数量（$K$ 代替了两个）和所使用的分布类型（分类分布代替了正态分布）。单个单词的概率是所有主题上该单词的概率乘以当前文档中该主题的概率之和。用符号表示，文档的概率如下所示：

$$p(\vec{w}_d) = \prod_{i}^{n_d} p(w_{d,i}) = \prod_{i}^{n_d} \sum_{k}^{K} \theta_{d,k} \text{Categorical}(w_{d,i}|\vec{\phi}_k), \qquad (9.2)$$

其中$\text{Categorical}(x|\vec{\phi}_k) = \prod_{v}^{V} \phi_{k,v}^{x^{(v)}}$，我们将单词$x$编码为一个长度为$V$的“独热”向量，$x^{(v)}$是$x$的第$v$个分量。由于这个模型忽略了单词顺序，我们可以自由地使用我们文档-词项矩阵中的计数，选取$w_{d,1}$为文档-词项矩阵中与文档$d$关联的第一个单词，并一直继续到$w_{d,n_d}$，即与文档$d$关联的最后一个单词。

在上面的公式中，$\theta_{d,1}, \ldots, \theta_{d,K}$所扮演的角色与早期正态混合模型（公式9.1）中的成分权重相同。特定成分参数$\vec{\phi}_1, \ldots, \vec{\phi}_K$在这里所扮演的角色，与早期模型中的特定成分参数$(\vec{\mu}_1, \Sigma_1)$和$(\vec{\mu}_2, \Sigma_2)$相同。

在继续之前，让我们暂停一下，想象一下参数$\vec{\phi}_k$和$\vec{\theta}_d$在仅有两个潜在分布或“主题”建模少量最高法院文件的情况下，可能看起来是什么样子。假设在此文件中，撰稿人审议一个城市是否应以公共安全为由，限制个人和组织在公共街道上抗议——抗议者和反抗议者可能对对手或公众使用人身暴力。我们可以想象，那些希望集会的人会诉诸他们的言论自由权，论证说没有可以行使言论自由的公共空间，那么言论自由的价值就很有限。在一份总结这些对立观点的文件中，我们可能会想象两个截然不同的主题分布，每个分布都是词汇表上的一个概率分布：第一个分布会对*safety*、*injury*、*liability*和*damages*等词赋予高概率，而第二个分布会对*speech*、*assembly*、*rights*和*constitution*等词赋予高概率。此文件中的混合权重可能大致相等。而在其他完全聚焦于言论自由的意见中，分配给第二个主题的权重可能会占据主导。

$^{12}$那些担心选择特定$K$的人，应该考虑在不同的$K$设置下，计算其语料库中一小部分数据的留出似然。当增加$K$开始带来递减的回报时，就停止增加。在探索性数据分析中，选择一个“正确”的$K$值不应该成为关注点。



方程 9.2 是对单个文档相关词语的模型。然而，我们需要对语料库中所有 $D$ 个文档的所有词语进行建模。所有文档共享的潜在分布将使我们能够对文档间存在的语义同质性进行建模。允许每个文档拥有一组单独的混合权重将使我们能够尊重语料库的异质性。例如，某些文档会比其他文档更显著地体现某些潜在分布。$^{13}$

允许每个文档拥有不同的混合权重，是我们需要进行的第二项更改，以构建我们的混合成员模型。这种特定的混合成员模型通常被称为潜在狄利克雷分配 (Latent Dirichlet Allocation, LDA) (Blei, Ng, and Jordan 2003)。（同样的模型早前曾用于分析鸟类的遗传特征 (Pritchard, Stephens, and Donnelly 2000)。）“潜在狄利克雷分配”这个名字乍一看可能令人生畏，但实际上，它不应该是任何神秘感的来源。“潜在”指的是模型中潜在分布的概念，“狄利克雷”则命名了在成分分布参数 $\phi_{1:K}$ 和混合权重 $\theta_{1:D}$ 上最常用的先验分布。

类似于我们在第 9.2 节中对概率模型的描述，我们将通过其生成式叙述来描述这种混合成员模型 LDA。以下描述了我们如何得到给定的观测值（单个词语）。

首先，为混合成分（“主题”）$\phi_{1:K}$ 采样参数：
1.  对于每个成分 $k$，从 Dirichlet($\eta$) 中采样一个概率分布 $\phi_k$。
2.  对于每个文档 $d$，
    -  从一个参数为 $\alpha$ 的狄利克雷分布中，采样一个文档特定的混合权重集合 $\theta_d$；
    -  对于文档 $d$ 中的每个词语 $w_{d,i}$，
        -  从文档特定的混合权重 $\theta_d$ 中，采样一个词语特定的潜在混合成分 $z_{d,i}$；
        -  从潜在分布中采样一个词语，$w_{d,i} \sim \text{Categorical}(\phi_{z_{d,i}})$。

我们可以写下与此生成式叙述相关的采样分布。实际上，我们刚才已经写下了模型的重要部分：文档中词语的概率，$p(w_d)$。表达整个语料库的概率需要考虑文档特定的混合权重。用符号表示，该模型为：

$$p(w_{1:D} | \theta_{1:D}, \phi_{1:K}) = \prod_{d=1}^D p(w_d) = \prod_{d=1}^D \prod_{i}^{n_d} p(w_{d,i} | \theta_d, \phi_{1:k})$$

$$= \prod_{i}^{n_d} \sum_k \theta_{d,k} \text{Categorical}(w_d | \phi_k).$$

> $^{13}$注意，也可以将所有文档中的所有词语建模为从单个混合分布中抽取。这样的模型将是一个完全有效的混合模型，但将无法对已知存在于语料库中的异质性进行建模。

推断参数 $\theta_{1:D}$ 和 $\phi_{1:K}$ 具有挑战性，其许多原因与估计简单混合模型的参数所面临的挑战相同。$^{14}$

#### 9.3.1 参数估计

与混合模型一样，估计混合成员模型参数有多种策略。这里，我们将使用 scikit-learn 提供的实现，该实现包含在 `LatentDirichletAllocation` 类中。此实现使用一种称为变分推断的近似策略来估计模型参数。$^{15}$ 与混合模型的情况一样，被估计的参数是与潜在分布 $\phi_{1:K}$ 相关的参数，我们将称之为“主题-词分布”，以及每个文档的混合权重 $\theta_{1:D}$，我们将称之为“文档-主题分布”。

```python
import sklearn.decomposition as decomposition
model = decomposition.LatentDirichletAllocation(
    n_components=100, learning_method='online', random_state=1)

document_topic_distributions = model.fit_transform(dtm)
```

我们可以验证已估计的参数是否符合预期。遵循其自身的命名约定（我们在艺术品模型中遇到过），scikit-learn 将潜在分布的参数放在 `components_` 属性中。由于我们有 100 个主题，我们预计会有 100 组潜在参数。文档-主题分布（语料库中每个文档一个）通过调用 `LatentDirichletAllocation` 的 `fit_transform()` 方法返回。每个文档-主题分布都是主题上的一个分布。检查这些参数的形状可以验证一切是否正常。

```python
vocabulary = vec.get_feature_names()
# (# topics, # vocabulary)
```

$^{14}$“标签切换”问题可能是这里最熟悉的挑战 (Stephens 2000)。给定语料库，模型给出相同概率的参数 $\theta_{1:D}$ 和 $\phi_{1:K}$ 与参数 $\theta'_{1:D}$ 和 $\phi'_{1:K}$，后者除了成分和混合权重被置换外，其他完全相同。例如，第二个潜在分布 $\phi_2$ 的参数可能与第一个 $\phi_1$ 交换，并相应地更新每个 $\theta_d$ 的值（交换 $\theta_{d,1}$ 和 $\theta_{d,2}$）。这种情况自然挫败了通过最大化分布来估计参数的任何努力，因为参数有 $K!$ 种排列，模型对这些排列不加区分。用专业术语来说，该模型是“不可识别的”。Bishop (2007, section 9.2) 在混合模型的背景下讨论了这个问题。

$^{15}$吉布斯采样是此场景中常用的另一种方法。不同的方法可能产生非常不同的结果 (Buntine and Mishra 2014)。例如，变分推断倾向于低估后验分布的支持集 (Murphy 2012, section 21.2.2)。存在不使用变分推断，并且进一步对原始主题模型进行了重要理论改进的主题建模软件。两个重要的非 Python 实现是 McCallum (2002) 和 Buntine (2016)。

1900-2000 年美国最高法院判决书的主题模型 • 301

```python
assert model.components_.shape == (100, len(vocabulary))
# (# documents, # topics)
assert document_topic_distributions.shape == (dtm.shape[0], 100)
```

由于每个参数都与一个主题以及一个词汇元素或一个文档相关联，将持有参数估计的数组转换为具有命名行和列的 DataFrames 将使这种关联变得明确。

```python
topic_names = [f'Topic {k}' for k in range(100)]
topic_word_distributions = pd.DataFrame(
    model.components_, columns=vocabulary, index=topic_names)
document_topic_distributions = pd.DataFrame(
    document_topic_distributions, columns=topic_names, index=df.index)
```

此时，我们可以使用与检查判决书文本相同的索引来引用文档特定的 $K$ 组混合权重。以类似的方式，我们可以通过主题名称来引用词汇表上潜在概率分布的参数。以下代码块展示了如何提取与墨菲大法官异议意见相关的混合权重。为简洁起见，我们将提取前十个权重。

```python
document_topic_distributions.loc['323 US 214'].loc['murphy'].head(10)
```

```
Topic 0   0.00
Topic 1   0.00
Topic 2   0.00
Topic 3   0.00
Topic 4   0.00
Topic 5   0.00
Topic 6   0.00
Topic 7   0.00
Topic 8   0.11
Topic 9   0.00
```

从结果表中可以看出，只有少数几个混合权重较大。大多数都非常小，这反映了相应的成分分布并未在关联的潜在（主题-词）分布中显著体现。这在主题模型中是典型的。我们稍后将探讨为何可能期望如此。为了关注模型中确实显著体现的潜在分布，我们可以按降序排列混合权重。以下代码块显示了墨菲异议意见的前十个权重：

```python
murphy_dissent = document_topic_distributions.loc['323 US 214'].loc[
    'murphy']
murphy_dissent.sort_values(ascending=False).head(10)
```

```
Topic 8     0.11
Topic 49    0.11
Topic 17    0.09
```



主题44 0.09
主题93 0.07
主题12 0.07
主题35 0.06
主题22 0.06
主题52 0.05
主题23 0.05

让我们检查最突出的潜在分布——“主题8”的参数。我们将沿用相同的技巧，将潜在分布的参数按降序排列，以便将注意力集中在该分布下最可能出现的词语上。下面的代码块列出了与主题8关联的最可能词语。请注意，scikit-learn中LDA的实现将主题-词分布存储为未归一化的计数，而非概率。

```
topic_word_distributions.loc['Topic 8'].sort_values(
    ascending=False).head(18)
```

state 7,423.74
political 5,763.44
equal 5,357.94
voting 5,218.09
vote 4,967.10
district 4,892.89
race 4,834.58
court 4,516.22
districts 4,058.67
citizens 3,721.80
discrimination 3,474.16
protection 3,307.06
white 3,260.58
voters 3,164.27
elections 3,067.85
population 2,830.92
minority 2,682.58
black 2,637.44

可以说，这个主题的特点是包含与基于身体特征和血统的歧视相关的词语。该分布为诸如*种族*、*歧视*和*少数群体*等词语赋予了相对较高的概率。与该主题相关的词语大约占墨菲法官意见书中词语总数的11%。这也说得通，因为墨菲法官正在处理基于弗雷德·康拉特血统的拘留挑战。该主题还包含其他词语，包括与投票相关的词语（例如，*投票*、*投票*、*选民*）。总结这种分布的方式有很多，除了最佳的“总结”本身（即包含13,231个值的向量）。总结词语分布的一种常见方法是列出被赋予显著概率的词语。通常这个列表很短。例如，这个主题-词分布中只有93个词的概率大于五百分之一。（在词袋语言模型中，一个在几段文字中至少出现一次的词会获得五百分之一或更高的概率。）如果用于总结分布的空间有限，可以显示一个更短的词语列表。我们上面展示了前18个词。在本章的图表中，我们会在空间允许的情况下展示尽可能多的词。我们不对词语进行任何额外的过滤。

> **旁注**

值得注意的是，有两个截然不同的主题，主题8和主题15，都包含与少数群体歧视相关的词语。主题8似乎涉及非白人的投票权（或缺乏投票权）。另一个主题，主题15，则与基于血统或外貌的隔离的合法性有更强的关联。主题模型能够区分与这些主题相关的词语和文档，是因为存在一系列不会共同出现的词语（例如，“投票”很少出现在包含“学校教育”一词的文档中）。

观察与墨菲法官在*松山案*中的反对意见以及标记为主题8的潜在分布相关的参数估计，我们获得了初步证据，表明主题模型能够找到语料库的一种合理的“语义分解”，这种分解能够捕捉意见书中某些主题普遍存在的潜在趋势。潜在主题分布仍然是词汇表上的概率分布，但此时我们或许愿意用“主题”这个名称来界定它们。

一种非正式的方法来验证模型提供的表示是否有用，涉及查看每个文档的有序混合权重。这样做将使我们能够将关于文档如何由语义连贯的“组成部分”构建而成的直觉与模型对文档的表示进行比较。例如，我们应该认同这样的直觉：大多数最高法院的单独意见只涉及语料库中反复出现的法律问题范围的一个微小子集。一份特定的司法意见很可能局限于讨论几个法律领域；不太可能讨论，比如说，二十个或更多不同的法律领域。用与当前模型一致的语言来描述这个直觉，我们会说：我们并不预期文档特定的混合权重会接近等概率。检查这一预测的一个简单方法是绘制随机样本文档的文档特定混合权重图，将权重按降序排列（见图9.5）：

```
weights_sample = document_topic_distributions.sample(8)
weights_ordered = weights_sample.apply(
    lambda row: row.sort_values(ascending=False).reset_index(drop=True),
    axis=1)
# 转置DataFrame，以便pandas在正确的轴上绘制权重
ax = weights_ordered.T.plot()
ax.set(xlabel='混合权重的排名', ylabel='概率', xlim=(0, 25))
```

![](img/cae2854033051047b827a2ff337bc3c4_318_0.png)

图9.5中潜在主题分布的“丰度排序”曲线显示了我们所预期的：大多数意见只与少数几个不同的潜在分布相关，通常少于二十个。然而，在前二十个权重中，“主题丰度”存在相当大的异质性：一些意见的混合权重比其他的分布更均匀。<sup>16</sup> 对混合成员模型进行了一些初步测试后，我们应好奇它还能揭示语料库中约35,000份意见书的哪些信息。然而，在探索语料库的趋势之前，我们将对模型进行一些额外的审查。尽管我们已经对主题8和单个意见进行了抽查，但仍需努力验证该模型是否在识别整个语料库中语义相关的词语群。

#### 9.3.2 检查无监督模型

目前还没有一种被广泛接受的方法来“检查”文本语料库的混合成员模型的适用性。缺乏共识的原因之一与建模对象有关。主题模型是词频的模型——而非句子模型。当建模对象是像词袋这样与任何人类读者对文本的体验都不一致的东西时，很难使用样本外预测来评估模型，因为被预测的东西是没有人阅读或产生的。<sup>17</sup> 实际上，没有人以生成性叙事所描述的任何近似方式来创作文本。由于直接验证模型充分性的机会很少，我们最终不得不使用间接验证。

对于最高法院意见书的模型，我们正在寻找一种能让我们更加确信模型估计的参数捕捉到了语料库中所有文档显著语义细节的验证方法。如果能比前一节的临时性和选择性评估更系统化，我们满足于间接验证。

幸运的是，我们有一个有希望的验证策略可用：我们可以验证与案件相关的主题是否大致与为大量案件提供的专家标签集对齐。尽管这种验证仍然算作临时性和间接的，但作为验证技术，它比检查主题并宣布其“合适”或“足够好”要有吸引力得多。后者完全依赖于我们自己的判断，而前者涉及我们无法控制的第三方专家标签。<sup>18</sup>

1945年之后发布的每项最高法院判决都会被广泛使用的最高法院数据库（SCDB<sup>19</sup>）分配到十四个“问题领域”中的一个（且仅一个）。这些问题领域包括刑事程序、民权、第一修正案（涉及言论自由的判决）和正当程序。这些问题领域也经常被称为“斯帕斯标签”，以该标签的提供者哈罗德·斯帕斯的名字命名。（我们交替使用“斯帕斯标签”和“问题领域”。）这些问题领域分类既不特别精确，也不容易重现。（SCDB本身提供了以下提示：“这些问题领域的内容既过于宽泛又过于狭窄；特别是那些最大的领域：刑事程序、民权和经济活动”（SCDB在线代码手册：问题领域<sup>20</sup>）。）尽管精度不足或过度，但问题领域提供了关于判决中可能出现的词语类型的有用信息。归类于第一修正案问题领域的判决倾向于包含与归类于州际关系问题领域的判决不同的词语。因为问题领域捕捉到了关于判决的一些信息，我们可以通过将主题模型的文档“描述”与斯帕斯标签提供的“描述”进行比较，来非正式地验证我们的主题模型。

---

<sup>16</sup> “丰度排序”一词借用于生态学。这种图类似于生态学家用来显示特定区域物种相对丰度的丰度排序曲线。

<sup>17</sup> 确实，即使进行评估的人就“性能”衡量标准达成一致，实际进行评估也可能极其繁重（Buntine 2009）。

<sup>18</sup> 在无法获得第三方标签的情况下，我们通常可以为一个小样本委托标注。首先，随机抽取，比如说100份文档，让两个熟悉该主题的人使用一组固定的标签独立标注这些文档。在验证标注者倾向于达成一致后——通常通过计算标注者间信度来评估——然后可以使用这个包含100个已标注文档的小样本进行此处描述的验证。

<sup>19</sup> http://scdb.wustl.edu/.

<sup>20</sup> https://web.archive.org/web/20170207172822/http://scdb.wustl.edu/documentation.php?var=issueArea.



这种间接验证策略由来已久。提出主题模型、使其广为流传的论文Blei, Ng, and Jordan (2003)，就利用了这项技术，其使用了一个名为“Reuters-21578”的人工分类新闻语料库。而我们在此处使用的具体验证策略——将文档-主题分布与Spaeth标签进行比较——则更早出现在Lauderdale and Clark (2014)中。Lauderdale and Clark (2014)制作了一个可视化图，展示了他们基于最高法院判决的主题模型与Spaeth标签之间的对应关系，这有力地表明他们的主题模型确实捕捉到了有意义的语义差异（Lauderdale and Clark 2014, 762）。尽管我们制作了一个旨在与Lauderdale and Clark的可视化图进行直接比较的图表，但主题模型之间存在重要差异。与Lauderdale and Clark (2014)使用的模型相比，我们的模型更简单，使用了更多主题，并采用了在线变分推断。

为了尽可能紧密地遵循Lauderdale and Clark的验证方法，我们将重点分析我们的100个主题中与Lauderdale and Clark使用的24个主题最匹配的那部分子集。我们通过人工检查每个主题的相关高频词来匹配主题。如果有多个我们的主题匹配，则选择关联词数更多的那个主题。附录9.6展示了这种映射关系，并将我们主题中概率最高的词与Lauderdale and Clark在其图表中报告的概率最高的词进行了比较。尽管在验证中使用了我们自己的主题编号，但为了便于比较两幅图表，我们使用了Lauderdale and Clark的高频主题词。因为两幅图都是基于相同语料库的主题模型生成的，所以它们应该会产生大致相似的结果。

为了评估Spaeth标签与主题模型对意见书描述的匹配程度，我们制作了一个热图（图9.6），显示了与特定主题相关的词语与Spaeth标签共现的频率。回想一下，每份意见书都关联着一个主题分布。通过将该分布乘以意见书中的词语数量，我们得到了与每个主题关联的词语计数。因此，热图展示了这些计数与Spaeth标签共现的频率。

制作此热图需要几个不同的步骤。首先，我们精简语料库，仅包含1945年后发布的意见书，因为只有这些意见书有可用的Spaeth标签。其次，我们将Spaeth标签添加到存储每份意见书元数据的数据框中。第三，我们将特定主题的词语计数添加到我们语料库中的每份意见书。所有这些数据准备好后，我们就可以创建热图了。

以下代码块将Spaeth标签从SCDB数据集加载到一个新的数据框中。然后，我们从现有的元数据中排除任何没有Spaeth标签的意见书（即在SCDB数据集中没有匹配记录的那些）。实际上，这意味着排除1945年之前的所有意见书。

```python
# issueArea编码为int，但pandas不允许混合int和表示NaN的值，
# 因此我们作为一种妥协，将issueArea编码表示为'float'。
scdb = pd.read_csv(
    'data/SCDB_2016_01_caseCentered_Citation.csv.zip',
    dtype={'issueArea': float},
)
```

```python
df_after_1945 = df.loc[df.case_id.isin(scdb.index)]
```

现在我们的元数据数据框只包含在SCDB中有匹配条目的记录，为每条记录添加争议事项领域就变得很简单了：

```python
df_after_1945 = df_after_1945.join(scdb['issueArea'], on='case_id')
```

由于我们更倾向于使用人类可读的标签（例如，司法权力）而不是数字代码，因此我们用相应的争议事项领域标签替换数字代码：

```python
# 关于issueArea标签，请参阅SCDB文档
# 排除标签14（“私人诉讼”），因为没有意见书被分配此标签
spaeth_issue_areas = {
    1: "Criminal Procedure",
    2: "Civil Rights",
    3: "First Amendment",
    4: "Due Process",
    5: "Privacy",
    6: "Attorneys",
    7: "Unions",
    8: "Economic Activity",
    9: "Judicial Power",
    10: "Federalism",
    11: "Interstate Relations",
    12: "Federal Taxation",
    13: "Miscellaneous",
}
df_after_1945["issueArea"] = pd.Categorical(
    df_after_1945["issueArea"].replace(spaeth_issue_areas),
    categories=spaeth_issue_areas.values())
```

为了检查标签是否加载正确，我们验证最频繁的争议事项领域标签是否是我们预期的那个（Criminal Procedure）：

```python
import collections

[(issue_area, count)
] = collections.Counter(df_after_1945['issueArea']).most_common(1)
print(f'Issue area `{issue_area}` associated with {count} opinions, '
      f'{count / len(df_after_1945):.0%} of all opinions.')
```

```
Issue area `Criminal Procedure` associated with 3444 opinions, 25% of all opinions.
```

现在我们需要计算每份意见书中与每个主题关联的词语数量。我们通过将之前准备的文档-词项矩阵中与每份意见书关联的词频相加，来计算每份意见书的词语总数。然后，我们将特定文档的主题分布乘以这些词数，以获得每个主题的预期词数。

```python
document_word_counts = dtm.toarray().sum(axis=1)
document_topic_word_counts = document_topic_distributions.multiply(
    document_word_counts, axis='index')
df_after_1945 = df_after_1945.join(document_topic_word_counts)
```

至此，我们已具备计算主题与Spaeth标签共现所需的一切。例如，我们现在可以观察到，与主题3相关的词语更可能出现在与刑事程序Spaeth标签相关的文档中，而不是其他标签的文档中。

```python
df_after_1945.groupby('issueArea')["Topic 3"].sum()
```

```
issueArea
Criminal Procedure    185,265.27
Civil Rights           12,234.03
First Amendment         3,031.77
Due Process             6,704.03
Privacy                 1,365.40
Attorneys                 341.28
Unions                   323.90
Economic Activity       3,823.77
Judicial Power          3,211.10
Federalism                460.35
Interstate Relations       19.09
Federal Taxation          331.73
Miscellaneous             710.17
```

与死刑案件相关的词语与主题3密切相关，这并不奇怪：

```python
topic_word_distributions.loc['Topic 3'].sort_values(ascending=False).head()
```

```
sentence    11,761.43
death       11,408.96
sentencing   7,705.29
penalty      7,531.42
capital      4,475.42
```

涉及死刑（也称“极刑”）使用的案件经常在美国最高法院审理。在美国，处决（通常通过电刑或注射死刑）仍然是刑事犯罪的一项惩罚。死刑判决经常被上诉到最高法院，理由是该刑罚违反了宪法第八修正案（禁止“残酷和异常的惩罚”）。

为了评估Spaeth标签给出的意见书描述与主题模型提供的描述之间的匹配程度，我们创建了一个显示主题与标签共现的热图。下面的代码块未对绘图函数进行详细讨论，它使用了一个在附录9.6中定义的变量`lauderadale_clark_figure_3_mapping`。

```python
figure_3_topic_names = [
    f'Topic {t}' for _, t, _ in lauderadale_clark_figure_3_mapping
]
df_plot = df_after_1945.groupby('issueArea')[figure_3_topic_names].sum()
df_plot = df_plot.rename(
    columns={
        f'Topic {t}': f'{t}: {figure_3_words}'
        for figure_3_words, t, _ in lauderadale_clark_figure_3_mapping
    })
# 热图代码改编自matplotlib文档：
# https://matplotlib.org/gallery/images_contours_and_fields/
# image_annotated_heatmap.html

# `numpy.flipud`翻转y轴（以与Lauderdale and Clark对齐）
fig, ax = plt.subplots()
im = ax.imshow(np.flipud(df_plot.values), cmap="Greys")

ax.set_xticks(np.arange(len(df_plot.columns)))
ax.set_yticks(np.arange(len(df_plot.index)))
ax.set_xticklabels(df_plot.columns)
ax.set_yticklabels(reversed(df_plot.index))

# 旋转刻度标签并设置其对齐方式。
plt.setp(
    ax.get_xticklabels(), rotation=45, ha="right", rotation_mode="anchor")
ax.set_title('Topic model and expert label alignment')
fig.tight_layout()
```

在大多数情况下，主题与Spaeth标签以预期的模式共现。与刑事程序相关的主题倾向于与Spaeth的刑事程序标签共现。与经济活动相关的主题（主题79和39）倾向于与经济活动标签共现。与主题24（其包含诸如“工会”和“劳工”等词语）相关的词语倾向于与Spaeth标签中的工会标签共现。在某种程度上，如果我们确信这些模式不太可能是偶然出现的，那么这个可视化图就可以作为主题模型的一种非正式验证。

现在我们转向最后一个例证，展示使用主题模型的好处：语言的混合成员模型能够捕捉到不同的词义。

#### 9.3.3 建模不同的词义

模型的潜在分布形式允许观察到的特定词语在不同语境中“意味着”不同的东西。



#### 主题模型与专家标签对齐

上下文——就像对一件艺术品宽度的特定观察，当加入高度测量时，可能突然“意味着”不同的东西，因为两者结合后，观察结果很可能来自不同的潜在分布。之前使用混合成员模型（mixed-membership models）的其他方法则无法对不同词义（有时称为“多义性”）进行建模。

让我们通过一个具体例子，来看看混合成员模型似乎如何捕捉到 *minor* 作为形容词（例如，“轻微违法行为”、“小党派”）和 *minor* 作为名词（指儿童或青少年）之间的区别。我们可以通过寻找那些为单词 *minor* 分配最高概率的主题分布，来识别包含单词 *minor* 的文档。以下代码块正是这样做的。我们首先找到以 *minor* 为显著特征的潜在主题分布，然后找到几个以这些潜在分布为显著特征的示例文档。

```
minor_top_topics = topic_word_distributions['minor'].sort_values(
    ascending=False).head(5)

minor_top_topics_top_words = topic_word_distributions.loc[
    minor_top_topics.index].apply(
        lambda row: ', '.join(
            row.sort_values(ascending=False).head().index),
        axis=1,
)
minor_top_topics_top_words.name = 'topic_top_words'
minor_top_topics.to_frame().join(minor_top_topics_top_words)
```

| minor | topic_top_words |
| --- | --- |
| Topic 14 1,392.51 | child, children, medical, health, women |
| Topic 50 714.48 | estate, death, wife, husband, mrs |
| Topic 40 349.21 | court, ante, justice, majority, dissent |
| Topic 44 232.29 | use, area, new, economic, substantial |
| Topic 78 221.88 | criminal, states, united, indict, crime |

让我们查看一个最强烈关联到单词“minor”（主题14）的文档文本。我们将考虑 *Bowen v. Gillard* (483 US 587) 案，该案涉及一项规范州政府向儿童提供（或不提供）经济支持如何给予父母的法律。以下代码块证实了该判决意见书确实包含 *minor* 为显著特征的主题之一。随后的代码块显示了该意见书的一部分文本。

```
opinion_of_interest = ('483 US 587', 'brennan')
document_topic_distributions.loc[opinion_of_interest, minor_top_topics
                                .index]
```

| | us_reports_citation | authors | Topic 14 | Topic 50 | Topic 40 | Topic 44 |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 483 US 587 | brennan | 0.44 | 0.02 | 0.04 | 0.09 |

| | us_reports_citation | authors | Topic 78 |
| --- | --- | --- | --- |
| 1 | 483 US 587 | brennan | 0.00 |

```
print(df.loc[opinion_of_interest, 'text'].values[0][1000:2000])
```

ng personal behavior. On certain occasions, however, government intrusion into private life is so direct and substantial that we must deem it intolerable if we are to be true to our belief that there is a boundary between the public citizen and the private person. This is such a case. The Government has told a child who lives with a mother receiving public assistance that it cannot both live with its mother and be supported by its father. The child must either leave the care and custody of the mother, or forgo the support of the father and become a Government client. The child is put to this choice not because it seeks Government benefits for itself, but because of a fact over which it has no control: the need of other household members for public assistance. A child who lives with one parent has, under the best of circumstances, a difficult time sustaining a relationship with both its parents. A crucial bond between a child and its parent outside the home, usually the father, is t

请注意，这个案例在为 *minor* 分配最高概率的潜在分布（主题14）中非常突出。现在，让我们看一个判决意见书，其中 *minor* 一词出现超过20次，但它关联的主题与 Byron White 大法官在 *Bowen v. Gillard* 案中的意见书所关联的主题*不同*。以下代码块证实了单词 *minor* 在该意见书中确实频繁出现，并显示了与几个潜在分布相关的混合权重。

```
opinion_of_interest = ('479 US 189', 'white_b')
print(
    f'"minor" count in 479 US 189:',
    sum('minor' in word.lower()
        for word in df.loc[opinion_of_interest, 'text'].values[0].split()))

"minor" count in 479 US 189: 21
```

document_topic_distributions.loc[opinion_of_interest,
                                    minor_top_topics.index.tolist() +
                                    ['Topic 23']]

| us_reports_citation | authors | Topic 14 | Topic 50 | Topic 40 | Topic 44 | Topic 78 | Topic 23 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 479 US 189 | white_b | 0.02 | 0.00 | 0.12 | 0.04 | 0.00 | 0.15 |

该意见书与主题23的关联远强于与主题14的关联。单词 *minor* 被建模为与一个主题相关联，而该主题赋予与儿童关系甚微、但与政党和选举竞争密切相关的词语高概率。以下代码块显示了与主题23关联最紧密的部分词语。

```
topic_oi = 'Topic 23'
topic_oi_words = ', '.join(
    topic_word_distributions.loc[topic_oi].sort_values(
        ascending=False).head(8).index)
print(f'Topic 23 top words:\n  {topic_oi_words}')
```

Topic 23 top words:
speech, amendment, government, political, party, press, freedom, free

以下代码块进一步检查了该特定意见书的全文。我们可以看到 *minor* 在这里被用作形容词。

```
print(df.loc[opinion_of_interest, 'text'][0][1000:1500])
```

held on the same day as the primary election for "major" parties. 1 The convention-nominated, minor-party candidate secured a position on the general election ballot upon the filing of a certificate signed by at least 100 registered voters who had participated in the convention and who had not voted in the primary election. 2 The 1977 amendments retained the requirement that a minor-party candidate be nominated by convention, 3 but imposed the additional requirement that, as a precondition to g

通过检查单词周围的词语，我们可以判断 *minor* 是用作形容词还是名词，我们确认了该意见书中所有 *minor* 的用法确实都是形容词性的：

```
import itertools

opinion_text = df.loc[opinion_of_interest, 'text'][0]
window_width, num_words = 3, len(opinion_text.split())
words = iter(opinion_text.split())
windows = [
    ' '.join(itertools.islice(words, 0, window_width))
    for _ in range(num_words // window_width)
]
print([window for window in windows if 'minor' in window])

[
    'a minor-party candidate',
    'candidates from minor',
    'amendments, a minor-party',
    'minor-party candidate secured',
    'that a minor-party',
    'a minor-party or',
    'and minor-party candidates,',
    'candidates of minor',
    'minor parties who',
    'number of minor',
    'minor parties having',
    'virtually every minor-party',
    'of 12 minor-party',
    'minor-party ballot access.',
    'that minor parties',
    'about how minor',
    '"minor party\'s qualification",',
    'primary," minor-party candidates',
    'which minor-party candidates',
    'a minor-party candidate',
]
```

在初步检验了混合成员模型作为我们语料库模型的适用性，并回顾了主题模型（至少在某种程度上）捕捉词义差异的能力后，我们现在将把该模型应用于建模最高法院语料库中可见的趋势。

#### 9.3.4 探索最高法院的时间趋势

语料库中的判决意见书是在相当长的时间跨度内撰写的。除了与混合权重相关联外，每份意见书还与一个年份相关联，即该意见书发表的年份。通过将发表年份与每份意见书相关联，我们可以将给定年份发表的所有意见书汇总起来，并计算与每个潜在主题分布相关的词语出现的频率。正如我们将看到的，兴起

以及特定潜在分布流行度的起伏，似乎与和这些分布相关联的词语所引发的法律问题的显著性相吻合。

我们以趋势的一个例子开启了本章——与种族和教育相关的案件比例不断上升——并且我们将在此提供另一个例子。本章开头的图 9.1 显示了当年所有判决意见中，与某个“主题”相关的所有词语所占的比例。从某种现在已明了的意义上说，该主题的特征词语包括 *学校*、*种族*、*投票*、*教育* 和 *少数族裔*。也就是说，这些词语是潜在主题分布下最可能出现的词语。

在本节中，我们将探讨模型似乎能够捕捉到的另一个不同趋势。该趋势追踪了自 1930 年代以来规制工会活动法律的兴起，以及引发最高法院判决意见的、针对这些法律的挑战。在 1930 年代之前，雇员为了，例如，抗议危险或致命的工作条件而自行组织成工会，面临着相当大、有时甚至无法逾越的障碍。在这一时期，资本主义公司通常能够借助司法和政府来阻止工人组织起来。1930 年代通过的立法为工人组织创建了法律框架，现代劳动法正是由此诞生。

很可能因为劳动法植根于在短暂时期内（1930 年代）通过的法律，它成为一个定义特别明确的法律分支，而我们的混合成员模型能够识别出我们想要的两个要素：一个与劳动法在语义上相关联的词语簇，以及与该簇相关的、特定文档的词语比例。在我们的模型中，潜在分布是主题 24，通过检查与该潜在分布最相关的前 10 个词语可以清楚地看到，它确实挑选出了一组与工人组织相关的、语义上有关联的词语：

```python
labor_topic = 'Topic 24'
topic_word_distributions.loc[labor_topic].sort_values(
    ascending=False).head(10)
```

| 词语 | 值 |
|---|---|
| board | 23,593.34 |
| union | 22,111.38 |
| labor | 16,687.69 |
| employees | 9,523.08 |
| bargaining | 7,999.96 |
| act | 6,221.95 |
| employer | 5,935.99 |
| collective | 5,838.04 |
| agreement | 4,569.44 |
| relations | 3,802.37 |

由于稍后我们需要用一个人类可读的标签而不是一个不透明的数字（例如，主题 24）来指代这一组高频词，我们将把这些高频词连接成一个字符串（topic_top_words_joined），可以用作该潜在分布的一个临时标签。

```python
topic_top_words = topic_word_distributions.loc[labor_topic].sort_values(
    ascending=False).head(10).index
topic_top_words_joined = ', '.join(topic_top_words)
print(topic_top_words_joined)
```

board, union, labor, employees, bargaining, act, employer, collective, agreement, relations

在我们绘制与该语义组相关的词语流行度之前，我们需要确定“流行度”的含义。这是一个概念性问题，与混合成员模型本身关系不大，而与衡量一个群体中元素所关联的连续特征的存在程度密切相关。我们的混合成员模型给出了混合权重的测量值——从技术上讲，是参数的点估计值——可解释为单个判决意见中与潜在分布相关联的词语的估计*比例*。仅凭这些比例本身，并不包含关于判决意见长度的信息。我们可能会有理由区分一个包含 14,000 个词、其中 50% 的词与某个主题相关的判决意见，和一个仅 500 个词但同样有 50% 的词与该主题相关的判决意见。

我们在此推荐的解决方案是考虑文档长度，通过绘制每年所有判决意见中与特定主题相关的词语占所有词语的比例。我们实际上可以通过将每个判决意见的长度乘以估计的主题份额，来计算某一年所有判决意见中与某个主题相关的词语总数。最后，为了使不同判决意见数量的年份具有可比性，我们可以将这个数字除以该年份判决意见的总词数。²¹

```python
# convert `dtm` (matrix) into an array:
opinion_word_counts = np.array(dtm.sum(axis=1)).ravel()
word_counts_by_year = pd.Series(opinion_word_counts).groupby(
    df.year.values).sum()
topic_word_counts = document_topic_distributions.multiply(
    opinion_word_counts, axis='index')
topic_word_counts_by_year = topic_word_counts.groupby(df.year.values).sum()
topic_proportion_by_year = topic_word_counts_by_year.divide(
    word_counts_by_year, axis='index')
```

```python
topic_proportion_by_year.head()
```

| 年份 | 主题 0 | 主题 1 | 主题 2 | 主题 3 | ... | 主题 96 | 主题 97 |
|---|---|---|---|---|---|---|---|
| 1794 | 0.00 | 0.02 | 0.00 | 0.00 | ... | 0.00 | 0.00 |
| 1795 | 0.00 | 0.01 | 0.00 | 0.00 | ... | 0.00 | 0.00 |
| 1796 | 0.00 | 0.04 | 0.00 | 0.00 | ... | 0.00 | 0.00 |
| 1797 | 0.00 | 0.02 | 0.00 | 0.00 | ... | 0.00 | 0.00 |
| 1798 | 0.00 | 0.01 | 0.00 | 0.00 | ... | 0.00 | 0.00 |

> ²¹ 人们可能会有理由考虑一些替代性统计量。例如，与特定主题相关的词语的最大比例，可能衡量的是任何法官在一份判决意见中对该主题的“最高关注度”。

#### 图 9.7. 主题 23 的流行度（3 年滚动平均）。

作为最后一步，我们将对这一指标进行三年移动平均，以考虑到最高法院审理案件的不规律性。因为最高法院每年只审理有限数量的案件，所以在一两年内没有出现与某个特定法律领域相关的案件可能是偶然发生的；相比之下，如果缺席超过三年，则更可能是有意义的。对我们统计量的三年移动平均使我们能够平滑掉随机性的缺失。（移动平均在第 4 章中讨论。）最后，我们将注意力限制在 1900 年之后的时期，因为早期最高法院的实践往往比今天更具变异性（见图 9.7）。

```python
import matplotlib.pyplot as plt

window = 3
topic_proportion_rolling = topic_proportion_by_year.loc[
    1900:, labor_topic].rolling(window=window).mean()
topic_proportion_rolling.plot()
plt.title(f'Prevalence of {labor_topic} ({window} year rolling average)'
          f'\n{topic_top_words_joined})')
```

图 9.7 显示了关于规制工会活动的判决的兴起。如前所述，在 1930 年代之前，雇员为了，例如，抗议危险的工作条件而自行组织成工会，面临着相当大的障碍。在这一时期，雇主通常能够借助司法和政府，将工人组织工会的努力定为犯罪。一个著名的例子发生在 1894 年 5 月，当时铁路公司借助政府派遣军队，阻止与美国铁路工会 (ARU) 相关的工人罢工。部署军队支持铁路公司的借口，基于联邦法院法官的一项裁决 (Schneirov, Stromquist, and Salvatore 1999, 8–9)。除了来自军队的身体暴力威胁外，工人还遇到了其他障碍。如果公司希望解雇因危险工作条件而罢工的工会成员，不会受到任何限制。雇主还被允许要求工人，作为雇佣条件，同意不加入工会（一种“黄犬契约”）。在 1930 年代之前，美国法院站在雇主一边并强制执行这些契约 (Gourevitch 2016, 311)。1930 年代及随后的几十年里，通过了多项法律，特别是 1935 年的《国家劳动关系法》，该法限制了雇主用来阻止工人谈判以争取更好工作条件的一些胁迫性策略。这些及相关法律在法庭上受到了挑战。其中许多挑战最终都由最高法院审理。图 9.7 可视化了这些挑战及相关讨论在最高法院判决意见语料库中的年度流行度。

虽然对模型参数中观察到的趋势的这种叙事性解释可能具有说服力，但我们最好暂缓下结论。(文化)历史领域的定量研究中充斥着所谓的“奇闻轶事”(just-so stories)，它们声称可以解释像这样的数据趋势 (Lieberson 2000, 77–81; Shalizi 2011, 122–124)。仅因这个原因——并且希望你还有其他怀疑的理由——我们应该要求对混合成员模型进行一些额外的“验证”。不幸的是，评估监督模型有效性的标准方法——样本外预测准确性（即，在预留的测试数据集上验证模型）——在使用无监督模型时通常不可用，因为没有可信的“正确”标签（或公认的标签）或可预测的值。因此，检查无监督模型常常需要创造力。

### 9.4 结论

文本的混合成员模型提供了一种“阅读”数百万文本的方法。虽然可用计算资源等实际问题通常将其使用限制在适度规模的语料库，例如此处使用的判决意见语料库，但类似规模（少于 100,000 篇文档）的语料库在人文学科和解释性社会科学中很常见。

正是因为它们不依赖于昂贵且难以复制的专家标签，像混合模型和混合成员模型这样的无监督模型，为捕捉大型文本语料库中的趋势提供了一种有用的方法。这种探索性数据分析常常能产生洞见，进而引发更聚焦的、假设驱动的研究。了解整个语料库的主题和趋势，也能为解读单个文本提供有用的背景，让读者感受到某个文档在整个文本群体中的位置。

标准主题模型只是无监督文本模型的一个例子。还有无数其他模型。混合成员模型的基本构建模块可以重新排列，并与其他模型连接起来。



现有数据，如作者身份（Rosen-Zvi et al. 2010）、作者间关系（Krafft et al. 2012）以及其他文档元数据（Gerrish and Blei 2012; Zhao et al. 2017）。通过整合研究者认为相关的辅助信息，这些模型可以为大型文本语料库的进一步、替代性“解读”提供起点。

### 9.5 延伸阅读

混合模型和混合成员模型在统计学和机器学习的入门教材中往往不多见。有兴趣深入了解这些模型的读者，如果已经精通贝叶斯统计（例如，参见 Hoff (2009) 或 Lee (2012)），学习起来会更容易。Bishop (2007) 在第9章涵盖了混合模型。Murphy (2012) 在第11章讨论了混合模型，并在第27章专门讨论了LDA。那些希望深入探究LDA细节的人应参考两份极其完整的技术报告：Heinrich (2009) 和 Carpenter (2010)。

人文和阐释性社会科学中使用主题模型的研究文章包括 Block and Newman (2011), Mimno (2012a), Riddell (2014), 和 Schöch (2017)。Chaney and Blei (2012) 讨论了主题模型的可视化策略。Schofield, Magnusson, and Mimno (2017) 研究了词干提取和停用词移除如何影响最终拟合模型。

#### 练习

《老贝利审判记录》（*Proceedings of the Old Bailey*），时间跨度为1674–1913年，包含了近20万份在伦敦中央法庭进行的刑事审判记录转录稿。《老贝利语料库2.0》（*Old Bailey Corpus 2.0*）是《审判记录》的一个平衡子集，由萨尔兰大学（Magnus Huber 2016；更多信息请参见 Huber 2007）汇编和格式化。它包含637份符合TEI标准的XML格式的审判记录文件，总计约2400万词。在接下来的练习中，我们将使用主题模型来探索该语料库（的一个子集）。一个简化的CSV版本可以在 `data/old-bailey.csv.gz` 下找到。这个CSV文件包含以下五列：(i) 每次审判的ID，(ii) 审判转录稿（文本），(iii) 犯罪类别，(iv) 判决结果，和 (v) 审判日期。

##### 简单

- 1. 首先，使用Pandas加载语料库，并确保将日期列解析为Python的datetime对象。然后，选择一个子集，包含审判日期在1800年至1900年之间的记录。
- 2. 在运行主题模型之前，首先更好地理解所审视的文档集结构非常重要。回答以下四个问题：
    (1) 子集中有多少份文档？
    (2) 有多少次审判导致了“有罪”判决？
    (3) 最常见的犯罪类别是什么？
    (4) 大多数法庭案件发生在一年中的哪个月份（或哪几个月）？
- 3. 现在我们继续为该文档集训练一个混合成员模型。
    (1) 首先，使用scikit-learn的CountVectorizer为该文档集构建一个文档-词项矩阵。密切关注向量化器的不同参数，并阐述你选择的理由。
    (2) 使用scikit-learn的LatentDirichletAllocation类来估计混合成员模型的参数。思考你认为必要的成分（即主题）数量。初始化该类后，拟合模型并将文档-词项矩阵转换为文档-主题分布矩阵。
    (3) 创建两个Pandas DataFrame对象，一个包含主题-词项分布（以主题为索引，词汇为列），另一个包含文档-主题分布（以主题为列，语料库索引为索引）。验证两个数据框的形状是否正确。

##### 中等

1. 查找审判“t18680406-385”的主题分布。哪些主题在该转录稿中占据显著位置？这些主题赋予哪些词相对较高的概率？这些主题是否很好地总结了转录稿的实际内容？
2. 为了进一步评估混合成员模型的质量，为数据中随机选择的八个审判的潜在主题分布创建一个“丰度等级”曲线图（参见第9.3.1节）。描述特定于文档的混合权重的形状。为什么这些权重不是均匀分布的？
3. 大多数审判都提供了关于犯罪的信息。在本练习中，我们将研究主题分布与犯罪之间的关系。计算每个唯一犯罪标签的平均主题分布。使用Matplotlib的imshow绘制结果矩阵。在坐标轴上添加适当的标签（即犯罪标签和主题标签）。评论你的结果。

##### 挑战

主题模型有时被用作一种降维形式，其方式类似于主成分分析（PCA）的使用方式。回顾第8章，对包含 $N$ 个文档的语料库使用前 $K$ 个主成分进行的PCA分析，会产生一个文档-词项矩阵的分解，该矩阵的计数值在表面上类似于主题模型对同一矩阵的分解：两者都接受一个稀疏的计数矩阵，并生成（除其他输出外）一个密集矩阵，该矩阵使用 $K$ 个值来描述 $N$ 个文档中的每一个。对于主题模型，该密集矩阵包含 $N$ 个文档-主题分布的点估计。对于PCA，该密集矩阵包含 $N$ 个成分得分，每个得分长度为 $K$。当然，每个矩阵的解释是不同的，值本身也不同。例如，文档-主题矩阵的每个元素都是非负的，并且行总和为1。然而，每个矩阵作为原始矩阵的“压缩”版本，可以以类似的方式发挥作用。此处提出的练习考虑使用这个密集矩阵——而非完整的计数矩阵——作为监督分类器的输入。

- 1. 比较主题模型对《老贝利语料库》的表示与PCA提供的表示（使用与主题模型中相同数量的主成分）。如果需要，回到第8章学习如何使用scikit-learn的PCA类来完成此操作，该类与LatentDirichletAllocation具有基本相同的接口。使用scikit-learn提供的分类器（如KNeighborsClassifier），用50%的文档进行训练。让分类器预测剩余50%文档的犯罪标签。
- 2. 基于文档-主题分布，分别评估分类器对每个犯罪标签的预测性能（scikit-learn的metrics模块中的classification_report可能对此有用）。是否存在某些类型的犯罪看起来比其他类型更容易预测？

### 9.6 附录：我们的主题模型与Lauderdale and Clark (2014)之间的映射

```python
# 每个元组按照Lauderdale and Clark使用的顺序记录以下内容：
# (<Lauderdale and Clark 顶部词语>, <我们的主题编号>, <我们的顶部词语>)
lauderdale_clark_figure_3_mapping = (
    ('lands, indian, land', 59, 'indian, territory, indians'),
    ('tax, commerce, interstate', 89, 'commerce, interstate, state'),
    ('federal, immunity, law', 2, 'suit, action, states, ..., immunity'),
    ('military, aliens, aliens', 22, '..., alien,..., aliens, ..., deportation, immigration'),
    ('property, income, tax', 79, 'tax, taxes, property'),
    ('district, habeas, appeal', 43, 'court, federal, district, appeals, review, courts, habeas'),
    ('negligence, maritime, admiralty', 7, 'vessel, ship, admiralty'),
    ('patent, copyright, cable', 86, 'patent, ..., invention, patents'),
    ('search, fourth, warrant', 37, 'search, warrant, fourth'),
    ('jury, death, penalty', 3, 'sentence, death, sentencing, penalty'),
    ('school, religious, schools', 73, 'religious, funds, ... government, ..., establishment'),
    ('trial, counsel, testimony', 13, 'counsel, trial, defendant'),
    ('epa, waste, safety', 95, 'regulations, ..., agency, ..., safety, ..., air, epa'),
    ('speech, ordinance, public', 58, 'speech, amendment, .., public'),
    ('antitrust, price, securities', 39, 'market, price, competition, act, antitrust'),
    ('child, abortion, children', 14,
```



('儿童、青少年、医疗、……女性、……堕胎'),
('监狱、囚犯、假释', 67, '监狱、释放、拘留、假释'),
('政治、选举、政党', 23, '演讲、修正案、……政治、政党'),
('第七章、就业', 55, '第七章、歧视、……第七章'),
('犯罪、刑事、危险', 78, '刑事、……犯罪、违法'),
('工会、劳工、委员会', 24, '委员会、工会、劳工'),
('赔偿金、费用、律师', 87, '律师、费用、……成本'),
('委员会、费率、天然气', 97, '费率、……天然气、……费率'),
('国会、法案、美国法典', 41, '联邦、国会、法案、法律'),
)

## 尾声：足够好的实践

如果你读到这里，我们相信你已经被说服，认为量化方法在人文研究中可能具有潜在的用处。接下来该怎么做，取决于你自己。我们编写本书，希望它能为学生和研究人员提供解决疑难和回答问题的有用工具与思路。我们希望前面的章节为你自己的研究提供了一些有用的资源。

当你着手涉及数据分析的研究项目时，我们邀请你思考以下实践和视角。最重要的首先说明。它涉及一套“足够好的实践”——这个标签借鉴自 Wilson 等人（2017年）——这是任何人都能且应该采用的。

**采纳“科学计算中足够好的实践”。** Wilson 等人（2017年）识别出一套最低限度的实践，是“无论当前计算技能水平如何，每位研究者都可以采用的”。他们将这些实践分为六类（数据管理、软件、协作、项目组织、变更跟踪和论文撰写）。推荐的实践范例包括：将代码和数据提交到存储库（如 arXiv 或 Zenodo），以便他人访问和验证结果；使用版本控制系统（如 git 或 mercurial）来跟踪研究项目生命周期中的所有变更；以及仔细保存原始（“原始”）数据（绝不应“就地”编辑）。采纳这些实践确实需要投入一定的时间和精力。但其益处是相当可观的。这些实践减少了数据丢失的发生率，缩短了执行分析所需的时间，并促进了他人对结果的重现。

**从一个问题或疑问开始。** 如果你的问题或疑问界定不清，请着手界定或寻找一个明确的问题。传奇的棒球统计学家比尔·詹姆斯指出，他的声誉“完全建立在找到正确的问题之上”——这些问题目前无人能答，但所有人都相信有答案。詹姆斯补充说，是否由他自己提供答案并不重要，并指出，“如果我没有给出正确答案，别人也会的”（James 2010）。通过聚焦于一个界定清晰且与你或某个其他社群成员相关的问题，你可以确保你的研究针对的是真实存在的问题。这样做，可以防止你的工作被描述为“为方法或数据集寻找研究问题”。根据我们的经验，这种描述常常适用于使用新的、计算密集型方法的研究。

**考虑多种模型。** 不同的叙事往往与同一组观察结果兼容。观测数据常常使得某些叙事比其他叙事更可信。使用留出验证来比较关于过去事件的模型。探索不同模型在未见过的数据集上预测（或“回溯预测”）观测值的效果如何。（模型无法访问的样本被称为“留出样本”。）如果你观察到一个需要解释的模式——例如，男性在1900年穿着正式服装而在2000年不穿；女性作家在1800年创作了大部分小说而在1900年不是（Lieberson and Lynn 2003; Tuchman 1989）——请开发一个有原则的模型，使其比现有模型更好地解释你所观察到的现象。在某些情况下，这个模型可能是一个隐含的朴素或“零”模型。（在第3.3.2节中，我们以这种方式评估了分类器的充分性。）验证你的模型在预测观测值方面至少与现有模型一样好。与他人分享数据和模型。他们可能会根据证据和留出预测准确性的标准，开发出更可信的模型。即使他们没有这样做，你也通过阐明需要解释的模式并列举可用模型而提供了一项服务。这反过来通过识别主体间达成共识的领域，促进了协作。

**考虑人类判断的变异性。** 如果你的研究依赖于对文化制品特征的人工标注或分类，请验证不同个体之间是否一致。丰富的经验告诉我们，人类的判断存在相当大的差异（Henrich, Heine, and Norenzayan 2010）。请尽力表明你意识到了这一点。一个最低限度的策略是让不同的个体独立标注全部或随机抽样的目标人群。然后可以使用“评估者间信度”度量来报告这些个体标注之间的一致性。科恩卡帕系数（Cohen’s kappa）是一种简单的评估者间信度度量。也有更精细的方法能够模拟个体标注能力的变异性（Passonneau and Carpenter 2014）。

**探索来自数学和（贝叶斯）统计学的思想。** 好的 idea 到处都有。学术学科和知识社群很少是完全同质的。如果有关微积分、线性代数、概率和统计学的材料介绍未能引起你的研究兴趣共鸣，请不要灰心。我们发现标准教科书通常不能很好地服务于人文及相关社会科学的学生。（第5章和第6章在一定程度上是试图改善这种状况。）幸运的是，针对几乎任何受众的数学和统计学主题讲解都是存在的。Juola and Ramsay (2017) 是一部为人文领域读者撰写的数学教材范例。我们认为人文学生和研究者会感兴趣的概率学讲解包括 Hacking (2001) 以及 Diaconis and Skyrms (2017)。

上述实践和视角过去曾为我们所有人带来益处。尽管归纳推理常常并非可靠的指南，但我们相信，采纳这些实践的人将会发现他们的努力得到了回报。

## 参考文献

Abala, K. 2012. “食谱作为历史文献。” 收录于 *牛津食品史手册*，J. M. Pilcher 编。牛津在线手册。牛津大学出版社。

Abello, J., P. Broadwell, and T. R. Tangherlini. 2012. “计算民俗学。” *ACM通讯 55* (7): 60–70.

Acerbi, A., and R. A. Bentley. 2014. “文化传递中的偏差影响流行特征的更替。” *进化与人类行为 35* (3): 228–236.

Acerbi, A., S. Ghirlanda, and M. Enquist. 2012. “时尚周期的逻辑。” *PloS one 7* (3): e32541.

Afanador-Llach, M. J., J. Baker, A. Crymble, V. Gayol, M. Grandjean, J. Isasi, F. D. Laramée, 等. 2019. *《编程历史学家》2019年存储库发布版*. Zenodo.

Agarwal, A., A. Kotalwar, and O. Rambow. 2013. “从文学文本中自动提取社会网络：以《爱丽丝梦游仙境》为例。” 收录于 *第六届国际自然语言处理联合会议论文集 (IJCNLP 2013)*，1202–1208。日本名古屋。

Aha, D. W., D. Kibler, and M. K. Albert. 1991. “基于实例的学习算法。” *机器学习 6*:37–66.

Airolti, E. M., A. G. Anderson, S. E. Fienberg, and K. K. Skinner. 2006. “谁撰写了罗纳德·里根的广播讲话稿？” *贝叶斯分析 1* (2): 289–319.

Alberich, R., J. Miro-Julia, and F. Rossello. 2002. *漫威宇宙看起来几乎像一个真实的社会网络*. 巴利阿里群岛大学。

Argamon, S. 2008. “解读伯罗斯的德尔塔值：几何与概率基础。” *文学与语言计算 23* (2): 131–147.

Arnold, J. 2018. *美国内战战役数据*.

Arnold, T., and L. Tilton. 2015. *R语言中的人文数据：探索网络、地理空间数据、图像与文本*. 纽约：斯普林格出版社。

Aronoff, M., and K. Fudeman. 2005. *什么是形态学？* 布莱克威尔出版社。

Axler, S. 2004. *线性代数应该这样学*. 第2版。纽约：斯普林格出版社。

Baayen, R. H. 2008. *分析语言数据：使用R进行统计的实用入门*. 剑桥大学出版社。

Barry, H., and A. S. Harper. 1982. “中性名字的演变。” *名字 30* (1): 15–22.

Bertin-Mahieux, T., D. P. Ellis, B. Whitman, and P. Lamere. 2011. “百万歌曲数据集。” 收录于 *第十二届国际音乐信息检索会议论文集 (ISMIR 2011)*.

Binongo, J., and W. Smith. 1999. “主成分分析在文体计量学中的应用。” *文学与语言计算 14* (4): 445–466.



## 326 • 参考文献

Bird, S., E. Klein, and E. Loper. 2009. *Natural Language Processing with Python*（《用Python进行自然语言处理》）。第一版。O’Reilly Media。
Bishop, C. M. 2007. *Pattern Recognition and Machine Learning*（《模式识别与机器学习》）。纽约：Springer。
Blei, D. M., and J. D. Lafferty. 2006. “Dynamic Topic Models”（动态主题模型）。In *Proceedings of the 23rd International Conference on Machine Learning*（《第23届国际机器学习会议论文集》），113–120。宾夕法尼亚州匹兹堡：ACM。
———. 2007. “A Correlated Topic Model of Science”（科学的关联主题模型）。*Annals of Applied Statistics*（《应用统计学年鉴》）1 (1): 17–35。
Blei, D. M., A. Y. Ng, and M. I. Jordan. 2003. “Latent Dirichlet Allocation”（隐狄利克雷分配）。*Journal of Machine Learning Research*（《机器学习研究杂志》）3: 993–1022。
Block, S., and D. Newman. 2011. “What, Where, When, and Sometimes Why: Data Mining Two Decades of Women’s History Abstracts”（何事、何地、何时以及有时为何：对二十年女性史摘要的数据挖掘）。*Journal of Women’s History*（《女性史杂志》）23 (1): 81–109。
Bode, K. 2012. *Reading by Numbers: Recalibrating the Literary Field*（《数字阅读：重新校准文学场域》）。纽约：Anthem Press。
Borgman, C. L. 2010. *Scholarship in the digital age: Information, infrastructure, and the Internet*（《数字时代的学术：信息、基础设施与互联网》）。MIT press。
Brooks, W. 2009. *Philippe Quinault, Dramatist*（《剧作家菲利普·基诺》）。Peter Lang。
Buntine, W. 2009. “Estimating Likelihoods for Topic Models”（估计主题模型的似然度）。In *Advances in Machine Learning, First Asian Conference on Machine Learning*（《机器学习进展，第一届亚洲机器学习会议》），51–64。
———. 2016. hca 0.63. http://mloss.org/software/view/527/.
Buntine, W. L., and S. Mishra. 2014. “Experiments with Non-Parametric Topic Models”（非参数主题模型的实验），In *Proceedings of the 20th ACM SIGKDD International Conference on Knowledge Discovery and Data Mining*（《第20届ACM SIGKDD国际知识发现与数据挖掘会议论文集》），881–890。KDD ’14。纽约：ACM。2014年9月9日访问。
Burrows, J. 1987. *Computation into criticism. A Study of Jane Austen’s novels and an experiment in methods*（《计算步入批评：简·奥斯汀小说研究与方法实验》）。Clarendon Press。
———. “‘Delta’: A Measure of Stylistic Difference and a Guide to Likely Authorship”（“Delta”：一种文体差异度量与作者归属指南）。*Literary and Linguistic Computing*（《文学与语言计算》）17 (3): 267–287。
Carpenter, B. 2010. *Integrating Out Multinomial Parameters in Latent Dirichlet Allocation and Naive Bayes for Collapsed Gibbs Sampling*（用于折叠吉布斯采样的隐狄利克雷分配与朴素贝叶斯模型中多项参数的边缘化）。技术报告。LingPipe。
Casella, G., and R. L. Berger. 2001. *Statistical Inference*（《统计推断》）。第二版。Duxbury Press。
Cetina, K. K. 2009. *Epistemic cultures: How the sciences make knowledge*（《认知文化：科学如何制造知识》）。Harvard University Press。
Chandler, D. 1997. “An Introduction to Genre Theory”（流派理论导论）。The Media and Communications Studies Site。
Chaney, A. J.-B., and D. M. Blei. 2012. “Visualizing Topic Models”（可视化主题模型）。In *ICWSM*。
Church, K. W., and W. A. Gale. 1995. “Poisson Mixtures”（泊松混合模型）。*Natural Language Engineering*（《自然语言工程》）1 (2): 163–190。2016年8月27日访问。
Clarke, E., and N. Cook, eds. 2004. *Empirical Musicology: Aims, Methods, Prospects*（《实验音乐学：目标、方法与展望》）。Oxford University Press。
Clement, T., and S. McLaughlin. 2016. “Measured Applause: Toward a Cultural Analysis of Audio Collections”（有量化的掌声：走向音频收藏的文化分析）。*Journal of Cultural Analytics*（《文化分析杂志》）: 11058。
Clermont, K. M., and E. Sherwin. 2002. “A Comparative View of Standards of Proof”（证明标准的比较视角）。*American Journal of Comparative Law*（《美国比较法杂志》）50 (2): 243–275。2016年12月30日访问。
Collins, J. 2010. *Bring on the Books for Everybody: How Literary Culture Became Popular Culture*（《让书籍面向所有人：文学文化如何成为流行文化》）。北卡罗来纳州达勒姆：Duke University Press。
Cook, N. 2013. *Beyond the score: Music as performance*（《超越乐谱：音乐作为表演》）。Oxford University Press。
Council, N. R. 2004. *Measuring Racial Discrimination*（《衡量种族歧视》）。National Academies Press。
Cover, T. M., and J. A. Thomas. 2006. *Elements of Information Theory*（《信息论基础》）。第二版。新泽西州霍博肯：Wiley-Interscience。
Craig, H. 2004. “Stylistic Analysis and Authorship Studies”（文体分析与作者研究），In *Companion to Digital Humanities (Blackwell Companions to Literature and Culture)*（《数字人文指南（布莱克威尔文学与文化指南）》），精装本，edited by S. Schreibman, R. Siemens, and J. Unsworth。Blackwell Companions to Literature and Culture。牛津：Blackwell Publishing Professional。
Da Silva, S. G., and J. J. Tehrani. 2016. “Comparative phylogenetic analyses uncover the ancient roots of Indo-European folktales”（比较系统发育分析揭示了印欧民间故事的古老根源）。*Royal Society Open Science*（《皇家学会开放科学》）3 (1): 150645。
Daelemans, W., and A. Van den Bosch. 2005. *Memory-Based Language Processing. Studies in Natural Language Processing*（《基于记忆的语言处理。自然语言处理研究》）。Oxford University Press。
Devitt, A. J. 1993. “Generalizing about genre: New conceptions of an old concept”（关于体裁的概括：旧概念的新构想）。*College Composition and Communication*（《大学写作与交流》）44 (4): 573–586。
Diaconis, P., and B. Skyrms. 2017. *Ten Great Ideas about Chance*（《关于机会的十个伟大思想》）。Princeton University Press。
Elson, D. K., N. Dames, and K. R. McKeown. 2010. “Extracting social networks from literary fiction”（从文学小说中提取社会网络）。In *Proceedings of the 48th Annual Meeting of the Association for Computational Linguistics*（《第48届计算语言学协会年会论文集》），138–147。瑞典乌普萨拉。
Escarpit, R. 1958. *Sociologie de la littérature*（《文学社会学》）。P.U.F。
Evert, S., T. Proisl, F. Jannidis, I. Reger, P. Steffen, C. Schöch, and T. Vitt. 2017. “Understanding and explaining Delta measures for authorship attribution”（理解与解释用于作者归属的Delta度量）。*Digital Scholarship in the Humanities*（《人文数字学术》）32 (suppl 2): ii4–ii16。
*Feeding America: The Historic American Cookbook Dataset*（《养活美国：美国历史食谱数据集》）。东兰辛：密歇根州立大学图书馆特藏部。https://www.lib.msu.edu/feedingamericadatal/。访问日期：2018-07-23。
Felski, R. 2008. *Uses of Literature*（《文学的用途》）。牛津：Wiley-Blackwell。
Fischer, D. H. 1989. *Albion’s Seed: Four British Folkways in America*（《阿尔比恩的种子：美国的四种英国民俗》）。Oxford University Press。
Frigg, R., and Charlotte Werndl. 2011. “Entropy: A Guide for the Perplexed”（熵：困惑者的指南）。In *Probabilities in Physics*（《物理学中的概率》）。牛津、纽约：Oxford University Press。
Gelman, A., J. B. Carlin, H. S. Stern, and D. B. Rubin. 2003. *Bayesian Data Analysis*（《贝叶斯数据分析》）。第二版。Chapman and Hall/CRC。
Gerrish, S., and D. M. Blei. 2012. “How They Vote: Issue-Adjusted Models of Legislative Behavior”（他们如何投票：经议题调整的立法行为模型）。In *Advances in Neural Information Processing Systems*（《神经信息处理系统进展》），2753–2761。
Glynn, C., S. T. Tokdar, B. Howard, and D. L. Banks. 2018. “Bayesian Analysis of Dynamic Linear Topic Models”（动态线性主题模型的贝叶斯分析）。*Bayesian Analysis*（《贝叶斯分析》）。
Gourevitch, A. 2016. “Quitting Work but Not the Job: Liberty and the Right to Strike”（辞职但不失工作：自由与罢工权）。*Perspectives on Politics*（《政治学展望》）14 (2): 307–323。2017年6月8日访问。
Government of Canada, S. C. 1998. *Previous Standard - Race (Ethnicity)*（先前标准 - 种族（族裔））。https://www.statcan.gc.ca/eng/concepts/definitions/previous/preethnicity.
———. 2015. *Visible Minority of Person*（可见少数族裔人士）。https://www23.statcan.gc.ca/imdb/p3Var.pl?Function=DEC&Id=45152.
Gregory, I. N., and P. S. Ell. 2007. *Historical GIS: Technologies, Methodologies, and Scholarship*（《历史地理信息系统：技术、方法与学术》）。剑桥、纽约：Cambridge University Press。
Gries, S. 2013. *Statistics for Linguistics with R: A Practical Introduction*（《面向语言学的R统计：实用入门》）。De Gruyter Mouton。
Grieve, J. 2007. “Quantitative Authorship Attribution: An Evaluation of Techniques”（定量作者归属：技术评估）。*Literary and Linguistic Computing*（《文学与语言计算》）22 (3): 251–270。
Grinstead, C. M., and L. J. Snell. 2012. *Introduction to Probability*（《概率论导论》）。第二版。American Mathematical Society。
Guo, P. 2014. *Python Is Now the Most Popular Introductory Teaching Language at Top U.S. Universities*（Python现已成为美国顶尖大学最受欢迎的入门教学语言）。https://cacm.acm.org/blogs/blog-cacm/176450-pythonis-now-the-most-popular-introductory-teaching-language-at-top-u-s-universities/fulltext。
Hacking, I. 2001. *An Introduction to Probability and Inductive Logic*（《概率与归纳逻辑导论》）。Cambridge University Press。
Hammond, N. 2007. “Highly Irregular: Defining Tragicomedy in Seventeenth-Century France”（极不规则：定义十七世纪法国的悲喜剧）。In *Early Modern Tragicomedy*（《近代早期悲喜剧》），edited by S. Mukherji and R. Lyne, 76–83。DS Brewer。
Hayles, N. K. 2012. *How We Think: Digital Media and Contemporary Technogenesis*（《我们如何思考：数字媒体与当代技术生成》）。University of Chicago Press。
Heinrich, G. 2009. *Parameter Estimation for Text Analysis*（《文本分析的参数估计》）。技术报告。版本2.9。vsonix GmbH, University of Leipzig。
Henrich, J., S. J. Heine, and A. Norenzayan. 2010. “Most People Are Not WEIRD”（大多数人并非“WEIRD”）。*Nature*（《自然》）466 (7302): 29。
Herrmann, J. B., K. van Dalen-Oskam, and C. Schöch. 2015. “Revisiting style, a key concept in literary studies”（重访风格，文学研究中的一个关键概念）。*Journal of Literary Theory*（《文学理论杂志》）9 (1): 25–52。
Hoff, P. D. 2009. *A First Course in Bayesian Statistical Methods*（《贝叶斯统计方法第一课程》）。纽约：Springer。
Hoggart, R. 1957. *The Uses of Literacy: Aspects of Working-Class Life with Special References to Publications and Entertainments*（《识字的用途：工人阶级生活的方方面面，特别涉及出版与娱乐》）。伦敦：Chatto and Windus。
Holmes, D. I. 1994. “Authorship attribution”（作者归属）。*Computers and the Humanities*（《计算机与人文》）28 (2): 87–106。
————. 1998. “The Evolution of Stylometry in Humanities scholarship”（人文研究中统计文体学的演变）。*Literary and Linguistic Computing*（《文学与语言计算》）13 (3): 111–117。
Hoover, D. L. 2007. “Corpus Stylistics, Stylometry, and the Styles of Henry James”（语料库文体学、统计文体学与亨利·詹姆斯的风格）。*Style*（《风格》）41 (2)。
Hout, M. 2004. *Getting the Most out of the GSS Income Measures*（《最大限度利用GSS收入测量值》）。技术报告101。National Opinion Research Center Washington。2017年2月14日访问。
Huber, M. 2007. “The Old Bailey Proceedings, 1674–1834. Evaluating and annotating a corpus of 18th- and 19th-century spoken English”（《老贝利法庭记录，1674–1834年。评估与标注一个18、19世纪英语口语语料库》）。In *Annotating Variation and Change (Studies in Variation, Contacts and Change in English 1)*（《标注变异与变化（英语变异、接触与变化研究1）》），edited by A. Meurman-Solin and A. Nurmi。University of Helsinki。
Huber, M., M. Nissel, and K. Puga. 2016. *Old Bailey Corpus 2.0*（《老贝利语料库2.0》）。
Igarashi, Y. 2015. “Statistical Analysis at the Birth of Close Reading”（细读诞生之初的统计分析）。*New Literary History*（《新文学史》）46 (3): 485–504。
Imai, K. 2018. *Quantitative Social Science. An Introduction*（《定量社会科学：导论》）。Princeton University Press。
James, B. 2010. *Battling Expertise with the Power of Ignorance*（《以无知之力对抗专业知识》）。堪萨斯州劳伦斯。
Jannidis, F., and G. Lauer. 2014. “Burrows Delta and its Use in German Literary History”（Burrows Delta及其在德国文学史中的应用）。In *Distant Readings. Topologies of German Culture in the Long Nineteenth Century*（《远读：长十九世纪德国文化的拓扑学》），edited by M. Ertan and L. Tatlock, 29–54。Camden House。
Jaynes, E. T. 2003. *Probability Theory: The Logic of Science*（《概率论：科学的逻辑》）。剑桥、纽约：Cambridge University Press。
Jockers, M. L. 2014. *Text Analysis with R for Students of Literature*（《面向文学学生的R文本分析》）。纽约：Springer。
Jones, E., T. Oliphant, P. Peterson, et al. 2001–2017. *SciPy: Open source scientific tools for Python*（《SciPy：Python的开源科学工具》）。在线；2017-09-09访问。
Jones, L. V. 1986. *The Collected Works of John W. Tukey: Philosophy and Principles of Data Analysis 1949–1964*（《约翰·W·图基文集：数据分析哲学与原理1949–1964》）。第3卷。CRC Press。
Juola, P. 2006. “Authorship Attribution”（作者归属）。*Foundations and Trends®in Information Retrieval*（《信息检索基础与趋势®》）1 (3): 233–334。
Juola, P., and S. Ramsay. 2017. *Six Septembers: Mathematics for the Humanist*（《六个九月：面向人文学者的数学》）。内布拉斯加州林肯：Zea Books。
Jurafsky, D., and J. H. Martin. 即将出版。*Speech and Language Processing*（《语音与语言处理》）。第三版。Prentice Hall。
Kadane, J. B. 2011. *Principles of Uncertainty*（《不确定性原理》）。佛罗里达州博卡罗顿：Chapman and Hall/CRC。



Karsdorp, F., M. Kestemont, C. Schöch, and A. van den Bosch. 2015. “爱情方程式：法国古典戏剧中浪漫关系的计算建模。” 载于 *第六届叙事计算模型研讨会 (CMN 2015)*，由 M. A. Finlayson, B. Miller, A. Lieto, and R. Ronfard 编辑，45:98–107。信息学开放获取系列 (OASIcs)。德国达姆施塔特：Schloss Dagstuhl–Leibniz 信息学中心。

Kessler, J. 2017. “Scattertext：一个基于浏览器的可视化工具，用于展示语料库的差异。” 载于 *ACL 2017会议论文集，系统演示部分*，85–90。加拿大温哥华：计算语言学协会。

Kestemont, M. 2014. “作者归属中的功能词：从巫术到理论？” 载于 *第三届文学计算语言学研讨会论文集*，59–66。瑞典哥德堡：计算语言学协会。

Kestemont, M., S. Moens, and J. Deploige. 2015. “十二世纪的合作作者身份：希尔德加德·冯·宾根与吉贝尔·德·热姆布洛的文体计量学研究。” *数字人文奖学金* 30 (2): 199–224。

Kestemont, M., J. Stover, M. Koppel, F. Karsdorp, and W. Daelemans. 2016. “尤利乌斯·凯撒著作的认证。” *专家系统及其应用*。纽约州塔里敦：63 (30): 86–96。

Knowles, A. K., and A. Hillier, 编. 2008. *定位历史：地图、空间数据和GIS如何改变历史学术研究*。ESRI。

Koppel, M., J. Schler, and S. Argamon. 2009. “作者归属中的计算方法。” *美国信息科学与技术学会杂志* 60 (1): 9–26。

Krafft, P., J. Moore, B. Desmarais, and H. M. Wallach. 2012. “主题分区的多网络嵌入。” 载于 *神经信息处理系统进展*，2807–2815。

Kraig, B. 2013. *牛津美国食品与饮料百科全书*。第1卷。牛津大学出版社。

Latour, B. 2004. “批判为何失灵？从事实到关切。” *批评探索* 30 (2): 225–248。

Lauderdale, B. E., and T. S. Clark. 2014. “使用文本和选票缩放具有政治意义的维度。” *美国政治学杂志* 58 (3): 754–771。

Lee, P. M. 2012. *贝叶斯统计学：导论*。第4版。Wiley。

Lieberson, S. 2000. *品味问题：名字、时尚与文化如何改变*。康涅狄格州纽黑文：耶鲁大学出版社。

Lieberson, S., and F. B. Lynn. 2003. “作为品味的流行：对命名过程的应用。” *Onoma* 38: 235–276。

Longone, J. *养育美国：美国历史食谱项目*。http://digital.lib.msu.edu/projects/cookbooks/html/intro_essay.cfm。访问日期：2018-07-23。

Louwerse, M., S. Hutchinson, and Z. Cai. 2012. “中国路径论证：使用统计语言频率预测中国和中东城市的经纬度。” 载于 *认知科学学会年会论文集*，第34卷。

Louwerse, M., and B. Nick. 2012. “通过地图和语言表示空间结构：《指环王》编码了中土世界的空间结构。” *认知科学* 36 (8): 1556–1569。

Manning, C. D., and H. Schütze. 1999. *统计自然语言处理基础*。马萨诸塞州剑桥：麻省理工学院出版社。

330 • 参考文献

McCarty, W. 2004a. “知晓……文学研究中的建模。” 载于 *数字文学研究指南*，由 S. Schreibman and R. Siemens 编辑。Blackwell。

———. 2004b. “建模：词语与意义研究。” 载于 *数字人文指南*，由 S. Schreibman, R. Siemens, and J. Unsworth 编辑。Blackwell。

———. 2005. *人文计算*。汉普郡贝辛斯托克：Palgrave Macmillan。

McKinney, W. 2012a. “Python中统计计算的数据结构。” 载于 *第9届Python科学会议论文集*，51–56。

———. 2012b. *Python数据分析：使用Pandas、NumPy和IPython进行数据整理*。第1版。北京：O’Reilly Media。

———. 2017. *Python数据分析*。第2版。O’Reilly。

Mimno, D. 2012a. “计算历史编纂学：一个世纪古典期刊的数据挖掘。” *ACM文化遗产计算杂志* 5 (1): 3:1–3:19。

———. 2012b. “主题回归。” 博士论文，马萨诸塞大学阿默斯特分校。

国民教育与青年部. 2018. *普通与技术高中二年级和一年级教学大纲草案*。

Mitchell, J. 2001. “食谱作为社会和历史文献：苏格兰案例研究。” *食品服务技术* 1 (1): 13–23。

Mitchell, R. 2015. *使用Python进行网页抓取：从现代网络收集数据*。O’Reilly Media。

Moretti, F. 2011. “网络理论，情节分析。” *新左派评论* 68:80–102。

Mosteller, F. 1987. “《联邦党人文集》作者写作风格的统计研究。” *美国哲学学会会刊* 131 (2): 132–140。

Mosteller, F., and D. L. Wallace. 1964. *推理与有争议的作者身份：联邦党人文集*。马萨诸塞州里丁：Addison-Wesley。

Muller, C. 1967. *词汇统计研究：皮埃尔·高乃依戏剧词汇*。巴黎：Larousse。

Murphy, K. P. 2012. *机器学习：概率视角*。马萨诸塞州剑桥：麻省理工学院出版社。

Newman, M. 2010. *网络：导论*。纽约州纽约：牛津大学出版社。

Nguyen, D., R. Gravel, D. Trieschnigg, and T. Meder. 2013. “你认为我多大？Twitter中语言与年龄的研究。” 载于 *ICWSM*。

Nini, A. 2018. “开膛手杰克信件的作者分析。” *数字人文奖学金* 33 (3): 621–636。

Passonneau, R. J., and B. Carpenter. 2014. “标注模型的益处。” *计算语言学协会会刊* 2:311–326。

参考文献 • 331

Ramsay, S. 2014. “四处探索的诠释学；或者，你如何处理一百万本书。” 载于 *过去的游戏：用技术教与学历史*，由 K. Kee 编辑，111–120。密歇根州安娜堡：密歇根大学出版社。

Rao, J. R., P. Rohatgi, 等. 2000. “匿名性能否真正保证隐私？” 载于 *USENIX安全研讨会*，85–96。访问于2017年8月31日。

Riddell, A. B. 2014. “如何阅读22,198篇期刊文章：用主题模型研究德国研究史。” 载于 *远距离阅读：19世纪德国文化拓扑*，由 M. Erlin and L. Tatlock 编辑，91–114。纽约州罗切斯特：Camden House。

Robinson, D. 2017. *Python的惊人增长 | Stack Overflow*。https://stackoverflow.blog/2017/09/06/incredible-growth-python/。

Rosen-Zvi, Michal, Chaitanya Chemudugunta, Thomas Griffiths, Padhraic Smyth, and Mark Steyvers. 2010. “从文本语料库学习作者-主题模型。” *ACM信息系统汇刊* 28, no. 1 (2010年1月): 4:1–4:38。https://doi.org/10.1145/1658377.1658381。

Said, E. W. 1978. *东方学*。纽约：Pantheon Books。

Schneirov, R., S. Stromquist, and N. Salvatore, 编. 1999. *普尔曼罢工与1890年代的危机：劳工与政治论文集*。美国历史上的工人阶级。伊利诺伊州厄巴纳：伊利诺伊大学出版社。

Schöch, C. 2017. “类型主题建模：法国古典与启蒙戏剧的探索。” *数字人文季刊* 11 (2)。

Schofield, A., M. ans Magnusson, and D. Mimno. 2017. “停止移除：重新思考主题模型的停用词移除。” 载于 *第15届计算语言学协会欧洲分会会议论文集：第2卷，短篇论文*，2:432–436。

Schofield, A., and D. Mimno. 2016. “苹果对苹果：词干提取器对主题模型的影响。” *计算语言学协会会刊* 4:287–300。

Schreibman, S., R. Siemens, and J. Unsworth, 编. 2004. *数字人文指南*。Blackwell。

Sebastiani, F. 2002. “自动文本分类中的机器学习。” *ACM计算机综述* 34 (1): 1–47。

Sewell Jr, W. H. 2005. “社会与文化史的政治无意识，或，一个前定量历史学家的忏悔。” 载于 *人文科学中的方法政治：实证主义及其认识论他者*。杜克大学出版社。

Shalizi, C. 2011. “图、树、唯物主义、捕鱼。” 载于 *阅读图、地图和树：对弗兰科·莫莱蒂的回应*，由 J. Holbo and J. Goodwin 编辑。Parlor Press。



## 2.6 数据科学项目步骤总结
数据科学项目涉及几个关键步骤，从数据获取到模型评估和沟通。理解这一工作流程对于有效应用数据科学技术至关重要。

## 2.7 数据获取
数据是任何数据科学项目的基础。数据可以来自各种来源，例如文件、数据库、API或网页抓取。

## 2.8 数据清洗
原始数据通常很杂乱，需要清洗。这一步包括处理缺失值、纠正错误和确保一致性。

## 2.9 探索性数据分析（EDA）
EDA涉及使用可视化方法总结数据集的主要特征。它有助于理解数据和制定假设。

## 2.10 特征工程与选择
特征工程涉及从现有数据创建新变量以提高模型性能。特征选择涉及选择最相关的变量。

## 2.11 建模
建模涉及将统计或机器学习算法应用于数据。模型的选择取决于问题和数据。

## 2.12 评估
模型评估评估模型的表现。常见的指标包括准确率、精确率、召回率和F1分数。

## 2.13 部署与沟通
一旦模型开发完成，就需要将其部署到生产环境中。与利益相关者沟通结果也至关重要。

## 3.1 Python数据科学生态系统
Python拥有丰富的数据科学库生态系统，包括NumPy、pandas、Matplotlib和scikit-learn。

## 3.2 安装Python和包
安装Python和必要的包是第一步。Anaconda等工具简化了这个过程。

## 3.3 Jupyter Notebooks
Jupyter notebooks是一个用于编写和运行代码的交互式环境，使其成为数据探索和分析的理想选择。

## 3.4 IPython Magic Commands
IPython magic命令，如`%timeit`，提供了执行常见任务的便捷方式。

## 3.5 代码单元格和Markdown单元格
Jupyter notebooks由用于执行代码的代码单元格和用于文档的markdown单元格组成。

## 3.6 获取帮助
Python及其库拥有广泛的文档和社区支持来解决问题。

## 4.1 Python中的数据结构
Python提供内置数据结构，如列表、元组、字典和集合，它们是数据处理的基础。

## 4.2 列表和元组
列表是可变序列，而元组是不可变的。两者都用于存储项目的集合。

## 4.3 字典
字典存储键值对，对于映射数据很有用。

## 4.4 集合
集合是唯一元素的无序集合，对于成员测试和消除重复项很有用。

## 4.5 控制流
控制流语句如`if`、`for`和`while`根据条件指导代码的执行。

## 4.6 函数
函数是执行特定任务的可重用代码块，促进模块化和可读性。

## 4.7 列表推导式
列表推导式提供了一种基于现有序列创建列表的简洁方法。

## 4.8 生成器和迭代器
生成器和迭代器允许高效地遍历大型数据集，而无需将所有内容加载到内存中。

## 4.9 文件I/O
从文件读取和写入对于数据存储和检索至关重要。

## 4.10 异常
异常处理管理程序执行期间可能发生的错误。

## 4.11 模块和包
模块是包含Python代码的文件，而包是模块的集合，组织成层次结构。

## 4.12 虚拟环境
虚拟环境隔离项目依赖关系，防止不同项目之间的冲突。

## 5.1 NumPy库
NumPy为大型多维数组和矩阵提供支持，并提供对其进行操作的数学函数。

## 5.2 NumPy数组
NumPy数组是核心数据结构，提供高效的存储和操作。

## 5.3 数组创建
数组可以从Python列表创建，使用`np.array()`等函数，或者从头开始使用`np.zeros()`、`np.ones()`或`np.arange()`创建。

## 5.4 数组属性
数组具有如`shape`、`dtype`和`ndim`等属性来描述其性质。

## 5.5 数组索引和切片
访问和修改数组中的元素通过索引和切片完成，类似于Python列表。

## 5.6 数组重塑
数组可以使用`reshape()`等方法重塑为不同的维度。

## 5.7 数组广播
广播允许NumPy对不同形状的数组执行操作。

## 5.8 向量化
向量化用数组操作取代显式循环，从而加快代码执行速度。

## 5.9 NumPy函数
NumPy提供了广泛的数学和逻辑操作函数。

## 6.1 pandas简介
pandas是一个用于数据操作和分析的库，提供Series和DataFrame等数据结构。

## 6.2 Series
Series是一个一维标记数组，能够容纳任何数据类型。

## 6.3 DataFrame
DataFrame是一个二维标记数据结构，具有可能不同类型的列。

## 6.4 从文件创建DataFrames
DataFrame可以从多种文件格式创建，如CSV、Excel和JSON。

## 6.5 基本DataFrame操作
选择、过滤和排序等操作对于数据探索至关重要。

## 6.6 数据选择
在pandas中选择数据涉及使用`loc`和`iloc`等索引器。

## 6.7 过滤数据
根据条件过滤数据有助于专注于相关的子集。

## 6.8 处理缺失数据
缺失数据很常见，可以使用`dropna()`或`fillna()`等方法处理。

## 6.9 数据清洗
数据清洗包括纠正错误、删除重复项以及将数据转换为可用格式。

## 6.10 数据转换
转换操作包括合并、重塑和聚合数据。

## 6.11 数据聚合
聚合涉及使用`groupby()`和`agg()`等函数总结数据。

## 6.12 使用pandas进行数据可视化
pandas与Matplotlib集成，可以直接从DataFrames创建绘图。

## 7.1 数据可视化简介
数据可视化对于探索和传达数据中的模式至关重要。

## 7.2 Matplotlib基础
Matplotlib是Python中的基础绘图库，提供广泛的自定义选项。

## 7.3 绘图类型
常见的绘图类型包括折线图、散点图、条形图、直方图和箱线图。

## 7.4 自定义绘图
绘图可以通过标题、标签、图例和样式进行自定义以增强清晰度。

## 7.5 统计绘图
直方图和箱线图等统计绘图有助于理解数据分布。

## 7.6 使用Seaborn进行高级可视化
Seaborn是建立在Matplotlib之上的库，简化了创建美观的统计图形的过程。

## 8.1 网页抓取简介
网页抓取涉及从网站中提取数据，对于数据收集很有用。

## 8.2 HTTP和HTML
理解HTTP协议和HTML结构对于网页抓取至关重要。

## 8.3 使用BeautifulSoup解析HTML
BeautifulSoup是一个用于解析HTML和XML文档的Python库。

## 8.4 遍历解析树
遍历解析树允许从网页中提取特定元素。

## 8.5 处理不同的HTML结构
网站具有不同的结构，因此抓取代码必须相应地进行调整。

## 8.6 处理动态内容
通过JavaScript加载的动态内容需要不同的技术，例如使用Selenium。

## 8.7 道德考虑
网页抓取应尊重网站的服务条款和robots.txt文件。

## 8.8 存储抓取的数据
抓取的数据应以CSV或数据库等适当的格式存储以供进一步分析。

## 9.1 自然语言处理（NLP）简介
NLP涉及处理和分析人类语言数据，实现文本分类和情感分析等应用。

## 9.2 文本预处理
预处理步骤包括分词、小写化、去除标点符号和停用词。

## 9.3 分词
分词将文本分割成单个标记，例如单词或句子。

## 9.4 词干提取和词形还原
词干提取将单词还原为词根形式，而词形还原则考虑上下文以获得更准确的结果。

## 9.5 词袋模型
词袋模型将文本表示为单词频率的集合，忽略顺序。

## 9.6 TF-IDF
TF-IDF（词频-逆文档频率）根据单词在文档中相对于语料库的重要性为其赋予权重。

## 9.7 词嵌入
词嵌入如Word2Vec在密集向量空间中捕获单词之间的语义关系。

## 9.8 N-grams
N-grams是文本中n个项目的连续序列，对于捕获局部上下文很有用。

## 9.9 文本分类
文本分类为文本分配预定义的类别，通常使用机器学习算法。

## 9.10 情感分析
情感分析确定文本的情感基调，对于理解观点很有用。

## 10.1 机器学习简介
机器学习涉及从数据中学习模式以进行预测或决策的算法。

## 10.2 监督学习
监督学习使用标记数据来训练模型，例如回归和分类。

## 10.3 无监督学习
无监督学习在未标记数据中寻找隐藏模式，例如聚类和降维。

## 10.4 模型训练和评估
训练涉及将模型拟合到数据，而评估则评估其在未见数据上的表现。

## 10.5 过拟合和欠拟合
过拟合发生在模型学习训练数据中的噪声时，而欠拟合发生在模型过于简单无法捕获模式时。

## 10.6 交叉验证
交叉验证通过多次将数据划分为训练集和验证集来估计模型性能。

## 10.7 超参数调优
超参数调优涉及调整模型参数以优化性能。

## 10.8 集成方法
集成方法结合多个模型以改进预测，例如随机森林和梯度提升。

## 10.9 降维
降维技术如PCA在保留信息的同时减少特征数量。

## 10.10 聚类
聚类将相似的数据点分组在一起，对于模式发现很有用。

## 11.1 网络分析简介
网络分析研究实体之间的关系，将其建模为节点和边。

## 11.2 表示网络
网络可以使用邻接矩阵或边列表表示。

## 11.3 网络指标
度、密度和中心性等指标量化网络属性。

## 11.4 社区检测
社区检测识别网络中密集连接的节点组。

## 11.5 网络可视化
可视化网络有助于理解其结构和模式。

## 12.1 地理空间分析简介
地理空间分析涉及处理具有地理成分（如坐标）的数据。

## 12.2 地理编码
地理编码将地址转换为地理坐标。

## 12.3 坐标参考系统
坐标参考系统定义了地理坐标如何映射到地球上的位置。

## 12.4 地理空间数据格式
shapefiles和GeoJSON等格式用于存储地理空间数据。

## 12.5 使用Python进行地理空间分析
GeoPandas和Cartopy等库促进了Python中的地理空间分析。

## 13.1 统计学简介
统计学提供了收集、分析和解释数据的方法。

## 13.2 描述性统计
描述性统计通过均值、中位数和标准差等度量来总结数据。

## 13.3 概率分布
概率分布对不同结果的可能性进行建模，例如正态分布。

## 13.4 统计推断
统计推断根据样本数据对总体得出结论。

## 13.5 假设检验
假设检验评估观察到的效果是否具有统计显著性。

## 13.6 回归分析
回归分析对变量之间的关系建模，通常用于预测。

## 13.7 时间序列分析
时间序列分析处理随时间收集的数据点，识别趋势和模式。

## 14.1 贝叶斯统计简介
贝叶斯统计使用概率分布根据新证据更新信念。

## 14.2 贝叶斯推断
贝叶斯推断将先验知识与数据结合以形成后验分布。

## 14.3 先验和后验
先验代表初始信念，而后验是观察数据后更新的信念。

## 14.4 贝叶斯模型
贝叶斯模型明确地结合不确定性，对于复杂问题很有用。

## 15.1 主题建模简介
主题建模发现文档集合中的抽象主题。

## 15.2 潜在狄利克雷分配（LDA）
LDA是一个生成模型，假设文档是主题的混合，主题是单词的混合。

## 15.3 训练和评估主题模型
训练涉及将模型拟合到数据，而评估则使用连贯性和困惑度等指标。

## 15.4 可视化主题
可视化主题有助于解释模型的输出并理解语料库中的主题。

## 16.1 作者归属简介
作者归属旨在根据写作风格识别文本的作者。

## 16.2 风格计量学
风格计量学分析语言特征，如单词频率和句子长度，以表征风格。

## 16.3 机器学习方法
SVM和随机森林等机器学习模型可用于作者分类。

## 16.4 评估和解释
评估模型涉及准确率和混淆矩阵等指标，而解释则考虑特征重要性。

## 17.1 数据伦理简介
数据伦理解决数据收集、分析和应用中的道德问题。

## 17.2 隐私和同意
隐私问题涉及保护个人信息，而同意确保个人同意数据使用。

## 17.3 偏见和公平性
数据或算法中的偏见可能导致不公平的结果，需要仔细考虑。

## 17.4 透明度和问责制
透明度涉及解释数据的使用方式，而问责制确保负责任的数据实践。

## 17.5 伦理框架
伦理框架为处理复杂的数据相关困境提供指导。

## 18.1 项目管理简介
有效的项目管理确保数据科学项目成功完成。

## 18.2 定义问题
清晰地定义问题可以指导整个项目并统一预期。

## 18.3 规划和执行
规划涉及设定时间表、资源和里程碑，而执行则遵循计划。

## 18.4 协作和沟通
协作工具和沟通技巧对于基于团队的项目至关重要。

## 18.5 文档和可重复性
记录代码和方法确保可重复性并促进知识共享。

## 19.1 大数据简介
大数据是指对于传统处理来说太大或太复杂的数据集，需要专门的工具。

## 19.2 分布式计算
分布式计算框架如Hadoop和Spark通过在集群中分配处理来处理大数据。

## 19.3 云平台
AWS和Google Cloud等云平台提供可扩展的大数据分析资源。

## 19.4 数据管道
数据管道自动化从来源到分析的数据流，确保效率和可靠性。

## 20.1 深度学习简介
深度学习使用具有多层的神经网络来建模数据中的复杂模式。

## 20.2 神经网络
神经网络由相互连接的层组成，每层执行计算。

## 20.3 训练深度学习模型
训练涉及通过反向传播调整权重以最小化损失函数。

## 20.4 深度学习的应用
深度学习在图像识别、自然语言处理和语音识别等领域表现出色。

## 21.1 推荐系统简介
推荐系统预测用户对物品的偏好，增强个性化。

## 21.2 协同过滤
协同过滤使用用户行为数据基于相似性推荐物品。

## 21.3 基于内容的过滤
基于内容的过滤推荐与用户过去喜欢的物品相似的物品。

## 21.4 混合方法
混合方法结合协同和基于内容的方法以获得更好的推荐。

## 22.1 因果推断简介
因果推断旨在从数据中确定因果关系。

## 22.2 相关性与因果关系
相关性不意味着因果关系；因果推断需要仔细的研究设计。

## 22.3 实验设计
随机对照试验是建立因果关系的黄金标准。

## 22.4 观察性研究
观察性研究可以暗示因果关系，但容易受到混淆的影响。

## 23.1 强化学习简介
强化学习涉及智能体通过与环境交互来学习做出决策。

## 23.2 智能体和环境
智能体在环境中采取行动，并根据结果获得奖励或惩罚。

## 23.3 策略和价值函数
策略将状态映射到行动，而价值函数估计预期奖励。

## 23.4 探索与利用
平衡对新行动的探索和对已知奖励行动的利用是关键。

## 24.1 图模型简介
图模型使用图表示变量之间的概率关系。

## 24.2 贝叶斯网络
贝叶斯网络是有向无环图，对条件依赖关系建模。

## 24.3 马尔可夫随机场
马尔可夫随机场是表示无方向依赖关系的无向图。

## 25.1 信息检索简介
信息检索涉及根据查询从集合中查找相关文档。

## 25.2 索引
索引组织文档以便高效检索。

## 25.3 查询处理
查询处理解释用户查询并检索匹配的文档。

## 25.4 排名
排名算法根据相关性对文档排序以改善用户体验。

## 26.1 计算机视觉简介
计算机视觉使机器能够解释来自图像或视频的视觉信息。

## 26.2 图像处理
图像处理涉及操作图像以增强或提取信息。

## 26.3 物体检测
物体检测识别并定位图像中的物体。

## 26.4 图像分类
图像分类根据图像内容为其分配标签。

## 27.1 语音识别简介
语音识别将口语转换为文本，实现基于语音的交互。

## 27.2 音频处理
音频处理涉及分析和转换声音信号。

## 27.3 声学模型
声学模型将音频特征映射到音素或单词。

## 27.4 语言模型
语言模型预测单词序列的可能性，提高识别准确性。

## 28.1 时间序列预测简介
时间序列预测根据历史模式预测未来值。

## 28.2 经典方法
ARIMA等经典方法对趋势、季节性和噪声建模。

## 28.3 机器学习方法
机器学习模型可以捕获时间序列数据中的复杂模式。

## 28.4 评估指标
MAE和RMSE等指标评估预测准确性。

## 29.1 生存分析简介
生存分析研究事件发生时间数据，例如故障时间或持续时间。

## 29.2 Kaplan-Meier估计量
Kaplan-Meier估计量提供非参数生存曲线。

## 29.3 Cox比例风险模型
Cox模型评估协变量对生存时间的影响。

## 30.1 异常检测简介
异常检测识别偏离正常行为的不寻常模式。

## 30.2 统计方法
统计方法使用概率分布来标记异常值。

## 30.3 机器学习方法
隔离森林等机器学习模型学习正常模式并检测异常。

## 31.1 模型可解释性简介
模型可解释性解释模型如何做出预测，建立信任和洞察力。

## 31.2 特征重要性
特征重要性根据变量对模型预测的贡献进行排序。

## 31.3 部分依赖图
部分依赖图显示单个特征对预测的影响。

## 31.4 SHAP值
SHAP值为单个预测提供一致的解释。

## 32.1 A/B测试简介
A/B测试比较两个版本以确定哪个表现更好。

## 32.2 实验设计
设计A/B测试涉及随机化、对照组和样本量计算。

## 32.3 统计分析
分析结果使用假设检验来确定显著性。

## 32.4 决策制定
基于A/B测试结果的决策应考虑实际和业务影响。

## 33.1 数据隐私简介
数据隐私涉及保护个人信息免受未经授权的访问。

## 33.2 匿名化技术
匿名化移除或混淆数据集中的身份信息。

## 33.3 差分隐私
差分隐私向查询添加噪声以保护个人隐私。

## 33.4 法律和道德考虑
遵守GDPR等法规和道德原则至关重要。

## 34.1 数据治理简介
数据治理确保组织内的数据质量、安全性和可用性。

## 34.2 数据质量管理
数据质量管理包括分析、清洗和监控数据。

## 34.3 元数据管理
元数据管理编目数据资产以供发现和理解。

## 34.4 数据安全
数据安全保护数据免受泄露和未经授权的访问。

## 35.1 机器学习操作（MLOps）简介
MLOps将机器学习集成到DevOps中，简化部署和监控。

## 35.2 模型部署
模型部署使训练好的模型可用于生产环境中的预测。

## 35.3 模型监控
模型监控跟踪随时间推移的性能以检测漂移或退化。

## 35.4 持续训练
持续训练使用新数据更新模型以保持准确性。

## 36.1 负责任AI简介
负责任的AI以合乎道德和公平的方式开发和部署AI系统。

## 36.2 公平性和偏见缓解
公平性技术减少数据和算法中的偏见。

## 36.3 透明度和可解释性
透明度涉及记录AI系统，而可解释性使决策易于理解。

## 36.4 问责制和治理
问责制结构确保AI系统可审计并受到负责任的治理。

## 37.1 AI促进社会公益简介
AI促进社会公益将技术应用于解决社会挑战。

## 37.2 医疗保健应用
AI改善诊断、治疗和医疗保健服务。

## 37.3 环境应用
AI协助气候建模、保护和资源管理。

## 37.4 教育应用
AI个性化学习并支持教育公平。

## 38.1 量子机器学习简介
量子机器学习将量子计算与机器学习相结合。

## 38.2 量子算法
Grover和Shor等量子算法为特定任务提供加速。

## 38.3 量子神经网络
量子神经网络探索学习中的量子优势。

## 39.1 自动化机器学习（AutoML）简介
AutoML自动化应用机器学习的端到端流程。

## 39.2 神经架构搜索
神经架构搜索发现最优的神经网络设计。

## 39.3 超参数优化
超参数优化自动化调优以获得更好的性能。

## 40.1 联邦学习简介
联邦学习在不共享原始数据的情况下跨分散数据源训练模型。

## 40.2 隐私保护技术
安全聚合等技术在联邦学习期间保护数据。

## 40.3 应用
联邦学习在保护隐私的同时实现协作。

## 41.1 迁移学习简介
迁移学习利用一个任务的知识来提高另一个任务的性能。

## 41.2 预训练模型
预训练模型为新任务提供基础，所需数据更少。

## 41.3 微调
微调将预训练模型适应到特定领域或任务。

## 42.1 元学习简介
元学习专注于学习如何学习，提高跨任务的泛化能力。

## 42.2 小样本学习
小样本学习从每个类的极少数示例中学习。

## 42.3 模型无关元学习（MAML）
MAML优化初始参数以便快速适应新任务。

## 43.1 可解释AI（XAI）简介
XAI使AI系统对人类透明且可解释。

## 43.2 可解释性方法
LIME和SHAP等方法为预测提供局部解释。

## 43.3 以用户为中心的解释
解释应针对不同利益相关者的需求量身定制。

## 44.1 AI伦理简介
AI伦理解决AI开发和部署的道德影响。

## 44.2 道德原则
公平、问责和透明度等原则指导道德AI。

## 44.3 伦理框架
IEEE和EU指南等框架为道德AI建立标准。

## 45.1 AI监管简介
AI监管管理AI系统的开发和使用。

## 45.2 全球视角
不同地区对AI治理有不同的方法。

## 45.3 合规性和标准
遵守法规和标准确保负责任的AI实践。

## 46.1 商业中的AI简介
AI改变商业运营、客户体验和决策制定。

## 46.2 AI战略
制定AI战略使举措与业务目标保持一致。

## 46.3 实施挑战
挑战包括数据质量、人才以及与现有系统的集成。

## 47.1 教育中的AI简介
AI通过个性化、自动化和分析增强学习。

## 47.2 自适应学习系统
自适应系统根据个人学习者的需求定制内容。

## 47.3 AI导师和助手
AI导师提供个性化的支持和反馈。

## 48.1 医疗保健中的AI简介
AI改善医疗保健中的诊断、治疗和运营效率。

## 48.2 医学成像分析
AI分析医学图像以实现准确及时的诊断。

## 48.3 药物发现
AI通过预测分子相互作用加速药物发现。

## 49.1 金融中的AI简介
AI增强风险评估、欺诈检测和算法交易。

## 49.2 信用评分
AI模型提高信用评分的准确性和公平性。

## 49.3 算法交易
AI算法分析市场数据以做出交易决策。

## 50.1 制造业中的AI简介
AI优化生产、质量控制和供应链管理。

## 50.2 预测性维护
AI预测设备故障以最小化停机时间。

## 50.3 质量检查
AI自动化视觉检查以进行缺陷检测。

## 51.1 农业中的AI简介
AI通过精准农业和自动化提高农业效率。

## 51.2 作物监测
AI分析卫星和无人机图像以评估作物健康状况。

## 51.3 自动化机械
AI为自主拖拉机和收割机提供动力。

## 52.1 交通中的AI简介
AI改善交通系统的安全、效率和自主性。

## 52.2 自动驾驶汽车
AI实现自动驾驶汽车和卡车。

## 52.3 交通管理
AI优化交通流量并减少拥堵。

## 53.1 娱乐中的AI简介
AI创建个性化内容并增强用户体验。

## 53.2 内容推荐
AI根据偏好推荐电影、音乐和文章。

## 53.3 内容创作
AI生成艺术、音乐和写作。

## 54.1 零售中的AI简介
AI增强零售中的客户体验和运营效率。

## 54.2 需求预测
AI预测产品需求以进行库存管理。

## 54.3 个性化营销
AI向个人传递有针对性的营销信息。

## 55.1 能源中的AI简介
AI优化能源生产、分配和消耗。

## 55.2 智能电网管理
AI平衡电网中的供需。

## 55.3 能源效率
AI减少建筑物和工业中的能源消耗。

## 56.1 安全中的AI简介
AI通过威胁检测和响应增强网络安全。

## 56.2 异常检测
AI识别指示网络攻击的不寻常模式。

## 56.3 威胁情报
AI分析数据以预测和防止安全漏洞。

## 57.1 电信中的AI简介
AI改善网络管理、客户服务和欺诈检测。

## 57.2 网络优化
AI优化网络性能并减少停机时间。

## 57.3 客户体验
AI为聊天机器人和个性化服务提供支持。

## 58.1 政府中的AI简介
AI支持公共服务、政策制定和治理。

## 58.2 公共服务提供
AI自动化和改善政府服务。

## 58.3 政策分析
AI分析数据以提供基于证据的政策信息。

## 59.1 法律中的AI简介
AI协助法律研究、合同分析和案件预测。

## 59.2 法律研究
AI通过分析案例法和法规加速法律研究。

## 59.3 合同分析
AI从合同中提取洞察力以降低风险。

## 60.1 媒体中的AI简介
AI自动化内容创作、策展和分发。

## 60.2 内容策展
AI个性化新闻源和内容推荐。

## 60.3 自动化新闻业
AI从数据源生成新闻文章。

## 61.1 房地产中的AI简介
AI增强房地产估价、搜索和管理。

## 61.2 房地产估价
AI模型根据市场数据预测房地产价值。

## 61.3 虚拟游览
AI创建沉浸式的虚拟房地产游览。

## 62.1 旅游中的AI简介
AI个性化旅行规划并增强客户服务。

## 62.2 旅行推荐
AI根据偏好建议目的地和活动。

## 62.3 客户支持
AI为聊天机器人和个性化协助提供支持。

## 63.1 体育中的AI简介
AI改善表现分析、粉丝参与和运营。

## 63.2 表现分析
AI分析运动员的表现以优化训练。

## 63.3 粉丝参与
AI个性化粉丝体验和内容。

## 64.1 人力资源中的AI简介
AI简化招聘、人才管理和员工参与。

## 64.2 招聘自动化
AI筛选简历并将候选人与职位匹配。

## 64.3 员工分析
AI分析员工数据以提高保留率和生产力。

## 65.1 营销中的AI简介
AI增强活动优化、客户细分和内容创作。

## 65.2 活动优化
AI优化广告支出和定位以获得更好的投资回报率。

## 65.3 客户细分
AI识别客户细分以进行个性化营销。

## 66.1 客户服务中的AI简介
AI改善响应时间、解决率和客户满意度。

## 66.2 聊天机器人和虚拟助手
AI驱动的聊天机器人处理日常咨询和任务。

## 66.3 情感分析
AI分析客户反馈以识别问题和机会。

## 67.1 供应链管理中的AI简介
AI优化库存、物流和需求预测。

## 67.2 库存管理
AI预测需求并优化库存水平。

## 67.3 物流优化
AI规划运输路线并降低运输成本。

## 68.1 质量保证中的AI简介
AI自动化测试和缺陷检测。

## 68.2 自动化测试
AI生成并运行测试以识别缺陷。

## 68.3 缺陷预测
AI预测软件或产品中的潜在缺陷。

## 69.1 DevOps中的AI简介
AI增强持续集成、部署和监控。

## 69.2 持续集成
AI自动化代码集成和测试。

## 69.3 部署自动化
AI优化部署过程并减少停机时间。

## 70.1 数据管理中的AI简介
AI改善数据质量、集成和治理。

## 70.2 数据质量
AI识别和纠正数据质量问题。

## 70.3 数据集成
AI自动化来自多个来源的数据集成。

## 71.1 研究中的AI简介
AI加速发现、分析和假设生成。

## 71.2 文献综述
AI分析研究论文以识别趋势和空白。

## 71.3 实验设计
AI优化实验设计以获得更好的结果。

## 72.1 创意产业中的AI简介
AI生成艺术、音乐和文学，并协助创意过程。

## 72.2 生成式AI
AI创建原创内容，如图像、音乐和文本。

## 72.3 AI辅助设计
AI协助图形设计、建筑设计和产品设计。

## 73.1 环境科学中的AI简介
AI建模气候变化、监测生态系统并优化资源。

## 73.2 气候建模
AI提高气候预测的准确性。

## 73.3 生态系统监测
AI分析卫星数据以跟踪生物多样性和森林砍伐。

## 74.1 城市规划中的AI简介
AI支持城市规划、交通管理和公共安全。

## 74.2 智慧城市
AI集成物联网数据以实现高效的城市运营。

## 74.3 公共安全
AI预测犯罪模式并优化应急响应。

## 75.1 语言学中的AI简介
AI协助语言保护、翻译和计算语言学。

## 75.2 语言保护
AI帮助记录和复兴濒危语言。

## 75.3 机器翻译
AI实现跨语言的实时翻译。

## 76.1 天文学中的AI简介
AI分析天体数据，发现系外行星并建模宇宙现象。

## 76.2 数据分析
AI高效处理大型天文数据集。

## 76.3 系外行星发现
AI从光变曲线数据中识别系外行星。

## 77.1 材料科学中的AI简介
AI发现新材料并预测其特性。

## 77.2 材料发现
AI筛选具有所需特性的潜在材料。

## 77.3 特性预测
AI模型根据成分预测材料特性。

## 78.1 神经科学中的AI简介
AI建模大脑功能、诊断疾病并开发脑机接口。

## 78.2 大脑建模
AI模拟神经网络以理解认知。

## 78.3 脑机接口
AI实现大脑与外部设备之间的通信。

## 79.1 基因组学中的AI简介
AI分析遗传数据、识别突变并实现个性化医疗。

## 79.2 基因组分析
AI对基因组进行测序并识别变异。

## 79.3 个性化医疗
AI根据基因特征定制治疗。

## 80.1 机器人技术中的AI简介
AI增强机器人的感知、规划和控制。

## 80.2 机器人感知
AI使机器人能够理解其环境。

## 80.3 运动规划
AI规划高效且安全的机器人运动。

## 81.1 无人机中的AI简介
AI为自主导航、测绘和配送提供支持。

## 81.2 自主导航
AI使无人机能够在没有人工干预的情况下飞行。

## 81.3 航空测绘
AI处理无人机图像以进行3D测绘。

## 82.1 农业技术中的AI简介
AI改善作物监测、产量预测和农场管理。

## 82.2 作物监测
AI使用无人机和传感器监测作物健康状况。

## 82.3 产量预测
AI根据环境因素预测作物产量。

## 83.1 食品技术中的AI简介
AI优化食品生产、质量控制和供应链。

## 83.2 食品质量控制
AI检查食品的缺陷和安全性。

## 83.3 供应链优化
AI减少浪费并提高分销效率。

## 84.1 时尚中的AI简介
AI驱动趋势预测、个性化推荐和设计自动化。

## 84.2 趋势预测
AI分析社交媒体和销售数据以预测时尚趋势。

## 84.3 设计自动化
AI根据风格偏好生成服装设计。

## 85.1 音乐中的AI简介
AI创作音乐、推荐歌曲并增强制作。

## 85.2 音乐创作
AI以各种流派创作原创音乐。

## 85.3 音乐推荐
AI根据收听历史和心情推荐音乐。

## 86.1 电影中的AI简介
AI协助编剧、视觉特效和观众分析。

## 86.2 编剧
AI生成故事创意和对话。

## 86.3 视觉特效
AI高效地创建逼真的视觉特效。

## 87.1 游戏中的AI简介
AI为非玩家角色、程序内容生成和游戏测试提供支持。

## 87.2 非玩家角色
AI控制角色行为以实现身临其境的游戏体验。

## 87.3 程序内容生成
AI动态创建游戏关卡和内容。

## 88.1 体育分析中的AI简介
AI分析球员表现、预测结果并优化策略。

## 88.2 表现分析
AI跟踪和分析运动员指标。

## 88.3 策略优化
AI根据对手分析建议战术调整。

## 89.1 教育技术中的AI简介
AI个性化学习、自动化评分并支持教育工作者。

## 89.2 个性化学习
AI根据学生需求调整内容。

## 89.3 自动化评分
AI评分作业并提供反馈。

## 90.1 医疗技术中的AI简介
AI增强医疗设备、远程医疗和患者监测。

## 90.2 医疗设备
AI提高医疗设备的准确性和功能性。

## 90.3 远程医疗
AI实现远程诊断和治疗。

## 91.1 金融科技中的AI简介
AI优化交易、风险管理和客户服务。

## 91.2 算法交易
AI根据市场分析执行交易。

## 91.3 风险管理
AI评估和减轻财务风险。

## 92.1 法律科技中的AI简介
AI自动化合同审查、法律研究和合规性。

## 92.2 合同审查
AI从合同中提取关键条款和风险。

## 92.3 合规性监控
AI确保遵守法规。

## 93.1 房地产科技中的AI简介
AI预测房地产价值、优化列表并增强搜索。

## 93.2 房地产估价
AI模型准确评估房地产价值。

## 93.3 房地产搜索
AI将买家与合适的房地产匹配。

## 94.1 旅游科技中的AI简介
AI个性化旅行规划、优化定价并增强体验。

## 94.2 旅行规划
AI创建定制的行程。

## 94.3 动态定价
AI根据需求和竞争情况调整价格。

## 95.1 零售科技中的AI简介
AI优化库存、个性化购物并增强结账体验。

## 95.2 库存优化
AI预测需求并管理库存水平。

## 95.3 个性化购物
AI根据偏好推荐产品。

## 96.1 能源科技中的AI简介
AI优化能源生产、分配和消耗。

## 96.2 智能电网
AI平衡电网中的供需。

## 96.3 能源效率
AI减少建筑物和工业中的能源使用。

## 97.1 交通科技中的AI简介
AI为自动驾驶汽车、交通管理和物流提供支持。

## 97.2 自动驾驶汽车
AI实现自动驾驶汽车和卡车。

## 97.3 交通管理
AI优化交通流量并减少拥堵。

## 98.1 制造科技中的AI简介
AI优化生产、质量控制和供应链。

## 98.2 生产优化
AI提高制造效率。

## 98.3 质量控制
AI自动检查产品缺陷。

## 99.1 建筑业中的AI简介
AI增强项目规划、安全和资源管理。

## 99.2 项目规划
AI优化进度表和资源分配。

## 99.3 安全管理
AI预测和防止工作场所危险。

## 100.1 建筑学中的AI简介
AI协助设计生成、能源建模和城市规划。

## 100.2 设计生成
AI根据约束创建建筑设计。

## 100.3 能源建模
AI优化建筑能源效率。

## 101.1 土木工程中的AI简介
AI改善结构分析、施工管理和基础设施维护。

## 101.2 结构分析
AI模型预测结构性能和安全性。

## 101.3 基础设施维护
AI监测基础设施健康状况并安排维修。

## 102.1 机械工程中的AI简介
AI增强设计优化、预测性维护和制造。

## 102.2 设计优化
AI改进产品设计以提高性能和降低成本。

## 102.3 预测性维护
AI预测设备故障并安排维护。

## 103.1 电气工程中的AI简介
AI优化电路设计、电力系统和信号处理。

## 103.2 电路设计
AI自动化电子电路的设计。

## 103.3 电力系统
AI管理和优化配电网络。

## 104.1 化学工程中的AI简介
AI优化工艺设计、材料合成和质量控制。

## 104.2 工艺设计
AI设计高效的化学工艺。

## 104.3 材料合成
AI预测和优化材料合成路线。

## 105.1 航空航天工程中的AI简介
AI增强飞行控制、预测性维护和任务规划。

## 105.2 飞行控制
AI实现自主和自适应飞行系统。

## 105.3 任务规划
AI优化任务参数以提高效率和成功率。

## 106.1 生物医学工程中的AI简介
AI改善医疗设备设计、图像分析和个性化医疗。

## 106.2 医疗设备设计
AI优化植入物和假肢的设计。

## 106.3 图像分析
AI分析医学图像以进行诊断和治疗计划。

## 107.1 环境工程中的AI简介
AI优化污染控制、废物管理和资源回收。

## 107.2 污染控制
AI监测并减少环境污染。

## 107.3 废物管理
AI优化废物收集、回收和处置。

## 108.1 工业工程中的AI简介
AI优化运营、物流和质量控制。

## 108.2 运营优化
AI提高制造和服务运营的效率。

## 108.3 物流优化
AI规划运输路线并降低运输成本。

## 109.1 系统工程中的AI简介
AI增强系统设计、集成和性能优化。

## 109.2 系统设计
AI为可靠性和效率设计复杂系统。

## 109.3 性能优化
AI根据实时数据优化系统性能。

## 110.1 软件工程中的AI简介
AI自动化编码、测试和维护。

## 110.2 代码生成
AI根据规范生成代码。

## 110.3 自动化测试
AI创建并运行测试以确保软件质量。

## 111.1 网络工程中的AI简介
AI优化网络设计、管理和安全性。

## 111.2 网络设计
AI设计高效且有弹性的网络。

## 111.3 网络管理
AI监测和优化网络性能。

## 112.1 数据库工程中的AI简介
AI增强数据库设计、优化和管理。

## 112.2 数据库设计
AI为性能和可扩展性设计模式。

## 112.3 查询优化
AI优化数据库查询以提高速度和效率。

## 113.1 云计算中的AI简介
AI优化资源分配、安全性和成本管理。

## 113.2 资源分配
AI根据需求动态分配云资源。

## 113.3 安全性
AI检测和防止云安全威胁。

## 114.1 边缘计算中的AI简介
AI在边缘实现实时处理，减少延迟。

## 114.2 实时处理
AI在本地处理数据以获得即时洞察。

## 114.3 延迟减少
AI最小化数据传输延迟。

## 115.1 量子计算中的AI简介
AI探索量子算法和应用。

## 115.2 量子算法
AI为量子计算机制定算法。

## 115.3 应用
AI识别量子计算的用例。

## 116.1 区块链中的AI简介
AI增强区块链系统的安全性、效率和智能化。

## 116.2 智能合约
AI自动化和优化智能合约执行。

## 116.3 欺诈检测
AI识别区块链网络中的欺诈交易。

## 117.1 物联网（IoT）中的AI简介
AI在物联网网络中实现智能决策。

## 117.2 数据处理
AI处理物联网数据以获得洞察和采取行动。

## 117.3 设备管理
AI管理和优化物联网设备性能。

## 118.1 网络安全中的AI简介
AI检测威胁、响应攻击并加强防御。

## 118.2 威胁检测
AI识别潜在的安全漏洞。

## 118.3 事件响应
AI自动化对安全事件的响应。

## 119.1 数字营销中的AI简介
AI个性化内容、优化活动并分析表现。

## 119.2 内容个性化
AI根据个人用户偏好定制内容。

## 119.3 活动优化
AI通过数据分析最大化活动效果。

## 120.1 社交媒体中的AI简介
AI分析趋势、审核内容并增强参与度。

## 120.2 趋势分析
AI识别新兴主题和情绪。

## 120.3 内容审核
AI自动过滤不当内容。

## 121.1 电子商务中的AI简介
AI增强搜索、推荐和客户服务。

## 121.2 搜索优化
AI提高产品搜索的相关性和准确性。

## 121.3 推荐
AI根据用户行为建议产品。

## 122.1 物流中的AI简介
AI优化路线规划、仓储和配送。

## 122.2 路线优化
AI找到高效的配送路线。

## 122.3 仓库自动化
AI自动化仓库运营以提高效率。

## 123.1 采购中的AI简介
AI自动化采购、合同管理和支出分析。

## 123.2 采购自动化
AI识别和评估供应商。

## 123.3 支出分析
AI分析采购数据以降低成本。

## 124.1 人机交互中的AI简介
AI增强用户界面、个性化和可访问性。

## 124.2 用户界面设计
AI设计直观且自适应的界面。

## 124.3 可访问性
AI改善残疾用户的访问。

## 125.1 虚拟和增强现实中的AI简介
AI创建身临其境的体验和逼真的模拟。

## 125.2 身临其境的体验
AI生成逼真的虚拟环境。

## 125.3 模拟
AI模拟现实世界的场景以用于培训和规划。

## 126.1 机器人技术中的AI简介
AI实现自主导航、操作和交互。

## 126.2 自主导航
AI允许机器人独立移动。

## 126.3 操作
AI控制机械臂和夹持器执行任务。

## 127.1 无人机中的AI简介
AI为自主飞行、测绘和配送提供支持。

## 127.2 自主飞行
AI在没有人工控制的情况下导航无人机。

## 127.3 测绘
AI从无人机图像创建详细地图。

## 128.1 自动驾驶汽车中的AI简介
AI实现汽车、卡车和船舶的自动驾驶技术。

## 128.2 自动驾驶汽车
AI在复杂的交通环境中导航车辆。

## 128.3 自主船舶
AI引导船舶安全通过水道。

## 129.1 智慧城市中的AI简介
AI集成城市系统以提高效率和可持续性。

## 129.2 交通管理
AI优化交通流量并减少排放。

## 129.3 能源管理
AI平衡城市中的能源供需。

## 130.1 医疗保健服务中的AI简介
AI改善患者护理、运营效率和结果。

## 130.2 患者护理
AI协助诊断、治疗和监测。

## 130.3 运营效率
AI优化医院工作流程和资源使用。

## 131.1 药物发现中的AI简介
AI加速靶标识别、先导化合物优化和临床试验。

## 131.2 靶标识别
AI从生物数据中识别潜在药物靶标。

## 131.3 先导化合物优化
AI优化分子特性以提高药物功效。

## 132.1 临床试验中的AI简介
AI优化试验设计、患者招募和数据分析。

## 132.2 试验设计
AI设计高效且符合伦理的临床试验。

## 132.3 患者招募
AI将患者与合适的试验匹配。

## 133.1 医学成像中的AI简介
AI增强图像采集、分析和解释。

## 133.2 图像采集
AI提高医学成像的质量和速度。

## 133.3 图像分析
AI检测异常并协助诊断。

## 134.1 个性化医疗中的AI简介
AI根据个人患者数据定制治疗。

## 134.2 治疗优化
AI根据患者特征选择疗法。

## 134.3 结果预测
AI预测患者结果以指导护理。

## 135.1 基因组学中的AI简介
AI分析遗传数据以获得洞察和应用。

## 135.2 基因组分析
AI对基因组进行测序和解释。

## 135.3 基因检测
AI支持基因检测和咨询。

## 136.1 蛋白质组学中的AI简介
AI分析蛋白质结构和相互作用。

## 136.2 蛋白质结构预测
AI预测蛋白质的3D结构。

## 136.3 蛋白质相互作用
AI绘制蛋白质相互作用网络。

## 137.1 代谢组学中的AI简介
AI分析代谢谱以获得疾病洞察。

## 137.2 代谢物识别
AI从生物样本中识别代谢物。

## 137.3 疾病关联
AI将代谢模式与疾病联系起来。

## 138.1 流行病学中的AI简介
AI建模疾病传播、预测爆发并为干预提供信息。

## 138.2 疾病建模
AI模拟疾病传播动态。

## 138.3 爆发预测
AI使用监测数据预测疾病爆发。

## 139.1 公共卫生中的AI简介
AI支持健康监测、政策和干预规划。

## 139.2 健康监测
AI监测健康趋势和威胁。

## 139.3 政策规划
AI根据数据为公共卫生政策提供信息。

## 140.1 心理健康中的AI简介
AI支持心理健康的诊断、治疗和监测。

## 140.2 诊断支持
AI分析语音、文本和行为以进行心理健康评估。

## 140.3 治疗监测
AI跟踪患者进展并调整治疗。

## 141.1 物理治疗中的AI简介
AI协助康复规划和进展监测。

## 141.2 康复规划
AI设计个性化的治疗计划。

## 141.3 进展监测
AI跟踪患者康复情况并调整治疗方案。

## 142.1 老年护理中的AI简介
AI支持独立生活、健康监测和社交互动。

## 142.2 独立生活
AI协助日常活动和安全。

## 142.3 健康监测
AI跟踪生命体征并检测健康问题。

## 143.1 残疾支持中的AI简介
AI增强可访问性、沟通和移动性。

## 143.2 可访问性工具
AI提供日常生活和工作的工具。

## 143.3 沟通辅助工具
AI支持残疾人的沟通。

## 144.1 运动医学中的AI简介
AI预防受伤、优化训练并协助康复。

## 144.2 受伤预防
AI预测和预防运动损伤。

## 144.3 康复优化
AI监测康复情况并调整治疗计划。

## 145.1 健身中的AI简介
AI个性化锻炼、跟踪进展并激励用户。

## 145.2 个性化锻炼
AI创建量身定制的锻炼计划。

## 145.3 进展跟踪
AI监测健身指标和目标。

## 146.1 营养中的AI简介
AI提供饮食建议、膳食计划和跟踪。

## 146.2 饮食建议
AI建议个性化的营养计划。

## 146.3 膳食计划
AI设计均衡且方便的膳食。

## 147.1 睡眠分析中的AI简介
AI分析睡眠模式、识别障碍并建议改善措施。

## 147.2 睡眠模式分析
AI跟踪和解释睡眠数据。

## 147.3 障碍识别
AI检测睡眠障碍，如睡眠呼吸暂停。

## 148.1 压力管理中的AI简介
AI监测压力水平、提供应对策略并支持健康。

## 148.2 压力监测
AI测量生理和行为压力指标。

## 148.3 应对策略
AI建议个性化的减压技巧。

## 149.1 慢性病管理中的AI简介
AI支持慢性疾病的监测、治疗和生活方式管理。

## 149.2 疾病监测
AI跟踪疾病进展和症状。

## 149.3 生活方式管理
AI促进健康行为以管理慢性疾病。

## 150.1 预防医学中的AI简介
AI识别风险因素、预测疾病并建议预防措施。

## 150.2 风险因素识别
AI分析数据以识别健康风险。

## 150.3 疾病预测
AI预测患疾病的可能性。

## 151.1 远程医疗中的AI简介
AI增强远程咨询、诊断和监测。

## 151.2 远程咨询
AI支持虚拟医患互动。

## 151.3 远程监测
AI在家中跟踪患者健康状况。

## 152.1 电子健康记录中的AI简介
AI提取洞察、自动化编码并改善互操作性。

## 152.2 洞察提取
AI分析EHR数据以获得临床和运营洞察。

## 152.3 编码自动化
AI自动化医疗编码用于计费和记录。

## 153.1 医疗机器人中的AI简介
AI实现手术机器人、康复机器人和服务机器人。

## 153.2 手术机器人
AI增强手术的精确性和自动化。

## 153.3 康复机器人
AI协助物理治疗和康复。

## 154.1 牙科技术中的AI简介
AI改善诊断、治疗计划和修复学。

## 154.2 诊断
AI分析牙科图像以进行早期检测。

## 154.3 修复学
AI设计和制造定制的牙科修复体。

## 155.1 眼科学中的AI简介
AI检测眼部疾病、规划治疗并协助手术。

## 155.2 疾病检测
AI分析视网膜图像以检测糖尿病视网膜病变等疾病。

## 155.3 治疗规划
AI根据患者数据建议最佳治疗方法。

## 156.1 皮肤科中的AI简介
AI诊断皮肤病、推荐治疗并监测进展。

## 156.2 疾病诊断
AI分析皮肤图像以进行准确诊断。

## 156.3 治疗建议
AI建议个性化的护肤治疗方法。

## 157.1 放射学中的AI简介
AI解释医学图像、协助报告并预测结果。

## 157.2 图像解释
AI检测X光、CT扫描和MRI中的异常。

## 157.3 报告协助
AI生成初步放射学报告。

## 158.1 病理学中的AI简介
AI分析组织样本、检测疾病并协助诊断。

## 158.2 组织分析
AI检查组织学切片以寻找模式。

## 158.3 疾病检测
AI识别癌性和其他病理变化。

## 159.1 心脏病学中的AI简介
AI监测心脏健康、检测心律失常并指导治疗。

## 159.2 心脏健康监测
AI分析心电图数据以检测心脏疾病。

## 159.3 心律失常检测
AI识别异常心跳节律。

## 160.1 神经病学中的AI简介
AI诊断神经系统疾病、监测脑活动并支持治疗。

## 160.2 疾病诊断
AI分析脑部扫描以检测阿尔茨海默病等疾病。

## 160.3 脑活动监测
AI解释EEG和fMRI数据。

## 161.1 肿瘤学中的AI简介
AI检测肿瘤、规划治疗并预测结果。

## 161.2 肿瘤检测
AI在医学图像中识别癌性生长物。

## 161.3 治疗规划
AI建议个性化的癌症治疗方法。

## 162.1 儿科学中的AI简介
AI支持儿童健康监测、发育评估和疾病预防。

## 162.2 健康监测
AI跟踪儿科生命体征和生长发育。

## 162.3 发育评估
AI评估儿童发育里程碑。

## 163.1 产科学中的AI简介
AI监测妊娠、检测并发症并支持分娩。

## 163.2 妊娠监测
AI跟踪胎儿发育和母体健康。

## 163.3 并发症检测
AI识别妊娠中的高风险状况。

## 164.1 老年医学中的AI简介
AI支持老年护理、疾病管理和行动辅助。

## 164.2 疾病管理
AI帮助管理老年人的慢性疾病。

## 164.3 行动辅助
AI为行动辅助设备提供支持。

## 165.1 牙科学中的AI简介
AI改善诊断、正畸治疗和患者管理。

## 165.2 诊断
AI分析牙科图像以检测蛀牙和牙龈疾病。

## 165.3 正畸治疗
AI规划正畸治疗和矫治器。

## 166.1 药剂学中的AI简介
AI优化药物配发、库存管理和患者咨询。

## 166.2 药物配发
AI自动化药房操作以提高准确性。

## 166.3 库存管理
AI管理药品库存以防止短缺。

## 167.1 护理学中的AI简介
AI协助患者监测、记录和护理计划。

## 167.2 患者监测
AI跟踪患者状态并提醒护士。

## 167.3 记录
AI自动化护理记录以提高效率。

## 168.1 医院管理中的AI简介
AI优化排班、资源分配和患者流程。

## 168.2 员工排班
AI创建高效的护士和医生排班表。

## 168.3 患者流程
AI管理患者入院和出院。

## 169.1 医学教育中的AI简介
AI个性化学习、模拟病例并评估表现。

## 169.2 个性化学习
AI根据个人学习者调整医学教育。

## 169.3 病例模拟
AI创建逼真的医疗场景以用于培训。

## 170.1 公共安全中的AI简介
AI增强监控、应急响应和犯罪预防。

## 170.2 监控
AI分析视频源以检测安全威胁。

## 170.3 应急响应
AI在危机期间协调资源。

## 171.1 灾害管理中的AI简介
AI预测灾害、协调响应并协助恢复。

## 171.2 灾害预测
AI使用传感器数据预测自然灾害。

## 171.3 响应协调
AI在灾害期间优化资源部署。

## 172.1 环境监测中的AI简介
AI跟踪污染、监测生态系统并预测变化。

## 172.2 污染跟踪
AI分析空气和水质数据。

## 172.3 生态系统监测
AI评估生物多样性和栖息地健康状况。

## 173.1 气候科学中的AI简介
AI建模气候系统、预测变化并为政策提供信息。

## 173.2 气候建模
AI提高气候预测的准确性。

## 173.3 政策支持
AI为气候政策提供数据驱动的洞察。

## 174.1 农业中的AI简介
AI优化耕作实践、监测作物并管理资源。

## 174.2 作物监测
AI使用无人机和传感器监测田间健康状况。

## 174.3 资源管理
AI优化水和肥料的使用。

## 175.1 食品安全中的AI简介
AI检测污染物、监测供应链并确保质量。

## 175.2 污染物检测
AI识别食品中的病原体和毒素。

## 175.3 供应链监测
AI跟踪从农场到餐桌的食品安全。

## 176.1 林业中的AI简介
AI监测森林健康、预测野火并管理资源。

## 176.2 森林健康监测
AI分析卫星图像以检测疾病和害虫。

## 176.3 野火预测
AI使用天气和植被数据预测野火风险。

## 177.1 渔业中的AI简介
AI监测鱼类种群、优化捕捞实践并确保可持续性。

## 177.2 种群监测
AI从声纳数据中估算鱼类资源。

## 177.3 可持续实践
AI建议捕捞配额以防止过度捕捞。

## 178.1 采矿中的AI简介
AI改善安全、勘探和资源开采。

## 178.2 安全监测
AI检测矿井中的危险条件。

## 178.3 资源勘探
AI使用地质数据识别矿床。

## 179.1 石油和天然气中的AI简介
AI优化勘探、生产和炼油。

## 179.2 勘探
AI分析地震数据以寻找石油储量。

## 179.3 生产优化
AI提高开采效率并降低成本。

## 180.1 可再生能源中的AI简介
AI优化能源生产、储存和分配。

## 180.2 能源生产
AI提高太阳能和风能发电场的效率。

## 180.3 能源储存
AI管理电池储存以维持电网稳定性。

## 181.1 公用事业中的AI简介
AI增强电网管理、预测性维护和客户服务。

## 181.2 电网管理
AI平衡电网中的供需。

## 181.3 预测性维护
AI防止公用事业网络中的设备故障。

## 182.1 交通基础设施中的AI简介
AI优化维护、交通流量和安全性。

## 182.2 维护规划
AI预测基础设施退化。

## 182.3 交通优化
AI减少拥堵并改善交通流量。

## 183.1 智能家居中的AI简介
AI自动化家庭功能、增强安全性并节省能源。

## 183.2 家庭自动化
AI控制照明、气候和电器。

## 183.3 节能
AI优化能源使用以提高效率。

## 184.1 可穿戴技术中的AI简介
AI分析健康数据、提供洞察并增强健身。

## 184.2 健康分析
AI解释来自可穿戴传感器的数据。

## 184.3 健身增强
AI个性化锻炼建议。

## 185.1 消费电子中的AI简介
AI改善用户体验、个性化和设备集成。

## 185.2 用户体验
AI使设备直观且响应迅速。

## 185.3 设备集成
AI连接设备以实现无缝操作。

## 186.1 电信中的AI简介
AI优化网络、增强客户服务并检测欺诈。

## 186.2 网络优化
AI管理网络流量和性能。

## 186.3 客户服务
AI为聊天机器人和支持系统提供支持。

## 187.1 媒体和娱乐中的AI简介
AI创建内容、个性化体验并分析趋势。

## 187.2 内容创作
AI生成文章、音乐和视频。

## 187.3 体验个性化
AI根据个人偏好定制内容。

## 188.1 出版中的AI简介
AI自动化编辑、设计和分发。

## 188.2 编辑自动化
AI协助校对和内容优化。

## 188.3 分发优化
AI预测需求并优化印刷量。

## 189.1 教育中的AI简介
AI个性化学习、自动化评分并支持教育工作者。

## 189.2 个性化学习
AI根据学生需求调整内容。

## 189.3 评分自动化
AI评分作业并提供反馈。

## 190.1 培训和开发中的AI简介
AI创建自适应培训计划并评估进展。

## 190.2 自适应培训
AI根据学习者表现调整培训。

## 190.3 进展评估
AI跟踪技能发展和知识保留。

## 191.1 人力资源中的AI简介
AI自动化招聘、管理人才并分析参与度。

## 191.2 招聘自动化
AI筛选候选人并预测工作匹配度。

## 191.3 人才管理
AI识别高潜力员工并规划职业道路。

## 192.1 客户关系管理中的AI简介
AI增强客户洞察、个性化和支持。

## 192.2 客户洞察
AI分析客户数据以了解行为模式。

## 192.3 个性化
AI根据客户历史定制互动。

## 193.1 营销中的AI简介
AI优化活动、分析表现并个性化内容。

## 193.2 活动优化
AI改善目标定位和消息传递。

## 193.3 表现分析
AI衡量活动效果和投资回报率。

## 194.1 销售中的AI简介
AI预测销售、自动化外展并优化定价。

## 194.2 销售预测
AI预测收入和需求。

## 194.3 外展自动化
AI个性化销售沟通。

## 195.1 金融中的AI简介
AI检测欺诈、管理风险并自动化交易。

## 195.2 欺诈检测
AI识别可疑交易。

## 195.3 风险管理
AI评估信用和市场风险。

## 196.1 银行业中的AI简介
AI增强客户服务、欺诈检测和贷款处理。

## 196.2 客户服务
AI为银行提供虚拟助手。

## 196.3 贷款处理
AI自动化信用评分和批准。

## 197.1 保险业中的AI简介
AI自动化核保、理赔处理和欺诈检测。

## 197.2 核保自动化
AI评估风险以进行保单定价。

## 197.3 理赔处理
AI自动化理赔评估和结算。

## 198.1 法律服务中的AI简介
AI自动化文档审查、法律研究和案件预测。

## 198.2 文档审查
AI从法律文件中提取关键信息。

## 198.3 法律研究
AI分析案例法以寻找相关先例。

## 199.1 咨询中的AI简介
AI增强数据分析、战略制定和客户管理。

## 199.2 数据分析
AI处理大型数据集以获得客户洞察。

## 199.3 战略制定
AI支持基于证据的战略制定。

## 200.1 项目管理中的AI简介
AI优化排班、资源分配和风险管理。

## 200.2 排班优化
AI创建高效的项目时间表。

## 200.3 风险管理
AI识别和减轻项目风险。

## 201.1 质量管理中的AI简介
AI自动化检查、检测缺陷并改进流程。

## 201.2 检查自动化
AI检查产品质量。

## 201.3 流程改进
AI识别低效率并建议优化措施。

## 202.1 供应链管理中的AI简介
AI优化采购、物流和库存。

## 202.2 采购优化
AI自动化采购和合同管理。

## 202.3 物流优化
AI规划运输路线并降低成本。

## 203.1 制造业中的AI简介
AI优化生产、质量控制和维护。

## 203.2 生产优化
AI提高制造效率。

## 203.3 质量控制
AI检查产品缺陷。

## 204.1 建筑业中的AI简介
AI增强项目规划、安全和资源管理。

## 204.2 项目规划
AI优化进度表和预算。

## 204.3 安全管理
AI监测现场条件以防止事故发生。

## 205.1 建筑学中的AI简介
AI协助设计生成、能源建模和可视化。

## 205.2 设计生成
AI根据约束创建建筑设计。

## 205.3 能源建模
AI优化建筑能源性能。

## 206.1 房地产中的AI简介
AI预测房地产价值、优化列表并增强搜索。

## 206.2 房地产估价
AI模型准确评估房地产价值。

## 206.3 列表优化
AI建议定价和营销策略。

## 207.1 旅游和酒店业中的AI简介
AI个性化体验、优化运营并增强服务。

## 207.2 体验个性化
AI定制旅行套餐和推荐。

## 207.3 运营优化
AI管理预订和资源分配。

## 208.1 零售业中的AI简介
AI增强库存管理、客户体验和定价。

## 208.2 库存管理
AI预测需求并优化库存水平。

## 208.3 客户体验
AI个性化购物和推荐。

## 209.1 电子商务中的AI简介
AI改善搜索、推荐和结账体验。

## 209.2 搜索优化
AI增强产品搜索的相关性。

## 209.3 结账优化
AI简化支付并减少购物车放弃率。

## 210.1 物流中的AI简介
AI优化路线规划、仓储和配送。

## 210.2 路线优化
AI找到高效的配送路线。

## 210.3 仓库管理
AI自动化库存和订单履行。

## 211.1 采购中的AI简介
AI自动化采购、合同管理和支出分析。

## 211.2 采购自动化
AI识别和评估供应商。

## 211.3 支出分析
AI分析采购数据以降低成本。

## 212.1 客户服务中的AI简介
AI增强支持、个性化和问题解决。

## 212.2 支持增强
AI为聊天机器人和虚拟助手提供支持。

## 212.3 问题解决优化
AI路由咨询并建议解决方案。

## 213.1 技术支持中的AI简介
AI自动化故障排除、文档和升级。

## 213.2 故障排除自动化
AI根据用户报告诊断技术问题。

## 213.3 文档
AI生成支持文章和常见问题解答。

## 214.1 现场服务中的AI简介
AI优化排班、调度和维护。

## 214.2 排班优化
AI创建高效的现场技术人员排班表。

## 214.3 维护规划
AI预测设备需求并安排服务呼叫。

## 215.1 车队管理中的AI简介
AI优化路线规划、维护和燃油效率。

## 215.2 路线优化
AI规划高效的车辆路线。

## 215.3 维护管理
AI安排车辆维护以防止故障。

## 216.1 资产管理中的AI简介
AI跟踪、维护和优化实物资产。

## 216.2 资产跟踪
AI监测资产位置和状况。

## 216.3 维护优化
AI预测维护需求并减少停机时间。

## 217.1 设施管理中的AI简介
AI优化建筑运营、能源使用和安全性。

## 217.2 建筑运营
AI自动化暖通空调、照明和安全系统。

## 217.3 能源管理
AI减少能源消耗和成本。

## 218.1 活动管理中的AI简介
AI优化规划、票务和参与者体验。

## 218.2 活动规划
AI协助排班和资源分配。

## 218.3 参与者体验
AI个性化活动内容和社交。

## 219.1 票务中的AI简介
AI优化定价、销售和欺诈检测。

## 219.2 定价优化
AI根据需求设置动态价格。

## 219.3 欺诈检测
AI识别假票和机器人。

## 220.1 体育管理中的AI简介
AI增强表现分析、粉丝参与和运营。

## 220.2 表现分析
AI跟踪运动员指标并建议改进。

## 220.3 粉丝参与
AI为粉丝个性化内容和体验。

## 221.1 健身管理中的AI简介
AI个性化训练、跟踪进展并优化设施。

## 221.2 训练个性化
AI创建量身定制的锻炼计划。

## 221.3 设施优化
AI管理设备和空间使用。

## 222.1 健康计划中的AI简介
AI个性化健康计划、跟踪依从性并提供洞察。

## 222.2 健康计划个性化
AI根据个人需求设计健康计划。

## 222.3 依从性跟踪
AI监测参与度并建议调整。

## 223.1 保险服务中的AI简介
AI自动化核保、理赔和客户服务。

## 223.2 核保自动化
AI评估风险以进行保单定价。

## 223.3 理赔自动化
AI快速准确地处理理赔。

## 224.1 银行服务中的AI简介
AI增强欺诈检测、客户服务和贷款处理。

## 224.2 欺诈检测
AI识别交易中的可疑活动。

## 224.3 贷款处理
AI自动化信用评估和批准。

## 225.1 财务咨询中的AI简介
AI提供投资建议、风险评估和投资组合管理。

## 225.2 投资建议
AI根据目标和风险承受能力推荐投资。

## 225.3 投资组合管理
AI优化资产配置和再平衡。

## 226.1 法律咨询中的AI简介
AI协助合同分析、合规性和案件预测。

## 226.2 合同分析
AI从合同中提取关键条款和风险。

## 226.3 合规性监控
AI确保遵守法规。

## 227.1 管理咨询中的AI简介
AI增强数据分析、战略制定和实施支持。

## 227.2 数据分析
AI处理大型数据集以获得客户洞察。

## 227.3 战略制定
AI支持基于证据的战略制定。

## 228.1 IT咨询中的AI简介
AI优化系统设计、实施和维护。

## 228.2 系统设计
AI设计高效且可扩展的IT系统。

## 228.3 实施支持
AI协助部署和集成新技术。

## 229.1 环境咨询中的AI简介
AI评估环境影响、监测合规性并建议改进。

## 229.2 影响评估
AI模拟项目的环境影响。

## 229.3 合规性监控
AI确保遵守环境法规。

## 230.1 能源咨询中的AI简介
AI优化能源使用、推荐技术并评估可持续性。

## 230.2 能源优化
AI减少能源消耗和成本。

## 230.3 技术推荐
AI建议可再生能源解决方案。

## 231.1 建筑咨询中的AI简介
AI优化项目规划、成本估算和风险管理。

## 231.2 项目规划
AI创建高效的施工进度表。

## 231.3 成本估算
AI准确预测项目成本。

## 232.1 房地产咨询中的AI简介
AI就投资、估价和市场趋势提供建议。

## 232.2 投资建议
AI根据市场数据推荐房地产投资。

## 232.3 市场趋势分析
AI预测房地产市场走势。

## 233.1 旅游咨询中的AI简介
AI规划旅行、优化预订并提供本地洞察。

## 233.2 旅行规划
AI创建个性化的行程。

## 233.3 预订优化
AI找到最优惠的交易和选择。

## 234.1 酒店咨询中的AI简介
AI增强客户体验、优化运营并改善营销。

## 234.2 客户体验增强
AI个性化服务和推荐。

## 234.3 运营优化
AI管理预订和资源。

## 235.1 零售咨询中的AI简介
AI优化库存、定价和客户体验。

## 235.2 库存优化
AI预测需求并管理库存。

## 235.3 定价策略
AI设置有竞争力和盈利的价格。

## 236.1 电子商务咨询中的AI简介
AI改善网站性能、推荐和转化率。

## 236.2 网站性能优化
AI提高网站速度和可靠性。

## 236.3 转化率优化
AI通过个性化体验增加销售额。

## 237.1 物流咨询中的AI简介
AI优化供应链、路线规划和仓储。

## 237.2 供应链优化
AI提高效率并降低成本。

## 237.3 路线规划和仓储
AI规划高效的运输和储存。

## 238.1 采购咨询中的AI简介
AI自动化采购、合同管理和支出分析。

## 238.2 采购自动化
AI识别和评估供应商。

## 238.3 支出分析
AI分析采购数据以降低成本。

## 239.1 客户服务咨询中的AI简介
AI增强支持、个性化和问题解决。

## 239.2 支持增强
AI为聊天机器人和虚拟助手提供支持。

## 239.3 问题解决优化
AI路由咨询并建议解决方案。

## 240.1 技术支持咨询中的AI简介
AI自动化故障排除、文档和升级。

## 240.2 故障排除自动化
AI根据用户报告诊断技术问题。

## 240.3 文档
AI生成支持文章和常见问题解答。

## 241.1 现场服务咨询中的AI简介
AI优化排班、调度和维护。

## 241.2 排班优化
AI创建高效的现场技术人员排班表。

## 241.3 维护规划
AI预测设备需求并安排服务呼叫。

## 242.1 车队管理咨询中的AI简介
AI优化路线规划、维护和燃油效率。

## 242.2 路线优化
AI规划高效的车辆路线。

## 242.3 维护管理
AI安排车辆维护以防止故障。

## 243.1 资产管理咨询中的AI简介
AI跟踪、维护和优化实物资产。

## 243.2 资产跟踪
AI监测资产位置和状况。

## 243.3 维护优化
AI预测维护需求并减少停机时间。

## 244.1 设施管理咨询中的AI简介
AI优化建筑运营、能源使用和安全性。

## 244.2 建筑运营
AI自动化暖通空调、照明和安全系统。

## 244.3 能源管理
AI减少能源消耗和成本。

## 245.1 活动管理咨询中的AI简介
AI优化规划、票务和参与者体验。

## 245.2 活动规划
AI协助排班和资源分配。

## 245.3 参与者体验
AI个性化活动内容和社交。

## 246.1 票务咨询中的AI简介
AI优化定价、销售和欺诈检测。

## 246.2 定价优化
AI根据需求设置动态价格。

## 246.3 欺诈检测
AI识别假票和机器人。

## 247.1 体育管理咨询中的AI简介
AI增强表现分析、粉丝参与和运营。

## 247.2 表现分析
AI跟踪运动员指标并建议改进。

## 247.3 粉丝参与
AI为粉丝个性化内容和体验。

## 248.1 健身管理咨询中的AI简介
AI个性化训练、跟踪进展并优化设施。

## 248.2 训练个性化
AI创建量身定制的锻炼计划。

## 248.3 设施优化
AI管理设备和空间使用。

## 249.1 健康计划咨询中的AI简介
AI个性化健康计划、跟踪依从性并提供洞察。

## 249.2 健康计划个性化
AI根据个人需求设计健康计划。

## 249.3 依从性跟踪
AI监测参与度并建议调整。

## 250.1 保险服务咨询中的AI简介
AI自动化核保、理赔和客户服务。

## 250.2 核保自动化
AI评估风险以进行保单定价。

## 250.3 理赔自动化
AI快速准确地处理理赔。

## 251.1 银行服务咨询中的AI简介
AI增强欺诈检测、客户服务和贷款处理。

## 251.2 欺诈检测
AI识别交易中的可疑活动。

## 251.3 贷款处理
AI自动化信用评估和批准。

## 252.1 财务咨询咨询中的AI简介
AI提供投资建议、风险评估和投资组合管理。

## 252.2 投资建议
AI根据目标和风险承受能力推荐投资。

## 252.3 投资组合管理
AI优化资产配置和再平衡。

## 253.1 法律咨询咨询中的AI简介
AI协助合同分析、合规性和案件预测。

## 253.2 合同分析
AI从合同中提取关键条款和风险。

## 253.3 合规性监控
AI确保遵守法规。

## 254.1 管理咨询咨询中的AI简介
AI增强数据分析、战略制定和实施支持。

## 254.2 数据分析
AI处理大型数据集以获得客户洞察。

## 254.3 战略制定
AI支持基于证据的战略制定。

## 255.1 IT咨询咨询中的AI简介
AI优化系统设计、实施和维护。

## 255.2 系统设计
AI设计高效且可扩展的IT系统。

## 255.3 实施支持
AI协助部署和集成新技术。

## 256.1 环境咨询咨询中的AI简介
AI评估环境影响、监测合规性并建议改进。

## 256.2 影响评估
AI模拟项目的环境影响。

## 256.3 合规性监控
AI确保遵守环境法规。

## 257.1 能源咨询咨询中的AI简介
AI优化能源使用、推荐技术并评估可持续性。

## 257.2 能源优化
AI减少能源消耗和成本。

## 257.3 技术推荐
AI建议可再生能源解决方案。

## 258.1 建筑咨询咨询中的AI简介
AI优化项目规划、成本估算和风险管理。

## 258.2 项目规划
AI创建高效的施工进度表。

## 258.3 成本估算
AI准确预测项目成本。

## 259.1 房地产咨询咨询中的AI简介
AI就投资、估价和市场趋势提供建议。

## 259.2 投资建议
AI根据市场数据推荐房地产投资。

## 259.3 市场趋势分析
AI预测房地产市场走势。

## 260.1 旅游咨询咨询中的AI简介
AI规划旅行、优化预订并提供本地洞察。

## 260.2 旅行规划
AI创建个性化的行程。

## 260.3 预订优化
AI找到最优惠的交易和选择。

## 261.1 酒店咨询咨询中的AI简介
AI增强客户体验、优化运营并改善营销。

## 261.2 客户体验增强
AI个性化服务和推荐。

## 261.3 运营优化
AI管理预订和资源。

## 262.1 零售咨询咨询中的AI简介
AI优化库存、定价和客户体验。

## 262.2 库存优化
AI预测需求并管理库存。

## 262.3 定价策略
AI设置有竞争力和盈利的价格。

## 263.1 电子商务咨询咨询中的AI简介
AI改善网站性能、推荐和转化率。

## 263.2 网站性能优化
AI提高网站速度和可靠性。

## 263.3 转化率优化
AI通过个性化体验增加销售额。

## 264.1 物流咨询咨询中的AI简介
AI优化供应链、路线规划和仓储。

## 264.2 供应链优化
AI提高效率并降低成本。

## 264.3 路线规划和仓储
AI规划高效的运输和储存。

## 265.1 采购咨询咨询中的AI简介
AI自动化采购、合同管理和支出分析。

## 265.2 采购自动化
AI识别和评估供应商。

## 265.3 支出分析
AI分析采购数据以降低成本。

## 266.1 客户服务咨询咨询中的AI简介
AI增强支持、个性化和问题解决。

## 266.2 支持增强
AI为聊天机器人和虚拟助手提供支持。

## 266.3 问题解决优化
AI路由咨询并建议解决方案。

## 267.1 技术支持咨询咨询中的AI简介
AI自动化故障排除、文档和升级。

## 267.2 故障排除自动化
AI根据用户报告诊断技术问题。

## 267.3 文档
AI生成支持文章和常见问题解答。

## 268.1 现场服务咨询咨询中的AI简介
AI优化排班、调度和维护。

## 268.2 排班优化
AI创建高效的现场技术人员排班表。

## 268.3 维护规划
AI预测设备需求并安排服务呼叫。

## 269.1 车队管理咨询咨询中的AI简介
AI优化路线规划、维护和燃油效率。

## 269.2 路线优化
AI规划高效的车辆路线。

## 269.3 维护管理
AI安排车辆维护以防止故障。

## 270.1 资产管理咨询咨询中的AI简介
AI跟踪、维护和优化实物资产。

## 270.2 资产跟踪
AI监测资产位置和状况。

## 270.3 维护优化
AI预测维护需求并减少停机时间。

## 271.1 设施管理咨询咨询中的AI简介
AI优化建筑运营、能源使用和安全性。

## 271.2 建筑运营
AI自动化暖通空调、照明和安全系统。

## 271.3 能源管理
AI减少能源消耗和成本。

## 272.1 活动管理咨询咨询中的AI简介
AI优化规划、票务和参与者体验。

## 272.2 活动规划
AI协助排班和资源分配。

## 272.3 参与者体验
AI个性化活动内容和社交。

## 273.1 票务咨询咨询中的AI简介
AI优化定价、销售和欺诈检测。

## 273.2 定价优化
AI根据需求设置动态价格。

## 273.3 欺诈检测
AI识别假票和机器人。

## 274.1 体育管理咨询咨询中的AI简介
AI增强表现分析、粉丝参与和运营。

## 274.2 表现分析
AI跟踪运动员指标并建议改进。

## 274.3 粉丝参与
AI为粉丝个性化内容和体验。

## 275.1 健身管理咨询咨询中的AI简介
AI个性化训练、跟踪进展并优化设施。

## 275.2 训练个性化
AI创建量身定制的锻炼计划。

## 275.3 设施优化
AI管理设备和空间使用。

## 276.1 健康计划咨询咨询中的AI简介
AI个性化健康计划、跟踪依从性并提供洞察。

## 276.2 健康计划个性化
AI根据个人需求设计健康计划。

## 276.3 依从性跟踪
AI监测参与度并建议调整。

## 277.1 保险服务咨询咨询中的AI简介
AI自动化核保、理赔和客户服务。

## 277.2 核保自动化
AI评估风险以进行保单定价。

## 277.3 理赔自动化
AI快速准确地处理理赔。

## 278.1 银行服务咨询咨询中的AI简介
AI增强欺诈检测、客户服务和贷款处理。

## 278.2 欺诈检测
AI识别交易中的可疑活动。

## 278.3 贷款处理
AI自动化信用评估和批准。

## 279.1 财务咨询咨询咨询中的AI简介
AI提供投资建议、风险评估和投资组合管理。

## 279.2 投资建议
AI根据目标和风险承受能力推荐投资。

## 279.3 投资组合管理
AI优化资产配置和再平衡。

## 280.1 法律咨询咨询咨询中的AI简介
AI协助合同分析、合规性和案件预测。

## 280.2 合同分析
AI从合同中提取关键条款和风险。

## 280.3 合规性监控
AI确保遵守法规。

## 281.1 管理咨询咨询咨询中的AI简介
AI增强数据分析、战略制定和实施支持。

## 281.2 数据分析
AI处理大型数据集以获得客户洞察。

## 281.3 战略制定
AI支持基于证据的战略制定。

## 282.1 IT咨询咨询咨询中的AI简介
AI优化系统设计、实施和维护。

## 282.2 系统设计
AI设计高效且可扩展的IT系统。

## 282.3 实施支持
AI协助部署和集成新技术。

## 283.1 环境咨询咨询咨询中的AI简介
AI评估环境影响、监测合规性并建议改进。

## 283.2 影响评估
AI模拟项目的环境影响。

## 283.3 合规性监控
AI确保遵守环境法规。

## 284.1 能源咨询咨询咨询中的AI简介
AI优化能源使用、推荐技术并评估可持续性。

## 284.2 能源优化
AI减少能源消耗和成本。

## 284.3 技术推荐
AI建议可再生能源解决方案。

## 285.1 建筑咨询咨询咨询中的AI简介
AI优化项目规划、成本估算和风险管理。

## 285.2 项目规划
AI创建高效的施工进度表。

## 285.3 成本估算
AI准确预测项目成本。

## 286.1 房地产咨询咨询咨询中的AI简介
AI就投资、估价和市场趋势提供建议。

## 286.2 投资建议
AI根据市场数据推荐房地产投资。

## 286.3 市场趋势分析
AI预测房地产市场走势。

## 287.1 旅游咨询咨询咨询中的AI简介
AI规划旅行、优化预订并提供本地洞察。

## 287.2 旅行规划
AI创建个性化的行程。

## 287.3 预订优化
AI找到最优惠的交易和选择。

## 288.1 酒店咨询咨询咨询中的AI简介
AI增强客户体验、优化运营并改善营销。

## 288.2 客户体验增强
AI个性化服务和推荐。

## 288.3 运营优化
AI管理预订和资源。

## 289.1 零售咨询咨询咨询中的AI简介
AI优化库存、定价和客户体验。

## 289.2 库存优化
AI预测需求并管理库存。

## 289.3 定价策略
AI设置有竞争力和盈利的价格。

## 290.1 电子商务咨询咨询咨询中的AI简介
AI改善网站性能、推荐和转化率。

## 290.2 网站性能优化
AI提高网站速度和可靠性。

## 290.3 转化率优化
AI通过个性化体验增加销售额。

## 291.1 物流咨询咨询咨询中的AI简介
AI优化供应链、路线规划和仓储。

## 291.2 供应链优化
AI提高效率并降低成本。

## 291.3 路线规划和仓储
AI规划高效的运输和储存。

## 292.1 采购咨询咨询咨询中的AI简介
AI自动化采购、合同管理和支出分析。

## 292.2 采购自动化
AI识别和评估供应商。

## 292.3 支出分析
AI分析采购数据以降低成本。

## 293.1 客户服务咨询咨询咨询中的AI简介
AI增强支持、个性化和问题解决。

## 293.2 支持增强
AI为聊天机器人和虚拟助手提供支持。

## 293.3 问题解决优化
AI路由咨询并建议解决方案。

## 294.1 技术支持咨询咨询咨询中的AI简介
AI自动化故障排除、文档和升级。

## 294.2 故障排除自动化
AI根据用户报告诊断技术问题。

## 294.3 文档
AI生成支持文章和常见问题解答。

## 295.1 现场服务咨询咨询咨询中的AI简介
AI优化排班、调度和维护。

## 295.2 排班优化
AI创建高效的现场技术人员排班表。

## 295.3 维护规划
AI预测设备需求并安排服务呼叫。

## 296.1 车队管理咨询咨询咨询中的AI简介
AI优化路线规划、维护和燃油效率。

## 296.2 路线优化
AI规划高效的车辆路线。

## 296.3 维护管理
AI安排车辆维护以防止故障。

## 297.1 资产管理咨询咨询咨询中的AI简介
AI跟踪、维护和优化实物资产。

## 297.2 资产跟踪
AI监测资产位置和状况。

## 297.3 维护优化
AI预测维护需求并减少停机时间。

## 298.1 设施管理咨询咨询咨询中的AI简介
AI优化建筑运营、能源使用和安全性。

## 298.2 建筑运营
AI自动化暖通空调、照明和安全系统。

## 298.3 能源管理
AI减少能源消耗和成本。

## 299.1 活动管理咨询咨询咨询中的AI简介
AI优化规划、票务和参与者体验。

## 299.2 活动规划
AI协助排班和资源分配。

## 299.3 参与者体验
AI个性化活动内容和社交。

## 300.1 票务咨询咨询咨询中的AI简介
AI优化定价、销售和欺诈检测。

## 300.2 定价优化
AI根据需求设置动态价格。

## 300.3 欺诈检测
AI识别假票和机器人。

## 301.1 体育管理咨询咨询咨询中的AI简介
AI增强表现分析、粉丝参与和运营。

## 301.2 表现分析
AI跟踪运动员指标并建议改进。

## 301.3 粉丝参与
AI为粉丝个性化内容和体验。

## 302.1 健身管理咨询咨询咨询中的AI简介
AI个性化训练、跟踪进展并优化设施。

## 302.2 训练个性化
AI创建量身定制的锻炼计划。

## 302.3 设施优化
AI管理设备和空间使用。

## 303.1 健康计划咨询咨询咨询中的AI简介
AI个性化健康计划、跟踪依从性并提供洞察。

## 303.2 健康计划个性化
AI根据个人需求设计健康计划。

## 303.3 依从性跟踪
AI监测参与度并建议调整。

## 304.1 保险服务咨询咨询咨询中的AI简介
AI自动化核保、理赔和客户服务。

## 304.2 核保自动化
AI评估风险以进行保单定价。

## 304.3 理赔自动化
AI快速准确地处理理赔。

## 305.1 银行服务咨询咨询咨询中的AI简介
AI增强欺诈检测、客户服务和贷款处理。

## 305.2 欺诈检测
AI识别交易中的可疑活动。

## 305.3 贷款处理
AI自动化信用评估和批准。

## 306.1 财务咨询咨询咨询咨询中的AI简介
AI提供投资建议、风险评估和投资组合管理。

## 306.2 投资建议
AI根据目标和风险承受能力推荐投资。

## 306.3 投资组合管理
AI优化资产配置和再平衡。

## 307.1 法律咨询咨询咨询咨询中的AI简介
AI协助合同分析、合规性和案件预测。

## 307.2 合同分析
AI从合同中提取关键条款和风险。

## 307.3 合规性监控
AI确保遵守法规。

## 308.1 管理咨询咨询咨询咨询中的AI简介
AI增强数据分析、战略制定和实施支持。

## 308.2 数据分析
AI处理大型数据集以获得客户洞察。

## 308.3 战略制定
AI支持基于证据的战略制定。

## 309.1 IT咨询咨询咨询咨询中的AI简介
AI优化系统设计、实施和维护。

## 309.2 系统设计
AI设计高效且可扩展的IT系统。

## 309.3 实施支持
AI协助部署和集成新技术。

## 310.1 环境咨询咨询咨询咨询中的AI简介
AI评估环境影响、监测合规性并建议改进。

## 310.2 影响评估
AI模拟项目的环境影响。

## 310.3 合规性监控
AI确保遵守环境法规。

## 311.1 能源咨询咨询咨询咨询中的AI简介
AI优化能源使用、推荐技术并评估可持续性。

## 311.2 能源优化
AI减少能源消耗和成本。

## 311.3 技术推荐
AI建议可再生能源解决方案。

## 312.1 建筑咨询咨询咨询咨询中的AI简介
AI优化项目规划、成本估算和风险管理。

## 312.2 项目规划
AI创建高效的施工进度表。

## 312.3 成本估算
AI准确预测项目成本。

## 313.1 房地产咨询咨询咨询咨询中的AI简介
AI就投资、估价和市场趋势提供建议。

## 313.2 投资建议
AI根据市场数据推荐房地产投资。

## 313.3 市场趋势分析
AI预测房地产市场走势。

## 314.1 旅游咨询咨询咨询咨询中的AI简介
AI规划旅行、优化预订并提供本地洞察。

## 314.2 旅行规划
AI创建个性化的行程。

## 314.3 预订优化
AI找到最优惠的交易和选择。

## 315.1 酒店咨询咨询咨询咨询中的AI简介
AI增强客户体验、优化运营并改善营销。

## 315.2 客户体验增强
AI个性化服务和推荐。

## 315.3 运营优化
AI管理预订和资源。

## 316.1 零售咨询咨询咨询咨询中的AI简介
AI优化库存、定价和客户体验。

## 316.2 库存优化
AI预测需求并管理库存。

## 316.3 定价策略
AI设置有竞争力和盈利的价格。

## 317.1 电子商务咨询咨询咨询咨询中的AI简介
AI改善网站性能、推荐和转化率。

## 317.2 网站性能优化
AI提高网站速度和可靠性。

## 317.3 转化率优化
AI通过个性化体验增加销售额。

## 318.1 物流咨询咨询咨询咨询中的AI简介
AI优化供应链、路线规划和仓储。

## 318.2 供应链优化
AI提高效率并降低成本。

## 318.3 路线规划和仓储
AI规划高效的运输和储存。

## 319.1 采购咨询咨询咨询咨询中的AI简介
AI自动化采购、合同管理和支出分析。

## 319.2 采购自动化
AI识别和评估供应商。

## 319.3 支出分析
AI分析采购数据以降低成本。

## 320.1 客户服务咨询咨询咨询咨询中的AI简介
AI增强支持、个性化和问题解决。

## 320.2 支持增强
AI为聊天机器人和虚拟助手提供支持。

## 320.3 问题解决优化
AI路由咨询并建议解决方案。

## 321.1 技术支持咨询咨询咨询咨询中的AI简介
AI自动化故障排除、文档和升级。

## 321.2 故障排除自动化
AI根据用户报告诊断技术问题。

## 321.3 文档
AI生成支持文章和常见问题解答。

## 322.1 现场服务咨询咨询咨询咨询中的AI简介
AI优化排班、调度和维护。

## 322.2 排班优化
AI创建高效的现场技术人员排班表。

## 322.3 维护规划
AI预测设备需求并安排服务呼叫。

## 323.1 车队管理咨询咨询咨询咨询中的AI简介
AI优化路线规划、维护和燃油效率。

## 323.2 路线优化
AI规划高效的车辆路线。

## 323.3 维护管理
AI安排车辆维护以防止故障。

## 324.1 资产管理咨询咨询咨询咨询中的AI简介
AI跟踪、维护和优化实物资产。

## 324.2 资产跟踪
AI监测资产位置和状况。

## 324.3 维护优化
AI预测维护需求并减少停机时间。

## 325.1 设施管理咨询咨询咨询咨询中的AI简介
AI优化建筑运营、能源使用和安全性。

## 325.2 建筑运营
AI自动化暖通空调、照明和安全系统。

## 325.3 能源管理
AI减少能源消耗和成本。

## 326.1 活动管理咨询咨询咨询咨询中的AI简介
AI优化规划、票务和参与者体验。

## 326.2 活动规划
AI协助排班和资源分配。

## 326.3 参与者体验
AI个性化活动内容和社交。

## 327.1 票务咨询咨询咨询咨询中的AI简介
AI优化定价、销售和欺诈检测。

## 327.2 定价优化
AI根据需求设置动态价格。

## 327.3 欺诈检测
AI识别假票和机器人。

## 328.1 体育管理咨询咨询咨询咨询中的AI简介
AI增强表现分析、粉丝参与和运营。

## 328.2 表现分析
AI跟踪运动员指标并建议改进。

## 328.3 粉丝参与
AI为粉丝个性化内容和体验。

## 329.1 健身管理咨询咨询咨询咨询中的AI简介
AI个性化训练、跟踪进展并优化设施。

## 329.2 训练个性化
AI创建量身定制的锻炼计划。

## 329.3 设施优化
AI管理设备和空间使用。

## 330.1 健康计划咨询咨询咨询咨询中的AI简介
AI个性化健康计划、跟踪依从性并提供洞察。

## 330.2 健康计划个性化
AI根据个人需求设计健康计划。

## 330.3 依从性跟踪
AI监测参与度并建议调整。

## 331.1 保险服务咨询咨询咨询咨询中的AI简介
AI自动化核保、理赔和客户服务。

## 331.2 核保自动化
AI评估风险以进行保单定价。

## 331.3 理赔自动化
AI快速准确地处理理赔。

## 332.1 银行服务咨询咨询咨询咨询中的AI简介
AI增强欺诈检测、客户服务和贷款处理。

## 332.2 欺诈检测
AI识别交易中的可疑活动。

## 332.3 贷款处理
AI自动化信用评估和批准。

## 333.1 财务咨询咨询咨询咨询咨询中的AI简介
AI提供投资建议、风险评估和投资组合管理。

## 333.2 投资建议
AI根据目标和风险承受能力推荐投资。

## 333.3 投资组合管理
AI优化资产配置和再平衡。

## 334.1 法律咨询咨询咨询咨询咨询中的AI简介
AI协助合同分析、合规性和案件预测。

## 334.2 合同分析
AI从合同中提取关键条款和风险。

## 334.3 合规性监控
AI确保遵守法规。



## 336 • 索引

numpy.sum(), 121
numpy.zeros(), 115

专名学, 126
open(), 34
奥赛罗, 76
异常值检测, 107
异常值, 109

成对差, 144
Pandas, 14, 94, 126
pandas.crosstab(), 193
pandas.read_csv(), 15, 130
pandas.read_stata(), 173
Pandoc, 74
PCA, 266, 269
PDF, 40
pdf2txt(), 41
PdfFileReader, 40
pdist, 107
皮尔逊, 22
人称代词, 256
pip, 12
数据透视, 156
纯文本, 33
pmf, 217
泊松分布, 216
多边形, 231
一词多义, 310
后验概率, 203
preprocess_text(), 85
预处理, 83, 111
主成分, 268
主成分分析, 250, 266
先验概率, 203
概率, 201
概率密度函数, 290
概率分布, 201
概率质量函数, 216, 217
投影, 233, 236
修剪, 94
pyPDF2, 40
PyPI, 12
pyplot.annotate(), 25
pyplot.scatter(), 25
pyplot.subplots(), 157
Python 包索引, 12, 40

随机变量, 216, 217
范围, 181
RangeIndex, 133
秩丰度, 304

秩相关系数, 188
read(), 34
README, 75
正则表达式, 84, 256
相对频率, 257
相对路径, 34
request.urlopen(), 64
滚动均值, 148
罗密欧与朱丽叶, 76

sample(), 209
缩放, 253
散点图, 24, 29, 239
学术版本, 48
scikit-learn, 23, 254
SciPy, 106, 107, 257
scipy.sparse, 89
scipy.stats.entropy(), 187
语义同质性, 299
地图序列, 243
Series, 130, 131
Series.groupby(), 155
Series.isin(), 209
Series.isnull(), 241
Series.loc, 155
Series.rolling(), 148
Series.str.capitalize(), 154
Series.str.find(), 154
Series.str.split(), 154
Series.unstack(), 156, 160
Series.value_counts(), 18, 155
集合, 87, 142-143
set.difference(), 142-143
set.intersection(), 142
set.union(), 142
莎士比亚，威廉, 32
香农熵, 186
shapefile, 233
简目, 76
偏态, 174
平滑, 148
社交网络, 32, 66, 67
稀疏矩阵, 89
稀疏性, 89
说话者交互, 69
斯皮尔曼秩相关系数, 192

squareform, 107
堆叠条形图, 195
标准差, 169, 181, 253
标准库, 10
StandardScaler, 257, 259

statistics.stdev(), 182

停用词, 87

strip(), 37

总和, 170

汇总统计, 169, 197, 220

有监督, 262

表格数据, 126, 127

tarfile, 34

泰特美术馆, 198

TEI, 56

文本分类, 252

文本编码倡议, 56

联邦党人文集, 201, 204

古典戏剧剧院, 91

toc_hrefs(), 62

分词, 82, 83, 256

主题模型, 285, 294

主题-词分布, 300

主题, 297

悲剧, 91

悲喜剧, 91

train_test_split(), 258

训练, 252

transpose(), 274

趋势, 314

趋势线, 21

TSV, 37

图基，约翰, 13

元组解包, 39

营业额时间序列, 136, 137, 146

turnover(), 137, 143

双轴, 275

类符/词符比, 150

Unicode, 35, 52

中性名字, 158

unstack, 156

无监督, 263, 269

无监督模型, 287

urllib, 64

美国消费者价格指数, 174

UTF-8, 35

范登冯德尔，约斯特, 76

梵高书信项目, 77

方差, 171, 181

变分推断, 300

向量, 80

向量范数, 101

向量缩放, 253

向量空间, 80

向量空间模型, 78, 80, 88, 91, 254

向量化表示, 253

向量化操作, 119, 144, 154

顶点, 66

词汇表, 80, 81, 86, 88, 94

华莱士，大卫, 204

网页抓取, 64

with, 35

分词, 82

词义, 310

词符类型, 86

XML, 46–48, 50, 51, 54, 91

XML 命名空间, 57

XML 标签, 47

XPath, 49, 69, 92

XSLT, 48

z分数, 253
