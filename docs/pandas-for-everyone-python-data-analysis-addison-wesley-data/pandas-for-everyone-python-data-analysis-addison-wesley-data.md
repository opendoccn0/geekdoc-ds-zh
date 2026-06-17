

# Python 数据分析：Pandas 实用指南


## 第二版前言

随着数据科学领域和教育格局的持续发展，培养个体以整体性和逻辑性批判性地思考数据的需求日益增长。每年，鉴于计算能力的提升、数据规模的扩大以及需要做出的数据驱动决策，越来越多的人开始涉足数据科学领域——而大多数人并未意识到他们的数据集有多么混乱。处理混乱的数据具有挑战性、令人困惑，且未必令人兴奋，尤其对新手而言。为了持续利用数据进行明智决策，在培训最佳实践的早期阶段引入数据逻辑、规划和目的等概念至关重要。鉴于学习者数量呈指数级增长，数据科学教学的方法、原因和经验教训代表着巨大的探索领域。有大量资源、MOOC、Twitter讨论串、软件包、速查表等可供个人自学或在课堂上学习数据科学。然而，哪些方法有效？哪些路径最适合特定的学习者类型？此外，该领域的新手如何选择与其需求和背景熟悉度相匹配的教育资源？

在RStudio和The Carpentries担任教育工作者多年期间，丹尼尔·陈博士认识到这一需求，并致力于引导学习者掌握核心概念，以更有效、可重复和可靠的方法处理数据，同时匹配他们对该领域的适应程度。我与丹的相遇颇具偶然性，经过几次交流，我们便基于这些兴趣顺利确定了论文主题。我们共同热衷于教授基础数据科学方法，并探究我们教学方式中的“如何”与“为何”。我们首先试图理解学习者，然后才创建教学材料。与丹合作完成他的论文是一段愉快的经历——并看到这些见解被融入《Pandas for Everyone, Second Edition》中。

在第二版中，丹逐步引导学习者通过实用的示例代码学习使用Pandas。使用Pandas有助于揭开Python数据分析的神秘面纱，创建有序且易于管理的数据集，最重要的是，获得整洁的数据集！需要一位特别的教育工作者才能让个体（包括我自己！）对清理数据感到兴奋，而这正是丹在《Pandas for Everyone》中为学习者所做的。一旦学习者熟悉了数据集的处理和转换，数据可视化和建模将以易于理解的方式进行教授，所有这些内容都按顺序涵盖。正是这种思维方式和材料呈现方式，使得本书真正适合所有人——并通过使用模拟真实场景的数据集示例，帮助学习者掌握最佳实践。《Pandas for Everyone, Second Edition》为新数据科学家、教师等提供了一个快速但详细的切入点，以清晰的格式体验最佳实践和Pandas的巨大潜力。

> –Anne M. Brown, PhD (she/her)
> 助理教授
> 数据服务——大学图书馆
> 生物化学系
> 弗吉尼亚理工大学，布莱克斯堡，弗吉尼亚州 24061

## 第一版前言

随着岁月流逝，数据对世界变得愈发重要，处理这不断增长的数据的能力亦是如此。在决定如何与数据交互时，大多数人会在R和Python之间做出选择。这并非语言之争，而是数据科学家和工程师可以使用他们最舒适的语言工作的奢侈选择。这些工具使每个人都能利用数据进行机器学习和统计分析。这就是为什么我很高兴看到我从《R for Everyone》开始的事业，通过《Pandas for Everyone》扩展到Python领域。

我第一次见到丹·陈是在他攻读哥伦比亚大学梅尔曼公共卫生学院公共卫生硕士学位时，他偶然参加了“数据科学导论”课程。他是跨院选修该研究生课程的一批MPH学生中的一员，并很快展现出数据科学的天赋，拥抱统计学习和可重复性。到学期结束时，他已致力于并积极宣传数据科学的优点。

这恰逢Pandas的兴起，它提升了Python作为数据科学工具的使用价值，并使已经熟悉该语言的工程师也能将其用于数据科学。这一恰逢其时的时机意味着丹成长为一名真正的多语言数据科学家，精通R和Pandas。这使他能够触及不同的受众，正如他在R和Python会议及聚会上频繁且受欢迎的演讲所展示的那样。他的热情和知识在他所做的一切中闪耀并产生共鸣，从教育新用户到构建Python库。在此过程中，他完全拥抱了开源运动的精神。

顾名思义，本书面向所有希望使用Python进行数据科学的人，无论他们是资深Python用户、经验丰富的程序员、统计学家，还是完全的新手。对于Python新手，本书包含一系列附录，介绍如何入门该语言以及安装Python和Pandas，并涵盖了整个分析流程，包括读取数据、可视化、数据处理、建模和机器学习。

《Pandas for Everyone》是通过Python视角对数据科学的一次巡礼，而丹·陈是引导这次巡礼的完美人选。他的学术与行业经验相结合，为分析过程以及如何最有效地使用Pandas提供了宝贵的见解。所有这些结合在一起，为每个人带来了一次愉快且信息丰富的阅读体验。

—Jared Lander，系列编辑

## 前言

我踏入教学领域始于2013年，当时我参加了我的第一个Software-Carpentry研讨会，此后便一直参与教学。2019年，我有幸成为RStudio（现为Posit, PBC）教育团队的实习生之一。那时，数据科学教育已经获得了巨大的发展势头。实习结束后，我需要为学位确定一个论文主题，并希望将教学与医学结合起来。幸运的是，我认识大学图书馆员安迪·奥吉尔，她将我介绍给了安妮·布朗，安妮也对在健康科学领域教授数据素养技能感兴趣。接下来的事情就成了历史。安妮成为了我的博士论文主席，与我的其他委员会成员戴夫·希格登、亚历克斯·汉隆和妮基·刘易斯一起，我得以在医学和生物医学科学领域进行数据科学教育研究。¹本书的第一版为论文研讨会部分所教授的数据科学主题奠定了基础。《Pandas for Everyone》第二版融入了我在学习教育和教学法过程中学到的许多东西。

长话短说，与图书馆员交朋友。他们的职业围绕数据展开。

2013年，我甚至不知道“数据科学”这个术语的存在。当时我是一名流行病学专业的公共卫生硕士生，已经超越了心理学和神经科学本科背景中的*t*检验、方差分析和线性回归，对统计方法着迷。同样在2013年秋天，我参加了我的第一个Software-Carpentry研讨会，并作为公共卫生硕士项目定量方法课程（本质上是流行病学和生物统计学第一学期课程的结合）的教学助理，教授了我的第一节习题课。从那时起，我一直在学习和教学。

自从我上完由瑞秋·舒特博士、卡尤尔·帕特尔博士和贾里德·兰德教授的第一门数据科学导论课程以来，我已经走了很长一段路。他们让我看到了可能性。那些对我来说难以想象的事情实际上是常见的做法，而我能想到的任何事情都是可能的（尽管我现在知道“可能”并不意味着“性能良好”）。数据科学的技术细节——编码方面——由贾里德用R教授。贾里德的朋友和同事都知道他对R语言是多么痴迷。

当时，我一直想学习R，但Python/R语言之争从未进入我的意识。一方面，我将Python视为一种编程语言；另一方面，我完全不知道Python有一个分析栈（从那时起我已经走了很长一段路）。当我了解到SciPy栈和Pandas时，我将其视为连接我本科和高中时期所知的Python技能与我在流行病学研究以及新获得的数据科学知识之间的桥梁。

¹ 你可以在这里了解更多关于我围绕数据科学教育的论文：https://github.com/chendaniely/dissertation

科学知识。随着我对R语言越来越熟练，我发现了它与Python的相似之处。我也意识到，许多数据清洗任务（以及一般的编程工作）都涉及思考如何获取所需内容——其余的或多或少只是语法问题。重要的是尝试想象步骤是什么，而不要陷入编程细节的困扰。我一直很习惯在不同语言之间切换，从未过多思考哪种语言“更好”。话虽如此，这本书是为Python数据分析领域的新手准备的。

这本书浓缩了我在过去几年里遇到的所有人、参加过的所有活动以及学到的所有技能。我学到的比较重要的一点（除了知道事物的名称以便Google能带我到相关的StackOverflow页面）是阅读文档至关重要。作为一个参与过协作课程并编写过Python和R库的人，我可以向你保证，编写文档需要投入大量的时间和精力。这就是为什么我在整本书中不断引用相关的文档页面。有些函数有非常多的参数，用于各种不同的用例，逐一介绍它们是不切实际的。如果这是本书的重点，那它还不如命名为*将数据加载到Python中*。但是，随着你练习处理数据并逐渐熟悉各种数据结构，你最终将能够对某些操作的输出做出有根据的猜测，即使你以前从未写过那行特定的代码。我希望这本书能为你提供一个坚实的基础，让你能够自主探索并成为自我引导的学习者。

在编写这本书的过程中，我遇到了很多人，并从他们身上学到了很多东西。我学到的很多东西涉及最佳实践，比如编写向量化语句而不是循环、正式测试代码、组织项目文件夹结构等等。我也从实际教学中学到了很多关于教学的知识。教学确实是学习材料的最佳方式。过去几年我学到的很多东西，都是在我试图弄清楚如何教给别人时获得的。一旦你有了基本的知识基础，学习下一部分信息就相对容易了。重复这个过程足够多次，你会惊讶于自己实际知道多少。这包括知道使用什么术语进行Google搜索以及如何解读StackOverflow的答案。我们中最优秀的人也会搜索自己的问题。无论这是你的第一门语言还是第四门语言，我希望这本书能为你提供一个坚实的基础，让你在此基础上学习，并成为通向其他分析语言的桥梁。

## 本书结构

本书分为多个部分，外加一套附录。

## 第一部分

第一部分旨在使用一个真实的数据集介绍Pandas。

- 第1章：从使用Pandas加载数据集开始，并开始查看数据的各个行和列。在这里，你将对Python和Pandas的语法有一个大致的了解。本章以一系列激励性的示例结束，展示了Pandas能做什么。
- 第2章：深入探讨Pandas的'DataFrame'和'Series'对象是什么。本章还涵盖了布尔子集化、删除值以及导入和导出数据的不同方式。
- 第3章：介绍使用'matplotlib'、'seaborn'和'pandas'创建用于探索性数据分析的图表的绘图方法。
- 第4章：讨论Hadley Wickham的“整洁数据”论文，该论文涉及重塑和清理常见的数据问题。
- 第5章：专注于对数据应用函数，这是一项重要的技能，涵盖了多个编程主题。理解'.apply()'的工作原理将为你的数据操作需要扩展时进行更多并行和分布式编码铺平道路。

# 第二部分

第二部分专注于加载数据后需要进一步处理数据时发生的情况。

- 第6章：专注于合并数据集，无论是将它们连接在一起还是合并不同的数据。
- 第7章：规范化数据以实现更稳健的数据存储。
- 第8章：描述'.groupby()'操作（即，拆分-应用-合并）。这些强大的概念，如'.apply()'，通常在需要扩展数据时使用。它们也是高效聚合、转换或过滤数据的好方法。

## 第三部分

第三部分涵盖存储在列中的数据类型。

- 第9章：涵盖当存在缺失数据时会发生什么，如何创建数据来填充缺失数据，以及如何处理缺失数据，特别是当对它们执行某些计算时会发生什么。
- 第10章：处理数据类型以及如何在'DataFrame'列内从不同类型进行转换。
- 第11章：介绍字符串操作，这通常是数据清洗任务的一部分，因为数据经常被编码为文本。
- 第12章：探索Pandas强大的日期和时间功能。

# 第四部分

数据全部清理并准备好后，下一步是拟合一些模型。模型可用于探索性目的，而不仅仅是预测、聚类和推断。第四部分的目标不是教授统计学（那个领域有很多书），而是向你展示这些模型是如何拟合的以及它们如何与Pandas接口。第四部分可以作为在其他语言中拟合模型的桥梁。

- 第13章：线性模型是较简单的拟合模型。本章涵盖使用'statsmodels'和'sklearn'库拟合这些模型。
- 第14章：广义线性模型，顾名思义，是在更一般意义上指定的线性模型。它们允许我们拟合具有不同响应变量的模型，例如二元数据或计数数据。
- 第15章：涵盖生存模型，这是在你有数据删失时使用的模型。
- 第16章：既然我们有了一组可以拟合的核心模型，下一步就是执行一些模型诊断，以比较多个模型并选择“最佳”模型。
- 第17章：正则化是一种在我们拟合的模型过于复杂或过度拟合数据时使用的技术。
- 第18章：聚类是一种当我们不知道数据中的实际答案，但需要一种方法将“相似”的数据点聚类或分组在一起时使用的技术。

# 第五部分

本书最后总结了关于更大的Python生态系统的一些要点，以及额外的参考资料。

- 第19章：快速总结Python中的计算栈，并开始走向代码性能和扩展之路。
- 第20章：提供一些关于本书之外学习的链接和参考资料。

# 附录

附录可以看作是Python编程的入门指南。虽然它们不是对Python的完整介绍，但各个附录确实补充了贯穿全书的一些主题。

- 附录A：为入门章节提供概念图，以帮助分解概念并将其相互关联。
- 附录B–J：这些附录涵盖了与运行Python代码相关的所有任务——从安装Python，到使用命令行执行脚本，再到组织代码。它们还涵盖了创建Python环境和安装库。
- 附录K–Y：这些附录涵盖了与Python和Pandas相关的通用编程概念。它们是本书主要部分的补充参考资料。
- 附录Z：复制了R中的一些建模代码，作为比较类似结果的参考。

## 如何阅读本书

无论你是Python新手还是熟练的Python程序员，本书都旨在从头开始阅读。教育工作者，或计划使用本书进行教学的人，也可能发现章节的顺序适合研讨会或课程。

### 新手

绝对的新手被鼓励首先浏览附录A – 附录J，因为它们解释了如何安装Python并使其工作。完成这些步骤后，读者将准备好进入本书的主体部分。前面的章节提到了根据需要参阅相关附录。前面章节开头的概念图和学习目标有助于组织内容，并为读者预习本章将涵盖的知识点，同时指引读者在继续阅读前参阅相关附录。

## 流利的 Python 程序员

对于已经熟练掌握 Python 的程序员，前两章可能足以帮助他们入门并掌握 Pandas 的语法；之后可以将本书其余部分作为参考手册。前面章节开头的学习目标会指出本章涵盖的主题。第一部分中关于“整洁数据”的章节，以及第三部分的各章节，将在数据处理方面提供特别有用的指导。

## 教师

希望将本书用作教学参考的教师，可以按照章节顺序进行教学。每章的教学时间大约需要 45 分钟到 1 小时。我努力构建本书的结构，使各章不引用后续章节的内容，以尽量减少学生的认知负担——但您也可以根据需要调整章节顺序。

附录 A 中的概念图以及前面章节提供的学习目标，应有助于理解各概念之间的关联。

## 环境设置

每个人的设置环境各不相同，因此获取最新环境配置说明的最佳方式是访问配套的 GitHub 仓库：

```
https://github.com/chendaniely/pandas_for_everyone
```

否则，请参阅附录 B 了解如何在您的计算机上安装 Python。

## 获取数据

获取本书所有配套数据最简单的方法是下载本书仓库的 ZIP 文件：

```
https://github.com/chendaniely/pandas_for_everyone
```

本书仓库将包含下载数据的最新说明，更详细的获取说明请参阅附录 B.3。

## 设置 Python

附录 G 和附录 H 分别涵盖了环境配置和安装包的内容。您可以在其中找到设置 Python 环境以配合本书学习的 URL 和命令。同样，本书仓库将始终包含最新的说明。

## 欢迎反馈！

感谢您花时间阅读本书。如果您在书中发现任何问题、疑问或错误，请向我反馈！GitHub Issues 可能是提供此类信息的最佳渠道，您也可以通过电子邮件 chendaniel@gmail.com 联系我。请务必在邮件主题开头使用 PFE 或 P4E 标签，以确保您的邮件不会被各种邮件列表淹没。如果您认为书中应涵盖某些主题，请告诉我。我会尽力在 GitHub 仓库中创建相应的 notebook，并争取将其纳入本书的后续印刷版或版本中。鼓励的话语同样令人感激。

> 在 InformIT 网站上注册您的《*Pandas for Everyone, Second Edition*》副本，以便在更新和/或勘误发布时方便地获取。要开始注册流程，请访问 informit.com/register 并登录或创建一个帐户。输入产品 ISBN (9780137891153) 并点击提交。在“已注册产品”选项卡上查找此产品旁边的“访问额外内容”链接，并按照该链接访问任何可用的额外材料。如果您希望收到有关新版本和更新的独家优惠通知，请勾选接收我们电子邮件的复选框。

## 致谢

除了第一版的贡献者（见下文额外致谢），还有许多人促成了本书的诞生。
协助本书后勤工作的人员：Mary Roth 和 Debra Williams Cauley 负责图书制作，Cody Huddleston 和 Gloria W 负责文字编辑。
我的博士委员会成员：Anne Brown、Dave Higdoen、Alex Hanlon 和 Nikki Lewis，感谢他们多年来引导我思考教学与教育学，并改进本书使其更适合教学与学习。
所有给予我机会教授你们并磨练我如何呈现材料的学生们。
多年来向我发送勘误的所有人。特别感谢 Sam Johnson，他提供了从头到尾的一整套改进建议。
Quarto 科学与技术出版系统的创建者、维护者和贡献者，感谢他们创建了这个工具，使本书更易于维护。²
最后，感谢我的朋友和家人，他们帮助我度过了研究生阶段，并在本书写作过程中提供了反馈。

## 第一版致谢

**数据科学导论：** 为本书铺平道路的三位人士是我在哥伦比亚大学“数据科学导论”课程的讲师——Rachel Schutt、Kayur Patel 和 Jared Lander。没有他们，我甚至不会知道“数据科学”这个术语意味着什么。通过他们的讲座和实验课，我学到了很多关于这个领域的知识；我今天所知所做的一切都可以追溯到这门课。讲师只是学习过程的一部分。我的学习小组成员们，我们一起摸索完成作业，并将技能应用于总结科学论文的最终项目，使得学习材料并通过课程成为可能。他们是 Niels Bantilan、Thomas Vo、Vivian Peng 和 Sabrina Cheng（如图所示）。也许并不意外，他们也帮助我完成了硕士学位（稍后详述）。

## 致谢

Vivian Peng 为我们项目小组绘制的午夜涂鸦之一。顶部是我们的项目负责人 Niels；中间一排是 Thomas、我（作者）和 Sabrina；底部是 Vivian。

![](img/6e628ac1c086fd818d183bb19f05be65_34_0.png)

**Software-Carpentry：** 作为“数据科学导论”课程的一部分，我参加了一个 Software-Carpentry 研讨会，在那里我第一次接触到了 Pandas。我的第一位讲师是 Justin Ely 和 David Warde-Farley。自那以后，得益于 Greg Wilson，我一直参与这个社区，并仍然记得我协助教授的第一堂课，由 Aron Ahmadia 和 Randal S. Olson 主讲。此后我教授的许多研讨会，以及遇到的同行讲师们，给了我机会去掌握我今天所知所实践的知识和技能，并将其传播给新的学习者，最终汇聚成了这本书。

Software-Carpentry 也让我接触到了 NumFOCUS、PyData 和 Scientific Python 社区，我所有的（Python）英雄都在这里。这里无法一一列举。我与 R 世界的联系全都要感谢 Jared Lander。

**哥伦比亚大学梅尔曼公共卫生学院：** 我本科时期的学习小组在硕士项目期间发展成了一生的挚友。这个小组的成员帮助我度过了项目的第一学期，当时我们首次学习流行病学和生物统计学。我在这个项目中学到的知识后来转化为了我对机器学习的理解。感谢 Karen Lin、Sally Cheung、Grace Lee、Wai Yee (Krystal) Khine、Ashley Harper 和 Jacquie Cheung。再次感谢我以前的学习小组成员：Niels Bantilan、Thomas Vo 和 Sabrina Cheng。

感谢我的讲师 Katherine Keyes 和 Martina Pavlicova，分别是流行病学和生物统计学的典范教师。也感谢 Dana March Palmer，我曾担任她的助教，她给了我第一次教学经验。在梅尔曼期间，Mark Orr 担任我的论文导师。流行病学系有一部分教师在系主任 Sandro Galea 的领导下从事计算和模拟建模工作。毕业后，我在哥伦比亚大学护理学院与 Jacqueline Merrill 一起获得了第一份数据分析师的工作。

进入梅尔曼是一个改变人生的事件。如果不是 Ting Ting Guo，我根本不会考虑攻读公共卫生硕士学位。作为顾问，Charlotte Glasser 是一位

## 致谢

在我规划频繁的本科专业变更和研究生计划时，许多人给予了我巨大的帮助。

**弗吉尼亚理工大学：** 我在社会与决策分析实验室（SDAL）共事的同事们，让弗吉尼亚理工大学成为我工作过最愉快的地方之一。再次感谢将我引荐至此的Mark Orr。实验室的管理员Kim Lyman和Lori Conerly，让我们的日常工作轻松了许多。实验室主任Sallie Keller和副主任Stephanie Shipp，营造了协作的工作环境。实验室的其他成员，无论过去还是现在（排名不分先后）——David Higdon、Gizem Korkmaz、Vicki Lancaster、Mark Orr、Bianca Pires、Aaron Schroeder、Ian Crandell、Joshua Goldstein、Kathryn Ziemer、Emily Molfino和Ana Aizcorbe——也都在努力让我的研究生生活充满乐趣。通过“公共利益数据科学”项目，与实验室的暑期本科生和研究生一起培训和工作，也是一件乐事。我在教学和实施良好编程实践方面学到了很多。最后，Brian Goode总是能抽出时间讨论各种话题，这丰富了我完成学业的经历。

在弗吉尼亚州布莱克斯堡，这本书的大部分内容都是在这里完成的，这里的人们在我攻读课程期间让我保持脚踏实地。我的博士同学——Alex Song Qi、Amogh Jalihal、Brittany Boribong、Bronson Weston、Jeff Law和Long Tian——总是为我、也为彼此腾出时间，并提供了从博士学业中暂时抽离的机会。我感谢他们愿意努力维持我们的联系，尽管我们身处一个跨学科项目，共同的课程不多，更不用说共享实验室了。

Brian Lewis和Caitlin Rivers帮助我最初在布莱克斯堡安顿下来，并在“网络动力学与模拟科学实验室”为我提供了一个物理工作空间。在这里，我遇到了Gloria Kang、Pyrros (Alex) Telionis和James Schlitt，他们在过去几年里为我提供了创造性和情感上的出口。NDSSL也提供和/或参与整理了本书中使用的一些数据集。

最后但同样重要的是，我的项目联络人Dennie Munson，感谢你忍受我所有的恶作剧，这份感激之情无以言表。

**图书出版过程：** Debra Williams Cauley，非常感谢你给我这个机会为Python和数据科学社区做出贡献。在这个过程中，作为一名教育者，我取得了巨大的进步，这次冒险为我打开的门，比我错过截止日期的次数还要多。再次感谢Jared Lander推荐我并让我承担这项任务。

特别感谢Gloria Kang、Jacquie Cheung和Jared Lander在写作过程中提供的反馈。我还要感谢Chris Zahn从头到尾审阅本书所做的所有工作，以及Kaz Sakamoto和Madison Arnsbarger提供的反馈和评论。通过与我的多次交谈，M Pacer、Sebastian Raschka、Andreas Müller和Tom Augspurger帮助我确保涵盖了所有要点，并且“恰当地”完成了工作。

感谢所有参与手稿后续处理的人员：Julie Nahil（制作编辑）、Jill Hobbs（文字编辑）、Rachel Paul（项目经理和校对员）、Jack Lewis（索引员）和SPi Global（排版）。与你们合作非常愉快。更重要的是，你们在我写作需要帮助时进行了润色，并确保了本书格式的一致性。

**家人：** 我的直系亲属和大家庭一直都很亲密。无论是节日聚会还是随意的烧烤，我们聚在一起总是很愉快。我们五十多人中的大多数能在一年中定期聚会，这总是令人惊讶。我非常幸运能拥有这个美好群体的爱与支持。

致我的弟弟妹妹，Eric和Julia：当哥哥姐姐真不容易！你们俩总是推动我成为一个更好的人和榜样，你们给我的生活带来了幽默、欢乐和青春。

再次感谢我的姐姐为前言和附录提供的插图。

最后但同样重要的是，感谢爸爸妈妈多年来的所有支持。我有过几次临近截止日期的职业转变，你们总是在经济上、情感上和行动上支持我的决定——包括帮助我在城市之间搬迁。多亏了你们俩，我总能追求自己的抱负，同时深知一路上可以依靠你们的帮助。本书献给你们。

## 关于作者

**Daniel Y. Chen, PhD, MPH**，在弗吉尼亚理工大学完成了遗传学、生物信息学和计算生物学（GBCB）的博士学位。他的博士论文是关于医学和生物医学科学中的数据科学教育。他在哥伦比亚大学梅尔曼公共卫生学院完成了流行病学公共卫生硕士学位，研究态度如何在社会网络中扩散和传播。在此之前，他在纽约市立大学亨特学院的麦考利荣誉学院学习心理学和神经科学，并在实验室工作，进行显微镜观察，研究与学习和记忆相关的大脑蛋白质。

Daniel目前在不列颠哥伦比亚大学担任博士后研究与教学研究员，并在Posit, PBC（前身为RStudio, PBC）担任数据科学教育者。他一直参与The Carpentries的工作，担任讲师、讲师培训师和社区维护负责人。

## 第二版的变化

第二版主要更新了所有代码和库至写作时的最新版本。第一版的大部分代码未受影响。部分绘图代码和机器学习数据建模代码在几年间有所变化，因此进行了更新。

从教学角度来看，主要的Pandas章节也更新了适当的学习目标，入门章节附有概念图，以帮助教育者规划学习路径，并帮助学习者可视化概念之间的关系。这些都是我在撰写博士论文期间学到的主题，我希望它们对学习者和教育者有用。本书还包括对geopandas、Dask和使用Altair创建交互式图形的在线附赠章节的访问权限。

我还根据我在教授研讨会时的经验，在第二版中重新排列了章节。本书第一部分包含了我希望在研讨会上涵盖的最重要信息。本书的其余部分可以看作是在涵盖更基础主题之后的数据处理细节。与第一版相比有重大变化的章节，在章节引言部分有关于变化细节的说明。

本书结论章节中提到的许多库和工具，也将有免费提供的章节作为本书的补充，以帮助你扩展学习。

## 第一部分

### 引言

- **第1章** Pandas DataFrame 基础
- **第2章** Pandas 数据结构基础
- **第3章** 绘图基础
- **第4章** 整洁数据
- **第5章** 应用函数

本书首先介绍用于数据分析的Pandas Python库。它首先涵盖了使用pandas库的基础知识，加载你的第一个数据集，并对数据进行基本的过滤和子集选择命令（第1章）。然后，它更详细地介绍了DataFrame和Series对象，我们涵盖了这些对象可以执行的更多属性和方法，包括如何保存数据集以供存储（第2章）。接着，它转向使用matplotlib和seaborn绘图库以及内置的pandas绘图方法进行数据可视化（第3章）。接下来，本部分涵盖了数据素养的基本概念之一：整洁数据原则。它讨论了什么是“干净”和“整洁”的数据集，以便你可以有目标和目的地处理数据（第4章）。最后，本部分涵盖了编写函数并将其应用于数据，为未来的任何自定义数据处理步骤奠定基础（第5章）。

将本书的这一部分视为关于如何处理和思考数据的核心数据素养知识。它还旨在通过使用Pandas库作为动机用例，教你相关的Python编程语言知识。

## Pandas DataFrame 基础

### 1.1 简介

Pandas 是一个用于数据分析的开源 Python 库。它赋予了 Python 处理类似电子表格数据的能力，可以快速加载、操作、对齐、合并数据。为了提供这些增强功能，Pandas 向 Python 引入了两种新的数据类型：`Series` 和 `DataFrame`。`DataFrame` 代表你的整个电子表格或矩形数据，而 `Series` 是 `DataFrame` 中的单列。Pandas 的 `DataFrame` 也可以看作是 `Series` 的字典或集合。

为什么你应该使用像 Python 这样的编程语言和像 Pandas 这样的工具来处理数据？这归结为自动化和可重复性。如果有一组特定的分析需要在多个数据集上执行，编程语言可以自动化对这些数据集的分析。尽管许多电子表格程序有自己的宏编程语言，但许多用户并不使用它们。此外，并非所有电子表格程序在所有操作系统上都可用。使用编程语言执行数据任务迫使用户保留所有数据处理步骤的运行记录。我和许多人一样，曾在电子表格程序中查看数据时不小心按错了键，结果发现由于数据错误，我的结果变得毫无意义。这并不是说电子表格程序不好或在数据工作流程中没有它们的位置。它们确实有，但市面上有更好、更可靠的工具。这些更好的工具可以与电子表格程序协同工作，同时提供更可靠的数据操作，并引入了整合来自其他数据集和数据库数据的可能性。

## 学习目标

本章的概念图可在图 A.1 中找到。

-   使用 Pandas 函数加载简单的分隔数据文件
-   计算加载了多少行和列
-   识别加载的数据类型
-   区分函数、方法和属性的名称差异
-   使用方法和属性来选取行和列的子集
-   从数据中计算基本的分组和聚合统计信息
-   使用方法和属性从数据创建简单的图表

### 1.2 加载你的第一个数据集

当拿到一个数据集时，我们首先加载它，然后开始查看其结构和内容。查看数据集最简单的方法是查看并选取特定的行和列。我们可以看到每列存储了什么类型的信息，并可以通过聚合描述性统计信息开始寻找模式。

由于 Pandas 不是 Python 标准库的一部分，我们必须首先告诉 Python 加载（即导入）该库。如果你还没有安装本书所需的数据和包，请参阅附录 B。

```python
import pandas
```

加载库后，我们可以使用 `read_csv()` 函数来加载 CSV 数据文件。为了从 pandas 中访问 `read_csv()` 函数，我们使用一种称为“点表示法”的方式。关于点表示法的更多信息可以在附录 L、附录 P 和附录 E 中找到。我们写 `pandas.read_csv()` 表示：在我们刚刚加载的 pandas 库中，查找 `read_csv()` 函数。

> 关于 Gapminder 数据集
> Gapminder 数据集最初来源于 https://www.gapminder.org/。本书的这个特定版本使用的是由不列颠哥伦比亚大学的 Jennifer Bryan（现任职于 Posit, PBC，前身为 RStudio, PBC）准备的 Gapminder 数据。该仓库可在 https://github.com/jennybc/gapminder/ 找到。

```python
# 默认情况下，read_csv() 会读取逗号分隔的文件，
# 我们的 gapminder 数据集是用制表符分隔的
# 我们可以使用 sep 参数并用 	 指定制表符
df = pandas.read_csv('./data/gapminder.tsv', sep='\t')
# 打印数据
print(df)
```

```
        country continent  year  lifeExp       pop   gdpPercap
0  Afghanistan      Asia  1952   28.801   8425333  779.445314
1  Afghanistan      Asia  1957   30.332   9240934  820.853030
2  Afghanistan      Asia  1962   31.997  10267083  853.100710
3  Afghanistan      Asia  1967   34.020  11537966  836.197138
4  Afghanistan      Asia  1972   36.088  13079460  739.981106
...         ...       ...   ...      ...       ...         ...
1699    Zimbabwe    Africa  1987   62.351   9216418  706.157306
1700    Zimbabwe    Africa  1992   60.377  10704340  693.420786
1701    Zimbabwe    Africa  1997   46.809  11404948  792.449960
1702    Zimbabwe    Africa  2002   39.989  11926563  672.038623
1703    Zimbabwe    Africa  2007   43.487  12311143  469.709298

[1704 rows x 6 columns]
```

由于我们将在本书以及你自己的编程中多次使用 Pandas 函数，通常会给 pandas 起一个别名 `pd`。上面的代码将与下面的代码相同：

```python
import pandas as pd
df = pd.read_csv('./data/gapminder.tsv', sep='\t')
```

我们可以使用内置的 `type()` 函数（即它直接来自 Python，而不是像 Pandas 这样的单独库）来检查我们是否正在处理 Pandas DataFrame。

```python
print(type(df))
```

```
<class 'pandas.core.frame.DataFrame'>
```

当你开始处理许多不同类型的 Python 对象并需要知道当前正在处理哪个对象时，`type()` 函数非常方便。

我们加载的数据集目前保存为 Pandas DataFrame 对象（`pandas.core.frame.DataFrame`），并且相对较小。每个 DataFrame 对象都有一个 `.shape` 属性，它将为我们提供 DataFrame 的行数和列数。

```python
# 获取行数和列数
print(df.shape)
```

```
(1704, 6)
```

`shape` 属性返回一个元组（附录 G），其中第一个值是行数，第二个值是列数。

从上面的结果中，我们看到我们的 gapminder 数据集有 1704 行和 6 列。

由于 `.shape` 是 DataFrame 对象的属性，而不是 DataFrame 对象的函数或方法，因此它在点后面没有圆括号（即写为 `df.shape` 而不是 `df.shape()`）。如果你错误地在 `.shape` 属性后加上了括号，它将返回一个错误。

```python
# shape 是一个属性，不是方法
# 这将导致错误
print(df.shape())
```

```
TypeError: 'tuple' object is not callable
```

通常，在首次查看数据集时，我们想知道有多少行和列（我们刚刚已经做了）。为了了解数据集包含什么信息，我们查看列名。列名与 `.shape` 一样，使用 DataFrame 对象的 `.columns` 属性给出。

```python
# 获取列名
print(df.columns)
```

```
Index(['country', 'continent', 'year', 'lifeExp', 'pop',
       'gdpPercap'],
      dtype='object')
```

## 第 1 章 Pandas DataFrame 基础

> **问题**
> 列名的类型是什么？

Pandas DataFrame 对象类似于其他具有类似 DataFrame 对象的语言（例如 Julia 和 R）。每一列（即 Series）必须是相同的类型，而每一行可以包含混合类型。在我们当前的例子中，我们可以预期 `country` 列全是字符串，而 `year` 是整数。然而，最好使用 `.dtypes` 属性或 `.info()` 方法来确认这一点。表 1.1 显示了 Pandas 中的类型相对于原生 Python 的情况。

```python
# 获取每列的数据类型
print(df.dtypes)
```

```
country         object
continent       object
year             int64
lifeExp        float64
pop             int64
gdpPercap      float64
dtype: object
```

```python
# 获取关于数据的更多信息
print(df.info())
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 1704 entries, 0 to 1703
Data columns (total 6 columns):
 #   Column      Non-Null Count  Dtype  
---  ------      --------------  -----  
 0   country     1704 non-null   object 
 1   continent   1704 non-null   object 
 2   year        1704 non-null   int64  
 3   lifeExp     1704 non-null   float64
 4   pop         1704 non-null   int64  
 5   gdpPercap   1704 non-null   float64
dtypes: float64(2), int64(2), object(2)
memory usage: 80.0+ KB
None
```

### 1.3 查看列、行和单元格

现在我们已经能够加载一个简单的数据文件，我们希望能够检查其内容。我们可以 `print()` 出 DataFrame 的内容，但在当今的数据量下，单元格太多，无法理解所有打印的信息。相反，查看数据的最佳方式是通过检查数据的各种子集来检查它。我们可以使用 DataFrame 的 `.head()` 方法来查看数据的前 5 行。

## 表 1.1 Pandas 数据类型与 Python 类型对照表

| Pandas | Python | 描述 |
|---|---|---|
| object | string | 最常见的数据类型 |
| int64 | int | 整数 |
| float64 | float | 带小数的数字 |
| datetime64 | datetime | datetime 存在于 Python 标准库中（即，它不是默认加载的，需要导入） |

```python
# 显示前5条观测值
print(df.head())
```

```
  country continent  year  lifeExp      pop   gdpPercap
0  Afghanistan      Asia  1952   28.801   8425333  779.445314
1  Afghanistan      Asia  1957   30.332   9240934  820.853030
2  Afghanistan      Asia  1962   31.997  10267083  853.100710
3  Afghanistan      Asia  1967   34.020  11537966  836.197138
4  Afghanistan      Asia  1972   36.088  13079460  739.981106
```

这对于查看我们的数据是否正确加载，以及更好地了解列和内容非常有用。然而，有时我们可能只想要数据中的特定行、列或值。

在继续之前，请确保您熟悉 Python 容器（附录 F，附录 H）。

## 1.3.1 按名称选择和子集化列

如果我们只想从数据中获取特定的列，可以使用方括号 `[ ]` 来访问数据。

```python
# 只获取 country 列并将其保存到自己的变量中
country_df = df['country']
```

```python
# 显示前5条观测值
print(country_df.head())
```

```
0    Afghanistan
1    Afghanistan
2    Afghanistan
3    Afghanistan
4    Afghanistan
Name: country, dtype: object
```

```python
# 显示最后5条观测值
print(country_df.tail())
```

```
1699 Zimbabwe
1700 Zimbabwe
1701 Zimbabwe
1702 Zimbabwe
1703 Zimbabwe
Name: country, dtype: object
```

为了通过列名指定多个列，我们需要在方括号内传入一个 Python 列表。这可能看起来有点奇怪，因为会有两组方括号 `[[ ]]`。

外层的方括号表示我们正在按列对 DataFrame 进行子集化。内层的方括号表示我们想要使用的列的列表。也就是说，Python 也使用方括号 `[ ]` 将多个项目“列表化”为一个对象。

```python
# 查看 country, continent 和 year 列
subset = df[['country', 'continent', 'year']]

print(subset)
```

```
      country continent  year
0  Afghanistan      Asia  1952
1  Afghanistan      Asia  1957
2  Afghanistan      Asia  1962
3  Afghanistan      Asia  1967
4  Afghanistan      Asia  1972
...
1699    Zimbabwe    Africa  1987
1700    Zimbabwe    Africa  1992
1701    Zimbabwe    Africa  1997
1702    Zimbabwe    Africa  2002
1703    Zimbabwe    Africa  2007

[1704 rows x 3 columns]
```

使用方括号表示法 `[ ]`，您无法传递索引位置来基于列的位置对 DataFrame 进行子集化。如果您想这样做，请向下查看 `.iloc[]` 表示法。

```python
# 基于位置子集化第一列。
df[0]
```

```
KeyError: 0
```

### 1.3.1.1 单个值返回 DataFrame 或 Series

当我们第一次选择单个列时，我们得到的是一个 Series 对象。

```python
country_df = df['country']
print(type(country_df))
```

```
<class 'pandas.core.series.Series'>
```

我们也可以通过它与 DataFrame 略有不同的打印方式来判断它是一个 Series。

```python
print(country_df)
```

```
0       Afghanistan
1       Afghanistan
2       Afghanistan
3       Afghanistan
4       Afghanistan
...
1699      Zimbabwe
1700      Zimbabwe
1701      Zimbabwe
1702      Zimbabwe
1703      Zimbabwe
Name: country, Length: 1704, dtype: object
```

将这些结果与传入单个元素列表（注意双括号 `[[ ]]`）进行比较：

```python
country_df_list = df[['country']] # 注意双括号
print(type(country_df_list))
```

```
<class 'pandas.core.frame.DataFrame'>
```

如果我们使用列表进行子集化，我们将*总是*得到一个 DataFrame 对象。

```python
print(country_df_list)
```

```
          country
0       Afghanistan
1       Afghanistan
2       Afghanistan
3       Afghanistan
4       Afghanistan
...
...
1699      Zimbabwe
1700      Zimbabwe
1701      Zimbabwe
1702      Zimbabwe
1703      Zimbabwe

[1704 rows x 1 columns]
```

根据您的需求，有时您只需要一个 Series（有时称为向量），而有时为了保持一致性，您会想要一个 DataFrame 对象。

## 1.3.1.2 使用点表示法提取一列值

当您只需要一列（即 Series 或向量）值，并且输入 `df['column']` 会非常繁琐时，有一种简写表示法，您可以将其视为 DataFrame 的属性来提取列向量。
例如，下面是返回相同单列 Series 的两种方式。

```python
# 使用方括号表示法
print(df['country'])
```

```
0       Afghanistan
1       Afghanistan
2       Afghanistan
3       Afghanistan
4       Afghanistan
...
1699    Zimbabwe
1700    Zimbabwe
1701    Zimbabwe
1702    Zimbabwe
1703    Zimbabwe
Name: country, Length: 1704, dtype: object
```

```python
# 使用点表示法
print(df.country)
```

```
0       Afghanistan
1       Afghanistan
2       Afghanistan
3       Afghanistan
4       Afghanistan
...
1699    Zimbabwe
1700    Zimbabwe
1701    Zimbabwe
1702    Zimbabwe
1703    Zimbabwe
Name: country, Length: 1704, dtype: object
```

如果您想执行其他操作（例如，删除列），会有细微的差别，但目前，您可以将这两种获取单列值的方式视为相同。如果您想使用点表示法，您必须注意列的命名。也就是说，如果有一个名为 `shape` 的列，`df.shape` 将返回 `.shape` 属性的行数和列数，而不是预期的 `shape` 列。此外，如果您的列名包含空格或特殊字符，您将无法使用点表示法来选择该列值，而必须使用方括号表示法。

## 1.3.2 子集化行

行可以通过多种方式进行子集化，按行名或行索引。表 1.2 简要概述了各种方法。

### 表 1.2 索引行（和/或列）的不同方法ᵃ

| 子集化属性 | 描述 |
| --- | --- |
| .loc[] | 基于索引标签（行名）进行子集化 |
| .iloc[] | 基于行索引（行号）进行子集化 |
| .ix[]（在 Pandas v0.20 中不再有效） | 基于索引标签或行索引进行子集化 |

> ᵃ Pandas 不再支持使用 .ix[] 进行数据子集化。.ix[] 被移除的原因是它会首先匹配索引标签，如果未找到该值，则会匹配索引位置。这种双重子集化行为不明确，并且可能存在问题，因为您并不总是知道它是如何子集化您的行的。

### 1.3.2.1 按索引标签子集化行 - .loc[]

让我们看一下我们的 gapminder 数据：

```python
print(df)
```

```
      country continent  year  lifeExp         pop   gdpPercap
0  Afghanistan      Asia  1952   28.801     8425333  779.445314
1  Afghanistan      Asia  1957   30.332     9240934  820.853030
2  Afghanistan      Asia  1962   31.997    10267083  853.100710
3  Afghanistan      Asia  1967   34.020    11537966  836.197138
4  Afghanistan      Asia  1972   36.088    13079460  739.981106
...         ...       ...   ...      ...         ...         ...
1699    Zimbabwe    Africa  1987   62.351     9216418  706.157306
1700    Zimbabwe    Africa  1992   60.377    10704340  693.420786
1701    Zimbabwe    Africa  1997   46.809    11404948  792.449960
1702    Zimbabwe    Africa  2002   39.989    11926563  672.038623
1703    Zimbabwe    Africa  2007   43.487    12311143  469.709298

[1704 rows x 6 columns]
```

我们可以看到在打印的 DataFrame 左侧，看起来像是行号。这列没有标题的值就是 DataFrame 的“索引”标签。可以把它想象成列名，但是是针对行的。默认情况下，Pandas 会用行号填充索引标签（注意它从 0 开始计数）。行索引标签不是行号的一个常见例子是当我们处理时间序列数据时。在这种情况下，索引标签将是时间戳，但目前，我们将保留默认的行号值。
我们可以使用 DataFrame 上的 `.loc[]` 访问器属性来基于索引标签子集化行。

```python
# 获取第一行
# Python 从 0 开始计数
print(df.loc[0])
```

## 第1章 Pandas DataFrame 基础

country Afghanistan
continent Asia
year 1952
lifeExp 28.801
pop 8425333
gdpPercap 779.445314
Name: 0, dtype: object

```python
# 获取第100行
# Python从0开始计数
print(df.loc[99])
```

country Bangladesh
continent Asia
year 1967
lifeExp 43.453
pop 62821884
gdpPercap 721.186086
Name: 99, dtype: object

```python
# 获取最后一行
# 这会导致错误
print(df.loc[-1])
```

KeyError: -1

请注意，将 -1 传递给 `.loc[]` 会导致错误，因为它实际上是在查找行索引标签（即行号）-1，而这个标签在我们的示例 DataFrame 中并不存在。相反，我们可以使用一些 Python 代码来计算总行数，然后将该值传递给 `.loc[]`。

```python
# 正确地获取最后一行

# 使用 shape 给出的第一个值来获取行数
number_of_rows = df.shape[0]

# 从该值中减去1，因为我们想要最后一个索引值
last_row_index = number_of_rows - 1

# 最后使用最后一行的索引进行子集选择
print(df.loc[last_row_index])
```

country Zimbabwe
continent Africa
year 2007
lifeExp 43.487
pop 12311143
gdpPercap 469.709298
Name: 1703, dtype: object

或者使用 `.tail()` 方法来返回最后 n=1 行，而不是默认的 5 行。

```python
# 实现目标的方法有很多种
print(df.tail(n=1))
```

```
        country continent  year  lifeExp       pop  gdpPercap
1703  Zimbabwe    Africa  2007   43.487  12311143  469.709298
```

请注意，使用 `.tail()` 和 `.loc[]` 打印出的结果格式不同。让我们看看使用这些方法时返回的数据类型。

```python
# 以不同方式获取最后一行数据
subset_loc = df.loc[0]
subset_head = df.head(n=1)
```

```python
# 使用 loc 获取1行的类型
print(type(subset_loc))
```

```
<class 'pandas.core.series.Series'>
```

```python
# 使用 head 获取1行的类型
print(type(subset_head))
```

```
<class 'pandas.core.frame.DataFrame'>
```

在本章开头，我们提到 Pandas 为 Python 引入了两种新的数据类型：Series 和 DataFrame。根据我们使用的方法以及返回的行数，Pandas 会返回不同的对象。对象打印到屏幕的方式可以作为其类型的指示，但最好始终使用 `type()` 函数来确认。我们将在第2章中更详细地介绍这些对象。

### 1.3.2.2 选择多行

与列类似，我们可以筛选多行。

```python
print(df.loc[[0, 99, 999]])
```

```
        country continent  year  lifeExp       pop  gdpPercap
0   Afghanistan      Asia  1952   28.801   8425333  779.445314
99    Bangladesh      Asia  1967   43.453  62821884  721.186086
999     Mongolia      Asia  1967   51.253   1149500 1226.041130
```

### 1.3.3 按行号选择行：.iloc[]

`.iloc[]` 的功能与 `.loc[]` 相同，但用于按行索引号进行选择。在我们当前的示例中，`.iloc[]` 和 `.loc[]` 的行为完全相同，因为索引标签就是行号。但是，请记住，索引标签不一定必须是行号。

```python
# 获取第2行
print(df.iloc[1])
```

country Afghanistan
continent Asia
year 1957
lifeExp 30.332
pop 9240934
gdpPercap 820.85303
Name: 1, dtype: object

```python
# 获取第100行
print(df.iloc[99])
```

country Bangladesh
continent Asia
year 1967
lifeExp 43.453
pop 62821884
gdpPercap 721.186086
Name: 99, dtype: object

请注意，当我们选择索引 1 时，我们实际上得到的是第二行，而不是第一行。这遵循了 Python 的零索引行为，意味着容器的第一个项目是索引 0（即容器的第0个项目）。关于这种行为的更多细节，请参见附录 F、附录 I 和附录 M。

使用 `.iloc[]`，我们可以传入 -1 来获取最后一行——这是使用 `.loc[]` 无法做到的。

```python
# 使用 -1 获取最后一行
print(df.iloc[-1])
```

country Zimbabwe
continent Africa
year 2007
lifeExp 43.487
pop 12311143
gdpPercap 469.709298
Name: 1703, dtype: object

就像之前一样，我们可以传入一个整数列表来获取多行。

```python
# 获取第1、100和1000行
print(df.iloc[[0, 99, 999]])
```

| | country | continent | year | lifeExp | pop | gdpPercap |
|---|---|---|---|---|---|---|
| 0 | Afghanistan | Asia | 1952 | 28.801 | 8425333 | 779.445314 |
| 99 | Bangladesh | Asia | 1967 | 43.453 | 62821884 | 721.186086 |
| 999 | Mongolia | Asia | 1967 | 51.253 | 1149500 | 1226.041130 |

### 1.3.4 混合使用

我们可以使用 `.loc[]` 和 `.iloc[]` 来获取行、列或两者的子集。`.loc[]` 和 `.iloc[]` 的通用语法使用方括号和逗号。逗号左边的部分是要选择的行值；逗号右边的部分是要选择的列值。即 `df.loc[[行], [列]]` 或 `df.iloc[[行], [列]]`。

#### 1.3.4.1 选择列

如果我们想使用这些技术仅选择列，我们必须使用 Python 的切片语法（附录 I）。我们需要这样做是因为，如果我们选择列，我们是在获取指定列的所有行。因此，我们需要一种方法来捕获所有行。

Python 切片语法使用冒号 `:`。如果我们只有一个冒号，它会“切片”（即获取）该轴上的所有值。因此，如果我们只想使用 `.loc[]` 或 `.iloc[]` 语法获取第一列，我们可以写 `df.loc[:, [列]]` 来选择列。

```python
# 使用 loc 选择列
# 注意冒号的位置
# 它用于选择所有行
subset = df.loc[:, ['year', 'pop']]
print(subset)
```

```
      year       pop
0    1952   8425333
1    1957   9240934
2    1962  10267083
3    1967  11537966
4    1972  13079460
...        ...       ...
1699 1987   9216418
1700 1992  10704340
1701 1997  11404948
1702 2002  11926563
1703 2007  12311143

[1704 rows x 2 columns]
```

```python
# 使用 iloc 选择列
# iloc 允许我们使用整数
# -1 将选择最后一列
subset = df.iloc[:, [2, 4, -1]]
print(subset)
```

```
      year       pop  gdpPercap
0    1952   8425333  779.445314
1    1957   9240934  820.853030
2    1962  10267083  853.100710
3    1967  11537966  836.197138
4    1972  13079460  739.981106
...        ...        ...
1699 1987  9216418  706.157306
1700 1992  10704340  693.420786
1701 1997  11404948  792.449960
1702 2002  11926563  672.038623
1703 2007  12311143  469.709298

[1704 rows x 3 columns]
```

如果我们没有正确指定 `.loc[]` 或 `iloc[]`，将会得到错误。

```python
# 使用 loc 选择列
# 但传入了整数值
# 这会导致错误
subset = df.loc[:, [2, 4, -1]]
print(subset)
```

KeyError: "None of [Int64Index([2, 4, -1], dtype='int64')] are in the [columns]"

```python
# 使用 iloc 选择列
# 但传入了索引名称
# 这会导致错误
subset = df.iloc[:, ['year', 'pop']]
print(subset)
```

IndexError: .iloc requires numeric indexers, got ['year' 'pop']

#### 1.3.4.2 使用 range() 进行选择

你可以使用内置的 `range()` 函数在 Python 中创建一个值范围。这样你可以指定起始值和结束值，Python 会自动创建它们之间的值范围。默认情况下，会创建起始值和结束值之间的每个值（左闭右开；参见附录 I），除非你指定了步长（附录 I 和附录 M）。在 Python 3 中，`range()` 函数返回一个生成器。生成器就像一个一次性列表；使用一次后就会消失。这主要是为了节省系统资源。有关生成器的更多信息，请参见附录 M。

我们在第 1.3.4.1 节中看到，如何使用整数列表来选择列。由于 `range()` 返回一个生成器，我们必须先将生成器转换为列表。

```python
# 创建一个从0到4（包含）的整数范围
small_range = list(range(5))
print(small_range)
```

```
[0, 1, 2, 3, 4]
```

```python
# 使用该范围选择数据框的列
subset = df.iloc[:, small_range]
print(subset)
```

```
      country continent  year  lifeExp       pop
0  Afghanistan      Asia  1952   28.801   8425333
1  Afghanistan      Asia  1957   30.332   9240934
2  Afghanistan      Asia  1962   31.997  10267083
3  Afghanistan      Asia  1967   34.020  11537966
4  Afghanistan      Asia  1972   36.088  13079460
...        ...       ...     ...       ...       ...
1699    Zimbabwe    Africa  1987   62.351   9216418
1700    Zimbabwe    Africa  1992   60.377  10704340
1701    Zimbabwe    Africa  1997   46.809  11404948
1702    Zimbabwe    Africa  2002   39.989  11926563
1703    Zimbabwe    Africa  2007   43.487  12311143

[1704 rows x 5 columns]
```

请注意，当调用 `list(range(5))` 时，返回五个整数：0 – 4。

```python
# 创建一个从3到5（包含）的范围
small_range = list(range(3, 6))
print(small_range)
```

```
[3, 4, 5]
```

```python
subset = df.iloc[:, small_range]
print(subset)
```

```
   lifeExp       pop  gdpPercap
0   28.801   8425333  779.445314
1   30.332   9240934  820.853030
2   31.997  10267083  853.100710
3   34.020  11537966  836.197138
4   36.088  13079460  739.981106
...       ...        ...
1699  62.351   9216418  706.157306
1700  60.377  10704340  693.420786
1701  46.809  11404948  792.449960
1702  39.989  11926563  672.038623
1703  43.487  12311143  469.709298

[1704 rows x 3 columns]
```

> **问题**
> 当你指定的 `range()` 超出你拥有的列数时会发生什么？

再次注意，值的指定方式使得范围是左闭右开的。

## 第1章 Pandas DataFrame 基础

我们还可以向 `range` 传入第三个参数 `step`，它允许我们改变起始值和结束值之间的递增方式（默认为 `step=1`）。

```python
# 创建一个从0到5（包含）的范围，每隔一个整数取一个值
small_range = list(range(0, 6, 2))
subset = df.iloc[:, small_range]
print(subset)
```

```
        country  year       pop
0   Afghanistan  1952   8425333
1   Afghanistan  1957   9240934
2   Afghanistan  1962  10267083
3   Afghanistan  1967  11537966
4   Afghanistan  1972  13079460
...         ...   ...        ...
1699    Zimbabwe  1987   9216418
1700    Zimbabwe  1992  10704340
1701    Zimbabwe  1997  11404948
1702    Zimbabwe  2002  11926563
1703    Zimbabwe  2007  12311143

[1704 rows x 3 columns]
```

将生成器转换为列表有点麻烦；我们可以使用 Python 的切片语法来解决这个问题。

### 1.3.4.3 使用切片进行子集选择

Python 的切片语法 `:` 与 `range()` 函数类似。它不是用逗号分隔的指定起始、停止和步长值的函数，而是用冒号 `:` 分隔这些值。

如果你理解了之前 `range()` 函数的工作原理，那么切片可以看作是同一功能的简写。

`range()` 函数可用于创建一个生成器，该生成器也可以转换为值列表。冒号语法 `:` 仅在方括号 `[ ]` 切片和子集选择的上下文中有意义；它本身没有固有的含义。

以下是我们数据集的列。

```python
print(df.columns)
```

```
Index(['country', 'continent', 'year', 'lifeExp', 'pop',
       'gdpPercap'],
      dtype='object')
```

看看 `range()` 和 `:` 是如何用于切片我们的数据的。

```python
small_range = list(range(3))
subset = df.iloc[:, small_range]
print(subset)
```

```
   country continent  year
0  Afghanistan     Asia  1952
1  Afghanistan     Asia  1957
2  Afghanistan     Asia  1962
3  Afghanistan     Asia  1967
4  Afghanistan     Asia  1972
...        ...      ...   ...
1699    Zimbabwe   Africa  1987
1700    Zimbabwe   Africa  1992
1701    Zimbabwe   Africa  1997
1702    Zimbabwe   Africa  2002
1703    Zimbabwe   Africa  2007

[1704 rows x 3 columns]
```

```python
# 切片前3列
subset = df.iloc[:, :3]
print(subset)
```

```
   country continent  year
0  Afghanistan     Asia  1952
1  Afghanistan     Asia  1957
2  Afghanistan     Asia  1962
3  Afghanistan     Asia  1967
4  Afghanistan     Asia  1972
...        ...      ...   ...
1699    Zimbabwe   Africa  1987
1700    Zimbabwe   Africa  1992
1701    Zimbabwe   Africa  1997
1702    Zimbabwe   Africa  2002
1703    Zimbabwe   Africa  2007

[1704 rows x 3 columns]
```

```python
small_range = list(range(3, 6))
subset = df.iloc[:, small_range]
print(subset)
```

```
   lifeExp       pop   gdpPercap
0   28.801   8425333  779.445314
1   30.332   9240934  820.853030
2   31.997  10267083  853.100710
3   34.020  11537966  836.197138
4   36.088  13079460  739.981106
...     ...       ...         ...
1699   62.351   9216418  706.157306
1700   60.377  10704340  693.420786
1701   46.809  11404948  792.449960
1702   39.989  11926563  672.038623
1703   43.487  12311143  469.709298

[1704 rows x 3 columns]
```

```python
# 切片第3到第5列（包含）
subset = df.iloc[:, 3:6]
print(subset)
```

```
   lifeExp       pop   gdpPercap
0   28.801   8425333  779.445314
1   30.332   9240934  820.853030
2   31.997  10267083  853.100710
3   34.020  11537966  836.197138
4   36.088  13079460  739.981106
...     ...       ...         ...
1699   62.351   9216418  706.157306
1700   60.377  10704340  693.420786
1701   46.809  11404948  792.449960
1702   39.989  11926563  672.038623
1703   43.487  12311143  469.709298

[1704 rows x 3 columns]
```

```python
small_range = list(range(0, 6, 2))
subset = df.iloc[:, small_range]
print(subset)
```

```
   country  year       pop
0  Afghanistan  1952   8425333
1  Afghanistan  1957   9240934
2  Afghanistan  1962  10267083
3  Afghanistan  1967  11537966
4  Afghanistan  1972  13079460
...        ...   ...        ...
1699    Zimbabwe  1987   9216418
1700    Zimbabwe  1992  10704340
1701    Zimbabwe  1997  11404948
1702    Zimbabwe  2002  11926563
1703    Zimbabwe  2007  12311143

[1704 rows x 3 columns]
```

```python
# 切片每隔一列
subset = df.iloc[:, 0:6:2]
print(subset)
```

```
   country  year       pop
0  Afghanistan  1952   8425333
1  Afghanistan  1957   9240934
2  Afghanistan  1962  10267083
3  Afghanistan  1967  11537966
4  Afghanistan  1972  13079460
...        ...   ...        ...
1699    Zimbabwe  1987   9216418
1700    Zimbabwe  1992  10704340
1701    Zimbabwe  1997  11404948
1702    Zimbabwe  2002  11926563
1703    Zimbabwe  2007  12311143

[1704 rows x 3 columns]
```

> **问题**
> 如果你使用带有两个冒号的切片方法，但省略一个值会发生什么？例如：
> - `df.iloc[:, 0:6:]`
> - `df.iloc[:, 0::2]`
> - `df.iloc[:, :6:2]`
> - `df.iloc[:, ::2]`
> - `df.iloc[:, ::]`

### 1.3.5 子集选择行和列

当仅在 `.loc[]` 和 `.iloc[]` 中逗号左侧使用冒号 `:` 时，我们选择数据框中的所有行（即，我们切片数据框第一个轴上的所有值）。但是，如果我们想选择特定的行以及特定的列，我们可以选择在逗号左侧放置值。

```python
# 使用 loc
print(df.loc[42, 'country'])
```

```
Angola
```

```python
# 使用 iloc
print(df.iloc[42, 0])
```

```
Angola
```

请确保不要混淆 `.loc[]` 和 `.iloc[]` 之间的区别。

```python
# 会导致错误
print(df.loc[42, 0])
```

```
KeyError: 0
```

#### 1.3.5.1 子集选择多行和多列

我们可以将行和列子集选择语法与多行和多列子集选择语法结合起来，以获得数据的各种切片。

```python
# 获取第1、100和1000行
# 从第1、4和6列
# 注意我们希望获取的列是：
# country, lifeExp, 和 gdpPercap
print(df.iloc[[0, 99, 999], [0, 3, 5]])
```

| | country | lifeExp | gdpPercap |
|---|---|---|---|
| 0 | Afghanistan | 28.801 | 779.445314 |
| 99 | Bangladesh | 43.453 | 721.186086 |
| 999 | Mongolia | 51.253 | 1226.041130 |

在我自己的工作中，我尽量在子集选择数据时传入实际的列名（即，我尽量多使用 `.loc[]`）。这种方法使代码更具可读性，因为你不需要查看列名向量就知道调用了哪个索引。此外，如果列顺序发生更改，使用绝对索引可能会导致问题。这只是一个通用的经验法则，因为会有例外情况，其中使用索引位置是更好的选择（例如，在第6章中连接数据）。

```python
# 如果我们直接使用列名，
# 会使代码更容易阅读
# 注意现在我们必须使用 loc，而不是 iloc
print(df.loc[[0, 99, 999], ['country', 'lifeExp', 'gdpPercap']])
```

| | country | lifeExp | gdpPercap |
|---|---|---|---|
| 0 | Afghanistan | 28.801 | 779.445314 |
| 99 | Bangladesh | 43.453 | 721.186086 |
| 999 | Mongolia | 51.253 | 1226.041130 |

> **重要提示**
> 请记住，你可以在 `.loc[]` 和 `.iloc[]` 属性的行部分使用切片语法。注意这两个属性选择值的方式有何不同：`.loc[]` 匹配命名值，而 `.iloc[]` 按位置切片。
> 下面的结果略有不同，正是由于这个原因。

```python
print(df.loc[10:13, :])
```

| | country | continent | year | lifeExp | pop | gdpPercap |
|---|---|---|---|---|---|---|
| 10 | Afghanistan | Asia | 2002 | 42.129 | 25268405 | 726.734055 |
| 11 | Afghanistan | Asia | 2007 | 43.828 | 31889923 | 974.580338 |
| 12 | Albania | Europe | 1952 | 55.230 | 1282697 | 1601.056136 |
| 13 | Albania | Europe | 1957 | 59.280 | 1476505 | 1942.284244 |

```python
print(df.iloc[10:13, :])
```

```
   country continent  year  lifeExp       pop   gdpPercap
10  Afghanistan     Asia  2002   42.129  25268405  726.734055
11  Afghanistan     Asia  2007   43.828  31889923  974.580338
12      Albania   Europe  1952   55.230   1282697  1601.056136
```

关于 Python 中切片工作原理的更多细节在附录 I 中描述。

## 1.4 分组和聚合计算

如果你使用过其他 Python 库或编程语言，你会知道许多基本的统计计算要么随库提供，要么内置于语言中。让我们再次查看我们的 Gapminder 数据。

```python
print(df)
```

```
      country continent  year  lifeExp       pop   gdpPercap
0  Afghanistan      Asia  1952   28.801   8425333  779.445314
1  Afghanistan      Asia  1957   30.332   9240934  820.853030
2  Afghanistan      Asia  1962   31.997  10267083  853.100710
3  Afghanistan      Asia  1967   34.020  11537966  836.197138
4  Afghanistan      Asia  1972   36.088  13079460  739.981106
...        ...      ...   ...      ...       ...         ...
1699    Zimbabwe   Africa  1987   62.351   9216418  706.157306
1700    Zimbabwe   Africa  1992   60.377  10704340  693.420786
1701    Zimbabwe   Africa  1997   46.809  11404948  792.449960
1702    Zimbabwe   Africa  2002   39.989  11926563  672.038623
1703    Zimbabwe   Africa  2007   43.487  12311143  469.709298

[1704 rows x 6 columns]
```

我们可以问自己几个初步问题：

- 对于数据中的每一年，平均预期寿命是多少？平均预期寿命、人口和 GDP 是多少？
- 如果我们按洲对数据进行分层并执行相同的计算会怎样？
- 每个洲列出了多少个国家？

### 1.4.1 分组均值

要回答刚才提出的问题，我们需要执行分组（即聚合）计算。换句话说，我们需要执行一个计算，无论是平均值还是频率计数，但将其应用于变量的每个子集。另一种思考分组计算的方式是将其视为一个拆分-应用-合并的过程。我们首先将数据拆分成不同的部分，然后对我们选择的每个拆分部分应用一个函数（或计算）

## 第一章 Pandas DataFrame 基础

部分，最后将所有单独的拆分计算合并到一个数据框中。我们通过在数据框上使用 `.groupby()` 方法来完成分组（即聚合）计算。分组计算将在第8章进一步讨论。

```python
# 对于数据中的每一年，平均预期寿命是多少？
# 要回答这个问题，我们需要：
# 1. 按年份将数据拆分成部分
# 2. 获取 'lifeExp' 列
# 3. 计算平均值
print(df.groupby('year')['lifeExp'].mean())
```

```
year
1952    49.057620
1957    51.507401
1962    53.609249
1967    55.678290
1972    57.647386
        ...
1987    63.212613
1992    64.160338
1997    65.014676
2002    65.694923
2007    67.007423
Name: lifeExp, Length: 12, dtype: float64
```

让我们解析一下本例中使用的语句。我们首先创建一个分组对象。

```python
# 按年份创建分组对象
grouped_year_df = df.groupby('year')
print(type(grouped_year_df))
```

```
<class 'pandas.core.groupby.generic.DataFrameGroupBy'>
```

如果我们打印分组后的数据框，Pandas 将只返回内存位置。

```python
print(grouped_year_df)
```

```
<pandas.core.groupby.generic.DataFrameGroupBy object at 0x15fdb7df0>
```

从分组数据中，我们可以选择感兴趣的列来进行计算。对于我们的问题，就是 lifeExp 列。我们可以使用第 1.3.1 节中描述的子集选择方法。

```python
grouped_year_df_lifeExp = grouped_year_df['lifeExp']
print(type(grouped_year_df_lifeExp))
```

```
<class 'pandas.core.groupby.generic.SeriesGroupBy'>
```

```python
print(grouped_year_df_lifeExp)
```

```
<pandas.core.groupby.generic.SeriesGroupBy object at 0x106c55ae0>
```

请注意，我们现在得到的是一个序列（因为我们只请求了一列），并且序列的内容是分组的（在我们的例子中是按年份分组）。
最后，我们知道 lifeExp 列的类型是 float64。我们可以对数字向量执行的一个操作是计算平均值，以得到我们最终期望的结果。

```python
mean_lifeExp_by_year = grouped_year_df_lifeExp.mean()
print(mean_lifeExp_by_year)
```

```
year
1952    49.057620
1957    51.507401
1962    53.609249
1967    55.678290
1972    57.647386
        ...
1987    63.212613
1992    64.160338
1997    65.014676
2002    65.694923
2007    67.007423
Name: lifeExp, Length: 12, dtype: float64
```

我们可以对人口和 GDP 执行类似的计算，因为它们的类型分别是 int64 和 float64。但是，如果我们想按多个变量对数据进行分组和分层呢？如果我们想对多个列执行相同的计算呢？我们可以通过使用列表来扩展本章前面的内容！

```python
# 反斜杠允许我们将一行长的 Python 代码
# 拆分成多行
# df.groupby(['year', 'continent'])[['lifeExp', 'gdpPercap']].mean()
# 等同于
multi_group_var = (
    df
    .groupby(['year', 'continent'])
    [['lifeExp', 'gdpPercap']]
    .mean()
)
```

```python
# 查看前 10 行
print(multi_group_var)
```

```
                lifeExp      gdpPercap
year continent                      
1952 Africa     39.135500   1252.572466
     Americas   53.279840   4079.062552
     Asia       46.314394   5195.484004
     Europe     64.408500   5661.057435
     Oceania    69.255000  10298.085650
...
2007 Africa     54.806038   3089.032605
     Americas  73.608120  11003.031625
     Asia      70.728485  12473.026870
     Europe    77.648600  25054.481636
     Oceania   80.719500  29810.188275

[60 rows x 2 columns]
```

我们也可以使用圆括号 `( )` 进行“方法链式调用”（关于这种表示法的更多信息，请参见附录 D.1）。

```python
# 我们也可以将整个语句
# 用圆括号括起来
# 每个 .method() 放在新行上
# 这是编写“方法链式调用”的首选风格
multi_group_var = (
    df
    .groupby(['year', 'continent'])
    [['lifeExp', 'gdpPercap']]
    .mean()
)
```

输出数据按年份和洲分组。对于每个年份-洲对，我们计算了平均预期寿命和平均 GDP。数据的打印方式也略有不同。请注意，年份和洲的列名与预期寿命和 GDP 的列名不在同一行。年份和洲的行索引之间存在某种层次结构。我们将在第 8.5 节更详细地讨论如何处理这类数据。
如果你需要“扁平化”数据框，可以使用 `.reset_index()` 方法。

```python
flat = multi_group_var.reset_index()
print(flat)
```

```
   year continent    lifeExp     gdpPercap
0  1952    Africa  39.135500   1252.572466
1  1952  Americas  53.279840   4079.062552
2  1952      Asia  46.314394   5195.484004
3  1952    Europe  64.408500   5661.057435
4  1952   Oceania  69.255000  10298.085650
...
55 2007    Africa  54.806038   3089.032605
56 2007  Americas  73.608120  11003.031625
57 2007      Asia  70.728485  12473.026870
58 2007    Europe  77.648600  25054.481636
59 2007   Oceania  80.719500  29810.188275

[60 rows x 4 columns]
```

> **问题**
> 我们用来分组数据的列表顺序重要吗？

## 1.4.2 分组频率计数

另一个常见的数据相关任务是计算频率。我们可以分别使用 `.nunique()` 和 `.value_counts()` 方法来获取 Pandas 序列中唯一值的计数和频率计数。

```python
# 使用 nunique（唯一数量）
# 来计算序列中唯一值的数量
print(df.groupby('continent')['country'].nunique())
```

```
continent
Africa      52
Americas    25
Asia        33
Europe      30
Oceania      2
Name: country, dtype: int64
```

> **问题**
> 如果你使用 `.value_counts()` 而不是 `.nunique()`，你会得到什么？

## 1.5 基本绘图

可视化在数据处理的几乎每一步都极其重要。它们帮助我们在理解和清理数据时识别数据中的趋势，并帮助我们传达最终发现。关于可视化和绘图的更多信息在第 3 章中描述。
让我们再次查看世界人口的年度预期寿命。

```python
global_yearly_life_expectancy = df.groupby('year')['lifeExp'].mean()
print(global_yearly_life_expectancy)
```

```
year
1952    49.057620
1957    51.507401
1962    53.609249
1967    55.678290
1972    57.647386
        ...
1987    63.212613
1992    64.160338
1997    65.014676
2002    65.694923
2007    67.007423
Name: lifeExp, Length: 12, dtype: float64
```

我们可以使用 Pandas 创建一些基本图表，如图 1.1 所示。关于绘图的更多信息在第 3 章中介绍。

```python
# matplotlib 是默认的绘图库
# 我们需要先导入
import matplotlib.pyplot as plt

# 使用数据框的 .plot() 方法
global_yearly_life_expectancy.plot()

# 显示图表
plt.show()
```

![](img/6e628ac1c086fd818d183bb19f05be65_68_0.png)

## 结论

本章解释了如何加载一个简单的数据集并开始查看特定的观察值。一开始这样查看观察值可能看起来很乏味，特别是如果你已经熟悉使用电子表格程序。请记住，进行数据分析的目标是产生可重复的结果，而不是重复执行重复性任务，并且能够根据需要组合多个数据源。脚本语言为你提供了这种能力和灵活性。

在此过程中，你了解了 Python 提供的一些基本编程能力和数据结构。你还接触到了获取聚合统计信息和绘图的快速方法。下一章将更详细地介绍 Pandas 的 `DataFrame` 和 `Series` 对象，以及你可以用来子集化和可视化数据的其他方法。

当你阅读本书时，如果遇到不熟悉的概念或数据结构，请查看各个附录以获取更多信息。Python 的许多基本编程特性都在附录中有所介绍。

## Pandas 数据结构基础

第1章介绍了 Pandas 的 DataFrame 和 Series 对象。这些数据结构类似于 Python 的原始数据容器（列表和字典），用于索引和标记，但具有额外的功能，使数据处理更加便捷。

## 学习目标

本章的概念图可在图 A.2 中找到。

- 使用函数创建和加载手动数据
- 描述 Series 对象
- 描述 DataFrame 对象
- 识别 Series 对象的基本操作
- 识别 DataFrame 对象的基本操作
- 执行条件子集选择、花式切片和索引
- 使用方法保存数据

### 2.1 创建你自己的数据

无论你是手动输入数据还是创建一个小型测试示例，知道如何在不从文件加载数据的情况下创建 DataFrame 都是一项有用的技能。当你在 StackOverflow 上询问关于错误的问题时，这尤其有帮助。

#### 2.1.1 创建 Series

Pandas Series 是一个一维容器（即 Python 可迭代对象），类似于内置的 Python 列表。它是表示 DataFrame 每一列的数据类型。表 1.1 列出了 Pandas DataFrame 列可能的数据类型。DataFrame 列中的每个值必须以相同的数据类型存储。例如，如果一列包含数字 1 和字母序列（即字符串）"pizza"，则该列的整个数据类型将是字符串（Pandas 将其称为 object 数据类型）。

由于 DataFrame 可以被视为 Series 对象的字典，其中每个键是列名，值是 Series，我们可以得出结论：Series 与 Python 列表非常相似，只是每个元素必须是相同的数据类型。使用过 numpy 库的人会意识到这与 ndarray 表现的行为相同。

创建 Series 最简单的方法是传入一个 Python 列表。如果我们传入一个混合类型的列表，将使用两者最常见的表示形式。通常数据类型将是 object。

```python
import pandas as pd

s = pd.Series(['banana', 42])
print(s)
```

```
0    banana
1        42
dtype: object
```

注意，"行号"显示在 Series 的左侧。这实际上是 Series 的索引。它类似于我们在第 1.3.2 节中看到的 DataFrame 的行名和行索引。这意味着我们实际上可以为 Series 中的值分配一个"名称"。

```python
# 手动为 Series 分配索引值
# 通过传入一个 Python 列表
s = pd.Series(
    data=["Wes McKinney", "Creator of Pandas"],
    index=["Person", "Who"],
)

print(s)
```

```
Person            Wes McKinney
Who         Creator of Pandas
dtype: object
```

> 问题
- 如果你使用其他 Python 容器，如列表、元组、字典，甚至 numpy 库中的 ndarray，会发生什么？
- 如果你随容器一起传递索引，会发生什么？
- 当你使用字典时，传递索引会覆盖索引吗？还是会对值进行排序？

#### 2.1.2 创建 DataFrame

如第 1 章所述，DataFrame 可以被视为 Series 对象的字典。这就是为什么字典是创建 DataFrame 最常见的方法。键代表列名，值是列的内容。

```python
scientists = pd.DataFrame(
    {
        "Name": ["Rosaline Franklin", "William Gosset"],
        "Occupation": ["Chemist", "Statistician"],
        "Born": ["1920-07-25", "1876-06-13"],
        "Died": ["1958-04-16", "1937-10-16"],
        "Age": [37, 61],
    }
)

print(scientists)
```

```
                Name          Occupation        Born        Died  Age
0  Rosaline Franklin          Chemist  1920-07-25  1958-04-16   37
1      William Gosset  Statistician  1876-06-13  1937-10-16   61
```

如果我们查看 DataFrame¹ 的文档，我们可以看到可以使用 `columns` 参数或指定列顺序。如果我们想使用 name 列作为行索引，可以使用 `index` 参数。

```python
scientists = pd.DataFrame(
    data={
        "Occupation": ["Chemist", "Statistician"],
        "Born": ["1920-07-25", "1876-06-13"],
        "Died": ["1958-04-16", "1937-10-16"],
        "Age": [37, 61],
    },
    index=["Rosaline Franklin", "William Gosset"],
    columns=["Occupation", "Born", "Died", "Age"],
)
print(scientists)
```

```
                   Occupation        Born        Died  Age
Rosaline Franklin          Chemist  1920-07-25  1958-04-16   37
William Gosset      Statistician  1876-06-13  1937-10-16   61
```

### 2.2 Series

在第 1.3.2.1 节中，我们看到了切片方法如何影响结果的类型。如果我们使用 `.loc[]` 来子集选择 scientists DataFrame 的第一行，我们将得到一个 Series 对象。
首先，让我们重新创建我们的示例 DataFrame。

```python
# 创建我们的示例 DataFrame
# 带有行索引标签
scientists = pd.DataFrame(
    data={
        "Occupation": ["Chemist", "Statistician"],
        "Born": ["1920-07-25", "1876-06-13"],
        "Died": ["1958-04-16", "1937-10-16"],
        "Age": [37, 61],
    },
    index=["Rosaline Franklin", "William Gosset"],
    columns=["Occupation", "Born", "Died", "Age"],
)

print(scientists)
```

| | Occupation | Born | Died | Age |
|---|---|---|---|---|
| Rosaline Franklin | Chemist | 1920-07-25 | 1958-04-16 | 37 |
| William Gosset | Statistician | 1876-06-13 | 1937-10-16 | 61 |

通过行索引标签选择一位科学家。

```python
# 通过行索引标签选择
first_row = scientists.loc['William Gosset']
print(type(first_row))
```

```
<class 'pandas.core.series.Series'>
```

```python
print(first_row)
```

```
Occupation    Statistician
Born          1876-06-13
Died          1937-10-16
Age                    61
Name: William Gosset, dtype: object
```

当 Series 被打印（即字符串表示）时，索引作为第一个"列"打印，值作为第二个"列"打印。Series 对象有许多相关的属性和方法。² 两个属性示例是 `.index` 和 `.values`。

```python
print(first_row.index)
```

```
Index(['Occupation', 'Born', 'Died', 'Age'], dtype='object')
```

```python
print(first_row.values)
```

```
['Statistician' '1876-06-13' '1937-10-16' 61]
```

表 2.1 Series 中的一些属性

| Series 属性 | 描述 |
| :--- | :--- |
| .loc | 使用索引值进行子集选择 |
| .iloc | 使用索引位置进行子集选择 |
| .dtype 或 dtypes | Series 内容的类型 |
| .T | Series 的转置 |
| .shape | 数据的维度 |
| .size | Series 中的元素数量 |
| .values | Series 的 ndarray 或类 ndarray |

Series 方法的一个示例是 `.keys()`，它是 `.index` 属性的别名。

```python
print(first_row.keys())
```

```
Index(['Occupation', 'Born', 'Died', 'Age'], dtype='object')
```

到现在为止，你可能对 `.index`、`.values` 和 `.keys()` 的语法有疑问。关于属性和方法的更多信息可以在附录 P 关于类的部分找到。属性可以被视为对象的特征（在这个例子中，我们的对象是一个 Series）。方法可以被视为在对象上执行的某种计算或操作。`.loc[]` 和 `.iloc[]`（来自第 1.3.2 节）的子集选择语法由所有属性组成。这就是为什么语法不依赖于一组圆括号 `( )`，而是依赖于一组方括号 `[ ]` 进行子集选择。由于 `.keys()` 是一个方法，如果我们想获取第一个键（也是第一个索引），我们将在方法调用后使用方括号。Series 的一些属性列在表 2.1 中。

```python
# 使用属性获取第一个索引
print(first_row.index[0])
```

```
Occupation
```

```python
# 使用方法获取第一个索引
print(first_row.keys()[0])
```

```
Occupation
```

#### 2.2.1 Series 类似于 ndarray

Pandas 中称为 Series 的数据结构与 numpy.ndarray（附录 O）非常相似。因此，许多操作 ndarray 的方法和函数也将操作 Series。Series 有时可能被称为"向量"。

##### 2.2.1.1 Series 方法

让我们首先从我们的 scientists DataFrame 中获取 Age 列的 Series。

```python
# 获取 'Age' 列
ages = scientists['Age']
print(ages)
```

¹ DataFrame 文档：https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html
² Series 文档：https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.html

## 第2章 Pandas数据结构基础

```
Rosaline Franklin    37
William Gosset       61
Name: Age, dtype: int64
```

NumPy是一个科学计算库，通常处理数值向量。由于Series可以被视为numpy.ndarray的扩展，因此属性和方法存在重叠。当我们有一个数字向量时，可以执行一些常见的计算。³

```
# 计算平均值
print(ages.mean())
```

```
49.0
```

```
# 计算最小值
print(ages.min())
```

```
37
```

```
# 计算最大值
print(ages.max())
```

```
61
```

```
# 计算标准差
print(ages.std())
```

```
16.97056274847714
```

`.mean()`、`.min()`、`.max()`和`.std()`也是numpy.ndarray中的方法。⁴ 一些Series方法列于表2.2中。

### 2.2.2 布尔子集：Series

第1章展示了如何使用特定索引来子集化数据。然而，我们很少会知道确切的行或列索引来子集化数据。通常，你是在寻找满足（或不满足）特定计算或观察的值。为了探索这个过程，让我们使用一个更大的数据集。

```
scientists = pd.read_csv('data/scientists.csv')
```

我们刚刚看到了如何计算向量的基本描述性指标。`.describe()`方法可以在一次方法调用中计算多个描述性统计量。

```
ages = scientists['Age']
print(ages)
```

0    37
1    61
2    90
3    66
4    56
5    45
6    41
7    77
Name: Age, dtype: int64

```
# 获取基本统计信息
print(ages.describe())
```

count    8.000000
mean    59.125000
std     18.325918
min     37.000000
25%     44.000000
50%     58.500000
75%     68.750000
max     90.000000
Name: Age, dtype: float64

```
# 所有年龄的平均值
print(ages.mean())
```

59.125

如果我们想通过识别高于平均值的年龄来子集化我们的年龄数据呢？

```
print(ages[ages > ages.mean()])
```

```
1    61
2    90
3    66
7    77
Name: Age, dtype: int64
```

让我们分析一下这个语句，看看`ages > ages.mean()`返回了什么。

```
print(ages > ages.mean())
```

```
0    False
1     True
2     True
3     True
4    False
5    False
6    False
7     True
Name: Age, dtype: bool
```

```
print(type(ages > ages.mean()))
```

```
<class 'pandas.core.series.Series'>
```

这个语句返回一个`.dtype`为bool的Series。换句话说，我们不仅可以使用标签和索引来子集化值，还可以提供一个布尔值向量。Python有许多函数和方法。根据它们的实现方式，它们可能返回标签、索引或布尔值。在学习新方法并寻求将各个部分组合用于工作时，请记住这一点。

如果我们愿意，可以手动提供一个布尔向量来子集化数据。

```
# 获取索引0、1、4、5和7
manual_bool_values = [
    True, # 0
    True, # 1
    False, # 2
    False, # 3
    True, # 4
    True, # 5
    False, # 6
    True, # 7
]
print(ages[manual_bool_values])
```

```
0    37
1    61
4    56
5    45
7    77
Name: Age, dtype: int64
```

### 2.2.3 操作会自动对齐和向量化（广播）

如果你熟悉编程，你可能会觉得奇怪，`ages > ages.mean()`在没有任何for循环（附录J）的情况下返回了一个向量。许多作用于Series（以及DataFrame）的方法是“向量化的”，这意味着它们同时作用于整个向量。这种方法使代码更易于阅读，并且通常有可用的优化来使计算更快。

#### 2.2.3.1 相同长度的向量

如果你在两个相同长度的向量之间执行操作，结果向量将是向量的逐元素计算。

```
print(ages + ages)
```

```
0     74
1    122
2    180
3    132
4    112
5     90
6     82
7    154
Name: Age, dtype: int64
```

```
print(ages * ages)
```

```
0    1369
1    3721
2    8100
3    4356
4    3136
5    2025
6    1681
7    5929
Name: Age, dtype: int64
```

#### 2.2.3.2 与整数（标量）的向量

当你使用标量对向量执行操作时，标量将被循环应用于向量中的所有元素。

```
print(ages + 100)
```

```
0    137
1    161
2    190
3    166
4    156
5    145
6    141
7    177
Name: Age, dtype: int64
```

```
print(ages * 2)
```

```
0     74
1    122
2    180
3    132
4    112
5     90
6     82
7    154
Name: Age, dtype: int64
```

#### 2.2.3.3 不同长度的向量

当你处理不同长度的向量时，行为将取决于向量的`type()`。对于Series，向量将根据索引匹配执行操作。结果向量的其余部分将用“缺失”值填充，用NaN表示，表示“非数字”（第9章）。

这种行为称为广播，在不同语言中有所不同。Pandas中的广播指的是如何在具有不同形状的数组之间计算操作。

```
print(ages + pd.Series([1, 100]))
```

```
0     38.0
1    161.0
2       NaN
3       NaN
4       NaN
5       NaN
6       NaN
7       NaN
dtype: float64
```

对于其他`type()`，形状必须匹配。

```
import numpy as np

# 这将导致错误
print(ages + np.array([1, 100]))
```

```
ValueError: operands could not be broadcast together with shapes (8,) (2,)
```

#### 2.2.3.4 具有公共索引标签的向量（自动对齐）

Pansdas的便利之处在于数据对齐几乎总是自动的。如果可能，执行操作时，数据将始终与索引标签对齐。

```
# 数据中出现的ages
print(ages)
```

```
0    37
1    61
2    90
3    66
4    56
5    45
6    41
7    77
Name: Age, dtype: int64
```

```
rev_ages = ages.sort_index(ascending=False)
print(rev_ages)
```

```
7    77
6    41
5    45
4    56
3    66
2    90
1    61
0    37
Name: Age, dtype: int64
```

如果我们使用`ages`和`rev_ages`执行操作，它仍然会逐元素进行，但向量会在操作执行前先对齐。

```
# 参考输出以显示索引标签对齐
print(ages * 2)
```

```
0     74
1    122
2    180
3    132
4    112
5     90
6     82
7    154
Name: Age, dtype: int64
```

```
# 注意我们如何得到相同的值
# 即使向量是反向的
print(ages + rev_ages)
```

```
0     74
1    122
2    180
3    132
4    112
5     90
6     82
7    154
Name: Age, dtype: int64
```

### 2.3 DataFrame

DataFrame是最常见的Pandas对象。它可以被视为Python存储类似电子表格数据的方式。Series数据结构的许多特性都延续到了DataFrame中。

#### 2.3.1 DataFrame的组成部分

Pandas DataFrame对象有3个主要部分：`.index`、`.columns`和`.values`。它们分别指行名、列名和数据值。

```
scientists.index
```

```
RangeIndex(start=0, stop=8, step=1)
```

```
scientists.columns
```

```
Index(['Name', 'Born', 'Died', 'Age', 'Occupation'], dtype='object')
```

```
scientists.values
```

## 表2.2 可在Series上执行的一些方法

| Series方法 | 描述 |
|---|---|
| .append() | 连接两个或多个Series |
| .corr() | 计算与另一个Series的相关性⁵ |
| .cov() | 计算与另一个Series的协方差⁶ |
| .describe() | 计算摘要统计量⁷ |
| .drop_duplicates() | 返回一个没有重复项的Series |
| .equals() | 判断Series是否具有相同的元素 |
| .get_values() | 获取Series的值；与values属性相同 |
| .hist() | 绘制直方图 |
| .isin() | 检查值是否包含在Series中 |
| .min() | 返回最小值 |
| .max() | 返回最大值 |
| .mean() | 返回算术平均值 |
| .median() | 返回中位数 |
| .mode() | 返回众数 |
| .quantile() | 返回给定分位数的值 |
| .replace() | 用指定值替换Series中的值 |
| .sample() | 从Series中返回随机样本值 |
| .sort_values() | 对值进行排序 |
| .to_frame() | 将Series转换为DataFrame |
| .transpose() | 返回转置 |
| .unique() | 返回一个包含唯一值的numpy.ndarray |

⁵ 缺失值将被自动丢弃。
⁶ 缺失值将被自动丢弃。
⁷ 缺失值将被自动丢弃。

## 2.3.2 布尔子集：DataFrame

正如我们能够使用布尔向量对 Series 进行子集选取一样，我们也可以使用布尔值对 DataFrame 进行子集选取。

```python
# 布尔向量将选取行
print(scientists.loc[scientists['Age'] > scientists['Age'].mean()])
```

| | Name | Born | Died | Age | Occupation |
|---|---|---|---|---|---|
| 1 | William Gosset | 1876-06-13 | 1937-10-16 | 61 | Statistician |
| 2 | Florence Nightingale | 1820-05-12 | 1910-08-13 | 90 | Nurse |
| 3 | Marie Curie | 1867-11-07 | 1934-07-04 | 66 | Chemist |
| 7 | Johann Gauss | 1777-04-30 | 1855-02-23 | 77 | Mathematician |

表 2.3 总结了各种子集选取方法。

### 表 2.3 DataFrame 子集选取方法表

| 语法 | 选取结果 |
|---|---|
| df[column_name] | Series |
| df[[column1, column2, ... ]] | DataFrame |
| df.loc[row_label] | 按行索引标签（行名）选取行 |
| df.loc[[label1, label2, ...]] | 按索引标签选取多行 |
| df.iloc[row_number] | 按行号选取行 |
| df.iloc[[row1, row2, ...]] | 按行号选取多行 |
| df[bool] | 基于布尔值选取行 |
| df[[bool1, bool2, ...]] | 基于布尔值选取多行 |
| df[start:stop:step] | 基于切片表示法选取行 |

## 2.3.3 操作会自动对齐和向量化（广播）

Pandas 支持*广播*，因为 Series 和 DataFrame 对象是建立在 numpy 库之上的。⁸ 广播描述了在类数组对象之间执行操作时发生的情况。这些行为取决于对象的类型、长度以及与对象关联的任何标签。

首先，让我们创建数据框的一个子集。

```python
first_half = scientists[:4]
second_half = scientists[4:]
```

```python
print(first_half)
```

| | Name | Born | Died | Age | Occupation |
|---|---|---|---|---|---|
| 0 | Rosaline Franklin | 1920-07-25 | 1958-04-16 | 37 | Chemist |
| 1 | William Gosset | 1876-06-13 | 1937-10-16 | 61 | Statistician |
| 2 | Florence Nightingale | 1820-05-12 | 1910-08-13 | 90 | Nurse |
| 3 | Marie Curie | 1867-11-07 | 1934-07-04 | 66 | Chemist |

```python
print(second_half)
```

| | Name | Born | Died | Age | Occupation |
|---|---|---|---|---|---|
| 4 | Rachel Carson | 1907-05-27 | 1964-04-14 | 56 | Biologist |
| 5 | John Snow | 1813-03-15 | 1858-06-16 | 45 | Physician |
| 6 | Alan Turing | 1912-06-23 | 1954-06-07 | 41 | Computer Scientist |
| 7 | Johann Gauss | 1777-04-30 | 1855-02-23 | 77 | Mathematician |

当我们对数据框执行一个标量操作时，它会尝试将操作应用于数据框的每个单元格。在这个例子中，数字将乘以 2，字符串将被重复（这是 Python 对字符串的正常行为）。

```python
# 乘以标量
print(scientists * 2)
```

| | Name | Born | Died | Age | Occupation |
|---|---|---|---|---|---|
| 0 | Rosaline FranklinRosaline Franklin | 1920-07-251920-07-25 | 1958-04-161958-04-16 | 74 | ChemistChemist |
| 1 | William GossetWilliam Gosset | 1876-06-131876-06-13 | 1937-10-161937-10-16 | 122 | StatisticianStatistician |
| 2 | Florence NightingaleFlorence Nightingale | 1820-05-121820-05-12 | 1910-08-131910-08-13 | 180 | NurseNurse |
| 3 | Marie CurieMarie Curie | 1867-11-071867-11-07 | 1934-07-041934-07-04 | 132 | ChemistChemist |
| 4 | Rachel CarsonRachel Carson | 1907-05-271907-05-27 | 1964-04-141964-04-14 | 112 | BiologistBiologist |
| 5 | John SnowJohn Snow | 1813-03-151813-03-15 | 1858-06-161858-06-16 | 90 | PhysicianPhysician |
| 6 | Alan TuringAlan Turing | 1912-06-231912-06-23 | 1954-06-071954-06-07 | 82 | Computer ScientistComputer Scientist |
| 7 | Johann GaussJohann Gauss | 1777-04-301777-04-30 | 1855-02-231855-02-23 | 154 | MathematicianMathematician |

如果你的数据框都是数值，并且你想逐单元格地“相加”这些值，你可以使用 `.add()` 方法。自动对齐在第 6 章中会看得更清楚，届时我们将数据框连接在一起。

## 2.4 修改 Series 和 DataFrame

既然我们知道了子集选取和切片数据的各种方法（见表 2.3），我们就应该能够修改我们的数据对象。

### 2.4.1 添加额外的列

Born 和 Died 列的类型是 object，这意味着它们是字符串或字符序列。

```python
print(scientists.dtypes)
```

```
Name          object
Born          object
Died          object
Age            int64
Occupation    object
dtype: object
```

我们可以将字符串转换为适当的 datetime 类型，以便执行常见的日期和时间操作（例如，计算日期之间的差异或计算一个人的年龄）。如果你有一个特定格式的日期，可以提供自己的格式。格式变量的列表可以在 Python datetime 模块文档中找到。⁹ 更多关于 datetime 的示例可以在第 12 章中找到。我们日期的格式看起来像“YYYY-MM-DD”，所以我们可以使用 `%Y-%m-%d` 格式。

```python
# 将 'Born' 列格式化为 datetime
born_datetime = pd.to_datetime(scientists['Born'], format='%Y-%m-%d')
print(born_datetime)
```

> 9. datetime 模块文档：https://docs.python.org/3.10/library/datetime.html#strftime-and-strptime-behavior

```
0   1920-07-25
1   1876-06-13
2   1820-05-12
3   1867-11-07
4   1907-05-27
5   1813-03-15
6   1912-06-23
7   1777-04-30
Name: Born, dtype: datetime64[ns]
```

```python
# 将 'Died' 列格式化为 datetime
died_datetime = pd.to_datetime(scientists['Died'], format='%Y-%m-%d')
```

如果我们愿意，可以创建一组新列，其中包含对象（字符串）日期的 datetime 表示。下面的例子使用了 Python 的多重赋值语法（附录 N）。

```python
scientists['born_dt'], scientists['died_dt'] = (
    born_datetime,
    died_datetime
)

print(scientists.head())
```

```
           Name        Born        Died  Age  Occupation
0  Rosaline Franklin  1920-07-25  1958-04-16   37    Chemist
1    William Gosset  1876-06-13  1937-10-16   61  Statistician
2  Florence Nightingale  1820-05-12  1910-08-13   90       Nurse
3        Marie Curie  1867-11-07  1934-07-04   66    Chemist
4      Rachel Carson  1907-05-27  1964-04-14   56   Biologist

     born_dt     died_dt
0 1920-07-25  1958-04-16
1 1876-06-13  1937-10-16
2 1820-05-12  1910-08-13
3 1867-11-07  1934-07-04
4 1907-05-27  1964-04-14
```

```python
print(scientists.shape)
```

```
(8, 7)
```

```python
print(scientists.dtypes)
```

```
Name                  object
Born                  object
Died                  object
Age                    int64
Occupation            object
born_dt       datetime64[ns]
died_dt       datetime64[ns]
dtype: object
```

### 2.4.2 直接修改列

我们也可以直接将新值赋给现有列。本节中的示例展示了如何随机化一列的内容。涉及多列的更复杂计算可以在第 5 章关于 `.apply()` 方法的讨论中看到。

首先，让我们看看原始的 Age 值。

```python
print(scientists['Age'])
```

```
0    37
1    61
2    90
3    66
4    56
5    45
6    41
7    77
Name: Age, dtype: int64
```

现在让我们打乱这些值。

```python
# frac=1 告诉 pandas 随机选取 100% 的值
# random_state 使每次随机化结果相同
scientists["Age"] = scientists["Age"].sample(frac=1, random_state=42)
```

> **注意**
我们设置 random_state 是为了确保每次运行代码时随机选取相同的值。这样，当生成书中的代码时，代码保持一致。但这种技术在你编程时也很有用，可以确保当你尝试随机操作时，你的值不会不断波动。你总是可以移除它，使每次代码运行时都完全随机。

对于较长的代码，我们可以用圆括号 ( ) 将代码包裹起来，将代码分成多行。在本书中，对于较长的代码，我们将使用这种约定（附录 D.1）。

```python
# 前一行代码等价于
scientists['Age'] = (
    scientists['Age']
    .sample(frac=1, random_state=42)
)
```

## 第2章 Pandas数据结构基础

```python
print(scientists['Age'])
```

```
0    37
1    61
2    90
3    66
4    56
5    45
6    41
7    77
Name: Age, dtype: int64
```

如果你注意到，我们尝试随机打乱该列，但当我们将值赋回数据框时，它又恢复了原始顺序。这是因为Pandas在许多操作中会尝试自动根据`.index`值进行对齐。对于这个例子，要解决这个问题，我们需要移除该`.index`信息。一种方法是只赋值打乱后的`.values`，它不包含任何关联的`.index`值。

```python
scientists['Age'] = (
    scientists['Age']
    .sample(frac=1, random_state=42)
    .values  # 移除索引，使其不会自动对齐值
)
```

```python
print(scientists['Age'])
```

```
0    61
1    45
2    37
3    77
4    90
5    56
6    66
7    41
Name: Age, dtype: int64
```

我们可以使用日期时间算术重新计算“真实”年龄。关于日期时间的更多信息可以在第12章找到。

```python
# 日期相减将得到天数
scientists['age_days'] = (
    scientists['died_dt'] - scientists['born_dt']
)
```

```python
print(scientists)
```

| | Name | Born | Died | Age |
|---|---|---|---|---|
| 0 | Rosaline Franklin | 1920-07-25 | 1958-04-16 | 61 |
| 1 | William Gosset | 1876-06-13 | 1937-10-16 | 45 |
| 2 | Florence Nightingale | 1820-05-12 | 1910-08-13 | 37 |
| 3 | Marie Curie | 1867-11-07 | 1934-07-04 | 77 |
| 4 | Rachel Carson | 1907-05-27 | 1964-04-14 | 90 |
| 5 | John Snow | 1813-03-15 | 1858-06-16 | 56 |
| 6 | Alan Turing | 1912-06-23 | 1954-06-07 | 66 |
| 7 | Johann Gauss | 1777-04-30 | 1855-02-23 | 41 |

| | Occupation | born_dt | died_dt | age_days |
|---|---|---|---|---|
| 0 | Chemist | 1920-07-25 | 1958-04-16 | 13779 days |
| 1 | Statistician | 1876-06-13 | 1937-10-16 | 22404 days |
| 2 | Nurse | 1820-05-12 | 1910-08-13 | 32964 days |
| 3 | Chemist | 1867-11-07 | 1934-07-04 | 24345 days |
| 4 | Biologist | 1907-05-27 | 1964-04-14 | 20777 days |
| 5 | Physician | 1813-03-15 | 1858-06-16 | 16529 days |
| 6 | Computer Scientist | 1912-06-23 | 1954-06-07 | 15324 days |
| 7 | Mathematician | 1777-04-30 | 1855-02-23 | 28422 days |

```python
# 我们可以使用astype方法
# 将值转换为仅年份
scientists['age_years'] = (
    scientists['age_days']
    .astype('timedelta64[Y]')
)
print(scientists)
```

| | Name | Born | Died | Age |
|---|---|---|---|---|
| 0 | Rosaline Franklin | 1920-07-25 | 1958-04-16 | 61 |
| 1 | William Gosset | 1876-06-13 | 1937-10-16 | 45 |
| 2 | Florence Nightingale | 1820-05-12 | 1910-08-13 | 37 |
| 3 | Marie Curie | 1867-11-07 | 1934-07-04 | 77 |
| 4 | Rachel Carson | 1907-05-27 | 1964-04-14 | 90 |
| 5 | John Snow | 1813-03-15 | 1858-06-16 | 56 |
| 6 | Alan Turing | 1912-06-23 | 1954-06-07 | 66 |
| 7 | Johann Gauss | 1777-04-30 | 1855-02-23 | 41 |

| | Occupation | born_dt | died_dt | age_days | age_years |
|---|---|---|---|---|---|
| 0 | Chemist | 1920-07-25 | 1958-04-16 | 13779 days | 37.0 |
| 1 | Statistician | 1876-06-13 | 1937-10-16 | 22404 days | 61.0 |
| 2 | Nurse | 1820-05-12 | 1910-08-13 | 32964 days | 90.0 |
| 3 | Chemist | 1867-11-07 | 1934-07-04 | 24345 days | 66.0 |
| 4 | Biologist | 1907-05-27 | 1964-04-14 | 20777 days | 56.0 |
| 5 | Physician | 1813-03-15 | 1858-06-16 | 16529 days | 45.0 |
| 6 | Computer Scientist | 1912-06-23 | 1954-06-07 | 15324 days | 41.0 |
| 7 | Mathematician | 1777-04-30 | 1855-02-23 | 28422 days | 77.0 |

> **重要提示**
pandas库中的许多函数和方法都有一个`inplace`参数，你可以将其设置为`True`。当设置此参数时，函数或方法将返回`None`而不是修改后的数据框。通常，你不应使用此参数。

与普遍看法相反，这并不会使操作更快，并且该参数未来可能会被弃用：https://github.com/pandas-dev/pandas/issues/16529

## 2.4.3 使用 .assign() 修改列

另一种赋值和修改列的方法是使用`.assign()`方法。这种方法的好处是可以使用方法链（附录R）。让我们重新创建`age_years`列，但这次使用`.assign()`。

```python
scientists = scientists.assign(
    # 等号左边是新列名
    # 等号右边是如何计算值
    # 用逗号分隔新列
    age_days_assign=scientists['died_dt'] - scientists['born_dt'],
    age_year_assign=scientists['age_days'].astype('timedelta64[Y]')
)

print(scientists)
```

| | Name | Born | Died | Age |
|---|---|---|---|---|
| 0 | Rosaline Franklin | 1920-07-25 | 1958-04-16 | 61 |
| 1 | William Gosset | 1876-06-13 | 1937-10-16 | 45 |
| 2 | Florence Nightingale | 1820-05-12 | 1910-08-13 | 37 |
| 3 | Marie Curie | 1867-11-07 | 1934-07-04 | 77 |
| 4 | Rachel Carson | 1907-05-27 | 1964-04-14 | 90 |
| 5 | John Snow | 1813-03-15 | 1858-06-16 | 56 |
| 6 | Alan Turing | 1912-06-23 | 1954-06-07 | 66 |
| 7 | Johann Gauss | 1777-04-30 | 1855-02-23 | 41 |

| | Occupation | born_dt | died_dt | age_days | age_years |
|---|---|---|---|---|---|
| 0 | Chemist | 1920-07-25 | 1958-04-16 | 13779 days | 37.0 |
| 1 | Statistician | 1876-06-13 | 1937-10-16 | 22404 days | 61.0 |
| 2 | Nurse | 1820-05-12 | 1910-08-13 | 32964 days | 90.0 |
| 3 | Chemist | 1867-11-07 | 1934-07-04 | 24345 days | 66.0 |
| 4 | Biologist | 1907-05-27 | 1964-04-14 | 20777 days | 56.0 |
| 5 | Physician | 1813-03-15 | 1858-06-16 | 16529 days | 45.0 |
| 6 | Computer Scientist | 1912-06-23 | 1954-06-07 | 15324 days | 41.0 |
| 7 | Mathematician | 1777-04-30 | 1855-02-23 | 28422 days | 77.0 |

| | age_days_assign | age_year_assign |
|---|---|---|
| 0 | 13779 days | 37.0 |
| 1 | 22404 days | 61.0 |
| 2 | 32964 days | 90.0 |
| 3 | 24345 days | 66.0 |
| 4 | 20777 days | 56.0 |
| 5 | 16529 days | 45.0 |
| 6 | 15324 days | 41.0 |
| 7 | 28422 days | 77.0 |

你可以查阅`.assign()`文档获取更多示例。¹⁰ 由于这里只展示了如何使用该方法赋值新值的简单示例。要有效使用`.assign()`，你需要了解`lambda`函数，我们将在第5章介绍。

> **注意**
在我们刚刚使用`.assign()`的示例中，我们没有在第二个新值`age_year_assign`的计算中使用第一个新值`age_days_assign`。我们需要知道如何编写`lambda`函数才能理解以下代码的工作原理。

```python
scientists = scientists.assign(
    age_days_assign=scientists["died_dt"] - scientists["born_dt"],
    age_year_assign=lambda df_: df_["age_days_assign"].astype(
        "timedelta64[Y]"
    ),
)
print(scientists)
```

| | Name | Born | Died | Age |
|---|---|---|---|---|
| 0 | Rosaline Franklin | 1920-07-25 | 1958-04-16 | 61 |
| 1 | William Gosset | 1876-06-13 | 1937-10-16 | 45 |
| 2 | Florence Nightingale | 1820-05-12 | 1910-08-13 | 37 |
| 3 | Marie Curie | 1867-11-07 | 1934-07-04 | 77 |
| 4 | Rachel Carson | 1907-05-27 | 1964-04-14 | 90 |
| 5 | John Snow | 1813-03-15 | 1858-06-16 | 56 |
| 6 | Alan Turing | 1912-06-23 | 1954-06-07 | 66 |
| 7 | Johann Gauss | 1777-04-30 | 1855-02-23 | 41 |

| | Occupation | born_dt | died_dt | age_days | age_years |
|---|---|---|---|---|---|
| 0 | Chemist | 1920-07-25 | 1958-04-16 | 13779 days | 37.0 |
| 1 | Statistician | 1876-06-13 | 1937-10-16 | 22404 days | 61.0 |
| 2 | Nurse | 1820-05-12 | 1910-08-13 | 32964 days | 90.0 |
| 3 | Chemist | 1867-11-07 | 1934-07-04 | 24345 days | 66.0 |
| 4 | Biologist | 1907-05-27 | 1964-04-14 | 20777 days | 56.0 |
| 5 | Physician | 1813-03-15 | 1858-06-16 | 16529 days | 45.0 |
| 6 | Computer Scientist | 1912-06-23 | 1954-06-07 | 15324 days | 41.0 |
| 7 | Mathematician | 1777-04-30 | 1855-02-23 | 28422 days | 77.0 |

| | age_days_assign | age_year_assign |
|---|---|---|
| 0 | 13779 days | 37.0 |
| 1 | 22404 days | 61.0 |
| 2 | 32964 days | 90.0 |
| 3 | 24345 days | 66.0 |
| 4 | 20777 days | 56.0 |
| 5 | 16529 days | 45.0 |
| 6 | 15324 days | 41.0 |
| 7 | 28422 days | 77.0 |

¹⁰ `.assign()` 文档：https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.assign.html

## 2.4.4 删除值

要删除一列，我们可以使用列子集技术（第1.3.1节）选择所有想要的列，或者使用数据框的`.drop()`方法选择要删除的列。¹¹

```python
# 数据中当前的所有列
print(scientists.columns)
```

```
Index(['Name', 'Born', 'Died', 'Age', 'Occupation', 'born_dt',
       'died_dt', 'age_days', 'age_years', 'age_days_assign',
       'age_year_assign'],
      dtype='object')
```

```python
# 删除打乱的年龄列
# 提供 axis=1 参数以按列删除
scientists_dropped = scientists.drop(['Age'], axis="columns")
```

```python
# 删除列后的列
print(scientists_dropped.columns)
```

```
Index(['Name', 'Born', 'Died', 'Occupation', 'born_dt', 'died_dt',
       'age_days', 'age_years', 'age_days_assign',
       'age_year_assign'],
      dtype='object')
```

## 2.5 导出和导入数据

到目前为止，在我们的示例中，我们一直在导入数据。在处理数据时，导出或保存数据集也是常见做法。数据集要么保存为最终清理版本，要么保存为中间步骤。这两种输出都可以用于分析或作为数据处理流程另一部分的输入。

> **提示**
在工作过程中保存中间数据集文件是可以的。你不需要在一个巨大的代码脚本中处理*所有*数据和分析。
将一个脚本的数据输出保存下来，供另一个脚本导入，这是创建数据管道的基础。

## 2.5.1 Pickle

Python 提供了一种数据序列化（pickle）的方法。这是 Python 以二进制格式序列化和保存数据的方式。读取 pickle 数据也具有向后兼容性。pickle 文件通常以 `.p`、`.pkl` 或 `.pickle` 为扩展名保存。下面我们将了解如何保存和加载 pickle 数据。

### 2.5.1.1 Series

Series 的许多导出方法同样适用于 DataFrame。熟悉 numpy 的读者会知道，ndarray 有一个 `.save()` 方法。该方法已被弃用，替代方案是使用 `.to_pickle` 方法。

```python
names = scientists['Name']
print(names)
```

```
0        Rosaline Franklin
1           William Gosset
2    Florence Nightingale
3              Marie Curie
4           Rachel Carson
5              John Snow
6             Alan Turing
7           Johann Gauss
Name: Name, dtype: object
```

```python
# 传入要保存的路径字符串
names.to_pickle('output/scientists_names_series.pickle')
```

pickle 输出是二进制格式。如果你尝试在文本编辑器中打开它，会看到一堆乱码。如果你保存的对象是一系列计算中的中间步骤，或者你知道你的数据将始终在 Python 环境中使用，那么将对象保存为 pickle 格式将针对 Python 和磁盘存储空间进行优化。然而，这种方法意味着不使用 Python 的人将无法读取数据。

### 2.5.1.2 DataFrame

同样的方法可以用于 DataFrame 对象。

```python
scientists.to_pickle('output/scientists_df.pickle')
```

### 2.5.1.3 读取 pickle 数据

要读取 pickle 数据，我们可以使用 `pd.read_pickle()` 函数。

```python
# 读取 Series
series_pickle = pd.read_pickle(
    "output/scientists_names_series.pickle"
)
print(series_pickle)
```

```
0 Rosaline Franklin
1 William Gosset
2 Florence Nightingale
3 Marie Curie
4 Rachel Carson
5 John Snow
6 Alan Turing
7 Johann Gauss
Name: Name, dtype: object
```

```python
# 读取 DataFrame
dataframe_pickle = pd.read_pickle('output/scientists_df.pickle')
print(dataframe_pickle)
```

```
Name Born Died Age
0 Rosaline Franklin 1920-07-25 1958-04-16 61
1 William Gosset 1876-06-13 1937-10-16 45
2 Florence Nightingale 1820-05-12 1910-08-13 37
3 Marie Curie 1867-11-07 1934-07-04 77
4 Rachel Carson 1907-05-27 1964-04-14 90
5 John Snow 1813-03-15 1858-06-16 56
6 Alan Turing 1912-06-23 1954-06-07 66
7 Johann Gauss 1777-04-30 1855-02-23 41
```

```
Occupation born_dt died_dt age_days age_years
0 Chemist 1920-07-25 1958-04-16 13779 days 37.0
1 Statistician 1876-06-13 1937-10-16 22404 days 61.0
2 Nurse 1820-05-12 1910-08-13 32964 days 90.0
3 Chemist 1867-11-07 1934-07-04 24345 days 66.0
4 Biologist 1907-05-27 1964-04-14 20777 days 56.0
5 Physician 1813-03-15 1858-06-16 16529 days 45.0
6 Computer Scientist 1912-06-23 1954-06-07 15324 days 41.0
7 Mathematician 1777-04-30 1855-02-23 28422 days 77.0
```

```
age_days_assign age_year_assign
0 13779 days 37.0
1 22404 days 61.0
2 32964 days 90.0
3 24345 days 66.0
4 20777 days 56.0
5 16529 days 45.0
6 15324 days 41.0
7 28422 days 77.0
```

同样，pickle 文件通常以 `.p`、`.pkl` 或 `.pickle` 为扩展名保存。

## 2.5.2 逗号分隔值 (CSV)

逗号分隔值 (CSV) 是最灵活的数据存储类型。每一行中，列信息用逗号分隔。然而，逗号并非唯一的分隔符类型。有些文件使用制表符 (TSV) 甚至分号进行分隔。CSV 成为协作和共享数据时首选数据格式的主要原因是，任何程序都可以打开这种数据结构。它甚至可以在文本编辑器中打开。然而，这种通用的存储格式是有代价的。与其他二进制格式相比，CSV 文件通常更慢且占用更多磁盘空间。

Series 和 DataFrame 都有 `.to_csv()` 方法来写入 CSV 文件。Series<sup>12</sup> 和 DataFrame<sup>13</sup> 的文档指出了许多修改生成的 CSV 文件的不同方式。例如，如果你想保存一个 TSV 文件，因为你的数据中包含逗号，你可以更改 `sep` 参数（附录 O）。

默认情况下，DataFrame 的 `.index` 会被写入 CSV 文件。这会创建一个第一列没有名称的文件，该列仅包含被保存 DataFrame 的行号。当你尝试将 CSV 读回 Pandas 时，CSV 中的这个额外列会变得有问题。因此，我们在保存 CSV 文件时通常会加入 `index=False` 参数以避免此问题。

```python
# 不要在 CSV 输出中写入行名
scientists.to_csv('output/scientists_df_no_index.csv', index=False)
```

### 2.5.2.1 导入 CSV 数据

导入 CSV 文件在第 1.2 节中已有说明。此操作使用 `pd.read_csv()` 函数。在文档中，你可以看到有多种读取 CSV 的方式。<sup>14</sup> 如果你需要关于使用函数参数的更多信息，请查看附录 O。

## 2.5.3 Excel

Excel 可能是最常用的数据类型（或者仅次于 CSV 的第二常用类型），但在数据科学界名声不佳，主要是因为颜色和其他多余信息很容易混入数据集，更不用说那些破坏数据集矩形结构的一次性计算了。本章开头列出了一些其他原因。本书的目标不是抨击 Excel，而是教你一个合理的数据分析替代工具。简而言之，你能在脚本语言中完成的工作越多，就越容易扩展到更大的项目、发现和修复错误以及进行协作。然而，Excel 的普及度和市场份额是无与伦比的。如果你绝对必须在 Excel 中工作，Excel 有自己的脚本语言。这将使你能够以更可预测和可重复的方式处理数据。

12. 将 Series 保存为 CSV：https://pandas.pydata.org/docs/reference/api/pandas.Series.to_csv.html
13. 将 DataFrame 保存为 CSV：https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.to_csv.html
14. `pd.read_csv()` 文档：https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html

### 2.5.3.1 Series

Series 数据结构没有显式的 `.to_excel()` 方法。如果你有一个需要导出到 Excel 文件的 Series，一个选择是将 Series 转换为单列 DataFrame。

在保存和读取 Excel 文件之前，请确保已安装 `openpyxl` 库（使用 `pip install openpyxl`，参见附录 B）。

```python
print(names)

0         Rosaline Franklin
1             William Gosset
2      Florence Nightingale
3               Marie Curie
4             Rachel Carson
5                John Snow
6              Alan Turing
7            Johann Gauss
Name: Name, dtype: object

# 在保存到 Excel 文件之前
# 将 Series 转换为 DataFrame
names_df = names.to_frame()

# 保存到 Excel 文件
names_df.to_excel(
    'output/scientists_names_series_df.xls', engine='openpyxl'
)
```

### 2.5.3.2 DataFrames

从前面的示例中，你可以看到如何将 DataFrame 导出到 Excel 文件。文档展示了多种进一步微调输出的方法。<sup>15</sup> 例如，你可以使用 `sheet_name` 参数将数据输出到特定的“工作表”。

```python
# 将 DataFrame 保存为 Excel 格式
scientists.to_excel(
    "output/scientists_df.xlsx",
    sheet_name="scientists",
    index=False
)
```

15. `.to_excel()` 文档：https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.to_excel.html

## 2.5.4 Feather

名为“feather”的格式用于将 DataFrame 保存为二进制对象，该对象也可以加载到其他语言（例如 R）中。这种方法的主要好处是，它比在语言之间读写 CSV 文件更快。有关向后兼容性存储的更多信息，请参阅 Pandas 的 `.to_feather()`<sup>16</sup> 和 feather 文件格式文档<sup>17</sup>。

feather 格式化程序通过 `conda install -c conda-forge pyarrow` 或 `pip install pyarrow` 安装。有关安装包的更多信息在附录 B 中描述。

你可以使用 DataFrame 上的 `.to_feather()` 方法来保存 feather 对象。

```python
# 保存到 feather 文件
scientists.to_feather('output/scientists.feather')

# 读取 feather 文件
sci_feather = pd.read_feather('output/scientists.feather')

print(sci_feather)
```

| | Name | Born | Died | Age |
|---|---|---|---|---|
| 0 | Rosaline Franklin | 1920-07-25 | 1958-04-16 | 61 |
| 1 | William Gosset | 1876-06-13 | 1937-10-16 | 45 |
| 2 | Florence Nightingale | 1820-05-12 | 1910-08-13 | 37 |
| 3 | Marie Curie | 1867-11-07 | 1934-07-04 | 77 |
| 4 | Rachel Carson | 1907-05-27 | 1964-04-14 | 90 |
| 5 | John Snow | 1813-03-15 | 1858-06-16 | 56 |
| 6 | Alan Turing | 1912-06-23 | 1954-06-07 | 66 |
| 7 | Johann Gauss | 1777-04-30 | 1855-02-23 | 41 |

| | Occupation | born_dt | died_dt | age_days | age_years |
|---|---|---|---|---|---|
| 0 | Chemist | 1920-07-25 | 1958-04-16 | 13779 days | 37.0 |
| 1 | Statistician | 1876-06-13 | 1937-10-16 | 22404 days | 61.0 |
| 2 | Nurse | 1820-05-12 | 1910-08-13 | 32964 days | 90.0 |
| 3 | Chemist | 1867-11-07 | 1934-07-04 | 24345 days | 66.0 |
| 4 | Biologist | 1907-05-27 | 1964-04-14 | 20777 days | 56.0 |
| 5 | Physician | 1813-03-15 | 1858-06-16 | 16529 days | 45.0 |
| 6 | Computer Scientist | 1912-06-23 | 1954-06-07 | 15324 days | 41.0 |
| 7 | Mathematician | 1777-04-30 | 1855-02-23 | 28422 days | 77.0 |

| | age_days_assign | age_year_assign |
|---|---|---|
| 0 | 13779 days | 37.0 |
| 1 | 22404 days | 61.0 |
| 2 | 32964 days | 90.0 |
| 3 | 24345 days | 66.0 |
| 4 | 20777 days | 56.0 |
| 5 | 16529 days | 45.0 |
| 6 | 15324 days | 41.0 |
| 7 | 28422 days | 77.0 |

16. Pandas `to_feather()` 文档：https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.to_feather.html
17. Feather 文件格式文档：https://arrow.apache.org/docs/python/feather.html

## 2.5.5 Arrow

Feather 文件是 Apache Arrow 项目的一部分。Arrow 的主要目标之一是为 DataFrame 对象提供一种内存存储格式，使其能够在多种编程语言中使用，而无需为每种语言进行类型转换。

> **注意**
> Apache Arrow 项目与用于处理日期和时间的 Python Arrow 库是分开的：https://arrow.readthedocs.io/en/latest/

Arrow 拥有自己的 Pandas 集成，可以将 Pandas DataFrame 对象转换为 Arrow 对象（`from_pandas()`），也可以将 Arrow 对象转换回 Pandas DataFrame 对象（`to_pandas()`）。一旦数据转换为 Arrow 格式，就可以在其他编程语言中更高效地使用。

## 2.5.6 字典

Pandas 的 Series 和 DataFrame 对象还有一个 `.to_dict()` 方法。该方法将对象转换为 Python 字典对象。如果你有一个 DataFrame 或 Series，并且想在 Pandas 之外使用其中的数据，这种格式特别有用。

让我们创建一个较小的科学家数据子集，以便所有字典数据都能正确显示。

```python
# 前2行数据
sci_sub_dict = scientists.head(2)

# 将数据框转换为字典
sci_dict = sci_sub_dict.to_dict()

# 使用漂亮打印库打印字典
import pprint
pprint.pprint(sci_dict)
```

```
{'Age': {0: 61, 1: 45},
 'Born': {0: '1920-07-25', 1: '1876-06-13'},
 'Died': {0: '1958-04-16', 1: '1937-10-16'},
 'Name': {0: 'Rosaline Franklin', 1: 'William Gosset'},
 'Occupation': {0: 'Chemist', 1: 'Statistician'},
 'age_days': {0: Timedelta('13779 days 00:00:00'),
              1: Timedelta('22404 days 00:00:00')},
 'age_days_assign': {0: Timedelta('13779 days 00:00:00'),
                     1: Timedelta('22404 days 00:00:00')},
 'age_year_assign': {0: 37.0, 1: 61.0},
 'age_years': {0: 37.0, 1: 61.0},
 'born_dt': {0: Timestamp('1920-07-25 00:00:00'),
             1: Timestamp('1876-06-13 00:00:00')},
 'died_dt': {0: Timestamp('1958-04-16 00:00:00'),
             1: Timestamp('1937-10-16 00:00:00')}}
```

创建字典输出后，我们可以将其读回 Pandas。

```python
# 将字典对象读回数据框
sci_dict_df = pd.DataFrame.from_dict(sci_dict)
print(sci_dict_df)
```

```
          Name        Born        Died  Age  Occupation  \
0  Rosaline Franklin  1920-07-25  1958-04-16   61    Chemist   
1    William Gosset  1876-06-13  1937-10-16   45  Statistician   

     born_dt    died_dt  age_days  age_years age_days_assign  \
0 1920-07-25 1958-04-16  13779 days       37.0    13779 days   
1 1876-06-13 1937-10-16  22404 days       61.0    22404 days   

   age_year_assign  
0             37.0  
1             61.0
```

> **危险**
> 因为我们正在处理的科学家数据集包含日期和时间，所以我们不能简单地将字典作为字符串复制粘贴到 `pd.DataFrame.from_dict()` 函数中。你会得到一个 `NameError: name 'Timedelta' is not defined` 错误。
> 日期和时间的存储格式与打印到屏幕上的格式不同。根据列中存储的数据类型，你简单地复制粘贴 `.to_dict()` 输出可能返回也可能不返回完全相同的数据框。
> 如果你需要处理日期，实际上需要将其**转换**为更通用的格式，并将值转换回日期。

## 2.5.7 JSON（JavaScript 对象表示法）

JSON 数据是另一种常见的纯文本文件格式。使用 `.to_json()` 的好处是它可以为你转换日期和时间，以便读回 Pandas。通过使用 `orient='records'`，我们可以传入变量或从输出中复制粘贴，将其加载回 Pandas。`indent=2` 允许输出在屏幕（和书籍）上打印得更美观。

```python
# 将数据框转换为字典
sci_json = sci_sub_dict.to_json(
    orient='records', indent=2, date_format="iso"
)
```

```python
pprint.pprint(sci_json)
```

```
('[\n'
 '  {\n'
 '    "Name":"Rosaline Franklin",\n'
 '    "Born":"1920-07-25",\n'
 '    "Died":"1958-04-16",\n'
 '    "Age":61,\n'
 '    "Occupation":"Chemist",\n'
 '    "born_dt":"1920-07-25T00:00:00.000Z",\n'
 '    "died_dt":"1958-04-16T00:00:00.000Z",\n'
 '    "age_days":"P13779DT0H0M0S",\n'
 '    "age_years":37.0,\n'
 '    "age_days_assign":"P13779DT0H0M0S",\n'
 '    "age_year_assign":37.0\n'
 '  },\n'
 '  {\n'
 '    "Name":"William Gosset",\n'
 '    "Born":"1876-06-13",\n'
 '    "Died":"1937-10-16",\n'
 '    "Age":45,\n'
 '    "Occupation":"Statistician",\n'
 '    "born_dt":"1876-06-13T00:00:00.000Z",\n'
 '    "died_dt":"1937-10-16T00:00:00.000Z",\n'
 '    "age_days":"P22404DT0H0M0S",\n'
 '    "age_years":61.0,\n'
 '    "age_days_assign":"P22404DT0H0M0S",\n'
 '    "age_year_assign":61.0\n'
 '  }\n'
 ']')
```

```python
# 复制字符串以重新创建数据框
sci_json_df = pd.read_json(
    ('[\n'
     '  {\n'
     '    "Name":"Rosaline Franklin",\n'
     '    "Born":"1920-07-25",\n'
     '    "Died":"1958-04-16",\n'
     '    "Age":61,\n'
     '    "Occupation":"Chemist",\n'
     '    "born_dt":"1920-07-25T00:00:00.000Z",\n'
     '    "died_dt":"1958-04-16T00:00:00.000Z",\n'
     '    "age_days":"P13779DT0H0M0S",\n'
     '    "age_years":37.0,\n'
     '    "age_days_assign":"P13779DT0H0M0S",\n'
     '    "age_year_assign":37.0\n'
     '  },\n'
     '  {\n'
     '    "Name":"William Gosset",\n'
     '    "Born":"1876-06-13",\n'
     '    "Died":"1937-10-16",\n'
     '    "Age":45,\n'
     '    "Occupation":"Statistician",\n'
     '    "born_dt":"1876-06-13T00:00:00.000Z",\n'
     '    "died_dt":"1937-10-16T00:00:00.000Z",\n'
     '    "age_days":"P22404DT0H0M0S",\n'
     '    "age_years":61.0,\n'
     '    "age_days_assign":"P22404DT0H0M0S",\n'
     '    "age_year_assign":61.0\n'
     '  }\n'
     ']'),
    orient="records"
)
print(sci_json_df)
```

```
          Name         Born        Died  Age      Occupation  \
0  Rosaline Franklin  1920-07-25  1958-04-16   61         Chemist   
1     William Gosset  1876-06-13  1937-10-16   45  Statistician   

              born_dt              died_dt  \
0  1920-07-25T00:00:00.000Z  1958-04-16T00:00:00.000Z   
1  1876-06-13T00:00:00.000Z  1937-10-16T00:00:00.000Z   

       age_days  age_years age_days_assign  age_year_assign
0  P13779DT0H0M0S         37  P13779DT0H0M0S               37
1  P22404DT0H0M0S         61  P22404DT0H0M0S               61
```

注意日期与原始值有何不同？这是因为我们选择将日期转换为 ISO 8601 字符串格式。

```python
print(sci_json_df.dtypes)
```

```
Name                object
Born                object
Died                object
Age                  int64
Occupation          object
born_dt             object
died_dt             object
age_days            object
age_years            int64
age_days_assign     object
age_year_assign      int64
dtype: object
```

如果我们想恢复原始的 datetime 对象，需要将该表示形式转换回日期。

```python
sci_json_df["died_dt_json"] = pd.to_datetime(sci_json_df["died_dt"])

print(sci_json_df)
```

```
          Name        Born       Died  Age  Occupation  \
0  Rosaline Franklin  1920-07-25  1958-04-16   61    Chemist   
1      William Gosset  1876-06-13  1937-10-16   45  Statistician   

              born_dt              died_dt  \
0  1920-07-25T00:00:00.000Z  1958-04-16T00:00:00.000Z   
1  1876-06-13T00:00:00.000Z  1937-10-16T00:00:00.000Z   

  age_days  age_years age_days_assign  age_year_assign  \
0  P13779DT0H0M0S          37  P13779DT0H0M0S               37   
1  P22404DT0H0M0S          61  P22404DT0H0M0S               61   

         died_dt_json  
0  1958-04-16 00:00:00+00:00  
1  1937-10-16 00:00:00+00:00
```

```python
print(sci_json_df.dtypes)
```

```
Name                          object
Born                          object
Died                          object
Age                            int64
Occupation                   object
born_dt                      object
died_dt                      object
age_days                     object
age_years                     int64
age_days_assign              object
age_year_assign               int64
died_dt_json     datetime64[ns, UTC]
dtype: object
```

处理日期和时间总是很棘手。我们将在第12章中更详细地讨论它们。

## 2.5.8 其他数据输出类型

Pandas 有多种导出和导入数据的方式。事实上，`.to_pickle()`、`.to_csv()`、`.to_excel()`、`.to_feather()`、`.to_dict()` 只是能够进入 Pandas DataFrame 的部分数据格式。表2.4列出了一些其他输出格式。

## 表 2.4 DataFrame 导出方法

| 导出方法 | 描述 |
| :--- | :--- |
| .to_clipboard() | 将数据保存到系统剪贴板，以便粘贴 |
| .to_dense() | 将数据转换为常规的“稠密”DataFrame |
| .to_dict() | 将数据转换为 Python 字典 |
| .to_gbq() | 将数据转换为 Google BigQuery 表 |
| .to_hdf() | 将数据保存为层次数据格式（HDF） |
| .to_msgpack() | 将数据保存为类似 JSON 的可移植二进制格式 |
| .to_html() | 将数据转换为 HTML 表格 |
| .to_json() | 将数据转换为 JSON 字符串 |
| .to_latex() | 将数据转换为 LATEX 表格环境 |
| .to_records() | 将数据转换为记录数组 |
| .to_string() | 将 DataFrame 显示为字符串，用于标准输出 |
| .to_sparse() | 将数据转换为稀疏 DataFrame |
| .to_sql() | 将数据保存到 SQL 数据库 |
| .to_stata() | 将数据转换为 Stata dta 文件 |

## 结论

本章更详细地介绍了 Pandas Series 和 DataFrame 对象在 Python 中的工作原理。展示了一些更简单的数据清洗示例，以及几种将数据导出以与他人共享的常用方法。第 1 章和第 2 章应为你提供了关于 Pandas 作为一个库如何工作的良好基础。
下一章将介绍 Python 和 Pandas 中绘图的基础知识。数据可视化不仅在分析结束时用于绘制结果，而且在整个数据管道中都被大量使用。

# 3 绘图基础

数据可视化既是数据处理步骤的一部分，也是数据展示步骤的一部分。比较绘制的值比比较数值要容易得多。通过可视化数据，我们可以比仅查看数值表格更好地直观理解数据。此外，可视化可以揭示数据中隐藏的模式，这些模式可以被你，分析师，用于模型选择。

## 学习目标

本章的概念图可在图 A.3 中找到。

- 解释为什么数据可视化很重要
- 为探索性数据分析创建各种统计图
- 使用 matplotlib、seaborn 和 pandas 库中的绘图函数
- 识别何时使用单变量、双变量和多变量图
- 使用不同的调色板使图表更易于理解

### 3.1 为什么要可视化数据？

创建数据可视化的典型例子是安斯库姆四重奏。这个数据集是由英国统计学家弗兰克·安斯库姆创建的，用以展示统计图表的重要性。

> 安斯库姆数据集包含四组数据，每组包含两个连续变量。每组数据具有相同的均值、方差、相关性和回归线。然而，只有当数据被可视化时，才能明显看出每组数据并不遵循相同的模式。这说明了可视化的好处，以及仅查看汇总统计量的弊端。

```python
# the anscombe data set can be found in the seaborn library
import seaborn as sns
anscombe = sns.load_dataset("anscombe")
print(anscombe)
```

```
data set    x      y
0    I  10.0   8.04
1    I   8.0   6.95
2    I  13.0   7.58
3    I   9.0   8.81
4    I  11.0   8.33
..   ...  ...   ...
39   IV   8.0   5.25
40   IV  19.0  12.50
41   IV   8.0   5.56
42   IV   8.0   7.91
43   IV   8.0   6.89

[44 rows x 3 columns]
```

## 3.2 Matplotlib 基础

matplotlib 是 Python 的基础绘图库。它极其灵活，让用户可以完全控制图表的所有元素。

导入 matplotlib 绘图功能与我们之前的包导入略有不同。你可以将其视为导入 matplotlib 包，其中所有的绘图工具都存储在一个名为 pyplot 的子文件夹（或子包）中。就像我们导入一个包并给它一个缩写名称一样，我们也可以对 matplotlib.pyplot 做同样的事情。

```python
import matplotlib.pyplot as plt
```

大多数基本图表的名称将以 `plt.plot()` 开头。在我们的示例中，绘图功能接受一个向量作为 x 值，以及一个对应的向量作为 y 值（图 3.1）。

```python
# create a subset of the data
# contains only data set 1 from anscombe
data_set_1 = anscombe[anscombe['data set'] == 'I']

plt.plot(data_set_1['x'], data_set_1['y'])
plt.show()  # will need this to show explicitly show the plot
```

默认情况下，`plt.plot()` 将绘制线条。如果我们想改为绘制点，可以传递一个 `'o'` 参数来告诉 `plt.plot()` 使用点（图 3.2）。

```python
plt.plot(data_set_1['x'], data_set_1['y'], 'o')
plt.show()
```

我们可以对 anscombe 数据中的其余数据集重复此过程。

```python
# create subsets of the anscombe data
data_set_2 = anscombe[anscombe['data set'] == 'II']
data_set_3 = anscombe[anscombe['data set'] == 'III']
data_set_4 = anscombe[anscombe['data set'] == 'IV']
```

![](img/6e628ac1c086fd818d183bb19f05be65_107_0.png)

图 3.1 安斯库姆数据集 I

![](img/6e628ac1c086fd818d183bb19f05be65_107_1.png)

图 3.2 使用点的安斯库姆数据集 I

### 3.2.1 图形对象和坐标轴子图

此时，我们可以单独创建这些图表，但 matplotlib 提供了一种更方便的方式来创建子图。你可以指定最终图形的尺寸，并放入较小的图表以适应指定的尺寸。这样，你就可以在一个图形中展示你的结果。

![](img/6e628ac1c086fd818d183bb19f05be65_108_0.png)

子图语法接受三个参数：

- 图形中用于子图的行数
- 图形中用于子图的列数
- 子图位置

子图位置按顺序编号，图表首先从左到右放置，然后从上到下。如果我们现在尝试绘制（通过运行以下代码），我们将得到一个空图形（图 3.3）。到目前为止，我们所做的只是创建一个图形并将其分成一个 2 x 2 的网格，可以在其中放置图表。由于没有创建和插入任何图表，因此不会显示任何内容。

```python
# create the entire figure where our subplots will go
fig = plt.figure()

# tell the figure how the subplots should be laid out
# in the example, we will have
# 2 row of plots, and each row will have 2 plots

# subplot has 2 rows and 2 columns, plot location 1
axes1 = fig.add_subplot(2, 2, 1)

# subplot has 2 rows and 2 columns, plot location 2
axes2 = fig.add_subplot(2, 2, 2)

# subplot has 2 rows and 2 columns, plot location 3
axes3 = fig.add_subplot(2, 2, 3)
```

![](img/6e628ac1c086fd818d183bb19f05be65_109_0.png)

```python
# subplot has 2 rows and 2 columns, plot location 4
axes4 = fig.add_subplot(2, 2, 4)

plt.show()
```

我们可以对每个坐标轴使用 `.plot()` 方法来创建我们的图表（图 3.4）。

> **重要提示**
> 对于大量绘图代码，你需要*一起*运行所有代码。通常，在尝试构建图形时运行部分代码不会返回任何内容。

```python
# you need to run all the plotting code together, same as above
fig = plt.figure()
axes1 = fig.add_subplot(2, 2, 1)
axes2 = fig.add_subplot(2, 2, 2)
axes3 = fig.add_subplot(2, 2, 3)
axes4 = fig.add_subplot(2, 2, 4)

# add a plot to each of the axes created above
axes1.plot(data_set_1['x'], data_set_1['y'], 'o')
axes2.plot(data_set_2['x'], data_set_2['y'], 'o')
axes3.plot(data_set_3['x'], data_set_3['y'], 'o')
axes4.plot(data_set_4['x'], data_set_4['y'], 'o')

plt.show()
```

![](img/6e628ac1c086fd818d183bb19f05be65_110_0.png)

最后，我们可以为子图添加标签，并使用 `fig.tight_layout()` 改善子图间距，但更推荐使用 `fig.set_tight_layout()`（图 3.5）。

```python
# you need to run all the plotting code together, same as above
fig = plt.figure()
axes1 = fig.add_subplot(2, 2, 1)
axes2 = fig.add_subplot(2, 2, 2)
axes3 = fig.add_subplot(2, 2, 3)
axes4 = fig.add_subplot(2, 2, 4)
axes1.plot(data_set_1['x'], data_set_1['y'], 'o')
axes2.plot(data_set_2['x'], data_set_2['y'], 'o')
axes3.plot(data_set_3['x'], data_set_3['y'], 'o')
axes4.plot(data_set_4['x'], data_set_4['y'], 'o')

# add a small title to each subplot
axes1.set_title("data_set_1")
axes2.set_title("data_set_2")
axes3.set_title("data_set_3")
axes4.set_title("data_set_4")

# add a title for the entire figure (title above the title)
fig.suptitle("Anscombe Data") # note spelling of "suptitle"

# use a tight layout so the plots and titles don't overlap
fig.set_tight_layout(True)

# show the figure
plt.show()
```

安斯库姆数据可视化说明了为何仅查看汇总统计值可能会产生误导。一旦将数据点可视化，就能更清楚地看到，尽管每个数据集的汇总统计值相同，但各数据集之间数据点的关系却大相径庭。

为了完成安斯库姆示例，我们可以为每个子图添加`.set_xlabel()`和`.set_ylabel()`来添加x轴和y轴标签，就像我们为图表添加标题一样。

## 3.2.2 图表的构成

在继续学习如何创建更多统计图表之前，你应该熟悉`matplotlib`关于“图表的构成”的文档。[^1] 我在图3.6中复现了其旧版图表，在图3.7中复现了新版图表。

在Python中绘图最令人困惑的部分之一是“axis”和“axes”这两个术语的使用，尤其是在试图口头描述不同部分时（因为它们的发音相似）。在安斯库姆示例中，每个单独的子图都有axes。axes包含一个x轴和一个y轴。所有四个子图共同构成了整个图表。

本章的剩余部分将向你展示如何创建统计图表，首先使用`matplotlib`，然后使用一个基于`matplotlib`并专为统计图形设计的更高级的绘图库`seaborn`。

[^1]: `matplotlib`图表的构成：https://matplotlib.org/stable/gallery/showcase/anatomy.html

![](img/6e628ac1c086fd818d183bb19f05be65_112_0.png)

图3.7 Matplotlib图表的构成（新版）

> **重要提示**
了解绘图函数是返回一个或多个axes还是一个figure，在绘图时将非常重要。例如，你不能像放置一个或多个axes那样，将一个figure放在另一个figure内部。

## 3.3 使用matplotlib进行统计图形绘制

我们将在接下来的系列可视化中使用的tips数据来自seaborn库。该数据集包含了人们留下的小费金额以及各种变量。例如，账单总额、聚会人数、星期几和一天中的时间。
我们可以像加载安斯库姆数据集一样加载这个数据集。

```python
tips = sns.load_dataset("tips")
print(tips)
```

|      | total_bill | tip   | sex    | smoker | day  | time   | size |
|------|------------|-------|--------|--------|------|--------|------|
| 0    | 16.99      | 1.01  | Female | No     | Sun  | Dinner | 2    |
| 1    | 10.34      | 1.66  | Male   | No     | Sun  | Dinner | 3    |
| 2    | 21.01      | 3.50  | Male   | No     | Sun  | Dinner | 3    |
| 3    | 23.68      | 3.31  | Male   | No     | Sun  | Dinner | 2    |
| 4    | 24.59      | 3.61  | Female | No     | Sun  | Dinner | 4    |
| ...  | ...        | ...   | ...    | ...    | ...  | ...    | ...  |
| 239  | 29.03      | 5.92  | Male   | No     | Sat  | Dinner | 3    |
| 240  | 27.18      | 2.00  | Female | Yes    | Sat  | Dinner | 2    |
| 241  | 22.67      | 2.00  | Male   | Yes    | Sat  | Dinner | 2    |
| 242  | 17.82      | 1.75  | Male   | No     | Sat  | Dinner | 2    |
| 243  | 18.78      | 3.00  | Female | No     | Thur | Dinner | 2    |

[244 行 x 7 列]

### 3.3.1 单变量（单一变量）

在统计术语中，“单变量”一词指的是单个变量。

#### 3.3.1.1 直方图

直方图是查看单个变量最常见的方法。数值被“分箱”，意味着它们被分组并绘制出来以显示变量的分布（图3.8）。

![](img/6e628ac1c086fd818d183bb19f05be65_113_0.png)

图3.8 使用matplotlib绘制的直方图

```python
# 创建图表对象
fig = plt.figure()

# 子图有1行，1列，绘图位置为1
axes1 = fig.add_subplot(1, 1, 1)

# 绘制实际的直方图
axes1.hist(data=tips, x='total_bill', bins=10)

# 添加标签
axes1.set_title('Histogram of Total Bill')
axes1.set_xlabel('Frequency')
axes1.set_ylabel('Total Bill')

plt.show()
```

### 3.3.2 双变量（两个变量）

在统计术语中，“双变量”一词指的是两个变量。

#### 3.3.2.1 散点图

当一个连续变量与另一个连续变量进行绘图时，使用散点图（图3.9）。

![](img/6e628ac1c086fd818d183bb19f05be65_114_0.png)

图3.9 使用matplotlib绘制的散点图

```python
# 创建图表对象
scatter_plot = plt.figure()
axes1 = scatter_plot.add_subplot(1, 1, 1)

# 绘制实际的散点图
axes1.scatter(data=tips, x='total_bill', y='tip')

# 添加标签
axes1.set_title('Scatterplot of Total Bill vs Tip')
axes1.set_xlabel('Total Bill')
axes1.set_ylabel('Tip')

plt.show()
```

#### 3.3.2.2 箱线图

当一个离散变量与一个连续变量进行绘图时，使用箱线图（图3.10）。

> **注意**
离散变量通常是可计数的（使用整数）。连续变量通常是可测量的，并且可以有小数或分数值。

```python
# 创建图表对象
boxplot = plt.figure()
axes1 = boxplot.add_subplot(1, 1, 1)
```

![](img/6e628ac1c086fd818d183bb19f05be65_115_0.png)

**图3.10** 使用matplotlib绘制的箱线图

```python
# 绘制实际的箱线图
axes1.boxplot(
    # 箱线图的第一个参数是数据
    # 由于我们绘制的是多组数据
    # 我们必须将每组数据放入一个列表中
    x=[
        tips.loc[tips["sex"] == "Female", "tip"],
        tips.loc[tips["sex"] == "Male", "tip"],
    ],
    # 然后我们可以传入一个可选的labels参数
    # 来标记我们传入的数据
    labels=["Female", "Male"],
)

# 添加标签
axes1.set_xlabel('Sex')
axes1.set_ylabel('Tip')
axes1.set_title('Boxplot of Tips by Gender')

plt.show()
```

### 3.3.3 多变量数据

绘制多变量数据很棘手，因为没有一种万能的模板可以适用于所有情况。为了说明绘制多变量数据的过程，让我们在之前的散点图基础上进行扩展。

如果我们想添加另一个变量，比如性别，一个选择是根据第三个变量的值为点着色。如果我们想添加第四个变量，我们可以为点添加大小。使用大小作为变量的唯一注意事项是，人类在视觉上区分面积的能力并不强。当然，如果一个巨大的点旁边有一个微小的点，这种关系会被传达出来。但较小的差异很难区分，并且可能会给你的可视化增加杂乱。减少杂乱的一种方法是为单个点添加一些透明度值，这样许多重叠的点将显示为图表中比不那么拥挤的区域更暗的区域。

一个通用的惯例是，不同的颜色比大小的变化更容易区分。如果你必须使用面积来传达数值差异，请确保你实际上绘制的是相对面积。一个常见的陷阱是在绘图中将值映射到圆的半径，但由于圆的公式是πr²，你的面积实际上是基于平方尺度的。这不仅具有误导性，而且是错误的。

颜色也很难选择。人类不是在线性尺度上感知色相的，因此在选择调色板时需要仔细思考。幸运的是，matplotlib[^2]和seaborn[^3]都自带了一套调色板。像colorbrewer[^4]这样的工具可以帮助你选择好的调色板。

[^2]: matplotlib颜色映射：https://matplotlib.org/stable/tutorials/colors/colormaps.html
[^3]: seaborn调色板：https://seaborn.pydata.org/tutorial/color_palettes.html
[^4]: colorbrewer：https://colorbrewer2.org/

# 账单总额 vs 小费
按性别着色，按聚会人数调整大小

![](img/6e628ac1c086fd818d183bb19f05be65_117_0.png)

**图3.11** 使用性别作为点颜色、聚会人数作为点大小的Matplotlib散点图

图3.11使用颜色将第三个变量“性别”添加到我们的散点图中。由于我们的性别值只包含两个值：男性和女性，我们需要将这些值“映射”到颜色。

```python
# 分配颜色值
colors = {
    "Female": "#f1a340",  # 橙色
    "Male": "#998ec3",    # 紫色
}

scatter_plot = plt.figure()
axes1 = scatter_plot.add_subplot(1, 1, 1)

axes1.scatter(
    data=tips,
    x='total_bill',
    y='tip',

    # 根据聚会人数设置点的大小
    # 我们将值乘以10以使点更大
    # 同时也为了强调差异
    s=tips["size"] ** 2 * 10,

    # 使用上面的颜色值设置性别的颜色
    c=tips['sex'].map(colors),

    # 设置alpha值使点更透明
    # 这有助于处理重叠的点
    alpha=0.5
)

# 标记坐标轴
axes1.set_title('Colored by Sex and Sized by Size')
axes1.set_xlabel('Total Bill')
axes1.set_ylabel('Tip')

# 图表标题在顶部
scatter_plot.suptitle("Total Bill vs Tip")

plt.show()
```

matplotlib是一个命令式绘图库。我们将看到其他声明式绘图库如何让我们进行探索性绘图。

## 3.4 Seaborn

matplotlib是Python中的核心绘图工具。seaborn在matplotlib的基础上构建，为统计图形提供了更高级的声明式接口。它使我们能够用更少的代码行创建更复杂的可视化。seaborn库与pandas库以及PyData技术栈的其他部分（numpy、scipy、statsmodels等）紧密集成，使得从数据分析的任何部分进行可视化都变得更容易。由于seaborn是建立在matplotlib之上的，用户仍然可以微调可视化效果。
我们已经加载了seaborn库以访问其数据集。

```python
# 如果尚未加载seaborn，请加载它
import seaborn as sns

tips = sns.load_dataset("tips")
```

你将能够从seaborn官方网站查找所有seaborn绘图函数的文档，然后转到API参考。[^5]
对于打印输出，我们还将设置“paper”上下文，以更改一些默认字体大小、线宽、坐标轴刻度等。

```python
# 设置默认的seaborn上下文，针对论文打印进行优化
# 默认值是"notebook"
sns.set_context("paper")
```

[^5]: seaborn网站：https://seaborn.pydata.org/

## 3.4.1 单变量数据

就像我们处理 matplotlib 示例一样，我们将制作一系列单变量图。

### 3.4.1.1 直方图

直方图使用 `sns.histplot()` 创建（图 3.12）。
我们无需分两步操作——先创建一个空图形，再指定各个坐标轴子图——而是可以使用 `subplots()` 函数在单一步骤中创建包含所有坐标轴的图形。默认情况下，它会返回两个对象：第一个是图形对象，第二个是所有坐标轴对象。然后，我们可以使用 Python 的多重赋值语法，在单一步骤中将这些部分分配给变量（附录 Q）。
之后，我们可以像之前一样使用图形和坐标轴对象。

```python
# the subplots function is a shortcut for
# creating separate figure objects and
# adding individual subplots (axes) to the figure
hist, ax = plt.subplots()

# use seaborn to draw a histogram into the axes
sns.histplot(data=tips, x="total_bill", ax=ax)

# use matplotlib notation to set a title
ax.set_title('Total Bill Histogram')

# use matplotlib to show the figure
plt.show()
```

## 第3章 绘图基础

### 3.4.1.2 密度图（核密度估计）

密度图是可视化单变量分布的另一种方式（图 3.13）。本质上，它们是通过在每个数据点处绘制一个以该点为中心的正态分布，然后平滑重叠的图形，使得曲线下面积为1来创建的。

```python
den, ax = plt.subplots()

sns.kdeplot(data=tips, x="total_bill", ax=ax)

ax.set_title('Total Bill Density')
ax.set_xlabel('Total Bill')
ax.set_ylabel('Unit Probability')

plt.show()
```

### 3.4.1.3 毛毯图

毛毯图是变量分布的一维表示。它们通常与其他图形结合使用以增强可视化效果。图 3.14 展示了一个叠加了密度图和底部毛毯图的直方图。

```python
rug, ax = plt.subplots()

# plot 2 things into the axes we created
sns.rugplot(data=tips, x="total_bill", ax=ax)
sns.histplot(data=tips, x="total_bill", ax=ax)
```

**图 3.14** 带有直方图的 Seaborn 毛毯图

```python
ax.set_title("Rug Plot and Histogram of Total Bill")
ax.set_title("Total Bill")

plt.show()
```

### 3.4.1.4 分布图

较新的 `sns.displot()` 函数允许我们将许多单变量图组合到一个图中。这是旧版 `sns.distplot()` 函数的后继者（注意拼写上的细微差别）。

`sns.displot()` 函数返回一个 FacetGrid 对象，而不是一个坐标轴对象，因此我们之前创建图形和绘制坐标轴的方式不适用于这个特定函数。返回更复杂对象的好处在于它可以同时绘制多个内容。图 3.15 展示了如何将许多分布图组合成一个图形。

```python
# the FacetGrid object creates the figure and axes for us
fig = sns.displot(data=tips, x="total_bill", kde=True, rug=True)

fig.set_axis_labels(x_var="Total Bill", y_var="Count")
fig.figure.suptitle('Distribution of Total Bill')

plt.show()
```

### 3.4.1.5 计数图（条形图）

条形图与直方图非常相似，但条形图不是将值分箱以产生分布，而是可用于计数离散变量。Seaborn 将此称为计数图（图 3.16）。

## 第3章 绘图基础

```python
count, ax = plt.subplots()

# we can use the viridis palette to help distinguish the colors
sns.countplot(data=tips, x='day', palette="viridis", ax=ax)

ax.set_title('Count of days')
ax.set_xlabel('Day of the Week')
ax.set_ylabel('Frequency')

plt.show()
```

> **注意**
> viridis 调色板由 Stéfan van der Walt 和 Nathaniel Smith 设计，旨在对色盲友好，并且在灰度图中也能区分。他们在 SciPy 2015 会议上展示了这个调色板，“A Better Default Colormap for Matplotlib” https://www.youtube.com/watch?v=xAoljeRJ3lU

## 3.4.2 双变量数据

现在我们将使用 seaborn 库来绘制两个变量。

### 3.4.2.1 散点图

在 seaborn 中创建散点图有几种方式。主要区别在于创建的对象类型，是 Axes 还是 FacetGrid（即图形类型）。`sns.scatterplot()` 返回一个 Axes 对象（图 3.17）。

```python
scatter, ax = plt.subplots()

# use fit_reg=False if you do not want the regression line
sns.scatterplot(data=tips, x='total_bill', y='tip', ax=ax)

ax.set_title('Scatter Plot of Total Bill and Tip')
ax.set_xlabel('Total Bill')
ax.set_ylabel('Tip')

plt.show()
```

我们也可以使用 `sns.regplot()` 来创建散点图并绘制回归线（图 3.18）。

```python
reg, ax = plt.subplots()

# use fit_reg=False if you do not want the regression line
sns.regplot(data=tips, x='total_bill', y='tip', ax=ax)

ax.set_title('Regression Plot of Total Bill and Tip')
ax.set_xlabel('Total Bill')
ax.set_ylabel('Tip')

plt.show()
```

一个类似的函数 `sns.lmplot()` 也可以创建散点图。在内部，`sns.lmplot()` 调用 `sns.regplot()`，因此 `sns.regplot()` 是一个更通用的绘图函数。主要区别在于 `sns.regplot()` 创建一个坐标轴对象，而 `sns.lmplot()` 创建一个图形对象（关于图形的组成部分，请参见第 3.2.2 节）。图 3.19 创建了一个带有回归线的散点图，但直接创建了图形对象，类似于第 3.4.1.4 节中 `sns.displot()` 的 FacetGrid。

```python
# use if you do not want the regression line
fig = sns.lmplot(data=tips, x='total_bill', y='tip')
plt.show()
```

### 3.4.2.2 联合图

我们也可以使用 `sns.jointplot()` 创建一个包含每个轴上单变量图的散点图（图 3.20）。一个主要区别是 `sns.jointplot()` 不返回坐标轴对象，因此我们不需要创建一个带有坐标轴的图形来放置我们的图。相反，此函数创建一个 JointGrid 对象。如果我们需要访问基础的 matplotlib 图形对象，我们使用 `.figure` 属性。

## 总账单和小费的联合图

```python
# jointplot creates the figure and axes for us
joint = sns.jointplot(data=tips, x='total_bill', y='tip')

joint.set_axis_labels(xlabel='Total Bill', ylabel='Tip')

# add a title and move the text up so it doesn't clash with histogram
joint.figure.suptitle('Joint Plot of Total Bill and Tip', y=1.03)

plt.show()
```

## 总账单和小费的六边形分箱图

### 3.4.2.3 六边形分箱图

散点图非常适合比较两个变量。然而，有时点太多，散点图就失去了意义。解决这个问题的一种方法是将图上附近的点分箱并聚合在一起。就像直方图可以将变量分箱以创建条形一样，六边形分箱图可以将两个变量分箱（图 3.21）。使用六边形是因为它是覆盖任意二维表面最有效的形状。这是 seaborn 建立在 matplotlib 之上的一个例子，因为 `hexbin()` 是一个 matplotlib 函数。

## 第3章 绘图基础

![](img/6e628ac1c086fd818d183bb19f05be65_128_0.png)

图3.22 使用`sns.kdeplot()`绘制的Seaborn KDE图

```python
# we can use jointplot with kind="hex" for a hexbin plot
hexbin = sns.jointplot(
    data=tips, x="total_bill", y="tip", kind="hex"
)

hexbin.set_axis_labels(xlabel='Total Bill', ylabel='Tip')
hexbin.figure.suptitle('Hexbin Plot of Total Bill and Tip', y=1.03)

plt.show()
```

### 3.4.2.4 二维密度图

你也可以创建二维核密度图。这个过程类似于`sns.kdeplot()`的工作原理，不同之处在于它创建的是跨两个变量的密度图。双变量图可以单独显示（图3.22）。

```python
kde, ax = plt.subplots()

# shade will fill in the contours
sns.kdeplot(data=tips, x="total_bill", y="tip", shade=True, ax=ax)

ax.set_title('Kernel Density Plot of Total Bill and Tip')
ax.set_xlabel('Total Bill')
ax.set_ylabel('Tip')

plt.show()
```

## 总账单和小费的二维KDE图

![](img/6e628ac1c086fd818d183bb19f05be65_129_0.png)

图3.23 使用`sns.jointplot()`绘制的Seaborn KDE图

`sns.jointplot()`也允许我们创建KDE图（图3.23）。

```python
kde2d = sns.jointplot(data=tips, x="total_bill", y="tip", kind="kde")
kde2d.set_axis_labels(xlabel='Total Bill', ylabel='Tip')
kde2d.fig.suptitle('2D KDE Plot of Total Bill and Tip', y=1.03)
plt.show()
```

### 3.4.2.5 条形图

条形图也可用于显示多个变量。默认情况下，`sns.barplot()`会计算均值（图3.24），但你可以将任何函数传递给`estimator`参数。例如，你可以传入`np.mean()`函数，使用numpy库中的版本来计算均值。

![](img/6e628ac1c086fd818d183bb19f05be65_130_0.png)

图3.24 使用`np.mean()`函数的Seaborn条形图

```python
import numpy as np

bar, ax = plt.subplots()

# plot the average total bill for each value of time
# mean is calculated using numpy
sns.barplot(
    data=tips, x="time", y="total_bill", estimator=np.mean, ax=ax
)

ax.set_title('Bar Plot of Average Total Bill for Time of Day')
ax.set_xlabel('Time of Day')
ax.set_ylabel('Average Total Bill')

plt.show()
```

### 3.4.2.6 箱线图

与前面提到的图表不同，箱线图（图3.25）显示多个统计量：最小值、第一四分位数、中位数、第三四分位数、最大值，以及（如果适用）基于四分位距的异常值。

`sns.boxplot()`中的`y`参数是可选的。如果省略，绘图函数将在图中创建一个单独的箱体。

![](img/6e628ac1c086fd818d183bb19f05be65_131_0.png)

图3.25 按一天中的时间绘制的总账单Seaborn箱线图

```python
box, ax = plt.subplots()

# the y is optional, but x would have to be a numeric variable
sns.boxplot(data=tips, x='time', y='total_bill', ax=ax)

ax.set_title('Box Plot of Total Bill by Time of Day')
ax.set_xlabel('Time of Day')
ax.set_ylabel('Total Bill')

plt.show()
```

### 3.4.2.7 小提琴图

箱线图是一种经典的统计可视化方法，但它可能会掩盖数据的底层分布。小提琴图（图3.26）可以显示与箱线图相同的值，但将“箱体”绘制为核密度估计。这有助于保留更多关于数据的视觉信息，因为仅绘制摘要统计量可能会产生误导，正如安斯库姆四重奏（第3.2.1节）所展示的那样。

```python
violin, ax = plt.subplots()

sns.violinplot(data=tips, x='time', y='total_bill', ax=ax)

ax.set_title('Violin plot of total bill by time of day')
ax.set_xlabel('Time of day')
ax.set_ylabel('Total Bill')

plt.show()
```

## 第3章 绘图基础

![](img/6e628ac1c086fd818d183bb19f05be65_132_0.png)

图3.26 按一天中的时间绘制的总账单Seaborn小提琴图

我们现在可以看到小提琴图与箱线图的关系。在图3.27中，我们将创建一个包含2个坐标轴（即子图）的图形。

```python
# create the figure with 2 subplots
box_violin, (ax1, ax2) = plt.subplots(nrows=1, ncols=2)

sns.boxplot(data=tips, x='time', y='total_bill', ax=ax1)
sns.violinplot(data=tips, x='time', y='total_bill', ax=ax2)

# set the titles
ax1.set_title('Box Plot')
ax1.set_xlabel('Time of day')
ax1.set_ylabel('Total Bill')

ax2.set_title('Violin Plot')
ax2.set_xlabel('Time of day')
ax2.set_ylabel('Total Bill')

box_violin.suptitle("Comparison of Box Plot with Violin Plot")

# space out the figure so labels do not overlap
box_violin.set_tight_layout(True)

plt.show()
```

![](img/6e628ac1c086fd818d183bb19f05be65_133_0.png)

图3.27 箱线图与小提琴图的比较

### 3.4.2.8 成对关系

当你主要拥有数值型数据时，可以使用`sns.pairplot()`来可视化所有成对关系。该函数将为每对变量绘制散点图，并为单变量数据绘制直方图（图3.28）。

```python
fig = sns.pairplot(data=tips)

fig.figure.suptitle(
    'Pairwise Relationships of the Tips Data', y=1.03
)

plt.show()
```

使用`sns.pairplot()`的一个缺点是存在冗余信息；也就是说，可视化的上半部分与下半部分相同。我们可以使用`sns.PairGrid()`来手动分配上半部分和下半部分的图表。该图如图3.29所示。

```python
# create a PairGrid, make the diagonal plots on a different scale
pair_grid = sns.PairGrid(tips, diag_sharey=False)

# set a separate function to plot the upper, bottom, and diagonal
# functions need to return an axes, not a figure
# we can use plt.scatter instead of sns.regplot
pair_grid = pair_grid.map_upper(sns.regplot)
pair_grid = pair_grid.map_lower(sns.kdeplot)
pair_grid = pair_grid.map_diag(sns.histplot)

plt.show()
```

## 第3章 绘图基础

小提琴数据的成对关系

![](img/6e628ac1c086fd818d183bb19f05be65_134_0.png)

图3.28 Seaborn成对图

### 3.4.3 多变量数据

如第3.3.3节所述，绘制多变量数据没有事实上的模板。包含更多信息的可能方法是使用颜色、大小或形状来区分图中的数据。

![](img/6e628ac1c086fd818d183bb19f05be65_135_0.png)

图3.29 上半部分和下半部分使用不同图表的Seaborn成对图

### 3.4.3.1 颜色

当我们使用`sns.violinplot()`时，可以传递`hue`参数来按性别为图表着色。我们可以通过让小提琴的每一半代表不同的性别来减少冗余信息，如图3.30所示。尝试使用和不使用`split`参数运行以下代码。

```python
violin, ax = plt.subplots()

sns.violinplot(
    data=tips,
    x="time",
    y="total_bill",
    hue="smoker", # set color based on smoker variable
    split=True,
    palette="viridis", # palette specifies the colors for hue
    ax=ax,
)

plt.show()
```

## 第3章 绘图基础

![](img/6e628ac1c086fd818d183bb19f05be65_136_0.png)

图3.30 带有`hue`参数的Seaborn小提琴图

`hue`参数也可以传递给其他各种绘图函数。图3.31展示了它在`sns.lmplot()`中的用法。

```python
# note the use of lmplot instead of regplot to return a figure
scatter = sns.lmplot(
    data=tips,
    x="total_bill",
    y="tip",
    hue="smoker",
    fit_reg=False,
    palette="viridis",
)

plt.show()
```

我们可以通过将一个分类变量作为`hue`参数传递，使我们的成对图更有意义。图3.32展示了这种方法在`sns.pairplot()`中的应用。

```python
fig = sns.pairplot(
    tips,
    hue="time",
    palette="viridis",
    height=2,  # facet height to make the entire figure smaller
)
plt.show()
```

![](img/6e628ac1c086fd818d183bb19f05be65_137_0.png)

图3.31 带有`hue`参数的Seaborn lmplot图

### 3.4.3.2 大小和形状

使用点大小可以作为向图表添加更多信息的另一种方式。然而，这个选项应该谨慎使用，因为人眼不太擅长比较面积。图3.33展示了在`sns.scatterplot()`函数中使用`hue`表示颜色，使用`size`表示点大小。

```python
fig, ax = plt.subplots()

sns.scatterplot(
    data=tips,
    x="total_bill",
    y="tip",
    hue="time",
    size="size",
    palette="viridis",
    ax=ax,
)

plt.show()
```

## 第3章 绘图基础

![](img/6e628ac1c086fd818d183bb19f05be65_138_0.png)

图 3.32 带有色调参数的Seaborn配对图

![](img/6e628ac1c086fd818d183bb19f05be65_138_1.png)

图 3.33 小费与总账单的散点图，按一天中的时间着色，并按餐桌大小调整点的大小

![](img/6e628ac1c086fd818d183bb19f05be65_139_0.png)

### 3.4.4 分面图

如果我们想展示更多变量怎么办？或者如果我们知道可视化需要哪种图表，但想基于一个分类变量创建多个图表怎么办？分面图正是为了满足这些需求而设计的。与我们之前在图3.5中手动对数据进行子集划分并布局坐标轴不同，Seaborn中的分面图可以为你处理这些工作。

要使用分面图，你的数据需要符合Hadley Wickham⁶所称的“整洁数据”⁷格式，即每一行代表数据中的一个观测值，每一列是一个变量。关于整洁数据的更多内容将在第4章讨论。

### 3.4.4.1 单个分面变量

图3.34展示了在Seaborn中重新创建的图3.5中的Anscombe四重奏数据。在Seaborn中创建分面图的关键是寻找绘图函数中的`col`或`row`参数。这里，我们使用`sns.relplot()`来创建分面散点图（`sns.scatterplot()`的文档也指出，对于分面图应使用`sns.relplot()`）。

```python
anscombe_plot = sns.relplot(
    data=anscombe,
    x="x",
    y="y",
    kind="scatter",
    col="data set",
    col_wrap=2,
    height=2,
    aspect=1.6,  # 每个分面的纵横比
)

anscombe_plot.figure.set_tight_layout(True)

plt.show()
```

6. Hadley Wickham 博士：http://hadley.nz
7. 整洁数据论文：http://vita.had.co.nz/papers/tidy-data.pdf

`col`参数是用于分面的变量，`col_wrap`参数创建一个包含两列的图形。如果我们不使用`col_wrap`参数，所有四个图表将绘制在同一行。

### 3.4.4.2 两个分面变量

我们可以在此基础上，将两个分类变量整合到分面图中。额外的分类变量可以传递给`hue`、`style`等参数。

```python
colors = {
    "Yes": "#f1a340", # 橙色
    "No" : "#998ec3" # 紫色
}
# 创建分面散点图
# 这是绘制图形所需的部分
facet2 = sns.relplot(
    data=tips,
    x="total_bill",
    y="tip",
    hue="smoker",
    style="sex",
    kind="scatter",
    col="day",
    row="time",
    palette=colors,
    height=1.7,  # 调整以适应页面图形
)

# 以下是美化图表的部分
# 调整分面标题
facet2.set_titles(
    row_template="{row_name}",
    col_template="{col_name}"
)

# 调整图例以避免与图形重叠
sns.move_legend(
    facet2,
    loc="lower center",
    bbox_to_anchor=(0.5, 1),
    ncol=2,  # 图例列数
    title=None,  # 图例标题
    frameon=False,  # 移除图例周围的边框
)

facet2.figure.set_tight_layout(True)

plt.show()
```

### 3.4.4.3 手动创建分面图

我们在Seaborn中创建的许多图表都是坐标轴级函数。这意味着并非每个绘图函数都具有用于分面的`col`和`col_wrap`参数。相反，我们必须创建一个`FacetGrid`对象，指定要分面的变量，然后为每个分面提供单独的绘图代码。图3.36展示了我们手动创建的分面图。

![](img/6e628ac1c086fd818d183bb19f05be65_141_0.png)

## 危险提示

如果可能，请使用返回图形对象并带有`row`和`col`参数的Seaborn绘图函数进行分面（例如，`sns.relplot()`或`sns.catplot()`）。你应该选择使用这些函数，而不是手动创建`FacetGrid`对象。许多Seaborn绘图函数在需要分面时会指向另一个Seaborn函数。

```python
# 创建FacetGrid
facet = sns.FacetGrid(tips, col='time')

# 对于time的每个值，绘制total_bill的直方图
# 传递参数的方式与直接传递给sns.histplot()相同
facet.map(sns.histplot, 'total_bill')
plt.show()
```

各个分面不必是单变量图，如图3.37所示。

![](img/6e628ac1c086fd818d183bb19f05be65_142_0.png)

```python
facet = sns.FacetGrid(
    tips, col='day', hue='sex', palette="viridis"
)
facet.map(plt.scatter, 'total_bill', 'tip')
facet.add_legend()
plt.show()
```

使用分面图的另一种方式是让一个变量在x轴上分面，另一个变量在y轴上分面。我们通过传递`row`参数来实现这一点。结果如图3.38所示。

```python
facet = sns.FacetGrid(
    tips, col='time', row='smoker', hue='sex', palette="viridis"
)
facet.map(plt.scatter, 'total_bill', 'tip')
plt.show()
```

![](img/6e628ac1c086fd818d183bb19f05be65_143_0.png)

**图 3.38** 手动创建的带有两个变量分面的Seaborn图

![](img/6e628ac1c086fd818d183bb19f05be65_144_0.png)

如果你不希望所有色调元素重叠（即，你希望在散点图中实现这种行为，但在小提琴图中不希望），可以使用`sns.catplot()`函数。结果如图3.39所示。

```python
facet = sns.catplot(
    x="day",
    y="total_bill",
    hue="sex",
    data=tips,
    row="smoker",
    col="time",
    kind="violin",
)
plt.show()
```

![](img/6e628ac1c086fd818d183bb19f05be65_145_0.png)

图 3.40 使用默认Seaborn样式的基线小提琴图

### 3.4.5 Seaborn样式和主题

本章中展示的Seaborn图表都使用了默认的绘图样式。我们可以使用`sns.set_style`函数更改绘图样式。通常，此函数在代码顶部只运行一次；所有后续图表都将使用相同的样式设置。

#### 3.4.5.1 样式

Seaborn自带的样式有`darkgrid`、`whitegrid`、`dark`、`white`和`ticks`。图3.40展示了一个基础图表，图3.41展示了使用`whitegrid`样式的图表。

`with`代码块允许我们临时使用一种样式，而不将其设置为所有后续图表的默认样式。如果你想将样式设置为默认值，应使用`sns.set_style("whitegrid")`而不是`with`代码块。

```python
# 用于比较的初始图表
fig, ax = plt.subplots()
sns.violinplot(
    data=tips, x="time", y="total_bill", hue="sex", split=True, ax=ax
)

plt.show()

# 使用此命令设置全局默认样式
# sns.set_style("whitegrid")

# 临时设置样式并绘图
# 如果使用sns.set_style()，请删除with行和缩进
with sns.axes_style("darkgrid"):
    fig, ax = plt.subplots()
    sns.violinplot(
        data=tips, x="time", y="total_bill", hue="sex", split=True, ax=ax
    )

    plt.show()
```

![](img/6e628ac1c086fd818d183bb19f05be65_146_0.png)

图 3.41 使用"darkgrid" Seaborn样式的小提琴图

以下代码展示了所有样式的外观（图3.42）。

```python
seaborn_styles = ["darkgrid", "whitegrid", "dark", "white", "ticks"]

fig = plt.figure()
for idx, style in enumerate(seaborn_styles):
    plot_position = idx + 1
    with sns.axes_style(style):
        ax = fig.add_subplot(2, 3, plot_position)
        violin = sns.violinplot(
            data=tips, x="time", y="total_bill", ax=ax
        )
        violin.set_title(style)
fig.set_tight_layout(True)
plt.show()
```

#### 3.4.5.2 绘图上下文

Seaborn库提供了一组上下文，可以快速调整图形的各个部分（文本大小、线宽、坐标轴刻度大小等），以适应不同的“上下文”。本章使用的是"paper"上下文，因为它适用于印刷文本，但默认上下文是"notebook"。下面你将看到每个上下文设置的各种参数，图3.43展示了每个上下文的快速预览。

```python
contexts = pd.DataFrame(
    {
        "paper": sns.plotting_context("paper"),
        "notebook": sns.plotting_context("notebook"),
        "talk": sns.plotting_context("talk"),
        "poster": sns.plotting_context("poster"),

    }
)
print(contexts)
```

| | paper | notebook | talk | poster |
|---|---|---|---|---|
| axes.linewidth | 1.0 | 1.25 | 1.875 | 2.5 |
| grid.linewidth | 0.8 | 1.00 | 1.500 | 2.0 |
| lines.linewidth | 1.2 | 1.50 | 2.250 | 3.0 |
| lines.markersize | 4.8 | 6.00 | 9.000 | 12.0 |
| patch.linewidth | 0.8 | 1.00 | 1.500 | 2.0 |
| xtick.major.width | 1.0 | 1.25 | 1.875 | 2.5 |
| ytick.major.width | 1.0 | 1.25 | 1.875 | 2.5 |
| xtick.minor.width | 0.8 | 1.00 | 1.500 | 2.0 |
| ytick.minor.width | 0.8 | 1.00 | 1.500 | 2.0 |

## 第3章 绘图基础

![](img/6e628ac1c086fd818d183bb19f05be65_148_0.png)

| 参数 | paper | notebook | talk | poster |
|---|---|---|---|---|
| xtick.major.size | 4.8 | 6.00 | 9.000 | 12.0 |
| ytick.major.size | 4.8 | 6.00 | 9.000 | 12.0 |
| xtick.minor.size | 3.2 | 4.00 | 6.000 | 8.0 |
| ytick.minor.size | 3.2 | 4.00 | 6.000 | 8.0 |
| font.size | 9.6 | 12.00 | 18.000 | 24.0 |
| axes.labelsize | 9.6 | 12.00 | 18.000 | 24.0 |
| axes.titlesize | 9.6 | 12.00 | 18.000 | 24.0 |
| xtick.labelsize | 8.8 | 11.00 | 16.500 | 22.0 |
| ytick.labelsize | 8.8 | 11.00 | 16.500 | 22.0 |
| legend.fontsize | 8.8 | 11.00 | 16.500 | 22.0 |
| legend.title_fontsize | 9.6 | 12.00 | 18.000 | 24.0 |

```
context_styles = contexts.columns

fig = plt.figure()
for idx, context in enumerate(context_styles):
    plot_position = idx + 1
    with sns.plotting_context(context):
        ax = fig.add_subplot(2, 2, plot_position)
        violin = sns.violinplot(
            data=tips, x="time", y="total_bill", ax=ax
        )
        violin.set_title(context)
fig.set_tight_layout(True)
plt.show()
```

## 3.4.6 如何阅读 Seaborn 文档

在本章讨论 seaborn 绘图的过程中，我们谈到了来自 matplotlib 库的不同绘图对象，主要是 Axes 和 Figure 对象。对于所有基于 matplotlib 构建的绘图库，了解如何阅读文档的各个方面非常重要，这样你就可以根据自己的喜好自定义绘图。

让我们以第 3.4.2.7 节和第 3.4.2.8 节中的小提琴图（图 3.27）和配对图（图 3.28）为例，说明如何阅读对象文档。

### 3.4.6.1 Matplotlib Axes 对象

图 3.27 的代码片段如下：

```
box_violin, (ax1, ax2) = plt.subplots(nrows=1, ncols=2)

sns.boxplot(data=tips, x='time', y='total_bill', ax=ax1)
sns.violinplot(data=tips, x='time', y='total_bill', ax=ax2)

ax1.set_title('Box Plot')
ax1.set_xlabel('Time of day')
ax1.set_ylabel('Total Bill')

ax2.set_title('Violin Plot')
ax2.set_xlabel('Time of day')
ax2.set_ylabel('Total Bill')

box_violin.suptitle("Comparison of Box Plot with Violin Plot")

box_violin.set_tight_layout(True)
plt.show()
```

在这个特定的例子中，如果我们查阅 `sns.violinplot()` 的文档，我们会看到该函数返回一个 matplotlib Axes 对象。

Returns ax : matplotlib Axes
返回绘制了图形的 Axes 对象。

我们也可以确认我们创建的 `ax2` 对象是一个 Axes 对象：

```
print(type(ax2))
```

```
<class 'matplotlib.axes._subplots.AxesSubplot'>
```

由于 Axes 对象来自 matplotlib，如果我们想在 `sns.violinplot()` 函数之外对图形进行额外调整，我们需要查阅 matplotlib.axes 文档。⁸ 这里你可以找到用于创建图形标题的 `.set_title()` 方法的文档。

8. Axes API 文档：
https://matplotlib.org/stable/api/axes_api.html#module-matplotlib.axes

### 3.4.6.2 Matplotlib Figure 对象

使用上面重现的图 3.27 的相同代码，我们可以查看我们创建的 `box_violin` 对象的 `type()`，并查阅 Figure 文档。⁹

```
print(type(box_violin))
```

```
<class 'matplotlib.figure.Figure'>
```

在这里，我们可以找到用于向图形添加总标题的 `.suptitle()` 方法。

### 3.4.6.3 自定义 Seaborn 对象

图 3.28 的代码重现如下：

```
fig = sns.pairplot(data=tips)
fig.figure.suptitle(
    'Pairwise Relationships of the Tips Data', y=1.03
)
plt.show()
```

这是一个 seaborn 特有对象的例子，即 PairGrid 对象。¹⁰

```
print(type(fig))
```

```
<class 'seaborn.axisgrid.PairGrid'>
```

如果我们向下滚动到文档页面的底部，我们可以看到 PairGrid 对象的所有属性和方法。然而，我们知道 `.suptitle()` 是一个 matplotlib.Figure 方法。从页面底部的 API 文档中，我们可以看到如何通过使用 `.figure` 属性来访问底层的 Figure 对象。这就是为什么我们需要写 `.figure.suptitle()` 来获取 `sns.FacetGrid` 对象，访问 `matplotlib.Figure` 对象，然后调用 `.subtitle()` 方法。

## 3.4.7 下一代 Seaborn 接口

一个新的 seaborn 接口正在开发中。¹¹ 然而，在撰写本文时，下一代接口尚未正式发布。当正式变更发生且 API 稳定后，本书网站将提供 seaborn 部分的更新代码。¹²

9. Figure API 文档：https://matplotlib.org/stable/api/figure_api.html#module-matplotlib.figure
10. seaborn.PairGrid 文档：https://seaborn.pydata.org/generated/seaborn.PairGrid.html
11. 下一代 seaborn 接口：https://seaborn.pydata.org/nextgen/
12. Pandas for Everyone GitHub 页面：https://github.com/chendaniely/pandas_for_everyone/

![](img/6e628ac1c086fd818d183bb19f05be65_151_0.png)

图 3.44 Pandas Series 的直方图

## 3.5 Pandas 绘图方法

Pandas 对象也自带自己的绘图函数。就像在 seaborn 中一样，Pandas 内置的绘图函数只是带有预设值的 matplotlib 包装器。通常，使用 Pandas 绘图遵循 `DataFrame.plot.<PLOT_TYPE>` 或 `Series.plot.<PLOT_TYPE>` 方法。

### 3.5.1 直方图

可以使用 `Series.plot.hist()`（图 3.44）或 `DataFrame.plot.hist()`（图 3.45）函数创建直方图。

```
# 在 series 上
fig, ax = plt.subplots()
tips['total_bill'].plot.hist(ax=ax)
plt.show()
```

```
# 在 dataframe 上
# 设置 alpha 通道透明度以查看重叠的条形图
fig, ax = plt.subplots()
tips[['total_bill', 'tip']].plot.hist(alpha=0.5, bins=20, ax=ax)
plt.show()
```

### 3.5.2 密度图

核密度估计（密度）图可以使用 `DataFrame.plot.kde()` 函数创建（图 3.46）。

```
fig, ax = plt.subplots()
tips['tip'].plot.kde(ax=ax)
plt.show()
```

![](img/6e628ac1c086fd818d183bb19f05be65_152_0.png)

![](img/6e628ac1c086fd818d183bb19f05be65_152_1.png)

### 3.5.3 散点图

散点图通过使用 `DataFrame.plot.scatter()` 函数创建（图 3.47）。

![](img/6e628ac1c086fd818d183bb19f05be65_153_0.png)

图 3.47 Pandas 散点图

```
fig, ax = plt.subplots()
tips.plot.scatter(x='total_bill', y='tip', ax=ax)
plt.show()
```

### 3.5.4 六边形分箱图

六边形分箱图使用 `DataFrame.plot.hexbin()` 函数创建（图 3.48）。

```
fig, ax = plt.subplots()
tips.plot.hexbin(x='total_bill', y='tip', ax=ax)
plt.show()
```

网格大小可以通过 `gridsize` 参数进行调整（图 3.49）。

```
fig, ax = plt.subplots()
tips.plot.hexbin(x='total_bill', y='tip', gridsize=10, ax=ax)
plt.show()
```

![](img/6e628ac1c086fd818d183bb19f05be65_154_0.png)

![](img/6e628ac1c086fd818d183bb19f05be65_154_1.png)

### 3.5.5 箱线图

箱线图使用 `DataFrame.plot.box()` 函数创建（图 3.50）。

```
fig, ax = plt.subplots()
ax = tips.plot.box(ax=ax)
plt.show()
```

![](img/6e628ac1c086fd818d183bb19f05be65_155_0.png)

**图 3.50** Pandas 箱线图

## 结论

数据可视化是探索性数据分析和数据展示不可或缺的一部分。本章介绍了探索和展示数据的各种方法。随着本书的继续，我们将学习更复杂的可视化。

互联网上有无数的绘图和可视化资源。`seaborn` 文档、Pandas 可视化文档和 `matplotlib` 文档都提供了进一步调整绘图的方法（例如，颜色、线条粗细、图例位置、图形注释）。其他资源包括 `colorbrewer`，可帮助选择好的配色方案。本章提到的绘图库也有各种配色方案，可用于突出显示可视化内容。

## 4 整洁数据

哈德利·威克姆博士（Hadley Wickham, PhD）¹，R 社区中较为杰出的成员之一，在《统计软件杂志》（*Journal of Statistical Software*）的一篇论文²中引入了**整洁数据**（tidy data）的概念。整洁数据是一种构建数据集的框架，旨在使数据易于分析和可视化。可以将其视为在数据清洗时应追求的目标。一旦你理解了什么是整洁数据，这一知识将使你的数据分析、可视化和收集工作变得容易得多。

什么是整洁数据？哈德利·威克姆的论文将其定义为满足以下标准：（1）每一行是一个观测值，（2）每一列是一个变量，（3）每种观测单元构成一个表。

《R for Data Science》³一书中的新定义则侧重于单个数据集（即表）：

1.  每个变量必须有自己的列。
2.  每个观测值必须有自己的行。
3.  每个值必须有自己的单元格。

本章将通过威克姆论文中的示例，介绍整理数据的各种方法。

## 学习目标

本章的概念图可在图 A.4 中找到。

-   识别整洁数据的组成部分
-   识别常见的数据错误
-   使用函数和方法处理和整理数据

### 关于本章的说明

本章使用的数据在加载到 Pandas（第 9 章）时，缺失值将显示为 NaN。在原始 CSV 文件中，它们显示为空值。我通常尽量避免在书中进行前向引用，但我认为整洁数据的概念值得在书中更早的位置介绍，因为它对于我们应该如何从技术上（而非伦理上）思考数据至关重要，因此本章被移到了书的前面，而无需先介绍更详细的数据处理步骤。我本可以修改数据集使其没有缺失值，但选择不这样做，因为（1）这将不再遵循威克姆“整洁数据”论文中使用的数据，（2）这将是一个不太真实的数据集。

¹ 哈德利·威克姆博士：http://hadley.nz
² 整洁数据论文：http://vita.had.co.nz/papers/tidy-data.pdf
³ 《R for Data Science》一书：https://r4ds.had.co.nz/tidy-data.html

## 4.1 列包含值，而非变量

数据可能包含值而非变量的列。这通常是数据收集和展示的便捷格式。

### 4.1.1 固定一列

我们将使用皮尤研究中心（Pew Research Center）关于美国收入和宗教的数据来说明如何处理包含值而非变量的列。

```python
import pandas as pd
pew = pd.read_csv('data/pew.csv')
```

当我们查看这个数据集时，可以看到并非每一列都是一个变量。与收入相关的值分散在多个列中。所示格式在表格中呈现数据时是一个很好的选择，但对于数据分析，应该重塑表格，使其包含宗教、收入和计数变量。

```python
# 仅显示前几列
print(pew.iloc[:, 0:5])
```

| | religion | <$10k | $10-20k | $20-30k | $30-40k |
|---|---|---|---|---|---|
| 0 | Agnostic | 27 | 34 | 60 | 81 |
| 1 | Atheist | 12 | 27 | 37 | 52 |
| 2 | Buddhist | 27 | 21 | 30 | 34 |
| 3 | Catholic | 418 | 617 | 732 | 670 |
| 4 | Don't know/refused | 15 | 14 | 15 | 11 |
| ... | ... | ... | ... | ... | ... |
| 13 | Orthodox | 13 | 17 | 23 | 32 |
| 14 | Other Christian | 9 | 7 | 11 | 13 |
| 15 | Other Faiths | 20 | 33 | 40 | 46 |
| 16 | Other World Religions | 5 | 2 | 3 | 4 |
| 17 | Unaffiliated | 217 | 299 | 374 | 365 |

[18 行 x 5 列]

这种数据视图也被称为“宽”数据。要将其转换为“长”的整洁数据格式，我们需要对数据框进行逆透视/融化/聚集（取决于我们使用的统计编程语言）。

> **注意**
> 我通常使用 R 世界的术语，用“透视”（pivot）来指代从宽数据到长数据以及反向的转换。我通常会用“透视更长”（pivot longer）来指定从宽数据到长数据的方向，用“透视更宽”（pivot wider）来指定从长数据到宽数据的方向。
> 在本章中，“透视更长”将指数据框的 `.melt()` 方法，“透视更宽”将指数据框的 `.pivot()` 方法。

Pandas 数据框有一个名为 `.melt()` 的方法，可以将数据框重塑为整洁格式，它接受几个参数：

-   `id_vars` 是一个容器（列表、元组、ndarray），表示将保持不变的变量。
-   `value_vars` 标识你想要融化（或逆透视）的列。默认情况下，它会融化 `id_vars` 参数中未指定的所有列。
-   `var_name` 是一个字符串，用于 `value_vars` 被融化后的新列名。默认情况下，它将被命名为 `variable`。
-   `value_name` 是一个字符串，用于表示 `var_name` 的值的新列名。默认情况下，它将被命名为 `value`。

```python
# 我们不需要指定 value_vars，因为我们想要透视
# 除了 'religion' 列之外的所有列
pew_long = pew.melt(id_vars='religion')

print(pew_long)
```

| | religion | variable | value |
|---|---|---|---|
| 0 | Agnostic | <$10k | 27 |
| 1 | Atheist | <$10k | 12 |
| 2 | Buddhist | <$10k | 27 |
| 3 | Catholic | <$10k | 418 |
| 4 | Don't know/refused | <$10k | 15 |
| ... | ... | ... | ... |
| 175 | Orthodox | Don't know/refused | 73 |
| 176 | Other Christian | Don't know/refused | 18 |
| 177 | Other Faiths | Don't know/refused | 71 |
| 178 | Other World Religions | Don't know/refused | 8 |
| 179 | Unaffiliated | Don't know/refused | 597 |

[180 行 x 3 列]

> **注意**
> `.melt()` 方法也作为 pandas 函数 `pd.melt()` 存在。以下两行代码是等效的：

```python
# melt 方法
pew_long = pew.melt(id_vars='religion')

## melt 函数
pew_long = pd.melt(pew, id_vars='religion')
```

在内部，`.melt()` 方法将函数调用重定向到 Pandas 的 `pd.melt()` 函数。`.melt()` 方法表示法是为了使 Pandas API 更一致，也允许我们进行方法链（附录 U）。

我们可以更改默认值，以便为融化/逆透视的列命名。

```python
pew_long = pew.melt(
    id_vars="religion", var_name="income", value_name="count"
)

print(pew_long)
```

| | religion | income | count |
|---|---|---|---|
| 0 | Agnostic | <$10k | 27 |
| 1 | Atheist | <$10k | 12 |
| 2 | Buddhist | <$10k | 27 |
| 3 | Catholic | <$10k | 418 |
| 4 | Don't know/refused | <$10k | 15 |
| ... | ... | ... | ... |
| 175 | Orthodox | Don't know/refused | 73 |
| 176 | Other Christian | Don't know/refused | 18 |
| 177 | Other Faiths | Don't know/refused | 71 |
| 178 | Other World Religions | Don't know/refused | 8 |
| 179 | Unaffiliated | Don't know/refused | 597 |

[180 行 x 3 列]

### 4.1.2 固定多列

并非每个数据集都有一列可以保持固定，同时你逆透视其他列。例如，考虑 Billboard 数据集。

```python
billboard = pd.read_csv('data/billboard.csv')

# 查看前几行和前几列
print(billboard.iloc[0:5, 0:16])
```

| | year | artist | track | time | date.entered | wk1 | wk2 | wk3 | wk4 | wk5 | wk6 | wk7 | wk8 | wk9 | wk10 | wk11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 2000 | 2 Pac | Baby Don't Cry (Keep... | 4:22 | 2000-02-26 | 87 | 82.0 | 72.0 | 77.0 | 87.0 | 94.0 | 99.0 | NaN | NaN | NaN | NaN |
| 1 | 2000 | 2Ge+her | The Hardest Part Of ... | 3:15 | 2000-09-02 | 91 | 87.0 | 92.0 | NaN | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| 2 | 2000 | 3 Doors Down | Kryptonite | 3:53 | 2000-04-08 | 81 | 70.0 | 68.0 | 67.0 | 66.0 | 57.0 | 54.0 | 53.0 | 51.0 | 51.0 | 51.0 |
| 3 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | 76 | 76.0 | 72.0 | 69.0 | 67.0 | 65.0 | 55.0 | 59.0 | 62.0 | 61.0 | 61.0 |
| 4 | 2000 | 504 Boyz | Wobble Wobble | 3:35 | 2000-04-15 | 57 | 34.0 | 25.0 | 17.0 | 17.0 | 31.0 | 36.0 | 49.0 | 53.0 | 57.0 | 64.0 |

你可以看到这里每一周都有自己的列。同样，这种数据形式本身没有*错*。以这种形式输入数据可能很容易，而且当数据以表格形式呈现时，理解其含义也快得多。然而，有时你可能需要融化数据。例如，如果你想创建每周评分的分面图，分面变量需要是数据框中的一列。

```python
# 使用列表来引用多个变量
billboard_long = billboard.melt(
    id_vars=["year", "artist", "track", "time", "date.entered"],
    var_name="week",
    value_name="rating",
)

print(billboard_long)
```

| | year | artist | track | time | date.entered | week | rating |
|---|---|---|---|---|---|---|---|
| 0 | 2000 | 2 Pac | Baby Don't Cry (Keep... | 4:22 | 2000-02-26 | wk1 | 87.0 |
| 1 | 2000 | 2Ge+her | The Hardest Part Of ... | 3:15 | 2000-09-02 | wk1 | 91.0 |
| 2 | 2000 | 3 Doors Down | Kryptonite | 3:53 | 2000-04-08 | wk1 | 81.0 |
| 3 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk1 | 76.0 |
| 4 | 2000 | 504 Boyz | Wobble Wobble | 3:35 | 2000-04-15 | wk1 | 57.0 |
| ... | ... | ... | ... | ... | ... | ... | ... |
| 24087 | 2000 | Yankee Grey | Another Nine Minutes | 3:10 | 2000-04-29 | wk76 | NaN |
| 24088 | 2000 | Yearwood, Trisha | Real Live Woman | 3:55 | 2000-04-01 | wk76 | NaN |
| 24089 | 2000 | Ying Yang Twins | Whistle While You Tw... | 4:19 | 2000-03-13 | wk76 | NaN |
| 24090 | 2000 | Zombie Nation | Kernkraft 400 | 3:30 | 2000-09-02 | wk76 | NaN |
| 24091 | 2000 | matchbox twenty | Bent | 4:12 | 2000-04-22 | wk76 | NaN |

## 4.2 列中包含多个变量

有时，数据集中的列可能代表多个变量。例如，在处理健康数据时，这种格式很常见。为了说明这种情况，我们来看一下埃博拉数据集。

```python
ebola = pd.read_csv('data/country_timeseries.csv')
print(ebola.columns)
```

```
Index(['Date', 'Day', 'Cases_Guinea', 'Cases_Liberia',
       'Cases_SierraLeone', 'Cases_Nigeria', 'Cases_Senegal',
       'Cases_UnitedStates', 'Cases_Spain', 'Cases_Mali',
       'Deaths_Guinea', 'Deaths_Liberia', 'Deaths_SierraLeone',
       'Deaths_Nigeria', 'Deaths_Senegal', 'Deaths_UnitedStates',
       'Deaths_Spain', 'Deaths_Mali'],
      dtype='object')
```

```python
# 打印选定的行和列
print(ebola.iloc[:5, [0, 1, 2, 10]])
```

```
         Date  Day  Cases_Guinea  Deaths_Guinea
0  1/5/2015  289        2776.0         1786.0
1  1/4/2015  288        2775.0         1781.0
2  1/3/2015  287        2769.0         1767.0
3  1/2/2015  286           NaN            NaN
4  12/31/2014  284        2730.0         1739.0
```

列名 `Cases_Guinea` 和 `Deaths_Guinea` 实际上包含了两个变量：个体状态（分别是病例和死亡）以及国家名称（几内亚）。数据还以宽格式排列，需要使用 `.melt()` 方法进行重塑。

首先，让我们解决我们已知如何解决的问题，将数据熔化成长格式。

```python
ebola_long = ebola.melt(id_vars=['Date', 'Day'])
```

```python
print(ebola_long)
```

```
         Date  Day       variable   value
0  1/5/2015  289  Cases_Guinea  2776.0
1  1/4/2015  288  Cases_Guinea  2775.0
2  1/3/2015  287  Cases_Guinea  2769.0
3  1/2/2015  286  Cases_Guinea      NaN
4  12/31/2014  284  Cases_Guinea  2730.0
...        ...  ...           ...     ...
1947    3/27/2014    5    Deaths_Mali    NaN
1948    3/26/2014    4    Deaths_Mali    NaN
1949    3/25/2014    3    Deaths_Mali    NaN
1950    3/24/2014    2    Deaths_Mali    NaN
1951    3/22/2014    0    Deaths_Mali    NaN

[1952 rows x 4 columns]
```

从概念上讲，感兴趣的列可以根据列名中的下划线 `_` 进行拆分。第一部分将成为新的状态列，第二部分将成为新的国家列。这需要在 Python 中进行一些字符串解析和拆分（更多内容见第 11 章）。在 Python 中，字符串是一个对象，类似于 Pandas 中的 Series 和 DataFrame 对象。第 2 章展示了 Series 可以有 `.mean()` 等方法，DataFrame 可以有 `.to_csv()` 等方法。字符串也有方法。在本例中，我们将使用 `.split()` 方法，该方法接受一个字符串并根据给定的分隔符将其“拆分”。默认情况下，`.split()` 会根据空格拆分字符串，但在我们的示例中，我们可以传入下划线 `_`。要访问字符串方法，我们需要使用 `.str.` 属性。`.str.` 是一种特殊类型的属性，Pandas 称之为“访问器”，因为它可以“访问”字符串方法（有关字符串的更多信息，请参见第 11 章）。访问 Python 字符串方法允许我们对整个列进行操作。这将是分离存储在每个值中的多个信息的关键。

### 4.2.1 逐个拆分并添加列

我们可以使用 `.str` 访问器调用 `.split()` 方法并传入下划线 `_`。

```python
# 获取变量列
# 访问字符串方法
# 并根据分隔符拆分列
variable_split = ebola_long.variable.str.split('_')

print(variable_split[:5])
```

```
0    [Cases, Guinea]
1    [Cases, Guinea]
2    [Cases, Guinea]
3    [Cases, Guinea]
4    [Cases, Guinea]
Name: variable, dtype: object
```

在下划线处拆分后，值以列表形式返回。我们可以通过以下方式判断它是一个列表：

1.  了解 Python 基础字符串对象上的 `.split()` 方法⁴
2.  直观地看到输出中的方括号 `[ ]`
3.  获取 Series 中某个项目的 `type()`

⁴ 字符串 `.split()` 文档：https://docs.python.org/3/library/stdtypes.html#str.split

```python
# 整个容器
print(type(variable_split))
```

```
<class 'pandas.core.series.Series'>
```

```python
# 容器中的第一个元素
print(type(variable_split[0]))
```

```
<class 'list'>
```

现在列已被拆分成多个部分，下一步是将这些部分分配给新列。但是，首先我们需要提取所有索引为 0 的元素作为状态列，索引为 1 的元素作为国家列。为此，我们需要再次访问字符串方法，然后使用 `.get()` 方法为每一行“获取”我们想要的索引。

```python
status_values = variable_split.str.get(0)
country_values = variable_split.str.get(1)
```

```python
print(status_values)
```

```
0         Cases
1         Cases
2         Cases
3         Cases
4         Cases
...
1947    Deaths
1948    Deaths
1949    Deaths
1950    Deaths
1951    Deaths
Name: variable, Length: 1952, dtype: object
```

现在我们有了想要的向量，可以将它们添加到数据框中。

```python
ebola_long['status'] = status_values
ebola_long['country'] = country_values
```

```python
print(ebola_long)
```

| Date | Day | variable | value | status | country |
|---|---|---|---|---|---|
| 1/5/2015 | 289 | Cases_Guinea | 2776.0 | Cases | Guinea |
| 1/4/2015 | 288 | Cases_Guinea | 2775.0 | Cases | Guinea |
| 1/3/2015 | 287 | Cases_Guinea | 2769.0 | Cases | Guinea |
| 1/2/2015 | 286 | Cases_Guinea | NaN | Cases | Guinea |
| 12/31/2014 | 284 | Cases_Guinea | 2730.0 | Cases | Guinea |
| ... | ... | ... | ... | ... | ... |
| 3/27/2014 | 5 | Deaths_Mali | NaN | Deaths | Mali |
| 3/26/2014 | 4 | Deaths_Mali | NaN | Deaths | Mali |
| 3/25/2014 | 3 | Deaths_Mali | NaN | Deaths | Mali |
| 3/24/2014 | 2 | Deaths_Mali | NaN | Deaths | Mali |
| 3/22/2014 | 0 | Deaths_Mali | NaN | Deaths | Mali |

[1952 rows x 6 columns]

### 4.2.2 单步拆分与合并

实际上，我们可以在单步中完成上述操作。如果我们查看 `.str.split()` 方法的文档（您可以通过访问 Pandas API 文档 > Series > 字符串处理 (.str.) > `.split()` 方法⁵），会发现一个名为 `expand` 的参数，默认值为 `False`，但当我们将其设置为 `True` 时，它将返回一个 DataFrame，其中每个拆分结果都在单独的列中，而不是一个包含列表容器的 Series。

```python
# 重置我们的 ebola_long 数据
ebola_long = ebola.melt(id_vars=['Date', 'Day'])

# 使用 expand 将列按 _ 拆分为数据框
variable_split = ebola_long.variable.str.split('_', expand=True)

print(variable_split)
```

```
        0       1
0    Cases  Guinea
1    Cases  Guinea
2    Cases  Guinea
3    Cases  Guinea
4    Cases  Guinea
...    ...     ...
1947  Deaths    Mali
1948  Deaths    Mali
1949  Deaths    Mali
1950  Deaths    Mali
1951  Deaths    Mali

[1952 rows x 2 columns]
```

从这里开始，我们实际上可以使用 Python 和 Pandas 的多重赋值特性（附录 Q），直接将新拆分的列分配到原始 DataFrame 中。由于我们的输出 `variable_split` 返回了一个包含两列的 DataFrame，我们可以为 `ebola_long` DataFrame 分配两个新列。

⁵ Series.str.split() 方法文档：https://pandas.pydata.org/docs/reference/api/pandas.Series.str.split.html#pandas.Series.str.split

```python
ebola_long[['status', 'country']] = variable_split
```

```python
print(ebola_long)
```

| Date | Day | variable | value | status | country |
|---|---|---|---|---|---|
| 1/5/2015 | 289 | Cases_Guinea | 2776.0 | Cases | Guinea |
| 1/4/2015 | 288 | Cases_Guinea | 2775.0 | Cases | Guinea |
| 1/3/2015 | 287 | Cases_Guinea | 2769.0 | Cases | Guinea |
| 1/2/2015 | 286 | Cases_Guinea | NaN | Cases | Guinea |
| 12/31/2014 | 284 | Cases_Guinea | 2730.0 | Cases | Guinea |
| ... | ... | ... | ... | ... | ... |
| 3/27/2014 | 5 | Deaths_Mali | NaN | Deaths | Mali |
| 3/26/2014 | 4 | Deaths_Mali | NaN | Deaths | Mali |
| 3/25/2014 | 3 | Deaths_Mali | NaN | Deaths | Mali |
| 3/24/2014 | 2 | Deaths_Mali | NaN | Deaths | Mali |
| 3/22/2014 | 0 | Deaths_Mali | NaN | Deaths | Mali |

[1952 rows x 6 columns]

您也可以选择使用连接（`pd.concat()`）函数调用来完成此操作（第 6 章）。

## 4.3 变量同时存在于行和列中

有时，数据的格式会使得变量同时存在于行和列中——也就是说，以本章前面章节描述的格式的某种组合形式存在。整理此类数据所需的大部分方法已经介绍过（`.melt()` 和使用 `.str.` 访问器属性进行的一些字符串解析）。剩下要展示的是，如果一列数据实际上包含两个变量而不是一个变量会发生什么。在这种情况下，我们必须将变量“透视”成单独的列，即从长数据转换为宽数据。

```python
weather = pd.read_csv('data/weather.csv')
print(weather.iloc[:5, :11])
```

| id | year | month | element | d1 | d2 | d3 | d4 | d5 | d6 | d7 |
|---|---|---|---|---|---|---|---|---|---|---|
| MX17004 | 2010 | 1 | tmax | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| MX17004 | 2010 | 1 | tmin | NaN | NaN | NaN | NaN | NaN | NaN | NaN |
| MX17004 | 2010 | 2 | tmax | NaN | 27.3 | 24.1 | NaN | NaN | NaN | NaN |
| MX17004 | 2010 | 2 | tmin | NaN | 14.4 | 14.4 | NaN | NaN | NaN | NaN |
| MX17004 | 2010 | 3 | tmax | NaN | NaN | NaN | NaN | 32.1 | NaN | NaN |

天气数据包括每月（`month`）每天（`d1`、`d2`、...、`d31`）记录的最低（`tmin`）和最高（`tmax`）温度。`element` 列包含需要透视成更宽格式以成为新列的变量，而日期变量需要熔化成行值。

## 第四章 整洁数据

同样，当前格式的数据本身并无问题。它只是不适合进行分析，尽管这种格式在报告中呈现数据时可能很有帮助。我们首先来修正日期值。

```python
weather_melt = weather.melt(
    id_vars=["id", "year", "month", "element"],
    var_name="day",
    value_name="temp",
)
```

```python
print(weather_melt)
```

```
      id  year  month element  day  temp
0  MX17004  2010      1    tmax   d1   NaN
1  MX17004  2010      1    tmin   d1   NaN
2  MX17004  2010      2    tmax   d1   NaN
3  MX17004  2010      2    tmin   d1   NaN
4  MX17004  2010      3    tmax   d1   NaN
..      ...   ...    ...     ...  ...   ...
677  MX17004  2010     10    tmin  d31   NaN
678  MX17004  2010     11    tmax  d31   NaN
679  MX17004  2010     11    tmin  d31   NaN
680  MX17004  2010     12    tmax  d31   NaN
681  MX17004  2010     12    tmin  d31   NaN

[682 rows x 6 columns]
```

接下来，我们需要将存储在 `element` 列中的变量进行透视。

```python
weather_tidy = weather_melt.pivot_table(
    index=['id', 'year', 'month', 'day'],
    columns='element',
    values='temp'
)
```

```python
print(weather_tidy)
```

```
element         tmax  tmin
id       year month day      
MX17004  2010 1     d30  27.8  14.5
                2     d11  29.7  13.4
                      d2   27.3  14.4
                      d23  29.9  10.7
                      d3   24.1  14.4
...
```

查看透视后的表格，我们注意到 `element` 列中的每个值现在都成为了一个独立的列。我们可以让这个表格保持当前状态，但也可以将分层列展平。

```python
weather_tidy_flat = weather_tidy.reset_index()
print(weather_tidy_flat)
```

```
element id year month day tmax tmin
0 MX17004 2010 1 d30 27.8 14.5
1 MX17004 2010 2 d11 29.7 13.4
2 MX17004 2010 2 d2 27.3 14.4
3 MX17004 2010 2 d23 29.9 10.7
4 MX17004 2010 2 d3 24.1 14.4
.. ... ... ... ... ... ...
28 MX17004 2010 11 d27 27.7 14.2
29 MX17004 2010 11 d26 28.1 12.1
30 MX17004 2010 11 d4 27.2 12.0
31 MX17004 2010 12 d1 29.9 13.8
32 MX17004 2010 12 d6 27.8 10.5

[33 rows x 6 columns]
```

同样，我们也可以不使用中间数据框来应用这些方法：

```python
weather_tidy = (
    weather_melt
    .pivot_table(
        index=['id', 'year', 'month', 'day'],
        columns='element',
        values='temp')
    .reset_index()
)

print(weather_tidy)
```

```
element id year month day tmax tmin
0 MX17004 2010 1 d30 27.8 14.5
1 MX17004 2010 2 d11 29.7 13.4
2 MX17004 2010 2 d2 27.3 14.4
3 MX17004 2010 2 d23 29.9 10.7
4 MX17004 2010 2 d3 24.1 14.4
.. ... ... ... ... ... ...
28 MX17004 2010 11 d27 27.7 14.2
29 MX17004 2010 11 d26 28.1 12.1
30 MX17004 2010 11 d4 27.2 12.0
31 MX17004 2010 12 d1 29.9 13.8
32 MX17004 2010 12 d6 27.8 10.5

[33 rows x 6 columns]
```

## 结论

本章探讨了如何将数据重塑为有利于数据分析、可视化和收集的格式。我们应用了 Hadley Wickham 的“整洁数据”论文中的概念，展示了重塑数据的各种函数和方法。这是一项重要的技能，因为某些函数需要数据以特定的形状（无论是否整洁）组织才能工作。了解如何重塑数据对于数据科学家和分析师来说都是一项重要技能。

## 第五章 应用函数

学习 `.apply()` 方法是数据清洗过程的基础。它也封装了编程中的关键概念，主要是编写函数。`.apply()` 方法接受一个函数，并将其应用于（即运行）DataFrame 的每一行或每一列，而无需你为每个元素单独编写代码。

如果你以前编程过，那么 apply 的概念应该很熟悉。它类似于编写一个 `for` 循环遍历每一行或每一列并调用函数，或者对函数进行 `map()` 调用。通常，这是在数据框上应用函数的首选方式，因为它通常比在 Python 中编写 `for` 循环快得多。

如果你以前没有编程过，那么准备好看看我们如何轻松地将自定义计算整合到我们的数据中，并且可以轻松地重复应用。

## 学习目标

本章的概念图可以在图 A.1 中找到。

- 创建和使用函数
- 使用 `.apply()` 方法在 Series 和 DataFrame 上迭代执行计算
- 识别 Series 和 DataFrame 的哪些部分被传递给 `.apply()`
- 使用 Python 装饰器创建向量化函数

### 关于本章的说明

本章在第二版中也从后面的章节提前了。这是本书中少数几个完全依赖一个简单示例来简化说明的部分之一。稍后，我们将能够在此基础上构建本章所教授的技能。

### 5.1 函数入门

函数是使用 `.apply()` 方法的核心元素。附录 O 中有关于函数的更多信息，但这里是一个快速介绍。

函数是组织和重用 Python 代码的一种方式。如果你发现自己处于复制/粘贴代码并只更改其中几个部分的情况，那么很可能，复制的代码可以写成一个函数。要创建一个函数，我们需要定义它（使用 `def` 关键字）。函数体需要缩进。

PEP8 Python 代码风格指南建议使用四个空格进行缩进。由于水平空间限制，本书使用两个空格进行缩进，但我最近转而使用制表符进行缩进，因为它能创建更易于访问的代码，并且对使用盲文阅读器的人更友好。¹

基本的函数骨架如下所示：

```python
def my_function(): # 定义一个名为 my_function 的新函数
    # 函数代码的
    # 缩进
    pass # 这个语句是为了使函数成为有效的空函数
```

由于 Pandas 用于数据分析，让我们编写一些更“有用”的函数：

- 对给定值求平方
- 接受两个数字并计算它们的平均值

```python
def my_sq(x):
    """对给定值求平方
    """
    return x ** 2

def avg_2(x, y):
    """计算两个数字的平均值
    """
    return (x + y) / 2
```

三引号 `"""` 内的文本是“文档字符串”。它是你查看函数帮助文档时出现的文本。你也可以使用这样的文档字符串为你编写的函数创建自己的文档。

我们在整本书中一直在使用函数（和方法）。如果我们想使用自己创建的函数，我们可以像调用从库中加载的函数一样调用它们。

```python
my_calc_1 = my_sq(4)
print(my_calc_1)
```

```
16
```

```python
my_calc_2 = avg_2(10, 20)
print(my_calc_2)
```

```
15.0
```

> 1. 为了可访问性使用制表符：https://alexandersandberg.com/articles/default-to-tabs-instead-of-spaces-for-an-accessible-first-environment/

### 5.2 应用（基础）

现在我们知道如何编写函数了，如何在 Pandas 中使用它们呢？在使用 DataFrame 时，你更可能希望将函数应用于数据的行或列。
这是一个包含两列的模拟数据框。

```python
import pandas as pd

df = pd.DataFrame({"a": [10, 20, 30], "b": [20, 30, 40]})
print(df)
```

```
   a   b
0  10  20
1  20  30
2  30  40
```

我们可以对 Series（即单个列或行）使用 `.apply()` 应用我们的函数。
出于教学目的，让我们使用我们编写的函数对 'a' 列求平方。在这个过于简化的例子中，我们本可以直接对该列求平方。

```python
print(df['a'] ** 2)
```

```
0    100
1    400
2    900
Name: a, dtype: int64
```

当然，那样我们就无法使用自己编写的函数了。

#### 5.2.1 在 Series 上应用

在我们的例子中，如果我们使用单个方括号 `[ ]` 对单个列或行进行子集选择，我们得到的对象的 `type()` 是一个 Pandas Series。

```python
# 获取第一列
print(type(df['a']))
```

```
<class 'pandas.core.series.Series'>
```

```python
# 获取第一行
print(type(df.iloc[0]))
```

```
<class 'pandas.core.series.Series'>
```

## 第五章 应用函数

Series 有一个名为 `.apply()` 的方法。² 要使用 `.apply()` 方法，我们需要将希望应用于 Series 中每个元素的函数传递给它。
例如，如果我们想对列 a 中的每个值求平方，可以这样做：

```python
# 将我们的平方函数应用于 'a' 列
sq = df['a'].apply(my_sq)
print(sq)
```

```
0    100
1    400
2    900
Name: a, dtype: int64
```

> **注意**
> 当我们将函数传递给 `.apply()` 时，不需要使用圆括号 `( )`，我们传递的是 `my_sq` 而不是 `my_sq()`。
> 用更专业的术语来说，这被称为“函数工厂”，我们向 `.apply()` 提供的是要使用的函数的引用，而不是在此时调用该函数。

让我们在此基础上，编写一个接受两个参数的函数来扩展这个例子。第一个参数是一个值，第二个参数是我们要将该值提升到的指数。到目前为止，在我们的 `my_sq()` 函数中，我们“硬编码”了指数 2。

```python
def my_exp(x, e):
    return x ** e
```

现在，如果我们想使用这个函数，就必须为它提供两个参数。

```python
# 传入指数，3
cubed = my_exp(2, 3)
print(cubed)
```

```
8
```

```python
# 如果我们没有传入所有参数
my_exp(2)
```

```
TypeError: my_exp() missing 1 required positional argument: 'e'
```

然而，如果我们想将函数应用于 Series，就需要传入第二个参数。为此，我们将第二个参数作为**关键字参数**传递给 `.apply()`。

² Series apply 文档：https://pandas.pydata.org/docs/reference/api/pandas.Series.apply.html

```python
# 指数 e 设为 2
ex = df['a'].apply(my_exp, e=2)
print(ex)
```

```
0    100
1    400
2    900
Name: a, dtype: int64
```

```python
# 指数 e 设为 3
ex = df['a'].apply(my_exp, e=3)
print(ex)
```

```
0     1000
1     8000
2    27000
Name: a, dtype: int64
```

### 5.2.2 在 DataFrame 上应用函数

既然我们已经了解了如何在单维 Series 上应用函数，让我们看看在处理 DataFrame 时语法有何变化。这是之前用过的示例 DataFrame：

```python
df = pd.DataFrame({"a": [10, 20, 30], "b": [20, 30, 40]})
print(df)
```

```
    a   b
0  10  20
1  20  30
2  30  40
```

DataFrame 通常至少有两个维度。因此，当我们在 DataFrame 上应用函数时，首先需要指定沿哪个轴应用函数——例如，逐列或逐行。
让我们先编写一个函数，它接受一个值并打印出给定的值。下面的函数没有返回语句，它只是将我们传入的内容显示在屏幕上。

```python
def print_me(x):
    print(x)
```

让我们在 DataFrame 上 `.apply()` 这个函数。语法与在 Series 上使用 `.apply()` 方法类似，但这次我们需要指定是希望函数逐列还是逐行应用。

如果我们希望函数逐列工作，可以将 `axis=0` 或 `axis="index"` 参数传递给 `.apply()`。如果我们希望函数逐行工作，可以将 `axis=1` 或 `axis="columns"` 参数传递给 `.apply()`。³

³ 我发现 axis 参数的 "index" 和 "column" 文本规范有些反直觉，所以我通常会使用 0/1 符号并加上注释来指定。实际上，出于性能原因，你几乎永远不会设置 `axis=1` 或 `axis="columns"`。

#### 5.2.2.1 逐列操作

当以逐列方式（即对每一列）使用函数时，在 `.apply()` 中使用 `axis=0` 参数（默认值）。

```python
df.apply(print_me, axis=0)
```

```
0    10
1    20
2    30
Name: a, dtype: int64
0    20
1    30
2    40
Name: b, dtype: int64

   0
a  None
b  None
```

将此输出与以下内容进行比较：

```python
print(df['a'])
```

```
0    10
1    20
2    30
Name: a, dtype: int64
```

```python
print(df['b'])
```

```
0    20
1    30
2    40
Name: b, dtype: int64
```

你可以看到输出完全相同。当你在 DataFrame 上应用函数时（本例中是使用 `axis=0` 逐列应用），整个轴（例如，列）会被传递给函数的第一个参数。为了进一步说明这一点，让我们编写一个计算三个数字平均值的函数（我们的数据集中每一列都包含值）。

```python
def avg_3(x, y, z):
    return (x + y + z) / 3
```

如果我们尝试将此函数应用于我们的列，会得到一个错误。

```python
# 会导致错误
print(df.apply(avg_3))
```

```
TypeError: avg_3() missing 2 required positional arguments: 'y' and 'z'
```

从错误消息的（最后一行）可以看到，该函数接受三个参数（x、y 和 z），但我们未能传入 y 和 z（即第二个和第三个）参数。再次强调，当我们使用 `.apply()` 时，**整个**列会被传递给**第一个**参数。为了让这个函数与 `.apply()` 方法一起工作，我们必须重写它的部分代码。

```python
def avg_3_apply(col):
    """avg_3 函数，但兼容 apply
    通过将所有值作为第一个参数传入
    并在函数内部解析这些值
    """
    x = col[0]
    y = col[1]
    z = col[2]
    return (x + y + z) / 3
```

```python
print(df.apply(avg_3_apply))
```

```
a    20.0
b    30.0
dtype: float64
```

现在我们已经重写了函数以接受所有列值，在应用后我们得到两个值（每个 DataFrame 列一个），每个值代表三个值的平均值。

#### 5.2.2.2 逐行操作

逐行操作的工作方式与逐列操作类似。不同之处在于我们使用的轴。我们现在将在 `.apply()` 方法中使用 `axis=1`。不是将整个列传递给函数的第一个参数，而是将**整行**作为第一个参数。

由于我们的示例 DataFrame 有两列三行，我们刚刚编写的 `avg_3_apply()` 函数将不适用于逐行操作。

```python
# 会导致错误
print(df.apply(avg_3_apply, axis=1))
```

```
IndexError: index 2 is out of bounds for axis 0 with size 2
```

这里的主要问题是“索引越界”。我们将数据行作为第一个参数传入，但在我们的函数中，我们开始索引超出范围（即，每行只有两个值，但我们尝试获取索引 2，这意味着第三个元素，它不存在）。如果我们想逐行计算平均值，就必须编写一个适用于两个值的新函数。

```python
def avg_2_apply(row):
    """计算行值的平均值。
    假设一行中只有 2 个值。
    """
    x = row[0]
    y = row[1]
    return (x + y) / 2

print(df.apply(avg_2_apply, axis=0))
```

```
a    15.0
b    25.0
dtype: float64
```

### 5.3 向量化函数

当我们使用 `.apply()` 时，我们能够让函数逐列或逐行工作。在上一节（第 5.2 节）中，当我们想要应用函数时，不得不重写函数，因为整个列或行被传递给了函数的第一个参数。然而，有时以这种方式重写函数可能不可行。我们可以利用 `.vectorize()` 函数和装饰器来向量化任何函数。向量化你的代码也可以带来性能提升（附录 V）。
这是我们的示例 DataFrame：

```python
df = pd.DataFrame({"a": [10, 20, 30], "b": [20, 30, 40]})
print(df)
```

```
   a   b
0  10  20
1  20  30
2  30  40
```

这是我们的平均函数，我们可以逐行应用它：

```python
def avg_2(x, y):
    return (x + y) / 2
```

对于一个向量化函数，我们希望能够为 x 传入一个值向量，为 y 传入一个值向量，结果应该是给定 x 和 y 值按相同顺序的平均值。换句话说，我们希望能够编写 `avg_2(df['a'], df['y'])` 并得到 `[15, 25, 35]` 作为结果。

```python
print(avg_2(df['a'], df['b']))
```

```
0    15.0
1    25.0
2    35.0
dtype: float64
```

这种方法之所以有效，是因为我们函数内部的实际计算本质上是向量化的。也就是说，如果我们把两个数值列相加，Pandas（和 NumPy 库）会自动执行逐元素加法。同样，当我们除以一个标量时，它会“广播”该标量，并将每个元素除以该标量。
让我们修改我们的函数，执行一个不可向量化的计算。

```python
import numpy as np

def avg_2_mod(x, y):
    """计算平均值，除非 x 是 20
    如果值是 20，则返回缺失值
    """
    if (x == 20):
        return(np.NaN)
    else:
        return (x + y) / 2
```

如果我们运行这个函数，它会导致错误。

```python
# 会导致错误
print(avg_2_mod(df['a'], df['b']))
```

```
ValueError: The truth value of a Series is ambiguous. Use a.empty, a.bool(), a.item(), a.any() or a.all().
```

然而，如果我们给它单个数字而不是向量，它将按预期工作。

```python
print(avg_2_mod(10, 20))
```

```
15.0
```

```python
print(avg_2_mod(20, 30))
```

```
nan
```

## 5.3.1 使用 NumPy 进行向量化

我们希望修改函数，使其在接收一个值向量时，能够以逐元素的方式执行计算。这可以通过使用 numpy 的 `vectorize()` 函数来实现。我们将 `np.vectorize()` 传递给需要向量化的**函数**，从而创建一个新函数。

```python
import numpy as np

# np.vectorize 实际上创建了一个新函数
avg_2_mod_vec = np.vectorize(avg_2_mod)

# 使用新创建的向量化函数
print(avg_2_mod_vec(df['a'], df['b']))
```

```
[15. nan 35.]
```

如果你没有现有函数的源代码，这种方法效果很好。但是，如果你正在编写自己的函数，可以使用 Python 装饰器来自动向量化函数，而无需创建新函数。装饰器是一个以另一个函数作为输入的函数，它会修改该函数输出的行为方式。

```python
# 要使用向量化装饰器
# 我们在函数定义前使用 @ 符号
@np.vectorize
def v_avg_2_mod(x, y):
    """计算平均值，除非 x 等于 20
    与之前相同，但我们使用了向量化装饰器
    """
    if (x == 20):
        return(np.NaN)
    else:
        return (x + y) / 2

# 然后我们可以直接使用向量化函数
# 而无需创建新函数
print(v_avg_2_mod(df['a'], df['b']))
```

```
[15. nan 35.]
```

## 5.3.2 使用 Numba 进行向量化

numba 库<sup>4</sup>旨在优化 Python 代码，特别是对执行数学计算的数组进行优化。与 numpy 类似，它也有一个 `vectorize` 装饰器。

4. numba: https://numba.pydata.org/

```python
import numba

@numba.vectorize
def v_avg_2_numba(x, y):
    """计算平均值，除非 x 等于 20
    使用 numba 装饰器。
    """
    # 我们现在必须为函数添加类型信息
    if (int(x) == 20):
        return(np.NaN)
    else:
        return (x + y) / 2
```

numba 库经过高度优化，以至于它不理解 Pandas 对象。

```python
print(v_avg_2_numba(df['a'], df['b']))
```

```
ValueError: Cannot determine Numba type of
<class 'pandas.core.series.Series'>
```

我们实际上必须使用 Series 对象的 .values 属性（第 R 章）传入数据的 numpy 数组表示。

```python
# 传入 numpy 数组
print(v_avg_2_numba(df['a'].values, df['b'].values))
```

```
[15. nan 35.]
```

## 5.4 Lambda 函数（匿名函数）

有时在 .apply() 方法中使用的函数足够简单，无需创建单独的函数。
让我们再次查看我们的简单 DataFrame 示例和平方函数。

```python
df = pd.DataFrame({'a': [10, 20, 30],
                   'b': [20, 30, 40]})
print(df)
```

```
   a   b
0  10  20
1  20  30
2  30  40
```

```python
def my_sq(x):
    return x ** 2

df['a_sq'] = df['a'].apply(my_sq)
print(df)
```

```
   a   b  a_sq
0  10  20  100
1  20  30  400
2  30  40  900
```

你可以看到实际的函数是一个简单的一行代码。通常在这种情况下，人们会选择直接在 apply 方法中编写这一行代码。这种方法称为使用 **lambda 函数**。我们可以按照以下方式执行与前面相同的操作。

```python
df['a_sq_lamb'] = df['a'].apply(lambda x: x ** 2)
print(df)
```

```
   a   b  a_sq  a_sq_lamb
0  10  20  100  100
1  20  30  400  400
2  30  40  900  900
```

要编写 lambda 函数，我们使用 `lambda` 关键字。由于 apply 函数会将整个轴作为第一个参数传递，我们的 `lambda` 函数示例只接受一个参数 `x`。`lambda x` 中的 `x` 类似于 `def my_sq(x)` 中的 `x`，'a' 列中的每个值将单独传递给我们的 `lambda` 函数。然后我们可以直接编写函数，而无需定义它。计算结果会自动返回。

虽然你可以编写复杂的多行 lambda 函数，但通常人们会在需要小型单行计算时使用 lambda 函数方法。如果 lambda 函数试图一次做太多事情，代码可能会变得难以阅读。

## 结论

本章涵盖了一个重要概念——即创建可用于我们数据的函数。并非所有的数据清理步骤或操作都可以使用内置函数完成。很多时候，你将不得不编写自己的自定义函数来处理和分析数据。

本章使用了过于简化的示例来创建和使用函数，但这意味着随着我们对 pandas 库的深入了解，我们可以进入更复杂的示例。

# 第二部分

## 数据处理

- **第 6 章** 数据组装
- **第 7 章** 数据规范化
- **第 8 章** 分组操作：拆分-应用-合并

现在我们已经了解了处理数据的基础知识，我们可以更详细地了解如何处理数据。数据并不总是以一个部分的形式出现。我们从组合多个数据集开始，通过连接或按值连接它们（第 6 章）。组合数据通常是我们整理过程（第 4 章）中做的事情，但规范化数据是将其拆分为单独部分的过程。拆分数据似乎有违直觉，但这通常是为数据存储而做的，特别是对于数据库（第 7 章）。最后，我们更详细地介绍了第 1 章首次引入的分组操作（第 8 章）。

# 6 数据组装

到现在为止，你应该能够将数据加载到 pandas 中并进行一些基本的可视化。本书的这一部分专注于各种数据清理任务。我们从通过组合各种数据集来组装一个用于分析的数据集开始。

## 学习目标

- 识别何时需要组合数据
- 识别数据是需要连接还是连接在一起
- 使用适当的函数或方法组合多个数据集
- 从多个文件生成单个数据集
- 评估数据是否正确连接

## 6.1 组合数据集

我们首先在第 4 章讨论了整洁数据原则。本章将涵盖原始“整洁数据”论文¹中的第三个标准：“每种观测单元类型形成一个表。”
当数据整洁时，你需要将各种表组合在一起以回答一个问题。例如，可能有一个单独的表保存公司信息，另一个表保存股票价格。如果我们想查看科技行业的所有股票价格，我们可能首先需要从公司信息表中找到所有科技公司，然后将该数据与股票价格数据组合，以获得我们问题所需的数据。数据可能被拆分为单独的表以减少冗余信息量（我们不需要将公司信息与每个股票价格条目一起存储），但这种安排意味着我们作为数据分析师必须自己组合相关数据来回答问题。
其他时候，单个数据集可能被拆分为多个部分。例如，对于时间序列数据，每个日期可能在一个单独的文件中。在另一种情况下，文件可能被拆分为多个部分以使单个文件更小。你可能还需要组合来自多个来源的数据以回答问题（例如，将经纬度与邮政编码组合）。在这两种情况下，你都需要将数据组合成单个数据框进行分析。

> 1. 整洁数据论文：http://vita.had.co.nz/papers/tidy-data.pdf

## 6.2 连接

组合数据的一种（概念上）更简单的方法是连接。连接可以看作是向你的数据追加行或列。如果你的数据被拆分为多个部分，或者你执行了想要追加到现有数据集的计算，这种方法是可行的。
让我们从一些示例数据集开始，以便你可以看到实际发生的情况。

```python
import pandas as pd

df1 = pd.read_csv('data/concat_1.csv')
df2 = pd.read_csv('data/concat_2.csv')
df3 = pd.read_csv('data/concat_3.csv')

print(df1)
```

```
   A   B   C   D
0  a0  b0  c0  d0
1  a1  b1  c1  d1
2  a2  b2  c2  d2
3  a3  b3  c3  d3
```

```python
print(df2)
```

```
   A   B   C   D
0  a4  b4  c4  d4
1  a5  b5  c5  d5
2  a6  b6  c6  d6
3  a7  b7  c7  d7
```

```python
print(df3)
```

```
   A    B    C    D
0  a8   b8   c8   d8
1  a9   b9   c9   d9
2  a10  b10  c10  d10
3  a11  b11  c11  d11
```

连接是通过使用 Pandas 的 concat() 函数完成的。

### 6.2.1 回顾 DataFrame 的组成部分

第 2.3.1 节讨论了数据框的三个部分：.index、.columns 和 .values。我们将在本章中大量使用 .index 和 .columns。
.index 指的是数据框左侧的标签，默认情况下它们将从 0 开始编号。

## 6.2.2 添加行

将数据框在垂直方向上堆叠（即连接）使用的是 pandas 中的 `concat()` 函数。所有需要连接的数据框都以列表的形式传入。

```python
row_concat = pd.concat([df1, df2, df3])
print(row_concat)
```

```
      A    B    C    D
0    a0   b0   c0   d0
1    a1   b1   c1   d1
2    a2   b2   c2   d2
3    a3   b3   c3   d3
0    a4   b4   c4   d4
..   ...  ...  ...  ...
3    a7   b7   c7   d7
0    a8   b8   c8   d8
1    a9   b9   c9   d9
2    a10  b10  c10  d10
3    a11  b11  c11  d11

[12 rows x 4 columns]
```

如你所见，`concat()` 会简单地将数据框堆叠在一起。如果你观察行名（即行索引），它们也只是原始行索引的堆叠版本。如果我们应用各种子集选择方法（表 2.3），表格将按预期进行子集选择。

```python
# 选择连接后数据框的第四行
print(row_concat.iloc[3, :])
```

```
A    a3
B    b3
C    c3
D    d3
Name: 3, dtype: object
```

> **问题**
> 当你使用 `.loc[]` 来选择新数据框的子集时，会发生什么？

第 2.1.1 节展示了创建 Series 的过程。然而，如果我们创建一个新的 Series 来追加到数据框，它并不能正确地追加。

```python
# 创建一行新数据
new_row_series = pd.Series(['n1', 'n2', 'n3', 'n4'])
print(new_row_series)
```

```
0    n1
1    n2
2    n3
3    n4
dtype: object
```

```python
# 尝试将新行添加到数据框
print(pd.concat([df1, new_row_series]))
```

```
      A    B    C    D    0
0    a0   b0   c0   d0  NaN
1    a1   b1   c1   d1  NaN
2    a2   b2   c2   d2  NaN
3    a3   b3   c3   d3  NaN
0   NaN  NaN  NaN  NaN   n1
1   NaN  NaN  NaN  NaN   n2
2   NaN  NaN  NaN  NaN   n3
3   NaN  NaN  NaN  NaN   n4
```

你首先注意到的可能是 NaN 缺失值。这只是 Python 表示“缺失值”的方式（关于缺失值的更多信息在第 9 章）。我们本希望将新值作为一行追加，但并未实现。事实上，我们的代码不仅没有将值作为一行追加，还创建了一个与所有其他列完全不对齐的新列。

让我们思考一下这里发生了什么。首先，我们的 Series 没有匹配的列，因此 new_row 被添加到了一个新列中。其余的值被连接到数据框的底部，并且保留了原始的索引值。

为了解决这个问题，我们需要将 Series 转换为数据框。这个数据框包含一行数据，列名是数据将要绑定到的列名。

```python
new_row_df = pd.DataFrame(
    # 注意使用双括号来创建一行数据
    data=[["n1", "n2", "n3", "n4"]],
    columns=["A", "B", "C", "D"],
)

print(new_row_df)
```

```
      A    B    C    D
0    n1   n2   n3   n4
```

```python
# 连接这行数据
print(pd.concat([df1, new_row_df]))
```

```
      A    B    C    D
0    a0   b0   c0   d0
1    a1   b1   c1   d1
2    a2   b2   c2   d2
3    a3   b3   c3   d3
0    n1   n2   n3   n4
```

`concat()` 是一个通用函数，可以一次连接多个对象。

### 6.2.2.1 忽略索引

在上一个例子中，当我们向数据框添加一个字典时，我们不得不使用 `ignore_index` 参数。如果我们仔细观察，可以看到行索引也增加了 1，而没有重复之前的索引值。

如果我们只是想将数据连接或追加在一起，可以使用 `ignore_index` 参数在连接后重置行索引。

```python
row_concat_i = pd.concat([df1, df2, df3], ignore_index=True)
print(row_concat_i)
```

```
      A    B    C    D
0    a0   b0   c0   d0
1    a1   b1   c1   d1
2    a2   b2   c2   d2
3    a3   b3   c3   d3
4    a4   b4   c4   d4
..   ..   ..   ..   ..
7    a7   b7   c7   d7
8    a8   b8   c8   d8
9    a9   b9   c9   d9
10   a10  b10  c10  d10
11   a11  b11  c11  d11

[12 rows x 4 columns]
```

## 6.2.3 添加列

连接列与连接行非常相似。主要区别在于 `concat` 函数中的 `axis` 参数。`axis` 的默认值是 0（或 "index"），因此它会以逐行的方式连接数据。然而，如果我们向函数传递 `axis=1`（或 `axis="columns"`），它将以逐列的方式连接数据。

```python
col_concat = pd.concat([df1, df2, df3], axis="columns")
print(col_concat)
```

```
   A    B    C    D    A    B    C    D    A    B    C    D
0  a0   b0   c0   d0   a4   b4   c4   d4   a8   b8   c8   d8
1  a1   b1   c1   d1   a5   b5   c5   d5   a9   b9   c9   d9
2  a2   b2   c2   d2   a6   b6   c6   d6   a10  b10  c10  d10
3  a3   b3   c3   d3   a7   b7   c7   d7   a11  b11  c11  d11
```

如果我们尝试根据列名选择数据，我们将得到与逐行连接并按行索引选择时类似的结果。

```python
print(col_concat['A'])
```

```
    A    A    A
0  a0   a4   a8
1  a1   a5   a9
2  a2   a6   a10
3  a3   a7   a11
```

向数据框添加单列可以直接完成，无需使用任何特定的 Pandas 函数（我们在第 2.4.1 节中见过）。只需为要分配给新列的向量传递一个新的列名即可。

```python
col_concat['new_col_list'] = ['n1', 'n2', 'n3', 'n4']
print(col_concat)
```

```
   A    B    C    D    A    B    C    D    A    B    C    D  new_col_list
0  a0   b0   c0   d0   a4   b4   c4   d4   a8   b8   c8   d8            n1
1  a1   b1   c1   d1   a5   b5   c5   d5   a9   b9   c9   d9            n2
2  a2   b2   c2   d2   a6   b6   c6   d6   a10  b10  c10  d10           n3
3  a3   b3   c3   d3   a7   b7   c7   d7   a11  b11  c11  d11           n4
```

```python
col_concat['new_col_series'] = pd.Series(['n1', 'n2', 'n3', 'n4'])
print(col_concat)
```

```
   A    B    C    D    A    B    C    D    A    B    C    D  new_col_list  new_col_series
0  a0   b0   c0   d0   a4   b4   c4   d4   a8   b8   c8   d8            n1             n1
1  a1   b1   c1   d1   a5   b5   c5   d5   a9   b9   c9   d9            n2             n2
2  a2   b2   c2   d2   a6   b6   c6   d6   a10  b10  c10  d10           n3             n3
3  a3   b3   c3   d3   a7   b7   c7   d7   a11  b11  c11  d11           n4             n4
```

使用 `concat()` 函数仍然有效，只要你给它一个数据框。然而，这种方法需要更多的代码。

最后，我们可以重置列索引，这样就不会有重复的列名。

```python
print(pd.concat([df1, df2, df3], axis="columns", ignore_index=True))
```

```
    0    1    2    3    4    5    6    7    8    9    10   11
0  a0   b0   c0   d0   a4   b4   c4   d4   a8   b8   c8   d8
1  a1   b1   c1   d1   a5   b5   c5   d5   a9   b9   c9   d9
2  a2   b2   c2   d2   a6   b6   c6   d6   a10  b10  c10  d10
3  a3   b3   c3   d3   a7   b7   c7   d7   a11  b11  c11  d11
```

## 6.2.4 连接具有不同索引的数据

到目前为止展示的例子都假设我们正在执行行或列连接。它们还假设新行具有相同的列名，或者列具有相同的行索引。

本节讨论当行和列索引未对齐时会发生什么。

### 6.2.4.1 连接具有不同列的行

让我们为接下来的几个例子修改我们的数据框。

```python
# 重命名数据框的列
df1.columns = ['A', 'B', 'C', 'D']
df2.columns = ['E', 'F', 'G', 'H']
df3.columns = ['A', 'C', 'F', 'H']
```

```python
print(df1)
```

```
   A    B    C    D
0  a0   b0   c0   d0
1  a1   b1   c1   d1
2  a2   b2   c2   d2
3  a3   b3   c3   d3
```

```python
print(df2)
```

```
   E    F    G    H
0  a4   b4   c4   d4
1  a5   b5   c5   d5
2  a6   b6   c6   d6
3  a7   b7   c7   d7
```

```python
print(df3)
```

```
   A    C    F    H
0  a8   b8   c8   d8
1  a9   b9   c9   d9
2  a10  b10  c10  d10
3  a11  b11  c11  d11
```

如果我们尝试像第 6.2.2 节那样连接这些数据框，数据框现在所做的远不止是简单地将一个堆叠在另一个之上。列会自行对齐，NaN 会填充任何缺失的区域。

```python
row_concat = pd.concat([df1, df2, df3])
print(row_concat)
```

```
      A    B    C    D    E    F    G    H
0    a0   b0   c0   d0  NaN  NaN  NaN  NaN
1    a1   b1   c1   d1  NaN  NaN  NaN  NaN
2    a2   b2   c2   d2  NaN  NaN  NaN  NaN
3    a3   b3   c3   d3  NaN  NaN  NaN  NaN
0   NaN  NaN  NaN  NaN   a4   b4   c4   d4
..   ..   ..   ..   ..   ..   ..   ..   ..
3   NaN  NaN  NaN  NaN   a7   b7   c7   d7
0    a8  NaN   b8  NaN  NaN   c8  NaN   d8
1    a9  NaN   b9  NaN  NaN   c9  NaN   d9
2   a10  NaN  b10  NaN  NaN  c10  NaN  d10
3   a11  NaN  b11  NaN  NaN  c11  NaN  d11

[12 rows x 8 columns]
```

避免包含 NaN 值的一种方法是只保留要连接的对象列表中共同拥有的列。一个名为 `join` 的参数可以实现这一点。默认情况下，它的值是 `'outer'`，意味着它将保留所有列。然而，我们可以设置 `join='inner'` 来只保留数据集中共享的列。

如果我们尝试只保留所有三个数据框共有的列，我们将得到一个空数据框，因为没有共同的列。

```python
print(pd.concat([df1, df2, df3], join='inner'))
```

```
Empty DataFrame
Columns: []
Index: [0, 1, 2, 3, 0, 1, 2, 3, 0, 1, 2, 3]
```

## 6.2.4.2 连接具有不同行索引的列

让我们再次修改数据框，使其具有不同的行索引。这里，我们基于第 6.2.4.1 节中的相同数据框修改进行操作。

```python
df1.index = [0, 1, 2, 3]
df2.index = [4, 5, 6, 7]
df3.index = [0, 2, 5, 7]
```

```python
print(df1)
```

|    | A   | B   | C   | D   |
|----|-----|-----|-----|-----|
| 0  | a0  | b0  | c0  | d0  |
| 1  | a1  | b1  | c1  | d1  |
| 2  | a2  | b2  | c2  | d2  |
| 3  | a3  | b3  | c3  | d3  |

```python
print(df2)
```

|    | E   | F   | G   | H   |
|----|-----|-----|-----|-----|
| 4  | a4  | b4  | c4  | d4  |
| 5  | a5  | b5  | c5  | d5  |
| 6  | a6  | b6  | c6  | d6  |
| 7  | a7  | b7  | c7  | d7  |

```python
print(df3)
```

|    | A    | C    | F    | H    |
|----|------|------|------|------|
| 0  | a8   | b8   | c8   | d8   |
| 2  | a9   | b9   | c9   | d9   |
| 5  | a10  | b10  | c10  | d10  |
| 7  | a11  | b11  | c11  | d11  |

当我们沿着 `axis="columns"` (axis=1) 方向连接时，新的数据框将以列的方式添加，并根据各自的行索引进行匹配。在索引未对齐的区域会出现缺失值指示符。

```python
col_concat = pd.concat([df1, df2, df3], axis="columns")
print(col_concat)
```

|    | A    | B    | C    | D    | E    | F    | G    | H    | A    | C    | F    | H    |
|----|------|------|------|------|------|------|------|------|------|------|------|------|
| 0  | a0   | b0   | c0   | d0   | NaN  | NaN  | NaN  | NaN  | a8   | b8   | c8   | d8   |
| 1  | a1   | b1   | c1   | d1   | NaN  | NaN  | NaN  | NaN  | NaN  | NaN  | NaN  | NaN  |
| 2  | a2   | b2   | c2   | d2   | NaN  | NaN  | NaN  | NaN  | a9   | b9   | c9   | d9   |
| 3  | a3   | b3   | c3   | d3   | NaN  | NaN  | NaN  | NaN  | NaN  | NaN  | NaN  | NaN  |
| 4  | NaN  | NaN  | NaN  | NaN  | a4   | b4   | c4   | d4   | NaN  | NaN  | NaN  | NaN  |
| 5  | NaN  | NaN  | NaN  | NaN  | a5   | b5   | c5   | d5   | a10  | b10  | c10  | d10  |
| 6  | NaN  | NaN  | NaN  | NaN  | a6   | b6   | c6   | d6   | NaN  | NaN  | NaN  | NaN  |
| 7  | NaN  | NaN  | NaN  | NaN  | a7   | b7   | c7   | d7   | a11  | b11  | c11  | d11  |

正如我们在行方向连接时所做的那样，我们可以选择仅在索引匹配时保留结果，方法是使用 `join="inner"`。

```python
print(pd.concat([df1, df3], axis="columns", join='inner'))
```

|    | A   | B   | C   | D   | A   | C   | F   | H   |
|----|-----|-----|-----|-----|-----|-----|-----|-----|
| 0  | a0  | b0  | c0  | d0  | a8  | b8  | c8  | d8  |
| 2  | a2  | b2  | c2  | d2  | a9  | b9  | c9  | d9  |

## 6.3 跨多个表的观测单元

数据可能被分割到多个文件中的一个原因是文件的大小。通过将数据分割成多个部分，每个部分会更小。这在我们需要通过互联网或电子邮件共享数据时可能很有用，因为许多服务限制了可以打开或共享的文件大小。数据集被分割成多个部分的另一个原因可能是为了适应数据收集过程。例如，可以为每一天创建一个包含股票信息的单独数据集。

由于合并和连接已经介绍过，本节将重点介绍快速加载多个数据源并将它们组装在一起的技术。

在这个例子中，所有的 Billboard 排行榜评级数据都遵循一个模式。

`data/billboard-by_week/billboard-XX.csv`

其中 XX 代表周数（例如，03）。我们可以使用 Python 内置 `pathlib` 模块中的模式匹配函数来获取所有匹配特定模式的文件名列表。

```python
from pathlib import Path

# from my current directory find (glob) this pattern
billboard_data_files = (
    Path(".")
    .glob("data/billboard-by_week/billboard-*.csv")
)

# this line is optional if you want to see the full list of files
billboard_data_files = sorted(list(billboard_data_files))

print(billboard_data_files)
```

```
[PosixPath('data/billboard-by_week/billboard-01.csv'),
PosixPath('data/billboard-by_week/billboard-02.csv'),
PosixPath('data/billboard-by_week/billboard-03.csv'),
PosixPath('data/billboard-by_week/billboard-04.csv'),
PosixPath('data/billboard-by_week/billboard-05.csv'),
...
PosixPath('data/billboard-by_week/billboard-72.csv'),
PosixPath('data/billboard-by_week/billboard-73.csv'),
PosixPath('data/billboard-by_week/billboard-74.csv'),
PosixPath('data/billboard-by_week/billboard-75.csv'),
PosixPath('data/billboard-by_week/billboard-76.csv')]
```

`billboard_data_files` 的类型是一个生成器对象，所以如果你“使用它”，它的内容就会丢失。如果你想查看完整的列表，你需要运行：

`billboard_data_files = list(billboard_data_files)`

现在我们有了要加载的文件名列表，我们可以将每个文件加载到一个数据框中。我们可以选择像之前那样单独加载每个文件。

```python
billboard01 = pd.read_csv(billboard_data_files[0])
billboard02 = pd.read_csv(billboard_data_files[1])
billboard03 = pd.read_csv(billboard_data_files[2])
```

```python
# just look at one of the data sets we loaded
print(billboard01)
```

|      | year | artist          | track                  | time | date.entered | week | rating |
|------|------|-----------------|------------------------|------|--------------|------|--------|
| 0    | 2000 | 2 Pac          | Baby Don't Cry (Keep... | 4:22 | 2000-02-26   | wk1  | 87.0   |
| 1    | 2000 | 2Ge+her        | The Hardest Part Of ... | 3:15 | 2000-09-02   | wk1  | 91.0   |
| 2    | 2000 | 3 Doors Down   | Kryptonite              | 3:53 | 2000-04-08   | wk1  | 81.0   |
| 3    | 2000 | 3 Doors Down   | Loser                   | 4:24 | 2000-10-21   | wk1  | 76.0   |
| 4    | 2000 | 504 Boyz       | Wobble Wobble           | 3:35 | 2000-04-15   | wk1  | 57.0   |
| ...  | ...  | ...             | ...                     | ...  | ...          | ...  | ...    |
| 312  | 2000 | Yankee Grey    | Another Nine Minutes    | 3:10 | 2000-04-29   | wk1  | 86.0   |
| 313  | 2000 | Yearwood, Trisha | Real Live Woman       | 3:55 | 2000-04-01   | wk1  | 85.0   |
| 314  | 2000 | Ying Yang Twins | Whistle While You Tw... | 4:19 | 2000-03-18   | wk1  | 95.0   |
| 315  | 2000 | Zombie Nation   | Kernkraft 400           | 3:30 | 2000-09-02   | wk1  | 99.0   |
| 316  | 2000 | matchbox twenty | Bent                    | 4:12 | 2000-04-29   | wk1  | 60.0   |

[317 rows x 7 columns]

我们可以像在第 6 章中那样连接它们。

```python
# shape of each dataframe
print(billboard01.shape)
print(billboard02.shape)
print(billboard03.shape)
```

```
(317, 7)
(317, 7)
(317, 7)
```

```python
# concatenate the dataframes together
billboard = pd.concat([billboard01, billboard02, billboard03])

# shape of final concatenated taxi data
print(billboard.shape)
```

```
(951, 7)
```

让我们编写一个检查，以确保连接的行数是正确的。

```python
assert (
    billboard01.shape[0]
    + billboard02.shape[0]
    + billboard03.shape[0]
    == billboard.shape[0]
)
```

然而，当数据被分割成许多部分时，手动保存每个数据框会变得很繁琐。作为一种替代方法，我们可以使用循环和列表推导式来自动化这个过程。

### 6.3.1 使用循环加载多个文件

加载多个文件的一种更简单的方法是首先创建一个空列表，使用循环遍历每个 CSV 文件，将 CSV 文件加载到 Pandas 数据框中，最后将数据框附加到列表中。我们最终想要的数据类型是一个数据框列表，因为 `concat()` 函数接受一个数据框列表进行连接。

```python
# this part was the same as earlier
from pathlib import Path
billboard_data_files = (
    Path(".")
    .glob("data/billboard-by_week/billboard-*.csv")
)

# create an empty list to append to
list_billboard_df = []

# loop though each CSV filename
for csv_filename in billboard_data_files:
    # you can choose to print the filename for debugging
    # print(csv_filename)

    # load the CSV file into a dataframe
    df = pd.read_csv(csv_filename)

    # append the dataframe to the list that will hold the dataframes
    list_billboard_df.append(df)

# print the length of the dataframe
print(len(list_billboard_df))
```

> **重要提示**
> `Path.glob()` 方法返回一个生成器（附录 P）。这意味着当我们遍历“列表”中的每个元素时，该项目会被“用掉”，因此它将不再存在。这节省了大量的计算资源，因为 Python 不需要一次性将所有内容存储在内存中。缺点是，如果你计划多次使用它，你需要重新创建生成器。你可以选择使用 `list()` 函数将生成器转换为常规的 Python 列表，以便所有元素永久存储，例如 `list(billboard_data_files)`。

```python
# type of the first element
print(type(list_billboard_df[0]))
```

```
<class 'pandas.core.frame.DataFrame'>
```

## 第6章 数据组装

```python
# 查看第一个数据框
print(list_billboard_df[0])
```

```
   year          artist                    track  time
0  2000        2 Pac  Baby Don't Cry (Keep...  4:22
1  2000      2Ge+her  The Hardest Part Of ...  3:15
2  2000  3 Doors Down              Kryptonite  3:53
3  2000  3 Doors Down                   Loser  4:24
4  2000     504 Boyz            Wobble Wobble  3:35
..  ...          ...                     ...   ...
312  2000   Yankee Grey      Another Nine Minutes  3:10
313  2000  Yearwood, Trisha        Real Live Woman  3:55
314  2000  Ying Yang Twins  Whistle While You Tw...  4:19
315  2000    Zombie Nation            Kernkraft 400  3:30
316  2000  matchbox twenty                   Bent  4:12

  date.entered  week  rating
0   2000-02-26  wk15     NaN
1   2000-09-02  wk15     NaN
2   2000-04-08  wk15    38.0
3   2000-10-21  wk15    72.0
4   2000-04-15  wk15    78.0
..         ...   ...     ...
312  2000-04-29  wk15     NaN
313  2000-04-01  wk15     NaN
314  2000-03-18  wk15     NaN
315  2000-09-02  wk15     NaN
316  2000-04-29  wk15     3.0

[317 rows x 7 columns]
```

现在我们有了一个数据框列表，可以将它们连接起来。

```python
billboard_loop_concat = pd.concat(list_billboard_df)
print(billboard_loop_concat.shape)
```

```
(24092, 7)
```

### 6.3.2 使用列表推导式加载多个文件

Python 有一种惯用语法，用于遍历某些内容并将其添加到列表中，称为列表推导式。之前给出的循环（此处再次展示，但不带注释）可以用列表推导式编写（附录 K）。

```python
# 我们必须重新创建生成器，因为我们在前面的示例中“用完了”它
billboard_data_files = (
    Path(".")
    .glob("data/billboard-by_week/billboard-*.csv")
)
# 不带注释的循环代码
list_billboard_df = []
for csv_filename in billboard_data_files:
    df = pd.read_csv(csv_filename)
    list_billboard_df.append(df)

billboard_data_files = (
    Path(".")
    .glob("data/billboard-by_week/billboard-*.csv")
)

# 使用列表推导式的相同代码
billboard_dfs = [pd.read_csv(data) for data in billboard_data_files]
```

> **警告**
> 如果你收到 `ValueError: No objects to concatenate` 消息，这意味着你没有重新创建 `billboard_data_files` 生成器。

我们的列表推导式的结果是一个列表，就像之前的循环示例一样。

```python
print(type(billboard_dfs))
```

```
<class 'list'>
```

```python
print(len(billboard_dfs))
```

```
76
```

最后，我们可以像之前一样连接结果。

```python
billboard_concat_comp = pd.concat(billboard_dfs)
print(billboard_concat_comp)
```

```
   year          artist                    track  time
0  2000          2 Pac  Baby Don't Cry (Keep...  4:22
1  2000      2Ge+her  The Hardest Part Of ...  3:15
2  2000   3 Doors Down               Kryptonite  3:53
3  2000   3 Doors Down                    Loser  4:24
4  2000       504 Boyz            Wobble Wobble  3:35
...
312  2000   Yankee Grey      Another Nine Minutes  3:10
313  2000  Yearwood, Trisha        Real Live Woman  3:55
314  2000  Ying Yang Twins  Whistle While You Tw...  4:19
315  2000    Zombie Nation            Kernkraft 400  3:30
316  2000  matchbox twenty                   Bent  4:12

  date.entered  week  rating
0   2000-02-26  wk15     NaN
1   2000-09-02  wk15     NaN
2   2000-04-08  wk15    38.0
3   2000-10-21  wk15    72.0
4   2000-04-15  wk15    78.0
...
312  2000-04-29  wk18     NaN
313  2000-04-01  wk18     NaN
314  2000-03-18  wk18     NaN
315  2000-09-02  wk18     NaN
316  2000-04-29  wk18     3.0

[24092 rows x 7 columns]
```

### 6.4 合并多个数据集

上一节提到了一些数据库概念。`join="inner"` 和默认的 `join="outer"` 参数源于我们想要合并表时与数据库的交互。有时，你可能有两个或多个数据框，希望基于共同的数据值将它们组合起来，而不仅仅是使用行或列索引来连接值。这个任务在数据库世界中被称为执行“连接”。Pandas 有一个 `.join()` 方法，其底层使用 `.merge()`。`.join()` 将基于索引合并数据框对象，但 `.merge()` 函数更加明确和灵活。例如，如果你打算按行索引合并数据框，你可能需要研究一下 `.join()` 方法。² 我们将在以下示例中使用一组调查数据。

```python
person = pd.read_csv('data/survey_person.csv')
site = pd.read_csv('data/survey_site.csv')
survey = pd.read_csv('data/survey_survey.csv')
visited = pd.read_csv('data/survey_visited.csv')

print(person)
```

```
  ident personal family
0  dyer  William   Dyer
1    pb    Frank  Pabodie
2  lake  Anderson   Lake
3   roe  Valentina  Roerich
4  danforth  Frank  Danforth
```

```python
print(site)
```

```
    name    lat    long
0   DR-1 -49.85 -128.57
1   DR-3 -47.15 -126.72
2  MSK-4 -48.87 -123.40
```

```python
print(visited)
```

```
   ident  site       dated
0    619  DR-1  1927-02-08
1    622  DR-1  1927-02-10
2    734  DR-3  1939-01-07
3    735  DR-3  1930-01-12
4    751  DR-3  1930-02-26
5    752  DR-3         NaN
6    837  MSK-4  1932-01-14
7    844  DR-1  1932-03-22
```

```python
print(survey)
```

```
   taken person quant  reading
0    619   dyer   rad     9.82
1    619   dyer   sal     0.13
2    622   dyer   rad     7.80
3    622   dyer   sal     0.09
4    734     pb   rad     8.41
..   ...    ...   ...      ...
16   752    roe   sal    41.60
17   837   lake   rad     1.46
18   837   lake   sal     0.21
19   837    roe   sal    22.50
20   844    roe   rad    11.25

[21 rows x 4 columns]
```

目前，我们的数据被分成多个部分，每个部分是一个观测单元。如果我们想查看每个站点的日期以及该站点的经纬度信息，我们就必须组合（并合并）多个数据框。我们可以使用 Pandas 中的 `.merge()` 方法来完成此操作。

当我们调用此方法时，被调用的数据框将被称为“左侧”数据框。在 `.merge()` 方法中，第一个参数是“右侧”数据框（即 `left.merge(right)`）。下一个参数是最终合并结果的外观。

表 6.1 Pandas 的 `how` 参数与 SQL 的关系

| Pandas | SQL | 描述 |
| :--- | :--- | :--- |
| left | left outer | 保留左侧的所有键 |
| right | right outer | 保留右侧的所有键 |
| outer | full outer | 保留左侧和右侧的所有键 |
| inner | inner | 仅保留在左侧和右侧中都存在的键 |

表 6.1 提供了更多细节。接下来，我们设置 `on` 参数。这指定了要匹配的列。如果左侧和右侧的列名不同，我们可以使用 `left_on` 和 `right_on` 参数代替。

#### 6.4.1 一对一合并

在最简单的合并类型中，我们有两个数据框，我们希望将一列连接到另一列，并且我们希望连接的列不包含任何重复值。

在这个例子中，我们将修改 `visited` 数据框，使其没有重复的站点值。

```python
visited_subset = visited.loc[[0, 2, 6], :]
print(visited_subset)
```

```
   ident  site       dated
0    619  DR-1  1927-02-08
2    734  DR-3  1939-01-07
6    837  MSK-4  1932-01-14
```

```python
# 获取 site 列中值的计数
print(
    visited_subset["site"].value_counts()
)
```

```
DR-1     1
DR-3     1
MSK-4    1
Name: site, dtype: int64
```

我们可以如下执行一对一合并：

```python
# 'how' 的默认值是 'inner'
# 所以不需要指定
o2o_merge = site.merge(
    visited_subset, left_on="name", right_on="site"
)
print(o2o_merge)
```

```
    name    lat    long  ident  site       dated
0   DR-1 -49.85 -128.57    619  DR-1  1927-02-08
1   DR-3 -47.15 -126.72    734  DR-3  1939-01-07
2  MSK-4 -48.87 -123.40    837  MSK-4  1932-01-14
```

如你所见，我们现在从两个独立的数据框创建了一个新的数据框，其中的行是基于特定列集进行匹配的。用 SQL 的术语来说，用于匹配的列被称为“键”。

#### 6.4.2 多对一合并

如果我们选择执行相同的合并，但这次不使用子集化的 `visited` 数据框，我们将执行多对一合并。在这种合并中，其中一个数据框的键值是重复的。

```python
# 获取 site 列中值的计数
print(
    visited["site"].value_counts()
)
```

```
DR-3     4
DR-1     3
MSK-4    1
Name: site, dtype: int64
```

包含单个观测值的数据框将在合并中被复制。

```python
m2o_merge = site.merge(visited, left_on='name', right_on='site')
print(m2o_merge)
```

```
    name    lat    long  ident  site       dated
0   DR-1 -49.85 -128.57    619  DR-1  1927-02-08
1   DR-1 -49.85 -128.57    622  DR-1  1927-02-10
2   DR-1 -49.85 -128.57    844  DR-1  1932-03-22
3   DR-3 -47.15 -126.72    734  DR-3  1939-01-07
4   DR-3 -47.15 -126.72    735  DR-3  1930-01-12
5   DR-3 -47.15 -126.72    751  DR-3  1930-02-26
6   DR-3 -47.15 -126.72    752  DR-3         NaN
7  MSK-4 -48.87 -123.40    837  MSK-4  1932-01-14
```

站点信息（name、lat 和 long）被复制并与 visited 数据匹配。

#### 6.4.3 多对多合并

最后，有时我们希望基于多个列执行匹配。例如，假设我们有两个数据框，一个来自 person 与 survey 的合并，另一个来自 visited 与 survey 的合并。

² Pandas DataFrame.join() 方法：https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.join.html

## 第6章 数据合并

> 危险
所有执行合并的代码都使用相同的方法，即`.merge()`。导致结果不同的唯一因素是左数据框和/或右数据框是否存在重复键。
在实践中，你通常不希望进行多对多合并。因为这意味着键的笛卡尔积被连接在一起。也就是说，重复值的每种组合都被合并了。

```python
ps = person.merge(survey, left_on='ident', right_on='person')
vs = visited.merge(survey, left_on='ident', right_on='taken')
```

```python
print(ps)
```

| ident | personal | family | taken | person | quant | reading |
|---|---|---|---|---|---|---|
| dyer | William | Dyer | 619 | dyer | rad | 9.82 |
| dyer | William | Dyer | 619 | dyer | sal | 0.13 |
| dyer | William | Dyer | 622 | dyer | rad | 7.80 |
| dyer | William | Dyer | 622 | dyer | sal | 0.09 |
| pb | Frank | Pabodie | 734 | pb | rad | 8.41 |
| ... | ... | ... | ... | ... | ... | ... |
| lake | Anderson | Lake | 837 | lake | rad | 1.46 |
| lake | Anderson | Lake | 837 | lake | sal | 0.21 |
| roe | Valentina | Roerich | 752 | roe | sal | 41.60 |
| roe | Valentina | Roerich | 837 | roe | sal | 22.50 |
| roe | Valentina | Roerich | 844 | roe | rad | 11.25 |

[19 行 x 7 列]

```python
print(vs)
```

| ident | site | dated | taken | person | quant | reading |
|---|---|---|---|---|---|---|
| 619 | DR-1 | 1927-02-08 | 619 | dyer | rad | 9.82 |
| 619 | DR-1 | 1927-02-08 | 619 | dyer | sal | 0.13 |
| 622 | DR-1 | 1927-02-10 | 622 | dyer | rad | 7.80 |
| 622 | DR-1 | 1927-02-10 | 622 | dyer | sal | 0.09 |
| 734 | DR-3 | 1939-01-07 | 734 | pb | rad | 8.41 |
| ... | ... | ... | ... | ... | ... | ... |
| 752 | DR-3 | NaN | 752 | roe | sal | 41.60 |
| 837 | MSK-4 | 1932-01-14 | 837 | lake | rad | 1.46 |
| 837 | MSK-4 | 1932-01-14 | 837 | lake | sal | 0.21 |
| 837 | MSK-4 | 1932-01-14 | 837 | roe | sal | 22.50 |
| 844 | DR-1 | 1932-03-22 | 844 | roe | rad | 11.25 |

[21 行 x 7 列]

我们知道发生了多对多合并，因为**左**数据框和**右**数据框的键中都存在重复值。

```python
print(
    ps["quant"].value_counts()
)
```

```
rad     8
sal     8
temp    3
Name: quant, dtype: int64
```

```python
print(
    vs["quant"].value_counts()
)
```

```
sal     9
rad     8
temp    4
Name: quant, dtype: int64
```

我们可以通过在Python列表中传递多个要匹配的列来执行多对多合并。

```python
ps_vs = ps.merge(
    vs,
    left_on=["quant"],
    right_on=["quant"],
)
```

让我们只看第一行数据。

```python
print(ps_vs.loc[0, :])
```

```
ident_x              dyer
personal          William
family               Dyer
taken_x               619
person_x             dyer
...
site                 DR-1
dated          1927-02-08
taken_y               619
person_y             dyer
reading_y            9.82
Name: 0, Length: 13, dtype: object
```

如果列名存在冲突，Pandas会自动为列名添加后缀。在输出中，`_x`指的是来自左数据框的值，而`_y`后缀来自右数据框的值。

## 6.4.4 使用断言检查你的工作

在合并前后检查工作的一个简单方法是查看合并前后数据的行数。如果你最终得到的行数**多于**你正在合并的任何一个数据框，那就意味着发生了多对多合并，这通常是你不希望出现的情况。

```python
print(ps.shape) # 左数据框
```

```
(19, 7)
```

```python
print(vs.shape) # 右数据框
```

```
(21, 7)
```

```python
print(ps_vs.shape) # 合并后
```

```
(148, 13)
```

一种检查工作的方法是在你知道存在不良条件时让代码失败。你可以通过使用Python的`assert`语句来实现这一点。当表达式求值为True时，`assert`不会返回任何内容，你的代码将继续执行下一个表达式。

```python
# 预期这为真
# 注意没有输出
assert vs.shape[0] == 21
```

然而，如果`assert`的表达式求值为False，它将抛出一个AssertionError，你的代码将停止。

```python
assert ps_vs.shape[0] <= vs.shape[0]
```

```
AssertionError:
```

使用`assert`是在代码中内置检查的好方法，无需运行代码并目视检查结果。这也是为函数创建“单元测试”的基础。

## 结论

有时，你可能需要根据你试图回答的问题来组合数据的各个部分或多个数据集。然而，请记住，分析所需的数据不一定等同于存储的最佳数据形式。

上一个示例中使用的调查数据分为四个独立的部分，需要合并在一起。合并表后，行中出现了大量冗余信息。从数据存储和数据录入的角度来看，这些重复中的每一个都可能导致错误和数据不一致。这就是Hadley所说的整洁数据中“每种观测单元类型形成一个表”的含义。

## 第7章 数据规范化

原始“整洁数据”论文的最后一点指出，数据要整洁，“……每种观测单元类型形成一个表。”然而，通常我们需要将多个数据集组合在一起以便进行分析（第6章）。但当我们考虑如何以减少重复量和潜在错误的方式来存储和管理数据时，我们应该尝试将数据规范化为单独的表，这样当再次组合数据时，单个修复就可以传播。

## 学习目标

- 识别整洁数据和数据规范化之间的差异
- 应用数据子集划分将数据拆分为规范化的部分

### 7.1 表中的多个观测单元（规范化）

判断表中是否表示多个观测单元的最简单方法之一是查看每一行，并注意任何在行与行之间重复的单元格或值。这在政府教育管理数据中非常常见，其中学生人口统计数据每年为每个注册学生报告一次，以及其他随时间跟踪值的数据集中。
让我们再次查看我们在第4.1.2节中清理的Billboard数据。

```python
import pandas as pd

billboard = pd.read_csv('data/billboard.csv')

billboard_long = billboard.melt(
    id_vars=["year", "artist", "track", "time", "date.entered"],
    var_name="week",
    value_name="rating",
)

print(billboard_long)
```

| year | artist | track | time | date.entered | week | rating |
|---|---|---|---|---|---|---|
| 2000 | 2 Pac | Baby Don't Cry (Keep... | 4:22 | 2000-02-26 | wk1 | 87.0 |
| 2000 | 2Ge+her | The Hardest Part Of ... | 3:15 | 2000-09-02 | wk1 | 91.0 |
| 2000 | 3 Doors Down | Kryptonite | 3:53 | 2000-04-08 | wk1 | 81.0 |
| 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk1 | 76.0 |
| 2000 | 504 Boyz | Wobble Wobble | 3:35 | 2000-04-15 | wk1 | 57.0 |
| ... | ... | ... | ... | ... | ... | ... |
| 2000 | Yankee Grey | Another Nine Minutes | 3:10 | 2000-04-29 | wk76 | NaN |
| 2000 | Yearwood, Trisha | Real Live Woman | 3:55 | 2000-04-01 | wk76 | NaN |
| 2000 | Ying Yang Twins | Whistle While You Tw... | 4:19 | 2000-03-18 | wk76 | NaN |
| 2000 | Zombie Nation | Kernkraft 400 | 3:30 | 2000-09-02 | wk76 | NaN |
| 2000 | matchbox twenty | Bent | 4:12 | 2000-04-29 | wk76 | NaN |

[24092 行 x 7 列]

假设我们根据特定曲目对数据进行子集划分：

```python
print(billboard_long.loc[billboard_long.track == 'Loser'])
```

| year | artist | track | time | date.entered | week | rating |
|---|---|---|---|---|---|---|
| 3 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk1 | 76.0 |
| 320 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk2 | 76.0 |
| 637 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk3 | 72.0 |
| 954 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk4 | 69.0 |
| 1271 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk5 | 67.0 |
| ... | ... | ... | ... | ... | ... | ... |
| 22510 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk72 | NaN |
| 22827 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk73 | NaN |
| 23144 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk74 | NaN |
| 23461 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk75 | NaN |
| 23778 | 2000 | 3 Doors Down | Loser | 4:24 | 2000-10-21 | wk76 | NaN |

[76 行 x 7 列]

我们可以看到，这个表实际上包含两种类型的数据：曲目信息和每周排名。最好将曲目信息存储在单独的表中。这

## 第7章 数据规范化

这样，存储在年份、艺术家、曲目和时长列中的信息就不会在数据集中重复出现。如果数据是手动输入的，这一点尤为重要。在数据录入过程中反复输入相同的值会增加数据不一致的风险。

我们可以将年份、艺术家、曲目和时长放入一个新的数据框中，为每个唯一的值组合分配一个唯一的ID。然后，我们可以在第二个数据框中使用这个唯一ID，该数据框代表输入的日期、歌曲、日期、周数和排名。整个过程可以看作是第6章中描述的连接和合并数据步骤的逆过程。

```
billboard_songs = billboard_long[
    ["year", "artist", "track", "time"]
]
print(billboard_songs.shape)
```

(24092, 4)

我们知道这个数据框中有重复的条目，所以我们需要删除重复的行。

```
billboard_songs = billboard_songs.drop_duplicates()
print(billboard_songs.shape)
```

(317, 4)

然后，我们可以为每一行数据分配一个唯一的值。有多种方法可以实现这一点，这里我们取索引值并加1，使其不从0开始。

```
billboard_songs['id'] = billboard_songs.index + 1
print(billboard_songs)
```

| | year | artist | track | time | id |
|---|---|---|---|---|---|
| 0 | 2000 | 2 Pac | Baby Don't Cry (Keep... | 4:22 | 1 |
| 1 | 2000 | 2Ge+her | The Hardest Part Of ... | 3:15 | 2 |
| 2 | 2000 | 3 Doors Down | Kryptonite | 3:53 | 3 |
| 3 | 2000 | 3 Doors Down | Loser | 4:24 | 4 |
| 4 | 2000 | 504 Boyz | Wobble Wobble | 3:35 | 5 |
| ... | ... | ... | ... | ... | ... |
| 312 | 2000 | Yankee Grey | Another Nine Minutes | 3:10 | 313 |
| 313 | 2000 | Yearwood, Trisha | Real Live Woman | 3:55 | 314 |
| 314 | 2000 | Ying Yang Twins | Whistle While You Tw... | 4:19 | 315 |
| 315 | 2000 | Zombie Nation | Kernkraft 400 | 3:30 | 316 |
| 316 | 2000 | matchbox twenty | Bent | 4:12 | 317 |

[317 行 x 5 列]

现在我们有了一个关于歌曲的独立数据框，我们可以使用新创建的id列将歌曲与其每周排名匹配起来。

```
# 将歌曲数据框合并到原始数据集
billboard_ratings = billboard_long.merge(
    billboard_songs, on=["year", "artist", "track", "time"]
)
print(billboard_ratings.shape)
```

(24092, 8)

```
print(billboard_ratings)
```

year artist track time \n0 2000 2 Pac Baby Don't Cry (Keep... 4:22
1 2000 2 Pac Baby Don't Cry (Keep... 4:22
2 2000 2 Pac Baby Don't Cry (Keep... 4:22
3 2000 2 Pac Baby Don't Cry (Keep... 4:22
4 2000 2 Pac Baby Don't Cry (Keep... 4:22
... ... ... ... ...
24087 2000 matchbox twenty Bent 4:12
24088 2000 matchbox twenty Bent 4:12
24089 2000 matchbox twenty Bent 4:12
24090 2000 matchbox twenty Bent 4:12
24091 2000 matchbox twenty Bent 4:12

date.entered week rating id
0 2000-02-26 wk1 87.0 1
1 2000-02-26 wk2 82.0 1
2 2000-02-26 wk3 72.0 1
3 2000-02-26 wk4 77.0 1
4 2000-02-26 wk5 87.0 1
... ... ... ... ...
24087 2000-04-29 wk72 NaN 317
24088 2000-04-29 wk73 NaN 317
24089 2000-04-29 wk74 NaN 317
24090 2000-04-29 wk75 NaN 317
24091 2000-04-29 wk76 NaN 317

[24092 行 x 8 列]

最后，我们选择需要的列来构建我们的评分数据框。

```
billboard_ratings = billboard_ratings[
    ["id", "date.entered", "week", "rating"]
]
print(billboard_ratings)
```

id date.entered week rating
0 1 2000-02-26 wk1 87.0
1 1 2000-02-26 wk2 82.0
2 1 2000-02-26 wk3 72.0
3 1 2000-02-26 wk4 77.0
4 1 2000-02-26 wk5 87.0
... ... ... ...
24087 317 2000-04-29 wk72 NaN
24088 317 2000-04-29 wk73 NaN
24089 317 2000-04-29 wk74 NaN
24090 317 2000-04-29 wk75 NaN
24091 317 2000-04-29 wk76 NaN

[24092 行 x 4 列]

## 结论

本章探讨了如何减少数据中的重复信息以实现高效的数据存储。数据规范化可以看作是为分析、可视化和模型拟合准备数据的逆过程。但通常你需要将多个规范化的数据集组合成一个整洁的数据集。

## 分组操作：拆分-应用-合并

分组操作是聚合、转换和过滤数据的强大方式。它们依赖于“拆分-应用-合并”的核心思想：

1.  数据根据一个或多个键被拆分成独立的部分。
2.  对数据的每个部分应用一个函数。
3.  将每个部分的结果合并起来，创建一个新的数据集。

这是一个强大的概念，因为原始数据的各个部分可以被拆分成独立的部分来执行计算。如果你过去使用过数据库，那么你应该认识到Pandas的`.groupby()`方法的工作方式与SQL的`GROUP BY`子句完全相同。“拆分-应用-合并”的概念在使用分布式计算的“大数据”系统中也被广泛使用，数据被拆分成独立的部分并分发到单独的服务器上，在那里应用一个函数，然后将结果合并起来。

本章展示的所有技术都可以在不使用`.groupby()`方法的情况下完成。例如：

-   聚合可以通过对数据框进行条件子集选择来完成
-   转换可以通过将一列传递给一个单独的函数来完成
-   过滤可以通过条件子集选择来完成

然而，当你使用`.groupby()`语句处理数据时，你的代码可以运行得更快，在创建多个分组时具有更大的灵活性，并且可以更轻松地在分布式或并行系统上处理更大的数据集。

## 学习目标

-   理解什么是分组数据
-   使用`.groupby()`操作计算数据摘要
-   对分组数据执行聚合、转换和过滤操作
-   按组分离数据以进行单独计算

### 8.1 聚合

聚合是获取多个值并返回**单个值**的过程。计算算术平均值就是一个例子，多个值被平均以产生一个单个值。

### 8.1.1 基本的单变量分组聚合

第1.4.1节展示了如何使用gapminder数据集计算分组均值。我们计算了数据中每一年的平均预期寿命并绘制了图表。这是一个使用分组操作进行数据聚合的例子；也就是说，我们使用`.groupby()`方法计算了每年所有值的摘要统计量——均值。

聚合有时也被称为汇总。这两个术语都意味着涉及某种形式的数据缩减。例如，当你计算一个摘要统计量（如均值）时，你是在获取多个值并用一个单个值来替换它们。数据量现在变小了。

```
import pandas as pd
df = pd.read_csv('data/gapminder.tsv', sep='\t')

# 计算每年的平均预期寿命
avg_life_exp_by_year = df.groupby('year')["lifeExp"].mean()

print(avg_life_exp_by_year)
```

```
year
1952    49.057620
1957    51.507401
1962    53.609249
1967    55.678290
1972    57.647386
        ...
1987    63.212613
1992    64.160338
1997    65.014676
2002    65.694923
2007    67.007423
Name: lifeExp, Length: 12, dtype: float64
```

分组语句可以看作是为一列的每个唯一值（或列的唯一值对）创建一个子集。例如，我们可以获取该列中唯一值的列表。

```
# 获取数据中唯一的年份列表
years = df.year.unique()
print(years)
```

```
[1952 1957 1962 1967 1972 1977 1982 1987 1992 1997 2002 2007]
```

我们可以遍历每个年份并选择数据子集。

```
# 选择1952年的数据子集
y1952 = df.loc[df.year == 1952, :]
print(y1952)
```

country continent year lifeExp pop \n0 Afghanistan Asia 1952 28.801 8425333
12 Albania Europe 1952 55.230 1282697
24 Algeria Africa 1952 43.077 9279525
36 Angola Africa 1952 30.015 4232095
48 Argentina Americas 1952 62.485 17876956
...
1644 Vietnam Asia 1952 40.412 26246839
1656 West Bank and Gaza Asia 1952 43.160 1030585
1668 Yemen, Rep. Asia 1952 32.548 4963829
1680 Zambia Africa 1952 42.038 2672000
1692 Zimbabwe Africa 1952 48.451 3080907
gdpPercap
0 779.445314
12 1601.056136
24 2449.008185
36 3520.610273
48 5911.315053
...
1644 605.066492
1656 1515.592329
1668 781.717576
1680 1147.388831
1692 406.884115
[142 行 x 6 列]

最后，我们可以对子集数据执行一个函数。这里我们计算lifeExp值的均值。

```
y1952_mean = y1952["lifeExp"].mean()
print(y1952_mean)
```

49.057619718309866

`.groupby()`方法本质上为每一年（即拆分数据）重复这个过程，计算均值（即应用一个函数），并方便地将所有结果返回到一个数据框中（即将值合并在一起）。

当然，均值并不是你可以使用的唯一类型的聚合函数。Pandas中有许多内置方法可以与`.groupby()`方法一起使用。

## 8.1.2 内置聚合方法

表 8.1 提供了一份非详尽的 Pandas 内置方法列表，你可以使用这些方法来聚合数据。

表 8.1 可与 .groupby() 一起使用的方法和函数

| Pandas 方法 | Numpy/Scipy 函数 | 描述 |
| :--- | :--- | :--- |
| .count() | np.count_nonzero() | 频率计数，**不**包含 NaN 值 |
| .size() | | 频率计数，**包含** NaN 值 |
| .mean() | np.mean() | 值的平均值 |
| .std() | np.std() | 样本标准差 |
| .min() | np.min() | 最小值 |
| .quantile(q=0.25) | np.percentile(q=0.25) | 值的第 25 百分位数 |
| .quantile(q=0.50) | np.percentile(q=0.50) | 值的第 50 百分位数 |
| .quantile(q=0.75) | np.percentile(q=0.75) | 值的第 75 百分位数 |
| .max() | np.max() | 最大值 |
| .sum() | np.sum() | 值的总和 |
| .var() | np.var() | 无偏方差 |
| .sem() | scipy.stats.sem() | 均值的无偏标准误差 |
| .describe() | scipy.stats.describe() | 计数、均值、标准差、最小值、25%、50%、75% 和最大值 |
| .first() | | 返回第一行 |
| .last() | | 返回最后一行 |
| .nth() | | 返回第 *n* 行（Python 从 0 开始计数） |

例如，我们可以使用 .describe() 同时计算多个汇总统计量。

```
# 按大陆分组并描述每个组
continent_describe = df.groupby('continent')["lifeExp"].describe()
print(continent_describe)
```

| continent | count | mean | std | min | 25% | 50% | 75% | max |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Africa | 624.0 | 48.865330 | 9.150210 | 23.599 | 42.37250 | 47.7920 | 54.41150 | 76.442 |
| Americas | 300.0 | 64.658737 | 9.345088 | 37.579 | 58.41000 | 67.0480 | 71.69950 | 80.653 |
| Asia | 396.0 | 60.064903 | 11.864532 | 28.801 | 51.42625 | 61.7915 | 69.50525 | 82.603 |
| Europe | 360.0 | 71.903686 | 5.433178 | 43.585 | 69.57000 | 72.2410 | 75.45050 | 81.757 |
| Oceania | 24.0 | 74.326208 | 3.795611 | 69.120 | 71.20500 | 73.6650 | 77.55250 | 81.235 |

## 8.1.3 聚合函数

你也可以使用表 8.1 “Pandas 方法”列中未列出的聚合函数。你可以调用 `.agg()` 或 `.aggregate()` 方法，并将所需的聚合函数传递进去，而不是直接调用聚合方法。使用 `.agg()` 或 `.aggregate()` 时，你将使用表 8.1 “Numpy/Scipy 函数”列中列出的函数。

> **注意**
`.agg()` 方法是 `.aggregate()` 的别名。Pandas 文档建议你使用别名 `.agg()`，而不是完整拼写的方法。

### 8.1.3.1 来自其他库的函数

我们可以通过将函数传递给 `.agg()` 方法来使用 numpy 库中的 `mean()` 函数。

```
import numpy as np

# 计算按大陆划分的平均预期寿命
# 但使用 np.mean 函数
cont_le_agg = df.groupby('continent')["lifeExp"].agg(np.mean)

print(cont_le_agg)
```

```
continent
Africa      48.865330
Americas    64.658737
Asia        60.064903
Europe      71.903686
Oceania     74.326208
Name: lifeExp, dtype: float64
```

> **注意**
当我们把函数传递给 `.agg()` 时，我们只需要实际的函数对象，而不需要“调用”该函数。这就是为什么我们写 `np.mean` 而不是 `np.mean()`。这类似于我们在第 5 章中调用 `.apply()` 的方式。

### 8.1.3.2 自定义用户函数

有时我们可能想要执行 Pandas 或其他库未提供的计算。我们可以编写自己的函数来执行所需的计算，并在 `.agg()` 中使用它。

让我们创建自己的均值函数。回顾一下均值函数：

$$mean = \bar{x} = \frac{1}{n} \sum_{i=1}^{n} x_i$$

```
def my_mean(values):
    """我计算均值的版本"""
    # 获取数字总数作为分母
    n = len(values)

    # 从 0 开始求和
    sum = 0
    for value in values:
        # 将每个值加到累加和中
        sum += value

    # 返回总和除以值的数量
    return sum / n
```

请注意，我们编写的函数只接受一个参数 `values`。然而，传递给函数的是整个值序列。这就是为什么我们需要遍历这些值来求和。

另外，我们本可以在函数中使用 `values.sum()` 来计算总和，这实际上比当前 `for` 循环的写法能更好地处理缺失值。请回顾第 5 章以复习这些概念。

我们可以将自定义函数 `my_mean` 直接传递给 `.agg()` 或 `.aggregate()` 方法。

```
# 在 agg 中使用我们的自定义函数
agg_my_mean = df.groupby('year')["lifeExp"].agg(my_mean)

print(agg_my_mean)
```

```
year
1952    49.057620
1957    51.507401
1962    53.609249
1967    55.678290
1972    57.647386
        ...
1987    63.212613
1992    64.160338
1997    65.014676
2002    65.694923
2007    67.007423
Name: lifeExp, Length: 12, dtype: float64
```

最后，我们可以编写接受多个参数的函数。只要第一个参数接收来自数据框的值序列，你就可以将其他参数作为关键字参数传递给 `.agg()` 或 `.aggregate()`。

在下面的示例中，我们将计算全球平均预期寿命 `diff_value`，并从每个分组值中减去它。

```
def my_mean_diff(values, diff_value):
    """均值与 diff_value 之间的差值
    """
    n = len(values)
    sum = 0
    for value in values:
        sum += value
    mean = sum / n
    return(mean - diff_value)
```

```
# 计算全球平均预期寿命均值
global_mean = df["lifeExp"].mean()
print(global_mean)
```

```
59.474439366197174
```

```
# 带有多个参数的自定义聚合函数
agg_mean_diff = (
    df
    .groupby("year")
    ["lifeExp"]
    .agg(my_mean_diff, diff_value=global_mean)
)
```

```
print(agg_mean_diff)
```

```
year
1952    -10.416820
1957     -7.967038
1962     -5.865190
1967     -3.796150
1972     -1.827053
        ...
1987      3.738173
1992      4.685899
1997      5.540237
2002      6.220483
2007      7.532983
Name: lifeExp, Length: 12, dtype: float64
```

## 8.1.4 同时使用多个函数

当我们想要计算多个聚合函数时，可以将各个函数作为 Python 列表传递给 `.agg()` 或 `.aggregate()`。你可以在此处使用的函数示例列在表 8.1 的 “Numpy/Scipy 函数” 列中。

```
# 计算按年份划分的 lifeExp 的计数、均值、标准差
gdf = (
    df
    .groupby("year")
    ["lifeExp"]
    .agg([np.count_nonzero, np.mean, np.std])
)

print(gdf)
```

```
          count_nonzero       mean        std
year                                          
1952               142  49.057620  12.225956
1957               142  51.507401  12.231286
1962               142  53.609249  12.097245
1967               142  55.678290  11.718858
1972               142  57.647386  11.381953
...                ...        ...        ...
1987               142  63.212613  10.556285
1992               142  64.160338  11.227380
1997               142  65.014676  11.559439
2002               142  65.694923  12.279823
2007               142  67.007423  12.073021

[12 rows x 3 columns]
```

## 8.1.5 在 .agg() / .aggregate() 中使用字典

你还可以通过其他方式在 `.agg()` 和 `.aggregate()` 方法中应用函数。例如，你可以向 `.agg()` 传递一个 Python 字典。但是，结果会因你是直接在 `DataFrame` 上聚合还是在 `Series` 对象上聚合而有所不同。

### 8.1.5.1 在 DataFrame 上

在分组的 `DataFrame` 上指定字典时，键是 `DataFrame` 的列，值是用于聚合计算的函数。这种方法允许你对一个或多个变量进行分组，并同时对不同的列使用不同的聚合函数。

```
# 在数据框上使用字典对不同列进行聚合
# 对于每一年，计算
# 平均 lifeExp、中位数 pop 和中位数 gdpPercap
gdf_dict = df.groupby("year").agg(
```

## 8.1.5.2 在 Series 上操作

过去，在 `.groupby()` 之后将字典传递给 Series，可以直接计算聚合统计量作为返回值，其中字典的键是新列的名称。然而，这种表示法与将字典传递给分组 DataFrame 时的行为不一致，如第 8.1.5.1 节中的示例所示。要在分组 Series 计算的输出中使用用户定义的列名，你需要事后重命名这些列。

```python
gdf = (
    df
    .groupby("year")
    ["lifeExp"]
    .agg(
        [
            np.count_nonzero,
            np.mean,
            np.std,
        ]
    )
    .rename(
        columns={
            "count_nonzero": "count",
            "mean": "avg",
            "std": "std_dev",
        }
    )
    .reset_index() # 返回一个扁平的 DataFrame
)

print(gdf)
```

| year | count | avg | std_dev |
|---|---|---|---|
| 1952 | 142 | 49.057620 | 12.225956 |
| 1957 | 142 | 51.507401 | 12.231286 |
| 1962 | 142 | 53.609249 | 12.097245 |
| 1967 | 142 | 55.678290 | 11.718858 |
| 1972 | 142 | 57.647386 | 11.381953 |
| ... | ... | ... | ... |
| 1987 | 142 | 63.212613 | 10.556285 |
| 1992 | 142 | 64.160338 | 11.227380 |
| 1997 | 142 | 65.014676 | 11.559439 |
| 2002 | 142 | 65.694923 | 12.279823 |
| 2007 | 142 | 67.007423 | 12.073021 |

[12 行 x 4 列]

## 8.2 Transform（转换）

当我们转换数据时，我们将 DataFrame 中的值传递给一个函数。该函数随后“转换”数据。与可以接受多个值并返回单个（聚合）值的 `.agg()` 不同，`.transform()` 接受多个值并返回值的一对一转换。也就是说，它不会减少数据量。

### 8.2.1 Z-Score 示例

让我们按年份计算预期寿命数据的 z-score。z-score 识别数据点与数据均值相差的标准差数。它将我们的数据以 0 为中心，标准差为 1。这种技术标准化了我们的数据，使得比较具有不同单位的不同变量变得更加容易。

以下是计算 z-score 的公式：

$$z = \frac{x - \mu}{\sigma}$$ (8.2)

- $x$ 是我们数据集中的一个数据点
- $\mu$ 是我们数据集的平均值，如公式 8.1 所计算
- $\sigma$ 是标准差，如公式 8.3 所计算

$$\sigma = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (x_i - \mu)^2}$$ (8.3)

让我们编写一个计算 z-score 的 Python 函数。

```python
def my_zscore(x):
    '''计算所提供数据的 z-score
    'x' 是一个值向量或 Series
    '''
    return((x - x.mean()) / x.std())
```

现在我们可以使用这个函数按组对数据进行 `.transform()`。

```python
transform_z = df.groupby('year')["lifeExp"].transform(my_zscore)

print(transform_z)
```

```
0       -1.656854
1       -1.731249
2       -1.786543
3       -1.848157
4       -1.894173
        ...
1699    -0.081621
1700    -0.336974
1701    -1.574962
1702    -2.093346
1703    -1.948180
Name: lifeExp, Length: 1704, dtype: float64
```

注意我们原始 DataFrame 的形状，以及 `transform_z` 值的形状。两者具有相同的行数和数据。

```python
# 注意我们数据中的行数
print(df.shape)

(1704, 6)

# 注意我们转换结果中的值数量
print(transform_z.shape)

(1704,)
```

scipy 库有自己的 `zscore()` 函数。让我们在 `.groupby()` `.transform()` 中使用它的 `zscore()` 函数，并将其与不使用 `.groupby()` 时的情况进行比较。

```python
from scipy.stats import zscore

# 计算分组的 zscore
sp_z_grouped = df.groupby('year')["lifeExp"].transform(zscore)

# 计算未分组的 zscore
sp_z_nogroup = zscore(df["lifeExp"])
```

注意，并非所有的 `zscore()` 值都相同。

```python
# 分组的 z-score
print(transform_z.head())

0   -1.656854
1   -1.731249
2   -1.786543
3   -1.848157
4   -1.894173
Name: lifeExp, dtype: float64

# 使用 scipy 的分组 z-score
print(sp_z_grouped.head())

0   -1.662719
1   -1.737377
2   -1.792867
3   -1.854699
4   -1.900878
Name: lifeExp, dtype: float64

# 未分组的 z-score
print(sp_z_nogroup[:5])

0   -2.375334
1   -2.256774
2   -2.127837
3   -1.971178
4   -1.811033
Name: lifeExp, dtype: float64
```

我们的分组结果是相似的。然而，当我们在 `.groupby()` 之外计算 z-score 时，我们得到的是在整个数据集上计算的 z-score，而不是按组分解的。

### 8.2.2 缺失值示例

第 9 章涵盖了缺失值，并探讨了我们如何填充缺失值。在该章的埃博拉数据集示例中，使用 `.interpolate()` 方法或向前/向后填充数据来填充缺失数据更有意义。

在某些数据集中，用列的平均值填充缺失值也可能有意义。然而，在其他时候，根据特定组来填充缺失数据可能更有意义。让我们使用 seaborn 库附带的 tips 数据集。

```python
import seaborn as sns
import numpy as np

# 设置随机种子以使结果可确定
np.random.seed(42)

# 从 tips 中抽取 10 行
tips_10 = sns.load_dataset("tips").sample(10)

# 随机选择 4 个 'total_bill' 值并将其转换为缺失值
tips_10.loc[
    np.random.permutation(tips_10.index)[:4],
    "total_bill"
] = np.NaN

print(tips_10)
```

| | total_bill | tip | sex | smoker | day | time | size |
|---|---|---|---|---|---|---|---|
| 24 | 19.82 | 3.18 | Male | No | Sat | Dinner | 2 |
| 6 | 8.77 | 2.00 | Male | No | Sun | Dinner | 2 |
| 153 | NaN | 2.00 | Male | No | Sun | Dinner | 4 |
| 211 | NaN | 5.16 | Male | Yes | Sat | Dinner | 4 |
| 198 | NaN | 2.00 | Female | Yes | Thur | Lunch | 2 |
| 176 | NaN | 2.00 | Male | Yes | Sun | Dinner | 2 |
| 192 | 28.44 | 2.56 | Male | Yes | Thur | Lunch | 2 |
| 124 | 12.48 | 2.52 | Female | No | Thur | Lunch | 2 |
| 9 | 14.78 | 3.23 | Male | No | Sun | Dinner | 2 |
| 101 | 15.38 | 3.00 | Female | Yes | Fri | Dinner | 2 |

第 9 章还展示了如何使用 `.fillna()` 方法填充缺失值。然而，我们可能不想简单地用 `total_bill` 的平均值填充缺失值。也许 `sex` 列中的 Male 和 Female 值具有不同的消费习惯，或者 `total_bill` 值在一天中的时间（`time`）和餐桌大小（`size`）之间有所不同。这些都是处理数据时需要考虑的有效问题。

我们可以使用 `.groupby()` 方法计算一个统计量来填充缺失值。我们不使用 `.agg()`，而是使用 `.transform()` 方法。首先，让我们按性别统计非缺失值的数量。

```python
count_sex = tips_10.groupby('sex').count()
print(count_sex)
```

| | total_bill | tip | smoker | day | time | size |
|---|---|---|---|---|---|---|
| sex | | | | | | |
| Male | 4 | 7 | 7 | 7 | 7 | 7 |
| Female | 2 | 3 | 3 | 3 | 3 | 3 |

这个结果给出了每个 `sex` 值在每个列中的非缺失值数量。我们有三个 `Male` 的缺失值和一个 `Female` 的缺失值。现在让我们计算一个分组平均值，并使用分组平均值来填充缺失值。

```python
def fill_na_mean(x):
    """返回给定向量的平均值"""
    avg = x.mean()
    return x.fillna(avg)

# 按 'sex' 计算 'total_bill' 的平均值
total_bill_group_mean = (
    tips_10
    .groupby("sex")
    .total_bill
    .transform(fill_na_mean)
)

# 赋值给原始数据中的一个新列
# 你也可以通过使用 'total_bill' 来替换原始列
tips_10["fill_total_bill"] = total_bill_group_mean
```

如果我们只看两个 `total_bill` 列，我们会看到为 `NaN` 缺失值填充了不同的值。

```python
print(tips_10[['sex', 'total_bill', 'fill_total_bill']])
```

| | sex | total_bill | fill_total_bill |
|---|---|---|---|
| 24 | Male | 19.82 | 19.8200 |
| 6 | Male | 8.77 | 8.7700 |
| 153 | Male | NaN | 17.9525 |
| 211 | Male | NaN | 17.9525 |
| 198 | Female | NaN | 13.9300 |
| 176 | Male | NaN | 17.9525 |
| 192 | Male | 28.44 | 28.4400 |
| 124 | Female | 12.48 | 12.4800 |
| 9 | Male | 14.78 | 14.7800 |
| 101 | Female | 15.38 | 15.3800 |

## 8.3 Filter（筛选）

你可以使用 `.groupby()` 方法执行的最后一种操作是 `.filter()`。这允许你按键拆分数据，然后对数据执行某种布尔子集操作。与所有 `.groupby()` 示例一样，你可以通过使用常规子集操作来完成相同的事情，如第 1.3 节和第 2.4.1 节所述。让我们使用完整的 tips 数据集，并查看各种 `size` 值的观测数量。

# 加载小费数据集
tips = sns.load_dataset('tips')

# 注意原始数据中的行数
print(tips.shape)

(244, 7)

# 查看餐桌大小的频率计数
print(tips['size'].value_counts())

2    156
3     38
4     37
5      5
1      4
6      4
Name: size, dtype: int64

输出显示，大小为1、5和6的餐桌并不常见。根据你的需求，你可能希望过滤掉这些数据点。在这个例子中，我们希望每个组包含30个或更多的观测值。
为了实现这个目标，我们可以对分组操作使用`.filter()`方法。

# 过滤数据，使每个组拥有超过30个观测值
tips_filtered = (
    tips
    .groupby("size")
    .filter(lambda x: x["size"].count() >= 30)
)

输出显示我们的数据集已被过滤。

print(tips_filtered.shape)

(231, 7)

print(tips_filtered['size'].value_counts())

2    156
3     38
4     37
Name: size, dtype: int64

## 8.4 pandas.core.groupby.DataFrameGroupBy 对象

`.aggregate()`、`.transform()` 和 `.filter()` 方法是处理 Pandas 中分组对象的常用方式。在本节中，我们将探讨分组对象的一些内部工作原理。`.groupby()` 文档是了解 `.groupby()` 更多细微特性的绝佳资源。¹

### 8.4.1 分组

在本章中，我们一直在 `.groupby()` 之后直接链接 `.agg()`、`.transform()` 或 `.filter()`。然而，我们实际上可以在执行这些其他方法之前保存 `.groupby()` 的结果。我们将从子集化的 tips 数据集开始。

tips_10 = sns.load_dataset('tips').sample(10, random_state=42)
print(tips_10)

| total_bill | tip | sex | smoker | day | time | size |
|---|---|---|---|---|---|---|
| 24 | 19.82 | 3.18 | Male | No | Sat | Dinner | 2 |
| 6 | 8.77 | 2.00 | Male | No | Sun | Dinner | 2 |
| 153 | 24.55 | 2.00 | Male | No | Sun | Dinner | 4 |
| 211 | 25.89 | 5.16 | Male | Yes | Sat | Dinner | 4 |
| 198 | 13.00 | 2.00 | Female | Yes | Thur | Lunch | 2 |
| 176 | 17.89 | 2.00 | Male | Yes | Sun | Dinner | 2 |
| 192 | 28.44 | 2.56 | Male | Yes | Thur | Lunch | 2 |
| 124 | 12.48 | 2.52 | Female | No | Thur | Lunch | 2 |
| 9 | 14.78 | 3.23 | Male | No | Sun | Dinner | 2 |
| 101 | 15.38 | 3.00 | Female | Yes | Fri | Dinner | 2 |

我们可以选择只保存 groupby 对象，而不对其执行任何其他 `.agg()`、`.transform()` 或 `.filter()` 方法。

# 只保存分组对象
grouped = tips_10.groupby('sex')

# 注意我们只得到对象及其内存位置
print(grouped)

<pandas.core.groupby.generic.DataFrameGroupBy object at 0x15ed37880>

当我们尝试打印分组结果时，我们得到一个内存引用，数据类型是 Pandas DataFrameGroupBy 对象。在底层，实际上还没有进行任何计算，因为我们从未执行需要计算的操作。如果我们想实际查看计算后的分组，可以调用 `groups` 属性。

> 1. groupby() 文档：https://pandas.pydata.org/pandas-docs/stable/user_guide/groupby.html

# 查看 groupby 的实际分组
# 它只返回索引
print(grouped.groups)

{'Male': [24, 6, 153, 211, 176, 192, 9], 'Female': [198, 124, 101]}

即使我们从分组对象中请求分组，我们也只得到数据框的索引。可以将此索引视为指示行号。这主要是为了优化性能。同样，我们还没有计算任何东西。
这种方法确实允许你只保存分组结果。然后你可以执行多个 `.agg()`、`.transform()` 或 `.filter()` 操作，而无需再次处理 `.groupby()` 语句。

### 8.4.2 涉及多个变量的分组计算

Python 的一个优点是它遵循 EAFP 口号：“请求原谅比请求许可更容易”。在本章中，我们一直在对单个列执行 `.groupby()` 计算。然而，如果我们在 `.groupby()` 之后立即指定我们想要的计算，Python 将对所有它能处理的列执行计算，并静默地丢弃其余的列。
这是一个按性别对所有列进行分组求平均值的例子。

# 计算相关列的平均值
avgs = grouped.mean()
print(avgs)

total_bill       tip      size
sex
Male       20.02  2.875714  2.571429
Female     13.62  2.506667  2.000000

如你所见，并非所有列都报告了平均值。

# 列出所有列
print(tips_10.columns)

Index(['total_bill', 'tip', 'sex', 'smoker', 'day', 'time', 'size'],
      dtype='object')

`smoker`、`day` 和 `time` 列没有出现在结果中，因为这些列不包含数值，而是包含分类值。以 `time` 列为例，`Dinner` 和 `Lunch` 这些术语没有算术平均值。

### 8.4.3 选择特定组

如果我们想提取特定的组，可以使用 `.get_group()` 方法，并传入我们想要的组。例如，如果我们想要 `Female` 的值：

# 第8章 Groupby 操作：拆分-应用-合并

# 获取 'Female' 组
female = grouped.get_group('Female')
print(female)

| total_bill | tip | sex | smoker | day | time | size |
|---|---|---|---|---|---|---|
| 198 | 13.00 | 2.00 | Female | Yes | Thur | Lunch | 2 |
| 124 | 12.48 | 2.52 | Female | No | Thur | Lunch | 2 |
| 101 | 15.38 | 3.00 | Female | Yes | Fri | Dinner | 2 |

### 8.4.4 遍历分组

只保存 groupby 对象的另一个好处是，你可以单独遍历这些组。有时，使用 `for` 循环来构思问题比尝试制定 `.agg()`、`.transform()` 或 `.filter()` 方法更容易。有时这可能是完成任务的唯一方法。其他时候，它可能是目前完成任务的方式，你可以稍后优化解决方案。
我们可以像遍历 Python 中的任何其他容器一样，使用 `for` 循环遍历我们的分组值。

for sex_group in grouped:
    print(sex_group)

| ('Male', | total_bill | tip | sex | smoker | day | time | size |
|---|---|---|---|---|---|---|---|
| 24 | 19.82 | 3.18 | Male | No | Sat | Dinner | 2 |
| 6 | 8.77 | 2.00 | Male | No | Sun | Dinner | 2 |
| 153 | 24.55 | 2.00 | Male | No | Sun | Dinner | 4 |
| 211 | 25.89 | 5.16 | Male | Yes | Sat | Dinner | 4 |
| 176 | 17.89 | 2.00 | Male | Yes | Sun | Dinner | 2 |
| 192 | 28.44 | 2.56 | Male | Yes | Thur | Lunch | 2 |
| 9 | 14.78 | 3.23 | Male | No | Sun | Dinner | 2) |
| ('Female', | total_bill | tip | sex | smoker | day | time | size |
| 198 | 13.00 | 2.00 | Female | Yes | Thur | Lunch | 2 |
| 124 | 12.48 | 2.52 | Female | No | Thur | Lunch | 2 |
| 101 | 15.38 | 3.00 | Female | Yes | Fri | Dinner | 2) |

如果你尝试从分组对象中只获取第一个索引，你会得到一个错误消息。这个对象仍然是一个 pandas.core.groupby.DataFrameGroupBy 对象，而不是一个真正的 Pandas 容器。

# 你无法真正从分组对象中获取第0个元素
print(grouped[0])

KeyError: 'Column not found: 0'
现在，让我们修改 `for` 循环，只显示第一个元素，以及我们遍历分组对象时得到的一些信息。

8.4 pandas.core.groupby.DataFrameGroupBy 对象 193

for sex_group in grouped:
    # 获取对象的类型（元组）
    print(f'the type is: {type(sex_group)}\n')

    # 获取对象的长度（2个元素）
    print(f'the length is: {len(sex_group)}\n')

    # 获取第一个元素
    first_element = sex_group[0]
    print(f'the first element is: {first_element}\n')

    # 第一个元素的类型（字符串）
    print(f'it has a type of: {type(sex_group[0])}\n')

    # 获取第二个元素
    second_element = sex_group[1]
    print(f'the second element is:\n{second_element}\n')

    # 获取第二个元素的类型（数据框）
    print(f'it has a type of: {type(second_element)}\n')

    # 打印我们得到的内容
    print(f'what we have:')
    print(sex_group)

    # 第一次迭代后停止
    break

the type is: <class 'tuple'>

the length is: 2

the first element is: Male

it has a type of: <class 'str'>

the second element is:
    total_bill   tip     sex smoker  day    time  size
24       19.82  3.18   Male     No   Sat  Dinner     2
6         8.77  2.00   Male     No   Sun  Dinner     2
153      24.55  2.00   Male     No   Sun  Dinner     4
211      25.89  5.16   Male    Yes   Sat  Dinner     4
176      17.89  2.00   Male    Yes   Sun  Dinner     2
192      28.44  2.56   Male    Yes  Thur   Lunch     2
9        14.78  3.23   Male     No   Sun  Dinner     2

it has a type of: <class 'pandas.core.frame.DataFrame'>

我们得到的是：
('Male', total_bill tip sex smoker day time size
24 19.82 3.18 Male No Sat Dinner 2
6 8.77 2.00 Male No Sun Dinner 2
153 24.55 2.00 Male No Sun Dinner 4
211 25.89 5.16 Male Yes Sat Dinner 4
176 17.89 2.00 Male Yes Sun Dinner 2
192 28.44 2.56 Male Yes Thur Lunch 2
9 14.78 3.23 Male No Sun Dinner 2)

这是一个包含两个元素的元组，第一个元素是表示“Male”键的字符串，第二个元素是“Male”数据的DataFrame。
如果你愿意，可以跳过本章介绍的所有技巧，以这种方式遍历分组后的值来进行计算。再次强调，有时这可能是完成任务的唯一方法。也许你想对每个组检查一个复杂的条件，或者想将每个组分别写入不同的文件。如果你需要逐个遍历组，这个选项是可用的。

## 8.4.5 多重分组

到目前为止，本章在`.groupby()`方法中只包含了一个变量。实际上，我们可以在`.groupby()`过程中添加多个变量。第1.4.1节简要展示了这样一个例子。
假设我们想按性别、一天中的时间（time）和星期几（day）来计算小费数据的平均值。我们可以传入一个Python列表`['sex', 'time']`，而不是我们一直使用的单个字符串。

```
# 按性别和时间计算平均值
bill_sex_time = tips_10.groupby(['sex', 'time'])

group_avg = bill_sex_time.mean()
```

## 8.4.6 展平结果（.reset_index()）

本节将涵盖的最后一个主题是`.groupby()`语句的结果。让我们看看刚刚计算的`group_avg`的类型。

```
# group_avg的类型
print(type(group_avg))
```

<class 'pandas.core.frame.DataFrame'>
我们得到了一个DataFrame，但结果看起来有点奇怪：数据框中似乎有空单元格。
如果我们查看列，会得到预期的结果。

```
print(group_avg.columns)
```

Index(['total_bill', 'tip', 'size'], dtype='object')

然而，当我们查看索引时，会发生更有趣的事情。

```
print(group_avg.index)
```

```
MultiIndex([('Male', 'Lunch'),
           ('Male', 'Dinner'),
           ('Female', 'Lunch'),
           ('Female', 'Dinner')],
          names=['sex', 'time'])
```

如果我们愿意，可以使用MultiIndex。如果我们想得到一个常规的扁平数据框，可以在结果上调用`.reset_index()`方法。

```
group_method = tips_10.groupby(['sex', 'time']).mean().reset_index()
print(group_method)
```

| sex | time | total_bill | tip | size |
|---|---|---|---|---|
| 0 | Male | Lunch | 28.440000 | 2.560000 | 2.000000 |
| 1 | Male | Dinner | 18.616667 | 2.928333 | 2.666667 |
| 2 | Female | Lunch | 12.740000 | 2.260000 | 2.000000 |
| 3 | Female | Dinner | 15.380000 | 3.000000 | 2.000000 |

或者，我们可以在`.groupby()`方法中使用`as_index=False`参数（默认值为True）。

```
group_param = tips_10.groupby(['sex', 'time'], as_index=False).mean()
print(group_param)
```

| sex | time | total_bill | tip | size |
|---|---|---|---|---|
| 0 | Male | Lunch | 28.440000 | 2.560000 | 2.000000 |
| 1 | Male | Dinner | 18.616667 | 2.928333 | 2.666667 |
| 2 | Female | Lunch | 12.740000 | 2.260000 | 2.000000 |
| 3 | Female | Dinner | 15.380000 | 3.000000 | 2.000000 |

## 8.5 使用MultiIndex

有时，你可能想在`.groupby()`方法之后链接计算。你总是可以“展平”结果，然后执行另一个`.groupby()`语句，但这可能并不总是执行计算的最有效方式。
我们从芝加哥流感病例的流行病学模拟数据开始（这是一个相当大的数据集）。

# 第8章 Groupby操作：拆分-应用-合并

```
# 注意我们甚至可以读取csv的压缩zip文件
intv_df = pd.read_csv('data/epi_sim.zip')

print(intv_df)
```

ig_type intervened pid rep sid tr
0 3 40 294524448 1 201 0.000135
1 3 40 294571037 1 201 0.000135
2 3 40 290699504 1 201 0.000135
3 3 40 288354895 1 201 0.000135
4 3 40 292271290 1 201 0.000135
... ... ... ... ... ... ...
9434648 2 87 345636694 2 201 0.000166
9434649 3 87 295125214 2 201 0.000166
9434650 2 89 292571119 2 201 0.000166
9434651 3 89 292528142 2 201 0.000166
9434652 2 95 291956763 2 201 0.000166

[9434653 行 x 6 列]

> 关于流行病学模拟数据集
该数据集来自一个使用名为Indemics的程序运行的模拟。它由弗吉尼亚理工学院网络动力学与模拟科学实验室开发。
该程序的参考文献是：
- Bisset KR, Chen J, Deodhar S, Feng X, Ma Y, Marathe MV. Indemics: An interactive high-performance computing framework for data intensive epidemic modeling. ACM Transactions on Modeling and Computer Simulation. 2014; 24(1):10. 1145/2501602. doi:10.1145/2501602.
- Deodhar S, Bisset K, Chen J, Ma Y, Marathe MV. Enhancing software capability through integration of distinct software in epidemiological systems. 2nd ACM SIGHIT International Health Informatics Symposium, 2012.
- Bisset KR, Chen J, Feng X, Ma Y, Marathe MV. Indemics: An interactive data intensive framework for high performance epidemic simulation. In Proceedings the 24rd International Conference on Conference on Supercomputing. 2010; 233-242.

该数据集包含六列：

- ig_type：边类型（网络中两个节点之间的关系类型，例如“学校”和“工作”）
- intervened：模拟中对给定人员（pid）进行干预的时间
- pid：模拟人员的ID号
- rep：重复运行（每组模拟参数运行多次）
- sid：模拟ID
- tr：流感病毒的传播能力值

让我们统计每个重复运行、干预时间和治疗值的干预次数。这里，我们任意统计ig_type。我们只需要一个值来获取各组的观测计数。

```
count_only = (
    intv_df
    .groupby(["rep", "intervened", "tr"])
    ["ig_type"]
    .count()
)

print(count_only)
```

```
rep  intervened  tr
0    8            0.000166    1
     9            0.000152    3
                   0.000166    1
     10           0.000152    1
                   0.000166    1
                   ..
2    193          0.000135    1
                   0.000152    1
     195          0.000135    1
     198          0.000166    1
     199          0.000135    1
Name: ig_type, Length: 1196, dtype: int64
```

既然我们已经完成了`.groupby().count()`，我们可以执行另一个`.groupby()`来计算平均值。然而，我们最初的`.groupby()`方法返回的不是常规的扁平数据框。

```
print(type(count_only))
```

```
<class 'pandas.core.series.Series'>
```

相反，结果是一个多级索引序列。如果我们想执行另一个`.groupby()`操作，必须传入`levels`参数来引用多级索引的级别。这里我们分别传入`[0, 1, 2]`来表示第一、第二和第三索引级别。

```
count_mean = count_only.groupby(level=[0, 1, 2]).mean()
print(count_mean.head())
```

rep intervened tr
0 8 0.000166 1.0
9 0.000152 3.0
0.000166 1.0
10 0.000152 1.0
0.000166 1.0
Name: ig_type, dtype: float64

我们可以在一个命令中组合所有这些操作。

```
count_mean = (
    intv_df
    .groupby(["rep", "intervened", "tr"])["ig_type"]
    .count()
    .groupby(level=[0, 1, 2])
    .mean()
)
```

图8.1展示了我们的结果。

```
import seaborn as sns
import matplotlib.pyplot as plt

fig = sns.lmplot(
    data=count_mean.reset_index(),
    x="intervened",
    y="ig_type",
    hue="rep",
    col="tr",
    fit_reg=False,
    palette="viridis"
)

plt.show()
```

![](img/6e628ac1c086fd818d183bb19f05be65_238_0.png)

![](img/6e628ac1c086fd818d183bb19f05be65_239_0.png)

图8.2 分组累积计数。该图显示其中一个重复运行在我们的模拟中没有运行。

前面的例子展示了我们如何传入一个级别来执行额外的`.groupby()`计算。它使用了整数位置，但我们也可以传入级别的字符串，使代码更具可读性。
这里，我们不查看`.mean()`，而是使用`.cumsum()`进行累积求和。
图8.2展示了我们的结果。

```
cumulative_count = (
    intv_df
    .groupby(["rep", "intervened", "tr"])
    ["ig_type"]
    .count()
    .groupby(level=["rep"])
    .cumsum()
    .reset_index()
)

fig = sns.lmplot(
    data=cumulative_count,
    x="intervened",
    y="ig_type",
    hue="rep",
    col="tr",
    fit_reg=False,
    palette="viridis"
)
plt.show()
```

## 结论

`.groupby()`语句遵循“拆分-应用-合并”的模式。这是一个强大的概念，对数据分析来说不一定新颖，但它可以帮助你思考你的

## 第8章 分组操作：拆分-应用-合并

以一种更易于扩展到“大数据”和“分布式”系统的方式来处理数据和流程。

我强烈建议你查阅 `.groupby()` 方法的文档以及 `.groupby()` 的通用文档，因为使用分组语句可以完成更多复杂操作。本章涵盖的内容应足以满足绝大多数需求和用例。

## 第三部分

## 数据类型

- **第9章** 缺失数据
- **第10章** 数据类型
- **第11章** 字符串与文本数据
- **第12章** 日期与时间

在获取了所有需要的数据后，我们就可以开始处理其中的不同部分。处理缺失数据（第9章）、更改列中存储的数据类型（第10章），以及处理字符串（第11章）和日期时间（第12章）数据，都是我们在数据清洗和整理过程中需要能够处理的常见数据类型。

## 第9章 缺失数据

你很少会得到一个没有任何缺失值的数据集。缺失数据有多种表示方式。在数据库中，它们是 NULL 值；某些编程语言使用 NA；根据数据来源的不同，缺失值可能是一个空字符串 `""`，甚至是像 88 或 99 这样的数值。Pandas 将缺失值显示为 NaN。

## 学习目标

- 识别 pandas 中缺失值的表示方式
- 了解数据处理过程中数据可能缺失的潜在原因
- 使用不同的函数来填充缺失值

### 9.1 什么是 NaN 值？

Pandas 中的 NaN 值来自 numpy。缺失值在 Pandas 中可能以几种方式使用或显示——NaN、NAN 或 nan——在指定缺失（浮点）数字方面它们是相同的，但在相等性方面它们并不相同。附录 I 描述了这些缺失值是如何导入的。

```python
# 仅导入 numpy 缺失值
from numpy import NaN, NAN, nan
```

缺失值与其他类型的数据不同，因为它们实际上不等于任何东西，甚至不等于自身。数据缺失，因此没有相等的概念。NaN 不等同于 0 或空字符串 `""`。这被称为“三值逻辑”。

```python
print(NaN == True)

False
print(NaN == 0)

False
print(NaN == "")

False
print(NaN == NaN)

False
print(NaN == NAN)

False
print(NaN == nan)

False
print(nan == NAN)

False
```

Pandas 有用于测试缺失值的函数 `isnull()`。

```python
import pandas as pd
print(pd.isnull(NaN))

True
print(pd.isnull(nan))

True
print(pd.isnull(NAN))

True
```

Pandas 也有用于测试非缺失值的函数 `notnull()`。

```python
print(pd.notnull(NaN))

False
print(pd.notnull(42))

True
print(pd.notnull('missing'))

True
```

### 9.2 缺失值从何而来？

我们可以在加载包含缺失值的数据集时获得缺失值，或者从数据整理过程中产生。

#### 9.2.1 加载数据

我们在第6章使用的调查数据包含一个名为 `visited` 的数据集，其中包含缺失数据。当我们加载数据时，Pandas 自动找到了缺失的数据单元格，并为我们提供了一个在相应单元格中包含 `NaN` 值的数据框。在 `read_csv()` 函数中，有三个参数与读取缺失值相关：`na_values`、`keep_default_na` 和 `na_filter`。

`na_values` 参数允许你指定额外的缺失值或 `NaN` 值。你可以传入一个 Python `str`（即字符串）或一个类似列表的对象，这些值在读取文件时会被自动编码为缺失值。当然，默认的缺失值，如 `NA`、`NaN` 或 `nan`，已经可用，这就是为什么这个参数并不总是被使用。一些健康数据可能将 99 编码为缺失值；要指定使用此值，你可以设置 `na_values=[99]`。

`keep_default_na` 参数是一个 `bool`（即 `True` 或 `False` 布尔值），允许你指定是否需要将任何额外的值视为缺失。此参数默认为 `True`，意味着使用 `na_values` 参数指定的任何额外缺失值将被追加到缺失值列表中。但是，`keep_default_na` 也可以设置为 `keep_default_na=False`，这将**仅**使用 `na_values` 中指定的缺失值。

最后，`na_filter` 是一个 `bool`，它将指定是否将任何值读取为缺失。`na_filter=True` 的默认值意味着缺失值将被编码为 `NaN`。如果我们设置 `na_filter=False`，那么没有任何值会被重新编码为缺失。这个参数可以被视为关闭为 `na_values` 和 `keep_default_na` 设置的所有参数的一种方式，但更可能在你希望通过加载没有缺失值的数据来提升性能时使用。

```python
# 设置数据位置
visited_file = 'data/survey_visited.csv'

print(pd.read_csv(visited_file))
```

```
   ident  site       dated
0    619  DR-1  1927-02-08
1    622  DR-1  1927-02-10
2    734  DR-3  1939-01-07
3    735  DR-3  1930-01-12
4    751  DR-3  1930-02-26
5    752  DR-3         NaN
6    837  MSK-4 1932-01-14
7    844  DR-1  1932-03-22
```

```python
print(pd.read_csv(visited_file, keep_default_na=False))
```

```
   ident  site      dated
0   619  DR-1  1927-02-08
1   622  DR-1  1927-02-10
2   734  DR-3  1939-01-07
3   735  DR-3  1930-01-12
4   751  DR-3  1930-02-26
5   752  DR-3
6   837  MSK-4  1932-01-14
7   844  DR-1  1932-03-22
```

```python
print(
    pd.read_csv(visited_file, na_values=[""], keep_default_na=False)
)
```

```
   ident  site      dated
0   619  DR-1  1927-02-08
1   622  DR-1  1927-02-10
2   734  DR-3  1939-01-07
3   735  DR-3  1930-01-12
4   751  DR-3  1930-02-26
5   752  DR-3          NaN
6   837  MSK-4  1932-01-14
7   844  DR-1  1932-03-22
```

#### 9.2.2 合并数据

第6章向你展示了如何组合数据集。该章中的一些示例在输出中包含了缺失值。如果我们重新创建第6.4.3节中的合并表，我们将在合并输出中看到缺失值。

```python
visited = pd.read_csv('data/survey_visited.csv')
survey = pd.read_csv('data/survey_survey.csv')
```

```python
print(visited)
```

```
   ident  site      dated
0   619  DR-1  1927-02-08
1   622  DR-1  1927-02-10
2   734  DR-3  1939-01-07
3   735  DR-3  1930-01-12
4   751  DR-3  1930-02-26
5   752  DR-3          NaN
6   837  MSK-4  1932-01-14
7   844  DR-1  1932-03-22
```

```python
print(survey)
```

```
   taken person quant  reading
0    619   dyer   rad      9.82
1    619   dyer   sal      0.13
2    622   dyer   rad      7.80
3    622   dyer   sal      0.09
4    734     pb   rad      8.41
..   ...    ...   ...       ...
16   752    roe   sal     41.60
17   837   lake   rad      1.46
18   837   lake   sal      0.21
19   837    roe   sal     22.50
20   844    roe   rad     11.25

[21 rows x 4 columns]
```

```python
vs = visited.merge(survey, left_on='ident', right_on='taken')
print(vs)
```

```
   ident  site       dated  taken person quant  reading
0    619  DR-1  1927-02-08    619   dyer   rad      9.82
1    619  DR-1  1927-02-08    619   dyer   sal      0.13
2    622  DR-1  1927-02-10    622   dyer   rad      7.80
3    622  DR-1  1927-02-10    622   dyer   sal      0.09
4    734  DR-3  1939-01-07    734     pb   rad      8.41
..   ...   ...         ...    ...    ...   ...       ...
16   752  DR-3         NaN    752    roe   sal     41.60
17   837  MSK-4  1932-01-14    837   lake   rad      1.46
18   837  MSK-4  1932-01-14    837   lake   sal      0.21
19   837  MSK-4  1932-01-14    837    roe   sal     22.50
20   844  DR-1  1932-03-22    844    roe   rad     11.25

[21 rows x 7 columns]
```

#### 9.2.3 用户输入值

用户也可能创建缺失值——例如，通过从计算中创建一个值向量或手动整理的向量。为了在第2.1节示例的基础上进行扩展，我们将创建自己的包含缺失值的数据。NaN 值对 Series 和 DataFrame 对象都是有效的。

```python
# series 中的缺失值
num_legs = pd.Series({'goat': 4, 'amoeba': nan})
print(num_legs)
```

```
goat      4.0
amoeba    NaN
dtype: float64
```

```python
# dataframe 中的缺失值
scientists = pd.DataFrame(
    {
        "Name": ["Rosaline Franklin", "William Gosset"],
        "Occupation": ["Chemist", "Statistician"],
        "Born": ["1920-07-25", "1876-06-13"],
        "Died": ["1958-04-16", "1937-10-16"],
        "missing": [NaN, nan],
    }
)
print(scientists)
```

```
                 Name       Occupation        Born        Died  missing
0  Rosaline Franklin          Chemist  1920-07-25  1958-04-16      NaN
1      William Gosset  Statistician  1876-06-13  1937-10-16      NaN
```

你会注意到 missing 列的 dtype 将是 float64。这是因为来自 numpy 的 NaN 缺失值是一个浮点值。

```python
print(scientists.dtypes)
```

```
Name            object
Occupation      object
Born            object
Died            object
missing         float64
dtype: object
```

你也可以直接将一列缺失值赋值给数据框。

```python
# 创建一个新的 dataframe
scientists = pd.DataFrame(
    {
        "Name": ["Rosaline Franklin", "William Gosset"],
        "Occupation": ["Chemist", "Statistician"],
        "Born": ["1920-07-25", "1876-06-13"],
        "Died": ["1958-04-16", "1937-10-16"],
    }
)

# 赋值一列缺失值
scientists["missing"] = nan

print(scientists)
```

```
                 Name       Occupation        Born        Died  missing
0  Rosaline Franklin          Chemist  1920-07-25  1958-04-16      NaN
1      William Gosset  Statistician  1876-06-13  1937-10-16      NaN
```

## 9.2.4 重新索引

向数据中引入缺失值的另一种方法是重新索引你的数据框。当你想向数据框添加新索引，同时又想保留其原始值时，这种方法很有用。一个常见的用例是当索引表示某个时间间隔，而你想添加更多日期时。

如果我们只想查看第1.5节中Gapminder数据图中2000年至2010年的年份，我们可以执行相同的分组操作，对数据进行子集化，然后重新索引。

```python
gapminder = pd.read_csv('data/gapminder.tsv', sep='\t')

life_exp = gapminder.groupby(['year'])['lifeExp'].mean()
print(life_exp)
```

```
year
1952    49.057620
1957    51.507401
1962    53.609249
1967    55.678290
1972    57.647386
...
1987    63.212613
1992    64.160338
1997    65.014676
2002    65.694923
2007    67.007423
Name: lifeExp, Length: 12, dtype: float64
```

我们可以通过对数据进行子集化并使用 `.reindex()` 方法来重新索引。

```python
# 子集化
y2000 = life_exp[life_exp.index > 2000]
print(y2000)
```

```
year
2002    65.694923
2007    67.007423
Name: lifeExp, dtype: float64
```

```python
# 重新索引
print(y2000.reindex(range(2000, 2010)))
```

```
year
2000          NaN
2001          NaN
2002    65.694923
2003          NaN
2004          NaN
2005          NaN
2006          NaN
2007    67.007423
2008          NaN
2009          NaN
Name: lifeExp, dtype: float64
```

## 9.3 处理缺失数据

现在我们知道了缺失值是如何产生的，让我们看看在处理数据时它们的行为。

### 9.3.1 查找和计数缺失数据

查看缺失值数量的一种方法是计数。

```python
ebola = pd.read_csv('data/country_timeseries.csv')

# 计算非缺失值的数量
print(ebola.count())
```

```
Date 122
Day 122
Cases_Guinea 93
Cases_Liberia 83
Cases_SierraLeone 87
...
Deaths_Nigeria 38
Deaths_Senegal 22
Deaths_UnitedStates 18
Deaths_Spain 16
Deaths_Mali 12
Length: 18, dtype: int64
```

你也可以从总行数中减去非缺失行的数量。

```python
num_rows = ebola.shape[0]
num_missing = num_rows - ebola.count()
print(num_missing)
```

```
Date 0
Day 0
Cases_Guinea 29
Cases_Liberia 39
Cases_SierraLeone 35
...
Deaths_Nigeria 84
Deaths_Senegal 100
Deaths_UnitedStates 104
Deaths_Spain 106
Deaths_Mali 110
Length: 18, dtype: int64
```

如果你想计算数据中缺失值的总数，或者计算特定列的缺失值数量，可以使用numpy的 `count_nonzero()` 函数结合 `.isnull()` 方法。

```python
import numpy as np

print(np.count_nonzero(ebola.isnull()))
```

```
1214
```

```python
print(np.count_nonzero(ebola['Cases_Guinea'].isnull()))
```

```
29
```

另一种获取缺失数据计数的方法是在Series上使用 `.value_counts()` 方法。这将打印一个值的频率表。如果你使用 `dropna` 参数，你也可以获得缺失值计数。

```python
# 从Cases_Guinea列获取值计数
cnts = ebola.Cases_Guinea.value_counts(dropna=False)
print(cnts)
```

```
NaN 29
86.0 3
495.0 2
112.0 2
390.0 2
..
1199.0 1
1298.0 1
1350.0 1
1472.0 1
49.0 1
Name: Cases_Guinea, Length: 89, dtype: int64
```

结果是排序的，因此你可以对计数向量进行子集化，只查看缺失值。

```python
# 选择Series中索引为NaN值的值
print(cnts.loc[pd.isnull(cnts.index)])
```

```
NaN 29
Name: Cases_Guinea, dtype: int64
```

在Python中，True值等同于整数值1，False值等同于整数值0。我们可以利用这种行为，通过对布尔向量使用 `.sum()` 方法来获取缺失值的数量。

```python
# 检查值是否缺失，并对结果求和
print(ebola.Cases_Guinea.isnull().sum())
```

```
29
```

### 9.3.2 清理缺失数据

我们有许多不同的方法来处理缺失数据。例如，我们可以用另一个值替换缺失数据，使用现有数据填充缺失数据，或者从数据集中删除数据。

#### 9.3.2.1 重新编码或替换

我们可以使用 `.fillna()` 方法将缺失值重新编码为另一个值。例如，假设我们希望将缺失值重新编码为0。当我们使用 `.fillna()` 时，可以将值重新编码为特定值。

```python
# 将缺失值填充为0，并只查看前5列
print(ebola.fillna(0).iloc[:, 0:5])
```

| | Date | Day | Cases_Guinea | Cases_Liberia | Cases_SierraLeone |
|---|---|---|---|---|---|
| 0 | 1/5/2015 | 289 | 2776.0 | 0.0 | 10030.0 |
| 1 | 1/4/2015 | 288 | 2775.0 | 0.0 | 9780.0 |
| 2 | 1/3/2015 | 287 | 2769.0 | 8166.0 | 9722.0 |
| 3 | 1/2/2015 | 286 | 0.0 | 8157.0 | 0.0 |
| 4 | 12/31/2014 | 284 | 2730.0 | 8115.0 | 9633.0 |
| ... | ... | ... | ... | ... | ... |
| 117 | 3/27/2014 | 5 | 103.0 | 8.0 | 6.0 |
| 118 | 3/26/2014 | 4 | 86.0 | 0.0 | 0.0 |
| 119 | 3/25/2014 | 3 | 86.0 | 0.0 | 0.0 |
| 120 | 3/24/2014 | 2 | 86.0 | 0.0 | 0.0 |
| 121 | 3/22/2014 | 0 | 49.0 | 0.0 | 0.0 |

[122 行 x 5 列]

#### 9.3.2.2 前向填充

我们可以使用内置方法进行前向或后向填充。当我们前向填充数据时，最后一个已知值（从上到下）用于下一个缺失值。这样，缺失值被替换为最后已知和记录的值。

```python
print(ebola.fillna(method='ffill').iloc[:, 0:5])
```

| | Date | Day | Cases_Guinea | Cases_Liberia | Cases_SierraLeone |
|---|---|---|---|---|---|
| 0 | 1/5/2015 | 289 | 2776.0 | NaN | 10030.0 |
| 1 | 1/4/2015 | 288 | 2775.0 | NaN | 9780.0 |
| 2 | 1/3/2015 | 287 | 2769.0 | 8166.0 | 9722.0 |
| 3 | 1/2/2015 | 286 | 2769.0 | 8157.0 | 9722.0 |
| 4 | 12/31/2014 | 284 | 2730.0 | 8115.0 | 9633.0 |
| ... | ... | ... | ... | ... | ... |
| 117 | 3/27/2014 | 5 | 103.0 | 8.0 | 6.0 |
| 118 | 3/26/2014 | 4 | 86.0 | 8.0 | 6.0 |
| 119 | 3/25/2014 | 3 | 86.0 | 8.0 | 6.0 |
| 120 | 3/24/2014 | 2 | 86.0 | 8.0 | 6.0 |
| 121 | 3/22/2014 | 0 | 49.0 | 8.0 | 6.0 |

[122 行 x 5 列]

如果一列以缺失值开头，那么该数据将保持缺失，因为没有先前的值可以填充。

#### 9.3.2.3 后向填充

我们也可以让Pandas后向填充数据。当我们后向填充数据时，最新的值（从上到下）用于替换缺失数据。这样，缺失值被替换为最新的值。

```python
print(ebola.fillna(method='bfill').iloc[:, 0:5])
```

| | Date | Day | Cases_Guinea | Cases_Liberia | Cases_SierraLeone |
|---|---|---|---|---|---|
| 0 | 1/5/2015 | 289 | 2776.0 | 8166.0 | 10030.0 |
| 1 | 1/4/2015 | 288 | 2775.0 | 8166.0 | 9780.0 |
| 2 | 1/3/2015 | 287 | 2769.0 | 8166.0 | 9722.0 |
| 3 | 1/2/2015 | 286 | 2730.0 | 8157.0 | 9633.0 |
| 4 | 12/31/2014 | 284 | 2730.0 | 8115.0 | 9633.0 |
| ... | ... | ... | ... | ... | ... |
| 117 | 3/27/2014 | 5 | 103.0 | 8.0 | 6.0 |
| 118 | 3/26/2014 | 4 | 86.0 | NaN | NaN |
| 119 | 3/25/2014 | 3 | 86.0 | NaN | NaN |
| 120 | 3/24/2014 | 2 | 86.0 | NaN | NaN |
| 121 | 3/22/2014 | 0 | 49.0 | NaN | NaN |

[122 行 x 5 列]

如果一列以缺失值结尾，那么它将保持缺失，因为没有新的值可以填充。

#### 9.3.2.4 插值

插值使用现有值来填充缺失值。填充缺失值的方法有很多种，Pandas中的插值是线性填充缺失值。具体来说，它将缺失值视为应该等间距分布。

```python
print(ebola.interpolate().iloc[:, 0:5])
```

| | Date | Day | Cases_Guinea | Cases_Liberia | Cases_SierraLeone |
|---|---|---|---|---|---|
| 0 | 1/5/2015 | 289 | 2776.0 | NaN | 10030.0 |
| 1 | 1/4/2015 | 288 | 2775.0 | NaN | 9780.0 |
| 2 | 1/3/2015 | 287 | 2769.0 | 8166.0 | 9722.0 |
| 3 | 1/2/2015 | 286 | 2749.5 | 8157.0 | 9677.5 |
| 4 | 12/31/2014 | 284 | 2730.0 | 8115.0 | 9633.0 |
| ... | ... | ... | ... | ... | ... |
| 117 | 3/27/2014 | 5 | 103.0 | 8.0 | 6.0 |
| 118 | 3/26/2014 | 4 | 86.0 | 8.0 | 6.0 |
| 119 | 3/25/2014 | 3 | 86.0 | 8.0 | 6.0 |
| 120 | 3/24/2014 | 2 | 86.0 | 8.0 | 6.0 |
| 121 | 3/22/2014 | 0 | 49.0 | 8.0 | 6.0 |

[122 行 x 5 列]

注意它的行为有点像前向填充，但它不是传递最后一个已知值，而是填充值之间的差异。

`.interpolate()` 方法有一个 `method` 参数，可以改变插值方法。¹ 在撰写本文时，可能的值已在表9.1中列出。

**表9.1 在撰写本文时，可传递给 .interpolate() 方法中 method 参数的可能值**

| 技术 | 描述 |
| :--- | :--- |
| linear | 忽略索引，将值视为等间距。这是Multi-Indexes上唯一支持的方法 |
| time | 适用于每日及更高分辨率的数据，根据给定的间隔长度进行插值 |
| index, values | 使用索引的实际数值 |
| pad | 使用现有值填充NaN |
| nearest, zero, slinear, quadratic, cubic, spline, barycentric, polynomial | 传递给 `scipy.interpolate.interp1d`；这些方法使用索引的数值 |
| krogh, piecewise_polynomial, spline, pchip, akima, cubicspline | 对SciPy中类似名称的插值方法的封装 |
| from_derivatives | 指 `scipy.interpolate.BPoly` |

#### 9.3.2.5 删除缺失值

处理缺失数据的最后一种方法是删除具有缺失数据的观测值或变量。根据缺失数据的多少，仅保留完整案例数据可能会让你得到一个无用的数据集。也许缺失数据不是随机的，因此删除缺失值会让你得到一个有偏差的数据集，或者仅保留完整数据可能会让你没有足够的数据来运行分析。

¹ Series.interpolate() 文档：https://pandas.pydata.org/docs/reference/api/pandas.Series.interpolate.html

我们可以使用 `.dropna()` 方法来删除缺失数据，并通过指定该方法的参数来控制删除数据的方式。例如，`how` 参数允许你指定当数据'任意'或'全部'缺失时，是否删除一行（或一列）。`thresh` 参数允许你指定在删除行或列之前，需要有多少个非NaN值。

```python
print(ebola.shape)
```

```
(122, 18)
```

如果我们只保留埃博拉数据集中的完整案例，那么只剩下一行数据。

```python
ebola_dropna = ebola.dropna()
print(ebola_dropna.shape)
```

```
(1, 18)
```

```python
print(ebola_dropna)
```

| | Date | Day | Cases_Guinea | Cases_Liberia | Cases_SierraLeone | Cases_Nigeria | Cases_Senegal | Cases_UnitedStates | Cases_Spain | Cases_Mali | Deaths_Guinea | Deaths_Liberia | Deaths_SierraLeone | Deaths_Nigeria | Deaths_Senegal | Deaths_UnitedStates | Deaths_Spain | Deaths_Mali |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 19 | 11/18/2014 | 241 | 2047.0 | 7082.0 | 6190.0 | 20.0 | 1.0 | 4.0 | 1.0 | 6.0 | 1214.0 | 2963.0 | 1267.0 | 8.0 | 0.0 | 1.0 | 0.0 | 6.0 |

## 9.3.3 缺失数据的计算

假设我们想查看多个地区的病例数。我们可以将多个地区相加，得到一个包含病例数的新列。

```python
ebola["Cases_multiple"] = (
    ebola["Cases_Guinea"]
    + ebola["Cases_Liberia"]
    + ebola["Cases_SierraLeone"]
)
```

让我们查看计算结果的前10行。

```python
ebola_subset = ebola.loc[
    :,
    [
        "Cases_Guinea",
        "Cases_Liberia",
        "Cases_SierraLeone",
        "Cases_multiple",
    ],
]
print(ebola_subset.head(n=10))
```

| | Cases_Guinea | Cases_Liberia | Cases_SierraLeone | Cases_multiple |
|---|---|---|---|---|
| 0 | 2776.0 | NaN | 10030.0 | NaN |
| 1 | 2775.0 | NaN | 9780.0 | NaN |
| 2 | 2769.0 | 8166.0 | 9722.0 | 20657.0 |
| 3 | NaN | 8157.0 | NaN | NaN |
| 4 | 2730.0 | 8115.0 | 9633.0 | 20478.0 |
| 5 | 2706.0 | 8018.0 | 9446.0 | 20170.0 |
| 6 | 2695.0 | NaN | 9409.0 | NaN |
| 7 | 2630.0 | 7977.0 | 9203.0 | 19810.0 |
| 8 | 2597.0 | NaN | 9004.0 | NaN |
| 9 | 2571.0 | 7862.0 | 8939.0 | 19372.0 |

你可以看到，只有当 `Cases_Guinea`、`Cases_Liberia` 和 `Cases_SierraLeone` 都没有缺失值时，才会计算 `Cases_multiple` 的值。包含缺失值的计算通常会返回缺失值，除非所调用的函数或方法在其计算中有忽略缺失值的机制。

可以忽略缺失值的内置方法示例包括 `.mean()` 和 `.sum()`。这些函数通常有一个 `skipna` 参数，通过跳过缺失值来计算值。

```python
# 跳过缺失值默认为True
print(ebola.Cases_Guinea.sum(skipna=True))
```

```
84729.0
```

```python
print(ebola.Cases_Guinea.sum(skipna=False))
```

```
nan
```

## 9.4 Pandas 内置 NA 缺失值

Pandas 1.0 引入了一个内置的 NA 值 (`pd.NA`)。在撰写本文时，此功能仍处于“实验性”阶段。^2 此功能的主要目标是提供一个适用于不同数据类型的缺失值。

^2. Pandas 实验性 NA：https://pandas.pydata.org/docs/user_guide/missing_data.html#experimental-na-scalar-to-denote-missing-values

让我们使用之前科学家数据集，并查看 `.dtypes`。

```python
scientists = pd.DataFrame(
    {
        "Name": ["Rosaline Franklin", "William Gosset"],
        "Occupation": ["Chemist", "Statistician"],
        "Born": ["1920-07-25", "1876-06-13"],
        "Died": ["1958-04-16", "1937-10-16"],
        "Age": [37, 61]
    }
)

print(scientists)
```

```
Name          Occupation       Born        Died  Age
0  Rosaline Franklin         Chemist  1920-07-25  1958-04-16   37
1      William Gosset  Statistician  1876-06-13  1937-10-16   61
```

```python
print(scientists.dtypes)
```

```
Name          object
Occupation    object
Born          object
Died          object
Age            int64
dtype: object
```

```python
scientists.loc[1, "Name"] = pd.NA
scientists.loc[1, "Age"] = pd.NA

print(scientists)
```

```
Name          Occupation       Born        Died   Age
0  Rosaline Franklin         Chemist  1920-07-25  1958-04-16    37
1               <NA>  Statistician  1876-06-13  1937-10-16  <NA>
```

```python
print(scientists.dtypes)
```

```
Name          object
Occupation    object
Born          object
Died          object
Age           object
dtype: object
```

将 `pd.NA` 与本章前面的 `np.NaN` 的 `.dtypes` 进行比较。

```python
scientists = pd.DataFrame(
    {
        "Name": ["Rosaline Franklin", "William Gosset"],
        "Occupation": ["Chemist", "Statistician"],
        "Born": ["1920-07-25", "1876-06-13"],
        "Died": ["1958-04-16", "1937-10-16"],
        "Age": [37, 61]
    }
)

scientists.loc[1, "Name"] = np.NaN
scientists.loc[1, "Age"] = np.NaN

print(scientists.dtypes)
```

```
Name            object
Occupation      object
Born            object
Died            object
Age            float64
dtype: object
```

由于 `pd.NA` 仍处于实验阶段，最好参考其官方文档中的行为说明。

## 结论

没有任何缺失值的数据集是很少见的。了解如何处理缺失值非常重要，因为即使你处理的是完整的数据，缺失值也可能在你自己的数据清洗过程中产生。在本章中，我们探讨了数据分析过程中与数据有效性相关的一些基本方法。通过查看数据并制表缺失值，你可以开始评估数据是否具有足够高的质量以进行决策和推断。

# 10 数据类型

数据类型决定了可以对变量（即列）执行哪些操作，不能执行哪些操作。例如，当数值数据类型相加时，结果将是值的总和；相反，如果字符串（在 Pandas 中它们是 `object` 或 `string` 类型）相加，字符串将被连接在一起。

本章简要概述了你在 Pandas 中可能遇到的各种数据类型，以及从一种数据类型转换为另一种数据类型的方法。

## 学习目标

- 识别数据存储中的列是否存储相同的数据类型
- 识别列中存储的数据类型
- 使用函数更改列的类型
- 修改分类列

## 10.1 数据类型

在本章中，我们将使用 `seaborn` 库中的内置 `tips` 数据集。

```python
import pandas as pd
import seaborn as sns

tips = sns.load_dataset("tips")
```

要获取数据框中每列存储的数据类型列表，我们调用 `dtypes` 属性（第1.2节）。

```python
print(tips.dtypes)
```

```
total_bill    float64
tip           float64
sex           category
smoker        category
day           category
time          category
size            int64
dtype: object
```

表1.1列出了可以存储在 Pandas 列中的各种数据类型。我们的数据集包括 `int64`、`float64` 和 `category` 类型的数据。`int64` 和 `float64` 类型分别表示没有和有小数点的数值。数值数据类型后面的数字表示将为该特定数字存储的信息位数。

`category` 数据类型表示分类变量。它与存储任意 Python 对象（通常是字符串）的通用 `object` 数据类型不同。我们将在本章后面探讨这些差异。由于 `tips` 数据集是一个完全准备和清理过的数据集，存储字符串的变量被保存为 `category`。

## 10.2 转换类型

列中存储的数据类型将决定你可以对该列中的数据执行哪些类型的函数和计算。因此，了解如何在数据类型之间进行转换非常重要。

本节重点介绍如何从一种数据类型转换为另一种数据类型。请记住，你不必在首次获取数据时一次性完成所有数据类型转换。数据分析不是一个线性过程，你可以根据需要随时转换类型。我们在第2.4.2节中看到了一个例子，当时我们将日期值转换为仅仅是年数。

### 10.2.1 转换为字符串对象

在我们的 `tips` 数据中，`sex`、`smoker`、`day` 和 `time` 变量存储为 `category`。通常，当变量不是数字时，使用字符串对象类型更容易处理。然而，使用 `category` 数据类型有性能优势。

一些数据集可能有一个 `id` 列，其中 `id` 存储为数字，但如果你对其执行计算（例如，如果你尝试求平均值），则没有意义。唯一标识符或ID号通常以这种方式编码，你可能需要根据需要将它们转换为字符串对象类型。

要将值转换为字符串，我们在列（即 `Series`）上使用 `.astype()` 方法。^1 `.astype()` 方法接受一个参数 `dtype`，它将是列将采用的新数据类型。在本例中，我们希望将 `sex` 变量转换为字符串对象 `str`。

```python
# 将分类sex列转换为字符串dtype
tips['sex_str'] = tips['sex'].astype(str)
```

^1. Series.astype() 方法文档：https://pandas.pydata.org/pandas-docs/version/0.23/generated/pandas.Series.astype.html

Python 内置了 `str`、`float`、`int`、`complex` 和 `bool` 类型。不过，你也可以指定来自 numpy 库的任何数据类型。现在如果我们查看数据类型，会看到 `sex_str` 的数据类型现在是 `object`。

```python
print(tips.dtypes)
```

```
total_bill    float64
tip           float64
sex           category
smoker        category
day           category
time          category
size          int64
sex_str       object
dtype: object
```

## 10.2.2 转换为数值类型

`.astype()` 方法是一个通用函数，可用于将数据框中的任何列转换为另一种数据类型。
回想一下，数据框中的每一列都是一个 Pandas Series 对象。这就是为什么 `.astype()` 的文档列在 `pandas.Series.astype` 下。这里的示例展示了如何更改数据框列的类型，但如果你处理的是 Series 对象，也可以使用相同的 `.astype()` 方法来转换 Series。
我们可以向 `.astype()` 方法提供任何内置类型或 numpy 类型来转换列的数据类型。例如，如果我们想先将 `total_bill` 列转换为字符串对象，然后再转换回其原始的 `float64`，我们可以分别向 `astype` 传入 `str` 和 `float`。

```python
# 将 total_bill 转换为字符串
tips['total_bill'] = tips['total_bill'].astype(str)
print(tips.dtypes)
```

```
total_bill    object
tip           float64
sex           category
smoker        category
day           category
time          category
size          int64
sex_str       object
dtype: object
```

```python
# 将其转换回浮点数
tips['total_bill'] = tips['total_bill'].astype(float)
print(tips.dtypes)
```

```
total_bill    float64
tip           float64
sex           category
smoker        category
day           category
time          category
size          int64
sex_str       object
dtype: object
```

### 10.2.2.1 `.to_numeric()` 方法

在将变量转换为数值类型（例如 `int`、`float`）时，你也可以使用 Pandas 的 `to_numeric()` 函数，它能更好地处理非数值。
由于数据框中的每一列必须具有相同的数据类型，有时数值列中会包含字符串作为其部分值。例如，一个数值列可能使用字符串 `'missing'` 或 `'null'` 来表示缺失值，而不是使用 Pandas 中的 `NaN` 值。这将使整个列成为字符串对象类型，而不是数值类型。
让我们对 `tips` 数据框进行子集化，并在 `total_bill` 列中放入一个 `'missing'` 值，以说明 `to_numeric()` 函数的工作原理。

> **注意**
> 我们在这里使用 `.copy()` 方法是为了在修改子集数据集时避免出现 `SettingWithCopyWarning` 消息（附录 T）。

```python
# 对 tips 数据进行子集化
tips_sub_miss = tips.head(10).copy()

# 赋值一些 'missing' 值
tips_sub_miss.loc[[1, 3, 5, 7], 'total_bill'] = 'missing'

print(tips_sub_miss)
```

```
  total_bill   tip     sex smoker  day    time  size sex_str
0      16.99  1.01  Female     No  Sun  Dinner     2  Female
1    missing  1.66    Male     No  Sun  Dinner     3    Male
2      21.01  3.50    Male     No  Sun  Dinner     3    Male
3    missing  3.31    Male     No  Sun  Dinner     2    Male
4      24.59  3.61  Female     No  Sun  Dinner     4  Female
5    missing  4.71    Male     No  Sun  Dinner     4    Male
6       8.77  2.00    Male     No  Sun  Dinner     2    Male
7    missing  3.12    Male     No  Sun  Dinner     4    Male
8      15.04  1.96    Male     No  Sun  Dinner     2    Male
9      14.78  3.23    Male     No  Sun  Dinner     2    Male
```

查看数据类型，你会看到 `total_bill` 列现在是一个字符串对象。

```python
print(tips_sub_miss.dtypes)
```

```
total_bill     object
tip           float64
sex           category
smoker        category
day           category
time          category
size            int64
sex_str        object
dtype: object
```

如果我们现在尝试使用 `.astype()` 方法将该列转换回浮点数，将会得到一个错误：Pandas 不知道如何将 `'missing'` 转换为浮点数。

```python
# 这将导致错误
tips_sub_miss['total_bill'].astype(float)
```

```
ValueError: could not convert string to float: 'missing'
```

如果我们使用 pandas 库中的 `to_numeric()` 函数，也会得到类似的错误。

```python
# 这将导致错误
pd.to_numeric(tips_sub_miss['total_bill'])
```

```
ValueError: Unable to parse string "missing" at position 1
```

`to_numeric()` 函数有一个名为 `errors` 的参数，它控制当函数遇到无法转换为数值的值时会发生什么。默认情况下，该值设置为 `'raise'`；也就是说，如果遇到无法转换为数值的值，它将“引发”一个错误。
根据文档：²

- `'raise'`，则无效解析将引发异常
- `'coerce'`，则无效解析将被设置为 `NaN`
- `'ignore'`，则无效解析将返回输入

不按文档顺序来，如果我们向 `errors` 传入 `'ignore'` 值，我们的列将不会发生任何变化。但我们也不会收到错误消息，这可能并不总是我们想要的行为。

```python
tips_sub_miss["total_bill"] = pd.to_numeric(
    tips_sub_miss["total_bill"], errors="ignore"
)

print(tips_sub_miss)
```

| total_bill | tip | sex | smoker | day | time | size | sex_str |
|---|---|---|---|---|---|---|---|
| 0 | 16.99 | 1.01 | Female | No | Sun | Dinner | 2 | Female |
| 1 | missing | 1.66 | Male | No | Sun | Dinner | 3 | Male |
| 2 | 21.01 | 3.50 | Male | No | Sun | Dinner | 3 | Male |
| 3 | missing | 3.31 | Male | No | Sun | Dinner | 2 | Male |
| 4 | 24.59 | 3.61 | Female | No | Sun | Dinner | 4 | Female |
| 5 | missing | 4.71 | Male | No | Sun | Dinner | 4 | Male |
| 6 | 8.77 | 2.00 | Male | No | Sun | Dinner | 2 | Male |
| 7 | missing | 3.12 | Male | No | Sun | Dinner | 4 | Male |
| 8 | 15.04 | 1.96 | Male | No | Sun | Dinner | 2 | Male |
| 9 | 14.78 | 3.23 | Male | No | Sun | Dinner | 2 | Male |

```python
print(tips_sub_miss.dtypes)
```

```
total_bill     object
tip           float64
sex           category
smoker        category
day           category
time          category
size            int64
sex_str        object
dtype: object
```

相反，如果我们传入 `'coerce'` 值，对于 `'missing'` 字符串，我们将得到 `NaN` 值。

```python
tips_sub_miss["total_bill"] = pd.to_numeric(
    tips_sub_miss["total_bill"], errors="coerce"
)
```

```python
print(tips_sub_miss)
```

| total_bill | tip | sex | smoker | day | time | size | sex_str |
|---|---|---|---|---|---|---|---|
| 0 | 16.99 | 1.01 | Female | No | Sun | Dinner | 2 | Female |
| 1 | NaN | 1.66 | Male | No | Sun | Dinner | 3 | Male |
| 2 | 21.01 | 3.50 | Male | No | Sun | Dinner | 3 | Male |
| 3 | NaN | 3.31 | Male | No | Sun | Dinner | 2 | Male |
| 4 | 24.59 | 3.61 | Female | No | Sun | Dinner | 4 | Female |
| 5 | NaN | 4.71 | Male | No | Sun | Dinner | 4 | Male |
| 6 | 8.77 | 2.00 | Male | No | Sun | Dinner | 2 | Male |
| 7 | NaN | 3.12 | Male | No | Sun | Dinner | 4 | Male |
| 8 | 15.04 | 1.96 | Male | No | Sun | Dinner | 2 | Male |
| 9 | 14.78 | 3.23 | Male | No | Sun | Dinner | 2 | Male |

```python
print(tips_sub_miss.dtypes)
```

```
total_bill    float64
tip           float64
sex           category
smoker        category
day           category
time          category
size          int64
sex_str       object
dtype: object
```

当你知道一列必须包含数值，但出于某种原因数据中包含了非数值时，这是一个有用的技巧。

## 10.3 分类数据

并非所有数据值都是数值型的。Pandas 有一个 `category` 数据类型，可以对分类值进行编码。³ 以下是分类数据的一些用例：

- 以这种方式存储数据可以节省内存并提高速度，特别是当数据集包含许多重复的字符串值时
- 当一列值具有顺序时（例如，李克特量表），分类数据可能是合适的
- 一些 Python 库知道如何处理分类数据（例如，在拟合统计模型时）

### 10.3.1 转换为分类类型

要将一列转换为分类类型，我们向 `.astype()` 方法传入 `category`。

```python
# 首先将 sex 列转换为字符串对象
tips['sex'] = tips['sex'].astype('str')
print(tips.info())
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 244 entries, 0 to 243
Data columns (total 8 columns):
 #   Column        Non-Null Count  Dtype  
---  ------        --------------  -----  
 0   total_bill    244 non-null    float64
 1   tip           244 non-null    float64
 2   sex           244 non-null    object 
 3   smoker        244 non-null    category
 4   day           244 non-null    category
 5   time          244 non-null    category
 6   size          244 non-null    int64  
 7   sex_str       244 non-null    object 
dtypes: category(3), float64(2), int64(1), object(2)
memory usage: 10.8+ KB
None
```

³ 分类数据：https://pandas.pydata.org/docs/user_guide/categorical.html

## 第10章 数据类型

```python
# 将sex列转换回分类数据
tips['sex'] = tips['sex'].astype('category')
print(tips.info())
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 244 entries, 0 to 243
Data columns (total 8 columns):
 #   Column        Non-Null Count  Dtype 
---  ------        --------------  ----- 
 0   total_bill    244 non-null    float64
 1   tip           244 non-null    float64
 2   sex           244 non-null    category
 3   smoker        244 non-null    category
 4   day           244 non-null    category
 5   time          244 non-null    category
 6   size          244 non-null    int64 
 7   sex_str       244 non-null    object
dtypes: category(4), float64(2), int64(1), object(1)
memory usage: 9.3+ KB
None
```

你也可以看到字符串存储和分类存储在内存使用上的差异。

## 10.3.2 操作分类数据

API参考文档列出了可以对分类Series执行的操作。⁴ `.cat.` 访问器是一个属性，允许你访问Series中的分类信息。该列表已在表10.1中复现。

表10.1 分类访问器属性和方法

| 属性或方法 | 描述 |
| --- | --- |
| Series.cat.categories | 分类 |
| Series.cat.ordered | 分类是否有序 |
| Series.cat.codes | 返回分类的整数编码 |
| Series.cat.rename_categories() | 重命名分类 |
| Series.cat.reorder_categories() | 重新排序分类 |
| Series.cat.add_categories() | 添加新分类 |
| Series.cat.remove_categories() | 移除分类 |
| Series.cat.remove_unused_categories() | 移除未使用的分类 |
| Series.cat.set_categories() | 设置新分类 |
| Series.cat.as_ordered() | 使分类有序 |
| Series.cat.as_unordered() | 使分类无序 |

> 4. .cat. 访问器：https://pandas.pydata.org/docs/reference/series.html#categorical-accessor

## 结论

本章介绍了如何从一种数据类型转换为另一种数据类型。`dtypes` 决定了可以对一列执行哪些操作以及不能执行哪些操作。虽然本章篇幅相对较短，但在处理数据和使用其他Pandas方法时，类型转换是一项重要的技能。

## 字符串和文本数据

### 引言

世界上大多数数据都可以存储为文本和字符串。即使是最终可能是数值的数据，最初也可能以文本形式出现。能够处理文本数据非常重要。本章不会专门针对Pandas。也就是说，我们将主要探讨如何在不使用Pandas的情况下，在Python中操作字符串。接下来的章节将涵盖更多Pandas材料。然后我们将回到字符串，看看这一切如何与Pandas联系起来。顺便提一下，本章中的一些字符串示例来自《*蒙提·派森与圣杯*》。

## 学习目标

- 回忆如何子集化容器和序列
- 认识到字符串是一种容器对象
- 根据用例修改字符串
- 创建正则表达式模式以匹配字符串
- 将散文文本与代码输出组合成单个句子

### 11.1 字符串

在Python中，字符串就是一系列字符。它们由一对匹配的单引号或双引号创建。下面是两个字符串，`grail`和`a scratch`。这些字符串分别被赋值给变量`word`和`sent`。

```python
word = 'grail'
sent = 'a scratch'
```

到目前为止，在本书中，我们已经看到字符串在列中表示为object数据类型。

#### 11.1.1 子集化和切片字符串

字符串可以被视为字符的容器。你可以像子集化任何其他Python容器（例如列表或Series）一样子集化字符串。

表11.1和表11.2显示了字符串及其关联的索引。这些信息将帮助你理解我们使用索引切片值的示例。

表11.1 字符串"grail"的索引位置

| 索引 | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| 字符串 | g | r | a | i | l |
| 负索引 | -5 | -4 | -3 | -2 | -1 |

表11.2 字符串"a scratch"的索引位置

| 索引 | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| 字符串 | a | | s | c | r | a | t | c | h |
| 负索引 | -9 | -8 | -7 | -6 | -5 | -4 | -3 | -2 | -1 |

#### 11.1.1.1 单个字母

要获取字符串的第一个字母，我们可以使用方括号表示法`[ ]`。这种表示法与我们在第1.3节中查看各种数据切片时使用的方法相同。

```python
print(word[0])
```

```
g
```

```python
print(sent[3])
```

```
c
```

#### 11.1.1.2 切片多个字母

或者，我们可以使用切片表示法（附录L）来获取字符串的范围。

```python
# 获取前3个字符
# 注意索引3实际上是第4个字符
print(word[0:3])
```

```
gra
```

回想一下，在Python中使用切片表示法时，它是左侧包含，右侧排除。换句话说，它将包含指定的第一个索引值，但不包含指定的第二个索引值。例如，表示法`[0:3]`将包含从0到3的字符，但不包含索引3。另一种说法是`[0:3]`将包含从0到2的索引，包括0和2。

#### 11.1.1.3 负数

回想一下，在Python中，传入负索引实际上是从容器的**末尾**开始计数。

```python
# 从"a scratch"获取最后一个字母
print(sent[-1])
```

```
h
```

负索引也指索引位置，因此你也可以使用它来切片值。

```python
# 从"a scratch"获取'a'
print(sent[-9:-8])
```

```
a
```

你可以将非负数与负数结合使用。

```python
# 获取'a'
print(sent[0:-8])
```

```
a
```

注意，当使用负索引作为第二个值时，你实际上无法获取最后一个字母。

```python
# scratch
print(sent[2:-1])
```

```
scratc
```

```python
# scratch
print(sent[-7:-1])
```

```
scratc
```

#### 11.1.2 获取字符串中的最后一个字符

仅获取字符串（或任何容器）中的最后一个元素可以通过负索引`-1`完成。但是，当我们想使用切片表示法并包含最后一个字符时，就会出现问题。例如，如果我们尝试使用切片表示法从`sent`变量中获取单词"scratch"，返回的结果将少一个字母。

由于Python是右侧排除的，我们需要指定一个比最后一个索引大1的索引位置。为此，我们可以获取字符串的`len`（长度），然后将该值传递给切片表示法。

```python
# 注意最后一个索引比len返回的数字小1
s_len = len(sent)
print(s_len)
```

```
9
```

```python
print(sent[2:s_len])
```

```
scratch
```

#### 11.1.2.1 从开头切片或切片到末尾

一个非常常见的任务是从字符串（或容器）的开头切片到某个点。第一个元素始终是0，因此我们总是可以写`word[0:3]`来获取前三个元素，或者`word[-3:len(word)]`来获取最后三个元素。

这个任务的另一个快捷方式是省略`:`左侧或右侧的数据。如果`:`的左侧为空，则切片将从开头开始，到右侧的索引结束（不包括该索引）。如果`:`的右侧为空，则切片将从左侧的索引开始，到字符串的末尾结束。例如，这些切片是等效的：

```python
print(word[0:3])
```

```
gra
```

```python
# 左侧留空
print(word[ :3])
```

```
gra
```

```python
print(sent[2:len(sent)])
```

```
scratch
```

```python
# 右侧留空
print(sent[2: ])
```

```
scratch
```

指定整个字符串的另一种方法是将两个值都留空。

```python
print(sent[:])
```

```
a scratch
```

#### 11.1.2.2 切片增量（步长）

切片的最终表示法允许你按增量切片。为此，你使用第二个冒号`:`来提供第三个数字。第三个数字允许你指定提取值的增量。

例如，你可以通过传入2来每隔一个字符获取字符串。

## 11.2 字符串方法

在处理 Python 数据时，也常用到许多方法。所有字符串方法的列表可在“字符串方法”文档页面找到。¹ 表 11.3 和表 11.4 总结了 Python 中常用的一些字符串方法。

表 11.3 Python 字符串方法

| 方法 | 描述 |
| --- | --- |
| .capitalize() | 将首字母大写 |
| .count() | 计算字符串出现的次数 |
| .startswith() | 如果字符串以指定值开头则为 True |
| .endswith() | 如果字符串以指定值结尾则为 True |
| .find() | 字符串匹配的最小索引，若无匹配则为 -1 |
| .index() | 与 find 相同，但若无匹配则返回 ValueError |
| .isalpha() | 如果所有字符都是字母则为 True |
| .isdecimal() | 如果所有字符都是十进制数字则为 True（另请参阅文档以及 .isdigit()、.isnumeric() 和 .isalnum()） |
| .isalnum() | 如果所有字符都是字母或数字则为 True |
| .lower() | 返回所有字母为小写的字符串副本 |
| .upper() | 返回所有字母为大写的字符串副本 |
| .replace() | 返回将旧值替换为新值的字符串副本 |
| .strip() | 移除开头和结尾的空白字符；另见 lstrip 和 rstrip |
| .split() | 返回按分隔符（分隔符）分割的值列表 |
| .partition() | 类似于 split(maxsplit=1)，但也返回分隔符 |
| .center() | 将字符串居中到给定宽度 |
| .zfill() | 返回左侧用 '0' 填充的字符串副本 |

1. 字符串方法：https://docs.python.org/3/library/stdtypes.html#string-methods

## 第 11 章 字符串和文本数据

## 表 11.4 使用 Python 字符串方法的示例

| 代码 | 结果 |
|---|---|
| "black Knight".capitalize() | 'Black knight' |
| "It's just a flesh wound!".count('u') | 2 |
| "Halt! Who goes there?".startswith('Halt') | True |
| "coconut".endswith('nut') | True |
| "It's just a flesh wound!".find('u') | 7 |
| "It's just a flesh wound!".index('scratch') | ValueError |
| "old woman".isalpha() | False（有一个空格） |
| "37".isdecimal() | True |
| "I'm 37".isalnum() | False（撇号和空格） |
| "Black Knight".lower() | 'black knight' |
| "Black Knight".upper() | 'BLACK KNIGHT' |
| "flesh wound!".replace('flesh wound', 'scratch') | 'scratch!' |
| "  I'm not dead.  ".strip() | "I'm not dead." |
| "NI! NI! NI! NI!".split(sep=' ') | ['NI!', 'NI!', 'NI!', 'NI!'] |
| "3,4".partition(',') | ('3', ',', '4') |
| "nine".center(width=10) | '    nine    ' |
| "9".zfill(width=5) | '00009' |

## 11.3 更多字符串方法

还有一些其他有用的字符串方法，但难以在表格中传达。

### 11.3.1 Join

`.join()` 方法接受一个容器（例如列表）并返回一个新字符串，该字符串组合了列表中的每个元素。例如，假设我们想要组合度、分、秒（DMS）表示法中的坐标。

```python
d1 = '40°'
m1 = "46'"
s1 = '52.837"'
u1 = 'N'

d2 = '73°'
m2 = "58'"
s2 = '26.302"'
u2 = 'W'
```

我们可以使用空格字符串的 `.join()` 方法，用空格 `' '` 连接所有值。

```python
coords = ' '.join([d1, m1, s1, u1, d2, m2, s2, u2])
print(coords)
```

```
40° 46' 52.837" N 73° 58' 26.302" W
```

如果你有一个字符串列表，并希望使用自定义分隔符（例如，用 `\t` 表示制表符，用 `,` 表示逗号）来分隔它们，此方法也很有用。如果我们愿意，现在可以对空格 `" "` 使用 `.split()`，从 `coords` 中获取各个部分。

```python
coords.split(" ")
```

```
['40°', "46'", '52.837"', 'N', '73°', "58'", '26.302"', 'W']
```

### 11.3.2 Splitlines

`.splitlines()` 方法类似于 `.split()` 方法。它通常用于多行字符串，并将返回一个列表，其中列表的每个元素都是多行字符串中的一行。

> **注意**
> 你可以通过在字符串的开头和结尾使用三引号 `'''` 或 `"""` 在 Python 中创建多行字符串。

```python
multi_str = """Guard: What? Ridden on a horse?
King Arthur: Yes!
Guard: You're using coconuts!
King Arthur: What?
Guard: You've got ... coconut[s] and you're bangin' 'em together.
"""

print(multi_str)
```

```
Guard: What? Ridden on a horse?
King Arthur: Yes!
Guard: You're using coconuts!
King Arthur: What?
Guard: You've got ... coconut[s] and you're bangin' 'em together.
```

我们可以使用 `.splitlines()` 将每一行作为列表中的一个单独元素获取。

```python
multi_str_split = multi_str.splitlines()
```

```python
print(multi_str_split)
```

```
[
    "Guard: What? Ridden on a horse?",
    "King Arthur: Yes!",
    "Guard: You're using coconuts!",
    "King Arthur: What?",
    "Guard: You've got ... coconut[s] and you're bangin' 'em together."
]
```

最后，假设我们只想要“守卫”的文本。这是一个两人的对话，所以“守卫”每隔一行说一次话。

```python
guard = multi_str_split[::2]

print(guard)
```

```
[
    "Guard: What? Ridden on a horse?",
    "Guard: You're using coconuts!",
    "Guard: You've got ... coconut[s] and you're bangin' 'em together."
]
```

有几种方法可以只获取“守卫”的行。一种方法是对字符串使用 `.replace()` 方法，并将 `Guard: ` 字符串替换为空字符串 `''`。然后我们可以使用 `.splitlines()` 方法。

```python
guard = multi_str.replace("Guard: ", "").splitlines()[::2]

print(guard)
```

```
[
    "What? Ridden on a horse?",
    "You're using coconuts!",
    "You've got ... coconut[s] and you're bangin' 'em together."
]
```

## 11.4 字符串格式化（F-字符串）

格式化字符串允许你为字符串指定一个通用模板，并将变量插入到模式中。它还可以处理各种方式来可视化表示字符串——例如，在浮点数中显示两位小数，或者将数字显示为百分比而不是小数值。

字符串格式化甚至在你想要将某些内容打印到控制台时也能提供帮助。你可以打印一个提供有关打印值提示的字符串，而不是仅仅打印变量。

本章将只讨论“格式化字面量字符串”，也称为 f-字符串，它在 Python 3.6 中引入。旧的 C 风格格式化和 `.format()` 方法已分别移至附录 W.1 和附录 W.2。

要创建一个 f-字符串，我们将字符串写为 `f""`：

```python
s = f"hello"
print(s)
```

```
hello
```

这告诉字符串它是一个 f-字符串。现在允许我们在字符串中使用 `{ }` 来放入 Python 变量或计算。

```python
num = 7
s = f"I only know {num} digits of pi."
print(s)
```

```
I only know 7 digits of pi.
```

这允许我们使用 Python 变量创建可读的字符串。你可以在 f-字符串中放入不同类型的对象。

```python
const = "e"
value = 2.718
s = f"Some digits of {const}: {value}"
print(s)
```

```
Some digits of e: 2.718
```

```python
lat = "40.7815° N"
lon = "73.9733° W"
s = f"Hayden Planetarium Coordinates: {lat}, {lon}"
print(s)
```

```
Hayden Planetarium Coordinates: 40.7815° N, 73.9733° W
```

变量可以在 f-字符串中重复使用。

```python
word = "scratch"

s = f"""Black Knight: 'Tis but a {word}.
King Arthur: A {word}? Your arm's off!
"""
print(s)
```

```
Black Knight: 'Tis but a scratch.
King Arthur: A scratch? Your arm's off!
```

### 11.4.1 格式化数字

数字也可以被格式化。

```python
p = 3.14159265359
print(f"Some digits of pi: {p}")
```

```
Some digits of pi: 3.14159265359
```

你可以通过使用可选的冒号字符 `:` 来指定如何格式化占位符，并使用格式规范迷你语言² 来更改其在字符串中的输出方式。这是一个格式化数字并使用千位分隔符的示例。

```python
digits = 67890
s = f"In 2005, Lu Chao of China recited {67890:,} digits of pi."
print(s)
```

```
In 2005, Lu Chao of China recited 67,890 digits of pi.
```

格式化迷你语言还支持显示多少位小数。

```python
prop = 7 / 67890
s = f"I remember {prop:.4} or {prop:.4%} of what Lu Chao recited."
print(s)
```

```
I remember 0.0001031 or 0.0103% of what Lu Chao recited.
```

我们还可以使用格式化迷你语言用 0 左填充数字。

```python
id = 42
print(f"My ID number is {id:05d}")
```

```
My ID number is 00042
```

在 `:05d` 中，冒号告诉我们我们将提供一个格式化模式，`0` 是我们将用于填充的字符，`5d` 告诉我们用 5 位数字填充。有时我们可以使用格式化迷你语言，但也可以使用许多内置的字符串方法。

```python
id_zfill = "42".zfill(5)
print(f"My ID number is {id_zfill}")
```

```
My ID number is 00042
```

或者我们可以直接在 f-字符串中放入一个 Python 表达式。

```python
print(f"My ID number is {'42'.zfill(5)}")
```

```
My ID number is 00042
```

2. 字符串格式化迷你语言：https://docs.python.org/3.4/library/string.html#format-string-syntax

通常最好在创建 f-string *之前*完成所有函数调用，这样你只需将变量传入 f-string 即可。这能让代码更易阅读。

## 11.5 正则表达式（RegEx）

当 Python 基础字符串方法无法满足模式搜索需求时，你可以使用正则表达式（regex）来应对复杂问题。功能强大的正则表达式提供了一种（非平凡的）在字符串中查找和匹配模式的方法。其缺点在于，编写完复杂的正则表达式后，仅凭观察很难理解该模式的作用——也就是说，其语法可读性较差。

对于许多数据任务（如匹配电话号码或地址字段验证），几乎可以直接搜索你需要匹配的模式类型，并将他人已编写好的代码粘贴到自己的代码中（别忘了注明模式来源）。

在继续之前，你可能需要访问 regex101.³ 这是一个优秀的正则表达式学习和测试平台，支持在测试字符串上验证模式。它甚至提供 Python 模式，你可以直接将网站上的模式复制粘贴到自己的 Python 代码中。

Python 中的正则表达式使用 `re` 模块。⁴ 该模块还提供了详尽的使用指南⁵，可作为补充资源。

表 11.5 和表 11.6 展示了本节将使用的部分正则表达式语法和特殊字符。

**表 11.5 基本正则表达式语法**

| 语法 | 描述 |
| :--- | :--- |
| . | 匹配任意单个字符 |
| ^ | 从字符串开头匹配 |
| $ | 从字符串末尾匹配 |
| * | 匹配前一个字符零次或多次 |
| + | 匹配前一个字符一次或多次 |
| ? | 匹配前一个字符零次或一次 |
| {m} | 匹配前一个字符 m 次 |
| {m,n} | 匹配前一个字符 m 到 n 次 |
| \ | 转义字符 |
| [ ] | 字符集（例如 [a-z] 匹配所有 a 到 z 的字母） |
| \| | 或运算；A \| B 匹配 A 或 B |
| ( ) | 精确匹配括号内指定的模式 |

3. Regex101 网站：https://regex101.com/
4. `re` 模块文档：https://docs.python.org/3/library/re.html
5. 正则表达式使用指南：https://docs.python.org/3/howto/regex.html#regex-howto

## 第 11 章 字符串与文本数据

**表 11.6 正则表达式特殊字符**

| 序列 | 描述 |
| :--- | :--- |
| \d | 数字 |
| \D | 非数字字符（与 \d 相反） |
| \s | 任意空白字符 |
| \S | 非空白字符（与 \s 相反） |
| \w | 单词字符 |
| \W | 非单词字符（与 \w 相反） |

**表 11.7 re 模块常用正则表达式函数**

| 函数 | 描述 |
| :--- | :--- |
| search() | 查找字符串中首次出现的匹配项 |
| match() | 从字符串开头进行匹配 |
| fullmatch() | 匹配整个字符串 |
| split() | 按模式分割字符串 |
| findall() | 查找字符串中所有非重叠匹配项 |
| finditer() | 类似 findall，但返回 Python 迭代器 |
| sub() | 将匹配的模式替换为提供的字符串 |

使用正则表达式时，我们需要编写包含正则表达式模式的字符串，并提供待匹配的字符串。re 模块中的各种函数可用于处理特定需求。表 11.7 列出了一些常见任务。

### 11.5.1 匹配模式

我们将使用 re 模块编写要在字符串中匹配的正则表达式模式。让我们编写一个匹配 10 位数字（美国电话号码位数）的模式。

```
import re

tele_num = '1234567890'
```

匹配连续 10 位数字有多种方法。我们可以使用 match() 函数查看模式是否匹配字符串。许多 re 函数的输出是一个匹配对象。

```
m = re.match(pattern='\d\d\d\d\d\d\d\d\d\d', string=tele_num)
print(type(m))
```

```
<class 're.Match'>
```

```
print(m)
```

```
<re.Match object; span=(0, 10), match='1234567890'>
```

观察打印的匹配对象可知：如果匹配成功，span 标识了匹配发生的字符串索引位置，match 标识了实际匹配的字符串。

很多时候，当我们将模式与字符串匹配时，只需知道是否匹配成功（True/False）。如果只需要布尔值，可以运行内置的 bool() 函数获取匹配对象的布尔值。

```
print(bool(m))
```

True

其他情况下，正则表达式匹配可能作为 if 语句（附录 X）的一部分，此时无需进行 bool() 类型转换。

```
# 应打印 match
if m:
    print('match')
else:
    print('no match')
```

match

如果需要提取匹配对象的部分值（如索引位置或实际匹配的字符串），可以使用匹配对象的几个方法。

```
# 获取字符串匹配的起始索引
print(m.start())
```

0

```
# 获取字符串匹配的结束索引
print(m.end())
```

10

```
# 获取字符串匹配的起始和结束索引
print(m.span())
```

(0, 10)

```
# 匹配模式的字符串
print(m.group())
```

1234567890

电话号码可能比连续 10 位数字更复杂。以下是另一种常见表示形式。

```
tele_num_spaces = '123 456 7890'
```

假设我们在此示例中使用之前的模式。

```
# 可以简化之前的模式
m = re.match(pattern='\d{10}', string=tele_num_spaces)
print(m)
```

None

可以看到模式未匹配，因为匹配对象返回了 None。如果再次运行 if 语句，将打印 'no match'。

```
if m:
    print('match')
else:
    print('no match')
```

no match

让我们修改模式，假设新字符串包含三位数字、一个空格、三位数字、另一个空格和四位数字。为了兼容原始示例，空格可以匹配零次或一次。新的正则表达式模式如下：

```
# 你可能会看到正则表达式模式作为独立变量
# 因为它可能很长，且
# 会使实际的匹配函数调用难以阅读
p = '\d{3}\s?\d{3}\s?\d{4}'
m = re.match(pattern=p, string=tele_num_spaces)
print(m)
```

<re.Match object; span=(0, 12), match='123 456 7890'>

区号也可能被括号包围，且七位主号码之间用连字符分隔。

```
tele_num_space_paren_dash = '(123) 456-7890'
p = '\(?\d{3}\)?\s?\d{3}\s?-?\d{4}'
m = re.match(pattern=p, string=tele_num_space_paren_dash)
print(m)
```

<re.Match object; span=(0, 14), match='(123) 456-7890'>

最后，号码前可能包含国家代码。

```
cnty_tele_num_space_paren_dash = '+1 (123) 456-7890'
p = '\+?1\s?\(?\d{3}\)?\s?\d{3}\s?-?\d{4}'
m = re.match(pattern=p, string=cnty_tele_num_space_paren_dash)
print(m)
```

<re.Match object; span=(0, 17), match='+1 (123) 456-7890'>

如这些示例所示，尽管功能强大，正则表达式很容易变得难以管理。即使是电话号码这样简单的例子，也可能导致一长串令人望而生畏的符号和数字。即便如此，有时正则表达式仍是完成任务的唯一方法。

### 11.5.2 记住你的正则表达式模式

上一个电话号码正则表达式包含许多复杂组件。很可能编写完成后你就忘记了大部分模式的含义，更不用说日后回顾代码时试图理解其含义了。

让我们看看如何利用 Python 语言的一个特性，以更易维护的方式重写最后一个示例。

在 Python 2 中，相邻的字符串会被连接并合并成单个字符串。

```
"multiple" "strings" "next" "to" "each" "other"
```

```
'multiplestringsnexttoeachother'
```

请注意，后续字符串之间没有添加额外的分隔符、空格或字符，它们只是直接连接在一起。

> **提示**
你也可以使用这个技巧来处理需要跨多行显示的超长 URL。

这也意味着我们可以将长模式字符串拆分成多行。通过将语句包裹在一对圆括号 ( ) 中，我们可以告诉 Python 将所有独立的字符串视为一个值并赋给变量。

```
p = (
    '\+?'
    '1'
    '\s?'
    '\(\?'
    '\d{3}'
    '\)?'
    '\s?'
    '\d{3}'
    '\s?'
    '-?'
    '\d{4}'
)
print(p)
```

```
\+?1\s?\(?\d{3}\)?\s?\d{3}\s?-?\d{4}
```

## 第11章 字符串与文本数据

既然我们的代码可以跨越多行，我们就可以像编写普通Python代码一样，为字符串添加注释。

```python
p = (
    '\+?'    # maybe starts with a +
    '1'      # the number 1
    '\s?'    # maybe there's a whitespace
    '\(?'    # maybe there's an open round parenthesis (
    '\d{3}'  # 3 numbers
    '\)?'    # maybe there's a closing round parenthesis )
    '\s?'    # maybe there's a whitespace
    '\d{3}'  # 3 numbers
    '\s?'    # maybe there's a whitespace
    '-?'     # maybe there's a dash character
    '\d{4}'  # 4 numbers
)
print(p)
```

\+?1\s?\(?\d{3}\)?\s?\d{3}\s?-?\d{4}

这种技术允许你以一种日后能够理解的方式编写正则表达式，并且如果模式匹配不符合预期，也更容易进行调试。

```python
cnty_tele_num_space_paren_dash = '+1 (123) 456-7890'
m = re.match(pattern=p, string=cnty_tele_num_space_paren_dash)
print(m)
```

<re.Match object; span=(0, 17), match='+1 (123) 456-7890'>

### 11.5.3 查找模式

我们可以使用 `findall()` 函数在模式中查找所有匹配项。让我们编写一个匹配数字的模式，并用它来查找字符串中的所有数字。

```python
# python will concatenate 2 strings next to each other
s = (
    "14 Ncuti Gatwa, "
    "13 Jodie Whittaker, war John Hurt, 12 Peter Capaldi, "
    "11 Matt Smith, 10 David Tennant, 9 Christopher Eccleston"
)

print(s)
```

14 Ncuti Gatwa, 13 Jodie Whittaker, war John Hurt, 12 Peter Capaldi, 11 Matt Smith, 10 David Tennant, 9 Christopher Eccleston

```python
# pattern to match 1 or more digits
p = "\d+"

m = re.findall(pattern=p, string=s)
print(m)
```

['14', '13', '12', '11', '10', '9']

### 11.5.4 替换模式

在我们的 `str.replace()` 示例（第11.3.2节）中，我们想要获取守卫的所有台词，因此我们最终对脚本进行了直接的字符串替换。然而，使用正则表达式，我们可以将模式泛化，以便获取守卫或亚瑟王的台词。

```python
multi_str = """Guard: What? Ridden on a horse?
King Arthur: Yes!
Guard: You're using coconuts!
King Arthur: What?
Guard: You've got ... coconut[s] and you're bangin' 'em together.
"""

p = '\w+\s?\w+:\s?'

s = re.sub(pattern=p, string=multi_str, repl='')
print(s)
```

What? Ridden on a horse?
Yes!
You're using coconuts!
What?
You've got ... coconut[s] and you're bangin' 'em together.

现在我们可以通过使用带步长的字符串切片来获取任一方的台词。

```python
guard = s.splitlines()[ ::2]
kinga = s.splitlines()[1::2] # skip the first element

print(guard)
```

[
  "What? Ridden on a horse?",
  "You're using coconuts!",
  "You've got ... coconut[s] and you're bangin' 'em together."
]

```python
print(kinga)
```

[
    "Yes!",
    "What?"
]

不要害怕将正则表达式与更简单的模式匹配和字符串方法混合使用。

### 11.5.5 编译模式

当我们处理数据时，通常许多操作会逐列或逐行进行。Python的 `re` 模块允许你 `compile()` 一个模式，以便它可以被重用。这可以带来性能上的好处，特别是当你的数据集很大时。这里我们将看到如何编译一个模式，并像本节前面的示例一样使用它。

语法几乎相同。我们编写正则表达式模式，但这次不是直接将其保存到变量，而是将字符串传递给 `compile()` 函数并保存该结果。然后我们可以在编译后的模式上使用其他 `re` 函数。此外，由于模式已经编译，你不再需要在方法中指定 `pattern` 参数。

这是 `match()` 示例：

```python
# pattern to match 10 digits
p = re.compile('\d{10}')
s = '1234567890'

# note: calling match on the compiled pattern
# not using the re.match function
m = p.match(s)
print(m)
```

<re.Match object; span=(0, 10), match='1234567890'>

`findall()` 示例：

```python
p = re.compile('\d+')
s = (
    "14 Ncuti Gatwa, "
    "13 Jodie Whittaker, war John Hurt, 12 Peter Capaldi, "
    "11 Matt Smith, 10 David Tennant, 9 Christopher Eccleston"
)

m = p.findall(s)
print(m)
```

['14', '13', '12', '11', '10', '9']

`sub()` 或替换示例：

```python
p = re.compile('\w+\s?\w+:\s?')
s = "Guard: You're using coconuts!"

m = p.sub(string=s, repl='')
print(m)
```

You're using coconuts!

## 11.6 regex 库

`re` 库很受欢迎，因为它随Python安装一起提供。然而，经验丰富的正则表达式编写者可能会发现 `regex` 库具有更全面的功能。它向后兼容 `re` 库，因此 `re` 正则表达式部分（第11.5节）的所有代码仍然可以与 `regex` 库一起使用。该库的文档可以在PyPI页面上找到。⁶

```python
import regex

# a re example using the regex library
p = regex.compile('\d+')
s = (
    "14 Ncuti Gatwa, "
    "13 Jodie Whittaker, war John Hurt, 12 Peter Capaldi, "
    "11 Matt Smith, 10 David Tennant, 9 Christopher Eccleston"
)

m = p.findall(s)
print(m)
```

['14', '13', '12', '11', '10', '9']

更多细节，我将参考 http://www.rexegg.com/ 上的示例和解释：

- www.rexegg.com/regex-python.html
- www.rexegg.com/regex-best-trick.html

## 结论

世界充满了以文本形式存储的数据。理解如何操作文本字符串是数据科学家的一项基本技能。Python有许多内置的字符串方法和库，可以使字符串和文本操作更容易。本章涵盖了一些基本的字符串操作方法，我们可以在处理数据时在此基础上进行构建。

6. regex 文档：https://pypi.python.org/pypi/regex

## 第12章 日期与时间

使用Pandas的一个主要原因是它能够处理时间序列数据。我们在第6章连接数据并看到索引如何自动对齐时，已经观察到了一些这种能力。本章重点介绍处理涉及日期和时间的数据时遇到的更常见任务。

## 学习目标

- 使用 `datetime` 库创建日期对象
- 使用函数将字符串转换为日期
- 使用函数格式化日期
- 执行日期计算
- 使用函数重新采样日期
- 使用函数处理和转换时区

### 12.1 Python的datetime对象

Python有一个内置的 `datetime` 对象，可以在 `datetime` 库中找到。

```python
from datetime import datetime
```

我们可以使用 `datetime` 来获取当前日期和时间。

```python
now = datetime.now()
print(f"Last time this chapter was rendered for print: {now}")
```

Last time this chapter was rendered for print: 2022-09-01 01:55:41.496795

我们也可以手动创建自己的 `datetime`。

```python
t1 = datetime.now()
t2 = datetime(1970, 1, 1)
```

并且我们可以进行 `datetime` 计算。

```python
diff = t1 - t2
print(diff)
```

19236 days, 1:55:41.499914

日期计算的数据类型是 `timedelta`。

```python
print(type(diff))
```

<class 'datetime.timedelta'>

我们可以在Pandas数据框中执行这些类型的操作。

### 12.2 转换为datetime

将对象类型转换为datetime类型是通过 `to_datetime` 函数完成的。让我们加载我们的埃博拉数据集，并将 `Date` 列转换为适当的datetime对象。

```python
import pandas as pd
ebola = pd.read_csv('data/country_timeseries.csv')

# top left corner of the data
print(ebola.iloc[:5, :5])
```

| Date | Day | Cases_Guinea | Cases_Liberia | Cases_SierraLeone |
|---|---|---|---|---|
| 0 | 1/5/2015 | 289 | 2776.0 | NaN | 10030.0 |
| 1 | 1/4/2015 | 288 | 2775.0 | NaN | 9780.0 |
| 2 | 1/3/2015 | 287 | 2769.0 | 8166.0 | 9722.0 |
| 3 | 1/2/2015 | 286 | NaN | 8157.0 | NaN |
| 4 | 12/31/2014 | 284 | 2730.0 | 8115.0 | 9633.0 |

第一个 `Date` 列包含日期信息，但 `.info()` 属性告诉我们它实际上在Pandas中被编码为通用的字符串对象。

```python
print(ebola.info())
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 122 entries, 0 to 121
Data columns (total 18 columns):
 #   Column              Non-Null Count  Dtype  
---  ------              --------------  -----  
 0   Date                122 non-null    object 
 1   Day                 122 non-null    int64  
 2   Cases_Guinea        93 non-null     float64
 3   Cases_Liberia       83 non-null     float64
 4   Cases_SierraLeone   87 non-null     float64
```

## 第12章 日期与时间

我们可以创建一个新列 `date_dt`，将 `Date` 列转换为 `datetime` 类型。

```python
ebola['date_dt'] = pd.to_datetime(ebola['Date'])
```

我们也可以更明确地指定如何将数据转换为 `datetime` 对象。`to_datetime()` 函数有一个名为 `format` 的参数，允许你手动指定希望解析的日期格式。由于我们的日期格式是月/日/年，我们可以传入字符串 `%m/%d/%Y`。

```python
ebola['date_dt'] = pd.to_datetime(ebola['Date'], format='%m/%d/%Y')
```

在这两种情况下，我们最终都会得到一个包含 `datetime` 类型的新列。

```python
print(ebola.info())
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 122 entries, 0 to 121
Data columns (total 21 columns):
 #   Column            Non-Null Count  Dtype  
---  ------            --------------  -----  
 0   Date              122 non-null    object 
 1   Day               122 non-null    int64  
 2   Cases_Guinea      93 non-null     float64
 3   Cases_Liberia     83 non-null     float64
 4   Cases_SierraLeone 87 non-null     float64
 5   Cases_Nigeria     38 non-null     float64
 6   Cases_Senegal     25 non-null     float64
 7   Cases_UnitedStates 18 non-null    float64
 8   Cases_Spain       16 non-null     float64
 9   Cases_Mali        12 non-null     float64
10   Deaths_Guinea     92 non-null     float64
11   Deaths_Liberia    81 non-null     float64
12   Deaths_SierraLeone 87 non-null    float64
13   Deaths_Nigeria    38 non-null     float64
14   Deaths_Senegal    22 non-null     float64
15   Deaths_UnitedStates 18 non-null   float64
16   Deaths_Spain      16 non-null     float64
17   Deaths_Mali       12 non-null     float64
18   date_dt           122 non-null     datetime64[ns]
19   date_dt_a         122 non-null     datetime64[ns]
20   date_dt_al        122 non-null     datetime64[ns]
dtypes: datetime64[ns](3), float64(16), int64(1), object(1)
memory usage: 20.1+ KB
None
```

`to_datetime()` 函数包含方便的内置选项。例如，如果日期格式以日开头（例如，31-03-2014）或以年开头（例如，2014-03-31），你可以分别将 `dayfirst` 或 `yearfirst` 选项设置为 `True`。

对于其他日期格式，你可以使用 Python 的 `strptime` 指定的语法来手动指定它们的表示方式。¹ 此语法在表 12.1 中复制自官方 Python 文档。

### 表 12.1 Python strftime 和 strptime 行为（复制自官方 Python 文档²）

| 指令 | 含义 | 示例 |
| :--- | :--- | :--- |
| %a | 星期几的缩写名称 | Sun, Mon, ..., Sat |
| %A | 星期几的完整名称 | Sunday, Monday, ..., Saturday |
| %w | 星期几的数字表示，其中 0 是星期日 | 0, 1, ..., 6 |
| %d | 月份中的日期，两位数表示 | 01, 02, ..., 31 |
| %b | 月份的缩写名称 | Jan, Feb, ..., Dec |
| %B | 月份的完整名称 | January, February, ..., December |
| %m | 月份，两位数表示 | 01, 02, ..., 12 |
| %y | 年份，两位数表示 | 00, 01, ..., 99 |
| %Y | 年份，四位数表示 | 0001, 0002, ..., 2013, 2014, ..., 9999 |
| %H | 小时（24小时制），两位数表示 | 00, 01, ..., 23 |
| %I | 小时（12小时制），两位数表示 | 01, 02, ..., 12 |
| %p | AM 或 PM | AM, PM |
| %M | 分钟，两位数表示 | 00, 01, ..., 59 |
| %S | 秒，两位数表示 | 00, 01, ..., 59 |
| %f | 微秒，数字表示 | 000000, 000001, ..., 999999 |
| %z | UTC 偏移量，格式为 +HHMM 或 -HHMM | (空), +0000, -0400, +1030 |
| %Z | 时区名称 | (空), UTC, EST, CST |
| %j | 一年中的第几天，三位数表示 | 001, 002, ..., 366 |
| %U | 一年中的周数（星期日为第一天） | 00, 01, ..., 53 |
| %W | 一年中的周数（星期一为第一天） | 00, 01, ..., 53 |
| %c | 日期和时间表示 | Tue Aug 16 21:30:00 1988 |
| %x | 日期表示 | 08/16/88 (None);08/16/1988 |
| %X | 时间表示 | 21:30:00 |
| %% | 字面量 % 字符 | % |
| %G | ISO 8601 年份 | 0001, 0002, ..., 2013, 2014, ..., 9999 |
| %u | ISO 8601 星期几 | 1, 2, ..., 7 |
| %V | ISO 8601 周数 | 01, 02, ..., 53 |

> 1. strftime（字符串格式化时间）和 strptime（字符串解析时间）行为：https://docs.python.org/3/library/datetime.html#strftime-and-strptime-behavior
> 2. strftime（字符串格式化时间）和 strptime（字符串解析时间）行为：https://docs.python.org/3/library/datetime.html#strftime-and-strptime-behavior

## 12.3 加载包含日期的数据

本书中使用的许多数据集都是 CSV 格式，或者来自 seaborn 库。gapminder 数据集是一个例外：它是一个制表符分隔的文件（TSV）。`read_csv()` 函数有很多参数——例如，`parse_dates`、`infer_datetime_format`、`keep_date_col`、`date_parser`、`dayfirst` 和 `cache_dates`。我们可以通过在 `parse_dates` 参数中指定我们想要的列来直接解析 `Date` 列。

```python
ebola = pd.read_csv('data/country_timeseries.csv', parse_dates=["Date"])
print(ebola.info())
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 122 entries, 0 to 121
Data columns (total 18 columns):
 #   Column            Non-Null Count  Dtype         
---  ------            --------------  -----         
 0   Date              122 non-null    datetime64[ns]
 1   Day               122 non-null    int64         
 2   Cases_Guinea      93 non-null     float64       
 3   Cases_Liberia     83 non-null     float64       
 4   Cases_SierraLeone 87 non-null     float64       
 5   Cases_Nigeria     38 non-null     float64       
 6   Cases_Senegal     25 non-null     float64       
 7   Cases_UnitedStates 18 non-null    float64       
 8   Cases_Spain       16 non-null     float64       
 9   Cases_Mali        12 non-null     float64       
10   Deaths_Guinea     92 non-null     float64       
11   Deaths_Liberia    81 non-null     float64       
12   Deaths_SierraLeone 87 non-null    float64       
13   Deaths_Nigeria    38 non-null     float64       
14   Deaths_Senegal    22 non-null     float64       
15   Deaths_UnitedStates 18 non-null   float64       
16   Deaths_Spain      16 non-null     float64       
17   Deaths_Mali       12 non-null     float64       
dtypes: datetime64[ns](1), float64(16), int64(1)
memory usage: 17.3 KB
None
```

这个例子展示了我们如何在加载数据时自动将列转换为日期。

## 12.4 提取日期组成部分

既然我们有了 `datetime` 对象，我们就可以提取日期的各个部分，例如年、月或日。这是一个 `datetime` 对象的示例。

```python
d = pd.to_datetime('2021-12-14')
print(d)
```

```
2021-12-14 00:00:00
```

如果我们传入一个字符串，我们会得到一个 `Timestamp`。

```python
print(type(d))
```

```
<class 'pandas._libs.tslibs.timestamps.Timestamp'>
```

现在我们有了一个合适的 `datetime`，我们可以通过属性访问各种日期组成部分。

```python
print(d.year)
```

```
2021
```

```python
print(d.month)
```

```
12
```

```python
print(d.day)
```

```
14
```

在第4章中，当我们需要解析存储了多个信息的列时，我们整理了数据，并使用了 `.str.` 访问器来使用字符串方法，如 `.split()`。我们可以通过使用 `.dt.` 访问器访问 datetime 方法，在 datetime 对象上做类似的事情。³ 让我们首先重新创建我们的 `date_dt` 列。

```python
ebola['date_dt'] = pd.to_datetime(ebola['Date'])
```

我们知道可以通过使用 `year`、`month` 和 `day` 属性，在列的基础上获取年、月、日等日期组成部分；我们在使用 `.str.` 解析列中的字符串时看到了这是如何工作的。这是我们刚刚创建的 `Date` 和 `date_dt` 列。

```python
print(ebola[['Date', 'date_dt']])
```

```
         Date    date_dt
0  2015-01-05 2015-01-05
1  2015-01-04 2015-01-04
2  2015-01-03 2015-01-03
3  2015-01-02 2015-01-02
4  2014-12-31 2014-12-31
..        ...        ...
117 2014-03-27 2014-03-27
118 2014-03-26 2014-03-26
119 2014-03-25 2014-03-25
120 2014-03-24 2014-03-24
121 2014-03-22 2014-03-22

[122 rows x 2 columns]
```

我们可以基于 `Date` 列创建一个新的 `year` 列。

```python
ebola['year'] = ebola['date_dt'].dt.year
print(ebola[['Date', 'date_dt', 'year']])
```

```
         Date    date_dt  year
0  2015-01-05 2015-01-05  2015
1  2015-01-04 2015-01-04  2015
2  2015-01-03 2015-01-03  2015
3  2015-01-02 2015-01-02  2015
4  2014-12-31 2014-12-31  2014
..        ...        ...   ...
117 2014-03-27 2014-03-27  2014
118 2014-03-26 2014-03-26  2014
119 2014-03-25 2014-03-25  2014
120 2014-03-24 2014-03-24  2014
121 2014-03-22 2014-03-22  2014

[122 rows x 3 columns]
```

> 3. 类似日期时间的属性：https://pandas.pydata.org/docs/reference/series.html#datetimelike-properties

## 第12章 日期与时间

让我们完成日期的解析。

```python
ebola = ebola.assign(
    month=ebola["date_dt"].dt.month,
    day=ebola["date_dt"].dt.day
)
```

```python
print(ebola[['Date', 'date_dt', 'year', 'month', 'day']])
```

| Date | date_dt | year | month | day |
|---|---|---|---|---|
| 0 | 2015-01-05 | 2015-01-05 | 2015 | 1 | 5 |
| 1 | 2015-01-04 | 2015-01-04 | 2015 | 1 | 4 |
| 2 | 2015-01-03 | 2015-01-03 | 2015 | 1 | 3 |
| 3 | 2015-01-02 | 2015-01-02 | 2015 | 1 | 2 |
| 4 | 2014-12-31 | 2014-12-31 | 2014 | 12 | 31 |
| ... | ... | ... | ... | ... | ... |
| 117 | 2014-03-27 | 2014-03-27 | 2014 | 3 | 27 |
| 118 | 2014-03-26 | 2014-03-26 | 2014 | 3 | 26 |
| 119 | 2014-03-25 | 2014-03-25 | 2014 | 3 | 25 |
| 120 | 2014-03-24 | 2014-03-24 | 2014 | 3 | 24 |
| 121 | 2014-03-22 | 2014-03-22 | 2014 | 3 | 22 |

[122 行 x 5 列]

当我们解析出日期时，数据类型并未被保留。

```python
print(ebola.info())
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 122 entries, 0 to 121
Data columns (total 22 columns):
 #   Column            Non-Null Count  Dtype
---  ------            --------------  -----
 0   Date              122 non-null    datetime64[ns]
 1   Day               122 non-null    int64
 2   Cases_Guinea      93 non-null     float64
 3   Cases_Liberia     83 non-null     float64
 4   Cases_SierraLeone 87 non-null     float64
 5   Cases_Nigeria     38 non-null     float64
 6   Cases_Senegal     25 non-null     float64
 7   Cases_UnitedStates 18 non-null    float64
 8   Cases_Spain       16 non-null     float64
 9   Cases_Mali        12 non-null     float64
 10  Deaths_Guinea     92 non-null     float64
 11  Deaths_Liberia    81 non-null     float64
 12  Deaths_SierraLeone 87 non-null    float64
 13  Deaths_Nigeria    38 non-null     float64
 14  Deaths_Senegal    22 non-null     float64
 15  Deaths_UnitedStates 18 non-null   float64
 16  Deaths_Spain      16 non-null     float64
 17  Deaths_Mali       12 non-null     float64
 18  date_dt           122 non-null    datetime64[ns]
 19  year              122 non-null    int64
 20  month             122 non-null    int64
 21  day               122 non-null    int64
dtypes: datetime64[ns](2), float64(16), int64(4)
memory usage: 21.1 KB
None
```

## 12.5 日期计算与时间差

拥有日期对象的好处之一是能够进行日期计算。我们的埃博拉数据集包含一个名为 `Day` 的列，它表示一个国家处于埃博拉疫情爆发的第几天。我们可以使用日期算术来重新创建这一列。以下是数据的左下角部分。

```python
print(ebola.iloc[-5:, :5])
```

| Date | Day | Cases_Guinea | Cases_Liberia | Cases_SierraLeone |
|---|---|---|---|---|
| 2014-03-27 | 5 | 103.0 | 8.0 | 6.0 |
| 2014-03-26 | 4 | 86.0 | NaN | NaN |
| 2014-03-25 | 3 | 86.0 | NaN | NaN |
| 2014-03-24 | 2 | 86.0 | NaN | NaN |
| 2014-03-22 | 0 | 49.0 | NaN | NaN |

疫情爆发的第一天（此数据集中的最早日期）是 2014-03-22。因此，如果我们想计算疫情爆发的天数，可以通过使用该列的 `.min()` 方法，从每个日期中减去这个日期。

```python
print(ebola['date_dt'].min())
```

```
2014-03-22 00:00:00
```

我们可以在计算中使用这个日期。

```python
ebola['outbreak_d'] = ebola['date_dt'] - ebola['date_dt'].min()
```

```python
print(ebola[['Date', 'Day', 'outbreak_d']])
```

| Date | Day | outbreak_d |
|---|---|---|
| 2015-01-05 | 289 | 289 days |
| 2015-01-04 | 288 | 288 days |
| 2015-01-03 | 287 | 287 days |
| 2015-01-02 | 286 | 286 days |
| 2014-12-31 | 284 | 284 days |
| ... | ... | ... |
| 117 | 2014-03-27 | 5 | 5 days |
| 118 | 2014-03-26 | 4 | 4 days |
| 119 | 2014-03-25 | 3 | 3 days |
| 120 | 2014-03-24 | 2 | 2 days |
| 121 | 2014-03-22 | 0 | 0 days |

[122 行 x 3 列]

当我们执行这种日期计算时，实际上会得到一个 `timedelta` 对象。

```python
print(ebola.info())
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 122 entries, 0 to 121
Data columns (total 23 columns):
 #   Column            Non-Null Count  Dtype
---  ------            --------------  -----
 0   Date              122 non-null    datetime64[ns]
 1   Day               122 non-null    int64
 2   Cases_Guinea      93 non-null     float64
 3   Cases_Liberia     83 non-null     float64
 4   Cases_SierraLeone 87 non-null     float64
 5   Cases_Nigeria     38 non-null     float64
 6   Cases_Senegal     25 non-null     float64
 7   Cases_UnitedStates 18 non-null    float64
 8   Cases_Spain       16 non-null     float64
 9   Cases_Mali        12 non-null     float64
 10  Deaths_Guinea     92 non-null     float64
 11  Deaths_Liberia    81 non-null     float64
 12  Deaths_SierraLeone 87 non-null    float64
 13  Deaths_Nigeria    38 non-null     float64
 14  Deaths_Senegal    22 non-null     float64
 15  Deaths_UnitedStates 18 non-null   float64
 16  Deaths_Spain      16 non-null     float64
 17  Deaths_Mali       12 non-null     float64
 18  date_dt           122 non-null    datetime64[ns]
 19  year              122 non-null    int64
 20  month             122 non-null    int64
 21  day               122 non-null    int64
 22  outbreak_d        122 non-null    timedelta64[ns]
dtypes: datetime64[ns](2), float64(16), int64(4), timedelta64[ns](1)
memory usage: 22.0 KB
None
```

当我们使用 `datetime` 对象进行计算时，会得到 `timedelta` 对象作为结果。

## 12.6 日期时间方法

让我们看另一个数据集。这个数据集涉及银行倒闭。

```python
banks = pd.read_csv('data/banklist.csv')
print(banks.head())
```

| Bank Name | City | ST | CERT | Acquiring Institution | Closing Date | Updated Date |
|---|---|---|---|---|---|---|
| Fayette County Bank | Saint Elmo | IL | 1802 | United Fidelity Bank, fsb | 26-May-17 | 26-Jul-17 |
| Guaranty Bank, (d/b/a BestBank in Georgia & Mi... | Milwaukee | WI | 30003 | First-Citizens Bank & Trust Company | 5-May-17 | 26-Jul-17 |
| First NBC Bank | New Orleans | LA | 58302 | Whitney Bank | 28-Apr-17 | 26-Jul-17 |
| Proficio Bank | Cottonwood Heights | UT | 35495 | Cache Valley Bank | 3-Mar-17 | 18-May-17 |
| Seaway Bank and Trust Company | Chicago | IL | 19328 | State Bank of Texas | 27-Jan-17 | 18-May-17 |

同样，我们可以直接解析日期来导入数据。

```python
banks = pd.read_csv(
    "data/banklist.csv", parse_dates=["Closing Date", "Updated Date"]
)

print(banks.info())
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 553 entries, 0 to 552
Data columns (total 7 columns):
 #   Column              Non-Null Count  Dtype
---  ------              --------------  -----
 0   Bank Name           553 non-null    object
 1   City                553 non-null    object
 2   ST                  553 non-null    object
 3   CERT                553 non-null    int64
 4   Acquiring Institution 553 non-null    object
 5   Closing Date        553 non-null    datetime64[ns]
 6   Updated Date        553 non-null    datetime64[ns]
dtypes: datetime64[ns](2), int64(1), object(4)
memory usage: 30.4+ KB
None
```

我们可以通过获取银行倒闭的季度和年份来解析日期。

```python
banks = banks.assign(
    closing_quarter=banks['Closing Date'].dt.quarter,
    closing_year=banks['Closing Date'].dt.year
)

closing_year = banks.groupby(['closing_year']).size()
```

或者，我们可以计算每年每个季度倒闭的银行数量。

```python
closing_year_q = (
    banks
    .groupby(['closing_year', 'closing_quarter'])
    .size()
)
```

然后，我们可以将这些结果绘制成图，如图 12.1 和图 12.2 所示。

```python
import matplotlib.pyplot as plt

fig, ax = plt.subplots()
ax = closing_year.plot()
plt.show()

fig, ax = plt.subplots()
ax = closing_year_q.plot()
plt.show()
```

![](img/6e628ac1c086fd818d183bb19f05be65_300_0.png)

![](img/6e628ac1c086fd818d183bb19f05be65_301_0.png)

## 12.7 获取股票数据

一种常见的包含日期的数据类型是股票价格。幸运的是，Python 可以通过 `pandas-datareader` 库以编程方式获取此类数据。⁴

```python
# 我们可以安装并使用 pandas_datareader
# 从互联网获取数据
import pandas_datareader.data as web

# 在这个例子中，我们获取特斯拉的股票信息
tesla = web.DataReader('TSLA', 'yahoo')

print(tesla)
```

| Date | High | Low | Open | Close |
|---|---|---|---|---|
| 2017-09-05 | 23.699333 | 23.059334 | 23.586666 | 23.306000 |
| 2017-09-06 | 23.398666 | 22.770666 | 23.299999 | 22.968666 |
| 2017-09-07 | 23.498667 | 22.896667 | 23.065332 | 23.374001 |
| 2017-09-08 | 23.318666 | 22.820000 | 23.266001 | 22.893333 |
| 2017-09-11 | 24.247334 | 23.333332 | 23.423332 | 24.246000 |

⁴ pandas-datareader 库：https://pandas-datareader.readthedocs.io/

## 第12章 日期与时间

2022-08-25 302.959991 291.600006 302.359985 296.070007
2022-08-26 302.000000 287.470001 297.429993 288.089996
2022-08-29 287.739990 280.700012 282.829987 284.820007
2022-08-30 288.480011 272.649994 287.869995 277.700012
2022-08-31 281.250000 271.809998 280.619995 275.609985

日期 成交量 调整后收盘价
2017-09-05 57526500.0 23.306000
2017-09-06 61371000.0 22.968666
2017-09-07 63588000.0 23.374001
2017-09-08 48952500.0 22.893333
2017-09-11 115006500.0 24.246000
...
2022-08-25 53230000.0 296.070007
2022-08-26 56905800.0 288.089996
2022-08-29 41864700.0 284.820007
2022-08-30 50541800.0 277.700012
2022-08-31 51788900.0 275.609985

[1257 行 x 6 列]

```
# 股票数据已保存
# 因此我们无需再次依赖互联网
# 相反，我们可以将相同的数据集作为文件加载
tesla = pd.read_csv(
    'data/tesla_stock_yahoo.csv', parse_dates=["Date"]
)

print(tesla)
```

日期 开盘价 最高价 最低价 收盘价
0 2010-06-29 19.000000 25.000000 17.540001 23.889999
1 2010-06-30 25.790001 30.420000 23.299999 23.830000
2 2010-07-01 25.000000 25.920000 20.270000 21.959999
3 2010-07-02 23.000000 23.100000 18.709999 19.200001
4 2010-07-06 20.000000 20.000000 15.830000 16.110001
...
1786 2017-08-02 318.940002 327.119995 311.220001 325.890015
1787 2017-08-03 345.329987 350.000000 343.149994 347.089996
1788 2017-08-04 347.000000 357.269989 343.299988 356.910004
1789 2017-08-07 357.350006 359.480011 352.750000 355.170013
1790 2017-08-08 357.529999 368.579987 357.399994 365.220001

调整后收盘价 成交量
0 23.889999 18766300
1 23.830000 17187100
2 21.959999 8218800
3 19.200001 5139800
4 16.110001 6866900

```
...
...
...
1786  325.890015  13091500
1787  347.089996  13535000
1788  356.910004  9198400
1789  355.170013  6276900
1790  365.220001  7449837

[1791 行 x 7 列]
```

## 12.8 基于日期的数据子集选择

既然我们现在知道如何从一列中提取日期的各个部分（第12.4节），我们就可以将这些方法结合起来，对数据进行子集选择，而无需手动解析各个组成部分。
例如，如果我们只想从股票价格数据集中获取2010年6月的数据，可以使用布尔子集选择。

```
print(
    tesla.loc[
        (tesla.Date.dt.year == 2010) & (tesla.Date.dt.month == 6)
    ]
)
```

日期        开盘价      最高价        最低价       收盘价     调整后收盘价
0  2010-06-29  19.000000  25.00  17.540001  23.889999  23.889999
1  2010-06-30  25.790001  30.42  23.299999  23.830000  23.830000

成交量
0  18766300
1  17187100

### 12.8.1 DatetimeIndex 对象

当处理日期时间数据时，我们经常需要将日期时间对象设置为数据框的索引。到目前为止，我们主要将数据框的行索引保留为行号。我们也看到了一些副作用，因为行索引可能并不总是行号，例如在第6章中我们连接数据框时。
首先，让我们将日期列分配为索引。

```
tesla.index = tesla['Date']
print(tesla.index)
```

```
DatetimeIndex(['2010-06-29', '2010-06-30', '2010-07-01',
               '2010-07-02', '2010-07-06', '2010-07-07',
               '2010-07-08', '2010-07-09', '2010-07-12',
               '2010-07-13',
```

```
...
'2017-07-26', '2017-07-27', '2017-07-28',
'2017-07-31', '2017-08-01', '2017-08-02',
'2017-08-03', '2017-08-04', '2017-08-07',
'2017-08-08'],
dtype='datetime64[ns]', name='Date', length=1791, freq=None)
```

将索引设置为日期对象后，我们现在可以直接使用日期来选择行。例如，我们可以根据年份选择数据。

```
print(tesla['2015'])
```

| 日期 | 开盘价 | 最高价 | 最低价 |
|---|---|---|---|
| 2015-01-02 | 222.869995 | 223.250000 | 213.259995 |
| 2015-01-05 | 214.550003 | 216.500000 | 207.160004 |
| 2015-01-06 | 210.059998 | 214.199997 | 204.210007 |
| 2015-01-07 | 213.350006 | 214.779999 | 209.779999 |
| 2015-01-08 | 212.809998 | 213.800003 | 210.009995 |
| ... | ... | ... | ... |
| 2015-12-24 | 230.559998 | 231.880005 | 228.279999 |
| 2015-12-28 | 231.490005 | 231.979996 | 225.539993 |
| 2015-12-29 | 230.059998 | 237.720001 | 229.550003 |
| 2015-12-30 | 236.600006 | 243.630005 | 235.669998 |
| 2015-12-31 | 238.509995 | 243.449997 | 238.369995 |

| 日期 | 收盘价 | 调整后收盘价 | 成交量 |
|---|---|---|---|
| 2015-01-02 | 219.309998 | 219.309998 | 4764400 |
| 2015-01-05 | 210.089996 | 210.089996 | 5368500 |
| 2015-01-06 | 211.279999 | 211.279999 | 6261900 |
| 2015-01-07 | 210.949997 | 210.949997 | 2968400 |
| 2015-01-08 | 210.619995 | 210.619995 | 3442500 |
| ... | ... | ... | ... |
| 2015-12-24 | 230.570007 | 230.570007 | 708000 |
| 2015-12-28 | 228.949997 | 228.949997 | 1901300 |
| 2015-12-29 | 237.190002 | 237.190002 | 2406300 |
| 2015-12-30 | 238.089996 | 238.089996 | 3697900 |
| 2015-12-31 | 240.009995 | 240.009995 | 2683200 |

[252 行 x 7 列]

```
print(tesla.loc['2015'])
```

或者，我们可以根据年份和月份选择数据。

```
print(tesla['2010-06'])
```

| 日期 | 开盘价 | 最高价 | 最低价 | 收盘价 |
|---|---|---|---|---|
| 2010-06-29 | 19.000000 | 25.00 | 17.540001 | 23.889999 |
| 2010-06-30 | 25.790001 | 30.42 | 23.299999 | 23.830000 |

| 日期 | 调整后收盘价 | 成交量 |
|---|---|---|
| 2010-06-29 | 23.889999 | 18766300 |
| 2010-06-30 | 23.830000 | 17187100 |

```
print(tesla.loc['2010-06'])
```

### 12.8.2 TimedeltaIndex 对象

正如我们将数据框的索引设置为日期时间以创建 DatetimeIndex 一样，我们也可以对时间差做同样的事情来创建 TimedeltaIndex。
让我们创建一个时间差。

```
tesla['ref_date'] = tesla['Date'] - tesla['Date'].min()
```

现在我们可以将时间差分配给索引。

```
tesla.index = tesla['ref_date']
```

```
print(tesla)
```

| 参考日期 | 日期 | 开盘价 | 最高价 | 最低价 | 收盘价 | 调整后收盘价 | 成交量 | 参考日期 |
|---|---|---|---|---|---|---|---|---|
| 0 days | 2010-06-29 | 19.000000 | 25.000000 | 17.540001 | 23.889999 | 23.889999 | 18766300 | 0 days |
| 1 days | 2010-06-30 | 25.790001 | 30.420000 | 23.299999 | 23.830000 | 23.830000 | 17187100 | 1 days |
| 2 days | 2010-07-01 | 25.000000 | 25.920000 | 20.270000 | 21.959999 | 21.959999 | 8218800 | 2 days |
| 3 days | 2010-07-02 | 23.000000 | 23.100000 | 18.709999 | 19.200000 | 19.200000 | 5132800 | 3 days |
| 7 days | 2010-07-06 | 20.000000 | 20.000000 | 15.830000 | 17.460000 | 17.460000 | 6853500 | 7 days |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 2591 days | 2017-08-02 | 318.940002 | 327.119995 | 311.220001 | 314.079987 | 314.079987 | 9757800 | 2591 days |
| 2592 days | 2017-08-03 | 345.329987 | 350.000000 | 343.149994 | 347.690002 | 347.690002 | 10056000 | 2592 days |
| 2593 days | 2017-08-04 | 347.000000 | 357.269989 | 343.299988 | 356.880005 | 356.880005 | 7430400 | 2593 days |
| 2596 days | 2017-08-07 | 357.350006 | 359.480011 | 352.750000 | 355.170013 | 355.170013 | 5139900 | 2596 days |
| 2597 days | 2017-08-08 | 357.529999 | 368.579987 | 357.399994 | 365.220001 | 365.220001 | 6354400 | 2597 days |

266 第12章 日期与时间

3 days 19.200001 19.200001 5139800 3 days
7 days 16.110001 16.110001 6866900 7 days
...
2591 days 325.890015 325.890015 13091500 2591 days
2592 days 347.089996 347.089996 13535000 2592 days
2593 days 356.910004 356.910004 9198400 2593 days
2596 days 355.170013 355.170013 6276900 2596 days
2597 days 365.220001 365.220001 7449837 2597 days

[1791 行 x 8 列]

我们现在可以根据这些时间差来选择数据。

```
print(tesla['0 day': '10 day'])
```

日期 开盘价 最高价 最低价 收盘价
参考日期
0 days 2010-06-29 19.000000 25.000000 17.540001 23.889999
1 days 2010-06-30 25.790001 30.420000 23.299999 23.830000
2 days 2010-07-01 25.000000 25.920000 20.270000 21.959999
3 days 2010-07-02 23.000000 23.100000 18.709999 19.200001
7 days 2010-07-06 20.000000 20.000000 15.830000 16.110001
8 days 2010-07-07 16.400000 16.629999 14.980000 15.800000
9 days 2010-07-08 16.139999 17.520000 15.570000 17.459999
10 days 2010-07-09 17.580000 17.900000 16.549999 17.400000

调整后收盘价 成交量 参考日期
参考日期
0 days 23.889999 18766300 0 days
1 days 23.830000 17187100 1 days
2 days 21.959999 8218800 2 days
3 days 19.200001 5139800 3 days
7 days 16.110001 6866900 7 days
8 days 15.800000 6921700 8 days
9 days 17.459999 7711400 9 days
10 days 17.400000 4050600 10 days

## 12.9 日期范围

并非每个数据集都有固定频率的值。例如，在我们的埃博拉数据集中，日期范围内的每一天都没有观测值。

```
ebola = pd.read_csv(
    'data/country_timeseries.csv', parse_dates=["Date"]
)
```

这里，数据的 `.head()` 中缺少了 2015-01-01。

```
print(ebola.iloc[:, :5])
```

## 12.9 日期范围

| 日期 | 天数 | 几内亚病例数 | 利比里亚病例数 | 塞拉利昂病例数 |
|---|---|---|---|---|
| 2015-01-05 | 289 | 2776.0 | NaN | 10030.0 |
| 2015-01-04 | 288 | 2775.0 | NaN | 9780.0 |
| 2015-01-03 | 287 | 2769.0 | 8166.0 | 9722.0 |
| 2015-01-02 | 286 | NaN | 8157.0 | NaN |
| 2014-12-31 | 284 | 2730.0 | 8115.0 | 9633.0 |
| ... | ... | ... | ... | ... |
| 2014-03-27 | 5 | 103.0 | 8.0 | 6.0 |
| 2014-03-26 | 4 | 86.0 | NaN | NaN |
| 2014-03-25 | 3 | 86.0 | NaN | NaN |
| 2014-03-24 | 2 | 86.0 | NaN | NaN |
| 2014-03-22 | 0 | 49.0 | NaN | NaN |

[122 行 x 5 列]

创建一个日期范围来对数据集进行 `.reindex()` 是常见做法。我们可以使用 `date_range()` 函数。

```python
head_range = pd.date_range(start='2014-12-31', end='2015-01-05')
print(head_range)
```

```
DatetimeIndex(['2014-12-31', '2015-01-01', '2015-01-02',
               '2015-01-03', '2015-01-04', '2015-01-05'],
              dtype='datetime64[ns]', freq='D')
```

在本例中，我们只处理前五行数据。

```python
ebola_5 = ebola.head()
```

如果想将此日期范围设置为索引，我们需要先将日期列设置为索引。

```python
ebola_5.index = ebola_5['Date']
```

接下来，我们可以对数据进行 `.reindex()`。

```python
ebola_5 = ebola_5.reindex(head_range)
print(ebola_5.iloc[:, :5])
```

| 日期 | 天数 | 几内亚病例数 | 利比里亚病例数 | 塞拉利昂病例数 |
|---|---|---|---|---|
| 2014-12-31 | 2014-12-31 | 284.0 | 2730.0 | 8115.0 |
| 2015-01-01 | NaT | NaN | NaN | NaN |
| 2015-01-02 | 2015-01-02 | 286.0 | NaN | 8157.0 |
| 2015-01-03 | 2015-01-03 | 287.0 | 2769.0 | 8166.0 |
| 2015-01-04 | 2015-01-04 | 288.0 | 2775.0 | NaN |
| 2015-01-05 | 2015-01-05 | 289.0 | 2776.0 | NaN |

### 12.9.1 频率

当我们创建 `head_range` 时，打印语句中包含一个名为 `freq` 的参数。在该示例中，`freq` 是 `'D'`，代表“天”。也就是说，我们日期范围中的值是按天递增的。可能的频率值摘自 Pandas 时间序列文档，列于表 12.2 中。⁵

这些值可以在调用 `date_range` 时传递给 `freq` 参数。例如，2022年1月2日是星期日，我们可以创建一个包含该周工作日的范围。

```python
# 2022年1月1日所在周的工作日
print(pd.date_range('2022-01-01', '2022-01-07', freq='B'))
```

```
DatetimeIndex(['2022-01-03', '2022-01-04', '2022-01-05',
               '2022-01-06', '2022-01-07'],
              dtype='datetime64[ns]', freq='B')
```

### 12.9.2 偏移量

偏移量是基础频率的变体。例如，我们可以取刚刚创建的工作日范围，并添加一个偏移量，使得数据不是包含*每个*工作日，而是包含*每隔一个*工作日。

```python
# 2022年1月1日所在周每隔一个工作日
print(pd.date_range('2022-01-01', '2022-01-07', freq='2B'))
```

```
DatetimeIndex(['2022-01-03', '2022-01-05', '2022-01-07'],
              dtype='datetime64[ns]', freq='2B')
```

我们通过在基础频率前放置一个乘数值来创建此偏移量。这种偏移量也可以与其他基础频率组合使用。例如，我们可以指定2022年每个月的第一个星期四。

```python
print(pd.date_range('2022-01-01', '2022-12-31', freq='WOM-1THU'))
```

```
DatetimeIndex(['2022-01-06', '2022-02-03', '2022-03-03',
               '2022-04-07', '2022-05-05', '2022-06-02',
               '2022-07-07', '2022-08-04', '2022-09-01',
               '2022-10-06', '2022-11-03', '2022-12-01'],
              dtype='datetime64[ns]', freq='WOM-1THU')
```

⁵ 频率偏移别名：https://pandas.pydata.org/docs/user_guide/timeseries.html#offset-aliases

## 表 12.2 可能的频率

| 别名 | 描述 |
|---|---|
| B | 工作日频率 |
| C | 自定义工作日频率（实验性） |
| D | 日历日频率 |
| W | 周频率 |
| M | 月末频率 |
| SM | 半月末频率（15日和月末） |
| BM | 工作月末频率 |
| CBM | 自定义工作月末频率 |
| MS | 月初频率 |
| SMS | 半月初频率（1日和15日） |
| BMS | 工作月初频率 |
| CBMS | 自定义工作月初频率 |
| Q | 季末频率 |
| BQ | 工作季末频率 |
| QS | 季初频率 |
| BQS | 工作季初频率 |
| A | 年末频率 |
| BA | 工作年末频率 |
| AS | 年初频率 |
| BAS | 工作年初频率 |
| BH | 工作小时频率 |
| H | 小时频率 |
| T | 分钟频率 |
| S | 秒频率 |
| L | 毫秒频率 |
| U | 微秒频率 |
| N | 纳秒频率 |

我们也可以指定每个月的第三个星期五。

```python
print(pd.date_range('2022-01-01', '2022-12-31', freq='WOM-3FRI'))
```

```
DatetimeIndex(['2022-01-21', '2022-02-18', '2022-03-18',
               '2022-04-15', '2022-05-20', '2022-06-17',
               '2022-07-15', '2022-08-19', '2022-09-16',
               '2022-10-21', '2022-11-18', '2022-12-16'],
              dtype='datetime64[ns]', freq='WOM-3FRI')
```

## 12.10 移动值

你可能出于几个原因想要将日期移动一定的值。例如，你可能需要纠正数据中的某种测量误差。或者，你可能希望标准化数据的起始日期，以便比较趋势。

尽管我们的埃博拉数据不是“整洁”的，但其当前格式的一个好处是它允许我们绘制疫情图。该图如图 12.3 所示。

```python
import matplotlib.pyplot as plt

ebola.index = ebola['Date']

fig, ax = plt.subplots()
ax = ebola.plot(ax=ax)
ax.legend(fontsize=7, loc=2, borderaxespad=0.0)
plt.show()
```

当我们观察疫情爆发时，一个有用的信息是疫情相对于其他国家的传播速度。让我们只看埃博拉数据集中的几列。

![](img/6e628ac1c086fd818d183bb19f05be65_310_0.png)

```python
ebola_sub = ebola[['Day', 'Cases_Guinea', 'Cases_Liberia']]
print(ebola_sub.tail(10))
```

| 日期 | 天数 | 几内亚病例数 | 利比里亚病例数 |
|---|---|---|---|
| 2014-04-04 | 13 | 143.0 | 18.0 |
| 2014-04-01 | 10 | 127.0 | 8.0 |
| 2014-03-31 | 9 | 122.0 | 8.0 |
| 2014-03-29 | 7 | 112.0 | 7.0 |
| 2014-03-28 | 6 | 112.0 | 3.0 |
| 2014-03-27 | 5 | 103.0 | 8.0 |
| 2014-03-26 | 4 | 86.0 | NaN |
| 2014-03-25 | 3 | 86.0 | NaN |
| 2014-03-24 | 2 | 86.0 | NaN |
| 2014-03-22 | 0 | 49.0 | NaN |

你可以看到每个国家的起始日期不同，这使得在疫情稍后爆发时，很难比较各国之间的实际斜率。

在这个例子中，我们希望所有日期都从一个共同的第0天开始。这个过程有几个步骤。

- 由于并非列出了每个日期，我们需要创建一个包含数据集中所有日期的日期范围。
- 我们需要计算数据集中最早日期与每个列中最早的有效（非 NaN）日期之间的差值。
- 然后，我们可以根据这个计算出的值移动每个列。

在开始之前，让我们从埃博拉数据集的一个全新副本开始。我们将 Date 列解析为一个合适的日期对象，并将此日期分配给 `.index`。在这个例子中，我们直接解析日期并将其设置为索引。

```python
ebola = pd.read_csv(
    "data/country_timeseries.csv",
    index_col="Date",
    parse_dates=["Date"],
)

print(ebola.iloc[:, :4])
```

| 日期 | 天数 | 几内亚病例数 | 利比里亚病例数 | 塞拉利昂病例数 |
|---|---|---|---|---|
| 2015-01-05 | 289 | 2776.0 | NaN | 10030.0 |
| 2015-01-04 | 288 | 2775.0 | NaN | 9780.0 |
| 2015-01-03 | 287 | 2769.0 | 8166.0 | 9722.0 |
| 2015-01-02 | 286 | NaN | 8157.0 | NaN |
| 2014-12-31 | 284 | 2730.0 | 8115.0 | 9633.0 |
| ... | ... | ... | ... | ... |
| 2014-03-27 | 5 | 103.0 | 8.0 | 6.0 |
| 2014-03-26 | 4 | 86.0 | NaN | NaN |
| 2014-03-25 | 3 | 86.0 | NaN | NaN |
| 2014-03-24 | 2 | 86.0 | NaN | NaN |
| 2014-03-22 | 0 | 49.0 | NaN | NaN |

[122 行 x 4 列]

首先，我们需要创建日期范围来填充数据中所有缺失的日期。然后，当我们向下移动日期值时，数据将移动的天数将与将要移动的行数相同。

```python
new_idx = pd.date_range(ebola.index.min(), ebola.index.max())
print(new_idx)
```

```
DatetimeIndex(['2014-03-22', '2014-03-23', '2014-03-24',
               '2014-03-25', '2014-03-26', '2014-03-27',
               '2014-03-28', '2014-03-29', '2014-03-30',
               '2014-03-31',
               ...
               '2014-12-27', '2014-12-28', '2014-12-29',
               '2014-12-30', '2014-12-31', '2015-01-01',
               '2015-01-02', '2015-01-03', '2015-01-04',
               '2015-01-05'],
              dtype='datetime64[ns]', length=290, freq='D')
```

查看我们的 `new_idx`，我们看到日期不是我们想要的顺序。为了解决这个问题，我们可以反转索引的顺序。

```python
new_idx = reversed(new_idx)
print(new_idx)
```

```
<reversed object at 0x105aedfc0>
```

现在我们可以正确地对数据进行 `.reindex()`。如果索引在我们的数据集中不存在，这将创建包含 NaN 值的行。

```python
ebola = ebola.reindex(new_idx)
```

如果我们查看结果数据的 `.head()` 和 `.tail()`，我们会看到原本未列出的日期已被添加到数据集中，并附带一行 NaN 缺失值。此外，Date 列填充了 NaT 值，这是 Pandas 内部对缺失时间值的表示（类似于 NaN 用于数值缺失值）。

```python
print(ebola.iloc[:, :4])
```

## 第12章 日期与时间

| 日期 | 天数 | 几内亚病例数 | 利比里亚病例数 | 塞拉利昂病例数 |
|---|---|---|---|---|
| 2015-01-05 | 289.0 | 2776.0 | NaN | 10030.0 |
| 2015-01-04 | 288.0 | 2775.0 | NaN | 9780.0 |
| 2015-01-03 | 287.0 | 2769.0 | 8166.0 | 9722.0 |
| 2015-01-02 | 286.0 | NaN | 8157.0 | NaN |
| 2015-01-01 | NaN | NaN | NaN | NaN |
| ... | ... | ... | ... | ... |
| 2014-03-26 | 4.0 | 86.0 | NaN | NaN |
| 2014-03-25 | 3.0 | 86.0 | NaN | NaN |
| 2014-03-24 | 2.0 | 86.0 | NaN | NaN |
| 2014-03-23 | NaN | NaN | NaN | NaN |
| 2014-03-22 | 0.0 | 49.0 | NaN | NaN |

[290 行 x 4 列]

现在我们已经创建了日期范围并将其分配给索引，下一步是计算数据集中最早日期与每个列中最早有效（非缺失）日期之间的差值。要执行此计算，我们可以使用名为`.last_valid_index()`的Series方法，它返回最后一个非缺失或非空值的标签（索引）。一个类似的方法`.first_valid_index()`返回第一个非缺失或非空值。由于我们希望对所有列执行此计算，可以使用`.apply()`方法。

```python
last_valid = ebola.apply(pd.Series.last_valid_index)
print(last_valid)
```

```
Day 2014-03-22
Cases_Guinea 2014-03-22
Cases_Liberia 2014-03-27
Cases_SierraLeone 2014-03-27
Cases_Nigeria 2014-07-23
...
Deaths_Nigeria 2014-07-23
Deaths_Senegal 2014-09-07
Deaths_UnitedStates 2014-10-01
Deaths_Spain 2014-10-08
Deaths_Mali 2014-10-22
Length: 17, dtype: datetime64[ns]
```

接下来，我们想获取数据集中的最早日期。

```python
earliest_date = ebola.index.min()
print(earliest_date)
```

```
2014-03-22 00:00:00
```

然后，我们从每个`last_valid`日期中减去这个日期。

```python
shift_values = last_valid - earliest_date
print(shift_values)
```

```
Day 0 days
Cases_Guinea 0 days
Cases_Liberia 5 days
Cases_SierraLeone 5 days
Cases_Nigeria 123 days
...
Deaths_Nigeria 123 days
Deaths_Senegal 169 days
Deaths_UnitedStates 193 days
Deaths_Spain 200 days
Deaths_Mali 214 days
Length: 17, dtype: timedelta64[ns]
```

最后，我们可以遍历每一列，使用`.shift()`方法根据`shift_values`中的相应值将列向下移动。请注意，`shift_values`中的值都是正数。如果它们是负数（如果我们颠倒了减法的顺序），此操作会将值向上移动。

```python
ebola_dict = {}

for idx, col in enumerate(ebola):
    d = shift_values[idx].days
    shifted = ebola[col].shift(d)
    ebola_dict[col] = shifted

#print(ebola_dict)
```

由于我们有一个值字典，可以使用Pandas的DataFrame函数将其转换为数据框。

```python
ebola_shift = pd.DataFrame(ebola_dict)
```

现在每列的最后一行都有一个值；也就是说，列已经适当地向下移动了。

```python
print(ebola_shift.tail())
```

```
Day Cases_Guinea Cases_Liberia Cases_SierraLeone
Date
2014-03-26 4.0 86.0 8.0 2.0
2014-03-25 3.0 86.0 NaN NaN
2014-03-24 2.0 86.0 7.0 NaN
2014-03-23 NaN NaN 3.0 2.0
2014-03-22 0.0 49.0 8.0 6.0
```

```
Cases_Nigeria Cases_Senegal Cases_UnitedStates
Date
2014-03-26 1.0 NaN 1.0
2014-03-25 NaN NaN NaN
2014-03-24 NaN NaN NaN
2014-03-23 NaN NaN NaN
2014-03-22 0.0 1.0 1.0
```

```
Cases_Spain Cases_Mali Deaths_Guinea Deaths_Liberia
Date
2014-03-26 1.0 NaN 62.0 4.0
2014-03-25 NaN NaN 60.0 NaN
2014-03-24 NaN NaN 59.0 2.0
2014-03-23 NaN NaN NaN 3.0
2014-03-22 1.0 1.0 29.0 6.0
```

```
Deaths_SierraLeone Deaths_Nigeria Deaths_Senegal
Date
2014-03-26 2.0 1.0 NaN
2014-03-25 NaN NaN NaN
2014-03-24 NaN NaN NaN
2014-03-23 2.0 NaN NaN
2014-03-22 5.0 0.0 0.0
```

```
Deaths_UnitedStates Deaths_Spain Deaths_Mali
Date
2014-03-26 0.0 1.0 NaN
2014-03-25 NaN NaN NaN
2014-03-24 NaN NaN NaN
2014-03-23 NaN NaN NaN
2014-03-22 0.0 1.0 1.0
```

最后，由于索引在每一行中不再有效，我们可以移除它们，然后分配正确的索引，即`Day`。请注意，`Day`不再代表整个疫情爆发的第一天，而是给定国家疫情爆发的第一天。

```python
ebola_shift.index = ebola_shift['Day']
ebola_shift = ebola_shift.drop(['Day'], axis="columns")
```

```python
print(ebola_shift.tail())
```

```
Cases_Guinea Cases_Liberia Cases_SierraLeone Cases_Nigeria
Day
4.0 86.0 8.0 2.0 1.0
3.0 86.0 NaN NaN NaN
2.0 86.0 7.0 NaN NaN
NaN NaN 3.0 2.0 NaN
0.0 49.0 8.0 6.0 0.0
```

```
Cases_Senegal Cases_UnitedStates Cases_Spain Cases_Mali
Day
4.0 NaN 1.0 1.0 NaN
3.0 NaN NaN NaN NaN
2.0 NaN NaN NaN NaN
NaN NaN NaN NaN NaN
0.0 1.0 1.0 1.0 1.0
```

```
Deaths_Guinea Deaths_Liberia Deaths_SierraLeone
Day
4.0 62.0 4.0 2.0
3.0 60.0 NaN NaN
2.0 59.0 2.0 NaN
NaN NaN 3.0 2.0
0.0 29.0 6.0 5.0
```

```
Deaths_Nigeria Deaths_Senegal Deaths_UnitedStates
Day
4.0 1.0 NaN 0.0
3.0 NaN NaN NaN
2.0 NaN NaN NaN
NaN NaN NaN NaN
0.0 0.0 0.0 0.0
```

```
Deaths_Spain Deaths_Mali
Day
4.0 1.0 NaN
3.0 NaN NaN
2.0 NaN NaN
NaN NaN NaN
0.0 1.0 1.0
```

### 12.11 重采样

重采样是将日期时间从一种频率转换为另一种频率。可以发生三种类型的重采样：

-   降采样：从较高频率到较低频率（例如，从每日到每月）
-   升采样：从较低频率到较高频率（例如，从每月到每日）
-   无变化：频率不变（例如，从每月第一个星期四到最后一个星期五）

我们可以传递给`.resample()`的值列在表12.2中。

```python
# 将每日值降采样为月度值
# 由于我们有多个值，需要聚合结果
# 这里我们将使用平均值
down = ebola.resample('M').mean()
print(down.iloc[:, :5])
```

| 日期 | 天数 | 几内亚病例数 | 利比里亚病例数 | 塞拉利昂病例数 |
|---|---|---|---|---|
| 2014-03-31 | 4.500000 | 94.500000 | 6.500000 | 3.333333 |
| 2014-04-30 | 24.333333 | 177.818182 | 24.555556 | 2.200000 |
| 2014-05-31 | 51.888889 | 248.777778 | 12.555556 | 7.333333 |
| 2014-06-30 | 84.636364 | 373.428571 | 35.500000 | 125.571429 |
| 2014-07-31 | 115.700000 | 423.000000 | 212.300000 | 420.500000 |
| ... | ... | ... | ... | ... |
| 2014-09-30 | 177.500000 | 967.888889 | 2815.625000 | 1726.000000 |
| 2014-10-31 | 207.470588 | 1500.444444 | 4758.750000 | 3668.111111 |
| 2014-11-30 | 237.214286 | 1950.500000 | 7039.000000 | 5843.625000 |
| 2014-12-31 | 271.181818 | 2579.625000 | 7902.571429 | 8985.875000 |
| 2015-01-31 | 287.500000 | 2773.333333 | 8161.500000 | 9844.000000 |

| 日期 | 尼日利亚病例数 |
|---|---|
| 2014-03-31 | NaN |
| 2014-04-30 | NaN |
| 2014-05-31 | NaN |
| 2014-06-30 | NaN |
| 2014-07-31 | 1.333333 |
| ... | ... |
| 2014-09-30 | 20.714286 |
| 2014-10-31 | 20.000000 |
| 2014-11-30 | 20.000000 |
| 2014-12-31 | 20.000000 |
| 2015-01-31 | NaN |

[11 行 x 5 列]

```python
# 这里我们将对降采样后的值进行升采样
# 注意缺失日期是如何被填充的，
# 但它们被填充为缺失值
up = down.resample('D').mean()
print(up.iloc[:, :5])
```

| 日期 | 天数 | 几内亚病例数 | 利比里亚病例数 | 塞拉利昂病例数 |
|---|---|---|---|---|
| 2014-03-31 | 4.5 | 94.500000 | 6.5 | 3.333333 |
| 2014-04-01 | NaN | NaN | NaN | NaN |
| 2014-04-02 | NaN | NaN | NaN | NaN |
| 2014-04-03 | NaN | NaN | NaN | NaN |
| 2014-04-04 | NaN | NaN | NaN | NaN |
| ... | ... | ... | ... | ... |
| 2015-01-27 | NaN | NaN | NaN | NaN |
| 2015-01-28 | NaN | NaN | NaN | NaN |
| 2015-01-29 | NaN | NaN | NaN | NaN |
| 2015-01-30 | NaN | NaN | NaN | NaN |
| 2015-01-31 | 287.5 | 2773.333333 | 8161.5 | 9844.000000 |

| 日期 | 尼日利亚病例数 |
|---|---|
| 2014-03-31 | NaN |
| 2014-04-01 | NaN |
| 2014-04-02 | NaN |
| 2014-04-03 | NaN |
| 2014-04-04 | NaN |
| ... | ... |
| 2015-01-27 | NaN |
| 2015-01-28 | NaN |
| 2015-01-29 | NaN |
| 2015-01-30 | NaN |
| 2015-01-31 | NaN |

[307 行 x 5 列]

### 12.12 时区

不要尝试编写自己的时区转换器。正如Tom Scott在“Computerphile”视频中解释的那样，“那样做会让人发疯。”⁶ 在处理不同时区时，你可能有很多事情甚至没有考虑到。例如，并非每个国家都实行夏令时，即使实行夏令时的国家，也不一定在每年的同一天调整时钟。别忘了闰年和**闰秒**！幸运的是，Python有一个专门设计用于处理时区的库⁷，Pandas在处理时区时也封装了这个库。

```python
import pytz
```

该库中有许多可用的时区。

```python
print(len(pytz.all_timezones))
```

```
594
```

以下是美国的时区：

```python
import re
regex = re.compile(r'^US')
selected_files = filter(regex.search, pytz.common_timezones)
print(list(selected_files))
```

## 12.13 使用 Arrow 库处理日期和时间

如果你经常需要处理日期和时间列，我建议你研究一下 Arrow 库。你可以在以下网址找到其文档页面：https://arrow.readthedocs.io/en/latest/ 请不要将这个 Arrow 库与用于语言无关的数据帧格式的 Apache Arrow 项目混淆。

Arrow 是一个需要单独安装的库，但其工作方式与本章展示的方法略有不同。不过，它在处理时区方面确实做得更好。有关 Arrow 相对于 pytz 的优势的更多信息，请参阅 Paul Ganssle 的这篇文章：https://blog.ganssle.io/articles/2018/03/pytz-fastest-footgun.html

## 结论

Pandas 在我们处理日期和时间时提供了一系列便捷的方法和函数，因为这类数据在时间序列数据中使用非常频繁。时间序列数据的一个常见例子是股票价格，其他例子还包括观测数据和模拟数据。这些便捷的 Pandas 函数和方法使你能够轻松地处理日期对象，而无需诉诸字符串操作和解析。

# 第四部分

# 数据建模

- **第 13 章** 线性回归（连续结果变量）
- **第 14 章** 广义线性模型
- **第 15 章** 生存分析
- **第 16 章** 模型诊断
- **第 17 章** 正则化
- **第 18 章** 聚类分析

本书的这一部分遵循 Jared Lander 的《*R for Everyone*》中描述的方法。其基本原理是，既然你已经学会了使用 Pandas 在 Python 中进行数据操作的方法，那么如果你需要使用另一种分析语言的方法，就可以保存清理后的数据集。

本部分涵盖了许多基础建模技术，并作为数据分析和机器学习的入门。其他优秀的参考书籍包括：

- Andreas Müller 和 Sarah Guido 的《*Introduction to Machine Learning with Python*》
- Sebastian Raschka 和 Vahid Mirjalili 的《*Python Machine Learning*》
- Mark Fenner 的《*Machine Learning with Python for Everyone*》
- Andrew Kelleher 和 Adam Kelleher 的《*Machine Learning in Production: Developing and Optimizing Data Science Workflows and Applications*》

到目前为止，本书涵盖的许多技术都适用于弄清楚我们的列中存储了什么信息，特别是我们试图建模或预测的变量。如果我们的数据有一个结果变量，我们可以使用监督建模技术。如果我们感兴趣的变量是连续的，我们会使用线性回归模型（第 13 章）。如果我们的结果变量是二元的，我们会使用逻辑回归模型；如果是计数数据，我们会使用泊松模型（第 14 章）。当我们寻找感兴趣的结果，但同时存在删失数据时，会使用生存模型（第 15 章）。当我们为预测拟合模型时，有时需要找到一种方法来选择“最佳”模型，这时我们就必须比较模型诊断（第 16 章）。如果我们只对预测感兴趣，而不是推断，我们可以采用正则化技术来使我们的模型在数值上更稳定（第 17 章）。

如果我们没有可以用来检验模型的结果变量，我们会使用某种无监督建模技术，例如聚类分析（第 18 章）。

# 线性回归（连续结果变量）

## 13.1 简单线性回归

线性回归的目标是在响应变量（也称为结果变量或因变量）和预测变量（也称为特征、协变量或自变量）之间建立一条直线关系。

让我们再次查看我们的小费数据集。

```python
import pandas as pd
import seaborn as sns

tips = sns.load_dataset('tips')
print(tips)
```

|      | total_bill |   tip | sex    | smoker | day  | time   | size |
|------|------------|-------|--------|--------|------|--------|------|
| 0    | 16.99      | 1.01  | Female | No     | Sun  | Dinner | 2    |
| 1    | 10.34      | 1.66  | Male   | No     | Sun  | Dinner | 3    |
| 2    | 21.01      | 3.50  | Male   | No     | Sun  | Dinner | 3    |
| 3    | 23.68      | 3.31  | Male   | No     | Sun  | Dinner | 2    |
| 4    | 24.59      | 3.61  | Female | No     | Sun  | Dinner | 4    |
| ...  | ...        | ...   | ...    | ...    | ...  | ...    | ...  |
| 239  | 29.03      | 5.92  | Male   | No     | Sat  | Dinner | 3    |
| 240  | 27.18      | 2.00  | Female | Yes    | Sat  | Dinner | 2    |
| 241  | 22.67      | 2.00  | Male   | Yes    | Sat  | Dinner | 2    |
| 242  | 17.82      | 1.75  | Male   | No     | Sat  | Dinner | 2    |
| 243  | 18.78      | 3.00  | Female | No     | Thur | Dinner | 2    |

[244 行 x 7 列]

在我们的简单线性回归中，我们希望看看 total_bill（总账单）如何与 tip（小费）相关联或预测 tip。

## 13.1.1 使用 statsmodels

我们可以使用 statsmodels 库来执行我们的简单线性回归。我们将使用 statsmodels 的公式 API（应用程序编程接口）。这是我们正在使用的一个新库。

```python
import statsmodels.formula.api as smf
```

要执行这个简单的线性回归，我们使用 ols() 函数，它计算普通最小二乘值；这是在线性回归中估计参数的一种方法。回想一下，直线的公式是 $y = mx + b$，其中 y 是我们的响应变量，x 是我们的预测变量，b 是截距，m 是斜率，也就是我们正在估计的参数。

公式表示法有两部分，由波浪号 ~ 分隔。波浪号左边是响应变量，右边是预测变量。

```python
model = smf.ols(formula='tip ~ total_bill', data=tips)
```

一旦我们指定了模型，就可以使用 fit 方法将数据拟合到模型。

```python
results = model.fit()
```

要查看我们的结果，可以在结果上调用 .summary() 方法。

```python
print(results.summary())
```

```
OLS Regression Results
==============================================================================
Dep. Variable:                    tip   R-squared:                       0.457
Model:                            OLS   Adj. R-squared:                  0.454
Method:                 Least Squares   F-statistic:                     203.4
Date:                Thu, 01 Sep 2022   Prob (F-statistic):           6.69e-34
Time:                        01:55:45   Log-Likelihood:                -350.54
No. Observations:                 244   AIC:                             705.1
Df Residuals:                     242   BIC:                             712.1
Df Model:                           1                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept      0.9203      0.160      5.761      0.000       0.606       1.235
total_bill     0.1050      0.007     14.260      0.000       0.091       0.120
==============================================================================
Omnibus:                       20.185   Durbin-Watson:                   2.151
Prob(Omnibus):                  0.000   Jarque-Bera (JB):               37.750
Skew:                           0.443   Prob(JB):                     6.35e-09
Kurtosis:                       4.711   Cond. No.                         53.0
==============================================================================
```

## 13.1.2 使用 scikit-learn

我们也可以使用 sklearn 库来拟合各种机器学习模型。要执行我们刚才进行的相同分析，我们需要从该库中导入 linear_model 模块。

```
from sklearn import linear_model
```

然后我们可以创建线性回归对象。

```
# 创建我们的 LinearRegression 对象
lr = linear_model.LinearRegression()
```

接下来，我们需要指定预测变量 X 和响应变量 y。为此，我们传入要用于模型的列。

> **注意**
> 注意参数是大写字母 X 和小写字母 y。
> 这源于数学符号，其中预测变量 X 是一个值的**矩阵**，而响应变量 y 是一个值的**向量**。

## 第13章 线性回归（连续结果变量）

### 过于简单的例子

如果我们简单地将单个变量传入 X 参数，实际上会得到一个错误。

```
# 注意是大写 X
# 和小写 y
# 这将失败，因为我们的 X 只有 1 个变量
predicted = lr.fit(X=tips['total_bill'], y=tips['tip'])
```

ValueError: Expected 2D array, got 1D array instead:
array=[16.99 10.34 21.01 23.68 24.59 25.29 8.77 26.88 15.04 14.78 10.27 35.26 15.42 18.43 14.83 21.58 10.33 16.29 16.97 20.65 17.92 20.29 15.77 39.42 19.82 17.81 13.37 12.69 21.7 19.65 9.55 18.35 15.06 20.69 17.78 24.06 16.31 16.93 18.69 31.27 16.04 17.46 13.94 9.68 30.4 18.29 22.23 32.4 28.55 18.04 12.54 10.29 34.81 9.94 25.56 19.49 38.01 26.41 11.24 48.27 20.29 13.81 11.02 18.29 17.59 20.08 16.45 3.07 20.23 15.01 12.02 17.07 26.86 25.28 14.73 10.51 17.92 27.2 22.76 17.29 19.44 16.66 10.07 32.68 15.98 34.83 13.03 18.28 24.71 21.16 28.97 22.49 5.75 16.32 22.75 40.17 27.28 12.03 21.01 12.46 11.35 15.38 44.3 22.42 20.92 15.36 20.49 25.21 18.24 14.31 14. 7.25 38.07 23.95 25.71 17.31 29.93 10.65 12.43 24.08 11.69 13.42 14.26 15.95 12.48 29.8 8.52 14.52 11.38 22.82 19.08 20.27 11.17 12.26 18.26 8.51 10.33 14.15 16. 13.16 17.47 34.3 41.19 27.05 16.43 8.35 18.64 11.87 9.78 7.51 14.07 13.13 17.26 24.55 19.77 29.85 48.17 25. 13.39 16.49 21.5 12.66 16.21 13.81 17.51 24.52 20.76 31.71 10.59 10.63 50.81 15.81 7.25 31.85 16.82 32.9 17.89 14.48 9.6 34.63 34.65 23.33 45.35 23.17 40.55 20.69 20.9 30.46 18.15 23.1 15.69 19.81 28.44 15.48 16.58 7.56 10.34 43.11 13. 13.51 18.71 12.74 13. 16.4 20.53 16.47 26.59 38.73 24.27 12.76 30.06 25.89 48.33 13.27 28.17 12.9 28.15 11.59 7.74 30.14 12.16 13.42 8.58 15.98 13.42 16.27 10.09 20.45 13.28 22.12 24.01 15.69 11.61 10.77 15.53 10.07 12.6 32.83 35.83 29.03 27.18 22.67 17.82 18.78].
Reshape your data either using array.reshape(-1, 1) if your data has a single feature or array.reshape(1, -1) if it contains a single sample.

由于 sklearn 是为处理 numpy 数组而构建的，有时你需要进行一些数据操作才能将数据框传递给 sklearn。前面输出中的错误消息本质上告诉我们传递的矩阵形状不正确。我们需要重塑输入。根据我们是拥有单个特征（此处的情况）还是单个样本（即多个观测值），我们将分别指定 reshape(-1, 1) 或 reshape(1, -1)。

直接在列上调用 .reshape() 会引发 DeprecationWarning（Pandas 0.17）、ValueError（Pandas 0.19）或 AttributeError，具体取决于所使用的 Pandas 版本。

```
# 这将失败
predicted = lr.fit(
    X=tips["total_bill"].reshape(-1, 1), y=tips["tip"]
)
```

AttributeError: 'Series' object has no attribute 'reshape'

为了正确重塑数据，我们必须使用 .values 属性（否则你可能会得到另一个错误或警告）。当我们在 Pandas 数据框或序列上调用 .values 时，我们得到数据的 numpy ndarray 表示。

```
# 我们通过将数据放入 sklearn 所需的正确形状来修复数据
predicted = lr.fit(
    X=tips["total_bill"].values.reshape(-1, 1), y=tips["tip"]
)
```

由于 sklearn 处理的是 numpy ndarrays，你可能会看到代码显式地将 numpy 向量传递给 X 或 y 参数：y=tips['tip'].values。
不幸的是，sklearn 没有像 statsmodels 那样提供漂亮的汇总表。这反映了不同的思想流派：统计学与计算机科学，对比预测与机器学习。要在 sklearn 中获取系数，我们在拟合模型上调用 .coef_ 属性。

```
print(predicted.coef_)
```

[0.10502452]

要获取截距，我们调用 .intercept_ 属性。

```
print(predicted.intercept_)
```

0.920269613554674

注意，我们得到了与使用 statsmodels 相同的结果。也就是说，我们数据集中的人们大约支付账单金额 10% 的小费。

## 13.2 多元回归

在简单线性回归中，一个预测变量对单个响应变量进行回归。或者，我们可以使用多元回归在模型中放入多个预测变量。

### 13.2.1 使用 statsmodels

将多元回归模型拟合到数据集与拟合简单线性回归模型非常相似。使用公式接口，我们在右侧添加其他协变量。

```
# 注意末尾的 .fit() 方法链
model = smf.ols(formula="tip ~ total_bill + size", data=tips).fit()
```

```
print(model.summary())
```

288 第13章 线性回归（连续结果变量）

```
OLS Regression Results
==============================================================================
Dep. Variable:                    tip   R-squared:                       0.468
Model:                            OLS   Adj. R-squared:                  0.463
Method:                 Least Squares   F-statistic:                     105.9
Date:                Thu, 01 Sep 2022   Prob (F-statistic):           9.67e-34
Time:                        01:55:46   Log-Likelihood:                -347.99
No. Observations:                 244   AIC:                             702.0
Df Residuals:                    241   BIC:                             712.5
Df Model:                           2                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept      0.6689      0.194      3.455      0.001       0.288       1.050
total_bill     0.0927      0.009     10.172      0.000       0.075       0.111
size           0.1926      0.085      2.258      0.025       0.025       0.361
==============================================================================
Omnibus:                       24.753   Durbin-Watson:                   2.100
Prob(Omnibus):                  0.000   Jarque-Bera (JB):               46.169
Skew:                           0.545   Prob(JB):                     9.43e-11
Kurtosis:                       4.831   Cond. No.                         67.6
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors is
correctly specified.
```

解释与之前完全相同，只是每个参数的解释是“在所有其他变量保持不变的情况下”。也就是说，只要小组规模不变，total_bill 每增加一个单位（美元），小费就增加 0.09（即 9 美分）。

### 13.2.2 使用 scikit-learn

sklearn 中多元回归的语法与该库中简单线性回归的语法非常相似。要向模型添加更多特征，我们传入要使用的列。

```
lr = linear_model.LinearRegression()

# 由于我们正在执行多元回归
# 我们不再需要重塑 X 值
predicted = lr.fit(X=tips[["total_bill", "size"]], y=tips["tip"])

print(predicted.coef_)

[0.09271334 0.19259779]
```

我们可以像之前一样从模型中获取截距。

```python
print(predicted.intercept_)
```

```
0.6689447408125035
```

## 13.3 包含分类变量的模型

到目前为止，我们在模型中只使用了连续预测变量。然而，如果我们查看小费数据集的`.info()`方法，就会发现数据中包含了分类变量（你也可以使用`.dtypes`属性）。

```python
print(tips.info())
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 244 entries, 0 to 243
Data columns (total 7 columns):
 #   Column            Non-Null Count  Dtype      
---  ------            --------------  -----      
 0   total_bill        244 non-null    float64    
 1   tip               244 non-null    float64    
 2   sex               244 non-null    category   
 3   smoker            244 non-null    category   
 4   day               244 non-null    category   
 5   time              244 non-null    category   
 6   size              244 non-null    int64      
dtypes: category(4), float64(2), int64(1)
memory usage: 7.4 KB
None
```

当我们想要对分类变量建模时，必须创建“虚拟变量”。也就是说，类别中的每个唯一值都会成为一个新的二元特征。根据你所在的领域，这也被称为“独热编码”。例如，我们数据中的`sex`可以取两个值之一：女性或男性。

```python
print(tips.sex.unique())
```

```
['Female', 'Male']
Categories (2, object): ['Male', 'Female']
```

### 13.3.1 statsmodels中的分类变量

statsmodels会自动为我们创建虚拟变量。为了避免多重共线性，我们通常会删除其中一个虚拟变量。也就是说，如果有一列指示个体是否为女性，那么我们知道如果这个人不是女性（在我们的数据中），那么这个人一定是男性。在这种情况下，我们可以有效地删除编码为男性的虚拟变量，同时仍然保留相同的信息。

以下是使用我们数据中所有变量的模型。

```python
model = smf.ols(
    formula="tip ~ total_bill + size + sex + smoker + day + time",
    data=tips,
).fit()
```

从摘要中我们可以看到，statsmodels自动创建了虚拟变量，并删除了参考变量以避免多重共线性。

```python
print(model.summary())
```

```
                            OLS Regression Results                            
==============================================================================
Dep. Variable:                    tip   R-squared:                       0.470
Model:                            OLS   Adj. R-squared:                  0.452
Method:                 Least Squares   F-statistic:                     26.06
Date:                Thu, 01 Sep 2022   Prob (F-statistic):           1.20e-28
Time:                        01:55:46   Log-Likelihood:                -347.48
No. Observations:                 244   AIC:                             713.0
Df Residuals:                    235   BIC:                             744.4
Df Model:                          8                                         
Covariance Type:            nonrobust                                         
==============================================================================
                 coef    std err          t      P>|t|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept      0.5908      0.256      2.310      0.022       0.087       1.095
sex[T.Female]  0.0324      0.142      0.229      0.819      -0.247       0.311
smoker[T.No]   0.0864      0.147      0.589      0.556      -0.202       0.375
day[T.Fri]     0.1623      0.393      0.412      0.680      -0.613       0.937
day[T.Sat]     0.0408      0.471      0.087      0.931      -0.886       0.968
day[T.Sun]     0.1368      0.472      0.290      0.772      -0.793       1.066
time[T.Dinner] -0.0681      0.445     -0.153      0.878      -0.944       0.808
total_bill     0.0945      0.010      9.841      0.000       0.076       0.113
size           0.1760      0.090      1.966      0.051      -0.000       0.352
==============================================================================
Omnibus:                       27.860   Durbin-Watson:                   2.096
Prob(Omnibus):                  0.000   Jarque-Bera (JB):               52.555
Skew:                           0.607   Prob(JB):                     3.87e-12
Kurtosis:                       4.923   Cond. No.                         281.
==============================================================================

Notes:
[1] Standard Errors assume that the covariance matrix of the errors
is correctly specified.
```

连续（即数值）参数的解释与之前相同。然而，我们对分类变量的解释必须相对于参考变量（即从分析中删除的虚拟变量）来陈述。例如，`sex[T.Female]`的系数是0.0324。我们相对于参考值男性来解释这个值；也就是说，我们说当服务员的性别从男性“变为”女性时，小费增加了0.0324。对于`day`变量：

```python
print(tips.day.unique())
```

```
['Sun', 'Sat', 'Thur', 'Fri']
Categories (4, object): ['Thur', 'Fri', 'Sat', 'Sun']
```

我们看到`.summary()`中缺少Thur，因此它是用于解释系数的参考变量。

### 13.3.2 scikit-learn中的分类变量

我们必须为sklearn手动创建虚拟变量。幸运的是，Pandas有一个函数`.get_dummies()`可以为我们完成这项工作。这个函数会自动将所有分类变量转换为虚拟变量，因此我们不需要逐个传入单个列。sklearn有一个`OneHotEncoder`函数可以做类似的事情。

#### 13.3.2.1 Pandas中的虚拟变量

Pandas中的`get_dummies()`函数可以为我们创建数据框的虚拟变量编码。

```python
tips_dummy = pd.get_dummies(
    tips[["total_bill", "size", "sex", "smoker", "day", "time"]]
)

print(tips_dummy)
```

| | total_bill | size | sex_Male | sex_Female | smoker_Yes | smoker_No | day_Thur | day_Fri | day_Sat | day_Sun | time_Lunch | time_Dinner |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 16.99 | 2 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 1 |
| 1 | 10.34 | 3 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 1 |
| 2 | 21.01 | 3 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 1 |
| 3 | 23.68 | 2 | 1 | 0 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 1 |
| 4 | 24.59 | 4 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 1 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 239 | 29.03 | 3 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 1 |
| 240 | 27.18 | 2 | 0 | 1 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 1 |
| 241 | 22.67 | 2 | 1 | 0 | 1 | 0 | 0 | 0 | 1 | 0 | 0 | 1 |
| 242 | 17.82 | 2 | 1 | 0 | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 1 |
| 243 | 18.78 | 2 | 0 | 1 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1 |

[244 行 x 12 列]

要删除参考变量，我们可以传入`drop_first=True`。

```python
x_tips_dummy_ref = pd.get_dummies(
    tips[["total_bill", "size", "sex", "smoker", "day", "time"]],
    drop_first=True,
)

print(x_tips_dummy_ref)
```

| | total_bill | size | sex_Female | smoker_No | day_Fri | day_Sat | day_Sun | time_Dinner |
|---|---|---|---|---|---|---|---|---|
| 0 | 16.99 | 2 | 1 | 1 | 0 | 0 | 1 | 1 |
| 1 | 10.34 | 3 | 0 | 1 | 0 | 0 | 1 | 1 |
| 2 | 21.01 | 3 | 0 | 1 | 0 | 0 | 1 | 1 |
| 3 | 23.68 | 2 | 0 | 1 | 0 | 0 | 1 | 1 |
| 4 | 24.59 | 4 | 1 | 1 | 0 | 0 | 1 | 1 |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 239 | 29.03 | 3 | 0 | 1 | 0 | 1 | 0 | 1 |
| 240 | 27.18 | 2 | 1 | 0 | 0 | 1 | 0 | 1 |
| 241 | 22.67 | 2 | 0 | 0 | 0 | 1 | 0 | 1 |
| 242 | 17.82 | 2 | 0 | 1 | 0 | 1 | 0 | 1 |
| 243 | 18.78 | 2 | 1 | 1 | 0 | 0 | 0 | 1 |

[244 行 x 8 列]

我们像之前一样拟合模型。

```python
lr = linear_model.LinearRegression()
predicted = lr.fit(X=x_tips_dummy_ref, y=tips["tip"])
```

我们也以同样的方式获取系数。

```python
print(predicted.intercept_)
```

```
0.5908374259513787
```

```python
print(predicted.coef_)
```

```
[ 0.09448701  0.175992    0.03244094 0.08640832 0.1622592   0.04080082
  0.13677854 -0.0681286 ]
```

#### 13.3.2.2 保留sklearn的索引标签

尝试解释sklearn模型时，一件烦人的事情是系数没有标签。标签被省略是因为numpy ndarray无法存储这种类型的元数据。如果我们希望输出类似于statsmodels的结果，就需要手动存储标签并将系数附加到它们上。

```python
import numpy as np

# 创建并拟合模型
lr = linear_model.LinearRegression()
predicted = lr.fit(X=x_tips_dummy_ref, y=tips["tip"])

# 获取截距和其他系数
values = np.append(predicted.intercept_, predicted.coef_)

# 获取值的名称
names = np.append("intercept", x_tips_dummy_ref.columns)

# 将所有内容放入带标签的数据框中
results = pd.DataFrame({"variable": names, "coef": values})

print(results)
```

| variable | coef |
|---|---|
| intercept | 0.590837 |
| total_bill | 0.094487 |
| size | 0.175992 |
| sex_Female | 0.032441 |
| smoker_No | 0.086408 |
| day_Fri | 0.162259 |
| day_Sat | 0.040801 |
| day_Sun | 0.136779 |
| time_Dinner | -0.068129 |

## 13.4 scikit-learn 中使用 Transformer 管道进行独热编码

Scikit-learn 有其自己的方式，通过“管道”来处理分析数据。我们可以在管道中使用独热编码转换器来处理 scikit-learn 中的数据，而不是在 pandas 中处理，然后再拟合我们的模型。

```python
from sklearn.compose import ColumnTransformer
from sklearn.preprocessing import OneHotEncoder
from sklearn.pipeline import Pipeline
```

我们首先需要指定要处理的列，这里我们只处理分类变量。

```python
categorical_features = ["sex", "smoker", "day", "time"]
categorical_transformer = OneHotEncoder(drop="first")
```

一旦我们确定了要处理的列和处理步骤，我们就可以将这些步骤传递给 `ColumnTransformer()`。由于我们希望在最终模型中保留数值变量，但没有为它们指定处理步骤，因此我们传入 `remainder="passthrough"` 以确保那些未在转换器步骤中指定的变量仍然能进入最终模型。

```python
preprocessor = ColumnTransformer(
    transformers=[
        ("cat", categorical_transformer, categorical_features),
    ],
    remainder="passthrough",  # 保留数值列
)
```

最后，我们可以创建一个包含所有预处理步骤的 `Pipeline()`，然后连接到我们想要的模型。

```python
pipe = Pipeline(
    steps=[
        ("preprocessor", preprocessor),
        ("lr", linear_model.LinearRegression()),
    ]
)
```

最后，我们可以像之前一样拟合我们的模型。

```python
pipe.fit(
    X=tips[["total_bill", "size", "sex", "smoker", "day", "time"]],
    y=tips["tip"],
)
```

```
Pipeline(steps=[('preprocessor',
                ColumnTransformer(remainder='passthrough',
                                  transformers=[('cat',
                                                 OneHotEncoder(drop='first'),
                                                 ['sex', 'smoker', 'day',
                                                  'time'])])),
                ('lr', LinearRegression())])
```

我们无法直接获取 `.intercept_` 和 `coef_`，因为 `Pipeline()` 不是一个 `LinearRegression()` 对象。

```python
print(type(pipe))
```

```
<class 'sklearn.pipeline.Pipeline'>
```

我们需要通过额外的步骤来访问系数。这是因为并非所有模型都会有 `intercept_` 和 `coef_` 值，`Pipeline()` 是一个通用函数，适用于 sklearn 库中的任何模型。

```python
# 将截距和系数合并成一个向量
coefficients = np.append(
    pipe.named_steps["lr"].intercept_, pipe.named_steps["lr"].coef_
)

# 将截距文本与其他特征名称合并
labels = np.append(
    ["intercept"], pipe[:-1].get_feature_names_out()
)

# 创建一个包含所有结果的数据框
coefs = pd.DataFrame({"variable": labels, "coef": coefficients})

print(coefs)
```

| variable | coef |
|---|---|
| intercept | 0.803817 |
| cat__sex_Male | -0.032441 |
| cat__smoker_Yes | -0.086408 |
| cat__day_Sat | -0.121458 |
| cat__day_Sun | -0.025481 |
| cat__day_Thur | -0.162259 |
| cat__time_Lunch | 0.068129 |
| remainder__total_bill | 0.094487 |
| remainder__size | 0.175992 |

请注意，这里的系数与 statsmodels 的值*并非完全*相同，因为参考变量不同。

## 结论

本章介绍了使用 `statsmodels` 和 `sklearn` 库拟合模型的基础知识。在拟合模型时，添加特征和创建虚拟变量的概念被不断使用。到目前为止，我们专注于拟合线性模型，其中**响应变量**是**连续变量**。在后面的章节中，我们将拟合响应变量不是连续变量的模型。

## 14 广义线性模型

并非每个响应变量都是连续的，因此线性回归并非在所有情况下都是正确的模型。一些结果可能包含二元数据（例如，生病与未生病），甚至是计数数据（例如，抛硬币时我会得到多少次正面）。一类称为广义线性模型（GLM）的通用模型可以解释这类数据，同时仍然使用预测变量的线性组合。

### 关于本章

本章相较于第一版在几个方面进行了改进。首先，数据集示例改为使用 seaborn 库中的泰坦尼克号数据集。来自纽约美国社区调查（ACS）的原始代码被替换为新的数据集，以使模型输出在多个库和编程语言之间更具可比性（附录 Z）。

其次，本书第一版没有强调 scikit-learn 库函数中不同的参数选项。这最初有点误导性，因为它给人一种模型在做完全相同事情的印象，而实际上它们具有不同的默认行为。本章现在提供了更多代码和示例，以强调建模库之间的模型差异。原始的 ACS 建模代码仍可在附录 Y 中找到。

### 14.1 逻辑回归（二元结果变量）

当你有一个**二元响应变量**（即两种可能的结果）时，通常使用逻辑回归来建模数据。我们将使用从 seaborn 库导出的泰坦尼克号数据集。

> **关于泰坦尼克号数据集**
> 泰坦尼克号数据集来自 seaborn 库。它直接从库中导出以便读取，因此本章可以重用与附录 Z.2 中示例相同的确切数据集。

以下是用于创建数据集的代码。

```python
import seaborn as sns

titanic = sns.load_dataset("titanic")
titanic.to_csv("data/titanic.csv", index=False)
```

数据加载后，让我们首先只使用本模型将要用到的列来子集化数据框。我们还将删除包含缺失值的行，因为模型通常会忽略不完整的观测值，并且本章不展示如何插补缺失数据。请注意，我们在子集化所需列**之后**才删除缺失值，因此我们没有人为地删除观测值。

```python
titanic_sub = (
    titanic[["survived", "sex", "age", "embarked"]].copy().dropna()
)

print(titanic_sub)
```

```
      survived     sex   age embarked
0            0    male  22.0        S
1            1  female  38.0        C
2            1  female  26.0        S
3            1  female  35.0        S
4            0    male  35.0        S
..         ...     ...   ...      ...
885          0  female  39.0        Q
886          0    male  27.0        S
887          1  female  19.0        S
889          1    male  26.0        C
890          0    male  32.0        Q

[712 rows x 4 columns]
```

在这个数据集中，我们感兴趣的结果是 `survived` 列，即个人在泰坦尼克号沉没期间是否幸存（1）或死亡（0）。其他列 `sex`、`age` 和 `embarked` 将是我们用来预测谁幸存的变量。

```python
# 统计 survived 列中的值
print(titanic_sub["survived"].value_counts())
```

```
0    424
1    288
Name: survived, dtype: int64
```

`embarked` 列描述了个人从哪里登船。`embarked` 有三个值：南安普顿（S）、瑟堡（C）和皇后镇（Q）。

```python
# 统计 embarked 列中的值
print(titanic_sub["embarked"].value_counts())
```

```
S    554
C    130
Q     28
Name: embarked, dtype: int64
```

解释逻辑回归模型的结果不像解释线性回归模型那样直接。在逻辑回归中，与所有广义线性模型一样，存在一个转换（即连接函数），它影响结果的解释方式。

逻辑回归的连接函数通常是 logit 连接函数。

$$logit(p) = log\left(\frac{p}{1-p}\right)$$

其中 $p$ 是事件的概率，$\frac{p}{1-p}$ 是事件的几率。这就是为什么逻辑回归的输出通常被解释为“几率”，我们通过对结果进行指数运算来撤销对数运算。你可以将某事的“几率”理解为结果发生的“可能性倍数”。然而，这种表述**仅应**用作类比，因为它在技术上并不正确。几率的值只能大于零，永远不能为负。然而，“对数几率”（即 logit）可以是负数。

#### 14.1.1 使用 statsmodels

要在 statsmodels 中执行逻辑回归，我们可以使用 `logit()` 函数。该函数的语法与第 13 章中用于线性回归的语法相同。

```python
import statsmodels.formula.api as smf

# 模型公式
form = 'survived ~ sex + age + embarked'

# 拟合逻辑回归模型，注意末尾的 .fit()
py_logistic_smf = smf.logit(formula=form, data=titanic_sub).fit()

print(py_logistic_smf.summary())
```

```
Optimization terminated successfully.
         Current function value: 0.509889
         Iterations 6

Logit Regression Results
==============================================================================
Dep. Variable:               survived   No. Observations:                  712
Model:                          Logit   Df Residuals:                      707
Method:                           MLE   Df Model:                            4
Date:                Thu, 01 Sep 2022   Pseudo R-squ.:                  0.2444
Time:                        01:55:49   Log-Likelihood:                -363.04
```

## 第14章 广义线性模型

收敛状态：True  对数似然值-空模型：-480.45
协方差类型：非稳健  似然比检验p值：1.209e-49

| | 系数 | 标准误 | z值 | P>|z| | [0.025 | 0.975] |
|---|---|---|---|---|---|---|
| 截距 | 2.2046 | 0.322 | 6.851 | 0.000 | 1.574 | 2.835 |
| 性别[T.男性] | -2.4760 | 0.191 | -12.976 | 0.000 | -2.850 | -2.102 |
| 登船地点[T.Q] | -1.8156 | 0.535 | -3.393 | 0.001 | -2.864 | -0.767 |
| 登船地点[T.S] | -1.0069 | 0.237 | -4.251 | 0.000 | -1.471 | -0.543 |
| 年龄 | -0.0081 | 0.007 | -1.233 | 0.217 | -0.021 | 0.005 |

然后我们可以得到模型的系数，并将其指数化以计算每个变量的优势比。

```python
import numpy as np

# 将系数放入数据框
res_sm = pd.DataFrame(py_logistic_smf.params, columns=["coefs_sm"])

# 计算优势比
res_sm["odds_sm"] = np.exp(res_sm["coefs_sm"])

# 四舍五入小数
print(res_sm.round(3))
```

| | coefs_sm | odds_sm |
|---|---|---|
| 截距 | 2.205 | 9.066 |
| 性别[T.男性] | -2.476 | 0.084 |
| 登船地点[T.Q] | -1.816 | 0.163 |
| 登船地点[T.S] | -1.007 | 0.365 |
| 年龄 | -0.008 | 0.992 |

对这些数字的一个解释示例是：年龄每增加一个单位，存活的优势比就降低到0.992倍。由于该值接近1，似乎年龄在生存中并不是一个太大的因素。你也可以通过查看摘要表中该变量的p值（在P>|z|列下）来确认这一说法。

对分类变量也可以进行类似的解释。回想一下，分类变量总是相对于参考变量进行解释的。

在这个数据集中，性别有两个可能的值：男性和女性，但只给出了男性的系数。这意味着该值被解释为“男性与女性相比”，其中女性是参考变量。男性变量的优势比解释为：与女性相比，男性的存活可能性是女性的0.084倍（男性在这场悲剧中未能存活的可能性很高）。

### 14.1.2 使用sklearn

使用sklearn时，需要记住要手动创建虚拟变量。

```python
titanic_dummy = pd.get_dummies(
    titanic_sub[["survived", "sex", "age", "embarked"]],
    drop_first=True
)

# 注意我们的结果变量是第一列（索引0）
print(titanic_dummy)
```

survived  age  sex_male  embarked_Q  embarked_S
0  0  22.0  1  0  1
1  1  38.0  0  0  0
2  1  26.0  0  0  1
3  1  35.0  0  0  1
4  0  35.0  1  0  1
..  ...  ...  ...  ...  ...
885  0  39.0  0  1  0
886  0  27.0  1  0  1
887  1  19.0  0  0  1
889  1  26.0  1  0  0
890  0  32.0  1  1  0

[712行 x 5列]

然后我们可以使用linear_model模块中的LogisticRegression()函数来创建逻辑回归输出，以拟合我们的模型。

```python
from sklearn import linear_model

# 这是拟合模型的唯一部分
py_logistic_sklearn1 = (
    linear_model.LogisticRegression().fit(
        X=titanic_dummy.iloc[:, 1:],  # 除第一列外的所有列
        y=titanic_dummy.iloc[:, 0]    # 仅第一列
    )
)
```

> **警告**
> 请阅读第14.1.3节，该节强调了阅读文档并了解默认scikit-learn LogisticRegression()值的影响。

下面的代码将把scikit-learn逻辑回归拟合模型处理成单个数据框，以便我们更好地比较结果。

```python
# 获取虚拟变量列的名称
dummy_names = titanic_dummy.columns.to_list()

# 将截距和系数放入数据框
skl_res1 = pd.DataFrame(
    py_logistic_sklearn1.intercept_,
    index=["Intercept"],
    columns=["coef_sk1"],
)
sk1_res2 = pd.DataFrame(
    py_logistic_sklearn1.coef_.T,
    index=dummy_names[1:],
    columns=["coef_sk1"],
)

# 将结果放入单个数据框以显示结果
res_sklearn_pd_1 = pd.concat([sk1_res1, sk1_res2])

# 计算优势比
res_sklearn_pd_1["odds_sk1"] = np.exp(res_sklearn_pd_1["coef_sk1"])

print(res_sklearn_pd_1.round(3))
```

| | coef_sk1 | odds_sk1 |
|---|---|---|
| 截距 | 2.024 | 7.571 |
| 年龄 | -0.008 | 0.992 |
| 性别_男性 | -2.372 | 0.093 |
| 登船地点_Q | -1.369 | 0.254 |
| 登船地点_S | -0.887 | 0.412 |

你会注意到这里的系数值与我们刚刚从statsmodels部分计算出的不同。这些差异不仅仅是简单的舍入误差！

### 14.1.3 注意scikit-learn的默认值

sklearn结果与statsmodels结果不同的主要原因是两个包来源的领域差异。Scikit-learn更多地来自机器学习领域，专注于**预测**，因此模型默认值是为了数值稳定性而设置的，而不是为了推断。然而，statsmodels函数的实现方式更符合统计学的传统。

LogisticRegression()函数有一个惩罚参数，默认为'l2'，它会添加一个L2惩罚项（关于惩罚项的更多内容在第17章）。如果我们希望LogisticRegression()的行为更符合统计学的传统，我们需要设置`penalty="none"`。

```python
# 拟合另一个无惩罚的逻辑回归
py_logistic_sklearn2 = linear_model.LogisticRegression(
    penalty="none"  # 这个参数很重要！
).fit(
    X=titanic_dummy.iloc[:, 1:],  # 除第一列外的所有列
    y=titanic_dummy.iloc[:, 0]    # 仅第一列
)

# 其余代码与之前相同，只是变量名不同
sk2_res1 = pd.DataFrame(
    py_logistic_sklearn2.intercept_,
    index=["Intercept"],
    columns=["coef_sk2"],
)
sk2_res2 = pd.DataFrame(
    py_logistic_sklearn2.coef_.T,
    index=dummy_names[1:],
    columns=["coef_sk2"],
)

res_sklearn_pd_2 = pd.concat([sk2_res1, sk2_res2])
res_sklearn_pd_2["odds_sk2"] = np.exp(res_sklearn_pd_2["coef_sk2"])
```

> **注意**
> 一般来说，始终检查你所使用函数的文档，并确保你知道所有参数的作用。

首先，让我们看看原始的statsmodels结果

```python
sm_results = res_sm.round(3)

# 对值进行排序以便于比较
sm_results = sm_results.sort_index()

print(sm_results)
```

| | coefs_sm | odds_sm |
|---|---|---|
| 截距 | 2.205 | 9.066 |
| 年龄 | -0.008 | 0.992 |
| 登船地点[T.Q] | -1.816 | 0.163 |
| 登船地点[T.S] | -1.007 | 0.365 |
| 性别[T.男性] | -2.476 | 0.084 |

现在，让我们将它们与两个sklearn结果进行比较

```python
# 连接两个模型的结果
sk_results = pd.concat(
    [res_sklearn_pd_1.round(3), res_sklearn_pd_2.round(3)],
    axis="columns",
)

# 对列和行进行排序以便于比较
sk_results = sk_results[sk_results.columns.sort_values()]
sk_results = sk_results.sort_index()

print(sk_results)
```

| | coef_sk1 | coef_sk2 | odds_sk1 | odds_sk2 |
|---|---|---|---|---|
| 截距 | 2.024 | 2.205 | 7.571 | 9.066 |
| 年龄 | -0.008 | -0.008 | 0.992 | 0.992 |
| 登船地点_Q | -1.369 | -1.816 | 0.254 | 0.163 |
| 登船地点_S | -0.887 | -1.007 | 0.412 | 0.365 |
| 性别_男性 | -2.372 | -2.476 | 0.093 | 0.084 |

这里的结果也可以与附录Z.2中使用R编程语言对相同数据和模型的结果进行比较。你可以看到模型参数之间的细微差异如何导致解释上的不同。

## 14.2 泊松回归（计数结果变量）

当我们的响应变量涉及计数数据时，会进行泊松回归。

```python
acs = pd.read_csv('data/acs_ny.csv')
print(acs.columns)
```

```
Index(['Acres', 'FamilyIncome', 'FamilyType', 'NumBedrooms',
       'NumChildren', 'NumPeople', 'NumRooms', 'NumUnits',
       'NumVehicles', 'NumWorkers', 'OwnRent', 'YearBuilt',
       'HouseCosts', 'ElectricBill', 'FoodStamp', 'HeatingFuel',
       'Insurance', 'Language'],
      dtype='object')
```

例如，在acs数据中，NumChildren变量就是计数数据的一个例子。

> **关于ACS数据集**
> 我们使用的美国社区调查（ACS）数据包含了关于纽约家庭和房屋规模的信息。

### 14.2.1 使用statsmodels

我们可以使用statsmodels中的poisson()函数执行泊松回归。我们将使用NumBedrooms变量（图14.1）。

```python
import matplotlib.pyplot as plt

fig, ax = plt.subplots()
sns.countplot(data = acs, x = "NumBedrooms", ax=ax)

ax.set_title('卧室数量')
ax.set_xlabel('房屋中的卧室数量')
ax.set_ylabel('计数')

plt.show()
```

## 第14章 广义线性模型

使用广义线性模型的好处在于，唯一需要改变的是需要拟合的模型族以及转换数据的链接函数。我们也可以使用更通用的`glm()`函数来执行所有相同的计算。

```python
import statsmodels.api as sm
import statsmodels.formula.api as smf

model = smf.glm(
    "NumBedrooms ~ HouseCosts + OwnRent",
    data=acs,
    family=sm.families.Poisson(sm.genmod.families.links.log()),
).fit()
```

在这个例子中，我们使用了泊松族，它来自`sm.families.Poisson`，并通过`sm.genmod.families.links.log()`传入了对数链接函数。使用这种方法，我们得到了与之前相同的值。

```python
print(results.summary())
```

```
                 Poisson Regression Results                
==============================================================================
Dep. Variable:           NumBedrooms   No. Observations:                22745
Model:                       Poisson   Df Residuals:                    22741
Method:                        MLE   Df Model:                            3
Date:                Thu, 01 Sep 2022   Pseudo R-squ.:                0.008309
Time:                        01:55:49   Log-Likelihood:                -38234.
converged:                       True   LL-Null:                       -38555.
Covariance Type:            nonrobust   LLR p-value:                 1.512e-138
==============================================================================
                 coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept      1.1387      0.006    184.928      0.000       1.127       1.151
OwnRent[T.Outright] -0.2659      0.051     -5.182      0.000      -0.367      -0.165
OwnRent[T.Rented] -0.1237      0.012     -9.996      0.000      -0.148      -0.099
HouseCosts     6.217e-05   2.96e-06     21.017      0.000    5.64e-05    6.8e-05
==============================================================================
```

### 14.2.2 用于过离散的负二项回归

如果我们对泊松回归的假设被违反——也就是说，如果我们的数据存在过离散——我们可以改为执行负二项回归（图14.2）。过离散是一个统计学术语，意味着数字的方差比预期的要大，即数值过于分散。

```python
fig, ax = plt.subplots()

sns.countplot(data = acs, x = "NumPeople", ax=ax)
```

![](img/6e628ac1c086fd818d183bb19f05be65_347_0.png)

图14.2 使用statsmodels的`countplot()`函数绘制的NumPeople变量条形图

```python
ax.set_title('Number of People')
ax.set_xlabel('Number of People in a Household')
ax.set_ylabel('Count')

plt.show()
```

```python
model = smf.glm(
    "NumPeople ~ Acres + NumVehicles",
    data=acs,
    family=sm.families.NegativeBinomial(
        sm.genmod.families.links.log()
    ),
)

results = model.fit()
```

```python
print(results.summary())
```

```
Generalized Linear Model Regression Results
==============================================================================
Dep. Variable:              NumPeople   No. Observations:                22745
Model:                            GLM   Df Residuals:                    22741
Model Family:        NegativeBinomial   Df Model:                            3
Link Function:                    log   Scale:                          1.0000
Method:                          IRLS   Log-Likelihood:                -53542.
Date:                Thu, 01 Sep 2022   Deviance:                       2605.6
Time:                        01:55:50   Pearson chi2:                 2.99e+03
No. Iterations:                     6   Pseudo R-squ. (CS):            0.003504
Covariance Type:            nonrobust
==============================================================================
                 coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept      1.0418      0.025     41.580      0.000       0.993       1.091
Acres[T.10+]  -0.0225      0.040     -0.564      0.573      -0.101       0.056
Acres[T.Sub 1] 0.0509      0.019      2.671      0.008       0.014       0.088
NumVehicles    0.0661      0.008      8.423      0.000       0.051       0.081
==============================================================================
```

在Acres中寻找参考变量。

```python
print(acs["Acres"].value_counts())
```

```
Sub 1    17114
1-10      4627
10+       1004
Name: Acres, dtype: int64
```

### 14.3 更多广义线性模型

statsmodels中GLM的文档页面列出了可以传入glm参数的各种族。¹ 这些族都可以在`sm.families.<FAMILY>`下找到：

- Binomial
- Gamma
- Gaussian
- InverseGaussian
- NegativeBinomial
- Poisson
- Tweedie

链接函数可以在`sm.families.family.<FAMILY>.links`下找到。以下是链接函数列表，但请注意，并非所有链接函数都适用于每个族：

- CDFLink
- CLogLog
- LogLog
- Log
- Logit
- NegativeBinomial
- Power
- cauchy
- cloglog
- loglog
- identity
- inverse_power
- inverse_squared
- log
- logit

例如，使用Binomial族的所有链接函数。

```python
sm.families.family.Binomial.links
```

```
[statsmodels.genmod.families.links.Logit,
statsmodels.genmod.families.links.probit,
statsmodels.genmod.families.links.cauchy,
statsmodels.genmod.families.links.Log,
statsmodels.genmod.families.links.CLogLog,
statsmodels.genmod.families.links.LogLog,
statsmodels.genmod.families.links.identity]
```

¹ https://www.statsmodels.org/dev/glm.html

## 结论

本章涵盖了一些数据分析中最基本和最常用的模型。这些类型的模型为更复杂的机器学习模型提供了一个可解释的基线。在我们介绍更复杂的模型时，请记住，有时简单且经过验证的可解释模型可以胜过花哨的新模型。

# 15 生存分析

生存分析用于我们想要建模某事发生前经过了多少时间。它通常用于健康领域，当我们希望查看药物或干预是否能防止不良事件发生时。在开始生存分析的示例之前，让我们先定义一些术语。

-   事件：你在研究中感兴趣跟踪的结果、情况或“事件”。
-   随访：“失访”是医学数据中使用的术语。它意味着患者停止了“随访”就诊。这可能意味着患者只是不再出现，或者患者已经死亡。通常，在这种情况下，死亡是感兴趣的“事件”。
-   删失：不确定特定观察的状态。这可以是右删失（在此时间段之后没有更多数据），或左删失（在此时间段之前没有数据）。右删失通常发生在失访时，或感兴趣的事件已经发生（例如，死亡）。
-   停止时间：数据中发生某些删失事件的时间点。

生存分析通常用于医学研究，试图确定一种治疗是否比标准治疗或另一种治疗更能防止严重不良事件（例如，死亡）。当数据被删失时，即事件的确切结果不完全已知时，也使用生存分析。例如，遵循治疗方案的患者有时可能会失访。删失通常发生在“停止”事件时。

生存分析使用`lifelines`库执行。¹

## 15.1 生存数据

```python
bladder = pd.read_csv('data/bladder.csv')
print(bladder)
```

## 第15章 生存分析

| id | rx | number | size | stop | event | enum |
|---|---|---|---|---|---|---|
| 0 | 1 | 1 | 3 | 1 | 0 | 1 |
| 1 | 1 | 1 | 3 | 1 | 0 | 2 |
| 2 | 1 | 1 | 3 | 1 | 0 | 3 |
| 3 | 1 | 1 | 3 | 1 | 0 | 4 |
| 4 | 2 | 1 | 2 | 1 | 4 | 0 |
| ... | ... | ... | ... | ... | ... | ... |
| 335 | 84 | 2 | 2 | 1 | 54 | 0 |
| 336 | 85 | 2 | 1 | 3 | 59 | 0 |
| 337 | 85 | 2 | 1 | 3 | 59 | 0 |
| 338 | 85 | 2 | 1 | 3 | 59 | 0 |
| 339 | 85 | 2 | 1 | 3 | 59 | 0 |

[340 行 x 7 列]

> **关于膀胱数据集**
> 膀胱数据集来自 R 的 {survival} 包。它包含 85 名患者、他们的癌症复发状态以及他们接受的治疗。下面是该数据代码簿的重新整理。

- id：患者 ID
- rx：治疗方案（1 = 安慰剂，2 = 噻替派）
- number：初始肿瘤数量（8 = 8 个或更多）
- size：最大初始肿瘤的大小（厘米）
- stop：复发或删失时间
- event：膀胱癌复发（0：否，1：是）
- enum：第几次复发（最多 4 次）

以下是不同治疗方案 `rx` 的计数。

```
print(bladder['rx'].value_counts())
```

```
1    188
2    152
Name: rx, dtype: int64
```

## 15.2 Kaplan Meier 曲线

为了进行生存分析，我们从 lifelines 库中导入 `KaplanMeierFitter()` 函数。

```
from lifelines import KaplanMeierFitter
```

创建模型和拟合数据的过程与使用 sklearn 拟合模型类似。`stop` 变量表示事件发生的时间，`event` 变量表示感兴趣的事件（膀胱癌复发）是否发生。`event` 的值可以为 0，因为有些人可能失访。如前所述，这类数据被称为“删失”数据。

```
kmf = KaplanMeierFitter()
kmf.fit(bladder['stop'], event_observed=bladder['event'])
```

```
<lifelines.KaplanMeierFitter:"KM_estimate", fitted with 340 total observations, 228 right-censored observations>
```

我们可以使用 matplotlib 绘制生存曲线，如图 15.1 所示。

```
import matplotlib.pyplot as plt

fig, ax = plt.subplots()
kmf.survival_function_.plot(ax=ax)
ax.set_title('Survival function of cancer recurrence')
plt.show()
```

我们还可以显示生存曲线的置信区间，如图 15.2 所示。

```
fig, ax = plt.subplots()
kmf.plot(ax=ax)
ax.set_title('Survival with confidence intervals')
plt.show()
```

![](img/6e628ac1c086fd818d183bb19f05be65_353_0.png)

**图 15.1** 使用 KaplanMeierFitter 绘制的癌症复发生存函数

![](img/6e628ac1c086fd818d183bb19f05be65_354_0.png)

**图 15.2** 带置信区间的癌症复发生存函数

## 15.3 Cox 比例风险模型

到目前为止，我们只是绘制了生存曲线。我们也可以拟合一个模型来预测生存率。其中一个模型称为 Cox 比例风险模型。我们使用 lifelines 中的 `CoxPHFitter()` 类来拟合该模型。

```
from lifelines import CoxPHFitter

cph = CoxPHFitter()
```

然后我们传入要用作预测变量的列。

```
cph_bladder_df = bladder[
    ["rx", "number", "size", "enum", "stop", "event"]
]
cph.fit(cph_bladder_df, duration_col="stop", event_col="event")
```

```
<lifelines.CoxPHFitter: fitted with 340 total observations, 228 right-censored observations>
```

现在我们可以使用 `.print_summary()` 方法打印出系数。

```
cph.print_summary()
```

| 协变量 | 系数 | exp(系数) | 系数标准误 | 系数 95% 下限 | 系数 95% 上限 | exp(系数) 95% 下限 | exp(系数) 95% 上限 | 比较对象 | z | p | -log2(p) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| rx | -0.60 | 0.55 | 0.20 | -0.99 | -0.20 | 0.37 | 0.82 | 0.00 | -2.97 | 0.00 | 8.41 |
| number | 0.22 | 1.24 | 0.05 | 0.13 | 0.31 | 1.13 | 1.36 | 0.00 | 4.68 | 0.00 | 18.38 |
| size | -0.06 | 0.94 | 0.07 | -0.20 | 0.08 | 0.82 | 1.09 | 0.00 | -0.80 | 0.42 | 1.24 |
| enum | -0.60 | 0.55 | 0.09 | -0.79 | -0.42 | 0.45 | 0.66 | 0.00 | -6.42 | 0.00 | 32.80 |

在查看 CPH 模型时，我们主要关注风险比。在表格中，这由结果中的 `exp(coef)` 列表示。接近 1 的值表示生存风险没有变化。0 到 1 之间的值表示风险较小，大于 1 的值表示风险增加。

> **注意**
> 在癌症研究中，风险比的解释方式有所不同。
> - 风险比 > 1 是不良预后因素
> - 风险比 < 1 是良好预后因素

也就是说，风险比 < 1 告诉我们可能导致癌症的因素。

### 15.3.1 检验 Cox 模型假设

检验 Cox 模型假设的一种方法是按分层绘制单独的生存曲线。在我们的例子中，分层将是 `rx` 列的值，这意味着我们将为每种治疗类型绘制一条单独的曲线。如果 log(-log(生存曲线)) 与 log(时间) 曲线相互交叉（图 15.3），则表明模型需要按该变量进行分层。

```
rx1 = bladder.loc[bladder['rx'] == 1]
rx2 = bladder.loc[bladder['rx'] == 2]

kmf1 = KaplanMeierFitter()
kmf1.fit(rx1['stop'], event_observed=rx1['event'])

kmf2 = KaplanMeierFitter()
kmf2.fit(rx2['stop'], event_observed=rx2['event'])

fig, axes = plt.subplots()

# 将两个图放在同一个坐标轴上
kmf1.plot_loglogs(ax=axes)
kmf2.plot_loglogs(ax=axes)
```

![](img/6e628ac1c086fd818d183bb19f05be65_356_0.png)

**图 15.3** 绘制单独的生存曲线以检验 Cox 模型假设

```
axes.legend(['rx1', 'rx2'])

plt.show()
```

由于线条相互交叉，因此对我们的分析进行分层是合理的。

```
cph_strat = CoxPHFitter()
cph_strat.fit(
    cph_bladder_df,
    duration_col="stop",
    event_col="event",
    strata=["rx"],
)

cph_strat.print_summary()
```

| 协变量 | 系数 | exp(系数) | 系数标准误 | 系数 95% 下限 | 系数 95% 上限 | exp(系数) 95% 下限 | exp(系数) 95% 上限 | 比较对象 | z | p | -log2(p) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| number | 0.21 | 1.24 | 0.05 | 0.12 | 0.30 | 1.13 | 1.36 | 0.00 | 4.60 | 0.00 | 17.84 |
| size | -0.05 | 0.95 | 0.07 | -0.19 | 0.08 | 0.82 | 1.09 | 0.00 | -0.77 | 0.44 | 1.19 |
| enum | -0.61 | 0.55 | 0.09 | -0.79 | -0.42 | 0.45 | 0.66 | 0.00 | -6.45 | 0.00 | 33.07 |

## 结论

生存模型衡量的是带有删失的“事件发生时间”。它们通常用于健康领域，但不必仅限于该领域。如果你能定义某种感兴趣的事件，例如，访问我的网站并购买商品的人，你就可以潜在地使用生存模型。

## 第16章 模型诊断

构建模型是一门持续的艺术。当我们开始向模型中添加和移除变量时，我们需要一种方法来相互比较模型，以及一种一致的方式来衡量模型性能。我们可以通过多种方式比较模型，本章描述了其中一些方法。

## 16.1 残差

模型的残差比较了模型计算的值与数据中的实际值。让我们在一个住房数据集上拟合一些模型。

```
import pandas as pd
housing = pd.read_csv('data/housing_renamed.csv')

print(housing.head())
```

| neighborhood | type | units | year_built | sq_ft | income | income_per_sq_ft | expense | expense_per_sq_ft | net_income | value | value_per_sq_ft | boro |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| FINANCIAL | R9-CONDOMINIUM | 42 | 1920.0 | 36500 | 1332615 | 36.51 | 342005 | 9.37 | 990610 | 7300000 | 200.00 | Manhattan |
| FINANCIAL | R4-CONDOMINIUM | 78 | 1985.0 | 126420 | 6633257 | 52.47 | 1762295 | 13.94 | 4870962 | 30690000 | 242.76 | Manhattan |
| FINANCIAL | RR-CONDOMINIUM | 500 | NaN | 554174 | 17310000 | 31.24 | 3543000 | 6.39 | 13767000 | 90970000 | 164.15 | Manhattan |
| FINANCIAL | R4-CONDOMINIUM | 282 | 1930.0 | 249076 | 11776313 | 47.28 | 2784670 | 11.18 | 8991643 | 67556006 | 271.23 | Manhattan |
| TRIBECA | R4-CONDOMINIUM | 239 | 1985.0 | 219495 | 10004582 | 45.58 | 2783197 | 12.68 | 7221385 | 54320996 | 247.48 | Manhattan |

## 第16章 模型诊断

我们将从一个包含三个协变量的多元线性回归模型开始。

```python
import statsmodels
import statsmodels.api as sm
import statsmodels.formula.api as smf

house1 = smf.glm(
    "value_per_sq_ft ~ units + sq_ft + boro", data=housing
).fit()

print(house1.summary())
```

```
Generalized Linear Model Regression Results
==============================================================================
Dep. Variable:          value_per_sq_ft   No. Observations:                 2626
Model:                            GLM   Df Residuals:                     2619
Model Family:                Gaussian   Df Model:                            6
Link Function:                identity   Scale:                          1879.5
Method:                          IRLS   Log-Likelihood:                -13621.
Date:                Thu, 01 Sep 2022   Deviance:                       4.9224e+06
Time:                        01:55:55   Pearson chi2:                     4.92e+06
No. Iterations:                     3   Pseudo R-squ. (CS):              0.7772
Covariance Type:            nonrobust
==============================================================================
                 coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept     43.2909      5.330      8.122      0.000      32.845      53.737
boro[T.Brooklyn]  34.5621      5.535      6.244      0.000      23.714      45.411
boro[T.Manhattan]  130.9924      5.385     24.327      0.000     120.439     141.546
boro[T.Queens]  32.9937      5.663      5.827      0.000      21.895      44.092
boro[T.Staten Island]  -3.6303      9.993     -0.363      0.716     -23.216      15.956
units          -0.1881      0.022     -8.511      0.000      -0.231      -0.145
sq_ft           0.0002   2.09e-05     10.079      0.000       0.000       0.000
==============================================================================
```

我们可以绘制模型的残差图（图16.1）。我们期望看到的是一个点随机散布的图。如果出现明显的模式，那么我们就需要调查我们的数据和模型，以了解为什么会出现这种模式。

```python
import seaborn as sns
import matplotlib.pyplot as plt

fig, ax = plt.subplots()
sns.scatterplot(
    x=house1.fittedvalues, y=house1.resid_deviance, ax=ax
)

plt.show()
```

这个残差图令人担忧，因为它包含明显的聚类和分组（残差图本应看起来是随机的）。我们可以根据`boro`变量为图表着色，该变量表示数据适用的纽约行政区（图16.2）。

![](img/6e628ac1c086fd818d183bb19f05be65_361_0.png)

图16.1 house1模型的残差

![](img/6e628ac1c086fd818d183bb19f05be65_361_1.png)

图16.2 按`boro`着色的house1模型残差

```python
# 获取用于残差图和boro着色的数据
res_df = pd.DataFrame(
    {
        "fittedvalues": house1.fittedvalues, # 获取模型属性
        "resid_deviance": house1.resid_deviance,
        "boro": housing["boro"], # 从数据列获取值
    }
)
```

```python
# 灰度友好的调色板
color_dict = dict(
    {
        "Manhattan": "#d7191c",
        "Brooklyn": "#fdae61",
        "Queens": "#ffffbf",
        "Bronx": "#abdda4",
        "Staten Island": "#2b83ba",
    }
)

fig, ax = plt.subplots()
fig = sns.scatterplot(
    x="fittedvalues",
    y="resid_deviance",
    data=res_df,
    hue="boro",
    ax=ax,
    palette=color_dict,
    edgecolor='black',
)

plt.show()
```

当我们根据`boro`为点着色时，可以看到聚类在很大程度上受该变量值的支配。

### 16.1.1 Q-Q图

Q-Q图是一种图形技术，用于确定你的数据是否符合参考分布。由于许多模型假设数据是正态分布的，Q-Q图是确保你的数据确实是正态的一种方法（图16.3）。

```python
from scipy import stats

# 复制变量，这样我们就不需要反复输入它
resid = house1.resid_deviance.copy()

fig = statsmodels.graphics.gofplots.qqplot(resid, line='r')
plt.show()
```

我们也可以绘制残差的直方图，以查看我们的数据是否正态（图16.4）。

```python
resid_std = stats.zscore(resid)

fig, ax = plt.subplots()
sns.histplot(resid_std, ax=ax)
plt.show()
```

![](img/6e628ac1c086fd818d183bb19f05be65_363_0.png)

**图16.3** house1模型的Q-Q图

![](img/6e628ac1c086fd818d183bb19f05be65_363_1.png)

**图16.4** house1模型残差的直方图

如果Q-Q图上的点落在红线上，这意味着我们的数据符合参考分布。如果点不在这条线上，那么我们可以做的一件事是对数据应用变换。表16.1显示了可以对我们的数据执行哪些变换。如果Q-Q图上的点相对于红色参考线是凸的，那么你可以将数据向表格顶部方向变换。如果Q-Q图上的点相对于红色参考线是凹的，那么你可以将数据向表格底部方向变换。

## 第16章 模型诊断

表16.1 变换

| $x^p$ | 等价形式 | 描述 |
| :--- | :--- | :--- |
| $x^2$ | $x^2$ | 平方 |
| $x^1$ | $x$ | |
| $x^{\frac{1}{2}}$ | $\sqrt{x}$ | 平方根 |
| $\log x$ | $\log(x)$ | 对数 |
| $x^{-\frac{1}{2}}$ | $\frac{1}{\sqrt{x}}$ | 平方根的倒数 |
| $x^{-1}$ | $\frac{1}{x}$ | 倒数 |
| $x^{-2}$ | $\frac{1}{x^2}$ | 平方的倒数 |

## 16.2 比较多个模型

既然我们知道了如何评估单个模型，我们需要一种方法来比较多个模型，以便我们可以选择“最佳”模型。

### 16.2.1 使用线性模型

我们首先拟合五个模型。请注意，一些模型使用`+`运算符将协变量添加到模型中，而其他模型则使用`*`运算符。要在模型中指定交互作用，我们使用`*`运算符。也就是说，相互作用的变量的行为方式*不是*相互独立的，而是它们的值相互影响，而不仅仅是简单的相加。

> **注意**
> 如果原始住房数据集有一个名为“class”的列，这将导致错误，因为“class”是Python关键字。因此，该列被重命名为“type”。

```python
f1 = 'value_per_sq_ft ~ units + sq_ft + boro'
f2 = 'value_per_sq_ft ~ units * sq_ft + boro'
f3 = 'value_per_sq_ft ~ units + sq_ft * boro + type'
f4 = 'value_per_sq_ft ~ units + sq_ft * boro + sq_ft * type'
f5 = 'value_per_sq_ft ~ boro + type'

house1 = smf.ols(f1, data=housing).fit()
house2 = smf.ols(f2, data=housing).fit()
house3 = smf.ols(f3, data=housing).fit()
house4 = smf.ols(f4, data=housing).fit()
house5 = smf.ols(f5, data=housing).fit()
```

对于所有模型，我们可以收集所有系数及其关联的模型。

```python
mod_results = (
    pd.concat(
        [
            house1.params,
            house2.params,
            house3.params,
            house4.params,
            house5.params,
        ],
        axis=1,
    )
    .rename(columns=lambda x: "house" + str(x + 1))
    .reset_index()
    .rename(columns={"index": "param"})
    .melt(id_vars="param", var_name="model", value_name="estimate")
)

print(mod_results)
```

```
param	model	estimate
0	Intercept	house1	43.290863
1	boro[T.Brooklyn]	house1	34.562150
2	boro[T.Manhattan]	house1	130.992363
3	boro[T.Queens]	house1	32.993674
4	boro[T.Staten Island]	house1	-3.630251
...	...	...	...
85	sq_ft:boro[T.Queens]	house5	NaN
86	sq_ft:boro[T.Staten Island]	house5	NaN
87	sq_ft:type[T.R4-CONDOMINIUM]	house5	NaN
88	sq_ft:type[T.R9-CONDOMINIUM]	house5	NaN
89	sq_ft:type[T.RR-CONDOMINIUM]	house5	NaN

[90 rows x 3 columns]
```

由于查看一大列数值不是很有用，我们可以绘制系数图，以快速查看模型之间参数估计的关系（图16.5）。

```python
color_dict = dict(
    {
        "house1": "#d7191c",
        "house2": "#fdae61",
        "house3": "#ffffbf",
        "house4": "#abdda4",
        "house5": "#2b83ba",
    }
)
```

## 第16章 模型诊断

![](img/6e628ac1c086fd818d183bb19f05be65_366_0.png)

图16.5 house1至house5模型的系数

```python
fig, ax = plt.subplots()
ax = sns.pointplot(
    x="estimate",
    y="param",
    hue="model",
    data=mod_results,
    dodge=True,  # jitter the points
    join=False,  # don't connect the points
    palette=color_dict
)

plt.tight_layout()
plt.show()
```

既然我们已经有了线性模型，就可以使用方差分析方法来比较它们。方差分析会给出残差平方和，这是衡量模型性能的一种方式（值越低越好）。

```python
model_names = ["house1", "house2", "house3", "house4", "house5"]
house_anova = statsmodels.stats.anova.anova_lm(
    house1, house2, house3, house4, house5
)

house_anova.index = model_names

print(house_anova)
```

| | df_resid | ssr | df_diff | ss_diff | F |
|---|---|---|---|---|---|
| house1 | 2619.0 | 4.922389e+06 | 0.0 | NaN | NaN |
| house2 | 2618.0 | 4.884872e+06 | 1.0 | 37517.437605 | 20.039049 |
| house3 | 2612.0 | 4.619926e+06 | 6.0 | 264945.539994 | 23.585728 |
| house4 | 2609.0 | 4.576671e+06 | 3.0 | 43255.441192 | 7.701289 |
| house5 | 2618.0 | 4.901463e+06 | -9.0 | -324791.847907 | 19.275539 |

| | Pr(>F) |
|---|---|
| house1 | NaN |
| house2 | 7.912333e-06 |
| house3 | 2.754431e-27 |
| house4 | 4.025581e-05 |
| house5 | NaN |

另一种计算模型性能的方法是使用赤池信息准则和贝叶斯信息准则。这些方法会对模型中添加的每个特征施加惩罚（AIC和BIC值越低越好）。因此，我们应该努力在性能和简洁性之间取得平衡。

```python
house_models = [house1, house2, house3, house4, house5]

abic = pd.DataFrame(
    {
        "model": model_names,
        "aic": [mod.aic for mod in house_models],
        "bic": [mod.bic for mod in house_models],
    }
)

print(abic.sort_values(by=["aic", "bic"]))
```

| | model | aic | bic |
|---|---|---|---|
| 3 | house4 | 27084.800043 | 27184.644733 |
| 2 | house3 | 27103.502577 | 27185.727615 |
| 1 | house2 | 27237.939618 | 27284.925354 |
| 4 | house5 | 27246.843392 | 27293.829128 |
| 0 | house1 | 27256.031113 | 27297.143632 |

### 16.2.2 处理GLM模型

我们可以对广义线性模型执行相同的计算和模型诊断。我们可以使用模型的偏差来进行模型比较：

```python
def deviance_table(*models):
    """Create a table of model diagnostics from model objects"""
    return pd.DataFrame(
        {
            "df_residuals": [mod.df_resid for mod in models],
            "resid_stddev": [mod.deviance for mod in models],
            "df": [mod.df_model for mod in models],
            "deviance": [mod.deviance for mod in models],
        }
    )
```

```python
f1 = 'value_per_sq_ft ~ units + sq_ft + boro'
f2 = 'value_per_sq_ft ~ units * sq_ft + boro'
f3 = 'value_per_sq_ft ~ units + sq_ft * boro + type'
f4 = 'value_per_sq_ft ~ units + sq_ft * boro + sq_ft * type'
f5 = 'value_per_sq_ft ~ boro + type'

glm1 = smf.glm(f1, data=housing).fit()
glm2 = smf.glm(f2, data=housing).fit()
glm3 = smf.glm(f3, data=housing).fit()
glm4 = smf.glm(f4, data=housing).fit()
glm5 = smf.glm(f5, data=housing).fit()

glm_anova = deviance_table(glm1, glm2, glm3, glm4, glm5)
print(glm_anova)
```

| | df_residuals | resid_stddev | df | deviance |
|---|---|---|---|---|
| 0 | 2619 | 4.922389e+06 | 6 | 4.922389e+06 |
| 1 | 2618 | 4.884872e+06 | 7 | 4.884872e+06 |
| 2 | 2612 | 4.619926e+06 | 13 | 4.619926e+06 |
| 3 | 2609 | 4.576671e+06 | 16 | 4.576671e+06 |
| 4 | 2618 | 4.901463e+06 | 7 | 4.901463e+06 |

我们可以在逻辑回归中执行相同的计算。

```python
# create a binary variable
housing["high"] = (housing["value_per_sq_ft"] >= 150).astype(int)

print(housing["high"].value_counts())
```

```
0 1619
1 1007
Name: high, dtype: int64
```

```python
# create and fit our logistic regression using GLM

f1 = "high ~ units + sq_ft + boro"
f2 = "high ~ units * sq_ft + boro"
f3 = "high ~ units + sq_ft * boro + type"
f4 = "high ~ units + sq_ft * boro + sq_ft * type"
f5 = "high ~ boro + type"

logistic = statsmodels.genmod.families.family.Binomial(
    link=statsmodels.genmod.families.links.Logit()
)

glm1 = smf.glm(f1, data=housing, family=logistic).fit()
glm2 = smf.glm(f2, data=housing, family=logistic).fit()
glm3 = smf.glm(f3, data=housing, family=logistic).fit()
glm4 = smf.glm(f4, data=housing, family=logistic).fit()
glm5 = smf.glm(f5, data=housing, family=logistic).fit()

# show the deviances from our GLM models
print(deviance_table(glm1, glm2, glm3, glm4, glm5))
```

| | df_residuals | resid_stddev | df | deviance |
|---|---|---|---|---|
| 0 | 2619 | 1695.631547 | 6 | 1695.631547 |
| 1 | 2618 | 1686.126740 | 7 | 1686.126740 |
| 2 | 2612 | 1636.492830 | 13 | 1636.492830 |
| 3 | 2609 | 1619.431515 | 16 | 1619.431515 |
| 4 | 2618 | 1666.615696 | 7 | 1666.615696 |

最后，我们可以创建一个包含AIC和BIC值的表格。

```python
mods = [glm1, glm2, glm3, glm4, glm5]

abic_glm = pd.DataFrame(
    {
        "model": model_names,
        "aic": [mod.aic for mod in house_models],
        "bic": [mod.bic for mod in house_models],
    }
)

print(abic_glm.sort_values(by=["aic", "bic"]))
```

| | model | aic | bic |
|---|---|---|---|
| 3 | house4 | 27084.800043 | 27184.644733 |
| 2 | house3 | 27103.502577 | 27185.727615 |
| 1 | house2 | 27237.939618 | 27284.925354 |
| 4 | house5 | 27246.843392 | 27293.829128 |
| 0 | house1 | 27256.031113 | 27297.143632 |

综合所有这些指标，我们可以说模型4目前表现最佳。

### 16.3 k折交叉验证

交叉验证是另一种比较模型的技术。其主要优点之一是它可以评估模型在新数据上的表现。它通过将数据划分为k个部分来实现这一点。它将其中一个部分留作“测试”集，然后在剩余的$k - 1$个部分（即“训练”集）上拟合模型。然后将拟合好的模型应用于“测试”集，并计算误差率。这个过程会重复进行，直到所有$k$个部分都曾被用作“测试”集。模型的最终误差是所有模型误差的某种平均值。

交叉验证可以通过多种不同的方式进行。刚才描述的方法称为“$k$折交叉验证”。执行交叉验证的另一种方式是“留一法交叉验证”，其中训练数据由除一个被指定为测试集的观测值之外的所有数据组成。

这里我们将数据划分为$k - 1$个测试和训练数据集。

```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression

print(housing.columns)
```

```
Index(['neighborhood', 'type', 'units', 'year_built', 'sq_ft',
       'income', 'income_per_sq_ft', 'expense', 'expense_per_sq_ft',
       'net_income', 'value', 'value_per_sq_ft', 'boro', 'high'],
      dtype='object')
```

```python
# get training and test data
X_train, X_test, y_train, y_test = train_test_split(
    pd.get_dummies(
        housing[["units", "sq_ft", "boro"]], drop_first=True
    ),
    housing["value_per_sq_ft"],
    test_size=0.20,
    random_state=42,
)
```

> **注意**
> 查看scikit-learn教程和文档时，请注意字母X的大小写。这是一个源自统计学和数学中矩阵表示法的惯例。

我们可以使用测试数据获得一个分数，该分数表明我们的模型表现如何。

```python
lr = LinearRegression().fit(X_train, y_train)
print(lr.score(X_test, y_test))
```

```
0.6137125285030868
```

由于sklearn严重依赖numpy ndarray，patsy库允许你像statsmodels中的公式API一样指定公式，并返回一个可以在sklearn中使用的正确numpy数组。

这是与之前相同的代码，但使用了patsy库中的dmatrices函数。

```python
from patsy import dmatrices

y, X = dmatrices(
    "value_per_sq_ft ~ units + sq_ft + boro",
    housing,
    return_type="dataframe",
)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.20, random_state=42
)

lr = LinearRegression().fit(X_train, y_train)
print(lr.score(X_test, y_test))
```

```
0.6137125285030818
```

要执行k折交叉验证，我们需要从sklearn导入此函数。

```python
from sklearn.model_selection import KFold, cross_val_score

# get a fresh new housing data set
housing = pd.read_csv('data/housing_renamed.csv')
```

现在我们需要指定想要多少折。这个数字取决于你有多少行数据。如果你的数据不包含太多观测值，你可以选择较小的k（例如2）。否则，5到10之间的k值相当常见。但是，请记住，较高的k值会带来更多的计算时间。

```python
kf = KFold(n_splits=5)

y, X = dmatrices('value_per_sq_ft ~ units + sq_ft + boro', housing)
```

接下来，我们可以在每一折上训练和测试我们的模型。

```python
coefs = []
scores = []
for train, test in kf.split(X):
    X_train, X_test = X[train], X[test]
    y_train, y_test = y[train], y[test]
    lr = LinearRegression().fit(X_train, y_train)
    coefs.append(pd.DataFrame(lr.coef_))
    scores.append(lr.score(X_test, y_test))
```

我们也可以查看结果。

```python
coefs_df = pd.concat(coefs)
coefs_df.columns = X.design_info.column_names
print(coefs_df)
```

## 第16章 模型诊断

Intercept boro[T.Brooklyn] boro[T.Manhattan] boro[T.Queens]
0 0.0 33.369037 129.904011 32.103100
0 0.0 32.889925 116.957385 31.295956
0 0.0 30.975560 141.859327 32.043449
0 0.0 41.449196 130.779013 33.050968
0 0.0 -38.511915 56.069855 -17.557939

boro[T.Staten Island] units sq_ft
0 -4.381085e+00 -0.205890 0.000220
0 -4.919232e+00 -0.146180 0.000155
0 -4.379916e+00 -0.179671 0.000194
0 -3.430209e+00 -0.207904 0.000232
0 3.552714e-15 -0.145829 0.000202

我们可以使用`.apply()`和`np.mean()`函数来查看所有折的平均系数。

```python
import numpy as np
print(coefs_df.apply(np.mean))
```

```
Intercept 0.000000
boro[T.Brooklyn] 20.034361
boro[T.Manhattan] 115.113918
boro[T.Queens] 22.187107
boro[T.Staten Island] -3.422088
units -0.177095
sq_ft 0.000201
dtype: float64
```

我们也可以查看我们的分数。每个模型都有一个默认的评分方法。例如，`LinearRegression()`使用$R^2$（决定系数）回归评分函数。¹

```python
print(scores)
```

```
[0.02731416291043942, -0.5538362212110504, -0.1563637168806138, -0.3234202061929452, -1.6929655586752923]
```

我们也可以使用`cross_val_score`（用于交叉验证分数）来计算我们的分数。

```python
# 使用 cross_val_score 计算 CV 分数
model = LinearRegression()
scores = cross_val_score(model, X, y, cv=5)
print(scores)
```

```
[ 0.02731416 -0.55383622 -0.15636372 -0.32342021 -1.69296556]
```

1. Scikit-learn $R^2$ 评分：https://scikit-learn.org/stable/modules/generated/sklearn.metrics.r2_score.html

当我们比较多个模型时，我们比较的是分数的平均值。

```python
print(scores.mean())
```

```
-0.5398543080098925
```

现在，我们将使用k折交叉验证重新拟合所有模型。

```python
# 创建预测变量和响应矩阵
y1, X1 = dmatrices(
    "value_per_sq_ft ~ units + sq_ft + boro", housing)

y2, X2 = dmatrices("value_per_sq_ft ~ units*sq_ft + boro", housing)

y3, X3 = dmatrices(
    "value_per_sq_ft ~ units + sq_ft*boro + type", housing
)

y4, X4 = dmatrices(
    "value_per_sq_ft ~ units + sq_ft*boro + sq_ft*type", housing
)

y5, X5 = dmatrices("value_per_sq_ft ~ boro + type", housing)

# 拟合我们的模型
model = LinearRegression()

scores1 = cross_val_score(model, X1, y1, cv=5)
scores2 = cross_val_score(model, X2, y2, cv=5)
scores3 = cross_val_score(model, X3, y3, cv=5)
scores4 = cross_val_score(model, X4, y4, cv=5)
scores5 = cross_val_score(model, X5, y5, cv=5)
```

现在我们可以查看我们的交叉验证分数。

```python
scores_df = pd.DataFrame(
    [scores1, scores2, scores3, scores4, scores5]
)

print(scores_df.apply(np.mean, axis=1))
```

```
0    -5.398543e-01
1    -1.088184e+00
2    -8.668885e+25
3    -7.634198e+25
4    -3.172546e+25
dtype: float64
```

我们再次看到，模型4的性能最佳。

## 结论

在处理模型时，衡量其性能非常重要。使用ANOVA（方差分析）来评估线性模型，查看GLM（广义线性模型）模型的偏差，以及使用交叉验证，都是我们在尝试选择最佳模型时衡量误差和性能的方法。

# 第17章 正则化

在第16章中，我们考虑了衡量模型性能的各种方法。第16.3节描述了$k$折交叉验证，这是一种试图通过查看模型在测试数据上的预测表现来衡量其性能的技术。本章探讨正则化，一种提高测试数据性能的技术。具体来说，这种方法旨在防止过拟合。

### 17.1 为什么要正则化？

让我们从线性回归的基础情况开始。我们将使用ACS数据。

```python
import pandas as pd
acs = pd.read_csv('data/acs_ny.csv')
print(acs.columns)
```

```
Index(['Acres', 'FamilyIncome', 'FamilyType', 'NumBedrooms',
       'NumChildren', 'NumPeople', 'NumRooms', 'NumUnits',
       'NumVehicles', 'NumWorkers', 'OwnRent', 'YearBuilt',
       'HouseCosts', 'ElectricBill', 'FoodStamp', 'HeatingFuel',
       'Insurance', 'Language'],
      dtype='object')
```

现在，让我们使用patsy创建设计矩阵。

```python
from patsy import dmatrices

# 在Python中，连续的字符串会被连接在一起
response, predictors = dmatrices(
    "FamilyIncome ~ NumBedrooms + NumChildren + NumPeople + "
    "NumRooms + NumUnits + NumVehicles + NumWorkers + OwnRent + "
    "YearBuilt + ElectricBill + FoodStamp + HeatingFuel + "
    "Insurance + Language",
    data=acs,
)
```

创建好预测变量和响应矩阵后，我们可以使用sklearn将数据分割为训练集和测试集。

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(
    predictors, response, random_state=0
)
```

现在，让我们拟合线性模型。这里我们对数据进行标准化，以便在使用正则化技术时可以比较系数。

```python
from sklearn.linear_model import LinearRegression
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

lr = make_pipeline(
    StandardScaler(with_mean=False), LinearRegression()
)

lr = lr.fit(X_train, y_train)
print(lr)
```

```
Pipeline(steps=[('standardscaler', StandardScaler(with_mean=False)),
                ('linearregression', LinearRegression())])
```

```python
model_coefs = pd.DataFrame(
    data=list(
        zip(
            predictors.design_info.column_names,
            lr.named_steps["linearregression"].coef_[0],
        )
    ),
    columns=["variable", "coef_lr"],
)

print(model_coefs)
```

| variable | coef_lr |
|---|---|
| Intercept | 2.697159e-13 |
| NumUnits[T.Single attached] | 9.661755e+03 |
| NumUnits[T.Single detached] | 8.345408e+03 |
| OwnRent[T.Outright] | 2.382740e+03 |
| OwnRent[T.Rented] | 2.260806e+03 |
| ... | ... |
| NumRooms | 1.340575e+04 |
| NumVehicles | 7.228920e+03 |
| NumWorkers | 1.877535e+04 |
| ElectricBill | 1.000008e+04 |
| Insurance | 3.072892e+04 |

[39 行 x 2 列]

现在，我们可以查看模型分数。

```python
# 在_训练_数据上的分数
print(lr.score(X_train, y_train))
```

```
0.2726140465638568
```

```python
# 在_测试_数据上的分数
print(lr.score(X_test, y_test))
```

```
0.26976979568488013
```

在这个特定案例中，我们的模型表现不佳。在另一种可能的情况中，我们可能会有较高的训练分数和较低的测试分数——这是过拟合的迹象。正则化通过约束系数和变量来解决这个过拟合问题。这会导致我们数据的系数变小。在LASSO（最小绝对收缩和选择算子）回归的情况下，一些系数实际上可以被丢弃（即变为0），而在岭回归中，系数会趋近于0，但永远不会被丢弃。

### 17.2 LASSO回归

第一种正则化技术称为LASSO，即最小绝对收缩和选择算子。它也被称为带有L1正则化的回归。我们将拟合与线性回归中相同的模型。

```python
from sklearn.linear_model import Lasso

lasso = make_pipeline(
    StandardScaler(with_mean=False),
    Lasso(max_iter=10000, random_state=42),
)

lasso = lasso.fit(X_test, y_test)
print(lasso)
```

```
Pipeline(steps=[('standardscaler', StandardScaler(with_mean=False)),
                ('lasso', Lasso(max_iter=10000, random_state=42))])
```

现在，让我们获取系数的数据框，并将其与我们的线性回归结果合并。

```python
coefs_lasso = pd.DataFrame(
    data=list(
        zip(
            predictors.design_info.column_names,
            lasso.named_steps["lasso"].coef_.tolist(),
        )
    ),
    columns=["variable", "coef_lasso"],
)
```

```python
model_coefs = pd.merge(model_coefs, coefs_lasso, on='variable')
print(model_coefs)
```

| variable | coef_lr | coef_lasso |
|---|---|---|
| 0 | Intercept | 2.697159e-13 | 0.000000 |
| 1 | NumUnits[T.Single attached] | 9.661755e+03 | 7765.482025 |
| 2 | NumUnits[T.Single detached] | 8.345408e+03 | 7512.067593 |
| 3 | OwnRent[T.Outright] | 2.382740e+03 | 2431.710977 |
| 4 | OwnRent[T.Rented] | 2.260806e+03 | 604.186925 |
| ... | ... | ... | ... |
| 34 | NumRooms | 1.340575e+04 | 10940.150208 |
| 35 | NumVehicles | 7.228920e+03 | 7724.681161 |
| 36 | NumWorkers | 1.877535e+04 | 16911.035390 |
| 37 | ElectricBill | 1.000008e+04 | 9516.123582 |
| 38 | Insurance | 3.072892e+04 | 32155.544169 |

[39 行 x 3 列]

注意，系数现在比原始线性回归的值要小。此外，一些系数现在为0。

最后，让我们查看训练和测试数据的分数。

```python
print(lasso.score(X_train, y_train))
```

```
0.2669751487716776
```

```python
print(lasso.score(X_test, y_test))
```

```
0.2752627973740016
```

这里差异不大，但你可以看到测试结果现在比训练结果更好。也就是说，在使用新的、未见过的数据时，预测性能有所提高。

### 17.3 岭回归

现在让我们看看另一种正则化技术，岭回归。它也被称为带有L2正则化的回归。

大部分代码将与前面方法中看到的非常相似。我们将在训练数据上拟合模型，并将结果与我们持续更新的结果数据框合并。

from sklearn.linear_model import Ridge

ridge = make_pipeline(
    StandardScaler(with_mean=False), Ridge(random_state=42)
)

ridge = ridge.fit(X_train, y_train)
print(ridge)

Pipeline(steps=[('standardscaler', StandardScaler(with_mean=False)),
                ('ridge', Ridge(random_state=42))])

coefs_ridge = pd.DataFrame(
    data=list(
        zip(
            predictors.design_info.column_names,
            ridge.named_steps["ridge"].coef_.tolist()[0],
        )
    ),
    columns=["variable", "coef_ridge"],
)

model_coefs = pd.merge(model_coefs, coefs_ridge, on="variable")
print(model_coefs)

| variable | coef_lr | coef_lasso | coef_ridge |
| :--- | :--- | :--- | :--- |
| 0 Intercept | 2.697159e-13 | 0.000000 | 0.000000 |
| 1 NumUnits[T.Single attached] | 9.661755e+03 | 7765.482025 | 9659.413514 |
| 2 NumUnits[T.Single detached] | 8.345408e+03 | 7512.067593 | 8342.247690 |
| 3 OwnRent[T.Outright] | 2.382740e+03 | 2431.710977 | 2381.429615 |
| 4 OwnRent[T.Rented] | 2.260806e+03 | 604.186925 | 2259.526329 |
| ... | ... | ... | ... |
| 34 NumRooms | 1.340575e+04 | 10940.150208 | 13405.409584 |
| 35 NumVehicles | 7.228920e+03 | 7724.681161 | 7228.542922 |
| 36 NumWorkers | 1.877535e+04 | 16911.035390 | 18773.079462 |
| 37 ElectricBill | 1.000008e+04 | 9516.123582 | 10000.853603 |
| 38 Insurance | 3.072892e+04 | 32155.544169 | 30727.230542 |

[39 行 x 4 列]

## 17.4 弹性网络

弹性网络是一种结合了岭回归和LASSO回归技术的正则化方法。

from sklearn.linear_model import ElasticNet

en = ElasticNet(random_state=42).fit(X_train, y_train)

coefs_en = pd.DataFrame(
    list(zip(predictors.design_info.column_names, en.coef_)),
    columns=["variable", "coef_en"],
)

model_coefs = pd.merge(model_coefs, coefs_en, on="variable")
print(model_coefs)

| variable | coef_lr | coef_lasso | coef_ridge | coef_en |
| :--- | :--- | :--- | :--- | :--- |
| 0 Intercept | 2.697159e-13 | 0.000000 | 0.000000 | 0.000000 |
| 1 NumUnits[T.Single attached] | 9.661755e+03 | 7765.482025 | 9659.413514 | 1342.291706 |
| 2 NumUnits[T.Single detached] | 8.345408e+03 | 7512.067593 | 8342.247690 | 168.728479 |
| 3 OwnRent[T.Outright] | 2.382740e+03 | 2431.710977 | 2381.429615 | 445.533238 |
| 4 OwnRent[T.Rented] | 2.260806e+03 | 604.186925 | 2259.526329 | -600.673747 |
| ... | ... | ... | ... | ... |
| 34 NumRooms | 1.340575e+04 | 10940.150208 | 13405.409584 | 5685.101939 |
| 35 NumVehicles | 7.228920e+03 | 7724.681161 | 7228.542922 | 6059.776166 |
| 36 NumWorkers | 1.877535e+04 | 16911.035390 | 18773.079462 | 12247.547800 |
| 37 ElectricBill | 1.000008e+04 | 9516.123582 | 10000.853603 | 97.566664 |
| 38 Insurance | 3.072892e+04 | 32155.544169 | 30727.230542 | 32.484207 |

[39 行 x 5 列]

ElasticNet对象有两个参数：`alpha`和`l1_ratio`，它们允许你控制模型的行为。`l1_ratio`参数特别控制使用多少L2或L1惩罚。如果`l1_ratio = 0`，那么模型的行为将如岭回归所述。如果`l1_ratio = 1`，那么模型的行为将如LASSO回归所述。介于两者之间的任何值将给出岭回归和LASSO回归结果的某种组合。

由于LASSO回归可以将系数归零，让我们看看仅在LASSO已将其变为0的变量上，系数是如何比较的。

print(model_coefs.loc[model_coefs["coef_lasso"] == 0])

| variable | coef_lr | coef_lasso | coef_ridge | coef_en |
| :--- | :--- | :--- | :--- | :--- |
| 0 Intercept | 2.697159e-13 | 0.0 | 0.000000 | 0.000000 |
| 25 HeatingFuel[T.Solar] | 1.442204e+02 | 0.0 | 142.354045 | 0.994142 |

## 17.5 交叉验证

交叉验证（首次在第16.3节中描述）是拟合模型时常用的一种技术。它在本章开头被提及，作为正则化的引子，但它也是选择正则化最优参数的一种方法。由于用户必须调整某些参数（也称为超参数），交叉验证可用于尝试这些超参数的各种组合，以选择“最佳”模型。ElasticNet对象有一个类似的功能，称为`ElasticNetCV`，它可以使用各种超参数值迭代地拟合弹性网络。¹

from sklearn.linear_model import ElasticNetCV

en_cv = ElasticNetCV(cv=5, random_state=42).fit(
    X_train, y_train.ravel() # ravel 是为了消除 1d 警告
)

coefs_en_cv = pd.DataFrame(
    list(zip(predictors.design_info.column_names, en_cv.coef_)),
    columns=["variable", "coef_en_cv"],
)

model_coefs = pd.merge(model_coefs, coefs_en_cv, on="variable")
print(model_coefs)

1. ElasticNetCV 文档：https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.ElasticNetCV.html

# 第17章 正则化

| variable | coef_lr | coef_lasso | coef_ridge | coef_en | coef_en_cv |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 0 Intercept | 2.697159e-13 | 0.000000 | 0.000000 | 0.000000 | 0.000000 |
| 1 NumUnits[T.Single attached] | 9.661755e+03 | 7765.482025 | 9659.413514 | 1342.291706 | -0.000000 |
| 2 NumUnits[T.Single detached] | 8.345408e+03 | 7512.067593 | 8342.247690 | 168.728479 | 0.000000 |
| 3 OwnRent[T.Outright] | 2.382740e+03 | 2431.710977 | 2381.429615 | 445.533238 | 0.000000 |
| 4 OwnRent[T.Rented] | 2.260806e+03 | 604.186925 | 2259.526329 | -600.673747 | -0.000000 |
| ... | ... | ... | ... | ... | ... |
| 34 NumRooms | 1.340575e+04 | 10940.150208 | 13405.409584 | 5685.101939 | 0.028443 |
| 35 NumVehicles | 7.228920e+03 | 7724.681161 | 7228.542922 | 6059.776166 | 0.000000 |
| 36 NumWorkers | 1.877535e+04 | 16911.035390 | 18773.079462 | 12247.547800 | 0.000000 |
| 37 ElectricBill | 1.000008e+04 | 9516.123582 | 10000.853603 | 97.566664 | 26.166320 |
| 38 Insurance | 3.072892e+04 | 32155.544169 | 30727.230542 | 32.484207 | 38.561748 |

[39 行 x 6 列]

让我们比较一下哪些系数被归零了。

print(model_coefs.loc[model_coefs["coef_en_cv"] == 0])

| variable | coef_lr | coef_lasso | coef_ridge | coef_en | coef_en_cv |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 0 Intercept | 2.697159e-13 | 0.000000 | 0.000000 | 0.000000 | 0.0 |
| 1 NumUnits[T.Single attached] | 9.661755e+03 | 7765.482025 | 9659.413514 | 1342.291706 | -0.0 |
| 2 NumUnits[T.Single detached] | 8.345408e+03 | 7512.067593 | 8342.247690 | 168.728479 | 0.0 |
| 3 OwnRent[T.Outright] | 2.382740e+03 | 2431.710977 | 2381.429615 | 445.533238 | 0.0 |
| 4 OwnRent[T.Rented] | 2.260806e+03 | 604.186925 | 2259.526329 | -600.673747 | -0.0 |
| ... | ... | ... | ... | ... | ... |
| 31 NumBedrooms | 3.755708e+03 | 4447.892458 | 3755.521256 | 2073.910045 | 0.0 |
| 32 NumChildren | 9.524915e+03 | 6905.672216 | 9521.180875 | 2498.719581 | 0.0 |
| 33 NumPeople | -1.153672e+04 | -8777.265840 | -11533.098634 | -2562.412933 | 0.0 |
| 35 NumVehicles | 7.228920e+03 | 7724.681161 | 7228.542922 | 6059.776166 | 0.0 |
| 36 NumWorkers | 1.877535e+04 | 16911.035390 | 18773.079462 | 12247.547800 | 0.0 |

[36 行 x 6 列]

## 结论

正则化是一种用于防止数据过拟合的技术。它通过对添加到模型中的每个特征施加某种惩罚来实现这一目标。最终结果要么从模型中删除变量，要么减小模型的系数。这两种技术都试图不那么精确地拟合训练数据，但希望在使用未见过的数据时提供更好的预测。这些技术可以结合使用（如在弹性网络中所见），也可以通过交叉验证进行迭代和改进。

## 18 聚类

机器学习方法通常可以分为两大类模型：监督学习和无监督学习。到目前为止，我们一直在研究监督学习模型，因为我们使用目标变量 $y$ 或响应变量来训练模型。换句话说，在我们模型的训练数据中，我们知道“正确”的答案。无监督模型则是“正确”答案未知的建模技术。其中许多方法涉及聚类，主要的两种方法是 $k$-均值聚类和层次聚类。

### 18.1 $k$-均值

$k$-均值技术的工作原理是首先确定数据中存在多少个簇，即 $k$ 值。该算法在数据中随机选择 $k$ 个点，并计算每个数据点到最初选定的 $k$ 个点的距离。最接近每个 $k$ 簇的点被分配到同一个簇组中。然后，将每个簇的中心指定为新的簇质心。接着重复此过程，计算每个点到每个簇质心的距离，将其分配到一个簇，并选择新的质心。此算法重复进行，直到收敛为止。

关于 $k$-均值工作原理的优秀可视化$^1$和解释$^2$可以在互联网上找到。我们将使用葡萄酒数据作为 $k$-均值示例。

```python
import pandas as pd
wine = pd.read_csv('data/wine.csv')
```

我们将删除 Cultivar 列，因为它与数据中的实际簇相关性太强。

```python
wine = wine.drop('Cultivar', axis=1)

# note that the data values are all numeric
print(wine.columns)
```

```
Index(['Alcohol', 'Malic acid', 'Ash', 'Alcalinity of ash  ',
       'Magnesium', 'Total phenols', 'Flavanoids',
       'Nonflavanoid phenols', 'Proanthocyanins', 'Color intensity',
       'Hue', 'OD280/OD315 of diluted wines', 'Proline            '],
      dtype='object')
```

```python
print(wine.head())
```

```
   Alcohol  Malic acid   Ash  Alcalinity of ash  Magnesium
0    14.23        1.71  2.43                15.6        127
1    13.20        1.78  2.14                11.2        100
2    13.16        2.36  2.67                18.6        101
3    14.37        1.95  2.50                16.8        113
4    13.24        2.59  2.87                21.0        118

   Total phenols  Flavanoids  Nonflavanoid phenols  Proanthocyanins
0           2.80        3.06                  0.28             2.29
1           2.65        2.76                  0.26             1.28
2           2.80        3.24                  0.30             2.81
3           3.85        3.49                  0.24             2.18
4           2.80        2.69                  0.39             1.82

   Color intensity   Hue  OD280/OD315 of diluted wines
0            5.64  1.04                          3.92
1            4.38  1.05                          3.40
2            5.68  1.03                          3.17
3            7.80  0.86                          3.45
4            4.32  1.04                          2.93

   Proline
0     1065
1     1050
2     1185
3     1480
4      735
```

sklearn 有一个 $k$-均值算法的实现，称为 KMeans。这里我们将设置 $k = 3$，并使用数据集中的所有数据。

我们将创建 k=3 个簇，随机种子设为 42。你可以选择省略 random_state 参数或使用不同的值；42 将确保你的结果与书中打印的结果相同。

```python
from sklearn.cluster import KMeans
kmeans = KMeans(n_clusters=3, random_state=42).fit(wine.values)
```

这是我们的 kmeans 对象。

```python
print(kmeans)
```

```
KMeans(n_clusters=3, random_state=42)
```

我们可以看到，由于我们指定了三个簇，因此只有三个唯一的标签。

```python
import numpy as np
print(np.unique(kmeans.labels_, return_counts=True))
```

```
(array([0, 1, 2], dtype=int32), array([69, 47, 62]))
```

```python
kmeans_3 = pd.DataFrame(kmeans.labels_, columns=['cluster'])
print(kmeans_3)
```

```
    cluster
0         1
1         1
2         1
3         1
4         2
..      ...
173       2
174       2
175       2
176       2
177       0

[178 rows x 1 columns]
```

最后，我们可以可视化我们的簇。由于人类只能可视化三维空间的事物，我们需要减少数据的维度。我们的葡萄酒数据集有 13 列，我们需要将这个数字减少到三个，以便理解发生了什么。此外，由于我们试图在书中（一种非交互式媒介）绘制点，如果可能的话，我们应该将维度减少到两个。

### 18.1.1 使用 PCA 进行降维

主成分分析（PCA）是一种用于减少数据集维度的投影技术。它通过在数据中找到一个方差最大化的低维空间来工作。想象一个三维的点球体。PCA 本质上是用一束光穿过这些点，并在较低的二维平面上投下阴影。理想情况下，阴影会尽可能分散。虽然在 PCA 中相距较远的点可能无需担心，但在原始 3D 球体中相距较远的点，其光线穿过的方式可能导致投下的阴影彼此紧挨着。在解释彼此接近的点时要小心，因为这些点在原始空间中可能相距更远。

我们从 sklearn 导入 PCA。

```python
from sklearn.decomposition import PCA
```

我们告诉 PCA 我们希望将数据投影到多少个维度（即主成分）。这里我们将数据投影到两个成分。

```python
# project our data into 2 components
pca = PCA(n_components=2).fit(wine)
```

接下来，我们需要将数据转换到新空间，并将转换添加到数据集中。

```python
# transform our data into the new space
pca_trans = pca.transform(wine)

# give our projections a name
pca_trans_df = pd.DataFrame(pca_trans, columns=['pca1', 'pca2'])

# concatenate our data
kmeans_3 = pd.concat([kmeans_3, pca_trans_df], axis=1)

print(kmeans_3)
```

```
    cluster        pca1       pca2
0         1  318.562979  21.492131
1         1  303.097420  -5.364718
2         1  438.061133  -6.537309
3         1  733.240139   0.192729
4         2  -11.571428  18.489995
..      ...         ...        ...
173       2   -6.980211  -4.541137
174       2    3.131605   2.335191
175       2   88.458074  18.776285
176       2   93.456242  18.670819
177       0 -186.943190  -0.213331

[178 rows x 3 columns]
```

最后，我们可以绘制结果（图 18.1）。

```python
import seaborn as sns
import matplotlib.pyplot as plt

fig, ax = plt.subplots()

sns.scatterplot(
    x="pca1",
    y="pca2",
    data=kmeans_3,
    hue="cluster",
    ax=ax
)

plt.show()
```

![](img/6e628ac1c086fd818d183bb19f05be65_389_0.png)

现在我们已经看到 $k$-均值对葡萄酒数据做了什么，让我们重新加载原始数据集并保留我们删除的 Cultivar 列。

```python
wine_all = pd.read_csv('data/wine.csv')
print(wine_all.head())
```

| Cultivar | Alcohol | Malic acid | Ash | Alcalinity of ash | Magnesium | Total phenols | Flavanoids | Nonflavanoid phenols | Proanthocyanins | Color intensity | Hue |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1 | 14.23 | 1.71 | 2.43 | 15.6 | 127 | 2.80 | 3.06 | 0.28 | 2.29 | 5.64 | 1.04 |
| 1 | 1 | 13.20 | 1.78 | 2.14 | 11.2 | 100 | 2.65 | 2.76 | 0.26 | 1.28 | 4.38 | 1.05 |
| 2 | 1 | 13.16 | 2.36 | 2.67 | 18.6 | 101 | 2.80 | 3.24 | 0.30 | 2.81 | 5.68 | 1.03 |
| 3 | 1 | 14.37 | 1.95 | 2.50 | 16.8 | 113 | 3.85 | 3.49 | 0.24 | 2.18 | 7.80 | 0.86 |
| 4 | 1 | 13.24 | 2.59 | 2.87 | 21.0 | 118 | 2.80 | 2.69 | 0.39 | 1.82 | 4.32 | 1.04 |

| | OD280/OD315 of diluted wines | Proline |
|---|---|---|
| 0 | 3.92 | 1065 |
| 1 | 3.40 | 1050 |
| 2 | 3.17 | 1185 |
| 3 | 3.45 | 1480 |
| 4 | 2.93 | 735 |

我们将像之前一样对数据运行 PCA，并比较 PCA 的簇和 Cultivar 的变量。

```python
pca_all = PCA(n_components=2).fit(wine_all)
pca_all_trans = pca_all.transform(wine_all)
pca_all_trans_df = pd.DataFrame(
    pca_all_trans, columns=["pca_all_1", "pca_all_2"]
)

kmeans_3 = pd.concat(
    [kmeans_3, pca_all_trans_df, wine_all["Cultivar"]], axis=1
)
```

我们可以通过分面绘图来比较分组（图 18.2）。

```python
with sns.plotting_context(context="talk"):
    fig = sns.relplot(
        x="pca_all_1",
        y="pca_all_2",
        data=kmeans_3,
        row="cluster",
        col="Cultivar",
    )

fig.figure.set_tight_layout(True)
plt.show()
```

或者，我们可以查看交叉制表的频率计数。

```python
print(
    pd.crosstab(
        kmeans_3["cluster"], kmeans_3["Cultivar"], margins=True
    )
)
```

```
Cultivar   1   2   3  All
cluster
0           0  50  19   69
1          46   1   0   47
2          13  20  29   62
All        59  71  48  178
```

1. 可视化 $k$-均值：http://shabal.in/visuals.html
2. $k$-均值的可视化和解释：https://www.naftaliharris.com/blog/visualizing-k-means-clustering/

## 18.2 层次聚类

顾名思义，层次聚类旨在构建一个聚类层次结构。它可以通过自底向上（凝聚式）或自顶向下（分裂式）的方法来实现。
我们可以使用 `scipy` 库来执行这种类型的聚类。

```python
from scipy.cluster import hierarchy
```

我们将再次加载一个干净的葡萄酒数据集，并删除 `Cultivar` 列。

```python
wine = pd.read_csv('data/wine.csv')
wine = wine.drop('Cultivar', axis=1)
```

层次聚类算法有许多不同的公式。我们可以使用 `matplotlib` 来绘制结果。

```python
import matplotlib.pyplot as plt
```

下面我们将介绍几种聚类算法，它们的工作方式略有不同，但可能导致不同的结果。

-   完全连接：试图使聚类彼此尽可能相似
-   单连接：通过尽可能多地连接聚类来创建更松散、更紧密的聚类
-   平均连接和质心连接：介于完全连接和单连接之间的某种组合
-   Ward连接：最小化每个聚类内点之间的距离

### 18.2.1 完全连接聚类

使用完全连接算法的层次聚类如图18.3所示。

```python
wine_complete = hierarchy.complete(wine)
fig = plt.figure()
dn = hierarchy.dendrogram(wine_complete)
plt.show()
```

### 18.2.2 单连接聚类

使用单连接算法的层次聚类如图18.4所示。

```python
wine_single = hierarchy.single(wine)
fig = plt.figure()
dn = hierarchy.dendrogram(wine_single)
plt.show()
```

### 18.2.3 平均连接聚类

使用平均连接算法的层次聚类如图18.5所示。

```python
wine_average = hierarchy.average(wine)
fig = plt.figure()
dn = hierarchy.dendrogram(wine_average)
plt.show()
```

### 18.2.4 质心连接聚类

使用质心连接算法的层次聚类如图18.6所示。

```python
wine_centroid = hierarchy.centroid(wine)
fig = plt.figure()
dn = hierarchy.dendrogram(wine_centroid)
plt.show()
```

## 第18章 聚类

### 18.2.5 Ward连接聚类

使用Ward连接算法的层次聚类如图18.7所示。

```python
wine_ward = hierarchy.ward(wine)
fig = plt.figure()
dn = hierarchy.dendrogram(wine_ward)
plt.show()
```

图18.7 层次聚类：Ward连接

图18.8 手动设置层次聚类阈值

### 18.2.6 手动设置阈值

我们可以传入一个 `color_threshold` 值，根据特定阈值对组进行着色（图18.8）。默认情况下，`scipy` 使用默认的MATLAB值。

```python
wine_complete = hierarchy.complete(wine)
fig = plt.figure()
dn = hierarchy.dendrogram(
    wine_complete,
    # 默认MATLAB阈值
    color_threshold=0.7 * max(wine_complete[:,2]),
    above_threshold_color='y')
plt.show()
```

## 结论

当你试图发现数据集中的潜在结构时，你经常会使用无监督机器学习方法。k-Means和层次聚类是解决此问题的两种常用方法。关键在于调整你的模型，要么在k-Means中指定k值，要么在层次聚类中指定一个对你试图回答的问题有意义的阈值。
混合使用多种分析技术来解决问题也很常见。例如，你可能会使用无监督学习方法对数据进行聚类，然后将这些聚类作为特征用于另一种分析方法。

# 第五部分

## 结论

**第19章** Pandas之外的世界
**第20章** 独自前行是危险的！

如果你读到了本书的这一部分，感谢你的阅读，我希望你喜欢跟随本书学习Python数据处理的基本技能。

随着数据需求的增长，你可能会遇到Pandas的一些局限性。第19章为你指明了扩展和并行化Pandas的其他库。最后，第20章讨论了许多供你继续学习的额外资源。

# Pandas之外的世界

## 19.1 （科学）计算技术栈

当Jake VanderPlas¹在SciPy² 2015年主题演讲³中发表演讲时，他将演讲标题定为“技术栈的现状”。Jake描述了围绕Python核心语言发展的软件包社区是如何演变的。Python语言创建于1980年代。数值计算始于1995年，并最终在2006年演变为NumPy库。NumPy库是我们在本书中一直使用的Pandas Series对象的基础。核心绘图库Matplotlib创建于2002年，也用于Pandas的plot方法中。Pandas处理异构数据的能力允许分析师清理不同类型的数据，以便使用源自2000年SciPy包的scikits进行后续分析。

我们与Python交互的方式也取得了进展。2001年，IPython被创建出来，以提供与语言和shell更多的交互性。2012年，Jupyter项目为Python创建了交互式笔记本，这进一步巩固了该语言作为科学计算平台的地位，因为该工具提供了一种简单且高度可扩展的方式来进行文学编程等等。

然而，Python生态系统不仅仅包括这些库和工具。SymPy⁴是Python中一个功能齐全的计算机代数系统（CAS），可以对数学公式和方程进行符号操作。虽然Pandas非常适合处理矩形平面文件并支持层次索引，但xarray库⁵赋予了Python处理*n*维数组的能力。将Pandas视为一个二维数据框——即一个数组——给我们提供了一个*n*维数据框。这类数据在科学界经常遇到。

1. Jake VanderPlas: http://vanderplas.com/
2. SciPy会议: https://conference.scipy.org/
3. Jake的SciPy 2015主题演讲: https://speakerdeck.com/jakevdp/the-state-of-the-stack-scipy-2015-keynote
4. SymPy: https://www.sympy.org/
5. Xarray: http://xarray.pydata.org/

## 19.2 性能

“过早优化是万恶之源。”首先以能工作的方式编写Python代码，并得到可以测试的结果。如果速度不够快，那么你可以着手优化代码。SciPy生态系统中有使Python更快的库：cython和numba。

### 19.2.1 代码计时

附录V给出了使用Jupyter `%%timeit` 单元格魔法对代码进行计时的示例。这对于比较不同方法或实现可能很有帮助，但不一定能告诉你应该将精力集中在哪里。

### 19.2.2 代码分析

其他工具如cProfile⁶和snakevis⁷可以帮助你对整个脚本和代码块进行计时，并提供其执行的逐行分析。此外，snakevis附带了一个IPython snakevis扩展！

### 19.2.3 并发未来

有许多不同的库和框架可用于帮助扩展你的计算。`concurrent.futures`⁸允许你本质上将函数调用重写为内置的 `map` 函数。⁹

## 19.3 Dask

Dask是另一个面向处理大型数据集的库。¹⁰它允许你创建一个计算图，其中只有过时的计算需要重新计算。Dask还可以在你自己的（单台）机器上或跨集群中的多台机器并行化计算。它创建了一个系统，让你可以在笔记本电脑上编写代码，然后快速将代码扩展到更大的计算集群。Dask最棒的部分是其语法旨在模仿Pandas的语法，这反过来降低了学习使用该库的开销。

## 19.4 Siuba

R编程语言的tidyverse包集试图将数据处理管道中的每一步分解为单一步骤。这允许每一步被转换为单独的函数调用（即动词）。这类似于Pandas中的方法链。Siuba建立在Pandas库之上，并试图将Tidyverse动词移植到Pandas中。¹¹

6. cProfile: https://docs.python.org/3/library/profile.html#module-cProfile
7. Snakevis: https://jiffyclub.github.io/snakeviz/
8. concurrent.futures: https://docs.python.org/3/library/concurrent.futures.html
9. Python map(): https://docs.python.org/3/library/functions.html#map
10. Dask: https://www.dask.org/
11. Siuba文档: https://siuba.readthedocs.io

## 19.5 Ibis

Ibis 项目为表格数据提供了一个高级 API。¹² 其主要优势在于，它为用户提供了一种与数据库、Dask 和 Pandas 交互的一致方式。

## 19.6 Polars

Polars 是一个基于 Apache Arrow 构建的 Python（以及 Rust）数据框库。¹³ 其 API 类似于 Pandas，但严重依赖于方法调用。它还移除了 Pandas 的索引，本书为求简洁也避免了使用索引。Polars 文档包含一份值得查阅的用户指南：https://polars.github.io/polars-book

## 19.7 PyJanitor

pyjanitor 是一个 Python 库，它通过提供额外的数据框方法来扩展 Pandas DataFrame 对象，使数据处理变得稍微容易一些。¹⁴ 它模仿了 R 包 janitor，并为常见的数据处理步骤提供了许多便捷的方法。

## 19.8 Pandera

数据处理的许多步骤都涉及检查和验证数据。pandera 为你提供了一种测试数据的机制。¹⁵ 例如，你可以用它来确保特定列具有有效的值。pandera 提供的工具允许你在建模数据并从中得出结论之前检查数据，并在数据不满足假设时使代码失败。

## 19.9 机器学习

本书旨在为数据科学流程的所有部分奠定基础。要完全包罗万象并涵盖数据科学家可能需要的一切是很难的。像 XGBoost 这样的机器学习方法因其能够处理各种数据集并在预测任务中表现出色而变得极其流行。¹⁶ 我们在第 13.4 节中稍微提到了 scikit-learn 管道。¹⁷

## 第 19 章 Pandas 之外的世界

要在生产环境中使用这些机器学习模型，我们需要能够维护、版本控制、部署和监控它们。这就是 MLOps（机器学习运维）发挥作用的地方，而像 vetiver 这样的工具可以提供帮助。¹⁸

## 19.10 发布

本书是使用名为 Quarto 的出版系统编写的。¹⁹ 这使你能够进行“文学化编程”，即可以将散文文本与代码和代码输出混合在一起。我喜欢 Quarto 的原因是它是一个单一的程序，让我可以编写报告、书籍、网站、演示文稿等。它还允许我同时使用 R 和 Python 工作，本书在附录 Z 中也这样做了。

JupyterBook 是另一个文学化编程平台，它基于 Jupyter Notebooks 来创建书籍格式。²⁰

## 19.11 仪表板

多年来，已经为 Python 创建了许多仪表板库。Dash、²¹ Streamlit、²² Panel、²³ 和 Voilà²⁴ 是其中一些。我个人在 R 生态系统中完成了大量数据科学结果的沟通工作，因此我很高兴在撰写本文时 Shiny for Python²⁵ 最近被宣布，因为它与我已知的工具相似。所有仪表板平台都有其优缺点，并且在学习曲线、可扩展性和灵活性方面存在权衡。

## 结论

Pandas 是 Python 中一个流行的数据科学库。它的普遍性使其成为在 Python 中处理数据时的首选库。然而，它可能无法满足每个人的需求，这就是为什么构建了如此多其他库来与 Pandas 并行或扩展它。本书主要围绕 Pandas 作为工具，帮助你思考数据处理，并为你探索其他数据框库奠定基础。

请留意本书附带的免费发布的额外章节。本书这部分提到的许多库将在网上进行扩展和发布。

## # 独行危险！

请牢记这个建议！学习一门语言的最佳方式之一是与他人一起解决问题。例如，在结对编程中，两个人一起编程。或者，一个人打字，另一个人讲解代码。这允许两双眼睛审视代码，改善两位同事之间的沟通，并赋予一种主人翁感。这些共享编程技术都有助于产生更高质量的代码，并使编程变得有趣，这意味着你更有可能通过更频繁地实践来提高。

### 20.1 本地聚会

许多城市都有聚会文化，人们可以找到共同的爱好或话题，并有一个“聚会”的地方。¹ 存在专门针对 Python 的聚会，但参加其他专注于数据清理、可视化或机器学习的聚会也值得。即使是其他语言的聚会也可能有所帮助。你越多地接触社区和领域，就越能与自己的工作建立联系。

如果你所在的城市没有聚会，那就创建一个！你可以从朋友和感兴趣的人开始，并开始定期举办聚会和交谈。保持趣味性。在酒吧谈论感兴趣的话题。同样，一件事越有趣，你就越有可能去做。

自 COVID-19 大流行以来，许多聚会已转向虚拟+线上模式，混合形式的聚会正成为常态。

### 20.2 会议

会议是了解最新库和技术的好方法。你还可以结识新朋友以及库维护者。许多会议赞助“冲刺日”，在此期间鼓励人们处理代码并为库做出贡献。这是了解库本身、提高编程技能以及为社区做出贡献的好方法。

## 第 20 章 独行危险！

PyCon 是主要的 Python 会议。² 它涵盖了整个 Python 生态系统的主题，例如用于 Web 开发的 Django³ 和 Flask⁴。这些会议的演讲通常会被录制并免费提供。⁵ SciPy⁶ 和 EuroSciPy⁷ 会议更侧重于 Python 的科学和分析栈方面。过去几年我参加了 SciPy 会议，我可以向你保证，教程涵盖了广泛的主题。查看会议教程和演讲的最佳方式是找到会议各自的 YouTube 页面。

AnacondaCon 是一个较新的会议，同样有视频在线发布。⁸ Jupyter 也举办自己的会议。Jupyter Days 和 JupyterCon 有视频，你可以在 Jupyter 主博客上听到下一次会议的时间。⁹ 最后，支持许多开源项目的非营利组织 PyData 赞助会议并提供视频。¹⁰

### 20.3 Carpentries

Carpentries 是一个非营利组织，旨在向研究人员教授所有编程和数据技能。这是我开始数据科学教育的地方。Software-Carpentry、Data Carpentry 和 Library Carpentry 是 The Carpentries 旗下的姐妹组织。

Carpentries 在分享其课程材料方面做得非常出色。如果你需要学习或教学的资源，我强烈推荐 The Carpentries 的材料：https://carpentries.org/workshops-curricula/。

### 20.4 播客

数据科学相关的播客有很多。以下是我听的一些（不分先后）：

- Vanishing Gradients: https://vanishinggradients.fireside.fm/
- Data Skeptic: https://dataskeptic.com/
- Talk Python to Me: https://talkpython.fm/
- Python Bytes: https://pythonbytes.fm/
- Super Data Science: https://www.superdatascience.com/podcast
- Shiny Developer Series: https://shinydevseries.com/
- R Weekly Highlights: https://rweekly.fireside.fm/
- Not So Standard Deviations: https://nssdeviations.com/
- Partially Derivative (已停更): http://partiallyderivative.com/

---

**脚注**

12. Ibis 项目: https://ibis-project.org
13. Polars 库: https://www.pola.rs/
14. pyjanitor 文档: https://pyjanitor-devs.github.io/pyjanitor/
15. pandera 文档: https://pandera.readthedocs.io/
16. XGBoost: https://xgboost.readthedocs.io/
17. scikit-learn 管道: https://scikit-learn.org/stable/modules/generated/sklearn.pipeline.Pipeline.html
18. Vetiver: https://vetiver.rstudio.com/
19. Quarto: https://quarto.org/docs/books
20. JupyterBook: https://jupyterbook.org/
21. Dash: https://plotly.com/dash/
22. Streamlit: https://streamlit.io/
23. Panel: https://panel.holoviz.org/
24. Voilà: https://voila.readthedocs.io
25. Shiny for Python: https://shiny.rstudio.com/py/
1. Meetup: https://www.meetup.com/
2. PyCon 会议: https://us.pycon.org
3. Django: www.djangoproject.com
4. Flask: https://flask.palletsprojects.com
5. Python 2017 演讲: www.youtube.com/channel/UCrJhliKNQ8g0qoE_zvL8eVg
6. SciPy 会议: https://conference.scipy.org
7. EuroSciPy 会议: https://www.euroscipy.org/
8. AnacondaCon 会议: https://anacondacon.io/
9. JupyterCon 会议 https://jupytercon.com/
10. PyData: https://pydata.org/

## 20.5 其他资源

与其在书中尝试创建一个Python资源列表，我启动了一个名为“Python大全”的项目，旨在与“R大全”相呼应。这些资源旨在将大量免费资源整合到一个页面中。我希望这些资源能帮助你在未来的数据科学之旅中有所裨益。

- https://www.bigbookofpython.com/
- https://www.bigbookofr.com/

## 结语

本书旨在为你提供一个坚实的基础，以便你进一步学习Pandas及其相关库。请务必查看本书的配套GitHub仓库以获取更新和额外资源：https://github.com/chendaniely/pandas_for_everyone。

# 第六部分

# 附录

- **附录A** 概念图
- **附录B** 安装与设置
- **附录C** 命令行
- **附录D** 项目模板
- **附录E** 使用Python
- **附录F** 工作目录
- **附录G** 环境
- **附录H** 安装包
- **附录I** 导入库
- **附录J** 代码风格
- **附录K** 容器：列表、元组和字典
- **附录L** 切片值
- **附录M** 循环
- **附录N** 推导式
- **附录O** 函数
- **附录P** 范围与生成器
- **附录Q** 多重赋值
- **附录R** Numpy ndarray
- **附录S** 类
- **附录T** SettingwithCopyWarning
- **附录U** 方法链
- **附录V** 代码计时
- **附录W** 字符串格式化
- **附录X** 条件语句（if-elif-else）
- **附录Y** 纽约ACS逻辑回归示例
- **附录Z** 在R中复现结果

### A

# 概念图

![](img/6e628ac1c086fd818d183bb19f05be65_409_0.png)

图A.1 Pandas DataFrame基础概念图

# 附录A 概念图

![](img/6e628ac1c086fd818d183bb19f05be65_410_0.png)

图A.2 Pandas数据结构基础概念图

![](img/6e628ac1c086fd818d183bb19f05be65_411_0.png)

图A.3 绘图基础概念图

# 附录A 概念图

![](img/6e628ac1c086fd818d183bb19f05be65_412_0.png)

图A.4 整洁数据概念图

![](img/6e628ac1c086fd818d183bb19f05be65_412_1.png)

图A.5 Apply函数概念图

# 安装与设置

## B.1 安装Python

由于Software-Carpentry一直使用Anaconda发行版，我将在本附录的安装说明中使用它。你也可以在这里找到Python的通用工作坊模板安装说明：
https://carpentries.github.io/workshop-template/#python

### B.1.1 Anaconda

在大多数情况下，Anaconda主要下载网站上列出的说明将与本书中列出的相同。¹ 你也可以查看Anaconda安装文档。² 请务必使用Python 3版本。如果你还需要Python 2，请按照附录F中关于创建Python环境的说明操作。

#### B.1.1.1 Windows

使用Windows安装程序安装Anaconda，采用所有默认设置。确保勾选**Add Anaconda to my PATH environment variable**（将Anaconda添加到我的PATH环境变量）复选框。

#### B.1.1.2 Mac

使用Mac安装程序安装Anaconda，采用所有默认设置。

#### B.1.1.3 Linux

在Linux上安装涉及下载.sh文件并从命令行运行它。你可以通过导航到Anaconda下载网站并下载.sh文件来完成此操作。或者，如果你在服务器上，例如，可以使用wget命令。假设.sh文件在你的Downloads文件夹中：

```
cd ~/Downloads
bash Anaconda3-*.sh # 你的版本号会有所不同
```

> 请注意，到本书出版时，Anaconda的版本可能会有所不同。保持默认选项是一个不错的选择。当安装过程要求你阅读许可协议时，你可以按q退出或输入yes接受。

1. https://www.anaconda.com/products/distribution
2. https://docs.continuum.io/anaconda/install/

# 附录B 安装与设置

当安装程序询问是否要将Anaconda添加到**PATH**时，输入**yes**。这将使Anaconda成为系统上的默认Python发行版。
完成后，关闭当前终端窗口。之后任何新的终端窗口都将默认使用Anaconda Python发行版。

### B.1.2 Miniconda

Anaconda是一个很大的下载包，因为它预装了许多包和依赖项。Miniconda是完整Anaconda发行版的替代品。它只安装了Python，所有其他包都需要手动安装。

### B.1.3 卸载Anaconda或Miniconda

由于Anaconda会在你的主目录中创建一个Anaconda3文件夹，删除此文件夹将完全移除与Anaconda相关的所有内容。这是我使用Anaconda最喜欢的功能之一。如果我安装了一个有问题的Python包，我可以通过删除Anaconda3文件夹将一切重置回“正常”状态。
对于Miniconda，你将有一个miniconda3文件夹。

### B.1.4 Pyenv

Pyenv是一个让你管理不同Python版本的工具。它还有一个插件，可以让你管理包环境。Pyenv相对于conda的优势在于，它与其他Python之外的工具配合得更好，因为它*只*管理Python版本。
以下是一些安装、设置和使用pyenv的资源

- Posit, PBC（前身为RStudio, PBC）有一个关于Pyenv的最小可行Python设置说明：https://solutions.rstudio.com/python/minimum-viable-python/
- Calvin Hendryx-Parker在PyCon 2022上做了一个关于*引导你的本地Python环境*的精彩演讲，介绍了使用pyenv-virtualenv插件进行Pyenv设置：https://www.youtube.com/watch?v=-YEUFGEHWgQ
- Real Python *使用pyenv管理多个Python版本*：https://realpython.com/intro-to-pyenv/

主要缺点是Pyenv插件在Windows上不受支持。这意味着非常有用的pyenv-virtualenv插件无法使用。因此，如果你想走Pyenv路线，我建议你研究一下Pipenv用于虚拟环境管理，并使用Pyenv进行Python版本管理。这样，你就有了一个与操作系统无关的设置。

## B.2 安装Python包

有关如何安装本书编码所需的包，请参见附录H。如果你使用的是Anaconda（或使用conda的衍生版本）以外的Python设置，你需要将conda install命令替换为pip install。

## B.3 下载本书数据

你可以通过访问本书的仓库并下载仓库的ZIP文件来下载本书的数据集。

本书的仓库可以在这里找到：
https://github.com/chendaniely/pandas_for_everyone

你可以通过访问主仓库页面，然后点击Code > Download ZIP（图B.1）来完成此操作。

![](img/6e628ac1c086fd818d183bb19f05be65_415_0.png)

图B.1 点击Code > Download ZIP以下载本书的数据集。你也可以尝试直接下载ZIP文件的URL：
https://github.com/chendaniely/pandas_for_everyone/archive/refs/heads/master.zip

这将下载仓库中的所有内容，并提供一个文件夹，你可以在其中放置你的Python脚本或笔记本。你也可以从仓库中复制data文件夹并将其放入你选择的文件夹中。GitHub仓库上的说明将根据需要进行更新，以方便下载本书的数据。

# 命令行

熟悉命令行会大有裨益。我的主要建议是学习Software-Carpentry的Unix Shell课程。¹ “导航文件和目录”这一课（即课程）可能是本书最重要的课程，但当你从命令行运行Python代码时，学习“Shell脚本”也很重要。

由于本书主要是一本关于Pandas的Python书，我无法涵盖学习Unix Shell的所有主题。我想在本附录中传达的主要要点是“工作目录”的概念。

## C.1 安装

很可能，如果你使用的是Mac或Linux系统，你已经可以访问Bash Shell。默认情况下，Windows没有安装它。

### C.1.1 Windows

在Windows中，最好的安装方法是按照Software-Carpentry的Bash Shell说明操作。² 你将安装Git for Windows，³ 它也将提供Bash Shell。

如果你不想使用Git for Windows，Anaconda也自带了Anaconda Prompt，你可以用它从命令行运行Python代码。这里唯一的区别是Anaconda Prompt将使用Windows命令行命令，而不是Mac或Linux系统上的类UNIX命令。然而，从命令行运行Python脚本是相同的。

### C.1.2 Mac

你可以在`Applications / Utilities`中找到Terminal应用程序。也就是说，在你的主应用程序文件夹中，会有一个名为`Utilities`的文件夹，你可以在其中找到`Terminal`。

iTerm2是默认Mac Terminal应用程序的一个流行替代品。⁴

1. https://swcarpentry.github.io/shell-novice/
2. https://carpentries.github.io/workshop-template/#shell
3. https://gitforwindows.org/
4. https://iterm2.com/

## C.1.3 Linux

在Linux系统中，终端和bash默认已设置好。

## C.2 基础知识

至少，你应该了解以下命令：

-   你当前在文件系统中的位置（Windows、Mac、Linux：`pwd`）
-   列出当前所在文件夹的内容（Windows：`dir`，Mac、Linux：`ls`）
-   切换到不同的文件夹（`cd <文件夹名>`）
-   运行Python脚本（Windows、Mac、Linux：`python <python脚本>.py`）

另一个有用的“命令”是`..`（两个点），它指的是你当前所在位置的父文件夹（Windows、Mac、Linux：`pwd`）。

## 项目模板

将所有数据、代码和输出放在同一个文件夹中非常简单方便。然而，这种便利性会被杂乱项目文件夹的缺点所抵消。也就是说，将所有内容放入单个文件夹很容易导致你的计算机上出现一个包含数十或数百个文件的文件夹，这不仅会让他人，也会让你自己感到难以管理和困惑。

至少，我建议为任何分析项目采用以下文件夹结构：

```
my_project/
|
|- data/
|
|- analysis/
|
+- output/
```

我将所有数据集放在data文件夹中，为分析编写的任何代码放在analysis文件夹中（有时我会将其命名为code或src），最后将清理后的数据集或其他输出（如图表）放在output文件夹中。你可以根据需要调整这个通用的文件夹结构。

这里有一篇论文参考，进一步讨论了相关理论：

> Noble WS. (2009). “A Quick Guide to Organizing Computational Biology Projects.” *PLoS Comput Biol* 5(7): e1000424. https://doi.org/10.1371/journal.pcbi.1000424

## E 使用Python

使用Python有许多不同的方式。“最简单”的方式是使用文本编辑器和终端。然而，像IPython和Jupyter这样的项目已经增强了Python的REPL（读取-求值-打印-循环）接口，使其成为数据分析和科学Python社区的标准接口之一。

### E.1 命令行和文本编辑器

要从命令行和文本编辑器使用Python，你需要一个纯文本编辑器和一个终端。虽然任何纯文本编辑器都可以工作，但一个“好的”编辑器会具备Python功能，如语法高亮和自动补全。如今，VSCode已成为一个流行的文本编辑器，它拥有良好的Python支持扩展：https://code.visualstudio.com/

如果你使用Windows，请注意不要过多使用默认的记事本应用程序进行编辑，特别是如果你计划与其他操作系统的用户协作。记事本中的行尾符与Windows和*nix机器（Linux和Mac）上的不同。如果你打开一个Python文件，发现缩进和换行显示不正确，这很可能是因为Windows对文件换行符的解释方式造成的。

当你在文本编辑器中工作时，你所有的Python代码都将保存在.py脚本中。你可以通过从命令行执行它来运行该脚本。例如，如果你的脚本名称是my_script.py，你可以使用以下命令逐行执行脚本中的所有代码：

```
python my_script.py
```

有关从命令行运行Python脚本的更多信息，请参见附录C和附录F。

### E.2 Python和IPython

在Windows下，Anaconda会提供一个“Anaconda命令提示符”应用程序。这就像常规的Windows命令提示符，但配置为使用Anaconda Python发行版。在此处输入python或ipython将分别打开python或ipython命令提示符。

对于OSX和Linux，你可以在终端中输入相应的命令来运行python或ipython命令提示符。

python和ipython命令提示符之间有一些区别。常规的python提示符只接受Python命令，而ipython提示符提供了一些有用的额外命令，你可以输入这些命令来增强你的Python体验。我个人建议使用ipython提示符。

你可以直接在任一提示符中输入Python命令，也可以将代码保存到文件中，然后将命令复制/粘贴到提示符中来运行你的代码。

### E.3 Jupyter

你可以在命令提示符中运行jupyter notebook或jupyter lab，而不是运行python或ipython来运行Python。这将在Web浏览器中打开另一个Python接口。尽管打开了Web浏览器，但它实际上不需要任何互联网连接来运行，也不会通过互联网发送任何信息。

jupyter notebook将在你计算机上的某个位置打开。你可以通过点击右上角的“New”按钮并选择“python”来创建一个新的笔记本。这将打开一个“笔记本”，你可以在其中输入你的python命令。每个单元格提供了一个输入代码的位置，你可以使用“Cell”菜单栏中的命令来运行该单元格。或者，你可以按Shift + Enter来运行单元格并在其下方创建一个新单元格，或者按Ctrl + Enter仅运行该单元格。

笔记本的一个特别有用之处在于能够将你的Python代码、其输出和普通散文文本交织在一起。类似于本书中呈现文本、代码和输出的方式。

要更改单元格类型，请确保你已选中该单元格。然后，在菜单栏下方的右上角，点击一个显示“Code”的下拉菜单。如果你将其更改为“Markdown”，你可以编写非Python代码的普通散文文本来帮助解释你的结果，或记录关于你的代码正在做什么的笔记。

### E.4 集成开发环境（IDE）

Anaconda附带一个名为Spyder的IDE。熟悉Matlab或RStudio的人可能会因为能够使用类似的界面而感到安心。

其他IDE包括以下：

-   nteract: https://nteract.io/
-   PyCharm: https://www.jetbrains.com/pycharm/
-   VSCode: https://code.visualstudio.com/

我建议探索使用Python的各种方式，看看哪种最适合你。IPython/脚本、Jupyter notebook和Spyder随Anaconda预装，因此它们是最容易获得的，但其他IDE可能更适合你的特定情况。

## 工作目录

在附录C、附录D和附录E的基础上，本附录涵盖工作目录，特别是当你使用项目模板（附录D）时。

工作目录只是告诉程序基础或参考位置在哪里。通常将你所有的代码、数据、输出、图表和其他项目文件都放在同一个文件夹中，因为这意味着工作目录很容易确定。然而，正如附录D中提到的，这种做法很容易导致文件夹杂乱。

我们喜欢完全文档化的项目模板，它们告诉我们在哪里以及如何运行我们的脚本。通过这种方法，我们所有的脚本都有一个可预测且一致的工作目录。

有几种方法可以确定你当前的工作目录。如果你使用的是IPython，那么你可以在IPython提示符中输入pwd，它将返回你当前工作目录的文件夹路径。如果你使用的是Jupyter notebook，此方法也适用。

如果你直接在命令行中将Python代码作为脚本执行，那么工作目录是你在Windows上运行cd后的输出（注意命令后没有其他内容），以及在OSX和Linux上运行pwd后的输出。

以下是一个工作目录如何影响你的代码的示例。假设你有以下项目结构，其中当前工作目录用星号（*）表示。

```
my_project/
|
|- data/
|   |
|   + data.csv
|
|- src/ *
|   |
|   + script.py
|
+- output/
```

如果你的script.py想要从data文件夹中读取数据集，它需要执行类似`data = pd.read_csv('../data/data.csv')`的操作。注意，因为当前工作目录在src文件夹中，要导航到data.csv，你需要向上一级`..`到my_project文件夹，然后向下进入data文件夹才能到达你的

## 附录 F 工作目录

数据集。这样做的好处是，你可以通过输入 `python script.py` 来运行你的代码，尽管这可能会导致本附录后面讨论的一些问题。

让我们使用一个不同的工作目录：

```
my_project/ *
    |
    |- data/
    |    |
    |    + data.csv
    |
    |- src/
    |    |
    |    + script.py
    |
    +- output/
```

现在工作目录位于顶层，`script.py` 可以通过命令 `data = pd.read_csv('data/data.csv')` 来引用数据集。请注意，你不再需要向上一级目录来引用你的数据。然而，现在如果你想运行代码，你必须这样引用文件：`python src/script.py`。这可能有些麻烦，但它允许你创建任意数量的子文件夹，并且数据和输出在所有文件中的引用方式将始终一致。

这也意味着你作为用户，只有一个且唯一的工作目录来执行此项目中的任何脚本。

## 附录 G 环境

使用环境是处理不同版本的 Python 和/或软件包的好方法。它还提供了一个隔离的环境来安装所有内容，这样如果出现问题，它不会影响系统的其余部分。当你需要在不同项目中安装不同版本的软件包时，Python 环境特别方便。你还可以使用环境来查看所有软件包依赖项。

### G.1 Conda 环境

Anaconda Python 发行版附带了 conda。在这种情况下，“入门”指南是一个有用的资源。¹ 如果你安装了带有 Python 3 的 Anaconda（附录 B），本附录将向你展示如何创建一个单独的环境，其中包含不同版本的 Python。如果我们在命令行中运行 `python`，我们将从 Python 3.9 开始。你的具体版本将与本书中显示的版本不同。

```
% python
Python 3.9.12 (main, Jun  1 2022, 06:34:44)
[Clang 12.0.0 ] :: Anaconda, Inc. on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

要创建一个新环境，我们从命令行运行 `conda` 命令。我们在 conda 中使用 `create` 命令，并为环境指定一个 `--name`。这里我们将我们的 Python 环境命名为 `py38`。默认情况下，系统将创建一个 Python 3.9 环境，因此我们必须用 `python=3.8` 指定我们的 Python 版本。

```
# 在 (bash) 终端中输入此命令，而不是在 python 中
conda create -n py38 python=3.8
```

运行命令后，你将看到以下输出。

```
Collecting package metadata (current_repodata.json): done
Solving environment: done
```

1. https://conda.io/projects/conda/en/latest/user-guide/getting-started.html

## Package Plan

environment location: /Users/danielchen/anaconda3/envs/py38

added / updated specs:
- python=3.8

The following packages will be downloaded:

| package | build | size |
| --- | --- | --- |
| ca-certificates-2022.07.19 | hca03da5_0 | 124 KB |
| certifi-2022.6.15 | py38hca03da5_0 | 153 KB |
| libffi-3.4.2 | hc377ac9_4 | 106 KB |
| ncurses-6.3 | h1a28f6b_3 | 866 KB |
| openssl-1.1.1q | h1a28f6b_0 | 2.2 MB |
| pip-22.1.2 | py38hca03da5_0 | 2.5 MB |
| python-3.8.13 | hbdb9e5c_0 | 10.6 MB |
| setuptools-63.4.1 | py38hca03da5_0 | 1.1 MB |
| sqlite-3.39.2 | h1058600_0 | 1.1 MB |
| Total: | | 18.6 MB |

The following NEW packages will be INSTALLED:

- ca-certificates pkgs/main/osx-arm64::ca-certificates-2022.07.19-hca03da5_0
- certifi pkgs/main/osx-arm64::certifi-2022.6.15-py38hca03da5_0
- libcxx pkgs/main/osx-arm64::libcxx-12.0.0-hf6beb65_1
- libffi pkgs/main/osx-arm64::libffi-3.4.2-hc377ac9_4
- ncurses pkgs/main/osx-arm64::ncurses-6.3-h1a28f6b_3
- openssl pkgs/main/osx-arm64::openssl-1.1.1q-h1a28f6b_0
- pip pkgs/main/osx-arm64::pip-22.1.2-py38hca03da5_0
- python pkgs/main/osx-arm64::python-3.8.13-hbdb9e5c_0
- readline pkgs/main/osx-arm64::readline-8.1.2-h1a28f6b_1
- setuptools pkgs/main/osx-arm64::setuptools-63.4.1-py38hca03da5_0
- sqlite pkgs/main/osx-arm64::sqlite-3.39.2-h1058600_0
- tk pkgs/main/osx-arm64::tk-8.6.12-hb8d0fd4_0
- wheel pkgs/main/noarch::wheel-0.37.1-pyhd3eb1b0_0
- xz pkgs/main/osx-arm64::xz-5.2.5-h1a28f6b_1
- zlib pkgs/main/osx-arm64::zlib-1.2.12-h5a0b063_2

Proceed ([y]/n)? y

Downloading and Extracting Packages
certifi-2022.6.15 | 153 KB | #################### | 100%
python-3.8.13 | 10.6 MB | #################### | 100%
openssl-1.1.1q | 2.2 MB | #################### | 100%
setuptools-63.4.1 | 1.1 MB | ############################ | 100%
ca-certificates-2022 | 124 KB | ############################ | 100%
pip-22.1.2 | 2.5 MB | ############################ | 100%
sqlite-3.39.2 | 1.1 MB | ############################ | 100%
ncurses-6.3 | 866 KB | ############################ | 100%
libffi-3.4.2 | 106 KB | ############################ | 100%
Preparing transaction: done
Verifying transaction: done
Executing transaction: done
#
# To activate this environment, use
#
# $ conda activate py38
#
# To deactivate an active environment, use
#
# $ conda deactivate
```

输出的最后几行告诉你如何使用新创建的环境。如果我们现在从命令行运行 `conda activate py38`，我们的提示符前面将加上环境名称。如果我们在终端中运行 `python` 来启动 Python，你将看到现在使用的是不同版本的 Python。

```
% python

Python 3.8.13 (default, Mar 28 2022, 06:13:39) 
[Clang 12.0.0 ] :: Anaconda, Inc. on darwin
Type "help", "copyright", "credits" or "license" for more information.
```

要删除一个环境，请导航到你的 `anaconda3` 文件夹。那里一个名为 `envs` 的文件夹存储了你所有的环境。在这个例子中，如果我们删除 `envs` 中的 `py38` 文件夹，就好像我们从未创建过该环境一样，它将被移除。

在给定的环境中，我们安装的任何软件包或库（附录 H）都将特定于该特定环境。因此，我们不仅可以拥有不同环境之间的不同 Python 版本，还可以拥有不同版本的库。你也可以为本书创建一个单独的 Python 环境（`p4e` 代表 "Pandas for Everyone"）。

```
conda create --name p4e python=3
```

你可以按照附录 H 中的说明安装所需的库。

### G.2 Pyenv + Pipenv

Calvin Hendryx-Parker 在 PyCon 2022 上做了一个关于 *Bootstrapping Your Local Python Environment* 的精彩演讲，其中介绍了使用 pyenv-virtualenv 插件进行 Pyenv 设置：https://www.youtube.com/watch?v=-YEUFgFHwgQ

*Hitchhiker's Guide to Python* 和 *Real Python* 也有关于使用 Pipenv 进行虚拟环境的资源：

- https://docs.python-guide.org/dev/virtualenvs/#virtualenvironments-ref
- https://realpython.com/pipenv-guide/

## 安装软件包

有时你必须安装一个未随你的发行版附带的 Python 软件包。如果你使用 Anaconda 安装了 Python，那么你将拥有一个名为 conda 的包管理器。

conda 在过去几年中因其能够安装需要非 Python 依赖项的 Python 软件包而广受欢迎。你可能听说过其他包管理器，例如 pip。

本书使用了一些需要安装的软件包。如果你安装了整个 Anaconda 发行版，那么像 Pandas 这样的库已经安装好了。但重新安装一个库也没有坏处。请查看随附的仓库¹ 以获取安装本书相关库的所有命令。

我们可以使用 conda 来安装 Python 库。如果你为本书创建了一个单独的环境（附录 G），那么你可以 `conda activate p4e` 进入 "Pandas for Everyone" 环境。

conda 的默认仓库由 Anaconda, Inc（前身为 Continuum Analytics）维护。我们可以使用 conda 安装 pandas 包。

```
# 在你的终端中输入，而不是在 Python 中
conda install pandas
```

对于某些未在默认通道中列出的软件包，或者如果默认通道没有软件包的最新版本，我们可以使用社区维护的 conda-forge 通道。²

```
conda install -c conda-forge pandas
```

最后，如果软件包未在 conda 中列出，你也可以使用 pip 来安装软件包。

```
pip install pandas
```

1. https://github.com/chendaniely/pandas_for_everyone
2. https://conda-forge.org/

例如，要安装本书中使用的所有库，你可以运行以下命令：

```
conda install -c conda-forge pandas matplotlib pyarrow openpyxl \
    seaborn numba regex pandas-datareader statsmodels scikit-learn \
    arrow lifelines
```

同样，建议查阅随附的代码仓库以获取最新的安装和设置说明。

## H.1 更新包

你可以使用以下命令更新 conda 本身：

```
conda update conda
```

运行此命令以更新给定 conda 环境中的所有包：

```
conda update --all
```

## 导入库

库以一种有组织且打包的方式提供额外功能。本书中我们主要使用 Pandas 库，但有时我们也会导入其他库。你将看到许多不同的导入库的方式。最基本的方式是直接按库名导入。

```
import pandas
```

当我们导入一个库时，可以在 Pandas 中使用点号表示法来调用其函数。

```
print(pandas.read_csv('data/concat_1.csv'))
```

```
   A  B  C  D
0  a0 b0 c0 d0
1  a1 b1 c1 d1
2  a2 b2 c2 d2
3  a3 b3 c3 d3
```

Python 为我们提供了一种为库创建别名的方式。这允许我们使用缩写来代替较长的库名。为此，我们在 `as` 语句后指定别名。

```
import pandas as pd
```

现在，我们不再使用 `pandas` 来引用该库，而是可以使用我们的缩写 `pd`。

```
print(pd.read_csv('data/concat_1.csv'))
```

```
   A  B  C  D
0  a0 b0 c0 d0
1  a1 b1 c1 d1
2  a2 b2 c2 d2
3  a3 b3 c3 d3
```

有时，如果只需要库中的少数几个函数，我们可以直接导入它们。

```
from pandas import read_csv
```

这将允许我们直接使用 read_csv() 函数，而无需指定其来源库。

```
print(read_csv('data/concat_1.csv'))
```

| | A | B | C | D |
|---|---|---|---|---|
| 0 | a0 | b0 | c0 | d0 |
| 1 | a1 | b1 | c1 | d1 |
| 2 | a2 | b2 | c2 | d2 |
| 3 | a3 | b3 | c3 | d3 |

最后，有一种方法允许用户将库的所有函数直接导入到命名空间中。

```
from pandas import *
from numpy import *
from scipy import *
```

不推荐使用此方法，因为库包含许多函数，一个函数可能会覆盖现有函数。例如，如果我们从 numpy 和 scipy 导入所有函数，那么使用哪个 mean() 函数呢？这就不如明确使用 numpy.mean() 和 scipy.mean() 那样清晰了。

## 代码风格

Python 增强提案 8 (PEP8) 讨论了官方的 Python 代码风格指南：https://peps.python.org/pep-0008/。

通读风格指南是学习一门语言语法的好方法。只需记住，你不需要严格遵守每一条规则。

像 Black¹ 这样的工具已经为 Python 创建，因此你的代码可以自动格式化。这很有用，你可以让工具为你进行格式化，从而减少你需要担心的事情。

在撰写本书时，我使用了在线的 black playground 来格式化部分代码：https://black.vercel.app/。并非书中的每一段代码都遵循 PEP8 或 Black。有时，代码会添加额外的换行以强调正在教授的代码。

### J.1 代码中的换行

编写分析代码有时确实会变得非常宽。本书中的一个额外约束是，代码需要比 PEP8 规则要求的更窄。

有两种方法可以拆分过宽的代码行。

1.  在行尾使用 \ 告诉 Python 代码在下一行继续
2.  将整个语句包裹在一对圆括号 ( ) 中

让我们使用第 4.3 节中的示例。

```
import pandas as pd
weather = pd.read_csv('data/weather.csv')
```

整理数据集的第一步是调用 .melt() 方法。

```
# 这行代码很宽，会超出页面
weather_melt = weather.melt(id_vars=["id", "year", "month", "element"],
var_name="day", value_name="temp")
```

¹ https://github.com/psf/black

这最终会成为一行很宽的代码。因此，我们可以在 .melt() 方法调用的圆括号之间插入换行。

```
# 上面的代码行可以重写为
weather_melt = weather.melt(
    id_vars=["id", "year", "month", "element"],
    var_name="day",
    value_name="temp",
)
```

在 Pandas 中，许多方法可以链接在一起（附录 U）。一个常见的做法是将每个方法调用放在单独的一行。这样，如果你的眼睛沿着一条直线向下看，就可以大致了解数据所经历的所有步骤。然而，仅仅在函数调用之外随意换行是行不通的。

```
# 这会报错，在 .melt 之前换行
# 上面的代码行可以重写为
weather_melt = weather
    .melt(
        id_vars=["id", "year", "month", "element"],
        var_name="day",
        value_name="temp")
```

IndentationError: unexpected indent (3804754158.py, line 4)

我们可以通过使用上述列出的技术之一来解决这个问题

```
# 在行尾使用 \
weather_melt = weather \
    .melt(
        id_vars=["id", "year", "month", "element"],
        var_name="day",
        value_name="temp")
```

```
# 将整个语句包裹在 ( ) 中
weather_melt = (weather
    .melt(
        id_vars=["id", "year", "month", "element"],
        var_name="day",
        value_name="temp")
)
```

( ) 方法是你在阅读 Pandas 代码时更常见的风格。

## 容器：列表、元组和字典

Python 自带内置的容器对象。这些对象存储数据，并且也是可迭代的，这意味着有一种机制可以遍历存储在容器中的值。

### K.1 列表

列表是 Python 中的基本数据结构。它们用于存储异构数据，并使用一对方括号 [ ] 创建。

```
my_list = ['a', 1, True, 3.14]
print(my_list)
```

['a', 1, True, 3.14]

我们可以使用方括号并提供所需项目的索引来对列表进行子集化。

```
# 获取第一个项目 - 索引 0
print(my_list[0])
```

a

我们也可以传入一个值的范围（附录 P）。

```
# 获取前 3 个值
print(my_list[:3])
```

['a', 1, True]

当我们从列表中子集化值时，可以重新赋值。

```
# 重新赋值第一个值
my_list[0] = 'zzzzz'
print(my_list)
```

['zzzzz', 1, True, 3.14]

列表是 Python 中的对象（附录 S），因此它们有可以执行的方法。例如，我们可以使用 .append() 向列表添加值。

```
my_list.append('appended a new value!')
print(my_list)
```

['zzzzz', 1, True, 3.14, 'appended a new value!']

更多关于列表及其各种方法的信息可以在文档中找到。¹

### K.2 元组

元组类似于列表，因为两者都可以容纳异构的信息片段。主要区别在于元组的内容是“不可变的”，意味着它们不能被更改。它们使用一对圆括号 ( ) 创建。

```
my_tuple = ('a', 1, True, 3.14)
print(my_tuple)
```

('a', 1, True, 3.14)

子集化项目可以通过与列表相同的方式完成（即，使用方括号）。

```
# 获取第一个项目
print(my_tuple[0])
```

a

但是，如果我们尝试更改某个索引的内容，将会得到一个错误。

```
# 这会导致错误
my_tuple[0] = 'zzzzz'
```

TypeError: 'tuple' object does not support item assignment

更多关于元组的信息可以在文档中找到。²

### K.3 字典

Python 字典 (dict) 是存储信息的有效方式。就像一本实际的字典存储一个单词及其对应的定义一样，Python 字典存储某个键和对应的值。使用字典可以使你的代码更具可读性，因为

¹ https://docs.python.org/3/tutorial/datastructures.html#more-on-lists
² https://docs.python.org/3/tutorial/datastructures.html#tuples-and-sequences

## 附录 K 容器：列表、元组和字典

字典中的每个值都分配有一个标签。这与无标签的列表对象形成对比。字典通过使用一组花括号 `{ }` 来创建。

```python
my_dict = {}
print(my_dict)
```

```
{}
```

```python
print(type(my_dict))
```

```
<class 'dict'>
```

当我们有一个字典时，可以使用方括号 `[ ]` 向其添加值。我们将键放在这些方括号内。通常，键是某个字符串，但实际上可以是任何不可变类型（例如，Python 元组，它是 Python 列表的不可变形式）。这里我们创建两个键 `fname` 和 `lname`，分别用于名字和姓氏。

```python
my_dict['fname'] = 'Daniel'
my_dict['lname'] = 'Chen'
```

我们也可以直接创建一个字典，使用键值对，而不是逐个添加。为此，我们使用花括号 `{ }`，其中键值对由冒号指定。

```python
my_dict = {'fname': 'Daniel', 'lname': 'Chen'}
print(my_dict)
```

```
{'fname': 'Daniel', 'lname': 'Chen'}
```

要从键获取值，我们可以使用方括号并在其中放入键。

```python
fn = my_dict['fname']
print(fn)
```

```
Daniel
```

我们也可以使用 `.get()` 方法。

```python
ln = my_dict.get('lname')
print(ln)
```

```
Chen
```

这两种从字典获取值的方式的主要区别在于，当你尝试获取一个不存在的键时的行为。使用方括号表示法时，尝试获取一个不存在的键将返回一个错误。

```python
# will return an error
print(my_dict['age'])
```

```
KeyError: 'age'
```

相比之下，`.get()` 方法将返回 `None`。

```python
# will return None
print(my_dict.get('age'))
```

```
None
```

要获取字典中的所有键，我们可以使用 `.keys()` 方法。

```python
# get all the keys in the dictionary
print(my_dict.keys())
```

```
dict_keys(['fname', 'lname'])
```

要获取字典中的所有值，我们可以使用 `.values()` 方法。

```python
# get all the values in the dictionary
print(my_dict.values())
```

```
dict_values(['Daniel', 'Chen'])
```

要获取每个键值对，你可以使用 `.items()` 方法。如果你需要遍历字典，这会很有用。

```python
print(my_dict.items())
```

```
dict_items([('fname', 'Daniel'), ('lname', 'Chen')])
```

每个键值对都以元组的形式返回，如圆括号 `( )` 所示。

更多关于字典的内容可以在官方数据结构文档中找到。³

## 切片值

切片的细节也在第 11.1.1 节中描述过。

Python 是一种零索引语言（事物从零开始计数），并且在指定值范围时是左闭右开的。这适用于像列表和 Series 这样的对象，其中第一个元素的位置（索引）为 0。在创建范围或从类似列表的对象中切片值范围时，我们需要指定起始索引和结束索引。这就是左闭右开术语发挥作用的地方。左索引将包含在返回的范围或切片中，但右索引不会。

可以将类似列表对象中的项想象为被栅栏围住。索引代表栅栏柱。当我们指定一个范围或切片时，我们实际上指的是栅栏柱，因此柱子之间的所有内容都会被返回。

图 L.1 说明了为什么可能是这种情况。当我们从 0 切片到 1 时，我们只得到一个值；当我们从 1 切片到 3 时，我们得到两个值。

```python
l = ['one', 'two', 'three']
print(l[0:1])
```

```
['one']
```

```python
print(l[1:3])
```

```
['two', 'three']
```

![](img/6e628ac1c086fd818d183bb19f05be65_439_0.png)

使用的切片表示法 `:` 分为两部分。左边的值表示起始值（左闭），右边的值表示结束值（右开）。我们可以将其中一个值留空，切片将从开头开始（如果我们留空左边的值）或进行到末尾（如果我们留空右边的值）。

```python
print(l[1:])
```

```
['two', 'three']
```

```python
print(l[:3])
```

```
['one', 'two', 'three']
```

我们可以添加第二个冒号，它指的是“步长”。例如，如果我们有一个步长值 2，那么无论我们使用第一个冒号指定了什么范围，返回的值都将是该范围中的每隔一个值。

```python
# get every other value starting from the first value
print(l[::2])
```

```
['one', 'three']
```

## 循环

循环提供了一种对多个项执行相同操作的方法。多个项通常存储在 Python 列表对象中。任何类似列表的对象都可以被迭代（例如，元组、数组、数据框、字典）。更多关于循环的信息可以在 Software-Carpentry 的 Python 循环课程中找到。¹

要遍历列表，我们使用 `for` 语句。基本的 `for` 循环如下所示：

```python
for item in container:
    # do something
```

`container` 代表某个可迭代的值集合（例如，一个列表）。`item` 代表一个临时变量，它代表可迭代对象中的每个项。在 `for` 语句中，容器的第一个元素被赋值给临时变量（在这个例子中是 `item`）。然后执行冒号后缩进块中的所有内容。当到达循环末尾时，代码将可迭代对象中的下一个元素赋值给临时变量，并再次执行这些步骤。

```python
# an example list of values to iterate over
l = [1, 2, 3]

# write a for loop that prints the value and its squared value
for i in l:
    # print the current value
    print(f"the current value is: {i}")

    # print the square of the value
    print(f"its squared value is: {i*i}")

    # end of the loop, the \n at the end creates a new line
    print("end of loop, going back to the top\n")
```

```
the current value is: 1
its squared value is: 1
end of loop, going back to the top

the current value is: 2
its squared value is: 4
end of loop, going back to the top

the current value is: 3
its squared value is: 9
end of loop, going back to the top
```

## 推导式

Python 中的一个典型任务是遍历列表，对每个值运行某个函数，并将结果保存到一个新列表中。

```python
# create a list
l = [1, 2, 3, 4, 5]

# list of newly calculated results
r = []

# iterate over the list
for i in l:
    # square each number and add the new value to a new list
    r.append(i ** 2)

print(r)
```

```
[1, 4, 9, 16, 25]
```

不幸的是，这种方法需要几行代码来完成一个相对简单的任务。一种更紧凑地重写这个循环的方法是使用 Python 列表推导式。这种快捷方式提供了一种简洁的方式来执行相同的操作。

```python
# note the square brackets around on the right-hand side
# this saves the final results as a list
rc = [i ** 2 for i in l]
print(rc)
```

```
[1, 4, 9, 16, 25]
```

```python
print(type(rc))
```

```
<class 'list'>
```

我们的最终结果将是一个列表，所以右边会有一对方括号。从那里，我们编写看起来非常类似于 `for` 循环的内容。从中心开始向右移动，我们编写 `for i in l`，这与我们原始 `for` 循环的第一行非常相似。在右边，我们编写 `i ** 2`，这类似于 `for` 循环的主体。由于我们使用的是列表推导式，我们不再需要指定要向其追加新值的列表。

### 函数

函数是编程的基石之一。它们提供了一种重用代码的方法。如果你曾经复制粘贴代码行只是为了更改几个参数，那么将这些代码行转换为一个函数不仅可以使你的代码更具可读性，还可以防止你以后犯错误。每次复制粘贴代码时，如果需要更正，它都会增加另一个需要查找的地方，并将负担放在程序员身上。当你使用一个函数时，你只需要更正一次，它将在每次调用函数时应用。

我强烈建议查看 Software-Carpentry 的 Python 函数课程以获取更多细节。¹

一个空函数如下所示：

```python
def empty_function():
    pass
```

函数以 `def` 关键字开头，然后是函数名称（即函数将如何被调用和使用）、一组圆括号和一个冒号。函数体是缩进的（一个制表符或四个空格）。这种缩进*极其*重要。如果你省略它，你将得到一个错误。在这个例子中，`pass` 用作占位符，表示什么都不做。

通常函数会有一个所谓的“文档字符串”——一个多行注释，描述函数的目的、参数和输出，有时包含测试代码。当你在 Python 中查找关于函数的帮助文档时，函数文档字符串中包含的信息通常就是显示的内容。这使得函数的文档和代码可以一起移动，从而使文档更易于维护。

```python
def empty_function():
    """This is an empty function with a docstring.
    These docstrings are used to help document the function.
    They can be created by using 3 single quotes or 3 double quotes.
    The PEP-8 style guide says to use double quotes.
    """
    pass  # this function still does nothing
```

1. https://swcarpentry.github.io/python-novice-inflammation/08-func/index.html

## 附录 0 函数

函数调用时无需参数。

```python
def print_value():
    """Just prints the value 3
    """
    print(3)

# call our print_value function
print_value()
```

3

函数也可以接受参数。我们可以修改 `print_value()` 函数，使其打印传入函数的任意值。

```python
def print_value(value):
    """Prints the value passed into the parameter 'value'
    """
    print(value)

print_value(3)
```

3

```python
print_value("Hello!")
```

Hello!

函数也可以接受多个值。

```python
def person(fname, lname):
    """A function that takes 3 values, and prints them
    """
    print(fname)
    print(lname)

person('Daniel', 'Chen')
```

Daniel
Chen

到目前为止的例子只是创建了打印值的函数。函数的强大之处在于它们能够接收输入并返回输出，而不仅仅是将值打印到屏幕上。为了实现这一点，我们可以使用 `return` 语句。

```python
def my_mean_2(x, y):
    """A function that returns the mean of 2 values
    """
    mean_value = (x + y) / 2
    return mean_value

m = my_mean_2(0, 10)
print(m)
```

5.0

### 0.1 默认参数

函数也可以有默认值。事实上，各种库中的许多函数都有默认值。这些默认值允许用户输入更少的内容，因为用户现在只需为函数指定最少的信息，同时也为用户提供了在需要时改变函数行为的灵活性。如果你有自己的函数，并且想在不破坏现有代码的情况下添加更多功能，默认值也很有用。

```python
def my_mean_3(x, y, z=20):
    """A function with a parameter z that has a default value
    """
    # you can also directly return values without having to create
    # an intermediate variable
    return (x + y + z) / 3
```

这里我们**需要**指定的只有 x 和 y。

```python
print(my_mean_3(10, 15))
```

15.0

我们也可以指定 z 来覆盖其默认值。

```python
print(my_mean_3(0, 50, 100))
```

50.0

### 0.2 任意参数

有时函数文档会包含 *args 和 **kwargs 这些术语。它们分别代表“参数”和“关键字参数”。它们允许函数作者将任意数量的参数捕获到函数中。它们也可以为用户提供一种方式，将参数传递给在当前函数内部调用的另一个函数。

#### 0.2.1 *args

让我们编写一个更通用的 `mean()` 函数，它可以接受任意数量的值。

```python
def my_mean(*args):
    """Calculate the mean for an arbitrary number of values
    """
    # add up all the values
    sum = 0
    for i in args:
        sum += i
    return sum / len(args)
```

```python
print(my_mean(0, 10))
```

5.0

```python
print(my_mean(0, 50, 100))
```

50.0

```python
print(my_mean(3, 10, 25, 2))
```

10.0

#### 0.2.2 **kwargs

**kwargs 与 *args 类似，但它们不像任意值列表那样使用，而是像字典一样使用——也就是说，它们指定了任意的键值对。

```python
def greetings(welcome_word, **kwargs):
    """Prints out a greeting to a person,
    where the person's fname and lname are provided by the kwargs
    """
    print(welcome_word)
    print(kwargs.get('fname'))
    print(kwargs.get('lname'))
```

```python
greetings('Hello!', fname='Daniel', lname='Chen')
```

Hello!
Daniel
Chen

## 范围和生成器

Python 的 `range()` 函数允许用户通过提供起始值、结束值以及（如果需要）步长值来创建一个值序列。它与附录 L 中的切片语法非常相似。默认情况下，如果我们给 `range()` 一个数字，该函数将创建一个从 0 开始的值序列。

```python
# create a range of 5
r = range(5)
```

然而，`range()` 函数不仅仅返回一个数字列表。在 Python 3 中，它实际上返回一个生成器。

```python
print(r)
```

range(0, 5)

```python
print(type(r))
```

<class 'range'>

如果我们想要一个实际的范围列表，可以将生成器转换为列表。

```python
lr = list(range(5))
print(lr)
```

[0, 1, 2, 3, 4]

在决定转换生成器之前，你应该仔细考虑你打算用它做什么。如果你打算创建一个生成器来遍历一组数据（附录 M），那么就没有必要转换生成器。

```python
for i in lr:
    print(i)
```

0
1
2
3
4

生成器会动态创建序列中的下一个值。因此，在使用生成器之前，不需要将其全部内容加载到内存中。由于生成器只知道当前位置以及如何计算序列中的下一个项目，因此你不能第二次使用生成器。

以下示例来自 Python 内置的 `itertools` 库。它创建了提供给函数的值的笛卡尔积。

```python
import itertools
prod = itertools.product([1, 2, 3], ['a', 'b', 'c'])

for i in prod:
    print(i)
```

(1, 'a')
(1, 'b')
(1, 'c')
(2, 'a')
(2, 'b')
(2, 'c')
(3, 'a')
(3, 'b')
(3, 'c')

如果你需要再次使用笛卡尔积，那么你必须重新创建生成器对象，或者将生成器转换为更静态的东西（例如，列表）。

```python
# this will not work because we already used this generator
for i in prod:
    print(i)
```

```python
# create a new generator
prod = itertools.product([1, 2, 3], ['a', 'b', 'c'])
for i in prod:
    print(i)
```

(1, 'a')
(1, 'b')
(1, 'c')
(2, 'a')
(2, 'b')
(2, 'c')
(3, 'a')
(3, 'b')
(3, 'c')

如果你只是创建一个只迭代一次的东西，不将其转换为 `list` 对象将为你节省大量计算机内存，因为 Python 会在需要时创建对象，而不是试图一次性存储所有内容。

## 多重赋值

Python 中的多重赋值是一种语法糖。它使程序员能够简洁地表达某些内容，同时使这些信息更容易表达和被他人理解。

举个例子，让我们使用一个值列表。

```python
l = [1, 2, 3]
```

如果我们想将一个变量赋值给这个列表的每个元素，我们可以对列表进行切片并赋值。

```python
a = l[0]
b = l[1]
c = l[2]
```

```python
print(a)
```

1

```python
print(b)
```

2

```python
print(c)
```

3

使用多重赋值，如果右边的语句是某种容器，我们可以直接将其值赋给左边的多个变量。因此，前面的代码可以重写如下：

```python
a1, b1, c1 = l
```

```python
print(a1)
```

1

```python
print(b1)
```

2

```python
print(c1)
```

3

多重赋值在绘制数据时生成图形和坐标轴时经常使用。

```python
import matplotlib.pyplot as plt
f, ax = plt.subplots()
```

![](img/6e628ac1c086fd818d183bb19f05be65_454_0.png)

这个单行命令将创建图形和坐标轴。其他用例可以在以下 Stack Overflow 问题中看到：https://stackoverflow.com/questions/5182573/multiple-assignment-semantics

## Numpy ndarray

numpy 库<sup>1</sup>赋予 Python 处理矩阵和数组的能力。

```python
import numpy as np
```

Pandas 最初是作为 numpy.ndarray 的扩展而出现的，提供了更多适合数据分析的功能。从那时起，Pandas 已经发展到不应再被视为 numpy 数组的集合，因为这两个库是不同的。

```python
import pandas as pd
```

```python
df = pd.read_csv('data/concat_1.csv')
print(df)
```

|    | A   | B   | C   | D   |
|----|-----|-----|-----|-----|
| 0  | a0  | b0  | c0  | d0  |
| 1  | a1  | b1  | c1  | d1  |
| 2  | a2  | b2  | c2  | d2  |
| 3  | a3  | b3  | c3  | d3  |

如果你确实需要从 Series 或 DataFrame 中获取 numpy.ndarray 值，可以使用 `values` 属性。

```python
a = df['A']
print(a)
```

0    a0
1    a1
2    a2
3    a3
Name: A, dtype: object

1. https://numpy.org/doc/stable/

## 附录 R Numpy ndarray

```python
print(type(a))
```

```
<class 'pandas.core.series.Series'>
```

```python
print(a.values)
```

```
['a0' 'a1' 'a2' 'a3']
```

```python
print(type(a.values))
```

```
<class 'numpy.ndarray'>
```

这在 Pandas 中清理数据时特别有用。然后，你可以将新清理的数据用于其他不完全支持 Series 和 DataFrame 对象的 Python 库。Software-Carpentry 的 Python 炎症课程²使用了 numpy，可以作为学习该库和 Python 整体的另一个良好参考。

## 附录 S 类

Python 是一种面向对象的语言，这意味着你创建或使用的任何东西都是一个“类”。类允许程序员将相关的函数和方法组合在一起。在 Pandas 中，Series 和 DataFrame 都是类，每个类都有自己的属性（例如 `.shape`）和方法（例如 `.apply()`）。虽然本书的目的不是讲授面向对象编程课程，但我希望快速介绍类，希望这些信息能帮助你理解官方文档，并理解事物为何如此。

类的优点在于程序员可以根据自己的目的定义任何类。以下类表示一个人。每个人都有一个名字（fname）、一个姓氏（lname）和一个年龄（age）。当这个人庆祝生日（celebrate_birthday）时，年龄增加 1。

```python
class Person(object):
    def __init__(self, fname, lname, age):
        self.fname = fname
        self.lname = lname
        self.age = age

    def celebrate_birthday(self):
        self.age += 1
        return(self)
```

创建 Person 类后，我们可以在代码中使用它。让我们创建一个 Person 的实例。

```python
ka = Person(fname='King', lname='Arthur', age=39)
```

这创建了一个 Person——亚瑟王，年龄 39 岁——并将其保存到名为 ka 的变量中。然后我们可以从 ka 获取一些属性（注意属性不是函数或方法，因此它们没有圆括号）。

```python
print(ka.fname)
```

```
King
```

```python
print(ka.lname)
```

```
Arthur
```

```python
print(ka.age)
```

```
39
```

最后，我们可以调用类上的方法来增加年龄。

```python
ka.celebrate_birthday()
print(ka.age)
```

```
40
```

Pandas 的 Series 和 DataFrame 对象是我们 Person 类的更复杂版本。不过，一般概念是相同的。我们可以将任何新类实例化为一个变量，并访问其属性或调用其方法。

## 附录 T SettingWithCopyWarning

SettingWithCopyWarning 只是一个警告，因此你的代码仍然会运行并产生结果。但是，如果你确实看到此警告，这是一个“代码异味”，表明你可能需要重写代码中的某些部分。

让我们使用一个小型示例数据集来重现此警告。

```python
import pandas as pd

dat = pd.read_csv("data/concat_1.csv")
print(dat)
```

```
   A  B  C  D
0  a0  b0  c0  d0
1  a1  b1  c1  d1
2  a2  b2  c2  d2
3  a3  b3  c3  d3
```

### T.1 修改数据子集

通常，你会对数据进行子集筛选以获取所需值，然后对该子集进行更改。

```python
subset = dat[["A", "C"]]
print(subset)
```

```
   A  C
0  a0  c0
1  a1  c1
2  a2  c2
3  a3  c3
```

```python
# 这将触发警告
subset["new"] = ["bunch", "of", "new", "values"]
print(subset)
```

```
   A   C   new
0  a0  c0  bunch
1  a1  c1  of
2  a2  c2  new
3  a3  c3  values
```

```
/var/folders/2b/qckmp39n7qn1dh0tpcm8g89w0000gn/T/ipykernel_29772/4023129152.py:2: SettingWithCopyWarning:
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead
```

请参阅文档中的注意事项：https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy

```python
subset["new"] = ["bunch", "of", "new", "values"]
```

这涉及到 Python 如何通过引用传递内容，因此 Pandas *无法确定*你是在处理原始数据框的子集副本，还是想对原始数据框进行更改。

我们修复此问题的方法是在处理计划修改的数据子集时明确指定。

```python
subset = dat[["A", "C"]].copy() # 显式复制
print(subset)
```

```
   A   C
0  a0  c0
1  a1  c1
2  a2  c2
3  a3  c3
```

```python
# 不再有警告！
subset["new"] = ["bunch", "of", "new", "values"]
print(subset)
```

```
   A   C   new
0  a0  c0  bunch
1  a1  c1  of
2  a2  c2  new
3  a3  c3  values
```

在较长的分析和数据处理脚本中，`SettingWithCopyWarning` 并不总是“靠近”子集筛选发生的地方，因此你可能需要回溯代码以找到你对数据集进行复制的位置。在教科书中有几处我们进行了 `.copy()` 调用。这是为了避免 `SettingWithCopyWarning`。

### T.2 替换值

当你想替换数据框中的特定值时，请确保在单个 `.loc[]` 或 `.iloc[]` 调用中完成整个替换。

```python
# 重置我们的数据
dat = pd.read_csv("data/concat_1.csv")
print(dat)
```

```
      A    B    C    D
0    a0    b0    c0    d0
1    a1    b1    c1    d1
2    a2    b2    c2    d2
3    a3    b3    c3    d3
```

如果你分步筛选行和列，你也会遇到 SettingWithCopyWarning。

```python
# 想要替换 c2 值
# 筛选行并单独选择列
dat.loc[dat["C"] == "c2"]["C"] = "new value"

print(dat)
```

```
      A    B    C    D
0    a0    b0    c0    d0
1    a1    b1    c1    d1
2    a2    b2    c2    d2
3    a3    b3    c3    d3
```

```
/var/folders/2b/qckmp39n7qn1dh0tpcm8g89w0000gn/T/ipykernel_29772/3306879196.py:3: SettingWithCopyWarning:
A value is trying to be set on a copy of a slice from a DataFrame.
Try using .loc[row_indexer,col_indexer] = value instead

See the caveats in the documentation: https://pandas.pydata.org/pandas-docs/stable/user_guide/indexing.html#returning-a-view-versus-a-copy
  dat.loc[dat["C"] == "c2"]["C"] = "new value"
```

相反，你应该在单个步骤中完成整个替换。

```python
dat = pd.read_csv("data/concat_1.csv")
dat.loc[dat["C"] == "c2", ["C"] ] = "new value"
print(dat)
```

```
      A    B            C    D
0    a0    b0            c0    d0
1    a1    b1            c1    d1
2    a2    b2    new value    d2
3    a3    b3            c3    d3
```

### T.3 更多资源

有关更多详细信息，Benjamin Pryke 为 Dataquest 撰写了一篇很棒的博文，详细介绍了此警告：https://www.dataquest.io/blog/settingwithcopywarning/

Data School 的 Kevin Markham 也有一篇关于此主题的精彩 YouTube 视频，题为 *How do I avoid a SettingWithCopyWarning in pandas*：https://www.youtube.com/watch?v=4R4WsDJ-KVc

## 附录 U 方法链

Python 中的对象通常具有修改现有对象的方法。这意味着我们可以按顺序调用方法，而无需将结果保存到中间结果中。

如果我们使用附录 S 中的同一个 Person 类。

```python
class Person(object):
    def __init__(self, fname, lname, age):
        self.fname = fname
        self.lname = lname
        self.age = age

    def celebrate_birthday(self):
        self.age += 1
        return(self)
```

如果我们想让这个人连续过两个生日，我们可以对结果进行方法链。

```python
ka = Person(fname='King', lname='Arthur', age=39)
print(ka.age)
```

```
39
```

```python
# 亚瑟王连续过两个生日！
ka.celebrate_birthday().celebrate_birthday()
```

```
<__main__.Person at 0x1039903a0>
```

```python
print(ka.age)
```

```
41
```

我们可以在第 4.3 节中对 Pandas 做类似的事情，当时我们整理了天气数据。

```python
import pandas as pd

weather = pd.read_csv('data/weather.csv')
print(weather.head())
```

```
      id  year  month element  d1    d2    d3   d4    d5   d6  ...   d22   d23  d24   d25   d26   d27   d28   d29   d30   d31
0  MX17004  2010      1    tmax  NaN   NaN   NaN  NaN   NaN  NaN  ...   NaN   NaN  NaN   NaN   NaN   NaN   NaN   NaN  27.8   NaN
1  MX17004  2010      1    tmin  NaN   NaN   NaN  NaN   NaN  NaN  ...   NaN   NaN  NaN   NaN   NaN   NaN   NaN   NaN  14.5   NaN
2  MX17004  2010      2    tmax  NaN  27.3  24.1  NaN   NaN  NaN  ...   NaN  29.9  NaN   NaN   NaN   NaN   NaN   NaN   NaN   NaN
3  MX17004  2010      2    tmin  NaN  14.4  14.4  NaN   NaN  NaN  ...   NaN  10.7  NaN   NaN   NaN   NaN   NaN   NaN   NaN   NaN
4  MX17004  2010      3    tmax  NaN   NaN   NaN  NaN  32.1  NaN  ...   NaN   NaN  NaN   NaN   NaN   NaN   NaN   NaN   NaN   NaN

[5 rows x 35 columns]
```

我们首先需要对日期进行 `.melt()`，然后进行 `.pivot_table()`，最后进行 `.reset_index()`。我们不必在单独的部分中执行每个步骤，而是可以像结果返回自身一样进行操作。

```python
weather_tidy = (
    weather
    .melt(
        id_vars=["id", "year", "month", "element"],
        var_name="day",
        value_name="temp",
    )
    .pivot_table(
        index=["id", "year", "month", "day"],
        columns="element",
        values="temp",
    )
    .reset_index()
)

print(weather_tidy)
```

```
element       id  year  month  day  tmax  tmin
0        MX17004  2010      1  d30  27.8  14.5
1        MX17004  2010      2  d11  29.7  13.4
2        MX17004  2010      2   d2  27.3  14.4
3        MX17004  2010      2  d23  29.9  10.7
4        MX17004  2010      2   d3  24.1  14.4
...
```

## 方法链式调用

| 28 | MX17004 | 2010 | 11 | d27 | 27.7 | 14.2 |
| 29 | MX17004 | 2010 | 11 | d26 | 28.1 | 12.1 |
| 30 | MX17004 | 2010 | 11 | d4 | 27.2 | 12.0 |
| 31 | MX17004 | 2010 | 12 | d1 | 29.9 | 13.8 |
| 32 | MX17004 | 2010 | 12 | d6 | 27.8 | 10.5 |

[33 行 x 6 列]

## 附录 V 计时代码

如果你在 IPython 实例（例如 Jupyter Notebook、Jupyter Lab 或直接使用 IPython）中运行 Python，你可以使用“魔法”命令来轻松执行非 Python 任务。
魔法命令通过 `%` 或 `%%` 调用。在 Jupyter Notebook 中，`%timeit` 会为一行代码计时，而 `%%timeit` 会为整个代码单元格计时。
让我们来计时第 5 章中不同的向量化方法。

```python
import pandas as pd
import numpy as np
import numba

def avg_2(x, y):
    return (x + y) / 2

@np.vectorize
def v_avg_2_mod(x, y):
    """Calculate the average, unless x is 20
    Same as before, but we are using the vectorize decorator
    """
    if (x == 20):
        return(np.NaN)
    else:
        return (x + y) / 2

@numba.vectorize
def v_avg_2_numba(x, y):
    """Calculate the average, unless x is 20
    Using the numba decorator.
    """
    # we now have to add type information to our function
    if (int(x) == 20):
        return(np.NaN)
    else:
        return (x + y) / 2
```

```python
df = pd.DataFrame({"a": [10, 20, 30], "b": [20, 30, 40]})
print(df)
```

```
   a   b
0  10  20
1  20  30
2  30  40
```

为不同方法计时。

```python
%%timeit
avg_2(df['a'], df['b'])
```

67.1 µs ± 12.7 µs per loop (mean ± std. dev. of 7 runs, 10,000 loops each)

```python
%%timeit
v_avg_2_mod(df['a'], df['b'])
```

16.6 µs ± 1.05 µs per loop (mean ± std. dev. of 7 runs, 100,000 loops each)

```python
%%timeit
v_avg_2_numba(df['a'].values, df['b'].values)
```

3.92 µs ± 632 ns per loop (mean ± std. dev. of 7 runs, 100,000 loops each)

第一种方法甚至不如我们创建的自定义函数灵活。如果你在进行数学计算，通过更换使用的库可以获得性能提升。否则，使用 `vectorize()` 也能帮助你编写更具可读性的 `apply` 代码。

## 附录 W 字符串格式化

### W.1 C 风格

在 Python 中执行字符串格式化的一种较旧方法是使用 `%` 运算符。这遵循 C 语言 `printf` 风格的格式化。`str.format()` 方法（附录第 W.2 节）优于 C 风格格式化，并且如果你使用的是 Python 3.6+，你应该使用第 11.4 节描述的格式化字符串字面量（f-strings）。尽管如此，你可能仍会遇到使用这种格式化风格的代码示例。

我们不会过多深入探讨这种方法，但这里有一些使用 C `printf` 风格格式化重新创建的第 11.4 节示例。

对于数字，我们可以使用 `%d` 占位符，这里的 `d` 代表一个整数位。

```python
s = 'I only know %d digits of pi' % 7
print(s)
```

I only know 7 digits of pi

对于字符串，我们可以使用 `s` 占位符。注意字符串模式使用圆括号 `( )`，而不是花括号 `{ }`。传递的变量是一个 Python 字典，它使用 `{ }`。

```python
print(
    "Some digits of %(cont)s: %(value).2f"
    % {"cont": "e", "value": 2.718}
)
```

Some digits of e: 2.72

### W.2 字符串格式化：.format() 方法

格式化字符串语法¹ 在 Python 3.6 中被格式化字符串字面量（即 f-strings）所取代。

1. https://docs.python.org/3/library/string.html#formatstrings

要使用 `.format()` 格式化字符串，你本质上是编写一个带有特殊占位符字符 `{ }` 的字符串，并在该字符串上调用 `.format()` 方法以将值插入占位符中。

```python
var = 'flesh wound'
s = "It's just a {}!"

print(s.format(var))
```

It's just a flesh wound!

```python
print(s.format('scratch'))
```

It's just a scratch!

占位符也可以多次引用变量。

```python
# using variables multiple times by index
s = """Black Knight: 'Tis but a {0}.
King Arthur: A {0}? Your arm's off!
"""
print(s.format('scratch'))
```

Black Knight: 'Tis but a scratch.
King Arthur: A scratch? Your arm's off!

你也可以为占位符指定一个变量名。

```python
s = 'Hayden Planetarium Coordinates: {lat}, {lon}'
print(s.format(lat='40.7815° N', lon='73.9733° W'))
```

Hayden Planetarium Coordinates: 40.7815° N, 73.9733° W

### W.3 数字格式化

数字也可以被格式化。

```python
print('Some digits of pi: {}'.format(3.14159265359))
```

Some digits of pi: 3.14159265359

你甚至可以格式化数字并使用千位分隔符。

```python
print(
    "In 2005, Lu Chao of China recited {:,} digits of pi".format(67890)
)
```

In 2005, Lu Chao of China recited 67,890 digits of pi

数字可以用于执行计算，并格式化为特定的小数位数。这里我们可以计算一个比例并将其格式化为百分比。

```python
# the 0 in {0:.4} and {0:.4%} refer to the 0 index in this format
# the .4 refers to how many decimal values, 4
# if we provide a %, it will format the decimal as a percentage
print(
    "I remember {0:.4} or {0:.4%} of what Lu Chao recited".format(
        7 / 67890
    )
)
```

I remember 0.0001031 or 0.0103% of what Lu Chao recited

最后，你可以使用字符串格式化来用零填充数字，类似于字符串上的 `zfill` 方法。在处理数据时，当处理被读取为数字但应该是字符串的 ID 号时，此方法可能很有用。

```python
# the first 0 refers to the index in this format
# the second 0 refers to the character to fill
# the 5 in this case refers to how many characters in total
# the d signals a digit will be used
# Pad the number with 0s so the entire string has 5 characters
print("My ID number is {0:05d}".format(42))
```

My ID number is 00042

## 附录 X 条件语句 (if-elif-else)

条件语句允许你的脚本或程序具有“控制流”。我们可以选择使用 `if`、`elif` 和 `else` 语句。
让我们将这些示例组合成一个流行的编程面试问题的简化版本：Fizz Buzz。
如果我们想检查的数字是 2 的倍数，我们想打印 "fizz"。我们可以使用 Python 中的取模运算符 `%` 来获取数字除法后的余数。因此，如果取模（即余数）为 0，则该数字是 2 的倍数。如果该语句为真，它将运行该 `if` 块中的代码（由缩进表示）。

```python
my_num = 4

if my_num % 2 == 0:
    print("fizz")
```

fizz

如果我们连续放置多个 `if` 语句，它将按顺序运行每一个。

```python
my_num = 4

if my_num % 2 == 0:
    print("fizz")
if my_num % 4 == 0:
    print("buzz")
```

fizz
buzz

```python
my_num = 6

if my_num % 3 == 0:
    print("fizz")
if my_num % 4 == 0:
    print("buzz")
```

fizz

有时我们只希望代码运行第一个为 True 的语句。如果我们只关心其中一个条件，并且不想进行不必要的计算，这很有用。我们可以将后续条件放在 `elif`（代表“else if”）块中。

```python
my_num = 4

if my_num % 2 == 0:
    print("fizz")
elif my_num % 4 == 0:
    print("buzz")
```

fizz

最后，我们可以使用 `else` 块来捕获所有前面条件都不为 True 的结果。

```python
my_num = 7

if my_num % 2 == 0:
    print("fizz")
elif my_num % 4 == 0:
    print("buzz")
else:
    print("Not multiple of 2 or 4.")
```

Not multiple of 2 or 4.

## 纽约 ACS 逻辑回归示例

```python
import pandas as pd

acs = pd.read_csv('data/acs_ny.csv')
print(acs.columns)
```

Index(['Acres', 'FamilyIncome', 'FamilyType', 'NumBedrooms', 'NumChildren',
       'NumPeople', 'NumRooms', 'NumUnits', 'NumVehicles', 'NumWorkers',
       'OwnRent', 'YearBuilt', 'HouseCosts', 'ElectricBill', 'FoodStamp',
       'HeatingFuel', 'Insurance', 'Language'],
      dtype='object')

```python
print(acs.head())
```

| | Acres | FamilyIncome | FamilyType | NumBedrooms | NumChildren | NumPeople | NumRooms | NumUnits | NumVehicles | NumWorkers | OwnRent | YearBuilt | HouseCosts | ElectricBill | FoodStamp | HeatingFuel | Insurance | Language |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 1-10 | 150 | Married | 4 | 1 | 3 | 9 | Single detached | 1 | 0 | Mortgage | 1950-1959 | 1800 | 90 | No | Gas | 2500 | English |
| 1 | 1-10 | 180 | Female Head | 3 | 2 | 4 | 6 | Single detached | 2 | 0 | Rented | Before 1939 | 850 | 90 | No | Oil | 0 | English |
| 2 | 1-10 | 280 | Female Head | 4 | 0 | 2 | 8 | Single detached | 3 | 1 | Mortgage | 2000-2004 | | | | | | |
| 3 | 1-10 | 330 | Female Head | 2 | 1 | 2 | 4 | Single detached | 1 | 0 | Rented | 1950-1959 | | | | | | |
| 4 | 1-10 | 330 | Male Head | 3 | 1 | 2 | 5 | Single attached | 1 | 0 | Mortgage | Before 1939 | | | | | | |

## 附录 Y 纽约 ACS 逻辑回归示例

2 2600 260 No Oil 6600 Other European
3 1800 140 No Oil 0 English
4 860 150 No Gas 660 Spanish

为了对这些数据进行建模，我们首先需要创建一个二元响应变量。这里我们将 `FamilyIncome` 变量拆分为一个二元变量。

```python
acs["ge150k"] = pd.cut(
    acs["FamilyIncome"],
    [0, 150000, acs["FamilyIncome"].max()],
    labels=[0, 1],
)

acs["ge150k_i"] = acs["ge150k"].astype(int)
print(acs["ge150k_i"].value_counts())
```

```
0    18294
1     4451
Name: ge150k_i, dtype: int64
```

> **注意**
> 我们使用 `.cut()` 函数对 `FamilyIncome` 变量进行分箱时所采用的截断值是任意的。

通过这样做，我们创建了一个二元（0/1）变量。

```python
acs.info()
```

```
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 22745 entries, 0 to 22744
Data columns (total 20 columns):
 #   Column            Non-Null Count  Dtype 
---  ------            --------------  ----- 
 0   Acres             22745 non-null  object
 1   FamilyIncome       22745 non-null  int64 
 2   FamilyType         22745 non-null  object
 3   NumBedrooms        22745 non-null  int64 
 4   NumChildren        22745 non-null  int64 
 5   NumPeople          22745 non-null  int64 
 6   NumRooms           22745 non-null  int64 
 7   NumUnits           22745 non-null  object
 8   NumVehicles        22745 non-null  int64 
 9   NumWorkers         22745 non-null  int64 
 10  OwnRent            22745 non-null  object
 11  YearBuilt          22745 non-null  object
 12  HouseCosts         22745 non-null  int64 
 13  ElectricBill       22745 non-null  int64
 14  FoodStamp          22745 non-null  object
 15  HeatingFuel        22745 non-null  object
 16  Insurance          22745 non-null  int64
 17  Language           22745 non-null  object
 18  ge150k             22745 non-null  category
 19  ge150k_i           22745 non-null  int64
dtypes: category(1), int64(11), object(8)
memory usage: 3.3+ MB
```

让我们用示例中将要使用的列来子集化我们的数据。

```python
acs_sub = acs[
    [
        "ge150k_i",
        "HouseCosts",
        "NumWorkers",
        "OwnRent",
        "NumBedrooms",
        "FamilyType",
    ]
].copy()

print(acs_sub)
```

```
      ge150k_i  HouseCosts  NumWorkers  OwnRent  NumBedrooms  FamilyType
0             0        1800           0  Mortgage            4     Married
1             0         850           0    Rented            3  Female Head
2             0        2600           1  Mortgage            4  Female Head
3             0        1800           0    Rented            2  Female Head
4             0         860           0  Mortgage            3    Male Head
...         ...         ...         ...      ...          ...         ...
22740         1        1700           2  Mortgage            5     Married
22741         1        1300           2  Mortgage            4     Married
22742         1         410           3  Mortgage            4     Married
22743         1        1600           3  Mortgage            3     Married
22744         1        6500           2  Mortgage            4     Married

[22745 rows x 6 columns]
```

```python
import statsmodels.formula.api as smf

# 我们将公式字符串拆分以适应页面宽度
model = smf.logit(
    "ge150k_i ~ HouseCosts + NumWorkers + OwnRent + NumBedrooms + FamilyType",
    data=acs_sub,
)

results = model.fit()
```

```
Optimization terminated successfully.
Current function value: 0.391651
Iterations 7
```

```python
print(results.summary())
```

```
Logit Regression Results
==============================================================================
Dep. Variable:              ge150k_i   No. Observations:                22745
Model:                          Logit   Df Residuals:                    22737
Method:                           MLE   Df Model:                            7
Date:                Thu, 01 Sep 2022   Pseudo R-squ.:                  0.2078
Time:                        01:57:02   Log-Likelihood:                -8908.1
converged:                       True   LL-Null:                       -11244.
Covariance Type:            nonrobust   LLR p-value:                     0.000
==============================================================================
                 coef    std err          z      P>|z|      [0.025      0.975]
------------------------------------------------------------------------------
Intercept     -5.8081      0.120    -48.456      0.000      -6.043      -5.573
OwnRent[T.Outright]  1.8276      0.208      8.782      0.000       1.420       2.236
OwnRent[T.Rented]   -0.8763      0.101     -8.647      0.000      -1.075      -0.678
FamilyType[T.Male Head]  0.2874      0.150      1.913      0.056      -0.007       0.582
FamilyType[T.Married]  1.3877      0.088     15.781      0.000       1.215       1.560
HouseCosts     0.0007   1.72e-05     42.453      0.000       0.001       0.001
NumWorkers     0.5873      0.026     22.393      0.000       0.536       0.639
NumBedrooms    0.2365      0.017     13.985      0.000       0.203       0.270
==============================================================================
```

```python
import numpy as np

# 对我们的结果取指数
odds_ratios = np.exp(results.params)
print(odds_ratios)
```

```
Intercept                0.003003
OwnRent[T.Outright]      6.219147
OwnRent[T.Rented]        0.416310
FamilyType[T.Male Head]  1.332901
FamilyType[T.Married]    4.005636
HouseCosts               1.000731
NumWorkers               1.799117
NumBedrooms              1.266852
dtype: float64
```

```python
print(acs.OwnRent.unique())
```

```
['Mortgage' 'Rented' 'Outright']
```

### Y.0.1 使用 sklearn

```python
predictors = pd.get_dummies(acs_sub.iloc[:, 1:], drop_first=True)
print(predictors)
```

```
      HouseCosts  NumWorkers  NumBedrooms  OwnRent_Outright  OwnRent_Rented  FamilyType_Male Head  FamilyType_Married
0           1800           0            4                 0               0                     0                   1
1            850           0            3                 0               1                     0                   0
2           2600           1            4                 0               0                     0                   0
3           1800           0            2                 0               1                     0                   0
4            860           0            3                 0               0                     1                   0
...          ...         ...          ...               ...             ...                   ...                 ...
22740       1700           2            5                 0               0                     0                   1
22741       1300           2            4                 0               0                     0                   1
22742        410           3            4                 0               0                     0                   1
22743       1600           3            3                 0               0                     0                   1
22744       6500           2            4                 0               0                     0                   1

[22745 rows x 7 columns]
```

```python
from sklearn import linear_model
lr = linear_model.LogisticRegression()
```

```python
results = lr.fit(X = predictors, y = acs['ge150k_i'])
```

```
/Users/danielchen/.pyenv/versions/3.10.4/envs/pfe_book/lib/python3.10/site-packages/sklearn/linear_model/_logistic.py:444: ConvergenceWarning: lbfgs failed to converge (status=1):
STOP: TOTAL NO. of ITERATIONS REACHED LIMIT.

Increase the number of iterations (max_iter) or scale the data as shown in:
    https://scikit-learn.org/stable/modules/preprocessing.html
Please also refer to the documentation for alternative solver options:
    https://scikit-learn.org/stable/modules/linear_model.html#logistic-regression
    n_iter_i = _check_optimize_result(
```

我们也可以用同样的方式获取系数。

```python
print(results.coef_)
```

```
[[ 5.83764740e-04  7.29381775e-01  2.82543789e-01  7.03519146e-02
  -2.11748592e+00 -1.02984936e+00  2.50310160e-01]]
```

我们也可以获取截距。

```python
print(results.intercept_)
```

```
[-4.82088401]
```

我们可以以更具吸引力的格式打印出结果。

```python
values = np.append(results.intercept_, results.coef_)

# get the names of the values
names = np.append("intercept", predictors.columns)

# put everything in a labeled dataframe
results = pd.DataFrame(
    values,
    index=names,
    columns=["coef"],  # you need the square brackets here
)

print(results)
```

```
                    coef
intercept        -4.820884
HouseCosts        0.000584
NumWorkers        0.729382
NumBedrooms       0.282544
OwnRent_Outrigh   0.070352
OwnRent_Rented   -2.117486
FamilyType_Male  -1.029849
FamilyType_Marri  0.250310
```

为了理解我们的系数，我们仍然需要对数值进行指数化处理。

```python
results['or'] = np.exp(results['coef'])
print(results)
```

```
                    coef        or
intercept        -4.820884  0.008060
HouseCosts        0.000584  1.000584
NumWorkers        0.729382  2.073798
NumBedrooms       0.282544  1.326500
OwnRent_Outrigh   0.070352  1.072886
OwnRent_Rented   -2.117486  0.120334
FamilyType_Male  -1.029849  0.357061
FamilyType_Marri  0.250310  1.284424
```

## 在 R 中复现结果

准备本节使用的数据。

```r
library(MASS)

library(tidyverse)
library(tidymodels)

library(pscl)

# load the tips data
tips <- readr::read_csv("data/tips.csv")

# load the titanic data
titanic <- readr::read_csv("data/titanic.csv")

# subset the columns and drop missing values
titanic_sub <- titanic %>%
  dplyr::select(survived, sex, age, embarked) %>%
  tidyr::drop_na()

# load the ACS data and fix the data types
acs <- readr::read_csv("data/acs_ny.csv") %>%
  dplyr::mutate( # data gets loaded differently from pandas
    NumChildren = as.integer(NumChildren),
    FamilyIncome = as.numeric(FamilyIncome),
    NumBedrooms = as.numeric(NumBedrooms),
    HouseCosts = as.numeric(HouseCosts),
    ElectricBill = as.numeric(ElectricBill),
    NumVehicles = as.numeric(NumVehicles)
  )
```

### Z.1 线性回归

```r
r_lm <- lm(tip ~ total_bill, data = tips)
print(summary(r_lm))
```

Call:
lm(formula = tip ~ total_bill, data = tips)

Residuals:
    Min      1Q  Median      3Q     Max 
-3.1982 -0.5652 -0.0974  0.4863  3.7434 

Coefficients:
            Estimate Std. Error t value Pr(>|t|)    
(Intercept)  0.920270   0.159735   5.761 2.53e-08 ***
total_bill   0.105025   0.007365  14.260  < 2e-16 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 1.022 on 242 degrees of freedom
Multiple R-squared:  0.4566,	Adjusted R-squared:  0.4544 
F-statistic: 203.4 on 1 and 242 DF,  p-value: < 2.2e-16

```r
r_lm %>%
  broom::tidy()
```

```
# A tibble: 2 x 5
  term        estimate std.error statistic  p.value
  <chr>          <dbl>     <dbl>     <dbl>    <dbl>
1 (Intercept)   0.920     0.160      5.76 2.53e- 8
2 total_bill    0.105     0.00736   14.3   6.69e-34
```

```r
r_lm2 <- lm(tip ~ total_bill + size, data = tips)
print(summary(r_lm2))
```

Call:
lm(formula = tip ~ total_bill + size, data = tips)

Residuals:
    Min      1Q  Median      3Q     Max 
-2.9279 -0.5547 -0.0852  0.5095  4.0425 

Coefficients:
            Estimate Std. Error t value Pr(>|t|)    
(Intercept)  0.668945   0.193609   3.455  0.00065 ***
total_bill   0.092713   0.009115  10.172  < 2e-16 ***
size         0.192598   0.085315   2.258  0.02487 *  
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 1.014 on 241 degrees of freedom
Multiple R-squared:  0.4679,    Adjusted R-squared:  0.4635
F-statistic: 105.9 on 2 and 241 DF,  p-value: < 2.2e-16

```r
r_lm2 %>%
  broom::tidy()
```

```
# A tibble: 3 x 5
  term        estimate std.error statistic  p.value
  <chr>          <dbl>     <dbl>     <dbl>    <dbl>
1 (Intercept)   0.669     0.194      3.46 6.50e- 4
2 total_bill     0.0927    0.00911   10.2  1.88e-20
3 size           0.193     0.0853     2.26 2.49e- 2
```

```r
r_lm3 <- lm(
  tip ~ total_bill + size + sex + smoker + day + time, data = tips
)
print(summary(r_lm3))
```

Call:
lm(formula = tip ~ total_bill + size + sex + smoker + day + time, 
    data = tips)

Residuals:
    Min      1Q  Median      3Q     Max 
-2.8475 -0.5729 -0.1026  0.4756  4.1076 

Coefficients:
            Estimate Std. Error t value Pr(>|t|)    
(Intercept)  0.803817   0.352702   2.279  0.0236 *  
total_bill   0.094487   0.009601   9.841  <2e-16 ***
size         0.175992   0.089528   1.966  0.0505 .  
sexMale     -0.032441   0.141612  -0.229  0.8190    
smokerYes   -0.086408   0.146587  -0.589  0.5561    
daySat      -0.121458   0.309742  -0.392  0.6953    
daySun      -0.025481   0.321298  -0.079  0.9369    
dayThur     -0.162259   0.393405  -0.412  0.6804    
timeLunch    0.068129   0.444617   0.153  0.8783    
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

Residual standard error: 1.024 on 235 degrees of freedom
Multiple R-squared:  0.4701,    Adjusted R-squared:  0.452 
F-statistic: 26.06 on 8 and 235 DF,  p-value: < 2.2e-16

```r
r_lm3 %>%
  broom::tidy()
```

```
# A tibble: 9 x 5
   term        estimate std.error statistic  p.value
   <chr>          <dbl>     <dbl>     <dbl>    <dbl>
 1 (Intercept)   0.804     0.353      2.28  2.36e- 2
 2 total_bill     0.0945    0.00960    9.84  2.34e-19
 3 size           0.176     0.0895     1.97  5.05e- 2
 4 sexMale       -0.0324    0.142     -0.229 8.19e- 1
 5 smokerYes     -0.0864    0.147     -0.589 5.56e- 1
 6 daySat        -0.121     0.310     -0.392 6.95e- 1
 7 daySun        -0.0255    0.321     -0.0793 9.37e- 1
 8 dayThur       -0.162     0.393     -0.412 6.80e- 1
 9 timeLunch      0.0681    0.445      0.153 8.78e- 1
```

### Z.2 逻辑回归

```r
# fit a logistic regression model
r_logistic_glm <- glm(
  survived ~ sex + age + embarked,
  family = binomial (link = "logit"),
  data = titanic_sub
)

summary(r_logistic_glm)
```

```
Call:
glm(formula = survived ~ sex + age + embarked, family = 
    binomial(link = "logit"),     data = titanic_sub)

Deviance Residuals: 
    Min       1Q   Median       3Q      Max  
-2.1185  -0.6498  -0.5972   0.7937   2.1977  

Coefficients:
            Estimate Std. Error z value Pr(>|z|)    
(Intercept)  2.204585   0.321796   6.851 7.34e-12 ***
sexmale      -2.475962   0.190807 -12.976  < 2e-16 ***
age          -0.008079   0.006550  -1.233 0.21746    
embarkedQ    -1.815592   0.535031  -3.393 0.00069 ***
embarkedS    -1.006949   0.236857  -4.251 2.13e-05 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

(Dispersion parameter for binomial family taken to be 1)

    Null deviance: 960.90  on 711  degrees of freedom
Residual deviance: 726.08  on 707  degrees of freedom
AIC: 736.08

Number of Fisher Scoring iterations: 4
```

```r
# get the coefficient table and calculate the odds
res_r_glm <- r_logistic_glm %>%
  broom::tidy() %>%
  dplyr::mutate(odds = exp(estimate) %>% round(6))

res_r_glm
```

```
# A tibble: 5 x 6
  term          estimate std.error statistic  p.value  odds
  <chr>            <dbl>     <dbl>     <dbl>    <dbl> <dbl>
1 (Intercept)     2.20      0.322      6.85  7.34e-12  9.07
2 sexmale        -2.48      0.191    -13.0   1.67e-38 0.0841
3 age            -0.00808   0.00655   -1.23  2.17e- 1 0.992
4 embarkedQ      -1.82      0.535     -3.39  6.90e- 4 0.163
5 embarkedS      -1.01      0.237     -4.25  2.13e- 5 0.365
```

### Z.3 泊松回归

```r
poi <- glm(
  NumBedrooms ~ HouseCosts + OwnRent,
  family=poisson(link = "log"),
  data=acs
)
```

```r
summary(poi)
```

```
Call:
glm(formula = NumBedrooms ~ HouseCosts + OwnRent,
    family = poisson(link = "log"),  data = acs)

Deviance Residuals: 
    Min       1Q   Median       3Q      Max  
-2.8300  -0.2815  -0.1293   0.2890   2.8142  

Coefficients:
                Estimate Std. Error z value Pr(>|z|)    
(Intercept)    1.139e+00  6.158e-03 184.928  < 2e-16 ***
HouseCosts     6.217e-05  2.958e-06  21.017  < 2e-16 ***
OwnRentOutright -2.659e-01  5.131e-02  -5.182 2.19e-07 ***
OwnRentRented  -1.237e-01  1.237e-02  -9.996  < 2e-16 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

(Dispersion parameter for poisson family taken to be 1)
```

## 附录Z 在R中复现结果

零偏差：7479.9，自由度为22744
残差偏差：6839.2，自由度为22741
AIC：76477

Fisher评分迭代次数：4

```r
poi %>%
  broom::tidy()
```

# A tibble: 4 x 5
  term            estimate std.error statistic  p.value
  <chr>              <dbl>     <dbl>     <dbl>    <dbl>
1 (Intercept)     1.14      0.00616     185.   0      
2 HouseCosts       0.0000622 0.00000296   21.0 4.60e-98
3 OwnRentOutright -0.266     0.0513       -5.18 2.19e- 7
4 OwnRentRented   -0.124     0.0124      -10.0  1.58e-23

### Z.3.1 用于处理过离散的负二项回归

```r
od <- MASS::glm.nb(
  NumPeople ~ Acres + NumVehicles,
  data=acs,
  link=log
)
```

Warning in theta.ml(Y, mu, sum(w), w, limit = control$maxit, trace
= control$trace > : iteration limit reached

Warning in theta.ml(Y, mu, sum(w), w, limit = control$maxit, trace
= control$trace > : iteration limit reached

```r
summary(od)
```

Call:
MASS::glm.nb(formula = NumPeople ~ Acres + NumVehicles, data = acs,
    link = log, init.theta = 99662.32096)

Deviance Residuals:
    Min       1Q   Median       3Q      Max  
-1.3263  -0.7064  -0.1315   0.3153   5.3101  

Coefficients:
            Estimate Std. Error z value Pr(>|z|)    
(Intercept)  1.033460   0.012036   85.865  < 2e-16 ***
Acres10+    -0.025287   0.019301   -1.310    0.19
AcresSub 1   0.050768   0.009143   5.553 2.81e-08 ***
NumVehicles   0.070067   0.003683  19.023  < 2e-16 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

(Dispersion parameter for Negative Binomial(99662.32) family taken to be 1)

Null deviance: 12127  on 22744  degrees of freedom
Residual deviance: 11754  on 22741  degrees of freedom
AIC: 80879

Number of Fisher Scoring iterations: 1

Theta:  99662
Std. Err.:  93669
Warning while fitting theta: iteration limit reached

2 x log-likelihood:  -80869.33

```r
od %>%
  broom::tidy()
```

# A tibble: 4 x 5
  term          estimate std.error statistic  p.value
  <chr>            <dbl>     <dbl>     <dbl>    <dbl>
1 (Intercept)     1.03      0.0120      85.9 0       
2 Acres10+       -0.0253    0.0193      -1.31 1.90e- 1
3 AcresSub 1      0.0508    0.00914      5.55 2.81e- 8
4 NumVehicles     0.0701    0.00368     19.0  1.10e-80

```r
pm <- glm(
  NumChildren ~ FamilyIncome + FamilyType + OwnRent,
  family = poisson(link="log"),
  data = acs
)

pchisq(
  2 * (logLik(od) - logLik(pm)),
  df = 1,
  lower.tail = FALSE
)
```

‘log Lik.’ 1 (df=5)

![](img/6e628ac1c086fd818d183bb19f05be65_490_0.png)

## 索引

### 符号

- +   * 运算符，用于指定模型交互项，324
- {} （花括号），字典语法，397
- % （百分号）运算符，用于调用魔法命令，427
- + （加号）运算符，用于向线性模型添加协变量，324
- () （圆括号）
    - 换行，393–394
    - 元组语法，396
- [] （方括号）
    - 字典值，397
    - 获取字符串的第一个字符，230
    - 列表语法，395–396

- AIC（赤池信息准则），327，329
- 对齐
    - DataFrame，44–45
    - Series，39–42
- Anaconda
    - 命令提示符，381–382
    - 安装程序，373–374
    - Miniconda，374
    - 包安装，389–390
    - Python发行版，385
    - Spyder IDE，382
    - 卸载，374
- AnacondaCon会议，364
- ANOVA（方差分析），326–327
- Anscombe四重奏
    - 用于数据可视化，65–66，70–71
    - 使用分面绘图，99–100
- Apache Arrow，58，280
- apply
    - 概念图，372
    - 创建/使用函数，131–132
    - 对数据行或列应用函数，133
    - lambda函数，141–142
    - numba库与，140–141
    - 对DataFrame应用，135–138
    - 对Series应用，133–135
    - 概述，131
    - 入门，131–132
    - 总结/结论，142
    - 向量化函数，138–141
- *args，函数参数，408
- 数组
    - 科学计算栈，359
    - sklearn库与，286–287
    - 使用，415–416

### 数字

- 二维密度图，88–89

### A

- 聚合（或aggregate）
    - 内置方法的聚合，178–179
    - 计算的聚合，23
    - 函数的聚合，179–182
    - 同时聚合多个函数，182–184
    - 单变量分组聚合，176–177
    - 在聚合方法中应用函数的选项，182–184
    - 概述，176
    - 保存groupby对象而不运行聚合、转换或过滤，190–191
- Arrow，58
    - 用于日期和时间，280
- assert，使用断言检查数据组装，166
- assign，使用赋值修改列，50–52
- 赋值
    - 多重赋值，413–414
    - 传递/重新赋值，395–396
- astype方法
    - 将列转换为分类类型，225–226
    - 转换为数值，221–222
    - 将值转换为字符串，220
- 属性
    - 类，417
    - 点表示法与，10–11
    - Series，35
- 平均聚类算法，在层次聚类中，353–354
- 坐标轴，绘图，67–71
    - 创建，114–115
- 广播，Pandas支持，40–41，44–45

### B

- 条形图，89–91
- Bash shell，377–378
- BIC（贝叶斯信息准则），327，329
- “Python大书”，365
- “R大书”，365
- 二进制
    - 用于保存的feather格式，56–57
    - 用于二元响应变量的逻辑回归，297
    - 以二进制格式序列化并保存数据，53
- 双变量统计
    - 在matplotlib中，74–76
    - 在seaborn中，83–94
- 布尔值（bool）
    - 子集化DataFrame，43
    - 子集化Series，36–39
- 箱线图
    - 用于双变量统计，75–76

### C

- 计算
    - 日期时间，257–258
    - 涉及多个变量，191
    - 使用缺失数据（值），215–216
    - 同时计算多个函数，182–184
    - 计时执行，360，427–428
- Carpentries，364
- CAS（计算机代数系统），359
- category（分类）
    - 将列转换为分类，225–226
    - 操作分类数据，226
    - 概述，225
    - 表示分类变量，221
    - sklearn库用于分类变量，291–293
    - statsmodels库用于分类变量，289–291
- 质心聚类算法，在层次聚类中，353–354
- 方法链，423–425
- 字符
    - 格式化字符串，430
    - 获取字符串的第一个字符，230
    - 获取字符串的最后一个字符，231–233
    - 切片字符串的多个字母，230
    - 字符串作为字符序列，229
- 类，417–418
- 聚类
    - 平均聚类算法，353–354
    - 质心聚类算法，353–354
    - 完全聚类算法，352
    - 使用PCA进行降维，347–351
    - 层次聚类，351–356
    - k-means，345–351
    - 手动设置阈值，355–356
    - 概述，345
    - 单一聚类算法，352–353
    - 总结/结论，356
    - ward聚类算法，354–355
- 代码
    - 性能分析，360
    - 重用，405
    - 风格，393–394
    - 计时执行，360，427–428
- 逗号分隔值。*参见* CSV（逗号分隔值）
- compile，模式编译，246–247
- 完全聚类算法，在层次聚类中，352
- coerce，强制转换，224–225
- 推导式
    - 函数推导式，403–404
    - 列表推导式，158–160
    - 概述，401–402
- 冒号（:），用于切片语法，15，399–400
- 颜色，seaborn中的多变量统计，95–97
- 计算机代数系统（CAS），359
- 列
    - 添加，45–47
    - 通常的连接，150–151
    - 使用不同索引连接，153–154
    - 转换为分类，225–226
    - 直接更改，47–50
    - 使用点表示法提取值，10–11
    - 删除值，52
    - 索引方法，11
    - 使用assign修改，50–52
    - 行和列都包含变量，126–129
    - 选择，15–16
    - 单值返回，8–9
    - 切片，18–21
    - 按名称子集化，7–8
    - 按范围子集化，16–18
    - 通常的子集化，21–23
    - 使用切片语法子集化，15–16
- 列，包含多个变量
    - 概述，122–123
    - 分割并单独添加，123–125
    - 分割并在单步中组合，125–126
- 列，包含值而非变量
    - 保持多个列固定，120–122
    - 保持一列固定，118–120
    - 概述，118
- 连接（concat）
    - 添加列，150–151
    - 添加行，147–150
    - dataframe部分与，146–147
    - 使用不同索引，151–154
    - 连接后的ignore_index参数，149–150
    - 跨多个表的观测单元，154–160
    - 概述，146
    - 分割并在单步中组合，125–126
- 概念图，369–372
- concurrent.features，360
- conda
    - 创建环境，385–387
    - 安装，374
    - 管理包，389
    - 更新，390
- 条件语句，433–434
- 会议，363–364
- 置信区间，在线性回归示例中，285
- 容器
    - join方法与，234–235
    - 循环遍历内容，401–402
    - 概述，395
    - 类型，229
- 转换，数据类型
    - 转换为分类，225–226
    - 转换为日期时间，250–253
- 命令行
    - 基本命令，378

## 索引

数据类型转换 *(续)*
- 转换为数值型，221–225
- 转换为字符串型，220–221

计数
- 分组计数，197–199
- 缺失数据（值），210–212
- 泊松回归与，304–308

计数（条形）图，用于单变量统计，81–83

协变量
- 添加到线性模型，324
- 包含三个协变量的多元线性回归，320–322

Cox比例风险模型
- 生存分析，314–316
- 检验假设，315–316

C语言printf风格格式化，429

cProfile，代码性能分析，360

创建（环境），385–387

交叉验证
- 模型诊断，329–333
- 正则化技术，341–343

cross_val_scores，332–333

CSV（逗号分隔值）
- 用于数据存储，55
- 导入CSV文件，55
- 使用列表推导式加载多个文件，158–160

累积和（cumsum），199

cython，性能相关库，360

dataframe部分与，146–147

连接后的ignore_index参数，149–150

使用列表推导式加载多个文件，158–160

使用列表推导式加载多个文件，158–160

多对多合并，163–166

多对一合并，163

合并多个数据集，160–166

跨多个表的观测单元，154–160

一对一合并，162–163

概述，145

总结/结论，167

整洁数据，167

## D

Dash，362

仪表板，362

Dask库，360

### 数据组装
- 添加行，147–150
- 检查你的工作，166
- 组合数据集，145
- 连接，146–154
- 具有不同索引的连接，151–154

## DataFrame

- 添加列，45–47
- 聚合，182–183
- 对齐与向量化，44–45
- 应用函数，135–138
- 基本绘图，27–28
- 布尔子集，43
- 作为类，417–418
- 连接，149
- 基础概念图，369
- 转换为Arrow对象，58
- 转换为字典对象，58–59
- 创建，32–33
- 定义，3
- 直接更改列，47–50
- 导出，56
- 分组与聚合计算，23–27
- 分组频率计数，27
- 分组均值，23–26
- 直方图，111
- 加载第一个数据集，4–6
- 方法，43
- ndarray保存方法，53
- 概述，3，42
- 部分，42–43
- 单值返回，8–9
- 切片列，18–21
- 按名称子集列，7–8
- 按范围子集列，16–18
- 使用切片语法子集列，15–16
- 子集行和列，21–23
- 按索引标签子集行，11–13
- 按行号子集行，13–14
- 总结/结论，28–29
- 用于检查的类型函数，5
- 写入CSV文件（to_csv方法），55

### 数据模型
- 诊断（参见模型诊断）
- 广义线性（参见GLM（广义线性模型））
- 线性（参见线性模型）

### 数据规范化
- 表中的多个观测单元，169–170
- 概述，169

### 数据集
- 清洗数据，416
- 组合，145
- 下载本书数据，375
- 缺失数据的相等性测试，203–204
- 导出/导入数据（参见导出/导入数据）
- Indemics（交互式流行病模拟），196
- 用于数据存储的列表，395–396
- 加载，4–6
- 多对多合并，163–166
- 多对一合并，163
- 合并，160–166
- 一对一合并，162–163
- 整洁数据，117

### 数据结构
- 添加列，45–47
- 概念图，370
- 创建，31–33
- CSV（逗号分隔值），55
- DataFrame对齐与向量化，44–45
- DataFrame布尔子集，43
- DataFrame概述，42–43
- 直接更改列，47–50
- 删除值，52
- Excel与，55–56
- 导出/导入数据，52
- feather格式，56–57
- 进行更改，45
- 概述，31
- pickle数据，53–54
- Series对齐与向量化，39–42
- Series布尔子集，36–39
- Series概述，33–35
- Series方法，35–37
- Series与ndarray的相似性，35–36
- 总结/结论，63

### 数据类型（dtype）
- category dtype，225
- 转换为category，225–226
- 转换为datetime，250–253
- 转换为数值型，221–225
- 转换为字符串型，220–221
- 获取列中存储的类型列表，225–226
- 操作分类数据，226
- 概述，219
- Series属性，35
- 从numpy库指定，221
- 总结/结论，227
- to_numeric函数，222–225
- 查看列表，219–220

date_range函数，266–269

### datetime
- 向数据结构添加列，45–47
- Arrow与，280
- 计算，257–258
- 转换为，250–253
- 直接更改列，48–49
- 提取日期组件（年、月、日），254–257
- 频率，268
- 获取股票相关数据，261–263
- 加载日期相关数据，253–254
- 方法，259–261
- 对象，249–250
- 偏移量，268–269
- 概述，249
- 范围，266–269
- 重采样，276–278
- 移位值，270–276
- 基于日期子集数据，263–266
- 总结/结论，280
- 时区，278–279

DatetimeIndex，263–265，268

日，从datetime对象提取日期组件，254–257

夏令时，278

def关键字，与函数一起使用，405–406

### 密度图
- 二维密度图，88–89
- plot.kde函数，111–112
- 用于单变量统计，80

诊断。参见模型诊断

### 字典（dict）
- 创建DataFrame，32–33
- 用于将DataFrame对象转换为的对象，58–59
- 概述，396–398
- 传递方法给，182–183

目录，工作目录，383–384

distplot，创建直方图，81–82

dmatrices函数，patsy库，331–333

文档字符串（docstring），函数文档，132，405

点表示法，用于提取一列值，10–11

dropna参数
- 计数缺失值，210–212
- 删除缺失值，214–215

### 删除（drop）
- 数据结构值，52
- 缺失数据（值），214–215

dtype。参见数据类型（dtype）

## E

EAFP（与其请求许可，不如请求原谅），191

弹性网络，正则化技术，340–341

elif，433–434

else，433–434

### 环境
- 创建，385–388
- 删除，387
- Pipenv，387–388
- Pyenv，387

相等性测试，用于缺失数据，203–204

errors参数，数值型，223–224

EuroSciPy会议，364

### Excel
- DataFrame与，56
- Series与，56

### 导出/导入数据
- Arrow，58
- CSV（逗号分隔值），55
- 字典，58–59
- Excel，55–56
- feather格式，56–57
- JSON，59–62
- 方法，63
- 输出类型，62–63
- 概述，52
- pickle数据，53–54

## F

分面，绘图，99–104

Feather格式，与R语言的接口，56–57

### 文件
- 使用列表推导式加载多个，158–160
- 工作目录与，383

fillna方法，212–213

过滤（filter），groupby操作，188–189

### 查找
- 缺失数据（值），210–212
- 模式，244–245

findAll，模式，244–245

Fizz Buzz，433–434

float/float64，221

### 文件夹
- 项目组织，379
- 工作目录与，383

for循环。参见循环（for循环）

format方法，236

### 格式/格式化
- 日期格式，252
- 以二进制格式序列化和保存数据，53
- 字符串（string），236–239，429–431

格式化字面量字符串（f-strings），236–239

formula API，在statsmodels库中，284–285

freq参数，268

### 频率
- datetime，268
- 分组频率计数，27
- 偏移量，268–269
- 重采样转换频率，276–278

f-strings，236–238

f-strings（格式化字面量字符串），236–239

### 函数
- 跨数据行或列，133
- 聚合，179–182
- 在DataFrame上应用，135–138
- 在Series上应用，133–135
- 任意参数，407–408
- 同时计算多个，182–184
- 推导式与，403–404
- 创建/使用，131–132
- 自定义，180–181
- 默认参数，407
- groupby，178
- **kwargs，408
- lambda，141–142
- 在apply和aggregate方法中应用的选项，182–184
- 概述，405–408
- 正则表达式（RegEx），240
- 向量化，138–141
- z-score转换数据示例，184–186

## G

Ganssle, Paul，280

Gapminder数据集，4

### 广义线性模型（GLM）。另见线性回归模型
- 逻辑回归，446–447
- 模型诊断，327–329
- 更多GLM选项，308–309
- 负二项回归，306–308，448–449
- 概述，297
- 泊松回归，304–308，447–449
- sklearn库用于逻辑回归，300–304
- statsmodels库用于逻辑回归，299–300
- statsmodels库用于泊松回归，304–306
- 总结/结论，309
- 生存分析，311–317
- 检验Cox模型假设，315–316

### 生成器
- 转换为列表，16–17
- 概述，409–411

get
- 用字典值获取，397–398
- 选择组，191–192

Git for Windows，377

github，365

GLM（广义线性模型）。参见广义线性模型

glm函数，在statsmodels库中，306，308–309

独立完成，363–365

## 索引

## Groupby（分组）
- 聚合，176–184
- 聚合函数，179–182
- 在 **aggregate** 方法中应用函数，182–184
- 内置聚合方法，178–179
- 一般计算，24–25
- 涉及多个变量的计算，191
- 均值计算，23–26
- 与 SQL 比较，175
- 过滤，188–189
- 展平结果，194–195
- 频率计数，27
- 遍历分组，192–194
- 方法和函数，178
- 缺失值示例，186–188
- 多个分组，194
- 单变量分组聚合，176–177
- 概述，175
- 在不运行 **aggregate**、**transform** 或 **filter** 方法的情况下保存，190–191
- 选择分组，192
- 总结/结论，199–200
- transform，184–188
- 使用 multiIndex，195–199
- 使用 z-score 转换数据的示例，184–186

## 分组
- 遍历，192–194
- 选择，191–192
- 使用多个分组，194

Guido, Sarah, 241

质心聚类算法，353–354
完全聚类算法，352
手动设置阈值，355–356
概述，351–352
单链接聚类算法，352–353
ward 聚类算法，354–355

## 直方图
- 使用 **plot.hist** 函数创建，111
- 模型残差的直方图，323
- 在 **matplotlib** 中用于单变量统计，73–74
- 在 **seaborn** 中用于单变量统计，79–83

Ibis, 361
id，唯一标识符，220
IDE（集成开发环境），Python，382
if，433–434
**ignore_index** 参数，连接后，149–150

## iloc
- 索引行或列，11
- **Series** 属性，35
- 子集化行和列，21–23
- 按数字子集化行，13–14

## 导入（import）。*另见* 导出/导入数据
- **itertools** 库，410–411
- 库，391–392
- 加载第一个数据集，4–5
- **matplotlib** 库，66–72
- **pandas**，415

Indemics（交互式流行病模拟）数据集，208

## 索引
- 范围中的起始和结束索引，399
- 连接具有不同索引的列，153–154
- 连接具有不同索引的行，151–153
- 日期范围，267–268
- 绝对索引的问题，22
- 越界通知，138
- 重新索引作为缺失值的来源，209–210
- 按索引位置断点子集化列，8
- 基于索引子集化日期，263–266
- 按索引标签子集化行，11–13
- 使用 multiIndex，195–199

inplace 参数，函数和方法，49–50

## 安装
- Anaconda，373–374
- 从命令行，377–378
- Python 包，374

## 整数（int/int64）
- 转换为字符串，220–221
- 包含整数（标量）的向量，40

集成开发环境（IDE），382

交互式流行病模拟（Indemics）
- 数据集，196

插值，用于填充缺失数据，213–214

## IPython（ipython）
- ipython 命令，381–382
- 魔术命令，427

迭代。参见循环（for 循环）

iTerm2，377

itertools 库，410–411

# J

JavaScript 对象表示法，59–62

join
- 合并和，160
- 字符串方法，234–235

jointplot，创建 seaborn 散点图，85–88

JSON 数据，59–62

Jupyter，360

jupyter 命令，382

JupyterCon，364

Jupyter Days，364

# K

KaplanMeierFitter，lifelines 库，312–313

KDE 图，双变量统计，89–90

keep_default_na 参数，指定 NaN 值，205

Kelleher, Adam, 241

Kelleher, Andrew, 241

键，创建 DataFrame，32–33

键值对，397–398

键值存储，408

## 关键字
- lambda 关键字，142
- 传递关键字参数，134–135

k 折交叉验证，329–333

## k-means
- 聚类，345–351
- 使用 PCA，349–351

**kwargs，408

# L

L1 正则化，337–338，341

L2 正则化，338–341

lambda 函数，应用，141–142

Lander, Jared, 241

LASSO 回归，337–338，341

闰年/闰秒，278

学习资源，供自主学习者使用，363–365

## 库。另见各具体类型
- 导入，391–392
- 性能库，360

## lifelines 库，311–313
- CoxPHFitter 类，314–315
- KaplanMeierFitter 类，312–313

## 线性回归模型。另见 GLM（广义线性模型）
- 包含分类变量，289–293
- 交叉验证，341–343
- 弹性网络，340–341
- LASSO 回归正则化，337–338
- 模型诊断，324–327
- 多元回归，287–289
- 独热编码，294–295
- $R^2$（决定系数）
- 回归评分函数，332
- 正则化的原因，335–337
- 在 R 中复制结果，444–446
- 残差，320–322
- 在 sklearn 模型中恢复标签，293
- 岭回归，338–340
- 简单线性回归，283–287
- sklearn 库用于多元回归，288–289
- sklearn 库用于简单线性回归，285–287
- statsmodels 库用于多元回归，287–288
- statsmodels 库用于简单线性回归，284–285
- 总结/结论，296

换行符，393–394

## Linux
- 命令行，378
- 安装 Anaconda，373–374
- 运行 python 和 ipython 命令，382
- 查看工作目录，383

列表推导式，158–160

## 列表（list）
- 推导式和，403–404
- 将生成器转换为列表，16–17，409–410
- 创建 Series，31–32
- 数据类型列表，219–220
- 使用推导式加载多个文件，158–160
- 使用列表推导式加载多个文件，158–160
- 循环，401–402
- 多重赋值，413–414
- 概述，395–396
- 单值返回，9–10

## lmplot
- 创建散点图，85
- 使用 hue 参数，96–97

## 加载数据
- 日期时间数据，253–254
- 作为缺失数据的来源，205–206

## loc
- 索引行或列，11–13
- Series 属性，35
- 子集化行和列，21–23
- 子集化行或列，15–16

逻辑，三值逻辑，203–204

## 逻辑回归
- 示例，435–441
- 概述，297–304
- 在 R 中复制结果，446–447
- sklearn 库，300–304
- statsmodels 库，299–300
- 使用 GLM 模型，328–329

logit 函数，执行逻辑回归，299–300

## 循环（for 循环）
- 推导式和，403–404
- 概述，401–402
- 遍历分组，192–194
- 遍历列表，401–402

## M

## Mac
- 命令行，377–378
- 安装 Anaconda，373
- pwd 命令查看工作目录，383
- 运行 python 和 ipython 命令，382

机器学习模型，285，361–362

机器学习运维（MLOps），362

多对多合并，163–166

多对一合并，163

Markham, Kevin, 422

match，模式匹配，240–243

## matplotlib 库
- 坐标轴子图，67–71
- 双变量统计，74–76
- 图形解剖，71–72
- 图形对象，67–71
- 多变量统计，76–78
- 概述，66–72
- 统计图形，72–73
- 单变量统计，73–74

矩阵，331–333，415–416

## 均值（mean）
- 自定义函数，180–181
- 涉及多个变量的分组计算，191
- 分组均值，23–26
- numpy 库，179
- Series 中的识别，37–38

聚会，363

## melt 函数
- 将宽数据转换为整洁数据，118–120
- 换行符，393–394
- 行和列都包含变量，126–127

## 合并（merge）
- 多对多，163–166
- 多对一，163
- 多个数据集的合并，160–166
- 一对一，162–163
- 作为缺失数据的来源，206–207

## 方法
- 内置聚合方法，178–179
- 链式调用，423–425
- 类，418
- 日期时间，259–261
- 导出，62–63
- Series，35–37
- 字符串，233–236

Miniconda，374

Mirjalili, Vahid, 241

## 缺失数据（NaN 值）
- 内置 Na 值，218
- 使用缺失数据进行计算，215–216
- 清理，212–215
- 连接和，148–149，153
- 用于填充的日期范围，272–273
- 删除，214–215
- 前向填充或后向填充，212–213
- 查找和计数，210–212
- 填充中的插值，213–214
- 加载数据作为来源，205–206
- 合并数据作为来源，206–207
- 概述，203
- 重新编码或替换（fillna 方法），212
- 重新索引导致，209–210
- 来源，205–210
- 使用 na_values 参数指定，205–206
- 总结/结论，218
- transform 示例，186–188
- 用户输入创建，207–208
- 什么是 NaN 值，203–204
- 使用，210–216

MLOps（机器学习运维），362

## 模型诊断
- 比较多个模型，324–329
- k 折交叉验证，329–333
- 概述，319
- q-q 图，322–324
- 残差，319–324
- 总结/结论，334
- 使用 GLM 模型，327–329
- 使用线性模型，324–327

## 模型
- 数据，281–282
- 广义线性（参见 GLM（广义线性模型））
- 线性（参见线性模型）

月份，从日期时间对象中提取日期组件，254–257

Müller, Andreas, 241

多重赋值，413–414

## 索引

## M

- 多元回归
    - 含分类变量，289–293
    - 概述，287
    - 残差，320–322
    - 使用 `sklearn` 库，288–289
    - 使用 `statsmodels` 库，287–288
- 多元统计
    - 在 `matplotlib` 中，76–78
    - 在 `seaborn` 中，94–99
- 负数，230–231
    - `to_numeric` 函数，222–225
- `numpy` 库
    - 广播支持，44–45
    - 数据导出/导入，53–55
    - 均值，179
    - `ndarray`，415–416
    - 性能与，360
    - 在 `sklearn` 模型中恢复标签，293
    - `Series` 与 `numpy.ndarray` 的相似性，35
    - `sklearn` 库接受 `numpy` 数组，286–287
    - 从 `numpy` 指定 `dtype`，220–221
    - 向量化，140
- `nunique` 方法，分组频率计数，27

## N

- `na_filter` 参数，指定 NaN 值，205–206
- `Name`，按名称选择列，7–8
- NaN。参见 缺失数据（NaN 值）
- `Na` 值，内置缺失数据，218
- `na_values` 参数，指定 NaN 值，205–206
- `ndarray`
    - 在 `sklearn` 模型中恢复标签，293
    - 与 `Series` 的相似性，35–36
    - 处理矩阵和数组，415–416
- 负二项回归，306–308，448–449
    - 在 R 中复现结果，448–449
- 负数，从容器末尾切片值，230–231
- 纽约 ACS 逻辑回归示例，435–441
- 正态分布
    - 数据的，336
    - Q-Q 图与，322–324
- 归一化，数据，169–173
- `numba` 库
    - 性能相关库，360
    - 计时语句或表达式的执行，360
    - 来自 `numba` 的 `vectorize` 装饰器，140–141
- 数字（数值型）
    - 将变量转换为数值，221–225
    - 格式化数字字符串，238–239，430–431

## O

- 面向对象语言，417
- 对象
    - 类，417–418
    - 转换为 `datetime`，250–253
    - `datetime`，249–250
    - 图形对象，绘图，67–71
    - 列表作为对象，395–396
    - 使用 Pandas 对象进行绘图，111–115
- 观测单元
    - 跨多个表，154–160
    - 在一个表中，169–173
- 比值比，执行逻辑回归，300
- 偏移量，频率，268–269
- 一对一合并，162–163
- OSX。参见 Mac
- 数据过离散，使用负二项回归处理，306–308，448–449

## P

- 包
    - 隔离环境的好处，385–386
    - 安装，389–390
    - 更新，390
- `pairgrid`，双变量统计，93–94
- 成对关系图（`pairplot`）
    - 双变量统计，93–94
    - 使用 `hue` 参数，98
- `pandera`，361
- `Panel`，362
- 参数
    - 任意函数参数，407–408
    - 默认函数参数，407
    - 接受参数的函数，406–407
    - 传递/重新赋值，395–396
- `patsy` 库，331–333
- 模式。另见 正则表达式（regex）
    - 编译，246–247
    - 匹配，240–243
    - 替换，245–246
- PCA（主成分分析），347–351
- `pd`
    - `pandas` 的别名，5
    - 读取 pickle 数据，53–54
- PEP8（Python 增强提案 8），393
- 性能
    - 避免过早优化，360
    - 分析代码，360
    - 计时你的代码，360，427–428
- pickle 数据，53–54
- 管道，294–295
- `Pipenv`，387–388
- `pip install`，374，389–390
- 透视/逆透视
    - 包含多个变量的列，122–126
    - 将宽数据转换为整洁数据，119–120
    - 固定多个列，120–122
    - 行和列都包含变量，127–128
- 占位符，格式化字符串，238，430
- 绘图/绘图（plot）
    - 基本绘图，27–28
    - `matplotlib` 中的双变量统计，74–76
    - `seaborn` 中的双变量统计，83–94
    - 概念图，371
    - 创建箱线图（`plot.box`），113–115
    - 创建密度图（`plot.kde`），111–112
    - 创建散点图（`plot.scatter`），112–113
    - 线性回归残差，320–322
    - `matplotlib` 库，66–72
    - `matplotlib` 中的多元统计，76–78
    - `seaborn` 中的多元统计，94–99
    - 概述，65
    - Pandas 对象与，111–115
    - Q-Q 图，322–324
    - `seaborn` 库，78
    - 统计图形，72–73
    - 总结/结论，115
    - `seaborn` 中的主题和样式，105–108
    - `matplotlib` 中的单变量统计，73–74
    - `seaborn` 中的单变量统计，79–83
- `PLOT_TYPE` 函数，111
- `plt.hexbin` 函数，113–114
- 播客资源，供自主学习者使用，364–365
- 点表示，Anscombe 数据集，67
- `poisson` 函数，在 `statsmodels` 库中，304–306
- 泊松回归
    - 负二项回归作为其替代方案，306–308，448–449
    - 概述，304
    - 在 R 中复现结果，447–449
    - 使用 `statsmodels` 库，304–306
- `Polars`，360
- 主成分分析（PCA），347–351
- 项目模板，379，383
- Pryke, Benjamin，422
- PyCon 会议，364
- PyData，364
- `pyenv`，374
- `Pyenv`，387–388
- `pyjanitor`，361
- Python
    - Anaconda 发行版，385
    - `assert`，166
    - 命令行和文本编辑器，381
    - 与 Pandas 类型比较，7
    - 会议，364
    - Pandas 中的增强功能，3
    - IDE（集成开发环境），382
    - `ipython` 命令，381–382
    - `jupyter` 命令，382
    - 作为面向对象语言，417
    - 从命令行运行，377–378
    - 科学计算栈，350
    - 使用方式，381–382
    - 处理对象，5
    - 作为零索引语言，399
- Python 增强提案 8（PEP8），393

## Q

- Q-Q 图，模型诊断，322–324

## R

- `random-state` 方法，直接更改列，47–48
- `range`，409–410
- 范围（`range`）
    - 起始和结束索引，399
    - 日期范围，266–269
    - 填充缺失值，272–273
    - 概述，409–411
    - 传递值范围，395–396
    - 选择列，16–18
- Raschka, Sebastian，241
- R 生态系统，362
- 在 R 中复现结果，443–449
- Regex。参见 正则表达式（regex）
- `regplot`，创建散点图，83–85
- 回归
    - 在 `sklearn` 模型中保留标签，293
    - LASSO 回归正则化，337–338
    - 逻辑回归，297–304，446–447
    - 更多 GLM 选项，308–309
    - 多元回归，287–289
    - 负二项回归，306–308，448–449
    - 纽约 ACS 示例，435–441
    - 泊松回归，304–308，447–449
    - 正则化的原因，335–337
    - 岭回归正则化，338–340
    - 简单线性回归，283–287
    - 使用 `sklearn` 库进行逻辑回归，300–304
    - 使用 `sklearn` 库进行多元回归，288–289
    - 使用 `sklearn` 库进行简单线性回归，285–287
    - 使用 `statsmodels` 库进行逻辑回归，299–300
    - 使用 `statsmodels` 库进行多元回归，287–288
    - 使用 `statsmodels` 库进行泊松回归，304–306
    - 使用 `statsmodels` 库进行简单线性回归，284–285
- 正则表达式（RegEx）
    - `re` 中的函数，240
    - 概述，239
    - 模式编译，246–247
    - 模式匹配，240–243
    - 模式替换，245–246
    - `regex` 库，247
    - 特殊字符，240
    - 语法、特殊字符和函数，240
- 正则化
    - 交叉验证，341–343
    - 弹性网络，340–341
    - LASSO 回归，337–338
    - 概述，335
    - 原因，335–337
    - 岭回归，338–340
    - 总结/结论，343
- `reindex` 方法，重新索引作为缺失值的来源，209–210
- `re` 模块，240–243，247
- 重采样，`datetime`，276–278
- 残差，模型诊断，319–324
- 残差平方和（RSS），326–327
- 资源，363–365
- 岭
    - 回归弹性网络与，341
    - 正则化技术，338–340
- R 语言，接口（`to_feather` 方法），56–57
- 行
    - 一般连接，145–147
    - 具有不同索引的连接，151–153
    - 索引方法，11
    - 一个表中的多个观测单元，169–173
    - 从输出中移除行号，55
    - 行和列都包含变量，126–129
    - 选择多个行，13
    - 选择行和列，21–23
    - 按索引标签选择行，11–13
    - 按行号选择行，13–14
- RSS（残差平方和），326–327
- 地毯图，用于单变量统计，80–81

## S

- `scipy` 库
    - 层次聚类，351
    - 性能库，360
    - 科学计算栈，359
- 脚本
    - 运行脚本的项目模板，383
    - 从命令行运行 Python，377–378
- `seaborn`
    - 用于数据可视化的 Anscombe 四重奏，65–66
    - 双变量统计，83–94
    - 多元统计，94–99
    - 概述，78
    - 主题和样式，105–108
    - `tips` 数据集，187
    - `titanic` 数据集，297–299
    - 单变量统计，79–83
- 搜索。参见 Find
- 分号（`;`），分隔符类型，55
- 序列化，以二进制格式序列化和保存数据，53
- `Series`
    - 添加列，45–47
    - 聚合函数，183–184
    - 对齐和向量化，39–42
    - 对 `Series` 应用函数，133–135
    - 属性，35
    - 布尔选择，36–39
    - 分类属性或方法，226
    - 作为类，417–418
    - 创建，31–32
    - 定义，3
    - 直接更改列，47–50
    - 数据导出/导入，53
    - 导出到 Excel（`to_excel` 方法），56
    - 直方图，111
    - 方法，35–37
    - 概述，33–35
    - 与 `ndarray` 的相似性，35–36
    - 单值返回，8–9
    - 写入 CSV 文件（`to_csv` 方法），55
- 标量，40
- 散点图
    - 用于双变量统计，74–75
    - `matplotlib` 示例，69
    - 用于多元统计，77–78
    - `plot.scatter` 函数，112–113
- 科学计算栈，350
- SciPy 会议，364

## 索引

SettingWithCopyWarning，419–422

形状
DataFrame 属性，5
Series 属性，35

绘图中的形状，97–98

Shell 脚本，从命令行运行 Python，377–378

Shiny for Python，362

简单线性回归
概述，283
sklearn 库，285–287
statsmodels 库，284–285

层次聚类中的单簇算法，352–353

Siuba，360

绘图中的大小，77–78

Series 的 size 属性，35

sklearn 库
默认值，302–304
导入 PCA 函数，347–348
在 sklearn 模型中保留标签，293
k 折交叉验证，330–331
KMeans 函数，345–347
用于逻辑回归，300–304
逻辑回归示例，439–441
用于多元回归，288–289
使用 sklearn 进行独热编码，294–295
用于简单线性回归，285–287
将数据拆分为训练集和测试集，335–336
sklearn 中的转换器管道，294–295

切片
切片语法中冒号 (:) 的使用，15，399–400
列，18–21
从开头或到结尾的字符串，232
字符串，230–231
增量切片字符串，232–233
子集列，15–16
子集多行和多列，22–23
值，399–400

snakevis，代码分析，360

sns.distplot，创建直方图，81

sns.set_style 函数，105–108

正则表达式中的特殊字符，240

拆分-应用-合并，175

字符串的 splitlines 方法，235–236

split 方法
拆分并逐个添加列，123–125
单步拆分并合并，125–126

Spyder IDE，382

SQL
将 Pandas 与 SQL 进行比较，162
groupby 与 SQL GROUP BY 的比较，175

方括号 ([])
获取字符串的第一个字符，230
列表语法，395–396

统计图形
matplotlib 中的双变量统计，74–76
seaborn 中的双变量统计，83–94
matplotlib 库，66–72
matplotlib 中的多变量统计，76–78
seaborn 中的多变量统计，94–99
概述，72–73
seaborn 库，78
matplotlib 中的单变量统计，73–74
seaborn 中的单变量统计，79–83

统计
基本绘图，27–28
分组和聚合计算，23–27
分组频率计数，27
分组均值，23–26

statsmodels 库
用于逻辑回归，299–300
用于多元回归，287–288
用于泊松回归，304–306
用于简单线性回归，284–285

股票/股票价格，261–263

存储
在字典中存储信息，396–398
用于数据存储的列表，395–396

str 访问器，123

Streamlit，362

strftime，用于日期格式，252–253

字符串
访问方法，123
将值转换为字符串，220–221
格式化，236–239，429–431
获取最后一个字符，231–233
方法，233–236
概述，229
模式编译，246–247
模式匹配，240–243
模式替换，245–246
正则表达式 (regex) 与字符串，239–240，247
子集和切片，229–231
总结/结论，247

str.replace，模式替换，245–246

seaborn 样式，105–108

子图语法，68

子集/子集化
按索引位置拆分列，8
按名称选择列，7–8
按范围选择列，16–18
一般列选择，21–23
使用切片语法选择列，15–16
按日期选择数据，263–266
DataFrame 布尔子集化，43
列表，395–396
使用 SettingWithCopyWarning 进行修改，419–420
多行，13
按索引标签选择行，11–13
按行号选择行，13–14
一般行选择，21–23
字符串，229–231
元组，396

求和
累积求和 (cumsum)，199
自定义函数，180

汇总。参见聚合

生存分析，311–317
Cox 比例风险模型，314–316
生存分析数据，311–312
Kaplan Meier 曲线，312–314
概述，311
总结/结论，317

SyiPy，359

## T

表格
跨多个表格的观测单元，154–160
表格中的观测单元，169–173

制表符分隔值 (TSV)，55，253

tail，返回最后一行，13

Series 的 T 属性，35

项目模板，379，383

终端应用程序，Mac，377

文本。另请参见字符；字符串
函数文档 (docstring)，132
概述，229

seaborn 主题，105–109

三值逻辑，203–204

整洁数据
包含多个变量的列，122–126
包含值而非变量的列，118–122
概念图，372
数据组装，167
数据规范化，169–173
定义，117
保持多列固定，120–122
保持一列固定，118–120
概述，117
行和列都包含变量，126–129
拆分并逐个添加列，123–125
单步拆分并合并，125–126
总结/结论，129

tidyverse，360

时间。参见 datetime

TimedeltaIndex，265–266

timedelta 对象
日期计算，257–258
基于日期的子集化，265–266

timeit 函数，计时执行语句或表达式，360，427–428

时区，278–279

seaborn 库中的 tips 数据集，187，283

titanic 数据集，297–299

to_csv 方法，55

to_datetime 函数，250–253

to_dict 方法，58–59

to_excel 方法，56

to_feather 方法，57

to_numeric 函数，222–225

转换 (transform)
应用于数据，323–324
转换数据的缺失值示例，186–188
概述，184
转换数据的 z-score 示例，184–186

转换器管道，294–295

True，434

TSV (制表符分隔值)，55，253

元组，396

二维密度图，88–89

type 函数，处理 Python 对象，5

## U

唯一标识符，220

单变量统计
在 matplotlib 中，73–74
在 seaborn 中，79–83

包更新，390

用户输入，作为缺失数据的来源，207–208

## V

value_counts 方法，27，211–212

值
包含值而非变量的列（参见包含值而非变量的列）
将值转换为字符串，220–221
创建 DataFrame 值，34
直接更改列，47–50
删除值，52
接受值的函数，406–407
缺失值（参见缺失数据 (NaN 值)）
值列表的多重赋值，413–414
传递/重新赋值，395–396
使用 SettingWithCopyWarning 替换值，420–421
Series 属性，35
移动 datetime 值，270–276
切片值，399–400

VanderPlas, Jake，359

变量
向线性模型添加协变量，324
双变量统计（参见双变量统计）
涉及多个变量的计算，191
包含多个变量的列（参见包含多个变量的列）
包含值而非变量的列（参见包含值而非变量的列）
转换为数值，221–225
多重赋值，413–414
包含三个协变量的多元线性回归，320–322
多变量统计（参见多变量统计）
单变量分组聚合，176–177
行和列都包含变量，126–129
单变量统计（参见单变量统计）
sklearn 库用于分类变量，291–293
statsmodels 库用于分类变量，289–291

## W

向量化
应用向量化函数，138–141
具有公共索引标签的向量（自动对齐），41–42
DataFrame 对齐和向量化，44–45
Series 对齐和向量化，39–42
Series 被称为向量，35
计时，427–428
使用 numba 库，140–141
使用 numpy 库，140
不同长度的向量，40–41
相同长度的向量，39–40
与整数（标量）的向量运算，40

小提琴图
双变量统计，91–93
创建散点图，91–93
使用 hue 参数，96–97

可视化
用于数据可视化的 Anscombe 四重奏，65–66
使用绘图进行可视化，27–28
可视化的价值，65–66

Voilà，362

## X

xarray 库，359

XGBoost，361

## Y

年份，从 datetime 对象中提取日期组件，254–257

## Z

零索引语言，399

z-score，转换数据，184–186

# 在 informit.com/register 注册您的产品

获取额外福利，并在下次购买时节省高达 65%*

- 自动获得一张优惠券，可享受图书、电子书和网络版 35% 的折扣，以及视频课程 65% 的折扣，有效期为 30 天。请在您的 InformIT 购物车或账户页面的“管理代码”部分查找您的优惠码。
- 下载可用的产品更新。
- 访问额外的补充材料（如有提供）。**
- 勾选此框以接收我们的消息，并获取新版本和相关产品的独家优惠。

# InformIT——值得信赖的技术学习资源

InformIT 是培生集团旗下信息技术品牌的在线家园，培生是全球领先的教育公司。在 informit.com，您可以

- 购买我们的图书、电子书和视频培训。大多数电子书无 DRM 限制，并包含 PDF 和 EPUB 文件。
- 利用我们的特别优惠和促销活动（informit.com/promotions）。
- 注册以获取特别优惠和内容通讯（informit.com/newsletters）。
- 访问数千个免费章节和视频课程。
- 享受美国境内订单的免费标准配送。*

* 优惠内容可能随时更改。
** 注册福利因产品而异。福利将列在您账户页面的“已注册产品”下。

# 与 InformIT 建立联系——访问 informit.com/community

twitter.com/informit

Addison-Wesley • Adobe Press • Cisco Press • Microsoft Press • Oracle Press • Peachpit Press • Pearson IT Certification • Que